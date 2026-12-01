# RocketMQ 生产者与消息发送全流程

> 一句话概括：RocketMQ 的 `send` 不是一次网络调用，而是「**校验 → 找路由 → 选队列 → 按预算发一次 → 看结果决定要不要换个 Broker 再来**」的循环；把这条循环里每一步的默认值、失败分支和超时账本讲清楚，才能解释「为什么重试了还是丢」「为什么顺序消息失败不重试」「为什么 3 秒管的是整次发送而不是单次 RPC」。

预计阅读时间：大约 80 分钟

所属主题：[RocketMQ 常见面试题总结](summary.md)

版本基线：**Apache RocketMQ 5.5.x（最新 5.5.1，2026-08-20）**。5.x 并存两套客户端：**remoting**（`org.apache.rocketmq:rocketmq-client`，客户端制品 5.5.0——独立版本线，Maven Central 当前无 5.5.1，与服务端 5.5.x 兼容；`DefaultMQProducer` / `TransactionMQProducer`，兼容 4.x/5.x 服务端）与 **gRPC**（`org.apache.rocketmq:rocketmq-client-java`，最新 5.2.0，`org.apache.rocketmq.client.apis.*` 下的 `Producer`，仅支持 5.x 服务端且必须经 Proxy）。源码锚点逐处对照 `apache/rocketmq` 与 `apache/rocketmq-clients` 的 `master` 分支，默认值以字段声明为准；可能与具体 tag 有行级差异的项在文末列明。

---

## 0. 阅读路线

| 读者 | 建议章节 | 关注点 |
| --- | --- | --- |
| 初级 | 1.1~1.4、2.1~2.2、5.1、11.1 | 两套 API 怎么写、`SendResult` 怎么看、大小限制 |
| 中级 | 1.5、2.3~2.6、3.2~3.5、4.1~4.4、6.1~6.3 | 启动做了什么、重试与超时账本、故障规避、异步背压 |
| 高级 | 2.3、2.5、3.3、4.5、7.3、8.4、10.4 | 异常分支、`MQFaultStrategy`、顺序/事务边界、gRPC 重试 |
| 选型 | 1.2、3.5、5.6、8.6、10.5、11.1 | remoting vs gRPC、本地消息表 vs 事务消息、可靠性兜底 |

目录：1. 两代生产者与启动流程 · 2. 发送全流程 · 3. 路由与队列选择 · 4. 重试机制 · 5. 批量、大小与压缩 · 6. 超时、阻塞与 oneway · 7. 顺序消息生产端 · 8. 事务消息生产端 · 9. 消息轨迹 · 10. 5.x gRPC 实践 · 11. 最佳实践与异常清单 · 12. 高频追问集 · 13. 参考资料 · 附：一页速记

---

## 1. 两代生产者与启动流程

### 1.1 结论

**remoting 的 `DefaultMQProducer` 是「自己管路由、自己选队列、自己重试」的胖客户端；gRPC 的 `Producer` 是「连 Proxy、按服务端返回的队列做 attempt 轮转」的瘦客户端。** remoting 直连 NameServer（9876）拿路由再直连 Broker（10911）；gRPC 只连 Proxy（默认 8081），由 Proxy 屏蔽 Broker 拓扑。官方口径：remoting 兼容 4.x/5.x 服务端，gRPC 仅支持 5.x，且两套 API 不兼容、迁移必须改代码。

### 1.2 两套 API 对照

| 维度 | remoting | gRPC |
| --- | --- | --- |
| 坐标 / 入口 | `rocketmq-client:5.5.0`（制品最新），`DefaultMQProducer` | `rocketmq-client-java:5.2.0`，`ClientServiceProvider` |
| 接入点 | NameServer 9876 + Broker 10911 | Proxy gRPC 8081 |
| 路由 | 客户端每 30s 拉取并缓存 | Proxy 返回，客户端只持可写队列 |
| 队列选择 | 轮转 + 故障规避；可自定义 Selector | 不暴露；FIFO 用 `MessageGroup` |
| 重试 | `retryTimesWhenSendFailed=2`（额外重试） | `maxAttempts=3`（总尝试） |
| 超时 | `sendMsgTimeout=3000`（整次调用总预算） | `requestTimeout=3s`（单次 RPC） |
| 批量 / oneway | 有 / 有 | 无 / 无 |
| 事务 | 半消息 + 回查 | `Transaction` + `TransactionChecker` |

### 1.3 remoting 最小示例

```java
DefaultMQProducer producer = new DefaultMQProducer("order-producer");
producer.setNamesrvAddr("127.0.0.1:9876");
producer.setSendMsgTimeout(3000);        // 整次 send（含重试）的预算
producer.setRetryTimesWhenSendFailed(2); // 额外重试 2 次，总尝试 3 次
producer.start();
try {
    Message msg = new Message("OrderTopic", "PAID", "order-1001",
        "{\"orderId\":\"1001\"}".getBytes(StandardCharsets.UTF_8));
    SendResult result = producer.send(msg);
    if (result.getSendStatus() != SendStatus.SEND_OK) {
        // FLUSH_DISK_TIMEOUT / FLUSH_SLAVE_TIMEOUT / SLAVE_NOT_AVAILABLE
    }
} finally {
    producer.shutdown();
}
```

依赖 `org.apache.rocketmq:rocketmq-client:5.5.0`（Java 8+；remoting 客户端为独立版本线，当前制品最新 5.5.0，5.5.1 只是服务端补丁）。

### 1.4 gRPC 最小示例

```java
ClientServiceProvider provider = ClientServiceProvider.loadService();
ClientConfiguration conf = ClientConfiguration.newBuilder()
    .setEndpoints("127.0.0.1:8081")            // Proxy 的 gRPC 端口，不是 NameServer
    .setRequestTimeout(Duration.ofSeconds(3))
    .build();
Producer producer = provider.newProducerBuilder()
    .setClientConfiguration(conf).setTopics("OrderTopic").setMaxAttempts(3).build();

Message message = provider.newMessageBuilder()
    .setTopic("OrderTopic").setTag("PAID").setKeys("order-1001")
    .setBody("{\"orderId\":\"1001\"}".getBytes(StandardCharsets.UTF_8)).build();
SendReceipt receipt = producer.send(message);
producer.sendAsync(message).whenComplete((r, t) -> { if (t != null) t.printStackTrace(); });
```

依赖 `org.apache.rocketmq:rocketmq-client-java:5.2.0`。注意 `SendReceipt` 只有 `messageId` 与 `recallHandle`，没有队列与位点——gRPC 刻意收窄了信息面。

### 1.5 remoting 启动：一次 `start()` 牵出五类线程

`DefaultMQProducer#start` 只管内部 impl、可选 `ProduceAccumulator`、轨迹 Hook；真正的资源在 `DefaultMQProducerImpl#start`：

```java
this.serviceState = ServiceState.START_FAILED;   // 先置失败态，防半启动被当 RUNNING
this.checkConfig();                              // group 非空且非 DEFAULT_PRODUCER_GROUP
this.defaultMQProducer.changeInstanceNameToPID();
this.mQClientFactory = MQClientManager.getInstance()
        .getOrCreateMQClientInstance(this.defaultMQProducer, rpcHook); // 进程级共享
mQClientFactory.registerProducer(group, this);   // 重复 group 直接抛异常
if (startFactory) { mQClientFactory.start(); }
this.initTopicRoute();                           // 预热 getTopics()
this.mqFaultStrategy.startDetector();
this.serviceState = ServiceState.RUNNING;
this.mQClientFactory.sendHeartbeatToAllBrokerWithLock();
```

`MQClientInstance#start` 会连带启动消费者侧线程——即使你只写生产者：Netty 客户端、一组定时任务、`pullMessageService`、`rebalanceService`、内部 producer（`CLIENT_INNER_PRODUCER`）、心跳注册。

| 定时任务 | 周期 | 说明 |
| --- | --- | --- |
| 重新拉 NameServer 地址 | 2min（首 10s） | 仅未显式配 `namesrvAddr` 时 |
| `updateTopicRouteInfoFromNameServer` | **30s**（`pollNameServerInterval`） | 刷新所有 topic 路由 |
| 清理下线 Broker + 心跳 | **30s**（`heartbeatBrokerInterval`） | 心跳兼探活 |
| 持久化消费位点 | **5s** | 生产者进程也会跑 |

**边界**：同 JVM 多个 producer/consumer 共享 `MQClientInstance`（clientId = `clientIP@instanceName@unitName`）；`instanceName` 默认取 PID，**同 IP 多进程/容器 PID 复用会撞 clientId**，需显式设置。`registerProducer` 失败时 `serviceState` 回滚为 `CREATE_JUST` 并抛异常——「本地起了两个同 group 的 Producer」就报这个。gRPC 侧没有这些：`ProducerBuilder#build()` 向 Proxy 拉路由、建 channel，失败按 `maxStartupAttempts=3` 重试，无 NameServer 轮询与心跳线程。

---

## 2. 发送全流程：`sendDefaultImpl` 的发送循环

### 2.1 结论

`send(msg)` → `sendDefaultImpl(msg, SYNC, null, sendMsgTimeout)`，流程是：**状态与消息校验 → 找路由 → 循环 { 选队列 → 扣超时预算 → `sendKernelImpl` → 按异常/状态决定继续或返回 }**。重试不在 `sendKernelImpl` 里，而在这个外层 `for` 循环。

### 2.2 全流程

```mermaid
flowchart TD
    A["producer.send(msg)"] --> B["makeSureStateOK + Validators.checkMessage"]
    B --> C["tryToFindTopicPublishInfo(topic)"]
    C --> D{"路由 ok()?"}
    D -->|否| E["默认 topic 路由模板兜底<br/>仍失败 → No route info of this topic"]
    D -->|是| F["selectOneMessageQueue(tpInfo, lastBroker, resetIndex)"]
    F --> G["MQFaultStrategy：available → reachable → 无过滤轮转"]
    G --> H["sendKernelImpl：uniqID / 压缩 / 请求头 / Hook"]
    H --> I{"CommunicationMode"}
    I -->|SYNC| J["invokeSync 等响应"]
    I -->|ASYNC| K["invokeAsync 后立即返回 null"]
    I -->|ONEWAY| L["invokeOneway 后立即返回 null"]
    J --> M{"SendStatus == SEND_OK?"}
    M -->|是| N["返回 SendResult"]
    M -->|否| O{"retryAnotherBrokerWhenNotStoreOK?"}
    O -->|false 默认| N
    O -->|true| F
    J -.->|MQClientException / RemotingException / 可重试 MQBrokerException| P["updateFaultItem，exception=e"]
    P --> S{"次数未用尽且预算还有?"}
    S -->|是| F
    S -->|否| T["RemotingTooMuchRequestException 或 MQClientException"]
```

### 2.3 逐步源码

**① 校验**：`makeSureStateOK` 要求 `RUNNING`；`Validators.checkMessage` 查消息非空、topic 非空且 ≤127 字符、body 非空、`body.length <= maxMessageSize`（4MB）。失败抛 `MQClientException`，**不重试**。

**② 找路由**：先查 `topicPublishInfoTable`；未命中或 `!ok()` 就同步 `updateTopicRouteInfoFromNameServer(topic)`；仍没有 `haveTopicRouterInfo` 时用**默认 topic（`TBW102`）的路由模板**兜底（队列数压到 `defaultTopicQueueNums=4`）——这是自动建 topic 的客户端前提。全失败则 `validateNameServerSetting()` 后抛 `No route info of this topic`。

**③ 循环骨架**：

```java
int timesTotal = communicationMode == CommunicationMode.SYNC
        ? 1 + this.defaultMQProducer.getRetryTimesWhenSendFailed() : 1;
for (; times < timesTotal; times++) {
    String lastBrokerName = null == mq ? null : mq.getBrokerName();
    if (times > 0) { resetIndex = true; }
    MessageQueue mqSelected = this.selectOneMessageQueue(topicPublishInfo, lastBrokerName, resetIndex);
    if (mqSelected == null) { break; }
    mq = mqSelected;
    long costTime = beginTimestampPrev - beginTimestampFirst;
    if (timeout < costTime) { callTimeout = true; break; }
    long curTimeout = timeout - costTime;
    sendResult = this.sendKernelImpl(msg, mq, communicationMode, sendCallback, topicPublishInfo, curTimeout);
    ...
}
```

三个易漏点：`timeout` 是**整次调用的预算**，每次拿剩余时间；`resetIndex=true` 只有在 `sendLatencyFaultEnable=true` 时才会把队列游标随机化，默认关闭时靠 `lastBrokerName` 过滤让轮转跳过上次 Broker；`lastBrokerName` 取自上一轮，是「换 Broker」的基础。

**④ 异常分流**：

| 异常 | 故障标记 | 行为 |
| --- | --- | --- |
| `MQClientException` | `(rt, isolation=false, reachable=true)` | `continue` |
| `RemotingException` | 未开探测器 `(rt,true,true)`；开了 `(rt,true,false)` | `continue` |
| `MQBrokerException`（code 可重试） | `(rt,true,false)` | `continue` |
| `MQBrokerException`（code 不可重试） | 同上 | 有 `sendResult` 则返回，否则抛 |
| `InterruptedException` | `(rt,false,true)` | 立即抛，不重试 |

**⑤ 退出**：最后一次已有 `sendResult` 就返回；否则抛 `"Send [N] times, still failed, cost [X]ms, Topic: ..., BrokersSent: [...]"` 的 `MQClientException`，并按最后异常映射 responseCode（Broker code 沿用；`RemotingConnectException → CONNECT_BROKER_EXCEPTION`；`RemotingTimeoutException → ACCESS_BROKER_TIMEOUT`）。预算耗尽时抛 **`RemotingTooMuchRequestException("sendDefaultImpl call timeout")`**。

### 2.4 `sendKernelImpl`：请求怎么拼

所有发送路径共用这个内核：① 解析 Broker 地址（`findBrokerAddressInPublish`，找不到再拉路由，仍找不到抛 `"The broker[xxx] not exist"`）；② 生成客户端消息 ID（非 batch 时 `setUniqID`，且只在属性缺失时写入，所以**同一 `Message` 对象重试 msgId 不变**）；③ 压缩并置 `COMPRESSED_FLAG`/算法 flag（batch 跳过），事务半消息再置 `TRANSACTION_PREPARED_TYPE`；④ 执行 `CheckForbiddenHook` 与 `SendMessageHook#before`（消息轨迹从这里挂入）；⑤ 构造 `SendMessageRequestHeader`（producerGroup、topic、queueId、sysFlag、bornTimestamp、properties、reconsumeTimes、batch、brokerName 等）。

三条路径（`MQClientAPIImpl#sendMessage`）：

| 模式 | 底层 | 返回 | 失败感知 |
| --- | --- | --- | --- |
| SYNC | `invokeSync(addr, request, timeout)` | `SendResult` | 同步抛 `RemotingException` / `MQBrokerException` |
| ASYNC | `invokeAsync` + `InvokeCallback` | `null` | callback `onException` |
| ONEWAY | `invokeOneway` | `null` | **无** |

请求码按场景切换：`SEND_MESSAGE` / `SEND_MESSAGE_V2` / `SEND_BATCH_MESSAGE` / `SEND_REPLY_MESSAGE`；`sendSmartMsg` 默认开启，线上多为 V2 header。

### 2.5 `SendResult` 与 `SendStatus`

| 字段 | 含义 | 注意 |
| --- | --- | --- |
| `sendStatus` | `SEND_OK` / `FLUSH_DISK_TIMEOUT` / `FLUSH_SLAVE_TIMEOUT` / `SLAVE_NOT_AVAILABLE` | 后三者**已写入 leader**，只是刷盘/主从异常 |
| `msgId` | 客户端 uniqID | 客户端重试不变，可用于业务查询/去重（不是 Broker 去重） |
| `offsetMsgId` | Broker 按存储地址+offset 生成 | **换 Broker 会变**，不能做幂等键 |
| `messageQueue` / `queueOffset` | 队列与位点 | 顺序消息排查必看 |
| `transactionId` / `recallHandle` | 事务 ID / 定时消息撤回句柄 | 按需使用 |

**边界**：`FLUSH_DISK_TIMEOUT` 默认不重试（`retryAnotherBrokerWhenNotStoreOK=false`），直接返回；业务当失败重发会产生重复，正确姿势是记 msgId、按「结果不确定」处理。

### 2.6 异步发送链路

`send(msg, callback)` →（可选背压 `tryAcquire`）→ `AsyncSenderExecutor` → `sendDefaultImpl(ASYNC)` → `sendKernelImpl` → `MQClientAPIImpl.sendMessageAsync` → Netty `invokeAsync`；失败则在 `onExceptionImpl` 里换 Broker 重试，耗尽后 `callback.onException`，成功则 `onSuccess`。

- 异步 `send` 立即返回，**异常只能从 callback 拿**；`send(msg, callback)` 用 `sendMsgTimeout` 作整次预算。
- 重试在 `MQClientAPIImpl#onExceptionImpl`：`curTimes` 自增，若 `needRetry && tmp <= timesTotal && timeoutMillis > 0`，用 `selectOneMessageQueue(tpInfo, brokerName, false)` 选下一个 Broker，重置 opaque 后重发；否则 `onException`。
- 回调跑在 Netty 的 callback 线程（可 `setCallbackExecutor` 定制），**在回调里写 DB 会拖慢所有响应处理**。
- 5.x 另有 `autoBatch`（默认 `false`）与 `ProduceAccumulator`：开启后合并小消息再发，属可选优化，默认行为同 4.x。

---

## 3. 路由缓存与队列选择

队列选择 = 「**在本地缓存的可写队列列表上做带故障规避的轮转**」：路由 30s 刷新，列表只含「可写 + 有 Master 地址」的 Broker 的 `writeQueueNums` 个队列；选队列先排除上次失败的 Broker，再按需过滤隔离中/不可达的 Broker，最后兜底无过滤轮转。

### 3.1 路由怎么变成可写队列列表

`updateTopicRouteInfoFromNameServer`：拉 `TopicRouteData` → 与本地比较（`topicRouteDataChanged`，未变再看 `isNeedUpdateTopicRouteInfo`）→ 有变更才更新 `brokerAddrTable`、用 `topicRouteData2TopicPublishInfo` 生成新 `TopicPublishInfo`、对 `producerTable` 每个 producer 整体替换。定时任务每 30s 对所有 topic 各调一次，等于周期性强制对齐。

```java
Collections.sort(qds);                        // 按 brokerName 排序，多客户端一致
for (QueueData qd : qds) {
    if (PermName.isWriteable(qd.getPerm())) {
        BrokerData bd = ...;
        if (!bd.getBrokerAddrs().containsKey(MixAll.MASTER_ID)) continue; // 必须有 master
        for (int i = 0; i < qd.getWriteQueueNums(); i++) {
            info.getMessageQueueList().add(new MessageQueue(topic, qd.getBrokerName(), i));
        }
    }
}
```

三个推论：**只取写队列**（`writeQueueNums` 可与 `readQueueNums` 不同）；**Slave 不参与生产**（主从切换期该 Broker 队列暂时消失）；**列表顺序稳定**（排序 + queueId 递增，轮转可预测）。Static Topic（带 `topicQueueMappingByBroker`）是另一条分支：逻辑队列映射到物理 endpoint，队列数由逻辑定义决定。

### 3.2 `selectOneMessageQueue`：轮转与「上次失败」

核心就是**每线程一个随机起点的自增游标**：`ThreadLocalIndex#incrementAndGet` 首次用 `random.nextInt()` 作起点，之后 `++index & 0x7FFFFFFF`，再对队列列表长度取模。所以每个发送线程独立轮转、起点随机。重试时 `resetIndex=true` 只在 `sendLatencyFaultEnable=true` 分支内生效（调 `reset()` 随机化）；默认关闭时游标继续自增，由 `brokerFilter` 跳过上次失败的 Broker。

`MQFaultStrategy#selectOneMessageQueue` 分两套：

```java
if (this.sendLatencyFaultEnable) {
    if (resetIndex) { tpInfo.resetIndex(); }
    MessageQueue mq = tpInfo.selectOneMessageQueue(availableFilter, brokerFilter);
    if (mq != null) return mq;
    mq = tpInfo.selectOneMessageQueue(reachableFilter, brokerFilter);
    if (mq != null) return mq;
    return tpInfo.selectOneMessageQueue();
}
MessageQueue mq = tpInfo.selectOneMessageQueue(brokerFilter);
return mq != null ? mq : tpInfo.selectOneMessageQueue();
```

`brokerFilter` 只拒绝 `lastBrokerName`；`availableFilter` 额外要求不在隔离窗口；`reachableFilter` 要求可达。过滤时最多尝试列表长度次，全被过滤返回 null，外层 `break`——「所有 Broker 都被隔离」时本轮放弃而非硬发。

### 3.3 `MQFaultStrategy` 的延迟映射表

```java
private long[] latencyMax = {50L, 100L, 550L, 1800L, 3000L, 5000L, 15000L};
private long[] notAvailableDuration = {0L, 0L, 2000L, 5000L, 6000L, 10000L, 30000L};
```

含义是：延迟 <100ms 不隔离；100~549ms 隔离 2s；550~1799ms 隔离 5s；1800~2999ms 隔离 6s；3000~14999ms 隔离 10s；≥15000ms 隔离 30s。`computeNotAvailableDuration` 从大到小找第一个命中阈值；`updateFaultItem(broker, latency, isolation, reachable)` 在 **`isolation=true` 时用固定 10000ms 查表**（命中 5000 档 → 隔离 10s），用于连接异常/Broker 明确报错；隔离窗口记在 `FaultItem.startTimestamp`，`isAvailable()` 即 `now >= startTimestamp`。`sendLatencyFaultEnable=false` 时 `updateFaultItem` 是**空操作**。

### 3.4 为什么默认关闭 `sendLatencyFaultEnable`

`ClientConfig.sendLatencyEnable` 由系统属性 `rocketmq.client.sendLatencyEnable` 控制，默认 `false`；`MQFaultStrategy` 字段也无初值。源码只能证明默认值，下面是基于行为的工程判断（非官方口径）：

| 维度 | 关闭（默认） | 开启 |
| --- | --- | --- |
| 开销 | 一次「排除上次 Broker」轮转 | 两轮过滤 + 每 Broker `FaultItem` + 可选探测 |
| 故障反应 | 只避让刚刚失败的 | 按延迟历史提前绕开慢节点 |
| 风险 | 低 | 瞬时 GC/慢盘会把健康 Broker 拉黑 2~30s，流量集中放大抖动 |
| 恢复 | 窗口到期自动恢复（`reachable=true`） | 窗口到期 + 探测器成功改回 `reachable`（默认 3s 一轮） |

**边界**：`RemotingException` 的标记取决于探测器开关——`updateFaultItem(..., isolation=true, reachable=!isStartDetectorEnable())`：开启探测器时 `reachable=false`，要等探测器探测成功才改回 `true`；未开启时 `reachable=true`，隔离窗口到期即自动恢复。真正的风险是**探测器线程异常/未启动**（或探测始终失败），`reachable` 长期为 false，第二档 `reachableFilter` 会持续把它排除（第一档 `availableFilter` 只看隔离窗口，窗口过后仍可能选中）。

### 3.5 自定义 `MessageQueueSelector` 与顺序消息

```java
public interface MessageQueueSelector {
    MessageQueue select(final List<MessageQueue> mqs, final Message msg, final Object arg);
}
// 内置 SelectMessageQueueByHash：arg.hashCode() % size，负数取绝对值
```

三个坑：**Selector 拿到的是 clone 的消息**且 topic 已去 namespace（`sendSelectImpl` 里 `cloneMessage` + `withoutNamespace`），改 `msg` 不影响真正发送；**`arg=null` 时内置 Hash Selector 直接 NPE**；**Selector 不负责重试**——`sendSelectImpl` 选一次、发一次，异常直接抛（见 7.3）。

---

## 4. 重试机制

### 4.1 结论

生产端重试有三层，默认都指向「最多 3 次尝试」：同步 `sendDefaultImpl` 外层循环（`1 + retryTimesWhenSendFailed`）、异步 `MQClientAPIImpl#onExceptionImpl`（`retryTimesWhenSendAsyncFailed`）、gRPC `send0` attempt 循环（`maxAttempts`）。**重试默认换 Broker，但不保证换队列；例外是顺序消息（同步 Selector 不重试、异步固定同 Broker）与 gRPC 事务发送（`send(Message, Transaction)` 不重试）——remoting 的事务半消息仍走普通同步 `send`，带重试。**

### 4.2 同步重试的三个数字

| 项 | 值 | 说明 |
| --- | --- | --- |
| `retryTimesWhenSendFailed` | 2 | **额外**重试次数，总尝试 3 次 |
| `sendMsgTimeout` | 3000ms | 三次尝试**共享**的总预算 |
| `sendMsgMaxTimeoutPerRequest` | -1 | 默认不限单次；>0 时给「还有下次重试」的尝试设上限 |

```text
t=0      第 1 次尝试，timeout=3000
t=3000   超时 → costTime=3000，预算耗尽
         下一轮 times=1：timeout < costTime → callTimeout → break
         抛 RemotingTooMuchRequestException("sendDefaultImpl call timeout")
```

**默认配置下，第一次尝试把 3s 用光时，重试根本不会发生。** 想给重试留时间，要么调大 `sendMsgTimeout`，要么把 `sendMsgMaxTimeoutPerRequest` 设为正值（如 1000）。

### 4.3 异步重试

```java
int tmp = curTimes.incrementAndGet();
if (needRetry && tmp <= timesTotal && timeoutMillis > 0) {
    String retryBrokerName = brokerName;                 // 默认同 Broker
    if (topicPublishInfo != null) {
        MessageQueue mqChosen = producer.selectOneMessageQueue(topicPublishInfo, brokerName, false);
        retryBrokerName = instance.getBrokerNameFromMessageQueue(mqChosen);
    }
    request.setOpaque(RemotingCommand.createNewRequestId());
    sendMessageAsync(addr, retryBrokerName, msg, timeoutMillis, ...);
} else { sendCallback.onException(e); }
```

`topicPublishInfo == null`（Selector 路径即顺序消息）时**重试回同一 Broker**，顺序不破坏；其余情况换 Broker。预算耗尽后回调 `onException`，**callback 只调用一次**。

### 4.4 什么不重试

| 场景 | 行为 | 原因 |
| --- | --- | --- |
| 消息校验失败（空 body/超 4MB/topic 非法） | 直接抛 | 重试也不可能成功 |
| 路由不存在 | 直接抛 | 没队列可选 |
| `MQBrokerException` code 不在 `retryResponseCodes` | 抛或返回已有结果 | Broker 明确拒绝（如 `MESSAGE_ILLEGAL`） |
| `InterruptedException` | 立即抛 | 尊重线程中断 |
| oneway | 无重试 | 不等响应 |
| 同步 Selector 发送（顺序消息） | 无重试 | `sendSelectImpl` 单次调用 |
| gRPC 事务消息 | 无重试 | javadoc 明确 `send(Message, Transaction)` 不做 attempt |
| gRPC 消息类型不匹配 topic | 立即失败 | `send0` 里 `acceptMessageTypes` 校验 |

`retryResponseCodes`（`DefaultMQProducer` 字段）：`TOPIC_NOT_EXIST`、`SERVICE_NOT_AVAILABLE`、`SYSTEM_ERROR`、`SYSTEM_BUSY`、`NO_PERMISSION`、`NO_BUYER_ID`、`NOT_IN_CURRENT_UNIT`、`GO_AWAY`。注意它含 `TOPIC_NOT_EXIST`：Broker 返回该 code 时会重试（通常是建 topic 的竞态）；而**客户端本地**没路由时不重试，两者别混。

### 4.5 重试 → 重复 → 幂等

重试必然带来至少一次：请求已到 Broker、响应丢了，客户端重发就多一条。RocketMQ 生产端**没有 Kafka 那样的 PID/序列号去重**，`msgId` 只是标识不是去重依据。

| 重复来源 | 说明 | 兜底 |
| --- | --- | --- |
| 同步重试换 Broker | 第一次实际成功但响应丢失 | 业务幂等键 + 状态机 |
| `FLUSH_DISK_TIMEOUT` 后业务重发 | 消息已写入 | 先查 msgId 或直接幂等 |
| 事务 `UNKNOW` 回查 | 回查与本地提交有时间窗 | `checkLocalTransaction` 查真实状态 |

用业务唯一键做幂等，**不要用 `offsetMsgId`（换 Broker 会变）或 `queueOffset`（重投会变）**。方法论见 [幂等与去重](../distributed-systems/idempotency-and-dedup.md)。

---

## 5. 批量、消息大小与压缩

### 5.1 结论

RocketMQ 的「批量」不是「一个请求带多条独立消息」，而是**把多条消息编码成一个 `MessageBatch` body，当成一条大消息发送**；因此继承单条限制：同 topic、编码后总大小 ≤4MB、不支持延迟/事务、不支持重试 topic。

### 5.2 批量限制

| 限制 | 触发点 | 异常 |
| --- | --- | --- |
| 同 topic | `generateFromList` | `UnsupportedOperationException` |
| 不支持延迟级别 | 同上 | `TimeDelayLevel is not supported for batching` |
| 不支持重试 topic | 同上 | `Retry Group is not supported for batching` |
| 编码后 ≤4MB | `Validators.checkMessage(msgBatch)` | `MQClientException: the message body size over max value` |
| Broker 拒绝重试 group 批量 | `SendMessageProcessor#sendBatchMessage` | `batch request does not support retry group` |

### 5.3 构造源码

```java
MessageBatch msgBatch = MessageBatch.generateFromList(msgs);
for (Message message : msgBatch) {
    Validators.checkMessage(message, this);   // 每条单独校验（单条 ≤4MB）
    MessageClientIDSetter.setUniqID(message);
    message.setTopic(withNamespace(message.getTopic()));
}
msgBatch.setBody(msgBatch.encode());          // 关键：整批编码成一个大 body
```

**边界**：`encode()` 之后整批就是一条消息，`sendDefaultImpl` 再对它查一次 4MB——**批量不突破单条上限，只把 N 次 RPC 变 1 次**。Broker 收到 `MessageExtBatch` 后一次 append 多条，提升的是网络与写入效率，不改变单条语义。

### 5.4 单条 4MB：两侧对齐

| 侧 | 配置 | 默认 | 行为 |
| --- | --- | --- | --- |
| Producer | `maxMessageSize` | 4194304 | 客户端校验 body，超限抛 `MQClientException` |
| Broker | `MessageStoreConfig.maxMessageSize` | 4194304 | Broker 再校验，超限 `MESSAGE_ILLEGAL` |

body 之外还有属性字符串、header、批量编码开销，**有效载荷略小于 4MB**；经验上单条控制在 1MB 内更稳。

### 5.5 压缩

```java
if (msg instanceof MessageBatch) return false;   // batch does not support compressing
if (body.length >= compressMsgBodyOverHowmuch) { // 默认 4KB
    msg.setBody(compressor.compress(body, compressLevel));
    return true;                                  // 置 COMPRESSED_FLAG + 算法 flag
}
```

| 参数 | 默认 | 说明 |
| --- | --- | --- |
| `compressMsgBodyOverHowmuch` | 4096 | 达到阈值才压 |
| `compressType` | ZLIB | 系统属性可改 |
| `compressLevel` | 5 | 1~9 |

**边界**：压缩在客户端、解压在消费端，Broker 只透传 `sysFlag`；**批量不压缩**（不能叠加）；对图片/已压缩包再压几乎无用；`sendKernelImpl` 保存 `prevBody` 并在 `finally` 恢复，避免同一对象被重复压缩。

### 5.6 大消息怎么办

| 方案 | 做法 | 代价 |
| --- | --- | --- |
| 对象存储 + 引用 | 消息只带 key、大小、校验和 | 多一次对象存储读写与一致性处理 |
| 拆分 | 按主键切多条，消费端聚合 | 聚合状态与顺序要自己保证 |
| 调大上限 | 同步调 producer/broker/消费端 | 重传成本、页缓存压力、OOM 风险 |

多数「必须 4MB 以上」是设计问题（把文件/大 JSON 塞进消息），先问清需求。

---

## 6. 超时、阻塞与 oneway

`sendMsgTimeout` 是**整次 `send` 调用的预算**，所有尝试共享；`sendKernelImpl` 与底层 RPC 拿的是「剩余时间」。所以「3s + 2 次重试」默认不会变 9s，反而可能一次都不重试。

### 6.1 三处账本

| 位置 | 用的时间 |
| --- | --- |
| `sendDefaultImpl` | `timeout - costTime`，`timeout < costTime` 直接 `callTimeout` |
| `sendKernelImpl` | `timeout - costTimeSync/Async` |
| `MQClientAPIImpl#sendMessage` | `timeoutMillis - cost` |

Broker 侧还有线程池排队 + 落盘 + 主从同步，**客户端超时 ≠ Broker 没处理**。

### 6.2 异步背压

| 参数 | 默认 | 说明 |
| --- | --- | --- |
| `enableBackpressureForAsyncMode` | false | 关闭时信号量不参与 |
| `backPressureForAsyncSendNum` | 10000 | 在途请求上限，构造时最小抬到 10 |
| `backPressureForAsyncSendSize` | 100MB | 在途字节上限，最小抬到 1MB |
| `AsyncSenderExecutor` | core=max=CPU，队列 50000 | 异步发送线程池 |

开启后先 `semaphoreAsyncSendNum.tryAcquire(timeout-cost)`，再 `semaphoreAsyncSendSize.tryAcquire(msgLen, timeout-cost)`；任一失败回调 `RemotingTooMuchRequestException`，**消息不进入发送队列**。线程池拒绝时：开了背压则当前线程直接执行，否则抛 `MQClientException("executor rejected")`。

### 6.3 oneway

| 维度 | 语义 |
| --- | --- |
| 返回值 | 无 |
| 重试 | 无（`timesTotal=1`） |
| 失败感知 | 无；连接断开/拒写/磁盘满都静默丢 |
| 吞吐 | 最高（不等 RTT） |
| 适用 | 可丢弃的日志、埋点 |

oneway 的「成功」只代表写进本地 TCP 缓冲；它省掉的不只是等待，还有错误处理能力。

---

## 7. 顺序消息的生产端

### 7.1 结论

RocketMQ 的顺序是**队列级**：Broker 用队列锁保证写入顺序，消费端用 `MessageListenerOrderly` 保证单队列串行。生产端只需保证**同一业务 key 永远落同一队列**——`MessageQueueSelector` + 业务 key，或全局顺序时只用单队列。

### 7.2 三种写法

```java
// ① 按订单号 hash（最常用）
producer.send(msg, (mqs, m, arg) -> mqs.get(Math.floorMod(arg.hashCode(), mqs.size())), orderId);
// ② 内置 Hash Selector：arg.hashCode() % size
producer.send(msg, new SelectMessageQueueByHash(), orderId);
// ③ 指定队列（全局顺序/灰度）
producer.send(msg, new MessageQueue("OrderTopic", "broker-a", 0));
```

| 写法 | 有序范围 | 代价 |
| --- | --- | --- |
| key hash 多队列 | 同一 key 有序 | 热 key 倾斜；队列数变化改映射 |
| 单队列 | 全局有序 | 吞吐 = 单队列；无法扩展 |

### 7.3 关键事实：同步顺序发送不重试

```java
mq = selector.select(messageQueueList, userMessage, arg);   // 选一次
...
return this.sendKernelImpl(msg, mq, communicationMode, sendCallback, null, timeout - costTime);
```

- 只选一次、只发一次，任何 `RemotingException` / `MQBrokerException` **直接抛给调用方**；
- 有意设计：换队列就破坏「同 key 同队列」，宁可失败也不破坏顺序；
- 异步 Selector 发送把 `topicPublishInfo=null` 传进 `MQClientAPIImpl`，重试时**回同一 Broker、同一 queueId**，顺序不破坏，但也没有故障转移。

**实践**：顺序消息的失败重试由业务做，重试时用同一个 key 重新走 selector；消费端必须幂等。

### 7.4 队列数变化会破坏顺序

```text
队列数 4 → 5，orderId=1002：hash % 4 = 2，hash % 5 = 0
→ 同一订单的新消息去了另一个队列，消费端并行处理，顺序失效
```

| 方案 | 做法 | 代价 |
| --- | --- | --- |
| 预留队列数 | 按峰值建足，尽量不扩 | 队列过多增加元数据与消费线程 |
| 停写迁移 | 扩容期停写，消费完旧队列再切 | 有停机窗口 |
| 业务双读 | 新旧队列同时消费，按 key 聚合排序 | 实现复杂，需要版本号/时间戳 |

生产端只是第一环，Broker 队列锁与消费端有序消费见 [架构与消息流转](architecture-and-message-flow.md)、[消费者与重平衡](consumer-and-rebalance.md)、[事务与顺序消息](transaction-and-ordered-messages.md)。

---

## 8. 事务消息的生产端

### 8.1 结论

事务消息 = **半消息 + 本地事务 + commit/rollback + 定时回查**：先发一条对消费者不可见的半消息，Broker 确认后才执行本地事务，再按结果发 commit/rollback；Broker 长时间没收到最终状态就反向回查生产者。

### 8.2 API

```java
TransactionMQProducer producer = new TransactionMQProducer("order-tx-producer");
producer.setNamesrvAddr("127.0.0.1:9876");
producer.setTransactionListener(new TransactionListener() {
    public LocalTransactionState executeLocalTransaction(Message msg, Object arg) {
        try { orderService.createOrder(msg, arg); return LocalTransactionState.COMMIT_MESSAGE; }
        catch (Exception e) { return LocalTransactionState.ROLLBACK_MESSAGE; }
    }
    public LocalTransactionState checkLocalTransaction(MessageExt msg) {
        return orderService.exists(msg.getKeys())
            ? LocalTransactionState.COMMIT_MESSAGE : LocalTransactionState.ROLLBACK_MESSAGE;
    }
});
producer.start();
TransactionSendResult result = producer.sendMessageInTransaction(msg, orderId);
```

`result.getLocalTransactionState()` 是本地事务结果，不是 Broker 的最终状态。

### 8.3 发送内核做了什么

① 清掉 `delayTimeLevel`（事务消息不支持延迟），`Validators.checkMessage`；② 加属性 `TRAN_MSG=true`、`PRODUCER_GROUP`，走**普通 `send(msg)`**（同步、带重试）发半消息；③ `SEND_OK` 才执行 `executeLocalTransaction`，返回 `null` 按 `UNKNOW`，抛异常保持 `UNKNOW`；④ `FLUSH_DISK_TIMEOUT` / `FLUSH_SLAVE_TIMEOUT` / `SLAVE_NOT_AVAILABLE` 直接把状态置 **`ROLLBACK_MESSAGE`**（半消息可靠性存疑，选择回滚）；⑤ `endTransaction` 映射为 `TRANSACTION_COMMIT_TYPE` / `ROLLBACK_TYPE` / `NOT_TYPE`，通过 **`endTransactionOneway`（oneway，超时 `sendMsgTimeout`）** 发出；⑥ 返回 `TransactionSendResult`。`endTransaction` 失败只打 warn，**不重试**，靠回查兜底。

### 8.4 回查机制与参数

| 项 | 默认 | 说明 |
| --- | --- | --- |
| Broker `transactionTimeOut` | 6000ms | 半消息超时未决进入回查候选 |
| Broker `transactionCheckInterval` | 30000ms | 回查扫描周期 |
| Broker `transactionCheckMax` | 15 | 最多回查次数，超后丢弃并告警 |
| Producer `checkThreadPoolMinSize/MaxSize` | 1 / 1 | 回查线程池（可 `setExecutorService`） |
| Producer `checkRequestHoldMax` | 2000 | 回查请求队列 |

链路：Broker 的 `TransactionalMessageCheckService` 扫到超时半消息 → 向 producer group 发 `CHECK_TRANSACTION_STATE` → `MQClientInstance` 找 producer → `checkTransactionState` 提交 `checkExecutor` → `checkLocalTransaction` → 再用 `endTransactionOneway` 回写。

**边界**：回查只保证「最终问出结果」，不保证「一定问得到」——生产者下线、回查 15 次耗尽、一直返回 `UNKNOW`，半消息会一直不可见直到被丢弃。事务消息仍需业务对账，不是 100% 可靠的两阶段提交。

### 8.5 常见错误

| 错误 | 后果 | 正确做法 |
| --- | --- | --- |
| 先做本地事务再发半消息 | 本地成功、半消息失败 → 不一致 | 严格「半消息成功 → 本地事务」 |
| `executeLocalTransaction` 吞异常返回 COMMIT | 本地失败但消息被提交 | 只在本地真正提交后返回 COMMIT |
| 返回 `null` | 按 `UNKNOW` 进入回查 | 显式返回三态 |
| `checkLocalTransaction` 查缓存 | 回查与 DB 不一致 | 查 DB 真实状态 |
| `FLUSH_DISK_TIMEOUT` 当成功 | 半消息可能丢，本地已提交 | 按代码逻辑回滚 + 业务补偿 |
| `endTransaction` 失败不处理 | 半消息悬挂 | 记 transactionId、监控回查量 |
| 用事务消息做跨多 MQ | 只覆盖 RocketMQ | 跨系统用本地消息表/Outbox |

### 8.6 本地消息表 vs 事务消息

详细的决策表放在 11.1：本地消息表靠「业务表与消息表同库事务」保证原子性，通用、可跨 MQ、吞吐更高；事务消息靠「半消息 + 本地事务 + 回查」，只在 RocketMQ 内闭环、两阶段开销更大。机制细节见 [事务与顺序消息](transaction-and-ordered-messages.md)。

### 8.7 gRPC 事务差异

```java
Transaction tx = producer.beginTransaction();
try { producer.send(message, tx); tx.commit(); }
catch (Exception e) { tx.rollback(); }
```

没有显式「半消息」概念；`commit/rollback` 的 javadoc 明确「**即使抛异常，操作也可能已成功**」；回查由 `TransactionChecker#check(MessageView)` 返回 `COMMIT/ROLLBACK/UNKNOWN`；事务发送**不自动重试**。

---

## 9. 消息轨迹

### 9.1 结论

轨迹是生产者/消费者的**旁路埋点**：通过 `SendMessageHook` 采集「谁在何时把什么消息发到哪个 Broker、耗时多少、成功与否」，异步批量写入内部 topic `RMQ_SYS_TRACE_TOPIC`。默认关闭。

### 9.2 开启与结构

```java
DefaultMQProducer producer = new DefaultMQProducer("order-producer", true, null); // 显式开启
// 或 producer.setEnableTrace(true);
```

5.x 的 `ClientConfig.enableTrace` 默认 `false`，`new DefaultMQProducer(group)` 不会开启；`start()` 里为真才创建 `AsyncTraceDispatcher` 并注册 `SendMessageTraceHookImpl` / `EndTransactionTraceHookImpl`。

| 结构 | 关键字段 |
| --- | --- |
| `TraceContext` | `traceType`、`time`、`groupName`、`costTime`、`isSuccess`、`requestId`、`traceBeans` |
| `TraceBean` | `topic`、`msgId`、`offsetMsgId`、`tags`、`keys`、`storeHost`、`clientHost`、`retryTimes`、`msgType`、`transactionState` |
| `TraceType` | `Pub`、`Recall`、`SubBefore`、`SubAfter`、`EndTransaction` |

一条普通消息通常有生产端 1 条 `Pub`、消费端 `SubBefore` + `SubAfter`。

### 9.3 对吞吐的影响

| 成本 | 说明 |
| --- | --- |
| 额外消息 | 每次生产多 1 条；消费多 2 条 |
| 线程/队列 | 独立线程 + 两个 `ArrayBlockingQueue`（各 2048） |
| 批量/丢弃 | `traceMsgBatchNum` 默认 10（构造时 `min(batchNum, 20)`）；队列满时 `offer` 失败、`discardCount++`，**轨迹会丢** |

QPS 1 万、每条 1 条 Pub trace，就是额外的 1 万 QPS 写入；与业务共用 Broker 会挤占页缓存。**实践**：排障期开启，或独立 trace topic + 独立 Broker，并监控 `discardCount`。gRPC 无内置 TraceDispatcher，通常接 OpenTelemetry（`ProducerImpl#send0` 注释明确它是 OTel 插桩入口）。

---

## 10. 5.x gRPC 客户端实践

### 10.1 构建与默认值

```java
ClientConfiguration conf = ClientConfiguration.newBuilder()
    .setEndpoints("proxy-a:8081;proxy-b:8081")   // 多 Proxy 用分号分隔
    .setRequestTimeout(Duration.ofSeconds(3))    // 单次 RPC，默认 3s（SSL 默认开启）
    .build();
Producer producer = provider.newProducerBuilder()
    .setClientConfiguration(conf).setTopics("OrderTopic").setMaxAttempts(3).build();
```

`ClientConfigurationBuilder` 默认：`requestTimeout=3s`、`sslEnabled=true`、`maxStartupAttempts=3`、`namespace=""`、`virtualThreadsEnabled=false`。`maxStartupAttempts` 只管**启动**，与发送重试无关。

### 10.2 结果与异常

`Producer` javadoc 明确：只承诺 **at-least-once**，可能重复但不会丢；同步 `send` 不返回直到拿到确定结果。异常是 `ClientException`，底层常为 `StatusRuntimeException`（`DEADLINE_EXCEEDED` / `UNAVAILABLE` / `RESOURCE_EXHAUSTED`）。`SendReceipt` 只有 `getMessageId()` 与 `getRecallHandle()`。

### 10.3 消息类型

| 类型 | 构造 | 约束 |
| --- | --- | --- |
| 普通 | topic/body/tag/keys | — |
| 顺序 | `setMessageGroup("order-1001")` | topic 必须 FIFO；同 group 固定同队列 |
| 定时 | `setDeliveryTimestamp(epochMillis)` | 5.x 支持任意时间 |
| 事务 | `beginTransaction` + `send(msg,tx)` + `commit/rollback` | 需 `TransactionChecker`，不重试 |

FIFO 队列选择：

```java
// PublishingLoadBalancer#takeMessageQueueByMessageGroup
long hashCode = Hashing.sipHash24().hashBytes(messageGroup.getBytes(UTF_8)).asLong();
return messageQueues.get(LongMath.mod(hashCode, messageQueues.size()));
```

注意：gRPC 用 **SipHash-2-4**，remoting 内置 `SelectMessageQueueByHash` 用 **`arg.hashCode()`**——同一个业务 key 在两套 SDK 上算出的队列不同，迁移后顺序不保证还在原队列。

### 10.4 重试与超时的真实语义

```java
List<MessageQueueImpl> candidates = null == messageGroup
    ? result.takeMessageQueues(isolated, getRetryPolicy().getMaxAttempts())
    : Collections.singletonList(result.takeMessageQueueByMessageGroup(messageGroup));
send0(future0, topic, messageType, candidates, messages, 1);
```

- **候选一次算好**：普通消息按轮转取「每个 Broker 一个队列」，最多 `maxAttempts` 个，排除已隔离 endpoint；FIFO 只有 1 个候选；**每次 attempt 换下一个**：`candidates.get(IntMath.mod(attempt - 1, candidates.size()))`。
- **失败立即重试**，但 `TooManyRequestsException` 按 `ExponentialBackoffRetryPolicy` 延迟后重试；失败会 `isolate(endpoints)`，但 candidates 在本轮发送前已一次生成，isolate 只影响**下一次**候选生成，本轮仍按预生成列表取模轮转（候选数少于 `maxAttempts` 时会重复使用同一 endpoint）。
- **`attempt >= maxAttempts`** 时 `future0.setException(t)`；每次 RPC 受 `requestTimeout` 约束，最坏总耗时约 `maxAttempts × requestTimeout`（3×3s=9s），不是 3s。

### 10.5 与 remoting 的差异（迁移必看）

| 维度 | remoting | gRPC | 影响 |
| --- | --- | --- | --- |
| 重试 | 2 次额外，共 3 次 | 3 次总尝试 | 配置项含义不同 |
| 超时 | 3s 总预算、重试共享 | 3s/次，总耗时随 attempt 增长 | 超时要重估 |
| 节奏 | 立即 | 立即；限流退避 | 限流场景不同 |
| 队列 | 可自定义 Selector | 不可；FIFO 用 group 哈希 | 路由逻辑要重写 |
| 批量/oneway | 有 / 有 | 无 / 无 | 业务层补 |
| 消息 ID | msgId + offsetMsgId | messageId（Proxy 生成） | 幂等键要调整 |

### 10.6 部署注意

gRPC 只认 Proxy endpoint（默认 8081），5.x Broker 需 `--enable-proxy` 或独立 `mqproxy`；4.x 服务端不支持；多 Proxy 用分号（`;`）分隔并做端点隔离；`sslEnabled=true` 默认开启，内网明文要显式关闭并对齐 Proxy。新业务/多语言优先 gRPC；存量 4.x、需要 Selector/批量/oneway/`offsetMsgId` 的系统继续 remoting。

---

## 11. 最佳实践、异常清单与参数速查

### 11.1 生产端可靠性三件事

1. **必须检查 `SendResult`**：`SEND_OK` 之外三态都是「结果不确定」；异步必须处理 callback/Future 异常。
2. **失败落库**：写 `send_fail` 表（topic、msgId、body、异常、次数），补偿任务重发；只打日志等于丢消息。
3. **幂等键来自业务**：订单号/支付单号 + 状态机；不要用 `offsetMsgId`/`queueOffset`。

| 方案 | 一致性 | 复杂度 | 适用 |
| --- | --- | --- | --- |
| 同步 send + 失败落库 + 补偿 | 最终一致 | 低 | 大多数业务 |
| 本地消息表（Outbox） | 最终一致（同库事务） | 中 | 跨 MQ、强审计 |
| 事务消息 | 最终一致（半消息+回查） | 中高 | 只用 RocketMQ |
| 同步 send + 对账 | 最终一致（兜底） | 中 | 资金/订单 |

### 11.2 `sendLatencyFaultEnable` 决策

Broker 少、网络稳定时保持默认关闭；大集群、长尾明显时开启，并同时开 `startDetectorEnable=true`（3s 探测一轮）——开启后 `RemotingException` 会把 Broker 标 `reachable=false`，依赖探测器恢复，探测器线程异常/未启动会让它长期不可达；无法接受误隔离就关闭，用业务超时与重试控制；开启后监控隔离次数与恢复时间。

### 11.3 批量与吞吐

批量提升的是 RPC 次数而非 Broker 写入次数；单批 ≤4MB，建议 100~500 条或 1MB 左右。`DefaultMQProducer` 线程安全，用业务线程池并发 `send`；同步 TPS ≈ 并发数 / 平均 RT。多实例同 group 可分摊，别共用 `instanceName`。

### 11.4 连接复用坑

全进程单例，别每次 `new DefaultMQProducer`（线程/连接泄漏、启动慢）；多个 producer 别共用 group（`registerProducer` 会失败），要么独立 group 要么共享实例；`instanceName` 显式唯一，避免 clientId 撞车；退出前 `shutdown`（`finally` / `@PreDestroy`），否则在途丢失；NameServer 配多个地址，避免单点。

### 11.5 常见异常

| 异常/文案 | 典型原因 | 处理 |
| --- | --- | --- |
| `RemotingTooMuchRequestException: sendDefaultImpl call timeout` | 总预算耗尽（含重试） | 调大 `sendMsgTimeout` 或设 `sendMsgMaxTimeoutPerRequest` |
| `... tryAcquire semaphoreAsyncNum timeout` | 异步背压满 | 降速/扩容，调背压阈值 |
| `No route info of this topic` | topic 未建、NameServer 不通、自动建关闭 | 预建 topic、查 9876 |
| `Send [3] times, still failed...` | 重试耗尽 | 看 cause：连接/超时/Broker code |
| `The producer service state not OK` | 未 start / 已 shutdown | 检查生命周期 |
| `MQBrokerException: SYSTEM_BUSY` | Broker 忙 | 降速、扩容、查队列长度 |
| `MQBrokerException: MESSAGE_ILLEGAL` | 消息过大/属性非法 | 对齐 4MB |
| `RemotingConnectException` / `RemotingTimeoutException` | 连不上 / 未在预算内响应 | 查网络、Broker 负载 |
| gRPC `ClientException(DEADLINE_EXCEEDED / UNAVAILABLE)` | 单次 RPC 超时 / Proxy 不可用 | 调 `requestTimeout`、多 endpoint |

### 11.6 参数速查（remoting）

| 参数 | 默认 |
| --- | --- |
| `sendMsgTimeout` | 3000 |
| `sendMsgMaxTimeoutPerRequest` | -1 |
| `retryTimesWhenSendFailed` / `AsyncFailed` | 2 / 2 |
| `retryAnotherBrokerWhenNotStoreOK` | false |
| `compressMsgBodyOverHowmuch` / `Level` / `Type` | 4096 / 5 / ZLIB |
| `maxMessageSize` | 4194304 |
| `defaultTopicQueueNums` | 4 |
| `enableTrace` / `enableBackpressureForAsyncMode` | false / false |
| `pollNameServerInterval` / `heartbeatBrokerInterval` | 30000 / 30000 |

gRPC：`requestTimeout=3s`、`maxAttempts=3`、`maxStartupAttempts=3`、`sslEnabled=true`。

---

## 12. 高频追问集

**Q1：`sendMsgTimeout=3000` 是单次还是整次？** 整次 `send` 的预算。`sendDefaultImpl` 用 `beginTimestampFirst` 算 `costTime`，每次拿 `timeout - costTime`；耗尽抛 `RemotingTooMuchRequestException`。gRPC 相反，`requestTimeout` 是单次 RPC，总耗时约 `maxAttempts × requestTimeout`。

**Q2：`retryTimesWhenSendFailed=2` 是发 2 次还是 3 次？** 3 次，`timesTotal = 1 + retryTimes`。gRPC `maxAttempts=3` 是总次数，字面不同结果相同。

**Q3：重试会换 Broker 吗？换队列吗？** 同步换 Broker（排除 `lastBrokerName`；开启 `sendLatencyFaultEnable` 时 `resetIndex` 才随机化游标）；异步也换，但 `topicPublishInfo=null`（顺序路径）时回同一 Broker。**换不换队列不保证**。

**Q4：`MQFaultStrategy` 为什么默认关闭？** 默认只做一次「排除上次失败」轮转，开销最小；开启要维护延迟统计与隔离窗口，慢节点可能被误杀导致流量集中，且不可达标记需探测器才能恢复。Broker 少的集群收益不明显。

**Q5：顺序消息失败会重试吗？** 同步不会：`sendSelectImpl` 只选一次、发一次，异常直接抛。异步 Selector 发送在同一 Broker、同一队列重试，不换队列，顺序不破坏但没有故障转移。重试责任在业务。

**Q6：批量上限为什么是 4MB？** `MessageBatch.encode()` 把多条编码成一个大 body，再走普通消息校验 `body.length <= maxMessageSize`。批量不突破单条上限，只把 N 次 RPC 合成一次；且必须同 topic、不支持延迟/事务/重试 topic。

**Q7：oneway 会丢吗？** 会。只写进 socket 缓冲，不等响应、不重试、不感知拒写/磁盘满，只适合可丢弃数据。

**Q8：异步背压怎么实现？** 开关 `enableBackpressureForAsyncMode`（默认 false）；开启后用 `semaphoreAsyncSendNum`（默认 10000，最小 10）与 `semaphoreAsyncSendSize`（默认 100MB，最小 1MB）在提交前 `tryAcquire`，拿不到回调 `RemotingTooMuchRequestException`，消息不入队。

**Q9：事务回查何时触发？** Broker 每 `transactionCheckInterval=30s` 扫一次，半消息超 `transactionTimeOut=6s` 未决就发 `CHECK_TRANSACTION_STATE`；最多 `transactionCheckMax=15` 次。生产者用 `checkExecutor`（默认 1 线程、队列 2000）执行 `checkLocalTransaction`。

**Q10：`FLUSH_DISK_TIMEOUT` 算成功吗？** 算「已写入 leader、刷盘超时」。默认不重试、直接返回；当失败重发会产生重复。按「结果不确定」处理，靠幂等/对账。

**Q11：gRPC 重试与 remoting 的本质区别？** gRPC 是 `maxAttempts` 总次数、每 attempt 换一个候选队列（每 Broker 一个）、失败即隔离 endpoint、限流时退避；remoting 是 `1+retryTimes`、重新轮转、无 endpoint 隔离。gRPC 的 `requestTimeout` 按次计，总耗时更长。

**Q12：gRPC 怎么保证顺序？** topic 必须 FIFO，发送时 `setMessageGroup`；客户端用 SipHash-2-4 把 group 固定到一个队列，重试候选也只有这一个。与 remoting 的 `arg.hashCode()` 算法不同，迁移后队列映射会变。

**Q13：生产端怎么做到不丢？** `SendResult` 必须校验；失败落库 + 补偿；关键链路用本地消息表/事务消息；消费端幂等 + 对账。配置只能降低概率，消灭不了「客户端超时但 Broker 已写入」「全副本掉电」这类窗口。完整清单见 [可靠性与运维](reliability-operations-and-selection.md)。

---

## 13. 参考资料

官方文档：下载页（5.5.1，2026-08-20）<https://rocketmq.apache.org/download/>；5.x SDK 概览（remoting vs gRPC 边界）<https://rocketmq.apache.org/zh/docs/sdk/01overview/>；5.x 快速开始（Docker Compose + Proxy 8081 + gRPC 示例）<https://rocketmq.apache.org/docs/quickStart/03quickstartWithDockercompose/>；用户指南 <https://rocketmq.apache.org/docs/>。

源码锚点（`apache/rocketmq` master，remoting）：

- `producer/DefaultMQProducer.java`：`send`/`sendOneway`、`sendMsgTimeout=3000`、`retryTimesWhenSendFailed/AsyncFailed=2`、`compressMsgBodyOverHowmuch=4096`、`maxMessageSize=4MB`、`defaultTopicQueueNums=4`、`retryResponseCodes`、`batch()`
- `impl/producer/DefaultMQProducerImpl.java`：`start(boolean)`、`tryToFindTopicPublishInfo`、`sendDefaultImpl`、`sendKernelImpl`、`tryToCompressMessage`、`sendSelectImpl`、`sendMessageInTransaction`、`endTransaction`、`checkTransactionState`、`initTransactionEnv`
- `impl/producer/TopicPublishInfo.java`（5.x 从 `producer/` 移入）：`sendWhichQueue`、`selectOneMessageQueue`
- `impl/factory/MQClientInstance.java`：`start`、`startScheduledTask`、`updateTopicRouteInfoFromNameServer`、`topicRouteData2TopicPublishInfo`
- `latency/MQFaultStrategy.java`：`latencyMax` / `notAvailableDuration`、`selectOneMessageQueue`、`updateFaultItem`；`latency/LatencyFaultToleranceImpl.java`：`FaultItem#isAvailable`
- `common/ThreadLocalIndex.java`：`incrementAndGet`、`reset`
- `impl/MQClientAPIImpl.java`：`sendMessage`、`sendMessageSync`、`sendMessageAsync`、`onExceptionImpl`
- `producer/MessageQueueSelector.java`、`selector/SelectMessageQueueByHash.java`、`producer/TransactionMQProducer.java`、`TransactionListener.java`
- `trace/AsyncTraceDispatcher.java`、`TraceBean.java`、`TraceType.java`
- `common/.../message/MessageBatch.java`：`generateFromList`、`encode`；`MessageClientIDSetter.java`：`setUniqID`
- `common/BrokerConfig.java`：`transactionTimeOut=6000`、`transactionCheckInterval=30000`、`transactionCheckMax=15`、`autoCreateTopicEnable=true`
- `store/.../config/MessageStoreConfig.java`：`maxMessageSize=4MB`；`broker/.../processor/SendMessageProcessor.java`：`sendBatchMessage`

源码锚点（`apache/rocketmq-clients` master，gRPC）：

- `java/client-apis/.../apis/producer/Producer.java`：`send`、`sendAsync`、`send(Message, Transaction)`、at-least-once javadoc；`ProducerBuilder.java`：`setMaxAttempts`、`setTransactionChecker`
- `.../producer/Transaction.java`、`TransactionChecker.java`、`TransactionResolution.java`
- `.../message/MessageBuilder.java`：`setMessageGroup`、`setDeliveryTimestamp`
- `.../ClientConfigurationBuilder.java`：`requestTimeout=3s`、`sslEnabled=true`、`maxStartupAttempts=3`
- `java/client/.../impl/producer/ProducerImpl.java`：`send`、`send0`、`onFailure`；`PublishingLoadBalancer.java`：`takeMessageQueueByMessageGroup`（SipHash-2-4）、`takeMessageQueues`

未核实项：

1. `sendLatencyFaultEnable` 默认关闭的**官方动机**：源码只证明默认值与行为，3.4 的「为什么」是工程推断。
2. **Broker 端批量条数上限**：`MessageBatch` / `sendBatchMessage` 中未发现硬编码条数限制，正文不写具体条数。
3. **gRPC 客户端单条消息的本地大小校验**：`ClientConfiguration` / `ProducerBuilder` 无 `maxMessageSize` 类配置，正文只写「服务端 4MB 仍生效」，未断言客户端是否本地拦截。
4. **5.5.1 tag 与 master 的行级差异**：master 的 `pom.xml` 版本号落后于发布页（5.3.3），本文以文件内容为准，若 tag 有调整需按 tag 复核 `DefaultMQProducerImpl` 与 `ClientConfig`。

---

## 附：一页速记

1. **两套 SDK**：remoting（NameServer+Broker，兼容 4.x/5.x）与 gRPC（Proxy 8081，仅 5.x），API 不兼容。
2. **启动**：`DefaultMQProducerImpl#start` → 共享 `MQClientInstance` → 注册 producer → Netty/拉取/重平衡/定时任务（路由 30s、心跳 30s）→ 预热路由 → 心跳。
3. **发送循环**：校验 → 找路由（缺失用默认 topic 模板兜底）→ `selectOneMessageQueue`（轮转+排除 lastBroker）→ `sendKernelImpl`（uniqID/压缩/请求头）→ SYNC/ASYNC/ONEWAY → 按异常或 `SendStatus` 决定继续。
4. **超时账本**：`sendMsgTimeout=3000` 是整次 send 总预算、重试共享；`sendMsgMaxTimeoutPerRequest=-1`；第一次超时可能吞掉全部预算。
5. **重试**：同步 `1+2=3` 次、异步 2 次额外重试（共 3 次尝试）、gRPC `maxAttempts=3`；默认换 Broker、不保证换队列；校验失败/路由缺失/不可重试 code/中断/oneway/顺序同步/事务 gRPC 都不重试。
6. **队列选择**：`ThreadLocalIndex` 每线程随机起点轮转；`MQFaultStrategy` 三档过滤（available → reachable → 无过滤）；`sendLatencyFaultEnable` 默认 false；延迟阈值 50/100/550/1800/3000/5000/15000ms，隔离 0~30s。
7. **顺序消息**：Selector + 业务 key → 同 key 同队列；同步失败不重试；队列数变化破坏映射；全局顺序 = 单队列。
8. **事务消息**：半消息（`TRAN_MSG=true`）→ 本地事务 → `END_TRANSACTION` oneway；`FLUSH_*` 直接回滚；回查 6s/30s/15 次；gRPC 用 `Transaction` + `TransactionChecker`，不自动重试。
9. **批量/大小/压缩**：`MessageBatch` 编码成一条大消息，同 topic、总 ≤4MB、不支持延迟/事务/重试 topic；单条 4MB 两侧对齐；压缩阈值 4KB、ZLIB level 5、批量不压缩。
10. **轨迹**：默认关；`AsyncTraceDispatcher` 批量 10（上限 20）、队列 2048、满则丢；每条生产多 1 条、消费多 2 条。
11. **gRPC**：`requestTimeout=3s/次`、`maxAttempts=3`、立即重试（限流退避）、按 Broker 轮转并隔离失败 endpoint；FIFO 用 SipHash-2-4；无 Selector/批量/oneway。
12. **可靠性**：`SendResult` 三态校验 + 失败落库 + 补偿 + 业务幂等 + 对账；本地消息表通用，事务消息只在 RocketMQ 内闭环。

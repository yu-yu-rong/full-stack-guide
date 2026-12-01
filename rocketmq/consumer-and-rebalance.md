# RocketMQ 消费者、负载均衡与消费进度

> 一句话概括：RocketMQ 的 PushConsumer 本质是「客户端长轮询 + 本地缓存 + 线程池回调」，rebalance 由每个客户端**各自**按同一份消费者列表独立计算、没有组协调器，位点在集群模式下每 5 秒上报 Broker、广播模式下落本地文件——理解这三件事，就能解释「为什么会重复消费」「为什么顺序消费会卡住」「为什么新消费组收不到历史消息」，以及 5.x 为什么要把消费改成 Broker 侧 POP。

预计阅读时间：大约 85 分钟

所属主题：[RocketMQ 常见面试题总结](summary.md)

**版本基线**：Apache RocketMQ **5.5.x（最新 5.5.1，2026-08-20 发布）**。remoting 客户端（`DefaultMQPushConsumer` / `DefaultMQPullConsumer`）与 5.x gRPC 客户端（`PushConsumer` / `SimpleConsumer`，经 Proxy 走 POP）并存。文中默认值与源码锚点已对照 apache/rocketmq `rocketmq-all-5.5.1` 源码（`DefaultMQPushConsumer`、`DefaultMQPushConsumerImpl`、`PullMessageService`、`RebalanceService`、`RebalanceImpl`、`RebalancePushImpl`、`ConsumeMessageConcurrentlyService`、`ConsumeMessageOrderlyService`、`RemoteBrokerOffsetStore`、`LocalFileOffsetStore`、`MQClientInstance`、`ClientConfig`、`AbstractSendMessageProcessor`、`PopMessageProcessor`）与官方文档核实；未逐行核验的点集中在文末「未核实项」。5.5.0 的 Lite Mode / LiteTopic（RIP-83）是面向 AI 会话的新消息模型，不改变本文主消费模型。

---

## 0. 阅读路线

| 读者 | 建议阅读 | 关注点 |
| --- | --- | --- |
| 初级 / 刚接触 | 1、2.1~2.2、5.1、6.1~6.2、12 | Push 与 Pull 的关系、消费代码怎么写、失败会怎样 |
| 中级 / 日常开发 | 全部，重点 2.3、3.2~3.4、5.1~5.3、6.3~6.4、7.2~7.5、8 | rebalance 全流程、流控三闸门、重试与死信、位点语义 |
| 高级 / 面试与排障 | 3.5、3.7、4、5.3、7.7、11 | 重复消费窗口、队列转让、顺序锁、位点损坏与重置 |
| 资深 / 架构选型 | 1.3、3.6、9、10、11 | 4.x 与 5.x 消费模型取舍、POP 的代价、迁移路径 |

本主题相关专题：[架构与消息流转](architecture-and-message-flow.md)、[存储引擎](storage-engine-commitlog-and-consumequeue.md)、[生产者与发送](producer-and-message-sending.md)、[事务与顺序消息](transaction-and-ordered-messages.md)、[延迟消息、重试与过滤](delay-retry-and-filtering.md)、[可靠性与选型](reliability-operations-and-selection.md)。

目录：

1. 消费模型：Push 与 Pull、集群与广播
2. 启动与拉取：后台线程与流控
3. Rebalance：没有协调器的「各自为政」
4. 队列分配与 Broker 路由
5. 消费执行：并发、顺序与超时
6. 消费结果：成功、重试与死信
7. 消费进度：位点存在哪、从哪开始
8. 消费幂等与重复来源
9. 5.x 新消费模型：POP、PushConsumer 与 SimpleConsumer
10. 消费限流与治理
11. 边界与排查
12. 高频追问集
13. 参考资料
14. 附：一页速记

---

## 1. 消费模型：Push 与 Pull、集群与广播

### 1.1 「Push」是长轮询的封装

**结论**：RocketMQ 只有 Pull。`DefaultMQPushConsumer` 是「用起来像 Push」的客户端：后台单线程不断发拉取请求，Broker 无消息时把请求挂起（长轮询），消息到达或超时才返回；客户端把消息放进 `ProcessQueue`，再投递给消费线程池执行回调。

**机制**：入口是 `DefaultMQPushConsumerImpl#pullMessage(PullRequest)`，最终调用 `pullKernelImpl(..., BROKER_SUSPEND_MAX_TIME_MILLIS = 15000, CONSUMER_TIMEOUT_MILLIS_WHEN_SUSPEND = 30000, CommunicationMode.ASYNC, pullCallback)`——Broker 最多挂起 15s、客户端请求超时 30s、异步回调。请求 `sysFlag` 的 `suspend` 位写死 `true`（`PullSysFlag.buildSysFlag(...)` 第二个参数），这就是长轮询开关。

拉取结果由匿名 `PullCallback` 处理：`FOUND` 时 `processQueue.putMessage(...)` 写本地缓存，再 `consumeMessageService.submitConsumeRequest(...)` 投递线程池；随后**立刻**把同一个 `PullRequest` 重新入队，形成自驱动循环。所以「Push 的实时性」= 15s 挂起内新消息立即可返回 + `pullInterval` 默认 0 的零间隔循环。

为什么不做真推送：Broker 不必维护每个消费者的连接状态与消费能力，慢消费者拖不垮 Broker；客户端缓存 + 线程池把「拉多快」与「消费多快」解耦——这正是流控（2.3）存在的原因。

**边界/代价**：回调里长时间阻塞会占住消费线程，但**不会**阻塞拉取线程，消息会在 `ProcessQueue` 堆积直到触发流控；`ProcessQueue` 缓存无界，只有流控阈值挡着，阈值过大 + 消费慢 = 客户端 OOM。

**实践/追问**：面试问「Push 还是 Pull」，答「逻辑上是 Pull、语义上像 Push；Broker 长轮询 + 客户端缓存 + 回调线程池」，再补「Kafka 的 poll 把拉取与处理放同一线程，RocketMQ 拆成两套线程，所以并发由 SDK 线程池控制」。

### 1.2 PullConsumer：把节奏交给业务

**结论**：`DefaultMQPullConsumer` 暴露 `pull` / `pullBlockIfNotFound` / `updateConsumeOffset` 等原语，拉哪个队列、拉多少、位点怎么存都由业务决定；它仍会注册消费组并从 Broker 拿队列列表，但**不做自动分配与自动提交**。

| 维度 | PushConsumer | PullConsumer |
| --- | --- | --- |
| 拉取驱动 | SDK 后台线程自动循环 | 业务线程显式调用 |
| 队列分配 | SDK 自动 rebalance | 业务 `fetchSubscribeMessageQueues` + 自己分配 |
| 位点提交 | SDK 自动（内存 + 定时上报） | 业务 `updateConsumeOffset` 显式提交 |
| 适用 | 99% 业务消费 | 流处理框架、精确控制位点、批量回溯 |

```java
DefaultMQPullConsumer consumer = new DefaultMQPullConsumer("order-pull-consumer");
consumer.setNamesrvAddr("127.0.0.1:9876");
consumer.start();
for (MessageQueue mq : consumer.fetchSubscribeMessageQueues("OrderTopic")) {
    PullResult r = consumer.pullBlockIfNotFound(mq, null, consumer.fetchConsumeOffset(mq, true), 32);
    r.getMsgFoundList().forEach(this::handle);
    consumer.updateConsumeOffset(mq, r.getNextBeginOffset());   // 手动提交位点
}
```

**边界/代价**：PullConsumer 不帮你处理队列增删，Broker 宕机后的分配变化要自己感知；位点漏提交就是重复。官方口径是「只推荐给流处理框架集成」，普通业务用 PushConsumer 或 5.x SimpleConsumer；**同一消费组内不能混用 Pull 与其他消费类型**。

### 1.3 集群消费 vs 广播消费

| 维度 | CLUSTERING（默认） | BROADCASTING |
| --- | --- | --- |
| 消息投递 | 组内一条消息一个消费者 | 每个实例都收到全量 |
| 队列归属 | rebalance 分配，一队列一实例 | 每实例持有全部队列 |
| 位点存储 | `RemoteBrokerOffsetStore` → Broker | `LocalFileOffsetStore` → 本地文件 |
| 消费失败 | 回送 `%RETRY%` | **只打日志丢弃**，无重试 |
| 典型场景 | 业务消息、水平扩容 | 本地缓存刷新、配置广播 |
| 扩容效果 | 加实例提升吞吐（≤ 队列数） | 加实例不提升吞吐，只是多一份全量 |

```java
consumer.setMessageModel(MessageModel.BROADCASTING);   // 默认 CLUSTERING
```

**机制根源**在 `RebalanceImpl#rebalanceByTopic`：`BROADCASTING` 直接把 `topicSubscribeInfoTable` 的全部队列交给 `updateProcessQueueTableInRebalance(topic, mqSet, false)`（`needLockMq=false`，不加 Broker 锁）；`CLUSTERING` 才 `findConsumerIdList` 拿 `cidAll`，排序后交给分配策略。

**边界/代价**：广播模式没有重试与死信，`processConsumeResult` 的 `BROADCASTING` 分支只 `log.warn("... drop it")`；位点文件按 `clientId`（`IP@instanceName`）分目录，而 `instanceName` 只在 CLUSTERING 启动时改成 PID（`changeInstanceNameToPID()`）——**同机多实例跑广播必须显式 `setInstanceName(...)`**，否则多个进程写同一个 `offsets.json` 互相覆盖。容器临时盘销毁 = 位点丢失。

### 1.4 消费组、队列与并行度

**结论**：并行度单位是 **MessageQueue**。Topic 队列数创建时确定（默认 4），集群消费下组内一个队列同一时刻归一个消费者，所以**消费者数超过队列数不会提升吞吐**（多出的实例分不到队列）。

| 事实 | 说明 |
| --- | --- |
| 队列数 = 并行度上限（4.x） | 一个队列只能被一个消费线程顺序拉取与消费 |
| 队列是物理分片 | 每个队列有独立 ConsumeQueue 与位点 |
| 顺序只保证队列内 | 跨队列无序；要业务有序必须同一队列（同一 sharding key） |
| 扩容手段 | 加队列（只能增）、加消费者（≤队列数）；5.x POP 打破限制 |

```java
DefaultMQPushConsumer consumer = new DefaultMQPushConsumer("order-consumer");
consumer.setNamesrvAddr("127.0.0.1:9876");
consumer.setConsumeFromWhere(ConsumeFromWhere.CONSUME_FROM_LAST_OFFSET);
consumer.subscribe("OrderTopic", "CREATE || PAY");
consumer.registerMessageListener((MessageListenerConcurrently) (msgs, context) -> {
    for (MessageExt msg : msgs) {
        handle(msg);            // 必须幂等：rebalance / 重试 / 位点滞后都会重复
    }
    return ConsumeConcurrentlyStatus.CONSUME_SUCCESS;
});
consumer.start();
```

**边界/代价**：队列数不能减少；扩队列会让 `queueId = hash % queueNums` 的映射变化，破坏既有顺序，并让所有实例重算分配。**追问**「消费者数超过队列数」：多余实例空闲但仍发心跳、参与分配计算；要更高并行度只能扩队列或上 5.x POP。

---

## 2. 启动与拉取：后台线程与流控

### 2.1 start() 做了什么

**结论**：`DefaultMQPushConsumerImpl#start()` 的顺序是：校验配置 → 复制订阅（集群模式自动订阅 `%RETRY%group`）→ 创建消费服务 → 注册到 `MQClientInstance`（同 clientId 复用）→ 启动客户端实例（拉取、rebalance、定时任务、心跳）→ 拉路由 → 发心跳 → **立即触发一次 rebalance**。

关键事实（已核实）：`copySubscription()` 在 CLUSTERING 下自动把 `%RETRY%group` 加进订阅表（表达式 `SUB_ALL`），所以重试消息不用手动订阅；CLUSTERING 下 `changeInstanceNameToPID()` 保证同机多实例 `clientId` 不同；`MQClientInstance#startScheduledTask()` 注册路由 30s、心跳 30s、位点上报 5s 三类定时任务（`pollNameServerInterval`、`heartbeatBrokerInterval`、`persistConsumerOffsetInterval`，均核实自 `ClientConfig`）；启动最后心跳成功才 `rebalanceImmediately()`。

**边界**：`start()` 只允许调用一次；同 JVM 相同 `clientId` + 相同消费组重复注册会报 `GROUP_NAME_DUPLICATE`——本地调试起两个实例的常见坑。

### 2.2 三个后台线程

| 线程/服务 | 周期 | 职责 | 源码 |
| --- | --- | --- | --- |
| `RebalanceService` | 20s（`rocketmq.client.rebalance.waitInterval`） | 遍历订阅 topic，重算队列归属 | `RebalanceService#run` |
| `PullMessageService` | 事件驱动（阻塞队列） | 单线程 `take()` 请求，分发拉取 | `PullMessageService#run` |
| 定时任务线程 | 5s 起 | 持久化位点、拉路由、发心跳、清理过期请求 | `MQClientInstance#startScheduledTask` |

`RebalanceService#run` 细节：先 `waitForRunning(20s)`，再检查距上次 rebalance 是否超过 `minInterval`（1s）；成功则下次仍等 20s，**失败则 1s 后重试**——这解释了「Broker 抖动时 rebalance 突然变密」，不是周期变短，是失败重试。

`PullMessageService` 单线程是刻意的：`pullMessage` 只做流控判断与异步请求提交，真正阻塞在 Netty 与消费线程池，单线程避免并发拉同一队列的竞态，也不会成为吞吐瓶颈。

### 2.3 流控三闸门

**结论**：`pullMessage` 发请求前检查本地 `ProcessQueue` 三个水位，任一超限就把 `PullRequest` 延迟 50ms 再入队，形成背压。

| 闸门 | 参数（默认） | 含义 | 超限行为 |
| --- | --- | --- | --- |
| 条数 | `pullThresholdForQueue = 1000` | 单队列本地缓存的未消费条数 | 延迟 50ms 再拉 |
| 大小 | `pullThresholdSizeForQueue = 100`（MB） | 单队列本地缓存总字节 | 延迟 50ms 再拉 |
| 跨度 | `consumeConcurrentlyMaxSpan = 2000` | 本地缓存最大 offset − 最小未消费 offset | 延迟 50ms（仅并发消费） |

```java
if (cachedMessageCount > getPullThresholdForQueue()                       // 1000 条
    || cachedMessageSizeInMiB > getPullThresholdSizeForQueue()           // 100MB
    || (!consumeOrderly && processQueue.getMaxSpan() > getConsumeConcurrentlyMaxSpan())) {  // 2000
    executePullRequestLater(pullRequest, PULL_TIME_DELAY_MILLS_WHEN_CACHE_FLOW_CONTROL);    // 50ms
    return;
}
```

「跨度」专门防**乱序消费的局部卡住**：offset 100 一直没消费完、后面已拉到 5000，跨度超限就停止拉取，否则缓存被「后面能消费的消息」撑爆，而卡住的那条永远轮不到。

还有两道外部闸门：Broker 返回 `FLOW_CONTROL`（拉取过频）→ 20ms 后重试；消费者被 `suspend()` → 1s 后重试。

**边界**：三个阈值都是**单队列**的，总内存 ≈ 队列数 × 100MB；一个实例分 20 个队列、阈值 100MB，理论峰值 2GB。调小阈值会让拉取频繁暂停，吞吐降但延迟更平滑。

### 2.4 三种拉取结果与「丢弃」

| 结果 | 处理 |
| --- | --- |
| `FOUND` | 写 `ProcessQueue`、投递线程池、立即再拉（`pullInterval>0` 时延迟） |
| `NO_NEW_MSG` / `NO_MATCHED_MSG` | 修正位点（含 tag 过滤位点）、立即再拉 |
| `OFFSET_ILLEGAL` | 位点越界：`pq.setDropped(true)`、`updateAndFreezeOffset`、`persist`、`removeProcessQueue`、立即 rebalance |

`OFFSET_ILLEGAL` 解释了一个线上现象：位点被 `resetOffsetByTime` 重置、或消息因过期被删除后，客户端打印 `the pull request offset illegal`，短暂停止该队列消费并重新分配——它不是故障，是自愈：新 ProcessQueue 从 Broker 修正后的位点重新开始。

`onException`：Broker 流控 → 20ms；其他异常（网络、Broker 不可用）→ 3s。重试 topic 的异常不打 warn，避免刷屏。

**边界**：`ProcessQueue` 被 dropped 后，已在消费线程里跑的消息仍会跑完，但 `processConsumeResult` 因 `isDropped()` 跳过位点更新，这批消息会被新 owner 重复消费——3.5 重复窗口的具体来源之一。

---

## 3. Rebalance：没有协调器的「各自为政」

### 3.1 结论与流程

**结论**：RocketMQ 没有 Kafka 那样的 GroupCoordinator。每个实例每 20 秒做同样的事：向 Broker 要「这个组有哪些 clientId」→ 拿 topic 全部队列 → **本地**用同一策略算一遍 → 只保留分给自己的队列。一致性靠「输入相同 + 算法确定」，不靠协调者裁决。

```mermaid
flowchart TD
    A["RebalanceService 每 20s"] --> B["doRebalance(isOrder)"]
    B --> C{"每个订阅 topic"}
    C --> D["topicSubscribeInfoTable：mqAll"]
    D --> E["findConsumerIdList：cidAll"]
    E --> F["mqAll.sort / cidAll.sort"]
    F --> G["AllocateMessageQueueStrategy.allocate"]
    G --> H["updateProcessQueueTableInRebalance"]
    H --> H1["不在结果集：pq.setDropped(true)<br/>removeUnnecessaryMessageQueue（不 dispatch）"]
    H --> H2["新增：lock → removeDirtyOffset<br/>→ computePullFromWhere → 建 PullRequest"]
    H2 --> I["dispatchPullRequest（仅新增队列，500ms 后）"]
```

`doRebalance` 还会先判断 `clientRebalance(topic)`：为 true 走客户端计算，为 false 走 Broker 侧分配（3.6）；最后 `truncateMessageQueueNotMyTopic()` 清掉已退订 topic 的队列。

### 3.2 队列增删的源码顺序

```java
// 1) 丢掉不再属于我的队列：先标记，persist 位点成功后移除
if (!mqSet.contains(mq)) { pq.setDropped(true); removeQueueMap.put(mq, pq); }
if (this.removeUnnecessaryMessageQueue(mq, pq)) { processQueueTable.remove(mq); }

// 2) 新增队列：加锁 → 清脏位点 → 问 Broker 要位点 → 建 PullRequest
if (needLockMq && !this.lock(mq)) { allMQLocked = false; continue; }
this.removeDirtyOffset(mq);
ProcessQueue pq = createProcessQueue();
long nextOffset = this.computePullFromWhere(mq);
if (nextOffset >= 0) { processQueueTable.putIfAbsent(mq, pq); pullRequestList.add(new PullRequest(...)); }
this.dispatchPullRequest(pullRequestList, 500);   // 延迟 500ms 才发拉取
```

两个细节：**先丢后加**，丢时 `persist(mq)` 当前位点（`RebalancePushImpl#removeUnnecessaryMessageQueue`），尽量缩小重复窗口；新增队列的拉取请求**延迟 500ms** 才发，给其他实例交接留时间。顺序消费加锁失败时 `allMQLocked=false`，500ms 后再触发一次 rebalance。

### 3.3 分配策略

| 策略 | 行为 | 特点/适用 |
| --- | --- | --- |
| `AllocateMessageQueueAveragely`（默认） | 每个 topic 内切连续区间，余数给靠前的消费者 | 简单；多 topic 时靠前的总多拿余数 |
| `AllocateMessageQueueAveragelyByCircle` | 队列轮流发（`i % consumerSize`） | 队列分散在不同 Broker，网络更均衡 |
| `AllocateMessageQueueConsistentHash` | 一致性哈希环 + 虚拟节点 | 增减实例迁移少；队列少时易倾斜 |
| `AllocateMachineRoomNearby` | 优先机房内分配，无人时才跨机房 | 多机房降低跨机房拉取延迟 |

**边界**：平均分配假设队列负载均匀，热点 key 落在某队列时该实例独自扛热点（没有 Kafka 的粘性/自适应分配）；一致性哈希只有队列数远大于实例数才平滑；**组内策略必须一致**，两个实例用不同策略必然出现「双持有」或「无人消费」。

### 3.4 队列转让与 ProcessQueue 丢弃

| 阶段 | 动作 | 后果 |
| --- | --- | --- |
| 标记 dropped | `pq.setDropped(true)` | `pullMessage`、`ConsumeRequest#run` 入口直接 return |
| 持久化位点 | `offsetStore.persist(mq)` | 把内存最新位点推给 Broker |
| 移除内存位点 | `offsetStore.removeOffset(mq)` | 防止旧队列位点污染新分配 |
| 顺序消费额外 | `tryRemoveOrderMessageQueue`：尝试拿 `ProcessQueue` 写锁（等消费侧释放读锁，≤500ms）→ persist → 解锁 Broker | 交接时没有线程还在消费 |
| 在途批次 | 已提交线程池的继续执行 | 结果不提交位点 → 新 owner 重复消费 |

顺序消费的 `tryRemoveOrderMessageQueue` 是唯一「等业务跑完」的地方：它尝试对 `ProcessQueue#getConsumeLock()` 拿**写锁**（消费侧持读锁），`tryLock(500ms)` 等消费侧释放读锁，拿不到就返回 false，队列留到下一轮 rebalance。所以**单条消息消费超过 500ms 会推迟顺序队列的交接**。

### 3.5 与 Kafka 对比：重复窗口从哪来

| 维度 | RocketMQ 4.x | Kafka classic | Kafka KIP-848 |
| --- | --- | --- | --- |
| 谁算分配 | **每个消费者各自算** | 组内 leader 消费者 | 服务端 coordinator |
| 协调者 | 无（Broker 只给 cidAll 与队列锁） | GroupCoordinator | GroupCoordinator |
| 触发 | 定时 20s + 事件 | JoinGroup 事件 | 心跳增量 |
| 是否全量重算 | 是，每轮从头算 | eager 全量；cooperative 增量撤销 | 目标分配 + 增量收敛 |
| 停止消费范围 | 只影响被移走的队列 | eager 全组全停 | 仅易主分区 |
| 独占保证 | 并发消费靠算法一致的君子协定；顺序消费靠 Broker 锁 | 协调者 generation 保证 | 服务端 epoch 保证 |

**「同一时刻可能重复消费」的三个窗口**：

1. **视图不一致**：A 在 T0 算分配时只看到 `[A]`，B 刚启动还没被 A 看到；T1 时 A 仍持有全部队列，B 也算出「我该持有部分」——A 下次 rebalance 前，两者可能都在拉同一队列。并发消费没有 Broker 锁，**双拉是允许发生的**。
2. **位点滞后**：A 已消费到 1000 但只上报到 900（5s 周期），交接后 B 从 900 开始，900~1000 重复。
3. **在途批次**：A 的线程里还有 950~1000 没跑完，ProcessQueue 已 dropped，位点不前进。

所以集群消费是 **at-least-once**，重复是常态不是异常。**追问「为什么不学 Kafka 加协调器」**：4.x 的取舍是 Broker 轻量——不维护组成员状态机，只给队列列表与顺序锁；代价就是上述窗口与「订阅关系必须一致」（11.4）。5.x 用 Broker 侧分配与 POP 把这笔账改了。

### 3.6 5.x 的 Broker 侧分配

5.5.1 的 `RebalanceImpl` 多了一条路径：`clientRebalance(topic)` 为 false 时调用 `mQClientFactory.queryAssignment(topic, group, strategyName, messageModel, 3000)` 向 Broker 要结果，再 `updateMessageQueueAssignment` 建队列。客户端可用 `setClientRebalance(false)` 打开（默认 true）。

| 模式 | 分配方 | 触发 | 适用 |
| --- | --- | --- | --- |
| `clientRebalance = true`（默认） | 客户端各自算 | 20s 定时 | 兼容 4.x |
| `clientRebalance = false` | Broker（`queryAssignment`） | 定时 + 事件 | 减少客户端计算/视图不一致 |
| 5.x gRPC PushConsumer | Broker POP（消息级） | 无 rebalance 概念 | 新项目首选 |

注意 Broker 侧分配只解决「谁算」，**不解决位点滞后导致的重复**；顺序锁仍在。要彻底去掉队列归属概念，得用 POP（第 9 章）。

### 3.7 边界与代价

- **20s 窗口**：新实例加入最坏要等 20s 才被感知，期间可能空闲或与老实例重复消费。
- **组内配置必须一致**：分配策略、`messageModel`、订阅 topic/tag 都要一致；订阅不一致是最隐蔽的坑（11.4）。
- **topic 多时开销线性增长**：每个 topic 每 20s 一次 `findConsumerIdList` RPC。
- **重试 topic 也参与 rebalance**：`%RETRY%group` 是独立 topic，通常只有 1 个队列，所以**同一时刻只有一个实例在消费重试消息**——重试吞吐上不去的结构性原因。

---

## 4. 队列分配与 Broker 路由

**结论**：`MessageQueue` 是 `(topic, brokerName, queueId)` 三元组。客户端从 NameServer 拉 `TopicRouteData`，按 Broker 的 `queueDatas`（读写队列数）与 `brokerDatas`（master/slave 地址）展开成队列列表放进 `topicSubscribeInfoTable`，rebalance 只在这个列表上分配。

| 事件 | 客户端感知 | rebalance 结果 |
| --- | --- | --- |
| Broker 宕机 | 路由里该 Broker 消失 | 其队列从 `mqAll` 移除，剩余队列重分配 |
| Broker 新增 | 路由多一个 Broker | 若新 Broker 上有该 topic 队列，`mqAll` 变大 |
| Topic 扩队列 | `readQueueNums` 变大 | 新队列被分配，旧队列归属可能变化 |
| Topic 删除/退订 | 路由为空 | `truncateMessageQueueNotMyTopic` 清本地队列 |

感知链路：Broker 每 30s 向 NameServer 心跳 → NameServer 过期（默认 120s）→ 客户端每 30s 拉路由发现变化 → rebalance。所以 Broker 刚挂的 30s~120s 内客户端仍会向它拉取并失败（3s 重试），该队列消费**暂时停滞**——不是消息丢了，是暂时拉不到。

**队列数按 Broker 逐个创建**：`mqadmin updateTopic -r 8 -w 8` 会在每个 Broker 上建 8 个读/写队列，总队列数 = Broker 数 × 8。所以「4 Broker × 4 队列」= 16 个队列 = 组内最多 16 个有效消费者。

**被动丢弃**除 rebalance 主动丢弃外还有两条：`OFFSET_ILLEGAL`（位点越界 → 丢 ProcessQueue + 冻结位点 + 立即 rebalance）；`ProcessQueue.isPullExpired()`（拉取太久没成功 → 当作坏队列移除重建）。重建后走 `removeDirtyOffset` + `computePullFromWhere`，重新向 Broker 要位点。

### 4.1 顺序消费的 Broker 队列锁

**结论**：并发消费的「队列独占」只是客户端算法约定，Broker 不管；**顺序消费**才真正向 Broker 抢锁：客户端对每个队列发 `LOCK_BATCH_MQ`，Broker 的 `RebalanceLockManager` 记录 `(group, topic, queueId) → clientId` 租约，其他实例抢不到就不消费。

`RebalanceImpl#lock(mq)` → `lockBatchMQ` → Broker `RebalanceLockManager`；`ConsumeMessageOrderlyService` 用 `scheduleAtFixedRate(lockMQPeriodically, 1s, ProcessQueue.REBALANCE_LOCK_INTERVAL)` 周期续锁。

| 机制 | 并发消费 | 顺序消费 |
| --- | --- | --- |
| Broker 锁 | 无 | 有（`LOCK_BATCH_MQ`，周期续约） |
| 锁过期 | — | 租约到期自动释放；客户端发现 `isLockExpired()` 就停消费并重抢 |
| 加锁失败 | 不涉及 | 本轮 rebalance 不完整，500ms 后重试 |
| 交接 | 直接丢 ProcessQueue | 尝试拿写锁（等消费侧释放读锁，≤500ms）→ persist → 解锁 |

锁是**租约**不是永久锁：续约失败（GC、网络、Broker 切换）会让锁过期，另一个实例可能抢到并开始消费，旧实例若还在跑会短暂双消费——`ConsumeMessageOrderlyService` 每批前都检查 `isLocked() && !isLockExpired()` 就是为了尽快发现。**边界**：Broker 主从切换后锁状态丢失，所有实例重新抢锁，期间消费暂停；顺序消费并行度严格等于队列数。

---

## 5. 消费执行：并发、顺序与超时

### 5.1 并发消费：固定线程池 + 批次

**结论**：`ConsumeMessageConcurrentlyService` 为**每个消费者实例**（`DefaultMQPushConsumerImpl`）创建一个 `ThreadPoolExecutor`，核心/最大线程数都取 `consumeThreadMin/Max`（默认都是 20），队列是**无界** `LinkedBlockingQueue`，线程名前缀 `ConsumeMessageThread_<group>_`。

| 参数 | 默认 | 作用 | 调大的代价 |
| --- | --- | --- | --- |
| `consumeThreadMin` / `Max` | 20 / 20 | 消费线程数 | 上下文切换、下游压力 |
| `consumeMessageBatchMaxSize` | 1 | 每次回调给 listener 的条数 | 单条失败放大整批重试 |
| `pullBatchSize` | 32 | 每次向 Broker 拉的条数 | 单次拉取耗时、缓存增长 |
| `pullThresholdForQueue` | 1000 | 单队列缓存条数上限 | 内存 |
| `consumeTimeout` | 15（分钟） | 「消费超时」判定 | 见 5.3 |

`submitConsumeRequest` 按 `consumeMessageBatchMaxSize` 切批；线程池拒绝时把剩余消息全塞进当前批并 5s 后重投。**边界**：无界队列意味着消费慢不会拒绝、只会内存增长，真正的背压是 2.3 的拉取流控；5.5.1 里 `incCorePoolSize()` / `decCorePoolSize()` 是空实现，`adjustThreadPoolNumsThreshold` 实际不触发动态扩缩——**线程数就是启动时配的 20，不会自适应**。

### 5.2 顺序消费：双重锁

**结论**：顺序消费有两层锁：客户端每个 `MessageQueue` 一把 JVM 监视器锁（`MessageQueueLock`），保证同一队列只有一个消费线程；Broker 侧一把租约锁，保证同一队列只有一个消费者实例。两层都拿到才消费。

```java
synchronized (messageQueueLock.fetchLockObject(this.messageQueue)) {       // 每队列一个 monitor
    for (boolean continueConsume = true; continueConsume; ) {
        if (CLUSTERING && (!processQueue.isLocked() || processQueue.isLockExpired())) {
            tryLockLaterAndReconsume(mq, processQueue, 10);                // 丢锁 → 停消费、重抢
            break;
        }
        List<MessageExt> msgs = processQueue.takeMessages(consumeBatchSize);
        processQueue.getConsumeLock().readLock().lock();                   // 与 rebalance 写锁互斥
        try {
            status = messageListener.consumeMessage(Collections.unmodifiableList(msgs), context);
        } finally {
            processQueue.getConsumeLock().readLock().unlock();
        }
        continueConsume = processConsumeResult(msgs, status, context, this);
    }
}
```

三个设计点：`MessageQueueLock` 内部 `ConcurrentMap<MessageQueue, Object>` + `putIfAbsent`，防同队列被两个线程同时处理；`ProcessQueue.getConsumeLock()` 读写锁让 rebalance 交接等待消费结束；`MAX_TIME_CONSUME_CONTINUOUSLY = 60s` 让一个线程消费同一队列超 60s 就主动让出（10ms 后重新提交），避免其他队列饿死。

**边界**：吞吐上限 = 队列数 × 单线程速度，20 线程配 4 队列只有 4 个线程干活；一条消息 `SUSPEND` 会**阻塞整个队列**（`makeMessageToConsumeAgain` 放回队头，`continueConsume=false`，1s 后重试）——这是「顺序消费卡住」最常见的原因。

### 5.3 消费超时与「卡住」

**结论**：`consumeTimeout`（默认 15 分钟）**不会中断消费线程**。它只做两件事：① 回调返回后把本次消费标记为 `TIME_OUT`（用于 hook 与指标）；② 每 15 分钟跑一次 `cleanExpireMsg`，把超时未完成的**并发**消息摘出来回送重试——但每轮只检查 `msgTreeMap` 队头、单次最多 16 条，队头未超时就结束本轮，**不是清理全部积压**；超时才 `sendMessageBack(msg, 3)`（延迟档 3 = 10s）。

```java
// start()：每 consumeTimeout 分钟清理一次过期消息
cleanExpireMsgExecutors.scheduleAtFixedRate(() -> cleanExpireMsg(),
    consumeTimeout, consumeTimeout, TimeUnit.MINUTES);

// ConsumeRequest#run：超时只影响分类，不改变 status、不打断线程
if (consumeRT >= getConsumeTimeout() * 60 * 1000) returnType = ConsumeReturnType.TIME_OUT;
```

**边界（重要）**：回调里死循环/长阻塞，线程永远不返回，SDK 没有超时中断能力；`cleanExpireMsg` 只对并发消费生效，摘走回送后原线程仍在跑 → 同一条消息被另一个线程/实例再消费一次，**超时 = 主动制造重复**。顺序消费不走该清理，一条卡住的顺序消息会永久阻塞队列，只能人工处理。判断「卡住」不能只看 `consumeTimeout`，要看 `diff` 持续增长、`consumeRT` 异常、线程栈卡在下游 IO。

### 5.4 批次与吞吐

链路：Broker 每次最多返回 `pullBatchSize=32` 条 → `ProcessQueue` → 线程池按 `consumeMessageBatchMaxSize=1` 切批 → 每次回调 1 条 → 20 线程并发处理。

| 调参 | 效果 | 风险 |
| --- | --- | --- |
| `pullBatchSize` ↑ | 摊薄 RPC，吞吐升 | 单次拉取慢、位点跨度大 |
| `consumeMessageBatchMaxSize` ↑ | 批量写库/批量 RPC，吞吐显著升 | 一条失败整批重试；批内顺序由业务保证 |
| `consumeThreadMin/Max` ↑ | 并发升 | 下游压力、GC；单机 20~50 常见 |
| `pullThresholdForQueue` ↑ | 缓存更深、抗抖动 | 内存 = 队列数 × 阈值 |

批量消费的正确姿势是「批内循环 try/catch，成功记 `ackIndex`，失败抛给整批重试」——`ConsumeConcurrentlyContext#setAckIndex(i)` 让前 i 条视为成功，只重试后面失败的。

---

## 6. 消费结果：成功、重试与死信

### 6.1 返回值语义

| 类型 | 返回值 | 含义 | 后续动作 |
| --- | --- | --- | --- |
| 并发 | `CONSUME_SUCCESS` | 成功 | 位点前进；`ackIndex` 之后的仍回送 |
| 并发 | `RECONSUME_LATER` | 失败 | 整批回送 `%RETRY%`，位点前进（消息已转移） |
| 并发 | 抛异常 / 返回 null | 视为失败 | 同 `RECONSUME_LATER` |
| 顺序 | `SUCCESS` | 成功 | 位点前进，继续下一批 |
| 顺序 | `SUSPEND_CURRENT_QUEUE_A_MOMENT` | 稍后重试 | 放回队头、**阻塞队列**、1s 后重试 |
| 顺序 | `ROLLBACK` | 回滚 | 位点回退到这批之前重新消费 |
| 顺序 | `COMMIT`（手动模式） | 提交当前位点 | 只提交，不改消息状态 |

`ConsumeConcurrentlyContext#ackIndex` 默认 `-1`（全成功）；返回 `CONSUME_SUCCESS` 且设 `ackIndex=i` 表示「0~i 成功、之后失败」——批量部分成功的唯一表达。

### 6.2 processConsumeResult 全流程

```java
case CONSUME_SUCCESS: if (ackIndex >= msgs.size()) ackIndex = msgs.size() - 1; break;
case RECONSUME_LATER: ackIndex = -1; break;
// CLUSTERING：ackIndex 之后的逐条回送，失败则本地 5s 后重试
for (int i = ackIndex + 1; i < msgs.size(); i++) {
    if (!processQueue.containsMessage(msgs.get(i))) continue;      // 已被过期清理摘走
    if (!sendMessageBack(msgs.get(i), context)) {
        msgs.get(i).setReconsumeTimes(msgs.get(i).getReconsumeTimes() + 1);
        msgBackFailed.add(msgs.get(i));
    }
}
long offset = processQueue.removeMessage(msgs);
if (offset >= 0 && !processQueue.isDropped()) offsetStore.updateOffset(messageQueue, offset, true);
```

**关键理解**：失败消息是「转移」到重试 topic，不是卡在原地。所以并发消费位点可以继续前进，队列不会被一条坏消息堵死；代价是失败消息与后续消息的顺序被打乱，且重试可能被另一个实例消费。

### 6.3 重试队列 %RETRY%（并发主路径）

| 项目 | 行为 |
| --- | --- |
| Topic 名 | `%RETRY%` + consumerGroup |
| 订阅 | 客户端自动订阅，表达式 `SUB_ALL`（不看 tag） |
| 队列数 | 由订阅组 `retryQueueNums` 决定（默认 1） |
| 延迟级别 | `3 + reconsumeTimes`（level 3 = 10s，逐级递增） |
| 延迟上限 | 18 个级别：1s/5s/10s/30s/1m/…/1h/2h |
| 消息属性 | `RETRY_TOPIC` = 原 topic；`RECONSUME_TIME` 递增 |

重试是「延迟后当作一条新消息重新投递」，不是原地重试——原消息的顺序、事务性、幂等键都要重新考虑。延迟级别的 Broker 调度细节见 [延迟消息、重试与过滤](delay-retry-and-filtering.md)。

**顺序消费的差异（重要）**：顺序消费失败默认在本队列 `SUSPEND` 重试，且 `maxReconsumeTimes=-1` 在 `ConsumeMessageOrderlyService#getMaxReconsumeTimes` 中被解释为 `Integer.MAX_VALUE`——**默认无限重试，未显式设上限时不会进 `%DLQ%`**。显式设上限后，达到上限时客户端 `sendMessageBack` 直接构造消息投 `%RETRY%group`（不走 Broker 的 `consumerSendMsgBack`）；Broker 的 `SendMessageProcessor#handleRetryAndDLQ` 会发现该组顺序锁未过期（活跃顺序消费的常态）或次数超限，把这条 retry 消息**直接转 `%DLQ%`**；只有组锁已过期（消费者离线超过锁有效期）时才留在 `%RETRY%` 重投。

**边界**：重试队列默认只有 1 个队列 → 同一时刻只有一个实例在消费，大量失败时重试吞吐成为瓶颈；重试消息 tag 过滤失效（`SUB_ALL`），listener 可能收到原本不匹配 tag 的消息；重试次数按消费组配置，不能按 topic 单独配。

### 6.4 死信队列 %DLQ%

**结论**：**并发消费**重试超过上限（订阅组 `retryMaxTimes`，默认 16）后，Broker 把消息写入 `%DLQ%{consumerGroup}`，不再自动重试；DLQ 不自动消费，需新建消费组订阅或控制台处理。顺序消费走另一条路径（见 6.3）：默认无限重试，显式设上限后经 `%RETRY%` → `handleRetryAndDLQ` 转 DLQ。

```java
int maxReconsumeTimes = subscriptionGroupConfig.getRetryMaxTimes();   // 默认 16
if (msgExt.getReconsumeTimes() >= maxReconsumeTimes || delayLevel < 0) {
    newTopic = MixAll.getDLQTopic(requestHeader.getGroup());          // %DLQ%group
    queueIdInt = randomQueueId(DLQ_NUMS_PER_GROUP);                   // 常量 = 1
    msgExt.setDelayTimeLevel(0);
} else {
    if (0 == delayLevel) delayLevel = 3 + msgExt.getReconsumeTimes(); // 10s 起逐级递增
    msgExt.setDelayTimeLevel(delayLevel);
}
```

| 项目 | 行为 |
| --- | --- |
| 触发 | **并发**：`reconsumeTimes >= retryMaxTimes`（默认 16），或客户端传 `delayLevel < 0` |
| Topic | `%DLQ%` + consumerGroup；队列数 `DLQ_NUMS_PER_GROUP = 1`（硬编码） |
| 延迟 | 0（立即写入） |
| 消费 | 不自动订阅；需显式 `subscribe("%DLQ%group", "*")` 或控制台导出 |
| 排查 | 保留 `RETRY_TOPIC`、`ORIGIN_MESSAGE_ID`（`MessageConst.PROPERTY_ORIGIN_MESSAGE_ID`），可追溯原 topic 与消息 |

**边界**：DLQ 只有 1 个队列且不自动消费，容易长期堆积；并发消费进 DLQ 说明业务 16 次都没成功（代码 bug、下游长期故障、毒丸），直接重放往往还失败，应先修复；广播模式没有 DLQ；顺序消费默认无限重试、不产生 DLQ；显式设 `maxReconsumeTimes` 后经 `%RETRY%` 由 Broker 转 DLQ，仍需监控兜底。

---

## 7. 消费进度：位点存在哪、从哪开始

### 7.1 两种 OffsetStore

| 维度 | 集群消费 | 广播消费 |
| --- | --- | --- |
| 实现类 | `RemoteBrokerOffsetStore` | `LocalFileOffsetStore` |
| 内存结构 | `ConcurrentMap<MessageQueue, ControllableOffset>` | 同左 |
| 持久化 | Broker `ConsumerOffsetManager` → `consumerOffset.json` | 本地 `offsets.json` |
| 上报周期 | 5s + 拉取请求顺带提交 | 5s（同一 定时任务） |
| 故障影响 | 换实例从 Broker 位点继续 | 换机器/容器位点丢失 |
| 多实例 | 组内共享 | 每 clientId 独立文件 |

### 7.2 集群模式：内存 + 5s 上报 + 拉取顺带提交

**结论**：消费完成后先更新**内存**位点（`increaseOnly=true`），由定时任务每 5s `persistAll` 异步上报；此外 CLUSTERING 下每次 `pullMessage` 会把当前内存位点塞进拉取请求（`sysFlag` 的 commitOffset 位），Broker 收到拉取顺带更新。

```java
// 定时任务：初始延迟 10s，周期 persistConsumerOffsetInterval = 5s
scheduledExecutorService.scheduleAtFixedRate(() -> persistAllConsumerOffset(),
    1000 * 10, clientConfig.getPersistConsumerOffsetInterval(), TimeUnit.MILLISECONDS);

// 本地只前进；上报是 oneway（5s 超时），失败只打日志
if (increaseOnly) offsetOld.update(offset, true);
mQClientAPIImpl.updateConsumerOffsetOneway(addr, header, 1000 * 5);
```

`persistAll` 还会把**已不属于自己的队列**的内存位点删掉（`unusedMQ`），防止旧队列位点在新分配时被误用。

**边界**：5s 是一个重复窗口——已消费未上报的位点，在崩溃/交接后会被新 owner 重放；`increaseOnly=true` 又意味着位点**不能回退**，想重放必须用 `mqadmin resetOffsetByTime` 或控制台。

### 7.3 广播模式：本地文件

```java
public final static String LOCAL_OFFSET_STORE_DIR = System.getProperty(
    "rocketmq.client.localOffsetStoreDir",
    System.getProperty("user.home") + File.separator + ".rocketmq_offsets");
// 路径：<dir>/<clientId>/<consumerGroup>/offsets.json，读取失败回落 .bak
```

| 风险 | 说明 |
| --- | --- |
| 容器/临时磁盘 | 实例重建位点丢失，按 `consumeFromWhere` 重新开始（默认从最新，丢一段） |
| 同机多实例 | `clientId` 默认 `IP@DEFAULT`，两进程写同一文件互相覆盖；必须 `setInstanceName` |
| 文件损坏 | 主文件解析失败回落 `.bak`；两者都坏则从头开始 |
| 无 Broker 兜底 | 本地文件是唯一副本 |

### 7.4 computePullFromWhere：新队列从哪开始

**结论**：新增队列（首次分配、重建）时调用 `RebalancePushImpl#computePullFromWhereWithException`：先读 Broker 已存位点，没有位点才按 `consumeFromWhere` 兜底。

```java
long lastOffset = offsetStore.readOffset(mq, ReadOffsetType.READ_FROM_STORE);
if (lastOffset >= 0) return lastOffset;                  // 有位点永远优先
switch (consumeFromWhere) {                              // 只在无位点时生效
    case CONSUME_FROM_LAST_OFFSET:                       // 默认
        return isRetryTopic ? 0L : mQAdminImpl.maxOffset(mq);          // 普通 topic 从最新
    case CONSUME_FROM_FIRST_OFFSET:
        return 0L;
    case CONSUME_FROM_TIMESTAMP:
        return searchOffset(mq, parse(consumeTimestamp));              // 默认 now-30min
}
```

| 配置 | 无位点时 | 典型坑 |
| --- | --- | --- |
| `CONSUME_FROM_LAST_OFFSET`（默认） | 从当前最大位点开始，**只消费新消息** | 新消费组上线收不到历史消息 |
| `CONSUME_FROM_FIRST_OFFSET` | 从 0 开始 | 新组瞬间涌入全量历史，打爆下游 |
| `CONSUME_FROM_TIMESTAMP` | 从 `consumeTimestamp`（默认 now-30min）往后 | 格式 `yyyyMMddHHmmss`；只对无位点生效 |

**重要**：`consumeFromWhere` 只在**没有已存位点**时生效，不是「每次启动重置」；已有位点永远从位点继续，要重放必须显式重置（7.7）。

### 7.5 提交时机与语义

链路是：listener 返回成功 → `processConsumeResult` 更新**内存**位点 → 定时任务每 5s `persistAll` 异步上报 Broker → Broker 落 `consumerOffset.json`。

| 顺序 | 语义 | 崩溃后果 |
| --- | --- | --- |
| 先处理、后更新位点（RocketMQ 默认） | at-least-once | 处理完未上报 → 重复 |
| 先更新位点、后处理 | at-most-once | 丢消息 |
| 位点与业务同库事务 | 端到端 exactly-once（限定范围） | 需自建位点管理 |

RocketMQ **没有** Kafka 的 `commitSync` / `commitAsync`：并发消费位点由 SDK 在 `processConsumeResult` 自动推进，业务无法手动提交某条；想精确控制只能用 `DefaultMQPullConsumer` 或 5.x SimpleConsumer 的 ack。

### 7.6 消费进度与堆积

进度 = Broker 位点；堆积（diff）= 队列最大位点 − 消费位点，`mqadmin consumerProgress -g group` 或控制台看的就是它。注意：客户端内存位点领先 Broker 最多 5s，`diff` 会短暂偏高；顺序消费卡住时该队列 `diff` 只增不减；重试消息不计入原 topic 的 diff，排查失败要看 `%RETRY%` 的堆积。

### 7.7 位点重置

| 手段 | 用法 | 注意 |
| --- | --- | --- |
| `mqadmin resetOffsetByTime` | 按时间戳重置某组位点 | 必须先停消费者，否则客户端内存位点 5s 后覆盖回去 |
| 控制台「重置消费位点」 | 可视化操作 | 同上 |
| 删除消费组 | 清位点 | 危险，所有实例按 `consumeFromWhere` 重来 |
| 5.x POP | 服务端位点 + checkpoint | 无需停消费者 |

---

## 8. 消费幂等与重复来源

### 8.1 重复的五个来源

| 来源 | 机制 | 典型表现 |
| --- | --- | --- |
| Rebalance 交接 | 位点滞后 + 在途批次 + 视图不一致 | 扩容/发布/抖动后短时重复 |
| 位点未上报 | 5s 窗口内崩溃/重启 | 重启后重放最后几秒 |
| 消费失败重试（并发） | `%RETRY%` 重新投递 | 同一 msgId 多次，`RECONSUME_TIME` 递增 |
| 消费超时回送 | `cleanExpireMsg` 摘走未完成消息 | 处理慢的消息被另一线程再消费 |
| 主从切换/位点回退 | 主从位点同步延迟 | 切换窗口内重放 |

另有工程性重复：**位点被重置**（7.7）与**人为重放**。

### 8.2 为什么天然 at-least-once

offset 100 消费完、内存位点到 101，但 5s 内没上报 Broker 就崩溃；队列分给新实例后从 Broker 位点 90 开始，90~100 被重复消费。位点上报异步、队列归属会变、失败会重投、超时会回送——没有任何环节保证「恰好一次」。

### 8.3 幂等三板斧

| 手段 | 做法 | 边界 |
| --- | --- | --- |
| 唯一键 + 唯一索引 | 业务单号建唯一索引，重复插入冲突即忽略 | 需要稳定业务键；适合 insert 类 |
| 去重表 / 状态机 | 处理前查/插去重表；或状态迁移拒绝非法重复 | 去重表要清理；跨库退化为分布式事务 |
| Redis SETNX + TTL | 处理前占坑，TTL 覆盖重放窗口 | 占坑与业务非原子，崩溃窗口仍可能重复 |

**去重键必须来自消息内容**（订单号、业务流水号），不能用 `(topic, queueId, offset)`：重试消息在新 topic 有新 offset，重放/重置后 offset 也会变。完整讨论见 [幂等与去重：分布式系统的正确性防线](../distributed-systems/idempotency-and-dedup.md)。

**实践**：消费逻辑写成可重入（先查状态再变更，或 `UPDATE ... WHERE status='UNPAID'` 式条件更新）；**不要**在 listener 里「异步丢线程池后立即返回 SUCCESS」——SDK 会推进位点，异步任务失败就真丢了；核心链路每天对账兜底。

---

## 9. 5.x 新消费模型：POP、PushConsumer 与 SimpleConsumer

### 9.1 4.x 的三个结构性痛点

| 痛点 | 根因 | 表现 |
| --- | --- | --- |
| 并行度受队列数限制 | 队列是最小分配单位 | 4 队列的 topic 最多 4 个有效消费者 |
| rebalance 抖动 | 客户端各自算 + 20s 周期 + 视图不一致 | 发布/扩容时短时重复、部分队列停摆 |
| 位点易丢 | 客户端内存 + 5s 上报；广播落本地盘 | 崩溃/容器重建后重放或跳消息 |

此外：顺序消费 Broker 锁复杂、多语言 SDK 各写一套、客户端重（缓存、线程池、rebalance 全在客户端）。

### 9.2 5.x 的消费架构：Broker 侧 POP

**结论**：gRPC 客户端不再直连 Broker，而是连 **Proxy**；Proxy 把消费请求转成 Broker 的 **POP** 请求。POP 是「Broker 侧按消息投递」：一次请求从多个队列各取若干条返回，登记「不可见时间 + checkpoint」；客户端 ack 后删 checkpoint，不 ack 则到期重投。

```mermaid
flowchart LR
    C["gRPC 客户端<br/>PushConsumer / SimpleConsumer"] -->|gRPC| P["Proxy"]
    P -->|"POP / ACK / ChangeInvisibleTime"| B["Broker"]
    B -->|"多队列轮转取消息"| B
    B -->|"checkpoint 写 revive topic"| R["Revive Topic"]
    R -->|"到期未 ack → 重投"| B
    B -->|位点提交| O["ConsumerOffsetManager"]
```

POP 关键机制（`PopMessageProcessor`，已核实）：`queueId < 0` 时从 topic 所有读队列轮转取消息（`randomQ` 随机起点 + `index % readQueueNums`）；每队列 `queueLockManager.tryLock(topic+group+queueId)`，拿不到就跳过；未 ack 数超 `popInflightMessageThreshold` 停止 pop；取到后写 `PopCheckPoint`（topic、queueId、startOffset、popTime、invisibleTime、bitMap、diff）到 revive topic，由 `PopBufferMergeService` 合并、`PopReviveService` 扫描到期 checkpoint 触发重投；空结果走长轮询（`popLongPollingService`）。

**重试语义**：POP 不复用 4.x 的 `%RETRY%` 延迟阶梯——未 ack / 超时的消息在不可见时间到期后重投，超过最大投递次数（重试上限）后按 Broker 策略转入 `%DLQ%`；5.x gRPC 顺序消费达到上限时走 `ForwardMessageToDeadLetterQueue`。这与 summary 的「不可见时间到期重投、超最大次数进 DLQ」口径一致。

### 9.3 gRPC PushConsumer

**结论**：API 形态与 4.x 类似（注册 listener、返回成功/失败），底层是「Broker POP + SDK 长轮询」，负载均衡是**消息级**、位点由**服务端**管理；SDK 仍维护本地缓存与消费线程池。

| 参数 | 默认/建议 | 说明 |
| --- | --- | --- |
| 本地缓存 | 1024 条 / 64MB（官方参数约束页） | 超过后 SDK 停止拉取 |
| 消费线程 | 20 | SDK 管理 |
| 消费超时 | 由不可见时间控制 | 超时未返回结果会被强制提交失败并重试 |
| 返回值 | `ConsumeResult.SUCCESS` / `FAILURE` | 失败自动重试 |
| 顺序 | FIFO 必须同步消费、同步提交 | 异步分发破坏顺序 |

官方明确约束：PushConsumer **必须同步消费**，不允许「交给自定义线程后立即返回」——返回即视为完成。

```java
ClientServiceProvider provider = ClientServiceProvider.loadService();
PushConsumer consumer = provider.newPushConsumerBuilder()
    .setClientConfiguration(ClientConfiguration.newBuilder()
        .setEndpoints("127.0.0.1:8081").build())     // Proxy 地址，不是 NameServer
    .setConsumerGroup("order-consumer")
    .setSubscriptionExpressions(Collections.singletonMap(
        "OrderTopic", new FilterExpression("*", FilterExpressionType.TAG)))
    .setMessageListener(messageView -> { handle(messageView); return ConsumeResult.SUCCESS; })
    .build();                                        // build() 即启动
```

### 9.4 gRPC SimpleConsumer：显式 receive / ack

**结论**：SimpleConsumer 把消费拆成原子操作：`receive(maxNum, invisibleDuration)` 取一批、`ack(messageView)` 确认单条、`changeInvisibleDuration(messageView, duration)` 延长处理时间。不 ack 就等不可见时间到期重投。

| 操作 | 作用 | 关键参数 |
| --- | --- | --- |
| `receive` | 长轮询取一批，消息进入 Inflight | 批量大小、不可见时间（必填） |
| `ack` | 确认单条成功，状态机结束 | 无 |
| `changeInvisibleDuration` | 延长处理时间，重算不可见窗口 | 新不可见时间 |
| 不 ack / 超时 / 崩溃 | 消息重新可见，可能被其他消费者取走 | — |

**重试间隔 = 不可见时间 − 实际处理耗时**；超时则立即可重试（间隔 0）。这与 4.x 的延迟级别阶梯完全不同：节奏由业务设置的不可见时间决定。

```java
SimpleConsumer consumer = provider.newSimpleConsumerBuilder()
    .setClientConfiguration(ClientConfiguration.newBuilder().setEndpoints("127.0.0.1:8081").build())
    .setConsumerGroup("order-simple-consumer")
    .setAwaitDuration(Duration.ofSeconds(10))
    .setSubscriptionExpressions(Collections.singletonMap(
        "OrderTopic", new FilterExpression("*", FilterExpressionType.TAG)))
    .build();

while (running) {
    for (MessageView msg : consumer.receive(16, Duration.ofSeconds(30))) {  // 最多 16 条，30s 不可见
        try { handle(msg); consumer.ack(msg); }        // 成功才 ack
        catch (Exception e) { /* 不 ack：30s 后重投；可 changeInvisibleDuration 续期 */ }
    }
}
```

**边界**：服务端分布式存储，`receive` 可能返回空结果（即使有消息），需重试或提高并发（官方明确提示）；不 ack 的消息会被**任意**消费者取走，不保证回原实例；不可见时间设短会重复、设长则故障恢复慢，长任务应配 `changeInvisibleDuration`。

### 9.5 5.x 如何解决 4.x 的问题

| 4.x 问题 | 5.x POP 的解法 | 代价 |
| --- | --- | --- |
| 并行度 ≤ 队列数 | 消息级分发，消费者数不受队列数限制 | 失去队列独占的顺序保证（除非顺序 pop） |
| rebalance 抖动 | 客户端无状态，无队列归属重算 | 负载均衡在 Broker，热点队列仍竞争 |
| 位点丢失 | 服务端存位点 + checkpoint | 依赖 Proxy/Broker 可用性 |
| 客户端重、多语言难 | 协议统一 gRPC，SDK 轻 | 多一跳 Proxy，延迟略增 |
| 顺序锁复杂 | Broker 顺序 pop + 队列锁 | 顺序吞吐仍受单队列限制 |

### 9.6 选型与迁移

已有 4.x 客户端且稳定运行：继续 remoting，按需开 `clientRebalance=false`；新项目/多语言：PushConsumer（简单）或 SimpleConsumer（处理时间不可控、要流式或批量拉取）；严格顺序：4.x 顺序消费或 5.x 顺序 pop（都单队列串行）；消费者数要超过队列数：只能 5.x POP；事务消息消费：5.x 同样支持事务消息，消费侧用 PushConsumer。

**迁移注意**：同一消费组不能混用 4.x 与 5.x 消费类型，要按组灰度、停旧起新；5.x 客户端连 Proxy Endpoint，不是 NameServer。5.5.0 的 Lite Mode / LiteTopic（RIP-83）为百万级 AI 会话提供轻量 topic 与订阅，本质仍是「服务端管订阅与位点 + 事件驱动拉取」，不改变本文主模型。

---

## 10. 消费限流与治理

### 10.1 三层限流

| 层 | 机制 | 默认 | 超限行为 |
| --- | --- | --- | --- |
| 客户端内存 | `pullThresholdForQueue` / `pullThresholdSizeForQueue` / `consumeConcurrentlyMaxSpan` | 1000 条 / 100MB / 2000 | 暂停拉取 50ms |
| 客户端线程 | 消费线程池（20）+ 无界队列 | 20 | 不拒绝，内存增长 |
| Broker | 拉取频率/大小流控、POP inflight 阈值 | 随 Broker 配置 | 返回 `FLOW_CONTROL`，20ms 后重试 |

客户端没有「按队列暂停」之外的限流；业务想限速只能用 `sleep`（占线程）或改用 PullConsumer/SimpleConsumer 自己控制节奏。

### 10.2 堆积治理

| 手段 | 适用 | 代价 |
| --- | --- | --- |
| 扩消费者（≤队列数） | 消费能力不足 | 超过队列数无效 |
| 扩队列 + 扩消费者 | 队列数不够 | 破坏 key→queue 映射，顺序业务要停写 |
| 优化单条（批量写、异步非核心） | 下游慢 | 异步化后位点语义要重设计 |
| 临时转发到多队列新 topic | 紧急扩容 | 多一套消费逻辑 |
| 5.x POP 扩消费者 | 队列数受限 | 顺序语义变化 |

### 10.3 优雅停机

`shutdown()` 的顺序：`consumeMessageService.shutdown(awaitTerminateMillis)` → `persistConsumerOffset()` → `unregisterConsumer(group)` → `mQClientFactory.shutdown()`。

| 配置 | 默认 | 建议 |
| --- | --- | --- |
| `awaitTerminationMillisWhenShutdown` | 0 | 设为大于最长单条处理时间（如 30s） |
| 前置动作 | 无 | 先 `suspend()` 摘流量，再 shutdown |

`awaitTerminateMillis=0` 时，`ThreadUtils.shutdownGracefully(executor, 0)` 先 `shutdown()`，`awaitTermination(0)` 立即返回 false 后调用 `shutdownNow()` 中断在途任务；但无论任务是被中断、还是忽略中断继续跑完，紧随其后的 `persistConsumerOffset()` 只持久化**当时内存中**的位点——在途任务之后完成的位点既不会被本次持久化，周期上报也随客户端关闭而停止，重启后这批消息重复。**重复是安全的，丢失才危险**，默认行为偏保守。

### 10.4 关键监控

核心看四类：**`diff`**（最大位点 − 消费位点，持续增长即积压）、**`consumeRT`**（P99 突增说明下游慢）、**`consumeTPS` / `consumeFailedTPS`**（失败率上升）、**`pullRT` / 流控次数**（拉取跟不上）；另需盯 `%RETRY%` / `%DLQ%` 的 diff，非零即关注。

---

## 11. 边界与排查

### 11.1 重复消费

| 原因 | 验证 | 处置 |
| --- | --- | --- |
| rebalance 交接 | 重复时间与发布/扩缩容对齐 | 幂等；减少实例抖动；5.x POP |
| 位点未上报（5s） | 重复集中在重启前几秒 | 幂等（缩短周期收益有限） |
| 失败重试 | `RECONSUME_TIME > 0` | 修消费逻辑；看 `%RETRY%` |
| 超时回送 | 日志 `send expire msg back` | 缩短单条处理；调大 `consumeTimeout` |
| 位点被重置 | 运维记录 | 重放窗口内幂等 |

### 11.2 「消息丢失」

RocketMQ 是 at-least-once，先排除误判，再看真丢：

| 场景 | 真丢? | 说明 |
| --- | --- | --- |
| 新消费组没收到历史消息 | 否 | 默认从最新位点开始 |
| 广播模式消费失败 | **是** | 直接丢弃，无重试 |
| listener 异步处理后立即返回 SUCCESS | **是** | SDK 推进位点，异步失败没人管 |
| 消息过期被删除 | **是** | `fileReservedTime`（5.5.1 默认 72h）到期删除，位点越界后跳过 |
| Broker 异步刷盘 + 宕机 | 可能 | `flushDiskType=ASYNC_FLUSH` 丢页缓存，靠主从兜底 |
| 位点先提交后处理 | **是** | 默认不是该顺序，自己改位点才会 |

排查顺序：位点与队列最大位点（是否跳过）→ `%DLQ%` → 消息是否过期 → Broker 刷盘配置与主从状态。

### 11.3 消费卡住

| 症状 | 根因 | 验证 | 处置 |
| --- | --- | --- | --- |
| 顺序队列 diff 不动 | 一条消息一直 `SUSPEND` | 线程栈停在该队列；日志反复 `Orderly return not OK` | 修复/跳过后重置位点 |
| 所有队列不动 | 消费线程池打满 | jstack 看 `ConsumeMessageThread_*` 全阻塞 | 查下游超时；扩线程；异步化 |
| 拉取正常但无消费 | `ProcessQueue` dropped 未重建 | 日志 `not be able to consume, because it's dropped` | 触发 rebalance；查路由 |
| 单实例不消费 | 订阅不一致 / 没分到队列 | 对比各实例订阅；看分配结果 | 统一订阅 |

### 11.4 订阅关系不一致（RocketMQ 特有）

**结论**：同一消费组内所有实例的订阅（topic + tag 表达式）必须完全一致。不一致时 Broker 的消费组元数据会被最后一个心跳覆盖，导致部分队列的消息「看起来没人消费」或被错误的 tag 过滤掉。

| 现象 | 原因 |
| --- | --- |
| 某实例分到队列但收不到消息 | 该实例 tag 不匹配，其他实例订阅了 |
| 同组某 topic 没人消费 | 心跳覆盖，Broker 只记住部分订阅 |
| 发布后突然大量积压 | 新版本改了订阅表达式，与老实例冲突 |

处置：发布前用 `mqadmin consumerStatus` 或控制台检查各实例订阅；tag 变更整组滚动，不能灰度混跑。

### 11.5 rebalance 频繁、位点损坏与广播丢位点

| 线索/场景 | 原因 | 处置 |
| --- | --- | --- |
| 每分钟多次 `doRebalance` | 心跳超时、网络抖动、长 GC | 查 GC、网络、Broker 负载 |
| 发布期间连续 rebalance | 实例进出 | 减少实例波动；5.x POP |
| 单 topic 反复 | 路由变化（Broker 上下线） | 查 NameServer/Broker |
| Broker `consumerOffset.json` 损坏 | 磁盘满、异常 kill、手工编辑 | 从 `.bak` 恢复；无备份则接受位点丢失并按时间重置 |
| 广播 `.json` 损坏 / 容器重建 | 本地盘是唯一副本 | 挂持久卷、`setInstanceName`、按 `consumeFromWhere` 重来 |

预防：Broker 磁盘水位告警、定期备份 `store/config/consumerOffset.json`、不手工改文件。

### 11.6 消费线程池打满

5.5.1 不会动态扩缩（`incCorePoolSize` 空实现），线程数固定；队列无界，打满的表现不是拒绝，而是 `ProcessQueue` 堆积 → 流控 → 拉取停止 → diff 上涨。处置：jstack 定位阻塞点、给下游加超时、非核心逻辑异步化（注意位点语义）、适度提高 `consumeThreadMax`。

---

## 12. 高频追问集

| # | 问题 | 一句话答案 |
| --- | --- | --- |
| 1 | Push 还是 Pull？ | 逻辑 Pull：后台线程循环拉 + Broker 长轮询挂起 15s + 本地缓存 + 线程池回调 |
| 2 | 消费线程与拉取线程什么关系？ | 两套线程；消费慢不阻塞拉取，只让缓存堆积触发流控 |
| 3 | rebalance 会重复消费吗？ | 必然。三窗口：视图不一致、5s 位点滞后、在途批次 |
| 4 | 消费失败去哪了？ | **并发**：回 `%RETRY%group`（延迟 `3+reconsumeTimes`），超 16 次进 `%DLQ%group`；**顺序**：默认无限重试（`maxReconsumeTimes=-1` → `Integer.MAX_VALUE`），不走这套 DLQ 判定；广播直接丢 |
| 5 | offset 存哪？ | 集群 RemoteBroker（内存 + 5s 上报 + 拉取顺带）；广播本地 `~/.rocketmq_offsets/.../offsets.json` |
| 6 | 如何保证顺序？ | 同 key 同队列 + `MessageListenerOrderly` + 每队列 JVM 锁 + Broker 租约锁，单线程顺序消费 |
| 7 | 顺序消费为什么卡住？ | `SUSPEND` 把消息放回队头并阻塞整队列，一条毒丸能堵死 |
| 8 | 5.x POP 与 4.x 消费组区别？ | 消息级分发、服务端管位点与不可见时间、消费者无状态；代价是顺序弱化、多一跳 Proxy |
| 9 | 消费者数能超队列数吗？ | 4.x 不能（多余空闲）；5.x POP 可以；顺序消费始终受单队列限制 |
| 10 | 新消费组从哪开始？ | 默认从最新（只消费新消息）；`FIRST` 从 0；`TIMESTAMP` 从 now-30min；有位点时配置不生效 |
| 11 | 位点何时提交，会丢吗？ | 处理成功后更新内存、5s 异步上报；先处理后提交 = at-least-once，只重不丢（广播/异步误用除外） |
| 12 | rebalance 频繁怎么排查？ | 心跳超时、发布扩缩、Broker 上下线、订阅过多、订阅不一致；结构性解法是 5.x POP |
| 13 | 广播模式注意什么？ | 位点本地、失败直接丢、同机多实例设 `instanceName`、容器重建丢位点 |
| 14 | 消息进 DLQ 怎么办？ | 看内容与 `RECONSUME_TIME` 定位原因，修复后重投原 topic，补监控 |

---

## 13. 参考资料

官方文档：

- 5.5.1 Release Notes（2026-08-20）：<https://rocketmq.apache.org/zh/release-notes/2026/08/20/5.5.1/>
- Consumer Types（PushConsumer / SimpleConsumer / PullConsumer）：<https://rocketmq.apache.org/docs/featureBehavior/06consumertype/>
- Consumption Retry（重试状态机、不可见时间）：<https://rocketmq.apache.org/docs/featureBehavior/10consumerretrypolicy/>（中文版：<https://rocketmq.apache.org/zh/docs/featureBehavior/10consumerretrypolicy/>）
- Parameter Constraints（缓存 1024/64MB、线程 20、最大重试 16）：<https://rocketmq.apache.org/docs/introduction/03limits/>
- 5.5.0 Release Notes（Lite Mode / LiteTopic，RIP-83）：<https://rocketmq.apache.org/zh/release-notes/2026/04/10/5.5.0/>
- gRPC Java SDK 示例：<https://github.com/apache/rocketmq-clients>

源码锚点（`rocketmq-all-5.5.1`，本轮已核实）：

- 拉取与入口：`DefaultMQPushConsumerImpl#start`、`#pullMessage`、`#copySubscription`、`#shutdown`、`#persistConsumerOffset`、`#sendMessageBack`、`#sendMessageBackAsNormalMessage`、`#getMaxReconsumeTimes`
- 调度：`PullMessageService#run`、`#executePullRequestImmediately`、`#executePullRequestLater`
- 重平衡：`RebalanceService#run`、`RebalanceImpl#doRebalance`、`#rebalanceByTopic`、`#updateProcessQueueTableInRebalance`、`#removeProcessQueue`、`#getRebalanceResultFromBroker`
- 起始位点与移除：`RebalancePushImpl#computePullFromWhereWithException`、`#removeUnnecessaryMessageQueue`、`#tryRemoveOrderMessageQueue`
- 并发消费：`ConsumeMessageConcurrentlyService#submitConsumeRequest`、`ConsumeRequest#run`、`#processConsumeResult`、`#sendMessageBack`、`#cleanExpireMsg`
- 顺序消费：`ConsumeMessageOrderlyService#ConsumeRequest#run`、`#processConsumeResult`、`#tryLockLaterAndReconsume`、`#lockOneMQ`、`MessageQueueLock#fetchLockObject`
- 位点：`RemoteBrokerOffsetStore#updateOffset`、`#readOffset`、`#persistAll`、`#updateConsumeOffsetToBroker`、`LocalFileOffsetStore#LOCAL_OFFSET_STORE_DIR`、`#persistAll`、`MQClientInstance#startScheduledTask`、`ClientConfig#persistConsumerOffsetInterval`
- 重试/死信：`AbstractSendMessageProcessor#consumerSendMsgBack`、`SendMessageProcessor#handleRetryAndDLQ`、`TopicConfigManager#createTopicInSendMessageBackMethod`
- 5.x POP：`PopMessageProcessor#processRequest`、`#popMsgFromQueue`、`#appendCheckPoint`、`PopBufferMergeService`、`PopReviveService`、`AckMessageProcessor`（`PopConsumerService` 在 `PopMessageProcessor` 中被引用，未定位到独立文件，仅类级提及）

未核实项：

- Broker 侧 `consumerOffset.json` 落盘周期（`flushConsumerOffsetInterval`）：客户端 5s 已核实，Broker 周期未逐行核验。
- 顺序消费 Broker 锁租约时长与 `ProcessQueue.REBALANCE_LOCK_INTERVAL` 的具体数值：只描述机制，未写数字。
- `PopConsumerService` 源码路径：Proxy 模块下猜测路径 404。

> 已核实补充：`SubscriptionGroupConfig` 的 `retryQueueNums = 1`、`retryMaxTimes = 16`；`MessageStoreConfig#fileReservedTime = 72`；`ProcessQueue#cleanExpiredMsg` 单轮最多 16 条且只查队头、超时回送 `delayLevel=3`；`MessageConst.PROPERTY_ORIGIN_MESSAGE_ID = "ORIGIN_MESSAGE_ID"`；`ProcessQueue#getConsumeLock()` 为读写锁，rebalance 侧用写锁 `tryLock(500ms)`。

---

## 14. 附：一页速记

1. **只有 Pull**：PushConsumer = 长轮询（挂起 15s）+ 本地 `ProcessQueue` + 线程池回调；拉取与消费两套线程。
2. **两种模型**：集群 = 队列分配、位点存 Broker、失败重试；广播 = 每实例全量、位点本地、失败丢弃。
3. **并行度 = 队列数**（4.x）；顺序只保证队列内；队列只能增不能减。
4. **三个后台线程**：RebalanceService 20s、PullMessageService 单线程、定时任务（位点 5s / 路由 30s / 心跳 30s）。
5. **流控三闸门**：1000 条 / 100MB / 跨度 2000 → 延迟 50ms；Broker 流控 20ms。
6. **`OFFSET_ILLEGAL` 自愈**：丢 ProcessQueue、冻结位点、立即 rebalance。
7. **rebalance 无协调器**：每个客户端自己拿 `mqAll + cidAll` 排序算；默认平均分配；组内策略必须一致。
8. **交接**：drop（停拉取/停消费）→ persist → remove；在途批次跑完但不进位点 → 重复。
9. **重复三窗口**：视图不一致、5s 位点滞后、在途批次；所以 at-least-once。
10. **并发消费**：线程池 20/20（不动态扩缩）、无界队列、批次默认 1；失败消息转移重试队列，位点继续前进。
11. **顺序消费**：`MessageQueueLock` + Broker 租约锁 + ProcessQueue 读锁；`SUSPEND` 阻塞整队列。
12. **consumeTimeout=15min 不中断线程**：只打标 + 定期把超时消息回送（单轮最多 16 条、只查队头，制造重复）。
13. **失败路径**（并发）：`%RETRY%group`（延迟 `3+reconsumeTimes`，10s 起）；超 16 次 → `%DLQ%group`（1 队列，不自动消费）。**顺序消费默认无限重试**；显式设上限后客户端直投 `%RETRY%`，Broker 对活跃顺序组直接转 `%DLQ%`。
14. **位点**：集群内存 + 5s oneway 上报 + 拉取顺带；广播 `~/.rocketmq_offsets/{clientId}/{group}/offsets.json`。
15. **无位点时**：默认从最新（新组收不到历史）；`FIRST` 从 0；`TIMESTAMP` 从 now-30min。有位点时配置不生效；重置位点必须先停消费者。
16. **5.x POP**：gRPC → Proxy → Broker，消息级分发、服务端位点 + checkpoint + 不可见时间；PushConsumer 同步消费，SimpleConsumer 显式 `receive/ack/changeInvisibleDuration`。
17. **POP 解决**队列数上限、rebalance 抖动、位点丢失；代价是顺序弱化、多一跳 Proxy。
18. **排查口诀**：diff 看能力、重复看交接与重试、卡住看顺序 SUSPEND 与线程池、丢消息先排除「新组从最新」与「广播丢弃」。
19. **一句话**：Push 是长轮询的伪装、rebalance 是各算各的没有裁判、位点是先处理后异步上报——想清楚这三点，重复、卡住、堆积、丢消息就都有了地图。

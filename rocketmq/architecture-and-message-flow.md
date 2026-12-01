# RocketMQ 架构总览与消息流转

> 一句话概括：RocketMQ 的架构可以用「一块公告板 + 一组存储节点 + 两层客户端缓存」概括——
> NameServer 只在内存里维护「哪个 Topic 在哪些 Broker 的哪些队列上」，Broker 用 CommitLog 存消息、用 ConsumeQueue 存索引，
> Producer 与 Consumer 各自缓存路由并自行重试；5.x 再加一层无状态 Proxy，把重平衡与位点从客户端搬回 Broker。
> 把「注册—发现—写入—分发—拉取—提交」的时序与失效窗口讲清楚，绝大多数架构题都能自洽作答。

预计阅读时间：大约 80 分钟

所属主题：[RocketMQ 常见面试题总结](summary.md)

版本基线：本文以 Apache RocketMQ 5.5.x（最新 5.5.1，2026-08-20 发布）为基线，源码锚点统一写作 `类名#方法名`，对应 apache/rocketmq `develop` 分支（5.5.x 线）；4.x 差异在正文与第 6 章单独标注，未逐行核实的细节集中列在「参考资料」末尾。

---

## 0. 阅读路线

| 读者 | 建议阅读 | 关注点 |
| --- | --- | --- |
| 初级 / 刚接触 | 1.1 ~ 1.4、2.1 ~ 2.2、4.1、5.1、9 前 5 题 | 五个组件各干什么、Topic/队列/位点是什么、一条消息怎么被发出去又消费 |
| 中级 / 日常开发 | 2.3 ~ 2.5、3.2 ~ 3.5、4.2 ~ 4.5、5.2 ~ 5.4 | 30s 注册与 30s 拉路由、自动建 Topic 的真实链路、CommitLog 与 ConsumeQueue 的分工、Push 为什么是 Pull |
| 高级 / 准备面试 | 1.5、3.6、4.3 ~ 4.5、5.5、6、8 | NameServer 无状态与 ZK 的取舍、路由不一致窗口、POP 位点模型、版本兼容与排查 |
| 选型 / 架构 | 6.1 ~ 6.5、8.5、Q13 | 5.x 解决了 4.x 的什么、Proxy 多一跳的代价、何时该留在 4.x 形态 |

目录：

1. 组件全景：五个角色与一张部署图
2. 核心概念与 Topic 的物理创建
3. 路由注册与发现：30s、2min 与最终一致
4. 发送全链路：从选队列到 SendResult
5. 消费全链路：Pull、ProcessQueue 与位点
6. 5.x 架构演进：Proxy、POP 与 gRPC 客户端
7. 请求协议与线程模型
8. 边界与排查
9. 高频追问集
10. 参考资料
11. 附：一页速记

---

## 1. 组件全景：五个角色与一张部署图

### 1.1 结论

RocketMQ 集群只有两类服务端进程：**NameServer** 与 **Broker**；5.x 多了一类可选的 **Proxy**。**Producer** 与 **Consumer** 是嵌在业务进程里的 SDK，不是独立服务。

| 角色 | 一句话职责 | 是否存状态 | 典型部署 |
| --- | --- | --- | --- |
| NameServer | 路由公告板：Topic → (Broker, 读写队列数) | 只存内存，不持久化 | 2~3 个对等节点，彼此不通信 |
| Broker | 存消息、建索引、响应收发、管理位点 | 有状态（CommitLog/ConsumeQueue/配置） | 多组 master/slave，按 brokerName 成组 |
| Producer | 拉路由、选队列、发消息、失败重试 | 进程内路由缓存 | 业务进程内 |
| Consumer | 拉路由、重平衡、拉消息、提交位点 | 进程内缓存 + 位点 | 业务进程内 |
| Proxy（5.x） | 协议接入与转发：gRPC/remoting → Broker | **无状态** | 独立集群，或与 Broker 同进程（local） |

```mermaid
flowchart TB
    subgraph Client["客户端侧"]
        P["Producer<br/>remoting / gRPC"]
        C["Consumer<br/>remoting / gRPC"]
    end
    subgraph ProxyLayer["5.x 可选接入层"]
        PR1["Proxy-1<br/>无状态"]
        PR2["Proxy-2<br/>无状态"]
    end
    subgraph Meta["元数据层"]
        NS1["NameServer-1<br/>RouteInfoManager"]
        NS2["NameServer-2<br/>RouteInfoManager"]
    end
    subgraph Storage["存储层"]
        M1["Broker-a Master<br/>brokerId=0<br/>CommitLog + ConsumeQueue"]
        S1["Broker-a Slave<br/>brokerId=1<br/>HA 复制"]
    end
    P -->|30s 拉路由| NS1
    C -->|30s 拉路由| NS2
    P -.->|gRPC| PR1
    C -.->|gRPC| PR2
    PR1 -->|查路由| NS1
    PR1 -->|remoting 转发| M1
    P -->|remoting 直连| M1
    M1 -->|30s 注册/心跳| NS1
    M1 -->|30s 注册/心跳| NS2
    S1 -->|HA 同步 CommitLog| M1
```

### 1.2 机制：NameServer 只做三件事

`NamesrvController` 启动后只做三件事：

1. 起 Netty remoting server，接收 `REGISTER_BROKER`、`UNREGISTER_BROKER`、`GET_ROUTEINFO_BY_TOPIC` 等请求；
2. 持有 `RouteInfoManager`，把 Broker 上报的 Topic 配置展开成「Topic → Broker → 读写队列数」的内存表；
3. 起定时任务扫描 `brokerLiveTable`，把超过心跳期限的 Broker 摘掉。

它**不写磁盘、不与其它 NameServer 同步、不选主**。Broker 每次注册都带全量（或增量）Topic 配置，NameServer 只是把这些配置投影成路由。因此 NameServer 的数据是**可重建的软状态**：进程挂掉重启，最多等 Broker 下一轮注册（默认 30s）就能恢复。

### 1.3 机制：Broker 的「一组两角色」

Broker 以 `brokerName` 成组，组内用 `brokerId` 区分：`brokerId=0` 是 master，`>0` 是 slave。同组 master/slave 存同一份数据：

- **master** 接受生产者写入，也默认接受消费者拉取；
- **slave** 通过 HA 服务同步 CommitLog（master 推送 / slave 拉取），并在本地通过 Reput 服务重建自己的 ConsumeQueue 与 IndexFile；
- `slaveReadEnable` 默认 `false`，slave 一般不承担消费读，主要用于热备与 master 故障后的数据兜底。

存储三件套的属地很清楚：

| 文件/结构 | 位置 | 作用 |
| --- | --- | --- |
| CommitLog | `${storeRoot}/commitlog/` | 全量消息体，所有 Topic 混写，顺序追加 |
| ConsumeQueue | `${storeRoot}/consumequeue/<topic>/<queueId>/` | 每队列一条索引：物理偏移 + 大小 + tag hash |
| IndexFile | `${storeRoot}/index/` | 按 `topic#key` 哈希的倒排索引 |
| 元数据/位点 | `${storeRoot}/config/topics.json`、`subscriptionGroup.json`、`consumerOffset.json` | Topic 配置、订阅组、消费位点 |

CommitLog 与 ConsumeQueue 的 mapped file、刷盘、恢复细节见 [存储引擎专题](storage-engine-commitlog-and-consumequeue.md)，本文只讲它们在消息流转中的位置。

### 1.4 机制：客户端是「带缓存的瘦客户端」

Producer 与 Consumer 都通过 `MQClientInstance` 复用基础设施：同一 JVM 内相同 `clientId`（默认 `ip@instanceName`）只有一个实例，Producer、Consumer、Admin 工具共享路由表、Netty 连接与定时任务（30s 拉路由、30s 心跳、5s 提交位点，见 3.5 与 5.3）。

「瘦」是相对的：4.x remoting 客户端仍承担路由、重平衡、位点、长轮询四件事；5.x gRPC 客户端把这些交给 Proxy/Broker，SDK 只保留收发包、缓存与流控（第 6 章）。

### 1.5 边界：NameServer 为什么敢做成无状态

这是架构题的第一道分水岭。答案不是「简单」，而是「**路由是软状态，允许短暂不一致**」。

| 维度 | NameServer | ZooKeeper |
| --- | --- | --- |
| 一致性 | AP：各节点独立，最终一致 | CP：ZAB 多数派，强一致 |
| 节点关系 | 对等、不通信 | leader/follower，需选主 |
| 持久化 | 无，重启靠 Broker 重注册 | 事务日志 + 快照 |
| 变更通知 | 客户端 30s 轮询 | watch 推送 |
| 故障恢复 | 重启空表，30s 内补齐 | 选举 + 日志回放 |
| 扩容 | 加节点即可 | 按 quorum 规划，扩缩容敏感 |
| 适用 | 可重建的路由投影 | 强一致元数据、选主、分布式锁 |

取舍拆成三条：

1. **路由错误可恢复**。客户端拿到过期路由，最坏是发送超时后重试到别的 Broker，或拉取失败等下一轮路由刷新，不会产生数据不一致。用 ZK 的强一致换不来业务收益，却要付出 quorum 写放大、watch 风暴与运维成本。
2. **NameServer 不做「决策」**。它不做主备切换、不做队列分配、不做事务裁决，只是注册表；没有共识需求，自然不需要共识协议。
3. **代价要主动说**：重启有路由空窗；不同 NameServer 可能短暂不一致；Topic 变更无推送，最坏等「注册 30s + 轮询 30s」。

**追问方向**：Kafka 早年的 ZooKeeper 后来为什么换 KRaft？动机类似（去掉外部强一致系统、降低扩展瓶颈），但 Kafka 的 controller 必须做分区 leader 选举，需要一致性协议；RocketMQ 把决策留在 Broker 侧，NameServer 只做注册表，所以可以更轻。对照见 [Kafka 架构总览](../kafka/architecture-and-request-flow.md)：NameServer ≈ KRaft controller 但只做注册表，队列 ≈ 分区，区别在于 RocketMQ 用「一份 CommitLog + 每队列索引」而非每分区独立日志。

---

## 2. 核心概念与 Topic 的物理创建

### 2.1 概念速查

| 概念 | 含义 | 关键细节 |
| --- | --- | --- |
| Topic | 消息逻辑分类 | 逻辑容器，物理上由多个 MessageQueue 组成 |
| MessageQueue | 队列，并行/顺序单位 | 三元组 `(topic, brokerName, queueId)` 唯一标识 |
| QueueId | 队列在 Broker 内的编号 | 从 0 开始，范围由 `writeQueueNums`/`readQueueNums` 决定 |
| BrokerName | Broker 组名 | 同组 master/slave 共享，靠 brokerId 区分 |
| Tag / Key | 二级分类 / 业务键 | Tag 用于 Broker 侧过滤；Key 写入 IndexFile 供查询，不参与分区 |
| MessageId | 消息唯一标识 | 客户端 `uniqID` 与 Broker `offsetMsgId` 是两套 |
| ConsumerGroup | 消费组 | 同组共享消费逻辑与位点，组内分摊队列 |
| Offset | 消费位点 | 队列粒度；集群模式存 Broker，广播模式存本地 |

**结论先行**：RocketMQ 的「分区」叫队列，并行度只取决于**队列数**，与 Broker 数不是一一对应；一个队列只属于一个 Broker 的 master。

### 2.2 机制：MessageQueue 的三元组与读写队列

```java
MessageQueue mq = new MessageQueue("order-topic", "broker-a", 3);
// topic=order-topic, brokerName=broker-a, queueId=3
```

生产者选队列时，候选集合来自 `TopicPublishInfo#messageQueueList`，由路由中的 `QueueData` 展开：只取 `PermName.isWriteable(perm)` 且存在 master（`brokerId=0`）的 Broker，每个 Broker 展开 `writeQueueNums` 个队列。消费者订阅则按 `readQueueNums` 展开，且只取 `PermName.isReadable(perm)` 的 Broker。

| 配置 | 生产者可见 | 消费者可见 | 后果 |
| --- | --- | --- | --- |
| read = write = 8 | 8 队列 | 8 队列 | 正常 |
| write = 8，read = 4 | 8 队列 | 4 队列 | 高编号 4 个队列的消息永远没人消费 |
| write = 4，read = 8 | 4 队列 | 8 队列 | 4 个队列长期空转，分配不均 |
| perm 去掉 WRITE | 不可见 | 可见 | 只读 Topic |

顺序消息要求读写队列数一致且顺序消费，否则「同一队列内有序」的前提会被破坏，见 [事务与顺序消息专题](transaction-and-ordered-messages.md)。

### 2.3 机制：Topic 在 Broker 上的物理创建

一个 Topic 在某个 Broker 上「存在」，意味着三件事同时成立：

1. `TopicConfigManager.topicConfigTable` 里有它的 `TopicConfig`，并持久化到 `config/topics.json`；
2. 该 Broker 按 `writeQueueNums` 创建 ConsumeQueue 目录，消息写入后由 Reput 逐步填充；
3. 下一次 `registerBrokerAll` 把配置上报 NameServer，`topicQueueTable` 才会出现该 Broker 的 `QueueData`。

`TopicConfig` 的关键字段与默认值（4.9.8 与 5.5.1 相同）：

| 字段 | 默认值 | 说明 |
| --- | --- | --- |
| `readQueueNums` | 16（`defaultReadQueueNums`） | 消费队列数 |
| `writeQueueNums` | 16（`defaultWriteQueueNums`） | 写入队列数 |
| `perm` | `PERM_READ \| PERM_WRITE` | 读写权限位，决定是否出现在路由中 |
| `order` | `false` | 顺序 Topic，影响 Broker 锁与消费约束 |
| `topicFilterType` / `topicSysFlag` | `SINGLE_TAG` / 0 | 过滤方式；系统标记（如重试 Topic） |

注意：16 是「类默认值」，**自动建 Topic 不会用它**——自动建走另一条链路（2.4），实际队列数由客户端默认值与 TBW102 配置共同决定。

### 2.4 机制：自动建 Topic 的真实链路

很多人以为「Broker 收到未知 Topic 就建一个 4 队列的 Topic」，这只说对一半。完整链路是**客户端先兜底、Broker 再继承**：

```mermaid
sequenceDiagram
    autonumber
    participant P as Producer
    participant NS as NameServer
    participant B as Broker
    P->>NS: 拉 order-topic 路由 → 不存在
    P->>NS: 以 isDefault=true 拉 TBW102 路由
    NS-->>P: TBW102 的 QueueData（perm 含 INHERIT）
    P->>P: 队列数 = min(defaultTopicQueueNums=4, TBW102 读队列数)
    P->>B: 向 TBW102 路由选出的 Broker 发送
    B->>B: SendMessageProcessor 发现 Topic 不存在
    B->>B: createTopicInSendMessageMethod 以 TBW102 为模板
    Note over B: 清除 PERM_INHERIT<br/>队列数 = min(客户端 4, 模板写队列数)
    B->>B: 写 topics.json，registerBrokerData 增量注册
    B-->>P: 发送成功（路由尚未全局可见）
    B->>NS: 30s 内下一次注册带上新 Topic
```

关键源码行为（`TopicConfigManager#createTopicInSendMessageMethod`）：

- Broker 启动时若 `autoCreateTopicEnable=true`，创建系统 Topic `TBW102`（`TopicValidator.AUTO_CREATE_TOPIC_KEY_TOPIC`），读写队列数 = `defaultTopicQueueNums`（4.9.8 与 5.5 均为 **8**），perm = `PERM_INHERIT | READ | WRITE`；
- 自动建 Topic 时以 TBW102 为模板：`queueNums = Math.min(clientDefaultTopicQueueNums, defaultTopicConfig.getWriteQueueNums())`，perm 继承后**清掉 `PERM_INHERIT`**；
- 客户端 `defaultTopicQueueNums` 默认 **4**，所以即使 Broker 模板是 8，自动建出来仍是 **4 个队列**；
- 若 `autoCreateTopicEnable=false`，Broker 启动时**仍注册 TBW102，但把 perm 改为纯 READ|WRITE（不含 INHERIT）**；此后创建逻辑因 `PermName.isInherited(perm) == false` 直接放弃，发送返回 `TOPIC_NOT_EXIST`。

生产关闭 `autoCreateTopicEnable` 的理由：

| 理由 | 说明 |
| --- | --- |
| 队列数不可控 | 自动建固定 4 队列（受客户端默认值封顶），后续扩容要改队列数并改变分布 |
| 属性不可控 | perm、顺序属性、消息类型、过滤方式都取模板默认值，事后修正成本高 |
| 路由延迟 | 建完到全局可见最多约 60s，首批消息可能落在临时路由上 |
| 资源与治理 | 任意拼写错误的 Topic 都变成真实资源，占磁盘、污染监控、绕过配额与审批 |
| 命名空间/鉴权 | 生产通常用命名空间 + ACL + 审批建 Topic，自动创建会绕过治理 |

同理，`autoCreateSubscriptionGroup` 默认 `true`，生产建议关闭并由发布流程显式建组，否则心跳会「悄悄」建出一个默认配置的消费组（重试次数、死信策略都不受控）。

### 2.5 边界：位点到底存在哪

集群消费的位点存 Broker 的 `ConsumerOffsetManager`（持久化到 `consumerOffset.json`），客户端每 5s 提交；广播消费存本地 `.rocketmq_offsets`；5.x POP 由 Broker 按 ack 推进。注意「位点存在 Broker」不等于「Broker 跟踪每条消息的投递状态」：4.x 只存每个 `(group, topic, queueId)` 的一个数字，不知道哪条消息被谁消费过，重试与死信靠重试 Topic 与消费端回传，见 [消费与重平衡专题](consumer-and-rebalance.md)。

---

## 3. 路由注册与发现：30s、2min 与最终一致

### 3.1 结论

**Broker 每 30s 向所有 NameServer 注册一次（注册即心跳），NameServer 2 分钟收不到就摘除，客户端每 30s 拉一次路由并缓存在本地。** 三个数字构成路由的最终一致窗口：

| 数字 | 来源 | 含义 |
| --- | --- | --- |
| 30s | `BrokerConfig.registerNameServerPeriod = 30000` | Broker 注册/心跳周期（clamp 到 10s~60s） |
| 2min | `RouteInfoManager.DEFAULT_BROKER_CHANNEL_EXPIRED_TIME = 1000 * 60 * 2` | NameServer 判定 Broker 失联的默认期限 |
| 30s | `ClientConfig.pollNameServerInterval = 30000` | 客户端刷新路由周期 |

### 3.2 机制：Broker 侧——注册就是心跳

`BrokerController#start` 注册固定周期任务：

```java
scheduledFutures.add(this.scheduledExecutorService.scheduleAtFixedRate(() -> {
    if (System.currentTimeMillis() < shouldStartTime) { return; }
    if (isIsolated) { return; }
    BrokerController.this.registerBrokerAll(true, false, brokerConfig.isForceRegister());
}, 1000 * 10,
   Math.max(10000, Math.min(brokerConfig.getRegisterNameServerPeriod(), 60000)),
   TimeUnit.MILLISECONDS));
```

三个细节：

- **初始延迟 10s**：先完成存储恢复，再对外宣告；
- **周期 clamp 在 10s~60s**：配 5s 只按 10s 跑，配 120s 会被压到 60s；
- **`forceRegister` 默认 `true`**：即使 `DataVersion` 没变也强制全量注册，这是 NameServer 重启后快速恢复的关键。

`registerBrokerAll` 拷贝 `topicConfigTable`（按读写权限过滤）→ 构造 `TopicConfigAndMappingSerializeWrapper`（含 `DataVersion`）→ 调 `BrokerOuterAPI#registerBrokerAll`。后者对 `getAvailableNameSrvList()` 里**每个** NameServer 并发发 `REGISTER_BROKER`，用 `CountDownLatch` 等待，单个失败只记日志：

```java
for (final String namesrvAddr : nameServerAddressList) {
    brokerOuterExecutor.execute(() -> {
        try {
            RegisterBrokerResult result = registerBroker(namesrvAddr, oneway, timeoutMills, requestHeader, body);
            if (result != null) { registerBrokerResultList.add(result); }
        } catch (Exception e) {
            LOGGER.error("Failed to register current broker to name server. TargetHost={}", namesrvAddr, e);
        } finally { countDownLatch.countDown(); }
    });
}
```

**为什么必须注册所有 NameServer**：NameServer 之间不同步，只注册一个，客户端连到另一个就看不到这个 Broker。返回的 `RegisterBrokerResult` 带 master 地址与 HA 地址：slave 靠它得知 master 是谁、HA 连哪里。

> 5.x 注册头可携带 `heartbeatTimeoutMillis`，NameServer 用它替代默认 2 分钟；不携带则回落。别把 `BrokerConfig.brokerHeartbeatInterval`（默认 1000ms，仅 controller 模式/slave acting master 的存活心跳）与「30s 注册」混为一谈。

### 3.3 机制：NameServer 侧——RouteInfoManager 的表结构

`RouteInfoManager` 用一把 `ReentrantReadWriteLock` 保护多张 `ConcurrentHashMap`，核心是下面五张：

| 表 | 键 → 值 | 写入时机 | 读用途 |
| --- | --- | --- | --- |
| `topicQueueTable` | topic → (brokerName → `QueueData`) | 注册时按 TopicConfig 展开 | `TopicRouteData.queueDatas` |
| `brokerAddrTable` | brokerName → `BrokerData` | 注册/注销 | master/slave 地址 |
| `clusterAddrTable` | clusterName → Set<brokerName> | 首次注册/最后注销 | 集群列表、运维查询 |
| `brokerLiveTable` | `BrokerAddrInfo` → `BrokerLiveInfo` | 每次注册刷新时间戳 | 过期扫描、DataVersion 比较 |
| `topicQueueMappingInfoTable` | topic → (brokerName → `TopicQueueMappingInfo`) | 静态 Topic 映射 | 5.x 静态 Topic 路由 |

`QueueData` 只有 `brokerName`、`readQueueNums`、`writeQueueNums`、`perm`、`topicSysFlag` 五个字段。`pickupTopicRouteData(topic)` 在读锁下取 `topicQueueTable` 的队列数据与 `brokerAddrTable` 的地址，**两者缺一即返回 `null`**（客户端认为「没有路由」）；静态 Topic 映射存在时一并带上。

`registerBroker` 有两个容易忽略的点：

1. **只有 master 或「prime slave」写 `topicQueueTable`**。prime slave 指 5.x slave-acting-master 场景下 brokerId 最小的 slave；它注册时会去掉自己的写权限，避免客户端把写请求发给代理 master。
2. **`DataVersion` 不变则跳过 Topic 展开**。Broker 每次带全量 Topic 太重，NameServer 用配置版本号判断「Topic 表是否变过」，没变就不重建 `QueueData`。

### 3.4 机制：失联剔除与「最终一致」的推导

NameServer 定时遍历 `brokerLiveTable`，判定条件是 `lastUpdateTimestamp + heartbeatTimeoutMillis < now`，默认 timeout 2 分钟；关闭 channel 后 `onChannelDestroy` 提交异步注销：从 `brokerLiveTable`、`brokerAddrTable`、`clusterAddrTable` 移除，并把该 brokerName 从所有 `topicQueueTable` 条目中删除。因此 **Broker 实际宕机到路由消失，最长约 2 分钟**（再加扫描周期）。

「最终一致」是四段延迟的叠加：

```
Broker 配置变更
  → 下一次注册（≤30s，forceRegister 保证）
  → 各 NameServer 分别更新（无节点间同步）
  → 客户端下一次轮询（≤30s）
  → 本地路由表生效
```

**最坏约 60s**，新建 Topic 的首批消息可能在这个窗口内「路由不可见」。5.x 提供 `enableSingleTopicRegister`（默认 `false`）：建 Topic 后立即做一次增量注册，把窗口压到一个 RTT；代价是注册请求变多。

### 3.5 机制：Producer 侧——同步兜底 + 异步轮询

`MQClientInstance#startScheduledTask` 注册 30s 的路由刷新任务（初始延迟 10ms）：

```java
this.scheduledExecutorService.scheduleAtFixedRate(() -> {
    MQClientInstance.this.updateTopicRouteInfoFromNameServer();
}, 10, this.clientConfig.getPollNameServerInterval(), TimeUnit.MILLISECONDS);
```

无参版本汇总「所有消费者的订阅 Topic + 所有生产者的发布 Topic」，再逐个调用三参版本。三参版本的关键步骤：

1. `lockNamesrv.tryLock(3000ms)`：同一实例同一时刻只允许一个路由请求，避免并发打爆 NameServer；
2. 普通 Topic 走 `getTopicRouteInfoFromNameServer(topic, 3000ms)`；`isDefault=true` 时拉 TBW102 路由并缩放队列数；
3. 用 `topicRouteDataChanged(old)` 做差异比较，没变且 `isNeedUpdateTopicRouteInfo` 为 false 就跳过；
4. 变了则更新 `brokerAddrTable`、静态 endpoint 表、所有 Producer 的 `TopicPublishInfo`、所有 Consumer 的订阅队列集合，最后写 `topicRouteTable` 缓存。

**发送时的同步兜底**在 `DefaultMQProducerImpl#tryToFindTopicPublishInfo`：本地无可用路由时先同步拉一次该 Topic；仍没有，再以 `isDefault=true` 拉 TBW102；两次都失败才抛 `MQClientException: No route info of this topic`。所以首次发送的延迟里可能包含一次 3s 超时的 NameServer 请求。

### 3.6 边界：NameServer 全挂了，还能发消息吗

**结论：已运行的客户端还能发已有 Topic 的消息，但不能发现新 Topic/新 Broker；客户端重启后基本不可用。**

| 场景 | 是否可用 | 原因 |
| --- | --- | --- |
| 生产者发已知 Topic（路由已缓存） | ✅ | 直连 Broker，不经过 NameServer |
| 生产者发新 Topic | ❌ | 拿不到路由；自动建也依赖 TBW102 路由 |
| 消费者继续消费已分配队列 | ✅ | 位点在 Broker，拉取直连 Broker |
| 消费者扩缩容触发重平衡 | ⚠️ | 可用缓存路由，但新队列/新 Broker 不可见 |
| 客户端进程重启 | ❌ | 本地缓存为空 |
| Broker 重启后恢复路由 | ✅（30s 后） | Broker 向所有 NameServer 重注册 |

这解释了为什么 NameServer 可以「随便重启」：它不是数据面，Broker 与客户端都有自愈路径。但**不能长期全挂**——路由变更、扩缩容、故障摘除都会失效，故障会被放大成「新实例起不来、坏 Broker 一直被选中」。

### 3.7 实践与追问

- 部署至少 2 个 NameServer（通常 3 个），客户端配置全部地址、分号分隔；无状态，不需要奇数节点。
- 建 Topic 后立刻发送报「无路由」，先等 30~60s 再判断；`namesrv.log` 的 `broker channel expired` 频繁出现，说明 Broker 心跳/网络有问题。
- 追问：**客户端为什么不订阅 NameServer 变更？** NameServer 无状态、无推送通道；轮询 30s 的代价远小于维护长连接与变更广播的复杂度，且路由错误本身可重试恢复。

---

## 4. 发送全链路：从选队列到 SendResult

### 4.1 结论与全景时序

发送分三段：**客户端选队列并重试 → Broker 校验并写 CommitLog → 异步构建 ConsumeQueue/IndexFile**。第三段不在发送响应路径上，这是写入吞吐高的关键，也是「消息已发送成功但消费者暂时看不到」的原因；选队列、重试与故障规避的细节见 [生产者发送专题](producer-and-message-sending.md)。

```mermaid
sequenceDiagram
    autonumber
    participant P as Producer
    participant NS as NameServer
    participant B as Broker Master
    participant CL as CommitLog
    participant RP as ReputMessageService
    participant CQ as ConsumeQueue / IndexFile
    P->>NS: 路由过期或首次发送，拉 TopicRouteData
    NS-->>P: QueueData + BrokerData
    P->>P: topicRouteData2TopicPublishInfo<br/>selectOneMessageQueue()
    P->>B: SEND_MESSAGE_V2（topic/queueId/body/properties）
    B->>B: SendMessageProcessor 校验 Topic、队列、权限、大小
    B->>CL: asyncPutMessage → mappedFile.appendMessage
    CL-->>B: AppendMessageResult(phyOffset, queueOffset)
    B-->>P: SendResult(SEND_OK / FLUSH_DISK_TIMEOUT / SLAVE_NOT_AVAILABLE)
    Note over CL,RP: 响应已返回，索引异步构建
    CL->>RP: onCommitLogAppend → wakeup
    RP->>CQ: doDispatch：BuildConsumeQueue + BuildIndex
```

### 4.2 机制：客户端怎么选队列

候选队列在路由刷新时由 `MQClientInstance#topicRouteData2TopicPublishInfo` 生成：只展开可写、且有 master 的 Broker，每个 Broker 按 `writeQueueNums` 生成 `MessageQueue(topic, brokerName, i)`。

选择逻辑在 `TopicPublishInfo#selectOneMessageQueue`：每个发送线程持有 `ThreadLocalIndex`，`incrementAndGet() % messageQueueList.size()` 做**线程内轮询**。重试时调用 `selectOneMessageQueue(lastBrokerName)`：最多尝试 `size` 次，跳过上一次失败的 Broker，全在同一 Broker 才回退。

`MQFaultStrategy` 是外层策略：`sendLatencyFaultEnable=false`（默认）时由 `TopicPublishInfo` 只做「避开 lastBrokerName」；开启后 `MQFaultStrategy` 按发送延迟/失败把 Broker 标记为「一段时间不可用」，选队列时优先避开。它解决「某个 Broker 慢，轮询仍把消息分给它」，代价是额外的延迟采样与状态维护。

### 4.3 机制：客户端发送与重试

`DefaultMQProducerImpl#sendDefaultImpl` 的主循环：

| 步骤 | 行为 | 默认值/边界 |
| --- | --- | --- |
| 校验 | Topic 非空、body 非空、大小 ≤ `maxMessageSize` | 4MB |
| 取路由 | `tryToFindTopicPublishInfo`，必要时同步拉 NameServer | 单次 3s 超时 |
| 选队列 | `selectOneMessageQueue(lastBrokerName)` | 线程内轮询 |
| 发送 | `sendKernelImpl` → `MQClientAPIImpl#sendMessage` | `sendMsgTimeout=3000ms` |
| 失败重试 | 换 Broker 重发，最多 `retryTimesWhenSendFailed` 次 | 2 次（总共 3 次） |
| 压缩 | body 超过 `compressMsgBodyOverHowmuch` 时压缩 | 4KB |

`sendKernelImpl` 还会：按 body 大小与压缩设置 `sysFlag`；生成客户端 `uniqID`（IP、进程号、时间戳、序列号）；查找 master 地址（`findBrokerAddressInPublish`，只有 master 可写）；构造 `SendMessageRequestHeader`（producerGroup、topic、queueId、bornTimestamp、flag、properties 等）。

### 4.4 机制：Broker 侧的校验与写入

`SendMessageProcessor#processRequest` 在业务线程池里按顺序校验：

1. **Topic 是否存在**：不存在则尝试自动创建（2.4），失败返回 `TOPIC_NOT_EXIST`；
2. **队列是否合法**：`queueId` 必须在 `[0, writeQueueNums)`，否则 `INVALID_PARAMETER`；
3. **权限**：Topic 的 perm 必须可写；
4. **消息合法性**：body 大小、properties 长度、Topic 名长度、必要属性；
5. **特殊消息**：事务/延迟消息转交对应处理器（半消息写 half topic、延迟消息改投 schedule topic），见 [事务与顺序消息专题](transaction-and-ordered-messages.md) 与 [延迟/重试/过滤专题](delay-retry-and-filtering.md)。

校验通过后调 `messageStore.asyncPutMessage(msg)`，落到 `CommitLog#asyncPutMessage`：在 `putMessageLock` 内取最后一个 mapped file、调用 `mappedFile.appendMessage`，成功后 `handleDiskFlushAndHA` 按刷盘/复制策略等待，最后返回 `PutMessageResult`。

写入路径的三个关键点：

| 点 | 说明 | 代价 |
| --- | --- | --- |
| 单文件顺序追加 | CommitLog 默认 1GB 一个 mapped file，写满滚动 | 单机写入串行化在 `putMessageLock` 上 |
| 刷盘策略 | `ASYNC_FLUSH`（默认，后台每 500ms）或 `SYNC_FLUSH`（GroupCommitService 组提交） | 同步刷盘吞吐降一个量级 |
| 主从复制 | `ASYNC_MASTER`（默认）或 `SYNC_MASTER`（等 slave ack） | 同步复制受 RTT 与 slave 磁盘影响 |

`PutMessageStatus` 决定响应码：

| 状态 | 响应 | 含义 |
| --- | --- | --- |
| `PUT_OK` | `SEND_OK` | 写入成功（按策略可能只进了 page cache） |
| `FLUSH_DISK_TIMEOUT` | `FLUSH_DISK_TIMEOUT` | 同步刷盘超时，消息可能已写入但未落盘 |
| `FLUSH_SLAVE_TIMEOUT` | `FLUSH_SLAVE_TIMEOUT` | 同步复制等 slave 超时 |
| `SLAVE_NOT_AVAILABLE` | `SLAVE_NOT_AVAILABLE` | 同步复制但无可用 slave |
| `MESSAGE_SIZE_EXCEEDED` | `MESSAGE_ILLEGAL` | 超过 `maxMessageSize` 或属性非法 |
| `SERVICE_NOT_AVAILABLE` | `SERVICE_NOT_AVAILABLE` | 存储层不可用（磁盘满、只读等） |

最容易忽略的是前三个：**`SEND_OK` 不等于落盘，`FLUSH_*` 也不等于失败**。可靠性语义与配置组合见 [可靠性与运维选型专题](reliability-operations-and-selection.md)。

`SendResult` 里最常用的是 `msgId`（客户端 `uniqID`）、`offsetMsgId`（storeHost + 物理偏移）、`queueOffset` 与 `sendStatus`；前两者不是一回事，只有 `offsetMsgId` 能直接定位 CommitLog 位置。

### 4.5 机制：ConsumeQueue 与 IndexFile 是异步补的

消息写入 CommitLog 后，`ReputMessageService` 从 `reputFromOffset` 顺序读取，构造 `DispatchRequest`，再由 `DefaultMessageStore#doDispatch` 依次调用 dispatcherList。dispatcher 在存储初始化时按顺序注册：

```java
this.dispatcherList.addLast(new CommitLogDispatcherBuildConsumeQueue());
this.dispatcherList.addLast(new CommitLogDispatcherBuildIndex());
this.dispatcherList.addLast(new CommitLogDispatcherBuildTransIndex());
if (messageStoreConfig.isEnableCompaction()) this.dispatcherList.addLast(new CommitLogDispatcherCompaction(compactionService)); // 默认 true
```

| Dispatcher | 产出 | 说明 |
| --- | --- | --- |
| `BuildConsumeQueue` | ConsumeQueue 的 20B 单元 | 只处理非事务/已提交消息；prepared/rollback 跳过 |
| `BuildIndex` | IndexFile 条目 | `messageIndexEnable=true` 时按 `topic#key` 建倒排索引 |
| `BuildTransIndex` | 事务索引 | 供事务消息回查/恢复 |
| `BuildCompaction` | CompactionLog | `enableCompaction` 默认 `true` 时最后追加；关闭则只有前三个 |

ConsumeQueue 的存储单元固定 20 字节：**8B CommitLog 物理偏移 + 4B 消息大小 + 8B Tag hash**；文件默认 30 万个单元（约 6MB），写满滚动。消费时先按 `queueOffset` 定位单元、拿物理偏移，再回 CommitLog 读消息体——这就是「两次读」的来源。

IndexFile 条目也是 20 字节（key hash 4B + 物理偏移 8B + 时间差 4B + 下一个索引位置 4B），文件由 40B 头 + 500 万哈希槽 × 4B + 2000 万条目 × 20B 组成，约 420MB。按 Key 查询：`topic#key` 哈希 → 槽 → 链表 → 比对时间与 Key。

**边界**：Reput 是异步的，`dispatchBehindBytes` 会短暂大于 0。写入成功但消费者看不到，通常是 Reput 落后（磁盘慢、消息体大、dispatch 线程忙），不是消息丢了。反过来，ConsumeQueue 损坏/丢失可从 CommitLog 重建，但需要停机恢复——这是「CommitLog 是唯一真相」的另一面。

---

## 5. 消费全链路：Pull、ProcessQueue 与位点

### 5.1 结论：Push 是 Pull 的封装

RocketMQ 没有真正的服务端推送。`DefaultMQPushConsumer` 内部仍是 `PullMessageService` 按队列发 `PULL_MESSAGE`，拉到消息放进 `ProcessQueue`，再提交给消费线程池执行 listener。「Push」只是把这套循环封装成「注册监听器」的编程模型；重平衡、位点与流控细节见 [消费与重平衡专题](consumer-and-rebalance.md)。

```mermaid
flowchart LR
    A["RebalanceService 每 20s"] --> B["分配 MessageQueue"]
    B --> C["PullMessageService<br/>每 mq 一个 PullRequest"]
    C --> D["Broker 读 ConsumeQueue → CommitLog"]
    D --> E["ProcessQueue 缓存 + 流控"]
    E --> F["消费线程池（默认 20）"]
    F --> G{"listener 返回"}
    G -->|SUCCESS| H["OffsetStore.updateOffset"]
    G -->|FAILURE| I["回传重试 Topic / 延迟重投"]
    H --> J["每 5s 提交 Broker"]
```

### 5.2 机制：拉取与流控

`DefaultMQPushConsumerImpl#pullMessage` 的关键参数：

| 参数 | 默认值 | 作用 |
| --- | --- | --- |
| `pullBatchSize` | 32 | 单次拉取最多条数 |
| `pullThresholdForQueue` | 1000 | 单队列本地缓存条数上限 |
| `pullThresholdSizeForQueue` | 100 | 单队列本地缓存大小上限（MB） |
| `consumeConcurrentlyMaxSpan` | 2000 | 并发消费时本地最大位点跨度 |
| `consumeMessageBatchMaxSize` | 1 | 一次回调投递的最大条数 |
| `consumeThreadMin` / `consumeThreadMax` | 20 / 20 | 消费线程池大小 |

流控在发起拉取前：缓存条数超 `pullThresholdForQueue` 或大小超 `pullThresholdSizeForQueue`，延迟 50ms；并发消费时 `ProcessQueue` 最大/最小位点差超过 `consumeConcurrentlyMaxSpan` 也延迟，防止一条慢消息卡住整条队列。结果 `NO_NEW_MSG`/`NO_MATCHED_MSG` 时修正 `nextOffset`；`OFFSET_ILLEGAL` 时按 `OffsetStore` 或 `autoOffsetReset` 重新定位。

Broker 侧 `PullMessageProcessor` 先读 ConsumeQueue 拿物理偏移，再回 CommitLog 读消息体；无新消息且 `longPollingEnable=true`（默认）时请求被**挂起**（长轮询），直到有新消息、超时或客户端断开。`shortPollingTimeMills=1000` 只在关闭长轮询时生效。

### 5.3 机制：消费、位点与重试

并发消费流程：

1. `ProcessQueue` 收到消息后，`ConsumeMessageConcurrentlyService` 按 `consumeMessageBatchMaxSize` 切批，提交线程池；
2. listener 返回 `CONSUME_SUCCESS`：从 `ProcessQueue` 移除，`OffsetStore.updateOffset(mq, offset+1, increaseOnly=true)`；
3. 返回 `RECONSUME_LATER` 或抛异常：消息发回重试 Topic `%RETRY%<group>`，按重试次数进入不同延迟级别；超过最大次数进死信 Topic `%DLQ%<group>`；
4. `RemoteBrokerOffsetStore#persistAll` 每 5s 提交位点；重平衡/关闭时也提交一次。

两个关键语义：

- **位点是「下一条要消费的位置」**，不是「最后消费的位置」，提交 `offset+1`；
- **位点提交与业务处理不原子**：先处理后提交会重复，先提交后处理会丢消费。RocketMQ 默认「至少一次」，业务必须幂等。

### 5.4 机制：重平衡的触发点

`RebalanceService` 的循环（默认 20s 一次，未平衡 1s 后重试）只是定时兜底，真正触发点有：

| 触发点 | 机制 |
| --- | --- |
| 消费者启动/关闭 | 向所有 Broker 发心跳，Broker 更新成员列表 |
| 订阅关系变化 | `subscribe` 后本地订阅表变化 |
| 路由变化 | 30s 路由刷新发现队列数/Broker 变化 |
| 队列数变更 | 建 Topic/扩队列后 `readQueueNums` 变化 |
| Broker 上下线 | 路由表变化 + 心跳失败 |

重平衡分两步：先从 Broker 拉同组消费者 ID 列表（`GET_CONSUMER_LIST_BY_GROUP`），再按分配策略（默认 `AllocateMessageQueueAveragely`）把队列分给各实例；随后为新增队列创建 `ProcessQueue` 与 `PullRequest`，为移除队列停止拉取并提交位点。**分配在客户端做**，所以 4.x 消费组对成员变更很敏感：一次发布可能触发全组重新分配，造成短暂停顿与重复消费。5.x 的 POP 把这件事搬到 Broker。

### 5.5 机制：5.x POP 的位点模型

POP 不是新协议，而是 **Broker 侧的消息级投递模型**：

1. 消费者发 `POP_MESSAGE`，带 `consumerGroup`、`topic`、`maxMsgNums`（上限 32）、`invisibleTime`；
2. Broker 的 `PopMessageProcessor` 选队列、加队列锁、读 ConsumeQueue/CommitLog，为每条消息生成 **receipt handle**（`PROPERTY_POP_CK`，内含队列、位点、popTime、invisibleTime、reviveQueueId）；
3. 同时把 **checkpoint（CK）** 写入 revive Topic（按 `reviveQueueNum` 默认 8 个队列分片），表示「这批消息已被取出，invisibleTime 内不能重复投递」；
4. 消费者处理完发 `ACK_MESSAGE`（带 receipt handle），Broker 把 ack 写入 revive Topic，`PopReviveService` 合并 CK/ACK 后推进位点；时间不够发 `CHANGE_INVISIBLE_TIME` 延长；
5. 超时未 ack，`PopReviveService` 扫描 revive Topic 重新投递（通常进重试 Topic），实现「至少一次」。

| 维度 | 4.x 队列级消费组 | 5.x POP |
| --- | --- | --- |
| 分配单位 | 队列 | 消息（一次 pop 一批） |
| 分配者 | 客户端重平衡 | Broker |
| 消费者状态 | 持有队列、ProcessQueue、位点缓存 | 无状态，只持有 receipt handle |
| 扩缩容 | 触发重平衡，队列迁移 | 直接增减实例 |
| 位点 | 队列位点，客户端提交 | Broker 侧 POP 位点 + ack |
| 顺序 | 队列内有序 | 默认不保证；`isOrder=true` 用 `ConsumerOrderInfoManager` 保序 |
| 语义 | 至少一次 | 至少一次（invisible time 到期重投） |
| 代价 | 重平衡抖动、队列粒度限制并行度 | 依赖 Broker、revive 链路复杂、receipt handle 有时效 |

POP 的边界要主动说：`maxMsgNums` 上限 32；单条处理时间必须小于 invisibleTime，否则会被重复投递；ack 丢失导致重复消费；顺序消费退化为「队列内串行 + Broker 记录进度」，吞吐低于并发消费。

### 5.6 边界与追问

- **Push 消费者不是「Broker 推」**：Broker 只挂起请求，数据仍是客户端拉的，消费速率由客户端控制，天然背压。
- **消费位点在 Broker，但 Broker 不知道「哪条被处理过」**：4.x 只有一个数字；POP 才有逐条 ack 状态。
- **重平衡不是越快越好**：20s 周期 + 1s 重试是「收敛速度 vs 抖动成本」的折中；频繁重平衡放大重复消费。
- 追问：为什么消费并行度受 `readQueueNums` 限制？因为一个队列同一时刻只能分给组内一个消费者（4.x），或被一个 POP 请求锁定（5.x 单队列内仍串行）。

---

## 6. 5.x 架构演进：Proxy、POP 与 gRPC 客户端

### 6.1 结论：5.x 不是换存储，而是换接入与消费模型

5.x 的存储模型（CommitLog + ConsumeQueue）没有本质变化，NameServer 也仍在。真正变化是两件事：

1. **接入层**：新增无状态 Proxy，客户端可用 gRPC/protobuf 只连 Proxy，不再直连 Broker；
2. **消费模型**：POP 把重平衡与位点从客户端搬到 Broker，消费者变成无状态。

这两件事共同解决了 4.x 的三个结构性问题。

### 6.2 4.x 的三个结构性问题

| 问题 | 具体表现 | 根因 |
| --- | --- | --- |
| 客户端过重 | Java SDK 内有路由、重平衡、位点、长轮询、心跳五套逻辑；线程多、升级难；多语言 SDK 各写一遍 | 所有协调逻辑在客户端 |
| 重平衡抖动 | 发布/扩缩容触发全组重新分配，队列迁移造成停顿与重复消费；队列数决定并行度上限 | 队列级分配 + 客户端计算 |
| 语言与接入绑定 | 私有 remoting 协议；客户端必须直连 Broker 地址；云上网络/网关/多语言不友好 | 协议与部署形态耦合 |

### 6.3 机制：Proxy 是无状态接入层

`ProxyStartup` 的 cluster 模式：读 `ProxyConfig`（`proxyMode`、`namesrvAddr`、端口、线程池）→ 创建 `DefaultMessagingProcessor`（local 模式则内嵌 `BrokerController`）→ 起 gRPC 数据面 `GrpcServer` 并注册 `GrpcMessagingApplication`（SendMessage/ReceiveMessage/AckMessage/ChangeInvisibleDuration/EndTransaction 等）→ 起 `RemotingProtocolServer` 兼容 4.x 客户端。

它**不存任何持久状态**：路由从 NameServer 查（可缓存）、位点在 Broker、消息在 Broker。因此：

- 可任意增减 Proxy 实例，放在 LB 后面；
- Proxy 挂掉只影响新连接，客户端重连到另一个 Proxy 即可；
- 但 Proxy 多一跳，且成为新的容量/故障点；Proxy 与 Broker 版本要对齐（8.4）。

### 6.4 机制：gRPC 客户端的两种模型

5.x 官方多语言客户端（rocketmq-clients，基于 gRPC/protobuf）提供两种消费模型：

| 模型 | 编程方式 | 位点/重平衡 | 适用 |
| --- | --- | --- | --- |
| `SimpleConsumer` | 显式 `receive(maxNum, invisibleDuration)` → 处理 → `ack`；可 `changeInvisibleDuration` | Broker 侧 POP；无重平衡 | 异步、批量、处理时间可控、需要精细流控 |
| `PushConsumer` | 注册 listener，SDK 后台 receive 循环 + 本地缓存 + 流控 + 消费线程池 | 底层仍是 POP/receive，对使用者隐藏 | 大多数业务，迁移 4.x Push 习惯 |

`PushConsumer` 的「推」同样是封装：SDK 内部持续 `receive`，把消息放进本地缓存，按 `maxCacheMessageCount`/`maxCacheMessageSizeInBytes` 流控，再投递 listener；失败不 ack，等 invisibleTime 到期重投。它与 4.x Push 的差别在于**没有客户端重平衡**，实例扩缩容不影响队列分配。

5.x 还把主备切换从 DLedger/人工改为 controller 模式（`enableControllerMode`，**5.5.1 起 DLedger 模式标记废弃**），定时消息从固定 18 档升级为时间轮任意时间（`timerWheelEnable`）。5.5.1 同时把 fastjson 1.x 移出发行包、修复 tiered storage/Lite Mode/Proxy/store 稳定性问题，升级要重点回归 Proxy 与主备切换。

### 6.5 边界与选型

**值得上**：多语言客户端多、消费者弹性大（K8s HPA）、需要消息级流控/逐条 ack、希望客户端不直连 Broker。**可以留在 4.x**：纯 Java 且消费者稳定、对 P99 极敏感不能接受多一跳、依赖 4.x 客户端行为、没精力维护 Proxy 集群。

**成本清单**：Proxy 集群的部署/监控/扩容；gRPC 客户端与 4.x API 不兼容（要改代码）；receipt handle 有时效，业务要处理「重复投递 + ack 失败」；顺序消息在 POP 下吞吐下降；跨版本混部需严格对齐。

---

## 7. 请求协议与线程模型

### 7.1 remoting：私有二进制协议 + Netty

remoting 帧结构是「4 字节总长度 + 头（序列化类型、头长度）+ 头 + body」：

| 部分 | 内容 |
| --- | --- |
| 长度字段 | 整个帧的字节数，用于拆包 |
| header | `RemotingCommand`：code、language、version、opaque（请求 ID）、flag、remark、extFields |
| body | 业务负载（消息体、路由 JSON 等） |

服务端 `NettyRemotingServer` 默认 boss 1 线程 + selector 3 线程（`serverSelectorThreads`）+ worker 8 线程（`serverWorkerThreads`）处理连接与编解码，`NettyServerHandler#channelRead0` 解出 `RemotingCommand` 后按 `code` 查 `processorTable`，交给「处理器 + 业务线程池」：

| 请求码 | 处理器 | 线程池 | 默认大小 |
| --- | --- | --- | --- |
| `SEND_MESSAGE` / `SEND_MESSAGE_V2` | `SendMessageProcessor` | `sendMessageExecutor` | `min(cpu, 4)` |
| `PULL_MESSAGE` | `PullMessageProcessor` | `pullMessageExecutor` | `16 + 2 × cpu` |
| `HEART_BEAT` | `ClientManageProcessor` | `heartbeatExecutor` | 独立配置 |
| `UPDATE_CONSUMER_OFFSET` / `GET_CONSUMER_LIST_BY_GROUP` | `ConsumerManageProcessor` | `consumerManageExecutor` | 独立配置 |
| 其它（查询/事务/管理） | `QueryMessageProcessor` / `EndTransactionProcessor` / `AdminBrokerProcessor` | 对应线程池 | 独立配置 |

所有池都是 `core == max`、有界 `LinkedBlockingQueue`、`keepAlive=60s`。**发送线程池队列满**时 Broker 返回 `SYSTEM_BUSY`（remark 常见 `[TIMEOUT_CLEAN_QUEUE] broker busy, start flow control for a while`），这是排查「发送超时」的第一现场。

### 7.2 gRPC：protobuf 定义与 Proxy 内的服务实现

protobuf 定义在 `rocketmq-apis` 仓库（作为 `rocketmq` 的 submodule 引入），生成 Java stub；Proxy 侧 `GrpcMessagingApplication` 实现数据面服务，`ProxyStartup#createGrpcServerBuilder` 构建 `GrpcServer`（基于 Netty），可挂 TLS 与鉴权/日志/指标拦截器。

线程池由 `grpcThreadPoolNums = 16 + 2 × cpu`、`grpcThreadPoolQueueCapacity = 100000` 控制；业务处理最终落到 `MessagingProcessor` 的各个 Processor，再通过 remoting 调 Broker。一条发送请求依次经过：业务线程 → Netty IO 线程（解码）→ `sendMessageExecutor`（校验/调用存储）→ CommitLog 追加（`putMessageLock`）→ 刷盘/HA 线程 → `ReputMessageService`（异步建 CQ/Index）。

---

## 8. 边界与排查

### 8.1 NameServer 全挂

已运行且路由已缓存的 Producer 可继续发已知 Topic，Consumer 可继续消费已分配队列；但新 Topic、新队列、客户端重启全部不可用，Broker 故障也无法被摘除。处置只有一条：尽快恢复 NameServer，Broker 会在 30s 内重新注册；期间不要重启业务实例。

### 8.2 路由不一致导致「发到错误 Broker」

典型场景：Broker A 已宕机，但 NameServer 还没到 2 分钟过期，客户端路由里仍有 A 的队列。

- 生产者：选中 A 的队列 → 连接失败/超时（3s）→ 重试时 `selectOneMessageQueue(lastBrokerName)` 避开 A → 最多 2 次；若 Topic 只有 A 一个 Broker，则发送失败。消费者会继续向 A 的队列发 `PULL_MESSAGE`，失败后按 `ClientConfig` 的 `pullTimeDelayMillsWhenException`（默认 1000ms；`DefaultMQPushConsumerImpl` 字段初值 3000，构造时被该配置覆盖）延迟重试，直到路由刷新/重平衡移除该队列。
- 排查：`mqadmin topicRoute` 看 NameServer 返回的 Broker 是否包含已下线节点；对比 `clusterList` 与实际进程；看客户端 `connect to <addr> failed` 日志。

### 8.3 Topic 未创建 / 队列数不匹配

| 现象 | 根因 | 处置 |
| --- | --- | --- |
| `No route info of this topic` | 客户端本地无路由，NameServer 也查不到 | 确认 Topic 是否创建、Broker 是否注册、客户端是否连同一集群 |
| Broker 返回 `TOPIC_NOT_EXIST` | `autoCreateTopicEnable=false` 且未建 Topic | `mqadmin updateTopic` 显式创建 |
| 发送成功但部分消息不消费 | `writeQueueNums > readQueueNums`，高编号队列无人订阅 | 读写队列数改为一致，或扩消费者 |
| 顺序消息乱序 | 读写队列不一致，或消费端多线程处理同一队列 | 顺序 Topic 读写一致 + 单队列串行 |
| `subscription group not exist` | `autoCreateSubscriptionGroup=false` 且组未创建 | `mqadmin updateSubGroup` |

### 8.4 Proxy 与 Broker 版本不匹配

| 现象 | 可能原因 | 处置 |
| --- | --- | --- |
| gRPC 请求返回 `CODE_NOT_SUPPORTED`/参数错误 | Proxy 用了 Broker 不认识的字段/请求码 | 对齐 Proxy 与 Broker 的 minor 版本 |
| POP 相关请求失败 | Broker 不支持 POP 或 revive 配置缺失 | 升级 Broker 到 5.x；检查 `reviveQueueNum` |
| 连接正常但吞吐骤降 | Proxy 线程池/队列打满 | 看 Proxy 指标与 `grpcThreadPoolQueueCapacity` |

实践口径：**Proxy 与 Broker 保持同一 minor 版本**最稳；4.x Broker + 5.x Proxy 不支持；5.5.1 修复多处 Proxy 稳定性问题，建议整体升级而非单点替换。

### 8.5 客户端/服务端兼容矩阵

| 客户端 \ 服务端 | 4.x Broker | 5.x Broker（无 Proxy） | 5.x Broker + Proxy |
| --- | --- | --- | --- |
| 4.x remoting 客户端 | ✅ | ✅（基础收发；5.x 新特性不可用） | ✅（直连 Broker，绕过 Proxy） |
| 5.x remoting 客户端 | ⚠️ 不推荐 | ✅ | ✅ |
| 5.x gRPC 客户端 | ❌ | ❌（gRPC 入口在 Proxy） | ✅ |

补充：4.x 客户端连 5.x Broker 时，POP、定时消息、Proxy 管理能力不可用，普通收发/重试/事务消息基本兼容；5.x gRPC 客户端**必须**经 Proxy，不能直连 Broker 的 remoting 端口；NameServer 协议向后兼容，5.x NameServer 可服务 4.x Broker，但静态 Topic 映射、slave acting master 等需要 5.x Broker。

### 8.6 排查命令与日志关键字

```bash
sh bin/mqadmin clusterList -n 127.0.0.1:9876        # 集群与 Broker 存活
sh bin/mqadmin topicRoute -t order-topic -n 127.0.0.1:9876   # 路由：brokerName/queueNums/perm
sh bin/mqadmin consumerProgress -g order-consumer -n 127.0.0.1:9876  # diff 即堆积
```

| 日志/指标 | 位置 | 含义 |
| --- | --- | --- |
| `new topic registered` | `namesrv.log` | NameServer 收到新 Topic |
| `broker channel expired` | `namesrv.log` | Broker 超过心跳期限被摘除 |
| `dispatchBehindBytes` | Broker 指标 | Reput 落后字节数，持续 >0 说明索引构建跟不上 |
| `[TIMEOUT_CLEAN_QUEUE]` | Broker 响应 remark | 发送线程池队列满，Broker 在流控 |
| `SLAVE_NOT_AVAILABLE` | SendResult | 同步复制无可用 slave |

---

## 9. 高频追问集

**Q1：NameServer 为什么设计成无状态？和 ZooKeeper 怎么选？**

路由是可重建的软状态：Broker 每 30s 全量注册，NameServer 只做内存投影，节点间不同步、不选主。好处是对等、易扩容、无 quorum 写放大；代价是重启空窗、节点间短暂不一致、变更靠轮询。ZK 的强一致适合「必须做决策」的元数据，RocketMQ 不需要。证据：`RouteInfoManager` 的内存路由表 + 2 分钟过期常量。

**Q2：Broker 的 30s 注册就是心跳吗？2 分钟怎么来的？**

是。`BrokerController#start` 每 `clamp(registerNameServerPeriod, 10s, 60s)`（默认 30s）调 `registerBrokerAll`，NameServer 每次刷新 `brokerLiveTable.lastUpdateTimestamp`；`scanNotActiveBroker` 用 `lastUpdate + timeout < now` 判定过期，默认 2 分钟。所以「Broker 挂了但路由还在」最长约 2 分钟，这是设计容忍窗口。

**Q3：NameServer 全挂了还能发消息吗？**

已运行且路由已缓存的 Producer 可以发已有 Topic；不能发新 Topic、不能感知 Broker 上下线；客户端重启后不可用；Consumer 可继续消费已分配队列，但扩缩容受影响。根因是数据面直连 Broker，NameServer 只在「发现」路径上。

**Q4：Producer 怎么选队列？重试为什么要避开 lastBroker？**

`TopicPublishInfo#selectOneMessageQueue` 用线程内 `ThreadLocalIndex` 自增取模做轮询；重试时 `selectOneMessageQueue(lastBrokerName)` 跳过上次失败的 Broker，避免一直重试同一台坏机器。开 `sendLatencyFaultEnable` 后 `MQFaultStrategy` 还会按延迟/失败短暂拉黑 Broker。

**Q5：消息写入 Broker 后，什么时候能被消费？**

写入 CommitLog 并返回 `SEND_OK` 后，还要等 `ReputMessageService` 把消息分发到 ConsumeQueue，消费者才能按 `queueOffset` 读到。所以「发送成功但消费端暂时看不到」通常是 Reput 落后（`dispatchBehindBytes > 0`），不是丢消息。ConsumeQueue 只是索引，消息体始终在 CommitLog。

**Q6：CommitLog 和 ConsumeQueue 为什么分开？**

CommitLog 是唯一真相，所有队列共享一份顺序追加日志，写入放大低、顺序写吞吐高；ConsumeQueue 是每队列的定长索引（20B/条），让消费按队列位点快速定位。代价是「查索引 → 回读 CommitLog」两次读，以及索引需要异步构建/可重建。

**Q7：Push 和 Pull 有什么区别？Push 是真推吗？**

不是。`DefaultMQPushConsumer` 内部仍是 `PullMessageService` 按队列拉取，拉到后放进 `ProcessQueue` 再回调 listener；Broker 侧用长轮询挂起无数据的请求。所谓 Push 只是编程模型，速率控制仍在客户端，天然背压。

**Q8：消费位点存哪？什么时候提交？**

集群模式存 Broker 的 `ConsumerOffsetManager`（`consumerOffset.json`），客户端每 5s 提交，重平衡/关闭时也提交；广播模式存本地 `.rocketmq_offsets`。位点是「下一条要消费的位置」，提交与业务处理不原子，所以默认至少一次，业务要幂等。

**Q9：重平衡什么时候触发？20s 够快吗？**

定时 20s 兜底（未平衡 1s 重试），外加消费者上下线、订阅变化、路由/队列数变化、Broker 上下线。20s 是「收敛速度 vs 抖动成本」的折中；真正痛点是「成员一变就全量重分配」，这是 5.x POP 要解决的。

**Q10：5.x Proxy 解决什么问题？无状态怎么找到 Broker？**

解决客户端过重、协议/语言绑定、客户端直连 Broker 的接入问题。Proxy 启动时配置 NameServer 地址，收到请求后按 Topic 查路由（可缓存）再转发给 Broker；位点在 Broker、消息在 Broker，所以 Proxy 可任意扩缩容。

**Q11：POP 和 4.x 消费组模型的本质区别？**

4.x 是「队列级分配 + 客户端重平衡 + 客户端提交位点」；POP 是「Broker 选队列/发消息 + receipt handle + ack 推进位点」。前者消费者有状态，扩缩容要重平衡；后者无状态，扩缩容不影响分配，代价是至少一次、receipt handle 有时效、顺序消费吞吐下降。

**Q12：gRPC 的 SimpleConsumer 和 PushConsumer 怎么选？**

要显式控制拉取节奏、批量、异步处理、处理时间可能很长 → SimpleConsumer（receive/ack/changeInvisibleDuration）；想沿用 listener 模型、让 SDK 管缓存与线程 → PushConsumer。两者底层都是 POP 语义，差别在「谁来驱动 receive 循环」。

**Q13：5.x 能不能只用 remoting、不上 Proxy？**

能。5.x Broker 仍提供 remoting 端口，4.x/5.x remoting 客户端可直连；Proxy 是可选的接入层。不上 Proxy 就没有 gRPC 多语言接入与 POP 的无状态消费，但普通收发、事务、延迟消息都不受影响。

---

## 10. 参考资料

官方文档：

- RocketMQ 文档首页（5.0/4.x 切换）：<https://rocketmq.apache.org/docs/>
- 领域模型（Topic/MessageQueue/ConsumerGroup/Subscription）：<https://rocketmq.apache.org/docs/domainModel/01main>
- 消费者类型（PushConsumer/SimpleConsumer/PullConsumer）：<https://rocketmq.apache.org/docs/featureBehavior/06consumertype>
- 消费负载均衡：<https://rocketmq.apache.org/docs/featureBehavior/08consumerloadbalance>
- 消费进度管理：<https://rocketmq.apache.org/docs/featureBehavior/09consumerprogress>
- 部署与运维：<https://rocketmq.apache.org/docs/deploymentOperations/01deploy>
- 参数约束与建议：<https://rocketmq.apache.org/docs/introduction/03limits>
- 5.5.1 发布说明（2026-08-20）：<https://rocketmq.apache.org/release-notes/2026/08/20/5.5.1/>
- 下载页版本与日期：<https://rocketmq.apache.org/download/>
- gRPC 客户端仓库：<https://github.com/apache/rocketmq-clients>；protobuf 定义：<https://github.com/apache/rocketmq-apis>

源码锚点（apache/rocketmq `develop` 分支，5.5.x 线；路径相对仓库根）：

| 锚点 | 路径 | 本文引用 |
| --- | --- | --- |
| `NamesrvController` | `namesrv/src/main/java/org/apache/rocketmq/namesrv/NamesrvController.java` | 启动与定时扫描 |
| `RouteInfoManager#registerBroker/pickupTopicRouteData/scanNotActiveBroker` | `namesrv/.../routeinfo/RouteInfoManager.java` | 路由表结构、2 分钟过期、队列数据展开 |
| `BrokerController#registerBrokerAll` / `start` | `broker/src/main/java/org/apache/rocketmq/broker/BrokerController.java` | 10s 初始延迟、30s 周期、线程池划分 |
| `BrokerOuterAPI#registerBrokerAll` | `broker/.../out/BrokerOuterAPI.java` | 遍历所有 NameServer、单点失败隔离 |
| `TopicConfigManager#createTopicInSendMessageMethod` | `broker/.../topic/TopicConfigManager.java` | TBW102、PERM_INHERIT、自动建 Topic |
| `SendMessageProcessor#processRequest` | `broker/.../processor/SendMessageProcessor.java` | 发送校验与响应码（方法体未逐行读） |
| `CommitLog#asyncPutMessage` | `store/src/main/java/org/apache/rocketmq/store/CommitLog.java` | 追加、刷盘/HA、响应状态 |
| `DefaultMessageStore#doDispatch` | `store/.../DefaultMessageStore.java` | dispatcher 链、Reput 注册 |
| `ConsumeQueue`（`CQ_STORE_UNIT_SIZE`） | `store/.../ConsumeQueue.java` | 20B 索引单元布局 |
| `IndexFile` | `store/.../index/IndexFile.java` | 20B 索引条目、文件大小构成 |
| `MQClientInstance#updateTopicRouteInfoFromNameServer` | `client/.../impl/factory/MQClientInstance.java` | 30s 路由刷新、发布/订阅信息更新 |
| `TopicPublishInfo#selectOneMessageQueue` | `client/.../impl/producer/TopicPublishInfo.java` | 线程内轮询、重试避开 lastBroker |
| `DefaultMQProducerImpl#sendDefaultImpl` | `client/.../impl/producer/DefaultMQProducerImpl.java` | 发送重试与超时（方法体未逐行读） |
| `RebalanceService#run` | `client/.../impl/consumer/RebalanceService.java` | 20s 周期、1s 未平衡重试 |
| `ProxyStartup` / `ProxyConfig` | `proxy/src/main/java/org/apache/rocketmq/proxy/` | local/cluster 模式、8080/8081/8088 端口 |
| `PopMessageProcessor#processRequest` | `broker/.../processor/PopMessageProcessor.java` | POP 选队列、CK、revive Topic、32 条上限 |

未逐行核实项（机制描述基于已核实代码推导，细节以源码为准）：

- `DefaultMessageStore#doReput` 的方法体（文件超长被截断）；已核实 `ReputMessageService` 的启动、`setReputFromOffset(commitLog.getConfirmOffset())`、`doRecheckReputOffsetFromCq` 与 dispatcher 注册。
- `IndexFile` 的 `INDEX_HEADER_SIZE` 定义在 `IndexHeader`（未读取）；「约 420MB」按 40B 头 + 500 万槽 × 4B + 2000 万条 × 20B 推算，`maxHashSlotNum=5000000`、`maxIndexNum=20000000` 已核实。
- `SendMessageProcessor` 与 `DefaultMQProducerImpl#sendDefaultImpl` 的方法体未逐行读，校验顺序与重试流程按类职责与公开实现描述。
- 4.x NameServer 固定 2 分钟过期：只在 5.x `develop` 分支核实，4.x 分支未逐一对照。
- `brokerSuspendMaxTimeMillis` 未在 5.x `BrokerConfig` 中找到（可能迁移/改名），因此未给长轮询挂起的具体秒数；`longPollingEnable=true`、`shortPollingTimeMills=1000` 已核实。
- 5.x Broker 是否完全不含 gRPC 监听未逐一核对；已核实 gRPC server 由 `proxy` 模块的 `ProxyStartup` 创建。

---

## 11. 附：一页速记

**角色与数字**

1. NameServer 是内存路由公告板（`topicQueueTable`/`brokerAddrTable`/`brokerLiveTable`），无状态、不通信、不持久化；Broker 以 brokerName 成组，brokerId=0 为 master。
2. CommitLog 存消息、ConsumeQueue 存 20B 索引、IndexFile 存 Key 索引，均由 Reput 异步构建；5.x Proxy 是无状态协议网关（gRPC 8081 / remoting 8080）。
3. 注册/心跳 30s（clamp 10~60s，初始 10s）；NameServer 2 分钟过期；客户端拉路由 30s；位点提交 5s；重平衡 20s；发送重试 2 次、超时 3s。
4. CommitLog 1GB/文件、单消息 4MB；ConsumeQueue 30 万条/文件；IndexFile 约 420MB。

**链路**

5. 发送：拉路由 → 线程内轮询选队列 → Broker 校验 → CommitLog 追加 → 返回 SendResult → Reput 异步建 CQ/Index。
6. 消费：重平衡分队列 → Pull（长轮询）→ ProcessQueue 流控 → 消费线程池 → 位点提交；Push 只是 Pull 的封装。
7. 自动建 Topic：客户端先拉 TBW102 兜底 → Broker 以 TBW102 为模板、清 `PERM_INHERIT`、队列数 `min(4, 模板写队列)` → 增量注册；生产关闭 `autoCreateTopicEnable`。

**5.x 与边界**

8. Proxy 无状态可水平扩；POP 把分配与位点搬到 Broker，消费者无状态；SimpleConsumer 显式 receive/ack，PushConsumer 是 SDK 封装。
9. 4.x 三痛（客户端重、重平衡抖、语言绑定）由 Proxy + POP + gRPC 解，代价是多一跳、至少一次、receipt handle 有时效。
10. NameServer 全挂可发已知 Topic；Broker 挂到路由消失最长 2 分钟；路由最坏 60s 可见；读写队列数不一致会让部分队列永不消费；gRPC 客户端必须经 Proxy。

> 一句话：RocketMQ 的架构本质是「**用软状态路由换简单，用异步索引换吞吐，用客户端/Broker 侧重试换最终可用**」——所有边界问题，最终都能回到这三个交换的代价上。

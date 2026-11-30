# Kafka 架构总览与请求处理全流程

> 一句话概括：Kafka 把「分区日志」作为唯一的数据抽象，把「Reactor 网络层 + 请求处理线程池 + Purgatory 延迟操作」作为唯一的请求抽象；
> 一条 Produce/Fetch 请求从 TCP 字节到落盘/回包，全程不阻塞网络线程、不删除已读数据、不靠轮询等待副本——读懂这条链路，就读懂了 Kafka 为什么快、为什么稳。

预计阅读时间：大约 90 分钟

所属主题：[Kafka 常见面试题总结](summary.md)

版本基线：Apache Kafka 4.0 ~ 4.4（仅 KRaft，无 ZooKeeper）。4.0 于 2025-03 发布并彻底移除 ZooKeeper 代码路径；KRaft 自 3.3 起生产可用；4.4（2026-10）为最新版本。本文源码锚点已逐一对照 apache/kafka GitHub `4.0` 标签核实（raw.githubusercontent.com），3.x 差异单独注明；未核实项会明确标注。

---

## 0. 阅读路线

| 读者 | 建议阅读 | 关注点 |
| --- | --- | --- |
| 初级 / 刚接触 Kafka | 第 1、2 章，第 8 章 Q1/Q3/Q4 | 概念表、分区日志模型、bootstrap 发现流程，能回答「Kafka 为什么读不删除」 |
| 中级 / 日常开发 | 全部，重点 3.2~3.4、4.1~4.4、5.1~5.3 | Reactor 分层、Produce/Fetch 源码链路、acks 与 DelayedProduce/DelayedFetch |
| 高级 / 准备面试 | 3.5、4.5、5.4、第 6 章、第 7 章、第 8 章 | 背压传导、NOT_ENOUGH_REPLICAS 两种时机、时间轮 O(1) 推导、指标排查 |
| 资深 / 做技术选型 | 3.6、6.5、6.6、第 7 章 | 线程模型权衡、时间轮 vs DelayQueue/Netty/RocketMQ、容量与超时预算 |

目录：

1. 核心概念与消息模型
2. 集群角色与请求入口
3. Reactor 网络模型
4. Produce 请求全流程
5. Fetch 请求全流程
6. Purgatory 与层级时间轮
7. 边界与排查
8. 高频追问集
9. 参考资料
- 附：一页速记

---

## 1. 核心概念与消息模型

### 1.1 概念速查表

| 概念 | 是什么 | 关键性质 |
| --- | --- | --- |
| Broker | 一个 Kafka 服务进程（节点） | 存储分区副本、处理请求；4.x 中每个 Broker 内嵌一个 `KafkaRaftClient` 参与元数据复制 |
| Controller | 集群元数据的管理者 | 4.x 由 KRaft quorum 中的 active controller 担任，负责分区 leader 选举、ISR 变更、topic 增删；细节见 [KRaft 与 Controller](kraft-and-controller.md) |
| Topic | 消息的逻辑分类 | 只是命名空间，本身不存数据 |
| Partition | Topic 的物理分片，一个追加写日志 | 并行与顺序的基本单位；每个分区是一个有序、不可变（追加）的记录序列 |
| Replica | 分区的副本 | 分 leader / follower；ISR（In-Sync Replicas）是「跟得上」的副本集合，见 [副本与 ISR](replication-and-isr.md) |
| Segment | 分区日志的物理文件段 | `.log` + `.index` + `.timeindex` 等；滚动与索引细节见 [日志存储与索引](log-storage-and-index.md) |
| Offset | 记录在分区内的单调递增编号 | 消费进度就是一个 offset 数字；消息本身不因被消费而删除 |
| Consumer Group | 共享一组订阅、分摊分区消费的消费者集合 | 组内每个分区同一时刻只分配给一个成员；组间互相独立 |
| Coordinator | 管理某个消费组/事务的 Broker | 组协调器负责 rebalance 与 offset 提交（`__consumer_offsets`）；事务协调器负责事务状态，见 [事务与 Exactly-Once](exactly-once-and-transactions.md) |
| HW / LEO | High Watermark / Log End Offset | HW 是「ISR 都已复制到」的位点，消费者默认只能读到 HW 之前的数据 |

### 1.2 分区日志模型：一切围绕 append-only log

```
topic: orders（3 个分区）
├── orders-0/   ← 一个分区 = 一个逻辑日志
│   ├── 00000000000000000000.log      ← segment：追加写的记录文件
│   ├── 00000000000000000000.index    ← offset → 物理位置 稀疏索引
│   ├── 00000000000000000000.timeindex
│   └── 00000000000000000368.log      ← 滚动出的新 segment（文件名 = baseOffset）
├── orders-1/
└── orders-2/

分区内部（offset 单调递增，只追加，不修改）：
... | 366 | 367 | 368 | 369 | 370 | 371 |  ← LEO = 372（下一条将写入的位置）
                    ▲               ▲
                    │               └ HW = 371（ISR 全部复制到的位点，消费者可见上界）
                    └ 某消费组 committed offset = 368（消费进度，与日志本身无关）
```

三个不变式值得记住：

1. **写入只发生在 leader 副本的日志尾部**（`UnifiedLog#appendAsLeader`），follower 通过 Fetch 拉取后 `appendAsFollower` 原样追加；
2. **记录一旦写入不可修改**，「删除」只能靠 retention（时间/大小）或 compaction（按 key 保留最新值）整段清理；
3. **消费进度与数据分离**：offset 存在 `__consumer_offsets` 这个内部 topic 里，日志本身不知道谁读过、读到哪。

### 1.3 流消费 vs 传统消息队列

| 维度 | 传统队列（RabbitMQ / ActiveMQ 经典模式） | Kafka |
| --- | --- | --- |
| 读后数据 | 投递并 ack 后从队列删除 | **不删除**，按 retention 策略过期 |
| 多订阅方 | 一条消息通常只给一个消费者（竞争消费） | 每个 Consumer Group 独立消费全量数据，互不影响 |
| 重放 | 基本不可能（消息已删） | 把 offset 重置到任意历史位点即可重放 |
| 顺序 | 队列级 FIFO（多消费者时打乱） | **分区内**严格有序，分区间无序 |
| 消费状态 | Broker 维护 per-message 投递状态 | Broker 只存 per-group 的一个 offset 数字 |
| 吞吐模型 | 消息级路由/确认，状态开销大 | 顺序写 + 批量 + 页缓存 + 零拷贝，状态开销极小 |
| 典型定位 | 任务分发、RPC 解耦、复杂路由 | 日志管道、事件溯源、流式处理、数据集成 |

**结论**：Kafka 不是「更快的队列」，而是「分布式提交日志（commit log）」。它把「消息投递语义」让渡给消费端（自己管理 offset），换来了存储层的极简与顺序 I/O 的极致。需要逐条 ack、死信、复杂路由的场景，传统队列仍然更合适——这是选型边界，不是优劣。

### 1.4 分区：并行与顺序的单位

- **并行单位**：一个分区同一时刻只能被组内一个消费者消费；分区数决定了消费并行度上限，也决定了写入可以分散到多少 Broker/磁盘。
- **顺序单位**：Kafka 只保证分区内有序。需要「某订单的所有事件有序」→ 用订单 ID 做 key 哈希到固定分区；需要「全局有序」→ 只能单分区，牺牲并行度。
- **代价**：分区不是免费的。每个分区在 leader/follower 上都有文件句柄、索引、内存开销；分区越多，leader 选举、元数据传播、端到端延迟的尾部越差。分区数规划与 key 策略详见 [生产者与分区策略](producer-and-partitioning.md)。

可运行示例（4.x KRaft 单节点即可）：

```bash
# 建 3 分区 topic
bin/kafka-topics.sh --bootstrap-server localhost:9092 \
  --create --topic orders --partitions 3 --replication-factor 1

# 看分区分布与 ISR
bin/kafka-topics.sh --bootstrap-server localhost:9092 --describe --topic orders

# 写入（默认 acks=all）
bin/kafka-console-producer.sh --bootstrap-server localhost:9092 --topic orders

# 两个不同 group 各自独立消费全量数据；--from-beginning 即「重放」
bin/kafka-console-consumer.sh --bootstrap-server localhost:9092 --topic orders \
  --group analytics --from-beginning
bin/kafka-console-consumer.sh --bootstrap-server localhost:9092 --topic orders \
  --group audit --from-beginning

# 消费进度与 lag（工具口径 LAG = HW - committed offset，LOG-END-OFFSET 列实为 HW）
bin/kafka-consumer-groups.sh --bootstrap-server localhost:9092 --describe --group analytics
```

---

## 2. 集群角色与请求入口

### 2.1 Broker 与 Controller 的分工

| 职责 | Broker（数据平面） | Controller（控制平面，KRaft quorum） |
| --- | --- | --- |
| 数据读写 | Produce/Fetch 直接打到分区 leader 所在 Broker | 不经手业务数据 |
| 元数据 | 本地缓存 `MetadataCache`，被动接收更新 | 唯一写入方：leader 选举、ISR 变更、topic/分区增删 |
| 请求入口 | `KafkaApis` 处理数据类请求 | 管理类请求由 Broker **转发**给 controller |
| 4.x 形态 | 每个 Broker 内嵌 Raft 客户端 | controller 节点组成 quorum（静态 `controller.quorum.voters`；3.9 起 KIP-853 另支持动态 quorum 的 `controller.quorum.bootstrap.servers`，详见 [kraft-and-controller.md](kraft-and-controller.md)），active controller 由 Raft 选出 |

源码证据：`KafkaApis#handle` 中，`CREATE_TOPICS`、`DELETE_TOPICS`、`CREATE_PARTITIONS`、`ELECT_LEADERS`、`ALTER_PARTITION_REASSIGNMENTS` 等管理请求统一走 `forwardToController(request)`，内部由 `ForwardingManager` 通过 Raft 通道转发（4.0 已核实）。ZooKeeper 路径在 4.0 中已不存在。Controller 内部机制（Raft 日志、MetadataImage、快照）见 [KRaft 与 Controller](kraft-and-controller.md)。

### 2.2 bootstrap.servers 与元数据发现

`bootstrap.servers` **不是**「要连的全部 Broker」，只是「入口通讯录」：客户端用它建立第一条连接、发 `MetadataRequest`，拿到集群元数据后，后续请求直连目标分区的 leader。

```mermaid
sequenceDiagram
    participant C as Producer/Consumer
    participant B1 as Broker A（bootstrap 之一）
    participant B2 as Broker B（orders-0 leader）
    C->>B1: MetadataRequest（topics=orders）
    B1-->>C: MetadataResponse：brokers 列表 + 每分区 leader/replicas/isr
    Note over C: 缓存进客户端 Metadata<br/>按分区算出 leader = Broker B
    C->>B2: ProduceRequest / FetchRequest（直连 leader）
    B2-->>C: 响应（v10+ 若 NOT_LEADER_OR_FOLLOWER 会附带 currentLeader）
    Note over C: 收到 leader 变更错误 → 刷新元数据 → 重连新 leader
```

要点与边界：

- 元数据刷新两条触发路径：**定期**（`metadata.max.age.ms`，默认 5 分钟）与**事件驱动**（收到 `NOT_LEADER_OR_FOLLOWER` 等错误）。4.0 的 Produce 响应（v10+）和 Fetch 响应（v12+）在 leader 变更错误里直接携带 `currentLeader` 信息（`KafkaApis#getCurrentLeader`，已核实），客户端可以少一轮 Metadata 往返。
- bootstrap 列表里只要有一个地址可达即可完成发现；全部不可达则客户端起不来。生产环境建议写 2~3 个不同 Broker 的地址，或使用 VIP/DNS。
- 客户端拿到的是 `advertised.listeners` 里的地址（见 2.3），**不是** Broker 实际 bind 的地址——这是容器/NAT 环境最常见的连不上原因。

### 2.3 listeners 与 advertised.listeners

| 配置 | 含义 | 默认值（4.0 已核实） |
| --- | --- | --- |
| `listeners` | Broker 实际 bind 的「协议://主机:端口」列表 | `PLAINTEXT://:9092` |
| `advertised.listeners` | 写进元数据、**发给客户端**的地址 | 未配置时回落到 `listeners` |
| `inter.broker.listener.name` | Broker 之间副本同步用的 listener | 需在 listeners 中声明 |
| `controller.listener.names` | KRaft controller 通信 listener | 4.x 必填（KRaft 模式） |

典型坑：Docker 里 Broker bind `0.0.0.0:9092`，但容器主机名不可被外部解析。必须显式配置：

```properties
listeners=PLAINTEXT://0.0.0.0:9092
advertised.listeners=PLAINTEXT://kafka-1.example.com:9092
```

每个 listener 在 `SocketServer` 里对应**一个独立的 Acceptor 和一组 Processor**（见第 3 章），所以「多 listener」天然就是「多套网络线程」，互不抢占。

### 2.4 请求协议：ApiKeys 与二进制协议

Kafka 自定义 TCP 二进制协议：请求头含 `apiKey`（请求类型）、`apiVersion`（版本）、`correlationId`（请求-响应配对）、`clientId`。连接建立后客户端可先发 `ApiVersionsRequest` 协商双方支持的版本区间。`KafkaApis#handle` 按 `request.header.apiKey` 分发（4.0 已核实）：

| ApiKeys | 处理方法 | 说明 |
| --- | --- | --- |
| `PRODUCE` | `handleProduceRequest` | 第 4 章 |
| `FETCH` | `handleFetchRequest` | 第 5 章；follower 复制也走它 |
| `METADATA` | `handleTopicMetadataRequest` | 元数据发现 |
| `LIST_OFFSETS` | `handleListOffsetRequest` | 按时间戳/earliest/latest 定位 offset |
| `FIND_COORDINATOR` / `OFFSET_COMMIT` / `OFFSET_FETCH` | 对应 handle 方法 | 消费组与位移，见 [消费者与 Rebalance](consumer-and-rebalance.md) |
| `JOIN_GROUP` / `SYNC_GROUP` / `HEARTBEAT` / `CONSUMER_GROUP_HEARTBEAT` | 对应 handle 方法 | 新旧两代组协议并存（4.x） |
| `INIT_PRODUCER_ID` / `ADD_PARTITIONS_TO_TXN` / `END_TXN` | 对应 handle 方法 | 幂等与事务 |
| `CREATE_TOPICS` / `DELETE_TOPICS` 等管理类 | `forwardToController` | 转发给 active controller |
| `SHARE_FETCH` / `SHARE_ACKNOWLEDGE` | 对应 handle 方法 | 4.x 新增 Share Group（队列语义），见 [生态与新特性](ecosystem-and-new-features.md) |

---

## 3. Reactor 网络模型

### 3.1 结论

Kafka Broker 的网络层是**主从 Reactor + 工作线程池**的三层结构：

- **Acceptor**：每个 listener 一个线程，只负责 accept 新连接，轮询分给 Processor；
- **Processor**（网络线程 / 从 Reactor）：默认 `num.network.threads = 3`，每个线程一个 NIO Selector，负责该批连接的读写与协议解析，**不做业务逻辑、不碰磁盘**；
- **KafkaRequestHandler**（I/O 线程 / worker）：默认 `num.io.threads = 8`，从 `RequestChannel` 取请求执行真正的业务（可能涉及磁盘 I/O）。

两层之间用有界队列 `RequestChannel.requestQueue`（`ArrayBlockingQueue`，容量 `queued.max.requests = 500`）解耦。默认值均已对照 4.0 `SocketServerConfigs` / `ServerConfigs` 核实。

### 3.2 全链路图

```mermaid
flowchart TB
    subgraph client["客户端"]
        C["Producer / Consumer / Follower Broker"]
    end
    subgraph net["网络层（每 listener 一套）"]
        A["Acceptor 线程<br/>acceptNewConnections()<br/>轮询分配连接"]
        P1["Processor 0<br/>KSelector.poll()"]
        P2["Processor 1"]
        P3["Processor 2"]
        NQ["newConnections 队列<br/>每 Processor 容量 20"]
    end
    subgraph channel["RequestChannel"]
        RQ["requestQueue<br/>ArrayBlockingQueue(500)"]
        CQ["callbackQueue<br/>同容量，优先消费"]
    end
    subgraph io["请求处理层"]
        H["KafkaRequestHandlerPool<br/>num.io.threads = 8"]
        API["KafkaApis#handle<br/>→ ReplicaManager → UnifiedLog"]
        PG["Purgatory（延迟操作）<br/>见第 6 章"]
    end
    C -->|"TCP connect"| A
    A -->|"round-robin put"| NQ
    NQ --> P1 & P2 & P3
    P1 -->|"sendRequest = put（可阻塞）"| RQ
    RQ --> H
    CQ --> H
    H --> API
    API -.->|"acks=all / fetch 等待"| PG
    PG -.->|"事件或超时触发 onComplete"| API
    API -->|"sendResponse 入各 Processor 的 responseQueue"| P1
    P1 -->|"selector.send → 客户端"| C
```

### 3.3 源码走读（4.0 已核实）

**① Acceptor：轮询分配，配额先行。** `Acceptor#acceptNewConnections` 用 `nioSelector.select(500)` 等待连接事件，对每个新连接按 `currentProcessorIndex` 轮询选择 Processor；只有最后一个重试才允许阻塞式 `put`：

```scala
// kafka.network.Acceptor#acceptNewConnections（节选）
processor = synchronized {
  currentProcessorIndex = currentProcessorIndex % processors.length
  processors(currentProcessorIndex)
}
currentProcessorIndex += 1
} while (!assignNewConnection(socketChannel, processor, retriesLeft == 0))
```

accept 之前先过 `ConnectionQuotas`（`max.connections`、`max.connections.per.ip`、连接速率配额），超限直接拒绝或延迟关闭，**坏连接根本到不了 Processor**。

**② Processor：七步事件循环。** `Processor#run` 每轮依次执行（方法名与 4.0 源码一致）：

```scala
configureNewConnections()   // 从 newConnections 取连接注册到 Selector
processNewResponses()       // 从 responseQueue 取响应，selector.send
poll()                      // NIO poll：读请求 / 写响应 / 断连
processCompletedReceives()  // 解析完整请求 → 入 RequestChannel
processCompletedSends()     // 响应发送完成 → unmute 连接
processDisconnected()
closeExcessConnections()    // 超过 max.connections 时按 LRU 关连接
```

`processCompletedReceives` 的关键三行——**入队后立即 mute 该连接**：

```scala
requestChannel.sendRequest(req)
selector.mute(connectionId)
handleChannelMuteEvent(connectionId, ChannelMuteEvent.REQUEST_RECEIVED)
```

mute 意味着这条连接上**同一时刻只有一个未决请求**（响应发完才 `tryUnmuteChannel`）。这既简化了请求-响应配对，也构成第一层背压。

**③ RequestChannel：有界队列，满了就阻塞。**

```scala
// kafka.network.RequestChannel（4.0）
private val requestQueue = new ArrayBlockingQueue[BaseRequest](queueSize)

/** Send a request to be handled, potentially blocking until there is room ... */
def sendRequest(request: RequestChannel.Request): Unit = {
  requestQueue.put(request)
}
```

**④ KafkaRequestHandler：取请求、调 KafkaApis、记空闲率。**

```scala
// kafka.server.KafkaRequestHandler#run（节选）
val req = requestChannel.receiveRequest(300)   // 最多阻塞 300ms
...
case request: RequestChannel.Request =>
  apis.handle(request, requestLocal)           // KafkaApis 分发
```

空闲率指标 `RequestHandlerAvgIdlePercent` 的算法也在这里：把阻塞在 `receiveRequest` 上的纳秒数除以线程池大小后记入共享 Meter（`aggregateIdleMeter.mark(idleTime / totalHandlerThreads.get)`）。**空闲率越低说明 worker 越忙**，它是判断「该加 io 线程还是该查磁盘」的第一指标。

装配点在 `BrokerServer`（4.0 已核实）：

```scala
dataPlaneRequestHandlerPool = new KafkaRequestHandlerPool(config.nodeId,
  socketServer.dataPlaneRequestChannel, dataPlaneRequestProcessor, time,
  config.numIoThreads, s"${DataPlaneAcceptor.MetricPrefix}RequestHandlerAvgIdlePercent",
  DataPlaneAcceptor.ThreadPrefix)
```

注意：4.0 的 `BrokerServer` 只构建这一个数据平面线程池；3.x 的 ZooKeeper 模式下还存在独立的 control-plane 线程池，4.0 随 ZK 模式一并移除。

### 3.4 为什么分层：背压如何传导

**分层理由**：网络读写是纯内存/ epoll 操作，微秒级；业务处理可能触发磁盘读写、副本等待，毫秒级甚至更久。混在一起，一个慢请求会拖死整条连接上的所有请求。分层后：

- 网络线程永远只做「搬字节 + 解析协议」，可以用很少的线程服务上万连接；
- worker 线程可以安心阻塞在磁盘上，不影响其他连接的读写；
- 队列是天然的削峰缓冲与观测点（`RequestQueueSize`）。

**队列满时的背压链**（这是面试深挖点，每一步都有源码依据）：

```
requestQueue 满（500）
  → Processor 的 sendRequest = put 阻塞          [RequestChannel#sendRequest]
  → 该 Processor 的事件循环停摆，不再 poll 它名下所有连接
  → 这些连接的请求不再被读取，内核 TCP 接收缓冲区堆满
  → TCP 滑动窗口收缩为 0，客户端 send 阻塞
  → 客户端表现为请求超时 / 发送变慢
```

注意两个细节：① 阻塞是**按 Processor 粒度**的——一个 Processor 卡住只影响它名下的连接，其他 Processor 照常工作；② 由于「入队即 mute」，单连接不会无限堆积未决请求，队列里的 500 个请求来自至多 500 条不同连接。

另有内存维度背压：`queued.max.request.bytes`（默认 `-1` 关闭；注意配置名是 `queued.max.request.bytes`，代码访问器叫 `queuedMaxBytes`）开启后，`SocketServer` 创建 `SimpleMemoryPool`，网络层读请求前先申请内存，池耗尽时暂停读取（指标 `MemoryPoolAvailable` / `MemoryPoolAvgDepletedPercent`），防止大请求把堆撑爆。

### 3.5 参数与调优边界

| 参数 | 默认 | 作用 | 调优边界 |
| --- | --- | --- | --- |
| `num.network.threads` | 3 | 每 listener 的 Processor 数 | 支持动态调整，但单次只能在旧值 `[1/2, 2]` 倍区间内（`DataPlaneAcceptor#validateReconfiguration`，已核实）；连接数多/小包多时加 |
| `num.io.threads` | 8 | worker 数 | 经验值 ≥ 磁盘数；`KafkaRequestHandlerPool#resizeThreadPool` 支持动态扩缩；加到超过磁盘并发能力后收益归零 |
| `queued.max.requests` | 500 | 请求队列容量 | 加大 = 更深的缓冲 + 更长的排队延迟；队列长期满说明 worker 不够或磁盘慢，加队列只是掩盖问题 |
| `queued.max.request.bytes` | -1 | 网络层内存池上限 | 大消息场景建议开启（如 1GB 量级），防 OOM |
| `socket.request.max.bytes` | 100MB | 单请求上限 | 必须 ≥ `message.max.bytes`，否则大消息直接被网络层拒绝 |
| `socket.send/receive.buffer.bytes` | 100KB | TCP 缓冲 | 高带宽长肥管道（跨机房）可调大；-1 用 OS 默认 |
| `connections.max.idle.ms` | 10min | 空闲连接回收 | 客户端与 Broker 两侧都要考虑 |

### 3.6 与其他线程模型对比（选型视角）

| 模型 | 代表 | 优点 | 代价 |
| --- | --- | --- | --- |
| 一连接一线程 | 早期 Tomcat BIO | 编程直观 | 万连接 = 万线程，上下文切换与内存爆炸 |
| 单线程 Reactor | Redis 6 前 | 无锁、实现简单 | 一个慢命令阻塞全部；无法利用多核做业务 |
| 主从 Reactor + worker 池 | **Kafka**、Netty 典型用法 | 网络与业务解耦，多核利用，背压清晰 | 多一次队列交接与线程切换；参数要调 |
| 单线程事件循环 + 协程 | Node.js、Redis 6+ IO 线程 | 并发高 | 业务仍不能阻塞；CPU 密集任务要外移 |

Kafka 选主从 Reactor 的根本原因：**它的业务处理真的会碰磁盘**。Redis 敢单线程是因为纯内存；Kafka 的 append/fetch 可能触发页缓存缺失后的磁盘 I/O，必须把这类阻塞隔离到 worker 层。零拷贝如何进一步压缩 worker 与网络层的成本，见 [高性能与零拷贝](high-performance-and-zero-copy.md)。

---

## 4. Produce 请求全流程

### 4.1 结论与全景图

一条 `acks=all` 的 Produce 请求：**网络线程收包 → worker 校验并写 leader 本地日志 → 若需等副本则挂入 Purgatory 立即释放 worker → follower Fetch 推进 HW → 事件触发延迟操作完成 → 响应经原 Processor 发回**。全程没有任何线程「原地等待副本」。

```mermaid
sequenceDiagram
    participant P as Producer
    participant PR as Processor（网络线程）
    participant H as KafkaRequestHandler（worker）
    participant RM as ReplicaManager
    participant LG as UnifiedLog（leader）
    participant PG as DelayedProduce Purgatory
    participant F as Follower Broker
    P->>PR: ProduceRequest(acks=-1, timeout)
    PR->>H: requestQueue.put
    H->>RM: KafkaApis#handleProduceRequest<br/>→ handleProduceAppend → appendRecords
    RM->>LG: Partition#appendRecordsToLeader<br/>→ appendAsLeader（校验/分配 offset/写 segment）
    LG-->>RM: LogAppendInfo（firstOffset/lastOffset）
    RM->>RM: maybeIncrementLeaderHW + actionQueue
    RM->>PG: tryCompleteElseWatch(DelayedProduce,<br/>keys=各 TopicPartition)
    Note over H: worker 立即返回处理下一个请求
    F->>RM: FetchRequest（replicaId≥0，拉新数据）
    RM-->>F: 返回记录，follower 追加并上报 LEO
    RM->>RM: HW 推进 → checkAndComplete(TopicPartitionOperationKey)
    PG->>PG: DelayedProduce#tryComplete：HW ≥ requiredOffset？
    PG-->>PR: onComplete → responseCallback → sendResponse
    PR-->>P: ProduceResponse（baseOffset / error）
```

### 4.2 源码链路（4.0 类名与方法名均已核实）

```
KafkaApis#handleProduceRequest
  → ReplicaManager#handleProduceAppend        ← 4.0 入口（事务校验层）
      → ReplicaManager#appendRecords(origin = AppendOrigin.CLIENT)
          → ReplicaManager#appendToLocalLog
              → Partition#appendRecordsToLeader
                  → UnifiedLog#appendAsLeader → UnifiedLog#append
          → ReplicaManager#maybeAddDelayedProduce
              → DelayedOperationPurgatory#tryCompleteElseWatch(DelayedProduce, keys)
```

**版本注**：3.x 资料常写 `KafkaApis → ReplicaManager#appendRecords`。4.0 在中间加了 `handleProduceAppend`：先做事务分区校验（必要时向事务协调器发 `AddPartitionsToTxn`，异步回调经 `KafkaRequestHandler.wrapAsyncCallback` 包装成 `CallbackRequest` 回到 worker 线程），再调 `appendRecords`。`appendRecords` 本身仍在（`WriteTxnMarkers` 等路径直接用它）。另外日志类在 **3.1 起已由 `kafka.log.Log` 更名为 `kafka.log.UnifiedLog`**（已核实：3.0.0 标签存在 `Log.scala`，3.1.0 起为 `UnifiedLog.scala`），仍是 core 模块的 Scala 类；storage 模块里另有一个同名 Java 类 `org.apache.kafka.storage.internals.log.UnifiedLog`，只是 producer 状态重建的工具类，**不是**日志本体，读源码时别认错。

**① 入口校验（KafkaApis#handleProduceRequest）**：事务 ID 鉴权 → topic 级 WRITE 鉴权（`authHelper.filterByAuthorized`）→ 按分区把请求分桶：未授权（`TOPIC_AUTHORIZATION_FAILED`）、不存在（`UNKNOWN_TOPIC_OR_PARTITION`）、记录非法（`ProduceRequest.validateRecords`）、合法。配额记账后调用：

```scala
replicaManager.handleProduceAppend(
  timeout = produceRequest.timeout.toLong,
  requiredAcks = produceRequest.acks,
  internalTopicsAllowed = internalTopicsAllowed,
  transactionalId = produceRequest.transactionalId,
  entriesPerPartition = authorizedRequestInfo,
  responseCallback = sendResponseCallback, ...)
```

**② min.insync.replicas 前置检查（Partition#appendRecordsToLeader）**：

```scala
val minIsr = effectiveMinIsr(leaderLog)
val inSyncSize = partitionState.isr.size
// Avoid writing to leader if there are not enough insync replicas to make it safe
if (inSyncSize < minIsr && requiredAcks == -1) {
  throw new NotEnoughReplicasException(...)
}
val info = leaderLog.appendAsLeader(records, leaderEpoch = this.leaderEpoch, ...)
(info, maybeIncrementLeaderHW(leaderLog))
```

注意 `effectiveMinIsr = leaderLog.config.minInSyncReplicas.min(remoteReplicasMap.size + 1)`——这里的 `remoteReplicasMap` 是分配给该分区的 follower 副本集合，作用是 **minISR 被副本数（RF）封顶**（例如 RF=2 却配了 minISR=3，实际按 2 生效），与分层存储无关。

**③ 日志追加（UnifiedLog#appendAsLeader → append）**：`appendAsLeader` 委托私有 `append`，后者先 `analyzeAndValidateRecords`（CRC、大小、时间戳、压缩、幂等序列号校验），再 `maybeRoll` 判断是否滚动 segment，最后写入活跃 segment 并更新 LEO。follower 侧走 `appendAsFollower`：`validateAndAssignOffsets = false`、`ignoreRecordSize = true`——**offset 由 leader 分配，follower 原样照抄**，这保证副本间 offset 完全一致。段文件与索引细节见 [日志存储与索引](log-storage-and-index.md)。

**④ 是否挂延迟操作（ReplicaManager#delayedProduceRequestRequired）**：

```scala
requiredAcks == -1 &&
entriesPerPartition.nonEmpty &&
localProduceResults.values.count(_.exception.isDefined) < entriesPerPartition.size
```

即：只有 `acks=all`、有数据、且至少一个分区本地写入成功，才创建 `DelayedProduce` 挂入 Purgatory；否则立即回调响应。watch key 是每分区一个 `TopicPartitionOperationKey`。

### 4.3 acks 语义与响应路径

| acks | 何时回响应 | 丢数据窗口 | 4.0 响应路径（已核实） |
| --- | --- | --- | --- |
| `0` | 不等任何确认 | 网络丢包/leader 崩溃即丢 | `sendNoOpResponseExemptThrottle`；**若有错误则直接关连接**（客户端无法收到错误响应，只能靠断连感知） |
| `1` | leader 本地写入成功 | leader 崩溃且未复制出去的数据丢失 | 本地 append 后立即 `responseCallback` |
| `all` / `-1` | ISR 全部复制（HW 越过 requiredOffset） | 配合 `min.insync.replicas≥2` 时基本不丢 | `DelayedProduce` 等 HW 推进 |

两个容易忽略的点：

- **acks=all 等的是「当时的 ISR」，不是「所有副本」**。ISR 收缩到只剩 leader 时，acks=all 退化为 acks=1——所以必须搭配 `min.insync.replicas`（默认 1，已核实）才有意义。ISR 机制详见 [副本与 ISR](replication-and-isr.md)。
- 4.0 生产者默认 `acks=all` 且 `enable.idempotence=true`（`ProducerConfig` 已核实），「默认配置」的 durability 比老资料描述的强得多。

### 4.4 DelayedProduce：完成、超时与一个精巧的预设

`DelayedProduce#tryComplete` 对每个 `acksPending` 的分区调 `Partition#checkEnoughReplicasReachOffset(requiredOffset)`（requiredOffset = 本地 lastOffset + 1）：

```scala
// Partition#checkEnoughReplicasReachOffset（节选）
if (leaderLog.highWatermark >= requiredOffset) {
  if (minIsr <= curMaximalIsr.size) (true, Errors.NONE)
  else (true, Errors.NOT_ENOUGH_REPLICAS_AFTER_APPEND)
} else (false, Errors.NONE)
```

**超时错误码的预设技巧**（4.0 已核实，值得在面试里讲）：`DelayedProduce` 构造时就把成功写入分区的 `responseStatus.error` **预设为 `REQUEST_TIMED_OUT`**、`acksPending = true`；`tryComplete` 成功时才清成 `NONE`。于是超时路径（`forceComplete → onComplete`）什么都不用改，响应里自然带着 `REQUEST_TIMED_OUT`：

```scala
// DelayedProduce 构造体（节选）
if (status.responseStatus.error == Errors.NONE) {
  // Timeout error state will be cleared when required acks are received
  status.acksPending = true
  status.responseStatus.error = Errors.REQUEST_TIMED_OUT
}
```

触发 `tryComplete` 的事件来自 `ReplicaManager#addCompletePurgatoryAction`：本地 append 后若 `LeaderHwChange.INCREASED`，对 produce/fetch/deleteRecords 三个 Purgatory 都 `checkAndComplete`（topicId 存在时还会唤醒 `delayedShareFetchPurgatory`）；若 HW 没变（`SAME`）只唤醒 fetch——因为 follower 的 Fetch 本身会汇报 LEO 并可能推进 HW，**副本同步的每一步都是延迟操作的唤醒源**，不需要任何轮询。

### 4.5 错误码速查

| 错误码 | 触发时机 | 客户端行为 |
| --- | --- | --- |
| `NOT_ENOUGH_REPLICAS` | **写入前** ISR < min.insync.replicas（仅 acks=all） | 可重试（刷新元数据后重试） |
| `NOT_ENOUGH_REPLICAS_AFTER_APPEND` | 已写入并挂入 Purgatory，**等待期间** ISR 收缩到 minIsr 以下 | 可重试；注意数据可能已写入，幂等生产者防重 |
| `REQUEST_TIMED_OUT` | `produceRequest.timeout` 内 HW 未达标 | 可重试；幂等/事务下注意乱序与重复语义 |
| `NOT_LEADER_OR_FOLLOWER` | 分区 leader 不在本 Broker | 刷新元数据重连；v10+ 响应附带 currentLeader |
| `UNKNOWN_TOPIC_OR_PARTITION` | 元数据里没有该分区 | 刷新元数据；自动建 topic 关闭时需先建 |
| `INVALID_REQUIRED_ACKS` | acks 不是 -1/0/1（`isValidRequiredAcks`） | 配置错误，不可重试 |
| `RECORD_TOO_LARGE` / `INVALID_RECORD` | 记录校验失败 | 修数据/调 `message.max.bytes` |
| `TOPIC_AUTHORIZATION_FAILED` | ACL 拒绝 | 修权限 |
| `KAFKA_STORAGE_ERROR` | 日志目录离线/磁盘错误 | 不可重试，运维修盘 |

### 4.6 边界与实践

- **可用性换 durability**：`replication.factor=3 + min.insync.replicas=2 + acks=all` 允许挂 1 台仍可写；挂 2 台时写入报 `NOT_ENOUGH_REPLICAS`（拒绝服务保数据）。`min.insync.replicas=3` 则挂 1 台就不可写。这是显式权衡，不是 bug。
- **单节点复现 NOT_ENOUGH_REPLICAS**（可运行）：

```bash
bin/kafka-configs.sh --bootstrap-server localhost:9092 --alter \
  --entity-type topics --entity-name orders --add-config min.insync.replicas=2
bin/kafka-console-producer.sh --bootstrap-server localhost:9092 --topic orders \
  --producer-property acks=all
# 输入任意消息，将看到：
# org.apache.kafka.common.errors.NotEnoughReplicasException:
#   The size of the current ISR [0] is insufficient to satisfy the min.isr requirement of 2 ...
```

- 超时预算要成链看：客户端 `delivery.timeout.ms`（默认 120s）≥ `request.timeout.ms`（默认 30s，即 ProduceRequest.timeout 的来源）+ 重试退避；Broker 侧 `DelayedProduce` 用的就是请求里带的 timeout。排查「生产突然变慢」时先分清是排队慢、本地写慢还是等副本慢（第 7 章）。

---

## 5. Fetch 请求全流程

### 5.1 结论与全景图

Fetch 是 Kafka 里**复用度最高**的请求：消费者拉数据、follower 复制副本，走的是同一个 `handleFetchRequest`。读路径直接命中本地日志（多数情况是页缓存），数据不够时挂 `DelayedFetch` 等新数据，而不是空转轮询。

```mermaid
flowchart TB
    A["FetchRequest 到达<br/>KafkaApis#handleFetchRequest"] --> B["FetchManager#newContext<br/>（增量 fetch session，v7+）"]
    B --> C["ReplicaManager#fetchMessages"]
    C --> D["readFromLog → Partition#fetchRecords<br/>→ UnifiedLog#read（按 isolation 定上界）"]
    D --> E{"立即响应条件满足？<br/>maxWait≤0 / 无分区 / 字节≥minBytes /<br/>有错误 / divergingEpoch / preferredReplica"}
    E -- 是 --> F["responseCallback → 组装 FetchResponse<br/>（含 HW / LSO / abortedTxns）"]
    E -- 否 --> G["DelayedFetch 挂入 Fetch Purgatory<br/>watch key = TopicPartition"]
    G -->|"新 Produce 使 HW/LEO 变化<br/>checkAndComplete"| H["tryComplete：累计可读字节 ≥ minBytes？"]
    G -->|"fetch.max.wait.ms 到期"| I["forceComplete：有多少回多少"]
    H --> J["onComplete：readFromLog(readFromPurgatory=true)<br/>再读一次 → 响应"]
    I --> J
    F --> K["Processor 发送<br/>FileRecords → transferTo（零拷贝）"]
    J --> K
```

### 5.2 follower fetch vs consumer fetch

| 维度 | follower fetch（副本同步） | consumer fetch |
| --- | --- | --- |
| 识别 | `replicaId ≥ 0`（`FetchRequest.isFromFollower`） | `replicaId = -1`（普通消费者） |
| 鉴权 | Cluster 级 `CLUSTER_ACTION`（一次校验） | 每 topic `READ`（ACL） |
| 读取上界 | `FetchIsolation.LOG_END`（LEO，能读未提交数据） | `HIGH_WATERMARK`；`read_committed` 时 `TXN_COMMITTED`（LSO） |
| 配额 | `quotas.leader`（复制限流），响应 `sendResponseExemptThrottle` | `quotas.fetch` + `quotas.request`，超限返回**空响应**并 throttle |
| 字节上限 | 不受消费者配额窗口约束 | `min(请求 maxBytes, broker fetch.max.bytes, 配额窗口)` |
| 额外职责 | 上报 follower LEO/epoch，驱动 leader HW 推进与 ISR 判定 | 携带 rackId 支持就近读（KIP-392） |

`UnifiedLog#read` 的上界选择（4.0 已核实）：

```scala
val maxOffsetMetadata = isolation match {
  case FetchIsolation.LOG_END        => localLog.logEndOffsetMetadata
  case FetchIsolation.HIGH_WATERMARK => fetchHighWatermarkMetadata
  case FetchIsolation.TXN_COMMITTED  => fetchLastStableOffsetMetadata
}
localLog.read(startOffset, maxLength, minOneMessage, maxOffsetMetadata, ...)
```

这解释了「为什么消费者读不到刚写入的消息」：不是没写进去，而是 HW 还没越过它。事务隔离级别与 aborted 事务索引见 [事务与 Exactly-Once](exactly-once-and-transactions.md)。

### 5.3 立即响应 vs 延迟等待

`ReplicaManager#fetchMessages` 的立即响应条件（4.0 原文逻辑）：无远程存储读取需求，且满足以下任一——`params.maxWaitMs <= 0`、请求分区为空、`bytesReadable >= params.minBytes`、读取发生错误、发现 diverging epoch、存在 preferred read replica。否则创建 `DelayedFetch` 挂 Purgatory。

对应消费者参数（4.0 `ConsumerConfig` 已核实）：`fetch.min.bytes = 1`、`fetch.max.wait.ms = 500`、`fetch.max.bytes = 50MB`。默认 minBytes=1 意味着「有一条就回」，低延迟优先；调大 minBytes 是**用延迟换吞吐**（攒批减少请求数），典型日志管道场景。

`DelayedFetch#tryComplete` 的完成条件（Case 编号沿用源码注释）：

- **Case F**：fetchOffset 落后于当前 segment（`onOlderSegment`）或超过 endOffset（leader 截断）→ 立即完成，让客户端去读旧段/触发截断；
- **Case G**：同 segment 内累计可读字节 `accumulatedSize >= params.minBytes` → 完成；
- **Case H**：等待期间发生 epoch 分叉（需要 truncation）→ 立即完成；
- **Case A~E**：leader 变更、分区消失、磁盘离线、epoch 被 fence → 立即完成并带错误。

`onComplete` 会**再读一次日志**（`readFromLog(readFromPurgatory = true)`）——因为挂起期间数据可能又变了，响应必须以完成时刻的真实数据为准。超时（`fetch.max.wait.ms`）则有多少回多少，**空响应也是合法响应**，消费者据此继续下一轮 poll。

### 5.4 minOneMessage：防止大消息饿死

`readFromLog` 里（4.0 已核实）：

```scala
var minOneMessage = !params.hardMaxBytesLimit
readPartitionInfo.foreach { case (tp, fetchInfo) =>
  val readResult = read(tp, fetchInfo, limitBytes, minOneMessage)
  if (recordBatchSize > 0) minOneMessage = false   // 读到第一个非空分区后收紧
  limitBytes = math.max(0, limitBytes - recordBatchSize)
}
```

若第一条消息就超过 `fetch.max.bytes`，严格按上限读会**永远返回空**，消费者卡死。`minOneMessage=true` 允许第一个分区的第一条消息突破上限，保证消费能前进。注意 `FetchParams#hardMaxBytesLimit()` 的实现是 `requestVersion <= 2`（已核实）——**只有 v2 及更老的协议是硬上限**，现代客户端（v3+，含 follower）都享受 minOneMessage 保护；很多老资料说「follower 是硬上限」并不准确。

### 5.5 出口：零拷贝

读到的 `FileRecords` 直接包装 segment 文件区间，响应发送时经 `transferTo`（Linux sendfile）从页缓存直达网卡，不经过用户态拷贝；消费者侧再按压缩格式批量解压。完整推导（sendfile vs mmap、DMA gather、4.x 的 io_uring 探索等）见 [高性能与零拷贝](high-performance-and-zero-copy.md)。这里只强调架构含义：**Fetch 的 worker 线程只做「定位 + 包装」，真正的字节搬运发生在网络层与内核**，这是 io 线程数可以远小于连接数的原因之一。

### 5.6 边界

- `fetch.max.bytes`（Broker 默认 50MB）与 `message.max.bytes` 要匹配，否则单条大消息可能装不进一次 fetch（靠 minOneMessage 兜底，但吞吐受损）。
- 4.x 的 `fetchMessages` 已内置远程存储分支（`delayedRemoteStorageFetch` / `processRemoteFetch`，KIP-405 分层存储）：本地段读不到时可能挂 `DelayedRemoteFetch` 去对象存储拉，延迟模型完全不同，见 [生态与新特性](ecosystem-and-new-features.md)。
- 消费者 lag 排查不要只盯 `records-lag-max`：fetch 会话、rebalance、`max.poll.records` 都会影响表观 lag，见 [消费者与 Rebalance](consumer-and-rebalance.md) 与 [可靠性与积压](reliability-and-backlog.md)。

---

## 6. Purgatory 与层级时间轮

### 6.1 为什么需要延迟操作

`acks=all` 要等副本、`fetch.min.bytes` 要等攒批——这类「条件未来才满足」的请求，若让 worker 线程原地 sleep/轮询，8 个 io 线程瞬间被占满。Kafka 的答案是 **Purgatory（炼狱）**：把请求封装成 `DelayedOperation`，挂到两个索引上——

1. **事件索引（Watchers）**：按 watch key（如 TopicPartition）挂链表，相关事件发生时精准唤醒；
2. **超时索引（Timer）**：层级时间轮，到期强制完成。

worker 挂完立即返回，**没有任何线程为等待中的请求停留**。

### 6.2 DelayedOperationPurgatory 结构（4.0 已核实）

4.0 中该类是 Java 实现，位于 `server-common` 模块 `org.apache.kafka.server.purgatory.DelayedOperationPurgatory`（3.x 早期为 core 模块 Scala 实现；时间轮同期从 `kafka.utils.timer` 迁到 `org.apache.kafka.server.util.timer`，3.0.0 标签仍可核实旧 Scala 路径）。核心结构：

```java
private static final int SHARDS = 512; // Shard the watcher list to reduce lock contention
private final List<WatcherList> watcherLists;   // 512 个分片，按 key.hashCode 取模

private class WatcherList {
    ConcurrentHashMap<DelayedOperationKey, Watchers> watchersByKey;
    ReentrantLock watchersLock;
}
private class Watchers {                        // 一个 key 上挂的所有延迟操作
    ConcurrentLinkedQueue<T> operations;
}
```

**tryCompleteElseWatch 的双重检查**（面试高频：为什么先 try 再 watch 再 try？）：

```java
if (operation.safeTryCompleteOrElse(() -> {
    watchKeys.forEach(key -> {
        if (!operation.isCompleted()) watchForOperation(key, operation);
    });
    ...
})) {
    return true;
}
// 挂上 watcher 后再检查一次；仍未完成才加入超时时间轮
if (!operation.isCompleted()) {
    if (timerEnabled) timeoutTimer.add(operation);
    ...
}
```

原因：「检查条件」与「挂上 watcher」之间存在窗口——若先挂后查，可能错过恰好发生在窗口内的事件；若只查不挂，之后没人唤醒。源码的做法是**先尝试完成；失败则挂到所有 key 上，再查一次**：第二次检查时操作已在所有 watcher 列表里，任何后续事件都不会漏。这是经典的 double-check 并发模式，源码注释里专门讲了一个锁顺序的故事（"story about lock"）。

**事件唤醒**：`checkAndComplete(key)` → 找到该 key 的 `Watchers` → 遍历 `safeTryComplete()`，完成即移除。唤醒源就是第 4/5 章的 `addCompletePurgatoryAction`（HW/LEO 变化）。

**超时与清理**：每个 Purgatory 自带一个 `ExpiredOperationReaper` 线程（`ShutdownableThread`，名字 `ExpirationReaper-{brokerId}-{Produce|Fetch}`），循环执行：

```java
public void doWork() {
    advanceClock(200L);   // 4.0 是 200ms，不是老资料里的 20ms
}
// advanceClock 内部：
timeoutTimer.advanceClock(timeoutMs);
if (estimatedTotalOperations.get() - numDelayed() > purgeInterval) {
    // 已完成但仍挂在 watcher 上的操作太多 → 全量 purgeCompleted
}
```

`purgeInterval` 由 `producer.purgatory.purge.interval.requests` / `fetch.purgatory.purge.interval.requests` 控制（默认均 1000，已核实）。为什么需要 purge？操作被事件完成后，时间轮里的条目取消了，但 watcher 链表采用惰性移除——不清理会内存膨胀。指标 `PurgatorySize`（watcher 上的操作数）与 `NumDelayedOperations`（时间轮里的操作数）分别对应两个索引。

### 6.3 TimingWheel：层级时间轮（4.0 已核实）

`SystemTimer(executorName)` 默认构造参数：**tickMs = 1，wheelSize = 20**（已核实构造链 `this(executorName, 1, 20, ...)`）。于是：

| 层 | tickMs | wheelSize | interval（一格跨度 × 格数） | 覆盖范围 |
| --- | --- | --- | --- | --- |
| 第 1 层 | 1ms | 20 | 20ms | [now, now+20ms) |
| 第 2 层（overflow） | 20ms | 20 | 400ms | [now, now+400ms) |
| 第 3 层 | 400ms | 20 | 8s | [now, now+8s) |
| 第 4 层 | 8s | 20 | 160s | …按需惰性创建 |

`TimingWheel#add` 的分流逻辑（原文节选）：

```java
if (timerTaskEntry.cancelled()) {
    return false;
} else if (expiration < currentTimeMs + tickMs) {
    return false;                              // 已到期，交给调用方立即执行
} else if (expiration < currentTimeMs + interval) {
    long virtualId = expiration / tickMs;
    int bucketId = (int) (virtualId % (long) wheelSize);
    // 放入 bucket；bucket 过期时间变化时才入 DelayQueue（见 6.4）
} else {
    if (overflowWheel == null) addOverflowWheel();
    return overflowWheel.add(timerTaskEntry);  // 超出本层范围 → 上层轮
}
```

`advanceClock` 只把 `currentTimeMs` 对齐到 tick 边界，并递归推进 overflow 轮。**高层轮的 bucket 到期时，其中任务被重新插入（reinsert）低层轮**——此时剩余延迟已落入低层范围，最终在第 1 层精确到期。这就是「层级」的含义：粗粒度轮负责远期，到期前逐级降级到细粒度轮。

**O(1) 分析**（源码 javadoc 原话："A timing wheel has O(1) cost for insert/delete ... whereas priority queue based timers, such as java.util.concurrent.DelayQueue and java.util.Timer, have O(log n)"）：

- 插入：算 `bucketId` 是纯算术，链表尾插 O(1)；跨层时最多插入 m 次（m = 层数），javadoc 明确写 hierarchical insert 是 **O(m)**，m 通常 ≤ 4~5，与任务总量 n 无关；
- 删除/取消：`TimerTaskEntry` 双向链表摘除 O(1)；
- 到期推进：只处理当前 bucket，成本与该 bucket 内任务数成正比，**均摊**到每个任务是 O(1)。

**具体例子**：t=0 时插入一个 350ms 后到期的任务。第 1 层 interval=20ms 装不下 → 第 2 层（tick=20ms）：`virtualId = 350/20 = 17`，bucket 17，bucket 过期时间 340ms。t=340ms 该 bucket 到期，任务 reinsert：此时剩余 10ms < 20ms，落入第 1 层 bucket `350 % 20 = 10`，过期时间 350ms。t=350ms bucket 到期，任务已过期 → 提交执行。**精度由最底层 tick（1ms）决定，与任务总量无关**。

### 6.4 SystemTimer：DelayQueue 驱动的是 bucket，不是任务

这是最容易被讲错的一层。4.0 的 `SystemTimer`（已核实）：

```java
private final DelayQueue<TimerTaskList> delayQueue;   // 元素是 bucket！

public boolean advanceClock(long timeoutMs) throws InterruptedException {
    TimerTaskList bucket = delayQueue.poll(timeoutMs, TimeUnit.MILLISECONDS);
    if (bucket != null) {
        writeLock.lock();
        try {
            while (bucket != null) {
                timingWheel.advanceClock(bucket.getExpiration());
                bucket.flush(this::addTimerTaskEntry);   // 到期任务执行 / 未到期 reinsert
                bucket = delayQueue.poll();
            }
        } finally { writeLock.unlock(); }
        return true;
    }
    return false;
}
```

关键设计：

1. **DelayQueue 里只有 bucket（`TimerTaskList`）**。每层轮至多 20 个 bucket 在队列里，堆规模是常数级（≤ 20×层数），`O(log b)` 的 b 与百万级任务数无关——时间轮把「海量任务的排序」降维成「少量 bucket 的排序」。
2. bucket 只在**过期时间变化**时才入队（`setExpiration` 返回 true 才 `queue.offer`），同一轮转内重复插入不会重复入队（源码注释专门解释了这点）。
3. **4.0 的 SystemTimer 自身没有推进线程**：`advanceClock` 由外部调用方驱动——即 6.2 的 `ExpiredOperationReaper`（每 200ms 一轮）。到期任务的执行交给单线程 `taskExecutor`（线程名 `executor-{purgatoryName}`），所以 `onComplete` 回调必须轻量（实际只是组装响应入队）。
4. 并发保护：`add` 拿读锁、`advanceClock` 拿写锁（`TimingWheel` 本身非线程安全，javadoc 明确要求调用方保证 add 与 advanceClock 互斥）。

```mermaid
flowchart LR
    subgraph wheel["SystemTimer"]
        W1["第1层轮 tick=1ms<br/>20 buckets"]
        W2["第2层轮 tick=20ms<br/>20 buckets"]
        W3["第3层轮 tick=400ms<br/>…"]
        DQ["DelayQueue&lt;TimerTaskList&gt;<br/>只装 bucket，常数规模"]
        EX["单线程 taskExecutor<br/>执行到期任务"]
    end
    R["ExpiredOperationReaper<br/>每 200ms advanceClock"] -->|"poll 到期 bucket"| DQ
    DQ -->|"flush：到期→执行<br/>未到期→reinsert"| W1
    W2 -->|"bucket 到期降级"| W1
    W3 --> W2
    W1 -->|"bucket 过期时间变化时入队"| DQ
    W1 --> EX
```

### 6.5 边界与代价

- **内存**：每个延迟操作是一个对象 + watcher 链表节点 + 时间轮条目。百万级并发 acks=all 请求时 Purgatory 本身占数百 MB；`PurgatorySize` 持续上涨且 `NumDelayedOperations` 不涨，说明 purge 跟不上或 watcher 泄漏。
- **精度**：到期精度 = 最底层 tick（1ms）+ reaper 轮询间隔（200ms）的调度抖动；时间轮不是硬实时定时器。
- **执行线程**：所有到期任务在单线程 executor 上跑，任何一个 `onComplete` 阻塞都会拖慢整个 Purgatory 的超时处理——这是「回调必须轻量」的硬约束。
- **取消不回收 bucket**：任务取消只是摘链表节点，bucket 仍会到期空转一次；海量短命任务下靠 purgeInterval 兜底。

### 6.6 同类定时器对比（选型视角）

| 实现 | 结构 | 插入/删除 | 到期驱动 | 特点与代价 |
| --- | --- | --- | --- | --- |
| JDK `DelayQueue` / `Timer` | 二叉堆 | O(log n) | 堆顶阻塞 poll | 通用；n 大时插入贵，且每任务一个堆节点 |
| Netty `HashedWheelTimer` | 单层轮 + round 计数 | O(1) | 单线程每 tick 扫一个 bucket | 无层级：远期任务靠 round 数空转多圈；bucket 内任务多时 tick 扫描变贵；适合海量短超时（连接空闲） |
| **Kafka 层级时间轮** | 多层轮 + bucket 级 DelayQueue | O(1)（跨层 O(m)） | reaper 线程 poll bucket | 远期任务不空转（到期前降级）；bucket 级堆常数规模；实现最复杂 |
| RocketMQ 定时消息 | 早期：固定 delay level 队列；5.x：TimerWheel + TimerLog（磁盘） | O(1) | 轮 + 持久化日志 | 目标是「任意时刻可恢复的持久化定时」，与 Kafka 纯内存 Purgatory 定位不同 |

> 注：Netty/RocketMQ 两行基于各自公开实现与文档的通行结论，本轮未逐行核对其源码；Kafka 行全部按 4.0 源码核实。

一句话选型：**进程内海量延迟操作、要求插入删除 O(1) 且远期不空转 → 层级时间轮；简单场景 JDK DelayQueue 足够；需要持久化定时消息 → RocketMQ 式 TimerLog 或数据库扫表**。Kafka 的 Purgatory 是「事件驱动为主、时间轮兜底」的混合体，时间轮只是它的超时索引——这个定位比「Kafka 用时间轮做延迟队列」的流行说法更准确。

---

## 7. 边界与排查

### 7.1 关键指标清单（名称按 4.0 源码核实）

| 指标（JMX ObjectName 关键部分） | 含义 | 健康参考 |
| --- | --- | --- |
| `kafka.server:type=KafkaRequestHandlerPool,name=RequestHandlerAvgIdlePercent` | worker 平均空闲率（阻塞取请求时间占比） | > 0.3 较从容；< 0.2 持续 → worker 饱和 |
| `kafka.network:type=SocketServer,name=NetworkProcessorAvgIdlePercent` | 网络线程平均空闲率 | < 0.3 → 网络层瓶颈（连接数/小包/CPU） |
| `kafka.network:type=RequestChannel,name=RequestQueueSize` | 请求队列深度 | 长期接近 500 → 背压已传导到客户端 |
| `kafka.network:type=RequestChannel,name=ResponseQueueSize`（可按 processor 标签细分） | 响应队列深度 | 高 → 网络发送慢/客户端接收慢 |
| `kafka.network:type=RequestMetrics,name=RequestQueueTimeMs,request=Produce\|Fetch` | 排队耗时 | 高 → io 线程不足或磁盘慢 |
| `...name=LocalTimeMs` | leader 本地处理（含磁盘写） | 高 → 磁盘/页缓存问题 |
| `...name=RemoteTimeMs` | 挂 Purgatory 等待（副本/攒批） | Produce 高 → follower 慢；Fetch 高通常是 minBytes 等待，属正常 |
| `...name=TotalTimeMs` | 端到端 | 分解 = Queue + Local + Remote + ResponseQueue + ResponseSend |
| `kafka.server:type=DelayedOperationPurgatory,delayedOperation=Produce,name=PurgatorySize / NumDelayedOperations` | 延迟操作规模 | 突增 → 副本同步出问题或流量尖峰 |
| `kafka.server:type=DelayedProduceMetrics,name=ExpiresPerSec` | Produce 超时速率 | > 0 持续 → 查 ISR/网络/磁盘 |
| `kafka.server:type=ReplicaManager,name=UnderReplicatedPartitions` | 落后副本分区数 | > 0 → 副本同步异常 |
| `kafka.network:type=SocketServer,name=MemoryPoolAvailable` | 网络内存池余量（开启 queued.max.request.bytes 时） | 趋零 → 大请求积压 |

### 7.2 症状 → 定位决策表

| 症状 | 先看 | 常见根因 | 动作 |
| --- | --- | --- | --- |
| 生产整体变慢，客户端超时 | `TotalTimeMs` 分解 | Queue 高：worker 饱和；Local 高：磁盘慢/页缓存脏页回写风暴；Remote 高：follower 落后 | 对应加 io 线程 / 查磁盘 util 与 fsync / 查 ISR 与跨机房带宽 |
| `RequestQueueSize` 长期满 | 两个 IdlePercent | worker 全忙（handler idle≈0）或网络线程卡住 | 先确认磁盘，再调 `num.io.threads`；盲目加 `queued.max.requests` 只会加深排队 |
| 部分连接慢、其他正常 | 按 processor 标签的 ResponseQueueSize | 单个 Processor 被 put 阻塞 / 某客户端接收慢 | 检查该 Processor 名下连接与大请求 |
| `NOT_ENOUGH_REPLICAS` 频发 | ISR、`UnderReplicatedPartitions` | follower 挂/慢，ISR 收缩到 minIsr 以下 | 修副本；临时降 minIsr 是**拿 durability 换可用性**，要显式决策 |
| Produce `REQUEST_TIMED_OUT` 但磁盘正常 | `RemoteTimeMs`、follower fetch 延迟 | 副本链路慢（网络/对端磁盘），HW 推不动 | 查 `replica.lag.time.max.ms`（默认 30s）内的追赶能力 |
| Fetch 空响应多、lag 涨 | fetch 配额、`fetch.min.bytes` | 被 throttle（配额）或数据真不够 | 看响应 throttleTimeMs；区分「等数据」与「被限流」 |
| 连接数暴涨后拒绝连接 | ConnectionQuotas 相关日志 | `max.connections` / per-ip 超限 | 调配额或查客户端连接泄漏 |

### 7.3 动手观测（可运行）

```bash
# 用自带 JmxTool 直接拉 worker 空闲率（每秒一次，共 5 次）
bin/kafka-run-class.sh kafka.tools.JmxTool \
  --jmx-url service:jmx:rmi:///jndi/rmi://localhost:9999/jmxrmi \
  --object-name 'kafka.server:type=KafkaRequestHandlerPool,name=RequestHandlerAvgIdlePercent' \
  --reporting-interval 1000 --num-iterations 5

# 请求耗时分解（Produce）
bin/kafka-run-class.sh kafka.tools.JmxTool \
  --jmx-url service:jmx:rmi:///jndi/rmi://localhost:9999/jmxrmi \
  --object-name 'kafka.network:type=RequestMetrics,name=TotalTimeMs,request=Produce'
```

（Broker 需开启 JMX 端口，如 `JMX_PORT=9999` 启动。）监控体系与告警阈值设计见 [可靠性与积压](reliability-and-backlog.md)。

---

## 8. 高频追问集

**Q1：为什么用 Reactor 而不是一连接一线程？**
期望答案：Kafka 单 Broker 承载上万连接，一连接一线程的内存与上下文切换成本不可接受；更关键的是业务处理会碰磁盘（可能阻塞毫秒级），必须把「非阻塞网络 I/O」与「可阻塞业务」分层。Acceptor 管接入、Processor 管读写解析、worker 管业务，有界队列解耦并提供背压与观测点。对比 Redis 单线程：那是纯内存业务才敢做的选择。

**Q2：时间轮怎么做到 O(1)？为什么还要配一个 DelayQueue？**
期望答案：插入 = 算术定位 bucket + 链表尾插，O(1)；删除 = 双向链表摘除，O(1)；跨层插入 O(m)，m 是层数（常数级）。DelayQueue 里装的是 **bucket 而非任务**，每层至多 wheelSize=20 个 bucket 在堆里，堆规模与任务总量无关；它只负责「下一个最早到期的 bucket 是谁」，让 reaper 线程可以阻塞等待而不是每毫秒空转。层级结构解决单层轮的溢出问题：远期任务放粗粒度轮，到期前 reinsert 降级到细粒度轮，避免 Netty 式 round 空转。

**Q3：acks=all 且 ISR 不足时发生什么？**
期望答案：分两个时机。**写入前** ISR < min.insync.replicas：`Partition#appendRecordsToLeader` 直接抛 `NotEnoughReplicasException`（`NOT_ENOUGH_REPLICAS`），根本不写。**写入后等待期间** ISR 收缩：`checkEnoughReplicasReachOffset` 返回 `NOT_ENOUGH_REPLICAS_AFTER_APPEND`。若 HW 在 timeout 内始终不达标：`DelayedProduce` 构造时预设的 `REQUEST_TIMED_OUT` 随响应返回。三者都是可重试错误，但语义不同——前者没写、后两者可能已写，幂等生产者负责去重。

**Q4：Kafka 为什么读不删除？消费状态存哪？**
期望答案：日志是 append-only 的提交日志，删除会破坏顺序 I/O 与多订阅方独立消费；消费进度是 per-group 的一个 offset，提交到内部 topic `__consumer_offsets`（compact 清理）。数据生命周期由 retention/compaction 独立管理。代价是存储占用与「重放即重算」的业务责任。

**Q5：请求队列满了会怎样？背压如何传导？**
期望答案：`RequestChannel#sendRequest` 是 `ArrayBlockingQueue.put`，Processor 阻塞 → 该 Processor 名下所有连接停止读取 → 内核 TCP 接收缓冲满 → 滑动窗口归零 → 客户端 send 阻塞/超时。粒度是 Processor 级而非全局。另有「入队即 mute」保证单连接只有一个未决请求，以及 `queued.max.request.bytes` 内存池做第二维度背压。

**Q6：acks=0 出错为什么直接关连接？**
期望答案：acks=0 协议上就没有响应（`sendNoOpResponseExemptThrottle`），Broker 无法把错误告诉客户端；4.0 的做法是出错时 `closeConnection`，让客户端通过断连感知并重试/刷新元数据。这是「无确认语义」下的唯一错误通道。

**Q7：follower fetch 和 consumer fetch 的区别？**
期望答案：同一个 FetchRequest，按 replicaId 区分。follower 要 ClusterAction 权限、读 LEO（能读未提交数据）、走复制配额且响应豁免请求限流、顺带上报 LEO 驱动 HW；consumer 要 topic READ、读 HW（read_committed 读 LSO）、走 fetch/request 配额、超限返回空响应。副本同步因此不需要单独的复制协议。

**Q8：tryCompleteElseWatch 为什么要「先试、再挂、再试」？**
期望答案：检查与挂 watcher 不是原子的。只查不挂会错过后续事件；先挂后查可能重复完成。源码用 `safeTryCompleteOrElse`：第一次尝试失败 → 挂到所有 key → 第二次尝试。第二次检查时已在所有 watcher 列表上，窗口内发生的事件要么已被第一次/第二次检查看到，要么会触发 watcher，不会漏。完成本身用 CAS 保证只执行一次（`DelayedOperation` 的 completed 状态）。

**Q9：fetch.max.bytes 比单条消息小会怎样？**
期望答案：现代协议（v3+）`minOneMessage=true`，第一个分区的第一条消息允许突破上限，保证不饿死；读到非空分区后后续分区收紧限额。只有 v2 及更老协议是硬上限（`hardMaxBytesLimit = requestVersion <= 2`）。工程上仍应让 fetch.max.bytes ≥ message.max.bytes，否则大消息场景吞吐退化。

**Q10：一条 Produce 请求的耗时怎么分解排查？**
期望答案：`TotalTimeMs = RequestQueueTimeMs（排队）+ LocalTimeMs（leader 本地写）+ RemoteTimeMs（Purgatory 等副本）+ ResponseQueueTimeMs + ResponseSendTimeMs`。排队高看 handler idle 与磁盘；Local 高看磁盘 util/页缓存；Remote 高看 ISR、follower 机器与网络；发送高看客户端接收与带宽。先分解再动手，避免「一慢就加线程」。

---

## 9. 参考资料

官方文档：

- Kafka 4.0 Documentation — Design（消息模型、持久化、效率）：https://kafka.apache.org/documentation/#design
- Broker Configs（num.network.threads / num.io.threads / queued.max.requests / listeners）：https://kafka.apache.org/documentation/#brokerconfigs
- Producer Configs（acks / enable.idempotence / delivery.timeout.ms）：https://kafka.apache.org/documentation/#producerconfigs
- Consumer Configs（fetch.min.bytes / fetch.max.wait.ms / fetch.max.bytes）：https://kafka.apache.org/documentation/#consumerconfigs
- KIP-500（Replace ZooKeeper with a Self-Managed Quorum Controller）：https://cwiki.apache.org/confluence/display/KAFKA/KIP-500
- KIP-405（Kafka Tiered Storage）：https://cwiki.apache.org/confluence/display/KAFKA/KIP-405
- Kafka 协议（ApiKeys / 请求头）：https://kafka.apache.org/protocol

源码锚点（apache/kafka，`4.0` 标签，本轮已逐一核实）：

| 锚点 | 路径 | 本文用途 |
| --- | --- | --- |
| `Acceptor#acceptNewConnections` / `Processor#run` | `core/src/main/scala/kafka/network/SocketServer.scala` | 3.3 轮询分配、七步循环、mute |
| `RequestChannel#sendRequest` / `#receiveRequest` | `core/src/main/scala/kafka/network/RequestChannel.scala` | 3.3 有界队列与阻塞语义 |
| `KafkaRequestHandler#run` / `KafkaRequestHandlerPool` | `core/src/main/scala/kafka/server/KafkaRequestHandler.scala` | 3.3 worker 循环与空闲率 |
| `BrokerServer`（dataPlaneRequestHandlerPool 装配） | `core/src/main/scala/kafka/server/BrokerServer.scala` | 3.3 线程池装配 |
| `KafkaApis#handle` / `#handleProduceRequest` / `#handleFetchRequest` | `core/src/main/scala/kafka/server/KafkaApis.scala` | 2.4 分发、4.2/5.1 入口 |
| `ReplicaManager#handleProduceAppend` / `#appendRecords` / `#fetchMessages` / `#addCompletePurgatoryAction` | `core/src/main/scala/kafka/server/ReplicaManager.scala` | 4.2/5.3 主链路 |
| `Partition#appendRecordsToLeader` / `#checkEnoughReplicasReachOffset` | `core/src/main/scala/kafka/cluster/Partition.scala` | 4.2/4.4 minIsr 与错误码 |
| `UnifiedLog#appendAsLeader` / `#appendAsFollower` / `#read` | `core/src/main/scala/kafka/log/UnifiedLog.scala` | 4.2/5.2 日志读写（3.1 起由 kafka.log.Log 更名） |
| `DelayedProduce#tryComplete` / 构造体 | `core/src/main/scala/kafka/server/DelayedProduce.scala` | 4.4 REQUEST_TIMED_OUT 预设 |
| `DelayedFetch#tryComplete` / `#onComplete` | `core/src/main/scala/kafka/server/DelayedFetch.scala` | 5.3 完成条件 |
| `DelayedOperationPurgatory#tryCompleteElseWatch` / `ExpiredOperationReaper` | `server-common/src/main/java/org/apache/kafka/server/purgatory/DelayedOperationPurgatory.java` | 6.2 双重检查、512 分片、200ms reaper |
| `TimingWheel#add` / `#advanceClock` | `server-common/src/main/java/org/apache/kafka/server/util/timer/TimingWheel.java` | 6.3 层级分流 |
| `SystemTimer#add` / `#advanceClock` | `server-common/src/main/java/org/apache/kafka/server/util/timer/SystemTimer.java` | 6.4 bucket 级 DelayQueue |
| `FetchParams#hardMaxBytesLimit` | `server-common/src/main/java/org/apache/kafka/server/storage/log/FetchParams.java` | 5.4 requestVersion <= 2 |
| 默认值：`SocketServerConfigs` / `ServerConfigs` / `ReplicationConfigs` / `ServerLogConfigs` | `server/.../org/apache/kafka/network/SocketServerConfigs.java`、`server/.../config/ServerConfigs.java`、`server/.../config/ReplicationConfigs.java`、`server-common/.../config/ServerLogConfigs.java` | 3.5/4.6/6.2 参数表 |

---

## 附：一页速记

1. **数据抽象只有一个：分区日志**。append-only、offset 单调、读不删除；消费进度是 `__consumer_offsets` 里的一个数字；分区是并行与顺序的单位，全局有序只能单分区。
2. **请求抽象只有一条流水线**：Acceptor（每 listener 一个）→ Processor（默认 3，NIO，入队即 mute）→ RequestChannel（ArrayBlockingQueue，默认 500，满则 put 阻塞）→ KafkaRequestHandler（默认 8）→ KafkaApis。背压沿「队列满 → Processor 停读 → TCP 窗口归零 → 客户端阻塞」传导。
3. **Produce**：`handleProduceRequest → handleProduceAppend → appendRecords → Partition#appendRecordsToLeader → UnifiedLog#appendAsLeader`；acks=all 挂 DelayedProduce 等 HW，构造时预设 REQUEST_TIMED_OUT；ISR 不足分「写入前 NOT_ENOUGH_REPLICAS」与「等待中 NOT_ENOUGH_REPLICAS_AFTER_APPEND」。
4. **Fetch**：consumer 与 follower 同一入口；读上界由 isolation 决定（LEO / HW / LSO）；数据不够挂 DelayedFetch，`fetch.min.bytes` 攒批、`fetch.max.wait.ms` 兜底；minOneMessage 防大消息饿死（硬上限仅协议 v≤2）；出口走零拷贝。
5. **Purgatory = 事件索引（512 分片 Watchers）+ 超时索引（层级时间轮）**。tryCompleteElseWatch 双重检查防漏事件；时间轮 tick=1ms、wheelSize=20，插入删除 O(1)、跨层 O(m)；DelayQueue 装 bucket 不装任务，堆规模常数级；reaper 每 200ms advanceClock，到期任务单线程执行。
6. **排查先分解再动手**：TotalTimeMs = Queue + Local + Remote + ResponseQueue + ResponseSend；两个 IdlePercent 定位网络层还是 worker 层；PurgatorySize/ExpiresPerSec/UnderReplicatedPartitions 定位副本链路。
7. **版本口径**：4.0 起仅 KRaft；日志类 3.1 起叫 `kafka.log.UnifiedLog`（Scala，core）；Purgatory/时间轮 4.0 为 server-common Java 实现；生产者默认 acks=all + 幂等开启。
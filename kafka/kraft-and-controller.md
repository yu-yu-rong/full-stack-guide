# KRaft 模式与 Controller：Kafka 元数据管理演进

> 一句话概括：KRaft 把「ZooKeeper 存元数据 + 外挂 Controller 推送变更」改造成「一条 Raft 多数派复制的元数据日志 + 全员增量回放」——
> active controller 就是 Raft leader，broker 是不投票的 observer；任何元数据变更先写日志、多数派提交后才生效。
> 这是 Kafka 4.x 支撑百万分区、秒级 controller failover 与单一运维模型的地基。

预计阅读时间：大约 115 分钟

所属主题：[Kafka 常见面试题总结](summary.md)

版本基线：本文以 Apache Kafka 4.x（4.0~4.4，仅 KRaft 模式）为基线。源码锚点已对照 apache/kafka GitHub `4.0` 分支逐一核实（ZooKeeper 时代行为对照 `3.9` 分支，4.4 新增能力抽查 `4.4` 分支）；KIP 版本归属依据官方 KIP 页与 3.9.0 / 4.0.0 / 4.4.0 发布公告。关键时间线：KRaft 3.3 生产可用（KIP-500/833：500 是总体提案，833 标记生产可用）→ 3.4 引入 ZK 迁移桥接（KIP-866）→ 3.9 引入动态 controller quorum（KIP-853），是最后一个支持 ZK 的大版本 → 4.0（2025-03）彻底移除 ZK 模式与代码，并引入 Pre-Vote（KIP-996）→ 4.4（2026-10）支持 controller 注销（KIP-1312）与统一集群元数据 bootstrapping（KIP-1170）。

---

## 0. 阅读路线

| 读者 | 建议阅读 | 关注点 |
| --- | --- | --- |
| 初级 / 刚接触 Kafka | 1.1~1.2、2.1~2.3、第 8 章前 3 题 | ZK 原来存什么、KRaft 长什么样、最小配置怎么写 |
| 中级 / 日常开发 | 2.4~2.6、第 3 章、4.1 | 元数据写路径、增量回放、broker 注册/心跳/受控关闭的机制与源码 |
| 高级 / 准备面试 | 3.6、4.2~4.5、第 5 章、7.4~7.5、第 8 章 | 快照、Pre-Vote、failover 为什么快、两种 epoch、动态 quorum、排查 |
| 资深 / 做技术选型 | 1.4、5.3、第 6 章、7.1~7.3 | ZK 的结构性问题、迁移路径约束、合设/分离与 quorum 规模取舍 |

目录：

1. ZooKeeper 时代：外挂的「元数据大脑」
2. KRaft 架构：元数据即日志（KIP-500）
3. 元数据传播与 broker 生命周期
4. Controller 选举与稳定性
5. 动态 quorum（KIP-853）
6. ZK → KRaft 迁移与升级路径
7. 部署与运维边界
8. 高频追问集
9. 参考资料
- 附：一页速记

---

## 1. ZooKeeper 时代：外挂的「元数据大脑」

### 1.1 ZK 里到底存了什么

**结论**：ZK 时代的 Kafka 把「集群应该是什么样」全部放在 ZooKeeper 的 znode 树里，Kafka 自己只存消息数据。元数据的 store of record 是 ZK，不是 Kafka。

以下路径对照 `3.9` 分支 `core/src/main/scala/kafka/zk/ZkData.scala` 核实（4.0 已随 ZK 模式移除）：

| znode 路径 | 类型 | 存什么 | 谁写 / 谁读 |
| --- | --- | --- | --- |
| `/brokers/ids/{id}` | **临时节点** | broker 注册信息（listener、rack、版本） | broker 创建；session 过期自动消失，controller watch 它感知上下线 |
| `/brokers/topics/{topic}` | 持久节点 | topic 的分区副本分配 | controller 写；broker/工具读 |
| `/brokers/topics/{topic}/partitions/{p}/state` | 持久节点 | leader、ISR、leader_epoch、controller_epoch | controller 写（KIP-497 后）；broker 读 |
| `/config/{topics,clients,users,brokers}` | 持久节点 | 动态配置 | admin 工具/controller 写；全员 watch |
| `/controller` | **临时节点** | 当前 active controller 的 broker id | 竞选者抢注；谁创建成功谁当选 |
| `/controller_epoch` | 持久节点 | controller 纪元（每次换届 +1） | controller 写；用于 fencing 旧 controller |
| `/admin` | 持久节点 | delete_topics、reassign_partitions 等管理任务 | 工具写；controller 消费 |
| `/isr_change_notification` | 持久节点 | ISR 变更通知序号 | broker 写；controller watch |
| `/cluster/id` | 持久节点 | 集群 ID | 首个 broker 写 |
| `/latest_producer_id_block` | 持久节点 | producer id 块分配（幂等/事务用） | controller 写 |

两个值得注意的设计：

- **临时节点 = 租约**。broker 与 ZK 的 session 一断，`/brokers/ids/{id}` 自动消失，controller 的 watch 被触发，进而把该 broker 上的 leader 迁走。这是 ZK 时代「broker 存活检测」的全部机制。
- **watch 是一次性的**。ZK 的 watch 触发一次后就失效，需要重新注册；KIP-500 明确指出「the number of watches is limited for performance reasons」，controller 无法把 ZK 当成一条可回放的变更日志来跟随。

### 1.2 Controller 的职责与选举

**结论**：ZK 时代的 controller 是一个「抢到 `/controller` 临时节点的普通 broker」，它承担全集群唯一的元数据写入与分区调度职责。

职责清单（`3.9` 分支 `kafka/controller/KafkaController.scala`）：

| 职责 | 触发来源 | 动作 |
| --- | --- | --- |
| 分区 leader 选举 | broker 上下线、受控关闭、preferred 再平衡 | 从 ISR 选新 leader，写分区 state，下发 `LeaderAndIsrRequest` |
| ISR 变更受理 | broker 的 `AlterIsrRequest`（KIP-497，2.7 起） | 校验后写 ZK 分区 state |
| topic 创建/删除 | admin 请求、`/admin/delete_topics` | 写 `/brokers/topics`，下发副本创建/删除指令 |
| 分区重分配 | `/admin/reassign_partitions` | 驱动副本迁移状态机 |
| broker 上下线 | watch `/brokers/ids` | 注册/摘除 broker，触发 leader 迁移 |
| 元数据广播 | 上述任何变更 | 向相关 broker 推送 `UpdateMetadataRequest` |

选举机制：所有 broker 启动时尝试创建 `/controller` 临时节点，成功者成为 active controller，并在 `/controller_epoch` 上递增纪元；失败者 watch 该节点，等它消失（原 controller 的 ZK session 过期）再抢。

**边界/代价**：controller 是「单点写入 + 全量推送」模型。它挂了不影响已有分区的数据面读写，但一切元数据操作（建 topic、ISR 收缩、leader 迁移）停摆，直到新 controller 选出并**从 ZK 全量加载完状态**。

### 1.3 推送式传播：变更如何到达 broker

```mermaid
flowchart LR
    ZK["ZooKeeper<br/>store of record"] -- "watch / 读" --> C["Controller<br/>（某个 broker）"]
    C -- "LeaderAndIsrRequest<br/>（逐分区 leader/ISR）" --> B1["broker 1"]
    C -- "UpdateMetadataRequest<br/>（全集群路由快照）" --> B2["broker 2"]
    C -- "StopReplicaRequest<br/>（删副本）" --> B3["broker 3"]
    B1 -- "AlterIsrRequest" --> C
    C -- "写回" --> ZK
```

**机制**：controller 把变更「推」给 broker，每个请求携带 controller epoch 供 broker fencing 旧 controller。KIP-500 对这条路径的批评原文是：

> "When the controller pushes out state change notifications (such as LeaderAndIsrRequest) to other brokers in the cluster, it is possible for brokers to get some of the changes, but not all. Although the controller retries several times, it eventually give up. This can leave brokers in a divergent state."

**边界/代价**：推送没有「日志位点」语义——broker 无法说「我收到了第 N 号变更，请给我 N+1 之后的」，controller 也无法确认全员收敛。重试若干次后放弃，集群就处于分歧状态，只能靠后续全量 `UpdateMetadataRequest` 兜底。

**实践/追问**：面试常问「ZK 时代 ISR 变更怎么走」。注意版本分界：2.7 之前 leader broker **直接写 ZK** 分区 state（带 controller_epoch 条件校验）并写 `/isr_change_notification`；KIP-497（2.7）之后改为 `AlterIsrRequest` 发给 controller，由 controller 统一写 ZK——这已经是在向「单一写入者」靠拢，KRaft 只是把这条路走到底。

### 1.4 四个结构性问题（KIP-500 的动机）

**结论**：ZK 的问题不是「慢」这么简单，而是架构性的。KIP-500 原文逐条给出：

| 问题 | KIP-500 原文证据 | 工程后果 |
| --- | --- | --- |
| ① 元数据双写不一致 | "although ZooKeeper is the store of record, the state in ZooKeeper often doesn't match the state that is held in memory in the controller" | controller 内存与 ZK 两套状态，没有通用机制让 controller 跟随 ZK 事件日志 |
| ② failover 全量加载 | "The controller ... loads its state from the ZooKeeper quorum after it is elected" | 分区越多加载越慢，failover 期间元数据操作不可用；对比 KRaft："controller failover will not require a lengthy reloading period" |
| ③ 分区规模瓶颈 | "This will let us support more partitions with less CPU consumption" | 每次变更都要 ZK 往返 + 逐 broker 推送，watch 风暴与推送扇出随分区数线性放大 |
| ④ 运维与安全模型复杂 | "system administrators need to learn how to manage and deploy two separate distributed systems"；"it is also necessary to configure security in the separate, external ZooKeeper system" | 两套部署、两套监控、两套 SASL/ACL；只给 Kafka 配了安全不等于集群安全 |

**边界/代价**：这些问题互相强化——为了缓解 ② 不敢让分区太多，为了缓解 ③ 又引入更多 watch 与推送，进一步加重 ①。修修补补（KIP-497 收拢 ISR 写入、KIP-590 重定向 ZK 变更协议）都是在旧地基上加固。

**实践/追问**：「为什么不直接优化 ZK？」——ZK 的 ZAB 协议为「少量节点、强一致 KV」设计，元数据日志化需要的是「高吞吐 append + 增量订阅 + 快照」，这正是 Kafka 日志本身擅长的。KIP-500 的答案是：**用 Kafka 自己的日志替换 ZK**，而不是给 ZK 扩容。

---

## 2. KRaft 架构：元数据即日志（KIP-500）

### 2.1 总体架构

**结论**：KRaft = 一组 controller 节点用 Raft 复制一条内部 topic `__cluster_metadata` 的日志；Raft leader 即 active controller；broker 作为 observer 用 Fetch 增量拉取元数据。KIP-500 原文：

> "The controller nodes comprise a Raft quorum which manages the metadata log. ... The leader of the metadata log is called the active controller."
> "Just like ZooKeeper, Raft requires a majority of nodes to be running in order to continue running. Therefore, a three-node controller cluster can survive one failure."

```mermaid
flowchart TB
    subgraph CQ["Controller Quorum（voters，通常 3 或 5 节点）"]
        C1["controller 1<br/>KafkaRaftClient = leader<br/>QuorumController = active"]
        C2["controller 2<br/>KafkaRaftClient = follower<br/>QuorumController = standby"]
        C3["controller 3<br/>KafkaRaftClient = follower<br/>QuorumController = standby"]
        C2 -- "Fetch 拉取复制" --> C1
        C3 -- "Fetch 拉取复制" --> C1
    end
    B1["broker 101<br/>observer + MetadataLoader"] -- "Fetch 增量元数据" --> C1
    B2["broker 102<br/>observer + MetadataLoader"] -- "Fetch 增量元数据" --> C1
    B1 -- "注册 / BrokerHeartbeat / AlterPartition" --> C1
    P["producer / consumer / admin"] -- "Metadata / 管理请求" --> B1
```

与 ZK 时代的本质差异：**元数据只有一份权威副本（日志），所有节点（含 active controller 自己）都通过回放日志得到内存状态**。不存在「controller 内存一套、ZK 一套」的双写问题。

### 2.2 `__cluster_metadata`：单分区元数据日志

**结论**：元数据日志是一个真实的 Kafka topic——`__cluster_metadata`，固定单分区，记录格式与普通消息相同（record batch），但 cleanup policy 是专用的 `snapshot`。

源码锚点：`clients/src/main/java/org/apache/kafka/common/internals/Topic.java`（4.0 分支，L30~32）：

```java
public static final String CLUSTER_METADATA_TOPIC_NAME = "__cluster_metadata";
public static final TopicPartition CLUSTER_METADATA_TOPIC_PARTITION = new TopicPartition(
    CLUSTER_METADATA_TOPIC_NAME, ...);
```

日志里的记录是强类型元数据事件（`org.apache.kafka.common.metadata` 包），本次核实到的常用类型：

| 记录类型 | 含义 | 核实锚点 |
| --- | --- | --- |
| `RegisterBrokerRecord` | broker 注册（listener、rack、fenced 状态、brokerEpoch） | `BrokerHeartbeatManager` javadoc 引用 |
| `BrokerRegistrationChangeRecord` | broker fence/unfence 等注册信息变更 | `ReplicationControlManager`（L1464 注释） |
| `TopicRecord` / `RemoveTopicRecord` | topic 创建 / 删除 | `ReplicationControlManager` L839 / L1028 |
| `PartitionRecord` | 分区初始副本分配 | `ReplicationControlManager` import L74 |
| `PartitionChangeRecord` | ISR / leader / 副本变更 | `ReplicationControlManager#alterPartition`、`#replay` |
| `ConfigRecord` | 动态配置变更 | `ConfigurationControlManager` L316/466/476 |
| `VotersRecord` / `KRaftVersionRecord` | 动态 quorum 成员 / kraft.version | KIP-853 |
| `BeginTransactionRecord` / `AbortTransactionRecord` | 元数据事务（KIP-868，3.6） | `OffsetControlManager#replay` |
| `ZkMigrationStateRecord` | ZK 迁移状态 | KIP-866 |

**机制**：为什么单分区？元数据需要**全局全序**——topic 创建、分区变更、配置修改之间有因果依赖，单分区天然保证顺序，且只有一个写入者（active controller），不需要跨分区协调。写入吞吐靠批量（见 2.5）而不是分区数。

**边界/代价**：单分区意味着元数据写入吞吐有上限，且所有 controller/broker 都要回放同一条流。KIP-630 进一步规定它不能用 `delete`/`compact`：delete 会让各副本无法重建一致视图，compact 的 tombstone GC 会让不同副本的日志产生分歧（KIP-630 原文），所以引入 `snapshot` 策略 + 快照后截断日志前缀（见 3.6）。对该 topic 的 `DeleteRecords` 请求会被拒绝（`POLICY_VIOLATION`）。

### 2.3 角色与配置：静态 voters 与动态 bootstrap

**结论**：`process.roles` 决定进程是 broker、controller 还是合设；quorum 成员发现有两套配置——静态 `controller.quorum.voters` 与动态 `controller.quorum.bootstrap.servers`（KIP-853，3.9 起）。

配置项与默认值（`raft/.../QuorumConfig.java`，4.0 分支核实）：

| 配置 | 默认值 | 语义 |
| --- | --- | --- |
| `controller.quorum.voters` | 空 | 静态 voter 表，`{id}@{host}:{port}` 列表 |
| `controller.quorum.bootstrap.servers` | 空 | 动态 quorum 的 leader 发现入口，`{host}:{port}` 列表 |
| `controller.quorum.fetch.timeout.ms` | 2000 | follower 多久没成功 fetch 就发起选举；**leader 多久没收到多数派 fetch 就退位**（check quorum） |
| `controller.quorum.election.timeout.ms` | 1000 | 选举超时 |
| `controller.quorum.election.backoff.max.ms` | 1000 | 选举失败的二进制指数退避上限 |
| `controller.quorum.append.linger.ms` | 25 | leader 攒批写入的等待时间 |
| `controller.quorum.request.timeout.ms` | 2000 | quorum 内部请求超时 |

最小合设示例（开发/单机，`server.properties`）：

```properties
process.roles=broker,controller
node.id=1
controller.quorum.voters=1@localhost:9093
listeners=PLAINTEXT://:9092,CONTROLLER://:9093
inter.broker.listener.name=PLAINTEXT
advertised.listeners=PLAINTEXT://localhost:9092
controller.listener.names=CONTROLLER
listener.security.protocol.map=CONTROLLER:PLAINTEXT,PLAINTEXT:PLAINTEXT
log.dirs=/tmp/kraft-combined-logs
```

生产分离部署（3 controller + N broker，静态 quorum）：

```properties
# controller 节点（node.id 分别为 1/2/3）
process.roles=controller
node.id=1
controller.quorum.voters=1@ctrl1:9093,2@ctrl2:9093,3@ctrl3:9093
listeners=CONTROLLER://:9093
controller.listener.names=CONTROLLER
listener.security.protocol.map=CONTROLLER:PLAINTEXT
metadata.log.dir=/data/kraft-metadata

# broker 节点（node.id 与 controller 不重叠，如 101）
process.roles=broker
node.id=101
controller.quorum.voters=1@ctrl1:9093,2@ctrl2:9093,3@ctrl3:9093
controller.listener.names=CONTROLLER
inter.broker.listener.name=PLAINTEXT
listeners=PLAINTEXT://:9092
advertised.listeners=PLAINTEXT://broker101:9092
listener.security.protocol.map=CONTROLLER:PLAINTEXT,PLAINTEXT:PLAINTEXT
log.dirs=/data/kafka-logs
```

动态 quorum（4.x 推荐）则把两边的 `controller.quorum.voters` 换成 `controller.quorum.bootstrap.servers=ctrl1:9093,ctrl2:9093,ctrl3:9093`，成员表由日志中的 `VotersRecord` 维护（见第 5 章）。格式化存储：

```bash
KAFKA_CLUSTER_ID=$(bin/kafka-storage.sh random-uuid)
bin/kafka-storage.sh format -t $KAFKA_CLUSTER_ID -c config/controller.properties
bin/kafka-storage.sh format -t $KAFKA_CLUSTER_ID -c config/broker.properties
```

**边界/代价**：静态 voters 写死在每个进程的配置里，换一台 controller 要滚动改全员配置并重启；动态 quorum 把成员表搬进日志，代价是引入 `kraft.version` 特性升级与一系列安全约束（5.3）。`node.id` 全集群唯一，controller 与 broker 共用一个编号空间。

### 2.4 KafkaRaftClient：Kafka 味儿的 Raft

**结论**：KRaft 的共识层不是教科书 Raft 的照搬——**复制是拉模式（Fetch）而不是推模式（AppendEntries）**，并复用 Kafka 日志的截断 reconciliation。类注释原文（`raft/.../KafkaRaftClient.java`）：

> "This class implements a Kafkaesque version of the Raft protocol. Leader election is more or less pure Raft, but replication is driven by replica fetching and we use Kafka's log reconciliation protocol to truncate the log to a common point following each leader election."
> "Like Zookeeper, this protocol distinguishes between voters and observers."

与标准 Raft 的差异速查：

| 维度 | 标准 Raft | KRaft（KafkaRaftClient） |
| --- | --- | --- |
| 日志复制 | leader 推 AppendEntries | follower/observer 发 **Fetch** 拉取 |
| 新 leader 宣告 | 靠下一次 AppendEntries 心跳 | 专用 **BeginQuorumEpochRequest**（拉模式下 follower 不主动收包，必须显式告知） |
| 日志分歧处理 | AppendEntries 一致性检查逐步回退 | Fetch 携带 LastFetchedEpoch，leader 返回分歧点，follower 截断到公共前缀 |
| 成员角色 | voter / learner | **voter**（controller）/ **observer**（broker，不投票、不计入多数派） |
| 优雅退位 | 无标准机制 | **EndQuorumEpochRequest**（resign，触发剩余 voter 立即选举） |
| 落后太多 | 安装快照（InstallSnapshot） | **FetchSnapshot** 拉取 KIP-630 快照（见 3.6） |

BeginQuorumEpoch 的必要性，源码注释解释得很直白：

> "This is not needed in usual Raft because the leader can use an empty data push to achieve the same purpose. The Kafka Raft implementation, however, is driven by fetch requests from followers, so there must be a way to find the new leader after an election has completed."

**机制**：leader 只要求 **voter** 的 fetch offset 推进高水位（多数派落盘即提交）；observer 拉到哪不影响提交。这正是「broker 宕机不会拖慢元数据写入」的原因。

**边界/代价**：拉模式下 leader 无法主动感知 follower 存活，需要 check quorum 反向兜底——`controller.quorum.fetch.timeout.ms` 的文档原文同时定义了两侧语义：follower 超时发起选举，leader「without receiving valid fetch or fetchSnapshot request from a majority of the quorum before resigning」。一个参数，两种保护。

**实践/追问**：observer（broker）如何找到 leader？KIP-853 明确：leader 不给 observer 发 BeginQuorumEpoch，observer 靠 `controller.quorum.bootstrap.servers`（未配置则回退 voters 的 endpoint）发现 leader。所以 bootstrap 列表里**至少要有一个活着的 voter**，否则 broker 永远找不到 controller。

### 2.5 QuorumController：单线程事件队列 + 先写日志后生效

**结论**：active controller 的业务层是 `QuorumController`——**单线程事件队列串行处理所有元数据操作**，对外暴露异步 future API，future 在记录持久化到元数据日志（多数派提交）后才完成。类注释原文：

> "The QuorumController is single-threaded. A single event handler thread performs most operations. This avoids the need for complex locking."
> "The future associated with each operation will not be completed until the results of the operation have been made durable to the metadata log."

写路径（`QuorumController.ControllerWriteEvent#run` + `QuorumController#appendRecords`，4.0 分支核实）：

```mermaid
sequenceDiagram
    participant A as Admin / broker 请求
    participant Q as QuorumController（事件队列线程）
    participant R as KafkaRaftClient（leader）
    participant V as 其余 voters
    participant L as 各节点 MetadataLoader
    A->>Q: CreateTopics / AlterPartition / ...
    Q->>Q: execute() 生成 records（内存 timeline 上先 replay）
    Q->>R: prepareAppend(controllerEpoch, records) + 调度 append
    R->>V: 响应 Fetch，复制 records
    V-->>R: fetch offset 推进 → 多数派落盘
    R->>R: 推进 high-watermark（提交）
    R->>L: handleCommit(batch)
    L->>L: delta.apply → 新 MetadataImage → publishers 回调
    L->>Q: 提交回调，完成请求 future
```

两个关键源码细节：

**① 先 replay 到内存，再交给 Raft**（`ControllerWriteEvent#run` 内注释原文）：

```java
// Start by trying to apply the record to our in-memory state. This should always
// succeed; if it does not, that's a fatal error. It is important to do this before
// scheduling the record for Raft replication.
int recordIndex = 0;
long lastOffset = raftClient.prepareAppend(controllerEpoch, records);
```

这保证「写不出自己回放不了的记录」——内存状态与日志永远同构，错误在 append 前就暴露为 fatal fault，而不是污染日志。

**② 原子批次有上限，非原子批次自动拆分**（`QuorumController#appendRecords`）：

```java
if (result.isAtomic()) {
    // If the result must be written out atomically, check that it is not too large.
    if (records.size() > maxRecordsPerBatch) {
        throw new IllegalStateException("Attempted to atomically commit " +
            records.size() + " records, but maxRecordsPerBatch is " + maxRecordsPerBatch);
    }
    long offset = appender.apply(records);
```

需要「全有或全无」的操作（如 KIP-868 元数据事务，`BeginTransactionRecord`/`AbortTransactionRecord` 包裹）走原子批次；大批量操作（如删 topic 连带上万分区记录）拆成多个批次。配合 `controller.quorum.append.linger.ms=25` 攒批，元数据写入是「小批量、高频、顺序 append」，而不是逐条 ZK 往返。

**边界/代价**：单线程意味着一个慢操作会阻塞整个事件队列（监控 `EventQueueTimeMs`，见 7.4）；空闲时 active controller 仍会按 `metadata.max.idle.interval.ms`（默认 500ms，`KRaftConfigs`）周期写入空操作记录推进时间戳，保证日志时间语义与快照/保留策略正常工作。

### 2.6 小结：KRaft 换掉了什么

| 维度 | ZK 时代 | KRaft |
| --- | --- | --- |
| 权威存储 | ZK znode 树 | `__cluster_metadata` 日志（+快照） |
| 写入者 | controller（内存）+ ZK 双写 | 仅 active controller append 日志 |
| 传播 | controller 推送请求，可能部分失败 | 全员 Fetch 增量，位点可追 |
| 存活检测 | ZK 临时节点 + session | BrokerHeartbeatRequest（见 3.3） |
| controller 选举 | 抢 `/controller` 临时节点 | Raft 选举（见第 4 章） |
| failover | 全量读 ZK | standby 内存已热，claim 即激活 |
| 运维对象 | Kafka + ZK 两套 | 只有 Kafka |

---

## 3. 元数据传播与 broker 生命周期

### 3.1 MetadataLoader：从 Raft 提交到 delta/image

**结论**：每个 controller 和 broker 进程里都有一个 `MetadataLoader`，它是 `RaftClient.Listener`，把已提交的日志批次打包成 **MetadataDelta（增量）+ MetadataImage（全量内存视图）**，再按安装顺序回调一组 `MetadataPublisher`。类注释原文（`metadata/.../image/loader/MetadataLoader.java`）：

> "The MetadataLoader follows changes provided by a RaftClient, and packages them into metadata deltas and images that can be consumed by publishers."
> "The Loader maintains its own thread, which is used to make all callbacks into publishers. If a publisher A is installed before B, A will receive all callbacks before B."

**机制**（`MetadataLoader#handleCommit`，4.0 分支核实）：

```java
eventQueue.append(() -> {
    try (reader) {
        while (reader.hasNext()) {
            Batch<ApiMessageAndVersion> batch = reader.next();
            long elapsedNs = batchLoader.loadBatch(batch, currentLeaderAndEpoch);
            metrics.updateBatchSize(batch.records().size());
            metrics.updateBatchProcessingTimeNs(elapsedNs);
        }
        batchLoader.maybeFlushBatches(currentLeaderAndEpoch, true);
    } catch (Throwable e) { ... }
});
```

`MetadataBatchLoader` 累积批次、构造 delta，回调 `maybePublishMetadata(delta, image, manifest)`。发布前有一道**追赶闸门**（`stillNeedToCatchUp`）：高水位未知、或本地已应用 offset 落后于高水位、或还没见过任何记录时，一律不发布——保证 publisher 看到的永远是「已提交且连续」的状态。

三个容易忽略的设计：

1. **快照也伪装成 delta**。`handleLoadSnapshot` 以当前 image 为基构造 delta，回放快照内容后 `delta.apply(...)`，publisher 无需区分「来自日志」还是「来自快照」，只通过 manifest 类型（`LogDeltaManifest` / `SnapshotManifest`）感知。
2. **新装 publisher 收到全量 catch-up delta**。用 `ImageReWriter` 把整个 image 重写成 delta（以 `MetadataImage.EMPTY` 为基），等价于一次全量快照推送，之后才转入增量流。
3. **leader 变更单独通知**。`handleLeaderChange` 按序调用每个 publisher 的 `onControllerChange`，并更新 `CurrentControllerId` 指标。

**边界/代价**：loader 线程是单线程，publisher 回调里做重活会拖慢整个进程的元数据应用（表现为本节点元数据 lag）。publisher 被明确禁止修改传入的数据结构（"Publishers should not modify any data structures passed to them"）——image 是不可变共享视图。

### 3.2 MetadataPublisher：插件化的元数据消费者

**结论**：「拿到新元数据后干什么」被抽象成 `MetadataPublisher` 接口，controller 与 broker 各自装配不同的 publisher 列表。接口全文（`metadata/.../image/publisher/MetadataPublisher.java`，4.0 分支）：

```java
public interface MetadataPublisher extends AutoCloseable {
    String name();

    default void onControllerChange(LeaderAndEpoch newLeaderAndEpoch) { }

    void onMetadataUpdate(
            MetadataDelta delta,
            MetadataImage newImage,
            LoaderManifest manifest
    );

    default void close() throws Exception { }
}
```

controller 侧的装配顺序（`ControllerServer.scala`，4.0 分支核实，顺序即回调顺序）：

| # | publisher | 职责 |
| --- | --- | --- |
| 1 | `KRaftMetadataCachePublisher` | 更新 controller 的元数据缓存（应答 Metadata 请求） |
| 2 | `FeaturesPublisher` | 应用特性版本（metadata.version 等） |
| 3 | `ControllerRegistrationsPublisher` | controller 注册信息（KIP-919） |
| 4 | `ControllerRegistrationManager` | 本 controller 的注册生命周期 |
| 5 | `DynamicConfigPublisher`（仅 BROKER 类型） | 动态 broker 配置（quota 等） |
| 6 | `DynamicClientQuotaPublisher` / 7 `DynamicTopicClusterQuotaPublisher` | 客户端/topic 配额 |
| 8 | `ScramPublisher` / 9 `DelegationTokenPublisher` | SCRAM 凭据 / 委托令牌 |
| 10 | `ControllerMetadataMetricsPublisher` | 控制器指标 |
| 11 | `AclPublisher` | StandardAuthorizer 的 ACL |

broker 侧的核心是 `BrokerMetadataPublisher`（`core/.../server/metadata/BrokerMetadataPublisher.scala`，4.0 分支 L64）：把 delta 翻译成对 `ReplicaManager`（副本增删、leader 切换）、`GroupCoordinator`（`onPartitionsDeleted`、coordinator 选举/卸任）、动态配置、配额、SCRAM/令牌等的本地操作。

**机制**：一个值得注意的 4.0 事实——**ZK 时代的 `StopReplicaRequest` 已不存在**（4.0 分支 `clients/.../requests/StopReplicaRequest.java` 返回 404，`ReplicaManager` 中亦无引用）。KRaft 下删除副本不再靠 controller 发 RPC 命令，而是 broker 回放 `RemoveTopicRecord`/分区变更 delta 后自行停止并删除副本。控制流从「命令」变成了「状态收敛」。

**实践/追问**：`ControllerServer` 必须等所有 publisher 安装完成（`installPublishers`）才 `enableRequestProcessing` 开放端口——否则 ACL 还没加载就放请求进来会误判权限。这是「元数据先行」原则在启动路径上的体现。

### 3.3 broker 注册与心跳：取代 ZK 临时节点

**结论**：KRaft 用「注册 + 周期心跳」取代 ZK 临时节点。broker 启动先发 `BrokerRegistrationRequest` 拿到 **brokerEpoch**，之后每 `broker.heartbeat.interval.ms`（默认 2000ms）发一次 `BrokerHeartbeatRequest`；controller 侧超过 `broker.session.timeout.ms`（默认 9000ms）没收到心跳就 fence 该 broker。（默认值核实：`server/.../config/KRaftConfigs.java` L44~50。）

broker 侧发送逻辑（`BrokerLifecycleManager#sendBrokerHeartbeat`，4.0 分支核实）：

```scala
val metadataOffset = _highestMetadataOffsetProvider()
val data = new BrokerHeartbeatRequestData().
  setBrokerEpoch(_brokerEpoch).
  setBrokerId(nodeId).
  setCurrentMetadataOffset(metadataOffset).
  setWantFence(!readyToUnfence).
  setWantShutDown(_state == BrokerState.PENDING_CONTROLLED_SHUTDOWN).
  setOfflineLogDirs(offlineDirs.keys.toSeq.asJava)
```

心跳不只是「我还活着」，它同时携带三类信息：

| 字段 | 作用 |
| --- | --- |
| `brokerEpoch` | fencing 僵尸 broker：进程重启后重新注册拿到新 epoch，旧 epoch 的心跳/请求被拒绝 |
| `currentMetadataOffset` | 本 broker 已应用的元数据位点，controller 据此判断它是否追平（unfence 闸门、受控关闭闸门都依赖它） |
| `wantFence` / `wantShutDown` / `offlineLogDirs` | broker 主动声明意图：还没准备好服务 / 想受控关闭 / 哪些日志目录离线 |

注册请求还带 `incarnationId`（每次进程启动生成的 UUID）与 `previousBrokerEpoch`，让 controller 区分「同一 broker 的新进程」与「网络分区回来的旧进程」。

controller 侧处理（`QuorumController#processBrokerHeartbeat`）有个精妙的分层：

```java
// We start by updating the broker heartbeat in a lockless data structure.
// We do this first so that if the main controller thread is backlogged, the
// last contact time update still gets through.
if (!clusterControl.trackBrokerHeartbeat(request.brokerId(), request.brokerEpoch())) {
    throw ControllerExceptions.newWrongControllerException(latestController());
}
```

**先在无锁结构里刷新「最后联系时间」，再进事件队列做状态决策**——即使 controller 事件队列积压，存活检测也不会误判。

**边界/代价**：心跳是**软状态，不写元数据日志**。`BrokerHeartbeatManager` 类注释原文：

> "This design minimizes the size of the metadata partition by excluding heartbeats from it. However, it does mean that after a controller failover, we may take some extra time to fence brokers, since the new active controller does not know when the last heartbeats were received from each."

这是有意的取舍：2000 个 broker × 每 2s 一次心跳若入日志，元数据日志会被心跳淹没；代价是 failover 后心跳计时从零开始，fence 判定最多延迟一个 session timeout。

### 3.4 fencing 状态机：broker 什么时候能服务

**结论**：controller 用 `BrokerHeartbeatManager#calculateNextBrokerState` 维护每个 broker 的控制状态，fence/unfence 的判定是**确定性的状态机**，核心闸门是「元数据追平」。

状态集合（`BrokerControlState`）：`FENCED` / `UNFENCED` / `CONTROLLED_SHUTDOWN`，以及心跳响应里的 `SHUTDOWN_NOW` 指令。迁移规则（4.0 分支源码逐条核实）：

| 当前状态 | 心跳条件 | 下一状态 | 源码依据 |
| --- | --- | --- | --- |
| FENCED | `wantShutDown` | SHUTDOWN_NOW | 被 fence 的 broker 请求关闭立即批准 |
| FENCED | `!wantFence` 且 `currentMetadataOffset >= registerBrokerRecordOffset` | UNFENCED | **必须追平自己的 RegisterBrokerRecord 所在 offset** |
| FENCED | `!wantFence` 但未追平 | FENCED | 继续等 |
| UNFENCED | `wantFence` | FENCED（或 SHUTDOWN_NOW） | broker 主动要求隔离 |
| UNFENCED | `wantShutDown` 且仍持有 leader | CONTROLLED_SHUTDOWN | 进入受控关闭 |
| UNFENCED | `wantShutDown` 且无 leader | SHUTDOWN_NOW | 没什么可迁的，直接关 |
| CONTROLLED_SHUTDOWN | 仍有 leader 待迁 | CONTROLLED_SHUTDOWN | controller 继续迁 leader |
| CONTROLLED_SHUTDOWN | 无 leader 且 `controlledShutdownOffset <= lowestActiveOffset` | SHUTDOWN_NOW | 所有存活 broker 都已看到关闭意图 |

unfence 闸门的源码原文：

```java
if (request.currentMetadataOffset() >= registerBrokerRecordOffset) {
    log.info("The request from broker {} to unfence has been granted " +
            "because it has caught up with the offset of its register " +
            "broker record {}.", brokerId, registerBrokerRecordOffset);
    return new BrokerControlStates(currentState, UNFENCED);
}
```

**机制**：为什么要求追平 RegisterBrokerRecord？因为这条记录里写着该 broker 的 listener、rack、fenced=false 等注册信息——broker 必须先「看到自己被注册」，才能以正确身份服务；否则它可能拿着过期的集群视图接客户端请求。fence 状态变更本身会写成 `BrokerRegistrationChangeRecord` 入日志，全员回放后把该 broker 从客户端元数据中摘除/恢复。

broker 侧对应的状态机（`BrokerLifecycleManager`，4.0 分支核实）：

```mermaid
stateDiagram-v2
    [*] --> STARTING: 启动，发 BrokerRegistration
    STARTING --> RECOVERY: 心跳响应 isCaughtUp=true
    RECOVERY --> RUNNING: 心跳响应 isFenced=false
    RUNNING --> PENDING_CONTROLLED_SHUTDOWN: beginControlledShutdown()
    PENDING_CONTROLLED_SHUTDOWN --> SHUTTING_DOWN: 心跳响应 shouldShutDown=true
    RUNNING --> SHUTTING_DOWN: 直接关闭 / 故障
```

STARTING 阶段心跳以 10ms 间隔快发（尽快追平），正常后回到 2000ms。注册超时（`initialRegistrationTimeoutMs`）内注册不上，broker 直接自杀退出——宁可不起，不可带错身份起。

**实践/追问**：「broker 重启后为什么短暂不可用？」——它必须走完 注册 → 追元数据 → unfence 三步，期间 `wantFence=true`，controller 不会把 leader 选给它，客户端元数据里也没有它。这是 KRaft 用「启动延迟」换「状态一致性」的显式代价。

### 3.5 受控关闭（controlled shutdown）

**结论**：KRaft 的受控关闭完全走心跳通道，不再需要 ZK 时代的专用 RPC 往返。

流程（两侧源码均已核实）：

1. broker 收到关闭信号 → `beginControlledShutdown()`：仅 RUNNING 状态进入 `PENDING_CONTROLLED_SHUTDOWN`，并立即发心跳（`wantShutDown=true`）；
2. controller 见其仍持有 leader → 置 `CONTROLLED_SHUTDOWN`，记录 `controlledShutdownOffset`，开始把 leader 迁走（写 `PartitionChangeRecord`）；
3. broker 后续心跳收到 `shouldShutDown=false` 就继续等（首次响应后 50ms 快发一次）；
4. 当该 broker 无 leader、且 `controlledShutdownOffset <= lowestActiveOffset()`（所有存活 broker 的元数据位点都已越过关闭记录）→ controller 回 `shouldShutDown=true`；
5. broker `beginShutdown()`，进入 SHUTTING_DOWN。

**边界/代价**：第 4 步的「全员追平」条件意味着——如果集群里有一个元数据严重落后的 broker，受控关闭会被它拖住。另外源码明确：**被 fence 的 broker 会丢失受控关闭状态**（`touch()` 中 `controlledShutdownOffset = -1`），下次心跳直接 SHUTDOWN_NOW——隔离优先于优雅。

### 3.6 元数据日志快照（KIP-630）与两种「快照」

**结论**：元数据日志不能无限增长，KIP-630 引入快照：把某个 offset 之前的完整元数据状态写成 `.checkpoint` 文件，然后截断日志前缀。落后太多的节点直接拉快照而不是回放全量日志。

**生成触发**（`SnapshotGenerator`，`metadata/.../image/publisher/SnapshotGenerator.java`，4.0 分支核实）——它本身就是一个 `MetadataPublisher`，在每次增量发布时累计字节数：

```java
void publishLogDelta(MetadataDelta delta, MetadataImage newImage, LogDeltaManifest manifest) {
    bytesSinceLastSnapshot += manifest.numBytes();
    if (bytesSinceLastSnapshot >= maxBytesSinceLastSnapshot) {
        if (eventQueue.isEmpty()) {
            maybeScheduleEmit("we have replayed at least " + maxBytesSinceLastSnapshot + ...);
```

阈值由 `SharedServer` 从配置注入（`KRaftConfigs`，4.0 分支核实）：

| 配置 | 默认值 | 语义 |
| --- | --- | --- |
| `metadata.log.max.record.bytes.between.snapshots` | 20 MB（20×1024×1024） | 距上个快照新增日志字节达到即触发 |
| `metadata.log.max.snapshot.interval.ms` | 1 小时 | 有未入快照的已提交记录时，按时间兜底触发；0 禁用 |

注意：KIP-630 提案里还写过 `metadata.snapshot.min.changed_records.ratio`（脏记录比例），**4.0 实际实现采用的是「字节 + 时间」双阈值**（以 `KRaftConfigs` 为准）。读 KIP 与读代码出现口径差异时，以代码为准。

**存储与命名**（KIP-630 原文）：快照放在 `__cluster_metadata-0/` 目录下，命名 `<20位endOffset>-<20位epoch>.checkpoint`，例如 `00000000000005120793-00000000000000000002.checkpoint`；内容仍是 record batch 格式，首尾分别是 `SnapshotHeaderRecord` 与 `SnapshotFooterRecord` 控制批次。下载中的临时文件带 `.part` 后缀，CRC 校验通过后原子改名。

**落后节点如何追**（KIP-630 + `KafkaRaftClient#handleFetchRequest`/`#handleFetchSnapshotRequest` 核实）：

```mermaid
sequenceDiagram
    participant F as 落后 follower/observer
    participant L as leader
    F->>L: Fetch(offset < leader LogStartOffset)
    L-->>F: FetchResponse 携带 SnapshotId（而非日志）
    F->>L: FetchSnapshot(snapshotId, position) 分块拉取
    L-->>F: UnalignedRecords（快照字节流）
    F->>F: 写入 .checkpoint.part → CRC 校验 → 原子改名
    F->>F: LogStartOffset/LEO/LastFetchedEpoch 对齐到快照
    F->>L: 恢复 Fetch，从快照 endOffset 继续增量
```

**日志截断**：leader 的 LogStartOffset 可以推进到快照 endOffset，条件是「所有活副本都已复制到该 offset」或「该 offset 已等待超过 `metadata.start.offset.lag.time.max.ms`」（KIP-630 给出默认 7 天）。删除快照等价于推进 LogStartOffset——这就是 `cleanup.policy=snapshot` 的全部含义。

**高级辨析：两种快照不要混**。KRaft 里「快照」一词指两个不同层的东西：

| | 日志快照（KIP-630） | 内存快照（timeline/SnapshotRegistry） |
| --- | --- | --- |
| 是什么 | 磁盘 `.checkpoint` 文件 | 内存数据结构的 MVCC 版本点 |
| 谁管理 | `SnapshotGenerator`/`SnapshotEmitter` → `KafkaRaftClient#createSnapshot` | `OffsetControlManager` + `SnapshotRegistry` |
| 用途 | 截断日志、落后节点追赶 | 事务回滚（`AbortTransactionRecord` revert）、失活时回退到 lastStableOffset |
| 触发 | 字节/时间阈值 | 每次 append 批次、activate/deactivate、事务边界 |

`OffsetControlManager#deactivate` 的源码要求失活时必须能 `revertToSnapshot(lastStableOffset)`，否则抛异常——standby controller 的内存状态永远停留在「已提交且稳定」的位点上，未提交的写入被干净丢弃。这是 4.3 节 failover 正确性的另一半。

**实践/追问**：「元数据日志会不会把磁盘写满？」——正常不会：快照 + 前缀截断把日志维持在「上个快照以来的增量」量级（默认 20MB 触发）。但要监控磁盘：元数据日志目录写满会触发 controller 的 fatal fault handler，active controller 直接失活。

---

## 4. Controller 选举与稳定性

### 4.1 选举流程

**结论**：KRaft 选举由 fetch 超时驱动，4.0 起经过 Pre-Vote 缓冲（见 4.2 节），整体是「超时 → 预投票 → 正式选举 → 宣告」四拍。

```mermaid
flowchart TD
    F["Follower：fetch.timeout.ms（2000）内<br/>没有成功 fetch 到 leader"] --> P["Prospective（KIP-996）<br/>发 PreVote=true，epoch 不变"]
    P -- "多数派授予 pre-vote" --> C["Candidate：epoch+1<br/>发正式 VoteRequest"]
    P -- "被多数拒绝 / 选举超时" --> U["Unattached 或 Follower<br/>（取决于是否已知 leader）"]
    C -- "获得多数派选票" --> L["Leader：向 voters 发<br/>BeginQuorumEpochRequest"]
    C -- "败选 / 超时（退避后）" --> P
    L -- "check quorum：多数派 fetch 失联" --> R["Resigned：主动退位<br/>剩余 voter 立即选举"]
```

投票判定的两个条件（`KafkaRaftClient#handleVoteRequest`，4.0 分支核实）：epoch 合法 + 候选人日志至少和自己一样新：

```java
boolean voteGranted = quorum.canGrantVote(
    replicaKey,
    lastEpochEndOffsetAndEpoch.compareTo(endOffset()) >= 0,
    preVote
);
```

**边界/代价**：选举期间（通常亚秒到秒级）元数据写入暂停，但**数据面不受影响**——broker 用本地元数据继续服务已有分区。选举超时（1000ms）与退避上限（1000ms）都远小于 ZK session timeout 的典型值，这是 failover 快的第一层原因。

### 4.2 Pre-Vote（KIP-996，4.0）：先问能不能赢，再升 epoch

**结论**：Pre-Vote 解决「disruptive server」问题——一个被网络分区隔离的 follower 会不断自升 epoch，重新连上后迫使整个 quorum 进行一场**毫无必要的选举**。KIP-996 原文：pre-vote 让节点「确认能赢得选举之前不膨胀 epoch」。

**机制**（`KafkaRaftClient` + `ProspectiveState`，4.0 分支核实）：

1. fetch 超时后进入 **Prospective** 而非 Candidate，发 `PreVote=true` 的 VoteRequest，**epoch 保持不变**。epoch 校验因此放宽：

```java
// For a PreVote, the prospective replica doesn't increase the epoch so it is possible
// for there to be a leader and a record in the log at the prospective replica's replicaEpoch.
boolean isIllegalEpoch = preVote ? lastEpoch > replicaEpoch : lastEpoch >= replicaEpoch;
```

2. 拿到多数派 pre-vote 才 `transitionToCandidate`，此时才 epoch+1 发正式投票；
3. pre-vote **不持久化投票状态**（源码：`if (!preVote && voteGranted) { ... unattachedAddVotedState / prospectiveAddVotedState }`），失败不留痕迹；
4. 对端不支持 pre-vote（`UNSUPPORTED_VERSION`）时立即降级为 Candidate 走旧流程——混合版本集群自动兼容，4.0 公告确认 KIP-996 随 4.0 发布。

**边界/代价**：Pre-Vote 有副作用——KIP-996 自己承认，它可能**阻止**必要的选举：旧 leader 还能连住少数派时，这些节点会拒绝 pre-vote，而多数派其实已经无法从旧 leader 提交数据。所以必须配套 **check quorum**（KAFKA-15489）：leader 发现无法向多数派应答 fetch 时主动退位，「释放」所有节点去给合格的 prospective 投票。两者是一对，单开 pre-vote 反而可能降低可用性。

**实践/追问**：监控 `kafka.server:type=raft-metrics,name=current-state` 可观察 prospective 状态（KIP-996 新增取值）。一个诚实的源码观察：4.0 分支 `KafkaRaftMetrics` 中该指标的 doc 字符串仍写着旧取值列表（含 `voted`、无 `prospective`），属注释滞后于实现——读源码时以状态机代码为准。类似的滞后还有 `KafkaRaftClient` 类注释里「does not yet support dynamic quorum changes」，而同文件已有 AddVoter/RemoveVoter 处理器。

### 4.3 failover：ZK 全量加载 vs KRaft 热备激活

**结论**：KRaft 的 standby controller **不是冷备**——它持续回放元数据日志，内存 image 与 active 几乎同步；当选后只需一次 `claim()` 激活，没有全量加载阶段。

源码证据（`QuorumController.QuorumMetaLogListener#handleLeaderChange` → `claim`，4.0 分支核实）：

```java
} else if (newLeader.isLeader(nodeId)) {
    long newNextWriteOffset = raftClient.logEndOffset();
    log.info("Becoming the active controller at epoch {}, next write offset {}.",
        newLeader.epoch(), newNextWriteOffset);
    claim(newLeader.epoch(), newNextWriteOffset);
}
```

```java
private void claim(int epoch, long newNextWriteOffset) {
    if (curClaimEpoch != -1) {
        throw new RuntimeException("Cannot claim leadership because we are already the " +
                "active controller.");
    }
    curClaimEpoch = epoch;
    offsetControl.activate(newNextWriteOffset);
    clusterControl.activate();
```

对照 ZK 时代：新 controller 要从 ZK 逐棵子树读回全部 topic/分区/配置/ISR，耗时与分区数成正比（KIP-500 称之为 "lengthy reloading period"）。KRaft 把这份成本**摊到了平时**——每个 standby 一直在回放，failover 时只剩「激活」这一个动作。

**边界/代价**（三项，都有源码依据）：

1. **心跳软状态重建**：新 active 不知道各 broker 上次心跳时间，fence 判定最多延迟一个 `broker.session.timeout.ms`（`BrokerHeartbeatManager` 类注释，见 3.3）。
2. **未提交写入回滚**：旧 active 上已 replay 但未提交的内存状态，在 `renounce()`/`deactivate()` 时 revert 到 lastStableOffset（`OffsetControlManager`），客户端对应 future 收到 `WrongControllerException` 或超时，需重试。
3. **brokerEpoch 不变**：controller 换届不影响 broker 的注册 epoch，broker 无需重新注册，只需把心跳/请求转向新 active（请求被 `NOT_CONTROLLER` 拒绝后重新发现）。

**实践/追问**：「controller 挂了会怎样」的完整答案分三层：数据面无感（broker 本地元数据继续服务）；元数据操作短暂停摆（选举 + claim，秒级）；fence 判定短暂变钝（心跳软状态重建）。详见第 8 章 Q2。

### 4.4 为什么 KRaft 能支撑百万分区

**结论**：不是单点优化，而是把 ZK 时代「随分区数线性放大的三条成本」全部改成了增量或摊薄。KIP-500 的目标原文："This will let us support more partitions with less CPU consumption."

| 成本项 | ZK 时代 | KRaft |
| --- | --- | --- |
| 一次 ISR 变更的传播 | controller 写 ZK + 向相关 broker 推送请求，扇出随分区/broker 数放大 | append 一条 `PartitionChangeRecord`，全员按位点增量 Fetch，**传播成本 O(delta)** |
| controller failover | 全量读 ZK，O(分区数) | standby 内存已热，claim O(1)（4.3） |
| broker 重启 | 从 controller 全量拉元数据 | 本地持久化元数据 + 快照追赶，KIP-500："start up very quickly, even if there are hundreds of thousands or even millions of partitions" |
| 写入往返 | 每次变更 ZK 往返（ms 级 × N） | 批量 append + 25ms linger 攒批，顺序写盘 |
| 状态一致性 | 推送可能部分失败，分歧靠全量兜底 | 日志全序 + 位点追赶，不存在「收到一半」 |

**边界/代价**：百万分区不是无条件的——每个 broker 仍要在内存维护全量 `MetadataImage`（分区数 × 每分区元数据），元数据日志回放与快照生成也随规模增长。KRaft 消除的是**传播与恢复的超线性成本**，不是内存成本本身。另外单分区元数据日志的写入吞吐是硬上限，超大规模集群要关注 `EventQueueTimeMs` 与 `commit-latency`（7.4）。

### 4.5 两种 epoch：controller epoch 与 brokerEpoch

**结论**：KRaft 里有两套独立的 fencing 纪元，方向相反，别混。

| | controller epoch | brokerEpoch |
| --- | --- | --- |
| 本质 | **Raft leader epoch**（`curClaimEpoch = newLeader.epoch()`，源码核实） | controller 在注册时分配给 broker 的单调递增编号 |
| 谁递增 | 每次 Raft 选举 | 每次 broker 注册（进程重启） |
| fencing 谁 | 旧 controller 的写入/心跳响应（`WrongControllerException`） | 僵尸 broker 的心跳与 AlterPartition 等请求 |
| 存在哪 | Raft 日志/ quorum 状态 | `RegisterBrokerRecord`（入元数据日志） |

**机制**：broker 的 `AlterPartitionRequest` 同时携带 brokerEpoch 与 leaderEpoch，controller 在 `validateAlterPartitionData` 中校验——旧进程的 ISR 收缩请求、旧 leader 的变更请求都会被拒绝。controller 换届则靠 Raft epoch 天然 fencing：旧 active `renounce()` 后 `curClaimEpoch=-1`，一切写操作失效。

---

## 5. 动态 quorum（KIP-853，3.9）

### 5.1 静态 vs 动态：成员表搬进日志

**结论**：静态 quorum 的 voter 表写死在配置里；动态 quorum 把 voter 表变成日志中的 `VotersRecord`，配置里只留 leader 发现入口 `controller.quorum.bootstrap.servers`。开关是 `kraft.version` 特性：0=静态，1=动态。

KIP-853 原文要点：

- `controller.quorum.voters`："describes the set of voters when kraft.version is 0"；
- `controller.quorum.bootstrap.servers`："a list of nodes that brokers and new controllers can use to discover the quorum leader"，配置后 observer 不再用 voters 的 endpoint 发现 leader；
- voter 集合持久化在 log/snapshot 的 `VotersRecord` 中，增删成员 = 写一条新 `VotersRecord`。

每个 voter 由 **(replica id, directory id)** 二元组唯一标识。directory id 是 `kafka-storage format` 时生成、持久化在 `metadata.log.dir` 的 `meta.properties` 里的 UUID（KIP-858 引入）——**换盘 = 新 directory id = 新副本**，这使「磁盘故障恢复」可以安全地走增删流程而不污染投票状态。

### 5.2 增删 controller 的操作流程

以下命令与流程按 KIP-853 原文核实（`kafka-metadata-quorum.sh` 即 KIP 中的 `kafka-metadata-quorum`）：

**查看状态**：

```bash
bin/kafka-metadata-quorum.sh --bootstrap-server broker1:9092 describe --status
# 输出含 LeaderId、CurrentVoters（id + directoryId + endpoints）、HighWatermark 等
bin/kafka-metadata-quorum.sh --bootstrap-server broker1:9092 describe --replication
# 各副本 LogEndOffset / Lag / LastFetchTimestamp / Status（leader/follower/observer）
```

**添加 controller**（先让它作为 observer 追平，再升为 voter）：

```bash
# 1. 格式化新节点：注意不用 --standalone / --controller-quorum-voters
bin/kafka-storage.sh format --cluster-id <cluster-id> \
    --config controller.properties --no-initial-controllers
# 2. 启动该 controller（以 observer 身份追元数据日志）
# 3. 加入 voter 集合
bin/kafka-metadata-quorum.sh --bootstrap-server broker1:9092 \
    --command-config controller.properties add-controller
```

**移除 controller**：

```bash
bin/kafka-metadata-quorum.sh --bootstrap-server broker1:9092 \
    remove-controller --controller-id 3 --controller-directory-id <uuid>
```

**机制**（KIP-853 Reference explanation，逐条核实）：

1. leader 先等「没有未提交的 VotersRecord」且「当前 epoch 的 LeaderChangeMessage 已提交」；
2. **AddVoter 必须等新副本 fetch offset 追平 leader LEO** 才写 VotersRecord——否则新 voter 立刻参与多数派计算，高水位会被它卡住；
3. 写 VotersRecord 后立即更新内存 quorum 状态；
4. **若移除的是 leader 自己**：VotersRecord 提交后 leader 主动 resign；提交前 follower 仍继续从它 fetch（即使它已不在新 voter 集里）。

磁盘故障恢复是同一套机制的组合：换盘后节点以新 directory id 作为 observer 追平 → `AddVoter(3, UUID3')` → `RemoveVoter(3, UUID3)`。

### 5.3 限制与边界

| 限制 | 内容 | 依据 |
| --- | --- | --- |
| 一次只变更一个 voter | 保证新旧配置的多数派必然相交（Raft 成员变更安全性） | KIP-853 原文："Kafka will only allow one voter change operation at a time" |
| 3.9 不支持静态转动态 | 已用静态 voters 部署的 3.9 集群不能原地切换为动态 quorum，需按动态方式重新部署 | 3.9.0 官方公告原文："The main limitation in 3.9 is that we do not support converting over static metadata quorums to dynamic ones" |
| 不可降级 | `kraft.version` 1→0 的 UpdateFeature 被拒绝（`INVALID_UPDATE_VERSION`） | KIP-853 原文 |
| 全员支持才能启用 | 所有 controller 与 broker 都支持新 kraft.version 才写 KRaftVersionRecord | KIP-853 原文 |
| bootstrap 列表必须含活 voter | 否则 observer/broker 无法发现 leader | KIP-853 原文 |
| auto.join 需谨慎 | `controller.quorum.auto.join.enable=true` 时节点自动 AddVoter 加入；移除前必须先停进程 | KIP-853 配置说明 |

**实践/追问**：「动态 quorum 是不是可以随便扩缩 controller？」——不是。一次一个、先追平再入伙、不可降级，这三条把它约束成「受控的滚动替换」，而不是弹性伸缩。它的核心价值是**换机/换盘/扩 quorum 不再需要全员改配置重启**。

### 5.4 4.4 增量：注销 controller（KIP-1312）

**结论**：KIP-853 的 remove-controller 只让节点**退出 voter set**（KRaft 层），它的注册信息仍留在集群元数据里；4.4 的 KIP-1312 补上 **unregister**——把 controller 的注册从元数据层彻底注销。两者是不同层的操作，KIP-1312 原文的划分很直白：

> "Brokers and controllers are concepts of the metadata layer, whereas KRaft has the concepts of leader, voters, and observers."

| 操作 | 作用层 | 写入的记录 | 效果 |
| --- | --- | --- | --- |
| `remove-controller`（KIP-853，3.9） | KRaft quorum | `VotersRecord`（新 voter 表） | 退出 voter set，不再参与选举与多数派；**注册记录仍在** |
| `unregister-controller`（KIP-1312，4.4） | 集群元数据 | `UnregisterControllerRecord`（metadata apiKey 29） | 注册从 metadata image 移除；**特性升级不再考虑该节点支持的特性** |

**机制**（KIP-1312 原文 + 4.4 分支源码核实）：

- 新增 `Admin#unregisterController(int controllerId)`（4.4 分支 `Admin.java` L1695）与 `UnregisterController` RPC（apiKey **94**；KIP 原文写 93，实现为 94，以 4.4 分支 `UnregisterControllerRequest.json` 为准）；
- 新增错误码 `CONTROLLER_ID_NOT_REGISTERED`（136），4.4 分支 `Errors.java` L427："The given controller ID was not registered."；
- 需要元数据版本 `4.4-IV2`（`IBP_4_4_IV2`，4.4 升级说明）；
- 两个命令入口：

```bash
# 入口一：4.4 新增 kafka-cluster.sh 命令，静态/动态 quorum 都可用（KIP-1312 示例）
bin/kafka-cluster.sh unregister-controller --id 1

# 入口二：remove-controller 加 --unregister = 先退 quorum 再注销（仅动态 quorum）
bin/kafka-metadata-quorum.sh --bootstrap-server broker1:9092 \
    remove-controller --controller-id 1 --controller-directory-id <uuid> --unregister
```

`--unregister` 是两段式流程：先发 `RemoveRaftVoterRequest`、等不含该节点的 `VotersRecord` 提交，再发 `UnregisterControllerRequest` 写 `UnregisterControllerRecord`；若前段失败则报错，并提示改用 `kafka-cluster unregister-controller`。

**边界/代价**（均见 KIP-1312 原文）：

- **先停进程、且不打算再回来**：命令 "should only be run after a controller is stopped, and the operator does not intend to bring it back"；被注销节点的注册管理器会**尝试重新注册**（防误注销设计），所以「先停进程」不是仪式性要求；
- **注销的拒绝范围分版本**：4.4 只拒绝注销 active controller（leader）自身——`QuorumController#unregisterController`（4.4 分支 L2167）仅检查 `nodeId == controllerId`，抛 `INVALID_REQUEST`（"Controller cannot unregister itself while it is active."），**其余 voter 在 4.4 仍可被注销**；KAFKA-20865 才把拒绝扩大到全部 voter（必须先移出 voter set），且明确 **4.5.0 落地**（KIP-1312 原文："This additional check will be added in the 4.5.0 release."）。运维含义：在 4.4 上下线 voter 务必先 remove-controller 再 unregister，否则运行中的 voter 被注销后可能触发不受支持的特性升级、损害 quorum 健康；
- `--unregister` 在不支持动态 quorum 的集群上直接失败；静态 quorum 场景要先确保该节点不再出现在任何节点的 `controller.quorum.voters` 里，再走 `kafka-cluster unregister-controller`；
- 动机：陈旧的 controller 注册会卡住特性升级（升级要考虑所有已注册 controller 支持的特性），unregister 是清理手段。但注意**「鸡生蛋」困境**：unregister 本身依赖新 MetadataVersion（4.4-IV2），存量集群若已被陈旧注册卡在升级路上，反而用不了 unregister；KIP-1312 原文给出的替代办法是**用相同 node id 重启一个 controller 来「刷新」其注册**（"operators can simply bring up another controller node with the same node ID to 'refresh' its registration"）。

**实践/追问**：「remove 和 unregister 什么区别？」——remove 改的是 `VotersRecord`（quorum 成员），unregister 改的是注册表（集群成员）；节点可以「不在 quorum 但仍在注册表里」（如 observer controller、已 remove 未 unregister 的节点）。4.4 的完整下线流程 = 停进程 → remove-controller（退 quorum）→ unregister-controller（清注册），或用 `--unregister` 一步完成。

---

## 6. ZK → KRaft 迁移与升级路径

### 6.1 为什么 4.x 时代必须迁移

**结论**：4.0（2025-03）是第一个完全不需要 ZooKeeper 的大版本（官方公告原文："the first major release to operate entirely without Apache ZooKeeper"），ZK 模式代码已移除（本文核实：4.0 分支中 `StopReplicaRequest` 等 ZK 时代请求类已不存在）。**3.9 是最后一个支持 ZK 的大版本**。ZK 集群不迁移就永远升不上 4.x。

### 6.2 KIP-866 桥接迁移：双写保平安

**结论**：迁移的核心设计是**双写**——迁移期间元数据同时写 KRaft 日志和 ZK，因此直到最后一步之前都可以回滚。KIP-866（3.4.0 引入）原文："we will allow a rollback to ZooKeeper until the final step of the migration. This is accomplished by writing two copies of the metadata during the migration."

阶段与动作（按 KIP-866 原文核实）：

| 阶段 | 集群形态 | 关键动作 |
| --- | --- | --- |
| ① 准备 | 全 ZK 模式 | ZK 集群滚动升级到桥接版本（3.4+，推荐 3.9 最新补丁；更老的集群按 3.9 公告引 KIP-902 的路径「先升 3.4 → ZK ensemble 升 3.8 → 再升 3.9」），冻结 IBP/metadata.version |
| ② 部署 KRaft controller | ZK broker + KRaft controller 并存 | controller 配 `zookeeper.metadata.migration.enable=true` + `zookeeper.connect`；quorum 选出 leader |
| ③ 初始加载与夺权 | 同上 | KRaft active controller **强制写 `/controller` 与 `/controller_epoch`** 成为 ZK 视角的 controller；把 ZK 全量元数据在**一个 KIP-868 事务**内写入日志（含 `ZkMigrationStateRecord`）；等待所有 ZK broker 注册。此期间 controller 不处理 broker RPC，**停机时长与 ZK 元数据总量成正比** |
| ④ 双写（hybrid） | 部分 broker 仍 ZK 模式 | 元数据变更同时写日志与 ZK；ZK broker 收到的仍是 UpdateMetadataRequest，「看起来和正常 ZK controller 一样」 |
| ⑤ 滚动切换 broker | 全 KRaft broker | 逐台以 KRaft 模式重启（`process.roles=broker` + controller 连接配置，去掉 zookeeper.connect）；混合期时长无上限，可回滚 |
| ⑥ finalize | 全 KRaft | controller 去掉迁移标志重启；全员确认后写 `ZkMigrationStateRecord`，停止 ZK 写入。**此后不可回滚** |
| ⑦ 升级 4.x | 纯 KRaft | 按 4.0 升级文档滚动升级 |

```mermaid
flowchart LR
    A["① 全 ZK<br/>（3.9 桥接版本）"] --> B["②③ 部署 KRaft controller<br/>初始加载 + 夺取 /controller"]
    B --> C["④ 双写<br/>日志 + ZK 同步"]
    C --> D["⑤ 滚动重启 broker<br/>为 KRaft 模式"]
    D --> E["⑥ finalize<br/>停写 ZK，不可回滚"]
    E --> F["⑦ 升级 4.x"]
    C -. "回滚（finalize 前均可）" .-> A
```

**边界/代价**：

- 迁移期间**禁止变更 IBP 与 metadata.version**（官方文档明确警告可能损坏集群）；
- 初始加载阶段有一次与元数据规模成正比的 controller 停写窗口——大集群要预留窗口；
- 多日志目录的 broker 在迁移期间发生目录故障会直接停机直到修复（KAFKA-16431），进入迁移窗口前先确保磁盘健康；
- finalize 是单行道：ZK 数据不再更新，回滚等于丢元数据。

### 6.3 升级路径约束与决策

| 起点 | 能否直升 4.x | 正确路径 |
| --- | --- | --- |
| 全新集群 | — | **直接 KRaft**（4.x 唯一选项），动态 quorum 起步 |
| 3.3~3.9 KRaft 集群 | 能 | 滚动升级（注意 4.0 的 Java 17 broker 要求、KIP-896 客户端协议基线） |
| ZK 模式集群（≤3.9） | **不能** | 先升桥接版本（3.4+，推荐 3.9）→ KIP-866 迁移 → finalize → 升 4.x |
| 更老 ZK 集群（如 2.x） | 不能 | 先滚动升到 3.9（逐大版本），再走迁移路径 |

**4.4 新增边界（KIP-1170，统一集群元数据 bootstrapping）**：`kafka-storage` 格式化后的存储目录**不再向前兼容**——broker 版本必须**等于或新于**格式化该目录所用的 kafka-storage 版本，且与格式化时选择的 `--release-version` 无关（4.4 公告原文："a broker must now be the same version as, or newer than, the kafka-storage tool that formatted its directory, regardless of the --release-version chosen at format time"）。运维含义：不要用新版本工具格式化目录后再用旧版本 broker 启动；滚动升级中为新节点格式化存储时，工具版本要与目标 broker 版本对齐。

**决策建议**（资深视角）：

1. 新集群没有任何理由再碰 ZK——4.x 已无此选项，3.9 的 ZK 模式也只剩维护窗口；
2. 存量 ZK 集群把迁移当成一个**有明确回滚点的项目**来做：双写期越长越安全，finalize 前充分演练（监控对齐、ACL 验证、非 admin 主体鉴权测试）；
3. 迁移与「升 4.0」解耦：先在 3.9 上完成迁移并稳定运行，再升 4.x，避免一次变更叠加两个变量；
4. 客户端侧注意 4.0 的 KIP-896：broker 与 Java 客户端都需 ≥2.1 的协议基线，老客户端先升级。

---

## 7. 部署与运维边界

### 7.1 controller 与 broker：合设 vs 分离

| 维度 | 合设（process.roles=broker,controller） | 分离（独立 controller 节点） |
| --- | --- | --- |
| 机器成本 | 省（3 台起步即是完整集群） | 多 3/5 台（可用小规格） |
| 故障域 | broker 的 GC/磁盘压力直接波及 quorum | controller 独享资源，元数据面稳定 |
| 磁盘 IO | 元数据日志与消息日志争抢同一磁盘 | `metadata.log.dir` 独立磁盘，fsync 互不干扰 |
| 扩缩容 | 扩 broker 被迫连带评估 quorum | broker 弹性伸缩与 quorum 解耦 |
| 适用 | 开发、测试、小规模生产（分区数万级以内） | 中大规模生产、多租户、高分区数 |

**结论**：合设不是「错误」，而是把元数据面的可用性抵押给了数据面的负载。分区数上到十万级、或 broker 常有重负载（大 fetch、compaction、磁盘抖动）时，分离部署的收益会迅速超过 3 台小机器的成本。

### 7.2 quorum 规模：奇数，3 还是 5

| 规模 | 多数派 | 容忍故障 | 写入延迟 | 适用 |
| --- | --- | --- | --- | --- |
| 1 | 1 | 0 | 最低 | 仅开发（`--standalone` 格式化） |
| 3 | 2 | 1 | 低 | 默认生产选择 |
| 5 | 3 | 2 | 略高（多两跳复制） | 跨 3 AZ 部署（2-2-1）、对元数据面可用性极敏感 |
| 偶数（如 4） | 3 | 1 | 更高 | **不推荐**：容错不增、成本延迟增加 |

**机制**：Raft 提交只需多数派落盘，3 节点写入等 2 个、5 节点等 3 个；偶数节点不会提高容错（4 节点多数派 3，仍只容忍 1 台故障）。跨 AZ 时注意：3 节点 3 AZ 各 1 台，任一 AZ 挂掉仍有多数派；若只有 2 AZ，则多数派所在 AZ 挂掉即全集群元数据面停摆。

### 7.3 元数据日志的磁盘要求

- **目录**：`metadata.log.dir` 未配置时落在 `log.dirs` 第一个目录。源码细节（`KafkaRaftManager`，`core/.../raft/RaftManager.scala` L144~145）：纯 controller 或元数据目录独立时，会**单独锁定元数据日志目录**——它与消息日志的目录锁互不干扰。
- **写入特性**：小批量顺序 append + 每批 fsync（`append.linger.ms=25` 攒批），对延迟敏感、对吞吐要求低。SSD 强烈推荐；与消息日志共盘时，消息盘的 fsync 风暴会直接抬高元数据 commit-latency。
- **容量**：快照 + 截断后稳态占用很小（默认 20MB 增量即触发快照），但要为「快照生成失败/磁盘满」留告警——元数据日志写满触发 fatal fault，active controller 失活。
- **不要**把 `metadata.log.dir` 放在网络盘/慢盘上；controller 的磁盘就是集群的「大脑供血」。

### 7.4 关键监控（指标名均经 4.0 源码核实）

| 指标（JMX object name） | 期望 / 告警 | 说明 |
| --- | --- | --- |
| `kafka.controller:type=KafkaController,name=ActiveControllerCount` | **全集群求和恒为 1** | 0=无主（元数据操作停摆）；>1 理论上不应出现（epoch fencing） |
| `kafka.controller:type=KafkaController,name=NewActiveControllersCount` | 长期不增长 | 频繁 +1 = controller 翻转，查网络/磁盘/pre-vote |
| `kafka.controller:type=ControllerEventManager,name=EventQueueTimeMs` | 低分位稳定 | 事件排队时间，高=controller 积压（大批量建删 topic、慢操作） |
| `kafka.controller:type=ControllerEventManager,name=EventQueueProcessingTimeMs` | 同上 | 事件处理耗时 |
| `kafka.controller:type=KafkaController,name=LastAppliedRecordOffset` / `LastCommittedRecordOffset` | 两者接近 | 差值大=回放跟不上提交 |
| `kafka.controller:type=KafkaController,name=LastAppliedRecordLagMs` | 接近 0 | 本节点元数据应用滞后时间 |
| `kafka.controller:type=KafkaController,name=TimedOutBrokerHeartbeatCount` | 不持续增长 | 心跳处理超时，controller 过载信号 |
| `kafka.server:type=raft-metrics,name=current-state` | 恰一 leader，其余 follower | KIP-996 后含 prospective 取值（见 4.2 节） |
| `kafka.server:type=raft-metrics,name=current-leader` / `current-epoch` | 全员一致 | 不一致=脑裂视图或网络分区 |
| `kafka.server:type=raft-metrics,name=high-watermark` / `log-end-offset` | 差值小 | 差值大=复制积压，提交变慢 |
| `kafka.server:type=raft-metrics,name=commit-latency-avg` / `election-latency-avg` | 基线稳定 | 元数据提交延迟 / 选举耗时 |
| `kafka.server:type=raft-metrics,name=number-of-observers` | ≈ broker 数 | 骤降=大批 broker 失联 |
| `kafka.server:type=MetadataLoader,name=CurrentControllerId` | 全员一致且非 -1 | broker 视角的当前 controller |
| `kafka.server:type=MetadataLoader,name=HandleLoadSnapshotCount` | 偶尔 +1 | 频繁加载快照=节点反复落后 |

（指标定义出处：`QuorumControllerMetrics`、`OffsetControlManager` javadoc、`raft/.../internals/KafkaRaftMetrics`、`MetadataLoaderMetrics`。监控体系的整体设计见 [reliability-and-backlog.md](reliability-and-backlog.md)。）

### 7.5 常见排查路径

| 症状 | 第一怀疑 | 排查动作 |
| --- | --- | --- |
| ActiveControllerCount 全集群为 0 | quorum 网络分区 / 多数派宕机 | 看各 controller `current-state`、`number-unknown-voter-connections`；查 fetch.timeout 是否被调得过小 |
| controller 频繁换届 | 磁盘 fsync 抖动、网络抖动 | `election-latency`、`commit-latency`；4.0 前版本无 pre-vote，抖动直接放大为选举；确认 check quorum 是否误触发 |
| broker 重启后长时间 fenced | 元数据追不上 | broker 日志搜 "has not caught up with the offset of its register broker record"；看 broker 侧 MetadataLoader lag 与磁盘 |
| 建 topic 慢 / 超时 | controller 事件队列积压 | `EventQueueTimeMs`；是否在做大批量删除/重分配；`commit-latency` 是否被慢盘抬高 |
| 受控关闭卡住 | 有 broker 元数据落后 | `lowestActiveOffset` 被谁拖住（describe --replication 看各 observer Lag） |
| 元数据操作报 NOT_CONTROLLER | 客户端/broker 缓存的 controller 过期 | 正常换届后短暂出现；持续出现查 bootstrap.servers 是否含活 voter |

---

## 8. 高频追问集

**Q1：KRaft 为什么能支撑百万分区？（期望答案）**
不是「Raft 比 ZAB 快」，而是三条成本被改写：① 传播从「controller 逐 broker 推送、可能部分失败」变成「全员按位点增量 Fetch」，单次变更传播成本 O(delta)；② failover 从「全量读 ZK、O(分区数)」变成「standby 内存已热、claim 激活」，因为每个 controller 平时就在回放日志；③ broker 重启靠本地持久化元数据 + 快照追赶，不再全量拉取。再加上批量 append（25ms linger）替代逐条 ZK 往返。代价仍在：每节点内存要装全量 MetadataImage，单分区日志写入吞吐是硬上限。

**Q2：active controller 挂了会怎样？（期望答案）**
分三层：数据面无感——broker 用本地元数据继续服务已有分区的读写；元数据操作短暂停摆——剩余 voter 在 fetch/election timeout（秒级）内选出新 leader，standby 的 QuorumController `claim(epoch, logEndOffset)` 直接激活，无全量加载；fence 判定短暂变钝——心跳是不入日志的软状态，新 active 要重新积累心跳计时，最多延迟一个 broker.session.timeout.ms（默认 9s）。旧 active 上未提交的写入回滚到 lastStableOffset，客户端 future 失败需重试。

**Q3：所有 controller 都挂了，集群还能用吗？（期望答案）**
已有分区的数据面继续可用（broker 本地元数据缓存）。但一切需要写元数据的操作停摆：建删 topic、分区重分配、ISR 变更、broker unfence。一个隐蔽后果：期间若有 follower 掉出 ISR，因无人能提交 ISR 收缩，acks=all 的生产可能阻塞——「controller 全挂」不是完全无感。

**Q4：Raft 与 ZAB 的区别？（期望答案）**
同为 leader-based、多数派、epoch fencing 的共识协议。差异：ZAB 为「主备广播」设计（discovery/sync/broadcast 三阶段，leader 推 proposal），Raft 是「日志匹配 + 多数派 append」；KRaft 又把标准 Raft 的推复制改成 **Fetch 拉复制**，因此需要 BeginQuorumEpoch 显式宣告新 leader、用 Kafka 日志 reconciliation 处理分歧；成员变更上 ZAB 有动态重配置，KRaft 用 KIP-853 的「一次一个 voter + VotersRecord」方案。共同点：都要求多数派存活，都靠纪元隔离旧 leader。

**Q5：KRaft 下 ISR 变更走什么路径？（期望答案）**
leader broker 检测 ISR 变化 → 发 `AlterPartitionRequest`（带 brokerEpoch、leaderEpoch、newIsrWithEpochs）给 active controller → `ReplicationControlManager#alterPartition` 校验（`validateAlterPartitionData`）→ `PartitionChangeBuilder` 生成 `PartitionChangeRecord` → append 元数据日志 → Raft 多数派提交 → 各节点 MetadataLoader 回放、更新 image → 请求方收到响应，其余 broker 从增量元数据得知新 ISR。对比 ZK 时代：不再写 ZK、不再逐 broker 推送；对比 2.7 前：leader 也不再直接写存储。细节见 [replication-and-isr.md](replication-and-isr.md)。

**Q6：元数据日志为什么是单分区？能改多分区吗？（期望答案）**
元数据需要全局全序与单一写入者：topic/分区/配置变更之间有因果依赖，单分区天然保序，避免跨分区协调。吞吐靠批量与攒批，不靠分区。多分区会破坏全序、引入跨分区事务，KIP-500 明确选择单分区。真正的扩展瓶颈在内存 image 与回放，不在分区数。

**Q7：controller epoch 和 brokerEpoch 有什么区别？（期望答案）**
方向相反的两套 fencing：controller epoch 就是 Raft leader epoch，每次选举递增，fencing 旧 controller 的写入；brokerEpoch 由 controller 在 broker 注册时分配、每次注册递增，fencing 僵尸 broker 的心跳与 AlterPartition 请求。前者存在于 Raft 状态，后者持久化在 RegisterBrokerRecord。请求被拒时看错误码能区分：NOT_CONTROLLER/旧 epoch 是 controller 侧，FENCED/未知 brokerEpoch 是 broker 侧。

**Q8：心跳为什么不写进元数据日志？（期望答案）**
规模账：数千 broker × 每 2s 一次心跳若入日志，元数据日志会被无状态价值的噪声淹没，快照与回放成本随之膨胀。所以心跳是 active controller 的内存软状态（BrokerHeartbeatManager），代价是 failover 后计时重建、fence 判定最多延迟一个 session timeout。这是「日志只存有长期价值的状态变更」原则的体现。

**Q9：Pre-Vote 会不会反而阻止必要的选举？（期望答案）**
会，KIP-996 自己承认：旧 leader 还能连住少数派时，这些节点拒绝 pre-vote，而多数派其实已无法提交。所以必须配套 check quorum——leader 发现无法向多数派应答 fetch 就主动退位，释放节点投票。两者是一对机制；另外 pre-vote 不升 epoch、不持久化投票状态，对不支持的对端自动降级为传统选举。

**Q10：controller 换盘/ broker 换盘怎么处理？（期望答案）**
KIP-853 的 directory id 使「换盘 = 新副本」。controller 换盘：新 directory id 以 observer 追平 → add-controller（AddVoter 新 id）→ remove-controller（RemoveVoter 旧 id），一次一个、先追平再入伙。broker 换盘走日志目录离线上报（心跳 offlineLogDirs）与副本重建，不触动 quorum。静态 quorum（kraft.version=0）没有这套流程，只能改配置滚动重启。

---

## 9. 参考资料

官方文档与公告（本文引用均已访问核实）：

- KRaft 配置与运维：https://kafka.apache.org/documentation/#kraft
- ZK → KRaft 迁移：https://kafka.apache.org/documentation/#zk2kraft
- 升级到 4.0：https://kafka.apache.org/documentation.html#upgrade_4_0_0
- Apache Kafka 3.9.0 发布公告（2024-11-06，确认 KIP-853 归属 3.9、「静态 quorum 不可转动态」限制、3.9 为最后 ZK 大版本与桥接路径）：https://kafka.apache.org/blog/2024/11/06/apache-kafka-3.9.0-release-announcement/
- Apache Kafka 4.0.0 发布公告（2025-03-18，确认「完全无需 ZooKeeper」与 KIP-996）：https://kafka.apache.org/blog/2025/03/18/apache-kafka-4.0.0-release-announcement/
- Apache Kafka 4.4.0 发布公告（2026-10-22，确认 KIP-1312 与 KIP-1170）：https://kafka.apache.org/blog/2026/10/22/apache-kafka-4.4.0-release-announcement/
- 升级到 4.4（KIP-1312 的 4.4-IV2 要求、KIP-1170 兼容性边界）：https://kafka.apache.org/44/getting-started/upgrade/
- KIP-500（Replace ZooKeeper with a Self-Managed Metadata Quorum）：https://cwiki.apache.org/confluence/display/KAFKA/KIP-500%3A+Replace+ZooKeeper+with+a+Self-Managed+Metadata+Quorum
- KIP-833（Mark KRaft as Production Ready，3.3 生产可用标记）：https://cwiki.apache.org/confluence/display/KAFKA/KIP-833%3A+Mark+KRaft+as+Production+Ready
- KIP-853（KRaft Controller Membership Changes）：https://cwiki.apache.org/confluence/display/KAFKA/KIP-853%3A+KRaft+Controller+Membership+Changes
- KIP-996（Pre-vote）：https://cwiki.apache.org/confluence/display/KAFKA/KIP-996%3A+Pre-vote
- KIP-630（Kafka Raft Snapshot）：https://cwiki.apache.org/confluence/display/KAFKA/KIP-630%3A+Kafka+Raft+Snapshot
- KIP-866（ZooKeeper to KRaft Migration，3.4.0）：https://cwiki.apache.org/confluence/display/KAFKA/KIP-866+ZooKeeper+to+KRaft+Migration
- KIP-1312（Support unregistering controllers，4.4）：https://cwiki.apache.org/confluence/spaces/KAFKA/pages/406623954/KIP-1312+Support+unregistering+controllers

源码锚点（apache/kafka GitHub `4.0` 分支，ZK 部分为 `3.9` 分支）：

| 文件 | 关键锚点 | 本文用途 |
| --- | --- | --- |
| `metadata/.../controller/QuorumController.java` | `ControllerWriteEvent#run`、`#appendRecords`、`#claim`、`#renounce`、`QuorumMetaLogListener#handleLeaderChange`、`#processBrokerHeartbeat` | 2.5 写路径、4.3 failover、3.3 心跳分层 |
| `raft/.../KafkaRaftClient.java` | 类注释、`#handleVoteRequest`（preVote epoch 校验）、`#createSnapshot`、`#resign`、`#handleFetchSnapshotRequest` | 2.4 拉模式 Raft、4.2 pre-vote、3.6 快照 |
| `raft/.../QuorumConfig.java` | 8 项 `controller.quorum.*` 配置与默认值 | 2.3 配置表 |
| `raft/.../internals/KafkaRaftMetrics.java` | `raft-metrics` 组全部指标名 | 7.4 监控 |
| `metadata/.../image/loader/MetadataLoader.java` | `#handleCommit`、`#handleLoadSnapshot`、`#maybePublishMetadata`、`#handleLeaderChange` | 3.1 增量回放 |
| `metadata/.../image/publisher/MetadataPublisher.java` | 接口全文 | 3.2 publisher |
| `metadata/.../image/publisher/SnapshotGenerator.java` | `#publishLogDelta`（字节阈值触发） | 3.6 快照生成 |
| `metadata/.../controller/OffsetControlManager.java` | `#activate`、`#deactivate`、`#replay(BeginTransactionRecord/AbortTransactionRecord)`、metrics javadoc | 3.6 内存快照、4.3 回滚 |
| `metadata/.../controller/BrokerHeartbeatManager.java` | 类注释（软状态）、`#calculateNextBrokerState`、`#touch`、`#lowestActiveOffset` | 3.3~3.5 心跳/fencing/受控关闭 |
| `metadata/.../controller/ReplicationControlManager.java` | `#alterPartition`（L1065）、`#replay(PartitionChangeRecord)`、TopicRecord/RemoveTopicRecord | 8-Q5 ISR 路径 |
| `metadata/.../controller/metrics/QuorumControllerMetrics.java` | ActiveControllerCount、EventQueueTimeMs 等 | 7.4 监控 |
| `core/.../server/BrokerLifecycleManager.scala` | `#sendBrokerRegistration`、`#sendBrokerHeartbeat`、状态机事件 | 3.3~3.5 broker 侧 |
| `core/.../server/ControllerServer.scala` | metadataPublishers 装配顺序、QuorumController.Builder | 3.2 publisher 列表 |
| `core/.../server/SharedServer.scala` | KafkaRaftManager 创建（L283）、SnapshotGenerator/SnapshotEmitter 装配 | 2.2、3.6 |
| `core/.../raft/RaftManager.scala` | `KafkaRaftManager`（L109）、`#buildMetadataLog`、元数据目录锁 | 2.2、7.3 |
| `core/.../server/metadata/BrokerMetadataPublisher.scala` | `#onMetadataUpdate`（L102）、deletedTopicIds 处理 | 3.2 broker 侧 |
| `server/.../config/KRaftConfigs.java` | broker.heartbeat/session、metadata.max.idle、快照双阈值 | 3.3、3.6 默认值 |
| `clients/.../internals/Topic.java` | `CLUSTER_METADATA_TOPIC_NAME`（L30） | 2.2 |
| `core/.../zk/ZkData.scala`（**3.9 分支**） | /controller、/controller_epoch、/brokers、/config、/admin、/isr_change_notification 等路径 | 1.1 znode 表 |
| `clients/.../protocol/Errors.java`（**4.4 分支**） | `CONTROLLER_ID_NOT_REGISTERED(136, ...)`（L427） | 5.4 unregister 错误码 |
| `clients/.../admin/Admin.java`（**4.4 分支**） | `#unregisterController(int)`（L1695） | 5.4 unregister API |
| `clients/.../message/UnregisterControllerRequest.json`（**4.4 分支**） | `"apiKey": 94`（KIP 原文 93 滞后） | 5.4 RPC 编号 |
| `metadata/.../controller/QuorumController.java`（**4.4 分支**） | `#unregisterController`（L2161，仅拒绝 leader 自身） | 5.4 拒绝范围版本分层 |

未验证项说明：① KIP-630 的 `metadata.start.offset.lag.time.max.ms` 默认 7 天引自 KIP 原文，未在 4.0 配置类中逐一核对；② 4.0 源码中两处注释滞后（current-state 取值列表、dynamic quorum 支持声明）已在正文标注。此前标注的版本归属疑问均已核实：「3.9 不支持静态转动态」与 KIP-853 归属 3.9 获 3.9.0 公告原文确认；KIP-996 归属 4.0 获 4.0.0 公告确认；KIP-1312 / KIP-1170 归属 4.4 获 4.4.0 公告与升级说明确认（错误码 136 与 Admin API 另经 4.4 分支源码抽查）。

相关专题：请求如何到达 controller 见 [architecture-and-request-flow.md](architecture-and-request-flow.md)；ISR/leader 选举细节见 [replication-and-isr.md](replication-and-isr.md)；客户端元数据发现见 [producer-and-partitioning.md](producer-and-partitioning.md)；版本演进全貌见 [ecosystem-and-new-features.md](ecosystem-and-new-features.md)。

---

## 附：一页速记

1. **ZK 时代**：元数据在 znode 树（/brokers/ids 临时节点、/controller 抢注选举），controller 推送 LeaderAndIsr/UpdateMetadata，四大痛点：双写不一致、failover 全量加载、分区规模瓶颈、两套运维。
2. **KRaft 一句话**：`__cluster_metadata` 单分区日志 + Raft 多数派复制；active controller = Raft leader；broker = observer，Fetch 增量拉取。
3. **写路径**：QuorumController 单线程事件队列 → 先内存 replay → append 日志 → 多数派提交 → future 完成；原子批次有上限，非原子自动拆分。
4. **回放路径**：MetadataLoader（Raft listener）→ delta + image → 按序回调 MetadataPublisher；快照也伪装成 delta；未追平高水位不发布。
5. **broker 生命周期**：注册拿 brokerEpoch → 心跳（2s）带元数据位点 → 追平 RegisterBrokerRecord 才 unfence → 受控关闭走 wantShutDown/shouldShutDown；session 9s 无心跳即 fence。
6. **心跳是软状态**：不入日志（省日志体积），代价是 failover 后 fence 判定延迟最多一个 session timeout。
7. **快照两层**：磁盘 .checkpoint（KIP-630，20MB/1h 双阈值，截断日志前缀，落后节点 FetchSnapshot）≠ 内存 timeline 快照（事务回滚/失活回退）。
8. **选举**：fetch 超时 2s → Prospective 预投票（不升 epoch）→ Candidate（epoch+1）→ Leader（BeginQuorumEpoch）；check quorum 与 pre-vote 是一对。
9. **failover 快的本质**：standby 平时就在回放，当选只 claim；controller epoch = Raft epoch，brokerEpoch 独立 fencing 僵尸 broker。
10. **动态 quorum（KIP-853）**：VotersRecord 入日志，bootstrap.servers 发现 leader；一次一个 voter、先追平再入伙、不可降级；换盘 = 新 directory id。4.4 补 unregister（KIP-1312）：remove 退 quorum、unregister 清注册，先停进程再注销。
11. **迁移**：4.0 无 ZK；3.9 是最后 ZK 大版本；KIP-866 双写桥接，finalize 前可回滚、之后单行道；新集群直接 KRaft。
12. **运维底线**：ActiveControllerCount 全集群和为 1；生产分离部署 + 元数据独立盘；quorum 取奇数 3/5；盯 EventQueueTimeMs、commit-latency、元数据 lag。

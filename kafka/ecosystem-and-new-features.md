# Kafka 生态选型与新版特性

> 一句话概括：Kafka 早已不是「一个 broker + 一堆客户端」——Connect/Streams/ksqlDB/Schema Registry 构成生态外延，
> 分层存储（KIP-405）把冷数据搬出本地盘，Share Groups（KIP-932）把「队列语义」原生搬进 broker，Diskless（KIP-1150）则代表下一代写路径方向；
> 本篇讲清每个组件/特性的机制、源码证据、边界与代价，并给出 Kafka vs RocketMQ/RabbitMQ/Pulsar 的选型框架。

预计阅读时间：大约 105 分钟

所属主题：[Kafka 常见面试题总结](summary.md)

版本基线：本文以 Apache Kafka 4.x（4.0 ~ 4.4，仅 KRaft 模式）为基线。Kafka 源码锚点已对照 apache/kafka GitHub `4.2` 分支逐一核实（`SharePartition.java`、`SharePartitionManager.java`、`ShareCoordinatorShard.java`、`ShareGroupConfig.java`、`RemoteLogManager.java`、`ReplicaManager.scala`、`KafkaApis.scala`、`ConsumerConfig.java`、`KafkaShareConsumer.java`、`StreamsConfig.java` 等，行号见「参考资料」）；版本里程碑与 4.2 启用方式对照 kafka.apache.org 官方 4.0/4.2 升级说明核实，4.3（2026-05-22）/4.4（2026-10-22）里程碑对照官方 4.4.0 发布公告核实。外部对比对象基线：RocketMQ 5.0 官方文档、RabbitMQ 4.x 官方文档（quorum queues 页）、Apache Pulsar 4.0.x LTS 官方文档、WarpStream 官方架构文档（均于 2026-11 抓取）。少数未逐字核实的细节在「参考资料」末尾单独列出，正文不臆造。

---

## 0. 阅读路线

| 读者 | 建议阅读 | 关注点 |
| --- | --- | --- |
| 初级 / 刚接触 Kafka 生态 | 1.1 ~ 1.2、2.1 ~ 2.2、3.1 ~ 3.2、5.1、6.1 | 组件各自干什么、分层存储和 Share Groups 解决什么问题、四大 MQ 怎么分 |
| 中级 / 日常开发 | 全部，重点 1.3 ~ 1.6、2.3 ~ 2.6、3.3 ~ 3.6、6.2 | Connect offset 管理、Streams changelog/EOS、分层存储配置与读路径、ShareConsumer 可运行示例 |
| 高级 / 准备面试 | 2.5 ~ 2.7、3.3 ~ 3.4、3.7、4.2、第 7 章 | 冷读 purgatory 时序、acquisition lock 与 delivery count 源码、投递计数节流、share group 边界、diskless 与 tiered 的本质区别 |
| 资深 / 做技术选型 | 1.7、2.8、3.7 ~ 3.8、第 4 章、第 5 章、6.2 ~ 6.3 | 成本账本、什么时候不该用 Share Groups、第二套队列是否还需要、升级兼容矩阵 |

目录：

1. 生态全景：broker 之外的组件家族
2. 分层存储（KIP-405）：把冷数据搬出本地盘
3. Share Groups（KIP-932）：原生队列语义
4. Diskless / brokerless 动向（社区动向，非已发布特性）
5. MQ 选型对比：Kafka vs RocketMQ vs RabbitMQ vs Pulsar
6. 版本演进时间线与升级注意事项
7. 高频追问集
8. 参考资料
附：一页速记

---

## 1. 生态全景：broker 之外的组件家族

### 1.1 结论

Apache Kafka 发行版自带的是 **broker + 客户端 + Connect + Streams + MirrorMaker2**；ksqlDB 与 Schema Registry 是 **Confluent 主导的独立项目**，不在 Apache Kafka 仓库里。面试里把「Kafka 生态」说成 Apache 全家桶是常见错误。各组件的定位一句话：

- **Connect**：搬数据（外部系统 ⇄ Kafka），声明式、可水平扩展的 ETL 框架；
- **Streams**：算数据（Kafka → Kafka），嵌入应用的流处理库，无独立集群；
- **ksqlDB**：用 SQL 写 Streams，独立服务器进程，Confluent Community License；
- **Schema Registry**：管契约（Avro/Protobuf/JSON Schema 的版本与兼容性），独立服务；
- **MirrorMaker2**：基于 Connect 的跨集群复制方案。

### 1.2 组件定位对比

| 组件 | 归属 / 许可证 | 部署形态 | 输入 → 输出 | 状态存哪 | 典型场景 |
| --- | --- | --- | --- | --- | --- |
| Connect | Apache Kafka 内置 | 独立 worker 集群（standalone/distributed） | 外部系统 ⇄ Kafka | 内部 topic（见 1.3） | DB CDC 入湖、ES/S3 sink、跨集群镜像 |
| Streams | Apache Kafka 内置（客户端库） | 嵌入业务应用进程 | Kafka → Kafka | 本地 state store + changelog topic | 实时聚合、join、窗口计算 |
| ksqlDB | Confluent 项目（Confluent Community License） | 独立 ksqlDB Server 集群 | Kafka → Kafka（SQL 定义） | 底层复用 Streams 的 store/changelog | 分析师用 SQL 做流处理、物化视图 |
| Schema Registry | Confluent 项目（非 Apache 顶级项目） | 独立服务（多实例 + 主从） | schema 注册/查询 | 内部 topic `_schemas` | 契约治理、序列化兼容性校验 |
| MirrorMaker2 | Apache Kafka 内置（Connect 连接器） | Connect 集群 | Kafka → Kafka（跨集群） | Connect 内部 topic + checkpoint topic | 灾备、聚合多机房数据 |

> 许可证细节（Confluent Community License）为社区通行口径，本轮未抓取许可证原文，见参考资料末尾说明。Aiven 的 Karapace 是 Schema Registry 的 Apache 2.0 兼容替代，选型时若介意许可证可评估。

### 1.3 Connect：声明式数据管道

**结论**：Connect 把「写一个消费者搬数据」变成「提交一个 connector 配置」。它解决的不是吞吐，而是**运维标准化**：offset 管理、失败重试、任务并行、监控全部框架化。

**机制一：source/sink 与任务模型。** Connector 负责切分任务（`Connector#taskConfigs`），Task 负责干活：source 端 `SourceTask#poll` 返回 `SourceRecord` 列表由框架写入 Kafka；sink 端框架把消费到的记录交给 `SinkTask#put`。distributed 模式下多个 worker 组成集群，connector 的 task 被分摊到各 worker，worker 宕机后 task 自动转移。

**机制二：offset 管理是两套。** 这是高频深挖点：

| 内部 topic | 谁写 | 存什么 |
| --- | --- | --- |
| `connect-configs` | worker（经 herder） | connector/task 配置 |
| `connect-status` | worker | connector/task 运行状态 |
| `connect-offsets` | source task | **source 端**读取外部系统的位点（如 MySQL binlog 位点、文件偏移） |
| `__consumer_offsets` | sink task（作为普通 consumer） | **sink 端**消费 Kafka 的位点，走消费组提交协议 |

sink 端本质就是一个消费组，所以 sink 的并行度同样受分区数约束；source 端位点语义由 connector 自己定义（例如 Debezium 的 binlog file+pos）。

**机制三：SMT（Single Message Transform）。** 在 record 进入 Kafka 前/离开 Kafka 后做逐条轻量变换，接口是 `Transformation#apply`（如 `InsertField`、`ReplaceField`、`TimestampConverter`）。SMT 是无状态逐条操作，**不要用它做聚合或查库**——那会阻塞 task 线程。

**机制四：sink 死信队列。** `errors.tolerance=all` + `errors.deadletterqueue.topic.name` 可把处理失败的记录连同错误上下文写入 DLQ topic（源码锚点：`SinkConnectorConfig` 中 `DLQ_PREFIX = "errors.deadletterqueue."`，`connect/runtime/errors/DeadLetterQueueReporter`）。注意 Connect 的配置名是 `errors.deadletterqueue.*`（deadletterqueue 连写），与 Streams 的 `errors.dead.letter.queue.*` 不同，见 1.4。

**机制五：source 端 exactly-once。** KIP-618（3.3 引入）为 source connector 提供事务性写入支持：connector 声明 `ExactlyOnceSupport`，框架用 producer 事务把「source 位点 + 输出记录」原子提交。是否真正端到端 exactly-once 仍取决于外部系统能否与位点原子绑定（如 Debezium + 事务性 outbox）。

**MirrorMaker2**：三个连接器分工——`MirrorSourceConnector` 复制 topic 数据（远程 topic 默认带源集群别名前缀，如 `us-west.orders`）、`MirrorCheckpointConnector` 翻译消费组位点（让下游集群能接着上游的 offset 消费）、`MirrorHeartbeatConnector` 探活。active-passive 灾备与 active-active 双活都靠它，但双活要处理循环复制（靠前缀识别来源）与位点翻译的近似性。

```mermaid
flowchart LR
    subgraph SRC["外部系统"]
        DB["MySQL binlog"]
    end
    subgraph CONN["Connect distributed 集群"]
        W1["worker 1<br/>SourceTask#poll"]
        W2["worker 2<br/>SinkTask#put"]
    end
    DB --> W1
    W1 -->|"SourceRecord（SMT 变换）"| K["Kafka topic"]
    W1 -.->|"source 位点"| CO["connect-offsets"]
    K --> W2
    W2 -->|"消费组提交"| CO2["__consumer_offsets"]
    W2 --> ES["Elasticsearch"]
    W2 -.->|"失败记录 errors.tolerance=all"| DLQ["DLQ topic"]
```

**边界/代价**：Connect 是「至少一次 + 幂等下游」的默认心智；task 数受 worker 数与外部系统分片能力限制；SMT 链过长会拖慢单 task 吞吐；MM2 的位点翻译是近似映射（两集群 offset 不可能逐条对齐），切换消费时要接受少量重复。

**实践/追问**：什么时候自写消费者而不用 Connect？——需要复杂业务逻辑、跨 record 状态、或外部系统没有现成 connector 时。追问方向：sink 端为什么不能突破分区数并行？（因为它就是消费组，见 [consumer-and-rebalance.md](consumer-and-rebalance.md)）

### 1.4 Streams：嵌入应用的流处理库

**结论**：Streams 不是独立集群，而是一个 Java 库——你的应用进程就是流处理节点。它用「拓扑 + state store + changelog」把有状态计算做成了可水平扩展、可故障恢复的形态。

**机制一：拓扑与任务。** 应用定义 `Topology`（source processor → 处理节点 → sink processor），Streams 按输入 topic 分区把拓扑切成 **task**（每个 task 处理一组分区），task 是并行与故障转移的单位；线程（`StreamThread`）执行 task。扩容 = 加应用实例，task 在实例间迁移。

**机制二：state store + changelog。** 本地状态（RocksDB/内存）用于聚合、join、窗口；每个 state store 背后挂一个 **changelog topic**（compact 策略），状态变更先写 changelog 再更新本地 store。实例宕机后，新实例从 changelog 回放恢复状态——这就是「本地状态的容灾靠 Kafka 自身」。standby replica（`num.standby.replicas`）预热副本可缩短恢复时间。

```mermaid
flowchart LR
    IN["输入 topic（N 分区）"] --> T1["task 1<br/>处理 + 本地 state store"]
    IN --> T2["task 2<br/>处理 + 本地 state store"]
    T1 -->|"状态变更"| CL1["changelog topic（compact）"]
    T2 -->|"状态变更"| CL1
    T1 --> OUT["输出 topic"]
    T2 --> OUT
    CL1 -.->|"故障恢复回放"| T2
```

**机制三：窗口与 join。** 窗口（tumbling/hopping/session/sliding）本质是「按时间桶分段的 state store + 保留策略」；stream-stream join 两侧各开一个窗口 store 缓存等待匹配的记录，stream-table join 则查 table 侧的 changelog-backed store。join 的语义边界（乱序、grace period、窗口过期）是面试深挖区。

**机制四：处理保证。** `processing.guarantee` 取 `at_least_once`（默认）或 `exactly_once_v2`（KIP-732，3.0 起替代旧 `exactly_once_beta`）。`exactly_once_v2` 用 producer 事务把「输出记录 + changelog 写入 + offset 提交」原子化，且每个 stream 线程一个 producer（而非旧版每 task 一个），大幅减少 producer 数量。4.4 进一步引入**事务性 state store**（KIP-892，`enable.transactional.statestores` 默认 false）：state store 写入纳入事务，EOS 出错后不再清空并全量重建 state store，故障恢复从全量重建降为只重放未提交写入。事务机制详见 [exactly-once-and-transactions.md](exactly-once-and-transactions.md)。

**机制五：KIP-1071 服务端 rebalance（4.1 EA → 4.2 GA）。** 旧 Streams 复用消费组的客户端 rebalance：成员变更触发全组 stop-the-world 重新分配，大拓扑（成千上万 task）恢复慢。KIP-1071 引入 **streams 专用组协议**：客户端通过 `StreamsGroupHeartbeat` 上报拓扑与任务诉求，**broker 端**（`group-coordinator` 模块的 `StreamsGroup`、`TargetAssignmentBuilder`）计算目标分配并增量下发，客户端侧由 `StreamsRebalanceData`/`DefaultStreamsRebalanceListener` 承接。4.2 官方升级说明原文：「The Streams Rebalance Protocol (KIP-1071) is now production-ready for its core feature set. This broker-driven rebalancing…」。收益：任务迁移增量进行、不再全组停顿；代价：需要 4.2+ broker 与新客户端配合。

**机制六：KIP-1034 死信队列（4.2）。** 配置 `errors.dead.letter.queue.topic.name`（源码：`StreamsConfig` L574）并搭配 `LogAndContinueExceptionHandler`（反序列化失败）或 `LogAndContinueProcessingExceptionHandler`（处理失败，`processing.exception.handler`），失败记录的**原始 key/value** 会被发送到 DLQ topic，并携带错误上下文 header（异常类名、异常消息、堆栈、源 topic/partition/offset）。4.2 分支的 `DeadLetterQueueIntegrationTest` 逐一断言了这些 header。这补齐了 Streams 长期被诟病的「一条脏数据卡死整个 task」问题。

**边界/代价**：Streams 只能 Kafka → Kafka（对外部系统副作用不保证 EOS）；state store 恢复时间与 changelog 大小成正比；窗口/join 的乱序语义需要显式设计；`exactly_once_v2` 增加事务开销与 broker 端事务协调压力。

**实践/追问**：Streams vs Flink？——Streams 胜在零额外集群、与 Kafka 深度集成、部署即应用；Flink 胜在更丰富的时间语义/CEP/多源 sink 与独立资源调度。追问：changelog 为什么用 compact 而不是 delete？（恢复只需要每个 key 的最新值，见 [log-storage-and-index.md](log-storage-and-index.md)）

### 1.5 ksqlDB：SQL 化的 Streams

ksqlDB 底层就是 Streams：`CREATE STREAM … AS SELECT`（CSAS）/`CREATE TABLE … AS SELECT`（CTAS）生成持久化查询（persistent query），在 ksqlDB Server 集群里以 Streams 应用形式运行；pull query 则像查数据库一样查物化视图（交互式查询，走 state store 的交互式查询接口）。定位：让不写 Java 的分析师做流处理。边界：它是 Confluent Community License 项目，**不是 Apache Kafka 的一部分**；能力受 Streams 语义约束（例如 join/窗口限制同样存在）；生产部署需要独立集群与容量规划。

### 1.6 Schema Registry：契约治理

**结论**：Schema Registry 把「消息长什么样」从口头约定变成可校验、可演进的契约。producer 序列化时注册/获取 schema id 并写入消息前缀（Confluent 线格式：magic byte + 4 字节 schema id），consumer 按 id 拉 schema 反序列化。支持 **Avro / Protobuf / JSON Schema** 三种格式。

兼容性策略（针对同一 subject 的新旧 schema）：

| 策略 | 含义 | 典型用途 |
| --- | --- | --- |
| `BACKWARD`（默认） | 新 schema 可读旧数据 | 先升级 consumer |
| `BACKWARD_TRANSITIVE` | 新 schema 可读所有历史版本数据 | 长保留 topic |
| `FORWARD` | 旧 schema 可读新数据 | 先升级 producer |
| `FORWARD_TRANSITIVE` | 所有历史 schema 可读新数据 | 同上，更严格 |
| `FULL` / `FULL_TRANSITIVE` | 双向兼容 | 升级顺序不可控 |
| `NONE` | 不校验 | 开发期 |

**边界/代价**：Schema Registry 是独立服务，挂了会影响新 schema 注册（客户端有缓存，已注册 schema 的读写可继续）；`_schemas` topic 是它的唯一事实来源；兼容性策略选错会导致演进被拒或运行时反序列化失败。它同样不是 Apache 项目。

### 1.7 场景选型：什么场景用哪个

| 需求 | 首选 | 理由 |
| --- | --- | --- |
| DB → 数仓/ES/S3 同步 | Connect（+ Debezium 等） | 位点/重试/并行框架化，别自写消费者 |
| Kafka → Kafka 实时聚合/join | Streams | 无额外集群，EOS 与 changelog 容灾 |
| 分析师 SQL 流处理 | ksqlDB | 降低门槛；接受许可证与独立运维 |
| 多团队消息契约 | Schema Registry | 兼容性校验 + 演进治理 |
| 跨集群灾备/聚合 | MirrorMaker2 | 位点翻译 + 心跳探活 |
| 无序任务队列、独立记录处理 | Share Groups（4.2+，见第 3 章） | 原生队列语义，免第二套 MQ |
| 复杂路由/延迟消息/事务消息 | 见第 5 章选型 | Kafka 本体不原生提供 |

---

## 2. 分层存储（KIP-405）：把冷数据搬出本地盘

### 2.1 结论

分层存储把每个分区的日志拆成 **local tier（broker 本地盘）+ remote tier（对象存储/HDFS）**：热数据留在本地吃 page cache 与零拷贝，冷数据由 broker 后台上传到远程存储，**topic 的总保留期可以远超本地盘容量**。3.6 early access，**3.9 GA**；4.x 仅 KRaft 模式可用。它改变的是「保留多久」的成本结构，不改变 Kafka 的复制与提交协议。

### 2.2 动机：存储计算耦合的三个痛点

1. **长保留成本**：保留 30 天就要 30 天 × RF 的本地盘；日志流场景数据量大、访问却集中在最近几小时。
2. **扩容搬数据慢**：加 broker 做分区重分配要复制全量本地段，TB 级分区迁移以小时计，期间还吃网络与磁盘 IO。
3. **弹性差**：本地盘把「存多少」和「算多少」绑死，无法独立扩存储。

分层存储的解法：本地只留 `local.retention.ms/bytes` 圈定的热数据，其余交给廉价对象存储；扩容时新副本只需从远程拉元数据与辅助状态，不必搬全量历史段（见 2.5 follower 路径）。

### 2.3 架构：两个插件接口 + 一个元数据 topic

```mermaid
flowchart TB
    P["Producer"] --> L["Leader 本地层<br/>日志段 + 索引（page cache 加速 tail read）"]
    L -->|"RLMTask#copyLogSegmentsToRemote"| RSM["RemoteStorageManager（插件）<br/>copyLogSegmentData / fetchLogSegment / deleteLogSegmentData"]
    RSM --> OS["对象存储 / HDFS（远程层）<br/>retention.ms/bytes 管辖总保留"]
    L -->|"段生命周期事件"| RLMM["RemoteLogMetadataManager<br/>默认 TopicBasedRemoteLogMetadataManager"]
    RLMM --> MT["__remote_log_metadata<br/>50 分区 / RF 3 / retention.ms=-1"]
    C1["Consumer tail read"] --> L
    C2["Consumer 冷读 / backfill"] -->|"ReplicaManager#processRemoteFetch"| RSM
    F["Follower 副本"] -->|"本地段缺失时构建辅助状态"| RSM
```

**RemoteStorageManager（RSM）** 负责段数据与索引的搬运，接口方法（`storage/api` 模块，4.2 源码核实）：

```java
// org.apache.kafka.server.log.remote.storage.RemoteStorageManager（4.2 分支）
Optional<CustomMetadata> copyLogSegmentData(RemoteLogSegmentMetadata metadata, LogSegmentData data); // L95
InputStream fetchLogSegment(RemoteLogSegmentMetadata metadata, int startPosition);                  // L109
InputStream fetchLogSegment(RemoteLogSegmentMetadata metadata, int startPosition, int endPosition); // L124
InputStream fetchIndex(RemoteLogSegmentMetadata metadata, IndexType indexType);                     // L140
void deleteLogSegmentData(RemoteLogSegmentMetadata metadata);                                       // L154
```

`IndexType` 枚举覆盖 Offset/Timestamp/ProducerSnapshot/Transaction/LeaderEpoch 五类索引。KIP 要求 copy/delete **幂等**（重试可覆盖、删除不存在的资源不报错）。**Apache 发行版不内置 S3/HDFS 实现**，RSM 插件来自外部仓库（如社区 S3 插件），这是落地时的第一个依赖项。

**RemoteLogMetadataManager（RLMM）** 负责段元数据的**强一致**管理（RSM 的数据面因此可以最终一致）：默认实现 `TopicBasedRemoteLogMetadataManager` 把元数据事件写进内部 topic **`__remote_log_metadata`**（默认 50 分区、RF 3、`retention.ms=-1`，配置 `remote.log.metadata.topic.num.partitions` / `remote.log.metadata.topic.replication.factor` / `remote.log.metadata.topic.retention.ms`）。段状态机：`COPY_SEGMENT_STARTED → COPY_SEGMENT_FINISHED`、`DELETE_SEGMENT_STARTED → DELETE_SEGMENT_FINISHED`。

**关键约束**：`__remote_log_metadata` 的保留期必须**大于**集群中任何分层 topic 的最大保留期——元数据先于数据过期会导致远程段「找不到也删不掉」。

### 2.4 配置示例

```properties
# ---- broker（server.properties，KRaft 模式）----
remote.log.storage.system.enable=true
# RSM 插件实现类（外部依赖，Apache 发行版不内置）
remote.log.storage.manager.class.name=com.example.kafka.tiered.S3RemoteStorageManager
# 使用默认 RLMM 时必填：用于连接本集群读写 __remote_log_metadata
remote.log.metadata.manager.listener.name=PLAINTEXT
# 远程索引本地缓存上限（默认 1024 MB）
remote.log.index.file.cache.total.size.mb=1024
```

```bash
# ---- topic 级：创建时开启（3.9 起可按 KIP-950 动态禁用，见 2.7）----
# retention.ms=2592000000 即总保留 30 天（本地+远程）
# local.retention.ms=259200000 即本地只留 3 天
bin/kafka-topics.sh --bootstrap-server localhost:9092 --create \
  --topic events --partitions 12 --replication-factor 3 \
  --config remote.storage.enable=true \
  --config retention.ms=2592000000 \
  --config local.retention.ms=259200000
```

配置关系一句话：**`retention.ms/bytes` 管总保留（本地+远程），`local.retention.ms/bytes` 管本地保留，且 local 的有效值必须 ≤ 总保留值**。未设 local 时回落到 `log.retention.ms/bytes`；显式设 `-2` 表示「跟随总保留」（不设独立本地保留），`-1` 表示本地不限制。注意启用 `remote.log.copy.disable`（KIP-950，远端只读）后本地保留策略不再生效，需要提前对齐 `local.retention.*`，否则本地盘可能涨满。

### 2.5 读路径：tail read 与冷读是两条完全不同的路

**结论**：追新数据的消费者（tail read）始终走本地层 + page cache，分层存储对它们**几乎零影响**；只有读早于本地层起点的 offset（backfill、故障恢复、新消费组从头消费）才触发远程读。

冷读时序（源码锚点：`ReplicaManager#fetchMessages` L1676 → `#processRemoteFetch` L1616 → `RemoteLogManager#asyncRead` L1962）：

```mermaid
sequenceDiagram
    participant C as Consumer
    participant RM as ReplicaManager
    participant RLM as RemoteLogManager
    participant RSM as RemoteStorageManager
    participant OS as 对象存储
    C->>RM: FetchRequest（offset 早于 local-log-start-offset）
    RM->>RM: 本地读返回 OffsetOutOfRange，生成 RemoteStorageFetchInfo
    RM->>RLM: processRemoteFetch → asyncRead（提交到远程 fetch 线程池）
    RLM->>RLM: 查 RLMM 元数据 + offset index 定位 startPosition/endPosition
    RLM->>RSM: fetchLogSegment(metadata, startPosition, endPosition)
    RSM->>OS: range GET
    OS-->>RSM: 字节流
    RSM-->>RLM: InputStream
    RLM-->>RM: RemoteLogReadResult，完成 delayedRemoteFetchPurgatory
    RM-->>C: FetchResponse
```

三个工程细节：

- **RemoteFetchPurgatory**：远程读是异步的，请求挂在 `delayedRemoteFetchPurgatory`（`ReplicaManager` L246）里等结果或超时，不阻塞网络线程；远程存储暂时不可用时按指数退避重试直到原 fetch 超时，并可能返回 `TIERED_STORAGE_NOT_AVAILABLE` 错误。
- **远程索引缓存**：offset/timestamp 等索引下载到本地 `remote-log-index-cache` 目录（上限 `remote.log.index.file.cache.total.size.mb`，默认 1024 MB），避免每次冷读都拉索引。
- **follower 路径**：follower 只复制 leader 本地仍存在的段（4.2 及以前行为）；请求的 offset 已下沉时 leader 返回 `OFFSET_MOVED_TO_TIERED_STORAGE`，follower 用 `ListOffsets` 的 `EARLIEST_LOCAL_TIMESTAMP`（-4）拿到 earliest local offset，进入 `BuildingRemoteLogAuxState` 状态从远程构建 leader epoch sequence 与 producer snapshot 等辅助状态，再回到 `Fetching`。**复制起点是 local-log-start-offset 而不是 last-tiered-offset**——这正是「扩容不必搬全量历史」的来源。**4.3 起新增 broker 动态配置 `follower.fetch.last.tiered.offset.enable`（默认 false）**：开启后，没有本地数据的新副本可以直接从 leader 的**最早待上传 tiered offset** 起拉，不必重拉已下沉远程的数据——注意这是拉取起点的前移，不是 follower 直读对象存储。副本追赶因此进一步与 leader 本地盘解耦。副本协议细节见 [replication-and-isr.md](replication-and-isr.md)。

### 2.6 写路径与保留清理

leader 的 `RLMTask`（`RemoteLogManager` L804）周期执行两类任务：

- `#copyLogSegmentsToRemote`（L932）：把已滚动、不再活跃且超出本地保留的段上传远程，先写 `COPY_SEGMENT_STARTED` 元数据，上传成功后写 `COPY_SEGMENT_FINISHED`，随后本地段才可被清理；
- `#cleanupExpiredRemoteLogSegments`（L1255）：按**总保留**（`retention.ms/bytes`）清理远程过期段，写 `DELETE_SEGMENT_*` 元数据并调 RSM 删除。

**4.4 增强**：KIP-1241 引入 `remote.copy.lag.bytes/ms`，允许段在落后指定位移/时间阈值后再上传远程（延迟上传），降低冗余。

删除 topic 时：controller 先让所有副本离线，再通过 RLMM 发布 `DELETE_PARTITION_MARKED`；远程段清理是**异步事件驱动**的（`DELETE_PARTITION_STARTED → … → DELETE_PARTITION_FINISHED`），由 RLMM 实现按自身的回调节奏推进，不保证同步完成。借助 KIP-516 的 topic UUID，远程清理**不阻塞同名 topic 重建**。

### 2.7 限制与代价

| 限制 | 说明 | 工程影响 |
| --- | --- | --- |
| 不支持 compacted topic | KIP 原文「Compacted topics will not have remote storage support」；开启后也不能把 cleanup.policy 从 delete 改成 compact | `__consumer_offsets`、changelog、KV 表类 topic 用不了 |
| 仅 KRaft | topic 级开关只在 KRaft 模式可用（4.x 天然满足） | ZK 老集群先迁移，见 [kraft-and-controller.md](kraft-and-controller.md) |
| topic 级可禁用（3.9 起 KIP-950） | 3.9 前 `remote.storage.enable=true` 是单行道（KIP-405 早期原文「You can not disable this config once it is enabled」）；3.9 起 KRaft 模式可动态禁用/再启用：`remote.storage.enable=true + remote.log.copy.disable=true`（远端只读、停拷贝），或 `remote.storage.enable=false + remote.log.delete.on.disable=true`（删除远端数据）；集群级禁用须先对全部分层 topic 执行禁用 | 试点可回退，但禁用/只读后要复核本地保留与远程数据处置 |
| JBOD（3.8 起支持） | 早期 EA 版不支持多 log 目录；3.8 起分层存储可与 JBOD 共存（官方 3.9 升级页 3.8 notable changes 原文） | 4.x 基线无此限制 |
| 冷读延迟 | 远程 range GET + 索引定位，毫秒级变几十~几百毫秒 | 延迟敏感消费者必须保证 tail read；backfill 要限速 |
| 远程存储可用性成为新依赖 | 对象存储抖动 → 冷读失败/重试 | 监控 `TIERED_STORAGE_NOT_AVAILABLE`、远程 fetch 线程池积压 |
| 元数据 topic 保留期约束 | `__remote_log_metadata` retention 必须大于最长 topic 保留 | 默认 -1 最稳；调小会埋雷 |
| 删除是异步的 | topic 删除后远程数据由 RLMM 的删除事件异步清理，不保证立即完成 | 合规「立即删除」场景要额外流程 |

### 2.8 收益账本（估算示例）

设每天写入 1 TB、RF=3、总保留 30 天：

| 方案 | 本地盘 | 远程存储 | 说明 |
| --- | --- | --- | --- |
| 纯本地 | 1 TB × 30 × 3 = **90 TB** | 0 | 还要为峰值与重分配预留余量 |
| 分层（本地 3 天） | 1 TB × 3 × 3 = **9 TB** | ≈ 1 TB × 30 = **30 TB** | 远程层只存**一份**：对象存储自身多副本/EC 保证持久性，不再需要 Kafka RF=3 |

本地盘下降约 90%，且远程层单价远低于本地 SSD、扩容不再搬历史段。**代价**要算全：对象存储请求费（冷读频繁时 GET 费用可观）、跨 AZ/出网流量费、冷读延迟、RSM 插件运维。数字为量级估算，非官方基准；真实收益取决于读写比与保留曲线。

**实践/追问**：追问「分层存储能不能替代备份/跨集群复制？」——不能。它解决单集群保留成本，不解决集群级灾难恢复（MM2/跨集群复制仍是另一件事）。追问「为什么 compacted topic 不支持？」——compact 的语义是「按 key 保留最新值」，需要随时读任意历史段做合并，与「冷段下沉、本地只留热段」的模型冲突。

---

## 3. Share Groups（KIP-932）：原生队列语义

### 3.1 结论

Share Groups 是 Kafka 4.x 新增的**组类型**（与 consumer group 并列；4.2 还有 KIP-1071 引入的 streams group）：同一分区可以被组内**多个成员并发消费**，broker 逐条管理记录的获取锁与确认状态，提供 **at-least-once 的队列语义**。版本线：**4.0 early access → 4.1 preview（`share.version=1` feature flag）→ 4.2（2026-02）生产可用 → 4.4（2026-10-22）原生 DLQ（KIP-1191，`share.version=2`）**。它不保证分区内处理顺序——这是用顺序换并行度的明确交易。

### 3.2 动机：consumer group 的三个天花板

1. **并行度 ≤ 分区数**：消费组里一个分区同一时刻只归一个成员，10 个分区最多 10 个并发消费者；想加并行只能加分区，而分区数牵动存储、rebalance、端到端延迟（见 [producer-and-partitioning.md](producer-and-partitioning.md)）。
2. **head-of-line blocking**：分区内严格顺序意味着一条「毒消息」或一个慢任务会卡住整个分区后续所有记录；任务型负载（每条记录独立处理、耗时方差大）被迫为顺序付出吞吐代价。
3. **双套消息系统运维成本**：很多团队因此同时运维 Kafka（日志流）+ RabbitMQ/RocketMQ（任务队列），两套集群、两套监控、两套客户端心智。

Share Groups 的目标就是把第 3 点里的「第二套队列」收回 Kafka 本体。

### 3.3 机制：share coordinator + 记录级状态机

**架构角色**：每个 share group 由一个 **share coordinator**（broker 上的 `ShareCoordinatorShard`，独立 `share-coordinator` 模块）管理，状态持久化到内部 topic **`__share_group_state`**：

- 默认 **50 分区**（`share.coordinator.state.topic.num.partitions`）、**RF 3**（`share.coordinator.state.topic.replication.factor`）、**min ISR 2**（`share.coordinator.state.topic.min.isr`）——4.2 源码 `ShareCoordinatorConfig` L35–46 核实；
- **不 compact**，cleanup.policy=delete 且 `retention.ms=-1`；空间靠 coordinator 定期写 **ShareSnapshot**（全量快照）+ **ShareUpdate**（增量）并自行裁剪旧记录（`ShareCoordinatorShard#snapshotColdPartitions`、`share.coordinator.snapshot.update.records.per.snapshot` 默认 500）；
- 记录 key 为 `(group, topicId, partition)`，带 StateEpoch/SnapshotEpoch 与 leader epoch，用于 fence 过期的 share-partition leader；
- **少于 3 个 broker 的集群**必须先把 `share.coordinator.state.topic.replication.factor` 与 `share.coordinator.state.topic.min.isr` 调成 1（4.2 官方升级说明原文要求），否则内部 topic 创建失败。

**记录状态机**（每个 share-partition 内逐条维护）：

```mermaid
stateDiagram-v2
    [*] --> Available: 记录进入 share-partition 范围
    Available --> Acquired: ShareFetch 获取，delivery count +1，启动 acquisition lock
    Acquired --> Acquired: RENEW 续锁（不增加 delivery count）
    Acquired --> Acknowledged: ACCEPT（处理成功）
    Acquired --> Available: RELEASE / 锁超时 / 成员离开（未达上限）
    Acquired --> Archived: REJECT（不可处理）
    Acquired --> Archived: 达到投递上限后仍失败
    Acknowledged --> Archived: SPSO 推进越过该 offset
    Archived --> [*]: 不再投递（字节仍留在日志中）
```

关键概念：

- **SPSO（share-partition start offset）**：所有早于 SPSO 的记录都已 Archived；SPSO 随「连续前缀被确认/归档」推进。**SPEO（end offset）** 受 HW（read_uncommitted）或 LSO（read_committed）约束。
- **acquisition lock**：记录被某成员获取后加锁，默认 **30 秒**（broker `group.share.record.lock.duration.ms=30000`，组级 `share.record.lock.duration.ms` 可覆盖，允许范围 15000~60000）。锁内其他成员拿不到这条记录；锁超时自动释放回 Available。每个 share-partition 的在途锁总数受 `group.share.partition.max.record.locks`（默认 **2000**，范围 100~10000）限制——**没有「最大队列深度」，只有「最大在途记录数」**。
- **delivery count**：每次 acquire +1（源码 `SharePartition#acquire` 中 `tryUpdateState(RecordState.ACQUIRED, DeliveryCountOps.INCREASE, maxDeliveryCount, memberId)`），默认上限 **5**（`group.share.delivery.count.limit=5`，范围 2~10）。达到上限后仍失败（RELEASE/锁超时）→ **Archived，永不再投递**——单条毒消息不会卡死整个分区。注意 delivery count 是**近似计数**（状态持久化非 exactly-once），用途是防毒而非精确审计。
- **逐条确认**：`ACCEPT`（成功）/`RELEASE`（瞬时失败，放回重投）/`REJECT`（永久失败，直接归档）/`RENEW`（4.2 新增，KIP-1222：续锁但不完成、不增加 delivery count）。

**fetch/ack 全链路**（源码锚点均为 4.2 分支）：

```mermaid
sequenceDiagram
    participant C as KafkaShareConsumer
    participant B as Broker（KafkaApis）
    participant SP as SharePartition
    participant SC as ShareCoordinatorShard
    participant T as __share_group_state
    C->>B: ShareFetchRequest
    B->>SP: handleShareFetchRequest → SharePartitionManager#fetchMessages → SharePartition#acquire
    SP->>SP: tryUpdateState(ACQUIRED, INCREASE) + scheduleAcquisitionLockTimeout
    SP-->>C: AcquiredRecords（firstOffset/lastOffset/deliveryCount）
    C->>C: 处理记录；acknowledge(record, type) 只更新本地状态
    C->>B: ShareAcknowledgeRequest（commitSync/commitAsync/下次 poll 触发）
    B->>SP: handleShareAcknowledgeRequest → SharePartitionManager#acknowledge → SharePartition#acknowledge
    SP->>SC: Persister#writeState（DefaultStatePersister）
    SC->>T: ShareSnapshot / ShareUpdate
    SC-->>C: 确认结果（每分区一个错误码，批内确认原子）
```

`SharePartition#acquire` 的核心片段（`core/src/main/java/kafka/server/share/SharePartition.java` L1988–2004，节选）：

```java
InFlightState updateResult = offsetState.getValue().tryUpdateState(
    RecordState.ACQUIRED, DeliveryCountOps.INCREASE, maxDeliveryCount, memberId);
if (updateResult == null || updateResult.state() != RecordState.ACQUIRED) {
    continue;   // 状态已被其他成员/锁超时改变，跳过
}
// 为这条记录调度获取锁超时任务
AcquisitionLockTimerTask acquisitionLockTimeoutTask =
    scheduleAcquisitionLockTimeout(memberId, offsetState.getKey(), offsetState.getKey());
offsetState.getValue().updateAcquisitionLockTimeoutTask(acquisitionLockTimeoutTask);
offsetAcquiredRecords.add(new AcquiredRecords()
    .setFirstOffset(offsetState.getKey()).setLastOffset(offsetState.getKey())
    .setDeliveryCount((short) offsetState.getValue().deliveryCount()));
```

### 3.4 投递计数节流：毒消息隔离的源码证据（KIP-932 本体）

4.2 的另一个增强是**毒消息批量节流**：当某条记录的 delivery count 达到节流阈值后，broker 会**指数级缩小**返回批量，把反复失败的记录逐步「隔离」出来单独投递，避免一条坏记录把整批记录的 delivery count 一起推高。这套机制属于 **KIP-932 本体的实现**（不要与 KIP-1224 混淆——KIP-1224 是协调器的自适应 `append.linger.ms`，KIP-1206 才引入 `share.acquire.mode` 严格批量）。源码注释与实现（`SharePartition.java` L1969–1986）：

```java
// When record delivery count reach the throttle threshold, progressively reduce batch size to isolate records.
// Example:
//   - maxDeliveryCount = 6, throttleRecordsDeliveryLimit = 3, batch size = 500
//   - deliveryCount = 3: maxFetchRecords = 500 >> (3 - 3 + 1) = 250
//   - deliveryCount = 4: maxFetchRecords = 500 >> (4 - 3 + 1) = 125
if (recordDeliveryCount >= throttleRecordsDeliveryLimit && maxFetchRecordsWhileThrottledRecords < 0) {
    maxFetchRecordsWhileThrottledRecords = Math.max(1,
        (long) inFlightBatch.offsetState().size() >> (recordDeliveryCount - throttleRecordsDeliveryLimit + 1));
    hasThrottledRecord = true;
}
```

配套逻辑（L1965、L2008）：**最后一次投递机会的记录会被单独投递**（`recordDeliveryCount == maxDeliveryCount - 1` 时截断当前批；`deliveryCount == maxDeliveryCount` 时交付后立即 break），确保它失败归档时不连累同批其他记录。客户端侧还有 `share.acquire.mode`（4.2，KIP-1206，`ConsumerConfig` L386）：`batch_optimized`（默认，允许超出 `max.poll.records` 以对齐批边界）/ `record_limit`（严格不超过 `max.poll.records`）。

### 3.5 可运行示例（4.2 API）

**启用（broker 侧，一次性）**：

```bash
# 4.2 官方升级说明：用 feature flag 启用 share groups
bin/kafka-features.sh --bootstrap-server localhost:9092 upgrade --feature share.version=1

# 4.4 起：升级到 share.version=2 启用原生 DLQ（KIP-1191，见 3.7）
bin/kafka-features.sh --bootstrap-server localhost:9092 upgrade --feature share.version=2

# 少于 3 broker 的集群先在 server.properties 设置：
#   share.coordinator.state.topic.replication.factor=1
#   share.coordinator.state.topic.min.isr=1

# 观察与调试（4.2+ 工具）
bin/kafka-share-groups.sh --bootstrap-server localhost:9092 --list
bin/kafka-console-share-consumer.sh --bootstrap-server localhost:9092 --topic orders --group orders-share
```

> `group.share.enable` 在 `ShareGroupConfig` 中是 `defineInternal` 的内部配置（默认 false），用户侧启用路径以官方升级说明的 feature flag 为准。

**显式逐条确认（生产推荐姿势）**——与官方 `KafkaShareConsumer` javadoc 示例同构：

```java
import org.apache.kafka.clients.consumer.*;
import java.time.Duration;
import java.util.*;

Properties props = new Properties();
props.setProperty("bootstrap.servers", "localhost:9092");
props.setProperty("group.id", "orders-share");
props.setProperty("key.deserializer", "org.apache.kafka.common.serialization.StringDeserializer");
props.setProperty("value.deserializer", "org.apache.kafka.common.serialization.StringDeserializer");
props.setProperty("share.acknowledgement.mode", "explicit");   // 默认 implicit，生产建议 explicit

try (KafkaShareConsumer<String, String> consumer = new KafkaShareConsumer<>(props)) {
    consumer.subscribe(List.of("orders"));
    while (true) {
        ConsumerRecords<String, String> records = consumer.poll(Duration.ofMillis(1000));
        for (ConsumerRecord<String, String> record : records) {
            try {
                process(record);                                   // 业务处理（幂等！）
                consumer.acknowledge(record, AcknowledgeType.ACCEPT);
            } catch (TransientException e) {
                consumer.acknowledge(record, AcknowledgeType.RELEASE); // 瞬时错误：放回重投
            } catch (Exception e) {
                consumer.acknowledge(record, AcknowledgeType.REJECT);  // 永久错误：归档，不再投递
            }
        }
        consumer.commitSync();   // acknowledge 只改本地状态，commit 才把确认发给 broker
    }
}
```

要点：`acknowledge()` 是**本地操作**，`commitSync()`/`commitAsync()`（或下一次 `poll`）才真正提交；`commitSync()` 返回 `Map<TopicIdPartition, Optional<KafkaException>>`，**每个分区一个错误码**（批内确认原子）。`close()` 会尝试提交未决确认并释放剩余在途记录。

**长任务：RENEW 续锁模式**（处理时长可能超过 30 秒锁时长时；模式示意，与官方 javadoc 示例同构，`done`/`failed` 代表业务判定，工作线程调度略）：

```java
props.setProperty("share.acknowledgement.mode", "explicit");
props.setProperty("share.acquire.mode", "record_limit");
props.setProperty("max.poll.records", "1");

KafkaShareConsumer<String, String> consumer = new KafkaShareConsumer<>(props);
consumer.setAcknowledgementCommitCallback((offsets, exception) -> {
    if (exception != null) {
        // 确认失败（如锁已过期）：取消对应 offset 的业务处理，避免重复副作用
    }
});
consumer.subscribe(List.of("orders"));
Map<Long, ConsumerRecord<String, String>> processing = new HashMap<>();

while (true) {
    ConsumerRecords<String, String> records = consumer.poll(Duration.ofMillis(1000));
    int timeToWaitMs = consumer.acquisitionLockTimeoutMs().getOrElse(10000) / 2; // 半程续锁
    for (ConsumerRecord<String, String> record : records) {
        if (processing.put(record.offset(), record) == null) {
            // 把 record 交给工作线程开始处理
        }
        if (/* 处理成功 */ done(record)) {
            consumer.acknowledge(record, AcknowledgeType.ACCEPT);
            processing.remove(record.offset());
        } else if (/* 处理永久失败 */ failed(record)) {
            consumer.acknowledge(record, AcknowledgeType.REJECT);
            processing.remove(record.offset());
        } else {
            consumer.acknowledge(record, AcknowledgeType.RENEW);  // 仍在处理：续锁，不增 delivery count
        }
    }
}
```

RENEW 的代价（官方 javadoc 明确警告）：续锁中的记录会**持续占用在途名额**，影响整个 share group 的投递进度；分区 leader 切换或连接断开时当前投递尝试直接结束。只应在「处理时长确实超过锁时长」时使用。

### 3.6 与 consumer group 对比

| 维度 | consumer group（classic / KIP-848） | share group（KIP-932） |
| --- | --- | --- |
| 分区归属 | 一个分区同一时刻独占给一个成员 | 一个分区可被多个成员**共享** |
| 并行度上限 | ≤ 分区数 | 可超过分区数（受 `group.share.max.size`、每分区在途锁数约束） |
| 顺序 | 分区内严格有序 | **单批内**按 offset 递增；跨批/重投递不保证；处理顺序整体无序 |
| 位点模型 | 每组每分区一个 committed offset | SPSO + **逐条记录状态**（Available/Acquired/Acknowledged/Archived） |
| 确认粒度 | 批（offset 提交） | 逐条（ACCEPT/RELEASE/REJECT/RENEW） |
| 投递语义 | at-least-once；配合事务可 EOS | **at-least-once**；确认不能纳入 producer 事务 |
| 毒消息处理 | 卡住分区或靠业务跳过 | delivery count 上限 + 归档 + 自适应批量隔离 |
| rebalance | classic 全量 / KIP-848 增量协作 | 无经典 rebalance；成员增减只调整 fetch 分配，组状态仅 EMPTY/STABLE/DEAD |
| 静态成员 / 手动 assign | 支持 | **不支持**（`ShareConsumerConfig` 明确拒绝 `group.instance.id` 等配置） |
| 事务隔离 | 客户端 `isolation.level` | **组级** `share.isolation.level`（默认 read_uncommitted；read_committed 下开放事务阻塞 SPEO） |
| 适用 | 有序流、流处理、CDC 下游 | 任务队列、独立记录处理、耗时方差大的工作负载 |

KIP-848 消费组协议细节见 [consumer-and-rebalance.md](consumer-and-rebalance.md)。

### 3.7 边界：什么时候不该用

1. **有序流处理**：需要分区内顺序（CDC、状态机、按 key 聚合）时不要用——官方升级说明原文：「Use share groups in cases where records are processed one at a time, rather than as part of an ordered stream.」
2. **需要 EOS 事务绑定**：share group 的确认没有 `sendOffsetsToTransaction` 等价物，无法与输出 producer 事务原子绑定；要 exactly-once 副作用只能靠业务幂等。
3. **原生 DLQ 有版本门槛（4.4 已落地）**：KIP-1191 在 4.4 实现——`share.version` 升级到 2 后，**被释放且超过 max delivery count 的记录、或被 REJECT 的记录**进入 DLQ。相关动态配置：`errors.deadletterqueue.topic.name`（指定 DLQ topic）、`errors.deadletterqueue.auto.create.topics.enable`（是否自动创建 DLQ topic）、`errors.deadletterqueue.group.enable`（组级 DLQ 开关）、`errors.deadletterqueue.topic.name.prefix`（DLQ topic 名前缀）、`errors.deadletterqueue.copy.record.enable`（是否复制原始记录到 DLQ）。**4.4 之前或未升级 `share.version=2` 时**，归档只是「不再投递给本组」，记录字节仍在日志里，其他组照常可读；要死信留档/重驱，需业务侧自建（REJECT 前把记录发到 DLQ topic）。**注意 DLQ 默认关闭、需显式开启**：`errors.deadletterqueue.topic.name` 组级默认为空，`errors.deadletterqueue.group.enable` 默认 false（配置在 DLQ topic 上），`errors.deadletterqueue.topic.name.prefix` 默认 `dlq.`，`errors.deadletterqueue.auto.create.topics.enable` 默认 false——升级到 4.4 并升 `share.version=2` 只是具备能力，不会自动产生 DLQ。
4. **滚动重启敏感场景**：RELEASE、锁超时、成员离开、**分区 leader 切换**（含滚动升级的每一步）都算一次失败投递。delivery count 上限默认 5，长滚动升级 + 小上限可能把正常记录误归档——社区经验是必须扛滚动重启的组保持上限 ≥5。
5. **read_committed 的进度阻塞**：组级隔离级别下，一个开放事务会阻塞整个 share group 的 SPEO 推进（4.0 EA 时 read_committed 尚未实现，4.2 已支持）。
6. **delivery count 是近似值**：不要拿它做精确计费/审计。

### 3.8 版本与配置速查

| 版本 | 状态 | 关键点 |
| --- | --- | --- |
| 4.0 | early access | 机制落地，不建议生产 |
| 4.1 | preview | `share.version=1` feature flag |
| 4.2（2026-02） | **生产可用** | RENEW（KIP-1222）、协调器自适应 linger（KIP-1224）、严格批量上限 `share.acquire.mode`（KIP-1206）、lag 指标（KIP-1226） |
| 4.3（2026-05-22） | 持续演进 | 组级动态配置扩展（KIP-1240，官方 4.3.0 公告） |
| 4.4（2026-10-22） | **DLQ 落地** | KIP-1191：`share.version=2` 后启用，超限被释放/REJECT 的记录进入 DLQ；KIP-1323 share group offset 从文件初始化 |

三层配置（4.2 源码核实）：

| 层 | 配置 | 默认 | 说明 |
| --- | --- | --- | --- |
| broker | `group.share.record.lock.duration.ms` | 30000 | 获取锁时长（broker 级取值范围 1000~3600000；组级覆盖 `share.record.lock.duration.ms` 的默认上下界为 15000~60000） |
| broker | `group.share.delivery.count.limit` | 5 | 投递上限（2~10） |
| broker | `group.share.partition.max.record.locks` | 2000 | 每 share-partition 在途锁上限（100~10000） |
| broker | `share.coordinator.state.topic.replication.factor` / `.min.isr` | 3 / 2 | 小集群调 1 |
| broker | `group.share.persister.class.name` | `DefaultStatePersister` | 状态持久化插件 |
| 组级（`kafka-configs --entity-type groups`） | `share.record.lock.duration.ms` / `share.session.timeout.ms` / `share.heartbeat.interval.ms` / `share.auto.offset.reset` / `share.isolation.level` | 30000 / 45000 / 5000 / latest / read_uncommitted | 动态覆盖 |
| 客户端 | `share.acknowledgement.mode` | implicit | explicit 需逐条 acknowledge |
| 客户端 | `share.acquire.mode` | batch_optimized | record_limit 严格限制批量 |

**实践/追问**：追问「share group 成员崩溃，在途记录怎么办？」——锁超时（默认 30s）后自动回 Available，delivery count 已在 acquire 时 +1，下次投递给任意成员；不需要等 rebalance。追问「为什么不支持静态成员？」——share group 没有分区独占权，成员身份只影响 fetch 分配，静态成员解决的「重启不触发 rebalance」问题在这里不存在。

---

## 4. Diskless / brokerless 动向（社区动向，非已发布特性）

> **状态声明**：本章内容是社区设计方向与商业产品对照，**不是 Apache Kafka 已发布特性**。截至本文基线（4.4），Kafka 本体仍要求 broker 本地盘。

### 4.1 KIP-1150 的状态

- **2026-03-02 被接受为 umbrella/motivational KIP**（Diskless Topics），**未实现**；
- 具体设计拆到后续 KIP：KIP-1163/1164 仍在讨论，KIP-1165（Object Consolidation）已因 KIP-1163 设计变更而废弃；
- **截至 4.4 仍不可用**。面试里说「Kafka 已经支持无盘 topic」是错误的。

### 4.2 设计方向与本质区别

方向：**leaderless + 写路径直达对象存储**——produce 请求由任意无状态节点接收，数据直接写对象存储（配合后台 compaction），元数据走独立控制面；不再需要 broker 间跨 AZ 复制，本地盘退化为缓存（不再是事实源，上游设计仍需少量本地盘做缓存）。代价是**尾延迟**：对象存储 PUT 的延迟与请求成本决定了不可能像本地盘那样每批毫秒级落盘，必须在「批量攒写省请求费」与「端到端延迟」之间折中。

与分层存储的本质区别（高频追问）：

| 维度 | 分层存储（KIP-405，已 GA） | Diskless（KIP-1150，未实现） |
| --- | --- | --- |
| 写路径 | **不变**：先写 leader 本地盘，ISR 复制，HW 提交 | **改变**：直达对象存储，去本地盘 |
| 本地盘 | 保留热数据（local tier） | 不再是事实源，退化为缓存 |
| 复制 | Kafka ISR 协议照旧 | 依赖对象存储持久性，去 broker 间复制 |
| 延迟 | tail read 不受影响 | 写延迟受对象存储制约，整体抬升 |
| 定位 | 降低长保留成本 | 重构部署形态与成本结构 |

一句话：**分层存储只移冷数据，diskless 动的是写路径**。Kafka 本体难做 diskless 的原因在于其高性能根基——顺序写本地盘 + page cache + 零拷贝（见 [high-performance-and-zero-copy.md](high-performance-and-zero-copy.md)）与 ISR/HW 提交协议（见 [replication-and-isr.md](replication-and-isr.md)）都建立在「leader 有本地日志」之上。

### 4.3 同方向的商业产品对照

| 产品 | 写路径 | 本地盘 | 协议 | 备注 |
| --- | --- | --- | --- | --- |
| **WarpStream**（2024 被 Confluent 收购） | Agent 直写对象存储，小文件 + 后台 compaction | **完全不需要**（官方原文「The Agent does not require local disks at all」） | 原生讲 Kafka 协议，标准客户端可连 | leaderless：任意 Agent 可充当任意 topic 的 leader/coordinator；数据不出客户 VPC，仅元数据到控制面；利用 EC2→S3 免费网络替代跨 AZ 复制（官方对比 AWS 跨 AZ 约 $0.05/GB） |
| **Redpanda Cloud Topics** | 对象存储直达的产品线 | 去本地盘方向 | Kafka 协议兼容 | 与 Redpanda 传统集群（本地盘 + Raft + leader）是不同产品形态；具体机制（如表格式）本轮未核实，见参考资料说明 |
| **Apache Kafka + 分层存储** | 先本地后远程 | 热数据需要 | 原生 | 已 GA，见第 2 章 |

WarpStream 官方文档给出的延迟/成本折中示例很能说明问题：每分区每 30 秒写一个文件成本可行但延迟不可接受；每 100ms 写一个文件延迟达标但「仅 S3 PUT 费用每分区每月约 $130」。其方案是多 topic/partition 合并写小文件 + 后台 compaction 取折中。**官方未给出 P99 延迟承诺数字**，选型时应实测。

**实践/追问**：追问「diskless 会不会让 Kafka 失去低延迟优势？」——会抬升写延迟，它瞄准的是「成本与运维优先、延迟秒级可接受」的日志/管道场景，与本地盘 Kafka 是不同取舍点，不是替代关系。

---

## 5. MQ 选型对比：Kafka vs RocketMQ vs RabbitMQ vs Pulsar

### 5.1 大对比表

对比基线：Kafka 4.4（仅 KRaft；Share Groups 4.2 GA、原生 DLQ 4.4 起）、RocketMQ 5.x（官方 5.0 文档）、RabbitMQ 4.x（官方 quorum queues 文档）、Pulsar 4.0.x LTS（官方架构文档）。

| 维度 | Kafka 4.4 | RocketMQ 5.x | RabbitMQ 4.x | Pulsar 4.0.x |
| --- | --- | --- | --- | --- |
| 架构 | broker 存算一体（分区日志在本地盘）+ KRaft 元数据；分层存储可选 | NameServer（轻量路由）+ Broker（CommitLog 混存 + ConsumeQueue 索引） | Erlang 节点集群；quorum queue 基于 **Raft**（官方文档核实）；镜像经典队列已废弃（3.13 迁移指南） | **broker 无状态** + **BookKeeper 存消息与 cursor**（官方原文核实）；元数据走 ZK/配置存储 |
| 存储模型 | 每分区独立日志段，顺序写 + page cache + 零拷贝 | 所有 topic 混写一个 CommitLog，ConsumeQueue 做逻辑队列索引 | 每队列独立存储（quorum queue 为 Raft 日志段）；streams 为 append-only 日志 | topic → managed ledger → 多个 ledger（append-only、单写者、多 bookie 副本）；journal 盘与数据盘分离 |
| 顺序 | 分区内有序 | FIFO 消息（MessageGroup 内有序，topic 需 FIFO 类型） | 单队列单消费者时有序（quorum queue 至少一次投递下重投递会乱序） | 分区内有序；Key_Shared 订阅按 key 保序 |
| 延迟/定时消息 | **无原生**（方案见 [reliability-and-backlog.md](reliability-and-backlog.md)） | **原生**：5.x 任意时间戳定时，毫秒级（默认粒度 1000ms），默认上限 24h；topic 需 Delay 类型（官方文档核实） | 无原生任意延迟：TTL+DLX 或社区插件 `rabbitmq_delayed_message_exchange` | 原生延迟投递（delayed delivery，Shared/Key_Shared 订阅） |
| 事务消息 | producer 事务 + EOS（流处理场景强） | **原生半消息**：half message + commit/rollback + 回查（业务消息场景强） | 无分布式事务消息（有 publisher confirm） | 事务（PIP-31，跨 topic 原子写） |
| 队列语义 | **Share Groups（4.2 GA）**：逐条 ack、投递上限、归档；4.4 起原生 DLQ（KIP-1191） | 原生队列：消费重试队列 + 死信队列（%DLQ%） | 原生队列：ack/nack、DLX、优先级（classic） | 原生队列：Shared 订阅、ack 超时重投、死信策略 |
| 吞吐特征 | 高吞吐、批量、顺序 IO；topic 数多时分区文件数膨胀 | 高吞吐（混存顺序写）；海量 topic 下 ConsumeQueue 膨胀相对可控 | 中低吞吐、低延迟路由；quorum queue 吞吐低于 classic | 高吞吐；海量 topic/分区友好（ledger 分散在 bookie） |
| 协议 | Kafka 自有协议 | 自有协议（gRPC 客户端 5.x）+ 多语言 SDK | AMQP 0-9-1 为核心，4.x 原生 AMQP 1.0，另有 MQTT/STOMP | 自有二进制协议 + HTTP lookup，多语言客户端 |
| 生态 | Connect/Streams/MM2/Schema Registry（Confluent）/大数据全家桶 | 阿里系业务消息生态、事务/定时/顺序消息开箱即用 | 路由灵活（exchange 类型）、多协议、插件丰富 | 多租户原生（tenant/namespace）、geo-replication、分层 offloader、Pulsar Functions |
| 运维复杂度 | 中（KRaft 后降）；分层存储引入对象存储依赖 | 中；NameServer 无状态好维护 | 低~中；Erlang 栈与脑裂处理是门槛 | 高：broker + bookie + ZK 三套组件 |

> 表中 RocketMQ 事务消息细节、RabbitMQ AMQP 1.0/镜像队列移除时点、Pulsar 延迟消息/事务/Key_Shared 细节为官方文档 URL 指引下的通行口径，本轮未逐字抓取对应正文，见参考资料末尾说明；其余关键格已核实。

### 5.2 架构差异深挖：Kafka vs Pulsar

这是面试最爱问的架构对比，核心是**「分区日志绑 broker」vs「无状态 broker + 独立存储层」**：

```mermaid
flowchart TB
    subgraph K["Kafka"]
        KB1["broker 1<br/>分区日志（本地盘）<br/>leader/follower + ISR"]
        KB2["broker 2<br/>分区日志（本地盘）"]
        KC["KRaft controller quorum（元数据）"]
    end
    subgraph P["Pulsar"]
        PB1["broker 1（无状态）<br/>topic ownership + 派发缓存"]
        PB2["broker 2（无状态）"]
        BK["BookKeeper 集群<br/>ledger 副本 + journal 盘<br/>消息与 cursor 都在这"]
        PM["metadata store（ZK）"]
    end
```

| 维度 | Kafka | Pulsar |
| --- | --- | --- |
| 扩容搬数据 | 分区重分配要复制日志段（分层存储后历史段可不搬） | 加 bookie 即扩容量（官方原文「Capacity can be immediately increased by adding more bookies」）；topic ownership 可在 broker 间转移，不搬数据 |
| 故障恢复 | 副本选举 + follower 追数据 | ledger 关闭后只读、恢复协议确定最后 committed entry；broker 挂了换 owner 即可 |
| 读路径 | leader 本地 page cache | broker 缓存命中直接派发，backlog 超缓存才回源 BookKeeper |
| 多租户 | topic 命名约定 + 配额，弱原生 | tenant/namespace 原生隔离（`persistent://tenant/ns/topic`） |
| 代价 | 存算耦合、长保留贵（分层存储缓解） | 组件多、运维重；写路径多一跳（broker→bookie） |

### 5.3 选型决策建议

```mermaid
flowchart TD
    A["消息/流需求"] --> B{"日志流、大数据管道、<br/>多下游回放、流处理？"}
    B -- 是 --> K["Kafka（+ Connect/Streams）"]
    B -- 否 --> C{"复杂路由、多协议接入、<br/>RPC 式任务分发？"}
    C -- 是 --> R["RabbitMQ"]
    C -- 否 --> D{"金融级业务消息、任意定时/延时、<br/>事务消息、消费重试/死信开箱即用？"}
    D -- 是 --> RM["RocketMQ"]
    D -- 否 --> E{"存储计算分离、海量 topic、<br/>多租户、跨地域复制？"}
    E -- 是 --> P["Pulsar"]
    E -- 否 --> K
```

- **日志流与大数据 → Kafka**：吞吐、回放、Connect/Streams 生态无可替代；
- **复杂路由业务消息 → RabbitMQ**：exchange 路由、多协议、低延迟小消息；
- **金融级业务消息与延迟消息 → RocketMQ**：事务消息、任意定时、重试/死信队列是原生一等公民；
- **存储计算分离多租户 → Pulsar**：海量 topic、独立扩存储、原生租户隔离，代价是三套组件的运维。

### 5.4 「Kafka 4.2 后还需要第二套队列吗？」

Share Groups GA 后，这个问题要拆成两半回答：

**可以收回来的场景**：任务型负载（每条记录独立处理、无序可接受、耗时方差大、毒消息需要隔离）——订单异步处理、通知推送、webhook 分发、图片转码任务。这类负载过去是「Kafka + RabbitMQ/RocketMQ」双栈的重灾区，现在 Kafka 单栈即可：同一份数据既能被流处理组有序消费，又能被 share group 无序并行处理，**省掉一套集群与一次数据搬运**。

**仍然需要第二套（或外部方案）的场景**：

| 需求 | Kafka 现状（4.0~4.4） | 替代 |
| --- | --- | --- |
| 任意时刻定时/延时消息 | 无原生 | RocketMQ；或 Kafka 侧时间轮/分级 topic 方案（见 [reliability-and-backlog.md](reliability-and-backlog.md)） |
| 业务事务消息（半消息+回查） | producer 事务面向流处理 EOS，不是业务消息事务 | RocketMQ |
| 复杂路由（topic/header 表达式分发） | 无 exchange 概念 | RabbitMQ |
| 优先级队列 | 无原生 | RabbitMQ（classic queue） |
| share group 原生 DLQ | **4.4 已落地**（KIP-1191，`share.version=2` 后启用）；4.4 之前无原生 | 升级到 4.4；或业务侧自建 |

结论：**「Kafka 能不能当队列」在 4.2 之后答案是能（无序任务场景）；「Kafka 能不能替代所有 MQ」答案仍是否**——定时、事务消息、复杂路由这些业务消息语义还没有原生补齐。选型时先按 5.3 的决策树定主栈，再评估双栈的运维成本是否值得。

---

## 6. 版本演进时间线与升级注意事项

### 6.1 里程碑时间线（0.8 → 4.4）

| 版本 | 年份（约） | 里程碑 |
| --- | --- | --- |
| 0.8 | 2013 | 副本机制（replication）引入 |
| 0.9 | 2015 | 新 consumer API（消费组 + 位点自管理） |
| 0.10 | 2016 | Kafka Streams 引入 |
| 0.11 | 2017 | 幂等 producer、事务、消息格式 v2 |
| 2.4 | 2019 | cooperative（增量协作式）rebalance |
| 2.8 | 2021 | KRaft early access（KIP-500） |
| 3.0 | 2021 | 幂等 producer 默认开启；`exactly_once_v2` |
| 3.3 | 2022 | KRaft 生产可用 |
| 3.6 | 2023 | 分层存储 early access |
| 3.9 | 2024 | 分层存储 GA；动态 quorum（KIP-853）；ZK 时代最后一个版本 |
| 4.0 | 2025 | **仅 KRaft**；KIP-848 新消费组协议 GA；broker Java 17 / client Java 11；KIP-896 抬高客户端协议基线 |
| 4.1 | 2025-09 | ELR 默认开启；Share Groups preview；KIP-1071 EA |
| 4.2 | 2026-02 | **Share Groups GA**；Streams 服务端 rebalance GA（KIP-1071）；Streams DLQ（KIP-1034）；Java 25 支持 |
| 4.3 | 2026-05-22 | follower 可从 tiered offset 拉取；broker/log dir cordoning（KIP-1066）；KIP-1274 日志提示弃用 classic 消费协议 |
| 4.4 | 2026-10-22 | Share Groups DLQ（KIP-1191，`share.version=2` 后启用）；Streams 事务性 state store（KIP-892）；controller 注销（KIP-1312）；`broker.id` 废弃（KIP-1232）；share group offset 从文件初始化（KIP-1323） |

Java 基线演进：3.x broker 支持 Java 8/11/17；**4.0 起 broker/Connect/工具要求 Java 17，Streams 应用与客户端最低 Java 11**（4.0 升级说明原文核实），同时移除 Scala 2.12 支持、新增 Java 23 支持；4.2 新增 Java 25 支持（4.2 发布说明与版本汇总一致，官方公告未单列）。

### 6.2 升级到 4.0 的注意事项（官方升级说明核实）

1. **仅 KRaft**：ZooKeeper 模式整体移除。ZK 集群必须**先在 3.x 完成 ZK→KRaft 迁移**再升 4.0；官方原文：「Clusters in ZooKeeper mode have to be migrated to KRaft mode」，且「For versions older than 3.3.x, we recommend upgrading to 3.9.x before upgrading to 4.0.x」。迁移机制见 [kraft-and-controller.md](kraft-and-controller.md)。
2. **客户端兼容基线（KIP-896）**：官方原文「Clients (including Streams and Connect) must be on version 2.1 or higher before upgrading to 4.0」；反向也成立——先把 Java 客户端升到 4.0 之前，broker 必须 ≥2.1。老客户端（<2.1）连 4.0 broker 会因协议版本被拒。
3. **Java 基线**：broker/Connect/tools ≥17，客户端/Streams ≥11；升级前检查运行时与镜像。
4. **KIP-848 GA**：服务端自动启用新消费组协议（客户端默认仍为 classic，需设 `group.protocol=consumer` 显式切换），classic 协议仍兼容但应规划迁移（见 [consumer-and-rebalance.md](consumer-and-rebalance.md)）。
5. **升级路径**：4.0.x 支持从 3.3.x ~ 3.9.x 直接滚动升级；**集群元数据版本不支持降级**（官方原文「cluster metadata downgrade is not supported」），升级前备份元数据与配置。
6. 升级完成后用 `kafka-features.sh upgrade --release-version <版本>`  finalize 元数据版本，再按需开启新 feature（如 `share.version=1`）。

### 6.3 4.1 / 4.2 / 4.3 / 4.4 升级要点

- **4.1**：ELR（Eligible Leader Replicas，KIP-966）在新集群默认开启——`min.insync.replicas` 的语义与可用性边界变化见 [replication-and-isr.md](replication-and-isr.md)；Share Groups 进入 preview，可灰度试点。
- **4.2**：Share Groups 生产可用（feature flag 启用）；Streams 应用可迁移到服务端 rebalance（KIP-1071）与 DLQ（KIP-1034）；Java 25 支持。
- **4.3**（2026-05-22）：follower 可从 tiered offset 拉取（`follower.fetch.last.tiered.offset.enable`，默认 false）；broker/log dir cordoning（KIP-1066，优雅下线磁盘/节点）；KIP-1274 输出日志提示弃用 classic 消费协议；share group 组级动态配置扩展（KIP-1240）。
- **4.4**（2026-10-22）：Share Groups DLQ（KIP-1191，`share.version=2` 后启用）；Streams 事务性 state store（KIP-892，`enable.transactional.statestores` 默认 false）；controller 注销（KIP-1312，`kafka-cluster.sh unregister-controller`，需元数据版本 4.4-IV2）；`broker.id` 废弃（KIP-1232）；share group offset 从文件初始化（KIP-1323）。Diskless 仍不可用（KIP-1150 未实现）。

---

## 7. 高频追问集

**Q1：什么时候选 Kafka 不选 RocketMQ？**

期望答案：看负载形态而非「谁更强」。日志流、埋点、CDC、大数据管道、需要多下游回放与流处理（Connect/Streams 生态）→ Kafka；业务消息需要任意定时/延时、半消息事务+回查、消费重试/死信开箱即用、金融级顺序消息 → RocketMQ。Kafka 4.2 的 Share Groups 补上了「无序任务队列」这一块，但定时消息与业务事务消息仍无原生等价物。能说出「Kafka 的事务是流处理 EOS，RocketMQ 的事务是业务消息最终一致」这一区别是加分项。

**Q2：Share Groups 能取代 consumer group 吗？**

期望答案：不能，是互补的第三种组类型。share group 用「分区共享 + 逐条 ack」换并行度与毒消息隔离，代价是**放弃分区内处理顺序**、不支持静态成员/手动 assign、确认不能进 producer 事务、delivery count 只是近似值。有序流、CDC 下游、流处理必须继续用 consumer group；独立记录处理的任务队列才用 share group。同一 topic 可以同时被两类组消费，互不影响（归档只对本组生效，字节仍在日志里）。

**Q3：分层存储能省多少成本？有什么坑？**

期望答案：省的是「长保留 × RF」的本地盘——远程层只存一份（对象存储自身保证持久性），本地只留热数据。量级示例：1 TB/天、RF3、30 天保留，纯本地约 90 TB，分层（本地 3 天）约 9 TB 本地 + 30 TB 远程，本地盘降约 90%（估算，非官方基准）。坑：compacted topic 不支持；3.9 前 `remote.storage.enable` 开启后不可关闭（KIP-950 起 topic 级可动态禁用，集群级须先清 topic）；3.8 起支持 JBOD；冷读延迟从毫秒变几十~几百毫秒且依赖对象存储可用性；`__remote_log_metadata` 保留期必须大于最长 topic 保留；topic 删除后远程数据异步清理；S3 请求费与出网费要算进总账。

**Q4：Kafka 和 Pulsar 架构差异？**

期望答案：Kafka 存算一体——分区日志绑在 broker 本地盘，ISR/HW 复制提交，扩容要搬分区（分层存储后历史段可不搬）；Pulsar broker 无状态只做 ownership 与派发，消息和 cursor 都持久化在 BookKeeper（ledger  append-only、单写者、多 bookie 副本，journal 盘与数据盘分离），扩容量加 bookie 即可、topic ownership 转移不搬数据。代价对照：Kafka 长保留贵、运维组件少；Pulsar 海量 topic/多租户友好、但 broker+bookie+ZK 三套组件运维重，写路径多一跳。

**Q5：Connect 搬数据和自己写消费者有什么区别？**

期望答案：Connect 把位点管理（source 写 `connect-offsets`，sink 走 `__consumer_offsets`）、task 并行与故障转移、配置/状态管理（`connect-configs`/`connect-status`）、SMT 变换、DLQ、监控全部框架化，运维标准化；自写消费者灵活但要自己解决这些。sink 端本质是消费组，并行度同样受分区数限制；source 端 exactly-once 需要 KIP-618 支持且外部系统能原子绑定位点。

**Q6：share group 成员崩溃，在途记录会丢吗？**

期望答案：不会丢（at-least-once）。记录被 acquire 时已加 acquisition lock（默认 30s）且 delivery count +1；成员崩溃后锁超时自动释放回 Available，任意成员可再获取。若反复失败达到上限（默认 5）则归档不再投递（4.4 且 `share.version=2` 起，这类记录与 REJECT 记录会进入原生 DLQ，见 3.7）——所以业务处理必须幂等，且要区分 RELEASE（瞬时错误）与 REJECT（永久错误）。长任务用 RENEW 续锁（不增 delivery count），但会占用在途名额影响组进度。

**Q7：为什么 share group 不保证分区内顺序，却还要「单批内按 offset 递增」？**

期望答案：同一分区可被多成员并发获取，处理完成顺序天然无序；重投递还会让 offset 回退（官方例子：A 取 100–109 崩溃，B 处理 110–119 后，100–109 以 delivery count=2 再次投递）。单批内递增只是 fetch 的返回约定，方便批内确认原子化（每分区一个错误码），不构成处理顺序保证。需要顺序就用 consumer group。

**Q8：diskless 和分层存储是一回事吗？**

期望答案：不是。分层存储（已 GA）写路径不变——先写 leader 本地盘、ISR 复制，只把冷段下沉远程，tail read 不受影响；diskless（KIP-1150，2026-03-02 接受为 umbrella KIP，未实现，截至 4.4 仍不可用）要改写的路径——leaderless、直达对象存储、去本地盘与 broker 间复制，代价是尾延迟抬升。WarpStream/Redpanda Cloud Topics 是后一方向的商业产品。

**Q9：Streams 的 exactly_once_v2 和 at_least_once 怎么选？**

期望答案：`exactly_once_v2`（KIP-732）用 producer 事务把输出、changelog、offset 提交原子化，适合聚合/join 等「结果不能重复」的场景，代价是事务开销与吞吐下降；`at_least_once` 配合幂等下游（如按主键 upsert）往往更划算。注意 Streams EOS 只覆盖 Kafka→Kafka，对外部系统副作用不保证。4.2 起还可配 DLQ（`errors.dead.letter.queue.topic.name`）避免脏数据卡死 task。

**Q10：4.0 升级最容易踩的坑是什么？**

期望答案：① ZK 集群没先迁移 KRaft 就升 4.0（4.0 仅 KRaft，官方建议老版本先到 3.9）；② 客户端 <2.1 被 KIP-896 拒之门外（Streams/Connect 内部也用客户端，要一起查）；③ broker 运行时还是 Java 8/11（4.0 broker 要 17）；④ 元数据版本升级后不可降级，没留回退预案；⑤ 新组协议 KIP-848 GA 后消费组行为变化没回归测试。

---

## 8. 参考资料

### 官方文档与 KIP

- KIP-405: Kafka Tiered Storage — https://cwiki.apache.org/confluence/display/KAFKA/KIP-405%3A+Kafka+Tiered+Storage
- KIP-932: Queues for Kafka — https://cwiki.apache.org/confluence/display/KAFKA/KIP-932%3A+Queues+for+Kafka
- KIP-1071: Streams Rebalance Protocol — https://cwiki.apache.org/confluence/display/KAFKA/KIP-1071%3A+Streams+Rebalance+Protocol
- KIP-1034: Dead Letter Queue for Kafka Streams — https://cwiki.apache.org/confluence/display/KAFKA/KIP-1034
- KIP-1191（Share Groups DLQ，4.4 落地）— https://cwiki.apache.org/confluence/display/KAFKA/KIP-1191
- KIP-1150: Diskless Topics（umbrella，accepted 未实现）— https://cwiki.apache.org/confluence/display/KAFKA/KIP-1150
- KIP-896: Remove old client protocol API versions in Kafka 4.0 — https://cwiki.apache.org/confluence/display/KAFKA/KIP-896%3A+Remove+old+client+protocol+API+versions+in+Kafka+4.0
- Kafka 4.0 升级说明（KIP-896 客户端 2.1+ 基线、仅 KRaft、Java 17/11、KIP-848 GA 原文）— https://kafka.apache.org/40/getting-started/upgrade/
- Kafka 4.2 升级说明（Share Groups GA 与 `share.version=1` 启用、小集群 RF/minISR=1、KIP-1071 GA 原文）— https://kafka.apache.org/42/getting-started/upgrade/
- Kafka 4.4.0 发布公告（2026-10-22；4.3/4.4 里程碑与 KIP-1191/892/1312/1232/1323 由主会话对照本公告核实）— https://kafka.apache.org/blog/2026/10/22/apache-kafka-4.4.0-release-announcement/
- Kafka Connect / MirrorMaker2 — https://kafka.apache.org/documentation/#connect
- Kafka Streams — https://kafka.apache.org/documentation/streams/
- ksqlDB — https://docs.ksqldb.io/
- Confluent Schema Registry — https://docs.confluent.io/platform/current/schema-registry/index.html
- RocketMQ 5.0 延时消息（毫秒级定时、默认上限 24h、Delay topic 类型原文）— https://rocketmq.apache.org/docs/featureBehavior/02delaymessage
- RocketMQ 事务消息 — https://rocketmq.apache.org/docs/featureBehavior/04transactionmessage
- RabbitMQ Quorum Queues（Raft、at-least-once dead-lettering、3.13 镜像队列迁移指南）— https://www.rabbitmq.com/docs/quorum-queues
- Pulsar 4.0.x 架构总览（无状态 broker、BookKeeper、ledger/managed ledger 原文）— https://pulsar.apache.org/docs/4.0.x/concepts-architecture-overview/
- Pulsar 消息概念（订阅/延迟消息/事务）— https://pulsar.apache.org/docs/4.0.x/concepts-messaging/
- WarpStream 架构（leaderless、无本地盘、直写对象存储、延迟/成本折中原文）— https://docs.warpstream.com/warpstream/overview/architecture

### 源码锚点（apache/kafka GitHub `4.2` 分支，本轮逐一核实，行号为当时快照）

- `core/src/main/scala/kafka/server/KafkaApis.scala`：`#handleShareGroupHeartbeat`（L3040）、`#handleShareFetchRequest`（L3168）、`#handleShareAcknowledgeRequest`（L3534）
- `core/src/main/java/kafka/server/share/SharePartition.java`：`#acquire`（L718）、`#acknowledge`（L979）、`#releaseAcquiredRecords`（L1051）；自适应批量与末次投递隔离（L1959–2017）
- `core/src/main/java/kafka/server/share/SharePartitionManager.java`：`#fetchMessages`（L257）、`#acknowledge`（L290）、`#newContext`（L456）
- `share-coordinator/src/main/java/org/apache/kafka/coordinator/share/ShareCoordinatorShard.java`：`#writeState`（L316）、`#readStateAndMaybeUpdateLeaderEpoch`（L352）、`#deleteState`（L501）、`#initializeState`（L548）、`#snapshotColdPartitions`（L580）
- `share-coordinator/src/main/java/org/apache/kafka/coordinator/share/ShareCoordinatorConfig.java`：`__share_group_state` 50 分区/RF3/minISR2（L35–46）、快照间隔（L56–83）
- `server-common/src/main/java/org/apache/kafka/server/share/persister/DefaultStatePersister.java`：`#writeState`（L123）、`#readState`（L269）
- `group-coordinator/src/main/java/org/apache/kafka/coordinator/group/modern/share/ShareGroupConfig.java`：`group.share.*` 默认值与范围（L38–81）、`group.share.enable` 为 `defineInternal`（L76）
- `group-coordinator/src/main/java/org/apache/kafka/coordinator/group/GroupConfig.java`：组级 `share.*` 动态配置（L49–66）
- `group-coordinator/src/main/java/org/apache/kafka/coordinator/group/streams/StreamsGroup.java`：KIP-1071 服务端 streams 组（含 `StreamsGroupHeartbeatResponseData`、`ConfiguredTopology`）
- `clients/src/main/java/org/apache/kafka/clients/consumer/ConsumerConfig.java`：`share.acknowledgement.mode`（L375，默认 IMPLICIT L694）、`share.acquire.mode`（L386，默认 BATCH_OPTIMIZED L391）
- `clients/src/main/java/org/apache/kafka/clients/consumer/ShareConsumerConfig.java`：share 消费者禁用配置清单（L33–44）
- `clients/src/main/java/org/apache/kafka/clients/consumer/AcknowledgeType.java`：ACCEPT/RELEASE/REJECT/RENEW（L27–36）
- `clients/src/main/java/org/apache/kafka/clients/consumer/KafkaShareConsumer.java`：`#acknowledge` 三个重载（L571/588/610）、`#commitSync`（L633/658）、RENEW 官方示例（L275–323）
- `storage/src/main/java/org/apache/kafka/server/log/remote/storage/RemoteLogManager.java`：`RLMTask`（L804）、`#copyLogSegmentsToRemote`（L932）、`#cleanupExpiredRemoteLogSegments`（L1255）、`#asyncRead`（L1962）（注意 4.x 已从 core 移至 storage 模块）
- `storage/api/src/main/java/org/apache/kafka/server/log/remote/storage/RemoteStorageManager.java`：`#copyLogSegmentData`（L95）、`#fetchLogSegment`（L109/124）、`#fetchIndex`（L140）、`#deleteLogSegmentData`（L154）、`IndexType`（L52）
- `storage/src/main/java/org/apache/kafka/server/log/remote/metadata/storage/TopicBasedRemoteLogMetadataManager.java`：默认 RLMM 实现
- `core/src/main/scala/kafka/server/ReplicaManager.scala`：`#fetchMessages`（L1676）、`#processRemoteFetch`（L1616）、`delayedRemoteFetchPurgatory`（L246）
- `streams/src/main/java/org/apache/kafka/streams/StreamsConfig.java`：`errors.dead.letter.queue.topic.name`（L574）、`processing.exception.handler`（L654）
- `streams/integration-tests/src/test/java/org/apache/kafka/streams/integration/DeadLetterQueueIntegrationTest.java`：KIP-1034 DLQ header 断言（L140–148、L403–413）
- `connect/runtime/src/main/java/org/apache/kafka/connect/runtime/SinkConnectorConfig.java`：`DLQ_PREFIX = "errors.deadletterqueue."`（L54）；`connect/runtime/errors/DeadLetterQueueReporter.java`；`connect/mirror/src/main/java/org/apache/kafka/connect/mirror/MirrorSourceConnector.java`

### 未逐字核实项（诚实声明）

1. **RocketMQ 4.x delayLevel 18 级、事务消息半消息/回查细节**：5.0 延时消息页已核实「无固定档位」，4.x 18 级与事务消息机制为官方文档指引下的通行口径，对应正文本轮未抓取。
2. **RabbitMQ 4.0 移除镜像经典队列的确切时点、原生 AMQP 1.0**：quorum queues 页已核实 Raft 与「3.13 镜像队列→quorum 蓝绿迁移指南」，移除时点与 AMQP 1.0 为通行口径。
3. **Pulsar 延迟消息/事务（PIP-31）/Key_Shared 细节**：架构页已核实，消息概念页本轮未逐字抓取。
4. **Redpanda Cloud Topics 具体机制**（如底层表格式）：仅确认其「写路径去本地盘」方向（主会话核实），细节未核实，正文已弱化表述。
5. **Connect exactly-once source（KIP-618，3.3）、Streams exactly_once_v2（KIP-732，3.0）、ksqlDB/Schema Registry 许可证（Confluent Community License）**：社区通行口径，KIP/许可证原文本轮未抓取。
6. **share group 组级动态配置扩展**（`share.delivery.count.limit`、`share.partition.max.record.locks`、`share.renew.acknowledge.enable` 等按组覆盖）：官方 4.3.0 公告 KIP-1240 明确落地；4.2 源码 `GroupConfig` 未含这些键，即 4.2 基线下它们是 broker 级配置。
7. **分层存储成本数字**（2.8）为量级估算示例，非官方基准测试。
8. 版本时间线年份为大致发布时间，精确日期以官方 release notes 为准；4.2（2026-02）、4.3（2026-05-22）、4.4（2026-10-22）与 KIP-1150 接受日期（2026-03-02）为主会话核实事实，4.3/4.4 特性清单对照官方 4.4.0 发布公告。

---

## 附：一页速记

1. **生态归属**：Apache 内置 = broker/客户端/Connect/Streams/MM2；Confluent 项目 = ksqlDB/Schema Registry。Connect 搬数据（source 位点在 `connect-offsets`，sink 位点在 `__consumer_offsets`），Streams 算数据（state store + changelog 容灾，`exactly_once_v2`），4.2 新增 Streams 服务端 rebalance（KIP-1071）与 DLQ（KIP-1034）。
2. **分层存储（3.9 GA）**：local tier + remote tier；RSM 搬数据、RLMM 管元数据（`__remote_log_metadata`，50 分区/RF3/retention -1）；`retention.*` 管总保留、`local.retention.*` 管本地；tail read 走本地 page cache，冷读走 `processRemoteFetch → asyncRead → RemoteFetchPurgatory`；不支持 compact、3.8 起支持 JBOD、3.9 起 topic 级可禁用（KIP-950，集群级先清 topic）、仅 KRaft；远程只存一份，本地盘可省约 90%（估算）；4.3 起 follower 可从 tiered offset 拉取（`follower.fetch.last.tiered.offset.enable`），4.4 `remote.copy.lag.bytes/ms` 延迟上传（KIP-1241）。
3. **Share Groups（4.2 GA）**：第三种组类型，分区可共享、并行度可超分区数；`__share_group_state`（50 分区/RF3/minISR2，小集群调 1）+ share coordinator；acquisition lock 默认 30s、在途锁上限 2000/分区、delivery count 上限 5、超限归档；逐条 ACCEPT/RELEASE/REJECT/RENEW（RENEW 续锁不计数）；KIP-932 投递计数节流按 `500 >> (dc - limit + 1)` 隔离毒消息（KIP-1224 是协调器自适应 linger、KIP-1206 是严格批量上限）；**at-least-once、不保证分区内顺序、确认不进事务；4.4 起原生 DLQ（KIP-1191，`share.version=2` 后启用，默认关闭需显式配置）**；启用 `kafka-features.sh upgrade --feature share.version=1`。
4. **Diskless ≠ 分层存储**：KIP-1150 于 2026-03-02 接受为 umbrella KIP，未实现，截至 4.4 仍不可用；方向是 leaderless + 写路径直达对象存储（WarpStream/Redpanda Cloud Topics 同方向），代价是尾延迟；分层存储只移冷数据、写路径不变。
5. **选型**：日志流/大数据 → Kafka；复杂路由 → RabbitMQ；金融级业务消息/定时/事务消息 → RocketMQ（5.x 任意时间戳定时、默认上限 24h、Delay topic）；存算分离/多租户/海量 topic → Pulsar（无状态 broker + BookKeeper）。Kafka 4.2 后无序任务队列可单栈，定时/事务消息/复杂路由仍需第二套或外部方案。
6. **升级**：4.0 仅 KRaft（ZK 先迁移，老版本先到 3.9）；KIP-896 客户端（含 Streams/Connect）≥2.1；broker Java 17 / client Java 11；KIP-848 GA；元数据版本不可降级；4.1 ELR 默认；4.2 share GA + streams rebalance GA + Java 25；4.3（2026-05-22）follower tiered fetch + cordoning（KIP-1066）；4.4（2026-10-22）share DLQ（KIP-1191）+ 事务性 state store（KIP-892）+ controller 注销（KIP-1312）。

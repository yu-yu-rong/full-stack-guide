# Kafka 常见面试题总结

> 一句话概括：Kafka 面试考的从来不是"背配置"，而是"你能不能为 **分区提交日志 + ISR 副本 + 消费组 offset** 这三套机制说清楚它们**如何支撑起高吞吐与可重放、在哪里会失效、工程上代价由谁承担**"。

预计阅读时间：大约 85 分钟

本文以 **Apache Kafka 4.x（4.0~4.4，仅 KRaft 模式）** 为版本基线，3.x / ZooKeeper 时代的差异单独注明。按面试真实提问顺序组织：基础认知 → 架构与元数据 → 存储与高性能 → 副本与一致性 → 生产者 → 消费者与重平衡 → 消息语义与事务 → 工程可靠性 → 生态与选型 → 版本演进 → 快问快答。每题都给出**一句话结论 + 展开要点 + 追问方向**，方便临场组织语言。

---

## 0. 怎么用这篇文档

### 0.1 答题四段式

面试官问"Kafka 怎么保证消息不丢失"，答"acks=all"只能拿到 30 分。用四段式：

| 层次 | 内容 | 作用 |
| --- | --- | --- |
| ① 结论 | 一句话给出判断 | 让面试官知道你有整体认知 |
| ② 机制 | 关键实现原理，2~4 个点 | 证明不是背的 |
| ③ 边界 | 什么时候不成立 / 代价是什么 | **区分中级和高级的分水岭** |
| ④ 实践 | 你在项目里怎么用、踩过什么坑 | 把知识变成经验 |

例：

> Kafka 没有单个"不丢消息"开关，靠的是**生产端 acks=all + min.insync.replicas=2 + 副本数 3 + 关闭 unclean 选举 + 消费端处理完再手动提交**的组合。机制上，消息写入 ISR 全部副本才算 committed，消费者只能读到 HW 以下的数据。**但 acks=all 只保证"当前 ISR 全部写入"**——如果 ISR 收缩到只剩 leader，acks=all 退化成 acks=1，所以必须配 min.insync.replicas，宁可拒绝写入也不降级。我们线上对核心链路还加了本地消息表 + 对账兜底，因为 broker 全副本掉电这类极端场景，配置组合也兜不住。

### 0.2 面试官的四个考察层次

| 层次 | 典型问法 | 期望 |
| --- | --- | --- |
| 会不会用 | topic / partition / consumer group 是什么，生产者消费者怎么写 | 知道核心概念与基本 API |
| 懂不懂原理 | Kafka 为什么快、ISR/HW 怎么推进、rebalance 协议怎么演进 | 能讲清零拷贝、副本提交规则、消费组协调 |
| 能不能扛事 | 积压百万消息怎么办、消息丢了/重了怎么排查 | 有排查思路、配置组合与工程预案 |
| 有没有判断力 | 这个场景该用 Kafka 还是 RocketMQ、分区数怎么定 | 能说"不该用"的理由与取舍 |

### 0.3 阅读路线

| 读者 | 建议章节 |
| --- | --- |
| 初级（1 年内） | 1、2.1~2.3、5.1~5.2、6.1~6.2、11 快问快答 |
| 中级（1~3 年） | 3、4、5.3~5.5、6.3~6.5、7.1~7.4 全部 |
| 高级（3 年+） | 4.4 ELR、7.5~7.6 事务边界、8 工程可靠性全部、9.4 分层存储 |
| 选型/架构 | 1.4~1.5、2.4、9、10，重点看每节的"边界"段落 |

### 0.4 本主题文档与目录

本主题按「一份总结 + 若干专题」组织，深入细节见下表（新增专题后请同步补充，并在专题文档开头加回本文的链接）：

| 文档 | 内容 |
| --- | --- |
| [Kafka 架构总览与请求处理全流程](architecture-and-request-flow.md) | 核心概念与消息模型、Reactor 网络模型、Produce/Fetch 全链路、Purgatory 与时间轮 |
| [Kafka 日志存储与稀疏索引](log-storage-and-index.md) | segment 布局、稀疏索引与查找流程、delete/compact 清理、__consumer_offsets |
| [Kafka 为什么快：高性能原理与零拷贝](high-performance-and-zero-copy.md) | 顺序写、页缓存、sendfile/mmap 零拷贝、批量压缩、分区并行 |
| [Kafka 副本机制与 ISR](replication-and-isr.md) | ISR/HW/LEO、Leader Epoch 截断修复、leader 选举、min.insync.replicas、ELR |
| [Kafka 生产者发送流程与分区策略](producer-and-partitioning.md) | send 全链路源码、粘性分区器、acks/重试/幂等配置、max.in.flight 与顺序性 |
| [Kafka 消费者、消费组与重平衡](consumer-and-rebalance.md) | poll 模型、rebalance 协议演进（eager/cooperative/静态成员/KIP-848）、offset 管理 |
| [Kafka 消息语义：幂等、事务与 Exactly-Once](exactly-once-and-transactions.md) | 三种语义、PID+序列号去重、事务两阶段与 LSO、KIP-890、端到端边界 |
| [KRaft 模式与 Controller：元数据管理演进](kraft-and-controller.md) | ZooKeeper 时代问题、KRaft/Raft 元数据日志、controller 选举、动态 quorum、迁移 |
| [Kafka 可靠性工程：防丢、防重与积压治理](reliability-and-backlog.md) | 全链路丢失/重复场景与配置组合、积压排查处理、延迟消息/死信方案、容量与监控 |
| [Kafka 生态选型与新版特性](ecosystem-and-new-features.md) | Connect/Streams、分层存储 KIP-405、Share Groups KIP-932、MQ 对比、版本演进 |
| [interview-high-frequency.md](interview-high-frequency.md) | 高频面试题速记（80% 场景版）：只收约 80% 面试场景的高频题，面试前 15 分钟速览 |

本文目录：

1. 基础认知
2. 架构与元数据
3. 存储与高性能
4. 副本与一致性
5. 生产者
6. 消费者与重平衡
7. 消息语义与事务
8. 工程可靠性
9. 生态与选型
10. 版本演进（加分项）
11. 快问快答 40 题
12. 面试答题模板与反问
13. 参考资料

---

## 1. 基础认知

### 1.1 Kafka 是什么

**结论**：Kafka 是一个**分布式的提交日志（commit log）系统**，官方定位是"事件流平台"（event streaming platform）——消息按分区持久化到磁盘、按 offset 顺序追加，消费者自己维护读取位置，这让它同时具备三种能力：

- **发布/订阅**：像 MQ 一样解耦生产与消费，但消息消费后不删除，按保留策略过期；
- **存储**：消息落盘多副本，可当"可重放的持久化事件存储"，保留期可以设成永久；
- **流处理**：配套 Kafka Streams / Connect，直接在日志上做计算与集成。

与传统 MQ 最大的区别：**Kafka 把"消息"当"日志"管理**。消费进度（offset）由消费者负责，broker 不跟踪每条消息的投递状态——这是它高吞吐的根源，也是它不擅长复杂投递控制（延迟、死信、逐条确认）的原因。4.2 生产可用的 Share Groups（见 6.6）正是对"队列语义"短板的补齐。

**追问：Kafka 是 MQ 吗？**
是，但不止于 MQ。答"分布式流处理平台 / 提交日志"比答"消息队列"更能体现理解；再补一句"它用日志模型换吞吐与可重放，用 Share Groups 补队列语义"就是加分项。

### 1.2 核心概念速查表

| 概念 | 含义 | 一句话备注 |
| --- | --- | --- |
| Broker | 一个 Kafka 服务节点 | 存储分区日志、处理读写请求 |
| Topic | 消息的逻辑分类 | 逻辑概念，物理上拆成分区 |
| Partition | topic 的物理分片，**追加写日志** | 并行、顺序与扩容的基本单位 |
| Offset | 消息在分区内的唯一序号 | 分区内单调递增，不跨分区 |
| Replica | 分区的副本（leader + follower） | leader 读写，follower 拉取同步 |
| ISR | 与 leader 保持同步的副本集合 | 含 leader；落后超时会被移出 |
| HW / LEO | 高水位 / 日志末端偏移 | 消费者可见边界 / 下一条写入位置 |
| Producer | 生产者 | 决定分区（key hash / 粘性），批量发送 |
| Consumer / Consumer Group | 消费者 / 消费组 | 组内每个分区最多分给一个消费者 |
| Coordinator | 组协调器 | 某个 broker，负责该组的 rebalance 与 offset |
| Controller | 集群控制器 | KRaft quorum 中的 active 节点，管元数据与选举 |
| Segment | 分区日志的物理分段文件 | .log + .index + .timeindex 等 |
| Rebalance | 消费组内分区重新分配 | 成员/订阅/分区数变化触发 |

### 1.3 为什么用 MQ：解耦、异步、削峰

**结论**：MQ 的三大经典价值——**解耦**（上下游只依赖消息契约）、**异步**（非核心链路移出主流程，缩短响应时间）、**削峰**（突发流量先落日志，消费端按自己的能力拉取）。

| 价值 | 例子 | 代价 |
| --- | --- | --- |
| 解耦 | 订单服务发消息，积分/通知/风控各自订阅，新增下游不改上游 | 引入中间件依赖，链路排查变复杂 |
| 异步 | 下单主流程只写订单，发短信/更新报表异步做 | 最终一致窗口，要处理失败与补偿 |
| 削峰 | 秒杀请求先入 Kafka，下游按处理速度消费 | 消息积压风险，要监控 lag 与容量 |

**边界（必须主动说）**：引入 MQ 不是免费的——系统可用性多了一个依赖点、一致性从强一致退到最终一致、消息可能丢失/重复/乱序，需要幂等、对账、监控配套。**"能不用 MQ 就不用，用了就要为最终一致兜底"**是资深答法。

### 1.4 流 vs 队列：两种消费模型

| 维度 | 队列模型（传统 MQ / Share Groups） | 流模型（Kafka 消费组） |
| --- | --- | --- |
| 分发单位 | 一条消息给一个消费者 | 一个分区给组内一个消费者 |
| 消费后 | 消息删除/确认 | 消息保留，按 retention 过期 |
| 重放 | 一般不支持 | seek 到任意 offset 重放 |
| 消费者扩展 | 任意加消费者 | 消费者数 ≤ 分区数才有效 |
| 顺序 | 难保证（竞争消费） | 分区内天然有序 |
| 典型代表 | RabbitMQ、RocketMQ、Kafka Share Groups | Kafka 消费组、Pulsar 订阅 |

**追问：Kafka 消费者为什么不能超过分区数？**
消费组的分配单位是分区，一个分区同一时刻只分给组内一个消费者（保证分区内顺序与 offset 语义）；多出来的消费者只能空闲。想提高并行度要么加分区，要么用 Share Groups（4.2+，允许一个分区分给多个消费者、逐条确认，代价是失去分区顺序保证）。

### 1.5 适用与不适用场景

**适合**：日志采集与大数据管道、行为埋点、CDC / 事件溯源、指标聚合、流式 ETL、需要多下游重放同一份数据的场景——共同点是**高吞吐、顺序追加、多订阅者、可重放**。

**不适合 / 要三思**：

- **低延迟请求-响应**：Kafka 端到端毫秒~几十毫秒级，RPC 场景别硬套；
- **复杂路由与投递控制**：按 header 路由、优先级队列、原生延迟消息、死信队列，RabbitMQ / RocketMQ 更顺手（Kafka 要自己搭，见 8.4）；
- **小规模任务队列**：几百 QPS 的后台任务，引入 Kafka 集群的运维成本不划算；
- **严格全局顺序**：Kafka 只保证分区内有序，全局有序要单分区（牺牲并行）或业务层排序；
- **消息量极小但要求逐条精确确认**：传统消费组模型是批量 offset 提交，逐条确认用 Share Groups 或换 MQ。

---

## 2. 架构与元数据

### 2.1 整体架构

**结论**：Kafka 集群 = **一组 Broker（存分区日志、处理读写）+ 一组 Controller（KRaft quorum，管元数据）**；生产者按分区写 leader，消费者按分区拉 leader（4.x 支持 follower fetch 就近读，见追问），元数据变更全部走 controller。

```mermaid
flowchart LR
    P["Producer"] -->|Produce 请求| B1
    subgraph Cluster["Kafka 集群（KRaft 模式）"]
        subgraph CQ["Controller Quorum（Raft）"]
            C1["Active Controller"]
            C2["Standby"]
            C3["Standby"]
        end
        B1["Broker 1<br/>A-P0 Leader / B-P1 Follower"]
        B2["Broker 2<br/>A-P0 Follower / B-P1 Leader"]
        B3["Broker 3<br/>A-P1 Leader / ..."]
        C1 -.->|元数据日志 __cluster_metadata| B1
        C1 -.-> B2
        C1 -.-> B3
        B1 <-->|副本同步 Fetch| B2
    end
    B1 -->|Fetch 响应| G["Consumer Group<br/>组内每分区一个消费者"]
```

**追问：消费者一定从 leader 读吗？**
默认是。KIP-392（2.4+）支持 `client.rack` 配置后从最近的 follower 读（follower fetching），用于跨机房降低延迟；代价是 follower 数据最多落后到 HW，且读请求不再帮 leader 分担 ISR 推进压力。

### 2.2 Broker 请求处理模型（Reactor）

**结论**：Broker 网络层是经典的 **主从 Reactor + 线程池**：每个 listener 一个 Acceptor 接连接 → N 个 Processor（`num.network.threads`，默认 3）负责读写 socket → 请求放入 RequestChannel（`queued.max.requests`，默认 500）→ M 个 KafkaRequestHandler（`num.io.threads`，默认 8）真正处理 → 响应原路返回。

要点：

- **网络 IO 与业务处理分离**：Processor 只做协议解析与收发，不碰日志；Handler 做 Produce/Fetch 的磁盘与副本逻辑；
- **延迟操作走 Purgatory**：acks=all 的 Produce 要等 ISR 全部确认、Fetch 要攒够 `fetch.min.bytes`，这类"等一等"的请求放进 `DelayedOperationPurgatory`，由**层级时间轮（TimingWheel）+ DelayQueue** 驱动超时与完成，不占 Handler 线程干等；
- 请求处理入口是 `KafkaApis#handleProduceRequest` / `KafkaApis#handleFetchRequest`，全链路细节见 [架构专题](architecture-and-request-flow.md)。

**追问：为什么用时间轮而不是 JDK ScheduledThreadPool？**
海量定时任务（每个 acks=all 请求、每个 fetch 会话）下，堆式优先队列插入/删除 O(log n)，时间轮 O(1)；Kafka 用多层时间轮解决长延迟溢出，再用 DelayQueue 推进" bucket 到期"，避免空转。

### 2.3 分区：并行、顺序与扩容的单位

**结论**：分区是 Kafka 的**并行单位**（不同分区可被不同消费者/线程并行处理）、**顺序单位**（分区内 offset 单调递增、严格有序）、**扩容单位**（加 broker 后新分区可分布过去）。

分区数怎么定（高频场景题）：

| 考量 | 说明 |
| --- | --- |
| 吞吐目标 | 目标吞吐 ÷ 单分区生产/消费能力，取较大值；单分区能力要实测（与消息大小、压缩、磁盘相关） |
| 消费并行度 | 分区数 ≥ 消费组内最大消费者数，否则有人空闲 |
| 顺序约束 | 需要按 key 有序的消息，同 key 必须同分区；分区数变化会改变 hash 映射 |
| 开销 | 分区越多：文件句柄、副本同步请求、controller 元数据、rebalance 时长、端到端延迟都会涨 |

**边界**：分区**只能增不能减**；增分区后 `hash(key) % N` 变化，同 key 消息会落到新分区，**破坏既有顺序语义**——需要顺序的业务扩容分区要停写迁移或换路由策略。经验值：单 broker 承载数千分区是常见量级，但"分区越多越好"是错的。

### 2.4 KRaft 取代 ZooKeeper

**结论**：4.0 起 Kafka **只支持 KRaft**——元数据不再存 ZooKeeper，而是存成集群内部 topic `__cluster_metadata` 里的一条 **Raft 日志**，由 controller quorum（通常 3 或 5 个节点）复制，active controller 就是 Raft leader。

ZooKeeper 时代的四个问题（为什么换）：

| 问题 | 说明 |
| --- | --- |
| 元数据双写不一致 | controller 先写 ZK 再广播给 broker，两条路径可能不一致，故障恢复靠"全量拉 ZK" |
| 扩展性瓶颈 | 分区数大时 ZK watch 风暴、controller 故障切换要全量加载元数据，分钟级 |
| 运维两套系统 | 额外部署维护 ZK 集群，安全/监控/升级双份 |
| 语义割裂 | 元数据是"外部 KV 状态"，不是日志，难以快照、回放、审计 |

KRaft 的收益：元数据即日志（可快照、增量传播）、controller 故障切换秒级、去掉外部依赖、支撑百万分区量级。版本线：**2.8 EA → 3.3 生产可用（KIP-500/833，833 标记生产可用）→ 3.4 引入 ZK 在线迁移（KIP-866，EA）→ 3.5 标记 ZK 废弃 → 3.6 迁移生产可用（官方提示用 3.6.2+ 规避迁移 bug）→ 3.9 最后一个支持 ZK 的版本（迁移桥梁）→ 4.0 移除**。升级到 4.0 要求 software/metadata version 至少 3.3.x。机制细节见 [KRaft 专题](kraft-and-controller.md)。

**追问：KRaft 的 controller 和以前 ZK 时代的 controller 一样吗？**
角色类似（分区 leader 选举、ISR 变更、topic 管理），但产生方式不同：ZK 时代靠抢 ZK 临时节点，KRaft 时代 controller quorum 内部跑 Raft，leader 即 active controller；broker 不再连 ZK，而是订阅元数据日志（`MetadataLoader`）增量更新本地缓存。

### 2.5 Controller 的职责与选举

**结论**：active controller 负责**分区 leader 选举、ISR 变更裁决、topic/分区生命周期、broker 上下线**；KRaft 下这些决策先写入元数据日志、多数派确认后才生效，standby controller 实时回放日志，故障时 Raft 重新选主即可接管，无需全量加载。

要点：3.9 起支持**动态调整 controller quorum**（`--standalone` / `--initial-controllers` 格式化，KIP-853），不再只能静态 `controller.quorum.voters` 写死；broker 与 controller 角色可合设（`process.roles=broker,controller`）或分离部署（各自独立角色），生产建议 controller 独立 3/5 节点。

---

## 3. 存储与高性能

### 3.1 日志与 segment 布局

**结论**：每个分区是一个**只追加（append-only）的日志目录**，物理上切成多个 segment；写入永远追加到 active segment，写满或到期就滚动（roll）出新段。

| 文件 | 内容 |
| --- | --- |
| `00000000000000000000.log` | 消息本体（RecordBatch 序列），文件名是该段 baseOffset |
| `.index` | 偏移量稀疏索引：相对 offset → 物理位置 |
| `.timeindex` | 时间戳稀疏索引：timestamp → offset |
| `.txnindex` | 已中止事务索引（read_committed 过滤用） |
| `leader-epoch-checkpoint` | (epoch, startOffset) 序列（截断修复用；endOffset 由下一 epoch 的 startOffset 推导） |
| `.snapshot` | 生产者状态快照（幂等/事务去重元数据） |

滚动条件：`log.segment.bytes`（默认 1GB）或 `log.roll.hours`（默认 168h）。**追问：为什么分段？** 删除/压缩以段为单位整段操作，避免在巨型文件里挖洞；索引可以按段 mmap；冷段可以整段搬去分层存储（见 9.4）。布局与查找细节见 [日志存储专题](log-storage-and-index.md)。

### 3.2 稀疏索引与查找流程

**结论**：Kafka 不为每条消息建索引，而是**每写满 `log.index.interval.bytes`（默认 4KB）记一条索引**（8 字节：4 字节相对 offset + 4 字节物理位置）。查找"offset=N 的消息"分三步：

1. 按 baseOffset 定位 segment（文件名有序，二分/跳表）；
2. 在 `.index` 里二分找到 ≤ N 的最近索引项，拿到物理位置；
3. 从该位置**顺序扫描** .log 直到命中 N。

**追问：为什么用稀疏索引而不是稠密索引？**
索引小到可以常驻内存/mmap，写入路径几乎零开销；代价是最多 4KB 的顺序扫描——对顺序读友好的磁盘来说微不足道。这是"用少量 CPU 换内存与写放大"的典型取舍。按时间查找（`offsetsForTimes`）同理走 `.timeindex`。

### 3.3 Kafka 为什么快：五大支柱

**结论**：**顺序写 + 页缓存 + 零拷贝 + 批量压缩 + 分区并行**，五者叠加让 Kafka 用普通磁盘跑出接近网卡的吞吐。

| 支柱 | 机制 | 边界/代价 |
| --- | --- | --- |
| 顺序写 | append-only 日志，磁盘顺序写吞吐可达数百 MB/s，远高于随机写 | 只能追加，不支持按 key 更新（compact 是后台重写） |
| 页缓存 | 写入先进 OS page cache，由 OS 异步刷盘；tail read 基本命中缓存 | 进程崩溃不丢缓存，**机器掉电会丢**——靠多副本而非 fsync 兜底 |
| 零拷贝 | 消费发送走 `FileChannel.transferTo`（sendfile）：数据从页缓存直接到网卡，跳过用户态 | **SSL（用户态加密）与分层存储远程读让 fetch 零拷贝失效**；broker 重压缩发生在 produce 写入路径，破坏的是端到端压缩，重压缩后的字节落盘后 fetch 仍走 sendfile |
| 批量压缩 | 生产端按 batch 压缩（v2 格式），broker 原样存储转发，消费端解压 | 压缩耗 CPU；batch 越大压缩率越高但延迟越大 |
| 分区并行 | 分区散布在多 broker/多磁盘，生产消费并行，吞吐水平扩展 | 分区数受元数据与 rebalance 开销约束（2.3） |

两个零拷贝的分工（高频追问）：

- **sendfile**（`FileRecords#writeTo`）：用于**消费读**大文件日志，DMA 直接从页缓存 gather 到网卡，2 次上下文切换；
- **mmap**（`OffsetIndex`/`TimeIndex` 的 MappedByteBuffer）：用于**索引文件**，小文件随机读写省一次拷贝，且进程重启后映射仍在页缓存。

**追问：Kafka 不 fsync 为什么还敢说可靠？**
单机掉电确实可能丢页缓存里未刷盘的数据；Kafka 的可靠性答案是**副本**——acks=all 时数据已在多台机器的页缓存/磁盘上，同时掉电概率极低。`log.flush.interval.messages` 可以强制刷盘，但吞吐骤降，官方不建议靠它做可靠性。完整推演见 [高性能专题](high-performance-and-zero-copy.md)。

### 3.4 日志清理：delete vs compact

| 维度 | delete（默认） | compact |
| --- | --- | --- |
| 策略 | 按时间/大小删除整段 | 每个 key 只保留最新 value |
| 配置 | `retention.ms`（默认 7 天）/ `retention.bytes` | `cleanup.policy=compact` |
| 语义 | 日志是"流水"，过期即弃 | 日志是"changelog"，可当 KV 快照重建状态 |
| 典型 | 业务消息、埋点 | `__consumer_offsets`、`__transaction_state`、KTable changelog |

compact 要点：后台 Cleaner 线程按 dirty ratio（`min.cleanable.dirty.ratio`，默认 0.5）挑段重写；**value=null 的墓碑消息（tombstone）表示删除 key**，保留 `delete.retention.ms`（默认 24h）后物理清除，给下游留消费窗口。`cleanup.policy=compact,delete` 可叠加。

**追问：compact 后 offset 还连续吗？**
不连续——被清理的消息留下 offset 空洞，但 offset 语义不变（仍是分区内唯一序号），消费者按 offset 顺序读不受影响。

### 3.5 消息格式 v2（加分项）

0.11 引入的 RecordBatch 格式沿用至今：**批级压缩**（整批压一次）、offset/timestamp **delta + varint 编码**（批内只存增量）、CRC32C 校验。收益是批越大单条开销越小。**4.0 移除了 v0/v1 格式支持**及 `log.message.format.version` 等配置，老于 2.1 的客户端协议也被移除（KIP-896）——升级 4.x 前必须确认客户端版本。

---

## 4. 副本与一致性

### 4.1 ISR / HW / LEO

**结论**：Kafka 不用多数派 quorum，而用 **ISR（in-sync replicas）模型**：消息写入 **ISR 全部副本**才算 committed；f+1 个副本容忍 f 个故障。三个偏移量各司其职：

| 术语 | 定义 | 谁推进 |
| --- | --- | --- |
| LEO（Log End Offset） | 日志下一条待写入的 offset | 每个副本各自写入即推进 |
| HW（High Watermark） | ISR 中最小的 LEO | leader 汇总 ISR 进度后推进 |
| 消费者可见边界 | read_uncommitted 读到 HW；read_committed 读到 LSO（见 7.4） | — |

推进流程（一轮）：

1. leader 写入本地，LEO++；
2. follower 发 Fetch 请求拉数据（**Fetch 兼任心跳**），写入本地后 LEO++，下次 Fetch 带上自己的 LEO；
3. leader 收到 ISR 全部成员的 LEO 后推进 HW，并在 Fetch 响应里把 HW 带给 follower；
4. follower 更新自己的 HW。**所以 follower 的 HW 天然滞后 leader 一轮**——这正是早期"只按 HW 截断"会出问题的根源（见 4.2）。

ISR 进出（**两个条件不对称**）：**踢出** = follower 在 `replica.lag.time.max.ms`（默认 30s，2.5 起从 10s 调大）内没追上 leader LEO；**加回** = follower LEO ≥ leader HW 且 ≥ 当前 leader epoch 的起始 offset（见副本专题 §2.3）。ISR 变更由 leader 上报 controller 裁决并写入元数据。

**追问：为什么不用 Raft/ZAB 那种多数派？**
多数派要 2f+1 个副本容忍 f 故障，Kafka 的 ISR 只要 f+1；且 ISR 成员动态变化，写入延迟取决于"当前同步集合"而非固定多数派，吞吐更高。代价是 ISR 收缩时可靠性下降——所以要配 min.insync.replicas 兜底（4.3）。机制细节见 [副本专题](replication-and-isr.md)。

### 4.2 Leader Epoch：修复 HW 截断的缺陷

**结论**：0.11（KIP-101）引入 **Leader Epoch**（epoch 序号 + 该 epoch 的 end offset；checkpoint 文件存的是 (epoch, startOffset)，endOffset 由下一 epoch 的 startOffset 推导），副本重启/切换后**按 (epoch, end offset) 精确截断**，而不是盲目截到 HW，修复了两类事故：

- **数据丢失**：follower 的 HW 滞后一轮，重启后若按旧 HW 截断，会把"已 committed 但 HW 还没同步过来"的消息截掉；
- **数据分歧**：新旧 leader 交替时，两边日志可能在同一 offset 存不同消息，只按 HW 截断无法对齐。

做法：每个副本维护 `LeaderEpochFileCache`；follower 重启后向 leader 要"自己最后一个 epoch 的 end offset"，截到那里再开始同步。**追问：acks=all 还会丢数据吗？** 会——见 4.3 的 ISR 收缩场景与 unclean 选举，Leader Epoch 解决的是"截断正确性"，不是"副本可用性"。

### 4.3 acks × min.insync.replicas 组合

**结论**：`acks` 决定生产者要几个确认，`min.insync.replicas`（topic/broker 级，默认 1）决定 **acks=all 时 ISR 的最小尺寸**——ISR 不足直接抛 `NotEnoughReplicasException` 拒绝写入，**用可用性换可靠性**。

| acks | 确认时机 | 风险 |
| --- | --- | --- |
| 0 | 不等确认 | 网络丢包/broker 挂即丢，吞吐最高 |
| 1 | leader 写入即确认 | leader 挂且 follower 未同步 → 丢 |
| all（-1） | **当前 ISR 全部**写入 | ISR 收缩到 1 时退化为 acks=1 |

推荐组合（面试标准答案）：**replication.factor=3 + min.insync.replicas=2 + acks=all + unclean.leader.election.enable=false**。含义：至少 2 副本确认才返回成功；挂 1 台仍可写（ISR=2）；挂 2 台拒绝写入（ISR=1 < 2），宁可不可用也不丢。

**追问：RF=3、minISR=2，挂两台会怎样？**
ISR 剩 1，acks=all 的写入全部失败（NotEnoughReplicas）；且 **HW 冻结（isUnderMinIsr）**——即便 acks=1 写进的新数据消费者也读不到，"读仍可用"仅指存量 HW 以下数据。这是**有意设计**：此时若还允许写，新消息只有一份，再挂就丢。3.9 起 KRaft 支持 `unclean.leader.election.enable`，4.1 起 ELR 提供了更细的中间态（4.4）。

### 4.4 unclean 选举与 ELR

**结论**：`unclean.leader.election.enable`（默认 false）决定是否允许**不在 ISR 的落后副本**当 leader——开了保可用性但丢已 committed 数据，关了保数据但分区可能离线。

**ELR（Eligible Leader Replicas，KIP-966）**是 4.x 的精细化方案：controller 额外记录一批"**不在 ISR、但数据完整到可以安全当选**"的副本（ELR 集合）。当 ISR 空了，可以从 ELR 里选 leader 而不丢已确认数据——在"unclean 丢数据"和"分区离线"之间多了一个安全档位。版本线：**4.0 preview → 4.1 新集群默认启用**。注意 4.1 启用 ELR 后 broker 级 `min.insync.replicas` 配置会被移除，需要时改在 topic/集群级设置。细节见 [副本专题](replication-and-isr.md)。

### 4.5 副本同步的工程要点

- follower 的 Fetch 既是数据同步也是心跳，`replica.lag.time.max.ms` 是"追上 LEO"的时限而非字节差（按条数判落后的旧配置 `replica.lag.max.messages` 0.8.2 废弃、0.9 移除）；
- ISR 频繁收缩扩张（`IsrShrinksPerSec`/`IsrExpandsPerSec`）通常是磁盘 IO 瓶颈、网络抖动或 GC 停顿的信号；
- 副本分配要跨 rack（`broker.rack` + 机架感知分配），避免整机架掉电同时带走全部副本；
- 分区重分配（`kafka-reassign-partitions.sh`）限流（throttle）做，否则复制流量打满网卡影响在线读写。

---

## 5. 生产者

### 5.1 send 全链路

**结论**：`KafkaProducer#send` 是**异步**的：主线程只做"拦截器 → 序列化 → 分区器 → 写入 RecordAccumulator 缓冲区"，真正的网络发送由独立的 **Sender 线程**批量完成。

```mermaid
flowchart TD
    A["send(record, callback)"] --> B["Interceptor 链（可改消息/埋点）"]
    B --> C["Serializer：key/value → byte[]"]
    C --> D["Partitioner：key hash / 粘性分区"]
    D --> E["RecordAccumulator.append<br/>按分区攒 batch（batch.size=16KB）<br/>总缓冲 buffer.memory=32MB"]
    E --> F["Sender 线程：挑 ready 节点<br/>linger.ms 到期或 batch 满即发"]
    F --> G["NetworkClient → broker leader"]
    G --> H{"acks 响应"}
    H -->|成功| I["执行 callback / 完成 Future"]
    H -->|可重试失败| J["重新入队重试<br/>受 delivery.timeout.ms=120s 总时限约束"]
```

要点：

- **两个线程解耦**：业务线程不被网络阻塞；缓冲满（`buffer.memory`）时 `send` 阻塞至 `max.block.ms`（默认 60s）再抛异常；
- **批量是吞吐的核心**：`batch.size`（16KB）与 `linger.ms`（**4.0 起默认 5ms**，此前为 0，KIP-1030）共同决定攒批程度；
- **重试有总时限**：`retries` 默认 Integer.MAX_VALUE，但 `delivery.timeout.ms`（默认 120s）封顶，超时后 callback 收到超时异常——**不处理 callback 等于吞掉发送失败**。

源码走读（`KafkaProducer#doSend`、`RecordAccumulator#append`、`Sender#run`）见 [生产者专题](producer-and-partitioning.md)。

**追问：send 返回的 Future 和 callback 什么关系？**
同一次发送的两种结果通知：`Future.get()` 同步阻塞等结果，callback 异步回调；二选一即可，callback 里别再抛异常（会被吞掉只打日志）。

### 5.2 分区策略

**结论**：默认分区器（`partitioner.class=null` 时的内置逻辑，`BuiltInPartitioner`）——**有 key 用 murmur2 hash 取模，无 key 用粘性分区（sticky）**。

| 策略 | 行为 | 适用 |
| --- | --- | --- |
| key hash | `Utils.murmur2(key) % 分区数`，同 key 同分区 | 需要按 key 有序（订单号、用户 ID） |
| 粘性分区（2.4 引入，3.3 起默认） | 无 key 时"粘"住一个分区直到当前 batch 发出，再换下一个 | 无顺序要求，最大化攒批效率 |
| 自适应分区（3.3+，默认开） | 在粘性基础上按各分区 broker 的响应速度加权选择 | 缓解慢节点拖批 |
| 自定义 Partitioner | 实现 `Partitioner` 接口 | 业务路由（如按地域） |

**边界**：① 同 key 有序的前提是分区数不变（扩容破坏 hash 映射，见 2.3）；② 粘性分区提升吞吐但**无 key 消息不保证跨 batch 的顺序**；③ 自定义分区器要自己处理分区数变化与 null key。

**追问：为什么粘性比轮询好？**
轮询把消息均匀撒到所有分区，每个分区的 batch 都攒得慢、请求碎；粘性让消息集中到一个分区快速攒满大 batch，请求数更少、压缩率更高、吞吐更好。

### 5.3 幂等生产者：3.0 起默认开启

**结论**：`enable.idempotence=true`（**3.0 起默认**）保证**单分区、单会话内**重试不产生重复：broker 为每个生产者分配 **PID（Producer ID）+ epoch**，每条消息带**分区内递增序列号**，broker 侧 `ProducerStateManager` 按 (PID, epoch, seq) 去重。

约束与边界：

- 要求 `acks=all`、`retries>0`、`max.in.flight.requests.per.connection≤5`。4.0 起校验区分显式/默认（`ProducerConfig#postProcessAndValidateIdempotenceConfigs`）：**未显式配 enable.idempotence** 时 acks!=all / retries=0 仍静默关闭幂等（仅 log.info）；**显式 enable.idempotence=true 且冲突才抛 ConfigException**；max.in.flight>5 一律抛；
- **跨会话不保证**：producer 重启拿到新 PID，旧消息重试仍可能重复——跨重启去重要靠事务（transactional.id）或业务幂等；
- **只去重不保证跨分区原子性**：那是事务的事（7.3）。

**追问：为什么 max.in.flight≤5 还能保顺序？**
broker 为每个 (PID, 分区) 缓存最近 5 个 batch 的元数据，乱序到达的 batch 被 **broker 拒写（OutOfOrderSequence）+ 客户端重试恢复顺序，broker 不做重排**；超过 5 个在途请求，重试就可能出现"batch2 先落盘、batch1 重试后落盘"的乱序。幂等开启时客户端也会强制该上限。

### 5.4 顺序性的完整边界

**结论**：Kafka 只保证**分区内有序**；端到端顺序 = 同 key 同分区 + 幂等（或 inflight=1）+ 消费端单线程处理该分区。

| 破坏顺序的场景 | 原因 | 对策 |
| --- | --- | --- |
| 无 key 轮询/粘性 | 消息散落多分区 | 业务 key 路由 |
| 重试 + inflight>1 且未开幂等 | 失败 batch 重发时后面的 batch 已落盘 | 开幂等（≤5）或 inflight=1（吞吐降） |
| 分区扩容 | hash 映射变化 | 停写迁移 / 自定义路由 |
| 消费端多线程处理同一分区 | 处理完成顺序 ≠ 拉取顺序 | 分区内单线程，或按 key 二次分发到内存队列 |

### 5.5 关键参数速查（4.x 默认值）

| 参数 | 默认 | 说明 |
| --- | --- | --- |
| `acks` | all | 3.0 起默认 all（此前 1） |
| `enable.idempotence` | true | 3.0 起默认开启 |
| `retries` | 2147483647 | 实际受 delivery.timeout.ms 约束 |
| `delivery.timeout.ms` | 120000 | 发送总时限（含 linger 与重试） |
| `max.in.flight.requests.per.connection` | 5 | 幂等保序上限 |
| `batch.size` | 16384 | 单分区 batch 上限（字节） |
| `linger.ms` | **5**（4.0 起，此前 0） | 攒批等待，KIP-1030 调整 |
| `buffer.memory` | 33554432（32MB） | 全 producer 缓冲总量 |
| `compression.type` | none | 可选 gzip/snappy/lz4/zstd，推荐 lz4/zstd |
| `max.request.size` | 1048576（1MB） | 单请求上限，需与 broker `message.max.bytes` 对齐 |

### 5.6 发送可靠性实践

- **必须处理发送结果**：callback 记录失败 + 落库补偿，或关键链路用 `Future.get()` 同步确认；
- **大消息**：超过 1MB 要同步调大 producer `max.request.size`、broker `message.max.bytes`、topic `max.message.bytes`、`replica.fetch.max.bytes`（follower 复制大消息必需）、consumer `max.partition.fetch.bytes`（及 `fetch.max.bytes`），缺一不可；更推荐"大对象存对象存储、消息只带引用"；
- **本地消息表 / transactional outbox**：业务 DB 事务内写消息表，后台任务扫描发 Kafka——把"DB 与 MQ 的原子性"问题转化为"至少一次投递 + 幂等消费"，是比 Kafka 事务更通用的跨系统方案（见 7.6）。

---

## 6. 消费者与重平衡

### 6.1 poll 模型

**结论**：`KafkaConsumer#poll` 是**拉模型 + 单线程事件循环**：一次 poll 完成"发 Fetch、取回数据、触发 rebalance 回调、自动提交 offset"等所有协调工作，业务在两次 poll 之间处理消息。

```text
while (running) {
    records = consumer.poll(Duration.ofMillis(500));  // 协调 + 拉取
    process(records);                                // 业务处理
    consumer.commitSync();                           // 处理完再提交（手动模式）
}
```

要点：

- **拉模型**：消费速率由消费者自己控制（天然削峰），broker 不用维护每个消费者的推送状态；代价是空轮询——用 `fetch.min.bytes` + `fetch.max.wait.ms`（默认 500ms）长轮询缓解；
- **KafkaConsumer 非线程安全**：同一实例不能被多线程并发调用（`wakeup()` 除外）；要并行就"一消费者一线程"或"poll 线程 + 工作线程池"（后者要自己管 offset 提交时机）；
- **两次超时**：`max.poll.interval.ms`（默认 5min）约束"两次 poll 的最大间隔"，处理太慢会被踢出组；`session.timeout.ms`（默认 45s，3.0 起）约束心跳存活（classic 协议下由后台心跳线程维持）。

**追问：为什么不用 push？**
push 需要 broker 感知每个消费者的处理能力，容易压垮慢消费者；pull 把速率控制权交给消费者，且批量拉取 + 长轮询兼顾了吞吐与延迟。这是 Kafka 日志模型的必然选择。

### 6.2 消费组与 offset 管理

**结论**：消费组让"一份数据被一组实例分摊消费"；**组协调器（Group Coordinator）**是某个 broker——`hash(groupId) % 50` 定位到内部 topic `__consumer_offsets` 的某个分区，该分区 leader 所在 broker 即协调器。offset 就提交到这个 compacted topic（默认 50 分区、3 副本）。

| 提交方式 | 行为 | 风险 |
| --- | --- | --- |
| 自动提交（默认开，间隔 5s） | poll 时顺带提交上次拉取位置 | 提交了还没处理完 → 崩溃**丢消息**；处理完了还没到提交点 → 重启**重复** |
| `commitSync` | 阻塞提交，失败重试 | 吞吐略降，最稳 |
| `commitAsync` | 非阻塞，失败不重试 | 常配回调；关闭/rebalance 前补一次 sync |

**结论：生产环境关自动提交，处理完再手动提交，接受 at-least-once + 业务幂等**。`auto.offset.reset`（默认 latest）只在"无已提交 offset 或 offset 越界"时生效，不是"每次启动从哪读"的开关。

**追问：offset 存在消费者本地行不行？**
可以（`seek` 自管），但就失去了消费组协调与故障接管能力；把 offset 和业务结果放同一个 DB 事务里提交，反而是实现端到端 exactly-once 的经典手法（见 7.6）。

### 6.3 rebalance：触发与 classic 协议

**结论**：成员变化（加入/退出/崩溃）、订阅变化（正则匹配到新 topic）、分区数变化都会触发 rebalance。classic 协议两步走：**JoinGroup**（选一个消费者当 leader）→ leader 按 assignor 算分配 → **SyncGroup**（协调器下发结果）。

协议演进（面试高频线）：

| 阶段 | 版本 | 机制 | 痛点/收益 |
| --- | --- | --- | --- |
| eager（Range/RoundRobin/Sticky） | 早期 | 重平衡时**所有消费者先撤销全部分区**再重分 | stop-the-world，全组停消费 |
| cooperative（KIP-429） | 2.4 | **增量协作**：只撤销需要移动的分区，其余继续消费 | 大幅缩短停顿。注意：默认策略列表 [Range, CooperativeSticky] 按协议取交集，**默认实际跑 eager+Range**；需显式只配 CooperativeSticky 才走 cooperative |
| 静态成员（KIP-345） | 2.3 | `group.instance.id` 固定身份，session 超时内重启不触发 rebalance | 滚动发布不再抖动 |
| KIP-848 新协议 | 3.7 EA → 4.0 GA | 服务端计算分配 + 心跳驱动增量收敛 | 见 6.4 |

**追问：cooperative 为什么还要两轮？**
第一轮先让各方"释放需要让出的分区"，确认释放完成后第二轮才把这些分区交给新主——避免"一个分区短暂被两个消费者同时持有"。

### 6.4 KIP-848：新一代消费组协议

**结论**：KIP-848 把分配计算**从消费者 leader 移到服务端（group coordinator）**，用**心跳携带成员状态、服务端逐步收敛目标分配**，彻底去掉 JoinGroup/SyncGroup 的全局同步屏障——rebalance 不再 stop-the-world，大组（成百上千成员）扩展性质变。

要点：

- 客户端设 **`group.protocol=consumer`** 显式启用（客户端默认仍是 classic）；**服务端 4.0 起 GA**，upgrade finalize 后自动启用；新协议组用过的集群最低只能降级到 3.4.1；
- 服务端 assignor（`group.consumer.assignors`，默认 uniform/range）计算目标分配，成员通过 `ConsumerGroupHeartbeat` 上报已持有分区，服务端增量下发"该拿/该放"；
- 新协议下心跳/会话超时由服务端配置控制（`group.consumer.heartbeat.interval.ms` / `group.consumer.session.timeout.ms`），**客户端设置 `heartbeat.interval.ms` 或 `session.timeout.ms` 直接抛 ConfigException**；
- 客户端实现是 `AsyncKafkaConsumer`（后台线程做协调与预取，poll 只取本地缓冲），与 classic 的 `ConsumerCoordinator` 分属两套。

协议细节与源码见 [消费者专题](consumer-and-rebalance.md)。

**追问：4.x 集群里 classic 和 consumer 协议能共存吗？**
能，按组区分：老客户端继续 classic，新客户端设 `group.protocol=consumer` 走新协议；4.3 起协议开关进一步收敛到 feature version（`group.version`，KIP-1237）。

### 6.5 rebalance 风暴与参数治理

**结论**：线上最常见的消费故障是"**处理慢 → 超过 max.poll.interval.ms → 被踢出组 → rebalance → 处理更慢**"的恶性循环。

治理清单：

| 手段 | 说明 |
| --- | --- |
| 调小 `max.poll.records`（默认 500） | 单批处理时间控制在 max.poll.interval.ms 的 1/3 以内 |
| 调大 `max.poll.interval.ms` | 给慢处理留余量，但故障发现变慢 |
| 处理异步化 | poll 线程只分发，工作线程池处理；**offset 按批完成后再提交**，别提前 |
| 静态成员 | 滚动发布不触发 rebalance |
| 升级 KIP-848 | 成员变更增量收敛，根治大组抖动 |
| 排查 GC / 下游超时 | 心跳线程虽独立，但长 GC 会让整个进程失联 |

### 6.6 Share Groups（KIP-932）：Kafka 的队列语义

**结论**：4.2 生产可用的 **Share Groups** 让 Kafka 支持"一条消息只给组内一个消费者、逐条确认、消费者数可超过分区数"的**队列语义**——补上 Kafka 相对传统 MQ 的最大短板。版本线：**4.0 EA → 4.1 preview（`share.version=1`）→ 4.2 生产可用（KIP-1222 新增 RENEW 确认类型）→ 4.4 原生死信队列（KIP-1191，`share.version=2`）**。

机制要点（官方 design 文档口径）：

- 分区可分给组内**多个** share consumer；记录带**限时获取锁**（默认 30s，broker 级 `group.share.record.lock.duration.ms`，`share.record.lock.duration.ms` 是组级覆盖名）投递，锁内其他消费者拿不到；
- 逐条确认四种动作：**ACCEPT**（成功）、**RELEASE**（放回重投）、**REJECT**（标记不可处理、不再投递）、**RENEW**（续锁，还在处理）；不操作则锁超时自动释放；
- **投递次数计数**：超过上限的记录被归档，天然支持"毒丸消息"隔离（4.3 提供 `share.delivery.count.limit` 等组级配置）；**4.4 起支持原生死信队列（KIP-1191）**，超限记录可自动转入 DLQ；
- 每分区在途记录数受 `group.share.partition.max.record.locks` 限制，防止单消费者囤积。

**边界**：失去分区顺序保证；语义是 at-least-once（锁超时/RELEASE 都会重投）；状态存内部 topic `__share_group_state`（默认 3 副本，小集群要调低）。**4.2.1 修复了一个 share group 路径的严重死锁（KAFKA-20505），生产建议直接用 4.2.1+**。详见 [生态专题](ecosystem-and-new-features.md)。

---

## 7. 消息语义与事务

### 7.1 三种投递语义

**结论**：Kafka **默认 at-least-once**；三种语义由"生产端确认 + 消费端提交时机"组合决定：

| 语义 | 含义 | 达成方式 | 代价 |
| --- | --- | --- | --- |
| at-most-once | 可能丢，绝不重 | 生产端 retries=0；消费端**先提交后处理** | 丢消息 |
| at-least-once（默认） | 绝不丢，可能重 | acks=all + 重试；消费端**先处理后提交** | 重复，需幂等 |
| exactly-once | 不丢不重 | 幂等 + 事务（Kafka 内）；跨系统靠幂等/事务性下沉 | 吞吐与复杂度 |

**追问：exactly-once 是"恰好处理一次"吗？**
Kafka 事务保证的是**读写 Kafka 的原子性与去重**（exactly-once processing semantics），不是"副作用恰好执行一次"——消费时发了短信、调了外部接口，事务回滚不了这些副作用。端到端要靠业务幂等（7.6）。

### 7.2 幂等 vs 事务

| 维度 | 幂等生产者 | 事务生产者 |
| --- | --- | --- |
| 配置 | `enable.idempotence=true`（默认） | `transactional.id=xxx`（自动开启幂等） |
| 去重范围 | 单分区、单会话（PID 生命周期） | 跨分区原子写 + **跨重启**（transactional.id 稳定 PID） |
| 僵尸防护 | epoch 防旧会话乱序 | epoch fencing：同 transactional.id 新实例注册即废掉旧实例 |
| 消费端配合 | 无 | `isolation.level=read_committed` 才看不到未提交/中止数据 |
| 开销 | 几乎无 | 事务协调、marker、LSO 阻塞，吞吐下降 |

### 7.3 事务流程

**结论**：Kafka 事务 = **TransactionCoordinator（内部 topic `__transaction_state`）+ 两阶段提交 + 控制消息（marker）**，保证"多分区写入 + 消费位点提交"的原子性。

```mermaid
sequenceDiagram
    participant P as Producer
    participant TC as TransactionCoordinator
    participant B as 各分区 Broker
    participant C as read_committed Consumer
    P->>TC: initTransactions()（transactional.id → PID+epoch，fence 僵尸）
    P->>B: send()（首次发送登记分区，classic 协议发 AddPartitionsToTxn，4.x TV2 由服务端隐式注册）
    P->>TC: commitTransaction()
    TC->>TC: 写 PREPARE_COMMIT 到 __transaction_state（阶段一）
    TC->>B: WriteTxnMarkers：向各分区写 COMMIT 控制记录（阶段二）
    B-->>C: LSO 推进，事务内数据可见
    TC->>TC: 写 COMPLETE_COMMIT，事务结束
```

要点：

- `sendOffsetsToTransaction` 把**消费位点也纳入同一事务**——这是 consume-transform-produce 模式原子性的关键；
- 中止事务的数据**仍物理存在**，靠 marker + `.txnindex` 让 read_committed 消费者过滤；
- 事务超时（`transaction.timeout.ms`，默认 60s）由 coordinator 主动中止，防止悬挂事务永久卡住 LSO。

**追问：read_uncommitted 消费者会看到什么？**
能看到未提交甚至已中止事务的消息（HW 以下全可见）——所以"Kafka 默认隔离级别是读未提交"，要事务语义必须显式 `isolation.level=read_committed`。

### 7.4 LSO 与 read_committed

**结论**：**LSO（Last Stable Offset）= 第一个未完成事务的起始 offset**，read_committed 消费者最多读到 LSO（≤ HW）；事务提交/中止后 LSO 前移。

代价：**一个长事务/悬挂事务会卡住整个分区的 read_committed 消费**（LSO 不动，后面的消息全看不到）。这就是 KIP-890 要解决的问题。

### 7.5 KIP-890：事务服务端防御

**结论**：KIP-890 分两步落地——**3.6 引入事务分区校验**（防止 producer 挂了留下 hanging transaction 卡死 LSO）；**4.0 完整启用服务端防御**：4.0 客户端**每个事务提交都 bump producer epoch**，服务端校验 epoch，僵尸 producer 的写入被直接拒绝。

工程影响：新增 `TransactionAbortableException`，应用收到它或 `TimeoutException` 都应 abort 当前事务重来；4.0 起幂等配置校验区分显式/默认——显式 enable.idempotence=true 且冲突抛 ConfigException，未显式配置时仍静默关闭幂等（见 5.3）。细节见 [Exactly-Once 专题](exactly-once-and-transactions.md)。

### 7.6 端到端 exactly-once 的边界

**结论**：Kafka 事务只覆盖 **Kafka → Kafka**（consume-transform-produce）；数据进出外部系统时，exactly-once 要靠架构补：

| 场景 | 方案 |
| --- | --- |
| Kafka → Kafka 流处理 | 事务 + sendOffsetsToTransaction（Streams 的 EOS 即此封装） |
| Kafka → DB | **幂等写**（唯一键 upsert）；或 offset 与业务结果同库事务提交 |
| DB → Kafka | **本地消息表 / transactional outbox + CDC**（如 Debezium 读 binlog），避免"写库成功发消息失败" |
| Kafka → 外部副作用（短信/支付） | 业务幂等键 + 去重表，事务帮不了你 |

**面试立场**：多数业务选 **at-least-once + 幂等消费**，比强上事务更简单可靠；事务留给"多 topic 原子写、位点与输出必须一致"的流处理场景。

---

## 8. 工程可靠性

### 8.1 全链路防丢

**结论**：丢消息只可能发生在三段——**生产端没确认成功、broker 端副本没兜住、消费端提交了没处理完的位置**；防丢是配置组合 + 流程纪律，不是单点开关。

| 环节 | 丢失场景 | 对策 |
| --- | --- | --- |
| 生产端 | 异步 send 不看结果；acks=1 时 leader 挂；重试耗尽 | acks=all + minISR=2 + RF=3；处理 callback；关键业务 outbox |
| broker | unclean 选举让落后副本上位；RF=1；全副本掉电（页缓存未刷盘） | unclean=false（或用 ELR）；RF≥3 + 跨 rack；多机房容灾 |
| 消费端 | 自动提交先于处理完成；提交后处理失败 | 关自动提交，**处理成功后再提交**；失败进重试/死信 |

**追问：acks=all + minISR=2 就绝对不丢吗？**
不是。ISR 动态收缩瞬间的窗口、全副本同时掉电、消费端提交后崩溃（这是"丢处理"不是"丢消息"）都需要额外兜底——所以核心链路要有**对账**。

### 8.2 全链路防重与幂等消费

| 重复来源 | 机制 | 对策 |
| --- | --- | --- |
| 生产重试 | 网络抖动导致 broker 已写入但响应丢失 | 幂等生产者（会话内）；跨重启用事务或业务去重 |
| 消费重平衡 | 处理完没提交，分区被重新分配 | 业务幂等兜底 |
| offset 提交失败 | 提交超时但实际成功/失败不确定 | 幂等消费 |
| 事务中止重处理 | abort 后消费者回退位点重读 | 处理逻辑可重入 |

**幂等消费三板斧**：① 唯一业务键 + DB 唯一索引（insert 冲突即跳过）；② Redis `SETNX` 去重键 + TTL（注意 TTL 与重放窗口的关系）；③ 状态机校验（订单已从 A→B，重复的 A→B 消息直接忽略）。**去重键要来自业务（订单号），不能用 offset**——重放/跨集群 offset 会变。

### 8.3 积压排查与处理

**结论**：积压 = **HW − 消费组已提交 offset**（lag；`kafka-consumer-groups.sh` 的 LOG-END-OFFSET 列实为 HW，Admin 默认 read_uncommitted）；客户端 `records-lag` = HW − position。处理思路是"先定位瓶颈在生产还是消费，再决定扩容还是降级"。

排查步骤：

1. `kafka-consumer-groups.sh --describe --group X` 看各分区 lag 分布：**均匀涨**→消费能力不足；**个别分区涨**→数据倾斜（热点 key）或该消费者故障；
2. 看消费端：处理耗时、GC、下游 DB/RPC 延迟、是否 rebalance 风暴（6.5）；
3. 看生产端：是否流量突增（BytesInPerSec）、是否有异常重发。

处理手段（按优先级）：

| 手段 | 说明 | 注意 |
| --- | --- | --- |
| 扩消费者 | 加到等于分区数为止 | 超过分区数无效（除非 Share Groups） |
| 扩分区 + 扩消费者 | 分区数不够时的根本解 | 破坏 key hash 顺序；要提前容量规划 |
| 优化单条处理 | 批量写 DB、异步化非核心步骤、缓存 | 异步化后 offset 提交时机要重设计 |
| 临时扩容转发 | 原 topic 消息快速转发到 N 倍分区的新 topic，临时消费组处理 | 经典应急方案，争取时间 |
| 降级/丢弃 | 非核心消息跳过（seek 到最新）、过期消息直接丢 | 业务确认可丢才做 |

**追问：lag 降不下来但消费者 CPU 很闲？**
瓶颈大概率在下游（DB 锁、RPC 超时）或单分区串行处理；也可能是 `max.poll.records` 太小导致往返开销占比高。先看处理耗时分布再动手。

### 8.4 延迟消息与死信队列

**结论**：Kafka **原生不支持按消息延迟投递，也没有原生 DLQ**——这是日志模型的取舍，工程上要自己搭或换工具。

延迟消息方案：

| 方案 | 做法 | 评价 |
| --- | --- | --- |
| 外部定时服务 | 时间轮/Redis zset/DB 扫描到期后写入目标 topic | 精度可控，多一套系统 |
| 分级延迟 topic | delay-5s / delay-1m / delay-10m…消费者到期拉取转发 | 实现简单，精度受档位限制 |
| 换 RocketMQ | 4.x 延迟级别 / 5.x 任意时间定时消息 | 原生支持，代价是引入另一套 MQ |

死信方案：消费端 catch 异常 → 重试 N 次（可配退避）→ 仍失败写入 `xxx.DLQ` topic + 告警 + 人工/补偿处理。Spring Kafka 的 `DefaultErrorHandler` + `DeadLetterPublishingRecoverer` 是现成实现；重试可拆 `retry-1/retry-2` 多级 topic 实现退避。**Share Groups（6.6）的投递计数 + 超限归档是原生的"毒丸隔离"，4.4 起更支持原生死信队列（KIP-1191，`share.version=2`）；传统消费组的 DLQ 仍需自建**。

### 8.5 关键监控指标

| 层 | 指标 | 告警含义 |
| --- | --- | --- |
| broker | `UnderReplicatedPartitions` | >0 即有副本掉出 ISR，持续则可靠性下降 |
| broker | `OfflinePartitionsCount` | >0 有分区无 leader，读写受损 |
| broker | `ActiveControllerCount` | 全集群应恒为 1 |
| broker | `RequestHandlerAvgIdlePercent` | <30% 说明 IO 线程池吃紧 |
| broker | `IsrShrinksPerSec` / `IsrExpandsPerSec` | 频繁抖动 → 磁盘/网络/GC 问题 |
| broker | `BytesInPerSec` / `BytesOutPerSec`、请求队列时间 | 容量与延迟水位 |
| producer | `record-error-rate` / `record-retry-rate` | 发送失败/重试升高 |
| producer | `buffer-available-bytes` | 趋近 0 → 发送阻塞风险 |
| consumer | `records-lag-max` | 积压核心指标 |
| consumer | rebalance 频率 / `commit-latency-avg` | 消费组稳定性 |

### 8.6 常见生产坑清单

- **分区数拍脑袋**：过少限并行、过多拖垮 controller 与 rebalance（2.3）；
- **大消息多处配置不一致**：producer/broker/topic/replica/consumer 各处上限都要对齐（5.6）；
- **磁盘写满**：retention 配置失误或 compact topic 膨胀，broker 直接拒写；日志目录水位要告警；
- **页缓存被挤占**：同机部署其他吃内存服务，tail read 退化为磁盘读，吞吐骤降；
- **消费者多线程误用**：共享一个 KafkaConsumer 实例并发 poll 直接抛异常（6.1）；
- **升级 4.x 不查客户端**：老于 2.1 的客户端协议被移除（KIP-896），Java 基线 broker 17 / client 11。

---

## 9. 生态与选型

### 9.1 四大 API 与生态全景

| 组件 | 定位 | 一句话 |
| --- | --- | --- |
| Producer / Consumer API | 收发消息 | 本文 5、6 章 |
| Admin API | 运维管理 | topic/ACL/配额/特性版本管理 |
| Kafka Connect | 数据集成框架 | source/sink 连接器，免写代码搬数据 |
| Kafka Streams | 流处理库（非集群） | 嵌在应用里的 DSL/Processor API，状态存本地 |
| MirrorMaker 2 | 跨集群复制 | 基于 Connect，灾备/多活（4.0 移除 MM1） |

### 9.2 Kafka Connect

**结论**：Connect 是**声明式数据管道**：source connector 把外部系统变更写进 Kafka，sink connector 把 Kafka 数据写进外部系统；worker 集群分布式运行，config/offset/status 存内部 topic，任务自动故障转移。

要点：SMT（Single Message Transform）做轻量转换；**KIP-618（3.3）让 source connector 支持 exactly-once**（offset 与记录同事务写入）；sink 端一致性仍取决于下游幂等/事务能力。适用：DB CDC、ES/数仓同步、SaaS 集成——**别用消费者手写这些管道**。

### 9.3 Kafka Streams

**结论**：Streams 是**库不是集群**：应用内嵌拓扑，KStream（事件流）/ KTable（changelog 表）二元模型，状态存本地 RocksDB + changelog topic 容错，支持窗口、join、聚合。

要点：EOS v2（KIP-447，2.5）把"每任务一个 producer"优化为共享，事务开销大降；**KIP-1071 把 Streams 的 rebalance 也搬到服务端**（4.1 EA → 4.2 GA），大拓扑扩缩容不再客户端风暴——注意 4.2.0 的 classic→streams 组迁移有 bug（KAFKA-20254），**4.2.1 起才安全**。与 Flink 的取舍：轻量库级处理选 Streams，复杂事件时间/大状态/独立集群运维选 Flink。

### 9.4 分层存储（KIP-405）

**结论**：**3.6 EA → 3.9 GA** 的分层存储把冷 segment 搬到远端（S3/HDFS），本地只留热数据——**存储成本与集群弹性解耦**：保留期可以拉到数月甚至永久，扩容/恢复不再需要全量搬数据。

机制：`remote.log.storage.system.enable` 开总开关，topic 级 `remote.storage.enable` + `local.retention.ms/bytes` 控制本地热数据窗口；**RemoteStorageManager（RSM）/ RemoteLogMetadataManager（RLMM）是 SPI，官方不带生产实现**，要接插件（如 Aiven/Uber 开源实现）。

边界（官方文档口径，4.3）：**不支持 compacted topic**；tiered 相关 admin 操作要 3.0+ 客户端；远端读延迟显著高于本地页缓存，冷数据回溯是"能读"不是"快读"；禁用顺序有讲究（先关 topic 再关 broker）。详见 [生态专题](ecosystem-and-new-features.md)。更远的演进方向是 **Diskless/brokerless**（KIP-1150，已 accepted 尚未实现）：写入路径直落对象存储、broker 退化为无状态计算层，见生态专题第 4 章。

### 9.5 与 RocketMQ / RabbitMQ / Pulsar 对比

| 维度 | Kafka | RocketMQ | RabbitMQ | Pulsar |
| --- | --- | --- | --- | --- |
| 定位 | 日志/事件流平台 | 业务消息中间件 | 传统消息代理 | 云原生消息+流统一 |
| 吞吐 | 百万级/s（批量+日志） | 十万级/s | 万级/s | 高（分层架构） |
| 延迟 | ms~几十 ms | ms 级 | 微秒~ms 级 | ms 级 |
| 顺序 | 分区内有序 | 队列内有序 | 单队列有序 | 分区内有序 |
| 延迟消息 | 无原生（自建，8.4） | 原生（4.x 18 级 / 5.x 任意时间） | 4.4+ quorum 原生（`x-opt-delivery-time`）；4.3 delayed retry；更早用 TTL+DLX/插件（插件已归档） | 原生 |
| 事务消息 | Kafka 事务（流场景） | 半消息+回查（业务场景） | 无分布式事务消息 | 无 |
| 死信/重试 | 消费组自建；Share Groups 4.4 起原生 DLQ（KIP-1191） | 原生重试队列+DLQ | 原生 DLX | 原生 |
| 存储模型 | broker 本地日志+分层存储 | broker 本地 commitlog | classic 每队列索引/存储、quorum Raft 日志、stream 追加段 | 计算存储分离（BookKeeper） |
| 生态 | Connect/Streams 最强 | 阿里系业务生态 | AMQP 多语言 | 多租户/跨地域复制 |

**选型结论（面试直接背）**：

- 日志、埋点、CDC、流处理、多下游重放 → **Kafka**；
- 电商/金融业务消息，要延迟、事务消息、重试死信全家桶 → **RocketMQ**；
- 复杂路由（exchange/binding）、企业集成、中小吞吐低延迟 → **RabbitMQ**；
- 多租户、跨地域、存算分离弹性、消息+流一套系统 → **Pulsar**（代价是 BookKeeper 运维复杂度）。

**追问：Kafka 加了 Share Groups 是不是就能替代 RocketMQ？**
队列语义补齐了，但延迟消息、事务消息回查、成熟的重试/死信工作流仍有差距；反过来 RocketMQ 的吞吐与流生态不如 Kafka。**按主场景选，别指望一个 MQ 全覆盖**。

---

## 10. 版本演进（加分项）

| 版本 | 关键特性 | 面试价值 |
| --- | --- | --- |
| 0.7（2011 开源） | LinkedIn 诞生，基础 pub/sub | 出身与日志模型初衷 |
| 0.8（2013） | **副本机制** | 高可用的起点 |
| 0.9（2015） | 新 consumer API、安全（SSL/SASL）、配额 | 消费组协调器模型成型 |
| 0.10（2016） | Kafka Streams、消息格式 v1（时间戳） | 流处理生态起点 |
| 0.11（2017） | **幂等、事务、消息格式 v2、Leader Epoch（KIP-101）** | 语义体系的地基 |
| 2.3~2.5（2019~2020） | 静态成员（KIP-345）、cooperative rebalance（KIP-429）、粘性分区（KIP-480）、EOS v2（KIP-447） | rebalance 与顺序性演进 |
| 2.8（2021） | KRaft EA | 去 ZK 的起点 |
| 3.0（2021） | **幂等默认开启、acks 默认 all**、session.timeout 默认 45s | "默认值变迁"高频题 |
| 3.3（2022） | KRaft 生产可用（KIP-500/833） | 新集群默认 KRaft |
| 3.4~3.5（2023） | ZK→KRaft 在线迁移引入（KIP-866，3.4 EA）、ZK 模式标记废弃（3.5） | 迁移路径 |
| 3.6~3.7（2023） | 分层存储 EA（KIP-405）、**ZK 迁移生产可用（3.6）**、事务分区校验（KIP-890）、KIP-848 EA | 新特性预览期 |
| 3.9（2024） | 分层存储 GA、动态 controller quorum、**最后一个 ZK 版本（迁移桥梁）** | 升级 4.x 的跳板 |
| 4.0（2025-03） | **仅 KRaft**；KIP-848 GA；ELR preview；Share Groups EA；KIP-890 完整启用；broker Java 17 / client Java 11；`linger.ms` 默认 5（KIP-1030）；移除 v0/v1 格式与 2.1 前客户端协议（KIP-896） | 当代基线 |
| 4.1（2025-09） | Share Groups preview；ELR 新集群默认；Streams 服务端 rebalance EA（KIP-1071） | 特性推进 |
| 4.2（2026-02） | **Share Groups 生产可用（RENEW 确认）**；Streams 服务端 rebalance GA；Java 25 支持 | 队列语义补齐 |
| 4.3（2026-05-22） | follower 可从 tiered offset 拉取、broker/log dir cordoning（KIP-1066）、Share Groups 组级配置增强（KIP-1240）、组协议配置收敛到 feature version（KIP-1237）、KIP-1274 提示弃用 classic 消费协议 | 4.x 中期增强 |
| 4.4（2026-10-22） | **Share Groups 死信队列（KIP-1191，`share.version=2`）**、Streams 事务性 state store（KIP-892）、controller 注销（KIP-1312）、`broker.id` 废弃（KIP-1232） | 当前最新 |

**能说清"3.0 为什么把幂等设为默认""4.0 为什么敢删 ZooKeeper""KIP-848 解决了 classic 协议什么结构性问题"，就已经超过大多数候选人。**

---

## 11. 快问快答 40 题

| # | 问题 | 一句话答案 |
| --- | --- | --- |
| 1 | Kafka 的本质 | 分布式提交日志 / 事件流平台 |
| 2 | 为什么分区是并行单位 | 组内一个分区最多分给一个消费者 |
| 3 | 分区能减吗 | 不能，只能增，且破坏 key hash 顺序 |
| 4 | 消息物理上存哪 | topic-分区目录的 segment 文件，append-only |
| 5 | 顺序写为什么快 | 磁盘顺序 IO + 页缓存，避免寻道 |
| 6 | 零拷贝是什么 | sendfile（FileChannel.transferTo）跳过用户态 |
| 7 | 零拷贝何时失效 | SSL 加密、分层存储远程读（重压缩破坏的是端到端压缩，非 fetch 零拷贝） |
| 8 | 稀疏索引 | 每 4KB 一条索引，二分 + 顺序扫描 |
| 9 | delete vs compact | 按时间/大小删段 vs 每 key 留最新值 |
| 10 | ISR 是什么 | 与 leader 同步的副本集合（含 leader） |
| 11 | 消息何时 committed | ISR 全部副本写入 |
| 12 | HW 是什么 | ISR 最小 LEO，消费者可见边界 |
| 13 | LEO 是什么 | 日志下一条待写入 offset |
| 14 | Leader Epoch 解决什么 | 只按 HW 截断导致的数据丢失/分歧 |
| 15 | acks=all 保证什么 | 当前 ISR 全部写入，需配 minISR |
| 16 | min.insync.replicas 作用 | acks=all 时 ISR 不足拒绝写入 |
| 17 | unclean 选举 | 允许落后副本当 leader，丢数据换可用，默认关 |
| 18 | ELR 是什么 | controller 记录的 ISR 外可安全当选副本（4.1 新集群默认） |
| 19 | 幂等默认值 | 3.0 起 enable.idempotence=true |
| 20 | 幂等原理 | PID + epoch + 分区内序列号去重 |
| 21 | 幂等边界 | 单分区单会话，跨重启靠事务/业务幂等 |
| 22 | transactional.id 作用 | 跨重启稳定 PID + epoch fencing 僵尸 |
| 23 | LSO 是什么 | 第一个未完成事务的 offset，read_committed 边界 |
| 24 | 默认语义 | at-least-once |
| 25 | 默认分区策略 | 有 key murmur2 hash，无 key 粘性分区 |
| 26 | 粘性分区器 | 粘住一个分区攒满 batch 再换，提升批量效率 |
| 27 | linger.ms 默认 | 4.0 起 5ms（此前 0） |
| 28 | 怎么保证顺序 | 同 key 同分区 + 幂等（inflight≤5）+ 分区内单线程处理 |
| 29 | offset 存哪 | __consumer_offsets（50 分区，compact） |
| 30 | 自动提交风险 | 提交与处理的时间窗导致丢/重 |
| 31 | max.poll.interval vs session.timeout | 处理超时 vs 心跳存活超时 |
| 32 | KIP-848 解决什么 | 服务端分配 + 增量收敛，去掉全局同步屏障 |
| 33 | 新消费协议怎么开 | 客户端 group.protocol=consumer（服务端 4.0 GA） |
| 34 | Share Groups 是什么 | 队列语义：逐条确认、消费者可超分区数（4.2 生产可用，4.4 起原生 DLQ） |
| 35 | KRaft 取代了什么 | ZooKeeper 元数据管理，__cluster_metadata Raft 日志 |
| 36 | 哪个版本移除 ZK | 4.0（3.9 是迁移桥梁） |
| 37 | 积压怎么办 | 定位 lag 原因 → 扩消费者/分区 → 优化处理 → 必要时降级 |
| 38 | Kafka 支持延迟消息吗 | 原生不支持，外部定时器或分级延迟 topic |
| 39 | 分层存储 | 冷段搬远端（KIP-405，3.9 GA），不支持 compact topic |
| 40 | Kafka vs RocketMQ 怎么选 | 日志/流选 Kafka；延迟/事务消息等业务消息选 RocketMQ |

---

## 12. 面试答题模板与反问

### 12.1 万能结构：背景 → 方案 → 权衡 → 结果

问"你排查过什么 Kafka 相关的线上问题"：

> **背景**：大促期间订单消费组 lag 涨到百万级，下游积分延迟超半小时。
> **排查**：`kafka-consumer-groups.sh --describe` 发现 lag 集中在少数分区——热点商家 key 导致倾斜；同时单条处理里有一次同步 RPC，P99 800ms，500 条一批经常逼近 max.poll.interval.ms 触发 rebalance，形成恶性循环。
> **方案**：短期把热点 key 拆散（key 加盐 + 下游按原 key 聚合）、调小 max.poll.records、RPC 改批量异步；中期扩分区并升级 KIP-848 协议消除 rebalance 抖动；监控补 records-lag-max 与 rebalance 频率告警。
> **权衡**：没有盲目加消费者——分区数没变之前加了也空闲；也没有直接丢弃消息，积分业务要求最终一致。
> **结果**：lag 峰值从百万降到万级，沉淀了"积压排查 SOP"与分区容量规划规范。

### 12.2 三个高频场景题的答题骨架

- **"设计一条不丢消息的链路"**：生产端 acks=all + minISR=2 + RF=3 + callback/outbox → broker 端 unclean=false + 跨 rack → 消费端处理后手动提交 + 幂等 → 对账兜底。最后主动说边界（8.1）。
- **"积压 10 倍流量怎么办"**：先定位（生产突增还是消费变慢）→ 消费者扩到分区数 → 不够就临时转发到多倍分区新 topic → 优化单条处理 → 非核心降级。强调"分区数是并行度天花板"。
- **"分区数怎么定"**：目标吞吐 ÷ 单分区实测能力、消费并行度、key 顺序约束、元数据/rebalance 开销四个维度，给出"只能增不能减、扩容破坏 hash 顺序"的边界。

### 12.3 不会答时怎么办

不要编。可以说：

- "这块我没在生产实践过，我的理解是……（讲机制），如果是我会先在测试集群用 xxx 指标验证。"
- 把问题拉回熟悉的相邻领域："这个和我们处理 rebalance 风暴的思路类似，本质都是把全局停顿改成增量收敛……"

面试官更怕"张口就来"，不怕"知道边界"。

### 12.4 可以反问的问题

- 你们的 Kafka 升到 4.x / 迁移 KRaft 了吗？ZK 迁移是怎么推进的？
- 消费组用 classic 还是 KIP-848 新协议？大组 rebalance 抖动怎么治理？
- 有没有上分层存储或 Share Groups？冷数据保留策略和队列场景怎么选的？
- 消息可靠性靠配置组合还是 outbox + 对账？积压告警的阈值怎么定？

这些问题能让面试官感觉你真的运维过 Kafka 集群，而不是只写过 `send`/`poll`。

---

## 13. 参考资料

- Kafka 官方文档（4.x 新结构）：<https://kafka.apache.org/documentation/>
  - 设计原理（持久化、零拷贝、语义、副本、Share Groups）：<https://kafka.apache.org/43/design/design/>
  - 生产者配置：<https://kafka.apache.org/43/configuration/producer-configs/>；消费者配置：<https://kafka.apache.org/43/configuration/consumer-configs/>
  - 升级说明（各版本 notable changes）：<https://kafka.apache.org/43/getting-started/upgrade/>
  - KRaft：<https://kafka.apache.org/43/operations/kraft/>；分层存储：<https://kafka.apache.org/43/operations/tiered-storage/>；消费重平衡协议：<https://kafka.apache.org/43/operations/consumer-rebalance-protocol/>；ELR：<https://kafka.apache.org/43/operations/eligible-leader-replicas/>
- KIP 索引（Kafka Improvement Proposals）：<https://cwiki.apache.org/confluence/display/KAFKA/Kafka+Improvement+Proposals>（本文涉及 KIP-101/345/392/405/429/447/480/500/618/679/794/833/848/853/866/890/892/896/932/966/1030/1066/1071/1150/1191/1222/1232/1237/1240/1274/1312）
- 源码锚点（4.x trunk，按域分组；3.x~4.x 部分类从 core 迁移到 storage / group-coordinator / raft 模块，专题文档有详细走读）：
  - 生产者：`KafkaProducer#send` / `KafkaProducer#doSend`、`RecordAccumulator#append`、`Sender#run`、`BuiltInPartitioner`（粘性分区）、`Utils#murmur2`
  - 网络与请求：`SocketServer`（Acceptor/Processor）、`Processor#run`、`RequestChannel`、`KafkaRequestHandler#run`、`KafkaApis#handleProduceRequest` / `KafkaApis#handleFetchRequest`、`DelayedOperationPurgatory#tryCompleteElseWatch`、`TimingWheel#add`
  - 存储：`UnifiedLog`（3.0 及以前名为 `Log`，3.1 起更名 UnifiedLog（Scala core）；4.1 起 Java 化迁至 storage 模块）、`LogSegment#read`、`FileRecords#writeTo`（transferTo 零拷贝）、`OffsetIndex`（mmap 稀疏索引）、`LogManager#cleanupLogs`、`Cleaner#clean`（compaction）
  - 副本：`ReplicaManager#appendRecords` / `ReplicaManager#fetchMessages`、`Partition#makeLeader`、`LeaderEpochFileCache`（epoch 截断）
  - 语义：`ProducerStateManager`（PID+seq 去重）、`TransactionCoordinator`、`TransactionMarkerChannelManager`（事务 marker）
  - 消费者：`KafkaConsumer#poll`、`Fetcher`、`ConsumerCoordinator`（classic 协议）、`AsyncKafkaConsumer`（KIP-848 客户端实现）、`GroupMetadataManager`（__consumer_offsets）
  - KRaft：`KafkaRaftClient`、`QuorumController`、`MetadataLoader`
- 《Kafka 权威指南》（O'Reilly，Kafka: The Definitive Guide）—— 概念与工程实践入门
- 《深入理解 Apache Kafka》—— 核心设计与源码分析的中文参考
- Apache Kafka 官方博客发布公告：<https://kafka.apache.org/blog>；4.4.0 公告（2026-10-22）：<https://kafka.apache.org/blog/2026/10/22/apache-kafka-4.4.0-release-announcement/>

> 说明：本文版本事实以官方升级说明、配置文档与发布公告核对为准。KIP-853（3.9 动态 quorum）已由 3.9 官方公告证实；KIP-866 于 3.4 引入（EA）见官方 KIP 索引与 3.4 发布公告，"3.6 迁移生产可用"为社区通行口径（官方 3.6 升级说明仅提示迁移 bug 需 3.6.2+），引用时请注意。

---

## 附：一页速记

**模型层**
1. Kafka = 分区提交日志：消息不删、offset 自管、可重放；分区是并行/顺序/扩容单位，只能增不能减。
2. 流模型（消费组，分区为单位）vs 队列模型（Share Groups，逐条确认，4.2 生产可用，4.4 起原生 DLQ）。

**架构层**
3. Broker 存日志，Controller 管元数据；4.0 起仅 KRaft：元数据即 __cluster_metadata Raft 日志，3.9 是 ZK 迁移桥梁。
4. 请求处理 = Acceptor + Processor（网络）+ RequestChannel + Handler（IO）+ Purgatory 时间轮（延迟操作）。

**存储层**
5. 快的五支柱：顺序写、页缓存、sendfile 零拷贝（SSL/分层远程读会破坏）、批级压缩、分区并行；索引用 mmap。
6. 稀疏索引每 4KB 一条：定位 segment → 二分索引 → 顺序扫描；delete 删段，compact 留每 key 最新值。

**副本层**
7. committed = ISR 全部写入；HW = ISR 最小 LEO，消费者只能读 HW（或 LSO）以下。
8. Leader Epoch 修复 HW 截断的丢数据/分歧；防丢组合：RF=3 + minISR=2 + acks=all + unclean=false。
9. ELR（4.1 新集群默认）：ISR 外但可安全当选的副本，介于"丢数据"与"离线"之间的档位。

**生产层**
10. send 异步：主线程攒批（RecordAccumulator），Sender 线程发送；linger.ms 4.0 起默认 5ms。
11. 有 key murmur2 hash，无 key 粘性分区；幂等 3.0 起默认开：PID+epoch+seq，单分区单会话，inflight≤5 保序。

**消费层**
12. poll 单线程非线程安全；关自动提交、处理完再提交；offset 存 __consumer_offsets（compact）。
13. rebalance 演进：eager → cooperative（2.4）→ 静态成员（2.3）→ KIP-848 服务端增量收敛（4.0 GA，客户端 group.protocol=consumer）。
14. 处理慢 → max.poll.interval.ms 超时 → 踢出组 → 风暴；调批大小、异步化、静态成员、新协议。

**语义层**
15. 默认 at-least-once；幂等去重（会话内），事务管跨分区原子 + 跨重启 fencing；LSO 卡 read_committed。
16. KIP-890：3.6 校验、4.0 每事务 bump epoch；端到端 exactly-once 出 Kafka 就要幂等/outbox/对账。

**工程层**
17. 防丢三段：生产确认、副本兜底、消费提交时机；防重靠业务幂等键，别用 offset。
18. 积压 = HW − committed（工具 LOG-END-OFFSET 列实为 HW）；扩消费者 ≤ 分区数，不够扩分区或临时转发；延迟消息原生没有，死信消费组自建、Share Groups 4.4 起原生 DLQ。
19. 选型：日志/流 Kafka，业务消息 RocketMQ，复杂路由 RabbitMQ，存算分离多租户 Pulsar。
20. 版本线：0.11 幂等事务 → 3.0 幂等默认 → 3.3 KRaft 生产 → 3.9 分层 GA/最后 ZK → 4.0 仅 KRaft + KIP-848 GA → 4.2 Share Groups 生产 → 4.4 Share Groups DLQ。

**一句话**
> Kafka 的所有面试题，最终都指向同一个判断：**你知不知道自己正在用"分区日志 + ISR + offset"换取吞吐与可重放，并且清楚这个交换在顺序、延迟与语义上的代价，以及线上由谁来兜底。**

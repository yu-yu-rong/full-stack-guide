# RocketMQ 常见面试题总结

> 一句话概括：RocketMQ 面试考的从来不是"会不会发消息"，而是"你能不能讲清 **CommitLog + ConsumeQueue 这套存储模型**如何用**顺序写换堆积能力**，以及**事务消息、延迟消息、重试死信、rebalance** 这些业务级能力各自在什么边界内成立、代价落在谁身上"。

预计阅读时间：大约 100 分钟

本文以 **Apache RocketMQ 5.5.x（最新 5.5.1，2026-08-20 发布）** 为版本基线：5.0（2022-09-09）起提供 Proxy + gRPC 新客户端与 POP 无状态消费，remoting 4.x 客户端仍兼容运行；4.x 只在对比与迁移时出现，并注明"适用于 4.x / 兼容模式"。版本归属、默认值以官方文档、release notes 与 apache/rocketmq 源码核对为准，未能核实的说法集中列在第 12 节末。

按面试真实提问顺序组织：基础认知 → 架构与流转 → 存储 → 生产者 → 消费者 → 定时/延迟与过滤 → 高可用与运维 → 选型 → 版本演进 → 快问快答 → 答题模板。每题给「一句话结论 + 展开要点 + 追问方向」，并主动写边界。

---

## 0. 怎么用这篇文档

### 0.1 答题四段式

问"RocketMQ 怎么保证消息不丢失"，只答"同步刷盘 + 同步复制"只能拿 30 分——那只覆盖存储一段。

| 层次 | 内容 | 作用 |
| --- | --- | --- |
| ① 结论 | 一句话给出判断 | 让面试官知道你有整体认知 |
| ② 机制 | 关键实现原理，2~4 个点 | 证明不是背的 |
| ③ 边界 | 什么时候不成立 / 代价是什么 | **区分中级和高级的分水岭** |
| ④ 实践 | 项目里怎么用、踩过什么坑 | 把知识变成经验 |

例：

> RocketMQ 没有单个"不丢"开关，它把可靠性拆成**生产、存储、消费**三段。
>
> **生产**：同步 `send()` 拿到 `SEND_OK` 才算成功（异步/oneway 都可能"客户端以为成功、broker 没落盘"），失败由客户端重试（默认 3 次）；跨系统一致性用事务消息或本地消息表。**存储**：`SYNC_FLUSH` 保证返回前已 fsync（异步默认 500ms 刷一次，进程崩溃不丢、掉电丢最近一段）；`SYNC_MASTER` 保证 slave 也写成功才返回。**消费**：处理成功再提交位点，失败进 `%RETRY%`、16 次后进 `%DLQ%`；重复是常态，业务必须幂等。
>
> **边界**：双同步会把单条 RT 从毫秒级推到数毫秒、吞吐降一个量级；而"消费成功、offset 已提交、进程随后崩溃"属于丢处理不是丢消息，配置兜不住，只能对账。所以我们做的是"同步发送 + 同步刷盘 + 同步复制 + 消费幂等 + 日终对账"，不是只调两个参数。

### 0.2 面试官的四个考察层次

| 层次 | 典型问法 | 期望 |
| --- | --- | --- |
| 会不会用 | Topic/Queue/Tag/Group 是什么，三种发送方式区别 | 知道核心概念与基本 API |
| 懂不懂原理 | 为什么快、CommitLog 与 CQ 为什么分开、rebalance 怎么跑 | 讲清存储模型与消费协调 |
| 能不能扛事 | 堆积千万条怎么办、消息丢了/重了/顺序乱了怎么查 | 有排查路径与预案 |
| 有没有判断力 | 选 RocketMQ 还是 Kafka、5.x 该不该上 | 能说"不该用"与迁移代价 |

### 0.3 阅读路线

| 读者 | 建议章节 |
| --- | --- |
| 初级（1 年内） | 1、2.1~2.3、4.1~4.2、5.1~5.2、10 快问快答 |
| 中级（1~3 年） | 3 全部、4.3~4.5、5.3~5.6、6.1~6.3、7.2~7.4 |
| 高级（3 年+） | 3.8 零拷贝差异、5.7 POP、6.2 时间轮、7.1 Controller、7.4~7.6 |
| 选型/架构 | 1.2、1.6、2.5、8 全部、9，重点看每节"边界"段 |

### 0.4 本主题文档与目录

本主题按「一份总结 + 若干专题」组织，细节见下表（新增专题后请同步补充，并在专题开头加回本文链接）：

| 文档 | 内容 |
| --- | --- |
| [RocketMQ 架构总览与消息流转](architecture-and-message-flow.md) | 四大组件、5.x Proxy/gRPC、路由注册发现、消息全链路、POP |
| [RocketMQ 存储引擎：CommitLog、ConsumeQueue 与 PageCache](storage-engine-commitlog-and-consumequeue.md) | 三文件布局、mmap、刷盘、主从复制、消息检索、文件清理 |
| [RocketMQ 生产者与消息发送全流程](producer-and-message-sending.md) | 发送链路、路由与故障规避、重试、批量、顺序生产、消息轨迹 |
| [RocketMQ 消费者、负载均衡与消费进度](consumer-and-rebalance.md) | Push/Pull、rebalance、offset、并发/顺序消费、重试与死信、POP |
| [RocketMQ 事务消息与顺序消息](transaction-and-ordered-messages.md) | 半消息、回查、事务状态、顺序消息实现与边界、与 Kafka 对比 |
| [RocketMQ 定时/延迟消息、消费重试与消息过滤](delay-retry-and-filtering.md) | 4.x 18 级、5.x TimerWheel、重试队列、DLQ、Tag/SQL92 |
| [RocketMQ 高可用、运维治理与选型](reliability-operations-and-selection.md) | DLedger Controller、可靠性、堆积、监控、故障排查、MQ 对比与版本演进 |
| [interview-high-frequency.md](interview-high-frequency.md) | 高频面试题速记（80% 场景版）：只收约 80% 面试场景的高频题，面试前 15 分钟速览 |

本文目录：1 基础认知 / 2 架构与消息流转 / 3 存储引擎 / 4 生产者 / 5 消费者 / 6 定时延迟与过滤 / 7 高可用与运维 / 8 选型与对比 / 9 版本演进 / 10 快问快答 40 题 / 11 答题模板与反问 / 12 参考资料。

---

## 1. 基础认知

### 1.1 RocketMQ 是什么

**结论**：RocketMQ 是**以业务消息为核心、用 CommitLog 顺序日志 + ConsumeQueue 逻辑队列支撑高堆积**的分布式消息中间件。Topic 拆多个 MessageQueue 做水平扩展，ConsumerGroup 做消费身份隔离，同时具备队列模型（组内一条消息只给一个消费者）与发布订阅（每个组拿全量）。

与 Kafka 最本质的差别不在 API 而在**数据组织**：Kafka 一个分区一个日志、按 offset 顺序读；RocketMQ 所有队列的消息**写进同一个 CommitLog**，再用 ConsumeQueue 做"逻辑队列 → 物理位置"的映射。前者写少、读顺序；后者写放大、换"任意队列随机定位 + 堆积不影响写入"。

**追问：它是队列还是日志？**
两者都有：底层是日志（顺序追加、按时间过期），上层是队列语义（MessageQueue + offset + 消费位点 + 重试/死信），所以既能做业务队列也能承受流式堆积。

### 1.2 与 Kafka / RabbitMQ 的定位差异

| 维度 | RocketMQ | Kafka | RabbitMQ |
| --- | --- | --- | --- |
| 核心定位 | 金融级业务消息 | 事件流 / 日志管道 | 传统消息代理（AMQP） |
| 存储模型 | 单一 CommitLog + 每队列 CQ 索引 | 每分区独立日志 + 稀疏索引 | 内存队列 + 磁盘 |
| 吞吐量级 | 十万级/s | 百万级/s | 万级/s |
| 延迟 | ms 级 | ms~几十 ms | 微秒~ms（空队列/小消息；持久化后 ms 级） |
| 堆积能力 | 强（顺序写 + 索引分离） | 强（有分区/rebalance 成本） | 弱（内存压力、流控） |
| 顺序 | 队列内 FIFO，原生顺序消息 | 分区内有序 | 单队列有序 |
| 延迟消息 | 4.x 18 级；5.x 任意时间 | 无原生 | 4.4 起 quorum 队列原生延迟（`x-opt-delivery-time`），4.3 起延迟重试；延迟插件已弃用 |
| 事务消息 | 半消息 + 回查，面向 DB↔MQ | 仅 Kafka 内部原子写 | 无 |
| 重试/死信 | 原生 `%RETRY%` / `%DLQ%` | 自建（4.4 起 Share Groups 有 DLQ） | 原生 DLX |
| 典型场景 | 订单、支付、履约、削峰 | 埋点、日志、CDC、流处理 | 企业集成、复杂路由 |

**一句话**：日志/流选 Kafka，业务消息（要延迟、事务、重试死信、可堆积）选 RocketMQ，协议集成与复杂路由选 RabbitMQ。

**追问：为什么 RocketMQ 吞吐不如 Kafka？**
三个结构原因：① 每条消息写 CommitLog + ConsumeQueue（有 Key 还写 IndexFile），**写放大 2~3 倍**；② 消费是"先读 CQ 拿偏移、再随机读 CommitLog"，依赖 PageCache 命中；③ 4.x 富客户端把拉取、位点、rebalance 都放在客户端，连接与线程开销更大。Kafka 的批量 + sendfile 把"一条一次系统调用"压成了"一批一次"。

### 1.3 核心概念速查表

| 概念 | 含义 | 一句话备注 |
| --- | --- | --- |
| NameServer | 无状态路由注册中心 | 节点间不通信，Broker 向每台全量注册 |
| Broker | 存储与转发节点 | `brokerName` + `brokerId` 配对，id=0 为 master |
| Proxy | 5.x 无状态代理 | 协议适配、权限、消费管理；Local 模式与 Broker 同进程 |
| Topic | 消息逻辑分类 | 必须声明类型（NORMAL/FIFO/DELAY/TRANSACTION） |
| MessageQueue | Topic 的物理分片 | 并行/顺序/扩容单位，队列内 FIFO |
| Tag | Topic 下二级分类 | 存 8B hash 到 CQ，broker 侧零 IO 过滤 |
| Key | 业务唯一标识 | 建 IndexFile，供按 Key 查消息 |
| ProducerGroup / ConsumerGroup | 生产者组 / 消费组 | 事务回查按组找存活实例；组内分摊消息且订阅关系必须一致 |
| Offset | 队列内消息位点 | `maxOffset - consumerOffset` 即堆积量 |
| CommitLog | 所有消息的顺序日志 | 单文件默认 1GB，mmap 读写 |
| ConsumeQueue | 逻辑队列索引（20B/条） | 默认 30 万条/文件（6MB） |
| IndexFile | 按 Key/时间查消息 | 40B 头 + 500W 槽 + 2000W 条目 ≈ 420MB |

**追问：Topic 和 Tag 怎么选？**
看三件事：消息类型是否一致（NORMAL/事务/延迟必须拆 Topic，类型不匹配 broker 直接拒收）、消费逻辑是否一致（要独立扩缩容就拆 Topic）、量级是否匹配（同一业务的不同子类如订单创建/支付/取消用 Tag）。Tag 的代价是共享队列，热门 Tag 会拖慢同 Topic 其他消息。

### 1.4 为什么用 MQ 及代价

**结论**：解耦、异步、削峰三件套之外，RocketMQ 提供"业务级"能力：延迟消息（超时关单）、事务消息（DB 与消息一致）、顺序消息（状态机）、重试死信（失败兜底）——这些在 Kafka 上都要自建。

| 价值 | 典型用法 | 代价 |
| --- | --- | --- |
| 解耦 | 下单后广播给积分/库存/风控 | 多一个强依赖；链路排查跨系统 |
| 异步 | 主流程写库 + 发消息，短信/报表异步 | 最终一致窗口，要补偿 |
| 削峰 | 突发流量先落 MQ，消费端按能力拉 | 堆积监控与容量规划 |
| 定时触发 | 下单 30 分钟未支付，延迟消息关单 | 大量同时刻消息投递抖动（6.2） |
| 一致性 | 本地事务 + 事务消息 | 回查成本、UNKNOWN 处理（4.5） |

**边界（必须主动说）**：引入 MQ 换异步与解耦，代价是**可用性多一个依赖点、一致性退到最终一致、消息可能重复/乱序**。能不用就不用；用了就要有幂等 + 对账 + 堆积告警。

### 1.5 集群消费 vs 广播消费

| 维度 | 集群（默认） | 广播 |
| --- | --- | --- |
| 消息分配 | 组内一条消息只给一个消费者 | 每个消费者收全量 |
| offset | 上报 Broker（`consumerOffset.json`） | 存消费者本地文件 |
| 扩展 | 加消费者提升吞吐（受队列数限制） | 加消费者只是多副本，不提吞吐 |
| 失败 | 进 `%RETRY%` 重试，最终 DLQ | **不支持重试**，失败即丢 |
| 场景 | 订单、支付等业务消费 | 本地缓存刷新、配置推送 |

**追问：广播为什么不能重试？**
重试队列按**消费组**建（`%RETRY%group`），广播下组内每个实例都要独立消费同一条消息，重试消息无法确定"重投给谁"、也无法计数。4.x 官方明确广播不支持重试，只能业务自己记录与补偿。5.x gRPC SDK 以集群消费（POP）为主，广播能力以当前客户端矩阵为准（见 12 节）。

### 1.6 适用与不适用场景

**适合**：电商交易（下单/支付/履约/关单）、金融异步记账、削峰填谷、分布式事务最终一致、延迟触发任务、需要"重试 + 死信人工处理"的业务消息。

**不适合 / 要三思**：海量日志埋点 CDC（Kafka 的批量、压缩、分层存储更合适）；多租户 SaaS 与跨地域复制（Pulsar / 云产品）；复杂路由与优先级队列（RabbitMQ 的 exchange/binding 更自然，5.4 起有 RIP-80 优先级消息但生态薄）；把 MQ 当 RPC 用；小团队无人运维（云 MQ 更划算）。

---

## 2. 架构与消息流转

### 2.1 四大组件与 5.x Proxy / gRPC

**结论**：经典四组件 **Producer / Consumer / NameServer / Broker**；5.x 在 Broker 前加**无状态 Proxy**，把协议适配、权限、消费管理剥离，Broker 专注存储。Proxy 两种形态：**Local**（同进程，`mqbroker --enable-proxy`，兼容 4.x 平滑升级）与 **Cluster**（独立 `mqproxy`，一个 Proxy 集群对应一个 Broker 集群，配 `rocketMQClusterName`）。

```mermaid
flowchart LR
    subgraph NS["NameServer（无状态，互不通信）"]
        N1["NS-1"]
        N2["NS-2"]
    end
    subgraph BG["Broker 集群"]
        B1["Broker-A master<br/>CommitLog / CQ / Index"]
        B2["Broker-A slave"]
        B3["Broker-B master"]
        B1 <-->|"HA 复制"| B2
    end
    P["Producer<br/>5.x gRPC / 4.x remoting"] -->|"gRPC(HTTP/2)"| PX["Proxy（无状态）<br/>协议适配 / 权限 / 消费管理"]
    C["Consumer<br/>PushConsumer / SimpleConsumer"] -->|"gRPC 长轮询"| PX
    P -.->|"remoting（4.x 兼容）"| B1
    PX --> B1
    PX --> B3
    B1 -.->|"30s 注册/心跳"| N1
    B3 -.->|"30s 注册/心跳"| N2
```

要点：NameServer 不持久化、不选主，Broker 向每台注册全量路由，客户端连一台即得完整路由，代价是**路由最终一致**；Broker 有角色（master 读写、slave 只读可配）；Proxy 不存消息不存位点（POP 位点仍在 Broker），因此可按 QPS 水平扩缩。

**追问：5.x 为什么拆 Proxy？**
① 多语言轻客户端——rebalance/位点/重试难以在 Go/C++/Python 复刻，把复杂度收到服务端；② 弹性——Proxy 无状态秒级扩缩，Broker 有状态负责存储；③ 协议标准——gRPC 基于 HTTP/2，可被 Service Mesh 拦截做鉴权限流。代价是 Cluster 模式多一跳，Proxy 自身要单独治理容量与故障域。

### 2.2 NameServer 路由注册与发现

**结论**：路由是**"Broker 定时全量推 + 客户端定时拉"**的最终一致模型，没有主动推送。

| 环节 | 频率/参数 | 行为 |
| --- | --- | --- |
| Broker 注册 | 每 30s（`registerNameServerPeriod`，10s~60s） | `BrokerController#registerBrokerAll` 把地址、topicConfig、queueData 全量写到每台 NS |
| 存活检测 | 每 10s 扫描 `brokerLiveTable` | 超 **120s** 无心跳即剔除并断连（`RouteInfoManager#scanNotActiveBroker`） |
| 客户端拉取 | 每 30s（`pollNameServerInterval`） | `MQClientInstance#updateTopicRouteInfoFromNameServer` 按 `dataVersion` 比对更新；拉不到时用默认 Topic `TBW102` 尝试自动建 Topic（生产建议关闭） |

**边界**：Broker 宕机后 NS 最多 120s 才摘路由，这期间生产端仍会把消息发给死节点——靠生产端**故障规避**（`MQFaultStrategy` 拉黑失败 Broker）兜住，而不是靠路由实时性。

**追问：为什么不学 ZooKeeper 做一致？**
它存的是"可重建的路由缓存"：Broker 每 30s 全量重注册，任何节点丢数据都能自愈；客户端连多台、取到哪台用哪台。牺牲强一致换来极简运维（无选主、无磁盘状态），代价是所有"立刻生效"的操作都要配合客户端容错。

### 2.3 一条消息从发送到消费的全链路

```mermaid
sequenceDiagram
    participant P as Producer
    participant NS as NameServer
    participant B as Broker(master)
    participant CL as CommitLog
    participant RP as Reput 线程
    participant C as Consumer
    P->>NS: ① 拉 Topic 路由（首次 / 每 30s）
    NS-->>P: TopicRouteData（brokerData + queueData）
    P->>B: ② 选队列后 SEND_MESSAGE（body + properties + tag）
    B->>CL: ④ 追加写 CommitLog（mmap，1GB 文件）
    CL-->>B: ⑤ 刷盘 / 复制（500ms 异步或组提交 fsync / 等 slave ack）
    B-->>P: ⑥ SEND_OK
    RP->>CL: ⑦ 异步分发：建 ConsumeQueue 与 IndexFile
    C->>B: ⑧ PULL_MESSAGE（长轮询，带 offset）
    B-->>C: ⑨ 读 CQ 拿偏移，再读 CommitLog 取消息体；消费后上报位点
```

关键点：路由拿到 `List<MessageQueue>`（含 brokerName、queueId）；选队列默认轮询、开 `sendLatencyFaultEnable` 按延迟规避；Broker 侧 `SendMessageProcessor#sendMessage` 校验后走 `DefaultMessageStore#asyncPutMessage` → `CommitLog#asyncPutMessage`（持 put 锁追加）；刷盘与复制分别由 `handleDiskFlush`、`handleHA` 处理；**返回值早于 CQ 建好**（Reput 异步），所以"刚发完立刻按位点查"可能暂时看不到。

**追问：异步建索引算丢消息吗？**
不丢数据，只是"已写入、暂不可见"的毫秒级窗口；Reput 落后很多时表现为消费延迟（监控 `DispatchBehindBytes`）。CQ 损坏也不致命——重启可从 CommitLog 重建，代价是启动变慢，堆积越大越久。

### 2.4 Topic 与 Queue 的物理分布

**结论**：Topic 逻辑，物理是 `brokerName + queueId` 的队列集合；每个队列在 Broker 上对应一个 CQ 目录（`consumequeue/<topic>/<queueId>/`），消息本体统一写在该 Broker 的 `commitlog/`，按 Key 的索引在 `index/`。

要点：**队列数是 4.x 的并行度上限**（消费者多于总队列数时空转）；队列数创建时可指定、后续可增（`mqadmin updateTopic` 改读写队列数），但会增加顺序消息的取模映射变化风险；队列分散在多 Broker 上，发送轮询天然做了 Broker 级均衡；**5.x RIP-21 逻辑队列**把上层 LogicalQueue 与下层物理队列解耦，扩缩容不必搬数据。

**追问：一个 Broker 队列太多有什么问题？**
每队列一套 CQ 文件与 mmap、一个 rebalance 分配单元、一份拉取上下文；过多会吃文件句柄、加剧 PageCache 竞争、拖慢 rebalance 与启动。单 Broker 数千队列可接受，但"队列越多并行越高"是错的——真瓶颈常在磁盘 IOPS 与消费端处理能力。

### 2.5 5.x 架构演进：Proxy 无状态与 POP

**结论**：5.0 完成三件事——**Proxy 剥离计算、gRPC 轻客户端、POP 无状态消费**；配套 RIP-19（服务端 rebalance）、RIP-21（逻辑队列）、RIP-31（BrokerContainer）、RIP-32（slave 转 master）、RIP-34（quorum 写与降级）。

| 能力 | 4.x | 5.x |
| --- | --- | --- |
| 协议 | remoting 自定义二进制 | gRPC（HTTP/2），remoting 兼容 |
| 负载均衡 | 客户端 rebalance，队列独占 | 服务端 POP，消息级分发 |
| 客户端 / 消费者类型 | 富客户端（拉取/位点/重试/rebalance）；PushConsumer / PullConsumer | 轻客户端，位点与重试在服务端；PushConsumer / SimpleConsumer / PullConsumer |
| 扩容 | 消费者 ≤ 队列数 | POP 下可超过队列数 |
| 计算弹性 | Broker 兼做协议与消费管理 | Proxy 无状态水平扩缩 |

**边界**：POP 的代价——① broker 侧位点与 ack/inflight 状态膨胀，需定期清理；② 失去队列独占的严格顺序（Orderly POP 用锁补，扩展性受限）；③ Cluster 模式多一跳，P99 略升；④ 新客户端功能覆盖不如 remoting（广播、部分轨迹能力）。

**追问：5.x 必须上 Proxy 吗？**
不必。Local 模式等价于 4.x 架构 + 新协议入口，是官方推荐的平滑升级路径；只有要独立弹性、独立鉴权、多语言接入才上 Cluster。**remoting 4.x 客户端可直接跑在 5.x Broker 上**，这是渐进迁移的前提。

---

## 3. 存储引擎

### 3.1 CommitLog / ConsumeQueue / IndexFile

**结论**：一份顺序日志 + 两套索引。CommitLog 存消息本体（所有 Topic 混写），ConsumeQueue 存"队列位点 → 物理偏移"的定长映射，IndexFile 存"Key hash → 物理偏移"的哈希索引。

| 文件 | 内容 | 大小 | 作用 |
| --- | --- | --- | --- |
| CommitLog | 消息本体（properties、body、CRC） | 1GB/文件（`mappedFileSizeCommitLog`） | 顺序追加，全 Topic 共享 |
| ConsumeQueue | 8B 物理偏移 + 4B 大小 + 8B tag hash | 20B/条；30 万条/文件 ≈ 6MB | 按位点 O(1) 定位 |
| IndexFile | 40B 头 + 500W×4B 槽 + 2000W×20B 条目 | 固定约 420MB | 按 Key/时间查消息 |

CQ 的 20 字节是模型精髓：**定长**意味着"第 N 条的偏移 = N × 20"，给定位点可直接算出文件与文件内偏移，不需要查找结构；8B tag hash 让 broker 在**不读 CommitLog** 时完成 Tag 粗筛（命中再读消息体做精确比对）。IndexFile 条目 20B = Key Hash(4) + 物理偏移(8) + 时间差(4) + 下一 entry 下标(4)，哈希槽存最新条目下标、冲突拉链——本质是拉链法哈希表。

**追问：为什么两者要分开？**
优化目标冲突：消息本体大小不定、要求**写极致顺序**（全 Topic 混写才凑得出连续 IO）；消费定位要求**按队列随机寻址**（20B 定长才能 O(1)）。分开后写只追加 CommitLog，读先查小的 CQ（可全量驻留 PageCache）再定位大的 CommitLog。代价是**写放大**与**两套文件的崩溃一致性**（CQ 落后可重建，CommitLog 是唯一事实源）。

### 3.2 写入与分发（Reput）

**结论**：**CommitLog 同步落 + CQ/Index 异步建**，用 `reputFromOffset` 串起来。

写入路径：`SendMessageProcessor#sendMessage` → `DefaultMessageStore#asyncPutMessage` → `CommitLog#asyncPutMessage`（**持 put 锁**、追加到 mapped file、返回物理偏移/CQ 偏移）→ `handleDiskFlush`（`FlushRealTimeService` 异步 / `GroupCommitService` 同步）+ `handleHA` → 返回 `SEND_OK`；随后 `ReputMessageService#doReput` 异步读 CommitLog，分发给 `CommitLogDispatcherBuildConsumeQueue`（写 20B 索引）与 `CommitLogDispatcherBuildIndex`（有 Key 才写）。
要点：**put 锁是写入瓶颈**（追加串行才能保证 offset 连续），单 Broker 写入能力受"锁内做多少事"限制；**CQ 构建有延迟**，`DispatchBehindBytes` 可量化；**崩溃恢复**先校验 CommitLog 尾部（CRC + 长度）截断不完整消息，再从 `reputFromOffset` 重建 CQ，**不一致时永远以 CommitLog 为准**。

**追问：为什么不在写 CommitLog 时同步写 CQ？**
为了解耦：写路径只做一次顺序追加，延迟最低；建索引可批量、可重放、可重建。同步写会让任何 CQ 失败都导致发送失败，且写延迟被索引 IO 拖累。

### 3.3 mmap、PageCache 与顺序写

**结论**：CommitLog 与 CQ 都用 **mmap（MappedByteBuffer）**，写入是"写内存 + OS 刷盘"，读取优先命中 PageCache——把磁盘 IO 变成内存操作，但**可靠性最终由刷盘策略决定**。

- **收益**：写入省一次用户态→内核态拷贝；CQ 这种小文件随机读几乎全在 PageCache；进程重启后映射区仍在页缓存，热数据无需重新预热。
- **代价**：占虚拟地址空间与 PageCache（`vm.max_map_count` 不足会启动失败）；大量脏页造成刷盘抖动与 RT 毛刺；文件删除/截断与映射生命周期要小心；**掉电时未刷盘的脏页丢失**——mmap 不提供持久化保证。
- **顺序写 + PageCache 双刃**：只追加几乎无寻道，堆积只增文件数、不改写入模式；但大堆积 + 消费滞后时读冷数据、命中率下降，磁盘随机读成为瓶颈（"堆积后消费变慢"的常见原因）。

**追问：mmap 写更容易丢数据吗？**
不会更"容易"，语义相同：都只保证写到内核，落盘靠 fsync/刷盘线程。异步刷盘默认 500ms，所以"进程崩溃不丢（数据在内核页缓存），机器掉电丢最近 500ms"。

### 3.4 刷盘：同步 vs 异步

| 维度 | 异步（默认） | 同步 |
| --- | --- | --- |
| 配置 | `flushDiskType=ASYNC_FLUSH` | `SYNC_FLUSH` |
| 机制 | `FlushRealTimeService` 每 500ms 批量刷（`flushIntervalCommitLog`，`flushCommitLogTimed=true`） | `GroupCommitService` 每 10ms 一轮，攒一批一起 fsync |
| 返回时机 | 写入 PageCache 即返回 | fsync 完成才返回 `SEND_OK` |
| 丢失窗口 | 掉电丢约 500ms | 单机不丢（磁盘损坏除外） |
| 性能 | 高 | RT 上升、吞吐下降 |

**追问：同步刷盘是每条一次 fsync 吗？**
不是，是**组提交**：10ms 内到达的请求合并成一次 fsync，一次系统调用服务一批，既保证"返回即落盘"又不打满 IOPS。这也是"同步刷盘 RT 是毫秒级而非每条一次寻道"的原因。

### 3.5 主从复制：同步 vs 异步（四种组合）

**结论**：`HAService` 把 CommitLog 推给 slave，slave 回报已同步最大偏移；`SYNC_MASTER` 等 slave ack 才返回，`ASYNC_MASTER` 直接返回。**刷盘 × 复制 = 四种组合**。

| 组合 | 收到 OK 时数据在哪 | 进程崩溃 | 仅 master 断电 | 主从同时断电 | 主盘损坏 | 吞吐 |
| --- | --- | --- | --- | --- | --- | --- |
| 异步刷盘 + 异步复制（默认） | 主 PageCache | 不丢 | 丢 ~500ms | 丢 ~500ms | 丢未复制部分 | 最高 |
| 同步刷盘 + 异步复制 | 主盘 | 不丢 | 不丢 | 不丢 | 丢未复制部分 | 中 |
| 异步刷盘 + 同步复制 | 主从 PageCache | 不丢 | 丢 ~500ms（slave PageCache 还在） | 丢（两侧都未落盘） | 不丢 | 中 |
| 同步刷盘 + 同步复制（双同步） | 主盘 + slave PageCache（slave 也同步刷盘才落盘） | 不丢 | 不丢 | 需 slave 也同步刷盘才不丢 | 不丢 | 最低（RT 数 ms） |

要点：**同步复制只保证数据到了 slave（PageCache），不等于 slave 已落盘**；"双同步"的"不丢"还需要 slave 自己 `SYNC_FLUSH`，否则主从同时断电仍丢最近一段。同步复制等待有超时（slave 长时间不 ack 按失败处理，`syncFlushTimeout` 默认 5s 量级），避免 master 被拖死；`slaveReadEnable=true` 可让消费者分流读 slave，代价是可能读到落后数据；4.x 原生主从**不自动切换**，5.x 用 Controller（7.1）。

**追问：双同步就绝对不丢吗？**
单条层面是（两份磁盘都写了），但可用性代价大：任一 slave 慢都拖慢整体；且防不了"三副本全挂"和"消费端已提交位点但业务没处理完"。标准答案是"双同步 + 三副本/Controller + 消费幂等 + 对账"，而不是押一个开关。

### 3.6 消息查询的两条路径

| 方式 | 路径 | 适用 |
| --- | --- | --- |
| 按 offset / offsetMsgId | broker 生成的 `OffsetMsgId` = 8B storeHost + 8B 物理偏移 → 直接读 CommitLog（`QueryMessageProcessor`） | 精确查一条、重放 |
| 按 Key / 时间 | IndexFile 哈希槽（Key）或时间差（时间段）→ 读 CommitLog（`IndexService#queryAsync`） | 排查某笔消息、查时段消息 |

**边界**：按 Key 查要求发送时设了 Key 且 `messageIndexEnable=true`（默认开）；IndexFile 是尽力而为的哈希索引，Key 倾斜会让个别文件膨胀；**别在生产用控制台做全量扫描**，会打满磁盘 IO。5.2 起 RIP-65（海量消息随机索引）与 RIP-66（RocksDB 存 CQ）缓解超大堆积下的索引成本。

**追问：两套 msgId 有什么区别？**
客户端 `MessageClientIDSetter#createUniqID` 生成的是 16 字节 **uniqID**（本机 IP + PID + ClassLoader hash + 时间差 + 计数器），**不含物理偏移**，只能当唯一标识/建索引；broker 返回的 **`OffsetMsgId`** 才是 8B storeHost + 8B 物理偏移，可直接定位。按 msgId 查消息时先尝试按 offsetMsgId 解析，失败再走 IndexFile 按 uniqKey 查——跨语言排查要先确认手上是哪一种。

### 3.7 文件过期删除

**结论**：按**时间**过期（`fileReservedTime` 默认 72h），`CleanCommitLogService` 每 10s 检查、在 `deleteWhen`（默认 04 点）执行，**以 CommitLog 文件为单位整文件删**，CQ/Index 随之清理。

| 参数 | 默认 | 说明 |
| --- | --- | --- |
| `fileReservedTime` | 72h | 按 CommitLog 文件最后修改时间算 |
| `deleteWhen` | `04` | 每天几点删（避开高峰） |
| `diskMaxUsedSpaceRatio` | 75% | 超阈值提前删，保护写可用 |

要点：一个 1GB 文件里混着几十个 Topic 的消息，**最老消息过期就整文件删**，所以实际保留可能短于 72h（取决于写入速度）；**没有"按 Topic 删除"能力**，这是与 Kafka "按分区 retention" 的差异。

**追问：磁盘写满会怎样？**
Broker 进入拒写保护，生产端收到 `SERVICE_NOT_AVAILABLE` 类错误；同步刷盘下会大面积发送失败。所以磁盘水位（85%/90%）必须告警，并预留"消费追平 + 文件过期"的时间窗。

### 3.8 为什么快：与 Kafka 零拷贝的差异

**结论**：RocketMQ 的快来自 **顺序写 + mmap + PageCache + 定长索引 + 堆积不劣化写入**；Kafka 来自 **顺序写 + PageCache + sendfile 零拷贝 + 批量压缩 + 分区并行**。两者都用顺序 IO 换随机 IO，但**消费读路径不同**：Kafka 用 sendfile 让数据从页缓存直达网卡，RocketMQ 走 mmap 读出来再写 socket，多一次拷贝。

| 维度 | RocketMQ | Kafka |
| --- | --- | --- |
| 写路径 | 一次 mmap 追加（省用户态拷贝） | 一次 write 到页缓存 |
| 读路径 | mmap 读 CQ/CommitLog → 堆内 → socket（**多一次拷贝**） | `FileChannel.transferTo`（sendfile，**0 次用户态拷贝**） |
| 索引 | CQ 定长 20B，O(1) 定位 | 稀疏索引（每 4KB 一条）+ 顺序扫描 |
| 写放大 | 2~3 倍（CommitLog + CQ + Index） | 1 倍 + 索引 |
| 批量/压缩 | 支持批量，broker 不重压缩 | 批级压缩，broker 原样转发 |
| 零拷贝失效点 | 本就无 sendfile，SSL 影响小 | SSL 加密、分层存储远程读会让 sendfile 失效 |

必须讲清三点：① **RocketMQ 的"零拷贝"主要指 mmap 少一次拷贝，不是 sendfile**，说"两家都用零拷贝所以一样快"是错的；② **用写放大换读友好**——CQ 让按队列位点消费变成 O(1)，不依赖从头顺序扫；③ 吞吐上限受 put 锁与 CQ 写限制，"十万级 vs 百万级"是量级判断，与消息大小、磁盘、批量强相关。

**追问：RocketMQ 能不能改成 sendfile？**
可局部优化（5.x 在部分读取路径上减少拷贝），但结构上很难：消费要先读 CQ 拿偏移、再读 CommitLog 一段，两次寻址之间没有"连续大块可直接 transferTo"的前提；Kafka 的"分区日志 + 顺序 offset"天然适合整段 sendfile。这是数据组织的固有取舍。

---

## 4. 生产者

### 4.1 发送流程：路由、故障规避、重试

**结论**：`DefaultMQProducerImpl#sendDefaultImpl` 是"**取路由 → 选队列 → 发 → 失败换队列重试**"，默认同步发送、最多 3 次尝试（`retryTimesWhenSendFailed=2` + 首次）。

| 阶段 | 实现 |
| --- | --- |
| 取路由 / 选队列 | `tryToFindTopicPublishInfo`（本地无则拉 NameServer）+ `selectOneMessageQueue`：轮询 / 故障规避 / 自定义选择器 |
| 发送 | `sendKernelImpl` 序列化 + 压缩 + 加 `UNIQ_KEY`，Netty 发往 master |
| 失败 | 可重试异常则标记该 Broker 短暂不可用、换队列，共 3 次尝试 |

要点：**故障规避**（`MQFaultStrategy`）在 `sendLatencyFaultEnable=true` 时按延迟/失败率把坏节点拉黑 **0~30s**（`notAvailableDuration` 按延迟档位取 0/2s/5s/6s/10s/30s，隔离场景固定 10s），**4.x 默认关闭**，所以默认只能靠"重试换队列"绕过；重试只对可重试异常（超时、`SYSTEM_ERROR`、`SLAVE_NOT_AVAILABLE`）生效，`Topic 不存在`、`消息过大` 直接失败；`sendMsgTimeout` 默认 3000ms。

**追问：发送超时了，消息到底发出去没有？**
**不知道**。broker 可能已写入但响应丢了，也可能没收到。正确做法是重试（接受重复）+ 业务唯一键 + 幂等消费，不要假设"超时 = 失败"。

### 4.2 三种发送方式：sync / async / oneway

**结论**：三者只差一件事——**要不要等 broker 响应**，由此决定可靠性、吞吐与失败感知。

| 方式 | 4.x remoting | 5.x gRPC | 等响应 | 失败感知 | 适用 |
| --- | --- | --- | --- | --- | --- |
| 同步 | `send(msg)` | `send(msg)` | 是 | 可重试 | 核心业务 |
| 异步 | `send(msg, callback)` | `sendAsync(msg)` | 否，回调 | 回调可感知 | 高吞吐、可并行 |
| 单向 | `sendOneway(msg)` | 无独立 API（不处理 Future 即等效） | 否 | **不可感知** | 日志、埋点 |

```java
// 5.x gRPC（需 rocketmq-client-java 5.x），端点是 Proxy 的 8081，不是 NameServer 9876
ClientServiceProvider provider = ClientServiceProvider.loadService();
ClientConfiguration config = ClientConfiguration.newBuilder()
        .setEndpoints("127.0.0.1:8081").build();
Producer producer = provider.newProducerBuilder()
        .setClientConfiguration(config).setTopics("order-created").build();

Message message = provider.newMessageBuilder()
        .setTopic("order-created").setTag("paid")
        .setKeys("orderNo-20261130-001")            // 建 IndexFile，供按 Key 查
        .setBody(payload.getBytes(StandardCharsets.UTF_8)).build();
SendReceipt receipt = producer.send(message);        // 同步等 SEND_OK
producer.close();
```

> remoting（4.x / 兼容模式）：`DefaultMQProducer p = new DefaultMQProducer("pg"); p.setNamesrvAddr("127.0.0.1:9876"); p.start(); p.send(new Message("order-created", "paid", body));`。注意端口与寻址不同：remoting 直连 NS(9876)+Broker(10911)，gRPC 连 Proxy(8081)。

**追问：oneway 会丢消息吗？**
会，且**你无从知道**：发完即返回，不建请求-响应关联，broker 拒写、丢包、队列满都不反馈。只适合"丢了不影响正确性"的场景，并要接受"发送速率超过处理能力时静默丢弃"。

### 4.3 批量与消息大小

| 项 | 默认/限制 | 说明 |
| --- | --- | --- |
| 单条上限 | 4MB（官方建议 < 4MB） | 超限拒收（`MESSAGE_ILLEGAL`） |
| 批量 | 总大小 ≤ 4MB、同一 Topic；整批成功或整批重试 | 不能混 Topic，无部分成功语义，重试会放大重复 |
| 收益 | 减少 RPC 与网络开销 | broker 仍逐条写 CommitLog |

**边界**：批量不是"压缩"，broker 不会把一批合成一个存储单元；接近 4MB 的大消息会拖慢 put 锁、放大复制与消费传输，通常建议"大对象放对象存储、消息只带引用"。批量 API 也是分版本的：**4.x remoting** 有 `send(Collection<Message>)`（同 Topic、总大小 ≤ 4MB）；**5.x gRPC 的 `Producer` 只有单条 `send` / `sendAsync` / `send(Transaction)`，没有批量重载**，要批量只能应用层聚合或逐条发。

**追问：为什么限制 4MB？**
CommitLog 是全 Topic 共用的顺序日志：一条超大消息会长时间占用 put 锁、阻塞所有写入，复制与消费也要整条传输。限制大小本质是保护**共享日志的尾延迟**。

### 4.4 顺序消息的生产端

**结论**：顺序 = **同业务 key 的消息进同一队列** + **消费端队列内串行**；生产端只需把 key 固定映射到队列。

```java
// 4.x remoting：按订单号选队列，同一订单永远进同一 queue
producer.send(msg, (mqs, m, arg) -> {
    int index = Math.abs(arg.hashCode()) % mqs.size();   // arg = orderNo
    return mqs.get(index);
}, orderNo);
```

要点：**队列数变化会破坏映射**（`hash % size` 在扩容后指向新队列），顺序业务扩容要停写迁移或锁定队列数；**失败换队列重试会乱序**，顺序消息要么"失败即停、业务侧重试整批"，要么接受极小概率乱序 + 消费端按版本号纠正；5.x 需把 Topic 声明为 FIFO（`-a +message.type=FIFO`），发送时用 `MessageGroup` 指定消息组。

**追问：能保证全局有序吗？**
不能，除非 Topic 只有一个队列（吞吐归零）。只保证**队列内 FIFO**，业务要自己定义有序范围（订单号、用户 ID、账户 ID）并据此选队列。Kafka 同理（分区内有序），见 [Kafka 总结 §5.4](../kafka/summary.md)。

### 4.5 事务消息：半消息 + 本地事务 + 回查

**结论**：把"本地消息表"中间件化：**先发消费者看不见的半消息 → 执行本地事务 → 提交/回滚 → 异常时 broker 回查**。它保证"**本地事务结果**与**消息最终可见性**"一致，不保证消费端执行成功。

```mermaid
sequenceDiagram
    participant P as Producer
    participant B as Broker
    participant DB as 业务库
    P->>B: ① 发送半消息（TRAN_MSG=true）
    B->>B: 写入 RMQ_SYS_TRANS_HALF_TOPIC（不可见）
    B-->>P: 半消息写入成功
    P->>DB: ② 执行本地事务
    alt 本地事务成功
        P->>B: ③ Commit：还原真实 Topic 重写 + 写 op 标记
    else 本地事务失败
        P->>B: ③ Rollback：只写 op 标记
    else 响应丢失 / 崩溃 / UNKNOWN
        B->>P: ④ 回查 CHECK_TRANSACTION_STATE（同 group 任一实例）
        P->>DB: ⑤ 查真实事务状态
        P-->>B: ⑥ COMMIT / ROLLBACK / UNKNOWN
    end
```

源码口径（5.5.1 核实）：半消息写 `RMQ_SYS_TRANS_HALF_TOPIC`（`SendMessageProcessor#sendMessage` → `TransactionalMessageService#prepareMessage`），真实 Topic/Queue 存属性；Commit 还原重写、Rollback 不动，两者都往 `RMQ_SYS_TRANS_OP_HALF_TOPIC` 写 **op 消息**标记已处理；回查由 `TransactionalMessageCheckService` 周期触发，`transactionCheckInterval` **代码默认 30s**、`transactionTimeOut` **6s**、`transactionCheckMax` **15**，超限由 `DefaultTransactionalMessageCheckListener#resolveDiscardMsg` 转存 `TRANS_CHECK_MAXTIME_TOPIC`。**官方参数页写"回查 60s、半消息最长 4 小时"**，与代码不一致，引用注明口径。事务消息**不支持批量、不支持自定义延迟**。

**追问：能替代本地消息表吗？**
能覆盖"DB 写成功 → 消息一定发出去"，但要求生产者组有存活实例、回查逻辑必须查库、Topic 必须是 TRANSACTION 类型，消费端仍 at-least-once。很多团队在"不想让业务依赖 MQ 事务 API"时仍选本地消息表 + 定时补偿，两者是"中间件能力 vs 业务自持"的取舍。

**追问：和 Kafka 事务的本质区别？**
RocketMQ 事务消息解决的是**业务库与消息可见性**的一致性：broker 通过回查去"问"生产者本地事务的真实结果，所以它能感知业务库；Kafka 事务解决的是**Kafka 内部**跨分区原子写 + 消费位点原子提交（TransactionCoordinator + marker + LSO），**完全不感知业务库**，DB→Kafka 的可靠投递它给不了现成答案。逐项对比与源码走读见 [分布式事务专题 §6](../distributed-systems/distributed-transactions.md)。

### 4.6 消息轨迹

**结论**：轨迹记录一条消息在生产、存储、消费各节点的时间与状态；4.x 由 `AsyncTraceDispatcher` 异步写系统 Topic `RMQ_SYS_TRACE_TOPIC`，5.x 转向 OpenTelemetry（gRPC 客户端内置埋点，可导出 OTLP）。

| 阶段 | 记录 | 排查价值 |
| --- | --- | --- |
| Pub | 时间、耗时、发送方 IP、是否成功 | 生产端到底发出去没有 |
| Store | 落盘时间、物理偏移、存储节点 | 消息有没有进 broker |
| Sub（Before/After） | 消费开始/结束、组、结果、重试次数 | 消费端处理了没有 |

**边界**：轨迹是异步、可丢的旁路数据（写轨迹本身也走 MQ），不能当审计；开启有额外开销，高吞吐 Topic 要评估。5.x 的 OTel 更标准，但需部署 collector，且 remoting 与 gRPC 客户端埋点粒度不同。

**追问："消息丢了"怎么用轨迹定位？**
按 msgId/Key 查：无 Pub → 生产没发成功；有 Pub 无 Store → broker 拒收或写失败（看磁盘、Topic 类型）；有 Store 无 Sub → 没订阅/位点已越过/被过滤；有 Sub 成功但业务无数据 → 消费端"处理成功但业务失败"（幂等/事务问题）。

---

## 5. 消费者

### 5.1 Push / Pull 的本质

**结论**：**Push 是"长轮询 Pull"的封装**——`PullMessageService` 持续发 `PULL_MESSAGE`，broker 无消息时挂起请求（默认最多 15s），有消息立即返回；"推"只是把消息交给 `MessageListener` 的线程池。

| 维度 | PushConsumer（4.x remoting 默认值 / 5.x gRPC） | PullConsumer / SimpleConsumer |
| --- | --- | --- |
| 用法 | 注册监听器，框架管拉取与位点 | 自己 `poll`/`receive`、自己提交 |
| 流控 / 并发 | 4.x：`pullThresholdForQueue`（1000 条）、`pullThresholdSizeForQueue`（100MB）、`consumeThreadMin/Max`（20/20）；5.x：`maxCacheMessageCount`（1024）、`maxCacheMessageSizeInBytes`（64MB）、`setConsumptionThreadCount`（20） | 按批大小与并发自控 |
| 适用 | 绝大多数业务 | 需精确控制拉取/批量/流计算 |

**追问：为什么不用服务端主动推？**
推模型要求 broker 维护每个消费者的处理能力与连接状态，慢消费者会被压垮；长轮询把"等待新消息"放在 broker 侧（挂起请求、零 CPU 轮询），既低延迟又把速率控制权留给客户端。

### 5.2 集群与广播的实现差异

集群消费：`RebalanceService` 每 20s 分配，`ProcessQueue` 保存每队列拉取快照，位点经 `updateConsumerOffset` 上报，broker 存 `config/consumerOffset.json`（`ConsumerOffsetManager`，默认 5s 落盘）。广播消费：不做分配（每个实例消费全部队列），位点写本地 `LocalFileOffsetStore`，broker 不感知。**切换代价**：位点来源变化，切换后可能重复或漏消费一段。

### 5.3 Rebalance 流程与分配策略

**结论**：4.x 的 rebalance 是**客户端各自计算、无中心协调**：每个消费者每 20s 拉"同组消费者列表"，再用同一策略独立算出自己该拿哪些队列。没有 coordinator、没有版本号、没有两阶段，所以"短暂重复/短暂漏消费"是设计内行为。

```mermaid
sequenceDiagram
    participant A as Consumer-A
    participant B as Broker
    A->>B: 每 20s：GET_CONSUMER_LIST_BY_GROUP(group)
    B-->>A: [cidA, cidB]（按 clientId 排序）
    A->>A: 用分配策略算"我该拿哪些队列"
    A->>B: 顺序消费才需要 LOCK_BATCH_MQ（60s 租约、20s 续约）
    A->>A: 建 ProcessQueue，computePullFromWhere 定位起始位点
    A->>B: PULL_MESSAGE
    Note over A,B: 另一端也在同样查询与计算；结果不一致的窗口内同一队列可能被两个实例同时消费
```

| 策略（`AllocateMessageQueueStrategy`） | 行为 | 适用 |
| --- | --- | --- |
| `AllocateMessageQueueAveragely`（默认） | 排序后连续切分 | 通用 |
| `...AveragelyByCircle` | 环状轮流分配 | 消费者数接近队列数 |
| `...ConsistentHash` / `...ByConfig` / `...ByMachineRoom` | 一致性哈希 / 静态配置 / 按机房 | 频繁变动、灰度、同机房就近 |

**触发**：① 每 20s 周期；② Topic 路由变化（队列数变）；③ 订阅关系变化。**消费者上下线不通知其他人**，只能等下一轮，所以新实例最多 20s 才分到队列。

**边界**：队列独占是"最终"不是"实时"，不一致窗口内重复消费靠幂等兜；消费者 > 队列数时多余实例空转（4.x）；rebalance 期间 `ProcessQueue` 被丢弃、位点回退到已提交位置，大堆积下一次可能秒级停顿；顺序消费的队列锁是 60s 租约，GC 长停顿会丢锁 → 另一实例抢到同一队列 → 短暂乱序。

**追问：5.x 还 rebalance 吗？**
gRPC 的 PushConsumer 走 **POP + 服务端负载均衡**，没有 4.x 意义上的队列分配（消息级分发，见 5.7）；remoting 客户端仍是老逻辑。"5.x 消灭 rebalance"要限定为"新客户端 + POP"。

### 5.4 Offset 管理

**结论**：集群消费位点由 **broker 按 group + topic + queue 存**，客户端每 5s 上报；广播消费存本地。**提交时机决定丢/重**。

| 模式 | 存储 | 频率 | 风险 |
| --- | --- | --- | --- |
| 集群 | Broker `config/consumerOffset.json` | 客户端 5s 上报、broker 5s 落盘 | broker 宕机丢几秒位点 → 重复 |
| 广播 | 消费者本地文件 | 本地写 | 换机即丢位点 |
| POP / SimpleConsumer | Broker（消息级 ack） | ack 即更新 | ack 丢失 → 不可见到期重投 |

要点：**位点 ≠ 消费成功**，只表示"这个位置之前我认领了"；`ConsumeFromWhere` 有 `LAST_OFFSET`（默认）、`FIRST_OFFSET`、`TIMESTAMP`；控制台"重置位点"本质是改 broker 上的 offset，**必然重复消费**；**堆积 = `maxOffset - consumerOffset`**，按队列统计是排查第一手数据。

**追问：位点为什么不跟业务数据放一个库？**
MQ 位点是中间件自己的元数据，与业务库不同源，做不到"业务提交与位点提交同一事务"。要端到端 exactly-once，只能"位点存业务库 + 幂等"或"at-least-once + 去重表"（见 [幂等与去重专题 §8](../distributed-systems/idempotency-and-dedup.md)）。

### 5.5 并发消费与顺序消费

**结论**：并发消费（`MessageListenerConcurrently`）一个队列可多线程并行，吞吐高、乱序；顺序消费（`MessageListenerOrderly`）**队列级串行**，靠 broker 队列锁 + 本地 `MessageQueueLock` 保证同队列同刻只有一个线程。以上是 4.x remoting 的模型——**5.x gRPC 没有 `MessageListenerOrderly`**，顺序靠 FIFO Topic + `MessageGroup`，由服务端按组有序投递、客户端并发 ack。

```java
// 5.x gRPC PushConsumer（POP 模式，服务端负载均衡）
PushConsumer consumer = provider.newPushConsumerBuilder()
        .setClientConfiguration(config).setConsumerGroup("order-consumer")
        .setSubscriptionExpressions(Collections.singletonMap(
                "order-created", new FilterExpression("paid || refunded", FilterExpressionType.TAG)))
        .setMessageListener(messageView -> {
            try { orderService.handle(messageView); return ConsumeResult.SUCCESS; }
            catch (Exception e) { return ConsumeResult.FAILURE; }   // 失败 → 重试
        })
        .build();
```

| 维度 | 并发 | 顺序 |
| --- | --- | --- |
| 并行单位 | 队列 × 线程 | 队列（单线程） |
| 队列锁 | 不需要 | `LOCK_BATCH_MQ`，60s 租约、20s 续约 |
| 失败 | `RECONSUME_LATER` → 发回 broker 重试队列 | 本地 suspend 后重试（`suspendCurrentQueueTimeMillis`，4.x 默认 1s），不跳过 |
| 风险 | 乱序、重复 | **队头阻塞**：一条卡住整队列停 |

**边界**：顺序消费的"卡住"是真实事故——毒丸消息会让队列无限重试（4.x 顺序消费默认不设最大次数），必须配 `maxReconsumeTimes`、告警与人工跳过（控制台跳位点）。rebalance 时先释放队列锁再分配，切换期有短暂停。

**追问：并发消费怎么"尽量保序"？**
① 消费端按业务 key 二次分发到内存队列（同 key 串行、不同 key 并行）；② 用状态机/版本号丢弃过期消息；③ 关键链路直接上顺序消息，用"队列数 = 分片数"控并行度。没有"既高吞吐又严格全局有序"的免费方案。

### 5.6 消费失败重试与死信（RECONSUME_LATER 链路）

**结论**：并发消费返回 `RECONSUME_LATER` 后，客户端把消息**发回 broker**（`CONSUMER_SEND_MSG_BACK`），broker 写成一条新消息投到 `%RETRY%消费组`，按重试次数选延迟级别；16 次仍失败进 `%DLQ%消费组`。

1. 消费返回 `RECONSUME_LATER`，`ConsumeMessageConcurrentlyService#sendMessageBack` 发 `CONSUMER_SEND_MSG_BACK`（带原 msgId、group、delayLevel）；
2. `SendMessageProcessor#consumerSendMsgBack` 把它写成 `%RETRY%group` 的新消息，`reconsumeTimes + 1`；
3. 未超上限 → 按 `3 + reconsumeTimes` 选延迟级别（首次约 10s）重投；超上限 → 写 `%DLQ%group`，不再自动投递。

要点：重试间隔是**阶梯**（10s、30s、1m、2m…2h，复用 18 级延迟），16 次走完约 **4.8 小时**——"重试 16 次"是近 5 小时窗口而非快速失败；重试消息是**新消息**（新 msgId、新位置，保留 Key/Tag 与 `REAL_TOPIC` 属性），轨迹里能看到"进重试"记录；**DLQ 为读写权限但不自动消费**，需新建消费组（不能复用原组）或工具捞取，并配告警；**5.x POP/SimpleConsumer 不同**——没有 `%RETRY%` 级别，靠**不可见时间**到期重投，超最大次数进 DLQ（Ready → Inflight → Commit/DLQ）。

**追问：重试会不会把 broker 打爆？**
会。失败风暴时每条消息都要"发回 broker + 写 CommitLog + 建 CQ"，重试流量可能超过正常流量。治理：客户端本地退避；限制重试次数与并发；区分可重试错误（超时、5xx）与不可重试错误（参数错误，直接 DLQ）；监控 `%RETRY%` 堆积。

### 5.7 POP 消费（5.x）

**结论**：POP 把"队列独占"改成"**消息级分发**"：消费者从多个队列"弹"出一批消息，Broker 记录**每条消息的不可见时间与 ack 状态**，ack 后才算消费完成；消费者数不再受队列数限制。

| 维度 | 4.x 集群消费（队列模型） | 5.x POP（消息模型） |
| --- | --- | --- |
| 分配单位 / 上限 | 队列；消费者 ≤ 总队列数 | 消息；无队列数限制 |
| 位点 | 客户端上报 queue offset | Broker 维护 pop offset + 消息级 ack |
| 重试 | `%RETRY%` + 18 级延迟 | 不可见时间到期重投 |
| 顺序 | 队列内有序 | 默认无序，Orderly POP 用锁补 |
| 客户端 | 富客户端 | 轻客户端（receive/ack/changeInvisibleDuration） |

```java
// 5.x gRPC SimpleConsumer：显式 receive + ack，适合"消费耗时不可控"
SimpleConsumer consumer = provider.newSimpleConsumerBuilder()
        .setClientConfiguration(config).setConsumerGroup("order-simple-consumer")
        .setAwaitDuration(Duration.ofSeconds(10))
        .setSubscriptionExpressions(Collections.singletonMap("order-created",
                new FilterExpression("*", FilterExpressionType.TAG)))
        .build();
List<MessageView> messages = consumer.receive(16, Duration.ofSeconds(30)); // 16 条，不可见 30s
for (MessageView mv : messages) {
    try {
        handle(mv);
        consumer.ack(mv);                       // 显式确认
    } catch (Exception e) {
        // 不 ack：30s 后重投；也可 changeInvisibleDuration 延长
    }
}
```

**边界**：失去队列级顺序（Orderly POP 有，但扩展性受限）；**broker 侧状态膨胀**（每组每队列 pop offset + 每条 inflight 消息的不可见截止时间），量大要关注 `pop` 相关内存与 RocksDB；**ack 丢失 = 重复消费**（不可见到期即重投，天然 at-least-once）；不可见时间太短会重投处理中的消息，太长会让失败消息迟迟不重试（官方约束 10s~12h）。

**追问：POP 是不是"RocketMQ 版 Share Groups"？**
思路一致（消息级分发 + 逐条 ack），但定位不同：POP 是 5.0 就有的主路径，Kafka 的 Share Groups 4.2 才生产可用。两者都以"放弃分区顺序"为代价换弹性。

### 5.8 消费限流

**结论**：三层限流——**客户端拉取阈值**、**broker 侧拉取配额/长轮询挂起**、**业务侧并发控制**，没有"全局一键限流"。

**客户端（4.x remoting 默认值）**：`pullThresholdForQueue`（1000 条）、`pullThresholdSizeForQueue`（100MB）、`consumeThreadMax`、`pullBatchSize`（32）、`consumeMessageBatchMaxSize`（默认 1）；**5.x gRPC** 换成 `maxCacheMessageCount`（默认 1024 条）、`maxCacheMessageSizeInBytes`（默认 64MB）、`setConsumptionThreadCount`（默认 20），没有 `pullBatchSize` 这类参数，批量由 `receive(maxNum, ...)` 现传。**Broker**：无消息时长轮询挂起、`pullMessageThreadPoolNums`；**业务**：信号量、线程池隔离、下游限流（真瓶颈常在这里）。

**追问：消费者 CPU 不高但堆积不降，先查什么？**
先看**单条处理耗时分布**（是否卡在下游 RPC/DB 锁），再看**是否 rebalance 风暴**（日志频繁 `doRebalance`），再看**拉取是否被流控**（`pullThresholdForQueue` 打满会暂停拉取）。"加消费者"只在"队列数足够 + 单条处理是并行瓶颈"时有效。

---

## 6. 定时/延迟与过滤

### 6.1 4.x 的 18 个延迟级别

**结论**：4.x 只支持**固定 18 级**，发送时设 `delayTimeLevel`（1~18），broker 先写到内部 Topic `SCHEDULE_TOPIC_XXXX` 的第 `level-1` 个队列，`ScheduleMessageService` 定时扫描到期后还原真实 Topic 投递。

| level | 延迟 | level | 延迟 |
| --- | --- | --- | --- |
| 1 | 1s | 10 | 6min |
| 2 | 5s | 11 | 7min |
| 3 | 10s | 12 | 8min |
| 4 | 30s | 13 | 9min |
| 5 | 1min | 14 | 10min |
| 6~9 | 2~5min | 15~18 | 20min / 30min / 1h / 2h |

发送侧只有一行：`msg.setDelayTimeLevel(3)`（4.x remoting），即 10s 后投递。

**机制与边界**：一个 level 一个队列，每队列一个定时任务按 offset 扫队头，到期还原投递；**精度受扫描周期影响**，同一秒到期的消息大量堆积时会延迟（队头未到期不能越过）；级别不可自定义（改 `messageDelayLevel` 需重启且 18 个队列对齐）；**重试队列复用同一套级别**（5.6）。

**追问：为什么 4.x 不做任意时间？**
"任意时间"需要按到期时间有序扫描的索引；18 级本质是"18 个 FIFO 队列 + 每队列一个到期时间"，天然只支持固定档位。这就是 5.x 引入 TimerWheel + TimerLog 的原因。

### 6.2 5.x 任意时间定时消息（TimerWheel / TimerLog）

**结论**：5.0 起（RIP-43）支持任意时间点：发送时设 `deliveryTimestamp`（毫秒时间戳），消息先写独立的 **TimerLog**（顺序日志），**TimerWheel**（分层时间轮）只存"到期时间 → TimerLog 位置"的索引；推进到到期点后读回消息、重写真实 Topic，消费者才可见。

要点：**精度** `timerPrecisionMs` 默认 **1000ms**（可选 100/200/500/1000），秒级；**上限**官方文档写"**最大 24 小时、不可修改**，超范围或早于当前时间**立即投递**"，而 `MessageStoreConfig.timerMaxDelaySec` 源码默认为 **3 天（`3600*24*3`）**，5.5.1 源码对超限消息返回 `WHEEL_TIMER_MSG_ILLEGAL` **拒写**——自建集群以部署配置为准（口径差异见 12 节）；**Topic 必须声明 `message.type=DELAY`**（`mqadmin updateTopic -a +message.type=DELAY`），否则拒收；**大量同一时刻的消息会抖动**，官方建议不要给大量消息设同一投递时间；TimerLog 落盘，重启后继续按原到期时间投递（但有延迟抖动）；**5.4 起（RIP-82）** 定时/事务/索引可基于 RocksDB，`timerEngine` 可切换。

```java
// 5.x gRPC：10 分钟后投递（Topic 必须是 DELAY 类型）
Message message = provider.newMessageBuilder()
        .setTopic("order-delay-topic")
        .setDeliveryTimestamp(System.currentTimeMillis() + 10 * 60 * 1000L)
        .setBody(body)
        .build();
producer.send(message);
```

**追问：5.x 时间轮和 Netty 的 HashedWheelTimer 一样吗？**
形似而不同：Netty 存任务对象在内存，适合进程内短延迟；RocketMQ 的轮**只存索引**（到期时间 + TimerLog 偏移），消息本体在磁盘，所以能支撑"亿级定时消息 + 重启恢复"。代价是到期要"读盘 + 重写"，单条成本高于内存定时器。

### 6.3 Tag 过滤与 SQL92 过滤

**结论**：Tag 过滤是**broker 侧零 IO 过滤**（CQ 存 8B tag hash，不匹配直接跳过）；SQL92 是**broker 侧读属性过滤**（需读消息 properties，IO 成本高，须显式开启）。

| 维度 | Tag | SQL92 |
| --- | --- | --- |
| 表达式 | `tagA \|\| tagB`、`*` | `amount > 100 AND region = 'sh'` |
| 位置 / IO | Broker，CQ 层 hash 比对；几乎零 IO | Broker，`enablePropertyFilter=true` 后读 CommitLog 属性；每条候选读一次 |
| 能力 | 单值等值/或 | 任意属性布尔表达式 |
| 适用 | 90% 的业务分流 | 金额区间、地域、版本号等复杂条件 |

**边界**：Tag 是单值（多语义要 `||` 或拆 Topic）；**hash 会冲突**——broker 先 hash 粗筛、命中后再读消息体做字符串精确比对，所以只会多读不会错投；SQL92 属性必须发送时写入（官方建议 keys+values < 16KB）；**订阅关系必须组内一致**，同组不同实例订阅不同 Tag 会导致消息被错误过滤/重复消费（线上高频坑）。

**追问：过滤放 broker 还是 consumer？**
broker 过滤省带宽但不匹配的消息也要耗 CPU/IO（SQL92 要读盘）；consumer 过滤省 broker 资源但浪费网络。RocketMQ 的选择是"Tag 在 broker（便宜）+ SQL 在 broker 但默认关闭（贵）"，本质是把成本放在哪一侧。

### 6.4 重试队列的分级

**结论**：`%RETRY%group` 不是"一个队列"，而是**按延迟级别分多个队列**的重试 Topic，broker 按 `reconsumeTimes` 投到对应级别，形成"10s → 30s → 1m → … → 2h"的阶梯（实现见 5.6）。

| 重试次数 | 约延迟 | 重试次数 | 约延迟 |
| --- | --- | --- | --- |
| 1 | 10s | 9~12 | 5~10min |
| 2 | 30s | 13~14 | 20~30min |
| 3~5 | 1~3min | 15~16 | 1~2h |

**边界**：阶梯**固定**，不能按业务自定义退避（要自定义就用 5.x 定时消息自建调度）；重试消息与正常消息共享 CommitLog 与磁盘，重试风暴会挤占正常写入与 PageCache；`%RETRY%` 堆积是"消费健康度"核心指标，必须单独告警。

---

## 7. 高可用与运维

### 7.1 DLedger / Controller 模式的主备切换

**结论**：4.x 原生主从**不自动切换**；两条自动切换路线是 **DLedger 模式**（broker 内嵌 Raft，用 DLedger 接管 CommitLog）与 **Controller 模式**（Controller 选主，broker 仍是普通 CommitLog）。**Controller 是 5.x 主推，5.5.1 已把 legacy Broker DLedger 模式标记废弃**。

| 维度 | DLedger 模式 | Controller 模式 |
| --- | --- | --- |
| 引入 / 数据格式 | 4.5 引入；DLedger 自有日志，**与普通 CommitLog 不兼容** | 5.0（RIP-44）引入，5.2 加 jRaft Controller（RIP-67）；普通 CommitLog，可从主从升级 |
| 选主 | Broker 组内 Raft | Controller（Raft 集群）决定 master |
| 部署 | 无额外组件 | 独立部署或内嵌 NameServer（`enableControllerInNamesrv=true`） |
| 粒度 | 整组 3/5 副本 | 按 broker 组，支持 SyncStateSet、`minInSyncReplicas`、`allAckInSyncStateSet` |
| 现状 | **5.5.1 deprecated** | 官方推荐；新部署需显式开启 `enableControllerMode=true`（默认 false） |

Controller 关键机制：**SyncStateSet** 是与 master 同步的副本集合，每 `checkSyncStateSetPeriod` 检查，落后超 `haMaxTimeSlaveNotCatchup`（默认 15s）被踢出；默认只从 SyncStateSet 选主（`enableElectUncleanMaster=false`，开了可能选到落后副本丢消息）；`allAckInSyncStateSet=true` 要求全部同步副本 ack（最强"不丢"），`inSyncReplicas`/`minInSyncReplicas` 默认 1；Controller 模式下 broker **不需要配 brokerId/brokerRole**，由 Controller 下发；切换需秒级，期间客户端会看到 `SLAVE_NOT_AVAILABLE`/超时，靠生产端重试兜住。

**追问：Controller 一定比 DLedger 好吗？**
不是"好"，是"更贴合云原生运维"：复用普通 CommitLog（可原地从主从升级、格式统一），把选主从"每组各跑一个 Raft"收敛成"一个控制器管全局"，还能做副本调度与降级。DLedger 的优势是单组自治、无外部依赖，但格式割裂、**不支持带数据原地迁移**。新项目直接选 Controller。

### 7.2 消息堆积：排查与处理

**结论**：堆积 = 某队列 `maxOffset - consumerOffset` 持续增长；处理顺序是"**先定位生产突增还是消费变慢，再决定扩容、优化还是降级**"，不是无脑加机器。

排查：① `mqadmin consumerProgress -n <ns> -g <group>` 看**每队列** diff——均匀涨是消费能力不足，个别涨是热点 key 或该队列消费者故障，为负是位点异常；② 消费端看单条耗时 P99、GC、下游 DB/RPC 延迟、是否频繁 rebalance、线程池是否打满；③ 生产端看流量突增、`%RETRY%` 堆积、大消息；④ broker 看 `DispatchBehindBytes`、PageCache 命中、磁盘 IO。

| 手段 | 说明 | 注意 |
| --- | --- | --- |
| 扩消费者 | ≤ 总队列数（4.x）；POP 无此限制 | 队列不够时加了也空转 |
| 扩队列 / 提并发 | `mqadmin updateTopic` 增读写队列数；`consumeThreadMax`、批量、异步化下游 | 改变顺序映射、等 rebalance 才分配；下游可能被压垮 |
| 临时转发 | 起临时消费者转到 N 倍队列的新 Topic | 应急经典方案，处理转发失败与重复 |
| 优化单条 / 降级 | 批量写库、缓存、去同步 RPC；或 `seek` 到最新、直接丢 | 治本需发版；降级会永久丢失，需业务确认 |

**边界（必须主动说）**：**堆积本身不是故障，消费追不上才是**。RocketMQ 因"顺序写 + 索引分离"，堆到亿级也只是文件变多、写入不显著变慢——这是它相对 RabbitMQ 的核心优势；但堆积会让消费变冷读（PageCache 命中下降）、让重启恢复变慢（重建 CQ 与堆积量成正比），所以"能堆"不等于"不用管"。

**追问：堆积 1 亿条，重启 Broker 要多久？**
看 CQ 是否完整：正常关闭/未损坏只需加载 CQ 索引（分钟级）；异常宕机后要从 CommitLog 重建 CQ，可能"每 GB 数秒~数十秒"，1 亿条（约 100GB）可能几十分钟。生产上要避免"大堆积 + 暴力重启"。

### 7.3 消息幂等

**结论**：默认 **at-least-once**，重复来自生产重试、消费重试、rebalance、位点回退、POP 超时，所以**幂等是业务必备**。

| 重复来源 | 机制 | 对策 |
| --- | --- | --- |
| 生产重试 | 响应丢失但 broker 已写入 | 业务唯一键 + 消费去重（RocketMQ 无内置发送幂等） |
| 消费失败重试 | `RECONSUME_LATER` 重投 | 处理可重入 + 状态机校验 |
| rebalance | 位点回退/队列换主 | 幂等键、去重表 |
| POP 超时 | ack 前被重投 | 处理完再 ack 或延长不可见时间 |
| 位点重置 | 人工回放 | 明确会产生重复，下游可重入 |

三种落地：唯一索引（订单号 + 状态，`INSERT` 冲突即跳过）；去重表/Redis `SETNX`（注意 TTL 与重放窗口）；状态机/版本号（已支付则忽略重复的支付成功）。去重键必须来自业务（订单号），**不能用 msgId/offset**（重试消息有新 msgId，重放/换集群 offset 会变）。完整方案见 [幂等与去重专题](../distributed-systems/idempotency-and-dedup.md)。

**追问：RocketMQ 有 exactly-once 吗？**
没有端到端的。RocketMQ **没有 Kafka 那种 PID + 分区内序列号的生产者幂等**——发送超时重试完全可能写入两次，只能靠业务幂等兜；事务消息只保证"本地事务结果"与"消息最终可见"一致，不保证消费不重复。端到端只能"at-least-once + 业务幂等 + 对账"。

### 7.4 可靠性三段

| 环节 | 丢失/重复场景 | 对策 |
| --- | --- | --- |
| 生产 | oneway/异步不看结果；超时但未写入；重试耗尽 | 同步 `send()` 并检查 `SendResult`；失败落库补偿；事务消息/本地消息表；`sendMsgTimeout` 与业务 RT 匹配 |
| 存储 | 异步刷盘掉电丢 500ms；异步复制 master 磁盘坏丢未复制段；单副本无冗余 | `SYNC_FLUSH` + `SYNC_MASTER`（或 `allAckInSyncStateSet`）；三副本跨机架；监控刷盘/复制延迟 |
| 消费 | 先提交后处理；处理失败但位点已推进；DLQ 无人处理 | 处理成功再提交；失败进重试/DLQ；DLQ 告警 + 人工兜底；幂等 |

**追问：三段做满就不丢了吗？**
不。还有三类配置兜不住：三副本同时故障（需异地容灾/多集群复制）、消费端"处理成功但业务事务回滚"（只能对账）、磁盘静默损坏/文件系统 bug。所以核心链路**必须有对账**。

### 7.5 关键监控指标

| 层 | 指标 | 告警含义 |
| --- | --- | --- |
| Broker | 发送 TPS / 失败率 / RT P99、`DispatchBehindBytes` | 写入能力、尾延迟、CQ 构建落后 |
| Broker | 磁盘水位、刷盘耗时、PageCache 命中、主从落后字节 | 拒写、同步刷盘恶化、冷读、切换丢数据 |
| 消费组 | 堆积量（按队列）、消费 TPS | 积压核心指标 |
| 消费组 / 客户端 | `%RETRY%` / `%DLQ%` 堆积、发送失败率、rebalance 次数 | 失败风暴与稳定性 |

### 7.6 常见生产坑清单

- **队列数拍脑袋**：建 Topic 时没按消费并发规划，消费者扩到超过队列数后一半空转；
- **Topic 类型没声明**：延迟/事务/顺序消息发到 NORMAL Topic 直接被拒（5.x 强校验）；
- **订阅关系不一致**：同组不同 Tag 订阅导致消息被错误过滤/重复消费；广播当集群用则无重试无 DLQ；
- **顺序消息毒丸**：一条消息无限重试卡住整队列，没有 `maxReconsumeTimes` 与告警；
- **大消息**：接近 4MB 拖慢 put 锁与复制，批量还会整批失败；
- **异步发送不看回调**：异常被吞，消息静默丢失；
- **开了 `enableElectUncleanMaster`**：切换时选到落后副本、丢最近消息；
- **大堆积 + 暴力重启**：触发 CQ 重建，启动几十分钟；**DLQ 无人消费**则堆到磁盘满才发现。

---

## 8. 选型与对比

### 8.1 三维对比

| 维度 | RocketMQ 5.5 | Kafka 4.x | RabbitMQ 4.x |
| --- | --- | --- | --- |
| 模型 | 队列 + 发布订阅（POP 叠加消息模型） | 分区日志 + 消费组 | AMQP 队列 + exchange 路由 |
| 单机吞吐 / 延迟 | 十万级/s，ms 级 | 百万级/s，ms~几十 ms | 万级/s，微秒~ms（空队列/小消息；持久化后 ms 级） |
| 顺序 | 队列内 FIFO（原生顺序消息） | 分区内有序 | 单队列有序 |
| 延迟消息 | 4.x 18 级；5.x 任意时间 | 无原生 | 4.4 起 quorum 原生延迟；4.3 起延迟重试 |
| 事务消息 | 半消息 + 回查（DB↔MQ） | 仅 Kafka 内部 | 无 |
| 重试/死信 | 原生 `%RETRY%` / `%DLQ%` | 自建（4.4 起 Share Groups 有 DLQ） | 原生 DLX |
| 堆积能力 | 强（顺序写 + 索引分离） | 强（分层存储解耦） | 弱（内存/流控） |
| 协议 / 运维 | gRPC + remoting；NS + Broker + Proxy | 自定义二进制；KRaft、分区规划 | AMQP / MQTT；单机可跑 |
| 生态 / 典型 | 阿里系、Dashboard；交易、支付、履约 | Connect/Streams 最全；日志、CDC、流处理 | 插件丰富；企业集成、复杂路由 |

### 8.2 选型结论

- 业务消息、要延迟/事务/重试死信、要能堆 → **RocketMQ**；
- 日志/埋点/流处理/多下游重放 → **Kafka**（细节见 [Kafka 总结](../kafka/summary.md)）；
- 协议集成（AMQP/MQTT）、复杂路由、低延迟小消息 → **RabbitMQ**；
- 多租户、跨地域、存算分离 → **Pulsar**（代价是 BookKeeper 运维）；
- 不想运维 → 云托管版，选型时把"运维人力"折成成本。

**追问：5.x 加了 POP 和 gRPC，能替代 Kafka 吗？**
不能。POP 补的是"弹性消费"，不补"流生态"：Connect/Streams、分层存储、百万级吞吐、Exactly-Once 流处理都没有对等物；反过来 Kafka 补 Share Groups 也补不出"事务消息回查 + 延迟消息 + 死信工作流"。**按主场景选。**

### 8.3 RocketMQ 5.x 的边界：什么场景不该用

- **超大规模日志管道**（每天 TB 级）：Kafka 的批量、压缩、分层存储成本更低；
- **要"流处理 + 消息"一套系统**：RocketMQ 流能力（Streams）生态薄弱，复杂计算要外挂 Flink；
- **要 AMQP/MQTT 标准协议**：RocketMQ 是私有协议 + gRPC，IoT 需额外适配；
- **跨地域多活**：开源版没有成熟跨集群复制（需自建 connector 或用云产品）；
- **小团队低流量**：三组件 + Dashboard + 监控的运维成本 > 收益；
- **强依赖"每分区 retention/compact"**：RocketMQ 按时间整文件删，不支持 compact。

**追问：5.x 的 Serverless 弹性成熟吗？**
方向明确（Proxy 无状态、逻辑队列、BrokerContainer），但"存算分离 + 按需弹性"在开源版的落地不如云产品；社区版 tiered store 仍在演进。选型时把"弹性"当**云产品特性**而非开源版能力更稳。

---

## 9. 版本演进（加分项）

| 版本 | 时间 | 关键特性 | 面试价值 |
| --- | --- | --- | --- |
| 4.x（4.9.8） | 2024-01-29 | 最后一个 4.x 维护版；remoting 富客户端、18 级延迟、DLedger 模式 | 存量基线、迁移起点 |
| **5.0.0** | 2022-09-09 | **Proxy + gRPC**（RIP-39）、**任意时间定时**（RIP-43）、**POP**、服务端 rebalance（RIP-19）、逻辑队列（RIP-21）、BrokerContainer（RIP-31）、slave 转 master（RIP-32）、quorum 写与降级（RIP-34）、**DLedger Controller**（RIP-44） | 5.x 架构分水岭 |
| 5.1.x | 2023-02-16 起 | 5.1.4：生产者自动攒批（RIP-27）、队列选择优化（RIP-63）、RocksDB 存元数据（RIP-66-1） | 生产可用性补齐 |
| **5.2.0** | 2024-01-30 | 海量消息随机索引（RIP-65）、RocksDB 存 CQ（RIP-66）、**jRaft Controller**（RIP-67） | 大堆积索引成本、Controller 自主可控 |
| **5.3.0** | 2024-07-10 | ACL 2.0（RIP-68），后续 5.3.x 修 Controller/POP/定时 | 权限模型升级 |
| **5.4.0** | 2025-12-24 | **优先级消息**（RIP-80）、**定时/事务/索引基于 RocksDB**（RIP-82） | 业务分级、定时引擎可切换 |
| **5.5.0 / 5.5.1** | 2026-04-10 / 2026-08-20 | **Lite Mode / Lite Topic**（RIP-83，面向 AI 场景轻量订阅）；5.5.1 原生 RocksDB CQ Compaction Filter、废弃 legacy Broker DLedger、fastjson2 安全升级 | 新消息模型；DLedger 退场信号 |

**5.3+ 的机制与边界**（均以对应版本 release notes 为准）：**5.3 的 RIP-68 把 ACL 升级到 2.0**（授权模型重做），5.5.1 仍在修 ACL 2.0 的授权上下文处理，升级前要核对权限模型差异、按新模型重配。**5.4 的 RIP-80 引入消息优先级**，适合告警/工单这类"分级消费"场景，但公开文档与客户端矩阵还不完整（5.5.0 才在 gRPC 侧补 Priority 集成测试），别在面试里展开实现细节。**5.4 的 RIP-82 让定时消息、事务消息与索引可落到 RocksDB**（`timerEngine` 可切换、`indexRocksDBEnable`），把海量定时/索引的随机读写从 mmap 文件转到 KV，代价是 compaction、本地盘占用与引擎切换的兼容问题（5.5.0 才修了 timer engine 切换配置持久化的 bug）。**5.5 的 RIP-83 Lite Topic** 是面向 AI 场景的轻量订阅模型：用 Lite Topic 承载大量会话级订阅，配长轮询、事件分发与独立生命周期/指标，5.5.1 补了服务端 Lite Simple Consumer；边界是新模型、周边工具尚不成熟，非会话型业务不必上。

**能说清"5.0 为什么拆 Proxy""POP 解决了 4.x 什么结构性问题""DLedger 为什么被 Controller 取代"，就已超过大多数候选人。**

---

## 10. 快问快答 40 题

| # | 问题 | 一句话答案 |
| --- | --- | --- |
| 1 | RocketMQ 的本质 | CommitLog 顺序日志 + ConsumeQueue 逻辑队列的业务消息中间件 |
| 2 | 四大组件 | Producer、Consumer、NameServer、Broker（5.x 加无状态 Proxy） |
| 3 | NameServer 有状态吗 | 无状态、节点间不通信，Broker 向每台全量注册 |
| 4 | 路由多久生效 | Broker 30s 注册、120s 无心跳剔除、客户端 30s 拉取 |
| 5 | Topic 与 Queue | Topic 逻辑分类，物理拆多个 MessageQueue 做并行与扩容 |
| 6 | Tag 与 Key | Tag 二级分类（CQ 存 hash 过滤），Key 业务标识（IndexFile 查询） |
| 7 | 集群 vs 广播 | 组内分摊 + 位点在 broker vs 全量 + 本地位点且不支持重试 |
| 8 | 三种发送 | sync 等结果、async 回调、oneway 不等（可能静默丢） |
| 9 | 默认重试几次 | 3 次尝试（含首次），只对可重试异常生效 |
| 10 | CommitLog 多大 | 1GB/文件，全 Topic 混写、只追加 |
| 11 | CQ 一条多大 | 20B = 8B 偏移 + 4B 大小 + 8B tag hash，30 万条/文件 |
| 12 | 为什么 CQ 定长 | 第 N 条偏移可直接算出，O(1) 定位，无需查找结构 |
| 13 | IndexFile 作用 | 按 Key/时间查消息，40B 头 + 500W 槽 + 2000W 条目 ≈ 420MB |
| 14 | 为什么两者分开 | 写要全 Topic 顺序追加，读要按队列随机定位，目标冲突 |
| 15 | 刷盘方式 | ASYNC_FLUSH（500ms 批量）与 SYNC_FLUSH（组提交 fsync） |
| 16 | 复制方式 | ASYNC_MASTER / SYNC_MASTER（等 slave ack），与刷盘共四组合 |
| 17 | 默认配置丢什么 | 异步刷盘 + 异步复制：掉电丢 ~500ms，磁盘坏丢未复制段 |
| 18 | 为什么快 | 顺序写 + mmap/PageCache + 定长索引 + 堆积不劣化写入 |
| 19 | 与 Kafka 零拷贝区别 | Kafka 用 sendfile；RocketMQ 是 mmap 读后写 socket，多一次拷贝 |
| 20 | 按 Key 怎么查 | IndexFile 哈希槽 → 链表 → 读 CommitLog（需发送设 Key） |
| 21 | 文件怎么删 | 按时间整文件删（默认 72h），不支持按 Topic 删 |
| 22 | Push 的本质 | 长轮询 Pull 的封装，broker 无消息时挂起请求 |
| 23 | rebalance 谁算 | 4.x 各客户端独立算（无 coordinator），20s 一轮 |
| 24 | 默认分配策略 | `AllocateMessageQueueAveragely`，另有环状/一致性哈希/静态 |
| 25 | 消费者能超队列数吗 | 4.x 不能（多的空转），5.x POP 可以 |
| 26 | offset 存哪 | 集群存 broker 的 `consumerOffset.json`（5s 上报），广播存本地 |
| 27 | 消费失败怎么办 | `RECONSUME_LATER` → 发回 broker → `%RETRY%group` 延迟重投 |
| 28 | 几次进 DLQ | 并发消费默认 16 次（阶梯约 4.8h），之后进 `%DLQ%group` |
| 29 | 顺序怎么实现 | 生产端按 key 选同队列 + 消费端队列锁 + 单线程 |
| 30 | 顺序的风险 | 队列级队头阻塞，一条毒丸卡死整队列 |
| 31 | 事务消息流程 | 半消息 → 本地事务 → commit/rollback → 回查（最多 15 次） |
| 32 | 与 Kafka 事务区别 | RocketMQ 管 DB↔MQ，Kafka 管 Kafka 内部原子写 |
| 33 | 4.x 延迟消息 | 18 级固定（1s~2h），写 `SCHEDULE_TOPIC_XXXX` 按级分队列 |
| 34 | 5.x 定时消息 | 任意时间戳，TimerLog 存消息 + TimerWheel 存索引，秒级 |
| 35 | 延迟上限 | 文档 24h、超限立即投递；源码 `timerMaxDelaySec` 默认 3 天、超限拒写（以部署配置为准） |
| 36 | Tag 过滤为何便宜 | CQ 存 8B tag hash，不匹配直接跳过，不读 CommitLog |
| 37 | SQL92 前提 | broker `enablePropertyFilter=true`，且要读属性（IO 高） |
| 38 | 堆积怎么查 | `consumerProgress` 按队列看 diff，区分突增/变慢/倾斜 |
| 39 | 主备切换方案 | 4.x 不自动；DLedger（废弃）与 Controller（推荐） |
| 40 | 怎么选 | 业务消息、要延迟/事务/死信、能堆 → RocketMQ；日志/流 → Kafka |

---

## 11. 面试答题模板与反问

### 11.1 完整项目案例：背景 → 方案 → 权衡 → 结果

> **背景**：下单后要触发 12 个下游，原来同步 RPC 串行，峰值 RT 800ms，任何一家抖动都拖垮下单。
>
> **方案**：改成"本地事务 + 事务消息"投 `order-created`，下游各建消费组；核心（库存、履约）用同步发送 + 顺序消息（按订单号选队列），非核心（报表、通知）用异步可丢；关单用 5.x 定时消息（30 分钟任意时间点）；消费失败进重试、16 次后 DLQ + 告警；消费端用"订单号 + 状态机"幂等。
>
> **权衡**：① 没上双同步——下单写多读少、对 RT 敏感，最终选"同步刷盘 + 异步复制 + Controller 三副本"，接受极端切换丢秒级消息，用对账兜底；② 没把所有下游做成顺序消费——顺序带来队头阻塞，只对库存扣减、履约状态机用；③ 队列数按峰值消费并发规划到 16（建 Topic 时的默认值通常偏小），避免大促扩容时消费者空转。
>
> **结果**：下单 RT 从 800ms 降到 120ms，下游故障不影响主流程；大促峰值 8 万 TPS，堆积靠"扩消费者 + 临时转发"10 分钟追平；沉淀了建 Topic 规范（类型/队列数/重试次数/DLQ 告警）。
>
> **踩过的坑**：延迟消息发到 NORMAL Topic 被 5.x 拒收；同组两个实例订阅不同 Tag 导致消息"消失"，查了两小时；顺序消费的脏数据卡住履约队列，后来加 `maxReconsumeTimes` + 跳过工具。

### 11.2 三个高频场景题的骨架

- **"设计一条不丢消息的链路"**：生产同步 send + 检查结果 + 失败补偿（或事务消息/本地消息表）→ 存储同步刷盘 + 同步复制/Controller 三副本 → 消费处理成功再提交 + 幂等 + 重试/DLQ → 对账。收尾主动说三段边界（7.4）。
- **"堆积一千万条怎么办"**：`consumerProgress` 看分布（均匀/倾斜）→ 定位生产突增还是消费变慢 → 扩消费者（≤队列数）/扩队列/POP 扩容 → 临时转发到多队列新 Topic → 优化单条处理 → 非核心降级。强调"队列数是 4.x 的并行度天花板"。
- **"重复/乱序怎么排查"**：重复看是否重试、rebalance、POP 超时、位点重置，用业务唯一键去重；乱序看生产端是否换队列重试、消费端是否并发、是否 rebalance 换主，顺序业务改顺序消息 + 版本号校验。

### 11.3 不会答时怎么办

不要编。可以说："这块我没在生产踩过，我的理解是……（讲机制），如果是我会先用 `consumerProgress` / 轨迹验证，再决定扩容还是改消费逻辑。" 或把问题拉回相邻领域："这和 rebalance 抖动本质一样，都是分配不一致窗口内重复消费，靠幂等兜底。" 面试官更怕"张口就来"，不怕"知道边界"。

### 11.4 可以反问的问题

- 用 4.x 还是 5.x？Proxy 是 Local 还是 Cluster？gRPC 客户端铺开了吗？主备切换用 DLedger 还是 Controller，有没有做 `allAckInSyncStateSet`？
- 延迟消息用 18 级还是任意时间？大量同时刻消息怎么治理？
- 消费失败的重试与 DLQ 谁管？`%DLQ%` 的告警与捞取流程是什么？堆积告警阈值怎么定，大促扩容是加消费者、加队列还是临时转发？

---

## 12. 参考资料

- 官方文档（5.x）：<https://rocketmq.apache.org/docs/>；部署与 Local/Cluster：<https://rocketmq.apache.org/docs/deploymentOperations/01deploy/>；主备切换（Controller 参数）：<https://rocketmq.apache.org/docs/deploymentOperations/03autofailover/>；概念与领域模型：<https://rocketmq.apache.org/zh/docs/domainModel/01main/>、<https://rocketmq.apache.org/zh/docs/introduction/02concepts/>
- 消费者类型：<https://rocketmq.apache.org/docs/featureBehavior/06consumertype/>；消费负载均衡：<https://rocketmq.apache.org/docs/featureBehavior/08consumerloadbalance/>；消费重试：<https://rocketmq.apache.org/docs/featureBehavior/10consumerretrypolicy/>；定时/延时消息：<https://rocketmq.apache.org/zh/docs/featureBehavior/02delaymessage/>；4.x 18 级：<https://rocketmq.apache.org/docs/4.x/producer/04message3/>；参数限制（4MB、16 次重试、60s 回查、4h 半消息）：<https://rocketmq.apache.org/docs/introduction/03limits/>
- 发布说明：<https://rocketmq.apache.org/release-notes/>（[5.0.0](https://rocketmq.apache.org/release-notes/2022/09/09/5.0.0) / [5.2.0](https://rocketmq.apache.org/release-notes/2024/01/30/5.2.0) / [5.3.0](https://rocketmq.apache.org/release-notes/2024/07/10/5.3.0) / [5.4.0](https://rocketmq.apache.org/release-notes/2025/12/24/5.4.0) / [5.5.0](https://rocketmq.apache.org/release-notes/2026/04/10/5.5.0) / [5.5.1](https://rocketmq.apache.org/release-notes/2026/08/20/5.5.1)）；GitHub：<https://github.com/apache/rocketmq>；RIP：<https://github.com/apache/rocketmq/wiki/RocketMQ-Improvement-Proposal>
- 源码锚点（5.x develop）：存储 `CommitLog#asyncPutMessage`、`DefaultMessageStore#asyncPutMessage`、`ReputMessageService#doReput`、`ConsumeQueue`（`CQ_STORE_UNIT_SIZE=20`）、`IndexFile#putKey`（`indexSize=20`）、`MessageStoreConfig`（1GB / 30W×20 / `maxHashSlotNum=500W` / `maxIndexNum=2000W` / 72h）；路由 `BrokerController#registerBrokerAll`、`RouteInfoManager#scanNotActiveBroker`；生产 `DefaultMQProducerImpl#sendDefaultImpl`、`SendMessageProcessor#sendMessage`；消费 `PullMessageService#run`、`RebalanceService#run`、`RebalanceImpl#doRebalance`、`ConsumeMessageConcurrentlyService#sendMessageBack`；事务 `TransactionalMessageCheckService`、`TransactionalMessageServiceImpl#check`；定时 `TimerMessageStore` / `TimerWheel` / `TimerLog`；主备 `HAService`、Controller（`enableControllerMode`、`controllerAddr`）。关联：[分布式事务 §6](../distributed-systems/distributed-transactions.md)、[幂等与去重 §8](../distributed-systems/idempotency-and-dedup.md)、[Kafka 总结](../kafka/summary.md)、[RPC 与服务治理](../distributed-systems/rpc-and-service-governance.md)

**未核实 / 口径不一致项**：

1. **5.x 定时上限**：官方文档"最大 24 小时、超限立即投递"；`MessageStoreConfig.timerMaxDelaySec` 源码默认 `3600*24*3`（3 天），5.5.1 源码对超限消息返回 `WHEEL_TIMER_MSG_ILLEGAL` 拒写。两条路径行为不一致，自建集群以部署配置与实测为准。
2. **事务回查参数**：文档"60s 间隔、4h 半消息超时" vs 代码 `transactionCheckInterval=30000`、`transactionTimeOut=6000`、`transactionCheckMax=15`，两处口径均列出。
3. **5.1.0 首批特性**：只核实 5.1.4 的 RIP-27/63/66-1，版本表按"5.1.x 线"合并。
4. **5.x gRPC 广播消费支持**：未找到明确能力矩阵，本文只写"以集群消费为主"。
5. **分层存储成熟度**：5.4/5.5 release notes 有大量 tiered storage 修复，说明存在且在演进，但缺生产部署指南，按"演进中"描述。
6. **5.x 消费读路径零拷贝优化范围**：只确认整体仍是 mmap 为主、无 Kafka 式 sendfile。
7. **吞吐数字**（十万级 vs 百万级）：社区通行口径，强依赖消息大小、磁盘与副本配置，不宜当基准。

---

## 附：一页速记

**模型**
1. RocketMQ = 业务消息中间件：CommitLog 顺序日志（全 Topic 混写）+ ConsumeQueue（20B/条）+ IndexFile（Key/时间查询）；Topic 逻辑分类，MessageQueue 是并行/顺序/扩容单位，Tag 二级分类（CQ 存 hash 零 IO 过滤），Key 建索引供查询。

**架构**
2. 四组件 + 5.x 无状态 Proxy（Local / Cluster），gRPC 轻客户端，remoting 4.x 兼容。
3. NameServer 无状态、互不通信：Broker 30s 全量注册、120s 无心跳剔除、客户端 30s 拉取；路由最终一致，靠生产端故障规避兜住。

**存储**
4. 1GB CommitLog 追加写 → 异步 Reput 建 6MB CQ / 420MB IndexFile；CQ 落后可重建，CommitLog 是唯一事实源。
5. 刷盘 ASYNC（500ms）/ SYNC（组提交）× 复制 ASYNC / SYNC = 四组合；默认组合掉电丢 500ms、磁盘坏丢未复制段。
6. 快在顺序写 + mmap/PageCache + 定长索引 + 堆积不劣化写入；与 Kafka 的差别是**消费读没有 sendfile**（多一次拷贝），换来按队列 O(1) 定位。

**生产**
7. 同步 send 等 `SEND_OK`；异步回调必须处理；oneway 会静默丢。默认 3 次尝试，失败换队列（故障规避默认关）；顺序 = 业务 key 选同队列 + 消费端队列锁，扩容破坏映射、失败重试会乱序。
8. 事务消息 = 半消息 + 本地事务 + op 标记 + 回查（15 次，超限转 `TRANS_CHECK_MAXTIME_TOPIC`），只管生产侧一致。

**消费**
9. Push = 长轮询 Pull；4.x rebalance 客户端各自算（20s、无 coordinator），默认平均分配，队列独占、消费者 ≤ 队列数。
10. 集群位点在 broker（5s 上报），广播在本地且不支持重试；`RECONSUME_LATER` → `%RETRY%` 按 3+次数选级别 → 16 次后 `%DLQ%`（约 4.8h）。
11. 5.x POP：消息级分发、broker 管位点与 ack、不可见时间驱动重试，消费者可超队列数；代价是失去队列顺序、broker 状态膨胀。

**时间与过滤**
12. 4.x 18 级（1s~2h）写 `SCHEDULE_TOPIC_XXXX` 按级分队列；5.x 任意时间用 TimerLog + TimerWheel，秒级，文档上限 24h。
13. Tag 零 IO（hash 粗筛 + 读体校验）；SQL92 要 `enablePropertyFilter=true` 且读属性；订阅关系必须组内一致。

**运维**
14. 堆积 = `maxOffset - consumerOffset`（按队列看）；处理顺序：定位分布 → 扩消费者/队列/POP → 临时转发 → 优化单条 → 降级。
15. 主备：4.x 不自动；DLedger（5.5.1 废弃）→ Controller（Raft 选主 + SyncStateSet + `allAckInSyncStateSet`）。
16. 可靠性三段：生产确认、存储双同步/三副本、消费处理后再提交；幂等靠业务唯一键，不靠 msgId/offset；对账是最后防线。
17. 版本线：5.0 Proxy+gRPC+POP+任意定时+Controller → 5.2 RocksDB CQ / RIP-65 / jRaft → 5.3 ACL 2.0 → 5.4 优先级 + RocksDB 定时 → 5.5 Lite Mode；5.5.1 废弃 legacy DLedger。

**一句话**
> RocketMQ 的所有面试题，最终都指向同一个判断：**你能不能说清"用一份顺序日志 + 两套索引"换来了堆积能力与业务级投递语义，并且知道这份交换在写放大、顺序、延迟与一致性上的代价，以及线上由谁兜底。**

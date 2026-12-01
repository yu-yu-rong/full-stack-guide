# RabbitMQ 队列类型与存储：classic、quorum 与 stream

> 一句话概括：RabbitMQ 4.x 用三种完全不同的数据结构回答同一个问题——classic 是单节点 FIFO 队列，quorum 是基于 Raft 的复制状态机，stream 是追加日志；选错类型的代价不是「慢一点」，而是丢消息、队列不可用或磁盘被写爆。

预计阅读时间：大约 80 分钟

所属主题：[RabbitMQ 常见面试题总结](summary.md)

**版本基线**：RabbitMQ 4.4.0（2026-10-20 发布）。4.x 的关键变化：classic queue v2 成为唯一实现（v1 在 4.0 移除并自动迁移）、lazy queue 模式不再支持（4.0）、经典镜像队列移除（4.0）、quorum queue 成为推荐的数据安全队列、stream 持续增强（4.1 AMQP filter expressions、4.2 SQL 过滤、4.4 delayed / deferred messages）。本文的默认值优先对照官方 4.4 文档与 `rabbitmq-server` main 分支源码；无法核实的地方会明确标注「待核实」，不把社区口径当官方事实。

---

## 0. 阅读路线

### 0.1 按读者分层

| 读者 | 建议章节 | 关注点 |
| --- | --- | --- |
| 初级 / 刚接触 RabbitMQ | 1、2.1~2.3、3.1~3.3、4.1~4.3、6.1~6.3 | 三种队列分别是什么、怎么声明、什么时候会丢消息 |
| 中级 / 日常开发 | 全部，重点 2、3、4、6 | 存储结构、确认时机、TTL / DLX / 优先级、队列属性 |
| 高级 / 面试深挖 | 3.2~3.6、4.2~4.6、5、8、9 | Raft 提交流程、WAL 与 log compaction、stream offset / segment、故障边界 |
| 选型 / 架构 | 1.2~1.4、7、8、9 | 单队列上限、写放大、磁盘占用、按「可丢 / 顺序 / 重放 / 多消费者」选型 |

### 0.2 目录

1. 三类队列总览：队列、复制队列与追加日志
2. classic queue v2：单节点 FIFO 的存储与 paging
3. quorum queue：基于 Raft 的复制状态机
4. stream：append-only 日志与 offset 消费
5. 消息存储与持久化：三层 durable 与 fsync 时机
6. 队列属性与行为：长度、TTL、DLX、优先级与声明
7. 容量与选型：单队列上限、写放大与决策表
8. 边界与排查：多数派丢失、位点过期与声明冲突
9. 高频追问集（15 问）
10. 参考资料

附录：一页速记

### 0.3 先建立一张「版本地图」

| 版本 | 与队列类型 / 存储相关的关键变化 | 对工程的影响 |
| --- | --- | --- |
| 4.0 | **classic v1 移除并自动迁移到 v2**；**lazy 模式不再支持**；**经典镜像队列移除**；quorum delivery-limit 默认 20；默认最大消息 16 MiB | 4.x 的 classic 是「单节点队列」，不再是高可用队列 |
| 4.1 | quorum 性能与内存优化；**stream AMQP filter expressions** | 流可以按属性做服务端过滤 |
| 4.2 | **stream SQL 过滤**；quorum 大规模集群渐进式 leader 转移 | 流的「选择性消费」进入实用阶段 |
| 4.3 | **quorum 32 级严格优先级、delayed retry、unlimited returns、consumer timeout**；Ra v3 log compaction；非持久非排他 classic 默认禁用 | quorum 的功能短板大幅补齐 |
| 4.4 | **AZ-aware member placement、delayed messages、deferred messages**；classic 共享存储新 `.sqs` 格式；`x-stream-initial-offset` | 跨 AZ 部署与延迟消息不再依赖插件 |

> 说明：4.3 的「unlimited returns」指 delivery-limit 改为按 delivery-count 计算，显式 `basic.nack(requeue=true)` 不再累加投递次数；4.3 之前的语义不同。这个点在第 3.6 节展开。更完整的版本演进与升级路径见 [运维、选型与版本演进](operations-selection-and-version-evolution.md)。

---

## 1. 三类队列总览：队列、复制队列与追加日志

### 1.1 结论

RabbitMQ 4.x 里「队列」不是一种东西，而是三种语义完全不同的数据结构：

- **classic queue**：单节点、非复制的 FIFO 队列。消息被消费并 ack 后删除；节点挂了队列就不可用；持久化只保证「同一节点重启后还在」。
- **quorum queue**：基于 Raft 的复制状态机。消息写入多数派才算提交；leader 挂了自动选主；消费并 ack 后从状态机删除。它仍然是「队列」语义，不是日志。
- **stream**：append-only、可重复读的日志。消息按 offset 追加，消费不删除数据；多个消费者各自持有位点；按 retention（时间 / 大小）整段淘汰。

一句话选型：**要「低延迟的任务队列」用 classic；要「不丢、可自动故障转移的队列」用 quorum；要「重放、多下游、大积压」用 stream。**

### 1.2 总览对比表

| 维度 | classic queue | quorum queue | stream |
| --- | --- | --- | --- |
| 数据结构语义 | 单节点 FIFO 队列 | Raft 复制的队列状态机 | append-only 日志 |
| 持久化 | durable 队列 + persistent 消息才保证重启后恢复；非持久消息不保证恢复 | 所有消息都持久化（与 delivery_mode 无关） | 所有消息持久化，按 retention 保留 |
| 副本 | 无（4.0 起镜像队列移除） | 默认 3 副本，多数派提交 | 默认每个配置节点一个副本；`x-initial-cluster-size` 只限制初始集群跨度，新节点需 `add_replica` |
| 顺序 | 单队列 FIFO | 单队列 FIFO（优先级会改变投递顺序） | 单 stream / 单分区内按 offset 有序 |
| 吞吐 | 单队列受单核限制，适合中低吞吐、低延迟 | 低于 classic（多一次复制与 fsync），消息越大越慢 | 高吞吐，顺序写 + 批量，适合大积压 |
| 延迟 | 最低（内存命中时微秒~毫秒） | 较高（Raft 往返 + 磁盘） | 低~中（取决于 batch / 消费位点） |
| 消费模型 | push + ack，消息消费后删除 | push + ack，消息消费后从状态机删除 | pull / push 均可，按 offset 非破坏性读取 |
| 多消费者独立位点 | 不支持（竞争消费） | 不支持（竞争消费） | 支持（每个消费者独立 offset） |
| 重放 | 不支持 | 不支持 | 支持（seek 到任意未过期 offset） |
| TTL / DLX / 优先级 | 全部支持（优先级建议个位数 / 2~4 级） | 支持 TTL / DLX；4.3 起 32 级严格优先级 | 不支持 TTL / DLX / 优先级（用 retention 代替） |
| 临时 / 排他队列 | 支持 | 不支持（必须 durable，不能 exclusive） | 不支持（必须 durable，不能 exclusive） |
| 4.x 状态 | v2 是唯一实现；单节点，非复制 | **官方推荐的数据安全队列** | 持续增强：4.1 过滤表达式、4.2 SQL、4.4 延迟消息 |
| 典型场景 | 低延迟任务、RPC 回复、临时队列、大量短队列 | 订单、支付、通知等不能丢的业务消息 | 事件流、日志、CDC、大 fan-out、需要重放的场景 |

### 1.3 选型先问四个问题

| 问题 | 是 | 否 |
| --- | --- | --- |
| 消息丢了业务能不能接受？ | classic（单节点、低成本） | quorum / stream |
| 是否要求严格顺序？ | 单 classic 队列 / 单 quorum 队列 / 单 stream 分区 | 多队列并行即可 |
| 是否需要重放历史消息？ | stream | classic / quorum |
| 是否需要多个消费者各自独立消费全量？ | stream | classic / quorum |

再加两个约束：**是否需要逐条 ack、DLX、优先级、TTL**（要则 classic / quorum），**是否允许运维管理成员与分区**（stream 的副本和 super stream 分区需要显式管理）。

### 1.4 边界：不要把它们当同一把锤子

- classic 在 4.x **没有复制**。把它当高可用队列，是在赌节点不挂。
- quorum 不是「更快的 classic」。它用延迟换数据安全，低延迟场景可能比 classic 慢一个数量级。
- stream 不是「自动删除的队列」。消费不删除数据，磁盘由 retention 控制；把它当任务队列会积累大量已消费数据。
- 三者都受**单队列单核**的热点限制。RabbitMQ 官方明确说「A single queue is generally considered to be an anti-pattern」；高吞吐要靠多队列 / 多分区分摊，而不是把一个队列调大。

---

## 2. classic queue v2：单节点 FIFO 的存储与 paging

### 2.1 结论

classic queue 在 4.x 是**单节点、非复制的 FIFO 队列**。它的存储由两部分组成：**每队列一个磁盘索引**（记录消息位置、顺序、状态）和**消息存储**（小消息在 per-queue store，大消息在 vhost 共享 store）。索引只保留元数据，消息体按消费速率从磁盘加载；因此 classic 不再需要「lazy 模式」，默认行为已经接近 lazy。

### 2.2 存储结构：索引 + 消息存储

classic queue v2 的磁盘布局可以抽象成：

```text
<queue_dir>/
├── .queue_name                 # 队列名 stub
├── 0.qi                        # 索引段 0（32B/entry，默认 4096 entries/段）
├── 1.qi                        # 索引段 1
├── 0.qs                        # per-queue 消息 store 段（4.x）
├── 1.qs
└── ...

<vhost_msg_store>/
├── ... .rdq / .sqs             # vhost 共享消息 store（持久 / 瞬态各一套）
```

关键锚点（`deps/rabbit/src/rabbit_classic_queue_index_v2.erl`，main 分支）：

```erlang
-define(SEGMENT_EXTENSION, ".qi").
-define(MAGIC, 16#52435149).        %% "RCQI"
-define(VERSION, 2).
-define(HEADER_SIZE, 64).           %% bytes
-define(ENTRY_SIZE,  32).           %% bytes
```

也就是说：

- 索引段文件后缀 `.qi`，每条索引 **32 字节**，段内默认 **4096 条**（`classic_queue_index_v2_segment_entry_count` 的 `persistent_term` 默认值）；
- **落盘条目固定 32B**：Status（1B，0 = 无 / 已 ack，1 = 存在）+ Flags（1B，最低位 persistent）+ 1B 保留 + Location（17B：内存为全 0；共享 store 为 1B 类型 + 16B msg ID；per-queue store 为 1B 类型 + offset 8B + size 4B + 4B 保留）+ payload size（4B）+ expiry（8B）；**seq_id 由槽位推导、不落盘**，msg_id 只在共享 store 定位时出现，完整消息属性不落盘（内存 entry 才是 `{msg_id, seq_id, location, props, persistent}` / `ack` 的形态）。索引因此**不内联消息体**（v2 与 v1 的核心差异）；
- 消息体走 `rabbit_classic_queue_store_v2` 的 `.qs` 段（per-queue store），或 vhost 级共享 `rabbit_msg_store`；
- 4.4 起共享 store 的新文件使用 `.sqs` 格式，旧的 `.rdq` 仍可读但不会自动重写；**有 `.sqs` 文件的节点不能降级到 4.3 或更早**（升级前要留好回滚窗口）。

per-queue store 的内存账（官方文档 + `rabbit_classic_queue_store_v2.erl`）：

- 默认 cache 512 KB + write buffer 512 KB，合计约 **1 MB/队列**；
- 写盘时先清 cache，再把 write buffer 的内容移入 cache；两个大小联动；
- `classic_queue_store_v2_max_cache_size` 可调（源码默认 `512000`）。

文件句柄账：索引 v2 最多 4 个 fd，per-queue store 1 个（刷盘时可能 +1），合计理论上 6 个/队列，忙队列才会用满。排查「fd 耗尽」时别只看连接数：**队列数 × 3~6** 是另一条主线；官方明确说 v2 期望系统调大 `ulimit -n`。

### 2.3 内存与磁盘：paging 是怎么发生的

classic v2 的 paging 不是旧版那种「显式把整个队列刷到磁盘再切回内存」的开关，而是**按消费速率动态加载**：

1. 索引常驻（元数据），消息体在 per-queue / shared store 的段文件里；
2. 队列只把「预计下一秒内会被消费」的消息读进内存，官方口径是**最多 2048 条**，具体取决于消费速率；
3. 大于 embedding threshold（默认 **4096 字节**）的消息不会提前读进内存，直到要投递给消费者；
4. 消费变慢或内存告警时，队列减少预读，消息留在磁盘；消费恢复后再按速率加载。

这套行为由 `rabbit_classic_queue_index_v2:tune_read/2` 之类的预读调节支撑：读窗口跟着消费速率走，而不是把整个队列塞进内存。

**边界 / 代价**：

- 如果消费者 prefetch 很大、处理又慢，队列会反复「读进内存 → 内存告警 → 停止预读 → 消费后继续读」，表现为 paging 抖动：发布被 block、消费延迟周期性尖峰。
- classic 的「最多 2048 条在内存」不是硬上限承诺，而是行为描述；短队列、快消费者可能全部命中内存。
- 消息越大，paging 成本越高；大消息建议放对象存储，消息只带引用。

### 2.4 持久化消息与非持久化消息

classic 的持久化是**两层条件**：队列 `durable=true` 保证元数据重启后恢复，消息 `delivery_mode=2` 保证消息参与落盘与恢复，两者同时满足才是「重启后还在」（但仍只在这台机器上）。官方文档的精确说法是：**持久消息和瞬态消息通常都会写盘**，例外是队列 / 消息声明为 transient、消息小于 embedding threshold（默认 4096 字节）、队列很短（最多 2048 条在内存）。

因此不要把「非持久消息」理解成「绝不落盘」——它只是**不保证重启后恢复**。反过来说，持久消息也不是「每条都立即 fsync」：消息 store 会**批量攒几百毫秒再 fsync**，以减少 `fsync(2)` 次数；publisher confirm 在持久化完成后才返回。

### 2.5 lazy 语义如何由 v2 天然承接

RabbitMQ 4.4 的 lazy queues 页面写得很直接：

> RabbitMQ no longer supports the "lazy" mode. This page is provided for historical reference only. ... This setting is now ignored, although the current behaviour of classic queues is similar to what the lazy mode used to provide.

官方列出的当前行为：

- 消息一般会写盘，但**有延迟**：先短暂缓冲在内存，再批量刷盘；
- 只保留**少量消息**在内存中用于快速投递，数量取决于消费速度；
- 如果消息发布后立刻被消费并在写盘前 ack，则**不会再写盘**（已经交付并确认，没必要落盘）。

这就是「lazy 语义被 v2 默认行为吸收」的准确表述：不是 4.0 把 lazy 变成了另一个开关，而是 v2 的「索引常驻 + 按速率预读 + 批量写盘」让「低内存 + 低延迟」同时成立，lazy 模式失去存在意义。**面试时不要再说「4.x 用 lazy queue 解决内存问题」——lazy 模式已经不存在了。**

### 2.6 单节点可用性边界

classic 的可用性边界非常清楚：消费者崩溃只是未 ack 消息重投，队列仍可用；节点重启时 durable 队列 + persistent 消息恢复，transient 消息与非 durable 队列消失；节点磁盘损坏 / 整机宕机 / 机房故障时，因为**没有副本**，队列不可用到节点恢复为止。**所以 classic 的「持久化」只解决重启，不解决高可用。** 需要高可用必须换 quorum 或 stream；4.0 起镜像队列已移除，没有「classic + mirror」这条中间路线。

### 2.7 实践与追问

**追问：classic 会丢消息吗？**

会，至少有三类：

1. **非持久化**：队列非 durable 或消息非 persistent，节点重启就丢；
2. **节点 / 磁盘故障**：classic 没有副本，单机数据损坏无法恢复；
3. **确认前故障**：publisher confirm 还没返回，消息可能只在页缓存 / 网络缓冲区，节点掉电会丢；官方 confirms 文档明确说「A RabbitMQ node can lose persistent messages if it fails before said messages are written to disk」。

把这三类都堵住的办法不是调 classic 参数，而是换 quorum / stream，并配合 publisher confirms + 手动 ack + 业务幂等。细节见[可靠性与投递语义](reliability-and-delivery-semantics.md)。

**追问：classic v2 的消息索引为什么只存元数据？**

v1 会把小消息内联进索引，索引体积随消息体积膨胀，恢复时要重写大量数据；v2 把消息体外置到 store，索引固定 32B/条，段文件按 4096 条滚动，恢复和内存占用都更可控。代价是每条消息多一次「索引 → store」的间接寻址。

---

## 3. quorum queue：基于 Raft 的复制状态机

### 3.1 结论

quorum queue 是 RabbitMQ 4.x **推荐的数据安全队列**：每个队列是一个 Raft 复制状态机。集群节点数 ≥3 时默认 3 个成员（leader + 2 follower），成员数受集群节点数上限约束（2 节点集群只能 2 成员）；消息写入多数派（`N/2+1`）才提交，leader 故障自动选主。它保证「已确认的消息不因单节点故障丢失」，代价是更高的延迟、更大的磁盘写放大，以及成员管理的运维成本。

### 3.2 Raft / Ra 复制状态机

RabbitMQ 的 quorum queue 构建在 Erlang 的 **Ra** 库（`erlang/ra`）之上；RabbitMQ 侧的队列逻辑在 `deps/rabbit/src/rabbit_quorum_queue.erl`，Ra 的日志与 WAL 在 `ra_log` / `ra_log_wal` 模块。每个 quorum queue 是一个 Ra 集群：

- 一个 **leader**：处理 publish / ack / declare 等写操作；
- 零个或多个 **follower**：复制日志、参与选举、在 leader 失效时接管；
- 成员**不会共享同一个 RabbitMQ 节点**；
- 所有写操作先追加到 leader 的 Raft log / WAL，复制到多数派后才 apply 到状态机。

一次 publish 的提交流程：

```mermaid
sequenceDiagram
    participant P as Publisher
    participant L as Leader
    participant F1 as Follower 1
    participant F2 as Follower 2

    P->>L: basic.publish（persistent，publisher confirm 开启）
    L->>L: 追加到 Ra WAL 并 fsync
    L->>F1: AppendEntries
    L->>F2: AppendEntries（异步复制）
    F1-->>L: 本地追加 + fsync 成功
    Note over L: leader + F1 = 2/3 多数派 → commit
    L->>L: apply 到队列状态机（消息可被消费）
    L-->>P: basic.ack（publisher confirm）
    F2-->>L: 稍后追上（不阻塞 commit）
```

三个容易说错的点：

1. **confirm 的时机是「多数派接受」，不是「所有成员」**。3 副本挂 1 个仍可写；挂 2 个失去多数派，队列不可用。
2. **follower 不是「只读副本」**。它们参与投票、能被选为 leader，并各自持有完整日志。
3. **Raft 的 fsync 是写路径的一部分**。quorum 的吞吐对磁盘 fsync 延迟非常敏感，官方建议用尽可能快的磁盘。

### 3.3 成员与声明

声明一个 quorum queue：

```java
Map<String, Object> args = Map.of(
    "x-queue-type", "quorum",
    "x-quorum-initial-group-size", 3); // 默认就是 3
channel.queueDeclare("orders", true, false, false, args);
```

规则（官方 4.4 文档）：

| 项 | 说明 |
| --- | --- |
| 默认成员数（集群 ≥3 节点） | **3**（`quorum_queue.initial_cluster_size = 3`，旧键 `rabbit.quorum_cluster_size` 默认 3）；2 节点集群只能 2 成员 |
| 声明参数 | `x-quorum-initial-group-size`，必须 >0 且 ≤ 当前集群节点数 |
| 最小实用值 | 3（容忍 1 个节点故障）；建议奇数 |
| 节点要求 | 3 成员队列至少要有 **2 个节点在线**才能声明（成员不能同节点） |
| 必须 durable | quorum 队列必须 durable；非 durable 声明会失败 |
| 不能 exclusive | 排他队列没有意义，声明会失败 |
| 不支持服务端命名 | 必须由客户端显式指定队列名 |
| 成员管理 | `rabbitmq-queues add_member / delete_member / grow / shrink`；成员变更本身需要多数派在线 |
| 新节点 | 新加入集群的节点默认不承载任何 quorum 成员，需要显式添加或使用 CMR |
| leader 位置 | `queue-leader-locator`：`client-local`（默认）/ `balanced` |

**Continuous Membership Reconciliation（CMR）** 是 4.x 的自动化成员管理：通过 `target-group-size` 策略或 `x-quorum-target-group-size` 参数声明目标成员数，系统在节点增减时逐步收敛，而不是一次性重平衡。它适合节点经常伸缩的云环境，但仍要理解「成员变更需要多数派」这个前提。

### 3.4 消息在 leader 与 follower 的存储

每个 quorum 成员都维护一份完整日志与状态机：

| 组件 | 作用 | 默认值 / 说明 |
| --- | --- | --- |
| **WAL** | 最近的写操作；同节点所有 quorum queue 共享一个 WAL | `wal_max_size_bytes = 512 MiB`；`wal_max_entries = 500000` |
| **Raft log segments** | 持久化日志段，按大小 / 条数滚动 | `segment_max_size_bytes = 64 MB`；`segment_max_entries = 4096` |
| **Snapshot** | 状态机快照，用于压缩日志、加速恢复 | `snapshot_chunk_size = 1 MB` |

内存账：每个消息至少 **32 字节**索引（有 TTL / returned 更多），约 **1 MB / 3 万条**，与消息体大小无关；WAL 稳态最多约 512 MiB 内存，官方建议节点内存至少是有效 WAL 上限的 **3 倍**（高吞吐 4 倍）。

**log compaction** 回收磁盘：每次快照后 **minor compaction** 删除没有 live entry 的整段；后台 **major compaction** 把稀疏段里的存活 entry 复制到新段；4.3 起 Ra v3 跟踪 live raft index（未 ack、延迟重试等），修复了「一条未 ack 消息阻止整个日志截断」的旧问题。代价是 major compaction 仍有写放大，需要留足磁盘并保持合理 ack 超时。

> 与 Kafka 的 compact 不同：Kafka 的 compact 面向「同 key 保最新」的业务语义；quorum 的 compaction 只是删除已被状态机吸收的 Raft 日志。Kafka 的 segment / 索引见 [Kafka 日志存储与稀疏索引](../kafka/log-storage-and-index.md)。

### 3.5 投递与确认：publisher confirm + consumer ack

quorum 的可靠性是**两端确认**：发布端必须开 publisher confirms（confirm 只在消息复制到多数派后发出）；消费端必须手动 ack（未 ack 消息在消费者断开 / channel 关闭后重投）。限制：不支持 global QoS，只能用 per-consumer prefetch；不支持 `x-overflow: reject-publish-dlx`；`reject-publish` 不严格限长（可能超限若干条 in-flight 消息）；4.3 起支持 per-queue consumer timeout，超时优先取消消费者（AMQP 0.9.1 `basic.cancel`；AMQP 1.0 `released`），只有不支持 `consumer_cancel_notify` 的 0.9.1 客户端才关 channel 并报 `precondition_failed`，两种情况下消息都会回队重投。

### 3.6 delivery-limit 与死信策略

**delivery-limit 是 quorum 的毒丸保护**：

- **4.0 起默认 20**；超过后无 DLX 就丢弃，有 DLX 就死信；`x-delivery-limit` / 策略 `delivery-limit` 可调，`-1` 表示不限制（4.x 仍支持，但不推荐，仅用于兼容旧行为）；
- **4.3 起按 delivery-count 而非 acquired-count**：显式 `basic.nack(requeue=true)`、AMQP 1.0 `modify(delivery_failed=false)` 不增加计数，可以无限重试；只有 reject、`delivery_failed=true`、channel / session 关闭导致的未 ack 回队才计数；
- 兼容性坑：4.2 及更早，`basic.nack(requeue=true)` 也计数，升级 4.3 后重试逻辑可能从「20 次后死信」变成「无限重试」。

死信策略：`at-most-once`（默认，配置 DLX 即可，转发失败可能丢）与 `at-least-once`（源队列保留死信直到目标队列 confirm，内部消费者 prefetch 32；需要 `dead-letter-strategy=at-least-once` + `overflow=reject-publish` + DLX + `stream_queue` feature flag；4.x 新集群默认启用，只有从老集群升级时才需确认）。at-least-once 的代价：死信占用源队列 max-length，目标长期不可用会撑满源队列，目标可能收到重复消息。

### 3.7 优先级：4.3 的 32 级严格优先级

| 版本 | 行为 |
| --- | --- |
| 4.0~4.2 | 只映射到 normal / high 两个内部桶，按 2:1 投递，不是严格优先级 |
| 4.3+ | **严格优先级，32 级（0~31）**；无需 `x-max-priority`（该参数只对 classic 生效）；没有 priority 属性按 **4** 处理（classic 默认 0） |

每个优先级有独立计数，Management UI 可见；消息被 reject / nack / modify 退回后**不保留原优先级**，按退回顺序重新入队。代价是更多内部状态与内存，能靠多队列分流就不要滥用优先级。

### 3.8 4.1~4.4 的增强

| 版本 | quorum 增强 | 价值 |
| --- | --- | --- |
| 4.1 | 更低内存、更高消费投递速率、峰值并行度 | 长队列 / 高吞吐更可用 |
| 4.2 | 大规模集群渐进式 leader 转移；Ra 指标重构 | 降低 leader 迁移冲击 |
| 4.3 | 32 级严格优先级；delayed retry；unlimited returns；consumer timeout；Ra v3 log compaction；`quorum_queue.*` 参数显式化 | 功能与 classic 拉平 |
| 4.4 | **AZ-aware member placement**；**delayed messages**；**deferred messages** | 跨 AZ 高可用；延迟消息不依赖插件 |

**AZ-aware placement（4.4）**：节点用 `node_tags.az = az1` 声明 AZ，再以 `quorum_queue.member_placement_tag = az`（或 `member-placement-tag` 策略 / `x-member-placement-tag` 参数）开启。3 成员队列会在 3 个 AZ 各放一个，单 AZ 故障后仍有 2 个在线；开启后声明队列的客户端所在节点不一定是成员，`queue-leader-locator` 仍决定 leader。

**delayed / deferred（4.4）**：delayed 用 `x-opt-delivery-time`（Unix 毫秒）让消息立即入队、到期投递；deferred 让 AMQP 1.0 消费者用 `modified` outcome 设置 `x-opt-deferral-token`（≤256 字节）+ `x-opt-delivery-time`，之后用 token 显式取回。两者都参与队列长度限制，deferred 在连接恢复后要重新 claim。

### 3.9 边界与追问

quorum 的硬边界：多数派丢失即不可用（3 成员挂 2 个，没有降级单机的选项）；延迟高于 classic（Raft 往返 + fsync）；磁盘 IO 重（全量落盘 + 多副本 + WAL + compaction，消息越大越慢）；成员越多越慢（3 成员是吞吐与容错的平衡）；官方建议超过 ~5000 个 quorum queue 时重新审视拓扑；不能 exclusive / 非 durable / 服务端命名；从镜像队列迁移需要 blue-green。集群层面的流控、分区与高可用见 [流控、集群与高可用](flow-control-cluster-and-ha.md)。

**追问：为什么至少 3 个成员？** Raft 多数派是 `N/2+1`：1 个无容错，2 个挂 1 个就失去多数派（容错 0），3 个容忍 1 个故障，是「有容错」的最小配置；偶数不增加容错只增加复制成本。**confirm 是多数派还是所有副本？** 多数派（3 副本中的 2 个），且 confirm 前多数派已把日志 fsync 到磁盘；因此普通掉电 / 重启不会丢已 confirm 消息，只有多数派副本永久损坏或磁盘丢失才可能丢，这是 Raft 的边界。

---

## 4. stream：append-only 日志与 offset 消费

### 4.1 结论

stream 是 RabbitMQ 里的**持久化、可复制、append-only 日志**：消息按 offset 追加，消费不删除数据，多个消费者各自持有位点，按 retention（时间 / 大小）整段淘汰。它适合大 fan-out、重放、大积压和高吞吐；不适合需要 TTL、DLX、优先级、逐条删除的任务队列。

### 4.2 offset / segment / chunk 结构

```mermaid
flowchart LR
    subgraph ST["stream：逻辑上一条连续日志"]
        direction LR
        S0["segment 0<br/>offset 0 ~ 999<br/>index + chunks"]
        S1["segment 1<br/>offset 1000 ~ 1999<br/>index + chunks"]
        S2["segment 2（active）<br/>offset 2000 ~ ...<br/>只追加"]
        S0 --> S1 --> S2
    end

    subgraph CH["segment 内：chunk 是读写单位"]
        K0["chunk header<br/>Bloom filter"]
        K1["messages<br/>offset 1000, 1001, ..."]
        K0 --> K1
    end

    CA["consumer A<br/>offset=1200"] --> S1
    CB["consumer B<br/>offset=1750"] --> S1
    RT["retention：max-age / max-length-bytes<br/>从最老 segment 整段删除"] -.-> S0
```

结构要点（官方 4.4 文档 + 源码）：

- stream 由多个**固定大小的 segment 文件**组成，默认 `x-stream-max-segment-size-bytes = 500000000`（约 500 MB）；
- 每个 segment 有一个**索引文件**，记录 offset / timestamp → segment 内物理位置；
- segment 内按 **chunk** 组织，chunk 是存储与传输单位，包含若干条到几千条消息；
- 消息 offset **单调递增**，由 broker 在追加时分配；
- 消费不删除消息，只推进消费者自己的 offset；retention 从**最老的 segment** 整段删除，且**至少保留一个 segment**（只要它还有消息）。

### 4.3 消费模型：非破坏性读取与独立位点

stream 的消费入口是 `x-stream-offset` 消费者参数：

| 值 | 含义 |
| --- | --- |
| `first` | 从当前最早可用消息开始 |
| `last` | 从最后一个 chunk 开始 |
| `next`（或不指定） | 从消费者启动后新写入的消息开始 |
| 数字 offset | 从指定 offset 开始；不存在时**钳到最早 / 最晚**（AMQP 0.9.1 语义） |
| 时间戳 | 按消息到达时间；AMQP 0.9.1 精度为秒，且从 chunk 边界开始 |
| 时间区间 | 相对当前时间的区间，语法同 `x-max-age` |

消费规则：**必须设置 per-consumer QoS prefetch**（ack 是推进 offset 的信用机制）；**不支持 global QoS**；每个消费者独立维护 offset，一个消费者消费不影响另一个；AMQP 0.9.1 可以把 stream 当普通队列用，但必须使用 consumer acknowledgements；原生 stream 协议性能最好，AMQP 0.9.1 需要转换成 AMQP 1.0 存储格式，功能与吞吐都有限制。

4.4 起还可以在声明时用 `x-stream-initial-offset` 让 stream 从非 0 offset 开始（用于迁入其他系统时保持 offset 连续）。该值在创建时固定，没有对应 policy；stream 为空时 `first` / `next` 都解析到它；重复声明时给不同的值会被拒绝。

### 4.4 retention：按大小 / 时间整段淘汰

stream 没有 TTL，也没有 per-message 删除；它用 retention 控制磁盘：

| 参数 | 含义 | 默认 |
| --- | --- | --- |
| `x-max-age` / `max-age` | 保留时长，单位 `Y M D h m s`（如 `7D`） | 不设置 |
| `x-max-length-bytes` / `max-length-bytes` | 保留总字节数 | 不设置 |
| `x-stream-max-segment-size-bytes` | 单 segment 大小 | 500000000（约 500 MB） |
| `x-stream-filter-size-bytes` | 每 chunk Bloom filter 大小 | 16 字节（范围 16~255） |

规则：retention 按 **segment** 评估，不能删 segment 内单条消息；两个参数可组合，谁先触发按谁删；policy 优先于队列参数，但段大小 / filter 大小只在**声明时**生效；**至少保留一个 segment**。

### 4.5 super streams 与 single active consumer

**super stream（分区流，3.11+）**：一个逻辑 stream 由多个普通 stream（分区）组成，用 direct exchange + binding 组织；客户端看到一个逻辑流，实际存储和流量分摊到多个节点；`rabbitmq-streams add_super_stream invoices --partitions 3` 创建。它适合单 stream 吞吐 / 磁盘 / 连接数到达上限时横向扩展，官方明确说**不应是默认方案**。

**single active consumer（SAC，3.11+）**：多个消费者用相同 name + `x-single-active-consumer=true` 订阅同一个 stream，只有一个是 active，其余 idle；active 停止 / 崩溃后组内另一个接管。它保证单 stream / 单分区内「同一时刻只有一个消费者处理」，super stream + SAC 是「分区内有序 + 消费连续性」的组合。

### 4.6 过滤：Bloom + AMQP filter expressions

| 阶段 | 机制 | 粒度 | 版本 |
| --- | --- | --- | --- |
| 1 | **Bloom filter**（chunk header） | chunk 级：不匹配则整块跳过，不读磁盘 | 3.13 起 |
| 2 | **AMQP property filter expressions** | 消息级：按 properties / application-properties 匹配 | **4.1** |
| 3 | **SQL filter expressions** | 消息级：SQL WHERE 子集，支持比较、逻辑、算术、`LIKE`、`IN`、`IS NULL`、`UTC()` | **4.2** |
| 客户端 | 客户端过滤 | 消息级：最灵活但最贵 | 任意 |

关键点：发布者给每条消息设置 filter value，broker 在写 chunk 前收进 Bloom filter；消费者 attach 时提供 filter values，不命中就跳过整个 chunk；Bloom 有假阳性、无假阴性，假阳性由 stage 2 / 3 或客户端再过滤；**AMQP filter expressions 只支持 AMQP 1.0**，property 与 SQL 互斥；SQL 是 per-message 的，纯 SQL 吞吐比 Bloom + SQL 低一个数量级；不支持过滤的协议只能消费全量再客户端筛。

### 4.7 与 Kafka 的对比

| 维度 | RabbitMQ stream | Kafka |
| --- | --- | --- |
| 定位 | 通用消息代理里的一种「日志型数据结构」 | 日志 / 事件流平台，整个系统围绕日志构建 |
| 存储单位 | stream → segment（默认 ~500 MB）→ chunk | partition → segment（默认 1 GB）→ RecordBatch |
| 复制 | stream 副本（Osiris 复制，quorum 写），每个成员节点一个副本 | partition 副本 + ISR，leader / follower |
| 消费位点 | 每个消费者独立 offset；原生协议可由 broker 保存 | 消费组 offset 提交到 `__consumer_offsets` |
| 消费组 | 没有 Kafka 式 broker 侧消费组协调；super stream 分区 + SAC | 一等公民：rebalance、分区分配、静态成员、KIP-848 |
| 顺序 | 单 stream / 单分区内有序 | 单 partition 内有序 |
| 保留 | `max-age` / `max-length-bytes`，整段删除 | `retention.ms` / `retention.bytes`；可 compact |
| 压缩 | 不支持 compact | compact（同 key 保最新） |
| 服务端过滤 | **支持**：Bloom + property / SQL filter | 不支持（KAFKA-6020 长期未落地） |
| 事务 / exactly-once | 不支持 Kafka 式事务 | 幂等 + 事务 + EOS |
| 生态 | AMQP 0.9.1 / AMQP 1.0 / stream 协议 / 管理 UI | Connect / Streams / MirrorMaker / 大数据生态 |
| 运维 | 通用 broker 的一部分，队列 / 流统一管理 | 专用集群，分区 / 副本 / controller 独立运维 |

**一句话**：stream 是「RabbitMQ 长出的一块日志能力」，强在协议通用、路由灵活、服务端过滤；Kafka 是「日志原生的平台」，强在分区消费组、事务、生态与超大规模。需要复杂路由、AMQP 多语言、低延迟任务队列时选 RabbitMQ；需要多下游重放、流处理、超大规模事件管道时选 Kafka。

### 4.8 边界与代价

| 边界 | 说明 |
| --- | --- |
| 没有 TTL / DLX / 优先级 | 这些是队列语义，stream 只做 retention |
| 不 fsync | 官方明确：stream 依赖 OS page cache，不主动 fsync；节点非正常关机可能丢该节点数据；要更强安全用 quorum |
| 不响应内存告警 | stream 本身几乎不占内存，内存告警不会让它「paging」；但也意味着它不会因为内存压力被保护 |
| 位点会过期 | retention 删除旧 segment 后，落后太多的消费者位点可能落在已删除区间；AMQP 0.9.1 会钳到可用区间（可能静默跳到新头部），应用要监控位点与最早 offset 的差距 |
| 成员 / 分区要手工管理 | 新节点不会自动承载 stream 副本，需 `rabbitmq-streams add_replica`；super stream 分区数也要规划 |
| 不支持 compact | 不能做「同 key 保最新」的状态重建；需要 KV 语义用 quorum / 外部存储 |

### 4.9 实践与追问

**追问：stream 能当普通队列用吗？**

能，但有条件：必须用 consumer acknowledgements、必须设置 prefetch、必须接受「消费不删除、靠 retention 清理」。如果业务需要「消费完即删除、失败进 DLX、按优先级投递」，用 quorum / classic 更合适。

**追问：stream 的 offset 存在哪？**

每个消费者自己的位点。原生 stream 协议可以把位点提交给 broker 保存（store offset），AMQP 0.9.1 消费则把位点与 consumer / channel 绑定；无论哪种，broker 都不会像 Kafka 消费组那样为「一组消费者」做统一的分区分配与 rebalance。需要多实例分摊时，用 super stream + 分区订阅 / SAC。

---

## 5. 消息存储与持久化：三层 durable 与 fsync 时机

### 5.1 结论

RabbitMQ 的「持久化」不是单一开关，而是 **exchange durable + queue durable + message persistent** 三层同时满足；再叠加 publisher confirms 才能知道「broker 何时真正接受」。三种队列的「接受」含义不同：classic 在 **durable queue + persistent message** 时是「落盘（批量 fsync）」，transient 消息、嵌入索引的小消息或短队列可能只确认内存态；quorum 是「多数派复制并持久化」；stream 是「追加并复制到多数派副本（不保证 fsync）」。

### 5.2 三层 durable

| 层 | 设置 | 不设置的后果 |
| --- | --- | --- |
| Exchange | `durable=true` | 节点重启后 exchange 消失，绑定丢失 |
| Queue | `durable=true` | 队列本身重启后消失，消息一起丢 |
| Message | `delivery_mode=2`（persistent，classic） | 消息不参与恢复；durable 队列重启后消息也没了 |

补充：

- 绑定（binding）的持久性跟随 exchange / queue；两者都 durable，绑定才可靠恢复；
- quorum queue **强制 durable**，消息**无论 delivery_mode 都持久化**；
- stream **强制 durable**，消息**永远持久化**（受 retention 约束）；
- classic 的 transient 队列 / 消息在节点重启时丢弃；4.3 起「非持久且非排他」的 classic 队列默认被禁用（`deprecated_features.permit.transient_nonexcl_queues = true` 才能重新开启）。

### 5.3 delivery_mode=2 与 fsync 时机

| 队列类型 | publisher confirm 的触发点 | 是否 fsync | 掉电风险 |
| --- | --- | --- | --- |
| classic + durable + persistent | 消息写入 message store 并完成持久化（批量 fsync，通常几百毫秒一批） | 是，批量 | confirm 前掉电可能丢；confirm 后单机掉电一般已落盘，但磁盘损坏仍丢 |
| quorum | 多数派成员接受并持久化（Raft log / WAL fsync） | 是，每个成员各自 fsync | 多数派副本永久损坏 / 磁盘丢失才可能丢；普通掉电重启不丢已 confirm 消息 |
| stream | 追加并复制到多数派 stream 副本后 confirm | **否**，依赖 OS page cache | 节点非正常关机可能丢该节点数据；官方建议强安全场景用 quorum |

官方 confirms 文档的原文很关键：

> For persistent messages routed to durable queues, this means persisting to disk. For quorum queues, this means that a quorum replicas have accepted and confirmed the message to the elected leader.
>
> The RabbitMQ message store persists messages to disk in batches after an interval (a few hundred milliseconds) to minimise the number of fsync(2) calls, or when a queue is idle.

这解释了两个常见误解：

1. **「publisher confirm 返回 = 绝对不丢」是错的**：classic 的 confirm 只代表「这台节点已持久化」，不代表有副本；stream 的 confirm 不代表 fsync；quorum 的 confirm 虽已 fsync 到多数派，但多数派磁盘永久损坏仍可能丢。
2. **「持久化 = 每条 fsync」也是错的**：classic 批量 fsync，吞吐换的是「confirm 前窗口」；quorum 用 Raft 批量 + 多副本，单条 fsync 不是唯一手段。

### 5.4 持久化对吞吐的影响

| 因素 | 影响 |
| --- | --- |
| 消息大小 | 越大越慢；quorum / stream 的顺序写优势会被大消息稀释 |
| fsync 频率 | classic 批量 fsync 已优化；quorum 每个 Raft 批次都要 fsync，磁盘延迟直接决定吞吐 |
| 副本数 | quorum 成员越多，复制工作量越大；3 副本是常见平衡点 |
| 批量 | publisher 批量发布 + 异步等待 confirm 能显著提升吞吐；逐条同步 confirm 会把 RTT 算进每条消息 |
| ack 模式 | 自动 ack 吞吐高但可能丢；手动 ack + prefetch 是可靠性与吞吐的平衡 |

### 5.5 内存告警下的 paging

RabbitMQ 用内存高水位（`vm_memory_high_watermark.relative`，默认 **0.6**，即 60% 可用内存）触发内存告警：告警期间**阻塞所有发布连接**（不是只阻塞某个队列）；classic 减少预读、把消息留在磁盘，表现为 paging；quorum 消息体本来就不常驻内存，只有 32B/条左右的索引，内存告警主要影响新消息接收；stream 几乎不占内存，官方明确说它**不响应内存告警**。内存告警是**集群级**的——一个节点触发，所有节点都 block 发布，所以要查全局的队列 / 连接 / 消息体分布，不能只扩容那个节点。

### 5.6 磁盘告警下的 block

`disk_free_limit` 默认 **50 MB**（数据库分区可用空间），低于阈值触发磁盘告警：所有发布连接被阻塞直到空间恢复，告警是集群级的，消费不受影响（可以继续消费释放空间）；如果磁盘彻底写满，写操作失败，严重时节点终止。工程建议：磁盘水位 75% 告警、85% 干预；quorum 的 compaction、stream 的 segment 滚动、classic 的 store 刷盘都会造成短时空间峰值，容量要留余量。

---

## 6. 队列属性与行为：长度、TTL、DLX、优先级与声明

### 6.1 durable / exclusive / auto-delete

| 属性 | 含义 | 适用 |
| --- | --- | --- |
| `durable=true` | 队列元数据持久化，重启后恢复 | 绝大多数业务队列 |
| `exclusive=true` | 只允许声明它的连接使用；连接关闭即删除 | 临时回复队列、RPC 回调；**只能是 classic** |
| `auto-delete=true` | 最后一个消费者取消后删除 | 临时订阅；注意「从未有过消费者」不会触发删除 |
| 三者组合 | durable + exclusive 逻辑上矛盾；quorum / stream 不支持 exclusive | 按队列类型校验 |

补充：临时队列推荐「服务端命名 + exclusive」，避免客户端重连时「删除 / 重新声明」的竞态；很多客户端有 5 秒的重连延迟，固定名字的临时队列容易撞上旧队列。

### 6.2 长度限制与 overflow

| 参数 | 作用 | classic | quorum | stream |
| --- | --- | --- | --- | --- |
| `x-max-length` / `x-max-length-bytes` | 最大条数 / 字节数（ready 消息） | 支持 | 支持 | 不支持，用 retention |
| `x-overflow=drop-head` / `reject-publish` | 超限丢最老 / 拒收新消息 | 支持 | 支持（可能超限若干条） | 不适用 |
| `x-overflow=reject-publish-dlx` | 超限的新消息直接死信 | 支持 | **不支持** | 不适用 |

注意：队列长度统计的是 **ready for delivery** 的消息，未 ack 的 unacked 消息通常不计入；「max-length=1000」不代表内存里只有 1000 条。

### 6.3 TTL、DLX 与队列过期

| 能力 | 参数 | 说明 |
| --- | --- | --- |
| 消息 TTL | `x-message-ttl`（队列级）/ 发布时 `expiration`（单条） | 过期消息从队列头开始清理；quorum 每条多约 16B 内存 |
| 队列 TTL | `x-expires` | 指定时间无消费者 / 无操作则删除；quorum 的 lease 不因重复声明续期 |
| 死信交换 | `x-dead-letter-exchange` / `x-dead-letter-routing-key` | reject、TTL 过期、超长、quorum delivery-limit 超限时转发 |
| 死信策略 | `dead-letter-strategy=at-most-once / at-least-once` | at-least-once 是 quorum 专属；classic 只支持 at-most-once |

DLX 的边界：转发不是事务性的，目标 exchange 不存在或路由不到队列时可能丢（at-most-once）；quorum 的 at-least-once 要求 `overflow=reject-publish` 且占用源队列容量；stream **没有 DLX**。完整组合与延迟队列见 [TTL、DLX、延迟与优先级](ttl-dlx-delay-and-priority.md)。

### 6.4 single active consumer

`x-single-active-consumer=true`：同一队列 / stream 上多个消费者只有一个 active，其余 idle；active 取消 / 崩溃后另一个接管。它保证单队列内「同一时刻只有一个消费者处理」，用于顺序与主备模式；classic / quorum / stream 都支持，stream 的 SAC 常与 super stream 分区配合。**SAC 不提高吞吐，反而限制并行度**，它解决的是顺序与消费连续性，不是扩容。

### 6.5 优先级

| 维度 | classic | quorum |
| --- | --- | --- |
| 开启方式 | `x-max-priority`（声明时，建议个位数；实践常用 2~4 级） | 4.3 起始终开启 0~31，无需参数 |
| 默认 / 严格性 | 默认 0；严格 | 默认 4；4.3 起严格，4.0~4.2 只有 normal / high 两桶（2:1） |
| 代价 / 退回 | 每级一个 Erlang 进程；退回消息按实现 | 每级独立计数；退回消息不保留原优先级 |

### 6.6 声明方式与不可变性

声明队列类型用 `x-queue-type`：

| 值 | 队列类型 |
| --- | --- |
| `classic`（默认） | classic queue |
| `quorum` | quorum queue |
| `stream` | stream |

不可变规则（官方文档）：

- `x-queue-type` **必须在声明时指定，不能通过 policy 设置或修改**；
- 队列声明后**不能改类型**；要换类型只能删除重建 / 迁移；
- `x-max-priority` 也必须在声明时指定，之后不能改；
- 重复声明时，durable / exclusive / auto-delete / arguments 任一不一致，会抛 **channel-level 406 `PRECONDITION_FAILED`**；
- 例外：`quorum_queue.property_equivalence.relaxed_checks_on_redeclaration = true` 可以放宽 `x-queue-type` 的等价性检查，适合「历史代码显式写 classic、但实际想用默认类型」的迁移期；
- **默认队列类型（DQT）** 可以按 vhost 配置：`rabbitmqctl add_vhost qa1 --default-queue-type quorum`。不配时默认 classic。DQT 只影响「没有显式 `x-queue-type`」的声明，不会改变已有队列。

### 6.7 Java 客户端 5.x 声明三类队列（可运行）

依赖（Maven）：

```xml
<dependency>
  <groupId>com.rabbitmq</groupId>
  <artifactId>amqp-client</artifactId>
  <version>5.25.0</version>
</dependency>
```

代码：

```java
import com.rabbitmq.client.*;
import java.util.Map;

public class DeclareThreeQueueTypes {
    public static void main(String[] args) throws Exception {
        ConnectionFactory f = new ConnectionFactory();
        f.setHost("localhost");
        try (Connection conn = f.newConnection(); Channel ch = conn.createChannel()) {
            // classic：单节点 FIFO；长度 / TTL / DLX / 优先级
            ch.exchangeDeclare("dlx", BuiltinExchangeType.DIRECT, true);
            ch.queueDeclare("dlx.q", true, false, false, null);
            ch.queueBind("dlx.q", "dlx", "dead");
            ch.queueDeclare("demo.classic", true, false, false, Map.<String, Object>of(
                "x-queue-type", "classic",
                "x-max-length", 100_000,
                "x-overflow", "reject-publish",
                "x-message-ttl", 60_000,
                "x-dead-letter-exchange", "dlx",
                "x-max-priority", 10));

            // quorum：Raft 复制，默认 3 成员；delivery-limit 默认 20
            ch.queueDeclare("demo.quorum", true, false, false, Map.<String, Object>of(
                "x-queue-type", "quorum",
                "x-quorum-initial-group-size", 3,
                "x-delivery-limit", 20));

            // stream：append-only 日志，必须 durable=true、exclusive=false
            ch.queueDeclare("demo.stream", true, false, false, Map.<String, Object>of(
                "x-queue-type", "stream",
                "x-max-age", "7D",
                "x-stream-max-segment-size-bytes", 500_000_000L,
                "x-stream-filter-size-bytes", 16));

            // 消费 stream：必须 prefetch + 手动 ack；offset 从最早开始
            ch.basicQos(100);
            ch.basicConsume("demo.stream", false, Map.<String, Object>of("x-stream-offset", "first"),
                (tag, msg) -> {
                    System.out.println("offset=" + msg.getEnvelope().getDeliveryTag());
                    ch.basicAck(msg.getEnvelope().getDeliveryTag(), false);
                }, tag -> { });
        }
    }
}
```

要点：

- quorum / stream 必须 `durable=true, exclusive=false, autoDelete=false`；
- quorum 的 `x-max-priority` 会被忽略；要用 4.3 的 32 级优先级，直接设置消息 priority 属性；
- stream 的 `x-stream-offset` 是**消费者参数**，不是队列参数；
- stream 的 `basicConsume` 必须 `autoAck=false` + prefetch，否则 offset 无法推进或直接报错。

---

## 7. 容量与选型：单队列上限、写放大与决策表

### 7.1 单队列吞吐上限

RabbitMQ 官方对「单队列」有两条硬约束：

1. **一个队列副本的热路径只用一个 CPU 核**；
2. 「A single queue is generally considered to be an anti-pattern」。

含义：

- 单 classic 队列的吞吐上限大约是「单核能处理的入队 / 出队 / 索引操作」；
- quorum 还要加上 Raft 复制、fsync、状态机 apply，单队列上限更低；
- stream 单分区也有单核上限，但可以用 super stream 分区横向扩展；
- **提高吞吐的正确方向是拆分队列 / 分区**（按业务 key、租户、地域），而不是无限调大 prefetch 或批量。

### 7.2 队列数量与内存

| 队列类型 | 每队列固定开销 | 每消息开销 |
| --- | --- | --- |
| classic | per-queue store 约 1 MB cache + 索引 / 进程开销 | 索引 32B/条 + 消息体 |
| quorum | 进程 + 32B/条内存索引 + WAL 共享 | 至少 32B/条（TTL / returned 更多） |
| stream | 极小（几乎不占内存） | 不常驻内存 |

粗算：

- 10,000 个 classic 队列，光 store cache 就是约 10 GB；
- 100 万个 quorum 消息，索引约 32 MB；1 亿条就是约 3.2 GB；
- stream 的瓶颈在磁盘和网络，不在内存。

### 7.3 quorum 的写放大与网络开销

一次 quorum publish 的实际工作量：

1. leader 写 WAL（fsync）；
2. 复制到 N-1 个 follower（每个 follower 写 WAL + fsync）；
3. 多数派确认后 apply 状态机；
4. 后续 compaction 读取 / 重写存活 entry；
5. ack 后回收，未 ack 消息在 compaction 时被复制。

因此：

- 3 副本的磁盘写入量约为单副本的 3 倍（不含 compaction）；
- 网络带宽随成员数线性上升；
- 消息越大、成员越多，吞吐下降越明显；
- 延迟对磁盘 fsync 延迟敏感，云盘 IOPS / 抖动会直接反映到 publish 延迟。

### 7.4 stream 的磁盘占用与保留策略

容量公式（粗略）：

```text
磁盘占用 ≈ 峰值写入速率 × 保留时长 × 副本数
         （同时受 max-length-bytes 上限约束）
```

例子：10 MB/s 写入、保留 7 天、3 副本：

```text
10 MB/s × 86400 s × 7 × 3 ≈ 18.1 TB
```

这不是让你真的留 18.1 TB，而是说明：

- stream 的容量规划必须同时看**写入速率**和**保留时长**；
- 保留策略要按业务重放窗口设置，不要「先设 30 天再说」；
- segment 大小影响删除粒度：500 MB 段意味着「过期数据最多多留一个段」；
- 副本数增加会线性放大磁盘。

### 7.5 选型决策表

| 需求 | 首选 | 备选 / 说明 |
| --- | --- | --- |
| 低延迟任务队列、RPC 回复、临时队列 | classic | 单节点，接受节点故障不可用 |
| 业务消息不能丢、要自动故障转移 | quorum | 3 副本，接受更高延迟 |
| 大 fan-out、多下游各自消费全量 | stream | 每个消费者独立 offset |
| 需要重放历史 / 时间旅行 | stream | retention 内可 seek |
| 消费后即删除、失败进 DLX | quorum / classic | stream 不支持 DLX |
| 优先级、TTL、延迟重试 | quorum（4.3+）/ classic | stream 不支持 |
| 超大积压（5M+ 消息） | stream | 官方明确 quorum 在 5M+ 时建议 stream |
| 需要服务端按属性过滤 | stream（4.1 / 4.2） | Kafka 不支持 |
| 临时 / 排他 / 服务端命名 | classic | quorum / stream 不支持 |
| 跨 AZ 高可用 | quorum + AZ-aware placement（4.4） | 需要节点打 AZ tag |
| 超大规模事件管道、流处理生态 | Kafka | 见 [Kafka 日志存储](../kafka/log-storage-and-index.md) |

### 7.6 迁移路径（一句话版）

镜像队列（3.13）→ quorum 走 blue-green；classic v1 → v2 由 4.0 启动时自动迁移（大队列迁移期不可用，提前在 3.13 做）；classic → quorum 新建队列 + 双写 + 切消费者；换到 stream 只在该业务确实需要重放 / 多消费者 / 大积压时，且要接受丢失 TTL / DLX / 优先级语义。

---

## 8. 边界与排查：多数派丢失、位点过期与声明冲突

### 8.1 六类故障速查

| 故障 | 现象 | 原因 | 处理 |
| --- | --- | --- | --- |
| **quorum 多数派丢失** | 队列无法 publish / consume，成员 offline | 3 成员挂 2 个、网络分区、成员被永久移除但未 shrink | 先恢复节点 / 网络；永久损坏用 `rabbitmq-queues shrink` / `forget_cluster_node`（必须多数派在线时做）；不要删队列「修复」 |
| **leader 迁移** | publish 延迟短时上升，管理 UI leader 变化 | leader 宕机 / 重启、`rebalance`、4.2 渐进式转移、4.4 Tanzu 自动迁移 | Raft 选主通常秒级；频繁迁移查节点资源 / 网络 / 磁盘；`rebalance quorum` 只换 leader，不改成员 |
| **stream 位点过期** | offset 越界，或「消费着跳到新消息」 | 消费者落后超过 retention，旧 segment 已删；AMQP 0.9.1 会把越界 offset 钳到最早 / 最晚 | 监控消费者 offset 与 stream first offset 的差值；retention 覆盖最长故障恢复时间；越界后由应用决定重放 / 跳过 |
| **classic paging 抖动** | publish 周期性 block、消费延迟尖峰、磁盘读 IO 高 | prefetch 过大 + 消费慢 + 消息大 + 队列长，反复读进内存触发内存告警 | 降 prefetch、加消费者、拆队列、大消息外置；不能丢且要高可用就直接换 quorum |
| **PRECONDITION_FAILED（406）** | 重复声明时报 inequivalent arg | 类型 / durable / exclusive / auto-delete / arguments 不一致；代码显式 classic 与 DQT 冲突 | `rabbitmqctl list_queues name type durable auto_delete arguments` 对齐；迁移期可开 relaxed checks；换类型只能新建 + 迁移 |
| **优先级不生效** | 设了 10 级但只有两档效果 | 4.0~4.2 quorum 只有 normal / high 两桶；`x-max-priority` 对 quorum 无效 | 升 4.3+ 用 32 级；退回消息不保留优先级是设计行为 |

### 8.2 两条通用排查原则

1. **先分清「队列不可用」和「消息丢了」**：quorum 多数派丢失是可用性问题，恢复多数派后消息仍在（副本数据未永久损坏时）；若多数派磁盘永久丢失，才可能丢已 confirm 数据。classic 节点故障是数据问题，没有副本可恢复。
2. **看队列类型再选工具**：quorum 用 `rabbitmq-queues quorum_status` / Ra 指标；stream 用 stream 的 offset / segment 指标；classic 看内存高水位、paging、fd。不要拿一套 Kafka 的 lag 思路套所有队列。

---

## 9. 高频追问集（15 问）

**Q1：quorum queue 和 classic 镜像队列有什么区别？**

镜像队列是「leader + 多个 mirror，所有 mirror 都执行相同操作」的主从复制，基于 classic 队列，故障切换需要重新同步，且在网络分区下容易脑裂 / 丢消息；quorum 是基于 Raft 的复制状态机，多数派提交、自动选主、日志复制有明确的一致性保证。4.0 起镜像队列已移除，quorum 是唯一推荐的复制队列。

**Q2：为什么 RabbitMQ 要移除镜像队列？**

镜像队列的实现是「所有 mirror 同步执行」，没有真正的一致性协议：网络分区时可能出现两个 master，故障切换可能丢已确认消息；重新同步期间性能差；成员变更 / 恢复逻辑复杂。Raft 用 term / log index / 多数派提供了更严格的安全性，代码路径也更统一。官方的迁移路径是 blue-green 到 quorum。

**Q3：stream 和 Kafka 的区别？**

stream 是 RabbitMQ 内的日志型数据结构，强在 AMQP 多协议、路由灵活、服务端过滤（Bloom + SQL）、与队列统一运维；Kafka 是日志原生平台，强在消费组 / 分区再平衡、事务与 EOS、Connect / Streams 生态、超大规模。stream 没有 compact、没有 Kafka 式事务；Kafka 没有 broker 侧过滤。选型看「你要的是通用消息代理里的重放能力，还是日志原生的流平台」。

**Q4：classic 会丢消息吗？**

会。非持久化消息 / 非 durable 队列重启就丢；节点或磁盘故障没有副本；publisher confirm 前掉电可能丢。classic 的持久化只保证「同一节点重启后还在」，不保证高可用。要防丢用 quorum + publisher confirms + 手动 ack + 业务幂等。

**Q5：quorum 的优先级怎么实现？**

4.3 起是 32 级严格优先级（0~31），高优先级先投递；无需 `x-max-priority`，该参数只对 classic 生效；没有 priority 属性的消息按 4 处理。4.0~4.2 只有 normal / high 两个桶，按 2:1 投递。退回消息不保留原优先级。

**Q6：队列类型能改吗？**

不能。`x-queue-type` 必须在声明时指定，不能通过 policy 修改；重复声明类型不一致会 406 PRECONDITION_FAILED。要换类型只能新建队列 + 迁移 + 删除旧队列，或用 vhost 默认队列类型（DQT）统一新队列的默认值。

**Q7：quorum 为什么默认 3 个成员？**

3 是「有容错」的最小奇数：容忍 1 个节点故障；2 个成员挂 1 个就失去多数派，4 / 6 个成员不增加容错只增加成本。成员不能共享节点，3 成员队列至少要有 2 个节点在线才能声明。

**Q8：quorum 的 delivery-limit 是什么？**

毒丸保护：消息投递次数超过限制后丢弃或死信，4.0 起默认 20。4.3 起按 delivery-count 计算，显式 nack requeue 不计数，所以可以无限重试；只有真正的失败重投才计数。可用 `x-delivery-limit=-1` 关闭限制（不推荐）。

**Q9：stream 的消费位点存在哪？**

每个消费者独立维护；原生 stream 协议可以把位点提交给 broker 保存，AMQP 0.9.1 消费则与 consumer / channel 绑定。broker 不会像 Kafka 消费组那样做统一的分区分配与 rebalance；多实例分摊用 super stream + 分区订阅 / SAC。

**Q10：stream 能当队列用吗？**

能，但必须用 consumer acknowledgements + prefetch，并接受「消费不删除、靠 retention 清理」。需要 TTL / DLX / 优先级 / 逐条删除时不要用 stream。

**Q11：classic 在 4.x 还有存在价值吗？**

有。它是延迟最低、成本最低的单节点队列，适合临时队列、RPC 回复、低延迟任务、大量短队列；只要业务接受「节点故障时队列不可用」，classic 是合理选择。它不是高可用队列，不要拿它和 quorum 比可靠性。

**Q12：内存告警时三种队列分别怎样？**

classic 减少预读、paging，发布被 block；quorum 消息体本来就不常驻内存，只有索引，仍会被 block 发布；stream 几乎不占内存，不响应内存告警，但也不受 paging 保护。内存告警是集群级的，一个节点触发所有节点 block。

**Q13：怎么选队列类型？**

先问四个问题：能不能丢（不能丢 → quorum / stream）、要不要顺序（要 → 单队列 / 单分区）、要不要重放（要 → stream）、要不要多消费者独立消费（要 → stream）。再看 TTL / DLX / 优先级（要 → classic / quorum）、临时队列（要 → classic）、大积压 / fan-out（→ stream）。

**Q14：stream 能实现 exactly-once 吗？**

stream 本身不提供 Kafka 式事务 / EOS。它提供「至少一次 + 位点」：消费者处理完再提交位点，失败重放会重复。要做到端到端 exactly-once，需要业务幂等 / 去重表 / 事务性下游；不要指望 stream 的 offset 机制自动去重。

**Q15：升级 4.x 最容易踩的坑是什么？**

四个：① 镜像队列在 4.0 移除，升级前必须迁到 quorum / stream；② classic v1 自动迁移，大队列迁移期间不可用；③ lazy 模式不再支持，相关参数被忽略；④ quorum delivery-limit 默认 20，长重试队列可能突然开始丢 / 死信。另外 4.3 起非持久非排他 classic 默认禁用、`basic.nack(requeue=true)` 不再计入 delivery-limit，重试逻辑要复核。

---

## 10. 参考资料

官方文档（4.4）：

- Queues 总览：<https://www.rabbitmq.com/docs/queues>
- Classic Queues：<https://www.rabbitmq.com/docs/classic-queues>
- Lazy Queues（历史说明）：<https://www.rabbitmq.com/docs/lazy-queues>
- Quorum Queues：<https://www.rabbitmq.com/docs/quorum-queues>
- Streams：<https://www.rabbitmq.com/docs/streams>
- Stream Filtering：<https://www.rabbitmq.com/docs/stream-filtering>
- Publisher Confirms：<https://www.rabbitmq.com/docs/confirms>
- Memory Alarms：<https://www.rabbitmq.com/docs/memory>
- Disk Alarms：<https://www.rabbitmq.com/docs/disk-alarms>
- Virtual Hosts（默认队列类型）：<https://www.rabbitmq.com/docs/vhosts>
- RabbitMQ 4.4 发布说明（2026-10-20）：<https://blog.rabbitmq.com/blog/2026/10/20/rabbitmq-4.4-release>
- RabbitMQ 4.3 发布说明（2026-04-23）：<https://blog.rabbitmq.com/blog/2026/04/23/rabbitmq-4.3-release>
- RabbitMQ 4.2 SQL 过滤：<https://blog.rabbitmq.com/blog/2025/09/23/sql-filter-expressions>
- RabbitMQ 4.1 AMQP Filter Expressions：<https://blog.rabbitmq.com/blog/2024/12/13/amqp-filter-expressions>

源码锚点（`rabbitmq/rabbitmq-server` main 分支，路径已核对存在）：

| 模块 / 文件 | 作用 |
| --- | --- |
| `deps/rabbit/src/rabbit_amqqueue_process.erl` | 队列进程外壳，按类型分发到 classic / quorum / stream 后端 |
| `deps/rabbit/src/rabbit_classic_queue.erl` | classic queue 后端逻辑 |
| `deps/rabbit/src/rabbit_classic_queue_index_v2.erl` | classic v2 索引：`.qi` 段、32B entry、4096 entries/段、`tune_read/2` |
| `deps/rabbit/src/rabbit_classic_queue_store_v2.erl` | classic v2 per-queue 消息 store：`.qs` 段、512KB cache / write buffer |
| `deps/rabbit/src/rabbit_msg_store.erl` | vhost 共享消息 store（持久 / 瞬态） |
| `deps/rabbit/src/rabbit_quorum_queue.erl` | quorum queue 后端：声明、成员、Ra 调用、死信、优先级 |
| `erlang/ra`：`ra`、`ra_log`、`ra_log_wal`、`ra_server` | Raft 实现、日志、WAL、状态机 apply（RabbitMQ 侧没有名为 `rabbit_ra_log` 的模块，main 分支未找到该路径） |
| `deps/rabbit/src/rabbit_stream_queue.erl` | stream 的 AMQP 0.9.1 队列适配层 |
| `deps/rabbit/src/rabbit_stream_coordinator.erl` | stream 成员、副本、offset / 元数据协调 |
| `rabbitmq/osiris` | stream 的日志存储与复制库（segment / chunk / retention） |

> 说明：Ra 的模块名以 `erlang/ra` 仓库为准；RabbitMQ 的 `rabbit_quorum_queue` 通过 `ra` API 操作日志，而不是直接调用某个 `rabbit_ra_log` 模块。4.3 起 Ra 参数通过 `quorum_queue.*` 暴露，默认值见官方文档的「Advanced Quorum Queue Configuration」。

---

## 附：一页速记

1. **三种语义**：classic = 单节点 FIFO；quorum = Raft 复制状态机；stream = append-only 日志。选型先问「可丢 / 顺序 / 重放 / 多消费者」。
2. **classic v2**：`.qi` 索引 32B/条、4096 条/段；消息体走 `.qs` per-queue store 或 vhost 共享 store；最多 2048 条在内存；按消费速率预读，lazy 模式已被默认行为吸收。
3. **classic 可用性**：4.0 起无镜像、无复制；节点挂 = 队列不可用；持久化只保证重启，不保证高可用。
4. **quorum 提交**：leader 写 WAL → 复制到多数派 → fsync → commit → apply → publisher confirm；3 成员容忍 1 故障，挂 2 个不可用。
5. **quorum 存储**：WAL 默认 512 MiB、segment 64 MB / 4096 entries；每消息至少 32B 索引，约 1 MB / 3 万条；Ra v3 的 minor / major compaction 回收磁盘。
6. **quorum 投递**：delivery-limit 默认 20（4.0+）；4.3 起按 delivery-count，nack requeue 不计数；DLX 默认 at-most-once，at-least-once 需 `reject-publish` + feature flag。
7. **quorum 优先级**：4.3 起 32 级严格优先级，`x-max-priority` 被忽略；4.0~4.2 只有 normal / high 两桶。
8. **quorum 4.4**：AZ-aware placement（`node_tags.az` + `member_placement_tag`）、delayed（`x-opt-delivery-time`）、deferred（`x-opt-deferral-token`）。
9. **stream 结构**：segment（默认 ~500 MB）→ chunk → messages；每 segment 一个索引；offset 单调递增；retention 按段删除，至少留一段。
10. **stream 消费**：非破坏性、每消费者独立 offset、`x-stream-offset` 支持 first/last/next/数字/时间；必须 prefetch；越界 offset 在 AMQP 0.9.1 会钳位。
11. **stream 过滤**：Bloom（chunk 级，3.13+）→ property filter expressions（4.1）→ SQL filter（4.2）；只支持 AMQP 1.0 的 stage 2。
12. **stream 边界**：无 TTL / DLX / 优先级 / compact；不 fsync，依赖 OS page cache；不响应内存告警；副本 / 分区手工管理。
13. **持久化三层**：exchange durable + queue durable + message persistent；quorum / stream 强制 durable，消息始终持久化。
14. **confirm 时机**：classic 在 durable + persistent 时落盘（批量 fsync）后；quorum 多数派 fsync 后；stream 复制到多数派副本后（不保证 fsync）。
15. **资源告警**：内存高水位默认 0.6，磁盘默认 50 MB；触发后所有发布连接被 block；消费不受影响。
16. **声明不可变**：`x-queue-type` 声明时指定、不能改；参数不一致 406 PRECONDITION_FAILED；DQT 可按 vhost 配默认类型。
17. **容量**：单队列单核、单队列是 anti-pattern；quorum 写放大 ≈ 副本数；stream 磁盘 ≈ 写入速率 × 保留时长 × 副本数。
18. **一句话**：RabbitMQ 4.x 的队列选型，本质是选择「用单机低延迟、复制一致性、还是日志重放」来换你想要的那个属性，并且清楚另外两个属性你愿意放弃什么。

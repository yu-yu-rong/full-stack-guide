# Kafka 副本机制与 ISR

> 一句话概括：Kafka 用「follower 主动拉取 + ISR 动态集合 + HW 提交边界」三件套实现分区级复制——
> ISR 回答「谁有资格参与提交与选举」，HW 回答「哪些数据算已提交」，Leader Epoch 回答「副本分叉时听谁的」；
> 理解了这三者的更新时序，就能解释 acks、min.insync.replicas、unclean 选举与 ELR 的全部行为。

预计阅读时间：大约 80 分钟

所属主题：[Kafka 常见面试题总结](summary.md)

版本基线：本文以 Apache Kafka 4.x（4.0 ~ 4.4，仅 KRaft 模式）为基线。源码锚点已对照 apache/kafka GitHub `4.1` 分支核实（`Partition.scala`、`ReplicaManager.scala`、`AbstractFetcherThread.scala`、`ReplicaFetcherThread.scala`、`UnifiedLog.java`、`LeaderEpochFileCache.java`、`PartitionChangeBuilder.java` 等）；ZooKeeper 模式在 4.0 已整体移除，文中提及 ZK 时代行为仅作历史对照。少数未逐行核实的细节在「参考资料」末尾单独列出。

---

## 0. 阅读路线

| 读者 | 建议阅读 | 关注点 |
| --- | --- | --- |
| 初级 / 刚接触 Kafka | 第 1 章、3.1 ~ 3.2、6.1 ~ 6.2、第 8 章浅层题 | AR/ISR/OSR 是什么、HW 是什么、acks=all 到底保证了什么 |
| 中级 / 日常开发 | 全部，重点 2.1 ~ 2.3、3.3 ~ 3.4、4.3、6.3 | ISR 伸缩条件、两轮 fetch 时序、两种 NOT_ENOUGH_REPLICAS 错误的区别 |
| 高级 / 准备面试 | 2.4、3.5、第 4 章、5.2 ~ 5.4、第 7 章、第 8 章 | HW 截断两个经典场景逐步推演、Leader Epoch 截断算法、ELR 不变量、ISR 抖动排查 |
| 资深 / 做技术选型 | 5.4 ~ 5.5、6.4 ~ 6.5、7.3 ~ 7.4、第 8 章 | ELR vs unclean 的权衡、RF/minISR 组合的可用性边界、跨 AZ 复制的成本 |

目录：

1. 副本模型：leader/follower 与 AR/ISR/OSR
2. ISR 动态伸缩：从 lag 时间到 AlterPartition
3. HW 与 LEO：两轮 fetch 构成的提交协议
4. HW 截断的缺陷与 Leader Epoch（KIP-101）
5. Leader 选举：ISR 优先、unclean 与 ELR（KIP-966）
6. acks × min.insync.replicas：写入可用性矩阵
7. 边界与排查：URP、ISR 抖动、副本重分配
8. 高频追问集
9. 参考资料
10. 附：一页速记

---

## 1. 副本模型：leader/follower 与 AR/ISR/OSR

### 1.1 结论

Kafka 的复制单位是**分区**而不是 broker：每个分区有 N 个副本（replication factor，RF），其中恰好一个是 leader，其余是 follower。**所有读写都走 leader**，follower 只做一件事——从 leader 拉取日志并保持同步。ISR（In-Sync Replicas）是「跟得上 leader 的副本集合」，它是提交（HW 推进）和选举的资格名单。

### 1.2 机制：三个集合的定义与关系

| 术语 | 全称 | 定义 | 谁维护 |
| --- | --- | --- | --- |
| AR | Assigned Replicas | 分区被分配的全部副本，= RF 个 broker（重分配期间可能临时多于 RF） | controller 的分区注册信息（`PartitionRegistration.replicas`） |
| ISR | In-Sync Replicas | AR 中与 leader 保持同步的副本子集，**包含 leader 自己** | leader 提议、controller 确认（见第 2 章） |
| OSR | Out-of-Sync Replicas | AR − ISR，落后或被踢出的副本 | 只是概念差集，源码中没有独立的 OSR 字段 |

关系恒等式：**AR = ISR ∪ OSR**。正常情况下 ISR = AR；副本落后超过阈值被踢出后进入 OSR，追上后再回到 ISR。

两个容易说错的细节：

- **ISR 是动态的，不是配置**。RF 是静态分配，ISR 是运行时状态，随 broker 存活与同步进度伸缩。
- **「同步」的判定标准是时间而不是条数**（见 2.1），且「加回 ISR」与「踢出 ISR」用的是两个不同的条件（见 2.2/2.3），并不对称。

### 1.3 机制：follower 为什么用拉模式

follower 复制复用消费者的 Fetch 协议：每个 broker 启动 `num.replica.fetchers`（默认 1）个 `ReplicaFetcherThread`，按 leader 所在 broker 分组，循环向 leader 发 FetchRequest。源码主干（`AbstractFetcherThread#doWork`，4.1 分支）：

```scala
override def doWork(): Unit = {
  maybeTruncate()
  maybeFetch()
}
```

`maybeFetch` 把每个分区的 `PartitionFetchState`（内含 `fetchOffset`、`currentLeaderEpoch`、`lastFetchedEpoch`）交给 `leader.buildFetch(...)` 构造请求；`fetchOffset` 就是本地 LEO——`ReplicaFetcherThread#logEndOffset` 直接返回 `localLogOrException(topicPartition).logEndOffset`，且 `processPartitionData` 里有硬校验：

```scala
if (fetchOffset != log.logEndOffset)
  throw new IllegalStateException("Offset mismatch for partition %s: fetched offset = %d, log end offset = %d.".format(
    topicPartition, fetchOffset, log.logEndOffset))
```

拉模式 vs 推模式的取舍：

| 维度 | 拉模式（Kafka） | 推模式（如 leader 主动推送） |
| --- | --- | --- |
| 速率控制 | follower 按自己的磁盘/处理能力决定拉多少，天然背压 | leader 要为每个 follower 维护推送速率，慢副本拖垮 leader 或丢数据 |
| leader 负担 | 无状态响应，一套 Fetch 路径同时服务消费者与副本 | 需维护每 follower 的推送位点、重试、拥塞状态 |
| 批量与零拷贝 | 复用 Fetch 的批量读取与 sendfile 路径 | 需要另写一套传输逻辑 |
| 新副本接入 | 从任意 offset 开始拉即可，无需 leader 感知「推送计划」 | leader 需要显式管理新成员的追赶过程 |
| 代价 | 提交延迟多一轮 fetch RTT（见 3.3）；空转时有 `replica.fetch.wait.max.ms`（默认 500ms）的等待 | 理论上单条消息传播更快 |

注意最后一行：拉模式的「慢」不是缺陷而是设计的一部分——HW 的两轮更新（第 3 章）正是建立在「follower 用下一次 fetch 汇报上一批的落盘进度」之上的。

### 1.4 机制：副本放置与 rack awareness

- 创建 topic 时指定 `--replica-assignment` 或由 controller 自动分配；配置 `broker.rack` 后，自动分配会按 rack 轮转，使同一分区的 RF 个副本落在不同机架/可用区。
- 放置是**分区粒度**的：同一个 broker 上，分区 P 的 leader 与分区 Q 的 follower 并存，因此集群负载天然打散，不存在「整台机器只读」的备份节点。
- follower 默认不提供读服务（4.x 的 follower fetching，KIP-392，是消费者就近读的特例，走的仍是 HW 以下的数据，见 [consumer-and-rebalance.md](consumer-and-rebalance.md)）。

### 1.5 边界与实践

- **RF 不是越大越好**：每多一个副本，多一份磁盘、多一份跨 broker 流量，acks=all 时提交要等更多副本追上。RF=3 是行业默认，RF=5 只用于极高持久性要求且能接受写放大的场景。
- 跨 AZ 部署时，`broker.rack` 按 AZ 配置；复制流量走跨 AZ 带宽，这是第 7 章 ISR 抖动的常见根源。
- 追问方向：为什么 Kafka 不用 Quorum（多数派）协议？——ISR 是「全员同步」模型而非多数派模型：HW 要求 ISR 中**所有**副本都追上，而不是多数派；换来的是「任意 ISR 成员当选 leader 都不丢已提交数据」的强保证，代价是 ISR 收缩到 minISR 以下就不可写（第 6 章）。

---

## 2. ISR 动态伸缩：从 lag 时间到 AlterPartition

### 2.1 结论与参数演进

ISR 的伸缩由 leader 发起、controller 确认。判定落后的唯一参数是 `replica.lag.time.max.ms`（默认 30000，即 30s）：**一个副本连续 30s 没有追上 leader 的 LEO，就会被踢出 ISR**。

历史参数 `replica.lag.max.messages`（按落后条数判定）在 0.8.2 废弃、**0.9.0 移除**。移除原因：条数阈值与流量强耦合——流量尖峰时所有 follower 瞬间「落后 N 条」被集体踢出，流量回落又集体加回，ISR 剧烈抖动；且每个 topic 的合理条数阈值不同，无法统一运维。时间阈值把判定标准从「落后多少」改成「多久没追上」，与流量解耦。

### 2.2 机制：踢出（shrink）

leader 侧有一个定时任务，周期是 `replica.lag.time.max.ms / 2`（`ReplicaManager#startup`）：

```scala
// start ISR expiration thread
// A follower can lag behind leader for up to config.replicaLagTimeMaxMs x 1.5 before it is removed from ISR
scheduler.schedule("isr-expiration", () => maybeShrinkIsr(), 0L, config.replicaLagTimeMaxMs / 2)
```

注释说明了实际踢出延迟的上界：检查周期 15s + 阈值 30s，一个副本最多可以落后约 **1.5 × 30s = 45s** 才被移除。

`Partition#maybeShrinkIsr` → `getOutOfSyncReplicas(replicaLagTimeMaxMs)` 逐个检查 ISR 中的 follower：

```scala
def getOutOfSyncReplicas(maxLagMs: Long): Set[Int] = {
  val current = partitionState
  if (!current.isInflight) {
    val candidateReplicaIds = current.isr - localBrokerId
    val currentTimeMs = time.milliseconds()
    val leaderEndOffset = localLogOrException.logEndOffset
    candidateReplicaIds.filter(replicaId => isFollowerOutOfSync(replicaId, leaderEndOffset, currentTimeMs, maxLagMs))
  } else {
    Set.empty
  }
}
```

判定落在副本状态快照的 `isCaughtUp(leaderEndOffset, currentTimeMs, maxLagMs)` 上：每个 follower 的 `lastCaughtUpTimeMs` 在「fetch 位点追上 leader LEO」时刷新，距今超过 `maxLagMs` 即判为 out-of-sync。注意两个前提：

- **leader 自己不在被检查集合里**（`current.isr - localBrokerId`）；
- **有 ISR 变更在途（`isInflight`）时本轮不检查**，避免并发提交互相覆盖。

踢出时的日志会打印每个被踢副本的 `endOffset` 与 `lastCaughtUpTimeMs`（`Partition#maybeShrinkIsr` 中的 `Shrinking ISR from ... to ...` 日志），这是排查 ISR 抖动的第一手证据（见 7.2）。

### 2.3 机制：加回（expand）——条件是追上 HW，不是 LEO

加回由 follower 的每次 fetch 触发：`Partition#updateFollowerFetchState` → `maybeExpandIsr` → `needsExpandIsr`，核心判定（`Partition#isFollowerInSync`）：

```scala
private def isFollowerInSync(followerReplica: Replica): Boolean = {
  leaderLogIfLocal.exists { leaderLog =>
    val followerEndOffset = followerReplica.stateSnapshot.logEndOffset
    followerEndOffset >= leaderLog.highWatermark && leaderEpochStartOffsetOpt.exists(followerEndOffset >= _)
  }
}
```

两个条件缺一不可：

1. **follower 的 LEO ≥ leader 的 HW**——即追上了「已提交边界」。很多资料写成「追上 leader 的 LEO」，在 4.1 源码里这是不准确的：踢出看「多久没追上 LEO」，加回看「是否已到达 HW」。用 HW 做加回门槛，保证新加入 ISR 的副本一定持有全部已提交数据，不会把 HW 往回拖。
2. **follower 的 LEO ≥ 当前 leader epoch 的起始 offset**（`leaderEpochStartOffsetOpt`）——刚经历选举的 follower 必须先补齐前任 leader 任期的数据，才有资格进 ISR。这与第 4 章的 epoch 截断配套。

此外 `canAddReplicaToIsr` 还要求副本不在 ISR、且 `isReplicaIsrEligible`：未 fenced、未在 controlled shutdown、broker epoch 与元数据缓存一致（`Partition#isReplicaIsrEligible`）。broker epoch 校验是 KRaft 时代防「僵尸 broker 复活后带着旧状态进 ISR」的关键。

### 2.4 机制：KRaft 下的 AlterPartition 流程

ZK 时代（≤3.x，已移除）：leader 直接写 ZK 的分区 state znode，controller 通过 watch 感知。问题在于 ZK 写入与 controller 缓存之间存在窗口，过期 leader 可能用旧版本号写成功，造成 ISR 元数据分裂。

KRaft 时代（4.x 唯一形态）：ISR 变更是一条 **broker → controller 的 AlterPartition 请求**，controller 校验后写入元数据日志（Raft），再回包确认。流程：

```mermaid
flowchart LR
    A["leader: maybeShrinkIsr /<br/>maybeExpandIsr"] --> B["prepareIsrShrink / prepareIsrExpand<br/>生成 PendingShrinkIsr / PendingExpandIsr<br/>partitionState 置为 inflight"]
    B --> C["submitAlterPartition<br/>alterIsrManager.submit(topicIdPartition, newLeaderAndIsr)"]
    C --> D["controller: 校验 leaderEpoch /<br/>partitionEpoch / brokerEpoch"]
    D --> E["写 PartitionChangeRecord<br/>到元数据日志（Raft 多数派）"]
    E --> F["回包 AlterPartitionResponse"]
    F --> G["leader: handleAlterPartitionUpdate<br/>提交新 ISR，可能推进 HW"]
    D -- 校验失败/版本过期 --> H["handleAlterPartitionError<br/>按错误类型重试或放弃"]
```

源码里最值得读的是**扩缩容的不对称乐观策略**（`Partition#prepareIsrExpand` / `prepareIsrShrink` 的注释，4.1 分支原文）：

```scala
// When expanding the ISR, we assume that the new replica will make it into the ISR
// before we receive confirmation that it has. This ensures that the HW will already
// reflect the updated ISR even if there is a delay before we receive the confirmation.
// Alternatively, if the update fails, no harm is done since the expanded ISR puts
// a stricter requirement for advancement of the HW.
```

```scala
// When shrinking the ISR, we cannot assume that the update will succeed as this could
// erroneously advance the HW if the `AlterPartition` were to fail. Hence the "maximal ISR"
// for `PendingShrinkIsr` is the current ISR.
```

翻译成机制：等待 controller 确认期间，leader 用 `maximalIsr` 计算 HW——

| 在途状态 | `maximalIsr` | 对 HW 的影响 | 为什么安全 |
| --- | --- | --- | --- |
| `PendingExpandIsr` | 旧 ISR + 新副本 | HW 推进要等新副本也追上（更严格） | 就算 controller 拒绝，也只是 HW 推进得保守了，不会多提交 |
| `PendingShrinkIsr` | 旧 ISR（不含待踢副本） | HW 仍被待踢副本的 LEO 压住（更保守） | 若乐观地先踢掉，HW 可能越过一个实际上还没同步的副本，controller 拒绝后就「提交」了不安全的数据 |

这也解释了 2.2 中 `isInflight` 时不做新变更的原因：一次只允许一个 ISR 提案在途。

### 2.5 边界与代价

- **AlterPartition 可能失败**：leader epoch 过期（本 broker 已不是 leader）、partition epoch 过期（controller 已更新过该分区）等，`handleAlterPartitionError` 决定重试或放弃；失败率有指标 `failedIsrUpdatesRate`（`Partition` 中的 `AlterPartitionListener`）。
- **ISR 收缩不需要 controller 批准到 minISR 为止**：controller 侧 `PartitionChangeBuilder#build` 不校验 ISR 是否低于 `min.insync.replicas`——minISR 是**写入准入**条件（broker 侧，第 6 章），不是 ISR 收缩的下限。ISR 可以缩到 1，启用 ELR 后甚至可以为空（5.4）。
- 一个版本细节：metadata version ≥ 3.6 后，**ISR 收缩不再触发 leader epoch 递增**（`PartitionChangeBuilder#triggerLeaderEpochBumpForIsrShrinkIfNeeded` 注释点名了 KAFKA-15021：旧版本 broker 的 bug 曾要求收缩必须 bump epoch）。面试时说「ISR 一变 leader epoch 就涨」在 4.x 是错的——**选举和副本重分配才必然 bump**。
- 追问方向：为什么扩 ISR 可以乐观、缩 ISR 必须悲观？（上表）；为什么 AlterPartition 要带 brokerEpoch？（防僵尸 broker）。

---

## 3. HW 与 LEO：两轮 fetch 构成的提交协议

### 3.1 结论

- **LEO（Log End Offset）**：本地日志下一条待写入消息的 offset，每个副本各有一个。
- **HW（High Watermark）**：已提交边界，= ISR（准确说是 `maximalIsr`）中所有副本 LEO 的最小值。**消费者只能读到 HW 以下的数据**；acks=all 的「成功」就是 HW 越过了该消息。

一句话：**LEO 是「我写到哪了」，HW 是「大家写到哪了」**。

### 3.2 机制：leader 与 follower 各自怎么更新 HW

**leader 侧**：每次 follower fetch 到达，`Partition#updateFollowerFetchState` 先更新该副本的 remote LEO，再尝试推进 HW（`Partition#maybeIncrementLeaderHW`）：

```scala
private def maybeIncrementLeaderHW(leaderLog: UnifiedLog, currentTimeMs: Long = time.milliseconds): Boolean = {
  if (isUnderMinIsr) {
    trace(s"Not increasing HWM because partition is under min ISR(ISR=${partitionState.isr}")
    return false
  }
  val leaderLogEndOffset = leaderLog.logEndOffsetMetadata
  var newHighWatermark = leaderLogEndOffset
  remoteReplicasMap.forEach { (_, replica) =>
    val replicaState = replica.stateSnapshot
    def shouldWaitForReplicaToJoinIsr: Boolean = {
      replicaState.isCaughtUp(leaderLogEndOffset.messageOffset, currentTimeMs, replicaLagTimeMaxMs) &&
        isReplicaIsrEligible(replica.brokerId)
    }
    if (replicaState.logEndOffsetMetadata.messageOffset < newHighWatermark.messageOffset &&
        (partitionState.maximalIsr.contains(replica.brokerId) || shouldWaitForReplicaToJoinIsr)
    ) {
      newHighWatermark = replicaState.logEndOffsetMetadata
    }
  }
  leaderLog.maybeIncrementHighWatermark(newHighWatermark) ...
}
```

三个要点：

1. **HW = min(leader LEO, 各相关副本 remote LEO)**，相关副本 = `maximalIsr` 成员，或「已追上且具备进 ISR 资格」的副本（后者是扩容乐观策略的延伸：即将进 ISR 的副本也要等）。
2. **`isUnderMinIsr` 时直接拒绝推进 HW**——ISR 数量低于 minISR 时，即使有新写入，HW 也冻结。这一条在第 6 章的可用性分析里至关重要。
3. HW 只增不减（`UnifiedLog#maybeIncrementHighWatermark`：新值超过 LEO 抛异常，不大于旧值则忽略；同 offset 但新 segment 的元数据也会更新）。

**follower 侧**：follower 不自己算 HW，而是**抄 leader 的**——fetch 响应里携带 leader 当前的 HW，`ReplicaFetcherThread#processPartitionData` 追加数据后：

```scala
log.maybeUpdateHighWatermark(partitionData.highWatermark).ifPresent { newHighWatermark =>
  maybeUpdateHighWatermarkMessage = s"and updated replica high watermark to $newHighWatermark"
  partitionsWithNewHighWatermark += topicPartition
}
```

### 3.3 机制：为什么需要两轮 fetch

关键在于：**fetch 请求携带的 LEO 是 follower 追加本批数据之前的位点**。leader 收到 fetch#1 时只知道 follower「即将收到 m0」，不知道它是否落盘；只有 fetch#2 的位点前进到 1，leader 才确认 m0 已在 follower 上。而 HW 又是搭 fetch 响应「顺路」带给 follower 的，于是 follower 的 HW 天然比 leader 慢一轮。

以 RF=2、初始 LEO=HW=0 为例，producer 写入 m0（offset=0，acks=all）：

```mermaid
sequenceDiagram
    participant P as Producer
    participant L as Leader (broker 1)
    participant F as Follower (broker 2)
    Note over L,F: 初始：双方 LEO=0，HW=0
    P->>L: produce m0 (acks=all)
    Note over L: appendAsLeader → LEO=1<br/>HW=min(1,0)=0，请求挂入 DelayedProduce
    F->>L: Fetch#1（fetchOffset=0，即自身 LEO=0）
    Note over L: 更新 remote LEO=0<br/>HW=min(1,0)=0，不动
    L-->>F: 响应：m0 + HW=0
    Note over F: 追加 m0 → LEO=1<br/>抄响应 HW=0，不动
    F->>L: Fetch#2（fetchOffset=1，即自身 LEO=1）
    Note over L: 更新 remote LEO=1<br/>HW=min(1,1)=1，推进！
    L-->>F: 响应：空数据 + HW=1
    Note over F: 抄 HW=1
    Note over L: HW≥requiredOffset，DelayedProduce 完成
    L-->>P: acks=all 成功响应
```

逐步对照：

| 步骤 | leader LEO | leader HW | follower LEO | follower HW | 消费者可读 |
| --- | --- | --- | --- | --- | --- |
| 初始 | 0 | 0 | 0 | 0 | 无 |
| producer 写入 m0 | 1 | 0 | 0 | 0 | 无 |
| Fetch#1 响应后 | 1 | 0 | 1 | 0 | 无 |
| Fetch#2 响应后 | 1 | 1 | 1 | 1 | m0 |

**为什么不能一轮？** 若 leader 在 fetch#1 响应时就把 HW 推到 1，等于假设「发出去 = 已复制」——follower 可能根本没写成功就崩溃，此时 HW 以下的数据并不安全，违背 HW 的定义。两轮是「至少一次确认」的最小轮数。

**代价**：acks=all 的提交延迟 ≈ 一次 follower fetch 的 RTT + 处理时间。空闲分区上 follower 的 fetch 会在 leader 侧挂起等待（`replica.fetch.wait.max.ms`，默认 500ms），新数据到达会唤醒 delayed fetch，所以实际延迟远小于 500ms，但跨 AZ 场景下这一轮 RTT 会显著抬高 P99（见 7.2）。

### 3.4 机制：消费者为什么只能读 HW 以下

读路径的隔离级别在 `UnifiedLog#read`（4.1 分支）里一目了然：

```java
public FetchDataInfo read(long startOffset, int maxLength, FetchIsolation isolation, boolean minOneMessage) throws IOException {
    checkLogStartOffset(startOffset);
    LogOffsetMetadata maxOffsetMetadata = switch (isolation) {
        case LOG_END -> localLog.logEndOffsetMetadata();
        case HIGH_WATERMARK -> fetchHighWatermarkMetadata();
        case TXN_COMMITTED -> fetchLastStableOffsetMetadata();
    };
    return localLog.read(startOffset, maxLength, minOneMessage, maxOffsetMetadata, isolation == FetchIsolation.TXN_COMMITTED);
}
```

| 请求方 | isolation | 读上界 | 原因 |
| --- | --- | --- | --- |
| follower 复制 | `LOG_END` | leader 的 LEO | 复制的目的就是补齐未提交数据 |
| 消费者 read_uncommitted | `HIGH_WATERMARK` | HW | 未提交数据可能在 leader 切换后被截断/覆盖（第 4 章），读出去就无法收回 |
| 消费者 read_committed | `TXN_COMMITTED` | LSO（Last Stable Offset） | 还要避开未决事务，见 [exactly-once-and-transactions.md](exactly-once-and-transactions.md) |

（4.1 的 `FetchIsolation` 只有这三个枚举值；旧资料里的 `LAST_STABLE`/`TIERED_STORAGE` 命名已不存在。）

「读 HW 以下」的本质是**对外承诺的不可撤销性**：HW 以下的数据保证出现在任何未来 leader 的日志里（ISR 全员持有 + epoch 截断保护），所以敢给消费者看、敢让 consumer offset 越过它。HW 以上的数据命运未定。

一个活性细节：`minOneMessage=true` 时，即使单条消息超过 `maxBytes`，也会返回第一条消息（`UnifiedLog#read` javadoc），避免大消息把消费者永远卡死。

### 3.5 边界与追问

- **HW ≠ 刷盘**。acks=all 只保证数据进入 ISR 全员的 page cache，不保证 fsync。全机房断电仍可能丢数据，持久性权衡见 [high-performance-and-zero-copy.md](high-performance-and-zero-copy.md)。
- **follower 的 HW 滞后一轮**意味着：follower 重启时若按本地 HW 截断，会误删「leader 已提交、自己 HW 还没跟上」的数据——这正是第 4 章两个事故的根源。
- 追问方向：HW 为什么只增不减？leader 切换后新 leader 的 HW 会不会回退？（新 leader 以自身 LEO 与 ISR 状态重算，已提交数据由 epoch 机制保证不被截断，见 4.3；消费者视角的 offset 不回退由「只读 HW 以下」保证。）

---

## 4. HW 截断的缺陷与 Leader Epoch（KIP-101）

### 4.1 结论

0.11 之前，follower 重启后**按本地 HW 截断日志**再开始 fetch。这个看似合理的动作有两个致命缺陷：follower 的 HW 滞后一轮（3.3），且 HW 不携带「数据属于哪任 leader」的信息。结果是**已 ack 的数据可能丢失、已提交的数据可能分叉**。KIP-101（0.11 引入 Leader Epoch）把截断依据从 HW 换成「epoch 端点」，KIP-279 又补上了 fetch 响应内的分叉检测，才形成今天的方案。

### 4.2 两个经典场景逐步推演（旧版行为）

**场景一：acks=1 已确认的数据丢失。** RF=2，A 为 leader，B 为 follower，均在 ISR。m0 已提交（双方 HW=1）。

| 步骤 | 事件 | A（leader）LEO/HW | B（follower）LEO/HW |
| --- | --- | --- | --- |
| 1 | producer 写 m1，acks=1 | 2 / 1 | 1 / 1 |
| 2 | A 本地落盘即回 ack，**m1 已确认** | 2 / 1 | 1 / 1 |
| 3 | B fetch 到 m1 并追加 | 2 / 1 | 2 / 1（HW 更新要等下一轮） |
| 4 | **B 崩溃重启**，按本地 HW=1 截断 | 2 / 1 | **1** / 1（m1 被删） |
| 5 | B 还没来得及重新 fetch，**A 崩溃** | 宕机 | 1 / 1 |
| 6 | B 是 ISR 中唯一存活者，当选 leader | — | 1 / 1 |

结果：m1 已向 producer 确认，却永久消失。**根因**：步骤 4 中 B 删掉的 m1 其实是「未来会提交」的数据，HW 截断无法区分「我 HW 落后」和「这段数据是多余的」。

**场景二：已提交数据分叉（log divergence）。** 同样 RF=2，m0、m1 都已提交到 A 的 HW=2，但 B 的 HW 更新滞后：

| 步骤 | 事件 | A LEO/HW | B LEO/HW |
| --- | --- | --- | --- |
| 1 | m0、m1 提交，A 的 HW=2；B 已复制但 HW 滞后 | 2 / 2 | 2 / 1 |
| 2 | **B 崩溃重启**，按 HW=1 截断，删掉 m1 | 2 / 2 | 1 / 1 |
| 3 | **A 也崩溃**；B 当选 leader（epoch+1） | 宕机 | 1 / 1 |
| 4 | producer 写 m2，B 在 offset=1 追加 | 宕机 | 2 / 2（单副本 ISR） |
| 5 | A 重启成为 follower，本地 HW=2，**按 HW 截断不删任何东西** | 2 / 2 | 2 / 2 |
| 6 | A 从 LEO=2 继续 fetch，双方「看起来同步」 | offset1=m1 | offset1=m2 |

结果：**同一个 offset=1，两台机器存着不同的消息**，且 m1 曾是 HW 以下的已提交数据、已被消费者读过。ISR 校验（比较 LEO）完全发现不了这种分叉。**根因**：HW 是个标量，不携带任期信息；A 无法知道「offset 1 之后的数据属于旧任期，应当作废」。

### 4.3 机制：Leader Epoch 的解法

**Leader Epoch** 是 controller 给每任 leader 分配的单调递增整数（fencing token）。每个副本维护一个 `leader-epoch-checkpoint` 文件，记录 **(epoch, startOffset)** 序列——注意存的是**每个 epoch 的起始 offset**，不是结束 offset；某 epoch 的结束 offset 由「下一个更大 epoch 的 startOffset」推导（最新 epoch 则取 LEO）。这是面试常见口误点。

文件格式（`LeaderEpochCheckpointFile`，版本号 0）：

```text
0          <- 文件版本
2          <- 条目数
0 1        <- epoch=0 从 offset=1 开始
1 5        <- epoch=1 从 offset=5 开始
```

上例含义：epoch 0 的数据区间是 [1,5)，epoch 1 从 5 开始。查询逻辑在 `LeaderEpochFileCache#endOffsetFor`（javadoc 原文）：

> The Leader Epoch returned is the largest epoch less than or equal to the requested Leader Epoch. The End Offset is the end offset of this epoch, which is defined as the start offset of the first Leader Epoch larger than the Leader Epoch requested, or else the Log End Offset if the latest epoch was requested.

**重启截断的新流程**（`AbstractFetcherThread`，4.1 分支）：

1. 成为 follower 时，`PartitionFetchState` 带上本地 `latestEpoch(tp)`，状态置为 `TRUNCATING`；
2. `maybeTruncate` → `fetchTruncatingPartitions` 收集各分区的最新 epoch，发 **OffsetsForLeaderEpoch** 请求（`leader.fetchEpochEndOffsets`）问 leader：「我这个 epoch 的数据应该到哪个 offset 为止？」
3. leader 用 `Partition#lastOffsetForLeaderEpoch` → `LeaderEpochFileCache#endOffsetFor` 回答；
4. `getOffsetTruncationState` 计算截断点，核心分支：

```scala
val offsetToTruncateTo = min(followerEndOffset, leaderEpochOffset.endOffset)
OffsetTruncationState(min(offsetToTruncateTo, replicaEndOffset), truncationCompleted = true)
```

即 **min(follower 本地该 epoch 的端点, leader 该 epoch 的端点, 本地 LEO)**；若 leader 回复的 epoch follower 不认识，则先截到本地已知端点、再发一轮请求迭代逼近（`truncationCompleted = false` 分支）。

5. 截断完成后进入 `FETCHING`，从截断点开始正常复制。

**回到场景二**：A 重启后带着 epoch=0 去问新 leader B；B 的 epoch=1 从 offset=1 开始，所以 epoch 0 的端点=1。A 截断到 1，删掉旧任期的 m1，再 fetch 到 m2——分叉被消除。**关键差异**：截断依据是「任期边界」而非「提交进度」，旧任期超出边界的数据无论 HW 多高都作废；而场景一中 B 重启时 epoch 未变、端点=LEO，不会误删 m1。

**KIP-279 的补丁**：快速连续选举时，follower 的 epoch 可能比 leader 知道的还新，OffsetsForLeaderEpoch 的问答仍可能漏判。于是 fetch 请求额外携带 `lastFetchedEpoch`，leader 在 `Partition#readRecords` 里就地检查：

```scala
if (epochEndOffset.leaderEpoch < fetchEpoch || epochEndOffset.endOffset < fetchOffset) {
  val divergingEpoch = new FetchResponseData.EpochEndOffset()
    .setEpoch(epochEndOffset.leaderEpoch)
    .setEndOffset(epochEndOffset.endOffset)
  return new LogReadInfo(FetchDataInfo.empty(fetchOffset), Optional.of(divergingEpoch), ...)
}
```

发现分叉就在 fetch 响应里直接回 `divergingEpoch`，follower 侧 `AbstractFetcherThread#truncateOnFetchResponse` 立即截断、本轮不追加数据。

### 4.4 边界与代价

- **降级路径仍在**：本地没有任何 epoch 条目（极老的日志）时，`maybeTruncate` 走 `truncateToHighWatermark`——退回旧行为。4.x 新建集群不会命中。
- epoch 机制保证的是「**已提交数据不分叉、不丢失**」，不保证「未提交数据不丢」：acks=1 的未提交尾巴在选举后仍可能被截掉，这是 acks 语义的一部分（第 6 章）。
- `leader-epoch-checkpoint` 的写入：`assign` 同步刷盘，`truncateFromStart/End` 异步刷盘（`LeaderEpochFileCache` javadoc），崩溃后靠 recovery point 与 epoch 缓存重建一致性。文件在日志目录中的位置见 [log-storage-and-index.md](log-storage-and-index.md)。
- 追问方向：为什么 checkpoint 存 startOffset 而不是 endOffset？（startOffset 在选举时刻即确定且不可变；endOffset 随写入持续变化，存它需要高频刷文件。）

---

## 5. Leader 选举：ISR 优先、unclean 与 ELR（KIP-966）

### 5.1 结论

leader 故障后由 **controller** 触发选举（broker 自己不能选自己），默认**只从 ISR 中选**；`unclean.leader.election.enable=false`（默认）时宁可分区不可用也不选落后副本。4.x 的 ELR（Eligible Leader Replicas，KIP-966）在 ISR 之外维护一份「确定持有全部已提交数据」的候补名单，让「ISR 空了但数据安全」的分区也能恢复 leader——**不用在可用性和一致性之间二选一**。

### 5.2 机制：controller 侧的选举顺序

选举逻辑集中在 `PartitionChangeBuilder`（metadata 模块）。`electAnyLeader` 的顺序（4.1 分支）：

```java
private ElectionResult electAnyLeader() {
    if (isValidNewLeader(partition.leader)) {
        return new ElectionResult(partition.leader, false);   // 现任仍合格则不动
    }
    Optional<Integer> onlineLeader = targetReplicas.stream()
        .filter(this::isValidNewLeader)
        .findFirst();                                          // 按副本列表顺序选第一个合格者
    if (onlineLeader.isPresent()) {
        return new ElectionResult(onlineLeader.get(), false);
    }
    if (canElectLastKnownLeader()) {
        return new ElectionResult(partition.lastKnownElr[0], true);
    }
    if (election == Election.UNCLEAN) {
        Optional<Integer> uncleanLeader = targetReplicas.stream()
            .filter(isAcceptableLeader::test)
            .findFirst();
        if (uncleanLeader.isPresent()) {
            return new ElectionResult(uncleanLeader.get(), true);
        }
    }
    return new ElectionResult(NO_LEADER, false);
}
```

「合格」的定义（`isValidNewLeader`）是理解 ELR 的钥匙：

```java
private boolean isValidNewLeader(int replica) {
    // The valid new leader should be in either ISR or in ELR when ISR is empty.
    return (targetIsr.contains(replica) || (targetIsr.isEmpty() && targetElr.contains(replica))) &&
        isAcceptableLeader.test(replica);
}
```

`isAcceptableLeader` 由 controller 注入：broker 存活、未 fenced、未 shutting down。选举类型有三种（`Election` 枚举）：`PREFERRED`（优先副本，用于负载均衡）、`ONLINE`（默认，ISR/ELR 内选）、`UNCLEAN`（允许出 ISR）。

### 5.3 机制与权衡：unclean 选举

`unclean.leader.election.enable=true` 时，ISR/ELR 都空了就从任意存活副本里选。代价在 `tryElection` 里写得很直白：

```java
if (electionResult.unclean) {
    // If the election was unclean, we have to forcibly set the ISR to just the
    // new leader. This can result in data loss!
    record.setIsr(List.of(electionResult.node));
    ...
    record.setLeaderRecoveryState(LeaderRecoveryState.RECOVERING.value());
}
```

| 维度 | unclean=false（默认） | unclean=true |
| --- | --- | --- |
| ISR 全员不可用且无 ELR 时 | 分区无 leader，读写全停，等原副本恢复（例外：原 leader 活着回来可经 lastKnownElr 平衡恢复自动当选，见 5.4） | 落后副本立即上位，恢复读写 |
| 已 ack（acks=all）数据 | 不丢 | 可能丢（新 leader 没有的已提交尾巴被截断） |
| 消费者视角 | offset 冻结 | 可能看到 offset「回退后重写」，下游去重/对账被破坏 |
| 适用 | 金融、订单等正确性优先 | 日志、监控等「有数据比没数据好」的场景 |

注意 unclean 上位后 ISR 被强制设为 `{新 leader}`、状态标记 `RECOVERING`：其余副本恢复后要重新追赶、重新进 ISR，期间 minISR>1 的写入仍会被拒绝。

### 5.4 机制：ELR（KIP-966）——ISR 可以为空，但数据不能丢

**动机**：RF=3、minISR=2 时挂掉两台 broker，ISR 缩到 1 甚至 0。旧逻辑下 ISR 为空 + unclean=false → 无 leader 可选，分区彻底不可用——**但剩下那台副本可能持有全部已提交数据**，让它上位本来零风险。ELR 就是把这种「安全候补」显式记录下来。

**版本线**：4.0 preview，**4.1 起新集群默认启用**；启用后 broker 级 `min.insync.replicas` 配置被移除，需设置集群级配置（broker 侧仍通过 `LogConfig` 读取生效值，见 6.3 的 `effectiveMinIsr`）。

**controller 侧维护**（`PartitionChangeBuilder#maybePopulateTargetElr`，4.1 分支）：

```java
// If the ISR is larger or equal to the min ISR, clear the ELR and LastKnownElr.
if (targetIsr.size() >= minISR) {
    targetElr = List.of();
    targetLastKnownElr = List.of();
    return;
}
Set<Integer> candidateSet = new HashSet<>(targetElr);
Arrays.stream(partition.isr).forEach(candidateSet::add);
targetElr = candidateSet.stream()
    .filter(replica -> !targetIsrSet.contains(replica))
    .filter(replica -> uncleanShutdownReplicas == null || !uncleanShutdownReplicas.contains(replica))
    .collect(Collectors.toList());
```

ELR 的三条不变量，全部由这段代码的**构造方式**保证：

1. **不在 ISR 中**（`filter(!targetIsrSet.contains)`）——ELR 与 ISR 互斥；
2. **数据至少到 HW**：ELR 成员只能来自「上一刻的 ISR ∪ 上一刻的 ELR」。ISR 成员的定义就是追上了 HW（2.3 的加回条件），所以从 ISR 移入 ELR 的副本必然持有全部已提交数据。注意 controller **并不逐条核对 offset**——不变量是结构性推导，不是运行时检查；
3. **unclean shutdown 的副本被排除**：非正常关闭的 broker 可能丢 page cache、可能处于截断中间态，不能信任其数据完整性。

另外两条运维语义：ISR 恢复到 ≥ minISR 时 ELR 清空（不再需要候补）；`lastKnownElr` 记录「最后一个已知 leader」，供 `canElectLastKnownLeader` 在 ISR/ELR 都空时做「平衡恢复」——让原 leader 优先回来，避免数据最全的副本反而落选。

**平衡恢复是一条独立的第三恢复路径，且不受 unclean 开关约束**：`canElectLastKnownLeader` 的条件只有 ELR 启用 + `useLastKnownLeaderInBalancedRecovery`（默认 true）+ ISR/ELR 均空 + `lastKnownElr` 恰好 1 个成员且该 broker 存活合格（`isAcceptableLeader`），**不检查 `unclean.leader.election.enable`**。命中后 `electAnyLeader` 返回 `ElectionResult(partition.lastKnownElr[0], true)`——第二个参数 `true` 即 unclean 标记，走 5.3 的 `tryElection` unclean 分支：ISR 强制设为 {新 leader}、标记 `RECOVERING`。所以「unclean=false 且 ISR/ELR 均空必无 leader」有一个例外：**原 leader 活着回来时，可经平衡恢复自动当选**（本质仍是一次被标记为 unclean 的选举，只是候选人是数据最全的原 leader，实际丢失风险极低）。

**选举衔接**：ISR 为空时 `isValidNewLeader` 放行 ELR 成员；`tryElection` 选中 ELR 成员后把它提升为 ISR={新 leader}，并从 ELR 移除。整个过程**不是 unclean**（`record.isr() == null` 的 clean 选举分支），因为数据安全性已由不变量 2 保证。

### 5.5 边界与选型

- **ELR 不是万能的**：如果所有副本都 unclean shutdown（如整 AZ 断电），ELR 也会被清空，此时仍回到「等恢复 or unclean」的老问题——唯一例外是原 leader 活着回来且 `lastKnownElr` 恰存它一个，可经平衡恢复自动当选（5.4，unclean 标记路径，不受 unclean 开关约束）。ELR 解决的是「副本逐个失效、但始终有干净副本活着」的常见情形。
- ELR 与 minISR 的关系：minISR 决定「何时开始记 ELR」（ISR < minISR 才记），也决定写入准入；ELR 决定「ISR 空了谁来当 leader」。两者正交。
- 选型口径：**4.1+ 新集群保持 ELR 默认开启 + unclean=false**，可以在不牺牲一致性的前提下显著缩小不可用窗口；仍在用「unclean=true 保可用性」的旧方案应重新评估。controller 选举与 AlterPartition 的完整链路见 [kraft-and-controller.md](kraft-and-controller.md)。
- 追问方向：ELR 和 unclean 选举都能「ISR 空了选 leader」，区别是什么？（ELR 有数据完整性保证、是 clean 选举；unclean 无保证、显式标记数据丢失风险。）

---

## 6. acks × min.insync.replicas：写入可用性矩阵

### 6.1 结论

`acks` 是 **producer 端**参数，决定「等多久算成功」；`min.insync.replicas`（minISR）是 **broker/topic 端**参数，决定「ISR 至少几个才允许 acks=all 写入」。两者只通过 acks=all 发生关系：**minISR 对 acks=0/1 完全无效**。

### 6.2 行为矩阵（RF=3）

| acks | minISR | 成功条件 | 挂 1 台（ISR=2） | 挂 2 台（ISR=1） | 持久性 |
| --- | --- | --- | --- | --- | --- |
| 0 | 任意 | 发出即「成功」，不等响应 | 无感 | 无感 | 最弱：leader 没落盘也可能「成功」 |
| 1 | 任意（无效） | leader 本地 append 即响应 | 正常写 | 正常写 | leader 挂且未复制的尾巴丢 |
| all | 1 | HW 越过该消息；ISR=1 时退化为 leader 本地 | 正常写 | **正常写**（ISR=1≥1） | 挂 2 台时等价 acks=1 |
| all | 2 | HW 越过该消息，且写入时 ISR≥2 | 正常写（ISR=2） | **拒绝写**：NOT_ENOUGH_REPLICAS | 任意单点故障不丢已 ack 数据 |
| all | 3 | 同上，ISR 必须满员 | **拒绝写** | 拒绝写 | 最强但最脆：任何一台抖动都停写 |

两个关键推论：

- **acks=all + minISR=1 的持久性 ≈ acks=1**：ISR 可以合法缩到只剩 leader，此时「全员同步」就是「leader 自己」。minISR=2 才是 acks=all 真正有意义的下限。
- **minISR=2 挂两台时不只是「不可写」**：由 3.2 的 `isUnderMinIsr` 分支，HW 冻结——即使有 acks=1 的写入落盘，消费者也读不到新数据（HW 不前进）。分区表现为「新数据既写不进（acks=all）也读不出」。

### 6.3 机制：两种 NOT_ENOUGH_REPLICAS 错误

**写入前检查**（`Partition#appendRecordsToLeader`）：

```scala
val minIsr = effectiveMinIsr(leaderLog)
val inSyncSize = partitionState.isr.size
// Avoid writing to leader if there are not enough insync replicas to make it safe
if (inSyncSize < minIsr && requiredAcks == -1) {
  throw new NotEnoughReplicasException(s"The size of the current ISR : $inSyncSize " +
    s"is insufficient to satisfy the min.isr requirement of $minIsr for partition $topicPartition, ...")
}
```

对应错误 `NOT_ENOUGH_REPLICAS`：**数据根本没写**，可安全重试。minISR 的生效值（`Partition#effectiveMinIsr`）：

```scala
private def effectiveMinIsr(leaderLog: UnifiedLog): Int = {
    leaderLog.config.minInSyncReplicas.min(remoteReplicasMap.size + 1)
}
```

即 minISR 会被 RF 封顶——RF=2 的 topic 配 minISR=3 实际按 2 生效，不会造成「永远不可写」的配置陷阱。

**写入后检查**（`Partition#checkEnoughReplicasReachOffset`，由 `DelayedProduce#tryComplete` 驱动）：

```scala
if (leaderLog.highWatermark >= requiredOffset) {
  if (minIsr <= curMaximalIsr.size)
    (true, Errors.NONE)
  else
    (true, Errors.NOT_ENOUGH_REPLICAS_AFTER_APPEND)
} else
  (false, Errors.NONE)
```

对应错误 `NOT_ENOUGH_REPLICAS_AFTER_APPEND`：写入时 ISR 还够，数据**已 append 且 HW 已越过目标 offset**，但完成检查（`checkEnoughReplicasReachOffset`）时 ISR 已缩到 minISR 以下。语义是「数据可能已提交，但我不敢向你保证」。注意时序不能反：若 ISR **先**缩到 minISR 以下，`isUnderMinIsr` 会冻结 HW（3.2），HW 到不了目标 offset，请求实际以 `REQUEST_TIMED_OUT` 结束——AFTER_APPEND 只出现在「HW 先到达、完成检查前 ISR 才缩水」的窗口。`DelayedProduce` 构造时给每个分区预置 `REQUEST_TIMED_OUT`，HW 及时到达则清回 NONE；超时未完成就带着超时错误返回。

| 错误 | 数据写了吗 | 可能已提交吗 | producer 行为 |
| --- | --- | --- | --- |
| NOT_ENOUGH_REPLICAS | 没有 | 否 | 可重试错误，重试安全 |
| NOT_ENOUGH_REPLICAS_AFTER_APPEND | 写了 | 可能 | 可重试错误；开启幂等（`enable.idempotence=true`）时 broker 去重，否则可能产生重复 |
| REQUEST_TIMED_OUT | 写了 | 可能 | 同上 |

### 6.4 推荐生产组合与其边界

**RF=3 + minISR=2 + acks=all**（配合 producer 幂等）是事实标准：

- 容忍任意 1 台 broker 故障：ISR=2 仍可写，已 ack 数据至少存在于 2 台，选举不丢数据；
- 挂 2 台：分区停写（NOT_ENOUGH_REPLICAS）、HW 冻结，**这是设计意图**——剩下 1 台时继续写就无法维持「2 副本」承诺；
- 4.1+ ELR 默认开启后，挂 2 台的分区若剩余副本干净，仍能保住 leader 与存量数据的可读性，恢复一台即恢复写入。

可用性账本（RF=3、minISR=2）：

| 故障规模 | 写（acks=all） | 读存量（HW 以下） | 说明 |
| --- | --- | --- | --- |
| 挂 1 台 | 可用 | 可用 | ISR=2 |
| 挂 2 台 | 不可用 | 可用（leader 存活时） | ISR=1 < minISR，HW 冻结 |
| 挂 3 台 | 不可用 | 不可用 | 无 leader；ELR 也救不了全灭 |

### 6.5 边界与追问

- minISR 不是「写入必须等到 minISR 个副本」——acks=all 等的是 **ISR 全员**（HW=min ISR LEO），minISR 只是准入门槛。ISR=3 时要等 3 个，不是 2 个。
- 事务写入还有服务端防御（KIP-890，4.0 起）：transactional produce 在 ISR 不足时的挂起/ fencing 行为更严格，见 [exactly-once-and-transactions.md](exactly-once-and-transactions.md)。
- 防丢配置是一个组合拳（acks、minISR、RF、unclean、幂等、重试），单点调参没有意义，完整清单见 [reliability-and-backlog.md](reliability-and-backlog.md)；acks 在 producer 侧的重试与超时语义见 [producer-and-partitioning.md](producer-and-partitioning.md)。

---

## 7. 边界与排查：URP、ISR 抖动、副本重分配

### 7.1 告警指标：UnderReplicatedPartitions

| 指标（`kafka.server:type=ReplicaManager`） | 含义 | 告警建议 |
| --- | --- | --- |
| `UnderReplicatedPartitions` | ISR ⊊ AR 的分区数（有副本掉队） | >0 持续数分钟即告警；这是复制健康的第一指标 |
| `UnderMinIsrPartitionCount` | ISR < minISR 的分区数 | >0 立即告警：acks=all 已在拒绝写入 |
| `AtMinIsrPartitionCount` | ISR == minISR 的分区数 | 关注：再挂一台就停写 |
| `IsrExpandsPerSec` / `IsrShrinksPerSec` | ISR 加回/踢出速率（`isrExpandRate`/`isrShrinkRate`） | 两者同时持续偏高 = ISR 抖动 |
| `FailedIsrUpdatesPerSec` | AlterPartition 失败速率（`failedIsrUpdatesRate`） | 偏高说明 controller 链路或 epoch 校验有问题 |

命令行核对：

```bash
kafka-topics.sh --bootstrap-server localhost:9092 --describe --under-replicated-partitions
kafka-topics.sh --bootstrap-server localhost:9092 --describe --under-min-isr-partitions
kafka-topics.sh --bootstrap-server localhost:9092 --describe --at-min-isr-partitions
```

### 7.2 ISR 频繁抖动：原因与排查路径

抖动的本质是「副本在 30s 阈值边缘反复横跳」。按出现频率排序：

| 原因 | 机理 | 证据与排查 |
| --- | --- | --- |
| broker GC 停顿 | 长 GC 让 fetch 线程停摆，`lastCaughtUpTimeMs` 超阈值 | GC 日志与 shrink 日志时间点对齐 |
| 磁盘 IO 饱和 | follower 追加慢 / leader 读盘慢，fetch 往返拉长 | iostat、页缓存命中率；混部磁盘尤其常见 |
| 网络 / 跨 AZ | RTT 与带宽不足，一轮 fetch 耗时逼近阈值 | 跨 AZ 流量监控；对照 3.3 的两轮延迟 |
| 复制线程不足 | `num.replica.fetchers=1` 时单线程串行拉所有 leader 分区 | `kafka.server:type=ReplicaFetcherManager,name=MaxLag` 持续偏高 |
| 复制被限流 | 重分配 throttle 生效时 leader 主动回空数据（`ReplicaManager#shouldLeaderThrottle`） | 检查 reassignment throttle 配置是否遗留 |
| 流量尖峰 + 大消息 | 单批 fetch 字节上限（`replica.fetch.max.bytes`）装不下，追赶变慢 | 对照 topic 最大消息与 fetch 配置 |

第一手证据是 leader 的 shrink 日志（2.2），它直接给出落后副本的位点与最后追上时间：

```text
Shrinking ISR from 1,2,3 to 1,2. Leader: (highWatermark: 102400, endOffset: 102450).
Out of sync replicas: (brokerId: 3, endOffset: 101900, lastCaughtUpTimeMs: 1732930000000)
```

`endOffset` 差值大 → 追赶能力问题（磁盘/线程/带宽）；差值小但 `lastCaughtUpTimeMs` 陈旧 → 停顿问题（GC/网络闪断）。

**调参的权衡**：调大 `replica.lag.time.max.ms` 能减少误踢，但代价是「真正故障的副本更晚被移出 ISR」——期间它的 LEO 一直压着 HW（3.2），acks=all 延迟整体升高；调小则抖动加剧。**先修根因（GC/磁盘/带宽），再动阈值**。

### 7.3 副本重分配（reassignment）

扩缩容、换盘、均衡都走 `kafka-reassign-partitions.sh`：

```bash
kafka-reassign-partitions.sh --bootstrap-server localhost:9092 \
  --reassignment-json-file plan.json --execute
kafka-reassign-partitions.sh --bootstrap-server localhost:9092 \
  --reassignment-json-file plan.json --verify
```

机制要点（KRaft 下由 controller 编排元数据变更）：

- 新副本先以「未来副本」身份加入 AR，**不在 ISR**，从 leader 全量追赶；追上 HW 后按 2.3 的条件进 ISR；
- 追赶期间复制流量可加 throttle，避免打垮在线流量（throttle 遗留是 7.2 的抖动原因之一）；
- **移除副本会触发 leader epoch bump**（`PartitionChangeBuilder#triggerLeaderEpochBumpForReplicaReassignmentIfNeeded`），保证旧副本上的任期数据被正确截断；
- 重分配会更换 preferred 副本（新副本列表的首位），但**不会自动把 leadership 切到新的 preferred 副本**；完成后通常配合 `kafka-leader-election.sh --election-type PREFERRED` 恢复负载均衡。

### 7.4 实践清单

- 上线即监控 URP + UnderMinIsr + ISR 伸缩速率三件套；
- RF=3 跨 3 AZ（`broker.rack`），minISR=2，acks=all，producer 开幂等；
- 重分配必须带 throttle、必须 verify 收尾；
- 任何「调大 replica.lag.time.max.ms 止血」的操作都要记录回滚计划——它掩盖的是根因。

---

## 8. 高频追问集

**Q1：HW 为什么需要两轮 fetch 才能更新？**

fetch 请求携带的是 follower **追加本批数据之前**的 LEO。leader 在 fetch#1 时只能把 remote LEO 更新到旧位点，HW=min(LEO) 不动；follower 追加后发起 fetch#2，位点前进，leader 才确认复制完成、推进 HW，并把新 HW 搭响应带回 follower。一轮方案等于假设「发出即复制」，follower 崩溃时 HW 以下数据不安全。证据：`Partition#updateFollowerFetchState` → `maybeIncrementLeaderHW`；`ReplicaFetcherThread#processPartitionData` 的 `fetchOffset == log.logEndOffset` 校验。

**Q2：ISR 可以为空吗？**

分版本回答。无 ELR 时：ISR 收缩至少保留 leader，但 leader 故障后可能「无存活 ISR 成员」，unclean=false 则分区无 leader。4.x 启用 ELR（4.1 新集群默认）后：**ISR 可以被显式写为空集**（`PartitionChangeBuilder#build` 注释 "If ELR is enabled, the ISR is allowed to be empty"），controller 从 ELR 中选出数据完整的新 leader，是 clean 选举、不丢已提交数据。

**Q3：follower 为什么用拉模式而不是推模式？**

四点：follower 自主控制速率形成背压，慢副本不拖垮 leader；leader 无状态，一套 Fetch 路径服务消费者与副本，复用批量与零拷贝；新副本从任意 offset 接入无需 leader 编排；代价是提交多一轮 RTT，而这恰好被 HW 两轮更新协议利用为「复制确认」信号。源码：`AbstractFetcherThread#doWork` = `maybeTruncate` + `maybeFetch`。

**Q4：RF=3、minISR=2，挂两台 broker 会怎样？**

ISR 缩到 1：acks=all 写入在 append 前被拒（`NOT_ENOUGH_REPLICAS`，`Partition#appendRecordsToLeader`）；同时 `maybeIncrementLeaderHW` 的 `isUnderMinIsr` 分支冻结 HW，acks=1 写进去的数据消费者也读不到。存量 HW 以下数据仍可读（leader 存活时）。4.1+ ELR 保住 leader 身份；恢复一台、ISR 回到 2 即恢复写入。这正是「minISR=2 的可用性边界」：容忍 1 台，第 2 台停写。

**Q5：加回 ISR 的条件为什么是追上 HW 而不是 LEO？**

`Partition#isFollowerInSync`：`followerEndOffset >= leaderLog.highWatermark` 且 `>= leaderEpochStartOffset`。用 HW 做门槛保证新成员一定持有全部已提交数据，进 ISR 后不会把 HW 往回拖；若要求追上 LEO，高写入速率下 follower 永远差几条，永远进不了 ISR。踢出条件（30s 没追上 LEO）与加回条件不对称是刻意设计。

**Q6：leader-epoch-checkpoint 存什么？为什么能解决 HW 截断问题？**

存 (epoch, startOffset) 序列，epoch 端点由下一 epoch 的 startOffset 推导（`LeaderEpochFileCache#endOffsetFor`）。重启截断改为「问 leader 我这个 epoch 该到哪为止」（OffsetsForLeaderEpoch），截到 min(本地端点, leader 端点, LEO)。HW 是标量、不携带任期信息，无法区分「HW 滞后」与「数据属于旧任期」；epoch 是 fencing token，旧任期超出边界的数据一律作废，两个经典事故（4.2）都被消除。

**Q7：NOT_ENOUGH_REPLICAS 和 NOT_ENOUGH_REPLICAS_AFTER_APPEND 的区别？**

前者在 append 前检查 ISR < minISR，数据没写，重试绝对安全；后者数据已 append、HW 也到达了目标 offset，但完成检查时 `maximalIsr` 已缩到 minISR 以下（`Partition#checkEnoughReplicasReachOffset`），语义是「可能已提交但不敢保证」。两者都是可重试错误；不开幂等时后者重试可能重复。

**Q8：acks=all 是不是就落盘了？**

不是。acks=all 只保证数据进入 ISR 全员的 page cache（HW 越过该消息），fsync 由 `flush.messages`/`flush.ms` 异步控制且通常不开。持久性依赖「多副本不同时掉电」，全机房断电仍可能丢。详见 [high-performance-and-zero-copy.md](high-performance-and-zero-copy.md)。

**Q9：ELR 和 unclean 选举的区别？**

unclean 从任意存活副本选，明确接受数据丢失（ISR 强制设为 {新 leader}、标记 RECOVERING）；ELR 成员由构造保证「来自旧 ISR/ELR 且非 unclean shutdown」，即持有全部已提交数据，选它是 clean 选举。ELR 把「ISR 空但数据安全」从 unclean 的赌局里拆了出来。

**Q10：ISR 收缩会触发 leader epoch 递增吗？**

4.x（metadata version ≥ 3.6）不会：`triggerLeaderEpochBumpForIsrShrinkIfNeeded` 只在旧 metadata version 下 bump（KAFKA-15021 的历史 workaround）。必然 bump 的是 leader 变更与移除副本的重分配。ISR 变更有自己的版本号 partitionEpoch 做 fencing。

---

## 9. 参考资料

官方文档与 KIP：

- Kafka 官方文档 Replication 章节：https://kafka.apache.org/documentation/#replication
- broker 配置（`replica.lag.time.max.ms`、`num.replica.fetchers`、`unclean.leader.election.enable` 等）：https://kafka.apache.org/documentation/#brokerconfigs
- topic 配置（`min.insync.replicas`）：https://kafka.apache.org/documentation/#topicconfigs
- KIP-101（Leader Epoch 截断）：https://cwiki.apache.org/confluence/display/KAFKA/KIP-101+-+Alter+Replication+Protocol+to+use+Leader+Epoch+rather+than+High+Watermark+for+Truncation
- KIP-279（fetch 响应内分叉检测）：https://cwiki.apache.org/confluence/display/KAFKA/KIP-279%3A+Fix+log+divergence+between+leader+and+follower+after+fast+leader+fail+over
- KIP-966（ELR）：https://cwiki.apache.org/confluence/display/KAFKA/KIP-966%3A+Eligible+Leader+Replicas
- KIP-890（事务服务端防御，4.0）：https://cwiki.apache.org/confluence/display/KAFKA/KIP-890%3A+Transactions+Server+Side+Defense

源码锚点（apache/kafka GitHub `4.1` 分支，均已对照原文核实）：

| 锚点 | 路径 | 本文引用内容 |
| --- | --- | --- |
| `AbstractFetcherThread#doWork/maybeFetch/maybeTruncate` | `core/src/main/scala/kafka/server/AbstractFetcherThread.scala` | 拉取循环、epoch 截断流程 |
| `AbstractFetcherThread#getOffsetTruncationState/truncateOnFetchResponse/truncateToHighWatermark` | 同上 | 截断点计算、KIP-279 分叉处理、HW 降级路径 |
| `ReplicaFetcherThread#processPartitionData/logEndOffset/truncate` | `core/src/main/scala/kafka/server/ReplicaFetcherThread.scala` | fetchOffset=LEO 校验、抄 leader HW |
| `Partition#maybeShrinkIsr/getOutOfSyncReplicas` | `core/src/main/scala/kafka/cluster/Partition.scala` | 踢出条件与日志 |
| `Partition#isFollowerInSync/maybeExpandIsr/isReplicaIsrEligible` | 同上 | 加回条件（HW + epoch 起点）、broker epoch 校验 |
| `Partition#prepareIsrExpand/prepareIsrShrink/submitAlterPartition` | 同上 | 乐观扩容/悲观缩容、AlterPartition 提交 |
| `Partition#updateFollowerFetchState/maybeIncrementLeaderHW` | 同上 | remote LEO 更新、HW=min ISR LEO、isUnderMinIsr 冻结 |
| `Partition#appendRecordsToLeader/effectiveMinIsr/checkEnoughReplicasReachOffset` | 同上 | 两种 NOT_ENOUGH_REPLICAS |
| `Partition#readRecords/lastOffsetForLeaderEpoch` | 同上 | divergingEpoch 检测、epoch 端点查询 |
| `ReplicaManager#startup/fetchMessages` | `core/src/main/scala/kafka/server/ReplicaManager.scala` | isr-expiration 周期（lag/2）、follower 限流 |
| `DelayedProduce#tryComplete/onComplete` | `core/src/main/scala/kafka/server/DelayedProduce.scala` | acks=all 完成判定、REQUEST_TIMED_OUT 预置 |
| `UnifiedLog#read/maybeIncrementHighWatermark` | `storage/src/main/java/org/apache/kafka/storage/internals/log/UnifiedLog.java` | FetchIsolation 三档读上界、HW 单调性 |
| `LeaderEpochFileCache#endOffsetFor/assign/truncateFromStart/truncateFromEnd` | `storage/src/main/java/org/apache/kafka/storage/internals/epoch/LeaderEpochFileCache.java` | epoch 端点推导、缓存维护 |
| `LeaderEpochCheckpointFile`（Formatter） | `storage/src/main/java/org/apache/kafka/storage/internals/checkpoint/LeaderEpochCheckpointFile.java` | 文件格式（版本 0 + 条目数 + "epoch startOffset"） |
| `PartitionChangeBuilder#electAnyLeader/isValidNewLeader/tryElection/canElectLastKnownLeader` | `metadata/src/main/java/org/apache/kafka/controller/PartitionChangeBuilder.java` | 选举顺序、ELR 参选、unclean 代价、平衡恢复条件 |
| `PartitionChangeBuilder#maybePopulateTargetElr/maybeUpdateLastKnownLeader` | 同上 | ELR 三不变量、lastKnownElr |
| `PartitionChangeBuilder#triggerLeaderEpochBumpForIsrShrinkIfNeeded/triggerLeaderEpochBumpForReplicaReassignmentIfNeeded` | 同上 | epoch bump 时机（KAFKA-15021 注） |
| `LeaderEndPoint#buildFetch`（接口） | `server/src/main/java/org/apache/kafka/server/LeaderEndPoint.java` | fetch 请求构造入口 |

未逐行核实项（机制描述基于已核实代码推导，细节以源码为准）：

- `LeaderEndPoint#buildFetch` 的 broker 侧实现类位置（接口签名已核实；`PartitionFetchState` 携带 fetchOffset/currentLeaderEpoch/lastFetchedEpoch 已核实）；
- `Replica` 状态快照中 `lastCaughtUpTimeMs` 的刷新时机（`isCaughtUp` 的调用点已核实，内部实现未逐行读）；
- ELR 启用后集群级 `min.insync.replicas` 传播到 `LogConfig` 的具体链路（broker 侧 `effectiveMinIsr` 读取 `LogConfig` 已核实）；
- 消费者/follower 请求到 `FetchIsolation` 的映射发生在 `KafkaApis` 请求处理层（`UnifiedLog#read` 的三档分支已核实，映射代码未逐行读）。

---

## 附：一页速记

1. **集合**：AR = ISR ∪ OSR；ISR 由 leader 提议、controller 经 AlterPartition 确认；RF 静态、ISR 动态。
2. **伸缩**：踢出 = 30s（`replica.lag.time.max.ms`）没追上 LEO，检查周期 15s；加回 = LEO ≥ leader HW 且 ≥ 当前 epoch 起点。扩容乐观（maximalIsr 含新副本）、缩容悲观。
3. **提交**：HW = min(maximalIsr 各 LEO)；follower fetch 带旧 LEO → leader 更新 remote LEO/HW → 响应带 HW → follower 抄 HW，**两轮**才提交；消费者只读 HW 以下（read_committed 读 LSO 以下）。
4. **截断**：旧版按 HW 截断会丢已 ack 数据、造成已提交数据分叉；KIP-101 用 leader-epoch-checkpoint 的 (epoch, startOffset) 序列按任期端点截断，KIP-279 在 fetch 响应里补分叉检测。
5. **选举**：controller 主导，ISR 优先；unclean=false 宁停不丢；ELR（4.1 默认开）= 旧 ISR/ELR − 新 ISR − unclean shutdown，ISR 空也能 clean 选举。
6. **写入**：minISR 只管 acks=all；RF=3 + minISR=2 + acks=all 容忍挂 1 台，挂 2 台停写且 HW 冻结；NOT_ENOUGH_REPLICAS 没写、AFTER_APPEND 写了但可能不保。
7. **排查**：URP > 0 告警；shrink 日志看 endOffset 差值与 lastCaughtUpTimeMs；抖动先查 GC/磁盘/跨 AZ，再谈阈值；重分配带 throttle、会 bump epoch。
8. **版本**：4.x 仅 KRaft；`replica.lag.max.messages` 0.9 已移除；ISR 收缩不再 bump leader epoch（≥3.6）；ELR 4.0 preview、4.1 新集群默认。

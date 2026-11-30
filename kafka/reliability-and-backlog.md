# Kafka 可靠性工程：防丢、防重与积压治理

> 一句话概括：Kafka 的可靠性不是某个开关，而是一条「生产者确认 → 副本复制 → 消费提交」的责任链——
> 丢消息发生在链条上任何一个「以为成功了其实没成功」的缝隙里，重复消息发生在任何一个「成功了但没记下来」的缝隙里；
> 本篇把这两类缝隙逐个拆开推演，给出防御配置组合、积压排查与治理方案，以及每一项选择背后的代价。

预计阅读时间：大约 70 分钟

所属主题：[Kafka 常见面试题总结](summary.md)

版本基线：Apache Kafka 4.0 ~ 4.4（仅 KRaft，无 ZooKeeper 模式）。文中参数默认值与源码锚点均按 apache/kafka GitHub `4.3.0` tag 源码核实（`ConfigDef` 定义即官方文档配置表的生成来源）；个别无法核实之处在文中明确标注。本篇偏工程实践：重点在场景推演、配置组合、排查步骤与方案权衡，源码只取最关键的几处。

---

## 0. 阅读路线

| 读者 | 建议阅读 | 关注点 |
| --- | --- | --- |
| 初级 / 刚用 Kafka | 第 1 章、第 2 章总表、第 4.1 节、第 9 章 | 消息会在哪丢、防丢配置怎么抄、lag 是什么 |
| 中级 / 日常开发 | 全部，重点 1.4、3.2、4.2、5.1 ~ 5.3、6.3 | 自动提交为什么丢、幂等消费怎么写、积压怎么查怎么处理 |
| 高级 / 准备面试 | 1.3、2.2、3.3、4.1、5.5、7.2、8.2、第 9 章 | ISR 收缩与 min.insync 的关系、lag 两种口径的源码差异、扩分区的顺序边界 |
| 资深 / 做技术选型 | 第 2.3 节、3.2、5.6、6.2、7.4、8.1 | 零丢失的残余风险与对账兜底、延迟消息选型、分区与副本的容量账本 |

目录：

1. 全链路消息丢失：七个丢失点逐个推演
2. 防御配置组合与「零丢失」的代价
3. 重复消息与幂等消费
4. 积压排查：lag 的两种口径与四类根因
5. 积压处理：五种方案与各自的代价
6. 延迟消息、重试与死信队列
7. 容量与分区规划
8. 监控指标与常见故障处置
9. 高频追问集
10. 参考资料

---

## 1. 全链路消息丢失：七个丢失点逐个推演

### 1.1 先建立坐标系：一条消息的完整旅程

**结论**：讨论「丢不丢」之前，必须先明确「成功」在哪一步被宣布。Kafka 链路上有三个关键的「宣布成功」时刻——生产者收到 ack、broker 推进 HW、消费者提交 offset——每一个时刻都可能早于「数据真正安全」。

```mermaid
flowchart LR
    A["业务调用 send()"] --> B["RecordAccumulator<br/>内存攒批"]
    B --> C["Sender 发往 leader"]
    C --> D["leader 写入页缓存"]
    D --> E["follower 拉取复制"]
    E --> F["HW 推进<br/>按 acks 返回 ack"]
    F --> G["消费者 fetch"]
    G --> H["业务处理"]
    H --> I["提交 offset"]
```

七个丢失点分布在这条链上：

| # | 位置 | 丢失点 | 本质 |
| --- | --- | --- | --- |
| ① | 生产者 | `acks=0/1` 下过早确认 | ack 的语义弱于「多副本持久」 |
| ② | 生产者 | 重试耗尽 / 发送超时后业务不处理失败 | 失败被静默吞掉 |
| ③ | 生产者 | 进程退出时 buffer 未发送 | 异步发送的内存数据随进程消失 |
| ④ | broker | unclean leader 选举 | 落后副本上位，已确认数据被截断 |
| ⑤ | broker | 页缓存未刷盘时宕机 | ack 只保证写入内存，不保证落盘 |
| ⑥ | broker | retention 到期删除 | 数据还没被消费就被清理 |
| ⑦ | 消费者 | offset 提交先于 / 脱离处理结果 | 「处理进度」的记录与事实脱节 |

下面按生产者、broker、消费者三段逐个推演。ISR、HW、acks 的复制机制细节见 [replication-and-isr.md](replication-and-isr.md)，发送路径与参数见 [producer-and-partitioning.md](producer-and-partitioning.md)。

### 1.2 生产者侧：三个丢失点

**① acks 语义不足：ack 回来了，数据却没了**

`acks` 决定 leader 在什么时刻返回确认（4.3 默认 `all`，老版本默认 `1`，抄旧配置时要特别注意）：

| acks | 确认时刻 | 丢失窗口 |
| --- | --- | --- |
| `0` | 不等任何响应，发完即认为成功 | 网络丢包、leader 拒收、leader 宕机，全部静默丢失 |
| `1` | leader 写入本地日志（页缓存）即确认 | leader 确认后、follower 拉取前宕机 |
| `all`（`-1`） | 当前 ISR 中所有副本都写入后确认 | ISR 收缩到只剩 leader 时退化为 `acks=1`（见 2.2） |

`acks=1` 的丢失时序推演：

```text
t0  producer 发送消息 m 到 leader（RF=3，ISR={leader, f1, f2}）
t1  leader 把 m 写入页缓存，立即返回 ack（acks=1）
t2  producer 收到 ack，业务认为「发送成功」，继续往下走
t3  leader 所在机器宕机；m 尚未刷盘，f1/f2 也还没来得及拉取 m
t4  controller 把 f1 选为新 leader（f1 在 ISR 中，属于 clean 选举）
t5  m 永久丢失——但生产者的回调里它是成功的
```

注意 t4：这是**正常的 clean 选举**，`unclean.leader.election.enable=false` 挡不住它，因为 f1 确实在 ISR 里。防御只能靠 `acks=all`：让 t1 的确认推迟到 f1/f2 也写入之后，单机宕机就不再丢。

**② 重试耗尽 / 发送超时：失败被静默吞掉**

4.3 默认 `retries=2147483647`（`Integer.MAX_VALUE`），看起来「无限重试」，但真正的总闸门是 `delivery.timeout.ms`（默认 120000）：从批次创建（首条消息入队）起算，攒批 + 发送 + 重试的全部时间超过它，batch 就以 `TimeoutException` 失败。也就是说**重试次数几乎从来不是瓶颈，时间才是**。

失败本身不丢消息——丢的是「失败之后什么都没做」：

```java
// 错误示范：回调只打日志，业务上当这条消息没存在过
producer.send(record, (metadata, e) -> {
    if (e != null) log.error("send failed", e);   // 然后呢？没有然后了
});
```

边界与代价：

- 重试只覆盖**可重试错误**（网络抖动、`NOT_LEADER_OR_FOLLOWER` 等）；`RECORD_TOO_LARGE`、序列化失败这类不可重试错误立即失败，重试多少次都没用。
- `buffer.memory`（默认 32 MB）写满或元数据拿不到时，`send()` 本身会阻塞至 `max.block.ms`（默认 60000）后抛异常——这是另一类「发送失败」，同样需要业务兜底。
- 幂等生产者（`enable.idempotence=true`，3.0+ 默认开启）保证重试不产生重复，但它**不负责把失败的消息救回来**。

实践：关键消息的失败回调必须落库（本地消息表 / 告警 + 人工重发），或者干脆用事务性 outbox 模式把「业务写」和「消息投递」绑定。追问方向：`delivery.timeout.ms`、`request.timeout.ms`、`linger.ms` 三者的约束关系（前者必须 ≥ 后两者之和）。

**③ 进程退出：buffer 里的消息随进程蒸发**

`send()` 是异步的：消息先进 `RecordAccumulator` 攒批（`batch.size` 默认 16 KB，`linger.ms` 默认 5 ms——4.0 起从 0 改为 5，KIP-1030），由 Sender 线程批量发出。如果进程在「已 send、未发出」的窗口里退出：

- `kill -9` / OOM Killer / 容器被强杀：buffer 全丢，没有任何补救机会；
- 正常退出但没调 `producer.close()`：同样丢。

防御：

```java
// 优雅停机：close 会 flush 攒批中的数据并等待发送完成
producer.close(Duration.ofSeconds(30));
```

- JVM 应用注册 shutdown hook 调 `close()`；Spring 的 `KafkaTemplate` 随容器销毁自动关闭；
- K8s 环境给足 `terminationGracePeriodSeconds`，让 close 有时间跑完；
- 对「绝不能丢」的少量消息，`send(...).get()` 同步确认后再继续——用吞吐换确定性。

边界：`close(timeout)` 超时后仍会放弃未完成的 batch；`kill -9` 无解。所以「零丢失」的最后一道防线永远在 Kafka 之外（见 2.3 的对账）。

### 1.3 broker 侧：三个丢失点

**④ unclean leader 选举：落后副本上位**

场景：ISR 全部不可用，只剩一个早已掉出 ISR 的落后副本。此时两条路：

| 选择 | 行为 | 后果 |
| --- | --- | --- |
| `unclean.leader.election.enable=false`（默认） | 分区保持不可用，等 ISR 副本回来 | 可用性受损，数据不丢 |
| `true` | 让落后副本当 leader | 分区恢复可用，但它缺失的那段**已被 ack 的消息永久丢失** |

机制细节：落后副本上位后，它的 LEO 就是新的日志末尾，原 leader 恢复后反而要截断自己的日志向它对齐——丢失是「制度性」的，不是偶发的。

KRaft 下的一个实操细节（4.3 源码 `ReplicationConfigs` 中该配置的文档原文）：**动态**把 `unclean.leader.election.enable` 改成 true 后，要等 controller 的周期性检查（`unclean.leader.election.interval.ms`，默认 5 分钟）才会真正触发选举；想立即生效需执行 `kafka-leader-election.sh --election-type unclean`。故障应急时这 5 分钟的差别很要命。

实践：默认 false 不要动。宁可短暂不可用，也不要静默丢已确认数据——不可用会被监控立刻发现，丢数据可能几天后才被对账发现。

**⑤ 页缓存未刷盘：acks=all 也不等于落盘**

这是最容易被误解的一点：**`acks=all` 保证的是「ISR 所有副本都写入了日志」，而写入日志 = 写入 OS 页缓存，不是 fsync**。Kafka 默认把刷盘完全交给操作系统：

- `log.flush.interval.messages` 默认 `Long.MAX_VALUE`（4.3 源码 `ServerLogConfigs`，即从不按条数强制刷盘）；
- `log.flush.scheduler.interval.ms` 默认 `Long.MAX_VALUE`（刷盘检查线程基本不工作）。

丢失窗口：消息已 ack、仍在页缓存中，此时**所有持有该消息的副本同时掉电**（整机架断电、同 AZ 断电），数据丢失。RF=3 且副本跨机架分布时，这个概率很低，但不是零。

边界与代价：把 `flush.messages=1` 调成每条 fsync，吞吐会掉一个数量级以上——Kafka 的高吞吐正是建立在「顺序写页缓存 + 批量刷盘」上的（见 [high-performance-and-zero-copy.md](high-performance-and-zero-copy.md)）。工程上的正确姿势是：**用副本数对抗单机故障，用跨机架放置对抗相关性故障，而不是用 fsync 对抗一切**。对「全集群掉电也不能丢」的极端要求，Kafka 不是合适的唯一存储，需要业务侧持久化兜底。

**⑥ retention 到期删除：还没消费就没了**

Kafka 的删除与「是否被消费」**完全无关**——它不知道也不关心哪个 group 消费到哪了。到期就删，消费者再来拉就是 `OFFSET_OUT_OF_RANGE`。

源码证据（`UnifiedLog#deleteRetentionMsBreachedSegments`，4.3.0）：

```java
long startMs = time().milliseconds();
DeletionCondition shouldDelete = (segment, nextSegmentOpt) -> {
    if (startMs < segment.largestTimestamp()) {
        futureTimestampLogger.warn("{} contains future timestamp(s), making it ineligible to be deleted", segment);
    }
    boolean delete = startMs - segment.largestTimestamp() > retentionMs;
    return delete;
};
```

三个容易答错的边界：

1. **删除以 segment 为粒度**（`segment.bytes` 默认 1 GB），判断依据是 segment 内**最大消息时间戳**。所以「保留 7 天」实际是「至少 7 天，最多 7 天 + 一个 segment 的写入时长」；低流量 topic 的一个 segment 可能攒好几天，数据实际保留远超 7 天。
2. **active segment 受 HW 保护**：`UnifiedLog#deletableSegments` 中 `highWatermark() >= upperBoundOffset` 才允许删除，持续写入的分区 active segment 几乎不会被删；另外未来时间戳的 segment 会被跳过（上面源码里的 warn 分支，时钟漂移故障的伏笔，见 8.2）。
3. 清理是周期性的：`log.retention.check.interval.ms` 默认 300000（5 分钟），不是到点秒删。

默认保留期：`log.retention.hours=168`（7 天，等价 `retention.ms=604800000`，4.3 源码 `LogConfig.DEFAULT_RETENTION_MS`）。

实践：**retention 必须大于「最坏积压时长 + 故障恢复时长」**。消费者停摆一天、retention 只有 6 小时的 topic，恢复之日就是丢数据之时。积压治理（第 4、5 章）因此不只是性能问题，更是可靠性问题。retention 与 segment 的存储细节见 [log-storage-and-index.md](log-storage-and-index.md)。

### 1.4 消费者侧：丢失点⑦的两种形态

**⑦-a 自动提交先于处理：最经典的丢消息姿势**

`enable.auto.commit=true`（默认）时，提交发生在 **`poll()` 内部**，提交的是「上一次 poll 返回到的位置」，与业务处理进度毫无关系。源码证据（`ConsumerCoordinator`，4.3.0）：

```java
// ConsumerCoordinator#poll 的末尾（L575）：每次 poll 顺手检查自动提交
maybeAutoCommitOffsetsAsync(timer.currentTimeMs());

// ConsumerCoordinator#maybeAutoCommitOffsetsAsync：到期就提交
public void maybeAutoCommitOffsetsAsync(long now) {
    if (autoCommitEnabled) {
        nextAutoCommitTimer.update(now);
        if (nextAutoCommitTimer.isExpired()) {
            nextAutoCommitTimer.reset(autoCommitIntervalMs);   // auto.commit.interval.ms 默认 5000
            autoCommitOffsetsAsync();
        }
    }
}

// ConsumerCoordinator#autoCommitOffsetsAsync：提交的是 allConsumed()
Map<TopicPartition, OffsetAndMetadata> allConsumedOffsets = subscriptions.allConsumed();
```

`subscriptions.allConsumed()` 取的是各分区的 **position**（下一次要 fetch 的 offset = 上次 poll 返回的最后一条 + 1）。推演：

```text
t0  poll() 返回 500 条（max.poll.records 默认 500），position 推进到 1500
t1  业务处理到第 200 条时，距上次自动提交已过 5s
t2  下一次 poll()（或 close()）触发自动提交，提交 offset=1500
t3  进程 crash；重启后从 1500 开始消费
t4  第 201 ~ 500 条（300 条）从未被处理成功，却永远不会再被投递 —— 丢失
```

注意两个加重因素：`max.poll.records=500` 让单次「提交领先处理」的缺口可能很大；`close()` 时也会同步自动提交一次，「优雅停机」反而把未处理完的位置钉死了。

**⑦-b 处理失败但 offset 已提交**

手动提交也可能丢：捕获异常后继续走提交逻辑、异步提交失败被忽略、先提交后处理。这类丢失的共性是**提交动作与处理结果脱钩**。

防御（结论先行）：

```java
props.put(ConsumerConfig.ENABLE_AUTO_COMMIT_CONFIG, false);

while (running) {
    ConsumerRecords<String, String> records = consumer.poll(Duration.ofMillis(500));
    for (ConsumerRecord<String, String> record : records) {
        process(record);          // 处理失败就抛出去 / 走重试，绝不带着失败往下提交
    }
    consumer.commitSync();        // 整批处理成功后才提交
}
```

边界：这样写把语义从 at-most-once 拉回 **at-least-once**——「处理成功但提交前 crash」的窗口变成重复消费，必须配幂等（第 3 章）。更细的粒度（逐条提交、按分区提交、offset 存业务库）见 [consumer-and-rebalance.md](consumer-and-rebalance.md)。

---

## 2. 防御配置组合与「零丢失」的代价

### 2.1 防御配置总表

把第 1 章的七个丢失点映射成一张可抄的配置表（默认值均按 4.3.0 源码核实）：

| 环节 | 配置 | 4.3 默认值 | 防丢推荐值 | 堵住的丢失点 |
| --- | --- | --- | --- | --- |
| 生产者 | `acks` | `all` | `all`（显式写上，防旧配置回退） | ① |
| 生产者 | `enable.idempotence` | `true` | `true` | 重试导致的重复（第 3 章） |
| 生产者 | `retries` | `2147483647` | 保持默认 | 瞬时故障 |
| 生产者 | `delivery.timeout.ms` | `120000` | 按业务容忍度调，失败必须兜底 | ② |
| 生产者 | `max.in.flight.requests.per.connection` | `5` | ≤ 5（幂等开启时保证重试不乱序） | 重试乱序 |
| 生产者 | 优雅停机 `close(timeout)` | — | shutdown hook / 容器优雅退出 | ③ |
| broker/topic | `replication.factor` | `1`（`default.replication.factor`） | **3** | ④⑤ 的前提 |
| topic | `min.insync.replicas` | `1` | **2** | ①（ISR 收缩退化） |
| broker | `unclean.leader.election.enable` | `false` | `false` | ④ |
| broker | `log.flush.*` | 基本不强制刷盘 | 保持默认，靠副本 + 跨机架 | ⑤（残余风险见 2.3） |
| topic | `retention.ms` | `604800000`（7 天） | > 最坏积压 + 恢复时长 | ⑥ |
| 消费者 | `enable.auto.commit` | `true` | **`false`** | ⑦-a |
| 消费者 | 提交时机 | — | 处理成功后 `commitSync` | ⑦-b |
| 消费者 | `auto.offset.reset` | `latest` | 关键链路用 `earliest` + 告警 | offset 失效后跳过数据 |

一句话记忆：**RF=3 + min.insync=2 + acks=all + 幂等 + 处理后手动提交 + unclean=false**，再叠加「失败兜底、优雅停机、retention 覆盖积压」三个工程动作。

### 2.2 关键机制：为什么 acks=all 还必须配 min.insync.replicas

**结论**：`acks=all` 的「all」是**当前 ISR 的全部**，不是 RF 的全部。ISR 是动态收缩的，不配 `min.insync.replicas`，`acks=all` 会在最需要它的时候悄悄退化成 `acks=1`。

推演：RF=3，两个 follower 因 GC / 网络抖动超过 `replica.lag.time.max.ms`（默认 30000）被踢出 ISR：

```text
ISR 从 {leader, f1, f2} 收缩为 {leader}
此时 acks=all 只需 leader 自己写入即确认 —— 语义上等价于 acks=1
leader 宕机 → 若 f1 恢复后以 unclean 方式上位（或数据未复制）→ 丢
```

`min.insync.replicas=2` 的作用：ISR 成员数 < 2 时，`acks=all` 的写入直接抛 `NotEnoughReplicasException`，**拒绝写入而不是降级确认**。它把「静默丢数据」换成了「显式不可写」。

边界与代价（这是面试深挖点）：

- RF=3 + min.insync=2：容忍 1 个副本故障仍可写；挂 2 个则生产停摆。**这是用可用性换持久性的显式交易**。
- min.insync=3（等于 RF）：任何一个副本抖动都停写，生产上几乎没人这么配。
- min.insync=1（默认）：等于没配，acks=all 随时可能退化。
- 4.x 的 ELR（Eligible Leader Replicas，KIP-966）在「ISR 全灭但副本数据其实够新」的场景下提供了更细的恢复手段，与 min.insync 的交互见 [replication-and-isr.md](replication-and-isr.md)。

### 2.3 「零丢失」的代价与残余风险

**结论**：工程上不存在绝对的零丢失，只有「把丢失概率压到业务可接受 + 用对账兜底」。把上面全套配置打开后，仍然存在的残余风险：

| 残余风险 | 为什么配置挡不住 | 兜底手段 |
| --- | --- | --- |
| 全副本同时掉电，页缓存未刷盘 | ack 语义只到页缓存（1.3-⑤） | 跨机架/跨 AZ 放置降低相关性；极端要求走业务库持久化 |
| `kill -9` 时 buffer 未发送 | 进程内存无法优雅释放 | 关键消息同步确认 / 本地消息表 |
| retention 到期、offset 失效 | 删除与消费进度无关 | retention 覆盖最坏积压；lag 告警 |
| 磁盘静默损坏、客户端 bug | 超出协议保证范围 | 端到端对账 |
| 失败回调被吞 | 纯业务代码问题 | code review + 发送失败指标告警 |

代价清单（防丢不是免费的）：

- **吞吐与延迟**：`acks=all` 每条消息要等 ISR 复制往返，P99 延迟上升；跨 AZ 复制更明显。
- **可用性**：min.insync=2 在副本抖动时拒绝写入，生产端要能处理 `NotEnoughReplicasException`（重试 + 降级预案）。
- **重复窗口**：处理后提交把丢失窗口换成重复窗口，幂等成为必选项（第 3 章）。
- **运维复杂度**：retention、lag、ISR 都要进监控（第 8 章）。

实践：对资金类链路，标准答案是「Kafka 尽力不丢 + 业务落库为准 + T+1 对账补偿」，而不是宣称 Kafka 零丢失。追问方向：如果面试官追问「acks=all + min.insync=2 到底丢不丢」，期望你把 2.2 的 ISR 退化和 1.3 的页缓存窗口都讲出来。

---

## 3. 重复消息与幂等消费

### 3.1 重复的三个来源

**结论**：防丢配置把系统推向 at-least-once，重复是它的影子。Kafka 只在「Kafka 内部」提供 exactly-once（幂等 + 事务），消息一旦落到数据库、外部接口，语义立刻退回 at-least-once，**业务幂等是绕不开的最后一环**。

| 来源 | 场景推演 | Kafka 层面能否解决 |
| --- | --- | --- |
| 生产者重试 | broker 已写入但 ack 在网络中丢失 → producer 重发 → 两条相同消息 | 能：幂等生产者（PID + 序列号去重），见 [exactly-once-and-transactions.md](exactly-once-and-transactions.md) |
| 消费者重处理 | 处理成功 → 提交前 crash / rebalance 收回分区 / commit 失败 → 换个实例从旧 offset 再来一遍 | 不能：这是 at-least-once 的定义本身 |
| 事务边界 | Kafka→Kafka 事务可 exactly-once；Kafka→DB 无分布式事务，DB 写成功但 offset 提交失败仍会重放 | 不能：跨系统只能业务幂等 |

消费者重处理的一个隐蔽入口：rebalance 时 `ConsumerCoordinator#onJoinPrepare` 会尝试自动提交一次，但**提交失败（超时、非可重试错误）时照样继续 join**（4.3 源码中该分支只打日志不阻断）——分区被收回、offset 没提交成功，新 owner 必然重放。所以「rebalance 频繁 = 重复增多」，rebalance 治理见 [consumer-and-rebalance.md](consumer-and-rebalance.md)。

### 3.2 业务幂等四模式与选型

**结论**：幂等的本质是「给消息一个业务唯一标识，让第二次执行产生不了第二次效果」。四种主流模式：

| 模式 | 做法 | 一致性 | 代价 | 适用 |
| --- | --- | --- | --- | --- |
| 唯一键约束 | 业务表对消息唯一键建 unique index，重复插入直接冲突忽略 | 强（DB 保证） | 需要天然唯一键；冲突处理要写对 | 订单创建、流水入账 |
| 去重表 | 独立去重表存 `msg_id`，**与业务操作同一个本地事务** | 强 | 多一张表、多一次写；去重表要定期清理 | 无天然唯一键的通用场景 |
| Redis SETNX | `SET msg_id NX EX ttl`，成功才处理 | 弱（见下方窗口） | 极快；但 Redis 与业务非原子 | 高吞吐、可容忍极小概率窗口 |
| 状态机 | `UPDATE ... SET status=新 WHERE id=? AND status=旧`，影响行数为 0 即跳过 | 强 | 只适用于有状态流转的业务 | 订单状态推进、审批流 |

去重表的关键在「同事务」——这是它和 Redis 方案的本质区别：

```sql
BEGIN;
INSERT INTO dedup(msg_id) VALUES ('order-1001-paid');   -- 唯一键，重复则整个事务回滚
UPDATE account SET balance = balance + 100 WHERE user_id = 42;
COMMIT;
```

重复消息第二次到达时，`INSERT` 冲突 → 事务回滚 → 业务更新也没发生 → 天然幂等。**如果去重表和业务库不是同一个库、不在同一个事务里，这个保证就塌了**，退化成 Redis 方案的弱一致。

Redis SETNX 的失败窗口（面试深挖点）：

```text
t0  SETNX msg_id 成功（占坑）
t1  业务处理前进程 crash
t2  消息重投，SETNX 失败（坑还在）→ 判定「已处理」→ 跳过
t3  实际上从未处理成功 —— 重复问题变成了丢失问题
```

所以 Redis 方案要么接受这个窗口（配 TTL + 对账），要么改成两段式（占坑 → 处理 → 置完成标记，重投时检查完成标记而非占坑标记），复杂度立刻上来。**选型结论：钱相关的用 DB 同事务，流量相关的用 Redis，有状态流转的用状态机，天然幂等的操作（覆盖写、set）什么都不用做。**

### 3.3 提交时机矩阵：一张表看清语义

| 提交策略 | 语义 | 丢失窗口 | 重复窗口 |
| --- | --- | --- | --- |
| 自动提交（默认） | 介于两者之间，偏 at-most-once | poll 返回后、处理完成前 crash | 提交间隔内处理完但未提交 |
| 先提交后处理 | at-most-once | 提交后、处理前 crash | 无 |
| 先处理后提交 | at-least-once | 无（处理失败不提交） | 处理完、提交前 crash |
| offset 与业务同库同事务 | 效果上 exactly-once | 无 | 无（重放时 offset 与业务状态一致） |

第四种是把 offset 当业务数据存进同一个 DB 事务，消费时从库里读 offset 并 `seek()`——代价是放弃 Kafka 的组管理便利性，适合消费端本来就有强事务诉求的场景。追问方向：为什么 Kafka 事务（`read_committed`）解决不了 Kafka→DB 的 exactly-once？因为事务协调器管不到你的数据库。

---

## 4. 积压排查：lag 的两种口径与四类根因

### 4.1 lag 的定义：运维口径与客户端口径并不相同

**结论**：「lag = 末尾 offset − 已提交 offset」是对的，但「末尾 offset」在两个常用工具里取值不同，源码层面可以精确区分——这是排查时最容易被忽略的口径差。

**运维口径：`kafka-consumer-groups.sh --describe`**

```bash
kafka-consumer-groups.sh --bootstrap-server broker1:9092 \
  --describe --group order-service
```

```text
GROUP          TOPIC   PARTITION  CURRENT-OFFSET  LOG-END-OFFSET  LAG    CONSUMER-ID     HOST         CLIENT-ID
order-service  orders  0          1002300         1052300         50000  consumer-1-xxx  /10.0.0.11   consumer-1
order-service  orders  1          1049800         1050000         200    consumer-2-xxx  /10.0.0.12   consumer-2
order-service  orders  2          980000          1051000         71000  -               -            -
```

解读：

- `LAG = LOG-END-OFFSET − CURRENT-OFFSET`（已提交 offset）；
- **列名叫 LOG-END-OFFSET，但通常并不是 LEO**。该值来自 `ListOffsets(LATEST)`，broker 端按隔离级别取值（`Partition#fetchOffsetForTimestamp`，4.3.0）：

```scala
val lastFetchableOffset = isolationLevel match {
  case Some(IsolationLevel.READ_COMMITTED)   => localLog.lastStableOffset   // LSO
  case Some(IsolationLevel.READ_UNCOMMITTED) => localLog.highWatermark      // HW
  case None                                  => localLog.logEndOffset       // LEO（内部请求）
}
// LATEST_TIMESTAMP 分支直接返回 lastFetchableOffset
```

`ListOffsetsOptions` 的默认隔离级别是 `READ_UNCOMMITTED`（无参构造），而该工具没有隔离级别开关——`OffsetsUtils#getLogEndOffsets` 固定用 `OffsetSpec.latest()` + 默认 options，所以**工具口径的 LAG = HW − committed**，不含未提交事务的消息。要 LSO 口径需自行用 Admin API：`listOffsets(offsetSpecs, new ListOffsetsOptions(IsolationLevel.READ_COMMITTED))`（offsetSpecs 为逐分区的 `OffsetSpec.latest()` 映射）。HW 与 LEO 之间隔着「已写入 leader 但未被 ISR 全部确认」的数据，正常情况下差值很小，但复制抖动时会放大。

- `CONSUMER-ID` 为 `-`：该分区当前没有活跃消费者——要么 group 成员数少于分区数，要么正在 rebalance。上例分区 2 就是这种状态，71000 的 lag 没人消费。

**客户端口径：`records-lag` / `records-lag-max`（consumer-fetch-manager-metrics 组）**

`records-lag-max` 是该消费者所有分区 lag 的最大值，计算逻辑在 `SubscriptionState#partitionLag`（4.3.0）：

```java
} else if (isolationLevel == IsolationLevel.READ_COMMITTED) {
    return topicPartitionState.lastStableOffset - topicPartitionState.position.offset;
} else {
    return topicPartitionState.highWatermark - topicPartitionState.position.offset;
}
```

注意减数是 **position（fetch 位置）**，不是 committed offset。position ≥ committed（拉取了还没提交的部分），所以：

```text
客户端 records-lag = HW − position        （还差多少没拉回来）
运维 LAG          = HW − committed       （还差多少没处理完并记账）
运维 LAG − 客户端 lag = 已拉取未提交的量   （处理中的在途数据）
```

实践：两个口径一起看。客户端 lag 小而运维 LAG 大 → 数据拉回来了但处理/提交慢；两者都大 → 消费能力整体不足。`records-lag-max` 的另一个坑：它只反映**这个消费者实例被分配到的分区**，实例没分到的热分区它看不见——全局视角必须用 consumer-groups 工具或外部 lag exporter。

### 4.2 四类根因：先分类，再动手

**结论**：积压是症状不是病。不分类就扩容，一半的情况会白忙。四类根因的判别特征：

| 根因 | lag 形态 | 关键佐证指标 | 典型诱因 |
| --- | --- | --- | --- |
| 生产突增 | 所有分区均匀上涨 | `MessagesInPerSec` 陡增，消费速率不变 | 大促、上游补数、批量任务 |
| 消费变慢 | 所有分区上涨，消费速率下降 | `records-consumed-rate` 下降、poll 间隔拉长、下游 RT 上升 | 下游 DB 慢查询、外部接口超时、单条处理变重 |
| rebalance 风暴 | 锯齿状：涨一段、消一段、再涨 | 客户端日志频繁 `Successfully joined group`，generation 递增 | 处理超过 `max.poll.interval.ms`（默认 300000）被踢、心跳超时、频繁发布扩缩容 |
| 分区倾斜 | 个别分区 lag 独大，其余正常 | 单分区 LAG 占比 > 80%，key 分布不均 | 热点 key（大商家、爆款）、分区数与 key 空间不匹配 |

排查流程：

```mermaid
flowchart TD
    A["发现 LAG 上涨"] --> B{"kafka-consumer-groups.sh --describe<br/>lag 分布均匀还是集中?"}
    B -- 集中个别分区 --> C["分区倾斜: 查 key 分布<br/>热点 key 拆分 / 本地聚合"]
    B -- 均匀 --> D{"消费速率 records-consumed-rate<br/>相比基线下降了吗?"}
    D -- 下降 --> E{"客户端日志有频繁<br/>rebalance / generation 递增?"}
    E -- 有 --> F["rebalance 风暴: 查 max.poll.interval.ms<br/>单批处理时长 / 发布节奏"]
    E -- 没有 --> G["消费变慢:  profile 处理逻辑<br/>查下游 RT / 慢查询 / GC"]
    D -- 没降 --> H["生产突增: 对比 MessagesInPerSec<br/>确认上游, 评估扩容追平"]
```

配套命令与观察点：

```bash
# 1. lag 与消费者分配（先看有没有分区没人消费）
kafka-consumer-groups.sh --bootstrap-server broker1:9092 --describe --group order-service
# 2. group 状态：Stable / PreparingRebalance / CompletingRebalance / Empty / Dead
kafka-consumer-groups.sh --bootstrap-server broker1:9092 --describe --group order-service --state
# 3. 分区 leader / ISR 是否健康（排除 broker 侧问题）
kafka-topics.sh --bootstrap-server broker1:9092 --describe --topic orders
```

rebalance 风暴的机理值得单独说：单批处理时长 > `max.poll.interval.ms` → coordinator 认为消费者死了 → 踢出组 → 分区重分配 → 新 owner 重放未提交消息 → 处理更慢 → 再被踢，形成正反馈。解法是减小 `max.poll.records`、把重活异步化、或调大 `max.poll.interval.ms`（治标）。4.x 的 KIP-848 新组协议（服务端增量再平衡，不再 stop-the-world）能显著缓解，但注意 **4.3 客户端 `group.protocol` 默认仍是 `classic`**（4.3.0 `ConsumerConfig` 源码核实），需要显式切换才生效，详见 [consumer-and-rebalance.md](consumer-and-rebalance.md)。

### 4.3 追平时间估算：先算账再决策

**结论**：追平速度 = 消费速率 − 生产速率，净增速率为正才追得平。

例：积压 1000 万条，生产仍在 1 万条/s，当前消费 2 万条/s：

```text
净追平速率 = 2 − 1 = 1 万条/s → 1000 万 / 1 万 = 1000 s ≈ 17 分钟
扩容 3 倍消费者（分区数足够）→ 消费 6 万条/s → 净 5 万条/s → 200 s ≈ 3.3 分钟
```

这个账决定了方案选择：如果 17 分钟业务可接受，什么都不用做；如果要求 5 分钟内追平，才值得动第 5 章的手段。同时检查 retention：追平前消息会不会先被删（1.3-⑥）——积压治理的第一优先级永远是「别让数据过期」。

---

## 5. 积压处理：五种方案与各自的代价

### 5.1 临时扩容消费者：最朴素，但有硬上限

**结论**：classic 消费协议下，**一个分区同一时刻只能被组内一个消费者消费**，消费者数超过分区数，多出来的实例纯闲置。

- 分区数 12、当前消费者 4 → 扩到 12 有效，扩到 20 浪费 8 个；
- 扩容本身触发 rebalance，短暂停顿（KIP-848 协议下缓解）；
- 追平后记得缩回去，否则空转实例占连接与心跳。

4.2 起生产可用的 Share Groups（KIP-932）打破了「消费者数 ≤ 分区数」的限制，允许多个消费者共享同一分区、按记录确认——积压应急多了一个新选项，机制与限制见 [ecosystem-and-new-features.md](ecosystem-and-new-features.md)。

### 5.2 临时转发 topic：分区数不够时的「借腹生子」

**结论**：原 topic 分区少又不能扩（顺序性约束），就把消费降级为「搬运」：原 group 只做轻量转发到一个 N 倍分区的新 topic，再用 N 倍消费者并行处理。

```mermaid
flowchart LR
    P["上游生产"] --> T1["orders<br/>4 分区"]
    T1 --> F["转发消费者 × 4<br/>只做 send, 不做业务"]
    F --> T2["orders-drain<br/>32 分区"]
    T2 --> W["业务消费者 × 32<br/>真正的处理逻辑"]
```

流程与要点：

1. 新建 `orders-drain`，分区数 = 原分区数 × N（例 4 → 32）；
2. 原 group 的处理逻辑替换为「读一条 → 转发一条」，转发本身要幂等（转发也会重复）；
3. 部署 32 个业务消费者消费新 topic，并行度提升 8 倍；
4. 追平后下线转发链路，业务消费者切回原 topic（注意切换点的 offset 衔接，避免漏消费/重复）。

代价：多一跳的延迟与存储；**key 的分区归属在新 topic 重排，同 key 顺序被破坏**；转发程序成为新的单点，要监控它自己的 lag。适用：分区数少、消费逻辑重、短时间应急；不适用：严格顺序链路。

### 5.3 消费逻辑优化：不动拓扑的提速

**结论**：多数「消费变慢」型积压，瓶颈在单条处理而非并行度，优化处理逻辑比扩容更治本。

| 手段 | 做法 | 边界 |
| --- | --- | --- |
| 批量写下游 | 攒 500 条一次 batch insert / pipeline，代替逐条 RPC | 批内一条失败的处理策略（整批回滚 or 逐条降级） |
| 异步化 | poll 线程只分发，业务丢线程池；按「已完成的最大连续 offset」提交 | 提交窗口管理复杂；线程池满要有背压，不能无界堆积 |
| 分区内并行 | 无顺序要求的消息，分区内再多线程并发 | 有 key 顺序要求的不能用；重复窗口变大 |
| 砍掉非必要动作 | 去掉处理链路里的同步日志落盘、重复查库 | 业务评审 |

异步化的关键约束：**poll 线程必须持续回来 poll**（否则超 `max.poll.interval.ms` 被踢），所以提交不能简单「处理完一条提交一条」，而要维护在途窗口、提交安全水位。这是把第 3 章的提交语义问题复杂化，务必配幂等。

### 5.4 跳过非核心消息：合法的「断尾求生」

**结论**：如果消息可丢（监控打点、过期通知、可重算的统计），直接把 offset 重置到最新，瞬间清零 lag。

```bash
# 先 dry-run 看重置影响，确认后换 --execute
kafka-consumer-groups.sh --bootstrap-server broker1:9092 \
  --group metrics-aggregator --topic app-metrics \
  --reset-offsets --to-latest --dry-run
```

边界：classic 协议下要求 group 内**没有活跃消费者**（先停应用）；重置是不可逆的，跳过的数据只能靠 retention 内的重放找回（`--to-datetime` 可以精确回到某个时间点）。**核心交易链路禁用此方案**——它本质是主动制造第 1 章的丢失点⑥。

### 5.5 扩分区：有效，但顺序性回不去

**结论**：`kafka-topics.sh --alter --partitions` 可以增加分区、提升并行上限，但**分区只能增不能减**，且按 key 路由的消息会破坏顺序。

```bash
kafka-topics.sh --bootstrap-server broker1:9092 \
  --alter --topic orders --partitions 24
```

顺序破坏的机理：默认分区器按 `hash(key) % 分区数` 路由，分区数从 12 变 24 后，同一个 key 的新消息落到与旧消息不同的分区，两个分区各自有序、合起来无序。对「同订单消息必须有序」的链路，扩分区等于引入乱序事故。缓解与替代（自定义分区器、一致性哈希、业务版本号兜底）见 [producer-and-partitioning.md](producer-and-partitioning.md)。

### 5.6 方案对比与决策

| 方案 | 生效速度 | 顺序性 | 额外成本 | 适用 | 主要风险 |
| --- | --- | --- | --- | --- | --- |
| 扩容消费者 | 分钟级 | 保持 | 实例资源 | 分区数有余量 | 超分区数无效；rebalance 停顿 |
| 转发 topic | 十分钟级 | **破坏** | 新 topic + 转发程序 | 分区少、逻辑重、应急 | 多一跳；转发自身积压 |
| 消费逻辑优化 | 小时级（要改代码） | 可保持 | 开发成本 | 消费变慢型 | 异步提交复杂度 |
| 跳过消息 | 秒级 | — | 无 | 可丢的非核心数据 | 数据永久跳过 |
| 扩分区 | 分钟级 | **key 顺序破坏** | 元数据、文件句柄 | 无顺序约束的长期扩容 | 不可回退 |
| Share Groups（4.2+） | 分钟级 | 不保证分区内顺序 | 升级 + 协议切换 | 新版本集群的队列型消费 | 新特性成熟度，见兄弟专题 |

```mermaid
flowchart TD
    A["积压需要快速处理"] --> B{"消息可以丢吗?"}
    B -- 可以 --> C["重置 offset 到 latest"]
    B -- 不行 --> D{"分区数 > 当前消费者数?"}
    D -- 是 --> E["扩容消费者到分区数"]
    D -- 否 --> F{"有 key 顺序约束?"}
    F -- 无 --> G["扩分区 + 扩消费者"]
    F -- 有 --> H["转发 topic 应急<br/>或优化消费逻辑"]
```

---

## 6. 延迟消息、重试与死信队列

### 6.1 为什么 Kafka 没有原生延迟消息

**结论**：不是没做，是日志模型与延迟语义天然冲突。Kafka 分区是 append-only、按 offset 顺序消费的结构；延迟消息要求「按到期时间重新排序投递」，这等于要在顺序日志里做时间维度的随机调度。

具体冲突点：

- 消费者按 offset 单调前进，无法「跳过未到期的、先消费到期的」——offset 语义不允许插队；
- 高吞吐依赖顺序写 + 零拷贝（见 [high-performance-and-zero-copy.md](high-performance-and-zero-copy.md)），按时间重排会引入随机读写与额外索引；
- Kafka 内部确实有时间轮（`TimingWheel`，用于请求超时等 delayed operation），但那是**请求级**的定时，不是暴露给用户的**消息级**延迟——两者不要混为一谈。

对比：RocketMQ 把延迟做成了内部多级调度队列（4.x 固定 18 个延迟级别，5.x 支持任意时间定时消息），代价是额外的存储与调度组件。**这是产品定位差异：Kafka 选择「日志即事实，调度交给外部」。**（RocketMQ 口径为其官方文档常识，非本篇核实范围。）

### 6.2 替代方案对比

| 方案 | 机制 | 精度 | 代价 | 适用 |
| --- | --- | --- | --- | --- |
| 外部调度扫表 | 消息落 DB（含到期时间），定时任务扫描到期记录投 Kafka | 秒~分钟级（扫描周期） | DB 压力、扫描空转；DB 成为事实源 | 延迟种类多、量不大、已有 DB |
| 多级延迟 topic | `delay-5s/30s/5m/30m` 若干 topic，消费者拉到后 sleep 到点再投目标 topic | 级别粒度 | 级别固定；sleep 占消费线程；跨级组合麻烦 | 延迟级别少、量大的重试场景 |
| 独立时间轮服务 | 专门服务内存时间轮（如 Netty `HashedWheelTimer`）+ 持久化兜底，到期投 Kafka | 毫秒~秒级 | 多一个有状态服务；重启恢复要持久化 | 高精度、大规模延迟 |
| 直接选 RocketMQ | 原生延迟/定时消息 | 级别或任意时间 | 换技术栈 | 延迟是核心需求的新系统 |

边界提醒：多级延迟 topic 的「sleep 到点」写法会阻塞 poll 线程，必须控制单批时长不超 `max.poll.interval.ms`，或改用 `pause()`/`seek()` 配合时间判断——否则延迟没做成，先做了个 rebalance 风暴。

### 6.3 重试与死信队列：消费失败的标准工程模式

**结论**：消费失败不该阻塞整个分区，也不该静默丢弃。标准模式是「有限重试 → 转入死信 topic（DLQ）→ 告警 + 人工/补偿介入」。

```mermaid
flowchart LR
    T["orders"] --> C["消费者"]
    C -- 成功 --> OK["提交 offset"]
    C -- 失败, 重试未耗尽 --> R["retry topic<br/>retry-5s / retry-1m / retry-10m"]
    R -- 到期回投 --> T
    C -- 重试耗尽 --> D["orders.DLT 死信"]
    D --> M["告警 + 人工介入<br/>修复后重放"]
```

Spring Kafka 的阻塞式重试 + 死信（`DefaultErrorHandler` + `DeadLetterPublishingRecoverer`）：

```java
@Bean
public DefaultErrorHandler errorHandler(KafkaTemplate<Object, Object> template) {
    // 重试耗尽后发到 <原topic>.DLT，分区号保持
    DeadLetterPublishingRecoverer recoverer = new DeadLetterPublishingRecoverer(template,
        (record, ex) -> new TopicPartition(record.topic() + ".DLT", record.partition()));
    // 间隔 2s，再重试 3 次；仍失败则走 recoverer
    return new DefaultErrorHandler(recoverer, new FixedBackOff(2000L, 3L));
}
```

非阻塞式重试（`@RetryableTopic`，spring-kafka 2.7+）：失败消息发到独立的 retry topic，由独立监听器按退避时间消费，主 topic 不被卡住：

```java
@RetryableTopic(attempts = "4",
    backoff = @Backoff(delay = 2000, multiplier = 2.0),
    dltTopicSuffix = ".DLT")
@KafkaListener(topics = "orders")
public void onMessage(String payload) {
    // 抛异常即进入 retry 链路，耗尽进 DLT
}
```

边界与代价：

- **阻塞式重试占用 poll 线程**：重试总时长必须远小于 `max.poll.interval.ms`，否则重试着就被踢出组了；重试次数多、间隔长的场景必须用非阻塞式。
- 重试破坏顺序：失败消息进 retry topic 后，同 key 的后续消息可能先被处理——有顺序要求的链路要在业务层用版本号/状态机兜底（3.2）。
- **DLQ 不是垃圾桶**：DLT 必须配 lag 告警与处理 SOP，否则「进了死信」等于「丢了但没人知道」。死信重放前要先修复根因，否则重放还是失败。
- 重试与幂等是配套的：重试必然带来重复投递，消费端必须幂等（第 3 章）。

---

## 7. 容量与分区规划

### 7.1 分区数估算：从吞吐倒推，两侧取大

**结论**：分区数不是拍脑袋，是「目标吞吐 ÷ 单分区实测吞吐」，且生产、消费两侧分别算、取较大值。

```text
P = max( T / p_single , T / c_single )

T        : 目标吞吐（MB/s 或 条/s）
p_single : 压测得到的单分区生产吞吐
c_single : 压测得到的单分区消费吞吐（含业务处理）
```

例：目标 60 MB/s，压测单分区生产 15 MB/s、单分区消费（含落库）10 MB/s：

```text
P = max(60/15, 60/10) = max(4, 6) = 6
留 2 倍增长余量 → 12 分区
```

注意 `c_single` 通常远小于 `p_single`（消费带业务逻辑），**消费侧几乎总是决定分区数的那一侧**。压测要用真实消息大小与真实处理逻辑，别用空消费测。

### 7.2 分区过多的代价：为什么不是越多越好

**结论**：分区是 Kafka 的并行单位，也是成本单位。每多一个分区，下面每一项都在涨：

| 代价 | 机制 | 表现 |
| --- | --- | --- |
| 元数据压力 | 每分区在 controller 元数据 / KRaft metadata log 中都有记录与状态机 | topic 数万分区时元数据操作变慢（KRaft 已大幅改善，但非无限） |
| 文件句柄 | 每分区每 segment 至少 3 个文件（log / offset index / time index），× 副本数 × broker 数 | `Too many open files`；需调 ulimit |
| 故障恢复时长 | leader 选举、副本同步按分区进行 | broker 宕机后数千分区重选，恢复分钟级 |
| rebalance 时长 | 分配与迁移的粒度是分区 | 大组 rebalance 秒~十秒级停顿 |
| 端到端延迟 | 分区越多，单分区流量越稀，batch 凑不满靠 `linger.ms` 兜底 | 生产延迟上升 |
| 顺序写退化 | 单 broker 上数千分区交错写，宏观顺序写变微观随机写 | 磁盘吞吐下降（见 [log-storage-and-index.md](log-storage-and-index.md)） |

工程经验：单 broker 数千分区是常见的量级上限（KRaft 把集群元数据上限抬高了很多，但文件句柄、恢复时长、顺序写退化这些**物理代价与元数据协议无关**）。追问「分区是不是越多越好」时，把这张表拍出来即可。

### 7.3 只能增不能减

减分区意味着被裁分区里的数据无处安放（Kafka 不做分区间数据合并），所以 `--alter --partitions` 只接受更大的值。要「缩分区」只能新建 topic 迁移。这决定了**分区数规划要一次想清楚**：宁可初期略多，也别指望事后回收——但「略多」的上限就是 7.2 的代价表。

### 7.4 副本放置与 rack awareness

**结论**：RF=3 的价值取决于副本怎么放。三个副本放同一机架，机架断电就是 1.3-⑤ 的「全副本同时掉电」。

- 给每个 broker 配 `broker.rack`（如 `az-a`/`az-b`/`az-c`），Kafka 的副本分配会尽量把同一分区的副本分散到不同 rack；
- RF=3 跨 3 AZ + min.insync=2：单 AZ 整体故障仍可写，这是「机房级容灾」的标准配置；
- 代价：跨 AZ 复制的网络延迟计入 `acks=all` 的确认路径，跨 AZ 流量在云上还要计费——延迟与成本换容灾等级，按业务定。

---

## 8. 监控指标与常见故障处置

### 8.1 关键指标表

请求处理路径与指标体系的完整展开见 [architecture-and-request-flow.md](architecture-and-request-flow.md)，controller 侧监控见 [kraft-and-controller.md](kraft-and-controller.md)。这里只列可靠性值班最常用的：

| 指标（MBean） | 含义 | 告警建议 |
| --- | --- | --- |
| `kafka.server:type=ReplicaManager,name=UnderReplicatedPartitions` | ISR 不全的分区数 | > 0 持续 5 分钟告警 |
| `kafka.server:type=ReplicaManager,name=UnderMinIsrPartitionCount` | ISR 数低于 min.insync 的分区数 | > 0 立即告警（acks=all 已不可写） |
| `kafka.controller:type=KafkaController,name=OfflinePartitionsCount` | 无 leader 的分区数 | > 0 紧急（读写全断） |
| `kafka.controller:type=KafkaController,name=ActiveControllerCount` | 本 broker 是否活跃 controller | 全集群求和必须 = 1 |
| `kafka.server:type=KafkaRequestHandlerPool,name=RequestHandlerAvgIdlePercent` | IO 线程池空闲率 | < 0.3 告警（请求处理饱和） |
| `kafka.network:type=SocketServer,name=NetworkProcessorAvgIdlePercent` | 网络线程空闲率 | < 0.3 告警 |
| `kafka.server:type=ReplicaManager,name=IsrShrinksPerSec` / `IsrExpandsPerSec` | ISR 收缩/扩张速率 | 持续抖动告警（GC/网络/磁盘的前兆） |
| consumer-fetch-manager-metrics `records-lag-max` | 客户端视角最大分区 lag | 按业务 SLA 定阈值 |
| consumer-groups LAG（外部采集） | 运维视角组级 lag | 同上，且覆盖无主分区 |
| `kafka.server:type=BrokerTopicMetrics,name=MessagesInPerSec` / `BytesInPerSec` | 生产速率 | 突增/突降都要看（突降可能是上游故障） |

ISR 抖动率值得单独强调：它是**最早期的亚健康信号**——GC 停顿、磁盘变慢、网络丢包都会先表现为 ISR 频繁收缩扩张，然后才演变成 UnderReplicated 甚至 Offline。盯着它能把故障消灭在告警链的前端。

### 8.2 四个故障案例：现象 → 定位 → 处置 → 预防

**案例一：磁盘写满**

- 现象：broker 日志目录 offline，`OfflinePartitionsCount` 上升，生产端 `NOT_LEADER_OR_FOLLOWER`。
- 定位：`kafka-log-dirs.sh --describe` 看各目录状态与大小；df 看磁盘水位。
- 处置：紧急调小相关 topic 的 `retention.ms`/`retention.bytes` 触发清理（注意 1.3-⑥：清理是 segment 粒度 + 5 分钟周期，不会立刻见效）；扩盘或迁移副本；恢复后确认 ISR 回齐。
- 预防：磁盘水位 75% 告警；retention 与容量联动规划（7.1）；禁止无 retention 上限的 topic（`retention.ms=-1`）上生产。

**案例二：页缓存污染（冷读拖垮热写）**

- 现象：某 group 开始追溯消费历史数据，broker 磁盘读 IO 飙升，**所有** topic 的生产延迟抖动。
- 定位：`BytesOutPerSec` 突增且远大于 `BytesInPerSec`；iostat 读util 高；追溯 group 的 lag 在快速下降。
- 机理：追溯消费把大量冷数据读进页缓存，挤出热数据页，正常消费也被迫落盘读——页缓存是全局共享资源，一个冷读租户能污染整个 broker（详见 [high-performance-and-zero-copy.md](high-performance-and-zero-copy.md)）。
- 处置：追溯任务限速/暂停；长期方案是把回溯类消费隔离到独立集群或 follower fetch。
- 预防：大流量回溯走审批与限速；监控读写比。

**案例三：GC 停顿引发 ISR 抖动**

- 现象：`IsrShrinksPerSec` 周期性尖刺，伴随生产 P99 毛刺；严重时 follower 被踢、UnderReplicated。
- 定位：broker GC 日志找长停顿（> `replica.lag.time.max.ms` 的停顿必然踢 ISR）；消费者端长 GC 则表现为 session 超时、rebalance 风暴。
- 处置：调 GC（G1/ZGC、控制堆大小——broker 堆通常 6~8 GB 量级即可，**内存大头要留给页缓存**，堆开太大反而劣化）；排查大对象/元数据膨胀。
- 预防：GC 停顿指标与 ISR 抖动率联动告警。

**案例四：时钟漂移**

- 现象：按时间戳查 offset（`offsetsForTimes`）结果错乱；retention 行为异常（该删的不删）。
- 机理与源码证据：`CreateTime` 模式下消息时间戳来自生产者时钟；retention 判断用 segment 最大时间戳，`UnifiedLog#deleteRetentionMsBreachedSegments` 对「未来时间戳」的 segment 直接跳过删除（1.3 引过的 `futureTimestampLogger.warn` 分支）——时钟超前的生产者写出的数据可能**长期不被清理**，撑爆磁盘。
- 处置：全集群 NTP 校时；排查异常时间戳的来源客户端；必要时用 `LogAppendTime` 模式规避客户端时钟影响（代价是失去事件时间语义）。
- 预防：NTP 偏移监控；对时间戳敏感链路评估 `message.timestamp.type`。

---

## 9. 高频追问集

**Q1：如何做到消息零丢失？**

期望答案分三层：① 全链路配置——生产端 `acks=all` + 幂等 + 失败兜底 + 优雅停机，broker 端 RF=3 + `min.insync.replicas=2` + `unclean=false` + retention 覆盖最坏积压，消费端关自动提交、处理成功后提交；② 讲清两个关键机制——acks=all 的 all 是当前 ISR（所以要 min.insync 防退化）、ack 只到页缓存（所以靠副本而非 fsync）；③ 诚实承认残余风险（全副本掉电、kill -9、静默损坏），用业务落库 + 对账兜底。只背配置不讲机制与残余风险的，是背书不是工程。

**Q2：百万级积压如何快速追平？**

期望答案：先算账（净追平速率 = 消费 − 生产，估追平时间）与分类（生产突增/消费变慢/rebalance 风暴/分区倾斜，4.2 的判别表），再选方案：分区有余量就扩消费者（≤ 分区数）；分区不够且无顺序约束就扩分区；有顺序约束就转发 topic 或优化消费逻辑；可丢的非核心数据直接重置 offset。同时强调 retention 风险（追平前别过期）与 rebalance 风暴的识别（扩容反而更慢的常见原因）。加分项：Share Groups（4.2+）打破分区限制。

**Q3：Kafka 怎么做延迟消息？**

期望答案：先说为什么没有——append-only 日志按 offset 顺序消费，与按时间重排投递冲突；再给方案对比——外部调度扫表（精度低、DB 压力）、多级延迟 topic（级别固定、注意别阻塞 poll）、独立时间轮服务（精度高、多一个有状态服务）、核心延迟需求直接选 RocketMQ。加分项：区分 Kafka 内部请求级 TimingWheel 与消息级延迟；重试场景用 retry topic 分级 + DLQ 而不是硬做延迟。

**Q4：分区数是不是越多越好？**

期望答案：不是。先给估算公式 `P = max(T/p_single, T/c_single)`（消费侧通常起决定作用），再列代价：元数据与文件句柄、故障恢复与 rebalance 时长、batch 凑不满推高延迟、多分区交错写让顺序写退化；最后补一刀「只能增不能减」，所以规划要留余量但别过量。

**Q5：acks=all 就绝对不丢了吗？**

期望答案：两个「不」。① ISR 收缩到 1 时 acks=all 退化为 acks=1，必须配 min.insync.replicas=2 把退化变成显式拒写；② all 副本写入的是页缓存，全副本同时掉电仍丢，靠跨机架放置降低相关性。再补 unclean 选举与 retention 两个 broker 侧丢失点，说明 acks 只是链条的一环。

**Q6：幂等生产者和事务能不能替代业务幂等？**

期望答案：不能。幂等生产者只解决「producer→broker 重试重复」；事务只解决 Kafka 内部（含 Kafka→Kafka）的原子性；消息落到 DB/外部接口后，「处理成功但 offset 提交失败」的重放窗口依然存在，必须业务幂等（唯一键/去重表同事务/状态机）。能讲出 Redis SETNX 的「占坑后 crash 变丢失」窗口是加分项。

---

## 10. 参考资料

官方文档（文档站已按版本分路径，入口如下；本篇默认值以 4.3.0 源码 `ConfigDef` 核实，与官方配置表同源）：

- Kafka 官方文档入口：https://kafka.apache.org/documentation/ （配置、设计、运维章节）
- 监控指标口径：官方文档 Operations → Monitoring 章节（https://kafka.apache.org/documentation/#monitoring）
- KIP-932 Share Groups：https://cwiki.apache.org/confluence/display/KAFKA/KIP-932%3A+Queues+for+Kafka
- KIP-848 新消费者组协议：https://cwiki.apache.org/confluence/display/KAFKA/KIP-848%3A+The+Next+Generation+of+the+Consumer+Rebalance+Protocol
- Spring Kafka 错误处理与重试：https://docs.spring.io/spring-kafka/reference/ （Handling Exceptions / Retry Topic 章节）

源码锚点（apache/kafka，`4.3.0` tag，本篇逐一核实）：

| 锚点 | 位置 | 本篇用途 |
| --- | --- | --- |
| `ProducerConfig` 静态定义块 | `clients/.../producer/ProducerConfig.java` | acks=all、幂等默认 true、retries=MAX、delivery.timeout=120s、linger.ms=5 等默认值 |
| `ConsumerConfig` 静态定义块 | `clients/.../consumer/ConsumerConfig.java` | 自动提交、max.poll.*、session.timeout=45s、group.protocol 默认 classic 等 |
| `ServerLogConfigs` / `LogConfig` | `server-common/.../config/ServerLogConfigs.java`、`storage/.../log/LogConfig.java` | min.insync=1、flush 默认不强制、retention 7 天、segment 1GB、清理周期 5 分钟 |
| `ReplicationConfigs` | `server/.../config/ReplicationConfigs.java` | replica.lag.time.max.ms=30s、unclean 默认 false、KRaft 下 unclean 选举周期 5 分钟 |
| `SocketServerConfigs` / `ServerConfigs` | `server/.../network/SocketServerConfigs.java` 等 | num.network.threads=3、queued.max.requests=500、num.io.threads=8 |
| `Partition#fetchOffsetForTimestamp` | `core/.../cluster/Partition.scala`（L1441 起） | ListOffsets LATEST 按隔离级别返回 LSO/HW/LEO —— lag 运维口径 |
| `OffsetsUtils#getLogEndOffsets` / `ListOffsetsOptions` 无参构造 | `tools/.../OffsetsUtils.java`（L223、L231）、`clients/.../admin/ListOffsetsOptions.java`（L30） | consumer-groups 工具无隔离级别开关，固定 read_uncommitted（HW）口径 |
| `ConsumerCoordinator#poll` / `#maybeAutoCommitOffsetsAsync` / `#autoCommitOffsetsAsync` | `clients/.../consumer/internals/ConsumerCoordinator.java`（L575、L1198、L1230） | 自动提交发生在 poll 内、提交 allConsumed() —— 丢失点⑦ |
| `SubscriptionState#partitionLag` | `clients/.../consumer/internals/SubscriptionState.java`（L640） | records-lag = HW/LSO − position —— lag 客户端口径 |
| `FetchCollector#collectFetch` | `clients/.../consumer/internals/FetchCollector.java`（L189） | records-lag 指标的记录点 |
| `UnifiedLog#deleteOldSegments` / `#deleteRetentionMsBreachedSegments` / `#deletableSegments` | `storage/.../log/UnifiedLog.java`（L1967、L2002、L1879） | retention 按 segment 最大时间戳、HW 保护、未来时间戳跳过 |

未验证项说明：`offsets.retention.minutes` 的 4.3 默认值未核实（文中只提配置名不提数值）；RocketMQ 延迟级别为对方官方文档常识，未在本篇核实；单 broker 分区上限为工程经验量级，非官方硬性规定。

---

## 附：一页速记

1. **丢消息 = 「宣布成功」早于「真正安全」**：七个丢失点——acks 不足、失败被吞、buffer 随进程死、unclean 选举、页缓存掉电、retention 到期、提交脱离处理。
2. **防丢口诀**：RF=3 + min.insync=2 + acks=all + 幂等 + 处理后手动提交 + unclean=false；再加失败兜底、优雅停机、retention 覆盖积压。
3. **acks=all 的 all 是当前 ISR**：ISR 收缩到 1 就退化成 acks=1，min.insync=2 把退化变成显式拒写（NotEnoughReplicas）。
4. **ack 只到页缓存**：默认不强制 fsync，靠副本数 + 跨机架对抗故障，不靠刷盘对抗一切；零丢失的尽头是业务对账。
5. **自动提交在 poll 里提交 position**（`ConsumerCoordinator#poll` → `allConsumed()`），与处理进度无关——poll 500 处理 200 就 crash，丢 300。
6. **防丢的代价是重复**：处理后提交 = at-least-once，业务幂等四件套——唯一键、去重表同事务、Redis SETNX（有占坑窗口）、状态机。
7. **lag 两种口径**：工具 LAG = HW − committed（`Partition#fetchOffsetForTimestamp`，read_uncommitted 取 HW）；客户端 records-lag = HW − position（`SubscriptionState#partitionLag`）；差值是在途数据。
8. **积压四根因**：生产突增（均匀涨、消费速率不变）、消费变慢（速率降）、rebalance 风暴（锯齿 + generation 递增）、分区倾斜（单分区独大）。先分类再动手，先算追平账。
9. **积压五方案**：扩消费者（≤ 分区数）、转发 topic（破坏顺序）、优化逻辑（批量/异步）、重置 offset（可丢才行）、扩分区（key 顺序破坏、不可减）；4.2+ Share Groups 打破分区限制。
10. **Kafka 无原生延迟**：append-only 与按时间重排冲突；替代——扫表、多级延迟 topic、时间轮服务、或直接 RocketMQ；消费失败走 retry 分级 + DLQ + 告警。
11. **分区数 = max(目标/单分区生产, 目标/单分区消费) × 余量**；多了贵在元数据、句柄、恢复时长、延迟与顺序写退化；只能增不能减。
12. **值班四指标**：UnderReplicatedPartitions、OfflinePartitionsCount、ActiveControllerCount（集群和=1）、ISR 抖动率（最早的亚健康信号）；磁盘写满、页缓存污染、GC 停顿、时钟漂移各有固定排查套路。
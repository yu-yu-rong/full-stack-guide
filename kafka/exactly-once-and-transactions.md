# Kafka 消息语义：幂等、事务与 Exactly-Once

> 一句话概括：Kafka 的「不重」靠幂等生产者在 broker 端按 `<PID, epoch, sequence>` 去重，「不丢且原子」靠事务把多分区写入与 offset 提交绑进一个两阶段提交；
> 但 Exactly-Once 只在 Kafka 生态内部（Kafka→Kafka）闭环成立，出了 Kafka 边界就必须靠业务幂等或外部协调来兜底。

预计阅读时间：大约 85 分钟

所属主题：[Kafka 常见面试题总结](summary.md)

版本基线：Apache Kafka 4.x（4.0 ~ 4.4，仅 KRaft 模式）。源码锚点按 apache/kafka GitHub `4.0` 分支逐一核实（4.1 ~ 4.4 未逐分支比对，涉及差异处单独注明）；参数默认值以 4.x 源码中的 ConfigDef 定义为准。幂等与事务生产者由 KIP-98 在 0.11 引入；`enable.idempotence` 自 3.0 起默认 `true`（KIP-679）；KIP-890 事务服务端防御的第二阶段（每事务 bump producer epoch，`transaction.version=2`）在 4.0 完成。

---

## 0. 阅读路线

| 读者 | 建议阅读 | 关注点 |
| --- | --- | --- |
| 初级 / 刚接触 Kafka | 第 1 章、第 3 章、第 8 章浅层题 | 三种语义是什么、配置怎么组合、事务 API 怎么写 |
| 中级 / 日常开发 | 全部，重点 2.3 ~ 2.5、4.1 ~ 4.5 | broker 如何去重、两阶段提交与 marker、LSO 与 `read_committed` |
| 高级 / 准备面试 | 2.7、4.6、第 5 章、第 7 章、第 8 章 | 幂等边界、崩溃恢复、KIP-890 僵尸事务防御、挂起事务排查 |
| 资深 / 做技术选型 | 第 6 章、5.5、7.4、第 9 章 | processing vs delivery、Kafka→外部系统的 EOS 方案、事务性能代价 |

目录：

1. 三种消息语义与配置组合
2. 幂等生产者：broker 端如何去重
3. 事务 API 与 consume-transform-produce 实战
4. 事务实现机制：协调器、两阶段提交与 LSO
5. KIP-890（4.0）：每事务 epoch 递增与服务端防御
6. 端到端 Exactly-Once 的边界与选型
7. 边界与排查：超时、挂起事务、fencing
8. 高频追问集
9. 参考资料
10. 附：一页速记

---

## 1. 三种消息语义与配置组合

### 1.1 结论：语义是「端到端」的属性，不是单个组件的属性

| 语义 | 定义 | 典型成因 |
| --- | --- | --- |
| at-most-once | 消息可能丢，绝不重 | 先提交 offset 再处理；producer `acks=0` 或 `retries=0` 且失败即弃 |
| at-least-once | 消息绝不丢，可能重 | 处理成功后才提交 offset，但处理与提交之间崩溃会重放；producer 重试可能写入重复副本 |
| exactly-once | 每条消息对最终状态的影响恰好一次 | Kafka 生态内：幂等 + 事务 + `read_committed`；生态外：还需业务幂等配合 |

两个容易混淆的点：

- **producer 侧的 exactly-once 写入 ≠ 端到端 exactly-once**。幂等生产者只保证「同一条消息在同一个分区里不会被写入两份」，它管不了消费者处理到一半崩溃后的重放。
- **exactly-once processing ≠ exactly-once delivery**。前者是「每条记录对状态/输出的效果只生效一次」，Kafka 可以在自己的闭环里做到；后者是「消息恰好投递一次到任意外部系统」，跨越不可靠网络与异构存储时理论上不可达（两将军问题），只能靠幂等接收方逼近。第 6 章展开。

### 1.2 配置组合速查

以下默认值均核实自 4.0 分支 `ProducerConfig` / `ConsumerConfig` 的 ConfigDef 定义：

| 目标语义 | producer 关键配置 | consumer 关键配置 | 说明 |
| --- | --- | --- | --- |
| at-most-once | `acks=0`（或 `retries=0`），`enable.idempotence=false` | 先 `commitSync` 再处理 | 吞吐最高，丢消息不报错 |
| at-least-once（最常见） | `acks=all`、`retries>0`（默认 `Integer.MAX_VALUE`）、`enable.idempotence=true`（3.0+ 默认） | `enable.auto.commit=false`，处理成功后提交 | 重试可能产生重复，业务侧幂等兜底 |
| exactly-once（Kafka→Kafka） | 上述 + `transactional.id=<稳定唯一 ID>` | `isolation.level=read_committed`（默认是 `read_uncommitted`），offset 走 `sendOffsetsToTransaction` | 多分区写入 + offset 提交原子化 |

幂等开启的硬性约束（`ProducerConfig` 中显式校验，违反且显式开启幂等时抛 `ConfigException`）：

- `max.in.flight.requests.per.connection <= 5`（常量 `MAX_IN_FLIGHT_REQUESTS_PER_CONNECTION_FOR_IDEMPOTENCE = 5`，默认值恰好是 5）；
- `retries > 0`；
- `acks=all`。

一个 3.0+ 的行为细节：如果用户**没有显式**设置 `enable.idempotence`，但设置了与幂等冲突的配置（如 `acks=1`），幂等会被**静默降级关闭**；只有显式设置 `enable.idempotence=true` 且冲突时才抛异常。另外，设置 `transactional.id` 会隐式要求幂等开启（`ProducerConfig`：*"Cannot set a transactional.id without also enabling idempotence"*）。

### 1.3 为什么生产默认是 at-least-once + 业务幂等

- 事务有真实的性能与运维代价（第 6.5 节）：额外 RPC、marker 写入、`read_committed` 的 LSO 阻塞风险。多数业务（日志、埋点、可重算的聚合）对少量重复不敏感。
- 业务幂等（唯一键 upsert、去重表、状态机校验）的实现成本通常低于全链路事务，且能覆盖「Kafka→数据库」这段 Kafka 事务管不到的路径。
- 经验法则：**钱、库存、对外计费这类「重复即事故」的场景才值得上事务；其余场景 at-least-once + 幂等写入是性价比最高的组合**。防丢防重的全景视角见 [reliability-and-backlog.md](reliability-and-backlog.md)。

---

## 2. 幂等生产者：broker 端如何去重

### 2.1 结论

幂等生产者给每条消息编上 `<ProducerId, producerEpoch, sequence>` 三元组，broker 按 `<PID, partition>` 缓存最近 5 个批次的元数据；重试带来的重复批次被识别后**直接返回原始写入的 offset，不再落盘**，乱序批次则抛 `OutOfOrderSequenceException`。

### 2.2 三元组各自防什么

| 标识 | 生成方 | 粒度 | 防御目标 |
| --- | --- | --- | --- |
| ProducerId（PID） | broker 分配（`InitProducerId`） | 每个 producer 会话一个 | 区分不同 producer 实例 |
| producerEpoch | broker 分配，可递增 | 每个 PID 一个，fencing 时 +1 | 僵尸 producer：旧实例拿着过期 epoch 写入会被拒绝 |
| sequence number | producer 客户端 | **每分区独立**，从 0 单调递增，`Integer.MAX_VALUE` 后回绕到 0 | 重试去重与乱序检测 |

关键推论：**sequence 是 per-partition 的**，所以幂等天然只覆盖单分区；PID 在 producer 重启后会重新分配，所以幂等只覆盖单会话。这两条边界是事务存在的直接理由（2.7）。

### 2.3 broker 端状态：ProducerStateManager 与最近 5 批次

每个分区的 leader 用 `ProducerStateManager` 维护 PID → 状态的映射（类注释：*"Maintains a mapping from ProducerIds to metadata about the last appended entries"*）。单个 PID 的状态由 `ProducerStateEntry` 承载，核心是一个**最多保留 5 个批次元数据的双端队列**：

```java
// storage/.../log/ProducerStateEntry.java（4.0 分支）
public static final int NUM_BATCHES_TO_RETAIN = 5;
private final Deque<BatchMetadata> batchMetadata = new ArrayDeque<>();

private void addBatchMetadata(BatchMetadata batch) {
    if (batchMetadata.size() == ProducerStateEntry.NUM_BATCHES_TO_RETAIN) batchMetadata.removeFirst();
    batchMetadata.add(batch);
}
```

`BatchMetadata` 记录一个批次的 `firstSeq / lastSeq / firstOffset / lastOffset / offsetDelta / timestamp`。为什么恰好是 5？因为幂等要求 `max.in.flight <= 5`：同一时刻在途未确认的批次最多 5 个，缓存 5 个就足以覆盖所有可能的重试。`UnifiedLog#analyzeAndValidateProducerState` 里的注释直说了这一点：*"if this is a client produce request, there will be up to 5 batches which could have been duplicated"*。

去重判定是**epoch 相等 + 序列号区间精确匹配**：

```java
// ProducerStateEntry#findDuplicateBatch
public Optional<BatchMetadata> findDuplicateBatch(RecordBatch batch) {
    if (batch.producerEpoch() != producerEpoch) return Optional.empty();
    else return batchWithSequenceRange(batch.baseSequence(), batch.lastSequence());
}

// batchWithSequenceRange：在缓存队列里找 firstSeq、lastSeq 完全相等的批次
```

两个细节值得注意：

- **epoch 变化会清空缓存**（`ProducerStateEntry#maybeUpdateProducerEpoch` 在 epoch 变更时 clear `batchMetadata`）——新 epoch 意味着新会话/新事务，旧批次的去重状态不再有意义。
- 状态会周期性落盘为 producer snapshot 文件（`LogFileUtils.PRODUCER_SNAPSHOT_FILE_SUFFIX = ".snapshot"`），重启后由 `UnifiedLog.rebuildProducerState` 从 snapshot + 尾部日志重建，避免每次重启全量扫描日志。

### 2.4 写入路径：重复批次如何被「原样退回」

`UnifiedLog#appendAsLeader` → `analyzeAndValidateProducerState`（core 模块 `kafka/log/UnifiedLog.scala`，4.0 分支）：

```scala
// 仅对客户端写入做去重；副本同步（REPLICATION）不重复校验
if (origin == AppendOrigin.CLIENT) {
  val maybeLastEntry = producerStateManager.lastEntry(batch.producerId)
  val duplicateBatch = maybeLastEntry.flatMap(_.findDuplicateBatch(batch))
  if (duplicateBatch.isPresent) {
    return (updatedProducers, completedTxns.toList, Some(duplicateBatch.get()))
  }
}
```

命中重复后，`appendAsLeader` 走 `maybeDuplicate` 分支：**不执行 `localLog.append`**，而是把原始批次的 offset/timestamp 填回 `appendInfo` 返回给客户端：

```scala
maybeDuplicate match {
  case Some(duplicate) =>
    appendInfo.setFirstOffset(duplicate.firstOffset)
    appendInfo.setLastOffset(duplicate.lastOffset)
    appendInfo.setLogAppendTime(duplicate.timestamp)
    ...
```

所以重试方拿到的是和第一次成功写入**完全相同的 ack**，日志里只有一份数据。这就是「幂等」的字面含义：同一请求执行多次，效果与一次相同。

```mermaid
flowchart TD
    A["producer 发送批次<br/>PID=7, epoch=0, seq=3..5"] --> B["broker: analyzeAndValidateProducerState"]
    B --> C{"findDuplicateBatch<br/>epoch 相等且 seq 区间命中缓存?"}
    C -- 是 --> D["不落盘，返回原始 offset<br/>（重试拿到相同 ack）"]
    C -- 否 --> E{"checkSequence:<br/>firstSeq == lastSeq + 1?"}
    E -- 是 --> F["localLog.append 落盘<br/>更新 ProducerStateEntry 缓存"]
    E -- 否 --> G["OUT_OF_ORDER_SEQUENCE_NUMBER<br/>客户端重试等待前序批次；真实空洞时<br/>幂等 bump epoch / 事务内进入 abortable 错误态"]
    F --> H["acks=all 等待 ISR 确认<br/>（见 replication-and-isr.md）"]
```

### 2.5 乱序与 epoch 校验：ProducerAppendInfo

`ProducerAppendInfo#maybeValidateDataBatch` 对每个数据批次先查 epoch 再查 sequence（sequence 校验仅对 `AppendOrigin.CLIENT`，offset 提交等协调器写入没有 sequence）：

```java
// ProducerAppendInfo#inSequence：严格连续，允许 Integer.MAX_VALUE → 0 回绕
private boolean inSequence(int lastSeq, int nextSeq) {
    return nextSeq == lastSeq + 1L || (nextSeq == 0 && lastSeq == Integer.MAX_VALUE);
}
```

`checkSequence` 的三种结果：

| 情形 | 结果 |
| --- | --- |
| `firstSeq == lastSeq + 1`（或回绕） | 正常追加 |
| epoch 变了但 `firstSeq != 0` | `OutOfOrderSequenceException`（新 epoch 必须从 0 开始） |
| 同 epoch 但序号不连续 | `OutOfOrderSequenceException` |
| 该 PID 状态已不存在（`NO_PRODUCER_EPOCH`，日志被 retention/DeleteRecords 清掉） | **接受任意 sequence**——状态没了就无从校验，这是幂等的一个隐性边界 |

epoch 校验（`checkProducerEpoch`）：请求 epoch **小于**已见 epoch 时，客户端写入抛 `InvalidProducerEpochException`；副本同步只打 warning。源码注释明确：*"Starting from 2.7, we replaced ProducerFenced error with InvalidProducerEpoch in the producer send response callback ... letting client abort the ongoing transaction and retry"*——即发送路径上的过期 epoch 是**可恢复错误**（abort 当前事务后重试），与 `initTransactions` 阶段的致命 `ProducerFencedException` 区分开（详见 7.3）。

### 2.6 为什么 max.in.flight <= 5 还能保序

直觉上「在途多请求 + 重试」会乱序：批次 1 失败重试时批次 2 可能先到达。幂等协议下这不会破坏顺序，机制是「broker 拒收 + 客户端重试」的配合：

- broker 端 sequence 校验保证**只有连续批次才能落盘**：批次 2 先到达而批次 1 尚未落盘时，broker 返回 `OUT_OF_ORDER_SEQUENCE_NUMBER`；
- 客户端 `TransactionManager#canRetry` 对该错误的处理（4.0 分支核实）：只要该分区还有**未决的前序批次**（`hasUnresolvedSequence`），就重试批次 2，等批次 1 落盘（或重试命中去重、确认早已落盘）后再推进——所以日志顺序严格按 sequence 排列，与到达顺序无关；
- 若确认出现**真实空洞**（没有未决批次可等）：幂等（非事务）producer 会为该分区请求一次 epoch bump（`requestIdempotentEpochBumpForPartition`），sequence 从 0 重新开始，避免复用 `(sequence, epoch)` 对；事务 producer 则进入 **abortable 错误态**——4.0 `TransactionManager#maybeTransitionToErrorState` 的致命清单不含 OOS，不可重试的 `OutOfOrderSequenceException` 须 `abortTransaction`，之后 producer 可继续，并非必须关闭（官方示例保守地选择关闭）；
- 5 的上限把「在途窗口」限制在去重缓存容量（2.3）内，保证任何重试都能被缓存覆盖。

配置细节与分区器交互见 [producer-and-partitioning.md](producer-and-partitioning.md)。

### 2.7 边界：幂等管不到的四件事

| 边界 | 原因 | 补救 |
| --- | --- | --- |
| 跨分区不原子 | sequence 是 per-partition 的，两个分区的写入各自独立成败 | 事务（第 4 章） |
| 跨会话不保证 | 重启后 PID 重新分配，旧 sequence 状态作废；重启前已写入的消息无法被新会话「去重」 | `transactional.id` + `initTransactions` fencing 旧会话；业务层仍需唯一键 |
| 消费侧重放 | producer 幂等管不了 consumer 处理到一半崩溃后的重新消费 | offset 与处理结果原子提交（事务或业务幂等） |
| 状态被清理后 | retention/DeleteRecords 清掉 PID 状态后接受任意 sequence | 无解，属于设计取舍；长间隔写入的 producer 注意 `producer.id.expiration.ms`（默认 24h） |

**追问方向**：幂等能不能替代业务去重表？——不能。它只消除「producer 重试」这一种重复来源，消除不了「consumer 重放」和「producer 重启后重发」。

---

## 3. 事务 API 与 consume-transform-produce 实战

### 3.1 API 一览

`KafkaProducer` 的事务 API（4.0 分支方法签名核实）：

| 方法 | 作用 | 关键行为 |
| --- | --- | --- |
| `initTransactions()` | 注册 `transactional.id`，获取 PID/epoch | 会 fence 同 ID 的旧实例，并恢复/中止上一会话遗留的未完成事务；**每个 producer 生命周期只调一次** |
| `beginTransaction()` | 开启新事务 | 纯客户端本地状态，不发 RPC |
| `send(record, callback)` | 事务内写入 | 首次写入某分区时触发分区注册（TV2 下由服务端隐式完成，见 5.3） |
| `sendOffsetsToTransaction(offsets, consumer.groupMetadata())` | 把消费 offset 纳入事务 | offset 写入 `__consumer_offsets` 但**事务提交后才对组生效** |
| `commitTransaction()` | 提交 | 阻塞到协调器持久化 PrepareCommit；返回成功即结果不可逆（marker 可能还在路上，见 4.3） |
| `abortTransaction()` | 回滚 | 已写入的数据留在日志里，由 `read_committed` 过滤（见 4.5） |

### 3.2 完整可运行示例（4.x API）

场景：从 `orders` 消费，过滤 + 转换后写入 `orders-clean`，消费 offset 与产出原子提交。

```java
import org.apache.kafka.clients.consumer.*;
import org.apache.kafka.clients.producer.*;
import org.apache.kafka.common.TopicPartition;
import org.apache.kafka.common.errors.*;

import java.time.Duration;
import java.util.*;

public class ConsumeTransformProduce {

    public static void main(String[] args) {
        String bootstrap = "localhost:9092";

        Properties pp = new Properties();
        pp.put(ProducerConfig.BOOTSTRAP_SERVERS_CONFIG, bootstrap);
        // 稳定且全局唯一的 transactional.id：同一逻辑任务的所有实例共用一个 ID，
        // 不同逻辑任务必须不同。重启后复用同一 ID 才能 fence 旧会话。
        pp.put(ProducerConfig.TRANSACTIONAL_ID_CONFIG, "orders-etl-task-0");
        pp.put(ProducerConfig.ACKS_CONFIG, "all");
        // enable.idempotence 默认 true（3.0+），transactional.id 已隐式要求幂等
        pp.put(ProducerConfig.KEY_SERIALIZER_CLASS_CONFIG,
                "org.apache.kafka.common.serialization.StringSerializer");
        pp.put(ProducerConfig.VALUE_SERIALIZER_CLASS_CONFIG,
                "org.apache.kafka.common.serialization.StringSerializer");

        Properties cp = new Properties();
        cp.put(ConsumerConfig.BOOTSTRAP_SERVERS_CONFIG, bootstrap);
        cp.put(ConsumerConfig.GROUP_ID_CONFIG, "orders-etl");
        cp.put(ConsumerConfig.ENABLE_AUTO_COMMIT_CONFIG, "false"); // offset 必须走事务
        cp.put(ConsumerConfig.ISOLATION_LEVEL_CONFIG, "read_committed");
        cp.put(ConsumerConfig.AUTO_OFFSET_RESET_CONFIG, "earliest");
        cp.put(ConsumerConfig.KEY_DESERIALIZER_CLASS_CONFIG,
                "org.apache.kafka.common.serialization.StringDeserializer");
        cp.put(ConsumerConfig.VALUE_DESERIALIZER_CLASS_CONFIG,
                "org.apache.kafka.common.serialization.StringDeserializer");

        try (KafkaProducer<String, String> producer = new KafkaProducer<>(pp);
             KafkaConsumer<String, String> consumer = new KafkaConsumer<>(cp)) {

            producer.initTransactions(); // fence 旧实例 + 恢复遗留事务
            consumer.subscribe(List.of("orders"));

            while (true) {
                ConsumerRecords<String, String> records = consumer.poll(Duration.ofMillis(500));
                if (records.isEmpty()) continue;

                try {
                    producer.beginTransaction();
                    Map<TopicPartition, OffsetAndMetadata> offsets = new HashMap<>();
                    for (ConsumerRecord<String, String> r : records) {
                        if (r.value() != null && r.value().startsWith("VALID:")) {
                            producer.send(new ProducerRecord<>("orders-clean",
                                    r.key(), r.value().substring(6)));
                        }
                        // 无论是否产出，消费进度都要提交：next offset = 已处理 offset + 1
                        offsets.put(new TopicPartition(r.topic(), r.partition()),
                                new OffsetAndMetadata(r.offset() + 1));
                    }
                    // offset 提交纳入同一事务：要么「产出 + 进度」都生效，要么都不生效
                    producer.sendOffsetsToTransaction(offsets, consumer.groupMetadata());
                    producer.commitTransaction();
                } catch (ProducerFencedException | OutOfOrderSequenceException e) {
                    // ProducerFencedException 致命：已被新实例 fence，必须退出。
                    // 不可重试的 OutOfOrderSequenceException 在 4.0 中使事务进入 abortable
                    // 错误态（abort 后可继续）；这里与 fenced 一并保守退出，让新实例接管。
                    throw e;
                } catch (InvalidProducerEpochException | InvalidTxnStateException e) {
                    // 可中止：当前事务已失效（超时被 abort / epoch 过期），回滚后继续
                    producer.abortTransaction();
                } catch (KafkaException e) {
                    producer.abortTransaction();
                    throw e; // 未知错误保守退出，避免在坏状态上继续
                }
            }
        }
    }
}
```

运行前提：集群至少 3 个 broker（`transaction.state.log.replication.factor` 默认 3、`transaction.state.log.min.isr` 默认 2，单节点开发环境需显式调低）。

### 3.3 示例背后的三个硬约束

1. **`enable.auto.commit` 必须为 false**。自动提交的 offset 不在事务内，崩溃后会出现「offset 已提交但产出未提交」或反过来的裂缝。offset 提交机制详见 [consumer-and-rebalance.md](consumer-and-rebalance.md)。
2. **`transactional.id` 要稳定且与任务绑定**。它是跨会话 fencing 的锚点：随机 UUID 每次重启都换 ID，旧会话的挂起事务就没人 fence 了（只能等超时）。
3. **一个事务不要跨 poll 批次攒太久**。事务从第一个分区注册开始计时（`transaction.timeout.ms` 默认 60s），攒批过大或处理过慢会被协调器主动 abort（7.1）。

---

## 4. 事务实现机制：协调器、两阶段提交与 LSO

### 4.1 定位协调器：transactional.id → __transaction_state 分区

事务协调器（TransactionCoordinator）不是独立进程，而是**某个 broker 上的一个角色**：它负责 `__transaction_state` 内部 topic 的某些分区，谁领导这些分区谁就是对应事务的协调器。

```scala
// TransactionStateManager#partitionFor
def partitionFor(transactionalId: String): Int =
  Utils.abs(transactionalId.hashCode) % transactionTopicPartitionCount
```

producer 通过 `FindCoordinator` 请求（type=TRANSACTION）定位协调器，请求流程见 [architecture-and-request-flow.md](architecture-and-request-flow.md)。`__transaction_state` 的关键配置（`TransactionLogConfig`，4.0 默认值）：

| 配置 | 默认值 | 说明 |
| --- | --- | --- |
| `transaction.state.log.num.partitions` | 50 | 部署后不可更改（`validateTransactionTopicPartitionCountIsStable` 会抛异常） |
| `transaction.state.log.replication.factor` | 3 | 事务状态本身的持久性 |
| `transaction.state.log.min.isr` | 2 | 写入事务日志强制 `acks=-1`（`TransactionLog.EnforcedRequiredAcks = -1`） |
| `transaction.state.log.segment.bytes` | 100 MB | 刻意调小，加速 compaction 与协调器加载 |
| topic 级强制配置 | compact、`unclean.leader.election.enable=false`、不压缩 | 状态日志只保留每个 transactional.id 的最新状态 |

每条事务状态记录：key = transactional.id，value = 序列化的 `TxnTransitMetadata`（PID、epoch、超时、参与分区集合、状态等）。

### 4.2 事务状态机

`TransactionMetadata` 中定义的状态（4.0 分支核实）：

| 状态 | 含义 |
| --- | --- |
| `Empty` | 已注册 transactional.id，无进行中事务 |
| `Ongoing` | 事务进行中（第一个分区注册时进入，`txnStartTimestamp` 此刻开始计时） |
| `PrepareCommit` / `PrepareAbort` | **两阶段提交的中间态**：决议已持久化到 `__transaction_state`，marker 尚未写完 |
| `CompleteCommit` / `CompleteAbort` | marker 全部写完，事务终结 |
| `PrepareEpochFence` | 新实例注册 / 超时 abort 时的 fencing 中间态 |
| `Dead` | transactional.id 过期删除中的瞬态 |

```mermaid
stateDiagram-v2
    [*] --> Empty: initTransactions
    Empty --> Ongoing: 首个分区注册(prepareAddPartitions)
    Ongoing --> PrepareCommit: EndTxn(COMMIT)，决议写入事务日志
    Ongoing --> PrepareAbort: EndTxn(ABORT) 或超时
    PrepareCommit --> CompleteCommit: 所有分区 marker 写完
    PrepareAbort --> CompleteAbort: 所有分区 marker 写完
    Ongoing --> PrepareEpochFence: 新实例 init 或超时 fence
    PrepareEpochFence --> PrepareAbort: 强制 abort 旧事务
    CompleteCommit --> Ongoing: 下一事务
    CompleteAbort --> Ongoing: 下一事务
    CompleteCommit --> Dead: transactional.id 过期
    CompleteAbort --> Dead: transactional.id 过期
```

状态转换的合法性由 `TransactionMetadata#prepareTransitionTo` 统一校验，非法转换返回 `INVALID_TXN_STATE`。

### 4.3 两阶段提交：commit 的完整时序

以 `commitTransaction()` 为例（`TransactionCoordinator#endTransaction`，4.0 分支）：

**阶段一（prepare）**：协调器把 `Ongoing → PrepareCommit` 的转换通过 `TransactionStateManager#appendTransactionToLog` 写入 `__transaction_state`——本质是一次 `replicaManager.appendRecords`（`origin=COORDINATOR`，强制 `acks=-1`），**等待 ISR 确认后才算决议持久化**。

**阶段二（commit/markers）**：事务日志写入成功的回调里，协调器先 `prepareComplete`，然后**立即给客户端返回成功**，再异步写 marker：

```scala
// TransactionCoordinator#endTransaction 的 sendTxnMarkersCallback（简化）
// we can respond to the client immediately and continue to write the txn markers
// if the log append was successful
responseCallback(Errors.NONE, newPreSendMetadata.producerId, newPreSendMetadata.producerEpoch)
txnMarkerChannelManager.addTxnMarkersToSend(coordinatorEpoch, txnMarkerResult, txnMetadata, newPreSendMetadata)
```

这解释了一个常被误解的点：**`commitTransaction()` 返回成功时，数据分区上的 COMMIT marker 可能还没写完**。但决议已经持久化，结果不可逆转——即使协调器此刻崩溃，新协调器加载到 `PrepareCommit` 也会继续把 marker 写完（4.6）。

```mermaid
sequenceDiagram
    participant P as Producer
    participant TC as TransactionCoordinator<br/>(__transaction_state leader)
    participant D as 数据分区 leader(s)
    participant G as GroupCoordinator<br/>(__consumer_offsets)
    participant C as read_committed Consumer

    P->>TC: InitProducerId(transactional.id)
    TC-->>P: PID + epoch（fence 旧实例）
    P->>P: beginTransaction()（本地）
    P->>D: Produce（事务消息，带 PID/epoch/seq）
    Note over D: TV2：首个 produce 触发服务端<br/>隐式注册分区（KIP-890）
    P->>G: TxnOffsetCommit（offset 纳入事务）
    P->>TC: EndTxn(COMMIT)
    TC->>TC: Ongoing→PrepareCommit<br/>appendTransactionToLog（acks=-1）
    TC-->>P: 提交成功（决议已持久化）
    TC->>D: WriteTxnMarkers(COMMIT control batch)
    TC->>G: WriteTxnMarkers(COMMIT)
    D-->>C: COMMIT marker 落盘 → LSO 前移<br/>事务消息可见
    TC->>TC: 全部 marker 完成 → CompleteCommit<br/>写入事务日志
```

abort 路径对称：`PrepareAbort` → ABORT marker → `CompleteAbort`。**abort 不删除数据**：已写入的事务消息继续留在日志里，只是对 `read_committed` 消费者不可见（4.5）。

### 4.4 marker 投递：TransactionMarkerChannelManager

marker 是特殊的 **control batch**（`RecordBatch` 的 control 标志位），由 `TransactionMarkerChannelManager` 负责投递。它是一个 `InterBrokerSendThread`（线程名 `TxnMarkerSenderThread-<brokerId>`）：

- `addTxnMarkersToSend` → `addTxnMarkersToBrokerQueue`：把参与分区**按 leader 所在 broker 分组**（`metadataCache.getPartitionLeaderEndpoint`），每个 broker 一个 `TxnMarkerQueue`，批量装进 `WriteTxnMarkersRequest` 发送；
- leader 未知的分区进入 `markersQueueForUnknownBroker`，每轮 `generateRequests()` 重新解析；分区已被删除则直接从 `txnMetadata` 移除（避免永远等一个不存在的分区）；
- 每个分区的 marker 写成功后回调 `maybeWriteTxnCompletion`：**当所有参与分区都完成**，才把 `CompleteCommit/CompleteAbort` 写回事务日志（`writeTxnCompletion` → `tryAppendToLog`）；
- 协调器迁出分区时 `removeMarkersForTxnTopicPartition` 清空对应队列，新协调器靠事务日志里的 `Prepare*` 状态接管（4.6）。

对数据分区而言，收到 `WriteTxnMarkers` 后走 `UnifiedLog#appendAsLeader` 追加 control batch，`ProducerAppendInfo#appendEndTxnMarker` 更新 producer 状态并产出一个 `CompletedTxn`——这正是触发 `.txnindex` 更新与 LSO 前移的事件。

### 4.5 LSO 与 read_committed：消费端如何只读「已决」消息

**LSO（Last Stable Offset）的定义**（`UnifiedLog#lastStableOffset` 的注释原文）：*"the first offset such that all lower offsets have been 'decided'"*——LSO 之前的所有消息要么是非事务消息（写入即已决），要么所属事务已收到 COMMIT/ABORT marker。

```scala
// core/.../kafka/log/UnifiedLog.scala（4.0 分支）
def lastStableOffset: Long = {
  firstUnstableOffsetMetadata match {
    case Some(offsetMetadata) if offsetMetadata.messageOffset < highWatermark =>
      offsetMetadata.messageOffset
    case _ => highWatermark
  }
}
```

`firstUnstableOffset` 来自 `ProducerStateManager#firstUnstableOffset`：内部用 `TreeMap<Long, TxnMetadata> ongoingTxns` 按 firstOffset 排序记录所有未决事务，取最小者。每次追加后 `maybeIncrementFirstUnstableOffset` 刷新；事务完成时 `completeTxn` 从 `ongoingTxns` 移除对应条目，LSO 随之前移。**没有未决事务时 LSO = HW；LSO 永远不会超过 HW**。

```text
分区日志（offset →）：
  100   101   102   103   104   105   106   107   108
 [T1-a][T1-b][ 普通 ][T2-a][T1-COMMIT][T2-b][ 普通 ][T2-ABORT][ 普通 ]
                    ↑                          ↑
              firstUnstableOffset=103      HW=109
  LSO = 103（T2 未决，103 起全部不可见）
  T1 已 COMMIT：100、101 可见；T2 若最终 ABORT：103、105 被过滤
```

`read_committed` 的消费路径分两半：

**broker 半边**——fetch 请求按隔离级别选择上界（`UnifiedLog#read`）：

```scala
case FetchIsolation.LOG_END        => localLog.logEndOffsetMetadata   // follower 副本同步
case FetchIsolation.HIGH_WATERMARK => fetchHighWatermarkMetadata      // read_uncommitted
case FetchIsolation.TXN_COMMITTED  => fetchLastStableOffsetMetadata   // read_committed
```

同时从 `.txnindex`（事务索引，每个 segment 一个，`LogFileUtils.TXN_INDEX_FILE_SUFFIX = ".txnindex"`）收集本次 fetch 范围内的 aborted 事务列表：`LogSegment#collectAbortedTxns(fetchOffset, upperBoundOffset)`。索引条目 `AbortedTxn` 在事务完成时写入（`LogSegment#updateTxnIndex(completedTxn, lastStableOffset)`），记录 producerId、firstOffset 与完成时的 LSO。索引文件结构详见 [log-storage-and-index.md](log-storage-and-index.md)。

**client 半边**——`CompletedFetch` 用 broker 返回的 aborted 列表过滤批次：

```java
// clients/.../consumer/internals/CompletedFetch.java（4.0 分支，简化）
if (fetchConfig.isolationLevel == IsolationLevel.READ_COMMITTED && currentBatch.hasProducerId()) {
    consumeAbortedTransactionsUpTo(currentBatch.lastOffset()); // 维护 abortedProducerIds 集合
    ...
    } else if (isBatchAborted(currentBatch)) {
        // Skipping aborted record batch ...
    }
}

private boolean isBatchAborted(RecordBatch batch) {
    return batch.isTransactional() && abortedProducerIds.contains(batch.producerId());
}
```

三个推论：

- `read_committed` 消费者**最多消费到 LSO**，未决事务之后的所有消息（包括无关的普通消息）都被挡住——这是挂起事务导致消费停滞的根源（7.2）。
- ABORT 的消息**物理上还在日志里**，`read_uncommitted` 消费者能看到；「回滚」是读时过滤，不是删除。
- control marker 本身不会投递给消费者，只用于推进 LSO 与过滤。

### 4.6 崩溃恢复：为什么 Prepare* 状态是「不可逆」的锚点

- **协调器崩溃/分区迁移**：新协调器加载 `__transaction_state` 时，遇到 `PrepareCommit`/`PrepareAbort` 的事务会直接 `prepareComplete` 并重新发送 marker（`TransactionStateManager` 加载逻辑：*"Sending txn markers for ... after loading partition"*）。决议在阶段一已持久化，所以恢复只是「把没做完的 phase 2 做完」，不需要询问 producer。
- **broker 重启**：producer 状态从 `.snapshot` + 尾部日志重建（`UnifiedLog.rebuildProducerState`）；`.txnindex` 与日志不一致时以日志为准重建。
- **producer 崩溃**：事务停在 `Ongoing`，LSO 被钉住；同 `transactional.id` 的新实例 `initTransactions` 会触发 fence + abort 遗留事务，或者等 `transaction.timeout.ms` 到期由协调器 abort（7.1）。

### 4.7 边界与实践

- 事务的原子性范围 = **参与分区的数据写入 + `__consumer_offsets` 的 offset 提交**，仅此而已。任何外部副作用（写 DB、调 HTTP）都不在事务内。
- `commitTransaction` 的延迟 ≈ 一次事务日志 ISR 写入 + 客户端往返；marker 异步化意味着**提交延迟不等于可见延迟**，下游 `read_committed` 的可见时间还要加上 marker 投递。
- 实践：事务粒度按「一个 poll 批次」或「一个业务聚合单元」划分，不要一条消息一个事务（marker 与 RPC 开销摊不薄），也不要攒到分钟级（超时与 LSO 阻塞风险）。

---

## 5. KIP-890（4.0）：每事务 epoch 递增与服务端防御

### 5.1 问题：僵尸事务与挂起事务

4.0 之前的事务协议有一个结构性弱点：**同一个 producer 的连续事务共用同一个 epoch**，事务之间没有服务端可辨识的边界。两类事故由此产生（KIP-890 motivation 原文场景）：

1. **迟到消息跨事务**：事务 T1 的某条 produce 请求因网络分区迟到，T1 已被 abort、T2 已经开始（epoch 相同），这条迟到消息会被当作 T2 的消息写入——**已 abort 的数据混进了新事务，直接违反 EOS**。
2. **挂起事务（hanging transaction）**：客户端 bug 或迟到请求写入了一个「协调器不知道属于任何事务」的分区，该事务永远等不到完整 marker，LSO 被永久钉住：`read_committed` 消费停滞、compacted topic 无法清理、日志无法回收。

### 5.2 两阶段防御

| 阶段 | 版本 | 机制 | 覆盖对象 |
| --- | --- | --- | --- |
| Part 1：服务端验证 | 3.6 引入，4.0 默认开启（`transaction.partition.verification.enable=true`） | 数据 broker 追加事务消息前，向协调器验证「该分区确实在这个事务里」；用唯一 `VerificationGuard` 防止验证响应与 abort marker 之间的 ABA 竞态 | 老客户端 |
| Part 2：每事务 bump epoch | **4.0 完成**（`transaction.version=2`，TV2） | 每次 commit/abort 都递增 producer epoch，事务由 `(PID, epoch)` 唯一标识；分区注册改为服务端隐式完成 | 4.0+ 客户端 |

`TransactionVersion`（server-common 模块）的注释直接对应这两步：

```java
// Version 1 enables flexible transactional state records. (KIP-890)
TV_1(1, MetadataVersion.IBP_4_0_IV2, Collections.emptyMap()),
// Version 2 enables epoch bump per transaction and optimizations. (KIP-890)
TV_2(2, MetadataVersion.IBP_4_0_IV2, Collections.emptyMap());
```

### 5.3 TV2 的机制：epoch 成为事务边界

核心改动在 `TransactionMetadata#prepareAbortOrCommit`——**prepare 阶段就 bump epoch**：

```scala
val (updatedProducerEpoch, updatedLastProducerEpoch) =
  if (clientTransactionVersion.supportsEpochBump()) {
    // We already ensured that we do not overflow here. MAX_SHORT is the highest possible value.
    ((producerEpoch + 1).toShort, producerEpoch)
  } else {
    (producerEpoch, lastProducerEpoch)
  }
```

配套协议变化（官方 4.0 Transaction Protocol 文档 + 源码核实）：

- 协调器用 **bumped 后的 epoch** 写 `WriteTxnMarkers`，并在 `EndTxnResponse` 里把新 epoch 返回给客户端；客户端下一个事务直接用新 epoch。于是 T1 的迟到消息带着旧 epoch，在 `checkProducerEpoch` 处被拒（`InvalidProducerEpochException`），**不可能混进 T2**。
- **隐式分区注册**：客户端不再显式发 `AddPartitionsToTxn`，数据 broker 在事务内首个 produce 时服务端侧完成注册与验证。官方文档明确这减少了一次客户端往返（*"only sending a single call to add partitions on the server side, rather than one from the client to add and one from the server to verify"*）。
- **epoch 溢出处理**：epoch 是 short，`Short.MaxValue` 被保留不用（`isProducerEpochExhausted` 注释：*"We do not allow the client to use an epoch equal to Short.MaxValue to ensure that the coordinator will always be able to fence an existing producer"*）。每事务 +1 会更快耗尽 epoch，耗尽时 `prepareComplete`/`prepareProducerIdRotation` 轮换一个**新 PID、epoch 归 0**，客户端在 `EndTxnResponse` 中拿到新 PID。
- 服务端对 `CONCURRENT_TRANSACTIONS`（上一事务 marker 未写完时下一事务就来注册分区）内置重试（`add.partitions.to.txn.retry.backoff.ms` 等），把原先客户端 20ms 硬编码 backoff 的等待挪进了 produce 延迟——**端到端事务延迟不变，但 produce 延迟（长尾）可能升高**（官方文档 Performance 一节）。

### 5.4 版本与升级注意

- TV2 由 `transaction.version` feature flag 控制，4.0 新集群默认 `LATEST_PRODUCTION = TV_2`；可用 `kafka-features.sh` 动态升降级。feature 机制见 [kraft-and-controller.md](kraft-and-controller.md)。
- 客户端**动态升级**：4.0 producer 连上支持 TV2 的集群后，在下一个事务边界自动切换，无需重启；不会在事务中途切换。
- 老客户端（< 4.0）走 TV1 路径（`endTransactionWithTV1`），仍受 Part 1 验证保护，但**无法获得「迟到消息不跨事务」的保证**——KIP-890 明说这一点只能靠新客户端的 epoch bump 解决。
- 混部集群（部分 broker < 4.0）不能启用 TV2；降级安全，客户端在感知降级后的第一个事务回退旧协议。

### 5.5 边界与代价

- TV2 没有消除事务的所有开销：marker、两阶段日志写入、LSO 机制原样保留；它消除的是**协议竞态类事故**，不是性能成本。
- 每事务 bump epoch 使 epoch 耗尽（约 32767 个事务）后触发 PID 轮换，依赖 PID 做监控/审计的系统要意识到 PID 不再是「一个进程一个」。
- 追问方向：为什么 bump epoch 能防僵尸，而验证（Part 1）不能？——验证只能确认「此刻分区在事务里」，无法区分「这条消息属于上一个还是下一个事务」；epoch 递增给每个事务发了唯一身份证，迟到者身份过期即被拒。

---

## 6. 端到端 Exactly-Once 的边界与选型

### 6.1 先分清两个概念

| 概念 | 含义 | Kafka 能否独立保证 |
| --- | --- | --- |
| exactly-once **processing** | 每条记录对 Kafka 内状态/输出的效果恰好一次（含 offset 进度） | 能：幂等 + 事务 + `read_committed`，闭环内成立 |
| exactly-once **delivery** | 消息恰好一次投递到任意外部系统并被恰好一次执行 | 不能：跨系统副作用不在 Kafka 事务内，只能靠接收方幂等或外部事务协调逼近 |

面试表述要点：**Kafka 的 EOS 是「Kafka 生态内的 processing 语义」，不是分布式系统意义上的全局 exactly-once delivery**。

### 6.2 Kafka→Kafka：Streams 的 exactly_once_v2

Kafka Streams 把 consume-transform-produce 做成了托管形态：

```java
Properties props = new Properties();
props.put(StreamsConfig.APPLICATION_ID_CONFIG, "orders-etl");
props.put(StreamsConfig.BOOTSTRAP_SERVERS_CONFIG, "localhost:9092");
props.put(StreamsConfig.PROCESSING_GUARANTEE_CONFIG, StreamsConfig.EXACTLY_ONCE_V2);
// EOS 下 commit.interval.ms 默认自动改为 100ms（EOS_DEFAULT_COMMIT_INTERVAL_MS = 100）
```

机制要点（KIP-447）：

- producer 粒度：`exactly_once_v2` 从 v1 的「每 task 一个 producer」改为**每线程共享一个事务性 producer**（KIP-447 原文：*"using a single producer per thread for EOS instead of a producer per task"*），大幅减少 producer 与 transactional.id 数量，这是 v2 相对 v1 的核心扩展性改进；
- 僵尸 task 的 fencing 不再依赖 task 级 transactional.id 轮换，而是靠 `sendOffsetsToTransaction` 携带的**消费组元数据（generationId/memberId）**：rebalance 后组 generation 推进，旧实例（僵尸 task）的 offset 提交因 generation 过期被组协调器拒绝，其事务随之中止；
- 输入 offset、changelog 写入、输出写入在**同一个事务**里提交，崩溃恢复后从上次事务边界重放，状态与输出不重不漏；
- 下游必须 `read_committed` 才能看到 EOS 效果；`processing.guarantee` 默认是 `at_least_once`（`StreamsConfig` ConfigDef 核实），`exactly_once_v2` 要求 broker ≥ 2.5。
- 注意 EOS 只覆盖 Streams 拓扑内部；`transform`/`process` 里手动写外部数据库照样出边界。Streams 新特性全景见 [ecosystem-and-new-features.md](ecosystem-and-new-features.md)。

### 6.3 Kafka→外部数据库：三条路

Kafka 事务管不到 DB 写入，「消费 + 写库」的裂缝只能这样弥合：

| 方案 | 机制 | 适用 | 代价 |
| --- | --- | --- | --- |
| **幂等写入（首选）** | at-least-once 消费 + 按业务唯一键 upsert / 去重表 / 状态机校验 | 绝大多数业务 | 需要每条消息有稳定业务键；「重复执行无副作用」要逐操作论证 |
| **事务 outbox + CDC** | 业务写库时在同一 DB 事务里写 outbox 表，CDC（Debezium 等）把 outbox 变更发到 Kafka | 源头在 DB、要求「库与消息一致」 | 引入 CDC 组件；outbox 表清理；消息顺序受 CDC 影响 |
| **两阶段提交 sink** | sink 连接器/计算引擎做 2PC：预写外部系统 → Kafka offset 提交作为协调点 → 确认（如 Flink 两阶段提交 sink、支持 XA 的存储） | 真正需要跨系统原子性且外部系统支持事务/预提交 | 外部系统必须支持事务或幂等预提交；挂起事务同样会阻塞 offset 推进；复杂度高 |

幂等写入的最小形态（消费侧）：

```sql
-- 业务唯一键兜底：重复消费同一条消息时，第二次写入是 no-op
INSERT INTO payments (payment_id, amount, status)
VALUES (?, ?, 'PAID')
ON DUPLICATE KEY UPDATE payment_id = payment_id;  -- 或 DO NOTHING（PostgreSQL）
```

关键认知：**去重键必须是业务键（订单号、支付流水号），不能是 Kafka offset**——producer 重启重发、上游重放都会产生「不同 offset 的相同业务消息」。

### 6.4 外部→Kafka：source 侧同理

数据库 binlog、HTTP 回调等源头进 Kafka 时，Kafka 事务同样管不到「源头读取 + 写入 Kafka」的原子性。常规做法是 source 记录位点（binlog position / 回调去重表）与 Kafka 写入配合幂等 producer，接受 at-least-once 后在下游去重。

### 6.5 事务的性能代价（定性账本）

| 开销项 | 来源 | 缓解 |
| --- | --- | --- |
| 额外 RPC | InitProducerId / EndTxn / TxnOffsetCommit / WriteTxnMarkers | 增大每事务消息数，摊薄固定开销 |
| 提交延迟下限 | PrepareCommit 必须等事务日志 ISR 确认（acks=-1） | 事务日志所在 broker 的磁盘/网络质量；无法绕过 |
| marker 存储与带宽 | 每事务每参与分区一条 control batch | 减少参与分区数；避免一条消息一个事务 |
| LSO 阻塞 | 任一未决事务钉住整个分区的 `read_committed` 可见性 | 控制事务时长；监控 LSO lag（7.2） |
| 消费端过滤 | aborted 列表维护 + 批次过滤 | 通常可忽略；abort 比例高时放大 |
| 协调器负载 | `__transaction_state` 写入与缓存 | 50 分区分散；transactional.id 数量级要评估 |

官方没有给出统一的吞吐下降百分比——**代价高度依赖事务大小、参与分区数与 abort 比例**，选型时应以自家压测为准，而不是引用某个博客的单一数字。一个可靠的定性结论：事务把「每条消息的开销」变成「每个事务的开销」，事务越大越划算，但越大又越接近超时与 LSO 阻塞风险——这是一个需要压测找平衡点的权衡。

### 6.6 选型决策

```mermaid
flowchart TD
    A["需要不重不丢?"] --> B{"副作用是否全在 Kafka 内?"}
    B -- 是 --> C{"愿意承担事务开销?"}
    C -- 是 --> D["事务 producer / Streams exactly_once_v2<br/>下游 read_committed"]
    C -- 否 --> E["at-least-once + 下游幂等"]
    B -- 否 --> F{"外部系统支持幂等写入?"}
    F -- 是 --> G["at-least-once + 业务键 upsert/去重表（首选）"]
    F -- 否 --> H{"源头在 DB?"}
    H -- 是 --> I["事务 outbox + CDC"]
    H -- 否 --> J["评估 2PC sink / XA，否则重新设计业务键"]
```

---

## 7. 边界与排查：超时、挂起事务、fencing

### 7.1 事务超时：两个 timeout 的关系

| 配置 | 端 | 默认值 | 作用 |
| --- | --- | --- | --- |
| `transaction.timeout.ms` | producer | 60000（60s） | 事务从**第一个分区注册**起最长存活时间，超时协调器主动 abort |
| `transaction.max.timeout.ms` | broker | 900000（15min） | 客户端 timeout 的上限；超过则 `initTransactions` 报 `InvalidTxnTimeoutException` |
| `transaction.abort.timed.out.transaction.cleanup.interval.ms` | broker | 10000（10s） | 超时扫描周期 |
| `transactional.id.expiration.ms` | broker | 604800000（7 天） | transactional.id 元数据过期（与事务超时是两回事） |
| `producer.id.expiration.ms` | broker | 86400000（24h） | 分区 leader 上 PID 状态过期（影响幂等去重窗口） |

超时 abort 的执行路径（`TransactionCoordinator#abortTimedOutTransactions`）：扫描 `Ongoing` 且 `txnStartTimestamp + txnTimeoutMs < now` 的事务 → `prepareFenceProducerEpoch`（bump epoch，把卡住的 producer fence 掉）→ 以 `isFromClient=false` 走 abort 流程。被 fence 的 producer 后续请求收到 epoch 错误，只能 abort 当前事务。

注意 `transactional.id.expiration.ms`（7 天）与 `producer.id.expiration.ms`（24h）的区别：前者删的是协调器里的 transactional.id 映射（长期不用的事务 ID 被 tombstone 清理），后者删的是数据分区上的幂等状态。一个每天只跑一次的批处理任务，如果间隔超过 24h，幂等状态可能已过期——但只要有事务，协调器会在 `initTransactions` 时处理遗留事务，不受 PID 过期影响。

### 7.2 挂起事务：read_committed 消费停滞的头号嫌疑

**症状**：某分区 `read_committed` 消费者 lag 持续增长但 poll 不到新消息，`read_uncommitted` 却正常；HW 正常推进。

**机理**：LSO = min(firstUnstableOffset, HW)。只要有一个未决事务的 firstOffset 钉在前面，其后所有消息都不可见（4.5）。4.0 之前这类挂起可能由协议竞态永久造成（5.1）；4.0 之后更多是「事务真的还没结束」：producer 卡住、事务超时设得过大、marker 投递受阻。

**排查路线**：

1. 看 broker 端 `lastStableOffsetLag`（`UnifiedLog#lastStableOffsetLag = highWatermark - lastStableOffset`，以 JMX 指标暴露）确认是哪个分区、钉了多久；
2. 用 `kafka-transactions.sh --bootstrap-server ... list` / `describe --transactional-id <id>` 找到未决事务的 transactional.id、状态与参与分区；
3. 状态 `Ongoing` 且 producer 已死：等 `transaction.timeout.ms` 到期自动 abort，或用同 transactional.id 起一个新实例 `initTransactions` 主动 fence + abort；
4. 状态卡在 `PrepareCommit/PrepareAbort`：说明 marker 投递有问题，检查参与分区 leader 是否可用、协调器是否频繁迁移；
5. 4.0 之前的集群反复出现无主挂起事务：升级是根治手段（KIP-890）。

### 7.3 fencing 与两类 epoch 错误

同一 `transactional.id` 被新实例 `initTransactions` 时，协调器 bump epoch（`prepareIncrementProducerEpoch` / `prepareFenceProducerEpoch`），旧实例被 fence。旧实例在不同位置收到不同错误，**处理方式完全不同**：

| 异常 | 触发位置 | 性质 | 正确处理 |
| --- | --- | --- | --- |
| `ProducerFencedException` | `initTransactions` / `beginTransaction` / `commitTransaction` 等事务 API | **致命**：已有更新 epoch 的实例接管 | 关闭 producer，退出任务，让新实例独占 |
| `InvalidProducerEpochException` | `send` 的回调/异常（2.7+ 替代此处的 ProducerFenced） | **可恢复**：当前事务失效 | `abortTransaction` 后继续（若已被新实例接管，下次事务 API 会抛致命错误） |
| `OutOfOrderSequenceException`（不可重试时） | `send` | 事务进入 **abortable 错误态**（4.0 致命清单不含 OOS） | `abortTransaction` 后继续；官方示例保守地关闭 producer |
| `InvalidTxnStateException` | `send`（事务已被 abort/超时） | 可中止 | abort 后重试该批数据 |
| `CONCURRENT_TRANSACTIONS`（retriable） | init / add partitions | 暂时性：上一事务收尾中 | 客户端自动重试 |

两点补充（4.0 源码核实）：

- `TransactionManager#maybeTransitionToErrorState` 的**致命清单**只有 `ClusterAuthorizationException`、`TransactionalIdAuthorizationException`、`ProducerFencedException`、`UnsupportedVersionException`、`InvalidPidMappingException`；其余错误（含不可重试的 OOS）在事务 producer 上进入 abortable 错误态——abort 当前事务即可继续，不必关闭 producer。
- 4.0 新增 `TransactionAbortableException`（对应服务端错误码 `TRANSACTION_ABORTABLE`，KIP-890），`Errors` 中的官方语义即 *"The client can abort the transaction to continue using this transactional ID"*，与上表「可中止」类错误的处理一致。

`initTransactions` 时若旧事务还在 `Ongoing`，协调器走 `PrepareEpochFence`：先强制 abort 旧事务，再给新实例返回 retriable 错误让它重试——**新实例启动即完成「清理遗留 + 接管」**，这是 transactional.id 必须稳定的原因。

### 7.4 排查速查表

| 症状 | 第一怀疑 | 验证手段 |
| --- | --- | --- |
| read_committed 消费停滞、read_uncommitted 正常 | 挂起事务钉住 LSO | `lastStableOffsetLag`、`kafka-transactions.sh describe` |
| initTransactions 报 InvalidTxnTimeoutException | `transaction.timeout.ms` > broker `transaction.max.timeout.ms` | 对比两端配置 |
| 事务频繁被 abort、数据「丢了一半」 | 事务处理时长超过 `transaction.timeout.ms` | 协调器日志 *"Completed rollback of ongoing transaction ... due to timeout"* |
| 两个实例互相 fence、反复 ProducerFencedException | transactional.id 冲突（多任务共用一个 ID） | 检查 ID 分配是否按任务唯一 |
| 重启后出现重复消息 | 只开了幂等没开事务；或业务重发无唯一键 | 确认 transactional.id 配置与业务去重键 |
| produce 延迟（长尾）升高但事务总时长不变（4.0） | TV2 服务端 CONCURRENT_TRANSACTIONS 重试计入 produce 延迟 | 官方 Transaction Protocol 文档 Performance 节；调 `add.partitions.to.txn.retry.backoff.ms` |

---

## 8. 高频追问集

**Q1：幂等生产者如何在 broker 端去重？为什么缓存 5 个批次就够？**

期望答案：每分区 leader 的 `ProducerStateManager` 按 PID 维护 `ProducerStateEntry`，内含最多 5 个 `BatchMetadata`（`NUM_BATCHES_TO_RETAIN = 5`）。客户端写入时 `findDuplicateBatch` 做 epoch 相等 + sequence 区间精确匹配，命中则不落盘、直接返回原始 offset。5 对应 `max.in.flight <= 5` 的在途窗口上限，覆盖所有可能的重试。追问延伸：epoch 变更清空缓存；retention 清掉 PID 状态后接受任意 sequence。

**Q2：read_committed 为什么依赖 LSO？ABORT 的消息去哪了？**

期望答案：LSO 是「其下所有消息均已决」的第一个 offset，等于 min(最早未决事务的 firstOffset, HW)。read_committed 的 fetch 上界是 LSO（`FetchIsolation.TXN_COMMITTED`），未决事务之后的消息一律不可见；已 ABORT 的消息物理上仍在日志中，broker 从 `.txnindex` 收集 aborted 列表随 fetch 返回，客户端 `CompletedFetch` 按 producerId 过滤批次。追问延伸：挂起事务钉住 LSO 导致整个分区消费停滞；abort 是读时过滤不是删除。

**Q3：Kafka 能保证端到端 exactly-once 吗？**

期望答案：分边界。Kafka→Kafka（含 offset 与状态）可以：幂等 + 事务 + read_committed，或 Streams exactly_once_v2，这是 exactly-once **processing**。Kafka→外部系统不行：DB 写入、HTTP 调用不在 Kafka 事务内，只能靠业务键幂等写入、事务 outbox+CDC、或外部系统支持的 2PC sink 逼近；理论上跨不可靠网络的 exactly-once **delivery** 不可达。追问延伸：为什么去重键不能用 offset（重启重发会产生新 offset 的相同业务消息）。

**Q4：事务和幂等是什么关系？开了事务还需要幂等吗？**

期望答案：事务以幂等为前提（`transactional.id` 隐式要求 `enable.idempotence=true`，配置层显式校验）。幂等解决「单分区单会话内重试不重」，事务解决「跨分区写入 + offset 提交的原子性」与「跨会话 fencing」。事务内的每次写入仍然靠 PID/epoch/sequence 去重；4.0 起每事务 bump epoch 还让事务边界本身可被服务端辨识。

**Q5：commitTransaction 返回成功时，数据一定对下游可见了吗？**

期望答案：不一定。协调器在 PrepareCommit 持久化（事务日志 acks=-1）后就返回成功，marker 异步投递；下游可见要等 COMMIT marker 落盘、LSO 前移。但结果已不可逆：协调器崩溃后新协调器会从 PrepareCommit 恢复并补写 marker。

**Q6：KIP-890 解决了什么问题？为什么每事务 bump epoch 能防僵尸？**

期望答案：旧协议连续事务共用 epoch，迟到的 produce/marker 可能混入下一个事务（违反 EOS）或造成永久挂起事务（钉住 LSO）。4.0 的 TV2 在 prepare commit/abort 时 bump epoch，事务由 (PID, epoch) 唯一标识，旧 epoch 的迟到写入被 `checkProducerEpoch` 拒绝；配合服务端隐式分区注册与 VerificationGuard 防 ABA。epoch 耗尽（Short.MaxValue 保留给 fencing）则轮换新 PID。

**Q7：ProducerFencedException 和 InvalidProducerEpochException 怎么处理？**

期望答案：前者致命（事务 API 上收到，说明已被新实例接管），关闭 producer 退出；后者可恢复（2.7+ 在 send 路径替代 ProducerFenced），abort 当前事务后继续。混淆两者会导致「该退出的死循环重试」或「该重试的直接崩溃」。

**Q8：事务的性能代价主要在哪？怎么摊薄？**

期望答案：每事务固定开销（EndTxn RPC、事务日志 ISR 写入、每参与分区一条 marker）+ LSO 阻塞风险 + 消费端过滤。摊薄手段是增大每事务消息数、减少参与分区数；但事务越大越接近 timeout 与 LSO 阻塞，需要压测找平衡。官方无统一吞吐数字，勿引用单一基准。

**Q9：transactional.id 用随机 UUID 行不行？**

期望答案：不行。随机 ID 使重启后的新实例无法 fence 旧实例：旧会话的挂起事务只能等超时，期间 LSO 被钉住；也失去了「同一逻辑任务跨会话互斥」的保证。正确做法是按任务/分片分配稳定唯一的 ID，保证同一逻辑单元跨重启复用同一 ID。

**Q10：幂等生产者重启后，之前写入的消息会被去重吗？**

期望答案：不会。重启分配新 PID，旧 sequence 状态作废；幂等只保单会话。跨会话的「不重」要靠事务 fencing（阻止旧实例继续写）+ 业务唯一键（识别重发的业务消息）。这是「幂等 ≠ 端到端去重」的最直接例证。

---

## 9. 参考资料

官方文档（4.x）：

- Producer 配置（`enable.idempotence` / `transaction.timeout.ms` / `max.in.flight`）：https://kafka.apache.org/documentation/#producerconfigs
- Consumer 配置（`isolation.level`）：https://kafka.apache.org/documentation/#consumerconfigs
- 4.0 Transaction Protocol（KIP-890 启用、升级与性能说明）：https://kafka.apache.org/40/operations/transaction-protocol/
- Streams 配置（`processing.guarantee`）：https://kafka.apache.org/documentation/#streamsconfigs
- KIP-98（Exactly Once Delivery and Transactional Messaging，0.11）：https://cwiki.apache.org/confluence/display/KAFKA/KIP-98+-+Exactly+Once+Delivery+and+Transactional+Messaging
- KIP-679（3.0 默认开启最强投递保证）：https://cwiki.apache.org/confluence/display/KAFKA/KIP-679%3A+Producer+will+enable+the+strongest+delivery+guarantee+by+default
- KIP-890（Transactions Server-Side Defense）：https://cwiki.apache.org/confluence/display/KAFKA/KIP-890%3A+Transactions+Server-Side+Defense
- KIP-447（Producer scalability for exactly once semantics，Streams EOS v2）：https://cwiki.apache.org/confluence/display/KAFKA/KIP-447%3A+Producer+scalability+for+exactly+once+semantics

源码锚点（apache/kafka `4.0` 分支，均已逐一核实）：

| 锚点 | 位置 | 本文用途 |
| --- | --- | --- |
| `ProducerConfig`（ConfigDef 默认值与幂等校验） | clients | 1.2、2.6 |
| `ConsumerConfig#DEFAULT_ISOLATION_LEVEL` | clients | 1.2 |
| `KafkaProducer#initTransactions / beginTransaction / sendOffsetsToTransaction / commitTransaction / abortTransaction` | clients | 3.1 |
| `ProducerStateEntry#findDuplicateBatch / batchWithSequenceRange / addBatchMetadata`（`NUM_BATCHES_TO_RETAIN = 5`） | storage | 2.3 |
| `ProducerStateManager#prepareUpdate / update / firstUnstableOffset / lastStableOffset / completeTxn` | storage | 2.3、4.5 |
| `ProducerAppendInfo#checkSequence / inSequence / checkProducerEpoch / maybeValidateDataBatch` | storage | 2.5 |
| `TransactionManager#canRetry / maybeTransitionToErrorState / requestIdempotentEpochBumpForPartition`；`Errors.TRANSACTION_ABORTABLE` → `TransactionAbortableException` | clients | 2.6、7.3 |
| `UnifiedLog#analyzeAndValidateProducerState / appendAsLeader / lastStableOffset / maybeIncrementFirstUnstableOffset / read` | core（`kafka/log/UnifiedLog.scala`） | 2.4、4.5 |
| `LogSegment#updateTxnIndex / collectAbortedTxns`；`LogFileUtils.TXN_INDEX_FILE_SUFFIX` | storage | 4.5 |
| `CompletedFetch#consumeAbortedTransactionsUpTo / isBatchAborted`；`FetchCollector`（LSO 更新） | clients | 4.5 |
| `TransactionCoordinator#handleInitProducerId / endTransaction / abortTimedOutTransactions / handleVerifyPartitionsInTransaction` | core | 4.3、5.3、7.1、7.3 |
| `TransactionMetadata#prepareAbortOrCommit / prepareComplete / prepareFenceProducerEpoch / prepareIncrementProducerEpoch / isProducerEpochExhausted` | core | 4.2、5.3、7.3 |
| `TransactionStateManager#partitionFor / appendTransactionToLog / timedOutTransactions / removeExpiredTransactionalIds` | core | 4.1、4.6、7.1 |
| `TransactionMarkerChannelManager#addTxnMarkersToSend / addTxnMarkersToBrokerQueue / generateRequests / maybeWriteTxnCompletion` | core | 4.4 |
| `TransactionLog.EnforcedRequiredAcks = -1` | core | 4.1 |
| `TransactionLogConfig` / `TransactionStateManagerConfig`（默认值） | transaction-coordinator | 4.1、7.1 |
| `TransactionVersion`（TV_0/TV_1/TV_2，feature `transaction.version`） | server-common | 5.2、5.4 |
| `StreamsConfig#PROCESSING_GUARANTEE_CONFIG / EXACTLY_ONCE_V2 / EOS_DEFAULT_COMMIT_INTERVAL_MS` | streams | 6.2 |

未验证项说明：KIP-890 Part 1 的引入版本（3.6）取自 KIP 文档与发布说明的通行口径，未逐版本比对源码；4.1 ~ 4.3 分支的锚点漂移未逐一核对；事务吞吐影响不给具体百分比（官方无统一基准）。

---

## 附：一页速记

1. **三种语义**：at-most-once 可能丢、at-least-once 可能重、exactly-once 在 Kafka 闭环内成立；生产默认 at-least-once + 业务幂等。
2. **幂等 = `<PID, epoch, sequence>` + broker 缓存最近 5 批次**：重复批次返回原 offset 不落盘，乱序抛 `OutOfOrderSequenceException`；边界是单分区、单会话、状态被清理后失效。
3. **事务 = 两阶段提交**：EndTxn → PrepareCommit 持久化到 `__transaction_state`（acks=-1）→ 返回客户端成功 → `WriteTxnMarkers` 向各参与分区写 COMMIT/ABORT control batch → CompleteCommit。abort 不删数据，读时过滤。
4. **LSO = min(最早未决事务 firstOffset, HW)**；`read_committed` 消费到 LSO 为止，用 `.txnindex` 提供的 aborted 列表过滤批次；挂起事务钉住 LSO 是消费停滞头号原因。
5. **KIP-890（4.0，TV2）**：每事务 bump epoch，事务由 (PID, epoch) 唯一标识，迟到写入被 fence；epoch 耗尽轮换新 PID；老客户端只有服务端验证保护。
6. **端到端边界**：Kafka→Kafka 用 Streams `exactly_once_v2`；Kafka→DB 用业务键幂等写入（首选）/ outbox+CDC / 2PC sink；exactly-once processing ≠ exactly-once delivery。
7. **超时与 fencing**：`transaction.timeout.ms` 默认 60s、broker 上限 15min；`ProducerFencedException` 致命要退出，`InvalidProducerEpochException` 可 abort 重试；transactional.id 必须稳定唯一。
8. **代价**：事务把每条消息开销变成每事务开销——事务越大越摊薄，但越大越接近超时与 LSO 阻塞，压测定粒度。

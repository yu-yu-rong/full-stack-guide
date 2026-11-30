# Kafka 生产者发送流程与分区策略

> 一句话概括：`KafkaProducer.send()` 不是「发送」，而是「把记录追加进内存缓冲」——主线程负责拦截、序列化、算分区、入队，
> 唯一的 Sender I/O 线程负责攒批、按 broker 节点组装 `ProduceRequest` 并处理响应；分区策略决定了记录进哪个队列，
> 而 `acks` / 幂等 / 超时参数决定了这条记录「多可靠、多久内必须有结果、会不会乱序」。

预计阅读时间：大约 100 分钟

所属主题：[Kafka 常见面试题总结](summary.md)

版本基线：本文以 **Apache Kafka 4.x（4.0 ~ 4.4，仅 KRaft 模式）** 为基线，客户端示例使用 4.x API（4.0 起 client 需 Java 11+）。源码锚点对照 apache/kafka GitHub `4.0` 分支核实（`KafkaProducer`、`RecordAccumulator`、`Sender`、`BufferPool`、`BuiltInPartitioner`、`ProducerConfig` 等），参数默认值对照官方 4.0 生成文档（`kafka.apache.org/40/generated/producer_config.html`）核实。**4.x 与 3.x 行为差异处均显式标注**，其中最重要的两处：`linger.ms` 默认值在 4.0 从 0 改为 5；`DefaultPartitioner` / `UniformStickyPartitioner` / `Partitioner#onNewBatch` 在 4.0 已移除。

---

## 0. 阅读路线

| 读者 | 建议阅读 | 关注点 |
| --- | --- | --- |
| 初级 / 刚接触 Kafka | 第 1 章、3.1 ~ 3.2、4.1、第 8 章前四题 | 三种发送模式怎么写、key 怎么路由、acks 是什么 |
| 中级 / 日常开发 | 第 2 章、3.3 ~ 3.4、4.2 ~ 4.4、6.1 ~ 6.3 | 双线程模型、攒批与缓冲、超时与重试参数、调优组合 |
| 高级 / 准备面试 | 2.5 ~ 2.7、3.5 ~ 3.8、第 5 章、第 7 章 | BufferPool 背压、自适应粘性分区、幂等保序机制、异常排查 |
| 资深 / 做技术选型 | 3.8、5.6、第 6 章、7.5 ~ 7.6、第 8 章 | 分区扩容代价、全局有序取舍、吞吐/延迟权衡、监控体系 |

目录：

1. 用法起步：三种发送模式与最小示例
2. 发送流程源码走读：两个线程与一块缓冲
3. 分区策略：从 murmur2 到自适应粘性分区
4. 可靠性参数：acks、重试与超时家族
5. 顺序性保证：幂等为什么允许 5 个在途请求
6. 批量与压缩调优：吞吐与延迟的权衡
7. 常见异常与排查
8. 高频追问集
9. 参考资料

附：一页速记

---

## 1. 用法起步：三种发送模式与最小示例

### 1.1 结论

`send()` 是异步的：它把记录放进缓冲后立即返回一个 `Future<RecordMetadata>`，真正的网络发送由后台 Sender 线程完成。围绕这个 Future 有三种用法——**fire-and-forget、异步回调、同步 get()**，可靠性与吞吐依次递减/递增的方向正好相反。

### 1.2 最小可运行示例（4.x API）

```java
import org.apache.kafka.clients.producer.*;
import org.apache.kafka.common.serialization.StringSerializer;
import java.util.Properties;

public class ProducerDemo {
    public static void main(String[] args) throws Exception {
        Properties props = new Properties();
        props.put(ProducerConfig.BOOTSTRAP_SERVERS_CONFIG, "broker1:9092,broker2:9092");
        props.put(ProducerConfig.KEY_SERIALIZER_CLASS_CONFIG, StringSerializer.class.getName());
        props.put(ProducerConfig.VALUE_SERIALIZER_CLASS_CONFIG, StringSerializer.class.getName());
        // 4.x 默认值已足够可靠：acks=all、enable.idempotence=true、retries=Integer.MAX_VALUE
        // linger.ms 默认 5（4.0 起，3.x 为 0）、batch.size 默认 16384、buffer.memory 默认 32MB
        props.put(ProducerConfig.ACKS_CONFIG, "all");
        props.put(ProducerConfig.ENABLE_IDEMPOTENCE_CONFIG, true);

        // KafkaProducer 线程安全，全进程共享一个实例即可；close() 会阻塞直到缓冲清空
        try (KafkaProducer<String, String> producer = new KafkaProducer<>(props)) {

            // 模式一：异步回调（推荐）。回调在 Sender I/O 线程执行，必须快进快出
            producer.send(new ProducerRecord<>("orders", "order-1001", "{\"status\":\"PAID\"}"),
                (metadata, exception) -> {
                    if (exception != null) {
                        // 重试耗尽 / 超时 / 不可重试错误都会到这里
                        System.err.println("send failed: " + exception.getMessage());
                    } else {
                        System.out.printf("partition=%d offset=%d%n",
                            metadata.partition(), metadata.offset());
                    }
                });

            // 模式二：同步 get()。阻塞当前线程直到 broker 确认或失败
            RecordMetadata meta = producer.send(
                new ProducerRecord<>("orders", "order-1002", "{\"status\":\"CREATED\"}")).get();
            System.out.println("sync ok, offset=" + meta.offset());

            // 模式三：fire-and-forget。不关心结果，失败只体现在 producer 指标里
            producer.send(new ProducerRecord<>("app-metrics", "cpu=0.72"));

            producer.flush(); // 阻塞直到此前所有记录完成（成功或失败）
        }
    }
}
```

依赖：`org.apache.kafka:kafka-clients:4.x`。`ProducerRecord` 还可以显式指定分区（`new ProducerRecord<>(topic, partition, key, value)`）和时间戳，显式分区优先级最高（见 3.1）。

### 1.3 三种模式对比

| 模式 | 写法 | 失败感知 | 吞吐 | 典型场景 |
| --- | --- | --- | --- | --- |
| fire-and-forget | `send(record)` 后不管 Future | 无（只能看 `record-error-rate` 指标） | 最高 | 可丢弃的指标、日志采样 |
| 异步回调 | `send(record, callback)` | 回调里拿到异常/元数据 | 高（不阻塞业务线程） | 绝大多数业务消息 |
| 同步 get() | `send(record).get()` | 立即抛 `ExecutionException` | 最低（每条都等一个 RTT + broker 落盘） | 必须确认成功才能继续的关键路径 |

三个容易踩的点：

- **同步 get() 会把异步客户端退化成「每条一个往返」**，批量优势基本消失；它等的是整批的确认，不是单条。
- **回调运行在 Sender 线程**（`KafkaProducer` 类 javadoc 明确说明）。在回调里做耗时操作会拖慢所有记录的发送；在回调里调 `flush()` 会死锁（`KafkaProducer#flush` 检测到 `Thread.currentThread() == ioThread` 时直接打 error 日志），调 `close(timeout)` 会被强制改成 `close(0)`。
- **`send()` 本身也可能抛异常或阻塞**：元数据等待、缓冲分配都计入 `max.block.ms`（默认 60s）；序列化失败、记录过大等会同步抛出（见 2.2、7.1）。`MAX_BLOCK_MS_DOC` 特别说明：用户自定义序列化器/分区器内部的阻塞**不计入**这个超时。

### 1.4 flush 与 close 的语义

| 方法 | 行为 | 源码锚点 |
| --- | --- | --- |
| `flush()` | 标记所有缓冲批次为可发送（`flushInProgress` 是 `batchReady` 的放行条件之一），唤醒 Sender，阻塞到全部完成 | `KafkaProducer#flush` → `RecordAccumulator#beginFlush` / `awaitFlushCompletion` |
| `close()` | 等价 `close(Duration.ofMillis(Long.MAX_VALUE))`：优雅关闭，等 Sender 把剩余记录发完 | `KafkaProducer#close` |
| `close(Duration)` | 超时内没发完就 `forceClose`：未发送/未确认的记录立即失败，进行中的事务被 abort | `Sender#forceClose`、`RecordAccumulator#abortIncompleteBatches` |

实践：进程退出前必须 `close()`（或 try-with-resources），否则缓冲里未发送的记录直接丢失——这是「防丢」清单里最常被漏掉的一环，配置层面的完整清单见 [可靠性与消息积压](reliability-and-backlog.md)。

---

## 2. 发送流程源码走读：两个线程与一块缓冲

### 2.1 结论与全景

生产者内部是**「多业务线程 + 单 Sender I/O 线程」**模型，中间隔着 `RecordAccumulator`（按 topic-partition 组织的批次队列）和 `BufferPool`（总量 `buffer.memory` 的字节缓冲池）。`KafkaProducer` 类 javadoc 原话：producer 由「一块缓冲空间 + 一个把记录变成请求并发往集群的后台 I/O 线程」组成，且**线程安全，共享单实例通常比多实例更快**。

```mermaid
flowchart LR
    subgraph UT["业务线程（可多个）"]
        A["send(record, callback)"] --> B["interceptors.onSend"]
        B --> C["waitOnMetadata<br/>（可能阻塞 ≤ max.block.ms）"]
        C --> D["key/value Serializer"]
        D --> E["partition()<br/>显式分区 > 自定义 > key hash > 粘性"]
        E --> F["ensureValidRecordSize"]
        F --> G["RecordAccumulator#append<br/>tryAppend / BufferPool.allocate"]
    end
    G -->|"batchIsFull 或 newBatchCreated<br/>sender.wakeup()"| H
    subgraph ST["Sender 线程（唯一，kafka-producer-network-thread）"]
        H["runOnce → sendProducerData"] --> I["accumulator.ready<br/>full / linger 到期 / 背压放行"]
        I --> J["accumulator.drain<br/>按 node 收集批次 ≤ max.request.size"]
        J --> K["NetworkClient.send<br/>ProduceRequest(acks, timeoutMs)"]
        K --> L["client.poll → handleProduceResponse"]
        L --> M["completeBatch<br/>成功 / 重试 / 失败"]
    end
    M -->|"回调 + Future 完成"| N["callback.onCompletion<br/>（仍在 Sender 线程）"]
    K -->|"TCP ProduceRequest"| BR["broker leader<br/>（处理见 architecture-and-request-flow.md）"]
    BR -.->|"ProduceResponse"| L
```

记住一条主线：**主线程只做「入队」，Sender 只做「出队 + 网络」**。所有跨线程共享状态就是 `RecordAccumulator` 里每个分区一把锁的 `Deque<ProducerBatch>`。

### 2.2 主线程：KafkaProducer#doSend 逐步走读

`send()` 先过拦截器，再进 `doSend`（以下为简化摘录，省略异常分支）：

```java
// KafkaProducer#send
public Future<RecordMetadata> send(ProducerRecord<K, V> record, Callback callback) {
    ProducerRecord<K, V> interceptedRecord = this.interceptors.onSend(record);
    return doSend(interceptedRecord, callback);
}

// KafkaProducer#doSend（4.0 分支，核心步骤）
AppendCallbacks appendCallbacks = new AppendCallbacks(callback, this.interceptors, record);
// 1) 等元数据；等待时长会从 max.block.ms 里扣掉
ClusterAndWaitTime clusterAndWaitTime =
    waitOnMetadata(record.topic(), record.partition(), nowMs, maxBlockTimeMs);
long remainingWaitMs = Math.max(0, maxBlockTimeMs - clusterAndWaitTime.waitedOnMetadataMs);
// 2) 序列化（headers 一并传入；ClassCastException 会被包成 SerializationException）
byte[] serializedKey   = keySerializer.serialize(record.topic(), record.headers(), record.key());
byte[] serializedValue = valueSerializer.serialize(record.topic(), record.headers(), record.value());
// 3) 算分区：可能返回 RecordMetadata.UNKNOWN_PARTITION，留给 RecordAccumulator 决定
int partition = partition(record, serializedKey, serializedValue, cluster);
// 4) 尺寸校验：超过 max.request.size 或 buffer.memory 直接抛 RecordTooLargeException
ensureValidRecordSize(serializedSize);
// 5) 入队（可能因缓冲不足阻塞 remainingWaitMs）
RecordAccumulator.RecordAppendResult result = accumulator.append(
    record.topic(), partition, timestamp, serializedKey, serializedValue,
    headers, appendCallbacks, remainingWaitMs, nowMs, cluster);
// 6) 批次满了或新建了批次，才唤醒 Sender
if (result.batchIsFull || result.newBatchCreated) {
    this.sender.wakeup();
}
return result.future;
```

几个值得深挖的细节：

- **`AppendCallbacks` 承担三件事**：记住最终分区（粘性分区可能在 accumulator 里才确定）、完成时回调拦截器 `onAcknowledgement`、再回调用户 callback。所以「send 返回时分区未知、Future 完成时分区已知」是合法状态。
- **异常分流**：`ApiException`（如 `RecordTooLargeException`、元数据 `TimeoutException`）走 callback + 返回 `FutureFailure`，**不会抛给调用方**；`InterruptedException` 包成 `InterruptException` 抛出；其余 `KafkaException` 直接抛出。这解释了为什么「有的错误在 get() 里拿到、有的错误在 send() 处直接炸」。
- **`ensureValidRecordSize` 在入队前**（4.0 位于 `KafkaProducer`），两道检查分别对应 `max.request.size` 与 `buffer.memory`，异常文案直接点名配置项（见 7.3）。
- 事务场景下入队后还有 `transactionManager.maybeAddPartition`：分区必须先注册进事务，Sender 才允许 drain 它（细节见 [幂等与事务](exactly-once-and-transactions.md)）。

### 2.3 waitOnMetadata：max.block.ms 的第一道闸

**结论**：首次向某 topic 发送（或显式分区号超出已知分区数）时，`send()` 会同步等元数据，最长 `max.block.ms`，超时抛 `TimeoutException`。

**机制**（`KafkaProducer#waitOnMetadata`，4.0 分支）：

```java
Integer partitionsCount = cluster.partitionCountForTopic(topic);
// 缓存命中且分区号合法：0 等待直接返回
if (partitionsCount != null && (partition == null || partition < partitionsCount))
    return new ClusterAndWaitTime(cluster, 0);
do {
    int version = metadata.requestUpdateForTopic(topic); // 标记需要刷新
    sender.wakeup();                                     // 让 Sender 去发 MetadataRequest
    metadata.awaitUpdate(version, remainingWaitMs);      // 主线程挂起等待
    // ... 超时则抛 TimeoutException("Topic ... not present in metadata after ... ms")
} while (partitionsCount == null || (partition != null && partition >= partitionsCount));
```

注意循环条件里的 `partition >= partitionsCount`：**分区刚扩容时，旧元数据会让显式指定新分区的 send 反复刷新元数据**，直到拿到新分区数或超时。元数据本身由 broker 的 MetadataRequest 提供，KRaft 下最终来自 controller 的元数据日志（见 [KRaft 与 Controller](kraft-and-controller.md)）；客户端侧还有 `metadata.max.age.ms`（默认 300000ms）强制周期性刷新。

**边界/代价**：`max.block.ms` 同时约束「等元数据 + 等缓冲」两段，且是**共享预算**——等元数据花掉 40s，留给缓冲分配的只剩 20s。broker 全挂时，每条 send 都会卡满 60s 再抛超时，业务线程池可能被迅速占满，这是生产者侧雪崩的常见起点。

**实践**：启动后先 `partitionsFor(topic)` 预热元数据；对延迟敏感的链路把 `max.block.ms` 调小（如 3~5s）并配合熔断，而不是让业务线程默认卡 60s。

### 2.4 RecordAccumulator#append：ProducerBatch 与 BufferPool

**结论**：每个 topic-partition 对应一个 `ArrayDeque<ProducerBatch>`，append 优先写队尾未关闭的批次；写不下才向 `BufferPool` 申请新缓冲建批。**锁粒度是「每个分区的 deque」**，不同分区互不阻塞。

结构（`RecordAccumulator` 内部类 `TopicInfo`）：

```text
topicInfoMap: ConcurrentMap<String, TopicInfo>
  TopicInfo {
    builtInPartitioner: BuiltInPartitioner          // 每 topic 一个，粘性/自适应逻辑
    batches: ConcurrentMap<Integer, Deque<ProducerBatch>>  // 分区号 → 批次队列
  }
BufferPool free: 总量 buffer.memory（默认 32MB），poolableSize = batch.size（默认 16KB）
```

append 主干（4.0 分支，简化）：

```java
// RecordAccumulator#append
while (true) {
    // 无分区亲和（UNKNOWN_PARTITION）时，先 peek 当前粘性分区
    if (partition == RecordMetadata.UNKNOWN_PARTITION) {
        partitionInfo = topicInfo.builtInPartitioner.peekCurrentPartitionInfo(cluster);
        effectivePartition = partitionInfo.partition();
    }
    Deque<ProducerBatch> dq = topicInfo.batches.computeIfAbsent(effectivePartition, k -> new ArrayDeque<>());
    synchronized (dq) {
        // 拿锁后复查：粘性分区可能已被并发线程切换，变了就重试整个循环
        if (partitionChanged(topic, topicInfo, partitionInfo, dq, nowMs, cluster)) continue;
        RecordAppendResult appendResult = tryAppend(timestamp, key, value, headers, callbacks, dq, nowMs);
        if (appendResult != null) {
            boolean enableSwitch = allBatchesFull(dq);   // 队列里还有未满批次时禁止切换
            topicInfo.builtInPartitioner.updatePartitionInfo(partitionInfo, appendResult.appendedBytes, cluster, enableSwitch);
            return appendResult;
        }
    }
    if (buffer == null) {
        // 单条超过 batch.size 时，按单条上界分配（大消息不会被 batch.size 卡死）
        int size = Math.max(this.batchSize, AbstractRecords.estimateSizeInBytesUpperBound(
                RecordBatch.CURRENT_MAGIC_VALUE, compression.type(), key, value, headers));
        buffer = free.allocate(size, maxTimeToBlock);    // 可能阻塞！
        nowMs = time.milliseconds();
    }
    synchronized (dq) {
        if (partitionChanged(...)) continue;
        RecordAppendResult appendResult = appendNewBatch(topic, effectivePartition, dq, ..., buffer, nowMs);
        // appendNewBatch 内部会再 tryAppend 一次（等锁期间别人可能建好了批次）
        ...
    }
}
```

`tryAppend` 的判满依据是 `ProducerBatch#tryAppend` → `MemoryRecordsBuilder#hasRoomFor`（按压缩后估算上界），放不下返回 null，随后 `closeForRecordAppends()` 释放压缩缓冲等资源——**批次「关闭追加」不等于「关闭发送」**，真正 `close()`（写 batch header、构建 `MemoryRecords`）发生在 drain 时。

**边界/代价**：

- `batch.size` 是**每分区批次的上界**，不是请求上界；一个 `ProduceRequest` 可以携带多个分区的多个批次，总上界是 `max.request.size`。
- 单条记录大于 `batch.size` 时批次按单条尺寸分配，所以「调小 batch.size 限制大消息」是误解；真正的闸门是 `max.request.size` 与 broker 的 `message.max.bytes`（7.3）。
- `batch.size=0` 等价于 1（`KafkaProducer` 构造器里 `Math.max(1, ...)`），即完全禁用攒批。
- 4.0 的 `RecordAppendResult` 只有 `future / batchIsFull / newBatchCreated / appendedBytes` 四个字段；部分 3.x 资料里提到的 `abortForNewBatch` 字段在 4.0 已不存在，改用 `partitionChanged` 重试循环处理粘性分区竞争。

### 2.5 BufferPool：32MB 背压与公平性

**结论**：`buffer.memory`（默认 33554432 = 32MB）是缓冲总预算。分配不到就阻塞，阻塞超过 `max.block.ms` 抛 **`BufferExhaustedException`**——这就是生产者对业务代码的背压。

**机制**（`BufferPool#allocate`，4.0 分支要点）：

```java
if (size > this.totalMemory)
    throw new IllegalArgumentException("Attempt to allocate " + size
        + " bytes, but there is a hard limit of " + this.totalMemory + " on memory allocations.");
// 快路径：尺寸恰为 poolableSize（=batch.size）且 free 链表有空闲块，直接复用
if (size == poolableSize && !this.free.isEmpty())
    return this.free.pollFirst();
int freeListSize = freeSize() * this.poolableSize;
if (this.nonPooledAvailableMemory + freeListSize >= size) {
    freeUp(size);                          // 必要时回收 free 链表里的池化块凑数
    this.nonPooledAvailableMemory -= size;
} else {
    // 慢路径：挂到 waiters 队列末尾，await 直到攒够 size 或超时
    // 超时：throw new BufferExhaustedException("Failed to allocate " + size
    //     + " bytes within the configured max blocking time " + maxTimeToBlockMs + " ms. ...")
}
```

三个设计点：

1. **池化复用**：等于 `batch.size` 的缓冲释放后进 free 链表循环使用（`deallocate`），避免高频 GC；非池化尺寸的大块释放后只归还额度， buffer 本身丢弃。
2. **公平防饿死**：类 javadoc 明确「所有内存优先给等待最久的线程」，waiters 是 FIFO，队首被 signal。否则一个大请求可能被无数小请求持续插队，永远凑不齐。
3. **硬上限**：`size > totalMemory` 直接 `IllegalArgumentException`。典型触发是把 `batch.size` 配得比 `buffer.memory` 还大——此时任何新批次都分配不出来。

**边界/代价**：`BUFFER_MEMORY_DOC` 明说这**不是硬内存上限**——压缩缓冲、在途请求等额外内存不在其内。缓冲打满的根因几乎总是「发送速度 < 生产速度」：broker 慢、网络慢、`acks=all` 等待久、分区 leader 不均。单纯调大 `buffer.memory` 只是把阻塞延后，并放大故障时的内存占用与丢失窗口。

**实践/排查**：盯 `bufferpool-wait-ratio`（appender 等待时间占比）、`buffer-available-bytes`、`buffer-exhausted-rate`（因缓冲耗尽被丢弃的发送速率）。等待比持续 > 0 就该查 broker 侧延迟而不是继续加缓冲。

### 2.6 Sender#run：ready → drain → ProduceRequest

**结论**：Sender 是唯一的 I/O 线程（线程名 `kafka-producer-network-thread | <clientId>`），循环执行 `runOnce`：先处理事务/幂等状态，再 `sendProducerData` 把「就绪」的批次按 broker 节点打包发出，最后 `client.poll` 收响应。

`sendProducerData` 的关键步骤（4.0 分支）：

```java
// Sender#sendProducerData（骨架）
ReadyCheckResult result = this.accumulator.ready(metadataSnapshot, now);   // ① 哪些节点有货可发
// unknownLeaderTopics 非空 → metadata.requestUpdate(false)               // ② leader 未知先刷元数据
// ③ client.ready(node, now) 过滤：连接未就绪/在途请求已满的节点剔除
Map<Integer, List<ProducerBatch>> batches =
    this.accumulator.drain(metadataSnapshot, result.readyNodes, this.maxRequestSize, now); // ④ 按 node 取批次
addToInflightBatches(batches);
if (guaranteeMessageOrder) {           // 注意：仅当 max.in.flight == 1（见 5.5）
    for (...) this.accumulator.mutePartition(batch.topicPartition);
}
// ⑤ 过期处理：在途 + 缓冲中超过 delivery.timeout.ms 的批次 → TimeoutException
failExpiredBatches(expiredBatches, now, true);
failExpiredBatches(expiredInflightBatches, now, false);
sendProduceRequests(batches, now);     // ⑥ 组装 ProduceRequest 并 client.send
return pollTimeout;                    // ⑦ runOnce 末尾 client.poll(pollTimeout, now)
```

**① 什么叫「就绪」**——`RecordAccumulator#batchReady` 的放行条件（verbatim 核心）：

```java
long timeToWaitMs = backingOff ? retryBackoff.backoff(backoffAttempts > 0 ? backoffAttempts - 1 : 0) : lingerMs;
boolean expired = waitedTimeMs >= timeToWaitMs;
boolean sendable = full
        || expired
        || exhausted          // free.queued() > 0：有线程在等缓冲，赶紧发出去腾地方
        || closed
        || flushInProgress()
        || transactionCompleting;
```

| 放行条件 | 含义 |
| --- | --- |
| `full` | 队尾批次已满，或队列里不止一个批次 |
| `expired` | 队首批次等待时间 ≥ `linger.ms`（重试中则 ≥ 指数退避时间） |
| `exhausted` | BufferPool 有等待者——背压触发的提前发送 |
| `closed` / `flushInProgress` / `transactionCompleting` | close、flush、事务提交强制清空 |

这解释了两个常见疑问：**`linger.ms=0` 不等于不攒批**（高负载下 Sender 忙不过来，记录自然堆积成批）；**缓冲紧张时 linger 会被突破**（`exhausted` 条件）。

**④ drain 的三条规则**（`RecordAccumulator#drainBatchesForOneNode`）：

- 每个 node 维护自己的 `drainIndex`，在该 node 的分区列表上轮转起点，**避免分区饿死**；
- 跳过 muted 分区与退避中的批次；累计尺寸超过 `max.request.size` 即停（单个超大批次仍会单独成请求）；
- 幂等/事务开启时，在锁内给批次分配 `producerId/epoch/sequence`（`batch.setProducerState` + `transactionManager.incrementSequenceNumber`），然后 `batch.close()` 构建最终 `MemoryRecords`。

**⑥ 请求组装**（`Sender#sendProduceRequest`）：`ProduceRequest.Builder` 带上 `acks`、`timeoutMs=request.timeout.ms`、`transactionalId`（如有）；`client.newClientRequest(nodeId, builder, now, acks != 0, ...)`——**`acks=0` 时 expectResponse=false，根本不等响应**。broker 端如何落盘、如何等 ISR，见 [架构与请求处理流程](architecture-and-request-flow.md)。

### 2.7 响应处理：completeBatch 与重试入口

`handleProduceResponse` 对每个分区响应调 `completeBatch`（4.0 分支，要点）：

```java
if (error == Errors.MESSAGE_TOO_LARGE && batch.recordCount > 1 && ...) {
    this.accumulator.splitAndReenqueue(batch);   // 批太大：拆批重发，不消耗重试次数
} else if (error != Errors.NONE) {
    if (canRetry(batch, response, now)) {
        reenqueueBatch(batch, now);              // 重新入队，按指数退避等待下次 ready
    } else if (error == Errors.DUPLICATE_SEQUENCE_NUMBER) {
        completeBatch(batch, response);          // 幂等去重命中但元数据已淘汰：按成功处理，offset=-1
    } else {
        failBatch(batch, response, batch.attempts() < this.retries, true);
    }
    if (error.exception() instanceof InvalidMetadataException) metadata.requestUpdate(false);
} else {
    completeBatch(batch, response);              // 成功：完成 Future、触发回调、释放缓冲
}
if (guaranteeMessageOrder) this.accumulator.unmutePartition(batch.topicPartition);
```

重试资格由 `Sender#canRetry` 决定（verbatim）：

```java
return !batch.hasReachedDeliveryTimeout(accumulator.getDeliveryTimeoutMs(), now) &&
    batch.attempts() < this.retries &&
    !batch.isDone() &&
    (transactionManager == null ?
            response.error.exception() instanceof RetriableException :
            transactionManager.canRetry(response, batch));
```

而 `ProducerBatch#hasReachedDeliveryTimeout` 是 `deliveryTimeoutMs <= now - this.createdMs`——**从批次创建（首条记录入队）起算，不是从最后一次尝试起算**。这是理解「delivery.timeout.ms 与 retries 谁先生效」的钥匙（4.2、8.4）。

### 2.8 本章边界小结

| 常见误解 | 实际机制 |
| --- | --- |
| send() 返回 = 发送成功 | 只是入队成功；成功以 Future/callback 为准 |
| 每条记录一个请求 | 每 node 一个请求，携带多分区多批次 |
| linger.ms=0 就不攒批 | 负载驱动攒批依然存在；4.x 默认更是 5ms |
| buffer.memory 是硬内存上限 | 只是缓冲预算，压缩/在途内存另计 |
| 回调在业务线程执行 | 在 Sender 线程，阻塞回调 = 阻塞全局发送 |

---

## 3. 分区策略：从 murmur2 到自适应粘性分区

### 3.1 决策优先级

**结论**：分区选择是一条固定优先级的短路链（`KafkaProducer#partition`，4.0 分支 verbatim）：

```java
private int partition(ProducerRecord<K, V> record, byte[] serializedKey, byte[] serializedValue, Cluster cluster) {
    if (record.partition() != null)
        return record.partition();                       // ① 显式分区
    if (partitioner != null) {
        int customPartition = partitioner.partition(...); // ② 自定义分区器
        if (customPartition < 0) throw new IllegalArgumentException(...);
        return customPartition;
    }
    if (serializedKey != null && !partitionerIgnoreKeys) {
        return BuiltInPartitioner.partitionForKey(serializedKey,
            cluster.partitionsForTopic(record.topic()).size());  // ③ key hash
    } else {
        return RecordMetadata.UNKNOWN_PARTITION;          // ④ 交给 accumulator 的粘性逻辑
    }
}
```

| 优先级 | 条件 | 策略 |
| --- | --- | --- |
| ① | `ProducerRecord` 指定 partition | 直接使用（越界会在元数据等待/发送时报错） |
| ② | 配置了 `partitioner.class` | 自定义 `Partitioner#partition` |
| ③ | 有 key 且 `partitioner.ignore.keys=false`（默认） | `murmur2(key) % 分区数` |
| ④ | 无 key（或 ignore.keys=true） | 粘性分区，**在 RecordAccumulator 里才最终确定** |

`partitioner.ignore.keys=true` 是 3.3 引入的开关：让有 key 的记录也走粘性分区（key 仍写入日志，只是不参与路由）；使用自定义分区器时该配置无效。

### 3.2 有 key：murmur2 哈希

```java
// BuiltInPartitioner#partitionForKey
public static int partitionForKey(final byte[] serializedKey, final int numPartitions) {
    return Utils.toPositive(Utils.murmur2(serializedKey)) % numPartitions;
}
// Utils#toPositive
public static int toPositive(int number) {
    return number & 0x7fffffff;
}
```

- `Utils#murmur2` 是 32 位 MurmurHash2，种子 `0x9747b28c`，与 Kafka 早期 C++ 客户端兼容（`toPositive` 的 javadoc 警告：改动它会破坏与存量消息的分区兼容性）。
- **`toPositive` 是位与，不是绝对值**：`Integer.MIN_VALUE` 取绝对值会溢出为负，`& 0x7fffffff` 则安全。
- 哈希对象是**序列化后的 key 字节**。同一个业务 key 换序列化器（如 String → Avro）会改变路由；自定义分区器拿到的 `keyBytes` 与 `key` 对象都可用来做业务路由。
- 相同 key → 相同分区 → 分区内有序，这是「按订单号/用户 ID 保序」的基础（第 5 章）。

### 3.3 无 key 的演进：轮询 → 粘性 → 自适应粘性

| 阶段 | 版本 | 策略 | 问题/改进 |
| --- | --- | --- | --- |
| 旧轮询 | < 2.4 | 每条记录轮流换分区 | 每个分区的批次都很小，请求数多、压缩差、延迟高 |
| 粘性分区（KIP-480） | 2.4+ | 随机选一个分区「粘住」，攒够一批再换 | 批次更满、请求更少；但切换不看 broker 负载 |
| 严格均匀粘性（KIP-794） | 3.3+，4.x 默认 | 粘性 + 按 broker 负载自适应切换 | 慢 broker 少分流量，缓解长尾延迟 |

KIP-480 的动机一句话：**轮询把「批量」打散了**。无 key 场景下记录本可以去任何分区，与其每条换一个分区让所有批次都半满，不如集中写满一个再换下一个。4.x 的 `PARTITIONER_CLASS_DOC` 对默认策略的描述是：「向一个分区持续发送，直到至少产出 `batch.size` 字节」。

### 3.4 BuiltInPartitioner：切换到底何时发生

**结论**：4.x 的粘性切换由**累计字节数**驱动，并受「队列里是否还有未满批次」闸门约束；`linger.ms` 到期通过「把批次发走、清空队列」间接促成切换。面试常说的「batch 满或 linger 到期才切换」是对 KIP-480 行为的近似描述，4.x 源码更精确。

机制（`BuiltInPartitioner#updatePartitionInfo`，4.0 分支 verbatim 核心）：

```java
int producedBytes = partitionInfo.producedBytes.addAndGet(appendedBytes);
if (producedBytes >= stickyBatchSize && enableSwitch || producedBytes >= stickyBatchSize * 2) {
    // 向该分区产出足够多了，切换到下一个
    StickyPartitionInfo newPartitionInfo = new StickyPartitionInfo(nextPartition(cluster));
    stickyPartitionInfo.set(newPartitionInfo);
}
```

配合 `RecordAccumulator#append` 里的两处调用：

- `enableSwitch = allBatchesFull(dq)`：队列里还有没发走的未满批次时**禁止切换**（否则旧分区的半满批次会被晾着，直到 linger 到期）；
- `partitionChanged(...)`：拿锁后发现队列已全部满/空，会补一次 `updatePartitionInfo(..., 0, cluster, true)` 完成此前被禁用的切换，然后重试 append 到新分区。

其中 `stickyBatchSize` 就是 `batch.size`（`createBuiltInPartitioner(logContext, topic, batchSize)`）。所以实际切换点落在 **[batch.size, 2×batch.size)** 字节区间：达到 batch.size 且队列已清空就切；若队列一直有积压，最多攒到 2×batch.size 强制切。初始分区与每次切换的目标由 `nextPartition` 决定——无负载统计时在**可用分区**里均匀随机（`ThreadLocalRandom`），不是严格轮询。

**边界/代价**：

- 粘性只保证「一段时间内集中写一个分区」，**不保证各分区字节数严格相等**；分区数多、流量小时，短时间窗口内倾斜是正常的。
- 切换以「字节」计，压缩在批次 close 时才发生，`producedBytes` 用的是未压缩估算上界。
- 自定义分区器完全绕过这套逻辑（`enableAdaptivePartitioning = partitioner == null && ...`）。

### 3.5 自适应：按队列长度加权随机（KIP-794）

**结论**：默认开启的 `partitioner.adaptive.partitioning.enable=true` 让「下一个粘性分区」偏向**积压更少（即 broker 处理更快）的分区**，而不是均匀随机。

机制链路（源码锚点）：

1. `RecordAccumulator#partitionReady` 每轮 ready 检查时，统计每个可用分区 deque 的批次数 `queueSizes`，交给 `BuiltInPartitioner#updatePartitionLoadStats`；
2. 若配置了 `partitioner.availability.timeout.ms > 0`（默认 0=关闭），leader 节点「数据就绪却迟迟无法 drain」的时长（`readyTimeMs - drainTimeMs`，由 `Sender` 调 `updateNodeLatencyStats` 维护）超过阈值的分区被**临时剔除**出候选；
3. `updatePartitionLoadStats` 把队列长度**取反折叠成累积频率表**（队列越短权重越大），`nextPartition` 用 `random % 总权重` + `Arrays.binarySearch` 做加权随机；
4. 退化条件：所有分区队列等长、可用分区 < 2、或尚未给所有分区都建过批次（`batches.size() >= 分区数` 才启用）时，回到均匀随机。

**边界/代价**：自适应依据是**客户端本地队列长度**，是 broker 负载的间接信号，不是 broker 真实吞吐；它优化的是长尾延迟与倾斜，代价是分区分布不再严格均匀。对「必须均匀」的审计类场景可显式关掉（`partitioner.adaptive.partitioning.enable=false`）。

### 3.6 4.x 分区器 API 的重要变化（核实自 4.0 分支）

| 项 | 3.x | 4.0+ |
| --- | --- | --- |
| `DefaultPartitioner` / `UniformStickyPartitioner` | 存在（3.3 起标记 deprecated） | **已移除**（4.0 分支源码中不存在）；默认逻辑内置于 `KafkaProducer#partition` + `BuiltInPartitioner`，后者不实现 `Partitioner` 接口 |
| `StickyPartitionCache` | 存在 | 已移除 |
| `Partitioner#onNewBatch` | 3.3 起 `@Deprecated` 的 default 方法 | **接口中已删除**；4.x `Partitioner` 只有 `partition` + `close`（`configure` 继承自 `Configurable`） |
| `partitioner.class` | 可指定 `DefaultPartitioner` 等内置类 | 仍存在，默认 `null`（=内置逻辑）；官方文档仅另列 `RoundRobinPartitioner` |

`org.apache.kafka.clients.producer.RoundRobinPartitioner` 在 4.x 仍可用：无视 key、逐条轮询可用分区。`PARTITIONER_CLASS_DOC` 明确提示它有已知问题 **KAFKA-9965**（新批次创建时分布不均）。除非确有「逐条均匀」的硬需求，否则不建议用它替换默认粘性策略。

### 3.7 自定义 Partitioner 示例

4.x 接口只需实现 `partition` 与 `close`（可选 `configure`）。示例：按租户前缀把 VIP 租户固定到独立分区，其余走默认 hash：

```java
import org.apache.kafka.clients.producer.Partitioner;
import org.apache.kafka.common.Cluster;
import org.apache.kafka.common.utils.Utils;
import java.util.Map;

public class TenantPartitioner implements Partitioner {
    @Override
    public void configure(Map<String, ?> configs) { }

    @Override
    public int partition(String topic, Object key, byte[] keyBytes,
                         Object value, byte[] valueBytes, Cluster cluster) {
        int n = cluster.partitionsForTopic(topic).size();
        if (keyBytes == null) {
            // 无 key：交给调用方语义自定，这里简单随机（会失去粘性的批量优势）
            return java.util.concurrent.ThreadLocalRandom.current().nextInt(n);
        }
        String k = new String(keyBytes, java.nio.charset.StandardCharsets.UTF_8);
        if (k.startsWith("vip-")) {
            return 0;                       // VIP 租户独占 0 号分区（注意热点代价）
        }
        return Utils.toPositive(Utils.murmur2(keyBytes)) % n;  // 与默认策略兼容
    }

    @Override
    public void close() { }
}
```

配置：`props.put(ProducerConfig.PARTITIONER_CLASS_CONFIG, TenantPartitioner.class.getName());`

注意事项：

- 返回负数会抛 `IllegalArgumentException`；返回 ≥ 分区数的值会在发送时报错。
- **4.x 没有 `onNewBatch` 钩子**，自定义分区器感知不到批次边界；想做「新批次换分区」的旧式粘性，需要自己在 `partition` 里维护状态（并自行处理并发）。
- 自定义分区器会**关闭自适应分区**，且 `partitioner.ignore.keys` 失效。
- `partition()` 在业务线程热路径上，必须快、无锁竞争、不做 I/O。

### 3.8 边界：分区扩容会打破 key 路由

**结论**：`hash(key) % numPartitions` 中分区数一变，**绝大多数 key 的目标分区都会变**，且 Kafka 不做任何数据迁移或路由兼容。

推演：分区数 3 → 4，某 key 的 `toPositive(murmur2)` 为 10：`10 % 3 = 1`，`10 % 4 = 2`。扩容后：

- 同一 key 的新消息去分区 2，旧消息在分区 1——**「同 key 有序」跨越扩容点失效**；
- 依赖「同 key 同分区」做本地聚合/去重的消费者逻辑出错；
- 旧分区数据不会重分布，消费端必须同时处理新旧路由。

应对选项（选型视角）：

| 方案 | 做法 | 代价 |
| --- | --- | --- |
| 容量预留 | 建 topic 时按峰值规划分区数，尽量不扩 | 分区过多增加元数据/选举/端到端延迟成本 |
| 业务双写迁移 | 扩容后新旧路由并行消费一段时间再切换 | 实现复杂，需要幂等去重兜底 |
| 自定义一致性哈希 | 分区器内维护虚拟环，扩容只迁移少量 key | 失去与默认客户端的兼容性，所有客户端都要换分区器 |
| 接受乱序窗口 | 扩容期间业务容忍短暂跨分区乱序 | 仅适用于顺序不敏感场景 |

追问方向：为什么 Kafka 不用一致性哈希做默认？——默认策略要跨语言客户端字节级兼容、要 O(1) 无状态，一致性哈希需要环状态与迁移协议，复杂度不匹配「分区数很少变」的运维假设。

---

## 4. 可靠性参数：acks、重试与超时家族

### 4.1 acks 语义

| acks | 确认时机 | 丢失窗口 | 备注 |
| --- | --- | --- | --- |
| `0` | 不等任何响应，写入 socket 缓冲即算成功 | 网络丢包、broker 未收到都无感知 | **retries 失效**（客户端不知道失败）；返回 offset 恒为 -1 |
| `1` | leader 写入本地日志即确认 | leader 确认后、follower 复制前宕机 → 丢 | 4.x 默认不是它 |
| `all`（=-1） | ISR 全部确认 | 只要还有一个 ISR 存活就不丢 | **4.x 默认**；配合 `min.insync.replicas` 才有实际约束力 |

`acks=all` 的「不丢」前提是 ISR 机制正常运作：`min.insync.replicas`（默认 1）决定「至少几个副本在线才允许写入」，ISR 收缩到阈值以下时 broker 返回 `NOT_ENOUGH_REPLICAS`。副本与 ISR 的细节见 [复制与 ISR](replication-and-isr.md)。

### 4.2 超时家族与约束

| 参数 | 4.x 默认 | 管什么 | 起算点 |
| --- | --- | --- | --- |
| `max.block.ms` | 60000 | `send()` 内等元数据 + 等缓冲的总预算 | 每次 send 调用 |
| `linger.ms` | **5**（4.0 起；3.x 为 0） | 批次未满时的最大等待 | 队首批次创建 |
| `request.timeout.ms` | 30000 | 单次 ProduceRequest 等响应 | 每次请求发出 |
| `delivery.timeout.ms` | 120000 | 一条记录从入队到「报告成功/失败」的总上限 | **批次创建（首条入队）** |
| `retry.backoff.ms` | 100 | 重试退避初始值 | 每次失败后 |
| `retry.backoff.max.ms` | 1000 | 重试退避上限 | — |

**约束**：`delivery.timeout.ms ≥ linger.ms + request.timeout.ms`。`KafkaProducer#configureDeliveryTimeout`（4.0 分支 verbatim 核心）：

```java
if (deliveryTimeoutMs < lingerAndRequestTimeoutMs) {
    if (config.originals().containsKey(DELIVERY_TIMEOUT_MS_CONFIG)) {
        // 用户显式配了不一致的值：直接拒绝
        throw new ConfigException(DELIVERY_TIMEOUT_MS_CONFIG
            + " should be equal to or larger than " + LINGER_MS_CONFIG + " + " + REQUEST_TIMEOUT_MS_CONFIG);
    } else {
        // 未显式配置：自动抬到 linger + request 并打 warn
        deliveryTimeoutMs = lingerAndRequestTimeoutMs;
    }
}
```

**一条记录的时间线**（默认参数）：

```text
t=0        首条记录入队，ProducerBatch 创建（createdMs=0）
t≤5ms      linger 到期或 batch 满 → drain → 第 1 次 ProduceRequest
t≈30s      若无响应，request.timeout.ms 到期 → 可重试错误
t=30s+退避  第 2 次尝试（退避 100ms 起，指数增长，上限 1s）
...        反复重试，直到成功 / 不可重试错误 / attempts 达到 retries
t=120s     delivery.timeout.ms 到期：无论还在缓冲还是在途，
           Sender#failExpiredBatches 以 TimeoutException 终结
           （"Expiring N record(s) for tp: X ms has passed since batch creation"）
```

所以「retries 与 delivery.timeout.ms 谁先生效」的答案是：**两者都是闸门，先到先关**。默认 `retries=Integer.MAX_VALUE` 时，实际兜底的是 delivery.timeout.ms；把 retries 调小则可能提前失败。注意 delivery 超时**不保证消息没写进 broker**——在途批次超时后 broker 可能已落盘，只是客户端不再等确认（幂等场景的后续处理见 5.3）。

### 4.3 重试退避是指数级的（4.x 核实）

`RecordAccumulator` 构造器（4.0 分支）：

```java
this.retryBackoff = new ExponentialBackoff(retryBackoffMs,
        CommonClientConfigs.RETRY_BACKOFF_EXP_BASE,   // 2
        retryBackoffMaxMs,
        CommonClientConfigs.RETRY_BACKOFF_JITTER);    // 0.2
```

`batchReady` 对重试中的批次用 `retryBackoff.backoff(attempts - 1)` 计算等待。即：**100ms 起步、每次失败 ×2、±20% 抖动、封顶 1000ms**。`RETRY_BACKOFF_MS_DOC` 原话：「This value is the initial backoff value and will increase exponentially for each failed request, up to the retry.backoff.max.ms value.」若 `retry.backoff.ms > retry.backoff.max.ms`，退化为固定值（=max）并打 warn（`CommonClientConfigs#warnDisablingExponentialBackoff`）。旧资料里「重试固定间隔 100ms」的说法在 4.x 不再准确。

### 4.4 enable.idempotence：默认开启与隐式约束

**结论**：`enable.idempotence` 自 3.0 默认 `true`。幂等要求 `acks=all`、`retries>0`、`max.in.flight.requests.per.connection≤5`；4.x 的校验逻辑在 `ProducerConfig#postProcessAndValidateIdempotenceConfigs`（3.x 在 KafkaProducer 构造器里，行为也有差异）。

4.0 分支的行为矩阵（核实自源码）：

| 配置情形 | 4.x 行为 |
| --- | --- |
| 默认（未显式配 enable.idempotence） | 幂等开启 |
| 未显式开幂等，但配了 `acks=1` 或 `retries=0` | **静默关闭幂等**（log.info「Idempotence will be disabled because ...」），不抛异常 |
| 显式 `enable.idempotence=true` + `acks!=all` | `ConfigException: Must set acks to all in order to use the idempotent producer...` |
| 显式 `enable.idempotence=true` + `retries=0` | `ConfigException: Must set retries to non-zero when using the idempotent producer.` |
| 幂等开启（含默认）+ `max.in.flight>5` | **一律 `ConfigException`**（「must be set to at most 5」） |
| 配了 `transactional.id` 但幂等被关 | `ConfigException: Cannot set a transactional.id without also enabling idempotence.` |

源码里的关键注释直接点破了 5 的来历：

```java
// max.in.flight.requests.per.connection should be less than or equal to 5 when idempotence producer enabled
// to ensure message ordering. The value 5 is aligned with ProducerStateEntry#NUM_BATCHES_TO_RETAIN.
private static final int MAX_IN_FLIGHT_REQUESTS_PER_CONNECTION_FOR_IDEMPOTENCE = 5;
```

**边界**：幂等只保证「单 producer 会话、单分区内不重」，producer 重启（无事务 ID）后 PID 变化，跨会话去重无能为力；跨分区原子性要靠事务。PID/epoch/序列号的完整原理见 [幂等与事务](exactly-once-and-transactions.md)，本章只用到「broker 按序列号校验与去重」这一结论（第 5 章展开）。

**实践**：4.x 下「防丢三件套」`acks=all + enable.idempotence=true + retries>0` 已是默认，真正要显式配置的是 `min.insync.replicas≥2`（topic 级）与业务侧的失败处理；完整配置清单见 [可靠性与消息积压](reliability-and-backlog.md)。

---

## 5. 顺序性保证：幂等为什么允许 5 个在途请求

### 5.1 前提：Kafka 只保证分区内有序

消息在分区日志里按追加顺序存储，消费者按 offset 顺序拉取——**有序性的单位是分区**。跨分区没有任何顺序承诺；「全局有序」只能靠单分区（代价见 5.6）。生产者的任务因此是：**让同一分区内的批次按发送顺序落盘，即使发生重试**。

### 5.2 未开幂等：max.in.flight>1 + 重试 = 乱序

设 `enable.idempotence=false`、`max.in.flight=5`、`retries>0`，向分区 P 连续发批次 A（记录 1~10）、B（记录 11~20）：

| 时刻 | 事件 | 分区 P 日志 |
| --- | --- | --- |
| t1 | A 发出（在途） | 空 |
| t2 | B 发出（在途，连接上最多 5 个未确认请求） | 空 |
| t3 | A 遇 `NOT_LEADER_OR_FOLLOWER`（leader 切换），进入重试退避 | 空 |
| t4 | B 成功落盘 | [11~20] |
| t5 | A 重试成功落盘 | [11~20, 1~10] ← **乱序** |

根因：未开幂等时 broker 不识别批次身份，谁先到谁先写；客户端也不保证同分区只有一个在途批次。此时的选项只有两个，都有代价：

- `max.in.flight.requests.per.connection=1`：同连接串行，保序但吞吐大跌（每个请求独占一个 RTT）；
- `retries=0`：不重试就不乱序，但任何瞬时错误直接丢消息。

### 5.3 开启幂等：序列号 + broker 校验 + 去重窗口

幂等开启后，同样的 A/B 场景不会乱序，机制分三层（源码锚点均已对照 4.0 分支）：

**① 客户端：drain 时分配单调序列号。** `RecordAccumulator#drainBatchesForOneNode` 在锁内执行：

```java
batch.setProducerState(producerIdAndEpoch,
    transactionManager.sequenceNumber(batch.topicPartition), isTransactional);
transactionManager.incrementSequenceNumber(batch.topicPartition, batch.recordCount);
transactionManager.addInFlightBatch(batch);
```

A 拿到 baseSequence=0，B 拿到 10（按记录数递增），**顺序在发出前就已编码进批次**。

**② broker：只接受「下一个」序列号。** `ProducerAppendInfo#checkSequence` 要求 `inSequence(lastSeq, appendFirstSeq)`：

```java
private boolean inSequence(int lastSeq, int nextSeq) {
    return nextSeq == lastSeq + 1L || (nextSeq == 0 && lastSeq == Integer.MAX_VALUE);
}
```

B（seq=10）先于 A 到达时，broker 期望 0，直接抛 `OutOfOrderSequenceException` 拒写——**乱序在 broker 侧被物理拦截**。

**③ 客户端：把「被拒的后来者」重试到「失败的前驱」之后。** `TransactionManager#canRetry` 对 `OUT_OF_ORDER_SEQUENCE_NUMBER` 的处理（4.0 分支，简化）：非「下一个期望批次」的 OOS 错误一律重试；幂等 producer 在确认序列出现空洞时请求 epoch bump（`requestIdempotentEpochBumpForPartition`，经 InitProducerId 提升 epoch 并把该分区序列重置为 0）。于是 t5 时刻 A 重试成功（seq=0 被接受），随后 B 重试成功（seq=10 被接受），日志恢复 [1~10, 11~20]。

**去重窗口**：A 的「失败」可能只是响应丢了、broker 其实已写入。重试的 A 到达时，broker 用 `ProducerStateEntry#findDuplicateBatch` 在缓存的批次元数据里按 `(baseSequence, lastSequence)` 精确匹配：

```java
public Optional<BatchMetadata> findDuplicateBatch(RecordBatch batch) {
    if (batch.producerEpoch() != producerEpoch) return Optional.empty();
    else return batchWithSequenceRange(batch.baseSequence(), batch.lastSequence());
}
```

命中即判定重复，不再追加。若序列号已前进到缓存窗口之外（`DUPLICATE_SEQUENCE_NUMBER` 错误），`Sender#completeBatch` 按成功处理但 offset=-1——「确实写过了，只是没法告诉你写在哪」。

### 5.4 为什么上限恰好是 5

`ProducerStateEntry`（storage 模块，4.0 分支）：

```java
public static final int NUM_BATCHES_TO_RETAIN = 5;
private void addBatchMetadata(BatchMetadata batch) {
    if (batchMetadata.size() == ProducerStateEntry.NUM_BATCHES_TO_RETAIN) batchMetadata.removeFirst();
    batchMetadata.add(batch);
}
```

broker 每个 (PID, 分区) 只保留**最近 5 个批次**的元数据用于去重。若允许同分区超过 5 个批次在途，一个迟到的重试批次可能已被挤出窗口：broker 认不出它是重复，要么误判乱序、要么造成重复写入。`MAX_IN_FLIGHT_REQUESTS_PER_CONNECTION_DOC` 原话：「because broker only retains at most 5 batches for each producer. If the value is more than 5, previous batches may be removed on broker side.」

注意 `max.in.flight` 的口径是**每连接**（跨分区共享），而约束的本质是**每分区在途批次数 ≤ 5**；drain 的轮转与请求打包方式保证后者不超过前者。这就是「幂等 + max.in.flight=5 仍保序」的完整答案：**保序靠序列号校验与重试，去重靠 5 批次窗口，二者都不要求串行**。

### 5.5 一个容易讲错的细节：mutePartition 与幂等无关

很多资料说「幂等开启后 producer 会 mute 分区保证顺序」。4.0 源码不是这样：`KafkaProducer#newSender` 传给 Sender 的 `guaranteeMessageOrder` 参数是 **`maxInflightRequests == 1`**，与幂等开关无关。也就是说：

- `max.in.flight=1`（无论是否幂等）：drain 后 `mutePartition`，响应回来才 `unmutePartition`，同分区串行；
- `max.in.flight=5` + 幂等（默认组合）：**不 mute**，同分区可以有多个在途批次，顺序完全由 5.3 的序列号机制兜底。

另有一个兜底路径：批次在本地过期（delivery timeout）但已发出过时，`Sender#failExpiredBatches` 调 `transactionManager.markSequenceUnresolved`，后续 `maybeResolveSequences` 等在途批次全部落定后判断空洞是否真实存在，必要时 bump epoch 重置序列——保证「过期」不会把序列号状态搞脏。

### 5.6 全局有序与业务 key 路由的代价

| 目标 | 做法 | 代价 |
| --- | --- | --- |
| 全局严格有序 | 单分区 topic + 单消费者串行处理 | 吞吐上限 = 单分区单线程；无法水平扩展；broker 单点压力 |
| 业务实体有序（推荐） | 按订单号/用户 ID 做 key，同实体同分区 | 实体间无序；热 key 导致分区倾斜 |
| 分区内有序 + 消费并行 | 多分区，消费者按分区分配 | 消费端并行度 ≤ 分区数（见 [消费者与重平衡](consumer-and-rebalance.md)） |

热 key 的缓解：key 加盐拆散（放弃该 key 的严格有序）、自定义分区器隔离 VIP（3.7 示例）、或业务侧接受局部乱序后用版本号/时间戳排序。**先问「到底需要多大范围的有序」，再选分区策略**——这是选型层最重要的一问。

---

## 6. 批量与压缩调优：吞吐与延迟的权衡

### 6.1 参数速查（4.x 默认值，官方文档核实）

| 参数 | 默认 | 调大的效果 | 调大的代价 |
| --- | --- | --- | --- |
| `batch.size` | 16384（16KB） | 批次更满、请求更少、压缩更好 | 每分区预分配缓冲，内存占用上升；低流量时批次迟迟不满（靠 linger 兜底） |
| `linger.ms` | **5**（4.0 起） | 攒批更充分 | 每条记录最多多等 linger 毫秒 |
| `compression.type` | none | gzip/snappy/lz4/zstd 降低网络与磁盘字节 | CPU 开销；gzip 最耗 CPU，zstd/lz4 均衡 |
| `buffer.memory` | 33554432（32MB） | 抗突发、背压更晚出现 | 故障时积压更多、内存更大 |
| `max.request.size` | 1048576（1MB） | 单请求携带更多批次/更大消息 | broker 需同步调 `message.max.bytes` |
| `max.in.flight.requests.per.connection` | 5 | 管道更满 | 未开幂等时乱序风险（第 5 章） |

压缩按**整批**进行（`COMPRESSION_TYPE_DOC`：「Compression is of full batches of data」），所以 linger/batch.size 越大压缩率越高——批量与压缩是互相放大的关系，压缩算法与零拷贝的底层原理见 [高性能与零拷贝](high-performance-and-zero-copy.md)。

### 6.2 吞吐 vs 延迟

| 维度 | 偏吞吐 | 偏延迟 |
| --- | --- | --- |
| linger.ms | 20~100 | 0~5 |
| batch.size | 64KB~256KB | 16KB 或更小 |
| compression.type | lz4 / zstd | none 或 lz4 |
| acks | all（幂等默认） | all（不建议为延迟牺牲可靠性；真不在乎才 0/1） |
| 请求数/秒 | 少而大 | 多而小 |
| 单条端到端延迟 | 高（攒批等待） | 低 |
| broker 压力 | 请求少、顺序写大块 | 请求多、小包 |

4.0 把 linger.ms 默认改成 5 的官方理由（`LINGER_MS_DOC`）：「更大批量的效率收益通常带来相近甚至更低的生产者延迟」——攒批减少请求数与 broker 开销，省下的时间往往超过 5ms 等待。**默认值本身就是官方给出的权衡答案**，没有特殊理由不必改回 0。

### 6.3 典型场景参数组合

| 场景 | 组合 | 说明 |
| --- | --- | --- |
| 低延迟业务消息 | 默认即可（linger=5, batch=16KB, acks=all, 幂等） | 再往下压延迟收益有限，先查 broker 侧 |
| 高吞吐日志/埋点 | `linger.ms=50~100`、`batch.size=131072`、`compression.type=lz4`、`buffer.memory=67108864` | 用可接受的百毫秒延迟换数倍吞吐 |
| 大消息（>1MB） | producer `max.request.size` ↑ + broker `message.max.bytes` ↑（或 topic 级 `max.message.bytes`）+ `replica.fetch.max.bytes` ↑ + consumer `max.partition.fetch.bytes` ↑（及 `fetch.max.bytes`） | 全链路必须同步，完整清单见 7.3；更推荐拆消息/对象存储+引用 |
| 关键金融写入 | 默认 + topic `min.insync.replicas=2` + 同步 get() 或回调兜底 | 可靠性优先，吞吐让位 |

### 6.4 背压与选型权衡

缓冲打满时的行为链：`BufferPool` 阻塞 → 超过 `max.block.ms` 抛 `BufferExhaustedException` → 业务线程感知失败。这是**有意设计的背压**：宁可让生产者慢下来/失败，也不无限吃内存。选型时的三个权衡：

1. **buffer.memory 不是越大越好**：它决定「broker 故障时你能积压多少」，积压越多故障恢复后的洪峰越大、进程 OOM 风险越高；
2. **linger 与 delivery.timeout 联动**：把 linger 调到 500ms 而 request.timeout 保持 30s 没问题，但 delivery.timeout 必须 ≥ 两者之和（4.2 约束）；
3. **压缩选型看 CPU 预算**：客户端 CPU 富余选 zstd（压缩率高），CPU 紧张选 lz4（快），跨语言兼容场景 snappy 最稳。

---

## 7. 常见异常与排查

### 7.1 异常速查表

| 异常 | 触发条件 | 源码锚点 | 处理方向 |
| --- | --- | --- | --- |
| `TimeoutException`（元数据） | `max.block.ms` 内拿不到 topic/分区元数据 | `KafkaProducer#waitOnMetadata` | 查 bootstrap 地址、topic 是否存在、自动创建是否关闭、ACL |
| `TimeoutException`（交付） | 批次创建后超过 `delivery.timeout.ms` | `Sender#failExpiredBatches`（文案「Expiring N record(s) ... ms has passed since batch creation」） | 查 broker 延迟、ISR、网络；区分「在途超时」与「缓冲积压超时」 |
| `BufferExhaustedException` | 缓冲分配阻塞超过 `max.block.ms` | `BufferPool#allocate` | 发送速度 < 生产速度：查 broker/网络，评估 buffer.memory 与限流 |
| `RecordTooLargeException`（客户端） | 序列化后 > `max.request.size` 或 > `buffer.memory` | `KafkaProducer#ensureValidRecordSize` | 拆消息或按 7.3 全链路清单调大配置 |
| `RecordTooLargeException`（broker） | 批次 > broker `message.max.bytes`（默认 1048588） | `Sender#completeBatch` 处理 `MESSAGE_TOO_LARGE` | 多记录批次会**自动拆批重发**；单条超大只能调配置 |
| `IllegalArgumentException` | 分配尺寸 > `buffer.memory` 硬上限（如 batch.size 配得比 buffer.memory 大） | `BufferPool#allocate` | 修正配置比例 |
| `NotEnoughReplicasException` / `NotEnoughReplicasAfterAppendException` | acks=all 且 ISR < `min.insync.replicas` | 可重试错误，走 `Sender#canRetry` | 查副本存活与 ISR 收缩（见 [复制与 ISR](replication-and-isr.md)） |
| `ConfigException` | 幂等冲突显式配置、delivery < linger+request 等 | `ProducerConfig#postProcessAndValidateIdempotenceConfigs`、`KafkaProducer#configureDeliveryTimeout` | 按 4.2/4.4 矩阵修正 |
| `SerializationException` | 序列化器类型不匹配/失败 | `KafkaProducer#doSend` | 检查 key/value 类型与序列化器 |
| `UnknownTopicOrPartitionException` | topic 不存在（自动创建关闭）或无 Describe 权限 | `Sender#completeBatch` 触发元数据刷新 | 预建 topic、查 ACL |
| `ProducerFencedException` | 同 transactional.id 的旧 producer 被新 epoch  fencing | `TransactionManager` | 见 [幂等与事务](exactly-once-and-transactions.md) |

### 7.2 TimeoutException 的两张面孔

排查第一步是**看异常文案**：

- 「Topic X not present in metadata after 60000 ms」→ 元数据问题，发生在 `send()` 调用栈里，与 broker 写入能力无关；
- 「Expiring N record(s) for topic-partition: 120000 ms has passed since batch creation」→ 交付超时，记录可能已在缓冲排队很久（`record-queue-time-avg` 高），也可能在途反复重试（`record-retry-rate` 高）。

两者的处置完全不同：前者查连接/元数据，后者查吞吐与延迟。注意交付超时后消息**可能已写入 broker**（在途超时场景），业务重试必须配合幂等或业务去重。

### 7.3 RecordTooLargeException 的三道闸

一条大消息要过三关，任何一关失败都报同名异常但文案不同：

| 闸 | 位置 | 限制 | 默认 |
| --- | --- | --- | --- |
| ① | 客户端 `ensureValidRecordSize` | `max.request.size` | 1048576 |
| ② | 客户端 `ensureValidRecordSize` / `BufferPool` | `buffer.memory` | 33554432 |
| ③ | broker | `message.max.bytes`（topic 级 `max.message.bytes`） | 1048588（官方 4.0 文档核实） |

broker 拒绝（`MESSAGE_TOO_LARGE`）时，若批次含多条记录，`Sender#completeBatch` 会 `splitAndReenqueue` 拆批重发且不消耗重试次数（`batch-split-rate` 指标可见）；单条记录超大则只能失败。

**大消息全链路配置清单**（与 6.3 同一口径；默认值均核实自官方 4.0 生成文档）：

| 端 | 配置 | 4.x 默认 | 作用 |
| --- | --- | --- | --- |
| producer | `max.request.size` | 1048576 | 单个 ProduceRequest 上界（闸①） |
| producer | `buffer.memory` | 33554432 | 缓冲预算，单条不得超过（闸②） |
| broker | `message.max.bytes` | 1048588 | broker 接受的批次上界（闸③） |
| topic | `max.message.bytes` | 1048588（server 默认即 `message.max.bytes`） | topic 级覆盖闸③，可单独放大某 topic |
| broker（复制） | `replica.fetch.max.bytes` | 1048576 | follower 拉取上界；不调大则大消息复制不动、ISR 收缩 |
| consumer | `max.partition.fetch.bytes` | 1048576 | 每分区单次返回数据上界 |
| consumer | `fetch.max.bytes` | 52428800 | 单次 fetch 请求总数据上界 |

注意两端语义不同：producer/broker 侧是**硬拒绝**（抛异常）；consumer 侧不是绝对上限——官方文档明确「若第一个 record batch 超过限制仍会完整返回」以保证消费能推进，但仍应调大以避免反复只拉回一个超大批次的低效 fetch。日志侧的尺寸约束见 [日志存储与索引](log-storage-and-index.md)。

### 7.4 拦截器：ProducerInterceptor

4.0 分支的公开接口只有三个方法（`onSendError` 是内部 `ProducerInterceptors` 包装类的方法，不在接口上）：

```java
public interface ProducerInterceptor<K, V> extends Configurable, AutoCloseable {
    // 业务线程：序列化与分区计算之前调用，可修改 record（修改 key/value 会影响分区路由）
    ProducerRecord<K, V> onSend(ProducerRecord<K, V> record);
    // Sender 线程：紧挨用户 callback 之前调用；send() 抛异常时也会被通知（exception 非 null）
    void onAcknowledgement(RecordMetadata metadata, Exception exception);
    void close();
}
```

配置 `interceptor.classes`（逗号分隔，链式执行）。典型用途：注入 traceId header、埋点、审计。边界（均出自接口 javadoc）：

- `onSend` 抛异常**不会中断发送**：异常被捕获并记日志，链上继续用上一个成功拦截器返回的 record；
- `onAcknowledgement` 抛异常被忽略；它在 Sender 线程执行，**阻塞它等于阻塞整个 producer**；
- 拦截器拿到的 record 可能已被前一个拦截器修改；javadoc 特别提醒 onSend 的 key/value 变换必须稳定一致，否则 log compaction 语义会被破坏。

### 7.5 监控指标（4.x 名称核实自 SenderMetricsRegistry / BufferPool）

| 指标 | 分组 | 看什么 |
| --- | --- | --- |
| `record-send-rate` / `record-error-rate` / `record-retry-rate` | producer-metrics（另有 producer-topic-metrics 按 topic 细分） | 发送量、失败率、重试率；重试率突增 = broker/网络异常前兆 |
| `request-latency-avg` / `request-latency-max` | producer-metrics | 请求 RTT；max 长尾看 broker 慢盘/慢节点 |
| `record-queue-time-avg` / `record-queue-time-max` | producer-metrics | 批次在缓冲里排队多久；高 = 发送跟不上或 linger 大 |
| `batch-size-avg` / `records-per-request-avg` | producer-metrics | 攒批效果；调 linger/batch.size 后看这里验证 |
| `compression-rate-avg` | producer-metrics | 压缩后/压缩前比值，越小越好 |
| `buffer-available-bytes` / `buffer-total-bytes` / `waiting-threads` | producer-metrics（RecordAccumulator 注册） | 缓冲水位与等待线程数 |
| `bufferpool-wait-ratio` / `buffer-exhausted-rate` | producer-metrics（BufferPool 注册） | 背压强度；>0 持续出现就要扩容或限流 |
| `produce-throttle-time-avg` / `produce-throttle-time-max` | producer-metrics | broker 配额限流时长 |
| `requests-in-flight` / `metadata-age` | producer-metrics | 在途请求数、元数据新鲜度 |
| `batch-split-rate` | producer-metrics | 拆批频率，对应 MESSAGE_TOO_LARGE |

JMX 域 `kafka.producer`；按 client-id / topic / node 打 tag。排查「发送慢」的标准顺序：`record-queue-time`（卡在客户端？）→ `request-latency`（卡在 broker？）→ `bufferpool-wait-ratio`（背压？）→ `record-retry-rate` + `produce-throttle-time`（重试/限流？）。

### 7.6 排查清单

1. send() 直接抛异常？→ 看 7.1 表定位是元数据、尺寸还是配置问题；
2. 回调/get() 拿到 TimeoutException？→ 按 7.2 区分两张面孔；
3. 吞吐上不去？→ 看 batch-size-avg 与 records-per-request-avg 是否太小（调 linger/batch.size），compression-rate 是否生效；
4. 延迟长尾？→ request-latency-max + 自适应分区是否被自定义分区器关闭；查 broker 侧（[架构与请求处理流程](architecture-and-request-flow.md)）；
5. 消息重复/乱序？→ 确认 enable.idempotence 实际生效（启动日志「Instantiated an idempotent producer.」），检查是否有人配了 acks=1 导致幂等被静默关闭（4.4）。

---

## 8. 高频追问集

**Q1：幂等为什么允许 max.in.flight=5 还能保序？**

期望答案：保序不靠串行，靠三层机制——客户端 drain 时给每分区批次分配单调序列号；broker 只接受 lastSeq+1 的批次（`ProducerAppendInfo#inSequence`），乱序到达直接拒写；被拒的后续批次由客户端重试到前驱成功之后（`TransactionManager#canRetry` 对 OOS 的处理）。去重靠 broker 缓存最近 5 个批次元数据（`ProducerStateEntry#NUM_BATCHES_TO_RETAIN=5`），重试命中窗口即判重。超过 5 个在途批次会把重试批次挤出窗口，所以配置上限与窗口大小对齐。加分点：指出 `mutePartition` 只在 max.in.flight=1 时启用，与幂等无关。

**Q2：粘性分区和轮询的区别？为什么 2.4 要改？**

期望答案：轮询每条记录换分区，无 key 场景下所有批次都半满，请求多、压缩差；粘性（KIP-480）集中写满一个分区再换，批次更满、请求更少。4.x 进一步自适应（KIP-794）：按各分区本地队列长度加权随机选下一个分区，慢 broker 少分流量。切换时机：累计产出 ≥ batch.size 且队列批次已满/清空，或达到 2×batch.size 强制切。加分点：4.0 移除了 DefaultPartitioner/UniformStickyPartitioner/onNewBatch，默认逻辑内置。

**Q3：buffer.memory 满了会怎样？**

期望答案：`BufferPool#allocate` 阻塞业务线程（公平 FIFO，优先满足等待最久者），直到有批次完成释放缓冲；阻塞超过 `max.block.ms` 抛 `BufferExhaustedException`。这是背压而非丢弃。根因是发送速度跟不上，调大 buffer 只是延后阻塞；应看 bufferpool-wait-ratio、request-latency 定位 broker/网络瓶颈。另注意 buffer.memory 不是硬内存上限（压缩与在途内存另计），单条超过它直接 RecordTooLargeException。

**Q4：delivery.timeout.ms 和 retries 谁先生效？**

期望答案：都是闸门，先到先关。`Sender#canRetry` 同时检查 `!hasReachedDeliveryTimeout && attempts < retries`。delivery 从批次创建（首条入队）起算，覆盖 linger + 所有请求与退避；默认 retries=Integer.MAX_VALUE，所以实际兜底是 delivery.timeout.ms=120s。把 retries 调小会提前失败。约束 delivery ≥ linger + request.timeout，显式违反抛 ConfigException，未显式配置则自动抬升。

**Q5：send() 是异步的，为什么有时还会卡住？**

期望答案：两处同步阻塞——waitOnMetadata 等元数据、BufferPool 等缓冲，共享 max.block.ms 预算（默认 60s）。序列化器/自定义分区器内部的阻塞不计入该预算。broker 全挂时每条 send 卡满 60s，可能拖垮业务线程池，应调小 max.block.ms 并预热元数据。

**Q6：acks=0 时 retries 有用吗？**

期望答案：没用。`Sender#sendProduceRequest` 里 `client.newClientRequest(..., acks != 0, ...)`，acks=0 不期待响应，客户端无从知道失败，retries 不生效，返回 offset 恒 -1。适合可丢弃数据。

**Q7：linger.ms=0 是不是就不攒批了？**

期望答案：不是。batchReady 的放行条件除 linger 到期外还有 full/exhausted/flush 等；高负载下 Sender 来不及发，记录自然堆成批。且 4.0 起默认是 5ms，官方理由是攒批效率收益通常抵消甚至降低延迟。

**Q8：分区数从 3 扩到 4，会发生什么？**

期望答案：`murmur2(key) % n` 路由变化，多数 key 换分区；同 key 跨扩容点不再有序；旧数据不迁移。应对：容量预留、双写迁移、自定义一致性哈希、或接受乱序窗口。显式指定分区号的写入不受 hash 影响，但可能越界。

**Q9：配了 acks=1，为什么没报错但幂等没了？**

期望答案：4.x 默认幂等开启，但校验逻辑区分「显式开启」与「默认开启」：未显式配 enable.idempotence 时，acks!=all 或 retries=0 会静默关闭幂等（仅 log.info）；显式 true 才抛 ConfigException。max.in.flight>5 则一律抛。排查时看启动日志是否出现「Instantiated an idempotent producer.」。

**Q10：回调里能不能做数据库写入？**

期望答案：不建议。回调在唯一的 Sender 线程执行，耗时操作会阻塞所有分区的发送与响应处理；回调里 flush() 会死锁、close(timeout) 被强制改 0。正确做法：回调里只做轻量标记/入队，重活交给业务线程池。

---

## 9. 参考资料

官方文档（4.x）：

- Producer 配置清单与默认值：https://kafka.apache.org/40/generated/producer_config.html （本文默认值核实来源；最新版见 https://kafka.apache.org/documentation/#producerconfigs）
- Broker 配置（message.max.bytes、replica.fetch.max.bytes 等）：https://kafka.apache.org/40/generated/kafka_config.html
- Topic / Consumer 配置（max.message.bytes、max.partition.fetch.bytes、fetch.max.bytes）：https://kafka.apache.org/40/generated/topic_config.html 、https://kafka.apache.org/40/generated/consumer_config.html
- 生产者设计说明：https://kafka.apache.org/documentation/#design
- KIP-480（粘性分区，2.4）：https://cwiki.apache.org/confluence/display/KAFKA/KIP-480%3A+Sticky+Partitioner
- KIP-794（严格均匀粘性分区，3.3）：https://cwiki.apache.org/confluence/display/KAFKA/KIP-794%3A+Strictly+Uniform+Sticky+Partitioner
- KIP-98（幂等与事务）：https://cwiki.apache.org/confluence/display/KAFKA/KIP-98+-+Exactly+Once+Delivery+and+Transactional+Messaging

源码锚点（apache/kafka GitHub `4.0` 分支，本文引用均已逐一核对）：

- `clients/.../producer/KafkaProducer.java`：`send`、`doSend`、`partition`、`waitOnMetadata`、`ensureValidRecordSize`、`configureDeliveryTimeout`、`newSender`（guaranteeMessageOrder = maxInflightRequests == 1）、`flush`、`close`
- `clients/.../producer/ProducerConfig.java`：`CONFIG` 默认值、`postProcessAndValidateIdempotenceConfigs`、`MAX_IN_FLIGHT_REQUESTS_PER_CONNECTION_FOR_IDEMPOTENCE`
- `clients/.../producer/internals/RecordAccumulator.java`：`append`、`tryAppend`、`appendNewBatch`、`partitionChanged`、`batchReady`、`partitionReady`、`drainBatchesForOneNode`、`expiredBatches`、`mutePartition`、`ExponentialBackoff` 构造
- `clients/.../producer/internals/Sender.java`：`run`、`runOnce`、`sendProducerData`、`sendProduceRequest`、`completeBatch`、`canRetry`、`failExpiredBatches`、`getExpiredInflightBatches`
- `clients/.../producer/internals/BufferPool.java`：`allocate`、`deallocate`（BufferExhaustedException / IllegalArgumentException）
- `clients/.../producer/internals/BuiltInPartitioner.java`：`partitionForKey`、`peekCurrentPartitionInfo`、`updatePartitionInfo`、`updatePartitionLoadStats`、`nextPartition`
- `clients/.../producer/internals/ProducerBatch.java`：`tryAppend`、`hasReachedDeliveryTimeout`（createdMs 起算）、`setProducerState`
- `clients/.../producer/internals/TransactionManager.java`：`canRetry`（OOS/UNKNOWN_PRODUCER_ID）、`handleFailedBatch`、`markSequenceUnresolved`、`maybeResolveSequences`、`handleCompletedBatch`
- `clients/.../producer/Partitioner.java`：4.0 仅 `partition` + `close`；`RoundRobinPartitioner.java`（KAFKA-9965 提示见 PARTITIONER_CLASS_DOC）；`ProducerInterceptor.java`：4.0 仅 `onSend` / `onAcknowledgement` / `close`
- `clients/.../common/utils/Utils.java`：`murmur2`、`toPositive`
- `clients/.../CommonClientConfigs.java`：`DEFAULT_RETRY_BACKOFF_MS=100`、`DEFAULT_RETRY_BACKOFF_MAX_MS=1000`、`RETRY_BACKOFF_EXP_BASE=2`、`RETRY_BACKOFF_JITTER=0.2`
- `storage/.../log/ProducerStateEntry.java`：`NUM_BATCHES_TO_RETAIN=5`、`findDuplicateBatch`、`addBatchMetadata`
- `storage/.../log/ProducerAppendInfo.java`：`checkSequence`、`inSequence`、`checkProducerEpoch`
- `clients/.../producer/internals/SenderMetricsRegistry.java`：指标名与分组

未验证项说明：`DefaultPartitioner`/`UniformStickyPartitioner`/`StickyPartitionCache` 的移除以「4.0 分支对应路径 404、3.9 分支仍存在且 onNewBatch 标记 @Deprecated(since 3.3)」为据；具体移除 KIP 编号未逐一核对，故正文不引用编号。broker 端去重的完整调用链（UnifiedLog 侧）未展开，相关结论以 `ProducerStateEntry`/`ProducerAppendInfo` 两个锚点为准。

---

## 附：一页速记

1. **send() = 入队**：拦截器 → 等元数据 → 序列化 → 算分区 → 尺寸校验 → RecordAccumulator.append → （批满/新批）唤醒 Sender；主线程与 Sender 线程之间隔着每分区一把锁的批次队列 + 32MB BufferPool。
2. **分区优先级**：显式分区 > 自定义分区器 > `toPositive(murmur2(key)) % n` > 粘性（无 key）。粘性切换看累计字节（≥batch.size 且队列清空，或 ≥2×batch.size），4.x 默认再按队列长度加权自适应（KIP-794）。4.0 移除 DefaultPartitioner/onNewBatch，linger.ms 默认 0→5。
3. **超时三兄弟**：max.block.ms（60s）管 send 内阻塞；request.timeout.ms（30s）管单次请求；delivery.timeout.ms（120s）从批次创建起算管总寿命，与 retries（默认 MAX_VALUE）先到先关。重试退避 100ms 起指数 ×2、抖动 ±20%、封顶 1s。
4. **幂等默认开**（3.0+）：要求 acks=all、retries>0、max.in.flight≤5；4.x 里默认开启时冲突配置会静默关幂等，显式开启才抛 ConfigException。
5. **保序不靠串行**：序列号在 drain 时分配，broker 只收 lastSeq+1，乱序拒写后客户端重试；去重窗口 = 最近 5 批（NUM_BATCHES_TO_RETAIN），这就是 max.in.flight≤5 的来历。mutePartition 只在 max.in.flight=1 时启用。
6. **背压是特性**：buffer 满 → 阻塞 max.block.ms → BufferExhaustedException；大消息过三道闸（max.request.size / buffer.memory / message.max.bytes=1048588）。
7. **排查口诀**：queue-time 高查客户端，request-latency 高查 broker，wait-ratio 高查背压，retry-rate 高查重试/限流；TimeoutException 先看文案分清「元数据」还是「交付」。
8. **扩容警示**：分区数一变，key 路由全变、同 key 有序跨点失效、数据不迁移——分区数要按峰值预留。

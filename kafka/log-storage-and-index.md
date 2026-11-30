# Kafka 日志存储与稀疏索引

> 一句话概括：Kafka 把每个分区实现为「只追加的分段日志文件 + 每 4KB 数据才记一条的稀疏索引」，
> 写入只进页缓存、读取靠「跳表定位段 → 二分稀疏索引 → 顺序扫描 ≤4KB」三级定位，
> 用「索引 mmap、数据 sendfile」的分工和「副本而非 fsync」的持久性模型，换来了磁盘上的高吞吐。

预计阅读时间：大约 85 分钟

所属主题：[Kafka 常见面试题总结](summary.md)

**版本基线**：Apache Kafka 4.x（4.0 ~ 4.4，仅 KRaft，无 ZooKeeper）。源码锚点对照 apache/kafka GitHub `4.0` / `4.1` 分支核实。需要特别注意 4.x 存储层的类迁移与语言迁移：

| 类 | 3.x 旧位置 | 4.0 | 4.1+（本文主锚点） |
| --- | --- | --- | --- |
| 分区日志主类 | `kafka.log.Log`（Scala，3.1 起更名 `kafka.log.UnifiedLog`，3.0.0/3.1.0 tag 证实） | `kafka.log.UnifiedLog`（Scala，core 模块）；storage 模块的 Java `UnifiedLog` 仅含 producer 状态静态辅助方法 | `org.apache.kafka.storage.internals.log.UnifiedLog`（Java，完整实现，Scala 版删除） |
| `LogSegment` / `OffsetIndex` / `TimeIndex` / `AbstractIndex` / `LocalLog` / `LogSegments` / `LogLoader` / `LogConfig` / `TransactionIndex` | `kafka.log.*`（Scala） | 已迁至 `org.apache.kafka.storage.internals.log.*`（Java） | 同 4.0 |
| `LogCleaner` / `Cleaner` / `LogCleanerManager` | `kafka.log.*`（Scala） | 仍在 core 模块（Scala） | 已迁至 storage 模块 Java（`org.apache.kafka.storage.internals.log.*`，core Scala 版删除） |
| `GroupMetadataManager` | `kafka.coordinator.group.*`（Scala） | 仍在 core 模块（Scala） | 已迁至 group-coordinator 模块 Java（`org.apache.kafka.coordinator.group.GroupMetadataManager`） |

一个容易误传的点：索引查找方法在 Scala/Java 版里**都叫 `lookup`**（`OffsetIndex#lookup`、`TimeIndex#lookup`，二分实现都在 `AbstractIndex#largestLowerBoundSlotFor`），4.x 变化的是包路径（`kafka.log` → `org.apache.kafka.storage.internals.log`），不是方法名。本文所有代码片段均摘自上述分支真实源码（个别标注「节选/简化」），未验证的行为会明确说明。

---

## 0. 阅读路线

| 读者 | 建议阅读 | 关注点 |
| --- | --- | --- |
| 初级 / 刚接触 Kafka | 第 1 章、第 4.1~4.2 节、第 6.1~6.2 节、第 9 章 Q1/Q3/Q4 | 分区日志长什么样、offset 怎么定位、delete 与 compact 的区别 |
| 中级 / 日常开发 | 全部，重点第 2、3、4、5 章 | 写入路径、稀疏索引格式与 mmap、三级定位、按时间戳查找 |
| 高级 / 准备面试深挖 | 第 3.4~3.7、4.3~4.5、6.3~6.6、第 8 章 | 索引密度账本、warm 区二分、compact 保留规则、崩溃恢复与排查 |
| 资深 / 做技术选型 | 第 2.5、3.6、6.6、7.3、8.4~8.5 节 | fsync 与副本的持久性权衡、mmap/sendfile 分工、compact 适用边界、JBOD 与分层存储 |

目录：

1. 分区日志：只追加的分段文件序列
2. 写入路径：从 append 到页缓存
3. 稀疏索引：8 字节一条的「目录页」
4. 给定 offset 如何定位消息
5. 按时间戳查找：offsetsForTimes
6. 日志清理：delete 与 compact
7. `__consumer_offsets`：把消费进度也变成日志
8. 边界与排查
9. 高频追问集
10. 参考资料

---

## 1. 分区日志：只追加的分段文件序列

### 1.1 结论

一个 topic-partition 在 broker 磁盘上就是**一个目录**；目录里是若干 **segment（日志段）**，每段由一组同名文件构成；任何时刻只有一个 **active segment** 接受写入，写满或超时后「滚动（roll）」出新段。消息永远只追加到 active segment 末尾，**从不修改、从不插入**——这是 Kafka 全部存储设计的出发点。

### 1.2 目录布局

`log.dirs` 指定的每个数据目录下，按 `topic-partition` 命名子目录（`LocalLog#logDirName`：`topic + "-" + partition`）：

```text
/data/kafka-logs/                          # log.dirs 之一
├── .kafka_cleanshutdown                   # 正常关闭标记（目录级，非分区级），见 8.2
├── orders-0/                              # topic=orders, partition=0
│   ├── 00000000000000000000.log           # 段 1：消息数据（baseOffset=0）
│   ├── 00000000000000000000.index         # 段 1：位移索引
│   ├── 00000000000000000000.timeindex     # 段 1：时间戳索引
│   ├── 00000000000000000000.txnindex      # 段 1：事务索引（中止事务清单）
│   ├── 00000000000000000000.snapshot      # producer 状态快照（幂等/事务恢复用）
│   ├── 00000000000005242880.log           # 段 2：baseOffset=5242880
│   ├── 00000000000005242880.index
│   ├── 00000000000005242880.timeindex
│   ├── 00000000000005242880.txnindex
│   ├── 00000000000010485760.log           # 段 3（active segment）
│   ├── 00000000000010485760.index
│   ├── 00000000000010485760.timeindex
│   ├── 00000000000010485760.txnindex
│   ├── leader-epoch-checkpoint            # leader epoch → startOffset 映射
│   └── partition.metadata                 # topic ID 等分区元数据
└── orders-1/
    └── ...
```

文件名常量全部可在 `LogFileUtils`（`org.apache.kafka.storage.internals.log.LogFileUtils`）核实：`LOG_FILE_SUFFIX=".log"`、`INDEX_FILE_SUFFIX=".index"`、`TIME_INDEX_FILE_SUFFIX=".timeindex"`、`TXN_INDEX_FILE_SUFFIX=".txnindex"`、`PRODUCER_SNAPSHOT_FILE_SUFFIX=".snapshot"`、`DELETED_FILE_SUFFIX=".deleted"`、`CLEANED_FILE_SUFFIX=".cleaned"`、`SWAP_FILE_SUFFIX=".swap"`；`leader-epoch-checkpoint` 见 `LeaderEpochCheckpointFile`（storage 模块 checkpoint 包），`partition.metadata` 见 `PartitionMetadataFile`。

### 1.3 各文件的职责

| 文件 | 内容 | 关键锚点 |
| --- | --- | --- |
| `.log` | RecordBatch 序列，消息本体，顺序追加 | `FileRecords#append` |
| `.index` | 稀疏位移索引：相对偏移(4B) → 物理位置(4B) | `OffsetIndex` |
| `.timeindex` | 稀疏时间索引：时间戳(8B) → 相对偏移(4B) | `TimeIndex` |
| `.txnindex` | 本段内写入 commit marker 的**中止事务**清单（起止 offset + 当时 LSO），供 READ_COMMITTED 过滤 | `TransactionIndex`（类 javadoc 明确：事务可跨段，恢复时需回扫更早的段） |
| `leader-epoch-checkpoint` | 每个 leader epoch 的起始 offset，副本截断按 epoch 对齐而非盲目按 HW | `LeaderEpochCheckpointFile`、`UnifiedLog#assignEpochStartOffset` |
| `partition.metadata` | topic ID 等；写入任何日志数据前先落盘，保证崩溃后能按正确 topic ID 恢复 | `UnifiedLog#append` 开头的 `maybeFlushMetadataFile()` |
| `.snapshot` | producer 状态快照，roll 时生成，加速幂等/事务状态恢复 | `UnifiedLog#roll` 中 `producerStateManager.takeSnapshot(false)` |

`.txnindex` 与 LSO 的完整语义见[Exactly Once 与事务](exactly-once-and-transactions.md)；leader epoch 与副本截断见[副本与 ISR](replication-and-isr.md)。

### 1.4 baseOffset 命名规则与「相对偏移」

段文件名是 **20 位补零的 baseOffset**，即该段第一条消息的 offset。`LogFileUtils#offsetFromFile` 直接 `Long.parseLong(fileName.substring(0, fileName.indexOf('.')))` 反解。

段内索引用**相对偏移**（`offset - baseOffset`）存储，`OffsetIndex` 类 javadoc 给了例子：baseOffset=50 时，offset=55 存成 5。好处是 4 字节 int 就够；代价是相对偏移不能超过 `Integer.MAX_VALUE`——`AbstractIndex#toRelative`：

```java
private OptionalInt toRelative(long offset) {
    long relativeOffset = offset - baseOffset;
    if (relativeOffset < 0 || relativeOffset > Integer.MAX_VALUE)
        return OptionalInt.empty();
    else
        return OptionalInt.of((int) relativeOffset);
}
```

溢出时 `relativeOffset(long)` 抛 `IndexOffsetOverflowException`；而写入路径用不抛异常的 `canAppendOffset` 预判，**装不下就滚动新段**（见 1.5 第 5 个条件）。所以单个 segment 最多容纳约 21 亿个 offset 跨度，正常消息大小下远早于这个上限就按字节滚动了。

### 1.5 active segment 与滚动

滚动判定在 `LogSegment#shouldRoll(RollParams)`（4.0 分支，逐字）：

```java
public boolean shouldRoll(RollParams rollParams) throws IOException {
    boolean reachedRollMs = timeWaitedForRoll(rollParams.now, rollParams.maxTimestampInMessages) > rollParams.maxSegmentMs - rollJitterMs;
    int size = size();
    return size > rollParams.maxSegmentBytes - rollParams.messagesSize ||
        (size > 0 && reachedRollMs) ||
        offsetIndex().isFull() || timeIndex().isFull() || !canConvertToRelativeOffset(rollParams.maxOffsetInMessages);
}
```

五个触发条件：

| # | 条件 | 相关配置（默认值，已对照 `LogConfig` / `ServerLogConfigs` 核实） |
| --- | --- | --- |
| 1 | 段大小 + 本批消息 > 上限 | `segment.bytes` = 1GiB（`1024*1024*1024`） |
| 2 | 段「年龄」超过时限（且段非空） | `segment.ms` = 7 天（`24*7*60*60*1000L`），`segment.jitter.ms` = 0 用于打散多分区同时滚动 |
| 3 | 位移索引写满 | `segment.index.bytes` = 10MiB（预分配上限） |
| 4 | 时间索引写满 | 同上 |
| 5 | 本批最大 offset 无法转成相对偏移 | 4B int 上限，见 1.4 |

两个容易忽略的细节：

- **「年龄」不是文件创建时间**。`timeWaitedForRoll` 优先用段内第一个 batch 的时间戳（`rollingBasedTimestamp`，懒加载自 `loadFirstBatchTimestamp`）计算 `messageTimestamp - ts`；只有拿不到时才退回 `now - created`。这意味着**回填历史数据（老时间戳）会立刻触发按时间滚动**。
- **compact topic 的滚动时限被压缩**：`LogConfig#maxSegmentMs()` 在 `compact && maxCompactionLagMs > 0` 时返回 `min(maxCompactionLagMs, segmentMs)`，保证 `max.compaction.lag.ms` 语义不被大段拖延。

滚动执行在 `LocalLog#roll`：新段 baseOffset = `Math.max(expectedNextOffset, logEndOffset())`；旧 active 段先 `onBecomeInactiveSegment()`（把最大时间戳补进时间索引、索引 `trimToValidSize()` 收缩到实际条目数）；`UnifiedLog#roll` 随后打 producer 快照，并**异步**调度 `flush-log` 任务刷旧段——注释明确说是为了避免在持锁路径上做 fsync 阻塞后续 produce。

### 1.6 实践与追问

```bash
# 查看段文件与索引内容（Kafka 自带工具）
kafka-dump-log.sh --files /data/kafka-logs/orders-0/00000000000000000000.log --print-data-log
kafka-dump-log.sh --files /data/kafka-logs/orders-0/00000000000000000000.index
kafka-dump-log.sh --files /data/kafka-logs/orders-0/00000000000000000000.timeindex
```

`segment.bytes` 的权衡：调小 → 段多、索引文件多、fd 与 mmap 数量上升、retention 删除粒度更细；调大 → 单段恢复扫描更久、compact 单轮更重、按时间滚动前数据更「陈旧」。默认 1GiB 是吞吐与运维成本的折中，**低流量 topic 建议显式调小 `segment.ms`**（否则 7 天才滚一次，retention 按段删除会明显滞后，见 6.2）。

追问方向：为什么索引写满也要滚动？（索引预分配大小固定，满了无法追加；滚动让索引收缩归零重建。）

---

## 2. 写入路径：从 append 到页缓存

### 2.1 结论

leader 收到 ProduceRequest 后，`UnifiedLog#appendAsLeader` → 私有 `append` → `LocalLog#append` → `LogSegment#append` → `FileRecords#append` → `FileChannel.write`。**数据写进 OS 页缓存即返回**，默认配置下 broker 从不主动 fsync；持久性由副本复制保证，而不是由单机刷盘保证。

### 2.2 主流程

```mermaid
flowchart TD
    A["ProduceRequest 到达<br/>（见 architecture-and-request-flow.md）"] --> B["UnifiedLog#appendAsLeader"]
    B --> C["analyzeAndValidateRecords<br/>CRC / 大小 / 格式校验"]
    C --> D["LogValidator#validateMessagesAndAssignOffsets<br/>分配 offset、打时间戳、必要时重压缩"]
    D --> E["maybeRoll：shouldRoll 五条件<br/>满了先滚出新段"]
    E --> F["analyzeAndValidateProducerState<br/>幂等去重 / 事务校验"]
    F --> G["LocalLog#append → LogSegment#append<br/>FileRecords#append → FileChannel.write<br/>（写入页缓存）"]
    G --> H["按需写稀疏索引<br/>bytesSinceLastIndexEntry > 4096 才记一条"]
    H --> I["更新 HW / producer 状态 / .txnindex / LSO"]
    I --> J{"unflushedMessages ≥<br/>flush.messages?"}
    J -- "默认 Long.MAX_VALUE：永远否" --> K["返回，等副本 fetch 拉走"]
    J -- 是 --> L["flush(false)：fsync 数据+索引"]
```

`UnifiedLog#append`（4.1 分支，节选关键行）：

```java
// 校验与分配 offset 后，持分区锁写入
LogSegment segment = maybeRoll(validRecords.sizeInBytes(), appendInfo);
...
localLog.append(appendInfo.lastOffset(), validRecords);
updateHighWatermarkWithLogEndOffset();
// 事务完成时写 .txnindex，READ_COMMITTED 的可见上限 LSO 由此推进
for (CompletedTxn completedTxn : result.completedTxns) {
    long lastStableOffset = producerStateManager.lastStableOffset(completedTxn);
    segment.updateTxnIndex(completedTxn, lastStableOffset);
    producerStateManager.completeTxn(completedTxn);
}
...
if (localLog.unflushedMessages() >= config().flushInterval) flush(false);
```

注意源码注释里的一个工程细节：`localLog.append` 之后**立即**推进 LEO，再写事务索引——即使 `.txnindex` 写失败，后续 offset 仍单调增长，不一致留给日志恢复清理。

### 2.3 LogSegment#append：数据与索引的写入时机

`LogSegment#append`（4.0 分支，逐字）：

```java
public void append(long largestOffset, MemoryRecords records) throws IOException {
    if (records.sizeInBytes() > 0) {
        int physicalPosition = log.sizeInBytes();
        ensureOffsetInRange(largestOffset);
        // append the messages
        long appendedBytes = log.append(records);

        for (RecordBatch batch : records.batches()) {
            long batchMaxTimestamp = batch.maxTimestamp();
            long batchLastOffset = batch.lastOffset();
            if (batchMaxTimestamp > maxTimestampSoFar()) {
                maxTimestampAndOffsetSoFar = new TimestampOffset(batchMaxTimestamp, batchLastOffset);
            }
            if (bytesSinceLastIndexEntry > indexIntervalBytes) {
                offsetIndex().append(batchLastOffset, physicalPosition);
                timeIndex().maybeAppend(maxTimestampSoFar(), shallowOffsetOfMaxTimestampSoFar());
                bytesSinceLastIndexEntry = 0;
            }
            var sizeInBytes = batch.sizeInBytes();
            physicalPosition += sizeInBytes;
            bytesSinceLastIndexEntry += sizeInBytes;
        }
    }
}
```

三个要点：

1. **索引以 batch 为粒度**：记的是 `batchLastOffset` 和该 batch 的物理起点，不是逐条消息。
2. **稀疏条件**：距上次索引累计写入字节数 `> index.interval.bytes`（默认 4096）才记一条，所以索引条目间距「约 4KB 以上」，不是精确 4KB。
3. 时间索引走 `maybeAppend`，内部还有单调性过滤（见 3.3），不是每次都会写。

### 2.4 数据落盘：FileChannel 与「默认不 fsync」

`FileRecords#append`（clients 模块，逐字）：

```java
public int append(MemoryRecords records) throws IOException {
    if (records.sizeInBytes() > Integer.MAX_VALUE - size.get())
        throw new IllegalArgumentException(...);
    int written = records.writeFullyTo(channel);   // FileChannel.write，进页缓存
    size.getAndAdd(written);
    return written;
}
```

真正的 fsync 在 `LogSegment#flush`：`log.flush()` + `offsetIndex().flush()` + `timeIndex().flush()` + `txnIndex.flush()` 四件套。触发它的配置：

| 配置 | 默认值（`ServerLogConfigs` 核实） | 含义 |
| --- | --- | --- |
| `flush.messages` | `Long.MAX_VALUE` | 每累计多少条消息强制 fsync；默认等于「永不」 |
| `flush.ms` | `Long.MAX_VALUE` | 距上次 fsync 多少毫秒强制刷；默认等于「永不」 |

也就是说，**默认情况下刷盘完全交给 OS**（Linux 的 dirty page writeback，`vm.dirty_expire_centisecs` / `vm.dirty_ratio` 等）。Kafka 自己维护的 `recoveryPoint`（`LocalLog#markFlushed` 推进）只是「已 fsync 到哪」的记账，用于崩溃后决定从哪个段开始恢复（见 8.2），并不改变默认不刷盘的事实。另外两处会主动刷：roll 时异步刷旧段、正常关闭时 `flush(true)`。

### 2.5 为什么不每条 fsync：持久性靠副本

每条消息 fsync 意味着每次 produce 至少一次磁盘同步 I/O，吞吐会从「内存级顺序写」跌到「磁盘 fsync 级」，且 group commit 之外毫无优化空间。Kafka 的选择是：

- **持久性 = 复制**：`acks=all` + `min.insync.replicas>=2` 时，消息进入多个 broker 的页缓存才算提交；单机断电丢的是「未复制且未刷盘」的尾部，而 ISR 机制保证已提交消息在存活副本上仍有拷贝。副本协议细节见[副本与 ISR](replication-and-isr.md)。
- **相关性故障是边界**：整个机房同时断电、所有副本所在机器同时掉电，页缓存里未刷盘的数据仍会丢。这是「副本换 fsync」模型的明确代价，金融级场景要么调小 `flush.messages`/`flush.ms` 接受吞吐损失，要么依赖跨机房复制。

| 方案 | 单机断电 | 吞吐 | 延迟 |
| --- | --- | --- | --- |
| 每条 fsync | 不丢 | 低（受磁盘 fsync 限制） | 高且抖动 |
| 默认（OS 刷盘 + 副本） | 可能丢未复制尾部；已提交消息靠副本兜底 | 高 | 低 |
| 调小 flush.messages（如 10000） | 最多丢约 1 万条未刷盘 | 中 | 周期性尖峰 |

### 2.6 实践与追问

- 监控 `kafka.log:type=LogFlushStats,name=LogFlushRateAndTimeMs`（`LogSegment` 中注册的 `LOG_FLUSH_TIMER`）观察刷盘频率与耗时。
- 追问方向：页缓存写满会怎样？（writeback 压力反压到 `FileChannel.write`，produce 延迟上升；这也是 Kafka 建议把大部分内存留给页缓存而不是 JVM 堆的原因，展开见[高性能与零拷贝](high-performance-and-zero-copy.md)。）

---

## 3. 稀疏索引：8 字节一条的「目录页」

### 3.1 结论

每个段配两个稀疏索引：`OffsetIndex`（offset → 物理位置，8B/条）和 `TimeIndex`（timestamp → offset，12B/条）。**稀疏**指不为每条消息建条目，而是约每 4KB 数据记一条；**索引文件用 mmap 读写，数据文件用普通 FileChannel + sendfile**——两者访问模式不同，IO 策略刻意分开。

### 3.2 OffsetIndex：4B 相对偏移 + 4B 物理位置

`OffsetIndex`（4.0 分支）：`ENTRY_SIZE = 8`，写入就是两个连续 `putInt`：

```java
public void append(long offset, int position) {
    inLock(() -> {
        if (isFull())
            throw new IllegalArgumentException("Attempt to append to a full index ...");
        if (entries() == 0 || offset > lastOffset) {
            mmap().putInt(relativeOffset(offset));   // 4B：offset - baseOffset
            mmap().putInt(position);                 // 4B：.log 文件内物理字节位置
            incrementEntries();
            lastOffset = offset;
            ...
        } else
            throw new InvalidOffsetException(...);   // 索引必须严格递增
    });
}
```

类 javadoc 自述：*"This index may be sparse... pre-allocated to hold a fixed maximum number of 8-byte entries... No attempt is made to checksum the contents of this file, in the event of a crash it is rebuilt."*——**无校验和、崩溃重建**是索引与数据文件的关键区别（数据 batch 有 CRC）。

查找返回「≤ 目标 offset 的最大条目」（ greatest lower bound）：

```java
public OffsetPosition lookup(long targetOffset) {
    return inRemapReadLock(() -> {
        ByteBuffer idx = mmap().duplicate();
        int slot = largestLowerBoundSlotFor(idx, targetOffset, IndexSearchType.KEY);
        if (slot == -1)
            return new OffsetPosition(baseOffset(), 0);   // 比首条还小 → 从段头扫
        else
            return parseEntry(idx, slot);
    });
}
```

### 3.3 TimeIndex：8B 时间戳 + 4B 相对偏移

`TimeIndex`：`ENTRY_SIZE = 12`，`putLong(timestamp)` + `putInt(relativeOffset(offset))`。条目语义（javadoc 原文）：*"(TIMESTAMP, OFFSET) means that the biggest timestamp seen before OFFSET is TIMESTAMP"*——**OFFSET 之前见过的最大时间戳是 TIMESTAMP**，因此任何时间戳大于 TIMESTAMP 的消息必然在 OFFSET 之后。这保证了「按时间找」从该条目往后扫不会漏。

`maybeAppend` 的写入条件比位移索引更苛刻（4.0 分支，节选）：

```java
// 只有时间戳严格大于上一条索引时间戳才写入
if (timestamp > lastEntry.timestamp) {
    mmap.putLong(timestamp);
    mmap.putInt(relativeOffset(offset));
    incrementEntries();
    this.lastEntry = new TimestampOffset(timestamp, offset);
    ...
}
```

推论：**时间索引里的时间戳单调递增**（javadoc 明确保证），即使消息本身时间戳乱序。如果所有消息都是 v0 格式（无时间戳）或时间戳一直不增长，时间索引可以为空——此时按时间查找退化为从段头扫描。

### 3.4 为什么稀疏而非稠密：一笔账

`index.interval.bytes` 默认 4096（`ServerLogConfigs.LOG_INDEX_INTERVAL_BYTES_DEFAULT = 4096`）。以默认 1GiB 段、平均消息 1KB 估算：

| 方案 | 每段索引条目数 | 每段索引体积 | 定位后顺序扫描量 |
| --- | --- | --- | --- |
| 稠密（每条消息一条） | ~100 万 | ~8MB（位移）+12MB（时间） | 0 |
| 稀疏（默认 ~4KB 一条） | ≤ ~26 万 | ≤ ~2MB + ~3MB | ≤ 约 4KB + 一个 batch |

稀疏的合理性建立在三个事实上：

1. **消息本身是 KB 级**，索引间距 4KB 意味着「索引定位后最多再顺序读几 KB」，而顺序读页缓存/磁盘极便宜——用极小的扫描代价换 10 倍以上的索引体积缩减。
2. **索引越小越容易整体常驻页缓存**。稠密索引体积逼近数据本身，会和数据抢页缓存，命中率反而下降。
3. **写入与恢复成本**：索引条目少 → append 时 mmap 写少、崩溃后重建扫描时重建的条目也少（8.2）。

代价与边界：`index.interval.bytes` 调大省索引但扫描变长；调小（趋近稠密）定位更准但索引膨胀。极端地设为 0 则每个 batch 都记一条——注意粒度仍是 batch 而非单条消息。

### 3.5 mmap 机制：AbstractIndex

索引文件全程通过 `MappedByteBuffer` 读写（`AbstractIndex`，4.0 分支）：

```java
private void createAndAssignMmap() throws IOException {
    boolean newlyCreated = file.createNewFile();
    RandomAccessFile raf = writable ? new RandomAccessFile(file, "rw")
                                    : new RandomAccessFile(file, "r");
    if (newlyCreated) {
        // 预分配到 segment.index.bytes（默认 10MiB），向下取整到条目大小倍数
        raf.setLength(roundDownToExactMultiple(maxIndexSize, entrySize()));
    }
    long length = raf.length();
    this.mmap = createMappedBuffer(raf, newlyCreated, length, writable, entrySize());
    ...
}
// createMappedBuffer 内部：
idx = raf.getChannel().map(FileChannel.MapMode.READ_WRITE, 0, length);  // 只读段用 READ_ONLY
```

配套的生命周期设计：

- **预分配 + 收缩**：新索引文件直接占 10MiB 磁盘空间（避免追加时频繁扩展文件元数据），段滚动/关闭时 `trimToValidSize()` → `resize(entrySize * entries)` 收缩到实际大小。所以 `ls` 看到 active 段索引 10MiB、旧段索引几百 KB 是正常现象。
- **warm 区二分**：`indexSlotRangeFor` 先判断目标是否落在最后 `warmEntries() = 8192 / entrySize` 条内（位移索引 1024 条、时间索引 682 条），是则只在这一小段里二分。源码注释解释得很清楚：消费者/follower 的读取几乎总贴近索引尾部，标准二分会反复触碰索引中部的冷页导致 page fault（注释里的测试：produce 延迟从几 ms 跳到约 1s）；把热区限制在 8KB 索引内，保证 4KB 页大小下热区页面每次查找都被触碰、真正「热」。
- **强制 unmap**：`closeHandler` 注释引用 KAFKA-4614——JVM 靠 GC 释放 mmap 可能引发长时间 STW，Kafka 在关闭/resize 时主动 `ByteBufferUnmapper.unmap`。
- **读写锁分离**：`remapLock`（读写锁）只保护 mmap 引用变更，普通读不加全局锁——注释说明读者读的是已提交数据，截断竞态由 follower 的 CRC + leader epoch 校验兜底。

### 3.6 索引 mmap、数据 sendfile：刻意分工

| 维度 | 索引文件 | 数据文件（.log） |
| --- | --- | --- |
| 访问模式 | 随机小读（二分跳页）+ 尾部小写 | 顺序大写 + 顺序大块读 |
| IO 机制 | mmap（`MappedByteBuffer`） | 写：`FileChannel.write`；读：`FileRecords#writeTo` → `transferFrom` → `FileChannel.transferTo`（sendfile） |
| 为什么 | 条目 8/12B，mmap 后二分就是几次指针解引用，免系统调用；文件小，页缓存常驻 | 数据不进 JVM 堆，sendfile 让页缓存 → 网卡零拷贝；mmap 大文件反而带来 unmap/STW 与地址空间成本 |

sendfile 链路已逐层核实（4.0 分支）：

```java
// FileRecords#writeTo
return (int) destChannel.transferFrom(channel, position, count);
// PlaintextTransportLayer#transferFrom
return fileChannel.transferTo(position, count, socketChannel);   // Linux 上即 sendfile
```

页缓存、mmap、sendfile 的完整原理与边界（TLS 时零拷贝失效等）见[高性能与零拷贝](high-performance-and-zero-copy.md)。

### 3.7 边界与代价

- 索引**无 CRC**：损坏不可检测，只能靠 `sanityCheck`（条目数对齐、lastOffset ≥ baseOffset）粗检 + 崩溃重建（8.2）。
- mmap 占用虚拟地址空间与页缓存；分区/段极多时（8.1）fd 与映射数量成为瓶颈。
- 每分区 active 段索引预分配 10MiB（旧段 roll 时已 `trimToValidSize()` 收缩）：1 万分区 ≈ 100GB 的「虚占」磁盘空间，磁盘容量规划要算进去。

### 3.8 实践与追问

追问方向：为什么索引不用 B+ 树？（段内索引是**只追加、静态、定长条目**的有序数组，二分即可，无需平衡结构；跨段定位才用跳表，见 4.2。结构选择跟着访问模式走。）

---

## 4. 给定 offset 如何定位消息

### 4.1 结论

三级定位：**跳表找段（O(log S)）→ 段内二分稀疏索引（O(log E)）→ 从索引位置顺序扫描到目标 batch（≤ 约 4KB + 一个 batch）**。S 是段数、E 是段内索引条目数，两者都是几十到几百的量级，实际就是十几次比较 + 一次小顺序读。

### 4.2 查找流程

```mermaid
flowchart TD
    A["fetch(offset=N)"] --> B["LogSegments#floorSegment(N)<br/>ConcurrentSkipListMap#floorEntry<br/>找 baseOffset ≤ N 的最大段"]
    B --> C["LogSegment#translateOffset<br/>OffsetIndex#lookup(N)：warm 区二分<br/>得 ≤N 的最大索引条目 (offset, position)"]
    C --> D["FileRecords#searchForOffsetWithSize<br/>从 position 顺序遍历 batch<br/>首个 lastOffset ≥ N 的 batch 即目标"]
    D --> E["LogSegment#read<br/>log.slice(startPosition, fetchSize)<br/>返回 FetchDataInfo"]
    E --> F["FileRecords#writeTo → transferTo<br/>sendfile 发给消费者/follower"]
    B -. "段内没读到？" .-> G["segments.higherSegment(baseOffset)<br/>继续下一段"]
    G --> C
```

段集合就是跳表（`LogSegments`，4.0 分支逐字）：

```java
private final ConcurrentNavigableMap<Long, LogSegment> segments = new ConcurrentSkipListMap<>();

private Optional<Map.Entry<Long, LogSegment>> floorEntry(long offset) {
    return Optional.ofNullable(segments.floorEntry(offset));
}
public Optional<LogSegment> floorSegment(long offset) {
    return floorEntry(offset).map(Map.Entry::getValue);
}
```

`LocalLog#read` 的段推进循环（节选）：`floorSegment(startOffset)` 起步，`startOffset > endOffset` 或找不到段直接抛 `OffsetOutOfRangeException`；当前段读不到就 `segments.higherSegment(baseOffset)` 顺延——因为 compact 后段内 offset 有空洞，目标 offset 可能落在「下一段」（见 6.4）。

### 4.3 关键源码

段内翻译（`LogSegment#translateOffset`，逐字）：

```java
LogOffsetPosition translateOffset(long offset, int startingFilePosition) throws IOException {
    OffsetPosition mapping = offsetIndex().lookup(offset);
    return log.searchForOffsetWithSize(offset, Math.max(mapping.position, startingFilePosition));
}
```

顺序扫描（`FileRecords#searchForOffsetWithSize`，逐字）：

```java
public LogOffsetPosition searchForOffsetWithSize(long targetOffset, int startingPosition) {
    for (FileChannelRecordBatch batch : batchesFrom(startingPosition)) {
        long offset = batch.lastOffset();
        if (offset >= targetOffset)
            return new LogOffsetPosition(batch.baseOffset(), batch.position(), batch.sizeInBytes());
    }
    return null;
}
```

二分核心（`AbstractIndex#binarySearch`，逐字；`largestLowerBoundSlotFor` 经 `indexSlotRangeFor` 选 warm/cold 区后进入）：

```java
int lo = begin, hi = end;
while (lo < hi) {
    int mid = (lo + hi + 1) >>> 1;
    IndexEntry found = parseEntry(idx, mid);
    int compareResult = compareIndexEntry(found, target, searchEntity);
    if (compareResult > 0)      hi = mid - 1;
    else if (compareResult < 0) lo = mid;
    else                        return mid;
}
// LARGEST_LOWER_BOUND：返回 lo（≤ target 的最大条目）
```

### 4.4 复杂度账本

| 步骤 | 结构 | 复杂度 | 默认配置下的量级 |
| --- | --- | --- | --- |
| 定位段 | `ConcurrentSkipListMap` | O(log S) | 7 天 retention、1GiB 段，S 通常几十~几百 |
| 段内定位 | mmap 数组二分 | O(log E) | E ≤ 26 万，≈18 次比较；warm 区命中时 ≤10 次 |
| 精确到 batch | 顺序扫描 | O(索引间距内的 batch 数) | ≤ 约 4KB 数据，几个 batch |

对比「稠密索引 + 哈希」：哈希做不到「≤ target 的最大条目」这种范围语义，而 fetch 恰恰需要它（目标 offset 可能因 compact 不存在，必须落到下一个存在的 batch）。

### 4.5 边界

- **读取上限由隔离级别决定**：`UnifiedLog#read` 按 `FetchIsolation` 取 `LOG_END` / `HIGH_WATERMARK` / `TXN_COMMITTED`（LSO）三种上限，普通消费者只能读到 HW，READ_COMMITTED 消费者只能读到 LSO。HW/LSO 语义见[副本与 ISR](replication-and-isr.md)与[Exactly Once 与事务](exactly-once-and-transactions.md)。
- **minOneMessage**：单条消息超过 `max.fetch.bytes` 时仍会返回这一条（`adjustedMaxSize = max(maxSize, batch.size)`），否则消费者永远卡住。
- **offset 越界**：小于 logStartOffset 或大于读取上限 → `OffsetOutOfRangeException`，消费者侧触发 `auto.offset.reset`（见 6.5）。

### 4.6 实践与追问

追问方向：为什么段定位用跳表而不是对段数组二分？（段会滚动新增、retention 删除、compact 替换，是**动态有序集合**；`ConcurrentSkipListMap` 支持并发读写且 floorEntry 语义现成。静态段内索引用数组二分，动态段集合用跳表——同一篇文档里两种结构各司其职。）

---

## 5. 按时间戳查找：offsetsForTimes

### 5.1 结论

`offsetsForTimes(T)` 返回**第一条时间戳 ≥ T 的消息的 offset**（找不到则返回空/LEO，取决于请求语义）。实现是「找第一个最大时间戳 ≥ T 的段 → 段内 TimeIndex 二分 → 转 OffsetIndex 定位 → 顺序扫描」。

### 5.2 流程与源码

入口 `UnifiedLog#fetchOffsetByTimestamp(targetTimestamp, Optional<AsyncOffsetReader>)`（4.1 分支）。特殊值先行：`EARLIEST_TIMESTAMP` 直接返回 logStartOffset；`LATEST_TIMESTAMP` 找最大时间戳所在段反查；分层存储启用时走 `remoteOffsetReader.asyncOffsetRead` 异步查远端（见[生态与新特性](ecosystem-and-new-features.md)）。普通路径：

```java
private Optional<FileRecords.TimestampAndOffset> searchOffsetInLocalLog(long targetTimestamp, long startOffset) throws IOException {
    List<LogSegment> segments = logSegments();   // 缓存快照，避免竞态
    for (LogSegment segment : segments) {
        if (segment.largestTimestamp() >= targetTimestamp) {
            return segment.findOffsetByTimestamp(targetTimestamp, startOffset);
        }
    }
    return Optional.empty();
}
```

段内三步（`LogSegment#findOffsetByTimestamp`，逐字）：

```java
public Optional<FileRecords.TimestampAndOffset> findOffsetByTimestamp(long timestampMs, long startingOffset) throws IOException {
    // 1. 时间索引二分：≤ 目标时间戳的最大条目
    TimestampOffset timestampOffset = timeIndex().lookup(timestampMs);
    // 2. 换算成物理位置：位移索引再二分一次
    int position = offsetIndex().lookup(Math.max(timestampOffset.offset, startingOffset)).position;
    // 3. 从该位置顺序扫描第一条 timestamp ≥ 目标的 batch
    return Optional.ofNullable(log.searchForTimestamp(timestampMs, position, startingOffset));
}
```

```mermaid
flowchart LR
    A["offsetsForTimes(T)"] --> B["遍历段：第一个<br/>largestTimestamp ≥ T 的段"]
    B --> C["TimeIndex#lookup(T)<br/>二分得 (ts≤T, offset)"]
    C --> D["OffsetIndex#lookup(offset)<br/>得物理 position"]
    D --> E["FileRecords#searchForTimestamp<br/>顺序扫到首条 ts ≥ T"]
    E --> F["返回 (timestamp, offset, leaderEpoch)"]
```

### 5.3 边界

- **时间戳语义取决于 `message.timestamp.type`**（默认 `CreateTime`，生产者时钟；可设 `LogAppendTime`，broker 落盘时钟）。CreateTime 下生产者时钟漂移/乱序是常态。
- **乱序不破坏索引正确性，但影响查找精度**：TimeIndex 只记录「递增的最大时间戳」（3.3），语义保证「ts > 索引 ts 的消息必在索引 offset 之后」，所以从索引位置往后扫**不会漏掉** ≥ T 的消息；但一条时间戳很小却物理位置很靠后的乱序消息，可能被「第一个 largestTimestamp ≥ T 的段」之前的段扫描错过——按时间查找本质是**基于索引的近似定位**，官方 FAQ 也说明其粒度受段与索引限制。需要精确事件时间语义的业务应在消费端按事件时间二次过滤。
- 时间索引为空（v0 消息或时间戳不增长）时退化为段内全扫。
- 该接口是 ListOffsets 请求的一种，请求链路见[架构与请求全流程](architecture-and-request-flow.md)。

### 5.4 实践

```java
// 从「今天 00:00」开始消费：先按时间换 offset，再 seek
Map<TopicPartition, Long> query = Map.of(new TopicPartition("orders", 0), startOfDayMs);
Map<TopicPartition, OffsetAndTimestamp> result = consumer.offsetsForTimes(query);
OffsetAndTimestamp ot = result.get(new TopicPartition("orders", 0));
if (ot != null) consumer.seek(new TopicPartition("orders", 0), ot.offset());
```

追问方向：为什么时间索引存「时间戳 → offset」而不是「时间戳 → 物理位置」？（时间查找最终要返回 offset 给客户端，且物理位置定位复用 OffsetIndex 即可，少维护一份映射。）

---

## 6. 日志清理：delete 与 compact

### 6.1 结论对比

| 维度 | delete（默认） | compact |
| --- | --- | --- |
| 配置 | `cleanup.policy=delete` | `cleanup.policy=compact`（可 `compact,delete` 组合） |
| 语义 | 按时间/容量丢弃旧数据 | 同 key 只保留最新 value，日志变「changelog」 |
| 粒度 | **整段删除**，不能删段内单条 | 段内逐条过滤，重写段文件 |
| 关键参数 | `retention.ms`=7 天、`retention.bytes`=-1（不限） | `min.cleanable.dirty.ratio`=0.5、`delete.retention.ms`=24h、`min/max.compaction.lag.ms` |
| 执行者 | LogManager 定时任务 | LogCleaner 后台线程（`log.cleaner.threads` 默认 1） |
| 典型场景 | 事件流、日志、指标 | 状态表、KTable changelog、`__consumer_offsets` |

### 6.2 delete：按段过期

- 判定基于**段内最大时间戳**（而非每条消息）：段整体过期才删。所以「retention.ms=7 天」的实际保留时长是 7 天 + 段未滚动/未整体过期的余量，低流量 topic 尤甚（呼应 1.6 调小 `segment.ms`）。
- `retention.bytes` 按分区总大小兜底（默认 -1 不启用）；两者同时配置时取更严格者。
- 删除不是立即 unlink：先重命名为 `*.deleted`（`LogFileUtils.DELETED_FILE_SUFFIX`），`file.delete.delay.ms`（默认 60000）后异步真删，给正在读的请求留缓冲。
- 删除推进 **logStartOffset**：它之前的 offset 永久不可读，消费者拿着旧 offset 来会收到 `OffsetOutOfRangeException`。

### 6.3 compact：机制与源码

执行链路（`kafka.log.LogCleaner` / `LogCleanerManager`，Scala，4.0 分支；4.1 起为 storage 模块对应 Java 类 `org.apache.kafka.storage.internals.log.LogCleaner` / `Cleaner` / `LogCleanerManager`）：

1. **选日志**：`LogCleanerManager` 过滤 `config.compact` 的分区，计算 `cleanableRatio = 脏字节 / 总字节`，保留 `cleanableRatio > min.cleanable.dirty.ratio`（默认 0.5）或 `needCompactionNow`（`max.compaction.lag.ms` 到期）的日志，取**最脏**的先清。
2. **定边界**：`firstDirtyOffset`（上次清理点，checkpoint 持久化）到 `firstUncleanableOffset`。**active segment 不参与**；`min.compaction.lag.ms`（默认 0）内的新消息也不参与——保证消费者有机会读到「旧值」。
3. **建 offset map**：`Cleaner#buildOffsetMap` 扫描脏区，为每个 key 记录最大 offset。实现是 `SkimpyOffsetMap`（MD5 摘要 key 的紧凑哈希表，`CleanerConfig.HASH_ALGORITHM="MD5"`），内存上限 `log.cleaner.dedupe.buffer.size` 默认 128MiB（`CleanerConfig.LOG_CLEANER_DEDUPE_BUFFER_SIZE`）——**key 基数极大时 map 装不下整个脏区**，本轮只能清到 `offsetMap.latestOffset`（`doClean` 中 `endOffset = offsetMap.latestOffset + 1`），剩余留给下一轮，清理效率下降，这是 compact 的隐性容量边界。
4. **分组重写**：`groupSegmentsBySize` 把相邻段按 `segment.bytes`/索引上限分组，`cleanSegments` → `cleanInto` 逐条过滤写入 `.cleaned` 临时文件，完成后 `.swap` 原子替换。

保留规则核心（`Cleaner#shouldRetainRecord`，节选）：

```scala
val pastLatestOffset = record.offset > map.latestOffset
if (pastLatestOffset) return true            // map 覆盖范围之外的新消息一律保留
if (record.hasKey) {
  val key = record.key
  val foundOffset = map.get(key)
  val latestOffsetForKey = record.offset() >= foundOffset   // 同 key 只留最大 offset
  val legacyRecord = batch.magic() < RecordBatch.MAGIC_VALUE_V2
  def shouldRetainDeletes = {
    if (!legacyRecord)
      !batch.deleteHorizonMs().isPresent || currentTime < batch.deleteHorizonMs().getAsLong
    else retainDeletesForLegacyRecords
  }
  val isRetainedValue = record.hasValue || shouldRetainDeletes
  latestOffsetForKey && isRetainedValue
} else {
  stats.invalidMessage()
  false                                       // 无 key 消息在 compact topic 里直接丢弃
}
```

配套细节（`cleanInto` 的 `RecordFilter#checkBatchRetention`）：

- **tombstone（value=null）**：v2+ 格式在 batch 上带 `deleteHorizonMs`（写入时按 `delete.retention.ms` 默认 24h 计算），到期前保留、到期后清除；旧格式按「最后清理段 lastModified - deleteRetentionMs」的 legacy horizon。这 24h 窗口是**给消费者的宽限期**：让落后消费者仍有机会看到「这个 key 被删了」，而不是状态凭空消失。
- **空 batch 保留**：活跃 producer 的最后一个 batch、本轮清理的最后一个 batch 即使记录全被过滤也保留空壳（`RETAIN_EMPTY`），否则 producer 序列号/轮次末 offset 信息丢失，幂等与下轮清理都会出错。
- **事务 marker（control batch）**：借用 tombstone 的 delete horizon 延迟删除，且「事务内数据没清完之前绝不删 marker」。

```mermaid
flowchart TD
    A["LogCleanerManager：选最脏日志<br/>cleanableRatio > 0.5"] --> B["定边界 firstDirtyOffset →<br/>firstUncleanableOffset（跳过 active 段与 lag 窗口）"]
    B --> C["buildOffsetMap：key → 最大 offset<br/>（SkimpyOffsetMap，128MiB 上限）"]
    C --> D["cleanInto：逐条过滤<br/>同 key 留最新 / tombstone 留 24h / 无 key 丢弃"]
    D --> E[".cleaned 临时段 → .swap 原子替换<br/>推进 cleaner checkpoint"]
```

### 6.4 compact 后 offset 为什么不连续

offset 是**写入时分配的逻辑序号**，compact 只删记录、**从不重编号**（重编号会破坏所有已提交消费位点、幂等序列与事务引用）。于是 compact 后段内 offset 出现空洞：`... 100, 101, 105, 109 ...`。这正是 4.2 中「索引查 ≤ target 的最大条目 + 顺序扫首个 lastOffset ≥ target」以及 `higherSegment` 顺延逻辑存在的原因——**查找语义是「≥ target 的第一条」，不是「恰好等于 target」**。

### 6.5 清理与消费的边界

- **消费者可能读到「即将被删」的数据，但读不到「已删」的数据**：delete 推进 logStartOffset 后，旧 offset 请求直接 `OffsetOutOfRangeException`；消费者按 `auto.offset.reset`（earliest/latest/none）重置。**retention 与消费进度没有任何协商机制**——Kafka 不会因为有消费者落后就延长保留，落后超过 retention 就是丢数据（业务视角），运维上必须监控 consumer lag 与 retention 的关系，见[可靠性与积压](reliability-and-backlog.md)。
- compact 下消费者**不保证看到每个 key 的每个历史版本**：两次 poll 之间 cleaner 可能已把旧值清掉；需要完整历史的场景不能用 compact。
- `min.compaction.lag.ms` 是「旧值至少保留多久」的旋钮，给慢消费者兜底，但代价是 cleaner 可清理区间变小。

### 6.6 选型：什么时候用 compact

| 场景 | 选择 | 理由 |
| --- | --- | --- |
| 事件流/埋点/日志 | delete | 每条都是独立事实，历史有价值 |
| 实体最新状态（用户画像、配置、库存快照） | compact | 只关心最新值，日志即表 |
| Kafka Streams KTable changelog / Connect 状态 | compact | 框架依赖「同 key 保最新」恢复状态 |
| 既要最新状态又要限期历史 | `compact,delete` | compact 保最新，retention 再兜底总量 |

compact 的代价清单：cleaner 线程持续读写放大（读脏区 + 重写段）；dedupe buffer 内存（默认 128MiB/线程）；key 基数大时 map 效率下降；tombstone 24h 窗口内存储不缩；**无 key 消息被静默丢弃**（生产端必须保证 key 非空，否则数据消失且无报错）。

追问方向：compact 会改变 logEndOffset 吗？（不会，LEO 只随追加增长；compact 改变的是段内物理布局与 logStartOffset 之前的可读边界。）

---

## 7. `__consumer_offsets`：把消费进度也变成日志

### 7.1 结论

消费位点不存在 ZooKeeper（4.x 已无 ZK），而是作为普通消息写进内部 topic `__consumer_offsets`：**默认 50 分区、`cleanup.policy=compact`、key = (group, topic, partition)**。每个 group 按哈希落到固定分区，该分区 leader 所在 broker 就是这个 group 的 coordinator。

### 7.2 源码证据

key 构造（`GroupMetadataManager#offsetCommitKey`，4.0 分支逐字；4.1 起对应 group-coordinator 模块 Java 类 `org.apache.kafka.coordinator.group.GroupMetadataManager`）：

```scala
def offsetCommitKey(groupId: String, topicPartition: TopicPartition): Array[Byte] = {
  MessageUtil.toVersionPrefixedBytes(OffsetCommitKey.HIGHEST_SUPPORTED_VERSION,
    new OffsetCommitKey()
      .setGroup(groupId)
      .setTopic(topicPartition.topic)
      .setPartition(topicPartition.partition))
}
```

即「版本前缀 + OffsetCommitKey schema{group, topic, partition}」；value 是 offset + metadata + 提交时间戳。同 key 只留最新提交——**这正是 compact 的教科书应用**：位点天然「同 key 保最新」，历史提交没有保留价值。

默认值（`GroupCoordinatorConfig`，group-coordinator 模块，4.0 分支核实）：

| 配置 | 默认值 |
| --- | --- |
| `offsets.topic.num.partitions` | 50（文档注明部署后不应更改） |
| `offsets.topic.replication.factor` | 3 |
| `offsets.topic.segment.bytes` | 100MiB（刻意小于普通 topic 的 1GiB，注释：便于更快 compact 与缓存加载） |
| `offsets.retention.minutes` | 7 天（`7*24*60`；2.1 起由 KIP-186 从 1 天改为 7 天） |

### 7.3 为什么从 ZooKeeper 迁到 Kafka 内部 topic

版本脉络：0.8.2 引入原生 offset 存储（OffsetCommit/OffsetFetch API + compacted topic，提交以 `acks=-1` 写入）；0.9 新 consumer 默认提交到 Kafka；4.0 随 ZooKeeper 整体移除，ZK 存位点的路径彻底消失（KRaft 元数据见 [KRaft 与 Controller](kraft-and-controller.md)）。

迁移动机（Confluent 0.8.2 发布博客原文口径）：

1. **ZK 写是瓶颈且无法水平扩展**：高频提交位点（甚至每条一提交）会把 ZK 打垮；Kafka 分区日志天然水平扩展，50 分区把提交压力摊到多台 broker。
2. **复用已有持久性机制**：位点写入走普通 produce 路径（acks=all + 副本），不需要为位点单独维护一套一致性协议。
3. **读路径 O(1)**：coordinator 内存缓存每个 (group, topic, partition) 的最新 offset，OffsetFetch 直接查缓存；成为分区 leader 时回放 compacted 日志重建缓存（期间返回 `OffsetsLoadInProgress`，客户端重试）。

### 7.4 边界与实践

- **50 分区不可事后改**：group → 分区是 `hash(group) % numPartitions`，改分区数会让所有 group 的 coordinator 归属漂移、缓存与提交错乱。扩容只能靠新建集群迁移。
- group 过期（空组超过 `offsets.retention.minutes`）时 coordinator 写入 tombstone，compact 后位点彻底消失——长期停机的消费组重启后位点丢失，按 `auto.offset.reset` 重来。
- 位点提交/拉取与 rebalance 的交互见[消费者与 Rebalance](consumer-and-rebalance.md)；`__consumer_offsets` 也是「compact topic 运维」的最常见实例（8.1 的段数问题它同样有）。

追问方向：为什么位点提交也走 ISR 而不是写本地文件？（coordinator 会因分区 leader 切换而漂移，位点必须跟着分区走；本地文件无法跨 broker 共享。）

---

## 8. 边界与排查

### 8.1 segment / 索引文件过多

症状：broker fd 耗尽、mmap 虚拟内存暴涨、启动恢复极慢、`kafka-dump-log` 都卡。成因：`segment.bytes`/`segment.ms` 过小、分区数过多、retention 过长、compact 不及时。每个段至少 4 个文件 + 2 个 mmap 映射，**文件数 ≈ 分区数 × 段数 × 4**。排查：

```bash
ls /data/kafka-logs | wc -l                          # 分区目录数
find /data/kafka-logs -name "*.index" | wc -l        # 索引文件数（≈段数）
lsof -p <broker-pid> | wc -l                         # fd 占用
```

### 8.2 异常关闭后的索引重建与日志恢复

正常关闭时 LogManager 在每个数据目录写 `.kafka_cleanshutdown`（`CleanShutdownFileHandler.CLEAN_SHUTDOWN_FILE_NAME`，内含 brokerEpoch）；启动时检测到就跳过恢复并删除标记。异常关闭（kill -9 / 断电）则走 `LogLoader#load` → `recoverLog`（4.0 分支，节选）：

```java
if (!hadCleanShutdown) {
    // 只恢复 recoveryPoint 之后的段——之前已 fsync，无需重扫
    Collection<LogSegment> unflushed = segments.values(recoveryPointCheckpoint, Long.MAX_VALUE);
    while (unflushedIter.hasNext() && !truncated) {
        LogSegment segment = unflushedIter.next();
        int truncatedBytes = recoverSegment(segment);
        if (truncatedBytes > 0) {
            // 发现损坏：截断点之后的所有段直接删除
            removeAndDeleteSegmentsAsync(unflushedRemaining);
            truncated = true;
        }
    }
}
```

单段恢复 `LogSegment#recover`：三个索引全部 `reset()` → 顺序遍历 `.log` 的每个 batch（`ensureValid()` 校验 CRC）→ 按 `validBytes - lastIndexEntry > indexIntervalBytes` 重建索引条目 → 遇到 `CorruptRecordException` 停止，`log.truncateTo(validBytes)` 截掉损坏尾部，索引 `trimToValidSize()`。**索引没有 checksum，损坏就整段重建**——这是「索引可再生、数据才是真相」的设计。

实践影响：默认不 fsync → recoveryPoint 可能远落后于 LEO → 异常关闭后要重扫大量段，恢复时间可达分钟级。`num.recovery.threads.per.data.dir` 控制每目录并行恢复线程；恢复期间分区不可用，是「默认不刷盘」的又一笔隐性代价。

### 8.3 磁盘写满

- 写满的目录触发 `KafkaStorageException`，`LogDirFailureChannel` 把该目录标记 offline，其上分区全部下线（JBOD 下单盘故障不拖垮整个 broker，见 8.4）；所有目录都坏则 broker 自杀（LogManager：`Shutdown broker because all log dirs ... have failed`）。
- 预防：retention 兜底 + 磁盘水位告警（建议 75% 告警、85% 干预）；注意索引预分配（3.7）与 compact 重写期间的**双倍空间峰值**（`.cleaned` 与旧段并存）。
- 磁盘满时 produce 报 `KAFKA_STORAGE_ERROR`，客户端可重试到其他副本所在 broker——但 leader 不在该盘则无解，只能扩容或清 retention。

### 8.4 log.dirs 多目录：JBOD 而非条带化

`log.dirs` 配多个目录时，Kafka 做的是 **JBOD**（Just a Bunch Of Disks）：每个分区目录完整落在一个盘上，**不做跨盘条带**。新分区分配策略见 `LogManager#nextLogDirs`（4.0 分支，节选）：

```scala
// count the number of logs in each parent directory (including 0 for empty directories)
val logCounts = allLogs.groupBy(_.parentDir).map { case (parent, logs) => parent -> logs.size }
...
dirCounts.sortBy(_._2).map { case (path, _) => new File(path) }.toList   // 分区数最少的目录优先
```

| 维度 | Kafka JBOD（log.dirs 多目录） | RAID0/条带化 |
| --- | --- | --- |
| 单盘故障影响 | 仅该盘上的分区下线，其余照常 | 整个阵列数据丢失 |
| 负载均衡 | 按**分区个数**均衡（不按流量/容量） | 按块均匀 |
| 热点风险 | 大流量分区集中在某盘时无法自动摊开 | 无 |
| 运维 | 可逐盘替换、逐目录恢复 | 重建成本高 |

注意「按分区数均衡」的坑：100 个小分区 + 1 个巨型分区可能让某盘容量远超其他盘；Kafka 不会按字节数 rebalance 已有分区（跨目录移动分区需借助副本重分配工具，运维细节见[可靠性与积压](reliability-and-backlog.md)）。

### 8.5 分层存储（一句话概述）

KIP-405 分层存储把冷段上传远端（broker 级开关 `remote.log.storage.system.enable`，topic 级开关 `remote.storage.enable`），本地只留热数据；`local.retention.ms/bytes` 默认 -2 表示继承 topic 的 retention（`LogConfig#localRetentionMs` 已核实）。远端段的索引、按时间查找的异步路径（5.2 的 `AsyncOffsetReader`）与本文本地存储机制互补，细节见[生态与新特性](ecosystem-and-new-features.md)。

### 8.6 排查速查表

| 症状 | 优先怀疑 | 验证手段 |
| --- | --- | --- |
| produce 延迟周期性尖峰 | fsync（flush 配置被调小）/ 索引冷页 page fault | LogFlushRateAndTimeMs；对照 3.5 warm 区注释 |
| 启动恢复数十分钟 | 异常关闭 + recoveryPoint 落后 | 日志 `Recovering unflushed segment`；`.kafka_cleanshutdown` 是否存在 |
| 消费者 OffsetOutOfRange | 落后超 retention / compact 空洞 + 旧位点 | GetOffsetShell 对比 logStartOffset 与提交位点 |
| 磁盘占用远超消息量 | 索引预分配、compact 重写峰值、retention 未生效 | `du` 对比 `.index` 大小；检查段最大时间戳 |
| 某盘 IO 打满其余盘空闲 | JBOD 分区数均衡 ≠ 流量均衡 | 按目录统计分区流量，重分配副本 |

---

## 9. 高频追问集

**Q1：为什么用稀疏索引而不是稠密索引？**
期望答案：消息 KB 级、索引间距默认 4KB，定位后顺序扫描代价极小；稀疏让索引体积缩到数据的约 1/500 量级（8B/4KB），更容易整体常驻页缓存，写入与崩溃重建成本也低。稠密索引体积逼近数据本身，反而挤占页缓存。本质是「顺序读便宜、随机读贵」前提下，用少量扫描换索引体积。

**Q2：为什么索引用 mmap，数据文件用 sendfile？**
期望答案：访问模式不同。索引是 8/12B 定长条目的随机小读 + 尾部小写，mmap 后二分就是指针解引用，免系统调用、免 JVM 堆拷贝；数据是顺序大写 + 大块读，`FileChannel.write` 写入页缓存、`FileRecords#writeTo` → `transferTo`（sendfile）直接从页缓存到网卡，数据全程不进用户态。大文件 mmap 还有 unmap STW（KAFKA-4614）与地址空间成本，所以刻意不用。

**Q3：给定 offset，Kafka 如何快速定位消息？**
期望答案：三级——`LogSegments`（ConcurrentSkipListMap）`floorEntry` 找 baseOffset ≤ target 的段，O(log S)；段内 `OffsetIndex#lookup` 在 mmap 数组上二分（warm 区优先）找 ≤ target 的最大索引条目，O(log E)；从条目物理位置 `FileRecords#searchForOffsetWithSize` 顺序扫到首个 lastOffset ≥ target 的 batch，扫描量 ≤ 约 4KB。最后 `log.slice` + sendfile 返回。

**Q4：compact 之后 offset 为什么不连续？会有问题吗？**
期望答案：offset 是写入时分配的逻辑序号，compact 只删记录不重编号（否则所有已提交位点、幂等序列、事务引用全部失效）。空洞由查找语义消化：索引查「≤ target 的最大条目」+ 扫描「≥ target 的第一条」，段内找不到就 `higherSegment` 顺延。消费者 seek 到被删 offset 会落到下一条存在的消息，不会报错（除非越过 logStartOffset）。

**Q5：默认不 fsync，断电会丢消息吗？**
期望答案：单机可能丢「未刷盘」尾部；但 `acks=all` + `min.insync.replicas>=2` 下已提交消息在多副本页缓存中，单机断电不丢已提交数据。边界是相关性故障（机房级断电）；此时要么接受风险，要么调小 flush.messages/flush.ms 换吞吐。另有隐性代价：recoveryPoint 落后导致异常关闭后恢复扫描量大。

**Q6：segment 滚动的触发条件有哪些？**
期望答案：五个（`LogSegment#shouldRoll`）——段大小 + 本批 > segment.bytes（1GiB）；段年龄 > segment.ms（7 天，按段内首条时间戳计）；位移索引满；时间索引满（索引上限 segment.index.bytes=10MiB）；本批最大 offset 超出 4B 相对偏移范围。compact topic 的时限还会被 max.compaction.lag.ms 压缩。

**Q7：索引里为什么存相对偏移？4 字节够吗？**
期望答案：相对偏移 = offset - baseOffset，4B int 可表示约 21 亿跨度，配合 1GiB 段大小绰绰有余；真溢出时 `canAppendOffset` 预判失败触发滚动新段，不会写坏索引。省下的 4B/条在百万条目级就是 MB 级收益。

**Q8：TimeIndex 为什么可能为空？时间戳乱序会查错吗？**
期望答案：`maybeAppend` 只在时间戳严格大于上一条索引时间戳时写入，v0 无时间戳或时间戳不增长时索引为空，按时间查找退化全扫。乱序不破坏索引语义（条目保证「大于索引 ts 的消息必在其 offset 之后」），但按时间查找是近似定位，极早时间戳的迟到消息可能被跳过，精确事件时间语义需消费端二次过滤。

**Q9：消费者会读到已删除的数据吗？retention 和消费位点是什么关系？**
期望答案：读不到已删的——delete 推进 logStartOffset 后旧 offset 直接 OffsetOutOfRangeException，按 auto.offset.reset 重置。Kafka 不感知消费者进度，不会为落后消费者延长 retention；lag 超过 retention 就是业务丢数据，必须监控。compact 下则可能错过旧版本（两次 poll 之间被清掉），tombstone 有 delete.retention.ms（24h）宽限。

**Q10：`__consumer_offsets` 为什么是 50 分区 + compact？**
期望答案：位点天然「同 (group,topic,partition) 保最新」，compact 完美匹配且让日志体积收敛；50 分区把提交吞吐摊到多 broker（ZK 写无法水平扩展是迁移动机），group 哈希定位分区 leader 即 coordinator，内存缓存保证 OffsetFetch O(1)。分区数部署后不可改（哈希归属会漂移）；段刻意 100MiB 便于快速 compact 与加载。

**Q11：索引文件损坏了怎么办？**
期望答案：索引无 checksum，`sanityCheck` 只做粗检（条目对齐、lastOffset ≥ baseOffset）；异常关闭后 `LogSegment#recover` 直接 reset 三个索引、重扫 `.log` 按 4KB 间隔重建，数据尾部损坏则截断。索引是可再生的派生数据，数据 batch 的 CRC 才是真相来源。

**Q12：log.dirs 配多块盘，一块坏了会怎样？**
期望答案：JBOD 而非条带化——坏盘目录被 LogDirFailureChannel 标记 offline，仅其上分区下线，broker 与其他盘照常；全部目录失败才 shutdown。新分区按「分区数最少」目录优先分配，不按流量/容量均衡，热点盘需要人工重分配。

---

## 10. 参考资料

官方文档：

- Kafka 4.0 官方文档（配置与运维口径）：https://kafka.apache.org/40/documentation.html
- 日志清理 / compact 设计文档：https://kafka.apache.org/documentation/#compaction
- KIP-405 分层存储：https://cwiki.apache.org/confluence/display/KAFKA/KIP-405%3A+Kafka+Tiered+Storage
- KIP-186（offsets.retention.minutes 默认 1 天 → 7 天，2.1）：https://cwiki.apache.org/confluence/display/KAFKA/KIP-186%3A+Increase+offsets+retention+default+to+7+days
- Confluent《What's coming in Apache Kafka 0.8.2》（offset 迁入 Kafka 的动机与 acks=-1 口径）：https://www.confluent.io/blog/whats-coming-in-apache-kafka-0-8-2/
- Kafka 0.8.2 官方实现文档（offset manager / compacted topic）：https://kafka.apache.org/082/implementation/distribution/

源码锚点（apache/kafka，`4.0` / `4.1` 分支；3.x 旧类名见开篇迁移表）：

- `org.apache.kafka.storage.internals.log.UnifiedLog#append / #roll / #flush / #read / #fetchOffsetByTimestamp / #searchOffsetInLocalLog`（4.1；4.0 为 `kafka.log.UnifiedLog` Scala）
- `org.apache.kafka.storage.internals.log.LogSegment#append / #shouldRoll / #translateOffset / #read / #findOffsetByTimestamp / #recover / #flush`
- `org.apache.kafka.storage.internals.log.OffsetIndex#append / #lookup`、`TimeIndex#maybeAppend / #lookup`
- `org.apache.kafka.storage.internals.log.AbstractIndex#createAndAssignMmap / #indexSlotRangeFor / #binarySearch / #warmEntries / #toRelative / #trimToValidSize`
- `org.apache.kafka.storage.internals.log.LogSegments#floorSegment`、`LocalLog#read / #roll / #flush / #markFlushed`
- `org.apache.kafka.storage.internals.log.LogLoader#load / #recoverLog`
- `org.apache.kafka.storage.internals.log.LogConfig`、`org.apache.kafka.server.config.ServerLogConfigs`（默认值）、`CleanerConfig`（cleaner 默认值）
- `org.apache.kafka.storage.internals.log.LogFileUtils`（文件后缀常量）、`TransactionIndex`（类 javadoc）
- `org.apache.kafka.storage.internals.checkpoint.LeaderEpochCheckpointFile / PartitionMetadataFile / CleanShutdownFileHandler`
- `org.apache.kafka.common.record.FileRecords#append / #writeTo / #searchForOffsetWithSize`、`org.apache.kafka.common.network.PlaintextTransportLayer#transferFrom`
- `kafka.log.LogCleaner`（内部 `Cleaner#doClean / #cleanSegments / #cleanInto / #shouldRetainRecord / #buildOffsetMap`）、`kafka.log.LogCleanerManager`（选脏逻辑）、`kafka.log.LogManager#nextLogDirs`（4.0 Scala 锚点；4.1 起 cleaner 三类为 `org.apache.kafka.storage.internals.log.LogCleaner` / `Cleaner` / `LogCleanerManager`）
- `kafka.coordinator.group.GroupMetadataManager#offsetCommitKey`（4.0 Scala 锚点；4.1 起为 group-coordinator 模块 Java 类）、`org.apache.kafka.coordinator.group.GroupCoordinatorConfig`（offsets topic 默认值）

---

## 附：一页速记

1. **结构**：分区 = 目录 = 若干 segment；每段 `.log/.index/.timeindex/.txnindex` 四件套 + `leader-epoch-checkpoint`；文件名 = 20 位补零 baseOffset；只有 active 段可写。
2. **滚动五条件**：字节满（1GiB）、时间到（7 天，按段内首条时间戳）、位移索引满、时间索引满（10MiB）、相对偏移溢出（4B）。
3. **写入**：append → FileChannel.write 进页缓存即返回；默认 flush.messages/flush.ms = Long.MAX_VALUE，**持久性靠副本不靠 fsync**；recoveryPoint 只是刷盘记账。
4. **索引**：OffsetIndex 8B（相对偏移 4B + 物理位置 4B），TimeIndex 12B（ts 8B + 相对偏移 4B）；每 >4KB 数据记一条（batch 粒度）；稀疏换体积与页缓存命中率；无 checksum，崩溃重建。
5. **IO 分工**：索引 mmap（随机小读，warm 区二分防冷页 page fault）；数据 sendfile（`writeTo → transferFrom → transferTo`），不进 JVM 堆。
6. **定位三级**：跳表 floorEntry 找段 → 索引二分找 ≤target 最大条目 → 顺序扫 ≥target 首个 batch（≤4KB）；compact 空洞靠「≥」语义 + higherSegment 消化。
7. **按时间找**：第一个 largestTimestamp ≥ T 的段 → TimeIndex 二分 → OffsetIndex 定位 → 扫描；CreateTime 乱序下是近似定位。
8. **清理**：delete 按段过期（retention.ms 7d / retention.bytes -1），推进 logStartOffset，不感知消费者；compact 同 key 保最新、无 key 丢弃、tombstone 留 24h、active 段与 lag 窗口不清；offset 永不重编号。
9. **__consumer_offsets**：50 分区 compact，key=(group,topic,partition)，0.8.2 引入 / 0.9 默认 / 4.0 随 ZK 移除；分区数不可改；coordinator = 分区 leader，内存缓存 O(1) 读。
10. **运维**：异常关闭按 recoveryPoint 重扫重建索引；JBOD 单盘故障只下线该盘分区、按分区数（非流量）均衡；磁盘满触发 LogDirFailureChannel；分层存储细节另见生态专题。

# Kafka 为什么快：高性能原理与零拷贝

> 一句话概括：Kafka 的快不是「内存队列」的快，而是五根支柱各拆一个瓶颈——顺序写拆磁盘寻道、页缓存拆进程内缓存的 GC 与双重缓存、sendfile 拆 CPU 数据拷贝、批量与压缩拆网络与系统调用开销、分区并行拆单机上限——并且这五件事互相成就，缺一根都会让另外几根打折。

预计阅读时间：大约 65 分钟

所属主题：[Kafka 常见面试题总结](summary.md)

版本基线：Apache Kafka 4.x（4.0 ~ 4.4，仅 KRaft）。源码锚点已对照 apache/kafka GitHub `4.0` 分支逐一核实（类名#方法名 + 文件路径见文末参考资料）；性能数字均注明官方/权威出处，未核实项在文中明确标注。

---

## 0. 阅读路线

| 读者 | 建议阅读 | 关注点 |
| --- | --- | --- |
| 初级 / 刚接触 Kafka | 第 1 章、第 2.1 ~ 2.2 节、第 4.1 ~ 4.2 节、第 8 章 Q1/Q4 | 五大支柱是什么、顺序写为什么快、零拷贝省了什么，能纠正「内存队列」误解 |
| 中级 / 日常开发 | 全部，重点 3.1 ~ 3.3、4.3 ~ 4.4、5.1 ~ 5.3 | 写路径与 fetch路径的源码链路、mmap 与 sendfile 分工、batch/压缩参数怎么生效 |
| 高级 / 准备面试深挖 | 3.4 ~ 3.5、4.5 ~ 4.6、5.4、第 7 章、第 8 章 | 持久性靠副本不靠 fsync、零拷贝失效场景逐一核实、冷读污染、重压缩的真实代价 |
| 资深 / 做技术选型 | 第 4.5 节（RocketMQ 对比）、第 6 章、第 7 章、第 8 章 Q9/Q10 | 存储布局与零拷贝方式的取舍、分区并行度上限、什么时候这些优化不成立 |

目录：

1. 总览：五大支柱各拆什么瓶颈
2. 顺序磁盘写：把磁盘当日志用
3. 页缓存：把缓存交给操作系统
4. 零拷贝：把数据搬运交给内核
5. 批量与压缩：把网络开销摊薄
6. 分区并行与水平扩展
7. 边界与代价汇总：什么时候这些优化不成立
8. 高频追问集
9. 参考资料
- 附：一页速记

---

## 1. 总览：五大支柱各拆什么瓶颈

**结论**：Kafka 单机吞吐高，不是因为某个单点技巧，而是整条数据通路上每一段都选了「最省」的做法。先给一张全景表，后面每章展开一根支柱。

| 支柱 | 拆掉的瓶颈 | 关键机制 | 源码/配置锚点 |
| --- | --- | --- | --- |
| 顺序磁盘写 | 磁盘寻道（随机 I/O） | append-only 日志、无原地更新、按 segment 整段删除 | `UnifiedLog#append`、`LogSegment#append` |
| 页缓存 | 进程内缓存的 GC、对象开销、双重缓存 | 写走 `FileChannel#write` 进 page cache，读命中缓存不落盘 | `FileRecords#append`、`log.flush.interval.messages` |
| 零拷贝 | CPU 数据拷贝 + 上下文切换 | consumer fetch 走 `FileChannel#transferTo`（Linux sendfile） | `FileRecords#writeTo` → `PlaintextTransportLayer#transferFrom` |
| 批量与压缩 | 网络带宽、每消息系统调用/请求开销 | producer 攒批、RecordBatch 级压缩、端到端不重压 | `RecordAccumulator#append`、`LogValidator` |
| 分区并行 | 单机 CPU/磁盘/网卡上限 | 分区散布到多 broker，生产消费按分区并行 | topic 分区数、consumer group 实例数 |

一条消息的完整通路（先看全局，再逐段深挖）：

```mermaid
flowchart LR
    P["Producer<br/>攒批 batch.size/linger.ms<br/>整批压缩"] -->|"网络：少量大请求"| B["Broker"]
    B --> W["顺序 append 到 segment<br/>FileChannel.write → 页缓存<br/>（默认不逐条 fsync）"]
    W --> D["磁盘：OS 异步刷脏页<br/>持久性靠多副本 ISR"]
    B --> R["Consumer fetch<br/>FileRecords.slice 定位<br/>transferTo/sendfile"]
    R -->|"页缓存 → 网卡<br/>不经用户态"| C["Consumer<br/>整批解压"]
```

**先纠正一个流传最广的误解**：Kafka 不是「内存队列，满了才刷盘」。官方设计文档的原话是：

> "All data is immediately written to a persistent log on the filesystem without necessarily flushing to disk. In effect this just means that it is transferred into the kernel's pagecache."
> （所有数据立即写入文件系统上的持久日志，只是不一定 flush 到磁盘——实质上就是写进了内核页缓存。）

也就是说：**每条消息都立刻落「文件」，只是不立刻落「盘片」**。「快」来自顺序写 + 页缓存 + 零拷贝的组合，而不是把数据攒在 JVM 堆里。这个区别在第 3 章会展开成持久性语义。

---

## 2. 顺序磁盘写：把磁盘当日志用

### 2.1 结论与数量级

**结论**：Kafka 把每个分区写成一个只追加（append-only）的日志文件，所有写操作都是顺序写；顺序写与随机写的吞吐差距在机械盘上是**数千倍**量级。

官方设计文档（Documentation → Design → Persistence）给出的基准：

> "the performance of linear writes on a JBOD configuration with six 7200rpm SATA RAID-5 array is about 600MB/sec but the performance of random writes is only about 100k/sec – a difference of over 6000X."
> （6 块 7200rpm SATA 盘阵列上，顺序写约 600MB/s，随机写只有约 100KB/s，相差 6000 倍以上。）

注意两点：

- 这是**机械盘时代的历史基准**，出处是官方设计文档，不是本文实测。SSD 上随机写与顺序写的差距大幅缩小（NVMe 随机写可达 GB/s 量级），但顺序写依然更优：没有寻道/擦写放大、对 I/O 调度与预读更友好。本文不给 SSD 的具体倍数，避免编造数字。
- 顺序写快的前提是**真的顺序**。分区数过多时这个前提会被打破，见 2.4。

### 2.2 机制：append-only + 按 segment 删除

Kafka 的存储结构（细节见兄弟专题 [log-storage-and-index.md](log-storage-and-index.md)）：

- 每个分区一个日志目录，日志切成若干 **segment**（`segment.bytes` 默认 1GiB，已核实 `LogConfig.DEFAULT_SEGMENT_BYTES = 1024 * 1024 * 1024`）；
- 写入永远追加到 active segment 末尾，**没有任何原地更新**；
- 过期删除以 segment 为单位整段删文件，不做逐条标记删除；
- 消息不被「消费掉就删除」——消费进度只是 consumer 自己维护的 offset，日志按 retention 策略保留。

写入路径的源码（`UnifiedLog#appendAsLeader` → 私有 `append`，4.0 分支）：

```scala
// maybe roll the log if this segment is full
val segment = maybeRoll(validRecords.sizeInBytes, appendInfo)
...
localLog.append(appendInfo.lastOffset, validRecords)
```

`LogSegment#append` 里就是纯粹的追加：

```java
int physicalPosition = log.sizeInBytes();   // 永远写在文件末尾
ensureOffsetInRange(largestOffset);
long appendedBytes = log.append(records);   // log 是 FileRecords
```

**为什么 Kafka 敢这么设计，而传统 MQ 不行？** 传统消息队列（如经典 ActiveMQ）要支持「单条消息确认后即删除」「按优先级重排」「随机更新消息状态」，这些语义天然导致随机写。Kafka 把语义收窄成「分区内有序、只追加、按 offset 顺序消费、按时间/大小整段过期」，才换来了全程顺序 I/O。**这是语义换性能的典型例子**。

唯一的例外是 log compaction（按 key 保留最新值的后台重写），它是后台批处理，不在写入热路径上。

### 2.3 对比：MySQL B+ 树为什么是随机写

官方设计文档对 B+ 树的评价：

> "Disk seeks come at 10 ms a pop, and each disk can do only one seek at a time so parallelism is limited."
> （一次磁盘寻道 10ms 起步，每块盘同一时刻只能做一次寻道，并行度受限。）

| 维度 | Kafka 分区日志 | MySQL InnoDB B+ 树 |
| --- | --- | --- |
| 写入位置 | 永远文件末尾，O(1) 定位 | 按主键找到叶子页，页内插入/分裂，O(log N) 次磁盘操作 |
| I/O 模式 | 顺序写 | 随机写（页分散在表空间各处） |
| 更新 | 无原地更新 | 原地更新页 + redo/undo |
| 删除 | 整段删文件 | 逐行标记删除 + purge |
| 读 | 按 offset 顺序读，预读友好 | 点查走索引，范围扫描叶子链表 |
| 换来的能力 | 只支持顺序消费 | 支持任意点查、事务、二级索引 |

两者没有优劣，只有语义取舍：数据库必须支持随机读写，所以付出随机 I/O 的代价并用 buffer pool/WAL 缓解；Kafka 砍掉随机访问语义，直接把顺序 I/O 的红利吃满。

### 2.4 边界：分区过多时顺序写退化为随机

**单个分区**的写是顺序的，但**一块盘上同时有几百上千个分区的 active segment 在追加**时，磁头（或 SSD 的写合并）看到的是多个文件尾部的交错写入——宏观上退化为随机写。此外还有：

- 每个分区一套 segment + 索引文件，文件句柄与 mmap 数量上涨；
- 每个分区独立的 flush/roll/索引维护开销；
- controller 元数据与 leader 选举压力随分区数线性上涨（KRaft 下见 [kraft-and-controller.md](kraft-and-controller.md)）。

分区数的完整代价清单（含页缓存污染、恢复时间）见 [reliability-and-backlog.md](reliability-and-backlog.md)。经验上单 broker 分区数应控制在数千以内并按磁盘数分摊，**「分区越多越快」是错的**。

### 2.5 实践与追问

- 实践：broker 用 JBOD 多盘分摊分区（每块盘各自顺序），避免把所有分区压在一块盘上；监控磁盘 `util%` 与写延迟，区分「顺序写慢」还是「已经退化成随机」。
- 追问方向：「Kafka 为什么不像数据库一样用 B+ 树？」→ 用 2.3 的表回答，落点在**语义取舍**；「SSD 时代顺序写还重要吗？」→ 差距缩小但仍有预读/写放大优势，且页缓存与零拷贝红利不变。

---

## 3. 页缓存：把缓存交给操作系统

### 3.1 写路径：FileChannel → page cache → OS 异步刷盘

**结论**：Kafka 写入只到内核页缓存为止，刷盘交给 OS 的脏页回写线程；默认配置下 broker **几乎从不主动 fsync**。

写路径源码链（均已核实）：

```text
UnifiedLog#append
  → LocalLog#append → LogSegment#append
    → FileRecords#append(MemoryRecords records)
        int written = records.writeFullyTo(channel);   // channel 是 FileChannel
        size.getAndAdd(written);
```

`FileChannel#write` 把字节拷贝进 page cache 就返回（这次拷贝是 CPU 拷贝，但发生在写入侧、且只有一次）；脏页由内核按 `vm.dirty_*` 参数异步回写。Kafka 自己的 flush 触发条件在 `UnifiedLog#append` 里：

```scala
if (localLog.unflushedMessages >= config.flushInterval) flush(false)
```

而 `config.flushInterval` 来自 `log.flush.interval.messages`，**默认值是 `Long.MAX_VALUE`**（已核实 `ServerLogConfigs.LOG_FLUSH_INTERVAL_MESSAGES_DEFAULT = Long.MAX_VALUE`）；定时 flush 的 `log.flush.scheduler.interval.ms` 默认同样是 `Long.MAX_VALUE`。也就是说默认配置下这两个条件永远不触发，flush 只发生在 segment roll（异步调度）与关闭等少数时机。`UnifiedLog#roll` 里的注释说得很直白：

```scala
// We avoid potentially-costly fsync call, since we acquire UnifiedLog#lock here
// which could block subsequent produces in the meantime.
```

### 3.2 读路径：追得上就完全不碰磁盘

consumer 大多时候在追最新数据（tail read），要读的字节刚写进 page cache 不久，直接命中。官方设计文档：

> "This combination of pagecache and sendfile means that on a Kafka cluster where the consumers are mostly caught up you will see no read activity on the disks whatsoever as they will be serving data entirely from cache."
> （页缓存 + sendfile 的组合意味着：只要消费者基本追平，磁盘上完全看不到读活动，数据全部来自缓存。）

这就是「Kafka 快得像内存队列」的真实来源：**读的是内存（页缓存），写的是磁盘（顺序 append），两边各取所长**。

### 3.3 为什么不用进程内缓存（对比 Redis）

这是高频面试题。官方设计文档给了四条理由，逐条对应：

| 理由 | 官方原文（节选） | 展开 |
| --- | --- | --- |
| 对象内存开销 | "The memory overhead of objects is very high, often doubling the size of the data stored (or worse)." | JVM 对象头、指针、对齐，堆内存放字节流至少翻倍 |
| GC 压力 | "Java garbage collection becomes increasingly fiddly and slow as the in-heap data increases." | 几十 GB 堆的 GC 停顿不可接受 |
| 双重缓存 | "even if a process maintains an in-process cache of the data, this data will likely be duplicated in OS pagecache, effectively storing everything twice." | 只要走普通文件 I/O，page cache 必然存在，进程内再存一份纯属浪费 |
| 重启丢缓存 | "this cache will stay warm even if the service is restarted, whereas the in-process cache will need to be rebuilt in memory (which for a 10GB cache may take 10 minutes)" | 页缓存归 OS 管，broker 进程重启缓存还在 |

官方给的总账：

> "we at least double the available cache by having automatic access to all free memory, and likely double again by storing a compact byte structure rather than individual objects. Doing so will result in a cache of up to 28-30GB on a 32GB machine without GC penalties."
> （32GB 机器上可获得 28~30GB 无 GC 代价的缓存。）

**和 Redis 的本质区别在访问模式**：Redis 是点查（按 key 取一个对象），需要丰富的数据结构与 O(1) 定位，进程内结构是刚需；Kafka 是**顺序字节流**，按 offset 定位后整段搬运，字节数组就是最优表示，根本不需要对象化。所以「Kafka 为什么不像 Redis 用进程内缓存」的答案不是「Kafka 更聪明」，而是**访问模式决定了缓存形态**。

### 3.4 持久性权衡：不 fsync，靠多副本

**结论**：Kafka 的持久性承诺不建立在「每条消息 fsync」上，而建立在「消息被 ISR 中所有副本写入日志」上。

官方设计文档解释了为什么不逐条 fsync：

> "we do not want to require the use of fsync on every write for our consistency guarantees as this can reduce performance by two to three orders of magnitude."
> （逐条 fsync 会让性能下降两到三个数量级。）

以及持久性的正式定义：

> "A message is considered committed only when all replicas in the in-sync replicas (ISR) for that partition have applied it to their log. Once a published message is committed, it will not be lost as long as one broker that replicates the partition to which this message was written remains 'alive'."

翻译成工程配置：`acks=all` + `min.insync.replicas>=2` + 副本数 3，消息在多台机器的页缓存/日志里各有一份，单机掉电丢的是未刷盘脏页，其他副本还在。副本机制的完整语义（ISR 收缩、unclean 选举、HW/LSO）见 [replication-and-isr.md](replication-and-isr.md)。

**边界**：如果所有副本同时掉电（同机房断电、`min.insync.replicas=1` 且唯一副本崩溃），未 fsync 的数据确实会丢。Kafka 没有回避这一点——官方文档明说保证的前提是「至少一个 in-sync 副本活着」。要求单机掉电零丢失的场景，要么调小 `log.flush.interval.messages`（付出数量级性能代价），要么靠跨机架/跨 AZ 副本部署。

### 3.5 边界：冷读回填污染页缓存

页缓存是 OS 全局 LRU（或变体）。当一个落后很久的 consumer 开始补历史数据（cold read）：

1. 大量冷 segment 被读入页缓存；
2. 挤掉正在被 tail read 的热页；
3. 正常 consumer 的读开始落盘，延迟抖动，甚至拖累同盘其他分区。

这就是「页缓存污染」，与分区数过多、大 backlog 回放叠加时尤其明显，排查与缓解（限流、隔离、分层存储）见 [reliability-and-backlog.md](reliability-and-backlog.md)。另一个相关细节：索引文件的 mmap 访问也有冷热问题，`AbstractIndex` 专门做了「warm section」优化（见 4.4）。

### 3.6 实践与追问

- 实践：broker 的 JVM 堆只给几个 GB（够元数据与请求处理即可），**其余内存全部留给页缓存**；不要给 Kafka 配大堆——这是社区通行经验，不是官方硬性数字。
- 追问方向：「掉电了数据怎么办？」→ 3.4；「为什么重启后 Kafka 还是快？」→ 页缓存归 OS，进程重启缓存仍热；「Kafka 用 direct I/O 吗？」→ 不用，普通文件 I/O 正是为了吃页缓存。

---

## 4. 零拷贝：把数据搬运交给内核

### 4.1 传统路径：四次拷贝、四次上下文切换

**结论**：把文件数据发到网络，传统 `read() + write()` 要 4 次数据拷贝（2 次 DMA + 2 次 CPU）和 4 次用户态/内核态切换；sendfile 把 CPU 拷贝降到 1 次（支持 DMA gather 时降到 0 次）、切换降到 2 次。

传统路径（出处：IBM developerWorks《Efficient data transfer through zero copy》，现标题 "Java ZeroCopy I/O optimization for high throughput networking"；Kafka 官方设计文档 Efficiency 一节给出同样的四步）：

```mermaid
flowchart LR
    subgraph 传统 read + write
        D1["磁盘"] -->|"① DMA 拷贝"| K1["内核读缓冲区<br/>(page cache)"]
        K1 -->|"② CPU 拷贝"| U["用户态缓冲区<br/>(JVM byte[])"]
        U -->|"③ CPU 拷贝"| K2["内核 socket 缓冲区"]
        K2 -->|"④ DMA 拷贝"| N1["网卡"]
    end
```

| 步骤 | 动作 | 执行者 | 上下文切换 |
| --- | --- | --- | --- |
| ① | 磁盘 → 内核读缓冲区（page cache） | DMA | `read()` 进入内核（第 1 次） |
| ② | 内核读缓冲区 → 用户态缓冲区 | **CPU** | `read()` 返回用户态（第 2 次） |
| ③ | 用户态缓冲区 → socket 缓冲区 | **CPU** | `write()` 进入内核（第 3 次） |
| ④ | socket 缓冲区 → 网卡 | DMA | `write()` 返回用户态（第 4 次） |

IBM 原文："the copy operation requires four context switches between user mode and kernel mode, and the data is copied four times"。其中②③两次 CPU 拷贝纯属浪费——数据只是路过用户态，应用一个字节都没改。

### 4.2 sendfile 与 DMA gather

`sendfile()`（Java 对应 `FileChannel#transferTo`）让数据**不出内核**：

- 普通 sendfile：① DMA 磁盘→page cache，② CPU page cache→socket 缓冲区，③ DMA socket 缓冲区→网卡。**3 次拷贝（仅 1 次 CPU）、2 次上下文切换**（一次 `transferTo` 系统调用进出）。IBM 原文："we've reduced the number of context switches from four to two and reduced the number of data copies from four to three (only one of which involves the CPU)"。
- 网卡支持 **gather operations**（Linux 2.4+）时：① DMA 磁盘→page cache，② 只把「数据位置+长度」的**描述符**追加到 socket 缓冲区，DMA 引擎直接从 page cache  gather 到网卡。**2 次 DMA 拷贝、0 次 CPU 数据拷贝**。IBM 原文："only descriptors with information about the location and length of the data are appended to the socket buffer. The DMA engine passes data directly from the kernel buffer to the protocol engine, thus eliminating the remaining final CPU copy."

所以「零拷贝」的准确含义是：**零次 CPU 参与的数据拷贝**（DMA 拷贝仍在，上下文切换也仍有 2 次）。面试把这点说清楚，比背「四次变两次」更加分。

Kafka 官方设计文档还点出了多消费者场景的复利：

> "data is copied into pagecache exactly once and reused on each consumption instead of being stored in memory and copied out to user-space every time it is read."
> （数据只进一次页缓存，每次消费都复用它。）

### 4.3 Kafka 的 fetch 零拷贝源码链路

**结论**：consumer fetch 的响应数据从定位到发出，全程不经过用户态数据拷贝。链路（4.0 分支逐一核实）：

```mermaid
flowchart TD
    A["KafkaApis#handleFetchRequest"] --> B["ReplicaManager#fetchMessages<br/>→ readFromLog"]
    B --> C["Partition#fetchRecords<br/>→ UnifiedLog#read → LocalLog#read<br/>→ LogSegment#read"]
    C --> D["FileRecords#slice(startPosition, fetchSize)<br/>只记录起止位置的视图，不读数据"]
    D --> E["FetchResponse.setRecords(data.records)<br/>FileRecords 原样透传"]
    E --> F["FileRecords#writeTo<br/>→ TransferableChannel#transferFrom"]
    F --> G["PlaintextTransportLayer#transferFrom<br/>→ fileChannel.transferTo(position, count, socketChannel)"]
    G --> H["内核 sendfile：page cache → 网卡"]
```

关键源码一：`LogSegment#read` 返回的是**切片视图**，不是读出来的字节：

```java
return new FetchDataInfo(offsetMetadata, log.slice(startPosition, fetchSize),
    adjustedMaxSize < startOffsetAndSize.size, Optional.empty());
```

关键源码二：`FileRecords#writeTo`（`FileRecords` 位于 clients 模块 `org.apache.kafka.common.record`，3.x/4.x 路径一致）：

```java
@Override
public int writeTo(TransferableChannel destChannel, int offset, int length) throws IOException {
    ...
    long position = start + offset;
    int count = Math.min(length, oldSize - offset);
    return (int) destChannel.transferFrom(channel, position, count);
}
```

关键源码三：明文传输层直接把 `FileChannel` 交给 `transferTo`：

```java
// PlaintextTransportLayer
@Override
public long transferFrom(FileChannel fileChannel, long position, long count) throws IOException {
    return fileChannel.transferTo(position, count, socketChannel);
}
```

`FileChannel#transferTo` 在 Linux 上路由到 `sendfile()`。注意整条链路里 **broker 的 JVM 堆中没有消息数据的副本**：`slice` 是视图，`writeTo` 是委托，数据始终在内核。网络模型与请求处理的完整流程见 [architecture-and-request-flow.md](architecture-and-request-flow.md)。

### 4.4 mmap 用于索引，sendfile 用于数据：分工与原因

**结论**：Kafka 对**索引文件**用 mmap（`MappedByteBuffer`），对**数据文件**用普通 write + sendfile，两者分工明确。

索引侧源码（`AbstractIndex#createMappedBuffer`）：

```java
if (writable)
    idx = raf.getChannel().map(FileChannel.MapMode.READ_WRITE, 0, length);
else
    idx = raf.getChannel().map(FileChannel.MapMode.READ_ONLY, 0, length);
```

| 维度 | 索引文件（offset/time index） | 数据文件（segment .log） |
| --- | --- | --- |
| 大小 | 小（`segment.index.bytes` 默认 10MiB，已核实） | 大（默认 1GiB/段） |
| 访问模式 | 稀疏二分查找，随机小 I/O | 顺序追加写、顺序批量读 |
| 更新 | 有原地写（追加索引项、roll 时截断） | 纯追加，无原地更新 |
| 选择 | mmap：省掉每次小 I/O 的 read/write 系统调用，直接操作映射内存 | sendfile：数据不进用户态；mmap 大文件反而引入缺页中断与 TLB 压力 |
| 关键约束 | 索引必须可写映射 | `transferTo` 需要 `FileChannel`，`MappedByteBuffer` 无法直接 sendfile |

为什么数据文件不用 mmap？三个原因：① mmap 的收益在「频繁小随机访问」，大文件顺序搬运恰恰是 sendfile 的主场；② 冷数据 mmap 读会触发缺页中断阻塞线程，而 sendfile 路径的磁盘 I/O 由内核异步处理；③ 映射大文件的地址空间/TLB 开销与 unmap 时的 STW 风险（`AbstractIndex#closeHandler` 注释引用了 KAFKA-4614：JVM 靠 GC 释放映射可能造成长时间 STW，所以 Kafka 主动 unmap）。

索引侧还有一个精彩的边界优化，值得面试展开：`AbstractIndex#warmEntries` 的长注释指出，**标准二分查找对页缓存不友好**——索引涨到新一页时，二分会跳到很久没访问的中间页，触发缺页，实测可把 produce 延迟从几毫秒打到约 1 秒。解法是「warm section」：目标若落在最后 `8192 / entrySize()` 个索引项内，只在这个热区里二分（对应约 4MB 日志的 offset 索引），保证热区页面常驻缓存。这是「算法复杂度正确 ≠ 缓存友好」的活教材。索引结构细节见 [log-storage-and-index.md](log-storage-and-index.md)。

### 4.5 对比 RocketMQ：混合存储 + mmap 的另一条路

> 说明：本节 RocketMQ 部分基于其公开设计文档与社区通行实现描述，**未在本次逐行核实 RocketMQ 源码**，版本以 RocketMQ 4.x 经典实现为准。

| 维度 | Kafka | RocketMQ（4.x 经典实现） |
| --- | --- | --- |
| 存储布局 | 每分区独立日志，天然按分区顺序 | 所有 topic 混合写入单个 CommitLog（全局顺序写），按 ConsumeQueue 索引消费 |
| 写路径 | 普通 `FileChannel#write` → 页缓存 | mmap（`MappedFile`/`MappedByteBuffer`）写 CommitLog，配合预热/mlock |
| 读路径 | sendfile，数据不进用户态 | 经典实现经 mmap 缓冲读出再写 socket（mmap+write），比 sendfile 多一次 CPU 拷贝 |
|  topic 数很多时 | 分区文件多，顺序写退化（2.4） | 写入始终单文件顺序，但消费读按 topic 跳跃，读侧随机化 |

取舍逻辑：RocketMQ 用「混合存储」保证**写入侧永远顺序**（topic 数爆炸也不退化），代价是消费读要经 ConsumeQueue 二次定位、读侧局部性差；Kafka 用「分区分文件」保证**读写两侧都顺序**（单分区视角），代价是分区数过多时写侧退化。两者都重度依赖页缓存，零拷贝方式不同但目标一致。选型时 topic/队列数量级是关键变量。

### 4.6 零拷贝失效场景（逐一核实）

**① SSL/TLS：必须经用户态加密，sendfile 失效。** 官方设计文档明说：

> "TLS/SSL libraries operate at the user space (in-kernel `SSL_sendfile` is currently not supported by Kafka). Due to this restriction, `sendfile` is not used when SSL is enabled."

源码证据：`SslTransportLayer#transferFrom` 里没有任何 `transferTo`，而是读进一个 32KB 的 direct buffer 再加密：

```java
int transferSize = 32768;
fileChannelBuffer = ByteBuffer.allocateDirect(transferSize);
...
int bytesRead = fileChannel.read(fileChannelBuffer, pos);  // 数据进用户态
...
int networkBytesWritten = write(fileChannelBuffer);        // write 内部 sslEngine.wrap(src, netWriteBuffer)
```

数据路径退化为「page cache → 用户态 direct buffer → SSLEngine 加密 → netWriteBuffer → socket」，CPU 拷贝与加密开销都回来了。**开启 SSL 后吞吐下降是预期行为**，不是故障。

**② broker 重压缩：代价在写入路径，要精确表述。** topic 级 `compression.type` 若不是 `producer` 且与 producer 实际编码不同，`LogValidator#validateMessagesAndAssignOffsetsCompressed` 会走重建路径：

```java
boolean inPlaceAssignment = sourceCompressionType == targetCompression.type();
...
if (!inPlaceAssignment) {
    return buildRecordsAndAssignOffsets(...);   // 解压迭代 → 按 targetCompression 重新编码压缩
}
```

上面引文做了简化，完整判定还有两个强制重建条件：`firstBatch.magic() != toMagic`（或目标 magic 为 V0）、批内 record offset 不连续，都会置 `inPlaceAssignment = false`（4.x 仅 v2 基线下这两种情况罕见）。

注意精确边界：**重压缩发生在 produce 写入路径**（解压校验 + 重压缩，CPU 与内存拷贝大涨，破坏端到端压缩）；重压缩后的字节落盘后，fetch 路径**仍然可以 sendfile**。所以「重压缩让零拷贝失效」是不严谨的说法——它让「producer 压缩 → broker 原样存储 → consumer 解压」的端到端链路失效，fetch 零拷贝本身还在。真正让 fetch 零拷贝失效的是 SSL（①）与历史上的格式下转换（③）。

**③ 消息格式下转换：4.x 已移除。** 旧版本中老客户端 fetch 需要 broker 把 v2 消息下转换成 v0/v1，必须在用户态重建消息，零拷贝失效。KIP-724 在 4.0 移除了 v0/v1 写入与下转换："Fetch requests v3 or lower and down-conversion to message formats v0 and v1 won't be supported"，`log.message.format.version` 配置一并删除。**4.x 基线下这个失效场景已不存在**（磁盘上残留的 v0/v1 旧数据仍可能原样返回，但不再发生转换——已核实 4.0 读路径 `UnifiedLog#read` → `LocalLog#read` → `LogSegment#read` 全程无任何 magic 转换逻辑；KIP-724 原文亦明确 "v0 and v1 records may be returned if they are stored on disk in such message format versions"）。

**④ 分层存储远程读：不走本地 sendfile。** `ReplicaManager#readFromLog` 中，offset 落在远程存储的 fetch 会构造 `RemoteStorageFetchInfo` 走远程读取路径，数据经用户态中转，本地页缓存/sendfile 红利不适用。见 [ecosystem-and-new-features.md](ecosystem-and-new-features.md)。

### 4.7 实践与追问

- 实践：内网集群用 PLAINTEXT 吃满零拷贝；跨公网/合规要求才上 SSL，并按加密后的吞吐重新做容量规划。topic 保持 `compression.type=producer`（默认值），把压缩决策权留给 producer。
- 追问方向：「怎么验证线上走了 sendfile？」→ 思路：对比 SSL/明文吞吐、`perf top` 观察是否出现 `copy_user` 类内核函数、strace 看 `sendfile` 系统调用（定性手段，本文未实测）；「零拷贝是不是完全没有拷贝？」→ 4.2 的 DMA gather 表述。

---

## 5. 批量与压缩：把网络开销摊薄

### 5.1 producer 攒批：batch.size 与 linger.ms

**结论**：producer 不是逐条发消息，而是按分区攒成 batch，「攒满 `batch.size` 或等够 `linger.ms`」就发；一次请求可携带多个分区的多个 batch。

默认值（已核实 `ProducerConfig`，4.0 分支）：

| 参数 | 默认值 | 说明 |
| --- | --- | --- |
| `batch.size` | 16384（16KB） | 每分区 batch 上限；0 禁用攒批 |
| `linger.ms` | **5**（4.0 起从 0 改为 5） | 未满 batch 的最长等待 |
| `compression.type` | none | producer 端压缩编码 |

`linger.ms` 默认值变更是 4.0 的重要行为变化，官方 doc 原文：

> "The default changed from 0 to 5 in Apache Kafka 4.0 as the efficiency gains from larger batches typically result in similar or lower producer latency despite the increased linger."
> （更大 batch 的效率收益通常让端到端延迟不升反降，所以默认等 5ms。）

攒批判定源码（`RecordAccumulator#batchReady`）：

```java
long timeToWaitMs = backingOff ? retryBackoff.backoff(...) : lingerMs;
boolean expired = waitedTimeMs >= timeToWaitMs;
boolean sendable = full
        || expired
        || exhausted      // 缓冲池耗尽，有线程在等内存
        || closed
        || flushInProgress()
        || transactionCompleting;
```

即「满 / 超时 / 内存压力 / 关闭 / flush / 事务提交」任一满足就发。batch 内存分配在 `RecordAccumulator#append`：

```java
int size = Math.max(this.batchSize, AbstractRecords.estimateSizeInBytesUpperBound(
        RecordBatch.CURRENT_MAGIC_VALUE, compression.type(), key, value, headers));
buffer = free.allocate(size, maxTimeToBlock);
```

注意 `Math.max`：**单条超大消息会分配超过 batch.size 的缓冲**，batch.size 是「攒批上限」而非「消息大小上限」。发送侧 `RecordAccumulator#drain` 按 broker 节点收集 batch，受 `max.request.size` 约束。参数调优全貌见 [producer-and-partitioning.md](producer-and-partitioning.md)。

### 5.2 消息格式 v2：为批量与压缩而生的 RecordBatch

**结论**：0.11 引入的 magic v2 格式把「批」做成一等公民：批头共享元数据，批内 record 用 varint + delta 编码，压缩作用于整批。

批头布局（已核实 `DefaultRecordBatch`，`RECORD_BATCH_OVERHEAD = 61` 字节）：

| 字段 | 大小 | 作用 |
| --- | --- | --- |
| BaseOffset / Length | 8 + 4 | 批首 offset、批长度 |
| PartitionLeaderEpoch / Magic / CRC | 4 + 1 + 4 | epoch 校验、格式版本、CRC-32C |
| Attributes | 2 | **bit 0-2 压缩编码**、bit 3 时间戳类型、bit 4 事务、bit 5 控制批 |
| LastOffsetDelta / BaseTimestamp / MaxTimestamp | 4 + 8 + 8 | 批内 offset/时间戳基准 |
| ProducerId / ProducerEpoch / BaseSequence | 8 + 2 + 4 | 幂等/事务去重（见 [exactly-once-and-transactions.md](exactly-once-and-transactions.md)） |
| RecordsCount | 4 | 批内条数 |

批内单条 record（已核实 `DefaultRecord` 类注释与 `writeTo`）：

```text
Record =>
  Length => Varint
  Attributes => Int8
  TimestampDelta => Varlong     // 相对批 BaseTimestamp 的差值
  OffsetDelta => Varint         // 相对批 BaseOffset 的差值
  KeyLength => Varint, Key => Bytes
  ValueLength => Varint, Value => Bytes
  HeadersCount => Varint, Headers => [...]
```

```java
ByteUtils.writeVarlong(timestampDelta, out);
ByteUtils.writeVarint(offsetDelta, out);
```

两个省字节的要点：

- **delta 编码**：批内 offset 从 0 递增、时间戳相近，差值通常 1~2 字节，而绝对 offset/timestamp 各要 8 字节；
- **varint**：小整数用 1 字节表示（ZigZag + 变长），key/value 长度、header 数量全部变长编码。

小消息越多，批头与 delta 编码摊薄得越狠——这正是「100 字节小消息也能跑出高吞吐」的格式基础。

### 5.3 压缩类型对比

Kafka 支持四种编码（已核实 `CompressionType` 枚举 id 与默认级别）：

| 编码 | id | 默认压缩级别（源码） | 压缩率 | CPU 开销 | 典型定位 |
| --- | --- | --- | --- | --- | --- |
| gzip | 1 | `Deflater.DEFAULT_COMPRESSION` | 最高 | 最高 | 带宽极贵、CPU 富余 |
| snappy | 2 | —（库默认） | 中 | 低 | 低延迟通用 |
| lz4 | 3 | 9（范围 1~17） | 中 | 低 | 吞吐/延迟均衡，常用默认选择 |
| zstd | 4 | 3（范围 -131072~22） | 高（接近 gzip） | 中（级别可调） | 跨数据中心、带宽敏感 |

> 压缩率/CPU 的排序是社区通行定性结论（JSON/日志类文本冗余高、压缩收益大），**本文不给具体压缩率数字**；精确对比应在自己的payload上实测。官方设计文档的表述是："Kafka supports GZIP, Snappy, LZ4 and ZStandard compression protocols."

压缩作用于**整批**而非单条：官方文档解释了原因——冗余主要来自同类消息之间的重复（JSON 字段名、UA 字符串），单条压缩几乎榨不出油水。`ProducerConfig` doc 也写明："Compression is of full batches of data, so the efficacy of batching will also impact the compression ratio (more batching means better compression)."——**攒批越大，压缩率越高**，两根支柱互相成就。

### 5.4 端到端压缩：broker 默认不重压，零拷贝保持

**结论**：默认链路是「producer 压缩 → broker 校验后原样存储压缩字节 → consumer 解压」，broker 不做重压缩，fetch 零拷贝保持。

官方设计文档（End-to-end Batch Compression）：

> "The broker decompresses the batch in order to validate it. ... This batch of messages is then written to disk in compressed form. The batch will remain compressed in the log and it will also be transmitted to the consumer in compressed form. The consumer decompresses any compressed data that it receives."

注意「broker decompresses ... to validate」与「不重压缩」并存：**解压是为了校验**（条数、CRC、offset 连续性），校验完写入的仍是压缩字节。源码上还有进一步优化——当源/目标压缩一致且 magic v2 时，`LogValidator` 用 `skipKeyValueIterator` 跳过 key/value 的拷贝，只改批头：

```java
// we can update the batch only and write the compressed payload as is;
firstBatch.setLastOffset(lastOffset);
...
firstBatch.setPartitionLeaderEpoch(partitionLeaderEpoch);
```

topic 级默认值已核实：`LogConfig.DEFAULT_COMPRESSION_TYPE = BrokerCompressionType.PRODUCER.name`，即 `compression.type=producer`，`getCompression()` 对 PRODUCER 返回 `Optional.empty()`（不强制任何编码）。只有显式改成其他编码且与 producer 不一致时才触发 4.6② 的重压缩。

consumer 侧解压锚点：`DefaultRecordBatch#iterator` → `recordInputStream` → `Compression.of(compressionType()).build().wrapForInput(...)`，解压发生在 consumer JVM，broker 全程不碰解压后的字节。

```mermaid
flowchart LR
    A["producer<br/>整批 lz4 压缩"] -->|"压缩字节"| B["broker LogValidator<br/>解压校验（跳过 key/value 拷贝）<br/>压缩一致 → 只改批头"]
    B -->|"压缩字节原样 append"| C["segment 日志<br/>存的就是压缩字节"]
    C -->|"sendfile 压缩字节"| D["consumer<br/>整批解压"]
```

### 5.5 边界与实践

- `batch.size` 调大浪费内存（每个分区预分配缓冲，官方 doc："A very large batch size may use memory a bit more wastefully"）；`linger.ms` 调大增加低负载时的首条延迟。
- 压缩把 CPU 从 broker 挪到 producer/consumer 两端；payload 本身已压缩（图片、protobuf 紧凑编码）时收益很小。
- 小消息高频场景：攒批 + 压缩收益最大；大消息（接近 `max.request.size`）场景：攒批空间小，压缩级别别选太高。
- 实践示例（producer 端，吞吐优先）：

```properties
batch.size=65536
linger.ms=10
compression.type=lz4
acks=all
```

- 追问方向：「broker 到底解不解压？」→ 校验要解压（且可跳过 key/value），存储与转发保持压缩；「压缩会不会破坏零拷贝？」→ 默认不会，重压缩才破坏端到端链路（4.6② 的精确表述）。

---

## 6. 分区并行与水平扩展

**结论**：分区是 Kafka 的并行与扩展单位——日志分片到多 broker，生产消费并行度都以分区数为上限；这是单机队列给不了的扩展方式。

| 维度 | 单机队列（单节点 ActiveMQ/RabbitMQ 队列） | Kafka |
| --- | --- | --- |
| 扩展方式 | 垂直：加 CPU/内存/磁盘，有上限 | 水平：加分区 + 加 broker，吞吐近线性扩展 |
| 生产并行 | 单队列写入点 | 多分区可并行写不同 broker |
| 消费并行 | 单队列多线程竞争，锁/确认开销 | consumer group 内每实例独占若干分区，无竞争 |
| 并行度上限 | 单机资源 | 生产侧：分区数；消费侧：min(分区数, 组内实例数) |
| 顺序保证 | 队列级 | 分区内有序，跨分区无序 |

要点：

- 分区 leader 散布到不同 broker，写入压力随分区分布摊开；consumer group 的实例数超过分区数时多出的实例空转（rebalance 细节见 [consumer-and-rebalance.md](consumer-and-rebalance.md)）。
- 分区数不是越多越好：写侧顺序性退化（2.4）、元数据与选举压力、端到端延迟都会上涨，代价清单见 [reliability-and-backlog.md](reliability-and-backlog.md)。
- 权威吞吐参照（LinkedIn 2014 基准，Jay Kreps，出处见参考资料）：3 台廉价机器（Xeon 2.5GHz 六核、6×7200rpm SATA JBOD、32GB RAM、1Gb 网卡），6 分区、100 字节消息：单线程异步无副本 821,557 条/s（78.3MB/s）；3 副本异步 786,980 条/s；3 副本同步（等全部 ISR）421,823 条/s；**3 个 producer 进程合计 2,024,032 条/s（193MB/s）**；消费侧单线程 940,521 条/s（89.7MB/s），3 消费进程合计 2,615,968 条/s（249.5MB/s）。注意这是 2014 年机械盘 + 千兆网的历史数据，用来说明「水平扩展 + 顺序写 + 页缓存」的量级，不是现代硬件的上限。

---

## 7. 边界与代价汇总：什么时候这些优化不成立

| 场景 | 失效的支柱 | 表现 | 缓解 |
| --- | --- | --- | --- |
| 小消息 + 极低 linger + 同步逐条 send | 批量 | 每消息一个请求，系统调用/网络开销主导 | 调大 `linger.ms`/`batch.size`；4.0 默认 linger=5 已缓解 |
| 大 backlog 回放、冷读 | 页缓存 | 冷页挤掉热页，tail read 落盘，全 broker 延迟抖动 | 消费限流、读写隔离、分层存储；见 [reliability-and-backlog.md](reliability-and-backlog.md) |
| 开启 SSL/TLS | 零拷贝 | 数据经用户态加密，吞吐明显下降 | 预期行为；容量按加密后重估；内网用明文 |
| topic `compression.type` 覆盖 producer 编码 | 端到端压缩 | broker 解压+重压缩，produce CPU/内存大涨 | 保持默认 `producer` |
| 单 broker 分区数过多 | 顺序写 | 多文件尾交错写，宏观随机化；句柄/元数据膨胀 | 控制分区数、JBOD 分摊、扩 broker |
| 跨 AZ/跨机房副本 | 网络 | acks=all 的延迟受 RTT 支配，吞吐受带宽限制 | 机架感知、follower fetching（KIP-392）、压缩 |
| 逐条 fsync（调小 flush interval） | 页缓存异步刷盘 | 官方：性能下降两到三个数量级 | 用多副本换持久性，而不是 fsync |
| 分层存储远程读 | 本地页缓存 + sendfile | 远程数据经用户态中转 | 热数据留本地；见 [ecosystem-and-new-features.md](ecosystem-and-new-features.md) |
| 消费落后太多触发远程/磁盘读 | 零拷贝的缓存前提 | sendfile 仍在，但 DMA 源头是磁盘而非缓存 | 本质是冷读问题，同上 |

一句话：**这些优化都是「条件最优」——顺序访问、追平消费、明文传输、合理分区数**。条件被破坏时，Kafka 不会报错，只会 quietly 变慢，所以排查性能问题先核对这张表。

---

## 8. 高频追问集

**Q1：零拷贝减少的是 CPU 拷贝还是上下文切换？**

期望答案：两者都减，但要说精确。传统 read+write：4 次拷贝（2 DMA + 2 CPU）、4 次上下文切换；sendfile：3 次拷贝（1 CPU）、2 次切换；网卡支持 DMA gather 时：2 次 DMA 拷贝、0 次 CPU 数据拷贝。「零拷贝」的零指 **CPU 数据拷贝为零**，DMA 拷贝和系统调用仍在。加分项：说出 Kafka 的落点是 `FileChannel#transferTo` → `PlaintextTransportLayer#transferFrom`。

**Q2：为什么 Kafka 不像 Redis 一样用进程内缓存？**

期望答案：四条官方理由（对象开销翻倍、GC 随堆增大恶化、与 page cache 双重缓存、进程重启丢缓存而页缓存仍热）+ 一条本质区别（Redis 是点查需要数据结构，Kafka 是顺序字节流，字节数组即最优表示）。加分项：32GB 机器 28~30GB 无 GC 缓存的官方账本。

**Q3：sendfile 什么时候失效？**

期望答案：① SSL/TLS——加密在用户态，`SslTransportLayer#transferFrom` 走 32KB direct buffer + `sslEngine.wrap`，官方文档明确 SSL 下不用 sendfile；② 历史上的消息格式下转换——4.0 起随 KIP-724 移除，4.x 不再存在；③ 分层存储远程读不走本地 sendfile。易错点：broker 重压缩破坏的是**端到端压缩**（写入路径 CPU），fetch 仍可 sendfile 已存储字节，别混为一谈。

**Q4：Kafka 快是因为「内存队列」吗？**

期望答案：不是。官方设计文档原话「所有数据立即写入文件系统持久日志，只是不一定 flush 到磁盘」。快 = 顺序磁盘写 + 页缓存（读命中内存）+ sendfile + 批量压缩 + 分区并行。数据从不攒在 JVM 堆里等刷盘；「像内存一样快」是因为读的大多是刚写进页缓存的热数据。

**Q5：不逐条 fsync，Kafka 凭什么说可靠？**

期望答案：持久性单位是「ISR 全副本写入日志」而非「单机落盘」。`acks=all` + `min.insync.replicas>=2` + 3 副本，单机掉电丢未刷脏页但其他副本还在；官方明说逐条 fsync 会慢两到三个数量级，且保证前提是至少一个 in-sync 副本存活。追问「全部副本同时掉电呢」→ 承认会丢，这是语义边界，可用跨 AZ 部署或调 flush 参数换。

**Q6：为什么索引用 mmap，数据文件不用？**

期望答案：索引小、随机二分访问、有原地写，mmap 省系统调用；数据文件大、纯追加、批量顺序读，sendfile 让数据不进用户态，mmap 大文件反而有缺页阻塞与 TLB/unmap 代价，且 `MappedByteBuffer` 无法直接 `transferTo`。加分项：`AbstractIndex` 的 warm section 优化（二分查找缓存不友好，热区 8192 字节）。

**Q7：broker 到底解不解压消息？**

期望答案：校验要解压（条数/CRC/offset），但压缩编码一致时走 in-place 路径：`skipKeyValueIterator` 跳过 key/value，只改批头（lastOffset、leaderEpoch），压缩载荷原样落盘；编码不一致才解压重建+重压缩。默认 `compression.type=producer` 不触发重压缩。

**Q8：4.0 把 linger.ms 默认从 0 改成 5，意味着什么？**

期望答案：官方判断更大 batch 的效率收益通常让端到端延迟不升反降；低负载下首条消息最多多等 5ms，高负载下 batch 提前攒满立即发送。对延迟极敏感的场景可显式调回 0，但要接受请求数上升。

**Q9：Kafka 和 RocketMQ 的存储/零拷贝取舍怎么选？**

期望答案：Kafka 分区分文件，单分区读写都顺序，分区过多写侧退化，读侧 sendfile；RocketMQ 混合 CommitLog 写侧永远顺序、topic 数不敏感，但消费读经 ConsumeQueue 二次定位、经典实现 mmap+write 多一次 CPU 拷贝。topic/队列数量级大、单 topic 流量不均时 RocketMQ 布局占优；分区数可控、追求极致读吞吐时 Kafka 占优。（注明 RocketMQ 细节未逐行核实源码。）

**Q10：SSD 时代这些优化过时了吗？**

期望答案：没有。顺序写优势缩小但仍在（预读、写放大）；页缓存与零拷贝和介质无关；批量压缩省的是网络与请求开销。变化的是瓶颈位置：NVMe + 25GbE 下网络与 CPU 更容易先到上限，分区并行与压缩的权重反而上升。不给具体倍数，避免编造数字。

---

## 9. 参考资料

官方文档与权威基准（本文引文与数字的出处）：

- Kafka 官方设计文档（Design → Persistence / Efficiency / Replication）：https://kafka.apache.org/41/design/design/ （旧锚点 https://kafka.apache.org/documentation/#design 会重定向到此）。600MB/s vs 100KB/s、页缓存四理由、sendfile 四步、fsync 两到三个数量级、端到端压缩、SSL 不用 sendfile 均引自这里。
- LinkedIn 基准（Jay Kreps, 2014）：*Benchmarking Apache Kafka: 2 Million Writes Per Second (On Three Cheap Machines)*，https://engineering.linkedin.com/kafka/benchmarking-apache-kafka-2-million-writes-second-three-cheap-machines 。第 6 章全部吞吐数字出处。
- IBM developerWorks：*Efficient data transfer through zero copy*（现名 "Java ZeroCopy I/O optimization for high throughput networking"），https://developer.ibm.com/articles/j-zerocopy/ 。四次/三次/两次拷贝与上下文切换计数出处。
- KIP-724: *Drop support for message formats v0 and v1*，https://cwiki.apache.org/confluence/display/KAFKA/KIP-724%3A+Drop+support+for+message+formats+v0+and+v1 。4.0 移除下转换的依据。

源码锚点（apache/kafka GitHub `4.0` 分支，本次逐一核实）：

| 锚点 | 文件路径 |
| --- | --- |
| `FileRecords#writeTo` / `#append` | `clients/src/main/java/org/apache/kafka/common/record/FileRecords.java`（clients 模块，3.x/4.x 路径一致） |
| `PlaintextTransportLayer#transferFrom` | `clients/src/main/java/org/apache/kafka/common/network/PlaintextTransportLayer.java` |
| `SslTransportLayer#transferFrom` / `#write` | `clients/src/main/java/org/apache/kafka/common/network/SslTransportLayer.java` |
| `AbstractIndex#createMappedBuffer` / `#warmEntries` | `storage/src/main/java/org/apache/kafka/storage/internals/log/AbstractIndex.java` |
| `LogSegment#read` / `#append` | `storage/src/main/java/org/apache/kafka/storage/internals/log/LogSegment.java` |
| `UnifiedLog#appendAsLeader` / `#append` / `#flush` / `#read` | `core/src/main/scala/kafka/log/UnifiedLog.scala` |
| `LocalLog#read`（floorSegment 定位，无 magic 转换） | `storage/src/main/java/org/apache/kafka/storage/internals/log/LocalLog.java` |
| `LogValidator#validateMessagesAndAssignOffsetsCompressed` | `storage/src/main/java/org/apache/kafka/storage/internals/log/LogValidator.java` |
| `LogConfig`（compression.type=producer、segment.bytes=1GiB） | `storage/src/main/java/org/apache/kafka/storage/internals/log/LogConfig.java` |
| `ServerLogConfigs`（flush 默认 Long.MAX_VALUE、index.interval=4096） | `server-common/src/main/java/org/apache/kafka/server/config/ServerLogConfigs.java` |
| `DefaultRecordBatch`（61 字节批头、压缩位） | `clients/src/main/java/org/apache/kafka/common/record/DefaultRecordBatch.java` |
| `DefaultRecord#writeTo`（varint/delta） | `clients/src/main/java/org/apache/kafka/common/record/DefaultRecord.java` |
| `CompressionType`（编码 id 与默认级别） | `clients/src/main/java/org/apache/kafka/common/record/CompressionType.java` |
| `RecordAccumulator#append` / `#batchReady` / `#drain` | `clients/src/main/java/org/apache/kafka/clients/producer/internals/RecordAccumulator.java` |
| `ProducerConfig`（batch.size=16384、linger.ms=5） | `clients/src/main/java/org/apache/kafka/clients/producer/ProducerConfig.java` |
| `KafkaApis#handleFetchRequest` | `core/src/main/scala/kafka/server/KafkaApis.scala` |
| `ReplicaManager#fetchMessages` / `#readFromLog` | `core/src/main/scala/kafka/server/ReplicaManager.scala` |

未核实项声明：RocketMQ 对比（4.5）基于公开设计文档与社区通行描述，未逐行核实其源码；SSD 顺序/随机差距只作定性描述，未引用具体数字；「堆给几个 GB」为社区经验而非官方数字。

---

## 附：一页速记

1. **五大支柱**：顺序写（拆寻道）、页缓存（拆 GC/双重缓存）、sendfile（拆 CPU 拷贝）、批量压缩（拆网络/请求开销）、分区并行（拆单机上限）。
2. **不是内存队列**：每条消息立即写文件（页缓存），默认不逐条 fsync；「像内存快」是因为 tail read 命中页缓存。
3. **顺序写数量级**：官方机械盘基准 600MB/s vs 100KB/s（6000 倍）；分区过多会退化为随机。
4. **页缓存四理由**：对象开销翻倍、GC 恶化、双重缓存、重启仍热；32GB 机器 28~30GB 无 GC 缓存。
5. **持久性靠副本**：committed = ISR 全写入；acks=all + min.insync.replicas>=2；逐条 fsync 慢两到三个数量级。
6. **零拷贝计数**：传统 4 拷贝 4 切换 → sendfile 3 拷贝（1 CPU）2 切换 → DMA gather 2 DMA 拷贝 0 CPU；「零」指 CPU 数据拷贝。
7. **源码链**：`KafkaApis#handleFetchRequest` → `ReplicaManager#fetchMessages` → `UnifiedLog#read` → `LocalLog#read` → `LogSegment#read`（slice 视图）→ `FileRecords#writeTo` → `PlaintextTransportLayer#transferFrom` → `FileChannel#transferTo`。
8. **mmap 管索引，sendfile 管数据**：索引小、随机、可写；数据大、追加、顺序；warm section 防二分缺页。
9. **零拷贝失效**：SSL（用户态加密，已核实）、远程存储读；下转换 4.0 已移除；重压缩破坏的是端到端压缩而非 fetch sendfile。
10. **端到端压缩**：producer 整批压缩 → broker 校验（压缩一致则只改批头）原样存储 → sendfile → consumer 解压；默认 compression.type=producer。
11. **4.0 新默认**：linger.ms=5（原 0）；batch.size=16384；flush 默认 Long.MAX_VALUE。
12. **排查口诀**：变慢先核对——冷读？SSL？分区过多？重压缩？跨 AZ？逐条 fsync？

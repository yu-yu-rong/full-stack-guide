# RocketMQ 存储引擎：CommitLog、ConsumeQueue 与 PageCache

> 一句话概括：RocketMQ 用「所有 Topic 共用一份 1GB 定长、顺序追加的 CommitLog」换磁盘顺序写，
> 再用「每个 Topic-Queue 一份 20 字节定长条目的 ConsumeQueue」把物理日志切成消费视角的逻辑队列；
> 理解这两层为什么分离、异步分发在哪里会落后、mmap 与 PageCache 的边界在哪，就理解了 RocketMQ 存储层的全部取舍。

预计阅读时间：大约 80 分钟

所属主题：[RocketMQ 常见面试题总结](summary.md)

**版本基线**：Apache RocketMQ 5.5.x（当前最新 5.5.1）。源码锚点统一写成 `类名#方法名`，对照 tag `rocketmq-all-5.5.1`（5.5.x 线，`develop` 分支）核实；4.x 有实质差异处单独标注。默认值来自 `MessageStoreConfig` 字段声明与 `DefaultMessageStore` 常量，经验值会写明「经验值/待核实」。

5.x 相对 4.x 的存储层变化（4.x 列以 4.9.x 为准）：

| 变化点 | 4.x | 5.5.x |
| --- | --- | --- |
| 写消息的锁 | 4.x 常见默认 `PutMessageSpinLock`（`useReentrantLockWhenPutMessage` 默认 `false`，以 4.9.x 为准） | 默认 `PutMessageReentrantLock`（开关默认 `true`），可选 `AdaptiveBackOffSpinLockImpl` |
| offset 分配与编码 | 在 `putMessageLock` 内分配 queueOffset 并序列化 | `DefaultMessageStore#assignOffset` 在 `TopicQueueLock` 内完成，`MessageExtEncoder#encode` 提到 `putMessageLock` 之外 |
| 主从切换 | 主从 + 可选 DLedger | Controller 模式 + `AutoSwitchHAService` + SyncStateSet（`ackNums=ALL_ACK_IN_SYNC_STATE_SET`） |
| 磁盘水位 | 系统属性 `0.90/0.85` | 配置字段 `diskSpaceWarningLevelRatio=90`、`diskSpaceCleanForciblyRatio=85` |

---

## 0. 阅读路线与目录

| 读者 | 建议阅读 | 关注点 |
| --- | --- | --- |
| 初级 / 刚接触 RocketMQ | 第 1 章、2.1~2.2、3.1~3.3、8.1~8.2、附：一页速记 | 消息存在哪、CQ 是什么、消费怎么定位 |
| 中级 / 日常开发 | 第 1~4 章、5.1~5.4、6.1~6.3、8.3 | 写读全链路、20 字节条目、刷盘默认值 |
| 高级 / 面试深挖 | 2.3~2.5、5.3~5.5、6.4、7.2~7.5、第 9、10 章 | 锁与临界区、PageCache 争用、四种可靠性组合、排查 |
| 资深 / 架构选型 | 2.6、3.6、5.4、7.4、9.5、10.3 | 与 Kafka 的取舍、删除粒度、容量规划 |

目录：

1. 存储模型总览：一份 CommitLog + 多份 ConsumeQueue
2. CommitLog：全局顺序追加的物理日志
3. ConsumeQueue：20 字节一条的逻辑队列
4. IndexFile：按 key 的倒排索引
5. PageCache 与 mmap：读写都走映射区
6. 刷盘策略：同步、异步与「刷了也可能丢」
7. 主从复制：同步、异步与四种组合
8. 消息读取：从 (topic, queueId, offset) 到一条消息
9. 文件清理与磁盘水位
10. 边界与排查
11. 高频追问集
12. 参考资料
- 附：一页速记

---

## 1. 存储模型总览：一份 CommitLog + 多份 ConsumeQueue

### 1.1 结论

Broker 存储层是「一份真数据（CommitLog）+ 两套派生索引（ConsumeQueue / IndexFile）」：

- **CommitLog**：每个 Broker 一份，所有 Topic、所有 Queue 的消息按到达顺序追加进同一组 1GB 定长文件；
- **ConsumeQueue**：每个 `topic + queueId` 一个目录，定长 20 字节条目指向 CommitLog 物理位置，是消费视角的稠密索引；
- **IndexFile**：按消息 key 建立的倒排索引，只服务「按 key 查消息」，不参与正常消费。

**写路径只碰 CommitLog，读路径先 CQ 再 CommitLog**。这条分离是骨架：写端享受单文件顺序追加，读端享受按 Topic 逻辑隔离与定长 O(1) 定位。

### 1.2 数据目录结构

`storePathRootDir` 默认 `${user.home}/store`，生产环境通常指向独立数据盘：

```text
${storePathRootDir}/
├── commitlog/
│   ├── 00000000000000000000        # 1GB 定长，文件名 = 首条消息物理偏移
│   ├── 00000000001073741824        # 下一个 1GB
│   └── ...
├── consumequeue/TopicTest/0/
│   ├── 00000000000000000000        # 6MB，文件名 = 首条条目的逻辑 offset
│   └── 00000000000300000000        # 从 offset 30 万开始
├── index/00000000000000000000      # 约 420MB，文件名 = 起始物理偏移
├── config/                         # topics.json / consumerOffset.json / subscriptionGroup.json / delayOffset.json
├── checkpoint                      # 刷盘点：commitlog/CQ/index 时间戳 + confirm offset
├── abort                           # 存在 = 上次未正常退出，启动要走恢复
└── lock                            # 进程独占文件锁，防止两个 Broker 共用目录
```

`abort` 与 `lock` 最易被忽略：前者决定启动时是否信任 CommitLog 尾部；后者用 `FileLock` 保证同目录只被一个进程打开（`DefaultMessageStore#start` 中 `tryLock`，失败抛 `Lock failed,MQ already started`）。

### 1.3 一份物理日志，多份逻辑视图

```mermaid
flowchart LR
    P["Producer"] -->|"append"| CL[("commitlog/000...0<br/>1GB 定长，全局顺序追加")]
    CL -.->|"ReputMessageService 异步分发"| CQ1["consumequeue/TopicA/0<br/>20B/条"]
    CL -.-> CQ2["consumequeue/TopicA/1"]
    CL -.-> CQ3["consumequeue/TopicB/0"]
    CL -.-> IDX["index/000...0<br/>按 key 倒排"]
    CQ1 --> C1["Consumer Group A"]
    CQ2 --> C1
    CQ3 --> C2["Consumer Group B"]
    CQ1 -.->|"物理偏移"| CL
    CQ3 -.->|"物理偏移"| CL
```

「多份」的准确含义：**一条消息在 CQ 里只有一条 20 字节条目**（它只属于一个 topic 的一个 queue），不存在「每个订阅者各存一份索引」。文件数量多是 Topic × Queue 维度的，订阅关系只在消费端维护。因此索引开销是确定的 **20 字节/条**：1KB 消息占 2%，100B 消息占 20%——小消息场景 CQ 磁盘占用不可忽略。

### 1.4 各文件职责

| 文件/目录 | 内容 | 写入者 | 丢失后果 |
| --- | --- | --- | --- |
| `commitlog/*` | 完整消息（头 + 体 + 属性） | 发送线程 | 真丢数据 |
| `consumequeue/**` | 20B 条目：物理偏移 + 大小 + tag hash | Reput 分发线程 | 派生数据，可由 CommitLog 重建 |
| `index/*` | key hash → 物理偏移链表 | Reput 分发线程 | 派生数据，可重建，只影响按 key 查 |
| `checkpoint` | 刷盘进度与可确认偏移 | 定时任务（每秒） | 影响恢复起点，不影响正确性 |
| `abort` | 异常退出标记 | 启动/关闭 | 误判会跳过恢复 |

一句话记法：CommitLog 是真相，CQ/Index 是索引，checkpoint 是书签，abort 是「上次有没有正常合上书」。

### 1.5 与 Kafka 存储模型的本质差异

| 维度 | RocketMQ | Kafka |
| --- | --- | --- |
| 物理布局 | 全局一份 CommitLog，Topic 混写 | 每个 partition 独立目录 |
| 索引形态 | CQ **稠密**（每条 20B） | 稀疏索引（约 4KB 一条，8B） |
| 定位一条消息 | 读 CQ 拿偏移 → 再读 CommitLog | 段内二分索引 → 顺序扫 ≤4KB |
| 消费读 IO | mmap 切片 → socket（通常一次 CPU 拷贝） | `sendfile`，页缓存直达网卡 |
| 删除粒度 | 整个 CommitLog 文件，跨 Topic 混合删除 | 整个 segment，按 partition 删除 |
| 多 Topic 成本 | 写路径与 Topic 数基本无关 | 分区/段文件数随 Topic 线性增长 |

Kafka 的布局与稀疏索引见 [Kafka 日志存储与稀疏索引](../kafka/log-storage-and-index.md)。**不要照搬 Kafka 结论**：RocketMQ 是「写放大换读灵活」，Kafka 是「写零放大换分区隔离」，两条相反的路。

### 1.6 边界与追问

代价集中在四处：每条消息至少写两次（CommitLog + CQ，带 key 再写 Index）；消费要读两个位置；删除以整文件为单位、无法按 Topic 保留；单 Broker 只有一个追加点，写吞吐不可水平拆。追问「为什么不做成每 Topic 一个 CommitLog」→ 见 2.5，落点是「多文件写头 = 随机写 + PageCache 抖动 + 锁粒度」。

---

## 2. CommitLog：全局顺序追加的物理日志

### 2.1 结论

CommitLog 是一组 **1GB 定长**的顺序追加文件，文件名是起始物理偏移（20 位补零）。所有消息不论 Topic、Queue，都追加到当前文件 `wrotePosition` 之后，写满滚动。默认 `mappedFileSizeCommitLog = 1024 * 1024 * 1024`（注释原文 `CommitLog file size,default is 1G`）。

### 2.2 文件内消息格式

一条消息是自描述的变长记录：定长头 + body + topic + properties。字段顺序与宽度以 `CommitLog#checkMessageAndReturnSize` 的读取顺序为准：

| # | 字段 | 宽度 | 说明 |
| --- | --- | --- | --- |
| 1 | TOTALSIZE | 4B | 整条记录长度 |
| 2 | MAGICCODE | 4B | `MESSAGE_MAGIC_CODE=-626843481`；文件尾填充 `BLANK_MAGIC_CODE=-875286124` |
| 3 | BODYCRC | 4B | body 的 CRC32 |
| 4 | QUEUEID | 4B | 所属 queueId |
| 5 | FLAG | 4B | 业务标志位 |
| 6 | QUEUEOFFSET | 8B | 该 queue 内的逻辑 offset，消费位点就是它 |
| 7 | PHYSICALOFFSET | 8B | CommitLog 全局物理偏移，CQ 存的就是它 |
| 8 | SYSFLAG | 4B | 事务/压缩/IPv6 等标志 |
| 9 | BORNTIMESTAMP | 8B | 生产端时间戳 |
| 10 | BORNHOST | 8B（IPv6 20B） | 生产端 IP(4) + 端口(4) |
| 11 | STORETIMESTAMP | 8B | Broker 落盘时间戳，延迟消息与按时间查询依赖它 |
| 12 | STOREHOSTADDRESS | 8B（IPv6 20B） | Broker IP(4) + 端口(4) |
| 13 | RECONSUMETIMES | 4B | 重试次数 |
| 14 | PreparedTransactionOffset | 8B | 事务半消息指向的物理偏移，非事务为 0 |
| 15 | BODY | 4B 长度 + N | 消息体 |
| 16 | TOPIC | 1B/2B 长度 + N | v1 为 1 字节；v2 为 2 字节，topic 超 127 字节自动升级 |
| 17 | PROPERTIES | 2B 长度 + N | `k1\001v1\002k2\001v2` 属性串 |

固定头 84B + body 长度 4B，再加 topic/properties 两个长度字段，**空消息也有 90B 左右开销**。两个易传错的点：面试题常写的 `BORNTIMEHOST/BORNPORT/STOREPORT/REMSGINFO` 不是独立头字段——host 是 IP+端口打包成 8B（IPv6 20B，由 `SYSFLAG` 的 `BORNHOST_V6_FLAG`/`STOREHOSTADDRESS_V6_FLAG` 区分）；重试消息的原始 topic/queue 记在 properties（`REAL_TOPIC`、`REAL_QID`、`RETRY_TOPIC`），头里没有 `REMSGINFO`。

前 5 个 int 与 body 由 `MessageExtEncoder#encode` 在锁外序列化，三个字段在锁内回填：

```java
// CommitLog.DefaultAppendMessageCallback#doAppend（节选，5.x）
int pos = 4 + 4 + 4 + 4 + 4;                                        // TOTALSIZE..FLAG
preEncodeBuffer.putLong(pos, queueOffset);                           // QUEUEOFFSET
pos += 8;
preEncodeBuffer.putLong(pos, fileFromOffset + byteBuffer.position()); // PHYSICALOFFSET
pos += 8;
int ipLen = (msgInner.getSysFlag() & MessageSysFlag.BORNHOST_V6_FLAG) == 0 ? 4 + 4 : 16 + 4;
pos += 4 + 8 + ipLen;                                                // SYSFLAG + BORNTIMESTAMP + BORNHOST
preEncodeBuffer.putLong(pos, msgInner.getStoreTimestamp());           // STORETIMESTAMP
```

「先编码、后回填」是 5.x 缩短临界区的关键：序列化几百 KB 的消息可能耗时几十微秒，放在全局锁里会直接限制吞吐。

### 2.3 写路径与锁

```mermaid
flowchart TD
    A["SendMessage → SendMessageProcessor"] --> B["DefaultMessageStore#asyncPutMessage<br/>执行 PutMessageHook 链"]
    B --> C["CommitLog#asyncPutMessage"]
    C --> D["topicQueueLock.lock(topic@queueId)"]
    D --> E["DefaultMessageStore#assignOffset<br/>分配 queueOffset"]
    E --> F["MessageExtEncoder#encode（锁外）"]
    F --> G["putMessageLock.lock()"]
    G --> H["MappedFile#appendMessage<br/>doAppend 回填三个字段"]
    H --> I{"当前文件剩余空间够吗"}
    I -->|"不够"| J["写 BLANK_MAGIC_CODE 填充尾部<br/>返回 END_OF_FILE，换文件重试"]
    J --> H
    I -->|"够"| K["wrotePosition 前进，释放 putMessageLock"]
    K --> L["increaseOffset 推进 CQ 队列 offset 计数"]
    L --> M["handleDiskFlushAndHA：刷盘 + 主从等待"]
```

```java
// CommitLog#asyncPutMessage（节选，5.x）
msg.setStoreTimestamp(System.currentTimeMillis());
msg.setBodyCRC(UtilAll.crc32(msg.getBody()));
topicQueueLock.lock(topicQueueKey);
try {
    defaultMessageStore.assignOffset(msg);                                   // ① 分配 queueOffset
    PutMessageResult encodeResult = putMessageThreadLocal.getEncoder().encode(msg); // ② 锁外编码
    ...
    putMessageLock.lock();                                                   // ③ 全局 append 锁
    try {
        result = mappedFile.appendMessage(msg, this.appendMessageCallback, putMessageContext);
    } finally { putMessageLock.unlock(); }
} finally { topicQueueLock.unlock(topicQueueKey); }
this.defaultMessageStore.increaseOffset(msg, getMessageNum(msg));            // ④ 锁外推进 CQ 队列 offset 计数
return handleDiskFlushAndHA(putMessageResult, msg, needAckNums, needHandleHA);
```

- **`TopicQueueLock` 按 `topic@queueId` 分段加锁**：同一 queue 的 `queueOffset` 严格连续，不同 queue 互不阻塞。
- **`putMessageLock` 才是全局锁**：保护 `wrotePosition` 与文件滚动。4.x 的 queueOffset 也在这把锁里分配，5.x 拆出后锁内只剩 memcpy + 回填 8 字节，临界区大幅缩短。
- 锁实现可配：`useABSLock` → `AdaptiveBackOffSpinLockImpl`；`useReentrantLockWhenPutMessage`（5.x 默认 `true`）→ `PutMessageReentrantLock`；否则 `PutMessageSpinLock`。自旋适合极短临界区，但队列一长就白烧 CPU；ReentrantLock 在竞争激烈时让出 CPU，5.x 改默认值是「大消息/高并发下更稳」的选择。

### 2.4 文件写满与尾部填充

`DefaultMappedFile#appendMessagesInner` 只负责把回调结果写进映射区：`currentPos = WROTE_POSITION_UPDATER.get(this)`，把 `fileSize - currentPos` 作为最大可写空间交给 `doAppend`，成功后 `wrotePosition += result.getWroteBytes()`。空间不够放一条完整消息时，`doAppend` 写 **8 字节尾部填充**（`int maxBlank` + `int BLANK_MAGIC_CODE`）并返回 `END_OF_FILE`；`CommitLog#asyncPutMessage` 接住后取新文件重试。读取侧看到 `BLANK_MAGIC_CODE` 就 `rollNextFile` 跳过空白。

代价：1KB 消息平均浪费 512B 尾部空间（可忽略）；尾部空白只在「剩余空间放不下下一条」时产生，最多接近一条消息的大小（4MB 上限时就接近 4MB），这是大消息降低磁盘利用率的具体来源。

### 2.5 为什么所有 Topic 共用一个 CommitLog

| 理由 | 机制解释 |
| --- | --- |
| 顺序写最大化 | 单文件单写头，纯顺序追加；每 Topic 一个文件会让几百个写头同时推进，宏观退化为随机写 |
| PageCache 友好 | 顺序写让预读与回写合并生效；写散到多文件后脏页分散，回写效率下降 |
| 单锁即可保序 | 全局一个追加点，物理偏移天然单调，CQ 只需存一个 8B 偏移 |
| Topic 数与写路径解耦 | 新建 Topic 不改写路径，只多几个 CQ 目录；Kafka 的段文件数随 Topic 线性增长 |
| 复制简单 | 主从按物理偏移顺序复制，天然连续，不需要按 Topic 分别对齐 |

### 2.6 边界与代价

- **删除粒度被绑死**：文件里混着所有 Topic，只能整文件删，无法「Topic A 留 7 天、Topic B 留 30 天」；保留期是文件级的，冷 Topic 的消息也可能随文件被一起删掉。
- **损坏影响面大**：一个文件损坏影响其中所有 Topic，恢复要扫描截断，期间不可消费。
- **写吞吐有单点上限**：单 Broker 的 CommitLog 顺序写上限就是整机上限，不能按 Topic 并行。

追问「1GB 是不是太大？」→ 越大顺序写越连续、元数据开销越小，但单文件恢复越久、删除越粗；1GB 是经验折中，不是常用调参项。追问「能不能并发写多个 CommitLog 文件？」→ 会破坏物理偏移单调与单写头顺序写，得不偿失；RocketMQ 用 `topicQueueLock` 做「按 queue 并行」。

---

## 3. ConsumeQueue：20 字节一条的逻辑队列

### 3.1 结论

每个 `topic + queueId` 一个 CQ 目录，目录下是一组定长文件：默认 30 万条 × 20B = **6,000,000 字节**。条目只有三样：**CommitLog 物理偏移(8B) + 消息大小(4B) + tag hash(8B)**。`mappedFileSizeConsumeQueue = 300000 * ConsumeQueue.CQ_STORE_UNIT_SIZE`。

```text
consumequeue/TopicTest/0/00000000000000000000
┌──────────────────┬────────────┬──────────────────┐
│ physicalOffset 8B│  size 4B   │  tagsCode 8B     │  ← 20B/条
├──────────────────┼────────────┼──────────────────┤
│ physicalOffset 8B│  size 4B   │  tagsCode 8B     │
└──────────────────┴────────────┴──────────────────┘
```

### 3.2 写入：`ConsumeQueue#putMessagePositionInfo`

```java
// ConsumeQueue#putMessagePositionInfo（节选，5.x）
final long expectLogicOffset = cqOffset * CQ_STORE_UNIT_SIZE;
MappedFile mappedFile = this.mappedFileQueue.getLastMappedFile(expectLogicOffset);
if (mappedFile.isFirstCreateInQueue() && cqOffset != 0 && mappedFile.getWrotePosition() == 0) {
    this.minLogicOffset = expectLogicOffset;
    this.fillPreBlank(mappedFile, expectLogicOffset);   // 前面补空条目，同步推进 flushed/committed Where
}
this.byteBufferIndex.putLong(offset);    // CommitLog 物理偏移
this.byteBufferIndex.putInt(size);       // 消息总长度
this.byteBufferIndex.putLong(tagsCode);  // tag hash，或 CQ Ext 地址
return mappedFile.appendMessage(this.byteBufferIndex.array());
```

- **`expectLogicOffset = cqOffset * 20` 直接算出文件内位置**，不需要任何查找结构，这是定长换来的 O(1)。
- **补空条目**：队列首个文件不是从 offset 0 开始（老文件被清理，或新文件从 30 万开始）时，把前面填成 `offset=0, size=Integer.MAX_VALUE, tagsCode=0` 的占位；读取时按「不存在」跳过。
- **写失败重试**：`putMessagePositionInfoWrapper` 重试 30 次、每次间隔 1 秒；仍失败则 `runningFlags.makeLogicsQueueError()`，这是「消息写了但消费不到」最典型的根因之一。

### 3.3 为什么定长 20 字节

| 收益 | 说明 |
| --- | --- |
| O(1) 定位 | 文件号 = `offset / 300000`，文件内位置 = `(offset % 300000) * 20`，零查找 |
| 顺序读友好 | 按 offset 递增读取就是顺序扫描映射区，预读与 PageCache 全部生效 |
| 条目极小 | 30 万条仅 6MB，一个 CQ 文件可整体常驻 PageCache；百万积压也只是几十 MB 索引 |
| 无锁并发 | 每个 queue 独立追加、独立读取，不同 queue 的消费者互不影响 |
| 崩溃可重建 | 纯派生数据，丢了可从 CommitLog 重放 |

### 3.4 构建是异步的：ReputMessageService

消息先写 CommitLog，**CQ 由独立线程事后分发构建**，不在发送链路上：

```mermaid
flowchart TD
    A["ReputMessageService#doReput<br/>从 reputFromOffset 开始"] --> B["CommitLog#getData"]
    B --> C["checkMessageAndReturnSize<br/>解析头 / 校验 CRC / 提取 tag 与 key"]
    C --> D{"解析成功且 size > 0"}
    D -->|"是"| E["doDispatch(DispatchRequest)"]
    E --> F["BuildConsumeQueue：普通/commit 写 CQ<br/>prepared/rollback 跳过"]
    E --> G["BuildIndex / BuildTransIndex<br/>key 倒排 + 事务索引"]
    F --> H["messageArrivingListener.arriving<br/>唤醒长轮询"]
    D -->|"size == 0（文件尾）"| I["reputFromOffset = rollNextFile"]
    D -->|"解析失败"| J["停在原位，记录错误"]
    H --> K["reputFromOffset += size"]
```

分发链在 `DefaultMessageStore` 构造时固定为 4 个（`BuildCompaction` 默认开启，`enableCompaction=true`）：

```java
// DefaultMessageStore 构造器（节选，5.5.1）
this.dispatcherList = new LinkedList<>();
this.dispatcherList.addLast(new CommitLogDispatcherBuildConsumeQueue());
this.dispatcherList.addLast(new CommitLogDispatcherBuildIndex());
this.dispatcherList.addLast(new CommitLogDispatcherBuildTransIndex());  // 5.x 事务索引
this.dispatcherList.addLast(new CommitLogDispatcherCompaction(...));    // enableCompaction 默认 true
```

三个要点：

1. **事务半消息不进 CQ**：`CommitLogDispatcherBuildConsumeQueue#dispatch` 只处理 `TRANSACTION_NOT_TYPE` 与 `TRANSACTION_COMMIT_TYPE`；`PREPARED`（半消息）与 `ROLLBACK` 直接跳过，所以半消息对消费者不可见，commit 后再转正分发。见[事务与顺序消息](transaction-and-ordered-messages.md)。
2. **分发默认单线程**：一个线程顺序解析 CommitLog 并写所有 CQ，保证全局顺序；5.x 的 `enableBuildConsumeQueueConcurrently`（默认 `false`）可启用 `ConcurrentReputMessageService` 按 queue 并行，代价是逻辑更复杂。
3. **CQ 落后不影响发送，只影响可见性**：发送返回 `PUT_OK` 只保证消息在 CommitLog；分发卡住时消费者看不到新消息，看 `dispatchBehindBytes` 比看发送成功率更有效。

### 3.5 主从与异常场景下的补建

| 场景 | CQ 如何补齐 |
| --- | --- |
| 正常主从 / Slave 首次全量同步 | Slave 复制 CommitLog，**自己跑 ReputMessageService** 构建本地 CQ，不复制 CQ 文件；首次同步时从最小物理偏移分发，CQ 逐步追平，追平前可读范围落后 |
| Broker 异常退出 | `abort` 存在 → 启动恢复；CQ 以 CommitLog 为真相源，从已覆盖的最大物理偏移之后重新分发 |
| CQ 损坏/误删 | 停 Broker 后删除 `consumequeue` 目录，由 CommitLog 全量重建；代价是扫描全部消息、期间不可消费（社区运维手段，非在线操作） |
| CQ 写失败 | 重试 30 次后 `makeLogicsQueueError()`，逻辑队列不可写，需人工介入 |

**关键结论**：CQ 是每个 Broker 本地各自构建的派生数据，不参与主从复制。所以「主从 CQ 大小不一致」是正常现象，不能拿来判断数据丢失。

### 3.6 边界与追问

- **分发是串行瓶颈，落后即消费延迟**：单线程解析 + 写 CQ，消息大、Topic/Queue 多时可能跟不上；CQ 落后不是丢消息，是「索引还没建好」。
- **tag hash 会碰撞**：CQ 只存 8B hash，订阅 `TagA` 可能收到 hash 相同的 `TagB`，客户端要按原始 tag 再过滤（见 8.2）。
- **CQ 也占磁盘**：20B/条，十亿条约 20GB，小消息场景要与 CommitLog 一起规划。

追问「CQ 为什么不做成稀疏索引」→ 消费要 O(1) 定位任意 offset；稀疏索引要「定位 + 扫描」，在十万级 TPS 的顺序消费下反而多一次扫描与边界处理。追问「CQ 能放内存吗」→ 不能，它是位点回溯与恢复依据；但它小，热数据实际就在 PageCache 里。

---

## 4. IndexFile：按 key 的倒排索引

### 4.1 结论

IndexFile 是**哈希槽 + 链表**的倒排索引，只服务「按 key 查消息」。每个文件 **5,000,000 个哈希槽、20,000,000 个索引条目**（`maxHashSlotNum=5000000`、`maxIndexNum=5000000*4`），大小约 **420MB**（40B 头 + 5M×4B 槽 + 20M×20B 条目）。它**不参与正常消费**。

### 4.2 文件布局

```text
┌───────────────┬──────────────────────────┬──────────────────────────────────────┐
│ Header 40B    │ Hash Slots 5,000,000×4B  │ Index Entries 20,000,000×20B         │
│ begin/endPhy  │ slot[i] → 条目下标        │ keyHash 4B + phyOffset 8B            │
│ begin/endTs   │                          │ + timeDiff 4B + nextIndex 4B         │
└───────────────┴──────────────────────────┴──────────────────────────────────────┘
```

每个条目 20 字节（`IndexFile` 的 `indexSize` 注释）：`keyHash(4) + phyOffset(8) + timeDiff(4) + nextIndexPos(4)`。`nextIndexPos` 指向同槽的**上一条**条目（头插法链表），槽里存最新条目下标。

### 4.3 写入：`IndexFile#putKey`

```java
// IndexFile#putKey（节选，5.x）
int keyHash = indexKeyHashMethod(key);          // Math.abs(key.hashCode())
int slotPos = keyHash % this.hashSlotNum;
int absSlotPos = IndexHeader.INDEX_HEADER_SIZE + slotPos * hashSlotSize;
int slotValue = this.mappedByteBuffer.getInt(absSlotPos);   // 旧链表头
if (slotValue <= invalidIndex || slotValue > this.indexHeader.getIndexCount()) {
    slotValue = invalidIndex;
}
long timeDiff = (storeTimestamp - this.indexHeader.getBeginTimestamp()) / 1000;
int absIndexPos = IndexHeader.INDEX_HEADER_SIZE + this.hashSlotNum * hashSlotSize
                + this.indexHeader.getIndexCount() * indexSize;
this.mappedByteBuffer.putInt(absIndexPos, keyHash);
this.mappedByteBuffer.putLong(absIndexPos + 4, phyOffset);
this.mappedByteBuffer.putInt(absIndexPos + 12, (int) timeDiff);
this.mappedByteBuffer.putInt(absIndexPos + 16, slotValue);   // 指向旧头
this.mappedByteBuffer.putInt(absSlotPos, this.indexHeader.getIndexCount()); // 槽指向新头
```

`timeDiff` 是相对文件头 `beginTimestamp` 的秒数，4 字节够存 68 年；查询时用 `beginTimestamp + timeDiff*1000` 还原，做时间范围过滤。

### 4.4 查询：`DefaultMessageStore#queryMessage` 的三条路径

| 查询方式 | 入口 | 实现 |
| --- | --- | --- |
| 按 key（+ 时间范围） | `queryMessage(topic, key, maxNum, begin, end)` | 定位 IndexFile → 槽 → 链表遍历 → 校验 keyHash 与时间 → 物理偏移 → 读 CommitLog |
| 按时间 | `getOffsetInQueueByTime(topic, queueId, timestamp)` | **在 CQ 上二分**：先按 CQ 文件首尾时间戳定位文件，再按 20B 条目二分，最后读 CommitLog 校验 storeTimestamp |
| 按 msgId | `selectOneMessageByOffset` / `decodeMessageId` | msgId 编码了 Broker 地址 + 物理偏移，直接定位 |

**按时间查询不走 IndexFile**——IndexFile 只索引 key。CQ 文件在内存里维护首末消息的 `startTimestamp/stopTimestamp`（`DefaultMappedFile` 字段注释明确说明），二分时先用它缩小到文件，再在文件内二分。

### 4.5 边界与追问

- **只索引带 key 的消息**：`IndexService#buildIndex` 只对 `keys` 非空或 `UNIQ_KEY` 存在的消息 `putKey`，无 key 消息查不到。
- **精确匹配、单文件滚动**：hash 碰撞时返回候选，调用方按 key 字符串过滤，不支持前缀/模糊；单文件 2000 万条后滚动，查询从新到旧遍历，越老越慢。
- **写放大**：一条消息带 3 个 key 就写 3 条索引；Index 损坏只影响按 key 查。

追问「5,000,000 槽是不是只能存 500 万条」→ 不是，槽是桶，条目上限 2000 万，装载因子 4；「500 万」是桶数，不是容量。追问「为什么不用 B+ 树」→ 精确匹配 + 时间过滤，哈希 O(1) 更合适，B+ 树的写放大与随机 IO 在这里没有收益。

---

## 5. PageCache 与 mmap：读写都走映射区

### 5.1 结论

CommitLog 与 IndexFile **用 `MappedByteBuffer`（mmap）读写**；ConsumeQueue 的读也走 mmap，但 5.5.x 起它的追加默认改走 `FileChannel`（`putConsumeQueueDataByFileChannel=true`），两者最终落到同一份 PageCache。写入是往映射区/页缓存写，由内核回写脏页；读取命中 PageCache 时不产生磁盘 IO。**没有 JVM 堆内的消息缓存**，所有缓存都是 OS 的 PageCache。

```java
// DefaultMappedFile#init（节选，5.x）
this.fileChannel = new RandomAccessFile(this.file, "rw").getChannel();
this.mappedByteBuffer = this.fileChannel.map(MapMode.READ_WRITE, 0, fileSize);
TOTAL_MAPPED_VIRTUAL_MEMORY.addAndGet(fileSize);
TOTAL_MAPPED_FILES.incrementAndGet();
```

### 5.2 写：mmap → PageCache → 刷盘

```mermaid
flowchart LR
    A["append 消息"] --> B["MappedByteBuffer<br/>（用户态映射区）"]
    B -->|"memcpy，无系统调用"| C["PageCache<br/>（内核页缓存，脏页）"]
    C -->|"OS 回写 / force()"| D["磁盘"]
    C -->|"读命中"| E["消费读：selectMappedBuffer<br/>返回映射区切片"]
    E --> F["网络层写 socket"]
```

- 写消息不经过 `write()`，直接 memcpy 到映射区，省掉一次用户态/内核态切换与拷贝。
- 数据落到 PageCache 即对同机读者可见，所以单机上「写完立刻能消费」成立；**但不代表已落盘**。
- 刷盘是 `MappedByteBuffer#force()`（底层 `fsync`/`msync`），由刷盘线程周期触发（第 6 章）。
- 若启用 `transientStorePool`（默认关闭），写入先到堆外 `writeBuffer`，再由 commit 线程用 `FileChannel#write` 搬到 PageCache——多一次拷贝，换「不直接弄脏 PageCache」，默认不开。

### 5.3 预映射与预热：`warmMappedFile` 与 `mlock`

```java
// DefaultMappedFile#warmMappedFile（节选，5.x）
ByteBuffer byteBuffer = this.mappedByteBuffer.slice();
for (long i = 0; i < this.fileSize; i += DefaultMappedFile.OS_PAGE_SIZE) {
    byteBuffer.put((int) i, (byte) 0);            // 每 4KB 触碰一页，触发缺页建立映射
}
this.mlock();                                     // mlock + madvise(MADV_WILLNEED)
```

- **逐页触碰**：mmap 只建立虚拟映射，物理页要等首次访问才分配；预热把 1GB 每一页写 0，提前触发缺页，避免首次写入时集中缺页的延迟尖刺。同步刷盘模式下预热过程中还会按 `pages` 分批 `force()`。
- **mlock**：通过 JNA 调 `LibC.mlock` 与 `madvise(MADV_WILLNEED)` 锁定物理内存，失败只打日志（`ret=-1`），不阻断启动。
- **代价**：预热 1GB 要遍历 26 万页，启动/滚动时有可观测的 CPU 与 IO；mlock 占不可换出内存，**1GB CommitLog + 多个 CQ 全锁会快速吃光内存**。取舍是「确定性 vs 容量」：锁定保证读延迟稳定，但锁过量会 OOM 或频繁回收，反而更慢。

### 5.4 读：为什么消费不用 sendfile

消费读也是 mmap：`DefaultMappedFile#selectMappedBuffer` 返回映射区切片，由网络层写出。

| 维度 | RocketMQ（mmap 读） | Kafka（sendfile） |
| --- | --- | --- |
| 数据路径 | PageCache → 映射区 → socket buffer → 网卡 | PageCache → 网卡（DMA gather） |
| CPU 拷贝 | 通常一次 | 零次 |
| 为什么这么选 | 要先读 CQ 定位、按物理偏移拼多段、按 tag 过滤，返回的是消息切片列表 | 按 offset 读一个连续大段，一次 `transferTo` 即可 |
| 代价 | 吞吐上限低于 sendfile | 需要文件连续，无法在传输中过滤/改写 |

**核心差异**：RocketMQ 的读取单位是「消息」，要跨文件、跨段拼接并做逻辑过滤；Kafka 的读取单位是「partition 的一段连续字节」。前者适合 mmap 随机切片，后者适合 sendfile 整段搬运。强行 sendfile 就得为每条消息发一次系统调用，反而更慢。

### 5.5 PageCache 被挤占与透明大页

- **消费 RT 从亚毫秒涨到毫秒~几十毫秒**：PageCache 被其他进程（ES、离线任务、同机 JVM 堆）挤占，冷读缺页 + 磁盘 IO，`iostat` 读 IOPS 上升。
- **写入 RT 抖动**：脏页比例过高，回写反压 mmap 写入，`putMessage` 长尾，`isOSPageCacheBusy` 变 true。
- **启动/滚动卡顿、毛刺变多**：新文件逐页预热 + 缺页集中；透明大页（THP）让回收粒度变大、`khugepaged` 抖动，CPU 升高。

THP 的争议：2MB 大页减少 TLB miss，但对「大量小文件 mmap + 随机切片」的负载，`khugepaged` 合并/拆分页会带来不可预测停顿。生产上常见做法是 `madvise` 模式或关闭 THP，并用 `mlock`/`MADV_WILLNEED` 控制热点。这不是 RocketMQ 独有，而是所有依赖 PageCache 的存储系统的共性问题。

### 5.6 边界与追问

- **mmap 不等于常驻内存，映射数量也有上限**：映射 1GB 只占虚拟地址空间，物理页按需分配；`vm.max_map_count` 默认约 6.5 万，CQ 文件多时要评估。
- **unmap 有成本**：删除/滚动时要 `UtilAll.cleanBuffer` 主动释放映射（反射调 `Cleaner`），否则等 GC，可能造成停顿与地址空间泄漏。
- **写入仍要串行**：mmap 只省拷贝与系统调用，`wrotePosition` 仍靠 `putMessageLock` 保护。

追问「mmap 与 sendfile 各自用在哪」→ mmap 用于需要随机访问/构建索引/多段拼接的读写（RocketMQ 三个文件、Kafka 索引）；sendfile 用于整段文件到 socket（Kafka 日志消费）。追问「PageCache 丢了会怎样」→ 进程崩溃不丢（内核缓存还在），机器断电丢未刷盘部分，这就是第 6、7 章的主题。

---

## 6. 刷盘策略：同步、异步与「刷了也可能丢」

### 6.1 结论

`flushDiskType` 只有 `ASYNC_FLUSH`（默认）与 `SYNC_FLUSH`。异步由后台线程按时间/页数批量 `force()`；同步由 `GroupCommitService` 把并发请求攒成一批，一次 `force()` 后统一唤醒——**同步刷盘不是每条一次 fsync，而是组提交**。

| 配置 | 默认值 | 含义 |
| --- | --- | --- |
| `flushDiskType` | `ASYNC_FLUSH` | 异步刷盘 |
| `flushIntervalCommitLog` | 500ms | 异步刷盘间隔（`flushCommitLogTimed=true` 按时间） |
| `flushCommitLogTimed` | `true` | false 时按写入页数触发 |
| `commitIntervalCommitLog` | 200ms | 仅 transientStorePool 开启时，堆外缓冲 → FileChannel 的间隔 |
| `flushIntervalConsumeQueue` | 1000ms | CQ 刷盘间隔 |
| `syncFlushTimeout` | 5000ms | 同步刷盘/同步复制等待上限 |

### 6.2 异步刷盘：`FlushRealTimeService`

循环线程每 `flushIntervalCommitLog` 毫秒（或累计脏页达阈值）调一次 `commitLog.flush()`，对每个 MappedFile 执行 `force()`；CQ 按 `flushIntervalConsumeQueue` 刷。优点是发送 RT 与 fsync 解耦、批量合并；代价是断电丢最近 500ms 未刷盘的消息。`force()` 本身同步阻塞，磁盘慢会拖长刷盘线程，但不直接阻塞发送。

### 6.3 同步刷盘：`GroupCommitService` 与 `GroupCommitRequest`

```mermaid
sequenceDiagram
    participant T as 发送线程（多个）
    participant GCS as GroupCommitService
    participant Disk as 磁盘
    T->>GCS: putRequest(GroupCommitRequest, nextOffset)
    GCS->>GCS: 唤醒、swap requests、批量取出
    GCS->>Disk: force()（一次刷多页）
    GCS->>T: wakeupCustomer 逐个（PUT_OK / FLUSH_DISK_TIMEOUT）
```

- 发送线程把含 `nextOffset`、`deadLine`、`ackNums` 的 `GroupCommitRequest` 入队后**阻塞等待**；刷盘线程取一批、`force()`、按「已刷位置 ≥ nextOffset」逐个唤醒。
- 等待上限是 `syncFlushTimeout`（5s），超时返回 `FLUSH_DISK_TIMEOUT`。**超时不等于没写成功**——消息可能已落盘，只是刷盘位置没推进，客户端重试会造成重复。
- 组提交把「N 条 N 次 fsync」变成「N 条 1 次 fsync」，这是同步刷盘还能有可观吞吐的原因。

### 6.4 为什么同步刷盘仍可能丢

`force()` 成功只代表数据交给存储设备，不等于落在盘片：

| 层次 | 丢失场景 |
| --- | --- |
| 磁盘写缓存 | 未开 write-through/FUA，`force()` 后数据仍在易失缓存，断电丢失；RAID 卡 BBWC 电池失效同理 |
| 文件系统/虚拟化 | 宿主机 page cache、云盘三副本异步落盘，`fsync` 语义被打折 |
| 主从组合 | 同步刷盘 + **异步复制**：主盘物理损坏（不是断电）时数据只在这块坏盘上 |
| 返回超时 | `FLUSH_DISK_TIMEOUT` 时可能已写也可能没有，客户端无法区分，重试导致重复 |

**结论**：同步刷盘解决「进程/OS 崩溃不丢」，解决不了「设备缓存 + 单盘故障」。真正不丢要靠 **同步刷盘 + 同步复制 + 多副本**，并接受延迟代价。这与 Kafka「不 fsync、靠副本」是同一问题的两种解法，只是默认值相反。

### 6.5 性能差异与边界

异步刷盘发送 RT 主要是 memcpy + 锁 + PageCache，通常百微秒级；同步刷盘多一次组提交 fsync，SSD 上通常亚毫秒~毫秒，机械盘或云盘抖动时可达数十毫秒，吞吐下降一个数量级是常见量级（具体倍数强依赖硬件）。**不要为了怕丢无脑开同步刷盘**：多数业务用「异步刷盘 + 同步复制」覆盖单机故障，同步刷盘主要防「整机断电且从库也没收到」的窗口。

追问「同步刷盘 + 异步复制主挂了会丢吗」→ 已刷盘的数据不因进程崩溃丢，但主盘损坏或刷盘前崩溃且从库未收到会丢。追问「异步刷盘 + 同步复制呢」→ 数据在从库 PageCache，主从同时断电仍丢；要双机断电不丢必须两端同步刷盘。

---

## 7. 主从复制：同步、异步与四种组合

### 7.1 结论

`brokerRole` 有 `ASYNC_MASTER`（默认）、`SYNC_MASTER`、`SLAVE`。Master 接受写入并把 CommitLog 推给 Slave；`SYNC_MASTER` 等 Slave 确认（按 `ackNums`）后才向 Producer 返回成功，`ASYNC_MASTER` 不等。**复制的是 CommitLog，不是 CQ**；CQ 由各 Broker 自己分发构建。

### 7.2 组件与数据流

| 组件 | 角色 | 职责 |
| --- | --- | --- |
| `HAService` | 共用 | 管理连接、角色切换、`putRequest` 入口 |
| `HAConnection` | Master 侧 | 每个 Slave 一个连接：读 Slave 上报 offset、推送 CommitLog |
| `HAClient` | Slave 侧 | 连接 Master、上报本地最大偏移、接收并 append |
| `GroupTransferService` | Master 侧 | 等待足够 Slave 确认到 nextOffset，唤醒发送线程；`push2SlaveMaxOffset` 是所有 Slave 已确认的最大偏移 |

```mermaid
sequenceDiagram
    participant P as Producer
    participant M as Master
    participant S as Slave
    P->>M: SendMessage
    M->>M: append 到 CommitLog（PageCache）
    M->>M: 提交 GroupCommitRequest(nextOffset, ackNums, deadline)
    M->>S: HAConnection 推送 CommitLog 字节
    S->>S: 写入本地 CommitLog（按自身 flushDiskType 刷盘）
    S-->>M: 上报 slaveMaxOffset
    M->>M: GroupTransferService 比较 ackOffset >= nextOffset
    M-->>P: PUT_OK / FLUSH_SLAVE_TIMEOUT
```

```java
// GroupTransferService#doWaitTransfer（节选，5.x）
for (CommitLog.GroupCommitRequest req : this.requestsRead) {
    boolean transferOK = false;
    long deadLine = req.getDeadLine();
    for (int i = 0; !transferOK && deadLine - System.nanoTime() > 0; i++) {
        if (i > 0) { this.notifyTransferObject.waitForRunning(1); }
        if (req.getAckNums() <= 1) {                 // 单 ack：看全局最大确认偏移
            transferOK = haService.getPush2SlaveMaxOffset().get() >= req.getNextOffset();
            continue;
        }
        int ackNums = 1;                             // 含 Master 自己，逐个连接数确认
        for (HAConnection conn : haService.getConnectionList()) {
            if (conn.getSlaveAckOffset() >= req.getNextOffset()) { ackNums++; }
            if (ackNums >= req.getAckNums()) { transferOK = true; break; }
        }
    }
    req.wakeupCustomer(transferOK ? PutMessageStatus.PUT_OK : PutMessageStatus.FLUSH_SLAVE_TIMEOUT);
}
```

三个要点：

1. **等待按 offset，不按条数**：`push2SlaveMaxOffset >= nextOffset` 说明这条消息之前的字节都到了 Slave。
2. **超时返回 `FLUSH_SLAVE_TIMEOUT`**，但消息可能随后到达，客户端重试会重复，需要业务幂等。
3. **5.x Controller 模式**下 `ackNums` 可为 `ALL_ACK_IN_SYNC_STATE_SET`，要求 SyncStateSet 内所有副本确认，比 4.x 的「任意 N 个 Slave」更严格。

### 7.3 同步复制的延迟从哪里来

网络往返（推送 → Slave 落 PageCache → 上报，至少一个 RTT，跨机房毫秒级）、Slave 刷盘（若也 `SYNC_FLUSH`）、Slave 反压（磁盘慢 → HA 读得慢 → `push2SlaveMaxOffset` 推进慢）、单 `HAConnection` 吞吐（大消息时网络与拷贝是瓶颈，受 `maxTransferBytesOnMessageInMemory=256KB` 等流控影响）、主从切换窗口（新主以 confirmOffset 为准，未确认尾部会被截断）。

### 7.4 四种组合的可靠性与吞吐

| 组合 | flushDiskType | brokerRole | 收到 OK 时数据在哪 | 进程崩溃 | 整机断电 | 主盘损坏 | 吞吐 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 同步刷盘 + 同步复制 | SYNC_FLUSH | SYNC_MASTER | 主盘 + 从 PageCache（从也同步刷盘则从盘） | 不丢 | 从也同步刷盘则不丢 | 不丢 | 最低 |
| 同步刷盘 + 异步复制 | SYNC_FLUSH | ASYNC_MASTER | 主盘 | 不丢 | 不丢 | **可能丢** | 中 |
| 异步刷盘 + 同步复制 | ASYNC_FLUSH | SYNC_MASTER | 主从 PageCache | 不丢 | **可能丢** | 不丢 | 较高 |
| 全异步（默认） | ASYNC_FLUSH | ASYNC_MASTER | 主 PageCache | 不丢 | **可能丢** | **可能丢** | 最高 |

**读表方法**：先问故障模型——进程崩溃、整机断电、单盘损坏是三件事。同步刷盘防前两者，同步复制防第三者，两者都开才「都不丢」。两个误区：**同步复制不等于从库已落盘**（确认的是数据到了从库）；**异步复制不等于从库没数据**（只是不等确认，故障瞬间才有窗口）。

### 7.5 主从切换与 DLedger / Controller

4.x 靠配置指定角色，切换多靠人工或外部组件；`enableDLegerCommitLog` 可启用 DLedger（Raft 自动选主），但运维复杂。5.x 主推 **Controller 模式**（`enableControllerMode`）：Controller 管理角色与 SyncStateSet，`AutoSwitchHAService` 负责切换与 epoch 校验；DLedger 配置仍保留，新部署一般不选。切换的核心难点不是「选谁当主」，而是「新主是否包含所有已确认消息」，靠 SyncStateSet + confirmOffset + epoch 截断保证。细节见[可靠性与选型](reliability-operations-and-selection.md)。

### 7.6 边界与追问

- **同步复制把可用性绑在从库上，且与业务抢带宽**：从库挂或网络分区，`SYNC_MASTER` 的发送会等超时，吞吐骤降，要有「降级为异步」预案；跨机房还要评估专线带宽与大消息放大。
- **Slave 只读且可能落后**：Slave 的 CQ 本地构建，可能落后；消费从 Slave 读时 offset 越界**不纠正**（`nextOffsetCorrection` 对 `SLAVE` 保留原 offset），避免跳过尚未分发到的消息，代价是可能重复拉取。
- **切换会截断未确认尾部**：客户端可能已收到成功但消息消失——这正是「同步复制超时返回失败」比「返回成功再丢」更安全的原因。

追问「主从同步复制为什么还有延迟」→ 按 offset 等待 + RTT + 从库刷盘 + 反压。追问「Slave 能对外消费吗」→ 可以（`slaveReadEnable`），但要接受 CQ 落后与重复拉取。

---

## 8. 消息读取：从 (topic, queueId, offset) 到一条消息

### 8.1 结论

消费读取是**两跳**：先按 `(topic, queueId, offset)` 读 CQ 的 20B 条目拿 `physicalOffset + size`，再按物理偏移从 CommitLog 读消息体；过程中用 CQ 的 tag hash 粗过滤，必要时读 properties 精确过滤。

```mermaid
sequenceDiagram
    participant C as Consumer
    participant B as Broker（PullMessageProcessor）
    participant CQ as ConsumeQueue
    participant CL as CommitLog
    C->>B: PullMessage(topic, queueId, offset, maxMsgNums)
    B->>CQ: iterateFrom(offset)
    CQ-->>B: 20B 条目（phyOffset, size, tagHash）
    B->>B: tagHash 过滤（+ CQ Ext bitmap）
    B->>CL: getMessage(phyOffset, size)
    CL-->>B: SelectMappedBufferResult（mmap 切片）
    B-->>C: 消息列表 + nextBeginOffset
```

```java
// DefaultMessageStore#getMessage（节选，5.x）
bufferConsumeQueue = consumeQueue.iterateFrom(nextBeginOffset, maxMsgNums);
CqUnit cqUnit = bufferConsumeQueue.next();
long offsetPy = cqUnit.getPos();
int sizePy = cqUnit.getSize();
if (messageFilter != null
    && !messageFilter.isMatchedByConsumeQueue(cqUnit.getValidTagsCodeAsLong(), cqUnit.getCqExtUnit())) {
    continue;                                          // tag/bitmap 不匹配，跳过
}
SelectMappedBufferResult selectResult = this.commitLog.getMessage(offsetPy, sizePy);
if (null == selectResult) {                            // CommitLog 文件已被删除
    status = GetMessageStatus.MESSAGE_WAS_REMOVING;
    nextPhyFileStartOffset = this.commitLog.rollNextFile(offsetPy);
    continue;
}
getResult.addMessage(selectResult, cqUnit.getQueueOffset(), cqUnit.getBatchNum());
```

边界状态很能说明「两跳」的脆弱点：

| 状态 | 触发 | 含义 |
| --- | --- | --- |
| `NO_MESSAGE_IN_QUEUE` | `maxOffset == 0` | 队列还没消息 |
| `OFFSET_TOO_SMALL` | `offset < minOffset` | 位点太旧，CQ 已删 |
| `OFFSET_OVERFLOW_ONE` | `offset == maxOffset` | 刚好读完，正常长轮询 |
| `OFFSET_OVERFLOW_BADLY` | `offset > maxOffset` | 位点越界（Slave 或重置位点） |
| `MESSAGE_WAS_REMOVING` | CommitLog 读不到 | CQ 还在但 CommitLog 已清理（删除顺序导致的短暂不一致） |
| `NO_MATCHED_MESSAGE` | tag 过滤后为空 | 有消息但都不匹配 |

### 8.2 Tag 过滤的两级

- **第一级（Broker，CQ）**：`tagsCode` 是 tag 字符串的 `hashCode`，订阅关系用 `SubscriptionData#codeSet`（hash 集合）比对，多 tag 是「或」。hash 相同即放行——**会误放行，不会漏**。
- **第二级（Broker，properties）**：配了 `filterBitMap`（SQL92）或需精确匹配时，读 CommitLog 的 properties 再做 `MessageFilter#isMatchedByCommitLog`。CQ Ext（48MB 文件）存 bitmap 与消息存储时间，此时 `tagsCode` 存的是 Ext 地址（负值）。
- **客户端**：即使 Broker 过滤过，客户端仍按 tag 字符串再校验一次，因为 hash 碰撞无法完全避免。

**边界**：tag 是「字符串哈希的近似匹配」，不是精确索引；碰撞时多一次网络传输，但不会处理错。高频误区是「tag 过滤在 Broker 完全精确」——不成立。

### 8.3 长轮询：PullRequest 挂起与唤醒

| 组件 | 职责 |
| --- | --- |
| `PullRequestHoldService` | 维护 `topic@queueId → ManyPullRequest` 挂起表，定期扫描超时 |
| `PullRequest` | 保存消费组、offset、订阅关系等上下文 |
| `NotifyMessageArrivingListener` | 分发线程每写完一条 CQ 条目就回调 `arriving(...)` |
| `BrokerConfig#longPollingEnable` | 是否启用长轮询（默认 true），关闭后退化短轮询 |

流程：`PullMessageProcessor` 读到 `OFFSET_OVERFLOW_ONE` → 长轮询开启则构造 `PullRequest` 放入挂起表，不写响应 → Reput 分发写完新 CQ 条目，`arriving(topic, queueId, queueOffset+1, tagsCode, ...)` → `notifyMessageArriving` 找到匹配请求（新 offset 大于请求 offset 且 tag 匹配）立即拉取并唤醒 → 超时由 `PullRequestHoldService#checkHoldRequest` 扫到，返回空结果，客户端重发。挂起时长取自请求头 `PullMessageRequestHeader#suspendTimeoutMillis`（客户端常量 `BROKER_SUSPEND_MAX_TIME_MILLIS`，15s），Broker 端没有对应的 `brokerSuspendMaxTimeMillis` 配置。

代价：每个挂起请求占一个连接与内存对象；百万消费者同时挂起时，扫描与连接数都是压力。细节见[消费者与重平衡](consumer-and-rebalance.md)。

### 8.4 边界与追问

- **两跳意味着两倍 PageCache 压力**：CQ 小容易常驻，CommitLog 大、积压深时容易冷。
- **跨文件读**：CQ 条目与 CommitLog 数据可能在不同文件，批量拉取按 `rollNextFile` 处理边界，`MESSAGE_WAS_REMOVING` 就是边界不一致的信号。
- **单次拉取有上限**：`maxTransferBytesOnMessageInMemory=256KB`、`maxTransferCountOnMessageInMemory=32` 限制内存中可传的批量，超出走磁盘读，避免占满 PageCache。
- **Slave 读会重复**：见 7.6。

追问「消费一条消息读几次磁盘」→ 最好 0 次（CQ 与 CommitLog 都命中 PageCache），最坏 2 次（各自缺页）。追问「为什么先读 CQ 再读 CommitLog」→ CommitLog 没有 queueOffset 索引，CQ 就是为这个映射而生。

---

## 9. 文件清理与磁盘水位

### 9.1 结论

清理**以整个文件为单位**，由 `CleanCommitLogService` 周期执行，触发有三类：到点（每天 04:00 检查 72 小时前的文件）、空间超限（85%/90% 水位）、手动触发。顺序是「先删 CommitLog，再按 CommitLog 最小偏移删 CQ」；Index 由 `IndexService#deleteExpiredFile` 按 CommitLog 的最小物理偏移删（文件名即起始物理偏移）。

### 9.2 删除条件与参数

| 参数 | 默认值 | 作用 |
| --- | --- | --- |
| `fileReservedTime` | 72（小时） | 文件保留时长 |
| `deleteWhen` | `"04"` | 每天几点执行删除检查 |
| `diskMaxUsedSpaceRatio` | 75（%） | 常规回收水位（getter 钳制 10~95） |
| `diskSpaceWarningLevelRatio` | 90（%） | 超过标记 `diskFull`，拒绝写入 |
| `diskSpaceCleanForciblyRatio` | 85（%） | 超过 `cleanImmediately`，忽略保留时间强制删 |
| `cleanFileForciblyEnable` | `true` | 是否允许强制清理 |
| `deleteFileBatchMax` | 10 | 单次最多删几个文件 |
| `deleteCommitLogFilesInterval` / `destroyMapedFileIntervalForcibly` | 100ms / 120s | 删除文件之间的间隔 / 有引用时延迟销毁映射的等待时间 |

`isSpaceToDelete` 的判定顺序（5.x）：逐个 CommitLog 盘算使用率取最小值 → `>90%` 标记不可写并 `cleanImmediately` → `>85%` 强制清理（不等 72 小时）→ 对 CQ 盘做同样判断 → 最后用 75% 做常规回收。多副本共盘（`replicasPerDiskPartition>1`）改用「逻辑占用 / 分区配额」，超过 `logicalDiskSpaceCleanForciblyThreshold`（0.8）强制清理。

### 9.3 删除粒度与顺序

链路很短：周期任务判定「到点 / 超水位 / 手动」→ `CommitLog#deleteExpiredFile` 按 `fileReservedTime` 删最老文件 → 得到新的最小物理偏移 `minOffsetPy` → `consumeQueueStore.deleteExpiredFile(minOffsetPy, maxOffsetPy)` 删对应 CQ 文件 → Index 按 `minOffsetPy` 删更老的索引文件。

- **为什么先删 CommitLog**：CQ 指向 CommitLog，先删 CQ 会让「有数据但索引没了」变成不可恢复的浪费。先删 CommitLog 后，CQ 里可能短暂存在指向已删文件的条目，读取返回 `MESSAGE_WAS_REMOVING` 并跳下一个文件，属于可容忍的不一致。
- **为什么整文件删**：消息变长、无法原地挖洞；整文件删只改元数据，不产生写放大。代价是「文件里还有一条未过期就不能删」。
- **删除不是立即 unlink**：先改名（`renameToDelete`），等正在读的请求释放引用，超过 `destroyMapedFileIntervalForcibly` 仍有引用才强制销毁并 unmap。Windows 上 mmap 文件无法改名/删除，这也是生产推荐 Linux 的原因之一。

### 9.4 磁盘写满的降级行为

| 水位 | 行为 |
| --- | --- |
| > 75% | 常规回收，按 72 小时保留删最老文件 |
| > 85% | `cleanImmediately`，强制删文件（可能删未到期数据） |
| > 90% | 标记 `diskFull`，不可写：新消息返回失败（`SERVICE_NOT_AVAILABLE`），**读仍可用** |
| 清理后仍不降 | 持续拒写；消费者可继续消费存量，最终无数据可读 |

**这是「宁可拒写，不可写坏」**：磁盘满时继续写会导致 CommitLog 尾部写一半、恢复困难，所以直接拒绝。代价是「突发流量 + 保留期过长」时业务看到发送失败，需要容量告警（建议 70% 预警、80% 干预）与保留期治理。

### 9.5 边界与追问

- **保留期是文件级的，强制清理会删未到期数据**：无法按 Topic 设置不同保留期，多业务混部只能取最长或分集群；85% 时 72 小时保留形同虚设，对「消费慢但不丢」的业务是隐性风险。
- **CQ 删除后位点失效**：旧 offset 得到 `OFFSET_TOO_SMALL`，按 `auto.offset.reset` 重置。
- **Index 不参与 CommitLog 删除**：可能短暂存在指向已删 CommitLog 的索引，查询返回空。

追问「85% 和 90% 分别发生什么」→ 85% 强制清理（忽略保留期），90% 拒写，读不受影响。追问「为什么粒度不能更细」→ 顺序写文件无法原地挖洞，细粒度删除会引入随机写与碎片，破坏顺序写根基。

---

## 10. 边界与排查

### 10.1 五类高频故障

| 现象 | 根因 | 验证手段 |
| --- | --- | --- |
| 发送成功但消费不到 | 分发落后、CQ 写失败、事务半消息未提交、tag 不匹配、位点越界 | `dispatchBehindBytes`、store.log 搜 `[BUG]consume queue`、对比 commitlog 与 CQ 的 maxOffset |
| 发送 RT 周期性抖动 | 同步刷盘 fsync 抖动、脏页回写反压、`putMessageLock` 排队、同步复制等 Slave | store.log 的 `CommitLog#putMessage cost` 警告、`isOSPageCacheBusy`、HA ack 延迟 |
| 消费 RT 高、吞吐上不去 | PageCache 未命中、CQ/CommitLog 跨文件、Slave 读重复拉取、单 queue 热 | `iostat` 读 IOPS、`du` 对比 CQ 与 CommitLog、lag 分布 |
| 磁盘涨得比预期快 | 小消息（CQ 20B/条占比高）、大消息尾部浪费、Index 420MB/文件、保留期过长 | `du -sh commitlog consumequeue index`、`putMessageAverageSize` |
| Broker 启动慢/恢复久 | `abort` 触发恢复扫描、mapped file 过多、CQ 重建、磁盘慢 | 启动日志 `recover` 段、`abort` 是否存在、`TOTAL_MAPPED_FILES` |

### 10.2 CommitLog 与 ConsumeQueue 不一致

最值得单独讲的一类：**消息已在 CommitLog，CQ 没有对应条目**。

- **正常窗口与异常落后**：分发异步，写入到 CQ 可见有毫秒级延迟，`dispatchBehindBytes` 短暂 > 0 正常；若被大消息、磁盘 IO、GC 拖住，`reputFromOffset` 长时间不前进，表现为「生产 TPS 正常、lag 一直涨、CQ 文件不涨」。
- **写入失败**：重试 30 次仍失败 → `makeLogicsQueueError()`，逻辑队列不可写；新消息可能仍写 CommitLog，但永远不会出现在 CQ，必须人工修复（重启/重建 CQ）。
- **事务/延迟消息**：半消息与 `SCHEDULE_TOPIC_XXXX` 本来就不在业务 CQ，属于设计行为，不是不一致。见[延迟、重试与过滤](delay-retry-and-filtering.md)。

排查三步：看 `dispatchBehindBytes` 是否持续增长；对比 CommitLog 最后文件 `wrotePosition` 与 CQ maxOffset 推算的物理偏移；store.log 搜 `consume queue can not write`、`[BUG]put commit log position info`、`dispatch`。

### 10.3 文件、内存与大消息

- **mapped file / 句柄过多**：Topic × Queue × 文件数，`vm.max_map_count` 默认约 6.5 万、每个 MappedFile 一个 `FileChannel`；减少 Topic/Queue、缩短保留期、监控 `TOTAL_MAPPED_FILES`、调 `ulimit -n`。
- **unmap 停顿**：`UtilAll.cleanBuffer` 反射释放，批量删除时集中发生；控制 `deleteFileBatchMax`、避开高峰。
- **PageCache 不足**：同机其他进程吃内存、容器 limit 太小；独立部署、给 PageCache 留足内存。
- **大消息放大**：`maxMessageSize=4MB`（仅 body），超过返回 `MESSAGE_ILLEGAL`；调大要同步评估超时与批量。

**大消息的连锁影响**：1GB 文件利用率下降（4MB 消息只放 256 条，尾部空白概率上升）、分发线程解析变慢、HA 单次传输变大导致 `FLUSH_SLAVE_TIMEOUT` 概率上升、PageCache 被冲刷导致消费抖动。消息体应控制在 KB 级，大对象放对象存储，消息只带引用。

### 10.4 排查命令与日志锚点

```bash
du -sh ${storePathRootDir}/commitlog ${storePathRootDir}/consumequeue ${storePathRootDir}/index
ls -l ${storePathRootDir}/consumequeue/TopicTest/0/     # 文件名即起始逻辑 offset
mqadmin brokerStatus -n 127.0.0.1:9876
mqadmin getBrokerRuntimeInfo -n 127.0.0.1:9876
grep -E "disk full|consume queue can not write|\[BUG\]|dispatch|flush" store.log | tail -100
```

最该记住的几句：`physic disk maybe full soon`（水位告警）、`[BUG]consume queue can not write`（CQ 写失败）、`transfer message to slave timeout`（同步复制超时）、`Lock failed,MQ already started`（目录被占用）。

---

## 11. 高频追问集

**Q1：为什么 CommitLog 不按 Topic 分文件？**
按 Topic 分会有几百个写头同时追加，磁盘从顺序写退化为随机写，PageCache 回写也被打散；共用一份让物理写入永远单点顺序，逻辑隔离交给 CQ。代价是无法按 Topic 设保留期、单文件损坏影响面大。

**Q2：ConsumeQueue 为什么定长 20 字节？**
8B 物理偏移 + 4B 大小 + 8B tag hash。定长让 `offset → 文件内位置` 是一次乘加（`(offset % 300000) * 20`），零查找、纯顺序读、条目极小（30 万条仅 6MB）；消费是严格递增的批量读，数组比树/哈希更贴合。

**Q3：mmap 与 sendfile 各自用在哪？**
mmap 用于需要随机访问、构建索引、多段拼接的读写（RocketMQ 的 CommitLog/CQ/Index，Kafka 的索引）；sendfile 用于「整段文件到 socket」（Kafka 日志）。RocketMQ 消费要先读 CQ 定位、按偏移拼多段、做 tag 过滤，返回消息切片列表，不适合一次 sendfile，所以 mmap + 一次 socket 拷贝。

**Q4：同步刷盘能保证不丢吗？**
不能绝对保证。`force()` 返回只代表数据交给设备，磁盘写缓存、RAID 卡缓存、虚拟化层都可能吞掉；同步刷盘 + 异步复制时主盘物理损坏仍丢。真正不丢 = 同步刷盘 + 同步复制（从库也刷盘）+ 多副本/跨机房。

**Q5：主从同步复制为什么还有延迟？**
等待按 offset：Master 推送 → Slave 写 PageCache → 上报 offset。延迟来自网络 RTT、Slave 刷盘、Slave 磁盘/PageCache 反压、单 HA 连接吞吐；跨机房 RTT 是主因。

**Q6：发送成功但消费不到，怎么排查？**
先看 `dispatchBehindBytes` 是否增长（分发落后），再看 CQ 是否写失败（`makeLogicsQueueError`），再确认是否事务半消息/延迟消息（本来不在业务 CQ），最后看 tag 订阅与位点是否越界。

**Q7：ConsumeQueue 丢了能恢复吗？**
能。CQ 是派生数据，以 CommitLog 为真相源重建：正常重启从已覆盖的最大物理偏移继续分发；CQ 目录损坏可停 Broker 删除后全量重建，代价是扫描全部 CommitLog、期间不可消费。主从各自构建 CQ，不复制 CQ 文件。

**Q8：IndexFile 只能存 500 万条吗？按时间怎么查？**
500 万是哈希槽数，条目上限 2000 万（`maxIndexNum=5,000,000*4`），单文件约 420MB。按时间查询不走 IndexFile，而是在 CQ 上二分（先用 CQ 文件首尾时间戳定位文件，再按 20B 条目二分），最后读 CommitLog 校验 storeTimestamp。

**Q9：异步刷盘 + 同步复制是什么语义？**
Producer 收到 OK 时，数据在主从两台机器的 PageCache，均未落盘；进程崩溃不丢（PageCache 还在），两台同时断电会丢。适合「跨机容灾优先、能接受断电丢尾部」的场景。

**Q10：为什么同步刷盘还要组提交？**
每条一次 fsync 会被磁盘同步延迟锁死；`GroupCommitService` 把一段时间内的请求攒批，一次 `force()` 刷多页，再按 offset 统一唤醒，把 N 次 fsync 合并成 1 次。超时返回 `FLUSH_DISK_TIMEOUT`，但消息可能已写入，重试会重复。

**Q11：PageCache 被挤占会有什么现象？**
消费从内存读退化为磁盘读，RT 从亚毫秒涨到毫秒~几十毫秒，`iostat` 读 IOPS 上升；写入侧脏页回写反压导致发送长尾；THP 的 `khugepaged` 还会带来毛刺。处理：独立部署、限制同机进程内存、必要时调 THP/mlock。

**Q12：RocketMQ 单机吞吐为什么通常低于 Kafka？**
写放大（每条写 CommitLog + CQ，带 key 再写 Index）、读放大（两跳 + 一次 socket 拷贝）、全局 append 锁、CQ 分发线程；Kafka 是「一次写 + 稀疏索引 + sendfile」。RocketMQ 用这些换 Topic 级隔离、原生延迟/事务消息、按 queue 的顺序保证。

**Q13：事务消息和延迟消息在存储层长什么样？**
事务半消息先写 CommitLog（`PreparedTransactionOffset` 指向它），但分发对 `TRANSACTION_PREPARED_TYPE` 跳过，所以不进业务 CQ；commit 后转正再分发。延迟消息投递到内部 topic `SCHEDULE_TOPIC_XXXX` 的队列，到期由调度服务读出并重新写入真实 topic。

**Q14：磁盘到 85% 和 90% 分别发生什么？**
85% 触发 `cleanImmediately`，忽略 72 小时保留强制删最老文件；90% 标记 `diskFull`，新消息被拒（`SERVICE_NOT_AVAILABLE`），读仍可用；75% 是常规回收水位。

**Q15：为什么 Slave 上消费位点越界不纠正？**
Slave 的 CQ 可能落后于 CommitLog，若按 Master 逻辑纠正 `nextBeginOffset`，消费者会跳过「还没分发到」的消息造成丢消费；`nextOffsetCorrection` 对 `SLAVE` 保留原 offset，宁可重复拉取也不跳读。

---

## 12. 参考资料

官方文档与仓库：

- RocketMQ 5.x 文档：<https://rocketmq.apache.org/docs/>
- GitHub Releases（5.5.1 为当前最新）：<https://github.com/apache/rocketmq/releases>
- 源码：<https://github.com/apache/rocketmq>（`store` 模块）

源码锚点（tag `rocketmq-all-5.5.1` / `develop`）：

- `CommitLog#asyncPutMessage / #asyncPutMessages / #handleDiskFlushAndHA / #checkMessageAndReturnSize`、`DefaultAppendMessageCallback#doAppend`、`MessageExtEncoder#encode`
- `DefaultMessageStore#asyncPutMessage / #getMessage / #assignOffset / #increaseOffset / #dispatchBehindBytes / #isOSPageCacheBusy`、`ReputMessageService#doReput`、`CommitLogDispatcherBuildConsumeQueue / BuildIndex / BuildTransIndex / Compaction#dispatch`
- `DefaultMessageStore.CleanCommitLogService#deleteExpiredFiles / #isSpaceToDelete`、`ConsumeQueue#putMessagePositionInfo / #putMessagePositionInfoWrapper`（`CQ_STORE_UNIT_SIZE = 20`）
- `org.apache.rocketmq.store.index.IndexFile#putKey / #selectPhyOffset`、`IndexService#buildIndex`
- `org.apache.rocketmq.store.logfile.DefaultMappedFile#init / #appendMessagesInner / #warmMappedFile / #mlock / #flush / #commit`
- `GroupTransferService#putRequest / #notifyTransferSome / #doWaitTransfer`、`HAService`（`getConnectionList`/`getHAClient`/`getPush2SlaveMaxOffset`）
- `MessageStoreConfig`（默认值来源）、`FlushDiskType`、`BrokerRole`、`StorePathConfigHelper`（checkpoint/abort/lock 路径）

> 说明：默认值取自 `MessageStoreConfig` 字段声明；`diskSpaceWarningLevelRatio=90`、`diskSpaceCleanForciblyRatio=85` 读取时还会被钳制（warning 0.35~0.90、forcibly 0.30~0.85）。4.x 锁默认值（`useReentrantLockWhenPutMessage=false`）本轮未在 4.9.x 分支逐行核实，仅按社区通行口径标注，升级前请对照实际分支确认。

---

## 附：一页速记

**结构**
1. CommitLog：全局一份、1GB 定长、顺序追加；消息头 84B + body + topic + properties。
2. ConsumeQueue：每 Topic-Queue 一份，6MB/文件、30 万条、每条 20B（8B 偏移 + 4B 大小 + 8B tag hash）。
3. IndexFile：5,000,000 槽 + 20,000,000 条目、约 420MB，只索引 keys/UNIQ_KEY。

**写与读**
4. 写：`TopicQueueLock` 内分配 offset → 锁外 encode → `putMessageLock` 内 append 回填 → 刷盘 + HA；尾部放不下写 `BLANK_MAGIC_CODE` 换文件。4MB body 上限对应 `MESSAGE_SIZE_EXCEEDED` / `MESSAGE_ILLEGAL`。
5. 读：CQ 20B 条目 → 物理偏移 → CommitLog mmap 切片；tag hash 粗过滤（会误放行）+ properties 精确过滤；长轮询靠 PullRequest 挂起与 arriving 回调唤醒。

**缓存、刷盘与复制**
6. 读写都走 mmap；消费读不是 sendfile；mlock/预热保确定性但吃内存；PageCache 被挤占则冷读。
7. 异步刷盘默认 500ms；同步刷盘是组提交，5s 超时 `FLUSH_DISK_TIMEOUT`；`force()` 成功 ≠ 落盘。
8. `ASYNC_MASTER` 默认不等 Slave；`SYNC_MASTER` 按 offset 等 ack；复制 CommitLog，CQ 各自构建；同步刷盘防崩溃/断电，同步复制防单盘损坏。

**清理**
9. 72 小时 / 04:00 / 75% 常规回收；85% 强制清理；90% 拒写（读仍可用）。
10. 删除粒度整文件，先 CommitLog 后 CQ；保留期文件级，无法按 Topic 区分。

**一句话**
> RocketMQ 存储引擎的本质是：**用一份全局顺序日志换写入吞吐，用一份 20 字节定长索引换消费定位，用 PageCache 换「看起来像内存」，代价则集中在写放大、两跳读、文件级删除和刷盘/复制的可靠性组合上。**

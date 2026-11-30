# Stream 与消息传递：从 List 队列到消费组、Pub/Sub 与分片 Pub/Sub

> 一句话概括：Redis 从 5.0 起用 Stream 把「单调递增的消息 ID、服务端待处理列表（PEL）、消费组、ack 与重投」装进同一个数据结构，第一次补上了「至少一次」投递的骨架；但它的可靠性上界仍然是"一台 Redis 的持久化上界"——本文讲清它的完整机制、残余丢失场景、与 Pub/Sub / 分片 Pub/Sub 的边界，以及什么时候该换 Kafka。

预计阅读时间：大约 60 分钟

所属主题：[Redis 常见面试题总结](summary.md)

版本基线：本文以 **Redis 7.4** 为基线。涉及以下版本特性时单独注明：**5.0**（Stream、消费组、XCLAIM/XPENDING）、**6.2**（MINID 裁剪、LIMIT、XAUTOCLAIM、XPENDING IDLE 过滤）、**7.0**（分片 Pub/Sub、XADD 毫秒级显式 ID、XAUTOCLAIM 三段返回与 PEL 自清理、XINFO GROUPS 的 entries-read/lag）。源码锚点采用「文件名#函数名」形式（`t_stream.c`、`rax.h`、`server.h` 等）。

---

## 0. 阅读路线

| 读者 | 建议阅读 | 关注点 |
| --- | --- | --- |
| 初级 / 刚接触消息队列 | 第 1、2.1、3 章 | List 队列为什么丢消息、Stream 基本命令与消费组怎么跑起来 |
| 中级 / 日常开发 | 第 2、3、5 章全部 | 消息 ID 规则、`>` 与 `0` 的语义差别、阻塞读、监控命令 |
| 高级 / 准备面试 | 第 2.2~2.4、3.5、4 章全部 | rax + listpack 存储、精确 vs 近似裁剪、PEL 语义、残余丢失场景 |
| 选型 / 做架构判断 | 第 6、7、9、10 章 | 三种消息通道边界、与 Kafka 的对比、延时队列取舍 |

目录：

1. 为什么 List 队列不可靠
2. Stream 数据结构：消息 ID 与 rax + listpack
3. 消费组全流程：XGROUP → XREADGROUP → XACK
4. 至少一次语义的完整闭环
5. 阻塞读与负载均衡
6. Pub/Sub 与分片 Pub/Sub
7. 与专业 MQ 对比：Stream vs Kafka
8. 实践章：监控、补偿、大 key 与分片
9. 延时队列：zset 轮询 vs stream
10. 选型总结
11. 高频追问集
12. 参考资料

---

## 1. 为什么 List 队列不可靠

### 1.1 LPUSH + BRPOP 的丢失场景

**结论**：`LPUSH + BRPOP` 是"取出即删"的一次性交接——消息从 list 里被弹出的那一刻，它就只存在于客户端内存里了。Redis 对这条消息没有任何"投递记录"，因此任何一次交接失败都是永久丢失。

先看标准用法：

```bash
# 生产者
LPUSH task:queue <json>
# 消费者（阻塞最多 5 秒）
BRPOP task:queue 5
```

三个典型丢失场景：

| 场景 | 过程 | 为什么救不回来 |
| --- | --- | --- |
| ① 取出即删 | `BRPOP` 原子地弹出并删除消息，返回给客户端；客户端处理到一半崩溃 | 消息已从 list 移除，Redis 侧无任何痕迹；Redis 不可能"重发"它从未记录过的东西 |
| ② 无 ack、无重投 | 没有"这条消息被谁拿走了、处理完没有"的账本 | 即使想补偿，也不知道该重投给谁、从哪条开始 |
| ③ 持久化救不了在途消息 | AOF/RDB 忠实地记录了 `LPUSH` 和 `BRPOP` 两条命令；宕机恢复后按日志重放，结果仍是"消息不在 list 里" | 在途状态只存在于消费者进程内存；持久化保证的是"存储与日志一致"，不是"业务处理完成" |

还有一个容易被忽视的能力缺口：**list 队列没有消费组概念**。消息一旦弹出就消失，意味着：

- **无法回溯**：想"从头重放昨天的消息"是不可能的（Stream 用 `XRANGE` 按 ID 随时重读）；
- **无法广播**：`BRPOP` 是竞争语义，两个消费者只会各拿一半，做不到"每个下游都看到全量消息"；
- **无消费进度**：不知道消费者落后了多少（Stream 有 `last-delivered-id`、`lag` 这类游标）。

### 1.2 "至少一次"需要的三个能力

**结论**：要真正做到 at-least-once（至少一次）投递，消息系统必须同时具备三个服务端能力，缺一不可。Stream 的设计目标正是逐条补齐它们。

| 能力 | 含义 | List 队列 | Stream 对应机制 |
| --- | --- | --- | --- |
| ① 持久化待处理列表 | 服务端记录"已投递但未确认"的消息 | ❌ 无 | **PEL**（Pending Entries List，`server.h#streamCG`） |
| ② 确认机制（ack） | 消费者处理成功后显式销账 | ❌ 无 | `XACK` |
| ③ 重投机制 | 超时未确认的消息能转交给其他消费者 | ❌ 无 | `XCLAIM` / `XAUTOCLAIM` |

除这三项外，Stream 还顺带解决了另外两个问题：

- **消息不因被读取而消失**：投递只是"复制引用"，消息本体仍在 stream 里，直到被裁剪或 `XDEL`；
- **消费进度服务端化**：每个消费组有自己的游标（`last-delivered-id`），重启、重连都能接上。

**边界/代价**：这三个能力让 Stream 从"数据结构"变成了"轻量 MQ"，但也把复杂度从客户端搬进了服务端——PEL 要占内存、重投要幂等配合、组游标要和裁剪策略协同（第 4.3 节）。天下没有免费的可靠性。

**实践/追问**：List 队列并非一无是处。任务允许偶尔丢失（日志采集缓冲）、或业务自己写了"取出前先落库任务表"的编排（消息只是触发器），`LPUSH + BRPOP` 依然是最简单的选择。**判断标准：消息本身是否需要被服务端追责。**

---

## 2. Stream 数据结构：消息 ID 与 rax + listpack

### 2.1 消息 ID：毫秒-序号

**结论**：Stream 的每条消息有一个 `<millisecondsTime>-<sequenceNumber>` 格式的 ID，全流严格单调递增。这个 ID 既是主键也是时间戳，一切范围查询、消费游标、PEL 组织都建立在它之上。

自动生成（`XADD key *`）的规则：

| 情况 | 生成的 ID |
| --- | --- |
| 当前毫秒时间 > 上一条 ID 的毫秒部分 | `<当前毫秒>-0`（序号归零） |
| 当前毫秒时间 = 上一条 ID 的毫秒部分 | `<同一毫秒>-<上一条序号 + 1>` |
| **时钟回拨**（当前毫秒 < 上一条的毫秒部分） | **沿用上一条的毫秒部分**，序号继续 +1 |

第三种情况是关键：官方文档明确说明，当本地时钟变小的时候，Redis 会沿用上一条消息的时间而不是当前时间，**即使时钟跳变，ID 的单调性依然成立**。序号是 64 位宽，同一毫秒内的条数实际上没有上限。

显式 ID 的规则：

- **必须严格大于 stream 当前的顶端 ID**（top ID），否则报错：

  ```bash
  XADD race:usa 0-1 racer Prickett
  (error) ERR The ID specified in XADD is equal or smaller than the target stream top item
  ```

- Redis **7.0 起**允许只给毫秒部分（如 `XADD key 0-*`），序号自动生成；
- 为什么强制单调：消费组游标、PEL 的 rax 组织、`XRANGE` 范围语义都依赖"ID 全序"。允许乱序或回退，这些结构全都无法工作。

**边界/代价**：显式 ID 主要用于**数据迁移/回放**（把旧系统的日志灌进 stream）和**多实例合并**（各实例用不同的毫秒段避免冲突）。日常业务永远用 `*`——自己管 ID 既容易撞车，又把时钟正确性的负担接了过来。

### 2.2 rax + listpack：按 ID 前缀组织的意义

**结论**：stream 的存储是一棵**以 ID 为键的基数树（rax）**，树的每个节点值是一个 **listpack（宏节点，macro node）**，把几十条消息打包在一块连续内存里。这个"rax 按键前缀组织 + listpack 紧凑打包"的组合，同时照顾了顺序追加、范围查询和批量裁剪三类访问模式。

```text
stream（server.h#stream）
├── rax *rax_tree                  ← 消息本体：key = 16 字节大端 ID（ms 8B + seq 8B）
│    ├── [ID 前缀节点 A] → listpack（宏节点）：master entry + entry_1..entry_K
│    ├── [ID 前缀节点 B] → listpack：...
│    └── [尾部节点]      → listpack：XADD 主要写这里
├── last_id                        ← 最新消息 ID
├── cgroups (rax)                  ← 消费组：key = 组名
│    └── g1 → streamCG { last_id（组游标）, pel (rax)：ID → streamNACK }
│              └── consumers → streamConsumer { name, pel (rax) }
├── length / first_id / max_deleted_entry_id / entries_added
```

几个设计细节：

1. **键为什么用 16 字节大端 ID**：把毫秒时间戳和序号按大端编码，字典序 == 数值序。rax 是按键的前缀共享 trie（`rax.h`），前缀有序意味着：时间相邻的消息在树中相邻，甚至落进同一个节点。
2. **宏节点（listpack）**：一个节点默认最多打包 `stream-node-max-entries 100` 条或 `stream-node-max-bytes 4096` 字节（redis.conf 默认）。追加几乎总是命中最后一个节点，摊销 `O(1)`——官方文档口径"Adding an entry to a stream is O(1)"。
3. **master entry 压缩**：同一宏节点内各条消息的字段名通常相同（如都是 `orderId/desc`），节点里第一条消息（master entry）存全量字段名，后续条目只存字段值，靠 delta 编码解析（`t_stream.c` 中追加与遍历逻辑的注释口径）。消息场景下字段名高度重复，压缩率非常可观。
4. **消费组与 PEL 也是 rax**：组 PEL、消费者 PEL 都是"ID → 认领信息"的 rax，和消息本体同一个键空间组织方式，`XPENDING`/`XCLAIM` 按范围扫 PEL 因此和 `XRANGE` 一样高效。

**按 ID 前缀组织的意义**可以总结成三句话：

- **追加**：永远落在尾部节点，几乎不碰旧数据；
- **范围查询**：`XRANGE`/`XPENDING` 的起止 ID 在 rax 中天然裁剪掉无关前缀子树；
- **裁剪**：整节点回收（见 2.3），一次 free 掉整个 listpack。

**边界/代价**：

- rax 节点粒度由 `stream-node-max-*` 控制：调大更省内存（元数据占比低），但精确裁剪和随机访问要拆动更大的节点；调小则相反。默认值对大多数消息场景是合理起点；
- 用乱七八糟的显式 ID 随机插入会打断前缀连续性，节点碎片化——结构仍正确，只是内存与裁剪效率变差；
- 编码层面的全景对照（哪些结构用 rax、哪些用 listpack）见 [数据结构与编码全景](data-structures-and-encodings.md)。

### 2.3 XADD 与裁剪：MAXLEN 精确 vs 近似、MINID

**结论**：裁剪策略有 `MAXLEN`（按条数）与 `MINID`（按 ID 阈值，6.2 起）两种，算子有 `=`（精确，默认）与 `~`（近似）两档。**近似裁剪 `~` 快在一个原理上：只回收整棵 rax 节点，绝不拆开一个 listpack 拣半条**，代价是可能多留下一个宏节点量级的消息（官方口径"最多多几十条"）。

XADD 支持内联裁剪（与 XTRIM 语义一致），单命令原子地"追加 + 保容量"：

```bash
# 追加并保持 stream 不超过约 10000 条（近似裁剪）
XADD orders MAXLEN ~ 10000 * orderId 123 amount 99
# 精确裁剪（默认 =）：长度恰好不超过阈值
XADD orders MAXLEN = 10000 * orderId 124 amount 100
# MINID：把 ID 低于阈值的全部裁掉（按时间保留的常用写法，6.2 起）
XADD orders MINID 1700000000000-0 * orderId 125
```

为什么精确裁剪慢、近似裁剪快（对照 `t_stream.c` 中裁剪上下文的 `approx_trim` 字段注释：*"If 1 only delete whole radix tree nodes"*）：

| | `=` 精确 | `~` 近似 |
| --- | --- | --- |
| 行为 | 长度/最老 ID **恰好**达标 | 长度**至少**达标，可能多留几十条 |
| 内存操作 | 可能要把宏节点"剪一半"：拆开 listpack、重组、重新挂回 rax | 只在**整个宏节点可以整体移除**时才动手，单次 free 完成 |
| 复杂度 | `O(N)`，N 为逐条搬移/删除的条数 | 每整节点 `O(1)` 的释放成本 |
| 适用 | 严格容量预算 | 默认选择：`XADD ... MAXLEN ~ N` 内联裁剪 |

`LIMIT count`（6.2 起）限制单次裁剪**检查**的条数，默认 `100 × 宏节点最大条数`；设为 0 关闭限制。它的作用是把"一次裁剪可能做太多活"的风险控制住——别忘了 Redis 是单线程执行命令，一次超大裁剪会阻塞所有请求。

**边界/代价**：

- `~` 的语义是"可能多留"，不是"可能少删"——容量下限是有保障的；
- **裁剪不看消费进度**：在 Redis 7.x 的默认语义下，`MAXLEN`/`MINID` 会无条件移除最老消息，即使它还躺在某个消费组的 PEL 里没被 ack（8.2 才引入了 ACKED 等组感知裁剪选项，超出本文基线，见 4.3）。这是 Stream 最常见的"自己弄丢消息"的方式；
- 大 stream 上的 `XTRIM` 也要走 `~`，理由与 XADD 相同。

### 2.4 XLEN 与 PEL 的关系

**结论**：`XLEN` 统计的是**消息本体数**（`O(1)` 读 `stream.length`），PEL 里登记的只是**投递记录**。pending 消息的本体仍在 stream 里、计入 `XLEN`；ack 只删记录不删本体；反过来 `XDEL`/裁剪只删本体、不主动清 PEL 引用（7.0 起 `XAUTOCLAIM` 顺带清理悬空引用）。

三个数字别混：

| 命令/字段 | 统计对象 | 典型用途 |
| --- | --- | --- |
| `XLEN key` | 消息本体数（所有消费组共享一份本体） | stream 物理规模 |
| `XPENDING key group`（不带范围） | 该组已投递未 ack 的条数 | 消费进度健康度 |
| `XINFO GROUPS` 的 `lag` | 尚未投递给该组消费者的条数（7.0 起） | 积压深度（详见 8.1） |

**实践/追问**：`XLEN` 大而 `pending` = 0，说明消费很健康、只是历史没裁剪；`pending` 大说明有消息"已投递未确认"，要看 idle 分布找卡住的消费者。`pending` **不包含**"从未投递"的消息——那些在 `lag` 里。

---

## 3. 消费组全流程：XGROUP → XREADGROUP → XACK

### 3.1 全流程图

```mermaid
sequenceDiagram
    participant P as 生产者
    participant R as Redis（服务端）
    participant C1 as 消费者 c1
    participant C2 as 消费者 c2

    P->>R: XADD orders * orderId 123
    Note over R: 消息 ID 单调递增，追加到 rax 尾部节点
    C2->>R: XGROUP CREATE orders g1 $
    Note over R: 组游标 last-delivered-id = 顶端 ID（只消费新消息）
    C2->>R: XREADGROUP GROUP g1 c2 COUNT 10 BLOCK 5000 STREAMS orders >
    R->>C2: 消息 1~10
    Note over R: 每条进入 g1 组 PEL + c2 消费者 PEL；组游标推进
    C2->>C2: 业务处理（必须幂等）
    C2->>R: XACK orders g1 id1..id10
    Note over R: 从组 PEL 与 c2 PEL 摘除（O(1) 每条）
    Note over C2: ——假设 c2 此刻崩溃，id3~id10 未 ack——
    C1->>R: XPENDING orders g1 IDLE 60000 - + 10
    R->>C1: idle 时间、delivery count 明细
    C1->>R: XAUTOCLAIM orders g1 c1 60000 0 COUNT 10
    R->>C1: 认领 id3~id7（owner 改为 c1，delivery count +1）
    C1->>R: XACK orders g1 id3..id7
```

### 3.2 XGROUP CREATE：`$` 与 `0` 的语义差别

**结论**：`XGROUP CREATE` 的 ID 参数决定组的起始游标（last-delivered-id）：`$` = "从当前顶端之后开始"（只消费新消息），`0` = "从第一条开始"（连历史一起消费）。

| 写法 | 语义 | 官方文档口径 |
| --- | --- | --- |
| `XGROUP CREATE s g $` | 组游标 = **当前 stream 最后一条消息的 ID** | "The special ID `$` is the ID of the last entry in the stream" |
| `XGROUP CREATE s g 0` | 从头消费全部历史 | "use zero as the starting ID… read from the start" |
| `XGROUP CREATE s g <任意合法 ID>` | 从该 ID 之后开始（迁移/断点续接场景） | "you can substitute it with any valid ID" |

配套行为：

- stream 不存在时默认**报错**；加 `MKSTREAM` 则原子地创建空 stream + 消费组（5.0）；
- 组名在同 stream 内唯一，重名返回 `-BUSYGROUP`；
- `MKSTREAM` 在部署上很有用：消费者先于生产者启动时，提前把组建好，避免 `XREADGROUP` 报 NOGROUP。

**实践/追问**：`$` 还是 `0`，本质是"历史消息要不要补消费"。新服务接入正在运行的 stream 用 `$`（旧消息与它无关）；灾后重建消费组、或新组要处理存量数据用 `0`。

### 3.3 XREADGROUP：`>` 读新消息 vs 指定 ID/0 读 PEL

**结论**：`XREADGROUP` 的 ID 参数是两种完全不同的读法：`>` 读**组级新消息**（从未投递给本组任何消费者）；写成 `0` 或具体 ID 则读**本消费者自己的 pending 历史**。这是消费组最核心、也最容易被混为一谈的两个参数。

| 参数 | 读什么 | 副作用 |
| --- | --- | --- |
| `>`（不带 CLAIM） | "never delivered to any other consumer"（官方原文）——组内全新消息 | 每条进入组 PEL + 当前消费者 PEL，组游标 `last-delivered-id` 推进 |
| `0` / 具体 ID | 本消费者名下、ID **大于**给定值的 pending 消息（"messages delivered to it, but not yet acknowledged"） | 无新投递；**`BLOCK`、`NOACK` 在此模式下被忽略** |
| `NOACK`（配 `>`） | 读到即视为已确认，不进 PEL | 用于可靠性要求不高的场景，"equivalent to acknowledging the message when it is read" |

消费组有一条硬保证（官方原文）："a given consumer can only see the history of messages that were delivered to it, so a message has just a single owner"——**每个消费者只能读到自己名下的 pending 历史**。你用 `0` 读不到别人消费者积压的消息，那要靠 `XCLAIM`/`XAUTOCLAIM`（3.5）。

官方给出的崩溃恢复套路值得原样记住：

> 先用 `0` 循环读自己的 pending 历史并处理 + ack；当以 `0` 读取返回空集时，说明名下 pending 全部处理完毕，再切回 `>` 读新消息。

```bash
# 步骤 1：处理自己名下积压（可能上次崩溃遗留）
XREADGROUP GROUP g1 c2 COUNT 10 STREAMS orders 0
# 步骤 2：确认清零后，转回新消息
XREADGROUP GROUP g1 c2 COUNT 10 BLOCK 5000 STREAMS orders >
```

**边界/代价**：`>` 是组级竞争语义，多消费者同时 `>` 会拿到互不相同的新消息；`0` 模式永远只看自己——这两种模式混用时最容易犯的错，是把 `0` 当成"读组里所有未 ack 消息"（错，组级视图要用 `XPENDING`）。

### 3.4 XACK 与 PEL 在服务端记录的意义

**结论**：PEL 是"至少一次"的地基：消息投递时 Redis 在**服务端**记下"ID → 认领信息（streamNACK：归属消费者、投递时间、投递次数）"，ack 才销账。消费者崩溃时，服务端的这笔账还在——这就是崩溃恢复能力的来源。

结构上（`server.h#streamCG`、`server.h#streamConsumer`）：

- **组 PEL**：组级账本，`XPENDING key group` 读的是它；
- **消费者 PEL**：每个消费者一个索引，"我的名下有哪些"。`XPENDING` 文档明确说明两份结构同时维护，所以按消费者过滤也是高效的。

`XACK` 把消息 ID 从组 PEL 和对应消费者 PEL 中摘除，每条 `O(1)`。注意两个方向的不对称：

- **ack 只动账本，不动本体**：消息还在 stream 里，直到被裁剪或 `XDEL`；
- **`XDEL`/裁剪只动本体，7.0 前不清账**：PEL 里留下悬空 ID，直到 `XAUTOCLAIM` 扫到并清理（7.0 起，见 3.5）。

**为什么 PEL 必须在服务端**：对照 Kafka（第 7 章）——Kafka 的消费进度（offset）由**消费者提交**到 broker 的 `__consumer_offsets`，本质是"客户端主动报备"；Stream 的 PEL 是**服务端主动记账**，投递即记录，不依赖消费者事后报告。前者给消费者更多控制权（可以重置 offset 回放），后者给"崩溃恢复"更硬的保证（崩溃瞬间账已记好，无需提交动作）。

### 3.5 XPENDING / XCLAIM / XAUTOCLAIM

**结论**：这一组命令是"重投机制"的三个层次：`XPENDING` 看、`XCLAIM` 指名道姓地抢、`XAUTOCLAIM` 无人值守地扫。生产环境至少要配一个 `XAUTOCLAIM` 补偿任务。

**① XPENDING（5.0；IDLE 过滤 6.2 起）**——两种格式：

```bash
# 摘要格式：总 pending 数、最小/最大 ID、各消费者积压
XPENDING orders g1
1) (integer) 1                    # 组 PEL 总数
2) 1526984818136-0                # 最小 ID
3) 1526984818136-0                # 最大 ID
4) 1) 1) "consumer-123" 2) "1"    # 各消费者积压

# 扩展格式：每条消息四个字段（官方口径）
XPENDING orders g1 IDLE 60000 - + 10
1) 1) 1526984818136-0             # ① 消息 ID
   2) "consumer-123"              # ② 当前 owner（归属消费者）
   3) (integer) 196415            # ③ idle：距上次投递的毫秒数
   4) (integer) 1                 # ④ delivery count：已投递次数
```

delivery count 的递增时机（官方文档）：**被 `XCLAIM` 认领时**，或**消费者用非 `>` ID 重读自己 pending 历史时**。它是死信判断的依据（4.2）。

**② XCLAIM（5.0）**——显式认领：

```bash
XCLAIM orders g1 c1 60000 1526984818136-0 1526984818137-0
```

min-idle-time 语义（`t_stream.c#xclaimCommand` 注释口径）：消息的 idle 时间 **≥ min-idle-time** 才认领；设为 0 则无条件认领。认领成功做两件事：所有权转移（owner 改为 c1）、**idle 清零**。idle 清零是防重复认领的关键——官方对 `XAUTOCLAIM` 的描述同样适用："only a single consumer can successfully claim a given pending message at a specific instant of time"，同一瞬间只有一个消费者能抢到同一条消息。

**③ XAUTOCLAIM（6.2 引入；7.0 完善返回格式与 PEL 自清理）**——不用枚举 ID，按游标扫组 PEL：

```bash
# 语法：XAUTOCLAIM key group consumer min-idle-time start [COUNT n] [JUSTID]
XAUTOCLAIM orders g1 c1 60000 0-0 COUNT 25
1) "0-0"                          # ① 下一轮游标：0-0 表示已扫完整组 PEL
2) 1) 1) "1609338752495-0"        # ② 认领成功的消息，XRANGE 同款格式
      2) 1) "field" 2) "value"
3) (empty array)                  # ③ 已从 stream 消失（被裁剪/XDEL）的 ID 列表
```

核验过的关键行为：

- **引入版本 6.2.0**（官方命令页 metadata）；
- 扫描起点 `start`，过滤条件是 idle **大于** min-idle-time（等于的会被过滤掉——"filters out entries having an idle time **less than or equal to** min-idle-time"）；认领成功即重置 idle；
- `COUNT` 默认 100，**实际扫描上限是 count × 10（源码硬编码）**——所以返回的认领数可能少于请求值，这不是 bug；
- **7.0 起**：扫到"stream 里已不存在（被裁剪或 `XDEL`）"的 PEL 条目时不认领，而是**直接从 PEL 删除并放进第三段返回**（官方标注该行为 introduced in Redis 7.0）；
- 返回固定三段：游标、认领条目、已删除 ID。游标 `0-0` 表示扫完，但官方建议**扫完后继续以 `0-0` 起扫**——时间流逝会让旧的 pending 逐渐满足 idle 条件；
- `JUSTID` 只返回 ID 不带消息体，且**不递增 delivery count**（轻量探测用）。

**边界/代价**：

- min-idle-time 设太小（如 5s）：正常的慢处理也会被抢走，多个补偿实例频繁易主；设太大（如 30min）：故障恢复窗口太长。经验值 = "单条消息正常处理耗时 × 5~10"；
- `XAUTOCLAIM` 是写命令（会改 owner 和 delivery count），别把它当只读探测高频执行；
- 与 `XGROUP DELCONSUMER` 的组合有个致命陷阱，见 8.2。

---

## 4. 至少一次语义的完整闭环

### 4.1 闭环：ack 前崩溃 → 重投 → 幂等消费

**结论**：Stream 只负责"重投"，**去重必须由业务做**。at-least-once 的完整闭环 = 服务端 PEL（崩了账还在）+ 重投机制（idle 超时转手）+ 消费端幂等（重复到达无害）。三者交集才是真正的至少一次。

```mermaid
flowchart TD
    A["XREADGROUP > 取到消息"] --> B["按业务 ID / 消息 ID 做幂等校验"]
    B -- "已处理过（重复投递）" --> E["直接 XACK，跳过执行"]
    B -- "新消息" --> C["执行业务逻辑"]
    C -- "成功" --> E
    C -- "崩溃 / 抛异常" --> D["不 ack：消息留在组 PEL，idle 持续增长"]
    D --> F["定时补偿任务：XAUTOCLAIM<br/>idle ≥ min-idle-time 才认领"]
    F --> G{"delivery count 超过阈值 N？"}
    G -- 否 --> A
    G -- 是 --> H["转入死信 stream / 告警人工"]
```

幂等键怎么选：

- **消息 ID（ms-seq）是天然幂等键**：重投不改 ID，同一条消息无论投几次 ID 不变。用消息 ID 建去重表（如 `SET dedup:<msgId> 1 NX EX 86400`）最省事；
- **业务 ID 更稳**：若生产者可能重复 `XADD`（重试、双写），消息 ID 会不同而业务 ID（订单号）相同——此时必须按业务 ID 去重；
- 去重表的 TTL 要覆盖"最大重投窗口"，否则过期后的重复投递会漏判。

**追问：为什么 Redis 不直接做 exactly-once？**
因为"只执行一次"需要业务侧参与的分布式事务（消费成功的持久化与 ack 原子提交），Redis 没有 cross-system 事务。工程共识：**传输层 at-least-once + 业务层幂等 = 效果上的 exactly-once**，且把复杂度放在了最该放的地方。

### 4.2 delivery count 与死信处理

**结论**：`XPENDING` 扩展格式的第 4 列 delivery count 就是天然的"重试计数器"。超过阈值仍失败的消息应该转死信（单独的 stream 或落库），并 ack 掉原消息——否则它会永远留在 PEL 里被反复认领。

死信转移模板（用事务保证"转存 + ack"原子执行，多 key 注意 Cluster 下同槽）：

```bash
MULTI
XADD orders:dead * originId 1526984818136-0 payload <json> reason "delivery>5"
XACK orders g1 1526984818136-0
EXEC
```

阈值定多少：结合 min-idle-time。比如 idle 阈值 60s、死信阈值 5 次，意味着最多 5 分钟重试后放弃——这两个参数合起来就是这条消息的"最大重试预算"。

### 4.3 两种残余丢失场景（必须能说清）

**结论**：配齐了 PEL + ack + 重投后，Stream 仍有两个无法用自身机制消除的丢失窗口：**裁剪误删未消费消息**和**节点故障的持久化/复制窗口**。面试里能主动讲出这两条，才算是真的理解了"至少一次"的边界。

**① MAXLEN 裁剪掉未消费的消息**

7.x 的默认裁剪语义（8.2 之后称为 KEEPREF）：**只看条数/ID 阈值，无视任何消费组的 PEL 引用**。推论：

- 慢消费者 + 激进的 `MAXLEN ~ 1000`：积压超过 1000 条时，最老的消息被物理删除——**其中可能包含已投递未 ack 的，和从未投递的**；
- 已投递未 ack 的被删后，PEL 里留下悬空 ID：消费组永远等不到这条消息，`lag` 也可能出现异常（8.1）；悬空引用 7.0 起由 `XAUTOCLAIM` 第三段返回值顺带清理；
- 缓解：`MAXLEN` 预算必须 ≥ "最慢消费组的最大可能积压"；监控 lag（8.1）；对可靠性敏感的 stream 不裁剪、改按 MINID 保留时间窗 + 保证消费跟上。

（延伸：Redis 8.2 为 `XADD`/`XTRIM` 增加了组感知裁剪选项 `ACKED`——"只裁剪所有消费组都已读且 ack 的消息"，并保留/清理 PEL 引用。超出本文 7.4 基线，仅作方向性说明。）

**② 节点故障的 RDB/AOF 丢失窗口**

Stream 的消息本体就是普通 Redis 数据，受持久化与复制的全部约束：

- **AOF everysec**：宕机最多丢 1 秒未 fsync 的写入——这些 `XADD` 可能从未落盘，消息"从未存在过"（生产端丢失）；
- **异步主从复制**：主节点写入并投递后宕机、尚未同步到从库 → 从库升主后消息消失，**但 PEL 记录可能也一起回退**，导致"客户端已收到过、服务端以为没投过"的状态错乱——重复投递只能靠消费端幂等兜底；
- 缓解：`appendfsync always`（性能代价大）或主从 + `WAIT` 提高同步水位，但**没有免费午餐**——可靠性每提高一档，延迟/吞吐都在买单。

**一句话总结**：Stream 的可靠性上界 = Redis 实例的持久化与复制上界。要求比这更高的场景，请看第 7 章。

---

## 5. 阻塞读与负载均衡

### 5.1 XREAD BLOCK 的实现

**结论**：`XREAD`/`XREADGROUP` 的 `BLOCK` 是服务端原生的阻塞读：客户端被挂起、连接保留，等新消息或超时；超时返回 nil（多值数组形式为空/NULL 回包），`BLOCK 0` 表示无限等待。

机制（实现层面）：

1. 带 `BLOCK` 且当前无数据可读时，客户端进入阻塞状态，登记到 server 的阻塞客户端管理结构里，同时**把 stream key 注册进"等待数据就绪"的表**（`db.c#signalKeyAsReady` 相关机制，`blocking.c` 负责挂起与唤醒）；
2. 命令执行完毕但不回包，连接释放出来给其他请求；
3. 之后任何 `XADD` 会触发 key 的 ready 信号，事件循环处理 ready key 时**唤醒**阻塞客户端，补执行读取逻辑并返回；
4. 超时到期则唤醒并返回空结果。

```bash
XREAD BLOCK 5000 STREAMS orders $
# 5 秒内有新消息 → 返回消息；超时 → 返回 nil
```

**边界/代价**：阻塞客户端占用连接与少量内存，`maxclients` 要留出余量；一个常见的坑：阻塞读配合 `$` 时，`$` 在命令执行时定格为当前顶端 ID，语义是"从现在开始的新消息"，而不是持续跟随——要"持续跟随"应该用消费组（组游标天然跟随）。

### 5.2 组内消费者竞争：拉模型，不是推送

**结论**：Stream 的消费组**没有任何"分配器/协调器"**——每个消费者独立发起 `XREADGROUP GROUP g <name> ... >`，服务端只是把"下一条未投递消息"给先来的人。负载均衡是消费者自取（拉模型）的副产品：快的自然多拿。

```mermaid
flowchart LR
    P["生产者"] -->|XADD| S["stream orders"]
    S -->|"XREADGROUP > (c1 自取)"| C1["消费者 c1"]
    S -->|"XREADGROUP > (c2 自取)"| C2["消费者 c2"]
    S -->|"XREADGROUP > (c3 自取)"| C3["消费者 c3"]
```

与 Kafka 消费组的关键差别（详见第 7 章）：Kafka 有分区与消费者的**绑定关系**，由协调器（group leader / coordinator）在 rebalance 时分配"谁消费哪个分区"；Stream 没有"分区"概念，也没有 rebalance——**增减消费者不需要任何协调动作**，新消费者直接 `>` 就开始分活。这是轻量，也是失控（某消费者挂了没人管，靠 XAUTOCLAIM 兜底）。

**实践**：标准的拉模式模板是 `COUNT 10 BLOCK 5000`——一次最多拿 10 条，最多等 5 秒；消费者实例要用**稳定命名**（如 `pod 名/机器名`），见 8.2 的命名陷阱。

### 5.3 多消费组：广播 vs 竞争的组合用法

**结论**：组间是**广播**（每个组维护独立的 last-delivered-id 游标，互不影响），组内是**竞争**。两个维度正交组合，覆盖了绝大部分消息拓扑。

| 拓扑 | 结构 | 对应场景 |
| --- | --- | --- |
| 单组多消费者 | 1 组 × N 消费者 | 任务队列：工作并行分摊 |
| 多组单消费者 | M 组 × 1 消费者 | 广播：审计组 + 邮件组 + 统计组各看全量 |
| 多组多消费者 | M 组 × N 消费者 | 微服务扇出：每条业务线内部再并行 |

要点：

- 每个组的游标、PEL、裁剪暴露面完全独立——一个组积压不会拖累其他组消费新消息（但会共同承受 MAXLEN 裁剪风险，见 4.3）；
- 新增一个组 = 从当前顶端或 0 建组，对既有组零干扰；
- 组是元数据，数量多了同样占内存，别把"每用户一个组"当广播用。

---

## 6. Pub/Sub 与分片 Pub/Sub

### 6.1 Pub/Sub 的 fire-and-forget 语义

**结论**：普通 Pub/Sub 是**at-most-once**：消息不落盘、不进 key 空间、无 ack，服务端发完即忘——**"Once the message is sent by the Redis server, there's no chance of it being sent again. If the subscriber is unable to handle the message (for example, due to an error or a network disconnect) the message is forever lost."**（官方文档原文）。它连"消息"都不是数据结构——频道只是订阅关系的名字。

基本用法：

```bash
# 订阅端（RESP2 下进入订阅态，只能 SUBSCRIBE/UNSUBSCRIBE/PING/QUIT 等）
SUBSCRIBE orders.paid
PSUBSCRIBE orders.*          # glob 通配，支持 pmessage 事件
# 发布端
PUBLISH orders.paid <json>
```

关键行为：

- **投递语义**：消息按发布顺序送达当前在线的订阅者；发布瞬间不在线（断线、未订阅）的客户端，永远收不到；
- **与 key 空间无关**：不占内存数据结构、不受 TTL/淘汰影响、连 database 编号都不隔离（db0 发布 db1 也收得到）；
- **多 pattern 重复投递**：同时订阅多个匹配的 pattern 或 pattern+channel 会收到多份（官方文档明确说明）；
- **RESP3 的改善**：RESP2 下订阅态客户端几乎不能执行其他命令；RESP3（`HELLO 3`）下订阅与命令可以并行。

**适用**：实时性优先、允许丢失的通知（聊天在线提醒、缓存失效广播、行情推送）。**不适用**：任何一条都不能丢的业务消息。

### 6.2 PUBLISH 在 Cluster 下的广播问题

**结论**：Cluster 模式下，普通 Pub/Sub 的每条消息都会**通过集群总线广播到每个节点**——哪怕全集群没有任何一个订阅者。频道不映射槽，发布是全局传播。

官方对比口径（出处：redis.io 的 [develop/pubsub 指南页](https://redis.io/docs/latest/develop/pubsub/) Sharded Pub/Sub 小节）：

> "It restricts the propagation of messages to be within the shard of a cluster. Hence, the amount of data passing through the cluster bus is limited in comparison to global Pub/Sub where **each message propagates to each node in the cluster**."

这意味着高 QPS 的 `PUBLISH` 在大规模 Cluster 里是总线放大器：10 节点集群发 1 条 = 总线上走 10 份。历史上不少事故是"业务把 Pub/Sub 当 MQ 用"，结果把 cluster bus 打满、拖累 gossip 心跳。规则很简单：**Cluster 里的高频发布，不要用全局 Pub/Sub**。

### 6.3 7.0 分片 Pub/Sub：SSUBSCRIBE / SPUBLISH

**结论**：Redis 7.0 引入分片 Pub/Sub（`SSUBSCRIBE`/`SUNSUBSCRIBE`/`SPUBLISH`）：分片频道**按 key 同款算法（CRC16 % 16384）映射到槽**，消息只在"槽所属分片"（主 + 其从库）内传播，集群总线流量与集群规模解耦。

```bash
# 订阅端：连接到持有该槽的节点（主或从均可）
SSUBSCRIBE orders
1) "ssubscribe"
2) "orders"
3) (integer) 1
# 发布端：消息必须发给拥有该槽的节点（客户端按槽路由，与普通命令一致；发错节点收 -MOVED）
SPUBLISH orders hello
(integer) 1    # 返回值：本节点上收到消息的客户端数（集群内只统计同节点客户端）
```

核验过的行为细节（官方文档口径）：

- **7.0.0 引入**；槽映射 "with the same algorithm Redis uses to assign keys to slots"（`SSUBSCRIBE`/`SPUBLISH` 命令页）；
- 传播范围（引文出处：[develop/pubsub 指南页](https://redis.io/docs/latest/develop/pubsub/) Sharded Pub/Sub 小节）："The cluster makes sure the published shard messages are forwarded to all nodes in the shard, so clients can subscribe to a shard channel by connecting to either the master responsible for the slot, or to any of its replicas."——是"分片内全部节点"（主 + 从），不是只有主；`SSUBSCRIBE` 命令页的等价表述是 "subscribe to a node, either a primary or replica, that serves the channel's slot"；
- 一次 `SSUBSCRIBE` 调用里的频道**必须属于同一个槽**，跨槽要分开多次调用；订阅错误节点可能收到 `-MOVED`；
- **没有 pattern 订阅命令**：命令族里不存在 `SSUBSCRIBE` 的通配版本，`PSUBSCRIBE` 只作用于普通频道；
- 非 Cluster 部署同样可用，只是"分片"退化为无意义（单节点就是全部）。

**代价/边界**：订阅者必须自己路由到槽 owner 节点（对客户端不透明，依赖 smart client）；没有通配订阅；发布方换槽（迁移）时语义跟随普通 key 迁移。换来的是：发布量不再随节点数放大。

### 6.4 三者适用边界

| 维度 | Stream | Pub/Sub | 分片 Pub/Sub（7.0+） |
| --- | --- | --- | --- |
| 持久化 | ✅ 消息本体落盘（受持久化配置约束） | ❌ 不落盘 | ❌ 不落盘 |
| ack / 重投 | ✅ PEL + XACK + XCLAIM | ❌ | ❌ |
| 离线消息 | ✅ 未消费的等在 stream 里 | ❌ 断线即丢 | ❌ 断线即丢 |
| 消费历史回溯 | ✅ XRANGE 按 ID 重读 | ❌ | ❌ |
| 堆积代价 | 内存（必须配 MAXLEN） | 无（发完即忘） | 无 |
| 扇出模型 | 组间广播 + 组内竞争 | 全订阅者广播 | 分片内广播 |
| Cluster 总线开销 | 无特殊开销（数据走槽路由） | **每条广播到每节点** | 仅槽所属分片 |
| 典型场景 | 任务队列、事件溯源、可靠通知 | 在线通知、缓存失效广播 | Cluster 内高频实时推送 |

**一句话**：要"不丢、可回溯、可堆积"用 Stream；要"在线即达、丢了无所谓"且节点少/非集群，Pub/Sub 够用；Cluster 里高频推送，用分片 Pub/Sub。三者不是替代关系，是三个火力档位。

---

## 7. 与专业 MQ 对比：Stream vs Kafka

**结论**：Stream 是"与数据结构共生的轻量 MQ"，Kafka 是"以日志存储为核心的分布式消息平台"。判断的分水岭是**量级与语义要求**，不是功能清单——功能上 Kafka 全胜，成本上 Stream 全胜。

| 维度 | Redis Stream | Kafka |
| --- | --- | --- |
| 分区/并行模型 | 单 stream 一个全序，无分区；并行只能**按业务拆多个 stream** | topic 多分区，分区内有序、分区间并行 |
| 消费组语义 | **PEL 在服务端**，投递即记账，逐条 ack | offset 由**消费者提交**（存 broker 的 `__consumer_offsets`），批量/异步提交 |
| 消费者协调 | 无 rebalance：消费者增减零协调，慢消费者靠 XAUTOCLAIM 补偿 | coordinator 主导 rebalance，分区-消费者绑定明确 |
| 堆积能力 | **内存**：必须 MAXLEN 裁剪，堆积上限 = 实例内存 | **磁盘**：TB 级保留、按时间/大小任意保留策略 |
| 回溯 | XRANGE 按 ID 任意重读（受裁剪限制） | 重置 offset 任意重放（保留期内） |
| 消息语义 | at-least-once（配 ack + 幂等）；生产端无事务消息 | 幂等生产者 + 事务 = 流处理内 exactly-once；支持事务消息模式 |
| 吞吐量级 | 万级 QPS 量级（单线程 + 内存约束） | 百万级 msg/s（顺序磁盘 IO + 零拷贝 + 分区并行） |
| 运维成本 | 已有 Redis 即零新增组件 | 独立集群、分区规划、监控告警一整套 |
| 数据联动 | ✅ 消费逻辑可与业务数据原子组合（Lua/事务同实例操作） | 独立系统，联动靠下游写回 |

（消费组与 offset 机制的深入对比，见 [Kafka 常见面试题总结](../kafka/summary.md)；exactly-once 的实现代价见 [Kafka 消息语义：幂等、事务与 Exactly-Once](../kafka/exactly-once-and-transactions.md)。）

**结论展开**：Stream 真正的差异化优势只有一条——**消息和业务数据在同一个 Redis 里，可以用事务/Lua 原子地"处理消息 + 更新状态"**（如消费扣减消息时原子地改库存 key）。这是任何独立 MQ 都做不到的。除此之外的所有维度——量级、保留、并行度、生态——Kafka 都是上位替代。

---

## 8. 实践章：监控、补偿、大 key 与分片

### 8.1 消息积压监控

**结论**：监控三个指标就够定位 90% 的问题：`pending`（已投递未确认）、`lag`（未投递）、消费者 idle。`XINFO GROUPS` 一次拿全。

```bash
XINFO GROUPS orders
1) "name"              "g1"
2) "consumers"         (integer) 3
3) "pending"           (integer) 128      # 组 PEL 长度：投了没 ack 的
4) "last-delivered-id" "1700000000000-5"
5) "entries-read"      (integer) 1024     # 7.0 起：组逻辑读计数
6) "lag"               (integer) 512      # 7.0 起：还在排队等投递的条数

XINFO CONSUMERS orders g1   # 每个消费者的 pending 数与 idle 时间
```

`lag` 的两个 **NULL 场景**（官方文档明确列出，监控实现必须处理）：

1. 建组/`XGROUP SETID` 时用了**任意 ID**（既非首条、也非末条、也非 0-0）——组的逻辑读计数从建组起就不可信；
2. `last-delivered-id` 与 stream 顶端之间发生过**删除（XDEL 或裁剪）**——计数被破坏。

NULL 是暂时的：消费追平后自动恢复。`entries-read` 本身也只是启发式计数，有删除时同样失真。

告警建议：`pending` 持续增长（消费者处理不动或挂了）、`lag` 突增（生产突刺或消费中断）、单个消费者 idle 超阈值（实例疑似死亡）。采集脚本用只读命令轮询即可，注意 `lag = NULL` 时上报 `-1` 或特殊标记，别当 0 处理。

### 8.2 消费者频繁重连的 pending 清理

**结论**：消费者用**随机/易变命名**（如容器每次重启生成新名字）是最常见的自坑：旧消费者永远留在组里，pending 挂在"死"名下。治理的第一原则是**消费者名必须稳定**（主机名/ pod 名），其次才是清理。

清理时有一个必须知道的陷阱——`XGROUP DELCONSUMER`（官方原文）：

> "any pending messages that the consumer had will become **unclaimable** after it was deleted. It is strongly recommended, therefore, that any pending messages are claimed or acknowledged prior to deleting the consumer."

即：**删除消费者之前，先把它名下 pending 认领/ack 干净**，否则这些消息没人能再处理。命令本身返回"删除前该消费者的 pending 数"，可以用来确认是否清干净。

标准清理流程：

```bash
# 1. 看僵尸消费者的积压
XINFO CONSUMERS orders g1
# 2. 把它名下 pending 全部转移（用 XAUTOCLAIM 按消费者过滤逐批搬空）
XAUTOCLAIM orders g1 <接管者> 0 0-0 COUNT 100   # min-idle-time=0 强制搬
# 3. 确认 pending 为 0 后再删
XGROUP DELCONSUMER orders g1 <僵尸消费者名>
```

另外，消费者重连本身不是问题：服务端的 PEL 和消费者记录都在，重连后用 `0` 接续 pending、再转 `>` 即可（3.3 的恢复套路）。真正要避免的是"每次连接换名字"。

### 8.3 XAUTOCLAIM 定时补偿任务模板

**结论**：每个有可靠投递要求的 stream，都应该跑一个独立的补偿协程：周期性扫组 PEL，认领 idle 超时消息并重投给本消费者处理。

```python
# 每 30s 执行一轮；cursor 从 0-0 开始
def compensation_loop(redis, key, group, my_name, min_idle=60000, count=50):
    cursor = "0-0"
    while True:
        cursor, claimed, deleted = redis.xautoclaim(
            key, group, my_name, min_idle, cursor, count=count)
        # 第三段：已被裁剪/XDEL 的悬空 ID（7.0 起自动清出 PEL）
        for msg_id in deleted:
            metrics.incr("stream.dangling_pel", tags={"key": key})
        # 第二段：认领到的消息，按正常流程幂等处理 + ack
        for msg_id, fields in claimed:
            handle_idempotently(msg_id, fields)
            redis.xack(key, group, msg_id)
        if cursor == "0-0":
            # 官方建议：0-0 不停轮，旧 pending 会随时间满足 idle 条件
            break_and_sleep(30)
```

参数经验：`min_idle` = 正常处理耗时 × 5~10；`COUNT` 别超过每轮处理能力；补偿消费者与主消费者**共用同一套幂等逻辑**。同时给 `delivery count` 配死信阈值（4.2），形成"重投 N 次 → 死信"的完整漏斗。

### 8.4 stream 大 key 风险与分片

**结论**：单个 stream 无限增长是最危险的用法——它既是内存黑洞，又是单线程的定时炸弹。上限治理（MAXLEN）+ 业务维度分片是两道必设的防线。

单 stream 过大的风险链：

| 风险 | 机制 |
| --- | --- |
| 内存失控 | 无 MAXLEN 时只进不出；每条消息还有 master entry 之外的固定开销 |
| 阻塞主线程 | 大 stream 上的精确裁剪、`XRANGE - +` 全量读、PEL 极大时的 `XPENDING` |
| 持久化/复制放大 | 大 key 参与 fork COW、全量同步 |
| PEL 跟着膨胀 | 消费慢时，PEL（rax）与本体同步增长 |

分片策略：**按业务维度拆多个 stream**，每个 stream 独立消费组：

- 按租户/渠道/消息类型拆：`stream:order:{tenantId}`——天然隔离积压与容量；
- 量级更大时按 shard key 哈希拆 N 个：`stream:events:{shardId 0..15}`，消费者按 shardId 分工；
- Cluster 下多 stream 天然散布不同槽，还顺带解决了单分片容量问题（见 [Cluster 分片](cluster-and-sharding.md)）；
- 拆分粒度别太细：每个 stream + 组 + 消费者都是元数据，几千个空 stream 也在白白占内存。

删除超大 stream 用 `UNLINK`（异步释放），别用同步 `DEL`。

---

## 9. 延时队列：zset 轮询 vs stream

**结论**：zset 做延时队列靠"score = 执行时间 + 轮询 `ZRANGEBYSCORE`"，延迟精度取决于轮询间隔；stream 的 `XREAD BLOCK` 是即时唤醒，但**它天生不支持"到点才可见"**——投递时间语义要自己叠加。两种方案各有明确的舒适区。

| 维度 | zset 轮询 | stream |
| --- | --- | --- |
| 触发方式 | 轮询（`ZRANGEBYSCORE 0 <now>`），有轮询间隔误差 | `XREAD BLOCK` 到点即醒，无轮询 |
| 可靠投递 | 取出即删（`ZREM`），无 ack/重投，回到第 1 章的问题 | PEL + XACK + 重投，闭环齐全 |
| 重复取出防护 | 多消费者要靠 Lua 原子 `ZRANGEBYSCORE + ZREM` | 消费组天然竞争语义 |
| 实现复杂度 | 低（一个 key 搞定） | 中（到期消息要先"进队"再"到期投递"，通常 zset 索引 + stream 主体组合） |

工程上最常见的成熟做法是**两者组合**：zset 做"到期时间索引"（score = 应执行时间），到期后由搬运协程 `XADD` 进 stream，用消费组完成可靠投递——各取所长。两种方案的完整代码与取舍见 [场景设计](scenario-design-cookbook.md)。

---

## 10. 选型总结

**结论**：三个问题依次问自己：消息一条都不能丢吗？日消息量有多大？消息要和 Redis 里的数据原子联动吗？三个答案决定档位。

| 场景信号 | 选择 | 理由 |
| --- | --- | --- |
| 在线通知、丢了无所谓、无堆积诉求（缓存失效广播、实时提醒） | **Pub/Sub** | 零成本广播，断线丢消息无所谓 |
| Cluster 内高频实时推送 | **分片 Pub/Sub**（7.0+） | 避免全局广播打爆集群总线 |
| 低量级（万级 QPS 以下）、需要 ack/重投/回溯、消息与业务数据联动、不想引入新组件 | **Stream** | 轻量 MQ + 数据结构联动，消费端与存储端同实例原子操作 |
| 日消息千万级以上、需要多分区并行、长保留/大堆积、事务消息或流处理 EOS、完整生态 | **Kafka / RocketMQ** | 磁盘日志、分区并行、独立集群，可靠性上界远高于任何 Redis 部署 |
| 强一致金融链路、消息不许有任何丢失窗口 | **RocketMQ / Kafka + 独立存储** | Stream 的上界 = Redis 持久化上界（4.3），扛不住这种要求 |

**边界重申**：选 Stream 的前提是接受它的两个天花板——内存容量（必须裁剪，而裁剪可能误删未消费消息）与持久化窗口（AOF/复制的固有丢失概率）。这两个天花板 Kafka 以"磁盘 + 多副本"天然越过。

**面试表达模板**：

> Stream 解决的是"Redis 里需要一个轻量可靠队列"的问题：服务端 PEL + XACK + XAUTOCLAIM 给了 at-least-once 的骨架，rax + listpack 让追加和按 ID 范围读都很快。但它有两个绕不开的边界：容量受内存约束必须裁剪，而 7.x 的裁剪不看消费进度；可靠性上界等于 Redis 实例的持久化上界。所以我的判断标准是：万级以下量级、需要与业务数据原子联动，用 Stream 配幂等消费；上了量级或有事务语义要求，老老实实上 Kafka。

---

## 11. 高频追问集

**Q1：`XREADGROUP` 的 `>` 和 `0` 到底差在哪？**
`>` 读组级"从未投递给任何消费者"的新消息，会推进组游标并进 PEL；`0`/具体 ID 只读本消费者名下的 pending 历史，不产生新投递，且此时 `BLOCK`/`NOACK` 被忽略。组里别人的积压不归你读，要用 XAUTOCLAIM 认领。

**Q2：为什么 PEL 必须在服务端？Kafka 不就放在客户端吗？**
服务端记账保证"投递即有账"，消费者崩溃瞬间状态是完整的；Kafka 的 offset 由消费者提交，本质是客户端主动报备，换取的是"消费位置可自由重置"的灵活性。两者是同一条"进度归属"光谱的两端。

**Q3：`MAXLEN ~` 为什么快？代价是什么？**
近似裁剪只回收整棵 rax 节点（整块 listpack 一次 free），精确裁剪可能要拆开节点拣半条（拆 listpack 重组）。代价是可能多留最多一个宏节点量级的条目（默认参数下约百条内）。

**Q4：XAUTOCLAIM 会不会把一条消息同时交给两个消费者？**
不会。认领条件是 idle **大于** min-idle-time，认领成功即把 idle 清零，其他消费者要等它再次 idle 超时才能抢——官方口径是"同一瞬间只有一个消费者能成功认领同一条 pending 消息"。

**Q5：Stream 是 at-least-once 吗？什么情况还会丢？**
机制上是（PEL + 重投），但有两个残余窗口：MAXLEN/MINID 裁剪无视消费进度，可能物理删除未消费消息；节点故障时 AOF/异步复制的固有丢失窗口。官方对 stream 的口径是"支持 at-most-once 与 at-least-once 两种语义"——后者依赖 ack + 幂等的正确使用。

**Q6：XINFO GROUPS 的 lag 为什么有时是 NULL？**
建组/SETID 用了任意 ID，或 last-delivered-id 与顶端之间发生过删除（XDEL/裁剪）——组的逻辑读计数失真。消费追平后自动恢复。监控要把 NULL 当特殊值处理，不能当 0。

**Q7：消费者挂了，Stream 怎么处理？和 Kafka 的 rebalance 有什么不同？**
Stream 没有 rebalance：挂掉的消费者名下 pending 原地不动，等 XAUTOCLAIM 认领。Kafka 由 coordinator 发起 rebalance，把分区整体移交给别的消费者。Stream 无协调但恢复是消息粒度的；Kafka 有协调但 rebalance 期间整组暂停。

**Q8：Cluster 里该用 Pub/Sub 还是分片 Pub/Sub？**
看频率。低频管理类事件全局 Pub/Sub 没问题；高频推送必须分片 Pub/Sub——否则每条消息广播到每个节点，集群总线被放大 N 倍，会拖累 gossip。

**Q9：消息 ID 能乱序写吗？**
不能。显式 ID 必须严格大于顶端 ID，否则报错 "The ID specified in XADD is equal or smaller than the target stream top item"。单调性是范围查询、消费游标、PEL 组织的共同前提。

**Q10：XLEN 和 pending 什么关系？**
XLEN 是消息本体数，pending 是"已投递未确认"的记录数。pending 消息的本体仍在 stream 里、计入 XLEN；被裁剪/XDEL 的消息本体消失但 PEL 记录可能还在（悬空，7.0 起 XAUTOCLAIM 顺带清理）。两个数字独立变化，监控都要看。

---

## 12. 参考资料

- Redis 官方文档：
  - Streams 教程：<https://redis.io/docs/latest/develop/data-types/streams/>（ID 规则、消费组、消息安全）
  - Pub/Sub 与 Sharded Pub/Sub：<https://redis.io/docs/latest/develop/pubsub/>（at-most-once 表述；§6.2 全局广播对比与 §6.3 "forwarded to all nodes in the shard" 引文的出处）
  - 命令页：`XADD`、`XTRIM`（`~` 与 LIMIT）、`XGROUP CREATE`、`XREADGROUP`、`XPENDING`、`XCLAIM`、`XAUTOCLAIM`（6.2.0 引入、7.0 返回格式）、`XINFO GROUPS`（lag 字段）、`XGROUP DELCONSUMER`（pending unclaimable 警示）、`SSUBSCRIBE`/`SPUBLISH`（7.0.0、槽映射与订阅路由；传播范围引文不在命令页，见上一条 develop/pubsub 页）
- Redis 源码（7.4 分支）：`src/t_stream.c`（`streamAppendItem`、`xclaimCommand`、`xpendingCommand`、`approx_trim` 注释、XINFO 字段输出）、`src/rax.h`、`src/server.h`（`stream`/`streamCG`/`streamConsumer`/`streamNACK`）、`src/db.c#signalKeyAsReady`、`src/blocking.c`
- 配置项：`stream-node-max-bytes`（默认 4096）、`stream-node-max-entries`（默认 100）、`appendfsync`
- 内部交叉参考：[Redis 常见面试题总结](summary.md)、[跳表与有序集合深度笔记](skiplist-and-sorted-set.md)、[数据结构与编码全景](data-structures-and-encodings.md)、[Cluster 分片](cluster-and-sharding.md)、[场景设计](scenario-design-cookbook.md)、[Kafka 常见面试题总结](../kafka/summary.md)
- antirez, *Introducing Redis Streams*（2018，设计动机的第一手材料）

---

## 附：一页速记

**结构与 ID**
1. 消息 ID = 毫秒-序号，单调递增；时钟回拨沿用上一条时间；显式 ID 必须大于顶端，默认永远用 `*`。
2. 存储 = rax（键：16 字节大端 ID）+ listpack 宏节点（默认 100 条/4KB，master entry 压缩字段名）。
3. `XLEN` 管本体，`pending` 管投递账，`lag` 管未投递——三个数字独立。

**裁剪**
4. `MAXLEN` 按条数、`MINID` 按 ID（6.2+）；`=` 精确默认，`~` 近似更快（只删整棵 rax 节点），可能多留几十条。
5. 7.x 裁剪不看消费进度——未消费消息可能被裁掉，MAXLEN 预算要覆盖最慢组的积压。

**消费组**
6. `XGROUP CREATE`：`$` 只消费新消息，`0` 连历史一起；`MKSTREAM` 原子建组。
7. `XREADGROUP`：`>` 读组级新消息；`0`/ID 只读自己的 pending 历史（BLOCK/NOACK 被忽略）；单 owner 硬保证。
8. `XACK` 只删账不删本体；`XDEL`/裁剪只删本体不清账（悬空由 XAUTOCLAIM 7.0 自清理）。
9. `XAUTOCLAIM`（6.2+）：idle **大于** min-idle-time 才认领，认领即清零 idle——同一瞬间只有一人能抢到；COUNT 默认 100、扫描上限 ×10；7.0 返回三段（游标/条目/已删除 ID）。
10. `DELCONSUMER` 前必须先认领/ack 名下 pending，否则消息 unclaimable。

**可靠性**
11. at-least-once 三件套：服务端 PEL + XACK + 重投；去重靠业务幂等（消息 ID 重投不变，可做天然幂等键）。
12. 残余丢失两窗口：裁剪误删未消费消息、节点故障持久化/复制窗口——Stream 上界 = Redis 持久化上界。

**消息通道**
13. Pub/Sub = at-most-once：不落盘、无 ack、断线即丢；Cluster 下每条广播到每节点。
14. 分片 Pub/Sub（7.0+）：频道按 key 算法映射槽，只在槽所属分片传播；无通配订阅；一次 SSUBSCRIBE 必须同槽。

**选型一句话**
> 在线通知用 Pub/Sub，Cluster 高频推送用分片 Pub/Sub，轻量可靠队列用 Stream（配幂等与死信），量级、保留与事务语义达标线以上，坚决上 Kafka。

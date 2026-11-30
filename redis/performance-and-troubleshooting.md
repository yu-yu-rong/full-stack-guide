# 性能排障与大 key 治理：延迟去哪了、阻塞清单与定位方法

> 一句话概括：客户端看到的延迟 = 网络 + 排队 + 执行 + 回传四段之和，而 slowlog 只量「执行」这一段——性能排障的核心是把一次慢请求拆回这四段，分别用 LATENCY、slowlog、INFO、/proc 这些工具对号入座，再顺着阻塞清单与大 key / 热 key 治理把单线程的每一个「独占点」逐个消除。

预计阅读时间：大约 65 分钟

所属主题：[Redis 常见面试题总结](summary.md)

本文以 Redis 7.4 为基线；源码锚点用 `文件名#函数名`（如 dict.c#dictScanDefrag、lazyfree.c#freeObjAsync），均对照 [redis/redis 7.4 分支源码](https://github.com/redis/redis/tree/7.4) 或官方文档核实，无法核实的点会明确标注。命令执行模型（事件循环、IO 线程）的细节见 [事件循环与线程模型](event-loop-and-io-threads.md)，持久化与 fork 的机制见 [持久化详解](persistence-rdb-and-aof.md)，过期与淘汰见 [过期删除与内存淘汰](expiration-and-eviction.md)。

---

## 0. 阅读路线

| 读者 | 建议阅读 | 关注点 |
| --- | --- | --- |
| 初级 / 刚接触 Redis | 第 1、2、4 章 | 延迟由哪几段构成、slowlog 怎么看、常见阻塞有哪些 |
| 中级 / 日常运维开发 | 全部，重点 3、5、6 章 | LATENCY 工具链、内存与 swap 排查、大 key 发现与治理 |
| 高级 / 准备面试 | 第 8 章、6.4、7.2、11 章 | SCAN 反向二进制迭代、lazyfree 边界、热 key 一致性代价、追问集 |
| 资深 / 做技术选型 | 第 6.6、7.3、9、10 章 | 拆分与双写方案、内存账本、容量经验值与压测方法 |

目录：

1. 延迟预算模型：客户端看到的延迟去哪了
2. slowlog 与 commandstats：服务端视角的两把尺子
3. LATENCY 子命令族：延迟事件的时间线
4. 阻塞原因全景清单
5. fork 与内存排查：INFO memory、THP、overcommit、swap
6. 大 key 深挖：危害量化、发现手段与治理
7. 热 key 深挖：发现与治理
8. SCAN 原理：反向二进制迭代与遍历保证
9. 内存优化：分配器、编码、压缩与输出缓冲
10. 容量经验值、压测与完整排查流程
11. 高频追问集
12. 参考资料

---

## 1. 延迟预算模型：客户端看到的延迟去哪了

**结论**：客户端测到的一次请求延迟是四段之和——「请求上行网络 + 排队等待 + 命令执行 + 回复下行网络」，而 slowlog 只统计第三段。所以「slowlog 干净但客户端就是慢」不是监控坏了，而是慢在 slowlog 看不见的那三段里。

### 1.1 四段拆解

```mermaid
flowchart LR
    A["客户端发起"] -->|"① 上行网络 RTT<br/>(TCP 传输 + 协议解析)"| B["内核 socket 缓冲"]
    B -->|"② 排队等待<br/>(事件循环 + 单线程独占)"| C["命令执行<br/>(slowlog 只量这一段)"]
    C --> D["输出缓冲"]
    D -->|"③ 回传传输<br/>(序列化写 socket + 客户端反序列化)"| E["客户端收到"]
```

各段的归属与观测点：

| 段 | 谁在耗时 | 典型故障 | 观测点 |
| --- | --- | --- | --- |
| ① 上行网络 | 网络设备、TCP 重传、客户端连接池排队 | 同机房 RTT 抖动、池耗尽等待 | 客户端埋点、`redis-cli --latency`（只测 RTT+空执行） |
| ② 排队等待 | 内核 backlog、单线程被其他事件独占（fork、fsync、过期扫描、淘汰） | 周期性毛刺、突发超时 | LATENCY 事件（第 3 章）、CPU 使用率 |
| ③ 命令执行 | 命令本身的数据结构操作 | 慢命令、大集合读、大 Lua | slowlog、`INFO commandstats` |
| ④ 回传传输 | 输出缓冲 + 网卡带宽 + 客户端反序列化 | 大 value、慢消费者 | `INFO clients` 的 `omem`、网卡监控 |

官方 slowlog 文档对第③段的边界有一句精确表述：

> The execution time does not include I/O operations like talking with the client, just the time needed to execute the command (this is the only stage of command execution where the thread is blocked and cannot serve other requests).

也就是说 slowlog 统计的恰是「单线程被独占、无法服务其他请求」的执行窗口；但 fork（serverCron/beforeSleep 阶段）、AOF fsync 等待、过期扫描同样独占主线程，却**不产生 slowlog 条目**——这是"慢查询日志干净但服务确实卡顿"最重要的结构性原因。

### 1.2 「slowlog 干净但客户端慢」的三类真因

**① 网络与客户端侧**

- RTT 抖动：跨可用区部署、虚拟机争抢、网卡丢包重传。一次 RTT 从 0.3ms 抖到 5ms，所有请求等比变慢，slowlog 一条都没有。
- 连接池排队：客户端池只有 50 个连接而并发 200，请求在客户端侧排队。表现为"整体延迟 = 使用率 × 单请求时间"，且与 Redis 自身负载无关。
- DNS/建连抖动：短连接场景每次请求都要建连，握手耗时全在 slowlog 之外。

确认方法：`redis-cli --latency` 从**与业务客户端相同机房**发起持续探测，与业务侧 P99 对拍；再用 `--intrinsic-latency` 排除宿主机自身的调度噪声。

```bash
# 持续测 RTT（只含 网络往返 + PING 执行，可当网络基线）
redis-cli -h <host> --latency
# 输出示例：min: 120  max: 8432  avg: 316 (9241 samples)
# max 8432us 说明出现过 8ms 毛刺——网络或宿主问题，与命令无关

# 测 redis-cli 所在机器自身的调度延迟（宿主机基线，排除法用）
redis-cli --intrinsic-latency 60
# 输出示例：Max latency so far: 1 microseconds. ... 95 percentile: 12 microseconds
```

**② 排队与单线程阻塞**

事件循环里存在大量「不进 slowlog 但独占主线程」的阶段，按影响排序：

- fork（RDB/AOF 重写/全量同步）：阻塞时长 = 复制页表的时间，见第 5 章；
- AOF fsync 等待：磁盘慢时 `aof-write-pending-fsync` 等事件飙升；
- 过期删除与淘汰扫描：`expire-del`、`expire-cycle` 类事件；
- 输出缓冲堆积：慢消费者让回复滞留，占内存也让事件循环空转。

确认方法：`LATENCY DOCTOR` + `LATENCY EVENT`（第 3 章），配合 `INFO stats` 的 `instantaneous_ops_per_sec` 与 CPU 曲线对齐。

**③ 大结果集传输**

一条 `HGETALL` 返回 100MB：执行段只是遍历字典构造 reply（几十 ms 以内），但把 100MB 序列化并经网卡传给客户端，千兆网卡（125MB/s 理论上限）需要约 1 秒，且这 1 秒**既不在 slowlog 里、还会挤占同实例所有其他请求的带宽**。

确认方法：`INFO commandstats` 里该命令 `usec_per_call` 很小，但客户端实测很大；再看网卡流量曲线与大 key 名单（第 6 章）。

### 1.3 实践：三层延迟对齐

生产上建议同时采集三层数据并定期对齐：客户端 P99（业务视角）→ LATENCY 事件时间线（实例视角）→ slowlog/commandstats（命令视角）。三者错位本身就是诊断信号：客户端高而实例事件正常，查网络与客户端池；实例事件高而 slowlog 干净，查 fork/fsync/过期；slowlog 高，查命令与大 key。

**追问：`--intrinsic-latency` 和 `--latency` 有什么区别？**
前者测的是**运行 redis-cli 的那台机器**自身的进程调度延迟（内核噪声基线），后者测的是「本机到 Redis」的网络往返。排障时先用前者排除宿主因素，再用后者定位网络段，剩下的才轮到 Redis 侧。

---

## 2. slowlog 与 commandstats：服务端视角的两把尺子

**结论**：slowlog 记录单条命令的执行耗时，commandstats 记录每条命令的调用量与平均耗时；两把尺子结合才能回答"哪些命令在消耗单线程"。注意：Redis 7.x 源码下**事务内的每条命令都会被独立计时并独立进 slowlog**，与流传甚广的"只记 EXEC"说法相反（见 2.3）。

### 2.1 配置语义

```conf
slowlog-log-slower-than 10000   # 阈值，单位微秒。默认 10000 = 10ms
                                # 0 = 记录所有命令（仅调试）；-1 = 关闭
slowlog-max-len 128             # 内存中最多保留 128 条，满后 FIFO 淘汰最旧
```

两者均为 Redis 7.4 默认值（config.c 中 `slowlog-log-slower-than` 默认 10000、`slowlog-max-len` 默认 128）。要点：

- slowlog 是**固定长度的内存队列**，不落盘、重启清空，内存开销可控；
- 默认阈值 10ms 偏宽松：如果业务 P99 目标是 5ms，10ms 的阈值会让你看不到正在累积的长尾，建议设为目标延迟的 1/5 ~ 1/10（如 1000~2000µs）；
- 阈值设 0 会记录所有命令，配合较小的 `slowlog-max-len` 可临时做"命令画像"，但注意它本身也消耗主线程。

### 2.2 读取与解读

```bash
redis-cli slowlog len        # (integer) 12
redis-cli slowlog get 2
```

```text
1) 1) (integer) 14                  # 条目 ID（递增，可用于判断新增）
   2) (integer) 1764488640          # UNIX 时间戳
   3) (integer) 35102               # 执行耗时，微秒
   4) 1) "HGETALL"                  # 命令与参数（过长的参数会被截断）
      2) "user:1001:cart"
   5) "127.0.0.1:51234"             # 客户端地址
   6) "cart-service"                # 客户端名（CLIENT SETNAME 设置，可选）
```

解读要领：先看第 3 字段量级（几十 µs 是噪声，几 ms 以上才值得追）；再看命令类型（`HGETALL`/`SMEMBERS`/`KEYS`/`EVAL` 高频出现基本可断定大 key 或误用）；`SLOWLOG RESET` 清空后观察一段时间，能拿到"当前流量下的真实慢命令"快照。

### 2.3 事务与 Lua 的记录口径（7.4 源码行为）

这是一个常见口径冲突点，直接看源码：

- multi.c#execCommand：交互式客户端执行 `EXEC` 时，对事务内每条命令调用 `call(c, CMD_CALL_FULL)`；`CMD_CALL_FULL` 包含 slowlog 与统计上报。
- server.c#call：每条命令结束时按自己的执行时长调用 `slowlogPushCurrentCommand`（该函数内做 `CMD_SKIP_SLOWLOG` 门控，真正落库的是 slowlog.c#slowlogPushEntryIfNeeded）。
- `EXEC` 在 commands/exec.json 中声明了 `SKIP_SLOWLOG` 标志：它**不进 slowlog**，但覆盖整个事务的总耗时仍计入 `INFO commandstats` 的 `cmdstat_exec` 与 LATENCY 统计。

因此 7.x 的实际行为是：**事务内每条慢命令单独产生 slowlog 条目；`EXEC` 自身因 `SKIP_SLOWLOG` 不产生条目**。很多资料（包括本库 summary.md 的旧表述）说"slowlog 只记 EXEC 不记事务内单条命令"，恰好把方向说反了——AOF 重放路径（`CLIENT_ID_AOF`）走 `CMD_CALL_NONE` 不记录，仅此例外。需要定位事务内的慢命令时，直接看事务内单条命令的 slowlog 条目即可。

Lua 与之类似：`EVAL`/`EVALSHA` 作为一条命令整体计时，脚本内 `redis.call` 不单独记录——所以"大 Lua"在 slowlog 里是一条大记录，定位脚本慢仍要靠代码审查与拆分（阻塞清单见第 4 章）。

### 2.4 INFO commandstats：按命令找热点

```bash
redis-cli info commandstats
```

```text
# Commandstats
cmdstat_get:calls=1284901,usec=39124561,usec_per_call=30.5
cmdstat_hgetall:calls=21037,usec=15893104,usec_per_call=755.4
cmdstat_set:calls=902114,usec=15420114,usec_per_call=17.1
cmdstat_scan:calls=35,usec=9142002,usec_per_call=261200.1
```

字段含义（server.c#call 中累计：`real_cmd->calls++`、`real_cmd->microseconds += c->duration`）：

| 字段 | 含义 | 用法 |
| --- | --- | --- |
| `calls` | 自启动/重置以来调用次数 | 乘采样间隔 ≈ QPS |
| `usec` | 总执行耗时（微秒） | `usec / 间隔秒数` ≈ 该命令占单线程的时间份额 |
| `usec_per_call` | 平均单次耗时 | 平均小不代表无长尾，配合 slowlog 与 LATENCY HISTOGRAM |

实用判据：**`usec` 总量排序**找"吃单线程最多"的命令，**`usec_per_call` 排序**找"单次最贵"的命令。上例中 `scan` 平均 261ms——说明有人在用大 COUNT 扫全库，即使频率低也会周期性阻塞。Redis 7.0 起还有按命令的 P99 分位数据：`LATENCY HISTOGRAM get`（或 `INFO latencystats`，受 `latency-tracking` 配置控制，默认开启），比平均值更能反映长尾。

### 2.5 边界与代价

- slowlog/commandstats 都只覆盖「执行」段，第 1 章的其余三段完全不可见；
- 统计对象是 `real_cmd`：被重写的命令（如 `EXPIRE` 的集合版）会归到实际执行者名下；
- 被阻塞（如 `BLPOP`）的命令在解除阻塞时才记录，时长包含等待期——看到 `BLPOP` 大耗时不代表阻塞了别人。

---

## 3. LATENCY 子命令族：延迟事件的时间线

**结论**：LATENCY 监控框架以「事件」为单位记录主线程被独占的时间样本，正好补上 slowlog 看不见的第②段；把 `latency-monitor-threshold` 打开并定期跑 `LATENCY DOCTOR`，是排查周期性毛刺的第一入口。

### 3.1 开启与子命令

```conf
latency-monitor-threshold 10   # 毫秒；默认 0 = 完全关闭。建议按业务 P99 目标的 1~2 倍设置
```

事件耗时超过阈值即记录一个样本；每个事件保留最多 160 个样本的环形时间序列（官方文档口径）。子命令族：

| 子命令 | 作用 | 典型用法 |
| --- | --- | --- |
| `LATENCY EVENT` | 列出当前有哪些事件发生过 | 先看全貌 |
| `LATENCY HISTORY <event>` | 某事件的 (时间戳, 最大延迟) 历史 | 定位毛刺时间点 |
| `LATENCY GRAPH <event>` | ASCII 火花图 | 人眼快速看周期性 |
| `LATENCY LATEST` | 各事件最近一次超阈值记录 | 告警接入 |
| `LATENCY DOCTOR` | 汇总分析 + 修复建议（含 THP、fork 等） | 排障第一步 |
| `LATENCY RESET [event]` | 清空样本 | 复测 |
| `LATENCY HISTOGRAM [command]` | 7.0+ 按命令的 P50/P99/P99.9 | 命令长尾分析 |

```bash
127.0.0.1:6379> LATENCY HISTORY fork
1) 1) (integer) 1764488640      # 时间戳
   2) (integer) 38              # 该事件本次持续毫秒数
2) 1) (integer) 1764488990
   2) (integer) 41
```

### 3.2 常见事件名（7.4 源码核验）

以下为常见事件名，均逐一对照过 7.4 源码中的 `latencyAddSampleIfNeeded` / `latencyAddSample` 调用点：

| 事件名 | 触发点 | 典型含义 |
| --- | --- | --- |
| `command` | server.c#call | 非 FAST 命令的执行耗时（超过阈值才记） |
| `fast-command` | server.c#call | `CMD_FAST` 标记的命令（GET/SET/PING 等） |
| `fork` | rdb.c / aof.c / replication.c 的 fork 点 | RDB 保存、AOF 重写、全量同步的 fork 阻塞 |
| `aof-fsync-always` | aof.c | `appendfsync always` 策略下每命令 fsync 耗时 |
| `aof-write-pending-fsync` | aof.c | 后台 fsync 未完成，写 AOF 被拖延 |
| `aof-write-active-child` | aof.c | 有重写子进程时写 AOF（磁盘 IO 争抢） |
| `aof-write-alone` | aof.c | 无子进程时写 AOF |
| `aof-write` | aof.c | AOF 写盘总耗时 |
| `aof-fstat` | aof.c | AOF 文件 fstat 阻塞 |
| `aof-rename` | aof.c | 重写完成后 rename 替换文件 |
| `expire-del` | db.c#deleteExpiredKeyAndPropagate | 单个过期 key 的删除耗时 |
| `expire-cycle` | expire.c#activeExpireCycle | 主动过期扫描单轮耗时 |
| `eviction-del` | evict.c | 单个 key 淘汰删除耗时 |
| `eviction-lazyfree` | evict.c | 淘汰对象走异步释放的耗时 |
| `eviction-cycle` | evict.c | 淘汰扫描单轮耗时 |
| `rdb-unlink-temp-file` | rdb.c | 删除 RDB 临时文件 |
| `active-defrag-cycle` | defrag.c | 主动碎片整理的周期耗时 |
| `while-blocked-cron` | server.c | 阻塞客户端处理期间的 cron 耗时 |
| `command-unblocking` | blocked.c | 被阻塞命令解除后回包耗时 |

两点更正说明（针对网上常见笔误）：不存在名为 `rdb-uname-keep` 的事件，对应真实事件是 `rdb-unlink-temp-file`；`aof-rewrite-diff-write` 只出现在 latency.c 的 DOCTOR 遗留分析分支，7.4 无对应采样点，判断 AOF 重写期间的增量写入延迟请看 `aof-write-*` 族事件。

### 3.3 LATENCY DOCTOR 解读示例

```text
$ redis-cli latency doctor
Dave, I have observed latency spikes in this Redis instance.
...
==> fast-command: 5 latency spikes (average 168ms, worst 291ms)
    ... Your current VirtualMemory configuration ... you should check the
    transparent huge pages ... 'echo never > /sys/kernel/mm/transparent_hugepage/enabled'
```

DOCTOR 的输出会直接点名常见根因（THP 开启、fork 频率、AOF fsync 慢、swap），是"零成本"的诊断入口；但它只能看到**事件级**信息，定位到具体命令仍要回到 slowlog/commandstats。

### 3.4 边界与代价

- 事件采样只在主线程内进行，IO 线程与客户端侧完全不可见；
- threshold 设得极低（如 1ms）会产生大量样本与噪音，建议与业务 SLO 对齐；
- 样本是环形覆盖的，告警要做持续采集而不是事后去查。

---

## 4. 阻塞原因全景清单

**结论**：单线程模型下，"阻塞"的一切来源都可以归为三类——命令自身耗时、事件循环里的辅助阶段（fork/fsync/过期/淘汰）、外部资源（内存/磁盘/网络/连接）。下面这张表是排障时的"对号入座"清单，每条给出现象、确认命令与处理。

| # | 阻塞原因 | 典型现象 | 确认命令 / 指标 | 处理 |
| --- | --- | --- | --- | --- |
| 1 | `KEYS *` / `FLUSHALL SYNC` | 瞬时 CPU 100%，全实例请求超时 | slowlog 见 `KEYS`；`LATENCY HISTOGRAM command` | 禁用/重命名 KEYS；`FLUSHALL ASYNC`；用 SCAN（第 8 章） |
| 2 | 大 key 同步 DEL | 某次删除后短时全局卡顿 | slowlog 见大 `DEL`；`MEMORY USAGE` 前后差 | `UNLINK`、`lazyfree-lazy-user-del`（6.4） |
| 3 | 大集合读（`HGETALL`/`SMEMBERS`/`LRANGE 0 -1`） | 单请求几十 ms~秒级，网卡流量尖峰 | slowlog + commandstats `usec_per_call` | `HSCAN` 分批；拆 key；只取所需字段（6.6） |
| 4 | fork（RDB/AOF 重写/全量同步） | 周期性毫秒级毛刺，与持久化周期对齐 | `LATENCY HISTORY fork`、`INFO persistence` 的 `latest_fork_usec` | 控制单实例内存、关 THP、错峰持久化（第 5 章、持久化详解） |
| 5 | AOF `always` / 磁盘慢 | 写 QPS 上不去，毛刺与磁盘 IO 对齐 | `LATENCY HISTORY aof-fsync-always`、`aof_delayed_fsync`（INFO persistence） | 改 `everysec`；`no-appendfsync-on-rewrite yes`；换更快的盘 |
| 6 | 大 Lua / 长脚本 | 脚本期间全实例无响应 | slowlog 见大 `EVAL` | 拆脚本；避免循环内大集合操作；`busy-reply-threshold` 只能探测不能解决 |
| 7 | 内存满触发淘汰/写 OOM | 延迟抖动 + 写命令报 OOM | `INFO stats` 的 `evicted_keys` 增长 | 扩容、调 `maxmemory` 告警、检查大 key（过期删除与内存淘汰） |
| 8 | swap | 延迟从 µs 级跳到 10ms~秒级 | `mem_fragmentation_ratio < 1`；`/proc/<pid>/status` 的 `VmSwap` | 关 swap 或 `vm.swappiness=1`；排查内存超卖（5.4） |
| 9 | maxclients 拒连 | 客户端间歇报连接错误 | `INFO stats` 的 `rejected_connections` | 连接池治理；调 `maxclients`；查连接泄漏 |
| 10 | 网卡带宽打满 / 大 value | 吞吐上不去但 CPU 不高，`omem` 堆积 | 网卡监控、`INFO clients` 的 `client list omem` | value 压缩、拆分、升级带宽（第 9 章） |
| 11 | 过期风暴 | 大量 key 同一时刻过期，CPU 尖峰 | `expired_keys` 突增、`LATENCY HISTORY expire-del` | TTL 加随机抖动；调大 `hz`/`active-expire-effort`（过期删除与内存淘汰） |
| 12 | 时钟跳变 | 过期行为异常（批量"提前过期"或长时间不淘汰） | 对比系统时间与 NTP 日志 | NTP 用 slew 平滑校时；避免跳变式对时 |

前 6 条本质相同：**一条长任务独占了单线程**，其余命令只能排队；后 6 条是资源层面的"整体变慢"。实战中最常见的是 1、2、4、8 四条的组合——先用 LATENCY 事件定位毛刺时间点，再对着这张表逐条确认。

**追问：为什么这些阻塞大多不出现在 slowlog？**
slowlog 只挂在 `call()`（命令执行）路径上；fork 发生在 serverCron/beforeSleep，fsync 等待发生在 IO 层，淘汰扫描在 cron 里——它们都绕过了 slowlog 的埋点，却同样独占主线程。这正是 LATENCY 事件框架存在的意义（第 3 章）。

---

## 5. fork 与内存排查：INFO memory、THP、overcommit、swap

**结论**：`INFO memory` 的黄金组合是 `used_memory`（逻辑用量）、`used_memory_rss`（物理占用）与两者的比值；比值 >1.5 是碎片，<1 是 swap，两个都要人命。fork 的阻塞时长与实例内存近似线性，`latest_fork_usec` 是唯一权威观测点。

### 5.1 INFO memory 关键字段

```text
# Memory
used_memory:1073741824        # 分配器视角：Redis 自己申请的总字节数
used_memory_rss:1288490188    # OS 视角：进程驻留物理内存（含碎片与元数据）
mem_fragmentation_ratio:1.20  # = used_memory_rss / used_memory
allocator_frag_ratio:1.08     # jemalloc 视角的碎片率（7.x 新口径，更精确）
mem_not_counted_for_evict:... # AOF 缓冲、副本输出缓冲等不计入 maxmemory 的部分
lazyfree_pending_objects:0    # 正在后台线程排队释放的对象数
mem_allocator:jemalloc-5.3.0
```

| 字段 | 健康区间 | 异常含义 |
| --- | --- | --- |
| `mem_fragmentation_ratio` | 1.0 ~ 1.5 | \>1.5 碎片严重（可评估 activedefrag）；**<1 说明有页被换出到 swap，立即处理** |
| `allocator_frag_ratio` | 接近 1 | 指向 jemalloc 尺寸类浪费，优化 value 尺寸（第 9 章） |
| `mem_not_counted_for_evict` | 远小于 maxmemory | 过大说明输出缓冲/AOF 缓冲失控，实际内存可能超 maxmemory |
| `lazyfree_pending_objects` | 短暂 >0 正常 | 持续巨大说明异步释放速度跟不上删除速度 |

fork 的权威观测在另一段：`INFO persistence` 的 `latest_fork_usec`（server.c#genRedisInfoString 中输出），记录最近一次 fork 的微秒耗时。经验量级：10GB 实例在普通机器上 fork 约 10~100ms（与页表大小正相关，近似线性于内存），毫秒级毛刺都来自这里。

### 5.2 THP：必须关闭的"透明大页"

**结论**：THP 让 fork 后的写时复制粒度从 4KB 变成 2MB，COW 内存放大与毛刺都会恶化，Redis 官方明确要求关闭。

```bash
cat /sys/kernel/mm/transparent_hugepage/enabled
# [always] madvise never   ← 方括号在 always 上就是开启状态，需要处理
echo never > /sys/kernel/mm/transparent_hugepage/enabled   # 或 madvise，按官方建议
```

确认手段：`LATENCY DOCTOR` 会直接点名 THP 问题；fork 毛刺幅度与 COW 页数异常增大也常与它有关。

### 5.3 vm.overcommit_memory=1 的原因

RDB/AOF 重写的子进程要按**父进程的全部地址空间**预留虚拟内存（实际写入靠 COW，物理内存远小于此）。若 `vm.overcommit_memory` 为 0（启发式）或 2（严格），内存紧张时 fork 会直接失败，表现为：

```text
BGSAVE 失败日志：BGSAVE failed: Cannot allocate memory
```

官方修复方式：

```bash
sysctl vm.overcommit_memory=1        # 允许超额提交虚拟内存
echo "vm.overcommit_memory = 1" >> /etc/sysctl.conf
```

代价是放宽了整机 overcommit 保护，需要靠 `maxmemory` 与宿主内存余量自己兜底——这也是"maxmemory 只设系统内存 70~80%"的原因之一（10.1）。

### 5.4 swap 的确认路径

redis-cli 侧：

```bash
redis-cli info memory | grep mem_fragmentation_ratio
# mem_fragmentation_ratio:0.86   ← < 1，几乎必有页被换出
```

/proc 侧（进程级确凿证据）：

```bash
grep VmSwap /proc/$(pgrep redis-server)/status
# VmSwap:  2043548 kB   ← 约 2GB 被换出
```

处理顺序：先定位谁吃掉了内存（`maxmemory` 超卖、`mem_not_counted_for_evict` 失控、宿主上其他进程），再决定是扩内存、限流还是 `vm.swappiness=1`（尽量不换出但保留兜底）；多数生产规范直接禁用实例所在宿主的 swap。延迟表现是断崖式的：换出的页一旦被访问，单次缺页就要 100µs~ms 级磁盘 IO。

---

## 6. 大 key 深挖：危害量化、发现手段与治理

**结论**：大 key 的所有危害都来自一个事实——**单个 key 的数据量没有上限，而处理它的成本（网络、释放、迁移、持久化）全部落在单线程/单分片上**。治理顺序是：先量化危害，再发现，然后按"删得动、拆得开"两条线处理。

### 6.1 定义与危害量化

经验阈值（与 summary.md 口径一致）：string > 10KB，或集合类型元素数 > 5000 即按大 key 对待；绝对标准是没有——**任何让单次操作进入毫秒级的 key 都算**。

| 危害 | 量化方式 | 说明 |
| --- | --- | --- |
| 网络阻塞 | value 大小 ÷ 带宽：100MB @ 1Gbps ≈ 0.8s | 传输段不在 slowlog 里（第 1 章），却挤占全实例带宽 |
| 同步 DEL 阻塞 | 阻塞 ≈ 元素数 × 单次 free 成本（几十 ns/次经验值）：百万级元素可达百 ms | 释放 N 个 dictEntry/对象的循环在主线程同步执行（见 6.4 边界） |
| 迁移放大 | Cluster 槽迁移单 key 序列化 + 传输，几 GB 的 key 迁移会卡住迁移通道 | 扩缩容时表现为 ASK 重定向风暴 |
| 持久化放大 | RDB 写盘量、AOF 重写命令体积、COW 页数都随大 key 增长 | 与 fork 毛刺叠加（第 5 章） |
| 热点放大 | 大 key 往往同时是热 key，读放大 = QPS × value 大小 | 见第 7 章 |

### 6.2 `redis-cli --bigkeys`：原理与偏差

**结论**：`--bigkeys` 是一次 **SCAN 全量遍历**（不是统计抽样），对每个 key 多发一条 size 命令，按类型记录"元素数最大"的 key 与平均值——它找的是**复杂度最大的 key，不是内存最大的 key**。

redis-cli.c#findBigKeys 的工作方式：`SCAN` 游标循环遍历整个 keyspace → 每个键 `TYPE` 后按类型发 size 命令（redis-cli.c#getKeySizes：string 用 `STRLEN`，list 用 `LLEN`，hash 用 `HLEN`，set 用 `SCARD`，zset 用 `ZCARD`，stream 用 `XLEN`）→ 每类型维护最大值与总和。`--pattern` 可过滤前缀，`-i 0.1` 每 100 次 SCAN 睡 0.1s 限速，`--count`（默认 10）调 SCAN 每次遍历的桶数。

```text
$ redis-cli --bigkeys

# Scanning the entire keyspace to find biggest keys as well as
# average sizes per key type.  You can use -i 0.1 to sleep 0.1 sec
# per 100 SCAN commands (not usually needed).

[00.00%] Biggest string found so far '"config:all"' with 103061 bytes
[00.15%] Biggest set    found so far '"uv:20260101"' with 812345 elements
[00.62%] Biggest hash   found so far '"user:1001:cart"' with 120386 fields
...
-------- summary -------
Sampled 3421004 keys in the keyspace!
Total key length in bytes is 88234102 (avg len 25.79)

Biggest   string found '"config:all"' has 103061 bytes
Biggest      set found '"uv:20260101"' has 812345 members
Biggest     hash found '"user:1001:cart"' has 120386 fields

506112 strings with 10203 bytes (99.99% of keys, avg size 20.16)
...
```

必须知道的四个偏差：

1. **按元素数排序，不按内存**：8 万元素 × 1KB 的 hash 元素数可能比 30 万元素的 set 少，但内存是它的十几倍——`--bigkeys` 可能完全漏掉后者；
2. **string 用 STRLEN**：只反映 value 长度，不含分配器开销（要看内存用 `--memkeys`）；
3. **遍历期间的竞态**：key 在 SCAN 与 TYPE/SIZE 之间消失会被跳过（redis-cli.c#getKeySizes 里对失败回复打印 Warning 后置 0），结论是"近似快照"；
4. **对线上有压力**：每个 key 多一次往返，建议从从节点跑并加 `-i` 限速。

### 6.3 `--memkeys` 与 MEMORY USAGE

`--memkeys` 同样是全量 SCAN，但对每个 key 执行 `MEMORY USAGE`（redis-cli.c#getKeySizes，memkeys 分支），按字节找最大；`--memkeys-samples <n>` 控制 MEMORY USAGE 的采样深度（不传时 `-1`，用服务端默认值）。该选项在 7.4 源码中已存在；其具体引入版本号**未验证**（常见于较新的 redis-cli 发行版，以你实际版本的 `redis-cli --help` 为准）。7.4 还新增了 `--keystats`（bigkeys + memkeys 合体，附内存直方图）。

MEMORY USAGE 的语义直接看源码（object.c 的 `MEMORY USAGE` help 与实现）：

> Nested values are sampled up to <count> times (default: 5, 0 means sample all).

```bash
redis-cli memory usage user:1001:cart            # 默认 SAMPLES 5，近似值
redis-cli memory usage user:1001:cart SAMPLES 0  # 精确：遍历全部嵌套元素
```

返回值 = key 的 sds + value 对象 + dictEntry 开销（object.c：`usage += sdsZmallocSize(...); usage += dictEntryMemUsage()`）。采样逻辑是外推：抽 5 个元素算平均，再乘元素总数——所以集合元素大小**方差大**时，SAMPLES 5 可能偏差显著，精确审计一律 `SAMPLES 0`（代价是与元素数成正比的时间）。

**SCAN 自查脚本**（内存 Top-N，替代 --memkeys 的可定制版）：

```bash
redis-cli --scan --pattern 'user:*' | while read key; do
  echo "$(redis-cli memory usage "$key" SAMPLES 0) $key"
done | sort -rn | head -20
```

量大时用 pipeline 版（python + redis-py，`scan_iter` 游标循环 + `memory_usage`），并只在从节点执行。

### 6.4 DEL vs UNLINK：异步释放的边界

**结论**：`UNLINK` 不是无条件异步——只有"释放工作量 > 64 且对象非共享"时才丢给后台线程，其余情况与 DEL 一样同步释放。

源码路径（db.c）：`unlinkCommand` → `dbAsyncDelete` → `dbGenericDelete(async=1)` → 先把 key 从字典摘除并**只释放 key 与字典槽位**（这一步恒快），value 的释放交给 lazyfree.c#freeObjAsync：

```c
size_t free_effort = lazyfreeGetFreeEffort(key,obj,dbid);
/* Note that if the object is shared, to reclaim it now it is
 * not possible. ... */
if (free_effort > LAZYFREE_THRESHOLD && obj->refcount == 1) {
    atomicIncr(lazyfree_objects,1);
    bioCreateLazyFreeJob(lazyfreeFreeObject,1,obj);   // 丢给 bio 线程
} else {
    decrRefCount(obj);                                // 同步释放
}
```

`lazyfreeGetFreeEffort`（lazyfree.c）按编码计算"释放工作量"：

| 对象 | effort | 是否容易被异步 |
| --- | --- | --- |
| list（quicklist） | 节点数 `ql->len` | 大 list 是 |
| set / hash（hashtable） | `dictSize` | 大集合是 |
| zset（skiplist） | 跳表长度 | 大 zset 是 |
| stream | 宏节点数 + 消费组 PEL 估算 | 大 stream 是 |
| **其余全部（string、listpack/intset 等紧凑编码）** | 1（单次分配） | **永远同步**——单个大 string 只需一次 free，本来就不慢 |

两个重要的边界：

- **共享对象不能异步释放**：`obj->refcount == 1` 不满足时走同步 `decrRefCount`（源码注释明确："if the object is shared, to reclaim it now it is not possible"）。共享对象（如整数 0~9999、被 `incrRefCount` 临时保护的值）释放一个引用并不真正释放内存；
- **`lazyfreeLazyUnload` 在 Redis 7.4 源码中不存在**——一些资料引用的这个函数名是错的。异步清库的真实路径是：`FLUSHALL ASYNC` → db.c#emptyDbStructure → lazyfree.c#emptyDbAsync，把整个 keyspace 的 kvstore 换成新的空表、旧表整体丢给 bio 线程释放。

### 6.5 lazyfree 配置族

五项配置（config.c，7.4 默认**全部关闭**）：

| 配置 | 作用范围 | 建议 |
| --- | --- | --- |
| `lazyfree-lazy-user-del yes` | `DEL` 表现等同 `UNLINK` | 常开，业务无感 |
| `lazyfree-lazy-expire yes` | 过期删除走异步（db.c#deleteExpiredKeyAndPropagate 按 `lazyfree_lazy_expire` 分支） | 有大量 TTL key 的场景开 |
| `lazyfree-lazy-server-del yes` | `RENAME`、`SUNIONSTORE` 等命令的**隐式**删除 | 常开 |
| `lazyfree-lazy-eviction yes` | 内存淘汰走异步 | **谨慎**：内存已满时异步释放会让内存压力更持久，官方文档有明确警告 |
| `lazyfree-lazy-user-flush yes` | 无参 `FLUSHALL/FLUSHDB` 默认按 ASYNC | 常开（等价于显式 ASYNC） |

代价统一：释放被延后，观察 `INFO memory` 的 `lazyfree_pending_objects`（排队待释放）与 `lazyfreed_objects`（累计已异步释放）两个指标确认后台消化速度；内存紧张 + 高删除速率的组合下，异步反而放大压力。

### 6.6 拆分方案与迁移期双写

**结论**：治理大 key 的根本原则是"不要让单个 key 承载无上限的数据"，拆分要选好分片键，迁移要走"双写 → 校验 → 切读 → 下线"四步。

| 原结构 | 拆分方案 | 要点 |
| --- | --- | --- |
| 大 hash（如购物车 10 万字段） | 按**字段**哈希到 N 个子 key：`cart:{uid}:h<crc16(field) % 100>` | 读单字段需一次额外取模定位；`HGETALL` 变成 N 次请求（用 pipeline） |
| 大 list（如时间线） | 按**批次/时间**分片：`timeline:{uid}:202601`、`:202602` | 天然支持冷热分离与过期 |
| 大 set（如亿级去重） | 位图（有界整数）或按成员哈希分片 | 优先改数据模型而非硬拆 |
| 大 string（如整包配置） | 按业务键拆字段，或压缩后存储 | 见第 9 章 |
| 大 zset（如全服排行榜） | 按榜单维度/时间窗拆 key | 深分页用 rank 跳转（见跳表专题） |

迁移期双写流程：

1. **双写**：新逻辑同时写旧结构与新分片（写新失败要告警但不阻塞主流程）；
2. **回填**：低峰期 SCAN 旧结构批量写入分片（注意用 `SAMPLES 0` 核对内存与元素数）；
3. **校验**：抽样比对新旧读取结果，元素数一致；
4. **切读**：灰度切流量到新结构，观察延迟；
5. **下线**：全量后 `UNLINK` 旧结构（大 key 用 UNLINK，见 6.4）。

期间的一致性窗口靠第 4 步的灰度 + 可回滚（新结构写失败自动回退读旧）兜底。

**追问：`HGETALL` 100 万字段到底会卡多久？**
执行段本身是 O(N) 的字典遍历 + 回复构造，可达百 ms 级；且回复体积可达几十 MB，继续叠加第①④段。它同时命中"慢命令、大结果、带宽"三个问题，是 slowlog 里最该被 ban 的命令之一。

---

## 7. 热 key 深挖：发现与治理

**结论**：热 key 是"把全实例的流量集中到单分片单核"的问题，发现靠 LFU 计数或客户端埋点，治理的性价比排序是：本地缓存 > 多副本拆分 > 读写分离 > 限流降级兜底。

### 7.1 危害

单 key QPS 10 万、value 2KB，就是单分片 200MB/s 的纯出口流量 + 10 万次/s 的同一条命令执行——CPU 与网卡都在这一个小 key 上排队，Cluster 下还会因为单槽位让"分片扩容"完全失效。它与大 key 独立：1KB 的计数器一样可以烫手。

### 7.2 发现手段

**① `redis-cli --hotkeys`（依赖 LFU）**

原理（redis-cli.c#findHotKeys / getKeyFreqs）：SCAN 全量遍历，对每个 key 执行 `OBJECT FREQ` 取 LFU 访问计数，用类似淘汰池的方式维护 Top-16（`HOTKEYS_SAMPLE 16`）。**前提是 `maxmemory-policy` 为 `*lfu` 系列**：LFU 关闭时不维护访问计数，`OBJECT FREQ` 返回错误，redis-cli 直接打印错误退出：

```text
$ redis-cli --hotkeys
Error: An LFU maxmemory policy is not selected, access frequency not tracked.
...
```

要注意的偏差：LFU 计数是 8bit 对数计数器（255 封顶、概率递增），**只反映访问频率的相对高低，不反映 QPS 与流量**；两个 10 万 QPS 的 key 计数可能都是 255。它适合找"哪些 key 更热"，不适合回答"到底多热"。

**② MONITOR 采样的危险**

`MONITOR` 会把**所有命令实时回显**给观察端，大流量下服务端要为每个命令多一份序列化与分发送代，观察端消费不动会反压服务端——"为了找热 key 把实例打挂"是真实发生过的事故。只允许在低峰、短时、确认流量可控时使用。

**③ 客户端/代理层埋点（最准确）**

在 SDK 或代理层按 key 维度统计 QPS 并上报，成本极低且不占 Redis 资源，还能拿到"访问的字节量"。生产规范建议默认埋点，而不是等出事再找。

### 7.3 治理方案对比

| 方案 | 做法 | 一致性代价 | 适用 |
| --- | --- | --- | --- |
| **本地缓存** | JVM 内 Caffeine，短 TTL（100ms~1s），热点 key 前置拦截 | 短暂陈旧；多实例各自缓存 | **首选**，绝大多数热 key 场景 |
| key 多副本 | 写扩散 N 份 `hotkey:{0..N-1}`，读随机一份 | 读可能拿到旧副本；写放大 N 倍；副本间短暂不一致 | 读极多写极少（配置、秒杀库存快照） |
| 读写分离 | 从节点分担读流量 | 主从延迟（异步复制） | 读多写少、可容忍秒级陈旧 |
| 限流/降级 | 超过阈值直接返回兜底值 | 可用性优先 | 永远要有的最后一道防线 |

多副本的写扩散细节：写时要么"全量覆盖 N 份"（一致但写放大），要么"写主份 + 异步同步副本"（一致性与写放大折中，但引入延迟）。对秒杀库存这类"读到的数字允许略旧"的场景，多副本 + 随机读是经典解法；对余额这类强一致字段，多副本是错误答案——直接本地缓存都不该开。

---

## 8. SCAN 原理：反向二进制迭代与遍历保证

**结论**：SCAN 用「反向二进制迭代」保证一个无状态游标在字典扩缩容期间不漏掉遍历开始后一直存在的 key——代价是可能重复返回，且 COUNT 是"遍历桶数"而不是"返回条数"。这是 Redis 面试的最高频考点之一。

### 8.1 为什么不能"边遍历边随便增删"

Redis 的字典大小是 2 的幂，key 的桶位置 = `hash(key) & (size-1)`——**扩缩容会改变绝大多数 key 的桶位置**。如果客户端按"低位递增"的朴素方式遍历（0,1,2,3...），扩容后：

- 已遍历的桶（如 5）会分裂成 5 和 13 两个新桶，其中 13 号桶从未被访问过，落在里面的 key 全漏；
- 而游标本身是无状态的（每次调用只传一个整数），服务端无法"记住"遍历进度，必须靠游标自身编码出不依赖当前表大小的顺序。

### 8.2 反向二进制迭代：从高位向低位增长

解法（dict.c#dictScanDefrag，算法出自 Pieter Noordhuis；注意 7.4 中 `dictScan` 实现在 **dict.c**，db.c 里的 `scanGenericCommand` 是 SCAN 命令的调用方——不少资料把它标注为 db.c#dictScan，以 7.4 源码为准应引用 dict.c）：

```c
/* Set unmasked bits so incrementing the reversed cursor
 * operates on the masked bits */
v |= ~m0;          /* 把掩码以上的高位全部置 1 */
v = rev(v);        /* 整字反转：高位变低位 */
v++;               /* 现在 +1 是在"低位"上递增 */
v = rev(v);        /* 反转回来 */
```

直觉：普通 +1 是从**低位**向**高位**进位，扩容（掩码变长）会破坏这种进位的连续性；而「反转 → +1 → 反转」等价于**从高位向低位进位**。高位进位的好处：

- **扩容**：已访问过的桶，其所有"高位扩展"都不会再被访问（新桶的低位组合与已访问的完全一致），且新增的高位组合会在后续自然被遍历到——无需回头重扫；
- **缩容**：掩码缩短后，被合并掉的桶一定属于"高位组合已完整访问过"的区域，不会漏。

### 8.3 八槽小字典完整示例

字典大小 8（掩码 111），从游标 0 开始，每步访问的桶与游标序列：

| 步骤 | 游标（二进制） | 访问桶 | 下一步（反向 +1 后） |
| --- | --- | --- | --- |
| 1 | 000 | 桶 0 | 100（4） |
| 2 | 100 | 桶 4 | 010（2） |
| 3 | 010 | 桶 2 | 110（6） |
| 4 | 110 | 桶 6 | 001（1） |
| 5 | 001 | 桶 1 | 101（5） |
| 6 | 101 | 桶 5 | 011（3） |
| 7 | 011 | 桶 3 | 111（7） |
| 8 | 111 | 桶 7 | 000（结束） |

游标序列 `0 → 4 → 2 → 6 → 1 → 5 → 3 → 7 → 0`，正是"最高位先翻转"的顺序。看起来乱，但把三位二进制竖着看：第 1 步翻转最高位，第 2 步翻转次高位……**高位以 2 的幂节奏穷举所有组合**。

扩容演示（8 → 16，遍历进行到游标 6 时扩容完成）：4 位掩码下的后续序列是 `1 → 9 → 5 → 13 → 3 → 11 → 7 → 15 → 0`。注意 1 的所有高位扩展（1 和 9）被连续访问——旧表 1 号桶的 key 分裂到新表 1/9 两个桶，恰好都被覆盖；而已访问过的 `0,4,2,6` 的扩展（如 8、12、14）因为低位组合已穷举过而永远不会重复访问。这就是"扩容不漏、不重扫"的直观证明。

rehash **进行中**（双表并存）的处理在 dict.c#dictScanDefrag：先遍历小表当前桶，再遍历大表中该游标的所有扩展槽（`(0)v` 与 `(1)v`），把问题化归回"单表"。

### 8.4 保证与不保证（面试标准口径）

| 项 | 结论 |
| --- | --- |
| 遍历期间一直存在的 key | **一定**会被返回 |
| 可能重复返回 | 是——缩容/扩容边界上同一 key 可能从多个桶位置返回；客户端需幂等处理 |
| 遍历期间新增的 key | 可能返回也可能不返回 |
| 遍历期间删除的 key | 不会返回（都删了自然没有；这里指"未访问就删除"的场景不产生错误结果） |
| `COUNT` 语义 | **每次调用遍历的桶数提示**，不是返回条数；桶内链表多长就返回多少 |
| `MATCH` 语义 | 服务端过滤后才返回，但 COUNT 遍历的是**全部桶**——小 MATCH + 大 COUNT 时单次返回可能远少于 COUNT |
| 小编码的集合 | hash/set/zset 处于 listpack/intset 编码时，HSCAN/SSCAN/ZSCAN 直接一次性返回全部元素并结束（游标归 0） |

对 hash/set/zset 同样成立：`HSCAN` 等遍历的是对象内部字典，保证口径与 `SCAN` 一致（官方文档口径）。另外 `SCAN` 对主 keyspace 遍历的是 db 的 keys 字典，Cluster 下要**逐节点**执行。

### 8.5 KEYS 为什么禁用

`KEYS pattern` 是 O(N) 的一次性全量遍历 + 一次性构造全部回复：百万 key 的实例上单次执行可达秒级，期间单线程完全独占，所有其他请求排队；而且它没有游标、不可分页，天然与"增量遍历"为敌。生产规范是 `rename-command KEYS ""` 或 ACL 禁用，排查一律用 `SCAN`（可限速、可 MATCH、可中断）。

**追问：SCAN 到底比 KEYS 好在哪？**
不是"更快"，而是**把一次 O(N) 独占切成 N/COUNT 次小步**，每次只占用主线程几十微秒；且游标无状态，客户端可以随时放弃、限速、多实例并行。代价是重复元素与遍历期间的语义弱化（8.4）。

---

## 9. 内存优化：分配器、编码、压缩与输出缓冲

**结论**：内存优化三步走——先用 `OBJECT ENCODING` 确认没有"该紧凑而没紧凑"的对象，再用尺寸类知识对齐 value 大小，最后核查输出缓冲这类"账外内存"。

### 9.1 jemalloc 尺寸类与分配放大

jemalloc 按**尺寸类（size class）**分配：申请 129 字节实际给你一个 160 字节的块。常见 class（约值，随 jemalloc 版本差异）：

```text
8 16 24 32 40 48 56 64 80 96 112 128 160 192 224 256 320 384 448 512 640 768 896 1024 1280 1536 1792 2048 ...
```

分配放大 = class / 实际需求。典型坑：

- value 129 字节 → 160 class，浪费 24%；挪到 128 字节以内立省一档；
- 序列化 JSON 比二进制长几十字节，可能正好跨一档 class；
- 大量相近但不相等的 size 会加剧碎片（`allocator_frag_ratio` 升高）。

观察手段：`MEMORY STATS`（返回各类开销明细）、`OBJECT ENCODING <key>`、`MEMORY USAGE <key> SAMPLES 0` 逐 key 审计。

### 9.2 编码检查与压缩

```bash
redis-cli object encoding cart:1001      # listpack → 说明还小，别急着拆
redis-cli object encoding config:all     # raw
```

- hash/zset/set 处于 listpack/intset 时内存最优，阈值由 `hash-max-listpack-entries/value` 等控制；调整阈值是双刃剑——listpack 查找是 O(N)（详见 [数据结构与编码全景](data-structures-and-encodings.md)），且编码转换**单向不可逆**；
- value 压缩在**业务层**做（gzip/zstd/protobuf）：短 value 不值得（压缩率低还白耗 CPU），>1KB 的重复读热点收益明显；压完记得重新 `MEMORY USAGE` 对比；
- `client-output-buffer-limit` 是"账外内存"的最大来源之一（redis.conf 默认）：`normal 0 0 0`（不限制）、`replica 256mb 64mb 60`、`pubsub 32mb 8mb 60`。一个慢消费的 pubsub 客户端或断连的副本可以让实际内存悄悄逼近甚至超过 maxmemory（这部分计入 `mem_not_counted_for_evict`）。排查：

```bash
# 输出缓冲超标的客户端：omem= 字段位置随版本变化，逐字段匹配更稳
redis-cli client list | awk '{for(i=1;i<=NF;i++) if($i~/^omem=/) print $1,$i}' \
  | sort -t= -k2 -rn | head
# 观察 omem= 最大的客户端，处理后看 mem_not_counted_for_evict 是否回落
```

### 9.3 maxmemory 与系统内存比例

`maxmemory` 设物理内存的 70~80%：留出的余量给 fork COW（最坏情况翻倍的是**被修改页**，写入高峰 + 持久化窗口重叠时风险最大）、碎片、输出缓冲与复制缓冲。纯缓存可以更激进（持久化关掉时），有 RDB/AOF 的实例不要超过 80%。

---

## 10. 容量经验值、压测与完整排查流程

### 10.1 容量与部署经验值表

| 项 | 经验值 | 原因 |
| --- | --- | --- |
| 单实例内存 | ≤ 10~16GB | fork/全量同步/COW 代价随内存线性涨 |
| key 数量 | 千万级以内 | SCAN、过期抽样、字典 rehash 的压力都随 key 数走 |
| `maxmemory` | 系统内存 70~80% | 留 COW + 碎片 + 缓冲（9.3） |
| 连接数 | `maxclients` 默认 10000，实际建议 ≤ 5k~1w | 更多连接吃 fd、内存与事件循环 |
| `hz` / `dynamic-hz` | 默认 10 / yes | 客户端多时 dynamic-hz 自动加快 |
| slowlog 阈值 | 目标 P99 的 1/5~1/10（如 1000~2000µs） | 默认 10ms 看不到长尾（2.1） |
| `latency-monitor-threshold` | 按目标 P99 的 1~2 倍（如 10ms） | 默认 0 是关闭状态（3.1） |

### 10.2 redis-benchmark 压测

```bash
redis-benchmark -h <host> -c 200 -n 1000000 -t get,set -P 16 -d 256 \
  -r 1000000 --threads 4 -q
# -c 并发连接数    -n 总请求数     -t 只跑指定命令
# -P pipeline 深度 -d value 大小   -r key 空间大小（随机 key，模拟真实 keyspace）
# --threads 客户端线程数           -q 只输出摘要；--csv 便于归档
```

注意事项（压出来的是"工具的极限"还是"Redis 的极限"，取决于这几点）：

- **本机回环测试高估**：没有真实网络段，QPS 会明显高于跨机房/同机房真实值，压测机与目标要分开部署；
- **客户端先成为瓶颈**：单进程 redis-benchmark 在 `-c 1000 -P 1` 时自己 CPU 先打满，加 `--threads` 或多机施压；
- **`-P` 掩盖单命令延迟**：pipeline 16 的吞吐数字不能用来推导单请求 P99；
- **key 分布失真**：默认按 `key:000001` 均匀分布，真实业务多为 zipf 热点，用 `-r` 加大 key 空间近似；
- **压测会污染数据**：对生产实例压测务必用独立 DB 或影子实例，并留意它触发淘汰/过期风暴。

### 10.3 从"慢"到根因的完整排查流程

```mermaid
flowchart TD
    A["客户端/业务反馈慢"] --> B{"slowlog 有记录?"}
    B -->|"有"| C["slowlog + INFO commandstats<br/>定位慢命令类型"]
    C --> C1["大集合读/KEYS/大 Lua<br/>→ 第 4 章 1/3/6 条治理"]
    C --> C2["DEL/EXPIRE 大对象<br/>→ UNLINK + lazyfree 配置族"]
    B -->|"无"| D{"LATENCY EVENT 有事件?"}
    D -->|"fork/aof-*"| E["INFO persistence latest_fork_usec<br/>aof_delayed_fsync<br/>→ 第 5 章 + 持久化参数"]
    D -->|"expire-del/淘汰"| F["expired_keys / evicted_keys<br/>→ TTL 抖动 + 内存水位"]
    D -->|"无事件"| G{"mem_fragmentation_ratio?"}
    G -->|"< 1"| H["swap：/proc pid status VmSwap<br/>→ 5.4 处理"]
    G -->|"> 1.5 且延迟毛刺"| I["碎片 + THP 检查<br/>→ 5.2 / activedefrag"]
    G -->|"正常"| J["网络/客户端侧<br/>--latency 对拍 + intrinsic-latency<br/>连接池 / 大 value 传输 / 带宽<br/>→ 第 1 章 + 第 9 章 omem"]
    C1 --> Z["治理后复测：LATENCY RESET + 压测回归"]
    E --> Z
    F --> Z
    H --> Z
    I --> Z
    J --> Z
```

流程的核心是三个问题依次回答：**slowlog 有没有？（执行段）→ LATENCY 事件有没有？（事件循环辅助段）→ 内存/网络正常吗？（资源段）**。三层都干净，剩下的几乎必然是网络与客户端侧。

---

## 11. 高频追问集

**Q1：slowlog 是空的，客户端为什么还是慢？**
slowlog 只测执行段。按第 1 章四段拆：网络 RTT、排队（fork/fsync/过期独占主线程但不进 slowlog）、大结果集传输，三个都查完才轮到怀疑监控。

**Q2：MULTI/EXEC 里的命令会进 slowlog 吗？**
事务内每条命令经 `call(c, CMD_CALL_FULL)` 独立计时、独立进 slowlog；`EXEC` 因 `SKIP_SLOWLOG` 标志（commands/exec.json）不进 slowlog，其覆盖整个事务的总耗时只计入 commandstats 与 LATENCY 统计。网上"只记 EXEC"的说法在当前源码下不成立（详见 2.3）。

**Q3：UNLINK 一定异步吗？**
不是。`free_effort > 64` 且 `refcount == 1` 才丢 bio 线程；string、listpack/intset 等紧凑编码 effort=1 恒同步（大 string 本来就只需一次 free）；共享对象不能异步释放（lazyfree.c#freeObjAsync）。

**Q4：`--bigkeys` 是抽样统计吗？**
不是。它是 SCAN 全量遍历 + 每键一条 size 命令；"大"按**元素数**算（string 用 STRLEN），不按内存——内存维度要用 `--memkeys` / `MEMORY USAGE`。

**Q5：`MEMORY USAGE key` 为什么和实际占用对不上？**
默认 `SAMPLES 5` 是外推估计，元素大小方差大时偏差显著；精确值用 `SAMPLES 0`。它也不含 keyspace 主字典的桶开销。

**Q6：`--hotkeys` 为什么直接报错退出？**
它逐 key 执行 `OBJECT FREQ`，该命令只在 `maxmemory-policy` 为 LFU 系时有数据；非 LFU 策略下 redis-cli 收到错误就 exit(1)。且 LFU 计数是对数压缩的，只宜比较相对热度。

**Q7：SCAN 的 COUNT=10 为什么有时返回 500 条？**
COUNT 是"每次遍历桶数"的提示；一个桶的链表有 500 个元素就返回 500。MATCH 过滤发生在遍历之后，同理可能一次只返回 0 条。

**Q8：SCAN 会漏 key 吗？**
遍历期间**一直存在**的 key 一定返回（反向二进制迭代保证）；期间新增的可能漏、可能重复；已删除的自然不返回。需要对"完整快照"负责的场景，用双写副本或停止写入的从节点做基准。

**Q9：fork 会阻塞多久，怎么观测？**
近似线性于实例内存（复制页表），10GB 量级几十 ms 是常见经验值；权威观测是 `INFO persistence` 的 `latest_fork_usec` 与 `LATENCY HISTORY fork`。缓解：控内存、关 THP、错峰持久化。

**Q10：`mem_fragmentation_ratio` 是多少算健康？**
1.0~1.5 正常；>1.5 碎片重（评估 activedefrag）；**<1 说明被 swap 了**，是最高优先级告警，用 `/proc/<pid>/status` 的 `VmSwap` 确凿确认。

**Q11：删了几个大 key，内存为什么不降？**
三个可能：UNLINK 异步释放还没消化（看 `lazyfree_pending_objects`）；jemalloc 没把页归还 OS（fragmentation 没变，可 `MEMORY PURGE` 或等 activedefrag）；key 属于"编码转换单向"的容器，删元素不退回紧凑编码。

**Q12：监控大盘上延迟该看什么？**
三层对齐：客户端 P99（业务）+ LATENCY 事件（实例）+ slowlog/commandstats（命令）。只有一层是骗人的——任何单一指标都解释不了四段延迟模型。

---

## 12. 参考资料

- Redis 官方文档：<https://redis.io/docs/latest/>（slowlog、latency framework、SCAN、MEMORY、redis-cli、latency-monitor-threshold 等配置页）
- Redis 7.4 源码（github.com/redis/redis/tree/7.4，本文源码锚点均出自该分支）：
  - dict.c#dictScanDefrag（反向二进制迭代算法与 LIMITATIONS 注释）、db.c#scanGenericCommand
  - lazyfree.c#freeObjAsync / #lazyfreeGetFreeEffort / #emptyDbAsync、db.c#dbAsyncDelete / #deleteExpiredKeyAndPropagate / #emptyDbStructure
  - multi.c#execCommand、server.c#call / #genRedisInfoString（latest_fork_usec）
  - redis-cli.c#findBigKeys / #findHotKeys / #getKeySizes（--bigkeys/--memkeys/--hotkeys/--keystats 实现）
  - object.c#objectComputeSize（MEMORY USAGE SAMPLES）、latency.c、config.c（各配置默认值）
- 《Redis 开发与运维》付磊 —— 阻塞清单与大 key 治理的实战案例来源之一
- Redis 官方博客与 release notes：Redis 4.0 lazy free（UNLINK/异步复制的动机与设计）

---

## 附：一页速记

**延迟模型**
1. 客户端延迟 = 网络 + 排队 + 执行 + 回传；slowlog 只量执行段——"slowlog 干净但慢"查另外三段。
2. fork/fsync/过期扫描独占主线程却不进 slowlog，靠 LATENCY 事件（threshold 默认 0，记得开）补盲区。

**slowlog 与统计**
3. `slowlog-log-slower-than` 默认 10ms 偏松，按目标 P99 的 1/5~1/10 设；slowlog 是内存环形队列，重启清空。
4. commandstats 用 `usec` 找吃单线程最多的命令；7.4 事务内命令独立进 slowlog（"只记 EXEC"是旧口径）。

**阻塞清单**
5. 高频四凶：`KEYS *`、大 key 同步 DEL、fork、swap；前两个治标用 SCAN/UNLINK，后两个靠控内存 + 关 THP + `overcommit=1`。
6. `mem_fragmentation_ratio`：>1.5 碎片，<1 swap（最高优先级）。

**大 key**
7. `--bigkeys` 按元素数、`--memkeys` 按内存，都是全量 SCAN；精确内存 `MEMORY USAGE key SAMPLES 0`。
8. UNLINK 异步有条件：effort>64 且非共享；五个 lazyfree 配置默认全关，eviction 一项慎开。
9. 治理靠拆分（hash 按字段、list 按批次、set 分片）+ 双写迁移四步：双写 → 回填 → 校验切读 → 下线。

**热 key**
10. 发现靠客户端埋点最准；`--hotkeys` 需要 LFU 策略且只有相对热度；MONITOR 采样会反压服务端，慎用。
11. 治理性价比：本地缓存 > 多副本读随机 > 读写分离 > 限流降级；强一致字段不要上多副本。

**SCAN**
12. 反向二进制迭代 = "反转 +1 再反转"，从高位进位，扩缩容都不漏"全程存在的 key"；代价是可能重复。
13. COUNT 是桶数提示不是返回条数；小编码集合直接全量返回；KEYS 禁用不是慢，是"一次性 O(N) 独占"。

**容量**
14. 单实例 ≤ 16GB、maxmemory 70~80%、连接 ≤ 1w；压测记得 `-r` 模拟 key 空间、压测机与目标分开。

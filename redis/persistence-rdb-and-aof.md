# 持久化详解：RDB 快照、AOF 重写、多部分 AOF 与混合持久化

> 一句话概括：RDB 用「fork + 写时复制」给内存拍一张紧凑的二进制快照，换来极快的恢复速度和分钟级的丢数据窗口；AOF 把每条写命令按 RESP 协议追加落盘，换来秒级的安全性但文件会无限膨胀——重写与 7.0 的多部分 AOF 就是把膨胀治住的方案；混合持久化则让两者各干各的擅长的活。

预计阅读时间：大约 75 分钟

所属主题：[Redis 常见面试题总结](summary.md)

版本基线声明：本文以 **Redis 7.4** 为基线，源码锚点用 `文件名#函数名`（如 `rdb.c#rdbSaveBackground`、`aof.c`）；涉及旧版本行为时逐处注明。关键函数、配置默认值与 7.0 多部分 AOF 行为均对照 GitHub `redis/redis` 7.4 分支源码与 redis.io 官方持久化文档核实，个别未核实的推断已明确标注。

---

## 0. 阅读路线

| 读者 | 建议阅读 | 关注点 |
| --- | --- | --- |
| 初级 / 刚接触 Redis | 第 1、2.1、3.1、4.1 ~ 4.2、6.1 章 | 两种持久化是什么、怎么触发、恢复谁优先 |
| 中级 / 日常开发 | 全部，重点第 2、4、5 章 | fork 代价、fsync 策略、重写机制的具体过程 |
| 高级 / 准备面试 | 2.3 ~ 2.5、4.3 ~ 4.5、第 5 章、第 7 章、第 11 章 | everysec 2 秒判定的真实语义、7.0 前后重写差异、边界案例 |
| 资深 / 做技术选型 | 第 6、8、9、10 章 | 配置矩阵、与主从复制的相互影响、监控与备份策略 |

目录：

1. 总览：两种持久化各自在赌什么
2. RDB 快照：fork、写时复制与真实代价
3. RDB 文件与写入过程：rdbSaveRio、LZF 与无盘复制
4. AOF：一条写命令的三段旅程（缓冲 → write → fsync）
5. AOF 重写：从 aof_rewrite_buf 到多部分 AOF
6. 混合持久化与文件布局
7. 恢复流程：加载顺序、空 AOF 边界与修复工具
8. 持久化与主从复制的相互影响
9. 选型与运维：生产配置、监控指标与备份策略
10. 边界案例集
11. 高频追问集
12. 参考资料

---

## 1. 总览：两种持久化各自在赌什么

**结论**：Redis 数据全在内存里，进程退出即全部丢失。RDB 赌的是「两次快照之间不会出事」，AOF 赌的是「磁盘不会永远不落盘」。生产环境的标准答案是**两者都开**：AOF everysec 兜住秒级数据，RDB 做冷备、加速重启，并支撑主从全量同步。

| 维度 | RDB | AOF |
| --- | --- | --- |
| 本质 | 某一时刻内存的二进制全量快照 | 写命令的追加式日志（RESP 文本） |
| 数据安全 | 两次快照之间的写入会丢（分钟级） | `everysec` 下最多丢约 1 秒 |
| 文件体积 | 小（二进制 + LZF 压缩） | 大（命令流），靠重写收缩 |
| 恢复速度 | 快（直接装载二进制结构） | 慢（逐条重放命令）；混合模式补齐了这块 |
| 主线程影响 | fork 期间阻塞（与内存正相关） | write 在主线程，fsync 可下沉 bio 线程；always 模式 fsync 阻塞 |
| 额外机制 | fork + 写时复制（COW） | 重写、多部分 AOF、manifest |
| 官方文档口径 | 适合备份、容灾、快速重启 | 更耐用但「不建议只开 AOF」——定期 RDB 快照对备份、快速重启、防 AOF 引擎 bug 都是必要的 |

两者不是二选一，而是一张互补牌：**AOF 管实时性，RDB 管备份与恢复速度**。后面章节按机制展开。

---

## 2. RDB 快照：fork、写时复制与真实代价

### 2.1 触发方式

| 触发方式 | 入口 | 阻塞性 | 说明 |
| --- | --- | --- | --- |
| 手动 `SAVE` | `rdb.c#saveCommand → rdbSave` | **阻塞主线程**直到写完 | 线上禁用；`SHUTDOWN` 内部用的就是同一条同步路径 |
| 手动 `BGSAVE` | `rdb.c#bgsaveCommand → rdbSaveBackground` | 仅 fork 期间短暂阻塞 | 已有子进程时直接返回失败 |
| 自动 save 规则 | `server.c#serverCron → rdbSaveBackground` | 同 BGSAVE | 默认规则见下 |
| `SHUTDOWN` | `server.c#finishShutdown` | 同步 `rdbSave` | 配置了 save 规则或显式 `SHUTDOWN SAVE` 时，退出前同步保存一次 RDB（7.4 中 AOF 打开时也会先 flush+fsync AOF，再做 RDB 保存，两步是顺序执行而非互斥） |
| 主从全量同步 | `replication.c → rdbSaveBackground / rdbSaveToSlavesSockets` | 同 BGSAVE | 无盘复制走后者，见 3.5 |
| SIGTERM 信号 | `server.c#serverCron` 检测 `shutdown_asap` → `prepareForShutdown(SHUTDOWN_NOSAVE)` | — | **信号退出不做 RDB 保存**（AOF 仍会被 flush） |

默认 save 规则在 `server.c#initServerConfig` 里写死：

```c
appendServerSaveParams(60*60,1);  /* save after 1 hour and 1 change */
appendServerSaveParams(300,100);  /* save after 5 minutes and 100 changes */
appendServerSaveParams(60,10000); /* save after 1 minute and 10000 changes */
```

即 `save 3600 1 300 100 60 10000`：1 小时内 ≥1 次修改、5 分钟内 ≥100 次、1 分钟内 ≥10000 次，任一满足即触发 BGSAVE。`save ""` 可整体关闭。

**边界**：save 规则的计数器是「自上次成功保存以来的写命令数」（`server.dirty`），与负载天然联动——写入越频繁，快照间隔越短。

### 2.2 BGSAVE 的骨架：rdbSaveBackground

**结论**：BGSAVE 的全部技巧就是 fork 出一个子进程，让子进程面对 fork 瞬间的内存镜像写文件；主进程继续服务。核心代码在 `rdb.c#rdbSaveBackground`：

```c
int rdbSaveBackground(int req, char *filename, rdbSaveInfo *rsi, int rdbflags) {
    pid_t childpid;
    if (hasActiveChildProcess()) return C_ERR;      /* 已有子进程则拒绝 */
    server.stat_rdb_saves++;
    server.dirty_before_bgsave = server.dirty;
    server.lastbgsave_try = time(NULL);

    if ((childpid = redisFork(CHILD_TYPE_RDB)) == 0) {
        /* Child */
        redisSetProcTitle("redis-rdb-bgsave");
        redisSetCpuAffinity(server.bgsave_cpulist);
        retval = rdbSave(req, filename, rsi, rdbflags);
        if (retval == C_OK)
            sendChildCowInfo(CHILD_INFO_TYPE_RDB_COW_SIZE, "RDB");
        exitFromChild((retval == C_OK) ? 0 : 1);
    } else {
        /* Parent */
        if (childpid == -1) {
            server.lastbgsave_status = C_ERR;
            serverLog(LL_WARNING,"Can't save in background: fork: %s", strerror(errno));
            return C_ERR;
        }
        server.rdb_save_time_start = time(NULL);
        server.rdb_child_type = RDB_CHILD_TYPE_DISK;
        return C_OK;
    }
}
```

三个要点：

1. **子进程互斥**：`hasActiveChildProcess()` 为真时直接返回 `C_ERR`。RDB 保存与 AOF 重写属于互斥子进程类型（`server.c#redisFork` 中 `isMutuallyExclusiveChildType` 检查，冲突时返回 `-1` 并置 `errno = EEXIST`），官方文档的说法是「避免两个后台进程同时做重度磁盘 IO」。BGSAVE 进行中再发 `BGREWRITEAOF`，服务端会返回 OK 表示「已调度」，等快照完成后才真正执行。
2. **fork 失败不静默**：父进程把 `lastbgsave_status` 置为 `C_ERR` 并打日志 `Can't save in background: fork: ...`。这个状态会被主从复制复用——全量同步依赖 RDB 生成，fork 失败期间从节点连不上全量同步（见第 8 章）。
3. **COW 大小上报**：子进程完成后通过 `sendChildCowInfo` 把自己的写时复制内存用量回传主进程，可在 `INFO persistence` / 日志里看到本次 bgsave 的 COW 放大量。

### 2.3 fork 的真实代价：页表复制与 latest_fork_usec

**结论**：fork 不复制内存数据，但**必须复制整个进程的页表**（外加内核中的各类 VMA 结构）。页表规模与实例内存成正比，所以 fork 阻塞时间近似线性于内存大小。期间主线程完全停摆，所有客户端请求排队。

`server.c#redisFork` 是所有后台子进程（RDB、AOF 重写、模块 fork）的公共入口，fork 耗时的度量就在这里：

```c
int redisFork(int purpose) {
    ...
    long long start = ustime();
    if ((childpid = fork()) == 0) {
        /* Child：装信号处理器、调低 OOM score、
           updateDictResizePolicy() 暂停 rehash 的扩容迁移、
           dismissMemoryInChild() 提示内核哪些内存可回收 */
    } else {
        /* Parent */
        server.stat_total_forks++;
        server.stat_fork_time = ustime() - start;
        server.stat_fork_rate = (double) zmalloc_used_memory() * 1000000 /
            server.stat_fork_time / (1024*1024*1024);  /* GB per second */
        latencyAddSampleIfNeeded("fork", server.stat_fork_time/1000);
    }
}
```

- `INFO stats` 里的 **`latest_fork_usec`** 就是最近一次 fork 的耗时（微秒，直接取自 `stat_fork_time`），另有 `total_forks` 累计次数和 `stat_fork_rate`（fork 时的内存处理速率，GB/s）。
- 官方持久化文档只给出定性描述：fork 可能耗时「几毫秒，数据集非常大且 CPU 不强时甚至 1 秒」，**没有给线性系数**。社区经验值是普通虚拟机上每 GB 大约几毫秒到二十毫秒——10GB 实例阻塞几十毫秒到上百毫秒是常见量级。**不要背经验值，以自己实例的 `latest_fork_usec` 实测为准**（此项为社区共识，官方文档未提供数字）。
- 主线程在 fork 里还做了预防性收敛：`updateDictResizePolicy()` 在有子进程时关闭字典扩容触发的 rehash 迁移（rehash 会加剧 COW），`dismissMemoryInChild()`（7.0+）让子进程主动向内核 madvise 一部分「反正会被 COW 的」内存，降低复制成本。

**边界/代价**：fork 阻塞发生在**每次** BGSAVE、AOF 重写、全量同步开始时。对延迟敏感的实例，这个毛刺通常比磁盘 IO 更先成为问题。

### 2.4 COW：快照一致性怎么来的，内存怎么被放大

**结论**：fork 之后父子进程共享物理页、只读访问；主进程收到写命令修改某页时，内核把该页复制一份给主进程写，子进程继续读旧页——这就是子进程能拿到「fork 瞬间的数据视图」的原因，也是 RDB 快照一致性的全部来源。

```mermaid
flowchart LR
    A["fork：父子共享物理页"] --> B["子进程遍历内存写 RDB<br/>只读旧页"]
    A --> C["主进程继续处理写命令"]
    C -->|"写某个页"| D["内核复制该页（COW）<br/>主进程写新副本"]
    D -.->|"子进程仍读旧页"| B
    B --> E["RDB = fork 瞬间的一致快照"]
```

**内存放大的账**：

- 正常情况：只有「fork 之后被写过的页」会被复制，放大率 ≈ 快照期间的写入热点占比，通常远小于 1。
- **最坏情况**：快照期间所有页都被改一遍，内存逼近翻倍（2×）。所以 `maxmemory` 必须给 COW 留余量——实践上把实例内存压到机器内存的 70%~80% 以内。
- 放大量可观测：子进程结束时会回传本次 COW 字节数（`sendChildCowInfo`），日志形如 `Background saving terminated ... Copy-on-write stats: ... saved memory`。

**THP 为什么必须关**：这是纯 Linux 内核机制（非 Redis 源码）。透明大页（Transparent Huge Pages）开启时，内核以 2MB 而非 4KB 为粒度管理匿名内存，COW 的复制粒度也随之变成 2MB——**主进程写 1 个字节就触发整页 2MB 复制**，内存放大与 fork 延迟都被放大最多 512 倍。Redis 启动自检（`syscheck.c`）检测到 THP 开启会打警告，生产环境应通过 `/sys/kernel/mm/transparent_hugepage/enabled` 设为 `never`。（THP 机制本身为内核确定性行为；Redis 自检告警的措辞细节未逐行核验。）

### 2.5 实践与追问

- **实践**：控制单实例内存（常见建议 ≤ 10~16GB）本质是在控制 fork 与 COW 的代价上限；延迟敏感场景把 `INFO stats` 的 `latest_fork_usec` 接入监控，毛刺超过 SLA 就要拆分实例或调整快照频率。
- **追问：SAVE 和 BGSAVE 有什么区别？** SAVE 在主线程同步执行 `rdbSave`，期间无法处理任何请求；BGSAVE 只在 fork 时短暂阻塞。但注意 **SHUTDOWN 内部走的就是同步保存**——数据量大时 `shutdown` 本身会卡很久。
- **追问：为什么主进程 fork 之后内存占用会瞬间「涨」？** fork 只是共享页，`top` 里 RSS 看起来没变；涨的是 COW 复制的新页。若启动时 `vm.overcommit_memory` 策略过严，fork 直接失败，见 10.2。

---

## 3. RDB 文件与写入过程：rdbSaveRio、LZF 与无盘复制

### 3.1 写入过程：遍历所有 db 写 key

**结论**：子进程执行 `rdb.c#rdbSave → rdbSaveRio`，按 db 顺序把每个 key 的「过期时间 + 类型 + 值」序列化成紧凑二进制流。这不是内存 dump，而是**可跨版本、跨平台（带字节序处理）的编码格式**。

`rdbSaveRio` 的骨架：

```c
snprintf(magic,sizeof(magic),"REDIS%04d",RDB_VERSION);
if (rdbWriteRaw(rdb,magic,9) == -1) goto werr;          /* 文件头：REDIS + 4 位版本号 */
if (rdbSaveInfoAuxFields(rdb,rdbflags,rsi) == -1) goto werr;  /* aux 元数据 */

for (j = 0; j < server.dbnum; j++)                       /* 遍历所有 db */
    if (rdbSaveDb(rdb, j, rdbflags, &key_counter) == -1) goto werr;
...
if (rdbSaveType(rdb,RDB_OPCODE_EOF) == -1) goto werr;    /* EOF 标记 */

cksum = rdb->cksum;                                      /* 尾部 8 字节 CRC64 */
memrev64ifbe(&cksum);
if (rioWrite(rdb,&cksum,8) == 0) goto werr;
```

`rdbSaveDb` 对每个 db 先写 `RDB_OPCODE_SELECTDB` + dbid，再写 `RDB_OPCODE_RESIZEDB` + 键数 + 过期键数（加载端据此预扩容哈希表，避免装载过程中反复 rehash），然后逐 key 写入；空 db 直接跳过。每个 key 由 `rdbSaveKeyValuePair` 输出：有过期时间先写 `RDB_OPCODE_EXPIRETIME_MS` + 毫秒时间戳，再写类型与值。

主要 OPCODE 一览（定义见 `rdb.h`，本文不逐个列十六进制值）：

| OPCODE | 作用 |
| --- | --- |
| `RDB_OPCODE_SELECTDB` | 切换逻辑 db |
| `RDB_OPCODE_RESIZEDB` | 声明键数与过期键数，装载端预扩容 |
| `RDB_OPCODE_EXPIRETIME_MS` | 毫秒级过期时间戳 |
| `RDB_OPCODE_FREQ` / `RDB_OPCODE_IDLE` | 还原 LFU 频率 / LRU 空闲时间（淘汰策略 continuity） |
| `RDB_OPCODE_EOF` | 数据结束标记，其后紧跟 CRC64 |
| `RDB_ENC_LZF` | string 值的 LZF 压缩编码标记 |

aux 字段（`rdbSaveInfoAuxFields`）里存有 redis 版本、创建时间，主从场景还写入 repl-id / repl-offset——从节点加载 RDB 后能凭它恢复复制身份做部分重同步（见 8.2）。

### 3.2 LZF 压缩：只压 string，且要划算才压

**结论**：string 值超过 20 字节时尝试 LZF 压缩，但只有压缩收益 ≥ 4 字节才真正落盘，否则原样存。列表、集合等复合类型不做整值压缩。

`rdb.c#rdbSaveRawString`：

```c
if (server.rdb_compression && len > 20) {
    n = rdbSaveLzfStringObject(rdb,s,len);
    if (n > 0) return n;      /* 压缩成功 */
    /* 返回 0 表示压不动，走原样存储 */
}
```

`rdb.c#rdbSaveLzfStringObject` 的注释写明：「We require at least four bytes compression for this to be worth it」——LZF 算法极快（牺牲压缩率换速度），快照写入路径不允许被压缩本身拖慢。RDB 的「文件紧凑」主要来自二进制编码 + LZF，而不是高强度压缩。

### 3.3 文件校验：版本头与 CRC64

**结论**：RDB 版本 ≥ 5 的文件尾部带 CRC64 校验。加载时（`rdb.c#rdbLoadRio`）读出尾部 8 字节与全程累计的校验和比对：

```c
/* Verify the checksum if RDB version is >= 5 */
if (rdbver >= 5) {
    uint64_t cksum, expected = rdb->cksum;
    if (rioRead(rdb,&cksum,8) == 0) goto eoferr;
    if (server.rdb_checksum && !server.skip_checksum_validation) {
        memrev64ifbe(&cksum);
        if (cksum == 0) {
            serverLog(LL_NOTICE,"RDB file was saved with checksum disabled: no check performed.");
        } else if (cksum != expected) {
            serverLog(LL_WARNING,"Wrong RDB checksum expected: (%llx) but got (%llx). Aborting now.",...);
            rdbReportCorruptRDB("RDB CRC error");
            return C_ERR;
        }
    }
}
```

两个细节：

- 生成端 `rdbSaveRio` 的注释说明：`rdb_checksum` 关闭时写入的校验和为 0，**加载端据此跳过校验**——所以「校验和为 0」不等于「文件损坏」。
- 校验失败（版本头不对、CRC 不匹配）默认**启动中止**（`rdbchecksum` 配置默认 `yes`，且为 IMMUTABLE 不可运行时改）。应急手段见 7.4。

### 3.4 边界/代价：RDB 的固有短板

- 快照间隔内的写入会丢——间隔由 save 规则决定，分钟级；
- 每次快照都要 fork，实例越大毛刺越明显；
- 恢复快，但「恢复到哪个时间点」不受你控制。

### 3.5 无盘复制：rdbSaveToSlavesSockets

**结论**：`repl-diskless-sync yes`（7.0 起默认开启，此前默认 no；`repl-diskless-sync-delay` 默认 5 秒）时，主从全量同步不再把 RDB 落盘再发送，而是子进程直接把 RDB 字节流通过管道交给父进程，由父进程分发给等待中的从节点 socket。适合磁盘慢、但做主节点承担全量同步压力的场景。

`rdb.c#rdbSaveToSlavesSockets` 的关键结构：

```c
if (hasActiveChildProcess()) return C_ERR;
if (server.rdb_pipe_conns) return C_ERR;      /* 上一个子进程的字节流没排空，不启动 */
if (anetPipe(pipefds, O_NONBLOCK, 0) == -1) return C_ERR;   /* 子进程 → 父进程的 RDB 管道 */
```

子进程写的是 `rdb.c#rdbSaveRioWithEOFMark` 包装过的流：先写 `$EOF:<40 字节随机 hex>\r\n` 前缀，输出完整 RDB，再写同样的 40 字节做后缀——**接收方靠回读这串标记判断流结束，不需要解析 RDB 内容**（纯管道场景没有「文件长度」可用）。源码注释明确说：这个包装只为无盘复制存在。TLS 连接由父进程维持连续性（子进程结束后父进程接管 socket 写），这也是为什么字节流要先经过管道回到父进程，而不是子进程直写 socket。

**代价**：无盘模式下 RDB 不落盘，磁盘上没有「现成的快照文件」可用于冷备；且从节点接收时若开启 `repl-diskless-load` 相关选项，需自行权衡内存（把流先缓存在内存/临时文件）。

---

## 4. AOF：一条写命令的三段旅程（缓冲 → write → fsync）

### 4.1 传播路径：propagate → aof_buf → write → fsync

**结论**：一条写命令在 Redis 内部要过三道关——先被序列化追加进内存缓冲 `aof_buf`，再在事件循环 `beforeSleep` 阶段 `write(2)` 进内核页缓存，最后按 `appendfsync` 策略决定何时 `fdatasync` 进磁盘。**「命令执行成功」到「数据真正安全」之间隔着这三道关，每一道都可能丢失数据。**

```mermaid
flowchart TD
    A["客户端执行写命令成功"] --> B["命令传播 propagate"]
    B --> C["aof.c#feedAppendOnlyFile<br/>db 切换时插入 SELECT<br/>按 RESP 序列化"]
    C --> D["追加进 server.aof_buf"]
    D --> E["事件循环 beforeSleep<br/>aof.c#flushAppendOnlyFile"]
    E --> F["write(2)：aof_buf 进入内核页缓存"]
    F --> G{"appendfsync"}
    G -->|always| H["主线程同步 fdatasync<br/>fsync 失败 → exit(1)"]
    G -->|everysec| I["bio 线程异步 fsync<br/>距上次 ≥1s 且无 pending 才调度"]
    G -->|no| J["不做 fsync，交给内核"]
```

序列化在 `aof.c#feedAppendOnlyFile`：命令按 RESP 数组格式逐参数写出（`catAppendOnlyGenericCommand`），跨 db 时自动插入 `SELECT`；7.4 还支持 `aof-timestamp-enabled` 在命令前写入时间注解（默认 no，可用于按时间点审计/回放）。追加进 `aof_buf` 的条件是 `aof_state == AOF_ON`（或刚开启 AOF、处于 `AOF_WAIT_REWRITE` 过渡态且重写子进程存在）。

源码注释点明了 flush 的时机：「This will be flushed on disk just before of re-entering the event loop, so before the client will get a positive reply about the operation performed」——即每次事件循环回到睡眠前、给客户端回包之前完成 write。事件循环与 bio 线程的分工详见 [事件循环与线程模型](event-loop-and-io-threads.md)。

### 4.2 appendfsync 三策略的精确行为

| 策略 | fsync 由谁做、何时做 | fsync 失败 | 丢失窗口 | 官方文档口径 |
| --- | --- | --- | --- | --- |
| `always` | **主线程同步** `redis_fsync`（Linux 上即 `fdatasync`，避免刷元数据） | 日志后 `exit(1)`——「Can't persist AOF for fsync error when the AOF fsync policy is 'always': Exiting」 | 最多 1 条（含 group commit：一批并发命令合并成一次 fsync） | 「Very very slow, very safe」 |
| `everysec`（默认） | `aof.c#aof_background_fsync` 交给 **bio 线程**；仅当距上次 fsync ≥ 1000ms 且当前没有 pending 的 fsync 任务时才调度 | bio 侧错误只记录不致命 | 约 1 秒（磁盘异常时见 4.3） | 「Fast enough… you may lose 1 second of data」 |
| `no` | **从不 fsync**（`try_fsync` 分支只处理 always/everysec），write 之后完全交给内核 | — | 内核决定（Linux 常见约 30 秒级别，取决于内核调优） | 「Just put your data in the hands of the Operating System」 |

补充两个容易忽略的代码细节：

- **空缓冲也要 fsync**：`flushAppendOnlyFile` 开头对 `aof_buf` 为空的情况做了兜底——若 `aof_last_incr_fsync_offset != aof_last_incr_size`（有数据 write 进页缓存但还没 fsync），everysec 模式下距上次 fsync ≥ 1s 且无 pending 时仍会补一次 fsync。注释解释：用户停止写入后，everysec 只在缓冲非空时调度 fsync，页缓存里的尾数据可能迟迟不落盘。
- **write 永远在主线程**：everysec 只是下沉了 fsync；`write(2)` 阻塞时所有请求照样排队（延迟监控会把三种场景分开采样：`aof-write-pending-fsync`、`aof-write-active-child`、`aof-write-alone`）。

### 4.3 everysec 的 2 秒判定与 aof_delayed_fsync

**结论**：everysec 模式下，当 bio 线程的 fsync 尚未完成时，主线程会**推迟 write 最多 2 秒**；超过 2 秒就放弃等待、直接 write（此时 write 可能真正阻塞在磁盘竞争上），并把 `aof_delayed_fsync` 计数加一。这是「每秒最多丢 1 秒数据」承诺在磁盘变慢时的退化路径。

逐段对照 `aof.c#flushAppendOnlyFile`（省去无关分支）：

```c
if (server.aof_fsync == AOF_FSYNC_EVERYSEC && !force) {
    if (sync_in_progress) {                                  /* bio 里有 pending 的 fsync */
        if (server.aof_flush_postponed_start == 0) {
            server.aof_flush_postponed_start = server.mstime; /* 第一次推迟：记账后直接返回 */
            return;
        } else if (server.mstime - server.aof_flush_postponed_start < 2000) {
            return;                                          /* 已推迟但不足 2 秒：继续推迟 */
        }
        /* 推迟满 2 秒：放弃等待，直接写 */
        server.aof_delayed_fsync++;
        serverLog(LL_NOTICE,"Asynchronous AOF fsync is taking too long (disk is busy?). "
            "Writing the AOF buffer without waiting for fsync to complete, ...");
    }
}
```

**需要纠正一个常见误述**：坊间常说「上次 fsync 距今超过 2 秒则阻塞写」，代码的真实语义是「**推迟 write 的时间**（`aof_flush_postponed_start` 起算，从开始推迟那一刻记账）超过 2 秒就不再等」——起点是「开始推迟」，不是「上次 fsync 完成」。效果上等价于：磁盘慢到 fsync 长时间不返回时，Redis 先把写缓冲攒着（客户端无感知），攒满 2 秒后硬闯一次 write，这次 write 才可能真正阻塞。面试时把这条说精确，是区分「背过」和「读过源码」的好机会。

`INFO stats` 的 **`aof_delayed_fsync`** 持续增长就是「磁盘 fsync 能力跟不上写入速率」的直接信号，应接告警（见 9.2）。

### 4.4 写失败与恢复：ftruncate、C_ERR 与 exit

**结论**：write 失败（含磁盘满导致的短写）时，Redis 的恢复策略取决于 fsync 策略——`always` 直接退出进程，其余策略把数据留在 `aof_buf` 里稍后重试，但**在错误清除前拒绝所有写命令**（读不受影响）。

`aof.c` 中 write 失败的处理（短写先截断半截命令）：

```c
/* 短写：把文件截回最后一个完整命令的边界 */
if (ftruncate(server.aof_fd, server.aof_last_incr_size) == -1) { ... }
server.aof_last_write_errno = ENOSPC;

if (server.aof_fsync == AOF_FSYNC_ALWAYS) {
    serverLog(LL_WARNING,"Can't recover from AOF write error when the AOF fsync policy is 'always'. Exiting...");
    exit(1);
} else {
    server.aof_last_write_status = C_ERR;   /* 停止接受写入 */
    ...                                     /* 数据留在 aof_buf，下次调用重试 */
}
```

- `serverCron` 每 1000ms（`run_with_period(1000)`）会再试一次 flush，成功后打日志「AOF write error looks solved, Redis can write again」并恢复 `C_OK`。
- 错误日志有 30 秒限速（`AOF_WRITE_LOG_ERROR_RATE 30`），避免磁盘满时刷屏。
- 磁盘满的完整行为与恢复操作见 10.3。

### 4.5 no-appendfsync-on-rewrite：重写期间让路

**结论**：`no-appendfsync-on-rewrite yes` 时，只要存在活跃子进程（RDB 或 AOF 重写），主线程就跳过 fsync（**不影响 write**），等子进程结束后下一个事件循环再补上。默认 `no`。

`aof.c` 的实现只有一处判断，且对 always/everysec 同时生效：

```c
try_fsync:
    /* Don't fsync if no-appendfsync-on-rewrite is set to yes and there are
     * children doing I/O in the background. */
    if (server.aof_no_fsync_on_rewrite && hasActiveChildProcess())
        return;
```

值得注意：跳过时 `aof_last_fsync` 不会更新，所以子进程一结束，下一次 flush 调用立刻看到「距上次 fsync ≥ 1s」并补做 fsync——不会出现永久延迟。

**取舍**：开启它可以缓解「子进程写盘 + 主线程 fsync 抢磁盘」造成的延迟毛刺，代价是重写期间的 fsync 全部延后——**丢失窗口在重写期间被拉长**。重写是常态操作的实例（写入量大）不宜常开。

### 4.6 实践与追问

- **实践**：生产默认 `everysec`；监控 `aof_delayed_fsync` 与 `aof-write-active-child` 延迟样本；写入量大的实例把 AOF 文件放到独立磁盘，与 RDB/重写临时文件错开。
- **追问：everysec 到底会丢多少？** 正常情况 ≤ 1 秒；磁盘 fsync 极慢时 write 推迟最长 2 秒后强行写盘，最坏叠加出约 3 秒的窗口；且 fsync 在 bio 线程、write 在主线程，「丢 1 秒」的口径是 fsync 调度间隔，不是崩溃瞬间缓冲区的全部内容。
- **追问：always 为什么慢还有人在用？** 它有 group commit——一批并发命令合并为一次 fsync，写入越并发越划算；金融级场景宁可牺牲吞吐。

---

## 5. AOF 重写：从 aof_rewrite_buf 到多部分 AOF

### 5.1 为什么重写：AOF 的体积只增不减

**结论**：AOF 记录的是命令流，一个 key 改 100 次就有 100 条命令，其中 99 条是历史。重写的本质是**按当前内存状态重新生成一份最小命令集**——它不读旧 AOF，而是像 RDB 一样遍历内存（fork 子进程拿 COW 一致视图），把每个 key 换算成重建命令（`SETEX`、`RPUSH`、`SADD`、`HSET`、`ZADD`……）写进新文件。

```
原 AOF:  SET a 1 / SET a 2 / INCR a / DEL a / SET a 10
重写后:  SET a 10
```

命令生成在 `rewrite.c`：`rewriteListObject`、`rewriteSetObject`、`rewriteHashObject`、`rewriteZSetObject` 等函数把集合类对象拆成**批量命令**（如 list 用 `RPUSH`，每次最多带 `AOF_REWRITE_ITEMS_PER_CMD`（64）个元素，避免单条命令过长），过期字典则生成 `PEXPIREAT`。7.4 中重写子进程还通过 `rioSetAutoSync` 做增量 fsync（`aof-rewrite-incremental-fsync yes`，默认开），避免最后一次性刷一个巨大文件。

### 5.2 触发：手动 BGREWRITEAOF 与自动规则

**结论**：手动 `BGREWRITEAOF`；自动触发在 `server.c#serverCron`，条件全部满足才执行：

```c
if (server.aof_state == AOF_ON &&
    !hasActiveChildProcess() &&                       /* 没有其他子进程 */
    server.aof_rewrite_perc &&
    server.aof_current_size > server.aof_rewrite_min_size)  /* 超过最小体积 */
{
    long long base = server.aof_rewrite_base_size ? server.aof_rewrite_base_size : 1;
    long long growth = (server.aof_current_size*100/base) - 100;
    if (growth >= server.aof_rewrite_perc && !aofRewriteLimited()) {
        serverLog(LL_NOTICE,"Starting automatic rewriting of AOF on %lld%% growth",growth);
        rewriteAppendOnlyFileBackground();
    }
}
```

对应配置默认值（`config.c` 已核验）：`auto-aof-rewrite-percentage 100`（体积比上次重写后增长 100% 触发）+ `auto-aof-rewrite-min-size 64mb`（小于 64MB 不折腾）。

一个源码注释里的冷知识（`aof.c#loadAppendOnlyFiles`）：`aof_rewrite_base_size`（增长率的基准）**不会持久化**，重启后被初始化为 BASE 文件的大小——所以重启后第一次自动重写可能提前发生，这是设计如此而非 bug。

连续失败有退避机制：`aof.c#aofRewriteLimited` 在连续 3 次（`AOF_REWRITE_LIMITE_THRESHOLD`）失败后按 1→2→4→…分钟翻倍延迟重试，上限 60 分钟（`AOF_REWRITE_LIMITE_MAX_MINUTES`）。官方文档解释了动机：避免反复失败时产生大量 incr 文件。

### 5.3 Redis 7.0 之前：aof_rewrite_buf 双缓冲的问题

**结论**：7.0 之前，重写期间主进程必须把「新的写命令」同时写进两处——旧 AOF（保证重写失败时数据不丢）和一块**内存缓冲 `aof_rewrite_buf`**（等子进程写完后追加进新 AOF）。三重代价：

1. **内存可能翻倍**：重写拖得越久、写入越多，缓冲越大。官方持久化文档原文：「AOF can use a lot of memory if there are writes to the database during a rewrite (these are buffered in memory and written to the new AOF at the end)」；
2. **追加阻塞**：子进程完成后，主线程要把整个重写缓冲一次性写进新文件，缓冲大时阻塞明显；
3. **管道搬运**：缓冲超出阈值时还要经管道分流给子进程写，逻辑复杂、故障点多。

| 维度 | ≤ 6.x（单文件 + aof_rewrite_buf） | ≥ 7.0（多部分 AOF） |
| --- | --- | --- |
| 重写期间新命令的去向 | 旧 AOF + 内存缓冲 aof_rewrite_buf 双写 | **直接写进新的 incr AOF 文件** |
| 主进程额外内存 | 随重写时长与写入量增长，最坏接近翻倍 | 无重写缓冲 |
| 子进程完成后主线程要做的事 | 把重写缓冲整个追加进新文件 + rename | 只做 manifest 原子替换 |
| 重写失败的恢复 | 新文件 + 缓冲拼回去 | 旧 base + 已有 incr + 新 incr 天然是完整数据 |
| 文件形态 | 单个 appendonly.aof | base + incr + manifest 三件套 |

### 5.4 Redis 7.0 多部分 AOF：base + incr + manifest

**结论**：7.0 把 AOF 拆成三件事——BASE 文件（重写快照，至多一个）、INCR 文件（上次重写以来的增量命令，可有多个）、manifest 清单（记录哪些文件生效）。重写时**主进程在 fork 之前就切到新的 incr 文件**，从此不再需要重写缓冲；子进程生成 base，父进程用临时 manifest 一次性原子替换清单。

`aof.c` 源码注释给出的官方步骤（`rewriteAppendOnlyFileBackground` 上方）：

```text
 * 1) The user calls BGREWRITEAOF
 * 2) Redis calls this function, that forks():
 *    2a) the child rewrite the append only file in a temp file.
 *    2b) the parent open a new INCR AOF file to continue writing.
 * 3) When the child finished '2a' exits.
 * 4) The parent will trap the exit code, if it's OK, it will:
 *    4a) get a new BASE file name and mark the previous as the HISTORY type
 *    4b) rename(2) the temp file in new BASE file name
 *    4c) mark the rewritten INCR AOFs as history type
 *    4d) persist AOF manifest file
 *    4e) Delete the history files use bio
```

```mermaid
sequenceDiagram
    participant P as 主进程
    participant C as 重写子进程
    participant D as appendonlydir/
    Note over P: BGREWRITEAOF / 自动触发
    P->>P: flushAppendOnlyFile(1) 强制刷净 aof_buf
    P->>D: openNewIncrAofForAppend()<br/>切到新的 incr 文件（fork 之前！）
    P->>C: fork()
    Note over P: 之后所有写命令直接写新 incr 文件，状态仍是 AOF_ON
    C->>D: rewriteAppendOnlyFile()<br/>写 temp-rewriteaof-bg-<pid>.aof
    C-->>P: 子进程退出
    P->>D: backgroundRewriteDoneHandler()<br/>rename 为新 base，旧 base/incr 标记 HISTORY
    P->>D: persistAofManifest() 原子替换清单
    P->>D: bio 线程后台删除 HISTORY 文件
```

关键实现细节（均已对照 7.4 源码核实）：

- **切 incr 在 fork 前**：`rewriteAppendOnlyFileBackground` 先 `flushAppendOnlyFile(1)` 刷净缓冲，再调 `aof.c#openNewIncrAofForAppend` 打开新 incr 文件（复制 manifest → 改清单 → `persistAofManifest` → 换 `server.aof_fd`），然后才 fork。此后 `feedAppendOnlyFile` 的输出直接进 `aof_buf` 并写入新 incr——**全程没有 aof_rewrite_buf**。
- **manifest 格式**（源码注释实例，`b`=BASE、`h`=HISTORY、`i`=INCR）：

  ```text
  file appendonly.aof.2.base.rdb seq 2 type b
  file appendonly.aof.1.incr.aof seq 1 type h
  file appendonly.aof.2.incr.aof seq 2 type h
  file appendonly.aof.3.incr.aof seq 3 type h
  file appendonly.aof.4.incr.aof seq 4 type i
  file appendonly.aof.5.incr.aof seq 5 type i
  ```

  每行描述一个文件：名字、序号、类型。HISTORY 文件是不再生效的旧文件，等 bio 线程删除（`aof-disable-auto-gc` 可关掉自动清理，默认开）。
- **manifest 本身的持久化是原子的**：`aof.c#persistAofManifest` 写 `temp-*.manifest` → `redis_fsync` → `rename` 覆盖 → `fsyncFileDir` 同步目录项。**manifest 是多部分 AOF 的「真相之源」**：它损坏时 Redis 会尝试从目录里的文件推断重建，但正常情况下不要手工删改。
- **incr 为什么可能有多个**：重写进行中、或上一次重写失败重试期间，都会留下多个有序 incr 文件；加载时按 manifest 顺序依次回放。
- **切换与替换全部走 rename**：新 incr 文件、新 base、manifest 三步都是「先写临时文件，fsync，rename 原子替换」，任何时刻崩溃都不会丢掉已确认的旧文件。

### 5.5 边界/代价与实践

- 重写期间主进程的额外成本只剩「一个新 incr 文件的打开与写入」，内存翻倍问题消失；但 **fork + 子进程 COW 依然存在**，与 RDB 相同。
- BGREWRITEAOF 在已有子进程时返回 OK 并排队（见 2.2），不会并发 fork。
- **实践**：`auto-aof-rewrite-percentage 100` 对写入均匀的实例是合理默认；写入集中（例如每天批量导入）的实例可以调大 percentage 或干脆手动错峰执行 BGREWRITEAOF，避免重写撞上业务高峰。

---

## 6. 混合持久化与文件布局

### 6.1 aof-use-rdb-preamble：重写时 base 是 RDB

**结论**：`aof-use-rdb-preamble yes`（默认开启）时，AOF 重写生成的 base 文件**就是一份 RDB**——`aof.c#rewriteAppendOnlyFile` 直接调用 `rdbSaveRio(RDBFLAGS_AOF_PREAMBLE)` 输出二进制快照；增量命令全部在 incr 文件里。「混合」的准确含义是：**base = RDB 快照，incr = 命令流**，而不是「一个文件里 RDB 头 + 命令尾」。

```c
if (server.aof_use_rdb_preamble) {
    int error;
    if (rdbSaveRio(SLAVE_REQ_NONE,&aof,&error,RDBFLAGS_AOF_PREAMBLE,NULL) == C_ERR) { ... }
} else {
    if (rewriteAppendOnlyFileRio(&aof) == C_ERR) goto werr;   /* 纯命令流 */
}
```

版本演进（已对照各分支源码核实）：

| 版本 | 默认值 | 形态 |
| --- | --- | --- |
| 4.0（引入） | `no`（`server.h#CONFIG_DEFAULT_AOF_USE_RDB_PREAMBLE 0`） | 单文件 AOF，重写时前半段 RDB + 后半段命令，真正的「文件内混合」 |
| 5.0 | `yes`（`server.h` 宏改为 1） | 同上，只是默认翻转 |
| ≥ 7.0 | `yes`（`config.c` 直接默认 1） | 多部分 AOF：base 是纯 RDB、incr 是命令流；`loadSingleAppendOnlyFile` 仍保留对旧式「RDB 前缀 AOF」的兼容识别 |

### 6.2 加载时如何识别 RDB 前缀

**结论**：加载 AOF 文件时，`aof.c#loadSingleAppendOnlyFile` 先读前 5 个字节，等于 `"REDIS"` 就按 RDB 走 `rdbLoadRio`，否则按 RESP 命令流重放：

```c
/* Check if the AOF file is in RDB format (it may be RDB encoded base AOF
 * or old style RDB-preamble AOF). In that case we need to load the RDB file
 * and later continue loading the AOF tail if it is an old style RDB-preamble AOF. */
char sig[5]; /* "REDIS" */
if (fread(sig,1,5,fp) != 5 || memcmp(sig,"REDIS",5) != 0) {
    if (fseek(fp,0,SEEK_SET) == -1) goto readerr;      /* 不是 RDB，回退到文件头按命令解析 */
} else {
    ... rdbLoadRio(&rdb,RDBFLAGS_AOF_PREAMBLE,NULL) ... /* 按 RDB 装载，之后继续命令尾 */
}
```

7.0 加载 base 时日志为 `Reading RDB base file on AOF loading...`；遇到 4.x~6.x 时代的旧式单文件混合 AOF（升级场景）则打 `Reading RDB preamble from AOF file...` 并继续重放命令尾。

### 6.3 配置矩阵与 appendonlydir 文件布局

| 配置 | 默认值（7.4，已在 config.c 核验） | 说明 |
| --- | --- | --- |
| `appendonly` | `no` | AOF 总开关 |
| `appendfilename` | `appendonly.aof` | 文件基名；IMMUTABLE，不能含路径 |
| `appenddirname` | `appendonlydir` | AOF 目录名；IMMUTABLE |
| `appendfsync` | `everysec` | 刷盘策略，见 4.2 |
| `no-appendfsync-on-rewrite` | `no` | 重写/子进程期间暂停 fsync，见 4.5 |
| `auto-aof-rewrite-percentage` | `100` | 体积增长百分比阈值 |
| `auto-aof-rewrite-min-size` | `64mb` | 自动重写最小体积 |
| `aof-use-rdb-preamble` | `yes` | 混合持久化开关 |
| `aof-load-truncated` | `yes` | 容忍末尾被截断的 AOF，见 7.3 |
| `aof-timestamp-enabled` | `no` | AOF 内嵌时间注解 |
| `aof-rewrite-incremental-fsync` | `yes` | 重写子进程增量 fsync |
| `aof-disable-auto-gc` | `no`（HIDDEN） | 禁止自动删除 HISTORY 文件 |

开启 AOF 后的磁盘布局：

```text
appendonlydir/
├── appendonly.aof.1.base.rdb        # BASE：重写时生成的 RDB 快照（混合模式）
├── appendonly.aof.1.incr.aof        # INCR：上次重写以来的写命令（RESP 文本）
└── appendonly.aof.manifest          # 清单：记录生效的 base/incr、序号与类型
```

**实践**：备份时把整个 `appendonlydir/`（含 manifest）一起拷走——只拷 base 或 incr 中的某一个，加载时会因清单对不上而失败；manifest 是权威清单，目录里「多出来的孤儿文件」不参与加载。

---

## 7. 恢复流程：加载顺序、空 AOF 边界与修复工具

### 7.1 启动加载：AOF 永远优先

**结论**：`appendonly yes` 时**只走 AOF 加载**，RDB 完全不参与——官方文档口径是「AOF is guaranteed to be the most complete」。入口在 `server.c#loadDataFromDisk`：

```c
void loadDataFromDisk(void) {
    if (server.aof_state == AOF_ON) {
        int ret = loadAppendOnlyFiles(server.aof_manifest);
        if (ret == AOF_FAILED || ret == AOF_OPEN_ERR)
            exit(1);                                   /* 加载失败直接退出 */
        if (ret != AOF_NOT_EXIST)
            serverLog(LL_NOTICE, "DB loaded from append only file: %.3f seconds", ...);
    } else {
        ...
        int rdb_load_ret = rdbLoad(server.rdb_filename, &rsi, rdb_flags);
        ...
    }
}
```

`aof.c#loadAppendOnlyFiles` 按 manifest 顺序加载：先 BASE（若为 RDB 格式走 6.2 的识别路径），再逐个 INCR 回放命令。规则：

- **截断只容忍最后一个文件**：base 或最后一个 incr 文件末尾不完整可以救（见 7.3）；「截断发生在中间文件」被视为致命错误（`Fatal error: the truncated file is not the last file`）。
- **空的 incr 文件视为正常**（源码注释：空 incr 不算 `AOF_EMPTY`）。
- manifest 里登记了文件但磁盘上不存在 → `AOF_FAILED`，启动退出。

```mermaid
flowchart TD
    A["启动 loadDataFromDisk"] --> B{"appendonly = yes？"}
    B -->|否| C["rdbLoad 加载 dump.rdb<br/>CRC64 校验失败 → 启动中止"]
    B -->|是| D["loadAppendOnlyFiles<br/>按 manifest 先 base 后 incr"]
    D --> E{"文件状态"}
    E -->|"manifest 无 base 也无 incr"| F["AOF_NOT_EXIST<br/>不报错、不回退 RDB → 空库启动"]
    E -->|"文件存在但内容为空"| G["AOF_EMPTY<br/>同样空库启动，RDB 不参与"]
    E -->|"末尾命令不完整"| H{"aof-load-truncated？"}
    H -->|yes（默认）| I["截断到最后一个完整命令<br/>AOF_TRUNCATED，正常启动"]
    H -->|no| J["报错退出<br/>需 redis-check-aof --fix"]
    E -->|"文件中部损坏"| K["加载失败 exit(1)<br/>redis-check-aof --fix 截断修复"]
```

### 7.2 AOF 优先的边界：AOF 存在但为空 → 数据全空

**结论**：这是 AOF 优先原则最锋利的边界——**只要 `appendonly yes`，启动数据就只取决于 AOF 文件的内容，哪怕它什么都没有**。两种空法：

- AOF 文件存在但内容为空：`loadSingleAppendOnlyFile` 返回 `AOF_EMPTY`（base 为空时会透传返回），加载「成功」，启动后是空库；
- AOF 刚开启、manifest 里还没有任何 base/incr：返回 `AOF_NOT_EXIST`，`loadDataFromDisk` 不报错也不回退，同样是空库。

两种情况下，**磁盘上明明存在的 dump.rdb 都不会被加载**。典型案例：误删了 `appendonlydir/` 后重启，以为有 RDB 兜底，结果空库上线。**规避**：① 临时恢复数据用 `appendonly no` 启动（走 RDB），或把 RDB 复制为 base 文件并手写 manifest（熟悉格式后再做）；② 监控 `aof_current_size` 骤降告警；③ 删 AOF 目录前先停写。

### 7.3 aof-load-truncated 与 redis-check-aof --fix

**结论**：AOF 末尾不完整（宕机时最后一条命令写到一半、或 MULTI/EXEC 未收尾）默认可以自愈；文件**中部**损坏则必须用 `redis-check-aof --fix` 截断修复。

- `aof-load-truncated yes`（默认）：`loadSingleAppendOnlyFile` 记录「最后一个合法命令的偏移 `valid_up_to`」，遇到意外 EOF 时警告并 `truncate` 到该偏移，返回 `AOF_TRUNCATED` 继续启动；不完整的 MULTI/EXEC 会回退到事务开始前的偏移（源码日志 `Revert incomplete MULTI/EXEC transaction in AOF file`）。
- `aof-load-truncated no`：任何不完整都报错退出。
- `redis-check-aof --fix`：离线工具，分析文件直到第一个非法位置，`--fix` 会把文件截断到最后一个完整命令处（交互式确认）。7.0 的多部分 AOF 直接把 manifest 路径传给工具即可按清单分析整个 AOF 集合（工具支持以官方文档口径为准）。
- **代价**：截断意味着丢失尾部命令——修复后建议立刻 `BGREWRITEAOF` 收缩一次，并从备份核对数据完整性。

### 7.4 RDB 校验失败的处理

**结论**：RDB 的 CRC64 校验失败或版本头非法，`rdbLoadRio` 返回 `C_ERR` 并调用 `rdbReportCorruptRDB`，启动中止。处理顺序：

1. 用 `redis-check-rdb` 检查文件（它是 `redis-check-aof` 的姊妹工具，可读出文件元信息与校验状态）；
2. 从异地备份拿更早的健康快照（见 9.4）；
3. 应急手段：`rdbchecksum no` 跳过校验启动（IMMUTABLE 配置，需改配置文件重启）——**仅确认损坏范围可接受时使用**，跳过校验意味着内存里可能装进坏数据。

---

## 8. 持久化与主从复制的相互影响

### 8.1 子进程互斥：bgsave 期间不再 bgsave

**结论**：同一实例上 RDB 保存与 AOF 重写是互斥的（`server.c#redisFork` 的 `isMutuallyExclusiveChildType` 检查），快照进行中：自动 save 规则不触发、BGSAVE 失败、BGREWRITEAOF 只排队；反之亦然。官方文档原文：「Redis >= 2.4 makes sure to avoid triggering an AOF rewrite when an RDB snapshotting operation is already in progress, or allowing a BGSAVE while the AOF rewrite is in progress. This prevents two Redis background processes from doing heavy disk I/O at the same time.」

**衍生影响**：

- 全量同步、自动重写、定时快照可能互相推挤——写入高峰 + 主从重建同时发生时，fork 毛刺会叠加；
- SHUTDOWN 时两者都要收尾：先 kill 子进程（AOF 处于 `AOF_WAIT_REWRITE` 初始重写未完成时拒绝退出，除非 `FORCE`），再 flush+fsync AOF，最后同步保存 RDB（见 2.1）。

### 8.2 全量同步复用 RDB：repl-id/repl-offset 写进快照

**结论**：主从全量同步的「RDB 传输」与 RDB 持久化共用同一套生成代码（`rdb.c`），区别只在输出端（磁盘文件 vs socket/管道）。`rdbPopulateSaveInfo` 会把主节点的 repl-id、repl-offset 作为 aux 字段写进 RDB；从节点加载后恢复这个复制身份，重启/故障切换后才有机会做部分重同步而不是再走全量。这也解释了 `loadDataFromDisk` 里对 `rsi.repl_id` 的恢复逻辑。主从复制全流程见 [主从复制与哨兵](replication-and-sentinel.md)。

### 8.3 从节点要不要开持久化

**结论**：**要开，且建议从节点也开 AOF（everysec + 混合）+ 保留 RDB**。理由：

- 官方持久化文档没有直接给出「从节点持久化」的处方（这一点是文档未覆盖的，以下为实践共识）：主从切换后，新主节点往往是原从节点——它自己没有持久化，故障切换后第一个重启就把数据归零；
- RDB 挂在从节点做还有一层好处：主节点少 fork 一次，毛刺集中在从节点；
- 「主节点只开 AOF、从节点做 RDB 备份」是常见变体——注意互斥规则（8.1）意味着**同一实例**上两者仍会错开执行，不会互相打断，只是都要占 fork 时机。

**追问：能不能所有节点都不持久化，靠跨机房多副本？** 纯缓存场景可以（丢全量重预热）；把 Redis 当存储用的场景不行——持久化是最后一道防线。

---

## 9. 选型与运维：生产配置、监控指标与备份策略

### 9.1 生产配置建议

| 场景 | 推荐配置 | 理由 |
| --- | --- | --- |
| 通用缓存 / 主节点 | `appendonly yes` + `appendfsync everysec` + `aof-use-rdb-preamble yes`（默认）+ 保留默认 save 规则或 `save ""`（交给从节点做 RDB） | AOF 兜秒级数据；主节点少一次 fork |
| 纯缓存（丢了可预热） | `appendonly no` + 默认 save 规则 | AOF 的 write/fsync 开销全省 |
| 承担全量同步的主节点 | `repl-diskless-sync yes`（7.0 起默认）+ `repl-diskless-sync-delay 5` | 磁盘慢的机器省一次 RDB 落盘 |
| 只读从节点 / 备份机 | AOF everysec + 混合 + 保留 save 规则 | 故障切换后新主自己有完整持久化 |
| 金融 / 计费类 | `appendfsync always` + 磁盘性能余量充足 | 最多丢 1 条，靠 group commit 摊薄成本 |
| 延迟敏感 + 重写频繁 | `no-appendfsync-on-rewrite yes` 谨慎启用 | 缓解抢盘毛刺，但拉长重写期间丢失窗口 |

通用约束：`maxmemory` ≤ 机器内存 70%~80%（给 COW 留余量）；单实例内存建议 ≤ 10~16GB（fork 与全量同步代价上限）；THP 关闭（2.4）。

### 9.2 监控指标

| 指标（INFO） | 所在节 | 含义与告警建议 |
| --- | --- | --- |
| `rdb_last_bgsave_status` | Persistence | 上次 BGSAVE 结果；`err` 常见于 fork 失败或磁盘问题，需立即处理（全量同步会连带失败） |
| `rdb_changes_since_last_save` | Persistence | 自上次快照的写命令数；配合 save 规则预估下次快照时间 |
| `rdb_last_bgsave_time_sec` / `rdb_current_bgsave_time_sec` | Persistence | 上次/当前快照耗时；持续变长要查 COW 与磁盘 |
| `aof_enabled` / `aof_rewrite_in_progress` / `aof_pending_rewrite` | Persistence | AOF 状态与重写排队 |
| `aof_last_bgrewrite_status` / `aof_last_write_status` | Persistence | 重写结果 / 写入结果；`err` 时 Redis 已在拒绝写入 |
| `aof_current_size` / `aof_base_size` | Persistence | 当前 AOF 总量 / 上次重写基准；突降告警对应 7.2 的空 AOF 事故 |
| `aof_buffer_length` | Persistence | 待 write 的 `aof_buf` 长度；堆积说明磁盘写不动 |
| `aof_delayed_fsync` | Stats | write 被推迟满 2 秒的次数（4.3）；持续增长 = 磁盘 fsync 能力不足 |
| `latest_fork_usec` | Stats | 最近一次 fork 耗时（µs，2.3）；毛刺超 SLA 需拆分实例或关 THP/调快照频率 |
| `total_forks` / `stat_fork_rate` | Stats | fork 次数与速率，用于容量规划 |

延迟侧配合 `LATENCY DOCTOR` 与 `redis-cli --latency-history` 观测 fork/fsync 引发的周期性毛刺，排障手册见 [性能排障](performance-and-troubleshooting.md)。

### 9.3 fork 时间与内存大小的经验关系

- 机制上 fork 耗时 ∝ 页表大小 ∝ 实例内存，`stat_fork_rate` 可直接换算：fork 耗时 ≈ `used_memory / stat_fork_rate`；
- 量级参考（社区共识，非官方数字）：普通虚拟机每 GB 几毫秒到二十毫秒；10GB 实例几十毫秒到上百毫秒；配大页或 NUMA 拓扑差的机器会更差。**以 `latest_fork_usec` 实测为准。**
- 降低 fork 影响的手段按优先级：控制单实例内存 → 关 THP → 降低快照/重写频率（`auto-aof-rewrite-percentage` 调大）→ 把 RDB 挪到从节点 → 上 Cluster 拆分。

### 9.4 定时备份策略

**结论**：持久化解决「进程重启不丢数据」，不解决「机器没了/数据写坏了」。冷备必须独立于 Redis 做：

1. 每天低峰在从节点（或专用备份节点）触发 `BGSAVE`；
2. 拷贝 dump.rdb 到对象存储/异地，**保留多版本**（按天、按周）——RDB 损坏或误操作时才有回退点；
3. 开了 AOF 的实例把整个 `appendonlydir/` 一并备份（6.3）；
4. 定期做恢复演练：用备份文件起一个一次性实例验证能加载、数据量对得上。
5. **备份前先快照现场**：任何数据事故（见 10.1）第一步都是把当前 RDB/AOF 拷贝走再动手修。

---

## 10. 边界案例集

### 10.1 误操作恢复：先 dump 快照，再处理现场

**结论**：`FLUSHALL`/误删 key 的抢救顺序永远是「先保住现场，再谈恢复」——因为 AOF 会把误操作也持久化下来，一旦重写完成或重启加载，误操作就固化了。

```bash
# 1. 立即停止对实例的写入（客户端限流 / 维护模式）
redis-cli BGSAVE                       # 先拿一份此刻的 RDB 快照
cp /data/dump.rdb /backup/dump.rescue.rdb   # 现场快照异地保存
cp appendonlydir/appendonly.aof.*.incr.aof /backup/   # AOF 现场一并保留

# 2. 从 AOF 抢救：误操作若在最后一个 incr 文件里，用 redis-check-aof
#    分析到第一个错误点；手工/工具截断 FLUSHALL 之后的命令再加载
# 3. 或从历史备份恢复：停机 → 用备份的 dump.rdb（或 base）启动 → 追回增量
```

- 如果误操作之后已有大量新写入：以「备份 RDB + 截断后的 AOF 增量」拼装恢复，丢失窗口 = 误操作到截断点之间的写入，需业务确认；
- 抢救期间绝不能让自动重写跑完（`BGREWRITEAOF` 会把 FLUSHALL 固化成干净的新文件，现场就没了）。

### 10.2 fork 失败：cannot allocate memory 与 vm.overcommit_memory

**结论**：BGSAVE 日志出现 `Can't save in background: fork: Cannot allocate memory`、`INFO` 里 `rdb_last_bgsave_status:err`，而机器内存明明够用——多半是内核 overcommit 策略不允许 fork 预留地址空间。

- 机制：fork 时子进程按「父进程当前地址空间」建 VMA/页表，内核按 `vm.overcommit_memory` 策略审批；`2`（严格模式）或 `0` 且启发式偏保守时，大内存实例的 fork 可能被拒绝；
- 处置：`sysctl vm.overcommit_memory=1`（Redis 官方部署文档的建议值）；顺带检查 swap 是否被禁用/过小（COW 挤压时需要换出空间）；
- **连带影响**：fork 失败期间全量同步拿不到 RDB，从节点连不上；自动 save 规则持续失败，`lastbgsave_try` 会记录，需要人工介入而不是等自愈。

### 10.3 AOF 磁盘满：写拒绝与恢复

**结论**：磁盘满 → write 短写 → Redis `ftruncate` 掉半截命令并把 `aof_last_write_status` 置 `C_ERR`，**此后拒绝所有写命令（返回错误），读不受影响**；磁盘清出空间后由 `serverCron` 每秒重试 flush，成功即自动恢复写权限，全程不需要重启。

| fsync 策略 | 磁盘满时的行为 |
| --- | --- |
| `always` | write/fsync 失败 → **进程 exit(1)**（认为无法恢复） |
| `everysec` / `no` | 拒写 + 保留 `aof_buf` 重试，磁盘恢复后自愈 |

**实践**：监控磁盘使用率与 `aof_last_write_status`；给 AOF 磁盘留出「重写期间 base + incr 共存」的双份空间，否则重写本身就可能把盘写满（这是 7.0 相比 6.x 改善后仍存在的空间峰值需求）。

### 10.4 其他值得记录的边界

| 案例 | 行为 | 要点 |
| --- | --- | --- |
| `SHUTDOWN` 时初始 AOF 重写未完成（`AOF_WAIT_REWRITE`） | 拒绝退出（`Writing initial AOF, can't exit.`），`FORCE` 才退 | 刚 `CONFIG SET appendonly yes` 后立刻重启会碰到 |
| SIGTERM（`kill`）退出 | `SHUTDOWN_NOSAVE`：不保存 RDB；AOF 仍会 flush | 用 `redis-cli shutdown` 才走完整保存路径 |
| AOF 重写连续失败 | `aofRewriteLimited` 退避重试（1→2→…→60 分钟） | 避免失败风暴产生大量 incr 文件 |
| manifest 损坏/孤儿文件 | 以 manifest 为准，多余文件不参与加载 | 备份必须整目录拷贝（6.3） |
| `aof-load-truncated no` + 宕机截断 | 启动失败，需 `--fix` | 默认 yes，一般不建议改 |
| 重写期间 `no-appendfsync-on-rewrite yes` | fsync 全部延后 | 丢失窗口拉长，谨慎常开（4.5） |

---

## 11. 高频追问集

**Q1：RDB 和 AOF 同时开启，重启加载谁？**
AOF。`loadDataFromDisk` 判断的是 `aof_state`，开了 AOF 就只走 AOF 分支；官方口径「AOF 保证最完整」。

**Q2：AOF 开着但文件为空/缺失，重启会怎样？**
空库启动，RDB 不参与加载。判断依据是 `appendonly` 开关而非文件是否有数据（7.2）。这是面试和事故里最容易翻车的一条。

**Q3：everysec 实际能丢多少数据？**
正常 ≤ 1 秒（fsync 调度间隔）；磁盘慢时 write 被推迟最长 2 秒后强写，最坏约 3 秒量级；且注意「丢 1 秒」不保证覆盖崩溃瞬间整个 `aof_buf`。

**Q4：everysec 的 2 秒阈值到底量的是什么？**
「write 被推迟的时长」超过 2 秒，起点是开始推迟的那一刻（`aof_flush_postponed_start`），不是上次 fsync 完成的时间。超过后 `aof_delayed_fsync++` 并放弃等待直接 write（4.3）。

**Q5：BGSAVE 和 AOF 重写能同时跑吗？**
不能。`redisFork` 对互斥子进程类型直接返回失败；`BGREWRITEAOF` 在快照进行中只返回「已调度」。互斥的目的是不让两个后台进程同时重 IO（8.1）。

**Q6：fork 为什么阻塞？怎么量化？**
复制页表（不复制数据），耗时 ∝ 内存。`INFO stats` 的 `latest_fork_usec` 就是上次 fork 的微秒数；`stat_fork_rate` 可反推耗时（9.3）。缓解：控内存、关 THP、降频、挪从节点。

**Q7：THP 为什么对持久化是灾难？**
COW 复制粒度从 4KB 变 2MB，写 1 字节就复制整页，内存放大与延迟最多恶化 512 倍（2.4）。属内核机制，任何做 fork 快照的进程（Redis、MongoDB）都要关。

**Q8：7.0 的 AOF 重写比 6.x 好在哪？**
去掉了 `aof_rewrite_buf`：主进程 fork 前直接切新 incr 文件，新命令边产生边落盘，不再内存缓冲 + 事后追加。内存翻倍与追加阻塞问题消失，失败恢复天然安全（5.3 ~ 5.4）。

**Q9：manifest 文件是干什么的？坏了会怎样？**
多部分 AOF 的权威清单，记录生效的 base/incr 与序号；加载严格按它执行，更新走「临时文件 + fsync + rename」原子替换。目录里不被它引用的文件不参与加载。

**Q10：混合持久化到底混的是什么？**
重写时 base 直接生成 RDB（`rdbSaveRio`），incr 是命令流；加载时读前 5 字节 `"REDIS"` 识别 RDB 格式（6.1 ~ 6.2）。4.0~6.x 是「单文件 RDB 前缀 + 命令尾」，7.0 起是「base + incr 分文件」。

**Q11：redis-check-aof --fix 的原理？**
找到第一个非法位置，截断到最后一个完整命令的边界。只救「尾部截断/末尾损坏」；中部损坏截断会丢大量数据，应从备份恢复。多部分 AOF 传 manifest 即可全量分析。

**Q12：AOF 磁盘满了会怎样？**
everysec/no：短写截断 + 拒绝写入（读正常），磁盘恢复后每秒重试自愈；always：直接 exit(1)（10.3）。

**Q13：主节点关 RDB 只开 AOF 行吗？**
行，且常见；但要保证至少有一个从节点开着 RDB（供冷备），且全量同步该由谁出 RDB 要想清楚（无盘模式可让主节点免落盘）。官方不建议只开 AOF——定期 RDB 对备份、快速重启、防 AOF 引擎 bug 都有价值。

**Q14：重写期间写入压力大会不会丢数据？**
7.0 起不会——新命令直接写 incr 文件，重写失败时「旧 base + 已有 incr + 新 incr」就是完整数据。6.x 及以前靠 aof_rewrite_buf，内存可能翻倍。

**Q15：为什么 SHUTDOWN 可能比 BGSAVE 还慢？**
SHUTDOWN 走同步 `rdbSave`（配置了 save 规则时），主线程自己写 RDB；AOF 开启时还要先 flush+fsync。数据量大时退出本身就卡住（2.1）。

---

## 12. 参考资料

- Redis 源码（7.4 分支）：`src/rdb.c`（`rdbSaveBackground`、`rdbSaveRio`、`rdbSaveToSlavesSockets`、`rdbLoadRio`）、`src/aof.c`（`feedAppendOnlyFile`、`flushAppendOnlyFile`、`rewriteAppendOnlyFileBackground`、`openNewIncrAofForAppend`、`backgroundRewriteDoneHandler`、`loadAppendOnlyFiles`）、`src/server.c`（`redisFork`、`serverCron`、`loadDataFromDisk`、`finishShutdown`、`initServerConfig`）、`src/rewrite.c`、`src/config.c`
- Redis 官方文档：[Persistence](https://redis.io/docs/latest/operate/oss_and_stack/management/persistence/)（RDB 快照、AOF、多部分 AOF、备份建议）
- Redis 官方博客：*Redis 7.0 Multi Part AOF*（多部分 AOF 设计动机，与 `aof.c` 源码注释互为印证）
- Redis 官方文档：`SHUTDOWN`、`BGSAVE`、`BGREWRITEAOF`、`INFO` 命令页
- 《Redis 设计与实现》黄健宏 —— RDB/AOF 的入门级系统讲解（以 3.x 源码为底，重写机制部分与 7.0 有代差，注意区分）
- 《Redis 开发与运维》付磊 —— 持久化运维与故障案例

---

## 附：一页速记

**RDB**
1. BGSAVE = fork 子进程写快照；fork 复制的是页表不是数据，耗时 ∝ 内存，看 `latest_fork_usec`。
2. 快照一致性来自 COW：主进程改页才复制；最坏内存翻倍，THP 开启时放大 512 倍——必须关。
3. 文件 = `REDIS` 版本头 + aux 元数据 + 逐 db 逐 key（SELECTDB/RESIZEDB/EXPIRETIME opcode）+ EOF + CRC64；string > 20B 才试 LZF，省 ≥4B 才落盘。
4. 子进程互斥：bgsave 期间不再 bgsave、不重写；SHUTDOWN 同步保存，SIGTERM 不保存。

**AOF**
5. 写命令三段旅程：propagate → `aof_buf` → beforeSleep `write(2)` → fsync；fsync 策略 always（主线程同步）/ everysec（bio 异步）/ no（交内核）。
6. everysec 的 2 秒：后台 fsync 未完成时 write 推迟最多 2 秒，超时强写并 `aof_delayed_fsync++`——量的是「推迟时长」，不是「距上次 fsync」。
7. write 失败：短写先 ftruncate，非 always 策略拒写自愈，always 直接退出。
8. 重写 = 按当前内存生成最小命令集（rewrite.c 拆批量 RPUSH/SADD…），不读旧 AOF。
9. 7.0 多部分 AOF：base + incr + manifest；重写时主进程 fork 前先切新 incr，没有 aof_rewrite_buf；manifest 原子替换是唯一真相源。

**混合与恢复**
10. 混合持久化（4.0 引入默认 no，5.0 起默认 yes）：重写时 base 就是 RDB，incr 是命令；加载靠前 5 字节 `"REDIS"` 识别。
11. 恢复永远 AOF 优先——**AOF 为空也是空库**，RDB 不兜底；备份要整目录（含 manifest）。
12. 末尾截断默认自愈（`aof-load-truncated yes`），中部损坏用 `redis-check-aof --fix`；RDB CRC 失败默认拒绝启动。

**运维**
13. 生产基线：AOF everysec + 混合 + 从节点留 RDB；`maxmemory` 留 COW 余量；单实例 ≤ 10~16GB。
14. 四个必盯指标：`rdb_last_bgsave_status`、`aof_last_write_status`、`aof_delayed_fsync`、`latest_fork_usec`。
15. 事故第一原则：先 `BGSAVE` + 拷走 RDB/AOF 现场再修复；fork 失败查 `vm.overcommit_memory`；磁盘满不用重启，清盘自愈。

> 一句话收束：**持久化的所有取舍，本质都是「把崩溃瞬间的内存状态，以什么代价、什么粒度搬到磁盘上」——RDB 选了粗粒度低代价，AOF 选了细粒度高代价，而重写和多部分 AOF 是给细粒度方案续命的手段。**

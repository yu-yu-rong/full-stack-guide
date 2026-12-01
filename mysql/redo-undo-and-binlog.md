# 日志系统：redo、undo、binlog 与两阶段提交

> 一句话概括：InnoDB 用 redo log 保证「已提交的修改崩溃后不丢」，用 undo log 保证「未提交的修改能回滚、旧版本能读」，Server 层用 binlog 保证「修改能在别的实例上重放」；
> 两阶段提交把 redo 与 binlog 的一致性钉在同一个事实上——**binlog 是否完整落盘**，崩溃恢复的所有判定都围绕它展开。

预计阅读时间：大约 75 分钟

所属主题：[MySQL 常见面试题总结](summary.md)

版本基线：本文以 MySQL 8.0（InnoDB）为基线，源码锚点采用「源码文件#函数名」格式（如 `binlog.cc#MYSQL_BIN_LOG::ordered_commit`），已对照 mysql/mysql-server 8.0 分支源码与官方文档核实；8.4 LTS / 9.x 差异在相关小节单独注明。

---

## 0. 阅读路线

| 读者 | 建议阅读 | 关注点 |
| --- | --- | --- |
| 初级 / 刚接触 MySQL | 第 1 章、2.1~2.4、3.1~3.2、4.1~4.2、第 9 章 Q1/Q6 | 三种日志各管什么、WAL 为什么快、binlog 三格式 |
| 中级 / 日常开发 | 全部，重点 2.4~2.5、3.4、4.4、5.1~5.3、8.3 | 刷盘参数与丢数据边界、两阶段提交与崩溃恢复判定、双 1 |
| 高级 / 准备面试 | 2.2~2.3、2.6、3.3、5.2~5.5、第 6 章、第 7 章、第 9 章 | LSN/checkpoint、内部 XA 源码路径、组提交三阶段、doublewrite 与 torn page |
| 选型 / 做架构 | 第 6 章、7.5、第 8 章、9 章 Q4/Q12 | 持久性与吞吐的交换、丢数据场景矩阵、不同业务的参数组合 |

目录：

1. WAL：为什么先写日志再写数据页
2. redo log：物理日志与崩溃恢复
3. undo log：逻辑日志、回滚与 MVCC
4. binlog：Server 层逻辑日志
5. 两阶段提交：redo 与 binlog 的一致性契约（重点）
6. 组提交：把 fsync 摊薄
7. doublewrite：部分页写的最后一道防线
8. 三日志对比与丢数据场景
9. 高频追问集
10. 参考资料

附：一页速记

---

## 1. WAL：为什么先写日志再写数据页

**结论**：WAL（Write-Ahead Logging）的规则只有一条——**修改数据页之前，先把描述这次修改的日志持久化**。提交事务时只需要保证日志落盘，数据页可以留在内存里由后台慢慢刷；崩溃后用日志重放补齐。它用「顺序写日志」替代「随机写数据页」，同时拿到了性能和崩溃安全。

### 1.1 机制：直接刷数据页为什么不行

假设没有 WAL，`COMMIT` 时把本次修改过的数据页直接刷盘：

- **随机 IO 贵**。一个事务可能改了分散在几十个表空间文件里的页，每页 16KB（`innodb_page_size` 默认值），刷盘是随机写；而日志是追加写，一段连续字节。机械盘上顺序写与随机写差一到两个数量级；SSD 上随机写也有擦除放大与 FTL 映射开销，且每次 `fsync` 的延迟成本躲不掉。
- **刷一半崩溃怎么办**。数据页刷到一半断电，页内新旧数据混杂（torn page，见第 7 章），既不是修改前也不是修改后，无法直接使用。
- **写放大**。只改一行里 10 个字节，也要刷整页 16KB；多个事务改同一页还要重复刷。

WAL 把「持久化」的对象从**数据页**换成**日志记录**：

```text
事务修改页（内存，buffer pool）
   │
   ├─ 生成 redo 记录（物理：某页某偏移做了什么）──► log buffer ──► 顺序追加到 redo 文件
   ├─ 生成 undo 记录（逻辑：反向操作）──────────► 回滚段（本身也受 redo 保护）
   │
COMMIT：只需 redo（+binlog）落盘，数据页不必落盘
   │
后台：checkpoint 推进时把脏页刷回数据文件（随机写，但可以合并、攒批、异步）
   │
崩溃重启：从 checkpoint LSN 重放 redo，把没来得及刷的修改补回来
```

关键交换：**提交路径上只剩顺序写日志这一件慢事**，随机写数据页被挪到后台，可以合并相邻页、按 LSN 攒批、用多个 IO 线程并行。代价是崩溃恢复需要重放一段日志（恢复时间取决于 checkpoint 落后多少），以及日志本身占用磁盘与写带宽。

### 1.2 三种日志的分工

WAL 是思想，MySQL 里落地成三种各司其职的日志（详细对比见第 8 章）：

| 日志 | 层 | 回答的问题 |
| --- | --- | --- |
| redo log | InnoDB 引擎层 | 崩溃后，已提交的修改怎么找回来？ |
| undo log | InnoDB 引擎层 | 未提交的修改怎么撤销？别的事务怎么读到旧版本？ |
| binlog | Server 层 | 这些修改怎么在从库重放、怎么恢复到某个时间点？ |

一个容易混淆的点：**redo 保证的「不丢」是有条件的**，条件就是刷盘参数（2.4）；binlog 保证的「能重放」也是有条件的，条件是 `sync_binlog`（4.4）。两者都配成最安全值，就是常说的「双 1」（8.3）。

### 1.3 边界与实践

- WAL 不是 MySQL 独创：PostgreSQL 的 WAL、RocksDB 的 WAL + memtable、etcd 的 raft log 都是同一思想——**把随机写转化为顺序写，把持久化与可见性解耦**。
- 边界：WAL 只保证「日志里有的能恢复」，不保证「日志一定及时落盘」。落盘时机由参数控制，这是性能与持久性的交换点，也是面试追问的富矿。
- 实践：写密集实例调优的第一梯队参数就是 `innodb_flush_log_at_trx_commit`、`sync_binlog`、redo 容量、`innodb_log_buffer_size`，而不是先去动 SQL。

**追问：为什么提交时不直接把数据页刷盘，这样不是更简单？**
期望答案：简单但既慢又不安全。慢在随机 IO 与整页写放大；不安全在页刷一半崩溃会产生 torn page，且没有日志就无法知道「哪些修改该有而没有」。WAL 用顺序写日志把持久化成本降到最低，数据页延迟刷盘由 checkpoint 机制兜底，崩溃后按日志重放即可。

---

## 2. redo log：物理日志与崩溃恢复

**结论**：redo log 是 InnoDB 引擎层的**物理日志**，记录「在某个数据页的某个偏移上做了什么修改」；它循环写、固定容量，用 LSN 定序，用 checkpoint 标记「这之前的修改都已经刷进数据页」。崩溃恢复从 checkpoint LSN 开始重放，把已提交但没刷盘的修改补回来。

### 2.1 物理日志与 mtr

redo 记录的不是 SQL，而是页内修改，例如「space 5、page 1024、offset 96 处插入一条记录」。InnoDB 把一组相关的页修改打包成一个 **mini-transaction（mtr）**：mtr 是 redo 的原子单位，一个 mtr 的日志要么全部重放要么全部不重放（比如 B+ 树页分裂涉及两个页的修改，必须原子）。mtr 提交时把日志拷入全局 log buffer（`log0buf.cc#log_buffer_write`），并推进 LSN。

物理日志的好处：

- **重放快且幂等**：恢复时按页定位、按偏移写入，不需要解析 SQL、不需要优化器、不需要锁；重放前比较页上的 LSN，已经包含该修改的页直接跳过。
- **与引擎实现强绑定**：记录的是 InnoDB 页格式，别的引擎、别的版本读不懂——所以它只能用于本实例崩溃恢复，不能用于复制（复制交给逻辑层的 binlog）。

log buffer 由 `innodb_log_buffer_size` 控制，8.0 默认 16MB（8.4 LTS 起默认 64MB）。大事务的 redo 先在 buffer 里攒着，提交时一次性写出，避免事务执行中途反复写盘；buffer 不够时也会中途写出（此时尚未提交，崩溃后这些修改会被 undo 回滚，不影响一致性）。

### 2.2 LSN 与循环写

**LSN（Log Sequence Number）** 是 redo 的全局单调递增字节偏移：每产生一个字节的 redo，LSN 加一。几个关键 LSN（`SHOW ENGINE INNODB STATUS` 的 LOG 段可见）：

| LSN | 含义 |
| --- | --- |
| Log sequence number | 当前最新产生的 redo 位置（write pos） |
| Log flushed up to | 已经 fsync 到磁盘的位置 |
| Pages flushed up to | 最老脏页对应的 LSN（刷脏进度） |
| Last checkpoint at | checkpoint 位置：这之前的修改都已落数据页 |

redo 文件是**固定容量的环形空间**：

```text
        ┌──────────────────────────────────────────────┐
        │  已刷盘、可覆盖区域   │   尚未刷盘、不可覆盖区域  │
        └──────────────────────────────────────────────┘
                              ▲                        ▲
                          checkpoint                write pos
        （checkpoint 之前的 redo 已完成使命，可以被新日志覆盖）
```

- **write pos** 是当前写入位置，边写边后移；**checkpoint** 是「已刷脏页」的边界，边刷边后移。
- 两者之间是「还没刷进数据页的修改」对应的 redo，**绝不能覆盖**——覆盖了崩溃就找不回来了。
- write pos 追上 checkpoint（环形空间写满）时，必须停下来推进 checkpoint：把脏页刷盘（`log0chkp.cc#log_checkpointer` 线程周期性执行 `log_checkpoint`）。这就是「redo 写满导致写入抖动」的根源。

checkpoint 推进与刷脏的关系见 [Buffer Pool 与内存管理](buffer-pool-and-memory.md)；页结构见 [InnoDB 存储结构](innodb-storage-structure.md)。

8.0.30+ 的容量管理有软/硬两道限：逻辑容量接近上限（约 30/32）时用户线程被暂停等待刷脏，error log 出现 `Redo log writer is waiting for a new redo log file`（MY-013865）警告；硬上限绝不允许越过（官方 MySQL Days 2023 演讲材料口径）。**redo 容量不是越大越好也不是越小越好**：太小则频繁刷脏、写入抖动；太大则崩溃恢复要重放的日志更多、恢复更慢。经验法则是能容纳峰值约一小时的写入量（官方 Optimizing InnoDB Redo Logging 建议）。

### 2.3 write 与 flush 是两件事

理解刷盘参数前必须分清两个动作：

- **write**：把 log buffer 的内容写进 redo 文件——此时数据进了**操作系统页缓存**，mysqld 崩溃不丢（OS 还活着），但 OS 崩溃/断电会丢。
- **flush（fsync）**：强制 OS 把页缓存落到磁盘——这才是真持久。

8.0.11 起 InnoDB 用专用线程做这件事（此前由用户线程自己写）：`log0write.cc#log_writer` 负责 write，`log0write.cc#log_flusher` 负责 fsync，`log_write_notifier` / `log_flush_notifier` 负责唤醒等待的提交线程；提交线程调用 `log0write.cc#log_write_up_to` 等待「自己的 LSN 已落盘」。这组线程天然把多个事务的 write/fsync 合并（redo 组提交，见 6.3）。`innodb_log_writer_threads=OFF` 可退回用户线程模式（官方 8.4 release notes 仍提及该开关）。

另一个细节：`innodb_log_write_ahead_size` 让 redo 按块对齐预写，避免 OS 缓存块与 redo 块不对齐引发的 read-on-write（官方 Optimizing InnoDB Redo Logging）。

### 2.4 innodb_flush_log_at_trx_commit：持久性的三档开关

| 值 | 提交时做什么 | 每秒后台做什么 | mysqld 崩溃 | OS 崩溃 / 断电 |
| --- | --- | --- | --- | --- |
| 0 | 什么都不做 | write + flush 一次 | 最多丢约 1 秒已提交事务 | 最多丢约 1 秒 |
| 1（默认） | write + flush | — | 不丢（已 fsync） | 不丢（已 fsync） |
| 2 | 只 write（进 OS 缓存） | flush 一次 | 不丢（OS 缓存还在） | 最多丢约 1 秒 |

三个必须说清的边界：

1. **「每秒一次」不是硬保证**。官方文档明确：受进程调度影响，每秒一次的 write/flush 并不保证严格每秒发生，所以 0/2 档的丢失窗口是「约 1 秒」而非精确 1 秒。
2. **1 档也不是绝对不丢**。官方 Replication and Shutdowns 一节提醒：操作系统或磁盘硬件可能谎报 flush 完成（写缓存掉电无保护等），此时仍可能丢。双 1 是 MySQL 层面能给出的最强承诺，不是物理世界的绝对承诺。
3. **0 档连 write 都不在提交时做**，所以 mysqld 进程崩溃（OS 没崩）也会丢；2 档提交时已 write 进 OS 缓存，mysqld 崩溃不丢，只有 OS 崩溃/断电才丢。这是 0 与 2 的本质区别，面试常考。

### 2.5 崩溃恢复：从 checkpoint LSN 重放

重启后 InnoDB 的恢复主链路（`log0recv.cc`）：

1. `log0recv.cc#recv_recovery_from_checkpoint_start`：读各 redo 文件头里记录的 checkpoint LSN，取最新者作为恢复起点（官方 Redo Log 一节：recovery starts at the latest checkpoint LSN）。
2. `log0recv.cc#recv_scan_log_recs`：从 checkpoint 顺序扫描日志，按 mtr 边界切分、校验。
3. `log0recv.cc#recv_parse_log_recs`：解析每条记录，按「space id + page no」哈希进内存表（同一页的修改聚到一起）。
4. `log0recv.cc#recv_apply_hashed_log_recs`：逐页应用——先读入数据页，比较页 LSN 与记录 LSN，跳过已包含的修改（幂等），补上缺失的修改。
5. redo 重放完成后，**用 undo 回滚未提交事务**（包括恢复出来的 prepared 事务中 binlog 不完整的那些，见第 5 章），然后 `recv_recovery_from_checkpoint_finish` 收尾，对外提供服务。

注意顺序：**先 redo 后 undo**。redo 把页面恢复到「崩溃瞬间的状态」（包含未提交事务的修改），undo 再把未提交的部分撤销。undo 页本身的修改也受 redo 保护，所以这一步总是可行的。

### 2.6 8.0.30+：动态 redo 容量

8.0.30 是分水岭（官方 8.0.30 release notes 核实）：

| 项 | 8.0.30 之前 | 8.0.30 起 |
| --- | --- | --- |
| 容量控制 | `innodb_log_file_size`（默认 48MB）× `innodb_log_files_in_group`（默认 2） | `innodb_redo_log_capacity`，默认 100MB（104857600 字节） |
| 是否动态 | 否，改大小要重启 | **是**，`SET GLOBAL` 在线调整 |
| 文件形态 | datadir 下 `ib_logfile0`、`ib_logfile1` | `#innodb_redo` 目录下 32 个 `#ib_redoN` 文件，每个 = 容量/32；另有 `_tmp` 后缀的 spare 文件轮换 |
| 旧变量 | — | 两个旧变量被废弃（deprecated）；设置了 `innodb_redo_log_capacity` 时旧值被忽略，否则用旧值乘积推算容量 |

```sql
SET GLOBAL innodb_redo_log_capacity = 8589934592;   -- 在线扩到 8GB
SHOW STATUS LIKE 'Innodb_redo_log%';
-- capacity_resized / current_lsn / checkpoint_lsn / flushed_to_disk_lsn / logical_size ...
```

扩容立即生效但完全落实需要时间：容量调大后刷脏变缓、文件逐渐长大；调小后刷脏变激进、文件逐渐收缩（官方 Configuring Redo Log Capacity）。上限 128GB，8.0.34 起提高到 512GB（官方 Option and Variable Changes 核实）。8.4 LTS 中旧变量仍保留但标注 deprecated，新配置一律用 `innodb_redo_log_capacity`。

配套能力：**redo 归档**（8.0.17 起，`innodb_redo_log_archive_dirs` + `innodb_redo_log_archive_start()`），把 redo 额外顺序写一份到归档文件，供备份工具追赶，避免热备期间 redo 被覆盖导致备份失败——细节见 [备份与恢复](backup-and-recovery.md)。

**追问：redo 写满了会发生什么？怎么缓解？**
期望答案：write pos 追上 checkpoint，用户线程暂停等待刷脏推进 checkpoint，表现为写入抖动甚至短暂 hang，error log 有 MY-013865 警告。缓解：调大 redo 容量（8.0.30+ 在线可调）、提高刷脏能力（`innodb_io_capacity` / `innodb_io_capacity_max`、`innodb_page_cleaners`）、排查是否有长事务或突发大批量写。根本权衡是恢复时间 vs 写入平滑度。

---

## 3. undo log：逻辑日志、回滚与 MVCC

**结论**：undo log 是 InnoDB 引擎层的**逻辑日志**，记录反向操作（INSERT 记 DELETE、DELETE 记 INSERT、UPDATE 记反向 UPDATE）。它有两个用途：事务回滚，以及为 MVCC 提供行版本链。undo 按「undo 表空间 → 回滚段 → undo 槽 → undo log 段」组织，insert undo 提交即可清理，update undo 要等到没有任何 ReadView 需要它才能被 purge。

### 3.1 机制：反向操作与版本链

修改一行前，InnoDB 先把旧值写进 undo（`trx0rec.cc#trx_undo_report_row_operation`），再改聚簇索引记录，并把记录上的隐藏列 `DB_ROLL_PTR` 指向这条 undo——于是同一行的历史版本串成一条链：

```text
当前行（trx_id=100）──roll_ptr──► undo：旧值（trx_id=90）──► undo：更旧值（trx_id=72）──► ...
```

- **回滚**：沿链把反向操作执行回去。
- **一致性读**：别的事务按自己的 ReadView 判断当前版本是否可见，不可见就沿 roll_ptr 找旧版本重建——这就是 MVCC 的「版本链」，详见 [MVCC 与 ReadView](mvcc-and-readview.md) 与 [事务与隔离级别](transaction-and-isolation.md)。

undo 是逻辑日志意味着它记录的是「操作」而非「页内字节」，因此能跨页结构变化重建旧行；代价是重建要逐条反向执行，比 redo 的按页重放慢。另外，**undo 页本身的修改也写 redo**——undo 不是独立于 WAL 之外的东西，它同样受崩溃恢复保护（临时表的 undo 除外，见 3.4）。

### 3.2 存储结构：128 个回滚段、每段 1024 个槽

| 层级 | 数量（8.0 默认） | 说明 |
| --- | --- | --- |
| undo 表空间 | 2 个（`undo_001`、`undo_002`），最多 127 个 | 8.0 起 undo 不再放系统表空间；`CREATE UNDO TABLESPACE`（8.0.14+）可在线增加 |
| 回滚段（rollback segment） | **每个 undo 表空间 128 个**（`innodb_rollback_segments`，默认即最大 128） | 事务提交/回滚的并发槽位来源 |
| undo 槽（undo slot） | 每段 `innodb_page_size / 16` 个，16KB 页即 **1024** | 源码常量 `trx0rseg.h` 中 `TRX_RSEG_N_SLOTS = UNIV_PAGE_SIZE / 16` |
| undo log 段 | 每事务最多 4 个 | insert / update × 普通表 / 临时表 各一个，按需分配 |

两个源码细节值得记住：

- `TRX_RSEG_MAX_N_TRXS = TRX_RSEG_N_SLOTS / 2`（`trx0rseg.h`）：一个事务可能同时需要 insert undo 和 update undo 两个槽，所以单段能支撑的「读写事务」数按槽数减半估算。
- 官方并发公式：只做 INSERT 或只做 UPDATE/DELETE 的事务，并发上限 ≈ `(page_size/16) × innodb_rollback_segments × undo表空间数`；两者都做则再除以 2。默认配置（16KB 页、128 段、2 表空间）约 26 万量级——正常业务远碰不到，但**某个回滚段槽位耗尽时会提前报并发事务限制错误**（官方 Undo Logs 一节），重试即可。

### 3.3 insert undo vs update undo：purge 时机不同

| 类型 | 记录什么 | 何时可清理 | 源码 |
| --- | --- | --- | --- |
| insert undo | INSERT 的反向（DELETE 该行） | **事务提交后即可清理**：新插入的行在提交前对别人不可见，不存在「别人要读它的旧版本」 | `trx0undo.cc#trx_undo_insert_cleanup`（由 `trx0trx.cc#trx_commit_in_memory` 调用） |
| update undo | UPDATE/DELETE 的反向（含旧值） | 提交后进 history list，**等到没有任何 ReadView 需要这个旧版本**，由 purge 线程回收 | `trx0undo.cc#trx_undo_update_cleanup` → `trx0purge.cc#trx_purge_add_update_undo_to_history`；purge 主函数 `trx0purge.cc#trx_purge` |

DELETE 在 InnoDB 里是「delete mark + 写 update undo」，真正物理删除由 purge 完成——这也是「大量 DELETE 后表不缩小」的原因之一。

临时表的 undo 放全局临时表空间，**不写 redo**（崩溃后临时表本来就没了，不需要恢复），只用于运行期回滚（官方 Undo Logs 一节）——这是一个少有人知但能体现深度的点。

### 3.4 8.0 undo 表空间 truncate 与 undo 膨胀

5.7 时代 undo 放系统表空间，长事务把 ibdata1 撑大后无法收缩。8.0 的解法是独立 undo 表空间 + 自动 truncate（官方 Undo Tablespaces 一节核实）：

- `innodb_undo_log_truncate` 8.0 默认 ON；超过 `innodb_max_undo_log_size`（默认 1GB）的 undo 表空间被标记截断，轮转选择避免总截同一个。
- 流程：标记 → 该表空间的回滚段置为 inactive（不再接新事务，存量事务允许跑完）→ purge 清空其中 undo → **truncate 到 16MB** → 回滚段重新激活。
- 自动 truncate 要求至少 2 个 active undo 表空间（所以默认就是 2 个）；手动 truncate 需要至少 3 个。`innodb_purge_rseg_truncate_frequency` 默认 128（purge 每跑 128 轮检查一次截断）。
- 8.0.14 起支持 `CREATE UNDO TABLESPACE ... ADD DATAFILE 'x.ibu'` / `DROP UNDO TABLESPACE` / `ALTER UNDO TABLESPACE ... INACTIVE`；`innodb_undo_tablespaces` 变量同期废弃。

**undo 膨胀的典型病因**：长事务（哪怕只读不写）持有老 ReadView，purge 不敢回收它可能需要的旧版本 → history list 越积越长 → undo 表空间疯长、查询沿版本链回溯越来越慢。排查：`SHOW ENGINE INNODB STATUS` 的 `History list length`、`information_schema.innodb_trx` 里找运行最久的事务。治理：杀长事务、拆小事务、避免在事务里做 RPC/交互等待。

**追问：为什么长事务会导致 undo 膨胀？只读事务也会吗？**
期望答案：会。purge 的回收边界是「最老的可能还需要旧版本的 ReadView」。只读长事务在 RR 下持有事务级 ReadView，它可能读到的旧版本都不能删，update undo 只能堆积。解法是缩短事务、及时提交，必要时调大 purge 线程数（`innodb_purge_threads`）加快回收，但根因永远是长事务。

---

## 4. binlog：Server 层逻辑日志

**结论**：binlog 是 Server 层的逻辑日志，记录「数据库发生了什么变更」，追加写、按文件轮转、不覆盖旧内容。它是复制、时间点恢复（PITR）、CDC/审计的共同事实来源。8.0 默认开启、默认 ROW 格式；`sync_binlog` 控制它的落盘节奏。

### 4.1 追加写与事件流

binlog 由一组编号递增的文件（`binlog.000001`、`binlog.000002`…）加一个 `.index` 索引文件组成。写入是**追加**的：事件（event）依次追加到当前文件，文件到 `max_binlog_size`（默认 1GB）或 `FLUSH LOGS` 或重启时轮转出新文件；旧文件按 `binlog_expire_logs_seconds`（默认 2592000 秒 = 30 天）过期清理，也可 `PURGE BINARY LOGS` 手动清。

两个完整性设计（官方 The Binary Log 一节）：

- **事务不跨文件**：一个事务的 binlog 整体写入一个文件，哪怕让文件超过 `max_binlog_size`——保证恢复/复制时事务边界完整。
- **只记录完整事件**：每个事件带长度（可选 `binlog_checksum`，默认 CRC32），「Only complete events or transactions are logged or read back」——这是崩溃恢复判定「binlog 是否完整」的技术基础（5.3）。

ROW 格式下一个事务的典型事件序列：`Query(BEGIN)` → `Table_map` → `Write_rows/Update_rows/Delete_rows`（可多组）→ `Xid`（提交标记）。`mysqlbinlog --base64-output=decode-rows -v binlog.00000N` 可直接看到。

binlog 写失败怎么办？`binlog_error_action` 默认 `ABORT_SERVER`：写不进 binlog 就停止日志记录并关闭服务器——宁可停服也不让主从悄悄分叉。

### 4.2 三种格式：statement / row / mixed

| 格式 | 记录什么 | 优点 | 缺点 |
| --- | --- | --- | --- |
| STATEMENT | 原始 SQL（及上下文） | 日志小、可读 | 非确定性语句主从不一致风险 |
| ROW（8.0 默认） | 每一行的变更前后镜像 | 确定性最强、最安全；CDC 友好 | 日志大（大批量 UPDATE 尤甚） |
| MIXED | 默认 statement，遇到不安全语句自动切 row | 折中 | 行为依赖语句内容，排查复杂 |

**statement 格式的不安全清单**（官方 Advantages and Disadvantages of SBR/RBR 核实）：`UUID()`、`UUID_SHORT()`、`RAND()`、`SYSDATE()`（除非 `--sysdate-is-now`）、`USER()`、`FOUND_ROWS()`、`LOAD_FILE()`、`GET_LOCK()`、`SLEEP()`、`VERSION()` 等；`DELETE/UPDATE ... LIMIT` 不带 `ORDER BY`（影响哪些行不确定）；`NOWAIT/SKIP LOCKED` 的锁定读。不安全语句在 STATEMENT 下只告警照记（`Statement is not safe to log in statement format`），在 MIXED 下自动改用 row 记录。

**一个高频误区要纠正：`NOW()` 在 statement 格式下是安全的**。官方 Replication and System Functions 明确：binlog 会记录语句执行时的 timestamp，从库按这个 timestamp 重放，所以 `NOW()` 主从一致（前提是主从时区设置一致）。真正不安全的是 `SYSDATE()`（取执行瞬间时间、不随事件 timestamp 走）和 `UUID()` 这类。面试里把 `NOW()` 说成不安全是常见错误。

MIXED 自动切 row 的触发条件（官方 Mixed Binary Logging Format）：含 `UUID()`、触发器/存储函数 + 自增列、UDF、`FOUND_ROWS()/ROW_COUNT()`、`USER()/CURRENT_USER()`、mysql 库日志表、`LOAD_FILE()`、引用系统变量（少数 session 变量如 `time_zone`、`timestamp` 例外）等。

版本注记：`binlog_format` 自 **8.0.34 起废弃**，官方明确「只有 row-based 应该用于新的复制部署」，未来版本将移除其他格式支持。

### 4.3 binlog_row_image：row 格式记多少列

ROW 格式下每个行变更事件有 before image（定位行）和 after image（新值）。`binlog_row_image`（默认 `full`）控制记多少：

| 值 | before image | after image | 适用 |
| --- | --- | --- | --- |
| full | 所有列 | 所有列 | 默认；CDC 需要完整行、表结构可能不一致时最稳 |
| minimal | 仅定位行所需列（有主键记主键；否则全 NOT NULL 唯一键；再否则全列） | 仅被修改的列 | 日志最小；要求主从表结构严格一致 |
| noblob | 除未参与定位且未变更的 BLOB/TEXT 外全记 | 同左 | 大字段表折中 |

边界（官方原文口径）：用 minimal/noblob 时，若主从表列定义/顺序/主键不一致，**可能静默分叉**（不报错不告警）。另外 DELETE 只记 before、INSERT 只记 after，UPDATE 才两个都记。

### 4.4 写入路径：binlog cache 与 sync_binlog

事务执行期间，binlog 先攒在**每会话独立的 binlog cache**（`binlog_cache_size`，默认 32KB）；超过就落临时文件（`Binlog_cache_disk_use` 状态计数，8.0.17 起开启 binlog 加密时临时文件也加密）；`max_binlog_cache_size`（默认 18446744073709547520，≈16EiB，事实不限）是单事务缓存上限，超了事务报错回滚。注：官方 The Binary Log 页正文写「默认 4GB」，与参数页自相矛盾，以参数页/实测为准——官方文档也会错。非事务语句走独立的 stmt cache（`binlog_stmt_cache_size`）。提交时整个事务的 cache 一次性写入 binlog 文件——**先写 binlog 再真正 commit**（官方：before any locks are released or any commit is done，保证按提交顺序记录）。

落盘节奏由 `sync_binlog` 控制：

| 值 | 行为 | 崩溃后果 |
| --- | --- | --- |
| 0 | 只 write 进 OS 缓存，何时 flush 交给 OS | OS 崩溃/断电可能丢最后若干事务的 binlog |
| 1（默认） | 每次提交（组）fsync | 最安全：binlog 里缺的事务只可能处于 prepared 态，恢复时回滚，**保证 binlog 不丢已提交事务** |
| N（>1） | 每 N 个 **binlog commit group** fsync 一次 | 崩溃可能丢最多 N 个组的 binlog |

注意 N 的单位是「commit group」不是「事务」——组提交（第 6 章）下一个组可能含几十个事务，`sync_binlog=100` 的丢失窗口比直觉大得多。

### 4.5 用途

- **复制**：主库 binlog → 从库 relay log → 重放，见 [复制与高可用](replication-and-high-availability.md)。
- **PITR**：全量备份恢复后，用 `mysqlbinlog` 重放备份点之后的 binlog 到指定时间/位点，见 [备份与恢复](backup-and-recovery.md)。
- **CDC / 审计**：canal、Debezium 等伪装成从库订阅 ROW 事件，把行变更投递到 Kafka/ES；审计场景依赖 binlog 的「谁在何时改了什么」。这些用途都要求 ROW + full image 才稳。

**追问：binlog 和 redo 都能「恢复数据」，区别是什么？**
期望答案：redo 是引擎层物理日志，只用于本实例崩溃恢复，重放快但不可移植；binlog 是 Server 层逻辑日志，用于复制、PITR、CDC，可跨实例重放但重放要真正执行变更。崩溃恢复时两者配合：redo 补齐页面，binlog 决定 prepared 事务的生死（第 5 章）。

---

## 5. 两阶段提交：redo 与 binlog 的一致性契约（重点）

**结论**：redo 与 binlog 是两个独立的持久化对象，谁先写谁后写都会在崩溃时留下「一边有一边没有」的窗口。两阶段提交（内部 XA）把提交拆成 **redo prepare → 写 binlog 并 fsync → redo commit** 三步，并规定：**崩溃恢复时，prepared 事务的命运由 binlog 是否完整决定**——binlog 完整就提交，不完整就回滚。binlog 是唯一的「提交点」。

### 5.1 为什么需要：两个反例

假设不用 2PC，只有「写 redo」和「写 binlog」两个动作：

| 顺序 | 崩溃窗口 | 后果 |
| --- | --- | --- |
| 先 redo commit，后写 binlog | redo 已落盘、binlog 没写 | 重启后主库**有**这笔修改；从库/PITR 依赖 binlog，**没有**这笔 → 主从不一致、恢复丢数据 |
| 先写 binlog，后 redo commit | binlog 已落盘、redo 没提交 | 重启后主库**没有**这笔修改（redo 里是未提交态，被回滚）；从库重放 binlog **有**这笔 → 同样分叉 |

根因：**两个日志没有共同的原子提交点**。2PC 的解法是引入 prepare 态作为「悬而未决」的中间态，把最终裁决权交给其中一个日志（binlog）：

- prepare 之后、binlog 落盘之前崩溃：事务处于「可提交可回滚」的中间态，恢复时看 binlog——没有就回滚，主从都没有，一致。
- binlog 落盘之后崩溃：恢复时看 binlog——有就提交，主从都有，一致。

### 5.2 内部 XA 流程与源码路径

8.0 中 InnoDB 对内部 XA 的支持**始终开启**（官方 The Binary Log：InnoDB support for two-phase commit in XA transactions is always enabled；5.7 时代的 `innodb_support_xa` 开关已移除）。binlog 开启时，Server 层把 binlog 当作事务协调者（TC），InnoDB 是参与者；`handler.cc` 用 `total_ha_2pc` 统计支持 2PC 的参与者数量，**只有 binlog 关闭（或仅一个参与者）时才走一阶段提交、跳过 prepare**。

```mermaid
sequenceDiagram
    participant C as 客户端
    participant S as Server 层（binlog/TC）
    participant I as InnoDB（redo/undo）
    participant D as 磁盘

    C->>S: COMMIT
    S->>I: prepare（ha_prepare_low → innobase_xa_prepare）
    I->>I: undo 段标记 PREPARED（trx_undo_set_state_at_prepare）
    I->>D: redo 写 prepare 记录并按持久性要求 flush（trx_flush_logs）
    I-->>S: prepare 完成（事务进入 TRX_STATE_PREPARED）
    S->>S: 事务 binlog cache 进入组提交 flush 阶段
    S->>D: write binlog 文件（flush_cache_to_file）
    S->>D: fsync binlog（sync_binlog_file，sync_binlog=1）
    Note over S,D: ★ binlog 完整落盘 = 事务的提交点
    S->>I: commit（commit 阶段，按 binlog 顺序）
    I->>I: trx_commit_low：写 commit 记录（mtr）+ trx_commit_in_memory
    Note over I: redo commit 记录无需立即 fsync（见 5.4）
    I-->>S: 提交完成
    S-->>C: OK
```

源码锚点（8.0 分支核实）：

- prepare 侧：`ha_innodb.cc#innobase_xa_prepare` → `trx0trx.cc#trx_prepare_for_mysql` → `trx0trx.cc#trx_prepare` → `trx0trx.cc#trx_prepare_low`（写 prepare 的 redo、undo 状态置 `TRX_UNDO_PREPARED`，见 `trx0undo.cc#trx_undo_set_state_at_prepare`），最后 `trx0trx.cc#trx_flush_logs` 按持久性要求刷 redo。
- 提交侧：`binlog.cc#MYSQL_BIN_LOG::commit` → `binlog.cc#MYSQL_BIN_LOG::ordered_commit`（三阶段组提交，第 6 章）→ commit 阶段调 `ha_innodb.cc#innobase_commit` → `trx0trx.cc#trx_commit_low`。
- `trx_commit_low` 里有一段值得背的注释：先 `trx_write_serialisation_history`（把 update undo 挂进 history list、写提交相关 redo），再 `mtr_commit` 产生 commit LSN——「事务在基于文件的数据结构（undo 等）意义上的提交发生在这里；当日志写到磁盘时事务才真正 durable」，随后 `trx_commit_in_memory` 释放锁、清理 insert undo、改内存状态。

两个容易忽略的细节：

1. **prepare 记录的持久性同样受 `innodb_flush_log_at_trx_commit` 控制**（`trx_flush_logs` 按该参数决定 write/flush）。非 1 档时 prepare 记录可能没落盘——这是非双 1 配置下 2PC 一致性出现孔洞的原因之一（5.5）。
2. RC 及以下隔离级别，prepare 后会释放间隙锁（`trx_prepare` 中 `lock_trx_release_read_locks`），锁与死锁的完整图景见 [锁与死锁](locking-and-deadlock.md)。

### 5.3 崩溃恢复判定规则与三个时机

官方判定流程（The Binary Log 一节原文口径）：重启后先回滚（未 prepare 的）事务，然后**扫描最新的 binlog 文件收集事务 xid、算出最后一个有效位点**，通知 InnoDB **提交那些已成功写入 binlog 的 prepared 事务**，并把 binlog 截断到最后有效位点。

```mermaid
flowchart TD
    A["崩溃重启"] --> B["redo 重放：从 checkpoint LSN 补齐页面（log0recv.cc）"]
    B --> C["收集 InnoDB 中处于 prepared 态的事务 XID"]
    C --> D["扫描最新 binlog，收集完整事务的 XID<br/>（≤8.0.29：binlog.cc#binlog_recover；<br/>8.0.30+：sql/binlog/recovery.cc#binlog::Binlog_recovery::recover）"]
    D --> E{"该 XID 在 binlog 中<br/>且事件组完整？"}
    E -- 是 --> F["提交该事务（redo 补 commit 记录）"]
    E -- 否 --> G["回滚该事务（走 undo）"]
    F --> H["binlog 截断到最后有效位点，恢复完成"]
    G --> H
```

「binlog 完整」的判据不是「文件里有这个 XID」，而是**事件组完整**：事件长度自洽、checksum 通过、事务有提交标记（Xid 事件）。写了一半的事务会被判为不完整。Server 层用 `handler.cc#Xa_state_list` 聚合各参与者的状态（`PREPARED_IN_SE` / `PREPARED_IN_TC` / `COMMITTED` / `ROLLEDBACK`）做最终裁决。

用三个崩溃时机走读（设双 1 配置）：

| 时机 | 崩溃瞬间的状态 | 恢复判定 | 结果 |
| --- | --- | --- | --- |
| A：prepare 之后、binlog write 之前 | redo 有 prepare 记录；binlog 无此事务 | binlog 不完整 → 回滚 | 主从都没有，一致 |
| B：binlog write 之后、fsync 之前 | binlog 在 OS 缓存；redo 有 prepare | **mysqld 崩溃**：OS 缓存还在，binlog 完整 → 提交；**OS 崩溃/断电**：缓存丢失，binlog 不完整 → 回滚 | 双 1 下两种崩溃都一致 |
| C：binlog fsync 之后、redo commit 之前 | binlog 完整落盘；redo 只有 prepare | binlog 完整 → 提交 | 主从都有，一致 |

时机 C 是理解 2PC 的钥匙：**redo 里明明没有 commit 记录，事务却被提交了**——因为裁决依据是 binlog，不是 redo。

### 5.4 为什么提交点是 binlog，redo commit 记录可以不 fsync

- binlog 是复制与 PITR 的事实来源。只要 binlog 完整，从库和恢复流程就「认为」这笔事务存在；主库必须与之对齐，所以 binlog 完整 ⇒ 必须提交。
- redo commit 记录只是**本地优化标记**：恢复时看到它可以直接提交、省去查 binlog；看不到它也不影响正确性（走 5.3 的 XA 判定）。因此 commit 阶段写 redo 只需 write 进 log buffer，由 `log_flusher` 异步或后续事务的 flush 顺带落盘，**不必为它单独 fsync**。
- 于是双 1 下每个事务的强制 fsync 是两次：prepare 一次 + binlog 一次。这正是组提交要摊薄的成本（第 6 章）。

### 5.5 边界与代价

- **非双 1 的孔洞**：`sync_binlog=0/N` 时 OS 崩溃可能丢已 fsync 到 redo 但没 fsync 到 binlog 的事务——主库回滚了，但从库可能已经重放过，主从分叉；`innodb_flush_log_at_trx_commit=0/2` 时 prepare/commit 记录可能没落盘，恢复判定失去依据。官方对 `sync_binlog=1` 的保证（缺的事务只能是 prepared 态）正是以「binlog 先于 commit 落盘」为前提的。
- **binlog 比预期短的运维信号**：恢复时若发现 binlog 缺少已成功提交的 InnoDB 事务，会报 `The binary log file_name is shorter than its expected size`——官方明确此时 binlog 已不可信，**复制应从主库新快照重建**，不能继续增量追。
- **代价**：每事务两次 fsync + 三阶段排队，提交延迟高于单日志系统；低并发时组提交收益有限（6.4）。
- 外部 XA（`XA START/END/PREPARE/COMMIT`）走同一套机制，但 prepare 后事务可跨会话存在，由 `XA RECOVER` 列出、人工裁决——内部 XA 的自动判定不适用于它。

**追问：崩溃恢复时，一个事务在 redo 里是 prepare、binlog 里有它但事件写了一半，提交还是回滚？**
期望答案：回滚。判据是「binlog 中事务完整」而非「出现过 XID」：事件组不完整（长度/checksum/提交标记缺失）就视为 binlog 没有该事务，走回滚。同时 binlog 会被截断到最后有效位点，残缺部分不会发给从库。

**追问：为什么 redo commit 记录不需要立即 fsync？**
期望答案：因为提交与否的裁决依据是 binlog 是否完整落盘。binlog 完整则恢复时必提交，redo commit 记录只是加速恢复的本地标记，丢了也能靠 binlog 判定补提交；所以它只需进入 log buffer，由后台或后续 flush 顺带持久化，省掉一次 fsync。

---

## 6. 组提交：把 fsync 摊薄

**结论**：fsync 是提交路径上最贵的动作。组提交让多个并发事务**共享一次 write/fsync**：binlog 侧用 flush/sync/commit 三阶段流水线 + leader-follower 队列，redo 侧用共享 log buffer + 专用 writer/flusher 线程。并发越高，每组摊到的事务越多，TPS 越高——代价是单事务延迟略增。

### 6.1 binlog 组提交：三阶段流水线

`binlog.cc#MYSQL_BIN_LOG::ordered_commit` 是核心（8.0 分支核实），三个阶段各有队列与锁（`Commit_stage_manager` 的 `BINLOG_FLUSH_STAGE` / `SYNC_STAGE` / `COMMIT_STAGE`，另有 `AFTER_COMMIT_STAGE` 处理提交后钩子）：

```mermaid
flowchart LR
    subgraph F["flush 阶段（LOCK_log）"]
        F1["leader 把本组所有 follower 的<br/>binlog cache 依次 write 进 binlog 文件<br/>process_flush_stage_queue / flush_cache_to_file"]
    end
    subgraph S["sync 阶段（LOCK_sync）"]
        S1["leader 对本组做一次 fsync<br/>sync_binlog_file（受 sync_binlog 控制）<br/>可选 binlog_group_commit_sync_delay 等待"]
    end
    subgraph C["commit 阶段（LOCK_commit）"]
        C1["按 binlog 顺序逐个调引擎 commit<br/>process_commit_stage_queue<br/>（InnoDB 写 commit 记录，见 5.4）"]
    end
    F --> S --> C
```

机制要点：

- **leader-follower**：每个阶段第一个进入的事务当 leader，后续事务挂成 follower 队列排队；leader 替全组干活（write 全组 cache、fsync 一次），follower 等结果。三个阶段各自成组，形成流水线：上一组在 sync 时，下一组已经在 flush。
- **commit 阶段为什么还要排队**：保证引擎提交顺序与 binlog 顺序一致（官方：logged in commit order），这对从库按序重放、GTID 连续性很重要。
- 8.0.28 与当前 8.0 分支的 `ordered_commit` 结构一致（已分别核对），函数名可放心引用。

### 6.2 主动等待：binlog_group_commit_sync_delay

| 参数 | 默认 | 作用 |
| --- | --- | --- |
| `binlog_group_commit_sync_delay` | 0（微秒） | sync 前故意等待这么久，攒更大的组再 fsync |
| `binlog_group_commit_sync_no_delay_count` | 0 | 等待期间攒够这么多事务就提前结束等待 |

官方口径：delay 能减少 fsync 次数、提高吞吐，还能增大「同一组提交」的事务集合，从而提升从库 `LOGICAL_CLOCK` 并行重放的并行度；代价是**增加事务延迟**，且高并发下可能加剧竞争反而降吞吐——需要压测找最优点。与 `sync_binlog` 的交互：0/1 时每组都应用 delay；N>1 时每 N 组应用一次。

### 6.3 redo 组提交与 group prepare

redo 侧的合并更「天然」：log buffer 全局共享，`log_writer` 一次 write 覆盖区间内所有事务的日志，`log_flusher` 一次 fsync 推进 `flushed_to_disk_lsn`，多个提交线程在 `log_write_up_to` 上等同一个 LSN 落盘——**一次 fsync 服务一批事务**。

更精妙的是 **group prepare**（`trx0trx.cc#trx_flush_logs` 源码注释核实）：binlog 组提交的 prepare 阶段给事务设置 `HA_IGNORE_DURABILITY`，**不在 prepare 时逐个 flush redo**，而是把一组事务的 prepare 记录攒到 binlog flush 阶段前统一刷一次。这样「prepare 的 fsync」也被摊薄了——2PC 的两次 fsync 在组提交下都变成「每组两次」。

### 6.4 为什么组提交提升 TPS：一笔账

设一次 fsync 耗时 0.5ms（SSD 量级；机械盘可达数 ms）：

- 无组提交：每事务 2 次 fsync ≈ 1ms，单线程串行提交上限约 1000 TPS。
- 组提交：并发 100 个提交线程时，一组可能攒到 50 个事务，每组 2 次 fsync ≈ 1ms 服务 50 个事务 → 理论上限约 50000 TPS（实际受锁、CPU、IO 带宽限制）。

本质：**fsync 的成本按组摊，不按事务摊**。所以组提交在高并发下收益巨大，低并发（组里就一两个事务）时几乎无收益——这也是「为什么并发压测才能测出双 1 的真实吞吐」的原因。

**追问：binlog_group_commit_sync_delay 加了延迟，为什么吞吐反而可能更高？**
期望答案：单事务延迟增加，但等待期间攒进更多事务，一次 fsync 服务更多事务，fsync 总次数下降；只要并发足够，单位时间完成的事务数（TPS）上升。这是延迟换吞吐的经典交换，低并发场景不成立。

---

## 7. doublewrite：部分页写的最后一道防线

**结论**：InnoDB 页 16KB，OS/磁盘一次原子写通常只有 4KB（或扇区大小），写页中途断电会产生「半新半旧」的 torn page。redo 救不了它——redo 是「在完整页上做增量修改」，基础页坏了重放结果就错。doublewrite buffer 在刷脏页前先把页**完整副本**顺序写到一块共享区域，恢复时发现坏页就从这里找好副本修复，然后再重放 redo。

### 7.1 问题：torn page（部分页写）

```text
InnoDB 页 16KB = 4 个 4KB OS 页
刷页写到第 2 个 4KB 时断电：
┌─────────┬─────────┬─────────┬─────────┐
│ 新数据   │ 新数据   │ 旧数据   │ 旧数据   │  ← 既不是旧页也不是新页，checksum 必坏
└─────────┴─────────┴─────────┴─────────┘
```

此时 redo 无能为力：redo 记录的是「offset X 改成 Y」这类增量，重放需要一个**正确的基页**。基页本身新旧混杂，增量叠上去还是错的。页结构细节见 [InnoDB 存储结构](innodb-storage-structure.md)。

### 7.2 机制：先写副本，再写原位

刷脏页路径（`buf0dblwr.cc#dblwr::write`）：

1. 把待刷的页**先顺序写进 doublewrite 区域**（攒成大批、一次 fsync——官方强调这不是两倍 IO，见 7.5）；
2. 副本落盘后，再把页 write 到数据文件中的真实位置（离散随机写）；
3. 若第 2 步中途崩溃，恢复时用第 1 步的完整副本修复。

存储位置的版本演进（官方 Doublewrite Buffer 一节核实）：

| 版本 | 位置 |
| --- | --- |
| 8.0.20 之前 | 系统表空间（ibdata1）内的 doublewrite 区 |
| 8.0.20 起 | **独立 doublewrite 文件**：`#ib_16384_0.dblwr`、`#ib_16384_1.dblwr`（16KB 页、单 buffer pool 实例时）；手册口径为「默认每个 buffer pool 实例两个文件（flush list 一个、LRU list 一个）」 |

源码口径 caveat：8.0 未配置时**物理文件数默认 2**（`buf0dblwr.cc`：`dblwr::n_files` 为 0 时置 2）；「每实例两个」是**逻辑写区域**口径（flush/LRU 两类 segment，`Double_write::s_n_instances = max(4, 实例数 × 2)`），详见 [Buffer Pool 与内存管理](buffer-pool-and-memory.md) §7.3。

配套参数（均 8.0.20 引入）：`innodb_doublewrite_dir`（默认数据目录，建议放最快介质）、`innodb_doublewrite_files`、`innodb_doublewrite_pages`（默认 0，自动取 `innodb_write_io_threads`（默认 4）；**8.4 起默认 files=2、pages=128**）。8.0.23 起加密表空间的页在 dblwr 中也加密、页压缩表空间的页同样压缩。

### 7.3 恢复流程

崩溃恢复时（`buf0dblwr.cc#dblwr::recv::recover` → `Pages::dblwr_recover_page`）：

1. 读数据页，校验 checksum；
2. 发现坏页（torn page）→ 到 doublewrite 文件里找该页的完整副本，覆盖修复；
3. 修复后的页作为基页，再走第 2 章的 redo 重放补齐后续修改。

顺序不可颠倒：**先 dblwr 修页，后 redo 重放**。dblwr 与 buffer pool 刷脏的协作见 [Buffer Pool 与内存管理](buffer-pool-and-memory.md)。

### 7.4 为什么 redo 不能替代 doublewrite（反之亦然）

| 问题 | 答案 |
| --- | --- |
| redo 为什么救不了 torn page？ | redo 是物理增量日志，重放前提是基页完整；基页半新半旧时增量无从叠加 |
| doublewrite 为什么不能替代 redo？ | dblwr 只保存最近一批刷盘页的副本，不记录完整修改序列；两次刷盘之间的修改只有 redo 有 |
| 两者关系 | dblwr 保证「页是完整的」，redo 保证「页是最新的」，缺一不可 |

### 7.5 代价与开关

- **写放大**：数据确实写了两份，但官方明确「不需要两倍 IO 或两倍 IO 次数」——dblwr 写是大块顺序写 + 单次 fsync（`O_DIRECT_NO_FSYNC` 除外），真正的成本是多一份写带宽与少量延迟，而不是 fsync 次数翻倍。
- `innodb_doublewrite=OFF`：官方建议仅在「性能比完整性更重要」（如跑分）时考虑；**生产默认必须开**。
- 8.0.30 起新增两档（release notes 核实）：`DETECT_AND_RECOVER`（等价 ON）与 `DETECT_ONLY`（只写元数据、只检测不修复，文件后缀 `.bdblwr`）；ON/DETECT_AND_RECOVER/DETECT_ONLY 之间可动态切换，与 OFF 之间不可。
- 支持原子写的存储可豁免：Fusion-io NVMFS（Linux）上 doublewrite 自动禁用、改用硬件原子写（官方文档口径；注意该开关是全局的）。普通 SSD 不保证 16KB 原子写，**不能因为「是 SSD」就关 doublewrite**。

**追问：为什么需要 doublewrite？redo 不是已经保证崩溃安全了吗？**
期望答案：redo 保证的是「修改不丢」，前提是页本身完整。16KB 页跨多个 4KB OS 写单元，断电可能 torn page，redo 增量无法在坏页上重放。doublewrite 提供完整页副本用于修复，是 redo 的前置条件。代价是多一份顺序写，但批量 + 单次 fsync，不是两倍 IO。

---

## 8. 三日志对比与丢数据场景

### 8.1 对比总表

| 维度 | redo log | undo log | binlog |
| --- | --- | --- | --- |
| 所属层 | InnoDB 引擎层 | InnoDB 引擎层 | Server 层（所有引擎共用） |
| 日志类型 | 物理（页内偏移 + 修改） | 逻辑（反向操作） | 逻辑（SQL 或行镜像） |
| 核心用途 | 崩溃恢复（前滚） | 回滚 + MVCC 版本链 | 复制、PITR、CDC/审计 |
| 写法 | 循环写、固定容量、覆盖旧日志 | 随事务分配，purge/truncate 回收 | 追加写、文件轮转、过期清理 |
| 文件形态 | 8.0.30+：`#innodb_redo/#ib_redoN`（32 个） | undo 表空间 `undo_001/002`（`.ibu` 可自建） | `binlog.NNNNNN` + `.index` |
| 容量控制 | `innodb_redo_log_capacity`（默认 100MB） | `innodb_max_undo_log_size`（默认 1GB）+ 自动 truncate | `max_binlog_size`（默认 1GB）+ `binlog_expire_logs_seconds`（默认 30 天） |
| 崩溃安全参数 | `innodb_flush_log_at_trx_commit`（默认 1） | 本身受 redo 保护（临时表 undo 除外） | `sync_binlog`（默认 1） |
| 写入时机 | 修改页时产生，提交/后台刷盘 | 修改页之前记录 | 提交时从 cache 整体写入（先于引擎 commit） |
| 可否跨实例 | 否（绑定页格式） | 否 | 是 |

### 8.2 为什么 redo 循环写、binlog 追加写

- **redo 的使命是「补齐最近一段未刷盘的修改」**。一旦脏页刷进数据文件，对应 redo 就完成使命，可以覆盖。固定容量 + 循环写让磁盘占用可控、恢复时间可控（只需重放 checkpoint 之后的一段）；历史 redo 对崩溃恢复毫无价值。
- **binlog 的使命是「保留变更历史」**。从库可能落后几小时、PITR 可能要回到昨天、审计可能要查上个月——历史必须留着。所以追加写 + 轮转 + 按时间过期，而不是覆盖。
- 顺带一提：redo 物理、binlog 逻辑的分工也由此而来——前者追求重放效率（本实例专用），后者追求可移植与可解析（跨实例、跨工具）。

### 8.3 丢数据场景矩阵与「双 1」

**双 1** = `innodb_flush_log_at_trx_commit=1` + `sync_binlog=1`：每次提交 redo 与 binlog 都 fsync，是 MySQL 层面最强的持久性配置。

| 配置 (flush, sync) | mysqld 崩溃 | OS 崩溃 / 断电 | 说明 |
| --- | --- | --- | --- |
| (1, 1) 双 1 | 不丢 | 不丢（MySQL 层面；磁盘谎报除外） | 金融/核心交易默认 |
| (1, 0) | 不丢 | 可能丢 binlog：主库回滚、从库可能已重放 → 分叉 | 官方不推荐用于有复制的核心库 |
| (2, 1) | 不丢 | 最多丢约 1 秒已提交事务（redo 在 OS 缓存） | 性能折中，允许秒级丢失 |
| (0, 0) | 最多丢约 1 秒 | 最多丢约 1 秒 | 仅日志/监控等可重建数据 |
| (2, N>1) | 不丢 | 丢窗口叠加（约 1 秒 redo + N 组 binlog） | 高性能低安全档 |

**必须单独强调的边界：双 1 也挡不住「主库崩溃 + 异步复制」丢已提交事务**。双 1 保证的是主库本地不丢；异步复制下事务在主库提交即返回客户端，binlog 还没传到从库时主库宕机且不可恢复，这笔事务就永久丢了——客户端看到「提交成功」但数据没了。解法在复制层：半同步（`rpl_semi_sync_master_enabled`，至少一个从库确认收到 binlog 才返回）或 MGR 多数派确认，见 [复制与高可用](replication-and-high-availability.md)。面试里把「双 1 = 绝对不丢」说出口是硬伤。

### 8.4 选型速查

| 业务类型 | 建议组合 | 理由 |
| --- | --- | --- |
| 资金/订单核心 | 双 1 + 半同步/MGR | 本地与复制两层都不丢 |
| 一般在线业务 | 双 1 + 组提交调优（6.2） | 用组提交把双 1 的吞吐拉回来 |
| 日志/埋点/监控 | (2, 100) 甚至 (0, 0)，从库可重建 | 丢一秒可接受，吞吐优先 |
| 只读从库 | 可放宽（如 2/100） | 崩溃可从主库重建；但要做故障转移候选的从库建议双 1 |

**追问：innodb_flush_log_at_trx_commit=2、sync_binlog=1 时断电会怎样？**
期望答案：redo 提交时只 write 进 OS 缓存、每秒才 flush，断电可能丢最近约 1 秒已提交事务的 redo；这些事务的 binlog 已 fsync（sync=1），于是出现「binlog 有、redo 没有」——恢复时主库回滚它们，但从库已重放，主从分叉。这正是官方强调两个参数要同时为 1 的原因。

---

## 9. 高频追问集

**Q1：redo、undo、binlog 三种日志的区别？**
期望答案：按「层 / 类型 / 用途 / 写法」四轴答——redo：引擎层、物理、崩溃恢复前滚、循环写；undo：引擎层、逻辑反向操作、回滚 + MVCC、purge/truncate 回收；binlog：Server 层、逻辑、复制/PITR/CDC、追加写。加分点：undo 本身受 redo 保护；redo 与 binlog 靠 2PC 保持一致。

**Q2：为什么需要两阶段提交？**
期望答案：redo 与 binlog 独立持久化，无论谁先写，崩溃都会留下「一边有一边没有」的窗口，导致主库与从库/PITR 分叉。2PC 引入 prepare 中间态，把裁决权统一交给 binlog：完整则提交、不完整则回滚，任何崩溃时机下两边结论一致。

**Q3：崩溃恢复怎么判定一个 prepared 事务提交还是回滚？**
期望答案：扫描最新 binlog 收集完整事务的 XID（判据是事件组完整：长度、checksum、Xid 提交标记），prepared 事务的 XID 在其中且完整 → 提交，否则 → 回滚；binlog 截断到最后有效位点。redo 重放先于该判定（先补页面，再定事务生死）。

**Q4：innodb_flush_log_at_trx_commit 与 sync_binlog 的组合怎么选？**
期望答案：先分别说清 0/1/2 与 0/1/N 的 write/flush 语义和崩溃类型差异（mysqld 崩溃 vs OS 断电），再给矩阵：双 1 最安全；(2,1) 断电丢约 1 秒且可能主从分叉；(1,0) 断电丢 binlog 同样分叉；核心业务双 1 + 半同步，可重建数据放宽。强调 N 的单位是 commit group。

**Q5：为什么需要 doublewrite？redo 不能替代它吗？**
期望答案：16KB 页 vs 4KB 原子写单元 → torn page；redo 是增量日志需要完整基页，救不了坏页；doublewrite 先顺序写完整副本再写原位，恢复时先修页再重放 redo。代价是多一份顺序写（批量 + 单 fsync，非两倍 IO）；原子写存储可豁免，普通 SSD 不行。

**Q6：binlog 三种格式怎么选？**
期望答案：statement 小但有非确定性风险（UUID/RAND/SYSDATE/LIMIT 无 ORDER BY 等；注意 NOW() 安全，timestamp 随事件记录）；row 记录行镜像最安全、CDC 友好但大，可用 binlog_row_image 瘦身；mixed 自动切换。8.0 默认 ROW，binlog_format 8.0.34 起废弃，新部署一律 ROW。

**Q7：redo 为什么循环写，binlog 为什么追加写？**
期望答案：redo 只需保留 checkpoint 之后「未刷盘修改」那一段，脏页落盘后旧 redo 即可覆盖，固定容量控制磁盘与恢复时间；binlog 要服务落后的从库、PITR、审计，历史必须保留，所以追加 + 轮转 + 过期清理。

**Q8：redo 为什么是物理日志，binlog 为什么是逻辑日志？**
期望答案：物理日志重放快、幂等（按页按偏移，比较页 LSN 跳过），适合本实例高频崩溃恢复，但绑定页格式不可移植；逻辑日志可跨实例重放、可被 mysqlbinlog/CDC 解析，适合复制与归档，但重放要真正执行变更、较慢。分工由用途决定。

**Q9：binlog 写满磁盘 / 写失败会怎样？**
期望答案：`binlog_error_action` 默认 ABORT_SERVER——停止 binlog 记录并关闭服务器，宁可停服不让主从静默分叉；旧值 IGNORE_ERROR 会继续跑但复制已不可信。运维上靠 `binlog_expire_logs_seconds`、磁盘水位告警、PURGE BINARY LOGS 预防。

**Q10：undo 膨胀怎么排查和治理？**
期望答案：看 History list length 与 innodb_trx 最老事务；根因是长事务（含只读）压住 purge 边界；治理：杀/拆长事务、事务内不做 RPC 等待、调 innodb_purge_threads、确认 innodb_undo_log_truncate 生效；8.0 独立 undo 表空间可 truncate 回收，5.7 系统表空间时代撑大不可逆。

**Q11：组提交为什么能提升 TPS？delay 参数怎么调？**
期望答案：fsync 按组摊薄，flush/sync/commit 三阶段流水线 + leader 替全组 write/fsync；redo 侧 log_writer/log_flusher 合并 + group prepare 把 prepare 的 fsync 也摊掉。binlog_group_commit_sync_delay 主动等待攒组，延迟换吞吐，高并发有效、低并发无效，需压测；还能提升从库 LOGICAL_CLOCK 并行度。

**Q12：双 1 配置就绝对不丢数据吗？**
期望答案：不是。三层边界：① OS/磁盘可能谎报 flush 完成（官方明示）；② 异步复制下主库崩溃且不可恢复，已提交但未传出的事务丢失，需半同步/MGR；③ 双 1 只保证本地持久性，不保证复制一致性。答出这三层才算真正理解「崩溃安全」。

---

## 10. 参考资料

官方文档（MySQL 8.0 Reference Manual）：

- Redo Log：<https://dev.mysql.com/doc/refman/8.0/en/innodb-redo-log.html>（checkpoint LSN、8.0.30 容量与 32 文件、归档）
- Optimizing InnoDB Redo Logging：<https://dev.mysql.com/doc/refman/8.0/en/optimizing-innodb-logging.html>（8.0.11 专用日志线程、write-ahead、容量建议）
- Undo Logs：<https://dev.mysql.com/doc/refman/8.0/en/innodb-undo-logs.html>（128 回滚段、槽数公式、四类 undo、临时表 undo 不写 redo）
- Undo Tablespaces：<https://dev.mysql.com/doc/refman/8.0/en/innodb-undo-tablespaces.html>（默认 2 个、truncate 流程与参数、8.0.14 DDL）
- The Binary Log：<https://dev.mysql.com/doc/refman/8.0/en/binary-log.html>（事件完整性、cache、sync_binlog、内部 XA 始终开启、崩溃恢复扫描 xid 与截断）
- Binary Logging Formats / Mixed：<https://dev.mysql.com/doc/refman/8.0/en/binary-log-formats.html>、<https://dev.mysql.com/doc/refman/8.0/en/binary-log-mixed.html>
- SBR/RBR 优缺点与安全性：<https://dev.mysql.com/doc/refman/8.0/en/replication-sbr-rbr.html>、<https://dev.mysql.com/doc/refman/8.0/en/replication-rbr-safe-unsafe.html>、<https://dev.mysql.com/doc/refman/8.0/en/replication-features-functions.html>（NOW() 安全口径）
- Doublewrite Buffer：<https://dev.mysql.com/doc/refman/8.0/en/innodb-doublewrite-buffer.html>（8.0.20 独立文件、DETECT_ONLY、非两倍 IO、Fusion-io 原子写）
- 复制相关参数：<https://dev.mysql.com/doc/refman/8.0/en/replication-options-binary-log.html>（binlog_cache_size、binlog_row_image、group_commit_sync_delay）
- Replication and Shutdowns：<https://dev.mysql.com/doc/refman/8.0/en/replication-features-shutdowns.html>（双 1 建议与「磁盘可能谎报 flush」边界）
- 8.0.30 Release Notes：<https://dev.mysql.com/doc/relnotes/mysql/8.0/en/news-8-0-30.html>（redo 容量、DETECT_ONLY/DETECT_AND_RECOVER 版本归属）
- 8.4 变化：<https://dev.mysql.com/doc/refman/8.4/en/mysql-nutshell.html>（log buffer 64MB、doublewrite files/pages、flush_method 默认值）
- 变量版本速查：<https://dev.mysql.com/doc/mysqld-version-reference/en/optvar-changes-8-0.html>（redo 容量上限 8.0.34 提至 512GB）

源码锚点（mysql/mysql-server 8.0 分支，已逐一下载核对；行号为核实时快照，随小版本漂移）：

- `binlog.cc#MYSQL_BIN_LOG::ordered_commit`（三阶段组提交）、`#MYSQL_BIN_LOG::process_flush_stage_queue`、`#MYSQL_BIN_LOG::process_commit_stage_queue`、`#MYSQL_BIN_LOG::flush_cache_to_file`、`#MYSQL_BIN_LOG::sync_binlog_file`、`#MYSQL_BIN_LOG::prepare`、`#MYSQL_BIN_LOG::commit`
- binlog 恢复：≤8.0.29 为 `binlog.cc#binlog_recover`（8.0.28 tag 核对）；8.0.30 起重构为 `sql/binlog/recovery.cc#binlog::Binlog_recovery::recover`（8.0.30 tag 与当前 8.0 分支均核对）
- `handler.cc#Xa_state_list::add` / `#Xa_state_list::find`（PREPARED_IN_SE / PREPARED_IN_TC / COMMITTED / ROLLEDBACK 状态聚合）、`total_ha_2pc`（2PC 参与者计数）
- `trx0trx.cc#trx_prepare_low`、`#trx_prepare`、`#trx_prepare_for_mysql`、`#trx_flush_logs`（group prepare 注释）、`#trx_commit_low`、`#trx_commit_in_memory`、`#trx_write_serialisation_history`
- `ha_innodb.cc#innobase_xa_prepare`、`#innobase_commit`
- `trx0undo.cc#trx_undo_set_state_at_prepare`、`#trx_undo_set_state_at_finish`、`#trx_undo_update_cleanup`、`#trx_undo_insert_cleanup`
- `trx0rec.cc#trx_undo_report_row_operation`；`trx0purge.cc#trx_purge_add_update_undo_to_history`、`#trx_purge`
- `trx0rseg.h`：`TRX_RSEG_N_SLOTS = UNIV_PAGE_SIZE / 16`、`TRX_RSEG_MAX_N_TRXS = TRX_RSEG_N_SLOTS / 2`
- `log0buf.cc#log_buffer_write`；`log0write.cc#log_writer`、`#log_flusher`、`#log_write_notifier`、`#log_flush_notifier`、`#log_write_up_to`
- `log0chkp.cc#log_checkpointer`、`#log_checkpoint`
- `log0recv.cc#recv_recovery_from_checkpoint_start`、`#recv_scan_log_recs`、`#recv_parse_log_recs`、`#recv_apply_hashed_log_recs`、`#recv_recovery_from_checkpoint_finish`
- `buf0dblwr.cc#dblwr::write`、`#dblwr::write_complete`、`#dblwr::recv::recover`、`#dblwr::recv::Pages::dblwr_recover_page`

未验证项说明：① 9.x 创新版本未逐项核验，本文仅确认其延续 8.0.30+ 的 redo 文件架构与 8.4 的参数基线，涉及 9.x 的结论请以对应版本 release notes 为准；② Server 层 XA 恢复的驱动函数名在 8.0 各小版本间有重构（当前分支以 `Xa_state_list` 聚合状态），本文不钉死单一驱动函数名，判定逻辑以官方 The Binary Log 描述为准；③ 「每秒一次 flush 不保证严格发生」为官方参数文档的既有提醒，本文转述其口径。

---

## 附：一页速记

1. **WAL**：先持久化日志、后刷数据页；顺序写替代随机写，提交只等日志落盘，崩溃靠重放。
2. **redo**：引擎层物理日志（页 + 偏移 + 修改），mtr 原子，LSN 定序；循环写，write pos 与 checkpoint 之间不可覆盖；写满 → 停写等刷脏。
3. **刷盘三档**：0 = 每秒 write+flush（mysqld 崩也丢）；1 = 提交 write+flush（默认）；2 = 提交 write、每秒 flush（OS 崩才丢）。「约 1 秒」不是硬保证。
4. **8.0.30**：`innodb_redo_log_capacity`（默认 100MB）在线可调，32 个 `#ib_redoN`；旧 `innodb_log_file_size/innodb_log_files_in_group` 废弃。
5. **崩溃恢复**：从最新 checkpoint LSN 扫描 → 解析 → 按页哈希应用（幂等）→ 再用 undo 回滚未提交。先 redo 后 undo。
6. **undo**：逻辑反向操作；回滚 + MVCC 版本链；每 undo 表空间 128 回滚段 × 1024 槽（16KB 页）；insert undo 提交即清，update undo 等 purge；长事务压住 purge → undo 膨胀。
7. **8.0 undo**：默认 2 个独立 undo 表空间，超 1GB 自动 truncate 到 16MB；8.0.14 起可在线 CREATE/DROP。
8. **binlog**：Server 层逻辑日志，追加 + 轮转 + 30 天过期；事务不跨文件、只记完整事件；8.0 默认 ROW，binlog_format 8.0.34 废弃；NOW() 在 SBR 下安全，UUID()/SYSDATE() 不安全。
9. **sync_binlog**：0 交给 OS；1 每组 fsync（默认）；N 每 N 个 commit group fsync。binlog cache 每会话 32KB，超了落临时文件。
10. **2PC**：redo prepare → binlog write+fsync（**提交点**）→ redo commit（可不 fsync）。崩溃判定：prepared 事务 XID 在 binlog 且事件组完整 → 提交，否则回滚；binlog 截断到最后有效位点。
11. **组提交**：binlog flush/sync/commit 三阶段 leader-follower；redo 共享 buffer + writer/flusher 线程 + group prepare；fsync 按组摊薄，高并发才有效；sync_delay 延迟换吞吐。
12. **doublewrite**：16KB 页 vs 4KB 原子写 → torn page；先顺序写完整副本（8.0.20+ 独立 `#ib_*.dblwr` 文件）再写原位；恢复先修页再重放 redo；redo 救不了坏页，dblwr 记不了全量修改，互补。
13. **双 1**：flush=1 + sync=1，本地最强持久性；但磁盘可能谎报 flush、异步复制主库崩溃仍丢已提交事务——后者靠半同步/MGR。
14. **一句话**：redo 管「不丢」、undo 管「能退」、binlog 管「能传」，2PC 让「不丢」和「能传」在崩溃后仍然说的是同一笔账。

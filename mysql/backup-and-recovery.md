# 备份与恢复：逻辑备份、物理备份与时间点恢复

> 一句话概括：备份的本质是「在某个一致性点上把数据固化下来，并保留此后所有变更的日志」——逻辑备份用 MVCC 快照换可移植性，物理备份用「拷贝 + redo 追尾 + 崩溃恢复」换速度，时间点恢复（PITR）用「全量 + binlog 重放」把恢复粒度从「备份时刻」细化到「任意一秒」；而**没有经过恢复演练的备份，等于没有备份**。

预计阅读时间：大约 85 分钟

所属主题：[MySQL 常见面试题总结](summary.md)

版本基线：本文以 MySQL 8.0（InnoDB）+ Percona XtraBackup 8.0 为基线，源码锚点用「源码文件#函数名」或工具名，8.4 LTS / 9.x 差异单独注明。

本文不重复 binlog/redo/undo 的写入机制（见 [redo、undo 与 binlog](redo-undo-and-binlog.md)）、RR 快照与 ReadView 的构造（见 [MVCC 与 ReadView](mvcc-and-readview.md)）、复制链路本身（见 [复制与高可用](replication-and-high-availability.md)），只聚焦「如何把数据备份出来、如何恢复回去、误操作怎么救」。文中命令与参数已对照 MySQL 官方文档、Percona XtraBackup 官方文档及 mysql/mysql-server 8.0 分支源码核实；个别无法从公开文档确认的点会明确标注。

---

## 0. 阅读路线

| 读者 | 建议阅读 | 关注点 |
| --- | --- | --- |
| 初级 / 刚接触 MySQL | 第 1 章、2.1~2.2、5.1~5.3、6.1、第 8 章 Q1/Q3/Q4 | 备份分类、mysqldump 怎么用、PITR 是什么、误删怎么救 |
| 中级 / 日常开发 | 全部，重点 2.3~2.5、3.2~3.3、4.2~4.6、5.4~5.5、6.2 | 一致性原理与边界、并行工具、xtrabackup 全流程、闪回前提 |
| 高级 / 准备面试 | 2.2~2.4 源码路径、4.3~4.5、4.7、5.2、6.3、第 8 章 | backup locks 与 log_status、prepare 与增量链、GTID 重放、8.0 数据字典对表导入的影响 |
| 选型 / 做架构 | 1.4、3.4、4.8、第 7 章、第 8 章 Q5/Q6 | RPO/RTO 账本、工具选型、3-2-1 与演练制度、从库为什么不是备份 |

目录：

1. 备份分类与恢复目标
2. mysqldump：逻辑备份的原理与边界
3. 并行逻辑备份：mysqlpump、MySQL Shell 与 mydumper
4. 物理备份 XtraBackup：为什么能热备
5. binlog 时间点恢复（PITR）
6. 误删恢复实战
7. 备份策略工程
8. 高频追问集
9. 参考资料
附：一页速记

---

## 1. 备份分类与恢复目标

### 1.1 逻辑备份 vs 物理备份

**结论**：逻辑备份导出的是「重建数据的 SQL/文本」，物理备份拷贝的是「数据文件本身」。前者慢但可移植，后者快但绑定版本与平台。**恢复速度差距通常比备份速度差距更致命**——逻辑恢复要逐行 INSERT、重建索引，物理恢复只是拷文件 + 一次崩溃恢复。

| 维度 | 逻辑备份 | 物理备份 |
| --- | --- | --- |
| 产物 | SQL 语句 / 分隔文本（mysqldump、mydumper、MySQL Shell dump） | 数据文件 + 日志副本（XtraBackup、MySQL Enterprise Backup、冷拷贝） |
| 备份速度 | 慢（SELECT 全表 + 文本序列化，mysqldump 单线程） | 快（文件级拷贝，可并行、可压缩） |
| 恢复速度 | 慢（重放 INSERT、维护二级索引、逐事务提交） | 快（copy-back + prepare，接近磁盘拷贝速度） |
| 一致性机制 | MVCC 一致性快照（`--single-transaction`）或全局读锁 | 拷贝期间追尾 redo log，prepare 阶段做崩溃恢复 |
| 跨版本 / 跨平台 | 好（SQL 文本与存储格式解耦，可 5.7 → 8.0、MySQL → 其他库） | 差（绑定页格式、redo 格式、大小端；XtraBackup 8.0 官方包仅 Linux） |
| 体积 | 文本通常更大（可管道压缩） | 接近数据文件实际大小（页内空闲空间也拷走） |
| 粒度 | 库 / 表 / 行（可带 WHERE） | 实例级为主，部分备份需额外处理 |
| 典型场景 | 小库、迁移、跨版本升级、单表归档 | 大库日常备份、快速恢复、搭建从库 |

### 1.2 全量、增量与差异

| 类型 | 定义 | 基线 | 恢复依赖 | MySQL 中的实现 |
| --- | --- | --- | --- | --- |
| 全量（full） | 备份全部数据 | 无 | 自身 | mysqldump、`xtrabackup --backup` |
| 增量（incremental） | 只备份**上次备份**（全量或增量）以来的变化 | 上一次备份 | 全量 + 之后每一个增量，按序合并 | XtraBackup 基于 LSN 的页级增量；**binlog 是官方推荐的逻辑增量**（见 5.1） |
| 差异（differential） | 只备份**上次全量**以来的变化 | 最近一次全量 | 全量 + 最后一个差异 | XtraBackup 把 `--incremental-basedir` 指向全量即可 |

官方备份策略文档明确把 binlog 当作增量备份机制：全量备份时 `FLUSH LOGS` 切出新 binlog，此后的 binlog 就是「自全量以来的全部变更」。这也是 PITR 的基础。

### 1.3 热备、温备与冷备

| 方式 | 备份期间业务可用性 | 一致性手段 | 代表 |
| --- | --- | --- | --- |
| 热备（hot） | 读写基本不受影响 | MVCC 快照 / backup locks + redo 追尾 | mysqldump `--single-transaction`、XtraBackup、MEB |
| 温备（warm） | 可读不可写 | 全局读锁 FTWRL 或 `read_only` | mysqldump `--lock-all-tables`、加锁后拷文件 |
| 冷备（cold） | 完全停机 | 停库后文件天然一致 | 停 mysqld 后拷贝 datadir（含 redo、binlog） |

**边界**：「热」是有条件的。mysqldump 的热只对 InnoDB 成立（MyISAM 没有 MVCC）；XtraBackup 的热对 InnoDB 成立，非 InnoDB 表仍要在备份末尾短暂加锁；`--single-transaction` 遇到并发 DDL 会破坏一致性（见 2.4）。冷备最简单也最可靠，代价是停机窗口，适合允许维护窗口的小实例。

### 1.4 RPO / RTO：备份策略的两个目标函数

- **RPO（Recovery Point Objective）**：能容忍丢多少数据，用时间衡量。决定「binlog 要不要实时归档、归档到哪」。binlog 完整保留时，理论上可恢复到故障前最后一个已提交事务，RPO ≈ 0；若 binlog 随机器一起损毁且没有异地副本，RPO 退化到「上一次全量备份的时刻」。
- **RTO（Recovery Time Objective）**：能容忍停多久。决定「全量多久做一次、用逻辑还是物理、恢复流程演练过没有」。RTO ≈ 取备份 + 恢复全量 + 重放 binlog + 校验 + 切流。全量越新、物理恢复越快，RTO 越小。

一个合格的备份集 = **全量备份 + （可选）增量 + 覆盖两者间隙的 binlog + 恢复所需的密钥/配置**。只备数据文件不备 binlog，等于放弃了 PITR 能力；只备 binlog 不做全量，恢复要重放建库以来的全部日志，RTO 不可接受。持久性参数（`sync_binlog=1` + `innodb_flush_log_at_trx_commit=1` 的「双 1」）保证崩溃时 binlog 不丢，是 RPO ≈ 0 的前提，机制见 [redo、undo 与 binlog](redo-undo-and-binlog.md)。

---

## 2. mysqldump：逻辑备份的原理与边界

### 2.1 结论与标准用法

**结论**：mysqldump 是最通用的逻辑备份工具，`--single-transaction` 让它在 InnoDB 上做到「不锁表的一致性备份」，`--source-data` 让它同时记下 binlog 位点，供搭建从库和 PITR 使用。它单线程、恢复慢，大库应换并行工具或物理备份。

```bash
# 全实例一致性逻辑备份：InnoDB 快照 + binlog 位点（注释形式）+ 存储程序/事件/触发器
mysqldump --single-transaction --source-data=2 --flush-logs \
  --routines --events --triggers --all-databases \
  > full_$(date +%F).sql

# 恢复（目标实例建议先设 foreign_key_checks=0、unique_checks=0 加速导入）
mysql -uroot -p < full_2026-11-30.sql
```

几个容易记错的默认值（8.0）：

| 选项 | 默认 | 说明 |
| --- | --- | --- |
| `--triggers` | 开 | 触发器随表导出 |
| `--routines` / `--events` | **关** | 8.0 起存储过程/事件定义在数据字典里，`--all-databases` 也不会自动带上，必须显式加 |
| `--opt` | 开 | 等价于 `--add-drop-table --add-locks --create-options --disable-keys --extended-insert --lock-tables --quick --set-charset` |
| `--lock-tables` | 开（来自 `--opt`） | 但 `--single-transaction` 或 `--lock-all-tables` 会自动把它关掉 |
| `--set-gtid-purged` | AUTO | GTID 开启且 `gtid_executed` 非空时，输出 `SET @@GLOBAL.gtid_purged` 与 `SET @@SESSION.sql_log_bin=0` |

`--all-databases` 会导出包括 `mysql` 系统库在内的所有库，但**不会**自动开启 `--lock-all-tables`（源码中只有 `--source-data`/`--dump-replica` 才会联动开启）；`performance_schema` 默认不导出。

### 2.2 机制：--single-transaction 为什么不锁表

**结论**：`--single-transaction` = 「把会话隔离级别设为 RR + 开启一致性快照事务」，之后所有 SELECT 都读同一个 ReadView，靠 MVCC 而不是锁来保证一致性。

源码路径（`client/mysqldump.cc#start_transaction`，8.0 分支）：

```c
static int start_transaction(MYSQL *mysql_con) {
  /* ... 需要 REPEATABLE READ，不能更低的隔离级别 ... */
  mysql_query_with_error_report(mysql_con, nullptr,
      "SET SESSION TRANSACTION ISOLATION LEVEL REPEATABLE READ");
  mysql_query_with_error_report(mysql_con, nullptr,
      "START TRANSACTION /*!40100 WITH CONSISTENT SNAPSHOT */");
}
```

机制拆解：

1. **RR + WITH CONSISTENT SNAPSHOT**：事务开启时立即构造 ReadView（而不是等第一条 SELECT），整个 dump 期间所有表的所有 SELECT 都基于这同一个快照。其他会话的 INSERT/UPDATE/DELETE 对 dump 不可见——读的是 undo 版本链上的旧版本，不需要加任何行锁或表锁。ReadView 的可见性判定见 [MVCC 与 ReadView](mvcc-and-readview.md)。
2. **为什么必须 RR**：RC 下每条 SELECT 都重建 ReadView，dump 到第 100 张表时看到的是「最新数据」，与第 1 张表不在同一时间点，备份就不一致了。源码注释明确写了不能用更低隔离级别。
3. **互斥关系**：`--single-transaction` 自动关闭 `--lock-tables`；与 `--lock-all-tables` 同时使用直接报错退出（`get_options` 中的显式检查）。逻辑上也好理解：快照读和全局读锁是两条互斥的一致性路线。

**边界/代价**：

- **只对支持 MVCC 的引擎有效**（InnoDB）。dump 期间的 MyISAM、MEMORY 表没有快照保护，内容可能变化——官方文档原话：只有 InnoDB 表被一致性导出。
- **长事务代价**：dump 持续多久，这个 RR 事务就持有多久，undo 版本链无法 purge，history list 增长，大库长时间 dump 会拖累线上查询（机制见 [MVCC 与 ReadView](mvcc-and-readview.md)）。
- **DDL 会破坏一致性**（见 2.4）。

**追问：--single-transaction 备份期间业务写入会怎样？**
期望答案：写入正常进行，dump 读不到这些新写入（快照隔离）；备份的一致性点是 `START TRANSACTION` 那一刻，配合 `--source-data` 记录的 binlog 位点，恢复后再重放该位点之后的 binlog 就能补齐备份期间的写入——这正是「全量 + binlog」的衔接逻辑。

### 2.3 机制：--source-data 与 binlog 位点

**结论**：`--source-data`（8.0.26 引入，替代被弃用的 `--master-data`）把备份时刻的 binlog 文件名与位点写进 dump 文件，是搭建从库和 PITR 的「衔接坐标」。`=1` 输出为可执行的复制配置语句，`=2` 输出为注释（推荐，避免恢复时误执行）。

关键机制：**位点必须和快照在同一时刻读取**。InnoDB 快照开启后业务仍在写，binlog 位点一直在涨，所以 mysqldump 的做法是「短暂 FTWRL → 读位点 → 开快照 → 立刻放锁」：

```text
FLUSH /*!40101 LOCAL */ TABLES        ← 先普通 FLUSH，缩短后面 FTWRL 的等待窗口
FLUSH TABLES WITH READ LOCK           ← 全局读锁，业务写入短暂阻塞
SHOW MASTER STATUS                    ← 读取 binlog 文件名 + 位点（+ GTID）
START TRANSACTION WITH CONSISTENT SNAPSHOT  ← 在锁内开快照
UNLOCK TABLES                         ← 放锁，此后全程无锁 dump
```

对应源码锚点：`client/mysqldump.cc#do_flush_tables_read_lock`（先 FLUSH TABLES 再 FTWRL，注释说明这是为了降低长更新语句导致 FTWRL 长时间卡住的概率）、`#do_show_master_status`、`#start_transaction`、`#do_unlock_tables`。官方备份策略文档也确认：「备份开始时获取全局读锁，读到 binlog 坐标后立即释放；若此时有长更新语句在跑，FLUSH 可能等待」。

输出示例（`--source-data=2`）：

```sql
-- Position to start replication or point-in-time recovery from
-- CHANGE REPLICATION SOURCE TO SOURCE_LOG_FILE='binlog.000042', SOURCE_LOG_POS=4;
```

语句形式自 8.0.23 起为 `CHANGE REPLICATION SOURCE TO`（8.0.23 前为 `CHANGE MASTER TO` + `MASTER_LOG_FILE`/`MASTER_LOG_POS`）；选项名则是 8.0.26 才从 `--master-data` 改为 `--source-data`，两个版本号不要混淆。

配套细节：

- `--flush-logs` 在全量备份时切出新 binlog。单独使用时每 dump 一个库 flush 一次；与 `--source-data` 或 `--lock-all-tables` 同用时只在加锁时刻 flush 一次，保证「dump 内容」与「新 binlog 起点」严格对齐。
- 8.0.26 起用 `--source-data`；`--master-data` 仍可用但打印弃用警告（源码 `OPT_MASTER_DATA_DEPRECATED` 分支）。8.4 LTS 起旧 master/slave 术语语法全面移除，新脚本一律用 `--source-data`。
- GTID 模式下 `--set-gtid-purged=AUTO` 还会写入 `SET @@GLOBAL.gtid_purged`，让目标实例知道「这些 GTID 已应用过」，重放 binlog 时自动跳过（见 5.4）。注意 8.0.32 之前它与 `--single-transaction` 同用可能产生不一致输出；8.0.32 起修复，但要求账号有 `RELOAD` 或 `FLUSH_TABLES` 权限。

### 2.4 边界：什么时候 --single-transaction 不成立

| 场景 | 后果 | 对策 |
| --- | --- | --- |
| dump 期间其他会话执行 `ALTER TABLE` / `CREATE TABLE` / `DROP TABLE` / `RENAME TABLE` / `TRUNCATE TABLE` | 一致性读**不与这些 DDL 隔离**：dump 的 SELECT 可能读到错误内容或直接失败（官方文档明确列出这五类） | 备份窗口避开 DDL；或用 backup locks 阻塞 DDL（XtraBackup / MySQL Shell 的做法）；DDL 变更走发布流程与备份错峰 |
| 含 MyISAM / MEMORY 表 | 这些表没有快照，备份期间可变，与 InnoDB 部分不在同一时间点 | 全实例一致需 `--lock-all-tables`（FTWRL 持锁整个 dump 期间，业务只读）；或把非事务表迁到 InnoDB |
| 与 `--lock-all-tables` 同用 | 直接报错退出 | 二选一 |
| 大库长时间 dump | 长 RR 事务阻碍 undo purge；单线程导出慢 | 换 mydumper / MySQL Shell 并行，或 XtraBackup 物理备份 |

**追问：为什么 DDL 会破坏快照一致性？**
期望答案：MVCC 快照保护的是「行版本」，而 DDL 改变的是表结构本身（数据字典与表空间文件）。TRUNCATE/DROP 直接换掉或删掉表空间，ALTER 可能重建表，这些操作不受 ReadView 约束；dump 线程按旧表结构去 SELECT 新结构（或已不存在的表），就会读错或报错。所以「快照一致性」的前提是备份期间表结构不变。

### 2.5 大库 dump 的缺点与恢复加速

**缺点**：导出单线程（一个连接顺序 SELECT 所有表）；恢复更慢——mysql 客户端逐条执行 INSERT，InnoDB 要维护聚簇索引与所有二级索引、逐事务写 redo/binlog。百 GB 级库用 mysqldump 恢复动辄数小时，RTO 不可接受。

恢复侧可做的加速（不改变正确性的前提下）：

| 手段 | 说明 |
| --- | --- |
| `--extended-insert`（默认开） | 多行一条 INSERT，减少解析与提交次数 |
| `SET foreign_key_checks=0` | 跳过外键校验（导入顺序不受约束），导完恢复为 1 |
| `SET unique_checks=0` | 允许 InnoDB 对二级索引使用 change buffering 批量合并；唯一性语义仍由索引保证，导完恢复为 1 |
| 批量提交 | dump 文件用 `--no-autocommit` 让每表一个事务，或恢复时 `autocommit=0` 分批 COMMIT，避免逐行提交 |
| 先数据后索引 | mysqlpump / MySQL Shell `deferTableIndexes` / myloader 支持延迟建二级索引；mysqldump 本身不支持 |

注意 `--opt` 里的 `--disable-keys`（`ALTER TABLE ... DISABLE KEYS`）**只对 MyISAM 的非唯一索引有效**，对 InnoDB 无加速作用——这是面试常设的陷阱。

**选型判断**：几十 GB 以内、需要跨版本/跨平台、或只备个别库表 → mysqldump 足够；更大规模 → 第 3 章并行逻辑工具或第 4 章物理备份。

---

## 3. 并行逻辑备份：mysqlpump、MySQL Shell 与 mydumper

### 3.1 mysqlpump：已退场，不要再选

**结论**：mysqlpump 是 MySQL 5.7.8 引入的并行逻辑备份工具（库间与库内对象并行、支持延迟建二级索引加速恢复），**8.0.34 起弃用，8.4.0 起连同 `lz4_decompress`、`zlib_decompress` 两个辅助工具一起移除**。官方给出的替代者是 mysqldump 与 MySQL Shell dump utilities。

面试价值在于版本归属：说「mysqlpump 是并行 mysqldump」只答对一半，补上「8.0.34 弃用、8.4 移除，新项目用 MySQL Shell 或 mydumper」才是完整答案。存量 5.7/8.0 脚本仍可能见到它，迁移时直接换工具即可，产物都是 SQL，恢复方式不变。

### 3.2 MySQL Shell util.dumpInstance / util.loadDump：官方并行方案

**结论**：MySQL Shell 8.0.21 引入 `util.dumpInstance()` / `util.dumpSchemas()`（8.0.22 增加 `util.dumpTables()`），提供多线程导出、表内分块、默认 zstd 压缩，以及比 mysqldump 更聪明的一致性流程：**短暂 FTWRL 只用来对齐各线程快照，随后换成 backup lock，DML 全程不受影响**。

一致性流程（`consistent: true`，默认）：

```text
1. FLUSH TABLES WITH READ LOCK            ← 需要 RELOAD 权限；无则退化为 LOCK TABLES
2. 每个导出线程各自建立连接并执行：
   SET SESSION TRANSACTION ISOLATION LEVEL REPEATABLE READ;
   START TRANSACTION WITH CONSISTENT SNAPSHOT;
3. 所有线程快照就绪后 → LOCK INSTANCE FOR BACKUP（backup lock，阻塞 DDL 不阻塞 DML）
4. UNLOCK TABLES（释放 FTWRL）→ 多线程并行导出
```

相比 mysqldump 的「单连接单快照」，这里的关键是**多个线程的快照必须在同一时间点**：FTWRL 把所有写入冻住，各线程在冻住期间开快照，自然对齐；对齐后立刻把全局读锁降级为只拦 DDL 的 backup lock。Shell 8.0.29 起不再强制要求 `BACKUP_ADMIN` 权限——拿不到 backup lock 时会做额外一致性检查，检查失败则实例级 dump 停止。

关键选项（默认值已核实）：

| 选项 | 默认 | 说明 |
| --- | --- | --- |
| `threads` | 4 | 并行导出线程数，每线程独立连接 |
| `chunking` / `bytesPerChunk` | true / `"64M"`（8.0.22 起；8.0.21 为 32M） | 大表按主键范围切成多个 chunk 文件，导出与加载都能并行 |
| `compression` | `zstd` | 可选 gzip / none |
| `consistent` | true | 一致性快照 + backup lock；仅 InnoDB 表保证一致 |

```js
// mysqlsh 中执行
util.dumpInstance('/backup/dump-20261130', {threads: 8, bytesPerChunk: '128M'})
util.loadDump('/backup/dump-20261130', {threads: 8, deferTableIndexes: 'all'})
```

恢复侧 `util.loadDump()` 用 `LOAD DATA LOCAL INFILE` 批量加载（目标实例必须 `local_infile=ON`），比逐条 INSERT 快得多；`deferTableIndexes` 取值 `off | fulltext | all`，**默认 fulltext**（只延迟全文索引），设为 `all` 则加载期间只建主键、其余二级索引全部延后创建，显著缩短大表加载时间；官方例外：**定义在自增列上的索引仍会在加载期间创建**（MySQL Shell 8.0.22 起），所以「只建主键」不是绝对的。dump 默认还会导出用户账号、events、routines、triggers。

**边界**：一致性仍然只覆盖 InnoDB；dump 产物是 Shell 私有目录格式（DDL SQL + 分块 TSV + 元数据），只能用 `util.loadDump` 恢复，不能直接 `mysql <`；跨版本导入时注意 Shell 版本兼容（8.0.27 起的 dump 不能被更老 Shell 加载）。

### 3.3 mydumper / myloader：社区并行方案

**结论**：mydumper 是第三方多线程逻辑备份工具，核心思路与 Shell 类似——「全局锁对齐快照 → 各线程一致性读 → 尽早放锁」，另外提供按行数/文件大小分块、长查询保护、限流等生产化能力；myloader 多线程恢复。

一致性机制（官方 locks 文档）：

- 默认同步模式 `--sync-thread-lock-mode=FTWRL`：用 FTWRL 让所有导出线程停在同一时间点（新版本提供 `AUTO` 按厂商选最优模式）。
- `--trx-tables` 默认开启：假定全是事务表，**缩短全局锁持有时间**；一旦发现有非事务表会停止，需显式 `--no-trx-tables` 才导出它们——非事务表在全局锁持有期间用 `LOCK TABLES` 锁住、由专用线程导出，等这些线程拿到锁后才释放全局锁。
- Percona Server 上可用 `SNAP_CLONE` 模式：开一个 `START TRANSACTION WITH CONSISTENT SNAPSHOT` 再用 `... FROM SESSION` 克隆给每个线程，**所有线程共享完全相同的快照，无需全局读锁**（这是 Percona Server 的扩展语法，社区版 MySQL 没有）。
- DDL 保护：尽可能加 `LOCK INSTANCE FOR BACKUP`（Percona Server 8.0）/ `LOCK TABLES FOR BACKUP`（PS 5.7），`--no-backup-locks` 可关。注意 PS 8.0 的 backup lock 不阻塞非事务表写入，mydumper 会对非事务表给出「可能与快照不一致」的警告。
- `NO_LOCK` 模式不做全局同步，**可能产生不一致备份**，仅用于明确不需要一致性的场景。

分块与保护选项：

| 选项 | 默认 | 说明 |
| --- | --- | --- |
| `-t, --threads` | 4（最小 2，0 = CPU 数） | 导出线程数，可按 `非事务:事务` 分配 |
| `-r, --rows` | — | 按行数分块，支持 `MIN:START_AT:MAX`；自适应：单块查询 <1s 则块翻倍、>2s 则减半 |
| `-F, --chunk-filesize` | — | 按 MB 切文件，便于 myloader 多线程 |
| `-l, --long-query-guard` | 60s | 发现超过阈值的长查询则中止（`-K` 改为杀掉长查询） |
| `--throttle` | — | 按 `Threads_running` 等状态限流 |

```bash
mydumper --threads 8 --rows 500000 --chunk-filesize 256 \
  --long-query-guard 120 --kill-long-queries \
  --outputdir /backup/mydumper-$(date +%F)

myloader --directory /backup/mydumper-2026-11-30 --threads 8 \
  --queries-per-transaction 1000 --overwrite-tables
```

myloader 侧：`--threads` 默认 4；`--queries-per-transaction` 默认 1000（每 1000 条查询一个事务，避免逐行提交）；`--drop-table` 控制表已存在时的行为（FAIL/NONE/DROP/TRUNCATE/DELETE，默认 FAIL）；`--source-data` 会把 metadata 文件里的 binlog 位点用于建立复制。mydumper 的 metadata 文件记录备份时刻的 binlog 坐标，作用等同 mysqldump 的 `--source-data` 注释。

### 3.4 并行逻辑工具选型

| 维度 | mysqldump | mysqlpump | MySQL Shell dump | mydumper/myloader |
| --- | --- | --- | --- | --- |
| 并行导出 | 无 | 库/对象级 | 线程 + 表内 chunk | 线程 + 表内 chunk |
| 表内分块 | 无 | 无 | 有（bytesPerChunk） | 有（--rows / --chunk-filesize） |
| 一致性 | RR 快照（单连接） | RR 快照 | 多线程快照对齐 + backup lock | FTWRL 对齐 / PS 快照克隆 |
| 压缩 | 管道 gzip | --compress-output | 内置 zstd/gzip | 管道/内置压缩 |
| 恢复加速 | extended-insert | 延迟二级索引 | LOAD DATA + deferTableIndexes | 多线程 + 批量事务 |
| 维护状态 | 官方维护 | **8.4 已移除** | 官方维护，推荐 | 社区活跃 |
| 适用 | 小库、迁移、单表 | 存量脚本 | 官方生态、上云（OCI/HeatWave） | 大库、需要精细限流/分块 |

---

## 4. 物理备份 XtraBackup：为什么能热备

### 4.1 结论：拷贝 + redo 追尾 + 崩溃恢复

**结论**：XtraBackup 的热备能力建立在 InnoDB 崩溃恢复机制之上——**备份阶段故意拷出一份「不一致」的数据文件，同时持续追尾拷贝 redo log；prepare 阶段用这份 redo 对数据文件做一次崩溃恢复，把不一致修成一致**。官方原话：「It copies your InnoDB data files, which results in data that is internally inconsistent; but then it performs crash recovery on the files to make them a consistent, usable database again.」

为什么拷文件必然不一致：数据文件几百 GB，拷贝要几十分钟，期间业务一直在改页。先拷的页是旧状态，后拷的页是新状态，文件集合不对应任何单一时间点。InnoDB 自己启动时也会遇到同样的问题（脏页没刷完就崩溃），解法就是 redo 前滚 + undo 回滚——XtraBackup 把这套机制搬到了备份工具里。

### 4.2 备份阶段流程

```mermaid
flowchart TD
    A["xtrabackup --backup --target-dir=/backup/base"] --> B["记录起始 LSN<br/>（xtrabackup_checkpoints: from_lsn）"]
    B --> C["拷贝 InnoDB 数据文件<br/>ibdata1 / *.ibd / undo …<br/>（期间页持续被修改，拷贝结果不一致）"]
    B --> D["后台线程持续追尾拷贝 redo log<br/>→ xtrabackup_logfile<br/>（redo 循环写，必须赶在覆盖前拷走）"]
    C --> E{"实例是否只有 InnoDB 表？"}
    E -- 是 --> F["不加全局锁<br/>从 performance_schema.log_status<br/>读取一致的 binlog 位点 + GTID + LSN"]
    E -- 否 --> G["InnoDB 数据与日志拷完后<br/>LOCK INSTANCE FOR BACKUP（backup lock）<br/>拷贝 MyISAM 等非 InnoDB 文件"]
    G --> H["停止 redo 拷贝，取最终 binlog 位点"]
    F --> I["写 xtrabackup_binlog_info / xtrabackup_checkpoints<br/>备份结束（to_lsn）"]
    H --> I
```

机制要点：

1. **redo 追尾是热备的命门**。redo log 是循环写的（round-robin），旧日志会被覆盖。XtraBackup 必须从备份开始那一刻起持续拷贝 redo，保证「数据文件拷贝期间发生的每一次修改」都有日志可追。如果写入太快、redo 在拷走前就被覆盖，备份失败。MySQL 8.0.30 引入 redo log consumer 机制后，XtraBackup 8.0.30-23 起提供 `--register-redo-log-consumer`（默认关）：注册为消费者后，**服务器不会覆盖 XtraBackup 尚未拷走的 redo**，从根本上消除这个竞态。
2. **一致性位点从哪来**。纯 InnoDB 实例：查询 `performance_schema.log_status`（MySQL 8.0.11 引入），服务器短暂「冻结」日志相关操作，返回同一快照下的 binlog 文件名/位点、`gtid_executed`、各复制通道 relay log 位点、InnoDB LSN——不需要任何全局锁。有非 InnoDB 表：InnoDB 部分拷完后才加 backup lock 拷非 InnoDB 文件，最后取 binlog 位点。
3. **产物文件**：`xtrabackup_checkpoints`（backup_type / from_lsn / to_lsn / last_lsn）、`xtrabackup_binlog_info`（binlog 文件名 + 位点 + GTID 集合，PITR 与搭从库的衔接坐标）、`xtrabackup_logfile`（追尾拷来的 redo）、`backup-my.cnf`、`xtrabackup_info`，以及数据文件本身。

源码锚点：`storage/innobase/xtrabackup/src/xtrabackup.cc#xtrabackup_backup_func`（Percona XtraBackup 8.0 分支，备份主流程）。

### 4.3 机制：backup locks 替代 FTWRL

**结论**：MySQL 8.0 的 `LOCK INSTANCE FOR BACKUP`（8.0.3 引入）是实例级备份锁：**允许 DML，阻塞一切可能破坏备份一致性的文件操作与 DDL**。XtraBackup 8.0 用它替代 FTWRL，把「备份期间业务只读」降级为「备份期间不能做 DDL」。

| 行为 | LOCK INSTANCE FOR BACKUP | FLUSH TABLES WITH READ LOCK |
| --- | --- | --- |
| InnoDB DML（INSERT/UPDATE/DELETE） | **允许** | 阻塞 |
| 普通 SELECT | 允许 | 允许 |
| DDL（CREATE/ALTER/DROP/RENAME/TRUNCATE 等） | 阻塞 | 阻塞 |
| 文件创建/重命名/删除 | 阻塞 | 阻塞 |
| REPAIR / TRUNCATE / OPTIMIZE TABLE、账号管理语句 | 阻塞 | 阻塞 |
| 用户临时表的 DDL、新建 binlog 文件 | **允许**（否则 DML 会被间接卡住） | 阻塞 |
| 所需权限 | `BACKUP_ADMIN` | `RELOAD` + `LOCK TABLES` |
| 多会话同时持有 | 允许 | 互斥语义不同 |
| 与事务锁/表锁的关系 | 独立，可叠加 | — |

两个细节：backup lock 持有期间禁止 `PURGE BINARY LOGS`（8.0.28 起显式禁止），因为删文件违反备份锁规则；`lock_wait_timeout` 决定获取备份锁的等待上限。

XtraBackup 的用锁策略（官方 how-xtrabackup-works）：

- **尽量不用锁**：纯 InnoDB 实例全程无全局锁，位点取自 `log_status`。
- 非 InnoDB 表：InnoDB 数据与日志拷完后才加 backup lock 拷它们，避免阻塞 InnoDB DML。
- **例外**：社区版 MySQL 8.0 上使用 `--slave-info`（备份从库时记录其复制位点）仍需 FTWRL，因为社区版 `log_status` 不含 relay log 坐标；Percona Server 8.0 扩展了该表，连 `--slave-info` 也不需要锁。
- 查询 `log_status` 需要 `BACKUP_ADMIN` 权限。

**追问：为什么备份锁要放行临时表 DDL 和新建 binlog？**
期望答案：备份锁的目标是「冻结会影响备份一致性的持久化文件变化」，而不是停业务。用户临时表不属于备份范围；binlog 只增不删（备份期间禁止 purge），新文件创建不影响已拷贝内容的一致性。若连这两者都阻塞，DML 会在 binlog 切换时间接被卡住，热备就名不副实了。

### 4.4 prepare：模拟崩溃恢复

**结论**：`xtrabackup --prepare` 启动一个内嵌在工具里的 InnoDB，对备份目录做一次崩溃恢复：**前滚已提交事务的 redo（物理操作，直接改页偏移），再用 undo 回滚未提交事务（逻辑操作）**。prepare 之后数据文件才对应单一时间点，才能用于启动实例。

```bash
xtrabackup --prepare --target-dir=/backup/base
# 输出末尾应见：InnoDB: Shutdown completed; log sequence number <to_lsn> ... completed OK!
```

机制细节：

- redo apply 是物理的：把日志记录应用到表空间文件的具体页偏移；undo 回滚是逻辑的：XtraBackup 初始化数据字典，利用表空间里的 SDI（Serialized Dictionary Information，表定义的 JSON 序列化）把 `table_id` 关联到表空间与索引页，逐条回滚未提交修改。
- **一致性点是备份结束时刻，不是开始时刻**：InnoDB 数据被前滚到备份完成那一刻，与加锁拷贝的非 InnoDB 数据对齐——所以 MyISAM 与 InnoDB 最终一致。
- prepare 可以在任何机器上做（不必是源库或目标库），适合把备份传到专用恢复机处理。
- `--use-memory` 控制 prepare 用的缓冲池大小，默认 100MB，官方推荐 1~2GB；多 IBD 文件可用 `--parallel` 并行处理。
- **不要中断 prepare**：官方警告中断可能导致数据文件损坏、备份不可用。

源码锚点：`storage/innobase/xtrabackup/src/xtrabackup.cc#xtrabackup_prepare_func`。崩溃恢复本身的判定逻辑（为什么需要前滚+回滚）见 [redo、undo 与 binlog](redo-undo-and-binlog.md)。

### 4.5 增量备份与 prepare 链

**结论**：XtraBackup 增量基于 **InnoDB 页的 LSN**：只拷贝「页 LSN 大于基线 to_lsn」的页（产物是 `.delta` 文件）。恢复时必须把增量按序合并进全量，且**除最后一个增量外，每一步 prepare 都要加 `--apply-log-only` 跳过回滚阶段**——否则增量链作废。

```bash
# 周日全量，周一/周二增量（各自基于上一次备份）
xtrabackup --backup --target-dir=/backup/base
xtrabackup --backup --target-dir=/backup/inc1 --incremental-basedir=/backup/base
xtrabackup --backup --target-dir=/backup/inc2 --incremental-basedir=/backup/inc1
# 也可用 --incremental-lsn=<LSN> 直接指定基线；basedir 指向全量即为差异备份
```

每个备份目录的 `xtrabackup_checkpoints` 记录衔接关系：

```text
# base                          # inc1
backup_type = full-backuped     backup_type = incremental
from_lsn = 0                    from_lsn = 1626007   ← 必须等于 base 的 to_lsn
to_lsn = 1626007                to_lsn = 1698300
```

prepare 链（官方 prepare-incremental-backup 文档）：

```bash
# 1) 全量：只前滚，不回滚
xtrabackup --prepare --apply-log-only --target-dir=/backup/base
# 2) 中间增量：合并 delta + 只前滚
xtrabackup --prepare --apply-log-only --target-dir=/backup/base --incremental-dir=/backup/inc1
# 3) 最后一个增量：合并 delta + 完整恢复（前滚 + 回滚）
xtrabackup --prepare --target-dir=/backup/base --incremental-dir=/backup/inc2
# 最终数据在 /backup/base，不在增量目录
```

**为什么中间步骤不能回滚**（最高频追问）：备份 A 时刻未提交的事务，可能在备份 B 时刻之前提交。如果 prepare A 时就把未提交事务回滚掉，B 里这些事务的后续修改就失去了基础，增量再也合并不上去。官方警告原话：不用 `--apply-log-only` 阻止回滚，增量备份将不可用（unusable）。`--apply-log-only` 的备份本身仍可恢复——启动时 InnoDB 会发现回滚没做完，在后台补完，只是会提示「数据库非正常关闭」。

**边界**：增量只针对 InnoDB（页 LSN 是 InnoDB 概念）；`--incremental-lsn` 给错 LSN 工具不会校验，可能产生无效增量；增量链越长恢复越慢、任何一环损坏全链作废，所以增量周期不宜过长（常见日增量 + 周全量）。

### 4.6 恢复流程：stop → copy-back → chown → start

**结论**：物理恢复 = 把 prepare 好的备份拷回 datadir。三个硬前提：**备份已 prepare、mysqld 已停止、datadir 为空**。

```bash
systemctl stop mysqld
mv /var/lib/mysql /var/lib/mysql.old      # 保留旧目录以便回退；copy-back 要求目标为空
xtrabackup --copy-back --target-dir=/backup/base
chown -R mysql:mysql /var/lib/mysql       # 恢复文件属主是执行备份的用户，必须改回 mysql
systemctl start mysqld
```

- `--copy-back` 拷贝；`--move-back` 移动（不保留备份）；也可 `rsync -avrP /backup/base/ /var/lib/mysql/`。
- 忘记 chown 是最常见翻车点：启动报 `Could not open file '/var/lib/mysql/ibdata1' for reading: Permission denied`。
- 不能向运行中实例的 datadir 恢复（部分表导入除外）。
- 恢复后若要接 PITR 或搭从库，读 `xtrabackup_binlog_info` 拿备份时刻的 binlog 位点与 GTID（见 5.3、5.4）。
- 加密表空间（TDE）的备份，prepare/恢复需要带上对应 keyring（如 `--keyring-file-data`）；**keyring 丢失 = 备份不可恢复**，密钥必须与备份分开保管。

### 4.7 版本匹配、压缩与加密

**版本匹配规则**（官方 server-backup-version-comparison 文档）：

| 场景 | 行为 |
| --- | --- |
| XtraBackup 版本 = 服务器版本 | 正常 |
| XtraBackup 版本 > 服务器版本（同系列） | 正常（设计上兼容更旧服务器） |
| XtraBackup 版本 < 服务器版本 | **默认报错停止**（redo/内部结构可能已变，旧工具会产出损坏备份）；`--no-server-version-check`（8.0.22-15 引入）可强制跳过，风险自担 |
| 跨大版本 | 不允许：PXB 8.0 不能备 5.7（用 PXB 2.4），也不能备 8.4（用 PXB 8.4 系列） |

8.0.34 起版本检查默认禁用，配合 `lock-ddl=ON` 可备份更新或更旧的服务器版本；PXB 8.0.35-36 官方支持 MySQL/Percona Server 8.0.34 及后续 8.0.x。Percona 另有 8.4 系列文档对应 MySQL 8.4 LTS（以及曾跟随 innovation 系列的 8.2 等版本）。**实践口径：XtraBackup 与服务端同系列、版本尽量对齐，升级服务器时同步升级备份工具，并把「备份工具版本」写进升级检查单。**

压缩（注意版本分界）：

| PXB 版本 | `--compress` 默认算法 | 产物 |
| --- | --- | --- |
| ≤ 8.0.33-28 | quicklz（qpress 格式） | `*.qp`，解压需 qpress 工具 |
| ≥ 8.0.34-29 | **ZSTD**（GA），可选 `--compress=lz4` | `*.zst` / `*.lz4`；`--decompress` 仍兼容旧 qp |

```bash
xtrabackup --backup --compress --compress-threads=4 --target-dir=/backup/base
xtrabackup --decompress --remove-original --target-dir=/backup/base   # 恢复前先解压
```

加密（libgcrypt 实现，保护备份文件本身，与 InnoDB TDE 是两回事）：

```bash
openssl rand -base64 24 > /backup/keyfile        # 密钥与备份分开存放！
xtrabackup --backup --encrypt=AES256 --encrypt-key-file=/backup/keyfile \
  --encrypt-threads=4 --target-dir=/backup/base
xtrabackup --decrypt=AES256 --encrypt-key-file=/backup/keyfile --target-dir=/backup/base
```

`--encrypt` 支持 AES128/192/256；`--encrypt-key` 与 `--encrypt-key-file` 互斥（命令行传 key 会暴露在进程列表，推荐 keyfile，注意编辑器可能插入换行导致 key 长度错误）；解密也可用 `xbcrypt` 逐文件处理。流式备份 `--stream=xbstream` 配合 `xbcloud put --storage=s3` 可直接上传对象存储，是异地副本的常用通道。

### 4.8 XtraBackup vs MySQL Enterprise Backup

| 维度 | Percona XtraBackup | MySQL Enterprise Backup（MEB） |
| --- | --- | --- |
| 授权 | 开源免费 | 商业（MySQL Enterprise Edition 订阅） |
| 原理 | 拷贝 + redo 追尾 + 内嵌 InnoDB 崩溃恢复 | 同为物理备份；InnoDB 热备、其他引擎温备 |
| 增量 / 压缩 / 加密 | 支持（LSN 增量、ZSTD/lz4、AES） | 支持（官方文档明确列出增量与压缩备份） |
| backup locks | 8.0 自动使用 | 8.0 同样使用 |
| 部分备份 / 单表恢复 | 支持（--tables 等，恢复需导入流程） | 支持，含传输表空间等集成能力 |
| 生态 | Percona Server / MySQL 社区版 / PXC | Oracle 官方支持、与 MySQL Enterprise 工具链集成 |
| 选型 | 社区版 MySQL 的事实标准 | 已购 Enterprise 订阅、需要官方支持兜底 |

---

## 5. binlog 时间点恢复（PITR）

### 5.1 原理：全量备份 + binlog 重放

**结论**：全量备份只能恢复到「备份时刻」；binlog 记录了此后每一个已提交变更，把 binlog 重放到指定位置/时间，就能恢复到**任意时间点**——包括误删前一刻。官方把这套机制称为 point-in-time (incremental) recovery，binlog 就是逻辑增量备份。

```mermaid
flowchart LR
    subgraph 备份侧
        F["周日 01:00 全量备份<br/>记录位点 binlog.000042:4<br/>（--source-data=2 / xtrabackup_binlog_info）"]
        B["binlog.000042 → 000043 → …<br/>持续归档（含误删事件）"]
    end
    subgraph 恢复侧["恢复侧（建议在新实例上操作）"]
        R["1. 恢复全量到新实例<br/>数据回到周日 01:00"]
        P["2. mysqlbinlog 重放<br/>--start-position=4<br/>--stop-position=误删事件起点"]
        S["3. 跳过误删事件<br/>--start-position=误删事件终点 继续重放至目标时刻"]
        V["4. 校验数据 → 切流 / 回灌缺失数据"]
    end
    F --> R
    B --> P
    R --> P --> S --> V
```

两个前提：全量备份必须带 binlog 位点（否则不知道从哪开始重放）；binlog 必须保留完整（被 purge 掉的区间无法恢复，见 5.5）。重放建议在新实例上做，校验后再切流或只回灌受影响的数据，避免在受损生产实例上二次操作。

### 5.2 mysqlbinlog 参数语义（精确口径）

| 参数 | 语义 | 注意 |
| --- | --- | --- |
| `--start-position=N` | 从**第一个起始位置 ≥ N 的事件**开始输出 | 作用于命令行第一个日志文件；N 必须是事件边界 |
| `--stop-position=N` | 输出到**起始位置 < N 的最后一个事件**为止（半开区间 [start, stop)） | 作用于最后一个日志文件；跨越 N 的事件会被完整处理 |
| `--start-datetime='YYYY-MM-DD HH:MM:SS'` | 从第一个时间戳 ≥ 该值的事件开始 | 时间按 **mysqlbinlog 运行机器的本地时区**解释 |
| `--stop-datetime=...` | 在第一个时间戳 ≥ 该值的事件处停止（该事件不输出） | 同上；秒级精度，同一秒内多个事件无法区分，精确切割用 position |
| `--exclude-gtids=gtid_set` | 不输出集合内的事务 | GTID 模式过滤 |
| `--include-gtids=gtid_set` | 只输出集合内的事务 | 配合远程 dump 可在源端过滤 |
| `--skip-gtids` | 输出中不写 GTID | **官方明确：生产恢复中不应使用**，仅用于把事务当作全新事务灌入无关实例的特殊场景 |
| `--base64-output=decode-rows -v` | 把 row 事件解码为 `### INSERT/UPDATE/DELETE` 注释 SQL，便于人工审阅 | 此输出**不能用于重放**（BINLOG 语句被抑制）；重放用默认 AUTO |
| `--database=db` | 只输出该库的变更 | row 格式按「表所属库」过滤，与 USE 无关；statement 格式按默认库过滤，MIXED 下跨库更新会漏 |

row 事件解码后列名显示为 `@1/@2/...`（binlog 不存列名），UPDATE 的 WHERE 显示在 SET 之前——这是 `UPDATE_ROWS_EVENT` 的存储格式决定的，审阅时别误读。

### 5.3 实战：恢复到误删前一刻

场景：周一 14:05 有人执行了 `DELETE FROM shop.orders;`（无 WHERE），全量备份是前一天周日 01:00（位点 `binlog.000042:4`）。

```bash
# 1) 恢复全量到新实例（逻辑备份直接 source；物理备份走 4.6 流程）
mysql -uroot -p < full_2026-11-29.sql

# 2) 定位误删事件的精确位置：解码 row 事件人工审阅
mysqlbinlog --base64-output=decode-rows -v \
  --start-datetime="2026-11-30 14:00:00" --stop-datetime="2026-11-30 14:10:00" \
  /var/lib/mysql/binlog.000045 | less
# 找到 ### DELETE FROM `shop`.`orders` 所在事务，记下其起始 position（如 88991122）
# 与事务结束后的 position（如 88991457）

# 3) 重放「全量位点 → 误删事务起点」
mysqlbinlog --start-position=4 --stop-position=88991122 \
  /var/lib/mysql/binlog.000042 /var/lib/mysql/binlog.000043 \
  /var/lib/mysql/binlog.000044 /var/lib/mysql/binlog.000045 | mysql -uroot -p

# 4) 跳过误删事务，继续重放到目标时刻（如 14:30，保留误删之后的正常业务）
mysqlbinlog --start-position=88991457 \
  --stop-datetime="2026-11-30 14:30:00" \
  /var/lib/mysql/binlog.000045 /var/lib/mysql/binlog.000046 | mysql -uroot -p

# 5) 校验行数/业务抽检 → 切流，或仅把 orders 表回灌生产
```

要点：多文件重放时 `--start-position` 只作用于第一个文件、`--stop-position` 只作用于最后一个文件；position 切割比 datetime 精确（同一秒可能既有正常提交又有误删）；若误删后业务已停，第 4 步可省略。GTID 模式下还有更省心的做法，见 5.4。

### 5.4 GTID 模式下的重放

**结论**：GTID 让 PITR 不再依赖手工对位点——**服务器会自动跳过 `gtid_executed` 中已存在的事务**。恢复全量后直接重放全部相关 binlog，重复事务自动幂等跳过。

- 逻辑备份：`--set-gtid-purged=AUTO` 已在 dump 里写入 `SET @@GLOBAL.gtid_purged`，恢复后新实例的 `gtid_executed` 包含备份时刻之前的全部 GTID。
- 物理备份：`xtrabackup_binlog_info` 第三列是备份时刻的 GTID 集合，恢复后据此设置 `gtid_purged`（空实例上 `SET GLOBAL gtid_purged='...'`），或直接以该 GTID 集合为起点配置复制。
- 需要显式排除某段事务时用 `mysqlbinlog --exclude-gtids="uuid:1-1000"`；`--skip-gtids` 不是恢复工具，别用。
- 注意：重放产生的事务若带原 GTID，不会生成新 GTID；若用 `--skip-gtids` 灌入则会分配新 GTID，破坏与源集群的 GTID 对应关系——这正是官方不建议在恢复中使用它的原因。

### 5.5 binlog 保留与清理

**结论**：binlog 保留期必须覆盖「全量备份周期 + 安全余量」，否则 PITR 链条断裂。8.0 默认保留 30 天。

| 参数 / 语句 | 口径 |
| --- | --- |
| `binlog_expire_logs_seconds` | 默认 **2592000（30 天）**，8.0.11 起成为默认保留机制；动态可调 |
| `expire_logs_days` | 8.0 弃用，**8.2.0 移除**（8.4 自然没有）；两者同时非零时以前者为准 |
| `binlog_expire_logs_auto_purge` | 8.0.29 引入，设 OFF 可关闭自动清理（优先于 expire 设置） |
| `PURGE BINARY LOGS BEFORE '...'` / `TO '...'` | 手动清理；备份锁持有期间禁止（8.0.28 起） |
| `SHOW BINARY LOGS` | 查看当前 binlog 清单与大小 |

自动清理发生在启动时与 binlog flush 时，源码锚点：`sql/binlog.cc#MYSQL_BIN_LOG::purge_logs_before_date`（按过期时间计算 purge 边界）、`#MYSQL_BIN_LOG::rotate_and_purge`（切换时触发）、`#MYSQL_BIN_LOG::purge_logs`。

```sql
SET PERSIST binlog_expire_logs_seconds = 604800;   -- 7 天，按全量周期与磁盘容量定
SHOW BINARY LOGS;
PURGE BINARY LOGS BEFORE '2026-11-23 00:00:00';    -- 确认已有更新全量后再清
```

**工程口径**：binlog 本身也是备份的一部分——要随全量一起归档到异地（实时 ship 或随备份周期拷贝），不能只留在生产机磁盘上。机器损毁时，本地 binlog 一起没了，RPO 立刻退化。清理前永远先确认「存在一个比被清 binlog 更新的全量备份」。

---

## 6. 误删恢复实战

### 6.1 先分清场景：DML 可闪回，DDL 不能

| 误操作 | binlog 里有什么 | 首选恢复路径 | 兜底 |
| --- | --- | --- | --- |
| `DELETE` 无 WHERE / 错 WHERE | row 事件含被删行的**完整前像** | binlog2sql / my2sql 闪回生成 INSERT | 全量 + binlog PITR |
| `UPDATE` 错值 | row 事件含修改前后像 | 闪回生成反向 UPDATE | 同上 |
| `INSERT` 脏数据 | row 事件含新行 | 闪回生成 DELETE（注意主键冲突） | 同上 |
| `TRUNCATE TABLE` | **DDL 语句事件，无行数据** | 全量 + binlog 重放到 TRUNCATE 前 | 传输表空间导入（需有 .ibd 副本） |
| `DROP TABLE` / `DROP DATABASE` | DDL 事件，且 **.ibd 文件已被删除** | 全量 + binlog 重放到 DROP 前 | 从备份/硬链接取 .ibd 做表空间导入；页级解析工具（最后手段） |

**结论**：闪回（flashback）的本质是「把 row binlog 里的前像/后像反转成反向 DML」，所以它只对 DML 有效、且强依赖 `binlog_format=ROW` + `binlog_row_image=FULL`。TRUNCATE/DROP 是 DDL，binlog 里只有一条语句、没有行数据，**任何闪回工具都救不了**，只能走备份 + binlog 或物理文件导入。

### 6.2 DML 闪回：binlog2sql 与 my2sql

**机制**：ROW + FULL 镜像下，每个 row 事件携带变更前后所有列的值。DELETE 事件的前像就是被删的行 → 反转成 INSERT；UPDATE 事件把 SET 与 WHERE 的值互换 → 反向 UPDATE；INSERT 的后像 → DELETE。MINIMAL 镜像只记主键与被改列，UPDATE/DELETE 缺少完整前像，**无法生成可靠回滚 SQL**；STATEMENT 格式只有语句文本，更无从反转。

前提与权限（两工具一致）：`binlog_format=ROW`、`binlog_row_image=FULL`；账号需 `SELECT`（读 information_schema 拼列名）、`REPLICATION SLAVE`（BINLOG_DUMP 协议拉 binlog）、`REPLICATION CLIENT`（SHOW MASTER STATUS）。

```bash
# binlog2sql（Python，大众点评开源）：-B 即闪回模式
python binlog2sql.py -h127.0.0.1 -P3306 -uflashback -p'***' \
  -d shop -t orders --start-file='binlog.000045' \
  --start-datetime='2026-11-30 14:00:00' --stop-datetime='2026-11-30 14:10:00' \
  -B > rollback.sql
# 审阅 rollback.sql 后执行；--back-interval 默认每 1000 行插一条 SLEEP(1) 防打爆实例

# my2sql（Go）：-work-type rollback 生成回滚 SQL；-mode file 可离线解析文件
./my2sql -user flashback -password '***' -host 127.0.0.1 -port 3306 \
  -mode repl -work-type rollback -databases shop -tables orders \
  -start-datetime '2026-11-30 14:00:00' -stop-datetime '2026-11-30 14:10:00' \
  -output-dir /tmp/rollback
```

| 维度 | binlog2sql | my2sql |
| --- | --- | --- |
| 实现 | Python | Go |
| 闪回开关 | `-B / --flashback` | `-work-type rollback`（另有 2sql / stats） |
| 解析方式 | 在线（伪装从库拉取），需 MySQL 存活 | `-mode repl` 在线 / `-mode file` 离线解析文件 |
| 性能（README 1.1G binlog 基准） | 回滚 SQL 约 65 分钟 | 约 1 分 40 秒 |
| 附加能力 | — | DML/事务统计、大事务定位、json/blob 等类型覆盖更广 |
| 共同限制 | 只回滚 DML；解析区间内表结构须稳定（期间有 add/drop column 可能异常）；ROW + FULL 必需 | 同左 |

**边界/代价**：闪回 SQL 是「逻辑反向」，不是事务级回滚——误删之后若同一行又被正常业务改过，直接执行回滚会覆盖新值，必须先审阅、按主键核对；大表闪回 SQL 量大，分批执行并控制速率（binlog2sql 的 `--back-interval`、my2sql 的 `-big-trx-row-limit` 默认 500 行拆分）。my2sql README 未声明支持的 MySQL 版本范围，生产使用前应在目标版本实测。

**追问：为什么闪回必须 ROW + FULL？**
期望答案：闪回需要「被删/被改行的完整旧值」来构造反向 SQL。ROW 格式记录行级变更，FULL 镜像记录所有列的前后像；MINIMAL 只记主键和变更列，前像不全；STATEMENT 只记 SQL 文本，无法知道具体影响了哪些行、旧值是什么。8.0 默认 ROW + FULL，且 8.0.34 起 `binlog_format` 被弃用、未来只保留 ROW——闪回的前提在 8.0 是默认满足的，但接手老库要先检查。

### 6.3 DROP / TRUNCATE 恢复：备份 + binlog，或传输表空间

**路线一（标准）**：全量备份恢复到新实例 + binlog 重放到 DDL 前一刻（5.3 流程，把 stop-position 定在 DROP/TRUNCATE 事件起点），再把救回的表导回生产。这是唯一不依赖额外条件的通用路径。

**路线二（有 .ibd 文件时）**：InnoDB 传输表空间（transportable tablespace）导入。适用场景：从物理备份里取出该表的 .ibd、或 DROP 前做过硬链接/文件副本。流程（官方 Importing InnoDB Tables）：

```sql
-- 目标实例：先建一张定义完全相同的接收表
CREATE TABLE shop.orders (...) ENGINE=InnoDB;   -- 用 SHOW CREATE TABLE 的原始定义
ALTER TABLE shop.orders DISCARD TABLESPACE;     -- 丢弃接收表自己的表空间

-- 源实例（或从备份解出的文件）：静止表并导出元数据
FLUSH TABLES shop.orders FOR EXPORT;            -- 生成 orders.cfg；保持该连接不断开
-- 此时拷贝 orders.ibd + orders.cfg 到目标实例对应 schema 目录
UNLOCK TABLES;                                  -- 源端释放锁（.cfg 随之删除）

-- 目标实例：导入
ALTER TABLE shop.orders IMPORT TABLESPACE;      -- 逐页校验、更新 space id 与 LSN
```

**8.0 数据字典带来的挑战**（与 5.7 的本质差异）：

- 8.0 移除了 .frm，表定义集中存放在事务性数据字典中。导入端**必须先有定义完全匹配的表**（列、索引、ROW_FORMAT、DATA DIRECTORY 等），.cfg 文件用于导入时的 schema 校验；5.7 时代「拿 .frm + .ibd 就能凑」的做法不再成立。表定义只能从 `SHOW CREATE TABLE` 记录、备份的 DDL、或逻辑备份中找回——**平时留存 DDL 文本因此成为备份策略的一部分**。
- 含 `ALGORITHM=INSTANT` 增删列的表，**必须带 .cfg 导入**，否则行为未定义；无 .cfg 导入会跳过元数据校验并告警，仅用于元数据不可得的崩溃救援场景。
- 其他硬约束：源与目标实例版本相同（跨实例导入时）、`innodb_page_size` 一致、`innodb_default_row_format` 一致（定义未显式写 ROW_FORMAT 时）；仅支持 file-per-table 表空间；`FLUSH TABLES ... FOR EXPORT` 不支持 FULLTEXT 索引表（导入后需 OPTIMIZE TABLE 重建全文索引）；有外键时 DISCARD 前需 `foreign_key_checks=0`，且导入不校验外键，相关表要在同一逻辑时间点导出；加密表空间还需 .cfp 文件与对应 keyring。

**路线三（最后手段）**：DROP 后 .ibd 已删、又没有任何备份时，可尝试页级解析工具（如 undrop-for-innodb 一类）从磁盘残留页中刮数据。成功率取决于页是否被覆盖，非官方支持路径，只能当死马当活马医——**这恰恰反证了备份与演练的价值**。

### 6.4 预防：让误删难发生、发生了有得救

| 手段 | 机制 | 边界 |
| --- | --- | --- |
| `sql_safe_updates=1` | 拒绝「WHERE 未用键列 **或** 无 LIMIT」的 UPDATE/DELETE（ER_UPDATE_SAFE_MODE，1175）；`mysql --safe-updates` 连接时自动设置 | 优化器没走索引也算「未用键」（隐式类型转换、range 内存超限都会触发拒绝）；8.0.13 起可用 EXPLAIN 看被拒原因；防不了「WHERE 写了但写错」 |
| 权限分离 | 应用账号只给 DML，DROP/ALTER/TRUNCATE 收归迁移账号与发布流程；生产禁止交互式直连 | 需要流程配套，否则会被「临时提权」绕过 |
| 审计 | 审计日志记录谁在何时执行了什么，误删后快速定位事件与责任人 | 审计本身不阻止操作 |
| 延迟从库 | `SOURCE_DELAY=N` 让从库故意落后 N 秒，误删发生后在坏事务到达前 `STOP REPLICA SQL_THREAD`，从延迟库救数据 | 窗口只有 N 秒；延迟库不是备份（见 7.3） |
| 备份 + binlog 归档 | 终极兜底，见第 7 章 | 不演练等于没有 |

```sql
-- 延迟从库（8.0.23 起新语法；旧版 CHANGE MASTER TO MASTER_DELAY）
STOP REPLICA SQL_THREAD;
CHANGE REPLICATION SOURCE TO SOURCE_DELAY = 3600;   -- 落后 1 小时
START REPLICA SQL_THREAD;
-- 误删发生后，赶在坏事务应用前：
STOP REPLICA SQL_THREAD;   -- START/STOP REPLICA 立即生效，不受 delay 影响
```

延迟按事务施加（8.0 全拓扑 8.0+ 时基于 `original_commit_timestamp`/`immediate_commit_timestamp` 计算），`RESET REPLICA` 会把延迟重置为 0。复制与高可用细节见 [复制与高可用](replication-and-high-availability.md)。

---

## 7. 备份策略工程

### 7.1 3-2-1 原则与备份节奏

**3-2-1**：至少 **3** 份数据副本（生产 + 2 份备份）、**2** 种不同介质（如本地磁盘 + 对象存储）、**1** 份异地（跨机房/跨区域，防机房级灾难与勒索软件横向加密）。

一个中大型 InnoDB 实例的参考节奏（按 RPO/RTO 目标调整）：

| 备份类型 | 频率 | 工具 | 保留 | 作用 |
| --- | --- | --- | --- | --- |
| 物理全量 | 每周 | XtraBackup（--compress --encrypt） | 4 周 | 恢复基线，压 RTO |
| 物理增量 | 每日 | XtraBackup --incremental-basedir | 2 周 | 减少全量频率与备份窗口 |
| binlog 归档 | 实时/准实时 ship 到异地 | rsync/xbcloud/对象存储同步 | ≥ 全量周期 + 余量 | PITR，压 RPO |
| 逻辑全量 | 每月或大版本升级前 | mysqldump / MySQL Shell | 长期 | 跨版本迁移、单表归档、异构兜底 |
| DDL 文本 | 随发布留存 | SHOW CREATE TABLE / 迁移脚本 | 长期 | 传输表空间导入时重建表定义（6.3） |

### 7.2 恢复演练：不验证的备份等于没有

**结论**：备份文件存在 ≠ 能恢复。损坏的备份、缺失的 keyring、对不上的版本、过期的 binlog，都要到真正恢复那一刻才暴露——而那一刻通常是最坏的时刻。制度上必须定期（如每季度）做恢复演练：

1. 从备份存储（不是生产机本地）取一份全量 + 增量 + binlog，在隔离实例完整走一遍恢复流程；
2. 校验：表数量、关键表行数/抽样 checksum、业务冒烟查询；
3. 计时：记录实际 RTO，与目标对比；演练 PITR 到指定时间点，验证 binlog 链条完整；
4. 验证密钥可取回（加密备份）、备份工具版本与生产匹配、恢复文档可被非作者执行；
5. 演练结果归档，失败项整改后复验。

面试表达：「我们备份策略的核心不是备份脚本，而是**恢复演练制度**——每季度抽一份备份在隔离环境恢复并计时，RTO 不达标就调整全量频率或换物理备份。」

### 7.3 从库不是备份

**结论**：复制解决的是**可用性**（主库挂了有得切），备份解决的是**可恢复性**（数据没了有得救）。误删 `DELETE`/`DROP TABLE` 会原样复制到从库——主从一起删；逻辑损坏、勒索加密同理。从库唯一能当「半个备份」用的形态是延迟从库（6.4），且窗口只有延迟秒数。

| 故障 | 从库能救吗 | 备份能救吗 |
| --- | --- | --- |
| 主库硬件故障 / 进程崩溃 | 能（切换） | 能（重建） |
| 误删数据 / DROP TABLE | **不能**（同步删除） | 能（PITR / 闪回） |
| 主库磁盘静默损坏 | 可能已复制损坏 | 能（恢复到损坏前） |
| 机房级灾难 | 同城从库一起没 | 异地副本能 |

这也是 3-2-1 里「异地副本」不可省略的原因。复制机制与切换细节见 [复制与高可用](replication-and-high-availability.md) 第 9 章「复制 ≠ 备份」。

### 7.4 备份的加密、压缩与异地

- **压缩**：XtraBackup `--compress`（8.0.34-29 起默认 ZSTD）+ `--compress-threads`；MySQL Shell dump 默认 zstd；mysqldump 管道 `| zstd -T0 > full.sql.zst`。压缩省存储与传输带宽，代价是 CPU 与恢复前多一步解压。
- **加密**：备份文件含全量数据，泄露危害等同拖库。XtraBackup `--encrypt=AES256 --encrypt-key-file`（4.7）；mysqldump 管道 gpg/openssl；对象存储侧再叠 SSE。**密钥与备份必须分开保管、异权限访问**——keyring/密钥丢失，加密备份就是废文件；TDE 表空间的备份还额外依赖 keyring（4.6）。
- **异地**：`xtrabackup --backup --stream=xbstream | xbcloud put --storage=s3 --s3-bucket=... full_$(date +%F)` 直接入对象存储；binlog 用独立通道持续归档。异地副本要防「同步删除/同步加密」：对象存储开版本控制或对象锁（WORM），备份账号与生产账号权限隔离。

### 7.5 选型决策表

| 场景 | 推荐 | 理由 |
| --- | --- | --- |
| 小库（< 几十 GB）、日常兜底 | mysqldump --single-transaction --source-data=2 | 简单、可移植、位点齐全 |
| 大库、RTO 敏感 | XtraBackup 周全量 + 日增量 + binlog 归档 | 物理恢复快，增量压备份窗口 |
| 大库但必须逻辑产物（迁移/异构/上云） | MySQL Shell dump/load 或 mydumper/myloader | 并行 + 分块 + 压缩，恢复远快于 mysqldump |
| 跨大版本升级前 | 逻辑全量（+ 物理全量双保险） | 物理备份不能跨版本恢复 |
| 已购 MySQL Enterprise 订阅 | MEB | 官方支持兜底 |
| 误删高频风险库 | 上述任一 + ROW/FULL + 延迟从库 + sql_safe_updates + 权限分离 | 闪回与预防组合 |

---

## 8. 高频追问集

**Q1：mysqldump --single-transaction 的原理？为什么不锁表？**
期望答案：它把会话设为 RR 并执行 `START TRANSACTION WITH CONSISTENT SNAPSHOT`（源码 `client/mysqldump.cc#start_transaction`），整个 dump 读同一个 ReadView，靠 MVCC 版本链读旧版本而非加锁。只对 InnoDB 等事务引擎成立；与 `--lock-tables` 互斥（自动关）、与 `--lock-all-tables` 互斥（报错）；备份期间 DDL 会破坏一致性；配合 `--source-data` 时开头仍有一次短暂 FTWRL 用于对齐 binlog 位点与快照。

**Q2：XtraBackup 为什么能热备？prepare 在做什么？**
期望答案：备份阶段拷数据文件（必然不一致）+ 后台线程持续追尾拷 redo（防止循环写覆盖）；prepare 阶段用内嵌 InnoDB 做崩溃恢复——前滚已提交 redo、用 undo 回滚未提交事务，把文件修到备份结束时刻的一致状态。纯 InnoDB 实例全程无全局锁，位点取自 `performance_schema.log_status`；有非 InnoDB 表才在末尾加 backup lock（阻塞 DDL 不阻塞 DML）短暂拷贝。8.0.30-23 起可用 `--register-redo-log-consumer` 让服务器不覆盖未拷走的 redo。

**Q3：怎么恢复到任意时间点？**
期望答案：全量备份恢复到新实例（逻辑备份带 `--source-data` 位点 / 物理备份读 `xtrabackup_binlog_info`），用 mysqlbinlog 从该位点重放 binlog 到目标位置/时间：`--start-position` 含边界、`--stop-position` 不含边界，datetime 按本机时区、秒级精度；精确切割用 position。GTID 模式下服务器自动跳过已执行 GTID，可直接重放。前提是 binlog 保留完整且已归档。

**Q4：线上误删怎么恢复？**
期望答案：先分场景。DML（DELETE/UPDATE/INSERT）且 ROW+FULL：binlog2sql `-B` / my2sql `-work-type rollback` 生成反向 SQL，审阅后分批执行；注意误删后该行若被正常业务改过，回滚会覆盖新值。DDL（TRUNCATE/DROP）无法闪回：全量 + binlog 重放到 DDL 前一刻；有 .ibd 副本可走传输表空间导入（8.0 需先建定义完全匹配的表，.cfg 校验，instant 列必须带 .cfg）。同时止血：停写入/停复制应用线程，防止损失扩大。

**Q5：备份策略怎么设计？**
期望答案：从 RPO/RTO 倒推。RPO≈0 → binlog 实时异地归档 + 双 1；RTO 敏感 → 物理全量（周）+ 增量（日）+ 恢复演练计时。3-2-1：3 副本、2 介质、1 异地；备份加密压缩、密钥分离保管；binlog 保留期覆盖全量周期；每季度恢复演练并校验行数与业务冒烟。逻辑备份定期留一份用于跨版本与单表救援，DDL 文本随发布留存。

**Q6：从库能不能当备份？**
期望答案：不能。误删、DROP、逻辑损坏会原样复制到从库，主从一起没；从库解决可用性，备份解决可恢复性。延迟从库（SOURCE_DELAY）只能在延迟窗口内救误操作，且本质仍是复制。机房级灾难需要同地以外的备份副本，这是 3-2-1 的「1 异地」。

**Q7：XtraBackup 增量 prepare 为什么中间步骤必须 --apply-log-only？**
期望答案：增量基于页 LSN。A 时刻未提交的事务可能在 B 时刻前提交，若 prepare A 时回滚了这些事务，B 的增量就失去了应用基础，整条链作废。所以除最后一个增量外都只前滚不回滚；最后一步完整恢复。漏加的后果官方定性为增量备份 unusable。

**Q8：闪回为什么必须 ROW + FULL？MINIMAL 行不行？**
期望答案：闪回靠 row 事件里的完整前像构造反向 SQL。MINIMAL 只记主键与变更列，UPDATE/DELETE 前像不全，无法可靠回滚；STATEMENT 只有语句文本更不行。8.0 默认 ROW+FULL，8.0.34 起 binlog_format 弃用、未来仅 ROW。

**Q9：mysqldump 备份期间有人做 DDL 会怎样？怎么防？**
期望答案：一致性读不与 ALTER/CREATE/DROP/RENAME/TRUNCATE 隔离，dump 可能读错或失败。防范：备份与 DDL 错峰；用会加 backup lock 的工具（XtraBackup、MySQL Shell consistent dump）阻塞 DDL；DDL 走发布流程。MyISAM 表则需 --lock-all-tables 全程读锁。

**Q10：XtraBackup 版本和 MySQL 版本怎么匹配？**
期望答案：同系列内工具版本应 ≥ 服务器版本；服务器更新时默认报错拒绝备份（redo/内部结构可能变化），`--no-server-version-check` 可强制但风险自担；8.0.34 起检查默认禁用、配合 lock-ddl=ON 放宽。跨大版本不行：5.7 用 PXB 2.4，8.4 用 PXB 8.4 系列。升级服务器必须同步升级备份工具并做恢复演练。

---

## 9. 参考资料

官方文档（命令与参数口径出处）：

- MySQL 8.0 Reference Manual：[mysqldump](https://dev.mysql.com/doc/refman/8.0/en/mysqldump.html)、[mysqlpump](https://dev.mysql.com/doc/refman/8.0/en/mysqlpump.html)（8.0.34 弃用声明）、[Database Backup Methods](https://dev.mysql.com/doc/refman/8.0/en/backup-methods.html)、[Establishing a Backup Policy](https://dev.mysql.com/doc/refman/8.0/en/backup-policy.html)（binlog 增量与短暂 FTWRL 口径）、[Point-in-Time Recovery](https://dev.mysql.com/doc/refman/8.0/en/point-in-time-recovery.html)、[mysqlbinlog](https://dev.mysql.com/doc/refman/8.0/en/mysqlbinlog.html)、[LOCK INSTANCE FOR BACKUP](https://dev.mysql.com/doc/refman/8.0/en/lock-instance-for-backup.html)、[Binary Logging Options and Variables](https://dev.mysql.com/doc/refman/8.0/en/replication-options-binary-log.html)（binlog_expire_logs_seconds）、[Delayed Replication](https://dev.mysql.com/doc/refman/8.0/en/replication-delayed.html)、[Importing InnoDB Tables](https://dev.mysql.com/doc/refman/8.0/en/innodb-table-import.html)、[MySQL Enterprise Backup Overview](https://dev.mysql.com/doc/refman/8.0/en/mysql-enterprise-backup.html)
- 版本归属：[MySQL 8.0.34 Release Notes](https://dev.mysql.com/doc/relnotes/mysql/8.0/en/news-8-0-34.html)（mysqlpump 弃用）、[MySQL 8.4.0 Release Notes](https://dev.mysql.com/doc/relnotes/mysql/8.4/en/news-8-4-0.html)（mysqlpump 及辅助工具移除）、[MySQL 8.2.0 Release Notes](https://dev.mysql.com/doc/relnotes/mysql/8.4/en/news-8-2-0.html)（expire_logs_days 移除）、[MySQL 8.0.11 Release Notes](https://dev.mysql.com/doc/relnotes/mysql/8.0/en/news-8-0-11.html)（log_status 与 30 天默认保留）
- MySQL Shell：[Instance/Schema/Table Dump Utility](https://dev.mysql.com/doc/mysql-shell/8.0/en/mysql-shell-utilities-dump-instance-schema.html)、[Dump Loading Utility](https://dev.mysql.com/doc/mysql-shell/8.0/en/mysql-shell-utilities-load-dump.html)（threads/bytesPerChunk/compression/deferTableIndexes 默认值）
- Percona XtraBackup 8.0：[How XtraBackup Works](https://docs.percona.com/percona-xtrabackup/8.0/how-xtrabackup-works.html)、[Prepare an Incremental Backup](https://docs.percona.com/percona-xtrabackup/8.0/prepare-incremental-backup.html)、[Restore a Backup](https://docs.percona.com/percona-xtrabackup/8.0/restore-a-backup.html)、[Version Compatibility and Server Version Checks](https://docs.percona.com/percona-xtrabackup/8.0/server-backup-version-comparison.html)、[Supported Versions](https://docs.percona.com/percona-xtrabackup/8.0/supported-versions.html)、[Encrypt Backups](https://docs.percona.com/percona-xtrabackup/8.0/encrypt-backups.html)、[xtrabackup Option Reference](https://docs.percona.com/percona-xtrabackup/8.0/xtrabackup-option-reference.html)（--compress 算法在 8.0.34-29 的版本分界）
- mydumper：[锁与一致性机制](https://mydumper.github.io/mydumper/docs/html/locks.html)、[mydumper 选项](https://mydumper.github.io/mydumper/docs/html/mydumper_usage.html)、[myloader 选项](https://mydumper.github.io/mydumper/docs/html/myloader_usage.html)
- 闪回工具：[binlog2sql](https://github.com/danfengcao/binlog2sql)（ROW+FULL 前提、-B 闪回、权限）、[my2sql](https://github.com/liuhr/my2sql)（-work-type、性能基准、仅 DML）

源码锚点（mysql/mysql-server 8.0 分支、percona/percona-xtrabackup 8.0 分支，行号随版本漂移，以函数名为准）：

- `client/mysqldump.cc#start_transaction`：SET SESSION TRANSACTION ISOLATION LEVEL REPEATABLE READ + START TRANSACTION /*!40100 WITH CONSISTENT SNAPSHOT */
- `client/mysqldump.cc#do_flush_tables_read_lock` / `#do_show_master_status` / `#do_unlock_tables`：--source-data 的短暂 FTWRL → 读位点 → 放锁链路
- `sql/binlog.cc#MYSQL_BIN_LOG::purge_logs_before_date` / `#MYSQL_BIN_LOG::rotate_and_purge` / `#MYSQL_BIN_LOG::purge_logs`：binlog 过期清理
- `storage/innobase/xtrabackup/src/xtrabackup.cc#xtrabackup_backup_func` / `#xtrabackup_prepare_func`：备份主流程与 prepare（内嵌 InnoDB 崩溃恢复）
- 工具锚点：mysqlbinlog（PITR 重放）、xtrabackup / xbstream / xbcloud / xbcrypt（物理备份链路）、mysqlsh util.dumpInstance / util.loadDump、mydumper / myloader、binlog2sql / my2sql（闪回）

未验证项说明：my2sql README 未声明支持的 MySQL 版本范围（本文不对其版本兼容性下结论）；MEB 的加密/部分备份等能力细节未逐条对照其商业文档，本文仅引用官方 Backup Methods 页确认的热备/温备/增量/压缩口径。

---

## 附：一页速记

**分类与目标**
1. 逻辑备份 = SQL/文本，慢但跨版本跨平台；物理备份 = 数据文件，快但绑定版本平台；恢复速度差距比备份速度更致命。
2. 增量基于上次备份，差异基于上次全量；binlog 是官方逻辑增量。热备靠快照/backup lock，温备靠 FTWRL，冷备靠停机。
3. RPO 看 binlog 归档（≈0 的前提是双 1 + 异地 binlog），RTO 看全量频率与恢复方式；备份集 = 全量 + 增量 + binlog + 密钥。

**mysqldump**
4. --single-transaction = RR + WITH CONSISTENT SNAPSHOT，MVCC 读旧版本不锁表；仅 InnoDB 一致；DDL（ALTER/CREATE/DROP/RENAME/TRUNCATE）破坏一致性。
5. --source-data（8.0.26 起，替代 --master-data）记录 binlog 位点；与 --single-transaction 同用时开头短暂 FTWRL 对齐位点与快照，随后放锁。
6. MyISAM 要 --lock-all-tables；--routines/--events 默认关、8.0 必须显式加；--disable-keys 只对 MyISAM 有效；单线程，大库换并行或物理。

**并行逻辑**
7. mysqlpump：5.7.8 引入，8.0.34 弃用，8.4.0 移除——新项目别选。
8. MySQL Shell dump：threads 默认 4、chunk 默认 64M、zstd 压缩；FTWRL 对齐多线程快照后换 backup lock；loadDump 走 LOAD DATA，deferTableIndexes 默认 fulltext、设 all 延迟二级索引（自增列上的索引除外）。
9. mydumper：FTWRL 对齐快照（PS 可 SNAP_CLONE 免全局锁），--rows 自适应分块；myloader 多线程 + 每 1000 查询一事务。

**XtraBackup**
10. 热备 = 拷文件（不一致）+ 追尾拷 redo + prepare 崩溃恢复（前滚已提交、回滚未提交）；一致性点是备份结束时刻。
11. 纯 InnoDB 无全局锁，位点取自 performance_schema.log_status；非 InnoDB 末尾加 LOCK INSTANCE FOR BACKUP（阻 DDL 不阻 DML）；社区版 --slave-info 仍需 FTWRL。
12. 增量基于页 LSN；prepare 链除最后一步外必须 --apply-log-only，否则增量链作废。
13. 恢复：prepare → 停库 → datadir 清空 → --copy-back → chown mysql:mysql → 启动；版本须同系列且工具 ≥ 服务器；8.0.34-29 起压缩默认 ZSTD。

**PITR 与误删**
14. PITR = 全量 + mysqlbinlog 重放；start-position 含边界、stop-position 不含；datetime 按本机时区、秒级；GTID 自动跳过已执行事务；--skip-gtids 不用于恢复。
15. binlog_expire_logs_seconds 默认 30 天；expire_logs_days 8.2 移除；保留期覆盖全量周期，binlog 要异地归档。
16. DML 闪回：ROW + FULL 必需，binlog2sql -B / my2sql -work-type rollback；TRUNCATE/DROP 无行数据不能闪回，走全量+binlog 或 .ibd 导入（8.0 需定义完全匹配 + .cfg）。
17. 预防：sql_safe_updates、权限分离、审计、延迟从库（SOURCE_DELAY，8.0.23+）。

**策略**
18. 3-2-1：3 副本、2 介质、1 异地；备份加密压缩、密钥分离；从库不是备份（误删会复制）；**不演练的备份等于没有**。

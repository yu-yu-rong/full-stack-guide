# 锁体系与死锁：从全局锁到 next-key lock

> 一句话概括：InnoDB 的行锁锁的不是"行"，而是**索引记录及其前后的间隙**；把锁的层级、类型、兼容规则与加锁规则拆开看，才能解释为什么一条无索引的 UPDATE 会锁住全表、为什么两个 INSERT 会互相死锁、以及线上锁等待到底该从哪张表查起。

预计阅读时间：大约 85 分钟

所属主题：[MySQL 常见面试题总结](summary.md)

版本基线：本文以 MySQL 8.0（InnoDB）为基线，源码锚点采用「源码文件#函数名」格式（如 `lock0lock.cc#lock_rec_lock`），源码取自 mysql/mysql-server 8.0 分支（`storage/innobase/` 与 `sql/`）。8.4 LTS 的 `innodb-locking` 官方文档已核验与 8.0 口径一致；9.x 镜像文档不可得，**未逐项核验**，涉及处单独注明。隔离级别与快照读的基础见 [事务与隔离级别](transaction-and-isolation.md)、[MVCC 与 Read View](mvcc-and-readview.md)，本文只讨论**当前读与锁**。

---

## 0. 阅读路线

| 读者 | 建议阅读 | 关注点 |
| --- | --- | --- |
| 初级 / 刚接触 MySQL 锁 | 1.1 ~ 1.3、2.1、7.1、第 8 章 | 锁分几层、行锁四种类型、`FOR UPDATE` 怎么用 |
| 中级 / 日常开发 | 全部，重点第 3 章、5.2、第 6 章 | 一条 SQL 加多少锁、死锁长什么样、锁等待怎么查 |
| 高级 / 准备面试深挖 | 2.2 ~ 2.5、3.3 ~ 3.5、5.3、第 6 章 | 兼容矩阵的源码依据、semi-consistent read、死锁检测实现与代价 |
| 选型 / 架构 | 1.2、第 4 章、5.5、7.3 | 备份锁选型、自增模式与复制安全、分布式锁取舍 |

目录：

1. 锁层级全景：全局锁、表级锁、行级锁
2. 行锁四类型与兼容矩阵
3. 加锁规则：一条 SQL 到底加多少锁
4. AUTO-INC 锁与自增并发
5. 死锁：成因、检测与破解
6. 锁等待排查工作流
7. 当前读加锁语法与工程应用
8. 高频追问集
9. 参考资料

附：一页速记

---

## 1. 锁层级全景：全局锁、表级锁、行级锁

### 1.1 为什么要分层：粒度换并发

**结论**：锁的粒度越粗，加锁/检测开销越小，但并发越差；粒度越细，并发越好，但管理成本越高。MySQL 把锁分成全局、表级、行级三层，各层解决不同问题，**不是互相替代关系**。

| 层级 | 典型锁 | 作用范围 | 主要用途 |
| --- | --- | --- | --- |
| 全局 | FTWRL 全局读锁、`LOCK INSTANCE FOR BACKUP` | 整个实例 | 备份一致性 |
| 表级 | 表 S/X、MDL、意向锁 IS/IX、AUTO-INC | 整张表 | DDL 与 DML 互斥、行锁与表锁的快速协调、自增分配 |
| 行级 | record / gap / next-key / insert intention | 索引记录与间隙 | 事务并发控制（本文主角） |

InnoDB 的行级锁是"按需升级"的：先拿表级意向锁声明意图，再对扫描到的索引记录逐条加行锁。理解这个顺序，是理解后面所有规则的前提。

### 1.2 全局锁：FTWRL 与 8.0 备份锁

**结论**：全库逻辑备份的经典做法是 `FLUSH TABLES WITH READ LOCK`（FTWRL）把实例置为只读；MySQL 8.0 提供了更细的 `LOCK INSTANCE FOR BACKUP`（backup lock），**允许 DML 继续执行**，只阻止会破坏快照一致性的文件级操作。

**机制**：

- FTWRL 的官方定义是 "Closes all open tables and locks all tables for all databases with a global read lock"。注意它拿的是**全局读锁而不是表锁**，因此行为与 `LOCK TABLES` 不同：`UNLOCK TABLES` 可释放它，但 `START TRANSACTION` **不会**释放它；它也不写入 binlog（避免复制到从库造成问题）。持锁期间全库只能读，写 DML 与 DDL 都被阻塞。
- backup lock（8.0 引入）的官方定义是 "permits DML during an online backup while preventing operations that could result in an inconsistent snapshot"。具体边界：
  - **阻止**：文件的创建/改名/删除，`REPAIR TABLE`、`TRUNCATE TABLE`、`OPTIMIZE TABLE`、账户管理语句，以及"修改不记录在 InnoDB redo log 中的 InnoDB 文件"的操作；
  - **放行**：普通 DML、只影响用户临时表的 DDL、binlog 文件的创建；
  - 需要 `BACKUP_ADMIN` 权限；`UNLOCK INSTANCE` 释放，会话断开也会释放；多个会话可同时持有；
  - 与 FTWRL **相互独立**，可以按任意顺序叠加使用；
  - 8.0.28 起，持有 backup lock 期间禁止 `PURGE BINARY LOGS`。

**边界/代价**：

- FTWRL 期间业务完全停写，对在线服务是不可接受的；InnoDB 表的一致性备份更推荐快照读方案（`mysqldump --single-transaction`、clone plugin、物理备份工具），FTWRL 主要留给 MyISAM 这类非事务引擎或文件系统快照场景（见 [备份与恢复](backup-and-recovery.md)）。
- backup lock 不阻塞 DML，但阻塞 DDL——备份窗口内不能做表结构变更；它也不保证"逻辑一致性快照"本身，一致性仍由备份工具的 redo 追踪机制完成。

**实践/追问**：

> 追问：为什么 8.0 要新增 backup lock，而不是继续用 FTWRL？
> 期望答案：物理备份只需要"文件集合不被破坏"，不需要全库只读。FTWRL 把 DML 也挡掉，代价过大；backup lock 精确地只挡文件级操作（建表、删表、truncate、非 redo 文件修改），DML 照常，备份期间业务不停写。这是"锁的粒度要匹配保护目标"的典型例子。

### 1.3 表级锁：表 S/X、MDL、意向锁、AUTO-INC

**结论**：InnoDB 场景下真正高频的表级锁是 **MDL 与意向锁**；`LOCK TABLES ... READ/WRITE` 是 MySQL 层的显式表锁，日常开发基本不用；AUTO-INC 是自增列专用的特殊表锁（第 4 章专述）。

**① 表 S/X（`LOCK TABLES`）**

官方口径：`READ` 锁允许所有会话读、持有者不能写；`WRITE` 锁只有持有者可读写，其他会话全部阻塞。`LOCK TABLES` **不是事务安全的**，执行前会隐式提交当前事务。对 InnoDB 表，`innodb_table_locks=1`（默认）且 `autocommit=0` 时会同时拿 MySQL 层表锁和 InnoDB 内部表锁，InnoDB 内部锁在下次 commit 时释放，MySQL 层锁要 `UNLOCK TABLES` 才释放。官方明确提醒：不要在 `autocommit=1` 下对 InnoDB 用 `LOCK TABLES`，否则内部锁立即释放，极易死锁。**结论：InnoDB 的并发控制交给行锁，`LOCK TABLES` 留给维护脚本。**

**② MDL（Metadata Lock，元数据锁）**

MDL 是 MySQL 层（不是 InnoDB 层）的锁，保护表结构等元数据：DML 自动加 MDL 读锁，DDL 加 MDL 写锁，**事务结束才释放**（autocommit 下语句结束即释放）。官方文档的关键推论：

- 一个会话里未提交的事务用过的表，其他会话不能对它做 DDL——"a table that is being used by a transaction within one session cannot be used in DDL statements by other sessions until the transaction ends"；
- MDL 队列里**写请求优先于读请求**（`max_write_lock_count` 例外）。于是经典事故链是：长事务持有 MDL 读锁 → DDL 的写锁请求排队 → 后续所有 DML 的读锁请求又排在这个写锁后面 → **整张表的查询全部堵死**；
- 语句执行失败也不提前释放 MDL（失败语句也要写 binlog，锁保护日志一致性）；
- 观察入口是 `performance_schema.metadata_locks`；等待超时由 `lock_wait_timeout` 控制（默认 31536000 秒，见 6.2）。

MDL 与 Online DDL 的配合（`ALGORITHM=INPLACE/INSTANT`、`LOCK=NONE` 到底锁什么）见 [DDL 与 Online Schema Change](ddl-and-online-schema-change.md)，本文不展开。

**③ 意向锁（IS/IX）：为什么需要它**

**结论**：意向锁是表级"声明锁"，作用是让表锁请求**不必逐行扫描**就能判断表内是否已有行锁。

机制：事务要给某行加 S 锁，必须先拿表的 IS 锁；加 X 锁前必须先拿 IX 锁（官方："Before a transaction can acquire an exclusive lock on a row in a table, it must first acquire an IX lock on the table"）。`SELECT ... FOR SHARE` 设 IS，`SELECT ... FOR UPDATE` 设 IX。源码里这是硬断言：`lock0lock.cc#lock_rec_lock` 入口处 `ut_ad(... lock_table_has(thr_get_trx(thr), index->table, LOCK_IS/IX))`。

为什么省扫描：假设没有意向锁，会话 B 要 `LOCK TABLES t WRITE`（表 X 锁），它必须确认表里**任何一行**都没有被别的事务锁住——只能遍历全部行锁，O(N)。有了意向锁，B 只需检查表级锁队列里有没有 IS/IX：有 IX 就说明表内必有行 X 锁，直接等待，O(1)。官方原文："Intention locks do not block anything except full table requests ... The main purpose of intention locks is to show that someone is locking a row, or going to lock a row in the table."

表级兼容矩阵（官方 innodb-locking 页原表）：

| 请求 \ 已持有 | X | IX | S | IS |
| --- | --- | --- | --- | --- |
| **X** | 冲突 | 冲突 | 冲突 | 冲突 |
| **IX** | 冲突 | 兼容 | 冲突 | 兼容 |
| **S** | 冲突 | 冲突 | 兼容 | 兼容 |
| **IS** | 冲突 | 兼容 | 兼容 | 兼容 |

注意 IX 与 IX 兼容、IX 与 IS 兼容：**意向锁之间永不冲突**，冲突只发生在"意向 vs 表级 S/X"之间。行与行的并发由行锁自己协调，表级意向锁不插手。

**实践/追问**：

> 追问：意向锁会阻塞普通的 `SELECT`（快照读）吗？
> 期望答案：不会。快照读不加任何锁（见 [MVCC 与 Read View](mvcc-and-readview.md)）；意向锁只与表级 S/X 请求冲突，而普通 DML 只会再加意向锁，彼此兼容。

### 1.4 行锁锁的是索引记录

**结论**：InnoDB 行锁的实现对象是**索引记录**，不是物理行。两个官方原文必须记住：

1. "Record locks always lock index records, even if a table is defined with no indexes. For such cases, InnoDB creates a hidden clustered index and uses this index for record locking."——没有任何索引的表，InnoDB 用隐藏的聚簇索引（`GEN_CLUST_INDEX`，见 [InnoDB 存储结构](innodb-storage-structure.md)）来加锁。
2. "If you have no indexes suitable for your statement and MySQL must scan the entire table to process the statement, every row of the table becomes locked, which in turn blocks all inserts by other users to the table."——没有合适索引时全表扫描，**每一行都被锁**，进而阻塞所有插入。

这就是"行锁退化为表锁效果"的准确含义：**不是真的升级成了表锁**，而是聚簇索引上全部记录（含 supremum 伪记录）都被加了 next-key 锁，效果等价于锁全表。`UPDATE t SET ... WHERE 无索引列 = x` 是线上事故高发语句，排查时 `data_locks` 里会看到密密麻麻的记录锁。

两个配套机制：

- **二级索引回表加锁**：官方口径，"If a secondary index is used in a search and the index record locks to be set are exclusive, InnoDB also retrieves the corresponding clustered index records and sets locks on them."——走二级索引加 **X** 锁时会回表把聚簇索引记录也锁上；加 **S** 锁则不回表（覆盖索引查询因此可以只锁二级索引）。
- **隐式锁（implicit lock）**：INSERT/UPDATE 修改记录时并不立即创建锁结构，而是把事务 id 写在记录上，相当于一个隐式的 X 锁——源码注释原话："Implicit locks are equivalent to LOCK_X|LOCK_REC_NOT_GAP"（`lock0lock.cc#lock_rec_lock`）。只有当其他事务来竞争这条记录时，才由 `lock0lock.cc#lock_rec_convert_impl_to_expl` 把隐式锁转成显式 `lock_t`。这是"写多读少场景下锁内存开销很低"的原因。

**实践/追问**：

> 追问：为什么"行锁有时变表锁"？怎么避免？
> 期望答案：行锁锁在索引上；WHERE 条件没有可用索引时走聚簇索引全扫描，扫描到的每条记录都加 next-key 锁，等效锁全表。避免方式：给过滤条件建合适索引、用 `EXPLAIN` 确认执行计划、RC 隔离级别下不匹配行会提前放锁（见 3.4）可部分缓解，但根治靠索引。

---

## 2. 行锁四类型与兼容矩阵

### 2.1 四种类型：record、gap、next-key、insert intention

**结论**：RR 下当前读默认加 next-key lock；它由 record lock（锁记录本身）与 gap lock（锁记录前序间隙）组合而成，目的是**防止幻影插入**。四种类型的官方定义：

| 类型 | 锁住什么 | 阻止什么 | 官方定义要点 |
| --- | --- | --- | --- |
| Record Lock | 单条索引记录 | 其他事务对该记录的写/删（及冲突的锁定读） | "a lock on an index record" |
| Gap Lock | 索引记录之间的**开区间**（含首记录之前、末记录之后） | 向该间隙**插入** | "purely inhibitive"，只防插入，不防读/改已有记录 |
| Next-Key Lock | record + 前序 gap，**左开右闭** | 记录本身的冲突操作 + 前序间隙的插入 | "a combination of a record lock ... and a gap lock on the gap before the index record" |
| Insert Intention Lock | 插入位置所在的间隙（特殊 gap 锁） | 无（只是"我要插这里"的声明） | 同一间隙内不同位置的插入互不等待 |

next-key 的区间表示（官方例子：索引含 10、11、13、20，圆括号开区间、方括号闭区间）：

```text
(negative infinity, 10]
(10, 11]
(11, 13]
(13, 20]
(20, positive infinity)   ← 最后一段锁在 supremum 伪记录上
```

supremum 是页内"比任何真实记录都大"的伪记录，不是真实行；锁在 supremum 上的 next-key 实际只起 gap 作用（源码注释："locks on supremum are treated like GAP Locks"，`lock0lock.cc#lock_rec_lock_slow`）。**最后一段间隙被锁，意味着 `WHERE id > 20 FOR UPDATE` 之后别人插不进任何更大的值**——这是范围查询锁住"未来"的关键。

insert intention 的官方例子：索引已有 4 和 7，两个事务分别插 5 和 6，都先在 (4,7) 间隙上声明 insert intention，但**互不阻塞**，因为插入位置不冲突。它只在"目标间隙已被别人的 gap/next-key 锁覆盖"时才等待（见 2.3）。

### 2.2 S/X 兼容矩阵

行锁的 S/X 语义与标准读写锁一致（官方 innodb-locking 页）：

| 请求 \ 已持有 | S（记录） | X（记录） |
| --- | --- | --- |
| **S** | 兼容 | 冲突 |
| **X** | 冲突 | 冲突 |

- S-S 兼容：多个事务可同时 `FOR SHARE` 同一行；
- S-X、X-X 冲突：`FOR UPDATE`/`UPDATE`/`DELETE` 与任何冲突锁互斥；
- 快照读（普通 `SELECT`）不参与这张矩阵——它不加锁。

但这张表**只覆盖 record 部分**。加上 gap 维度后，规则远不止"S/X 互斥"，见下一节。

### 2.3 真正的兼容规则：源码里的五条判定

**结论**：gap 锁彼此兼容、record 锁不等 gap 锁、任何锁不等 insert intention、insert intention 遇 gap 锁要等——这些"反直觉"规则全部写在 `lock0lock.cc#rec_lock_check_conflict`（8.0 分支，约 553 行起）里，逐条对应：

```cpp
// ① 请求的是 gap 锁（非 insert intention）→ 不等待任何锁
if ((lock_is_on_supremum || (type_mode & LOCK_GAP)) &&
    !(type_mode & LOCK_INSERT_INTENTION)) {
  return Conflict::NO_CONFLICT;   // "different users can have conflicting lock types on gaps"
}
// ② 请求的是 record/next-key，已持有的是纯 gap 锁 → 不等待
if (!(type_mode & LOCK_INSERT_INTENTION) && lock_rec_get_gap(lock2)) {
  return Conflict::NO_CONFLICT;
}
// ③ 请求的是 gap，已持有的是 REC_NOT_GAP → 不等待
if ((type_mode & LOCK_GAP) && lock_rec_get_rec_not_gap(lock2)) {
  return Conflict::NO_CONFLICT;
}
// ④ 已持有的是 insert intention → 任何请求都不等待它
if (lock_rec_get_insert_intention(lock2)) {
  return Conflict::NO_CONFLICT;   // "insert intention locks do not disturb each other"
}
// ⑤ 其余情况（含 insert intention 请求遇到 gap/next-key）→ 按 S/X 矩阵判定，冲突则等待
```

整理成"请求方是否要等待已持有方"的矩阵（同一索引记录/间隙上）：

| 请求 \ 已持有 | Record S | Record X | Gap（S/X 同） | Next-Key | Insert Intention |
| --- | --- | --- | --- | --- | --- |
| **Record S** | 不等 | 等 | 不等 | 按 record 部分 S/X | 不等 |
| **Record X** | 等 | 等 | 不等 | 按 record 部分 S/X | 不等 |
| **Gap（非 II）** | 不等 | 不等 | **不等** | 不等 | 不等 |
| **Next-Key** | 按 S/X | 按 S/X | 不等（gap 部分） | 按 S/X（record 部分） | 不等 |
| **Insert Intention** | 不等 | 不等 | **等** | **等**（gap 部分） | 不等 |

（II = Insert Intention。Next-Key 请求会被拆成 record 与 gap 两部分分别判定，见 2.5。）

两条最重要的推论：

1. **gap 锁之间永不冲突**（S gap 与 X gap 可以共存于同一间隙）——所以"两个事务都对不存在的 id=9 加 `FOR UPDATE`"都能成功，各拿一个 gap 锁；随后各自 INSERT 才会互相卡死（5.2 场景二）。
2. **insert intention 只被 gap/next-key 阻塞，且不能越过等待中的 gap/next-key 锁**。源码注释解释了后半条：插入会分裂间隙，若允许插队，等待中的 gap 锁就要被复制到两个新间隙上，违反"一个事务同一时刻最多等一个锁"的约束（`lock0lock.cc#rec_lock_check_conflict` ⑤ 前的长注释）。

### 2.4 为什么 gap 锁彼此兼容

**结论**：gap 锁的唯一职责是阻止插入（"purely inhibitive"），两个事务"都不许别人往这里插"的诉求**互不矛盾**，所以可以共存；真正互斥的"插入动作"由 insert intention 与 gap 锁的冲突来表达。

官方给出的实现层理由更具体："The reason conflicting gap locks are allowed is that if a record is purged from an index, the gap locks held on the record by different transactions must be merged."——记录被 purge 后，原本挂在它身上的多个事务的 gap 锁必须合并到相邻间隙；如果 gap 锁之间互斥，合并就无法进行。兼容是 purge 正确性的前提。

再往深一层：如果 gap 锁互斥，两个事务先后对同一间隙加 gap 锁就要排队，而它们本来只是想"各自防止幻影"，排队毫无收益，只会制造无谓的等待甚至死锁。**gap 兼容 + insert intention 与 gap 冲突**的组合，恰好把"防幻影"的代价压到最小：读读不互斥，读写（插入）才互斥。

> 追问：gap lock 为什么彼此兼容，而 insert intention 之间也兼容？
> 期望答案：gap 锁只表达"禁止插入"的意愿，意愿之间不冲突；insert intention 表达"我要插在某个位置"，同一间隙不同位置的插入物理上不冲突，所以也不互等。唯一真实的冲突是"插入动作 vs 已有间隙封锁"，即 insert intention 等待 gap/next-key。这套设计让防幻读的锁开销最小化。

### 2.5 锁的存储与并发结构（源码视角）

**结论**：行锁不是"一行一个锁对象"，而是**一页内同类型锁复用一个 `lock_t`，用位图标记锁了哪些记录**；next-key 在源码里就是"不带任何标志位"的默认形态。

- 标志位定义（`lock0lock.h`，8.0 分支）：`LOCK_ORDINARY = 0`（next-key）、`LOCK_GAP = 512`、`LOCK_REC_NOT_GAP = 1024`、`LOCK_INSERT_INTENTION = 2048`。也就是说 **next-key 是默认值 0**，record lock 反而要显式带 `LOCK_REC_NOT_GAP` 标志。
- `lock0lock.cc#lock_rec_lock` 是加锁总入口：先走 `lock_rec_lock_fast`（页上无锁、或只有一个本事务的同类型锁时，直接置位图返回）；失败再走 `lock_rec_lock_slow`。
- `lock_rec_lock_slow` 里有个值得记住的优化：请求 next-key 时先检查是否已持有 record 部分（`mode | LOCK_REC_NOT_GAP`），若已有，只需补一个 gap 锁（`lock_reuse_for_next_key_lock`）——因为 gap 锁不与任何锁冲突，必然立即授予。反向不成立：已有 gap 不能省掉 record 部分的冲突检查。
- 等待判定由 `lock0lock.cc#lock_rec_has_to_wait_in_queue` 完成：在记录所在页的锁队列里找第一个冲突锁；`NOWAIT`/`SKIP LOCKED` 在 `lock_rec_lock_slow` 里直接返回 `DB_LOCK_NOWAIT`/`DB_SKIP_LOCKED`，不入队。
- 插入路径单独走 `lock0lock.cc#lock_rec_insert_check_and_lock`：对**后继记录**的 heap_no 请求 `LOCK_X | LOCK_GAP | LOCK_INSERT_INTENTION`，有冲突就入队等待——这正是 `SHOW ENGINE INNODB STATUS` 里 `lock_mode X locks gap before rec insert intention waiting` 的来源。
- 并发结构演进：8.0.21 起 `lock_sys->mutex` 被分片锁取代（64 个全局 rw-lock + 512 个表分片 mutex + 512 个页分片 mutex，官方 "What Is New in MySQL 8.0"），单点锁系统互斥量不再是高并发瓶颈。
- `performance_schema.data_locks` 的 `LOCK_MODE` 字符串由 `lock0lock.cc#lock_get_mode_str` 生成，后缀表就是 `lock_constant_names`：`GAP`、`REC_NOT_GAP`、`INSERT_INTENTION`、`PREDICATE`、`PRDT_PAGE`。读法见 3.6。

**空间索引的例外**：多维数据没有"下一个 key"的概念，next-key 不适用。InnoDB 对 SPATIAL 索引改用**谓词锁（predicate lock）**，锁在查询使用的 MBR（最小外包矩形）上，实现在 `lock0prdt.cc#lock_prdt_lock`、插入检查在 `lock0prdt.cc#lock_prdt_insert_check_and_lock`，冲突判定 `lock_prdt_has_to_wait` 按 MBR 是否相交。普通 B+ 树业务不会遇到，知道"有这么个例外、为什么需要它"即可。

---

## 3. 加锁规则：一条 SQL 到底加多少锁

### 3.1 官方总规则：锁的是"扫描到的"，不是"命中的"

**结论**：当前读（锁定读、UPDATE、DELETE）对**扫描路径上的每一条索引记录**加锁，与 WHERE 最终是否命中无关。官方原文（innodb-locks-set 页）：

> "A locking read, an UPDATE, or a DELETE generally set record locks on every index record that is scanned in the processing of an SQL statement. It does not matter whether there are WHERE conditions in the statement that would exclude the row. InnoDB does not remember the exact WHERE condition, but only knows which index ranges were scanned."

这句话是全部加锁规则的"第一性原理"：**先确定执行计划扫了哪个索引的哪段范围，再对这段范围套锁类型**。优化器选了不同索引，锁就完全不同（索引选择见 [索引与 B+ 树](index-and-bplus-tree.md)、[查询优化与 EXPLAIN](query-optimization-and-explain.md)）。

### 3.2 RR 下的加锁规则表

以下规则针对 **RR + 当前读**（`FOR UPDATE`/`FOR SHARE`/`UPDATE`/`DELETE`）。标注「官方」的条目在 innodb-locking / innodb-locks-set 页有明文；标注「经验」的条目是社区广泛验证的细化总结（丁奇《MySQL 实战 45 讲》第 21 讲的"两原则、两优化、一 bug"口径），与官方总规则一致，但官方文档没有逐字写出，**建议用 3.6 的 `data_locks` 方法在自己的版本上实测**。

| # | 场景 | 加锁结果 | 依据 |
| --- | --- | --- | --- |
| 1 | 唯一索引，等值查询，**命中** | 仅 record lock（`X,REC_NOT_GAP`），无 gap | 官方："For a unique index with a unique search condition, InnoDB locks only the index record found, not the gap before it" |
| 2 | 唯一索引，等值查询，**未命中** | 该值应落入间隙的 gap lock | 经验（官方"其他搜索条件锁扫描范围"的推论） |
| 3 | 非唯一索引，等值查询，**命中** | 命中记录的 next-key + 向右遍历到第一个不等值记录，该记录的 next-key **退化为 gap** | 经验 |
| 4 | 非唯一索引，等值查询，**未命中** | 对应间隙的 gap lock | 经验 |
| 5 | 范围查询（唯一/非唯一） | 扫描范围内逐条 next-key，直到第一个不满足条件的记录（含其 next-key） | 官方："locks the index range scanned, using gap locks or next-key locks" |
| 6 | 无可用索引 | 聚簇索引**全部记录** next-key + supremum，效果锁全表 | 官方："every row of the table becomes locked" |
| 7 | 复合唯一索引，等值只给**部分列** | 仍按范围处理，会加 gap/next-key | 官方："This does not include the case that the search condition includes only some columns of a multiple-column unique index; in that case, gap locking does occur" |
| 8 | 覆盖索引上的 `FOR SHARE` | 只锁二级索引（S next-key/gap），**不回表** | 官方：只有 exclusive 锁才回表锁聚簇记录 |
| 9 | 走二级索引的 `FOR UPDATE`/`UPDATE` | 二级索引加锁 + **回表**对聚簇记录加 X record | 官方 |

规则 5 中"锁到第一个不满足条件的记录、且保留其 next-key（不退化为 gap）"的行为，即丁奇《MySQL 实战 45 讲》所称的**"一 bug"**：按"只锁访问到的对象"与退化优化的逻辑，这条不满足条件的记录本应只留 gap 锁，但范围查询没有享受退化待遇，该行为一直延续到 8.0。

规则 3 的"退化"直觉：非唯一索引上 `c=10` 可能有多条，InnoDB 必须向右确认"没有更多 10"才能停；确认过程中扫到的第一条 `c=15` 不是答案，但它的 next-key 若保留 record 部分会无谓地锁住 15 这行，于是只留 gap 部分——**既挡住 (10,15) 的插入（防幻影），又不锁 15 本身**。

### 3.3 判断练习：先自己答，再对答案

建表与数据（本节与 3.6 共用）：

```sql
CREATE TABLE t (
  id INT PRIMARY KEY,
  c  INT,
  d  INT,
  KEY idx_c (c)
) ENGINE=InnoDB;

INSERT INTO t VALUES (5,5,5),(10,10,10),(15,15,15),(20,20,20);
```

RR 下，判断下列语句各加什么锁（先想执行计划扫了哪段）：

1. `SELECT * FROM t WHERE id = 10 FOR UPDATE;`
2. `SELECT * FROM t WHERE id = 12 FOR UPDATE;`
3. `SELECT * FROM t WHERE c = 10 FOR UPDATE;`
4. `SELECT * FROM t WHERE c = 12 FOR UPDATE;`
5. `SELECT * FROM t WHERE id > 10 AND id < 15 FOR UPDATE;`
6. `SELECT * FROM t WHERE c >= 10 AND c < 15 FOR UPDATE;`
7. `UPDATE t SET d = d + 1 WHERE d = 10;`
8. `SELECT id FROM t WHERE c = 10 FOR SHARE;`

答案：

| # | 加锁结果 | 说明 |
| --- | --- | --- |
| 1 | PRIMARY 上 id=10 的 record lock | 规则 1：唯一等值命中 |
| 2 | PRIMARY 上 (10,15) 的 gap lock | 规则 2：12 不存在，锁住它应插入的间隙 |
| 3 | idx_c 上 (5,10] next-key + (10,15) gap；回表 PRIMARY id=10 record | 规则 3 + 9：向右确认到 c=15 退化 gap |
| 4 | idx_c 上 (10,15) gap | 规则 4 |
| 5 | PRIMARY 上 (10,15] next-key | 规则 5：扫描从 15 开始（第一条 >10），15 不满足 <15 但已被扫到，next-key 保留 |
| 6 | idx_c 上 (5,10] next-key + (10,15] next-key；回表 PRIMARY id=10 record | 非唯一索引的 `>=` 等值部分**不退化**（与唯一索引不同），15 被扫到且其 next-key 保留 |
| 7 | PRIMARY 全部记录 next-key + supremum | 规则 6：d 无索引，全表扫描 |
| 8 | idx_c 上 (5,10] S next-key + (10,15) S gap，**不回表** | 规则 8：`SELECT id` 被 idx_c 覆盖，S 锁不回表 |

第 5、6 题的对比是高频追问点：**同样是"等值 + 范围"，唯一索引的等值部分退化为 record，非唯一索引不退化**。原因回到规则 1 的豁免条件——只有"唯一索引 + 唯一搜索条件"才保证至多一行，才不需要 gap。

### 3.4 RC 下的差异：gap 基本消失，还有 semi-consistent read

**结论**：RC 下搜索与索引扫描**不再使用 gap/next-key**，只加 record lock；两个例外仍可能加 gap——**外键约束检查与唯一键冲突检查**。官方原文："gap locking is disabled for searches and index scans and is used only for foreign-key constraint checking and duplicate-key checking."

源码对应：`trx0trx.h#skip_gap_locks` 对 `READ_UNCOMMITTED` 与 `READ_COMMITTED` 返回 true，`allow_semi_consistent()` 与 `releases_non_matching_rows()` 都直接复用它。

RC 的另外两个行为（都在官方 innodb-locking 页明文）：

1. **不匹配行提前放锁**："Record locks for nonmatching rows are released after MySQL has evaluated the WHERE condition."——RR 下"锁扫描到的所有行"在 RC 下变成"锁命中行"。源码路径：`ha_innodb.cc#ha_innobase::unlock_row` 在 SQL 层判定行不匹配后调用，注释明确"release locks held on non-matching row"，且只释放本次 `row_search_mvcc` **新建**的锁，复用的旧锁不释放。
2. **semi-consistent read（半一致读）**：UPDATE 遇到被其他事务锁住的行时，不立即等待，而是**读取该行最新已提交版本**交给 MySQL 层判断 WHERE；不匹配就直接跳过（不加锁、不等待），匹配才真正进入锁等待。官方："InnoDB does a 'semi-consistent' read, such that it returns the latest committed version to MySQL so that MySQL can determine whether the row matches the WHERE condition of the UPDATE."

semi-consistent 的源码链路（8.0 分支）：

- `row0sel.cc#row_search_mvcc`：`use_semi_consistent = (row_read_type == ROW_READ_TRY_SEMI_CONSISTENT) && !unique_search && index == clust_index && !trx_is_high_priority(trx)`——只对**聚簇索引上的非唯一搜索**启用；
- 加锁时故意传 `SELECT_SKIP_LOCKED`（源码注释："so we don't waste time on creating a WAITING lock, as we won't wait on it anyway"），拿不到锁就返回 `DB_SKIP_LOCKED`；
- 随后 `row0sel.cc#row_sel_build_committed_vers_for_mysql` 沿 undo 版本链构建最新已提交版本（底层走 `trx0rec.cc#trx_undo_prev_version_build`，undo 记录格式见 [redo/undo 与 binlog](redo-undo-and-binlog.md)）；版本不存在（行尚未提交过）则跳过该行；
- 若半一致读判定匹配，SQL 层会重新发起真正的加锁读（`ROW_READ_DID_SEMI_CONSISTENT` 状态复位后重试）。

**边界/代价**：

- RC 没有 gap 锁，**当前读防不了幻影**（RR 的 next-key 正是为此存在）；RC 的快照读是语句级 Read View，同一事务内两次查询结果可能不同（见 [MVCC 与 Read View](mvcc-and-readview.md)）。
- 唯一键冲突检查在 RC 下仍加 gap/next-key（如 `INSERT ... ON DUPLICATE KEY UPDATE` 对唯一键冲突加 X next-key，见 3.5），所以"RC 完全没有间隙锁"是错的。
- semi-consistent read 只服务 UPDATE 的 WHERE 过滤，不改变"匹配行必须等锁"的事实；它减少的是**无关行的锁等待**，热点行冲突照样等。
- 生产上 RC 通常搭配 ROW 格式 binlog：RC 的语句级语义在 STATEMENT 重放下无法保证主从一致（这是历史实践中 RC 与 ROW 绑定的原因，复制细节见 [复制与高可用](replication-and-high-availability.md)）。

> 追问：RC 和 RR 的加锁区别？
> 期望答案：三点——① RR 默认 next-key（record+gap）防幻影，RC 只有 record lock；② RC 对 WHERE 不匹配的行评估后放锁，RR 锁住整个扫描范围；③ RC 的 UPDATE 有 semi-consistent read，被锁行先读已提交版本判断是否值得等。例外：RC 下外键/唯一键检查仍可能加 gap。

### 3.5 INSERT / REPLACE / ODKU / 外键：写语句的加锁清单

官方 innodb-locks-set 页的明文规则，逐条列出（面试常考"INSERT 加什么锁"）：

| 语句 | 加锁 |
| --- | --- |
| `INSERT`（正常） | 先对目标间隙加 **insert intention**，插入成功后对新行加 **X record lock（不是 next-key，无 gap）**——不阻止别人往该行之前的间隙插入 |
| `INSERT` 遇唯一键冲突 | 对冲突的索引记录加 **S 锁**（官方明确：多会话插同一行时这可能造成死锁，见 5.2 场景三） |
| `INSERT ... ON DUPLICATE KEY UPDATE` | 冲突时加 **X 锁**（区别于普通 INSERT 的 S）：主键冲突 → X record；唯一键冲突 → X next-key |
| `REPLACE` | 无冲突按 INSERT；有唯一键冲突 → 对被替换行加 **X next-key** |
| 外键检查（任何引擎隔离级别） | 对被检查的父表记录加 **共享 record 锁**，约束检查失败也加 |

注意普通 INSERT 的 X record 锁"不含 gap"是官方特意强调的（"there is no gap lock"）：**插入本身不需要防幻影，它只需要声明插入意向 + 锁住新行**。防幻影的责任在读侧的 next-key。

### 3.6 动手：用 data_locks 把锁看个清楚

**结论**：8.0 起 `performance_schema.data_locks` 展示**所有**持有与等待的锁（不再像旧 `INNODB_LOCKS` 只显示有冲突的锁），且官方说明它"no memory or CPU overhead"——数据本来就在锁系统里，随时可查。

完整可运行示例（三个会话）：

```sql
-- 准备（任一客户端执行一次）
CREATE DATABASE IF NOT EXISTS lock_demo;
USE lock_demo;
CREATE TABLE t (id INT PRIMARY KEY, c INT, d INT, KEY idx_c(c)) ENGINE=InnoDB;
INSERT INTO t VALUES (5,5,5),(10,10,10),(15,15,15),(20,20,20);

-- 会话 A：非唯一等值命中
BEGIN;
SELECT * FROM t WHERE c = 10 FOR UPDATE;

-- 会话 B：另一连接，会被 A 的回表 X 锁阻塞
BEGIN;
SELECT * FROM t WHERE id = 10 FOR UPDATE;   -- 卡住

-- 会话 C：观察
SELECT ENGINE_TRANSACTION_ID AS trx_id, OBJECT_NAME AS tbl, INDEX_NAME AS idx,
       LOCK_TYPE, LOCK_MODE, LOCK_STATUS, LOCK_DATA
FROM performance_schema.data_locks
ORDER BY ENGINE_TRANSACTION_ID, LOCK_TYPE DESC;
```

预期输出（事务 id 以实际为准）：

```text
trx_id | tbl | idx     | LOCK_TYPE | LOCK_MODE      | LOCK_STATUS | LOCK_DATA
-------+-----+---------+-----------+----------------+-------------+------------------
  A    | t   | NULL    | TABLE     | IX             | GRANTED     | NULL
  A    | t   | idx_c   | RECORD    | X              | GRANTED     | 10, 10        ← next-key (5,10]
  A    | t   | idx_c   | RECORD    | X,GAP          | GRANTED     | 15, 15        ← 退化 gap (10,15)
  A    | t   | PRIMARY | RECORD    | X,REC_NOT_GAP  | GRANTED     | 10            ← 回表 record
  B    | t   | NULL    | TABLE     | IX             | GRANTED     | NULL
  B    | t   | PRIMARY | RECORD    | X,REC_NOT_GAP  | WAITING     | 10            ← 等 A
```

`LOCK_MODE` 读法（后缀来自 `lock0lock.cc#lock_get_mode_str` 的 `lock_constant_names`）：

| LOCK_MODE | 含义 |
| --- | --- |
| `X` / `S`（无后缀） | next-key lock（`LOCK_ORDINARY=0`） |
| `X,REC_NOT_GAP` | 纯 record lock |
| `X,GAP` | 纯 gap lock |
| `X,GAP,INSERT_INTENTION` | 插入意向锁（等待中） |
| `IS` / `IX`（LOCK_TYPE=TABLE） | 表级意向锁 |
| `AUTO_INC`（LOCK_TYPE=TABLE） | 自增表锁 |
| `LOCK_DATA = supremum pseudo-record` | 锁在页尾伪记录上，即最后一段间隙 |

两个细节：二级索引的 `LOCK_DATA` 显示"索引列值, 主键值"（如 `10, 10`）；若记录所在页已被刷盘且不在 buffer pool，`LOCK_DATA` 显示 NULL（官方：InnoDB 不会为了展示锁而去读盘）。

---

## 4. AUTO-INC 锁与自增并发

**结论**：`innodb_autoinc_lock_mode` 控制自增值分配的锁策略，0/1/2 分别是 traditional / consecutive / interleaved；**8.0 默认 2**，前提是 8.0 默认 ROW 格式 binlog。AUTO-INC 表锁（如果用到）持有到**语句结束**而非事务结束。

三种模式对比（官方 innodb-auto-increment-handling 页）：

| 模式 | 名称 | 谁拿 AUTO-INC 表锁 | 锁持有期 | 单语句内连续？ | 复制安全 |
| --- | --- | --- | --- | --- | --- |
| 0 | traditional | 所有 INSERT-like 语句 | 语句结束 | 是 | SBR/ROW 均安全 |
| 1 | consecutive | 仅 bulk insert（`INSERT ... SELECT`、`LOAD DATA` 等）；simple insert 用轻量 mutex | 语句结束（mutex 仅分配期间） | 是 | SBR/ROW 均安全 |
| 2 | interleaved | **都不拿**，全部 mutex | 仅分配期间 | 并发时不保证 | **仅 ROW/MIXED 安全**，SBR 不安全 |

三类语句的官方定义：

- **simple insert**：行数可预先确定（单行/多行 `INSERT`、`REPLACE`，不含子查询）；
- **bulk insert**：行数不可预知（`INSERT ... SELECT`、`REPLACE ... SELECT`、`LOAD DATA`），逐行分配；
- **mixed-mode insert**：部分行显式指定自增值的 simple insert，以及 `INSERT ... ON DUPLICATE KEY UPDATE`。

**机制（源码）**：`ha_innodb.cc#ha_innobase::innobase_lock_autoinc` 的 switch 与官方描述一一对应——

- `AUTOINC_NO_LOCKING`（2）：只拿 `dict_table_autoinc_lock`（autoinc mutex）；
- `AUTOINC_NEW_STYLE_LOCKING`（1）：`INSERT`/`REPLACE` 先拿 mutex，再检查 `ib_table->count_by_mode[LOCK_AUTO_INC]`——若已有别的事务持有 AUTO-INC 表锁（bulk insert 正在跑），释放 mutex 退回旧式表锁路径；
- `AUTOINC_OLD_STYLE_LOCKING`（0）：走 `row_lock_table_autoinc_for_mysql` 拿表级 AUTO-INC 锁。

**边界/代价**：

- **mode 2 + STATEMENT binlog 不安全**：并发 INSERT 的自增值交错分配，语句重放顺序不同结果不同。官方明文："not safe when using statement-based replication or recovery scenarios when SQL statements are replayed from the binary log"。8.0 敢把默认值从 1 改成 2，正是因为默认复制格式同步改成了 ROW（官方 "New Defaults in MySQL 8.0"）。
- **自增值不回退**：任何模式下，事务回滚后已分配的自增值"lost"，不复用，产生空洞；mode 1 的 mixed insert 会多分配（官方例子：4 行只用 2 个值，计数器却前进 4）。**自增 id 只保证趋势递增与唯一，不保证无空洞、不保证单语句连续（mode 2）**。
- mode 2 下 bulk insert 并发时单语句的值可能有间隙；只有 simple insert 且无并发时才无间隙。
- 8.0 的另一个相关改进（非锁模式）：自增计数器每次变化写 redo、checkpoint 时持久化到数据字典，**重启不再用 `SELECT MAX(id)+1` 重新初始化**，`AUTO_INCREMENT=N` 表选项重启后仍有效。

**实践/追问**：

> 追问：为什么 8.0 默认 interleaved 是安全的，5.7 却默认 consecutive？
> 期望答案：锁模式的安全性取决于 binlog 格式。SBR 重放 SQL，要求自增分配顺序确定，必须 0/1；ROW 记录每行的最终值，与分配顺序无关，2 也安全。8.0 默认 binlog_format=ROW，所以默认 2 换取最高插入并发；仍在用 SBR 的系统必须显式设回 0/1 且主从一致。

---

## 5. 死锁：成因、检测与破解

### 5.1 四个必要条件

死锁的四个必要条件（操作系统教材口径，InnoDB 完全适用）：

| 条件 | InnoDB 语境 |
| --- | --- |
| 互斥 | X 锁与任何锁冲突（gap 锁例外，见第 2 章） |
| 持有并等待 | 事务持有已获得的锁，同时等待新锁；锁到事务结束才释放 |
| 不可剥夺 | InnoDB 不会主动抢走别的事务的锁（只能回滚整个事务来释放） |
| 循环等待 | wait-for 图出现环 |

InnoDB 的破解方式是**打破循环等待**：检测回环，选一个事务整体回滚（victim）。注意死锁回滚的是**整个事务**（错误 1213），而锁等待超时默认只回滚**当前语句**（错误 1205，见 6.2）——应用层重试策略必须区分这两种错误。

### 5.2 三个经典场景（可复现）

**场景一：两事务反序 UPDATE（最基础）**

```sql
CREATE TABLE account (id INT PRIMARY KEY, balance INT) ENGINE=InnoDB;
INSERT INTO account VALUES (1,100),(2,100);

-- 会话 A                          -- 会话 B
BEGIN;                             BEGIN;
UPDATE account SET balance=balance-10 WHERE id=1;
                                   UPDATE account SET balance=balance-10 WHERE id=2;
UPDATE account SET balance=balance+10 WHERE id=2;  -- 等 B
                                   UPDATE account SET balance=balance+10 WHERE id=1;  -- 等 A → 死锁
```

```mermaid
flowchart LR
  A["事务 A<br/>持有 id=1 的 X 锁"] -- "请求 id=2：等待 B" --> B["事务 B<br/>持有 id=2 的 X 锁"]
  B -- "请求 id=1：等待 A" --> A
```

唯一索引等值命中只加 record lock，两个事务各持一行、互求对方行，环成立。**解法：所有事务按固定顺序（如 id 升序）加锁**，环就无法形成。

**场景二：gap lock + insert intention（RR 特有，最隐蔽）**

```sql
-- t 只有 id=5 和 id=10（用 3.3 的表删掉 15、20 即可）
-- 会话 A                          -- 会话 B
BEGIN;                             BEGIN;
SELECT * FROM t WHERE id=9 FOR UPDATE;   -- 9 不存在 → gap (5,10)
                                   SELECT * FROM t WHERE id=9 FOR UPDATE;   -- gap 兼容，也成功！
INSERT INTO t VALUES (9,9,9);      -- insert intention 等 B 的 gap
                                   INSERT INTO t VALUES (9,9,9);   -- 等 A 的 gap → 死锁
```

```mermaid
flowchart LR
  A["事务 A<br/>持有 (5,10) gap 锁"] -- "INSERT id=9：insert intention<br/>等待 B 的 gap 锁" --> B["事务 B<br/>持有 (5,10) gap 锁"]
  B -- "INSERT id=9：insert intention<br/>等待 A 的 gap 锁" --> A
```

关键在 2.3 的规则①：**gap 锁彼此兼容**，所以两个"查不存在行"的当前读都能拿到 gap 锁；而 insert intention 必须等所有覆盖该间隙的 gap 锁释放——两个事务互相等对方，环成立。这个场景解释了"两个事务先查后插（check-then-insert）同一不存在的键"为什么在 RR 下高频死锁。**解法：改用 RC（无 gap）、或直接 INSERT 捕获唯一键冲突、或用 `INSERT ... ON DUPLICATE KEY UPDATE` 收敛为单语句。**

**场景三：唯一键冲突 + S 锁升级（三个会话）**

官方 innodb-locks-set 明文：普通 INSERT 遇唯一键冲突会对冲突记录加 **S 锁**，"This use of a shared lock can result in deadlock should there be multiple sessions trying to insert the same row if another session already has an exclusive lock."

```sql
CREATE TABLE u (id INT PRIMARY KEY, uk INT UNIQUE) ENGINE=InnoDB;

-- 会话 A：插入成功但未提交
BEGIN; INSERT INTO u VALUES (1, 100);
-- 会话 B：唯一键冲突 → 请求 uk=100 的 S 锁，等 A 的 X
BEGIN; INSERT INTO u VALUES (2, 100);   -- 等待
-- 会话 C：同样冲突 → 也请求 S 锁，等 A
BEGIN; INSERT INTO u VALUES (3, 100);   -- 等待
-- 会话 A：ROLLBACK;
-- A 回滚后 B、C 同时获得 S 锁（S-S 兼容）；
-- 两者继续插入都需要 X 锁 → B 等 C 的 S，C 等 B 的 S → 死锁
```

```mermaid
flowchart LR
  B["事务 B<br/>持有 uk=100 的 S 锁"] -- "插入需要 X：等待 C 的 S" --> C["事务 C<br/>持有 uk=100 的 S 锁"]
  C -- "插入需要 X：等待 B 的 S" --> B
```

**解法：业务上避免并发插同一唯一键（队列化/幂等键前置生成）；或用 ODKU（冲突直接拿 X，不走 S 升级路径）。**

### 5.3 检测机制：wait-for 图、victim 选择与代价

**结论**：`innodb_deadlock_detect=ON`（默认）时，InnoDB 维护事务间的 wait-for 图，发现环就回滚一个"小事务"破环；高并发热点行场景下检测本身可能成为瓶颈，可关闭检测、改用 `innodb_lock_wait_timeout` 兜底。

**机制（8.0 源码，注意实现已重构）**：

- 8.0 分支的死锁检测不在加锁路径里同步做，而是由后台线程 `lock0wait.cc#lock_wait_timeout_thread` 周期性执行 `lock_wait_update_schedule_and_check_for_deadlocks`：快照所有等待事务 → `lock_wait_build_wait_for_graph` 建图（每个事务至多一条出边，因为一个事务同一时刻只等一个锁）→ `lock_wait_find_and_handle_deadlocks` 用 **DFS 染色法**找环（同色回访即候选环，再校验事务仍停留在原等待槽位，排除 ABA 假阳性）。
- victim 选择：`lock0wait.cc#lock_wait_choose_victim` 用 `trx_weight_ge` 比较事务权重，选"较小"的回滚。官方口径是 "tries to pick small transactions to roll back, where the size of a transaction is determined by the number of rows inserted, updated, or deleted"；源码注释补充权重与持有锁数量相关。高优先级事务（如 Group Replication 冲突处理）另有仲裁。
- 文档口径的保护阈值：wait-for 链超过 **200 个事务**、或检查超过 **1,000,000 个锁**时，报 `TOO DEEP OR LONG SEARCH IN THE LOCK TABLE WAITS-FOR GRAPH`，直接回滚发起检查的事务（把它"当作死锁处理"）。这是官方 deadlock-detection 页的明文；新实现是否保留同一阈值未逐行核验，以官方文档口径为准。
- 检测的触发：新等待边建立时 `lock_wait_request_check_for_cycles` 只是置位事件（`lock_set_timeout_event`），由后台线程统一分析——**不是每个等待者同步跑一遍 DFS**。

**边界/代价（面试分水岭）**：

- 官方明文："On high concurrency systems, deadlock detection can cause a slowdown when numerous threads wait for the same lock. At times, it may be more efficient to disable deadlock detection and rely on the innodb_lock_wait_timeout setting."
- 代价的量级分析（社区口径，如《MySQL 实战 45 讲》）：经典实现里每个新等待者都要沿 wait-for 图检测一次，n 个事务等同一热点行时总开销约 **O(n²)**；1000 并发等一行就是百万级遍历，CPU 打满但吞吐上不去。8.0.20+ 的后台批量检测（配合 CATS 权重重算）缓解了重复遍历，但快照与全局 latch 开销仍在。**官方文档只承诺"会拖慢"，O(n²) 是分析口径而非官方原文**，面试表述时注意区分。
- 关闭检测（`SET GLOBAL innodb_deadlock_detect=OFF`）后，死锁不会立即破环，只能等 `innodb_lock_wait_timeout`（默认 50s）超时回滚——期间等待链持续占用资源。**只应在"热点行高并发 + 业务能快速失败重试"的场景关闭**（如秒杀扣减同一行），并把超时调小（如 1~5s）；普通 OLTP 不要关。
- 检测范围限制：`innodb_table_locks=1` 且 `autocommit=0` 时 InnoDB 才感知 MySQL 层表锁；涉及其他引擎或 `LOCK TABLES` 的死锁检测不到，只能靠超时。
- 顺带一个 8.0 演进：**锁授予顺序不是严格 FIFO**。CATS（Contention-Aware Transaction Scheduling）8.0.3 引入、8.0.20 移除 FIFO 兜底，按"阻塞了多少其他事务"计算 `schedule_weight` 优先授予（`INNODB_TRX.TRX_SCHEDULE_WEIGHT` 可查，源码 `lock0wait.cc#lock_wait_compute_and_publish_weights_except_cycles`）。这影响死锁之外的锁等待公平性。

### 5.4 读 LATEST DETECTED DEADLOCK

`SHOW ENGINE INNODB STATUS` 的 `LATEST DETECTED DEADLOCK` 段保留**最近一次**死锁的完整现场（官方 innodb-standard-monitor 页）。示意片段（格式与官方 innodb-locking 页的 insert intention 示例一致）：

```text
------------------------
LATEST DETECTED DEADLOCK
------------------------
*** (1) TRANSACTION:
TRANSACTION 8731, ACTIVE 7 sec inserting
mysql tables in use 1, locked 1
LOCK WAIT 3 lock struct(s), heap size 1128, 2 row lock(s)
MySQL thread id 12, OS thread handle 0x..., query id 99 localhost root update
INSERT INTO t VALUES (9,9,9)
*** (1) HOLDS THE LOCK(S):
RECORD LOCKS space id 58 page no 4 n bits 72 index PRIMARY of table `lock_demo`.`t`
trx id 8731 lock_mode X locks gap before rec
*** (1) WAITING FOR THIS LOCK TO BE GRANTED:
RECORD LOCKS space id 58 page no 4 n bits 72 index PRIMARY of table `lock_demo`.`t`
trx id 8731 lock_mode X locks gap before rec insert intention waiting
*** (2) TRANSACTION:
...（对称的另一半）
*** WE ROLL BACK TRANSACTION (2)
```

读法四步：① 两个事务各自在跑什么 SQL；② HOLDS 段各持有什么锁（`locks gap before rec` = gap 锁，`locks rec but not gap` = record 锁，`insert intention waiting` = 插入意向等待）；③ WAITING 段各在等什么锁，对照第 2 章矩阵找出冲突对；④ `WE ROLL BACK TRANSACTION (n)` 指出 victim。要把**每次**死锁都记进 error log（而不只是最近一次），开 `innodb_print_all_deadlocks=ON`。

### 5.5 预防与工程实践

| 手段 | 说明 |
| --- | --- |
| 固定加锁顺序 | 多行/多表操作按统一顺序（如主键升序）访问，打破循环等待 |
| 短事务 | 锁持有时间 = 事务时长；把非 DB 操作（RPC、计算）移出事务 |
| 合适索引 | 避免全表扫描加锁（1.4），缩小锁范围 |
| 降级 RC | 消除大部分 gap 锁（场景二直接消失），代价是放弃当前读防幻影 |
| 单语句化 | check-then-insert 改 `INSERT ... ON DUPLICATE KEY UPDATE` / 唯一键 + 捕获冲突 |
| NOWAIT / SKIP LOCKED | 快速失败或跳过，避免长等待链（第 7 章） |
| 重试 | 1213 回滚整个事务 → **整个事务重试**；1205 默认只回滚语句 → 可语句重试或整体重试 |
| 热点治理 | 库存扣减类热点行：排队合并、分段库存、或关检测 + 小超时（5.3） |

> 追问：死锁怎么排查？
> 期望答案：先 `SHOW ENGINE INNODB STATUS` 看 LATEST DETECTED DEADLOCK（或 error log + innodb_print_all_deadlocks），按"HOLDS/WAITING/ROLL BACK"四步还原冲突对；再用 `performance_schema.data_locks`/`data_lock_waits` 看当前等待图；定位到 SQL 后按加锁规则（第 3 章）分析为什么锁了这些记录，最后用固定顺序/短事务/索引/RC 等手段消除。死锁是正常并发现象，应用必须有 1213 重试。

---

## 6. 锁等待排查工作流

### 6.1 行锁等待：从 data_lock_waits 到 KILL

**结论**：8.0 的标准排查链路是 `data_lock_waits`（谁等谁）→ `data_locks`（等什么锁）→ `INNODB_TRX`（事务与线程）→ 评估后 `KILL` 阻塞方或继续等待。旧表 `information_schema.innodb_locks` / `innodb_lock_waits` 已在 **8.0.1 移除**，由 `performance_schema.data_locks` / `data_lock_waits` 替代（官方明文）。

官方给出的阻塞关系查询（innodb-information-schema-examples 页原样）：

```sql
SELECT
  r.trx_id             AS waiting_trx_id,
  r.trx_mysql_thread_id AS waiting_thread,
  r.trx_query          AS waiting_query,
  b.trx_id             AS blocking_trx_id,
  b.trx_mysql_thread_id AS blocking_thread,
  b.trx_query          AS blocking_query
FROM performance_schema.data_lock_waits w
JOIN information_schema.innodb_trx b
  ON b.trx_id = w.blocking_engine_transaction_id
JOIN information_schema.innodb_trx r
  ON r.trx_id = w.requesting_engine_transaction_id;
```

或直接用 sys 视图：`SELECT waiting_pid, waiting_query, blocking_pid, blocking_query FROM sys.innodb_lock_waits;`

三个实战要点：

1. **blocking_query 可能是 NULL**：阻塞方事务还开着，但当前连接已 idle（比如执行完 UPDATE 后在应用里干别的）。官方给出的追法：`blocking_pid` → `performance_schema.threads`（`PROCESSLIST_ID` 换 `THREAD_ID`）→ `events_statements_current` / `events_statements_history` 看它最后执行过的语句。
2. 需要锁的细节（哪个索引、gap 还是 record）时，把 `data_lock_waits` 的 `REQUESTING_ENGINE_LOCK_ID` / `BLOCKING_ENGINE_LOCK_ID` 分别 join `data_locks.ENGINE_LOCK_ID`（注意同时匹配 `ENGINE`）。
3. `KILL <blocking_thread>` 会回滚阻塞方事务、释放其全部锁；**先评估业务影响**（大事务回滚本身可能很慢），能等则等，`INNODB_TRX.TRX_WAIT_STARTED` 可看已等多久。

### 6.2 两个超时：lock_wait_timeout vs innodb_lock_wait_timeout

**结论**：这是两套完全独立的超时，管不同的锁，默认值差 6 个数量级，面试与排障都常混：

| 变量 | 管什么 | 默认值 | 超时行为 | 依据 |
| --- | --- | --- | --- | --- |
| `lock_wait_timeout` | **MDL**、`LOCK TABLES`、FTWRL、`LOCK INSTANCE FOR BACKUP` 等 MySQL 层锁 | **31536000 秒（1 年）** | 报 `ER_LOCK_WAIT_TIMEOUT` | 源码 `sql/sys_vars.cc` `Sys_lock_wait_timeout`：`DEFAULT(LONG_TIMEOUT)`；`sql/sql_const.h`：`LONG_TIMEOUT = 3600*24*365` |
| `innodb_lock_wait_timeout` | **InnoDB 行锁** | **50 秒** | 报 1205，默认只回滚**当前语句** | 源码 `ha_innodb.cc` THDVAR 定义默认 50；官方 innodb-parameters 页 |

- MDL 默认等 1 年意味着：**DDL 被长事务堵住时不会自己超时退出**，还会连带堵死后续 DML（1.3 的队列效应）。线上做 DDL 前通常显式 `SET SESSION lock_wait_timeout = 5`（或更小），拿不到 MDL 就快速失败，避免雪崩。
- 行锁超时默认只回滚语句，事务里之前的修改还在；要整事务回滚需启动时设 `innodb_rollback_on_timeout=ON`（官方 innodb-error-handling 页）。**死锁（1213）则总是回滚整个事务**，不受这个开关影响。
- `innodb_deadlock_detect=ON` 时死锁被立即检测回滚，轮不到行锁超时；关掉检测后超时才是死锁的兜底（5.3）。

### 6.3 MDL 等待与整体工作流

MDL 等待查 `performance_schema.metadata_locks`（若为空，检查 `setup_instruments` 里 MDL instrument `wait/lock/metadata/sql/mdl` 是否启用）：`LOCK_STATUS=PENDING` 的是等待方，`GRANTED` 且 `LOCK_TYPE=EXCLUSIVE` 之外的持有者就是阻塞源，再经 `threads` 表映射到连接。典型处置：找到未提交的长事务（`INNODB_TRX` 里 `TRX_STARTED` 很早、`TRX_STATE=RUNNING` 但 `TRX_QUERY` 为 NULL 的"idle in transaction"），推动提交或 KILL。

```mermaid
flowchart TD
  A["现象：语句卡住 / 1205 / 1213 / DDL 不动"] --> B{"等的是行锁还是 MDL？"}
  B -- "data_lock_waits 有记录" --> C["join INNODB_TRX 找阻塞事务与线程"]
  C --> D{"阻塞方可否快速结束？"}
  D -- 能 --> E["等待其提交/回滚"]
  D -- 不能 --> F["评估后 KILL blocking_thread"]
  B -- "metadata_locks 有 PENDING" --> G["找持有 MDL 的长事务 / 未提交 DDL"]
  G --> H["推动提交或 KILL；DDL 会话设小 lock_wait_timeout"]
  A -- "1213 死锁" --> I["SHOW ENGINE INNODB STATUS 还原现场<br/>按第 5 章消除成因 + 事务重试"]
```

更完整的性能排障上下文（锁等待只是其中一类）见 [性能排障](performance-troubleshooting.md)。

---

## 7. 当前读加锁语法与工程应用

### 7.1 语法全景：FOR UPDATE / FOR SHARE / NOWAIT / SKIP LOCKED

**结论**：8.0 的锁定读语法为 `FOR {UPDATE | SHARE} [OF tbl_name ...] [NOWAIT | SKIP LOCKED]`；`FOR SHARE` 是 `LOCK IN SHARE MODE` 的替代写法（后者保留兼容，但**不支持**新选项）；`NOWAIT`/`SKIP LOCKED` 为 8.0 新增。

| 语法 | 加锁 | 遇到冲突锁时 | 备注 |
| --- | --- | --- | --- |
| `SELECT ... FOR UPDATE` | 扫描记录 X（RR 下 next-key） | 等待 | 与 searched UPDATE 加锁一致 |
| `SELECT ... FOR SHARE` | 扫描记录 S（RR 下 next-key） | 等待 | 8.0.22 起只需 SELECT 权限 |
| `SELECT ... LOCK IN SHARE MODE` | 同 FOR SHARE | 等待 | 旧写法，官方称"replacement"关系，未标 deprecated |
| `... FOR UPDATE NOWAIT` | 同上 | **立即报错** `ERROR 3572 (HY000): Do not wait for lock.` | 8.0 新增 |
| `... FOR UPDATE SKIP LOCKED` | 同上 | **跳过被锁行**，返回其余行 | 8.0 新增；结果是不一致视图 |
| `... FOR SHARE OF t1 FOR UPDATE OF t2` | 按表分别指定 S/X | — | 多表 join 精确控制 |

官方边界（select 页与 innodb-locking-reads 页）：

- 锁定读**必须在事务中**（autocommit 关闭或 `START TRANSACTION`），锁到 commit/rollback 才释放；autocommit=1 下单条锁定读语句结束即放锁，等于白锁。
- 外层语句的锁定子句**不会锁子查询里的表**，子查询要自己带锁定子句。
- `NOWAIT`/`SKIP LOCKED` 只作用于行锁；两者对 **STATEMENT 复制不安全**（跳过/失败行为不可重放）。
- `SKIP LOCKED` 官方定位："not suitable for general transactional work ... may be used to avoid lock contention when multiple sessions access the same queue-like table."——**只适合队列表**。

### 7.2 队列消费：SKIP LOCKED 的正确用法

多个 worker 并发消费任务表，互不阻塞、不重复消费：

```sql
CREATE TABLE task (
  id BIGINT PRIMARY KEY AUTO_INCREMENT,
  status TINYINT NOT NULL DEFAULT 0,   -- 0 待处理
  payload VARCHAR(255),
  KEY idx_status (status)
) ENGINE=InnoDB;

-- 每个 worker 循环执行（必须在事务里）：
BEGIN;
SELECT id, payload FROM task
 WHERE status = 0
 ORDER BY id
 LIMIT 1
 FOR UPDATE SKIP LOCKED;      -- 已被别的 worker 锁住的行直接跳过
-- 应用拿到 id 后：
UPDATE task SET status = 1 WHERE id = ?;
COMMIT;
```

对比三种写法：普通 `FOR UPDATE` 会让 worker 串行排队（热点行锁等待）；`NOWAIT` 让竞争者立即失败（适合"抢不到就放弃"的抢占场景）；`SKIP LOCKED` 让每个 worker 各取各的行，吞吐最高。注意 `ORDER BY id LIMIT 1` 在 RR 下仍会沿 idx_status 扫描加锁，SKIP LOCKED 只是跳过冲突行——**它不改变加锁规则，只改变冲突时的行为**。

### 7.3 基于 MySQL 的分布式锁

用 MySQL 做分布式锁的三条路线与边界（完整选型对比见 [分布式锁：Redis、ZooKeeper 与 etcd](../distributed-systems/distributed-locks.md)）：

| 路线 | 机制 | 主要边界 |
| --- | --- | --- |
| `GET_LOCK(name, timeout)` | MySQL 层用户锁（纳入 MDL 管理），会话级 | 连接断开即释放；无自动续期；单实例单点；同名锁全局互斥 |
| 唯一键 INSERT | 插入成功=拿锁，删除=释放 | 无超时自动释放（需兜底清理）；冲突方要轮询或捕获 1062 |
| `SELECT ... FOR UPDATE` 行锁 | 事务内锁住"锁记录"行 | 锁生命周期=事务，长事务=长持锁；连接断开事务回滚锁释放；同样单点 |

共同短板：依赖单个 MySQL 实例的可用性（主从切换瞬间锁状态可能丢失，见 [复制与高可用](replication-and-high-availability.md)）；性能受限于 DB 连接与行锁吞吐；没有 Redis SETNX 的轻量、也没有 etcd lease 的自动续期。**低频、强一致诉求、已有 MySQL 依赖的场景可以用；高频热点锁不建议。**

> 追问：MySQL 分布式锁和 Redis 分布式锁怎么选？
> 期望答案：看频率与一致性诉求。MySQL 方案胜在"与业务数据同库、事务内天然一致"，败在吞吐与单点；Redis 胜在性能，但要处理过期续期与主从切换丢锁（Redlock 争议）。低频资源互斥（如定时任务防重）用 MySQL/GET_LOCK 足够；高频抢锁用 Redis 或 etcd，并接受其一致性边界。

---

## 8. 高频追问集

**Q1：MySQL 有哪些锁？**
按层级答：全局（FTWRL 全局读锁、8.0 backup lock）；表级（表 S/X、MDL、意向锁 IS/IX、AUTO-INC）；行级（record、gap、next-key、insert intention，空间索引另有 predicate lock）。再补一句：InnoDB 行锁锁在索引上，快照读不加锁。

**Q2：next-key lock 的加锁规则？给 SQL 判断。**
先给总规则（锁扫描到的索引范围，不是 WHERE 命中行），再给 3.2 的规则表，最后用 3.3 的第 3、6 题展示"非唯一等值命中向右退化 gap""非唯一范围等值部分不退化"。强调规则细化部分建议用 `data_locks` 实测。

**Q3：为什么需要间隙锁？**
RR 下当前读要防幻影：只锁存在的记录挡不住"范围内插入新行"。gap 锁把记录之间的开区间也封住，next-key = record + 前序 gap，范围查询因此锁住"现在 + 未来"。代价是并发插入受限与死锁概率上升，所以 RC 干脆不用（除 FK/唯一键检查）。

**Q4：gap lock 为什么彼此兼容？**
gap 锁 purely inhibitive，只表达"禁止插入"，意愿之间不冲突；官方实现层理由是 purge 删除记录后需要合并不同事务的 gap 锁，互斥则无法合并。真实冲突由 insert intention vs gap 表达。源码 `lock0lock.cc#rec_lock_check_conflict` 第一条规则。

**Q5：死锁怎么排查？**
`SHOW ENGINE INNODB STATUS` 的 LATEST DETECTED DEADLOCK（HOLDS/WAITING/WE ROLL BACK 四步读法）→ 必要时 `innodb_print_all_deadlocks` 收全量 → `data_locks`/`data_lock_waits` 看当前等待 → 按加锁规则定位 SQL 成因 → 固定顺序/短事务/索引/RC/单语句化消除；应用对 1213 做整事务重试。

**Q6：RC 和 RR 加锁区别？**
RR 默认 next-key 防幻影；RC 只有 record lock（FK/唯一键检查例外仍可能 gap），WHERE 不匹配行评估后放锁，UPDATE 有 semi-consistent read（读最新已提交版本判断是否值得等锁）。源码开关 `trx0trx.h#skip_gap_locks`。

**Q7：为什么行锁有时变表锁？**
行锁锁索引记录；无可用索引时走聚簇索引全扫描，每条记录都加 next-key（含 supremum），效果等于锁全表并阻塞所有插入。不是真表锁。根治靠索引；RC 的提前放锁可缓解。

**Q8：意向锁有什么用？**
让表锁请求 O(1) 判断表内是否有行锁，避免逐行扫描。IS/IX 之间永不冲突，只与表级 S/X 冲突。`FOR SHARE` 先拿 IS、`FOR UPDATE` 先拿 IX，源码 `lock_rec_lock` 入口断言。

**Q9：innodb_deadlock_detect 什么时候该关？**
热点行高并发（大量事务等同一行）时，检测开销（社区分析 O(n²) 量级）可能超过收益；关闭后靠调小的 `innodb_lock_wait_timeout` 兜底，业务快速失败重试。普通 OLTP 保持默认 ON。8.0.20+ 检测已改为后台批量分析，关闭前先压测确认瓶颈真在检测。

**Q10：lock_wait_timeout 和 innodb_lock_wait_timeout 区别？**
前者管 MDL/表锁/备份锁，默认 31536000s（1 年）；后者管 InnoDB 行锁，默认 50s，超时默认只回滚当前语句（`innodb_rollback_on_timeout=ON` 才回滚整事务）。DDL 前设小前者防 MDL 雪崩；死锁 1213 总是回滚整事务，与两者无关。

---

## 9. 参考资料

官方文档（MySQL 8.0 Reference Manual，dev.mysql.com 与 docs.oracle.com 镜像内容一致）：

- InnoDB Locking（锁类型定义、兼容矩阵、next-key 区间、gap 兼容与 RC 例外）：https://dev.mysql.com/doc/refman/8.0/en/innodb-locking.html
- Locks Set by Different SQL Statements in InnoDB（加锁规则权威页）：https://dev.mysql.com/doc/refman/8.0/en/innodb-locks-set.html
- InnoDB Locking Reads（FOR SHARE/FOR UPDATE、NOWAIT/SKIP LOCKED、3572 示例）：https://dev.mysql.com/doc/refman/8.0/en/innodb-locking-reads.html
- SELECT Statement（锁定子句语法）：https://dev.mysql.com/doc/refman/8.0/en/select.html
- AUTO-INC Handling in InnoDB（三种锁模式与复制安全）：https://dev.mysql.com/doc/refman/8.0/en/innodb-auto-increment-handling.html
- Deadlock Detection（innodb_deadlock_detect、200/1,000,000 阈值、victim 口径）：https://dev.mysql.com/doc/refman/8.0/en/innodb-deadlock-detection.html
- InnoDB Error Handling（1205 语句回滚 vs 死锁整事务回滚）：https://dev.mysql.com/doc/refman/8.0/en/innodb-error-handling.html
- Transaction Scheduling（CATS、TRX_SCHEDULE_WEIGHT）：https://dev.mysql.com/doc/refman/8.0/en/innodb-transaction-scheduling.html
- LOCK INSTANCE FOR BACKUP / UNLOCK INSTANCE：https://dev.mysql.com/doc/refman/8.0/en/lock-instance-for-backup.html
- FLUSH Statement（FTWRL）：https://dev.mysql.com/doc/refman/8.0/en/flush.html ；LOCK TABLES：https://dev.mysql.com/doc/refman/8.0/en/lock-tables.html
- Metadata Locking：https://dev.mysql.com/doc/refman/8.0/en/metadata-locking.html
- The data_locks Table：https://dev.mysql.com/doc/refman/8.0/en/performance-schema-data-locks-table.html ；The data_lock_waits Table：https://dev.mysql.com/doc/refman/8.0/en/performance-schema-data-lock-waits-table.html
- Using InnoDB Transaction and Locking Information（阻塞查询、sys.innodb_lock_waits、idle 阻塞方追法）：https://dev.mysql.com/doc/refman/8.0/en/innodb-information-schema-examples.html
- InnoDB Startup Options and System Variables（innodb_lock_wait_timeout=50、innodb_deadlock_detect=ON、innodb_autoinc_lock_mode=2）：https://dev.mysql.com/doc/refman/8.0/en/innodb-parameters.html
- What Is New in MySQL 8.0（8.0.20 CATS、8.0.21 lock_sys 分片）：https://dev.mysql.com/doc/refman/8.0/en/mysql-nutshell.html
- 8.4 LTS 对照（锁语义已核验一致）：https://dev.mysql.com/doc/refman/8.4/en/innodb-locking.html

源码锚点（mysql/mysql-server 8.0 分支，`storage/innobase/` 除注明外）：

| 锚点 | 内容 |
| --- | --- |
| `lock0lock.cc#lock_rec_lock` / `lock_rec_lock_fast` / `lock_rec_lock_slow` | 加锁入口、快慢路径、next-key 拆分复用、NOWAIT/SKIP LOCKED |
| `lock0lock.cc#rec_lock_check_conflict` / `rec_lock_has_to_wait` | 2.3 五条兼容规则 |
| `lock0lock.cc#lock_rec_has_to_wait_in_queue` | 等待队列冲突判定 |
| `lock0lock.cc#lock_table` | 表锁（含意向锁）兼容性检查 |
| `lock0lock.cc#lock_rec_insert_check_and_lock` | 插入意向锁（LOCK_X\|LOCK_GAP\|LOCK_INSERT_INTENTION） |
| `lock0lock.cc#lock_rec_convert_impl_to_expl` | 隐式锁转显式 |
| `lock0lock.cc#lock_get_mode_str` / `lock_constant_names` | data_locks LOCK_MODE 字符串 |
| `lock0lock.h`（LOCK_ORDINARY/LOCK_GAP/LOCK_REC_NOT_GAP/LOCK_INSERT_INTENTION） | 锁标志位常量 |
| `lock0wait.cc#lock_wait_timeout_thread` / `lock_wait_find_and_handle_deadlocks` / `lock_wait_choose_victim` | 8.0 后台死锁检测（DFS 染色）与 victim 选择 |
| `lock0prdt.cc#lock_prdt_lock` / `lock_prdt_insert_check_and_lock` | 空间索引谓词锁 |
| `row0sel.cc#row_search_mvcc` / `row_sel_build_committed_vers_for_mysql` | semi-consistent read 路径 |
| `trx0rec.cc#trx_undo_prev_version_build` | undo 版本链构建（半一致读底层） |
| `trx0trx.h#skip_gap_locks` / `allow_semi_consistent` / `releases_non_matching_rows` | RC/RU 的锁行为开关 |
| `ha_innodb.cc#ha_innobase::unlock_row` | RC 不匹配行放锁 |
| `ha_innodb.cc#ha_innobase::innobase_lock_autoinc` | AUTO-INC 三模式实现 |
| `sql/sys_vars.cc`（Sys_lock_wait_timeout）、`sql/sql_const.h`（LONG_TIMEOUT） | lock_wait_timeout 默认 31536000s |

经验口径出处（非官方文档，文中已标注）：丁奇《MySQL 实战 45 讲》第 20~21 讲（加锁规则细化、死锁检测 O(n²) 分析）；MySQL 官方博客 "InnoDB Data Locking – Part 4: Scheduling"（CATS 设计）。

---

## 附：一页速记

1. **分层**：全局（FTWRL 全库只读 / 8.0 backup lock 放行 DML）→ 表级（MDL 事务结束才放、写优先会堵队列；意向锁 IS/IX 让表锁 O(1) 判行锁；AUTO-INC 语句级）→ 行级（锁在**索引记录**上，无索引=聚簇全扫=等效锁全表）。
2. **四类型**：record 锁记录；gap 锁开区间、purely inhibitive、**彼此兼容**；next-key=record+前序 gap，左开右闭，末段锁 supremum；insert intention 是特殊 gap，同间隙不同位置互不等待，**遇 gap/next-key 必等**。源码里 next-key 是默认值 `LOCK_ORDINARY=0`。
3. **加锁规则（RR）**：锁扫描到的索引范围，不是 WHERE 命中行。唯一等值命中→record；唯一等值未命中→gap；非唯一等值命中→next-key+向右退化 gap；范围→next-key；无索引→全表 next-key；二级索引 X 锁回表、S 锁不回表。细化规则用 `data_locks` 实测。
4. **RC**：无 gap（FK/唯一键检查例外）、不匹配行放锁、UPDATE 有 semi-consistent read。防不了幻影，生产配 ROW binlog。
5. **INSERT**：insert intention + 新行 X record（无 gap）；唯一键冲突普通 INSERT 加 S（死锁隐患），ODKU 加 X，REPLACE 加 X next-key。
6. **AUTO-INC**：0 全表锁 / 1 bulk 表锁+simple mutex / 2 全 mutex；8.0 默认 2，依赖 ROW binlog；回滚不回退自增值。
7. **死锁**：四条件，破环靠回滚小事务（1213 整事务回滚）。三场景：反序 update、gap+insert intention、唯一键 S 升级。检测=wait-for 图 DFS（8.0 后台线程），热点行高并发可关检测+小超时兜底。
8. **排查**：`data_lock_waits`→`INNODB_TRX`→`sys.innodb_lock_waits`→KILL blocking_pid；MDL 查 `metadata_locks`。两个超时：`lock_wait_timeout`（MDL，默认 1 年）vs `innodb_lock_wait_timeout`（行锁，默认 50s，默认只回滚语句）。
9. **当前读**：`FOR UPDATE`/`FOR SHARE`（8.0 替代 LOCK IN SHARE MODE）+ `NOWAIT`（3572 立即失败）/`SKIP LOCKED`（队列表专用）；必须在事务里；SBR 不安全。
10. **工程**：固定加锁顺序、短事务、好索引、check-then-insert 单语句化、1213 整事务重试；MySQL 分布式锁低频可用，高频选 Redis/etcd。

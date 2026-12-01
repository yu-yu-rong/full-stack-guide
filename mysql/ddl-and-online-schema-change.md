# DDL 与在线变更：Online DDL、Instant DDL 与 MDL

> 一句话概括：MySQL 的 DDL 之所以会「卡住整张表」，根源不在数据搬运，而在 **MDL 元数据锁的写优先排队**；
> Online DDL 用「引擎内重建 + row log 回放并发 DML」把锁窗压到最短，Instant DDL 干脆只改元数据不动行，
> 而 gh-ost / pt-osc 则把「变更」拆成「影子表 + 增量同步 + 原子切换」，让亿级大表的结构演进变成可限流、可暂停、可回退的工程操作。

预计阅读时间：大约 75 分钟

所属主题：[MySQL 常见面试题总结](summary.md)

版本基线：本文以 MySQL 8.0（InnoDB）为基线，源码锚点采用「源码文件#函数名」格式（如 `handler0alter.cc#ha_innobase::inplace_alter_table`），源码取自 mysql/mysql-server 8.0 分支（`sql/` 与 `storage/innobase/`），关键函数名与默认值已逐一对照源码核验。8.4 LTS 的 INSTANT 行为与限制已对照官方文档核验与 8.0 一致；**9.x 差异单独注明**（已核验项：9.1.0 起 row version 上限从 64 提升到 255；9.2.0 起空表加删列默认改回 INPLACE）。注意 MySQL 8.0 已于 2026 年 4 月（8.0.46）EOL，新项目应以 8.4 LTS 为基线。MDL 的锁体系定位见 [锁体系与死锁](locking-and-deadlock.md)，原子 DDL 的数据字典基础见 [架构与 SQL 执行](architecture-and-sql-execution.md) 第 5 章，本文只深入 DDL 侧机制，不复述。

---

## 0. 阅读路线

| 读者 | 建议阅读 | 关注点 |
| --- | --- | --- |
| 初级 / 刚接触 MySQL | 第 1、2 章、3.1~3.3、8 的 Q1/Q2 | DDL/DML 分类、delete/truncate/drop 区别、为什么 DDL 会堵表 |
| 中级 / 日常开发 | 全部，重点 3.5、4.4~4.5、5.4、第 7 章 | MDL 排查、ALGORITHM/LOCK 怎么选、Instant 限制、DDL 前检查清单 |
| 高级 / 准备面试深挖 | 3.4、4.2~4.3、5.1~5.3、6.2 | MDL 源码与写优先证明、row log 机制、row version 与 8.0.29 事故、gh-ost cut-over 为什么原子 |
| 选型 / 架构 | 4.5、5.4、6.3~6.4、第 7 章 | 操作支持矩阵、原生 DDL vs 工具的取舍、外键/触发器/限流约束 |

目录：

1. DDL、DML、DCL：语句分类与隐式提交
2. delete vs truncate vs drop
3. MDL：DDL 背后的元数据锁（重点）
4. Online DDL：COPY / INPLACE / INSTANT 与 LOCK 子句
5. Instant DDL：从「末尾加列」到 row version
6. 大表变更工具：pt-osc 与 gh-ost
7. DDL 工程实践清单
8. 高频追问集
9. 参考资料

附：一页速记

---

## 1. DDL、DML、DCL：语句分类与隐式提交

**结论**：SQL 按操作对象分为 DDL（定义结构）、DML（操作数据）、DCL（控制权限），外加事务控制 TCL。**DDL 会隐式提交当前事务**——这是「DDL 不能回滚」的直接原因，也是 TRUNCATE 被归为 DDL 后与 DELETE 行为分道扬镳的根源。

| 类别 | 全称 | 典型语句 | 操作对象 |
| --- | --- | --- | --- |
| DDL | Data Definition Language | `CREATE` / `ALTER` / `DROP` / `TRUNCATE` / `RENAME TABLE` | 表、索引、库等对象的结构 |
| DML | Data Manipulation Language | `INSERT` / `UPDATE` / `DELETE`（`SELECT` 有时单列 DQL） | 表中的数据 |
| DCL | Data Control Language | `GRANT` / `REVOKE` | 权限 |
| TCL | Transaction Control Language | `COMMIT` / `ROLLBACK` / `SAVEPOINT` | 事务边界 |

**机制**：官方隐式提交文档的口径是——DDL 语句「implicitly end any transaction active in the current session, as if you had done a `COMMIT` before executing the statement」，且多数 DDL **执行后还会再隐式提交一次**，意图是让每条 DDL 独占一个特殊事务。两个关键细节：

- `CREATE TABLE` / `DROP TABLE` 带 `TEMPORARY` 关键字时**不触发**隐式提交，但临时表的创建本身仍不可回滚（`ROLLBACK` 后临时表依然存在）；对临时表的 `ALTER TABLE`、`CREATE INDEX` 仍会隐式提交。
- 8.0 的 InnoDB `CREATE TABLE` 按单事务处理，用户 `ROLLBACK` 不会撤销它。原子 DDL（单条 DDL 不可分割、崩溃可恢复）与「事务 DDL」（DDL 可随事务回滚）是两回事，MySQL 只有前者，详见 [架构与 SQL 执行](architecture-and-sql-execution.md) 5.4。

**边界/代价**：在显式事务里混入 DDL 是常见事故源——`BEGIN; UPDATE ...; ALTER TABLE ...; ROLLBACK;` 中 UPDATE 早已被 ALTER 隐式提交，回滚只作用于空事务。ORM 迁移脚本（Flyway/Liquibase）默认把每个迁移包在事务里，对 MySQL 而言 DDL 部分实际不受事务保护，失败后需要人工核对半成品状态（8.0 原子 DDL 保证单条语句不留半成品，但多条语句之间不原子）。

**实践/追问**：

> 追问：MySQL 能不能像 PostgreSQL 那样在事务里回滚 DDL？
> 期望答案：不能。MySQL 的 DDL 隐式提交、不可回滚；8.0 的原子 DDL 只保证「单条 DDL 要么全成要么全不成、崩溃不残留」，不保证「DDL 可随用户事务 ROLLBACK」。PostgreSQL 把 DDL 纳入 MVCC 事务是另一条路线，代价是 DDL 与 MVCC 耦合更深。

---

## 2. delete vs truncate vs drop

**结论**：三者都能「清空数据」，但 DELETE 是逐行 DML（可回滚、留 undo、不收缩文件），TRUNCATE 是 DDL（隐式提交、drop+recreate、重置自增），DROP 连表定义一起删除。**大表清空优先 TRUNCATE，但要先确认外键与回滚需求**。

| 维度 | `DELETE FROM t` | `TRUNCATE TABLE t` | `DROP TABLE t` |
| --- | --- | --- | --- |
| 语句类别 | DML | DDL | DDL |
| 事务/回滚 | 事务内可 ROLLBACK | 隐式提交，不可回滚 | 隐式提交，不可回滚 |
| 实现方式 | 逐行标记删除 + undo + purge | 8.0 映射为 DROP + CREATE，绕过逐行 DML | 删除表定义与数据文件 |
| 空间释放 | `.ibd` 不收缩，页留在表空间内复用 | file-per-table：丢弃旧表空间、新建，空间归还 OS | `.ibd` 删除，空间归还 OS |
| AUTO_INCREMENT | 不重置 | 重置为起始值 | 随表消失 |
| WHERE 条件 | 支持 | 不支持（全表） | 不支持 |
| 触发器 | 触发 `ON DELETE` 触发器 | 不触发 | 不触发 |
| 外键 | 允许（按约束检查/级联） | **被其他表外键引用时直接失败**（自引用允许） | 被其他表外键引用时失败 |
| binlog | ROW 格式下逐行 row event | 始终按 statement 记录 | statement |
| 返回行数 | 真实删除行数 | `0 rows affected`（官方口径：无信息量） | — |
| 速度（大表） | 最慢，与行数成正比 | 快，与行数基本无关 | 快 |

**机制**：

- **DELETE**：每行生成 undo log（供回滚与 MVCC）、写 binlog row event，记录先打删除标记，purge 线程后续清理。删除释放的页回到表空间空闲链表供复用，但文件本身不收缩——归还磁盘要重建表（`OPTIMIZE TABLE` / `ALTER TABLE ... ENGINE=InnoDB`），页与段的回收细节见 [InnoDB 存储结构](innodb-storage-structure.md)。自增计数器在 8.0 是持久化的（redo 记录），DELETE 不会让它回退；5.7 计数器在内存，重启后按 `MAX(id)+1` 重算，这是两代行为的著名差异。
- **TRUNCATE**：官方文档明确「Truncate operations drop and re-create the table, which is much faster than deleting rows one by one」，且 8.0 把 TRUNCATE 重映射为 DROP+CREATE 是为了「avoids the problematic LRU scan」（5.7 实现要扫 LRU 链表淘汰该表缓存页，大 buffer pool 下会卡顿）。file-per-table 表空间直接丢弃重建，所以空间真正归还 OS。
- **DROP**：删除数据字典条目与 `.ibd` 文件，MDL 排他锁保护下完成。

**边界/代价**：

- TRUNCATE 的外键限制是硬性的：只要**其他表**有外键指向它就失败（同表列间自引用允许）。想清空被引用的表，只能 DELETE（走级联/检查）或先解除外键。
- TRUNCATE 不触发 `ON DELETE` 触发器——依赖触发器做审计/同步的逻辑会被绕过。
- TRUNCATE 在 binlog 里永远是 statement，即使 `binlog_format=ROW`；它也是 DDL，会在从库串行重放（见第 7 章与 [复制与高可用](replication-and-high-availability.md)）。
- 8.0 原子 DDL 下，TRUNCATE 中途崩溃要么全提交要么全回滚，不会留下半空表。

**实践/追问**：可运行示例（注意 TRUNCATE 的隐式提交）：

```sql
CREATE TABLE t_demo (id INT PRIMARY KEY AUTO_INCREMENT, v INT) ENGINE=InnoDB;
INSERT INTO t_demo(v) VALUES (1),(2),(3);

BEGIN;
DELETE FROM t_demo WHERE id = 1;
ROLLBACK;                     -- id=1 恢复，DELETE 可回滚

BEGIN;
TRUNCATE TABLE t_demo;        -- 此处已隐式提交，事务实际已结束
ROLLBACK;                     -- 无效：表已空，AUTO_INCREMENT 重置为 1
INSERT INTO t_demo(v) VALUES (9);
SELECT id FROM t_demo;        -- id = 1，而不是 4
```

> 追问：为什么 TRUNCATE 比 DELETE 快几个数量级？
> 期望答案：DELETE 逐行写 undo/binlog、维护索引、触发 purge，代价与行数成正比；TRUNCATE 是 DDL，直接丢弃并重建表空间（8.0 映射为 DROP+CREATE），代价与行数无关。代价是不可回滚、重置自增、不触发触发器、被外键引用时失败。
>
> 追问：DELETE 全表后磁盘为什么没变小？
> 期望答案：InnoDB 删除只是把页标记为可复用，`.ibd` 文件不收缩；要归还 OS 空间需重建表（OPTIMIZE TABLE 本质是 INPLACE 重建）。这是「逻辑删除 vs 物理回收」的分层设计。

---

## 3. MDL：DDL 背后的元数据锁（重点）

### 3.1 为什么需要 MDL

**结论**：MDL（Metadata Lock，元数据锁）是 **MySQL Server 层**（不是 InnoDB 层）的锁，保护表结构等元数据在事务期间不被并发 DDL 改变。它自 **MySQL 5.5.3** 引入，核心规则两条：**DML 加 MDL 读锁、DDL 加 MDL 写锁；锁持有到事务结束才释放**。

5.5.3 之前，表级元数据保护只到语句结束：同一事务里两次查询之间若插入一条 DDL，第二次查询可能看到不同结构甚至报错，事务隔离性被破坏。5.5.3 起官方文档的口径是「acquiring metadata locks on tables used within a transaction and deferring release of those locks until the transaction ends」——这一改动同时带来了著名的副作用：**长事务会阻塞 DDL，而等待中的 DDL 又会阻塞后续所有 DML**（3.3）。

MDL 的保护对象不止表：schema、存储过程/函数/触发器/事件、表空间、`GET_LOCK()` 用户锁、locking service 锁都走 MDL 子系统。

### 3.2 锁类型与兼容关系

`sql/mdl.h` 定义了完整的锁类型枚举，注释直接写明了用途（以下用途均引自源码注释）：

| 类型 | 缩写 | 典型获取者 | 语义 |
| --- | --- | --- | --- |
| `MDL_SHARED` | S | 只访问元数据的语句 | 共享，不碰数据 |
| `MDL_SHARED_HIGH_PRIO` | SH | `INFORMATION_SCHEMA` 填充 | 高优先级共享，**无视等待中的 X 请求** |
| `MDL_SHARED_READ` | SR | `SELECT`、子查询 | 读数据意图 |
| `MDL_SHARED_WRITE` | SW | `INSERT/UPDATE/DELETE`、`SELECT ... FOR UPDATE` | 写数据意图 |
| `MDL_SHARED_UPGRADABLE` | SU | `ALTER TABLE` 第一阶段（INPLACE） | 可升级到 X；与 SR/SW 兼容 |
| `MDL_SHARED_NO_WRITE` | SNW | `ALTER TABLE` COPY 阶段 | 允许并发读、禁止写 |
| `MDL_SHARED_NO_READ_WRITE` | SNRW | `LOCK TABLES WRITE` 等 | 读写都禁 |
| `MDL_EXCLUSIVE` | X | DDL 提交阶段、`DROP`、`RENAME` | 排他，与一切不兼容 |

两个关键兼容关系：**SR/SW 彼此兼容、且都与 SU 兼容**（所以 INPLACE DDL 的执行阶段不挡 DML）；**X 与一切不兼容**。锁的持有期限由 `enum_mdl_duration` 控制（`mdl.h`）：`MDL_STATEMENT`（语句级）、`MDL_TRANSACTION`（事务级，DML/DDL 默认）、`MDL_EXPLICIT`（显式，如 `LOCK TABLES`、`GET_LOCK`）。

### 3.3 写优先与经典阻塞链

**结论**：MDL 队列**写请求优先于读请求**。官方文档原文：「Write lock requests have higher priority than read lock requests」。于是有这条必须背下来的事故链：

**长事务持 MDL 读锁 → DDL 的写锁请求排队 → 后续所有 SELECT/DML 的读锁请求又排在这个写锁后面 → 整张表读写全堵 → 连接堆积打满 `max_connections`**。

```mermaid
sequenceDiagram
    participant A as 会话A（长事务）
    participant Q as MDL队列（写优先）
    participant B as 会话B（DDL）
    participant C as 会话C（后续SELECT）
    A->>Q: BEGIN; SELECT ... → MDL SR（GRANTED）
    Note over A: 事务不提交，SR 一直持有<br/>（哪怕连接 idle in transaction）
    B->>Q: ALTER TABLE ... → 请求 MDL X（PENDING）
    Note over Q: X 与 A 的 SR 不兼容 → 等待
    C->>Q: SELECT ... → 请求 MDL SR
    Note over Q: 等待中的 X 优先级更高<br/>新 SR 必须排在 X 后面
    Note over C: State: Waiting for table metadata lock
    A-->>Q: COMMIT → 释放 SR
    Q-->>B: X 获准，DDL 执行
    B-->>Q: DDL 完成，释放 X
    Q-->>C: SR 获准，SELECT 才执行
```

注意一个容易讲错的细节：对 `ALGORITHM=INPLACE, LOCK=NONE` 的 DDL，初始 SU 锁与 SR/SW 兼容，**DDL 可以先跑起来**，阻塞发生在首尾短暂的 X 升级时刻（4.3）；而 COPY 算法的 SNW 请求会立刻挡住写。但无论哪种，只要 X（或 SNW）请求进入等待队列，写优先规则就开始把后续请求全部压在后面——这解释了「DDL 明明还没执行，表却先挂了」。

可复现的三会话案例：

```sql
-- 会话A：开一个不提交的长事务
BEGIN;
SELECT * FROM orders WHERE id = 1;   -- 拿到 MDL SR，然后去喝咖啡

-- 会话B：执行 DDL（默认 lock_wait_timeout = 31536000 秒，会一直等）
ALTER TABLE orders ADD COLUMN remark VARCHAR(255) NOT NULL DEFAULT '';
-- State: Waiting for table metadata lock

-- 会话C：一条普通查询，也被堵住
SELECT * FROM orders WHERE id = 2;   -- 同样 Waiting for table metadata lock
```

**边界/代价**：

- 写优先有一个防饥饿例外：`max_write_lock_count` 设得很小（如 10）时，被写请求插队超过该次数的读请求可以优先获锁。默认值极大，正常情况下不生效。
- 语句执行失败**不提前释放** MDL：失败语句也要写 binlog，锁保护日志一致性，释放仍推迟到事务结束。
- autocommit 下每条语句即一个事务，MDL 语句结束即释放——所以「autocommit 的短查询不会堵 DDL」，堵 DDL 的永远是显式事务/未提交事务。
- 8.0.13 起，XA `PREPARED` 状态事务的 MDL 跨客户端断开与服务器重启保留，直到 `XA COMMIT/ROLLBACK`——XA 悬挂事务是更隐蔽的 MDL 阻塞源。
- MDL 不是行锁的替代：它管结构一致性，行锁管数据并发，两套体系独立（见 [锁体系与死锁](locking-and-deadlock.md)）。

### 3.4 源码走读：MDL 的三层对象与获锁路径

MDL 子系统在 `sql/mdl.cc` / `sql/mdl.h`，核心对象三层：

| 对象 | 粒度 | 职责 |
| --- | --- | --- |
| `MDL_key` | 对象标识 | namespace（TABLE/SCHEMA/GLOBAL/COMMIT/BACKUP_LOCK…）+ 库名 + 对象名 |
| `MDL_context` | 每连接一个 | 持有该连接的所有 `MDL_ticket`，负责 acquire/upgrade/release |
| `MDL_lock` | 每对象一个 | `m_granted`/`m_waiting` 两个队列 + 类型位图，决定能否授锁 |

获锁路径（`mdl.cc#MDL_context::acquire_lock`）分快慢两条：

- **fast path**：SR/SW/SH 这类「unobtrusive」锁，直接对 `MDL_lock::m_fast_path_state`（原子变量）做 CAS 加位图，无需拿 `MDL_lock::m_rwlock` 互斥量——这是高并发 SELECT 下 MDL 开销可控的关键。源码注释：「Use of "fast path" reduces the size of critical section」。
- **slow path**：X/SU/SNW 等「obtrusive」锁，或 fast path 发现冲突时，进入 `MDL_lock::can_grant_lock` 判定。其注释给出了授锁充要条件：

```text
New lock request can be satisfied iff:
- There are no incompatible types of satisfied requests in other contexts
- There are no waiting requests which have higher priority than this request.
```

第二条就是**写优先的源码证明**：新来的 SR 请求不仅要看已授予的锁，还要看 `m_waiting` 里有没有优先级更高的不兼容请求（等待中的 X）。`incompatible_waiting_types_bitmap()` 位图决定了哪些等待类型能挡住新请求。

DDL 的锁升级走 `mdl.cc#MDL_context::upgrade_shared_lock`（`sql_table.cc` 中多处 `upgrade_shared_lock(mdl_ticket, MDL_EXCLUSIVE, ...)` 调用）：SU → X 时必须等所有兼容的 SR/SW 释放。锁释放或超时后由 `mdl.cc#MDL_lock::reschedule_waiters` 重新调度等待队列。MDL 也有死锁检测（获锁逐个进行、边拿边检测，官方文档：「Statements acquire metadata locks one by one, not simultaneously, and perform deadlock detection in the process」）。

### 3.5 排查与处置

**结论**：看到 `Waiting for table metadata lock`，按「找等待者 → 找持有者 → 找长事务 → 决定 kill 谁」四步走。

```sql
-- 1) 确认 MDL instrument 已启用（8.0 默认启用；5.7 默认关闭需手动开）
SELECT NAME, ENABLED FROM performance_schema.setup_instruments
WHERE NAME = 'wait/lock/metadata/sql/mdl';

-- 2) 看目标表上的 MDL 分布：PENDING 是等待方，GRANTED 是持有方
SELECT OBJECT_TYPE, OBJECT_SCHEMA, OBJECT_NAME, LOCK_TYPE, LOCK_DURATION,
       LOCK_STATUS, OWNER_THREAD_ID
FROM performance_schema.metadata_locks
WHERE OBJECT_SCHEMA = 'shop' AND OBJECT_NAME = 'orders';

-- 3) sys 视图直接给出「谁堵谁」和现成的 KILL 语句
SELECT object_schema, object_name, waiting_pid, waiting_query,
       blocking_pid, blocking_lock_type, sql_kill_blocking_connection
FROM sys.schema_table_lock_waits;

-- 4) 找未提交的长事务（idle in transaction：RUNNING 但当前无 SQL）
SELECT trx_mysql_thread_id, trx_state, trx_started,
       TIMESTAMPDIFF(SECOND, trx_started, NOW()) AS duration_s, trx_query
FROM information_schema.innodb_trx
ORDER BY trx_started;

-- 5) 处置：优先推动业务提交；紧急时 kill 持有 MDL 的长事务连接
KILL <blocking_pid>;
```

处置决策：**kill 长事务（阻塞源）通常优于 kill DDL**——kill DDL 只是让队列暂时疏通，长事务还在，下一条 DDL 还会堵；而 kill 长事务会回滚其未提交工作，需评估业务影响。若 DDL 本身可放弃，kill DDL 能立刻释放后续查询。预防侧最有用的一招是会话级 `lock_wait_timeout`（3.6 与第 7 章）。

### 3.6 边界与实践小结

- `lock_wait_timeout` 管 MDL/表锁等待，**默认 31536000 秒（1 年）**——DDL 被堵时不会自己超时退出，还会连带堵死后续 DML。线上 DDL 前务必 `SET SESSION lock_wait_timeout = 5`（或更小），拿不到锁就快速失败重试，避免雪崩（与 `innodb_lock_wait_timeout` 的区别见 [锁体系与死锁](locking-and-deadlock.md) 6.2）。
- `GET_LOCK()` 用户锁也挂在 MDL 子系统（`MDL_EXPLICIT` 期限），连接断开即释放；gh-ost 的 cut-over 就利用了它（6.2）。
- MDL 有开销且随查询量上升（官方文档明示），但 fast path 让纯读场景的开销很小；真正的风险是**队列效应**而非加锁本身。

> 追问：为什么 DDL 会卡住整张表，连 SELECT 都跑不了？
> 期望答案：MDL 写优先。长事务持有 MDL 读锁到事务结束，DDL 的排他锁请求排在它后面；而等待中的写锁优先级高于后续读锁请求，于是所有新 SELECT/DML 又排在 DDL 后面，形成「一个长事务堵死全表」的链条。排查用 `performance_schema.metadata_locks` + `sys.schema_table_lock_waits` + `innodb_trx`，处置优先 kill 长事务，预防用会话级 `lock_wait_timeout`。

---

## 4. Online DDL：COPY / INPLACE / INSTANT 与 LOCK 子句

### 4.1 三种算法总览

**结论**：`ALTER TABLE` 的 `ALGORITHM` 子句决定变更怎么执行：**COPY 建临时表全量拷贝（锁写）；INPLACE 在引擎内重建或仅改元数据（row log 记录并发 DML，结束回放）；INSTANT 只改数据字典（不动任何行）**。8.0.12 起 INSTANT 成为支持操作的默认算法（官方原文：「INSTANT is the default algorithm as of MySQL 8.0.12, and INPLACE before that」）。

| 算法 | 数据搬运 | 并发 DML | 典型操作 | 耗时量级 |
| --- | --- | --- | --- | --- |
| `COPY` | Server 层建临时表逐行拷贝 | 不允许（允许读） | 改列类型、减 VARCHAR 长度 | 与行数成正比 |
| `INPLACE` | 引擎内重建表/索引，或仅元数据 | 多数允许（row log） | 加二级索引、加列（8.0.12 前）、ROW_FORMAT 变更 | 重建类与行数成正比；元数据类瞬时 |
| `INSTANT` | 无，只改数据字典 | 允许 | 加列（8.0.12+）、任意位置加/删列（8.0.29+） | 毫秒级，与行数无关 |

显式指定不支持的算法会直接报错（如改列类型指定 `ALGORITHM=INPLACE` 报 `ERROR 1846`），**不会静默降级**——这是好事：把 `ALGORITHM=INSTANT` 写进迁移脚本，等于给「这次变更必须瞬时完成」上了保险。

### 4.2 COPY：临时表 + 锁写

**机制**：Server 层创建临时表 → 逐行拷贝（`sql_table.cc#copy_data_between_tables`）→ 原子 rename 切换。拷贝期间持有 `MDL_SHARED_NO_WRITE`（SNW）——`mdl.h` 注释写明用途：「To be used for the first phase of ALTER TABLE, when copying data between tables, to allow concurrent SELECTs from the table, but not UPDATEs」。所以 COPY **允许并发读、阻塞并发写**，并非完全锁死，但对在线写业务仍不可接受。

**边界/代价**：需要与原表等大的临时空间；全程写阻塞；大表耗时极长。`old_alter_table=ON` 或 `ALGORITHM=COPY` 强制走这条路。

### 4.3 INPLACE：三阶段锁模型 + row log

**结论**：INPLACE 的「online」不是无锁，而是**把排他 MDL 压缩到首尾两个短暂窗口**，中间执行阶段允许并发 DML，靠 row log 保证增量不丢。

官方文档把 Online DDL 分为三阶段（原文口径）：

| 阶段 | MDL 动作 | 说明 |
| --- | --- | --- |
| 1. Initialization | 拿 **SU**（shared upgradeable）锁 | 评估引擎能力与 ALGORITHM/LOCK，保护当前表定义 |
| 2. Execution | 视操作决定是否**短暂**升 X | 准备/执行变更；若需要 X，只在语句准备时短暂持有 |
| 3. Commit Table Definition | 升 **X**，驱逐旧定义、提交新定义 | 「Once granted, the duration of the exclusive metadata lock is brief」 |

引擎侧入口在 `handler0alter.cc`，四个虚函数构成回调链（函数名已核验）：

- `handler0alter.cc#ha_innobase::check_if_supported_inplace_alter`：判定操作能否 INPLACE/INSTANT；
- `handler0alter.cc#ha_innobase::prepare_inplace_alter_table`：准备阶段（分配 row log、建中间表）；
- `handler0alter.cc#ha_innobase::inplace_alter_table`：执行阶段（扫描聚簇索引、排序、构建新索引/新表）；
- `handler0alter.cc#ha_innobase::commit_inplace_alter_table`：提交阶段（回放 row log 收尾、切换字典）。

**row log 机制**（`row0log.cc`，函数名已核验）：

1. 执行阶段并发 DML 发生时，`row0log.cc#row_log_online_op` 把变更追加到临时日志；
2. 日志按 `innodb_sort_buffer_size`（默认 1MB，只读变量）为步长扩展，上限 `innodb_online_alter_log_max_size`（**默认 128MB**，源码 `ha_innodb.cc` 中 `MYSQL_SYSVAR_ULONGLONG(online_alter_log_max_size, ... 128 << 20 ...)`）；
3. 收尾时 `row0log.cc#row_log_table_apply`（重建表）/ `row0log.cc#row_log_apply`（建索引）把日志回放到新结构上；
4. 超过上限则 DDL 失败，报 `DB_ONLINE_LOG_TOO_BIG`（`row0log.cc` 中 `log->error = DB_ONLINE_LOG_TOO_BIG`），**未提交的并发 DML 被回滚**（官方空间需求页原文）。

row log 挂在索引对象上（`dict0mem.h` 中 `dict_index_t::online_log`），由 `row0log.cc#row_log_allocate` 按索引分配。索引构建的排序-归并实现有一个**版本归属坑**：8.0.26 及以前在 `row0merge.cc#row_merge_build_indexes`；**8.0.27 起 DDL 代码重构**，该文件被移除，代码迁到 `storage/innobase/ddl/` 下（`ddl0merge.cc#Merge_file_sort::sort`、`ddl0builder.cc#Builder::copy_columns` 等）。面试引用 `row0merge.cc` 时要注明这是 8.0.27 前的布局。

**边界/代价**：

- **调大 row log 上限不是免费的**：官方原文「A large innodb_online_alter_log_max_size setting permits more DML during an online DDL operation, but it also extends the period of time at the end of the DDL operation when the table is locked to apply logged DML」——日志越大，收尾回放越长，最后的锁窗越久。高写入大表要在「DDL 失败风险」与「收尾锁窗」之间权衡。
- **磁盘**：重建类操作需要中间表文件（`#sql-ib` 前缀，在原表目录，约等于原表大小）+ 排序临时文件（在 `tmpdir`/`innodb_tmpdir`，可达表数据+索引大小）。`innodb_tmpdir` 只管排序文件，管不了中间表文件。
- INPLACE 仍可能短暂锁（首尾 X 窗口），且收尾回放阶段表被锁住应用日志——「INPLACE = 完全无锁」是错误表述。
- 新建二级索引只包含 DDL 结束时刻已提交的数据（官方原文），这正是 row log 回放保证的。

### 4.4 LOCK 子句：并发度的显式声明

| 取值 | 语义（官方原文） |
| --- | --- |
| `LOCK=NONE` | Permits concurrent queries and DML |
| `LOCK=SHARED` | Permits concurrent queries but blocks DML |
| `LOCK=DEFAULT` | 尽可能高的并发（省略 LOCK 等同 DEFAULT） |
| `LOCK=EXCLUSIVE` | Blocks concurrent queries and DML |

规则：指定的并发度**低于**操作本身允许的上限时语句报错（例如给支持 NONE 的操作指定 EXCLUSIVE 是允许的——更严格没问题；反过来给只支持 SHARED 的操作指定 NONE 会失败）。实践上把 `LOCK=NONE` 写进脚本，等于声明「这条 DDL 必须不阻塞写，否则宁可失败」。

### 4.5 操作支持矩阵（官方文档核验）

| 操作 | INSTANT | INPLACE | 重建表 | 并发 DML | 备注 |
| --- | --- | --- | --- | --- | --- |
| 加二级索引 | ✗ | ✓ | ✗ | ✓ | 排序构建 + row log |
| 删索引 | ✗ | ✓ | ✗ | ✓ | 仅元数据 |
| 加列（8.0.12+） | ✓ | ✓ | INSTANT 否 / INPLACE 是 | ✓ | 见第 5 章 |
| 删列（8.0.29+） | ✓ | ✓ | INSTANT 否 / INPLACE 是 | ✓ | 见第 5 章 |
| 改列数据类型 | ✗ | ✗（仅 COPY） | ✓ | ✗ | 唯一算法是 COPY |
| 扩展 VARCHAR 长度 | ✗ | ✓ | ✗ | ✓ | **长度字节数不能变**：0–255 字节内或 256+ 内扩展；跨 255 边界要 COPY；缩短一律 COPY |
| ENUM/SET 追加成员 | ✓ | ✓ | ✗ | ✓ | 只能在**末尾**追加且存储大小不变；中间插入导致重编号，要 COPY |
| 加外键 | ✗ | ✓* | ✗ | ✓ | *仅 `foreign_key_checks=OFF` 时 INPLACE，否则 COPY |
| 删外键 | ✗ | ✓ | ✗ | ✓ | checks 开关均可 |
| 改 ROW_FORMAT | ✗ | ✓ | ✓ | ✓ | 数据大幅重组，昂贵 |
| OPTIMIZE TABLE | ✗ | ✓ | ✓ | ✓ | 映射为 `ALTER TABLE ... FORCE` 重建；不允许写 ALGORITHM/LOCK 子句；FULLTEXT 表不支持 INPLACE |

（✓/✗ 为该操作是否支持对应算法；矩阵依据官方 Online DDL Operations 页核验。）

**实践/追问**：

```sql
-- 加列：8.0.12+ 默认 INSTANT，显式声明更稳妥
ALTER TABLE orders ADD COLUMN remark VARCHAR(255) NOT NULL DEFAULT '',
  ALGORITHM=INSTANT;

-- 加索引：INPLACE + 不阻塞写
ALTER TABLE orders ADD INDEX idx_created (created_at),
  ALGORITHM=INPLACE, LOCK=NONE;

-- 改列类型：只能 COPY，大表请走工具（第 6 章）
ALTER TABLE orders MODIFY COLUMN amount DECIMAL(12,2);  -- ALGORITHM=COPY

-- 判断是否发生了拷贝：看 rows affected
-- "Query OK, 0 rows affected" → 未拷贝表（元数据操作或 INSTANT）
-- "Query OK, 1671168 rows affected" → 重建了全部行
```

> 追问：Online DDL（INPLACE）的原理是什么？
> 期望答案：三阶段锁模型——初始化拿 SU 锁，执行阶段引擎内扫描/排序/重建并允许并发 DML，并发变更记入 row log，提交阶段短暂升 X 回放日志并切换字典。row log 有 `innodb_online_alter_log_max_size`（默认 128MB）上限，超了 DDL 失败回滚。所以 INPLACE 不是无锁，是把锁窗压到首尾瞬间。
>
> 追问：为什么扩展 VARCHAR(255) → VARCHAR(256) 不能 INPLACE？
> 期望答案：VARCHAR 的长度前缀在 ≤255 字节时占 1 字节、≥256 字节时占 2 字节，跨界意味着每行记录格式都要改，必须重建（COPY）；不跨界的扩展只改元数据，INPLACE 即可。

---

## 5. Instant DDL：从「末尾加列」到 row version

### 5.1 8.0.12：末尾加列，只改元数据

**结论**：8.0.12 引入 `ALGORITHM=INSTANT` 加列，**只修改数据字典，不触碰任何数据行**，耗时与表大小无关。核心思想是「don't touch any row but update the metadata only」（官方团队博客原文）。

**机制**：新列的默认值存进数据字典（`INFORMATION_SCHEMA.INNODB_COLUMNS` 的 `DEFAULT_VALUE`/`HAS_DEFAULT` 列可查）；旧记录不打新列，读时按字典默认值补齐。记录头 info bits 的 instant 标志（`REC_INFO_INSTANT_FLAG`，`rem0rec.ic` 中置位/清位）标记「这条记录是 instant 加列前的旧格式」；表级 `INNODB_TABLES.INSTANT_COLS` 记录 instant 加列前的列数。8.0.12~8.0.28 的限制：**只能加在最后一列**，且不支持 INSTANT 删列。记录格式细节见 [InnoDB 存储结构](innodb-storage-structure.md) 3.6。

版本链中间还有一站：**8.0.28 起 `RENAME COLUMN` 支持 INSTANT**（官方原文「ALGORITHM=INSTANT support for renaming a column was added in MySQL 8.0.28」，已核验）；只改列名、数据类型不变时允许并发 DML，被其他表引用的列改名只能 INPLACE。

### 5.2 8.0.29：任意位置加/删列与 row version

**结论**：8.0.29 把 INSTANT 扩展到**任意位置加列与删列**，代价是引入 **row version（行版本）**机制：同一张表里不同时期的记录拥有不同的列布局，解析时必须按记录携带的版本信息走。

**机制**：每次 INSTANT 加/删列（或同一条语句里又加又删）产生一个新 row version；记录头 version 标志（`REC_INFO_VERSION_FLAG`）标记新格式记录，`dict_table_t::current_row_version`（`dict0mem.h`）记录当前版本。官方口径：「A new row version is created after each ALTER TABLE ... ALGORITHM=INSTANT operation that adds one or more columns, drops one or more columns...」。观察入口：

```sql
SELECT NAME, INSTANT_COLS, TOTAL_ROW_VERSIONS
FROM INFORMATION_SCHEMA.INNODB_TABLES
WHERE NAME = 'shop/orders';
```

**边界/代价**（全部官方文档核验）：

- **row version 上限 64**：「The maximum number of row versions permitted is 64, as each row version requires additional space for table metadata」。达到上限后显式 `ALGORITHM=INSTANT` 报 `ERROR 4092` 并建议 COPY/INPLACE；不显式指定时隐式回退 INPLACE。**该上限不可配置**；重建表（重建类 ALTER 或 OPTIMIZE TABLE）后 `TOTAL_ROW_VERSIONS` 归零。**9.x 差异：9.1.0 起上限提升到 255**（8.4 官方文档原文「64 (255 as of MySQL 9.1.0)」）。另一处 9.x 行为变化：**9.2.0 起空表加/删列的默认算法改回 INPLACE**，不再为这类简单操作递增 row version（9.2.0 release notes 原文，Bug #113051/#36004394，已核验；9.x 版本全景见 [生态与新特性](ecosystem-and-new-features.md)）。
- **内部列数上限 1022**：INSTANT 加列后表的内部表示列数不能超过 1022，否则报 `ERROR 4158`。
- 这意味着「频繁 instant 加删列」的表会积累版本元数据，需要定期重建归零——instant 不是无限免费午餐。

### 5.3 8.0.29 事故：被撤回的版本

**结论**：**8.0.29 因 instant DDL 严重缺陷被官方撤回下载**，生产环境应使用 8.0.30+（官方团队博客建议 8.0.32+）。这是面试里展示「版本敏感度」的绝佳素材。

官方 8.0.29 release notes 原文：「This release is no longer available for download. It was removed due to a critical issue that could cause data in InnoDB tables having added columns to be interpreted incorrectly. Please upgrade to MySQL 8.0.30 instead.」典型缺陷链（Bug #107941、Percona PS-8292）：instant drop 列后执行 UPDATE，崩溃恢复时 redo 中字段**物理位置与逻辑位置映射错位**，导致数据被错误解释甚至无法启动。8.0.30 的修复（Bug #34243694、#34181432 等）把 redo 中的字段长度列表改按逻辑顺序写入、instant 列信息携带逻辑位置，并将 redo 记录版本置 1 以拒绝解析 8.0.29 的问题日志。

### 5.4 INSTANT 的限制清单

| 限制 | 说明 |
| --- | --- |
| 不能与非 INSTANT 操作合并 | 「A statement cannot combine the addition of a column with other ALTER TABLE actions that do not support the INSTANT algorithm」；删列同理 |
| `ROW_FORMAT=COMPRESSED` 表 | 不支持 instant 加/删列 |
| 有 FULLTEXT 索引的表 | 不支持 |
| 数据字典表空间的表、临时表 | 不支持（临时表只支持 COPY） |
| 系统 schema 表（如 mysql 库内部表） | 8.0.29 起明确禁止 instant 加/删列 |
| 带函数索引的列 | 不能用 INSTANT 删除 |
| row version ≤ 64（9.1+ 为 255）、内部列数 ≤ 1022 | 见 5.2 |
| 8.0.29 单版本 | 数据损坏风险，见 5.3 |

### 5.5 原子 DDL：INSTANT 的安全网

8.0 的数据字典事务化（DD 表存在 InnoDB 中）+ DDL log（`log0ddl.cc`）保证**单条 DDL 原子**：INSTANT 改字典要么全成要么全不成，崩溃不会留下「字典说有新列、数据没默认值」的半成品。但原子 DDL ≠ 事务 DDL：DDL 仍隐式提交、不可随用户事务回滚，且只覆盖支持原子 DDL 的引擎（InnoDB）。完整机制见 [架构与 SQL 执行](architecture-and-sql-execution.md) 第 5 章，此处不展开。

**实践/追问**：

> 追问：亿级大表怎么加列？
> 期望答案：分情况。8.0.12+ 末尾加列（或 8.0.30+ 任意位置）直接 `ALGORITHM=INSTANT`，毫秒级、不动行，注意默认值要写进字典、不能与非 instant 操作合并、表不能是压缩/全文索引表。若操作不支持 INSTANT（如改列类型），大表高并发场景用 gh-ost（可限流可暂停）或 pt-osc；加索引可用 INPLACE+LOCK=NONE，但要评估 row log 上限与从库延迟。答出「先判断算法支持矩阵，再选原生或工具」的决策顺序是关键。
>
> 追问：Instant DDL 为什么有 64 次上限？
> 期望答案：每次 instant 加/删列产生一个 row version，每个版本都要在表元数据里维护列定义与默认值，版本无限积累会撑大元数据并拖慢记录解析，所以设了 64 的硬上限（9.1.0 起 255），不可配置；达到后只能重建表归零。

---

## 6. 大表变更工具：pt-osc 与 gh-ost

### 6.1 pt-online-schema-change：触发器同步

**结论**：pt-osc 的思路是「**建影子表 + 触发器同步增量 + 分块拷贝 + 原子 rename 切换**」。官方描述：「creating an empty copy of the table to alter, modifying it as desired, and then copying rows... Any modifications... will be reflected in the new table, because the tool creates triggers on the original table」。

**机制**（流程）：

1. 创建 `_t_new` 影子表并执行目标 ALTER；
2. 在原表上建 AFTER INSERT/UPDATE/DELETE 三个触发器，把增量同步到影子表；
3. 分块拷贝存量数据（`INSERT IGNORE ... SELECT`，按主键/唯一键范围），块大小动态调整使每块约 `--chunk-time`（默认 0.5s）；
4. 拷贝完成后原子 `RENAME TABLE t TO _t_old, _t_new TO t`，随后删触发器与旧表。

**边界/代价**：

- **触发器写放大**：每条业务 DML 都要在原事务内同步执行触发器写影子表，写路径开销翻倍且无法暂停——拷贝可以限流（`--max-load Threads_running=25` 暂停、`--critical-load Threads_running=50` 中止、`--max-lag` 从库延迟暂停），但触发器始终在线。
- **表上已有触发器默认拒绝运行**（MySQL 5.7.2+ 可用 `--preserve-triggers` 保留原触发器，但有诸多互斥选项与坑）。
- **外键**：被外键引用的表默认拒绝变更，必须指定 `--alter-foreign-keys-method`：`rebuild_constraints`（对子表 drop+re-add 外键，首选但子表大时慢）、`drop_swap`（关 checks 先删原表再 rename，**有表短暂不存在的窗口且失败不可逆**）、`auto`、`none`。
- **数据丢失风险**：拷贝用 `INSERT IGNORE`，若 ALTER 改了唯一键定义导致重复键，会**静默丢行**（`--check-unique-key-change` 默认检查）。
- 工具自设 `innodb_lock_wait_timeout=1`、`lock_wait_timeout=60`，让自己在锁竞争中优先当受害者；最后的 RENAME 仍需短暂 MDL X，**长事务同样能堵住 pt-osc 的切换并引发队列效应**（第 3 章）。
- 必须有主键/唯一键；必须显式 `--execute` 才真正执行。

### 6.2 gh-ost：binlog 同步与原子 cut-over

**结论**：gh-ost 用 **binlog 替代触发器**做增量同步：把自己伪装成从库解析原表的 row event，异步回放到影子表（ghost table）。无触发器、可限流、可暂停、cut-over 时机可控，是大型在线服务的主流选择。

**硬性要求**（官方 requirements 文档核验）：

- 复制拓扑中必须有一个 **ROW 格式 binlog 源**（主库可以是 SBR，只要挂一个 ROW 从库供 gh-ost 读取；`--switch-to-rbr`/`--assume-rbr`）；**`binlog_row_image` 只支持 FULL**（MINIMAL 丢失未变更列，无法重建整行）；
- **不支持外键、不支持表上已有触发器**；
- 迁移前后两表必须共享一个 **PRIMARY KEY 或 UNIQUE KEY**，且键列不能含 NULL（作为分块遍历与事件定位的 shared key）；
- 所有连接固定 `REPEATABLE_READ`；需要 `REPLICATION SLAVE/CLIENT` 等权限。

**机制**（整体流程）：

```mermaid
flowchart TD
    A["校验：shared key / RBR+FULL / 无外键触发器"] --> B["建 _t_ghc changelog 表<br/>建 _t_gho ghost 表并执行 ALTER"]
    B --> C["注册为从库读取 binlog<br/>（或从指定 replica 读）"]
    C --> D["分块拷贝存量：INSERT IGNORE ... SELECT<br/>按 shared key 范围推进"]
    C --> E["持续回放 binlog 增量到 ghost 表<br/>INSERT→INSERT IGNORE / UPDATE、DELETE 按唯一键定位"]
    D --> F["心跳写 _t_ghc 测量延迟<br/>--max-lag-millis / --max-load / throttle 命令限流"]
    E --> F
    F --> G{"cut-over 条件满足？<br/>（postpone flag 文件可人为推迟）"}
    G -- 否 --> F
    G -- 是 --> H["原子 cut-over（见下图）"]
    H --> I["清理：原表成为 _t_del 后被删除"]
```

增量回放的幂等语义已从源码核验（`go/sql/builder.go`）：binlog INSERT 事件回放为 `INSERT IGNORE`（与存量拷贝的 `INSERT IGNORE` 重叠时不报错），UPDATE 按唯一键旧值定位更新，DELETE 按唯一键删除。事件顺序由 binlog 保证，因此 ghost 表最终与原表一致。

**cut-over：为什么需要「魔法表」**（源码 `go/logic/applier.go#AtomicCutOverMagicLock` / `AtomicCutoverRename`、`go/logic/migrator.go#atomicCutOver` 核验）：

MySQL 不允许连接 rename 自己锁住的表，而两次独立 rename 之间会有「表不存在」窗口。gh-ost 的解法是**哨兵表（sentry）+ 双连接**：

```mermaid
sequenceDiagram
    participant C1 as 连接C1（持锁方）
    participant DB as MySQL
    participant C2 as 连接C2（RENAME方）
    C1->>DB: CREATE TABLE _t_del（哨兵表，comment='ghost-cut-over-sentry'）
    C1->>DB: LOCK TABLES t WRITE, _t_del WRITE
    Note over DB: 原表新 DML 全部阻塞
    Note over C1: 先等 binlog 追平（waitForEventsUpToLock：<br/>向 _t_ghc 写状态位，等它出现在 binlog 且队列排空）
    C2->>DB: RENAME TABLE t TO _t_del, _t_gho TO t
    Note over DB: _t_del 已存在且被锁 → RENAME 等待 MDL（PENDING）
    C1->>DB: 确认 RENAME 在排队、持锁连接存活
    C1->>DB: DROP TABLE _t_del
    C1->>DB: UNLOCK TABLES
    Note over DB: 等待中的 RENAME 是写锁请求，写优先<br/>抢在新查询之前拿到 MDL → 原子完成切换
    DB-->>C2: RENAME 成功，无「表不存在」窗口
```

对应的真实 SQL 序列（源码中的语句模板）：

```sql
-- C1：
SELECT GET_LOCK('gh-ost.<session>.lock', 0);
SET SESSION lock_wait_timeout = <2×cut-over-lock-timeout>;
CREATE TABLE _t_del (id INT AUTO_INCREMENT PRIMARY KEY) ENGINE=InnoDB
  COMMENT='ghost-cut-over-sentry';
SET SESSION wait_timeout = <3×cut-over-lock-timeout>;
LOCK TABLES t WRITE, _t_del WRITE;
-- （等待追平与 RENAME 排队确认后）
DROP TABLE IF EXISTS _t_del;
UNLOCK TABLES;

-- C2：
SET SESSION lock_wait_timeout = <cut-over-lock-timeout>;
RENAME TABLE t TO _t_del, _t_gho TO t;   -- 预期阻塞，放行后原子执行
```

**失败安全性**：C1 在 DROP 哨兵前死掉 → 连接断开释放表锁，但哨兵表还在，C2 的 RENAME 因目标表已存在而失败 → 原表完好，可重试；C2 超时/死掉 → C1 删哨兵、解锁 → 原表完好。官方 cut-over 文档口径：失败「naturally returning to pre-cut-over phase, where the original table is still in place and accessible」。`--cut-over=two-step` 是 Facebook OSC 的非原子方案（有表不存在窗口），官方不建议。

**边界/代价**：

- cut-over 仍有**短暂锁窗**（LOCK TABLES 到 RENAME 完成），期间原表 DML 阻塞；若此刻有长事务持 MDL，`LOCK TABLES` 会等待（超时为 2×`--cut-over-lock-timeout-seconds`），gh-ost 会限流重试。`--postpone-cut-over-flag-file` 允许把切换推迟到人工确认的低峰时刻（文件存在即推迟，删除即放行）。
- binlog 解析与回放是异步的，ghost 表有延迟；延迟由 changelog 心跳测量，`--max-lag-millis` 超限自动限流。
- 需要额外磁盘（ghost 表全量副本）；不支持外键意味着有外键的表只能选 pt-osc 或原生 DDL。
- 表名约定：`_t_gho`（ghost）、`_t_ghc`（changelog）、`_t_del`（cut-over 后的原表），源码 `go/base/context.go` 核验。

### 6.3 对比表

| 维度 | 原生 Online DDL | pt-osc | gh-ost |
| --- | --- | --- | --- |
| 增量同步 | 引擎内 row log | 原表触发器（同步、事务内） | binlog 解析回放（异步、幂等） |
| 写放大 | row log 追加，收尾回放 | 每条 DML 同步双写，触发器不可暂停 | 原表写路径无额外开销；回放负载在工具侧 |
| 限流/暂停 | 不可 | 拷贝可暂停/中止，触发器始终在线 | 全局限流、可暂停、可推迟 cut-over |
| 外键 | 加外键 INPLACE 需 checks=OFF | 支持（4 种方法，各有风险） | **不支持** |
| 已有触发器 | 无影响 | 默认拒绝（5.7.2+ 可 preserve） | **不支持** |
| binlog 要求 | 无 | 无 | RBR 源 + `binlog_row_image=FULL` |
| 切换 | 提交阶段短暂 MDL X | 原子 RENAME（短暂 MDL X，长事务可堵） | 哨兵表魔法 cut-over（短暂锁，时机可控） |
| 中止/回退 | 失败自动回滚（如 row log 超限） | rename 前可中止 | cut-over 前任意时刻可中止，失败安全回退 |
| 磁盘 | 重建需中间表+排序文件 | 全量影子表 | 全量 ghost 表 |
| 适用 | 元数据操作、加索引、INSTANT 加列 | 有外键/触发器生态的表 | 高并发大表、需要精细控制 |

### 6.4 选型决策

| 场景 | 推荐 | 理由 |
| --- | --- | --- |
| 加列（8.0.12+，表类型允许） | 原生 `ALGORITHM=INSTANT` | 毫秒级，零搬运 |
| 小表（百万行内）任意变更 | 原生 INPLACE/COPY + 小 `lock_wait_timeout` | 简单直接，锁窗可接受 |
| 大表加索引 | INPLACE+LOCK=NONE，或 gh-ost | 前者省一份拷贝但要盯 row log 与从库延迟；后者可控性强 |
| 亿级大表改列类型（COPY 类） | gh-ost（无外键时）/ pt-osc | 原生 COPY 全程锁写，不可接受 |
| 表被外键引用 | pt-osc（选对 FK 方法）或原生 INPLACE | gh-ost 直接出局 |
| 高写入 + 要求可暂停/可推迟切换 | gh-ost | 触发器方案无法暂停增量同步 |

**实践/追问**：

```bash
# gh-ost：限流 + 人为控制 cut-over 时机
gh-ost --host=replica1 --database=shop --table=orders \
  --alter="ADD COLUMN remark VARCHAR(255) NOT NULL DEFAULT ''" \
  --assume-rbr --max-lag-millis=1500 --max-load=Threads_running=30 \
  --chunk-size=1000 --postpone-cut-over-flag-file=/tmp/ghost.postpone \
  --cut-over-lock-timeout-seconds=3 --execute
# 低峰确认后：rm /tmp/ghost.postpone 放行 cut-over

# pt-osc：有外键的表
pt-online-schema-change --alter "ADD INDEX idx_created (created_at)" \
  D=shop,t=orders --alter-foreign-keys-method auto \
  --max-load Threads_running=25 --critical-load Threads_running=50 \
  --max-lag 1 --chunk-time 0.5 --execute
```

> 追问：gh-ost 和 pt-osc 怎么选？
> 期望答案：核心差异是增量同步机制——pt-osc 用触发器（同步双写、不可暂停、有外键方案），gh-ost 用 binlog（异步幂等回放、可限流可暂停、cut-over 可控，但要求 RBR+FULL、不支持外键和已有触发器）。高并发大表优先 gh-ost；有外键的表选 pt-osc 或原生 INPLACE。两者切换都依赖原子 RENAME/短暂锁，都要防长事务。
>
> 追问：gh-ost 的 cut-over 为什么是原子的？为什么要建一张魔法表？
> 期望答案：MySQL 不允许 rename 自己锁住的表，两次 rename 又有空窗。gh-ost 用哨兵表 `_t_del` 让 C2 的 `RENAME t TO _t_del, _t_gho TO t` 先阻塞在 MDL 队列里，C1 确认追平后删哨兵、解锁，等待中的 RENAME 凭写优先抢在新查询前执行，一条语句完成双向改名，无空窗。任一连接失败都安全回退到原表。

---

## 7. DDL 工程实践清单

**结论**：线上 DDL 的风险 90% 来自「准备不足」而非算法本身。把下面清单固化进变更流程：

| 步骤 | 动作 | 关键点 |
| --- | --- | --- |
| 1. 选算法 | 查 4.5 支持矩阵，能 INSTANT 不 INPLACE，能 INPLACE 不 COPY | 显式写 `ALGORITHM=`，不支持就报错而非静默降级 |
| 2. 避高峰 | 低峰窗口执行；gh-ost 用 postpone flag 控制切换时刻 | 收尾锁窗与业务峰值叠加是最坏情况 |
| 3. 查长事务 | DDL 前跑 `innodb_trx` + `metadata_locks` | 有 idle in transaction 先推动提交，否则 DDL 必堵 |
| 4. 设超时 | `SET SESSION lock_wait_timeout = 5;` 再执行 DDL | 拿不到 MDL 快速失败重试，绝不堵队列（默认 1 年！） |
| 5. 估空间 | 重建类预留 ≈2× 表大小（中间表+排序文件） | 中间表在原目录，排序文件看 `tmpdir`/`innodb_tmpdir` |
| 6. 盯从库 | 原生 DDL 在从库串行重放，大 ALTER 直接拉大延迟 | 工具类变更的 DML 按普通 row event 复制，pt-osc `--max-lag`、gh-ost 心跳限流；见 [复制与高可用](replication-and-high-availability.md) |
| 7. 盯进度 | `performance_schema` stage 事件 / `SHOW PROCESSLIST` | 状态 `altering table`、`Waiting for table metadata lock` 分别对应执行与 MDL 等待 |
| 8. 版本体检 | instant 加删列避开 8.0.29（用 8.0.30+/8.0.32+）；频繁 instant 的表定期重建归零 row version | 8.0 已 EOL，规划迁移 8.4 LTS |

DDL 前检查的可运行 SQL：

```sql
-- 长事务与 MDL 持有者一把抓
SELECT t.trx_mysql_thread_id AS pid, t.trx_started, t.trx_query,
       m.LOCK_TYPE, m.LOCK_STATUS
FROM information_schema.innodb_trx t
LEFT JOIN performance_schema.metadata_locks m
  ON m.OWNER_THREAD_ID = (
    SELECT THREAD_ID FROM performance_schema.threads
    WHERE PROCESSLIST_ID = t.trx_mysql_thread_id)
WHERE t.trx_started < NOW() - INTERVAL 60 SECOND;

-- 快速失败式 DDL
SET SESSION lock_wait_timeout = 5;
ALTER TABLE orders ADD INDEX idx_created (created_at),
  ALGORITHM=INPLACE, LOCK=NONE;
-- 若报 ER_LOCK_WAIT_TIMEOUT：说明有 MDL 竞争，排查后重试，而不是调大超时硬等
```

**gh-ost cut-over 专项风险**：切换瞬间 `LOCK TABLES` 需要 MDL，此刻若有长事务，切换会等待并重试（每次失败都安全回退）；但重试期间原表 DML 被锁的时间会累积。对策：cut-over 前再查一次长事务、用 postpone flag 把切换钉在确认无长事务的时刻、监控 `Waiting for table metadata lock`。

---

## 8. 高频追问集

**Q1：delete、truncate、drop 的区别？**
期望答案：按「类别/回滚/实现/空间/自增/触发器/外键/binlog」八个维度答（第 2 章表）。核心：DELETE 是 DML 逐行删可回滚、文件不收缩；TRUNCATE 是 DDL 隐式提交、drop+recreate、重置自增、被外键引用时失败；DROP 连定义一起删。

**Q2：为什么一条 DDL 会卡住整张表，连 SELECT 都执行不了？**
期望答案：MDL 写优先排队链——长事务持 MDL 读到事务结束，DDL 的 X 请求排在后面，后续读请求又排在 X 后面。排查 `metadata_locks`/`sys.schema_table_lock_waits`/`innodb_trx`，kill 长事务优先，预防用会话级 `lock_wait_timeout`。

**Q3：Online DDL 的原理？INPLACE 真的不锁表吗？**
期望答案：三阶段（SU 初始化 → 执行阶段引擎内重建+row log 记录并发 DML → 短暂 X 提交回放）。不是无锁：首尾有短暂 X 窗口，收尾回放期间表被锁；row log 超 `innodb_online_alter_log_max_size`（默认 128MB）DDL 失败回滚。

**Q4：哪些操作支持 INSTANT？哪些必须 COPY？**
期望答案：8.0.12+ 末尾加列、8.0.29+ 任意位置加/删列、ENUM/SET 末尾追加（存储不变）支持 INSTANT；改列类型只能 COPY；VARCHAR 跨 255 字节边界扩展、缩短、ENUM 中间插入也是 COPY。压缩表/全文索引表/临时表不支持 INSTANT。

**Q5：Instant DDL 的限制与代价？**
期望答案：不能与非 INSTANT 操作合并；row version 上限 64（9.1+ 255，不可配置）、内部列数 1022；频繁 instant 后需重建归零；8.0.29 有数据损坏缺陷被撤回，用 8.0.30+/8.0.32+。机制上旧行不重写、读时按字典默认值/行版本补列。

**Q6：gh-ost vs pt-osc？**
期望答案：触发器（同步双写、不可暂停、支持外键方案）vs binlog（异步幂等、可限流可暂停、要求 RBR+FULL、不支持外键/触发器）。高并发大表选 gh-ost，外键表选 pt-osc。两者切换都是短暂锁，都怕长事务。

**Q7：亿级大表怎么加列/加索引？**
期望答案：加列先判 INSTANT 支持（版本+表类型），支持就毫秒级完成；加索引 INPLACE+LOCK=NONE 并评估 row log/从库延迟/磁盘，或 gh-ost；改列类型这类 COPY 操作必须走工具。强调决策顺序：算法矩阵 → 表规模与写入压力 → 外键/触发器约束 → 原生或工具。

**Q8：gh-ost cut-over 为什么原子？魔法表的作用？**
期望答案：哨兵表让 RENAME 先阻塞在 MDL 队列，持锁连接删哨兵+解锁后，写优先保证 RENAME 抢在新查询前一条语句完成双向改名；任一连接失败安全回退。见 6.2 时序图。

**Q9：DDL 能放在事务里回滚吗？8.0 原子 DDL 是什么？**
期望答案：不能，DDL 隐式提交。原子 DDL = 单条 DDL 不可分割+崩溃可恢复（事务数据字典+DDL log），不等于事务 DDL；只覆盖 InnoDB 等支持的引擎。

**Q10：为什么 INSTANT 加列几十次后会失败？**
期望答案：每次 instant 加/删列产生 row version，上限 64（9.1+ 255）不可配置，达到后报 4092 要求 COPY/INPLACE；重建表（OPTIMIZE TABLE）归零。这是元数据维护成本的硬约束。

---

## 9. 参考资料

官方文档（dev.mysql.com 为规范地址；本文核验时 dev.mysql.com 直接抓取返回 403，实际经 docs.oracle.com 官方镜像与官方 release notes/博客交叉核验）：

- Online DDL Operations：<https://dev.mysql.com/doc/refman/8.0/en/innodb-online-ddl-operations.html>（操作支持矩阵、8.0.12/8.0.29 归属、RENAME COLUMN instant 8.0.28 归属、INSTANT 限制、64/1022 上限）
- Online DDL Performance and Concurrency：<https://dev.mysql.com/doc/refman/8.0/en/innodb-online-ddl-performance.html>（三阶段锁模型、LOCK 子句、rows affected 判断法）
- Online DDL Space Requirements：<https://dev.mysql.com/doc/refman/8.0/en/innodb-online-ddl-space-requirements.html>（row log 上限与 DB_ONLINE_LOG_TOO_BIG、排序文件、#sql-ib 中间表）
- Metadata Locking：<https://dev.mysql.com/doc/refman/8.0/en/metadata-locking.html>（事务级持有、写优先、max_write_lock_count、失败语句不提前释放）
- TRUNCATE TABLE：<https://dev.mysql.com/doc/refman/8.0/en/truncate-table.html>；Implicit Commit：<https://dev.mysql.com/doc/refman/8.0/en/implicit-commit.html>
- Atomic DDL：<https://dev.mysql.com/doc/refman/8.0/en/atomic-ddl.html>（机制详见兄弟专题 architecture-and-sql-execution.md）
- 8.0.29 Release Notes（撤回声明）：<https://dev.mysql.com/doc/relnotes/mysql/8.0/en/news-8-0-29.html>；8.0.30 修复：<https://dev.mysql.com/doc/relnotes/mysql/8.0/en/news-8-0-30.html>
- MySQL 团队博客 *MySQL 8.0 INSTANT ADD and DROP Column(s)*：<https://dev.mysql.com/blog-archive/mysql-8-0-instant-add-and-drop-columns/>（row version 机制、64 上限、建议 8.0.32+）
- Bug #107941（8.0.29 instant DDL corruption）：<https://bugs.mysql.com/bug.php?id=107941>；Bug #65553（引 5.5 手册证实 MDL 5.5.3 归属）：<https://bugs.mysql.com/bug.php?id=65553>
- 8.4 LTS Online DDL Operations（INSTANT 口径一致、9.1.0 上限 255 注记）：<https://docs.oracle.com/cd/E17952_01/mysql-8.4-en/innodb-online-ddl-operations.html>
- 9.2.0 Release Notes（空表 ADD/DROP COLUMN 默认改 INPLACE，Bug #113051/#36004394）：<https://docs.oracle.com/cd/E17952_01/mysql-9.7-relnotes-en/news-9-2-0.html>
- gh-ost：requirements-and-limitations 与 cut-over 文档、源码 `go/logic/applier.go`、`go/logic/migrator.go`、`go/sql/builder.go`、`go/base/context.go`（<https://github.com/github/gh-ost>）
- pt-online-schema-change：<https://docs.percona.com/percona-toolkit/pt-online-schema-change.html>

源码锚点（mysql/mysql-server 8.0 分支，函数名逐一核验）：

| 锚点 | 内容 |
| --- | --- |
| `sql_table.cc#mysql_alter_table` | ALTER 主入口；COPY 路径 `sql_table.cc#copy_data_between_tables` |
| `mdl.cc#MDL_context::acquire_lock` | 获锁快慢路径；`mdl.cc#MDL_lock::can_grant_lock`（写优先判定）、`mdl.cc#MDL_lock::reschedule_waiters`、`mdl.cc#MDL_context::upgrade_shared_lock` |
| `mdl.h` | 锁类型枚举（SR/SW/SU/SNW 用途注释）、`enum_mdl_duration` |
| `handler0alter.cc#ha_innobase::check_if_supported_inplace_alter` | INPLACE/INSTANT 支持判定（含 `innobase_support_instant`） |
| `handler0alter.cc#ha_innobase::prepare_inplace_alter_table` / `#ha_innobase::inplace_alter_table` / `#ha_innobase::commit_inplace_alter_table` | INPLACE 三阶段引擎回调 |
| `row0log.cc#row_log_online_op` / `#row_log_allocate` / `#row_log_table_apply` / `#row_log_apply` | row log 记录/分配/回放；`DB_ONLINE_LOG_TOO_BIG` |
| `dict0mem.h` | `dict_index_t::online_log`、`dict_table_t::current_row_version`、instant/row_versions 标志 |
| `ddl0builder.cc#Builder::copy_columns`、`ddl0merge.cc#Merge_file_sort::sort` | 8.0.27+ 索引构建/归并（8.0.26 及以前为 `row0merge.cc#row_merge_build_indexes`，已按 tag 核验归属） |
| `ha_innodb.cc` | `online_alter_log_max_size` 默认 `128 << 20`、`sort_buffer_size` 默认 1MB |
| `rem0rec.ic` | `REC_INFO_INSTANT_FLAG` / `REC_INFO_VERSION_FLAG` 记录头标志 |
| `log0ddl.cc` | DDL log（原子 DDL 崩溃恢复，详见 architecture 专题） |

**未验证项说明**：① 9.x 源码未逐项核验，已核验的 9.x 差异为「9.1.0 起 row version 上限 255」（8.4 官方文档注记）与「9.2.0 起空表加删列默认改回 INPLACE」（9.2.0 release notes 镜像原文）；② pt-osc/gh-ost 行为依据官方文档与 master 分支源码，未对特定 release tag 逐项核验；③ 记录头 instant/version 标志的数值（0x80/0x40）沿用兄弟专题 innodb-storage-structure.md 的核验结论，本文仅核验标志名与置位函数所在文件；④ MDL 5.5.3 归属经 Bug #65553 引用的 5.5 手册原文与 Planet MySQL 技术文章交叉证实，5.5 手册镜像页本身未能直接抓取。

---

## 附：一页速记

1. **分类**：DDL 改结构、DML 改数据、DCL 改权限；DDL 隐式提交、不可回滚（TEMPORARY 建删例外但仍不可回滚）。
2. **三清空**：DELETE 逐行 DML 可回滚、文件不收缩、自增不重置；TRUNCATE 是 DDL、drop+recreate、重置自增、被外键引用即失败、binlog 恒为 statement；DROP 连定义删。
3. **MDL**：5.5.3 引入，Server 层锁；DML 加 SR/SW、DDL 走 SU→X；**事务结束才释放**；**写优先** → 长事务堵 DDL、DDL 堵全表；`lock_wait_timeout` 默认 1 年，DDL 前设小。
4. **排查**：`metadata_locks`（PENDING/GRANTED）→ `sys.schema_table_lock_waits` → `innodb_trx` 找 idle in transaction → kill 阻塞源。
5. **三算法**：COPY 临时表锁写（SNW 允许读）；INPLACE 引擎内重建+row log（默认上限 128MB，超限失败回滚，首尾短暂 X）；INSTANT 只改字典。8.0.12 起 INSTANT 是默认。
6. **INSTANT**：8.0.12 末尾加列；8.0.29 任意位置加/删列 + row version（上限 64，9.1+ 255，重建归零；内部列数 1022）；压缩/全文/临时表不支持；**8.0.29 被撤回，用 8.0.30+/8.0.32+**。
7. **矩阵口诀**：加删索引 INPLACE；改列类型必 COPY；VARCHAR 扩展看 255 字节边界；ENUM 末尾追加才 INPLACE/INSTANT；加外键要 checks=OFF。
8. **pt-osc**：影子表+触发器+分块拷贝+原子 rename；触发器写放大不可暂停；外键四方法；INSERT IGNORE 改唯一键会静默丢行。
9. **gh-ost**：binlog 增量（RBR+FULL）、无触发器、可限流可暂停；cut-over 哨兵表双连接原子切换，失败安全回退；不支持外键/已有触发器。
10. **选型**：能 INSTANT 不 INPLACE，能 INPLACE 不 COPY；小表直接原生，大表高并发 gh-ost，外键表 pt-osc；DDL 前查长事务、设小 `lock_wait_timeout`、避高峰、盯从库延迟。

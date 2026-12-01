# 事务 ACID 与隔离级别：从实现原理到工程取舍

> 一句话概括：ACID 不是四个并列的功能，而是「undo log 保原子、redo log保持久、MVCC + 锁保隔离」三套机制的分工，一致性是它们共同服务的目的；隔离级别的选择，本质是决定「容忍哪些读异常、用多少并发去换」。

预计阅读时间：大约 65 分钟

所属主题：[MySQL 常见面试题总结](summary.md)

版本基线：本文以 MySQL 8.0（InnoDB）为基线，源码锚点采用「源码文件#函数名」格式（如 `trx0trx.cc#trx_commit_low`），对应官方 `mysql/mysql-server` 仓库 `8.0` 分支，函数名与行号均已核对；8.4 LTS / 9.x 差异单独注明（见第 8 节）。文档口径对照 MySQL 8.0 Reference Manual 核验。

---

## 0. 阅读路线

| 读者 | 建议章节 | 关注点 |
| --- | --- | --- |
| 初级（1 年内） | 1.1、2、5.1~5.2、9 | 说清 ACID 映射、四种隔离级别、事务基本语法 |
| 中级（1~3 年） | 3、4、5.3~5.4、6 | 快照读/当前读两条路径、RC 选型理由、长事务识别 |
| 高级（3 年+） | 1.2~1.5、3.4~3.5、4.2~4.3、6.2、7 | 源码级机制、RR 幻读边界、semi-consistent read、purge 与内部 XA |
| 选型/架构 | 2.3、4.5、7、8 | 隔离级别选型、XA 与分布式事务代价、版本演进 |

目录：

1. ACID 与实现映射
2. 三种读问题与四个隔离级别
3. 快照读 vs 当前读：RR 幻读的两条路径
4. 为什么很多互联网公司用 RC
5. 事务控制语句与作用域
6. 长事务：危害、识别与治理
7. XA 事务：内部 XA 与外部 XA
8. 版本差异：8.0 → 8.4 LTS → 9.x
9. 高频追问集
10. 参考资料
附：一页速记

---

## 1. ACID 与实现映射

### 1.1 一张映射表

**结论**：ACID 四个字母不是四个独立模块——A、I、D 是三套机制，C 是这些机制共同服务的目的。

| 属性 | 一句话结论 | 实现机制 | 源码锚点 |
| --- | --- | --- | --- |
| A 原子性 | 要么全做要么全不做，回滚靠 undo log | undo 记录反向操作，回滚时逆序执行 | `trx0roll.cc#trx_rollback_for_mysql` |
| C 一致性 | 数据库从一个合法状态到另一个合法状态，**是目的不是手段** | 约束（主键/唯一/外键/非空）+ AID + 业务逻辑共同保证 | 无单一对应模块 |
| I 隔离性 | 并发事务互不干扰，程度可调 | 快照读走 MVCC，当前读走锁 | `read0read.cc#MVCC::view_open`、`lock0lock.cc#lock_rec_lock` |
| D 持久性 | 一旦提交，宕机不丢 | redo log WAL，提交时落盘 | `trx0trx.cc#trx_commit_low` |

undo/redo 的内部结构见 [redo、undo 与 binlog](redo-undo-and-binlog.md)，MVCC 可见性算法见 [MVCC 与 ReadView](mvcc-and-readview.md)，锁结构与死锁见 [锁与死锁](locking-and-deadlock.md)。本节只建立映射与边界，不复述细节。

### 1.2 A：undo log 与「逻辑回滚」

**结论**：原子性由 undo log 保证——每次修改先记下「反向操作」，回滚就是把这些反向操作逐条执行回去。

**机制**：

- INSERT/UPDATE/DELETE 修改行时，InnoDB 把旧版本（或反向操作）写入 undo log，undo 通过行隐藏列 `DB_ROLL_PTR` 串成版本链（结构见 [InnoDB 存储结构](innodb-storage-structure.md)）。
- 回滚入口 `trx0roll.cc#trx_rollback_for_mysql`，内部走 `trx_rollback_to_savepoint_low`，反复调用 `trx_roll_pop_top_rec_of_trx` **从新到旧**弹出 undo 记录执行反向操作：insert → delete，delete → insert，update → 恢复旧值。
- 所以 InnoDB 的回滚是**逻辑回滚**（执行反向操作），不是物理页面还原。这决定两个特性：回滚代价与修改量成正比；回滚完成后表空间不会缩小（页面被复用而非归还操作系统）。

**边界/代价**：

- DDL 不能被用户 ROLLBACK 撤销。官方明确：InnoDB 的 `CREATE TABLE` 按单个事务处理，但用户的 `ROLLBACK` 不会撤销它——8.0 的 atomic DDL 保证 DDL 自身原子，不等于它能和 DML 一起回滚。
- 更隐蔽的官方例子：`CREATE TEMPORARY TABLE` 不触发隐式提交，但**也无法回滚**——事务里建了临时表再 ROLLBACK，临时表依然存在。官方文档以此作为「事务原子性被违反」的示例。A 的保证有语句白名单边界，不是全覆盖。
- 大事务回滚可能比执行还慢：反向操作同样要写 redo、拿锁，且单个事务的回滚串行执行。kill 一个跑了 1 小时的大事务，可能要再等 1 小时回滚。

**实践/追问**：生产上避免「一个事务改几百万行」，拆批提交。追问「回滚为什么可能比执行慢？」期望答案：回滚是逻辑反向操作，逐条写 redo、拿锁、串行执行，而正向执行可能享受了批量优化。

### 1.3 C：一致性是目的，不是手段

**结论**：C 是 ACID 中唯一的「目的型」属性——它描述「数据库从一个合法状态迁移到另一个合法状态」这个结果；A、I、D 加上约束都是服务于它的手段，InnoDB 内部没有一个独立的「一致性模块」。

**机制**：一致性由三层共同保证：

1. **数据库约束**：主键/唯一、外键、NOT NULL、CHECK（8.0.16+）等，在引擎层拒绝非法写入；
2. **AID**：原子性保证「要么全做要么全不做」（转账不会扣了钱没加钱），隔离性保证并发正确（不会超卖），持久性保证结果不丢；
3. **业务逻辑**：SQL 本身的正确性。转账只写扣款不写加款，数据库无法替你发现。

**边界/代价**：

- AID 全满足也不保证业务一致：转账写成两条独立的 autocommit 语句，每条都原子、都持久，但中间宕机钱照样少——这是业务层一致性问题，事务只提供工具，不替你思考。
- 反过来，A 被破坏（上面的临时表例子）C 也随之破坏。所以「C 由 AID 保证」这句话要补上「以及约束和业务逻辑」才完整。

**实践/追问**：被问「一致性怎么保证」，先答「一致性是目的，AID 是手段」，再举转账例子。这一题是区分背诵与理解的分水岭。

### 1.4 I：MVCC + 锁的两条路径

**结论**：隔离性由两套机制共同保证——**快照读走 MVCC（多版本），当前读走锁**。隔离级别本质是「何时生成快照、锁多大范围」的开关。

**机制**：

- 快照读（普通 SELECT）：生成 ReadView，沿 undo 版本链找到对该快照可见的版本，不加锁、读不阻塞写。入口 `row0sel.cc#row_search_mvcc` → `trx0trx.cc#trx_assign_read_view` → `read0read.cc#MVCC::view_open`；可见性判断在 `read0types.h#ReadView::changes_visible`。
- 当前读（SELECT FOR UPDATE/FOR SHARE、INSERT/UPDATE/DELETE）：读最新已提交版本并加记录锁/间隙锁/next-key 锁，入口 `lock0lock.cc#lock_clust_rec_read_check_and_lock` / `lock_sec_rec_read_check_and_lock` → `lock_rec_lock`。

**边界/代价**：MVCC 的代价是 undo 版本链的存储与 purge（第 6 节）；锁的代价是阻塞与死锁。两条路径在同一事务里可能看到**不同版本的数据**，这是 RR 幻读边界的根源（3.5）。

**实践/追问**：追问「读为什么不阻塞写？」期望答案：快照读读的是 undo 里的历史版本，不加锁，与写锁不冲突。细节见第 3、4 节。

### 1.5 D：redo log 与 WAL

**结论**：持久性由 redo log 的 WAL（Write-Ahead Logging）保证——先改内存页，但提交前必须把页的「物理修改记录」顺序写入 redo 并落盘；只要 redo 在盘上，崩溃后就能重建数据。

**机制**：

- 提交路径 `trx0trx.cc#trx_commit_low` → `trx_commit_in_memory`：写提交标记、释放锁、更新事务状态。redo 的落盘时机由 `innodb_flush_log_at_trx_commit` 控制：

| 值 | 提交时行为 | 崩溃丢失窗口 | 性能 |
| --- | --- | --- | --- |
| 1（默认） | 每次提交 write + fsync | 已提交事务不丢 | 最慢，每提交一次 fsync |
| 2 | 每次提交 write 到 OS 缓存，每秒 fsync | OS 崩溃最多丢约 1 秒提交 | 中 |
| 0 | 后台线程每秒 write + fsync | mysqld 崩溃最多丢约 1 秒提交 | 最快 |

- 崩溃恢复：先重放 redo 把页恢复到最新状态（含未提交的修改），再用 undo 回滚未提交事务——redo 保证「不丢」，undo 保证「不做一半」。
- 开启 binlog 时，提交还要走内部 XA 两阶段提交保证 redo 与 binlog 一致（7.1，细节见 [redo、undo 与 binlog](redo-undo-and-binlog.md)）。

**边界/代价**：

- D 只保证「已提交的不丢」，不保证「数据页立刻在盘上」——buffer pool 的脏页异步刷盘，提交时落盘的是日志不是数据页（见 [Buffer Pool 与内存](buffer-pool-and-memory.md)）。
- 「双 1」（`innodb_flush_log_at_trx_commit=1` + `sync_binlog=1`）是金融级持久性的标配，代价是每次提交两次 fsync，靠组提交摊薄。

**实践/追问**：追问「写 redo 为什么比写数据页快？」期望答案：redo 是顺序追加写，数据页是随机写；WAL 把随机写转成顺序写，组提交进一步摊薄 fsync 成本。

---

## 2. 三种读问题与四个隔离级别

### 2.1 三种读问题：定义与交错示例

**结论**：三种读问题都是「并发写导致读结果变化」，区别在变化的是什么：脏读读到**未提交**的数据；不可重复读是**同一行的值**变了（侧重 UPDATE/DELETE）；幻读是**同一范围的行数**变了（侧重 INSERT）。

建表（下文示例通用）：

```sql
CREATE TABLE account (
  id INT PRIMARY KEY,
  name VARCHAR(32),
  balance INT NOT NULL
) ENGINE=InnoDB;
INSERT INTO account VALUES (1,'alice',100),(2,'bob',100),(3,'carol',100);
```

**① 脏读**：T1 读到 T2 修改但尚未提交的数据；T2 回滚后，T1 读到的就是从未存在过的「脏」数据。

```sql
-- T1（RU）                          -- T2
SET SESSION transaction_isolation='READ-UNCOMMITTED';
BEGIN;
                                    BEGIN;
                                    UPDATE account SET balance=balance-50 WHERE id=1;
SELECT balance FROM account WHERE id=1;
-- 50：读到了 T2 未提交的修改
                                    ROLLBACK;
-- T1 基于 50 做的后续业务判断全部错误
```

**② 不可重复读**：T1 两次读同一行，中间 T2 提交了 UPDATE，两次值不同。

```sql
-- T1（RC）                          -- T2
SET SESSION transaction_isolation='READ-COMMITTED';
BEGIN;
SELECT balance FROM account WHERE id=1;  -- 100
                                    BEGIN;
                                    UPDATE account SET balance=50 WHERE id=1;
                                    COMMIT;
SELECT balance FROM account WHERE id=1;  -- 50，两次读不一致
```

**③ 幻读**：T1 两次读同一范围，中间 T2 提交了 INSERT，第二次多出「幻影」行。

```sql
-- T1（RC）                          -- T2
BEGIN;
SELECT COUNT(*) FROM account WHERE balance>=100;  -- 3
                                    BEGIN;
                                    INSERT INTO account VALUES (4,'dave',200);
                                    COMMIT;
SELECT COUNT(*) FROM account WHERE balance>=100;  -- 4，多了一行
```

**边界辨析**：不可重复读侧重**已有行的值被改**，幻读侧重**范围内行的新增/删除**。SQL 标准对幻读的定义是「同一查询两次执行返回不同的行集合」，InnoDB 官方 Phantom Rows 一节正是这个口径。

### 2.2 SQL 标准 vs InnoDB 实现

**结论**：SQL:1992 标准用「允许哪些读问题」定义四个隔离级别；InnoDB 实现了全部四级，但 **RR 比标准更强**——标准允许 RR 幻读，InnoDB 用 MVCC + next-key lock 在很大程度上避免了它。

| 隔离级别 | 脏读 | 不可重复读 | 幻读（SQL 标准） | 幻读（InnoDB 实现） |
| --- | --- | --- | --- | --- |
| READ UNCOMMITTED | 可能 | 可能 | 可能 | 可能 |
| READ COMMITTED | 否 | 可能 | 可能 | 可能（间隙锁仅用于外键/重复键检查） |
| REPEATABLE READ | 否 | 否 | **可能** | 快照读：无（MVCC）；当前读：基本无（next-key lock）；混用有边界（3.5） |
| SERIALIZABLE | 否 | 否 | 否 | 无（普通 SELECT 隐式转 FOR SHARE） |

**机制**：InnoDB 的 RR 做了两件事：

- 快照读：同一事务所有一致性读共享第一次读建立的 ReadView（官方原文 "Consistent reads within the same transaction read the snapshot established by the first read"），新插入的行对旧快照不可见 → 无幻读；
- 当前读：用 next-key lock（记录锁 + 前序间隙锁）锁住扫描范围，别的事务无法往间隙里插入 → 无幻读。官方 Phantom Rows 一节的例子：`SELECT * FROM child WHERE id > 100 FOR UPDATE` 不仅锁 id=102 的记录，还锁 102 之后的间隙，阻止插入 id=101。

**边界/代价**：「基本」不是「完全」——快照读与当前读混用的边界见 3.5；next-key lock 的代价是并发下降、死锁增多（第 4 节）。

**实践/追问**：被问「RR 解决幻读了吗」，要分快照读/当前读两条路径答，再补混用边界，不要一句话答「解决了」或「没解决」。期望答案见第 9 节 Q3。

### 2.3 四个级别的行为细节

| 级别 | 读行为 | 锁行为 | 典型场景 |
| --- | --- | --- | --- |
| RU | 读最新版本（可能未提交），不加锁 | 其余同 RC | 生产几乎不用；仅容忍脏数据的粗略统计 |
| RC | 每条语句新建快照 | 只锁匹配行，非匹配行提前释放；间隙锁仅外键/重复键检查 | 互联网 OLTP 主流（第 4 节） |
| RR（默认） | 共享首次读的快照 | 当前读用 next-key lock；唯一索引等值命中退化为记录锁 | 需要事务内一致读（对账、报表） |
| Serializable | 普通 SELECT 转 FOR SHARE（autocommit 关闭时） | 读也加 S 锁，读写互相阻塞 | XA、并发问题排查（官方定位） |

两个容易忽略的官方细节：

- RU「其余行为与 READ COMMITTED 相同」——它不是完全独立的实现，只是读时不做可见性过滤；
- Serializable 的转换有 **autocommit 例外**：autocommit=1 时单条 SELECT 自成只读事务，可以用一致性读完成串行化，不必加锁。源码证据是 `ha_innodb.cc#ha_innobase::external_lock` 中的锁类型对照表注释（note [3]）。

### 2.4 Serializable：退化为纯锁

**结论**：Serializable 不是「更聪明的 RR」，而是**放弃 MVCC 读路径、把所有读退化成加锁读**，并发最低，只用于特殊场景。

**机制**（源码，`ha_innodb.cc#ha_innobase::external_lock`，8.0 分支）：

```cpp
} else if (trx->isolation_level == TRX_ISO_SERIALIZABLE &&
           m_prebuilt->select_lock_type == LOCK_NONE &&
           thd_test_options(thd, OPTION_NOT_AUTOCOMMIT | OPTION_BEGIN)) {
  m_prebuilt->select_lock_type = LOCK_S;
  m_stored_select_lock_type = LOCK_S;
}
```

即：Serializable + 显式事务（autocommit 关闭或 BEGIN）下，普通 SELECT 的 `LOCK_NONE` 被改写成 `LOCK_S`，等价于 `SELECT ... FOR SHARE`。官方口径一致："InnoDB implicitly converts all plain SELECT statements to SELECT ... FOR SHARE if autocommit is disabled."

**边界/代价**：

- 读加 S 锁，与写 X 锁冲突 → 读阻塞写、写阻塞读，并发接近串行；
- 死锁概率显著上升（读锁也参与等待图）；
- 官方定位很明确："used mainly in specialized situations, such as with XA transactions and for troubleshooting issues with concurrency and deadlocks"。

**实践/追问**：不要用 Serializable「解决业务并发问题」——正确做法是业务关键路径显式加锁（FOR UPDATE）或乐观锁，其余读保持 RC/RR。追问「为什么官方 XA 文档建议 Serializable？」期望答案：分布式事务对读一致性要求更高，RR 的快照读可能读旧版本导致错误决策（官方原文 "REPEATABLE READ may not be sufficient for distributed transactions"），见 7.2。

---

## 3. 快照读 vs 当前读：RR 幻读的两条路径

### 3.1 分类表

**结论**：InnoDB 的读分两种——**快照读读 ReadView 可见的历史版本、不加锁；当前读读最新已提交版本、加锁**。所有 DML 都是当前读。

| 语句 | 读类型 | 读到的版本 | 锁 |
| --- | --- | --- | --- |
| 普通 SELECT | 快照读 | ReadView 可见版本 | 无 |
| SELECT ... FOR UPDATE | 当前读 | 最新已提交 | X 锁（记录/间隙/next-key） |
| SELECT ... FOR SHARE | 当前读 | 最新已提交 | S 锁 |
| INSERT / UPDATE / DELETE | 当前读 | 最新已提交 | X 锁（隐式锁，冲突时转显式） |

两个补充口径（均出自官方 Consistent Nonlocking Reads 一节）：

- `INSERT INTO ... SELECT`、`UPDATE ... (SELECT)`、`CREATE TABLE ... SELECT` 的 SELECT 部分默认用**更强的锁**，行为类似 RC（每次读新建快照）；想要非锁定读，需显式把隔离级别设为 RU/RC。
- INSERT/UPDATE 的「隐式锁」：行上的事务 ID 本身就是锁，只有别的事务来冲突时才转换为显式锁（`lock0lock.cc#lock_rec_convert_impl_to_expl`），这是减少锁内存的优化。

### 3.2 ReadView 生成时机：RR 与 RC 的本质差异

**结论**：**RR 在第一次快照读时生成 ReadView 并全程复用；RC 每条语句都新建**。BEGIN 本身不生成 ReadView。

**机制**（源码证据）：

- 分配入口 `trx0trx.cc#trx_assign_read_view`，函数注释直接写明："All the consistent reads within the same transaction will get the same read view, which is created when this function is first called for a new started transaction." 实现只有一个判断：`!MVCC::is_view_active(trx->read_view)` 时才 `view_open`。
- RC 的「每条语句新建」靠**语句结束时关闭旧视图**实现：`ha_innodb.cc#ha_innobase::store_lock` 与 `external_lock`（F_UNLCK 分支）都有：

```cpp
if (trx->isolation_level <= TRX_ISO_READ_COMMITTED &&
    MVCC::is_view_active(trx->read_view)) {
  /* At low transaction isolation levels we let
  each consistent read set its own snapshot */
  trx_sys->mvcc->view_close(trx->read_view, true);
}
```

- 于是下一次快照读发现视图未激活，重新 `view_open` → 拿到新快照；RR 不关闭，全程复用。
- `START TRANSACTION WITH CONSISTENT SNAPSHOT` 把生成时机提前到事务开始（等价于 BEGIN 后立刻 SELECT 一次）；**仅 RR 下有效**，其他级别忽略并产生 warning（官方 START TRANSACTION 一节原文）。

ReadView 四要素（`m_ids`、`m_up_limit_id`、`m_low_limit_id`、`m_creator_trx_id`）与可见性算法在 [MVCC 与 ReadView](mvcc-and-readview.md) 展开，这里只给结论：`read0types.h#ReadView::changes_visible` 判定「修改该版本的事务在快照生成前已提交 → 可见；仍活跃或更晚开始 → 沿 undo 链找更旧版本；自己改的永远可见」。

**边界/代价**：

- RR 的「第一次读」指第一次**快照读**，不是第一条语句：事务里先 UPDATE 再 SELECT，ReadView 在那次 SELECT 才生成，能看到它之前别人已提交的修改（自己的修改则始终可见）。
- BEGIN 只标记事务开始，只读事务甚至不会立即分配事务 ID（首次写入才分配，`trx0trx.cc#trx_start_low`）——「开事务就有快照」是常见误解。
- RC 每条语句新快照意味着「事务内读结果可能变化」，这是不可重复读的来源，不是 bug。

**实践/追问**：追问「BEGIN 会生成快照吗？」期望答案：不会；ReadView 在第一次快照读生成，`WITH CONSISTENT SNAPSHOT` 可提前，且仅 RR 有效。

### 3.3 RR 怎么防幻读：两条路径

**结论**：RR 防幻读必须分两条路径答——**快照读靠 MVCC（新行不可见），当前读靠 next-key lock（新行插不进来）**。

**机制**：

- 快照读路径：T2 的 INSERT 在 T1 的 ReadView 生成之后提交，新行的 `DB_TRX_ID` ≥ ReadView 的 `m_low_limit_id`，`changes_visible` 判不可见 → T1 无论读多少遍行数都不变。
- 当前读路径：`SELECT ... FOR UPDATE` 扫描范围时加 next-key 锁。next-key lock = 记录锁 + 该记录之前的间隙锁；间隙锁之间互相兼容，但阻塞 INSERT（插入意向锁与间隙锁冲突）。锁模式决策在 `lock0lock.cc#lock_rec_lock_slow`（LOCK_ORDINARY / LOCK_GAP / LOCK_REC_NOT_GAP 三种模式）。
- 退化规则（官方隔离级别页）：**唯一索引 + 等值命中**只锁记录本身、不加间隙锁；其他扫描（范围、非唯一索引、无索引）用间隙/next-key 锁。

**可运行演示**（RR，两个会话）：

```sql
-- T1                                -- T2
BEGIN;
SELECT * FROM account WHERE id>2 FOR UPDATE;
-- 锁住 (2,3] 与 (3,+∞)（含 supremum 间隙）
                                    BEGIN;
                                    INSERT INTO account VALUES (4,'dave',200);
                                    -- 阻塞！插入意向锁与间隙锁冲突
SELECT * FROM account WHERE id>2 FOR UPDATE;
-- 仍只有 carol 一行，无幻读
                                    -- T1 COMMIT 后，T2 的 INSERT 才完成
```

**边界/代价**：

- 间隙锁只阻塞 INSERT，不阻塞对已有行的读或更新；间隙锁互相兼容（两个事务可同时持有同一间隙的间隙锁），这是死锁高发点（见 [锁与死锁](locking-and-deadlock.md)）；
- RC 关闭间隙锁（`trx0trx.h#skip_gap_locks`：RU/RC 返回 true），仅外键约束检查与重复键检查保留 → RC 下幻读回归，这是换并发的代价。

### 3.4 经典问题：「SELECT 看不到，但 UPDATE 能影响」

**结论**：这不是 bug，而是**快照读与当前读看到不同版本**的必然结果。官方文档专门给了这个例子并提出警告。

**机制**：官方 Consistent Nonlocking Reads 一节原文："The snapshot of the database state applies to SELECT statements within a transaction, not necessarily to DML statements... a DELETE or UPDATE statement issued from another concurrent REPEATABLE READ transaction could affect those just-committed rows, even though the session could not query them."

可运行复现（RR）：

```sql
-- T1                                -- T2
BEGIN;
SELECT COUNT(*) FROM account WHERE balance=200;
-- 0（ReadView 在此生成）
                                    BEGIN;
                                    INSERT INTO account VALUES (4,'dave',200);
                                    COMMIT;
SELECT COUNT(*) FROM account WHERE balance=200;
-- 仍是 0：快照读看不到 dave
UPDATE account SET balance=balance+1 WHERE balance=200;
-- Rows matched: 1！当前读看到了 dave 并修改了它
SELECT COUNT(*) FROM account WHERE balance=201;
-- 1：自己的修改对自己始终可见
```

三个关键点：

1. UPDATE 是当前读，读最新已提交版本，所以能「看到」dave；
2. T1 修改 dave 后，该行最新版本的修改者是 T1 自己，`changes_visible` 对 `creator_trx_id` 恒判可见 → 后续快照读能看到它；
3. 因此官方警告：**RR 事务里不要混用锁定语句与普通 SELECT**（"It is not recommended to mix locking statements ... with non-locking SELECT statements in a single REPEATABLE READ transaction"），两者看到的是不一致的数据库状态，"inconsistent with each other and difficult to parse"。

**实践/追问**：工程规约由此而来——同一事务里要么全快照读（纯报表），要么关键读全部当前读（加 FOR UPDATE），不要混。追问「为什么 UPDATE 之后又能看到了？」期望答案：自己的修改对自己的快照永远可见（creator_trx_id 判断）。

### 3.5 RR 并非完全无幻读：混用边界

**结论**：RR 的「无幻读」有前提——**同一条读路径**。快照读与当前读混用时会出现「类幻读」：之前读不到的行，被自己修改后变得可读。

**机制**：3.4 的演示就是反例——业务视角下 T1 先 COUNT=0，最后 COUNT(balance=201)=1，「多出来一行」，这行是别的事务插入的，只是经由「当前读修改」这座桥变得可见。严格说这不是 SQL 标准定义的幻读（标准指同一查询两次返回不同行集），但业务效果等价。

另一个更直接的组合：

```sql
-- T1（RR）                          -- T2
BEGIN;
SELECT COUNT(*) FROM account WHERE balance>=100;  -- 3，快照读
                                    INSERT INTO account VALUES (5,'eve',300); COMMIT;
SELECT COUNT(*) FROM account WHERE balance>=100 FOR UPDATE;
-- 4！当前读看到了 eve，锁定读里出现「幻影」
```

**边界/代价**：

- 想彻底消除这类边界，要么 Serializable（所有读都是锁定读，单一路径），要么事务内统一当前读；
- 这也是官方 XA 文档建议 Serializable 的原因：分布式决策不能容忍「读旧版本、写新版本」。

**实践/追问**：被问「InnoDB RR 完全解决幻读了吗」，标准答案是三句话：快照读没有（MVCC）、当前读基本没有（next-key lock）、混用有边界（官方不建议混用）。

---

## 4. 为什么很多互联网公司用 RC

### 4.1 结论与三个理由

**结论**：InnoDB 默认 RR，但很多互联网公司的 OLTP 库设为 RC。三个理由：**间隙锁少 → 并发更高、死锁更少；非匹配行提前释放锁；row 格式 binlog 让 RC 变得安全**。

| 维度 | RR | RC |
| --- | --- | --- |
| 间隙锁 | 当前读默认加 next-key/间隙锁 | 仅外键/重复键检查保留间隙锁 |
| 非匹配行锁 | 持有到事务结束 | WHERE 评估后即释放 |
| 死锁概率 | 更高（间隙锁兼容 + 插入意向锁冲突） | 更低（官方原文 "greatly reduces the probability of deadlocks"） |
| 读一致性 | 事务内可重复读 | 每条语句可能变化 |
| binlog 要求 | 无限制 | 必须 row（MIXED 自动转 row） |

### 4.2 机制一：只锁匹配行

官方隔离级别页给了完整对比例子（表 t 无索引，5 行）：

```sql
CREATE TABLE t (a INT NOT NULL, b INT) ENGINE=InnoDB;
INSERT INTO t VALUES (1,2),(2,3),(3,2),(4,3),(5,2);
-- Session A: UPDATE t SET b=5 WHERE b=3;
-- Session B: UPDATE t SET b=4 WHERE b=2;
```

| 步骤 | RR | RC |
| --- | --- | --- |
| A 扫描全表 | 对 5 行全部加 x 锁并持有（无索引，扫描锁全表） | 逐行加 x 锁，**非匹配行立即释放**（只持有 b=3 的行） |
| B 执行 | 在第一行就阻塞，等 A 提交或回滚 | 只在 b=2 的行上冲突，其余行自由通过 |

源码开关：`trx0trx.h#releases_non_matching_rows()` 对 RU/RC 返回 true。注意官方补充：**如果 WHERE 走了索引，只按索引条件锁行**——「释放非匹配行」的优化主要惠及全表扫描/非索引条件的场景。

### 4.3 机制二：semi-consistent read（半一致读）

**结论**：RC 下 UPDATE 遇到被别的事务锁住的行，不直接等锁，而是先读**最新已提交版本**做 WHERE 评估——不匹配就跳过，匹配才重新读行并加锁（或等锁）。这进一步减少了锁等待。

**机制**：开关是 `trx0trx.h#allow_semi_consistent()`（仅 RU/RC 为 true）；完整源码链与加锁传参细节（含 SELECT_SKIP_LOCKED）见 [锁与死锁](locking-and-deadlock.md) §3.4，此处不复述。

**边界/代价**：

- 官方口径针对 UPDATE（"For UPDATE statements, if a row is already locked"）；
- 评估用的「最新已提交版本」与最终加锁时读到的版本可能不同（期间别的事务又提交了），所以加锁后仍要以最新版本重新评估 WHERE——semi-consistent read 只是「快速跳过」优化，不改变正确性；
- RR 没有这个优化：遇到锁就等（或用 8.0 的 NOWAIT/SKIP LOCKED 语法显式处理）。

**实践/追问**：追问「RC 为什么能跳过被锁的行？」期望答案：semi-consistent read 先用最新已提交版本评估 WHERE，不匹配的行根本不需要锁；RR 必须先锁住再评估（且锁持有到事务结束），所以只能等。

### 4.4 机制三：row binlog 让 RC 安全

**结论**：RC 历史上「不安全」的根源是 **statement 格式 binlog**：语句按提交顺序重放，而 RC 下语句的执行顺序与提交顺序可能交错，导致主从数据不一致；row 格式记录行镜像、与执行顺序无关，RC 才变得安全。

**机制**：

- statement 格式下 binlog 记录 SQL 语句，从库按 binlog 顺序（提交顺序）重放。RR 的间隙锁保证了范围写入的串行化，语句重放结果与主库一致；RC 没有间隙锁，两个 UPDATE 可能「执行交错、提交有序」，从库按提交顺序重放会得到不同结果。
- 因此 InnoDB 的硬性约束：RC/RU 必须用 row 格式 binlog。官方原文："Only row-based binary logging is supported with the READ COMMITTED isolation level. If you use READ COMMITTED with binlog_format=MIXED, the server automatically uses row-based logging."
- STATEMENT 格式下对 InnoDB 表执行 DML 会直接报错（`ER_BINLOG_ROW_MODE_AND_STMT_ENGINE`，share/messages_to_clients.txt）："Cannot execute statement: impossible to write to binary log since BINLOG_FORMAT = STATEMENT and at least one table uses a storage engine limited to row-based logging"，InnoDB 追加说明 "InnoDB is limited to row-logging when transaction isolation level is READ COMMITTED or READ UNCOMMITTED"（ha_innodb.cc）。
- 5.7 时代的 `innodb_locks_unsafe_for_binlog` 开关（让 RR 表现出 RC 行为）在 8.0 已移除——8.0 源码中已无此变量。

**边界/代价**：RC 的代价是放弃事务内可重复读。业务兜底手段：关键读加 FOR UPDATE（当前读）、乐观锁（version 字段 CAS）、唯一约束兜底。不要指望隔离级别替你解决业务并发。

### 4.5 选型表

| 场景 | 建议 | 理由 |
| --- | --- | --- |
| 互联网 OLTP、高并发短事务 | RC + row binlog | 间隙锁少、死锁少、吞吐高 |
| 对账/报表等需要事务内一致读 | RR（或显式快照） | 可重复读、快照一致 |
| 分布式 XA 事务 | Serializable（官方建议） | 决策不能容忍旧版本 |
| 排查并发/死锁问题 | 临时 Serializable | 单一路径最容易推理 |
| 容忍脏数据的粗略统计 | RU | 生产几乎不用 |

**实践/追问**：追问「从 RR 切 RC 要注意什么？」期望答案：① binlog 必须 row；② 排查依赖事务内可重复读的业务代码（先读后写模式要加 FOR UPDATE 或乐观锁）；③ 间隙锁减少会改变死锁模式，压测回归；④ 外键/重复键检查仍有间隙锁，不是完全无间隙锁。

---

## 5. 事务控制语句与作用域

### 5.1 autocommit 与显式事务

**结论**：MySQL 默认 autocommit=1，每条语句自成事务；显式事务有三个入口：`BEGIN` / `START TRANSACTION` / `SET autocommit=0`。

```sql
SET autocommit=0;      -- 后续语句都在同一事务里，直到 COMMIT/ROLLBACK
BEGIN;                 -- 显式开启（会隐式提交上一个事务）
START TRANSACTION;     -- 同 BEGIN，可带修饰符
START TRANSACTION WITH CONSISTENT SNAPSHOT;  -- 立即生成 ReadView（仅 RR 有效）
START TRANSACTION READ ONLY;   -- 只读事务，引擎可做优化
COMMIT;                -- 提交
ROLLBACK;              -- 回滚
COMMIT AND CHAIN;      -- 提交后立即开启新事务（继承隔离级别与访问模式）
```

要点：

- `WITH CONSISTENT SNAPSHOT` 等价于「START TRANSACTION + 立刻 SELECT 一次」，**仅 RR 下有效**，其他级别忽略并产生 warning（官方原文）；
- 事务不能嵌套：`BEGIN` 会隐式提交当前事务（官方隐式提交页原文 "Transactions cannot be nested"）；
- `SET autocommit=1`（当前值不为 1 时）也触发隐式提交。

### 5.2 SAVEPOINT：部分回滚

```sql
BEGIN;
UPDATE account SET balance=balance-50 WHERE id=1;
SAVEPOINT sp1;
UPDATE account SET balance=balance-30 WHERE id=2;
ROLLBACK TO SAVEPOINT sp1;   -- 只撤销 id=2 的修改，id=1 的保留
RELEASE SAVEPOINT sp1;       -- 删除保存点（不影响已做的修改）
COMMIT;                      -- id=1 的 -50 生效
```

**机制**：`trx0roll.cc#trx_rollback_to_savepoint_for_mysql` → `trx_rollback_to_savepoint`，只弹出保存点之后的 undo。每个保存点记录当时的 `undo_no` 边界，回滚就是「反向执行到该边界」。

**边界**（官方 SAVEPOINT 一节，面试易漏）：

- `ROLLBACK TO SAVEPOINT` **不释放保存点之后已获得的行锁**（官方原文 "InnoDB does not release the row locks that were stored in memory after the savepoint"）；例外是新插入的行——它的锁由行上的事务 ID 承载（隐式锁），随 undo 一起释放；
- 晚于目标保存点创建的保存点会被删除；
- 这是 Spring `NESTED` 传播行为的物理基础：一个物理事务 + savepoint，见 [Spring 事务详解](../backend/java/spring/transaction.md)。

### 5.3 隐式提交：DDL 是事务终结者

**结论**：某些语句会在执行前（及执行后）自动 COMMIT 当前事务，最典型的是 DDL。在事务里写 DDL = 事务被悄悄结束。

| 类别 | 语句 | 备注 |
| --- | --- | --- |
| DDL | ALTER/CREATE/DROP TABLE/INDEX/VIEW/...、TRUNCATE TABLE、RENAME TABLE | 最常见的坑 |
| mysql 系统表操作 | CREATE USER、GRANT、REVOKE、SET PASSWORD 等 | 权限语句也隐式提交 |
| 事务控制 | BEGIN、START TRANSACTION、LOCK TABLES、UNLOCK TABLES、SET autocommit=1 | BEGIN 隐式提交上一个事务 |
| 管理语句 | ANALYZE/CHECK/OPTIMIZE/REPAIR TABLE、FLUSH 等 | |
| 复制控制 | START/STOP REPLICA、CHANGE REPLICATION SOURCE TO 等 | |
| LOAD DATA | 仅 NDB 引擎触发 | InnoDB 不触发 |

两个例外（官方明确）：

- `CREATE TEMPORARY TABLE` / `DROP TEMPORARY TABLE` 不触发隐式提交，但**也无法回滚**（1.2 的原子性边界）；对临时表的其他操作（ALTER、CREATE INDEX）仍触发提交；
- `CREATE TABLE ... SELECT` 对非临时表在执行前后都触发隐式提交。

**实践**：永远不要把 DDL 和 DML 放进同一事务；在线 DDL 见 [DDL 与 Online Schema Change](ddl-and-online-schema-change.md)。

### 5.4 SET TRANSACTION：三种作用域

```sql
SET GLOBAL TRANSACTION ISOLATION LEVEL READ COMMITTED;   -- 全局
SET SESSION TRANSACTION ISOLATION LEVEL READ COMMITTED;  -- 会话
SET TRANSACTION ISOLATION LEVEL READ COMMITTED;          -- 仅下一个事务
```

| 语法 | 作用域 | 生效时机 | 事务内可执行 |
| --- | --- | --- | --- |
| SET GLOBAL TRANSACTION ... | 所有**后续新建**会话 | 已有会话不受影响 | 可（不影响当前） |
| SET SESSION TRANSACTION ... | 本会话后续所有事务 | 下一个事务起 | 可（不影响当前事务） |
| SET TRANSACTION ...（无修饰） | 本会话**下一个**事务 | 执行完恢复会话值 | **不可**，报错 1568 |

补充口径：

- 修改全局特性需要 `CONNECTION_ADMIN`（或已废弃的 SUPER）权限；
- 等价变量写法：`SET SESSION transaction_isolation='READ-COMMITTED'`；注意 `SET @@transaction_isolation=...` 是**下一个事务**作用域（官方对照表 Table 15.10）；
- 启动配置：`--transaction-isolation=READ-COMMITTED`（用连字符格式）；
- 查询：`SELECT @@GLOBAL.transaction_isolation, @@SESSION.transaction_isolation;`
- Spring 的 `@Transactional(isolation=...)` 本质是在连接上透传隔离级别，隔离的实现者是数据库，见 [Spring 事务详解](../backend/java/spring/transaction.md)。

### 5.5 事务全流程图

```mermaid
flowchart TD
    A["BEGIN / START TRANSACTION<br/>标记事务开始（只读事务不立即分配 trx id）"] --> B["第一次快照读<br/>trx_assign_read_view → MVCC::view_open<br/>生成 ReadView（RR 复用 / RC 每语句新建）"]
    B --> C["DML：INSERT / UPDATE / DELETE<br/>当前读 + 加锁（lock0lock.cc）<br/>写 undo log（旧版本）+ redo log（页修改）"]
    C --> D{"COMMIT 还是 ROLLBACK？"}
    D -- ROLLBACK --> E["trx0roll.cc#trx_rollback_for_mysql<br/>逆序弹出 undo，逻辑回滚"]
    D -- COMMIT --> F["内部 XA 两阶段提交（开启 binlog 时）<br/>InnoDB prepare → 写 binlog + fsync → InnoDB commit<br/>trx0trx.cc#trx_commit_low"]
    F --> G["释放锁，事务状态 COMMITTED_IN_MEMORY<br/>脏页由 buffer pool 异步刷盘"]
    G --> H["后台 purge（trx0purge.cc#trx_purge）<br/>按最老活跃 ReadView 推进<br/>清理不再需要的 undo"]
    E --> H
```

---

## 6. 长事务：危害、识别与治理

### 6.1 危害链

**结论**：长事务的危害不是「自己慢」，而是**占住了别人需要的资源**：ReadView 卡住 purge、行锁阻塞并发写、大事务 binlog 放大复制延迟、连接被长期占用。

| 危害 | 机制 | 后果 |
| --- | --- | --- |
| undo 无法 purge | purge 只能清理「所有活跃 ReadView 都不再需要」的 undo，长事务的 ReadView 卡住边界 | history list 膨胀 → undo 表空间膨胀；版本链变长拖慢读 |
| 长时间持锁 | 当前读的锁持有到事务结束 | 阻塞、锁等待超时、死锁概率上升 |
| 复制延迟 | 大事务 binlog 大，从库单事务回放不可拆分 | 主从延迟突增，读流量读到旧数据 |
| 连接占用 | 事务绑定连接 | 连接池耗尽，新请求被拒 |
| 回滚代价 | 逻辑回滚与修改量成正比 | kill 后可能等得比执行还久 |

### 6.2 机制：purge 被最老 ReadView 卡住

`trx0purge.cc#trx_purge` 每轮把系统最老的活跃视图克隆为 purge 边界（`trx_sys->mvcc->clone_oldest_view(&purge_sys->view)`）：比这个边界新的 undo 版本可能仍被某个事务需要，不能清理。因此：

- **只读长事务同样有害**——它不改数据，但它的 ReadView 让 undo 无法回收；
- 官方 purge 配置页给出 `innodb_max_purge_lag`（history list 超阈值时延迟 DML）与 `innodb_purge_threads`（purge 线程数）作为缓解参数，但都是治标，根因仍是长事务本身。

### 6.3 识别：可运行 SQL

```sql
-- 找出运行超过 60 秒的事务
SELECT trx_mysql_thread_id AS conn_id,
       trx_started,
       TIMESTAMPDIFF(SECOND, trx_started, NOW()) AS duration_s,
       trx_state, trx_rows_modified, trx_rows_locked,
       trx_isolation_level, trx_query
FROM information_schema.innodb_trx
WHERE TIMESTAMPDIFF(SECOND, trx_started, NOW()) > 60
ORDER BY trx_started;

-- 确认后 kill 连接（trx_mysql_thread_id 即 processlist ID）
KILL <conn_id>;
```

辅助观察：

- `SHOW ENGINE INNODB STATUS` 的 TRANSACTIONS 段有 `History list length` 一行：持续上涨说明 purge 跟不上；
- `trx_state=RUNNING` 但 `trx_query=NULL`：事务开着但当前没在执行语句——典型的「应用忘记提交 / 在等 RPC」，最隐蔽；
- `trx_rows_modified` 很大：大写入事务，kill 前要评估回滚耗时。

### 6.4 治理

| 层面 | 手段 |
| --- | --- |
| 应用 | 缩小事务边界：RPC/MQ/文件 IO 移出事务；大批量拆分提交；设置事务超时（如 Spring `@Transactional(timeout)`） |
| 数据库 | `innodb_lock_wait_timeout`（行锁等待，默认 50s）防止无限等待；对 innodb_trx 时长建监控告警 |
| 架构 | 只读查询走从库（注意复制延迟）；报表类长查询与 OLTP 隔离 |
| 应急 | kill 长事务；大写入事务 kill 前评估回滚代价 |

系统排障方法见 [性能排障](performance-troubleshooting.md)，版本链与 purge 细节见 [MVCC 与 ReadView](mvcc-and-readview.md)，应用侧大事务治理见 [Spring 事务详解](../backend/java/spring/transaction.md)。

**追问**：「只读长事务为什么也有害？」期望答案：它的 ReadView 卡住 purge 边界，undo 无法回收，history list 膨胀、版本链变长拖慢所有快照读。

---

## 7. XA 事务：内部 XA 与外部 XA

### 7.1 内部 XA：binlog 与引擎的一致性

**结论**：开启 binlog 时，MySQL 把 **binlog 与 InnoDB 当作两个资源管理器**，提交走内部 XA 两阶段提交，保证「两边都有这个事务，或两边都没有」。它对用户透明，8.0 起始终启用。

**机制**（官方 binary log 页原文："In MySQL 8.0, InnoDB support for two-phase commit in XA transactions is always enabled"）：

```mermaid
sequenceDiagram
    participant C as 客户端
    participant S as Server 层 ha_commit_trans
    participant B as binlog MYSQL_BIN_LOG
    participant I as InnoDB trx0trx.cc
    C->>S: COMMIT
    S->>I: prepare（trx_prepare_for_mysql）<br/>redo 写 prepare 标记并落盘
    S->>B: binlog cache 写入文件（flush 阶段）
    B->>B: fsync（sync 阶段，sync_binlog=1）
    Note over B: binlog 落盘 = 提交点
    S->>I: commit（trx_commit_low）<br/>redo 写 commit 标记，释放锁
    S-->>C: OK
```

- `binlog.cc#MYSQL_BIN_LOG::ordered_commit` 把并发提交组织成 flush/sync/commit 三阶段流水线（组提交），摊薄 fsync；
- **崩溃恢复以 binlog 为准**：重启后扫描最后一个 binlog 收集已提交的 XID，InnoDB 中处于 prepared 的事务，binlog 里有则提交、没有则回滚（官方口径）。这解决了历史上「binlog 写了但 InnoDB 没提交，崩溃后主从不一致」的问题；
- 持久性配置：`sync_binlog=1` + `innodb_flush_log_at_trx_commit=1`（双 1）。日志结构与组提交细节见 [redo、undo 与 binlog](redo-undo-and-binlog.md)。

**边界**：内部 XA 只协调单实例内的「binlog + 引擎」，不解决跨实例/跨服务问题——那是外部 XA 与分布式事务的领域。

### 7.2 外部 XA：分布式事务

**结论**：外部 XA 暴露 X/Open DTP 标准的 `XA START/END/PREPARE/COMMIT` 语句，让 MySQL 作为资源管理器（RM）参与外部事务管理器（TM）协调的全局事务。

```sql
XA START 'global_id_1','branch_1';
UPDATE account SET balance=balance-50 WHERE id=1;
XA END 'global_id_1','branch_1';
XA PREPARE 'global_id_1','branch_1';   -- 阶段一：持久化，承诺可提交
-- TM 收集所有分支的 prepare 结果
XA COMMIT 'global_id_1','branch_1';    -- 阶段二：提交
-- 或 XA ROLLBACK；XA RECOVER 查看悬挂的 prepared 事务
```

**机制**：语句实现在 `sql/xa/sql_xa_start.cc#Sql_cmd_xa_start::trans_xa_start`、`sql/xa/sql_xa_prepare.cc#Sql_cmd_xa_prepare::trans_xa_prepare`；InnoDB 侧复用内部 XA 的 prepare/commit 路径（`trx0trx.cc#trx_prepare_for_mysql`）。单分支全局事务可用 1PC 优化（prepare + commit 合并，官方 XA 页）。

**边界/代价**（互联网公司少用原生 XA 的原因）：

- **同步阻塞**：prepare 后锁持有到阶段二完成；TM 故障会让分支悬挂在 prepared 状态，需 `XA RECOVER` 人工处理；
- **性能**：两轮网络交互 + 两次持久化，吞吐显著低于本地事务；
- **隔离级别**：官方建议 "SERIALIZABLE may be preferred ... REPEATABLE READ may not be sufficient for distributed transactions"——快照读可能读旧版本导致错误的全局决策；
- XA ACTIVE 状态下不允许出现触发隐式提交的语句（官方限制）。

跨服务/跨库的方案（Seata AT/TCC、事务消息、Saga）与取舍见 [分布式事务](../distributed-systems/distributed-transactions.md)，此处不复述。

### 7.3 与 Spring @Transactional 的边界

只点映射，机制细节见 [Spring 事务详解](../backend/java/spring/transaction.md)：

- `@Transactional` 本质是连接级 BEGIN/COMMIT/ROLLBACK，**隔离级别透传给数据库**，Spring 不自己实现隔离；
- `NESTED` 传播的物理基础是 SAVEPOINT（5.2），`REQUIRES_NEW` 是两个独立连接/事务；
- 自调用、吞异常、多线程等失效场景是代理层问题，与数据库隔离级别无关——排查时先分清「事务没开起来」还是「隔离级别不符合预期」。

---

## 8. 版本差异：8.0 → 8.4 LTS → 9.x

| 项 | 8.0（本文基线） | 8.4 LTS | 9.x Innovation |
| --- | --- | --- | --- |
| 默认隔离级别 | RR | RR（官方页口径一致） | RR |
| 隔离级别语义 | 如上文 | 无变化（8.4 官方隔离级别页与 8.0 一致） | 无变化 |
| binlog_format | 可用，但 **8.0.34 起 deprecated** | 延续废弃状态，官方建议新复制架构只用 row | 仍存在（trunk sys_vars.cc 核实），废弃趋势不变 |
| RC 的 binlog 要求 | 必须 row | 必须 row | 必须 row |
| innodb_locks_unsafe_for_binlog | 已移除（5.7 时代开关） | 无 | 无 |
| 隔离级别变量 | transaction_isolation（旧名 tx_isolation 在 8.0 移除） | 同 | 同 |

说明：binlog_format 自 8.0.34 起废弃（8.0.34 Release Notes，同批还有 log_bin_trust_function_creators 等），与 [redo、undo 与 binlog](redo-undo-and-binlog.md) §4.2 口径一致；8.4/9.x 口径已对照 8.4 官方文档与 trunk 源码核实；**binlog_format 在 9.x 的具体移除版本未核实**（8.4 文档只说 "subject to removal in a future version"），面试引用时不要给出未经核实的版本号。

---

## 9. 高频追问集

**Q1：ACID 怎么保证？**
期望答案：按映射答——A 靠 undo log（修改前记反向操作，回滚逆序执行，`trx0roll.cc#trx_rollback_for_mysql`）；D 靠 redo log WAL（提交前顺序写日志并 fsync，崩溃重放，`trx0trx.cc#trx_commit_low`）；I 靠 MVCC + 锁（快照读走 ReadView，当前读走记录/间隙锁）；C 是目的，由约束 + AID + 业务逻辑共同保证，不是独立机制。加分点：DDL 不可回滚、临时表的原子性边界。

**Q2：RR 和 RC 怎么选？**
期望答案：互联网高并发 OLTP 选 RC + row binlog——间隙锁少、非匹配行提前释放锁、semi-consistent read 减少锁等待、死锁更少；需要事务内一致读（对账、报表）选 RR。代价：RC 放弃可重复读，先读后写业务要 FOR UPDATE 或乐观锁兜底。历史原因：statement binlog 时代 RC 不安全，row 格式普及后约束解除。

**Q3：RR 怎么解决幻读？**
期望答案：必须分两条路径——快照读：同一事务共享首次读的 ReadView，新行不可见（MVCC）；当前读：next-key lock 锁住扫描范围与间隙，别的事务插不进来（`lock0lock.cc`）。补边界：唯一索引等值命中退化为记录锁；快照读与当前读混用有「类幻读」（select 看不到但 update 能影响），官方不建议混用；彻底消除要 Serializable 或统一当前读。

**Q4：长事务有什么危害？**
期望答案：四条链——① ReadView 卡住 purge → history list 膨胀 → undo 表空间膨胀、版本链变长拖慢读（只读长事务也有害）；② 长时间持锁 → 阻塞/死锁；③ 大事务 binlog → 复制延迟；④ 连接占用 → 连接池耗尽。识别：`information_schema.innodb_trx` 时长查询 + `SHOW ENGINE INNODB STATUS` 的 History list length。治理：缩边界、拆批、超时告警、必要时 kill（评估回滚代价）。

**Q5：当前读和快照读的区别？**
期望答案：快照读是普通 SELECT，读 ReadView 可见的历史版本、不加锁、读不阻塞写；当前读是 SELECT FOR UPDATE/FOR SHARE 与所有 DML，读最新已提交版本并加锁。RR 的 ReadView 首次快照读生成并复用，RC 每语句新建。派生经典现象：select 看不到新提交的行但 update 能影响它，修改后该行对自己的快照变得可见。

**Q6：一致性为什么是目的不是手段？**
期望答案：C 描述「数据库从一个合法状态到另一个合法状态」的结果，InnoDB 没有独立的一致性模块；它由约束（主键/唯一/外键）、AID（原子防做一半、隔离防并发干扰、持久防丢失）与业务逻辑（转账 SQL 的正确性）共同保证。反例：转账写两条独立 autocommit 语句，每条都满足 AD 但钱照样少——业务一致性不能由数据库代劳。

**Q7（加分）：RC 为什么必须 row binlog？**
期望答案：statement 格式按提交顺序重放，RC 无间隙锁可能出现「执行交错、提交有序」的写入，重放结果与主库不一致；row 格式记录行镜像、与顺序无关。官方口径：RC 只支持 row，MIXED 自动转 row，STATEMENT 直接报错。

**Q8（加分）：内部 XA 和外部 XA 的区别？**
期望答案：内部 XA 协调单实例内 binlog 与 InnoDB，8.0 始终启用，崩溃恢复以 binlog 为准；外部 XA 是 X/Open DTP 标准语句，MySQL 作 RM 参与外部 TM 协调的全局事务，同步阻塞、prepare 后持锁，互联网公司少用，多用 Seata/事务消息替代。

---

## 10. 参考资料

官方文档（MySQL 8.0 Reference Manual；本文口径经 Oracle 官方镜像 docs.oracle.com/cd/E17952_01/mysql-8.0-en/ 核验）：

- Transaction Isolation Levels：<https://dev.mysql.com/doc/refman/8.0/en/innodb-transaction-isolation-levels.html>
- Consistent Nonlocking Reads：<https://dev.mysql.com/doc/refman/8.0/en/innodb-consistent-read.html>
- Phantom Rows：<https://dev.mysql.com/doc/refman/8.0/en/innodb-next-key-locking.html>
- SET TRANSACTION Statement：<https://dev.mysql.com/doc/refman/8.0/en/set-transaction.html>
- Statements That Cause an Implicit Commit：<https://dev.mysql.com/doc/refman/8.0/en/implicit-commit.html>
- SAVEPOINT Statements：<https://dev.mysql.com/doc/refman/8.0/en/savepoint.html>
- START TRANSACTION / COMMIT：<https://dev.mysql.com/doc/refman/8.0/en/commit.html>
- XA Transactions：<https://dev.mysql.com/doc/refman/8.0/en/xa.html>
- The Binary Log（内部 XA 与崩溃恢复）：<https://dev.mysql.com/doc/refman/8.0/en/binary-log.html>
- Purge Configuration：<https://dev.mysql.com/doc/refman/8.0/en/innodb-purge-configuration.html>
- INFORMATION_SCHEMA.INNODB_TRX：<https://dev.mysql.com/doc/refman/8.0/en/information-schema-innodb-trx-table.html>
- 8.4 隔离级别（版本对照）：<https://dev.mysql.com/doc/refman/8.4/en/innodb-transaction-isolation-levels.html>
- MySQL 8.0.34 Release Notes（binlog_format 废弃）：<https://dev.mysql.com/doc/relnotes/mysql/8.0/en/news-8-0-34.html>

源码锚点（mysql/mysql-server 仓库 8.0 分支，函数名与行号均已核实）：

| 锚点 | 行号 | 作用 |
| --- | --- | --- |
| trx0trx.cc#trx_start_low | L1303 | 事务启动 |
| trx0trx.cc#trx_assign_read_view | L2318 | ReadView 分配（RR 复用入口） |
| trx0trx.cc#trx_commit_low / trx_commit_in_memory | L2164 / L1962 | 提交路径 |
| trx0trx.cc#trx_prepare_for_mysql | L3133 | XA prepare |
| trx0roll.cc#trx_rollback_for_mysql / trx_rollback_to_savepoint | L269 / L142 | 回滚 / 部分回滚 |
| trx0roll.cc#trx_roll_pop_top_rec_of_trx | L1019 | 逆序弹出 undo |
| read0read.cc#MVCC::view_open / view_close | L529 / L721 | ReadView 打开/关闭 |
| read0types.h#ReadView::changes_visible | L163 | 可见性判断 |
| row0sel.cc#row_search_mvcc | L4420 | 读路径主入口（快照/当前/semi-consistent 分支） |
| row0vers.cc#row_vers_build_for_semi_consistent_read | L1359 | 构造最新已提交版本 |
| lock0lock.cc#lock_rec_lock / lock_rec_lock_slow | L1878 / L1763 | 记录锁请求与等待 |
| lock0lock.cc#lock_clust_rec_read_check_and_lock | L5514 | 当前读加锁检查 |
| lock0lock.cc#lock_rec_convert_impl_to_expl | L5306 | 隐式锁转显式 |
| trx0trx.h#skip_gap_locks / allow_semi_consistent | L1113 / L1126 | RC/RU 行为开关 |
| ha_innodb.cc#ha_innobase::external_lock / store_lock | L18643 / L19467 | Serializable 转换、RC 视图关闭 |
| trx0purge.cc#trx_purge | L2390 | purge 主循环（clone_oldest_view） |
| handler.cc#ha_commit_trans / ha_commit_low | L1608 / L1880 | server 层提交入口 |
| binlog.cc#MYSQL_BIN_LOG::prepare / commit / ordered_commit | L8037 / L8090 / L8855 | 内部 XA 与组提交 |
| sql/xa/sql_xa_start.cc#Sql_cmd_xa_start::trans_xa_start | L52 | 外部 XA START |
| sql/xa/sql_xa_prepare.cc#Sql_cmd_xa_prepare::trans_xa_prepare | L113 | 外部 XA PREPARE |

---

## 附：一页速记

1. **ACID 映射**：A→undo（逻辑回滚），D→redo（WAL），I→MVCC+锁，C 是目的不是手段（约束 + AID + 业务逻辑）。
2. **三种读问题**：脏读=读到未提交；不可重复读=同一行值变（update）；幻读=范围行数变（insert）。
3. **RR 比标准强**：快照读无幻读（MVCC），当前读基本无幻读（next-key lock），混用有边界。
4. **ReadView 时机**：RR 首次快照读生成并复用；RC 每语句新建（语句结束 view_close）；BEGIN 不生成快照；WITH CONSISTENT SNAPSHOT 仅 RR 有效。
5. **快照读 vs 当前读**：普通 SELECT 读旧版本不加锁；FOR UPDATE/FOR SHARE/DML 读最新已提交并加锁。
6. **经典现象**：select 看不到但 update 能影响——当前读读最新版本，修改后对自己快照可见；官方不建议 RR 混用两种读。
7. **RC 三优势**：间隙锁少（仅外键/重复键检查保留）、非匹配行提前释锁、semi-consistent read 跳过被锁行；代价是放弃可重复读、binlog 必须 row。
8. **Serializable**：普通 SELECT 转 FOR SHARE（autocommit 关闭时），退化纯锁，只用于 XA 与排障。
9. **隐式提交**：DDL、权限语句、BEGIN/LOCK TABLES、管理语句；事务不能嵌套；临时表不提交但也不可回滚。
10. **长事务**：ReadView 卡 purge → history list 膨胀；只读长事务也有害；识别用 innodb_trx + History list length。
11. **内部 XA**：binlog + InnoDB 两阶段提交，8.0 始终启用，崩溃恢复以 binlog 为准；双 1 配置。
12. **外部 XA**：MySQL 作 RM、TM 协调，同步阻塞、prepare 后持锁，互联网多用 Seata/事务消息替代。
13. **版本**：8.4/9.x 隔离语义不变；binlog_format 自 8.0.34 起 deprecated，官方建议只用 row。

> 一句话收尾：**隔离级别不是「正确性开关」，而是「并发定价表」——RR 用间隙锁换一致性，RC 用可重复读换吞吐，Serializable 用并发换确定性；你要做的是为业务选对档位，再用显式锁补上档位不覆盖的缝隙。**

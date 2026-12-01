# MVCC 与 ReadView：快照读是怎么实现的

> 一句话概括：InnoDB 的快照读不是「把数据复制一份」，而是「给当前事务一个事务 id 的可见性判据（ReadView），再沿着 undo 版本链把记录回退到那个判据下可见的版本」——读写不阻塞、RC/RR 的差异、幻读的边界、长事务拖垮 undo，全部都能从这一句话推导出来。

预计阅读时间：大约 70 分钟

所属主题：[MySQL 常见面试题总结](summary.md)

版本基线：本文以 MySQL 8.0（InnoDB）为基线，源码锚点统一用「源码文件#函数名」格式（如 `read0types.h#ReadView::changes_visible`），均对照 mysql/mysql-server 仓库 8.0 分支核实。8.4 LTS 中 ReadView 结构与可见性逻辑与 8.0 一致（已核对 8.4 分支）；9.x（trunk）逻辑不变但 `changes_visible` 签名去掉了 `table_name_t` 参数并引入 `Read_view_interface` 基类，差异在第 3.2 节单独注明。隔离级别语义与锁的完整讨论见 [事务与隔离级别](transaction-and-isolation.md) 和 [锁与死锁](locking-and-deadlock.md)，undo/redo 的物理结构见 [redo、undo 与 binlog](redo-undo-and-binlog.md)。

---

## 0. 阅读路线

| 读者 | 建议阅读 | 关注点 |
| --- | --- | --- |
| 初级 / 刚接触 MVCC | 第 1 章、2.1~2.3、3.1、3.3、4.1~4.2 | MVCC 解决什么、隐藏列与版本链长什么样、ReadView 四字段与判断规则、RC/RR 区别 |
| 中级 / 日常开发 | 全部，重点 3.4 数值走读、4.3 交错 SQL、第 5 章、第 6 章 | 能手工推演可见性、能复现「看不到却能更新」、理解二级索引回表 |
| 高级 / 准备面试深挖 | 3.2 源码走读、5.3、6.2、第 7 章、第 9 章 | `changes_visible` 源码、当前读与半一致读、purge 边界、追问应答 |
| 选型 / 架构 | 7.4、第 8 章、第 9 章 | 长事务治理、undo 膨胀预案、MVCC 的能力边界与隔离级别选型 |

目录：

1. MVCC 解决什么：让读和写互不阻塞
2. 三个隐藏列与 undo 版本链
3. ReadView：四个字段与可见性算法
4. RC vs RR：唯一区别是 ReadView 的生成时机
5. 快照读 vs 当前读：为什么「看不到却能更新」
6. 二级索引的 MVCC：PAGE_MAX_TRX_ID 快捷判断
7. purge 与 history list：MVCC 的另一半代价
8. 边界：MVCC 不解决什么
9. 高频追问集
10. 参考资料
- 附：一页速记

---

## 1. MVCC 解决什么：让读和写互不阻塞

**结论**：MVCC（Multi-Version Concurrency Control，多版本并发控制）让「读」不加锁、「写」只锁写的那一行，读操作通过读取历史版本避开正在进行的写，从而把纯锁方案里「读写互斥」的串行点拆掉。它只在 READ COMMITTED（RC）和 REPEATABLE READ（RR）下生效。

**机制**：对比纯锁并发控制（如 SQL Server 默认的读已提交锁方案、InnoDB 的 Serializable）：

| 维度 | 纯锁并发控制 | InnoDB MVCC（RC/RR） |
| --- | --- | --- |
| 普通 SELECT | 加 S 锁，与写锁互斥，可能阻塞 | 快照读，不加任何锁，读 undo 重建的旧版本 |
| 写操作 | 加 X 锁 | 同样加 X 锁（MVCC 不豁免写锁） |
| 读写并发 | 读等写、写等读 | 读不等写：各看各的版本 |
| 写写并发 | 锁互斥 | **仍然锁互斥**（MVCC 不解决写写冲突） |
| 代价 | 锁等待、死锁概率高 | undo 空间、版本链回溯 CPU、purge 压力 |

官方文档对快照读的定义（Consistent Nonlocking Reads）：

> "A consistent read does not set any locks on the tables it accesses, and therefore other sessions are free to modify those tables at the same time a consistent read is being performed on the table."

四个隔离级别下 MVCC 的生效情况：

| 隔离级别 | 普通 SELECT 的行为 | MVCC 是否生效 |
| --- | --- | --- |
| READ UNCOMMITTED | 不做可见性判断，直接读记录当前版本（可能是未提交的） | 不生效（无 ReadView 判断） |
| READ COMMITTED | 快照读，**每条语句**生成新 ReadView | 生效 |
| REPEATABLE READ | 快照读，事务内**第一次**快照读生成 ReadView 后复用 | 生效 |
| SERIALIZABLE | autocommit 关闭时，普通 SELECT 被隐式转成 `SELECT ... FOR SHARE`（加锁当前读） | 退化为加锁读 |

RU 的行为有源码直接佐证，`row0sel.cc#row_search_mvcc` 的非锁定读分支：

```cpp
if (trx->isolation_level == TRX_ISO_READ_UNCOMMITTED) {
  /* Do nothing: we let a non-locking SELECT read the
  latest version of the record */
}
```

即 RU 跳过整个可见性检查，读页上最新记录——可能是别的事务尚未提交的修改（脏读）。Serializable 的退化则是官方文档明说：

> "This level is like REPEATABLE READ, but InnoDB implicitly converts all plain SELECT statements to SELECT ... FOR SHARE if autocommit is disabled."

**边界/代价**：MVCC 只优化「读-写」并发，写-写冲突仍靠记录锁排队（见 [锁与死锁](locking-and-deadlock.md)）；快照读省掉的锁等待，换成了 undo 存储与版本链回溯的开销（第 7、8 章）。

**实践/追问**：面试被问「MVCC 是不是让数据库完全无锁」，期望答案是否定的——写写仍加锁，当前读（`FOR UPDATE`/`FOR SHARE`/DML）仍加锁，MVCC 只让**快照读**无锁。追问方向：哪些语句是快照读、哪些是当前读（第 5 章）。

---

## 2. 三个隐藏列与 undo 版本链

### 2.1 三个隐藏列

**结论**：InnoDB 每行记录除了用户列，还带三个隐藏系统列；其中 `DB_TRX_ID` 和 `DB_ROLL_PTR` 是 MVCC 的全部物质基础，`DB_ROW_ID` 只在没有合适主键时才出现。

官方文档（InnoDB Multi-Versioning）原文：

> "A 6-byte DB_TRX_ID field indicates the transaction identifier for the last transaction that inserted or updated the row. Also, a deletion is treated internally as an update where a special bit in the row is set to mark it as deleted."
>
> "A 7-byte DB_ROLL_PTR field called the roll pointer. The roll pointer points to an undo log record written to the rollback segment."
>
> "A 6-byte DB_ROW_ID field contains a row ID that increases monotonically as new rows are inserted. If InnoDB generates a clustered index automatically, the index contains row ID values."

| 隐藏列 | 大小 | 含义 | 备注 |
| --- | --- | --- | --- |
| `DB_TRX_ID` | 6 字节 | 最近一次插入/更新该行的事务 id | DELETE 也被视为一次更新（置 delete-mark 位） |
| `DB_ROLL_PTR` | 7 字节 | 回滚指针，指向 rollback segment 中的 undo 记录 | 版本链的「next 指针」 |
| `DB_ROW_ID` | 6 字节 | 单调递增的行 id | 仅当无主键且无合适非空唯一索引、InnoDB 自动生成聚簇索引时存在 |

两个容易忽略的细节：

- **DELETE 不物理删行**：只是把 delete-mark 位置 1、更新 `DB_TRX_ID`，物理删除由 purge 异步完成（第 7 章）。所以「删掉的行」在版本链上仍然可见于旧快照。
- **事务 id 是懒分配的**：只读事务不会分配真正的 trx id（为 0），只有第一次写才升级为读写事务并进入全局 id 序列。这解释了为什么 ReadView 的活跃列表里只有读写事务（第 3.2 节）。

### 2.2 insert undo 与 update undo

**结论**：undo 分两类，生命周期完全不同——insert undo 提交后即可丢弃，update undo 必须等到「没有任何快照还需要它」才能被 purge。

官方文档原文：

> "Insert undo logs are needed only in transaction rollback and can be discarded as soon as the transaction commits. Update undo logs are used also in consistent reads, but they can be discarded only after there is no transaction present for which InnoDB has assigned a snapshot that in a consistent read could require the information in the update undo log to build an earlier version of a database row."

| 维度 | insert undo | update undo |
| --- | --- | --- |
| 记录内容 | 插入行的主键（回滚时按主键删掉即可） | 被修改列的旧值（回滚/快照读时重建旧版本） |
| 谁需要它 | 只有本事务回滚 | 本事务回滚 + 其他事务的快照读 |
| 何时可丢弃 | 事务提交后立刻 | 所有可能用到它的 ReadView 都关闭后（purge） |
| 对 MVCC 的意义 | 无（新插入的行对旧快照本来就不可见） | **版本链的载体** |

一个事务最多挂 4 个 undo log（普通表 insert / 普通表 update / 临时表 insert / 临时表 update，见官方 Undo Logs 页）。undo 的物理组织（undo tablespace → rollback segment → undo log segment → undo page）见 [redo、undo 与 binlog](redo-undo-and-binlog.md)。

### 2.3 版本链：一条记录的多版本长什么样

**结论**：每次 UPDATE 把旧值写进一条 update undo，新记录的 `DB_ROLL_PTR` 指向它；undo 记录里又保存着更早的 `DB_ROLL_PTR`，于是同一行在逻辑上串成一条「从新到旧」的版本链。链头永远是聚簇索引里的当前记录。

设记录 id=1 被事务 90 插入、事务 150 和 250 先后更新：

```
聚簇索引页（当前版本）                undo（rollback segment 中）
┌──────────────────────────┐      ┌─────────────────────────┐      ┌─────────────────────────┐
│ id=1, balance=300        │      │ undo: balance=200       │      │ undo: balance=100       │
│ DB_TRX_ID   = 250        │─────▶│ DB_TRX_ID   = 150       │─────▶│ DB_TRX_ID   = 90        │
│ DB_ROLL_PTR ─────────────┼─┐    │ DB_ROLL_PTR ────────────┼─┐    │ DB_ROLL_PTR = NULL      │
└──────────────────────────┘ │    └─────────────────────────┘ │    └─────────────────────────┘
                             └──────────▲─────────────────────┘──────────▲────────────────────
                                   roll ptr 指向                   roll ptr 指向
版本链（从新到旧）：  [250: balance=300] → [150: balance=200] → [90: balance=100]
```

```mermaid
flowchart LR
    A["当前版本<br/>DB_TRX_ID=250<br/>balance=300"] -->|DB_ROLL_PTR| B["undo 版本<br/>DB_TRX_ID=150<br/>balance=200"]
    B -->|DB_ROLL_PTR| C["undo 版本<br/>DB_TRX_ID=90<br/>balance=100"]
    C --> D["NULL（链尾）"]
```

**机制**：快照读拿到当前版本后，用 `DB_TRX_ID` 问 ReadView「这个版本可见吗」；不可见就沿 `DB_ROLL_PTR` 取 undo 重建上一个版本，再问一次，直到找到可见版本或链尾。源码主循环在 `row0vers.cc#row_vers_build_for_consistent_read`：

```cpp
for (;;) {
  ...
  bool purge_sees =
      trx_undo_prev_version_build(rec, mtr, version, index, *offsets, heap,
                                  &prev_version, nullptr, vrow, 0, lob_undo);
  err = (purge_sees) ? DB_SUCCESS : DB_MISSING_HISTORY;
  ...
  trx_id = row_get_rec_trx_id(prev_version, index, *offsets);
  if (view->changes_visible(trx_id, index->table->name)) {
    /* The view already sees this version: we can copy
    it to in_heap and return */
    ...
    break;
  }
  version = prev_version;
}
```

两个出口值得记住：

- 走到链尾仍无可见版本（`prev_version == nullptr`，源码注释 "It was a freshly inserted version"）：说明这行是快照之后才插入的，`*old_vers = nullptr`，上层直接跳过该行——**这就是「快照里不存在这行」的实现**。
- undo 已被 purge 掉、历史缺失：返回 `DB_MISSING_HISTORY`（正常业务不会发生，因为 purge 以「最老活跃 ReadView」为边界，第 7 章）。

**边界/代价**：版本链越长，回溯越贵——一行被热点更新 1 万次，老快照读它就要重建 1 万个中间版本（每次 `mem_heap_create`/释放）。这是「长事务 + 热点行更新」组合特别慢的微观原因。

**实践/追问**：追问「版本链存在哪里」——期望答案：链头在聚簇索引页，其余版本在 undo tablespace 的 rollback segment 里，按需重建、不是常驻内存的完整副本；二级索引记录**没有**这两个隐藏列（第 6 章）。

---

## 3. ReadView：四个字段与可见性算法

### 3.1 四个字段

**结论**：ReadView 是快照读时刻「哪些事务的修改对我不可见」的判据，只有四个核心字段；它不复制任何数据，本质是几个事务 id 加一个有序列表。

| 教学习惯名 | 8.0 源码真实字段名 | 含义 |
| --- | --- | --- |
| `m_ids` | `m_ids`（`ids_t`，有序数组） | 创建 ReadView 时**活跃的读写事务** id 列表（不含创建者自己） |
| `min_trx_id` | `m_up_limit_id` | `m_ids` 中的最小值（低水位：小于它的事务一定已提交） |
| `max_trx_id` | `m_low_limit_id` | 系统**下一个将要分配**的事务 id（高水位：大于等于它的事务一定在快照之后开启） |
| `creator_trx_id` | `m_creator_trx_id` | 创建该 ReadView 的事务 id |

> 命名勘误：大量教程（含部分面试题集）把字段写作 `min_trx_id`/`max_trx_id`/`creator_trx_id`，这是教学简化名。8.0/8.4 源码 `read0types.h` 中的真实名字是 `m_up_limit_id`（低水位）、`m_low_limit_id`（高水位）、`m_creator_trx_id`，且注释明确写着 "high water mark" / "low water mark"。注意 `m_low_limit_id` 反而是「上界」，别被 low/up 的字面方向绕晕。另有一个 `m_low_limit_no` 字段服务于 purge 边界（第 7 章），不参与可见性判断。

三个常见误解先纠正：

1. `max_trx_id` **不是** `m_ids` 里的最大值，而是「下一个将分配的 id」——快照之后才开启的事务 id 都 ≥ 它。
2. `m_ids` 只含**读写**事务：只读事务不分配 trx id，源码字段注释即 "Set of RW transactions that was active when this snapshot was taken"。
3. `m_ids` 是**有序**的，判断「在不在列表里」用 `std::binary_search`，复杂度 `O(log n)` 而不是线性扫描。

### 3.2 源码：字段怎么填、可见性怎么判

**结论**：可见性判断就是 `read0types.h#ReadView::changes_visible`，8.0 中它是类内 inline 函数（**不在** `read0read.cc`——很多资料给的锚点 `read0read.cc#ReadView::changes_visible` 与 8.0 源码不符；`read0read.cc` 里是 `ReadView::prepare` 和 MVCC 管理器）。

8.0 源码逐字（`include/read0types.h`）：

```cpp
[[nodiscard]] bool changes_visible(trx_id_t id,
                                   const table_name_t &name) const {
  ut_ad(id > 0);

  if (id < m_up_limit_id || id == m_creator_trx_id) {
    return (true);
  }

  check_trx_id_sanity(id, name);

  if (id >= m_low_limit_id) {
    return (false);

  } else if (m_ids.empty()) {
    return (true);
  }

  const ids_t::value_type *p = m_ids.data();

  return (!std::binary_search(p, p + m_ids.size(), id));
}
```

字段的填充在 `read0read.cc#ReadView::prepare`（持有 trx_sys 互斥量时执行）：

```cpp
void ReadView::prepare(trx_id_t id) {
  m_creator_trx_id = id;
  m_low_limit_no = trx_get_serialisation_min_trx_no();
  m_low_limit_id = trx_sys_get_next_trx_id_or_no();   // 高水位 = 下一个将分配的 id
  if (!trx_sys->rw_trx_ids.empty()) {
    copy_trx_ids(trx_sys->rw_trx_ids);                // 拷贝活跃读写事务 id，剔除创建者
  } else {
    m_ids.clear();
  }
  /* The first active transaction has the smallest id. */
  m_up_limit_id = !m_ids.empty() ? m_ids.front() : m_low_limit_id;
  ...
}
```

注意 `m_ids` 为空时 `m_up_limit_id = m_low_limit_id`：没有活跃读写事务，意味着「下一个 id 之前的所有事务都已提交」，任何 `id < m_low_limit_id` 的版本直接可见。

**版本归属**（均已核对对应分支源码）：

| 版本 | 位置与签名 | 差异 |
| --- | --- | --- |
| 5.7 | `read0types.h`（`read0read.h` 只含 MVCC 管理器） | 与 8.0 同构 |
| 8.0 / 8.4 LTS | `read0types.h#ReadView::changes_visible(trx_id_t, const table_name_t&)`，inline | `table_name` 参数用于临时表等场景的 sanity check |
| 9.x（trunk，核对时点） | `read0types.h#ReadView::changes_visible(trx_id_t)`，`override` | 引入 `Read_view_interface` 基类；去掉 `table_name_t` 参数；`m_closed` 改为 `std::atomic_bool`。**判断逻辑逐字一致** |

### 3.3 可见性算法逐条

**结论**：拿版本上的 `DB_TRX_ID`（记为 `trx_id`）对照 ReadView，规则按源码顺序只有五条：

| 顺序 | 条件 | 结论 | 直觉解释 |
| --- | --- | --- | --- |
| 1 | `trx_id == creator_trx_id` | **可见** | 自己的修改当然可见 |
| 2 | `trx_id < min_trx_id`（`m_up_limit_id`） | **可见** | 小于最小活跃 id → 生成快照前已提交 |
| 3 | `trx_id >= max_trx_id`（`m_low_limit_id`） | **不可见** | 快照生成之后才开启的事务 |
| 4 | `min <= trx_id < max` 且 `trx_id ∈ m_ids` | **不可见** | 快照生成时还活跃（未提交） |
| 5 | `min <= trx_id < max` 且 `trx_id ∉ m_ids` | **可见** | 生成快照时已提交（只是 id 落在区间内） |

源码把 1、2 合并成第一个 `if`（`id < m_up_limit_id || id == m_creator_trx_id`），4、5 合并成一次二分查找。判断流程：

```mermaid
flowchart TD
    A["取版本的 DB_TRX_ID"] --> B{"trx_id == creator_trx_id<br/>或 trx_id < min_trx_id ?"}
    B -- 是 --> V["可见：返回该版本"]
    B -- 否 --> C{"trx_id >= max_trx_id ?"}
    C -- 是 --> N["不可见：沿 DB_ROLL_PTR<br/>重建上一版本再判"]
    C -- 否 --> D{"m_ids 为空?"}
    D -- 是 --> V
    D -- 否 --> E{"binary_search(m_ids, trx_id)<br/>命中?"}
    E -- 命中（当时未提交） --> N
    E -- 未命中（当时已提交） --> V
    N --> F{"链尾?"}
    F -- 否 --> A
    F -- 是 --> G["该行在快照中不存在，跳过"]
```

### 3.4 完整数值例子：逐步走读

**结论**：把规则落到具体数字上，一次走读就能把「区间内查 m_ids」这条最容易错的规则钉死。

设事务 150 执行第一条快照读时，系统状态为：活跃读写事务 `[100, 150, 200]`，下一个将分配的 id 为 300。则 ReadView 为：

```
creator_trx_id = 150
m_ids          = [100, 200]      （剔除创建者 150）
min_trx_id     = 100             （m_up_limit_id = m_ids.front()）
max_trx_id     = 300             （m_low_limit_id = 下一个将分配的 id）
```

各 `DB_TRX_ID` 的判定：

| 版本 trx_id | 命中规则 | 结果 | 说明 |
| --- | --- | --- | --- |
| 90 | 规则 2：90 < 100 | 可见 | 快照前早已提交 |
| 100 | 规则 4：100 ∈ [100,300) 且在 m_ids | 不可见 | 快照生成时仍未提交 |
| 150 | 规则 1：== creator | 可见 | 自己的修改 |
| 200 | 规则 4：200 ∈ [100,300) 且在 m_ids | 不可见 | 快照生成时仍未提交 |
| 250 | 规则 5：250 ∈ [100,300) 但不在 m_ids | 可见 | id 虽大，但快照生成前已提交 |
| 300 | 规则 3：300 >= 300 | 不可见 | 快照之后才开启 |
| 350 | 规则 3：350 >= 300 | 不可见 | 同上 |

现在把这行记录的版本链接上（2.3 节的链，事务 250 之后又被事务 350 更新）：

```
[350: balance=400] → [250: balance=300] → [150: balance=200] → [90: balance=100]
```

事务 150 的快照读走读：

| 步骤 | 当前版本 trx_id | 判定 | 动作 |
| --- | --- | --- | --- |
| 1 | 350 | ≥ 300，不可见 | 沿 roll ptr 重建上一版本 |
| 2 | 250 | 区间内、不在 m_ids → 已提交，可见 | **返回 balance=300** |

注意结果不是链上「最老的」90，也不是「最新的」350，而是**第一个可见的** 250。如果事务 250 在快照生成时还没提交（即 250 ∈ m_ids），步骤 2 会继续回退到 150（creator，可见），返回 balance=200——同一行、同一条链，ReadView 不同结果就不同，这就是「快照」的全部含义。

**边界/代价**：ReadView 生成要持有 `trx_sys` 互斥量拷贝活跃事务列表（`prepare` 中 `ut_ad(trx_sys_mutex_own())`），高并发短事务场景下这是一个全局串行点；`m_ids` 越大拷贝越贵。这也是 8.0 对 autocommit 非锁定只读事务做 view 复用优化的原因（`read0read.cc#MVCC::view_open` 中 `trx_is_autocommit_non_locking(trx) && view->empty()` 分支）。

**实践/追问**：追问「ReadView 会不会把整库数据拷贝一份」——期望答案：不会，它只是几个 id 和一个列表，旧版本按需从 undo 重建；追问「为什么 m_ids 要有序」——期望答案：二分查找 `O(log n)`，活跃事务多时判断才不退化。

---

## 4. RC vs RR：唯一区别是 ReadView 的生成时机

### 4.1 结论与机制

**结论**：在快照读层面，RC 与 RR 的**唯一**区别是 ReadView 的生成时机——RC 每条 SELECT 语句都生成新的，RR 事务内第一次快照读生成后一直复用。版本链、隐藏列、可见性算法完全相同。

| 维度 | READ COMMITTED | REPEATABLE READ |
| --- | --- | --- |
| ReadView 生成时机 | 每条一致性读语句开始时 | 事务内第一条一致性读语句开始时 |
| 事务内多次 SELECT | 可能读到不同结果（不可重复读） | 结果一致（可重复读） |
| 快照读幻读 | 可能（每次新快照能看到新插入行） | 不会（同一快照看不到新插入行） |
| 当前读的间隙锁 | 基本禁用（仅外键/重复键检查用） | next-key lock 防幻读 |
| binlog 格式要求 | 仅支持 row 格式 | statement/mixed/row 均可 |

官方文档两句话即是全部语义：

> RR: "all consistent reads within the same transaction read the snapshot established by the first such read in that transaction."
>
> RC: "each consistent read within a transaction sets and reads its own fresh snapshot."

**源码机制**（8.0）分两半：

- **复用**：`trx0trx.cc#trx_assign_read_view`——只要 `MVCC::is_view_active(trx->read_view)` 为真就直接返回旧 view，否则 `view_open` 新建。这个函数里**没有任何隔离级别分支**：

```cpp
ReadView *trx_assign_read_view(trx_t *trx) {
  ...
  } else if (!MVCC::is_view_active(trx->read_view)) {
    trx_sys->mvcc->view_open(trx->read_view, trx);
  }
  return (trx->read_view);
}
```

- **RC 的「每语句新建」靠语句结束时关闭 view 实现**：`ha_innodb.cc#ha_innobase::external_lock`，当语句结束（`n_mysql_tables_in_use == 0`）且隔离级别 ≤ RC 时关闭 ReadView，下一条语句再 `trx_assign_read_view` 时就会新建：

```cpp
} else if (trx->isolation_level <= TRX_ISO_READ_COMMITTED &&
           MVCC::is_view_active(trx->read_view)) {
  /* At low transaction isolation levels we let
  each consistent read set its own snapshot */
  mutex_enter(&trx_sys->mutex);
  trx_sys->mvcc->view_close(trx->read_view, true);
  mutex_exit(&trx_sys->mutex);
}
```

RR 不满足 `<= TRX_ISO_READ_COMMITTED`，view 一直活到事务提交（`trx0trx.cc` 提交路径中的 `view_close`）。所以「RC 每次生成、RR 复用」不是两个 if 分支，而是「复用逻辑相同 + RC 语句末主动关闭」的组合。

### 4.2 两个时机细节

- **RR 的快照建立在第一次 SELECT，不是 BEGIN**。`BEGIN` 之后只写不读的事务没有 ReadView；第一条快照读才定格时间点。想提前定格，用 `START TRANSACTION WITH CONSISTENT SNAPSHOT`（等价于 BEGIN 后立刻做一次快照读；RC 下每语句仍会刷新快照，该修饰符不产生持久快照）。
- **DML 不建立 ReadView**：UPDATE/DELETE 走当前读（第 5 章），RR 事务里「先 UPDATE 再 SELECT」，SELECT 的快照时间点仍是第一条 SELECT 的时刻，但自己的修改永远可见（规则 1）。

### 4.3 同一组交错事务：RC 与 RR 读到不同结果

**结论**：下面这组 SQL 在两个隔离级别下跑，第二次 SELECT 的结果不同——这是 RC/RR 差异的最小可复现案例。

```sql
CREATE TABLE account (id INT PRIMARY KEY, balance INT NOT NULL) ENGINE=InnoDB;
INSERT INTO account VALUES (1, 100);
```

| 时刻 | 会话 A（`SET SESSION transaction_isolation='REPEATABLE-READ'` 或 `'READ-COMMITTED'`） | 会话 B | RR 下 A 看到 | RC 下 A 看到 |
| --- | --- | --- | --- | --- |
| t1 | `BEGIN; SELECT balance FROM account WHERE id=1;` → 100（RR 在此建立 ReadView） | | 100 | 100 |
| t2 | | `BEGIN; UPDATE account SET balance=200 WHERE id=1; COMMIT;` | | |
| t3 | `SELECT balance FROM account WHERE id=1;` | | **100**（复用 t1 的 ReadView，200 的修改不可见） | **200**（新 ReadView，B 已提交） |
| t4 | `UPDATE account SET balance=balance+10 WHERE id=1;`（当前读，基于 200 更新为 210） | | | |
| t5 | `SELECT balance FROM account WHERE id=1;` | | **210**（自己的修改，规则 1） | **210** |
| t6 | `COMMIT;` | | | |

t5 是点睛之笔：RR 下 A 的快照明明「看不到 200」，却读到了 210——因为 t4 的 UPDATE 是当前读（读最新已提交版本 200），写完后该行 `DB_TRX_ID` 变成 A 自己，`changes_visible` 规则 1 直接放行。官方文档把这种混合状态称为 anomaly：

> "If you update some rows in a table, a SELECT sees the latest version of the updated rows, but it might also see older versions of any rows. ... you might see the table in a state that never existed in the database."

**边界/代价**：RR 的可重复读只覆盖快照读；一旦混用当前读，「事务内看到的状态」就不再是单一时间点（官方因此不建议在 RR 事务里混用锁定语句与非锁定 SELECT）。RC 每语句新快照带来更短的 undo 保留需求（purge 更及时），代价是不可重复读与快照读层面的幻读。

**实践/追问**：追问「RR 事务里先 UPDATE 再 SELECT，SELECT 的快照是什么时候的」——期望答案：快照仍是第一条快照读时刻，但自己的修改可见、且 UPDATE 基于最新已提交版本，所以结果可能「新旧混合」；追问「为什么互联网业务常改用 RC」——期望答案：间隙锁少、死锁概率低、undo 保留短、semi-consistent read 减少锁等待，代价是放弃可重复读（配合 row binlog）。

---

## 5. 快照读 vs 当前读：为什么「看不到却能更新」

### 5.1 两类读的分工

**结论**：快照读读「ReadView 下可见的版本」且不加锁；当前读读「最新已提交版本」并加锁。UPDATE/DELETE 本质是「当前读 + 写」，永远不走 ReadView。

| 语句 | 读类型 | 加锁 |
| --- | --- | --- |
| 普通 `SELECT`（RC/RR） | 快照读 | 不加锁 |
| `SELECT ... FOR UPDATE` | 当前读 | X 锁（RR 下含 next-key/gap） |
| `SELECT ... FOR SHARE`（8.0；旧写法 `LOCK IN SHARE MODE`） | 当前读 | S 锁 |
| `UPDATE` / `DELETE` | 当前读 + 写 | X 锁 |
| `INSERT` | 写（唯一性检查是当前读） | 插入意向锁 + 唯一键检查 |

锁的粒度、next-key lock 与死锁详见 [锁与死锁](locking-and-deadlock.md)。

### 5.2 经典问题复现：RR 下 SELECT 看不到，UPDATE 却能影响它

**结论**：这不是 bug，是「快照读 + 当前读」组合的必然结果——SELECT 用旧快照，UPDATE 用最新已提交版本。

```sql
CREATE TABLE t (id INT PRIMARY KEY, c INT NOT NULL) ENGINE=InnoDB;
INSERT INTO t VALUES (1, 1);
```

| 时刻 | 会话 A（RR） | 会话 B |
| --- | --- | --- |
| t1 | `BEGIN; SELECT * FROM t WHERE id=2;` → 空（建立 ReadView） | |
| t2 | | `INSERT INTO t VALUES (2, 2); COMMIT;` |
| t3 | `SELECT * FROM t WHERE id=2;` → **仍为空**（id=2 的版本 trx_id ≥ max_trx_id，不可见） | |
| t4 | `UPDATE t SET c=c+1 WHERE id=2;` → **Query OK, 1 row affected**（当前读看到 B 提交的行，加 X 锁后更新） | |
| t5 | `SELECT * FROM t WHERE id=2;` → **(2, 3)**（该行 DB_TRX_ID 已是 A，规则 1 可见） | |
| t6 | `COMMIT;` | |

机制拆解：t4 的 UPDATE 在 `row0sel.cc#row_search_mvcc` 中走 `select_lock_type != LOCK_NONE` 分支，先 `sel_set_rec_lock` 加锁、读当前记录，完全不经过 `lock_clust_rec_cons_read_sees`；t5 的 SELECT 走快照读分支，但版本链头的 `DB_TRX_ID` 已等于 `creator_trx_id`，第一个 if 直接返回可见。官方文档对此有明确背书：

> "The snapshot of the database state applies to SELECT statements within a transaction, not necessarily to DML statements. ... a DELETE or UPDATE statement issued from another concurrent REPEATABLE READ transaction could affect those just-committed rows, even though the session could not query them."

### 5.3 RC 的加餐：semi-consistent read

**结论**：RC 下 UPDATE 遇到已被别的事务锁住的行，会先做一次「半一致读」——返回该行**最新已提交版本**给 server 层判断 WHERE 是否匹配，不匹配就直接跳过、不等锁。这是 RC 死锁概率更低的重要原因之一。

源码路径：`row0sel.cc#row_search_mvcc` 中 `DB_SKIP_LOCKED` 分支调用 `row_sel_build_committed_vers_for_mysql`（注释 "Builds the last committed version of a clustered index record for a semi-consistent read"），底层是 `row0vers.cc#row_vers_build_for_semi_consistent_read`。官方文档：

> "For UPDATE statements, if a row is already locked, InnoDB performs a 'semi-consistent' read, returning the latest committed version to MySQL so that MySQL can determine whether the row matches the WHERE condition of the UPDATE."

RR 下没有这个优化：不匹配的行也要等锁拿到后再判断（8.0 对 RC 还有「WHERE 评估后释放不匹配行锁」的优化，同样降低锁冲突）。

**边界/代价**：当前读与快照读混用会看到「数据库从未存在过的状态」（5.1 的 anomaly）；需要严格一致的业务逻辑（先查后改、余额校验）必须用当前读（`FOR UPDATE`）或升级到 Serializable，不能依赖快照读的结果做写决策——否则就是写偏斜（第 8 章）。

**实践/追问**：追问「UPDATE 会不会用 ReadView」——期望答案：不会，UPDATE 是当前读；RC 下的 semi-consistent read 读的也是「最新已提交版本」而非快照版本，目的只是提前过滤不匹配行。追问「为什么 RR 不建议混用锁定/非锁定语句」——期望答案：两种读的时间点不一致，结果难以推理，官方原话建议这种需求直接用 Serializable。

---

## 6. 二级索引的 MVCC：PAGE_MAX_TRX_ID 快捷判断

### 6.1 为什么二级索引需要特殊处理

**结论**：二级索引记录**没有** `DB_TRX_ID`/`DB_ROLL_PTR`，也不原地更新（更新索引列 = delete-mark 旧记录 + 插入新记录），所以无法就地走版本链；InnoDB 用页头的 `PAGE_MAX_TRX_ID` 做「整页可见」的快捷判断，判断不了就回聚簇索引走版本链。

官方文档（InnoDB Multi-Versioning）：

> "Unlike clustered index records, secondary index records do not contain hidden system columns nor are they updated in-place."
>
> "When a secondary index record is delete-marked or the secondary index page is updated by a newer transaction, InnoDB looks up the database record in the clustered index."

`PAGE_MAX_TRX_ID` 的定义在 `page0types.h`（8.0 中为 `constexpr uint32_t PAGE_MAX_TRX_ID = 18;`，即页头内偏移 18 字节处），注释：

> "highest id of a trx which may have modified a record on the page; trx_id_t; defined only in secondary indexes and in the insert buffer tree"

读写访问器在 `page0page.h#page_get_max_trx_id` / `page_set_max_trx_id` / `page_update_max_trx_id`（后者只在更大时更新）。注意它记录的是「**可能**修改过本页的最大 trx id」，是页级粗粒度信息，不是记录级。

### 6.2 快捷判断的源码与流程

**结论**：`PAGE_MAX_TRX_ID < ReadView.min_trx_id`（即 `m_up_limit_id`）→ 整页所有修改都发生在快照之前 → 整页可见，免回表；否则必须回聚簇索引确认。

`lock0lock.cc#lock_sec_rec_cons_read_sees` 逐字：

```cpp
bool lock_sec_rec_cons_read_sees(const rec_t *rec, const dict_index_t *index,
                                 const ReadView *view) {
  ...
  trx_id_t max_trx_id = page_get_max_trx_id(page_align(rec));
  ut_ad(max_trx_id > 0);
  return (view->sees(max_trx_id));
}
```

而 `read0types.h#ReadView::sees` 只有一条比较：`return (id < m_up_limit_id);`——比完整的 `changes_visible` 更保守（只认「低水位以下必已提交」这一条充分条件）。函数注释也说明了 false 的含义：

> "NOTE that a non-clustered index page contains so little information on its modifications that also in the case false, the present version of rec may be the right, but we must check this from the clustered index record."

即 false 只是「**可能**需要旧版本」，不是「一定不可见」。完整流程（`row0sel.cc#row_search_mvcc` 非聚簇分支）：

```mermaid
flowchart TD
    A["二级索引扫描到记录 rec"] --> B{"lock_sec_rec_cons_read_sees:<br/>PAGE_MAX_TRX_ID < m_up_limit_id ?"}
    B -- 是 --> C["整页可见：可直接用索引记录<br/>（覆盖索引免回表）"]
    B -- 否 --> D{"ICP: 索引内条件先过滤"}
    D -- 不匹配 --> E["跳过，免回表"]
    D -- 匹配/无 ICP --> F["回聚簇索引取记录"]
    F --> G{"lock_clust_rec_cons_read_sees:<br/>changes_visible(DB_TRX_ID) ?"}
    G -- 可见 --> H["用当前版本"]
    G -- 不可见 --> I["row_vers_build_for_consistent_read<br/>沿 undo 版本链重建"]
    H --> J["row_sel_sec_rec_is_for_clust_rec:<br/>校验二级索引记录与可见版本是否匹配"]
    I --> J
    J -- 不匹配 --> E
    J -- 匹配 --> K["返回该行"]
```

三个细节：

- **delete-marked 的二级索引记录一律回表**：快捷判断只解决「页足够老」的情况，被新事务 delete-mark 的记录必须回聚簇索引确认旧版本是否仍需要这条索引项。
- **回表后还要反向校验**：`row0sel.cc#row_sel_sec_rec_is_for_clust_rec` 比较二级索引记录与聚簇可见版本的索引列是否一致（按 collation 比较而非二进制），不一致说明这条索引项属于别的版本，跳过。
- **覆盖索引会失效**：官方文档明确，只要记录被 delete-mark 或页被更新事务修改，covering index 不再使用，必须回表；但 ICP 开启时，索引内可评估的 WHERE 部分仍会下推，先过滤再决定是否回表（上面流程图的 D 分支，源码中对应 `row_search_idx_cond_check` 的 `ICP_NO_MATCH` 直接 `goto next_rec`）。

**边界/代价**：`PAGE_MAX_TRX_ID` 是页级最大值，一个页上只要有一条记录被新事务改过，整页的快捷判断就失效——热点页上的老记录也会被连累回表。这是「二级索引 + 频繁更新」场景回表率偏高的一个隐性原因。另外崩溃恢复期间该字段可能不准（不写 redo），`lock_sec_rec_cons_read_sees` 在 `recv_recovery_is_on()` 时直接返回 false。

**实践/追问**：追问「二级索引怎么做 MVCC」——期望答案按三层说：无隐藏列 → 页级 `PAGE_MAX_TRX_ID` 快捷判断（`< m_up_limit_id` 整页可见）→ 否则回聚簇索引走版本链并反向校验索引项。追问「为什么快捷判断用 min_trx_id 而不是完整算法」——期望答案：页级信息只有最大 trx id，只能做充分条件判断，保守但便宜，false 时再走精确路径。

---

## 7. purge 与 history list：MVCC 的另一半代价

### 7.1 purge 做什么

**结论**：事务提交后，update undo 不能立刻丢——可能还有老快照要用它重建旧版本。purge 线程负责在「没有任何 ReadView 需要」之后，物理删除 delete-marked 的记录与二级索引项、释放 undo 页。purge 的推进边界由**最老的活跃 ReadView** 决定。

**机制**：

- 提交时 update undo 挂入 history list（源码 `trx0purge.cc` 中 `trx_sys->rseg_history_len.fetch_add(...)`），其长度就是 **purge lag**。
- purge 协调线程周期性调用 `trx0purge.cc#trx_purge`，先 `trx_sys->mvcc->clone_oldest_view(&purge_sys->view)`（`read0read.cc#MVCC::clone_oldest_view`）克隆当前最老活跃视图作为 purge 边界：比这个视图还老的版本才允许清理。
- worker 线程按 `innodb_purge_batch_size` 分批解析 undo，物理删除 delete-marked 记录、清理二级索引项、释放 undo 页（`rseg_history_len.fetch_sub(1)`）。
- insert undo 不进 history list 的这套等待逻辑——提交即可回收（2.2 节）。

官方文档对 purge lag 的定义与观测口径：

> "The InnoDB transaction system maintains a list of transactions that have index records delete-marked by UPDATE or DELETE operations. The length of the list is the purge lag."
>
> "The purge lag is presented as the History list length value in the TRANSACTIONS section of SHOW ENGINE INNODB STATUS output."

```text
mysql> SHOW ENGINE INNODB STATUS\G
------------
TRANSACTIONS
------------
Trx id counter 0 290328385
Purge done for trx's n:o < 0 290315608 undo n:o < 0 17
History list length 20
```

### 7.2 长事务如何拖垮 MVCC

**结论**：一个长事务（**哪怕只读**）持有老 ReadView，purge 边界就推不动，history list 只涨不消，undo 表空间膨胀、版本链变长、所有老快照读变慢。这是 MVCC 最典型的线上事故链。

官方文档原文（Purge Configuration）：

> "a write-heavy workload or long running transactions can cause it to increase, even for transactions that are read only. The reason ... is that under a consistent read transaction isolation level such as REPEATABLE READ, a transaction must return the same result as when the read view for that transaction was created. Consequently, the InnoDB multi-version concurrency control (MVCC) system must keep a copy of the data in the undo log until all transactions that depend on that data have completed."

官方点名的两个肇事场景：

- `mysqldump --single-transaction` 期间有大量并发 DML（整个 dump 是一个 RR 长事务）；
- `autocommit=0` 下执行了 SELECT 却忘记 COMMIT/ROLLBACK（连接池里尤其常见）。

源码里甚至内置了告警阈值：`trx0purge.cc` 中当 `rseg_history_len > 2000000` 时打印 "which is unusually high" 的警告。

**观测手段**：

| 手段 | 看什么 |
| --- | --- |
| `SHOW ENGINE INNODB STATUS` | TRANSACTIONS 段 `History list length`；`Purge done for trx's n:o <` 与 `Trx id counter` 的差距 |
| `SELECT * FROM information_schema.INNODB_METRICS WHERE NAME='trx_rseg_history_len';` | history list 长度的计数器形式（`srv0mon.cc` 注册），便于接监控 |
| `SELECT trx_id, trx_started, trx_mysql_thread_id, trx_query FROM information_schema.INNODB_TRX ORDER BY trx_started;` | 找最老事务，`TIMESTAMPDIFF(SECOND, trx_started, NOW())` 超阈值即告警 |
| undo 表空间文件大小 / `information_schema.INNODB_TABLESPACES` | undo 是否持续膨胀 |

### 7.3 相关参数

| 参数 | 8.0 默认值 | 作用 |
| --- | --- | --- |
| `innodb_purge_threads` | 4（上限 32） | purge 线程数上限，系统按负载自动调节实际使用数；DML 集中在少数表时调低反而减少争用 |
| `innodb_purge_batch_size` | 300 | 每批从 history list 解析处理的 undo 页数，协调线程按线程数均分 |
| `innodb_max_purge_lag` | 0（不限） | history list 超过该值时，对 INSERT/UPDATE/DELETE 施加延迟，给 purge 追赶时间 |
| `innodb_max_purge_lag_delay` | —（见下方说明） | 给上述延迟设上限（微秒），防止极端 lag 下 DML 被延迟到过久 |
| `innodb_undo_log_truncate` | ON | 允许自动截断超限的 undo 表空间 |
| `innodb_max_undo_log_size` | 1 GiB | 超过即标记截断；截断后回收到 16 MB |

延迟公式（8.0.14 起，官方文档）：`(purge_lag / innodb_max_purge_lag - 0.9995) * 10000` 微秒，最小 5 微秒（8.0.14 之前最小 5000 微秒）。`innodb_max_purge_lag_delay` 的语义已核实，但其默认值未在本次核对的页面中明示，此处不标注（以官方参数页为准）。

undo 表空间侧（官方 Undo Tablespaces 页）：实例初始化时创建 **2 个默认 undo 表空间**（自动截断至少需要 2 个，轮转标记截断），最多 127 个；`innodb_undo_tablespaces` 自 8.0.14 起废弃。截断流程：超限表空间标记 → 其中 rollback segment 置 inactive（存量事务允许跑完）→ purge 清空 → 截断到 16 MB → 重新激活。**长事务会拖住「存量事务跑完」这一步**，所以 undo 膨胀的根治手段永远是治理长事务，而不是调截断参数。

### 7.4 实践清单

1. 监控 `History list length`（正常应在几千以内）与最老事务时长，双指标告警。
2. 连接池确保 `autocommit=1` 或每条语句后及时提交；只读报表查询也要提交（官方明确建议）。
3. 大批量删除/更新分批提交，避免单事务产生海量 update undo。
4. `mysqldump --single-transaction` 避开写高峰，或改用物理备份（见 [备份与恢复](backup-and-recovery.md)）。
5. 发现 purge 停滞：先 `information_schema.INNODB_TRX` 定位长事务，评估后 `KILL`；`innodb_max_purge_lag` 是最后的限流兜底，不是根治手段。

**追问**：「长事务为什么会让 undo 膨胀，只读事务也会吗」——期望答案：会。RR 只读事务同样持有 ReadView，purge 以最小活跃视图为界，任何老视图都挡住清理；膨胀的连锁后果是版本链变长、快照读回溯变慢、undo 磁盘占满。「history list length 是什么」——期望答案：已提交但尚未 purge 的 update undo 链表长度，即 purge lag，`SHOW ENGINE INNODB STATUS` 的 TRANSACTIONS 段可见。

---

## 8. 边界：MVCC 不解决什么

**结论**：MVCC 是「读-写」并发的优化，不是隔离性的万能药。写写冲突、写偏斜、RU/Serializable 的语义，都在它的能力之外。

| 边界 | 说明 | 对策 |
| --- | --- | --- |
| 写写冲突 | 两个事务更新同一行，MVCC 不仲裁，仍靠 X 锁排队；后写者基于最新已提交版本（当前读） | 记录锁；业务上乐观锁版本号 |
| 写偏斜（write skew） | 两个事务各自快照读「约束满足」，再各改各的行，提交后约束被破坏；改的不是同一行，锁也拦不住 | Serializable，或对检查范围 `FOR UPDATE` |
| RU | 无可见性判断，脏读 | 业务几乎不用 |
| Serializable | 普通 SELECT 退化为 `FOR SHARE` 加锁读，MVCC 快照读不生效（autocommit 开启时单语句 SELECT 仍是无锁一致性读） | 接受吞吐下降换严格串行化 |
| RR 混用两类读 | 快照读与当前读时间点不一致，可能看到「从未存在过的状态」 | 先查后改一律当前读 |

**写偏斜最小复现**（RR 下必然发生）：

```sql
CREATE TABLE doctors (id INT PRIMARY KEY, name VARCHAR(20), on_call BOOL) ENGINE=InnoDB;
INSERT INTO doctors VALUES (1,'Alice',TRUE),(2,'Bob',TRUE);
-- 业务约束：至少 1 名医生值班
```

| 时刻 | 事务 T1 | 事务 T2 |
| --- | --- | --- |
| t1 | `BEGIN; SELECT COUNT(*) FROM doctors WHERE on_call=TRUE;` → 2 | |
| t2 | | `BEGIN; SELECT COUNT(*) FROM doctors WHERE on_call=TRUE;` → 2 |
| t3 | `UPDATE doctors SET on_call=FALSE WHERE id=1; COMMIT;`（自认为还剩 Bob） | |
| t4 | | `UPDATE doctors SET on_call=FALSE WHERE id=2; COMMIT;`（自认为还剩 Alice） |

结果：0 人值班，约束破坏。两个 UPDATE 改的是**不同行**，没有写写冲突，记录锁无从拦截；而各自的判断依据是**不加锁的快照读**，看不到对方的修改。修复：把 t1/t2 的检查改成 `SELECT ... WHERE on_call=TRUE FOR UPDATE`（RR 下 next-key lock 锁住范围，T2 的检查会被 T1 阻塞），或整体用 Serializable。这个例子说明：**快照读的正确性只保证「读到的数据自洽」，不保证「基于读做出的写决策仍然成立」**。

**代价总账**：

| 代价 | 来源 | 缓解 |
| --- | --- | --- |
| undo 空间 | update undo 保留到最老视图之后 | 治理长事务、undo 自动截断 |
| 版本链回溯 CPU | 热点行长链 + 老快照 | 缩短事务、避免热点行反复更新 |
| purge 滞后 | 提交快、清理慢 | `innodb_purge_threads`、必要时 `innodb_max_purge_lag` 限流 |
| 二级索引回表 | PAGE_MAX_TRX_ID 快捷判断失效 | 控制索引列更新频率 |
| ReadView 创建串行点 | trx_sys 互斥量拷贝活跃列表 | 8.0 autocommit 只读视图复用 |

---

## 9. 高频追问集

**Q1：MVCC 是怎么实现的？**
期望答案：三个隐藏列（`DB_TRX_ID` 6B、`DB_ROLL_PTR` 7B、`DB_ROW_ID` 6B 仅无主键时）+ undo 版本链 + ReadView 可见性判断。快照读拿当前版本的 `DB_TRX_ID` 问 ReadView，不可见就沿 `DB_ROLL_PTR` 用 undo 重建上一版本再问，直到可见或链尾（行不存在）。只在 RC/RR 生效；写写仍加锁。

**Q2：ReadView 四个字段和判断规则？**
期望答案：`m_ids`（创建时活跃读写事务列表，有序、不含创建者）、`min_trx_id`（源码 `m_up_limit_id`，m_ids 最小值）、`max_trx_id`（源码 `m_low_limit_id`，下一个将分配的 id）、`creator_trx_id`（源码 `m_creator_trx_id`）。规则：等于 creator 可见；小于 min 可见；大于等于 max 不可见；区间内在 m_ids 不可见、不在可见。能指出「max 不是 m_ids 最大值」「m_ids 只含读写事务」是加分项。

**Q3：RC 和 RR 的区别？**
期望答案：快照读层面唯一区别是 ReadView 生成时机——RC 每语句新建（源码上靠语句结束 `view_close`），RR 首次快照读建立后复用。由此推出不可重复读/幻读差异；再补一句当前读层面 RC 禁用间隙锁、有 semi-consistent read、只支持 row binlog。

**Q4：为什么 RR 快照读能避免幻读，当前读却要间隙锁？**
期望答案：快照读复用同一 ReadView，快照后插入的行 trx_id ≥ max_trx_id 永远不可见，两次读结果集天然一致，无需锁。当前读读最新版本，没有快照保护，只能靠 next-key lock（记录锁 + 前隙 gap lock）锁住扫描范围、阻止别的事务往区间里插入，否则同一事务两次当前读会多出「幻影行」。RC 禁用间隙锁，所以当前读层面有幻读。

**Q5：RR 下 SELECT 看不到某行，UPDATE 却能影响它，为什么？**
期望答案：SELECT 是快照读（旧 ReadView 判不可见），UPDATE 是当前读 + 写（读最新已提交版本并加锁）。更新后该行 `DB_TRX_ID` 变成自己，后续 SELECT 按「creator 可见」规则又能看到。官方文档明说快照只约束 SELECT 不约束 DML，并称之为 anomaly。

**Q6：长事务对 MVCC 有什么影响？**
期望答案：老 ReadView 挡住 purge 边界 → history list 涨 → undo 表空间膨胀、版本链变长、快照读变慢，只读长事务同样如此（mysqldump --single-transaction、忘记 commit 是典型）。观测 `History list length` 与 `INNODB_TRX`，根治靠及时提交/kill 长事务，`innodb_max_purge_lag` 只是限流兜底。

**Q7：二级索引怎么做 MVCC？**
期望答案：二级索引记录无隐藏列、不原地更新。页头 `PAGE_MAX_TRX_ID`（页上最大修改 trx id）< ReadView 的 `m_up_limit_id` 则整页可见、可免回表；否则回聚簇索引走版本链，再用 `row_sel_sec_rec_is_for_clust_rec` 校验索引项与可见版本匹配。delete-marked 记录一律回表，覆盖索引此时失效（ICP 仍可先过滤）。

**Q8：ReadView 会复制数据吗？快照存在哪？**
期望答案：不复制。ReadView 只是几个事务 id + 有序活跃列表；「快照」是逻辑判据，旧版本按需从 undo 重建，重建结果放在语句级内存堆里，不常驻。

**Q9：MVCC 能防止写偏斜吗？**
期望答案：不能。RR 下两个事务快照读都看到约束满足，各改各的行（无写写冲突、锁不拦截），提交后约束破坏。需要 Serializable 或对检查范围加锁当前读。

**Q10：为什么 RU 和 Serializable 下 MVCC 不生效？**
期望答案：RU 跳过可见性判断直读最新版本（源码注释 "read the latest version of the record"），可能脏读；Serializable 在 autocommit 关闭时把普通 SELECT 隐式转成 `FOR SHARE` 加锁当前读，走锁而非快照。

---

## 10. 参考资料

官方文档（dev.mysql.com 在本环境返回 403，内容经 Oracle 官方镜像 `docs.oracle.com/cd/E17952_01/mysql-8.0-en/` 同名页面逐字核对）：

- [InnoDB Multi-Versioning](https://dev.mysql.com/doc/refman/8.0/en/innodb-multi-versioning.html)：隐藏列字节数、insert/update undo 生命周期、delete-mark 与 purge、二级索引差异。
- [Consistent Nonlocking Reads](https://dev.mysql.com/doc/refman/8.0/en/innodb-consistent-read.html)：RR 首读快照、RC 每语句新快照、快照不约束 DML、anomaly 示例。
- [Transaction Isolation Levels](https://dev.mysql.com/doc/refman/8.0/en/innodb-transaction-isolation-levels.html)：四级语义、RC 间隙锁禁用与 semi-consistent read、Serializable 隐式 FOR SHARE。
- [Phantom Rows](https://dev.mysql.com/doc/refman/8.0/en/innodb-next-key-locking.html)：next-key lock = 记录锁 + gap lock 防幻读。
- [Undo Logs](https://dev.mysql.com/doc/refman/8.0/en/innodb-undo-logs.html) / [Undo Tablespaces](https://dev.mysql.com/doc/refman/8.0/en/innodb-undo-tablespaces.html)：undo 组织、2 个默认 undo 表空间、截断流程。
- [Purge Configuration](https://dev.mysql.com/doc/refman/8.0/en/innodb-purge-configuration.html)：history list length 口径、purge 参数与延迟公式、长事务（含只读）阻塞 purge。

源码锚点（mysql/mysql-server，8.0 分支，均已核对；8.4/trunk 差异见 3.2）：

| 锚点 | 内容 |
| --- | --- |
| `read0types.h#ReadView::changes_visible` | 可见性判断（inline，**不在 read0read.cc**）；`m_up_limit_id`/`m_low_limit_id`/`m_creator_trx_id`/`m_ids` 字段定义与水位注释 |
| `read0types.h#ReadView::sees` | 二级索引快捷判断用的单比较 `id < m_up_limit_id` |
| `read0read.cc#ReadView::prepare` | ReadView 字段填充：高水位取下一个 trx id、拷贝活跃读写事务列表并剔除创建者 |
| `read0read.cc#MVCC::view_open` / `view_close` / `clone_oldest_view` | 视图分配/关闭/autocommit 只读复用；purge 克隆最老视图 |
| `trx0trx.cc#trx_assign_read_view` | 视图复用逻辑（无隔离级别分支） |
| `ha_innodb.cc#ha_innobase::external_lock` | RC 语句结束关闭 ReadView（"each consistent read set its own snapshot"） |
| `row0sel.cc#row_search_mvcc` | 快照读/当前读分流、RU 直读最新、二级索引回表与 ICP 分支 |
| `row0vers.cc#row_vers_build_for_consistent_read` | 版本链回溯主循环（`trx_undo_prev_version_build`）、链尾与 DB_MISSING_HISTORY 出口 |
| `row0sel.cc#row_sel_build_committed_vers_for_mysql` | RC semi-consistent read 入口 |
| `lock0lock.cc#lock_clust_rec_cons_read_sees` / `lock_sec_rec_cons_read_sees` | 聚簇/二级索引可见性检查入口 |
| `page0types.h#PAGE_MAX_TRX_ID`、`page0page.h#page_get_max_trx_id` | 页级最大 trx id 常量（偏移 18）与访问器 |
| `trx0purge.cc#trx_purge` | purge 主流程、`rseg_history_len` 增减、history list > 200 万告警 |

---

## 附：一页速记

1. **MVCC = 隐藏列 + undo 版本链 + ReadView**：`DB_TRX_ID`（6B）标记版本归属，`DB_ROLL_PTR`（7B）串起 undo 链，`DB_ROW_ID`（6B）仅无主键时存在；DELETE 只是 delete-mark。
2. **ReadView 四字段**（源码名）：`m_ids`（活跃读写事务，有序）、`m_up_limit_id`（= 教学名 min_trx_id）、`m_low_limit_id`（= max_trx_id，下一个将分配的 id）、`m_creator_trx_id`。判断：creator 可见 → 小于低水位可见 → ≥ 高水位不可见 → 区间内二分查 m_ids，在则不可见。
3. **RC vs RR 唯一区别是 ReadView 时机**：RC 每语句新建（语句末 view_close），RR 首读建立后复用；RR 快照在第一条 SELECT 而非 BEGIN。
4. **快照读无锁、当前读加锁**：UPDATE = 当前读 + 写，所以「SELECT 看不到、UPDATE 能影响」是必然；自己的修改永远可见。
5. **二级索引**：无隐藏列，`PAGE_MAX_TRX_ID < m_up_limit_id` 整页可见免回表，否则回聚簇走版本链；delete-marked 一律回表，覆盖索引失效。
6. **purge 以最小活跃 ReadView 为界**：长事务（含只读）→ history list 涨 → undo 膨胀、链变长；盯 `History list length` 和 `INNODB_TRX`，根治靠及时提交。
7. **边界**：写写仍靠锁；快照读防不住写偏斜；RU 直读最新、Serializable 退化加锁；RR 混用两类读会看到「从未存在过的状态」。
8. **锚点勘误**：8.0 的 `changes_visible` 在 `read0types.h`（inline），不在 `read0read.cc`；字段真名是 `m_up_limit_id`/`m_low_limit_id`，不是 `min_trx_id`/`max_trx_id`。

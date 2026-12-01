# 索引原理：B+ 树、聚簇索引与索引设计

> 一句话概括：InnoDB 的索引不是"加速查询的附属品"，而是**数据本身的组织方式**——理解 B+ 树为什么长成这样、聚簇与二级索引的叶子到底存了什么，就能推导出回表、覆盖索引、最左前缀、索引失效等几乎所有面试结论，而不需要死记。

预计阅读时间：大约 60 分钟

所属主题：[MySQL 常见面试题总结](summary.md)

**版本基线**：本文以 MySQL 8.0（InnoDB）为基线，源码锚点采用「源码文件#函数名」格式（如 `btr0cur.cc#btr_cur_search_to_nth_level`），均对照 `mysql/mysql-server` 仓库 8.0 分支核验；8.4 LTS / 9.x 差异在相关处单独注明。页物理结构、缓冲池、EXPLAIN 的完整细节分别见兄弟专题 [InnoDB 存储结构](innodb-storage-structure.md)、[Buffer Pool 与内存](buffer-pool-and-memory.md)、[查询优化与 EXPLAIN](query-optimization-and-explain.md)，本文只在索引视角引用其结论。

---

## 0. 阅读路线

| 读者 | 建议阅读 | 关注点 |
| --- | --- | --- |
| 初级 / 刚接触 MySQL | 第 1、2 章，第 8 章 Q1~Q3 | B+ 树长什么样、聚簇/二级索引区别、什么是回表 |
| 中级 / 日常开发 | 第 3、4、5 章全部，第 7 章 | 覆盖索引/ICP/MRR、最左前缀判断、失效场景与改写、建索引的手感 |
| 高级 / 准备面试 | 1.2~1.4、2.3~2.4、3.2~3.3、第 6 章、第 8 章 | 源码路径、扇出推导、change buffer 与唯一索引、8.0 新特性的实现与限制 |
| 选型 / 做架构决策 | 第 6、7 章，各节「边界/代价」段 | 索引数量权衡、主键选型、安全删索引流程、前缀/函数索引的取舍 |

目录：

1. 为什么是 B+ 树
2. 聚簇索引与二级索引
3. 减少回表的三件套：覆盖索引、ICP、MRR
4. 最左前缀与索引有序性
5. 索引失效场景：机制与成本两条线
6. 索引类型与 8.0 新特性
7. 索引设计实践
8. 高频追问集
9. 参考资料
- 附：一页速记

---

## 1. 为什么是 B+ 树

### 1.1 结论：索引结构是被磁盘 IO 逼出来的

**结论**：数据库索引的核心矛盾不是"比较次数"，而是"**磁盘 IO 次数**"。B+ 树用"一个节点 = 一个页 = 一次 IO"的页式结构，把树高压到 3~4 层，让千万级数据的点查只需 3 次左右的页访问。红黑树、哈希、跳表在内存里都很优秀，但放到磁盘上各自有致命短板。

**机制**：先建立三个数量级常识（详见 [InnoDB 存储结构](innodb-storage-structure.md)）：

- InnoDB 把表空间切成固定大小的**页**（`innodb_page_size`，默认 16KB），**页是磁盘 IO 的最小单位**——读一行也要读整页；
- 缓冲池（Buffer Pool）以页为单位缓存，命中则无磁盘 IO；
- 机械盘随机 IO 约 10ms 量级，SSD 约 0.1ms 量级，而内存访问约 100ns。**一次磁盘 IO ≈ 十万次内存访问**，所以"少读几个页"远比"少比较几次"重要。

于是评价一个磁盘索引结构，第一指标是**树高 ≈ 一次查找要访问的页数 ≈ IO 次数**。

### 1.2 扇出推导：3 层 B+ 树为什么能放千万级行

B+ 树的**非叶节点只存记录头 + key + 子页页号，不存数据**，这让每个页能塞下尽可能多的 key，扇出（fan-out）极大。按源码口径做一个量级估算（假设默认 16KB 页、`BIGINT` 主键、每行约 1KB）：

| 项 | 取值 | 说明 |
| --- | --- | --- |
| 非叶节点单条记录 | 5B 记录头 + 8B key + 4B 子页号 = **17B** | `rem/rec.h`：`REC_N_NEW_EXTRA_BYTES = 5`、`REC_NODE_PTR_SIZE = 4` |
| 非叶页扇出 | 16384 / 17 ≈ **960** | 忽略页头页尾、页目录摊销与填充率的粗估（摊销后约 900+） |
| 叶子页行数 | ≈ **15** | 每行约 1KB，扣除页头页尾与填充率 |
| 2 层树容量 | 960 × 15 ≈ 1.4 万行 | 根 + 叶子 |
| 3 层树容量 | 960 × 960 × 15 ≈ **1380 万行** | 根 + 非叶 + 叶子，千万级 |

**关于流传甚广的"2000 万"**：那是**流行粗估口径**——按 6B 指针、忽略记录头算（8 + 6 = 14B → 扇出 ≈ 1170，取整 1200；1200² × 16 ≈ 2300 万），与源码 4B 指针口径不同。注意 6B 其实是 **FIL 地址**（space + page + offset，`fil0types.h` 中 `FIL_ADDR_SIZE = 6`）的长度，用在段头/链表节点里，**不是 B+ 树子页指针**；子页号是 4 字节页号。两种口径同一数量级，面试表述用"**千万级**"最稳妥，能指出 4B 才是源码事实是加分项。逐字节推导见 [InnoDB 存储结构](innodb-storage-structure.md) §5.1。

无论哪种口径，这都是**假设下的量级估算**，不是官方常数：行越宽、主键越长、页填充率越低，容量越小；反之更大。它的真正含义是：**千万级表的一次主键点查 = 3 次页访问**，而根页几乎常驻缓冲池，实际磁盘 IO 往往只有 1~2 次。

对照二叉结构：2000 万行的红黑树高约 `log2(2×10^7) ≈ 24` 层。若每个节点一页，就是 24 次 IO——**差了一个数量级**。这就是"磁盘索引不用二叉树"的全部理由。

### 1.3 候选结构横向对比

| 结构 | 等值查找 | 范围/排序 | 磁盘 IO 特征 | 典型归宿 |
| --- | --- | --- | --- | --- |
| **B+ 树** | O(log N)，稳定到叶子 | 叶子双向链表，定位起点后顺序扫 | 扇出约千，树高 3~4，IO 极少 | MySQL/PostgreSQL 等磁盘索引 |
| B 树 | O(log N)，可能在非叶命中 | 需中序遍历回溯，跨子树跳跃 | 非叶存数据 → 扇出小 → 树更高 | 部分文件系统/早期数据库 |
| 红黑树 / AVL | O(log2 N) 最坏 | 中序遍历，内存跳跃 | 二叉 → 树高 ~24（2000 万）→ IO 多 | 内存容器（Java `TreeMap`） |
| 哈希表 | O(1) | **不支持**范围/排序/最左前缀 | 等值快但无序；冲突退化 | MEMORY 引擎 HASH 索引、InnoDB 自适应哈希（内部自动） |
| 跳表 | O(log N) 期望 | 底层链表，范围友好 | 节点分散、指针跳转，无页式扇出收益 | Redis zset、LevelDB/RocksDB memtable |

几个值得展开的对比：

**vs B 树**：B 树非叶节点也存数据（或行指针），同样 16KB 的页能放的 key 更少 → 扇出更小 → 树更高 → IO 更多。B+ 树把数据全部赶到叶子，非叶页变成"纯目录"，扇出最大化；同时所有查询都走到叶子，**性能稳定**；叶子间的双向链表让范围查询变成"定位 + 顺序扫"，B 树则要在子树间来回跳。

**vs 哈希**：哈希等值 O(1) 很诱人，但索引要服务的不止等值——`BETWEEN`、`ORDER BY`、`LIKE 'x%'`、联合索引最左前缀全都依赖**有序性**，哈希给不了。InnoDB 内部有自适应哈希索引（AHI）为热点页自动建哈希加速等值访问，但那是引擎的内部优化，用户无法显式创建哈希索引（MEMORY 引擎除外）。

**vs 跳表**：跳表是**内存友好、磁盘不友好**的结构——节点在堆上分散分配，一次指针跳转就可能是一次随机 IO，且没有"一页装近千 key"的扇出优势。Redis 纯内存所以选跳表（见 [跳表与 Redis 有序集合](../redis/skiplist-and-sorted-set.md)），LevelDB/RocksDB 也只把跳表用在**内存** memtable，落盘的 SSTable 仍是块式有序结构。一个有趣的对照：RocksDB 整体是 LSM-Tree（写优化），InnoDB 是 B+ 树（读/范围优化），这是"写放大 vs 读放大"的路线之争，超出本文范围。

### 1.4 B+ 树结构与查找流程（源码视角）

```mermaid
flowchart TB
    R["根页（非叶）<br/>[20 → P1] [40 → P2]"]
    R --> P1["非叶页 P1<br/>[10 → L1] [20 → L2]"]
    R --> P2["非叶页 P2<br/>[30 → L3] [40 → L4]"]
    P1 --> L1["叶子页 L1<br/>key 1..9 + 整行"]
    P1 --> L2["叶子页 L2<br/>key 10..19 + 整行"]
    P2 --> L3["叶子页 L3<br/>key 20..29 + 整行"]
    P2 --> L4["叶子页 L4<br/>key 30..39 + 整行"]
    L1 <--> L2 <--> L3 <--> L4
```

叶子层是一条按 key 有序的双向链表（上图底边），范围查询 `WHERE id BETWEEN 15 AND 35` 只需定位到 15，然后沿链表走到 35。

一次查找在源码里分两级：

1. **树间定位**：`btr0cur.cc#btr_cur_search_to_nth_level` 从根页出发，逐层比较 key、沿子页号下降，直到叶子层（`level = 0`）。每一层访问一个页，这就是"树高 ≈ IO 次数"的出处。
2. **页内定位**：`page0cur.cc#page_cur_search_with_match` 在单个页内找记录。页内不是纯链表线性扫——InnoDB 页尾有**页目录（Page Directory）**，每个槽 2 字节（`page0page.h` 中 `PAGE_DIR_SLOT_SIZE = 2`），普通槽管辖 4~8 条记录（`PAGE_DIR_SLOT_MIN_N_OWNED = 4`、`PAGE_DIR_SLOT_MAX_N_OWNED = 8`）。先对槽**二分**，再在槽管辖的小分组内线性扫，把页内查找也压到对数级。

**边界/代价**：B+ 树的代价在**写**——插入可能触发页分裂（`btr0cur.cc#btr_cur_optimistic_insert` 页内有空间则直接插；否则 `btr_cur_pessimistic_insert` → `btr0btr.cc#btr_page_split_and_insert` 分裂），根页分裂还会抬高树高（`btr0btr.cc#btr_root_raise_and_insert`）。分裂与合并的维护成本，是第 7 章主键选型的物理基础。

**实践/追问**：

- 追问：*为什么 B+ 树非叶节点不存数据？* 期望答案：为了扇出。非叶页只存记录头+key+4B 子页号（17B/条），16KB 能放约 960 个 key，树高 3 层即可覆盖千万级行；存数据会挤占 key 空间、抬高树高、增加 IO。
- 追问：*3 层千万级行是怎么算的？* 期望答案：源码口径 5B 记录头 + 8B key + 4B 子页号 = 17B → 扇出 ~960，叶子 ~15 行/页，960 × 960 × 15 ≈ 1380 万；流行"2000 万"是按 6B 指针、忽略记录头的粗估（扇出 1170/1200）。都是量级估算，随行宽/主键长度/填充率变化。

---

## 2. 聚簇索引与二级索引

### 2.1 结论：InnoDB 的表数据本身就是一棵 B+ 树

**结论**：InnoDB 是**索引组织表**（index-organized table）：聚簇索引的叶子节点直接存**整行数据**，表数据按主键顺序物理组织。二级索引（非聚簇索引）的叶子存的是**索引列 + 主键值**，通过二级索引找整行需要**回表**——再走一遍聚簇索引。

**机制**：聚簇索引的选取规则（官方文档明确）：

1. 有显式 `PRIMARY KEY` → 用它；
2. 没有 → 选**第一个所有列都 `NOT NULL` 的 `UNIQUE` 索引**；
3. 都没有 → InnoDB 自动生成隐藏聚簇索引 `GEN_CLUST_INDEX`，建在一个合成的 6 字节行 ID 列 `DB_ROW_ID` 上，按插入顺序单调递增。

第 3 条的源码证据：`dict0dict.cc` 在建表时追加系统列 `DB_ROW_ID`（`dict_mem_table_add_col(table, heap, "DB_ROW_ID", ...)`），并把它作为 `GEN_CLUST_INDEX` 的键；行 ID 由 `dict0boot.ic#dict_sys_get_new_row_id` 分配——取全局计数器 `dict_sys->row_id` 自增，持 `dict_sys_mutex`，每递增 256 次（`dict0boot.h` 中 `DICT_HDR_ROW_ID_WRITE_MARGIN = 256`）把计数器刷回字典头持久化。行 ID 长度 6 字节见 `data0type.h` 的 `DATA_ROW_ID_LEN = 6`。

### 2.2 叶子差异与回表路径

```mermaid
flowchart LR
    Q["SELECT * FROM orders<br/>WHERE user_id = 42"] --> S["二级索引 idx_user<br/>B+ 树查找 user_id=42"]
    S --> P["叶子记录<br/>(user_id=42, id=1001)"]
    P -->|回表| C["聚簇索引（主键）<br/>B+ 树查找 id=1001"]
    C --> ROW["叶子 = 整行数据"]
```

两类索引叶子里到底存了什么：

| 索引 | 叶子记录内容 | 找到叶子后 |
| --- | --- | --- |
| 聚簇索引（主键） | **整行**（所有列 + 事务列 `DB_TRX_ID`/`DB_ROLL_PTR`，见 [MVCC](mvcc-and-readview.md)） | 直接返回数据 |
| 二级索引 | 索引列 + **主键列** | 拿主键回表，再查聚簇索引 |

官方文档原话："each record in a secondary index contains the primary key columns for the row, as well as the columns specified for the secondary index"，以及 "InnoDB uses this primary key value to search for the row in the clustered index"。

所以一次"二级索引 + `SELECT *`"的查询是**两棵 B+ 树的查找**：二级索引树高 + 聚簇索引树高，约 6 次页访问（命中缓冲池则无磁盘 IO）。回表行数多时，这就是主要成本——第 3 章的三件套全是在治它。

### 2.3 为什么二级索引存主键值，而不是行的物理指针

**结论**：存主键值是为了**把页分裂/合并的维护成本降到零**。

**机制**：行在页内的物理位置不是固定的——页分裂会把一半记录搬到新页，页合并、`OPTIMIZE TABLE`、在线 DDL 都会移动行。如果二级索引叶子存的是物理地址（页号+槽位），那么**每次行移动都要同步更新所有二级索引**，写放大不可接受。存主键值则完全免疫：行怎么搬，主键不变，二级索引一个字节都不用改。代价是回表时多一次 B+ 树查找——用"读时多走一棵树"换"写时零维护"，这是典型的读/写成本再分配。

对照：**MyISAM 是非聚簇**的——数据文件与索引文件分离，主键索引和二级索引叶子都存行的物理地址，所以 MyISAM 没有"回表多走一棵树"的问题，但也没有按主键物理有序带来的范围扫描红利。

**边界/代价**：

- 主键越长，**每个二级索引都被迫携带它**，空间放大是全局的。官方文档明确建议短主键："If the primary key is long, the secondary indexes use more space, so it is advantageous to have a short primary key." 这是第 7 章"自增 BIGINT vs UUID"的另一个论据。
- 无主键表用全局 `dict_sys->row_id` 计数器：高并发插入会在 `dict_sys_mutex` 上排队，且 6 字节 ID 理论上有回绕风险。**生产表务必显式建主键**。

### 2.4 索引扩展：二级索引"免费"带上主键

**结论**：InnoDB 会自动把主键列追加到每个二级索引末尾，优化器把它当作索引的一部分来用——这叫**索引扩展**（index extensions）。

**机制**：主键 `(i1, i2)`、二级索引 `k_d(d)`，InnoDB 内部把 `k_d` 当作 `(d, i1, i2)`。优化器可以用扩展后的索引做 `ref`/`range`/`index_merge` 访问、松散索引扫描、连接与排序优化、`MIN()/MAX()` 优化。官方示例里，`SELECT COUNT(*) FROM t1 WHERE i1=3 AND d='2000-01-01'` 利用扩展后 `key_len` 从 4 变 8、`ref` 从 `const` 变 `const,const`、`Extra` 从 `Using where; Using index` 变成纯 `Using index`。开关 `optimizer_switch` 的 `use_index_extensions` 默认 on；扩展仍受 16 个 key part、3072 字节键长上限约束。

**实践/追问**：

- 追问：*二级索引叶子为什么存主键不存行指针？* 期望答案：页分裂会移动行，物理指针要全局维护；主键值稳定，写时零维护，代价是回表多一次查找。
- 追问：*表没有主键会怎样？* 期望答案：选第一个全 `NOT NULL` 唯一索引，否则隐藏 `GEN_CLUST_INDEX` + 6 字节 `DB_ROW_ID`；全局计数器有并发瓶颈，应显式建主键。
- 追问：*`SELECT id, a FROM t WHERE a=1`（索引 `idx_a(a)`，主键 id）要回表吗？* 期望答案：不要——索引扩展后 `idx_a` 等价 `(a, id)`，查询列全覆盖，`Using index`。

---

## 3. 减少回表的三件套：覆盖索引、ICP、MRR

### 3.1 覆盖索引：根本不回表

**结论**：查询需要的列全部能在索引里拿到，就不必回表，EXPLAIN `Extra` 显示 **`Using index`**。这是最彻底的"回表优化"——把回表次数降到 0。

**机制**：二级索引叶子 = 索引列 + 主键列（2.2），所以索引 `(a, b, c)` 能覆盖 `SELECT a, b, c`、`SELECT id, a`（id 是主键，索引扩展），但覆盖不了 `SELECT *`。

```sql
CREATE TABLE t (
  id BIGINT UNSIGNED NOT NULL AUTO_INCREMENT,
  a INT NOT NULL, b INT NOT NULL, c INT NOT NULL,
  pad VARCHAR(100) NOT NULL DEFAULT '',
  PRIMARY KEY (id),
  KEY idx_abc (a, b, c)
) ENGINE=InnoDB;

-- 后文第 5/6/7 章复用的示例表
CREATE TABLE orders (
  id BIGINT UNSIGNED NOT NULL AUTO_INCREMENT,
  user_id BIGINT UNSIGNED NOT NULL,
  status TINYINT NOT NULL,
  remark VARCHAR(200) NOT NULL DEFAULT '',
  created_at DATETIME NOT NULL,
  PRIMARY KEY (id)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

EXPLAIN SELECT a, b, c FROM t WHERE a = 1;   -- Extra: Using index（覆盖，免回表）
EXPLAIN SELECT *       FROM t WHERE a = 1;   -- 需要回表读 pad 等列
```

**边界/代价**：

- 覆盖索引是**用空间换 IO**：为了覆盖把更多列塞进索引，索引变宽、写放大增加。只为真正高频的查询做覆盖，不要为 `SELECT *` 建"全列索引"。
- **前缀索引无法覆盖**（索引里只有截断值，不是完整列值，见 6.1）。
- `SELECT COUNT(*)`（无 WHERE）优化器通常挑**最小的可用二级索引**整树扫描，而不是聚簇索引——因为二级索引树更小、页更少。这是成本选择，不是语法规定。

**实践/追问**：追问：*覆盖索引和 ICP 什么区别？* 期望答案：覆盖索引让回表次数为 0；ICP 是回表前先在索引上过滤，减少回表次数。前者消灭回表，后者减少回表。

### 3.2 ICP：把 WHERE 下推到引擎层，回表前先过滤

**结论**：Index Condition Pushdown（ICP，**MySQL 5.6 引入**，官方 worklog [WL#5639](https://dev.mysql.com/worklog/task/?id=5639) "Affects: Server-5.6"）把"能用索引列求值的 WHERE 条件"从 Server 层下推到存储引擎层，**在索引记录上先过滤，不满足就不回表**，EXPLAIN 显示 **`Using index condition`**。

**机制**：对比两条路径（设索引 `(zipcode, lastname, firstname)`）：

```sql
SELECT * FROM people
WHERE zipcode = '95054'
  AND lastname LIKE '%etrunia%'
  AND address LIKE '%Main Street%';
```

- **无 ICP**：引擎按 `zipcode='95054'` 扫索引，每条都回表取整行 → 交回 Server 层 → Server 用 `lastname`/`address` 条件过滤。`lastname` 是左模糊，无法缩小索引扫描范围，于是**所有** zipcode 匹配行都被回表。
- **有 ICP**：`lastname LIKE '%etrunia%'` 虽然不能定位，但 `lastname` 就在索引里，引擎**先在索引记录上求值**，不匹配直接跳过、不回表；只有通过的才回表，`address` 不在索引里，留作回表后的表过滤。

由此 WHERE 条件被分成三类：**index key**（决定扫描范围）、**index filter**（ICP 在索引上过滤）、**table filter**（回表后过滤）。ICP 治的是"范围中断后，后续索引列白白浪费"的问题（呼应 4.3）。

源码路径：`row0sel.cc#row_search_mvcc` 在取到索引记录后调用 `row0sel.cc#row_search_idx_cond_check`，返回 `ICP_MATCH`（回表）、`ICP_NO_MATCH`（跳过这条）、`ICP_OUT_OF_RANGE`（结束扫描）。

```sql
SET optimizer_switch = 'index_condition_pushdown=off';
EXPLAIN SELECT * FROM t WHERE a = 1 AND b > 10 AND c = 5;  -- 无 Using index condition
SET optimizer_switch = 'index_condition_pushdown=on';      -- 默认即 on
EXPLAIN SELECT * FROM t WHERE a = 1 AND b > 10 AND c = 5;  -- Extra: Using index condition
```

**边界/代价**（官方文档明确）：

- 适用于 `range`、`ref`、`eq_ref`、`ref_or_null` 访问方法，且**需要回表**时才有意义；
- **InnoDB 只对二级索引用 ICP**——聚簇索引叶子已是整行，ICP 省不了 IO；
- 引用子查询、存储函数、触发器的条件不能下推；**虚拟生成列上的二级索引不支持 ICP**；
- 覆盖索引场景不需要 ICP（本就不回表）。

**实践/追问**：追问：*ICP 解决什么问题？* 期望答案：联合索引范围中断后，后续列虽不能用于定位，但能在引擎层先过滤，减少回表次数与 Server/引擎交互次数；收益取决于被过滤掉的比例。

### 3.3 MRR：把随机回表变成顺序读

**结论**：Multi-Range Read（MRR，5.6 引入）解决的是另一个问题——回表**次数已经少不了**时，让回表的 **IO 模式**从随机变顺序。EXPLAIN 显示 **`Using MRR`**。

**机制**（官方称 Disk-sweep MRR）：二级索引范围扫描得到的主键通常是乱序的，直接回表就是大量随机 IO。MRR 改为：

1. 先扫索引，把满足条件的主键收集进缓冲区（以 `read_rnd_buffer_size` 为上限）；
2. 缓冲区里的主键**按主键排序**；
3. 按排序后的主键顺序回表——相邻主键大概率落在同一页或相邻页，随机读变近似顺序读。

不必攒齐全部主键才开始，分批处理。等值连接（配合 BKA）也能用。

```sql
SET optimizer_switch = 'mrr=on,mrr_cost_based=off';   -- 演示用：强制走 MRR
EXPLAIN SELECT * FROM t WHERE a BETWEEN 10 AND 1000;  -- Extra: Using MRR
```

**边界/代价**：

- `mrr` 默认 on，但 `mrr_cost_based` 默认 on——优化器**按成本决定**用不用，数据基本在缓冲池时随机/顺序差别不大，常不选 MRR；
- **覆盖索引不用 MRR**（根本不回表，官方明确）；虚拟生成列上的二级索引不支持；
- MRR 与 ICP 正交：ICP 减少回表**次数**，MRR 优化回表**顺序**，可同时生效。

**实践/追问**：追问：*MRR 和 ICP 区别？* 期望答案：ICP 在索引上提前过滤、少回表；MRR 把必须的回表按主键排序、随机 IO 转顺序 IO。一个治次数，一个治 IO 模式。

---

## 4. 最左前缀与索引有序性

### 4.1 结论：最左前缀不是规则，是复合键排序的必然

**结论**：联合索引 `(a, b, c)` 的叶子记录按"**先 a、a 相同再 b、(a,b) 相同再 c**"的字典序排列。因此只有从最左列开始、连续匹配，才能利用索引的有序性定位；跳过前导列或中途断档，后面的列就**全局无序**，无法用于定位。

**机制**：看索引记录的实际排列：

```
idx_abc (a, b, c) 叶子顺序：
(1,1,1) (1,1,5) (1,2,3) (1,2,9) (1,3,2) (2,1,7) (2,1,8) (2,2,1) ...
└────────── a 全局有序 ──────────┘
        a=1 内部 b 有序 ─┘
                 (a,b) 相同内部 c 有序 ─┘
```

- `WHERE a=1`：a 全局有序 → 二分定位到 a=1 的连续区间；
- `WHERE a=1 AND b=2`：a=1 区间内 b 有序 → 继续定位；
- `WHERE b=2`：b 全局无序（1,1,2,2,3,1,1,2...）→ 无法定位，只能全索引扫或全表扫；
- `WHERE a=1 AND c=3`：a 能定位，但 a=1 区间内 c 无序（b 断档）→ c 不能定位，**但 c 在索引里，可走 ICP 过滤**（3.2）。

### 4.2 匹配规则速判表

设索引 `idx_abc(a, b, c)`，下表"定位"指用于确定索引扫描范围（体现为 `key_len`），"ICP"指仅用于索引上过滤：

| 查询条件 | 用于定位的列 | 说明 |
| --- | --- | --- |
| `a=1` | a | 最左等值 |
| `a=1 AND b=2` | a, b | 连续等值 |
| `a=1 AND b=2 AND c=3` | a, b, c | 全匹配 |
| `b=2` 或 `c=3` | 无 | 跳过前导列（8.0.13+ 特定条件下可能 Skip Scan，见 4.4） |
| `a=1 AND c=3` | a | b 断档，c 走 ICP |
| `a>1 AND b=2` | a（范围） | 范围中断，b 走 ICP |
| `a=1 AND b>2 AND c=3` | a, b（范围） | b 范围后 c 无序，c 走 ICP |
| `a IN (1,2) AND b=2` | a, b | IN 展开为多个等值区间，每个区间内 b 仍有序 |
| `a=1 ORDER BY b` | a 定位 + b 有序 | 免 filesort |
| `a=1 ORDER BY c` | a 定位 | b 断档，c 无序 → filesort |
| `ORDER BY a, b` | a, b 有序 | 免 filesort |
| `ORDER BY b, a` | 无 | 与索引序不符 → filesort |

**范围中断的精确含义**：`a=1 AND b>2 AND c=3` 中，`(a=1, b>2)` 划定扫描区间；区间内 b 在变，c 随之无序，所以 c **不能用于定位**，但只要 c 在索引里就能 ICP 过滤、减少回表。"范围查询后的列完全用不上"是错误说法——用不上的是**定位**，不是**过滤**。

### 4.3 ORDER BY / GROUP BY 借索引有序性

**结论**：排序/分组能复用索引顺序时，省掉 filesort/临时表。条件是排序列与索引序**方向一致、前缀连续**（可被 WHERE 等值"固定"的前导列除外）。

```sql
EXPLAIN SELECT * FROM t WHERE a = 1 ORDER BY b;      -- 无 Using filesort（a 固定后 b 有序）
EXPLAIN SELECT * FROM t WHERE a = 1 ORDER BY b DESC; -- 反向扫索引（8.0 单列反向可行）
EXPLAIN SELECT * FROM t ORDER BY a ASC, b DESC;      -- 混合方向：普通 (a,b) 索引做不到
```

混合方向排序是 8.0 **降序索引**的用武之地（6.4）：建 `(a ASC, b DESC)` 即可正向扫描满足。`GROUP BY` 同理利用有序性（还可能走松散索引扫描）。EXPLAIN 与 filesort 的完整判读见 [查询优化与 EXPLAIN](query-optimization-and-explain.md)。

**边界/代价**：`ORDER BY` 列上有函数/表达式、方向与索引不符、前缀断档，都会退回 filesort；`LIMIT` 深分页即使走索引也要扫过前 N 条（治法见 [查询优化](query-optimization-and-explain.md)）。

### 4.4 key_len 与 Skip Scan

`key_len` 反映**实际用于定位的字节数**，可反推用了几个列：`INT NOT NULL` = 4，`BIGINT NOT NULL` = 8，可空列 +1，`VARCHAR(n)` utf8mb4 = 4n + 2（长度字节）+ 1（可空）。例如 `idx_abc` 三列均 `INT NOT NULL`，`key_len=8` 说明用了 a、b 两列定位。

**Index Skip Scan**（8.0.13 引入，源码见 8.0.13 的 `opt_range.cc` 中 `skip_scan` 相关实现，8.0.27 后随范围优化器拆分到 `sql/range_optimizer/group_index_skip_scan.cc`）：当前导列基数很低时，优化器可对每个前导列值"跳过"枚举，让后续列参与范围扫描。它有严格适用条件（单表、前导列不同取值少等），是优化器的成本选择，**不改变最左前缀的基本规则**，不能依赖它来省略前导列。

**实践/追问**：追问：*为什么范围查询会中断最左前缀？* 期望答案：复合键字典序下，范围列在变，其后列全局无序，无法定位；但仍在索引里的后续列可走 ICP 过滤。追问：*`a IN (1,2) AND b=3` 能用 b 吗？* 期望答案：能，IN 是多个等值区间，每个区间内 b 有序。

---

## 5. 索引失效场景：机制与成本两条线

**结论**：所谓"索引失效"分两类，混为一谈是面试大忌：

- **机制性失效**：条件无法映射到索引的有序性，引擎**没法**用索引定位（函数运算、隐式转换、左模糊）；
- **成本性放弃**：索引能用，但优化器估算**不划算**（低区分度的 `!=`/`NOT IN`/`IS NULL`、`OR` 连接非索引列），选择全表扫。这类"失效"随数据分布变化，不是绝对规则。

### 5.1 索引列上做函数 / 表达式运算（机制性）

索引存的是列的**原值**，`WHERE YEAR(created_at)=2024`、`WHERE id+1=10` 对列做了运算，原值的有序性帮不上忙。

```sql
-- 失效 → 改写为范围（保持列裸露）
SELECT * FROM orders WHERE created_at >= '2024-01-01' AND created_at < '2025-01-01';
SELECT * FROM t WHERE id = 9;                       -- 而不是 id+1=10
```

8.0.13+ 也可对表达式建**函数索引**（6.2），让"运算后的值"本身有序。

### 5.2 隐式类型转换（机制性，方向很重要）

官方类型转换规则：字符串与数字比较，**按浮点数（double）比较**。关键在于转换施加在谁身上：

| 写法 | 转换发生在 | 索引 |
| --- | --- | --- |
| 字符串列 = 数字常量（`phone = 13800000000`） | **列**被转成 double（等价于对列做函数） | **失效** |
| 数字列 = 字符串常量（`age = '30'`） | **常量**被转成数字，列不动 | **仍可用** |

官方解释字符串列为何失效："there are many different strings that may convert to the value 1, such as `'1'`, `' 1'`, or `'1a'`"——多个字符串映射到同一数字，索引的有序性无法定位。

```sql
CREATE TABLE conv (
  id BIGINT UNSIGNED NOT NULL AUTO_INCREMENT,
  phone VARCHAR(20) NOT NULL, age INT NOT NULL,
  PRIMARY KEY (id), KEY idx_phone (phone), KEY idx_age (age)
) ENGINE=InnoDB;

EXPLAIN SELECT * FROM conv WHERE phone = 13800000000;  -- idx_phone 失效（全表扫）
EXPLAIN SELECT * FROM conv WHERE phone = '13800000000';-- 正常走 idx_phone
EXPLAIN SELECT * FROM conv WHERE age = '30';           -- 仍走 idx_age
```

附带一个正确性陷阱：double 无法精确表示所有 64 位整数，官方示例 `'9223372036854775807' = 9223372036854775806` 结果为 1。大整数比较务必类型一致或显式 `CAST`。

### 5.3 隐式字符集转换（机制性）

两个不同字符集的字符串比较时，MySQL 按 **coercibility（可强制性）+ repertoire（字符集 repertoire）** 规则决定转换方向：列的 coercibility = 2、字面量 = 4、数字/时间 = 5，**值小者胜**；当一方字符集是另一方的子集时，**子集侧被转换为超集侧**（官方 coercibility 与 repertoire 页给出 ASCII ⊂ UNICODE 的转换规则；utf8mb3 是 utf8mb4 的子集，utf8mb3 在 8.0 已标记废弃）。

推论：**转换落在被索引列那一侧，就等价于对列做函数 → 失效**。

```sql
CREATE TABLE u8  (id INT PRIMARY KEY, code VARCHAR(32) CHARACTER SET utf8mb3, KEY idx_code(code)) ENGINE=InnoDB;
CREATE TABLE u8m (id INT PRIMARY KEY, code VARCHAR(32) CHARACTER SET utf8mb4, KEY idx_code(code)) ENGINE=InnoDB;

EXPLAIN SELECT * FROM u8 JOIN u8m ON u8.code = u8m.code;
-- u8.code（子集侧）被转换为 utf8mb4 → u8 侧 idx_code 失效
```

方向反过来（utf8mb4 列 = ascii/utf8mb3 常量）则转换常量，索引仍可用。**统一全库字符集为 utf8mb4** 是根治办法（见 [Schema 设计](schema-design-and-data-types.md)）。

> 核验说明：coercibility 数值、repertoire 子集转换规则均引自官方文档；"utf8mb3 列与 utf8mb4 列比较时转换 utf8mb3 侧"这一具体场景由上述规则推导，官方页未逐字描述该例，可用上面的 EXPLAIN 实测验证。

### 5.4 左模糊 LIKE '%x'（机制性，但有例外）

`LIKE '%etrunia'` 前缀未知，无法定位。但注意两点：`LIKE 'x%'` 可以走索引范围；若查询能被索引覆盖，`%x` 也可能走**全索引扫描**（`Using index`）——索引树比表小，扫索引仍比全表扫便宜。所以"左模糊一定全表扫"不准确。ICP 场景下左模糊条件还能在索引上过滤（3.2 的 lastname 例）。

### 5.5 OR 连接非索引列（多为成本性）

`WHERE a=1 OR pad='x'`（pad 无索引）：a 的索引无法覆盖 pad 条件，通常全表扫。若 OR 两侧**都有索引**，优化器可能走 `index_merge` union。同列 OR 可改写为 IN。

### 5.6 != / NOT IN / IS NULL（成本性，绝非绝对失效）

- `IS NULL` **可以**走索引（`ref_or_null` 访问方法），"is null 一定失效"是错的；
- `!=`/`NOT IN`/`IS NOT NULL` 能否走索引取决于**区分度与回表成本**：排除的值占比小（命中行多）→ 回表不划算 → 全表扫；排除占比大（命中行少）或覆盖索引 → 可能走索引。

```sql
EXPLAIN SELECT * FROM t WHERE a != 1;        -- 多数行 a≠1 → 倾向全表扫
EXPLAIN SELECT a, b, c FROM t WHERE a != 1;  -- 覆盖索引 → 可能走 idx_abc 全索引扫
```

**实践/追问**：追问：*索引失效是绝对的吗？* 期望答案：分机制性（函数/转换/左模糊，无法定位）与成本性（优化器估算放弃），后者随数据分布变化；判断要看 EXPLAIN 而非背清单。追问：*为什么字符串列=数字失效，反过来不失效？* 期望答案：转换施加在列上 vs 常量上的区别（5.2）。

---

## 6. 索引类型与 8.0 新特性

版本归属一览（均经官方文档/源码核验）：

| 特性 | 版本 | 一句话 |
| --- | --- | --- |
| ICP / MRR / BKA | 5.6 | 索引过滤下推 / 回表排序 / 批量键访问 |
| 函数索引（functional key parts） | **8.0.13** | 索引表达式值，底层隐藏虚拟生成列 |
| 不可见索引（invisible indexes） | 8.0 | 优化器忽略但仍维护，安全删索引 |
| 降序索引（descending indexes） | 8.0 | DESC 不再被忽略，真正降序存储 |
| Index Skip Scan | 8.0.13 | 前导列低基数时跳过枚举 |

### 6.1 前缀索引：用截断换体积

**结论**：对长字符串列只索引前 N 个字符，索引更小、写更快，代价是**区分度下降**且**无法覆盖、无法保证全列有序**。

```sql
CREATE INDEX idx_remark_prefix ON orders (remark(10));
-- 选 N：让前缀区分度逼近全列
SELECT COUNT(DISTINCT LEFT(remark, 10)) / COUNT(*) AS sel_10,
       COUNT(DISTINCT LEFT(remark, 20)) / COUNT(*) AS sel_20,
       COUNT(DISTINCT remark)            / COUNT(*) AS sel_full
FROM orders;
```

**机制与边界**：

- 索引里只有截断值。官方明确：搜索词超过前缀长度时，"the index is used to exclude non-matching rows, and the remaining rows are examined for possible matches"——即先用前缀排除，再回表复核完整值。
- **无法覆盖**：索引没有完整列值，`SELECT remark` 必须回表（机制必然）。
- **无法用于 ORDER BY/GROUP BY 的全列排序**：前缀相同而后缀不同的行，索引序不等于全列序（机制必然）。
- `UNIQUE` 前缀索引的唯一性**只约束前缀长度内**（官方明确），可能误伤后缀不同的合法值。
- 长度限制：REDUNDANT/COMPACT 行格式 767 字节，DYNAMIC/COMPRESSED 3072 字节；`BLOB`/`TEXT` 必须指定前缀。注意限制按**字节**，而 `VARCHAR` 前缀长度按**字符**——utf8mb4 下 `col(768)` 是 3072 字节。

> 核验说明："无法覆盖"可由机制直接推出；"无法用于 ORDER BY/GROUP BY"在本文核验的官方页（column-indexes、create-index）未逐字写明，此处按机制推导给出，可用 EXPLAIN 实测。

**实践/追问**：追问：*前缀索引有什么代价？* 期望答案：区分度下降、不能覆盖、不能用于全列排序/分组、唯一性只到前缀；用区分度 SQL 选 N。

### 6.2 函数索引（8.0.13）：索引"运算后的值"

**结论**：8.0.13 起可以对**表达式**建索引，官方原话："Functional indexes are implemented as **hidden virtual generated columns**"——底层是一个隐藏的虚拟生成列，索引建在该列上。虚拟列本身不占存储，索引照常占空间。

```sql
CREATE TABLE users (
  id BIGINT UNSIGNED NOT NULL AUTO_INCREMENT,
  name VARCHAR(64) NOT NULL,
  PRIMARY KEY (id)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

CREATE INDEX idx_name_upper ON users ((UPPER(name)));   -- 注意双层括号
EXPLAIN SELECT * FROM users WHERE UPPER(name) = 'TOM';  -- 走 idx_name_upper
```

**边界/代价**（官方明确）：

- 表达式必须用**双层括号**与列/前缀区分；不能是纯列名；查询里的表达式要与索引表达式**完全一致**才能命中；
- **不能进主键**（主键要求 stored 生成列，函数索引是 virtual）；不能用于外键；
- 每个函数 key part **计入表列数上限**；继承生成列限制（不允许子查询、参数、变量、存储函数）；不能引用列前缀；
- `SPATIAL`/`FULLTEXT` 不支持函数 key part；含函数 key part 的 `UNIQUE NOT NULL` 索引不能被提升为隐式主键。

**实践/追问**：追问：*函数索引底层是什么？* 期望答案：隐藏虚拟生成列 + 其上的索引；所以有生成列的种种限制，且计入列数上限。它和 5.1 的"改写 SQL 保持列裸露"是两条路，优先改写（零额外存储）。

### 6.3 不可见索引（8.0）：安全删索引的后悔药

**结论**：把索引设为 `INVISIBLE`，**优化器忽略它，但索引照常维护、唯一约束照常生效**。用于"先试删、观察、再真删"的安全流程。

```sql
ALTER TABLE t ALTER INDEX idx_abc INVISIBLE;   -- 元数据操作，瞬时
-- 观察慢日志 / EXPLAIN / Performance Schema 一段时间
ALTER TABLE t ALTER INDEX idx_abc VISIBLE;     -- 发现需要 → 秒级回滚
-- 确认无用 → DROP INDEX idx_abc ON t;
```

**机制与边界**（官方明确）：

- 开关 `optimizer_switch` 的 `use_invisible_indexes` 默认 off；可用 hint 单查询临时启用：`SELECT /*+ SET_VAR(optimizer_switch='use_invisible_indexes=on') */ ...`；
- **主键不能不可见**——包括隐式主键（无显式 PK 时的第一个全 `NOT NULL` 唯一索引），否则报 `ERROR 3522`；
- 可见性不影响维护：不可见的唯一索引仍阻止重复插入；
- 相比"drop 再 add"（大表上昂贵），invisible/visible 是快速原地操作。

**实践/追问**：追问：*怎么安全地删一个疑似无用的索引？* 期望答案：先设 INVISIBLE 观察（慢日志、EXPLAIN、P_S），确认无影响再 DROP；需要时秒级 VISIBLE 回滚。直接 DROP 的风险是重建昂贵且可能打挂线上查询。

### 6.4 降序索引（8.0）：混合方向排序的正解

**结论**：8.0 之前 `DESC` 被解析但**忽略**（官方："DESC in an index definition is no longer ignored"）；8.0 起真正按降序存储 key，混合方向 `ORDER BY` 可以正向扫描完成。

```sql
CREATE INDEX idx_a_asc_b_desc ON t (a ASC, b DESC);
EXPLAIN SELECT * FROM t ORDER BY a ASC, b DESC;  -- 正向扫描，无 filesort
```

**机制与边界**（官方明确）：

- 此前反向扫索引（backward index scan）有性能代价，EXPLAIN 会显示 `Backward index scan`；降序索引让混合方向也能**正向**扫；
- **仅 InnoDB** 支持；仅 BTREE，HASH/FULLTEXT/SPATIAL 不支持；
- **change buffer 不支持**：二级索引含降序 key 列、或主键含降序列时，该索引不能用 change buffer（呼应 6.5）；
- InnoDB 内部 SQL 解析器不用降序索引（全文检索的 `FTS_DOC_ID` 索引不能降序）；
- 无 `GROUP BY` 的 `MIN()/MAX()` 优化不使用含降序 key part 的索引。

**实践/追问**：追问：*8.0 前 `ORDER BY a ASC, b DESC` 怎么办？* 期望答案：普通索引无法同时满足两个方向，只能 filesort（或反向扫单列）；8.0 建混合方向降序索引解决。

### 6.5 唯一索引 vs 普通索引：写入差异的根源是 change buffer

**结论**：唯一索引写入时**必须读目标页做唯一性检查**，因此**不能用 change buffer**；普通二级索引在目标页不在缓冲池时可以把变更先缓存起来，写多读少场景下写入更省 IO。

**机制**：change buffer 缓存"目标页不在缓冲池"的二级索引变更（insert/delete-mark/purge），等页被读入时再合并（详见 [Buffer Pool 与内存](buffer-pool-and-memory.md)）。源码证据直接写在 `ibuf0ibuf.cc#ibuf_insert` 的注释里："**Does not do it if the index is clustered or unique**"——聚簇索引和唯一索引都不走 change buffer。原因：唯一性检查必须确认页内没有重复键，这要求**立刻读页**，缓存变更无从谈起。`innodb_change_buffering` 默认 `all`，`innodb_change_buffer_max_size` 默认 25（上限 50，占缓冲池百分比）。

**边界/代价**：

- 唯一索引的读侧等值查找找到第一条即停（普通索引还要继续找下一条），略快；写侧因无法 change buffer 可能更慢——**读写收益方向相反**；
- 不要为写入性能把唯一约束降级成普通索引 + 应用层判重：数据库级唯一性是正确性防线，应用判重在并发下不可靠。性能差距只在"页不在缓冲池的随机写"显著，数据热起来后差别很小。

**实践/追问**：追问：*唯一索引为什么写入可能更慢？* 期望答案：唯一性检查必须读页 → 不能用 change buffer；普通二级索引可缓存变更延迟合并。追问：*那该不该用唯一索引？* 期望答案：业务需要唯一约束就用，正确性优先；change buffer 收益是特定场景的副产品。

---

## 7. 索引设计实践

### 7.1 区分度（选择性）：索引值不值得建

**结论**：区分度 = `COUNT(DISTINCT col) / COUNT(*)`，越接近 1 越值得索引。性别、状态这类低区分度列单独建索引通常无意义（优化器多半放弃，见 5.6），但可以作为联合索引的一部分。

```sql
SELECT COUNT(DISTINCT user_id) / COUNT(*) AS sel_user,
       COUNT(DISTINCT status)  / COUNT(*) AS sel_status
FROM orders;
```

### 7.2 联合索引列顺序：等值在前、范围在后、覆盖高频

**结论**：列顺序没有银弹，按目标查询集推导，经验法则：

1. **等值查询列在前，范围查询列在后**——范围列会中断其后列的定位（4.2），把范围列放最后，让前面的等值列充分定位；
2. 等值列之间，**区分度高的优先**（更快收敛扫描区间）；
3. 把高频查询要 SELECT 的列尽量纳入，争取**覆盖**（3.1）；
4. 排序列接在等值列之后，借索引序免 filesort（4.3）。

例：高频查询 `WHERE user_id=? AND status=? ORDER BY created_at DESC LIMIT 20` → 索引 `(user_id, status, created_at)`：两个等值列定位，created_at 借序免排序。若建成 `(created_at, user_id, status)`，范围/排序列在前，等值列反而用不上。

### 7.3 索引数量：不是越多越好

**结论**：每个索引都是一棵独立 B+ 树，索引越多，**写放大、空间、优化器选择成本**越高。

| 代价 | 说明 |
| --- | --- |
| 写放大 | 一次 INSERT/UPDATE 要维护所有相关索引；非唯一二级索引可用 change buffer 缓解（6.5），唯一索引不行 |
| 空间 | 每棵树占页；长主键还会放大所有二级索引（2.3） |
| 缓冲池竞争 | 更多索引页挤占数据页缓存 |
| 优化器成本 | 候选索引越多，估算与选择开销越大，选错概率上升 |

经验上单表索引控制在个位数（非硬规则，按查询集定）；定期清理冗余索引——`(a)` 与 `(a,b)` 并存时 `(a)` 通常冗余（最左前缀可替代），可用 `sys.schema_unused_indexes`、`sys.schema_redundant_indexes` 辅助发现，删除走 6.3 的不可见流程。

### 7.4 自增主键 vs UUID：页分裂决定的写入命运

**结论**：InnoDB 强烈推荐**短、单调递增**的主键（典型 `BIGINT UNSIGNED AUTO_INCREMENT`）；随机 UUID 作主键会引发频繁页分裂与碎片，并放大所有二级索引。

**机制**：聚簇索引按主键物理有序（2.1）。自增主键的插入永远追加到最右叶子页，页满才开新页，填充率高、顺序写；随机 UUID 的插入落在树的任意位置：

```
自增插入 70（最右页已满）：
页P: [10][20][30][40][50][60] → 开新页 [70]，P 保持满，顺序写

随机插入 35（中间页已满）：
页P: [10][20][30] │ 新页P': [35][40][50][60]
     分裂成两个半满页 → 碎片 + 随机 IO + 写放大
```

UUID 的额外代价：36 字符字符串主键 vs 8 字节 BIGINT，**每个二级索引都携带主键**（2.3），空间放大是全局的。

**边界/代价**：

- 自增主键在分库分表下会冲突，需要分布式 ID（Snowflake、号段等，见 [分布式 ID 生成](../distributed-systems/distributed-id-generation.md)）；
- 需要"不可猜测/客户端预生成"的场景可用 **UUIDv7 / 时间有序 UUID**——保留时间前缀的单调性，兼顾随机外观与插入局部性；
- 极高并发下单调主键的最右页可能成为热点（页锁竞争），这是另一层权衡。

主键类型与长度的完整讨论见 [Schema 设计与数据类型](schema-design-and-data-types.md)。

### 7.5 设计检查清单

| 检查项 | 要点 |
| --- | --- |
| 主键 | 显式、短、单调递增；避免随机 UUID |
| 区分度 | 低区分度列不单独建索引 |
| 联合顺序 | 等值前、范围后、覆盖高频、排序借序 |
| 覆盖 | 高频查询尽量 Using index，但不为 SELECT * 建全列索引 |
| 数量 | 控制总数，清理冗余/未用索引 |
| 删除 | 先 INVISIBLE 观察再 DROP |
| 字符集 | 全库统一 utf8mb4，避免隐式转换 |
| 长字符串 | 前缀索引 + 区分度选 N，记住不能覆盖/排序 |

**实践/追问**：追问：*为什么推荐自增主键？* 期望答案：追加写避免页分裂与碎片、顺序 IO、短主键减小所有二级索引；UUID 随机插入分裂频繁且主键过长。追问：*联合索引顺序怎么定？* 期望答案：按查询集，等值前范围后、高区分度优先、兼顾覆盖与排序。

---

## 8. 高频追问集

**Q1：为什么用 B+ 树，不用 B 树 / 红黑树 / 哈希 / 跳表？**
期望答案：磁盘 IO 视角。B+ 树非叶不存数据 → 扇出约千 → 树高 3~4 → IO 少；叶子链表天然范围查询。B 树非叶存数据扇出小树更高；红黑树二叉树高 ~24 IO 多；哈希无序不支持范围/排序/最左前缀；跳表内存友好磁盘不友好（节点分散无页式扇出）。

**Q2：什么是回表？覆盖索引怎么免回表？**
期望答案：二级索引叶子存索引列+主键，拿主键再查聚簇索引取整行叫回表（两棵树查找）。查询列全在索引里（含主键，索引扩展）就不回表，Extra 显示 Using index。

**Q3：最左前缀为什么？范围为什么中断？**
期望答案：复合键字典序，跳过前导列或断档后后续列全局无序无法定位。范围列在变，其后列无序，不能定位但可 ICP 过滤。IN 是多等值区间，不中断。

**Q4：索引什么时候失效？**
期望答案：分机制性（列上函数/表达式、字符串列=数字的隐式转换、子集侧字符集转换、左模糊）与成本性（低区分度 !=/NOT IN/IS NULL、OR 非索引列，优化器估算放弃）。后者随数据分布变化，看 EXPLAIN 不背清单。

**Q5：联合索引顺序怎么定？**
期望答案：等值列在前、范围列在后；等值列间高区分度优先；纳入高频 SELECT 列争取覆盖；排序列接等值列后借序免 filesort。按查询集推导，无银弹。

**Q6：为什么推荐自增主键？UUID 有什么问题？**
期望答案：自增追加写避免页分裂、顺序 IO、填充率高；短主键减小所有二级索引。UUID 随机插入频繁分裂产生碎片与随机 IO，36 字符主键全局放大二级索引。分布式用 Snowflake/号段，或 UUIDv7 保单调。

**Q7：ICP 解决什么？和覆盖索引、MRR 什么区别？**
期望答案：ICP 把能用索引列求值的 WHERE 下推引擎层，回表前过滤，减少回表次数（5.6+，Using index condition，InnoDB 仅二级索引）。覆盖索引消灭回表（Using index）；MRR 把必须的回表按主键排序、随机转顺序（Using MRR）。

**Q8：二级索引为什么存主键不存行物理指针？**
期望答案：页分裂/合并移动行，物理指针要更新所有二级索引，写放大不可接受；主键值稳定写时零维护，代价是回表多一次 B+ 树查找。MyISAM 才存物理地址。

**Q9：唯一索引为什么写入可能更慢？**
期望答案：唯一性检查必须读目标页 → 不能用 change buffer（源码 ibuf0ibuf.cc#ibuf_insert 注释明确）；普通二级索引可缓存变更延迟合并。但唯一约束是正确性防线，不该为性能降级。

**Q10：怎么安全删索引？**
期望答案：先 ALTER INDEX ... INVISIBLE（优化器忽略但仍维护），观察慢日志/EXPLAIN/P_S，确认无用再 DROP，需要时秒级 VISIBLE 回滚。主键（含隐式）不能不可见。

**Q11：3 层 B+ 树千万级行怎么算？**
期望答案：16KB 页、BIGINT 主键，源码口径非叶记录 = 5B 记录头 + 8B key + 4B 子页号 = 17B → 扇出 ~960；叶子 ~1KB/行 ≈ 15 行/页；960×960×15 ≈ 1380 万。流行"2000 万"是按 6B 指针（实为 FIL 地址）、忽略记录头的粗估（扇出 1170/1200）。是量级估算，随行宽/主键长度/填充率变化，面试说"千万级"。

**Q12：前缀索引的代价？**
期望答案：区分度下降、不能覆盖、不能用于全列 ORDER BY/GROUP BY、UNIQUE 只约束前缀；用 COUNT(DISTINCT LEFT(col,N))/COUNT(*) 选 N；BLOB/TEXT 必须前缀。

---

## 9. 参考资料

官方文档（dev.mysql.com，核验时使用 Oracle 官方镜像 docs.oracle.com/cd/E17952_01/mysql-8.0-en/）：

- [InnoDB Index Types（聚簇/二级索引、GEN_CLUST_INDEX、6 字节 row ID）](https://dev.mysql.com/doc/refman/8.0/en/innodb-index-types.html)
- [Index Condition Pushdown Optimization](https://dev.mysql.com/doc/refman/8.0/en/index-condition-pushdown-optimization.html)
- [Multi-Range Read Optimization](https://dev.mysql.com/doc/refman/8.0/en/mrr-optimization.html)
- [Use of Index Extensions](https://dev.mysql.com/doc/refman/8.0/en/index-extensions.html)
- [CREATE INDEX（functional key parts 8.0.13、隐藏虚拟生成列、前缀）](https://dev.mysql.com/doc/refman/8.0/en/create-index.html)
- [Column Indexes（前缀长度限制、BLOB/TEXT 前缀）](https://dev.mysql.com/doc/refman/8.0/en/column-indexes.html)
- [Invisible Indexes](https://dev.mysql.com/doc/refman/8.0/en/invisible-indexes.html)
- [Descending Indexes](https://dev.mysql.com/doc/refman/8.0/en/descending-indexes.html)
- [InnoDB Change Buffer](https://dev.mysql.com/doc/refman/8.0/en/innodb-change-buffer.html)
- [Type Conversion in Expression Evaluation](https://dev.mysql.com/doc/refman/8.0/en/type-conversion.html)
- [Collation Coercibility in Expressions](https://dev.mysql.com/doc/refman/8.0/en/charset-collation-coercibility.html) / [Character Set Repertoire](https://dev.mysql.com/doc/refman/8.0/en/charset-repertoire.html)
- [WL#5639: Enable Index Condition Pushdown（Affects: Server-5.6）](https://dev.mysql.com/worklog/task/?id=5639)

源码锚点（`mysql/mysql-server`，8.0 分支，路径相对 `storage/innobase/` 或 `sql/`）：

| 锚点 | 用途 |
| --- | --- |
| `btr/btr0cur.cc#btr_cur_search_to_nth_level` | 根→叶逐层定位 |
| `page/page0cur.cc#page_cur_search_with_match` | 页内二分（页目录） |
| `include/page0page.h`（`PAGE_DIR_SLOT_SIZE=2`、`MIN/MAX_N_OWNED=4/8`） | 页目录槽与分组 |
| `rem/rec.h`（`REC_N_NEW_EXTRA_BYTES=5`、`REC_NODE_PTR_SIZE=4`） | 非叶记录头 5B、B+ 树子页号 4B |
| `include/fil0types.h`（`FIL_ADDR_SIZE=6`） | FIL 地址 6B（段头/链表节点用，非 B+ 树子页指针） |
| `btr/btr0cur.cc#btr_cur_optimistic_insert` / `#btr_cur_pessimistic_insert` | 插入与页分裂入口 |
| `btr/btr0btr.cc#btr_page_split_and_insert` / `#btr_root_raise_and_insert` | 页分裂 / 根分裂抬高树高 |
| `row/row0sel.cc#row_search_mvcc` → `#row_search_idx_cond_check` | ICP 判定（ICP_MATCH/NO_MATCH/OUT_OF_RANGE） |
| `dict/dict0dict.cc`（追加 `DB_ROW_ID`、建 `GEN_CLUST_INDEX`） | 隐藏聚簇索引 |
| `include/dict0boot.ic#dict_sys_get_new_row_id`（声明在 `dict0boot.h`） | 全局行 ID 分配，每 256 次刷盘 |
| `include/data0type.h`（`DATA_ROW_ID_LEN=6`） | 行 ID 6 字节 |
| `ibuf/ibuf0ibuf.cc#ibuf_insert`（"Does not do it if the index is clustered or unique"） | 唯一/聚簇索引不走 change buffer |
| `sql/range_optimizer/range_optimizer.cc#test_quick_select` | 范围访问选择 |

**版本与源码组织说明**：范围优化器原在 `sql/opt_range.cc`，**8.0.27 起拆分**到 `sql/range_optimizer/` 目录（经 8.0.26/8.0.27 标签核验：8.0.26 仍有 opt_range.cc，8.0.27 已为 range_optimizer.cc）；引用旧资料时注意文件名。8.4 LTS 分支已核验 `btr_cur_search_to_nth_level`、`range_optimizer.cc` 等锚点仍在；9.x 创新版延续上述特性，本文未逐版核验其源码。文中扇出/容量按源码口径估算（4B 子页号 + 5B 记录头 → 扇出 ~960、三层 ~1380 万，千万级），流行"2000 万"粗估口径已单独标注假设；前缀索引不能排序/覆盖、utf8mb3↔utf8mb4 比较转换方向两处为机制推导（已在正文标注），其余结论均对照官方文档或源码核验。

---

## 附：一页速记

1. **索引结构由磁盘 IO 决定**：页=IO 单位，树高≈IO 次数；B+ 树非叶只存记录头+key+4B 子页号（17B）→ 扇出 ~960 → 3 层 ~1380 万（千万级；流行"2000 万"是按 6B 指针、忽略记录头的粗估）。
2. **B+ 树 vs 其他**：B 树非叶存数据扇出小；红黑树二叉树高 IO 多；哈希无序；跳表内存友好磁盘不友好。
3. **聚簇索引叶子=整行**，主键即聚簇；无主键选全 NOT NULL 唯一索引，否则隐藏 GEN_CLUST_INDEX + 6 字节 DB_ROW_ID。
4. **二级索引叶子=索引列+主键** → 回表走第二棵树；存主键不存物理指针，免疫页分裂；索引扩展自动带上主键。
5. **三件套治回表**：覆盖索引（Using index，回表=0）、ICP（Using index condition，索引上先过滤减少回表，5.6+，仅二级索引）、MRR（Using MRR，回表按主键排序随机转顺序）。
6. **最左前缀=复合键字典序**：等值连续可定位，范围中断定位但后续列可 ICP；IN 不中断；ORDER BY/GROUP BY 借索引序免 filesort。
7. **失效分两类**：机制性（列上函数、字符串列=数字、子集侧字符集转换、左模糊）vs 成本性（!=/NOT IN/IS NULL/OR，优化器估算）；看 EXPLAIN 不背清单。
8. **8.0 新特性**：函数索引 8.0.13（隐藏虚拟生成列）、不可见索引（安全删索引）、降序索引（混合方向排序，不能用 change buffer）。
9. **唯一索引不能用 change buffer**（唯一性检查必须读页，ibuf_insert 源码明确）；普通二级索引可缓存变更。
10. **设计**：短单调主键（自增 BIGINT，忌随机 UUID）；等值前范围后、高区分度优先、覆盖高频；索引不是越多越好；删索引先 INVISIBLE 观察。
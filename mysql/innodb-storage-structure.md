# InnoDB 存储结构：从表空间到行记录

> 一句话概括：InnoDB 把磁盘组织成「表空间 → 段 → 区 → 页 → 行」五层结构，页（默认 16KB）是 IO 与缓存的最小单位；页内记录格式决定一页能装多少行，一页装多少行决定 B+ 树高度——「为什么 2000 万行」「行太长会怎样」「页分裂」这些面试题，本质上都是这条链路上的算术题。

预计阅读时间：大约 65 分钟

所属主题：[MySQL 常见面试题总结](summary.md)

本文以 MySQL 8.0（InnoDB）为基线。源码锚点采用「源码文件#函数名」格式，全部对照 GitHub `mysql/mysql-server` 的 `8.0` 分支下载核验；8.4 LTS / 9.x 的差异在文中单独注明。写作时 dev.mysql.com 恰好全站故障，官方文档结论通过官方页面的搜索快照与官方镜像交叉核对，详见文末「参考资料」的核验说明。

---

## 0. 阅读路线

| 读者 | 建议章节 | 关注点 |
| --- | --- | --- |
| 初级（刚接触 InnoDB） | 1.1~1.4、2.1、3.1、7 | 记住五层层次、页的长相、四种行格式的名字与默认值 |
| 中级（日常开发） | 2、3、4 全部，5.1、6.1~6.3 | 页内如何定位记录、溢出页机制、2000 万估算、分裂与插入顺序 |
| 高级（源码 / 深度面试） | 1.2 段管理、2.2~2.7 偏移与源码、3.2 位布局、4.1~4.3、5.1 扇出校正、6.2~6.4 | 每个字节偏移的出处、8126 的推导、分裂方向判定、合并阈值 |
| 选型 / 架构 | 1.1 表空间形态、3.5 COMPRESSED、4.4、5.2、6.5 | 行格式与主键选型、大表治理、碎片与重建代价 |

目录：

1. 逻辑存储层次：表空间 → 段 → 区 → 页 → 行
2. 页结构：解剖一个 16KB 索引页
3. 行格式：REDUNDANT / COMPACT / DYNAMIC / COMPRESSED
4. 溢出页：长行去哪里
5. 为什么「单表约 2000 万行」
6. 页分裂与合并
7. 高频追问集
8. 参考资料
附：一页速记

---

## 1. 逻辑存储层次：表空间 → 段 → 区 → 页 → 行

### 1.1 全景结论

**结论**：InnoDB 的空间管理是「逻辑分层、物理落地」——表空间是物理文件，段是逻辑分配单位，区是连续页的批量单位，页是 IO 单位，行是页内的记录。面试时按这条链从上往下讲，再挑一层深入，比零散背诵有效得多。

```mermaid
flowchart TD
    TS["表空间 Tablespace<br/>ibdata1 / t.ibd / undo_001 ..."] --> SEG["段 Segment<br/>叶子段 + 非叶子段（每个索引两个）<br/>回滚段（undo 表空间）"]
    SEG --> EXT["区 Extent<br/>64 个物理连续页 = 1MB（16KB 页）"]
    EXT --> PG["页 Page<br/>16KB，IO 与 buffer pool 的最小单位"]
    PG --> REC["行 Record<br/>页内按主键有序的单向链表"]
```

8.0 默认形态下的五类表空间：

| 表空间 | 物理文件 | 存什么（8.0） | 关键事实 |
| --- | --- | --- | --- |
| 系统表空间 | `ibdata1`（`innodb_data_file_path`，默认 12M 自增） | change buffer、doublewrite（8.0.20 之前）、历史遗留 undo | 8.0 数据字典已迁到 `mysql.ibd`；undo 不再允许放系统表空间 |
| 独立表空间 | `表名.ibd` | 一张表的数据 + 全部索引（聚簇 + 二级） | `innodb_file_per_table` 默认 ON（5.6 起）；DROP/TRUNCATE 可释放磁盘；支持 DYNAMIC/COMPRESSED |
| 通用表空间 | 自定义 `.ibd` | 多张表共享一个文件 | `CREATE TABLESPACE ts ADD DATAFILE 'ts.ibd'`；支持所有行格式 |
| undo 表空间 | `undo_001`、`undo_002` | 回滚段（undo log） | 8.0 默认 2 个、最少 2 个；`innodb_undo_log_truncate` 默认 ON，超过 `innodb_max_undo_log_size`（默认 1GiB）自动截断；8.0.14 起可 `CREATE UNDO TABLESPACE` |
| 临时表空间 | `ibtmp1` + `#innodb_temp/temp_*.ibt` | `ibtmp1`：用户临时表的回滚段；会话临时表空间：用户临时表与优化器内部临时表的磁盘部分 | 8.0.13 起会话临时表空间池化，会话断开即截断归还 |

两个容易过时的认知要更新：

- **8.0 的数据字典（DD）是事务性的，存在 `mysql.ibd`**，不再是 5.7 时代 ibdata1 里的 SYS_* 系统表，`.frm` 文件也被取消；每个表空间里还有一棵 SDI（Serialized Dictionary Information）B+ 树，存放本表空间对象的序列化字典信息。
- **undo 独立且可截断**是 8.0 的硬默认：最少 2 个 undo 表空间，才能「一个下线截断、另一个继续服务」。长事务（如 mysqldump）把 undo 撑大后能回收磁盘，而不是永远留在 ibdata1 里。undo 的内部机制见 [redo-undo-and-binlog](redo-undo-and-binlog.md)。

**追问：为什么 8.0 强制 undo 独立表空间？**
期望答案：为了可截断回收（`innodb_undo_log_truncate`），避免偶发大事务把系统表空间撑大后无法收缩；两个是截断轮换的下限。这是「默认值变更背后的工程动机」类问题，答出动机比答出数字加分。

### 1.2 段：索引的空间分配单位

**结论**：段（segment）是表空间内的逻辑分配单位。**每个 B+ 树索引有两个段：叶子节点段（数据段）和非叶子节点段（索引段）**；回滚段是 undo 表空间里的另一类段。

机制（源码可查）：

- 两个段的「段头」（FSEG header，各 10 字节，`FSEG_HEADER_SIZE = 10`，fsp0types.h）放在**索引根页**的 Page Header 之后：`PAGE_BTR_SEG_LEAF`（页内偏移 36）与 `PAGE_BTR_SEG_TOP`（偏移 46），各自指向一个 inode 条目（page0types.h）。
- inode 条目（fsp0fsp.h）记录：段 ID、三条区链表——`FSEG_FREE`（本段独占的空闲区）、`FSEG_NOT_FULL`（部分使用的区）、`FSEG_FULL`（用满的区），以及一个**碎片页数组 `FSEG_FRAG_ARR`**。
- 碎片数组槽位数 `FSEG_FRAG_ARR_N_SLOTS = FSP_EXTENT_SIZE / 2`，16KB 页下就是 **32**：段在小的时候按页从零散的碎片区（FREE_FRAG）里分配，**用满 32 个碎片页后，改为按整区（extent）分配**。
- 段还有一个保留因子 `fseg_reserve_pct`（默认 12.5%）：维持段内一定比例的空闲页，供顺序插入时快速分配。

**边界 / 代价**：为什么不一开始就按区分配？一张只有几页的小表会白白占住 1MB；为什么长大后要按区？整区分配保证物理连续、顺序 IO，并减少空间位图的碎片。**「先零散后整区」是空间利用率与 IO 连续性的折中**。

**实践 / 追问：DELETE 大量数据后 .ibd 为什么不缩小？**
期望答案：页被释放后回到段/表空间的空闲链表，供后续插入复用，但文件本身不收缩；要归还磁盘需要重建表（`OPTIMIZE TABLE` / `ALTER TABLE ... ENGINE=InnoDB`，见 6.5 与 [ddl-and-online-schema-change](ddl-and-online-schema-change.md)）。

### 1.3 区：64 个连续页

**结论**：区（extent）是**物理连续的 64 个页**。16KB 页下 1 区 = 1MB；区是空间管理的批量单位，页才是 IO 单位。

`FSP_EXTENT_SIZE` 的源码注释直接给出了页大小与区大小的对应表（fsp0types.h，原文照录）：

| 页大小 | 区内页数 | 区大小 |
| --- | --- | --- |
| 4 KiB | 256 | 1 MiB |
| 8 KiB | 128 | 1 MiB |
| 16 KiB | 64 | 1 MiB |
| 32 KiB | 64 | 2 MiB |
| 64 KiB | 64 | 4 MiB |

即：**页 ≤16KB 时区恒为 1MB，页更大时区跟着变大**——「1MB = 64 页」只在默认 16KB 页下成立，这是很多资料不讲的前提。

区的状态由 XDES（extent descriptor）条目描述，每条目 40 字节：8 字节 ID + 12 字节链表节点 + 4 字节状态 + 16 字节位图（**每页 2 bit**：free 位与 clean 位，fsp0fsp.h `XDES_BITS_PER_PAGE = 2`）。状态机为 `XDES_FREE → XDES_FREE_FRAG / XDES_FULL_FRAG → XDES_FSEG`（被某个段独占）。表空间前几页是固定的管理页（fsp0types.h）：**页 0 是 FSP_HDR**（表空间头 + 第一批 XDES 条目）、**页 1 是 IBUF_BITMAP**（change buffer 位图）、**页 2 是 INODE**（`FSP_FIRST_INODE_PAGE_NO = 2`）。

**追问：为什么要有区这一层，直接管理页不行吗？**
期望答案：可以但代价高——按页分配会产生大量物理不连续，范围扫描退化为随机 IO；按区批量分配让「一次扫描一个区」基本顺序读，同时把空间位图的粒度从页降到区，管理开销更小。

### 1.4 页：为什么是磁盘 IO 的最小单位

**结论**：InnoDB 读写磁盘、buffer pool 缓存、checksum 校验、doublewrite 保护，全部以页为单位；默认页 16KB，由 `innodb_page_size` 在**实例初始化时**指定（4K/8K/16K/32K/64K），之后不能更改。

机制：

- buffer pool 的管理单元是页（`buf_block_t`）。读一行时若页不在内存，就把**整页 16KB** 从磁盘读入（buf 层经 fil 层发起 IO）；写回（flush）同样整页写出。**不存在「只读半页」的路径**，所以页是 IO 最小单位。
- 16KB 是 4KB 文件系统块 / SSD 页的整数倍，一次页 IO 对齐底层块设备；页头页尾的 checksum 与 LSN（见 2.7）也以整页为校验范围。
- 页大小是**树高与读放大的折中**：页越大，单页容纳的记录越多、B+ 树越矮、点查 IO 次数越少；但每次随机读搬进来的无用字节越多（读放大），脏页刷盘粒度也越大。页越小则树越高、点查 IO 次数越多。16KB 是 OLTP 场景的默认平衡点。

**边界 / 代价**：

- 32K/64K 页**不支持 `ROW_FORMAT=COMPRESSED`**；64K 页的最大行大小约 16KB（源码 `REC_MAX_DATA_SIZE - 1 = 16383`，见 4.1），而不是 8KB。
- 改页大小只能重建实例（逻辑导出导入），不是在线参数。
- 页大小影响的是「每次 IO 搬多少字节」，**不改变**「页内怎么找记录」（第 2 节）与「行怎么编码」（第 3 节）的机制。

**追问：为什么页是 16KB 而不是 4KB 或 64KB？**
期望答案：先说页是 IO/缓存单位，再讲折中——4KB 树高更高、点查更多 IO；64KB 读放大与刷盘粒度大、且不支持压缩行格式；16KB 是默认平衡点，可在初始化时按负载调整。能说出「这是初始化参数、不可在线改」说明真用过。

### 1.5 行

行是逻辑概念，物理上就是页内的一条记录（record）：怎么编码见第 3 节，太长怎么办见第 4 节。表空间 → 段 → 区 → 页解决「空间怎么分配」，页内结构解决「数据怎么摆放与查找」，下面进入后者。

---

## 2. 页结构：解剖一个 16KB 索引页

### 2.1 页布局总览

**结论**：一个 FIL_PAGE_INDEX 类型的页从上到下是：File Header（38B）→ Page Header（36B）→ 段头区（20B，仅根页使用）→ Infimum/Supremum 伪记录（26B）→ User Records → Free Space → Page Directory → File Trailer（8B）。**记录从低地址向高地址增长，页目录从高地址向低地址增长**，两者相向而行，中间是空闲空间。

```text
偏移 0     ┌─────────────────────────────────┐
           │ File Header（38 B）              │ checksum / 页号 / PREV / NEXT / LSN / 类型 / space id
偏移 38    ├─────────────────────────────────┤
           │ Page Header（36 B）              │ 槽数 / 堆顶 / 记录数 / 空闲链表 / LEVEL / INDEX_ID ...
偏移 74    ├─────────────────────────────────┤
           │ FSEG Header ×2（20 B）           │ 叶子段/非叶子段头，仅根页使用，其余页此区域保留不用
偏移 94    ├─────────────────────────────────┤
           │ Infimum（13 B，记录原点 99）      │ 伪记录：页内下界
偏移 107   │ Supremum（13 B，记录原点 112）    │ 伪记录：页内上界
偏移 120   ├─────────────────────────────────┤
           │ User Records                    │ 按主键顺序的单向链表；物理摆放按插入顺序
           │   rec → rec → rec → ...         │
           ├─────────────────────────────────┤
           │ Free Space                      │ 未使用空间
           ├─────────────────────────────────┤
           │ Page Directory（每槽 2 B）        │ 稀疏槽，从页尾向页头增长
偏移 16376 ├─────────────────────────────────┤
           │ File Trailer（8 B）              │ checksum + LSN 低 4 字节
偏移 16384 └─────────────────────────────────┘
```

偏移全部可由源码常量推出（page0types.h / fil0types.h）：`PAGE_DATA = PAGE_HEADER + 36 + 2×FSEG_HEADER_SIZE = 94`；`PAGE_NEW_INFIMUM = PAGE_DATA + 5 = 99`；`PAGE_NEW_SUPREMUM = PAGE_DATA + 2×5 + 8 = 112`；`PAGE_NEW_SUPREMUM_END = 120`，即用户记录区从偏移 120 开始。注意**伪记录偏移在所有索引页上固定**，段头区只是根页才真正使用。

### 2.2 File Header（38 字节）

字段与偏移（fil0types.h，逐项核验）：

| 偏移 | 字段 | 字节 | 含义 |
| --- | --- | --- | --- |
| 0 | FIL_PAGE_SPACE_OR_CHKSUM | 4 | 页 checksum（早期版本存 space id） |
| 4 | FIL_PAGE_OFFSET | 4 | 页在表空间内的页号 |
| 8 | FIL_PAGE_PREV | 4 | 同层上一页页号 |
| 12 | FIL_PAGE_NEXT | 4 | 同层下一页页号 |
| 16 | FIL_PAGE_LSN | 8 | 本页最后一次修改对应的 redo LSN |
| 24 | FIL_PAGE_TYPE | 2 | 页类型 |
| 26 | FIL_PAGE_FILE_FLUSH_LSN | 8 | 仅系统表空间页 0 有效：已刷盘到的 LSN；压缩页复用此区域存压缩控制信息 |
| 34 | FIL_PAGE_SPACE_ID | 4 | 所属表空间 id |

**FIL_PAGE_PREV/NEXT 是 B+ 树同层页的双向链表**。源码注释原文（fil0types.h）：

> B-tree index pages (FIL_PAGE_TYPE contains FIL_PAGE_INDEX) on the same PAGE_LEVEL are maintained as a doubly linked list via FIL_PAGE_PREV and FIL_PAGE_NEXT in the collation order of the smallest user record on each page.

这就是范围查询「定位起点后沿叶子层横扫」的物理基础（B+ 树整体机制见 [index-and-bplus-tree](index-and-bplus-tree.md)）。注意注释同时说明：**BLOB 页不设 PREV，是单链表**（见 4.3）。

常见页类型（fil0fil.h，数值核验）：

| 类型常量 | 值 | 用途 |
| --- | --- | --- |
| FIL_PAGE_INDEX | 17855 | B+ 树索引页（含 SDI 索引） |
| FIL_PAGE_TYPE_BLOB | 10 | 旧格式溢出页 |
| FIL_PAGE_TYPE_ZBLOB / ZBLOB2 | 11 / 12 | 压缩表溢出页 |
| FIL_PAGE_TYPE_LOB_FIRST / LOB_DATA / LOB_INDEX | 24 / 23 / 22 | 8.0.20+ 新 LOB 格式页 |
| FIL_PAGE_UNDO_LOG | 2 | undo 页 |
| FIL_PAGE_INODE | 3 | 段 inode 页 |
| FIL_PAGE_IBUF_BITMAP | 5 | change buffer 位图页 |
| FIL_PAGE_TYPE_FSP_HDR / XDES | 8 / 9 | 表空间头页 / 区描述页 |
| FIL_PAGE_TYPE_TRX_SYS | 7 | 事务系统页（系统表空间） |

**追问：FIL_PAGE_LSN 有什么用？**
期望答案：标记页的最新修改版本，崩溃恢复时比较页 LSN 与 redo 记录 LSN 决定要不要重放；页尾还存它的低 4 字节用于撕裂页检测（2.7）。能答到这一步就串起了 [redo-undo-and-binlog](redo-undo-and-binlog.md)。

### 2.3 Page Header（36 字节）

字段偏移相对 Page Header 起点（即绝对偏移 = 38 + 下表值，page0types.h 核验）：

| 相对偏移 | 字段 | 含义 |
| --- | --- | --- |
| 0 | PAGE_N_DIR_SLOTS | 页目录槽数 |
| 2 | PAGE_HEAP_TOP | 记录堆顶（下一空闲位置） |
| 4 | PAGE_N_HEAP | 堆中记录数（含已删除）；**bit 15 是 compact 格式标志** |
| 6 | PAGE_FREE | 可复用空闲记录链表头 |
| 8 | PAGE_GARBAGE | 已删除记录占的总字节数 |
| 10 | PAGE_LAST_INSERT | 最后插入记录的位置 |
| 12 | PAGE_DIRECTION | 最近插入方向（左/右/无规律） |
| 14 | PAGE_N_DIRECTION | 同方向连续插入次数 |
| 16 | PAGE_N_RECS | 有效用户记录数 |
| 18 | PAGE_MAX_TRX_ID | 可能修改过本页的最大事务 id（**仅二级索引页**，8B） |
| 26 | PAGE_LEVEL | 本页在树中的层级，叶子为 0 |
| 28 | PAGE_INDEX_ID | 所属索引 id（8B） |
| 36 / 46 | PAGE_BTR_SEG_LEAF / TOP | 两个段头（仅根页） |

三个值得展开的字段：

- **PAGE_FREE + PAGE_GARBAGE**：记录被 delete-mark 后并不立刻物理清除，purge 线程清理后空间挂到 FREE 链表，后续插入优先复用——所以「删除再插入」不一定让页变大。
- **PAGE_LAST_INSERT / DIRECTION / N_DIRECTION**：记录插入模式的统计，是页分裂方向判定的输入（6.2 的源码走读会用到）。
- **PAGE_MAX_TRX_ID**：二级索引页级的「最大修改事务 id」，MVCC 读二级索引时用它做快速判断（页上所有记录都对本事务可见时不必逐条查 undo），机制见 [mvcc-and-readview](mvcc-and-readview.md)。

### 2.4 Infimum / Supremum 伪记录

**结论**：每页有两条固定的伪记录——Infimum（下界，比页内任何记录都小）和 Supremum（上界，比任何记录都大），各 13 字节 = 5B 记录头 + 8B 数据（字符串 `"infimum\0"` / `"supremum"`）。

源码证据（page0page.h 的初始化字节数组，原文注释）：

```c
static const byte infimum_extra[] = {
    0x01,          /* info_bits=0, n_owned=1 */
    0x00, 0x02     /* heap_no=0, status=2 */
};
static const byte infimum_data[] = {
    0x69, 0x6e, 0x66, 0x69, 0x6d, 0x75, 0x6d, 0x00 /* "infimum\0" */
};
/* supremum: heap_no=1, status=3, n_owned=1..8 */
```

作用：

- **边界哨兵**：任何用户记录都有前驱与后继，插入/删除/遍历的边界条件统一，无需特判空页；
- **页目录的锚点**：第一个槽永远指向 infimum（独占 1 条），最后一个槽永远指向 supremum（拥有 1~8 条）；
- supremum 还是**间隙锁的载体之一**（锁住 supremum 表示锁住「最后一条记录到正无穷」的间隙），见 [locking-and-deadlock](locking-and-deadlock.md)。

### 2.5 User Records：逻辑有序、物理无序

用户记录按主键顺序通过记录头里的 next 指针串成**单向链表**（16 位相对偏移，见 3.2）。关键认知：

- **逻辑顺序 = 主键顺序；物理顺序 = 插入顺序**。后插入的小主键记录物理上在页尾，但链表位置在前面。`heap_no` 记录的是物理序号（infimum=0、supremum=1、用户记录从 2 起，page0types.h `PAGE_HEAP_NO_USER_LOW = 2`）。
- 删除是 delete-mark（info bits 置位），物理清除交给 purge；被清除的空间进 FREE 链表。
- 13 位的 heap_no 决定了单页记录数的理论上限约 8192 条（0/1 被伪记录占用，用户记录 ≤8190）——实际远早于此就会因空间不足而分裂。

### 2.6 Page Directory：稀疏槽 + 二分

**结论**：页目录是记录的**稀疏索引**：每个槽 2 字节，存一组记录中最大那条的原点偏移；槽从页尾（File Trailer 之前）向页头增长。初始 2 个槽（infimum、supremum），每个槽拥有 **4~8 条**记录（`PAGE_DIR_SLOT_MAX_N_OWNED = 8`、`PAGE_DIR_SLOT_MIN_N_OWNED = 4`，page0page.h；首槽 infimum 固定 1 条、末槽 supremum 1~8 条例外）。

维护：某组超过 8 条 → `page0page.cc#page_dir_split_slot` 分裂槽；删除后组内太少 → `page0page.cc#page_dir_balance_slot` 与邻槽平衡或合并。

**页内定位一条记录 = 槽上二分 + 组内链表遍历**，源码注释原文（page0cur.cc#page_cur_search_with_match）：

> Perform binary search. First the search is done through the page directory, after that as a linear search in the list of records owned by the upper limit directory slot.

函数主体就是 `while (up - low > 1)` 的槽二分，收敛到相邻两个槽后，沿上界槽所辖记录的链表顺序比较。量级感受：1000 条记录约 125~250 个槽，二分约 7~8 次比较，再走 ≤8 步链表——**全部是页内内存操作，纳秒到微秒级**，相对一次磁盘 IO 可视为常数。

**追问：为什么不直接对记录二分？为什么槽不做得更密？**
期望答案：记录变长且物理无序（链表串起来的），无法按下标随机访问，只能先索引「每组最大值」；每记录一槽则每页多付 2B×N 的空间且每次插入都要维护槽，4~8 条一组是空间与比较次数的折中。这题考的是「稀疏索引」思想，和跳表多级索引同源（可对照 [Redis 跳表专题](../redis/skiplist-and-sorted-set.md)）。

### 2.7 File Trailer（8 字节）与撕裂页

File Trailer 前 4 字节是 checksum，后 4 字节是 **FIL_PAGE_LSN 的低 32 位**（fil0types.h 注释：last 4 bytes should be identical to the last 4 bytes of FIL_PAGE_LSN）。

为什么需要它：16KB 页写盘要经过多个 512B/4KB 扇区，掉电可能只写了一半——**撕裂页（torn page）**。页头 checksum/LSN 与页尾不一致即可判定页不完整。两道防线：

1. **checksum**：`innodb_checksum_algorithm` 默认 `crc32`（CRC-32C，8.0.27 起利用硬件指令大幅加速），读页时校验；离线可用 `innochecksum` 检查。
2. **doublewrite buffer**：刷脏页前先顺序写一份完整页副本到 doublewrite 区域，崩溃恢复发现撕裂页时用副本修复。8.0.20 起 doublewrite 独立成文件（`innodb_doublewrite_dir`），8.0.30 起支持 `DETECT_ONLY` 轻量模式。细节见 [redo-undo-and-binlog](redo-undo-and-binlog.md)。

**追问：有了 redo 为什么还要 doublewrite？**
期望答案：redo 是物理逻辑日志，重放的前提是页本身完整；页写了一半时 redo 无法在残缺页上重放，必须先用 doublewrite 的完整副本恢复页，再重放 redo。两者职责不同，不是冗余。

### 2.8 串起来：页内定位 id=100 的完整路径

| 步骤 | 动作 | 依据 |
| --- | --- | --- |
| 1 | 从根页沿 B+ 树下降到目标叶子页（每层一次页内查找） | [index-and-bplus-tree](index-and-bplus-tree.md) |
| 2 | 对 Page Directory 的槽二分，找到「最大记录 ≤ 100」的槽 | page0cur.cc#page_cur_search_with_match |
| 3 | 从槽指向的记录沿 next 链表走 ≤8 步，命中 id=100 | 2.5 / 2.6 |
| 4 | 用 rec_get_offsets 解析变长偏移，取出各列 | rem0rec.cc#rec_get_offsets |
| 5 | 按 DB_TRX_ID / DB_ROLL_PTR 做 MVCC 可见性判断 | [mvcc-and-readview](mvcc-and-readview.md) |

---

## 3. 行格式：REDUNDANT / COMPACT / DYNAMIC / COMPRESSED

### 3.1 四种格式总览

**结论**：8.0 默认行格式是 **DYNAMIC**（由 `innodb_default_row_format` 控制，5.7.9 起引入该变量）。COMPACT 与 DYNAMIC 的记录头、隐藏列完全相同，**唯一区别是长列的溢出策略**（3.4）。

| 格式 | 记录头 | 变长/NULL 处理 | 溢出策略 | 索引前缀上限 | 备注 |
| --- | --- | --- | --- | --- | --- |
| REDUNDANT | 6B | 每列一个偏移（1~2B），NULL 用偏移高位标志 | 768B 前缀 + 20B 指针 | 767B | 4.x/5.0 遗留；CHAR(N) 按 N×字符集最大字节数定长存储 |
| COMPACT | 5B | 变长长度列表 + NULL 位图 | 768B 前缀 + 20B 指针 | 767B | Antelope 文件格式；比 REDUNDANT 省约 20% 空间 |
| DYNAMIC | 5B | 同 COMPACT | **完全 off-page，行内仅 20B 指针** | 3072B | Barracuda；8.0 默认 |
| COMPRESSED | 5B | 同 COMPACT | 同 DYNAMIC | 3072B | 页级 zlib 压缩，KEY_BLOCK_SIZE 指定压缩页大小 |

两个配置边界：`innodb_default_row_format` 是动态变量，但**不能设为 COMPRESSED**（会报错，压缩格式只能在建表/改表时显式指定）；系统表空间不支持 COMPRESSED 行格式。

### 3.2 COMPACT 记录结构（重点）

一条 COMPACT/DYNAMIC 聚簇索引记录从左到右：

```text
┌────────────────────┬────────────┬─────────────┬──────────────────────────────┬────────────┐
│ 变长字段长度列表     │ NULL 标志位 │ 记录头 5B    │ 隐藏列                        │ 真实数据    │
│ （逆列序，1~2B/列）  │ （可选）    │             │ DB_ROW_ID?6B TRX_ID 6B ROLL_PTR 7B │ col1..colN │
└────────────────────┴────────────┴─────────────┴──────────────────────────────┴────────────┘
```

**① 变长字段长度列表**：每个变长列（VARCHAR/VARBINARY/TEXT/BLOB 等）的实际长度占 1~2 字节，**按列的逆序**排列；长度 ≤127 且未溢出用 1 字节（`REC_1BYTE_OFFS_LIMIT = 0x7F`，rem0rec.h），否则 2 字节，2 字节形式的高位兼作「是否外部存储」等标志。NULL 列不出现在长度列表里（由 NULL 位图表达）。

**② NULL 标志位**：占 `ceil(可空列数 / 8)` 字节，每列 1 bit，1 表示 NULL；没有可空列则整个位图不存在。**NULL 列不占数据区空间**——这是 COMPACT 相对 REDUNDANT 省空间的来源之一。

**③ 记录头 5B（40 bit）**，位布局逐项核验自 rem/rec.h（`REC_N_NEW_EXTRA_BYTES = 5`）：

| 位段 | 宽度 | 字段 | 说明 |
| --- | --- | --- | --- |
| next record | 16 bit | 下一条记录 | **相对当前记录原点的偏移**（REC_NEXT，掩码 0xFFFF） |
| status | 3 bit | 记录类型 | 0 普通 / 1 节点指针 / 2 infimum / 3 supremum（REC_STATUS_*） |
| heap_no | 13 bit | 物理序号 | 页内插入顺序编号，0/1 为伪记录 |
| n_owned | 4 bit | 拥有记录数 | 作为页目录槽代表时拥有几条记录 |
| info bits | 4 bit | 标志位 | deleted=0x20、min_rec=0x10、version=0x40、instant=0x80 |

注意「记录原点」指向数据起点，记录头在原点**之前**的 5 字节；next 是相对偏移，所以链表逻辑顺序与物理位置无关。info bits 里的 instant/version 两位是 8.0 INSTANT DDL 的行版本机制（3.6）。

**④ 隐藏列**（data0type.h 核验：`DATA_ROW_ID_LEN=6`、`DATA_TRX_ID_LEN=6`、`DATA_ROLL_PTR_LEN=7`）：

| 列 | 大小 | 何时有 | 作用 |
| --- | --- | --- | --- |
| DB_ROW_ID | 6B | **仅当表没有主键、也没有非 NULL 唯一键**时自动添加 | 隐含聚簇索引键；全局计数器分配，跨表共享 |
| DB_TRX_ID | 6B | 总是 | 最近修改本行的事务 id，MVCC 可见性判断 |
| DB_ROLL_PTR | 7B | 总是 | 指向 undo 中的旧版本，串成版本链 |

**追问：没有主键的表会怎样？**
期望答案：InnoDB 选第一个非 NULL 唯一键作聚簇索引；都没有则生成 6B 的 DB_ROW_ID。它是**全局计数器**（所有无主键表共享），高并发插入有争用，且 48 位回绕后可能冲突——所以「表必须有显式主键」不仅是规范，还有物理层理由。二级索引叶子存的是主键值，主键越长所有二级索引越胖（6.3）。

**⑤ 真实数据**：用户列按定义顺序排列。示例，表 `t(id BIGINT PK, name VARCHAR(20) NOT NULL, age INT NULL, bio VARCHAR(500) NULL)`，一行 `(100, 'Tom', NULL, NULL)` 的布局：

```text
[bio长度? 无——NULL] [name长度=3]   ← 变长列表只记非 NULL 变长列，逆序
[NULL位图: age=1, bio=1 → 0b11]
[记录头 5B: next/status=0/heap_no/n_owned/info]
[DB_TRX_ID 6B][DB_ROLL_PTR 7B]     ← 有主键，无 DB_ROW_ID
[id=100 8B][name='Tom' 3B]         ← age、bio 为 NULL，不占数据区
```

### 3.3 REDUNDANT 的差异

- 记录头 6B（`REC_N_OLD_EXTRA_BYTES = 6`），头里直接存列数等字段；
- **没有 NULL 位图**：每列一个 1~2 字节的偏移，NULL 用偏移最高位表示（1B 形式 0x80、2B 形式 0x8000，rem/rec.h `REC_1BYTE_SQL_NULL_MASK` / `REC_2BYTE_SQL_NULL_MASK`）；2B 偏移的次高位 0x4000 表示列尾部 off-page（`REC_2BYTE_EXTERN_MASK`）；
- CHAR(N) 按 N×字符集最大字节数**定长**存储（utf8mb4 下 CHAR(10) 占 40B）；compact 家族则按实际内容变长存储（N 到 N×mbmaxlen，保留最小 N 字节便于原地更新），并剥离尾部空格。

**结论**：REDUNDANT 是兼容包袱，新表没有理由用它；面试价值在于说清「COMPACT 省在哪」——NULL 不占数据区、长度列表只记变长列、CHAR 变长化。

### 3.4 DYNAMIC vs COMPACT：只差溢出策略

两者记录头、隐藏列、NULL 处理完全一致，区别只在长列放不进页时怎么办：

| 行格式 | 行内保留 | 溢出部分 |
| --- | --- | --- |
| COMPACT / REDUNDANT | **前 768 字节前缀** + 20B 指针 | 剩余内容在溢出页 |
| DYNAMIC / COMPRESSED | **仅 20B 指针** | 整个列值在溢出页 |

后果：DYNAMIC 的行内更「瘦」，同样的页能装更多行 → 树更矮、缓存命中更高。768 前缀是历史产物——Antelope 时代索引前缀上限 767B，把前缀留在行内才能不读溢出页就比较索引键；Barracuda 把上限提到 3072B 后不再需要这个前缀（4.5）。

### 3.5 COMPRESSED 的代价

`ROW_FORMAT=COMPRESSED KEY_BLOCK_SIZE=8` 表示把 16KB 页用 zlib 压缩到 8KB 落盘。代价清单：

- **CPU**：读解压、写重压缩；写路径上压缩失败（压不进 KEY_BLOCK_SIZE）还会触发页分裂；
- **内存**：buffer pool 里可能同时存在压缩页与解压页两份，内存占用不一定省；
- **限制**：32K/64K 页不支持；系统表空间不支持；不能作为 `innodb_default_row_format`。

适合读多写少的归档/冷数据；写密集 OLTP 慎用。另注意与 8.0 的**透明页压缩**（`COMPRESSION='zlib'/'lz4'`，依赖文件系统打洞）区分——那是另一套机制，不改行格式。

### 3.6 查看与修改行格式

```sql
-- 查看
SHOW TABLE STATUS LIKE 't'\G                          -- Row_format 字段
SELECT NAME, ROW_FORMAT, SPACE_TYPE, PAGE_SIZE
  FROM information_schema.INNODB_TABLESPACES WHERE NAME LIKE 'db/t';
SELECT NAME, ROW_FORMAT, INSTANT_COLS
  FROM information_schema.INNODB_TABLES WHERE NAME LIKE 'db/t';

-- 指定 / 修改（ALTER 会重建表，代价见 ddl 专题）
CREATE TABLE t (id BIGINT PRIMARY KEY, c VARCHAR(100)) ROW_FORMAT=DYNAMIC;
ALTER TABLE t ROW_FORMAT=COMPACT;
SET GLOBAL innodb_default_row_format=COMPACT;         -- 只影响之后新建的表
```

与 INSTANT DDL 的交集：8.0.12 起 `ALGORITHM=INSTANT` 加列不重写旧记录，靠记录头 info bits 的 instant 标志（0x80）+ 字典里的默认值实现「旧行少列、读时补默认」；8.0.29 引入 row versions（version 标志 0x40），支持任意位置 INSTANT ADD/DROP。这意味着**同一页里的记录可能列数不同**，解析时必须走 `rec_get_offsets` 而不是按固定偏移硬算。详见 [ddl-and-online-schema-change](ddl-and-online-schema-change.md)。

**追问：改行格式会锁表吗？**
期望答案：ROW_FORMAT 变更是重建表操作，8.0 下多数情况可 INPLACE 并允许并发 DML，但仍有元数据锁瞬间与磁盘/时间代价；大表用 gh-ost/pt-osc。答「会重建、不是元数据修改」即可，细节引到 ddl 专题。

---

## 4. 溢出页：长行去哪里

### 4.1 什么时候溢出：8126 字节的由来

**结论**：InnoDB 要求**一个页至少容纳两条记录**（否则页分裂无法进行、B+ 树退化），因此行内部分的最大尺寸约为半页。16KB 页下这个限制是 **8126 字节**，建表/插入超限时分别报 `Row size too large`。

8126 不是拍脑袋，源码可推导（dict0dict.cc#get_permissible_max_size）：

```c
/* The maximum allowed record size is half a B-tree page
(16k for 64k page size). ... */
page_rec_max = srv_page_size == UNIV_PAGE_SIZE_MAX
                   ? REC_MAX_DATA_SIZE - 1
                   : page_get_free_space_of_empty(comp) / 2;
```

而 `page0page.ic#page_get_free_space_of_empty`（compact 分支）：

```c
return ((ulint)(UNIV_PAGE_SIZE - PAGE_NEW_SUPREMUM_END - PAGE_DIR -
                2 * PAGE_DIR_SLOT_SIZE));
```

代入：`(16384 − 120 − 8 − 4) / 2 = 16252 / 2 = 8126`。64KB 页则是 `REC_MAX_DATA_SIZE − 1 = 16383`（约 16KB）。检查入口是 `dict0dict.cc#dict_index_too_big_for_tree`：逐列累加「最大可能尺寸」（含记录头、NULL 位图、变长长度字节），超过 page_rec_max 即拒绝。

**溢出选择机制**：插入时若行放不下，`dtuple_convert_big_rec`（data0data.cc，函数名见 dict0dict.cc 注释引用）**挑最长的变长列**移到溢出页，直到行内部分放得下。两条边界（源码核验）：

- **≤40 字节的列永远不会被外部存储**：`BTR_EXTERN_LOCAL_STORED_MAX_SIZE = BTR_EXTERN_FIELD_REF_SIZE × 2 = 40`（btr0types.h），get_field_max_size 注释明确只有超过它的「大列」才可能被选中；
- **用于 B+ 树导航的键列必须行内**（always_inlined），否则比较键要读溢出页，树就没法高效下降。

### 4.2 20 字节指针的结构

行内保留的外部引用是 20 字节（`BTR_EXTERN_FIELD_REF_SIZE`，btr0types.h；官方文档明确 DYNAMIC 下「clustered index record containing only a 20-byte pointer」），布局核验自 lob0lob.h：

| 偏移 | 字节 | 字段 | 含义 |
| --- | --- | --- | --- |
| 0 | 4 | BTR_EXTERN_SPACE_ID | 溢出页所在表空间 |
| 4 | 4 | BTR_EXTERN_PAGE_NO | 溢出页首页页号 |
| 8 | 4 | BTR_EXTERN_OFFSET | 页内偏移（新 LOB 格式中复用为版本号） |
| 12 | 8 | BTR_EXTERN_LEN | 外部存储长度；**最高 2 位是标志**：owner（只有所有者能在 purge 时释放）、inherited（继承自旧版本，回滚不得释放） |

COMPACT/REDUNDANT 在此之上再留 768B 前缀（`REC_ANTELOPE_MAX_INDEX_COL_LEN = 768`，源码注释：设为 3×256 是为了 utf8 下也能对 256 个字符建前缀索引，「MUST NOT BE CHANGED」）。

### 4.3 溢出页的组织与演进

- **旧格式**：FIL_PAGE_TYPE_BLOB（10）页串成**单链表**（fil0types.h 注释：BLOB pages are stored as a singly-linked list，不设 FIL_PAGE_PREV），每页数据区约 16KB 减去头尾与 next 指针。压缩表用 ZBLOB/ZBLOB2。
- **8.0.4**：支持 LOB 部分更新（partial update），不必整列重写；
- **8.0.12**：≤100 字节的 LOB 小更新也记 undo，此前 LOB 更新最小以整页计；
- **8.0.20+**：新 LOB 格式引入 LOB_FIRST（24）/ LOB_DATA（23）/ LOB_INDEX（22）三类页，支持 LOB 的多版本（MVCC 读旧版本 LOB）与更细粒度的更新。

**边界**：溢出列的更新代价远高于行内列——旧格式下改几个字节也可能重写整条溢出链；这也是「大字段拆表」建议的物理依据。

### 4.4 对查询与内存临时表的影响

| 影响面 | 机制 | 对策 |
| --- | --- | --- |
| 点查/范围读 | SELECT * 带出溢出列 → 每行额外随机 IO 读溢出链 | 只查需要的列；让查询走覆盖索引 |
| 更新 | 长列更新重写溢出页 + undo 放大 | 大字段拆到独立表，主表保持瘦行 |
| 内存临时表 | **8.0.13 之前**：含 BLOB/TEXT 的内部临时表强制落盘（MEMORY 引擎不支持 BLOB）；**8.0.13 起** TempTable 引擎支持 BLOB（WL#11452），含 TEXT/BLOB 的查询也能用内存临时表 | 升级 8.0.13+；关注 temptable_max_ram（默认 1GiB）与 temptable_max_mmap（8.0.23）控制的溢出阈值 |
| 磁盘临时表 | 8.0.16 起磁盘内部临时表只用 InnoDB（MyISAM 选项移除），存于会话临时表空间 | 见 1.1 临时表空间 |

数据类型层面的取舍（VARCHAR 长度、TEXT 拆表、字符集）见 [schema-design-and-data-types](schema-design-and-data-types.md)。

### 4.5 溢出列不能做完整索引

长列只能建**前缀索引**，上限由行格式决定（dict0mem.h `DICT_MAX_FIELD_LEN_BY_FORMAT`，核验）：

| 行格式 | 索引列/前缀上限 |
| --- | --- |
| REDUNDANT / COMPACT | **767 字节**（768 − 1） |
| DYNAMIC / COMPRESSED | **3072 字节** |

经典报错由此而来：utf8mb4 下 `VARCHAR(255)` 最大 255×4 = 1020B > 767，在 5.6/COMPACT 上建索引报 `Specified key was too long; max key length is 767 bytes`；8.0 默认 DYNAMIC 上限 3072，`VARCHAR(768)` utf8mb4 恰好顶格。5.7 的 `innodb_large_prefix`（默认 ON）在 8.0 已移除——上限直接由行格式决定。

**追问：为什么 COMPACT 要留 768 前缀而 DYNAMIC 不留？**
期望答案：前缀是为了「不读溢出页就能比较索引键」，与 Antelope 767B 前缀上限配套；DYNAMIC 把上限提到 3072B 并选择完全 off-page，行内更瘦、每页更多行，是空间与索引能力的重新取舍。

**追问：为什么一页至少要放两条记录？**
期望答案：页分裂要把记录分到两个页，若单条记录就占满一页则分裂无法进行；半页限制保证任何合法行都能参与分裂，B+ 树扇出才有下界。

---

## 5. 为什么「单表约 2000 万行」

### 5.1 估算：三层 B+ 树的容量

**结论**：「2000 万」是**16KB 页 + BIGINT 主键 + 约 1KB 行**假设下，三层 B+ 树容量的数量级估算，不是任何硬限制。

推导（每个参数都有出处）：

1. **非叶节点扇出**：非叶页里每条记录是「节点指针记录」= 记录头 5B + 主键 8B（BIGINT）+ **子页号 4B**。注意子页号是 4 字节页号，源码 `REC_NODE_PTR_SIZE = 4`（rem/rec.h）；流传甚广的「6B 指针」其实是 FIL 地址（space+page+offset，`FIL_ADDR_SIZE = 6`）的长度，用在段头/链表节点里，**不是 B+ 树节点指针**。
   - 按真实布局：5 + 8 + 4 = 17B/条 → 16384 / 17 ≈ **960** 扇出（再扣页目录摊销约 900+）；
   - 按流行口径：8 + 6 = 14B/条 → 16384 / 14 ≈ 1170，取整 **1200**。两种口径同一数量级，面试用哪个都行，但能指出 4B 才是源码事实是加分项。
2. **叶子页行数**：行约 1KB → 每页约 16 行；顺序插入按 15/16 填充（6.3）约 **15 行**。
3. **三层容量**：根 × 中间层 × 叶子 = 1200 × 1200 × 16 ≈ **2300 万**；用校正参数 960 × 960 × 15 ≈ **1380 万**。所以严谨的说法是「千万级」，2000 万是取整后的经验值。

行大小对容量的影响（按 1200 扇出、三层、顺序插入粗估）：

| 平均行大小 | 叶子页行数（约） | 三层容量（约） |
| --- | --- | --- |
| 100 B | 150 | 2 亿+ |
| 1 KB | 15 | 2000 万 |
| 4 KB | 3 | 400 万 |

**行越长，每页行数越少，同样树高装得越少**——这就是「2000 万与行大小强相关」的机制。

### 5.2 边界：它不是上限，真正的瓶颈在别处

- InnoDB 没有任何「行数上限」开关；四层树只是点查多访问一个页。若根页与中间层页常驻 buffer pool（通常如此），三层树点查的**磁盘 IO 往往只有 1 次叶子页读**，四层也未必不可接受——关键看命中率，不是层数本身。
- 真正促使拆表的是：buffer pool 装不下热数据导致命中率下降、索引维护与 DDL/备份时间变长、单表写热点与锁争用。这些是**运维与内存问题**，不是 B+ 树「装不下」。
- 主键类型改变估算前提：UUID 字符串（36B）或 BINARY(16) 让非叶记录变大、扇出下降，还带来随机插入分裂（6.3），双重惩罚。
- 另一个常见口径要区分：《阿里巴巴 Java 开发手册》的建议是「**单表行数超过 500 万行或单表容量超过 2GB，才推荐分库分表**」（v1.2.0 建表规约第 14 条，推荐级）——那是考虑三年增长与运维成本的**工程建议**，与「三层树约 2000 万」的**物理估算**不是一回事，面试混用会被追问。
- 实测树高：页内偏移 64（38 + PAGE_LEVEL=26）处的 PAGE_LEVEL 就是「树高 − 1」；可用 innodb_ruby、py_innodb_page_info 等工具读索引根页验证，而不是背数字。

B+ 树为什么矮胖、为什么选它而非跳表/哈希，见 [index-and-bplus-tree](index-and-bplus-tree.md)；什么时候真的该分库分表见 [sharding-and-distributed](sharding-and-distributed.md)。

**追问：2000 万行时查询一定慢吗？**
期望答案：不一定。点查代价 ≈ 树高次页访问，热页命中时磁盘 IO 很少；慢通常来自热数据超出 buffer pool、二级索引回表放大、或大行/溢出列。先讲机制再给条件，避免「超过 2000 万就必须分表」的教条回答。

---

## 6. 页分裂与合并

### 6.1 分裂何时发生

**结论**：向一个**空间不足（含空闲链表复用后仍不足）的页**插入记录时发生分裂。代码路径（btr0cur.cc / btr0btr.cc，函数名核验）：

1. `btr0cur.cc#btr_cur_optimistic_insert`：页内放得下 → 只加页级闩锁，直接插入；
2. 放不下 → `btr0cur.cc#btr_cur_pessimistic_insert`：可能需要索引树 X 闩锁，进入 `btr0btr.cc#btr_page_split_and_insert`；
3. 分裂前还有一次避免分裂的机会：`btr_insert_into_right_sibling`——若插入点恰是本页最后一条记录且右兄弟页有空位，直接插到右兄弟，**不分裂**。

### 6.2 分裂方向：不是永远对半分

`btr0btr.cc#btr_page_split_and_insert` 的核心决策（源码走读）：

```mermaid
flowchart TD
    A["页满，悲观插入"] --> B{"先试右兄弟页<br/>btr_insert_into_right_sibling"}
    B -- 成功 --> Z["直接插入，无分裂"]
    B -- 失败 --> C{"PAGE_DIRECTION / N_DIRECTION<br/>显示连续同向插入？"}
    C -- 连续向右 --> D["btr_page_get_split_rec_to_right<br/>分裂点取页尾附近：旧页保留大部分记录<br/>新页只拿少量（右分裂）"]
    C -- 连续向左 --> E["btr_page_get_split_rec_to_left<br/>对称的左分裂"]
    C -- 无规律 --> F["page_get_middle_rec<br/>从中间对半分裂"]
    D --> G["分配新页（hint = 当前页号 ±1，尽量物理相邻）"]
    E --> G
    F --> G
    G --> H["迁移记录、接好 PREV/NEXT 双向链表"]
    H --> I["向父页插入节点指针<br/>btr_insert_on_non_leaf_level"]
    I --> J{"父页也满？"}
    J -- 是 --> A
    J -- 否 --> K["完成；必要时树高 +1"]
```

要点：

- **顺序插入触发「偏分裂」**：分裂点贴近插入端，旧页保持近满（配合 1/16 预留，见 6.3），新页从少量记录开始增长——自增主键下绝大多数分裂是这种，空间利用率高；
- **随机插入触发对半分裂**：两页各约 50%，平均填充率显著下降；
- 新页分配带 `hint_page_no = page_no ± 1`，尽量让兄弟页物理相邻，保护范围扫描的顺序 IO；
- 分裂向上传播：父页满了继续分裂，极端情况根页分裂、**树高 +1**。整个过程持有树级闩锁，是写入路径上最贵的操作之一。

### 6.3 自增主键 vs UUID：填充因子与碎片

官方文档（InnoDB 索引物理结构一节）的口径：**InnoDB 为将来的插入和更新在页内保留 1/16 空间；顺序插入（升序或降序）的页约 15/16 满，随机插入的页在 1/2 到 15/16 之间**。另有 `innodb_fill_factor`（默认 100）控制**排序索引构建**（CREATE INDEX / 重建）时的填充百分比，100 表示仍留 1/16。

| 维度 | 自增 / 趋势递增主键 | UUID 随机主键 |
| --- | --- | --- |
| 插入位置 | 永远追加到最右叶子页 | 随机落在任意叶子页 |
| 分裂形态 | 右分裂，旧页 ~15/16 满 | 对半分裂，平均填充率低 |
| 页数量 / 碎片 | 少、紧凑 | 多、碎片高（同样行数文件更大） |
| IO 模式 | 热点集中，buffer pool 友好 | 随机 IO，缓存命中率低 |
| 二级索引体积 | 主键 8B，二级索引瘦 | 主键 16B+，**所有二级索引跟着胖** |
| 写入争用 | 最右页闩锁热点（高并发下的代价） | 分散，无单页热点 |

结论：业务允许时优先自增或趋势递增 ID（如 Snowflake）；必须用 UUID 时考虑 UUIDv7（时间有序）或 `UUID_TO_BIN(uuid, 1)`（8.0 的 swap 标志，把时间高位前移恢复有序性），或把 UUID 放唯一键、另设自增主键。类型与主键设计详见 [schema-design-and-data-types](schema-design-and-data-types.md)。

**边界**：自增不是银弹——高并发插入集中在最右页，页闩锁与 autoinc 锁（8.0 默认 `innodb_autoinc_lock_mode=2` interleaved）是新的权衡点；「顺序写快」与「单点热」是同一枚硬币的两面。

### 6.4 合并：MERGE_THRESHOLD

**结论**：删除使页填充率低于 **MERGE_THRESHOLD（默认 50%）** 时，InnoDB 尝试把该页与左/右兄弟合并，释放页回段的空闲链表。

机制链（源码核验）：

1. DELETE 先做 delete-mark（info bits 的 0x20），**不立即释放空间**；
2. purge 线程确认无事务需要旧版本后物理清除记录；
3. `btr0cur.cc#btr_cur_compress_if_useful` 判断填充率是否低于阈值，是则调 `btr0btr.cc#btr_compress` 尝试与兄弟页合并（兄弟也满则放弃），合并后父页节点指针减少，可能**递归向上收缩**甚至降低树高。

阈值来源：`dict0mem.h` 的 `DICT_INDEX_MERGE_THRESHOLD_DEFAULT = 50`；可按表或索引覆盖：

```sql
CREATE TABLE t (...) COMMENT='MERGE_THRESHOLD=40';
ALTER TABLE t COMMENT='MERGE_THRESHOLD=40';
CREATE INDEX idx ON t(c) COMMENT 'MERGE_THRESHOLD=40';   -- 索引级优先
```

**边界 / 代价**：

- 合并只是把页还给表空间复用，**.ibd 文件不缩小**；
- 阈值调低（如 30）→ 更少合并、保留更多半空页等待后续插入，适合删后还会写的表；调高则更激进回收。它**只影响合并时机，不影响分裂**；
- 删除-插入交替的负载可能在阈值附近「分裂-合并震荡」，产生碎片与额外写。

### 6.5 碎片治理

| 手段 | 说明 |
| --- | --- |
| 观察 | `SHOW TABLE STATUS` 的 Data_free 粗看空闲空间（估算值，不精确）；对比行数×平均行长与文件实际大小 |
| 重建 | `OPTIMIZE TABLE t` / `ALTER TABLE t ENGINE=InnoDB`：按主键重新排序构建，填充率受 innodb_fill_factor 控制；8.0 支持 INPLACE 并发 DML，但需要额外磁盘与时间 |
| 大表在线重建 | gh-ost / pt-online-schema-change，见 [ddl-and-online-schema-change](ddl-and-online-schema-change.md) |
| 预防 | 顺序主键；大批量 DELETE 分批低峰执行；避免频繁把行改长（行增长引发页内搬移与分裂） |

**追问：页分裂对性能的影响具体有哪些？**
期望答案：① 分裂本身持树闩锁、搬记录、写父页，是昂贵写操作；② 随机分裂拉低填充率，同样数据占更多页 → 缓存命中下降、范围扫描 IO 变多；③ 兄弟页物理不相邻时范围扫描退化为随机 IO；④ 碎片让文件虚胖、备份变慢。治理靠顺序主键 + 必要时重建，而不是调某个「分裂开关」。

---

## 7. 高频追问集

**Q1：为什么页是 16KB？**
期望答案：页是 InnoDB 磁盘 IO 与 buffer pool 缓存的最小单位，读一行也加载整页；16KB 是树高（页大则树矮）与读放大（页大则每次随机读搬更多无用字节）的折中，且为 4KB 底层块的整数倍；`innodb_page_size` 支持 4K~64K 但只能初始化时指定；32K/64K 不支持 COMPRESSED 行格式。

**Q2：页内怎么定位一条记录？**
期望答案：记录变长、物理无序，按主键串成单向链表，不能直接二分；Page Directory 提供稀疏槽（2B/槽，每槽拥有 4~8 条记录的最大键），先对槽二分（page0cur.cc#page_cur_search_with_match），再沿目标槽的链表走 ≤8 步。全程页内内存操作，相对磁盘 IO 是常数。

**Q3：为什么单表约 2000 万行？**
期望答案：三层 B+ 树容量估算——非叶扇出约 1200（流行口径 8B 键 + 6B 指针；源码事实是 4B 子页号，扇出约 960）、叶子页约 16 行（1KB 行），1200²×16 ≈ 2300 万。它依赖行大小与主键类型，不是硬限制；四层树只是多一次页访问，真正瓶颈是 buffer pool 命中率与维护成本。阿里手册的 500 万/2GB 是工程建议，口径不同。

**Q4：行太长会怎样？**
期望答案：行内部分上限约半页（16KB 页 8126B，源码 page_get_free_space_of_empty/2），保证一页至少两行；超限时长变长列被 dtuple_convert_big_rec 移入溢出页：DYNAMIC 行内只留 20B 指针，COMPACT 留 768B 前缀 + 20B 指针；代价是额外随机 IO、更新放大、前缀索引受限（767/3072B）；8.0.13 前含 BLOB/TEXT 的临时表强制落盘。

**Q5：页分裂什么时候发生？**
期望答案：页满且空闲复用后仍放不下新记录时（乐观插入失败 → 悲观插入 → btr_page_split_and_insert）；先试右兄弟避免分裂；顺序插入走偏分裂（旧页 ~15/16 满），随机插入对半分裂；删除后填充率低于 MERGE_THRESHOLD（默认 50%）触发 btr_compress 合并。自增主键因此比 UUID 更省页、更顺序。

**Q6：DYNAMIC 和 COMPACT 的区别？**
期望答案：记录头、隐藏列、NULL 处理完全相同，唯一区别是溢出策略——COMPACT 行内留 768B 前缀 + 20B 指针，DYNAMIC 完全 off-page 只留 20B 指针；连带索引前缀上限 767 vs 3072 字节。DYNAMIC 行内更瘦、每页更多行，是 8.0 默认（innodb_default_row_format）。

**Q7（加分）：DELETE 之后文件为什么不缩小？**
期望答案：delete-mark → purge 物理清除 → 页/区回到段与表空间空闲链表复用，文件不收缩；MERGE_THRESHOLD 合并也只是页级回收。归还磁盘要重建表（OPTIMIZE / ALTER ENGINE=InnoDB）。

**Q8（加分）：infimum / supremum 是干什么的？**
期望答案：页内上下界哨兵（各 13B，heap_no 0/1、status 2/3），统一插入删除的边界条件；是页目录首末槽的锚点；supremum 还承载「最后记录到 +∞」的间隙锁语义。

---

## 8. 参考资料

官方文档（MySQL 8.0 Reference Manual）：

- InnoDB Page Structure：<https://dev.mysql.com/doc/refman/8.0/en/innodb-page-structure.html>
- InnoDB Row Formats：<https://dev.mysql.com/doc/refman/8.0/en/innodb-row-format.html>
- InnoDB Physical Structure of an Index（1/16 预留、15/16 填充、MERGE_THRESHOLD）：<https://dev.mysql.com/doc/refman/8.0/en/innodb-physical-structure.html>
- Tablespaces / Undo Tablespaces：<https://dev.mysql.com/doc/refman/8.0/en/innodb-file-space.html>、<https://dev.mysql.com/doc/refman/8.0/en/innodb-undo-tablespaces.html>
- Configuring the Merge Threshold for Index Pages：<https://dev.mysql.com/doc/refman/8.0/en/index-page-merge-threshold.html>
- Internal Temporary Table Use（TempTable 与 BLOB）：<https://dev.mysql.com/doc/refman/8.0/en/internal-temporary-tables.html>
- Doublewrite Buffer：<https://dev.mysql.com/doc/refman/8.0/en/innodb-doublewrite-buffer.html>
- InnoDB Startup Options and System Variables（innodb_page_size / innodb_default_row_format / innodb_checksum_algorithm 等）：<https://dev.mysql.com/doc/refman/8.0/en/innodb-parameters.html>
- 8.0.13 Release Notes（TempTable 支持 BLOB，WL#11452；会话临时表空间）：<https://dev.mysql.com/doc/relnotes/mysql/8.0/en/news-8-0-13.html>

源码锚点（GitHub `mysql/mysql-server`，`8.0` 分支，storage/innobase/ 下）：

- `include/fil0types.h` / `include/fil0fil.h`：FIL_PAGE_* 偏移（38B 头、8B 尾）与页类型常量
- `include/page0types.h` / `include/page0page.h`：Page Header 字段、PAGE_DATA=94、infimum/supremum 偏移、PAGE_DIR_SLOT_MAX_N_OWNED=8 / MIN=4
- `include/page0page.ic#page_get_free_space_of_empty`：空页可用空间公式（8126 推导）
- `page/page0cur.cc#page_cur_search_with_match`：槽二分 + 组内线性查找
- `page/page0page.cc#page_dir_split_slot` / `#page_dir_balance_slot`：页目录维护
- `rem/rec.h` / `include/rem0rec.h` / `rem/rem0rec.cc`：记录头位布局、REC_N_NEW_EXTRA_BYTES=5、REC_NODE_PTR_SIZE=4、REC_INFO_* 标志、rec_get_offsets
- `include/data0type.h`：DATA_ROW_ID_LEN=6 / DATA_TRX_ID_LEN=6 / DATA_ROLL_PTR_LEN=7
- `include/fsp0types.h` / `include/fsp0fsp.h`：FSP_EXTENT_SIZE 页大小区大小表、FSEG_FRAG_ARR_N_SLOTS=32、XDES 每页 2bit、管理页 0/1/2
- `include/btr0types.h`：BTR_EXTERN_FIELD_REF_SIZE、BTR_EXTERN_LOCAL_STORED_MAX_SIZE=40
- `include/lob0lob.h`：BTR_EXTERN_SPACE_ID/PAGE_NO/OFFSET/LEN 偏移与 owner/inherited 标志
- `dict/dict0dict.cc#get_permissible_max_size` / `#dict_index_too_big_for_tree`：半页行大小限制
- `include/dict0mem.h`：DICT_INDEX_MERGE_THRESHOLD_DEFAULT=50、DICT_MAX_FIELD_LEN_BY_FORMAT（767/3072）
- `btr/btr0cur.cc#btr_cur_optimistic_insert` / `#btr_cur_pessimistic_insert` / `#btr_cur_compress_if_useful`
- `btr/btr0btr.cc#btr_page_split_and_insert` / `#btr_page_get_split_rec_to_right` / `#btr_page_get_split_rec_to_left` / `#btr_compress`
- `fil/fil0fil.cc#fil_space_create`、`dict/dict0dict.cc`：表空间与字典管理
- `data0data.cc#dtuple_convert_big_rec`：长列外部存储选择（函数名经 dict0dict.cc 注释交叉确认）

书籍与博客：姜承尧《MySQL 技术内幕：InnoDB 存储引擎》（表空间、记录、页三章与本文结构对应）；Jeremy Cole 的 InnoDB Internals 系列博客（blog.jcole.us，页内结构的逐字节图解）。

**核验说明**：写作时 dev.mysql.com 全站返回故障页，官方文档结论经官方页面的搜索引擎快照与官方镜像（dev.mysqlserver.cn）交叉核对；全部源码锚点已从 GitHub `mysql/mysql-server` 8.0 分支下载原文核验。一处未完全定位：`FIELD_REF_SIZE` 宏的定义文件未找到（`BTR_EXTERN_FIELD_REF_SIZE = FIELD_REF_SIZE` 见 btr0types.h），其值 20 以官方文档「20-byte pointer」表述为准。8.4 LTS / 9.x：页结构、行格式、段/区管理未见变化，本文结论继续适用；周边配置演进如 redo 改为 `innodb_redo_log_capacity`（8.0.30 引入，旧变量在 8.4 移除）见 [redo-undo-and-binlog](redo-undo-and-binlog.md)。

---

## 附：一页速记

1. **五层**：表空间（物理文件）→ 段（逻辑分配，每索引叶子段+非叶子段）→ 区（64 连续页=1MB@16KB）→ 页（16KB，IO 最小单位）→ 行（页内记录）。
2. **表空间**：8.0 默认 file_per_table=ON；undo 独立 2 个可截断；DD 在 mysql.ibd；临时表 8.0.13 起会话池化。
3. **段**：小时按碎片页（32 槽），用满 32 页后按整区分配；根页两个 10B 段头指向 inode。
4. **页布局**：38B File Header + 36B Page Header +（根页 20B 段头）+ infimum/supremum（原点 99/112）+ 用户记录（120 起）+ 空闲区 + 页目录（页尾向头长）+ 8B Trailer。
5. **页内查找**：Page Directory 稀疏槽（2B，4~8 条/槽）二分 + ≤8 步链表；记录逻辑有序、物理无序。
6. **完整性**：头尾 checksum（默认 crc32）+ LSN 低 4 字节比对查撕裂页；doublewrite 提供修复副本。
7. **COMPACT 记录**：变长长度列表（逆序）+ NULL 位图 + 5B 头（next16/status3/heap_no13/n_owned4/info4）+ 隐藏列（TRX_ID 6B、ROLL_PTR 7B、无主键才有 ROW_ID 6B）+ 数据。
8. **DYNAMIC vs COMPACT**：只差溢出——前者纯 20B 指针，后者 768B 前缀+20B；8.0 默认 DYNAMIC；前缀索引上限 3072 vs 767。
9. **8126**：行内上限 = 空页可用空间/2 = (16384−120−8−4)/2，保证一页至少两行；≤40B 列不溢出；挑最长列外移。
10. **2000 万**：三层树估算 1200×1200×16≈2300 万（源码校正：子页号 4B，扇出约 960）；随行大小/主键类型变化，非硬限制；阿里手册 500 万/2GB 是另一口径。
11. **分裂**：页满才分裂；顺序插入偏分裂留 1/16（页 ~15/16 满），随机对半（1/2~15/16）；先试右兄弟；父页满递归分裂可长高。
12. **合并**：填充率 < MERGE_THRESHOLD（默认 50%，COMMENT 可调）触发 btr_compress；文件不缩小，归还磁盘靠重建。

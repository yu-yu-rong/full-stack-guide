# Buffer Pool 与内存管理：LRU、change buffer 与 doublewrite

> 一句话概括：Buffer Pool 是 InnoDB 的「页缓存 + 写缓冲 + 并发结构」三合一内存中枢——本文讲清它**如何用改进 LRU 抵抗扫描污染、如何用刷脏与 checkpoint 维持 free list 不枯竭、如何用 change buffer / AHI / doublewrite 三个旁路机制分别优化写、读与崩溃安全**，以及每个机制的边界、代价和调参依据。

预计阅读时间：大约 95 分钟

所属主题：[MySQL 常见面试题总结](summary.md)

版本基线：本文以 **MySQL 8.0（InnoDB）** 为基线，源码锚点采用「源码文件#函数名」格式，取自 mysql/mysql-server 仓库 **8.0 分支**（含 8.0.30+ 的改动，如 `Page_fetch::SCAN`、reduced doublewrite）；参数默认值同时对照 8.0 源码 `ha_innodb.cc` / `sys_vars.cc` 中的 `MYSQL_SYSVAR_*` / `Sys_var_*` 定义与官方手册核实。**8.4 LTS / 9.x 的默认值与行为差异在第 10 节单独注明**（8.4 把 AHI 默认关闭、change buffering 默认改为 none，9.5.0 又把 change buffering 改回 all——只背 8.0 默认值会在版本题上翻车）。

---

## 0. 阅读路线

| 读者 | 建议章节 | 关注点 |
| --- | --- | --- |
| 初级（1 年内） | 1、2、3.1~3.3、9.2、11 | Buffer Pool 是什么、三大链表、young/old 分区、命中率怎么算 |
| 中级（1~3 年） | 3 全部、4、5、7、8.1~8.3 | 晋升规则源码、刷脏与性能悬崖、change buffer 生效条件、doublewrite 原理、内存账本 |
| 高级（3 年+） | 3.4、4.2~4.3、5.3、6.3、7.2、7.4、10 | freed_page_clock 启发式、Adaptive_flush 算法、merge 时机、AHI latch、torn page 恢复判定、版本演进 |
| 选型/架构 | 1.2、4.4、5.4、6.4、7.5、8.4、10 | 容量规划、SSD 调参、什么场景该关 AHI/change buffer/doublewrite、OOM 防线 |

本文目录：

1. Buffer Pool 总览：缓存什么、设多大
2. 三大链表：free list、LRU list、flush list
3. 改进 LRU：midpoint insertion 与 young/old 分区（重点）
4. 页刷新与 checkpoint：别让 free list 枯竭
5. change buffer：把二级索引随机写变顺序写
6. adaptive hash index：O(1) 等值捷径与它的 latch 代价
7. doublewrite：部分页写的最后防线
8. 其他内存：log buffer、per-connection buffer 与 OOM 账本
9. Buffer Pool 预热与监控
10. 版本差异速查（8.0.x / 8.4 LTS / 9.x）
11. 高频追问集
12. 参考资料
附：一页速记

---

## 1. Buffer Pool 总览：缓存什么、设多大

### 1.1 它到底缓存什么

**结论**：Buffer Pool 是 InnoDB 在内存中缓存**表数据页与索引页**的区域，以页（默认 16KB）为单位管理；官方手册的原话是 "The buffer pool is an area in main memory where InnoDB caches table and index data as it is accessed"。面试资料常说的「数据页、索引页、undo 页、change buffer 页、AHI、锁信息」需要拆开辨析：

| 内容 | 是否在 Buffer Pool 页帧里 | 说明 |
| --- | --- | --- |
| 数据页 / 索引页（B+ 树节点） | ✅ | 主体，聚簇索引与二级索引的页都缓存 |
| undo 页 | ✅ | undo log 也写在页里（undo 表空间），同样走 BP 缓存，见 [MVCC 与 ReadView](mvcc-and-readview.md) |
| change buffer 页 | ✅ | ibuf B+ 树的页占用 BP（默认上限 25%，见第 5 节）；磁盘上持久化在系统表空间 |
| adaptive hash index | ❌（独立内存） | 8.0 源码 `btr0sea.cc#btr_search_sys_create` 用独立内存堆分配（PSI key `mem_key_ahi`，`MEM_HEAP_FOR_BTR_SEARCH`），不占 BP 页帧，但**额外消耗进程内存** |
| 记录锁信息（lock_sys） | ❌（独立内存） | 行锁/表锁结构在全局 `lock_sys` 哈希表中，不在 BP；页级 latch 在 `buf_block_t` 控制结构里 |
| 数据字典缓存 | 部分 | 8.0 字典表本身是 InnoDB 表，其页走 BP；字典对象内存缓存独立 |

**为什么值得辨析**：说「AHI 和锁信息也在 Buffer Pool 里」是流传很广的不精确表述。精确说法是：**BP 页帧缓存一切「页」形态的数据（含 undo 页、ibuf 页）；AHI、lock_sys 是挂在 BP 之外的独立内存结构**。内存估算时（第 8 节）这两类都要单独记账。

页的内存布局分两层（详见 [InnoDB 存储结构](innodb-storage-structure.md)）：

- **控制块 `buf_block_t`**：页 ID、状态、`access_time`、`newest_modification`/`oldest_modification` LSN、buf_fix 计数、页 latch、AHI 信息等元数据；
- **页帧 `frame`**：真正的 16KB 页内容。

三大链表串的都是控制块，不是页帧本身。

### 1.2 设多大、分几个实例

**结论**：专用数据库服务器上，`innodb_buffer_pool_size` 通常设为物理内存的 **50%~75%**（官方手册的说法是专用服务器可给到 80%："On dedicated servers, up to 80% of physical memory is often assigned to the buffer pool"）；剩下的内存要留给 log buffer、AHI、lock_sys、per-connection buffer、临时表和 OS。**「越大越好」的前提是不把别的内存挤爆**——第 8 节的 OOM 账本就是这个前提的量化。

| 参数 | 8.0 默认值 | 说明 |
| --- | --- | --- |
| `innodb_buffer_pool_size` | 128MB | 生产必调；支持 `SET GLOBAL` 在线调整 |
| `innodb_buffer_pool_instances` | 8（BP < 1GB 时为 1） | 多实例，各自独立的 free/LRU/flush 链表与 mutex，降低并发竞争 |
| `innodb_buffer_pool_chunk_size` | 128MB | 在线扩缩容的粒度单位 |
| `innodb_dedicated_server` | OFF | 开启后按物理内存自动配置 BP、redo 容量、flush_method |

**多实例为什么能减少竞争**：BP 的 page hash、LRU list、free list、flush list 都有其 mutex/latch。单实例时所有线程争同一组锁；拆成 N 个实例后，页按 page ID 哈希到不同实例，锁竞争被分摊。源码里每个 `buf_pool_t` 自带 `LRU_list_mutex`、`free_list_mutex`、`flush_list_mutex`（见 `buf0lru.cc` / `buf0flu.cc` 中的 `mutex_own(&buf_pool->LRU_list_mutex)` 断言）。代价：每个实例都要维持自己的 free list 水位，实例过多会让单实例 LRU 过短、淘汰抖动，且 `innodb_page_cleaners` 会被自动压到实例数（见 4.2）。

**在线扩缩容**（源码 `ha_innodb.cc` 中 `buffer_pool_chunk_size` 的注释："Online buffer pool resizing happens at this granularity"）：

```sql
SET GLOBAL innodb_buffer_pool_size = 48 * 1024 * 1024 * 1024;  -- 48GB
SHOW STATUS LIKE 'Innodb_buffer_pool_resize_status';
```

- 实际生效值会被规范化为 `chunk_size × instances` 的整数倍（`ha_innodb.cc` 有 "Initialize and normalize innodb_buffer_pool_size" 逻辑）；
- 缩容需要把页从待回收 chunk 迁走（withdraw），大 BP 缩容可能耗时较长，进度看 `Innodb_buffer_pool_resize_status`。

**`innodb_dedicated_server=ON` 的自动配置**（官方手册表格，已核实）：

| 检测到的物理内存 | 自动设置的 BP |
| --- | --- |
| < 1GB | 128MB |
| 1GB ~ 4GB | 内存 × 0.5 |
| > 4GB | 内存 × 0.75 |

同时自动配置 redo 容量（8.0.30+ 为 `innodb_redo_log_capacity`）与 `innodb_flush_method=O_DIRECT_NO_FSYNC`。显式设置的变量优先于自动值。**边界**：只适合独占机器的实例；混部场景开了会挤占其他进程。

**追问：BP 设 75% 还是 80%？**
期望答案：没有 universal 数字。先算账：物理内存 − log buffer − AHI（热点等值 workload 可能数 GB）− lock_sys/字典 − per-connection buffer × 峰值连接数 − 临时表 − OS/监控 agent，剩下的才是 BP 上限。连接数大、复杂查询多的实例要往下压；纯 OLTP 短查询可以激进。用命中率与 `Innodb_buffer_pool_wait_free` 验证（第 9 节），而不是背比例。

### 1.3 一次页读取的完整流程

**结论**：读页 = **page hash 查找 → 命中则按 LRU 规则处理 → 未命中则拿空闲块（free list → LRU 淘汰 → 同步刷脏兜底）→ 磁盘读 → IO 完成后 merge change buffer → 插入 LRU old 区头部**。

```mermaid
flowchart TD
    A["buf_page_get_gen(page_id)<br/>buf0buf.cc"] --> B{"page hash 命中?"}
    B -- 命中 --> C["buf_page_set_accessed<br/>（仅首次记录 access_time）"]
    C --> D["buf_page_make_young_if_needed<br/>→ buf_page_peek_if_too_old 判定是否晋升"]
    D --> Z["返回页（buf-fix + latch）"]
    B -- 未命中 --> E["buf_LRU_get_free_block<br/>buf0lru.cc"]
    E --> E1{"free list 有空闲块?"}
    E1 -- 有 --> F["buf_read_page_low 发起磁盘读<br/>buf0rea.cc"]
    E1 -- 没有 --> E2["扫描 LRU 尾部找干净页释放<br/>buf_LRU_scan_and_free_block"]
    E2 -- 仍没有 --> E3["用户线程同步刷一个脏页<br/>buf_flush_single_page_from_LRU<br/>（性能悬崖，见 4.3）"]
    E3 --> E1
    E2 -- 找到 --> E1
    F --> G["buf_page_io_complete<br/>buf0buf.cc"]
    G --> H["ibuf_merge_or_delete_for_page<br/>合并 change buffer（第 5 节）"]
    H --> I["buf_LRU_add_block(bpage, true)<br/>插入 old 区头部（midpoint）"]
    I --> C
```

源码锚点（均已对照 8.0 分支核实）：

- `buf0buf.cc#buf_page_get_gen`：读页总入口；
- `buf0buf.cc#buf_page_init_for_read`：为读入的页分配块并挂 LRU，注释明确 "The block must be put to the LRU list, to the old blocks"，调用 `buf_LRU_add_block(bpage, true)`；
- `buf0buf.cc#buf_page_io_complete`：IO 完成回调，读完成路径里调用 `ibuf_merge_or_delete_for_page`；
- `buf0rea.cc#buf_read_page` / `#buf_read_page_low`：同步/异步磁盘读；`#buf_read_ahead_linear` / `#buf_read_ahead_random`：线性/随机预读；
- 新建页（如页分裂）走 `buf0buf.cc#buf_page_create`，直接 `buf_LRU_add_block(&block->page, false)` 插到 LRU 头部（young）——**新创建的页和从磁盘读入的页待遇不同**，这是个容易忽略的细节。

**预读（read-ahead）是双刃剑**：线性预读（`innodb_read_ahead_threshold` 默认 56，一个 extent 内顺序访问达到阈值就异步读入下一个 extent）能加速范围扫描，但预读页可能根本用不上——这正是第 3 节改进 LRU 要防的污染源之一。`innodb_random_read_ahead` 8.0 默认 OFF（源码已核实）。

---

## 2. 三大链表：free list、LRU list、flush list

**结论**：每个 BP 实例用三条链表管理页的三种状态——**free list（空闲块）、LRU list（已缓存页，按访问热度排序）、flush list（脏页，按 oldest_modification LSN 排序）**。一个页在任意时刻只属于其中一条（压缩页另有 unzip_LRU）。

| 链表 | 存什么 | 排序依据 | 谁来操作 |
| --- | --- | --- | --- |
| free list | 未使用的空闲块 | 无 | 读页时取头（`buf_LRU_get_free_only`）；页被淘汰/刷干净后归还 |
| LRU list | 所有已缓存的文件页 | 改进 LRU（young/old 分区，见第 3 节） | 访问时晋升、新页 midpoint 插入、尾部淘汰 |
| flush list | 脏页（内存版本比磁盘新） | **oldest_modification LSN 升序**（最早修改的在头部） | page cleaner 按 checkpoint 推进需求刷脏 |

**为什么 flush list 按 oldest_modification LSN 排序**：checkpoint 的语义是「这个 LSN 之前的修改都已落盘」。要推进 checkpoint，必须先把**最早修改**的脏页刷下去——flush list 头部就是 checkpoint 推进的瓶颈页。刷脏顺序与 LRU 热度无关，只与修改时间有关，这保证了 redo 空间可以按序回收（redo 与 checkpoint 的完整机制见 [redo/undo 与 binlog](redo-undo-and-binlog.md)）。

页的状态流转：

```text
                 读页/新建页
   free list ─────────────────▶ LRU list（干净页）
      ▲                            │ 被修改（mtr 提交时记 oldest/newest LSN）
      │                            ▼
      │                        flush list（脏页，同时仍在 LRU list 中*）
      │                            │ page cleaner / 同步刷脏写盘成功
      │                            ▼
      └────────────────────── LRU list（干净页）
                                   │ 到达 LRU 尾部且无人引用
                                   ▼
                              淘汰回 free list
```

\* 精确地说：脏页**同时挂在 LRU list 和 flush list 上**（控制块里有 `in_LRU_list` / `in_flush_list` 两个标记），「三选一」指的是 free/LRU 互斥、脏页额外挂 flush list。刷盘完成后从 flush list 摘除，仍留在 LRU list。

**边界与代价**：

- free list 不是「越大越好」：InnoDB 刻意只维持少量空闲块（page cleaner 按 `innodb_lru_scan_depth` 补水），把内存尽量用于缓存。`Innodb_buffer_pool_pages_free` 接近 0 本身不报警，**配合 `Innodb_buffer_pool_wait_free` 上涨才是刷脏跟不上的信号**（见 4.3）；
- 淘汰不是随时可行：页被 buf-fix（有线程正在用）、IO-fix（正在读写）、或被 AHI 引用时不能淘汰，`buf_flush_ready_for_replace` 会检查这些条件（`buf0flu.cc`）。

**追问：为什么脏页刷盘后不直接回 free list，而是留在 LRU？**
期望答案：刷干净只是让它「可被淘汰」，不代表它冷了。热脏页刷完仍然是热页，留在 LRU young 区继续服务读；只有真正滑到 LRU 尾部才淘汰。把「刷脏」和「淘汰」解耦，才能既推进 checkpoint 又不误伤热数据。

---

## 3. 改进 LRU：midpoint insertion 与 young/old 分区（重点）

### 3.1 朴素 LRU 的两个污染问题

**结论**：朴素 LRU（新页插头部、每次访问移头部）在数据库场景会被**全表扫描**和**预读**两类「一次性访问」冲垮热数据。

官方手册描述得很直白（已核实原文）：

> "A table scan, performed for a mysqldump operation or a SELECT statement with no WHERE clause, for example, can bring a large amount of data into the buffer pool and evict an equivalent amount of older data, even if the new data is never used again. Similarly, pages that are loaded by the read-ahead background thread and accessed only once are moved to the head of the new list."

两个污染源的特征：

| 污染源 | 访问模式 | 朴素 LRU 下的后果 |
| --- | --- | --- |
| 全表扫描 / mysqldump / 无 WHERE 的 SELECT | 每页访问一次，总量可能远超 BP | 扫描页全部涌到 LRU 头部，把真正的热页挤到尾部淘汰；扫描结束后 BP 里全是冷页，命中率雪崩 |
| 预读（read-ahead） | 页被提前读入，可能只用一次甚至不用 | 同上，且预读是后台批量行为，污染速度更快 |

**关键洞察**：数据库的「最近访问」≠「热点」。一次扫描让一万个冷页都变成「最近访问」，朴素 LRU 无法区分「访问一次」和「访问一万次」。

### 3.2 young/old 分区与 midpoint insertion

**结论**：InnoDB 把 LRU 链表分成两段——**头部 young 区（默认约 5/8）放热页，尾部 old 区（默认约 3/8）放冷页/新页**；新读入的页不插整个链表头部，而是插到 **old 区头部（midpoint，中点）**。只有「经得起时间考验」的页才能晋升 young。

```text
        young 区（≈5/8）                    old 区（≈3/8）
 ┌──────────────────────────────┬──────────────────────────────┐
 │ 热页：反复访问、晋升而来      │ 新读入页 / 扫描页 / 预读页     │
 │                              │                              │
 head ◀── 晋升到这里 ──────────┤◀── midpoint：新页插这里       │
 │                              │                              │
 │  靠近 head 的页被访问：       │  停留超过 old_blocks_time     │
 │  不移动（省 mutex，见 3.4）   │  后再次访问 → 晋升 young head │
 │                              │                              │
 └──────────────────────────────┴───────────────┬──────────────┘
                                                tail ──▶ 淘汰回 free list
```

参数与源码（均已核实）：

| 项 | 值 / 锚点 |
| --- | --- |
| old 区占比 | `innodb_old_blocks_pct` 默认 **37**（源码 `100 * 3 / 8`，范围 5~95），即 old ≈ 3/8、young ≈ 5/8 |
| 分区边界维护 | `buf0lru.cc#buf_LRU_old_adjust_len`：按 `LRU_old_ratio / BUF_LRU_OLD_RATIO_DIV`（DIV=1024，`buf0lru.h`）计算目标 old 长度，容差 `BUF_LRU_OLD_TOLERANCE = 20` 页，避免每次插入都移动边界指针 |
| midpoint 插入 | `buf0lru.cc#buf_LRU_add_block_low`：`old=true` 时执行 `UT_LIST_INSERT_AFTER(buf_pool->LRU, buf_pool->LRU_old, bpage)`——插在 old 区第一个页之后 |
| 短链表例外 | LRU 长度 < `BUF_LRU_OLD_MIN_LEN`（= 8×1024/16 = **512 页**，`buf0lru.h`）时不分 young/old，新页直接插头部 |
| 晋升 | `buf0lru.cc#buf_LRU_make_block_young`：摘除后 `buf_LRU_add_block_low(bpage, false)` 插到整个链表头部 |

**为什么新页插 old 区头部而不是 old 区尾部**：给新页一个「观察期」而非直接判死刑。如果页随后被反复访问，它能晋升；如果只是一次性访问，它会随着后续新页不断插入 midpoint 而被推向 old 尾部淘汰。**扫描页在 old 区内部互相挤压，始终碰不到 young 区的热页**——这就是「scan resistant」的几何解释。

### 3.3 晋升规则与 innodb_old_blocks_time

**结论**：`innodb_old_blocks_time` 默认 **1000ms**（源码已核实，0 表示禁用延迟）。页在 old 区**首次访问后停留超过该时间窗口、再次被访问**时才晋升 young；窗口内的重复访问不晋升。

源码判定在 `buf0buf.ic#buf_page_peek_if_too_old`（简化后）：

```cpp
static inline bool buf_page_peek_if_too_old(const buf_page_t *bpage) {
  if (buf_pool->freed_page_clock == 0) {
    /* 还没发生过淘汰（预热期/纯内存 workload）：不移动任何页 */
    return false;
  } else if (get_buf_LRU_old_threshold() != 0ms && bpage->old) {
    const auto access_time = buf_page_is_accessed(bpage);
    if (access_time != {} &&
        (steady_clock::now() - access_time) >= get_buf_LRU_old_threshold()) {
      return true;   // 首次访问距今已超过窗口 → 晋升 young
    }
    buf_pool->stat.n_pages_not_made_young++;
    return false;    // 窗口内 → 留在 old
  } else {
    return (!buf_page_peek_if_young(bpage));  // young 区启发式，见 3.4
  }
}
```

配套细节（`buf0buf.ic#buf_page_set_accessed`）：`access_time` **只在首次访问时记录**（源码注释 "Make this the time of the first access"），后续访问不刷新它——所以窗口量的是「距首次访问多久」，不是「距上次访问多久」。

**一个必须讲清的口径差异**：官方手册的默认行为描述里写 "If the page was read because it was required by a user-initiated operation, the first access occurs immediately and the page is made young"（用户查询读入的页首次访问即晋升）。但对照源码，**所有读入页（无论用户读还是预读）都先插 old 区**（`buf_page_init_for_read` 的 `buf_LRU_add_block(bpage, true)`），且在默认 `old_blocks_time=1000` 下，首次访问只记录时间、不满足「超过窗口」条件，**严格来说也要等窗口后的再次访问才晋升**。手册那句话对应的是 `old_blocks_time=0` 的理想化语义。实际效果：热点页在约 1 秒内被再次访问即晋升，扫描页通常只被访问一次、永远留在 old——设计目标达成，但「用户读立即晋升」不是 8.0 默认配置下的严格事实。面试时能说出这层源码与文档的口径差，是高级信号。

**为什么需要时间窗口，而不是「访问两次就晋升」**：扫描也会在短时间内多次访问同一页（比如一个页里有多行满足条件、或嵌套循环连接反复探测）。纯次数判据挡不住这种「短促密集访问」；时间窗口把「一秒内的密集访问」和「跨越时间的持续访问」区分开——后者才是真热点。

**调参**（官方「Making the Buffer Pool Scan Resistant」一节的思路）：

| 场景 | 调整 | 原理 |
| --- | --- | --- |
| 大扫描频繁、热数据被挤出 | 保持/增大 `innodb_old_blocks_time`（如 1000） | 扫描页在窗口内不晋升 |
| 希望扫描页尽快淘汰 | 增大 `innodb_old_blocks_pct`（如 50） | old 区更大，扫描页更快滑到尾部 |
| 纯 OLTP、无扫描、想让页尽快进 young | 减小 `old_blocks_time`（极端设 0） | 放弃扫描防护换热页晋升速度 |

监控佐证：`SHOW ENGINE INNODB STATUS` 的 `youngs/s` 与 `non-youngs/s`。手册指出：大扫描时若看不到 `non-youngs/s` 升高，说明窗口没起作用，应增大 `old_blocks_time`。

### 3.4 为什么不是每次访问都移到头部

**结论**：young 区内部的访问**不都触发移动**——只有页已经「漂离头部足够远」时才移到头部。这是为了**减少 LRU_list_mutex 的操作次数**：热页每秒被访问成千上万次，若每次都摘链+插链，mutex 会成为瓶颈。

官方手册的表述："page hits in the new sublist cause pages to move to the head of the list only if they are a certain distance from the head"。源码实现是 `buf0buf.ic#buf_page_peek_if_young`，用**淘汰时钟 `freed_page_clock`** 度量距离（简化）：

```cpp
/* 页是否仍靠近 MRU 端（不需要移动） */
return ((buf_pool->freed_page_clock & ((1UL << 31) - 1)) <
        (bpage->freed_page_clock +
         buf_pool->curr_size * (BUF_LRU_OLD_RATIO_DIV - buf_pool->LRU_old_ratio)
             / (BUF_LRU_OLD_RATIO_DIV * 4)));
```

解读：`freed_page_clock` 是 BP 累计淘汰页数的时钟；页被插入/移动时记下当时的时钟值。两者之差 = 「这个页入链以来淘汰了多少页」，近似它在链表里向后漂移的距离。阈值 `curr_size × young占比 / 4` ≈ **young 区长度的 1/4**。即：

- 页还在 young 区**前 1/4**（靠近头部）：访问它**不移动**，省一次 mutex 操作；
- 页已漂到 young 区**后 3/4**：访问它才移到头部，防止它继续老化滑入 old。

另外两个不移动的情形（源码已核实）：

- `freed_page_clock == 0`：还没发生过淘汰（预热期），谁都不动；
- `Page_fetch::SCAN` / `PEEK_IF_IN_POOL` 模式：`buf_page_get_gen` 里注释 "Don't move the page to the head of the LRU list so that the page can be discarded quickly if it is not accessed again"——扫描类取页**故意不晋升**，让页尽快可淘汰（当前 8.0 分支行为）。

**追问：这个启发式会不会让热页被误淘汰？**
期望答案：不会显著影响。真正高频访问的页即使不移动，也会在被淘汰前再次触发「漂远→移头」；阈值取 young 区 1/4 意味着页至少要漂移四分之一个 young 区才需要一次移动操作，把 mutex 操作频率压到淘汰速率的量级，而不是访问速率的量级。这是「用近似换并发」的典型工程取舍。

### 3.5 边界、代价与实践

- **改进 LRU 不是万能的**：如果工作集本身就大于 BP，热页也会被淘汰——这是容量问题，不是算法问题（命中率持续下跌先想加内存/优化查询，而不是调 LRU 参数）；
- **old 区不是越大越好**：old 占比过大压缩 young 空间，正常热页的缓存容量下降；37% 是扫描防护与热页容量的折中；
- **`old_blocks_time=0` 的代价**：退回「访问即晋升」，扫描污染回归。只在确认无大扫描的纯点查负载下考虑；
- 实践：线上 BP 命中率骤降时，先看有没有定时全表扫描/备份任务（mysqldump、报表），再对照 `youngs/s`、`non-youngs/s`、`Pages evicted without access` 判断是污染还是容量不足。

**追问：为什么全表扫描可能污染缓存，InnoDB 怎么防？**
期望答案：朴素 LRU 下扫描页每页访问一次就冲到头部，把热页挤出去；InnoDB 用 midpoint insertion 把新页放 old 区头部，用 `innodb_old_blocks_time` 时间窗口阻止短促访问晋升，扫描页只在 old 区内部流转、从尾部淘汰，young 区热页不受影响。还能补一句：预读页同样走这套规则，`Pages evicted without access` 指标可以量化「读进来却没用上」的浪费。

---

## 4. 页刷新与 checkpoint：别让 free list 枯竭

### 4.1 为什么要刷脏：checkpoint 推进

**结论**：脏页必须刷盘，根本原因是 **redo log 空间有限，checkpoint 必须推进**。checkpoint 之前的 redo 可以回收；checkpoint 由「最老脏页的 oldest_modification LSN」决定——不刷最老的脏页，checkpoint 就卡住，redo 写满后整个实例停写。

两种 checkpoint 形态（官方手册口径，已核实）：

| 类型 | 触发 | 行为 | 影响 |
| --- | --- | --- | --- |
| sharp checkpoint | redo 空间告急，要复用某段日志 | 把该段日志对应的**所有**脏页一次性刷下去 | 吞吐骤降（"a temporary reduction in throughput"），即使脏页比例没到 `innodb_max_dirty_pages_pct` 也会发生 |
| fuzzy checkpoint | 正常运营 | 持续、分批刷脏，checkpoint 小步推进 | 平滑，无感知 |

**设计目标就一句话：用持续的 fuzzy 刷脏，避免落到 sharp 刷脏。** 8.0.30+ redo 容量由 `innodb_redo_log_capacity` 控制（默认 100MB，32 个文件放在 `#innodb_redo` 目录；此前是 `innodb_log_file_size × innodb_log_files_in_group`，已废弃）。redo 容量越小，checkpoint 压力越大——redo 与 checkpoint 的完整推导见 [redo/undo 与 binlog](redo-undo-and-binlog.md)。

### 4.2 自适应刷脏与 page cleaner

**结论**：8.0 的刷脏由 **page cleaner 线程组**（1 个 coordinator + 若干 worker）执行，每秒按**自适应算法**决定刷多少页：综合「脏页比例」与「redo 生成速率（LSN 年龄）」两个信号，把刷脏速率平滑地匹配写入负载。

线程结构（`buf0flu.cc`，已核实）：`buf_flush_page_coordinator_thread`（协调者，计算刷脏目标、分发任务）+ `buf_flush_page_cleaner_thread`（worker，执行 `pc_flush_slot` 刷各 BP 实例）。`innodb_page_cleaners` 默认 4，**若超过 BP 实例数会被自动压到实例数**（官方手册 + 源码 `ha_innodb.cc` 均已核实）。

自适应算法核心在 `buf0flu.cc` 的 `Adaptive_flush` 命名空间（8.0 重构后的名字；5.7 时代叫 `af_get_pct_for_dirty` / `af_get_pct_for_io`，**不要在 8.0 源码里找旧名字**）：

- `Adaptive_flush::get_pct_for_dirty`：脏页比例信号。脏页比例 ≥ `innodb_max_dirty_pages_pct_lwm`（默认 10%）开始按比例预刷；达到 `innodb_max_dirty_pages_pct`（默认 90%）且 lwm=0 时按 100% io_capacity 刷；
- `Adaptive_flush::get_pct_for_lsn`：redo 年龄信号。checkpoint age 超过 `innodb_adaptive_flushing_lwm`（默认 10%，redo 容量的百分比）后，按 LSN 年龄的 **1.5 次方**（`lsn_age_factor * sqrt(lsn_age_factor)`）放大刷脏量，并乘以 `srv_max_io_capacity / srv_io_capacity`——越接近 redo 写满，刷得越猛；
- `Adaptive_flush::page_recommendation` / `set_flush_target_by_lsn`：取两信号的较大值，结合过去 `innodb_flushing_avg_loops`（默认 30）次迭代的平均速率，算出本轮目标页数，上限 `innodb_io_capacity_max`。

关键参数表（默认值均已对照 8.0 源码核实）：

| 参数 | 8.0 默认 | 作用 | SSD 建议 |
| --- | --- | --- | --- |
| `innodb_io_capacity` | 200 | 后台刷脏的常规 IOPS 预算（所有实例分摊） | 调到 SSD 实际能力的量级（数千~数万）；8.4 默认已改 10000 |
| `innodb_io_capacity_max` | max(2×io_capacity, 2000) | 紧急刷脏的 IOPS 上限 | 随 io_capacity 同步调高 |
| `innodb_max_dirty_pages_pct` | 90 | 脏页比例高水位 | 写密集且 redo 小可适当调低 |
| `innodb_max_dirty_pages_pct_lwm` | 10 | 低水位，到此开始预刷（0 禁用预刷） | 保持非 0，让刷脏提前介入 |
| `innodb_adaptive_flushing` | ON | 按 redo 速率自适应 | 保持 ON |
| `innodb_adaptive_flushing_lwm` | 10 | redo 容量占用超过此百分比即启用自适应（即使 adaptive_flushing=OFF） | — |
| `innodb_lru_scan_depth` | 1024 | 每个实例每秒沿 LRU 尾部扫描多深找脏页/干净页 | 实例多时注意 深度×实例数 的总工作量 |
| `innodb_flush_neighbors` | 0 | 刷页时是否顺带刷同 extent 邻页 | SSD 保持 0（寻道不再是成本）；HDD 可设 1/2 |
| `innodb_page_cleaners` | 4 | cleaner 线程数（≤ 实例数） | 与实例数匹配 |

**`innodb_io_capacity` 的本质是「告诉 InnoDB 你的磁盘有多快」**：默认 200 是机械盘时代的遗产。SSD 上不调高，等于让 InnoDB 按 200 IOPS 的预算刷脏，写入稍大就刷不过来。官方手册同时提醒：写密集负载若已打满 IO 能力，反而应调低，避免后台刷脏挤占前台 IO。

**追问：脏页什么时候刷？**
期望答案：四个触发源——① page cleaner 每秒自适应刷脏（脏页比例 + redo 年龄双信号）；② redo 空间告急触发 sharp/sync flush；③ 用户线程拿不到 free block 时同步刷单页（4.3）；④ 正常 shutdown（`innodb_fast_shutdown=0` 时全量刷）。不要只答「脏页比例到 90% 才刷」——lwm=10% 就开始预刷了，90% 只是激进档。

### 4.3 性能悬崖：用户线程同步刷脏

**结论**：刷脏太慢 → free list 空 → LRU 尾部全是脏页/被引用页 → **用户线程被迫自己同步刷一个脏页才能继续读页**。前台查询线程干后台 IO 的活，延迟从微秒级跳到毫秒级，这就是「性能悬崖」。

源码证据是 `buf0lru.cc#buf_LRU_get_free_block` 的迭代策略注释（原文照录）：

```text
* iteration 0:
  * get a block from free list, success:done
  * if buf_pool->try_LRU_scan is set
    * scan LRU up to srv_LRU_scan_depth to find a clean block
  * flush one dirty page from tail of LRU to disk
* iteration 1:
  * same as iteration 0 except: scan whole LRU list
* iteration > 1:
  * same as iteration 1 but sleep 10ms
```

兜底函数 `buf0flu.cc#buf_flush_single_page_from_LRU` 的注释直接点明场景（已核实）：

> "It is called from user threads when they are unable to find a replaceable page at the tail of the LRU list i.e.: when the background LRU flushing in the page_cleaner thread is not fast enough to keep pace with the workload."

它从 LRU 尾部挑一个可刷的脏页，`buf_flush_page(..., BUF_FLUSH_SINGLE_PAGE, sync=true)` **同步写盘**，成功后块进 free list 供所有线程抢用。每失败一轮，`srv_stats.buf_pool_wait_free` 计数加一——对应状态变量 **`Innodb_buffer_pool_wait_free`**。

**识别悬崖的信号组合**：

| 信号 | 含义 |
| --- | --- |
| `Innodb_buffer_pool_wait_free` 持续增长 | 用户线程等过 free block（悬崖已发生） |
| `Innodb_buffer_pool_pages_free` ≈ 0 且上一条上涨 | free list 枯竭（单独为 0 不算病） |
| `SHOW ENGINE INNODB STATUS` 里 `Pending writes: ... single page > 0` | 正在发生单页同步刷 |
| 磁盘写 util 高、查询延迟整体抬升 | 前台被后台 IO 拖住 |

**治理**：调高 `innodb_io_capacity`/`_max` 让 cleaner 刷得动；确认 `innodb_lru_scan_depth × instances` 足够补水；写密集实例加大 redo 容量延缓 checkpoint 压力；必要时降低写入速率或拆批量。排查方法论见 [性能排障](performance-troubleshooting.md)。

### 4.4 实践与追问

- 调参顺序：先 io_capacity（匹配硬件）→ 再看 wait_free 是否归零 → 再考虑 lru_scan_depth / redo 容量；不要一上来就动 max_dirty_pages_pct；
- 监控刷脏健康度：`Innodb_buffer_pool_pages_dirty` / `Innodb_buffer_pool_pages_total` 的比例趋势、`Innodb_dblwr_pages_written`（第 7 节）与磁盘写吞吐对照。

**追问：innodb_max_dirty_pages_pct 调成 0 会怎样？**
期望答案：脏页几乎立刻触发刷脏，写性能退化为近似同步写盘，失去 BP 的写合并收益；同时 lwm 会被联动约束（源码要求 lwm ≤ 高水位）。这个参数不是「越小越安全」，而是写放大与 checkpoint 压力的权衡。

---

## 5. change buffer：把二级索引随机写变顺序写

### 5.1 结论与机制

**结论**：对**非唯一二级索引**的写（insert / delete-mark / purge），若目标页**不在 Buffer Pool**，InnoDB 不立即读页修改，而是把修改记录到 **change buffer**（简称 ibuf），等页将来被读入时再合并（merge）——用「延迟的批量合并」替代「即时的随机读改写」。

官方手册定义（已核实）："The change buffer is a special data structure that caches changes to secondary index pages when those pages are not in the buffer pool."

机制要点：

- **存储形态**：change buffer 本身是一棵 B+ 树（ibuf 树），**磁盘上持久化在系统表空间**，**内存中其页占用 Buffer Pool**（手册原话："In memory, the change buffer occupies part of the buffer pool. On disk, the change buffer is part of the system tablespace"）；
- **记录内容**：每条 ibuf 记录 = (space_id, page_no, 操作类型, 索引_entry_)，操作类型三种：`IBUF_OP_INSERT`、`IBUF_OP_DELETE_MARK`、`IBUF_OP_DELETE`（purge 的物理删除），源码 `ibuf0ibuf.cc`；
- **bitmap 页**：每个 extent 有 ibuf bitmap 页记录哪些页有缓冲修改、剩余空间是否足够，避免对「装不下」的页做缓冲；
- **入口**：`ibuf0ibuf.cc#ibuf_insert`，注释明确 "Buffer an operation in the insert/delete buffer, instead of doing it directly to the disk page, if this is possible. **Does not do it if the index is clustered or unique.**"；是否尝试缓冲由 `ibuf0ibuf.h#ibuf_should_try` 判断；
- **容量上限**：`innodb_change_buffer_max_size` 默认 **25**（占 BP 的百分比），最大 50（源码范围 0~50 已核实）。超过上限就不再缓冲新操作。

**为什么二级索引特别需要它**：聚簇索引按主键有序，插入多半落在相邻页（页在 BP 的概率高）；二级索引的键序与插入顺序无关，写入是**随机散布**的——手册原话 "inserts into secondary indexes happen in a relatively random order"。随机写意味着每次都要先把冷页读进来（随机读 IO），change buffer 把这些随机读省掉，合并时还能批量顺序化。

### 5.2 生效条件：为什么唯一索引不能用

**结论**：change buffer 只服务**非唯一二级索引**。唯一索引必须**立即读页做唯一性检查**，无法延迟。

推理链（面试要能完整说出来）：

1. 唯一索引插入前必须确认「没有重复键」；
2. 确认重复必须读到目标页（及其相邻页）上的真实记录；
3. 既然页都要读进来了，「页不在 BP 才缓冲」的前提就不成立——直接改页即可；
4. 所以唯一索引的写永远是「读页 + 改页」，change buffer 无从介入。

源码佐证：`ibuf_insert` 注释排除 clustered/unique；`ibuf_should_try(index, ignore_sec_unique)` 的参数名直接暴露了这个判断。聚簇索引本身按主键组织、页局部性好，也不需要缓冲；全文/空间索引不支持（官方 FAQ 口径）。另外 8.0 手册明确：**含降序列（DESC）的二级索引、或主键含降序列的表，不支持 change buffering**（已核实原文）。

**追问：唯一索引和 change buffer 的关系，能不能「先缓冲、merge 时再查唯一性」？**
期望答案：不能。唯一性冲突必须在插入语句执行时就报错（事务语义），延迟到 merge 才发现冲突就无法向用户返回正确的错误，也破坏约束的即时性。这是语义约束，不是实现偷懒。

### 5.3 merge 时机

**结论**：merge 发生在**页被读入时（主路径）+ 后台空闲时 + slow shutdown**，且可能延续到事务提交之后、甚至重启之后。

| 时机 | 源码锚点 | 说明 |
| --- | --- | --- |
| 页被读入 BP | `ibuf0ibuf.cc#ibuf_merge_or_delete_for_page`（由 `buf0buf.cc#buf_page_io_complete` 读完成路径调用，已核实调用点） | 读页时把该页积压的 ibuf 记录一次性应用；这是最主要的 merge 路径 |
| 后台空闲 | `ibuf0ibuf.cc#ibuf_merge_in_background(bool full)` | master 线程在系统接近空闲时周期性合并；`innodb_io_capacity` 限制后台 merge 的 IO 预算（官方 FAQ 口径） |
| slow shutdown | `innodb_fast_shutdown=0` 时全量 merge | 手册："The InnoDB main thread merges buffered changes when the server is nearly idle, and during a slow shutdown" |
| 崩溃恢复 | 恢复过程读页时同样触发 merge | ibuf 持久化在系统表空间，重启不丢；手册明确 merge "may also continue to occur after a transaction is committed, and even after a server shutdown and restart" |

**关键认知**：change buffer 的修改**受 redo 保护**（ibuf 操作本身写 redo），所以崩溃不丢；但「已提交事务的二级索引修改可能还没落到索引页上」是常态——查询读页时 merge 保证读到正确结果，对外语义无损。

### 5.4 边界与代价

- **写多读少、二级索引多、数据远大于 BP** 的负载收益最大（批量导入、日志类写入）：省掉大量随机读；
- **读多写少 / 数据基本在 BP** 的负载收益趋零甚至为负：页本来就在内存，缓冲反而多一次 ibuf 写 + merge 开销，还挤占 BP（最多 25%）；
- **merge 风暴**：积压大量 ibuf 后，一次集中读（或后台 merge）会引发密集 IO，手册警告 "Change buffer merging may take several hours ... disk I/O is increased, which can cause a significant slowdown for disk-bound queries"；
- **版本态度变化**：8.4 把 `innodb_change_buffering` 默认改为 **none**（官方理由：现代 SSD 上管理 change buffer 的开销常常超过合并写带来的收益）；9.5.0 又改回 **all**（WL #16967）。这说明它是**负载敏感的优化，不是普适真理**——详见第 10 节。

### 5.5 实践与追问

- 8.0 默认 `innodb_change_buffering=all`（缓冲 inserts + delete-mark + purges，源码 `IBUF_USE_ALL` 已核实）；可选 none/inserts/deletes/changes/purges；
- 观察：`SHOW ENGINE INNODB STATUS` 的 `INSERT BUFFER AND ADAPTIVE HASH INDEX` 段，`Ibuf: size ... seg size ... merges` 与 merged operations 计数；
- 写密集实例可上调 `innodb_change_buffer_max_size`（≤50），但要意识到这是在用数据页缓存换写缓冲；
- SSD + 读多写少：可以实验 `none` 对比（8.4 已默认这么做）。

**追问：change buffer 什么时候生效？为什么唯一索引不能用？**
期望答案：生效三条件——非唯一二级索引、目标页不在 BP、未超容量上限；生效时把修改记入 ibuf 树（占 BP、持久化在系统表空间），读页/后台/shutdown 时 merge。唯一索引必须读页做唯一性检查，页都读进来了就没有缓冲的意义，且唯一性冲突必须即时报错、不能延迟到 merge。

---

## 6. adaptive hash index：O(1) 等值捷径与它的 latch 代价

### 6.1 机制

**结论**：AHI 是 InnoDB 在 B+ 树之上**自动为热点页建立的哈希索引**，把被反复等值访问的索引查找从 O(log N) 的 B+ 树下降变成 **O(1) 的哈希直查**。它是「自适应」的：只有监控到某种搜索模式反复出现才建，且只建**部分**（热点页、键前缀）。

官方手册口径（已核实）："Based on the observed pattern of searches, a hash index is built using a prefix of the index key ... Hash indexes are built on demand for the pages of the index that are accessed often."

源码链路（`btr0sea.cc`，函数名均已核实）：

1. **模式监控**：`btr_search_info_update_slow` 统计每个索引的搜索模式（同一前缀被反复等值命中）；
2. **建哈希**：达到阈值后 `btr_search_build_page_hash_index` 为该页构建哈希表项，key 是索引键前缀，value 指向页内记录；
3. **走捷径**：后续查找先试 `btr_search_guess_on_hash`，命中则跳过 B+ 树下降直接定位记录；
4. **失效维护**：页修改/淘汰时 `btr_search_drop_page_hash_index` 清理；`btr_search_disable` 关闭时清空全部。

**「partial」的含义**：不是给整棵索引建哈希，而是只给「访问模式证明值得」的页建；键前缀长度也是自适应的。这控制了内存与维护成本。

### 6.2 参数与内存

| 参数 | 8.0 默认 | 说明 |
| --- | --- | --- |
| `innodb_adaptive_hash_index` | **ON**（源码 `true` 已核实） | 动态开关；关闭立即清空哈希表 |
| `innodb_adaptive_hash_index_parts` | **8**（范围 1~512，只读） | 分区数，每分区独立 latch |

内存来源（源码已核实，纠正一个常见误传）：`btr_search_sys_create` 用 `ut::new_with_key<btr_search_sys_t>(mem_key_ahi, ...)` 与 `MEM_HEAP_FOR_BTR_SEARCH` 独立堆分配——**AHI 不占 BP 页帧，是额外内存**。热点等值负载下 AHI 可能占到可观内存，内存账本（第 8 节）要单列。

### 6.3 边界：latch 竞争与负优化

**结论**：AHI 的查找要拿分区 latch（读 latch），维护/失效要拿写 latch。**高并发下 latch 本身可能成为瓶颈，AHI 反而拖慢查询**——这是它从 8.4 起默认关闭的直接原因。

机制细节：

- 8.0 已把全局 `btr_search_latch` 拆成**每分区一个 rw-lock**（`btr_search_sys_t::search_part_t::initialize` 里 `rw_lock_create(btr_search_latch_key, &latch, ...)`，已核实），索引绑定到固定分区；
- 但分区数有限（默认 8），**多个并发 join / 高并发等值查询**仍会撞同一分区 latch；页分裂、记录移动、页淘汰触发的 AHI 维护拿写 latch，会阻塞该分区所有查找；
- 官方手册的诊断方法（已核实原文）："You can monitor adaptive hash index use and contention in the SEMAPHORES section of SHOW ENGINE INNODB STATUS output. If there are numerous threads waiting on rw-latches created in btr0sea.c, consider increasing the number of adaptive hash index partitions or disabling the adaptive hash index."

**不适用 / 收益低的查询**：范围扫描（哈希无法服务范围）、`LIKE '%...'` 模糊匹配（手册明确 "Queries with LIKE operators and % wildcards also tend not to benefit"）、访问模式分散的负载（建了也用不上，白付维护成本）。

**收益场景**：表基本在内存、等值点查为主、访问模式集中（如主键/唯一键高频点查）——手册形容为 "perform more like an in-memory database"。

### 6.4 实践与追问

- 诊断三板斧：`SHOW ENGINE INNODB STATUS` 的 SEMAPHORES 段找 `btr0sea.cc` 的 rw-latch 等待；对比开关 AHI 的基准测试（手册原话建议 "consider running benchmarks with it enabled and disabled"）；观察 `information_schema.INNODB_METRICS` 中 adaptive hash 相关计数（如 `adaptive_hash_searches`、`adaptive_hash_searches_btree`，后者高说明哈希没命中、退回 B+ 树）；
- 竞争严重：先试 `innodb_adaptive_hash_index_parts` 调大（如 16/32，需重启），仍不行就关；
- 8.4+ 默认 OFF，升级后若负载确实受益可显式开回——**默认值变化不代表功能被删**。

**追问：AHI 的利弊？什么时候该关？**
期望答案：利——热点等值查询 O(1)，省 B+ 树下降；弊——独立内存开销、分区 latch 竞争（高并发 join/等值撞锁）、页维护时的写 latch 阻塞、范围/LIKE 无收益。SEMAPHORES 段大量 btr0sea rw-latch 等待、或基准测试关掉更快时，就关。8.4 起官方默认已关，理由是 SSD 时代 B+ 树下降本身已足够快、竞争代价更突出。

---

## 7. doublewrite：部分页写的最后防线

### 7.1 问题：partial page write（torn page）

**结论**：InnoDB 页默认 16KB，而 OS/磁盘的原子写单位通常只有 4KB（甚至 512B 扇区）。**一次 16KB 页写可能在断电/崩溃时只写了一半**——页内新旧数据混杂，checksum 损坏。这种「部分页写」**redo 也救不了**：redo 记录的是「在某个页的某个偏移做了什么修改」，应用 redo 的前提是有一个**完整的基线页**；基线页本身是 torn 的，redo 无从施加。

doublewrite 就是为这个缺口兜底：**先把整页顺序写到一个共享的 doublewrite 区域并 fsync，再把页写到数据文件的真实位置**。崩溃恢复时若发现数据文件里的页损坏，就从 doublewrite 区域找回完整副本，然后再应用 redo。

### 7.2 机制与恢复判定

写路径（`buf0dblwr.cc`，8.0.20+ 实现，函数名已核实）：

```text
脏页刷盘
  → dblwr::write(flush_type, bpage, sync)
  → Double_write::write_pages
      ├─ write_dblwr_pages：批量顺序写 doublewrite 文件 + 一次 fsync
      └─ write_data_pages：再把各页写到数据文件真实位置
```

手册强调代价没有想象中大（已核实原文）："Although data is written twice, the doublewrite buffer does not require twice as much I/O overhead or twice as many I/O operations. Data is written to the doublewrite buffer in a large sequential chunk, with a single fsync() call"（`O_DIRECT_NO_FSYNC` 时除外）。**写放大 ≈ 2 倍数据量，但 IO 次数不是 2 倍**——顺序大块写 + 单次 fsync 是它便宜的原因。

恢复判定（`buf0dblwr.cc#dblwr::recv::recover` → `recv::Pages::dblwr_recover_page`，已核实逻辑）：

1. 启动时加载 doublewrite 文件里的页副本；
2. 对每个副本对应的数据文件页：读出来校验 checksum；
3. **数据页损坏，或数据页全零而 dblwr 副本有效** → 用副本覆盖恢复（日志 "Trying to recover it from the doublewrite file"）；
4. 数据页完好 → 不需要恢复；
5. 恢复出完整页后，再走正常 redo apply。

**与 redo 的分工**（交叉链接 [redo/undo 与 binlog](redo-undo-and-binlog.md)）：

| 机制 | 解决什么 | 粒度 |
| --- | --- | --- |
| redo log | 已提交事务的修改不丢（持久性） | 页内物理修改记录 |
| doublewrite | 页本身的完整性（torn page 可修复） | 整页副本 |

一句话：**doublewrite 保证「页是完整的」，redo 保证「页上的修改不丢」；恢复时先修页、再重放**。两者缺一不可（在支持原子写的存储上 doublewrite 可省，见 7.5）。

### 7.3 8.0.20+：独立 doublewrite 文件

**结论**：8.0.20 起 doublewrite 从系统表空间搬到**独立文件**，命名 `#ib_<page_size>_<file_number>.dblwr`（16KB 页即 `#ib_16384_0.dblwr`、`#ib_16384_1.dblwr`；`DETECT_ONLY` 模式为 `.bdblwr`）。源码 `buf0dblwr.cc#dblwr_file_open` 拼接文件名（已核实），手册口径一致。

| 参数 | 引入版本 | 8.0 默认 | 说明 |
| --- | --- | --- | --- |
| `innodb_doublewrite` | — | ON | 8.0.30 起支持 ON/OFF/DETECT_ONLY/DETECT_AND_RECOVER |
| `innodb_doublewrite_dir` | 8.0.20 | 数据目录（`innodb_data_home_dir`） | 目录名自动加 `#` 前缀避免与 schema 名冲突；建议放最快存储 |
| `innodb_doublewrite_files` | 8.0.20 | 手册口径：每 BP 实例 2 个（flush list 用 + LRU 用），最少 2、最多 2×实例数 | 见下方源码口径差异说明 |
| `innodb_doublewrite_pages` | 8.0.20 | 0 = 自动取 `innodb_write_io_threads`（默认 4） | 每线程批量写的页数；8.4 默认改 128 |
| `innodb_doublewrite_batch_size` | 8.0.20 | 0 | 官方文档注明其功能已被 `innodb_doublewrite_pages` 取代 |

**一处文档与源码的口径差异（高级细节）**：手册与 8.4 变更表都说 8.0 默认文件数是「实例数×2」，但对照 8.0.20 tag 与当前 8.0 分支源码，`dblwr::n_files` 未配置（0）时 `dblwr::open()` 直接取 **2**，并没有乘实例数的逻辑；每实例的 flush list / LRU 两类写请求是靠文件内的 **segment** 区分的（`Double_write::s_n_instances = max(4, 实例数×2)`，再按文件数切分 segment）。即逻辑上「每实例两类写区域」，物理文件数默认就是 2。实际文件数以数据目录里的 `#ib_*.dblwr` 为准。

8.0.30 的两个新档位（Facebook 贡献，release notes 已核实）：

- `DETECT_AND_RECOVER`：等同 ON，完整写页内容、可修复；
- `DETECT_ONLY`：**只写元数据（space_id, page_no, LSN），不写页内容**（`.bdblwr` 文件，源码 `Reduced_double_write` 类）。能检测 torn page 但**不能修复**——发现损坏直接 abort，期望用户从备份恢复（源码注释已核实）。适合「有可靠备份/复制、只想省写放大」的场景。
- 8.0.30+ 支持在 ON/DETECT_AND_RECOVER/DETECT_ONLY 之间动态切换；**与 OFF 之间不能动态切**。

### 7.4 边界与代价

- **写放大**：数据量约 2 倍（顺序写 + 单次 fsync 摊薄了 IO 次数成本）；写密集负载下 dblwr 文件所在盘可能成为瓶颈——所以手册建议放最快介质；
- **可以关闭的情形**：① 存储支持 16KB 原子写（手册点名 Fusion-io NVMFS：dblwr 文件放上去会**自动禁用** doublewrite 改用原子写，注意这是全局开关，非 Fusion-io 上的数据文件也一并失去保护）；② 只读副本/可重建数据、基准测试等「性能优先于完整性」场景；③ DETECT_ONLY + 可靠备份兜底；
- **不要为了省 IO 盲目 OFF**：普通 ext4/xfs +  SSD 不保证 16KB 原子写，OFF 之后 torn page 只能靠备份恢复；
- 8.0.23 起加密表空间的 dblwr 页自动加密、页压缩表空间的 dblwr 页自动压缩（手册已核实）——dblwr 文件里可能混有多种页类型。

### 7.5 追问

**追问：doublewrite 为什么需要？redo 不是已经保证持久性了吗？**
期望答案：redo 是页内修改的物理逻辑日志，重放需要完整基线页；16KB 页写跨越多个 4KB OS 页，断电可能产生 torn page，redo 对损坏的基线页无能为力。doublewrite 先顺序写整页副本再写数据文件，恢复时用副本修复 torn page，再应用 redo。它补的是「页完整性」这一环，不是替代 redo。

**追问：doublewrite 写两次，为什么手册说不需要两倍 IO？**
期望答案：第一次是批量顺序写 + 一次 fsync，第二次才是分散的数据文件写；顺序大块写的单位 IO 成本远低于随机写，fsync 次数也没翻倍。代价主要是写带宽（约 2 倍数据量），不是 IO 次数。

---

## 8. 其他内存：log buffer、per-connection buffer 与 OOM 账本

### 8.1 全局内存清单

**结论**：MySQL 进程内存 = **全局共享部分 + 每连接部分 × 连接数 + 临时表**。BP 只是全局部分的大头，不是全部。

| 全局组件 | 参数 / 默认（8.0，已核实） | 说明 |
| --- | --- | --- |
| Buffer Pool | `innodb_buffer_pool_size` 128MB | 第 1 节 |
| log buffer | `innodb_log_buffer_size` **16MB** | redo 的内存缓冲，事务提交/写满时刷盘；大事务多可调大（8.4 默认 64MB） |
| AHI | 独立堆，无固定上限 | 随热点增长，第 6 节 |
| lock_sys / 字典缓存 / ibuf 元数据 | 动态 | 锁多、表多时增长 |
| Performance Schema | 启动时按配置分配 | 监控本身也吃内存，且**分配后到重启才释放**（官方 memory-use 文档口径） |
| thread cache | `thread_cache_size` 自动（8 + max_connections/100，上限 100；默认 max_connections=151 → 9） | 缓存空闲连接线程，复用栈与部分结构 |

### 8.2 per-connection buffer：乘以连接数才是真实内存

**结论**：下列 buffer 是**会话级、按需分配**的——单看默认值都很小，但**每个连接、甚至每条查询的每个排序/每个 join 都可能各分配一份**，高并发下总量惊人。

| 参数 | 8.0 默认（源码已核实） | 分配时机 |
| --- | --- | --- |
| `sort_buffer_size` | 256KB | 每次需要排序的操作（filesort） |
| `join_buffer_size` | 256KB | 每个无法用索引的 join（BNL/BKA）；**一条多表 join 查询可能分配多个** |
| `read_buffer_size` | 128KB | 每个顺序扫描的表 |
| `read_rnd_buffer_size` | 256KB | 排序后按序回表读 |
| `tmp_table_size` | 16MB | 每个内部内存临时表的上限（与 `max_heap_table_size` 取小）；超过转磁盘 |
| `binlog_cache_size` | 32KB | 每连接的事务 binlog 缓存，超过落临时文件 |
| `thread_stack` | 1MB（8.0.27 起从 256KB 上调，release notes 已核实） | 每连接线程栈 |
| `net_buffer_length` | 16KB | 连接/结果缓冲，可增长到 `max_allowed_packet` |

两个关键边界：

1. **「按需」不等于「安全」**：500 个连接同时跑复杂查询，每连接 sort + join×2 + read + tmp 各一份，就是 500 × (256K + 512K + 128K + 16M) ≈ 8.5GB——这还没算 BP。把 `sort_buffer_size` 从 256K 调到 8M 看似无害，乘以并发就是灾难；
2. **临时表引擎**：8.0 内部临时表默认走 TempTable 引擎（`internal_tmp_mem_storage_engine`），另有全局内存上限 `temptable_max_ram`；MEMORY 引擎临时表才严格受 `tmp_table_size`/`max_heap_table_size` 约束。大 GROUP BY / UNION / 派生表是临时表内存大户。

### 8.3 内存估算公式与示例

```text
mysqld 内存 ≈ 全局部分
              (BP + log_buffer + AHI + lock_sys + 字典 + P_S + thread_cache)
            + 峰值活跃连接数 × 每连接 buffer 期望值
            + 并发临时表内存
            + OS / 其他进程预留
```

**示例：64GB 专用机，峰值 500 活跃连接，OLTP 为主**：

| 项 | 估算 |
| --- | --- |
| BP | 44~48GB（约 70%） |
| log buffer | 16MB（大事务多可 64MB） |
| AHI + lock_sys + 字典 + P_S | 预留 2~4GB（热点等值负载 AHI 可能更大） |
| per-connection | 500 × ~1MB（栈 + 常规 buffer 期望）≈ 0.5GB；复杂查询并发高时按 8.2 放大 |
| 临时表 | 视查询而定，预留 1~2GB |
| OS + agent | 2~4GB |

结论：48GB BP 在这台机器上是「激进但可行」的上限；若连接数上千或报表查询多，应降到 40GB 量级。**公式的意义不是算出精确值，而是强制你把每一项都过一遍**。

### 8.4 OOM 排查

典型症状：mysqld 被 OOM killer 杀掉、或日志出现 "Out of memory (Needed N bytes)"。排查顺序：

1. `dmesg` / `/var/log/messages` 确认是否 OOM killer，看被杀进程的 RSS；
2. 对照 8.3 账本：BP 是否超配？`max_connections` 与实际峰值连接（`Max_used_connections`）？有没有人把 sort/join/tmp buffer 调得巨大？
3. `performance_schema` 内存插桩定位大头：

```sql
SELECT event_name, current_alloc
FROM sys.memory_global_by_current_bytes
LIMIT 15;   -- 8.0 默认开启 memory/% 插桩
```

4. 临时表/大查询方向：`Created_tmp_disk_tables` 增速、慢日志里的 filesort/临时表；
5. 容器场景：cgroup memory limit 与 BP 配置是否匹配（容器里「物理内存」的探测可能失真，`innodb_dedicated_server` 慎用）。

完整方法论与案例见 [性能排障](performance-troubleshooting.md)。

**追问：sort_buffer_size 调大一定更快吗？**
期望答案：不一定。它是 per-sort 分配，调大减少排序落盘的概率，但高并发下总内存 = 值 × 并发排序数，可能触发 OOM 或 swap（比落盘更慢）。正确姿势是保持较小默认值，用索引消除 filesort，个别大会话用 `SET SESSION` 临时调大。

---

## 9. Buffer Pool 预热与监控

### 9.1 预热：dump / load

**结论**：重启后 BP 是冷的，命中率要爬很久。InnoDB 提供**关机时 dump 热页清单、启动时异步 load** 的预热机制，8.0 默认开启。

| 参数 | 8.0 默认（源码已核实） | 说明 |
| --- | --- | --- |
| `innodb_buffer_pool_dump_at_shutdown` | ON | 关机时保存热页清单 |
| `innodb_buffer_pool_load_at_startup` | ON | 启动时后台加载 |
| `innodb_buffer_pool_dump_pct` | 25 | 每个 BP 实例只 dump 最近最热的 25% 页 |
| `innodb_buffer_pool_filename` | `ib_buffer_pool`（数据目录） | 清单文件名 |

关键机制与边界（官方手册已核实）：

- **dump 的只是 (tablespace_id, page_id) 清单，不是页内容**——文件很小；load 时按清单重新从磁盘读页；
- **load 是后台异步的，不阻塞启动**（"Page loading happens in the background, and does not delay database startup"）；清单里已不存在的页会被跳过；
- 压缩页按压缩形态载入，解压留给连接线程（单线程解压不划算）；
- 运行中也能手动 dump/load：

```sql
SET GLOBAL innodb_buffer_pool_dump_now = ON;
SET GLOBAL innodb_buffer_pool_load_now = ON;
SET GLOBAL innodb_buffer_pool_load_abort = ON;   -- 中止加载
SHOW STATUS LIKE 'Innodb_buffer_pool_dump_status';
SHOW STATUS LIKE 'Innodb_buffer_pool_load_status';
```

- 典型用法：跑报表/维护任务**前** dump 一份「干净热态」，任务把 BP 污染后 load 回来；
- 启动加载进度可用 Performance Schema 的 `stage/innodb/buffer pool load` 观察（需启动时启用对应 instrument/consumer）。

**追问：预热为什么能加速？load 会不会拖慢启动？**
期望答案：load 把重启前的热页清单批量读回，避免业务流量逐页冷读；批量 IO 比零散读更快。load 在后台线程异步执行，不阻塞启动；代价是启动后一段时间内的后台读 IO，以及清单只覆盖最热 25%（可调 `dump_pct`）。

### 9.2 命中率与脏页监控

**结论**：命中率 = **1 − Innodb_buffer_pool_reads / Innodb_buffer_pool_read_requests**。前者是「BP 没满足、必须读盘」的次数，后者是逻辑读请求总数。

```sql
SHOW GLOBAL STATUS LIKE 'Innodb_buffer_pool_read%';

-- 用 performance_schema 计算（累计口径）
SELECT
  ROUND((1 - reads.v / requests.v) * 100, 3) AS hit_rate_pct
FROM
  (SELECT VARIABLE_VALUE v FROM performance_schema.global_status
    WHERE VARIABLE_NAME = 'Innodb_buffer_pool_reads') reads,
  (SELECT VARIABLE_VALUE v FROM performance_schema.global_status
    WHERE VARIABLE_NAME = 'Innodb_buffer_pool_read_requests') requests;
```

**两个口径陷阱**：

1. 状态变量是**启动以来累计值**，运行数月的实例累计命中率会掩盖最近的崩塌——监控要用**区间增量**（如 60 秒 delta）算命中率；
2. 命中率 99% 听起来高，但 1% 的 miss 在每秒百万次逻辑读下就是每秒一万次磁盘读——**结合 reads/s 的绝对值看**。

其他关键指标：

| 指标 | 来源 | 看什么 |
| --- | --- | --- |
| `Innodb_buffer_pool_pages_dirty` / `_pages_total` | SHOW STATUS | 脏页比例趋势（对照 4.2 水位） |
| `Innodb_buffer_pool_pages_free` + `Innodb_buffer_pool_wait_free` | SHOW STATUS | 组合判断刷脏悬崖（4.3） |
| `Buffer pool hit rate 1000 / 1000`、`youngs/s`、`non-youngs/s`、`Pages evicted without access` | SHOW ENGINE INNODB STATUS（BUFFER POOL AND MEMORY 段） | 近期窗口命中率、晋升/未晋升速率、预读浪费 |
| `Free buffers` / `Database pages` / `Old database pages` / `Modified db pages` / `Pending writes: LRU, flush list, single page` | 同上 | 各链表水位与 pending IO |
| pool_size / free_buffers / hit_rate / pages_made_young 等 | `information_schema.INNODB_BUFFER_POOL_STATS` | 每实例结构化指标，适合采集 |
| `Ibuf: size ... merges` | SHOW ENGINE INNODB STATUS（INSERT BUFFER AND ADAPTIVE HASH INDEX 段） | change buffer 规模与合并量 |
| SEMAPHORES 段 btr0sea rw-latch 等待 | 同上 | AHI 竞争（6.3） |

**经验阈值**（工程经验，非官方硬指标）：OLTP 实例区间命中率持续 > 99% 健康；跌破 95% 且 reads/s 激增，基本可断定工作集超出 BP 或遭遇扫描污染——先区分这两种原因（看有没有大扫描、`non-youngs/s` 是否异常），再决定加内存还是治查询。

### 9.3 实践与追问

- 把「区间命中率 + wait_free + 脏页比例 + reads/s」做成一组告警，而不是只盯累计命中率；
- 重启/切换演练时验证 dump/load 生效（看 load_status 与启动后命中率曲线）；
- `information_schema.INNODB_BUFFER_PAGE` 能逐页看 BP 内容，但**扫描开销大，生产慎用**。

**追问：命中率 100% 是不是就万事大吉？**
期望答案：不是。① 累计口径可能掩盖近期问题；② 命中率只反映读，写路径的刷脏悬崖（wait_free）、AHI latch 竞争、锁等待都不体现在命中率里；③ 纯内存小数据集天然 100%，没有区分度。要组合指标看。

---

## 10. 版本差异速查（8.0.x / 8.4 LTS / 9.x）

**结论**：本文机制在 8.0/8.4/9.x 一脉相承，但**默认值在 8.4 发生了一轮「SSD 时代大调整」**，9.5.0 又回调了 change buffering。背默认值必须带版本号。

8.0 系列内的关键节点（均已对照官方 release notes / 手册核实）：

| 版本 | 变化 |
| --- | --- |
| 8.0.3 | `innodb_flush_neighbors` 默认 0、`innodb_max_dirty_pages_pct` 默认 90、`_lwm` 默认 10（此前分别为 1、75、0） |
| 8.0.18 | 新增 `innodb_idle_flush_pct`（默认 100），限制空闲期刷脏 |
| 8.0.20 | doublewrite 移出系统表空间 → 独立 `.dblwr` 文件；新增 dir/files/pages/batch_size 四参数 |
| 8.0.23 | dblwr 页随表空间自动加密/压缩 |
| 8.0.27 | `thread_stack` 默认上调到 1MB |
| 8.0.30 | `innodb_doublewrite` 新增 DETECT_ONLY/DETECT_AND_RECOVER；redo 改为 `innodb_redo_log_capacity`（默认 100MB，32 文件 `#innodb_redo`），`innodb_log_file_size`/`innodb_log_files_in_group` 废弃；`innodb_doublewrite_batch_size` 功能被 `innodb_doublewrite_pages` 取代 |

**8.4 LTS 默认值变化**（官方「Changes in MySQL 8.4」表格，已逐项核实）：

| 变量 | 8.0 默认 | 8.4 默认 |
| --- | --- | --- |
| `innodb_adaptive_hash_index` | ON | **OFF** |
| `innodb_change_buffering` | all | **none** |
| `innodb_buffer_pool_instances` | 8（BP<1GiB 时 1） | BP≤1GiB 时 1；否则 min(BP/chunk 数的一半, 逻辑 CPU 数的 1/4)，范围 1~64 |
| `innodb_io_capacity` | 200 | **10000** |
| `innodb_io_capacity_max` | 2×io_capacity（最低 2000） | 2×io_capacity |
| `innodb_doublewrite_files` | 2（手册口径写作实例数×2，源码默认 2，见 §7.3） | 2 |
| `innodb_doublewrite_pages` | write_io_threads（4） | **128** |
| `innodb_log_buffer_size` | 16MB | **64MB** |
| `innodb_page_cleaners` | 4 | 等于实例数 |
| `innodb_flush_method`（Linux） | fsync | O_DIRECT（支持时） |
| `innodb_buffer_pool_in_core_file` | ON | OFF（支持 MADV_DONTDUMP 时） |
| `--innodb-dedicated-server` 行为（变量默认仍 OFF） | ON 时自动设置 `innodb_flush_method=O_DIRECT_NO_FSYNC`，redo 容量按内存计算（§1.2） | ON 时**不再自动改 `innodb_flush_method`**；`innodb_redo_log_capacity` 计算改为**基于 CPU**（8.4 nutshell 已核实） |

官方对 AHI 关闭与 change buffering 关闭的解释口径：现代 SSD 上 B+ 树下降已足够快、AHI latch 竞争得不偿失；change buffer 的管理开销常常超过合并写的收益。**注意：两者都是默认值变化，功能仍在，可显式开启。**

**9.x**：9.5.0（2025-10-21，Innovation）把 `innodb_change_buffering` 默认**改回 all**（WL #16967，release notes 原文 "the default value of innodb_change_buffering is ALL. This improves handling of secondary index updates"），后续 9.7 LTS 沿用。change buffer 的官方态度在「SSD 上默认关」与「仍值得默认开」之间摇摆过——面试谈到它时，**讲清收益条件（5.4）比背某个版本的默认值更重要**。

---

## 11. 高频追问集

**Q1：InnoDB 的 LRU 为什么不用朴素 LRU？怎么改进的？**
期望答案：朴素 LRU 会被全表扫描/预读的一次性访问污染，热页被挤出。改进：① young（≈5/8）/old（≈3/8）分区；② 新页插 old 区头部（midpoint insertion，`buf_LRU_add_block_low`）；③ old 页首次访问后超过 `innodb_old_blocks_time`（默认 1000ms）再被访问才晋升 young（`buf_page_peek_if_too_old`）；④ young 区靠近头部的页访问不移动（freed_page_clock 启发式，省 mutex）。扫描页只在 old 区流转淘汰，热页受保护。

**Q2：为什么不是每次访问都把页移到 LRU 头部？**
期望答案：热页访问频率极高，每次移链都要拿 LRU_list_mutex，锁竞争会吃掉收益。源码用淘汰时钟判断：页还在 young 区前 1/4 就不动，漂远了才移头（`buf_page_peek_if_young`）。预读页可能只用一次，频繁移动也是浪费。

**Q3：change buffer 什么时候生效？为什么唯一索引不能用？**
期望答案：非唯一二级索引 + 目标页不在 BP + 未超 `innodb_change_buffer_max_size`（默认 25%）时，把 insert/delete-mark/purge 记入 ibuf 树，读页/后台空闲/slow shutdown 时 merge。唯一索引必须立即读页做唯一性检查，页读进来了缓冲就失去前提，且唯一冲突必须即时报错。聚簇索引、全文/空间索引、含降序列的索引也不支持。

**Q4：doublewrite 为什么需要？和 redo 什么关系？**
期望答案：16KB 页写不原子，断电产生 torn page；redo 重放需要完整基线页，救不了 torn page。doublewrite 先顺序写整页副本 + fsync，再写数据文件；恢复时数据页损坏就用副本修复，再应用 redo。doublewrite 管页完整性，redo 管修改不丢。写放大约 2 倍数据量但 IO 次数不翻倍（顺序大块 + 单 fsync）。

**Q5：AHI 的利弊？什么时候关？**
期望答案：热点等值 O(1) 直查，省 B+ 树下降；代价是独立内存、分区 latch 竞争（高并发 join/等值）、维护写 latch、范围/LIKE 无收益。SEMAPHORES 段大量 btr0sea rw-latch 等待或基准测试关闭更快时关；8.4 起默认 OFF。

**Q6：Buffer Pool 大小怎么设？**
期望答案：专用机物理内存 50~75%（官方上限口径 80%），但要先扣 log buffer、AHI、lock_sys、per-connection buffer×峰值连接、临时表、OS；用区间命中率与 wait_free 验证。多实例（默认 8）分摊 mutex 竞争；在线调整按 chunk×instances 粒度。`innodb_dedicated_server` 可自动配置（>4GB 内存给 75%）。

**Q7：脏页什么时候刷？刷不过来会怎样？**
期望答案：page cleaner 每秒自适应刷（脏页比例 lwm 10%/高水位 90% + redo 年龄双信号，`Adaptive_flush`）；redo 告急 sharp/sync flush；shutdown 全量刷。刷不过来 → free list 空 → 用户线程 `buf_flush_single_page_from_LRU` 同步刷单页（性能悬崖），信号是 `Innodb_buffer_pool_wait_free` 上涨。治理：io_capacity 匹配 SSD、lru_scan_depth×instances 补水、加大 redo 容量。

**Q8：为什么全表扫描可能污染缓存？怎么防？**
期望答案：见 Q1。补充：预读页同样走 midpoint 规则；`Pages evicted without access` 量化浪费；必要时调大 old_blocks_pct/old_blocks_time，或从业务侧避免无 WHERE 大扫描（分页、覆盖索引、归档）。

**Q9：重启后命中率很低怎么办？**
期望答案：确认 dump/load 开启（8.0 默认 ON，dump_pct 25）；load 异步不阻塞启动；可手动 dump_now/load_now；预案：报表任务前 dump 干净热态、任务后 load 恢复。长期看是工作集与 BP 容量匹配问题。

**Q10：MySQL 内存怎么估算？OOM 怎么查？**
期望答案：全局（BP+log buffer+AHI+lock_sys+P_S）+ 每连接 buffer×活跃连接 + 临时表。per-connection buffer 按需分配但会乘以并发（sort/join 每条查询每个操作一份）；dmesg 确认 OOM killer → 对账本 → sys.memory_global_by_current_bytes 定位 → 查大查询/临时表。容器注意 cgroup limit。

**Q11：8.4 升级后哪些内存相关默认值变了？**
期望答案：AHI OFF、change_buffering none、io_capacity 10000、log_buffer 64MB、dblwr pages 128/files 2、instances 自动计算、page_cleaners=实例数、flush_method O_DIRECT（Linux）。9.5.0 又把 change_buffering 改回 all。升级评估要逐项对照负载，而不是假设「新默认一定更好」。

---

## 12. 参考资料

官方文档（本文默认值与机制口径的核实来源；dev.mysql.com 与 docs.oracle.com 镜像内容一致）：

- Buffer Pool（LRU/midpoint/监控指标）：<https://dev.mysql.com/doc/refman/8.0/en/innodb-buffer-pool.html>
- Buffer Pool Flushing（自适应刷脏/page cleaner/水位）：<https://dev.mysql.com/doc/refman/8.0/en/innodb-buffer-pool-flushing.html>
- Change Buffer：<https://dev.mysql.com/doc/refman/8.0/en/innodb-change-buffer.html>；8.4 FAQ：<https://dev.mysql.com/doc/refman/8.4/en/faqs-innodb-change-buffer.html>
- Doublewrite Buffer：<https://dev.mysql.com/doc/refman/8.0/en/innodb-doublewrite-buffer.html>
- Adaptive Hash Index：<https://dev.mysql.com/doc/refman/8.0/en/innodb-adaptive-hash.html>
- Saving and Restoring the Buffer Pool State：<https://dev.mysql.com/doc/refman/8.0/en/innodb-preload-buffer-pool.html>
- Dedicated Server 自动配置：<https://dev.mysql.com/doc/refman/8.0/en/innodb-dedicated-server.html>
- MySQL 8.4 默认值变化表：<https://dev.mysql.com/doc/refman/8.4/en/mysql-nutshell.html> 与 <https://dev.mysql.com/doc/refman/8.4/en/upgrading-from-previous-series.html>
- 8.0.30 Release Notes（DETECT_ONLY、redo capacity）：<https://dev.mysql.com/doc/relnotes/mysql/8.0/en/news-8-0-30.html>
- 9.5.0 Release Notes（change_buffering 改回 all）：<https://dev.mysql.com/doc/relnotes/mysql/9.5/en/news-9-5-0.html>
- 8.0.27 Release Notes（thread_stack 1MB）：<https://dev.mysql.com/doc/relnotes/mysql/8.0/en/news-8-0-27.html>
- 内存使用口径：<https://dev.mysql.com/doc/refman/8.0/en/memory-use.html>

源码锚点（mysql/mysql-server 8.0 分支，`storage/innobase/` 下，函数名均已逐一核实）：

- `buf/buf0buf.cc#buf_page_get_gen` / `#buf_page_init_for_read` / `#buf_page_io_complete` / `#buf_page_create` / `#buf_page_make_young_if_needed`（读页主链路）
- `include/buf0buf.ic#buf_page_peek_if_too_old` / `#buf_page_peek_if_young` / `#buf_page_set_accessed`（晋升判定与首次访问时间）
- `buf/buf0lru.cc#buf_LRU_add_block_low`（midpoint 插入）/ `#buf_LRU_old_adjust_len` / `#buf_LRU_old_ratio_update` / `#buf_LRU_make_block_young` / `#buf_LRU_get_free_block` / `#buf_LRU_get_free_only` / `#buf_LRU_scan_and_free_block`；`include/buf0lru.h`（`BUF_LRU_OLD_MIN_LEN=512`、`BUF_LRU_OLD_RATIO_DIV=1024`）
- `buf/buf0flu.cc#buf_flush_page_coordinator_thread` / `#buf_flush_page_cleaner_thread` / `Adaptive_flush::get_pct_for_dirty` / `Adaptive_flush::get_pct_for_lsn` / `Adaptive_flush::page_recommendation` / `#buf_flush_single_page_from_LRU` / `#buf_flush_LRU_list_batch` / `#buf_flush_try_neighbors`
- `buf/buf0rea.cc#buf_read_page` / `#buf_read_page_low` / `#buf_read_ahead_linear` / `#buf_read_ahead_random`
- `buf/buf0dblwr.cc#dblwr::write` / `#Double_write::write_pages` / `#dblwr_file_open` / `#dblwr::recv::recover` / `#recv::Pages::dblwr_recover_page`（含 `Reduced_double_write`）
- `btr/btr0sea.cc#btr_search_sys_create` / `#btr_search_guess_on_hash` / `#btr_search_info_update_slow` / `#btr_search_build_page_hash_index` / `#btr_search_drop_page_hash_index`
- `ibuf/ibuf0ibuf.cc#ibuf_insert` / `#ibuf_merge_or_delete_for_page` / `#ibuf_merge_in_background`；`include/ibuf0ibuf.h#ibuf_should_try`
- `handler/ha_innodb.cc`（`MYSQL_SYSVAR_*` 默认值定义）、`sql/sys_vars.cc`（server 层 buffer 默认值）

延伸阅读（本仓库兄弟专题）：[InnoDB 存储结构](innodb-storage-structure.md)、[索引与 B+ 树](index-and-bplus-tree.md)、[redo/undo 与 binlog](redo-undo-and-binlog.md)、[MVCC 与 ReadView](mvcc-and-readview.md)、[性能排障](performance-troubleshooting.md)。

书籍：《MySQL 技术内幕：InnoDB 存储引擎》（姜承尧）——BP/ibuf/doublewrite 的中文经典参考（注意其版本基线为 5.6/5.7，8.0 差异以本文与官方文档为准）；《High Performance MySQL》——容量规划与监控方法论。

---

## 附：一页速记

**结构层**
1. BP 缓存一切「页」：数据/索引/undo/ibuf 页；AHI 与 lock_sys 是独立内存，别混说。控制块 buf_block_t + 16KB frame。
2. 三链表：free（空闲）、LRU（热度，young/old）、flush（脏页，按 oldest_modification LSN 排序，服务 checkpoint）。脏页同时挂 LRU 和 flush。
3. 大小：专用机 50~75%（官方口径可到 80%），先扣其他内存再定；默认 128MB、8 实例（<1GB 为 1）、chunk 128MB 在线扩缩。

**LRU 层**
4. 新页插 old 区头部（midpoint，37% old）；首次访问后超过 old_blocks_time=1000ms 再访问才晋升 young；young 前 1/4 的页访问不移动（freed_page_clock 启发式）。
5. 防的是全表扫描与预读污染；扫描页在 old 区内部淘汰，碰不到热页。新建页（页分裂）直接插 young 头。

**刷脏层**
6. page cleaner（1 coordinator + workers，默认 4）每秒自适应刷：脏页比例（lwm 10 / 高水位 90）+ redo 年龄双信号；io_capacity 200 / max 2000 是机械盘遗产，SSD 必须调高。
7. 刷不动 → free list 空 → 用户线程 buf_flush_single_page_from_LRU 同步刷单页 = 性能悬崖；信号 Innodb_buffer_pool_wait_free。

**旁路机制层**
8. change buffer：非唯一二级索引 + 页不在 BP → 记 ibuf（占 BP ≤25%，持久化在系统表空间），读页/后台/shutdown merge；唯一索引必须读页查唯一性，用不了。8.4 默认 none，9.5 改回 all。
9. AHI：热点页键前缀哈希，等值 O(1)；独立内存、8 分区 latch；高并发竞争可负优化，SEMAPHORES 看 btr0sea 等待；8.4 默认 OFF。
10. doublewrite：16KB 页写不原子 → 先顺序写整页副本再写数据文件；恢复时修 torn page 再应用 redo；8.0.20 独立 #ib_16384_*.dblwr 文件；写放大 ~2 倍数据量、IO 次数不翻倍；8.0.30 DETECT_ONLY 只检测不修复。

**内存与运维层**
11. 内存 = 全局 + per-connection×并发 + 临时表；sort/join 256K、read 128K、tmp 16M、栈 1M 都要乘连接数；OOM 先对账本再查 sys.memory_global_by_current_bytes。
12. 预热：dump/load 默认 ON，只存页 ID 清单（最热 25%），异步 load 不阻塞启动。
13. 监控：区间命中率 = 1 − Δreads/Δread_requests（累计值会骗人）；组合 wait_free、脏页比例、youngs/s、evicted without access 看。

**一句话**
> Buffer Pool 的所有设计都围绕同一个矛盾：**内存有限而访问模式复杂**——改进 LRU 区分「真热」与「路过」，刷脏与 checkpoint 区分「写缓冲」与「持久化」，change buffer/AHI/doublewrite 分别在写、读、崩溃安全三个方向上，用可控的额外代价换关键路径的确定性。
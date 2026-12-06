# MySQL 常见面试题总结

> 一句话概括：MySQL 面试考的从来不是"背参数"，而是"你能不能为一个**插件式引擎、B+ 树索引、MVCC + 锁、WAL 日志**的关系数据库说清楚它的**机制如何咬合、边界在哪、故障时怎么兜底**"。

预计阅读时间：大约 75 分钟

版本基线：本文以 MySQL 8.0（InnoDB）为基线，8.4 LTS 与 9.x innovation 差异单独注明（截至 2026-11，最新 LTS 为 9.7，innovation 已切换为日历版本号 26.x，见第 14 章）。

本文按面试真实提问顺序组织：架构与执行流程 → 索引 → 事务与隔离级别 → MVCC → 锁 → 日志 → 内存与 Buffer Pool → SQL 优化 → 表设计 → 复制与高可用 → DDL 与在线变更 → 分库分表 → 性能排查与备份 → 版本演进与选型 → 快问快答。每题都给出**一句话结论 + 展开要点 + 追问方向**，机制与源码细节交给专题，方便临场组织语言。

---

## 0. 怎么用这篇文档

### 0.1 答题四段式

面试官问"MySQL 为什么用 B+ 树做索引"，答"因为查询快"只能拿到 30 分。用四段式：

| 层次 | 内容 | 作用 |
| --- | --- | --- |
| ① 结论 | 一句话给出判断 | 让面试官知道你有整体认知 |
| ② 机制 | 关键实现原理，2~4 个点 | 证明不是背的 |
| ③ 边界 | 什么时候不成立 / 代价是什么 | **区分中级和高级的分水岭** |
| ④ 实践 | 你在项目里怎么用、踩过什么坑 | 把知识变成经验 |

例：

> InnoDB 选 B+ 树本质是**为磁盘 IO 优化**：非叶子节点只存键不存数据，一页能放近千个键（约 960，流行粗估口径约 1170），千万级数据树高只有 3 层，一次点查约 3 次页 IO；叶子节点用双向链表串联，范围查询顺着走就行。**但它的边界是"写放大与页分裂"**——随机主键（如 UUID）会让插入落在随机页上，频繁分裂且缓存命中率差。所以我们线上约定主键用自增或趋势递增的雪花 ID，二级索引尽量覆盖查询列，避免回表。

### 0.2 面试官的四个考察层次

| 层次 | 典型问法 | 期望 |
| --- | --- | --- |
| 会不会用 | 建索引、EXPLAIN 怎么看、慢查询怎么开 | 知道日常开发与排查的基本动作 |
| 懂不懂原理 | B+ 树为什么、MVCC 怎么实现、两阶段提交为什么 | 能讲清索引/事务/日志三套机制如何咬合 |
| 能不能扛事 | 死锁怎么排查、主从延迟怎么办、误删表怎么恢复 | 有排查思路和故障预案 |
| 有没有判断力 | 该不该分库分表、MySQL 还是 PG、RR 还是 RC | 能说"不该用/不该换"的理由 |

### 0.3 阅读路线

| 读者 | 建议章节 |
| --- | --- |
| 初级（1 年内） | 1、2、3.1~3.2、8.1~8.3、9、15 快问快答 |
| 中级（1~3 年） | 3、4、5、6 全部，7、8、10、11 |
| 高级（3 年+） | 5.2 加锁规则、6.3~6.5、10.2~10.4、11.3~11.4、12、13 |
| 选型/架构 | 1.4、12、14，重点看每节的"边界"段落与第 16 章答题模板 |

### 0.4 本主题文档与目录

本主题按「一份总结 + 若干专题」组织，深入细节见下表（新增专题后请同步补充，并在专题文档开头加回本文的链接）：

| 文档 | 内容 |
| --- | --- |
| [MySQL 架构与 SQL 执行流程](architecture-and-sql-execution.md) | 连接层/Server 层/引擎层、一条 SELECT/UPDATE 的旅程、查询缓存移除、InnoDB vs MyISAM |
| [InnoDB 存储结构](innodb-storage-structure.md) | 表空间→段→区→页→行、页结构、行格式、溢出页、2000 万行估算、页分裂 |
| [索引原理：B+ 树与索引设计](index-and-bplus-tree.md) | B+ 树选型、聚簇/二级/回表、覆盖/ICP/MRR、最左前缀、索引失效、8.0 新索引 |
| [查询优化与执行计划](query-optimization-and-explain.md) | 优化器与成本、EXPLAIN 逐字段、join 算法、count/深分页/filesort、慢查询工作流 |
| [事务 ACID 与隔离级别](transaction-and-isolation.md) | ACID 实现映射、四隔离级别、RR vs RC、快照读/当前读、长事务治理 |
| [MVCC 与 ReadView](mvcc-and-readview.md) | 隐藏列、undo 版本链、ReadView 可见性、RC/RR 时机、purge |
| [锁体系与死锁](locking-and-deadlock.md) | 全局/表/行锁、next-key 加锁规则、死锁排查、nowait/skip locked |
| [日志系统：redo/undo/binlog](redo-undo-and-binlog.md) | WAL、三日志、两阶段提交与崩溃恢复、组提交、doublewrite、双 1 |
| [Buffer Pool 与内存管理](buffer-pool-and-memory.md) | 改进 LRU、change buffer、AHI、doublewrite、内存参数与 OOM |
| [复制与高可用](replication-and-high-availability.md) | 三线程复制、延迟、半同步/MGR、GTID、并行复制、故障转移 |
| [表设计与数据类型](schema-design-and-data-types.md) | 范式、char/varchar、datetime/timestamp、utf8mb4、主键策略 |
| [DDL 与在线变更](ddl-and-online-schema-change.md) | delete/truncate/drop、MDL、Online/Instant DDL、gh-ost/pt-osc |
| [分库分表与分布式演进](sharding-and-distributed.md) | 分片键、跨片查询/事务、扩容、中间件、TiDB/OceanBase |
| [性能排查实战](performance-troubleshooting.md) | USE/RED、工具链、七大案例、锁与长事务定位 |
| [备份与恢复](backup-and-recovery.md) | mysqldump/xtrabackup、PITR、误删恢复、备份策略 |
| [版本演进与生态选型](ecosystem-and-new-features.md) | 8.0/8.4 LTS/9.x、MySQL vs PG、云原生、HeatWave |
| [interview-high-frequency.md](interview-high-frequency.md) | 高频面试题速记（80% 场景版）：只收约 80% 面试场景的高频题，面试前 15 分钟速览 |

本文目录：

1. 架构与执行流程
2. 索引
3. 事务与隔离级别
4. MVCC
5. 锁
6. 日志：redo / undo / binlog
7. 内存与 Buffer Pool
8. SQL 优化
9. 表设计与数据类型
10. 复制与高可用
11. DDL 与在线变更
12. 分库分表与分布式演进
13. 性能排查与备份恢复
14. 版本演进与生态选型（加分项）
15. 快问快答 40 题
16. 面试答题模板与反问
17. 参考资料

---

## 1. 架构与执行流程

### 1.1 MySQL 的逻辑架构

**结论**：MySQL 是**分层 + 插件式存储引擎**架构——连接层管连接与认证，Server 层管 SQL 解析/优化/执行与所有跨引擎功能（binlog、函数、存储过程），引擎层管数据的存取，**索引是引擎层的实现，不同引擎的索引结构不同**。

- 连接层：连接管理、认证（8.0 默认 `caching_sha2_password`）、线程复用；
- Server 层：连接器 → 解析器 → 预处理器 → 优化器 → 执行器，外加 binlog 归档日志；
- 引擎层：InnoDB（默认，支持事务/行锁/崩溃恢复）、MyISAM、Memory、Archive 等，通过 handler API 与 Server 层交互。

**追问：为什么"Server 层和引擎层分离"很重要？**
它解释了三个高频现象：① binlog 在 Server 层、redo log 在 InnoDB 层，所以才有两阶段提交（见 6.3）；② `count(*)` 的行为取决于引擎（见 8.2）；③ 锁的粒度取决于引擎——MyISAM 只有表锁，InnoDB 才有行锁。

### 1.2 一条 SELECT / UPDATE 的旅程

**结论**：SELECT 走"连接 → 解析 → 优化 → 执行器调引擎读页"；UPDATE 在此之上多了"**写 undo → 改 Buffer Pool 页 → 写 redo（prepare）→ 写 binlog → redo 提交**"的日志链路。

```text
SELECT：连接器 → 解析器(语法树) → 预处理器(语义检查) → 优化器(选索引/join顺序) → 执行器 → InnoDB 读页返回
UPDATE：同上到执行器 → 取行(当前读,可能加锁) → 记 undo → 改内存页(脏页)
        → redo prepare → 写 binlog → redo commit → 返回客户端（脏页后台异步刷盘）
```

两个关键认知：**返回客户端时数据页可能还没刷盘**（WAL 保证持久性，见 6.2）；**执行器与引擎是逐行交互的**（"边读边发"，不是引擎算完整个结果集再返回）。

**追问方向**：逐步骤细节、8.0 执行器迭代器模型 → [MySQL 架构与 SQL 执行流程](architecture-and-sql-execution.md)。

### 1.3 查询缓存为什么在 8.0 被移除

**结论**：查询缓存（Query Cache）**失效粒度是表级**——表上任何一条写语句都会让该表的所有缓存失效，写多读少场景命中率极低，还引入全局互斥锁竞争，**8.0 直接移除**（5.7.20 起废弃）。

- 缓存 key 是 SQL 文本的精确匹配，多一个空格都不命中；
- 命中前要先拿全局锁检查缓存，高并发下本身就是瓶颈；
- 官方态度：缓存应该放在应用层（Redis / 本地缓存），数据库不做这件事。

**追问：那 MySQL 里还有哪些"缓存"？**
Buffer Pool（页缓存，引擎层，永远值得开）、change buffer（见 7.2）、AHI（见 7.3）——它们缓存的是**页和索引结构**而不是结果集，没有"表级失效"问题。缓存与数据库的一致性治理见 [Redis：缓存三大问题与双写一致性](../redis/cache-patterns-and-consistency.md)。

### 1.4 InnoDB vs MyISAM

| 维度 | InnoDB | MyISAM |
| --- | --- | --- |
| 事务 | 支持（ACID） | 不支持 |
| 锁粒度 | 行锁（MVCC + next-key） | 表锁 |
| 崩溃恢复 | redo log 保证 | 无，需 repair |
| 外键 | 支持 | 不支持 |
| 索引结构 | 聚簇索引（数据即索引） | 非聚簇（索引存行指针） |
| count(*) | 需扫描（MVCC 导致行数不唯一） | 存了行数，无 where 时 O(1) |
| 适用 | 绝大多数 OLTP 场景 | 只读/极少写的遗留场景 |

一句话立场：**8.0 时代没有理由再选 MyISAM**；它的"count 快、全文索引"等优势早已被 InnoDB 追平或替代。

**追问方向**：页结构、行格式、表空间组织 → [InnoDB 存储结构](innodb-storage-structure.md)。

---

## 2. 索引

### 2.1 为什么是 B+ 树

**结论**：B+ 树是**为磁盘 IO 优化的多路平衡查找树**——非叶子节点只存键不存数据，单页能容纳近千个键（源码口径约 960，流行粗估口径约 1170），千万级数据树高约 3 层；叶子节点双向链表相连，天然支持范围查询与排序。

对比其他结构（面试要能说出"为什么不选它们"）：

| 结构 | 不选的理由 |
| --- | --- |
| 哈希表 | 等值 O(1) 但**不支持范围/排序/最左前缀**（Memory 引擎、AHI 用它做补充） |
| 二叉/红黑树 | 树高 log₂N，千万数据约 23 层 ≈ 23 次磁盘 IO；B+ 树只要 3 次 |
| B 树 | 非叶子节点也存数据，单页键更少、树更高；范围查询要中序回溯 |
| 跳表 | 纯内存结构优秀（Redis zset），但磁盘场景页利用率与 IO 次数不如 B+ 树 |

**边界**：B+ 树的优势建立在"页大小 16KB、树高 3~4 层"上；**页分裂**（随机插入导致）和**行过宽**（单页行数变少、树变高）会侵蚀这个优势——这就是主键策略与行格式设计的由来。

**追问方向**：树高与容量估算（"2000 万行"怎么算）、页分裂细节 → [索引原理：B+ 树与索引设计](index-and-bplus-tree.md)、[InnoDB 存储结构](innodb-storage-structure.md)。

### 2.2 聚簇索引、二级索引与回表

**结论**：InnoDB 的**聚簇索引叶子节点存整行数据**（表即索引）；二级索引叶子节点存**索引列 + 主键值**，查非索引列要拿主键回聚簇索引再查一次，这就是**回表**。

- 主键选择顺序：显式 PRIMARY KEY → 第一个非空 UNIQUE 索引 → 隐藏的 6 字节 `DB_ROW_ID`；
- **覆盖索引**：查询列都在二级索引里，免回表，EXPLAIN 显示 `Using index`；
- 推论：**主键越宽，所有二级索引越胖**（每个二级索引条目都背着主键值）——这是"别用 UUID 做主键"的核心论据之一。

**追问：为什么二级索引存主键值而不是行指针？**
页分裂/行移动时物理地址会变，维护所有二级索引的指针代价巨大；主键值是逻辑地址，永远稳定。MyISAM 存物理地址，所以它没有"回表"概念但也没有聚簇。

### 2.3 最左前缀与索引失效

**结论**：联合索引 `(a,b,c)` 按 a→b→c 逐列排序，**查询必须从最左列开始连续匹配**才能用上索引；范围查询（`>`、`<`、`between`、`like 'xx%'`）会**终止后续列的定位**——用不上的是定位，不是过滤，后续列仍可经 ICP 在索引上过滤。

高频失效/部分失效清单：

| 场景 | 结果 | 原因 |
| --- | --- | --- |
| 跳过最左列（只查 b） | 用不上（8.0 可能索引跳跃扫描，条件苛刻） | 全局无序 |
| 对索引列做函数/运算 | 失效 | 破坏有序性，如 `WHERE YEAR(create_time)=2026` |
| 隐式类型转换 | **字符串列传数字 → 失效**；数字列传字符串 → 仍可用 | 转换函数加在谁身上：字符串列被 CAST，索引列被函数包裹 |
| `LIKE '%xx'` 前缀通配 | 失效（可能走全索引扫描） | 无法定位起点 |
| OR 连接非索引列 | 整体失效 | 一侧必须全表扫 |
| `!=`、`NOT IN`、`IS NOT NULL` | 视选择性而定 | 优化器按成本决定，不是"绝对失效" |

**边界**：上面很多"失效"其实是**优化器基于成本主动放弃**（回表代价 > 全表扫描时），不是索引物理上不可用——答出这一层才算懂优化器。8.0 的 ICP（索引条件下推）还能把部分 where 条件下推到引擎层在索引上过滤，减少回表。

**追问方向**：ICP/MRR、索引跳跃扫描、函数索引/降序索引/不可见索引（8.0） → [索引原理：B+ 树与索引设计](index-and-bplus-tree.md)。

### 2.4 索引设计方法论

**结论**：索引设计的核心是**选择性（区分度）+ 查询模式匹配**，不是"给每个 where 列都建索引"。

- 联合索引列序：**等值列在前、范围列在后**，兼顾排序（`ORDER BY` 列接在等值列后可免 filesort）；
- 长字符串用**前缀索引**（`INDEX(col(20))`），代价是失去覆盖索引能力；
- 区分度低的列（性别、状态）单独建索引通常无意义，除非与其他列组成联合索引；
- 8.0 删索引前先设 **invisible**（`ALTER TABLE t ALTER INDEX idx INVISIBLE`）观察一段时间，优化器不再选它但索引仍维护，随时可回滚——比直接 drop 安全得多；
- 索引不是越多越好：每个索引都是一棵独立的 B+ 树，**写放大 + 空间 + 优化器选择成本**。

**追问方向**：成本模型、统计信息与直方图（8.0） → [查询优化与执行计划](query-optimization-and-explain.md)。

---

## 3. 事务与隔离级别

### 3.1 ACID 分别靠什么实现

**结论**：**A（原子性）靠 undo log，D（持久性）靠 redo log，I（隔离性）靠锁 + MVCC，C（一致性）是目的**——由前三者加业务约束共同保证。

| 特性 | 实现机制 | 一句话 |
| --- | --- | --- |
| 原子性 Atomicity | undo log | 回滚就是逆向执行 undo（insert→delete、update→反向 update） |
| 一致性 Consistency | 约束 + AID + 业务逻辑 | 数据库只保证"合法状态转移"，转账少扣钱是业务的锅 |
| 隔离性 Isolation | 锁（写写）+ MVCC（读写） | 见第 4、5 章 |
| 持久性 Durability | redo log + WAL | 提交时日志落盘即可，数据页可以晚点刷 |

**追问：为什么持久性不靠"提交时把数据页刷盘"？**
数据页是随机 IO 且一次改一页只刷 16KB 中的一小部分，代价极高；redo 是顺序追加写，配合组提交摊薄 fsync——这就是 WAL（Write-Ahead Logging）的核心思想。

### 3.2 四个隔离级别与 RR vs RC

**结论**：SQL 标准四级别解决三类读异常；**InnoDB 默认 RR（可重复读）**，且靠 MVCC + next-key lock 在 RR 下**基本解决了幻读**；互联网生产环境常主动改为 **RC（读已提交）**。

| 级别 | 脏读 | 不可重复读 | 幻读 |
| --- | --- | --- | --- |
| READ UNCOMMITTED | 可能 | 可能 | 可能 |
| READ COMMITTED | 否 | 可能 | 可能 |
| REPEATABLE READ（InnoDB 默认） | 否 | 否 | 快照读靠 MVCC、当前读靠 next-key，基本解决 |
| SERIALIZABLE | 否 | 否 | 否（普通 SELECT 隐式加共享锁，读写互斥） |

RR vs RC 的三个实质差异：

1. **ReadView 生成时机**：RR 事务内第一次快照读生成、全程复用；RC 每条语句都重新生成（所以 RC 能看到别的事务已提交的修改）；
2. **间隙锁**：RR 有 gap/next-key lock，RC 基本只有记录锁（外键/唯一键检查除外）——RC 锁冲突更少、死锁概率更低；
3. **历史原因**：早期 statement 格式 binlog 在 RC 下主从回放顺序可能不一致，所以默认 RR；如今 binlog 默认 ROW（5.7.7 起），这个约束已不存在。

**边界**：RR 不是"绝对无幻读"——快照读与当前读混用的特殊场景仍可能看到"幻影行"（见 4.3）。Spring 的 `@Transactional(isolation=...)` 只是把级别透传给数据库，**隔离的实现者是数据库**，应用层事务失效场景见 [Spring 事务详解](../backend/java/spring/transaction.md)。

**追问方向**：各级别实现细节、长事务治理 → [事务 ACID 与隔离级别](transaction-and-isolation.md)。

### 3.3 长事务为什么是万恶之源

**结论**：长事务同时拖累**undo 膨胀、锁持有、MDL 阻塞、主从延迟、purge 滞后**五条链路，是生产事故的头号来源。

- undo 版本链无法 purge → history list length 飙升 → 快照读越来越慢、表空间膨胀；
- 持有的行锁/间隙锁不释放 → 阻塞与死锁概率上升；
- 持有 MDL 读锁 → DDL 拿不到写锁 → 后续所有查询排队（见 11.2）；
- 大事务 binlog 一次性传输回放 → 从库延迟尖刺。

治理：事务内只做 DB 写（RPC/MQ/文件 IO 移出）、大批量拆小批提交、监控 `information_schema.innodb_trx` 中超过阈值的事务并告警、设置 `MAX_EXECUTION_TIME` 与连接超时兜底。

---

## 4. MVCC

### 4.1 隐藏列与 undo 版本链

**结论**：MVCC 的物理基础是每行的**隐藏列 + undo 版本链**：`DB_TRX_ID`（最近修改事务 ID）、`DB_ROLL_PTR`（指向 undo 中上一个版本）、`DB_ROW_ID`（无主键时的隐藏主键）；每次修改把旧版本写入 undo，用 roll pointer 串成链。

- 读不加锁：沿版本链找到"对当前 ReadView 可见"的版本，**读写不冲突**，这是 InnoDB 高并发的关键；
- undo 分两类：insert undo（事务提交后即可释放，只服务回滚）与 update undo（还要服务 MVCC，等 purge 线程确认无事务需要后才清理）；
- **长事务会让版本链无法回收**——这是 3.3 的机制根源。

### 4.2 ReadView 的可见性判断

**结论**：ReadView 是"生成时刻的活跃事务快照"，四个字段：`m_ids`（活跃事务 ID 列表）、`min_trx_id`、`max_trx_id`（下一个将分配的事务 ID）、`creator_trx_id`；拿版本的 `trx_id` 与之比较决定可见性。

其中 min/max/creator 是教学名，源码真名为 `m_up_limit_id`/`m_low_limit_id`/`m_creator_trx_id`（`read0types.h`），字段映射与可见性判定见 [MVCC 与 ReadView](mvcc-and-readview.md)。

判断规则（一句话版）：**自己改的可见；生成前已提交的可见；生成时还活跃的不可见；生成后新开启的不可见**——不可见就沿版本链往前找。

- **RC：每条 SELECT 都重新生成 ReadView** → 能看到别人新提交的；
- **RR：第一次 SELECT 生成后复用** → 整个事务看到同一份快照，可重复读由此实现。

**追问：当前读为什么不走 MVCC？**
`SELECT ... FOR UPDATE / FOR SHARE`、`UPDATE`、`DELETE` 必须读**最新已提交版本**并加锁，否则"基于旧值扣库存"会丢更新——MVCC 只服务普通 SELECT（快照读）。

### 4.3 快照读、当前读与幻读边界

**结论**：**快照读**（普通 SELECT）靠 MVCC 避免幻读；**当前读**靠 next-key lock 锁住"记录 + 间隙"阻止别的事务插入，从而避免幻读；但两者混用时 RR 仍有经典反例。

经典反例（面试加分点）：事务 A 快照读没看到某行 → 事务 B 插入该行并提交 → A 执行 `UPDATE` 命中该行（当前读，且更新后该行 trx_id 变成 A 自己）→ A 再快照读，**这行变得可见了**——"幻影"出现。所以严谨说法是"RR **基本**解决幻读"，而不是"完全解决"。

**追问方向**：可见性判断逐字段推演、purge 机制、RC/RR 时序图 → [MVCC 与 ReadView](mvcc-and-readview.md)。

---

## 5. 锁

### 5.1 锁粒度全景

**结论**：MySQL 的锁分三层——**全局锁（FTWRL）、表级锁（表锁/MDL/意向锁/AUTO-INC 锁）、行级锁（记录锁/间隙锁/next-key/插入意向锁）**，行锁是 InnoDB 引擎层的实现，**锁的是索引记录**。

| 锁 | 层级 | 典型场景 |
| --- | --- | --- |
| FTWRL（`FLUSH TABLES WITH READ LOCK`） | 全局 | 全库逻辑备份（8.0 有 `LOCK INSTANCE FOR BACKUP` 替代，不阻塞 DML） |
| MDL（元数据锁） | 表 | DML 自动加读锁、DDL 加写锁，**不需要显式使用** |
| 意向锁 IS/IX | 表 | 行锁的"表级声明"，让表锁与行锁的冲突判断 O(1) |
| AUTO-INC 锁 | 表 | 自增值分配；8.0 默认 `innodb_autoinc_lock_mode=2`（交叉模式，配合 ROW binlog 安全且并发高） |
| 记录锁 Record Lock | 行 | 锁住单条索引记录 |
| 间隙锁 Gap Lock | 行 | 锁住索引记录之间的开区间，**只防插入、彼此兼容** |
| next-key lock | 行 | 记录 + 前开后闭间隙，RR 下当前读的默认加锁单位 |
| 插入意向锁 | 行 | INSERT 前的特殊间隙锁，与间隙锁冲突（死锁常客） |

**追问：为什么"锁的是索引"很重要？**
走不同索引加锁范围不同；**没走索引的 UPDATE 会锁住扫描到的所有记录**（甚至近似锁表）——这是"where 列没索引导致大面积阻塞"的机制解释。

### 5.2 next-key 加锁规则（RR 下当前读）

**结论**：RR 下当前读默认加 next-key lock，但有退化规则——**唯一索引等值命中退化为记录锁；等值未命中退化为间隙锁；非唯一索引等值命中要向右多锁一个间隙**。

速记版（完整"两原则两优化一 bug"推演见专题）：

| 场景 | 加锁结果 |
| --- | --- |
| 唯一索引，等值查询，记录存在 | 退化为记录锁 |
| 唯一索引，等值查询，记录不存在 | 退化为间隙锁 |
| 非唯一索引，等值查询，命中 | 命中记录 next-key + 向右遍历到第一个不满足值的间隙锁 |
| 范围查询 | 扫描到的区间都加 next-key（边界细节见专题） |
| RC 级别 | 基本只有记录锁，无间隙锁（外键/唯一键检查除外） |

**边界**：间隙锁**彼此兼容**（两个事务可以持有同一间隙的间隙锁），但它们都与"往该间隙插入"冲突——这是 RR 下"两个事务互相等对方间隙锁释放再插入"死锁的根源。

### 5.3 死锁：产生、排查与预防

**结论**：死锁 = 两个以上事务**循环等待**对方持有的锁；InnoDB 默认开启**主动检测**（wait-for graph，`innodb_deadlock_detect=ON`），发现后**回滚 undo 量较小的事务**，另一个继续。

- 排查：`SHOW ENGINE INNODB STATUS` 的 LATEST DETECTED DEADLOCK 段；8.0 用 `performance_schema.data_locks` / `data_lock_waits` 看实时锁等待；
- 等待超时兜底：`innodb_lock_wait_timeout`（默认 50s）——检测关闭时靠它；
- 预防四件套：**固定顺序访问资源、缩短事务、合适索引减少锁范围、业务允许时降级 RC**；
- 8.0.1 新增 `FOR UPDATE NOWAIT / SKIP LOCKED`：抢不到锁立即报错或跳过，适合任务队列抢占，避免排队堆积。

**追问方向**：加锁规则逐案例推演、死锁日志逐行解读 → [锁体系与死锁](locking-and-deadlock.md)。

---

## 6. 日志：redo / undo / binlog

### 6.1 三种日志的分工

**结论**：**redo log 保崩溃恢复（InnoDB 层、物理日志、循环写）；undo log 保回滚与 MVCC（InnoDB 层、逻辑日志）；binlog 保复制与归档恢复（Server 层、逻辑日志、追加写）**。

| 维度 | redo log | undo log | binlog |
| --- | --- | --- | --- |
| 所属层 | InnoDB | InnoDB | Server（所有引擎共用） |
| 内容 | 物理："某页某偏移改了什么" | 逻辑：反向操作 | 逻辑：语句（STATEMENT）或行变更（ROW） |
| 写法 | 循环写，空间固定，checkpoint 推进 | 随事务产生，purge 回收 | 追加写，写满切文件 |
| 用途 | crash-safe | 回滚 + MVCC 版本链 | 主从复制、PITR、审计 |

**追问：有了 binlog 为什么还要 redo？**
binlog 是逻辑日志，**没有"页是否完整落盘"的信息，无法做崩溃恢复**；redo 记录物理页变更，重启后能精确重放。反过来 redo 循环写会被覆盖，也做不了归档和复制——两者互补，缺一不可。

### 6.2 WAL 为什么快

**结论**：WAL 把"**随机写数据页**"换成"**顺序写日志**"，提交时只需日志落盘，脏页由后台线程择机批量刷盘，既保证持久性又摊薄 IO。

- 顺序写 + 组提交（多个事务的日志合并一次 fsync）→ 高并发下 fsync 次数大幅下降；
- 脏页刷盘时机：redo 空间不足推进 checkpoint、Buffer Pool 不足淘汰脏页、正常关闭、后台空闲；
- **代价**：redo 写满会触发"疯狂刷脏页"，表现为周期性性能抖动——8.0.30 起用 `innodb_redo_log_capacity` 动态调整总容量（替代旧的 `innodb_log_file_size × innodb_log_files_in_group`）。

### 6.3 两阶段提交与崩溃恢复

**结论**：为了让 **redo（引擎层）与 binlog（Server 层）两份日志逻辑一致**，提交被拆成"**redo prepare → 写 binlog → redo commit**"三步；崩溃恢复时以 **binlog 是否完整**为准绳决定提交还是回滚。

```text
崩溃恢复规则：
redo 有 commit 标记            → 直接提交
redo 只有 prepare：
  binlog 完整（有 XID/结束标记） → 提交（否则从库/备份会少这笔）
  binlog 不完整                 → 回滚（否则从库/备份会多这笔）
```

**追问：不用两阶段提交会怎样？**
先写 redo 后写 binlog：崩溃后主库恢复了这笔、binlog 没有 → 从库和备份**少数据**；先写 binlog 后写 redo：反过来**多数据**。两阶段提交用"binlog 完整与否"这个唯一仲裁点消除了两种不一致。这本质是**单机内的 2PC**，跨服务的分布式事务见 [分布式事务：从 2PC 到 Seata 与消息最终一致性](../distributed-systems/distributed-transactions.md)。

### 6.4 双 1 配置与刷盘策略

**结论**：**双 1 = `sync_binlog=1` + `innodb_flush_log_at_trx_commit=1`**，每次提交两份日志都 fsync，**任何宕机不丢已提交事务**；5.7.7 起这就是默认值。

| `innodb_flush_log_at_trx_commit` | 行为 | 宕机风险 |
| --- | --- | --- |
| 0 | 每秒后台刷 | 丢最多 1 秒（含 MySQL 进程崩溃） |
| 1（默认） | 每次提交 fsync | 不丢 |
| 2 | 每次提交写 OS page cache，每秒 fsync | MySQL 崩溃不丢，**主机掉电丢最多 1 秒** |

`sync_binlog`：0（交给 OS）/ 1（每次提交 fsync）/ N（每 N 次组提交 fsync，丢最多 N-1 个事务的 binlog）。

**边界**：双 1 的代价是 fsync 次数，靠**组提交**缓解；非核心业务（日志库、可重放数据）可放宽到 `2 + N` 换吞吐——但要明确说出"接受丢多少"。

### 6.5 doublewrite：半页写问题

**结论**：InnoDB 页 16KB 而 OS/磁盘原子写单位通常 4KB，掉电可能只写了一半（**partial page write**），redo 是物理日志、无法在"坏页"上重放——**doublewrite 先把页完整写一份到共享区，再写数据文件**，恢复时用副本修复坏页。

- 8.0.20 起 doublewrite 从系统表空间独立为专用 `#ib_*.dblwr` 文件，可配 `innodb_doublewrite_files/pages`；
- 8.0.30 新增 `DETECT_ONLY` 轻量模式（只检测不修复，适合存储层自身保证原子写的场景）；
- **边界**：doublewrite 带来约一倍页写放大，但它是顺序写，实测开销远小于"翻倍"直觉；支持原子写的存储（部分 NVMe/云盘）可评估关闭。

**追问方向**：组提交三阶段、binlog 格式与 event 结构、崩溃恢复全流程 → [日志系统：redo/undo/binlog](redo-undo-and-binlog.md)。

---

## 7. 内存与 Buffer Pool

### 7.1 Buffer Pool 与改进 LRU

**结论**：Buffer Pool 是 InnoDB 的**页缓存**（默认 128MB，生产建议专用机物理内存的 60~80%），读写都先走它；淘汰用**改进 LRU——按 5:3 分 young/old 区，新页先插 old 区头部，停留超过 `innodb_old_blocks_time`（默认 1000ms）再被访问才晋升 young**。

为什么不按标准 LRU：

- **全表扫描污染**：一次扫描会把大量"只用一次"的页顶到链表头部，挤掉真热点——改进 LRU 让它们在 old 区快速淘汰；
- **预读失效**：线性预读带来的页可能根本没被用到，同样不该直接进 young 区。

配套机制：free/flush/LRU 三链表管理、脏页按比例刷盘（`innodb_io_capacity` 告知磁盘能力，8.0 默认 `innodb_flush_neighbors=0`，SSD 时代不再连带刷邻页）。

### 7.2 change buffer：写缓冲

**结论**：对**非唯一二级索引**的写操作，若目标页不在 Buffer Pool，先把变更记到 change buffer（本身也持久化），**等后续读该页时再 merge**，省去一次随机读 IO。

- **唯一索引用不了**：判重必须把页读进来，缓冲没有意义——这是"唯一索引 vs 普通索引写性能差异"的标准答案；
- 适用：**写多读少**的表（如日志、账单流水）；写后立即读的场景反而多一次 merge 开销；
- 8.0 由 `innodb_change_buffering` 控制（默认 all），后台 merge 线程 + 读触发 merge；**8.4 起默认 none**（SSD 时代 merge 管理开销常大于收益），**9.5 又改回 all**，见 14.1。

### 7.3 AHI：自适应哈希索引

**结论**：InnoDB 监控到某些 B+ 树页被**频繁等值访问**时，自动在内存建哈希索引（Adaptive Hash Index），把 3 次页内查找降为 O(1)；**只对等值查询有效，范围查询用不上**。

- 完全自动、无法手动指定哪些页建；8.0 已做分区（`innodb_adaptive_hash_index_parts`）缓解锁竞争；**8.4 起默认 OFF**（争用与稳定性考量），可按负载动态开启；
- **边界**：大量等值 + 高并发写入的负载下 AHI 维护本身可能成为瓶颈，可关闭对比压测——"默认开"不等于"永远该开"。

### 7.4 内存参数与 OOM

**结论**：MySQL 内存 = **全局共享（Buffer Pool + redo buffer + 各类 cache）+ 每连接私有（sort/join/read/tmp buffer × 连接数）**，OOM 多半是"连接数 × 会话 buffer"失控或临时表过大。

- 8.0 提供 `innodb_dedicated_server=ON`：按机器内存自动推导 buffer pool 等参数，专用机省心之选；
- 会话级 `sort_buffer_size`、`join_buffer_size` 是**按需分配但可能一次分配满**，别全局调大；
- 内部临时表超 `tmp_table_size`/`max_heap_table_size` 落盘（8.0 默认 TempTable 引擎，支持 BLOB）；
- 排查：`performance_schema` 内存统计、`sys.memory_global_total`，先分清"全局涨"还是"会话涨"。

**追问方向**：LRU 源码、change buffer 持久化与 merge 时机、内存账本 → [Buffer Pool 与内存管理](buffer-pool-and-memory.md)。

---

## 8. SQL 优化

### 8.1 EXPLAIN 怎么看

**结论**：EXPLAIN 的核心是 **type（访问方式）、key/key_len（实际用的索引与前缀长度）、rows × filtered（预估扫描与过滤）、Extra（额外动作）**四组字段。

| 字段 | 速记 |
| --- | --- |
| type | 好→差：`system > const > eq_ref > ref > range > index > ALL`；OLTP 至少 range， ideally ref |
| key_len | 判断联合索引用了几列（如 utf8mb4 varchar(20) 可空 = 20×4+2+1） |
| rows / filtered | 预估扫描行数 × 过滤百分比，join 时看"驱动表行数 × 被驱动表每次扫描" |
| Extra | `Using index`=覆盖索引（好）；`Using index condition`=ICP；`Using filesort`/`Using temporary`=需要额外排序/临时表（警惕） |

**追问：EXPLAIN 的 rows 准吗？**
是**统计信息估算**，可能偏差很大；8.0.18 起用 **`EXPLAIN ANALYZE`** 真实执行并给出实际行数与耗时，是定位"估算失真导致选错索引"的利器。优化器成本模型与 trace 见专题。

### 8.2 count(*) 为什么慢、怎么写

**结论**：MyISAM 把行数存在元信息里（无 where 时 O(1)）；**InnoDB 因 MVCC 不同事务看到的行数不同，无法存全局计数**，`count(*)` 要实时扫描——优化器会选**最小的可用二级索引**来扫（比扫聚簇索引省 IO）。

- 性能粗排：`count(*) ≈ count(1) > count(主键) > count(普通列)`（官方明确 count(*) 与 count(1) 同等优化；count(列) 还要判 NULL）；
- 大表精确 count 的出路：**计数表/Redis 计数 + 对账**（接受最终一致）、或业务上改为"估算值"（`EXPLAIN` 的 rows、`information_schema` 统计）；
- `count(distinct col)` 更贵：要排序/哈希去重。

### 8.3 深分页为什么慢

**结论**：`LIMIT 1000000, 10` 要**扫描并丢弃前 100 万行**（二级索引还要回表 100 万次），offset 越大越慢。

两条标准解法：

```sql
-- ① 游标/书签法：记住上一页最后一条的 id，翻页变成范围查询（要求连续翻页）
SELECT * FROM t WHERE id > 1000000 ORDER BY id LIMIT 10;

-- ② 延迟关联：先用覆盖索引拿主键，再回表 10 次（支持跳页）
SELECT t.* FROM t
JOIN (SELECT id FROM t ORDER BY id LIMIT 1000000, 10) x USING (id);
```

**边界**：游标法不支持"跳到第 N 页"；产品上改成"下一页/流式加载"往往比技术优化更根本。

### 8.4 join 算法与优化

**结论**：join 的本质是"驱动表逐行去被驱动表找匹配"；**小结果集驱动大结果集、被驱动表 join 列有索引**是两条铁律。

| 算法 | 版本 | 机制 |
| --- | --- | --- |
| Index Nested-Loop（NLJ） | 一直有 | 被驱动表走索引，每行一次索引查找 |
| Block Nested-Loop（BNL） | 8.0.20 起被 hash join 取代 | 驱动表装 join buffer，被驱动表全表扫逐块比对 |
| **Hash Join** | 8.0.18 引入（等值、无索引场景），8.0.20 扩展到外连接 | 小表建内存哈希表，大表探测；超内存落盘分批 |

- 8.0 优化器一般自动选对；强制顺序用 `STRAIGHT_JOIN`（先确认真比优化器聪明）；
- join 列**类型/字符集不一致会隐式转换导致索引失效**——join 退化为 hash/BNL 的常见原因。

### 8.5 慢查询治理工作流

**结论**：标准闭环是"**开慢日志 → 聚合找 Top → EXPLAIN (ANALYZE) 定位 → 加索引/改 SQL → 验证回归**"，而不是凭感觉猜。

1. `slow_query_log=ON`、`long_query_time` 按业务定（如 0.5s），`log_queries_not_using_indexes` 谨慎开（量大）；
2. `pt-query-digest` 按总耗时/频次聚合，先治"总耗时 Top"而不是"单次最慢"；
3. EXPLAIN 看 type/Extra，必要时 EXPLAIN ANALYZE、optimizer_trace；
4. 手段优先级：**改 SQL/加索引 > 改表结构 > 调参数 > 加硬件**；
5. 上线后回归验证，防止"治好一条、拖垮另一条"（索引变更影响其他查询）。

**追问方向**：filesort 与排序优化、临时表、优化器成本模型 → [查询优化与执行计划](query-optimization-and-explain.md)。

---

## 9. 表设计与数据类型

### 9.1 主键策略：自增 vs UUID vs 雪花

**结论**：主键要**趋势递增、尽量短**——自增 ID 是单机最优；分布式用雪花 ID 等趋势递增方案；**随机 UUID 是最差选择**。

| 方案 | 优点 | 代价 |
| --- | --- | --- |
| 自增 | 顺序追加、页利用率高、最窄（8B bigint） | 分库分表冲突、暴露业务量、高并发 AUTO-INC 竞争（8.0 mode=2 已缓解） |
| UUID（随机） | 全局唯一、本地生成 | **随机插入 → 页分裂 + 缓存命中率差**；36 字符宽主键让所有二级索引膨胀 |
| 雪花 ID | 趋势递增、含时间戳、bigint | 时钟回拨要处理；workerId 分配要治理 |

机制根源：聚簇索引按主键物理有序，随机主键让每次插入落在随机页；且**每个二级索引都携带主键值**（见 2.2），宽主键是全局税。分布式 ID 的完整取舍见 [分布式 ID：Snowflake、号段与 UUID 的取舍](../distributed-systems/distributed-id-generation.md)。

### 9.2 高频类型对比

**结论**：类型选择的原则是"**够用就好、定长优先、避免隐式转换**"。

| 对比 | 结论 |
| --- | --- |
| char vs varchar | char 定长（尾部空格填充，取出时截断），适合定长值（MD5、状态码）；varchar 变长 + 1~2 字节长度前缀（255 字节是分界）；**varchar 不是越长越好**——内存临时表/排序按声明长度分配 |
| datetime vs timestamp | datetime 5 字节 + 小数秒（5.6.4 起），范围 1000~9999，**存字面值不随时区变**；timestamp 4 字节 + 小数秒，范围 1970~2038，**存 UTC、读写按会话时区转换**——跨时区业务选 timestamp 或统一 UTC 的 datetime |
| decimal vs float/double | 金额一律 **decimal**（精确十进制）；float/double 二进制浮点有精度误差 |
| int vs bigint | 够用就 int；`int(11)` 的显示宽度 8.0.17 起废弃，**不影响存储范围** |
| utf8 vs utf8mb4 | MySQL 的 `utf8` 是阉割版 utf8mb3（最多 3 字节，存不了 emoji）；**8.0 默认 utf8mb4**（排序规则 utf8mb4_0900_ai_ci），新项目一律 utf8mb4 |
| NULL | 能 NOT NULL 就 NOT NULL：NULL 使统计/比较/索引处理复杂化，`count(列)` 不计 NULL |

### 9.3 范式、宽表与 JSON

**结论**：OLTP 以**第三范式为基线**减少冗余与更新异常，再按查询模式**有控制地反范式**（冗余字段、宽表）换读性能——冗余的代价是双写一致性要自己兜。

- 大字段（text/blob）拆到扩展表：主表行变窄 → 单页更多行 → 缓存与扫描都受益；行格式 DYNAMIC（8.0 默认）下超长列整体进溢出页；
- 8.0 的 **JSON 类型**是二进制存储、支持部分更新与函数索引（生成列 + 索引），适合稀疏属性，但别把核心查询条件埋进 JSON；
- 历史坑：旧版本索引前缀 767 字节限制 → utf8mb4 下 varchar(191) 的由来；8.0 默认 DYNAMIC + 3072 字节前缀，**191 已无必要**。

**追问方向**：行格式、溢出页、范式与反范式案例 → [表设计与数据类型](schema-design-and-data-types.md)、[InnoDB 存储结构](innodb-storage-structure.md)。

---

## 10. 复制与高可用

### 10.1 主从复制原理

**结论**：复制靠**三个线程**——主库 **binlog dump 线程**推送日志，从库 **IO 线程**写入 relay log，从库 **SQL 线程（applier）**回放；默认**异步**，主库提交不等从库确认。

```text
主库 commit → binlog 落盘 → 返回客户端
                └→ dump 线程推送 → 从库 IO 线程 → relay log → SQL 线程回放
```

- binlog 三种格式：STATEMENT（记语句，省空间但 rand()/uuid()/sysdate() 等可能主从不一致；now() 是安全的，binlog 会记录时间戳）、**ROW（记行变更，5.7.7 起默认，一致性好）**、MIXED；
- 异步复制的代价：**主库宕机可能丢未同步的 binlog**；读写分离要承担延迟（见 10.4）；
- 8.4 起 `CHANGE MASTER TO / SHOW SLAVE STATUS` 等旧语法**直接报错**，必须用 `CHANGE REPLICATION SOURCE TO / SHOW REPLICA STATUS`。

### 10.2 主从延迟：成因与治理

**结论**：延迟的本质是"**主库并发写、从库回放能力不足**"；治理主线是**并行复制 + 拆大事务 + 保证表有主键**。

| 成因 | 治理 |
| --- | --- |
| 从库单线程回放（5.6 前） | 并行复制：5.7 LOGICAL_CLOCK（同组提交可并行）；8.0 WRITESET（无冲突即可并行，粒度更细）；**8.0.27 起默认 4 个 worker + LOGICAL_CLOCK + 保序提交**；8.4 固定 WRITESET |
| 大事务 | 拆小批提交（主库执行多久，从库至少回放多久） |
| 大表 DDL | Online DDL / gh-ost（见第 11 章） |
| 无主键表（ROW 格式） | 从库每行变更退化为全表扫描找行——**必须建主键** |
| 从库机器差/负载高 | 从库配置不低于主库；备份/报表分流到专用从库 |

观测：`SHOW REPLICA STATUS` 的 `Seconds_Behind_Source` 只是粗估（基于时间戳比较，多线程下还会失真），精确口径用 **GTID 差集**或心跳表（pt-heartbeat）。

### 10.3 半同步与 MGR

**结论**：**半同步**在异步与全同步之间折中——主库提交前等**至少一个从库确认收到 binlog**（不是回放完）；**MGR（Group Replication）**基于 Paxos 变体协议做组内多数派认证，提供自动选主与更强一致。

- 半同步两种时机：**AFTER_SYNC（5.7 起默认，"无损复制"）**——binlog 落盘后、引擎提交前等 ACK，主库崩溃不会丢已确认事务；AFTER_COMMIT——引擎提交后等 ACK，有" phantom read"窗口；
- **边界**：半同步超时（默认 10s）自动**退化为异步**——它不是强一致承诺，网络抖动时一致性悄悄降级，必须监控退化次数；
- MGR：单主模式默认，事务提交前组内**认证（certification）**冲突检测，多数派同意才提交；8.4 起 `group_replication_consistency` 默认 `BEFORE_ON_PRIMARY_FAILOVER`（新主上任先消化积压，避免读到旧数据）；
- MGR 代价：写路径多一轮网络、大事务/高冲突负载不友好、节点数建议 3~9。

### 10.4 GTID 与读写分离一致性

**结论**：**GTID（5.6+）给每个事务全局唯一 ID**（server_uuid:序号），从库用 `SOURCE_AUTO_POSITION=1` 自动找断点，**故障转移不再需要人肉对 binlog 位点**；读写分离的"写后读"一致性要额外设计。

写后读（read-your-writes）三档方案：

1. **强制走主库**：关键业务（下单后立即查）直接读主，最简单最可靠；
2. **会话级 GTID 等待**：从库执行 `WAIT_FOR_EXECUTED_GTID_SET(gtid, timeout)` 等到该事务回放完再读；
3. **业务容忍 + 兜底**：非关键读接受短暂陈旧，配合缓存 TTL。

**追问方向**：复制线程细节、MGR 认证与流控、故障转移编排（Orchestrator/MHA/Router） → [复制与高可用](replication-and-high-availability.md)。

---

## 11. DDL 与在线变更

### 11.1 delete / truncate / drop

**结论**：**delete 是 DML**（逐行删、记 undo/binlog、可回滚、空间不回收只标记复用）；**truncate 是 DDL**（drop + recreate，秒级清空、重置自增、不可回滚）；**drop 连表结构一起删**。

| 维度 | delete | truncate | drop |
| --- | --- | --- | --- |
| 类型 | DML | DDL | DDL |
| 速度 | 慢（逐行 + 日志） | 快 | 快 |
| 可回滚 | 可（事务内） | 不可 | 不可 |
| 空间 | 不释放（空洞可复用） | 释放 | 释放 |
| 自增 | 不重置 | 重置 | — |
| where | 支持 | 不支持 | 不支持 |

**追问：大表删 90% 数据为什么删完空间没变小、查询没变快？**
delete 只标记删除，页还在；要回收空间需重建表（`OPTIMIZE TABLE` / `ALTER TABLE ... ENGINE=InnoDB`，8.0 支持 Online）。更优做法往往是"**建新表导留存数据 + rename 切换**"。

### 11.2 MDL：DDL 被阻塞的元凶

**结论**：DML 自动加 **MDL 读锁**、DDL 要 **MDL 写锁**，读写互斥；**一个长事务/慢查询持有读锁 → DDL 排队等写锁 → 之后所有该表的 DML 也排队**（写锁请求优先），表现为"一条 DDL 卡死整张表"。

- 排查：`performance_schema.metadata_locks`、`sys.schema_table_lock_waits`，找到持锁的长事务 kill 之；
- 预防：DDL 前检查 `innodb_trx` 长事务；给 DDL 会话设小 `lock_wait_timeout`（拿不到锁快速失败而不是堵死队列）；低峰执行。

### 11.3 Online DDL 与 Instant DDL

**结论**：8.0 的 DDL 三档算法——**INSTANT（只改元数据，毫秒级）> INPLACE（引擎内重建/就地改，多数允许并发 DML）> COPY（临时表全量拷贝，阻塞写）**；执行期间并发 DML 记入 **row_log**，最后阶段短暂加锁应用。

Instant 的版本演进（面试要能报出版本号）：

| 版本 | 能力 |
| --- | --- |
| 8.0.12 | `ADD COLUMN` instant（**只能加在最后**） |
| 8.0.28 | `RENAME COLUMN` instant |
| 8.0.29 | `DROP COLUMN` instant、加列**任意位置**；引入 row version，**上限 64 次（9.1+ 提高为 255）**（`INNODB_TABLES.TOTAL_ROW_VERSIONS` 可查），超限回退 INPLACE |

**两个工程坑**：① 8.0.29 因 instant DDL 数据损坏 bug 被官方**撤回**，要求直升 8.0.30——"新特性首发版本慎上生产"的活案例；② instant 改列不重建数据，频繁 instant 变更会累积 row version，`OPTIMIZE TABLE` 重建可清零。

### 11.4 gh-ost vs pt-osc

**结论**：大表变更的第三方方案都是"**建影子表 → 分批拷贝存量 → 追增量 → 原子 rename 切换**"；区别在增量捕获方式：**pt-osc 用触发器，gh-ost 用 binlog**。

| 维度 | pt-osc | gh-ost |
| --- | --- | --- |
| 增量捕获 | 原表建触发器（写放大、与业务触发器冲突） | 订阅 binlog（**无触发器**，对主库侵入小） |
| 限流 | 按拷贝负载 | 可按**从库延迟**动态 throttle，随时暂停 |
| 切换 | rename 瞬间有短暂锁 | 原子 cut-over，可重试 |
| 适用 | 通用、成熟 | 大表、高并发、有完善 binlog 生态 |

共同边界：都要**双倍磁盘空间**、都怕外键与无主键表、切换瞬间仍有毫秒级抖动——"在线"不等于"零影响"。

**追问方向**：row_log 应用细节、各 DDL 操作的算法支持矩阵 → [DDL 与在线变更](ddl-and-online-schema-change.md)。

---

## 12. 分库分表与分布式演进

### 12.1 什么时候才分库分表

**结论**：分库分表是**最后手段**——先穷尽单机优化（索引/SQL、缓存、读写分离、归档冷热分离、升配），单表仍到数千万行级且持续增长、或单库连接/容量/写入到瓶颈，再分。

- **垂直拆分**：按业务拆库（订单库/用户库）、按列拆表（大字段独立）——解决"业务耦合与资源争抢"；
- **水平拆分**：同构表按行散到多库多表——解决"单表容量与单机写入"；
- 分的代价清单：**跨片查询、分布式事务、全局 ID、扩容迁移、join/聚合受限**——每一项都是长期运维税。

### 12.2 分片键与跨片问题

**结论**：分片键决定一切——选"**绝大多数查询都携带、分布均匀、业务上稳定**"的列（如 user_id、order_id），让请求尽量单片闭环。

| 问题 | 常规解法 |
| --- | --- |
| 非分片键查询（如按商家查订单） | **基因法**（把 user_id 后几位编进 order_id）/ 映射表 / 异构索引表（binlog 同步到 ES 或另一套按商家分片的表） |
| 跨片分页/排序 | 各片取 offset+N 归并（深分页代价放大）→ 业务上禁跳页、改游标 |
| 跨片事务 | 优先**业务规避**（同用户数据同片）；实在要跨片用柔性事务（Seata AT/消息最终一致），见 [分布式事务](../distributed-systems/distributed-transactions.md) |
| 全局唯一 ID | 雪花/号段，见 9.1 |
| 扩容 | **成倍扩容（2N）**让迁移量减半；或一致性哈希 + 虚拟节点；双写 + 校验 + 切读 + 停旧写 |

### 12.3 中间件 vs 分布式数据库

**结论**：两条路线——**中间件分片（ShardingSphere-JDBC/Proxy、MyCat）**在应用/代理层做路由，数据库仍是单机 MySQL；**分布式数据库（TiDB、OceanBase）**把分片、副本、事务做进内核，对应用近似"一个无限大的 MySQL"。

| 维度 | 中间件分片 | TiDB / OceanBase |
| --- | --- | --- |
| 分片/扩容 | 应用感知，扩容要迁移方案 | 自动（Region/Tablet 调度），弹性扩缩 |
| 跨片事务 | 柔性事务，业务兜底 | 内核级分布式事务（Percolator/2PC 优化） |
| 一致性副本 | 自己搭主从 | Raft（TiDB）/ Paxos（OceanBase）多数派 |
| 运维 | 组件多、规则自维护 | 集群组件多但自治程度高 |
| 成本/门槛 | 低起步、高长期运维 | 资源门槛高（TiDB 建议 3 节点起）、生态与调优经验要求高 |
| 适合 | 分片模式清晰、团队有 MySQL 积累 | 数据量大且查询模式多变、想要 HTAP/弹性 |

一句话立场：**分片模式简单清晰选中间件，查询模式复杂多变、不想背扩容运维选分布式数据库**；没有"哪个更先进"，只有"复杂度放在哪一层"。

**追问方向**：分片算法、扩容双写细节、TiDB 架构 → [分库分表与分布式演进](sharding-and-distributed.md)。

---

## 13. 性能排查与备份恢复

### 13.1 排查方法论与工具链

**结论**：先按 **USE（Utilization/Saturation/Errors）扫资源、RED（Rate/Errors/Duration）扫请求**定界，再分"**CPU / IO / 锁 / 连接**"四个方向下钻，不要一上来就猜 SQL。

| 方向 | 典型信号 | 工具 |
| --- | --- | --- |
| CPU 高 | 大量扫描/排序、坏执行计划 | 慢日志 + pt-query-digest、EXPLAIN ANALYZE、`performance_schema.events_statements_summary_by_digest` |
| IO 高 | buffer pool 命中率低、刷脏页风暴 | `sys.innodb_buffer_stats_by_table`、iostat、`innodb_io_capacity` 核对 |
| 锁等待 | 大量事务卡同一行/同一表 | `information_schema.innodb_trx`、`performance_schema.data_locks/data_lock_waits`、`SHOW ENGINE INNODB STATUS` |
| 连接打满 | Threads_connected 逼近上限、Too many connections | 连接来源审计、慢查询堆积、连接池配置 |
| MDL 阻塞 | 某表所有请求排队 | `sys.schema_table_lock_waits` |

**追问：偶发毛刺怎么抓？**
慢日志阈值调低 + 定时采样 `processlist`/`innodb_trx`，配合监控对齐时间点（发布、定时任务、备份窗口）——毛刺多半有周期性外因。

### 13.2 备份方案与 PITR

**结论**：**逻辑备份 mysqldump（`--single-transaction` 拿一致性快照，不锁 InnoDB 表）适合中小库；物理备份 xtrabackup（拷数据文件 + 追 redo）适合大库**；恢复到任意时刻 = **全量备份 + binlog 重放（PITR）**。

- mysqldump 关键参数：`--single-transaction`（RR 一致性快照）、`--source-data`（8.0.26 前叫 `--master-data`，记录备份时刻 binlog 位点，PITR 的起点）；
- xtrabackup：备份期间持续拷贝 redo，恢复前 `--prepare` 应用 redo 达到一致状态；版本要与 MySQL 大版本匹配；
- **误删表恢复流程**：① 立即停写/评估影响 → ② 找最近全量备份恢复到临时实例 → ③ `mysqlbinlog` 从备份位点重放到**误删语句之前**（`--stop-position`/`--stop-datetime`，跳过那条 DROP）→ ④ 校验后回迁/切换；
- 备份策略四要素：**全量 + 增量/binlog、异地存放、定期恢复演练、明确 RPO/RTO**——没演练过的备份等于没有备份。

**追问方向**：七大实战案例、锁与长事务定位全流程 → [性能排查实战](performance-troubleshooting.md)；备份恢复细节 → [备份与恢复](backup-and-recovery.md)。

---

## 14. 版本演进与生态选型（加分项）

### 14.1 版本时间线（8.0 → 8.4 → 9.x → 日历版本）

**结论**：MySQL 从 8.0 起进入"**LTS + Innovation 双轨**"：LTS 只修 bug 不加特性，Innovation 每季度带新特性与移除；**2026 年起 Innovation 改用日历版本号（YY.M）**。

| 版本 | 时间 | 关键变化 |
| --- | --- | --- |
| 5.7 | 2015-10 | 双 1 与 ROW binlog 成默认、半同步 AFTER_SYNC、JSON 类型、GTID 成熟 |
| **8.0** | 2018-04 GA | **事务性数据字典 + 原子 DDL**、窗口函数/CTE、utf8mb4 默认、caching_sha2_password、降序/不可见/函数索引、Instant ADD COLUMN（8.0.12）、hash join（8.0.18）、EXPLAIN ANALYZE（8.0.18）、NOWAIT/SKIP LOCKED（8.0.1）、角色、CHECK 约束（8.0.16）、直方图 |
| 8.0.27 / 8.0.30 | 2021-10 / 2022-07 | 并行复制默认开（4 worker + 保序）；`innodb_redo_log_capacity` 动态调整、doublewrite DETECT_ONLY |
| **8.4 LTS** | 2024-04 | **mysql_native_password 默认禁用**、MASTER/SLAVE 旧语法移除、`binlog_transaction_dependency_tracking` 移除（固定 WRITESET）、`default_authentication_plugin` 移除（用 authentication_policy）、MGR 一致性默认 BEFORE_ON_PRIMARY_FAILOVER；**InnoDB 默认值调整：AHI 默认 OFF、change_buffering 默认 none、io_capacity 默认 10000**（9.5 又把 change_buffering 改回 all） |
| 9.0 Innovation | 2024-07 | **VECTOR 类型**（默认 2048 维、上限 16383，尚不能建向量索引）、mysql_native_password **彻底移除**、JavaScript 存储程序（Enterprise） |
| 9.1 ~ 9.6 | 2024-10 ~ 2026-01 | 每季度 innovation：新特性 + 废弃移除，生产不建议追 |
| **9.7 LTS** | 2026-04 | 新 LTS 线：**Hypergraph 优化器与 profile-guided 优化进入社区版**、JSON Duality Views、复制可观测性增强；Enterprise 动态数据脱敏 |
| 26.7 / 26.10 | 2026-07 / 2026-10 | Innovation 改日历版本（YY.M.P）；26.7 抗量子 TLS 密钥交换等；下一个 LTS 规划为 28.4 |
| 8.0 EOL | **2026-04（8.0.46）** | 8.0 进入 Oracle Sustaining Support，官方建议升级 8.4 LTS 或 9.7 LTS |

**面试价值**：能说清"8.4 升级要先迁移 mysql_native_password 账号、改复制脚本语法"，以及"8.0 已 EOL、新项目基线应选 8.4/9.7 LTS"，就已经超过大多数候选人。

### 14.2 MySQL vs PostgreSQL

**结论**：两者都是顶级开源关系库，差异在**设计哲学与生态位**——MySQL 胜在**简单、复制生态成熟、互联网运维积累厚**；PG 胜在**类型/扩展能力、SQL 标准完备、复杂查询优化器**。

| 维度 | MySQL（InnoDB） | PostgreSQL |
| --- | --- | --- |
| MVCC 实现 | undo 版本链 + purge | 元组多版本存堆内 + VACUUM（有表膨胀问题） |
| DDL | 8.0 原子 DDL，但**不能进事务回滚** | **事务性 DDL**，可回滚 |
| 类型/扩展 | JSON、GIS 基础能力 | JSONB、数组、范围、GIS（PostGIS）、自定义类型/扩展生态 |
| 复制生态 | binlog 生态极成熟（Canal/Debezium/gh-ost） | 逻辑复制起步晚但发展快 |
| 许可 | GPL（Oracle 主导，有商业版） | PostgreSQL 许可（更宽松，无单一厂商控制） |
| 典型场景 | 互联网 OLTP、分库分表生态 | 复杂查询/GIS/分析混合、去 O 场景 |

一句话立场：**团队有 MySQL 积累、业务是标准 OLTP，继续 MySQL；复杂类型/查询/合规诉求强，PG 值得认真评估**——别用"谁性能高"这种脱离负载的口径。

### 14.3 生态全景：分支、云与 HTAP

**结论**：MySQL 生态分四圈——**社区分支（MariaDB/Percona）、云托管（RDS/Aurora/PolarDB）、分析加速（HeatWave）、分布式 NewSQL（TiDB/OceanBase）**。

- **MariaDB**：社区分支，已大幅分叉（引擎/语法不完全兼容），不是"MySQL 的免费版升级"；**Percona Server**：增强版（线程池、审计等），兼容性最好；
- **云原生**：Aurora/PolarDB 走"**计算存储分离 + 共享存储 + 物理复制**"路线，秒级加只读节点、存储按量弹性；RDS 是托管单机/主从，省心但弹性有限；
- **HeatWave**：MySQL 云服务内置的内存分析加速器（自动加载列存、并行执行），叠加 GenAI/向量能力——9.0 的 VECTOR 类型是其配套入口；
- **选型判断**：OLTP 主库选 LTS（8.4/9.7）；分析负载重考虑 HeatWave/ClickHouse 分流而不是在主库硬扛；分布式诉求见 12.3。

**追问方向**：各版本特性清单与升级路径、云架构对比 → [版本演进与生态选型](ecosystem-and-new-features.md)。

---

## 15. 快问快答 40 题

| # | 问题 | 一句话答案 |
| --- | --- | --- |
| 1 | MySQL 默认引擎 | InnoDB（5.5 起） |
| 2 | 一条 SELECT 经过哪些组件 | 连接器→解析器→预处理器→优化器→执行器→引擎 |
| 3 | 查询缓存为什么没了 | 表级失效 + 全局锁竞争，8.0 移除 |
| 4 | binlog 和 redo 的区别 | Server 层逻辑日志归档复制 vs 引擎层物理日志崩溃恢复 |
| 5 | 为什么用 B+ 树 | 非叶只存键树矮（3 层千万行）、叶子链表支持范围 |
| 6 | 聚簇索引是什么 | 叶子节点存整行，表即索引 |
| 7 | 回表是什么 | 二级索引拿主键再查聚簇索引 |
| 8 | 覆盖索引是什么 | 查询列都在索引里，免回表（Using index） |
| 9 | 最左前缀是什么 | 联合索引从最左列连续匹配，范围列终止后续列定位（仍可 ICP 过滤） |
| 10 | 字符串列传数字为什么索引失效 | 隐式 CAST 加在索引列上，破坏有序性 |
| 11 | 为什么别用 UUID 做主键 | 随机插入页分裂 + 宽主键让所有二级索引膨胀 |
| 12 | 一页多大 | 默认 16KB |
| 13 | "2000 万行"怎么来的 | 16KB 页 + bigint 主键估算 3 层树约 2000 万行，是估算不是硬限制 |
| 14 | ACID 各靠什么 | A=undo、D=redo、I=锁+MVCC、C=目的 |
| 15 | InnoDB 默认隔离级别 | RR（可重复读） |
| 16 | RR 和 RC 的核心区别 | ReadView 生成时机（首次 vs 每语句）+ 有无间隙锁 |
| 17 | MVCC 靠什么实现 | 隐藏列（trx_id/roll_ptr）+ undo 版本链 + ReadView |
| 18 | 快照读 vs 当前读 | 普通 SELECT 走 MVCC；FOR UPDATE/UPDATE/DELETE 读最新版加锁 |
| 19 | RR 完全解决幻读了吗 | 基本解决；快照读+当前读混用仍有反例 |
| 20 | next-key lock 是什么 | 记录锁 + 前开后闭间隙锁，RR 当前读默认单位 |
| 21 | 间隙锁之间冲突吗 | 不冲突，都只防插入 |
| 22 | 死锁怎么处理 | InnoDB 主动检测，回滚 undo 量小的事务 |
| 23 | WAL 是什么 | 先顺序写日志再异步刷数据页 |
| 24 | 两阶段提交流程 | redo prepare → 写 binlog → redo commit |
| 25 | 崩溃恢复以谁为准 | binlog 完整则提交，不完整则回滚 |
| 26 | 双 1 是什么 | sync_binlog=1 + innodb_flush_log_at_trx_commit=1 |
| 27 | doublewrite 解决什么 | 16KB 页的半页写（partial page write） |
| 28 | Buffer Pool 为什么用改进 LRU | 防全表扫描污染与预读失效（young/old + 1000ms） |
| 29 | change buffer 为什么唯一索引用不了 | 判重必须读页，缓冲无意义 |
| 30 | AHI 适合什么查询 | 热点页的等值查询，范围用不上 |
| 31 | count(*) 为什么慢 | MVCC 行数不唯一需实时扫，选最小二级索引 |
| 32 | 深分页怎么优化 | 游标法（id > last）或延迟关联 |
| 33 | hash join 哪个版本 | 8.0.18 引入，8.0.20 覆盖外连接并取代 BNL |
| 34 | 主从复制三个线程 | 主库 dump、从库 IO（写 relay log）、从库 SQL（回放） |
| 35 | 半同步默认哪种 | AFTER_SYNC（5.7 起，无损），超时退化异步 |
| 36 | GTID 解决什么 | 全局事务 ID，自动定位断点，简化故障转移 |
| 37 | DDL 卡死全表为什么 | 长事务持 MDL 读锁，DDL 写锁排队，后续 DML 全堵 |
| 38 | Instant DDL 哪两个关键版本 | 8.0.12 加列（末尾）、8.0.29 删列/任意位置（64 次 row version 上限，9.1+ 为 255） |
| 39 | gh-ost 和 pt-osc 区别 | binlog 追增量 vs 触发器追增量 |
| 40 | 8.0 还在维护吗 | 2026-04 已 EOL（8.0.46），新项目选 8.4/9.7 LTS |

---

## 16. 面试答题模板与反问

### 16.1 范例一："说说 MVCC 的实现"（四段式）

> **结论**：MVCC 让读写不互相阻塞——读走版本链找可见版本，写加锁改最新版本，是 InnoDB 高并发的基础。
> **机制**：每行有隐藏列 trx_id 和 roll_ptr，修改把旧版本写进 undo 串成链；事务快照读时生成 ReadView（活跃事务列表 + 高低水位），按"自己改的/之前提交的可见，活跃的和之后的不可见"沿链找版本；RC 每语句重建 ReadView，RR 首次生成后复用。
> **边界**：MVCC 只服务快照读，当前读仍要加锁；RR 下快照读与当前读混用仍可能出现幻影行；长事务让 undo 无法 purge，版本链越拖越长。
> **实践**：我们线上把隔离级别定为 RC 减少间隙锁死锁，同时监控 innodb_trx 超 60s 的事务自动告警，避免长事务拖垮 purge。

### 16.2 范例二："线上突然大量慢查询，你怎么排查"（四段式）

> **结论**：先定界再下钻——按资源（CPU/IO/锁/连接）分类，用数据说话而不是猜。
> **机制**：看监控确认是 CPU 型（扫描/排序）还是等待型（锁/MDL）；CPU 型走慢日志 + pt-query-digest 找 Top SQL，EXPLAIN ANALYZE 看真实执行；等待型查 innodb_trx、data_lock_waits、metadata_locks 找持锁源头。
> **边界**：慢日志只记执行时间，排队和网络不在内；EXPLAIN 的 rows 是估算，可能失真；偶发毛刺要对齐发布/定时任务/备份窗口。
> **实践**：曾遇到一条 DDL 被长事务 MDL 阻塞导致整表排队，kill 长事务后恢复；之后约定 DDL 前检查长事务、会话设小 lock_wait_timeout 快速失败。

### 16.3 范例三："该不该分库分表"（四段式）

> **结论**：分库分表是最后手段，先穷尽单机优化；分的不是表，是长期运维复杂度。
> **机制**：单表瓶颈本质是 B+ 树层高与缓存命中率、单机写入与连接上限；索引/SQL 优化、缓存、读写分离、冷热归档能解决大部分问题；真要分，分片键选"查询必带、分布均匀"的列，跨片查询用异构索引，跨片事务用柔性方案。
> **边界**：分片后 join/聚合/分页受限、扩容要迁移、全局 ID 要治理；中间件路线把复杂度放应用层，TiDB 路线放内核层，没有免费午餐。
> **实践**：我们订单表 8000 万行时先做了冷热分离 + 覆盖索引优化，P99 达标后推迟了分片；后来按 user_id 分 16 库，用基因法让 order_id 自带分片信息，避免了映射表。

### 16.4 不会答时怎么办

不要编。可以说：

- "这块我没在生产实践过，我的理解是……（讲机制），如果是我会先在测试环境用 X 验证。"
- 把问题拉回熟悉的相邻领域："这个和我们排查主从延迟的思路类似，本质都是回放能力跟不上写入……"

面试官更怕"张口就来"，不怕"知道边界"。

### 16.5 可以反问的问题

- 你们的 MySQL 版本基线是什么？8.0 EOL 后的升级计划怎么排？
- 隔离级别用 RR 还是 RC？为什么这么选？
- 大表 DDL 走原生 Online 还是 gh-ost？有没有踩过 MDL 的坑？

这些问题能让面试官感觉你真的运维过 MySQL，而不是只写过 CRUD。

---

## 17. 参考资料

- MySQL 8.0 官方手册：<https://dev.mysql.com/doc/refman/8.0/en/>（InnoDB 引擎、优化、复制各章）
- MySQL 8.4 官方手册：<https://dev.mysql.com/doc/refman/8.4/en/>（8.4 新增/移除清单见 1.4/1.5 节）
- Online DDL 操作矩阵：<https://dev.mysql.com/doc/refman/8.0/en/innodb-online-ddl-operations.html>
- InnoDB MVCC：<https://dev.mysql.com/doc/refman/8.0/en/innodb-multi-versioning.html>
- InnoDB 锁模型：<https://dev.mysql.com/doc/refman/8.0/en/innodb-locking.html>
- 复制：<https://dev.mysql.com/doc/refman/8.0/en/replication.html>；Group Replication：<https://dev.mysql.com/doc/refman/8.0/en/group-replication.html>
- EXPLAIN：<https://dev.mysql.com/doc/refman/8.0/en/explain.html>
- 8.4.0 Release Notes（native password 禁用、复制语法移除）：<https://dev.mysql.com/doc/relnotes/mysql/8.4/en/news-8-4-0.html>
- 9.0.0 Release Notes（VECTOR 类型、native password 移除）：<https://dev.mysql.com/doc/relnotes/mysql/9.0/en/news-9-0-0.html>
- 9.7 Release Notes（LTS 时间线）：<https://dev.mysql.com/doc/relnotes/mysql/9.7/en/>
- Instant ADD/DROP Column 官方博客（64 row versions）：<https://dev.mysql.com/blog-archive/mysql-8-0-instant-add-and-drop-columns/>
- 日历版本模型官方博客：<https://blogs.oracle.com/mysql/a-more-predictable-mysql-release-model-calendar-versions-lts-and-innovation>
- MySQL EOL 公告（8.0 于 2026-04 EOL）：<https://www.mysql.com/support/eol-notice.html>
- 《MySQL 技术内幕：InnoDB 存储引擎》姜承尧 —— 引擎机制最佳中文入门
- 《高性能 MySQL》（第 4 版）—— 优化、复制与云时代运维
- 极客时间《MySQL 实战 45 讲》林晓斌 —— 日志、锁、加锁规则的经典推演

> 口径说明：本文"2000 万行"为特定行宽假设下的估算（推导见 [InnoDB 存储结构](innodb-storage-structure.md)）；9.x 各 innovation 小版本的特性细节以官方 release notes 为准，本文只登记经核实的 LTS 级变化；云厂商架构（Aurora/PolarDB 等）为公开资料口径，未逐一核对各家最新实现。

---

## 附：一页速记

**架构层**
1. 连接层 / Server 层（binlog 在这）/ 引擎层（redo、索引在这）；查询缓存 8.0 已移除。
2. SELECT：解析→优化→执行器逐行调引擎；UPDATE 多了 undo→redo prepare→binlog→redo commit。

**索引层**
3. B+ 树：非叶只存键（3 层千万行）、叶子链表支持范围；聚簇存整行，二级存主键值。
4. 回表靠覆盖索引消灭；最左前缀 + 范围终止定位（后续列仍可 ICP 过滤）；函数/隐式转换（字符串列传数字）破坏有序性。
5. 主键要窄且趋势递增：UUID 随机插入页分裂，宽主键是所有二级索引的税。

**事务层**
6. A=undo、D=redo、I=锁+MVCC、C=目的；默认 RR，生产常改 RC（少间隙锁、少死锁）。
7. MVCC：隐藏列 + undo 版本链 + ReadView；RC 每语句重建、RR 首次复用；只服务快照读。
8. RR 幻读：快照读靠 MVCC、当前读靠 next-key；混用仍有反例，答"基本解决"。

**锁与日志层**
9. 行锁锁的是索引；唯一索引等值命中退化记录锁，未命中退化间隙锁；间隙锁彼此兼容但防插入。
10. 死锁：wait-for graph 检测，回滚 undo 小的；预防靠固定顺序 + 短事务 + 好索引。
11. redo 物理循环写保崩溃、binlog 逻辑追加写保复制；两阶段提交以 binlog 完整性为仲裁。
12. 双 1 不丢数据；组提交摊薄 fsync；doublewrite 治半页写；redo 写满会刷脏页风暴。

**内存与优化层**
13. 改进 LRU：old 区 3/8 + 1000ms 防扫描污染；change buffer 只帮非唯一二级索引；AHI 只帮等值。
14. EXPLAIN 看 type/key_len/rows×filtered/Extra；估算失真用 EXPLAIN ANALYZE（8.0.18）。
15. count(*) 扫最小二级索引；深分页用游标/延迟关联；join 小驱动大、被驱动表 join 列要有索引。

**高可用与运维层**
16. 三线程异步复制；延迟治理 = 并行复制（8.0.27 默认开）+ 拆大事务 + 表必须有主键。
17. 半同步 AFTER_SYNC 超时退化异步；MGR 多数派认证；GTID 让故障转移免对位点。
18. DDL 三档：Instant（8.0.12/8.0.29，64 次上限，9.1+ 为 255）> Inplace > Copy；MDL 长事务是 DDL 卡死元凶。
19. 误删恢复 = 全量备份 + binlog 重放到误删前；没演练过的备份等于没有。
20. 8.0 已 EOL（2026-04）；基线选 8.4/9.7 LTS；分库分表是最后手段，先穷尽单机优化。

**一句话**
> MySQL 的所有面试题，最终都指向同一个判断：**你知不知道自己正在用"B+ 树 + MVCC + WAL"换取并发与持久性，并且清楚这个交换在长事务、坏索引、异步复制和半页写面前哪里会失效、代价由谁承担。**

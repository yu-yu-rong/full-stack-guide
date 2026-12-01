# 查询优化与执行计划：EXPLAIN、优化器与 SQL 调优

> 一句话概括：MySQL 优化器是一个「基于统计信息 + 代价模型」的估算机器——它用逻辑变换把 SQL 化简，再用成本比较选出访问路径与连接顺序；
> EXPLAIN 展示的是它的**估算**而非真实执行，`EXPLAIN ANALYZE` 才给真实行数与耗时。调优的本质，是让优化器的估算更接近现实，或者干脆不给它选错的机会。

预计阅读时间：大约 95 分钟

所属主题：[MySQL 常见面试题总结](summary.md)

本文以 MySQL 8.0（InnoDB）为基线，源码锚点采用「源码文件#函数名」格式（如 `sql_optimizer.cc#JOIN::optimize`），均对照 `mysql/mysql-server` 仓库 8.0 分支核验；8.4 LTS / 9.x 的差异在相关小节单独注明。官方文档以 dev.mysql.com 的 8.0 Reference Manual 为准（核验时使用其 Oracle 镜像，见文末参考资料）。

---

## 0. 阅读路线

| 读者 | 建议阅读 | 关注点 |
| --- | --- | --- |
| 初级 / 刚接触 MySQL | 第 2 章（字段速查 + 示例）、第 6 章、第 7 章、第 10 章 | 会看 EXPLAIN，能答 count 区别与深分页 |
| 中级 / 日常开发 | 全部，重点 1.4、2.5、3.1~3.3、4.2、5.2、9.2 | 统计信息、JOIN 算法、filesort 与临时表的触发条件、优化清单 |
| 高级 / 准备面试 | 1.2~1.5、2.6、3.4、4.4、5.1、8.1、第 10 章 | 优化器流程与源码锚点、代价模型、semi-join 策略、追问的期望答案 |
| 选型 / 做性能治理 | 1.3、1.4、5.2、6.3、7.3、9.1、9.3 | 代价参数与统计信息的工程取舍、count/分页方案选型、慢查询工作流 |

目录：

1. 优化器工作流程：从 SQL 到执行计划
2. EXPLAIN 逐字段精读
3. JOIN 算法：INLJ、BNL 与 Hash Join
4. ORDER BY 与 filesort
5. GROUP BY / DISTINCT 与临时表
6. COUNT 家族：语义、MVCC 与优化
7. LIMIT 深分页：三种写法对比
8. 子查询与集合运算
9. 慢查询定位与优化工作流
10. 高频追问集
11. 参考资料
12. 附：一页速记

贯穿全文的示例表（后文 EXPLAIN 均基于此，输出中的 `rows`/`cost` 为示意性估算，实际随统计信息变化）：

```sql
CREATE TABLE users (
  id   BIGINT UNSIGNED NOT NULL AUTO_INCREMENT,
  name VARCHAR(64) NOT NULL,
  city VARCHAR(64) NOT NULL,
  PRIMARY KEY (id),
  KEY idx_city (city)
) ENGINE=InnoDB;

CREATE TABLE orders (
  id         BIGINT UNSIGNED NOT NULL AUTO_INCREMENT,
  user_id    BIGINT UNSIGNED NOT NULL,
  status     TINYINT NOT NULL DEFAULT 0,
  amount     DECIMAL(10,2) NOT NULL,
  remark     VARCHAR(200) DEFAULT NULL,
  created_at DATETIME NOT NULL,
  PRIMARY KEY (id),
  KEY idx_user_created (user_id, created_at),
  KEY idx_status (status)
) ENGINE=InnoDB;
```

---

## 1. 优化器工作流程：从 SQL 到执行计划

### 1.1 结论与全景

**结论**：一条 SELECT 在真正读数据之前，要经过「解析 → 逻辑优化（改写）→ 物理优化（选路）→ 生成迭代器树」。**逻辑优化横跨两个阶段**：① 子查询展开 / semi-join 扁平化在 prepare（resolve）阶段（`sql_resolver.cc#Query_block::flatten_subqueries`）；② 条件化简、等值/常量传播、外连接简化（outer→inner）、分区裁剪在 `JOIN::optimize` 内部（`sql_optimizer.cc`，调用 `optimize_cond`、`substitute_gc`、`prune_table_partitions` 等）。逻辑优化关心**等价性**（改写后语义不变），物理优化关心**成本**（哪个计划估算代价最小）。入口是 `sql_optimizer.cc#JOIN::optimize`（8.0 分支约 L337），它先做逻辑化简，再调用规划器选路，最后由 `sql_executor.cc#JOIN::create_access_paths`（约 L3010）把计划翻译成可执行的迭代器树。

```mermaid
flowchart TD
    A["SQL 文本"] --> B["解析器<br/>语法/语义检查，生成查询块"]
    B --> C["逻辑优化①：prepare（resolve）阶段<br/>sql_resolver.cc#Query_block::flatten_subqueries<br/>子查询展开 / semi-join 扁平化"]
    C --> D["sql_optimizer.cc#JOIN::optimize"]
    D --> C2["逻辑优化②：JOIN::optimize 内部<br/>optimize_cond：条件化简 / 等值与常量传播<br/>外连接简化（outer→inner）<br/>分区裁剪 prune_table_partitions"]
    C2 --> D1["物理优化：访问路径选择<br/>sql_planner.cc#Optimize_table_order::best_access_path<br/>全表扫描 vs 各索引 range/ref/const"]
    C2 --> D2["物理优化：连接顺序搜索<br/>sql_planner.cc#Optimize_table_order::greedy_search<br/>贪心 + 剪枝（optimizer_prune_level）"]
    C2 --> D3["物理优化：semi-join 策略选择<br/>sql_planner.cc#Optimize_table_order::advance_sj_state"]
    D1 --> E["代价模型<br/>opt_costmodel.cc#Cost_model_table::page_read_cost<br/>统计信息：基数 / index dive / 直方图"]
    D2 --> E
    D3 --> E
    E --> F["生成迭代器树<br/>sql_executor.cc#JOIN::create_access_paths"]
    F --> G["执行器逐迭代器拉取行<br/>（EXPLAIN ANALYZE 观测的就是这一层）"]
```

**边界**：优化器不做「全局最优」保证。连接顺序搜索是贪心加启发式剪枝（`optimizer_prune_level=1` 默认开启，按部分计划行数剪枝），表数量多时搜索空间被主动裁剪；`optimizer_search_depth` 控制贪心向前看的深度。所以「优化器选错计划」不是 bug 而是设计取舍——搜索本身也有成本。

### 1.2 逻辑优化：先把 SQL 化简

**结论**：逻辑优化横跨两个阶段（与 1.5 的 trace 阶段表一一对应）：① 子查询展开 / semi-join 扁平化在 prepare（resolve）阶段（`sql_resolver.cc#Query_block::flatten_subqueries`），痕迹在 trace 的 `join_preparation`；② 条件化简、等值/常量传播、外连接简化（outer→inner）、分区裁剪在 `JOIN::optimize` 内部（`sql_optimizer.cc`，调用 `optimize_cond`、`substitute_gc`、`prune_table_partitions` 等），痕迹在 `join_optimization` 的 `condition_processing` 等步骤。

| 变换 | 所在阶段 | 做什么 | 源码/trace 证据 |
| --- | --- | --- | --- |
| 子查询展开 | prepare（resolve） | 把符合条件的 `IN` 子查询提升为 semi-join，让子查询表参与外层连接顺序搜索 | `sql_resolver.cc#Query_block::flatten_subqueries`（约 L3816）、`#Query_block::resolve_subquery`（约 L1383）；trace `join_preparation`；详见第 8 章 |
| 等价变换 / 常量传播 | JOIN::optimize | `a=b AND b=3` 推出 `a=3`；把常量折叠进条件 | `optimize_cond`（`JOIN::optimize` 内约 L473 处调用）；trace `condition_processing` 下的 `equality_propagation`、`constant_propagation` |
| 外连接简化（outer→inner） | JOIN::optimize | `LEFT JOIN` 的 WHERE 里出现对内表的 null-rejecting 条件（如 `t2.x=5`）时，外连接退化为内连接，连接顺序获得自由 | `JOIN::optimize` 内的条件化简（`optimize_cond` / simplify_joins）；trace `table_dependencies` 步骤的 `row_may_be_null` |
| 条件化简 / 生成列替换 | JOIN::optimize | 恒真/恒假条件移除、`OR` 展开、生成列替换 | trace `trivial_condition_removal`；`substitute_gc`（约 L600 处调用） |
| 分区裁剪 | JOIN::optimize | 按条件确定需要读取的分区 | `JOIN::prune_table_partitions`（约 L501 处调用）；EXPLAIN 的 `partitions` 列 |

**机制要点**：外连接简化是「WHERE 条件把 NULL 补行过滤掉了，LEFT JOIN 就等价于 INNER JOIN」。反过来，如果把对内表的过滤条件写在 `ON` 里而不是 `WHERE` 里，外连接语义保留，优化器不能消除——这是「条件放 ON 还是 WHERE」影响计划的根本原因。

**追问：为什么子查询展开要放在逻辑优化而不是执行期？**
期望答案：展开后子查询表进入外层连接顺序搜索空间，优化器可以统一用代价模型决定它做驱动表还是被驱动表、用哪种 semi-join 策略；若留到执行期逐行求值（相关子查询的 `DEPENDENT SUBQUERY`），就失去了全局选路的机会，外层每行都要触发一次子查询。

### 1.3 物理优化：访问路径、连接顺序与代价模型

**结论**：物理优化回答三个问题——每张表怎么读（访问路径）、表按什么顺序连接（join order）、每个候选计划值多少钱（cost）。

**① 访问路径**：`best_access_path` 对每张表枚举候选：全表扫描、每个可用索引上的 `const`/`eq_ref`/`ref`/`range`（range 由范围优化器构建区间树），逐一估算行数与成本，取最小。trace 中 `considered_access_paths` 会列出每个候选的 `access_type`、`index`、`rows`、`cost`、`chosen`，被拒绝的还带 `cause`。

**② 连接顺序**：`greedy_search` 从「剩余表集合」里每次挑一张当前代价最小的表加入计划前缀，配合剪枝避免枚举全部排列。semi-join 的策略（FirstMatch/LooseScan/物化等）由 `advance_sj_state` 在搜索过程中同步评估。

**③ 代价模型**：成本 = IO 成本 + CPU 成本，常量可在 `mysql.server_cost` / `mysql.engine_cost` 两张表里覆盖，改完执行 `FLUSH OPTIMIZER_COSTS` 生效（仅对新会话生效，不复制到从库）。8.0 默认常量（`opt_costconstants.cc` 核验）：

| 常量 | 默认值 | 含义 |
| --- | --- | --- |
| `io_block_read_cost` | 1.0 | 从磁盘读一个索引/数据页 |
| `memory_block_read_cost` | 0.25 | 从 buffer pool 读一个页 |
| `row_evaluate_cost` | 0.1 | 对一行求值 WHERE 条件 |
| `key_compare_cost` | 0.05 | 比较一次记录键（排序相关） |
| `memory_temptable_create_cost` / `memory_temptable_row_cost` | 1.0 / 0.1 | 内存内部临时表的建表/每行 |
| `disk_temptable_create_cost` / `disk_temptable_row_cost` | 20.0 / 0.5 | 磁盘内部临时表的建表/每行 |

一个直观的算账：全表扫描 10000 行、200 页 ≈ `200×1.0 + 10000×0.1 = 1200`；走索引读 100 行、10 页 ≈ `10×1.0 + 100×0.1 = 20`。这就是 trace 里 `table_scan.cost` 与索引路径 cost 的量级来源。

**版本差异（源码核验）**：5.7 的 `row_evaluate_cost` 默认 0.2、`memory_block_read_cost` 默认 1.0；8.0 分别降为 0.1 与 0.25——即 8.0 相对更「看得起」内存读、更「看不起」逐行求值，同一条 SQL 在 5.7 与 8.0 可能选出不同计划。

**边界/代价**：
- `io_block_read_cost` 与 `memory_block_read_cost` 不相等，意味着**同一条查询在冷启动（数据未进 buffer pool）与热身后可能选不同计划**——这是官方文档明确提示的现象。
- 代价常量是全局经验值，不感知你的具体硬件；官方建议的调整方式是「加倍或减半后实测」，最可能见效的是两个 block read 常量。
- 成本估算依赖行数估算，行数估算依赖统计信息——误差会沿「统计 → 行数 → 成本 → 计划」链条放大（见 1.4）。

**实践**：怀疑计划选错时，先 `EXPLAIN FORMAT=JSON` 看 `cost_info`（`read_cost`/`eval_cost`/`prefix_cost`），再开 optimizer_trace 看 `considered_execution_plans` 里各候选的 `cost_for_plan`，确认是「估算行数错了」还是「成本常量不合适」，再决定 ANALYZE TABLE、直方图还是 FORCE INDEX（见 9.3）。

### 1.4 统计信息：优化器的「眼睛」

**结论**：InnoDB 的行数/基数估算来自三层机制——持久化索引统计（采样）、index dive（实时下探）、直方图（按需生成的列分布）。三者精度与成本递增/递减关系不同，优化器按场景选用。

**① 持久化索引统计**（`innodb-persistent-stats` 官方页核验）：

| 参数 | 默认 | 作用 |
| --- | --- | --- |
| `innodb_stats_persistent` | ON | 统计持久化到 `mysql.innodb_table_stats` / `mysql.innodb_index_stats`，重启不丢 |
| `innodb_stats_persistent_sample_pages` | 20 | 每个索引采样页数（random dive），越大越准但 ANALYZE 越慢 |
| `innodb_stats_auto_recalc` | ON | 表变更超过 10% 行时后台自动重算 |
| `innodb_stats_transient_sample_pages` | 8（非持久化时） | 临时统计采样页数 |

机制：InnoDB 对每个索引树做若干次「随机下探」（random dive）估算基数，所以**重复 ANALYZE TABLE 可能得到不同数字**。自动重算是异步后台任务，DML 触发后可能延迟几秒才生效；加索引/加删列则无论开关如何都会立即计算统计。自动重算不写 binlog（不复制到从库），手动 `ANALYZE TABLE` 默认复制。

**② index dive**（`range-optimization` 官方页核验）：对 `col IN (v1,...,vN)` 这类等值区间，优化器在索引上对每个区间两端各做一次 dive，直接数出区间内行数——比统计信息准，但值列表很大时优化器自身开销高。切换阈值是 `eq_range_index_dive_limit`（默认 **200**，`sys_vars.cc` 核验）：等值区间数 **≥ 该值**时改用索引统计估算；设为 0 则永远 dive。这解释了一个真实现象：**IN 列表从 199 个值加到 200 个值，计划可能突变**（估算来源换了）。8.0 还允许单表 + 单索引 FORCE INDEX + 无子查询/DISTINCT/GROUP BY/ORDER BY 的查询跳过 dive（trace 显示 `index_dives_for_range_access: skipped_due_to_force_index`）。

**③ 直方图（8.0 引入）**：`ANALYZE TABLE t UPDATE HISTOGRAM ON col WITH N BUCKETS`，N 范围 1~1024、默认 100。5.7 源码（`sql_admin.cc`）中无 histogram 相关实现，8.0 才有。

- 类型：**singleton**（不同值数 ≤ 桶数，一桶一值，桶内记累计频率）与 **equi-height**（不同值数 > 桶数，一桶一个值域，记上下界、累计频率、域内不同值数）。
- 用途：主要服务**无索引列**的选择率估算，让 `filtered` 不再是拍脑袋的 10%/33.33%。官方例子：直方图显示 57% 行满足 `col1 < 24`，EXPLAIN 的 `filtered` 就显示 57.00。
- 优先级：**范围优化器的估算优先于直方图**；有索引且能 dive 时直方图基本用不上。
- 维护：按需生成/更新，DML 不维护它（与索引相反），所以会越来越旧；存在数据字典 `column_statistics`，通过 `INFORMATION_SCHEMA.COLUMN_STATISTICS` 查看；`sampling-rate` 字段表示采样比例（1 为全量）。8.0.19 起 InnoDB 提供页级采样实现，避免全表扫描；`histogram_generation_max_mem_size` 控制生成内存。
- 限制：不支持加密表、临时表、JSON/几何类型；**单列唯一索引覆盖的列不能建直方图**（没必要）；改列/删列的 DDL 会清掉对应直方图。
- 开关：`optimizer_switch` 的 `condition_fanout_filter=off` 可关闭基于条件的扇出过滤（含直方图效果）。

**追问：统计信息过期会导致什么？怎么发现？**
期望答案：行数/基数估算失真 → 成本比较失真 → 选错索引或连接顺序（典型：把大表当驱动表、放弃索引走全表扫描）。发现手段：EXPLAIN 的 `rows` 与真实行数（`EXPLAIN ANALYZE` 或 `SELECT COUNT(*)` 抽样）差距大；trace 里 `rows_estimation` 的数字离谱；`mysql.innodb_table_stats.last_update` 很久以前。处理：`ANALYZE TABLE`（同步重算，注意它加读锁，8.0.24 修复了此前的 flush 锁等待问题），无索引列补直方图。

### 1.5 optimizer_trace：看见优化器的决策过程

**结论**：EXPLAIN 只给「最终选择」，optimizer_trace 给「所有候选 + 为什么选它」。用法（官方 Typical Usage 页核验）：

```sql
SET optimizer_trace = "enabled=on";
SELECT o.id FROM orders o WHERE o.user_id = 42 AND o.status = 1;
SELECT TRACE FROM INFORMATION_SCHEMA.OPTIMIZER_TRACE\G
SET optimizer_trace = "enabled=off";
```

控制变量（`sys_vars.cc` 核验默认值）：`optimizer_trace_limit=1`、`optimizer_trace_offset=-1`（负数从最近的 trace 倒数）、`optimizer_trace_max_mem_size=1048576`（1MB，超出部分截断，`MISSING_BYTES_BEYOND_MAX_MEM_SIZE` 列记录丢了多少字节）。只能看本会话的 trace。

trace 的三个阶段与关键步骤（官方 tracing-example 页核验的 JSON 键名）：

| 阶段 | 关键步骤 | 看什么 |
| --- | --- | --- |
| `join_preparation` | `expanded_query` | 子查询展开 / semi-join 扁平化后的 SQL（逻辑优化①，见 1.2） |
| `join_optimization` | `condition_processing` | 常量传播/等价变换过程 |
| | `rows_estimation` → `range_analysis` | 每表的全表扫描成本、`potential_range_indexes`、各索引区间估算、`skip_scan_range` |
| | `considered_execution_plans` | **核心**：每个候选连接顺序的 `plan_prefix`、`best_access_path`、`condition_filtering_pct`、`rows_for_plan`、`cost_for_plan`，胜出者 `chosen: true` |
| | `attaching_conditions_to_tables` | 条件下推到哪张表 |
| | `refine_plan` | 最终每表访问方式 |
| `join_execution` | `filesort_information` / `filesort_priority_queue_optimization` / `filesort_summary` | 排序算法、`sort_mode`、`peak_memory_used`、`num_initial_chunks_spilled_to_disk`（见第 4 章） |

一段典型的 `considered_execution_plans` 片段（键名核验，数值示意）：

```json
{
  "plan_prefix": [],
  "table": "`orders` `o`",
  "best_access_path": {
    "considered_access_paths": [
      { "access_type": "ref", "index": "idx_user_created",
        "rows": 120, "cost": 41.0, "chosen": true },
      { "access_type": "scan", "rows": 100000, "cost": 20263, "chosen": false }
    ]
  },
  "condition_filtering_pct": 10,
  "rows_for_plan": 12,
  "cost_for_plan": 45.2,
  "rest_of_plan": [ { "table": "`users` `u`", "...": "..." } ]
}
```

**边界**：trace 格式不承诺跨版本稳定（官方明说内容可能随版本变化）；1MB 默认上限对多表 JOIN 很容易截断，排查时临时调大 `optimizer_trace_max_mem_size`；trace 本身有开销，只在排查会话开启。

**追问：EXPLAIN 和 optimizer_trace 怎么分工？**
期望答案：EXPLAIN 看结果（用了哪个索引、估算行数、Extra），trace 看过程（候选有哪些、各自成本、为什么落选）。计划「看起来不对」时，先用 EXPLAIN ANALYZE 确认估算与实际的偏差，再用 trace 定位偏差来自行数估算还是成本常量。

---

## 2. EXPLAIN 逐字段精读

### 2.1 四种形态：TRADITIONAL / JSON / TREE / ANALYZE

**结论**：`EXPLAIN` 默认输出表格（TRADITIONAL）；`FORMAT=JSON` 给结构化成本；`FORMAT=TREE`（**8.0.16** 引入）按迭代器树展示、是唯一能直接看出 hash join 的格式；`EXPLAIN ANALYZE`（**8.0.18** 引入）**真实执行语句**并输出每个迭代器的实际行数与耗时，永远使用 TREE 格式。

| 形态 | 版本 | 是否执行 | 独有信息 |
| --- | --- | --- | --- |
| `EXPLAIN`（TRADITIONAL） | 所有 | 否 | 12 列经典字段 |
| `EXPLAIN FORMAT=JSON` | 5.6+ | 否 | `cost_info`、`attached_condition`、`used_columns` |
| `EXPLAIN FORMAT=TREE` | 8.0.16 | 否 | 迭代器树、hash join 标注 |
| `EXPLAIN ANALYZE` | 8.0.18 | **是** | `actual time=首行..末行`（毫秒）、实际 rows、loops |

`EXPLAIN ANALYZE` 每个迭代器报告：估算成本（部分迭代器不计成本）、估算行数、返回首行时间、该迭代器总耗时（含子迭代器、不含父迭代器，多 loop 时给平均值）、实际行数、循环次数。8.0.20 起可被 `KILL QUERY`/Ctrl-C 终止；8.0.21 起允许显式写 `FORMAT=TREE`（其他格式仍报错）。

**边界/代价**：
- **EXPLAIN 是估算**：`rows` 对 InnoDB 是估计值（官方原话 "may not always be exact"），`filtered` 是百分比估计；只有 ANALYZE 给真实数字。
- **EXPLAIN ANALYZE 会真实执行**：对慢查询它本身就慢；对 `UPDATE/DELETE`（支持多表）它会真的改数据——务必在事务里回滚或用 SELECT 等价改写。它不能与 `FOR CONNECTION` 同用。
- 8.0.32 引入 `explain_format` 系统变量决定默认格式；8.0.33 起 TREE/ANALYZE 的数字按有效位数/工程计数法格式化。
- **8.4 差异**：支持 `EXPLAIN FORMAT=JSON INTO @var` 把 JSON 存进用户变量；`explain_json_format_version=2` 提供基于访问路径的新 JSON 格式（默认仍为 1）；新增 `FOR SCHEMA/FOR DATABASE`。`EXPLAIN ANALYZE` 仍仅支持 TREE。9.x 为创新 release，本文未核验到与本章机制相关的重大变化，以官方 release notes 为准。

### 2.2 字段速查表（TRADITIONAL 12 列）

| 字段 | 含义 | 实战看点 |
| --- | --- | --- |
| `id` | 查询块编号；相同 id 从上往下执行，不同 id 大的先执行（子查询） | 判断执行顺序与子查询层级 |
| `select_type` | SIMPLE / PRIMARY / SUBQUERY / DEPENDENT SUBQUERY / DERIVED / MATERIALIZED / UNION / UNION RESULT / UNCACHEABLE SUBQUERY 等 | `DEPENDENT SUBQUERY` = 相关子查询，外层每组不同值重算一次；`UNCACHEABLE` 每行重算，危险信号 |
| `table` | 表名/别名；`<subqueryN>`、`<derivedN>`、`<unionM,N>` 表示物化临时表 | 出现尖括号表名说明发生了物化 |
| `partitions` | 命中的分区 | 分区裁剪是否生效 |
| `type` | 访问类型，见 2.3 全序表 | **最重要的字段之一** |
| `possible_keys` | 候选索引 | 为 NULL 说明无索引可用（或条件不可索引化） |
| `key` | 实际选用的索引 | 可能不在 possible_keys 里（覆盖索引场景） |
| `key_len` | 实际使用的索引前缀字节数 | 判断复合索引用了几列；可 NULL 列比 NOT NULL 多 1 字节 |
| `ref` | 与索引比较的列/常量；`func` 表示经过了函数/运算 | `func` 时用 `SHOW WARNINGS` 看具体表达式，警惕隐式转换 |
| `rows` | 估算要检查的行数（InnoDB 为估计值） | 与真实行数对比判断统计是否过期 |
| `filtered` | 估算经表条件过滤后剩余行的百分比 | `rows × filtered` ≈ 传给下一张表的行数；多表 JOIN 时决定驱动表实际扇出 |
| `Extra` | 附加信息，见 2.4 | `Using filesort`/`Using temporary` 是重点排查对象 |

`key_len` 速算（utf8mb4 下）：`BIGINT NOT NULL`=8；`BIGINT NULL`=9；`VARCHAR(64) NOT NULL`=64×4+2=258（变长字段另加 2 字节长度头）；`DATETIME NOT NULL`=5。复合索引 `idx_user_created(user_id, created_at)` 全用上时 key_len=8+5=13；只用 `user_id` 时=8——**这是判断「复合索引用到第几列」的最快方法**。

### 2.3 type 全序表（从优到劣）

官方顺序（explain-output 页核验）：

```
system > const > eq_ref > ref > fulltext > ref_or_null > index_merge
> unique_subquery > index_subquery > range > index > ALL
```

| type | 含义 | 典型场景 |
| --- | --- | --- |
| `system` | 表只有一行（const 的特例） | 系统表 |
| `const` | 主键/唯一索引全列等值常量，最多一行，优化开始时就读取 | `WHERE id = 1` |
| `eq_ref` | 前表每行组合在本表恰好读一行；主键/UNIQUE NOT NULL 全列使用 | JOIN 被驱动表走主键 |
| `ref` | 前表每行组合在本表读所有匹配行；非唯一索引或最左前缀 | `WHERE user_id = 42` 走普通索引 |
| `fulltext` | 全文索引 | MATCH AGAINST |
| `ref_or_null` | ref + 额外搜 NULL | `WHERE k = 5 OR k IS NULL` |
| `index_merge` | 多个索引合并（intersection/union/sort-union） | OR 两侧各有索引 |
| `unique_subquery` / `index_subquery` | IN 子查询被替换为唯一/非唯一索引查找函数 | 子查询优化 |
| `range` | 单索引区间扫描 | `IN`、`BETWEEN`、`>`、`LIKE 'abc%'` |
| `index` | 全索引扫描（覆盖时只读索引树，否则按索引序回表读全表） | `COUNT(*)`、覆盖索引全扫 |
| `ALL` | 全表扫描 | 无可用索引；驱动表之外的 ALL 通常很糟 |

**边界**：type 只是「访问方式」的等级，不是性能的充分条件——`range` 扫 50 万行可能比 `ALL` 扫 1 万行更慢；`index` 覆盖扫描可能比 `range`+大量回表更快。**type 要结合 rows、key_len、Extra 一起看**。

### 2.4 Extra 速查表

| Extra | 含义（官方口径） | 好坏判断 |
| --- | --- | --- |
| `Using index` | 覆盖索引：只读索引树即可取列，不回表 | 好 |
| `Using where` | 存储引擎取行后还要用 WHERE 过滤 | 中性；配合 ALL 说明过滤发生在扫描之后 |
| `Using index condition` | ICP：把可用索引列判断的条件下推到引擎层，先测索引元组再决定是否回表 | 好（减少回表） |
| `Using filesort` | 需要额外排序 pass（不一定落盘！内存排序也叫 filesort） | 需排查，见第 4 章 |
| `Using temporary` | 需要内部临时表（常见于 GROUP BY 与 ORDER BY 列不同） | 需排查，见第 5 章 |
| `Using join buffer (hash join)` | 使用 hash join（8.0.18+） | 无索引等值连接下的正常选择 |
| `Using join buffer (Block Nested Loop)` | BNL（**8.0.20 起不再出现**） | 旧版本信号 |
| `Using join buffer (Batched Key Access)` | BKA：批量键访问 + MRR | 视场景 |
| `Using MRR` | 多范围读：回表前按主键排序，随机 IO 变顺序 | 好 |
| `Using index for group-by` | 松散索引扫描解决 GROUP BY/DISTINCT | 很好，见 5.1 |
| `Using index for skip scan` | 跳跃扫描（8.0.13+） | 好 |
| `FirstMatch(tbl)` / `LooseScan(m..n)` / `Start temporary`+`End temporary` | semi-join 三策略的标记 | 见 8.1 |
| `Using where; Using index` | 覆盖索引 + 索引内过滤 | 好 |

官方提醒：想让查询尽可能快，重点盯 `Using filesort` 与 `Using temporary`（JSON 里对应 `using_filesort`/`using_temporary_table` 为 true）。

### 2.5 完整示例：一条 JOIN 的 EXPLAIN 解读

```sql
EXPLAIN
SELECT o.id, o.amount
FROM orders o
JOIN users u ON o.user_id = u.id
WHERE u.city = '杭州'
  AND o.status = 1
  AND o.created_at >= '2026-01-01'
ORDER BY o.created_at DESC
LIMIT 10;
```

示意输出（估算值随统计变化）：

```text
+----+-------------+-------+------+------------------+------------------+---------+-----------------+------+----------+------------------------------------+
| id | select_type | table | type | possible_keys    | key              | key_len | ref             | rows | filtered | Extra                              |
+----+-------------+-------+------+------------------+------------------+---------+-----------------+------+----------+------------------------------------+
|  1 | SIMPLE      | u     | ref  | PRIMARY,idx_city | idx_city         | 258     | const           |  800 |   100.00 | Using index; Using filesort        |
|  1 | SIMPLE      | o     | ref  | idx_user_created | idx_user_created | 8       | u.id            |  120 |    10.00 | Using index condition; Using where |
+----+-------------+-------+------+------------------+------------------+---------+-----------------+------+----------+------------------------------------+
```

逐字段读：

1. **执行顺序**：两行 id 相同，从上往下——先 `u` 后 `o`，`u` 是驱动表。
2. **u 行**：`type=ref` 走 `idx_city`，`key_len=258`（VARCHAR(64) utf8mb4 NOT NULL：64×4+2），`ref=const` 说明与常量 '杭州' 比较；`rows=800` 是杭州用户的估算数；`Extra=Using index` 因为查询只需要 `u.id`，而二级索引叶子自带主键——覆盖索引，不回表。
3. **o 行**：`type=ref` 走 `idx_user_created`，`key_len=8` 说明**只用了第一列 user_id**（created_at 的范围条件没有参与索引定位，见下）；`ref=u.id` 表示用驱动表每行的 id 来探测；`rows=120` 是每用户订单估算，`filtered=10.00` 表示 status/created_at 条件预计再过滤掉 90%——传给排序的总行数 ≈ 800×120×10% = 9600。
4. **为什么 created_at 没进 key_len**：`user_id` 是等值、`created_at` 是范围，按复合索引规则范围列本可用上；但此处 `status=1` 不在索引里，优化器把 status 与 created_at 都作为 attached condition 处理（ICP 能下推索引内的 created_at 部分，status 只能回表后过滤）。若把索引改成 `(user_id, status, created_at)`，三列都能参与，key_len 会变为 8+1+5=14。
5. **排序**：ORDER BY 的是 o.created_at，但驱动表是 u，排序列不全来自第一张非 const 表，无法借索引有序性——连接完成后需要 filesort。EXPLAIN 把 `Using filesort` 标记在连接的**第一张表行**（u 行）上，与下方 TREE 的 Sort 节点对应；配合 LIMIT 10，排序可用优先队列维护 Top-10（见 4.4）。这正是「多表 JOIN 的 ORDER BY 列必须全部来自驱动表才可能免排序」的规则。

同一查询的 TREE 形态（8.0.16+，示意）：

```text
-> Limit: 10 row(s)
    -> Sort: o.created_at DESC, limit input to 10 row(s) per chunk
        -> Nested loop inner join
            -> Index lookup on u using idx_city (city='杭州')
            -> Filter: (o.status = 1 and o.created_at >= ...)
                -> Index lookup on o using idx_user_created (user_id=u.id)
```

`EXPLAIN ANALYZE`（8.0.18+，真实执行，示意）：

```text
-> Limit: 10 row(s)  (actual time=12.3..12.4 rows=10 loops=1)
    -> Sort: o.created_at DESC, limit input to 10 row(s) per chunk  (actual time=12.3..12.3 rows=10 loops=1)
        -> Nested loop inner join  (cost=4210 rows=9600) (actual time=0.4..10.8 rows=9412 loops=1)
            -> Index lookup on u using idx_city (city='杭州')  (cost=84 rows=800) (actual time=0.2..0.9 rows=812 loops=1)
            -> Filter: ...  (cost=4.1 rows=12) (actual time=0.008..0.011 rows=11.6 loops=812)
```

读法：`actual time=0.4..10.8` 是「首行 0.4ms、全部完成 10.8ms」；`rows=9412` 是真实行数，与估算 9600 对比即知统计质量；`loops=812` 表示该迭代器被执行 812 次（驱动表真实行数），其 time/rows 是**单次平均值**——总耗时要把 loops 乘回去。

### 2.6 边界：估算与现实的三类偏差

1. **rows 偏差**：统计采样（默认 20 页）天然有误差；数据倾斜时更明显。用 ANALYZE 对照。
2. **filtered 偏差**：无索引、无直方图时，优化器对等值条件用经验值（如 10%），`condition_fanout_filter` 开启时才用直方图/索引统计精化。多表 JOIN 中 filtered 的误差会乘进连接扇出。
3. **计划随环境漂移**：buffer pool 冷热影响 IO 成本权重（1.3）；IN 列表长度跨过 `eq_range_index_dive_limit` 换估算来源（1.4）；`ORDER BY ... LIMIT` 有无 LIMIT 可能选不同索引（4.5）。**同一条 SQL 计划变了，先想这三条，再怀疑版本升级。**

**追问：EXPLAIN 重点看哪几个字段？**
期望答案：type（访问等级）、key/key_len（实际用了哪个索引的哪几列）、rows×filtered（估算扇出）、Extra（filesort/temporary/join buffer）；再用 EXPLAIN ANALYZE 校验估算与实际的偏差。possible_keys 只是候选，ref 出现 func 要警惕隐式转换。

---

## 3. JOIN 算法：INLJ、BNL 与 Hash Join

### 3.1 Index Nested-Loop Join（INLJ）

**结论**：被驱动表的连接列有索引时，MySQL 用 INLJ——驱动表每取一行，就到被驱动表索引上做一次等值查找。总成本 ≈ 驱动表结果行数 × 单次索引查找成本。

```sql
EXPLAIN SELECT o.id, u.name
FROM users u JOIN orders o ON o.user_id = u.id
WHERE u.city = '杭州';
-- u: ref idx_city（驱动表）；o: ref idx_user_created（被驱动表走索引）
```

**机制**：「小表驱动大表」的准确含义是——**过滤后结果行数小的表做驱动表**，不是物理体积小的表。因为成本公式里驱动表行数是乘数：100 行驱动 × 每次 B+ 树查找 3~4 页，远小于 10 万行驱动。优化器按 `rows × filtered` 估算扇出来选驱动表，所以 WHERE 条件的选择率直接影响连接顺序。

**边界**：被驱动表索引查找是随机 IO（每行一次 B+ 树 descent）；驱动表结果很大时，即使被驱动表走索引也可能很慢——此时 hash join 反而更优（3.3）。BKA/MRR（`Using join buffer (Batched Key Access)` + `Using MRR`）是 INLJ 的批量化变体：把驱动表行攒进 join buffer，按被驱动表主键排序后批量回表，随机 IO 变顺序。

### 3.2 Block Nested-Loop Join（BNL）——8.0.20 起移除

**结论**：被驱动表连接列**无索引**时，8.0.18 之前用 BNL：把驱动表行分批装进 `join_buffer_size`（默认 256KB，`sys_vars.cc` 核验），每装满一批就全扫一次被驱动表，在内存里逐行比对。被驱动表扫描次数从「驱动表行数」降为「驱动表行数 / buffer 容量」。

**边界/代价**：BNL 仍是 O(N×M) 量级的比较次数，只是减少了被驱动表扫描趟数；join buffer 越大趟数越少，但内存占用越高；对大表 JOIN 依然很慢。**8.0.20 起 BNL 被彻底移除**，所有原来走 BNL 的场景改用 hash join（官方 hash-joins 页原话："Beginning with MySQL 8.0.20, support for block nested loop is removed, and the server employs a hash join wherever a block nested loop would have been used previously."）。

### 3.3 Hash Join（8.0.18+）

**结论**：无索引可用的连接，8.0.18 起用 hash join：**build 阶段**把较小的一侧（build input）读入内存建哈希表（键=连接列），**probe 阶段**流式读另一侧，逐行探测哈希表输出匹配。比较次数从 O(N×M) 降为 O(N+M)。

```sql
-- remark 与 name 均无索引：8.0.18+ 走 hash join
EXPLAIN SELECT o.id, u.name
FROM orders o JOIN users u ON o.remark = u.name;
-- Extra: Using where; Using join buffer (hash join)

EXPLAIN FORMAT=TREE SELECT o.id, u.name
FROM orders o JOIN users u ON o.remark = u.name;
-- -> Inner hash join (o.remark = u.name)
--     -> Table scan on o
--     -> Hash
--         -> Table scan on u
```

**机制与版本边界**（官方 hash-joins 页核验）：

| 版本 | 适用范围 |
| --- | --- |
| 8.0.18 | 每对连接表至少有一个**等值**条件、且连接条件无索引可用；非等值条件作为 join 后过滤 |
| 8.0.20+ | 不再要求等值条件：inner non-equi-join、left/right outer join、semijoin、antijoin、笛卡尔积都可 hash join（TREE 里显示 `Inner hash join (no condition)` + 上层 Filter、`Left hash join`、`Hash semijoin`、`Hash antijoin`） |

- 内存上限 = `join_buffer_size`；**放不下就落盘**：build/probe 两侧按哈希分成 chunk 文件写盘，再逐对 chunk 读回内存处理（源码 `sql/iterators/hash_join_iterator.cc#HashJoinIterator::ReadNextHashJoinChunk`，约 L565；`#Init` 约 L147）。
- 落盘文件数受 `open_files_limit` 约束：文件太多会导致 join 失败，官方给的解法是调大 `join_buffer_size`（避免落盘）或调大 `open_files_limit`。
- 8.0.18 起 hash join 的 join buffer **按需增量分配**，小查询不会一上来就占满 buffer；但 8.0.20 之前外连接会一次性分配整个 buffer（8.0.20 起外连接也走 hash join，此问题消失）。
- 开关：`optimizer_switch` 的 `block_nested_loop=on/off` 与 `BNL`/`NO_BNL` hint 控制（名字是历史遗留，实际控制 hash join）；`hash_join` 开关与 `HASH_JOIN`/`NO_HASH_JOIN` hint **只在 8.0.18 有效，8.0.19 起失效**。

**追问：hash join 与 BNL 的本质区别？**
期望答案：BNL 是「缓冲驱动表 + 多次全扫被驱动表 + 逐行比对」，比较次数仍是乘积量级，只省扫描趟数；hash join 用哈希表把匹配降到 O(N+M)，内存不足时按 chunk 落盘分治而不是退化为嵌套循环。8.0.20 起 BNL 已删除，`Using join buffer (Block Nested Loop)` 不会再出现。

### 3.4 控制连接顺序：straight_join 与 hint

**结论**：优化器选错驱动表时，可以强制顺序，但这是「最后手段」——先修统计（9.3）。

| 手段 | 写法 | 说明 |
| --- | --- | --- |
| `STRAIGHT_JOIN` | `SELECT ... FROM a STRAIGHT_JOIN b ON ...` | 强制按书写顺序连接；**副作用：外层带 STRAIGHT_JOIN 修饰符会禁止 semi-join 变换**（官方 semijoins 页） |
| `JOIN_ORDER` hint | `/*+ JOIN_ORDER(a, b, c) */` | 8.0 优化器 hint，指定连接顺序 |
| `JOIN_PREFIX` / `JOIN_SUFFIX` | `/*+ JOIN_PREFIX(a) */` | 只固定首/尾表 |
| `NO_BNL` / `BNL` | `/*+ NO_BNL(b) */` | 控制某表是否用 join buffer（hash join） |

**边界**：强制顺序剥夺了优化器随数据分布变化自适应的能力；数据增长后今天正确的顺序明天可能错误。hint 是「冻结决策」，统计修复是「恢复决策能力」，优先后者。

---

## 4. ORDER BY 与 filesort

### 4.1 结论：两种排序路径

**结论**：ORDER BY 要么**借索引的有序性**免排序（Extra 无 `Using filesort`），要么走 **filesort**（Extra 有 `Using filesort`）。filesort 不等于落盘——内存里排也叫 filesort；是否落盘要看 trace 的 `filesort_summary`。

索引免排序的条件（官方 order-by-optimization 页核验）：
- ORDER BY 列是索引的最左前缀（或前缀缺口被 WHERE 等值常量补齐）；
- 方向一致：全 ASC/全 DESC，或与索引方向匹配的混合方向（8.0 降序索引；反向扫描也可）；
- 索引能覆盖查询列，或优化器认为走索引比「全扫+排序」便宜——`SELECT *` 常让优化器放弃有序索引；
- 多表 JOIN 时，ORDER BY 列必须全部来自第一张非 const 表。

必然 filesort 的情形：ORDER BY 列跨不同索引、用了表达式（`ABS(k)`、`-k`）、前缀索引（`INDEX(c(10))`）、取数索引与排序索引不同、多表 JOIN 排序列不全来自驱动表、ORDER BY 与 GROUP BY 表达式不同。

### 4.2 filesort 的三种 sort_mode：双路、单路、打包

**结论**：filesort 在 sort buffer 里存的「排序元组」有三种形态（trace `filesort_summary.sort_mode`，官方核验）：

| sort_mode | 元组内容 | 俗称 | 代价 |
| --- | --- | --- | --- |
| `<sort_key, rowid>` | 排序键 + 行指针 | 双路（two-pass） | 排完序还要按 rowid 回表取列，二次随机 IO |
| `<sort_key, additional_fields>` | 排序键 + 查询所需全部列 | 单路（single-pass） | 一次取齐，但元组大、buffer 装得少、易落盘 |
| `<sort_key, packed_additional_fields>` | 同上，但变长列紧凑打包 | 打包单路 | 8.0 的默认形态，空间利用率最高 |

**机制与版本**：经典（≤8.0.19）行为由 `max_length_for_sort_data` 决定单路/双路——查询列总长超过它就退回双路。**8.0.20 起该变量废弃且无效**（官方原话："As of 8.0.20, max_length_for_sort_data is deprecated due to optimizer changes that make it obsolete and of no effect"），因为打包字段算法让单路元组足够紧凑，不再需要这个开关。8.4 中它仍是 deprecated 状态（默认 4096，`sys_vars.cc` 核验），未删除。

**边界**：双路排序的「回表」是按 rowid 随机读，大结果集下 IO 放大明显；单路/打包的代价是 buffer 占用。`max_sort_length` 影响排序键中字符串/BLOB 的截取长度，调大它会让元组变大，可能需要连带调大 sort buffer。

### 4.3 sort_buffer_size 与落盘

**结论**：`sort_buffer_size`（默认 256KB）是**每会话每排序**独占的内存上限；装不下就写临时文件做归并排序，`Sort_merge_passes` 状态变量计数归并趟数。

- **8.0.12 起增量分配**：不再一次性分配整个 buffer，而是按需增长到上限——调大 `sort_buffer_size` 不再惩罚小排序（官方核验）。
- trace 里 `peak_memory_used` 是实际峰值（≤ 上限）；`num_initial_chunks_spilled_to_disk` > 0 说明发生了落盘。
- 调优顺序：先让排序免掉（索引/减少列）→ 再让结果集装进 buffer（调大 sort_buffer_size、减少 SELECT 列）→ 最后才是 `tmpdir` 放独立快盘。

**追问：Using filesort 一定慢吗？**
期望答案：不一定。小结果集的内存 filesort（尤其 LIMIT 触发的优先队列）很快；真正要治的是「大结果集 + 落盘归并」（Sort_merge_passes 高）与「本可走索引有序却因 SELECT * / 表达式 / 跨表排序而 filesort」。EXPLAIN 本身区分不了内存/磁盘 filesort，要看 trace。

### 4.4 ORDER BY ... LIMIT 的优先队列优化

**结论**：`ORDER BY 非索引列 LIMIT n` 且 n 较小时，filesort 用**优先队列（堆）**维护 Top-N，而不是全量排序——空间 O(n)、时间 O(N log n)，全程内存、不产生临时文件。trace 标志：`filesort_priority_queue_optimization`（`usable: true`）。

源码证据：`filesort.cc#filesort`（约 L367）中引用 `priority_queue.h`，`Addon_fields_status::using_priority_queue` 分支；注释明确「若可用内存不足则不用优先队列」。5.7 分支源码已存在该优化；**常见资料将其归到 5.6 引入，本文未能核验**（mysql/mysql-server 仓库无 5.5/5.6 分支，5.6 官方手册镜像不可达），故只断言「至迟 5.7 已有，8.0 沿用」。

**边界**：`LIMIT 100000, 10` 这种大 offset 需要维护 100010 大小的堆，优化失效（见第 7 章）；`ORDER BY RAND() LIMIT n` 也可用优先队列，但 RAND() 本身要对全表求值。

### 4.5 prefer_ordering_index：LIMIT 改变了索引选择

**结论**：带 `ORDER BY ... LIMIT` 时，优化器默认偏好「能免排序的索引」，哪怕它过滤性差——因为只要尽快凑够 LIMIT 行就能提前终止。**8.0.21 起**可用 `optimizer_switch='prefer_ordering_index=off'` 关闭该偏好（官方 limit-optimization 页核验）。

官方例子：`SELECT c2 FROM t WHERE id2 > 3 ORDER BY id1 LIMIT 2`，默认走 PRIMARY 有序扫描（type=index, rows=2）；关闭偏好后走 id2 的索引 range + filesort（rows=14）。当 WHERE 过滤性极强而排序索引扫描要趟过海量不匹配行时，默认偏好反而是坑——这是「优化器选错索引」的经典案例之一。

另一个相关边界：**ORDER BY 列值相同的行，返回顺序不确定**，且加不加 LIMIT 可能顺序不同（LIMIT 影响计划选择）。分页要稳定，ORDER BY 必须补唯一列（如 `ORDER BY created_at, id`）。

---

## 5. GROUP BY / DISTINCT 与临时表

### 5.1 松散索引扫描与紧凑索引扫描

**结论**：GROUP BY 的最优解是**松散索引扫描（Loose Index Scan）**——利用索引有序性，每组只读几个索引项，Extra 显示 `Using index for group-by`；不满足条件时退而求其次用**紧凑索引扫描（Tight Index Scan）**（按序读全部匹配键再分组，免临时表）；都不行才建临时表。

松散索引扫描的硬性条件（官方 group-by-optimization 页核验）：
1. 单表查询；
2. GROUP BY 列是某索引的**最左前缀**；
3. 聚合函数只能是 `MIN()`/`MAX()`，且作用于索引中**紧跟 GROUP BY 列的同一列**；
4. 索引其余被引用列必须是等值常量（MIN/MAX 参数除外）；
5. 索引必须是全列值，前缀索引不行。

```sql
-- idx_user_created(user_id, created_at)：满足全部条件
EXPLAIN SELECT user_id, MIN(created_at) FROM orders GROUP BY user_id;
-- type=range, key=idx_user_created, Extra: Using index for group-by
-- 只读「组数」个索引项，而不是全表行数

-- 不满足：SUM 不是 MIN/MAX
EXPLAIN SELECT user_id, SUM(amount) FROM orders GROUP BY user_id;
-- 走临时表或全索引扫描 + 聚合
```

紧凑索引扫描：WHERE 等值常量补齐 GROUP BY 前缀的「缺口」即可，如索引 (c1,c2,c3) 上 `WHERE c2='a' GROUP BY c1,c3`。它读全部匹配键，但免临时表、免额外排序。

另外，无 GROUP BY 时 `COUNT(DISTINCT c1)`/`SUM(DISTINCT c1)`/`AVG(DISTINCT c1)` 也可用松散索引扫描；8.0.13 的 **skip scan**（`Using index for skip scan`）是它的近亲：跳过索引首列的不同值，对每个前缀做子区间扫描，让「首列无条件的复合索引范围查询」成为可能。

### 5.2 临时表：内存 → 磁盘的三级路径

**结论**：需要临时表时（GROUP BY 无索引可用、DISTINCT+ORDER BY 列不同、UNION 去重、物化子查询/派生表、窗口函数等），8.0 的存储路径是 **TempTable 内存 → mmap 文件 → InnoDB 磁盘临时表**，由一组参数控制（官方 internal-temporary-tables 页核验）：

| 参数 | 默认 | 作用 | 版本 |
| --- | --- | --- | --- |
| `internal_tmp_mem_storage_engine` | TempTable | 内存临时表引擎（可选 MEMORY） | 8.0 |
| `temptable_max_ram` | 1GiB | TempTable 全局内存上限，超过开始溢出 | 8.0 |
| `temptable_use_mmap` | ON（8.0）/ **OFF（8.4）** | 溢出走 mmap 文件还是直接 InnoDB 磁盘表 | 8.0.16 引入，8.0.26 废弃 |
| `temptable_max_mmap` | 1GiB | mmap 文件总量上限，超过转 InnoDB 磁盘表 | 8.0.23 |
| `tmp_table_size` | 16MiB | **8.0.28 起**限制单张 TempTable 内存表大小，超过自动转 InnoDB 磁盘表 | 8.0.28 语义变更 |
| `max_heap_table_size` | 16MiB | 仅 MEMORY 引擎路径：与 tmp_table_size 取小者 | — |

机制细节：
- TempTable 对 VARCHAR 用「16 字节 cell（NULL 标志+长度+指针）+ 连续存放」的紧凑格式；MEMORY 引擎是定长行（VARCHAR 补齐到最大长度），同样数据 MEMORY 更占内存。
- **8.0.13 起 TempTable 支持 BLOB/TEXT**（此前含 BLOB 直接磁盘表）；UNION 中最大长度 >512 的字符串列仍强制磁盘表。
- mmap 文件建在 `tmpdir`、创建后立即 unlink（空间由 OS 持有）；**数据不在 RAM 与文件间搬移**，新数据按当时限额决定放哪。
- 磁盘内部临时表 **8.0.16 起只用 InnoDB**（session 临时表空间），MyISAM 选项移除。
- 监控陷阱：`Created_tmp_disk_tables` **不计 mmap 溢出**（默认溢出机制！），要看 performance_schema 的 `memory/temptable/physical_ram` / `memory/temptable/physical_disk`。

**边界/代价**：内存→磁盘转换是性能悬崖（磁盘临时表建表成本常量 20.0 vs 内存 1.0，见 1.3）；`tmp_table_size` 调大只影响 8.0.28+ 的单表上限，全局仍受 `temptable_max_ram` 约束；`big_tables=ON` 可强制所有内部临时表落盘（避免转换抖动，但牺牲小查询）。

### 5.3 8.0 的 GROUP BY 不再隐式排序

**结论**：5.7 及以前 GROUP BY 会在某些条件下隐式按分组列排序，8.0 起取消了这种隐式排序，**不再保证任何输出顺序**（官方 order-by-optimization 页口径转述：GROUP BY 不再隐式排序，因此不再需要 `ORDER BY NULL`）。要顺序就显式 ORDER BY；`GROUP BY col ASC/DESC` 语法也在 8.0 移除。

**版本口径说明**：8.0 与 8.4 两版手册表述不同——8.0 手册把变化归于 8.0（5.7 及以前会隐式排序），8.4 手册则表述为「Previously (MySQL 8.3 and lower), GROUP BY sorted implicitly under certain conditions」。两版表述不同、结论一致：**不要依赖 GROUP BY 的输出顺序**。这也是 5.7→8.0 升级后「分页/报表顺序变了」的常见原因。

### 5.4 DISTINCT

**结论**：`SELECT DISTINCT a, b` 与 `GROUP BY a, b` 在优化上同源——可用松散索引扫描（5.1 条件同样适用），否则临时表去重。`DISTINCT + ORDER BY` 列不同、或 `COUNT(DISTINCT)` 多列，都会触发临时表。`LIMIT n` 下 DISTINCT 找够 n 个不同行即提前终止（官方 limit-optimization 页）。

**追问：GROUP BY 什么时候用临时表？**
期望答案：分组列无索引可用（或索引不满足松散/紧凑扫描条件）时，扫全表建临时表让同组行相邻再聚合；Extra 显示 `Using temporary`，常伴随 `Using filesort`（8.0 不再隐式排序后，若还要 ORDER BY 别的列则需额外排序）。治法：让分组列走索引前缀、把聚合改写成 MIN/MAX 以命中松散扫描、或预聚合。

---

## 6. COUNT 家族：语义、MVCC 与优化

### 6.1 语义与性能速查

**结论**（官方 aggregate-functions 页核验）：

| 写法 | 语义 | InnoDB 性能 |
| --- | --- | --- |
| `COUNT(*)` | 统计**行数**，含 NULL 行；`*` 不展开为列 | 优化器专门处理：遍历**最小的可用二级索引**（无二级索引才扫聚簇索引） |
| `COUNT(1)` | 每行求值常量 1（非 NULL）计数 | 官方原话：与 COUNT(*) **同样处理，无性能差异** |
| `COUNT(col)` | 统计该列**非 NULL** 值的个数 | 需要逐行判 NULL；col 无索引时可能扫聚簇索引；语义不同，不能混用 |
| `COUNT(DISTINCT col)` | 不同非 NULL 值的个数 | 去重（临时表/松散索引扫描），最贵 |

源码锚点：`item_sum.cc#Item_sum_count::add`（约 L2191）——每行调用一次，`COUNT(*)`/`COUNT(1)` 走「参数恒非 NULL」的快路径直接累加，`COUNT(col)` 要先判空。`COUNT(NULL)` 恒返回 0；无匹配行返回 0（不是 NULL）。

```sql
EXPLAIN SELECT COUNT(*) FROM orders;
-- type=index, key=idx_status（最小的二级索引）, Extra: Using index
-- 若强制走聚簇索引：EXPLAIN SELECT COUNT(*) FROM orders FORCE INDEX(PRIMARY);
```

**为什么选最小二级索引**：二级索引叶子只存索引列+主键，每页装的条目远多于存整行的聚簇索引——同样数一遍，读的页数少一个量级。这与 `SELECT *` 的「星号展开为所有列」完全不同：**COUNT(*) 的星号意思是「行」，不是「所有列」**。

### 6.2 InnoDB 为什么没有 count 缓存：MVCC

**结论**：InnoDB 不保存表的内部行数，因为**并发事务在同一时刻「看到」的行数可能不同**（官方原话："InnoDB does not keep an internal count of rows in a table because concurrent transactions might 'see' different numbers of rows at the same time. Consequently, SELECT COUNT(*) statements only count rows visible to the current transaction."）。

机制：RR/RC 下每个事务按自己的 Read View 判断行可见性（详见 [MVCC 与 Read View](mvcc-and-readview.md)）——未提交插入、delete-marked 但未 purge 的行，对不同事务可见性不同。**行数是「快照的属性」，不是「表的属性」**，所以任何全局缓存的精确计数都必然对某些事务错误。COUNT(*) 只能沿索引逐行做可见性判断，复杂度 O(N)，无法 O(1)。

版本补充：
- **8.0.13 起**，无 WHERE/GROUP BY 等额外子句的 `SELECT COUNT(*) FROM t` 针对单线程负载做了优化（官方原话核验）。
- 8.0 提供 `innodb_parallel_read_threads`（会话级，默认 4，最小 1，`ha_innodb.cc` 核验）支持聚簇索引并行读，可用于 COUNT(*)/CHECK TABLE 类扫描；其引入版本（常见说法 8.0.14）本文未核验，不在此断言。

**MyISAM 对照**：MyISAM 把精确行数存在表元数据里，`SELECT COUNT(*) FROM t`（单表、无 WHERE、不取其他列）直接读缓存 O(1)；`COUNT(1)` 仅当第一列 NOT NULL 时享受同样优化。MyISAM 无事务、无 MVCC，才敢缓存全局精确计数——**这不是引擎优劣，而是语义约束不同**。

### 6.3 count 的工程优化思路

**结论**：要「快」就要放弃「精确 + 实时」中的一个。

| 方案 | 精度 | 代价 | 适用 |
| --- | --- | --- | --- |
| `SHOW TABLE STATUS` / `mysql.innodb_table_stats.n_rows` | 近似（采样估算，误差可达百分之几十） | O(1) | 后台展示「约 xx 条」、容量规划 |
| 计数表（业务写入时同步 ±1） | 精确 | 写放大；官方提醒：数千并发事务更新同一计数行会形成热点，扩展性差 | 中等并发、需要精确值 |
| Redis 计数 + 异步校准 | 最终一致 | 双写一致性窗口 | 高并发读计数（Feed 数、点赞数），见 [缓存模式与一致性](../redis/cache-patterns-and-consistency.md) |
| 业务限制（只允许翻前 N 页、不显示总数） | — | 产品取舍 | 深分页场景的根治方案 |

**追问：count(*)、count(1)、count(列) 到底怎么选？**
期望答案：数行数一律 `COUNT(*)`——语义清晰、优化器专门优化、与 count(1) 无性能差异；`COUNT(col)` 只在真要统计「该列非 NULL 个数」时用，它语义不同且可能更慢；不存在「count(主键) 比 count(*) 快」的普遍结论（优化器可能把 count(主键) 转成 count(*)，但反过来不保证）。InnoDB 大表 count 慢是 MVCC 的必然代价，不是索引没建好。

---

## 7. LIMIT 深分页：三种写法对比

### 7.1 为什么 LIMIT 100000, 10 慢

**结论**：`LIMIT 100000, 10` 不是「跳到第 10 万行」，而是**扫描并丢弃前 100000 行，再取 10 行**。若走二级索引且 SELECT 列不被覆盖，前 10 万行每行都要回表——10 万次随机 IO 只为扔掉它们。offset 越大越慢，且慢的是「丢弃」而不是「返回」。

```sql
-- 慢写法：回表 100010 次，丢弃 100000 行
SELECT * FROM orders WHERE user_id = 42 ORDER BY id LIMIT 100000, 10;
```

### 7.2 三种优化写法

**① 覆盖索引先取主键（延迟关联的前半段）**

```sql
-- 索引 idx_user_created(user_id, created_at) 叶子含主键 id：
-- 子查询只读索引（Using index），扫 100010 个索引项但不回表
SELECT id FROM orders WHERE user_id = 42 ORDER BY id LIMIT 100000, 10;
```

**② 延迟关联（deferred join）：先取主键再回表 10 次**

```sql
SELECT o.*
FROM orders o
JOIN (
  SELECT id FROM orders
  WHERE user_id = 42 ORDER BY id LIMIT 100000, 10
) t ON o.id = t.id;
-- EXPLAIN：派生表 <derived2> 走覆盖索引（Using index），
-- 外层 o 走 PRIMARY eq_ref，只回表 10 次
```

机制：把「扫描+丢弃」限制在窄索引里（顺序读索引页），回表次数从 100010 降到 10。**边界**：仍要扫过前 10 万个索引项，offset 极大时依然线性增长；排序列必须能被索引覆盖，否则子查询自己就要 filesort。

**③ 游标/书签分页（keyset pagination）：记住上一页的末尾**

```sql
-- 第一页
SELECT * FROM orders WHERE user_id = 42 ORDER BY id LIMIT 10;
-- 下一页：上一页最后一条 id = 100010
SELECT * FROM orders WHERE user_id = 42 AND id > 100010 ORDER BY id LIMIT 10;
-- EXPLAIN：range 扫描，直接从索引定位起点，只读 10 行
```

机制：`id > last_id` 把「数过前 N 行」变成 B+ 树一次定位，复杂度与页深无关。**边界**：只能连续翻页（不能直接跳第 1000 页）；排序键必须唯一或补唯一列（`WHERE (created_at, id) > (last_ts, last_id)` 的行值比较，或 `created_at > t OR (created_at = t AND id > last_id)`），否则翻页会丢行/重行；适合「加载更多」式交互，不适合带页码的传统分页。

### 7.3 对比与选型

| 写法 | 扫描量 | 回表量 | 能否跳页 | 适用 |
| --- | --- | --- | --- | --- |
| 裸 `LIMIT off, n` + SELECT * | off+n 行 | off+n 次 | 能 | 浅分页（off 小） |
| 延迟关联 | off+n 个索引项 | n 次 | 能 | 必须跳页、off 中大 |
| 游标分页 | n 行 | n 次 | **不能** | 信息流/加载更多，off 任意深 |

**追问：深分页怎么优化？**
期望答案：先说清慢因（扫描+丢弃+回表），再给三层方案——覆盖索引减少回表、延迟关联把回表降到页大小、游标分页把扫描降到页大小；最后补边界：游标不能跳页、排序键要唯一、产品上可限制最大页深。能说出「LIMIT 100000,10 的代价在前 10 万行而不是后 10 行」即达标。

---

## 8. 子查询与集合运算

### 8.1 semi-join、物化与 EXISTS 转换

**结论**：8.0 对 `IN (SELECT ...)` 的主流优化是 **semi-join 变换**——把子查询表提升到外层做「半连接」（外表每行只要内表有匹配就输出一次，不重复、不取内表列），再从五种策略里按成本选一个。`EXISTS` 自 **8.0.16** 起享受同样变换；`NOT IN`/`NOT EXISTS` 自 **8.0.17** 起可转 **antijoin**（找到匹配即丢弃外表行）。

五种策略（官方 semijoins 页核验）：

| 策略 | 机制 | EXPLAIN 标志 |
| --- | --- | --- |
| Table pullout | 子查询表可直接拉出做普通 inner join（如内表连接列唯一） | 子查询消失，变普通 JOIN |
| FirstMatch | 扫到内表第一个匹配就短路回外表下一行 | `FirstMatch(tbl)` |
| LooseScan | 用内表索引每组只取一个值 | `LooseScan(m..n)` |
| Duplicate Weedout | 先当普通 join 跑，用临时表按外表行去重 | `Start temporary` / `End temporary` |
| Materialization | 子查询物化为**带索引的临时表**（索引去重），再 lookup 或 scan 连接 | `select_type=MATERIALIZED`，`table=<subqueryN>` |

semi-join 资格条件（要点）：子查询是 WHERE/ON 顶层的 IN/=ANY/EXISTS（可为 AND 项）；单 SELECT 无 UNION；无 HAVING、无聚合、无 LIMIT；外层不能带 STRAIGHT_JOIN 修饰符；可相关可不相关。子查询里的 DISTINCT/GROUP BY（无聚合时）/ORDER BY 会被忽略——策略自身保证去重。

```sql
EXPLAIN SELECT * FROM users u
WHERE u.id IN (SELECT user_id FROM orders WHERE status = 1);
-- 可能看到 FirstMatch(u) 或 MATERIALIZED <subquery2>，取决于成本
```

**边界**：`NOT IN` 转 antijoin 在**比较表达式可 NULL 时大多不适用**（三值逻辑：子查询结果含 NULL 会让 NOT IN 整体不为 TRUE）；8.0.21 起单表 UPDATE/DELETE 的 [NOT] IN/EXISTS 也可 semi-join（前提无 ORDER BY/LIMIT）。禁用 `duplicateweedout` 时若其他策略也被禁，贪心剪枝可能给出很差的计划，可设 `optimizer_prune_level=0` 对照。

### 8.2 IN vs EXISTS：驱动表与 NULL 语义

**结论**：「IN 适合外小内大、EXISTS 适合外大内小」是**前 8.0.16 时代的经验法则**——那时 IN 常被物化、EXISTS 逐行相关求值。8.0.16 起两者都进 semi-join 变换，由优化器统一选驱动表与策略，**写法差异大多被抹平**，按语义可读性选即可。

仍然成立的差异是 **NULL 语义**：
- `x NOT IN (1, 2, NULL)` 永远不为 TRUE（`x<>NULL` 是 UNKNOWN）→ 返回空集；
- `NOT EXISTS` 不受子查询结果中 NULL 影响，按相关条件判断。
- 所以「找不在子查询结果里的行」优先 `NOT EXISTS` 或 `LEFT JOIN ... IS NULL`，用 `NOT IN` 必须保证子查询列 NOT NULL。

`select_type=DEPENDENT SUBQUERY` 仍是危险信号：相关子查询对外层每组不同值重算一次；`UNCACHEABLE SUBQUERY` 每行重算。看到它们先想能否改写成 JOIN/semi-join。

### 8.3 UNION vs UNION ALL

**结论**：`UNION`（= UNION DISTINCT）要对合并结果**去重**——建带唯一约束的临时表；`UNION ALL` 直接拼接。官方 internal-temporary-tables 页核验：UNION ALL 在「无全局 ORDER BY、且不是 INSERT/REPLACE...SELECT 的顶层查询块」时**完全不建临时表**。

代价细节：UNION 中若 SELECT 列含最大长度 >512 的字符串，临时表直接落磁盘；去重本身是 O(N) 插入唯一索引。**能确定无重复（或业务允许重复）就用 UNION ALL**；需要去重但各分支已互斥时，也优先 UNION ALL。

### 8.4 WHERE vs HAVING

**结论**：WHERE 在**分组前**过滤行（可用索引、减少进入分组的行数）；HAVING 在**分组后**过滤组（可引用聚合结果）。`WHERE status=1 GROUP BY user_id HAVING COUNT(*)>5` 中，status 条件放 WHERE 才能走 idx_status；放 HAVING 则先对全表分组再过滤，白算大量组。原则：**能用 WHERE 的条件绝不放 HAVING**，HAVING 只留聚合条件。

**追问：优化器怎么处理 IN 子查询？**
期望答案：先判断 semi-join 资格（顶层、无聚合/HAVING/LIMIT/UNION 等），合格则展开进外层连接搜索，按成本在 pullout/FirstMatch/LooseScan/Weedout/物化中选；不合格（如带 LIMIT 或聚合）则物化或相关求值。EXISTS 8.0.16 起同等待遇，NOT IN/NOT EXISTS 8.0.17 起可转 antijoin，但可 NULL 表达式受限。

---

## 9. 慢查询定位与优化工作流

### 9.1 工作流：慢日志 → EXPLAIN → 优化 → 验证

**结论**：调优是闭环，不是「看一条 SQL 拍一个索引」。完整链路与工具（系统级排查见 [性能排障](performance-troubleshooting.md)）：

```mermaid
flowchart LR
    A["慢查询日志<br/>slow_query_log=ON<br/>long_query_time（默认10s）<br/>log_queries_not_using_indexes"] --> B["聚合归因<br/>pt-query-digest /<br/>performance_schema<br/>events_statements_summary_by_digest"]
    B --> C["EXPLAIN / FORMAT=JSON<br/>看 type/key/rows/Extra"]
    C --> D["EXPLAIN ANALYZE<br/>校验估算 vs 实际"]
    D --> E["optimizer_trace<br/>看候选与落选原因"]
    E --> F["优化：索引/改写/统计/hint"]
    F --> G["验证：ANALYZE 对比耗时与行数<br/>回归压测"]
    G -->|未达标| C
```

要点：
- 先按「总耗时 = 单次耗时 × 执行次数」排序找 Top SQL（digest 视角），而不是只盯最慢的单条——高频 10ms 查询可能比低频 5s 查询更值得治。
- `EXPLAIN` 的 rows 与 `EXPLAIN ANALYZE` 的 actual rows 偏差大 → 统计问题（1.4）；偏差不大但计划仍差 → 成本模型/写法问题。
- 验证必须量化：优化前后 actual time、扫描行数（`Handler_read_*` 状态变量）、Sort_merge_passes、Created_tmp_disk_tables。

### 9.2 常见优化清单

| 症状 | 原因 | 治法 |
| --- | --- | --- |
| `SELECT *` 大字段全取 | 回表读整行、排序元组变大、覆盖索引失效 | 只取需要的列 |
| `type=ALL` 但列上有索引 | **隐式类型转换**：varchar 列 = 数字 → 对列做 CAST，索引失效（数字列 = 字符串则转换常量，索引可用）；字符集/ collation 不一致同理 | 类型对齐；`ref=func` + SHOW WARNINGS 可看到转换 |
| 索引列被函数包裹 `WHERE DATE(created_at)=...` | 列不可索引化 | 改范围 `created_at >= '2026-01-01' AND created_at < '2026-01-02'`；8.0 可用函数索引 |
| 大 offset 分页 | 扫描+丢弃+回表 | 延迟关联/游标（第 7 章） |
| `OR` 两侧条件索引不同 | 可能全扫 | 确认 index_merge 是否生效；必要时拆 `UNION ALL`（注意两分支可能重叠时不能直接 ALL，需去重或保证互斥） |
| 驱动表选错 | 统计过期/filtered 估算失真 | ANALYZE TABLE、直方图、最后才 STRAIGHT_JOIN/JOIN_ORDER |
| `Using filesort` 大排序 | 排序列无索引/SELECT * | 复合索引对齐 WHERE+ORDER BY、减列、调 sort_buffer_size |
| `Using temporary` 磁盘临时表 | 分组/去重无索引、大字符串 UNION | 索引前缀分组、TempTable 参数（5.2）、减列 |
| `LIKE '%abc'` | 前导通配符不可索引 | 反转列+索引、全文索引、或搜索引擎 |
| 复合索引只用前一列 | 范围列后的列失效、缺口未补常量 | 调整索引列序（等值列在前、范围列在后），看 key_len 验证 |

### 9.3 优化器选错索引怎么办（按优先级）

1. **ANALYZE TABLE** 刷新统计（同步、加读锁，低峰执行；8.0.24 起不再引发 flush 锁等待）。
2. 无索引列估算失真 → **建直方图**（`UPDATE HISTOGRAM ON col WITH 100 BUCKETS`），看 filtered 是否变准。
3. `ORDER BY ... LIMIT` 选错 → 试 `prefer_ordering_index=off`（8.0.21+，4.5）。
4. IN 列表跨阈值计划突变 → 理解 `eq_range_index_dive_limit`（1.4），必要时调整。
5. 以上都无效 → `FORCE INDEX` / `JOIN_ORDER` hint 冻结计划，**并记录原因与复查时间**（数据分布变化后 hint 可能变成错误决策）。
6. 全局性偏差（如 SSD 上 IO 成本被高估）→ 调 `mysql.engine_cost` 的 `io_block_read_cost`/`memory_block_read_cost` + `FLUSH OPTIMIZER_COSTS`，加倍/减半实测。

**追问：为什么优化器会选错索引？**
期望答案：它选的是「估算成本最小」而非「真实最快」。误差来源：统计采样过期/倾斜、无索引列 filtered 用经验值、index dive 与统计切换、冷热 buffer pool 改变 IO 权重、LIMIT 偏好有序索引、贪心剪枝跳过更优连接顺序。排查顺序：EXPLAIN ANALYZE 定量偏差 → trace 看候选成本 → 修统计 → 最后才 hint。

---

## 10. 高频追问集

**Q1：EXPLAIN 重点看哪些字段？**
期望答案：type（system>const>eq_ref>ref>range>index>ALL 的等级）、key/key_len（实际索引与用到第几列）、rows×filtered（估算扇出，InnoDB 是估计值）、Extra（Using filesort/Using temporary/Using join buffer/Using index）。possible_keys 只是候选；ref=func 警惕隐式转换。最后强调：EXPLAIN 是估算，EXPLAIN ANALYZE（8.0.18+）才真实执行给 actual rows/time。

**Q2：count(*)、count(1)、count(列) 的区别？**
期望答案：语义上 count(*) 数行（含 NULL 行）、count(1) 数常量非 NULL 行（等价数行）、count(列) 数该列非 NULL 值；性能上官方明确 InnoDB 对 count(*) 与 count(1) 同样处理无差异，count(*) 走最小可用二级索引（无则聚簇索引），count(列) 需判 NULL 可能更慢。InnoDB 不缓存行数因为 MVCC 下不同事务可见行数不同；MyISAM 无事务才缓存精确计数。

**Q3：深分页怎么优化？**
期望答案：慢因是扫描+丢弃前 offset 行（且 SELECT * 时每行回表）。三层方案：覆盖索引子查询先取主键（不回表）→ 延迟关联（回表降到页大小）→ 游标分页 `WHERE id > last_id LIMIT n`（扫描降到页大小，但不能跳页、排序键需唯一）。产品侧可限制最大页深。

**Q4：filesort 何时出现？一定慢吗？**
期望答案：索引无法提供 ORDER BY 顺序时（跨索引、表达式、前缀索引、排序列不全来自驱动表、取数索引≠排序索引）。不一定慢：小结果集内存排序、LIMIT 优先队列都很快；要治的是大结果集落盘归并（Sort_merge_passes、trace 的 num_initial_chunks_spilled_to_disk）。8.0.20 起 max_length_for_sort_data 废弃，打包字段单路排序是默认。

**Q5：hash join 与 BNL 的区别？**
期望答案：BNL 缓冲驱动表分批全扫被驱动表，比较次数仍 O(N×M)，只省扫描趟数；hash join 建哈希表 O(N+M) 匹配，内存超 join_buffer_size 按 chunk 落盘分治。8.0.18 引入（等值、无索引），8.0.20 扩展到非等值/外连接/semi/antijoin 并**删除 BNL**；开关沿用 block_nested_loop/BNL hint（hash_join 开关 8.0.19 起失效）。

**Q6：优化器为什么选错索引，怎么办？**
期望答案：选的是估算成本最小，误差来自统计过期、filtered 经验值、dive 阈值切换、冷热缓存、LIMIT 有序偏好、贪心剪枝。处理优先级：ANALYZE TABLE → 直方图 → prefer_ordering_index=off → FORCE INDEX/hint（记录复查）→ 调代价常量。用 EXPLAIN ANALYZE 定量、optimizer_trace 看候选落选原因。

**Q7：Using index 和 Using index condition 的区别？**
期望答案：前者是覆盖索引（所需列全在索引里，完全不回表）；后者是 ICP（索引条件下推：引擎层先用索引列过滤，再决定回表，减少回表次数但仍要回表）。两者可同时出现于不同表。

**Q8：GROUP BY 在 8.0 有什么行为变化？**
期望答案：不再隐式排序（5.7 会按分组列排序），要顺序显式 ORDER BY；GROUP BY ASC/DESC 语法移除。升级后报表/分页顺序变化常源于此。松散索引扫描（Using index for group-by）要求最左前缀 + MIN/MAX 同一后续列等条件。

**Q9：UNION 和 UNION ALL 怎么选？**
期望答案：UNION 去重需带唯一约束的临时表（>512 字符串列直接磁盘表）；UNION ALL 无全局 ORDER BY 且非 INSERT...SELECT 顶层时零临时表。确定无重复或允许重复一律 ALL；NOT IN 子查询含 NULL 会返回空集，改 NOT EXISTS。

**Q10：统计信息有哪些，各自什么时候用？**
期望答案：持久化索引统计（采样 20 页、10% 变更自动重算、存 mysql.innodb_*_stats）做基数估算；index dive 对等值区间实时数行（IN 列表 ≥ eq_range_index_dive_limit=200 时退回统计）；直方图（8.0，按需生成、DML 不维护）服务无索引列选择率，范围优化器估算优先于直方图。三者过期都会让计划漂移。

---

## 11. 参考资料

### 官方文档（dev.mysql.com，核验使用 Oracle 镜像 docs.oracle.com/cd/E17952_01/mysql-8.0-en/）

- EXPLAIN Statement：https://dev.mysql.com/doc/refman/8.0/en/explain.html （FORMAT=TREE 8.0.16、EXPLAIN ANALYZE 8.0.18、explain_format 8.0.32）
- EXPLAIN Output Format：https://dev.mysql.com/doc/refman/8.0/en/explain-output.html （type 全序、rows/filtered/key_len、Extra 定义）
- Hash Join Optimization：https://dev.mysql.com/doc/refman/8.0/en/hash-joins.html （8.0.18/8.0.20、落盘、开关）
- ORDER BY Optimization：https://dev.mysql.com/doc/refman/8.0/en/order-by-optimization.html （sort_mode、max_length_for_sort_data 8.0.20 废弃、增量分配 8.0.12）
- LIMIT Query Optimization：https://dev.mysql.com/doc/refman/8.0/en/limit-optimization.html （提前终止、prefer_ordering_index 8.0.21）
- GROUP BY Optimization：https://dev.mysql.com/doc/refman/8.0/en/group-by-optimization.html （松散/紧凑索引扫描条件）
- Internal Temporary Tables：https://dev.mysql.com/doc/refman/8.0/en/internal-temporary-tables.html （TempTable/mmap/InnoDB 三级路径、tmp_table_size 8.0.28）
- Semijoin Optimization：https://dev.mysql.com/doc/refman/8.0/en/semijoins.html （五策略、EXISTS 8.0.16、antijoin 8.0.17）
- Range Optimization：https://dev.mysql.com/doc/refman/8.0/en/range-optimization.html （index dive、skip scan 8.0.13）
- InnoDB Persistent Statistics：https://dev.mysql.com/doc/refman/8.0/en/innodb-persistent-stats.html
- ANALYZE TABLE：https://dev.mysql.com/doc/refman/8.0/en/analyze-table.html （直方图、桶数 1~1024 默认 100）
- Optimizer Statistics：https://dev.mysql.com/doc/refman/8.0/en/optimizer-statistics.html （singleton/equi-height、condition_fanout_filter）
- The Cost Model：https://dev.mysql.com/doc/refman/8.0/en/cost-model.html （server_cost/engine_cost、FLUSH OPTIMIZER_COSTS）
- Aggregate Functions：https://dev.mysql.com/doc/refman/8.0/en/aggregate-functions.html （COUNT 语义与 InnoDB/MyISAM 行为、8.0.13 优化）
- Tracing the Optimizer：https://dev.mysql.com/doc/refman/8.0/en/optimizer-tracing.html （用法、trace 结构、示例）
- 8.4 EXPLAIN：https://dev.mysql.com/doc/refman/8.4/en/explain.html （FORMAT=JSON INTO、explain_json_format_version=2、FOR SCHEMA）

### 源码锚点（mysql/mysql-server 8.0 分支，行号为核验时快照）

| 锚点 | 位置 | 内容 |
| --- | --- | --- |
| `sql_optimizer.cc#JOIN::optimize` | L337 | 优化总入口 |
| `sql_resolver.cc#Query_block::flatten_subqueries` | L3816 | semi-join 展开 |
| `sql_resolver.cc#Query_block::resolve_subquery` | L1383 | 子查询解析/转换 |
| `sql_planner.cc#Optimize_table_order::best_access_path` | L981 | 单表访问路径枚举 |
| `sql_planner.cc#Optimize_table_order::greedy_search` | L2328 | 连接顺序贪心搜索 |
| `sql_planner.cc#Optimize_table_order::advance_sj_state` | L4114 | semi-join 策略评估 |
| `sql_executor.cc#JOIN::create_access_paths` | L3010 | 计划 → 迭代器树 |
| `sql_executor.cc#JOIN::create_intermediate_table` | L214 | 临时表创建 |
| `filesort.cc#filesort` | L367 | 排序入口（含优先队列分支） |
| `iterators/hash_join_iterator.cc#HashJoinIterator::Init` | L147 | hash join build/probe |
| `iterators/hash_join_iterator.cc#HashJoinIterator::ReadNextHashJoinChunk` | L565 | 落盘 chunk 处理 |
| `opt_costmodel.cc#Cost_model_table::page_read_cost` | L79 | 页读成本（区分内存/磁盘） |
| `opt_costconstants.cc` | L56~152 | 8.0 默认代价常量 |
| `item_sum.cc#Item_sum_count::add` | L2191 | COUNT 逐行累加 |
| `sys_vars.cc` | L3916 / L3568~3584 / L2339 | eq_range_index_dive_limit=200、trace limit/offset/max_mem、join_buffer_size=256KB |
| `storage/innobase/handler/ha_innodb.cc` | L1110 | innodb_parallel_read_threads 默认 4 |

### 核验说明（未验证项明确标注）

- 已核验：上文所有 8.0.x 版本归属（hash join、EXPLAIN ANALYZE、TREE、semi/antijoin、TempTable 参数、prefer_ordering_index、skip scan、max_length_for_sort_data 废弃等）均对照官方手册原文；代价常量、eq_range_index_dive_limit、trace 变量默认值、源码函数名与行号对照 GitHub 源码；5.7→8.0 代价常量变化（0.2→0.1、1.0→0.25）对照两分支源码。
- **未核验**：① ORDER BY LIMIT 优先队列的引入版本——5.7 源码确认存在，但 mysql/mysql-server 无 5.5/5.6 分支、5.6 手册镜像不可达，「5.6 引入」的常见说法未证实；② `innodb_parallel_read_threads` 的引入版本（常见说法 8.0.14）；③ `EXPLAIN FORMAT=JSON INTO` 的引入版本（8.4 手册仅说明 8.4 支持）；④ packed_additional_fields 排序算法的引入版本；⑤ sort_buffer_size 默认 256KB 采用官方文档口径（源码中 DEFAULT_SORT_MEMORY 宏定义位置未定位）。
- 文中 EXPLAIN/trace 输出的 rows、cost、actual time 均为**示意性数值**，用于说明读法；真实值随数据量与统计信息变化。

---

## 附：一页速记

1. **优化器 = 逻辑改写 + 成本选路**：flatten_subqueries 展开子查询 → best_access_path 选访问路径 → greedy_search 选连接顺序 → create_access_paths 生成迭代器树。它选「估算最便宜」，不保证「真实最快」。
2. **统计三件套**：持久化索引统计（采样 20 页、10% 自动重算）、index dive（IN 区间 ≥200 个退回统计）、直方图（8.0、无索引列、按需更新）。过期 → 估算失真 → 计划漂移；先 ANALYZE TABLE 再考虑 hint。
3. **EXPLAIN 看 type/key/key_len/rows×filtered/Extra**；type 全序 system>const>eq_ref>ref>range>index>ALL；Using index=覆盖、Using index condition=ICP、Using filesort≠落盘、Using temporary=临时表。EXPLAIN 是估算，EXPLAIN ANALYZE（8.0.18）才真实执行。
4. **JOIN**：被驱动表有索引 → INLJ（小结果集驱动大表）；无索引 → 8.0.18 hash join（build/probe，超 join_buffer_size 落盘 chunk），8.0.20 删除 BNL 并扩展到外连接/非等值。
5. **排序**：索引有序免排序；否则 filesort（8.0 默认打包单路，max_length_for_sort_data 8.0.20 废弃）；小 LIMIT 用优先队列；8.0.21 起 prefer_ordering_index=off 可纠正「为免排序选错索引」。
6. **分组**：松散索引扫描（最左前缀+MIN/MAX）> 紧凑索引扫描 > 临时表（TempTable→mmap→InnoDB，tmp_table_size 8.0.28 起限单表 16MiB）；8.0 GROUP BY 不再隐式排序。
7. **COUNT**：count(*)=count(1) 无性能差，走最小二级索引；count(列) 数非 NULL；InnoDB 因 MVCC 无行数缓存（行数是快照属性），MyISAM 才有 O(1) 缓存；近似用 SHOW TABLE STATUS，精确高并发用计数表/Redis。
8. **深分页**：LIMIT off,n 慢在扫描+丢弃 off 行；覆盖索引取主键 → 延迟关联（回表 n 次）→ 游标 `id>last_id`（扫描 n 行，不能跳页）。
9. **子查询**：IN/EXISTS（8.0.16）→ semi-join 五策略；NOT IN/NOT EXISTS（8.0.17）→ antijoin（可 NULL 受限）；NOT IN 遇 NULL 返回空集；UNION ALL 免临时表去重。
10. **调优闭环**：慢日志/digest 找 Top SQL → EXPLAIN → EXPLAIN ANALYZE 定量偏差 → optimizer_trace 看落选原因 → 修统计/改写/索引 → 验证。hint 是冻结决策，统计修复是恢复决策能力。

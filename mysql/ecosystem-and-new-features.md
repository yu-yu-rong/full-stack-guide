# 版本演进与生态选型：8.0 新特性、8.4 LTS 与 9.x

> 一句话概括：MySQL 的版本故事已经从「几年一个大版本」变成「LTS + Innovation 双轨 + 日历版本号」——
> 本篇以官方 release notes 为证据，讲清 8.0 到底改了什么、8.4 LTS 清算了哪些历史包袱、9.x / 9.7 LTS / 26.x 在试验什么，
> 以及 MySQL vs PostgreSQL、RDS / Aurora / PolarDB / HeatWave / 分布式数据库之间怎么选；每个结论都标注版本出处与边界。

预计阅读时间：大约 105 分钟

所属主题：[MySQL 常见面试题总结](summary.md)

版本基线：本文以 MySQL 8.0 / 8.4 LTS / 9.x 官方 release notes 与 Reference Manual 为准，所有版本号、特性归属与支持周期均经 WebSearch/WebFetch 对照官方来源核实（URL 见「参考资料」，无法逐项核实的在文末单独声明）。**截至 2026 年 11 月的最新状态**：Innovation 最新版本为 **26.10**（2026-10-21 发布，已改用日历版本号 YY.M.P）；LTS 线为 **8.4.13** 与 **9.7.4**（9.7.0 于 2026-04-21 GA，是继 8.4 之后的第二个 LTS）；**8.0 已随 8.0.46（2026-04-21）EOL**，转入 Oracle Sustaining Support。注意：任务常识里「9.x 是季度 innovation、最新是 9.3」的口径已经过时，本文按核实后的事实书写。

---

## 0. 阅读路线

| 读者 | 建议阅读 | 关注点 |
| --- | --- | --- |
| 初级 / 刚接触 MySQL | 1.1 ~ 1.2、2.1、2.7、4.1 ~ 4.2、8 的 Q1/Q5/Q6 | 8.0 有哪些新东西、窗口函数/CTE 怎么写、VECTOR 是什么、版本时间线 |
| 中级 / 日常开发 | 全部，重点 2.2 ~ 2.6、3.2 ~ 3.5、4.3 ~ 4.4 | hash join / EXPLAIN ANALYZE / instant DDL / 多值索引的用法与坑，8.4 升级清单 |
| 高级 / 准备面试 | 1.3 ~ 1.4、3.1、4.2、4.6、第 5 章、第 6 章、第 8 章 | LTS/innovation 支持模型、VECTOR 的真实边界、MVCC/复制的机制级对比、Aurora 为什么快 |
| 资深 / 做技术选型 | 1.5、3.5、4.4 ~ 4.6、5.6、6.6、第 7 章 | 2026 年版本选择、MySQL vs PG 判断框架、云厂商锁定、什么时候不该用 MySQL |

目录：

1. 发布模型演进：从大版本到双轨与日历版本号
2. 8.0 新特性全景
3. 8.4 LTS：第一个 LTS 的「清算」与升级陷阱
4. 9.x Innovation、9.7 LTS 与 26.x 日历版本
5. MySQL vs PostgreSQL：机制级对比与选型
6. 云原生与分布式：RDS / Aurora / PolarDB / HeatWave / TiDB / OceanBase
7. 选型建议：什么时候用 MySQL，什么时候不该用
8. 高频追问集
9. 参考资料
附：一页速记

---

## 1. 发布模型演进：从大版本到双轨与日历版本号

### 1.1 结论

MySQL 的发布模型经历了三次转变：

1. **5.x 时代**：几年一个大版本（5.6 → 5.7），大版本之间才有新特性，patch 只修 bug；
2. **8.0 时代（2018 ~ 2023）**：continuous delivery，patch 版本也加新特性（hash join 在 8.0.18、多值索引在 8.0.17 都是「小版本大特性」），代价是行为变化不可预期；
3. **2023-07 起双轨制**：8.0.34 起转为纯 bugfix 线，新特性全部走 **Innovation 轨道**（8.1 → 8.2 → 8.3 → 9.0 → … → 9.6，季度发布），每隔若干年沉淀一个 **LTS**（8.4 → 9.7）；**2026-07 起 Innovation 改用日历版本号**（26.7 → 26.10 → 27.1 …），9.7 是最后一个顺序版本号的 release line。

官方对两条轨道的定位（mysql-releases 页原文）：「All LTS and Innovation releases include bug and security fixes and are considered production-grade quality.」——**两条轨道都是生产级质量**，区别不在「稳不稳定」，而在**支持周期与行为变化的频率**。

### 1.2 里程碑时间线（全部经官方 release notes / FAQ 核实）

| 版本 | GA 日期 | 轨道 | 里程碑 |
| --- | --- | --- | --- |
| 5.6.10 | 2013-02-05 | 大版本 | InnoDB 全文索引、Online DDL 起步、GTID 引入 |
| 5.7.9 | 2015-10-21 | 大版本 | JSON 类型、原生分区 InnoDB、sys schema、多源复制 |
| 8.0.0 | 2016-09-12 | DMR | 事务数据字典、角色、不可见索引、SET PERSIST（开发里程碑，非 GA） |
| **8.0.11** | **2018-04-19** | **8.0 GA** | 窗口函数、CTE、utf8mb4 默认、caching_sha2_password 默认（8.0.4 起） |
| 8.0.12 ~ 8.0.33 | 2018 ~ 2023 | continuous delivery | instant DDL（8.0.12）、函数索引（8.0.13）、LATERAL（8.0.14）、CHECK（8.0.16）、多值索引（8.0.17）、hash join / EXPLAIN ANALYZE（8.0.18）、redo 动态容量（8.0.30） |
| 8.0.34 | 2023-07 | **转 bugfix 线** | 官方 FAQ：「It became a bugfix series as of MySQL 8.0.34 with the introduction of the Innovation release track」 |
| **8.1.0** | **2023-07-18** | **首个 Innovation** | 双轨制起点（官方博客同日宣布） |
| 8.2.0 / 8.3.0 | 2023-10 / 2024-01-16 | Innovation | 8.3 引入 EXPLAIN FORMAT=JSON INTO、explain_json_format_version=2 |
| **8.4.0** | **2024-04-30** | **首个 LTS** | native_password 默认禁用、旧复制语法移除、大批默认参数变更 |
| 9.0.0 / 9.0.1 | 2024-07-01 / 2024-07-24 | Innovation | VECTOR 类型、JavaScript 存储程序（Enterprise）、EXPLAIN ANALYZE INTO；**9.0.0 因严重 bug 被官方撤回下载**（建表超过 8001 张后可能无法重启），官方要求直接用 9.0.1 |
| 9.1.0 ~ 9.6.0 | 2024-10-15 ~ 2026-01-20 | Innovation（季度） | 见第 4 章逐版本清单 |
| **9.7.0** | **2026-04-21** | **第二个 LTS** | 9.x 特性沉淀；超图优化器、Duality View DML、五个组件下放社区版 |
| 8.0.46 | 2026-04-21 | 8.0 终版 | **8.0 EOL**，转入 Sustaining Support |
| **26.7.0** | 2026-07（公告 2026-07-31） | Innovation（日历版本） | 首个 YY.M.P 版本；Change Stream Applier、后量子密码支持 |
| **26.10** | 2026-10（公告 2026-10-21） | Innovation | Health Monitor / WebAuthn 下放社区版、REST Service 组件化 |
| 8.4.13 / 9.7.4 | 2026-10 | LTS 维护 | 截至 2026-11 的两条 LTS 最新维护版本 |

（5.6/5.7/8.0 的 GA 日期出自官方 8.1 FAQ；8.1.0「首个 Innovation」出自同一 FAQ 与 2023-07-18 官方博客；9.0.0 撤回声明出自 9.0.0 release notes 页首警告。）

### 1.3 LTS vs Innovation：支持周期与升级路径

| 维度 | LTS | Innovation |
| --- | --- | --- |
| 定位 | 稳定特性集 + 长支持周期 | 最新特性、改进、弃用与移除 |
| 特性变化 | **系列内不增不减特性**：只有首个版本（如 8.4.0、9.7.0）可以增删特性，后续维护版只含必要修复 | 每个版本都可能加特性、改行为、移除弃用功能（官方原文：「behavior changes are also expected…This will not happen within an LTS release」） |
| 支持周期 | Oracle Lifetime Support：**5 年 Premier + 3 年 Extended** | **只支持到下一个 Innovation 发布**（官方原文：「Innovation releases are supported until the next Innovation release」） |
| 发布节奏 | 数年一个（8.4 → 9.7 → 下一个预计 28.4） | 季度，对齐 Oracle Critical Patch Update 节奏 |
| 系列内升降级 | 支持 in-place 升级与降级（数据格式不变） | 升级只能向前；**降级需要逻辑 dump/load**；9.3.0 起连同系列内降级也不支持 |
| 适合谁 | 需要长期稳定行为的生产环境 | 有高频自动化测试与 CI、能按季度升级的团队 |

**升级路径规则**（mysql-releases 页核实，面试常考）：

- LTS 之间可以升级，但**不能跳过 LTS**：8.4.x → 9.7.x 合法，8.4.x 直接跳 28.4.x 不合法；
- Innovation 不能跨大版本直接升级：8.3.0 → 9.0.0 不合法，必须先 8.3.0 → 8.4.0（LTS），再 8.4.0 → 9.0.0；
- **5.7 不能直接升 8.4**：8.4.0 release notes 明确「Upgrade MySQL 5.7 to 8.0 before proceeding to 8.4」；
- 日历版本时代引入 **compatibility lineage**（兼容谱系）概念：每个日历版本归属一个以 LTS 为锚的谱系，Innovation 只能在本谱系内升级（含收尾的 LTS），不能跨谱系；LTS 可以升入紧邻的下一个谱系，不能跳过；只有 9.7.x 能直接升入第一个日历谱系（26.7 起）。

**边界/代价**：innovation 的「生产级质量」不等于「适合长期生产」——支持窗口只有一个季度，意味着你要么持续升级（承担每次行为变化的回归成本），要么在某个版本上失去安全补丁。9.0.0 被撤回的事件说明 innovation 版本确实可能踩到严重 bug；Percona 作为最大第三方 MySQL 厂商对 9.0 ~ 9.6 七个 innovation 版本一个都没有跟进发布（社区观察，见参考资料），生产生态的用脚投票很能说明问题。

**实践/追问**：追问「innovation 和 LTS 都是生产级，为什么生产还推荐 LTS？」——期望答案：质量等级相同，但**支持周期与行为稳定性**不同；LTS 系列内冻结特性、只修 bug，升级回归成本可预期，且有 5+3 年支持窗口；innovation 每季度都可能移除弃用特性、改默认值（如 9.5 把 gtid_mode 默认改为 ON），长期停留在某个 innovation 版本等于裸奔。

### 1.4 支持周期与 EOL（2026-11 视角）

| 版本 | GA | Premier 结束 | Extended 结束 | 当前状态（2026-11） |
| --- | --- | --- | --- | --- |
| 5.7 | 2015-10 | 2020-10 | 2023-10 | Sustaining（2023-10-25 起，官方 EOL 公告） |
| 8.0 | 2018-04 | 2025-04 | 2026-04 | **Sustaining（2026-04-21 起）**，不再有新的安全补丁 |
| 8.4 LTS | 2024-04 | 2029-04 | 2032-04 | 支持中 |
| 9.7 LTS | 2026-04 | 2031-04 | 2034-04 | 支持中 |
| 26.x Innovation | 2026-07 起 | 只到下一个 Innovation | 同左 | 26.10 为当前版本 |

核实口径说明：Sustaining 起始日期（5.7 的 2023-10-25、8.0 的 2026-04-21）来自 mysql.com 官方 EOL 公告，是一手证据；Premier/Extended 的相位划分来自 Oracle Lifetime Support Policy（LTS 为 5+3 年，官方 mysql-releases 页原文），8.0 的 Premier 2025-04 / Extended 2026-04 与 8.4/9.7 的结束年份由政策 + GA 日期推得，并经 endoflife.date 等第三方跟踪器交叉核对（Oracle 逐产品日期表本轮未抓取，见文末声明）。

三个容易忽略的事实：

1. **8.0 EOL 不等于 8.0 立刻不能用**，而是 Oracle 不再发布新的 bugfix/安全补丁；此后披露的 CVE 在 8.0 上不会再被修复。官方 EOL 公告的原话是鼓励升级到「MySQL 8.4 LTS or 9.7 LTS」。
2. **云厂商有自己的延长支持**：OCI HeatWave 把 8.0 实例的关键安全补丁延长到 2027-04（之后自动升级到 8.4）；AWS RDS 的 8.0 于 2026-08-01 进入 RDS Extended Support（付费），5.7 的 RDS Extended Support 到 2029-06-30。**自建与托管的 EOL 时钟不一样**，选型时要分开算账。
3. Sustaining Support 是付费的「既有补丁可用、新补丁没有」阶段，不是免费续命。

### 1.5 版本选择建议（2026-11）

| 场景 | 建议 | 理由 |
| --- | --- | --- |
| 新建生产系统 | **9.7 LTS**（想要新特性）或 **8.4 LTS**（想要最成熟的迁移路径与生态兼容） | 两条 LTS 都在支持期；9.7 有超图优化器、Duality DML、社区版 telemetry 等增量 |
| 存量 8.0 | 尽快规划升级：保守走 8.0 → 8.4，激进走 8.0 → 8.4 → 9.7 | 8.0 已无安全补丁；8.0 → 8.4 是官方设计的主迁移路径 |
| 存量 5.7 | 5.7 → 8.0（最新）→ 8.4，不能跳级 | 官方升级路径限制 |
| 评估新特性（VECTOR、JS 存储程序、超图优化器） | innovation（26.10）或 9.7 LTS 上做 PoC | innovation 只适合有季度升级能力的团队 |
| 云托管 | 跟随云厂商 GA 节奏（RDS 已于 2026-11-18 GA 9.7） | 托管服务的版本可用性与社区 GA 有时间差 |

---

## 2. 8.0 新特性全景

8.0 是 MySQL 十年来最大的一次升级。下面按类别展开，每个特性给「结论 → 机制 → 边界/代价 → 实践/追问」；**特性 → 精确版本 → 兄弟专题**的交叉索引见 2.7。

### 2.1 SQL 层：窗口函数、CTE、LATERAL

**结论**：8.0 把 MySQL 从「只能写过程式子查询」带进了分析型 SQL 时代——窗口函数、CTE（含递归）、LATERAL 派生表三件套，让 Top-N per group、层级展开、相关派生表都能一条 SQL 搞定。三者均随 8.0 GA（8.0.11）可用；LATERAL 的精确引入版本是 **8.0.14**（release notes 原文：「A derived table now may be preceded by the LATERAL keyword…」）。

**机制与示例**：

窗口函数 = 在「与当前行相关的一组行」（窗口）上做计算，**不折叠行**（区别于 GROUP BY）：

```sql
-- 每个部门薪资前 3 名（Top-N per group 的标准写法）
SELECT * FROM (
  SELECT emp_id, dept_id, salary,
         ROW_NUMBER() OVER (PARTITION BY dept_id ORDER BY salary DESC) AS rn
  FROM employees
) t WHERE rn <= 3;

-- 累计销售额（运行合计）
SELECT order_date, amount,
       SUM(amount) OVER (ORDER BY order_date
                         ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW) AS running_total
FROM orders;
```

递归 CTE = `WITH RECURSIVE` 的「锚成员 + 递归成员」迭代，直到不动点：

```sql
-- 展开组织树：从 CEO 向下所有层级
WITH RECURSIVE org AS (
  SELECT id, name, manager_id, 1 AS depth
  FROM staff WHERE manager_id IS NULL          -- 锚成员
  UNION ALL
  SELECT s.id, s.name, s.manager_id, o.depth + 1
  FROM staff s JOIN org o ON s.manager_id = o.id  -- 递归成员
)
SELECT * FROM org;
```

LATERAL 派生表 = 允许派生表引用同一 FROM 子句中**前面表的列**，把「每行执行一次子查询」合法化：

```sql
-- 每个客户最近 3 笔订单（8.0.14+）
SELECT c.id, c.name, o.order_id, o.amount
FROM customers c
JOIN LATERAL (
  SELECT order_id, amount FROM orders
  WHERE customer_id = c.id
  ORDER BY created_at DESC LIMIT 3
) o ON TRUE;
```

**边界/代价**：

- 窗口函数在 8.0 里走临时表/排序实现，大窗口（无 PARTITION BY 的全表窗口）内存与 temp table 开销显著；`EXPLAIN ANALYZE` 里能看到 Windowing 迭代器的实际耗时；
- 递归 CTE 默认受 `cte_max_recursion_depth`（默认 1000）限制，防止死循环；递归部分在 8.0.19 才支持 LIMIT；数据有环时必须靠深度上限或业务去重兜底；
- LATERAL 是「每行一次」的执行模型，外层行数大时退化为相关子查询的开销，不能指望它比一次 hash join 快；
- 8.0 的窗口函数不支持 `FILTER`、`IGNORE NULLS` 等更晚的 SQL 标准特性（部分在后续版本补齐，如 9.4 修复 MIN() 窗口忽略 NULL 的行为）。

**实践/追问**：追问「ROW_NUMBER / RANK / DENSE_RANK 区别？」——期望答案：并列时 ROW_NUMBER 强制递增不并列，RANK 并列后跳号（1,1,3），DENSE_RANK 并列后不跳号（1,1,2）。追问「窗口函数为什么不能写在 WHERE 里？」——窗口函数在 WHERE/GROUP BY/HAVING 之后才计算，过滤窗口结果要套派生表或 CTE（9.x 引入的 QUALIFY 是预留关键字，尚未可用）。执行计划细节见 [query-optimization-and-explain.md](query-optimization-and-explain.md)。

### 2.2 优化器：hash join、EXPLAIN ANALYZE、直方图、索引新形态

**结论**：8.0 优化器的四大补强——**hash join（8.0.18）** 补上了无索引等值 join 的执行手段，**EXPLAIN ANALYZE（8.0.18）** 让「估算 vs 实际」第一次可量化，**直方图**补上了数据倾斜的统计信息，**不可见索引 / 降序索引 / 函数索引（8.0.13）** 补齐了索引管理的工程手段。

**机制**：

- **hash join**：8.0.18 release notes 原文——「A hash join requires no index for execution. In most cases, a hash join is more efficient than the block-nested loop algorithm previously used for equi-joins without indexes.」默认在「有等值条件且无可用索引」时启用；构建侧放 `join_buffer_size`，放不下就落盘做 on-disk hash join（受 `open_files_limit` 约束）。8.0.23 重写了哈希表实现进一步提升性能。**8.4 起 `hash_join` 开关不再起作用**（官方 Switchable Optimizations 页原文：「Has no effect in MySQL 8.4. Use the block_nested_loop flag, instead.」），hash join 改由 `block_nested_loop` 开关与 BNL/NO_BNL hint 控制。
- **EXPLAIN ANALYZE**：真正执行语句，在 TREE 格式上叠加每个迭代器的实际耗时、行数、循环次数（WL#4168）。它是「估算行数 vs 实际行数」偏差定位的第一工具；9.0 起支持 `FORMAT=JSON INTO @var`（需 `explain_json_format_version=2`），把计划存进变量用 JSON 函数程序化分析。
- **直方图**：`ANALYZE TABLE t UPDATE HISTOGRAM ON col WITH 64 BUCKETS;` 把列值分布存进数据字典（8.0.0 引入 `mysql.column_stats` 表），供无索引列的选择率估算；8.0.19 引入高效采样，8.4 支持 `AUTO UPDATE` 自动维护。**不会自动更新**（8.0 默认手动），数据漂移后直方图过期反而误导优化器。
- **不可见索引**（8.0.0）：`ALTER TABLE t ALTER INDEX idx INVISIBLE;` 优化器不再使用但索引照常维护——「删索引前的后悔药」，验证无查询依赖后再真删。
- **降序索引**：8.0 之前 `DESC` 被解析但忽略（实际仍是升序存储、反向扫描）；8.0 真正按降序存储，混合方向排序（`ORDER BY a ASC, b DESC`）不再需要 filesort。
- **函数索引**（8.0.13）：索引表达式值而非列值，实现上是「隐藏虚拟列 + 索引」：

```sql
CREATE INDEX idx_upper_name ON users ((UPPER(name)));   -- 注意双层括号
SELECT * FROM users WHERE UPPER(name) = 'ALICE';        -- 可命中
```

**边界/代价**：hash join 在 8.0.18 只支持 inner equi-join；**8.0.20 起「凡是原来用 BNL 的场景都用 hash join」**（release notes 原文列举：inner non-equi-joins、semijoins、antijoins、left/right outer joins），BNL 执行器被替换；on-disk hash join 的落盘文件数可能撞 `open_files_limit`；函数索引要求查询表达式与索引表达式**完全一致**（含 collation），`WHERE name = 'alice'` 不会命中 `UPPER(name)` 索引；直方图与索引统计是两套体系，有索引的列优化器优先用索引统计。

**实践/追问**：追问「EXPLAIN ANALYZE 能在生产随便跑吗？」——不能，它**真的执行语句**，大查询/写语句有真实副作用与负载，生产上先用 EXPLAIN 估算、再在低峰或只读副本上 ANALYZE。追问「为什么 8.0 升级后某条 join 变慢了？」——hash join 替代 BNL 后，若构建侧估算偏小导致落盘、或 ORDER BY + LIMIT 场景选择了 hash join 全量构建再排序，可能慢于旧计划（官方 bug#114512 就是这类案例），用 EXPLAIN ANALYZE 对比实际行数定位。详见 [query-optimization-and-explain.md](query-optimization-and-explain.md) 与 [performance-troubleshooting.md](performance-troubleshooting.md)。

### 2.3 DDL 与数据字典：instant、原子 DDL、事务数据字典

**结论**：8.0 把 DDL 从「可能留下半截状态的危险操作」变成「要么全成要么全不成」，并让加列这类高频操作秒级完成。三件事：**事务数据字典（8.0.0）**、**原子 DDL（8.0）**、**ALGORITHM=INSTANT（8.0.12）**。

**机制**：

- **事务数据字典**：元数据从 `.frm` 文件 + 非事务表搬进 InnoDB 事务表（8.0.0 release notes：「MySQL Server now incorporates a global data dictionary…in transactional tables」）。元数据变更与 DML 一样走事务、redo、MVCC，崩溃恢复不再有「表定义与数据不一致」的中间态；
- **原子 DDL**：一条 DDL 的「数据字典更新 + 存储引擎操作 + binlog 写入」绑成一个原子事务，失败整体回滚，不再出现「表删了一半」「binlog 与数据字典不一致」；
- **INSTANT**：8.0.12 起 `ALTER TABLE … ADD COLUMN, ALGORITHM=INSTANT` 只改数据字典元数据、不重建表、不拷贝数据，秒级完成；后续版本持续扩大 instant 支持的操作范围（如 8.0.29 起支持 instant DROP COLUMN 等，具体范围以对应版本 release notes 为准）。

**边界/代价**：instant 不是万能的——它只覆盖「改元数据就能表达」的操作；改列类型、加主键等仍要 INPLACE/COPY 重建。instant 加列在行格式里引入「行版本」概念，旧行按默认值补齐，频繁 instant DDL 的表会积累行版本（9.2.0 起空表加删列默认改回 INPLACE 以避免行版本递增，见第 4 章）。原子 DDL 依赖引擎支持（InnoDB 满足；MyISAM 等非事务引擎无法原子）。

**实践/追问**：追问「instant 加列为什么快？有什么限制？」——期望答案：只写数据字典不动数据行，读旧行时按字典里的默认值补齐；限制是操作类型白名单、部分行格式/加密组合不支持，且 8.0 早期 instant 列只能加在末尾（后续版本放开位置限制）。大表 DDL 的完整工程方案（gh-ost/pt-osc 与原生 online DDL 的取舍）见 [ddl-and-online-schema-change.md](ddl-and-online-schema-change.md)；数据字典与启动流程见 [architecture-and-sql-execution.md](architecture-and-sql-execution.md)。

### 2.4 安全：caching_sha2_password 默认、角色

**结论**：8.0 把默认认证插件从 `mysql_native_password` 换成 **`caching_sha2_password`（8.0.4 起默认）**，并引入**角色（8.0.0）**。前者是后续 8.4/9.0 一系列兼容性问题的源头，后者让权限管理从「逐用户 GRANT」变成「按角色批量授权」。

**机制**：caching_sha2_password 用 SHA-256 挑战-响应 + 服务端缓存加速重复认证，比 native_password 的「双重 SHA1」更安全；首次认证走完整 RSA/SSL 通道，之后命中缓存走快速路径。角色是「命名的权限集合」：`CREATE ROLE 'app_read'; GRANT SELECT ON db.* TO 'app_read'; GRANT 'app_read' TO 'alice'@'%';`，登录后 `SET ROLE` 激活（或 `activate_all_roles_on_login=ON`）。

**边界/代价**：老客户端/老驱动（不支持 CLIENT_PLUGIN_AUTH 或未实现 caching_sha2 的库）连 8.0 会报「Authentication plugin 'caching_sha2_password' cannot be loaded」——这是 8.0 升级最高频的兼容性事故；非 SSL 连接首次认证需要 RSA 公钥交换（`allowPublicKeyRetrieval=true` 之类的驱动参数）。角色默认不激活，漏了 SET ROLE 会「有权限却报无权限」。

**实践/追问**：这条线一直延伸到 8.4（默认禁用 native_password）与 9.0（彻底移除），完整时间线与迁移方案见第 3.2 节。追问「为什么 Oracle 要换默认插件？」——native_password 的 SHA1 方案已不符合现代安全基线，且无法支撑更强的密码策略与多因素认证。

### 2.5 JSON：部分更新、JSON_TABLE、多值索引

**结论**：8.0 把 JSON 从「能存」做到「能用」：**部分更新（8.0.2）** 让 JSON_SET/REPLACE/REMOVE 可以原地改、binlog 只记增量；**JSON_TABLE（8.0.4）** 把 JSON 数组展开成关系行；**多值索引（8.0.17）** 让「数组包含某元素」的查询能走索引。

**机制与示例**：

```sql
-- 多值索引：一个数据行对应多条索引记录（8.0.17+）
CREATE TABLE customers (
  id BIGINT NOT NULL AUTO_INCREMENT PRIMARY KEY,
  name VARCHAR(255),
  addresses JSON,
  INDEX idx_zip ((CAST(addresses->'$.zip' AS UNSIGNED ARRAY)))
);

-- 优化器对 MEMBER OF / JSON_CONTAINS / JSON_OVERLAPS 自动使用多值索引
SELECT * FROM customers WHERE 94507 MEMBER OF (addresses->'$.zip');

-- JSON_TABLE：把 JSON 数组当表 join（8.0.4+）
SELECT jt.*
FROM orders,
     JSON_TABLE(items, '$[*]' COLUMNS (
       sku VARCHAR(32) PATH '$.sku',
       qty INT PATH '$.qty'
     )) AS jt;
```

部分更新的触发条件苛刻：只有 `JSON_SET/JSON_REPLACE/JSON_REMOVE` 且**新值不比旧值大**（不扩容）时才可能原地更新，否则整列重写；binlog 的 `binlog_row_value_options=PARTIAL_JSON` 才记录增量。

**边界/代价**：多值索引的基数估算与普通索引不同，一个行可能对应成百上千条索引记录，写放大明显；`CAST(... AS ... ARRAY)` 的类型必须与查询值匹配；JSON 列不能直接建普通索引（要走函数索引/多值索引/生成列）。JSON 文档模型的完整取舍见 [schema-design-and-data-types.md](schema-design-and-data-types.md)。

**实践/追问**：追问「多值索引和函数索引什么关系？」——多值索引是函数索引的特例：键部分是 `CAST(... AS ... ARRAY)`，一行产生多条索引记录；普通函数索引一行一条。追问「JSON 部分更新为什么有时不生效？」——值变大、用了 JSON_MERGE 之类非白名单函数、或存储格式不支持时退化为全量重写。

### 2.6 其他：NOWAIT/SKIP LOCKED、资源组、SET PERSIST、utf8mb4、redo 动态、CHECK

| 特性 | 版本 | 一句话机制 | 边界 |
| --- | --- | --- | --- |
| `NOWAIT` / `SKIP LOCKED` | 8.0 | 锁定读（FOR UPDATE/FOR SHARE）遇锁立即报错 / 跳过被锁行 | SKIP LOCKED 结果集不确定，只适合任务队列类「抢一条算一条」场景，见 [locking-and-deadlock.md](locking-and-deadlock.md) |
| 资源组 | 8.0 | `CREATE RESOURCE GROUP` 绑定 CPU 亲和性与线程优先级，把后台/分析线程隔离到指定核 | 需要 OS 支持（Linux CAP_SYS_NICE）；只管线程调度，不管 IO/内存配额 |
| `SET PERSIST` | 8.0.0 | 改运行时变量并写入 `mysqld-auto.cnf`，重启后仍生效 | 只支持动态全局变量；`RESET PERSIST` 清除；与配置管理工具（Ansible 等）要注意双写冲突 |
| 默认字符集 utf8mb4 | 8.0 | 默认从 latin1 改为 utf8mb4，默认排序规则 utf8mb4_0900_ai_ci（UCA 9.0.0） | 老库迁移时注意 utf8（utf8mb3）与 utf8mb4 的索引长度/排序差异；9.5 引入 INTERPRET_UTF8_AS_UTF8MB4 模式处理别名 |
| redo 动态容量 | 8.0.30 | `innodb_redo_log_capacity` 运行时可调，替代 innodb_log_file_size × innodb_log_files_in_group | 旧参数 8.0.30 弃用、9.3 移除；调大提升写吞吐但拉长崩溃恢复，见 [redo-undo-and-binlog.md](redo-undo-and-binlog.md) |
| CHECK 约束 | 8.0.16 | 真正执行（之前版本解析后忽略），支持表级/列级 | 不能引用其他行/子查询/存储函数；违反即报错，存量脏数据要先清洗 |

### 2.7 特性 → 版本 → 专题交叉索引

| 特性 | 精确版本（核实来源） | 深入专题 |
| --- | --- | --- |
| 窗口函数 / CTE（含递归） | 8.0（GA 8.0.11；nutshell） | [query-optimization-and-explain.md](query-optimization-and-explain.md) |
| LATERAL 派生表 | 8.0.14（news-8-0-14） | [architecture-and-sql-execution.md](architecture-and-sql-execution.md) |
| hash join | 8.0.18（news-8-0-18），8.0.20 扩展至非等值/外连接，8.0.23 重写 | [query-optimization-and-explain.md](query-optimization-and-explain.md) |
| EXPLAIN ANALYZE | 8.0.18（news-8-0-18） | [query-optimization-and-explain.md](query-optimization-and-explain.md) |
| 直方图 | 8.0（column_stats 8.0.0；8.0.19 高效采样；8.4 AUTO UPDATE） | [query-optimization-and-explain.md](query-optimization-and-explain.md) |
| 不可见索引 / 降序索引 | 8.0.0（news-8-0-0）/ 8.0（nutshell） | [index-and-bplus-tree.md](index-and-bplus-tree.md) |
| 函数索引 | 8.0.13（news-8-0-13） | [index-and-bplus-tree.md](index-and-bplus-tree.md) |
| 多值索引 | 8.0.17（news-8-0-17） | [schema-design-and-data-types.md](schema-design-and-data-types.md) |
| instant DDL | 8.0.12（nutshell） | [ddl-and-online-schema-change.md](ddl-and-online-schema-change.md) |
| 原子 DDL / 事务数据字典 | 8.0 / 8.0.0（nutshell、news-8-0-0） | [architecture-and-sql-execution.md](architecture-and-sql-execution.md) |
| caching_sha2_password 默认 | 8.0.4（news-8-0-4） | 本文 3.2 |
| 角色 | 8.0.0（news-8-0-0） | 本文 2.4 |
| JSON 部分更新 / JSON_TABLE | 8.0.2 / 8.0.4（nutshell） | [schema-design-and-data-types.md](schema-design-and-data-types.md) |
| NOWAIT / SKIP LOCKED | 8.0（nutshell） | [locking-and-deadlock.md](locking-and-deadlock.md) |
| 资源组 / SET PERSIST | 8.0（nutshell）/ 8.0.0（news-8-0-0） | [performance-troubleshooting.md](performance-troubleshooting.md) |
| 默认 utf8mb4 | 8.0（nutshell） | [schema-design-and-data-types.md](schema-design-and-data-types.md) |
| redo 动态容量 | 8.0.30（nutshell） | [redo-undo-and-binlog.md](redo-undo-and-binlog.md) |
| CHECK 约束 | 8.0.16（news-8-0-16） | [schema-design-and-data-types.md](schema-design-and-data-types.md) |

---

## 3. 8.4 LTS：第一个 LTS 的「清算」与升级陷阱

### 3.1 结论

8.4.0（2024-04-30）作为第一个 LTS，干的事是「**冻结特性 + 清算弃用**」：把 8.0 时代标记 deprecated 的东西批量移除，把默认参数调到「现代硬件」的合理值，然后承诺系列内不再变。所以 8.0 → 8.4 的升级风险主要不是新功能，而是**你一直在用的旧东西突然没了**。

### 3.2 认证：mysql_native_password 默认禁用（可启用），9.0 彻底移除

8.4.0 release notes 原文：「The deprecated mysql_native_password authentication plugin is now disabled by default. It can be enabled by starting MySQL with the new --mysql-native-password=ON server option, or by adding mysql_native_password=ON to the [mysqld] section.」

完整时间线（全部核实）：

| 版本 | 状态 |
| --- | --- |
| 8.0.4 | caching_sha2_password 成为默认插件 |
| 8.0.34 | mysql_native_password 标记 deprecated |
| 8.4.0 | **默认禁用**，可用 `--mysql-native-password=ON` 启用；`default_authentication_plugin` 变量移除，改用 `authentication_policy` |
| 9.0.0 | **彻底移除**服务端插件；服务器拒绝无 CLIENT_PLUGIN_AUTH 能力的老客户端的 mysql_native 认证请求；客户端侧保留为可动态加载插件 |

**边界/代价**：8.4 上「启用开关」只是过渡手段——账号若仍是 native_password，升到 9.x 前必须 `ALTER USER … IDENTIFIED WITH caching_sha2_password BY …` 迁移，否则 9.0 起直接连不上。老驱动（PHP 旧版 mysqlnd、老 Connector/J 等）要先升级驱动再升服务端。`authentication_policy` 的语法在 8.4 也变了（随 default_authentication_plugin 移除），多因素认证配置要重查。

**实践/追问**：追问「8.4 升级后应用连不上，怎么排查？」——期望答案：先看报错是不是认证插件类；`SELECT user, host, plugin FROM mysql.user` 清点 native_password 账号；短期 `--mysql-native-password=ON` 兜底，长期迁移账号到 caching_sha2_password 并升级驱动；把「插件清点」写进升级 checklist。

### 3.3 复制术语清算：slave → replica、master → source

8.4 把 8.0 后期弃用的旧复制语法**全部移除，使用即语法错误**（不是警告）。对照表（8.4 nutshell 核实）：

| 移除（8.4 起报错） | 替代 |
| --- | --- |
| `CHANGE MASTER TO` | `CHANGE REPLICATION SOURCE TO` |
| `START SLAVE` / `STOP SLAVE` | `START REPLICA` / `STOP REPLICA` |
| `SHOW SLAVE STATUS` | `SHOW REPLICA STATUS` |
| `SHOW SLAVE HOSTS` | `SHOW REPLICAS` |
| `RESET SLAVE` | `RESET REPLICA` |
| `RESET MASTER` | `RESET BINARY LOGS AND GTIDS` |
| `SHOW MASTER STATUS` | `SHOW BINARY LOG STATUS` |
| `PURGE MASTER LOGS` / `SHOW MASTER LOGS` | `PURGE BINARY LOGS` / `SHOW BINARY LOGS` |
| `MASTER_HOST` / `MASTER_LOG_FILE` 等选项 | `SOURCE_HOST` / `SOURCE_LOG_FILE` 等 |
| 状态变量 `Com_slave_start`、`Com_show_slave_status` 等 | `Com_replica_start`、`Com_show_replica_status` 等 |

同时移除的还有 `--master-info-repository` / `--relay-log-info-repository`（崩溃安全复制早已默认 TABLE）、`transaction_write_set_extraction`、`binlog_transaction_dependency_tracking`（8.4 起 writeset 恒开）等。**运维脚本、监控采集（SHOW SLAVE STATUS 的 Seconds_Behind_Master）、高可用组件（MHA/Orchestrator 旧版）是重灾区**——升级前全文检索代码库里的 SLAVE/MASTER 关键字。复制机制本身见 [replication-and-high-availability.md](replication-and-high-availability.md)。

### 3.4 默认参数变化：为现代硬件重调

8.4 改了一批 InnoDB/服务器默认值（8.4 nutshell Table 1.1 核实，挑影响最大的）：

| 参数 | 8.0 默认 | 8.4 默认 | 影响 |
| --- | --- | --- | --- |
| `innodb_adaptive_hash_index` | ON | **OFF** | AHI 在高并发点查外的场景常是锁竞争源，官方选择默认关闭 |
| `innodb_change_buffering` | all | **none** | 现代 SSD 下二级索引随机写不再需要 change buffer 缓冲（注意：9.5 innovation 又把默认改回 ALL——innovation 行为变化的活例子） |
| `innodb_io_capacity` / `_max` | 200 / 2×（min 2000） | **10000** / 2× | 按 SSD 能力重设刷脏节奏 |
| `innodb_flush_method`（Linux） | fsync | **O_DIRECT**（支持时） | 绕过 OS page cache，避免双缓存 |
| `innodb_log_buffer_size` | 16 MiB | **64 MiB** | 大事务减少 log buffer 刷盘 |
| `innodb_buffer_pool_instances` | 8（<1GiB 时 1） | 按池大小与 CPU 数自适应（1 ~ 64） | 小实例不再浪费 8 个实例的固定开销 |
| `innodb_doublewrite_files` / `_pages` | 实例数×2 / 4 | **2 / 128** | doublewrite 与实例数解耦 |
| `innodb_numa_interleave` | OFF | **ON** | 多路 NUMA 机器内存均衡 |
| `temptable_max_ram` | 1 GiB | **总内存 3%（1 ~ 4 GiB）** | 内部临时表内存随机器规格伸缩 |
| `group_replication_consistency` | EVENTUAL | **BEFORE_ON_PRIMARY_FAILOVER** | GR 故障切换后新主先追平再服务，强一致默认 |
| `group_replication_exit_state_action` | READ_ONLY | **OFFLINE_MODE** | 被逐出的成员不再以只读身份继续服务 |
| `SOURCE_RETRY_COUNT` | 86400 | **10** | 默认 60s×10 次重连后放弃（配合故障转移） |

**边界/代价**：这些默认值只对**新初始化实例**生效；原地升级保留旧值（mysqld-auto.cnf / my.cnf 里的显式配置优先）。所以「升级到 8.4 性能变了」要先分清是默认值变化还是显式配置——用 `performance_schema.variables_info` 查每个变量的来源。buffer pool 相关机制见 [buffer-pool-and-memory.md](buffer-pool-and-memory.md)。

### 3.5 其他移除与升级 checklist

8.4 还移除了（nutshell 核实）：`expire_logs_days`（用 `binlog_expire_logs_seconds`）、`FLUSH HOSTS`（用 TRUNCATE performance_schema.host_cache）、`mysqlpump`（用 mysqldump / MySQL Shell dump）、`mysql_upgrade`（8.0.16 起服务器自动升级）、`mysql_ssl_rsa_setup`（服务器自动生成）、`keyring_file` 等插件（迁移到 component_keyring_file）、`SET_USER_ID` 权限（拆成 SET_ANY_DEFINER / ALLOW_NONEXISTENT_DEFINER）、`--skip-innodb`（InnoDB 不可禁用）。

**升级 checklist（8.0 → 8.4）**：

1. **FLOAT/DOUBLE 列带 AUTO_INCREMENT 的表必须先改**——8.4 升级会直接失败（nutshell 明确「you must fix…Otherwise, the upgrade fails」）；
2. 分区键里的索引前缀（index prefix）不再允许，先清理；
3. 全文检索代码库/脚本里的旧复制语法、`expire_logs_days`、`mysqlpump`、keyring_file；
4. 清点 native_password 账号与老驱动（3.2）；
5. 弱 TLS cipher 不再允许，检查 ssl_cipher 配置；
6. 5.7 不能直接升 8.4，先到 8.0 最新；
7. 升级前备份 + 在测试环境跑 `--upgrade=FORCE` 与业务回归；8.0 → 8.4 不支持降级，回退只能靠备份（见 [backup-and-recovery.md](backup-and-recovery.md)）。

**实践/追问**：追问「LTS 系列内为什么可以放心小版本升级？」——官方承诺系列内不增删特性、数据格式不变，8.4.x 之间支持 in-place 升降级；变化只在 bugfix 与安全补丁。追问「8.4 和 9.7 两个 LTS 怎么选？」——见 1.5 与第 8 章 Q2。

---

## 4. 9.x Innovation、9.7 LTS 与 26.x 日历版本

### 4.1 9.0：VECTOR、JavaScript 存储程序、EXPLAIN ANALYZE INTO

9.0.0（2024-07-01）是 9.x 的起点，四件大事（release notes 核实）：

1. **VECTOR 列类型**：InnoDB 表可存向量（4 字节单精度浮点数组），默认 2048 维、上限 16383 维；配套 `STRING_TO_VECTOR()/TO_VECTOR()`、`VECTOR_TO_STRING()/FROM_VECTOR()`、`VECTOR_DIM()`；
2. **JavaScript 存储程序（仅 Enterprise Edition）**：MLE（Multilingual Engine）组件基于 GraalVM，`CREATE FUNCTION … LANGUAGE JAVASCRIPT AS $$…$$`，ECMAScript 2023、强制 strict mode；
3. **EXPLAIN ANALYZE FORMAT=JSON INTO @var**：把实际执行计划存进用户变量做程序化分析（需 explain_json_format_version=2，该变量 8.3.0 引入）；
4. **mysql_native_password 服务端彻底移除**（3.2 的时间线终点）。

一个值得记住的细节：**9.0.0 被官方撤回下载**——release notes 页首警告：建表数量极大（8001+）后服务器可能无法重启，要求直接使用 9.0.1。这是「innovation 版本生产风险」最直接的官方证据。

### 4.2 VECTOR 的机制与真实边界（本篇最重要的纠偏）

**结论**：社区版 MySQL 9.x 的 VECTOR 是「**只能存、不能算、没有向量索引**」的类型；距离函数 `DISTANCE()` **只在 HeatWave MySQL on OCI（及 MySQL AI）提供，不在 Community/Commercial 发行版里**。面试里说「MySQL 9.0 支持向量相似度搜索」是不准确的。

官方 9.0 Reference Manual「Vector Functions」页原文：「**DISTANCE() is available only for users of HeatWave MySQL on OCI; it is not included in MySQL Commercial or Community distributions.**」MySQL 官方 bug#120408（Verified 状态的功能请求）也确认：截至 9.7.0，DISTANCE()、向量索引（HNSW/ScaNN）、KNN/ANN 搜索在社区版均不可用。

```sql
-- 社区版 9.x 能做的：存储与转换
CREATE TABLE embeddings (
  id INT PRIMARY KEY,
  content TEXT,
  vec VECTOR(768)                      -- 9.0+，InnoDB only
);
INSERT INTO embeddings VALUES (1, 'hello', TO_VECTOR('[0.1, 0.2, /* …768 维… */]'));
SELECT id, VECTOR_DIM(vec) FROM embeddings;   -- 768

-- 社区版做不到的（截至 26.10 文档口径）：
-- SELECT id FROM embeddings ORDER BY DISTANCE(vec, ?, 'COSINE') LIMIT 10;
-- DISTANCE() 不存在；也没有任何向量索引可建

-- HeatWave on OCI 上才可以：
SELECT id FROM embeddings
ORDER BY DISTANCE(vec, TO_VECTOR('[…]'), 'COSINE') LIMIT 10;
-- 距离度量支持 COSINE / DOT / EUCLIDEAN；HeatWave 另有自动向量索引（9.5 起相关变量）
```

**机制**：VECTOR 在 InnoDB 里以二进制串存储（每维 4 字节 float32），本质是带类型约束的 BLOB 变体；类型系统层面禁止它参与绝大多数运算。

**边界/代价**（9.0/9.7 手册核实）：

- VECTOR 列**不能做任何键**（主键/外键/唯一键/分区键），不能做直方图源；
- 只能与另一个 VECTOR 做**相等比较**，不能与其他类型比较，不能大小比较；
- 数值/时间/全文/XML/位/JSON 函数都不接受 VECTOR；聚合与窗口函数除 COUNT[DISTINCT] 外都不支持；
- 仅 InnoDB 支持，NDB 不支持；9.0 的 MLE 不支持 VECTOR（9.1 起 JS 存储程序才支持）；
- 没有 ANN 索引意味着：即便应用层自己算距离，也只能全表扫描 + 应用侧排序，规模上不去。

**实践/追问**：追问「那 MySQL 生态做 RAG/向量检索有哪些路？」——期望答案：① HeatWave（DISTANCE + 向量索引 + GenAI，Oracle 云锁定）；② 外部向量库（Milvus/pgvector 等）+ MySQL 存业务数据；③ 兼容 MySQL 协议的分布式数据库（TiDB 的向量索引在 TiFlash 上，beta）；④ MariaDB 11.7+ 原生 VECTOR INDEX（mHNSW，另一条分支）；⑤ 应用层算距离（只适合小候选集）。追问「为什么 Oracle 把 DISTANCE 留在 HeatWave？」——商业策略：存储类型开源引流，计算与索引能力留在云服务，这与 JS 存储程序仅 Enterprise 是同一逻辑。

### 4.3 9.1 ~ 9.6 逐版本亮点（release notes 核实）

| 版本（GA 日期） | 亮点 | 移除/行为变化 |
| --- | --- | --- |
| 9.1.0（2024-10-15） | JS 存储程序支持 VECTOR；MLE 遥测指标；JS 结果集可迭代 | keyring 组件移除 AES ECB |
| 9.2.0（2025-01-21） | `CREATE/DROP/SHOW CREATE LIBRARY`（JS 库复用）；JS 事务 API（START TRANSACTION/COMMIT/ROLLBACK/savepoint）；ENUM/SET 参数；EXPLAIN JSON v2 增加 lookup_references | **FLUSH PRIVILEGES 弃用**；Version Tokens 弃用；空表加删列默认改 INPLACE（不再递增行版本） |
| 9.3.0（2025-04-15） | JS 支持 DECIMAL/NUMERIC（默认转 String 保精度）；动态 import；`mysqldump --users`（导出 CREATE USER/GRANT）；InnoDB 容器感知资源默认值 | **replica_parallel_workers 最小值 1（不能设 0）**；移除 innodb_log_file_size / innodb_log_files_in_group / innodb_undo_tablespaces；**innovation 系列内也不允许降级** |
| 9.4.0（2025-07-22） | **JSON Duality Views**（关系表 ↔ JSON 文档双向映射，社区版只读、DML 仅 Enterprise）；JS 支持 WebAssembly 库（CREATE LIBRARY … LANGUAGE WASM）；ECMAScript 2024；`server_memory` 变量 | back_log 默认 10000；mysql 客户端命令默认禁用（--commands 开启）；MD5()/SHA1() 弃用；temptable_use_mmap 移除 |
| 9.5.0（2025-10-21） | INTERPRET_UTF8_AS_UTF8MB4 SQL 模式；activate_mandatory_roles；mysqldm 诊断工具（Enterprise） | **explain_format 默认 TREE、explain_json_format_version 默认 2**；**gtid_mode 默认 ON**；复制连接默认加密（SOURCE_SSL=1、GR ssl REQUIRED）；innodb_change_buffering 默认改回 ALL；移除 semisync_master/slave 旧插件、replica_parallel_type |
| 9.6.0（2026-01-20） | **外键与级联从 InnoDB 上移到 SQL 层**（innodb_native_foreign_keys 可切回）；Duality View 表级 DML 标签（NO INSERT/NO UPDATE/NO DELETE）；container_aware 启动项；GTID 集合新数据结构 | **MD5()/SHA1() 移到 classic_hashing 组件，默认不再可用**；负数年份一律报错 |

两个值得展开的点：

- **JSON Duality Views**：把关系表暴露成 JSON 文档视图，应用按文档读写、底层仍是规范化关系存储（带 `_metadata.etag` 做乐观并发控制）。它回答的是「MySQL 能不能兼顾文档模型与关系模型」——9.4 引入时社区版只能 DDL+读，**9.7 起社区版支持完整 DML**（见 4.4）。这是 MySQL 对 MongoDB 式文档需求的一次正面回应，但边界是：文档结构仍受关系 schema 约束，不是自由 schema。
- **外键上移 SQL 层（9.6）**：为后续引擎无关的约束处理铺路，官方称完全向后兼容；但这类「机制搬家」正是 innovation 轨道行为变化风险的例子——LTS 系列内不会发生。

### 4.4 9.7 LTS（2026-04-21）：社区版的大扩容

9.7.0 是 9.0 ~ 9.6 七个 innovation 的沉淀，也是**社区版能力扩张最大的一次 LTS**（release notes 与官方博客核实）：

| 下放社区版的能力 | 说明 |
| --- | --- |
| **Hypergraph Optimizer** | 基于 DPhyp 动态规划的新优化器，支持 bushy join 树、按代价选 hash/nested-loop；`SET optimizer_switch='hypergraph_optimizer=on'` 启用，**默认关闭**，支持 session/global/persist/语句级 SET_VAR hint |
| **JSON Duality Views DML** | 社区版可 INSERT/UPDATE/DELETE duality view，并支持自增列传播 |
| Replication Applier Metrics 组件 | 多线程复制的延迟/吞吐/队列可观测 |
| GR Flow Control Statistics 组件 | 组复制流控（限流）可见性 |
| GR Resource Manager 组件 | 按延迟/内存阈值自动驱逐落后成员 |
| GR Primary Election 组件 | 故障切换优先选最新成员 |
| Telemetry 组件 | OpenTelemetry/OTLP 的 logs/metrics/traces 导出 |
| Profile-Guided Optimization（PGO） | 编译期优化：用运行时剖面数据指导编译，GA 官方博客将其列为社区版能力；9.7 release notes 另载 SLE/openSUSE/Fedora 的 RPM 构建支持 `--define=with_pgo 1` |

Enterprise 侧新增 **Dynamic Data Masking**（动态脱敏）。另有 PBKDF2 存储格式加入 caching_sha2_password、`replica_allow_higher_version_source` 跨版本复制变量等（第三方整理，官方 release notes 可查）。

**边界/代价**：超图优化器**不是默认路径**——经典优化器在 OLTP 短查询上规划开销更低，超图的优势在多表 join 的分析型查询；社区实践建议按语句用 `SET_VAR` hint 灰度，而不是全局打开。9.7 作为 LTS 同样有「首个版本清算」：升级前照例检查弃用项（如 9.6 起 MD5/SHA1 需要 classic_hashing 组件）。

**实践/追问**：追问「超图优化器和经典优化器什么区别？」——期望答案：经典优化器是左深树 + 贪心/有限枚举，join 顺序搜索空间受限；超图优化器把查询建模为超图，用 DPhyp 动态规划枚举 bushy 计划、按代价选择 join 算法并传播有趣序，复杂 join 的计划质量上限更高，代价是规划时间更长。它此前长期只在 HeatWave/Enterprise 提供，9.7 才进入社区版（官方博客与 release notes 口径）。

### 4.5 26.7 / 26.10：日历版本时代

2026-06 官方博客宣布版本号改革：**YY.M.P**（年.月.补丁），季度节奏对齐 Oracle CPU；LTS 的 YY.M 前缀在支持周期内固定。26.7.0（2026-07）是首个日历版本，26.10（2026-10-21 公告）是当前最新 innovation。已核实的亮点：

| 版本 | 亮点（官方博客口径） |
| --- | --- |
| 26.7.0 | **Change Stream Applier**（多线程复制 SQL 应用器的新实现）；后量子密码（PQC）支持；9.7 引入的 Dynamic Data Masking 同步可用（Enterprise） |
| 26.10 | **Health Monitor 组件下放社区版**（磁盘/内存/CPU 监控与磁盘预测，走 Performance Schema）；**WebAuthn 认证下放社区版**（FIDO 无密码/多因素）；**MySQL REST Service 组件化**（不再需要独立 Router 进程）；EXPLAIN TREE/JSON v2 显示分区裁剪结果；Duality View 表级/列级 CHECK 与 UPDATE 控制 |

**边界/代价**：日历版本号只表达「何时发布」，**不表达轨道与升级兼容性**——官方明确「A calendar version does not determine whether a release is an Innovation or LTS release」，升级要看 compatibility lineage（1.3）。下一个 LTS 按官方示例是 **28.4**（2028-04）。对工具链的影响：版本号解析（监控、驱动兼容性判断、`VERSION()` 比较逻辑）要适配两段式 YY.M，按字符串比大小的旧逻辑会出错。

### 4.6 Innovation 的使用边界（小结）

1. 支持窗口只有一个季度，停留即失去补丁；
2. 行为变化是常态：9.5 改 gtid_mode/explain 默认值、9.6 把 MD5/SHA1 移出默认函数集，任何一次升级都可能破坏脚本与工具；
3. 9.0.0 撤回事件说明严重 bug 风险真实存在；
4. 降级受限（9.3 起系列内也不可降级），回退预案只能靠逻辑备份；
5. 生态跟进慢：Percona 未发布任何 9.0 ~ 9.6 版本（社区观察），主流云厂商把 innovation 放在 Preview 环境（RDS 口径）。

**实践/追问**：追问「什么团队适合跟 innovation？」——期望答案：有完善自动化回归、能按季度滚动升级、且确实需要某个新特性（如评估 VECTOR/超图）的团队；否则用 LTS，在 LTS 上按需开启新能力（如 9.7 的超图 hint）。

---

## 5. MySQL vs PostgreSQL：机制级对比与选型

这一章不做「谁更好」的站队，只把**机制差异 → 工程后果**讲清楚。MySQL 侧机制详见兄弟专题；PG 侧为机制级通行口径（未对 PG 具体版本特性逐项核实，见文末声明）。

### 5.1 MVCC：undo 版本链 vs 元组多版本 + vacuum

**结论**：两者都实现 MVCC，但旧版本放哪、谁清理，决定了各自的运维痛点。

| 维度 | MySQL/InnoDB | PostgreSQL |
| --- | --- | --- |
| 旧版本存哪 | **undo log 版本链**：行原地更新，旧版本进 undo，读沿版本链回溯 | **表内多版本元组**：UPDATE 写新元组（新 xmin/xmax），旧元组留在堆里 |
| 清理机制 | purge 线程异步清理 undo 与 delete-marked 记录 | **VACUUM**（autovacuum）回收死元组、冻结 xmin 防回卷 |
| 典型痛点 | 长事务撑大 undo（history list 膨胀）、purge 滞后 | 表膨胀（bloat）、autovacuum 调优、事务 ID 回卷（wraparound）风险 |
| 索引影响 | 二级索引不存版本信息，回表判断可见性 | 索引指向元组，HOT 更新可免索引更新；非 HOT 更新所有索引都要写新条目 |
| 写放大特征 | 更新密集时 undo 写 + purge 读 | 更新密集时堆膨胀 + vacuum IO + 索引写放大 |

InnoDB 侧细节见 [mvcc-and-readview.md](mvcc-and-readview.md) 与 [transaction-and-isolation.md](transaction-and-isolation.md)。**工程后果**：PG 的 UPDATE -heavy 负载必须把 autovacuum 当一等公民运维；MySQL 的长事务治理（undo 膨胀）是等价命题。面试说「PG 需要 vacuum 而 MySQL 不需要清理」是错的——MySQL 的 purge 就是它的 vacuum。

### 5.2 索引与存储组织

| 维度 | MySQL/InnoDB | PostgreSQL |
| --- | --- | --- |
| 表组织 | **索引组织表**（聚簇索引即数据，主键即行地址） | **堆表**（元组无序存放，索引存 ctid 指针） |
| 索引类型 | B+ 树为主，R-tree（空间）、FULLTEXT、HASH（内存引擎/自适应） | B-tree、**GIN**（倒排，JSON/数组/全文）、**GiST**（通用搜索树，几何/范围）、**BRIN**（块级稀疏，时序大表）、SP-GiST、Hash |
| 二级索引 | 叶子存主键值，回表两次 B+ 树 | 索引存 ctid，一次堆访问（但要考虑可见性） |
| 覆盖索引 | INCLUDE 不支持（8.0），靠联合索引 | INCLUDE 支持非键列覆盖 |
| 扩展性 | 索引类型固定，插件生态弱 | 扩展框架（pgvector、PostGIS、pg_trgm 等）可加索引类型/算子 |

**工程后果**：主键宽/随机主键的代价在 InnoDB 被放大（所有二级索引都背主键）；PG 的 GIN/BRIN 让 JSON 检索、时序范围扫描有原生低成本路径，MySQL 对应场景要靠多值索引/分区+裁剪模拟。详见 [index-and-bplus-tree.md](index-and-bplus-tree.md) 与 [innodb-storage-structure.md](innodb-storage-structure.md)。

### 5.3 复制：binlog 逻辑 vs WAL 物理流复制

| 维度 | MySQL | PostgreSQL |
| --- | --- | --- |
| 日志性质 | **binlog 逻辑日志**（行事件/语句），与引擎 redo 分离 | **WAL 物理日志**（块级变更），复制与恢复共用 |
| 流复制 | 异步/半同步（插件）/组复制（MGR，Paxos 变体） | 物理流复制（默认异步，可同步提交）；逻辑复制（发布/订阅，PG10+） |
| 副本可读 | 可读，但逻辑回放有延迟与一致性坑 | 物理副本字节级一致，可读（hot standby） |
| 异构/部分复制 | binlog 天然适合 CDC（Canal/Debezium）、跨版本/跨引擎 | 逻辑复制支持表级/跨版本，但 DDL 不复制等限制 |
| 故障转移 | MGR 自动选主；或 Orchestrator/MHA 等外部组件 | Patroni/repmgr 等外部组件（内核无自动选主） |

**工程后果**：MySQL 的 binlog 生态（CDC、异构同步、审计）是它的护城河之一；PG 物理复制的副本一致性更强但跨版本/异构灵活性差。MySQL 侧详见 [replication-and-high-availability.md](replication-and-high-availability.md) 与 [redo-undo-and-binlog.md](redo-undo-and-binlog.md)。

### 5.4 JSON、全文、GIS 与扩展性

- **JSON**：MySQL 有二进制 JSON + 函数索引 + 多值索引 + JSON_TABLE + Duality Views（9.4+）；PG 有 jsonb + GIN 索引 + 丰富的 jsonpath 操作。两者都「能用」，PG 的索引路径（GIN）更通用，MySQL 的多值索引在数组包含查询上更专一；Duality Views 是 MySQL 独有的「关系↔文档」桥。
- **全文检索**：MySQL InnoDB FULLTEXT（ngram 支持中文）能力基础；PG 原生 tsvector/tsquery + GIN，或 pg_trgm 模糊匹配，工程上普遍更强；重度搜索两者都建议外接 Elasticsearch 类系统。
- **GIS**：MySQL 有空间类型/R-tree/SRS 支持；PG + PostGIS 是事实标准，功能深度差距明显。
- **扩展性**：PG 的 extension 机制允许第三方加类型/索引/函数（pgvector 就是例子）；MySQL 的插件 API 在 9.4 起被弃用、转向组件（component）机制，但组件能力边界窄得多——**MySQL 生态的「新能力」基本只能等 Oracle 官方版本**，这是 VECTOR 只有存储没有 DISTANCE 的结构性原因。

### 5.5 License、生态与人才

| 维度 | MySQL | PostgreSQL |
| --- | --- | --- |
| License | 社区版 **GPLv2**（Oracle 同时提供商业许可；GPL 对分发集成有传染性约束，SaaS 使用通常无碍） | **PostgreSQL License**（类 MIT/BSD，极宽松，无传染性） |
| 治理 | Oracle 单一公司主导（2026-06 发布社区治理模型试图改善）；社区有 Percona/MariaDB 等分支与 fork 动向 | 社区自治（PGDG），无单一公司控制 |
| 云生态 | RDS/Aurora/PolarDB/HeatWave 等极丰富，托管选择多 | RDS/Aurora PG/AlloyDB/Supabase/Neon 等同样丰富 |
| 人才与存量 | 互联网存量巨大，中文资料与 DBA 供给充足 | 增长快，复杂场景（GIS/分析/扩展）人才相对稀缺 |
| 分支风险 | MariaDB 已显著分叉（协议/特性不再完全兼容）；Percona 保持兼容 | 分支基本保持上游兼容 |

**边界/代价**：GPL 不是「不能商用」，而是分发衍生作品时的开源义务；嵌入式/闭源分发场景要评估 Oracle 商业许可或换 PG。Oracle 主导带来的路线图不确定性（社区对 MySQL 投入的担忧在 9.7 发布期被广泛讨论，InfoQ 等媒体报道）是选型时应当计入的长期风险。

### 5.6 选型判断

| 你的负载/约束 | 倾向 | 理由 |
| --- | --- | --- |
| 互联网 OLTP、读多写多、分库分表/ CDC 生态 | MySQL | 存量生态、binlog CDC、托管选择、人才供给 |
| 复杂 SQL/GIS/JSON 检索/自定义索引/扩展 | PostgreSQL | GIN/GiST/BRIN、PostGIS、extension 框架 |
| 更新密集 + 强一致副本读 | PostgreSQL（或 MySQL 但治理长事务） | 物理复制一致性 vs undo 膨胀治理成本 |
| 闭源分发/嵌入式 | PostgreSQL | license 宽松 |
| 团队只有 MySQL 经验、负载不极端 | MySQL | 迁移成本 > 机制差异收益 |
| 需要向量检索 | PG + pgvector（或 HeatWave/MariaDB/专用向量库） | 社区版 MySQL 无 DISTANCE/向量索引（4.2） |

**实践/追问**：追问「MySQL 和 PG 的 MVCC 区别一句话？」——期望答案：InnoDB 旧版本在 undo 链、purge 清理；PG 旧版本是表内死元组、vacuum 清理；前者痛在长事务 undo 膨胀，后者痛在表膨胀与 autovacuum/回卷。追问「为什么 PG 适合复杂查询？」——优化器（遗传算法 GEQO、更完整的 join 搜索）+ 索引类型多样 + 扩展生态，而非单点性能。

---

## 6. 云原生与分布式：RDS / Aurora / PolarDB / HeatWave / TiDB / OceanBase

### 6.1 托管 RDS：把运维外包，把锁定留下

**结论**：RDS（AWS/阿里云/OCI 等）本质是「托管的社区版 MySQL + 自动化运维（备份/补丁/监控/故障转移）」，内核仍是 MySQL，能力边界与社区版一致。它的价值是把 DBA 的重复劳动产品化；代价是**版本节奏与云厂商绑定**（如 RDS 的 8.0 Extended Support 是付费项、innovation 只进 Preview 环境）、参数与权限受限（无 SUPER、部分插件不可装）。

**边界**：托管不改变 MySQL 的机制短板——分析能力、单机写上限、VECTOR 只有存储，这些在 RDS 上同样存在。跨云迁移时 binlog/GTID 兼容性是主要工程问题。

### 6.2 Aurora：log is the database

**结论**：Aurora 的核心不是「更快的 MySQL」，而是**把 redo 处理下推到分布式存储层**——计算节点只写 redo log 记录，数据页由存储节点异步生成。官方 SIGMOD'17 论文与 AWS 技术演讲的口径：「The log is the database」。

**机制**（论文与 AWS 官方材料核实）：

- 计算层（MySQL 兼容引擎）**只把 redo log 记录发到网络**，不做 checkpoint/脏页驱逐/doublewrite 的全页写——传统 MySQL 一次逻辑写产生的多次 IO（redo、数据页、doublewrite、binlog）被压缩，AWS 宣称网络 IO 降一个数量级；
- 存储层按 **10 GB segment** 切分，每个 segment 复制 **6 份、跨 3 个 AZ、每 AZ 2 份**；**写仲裁 4/6、读仲裁 3/6**（V=6, Vw=4, Vr=3，满足 Vr+Vw>V 与 Vw>V/2）；
- 这个配置的设计目标是 **AZ+1 容错**：丢一个 AZ 仍可写（剩 4 份），丢一个 AZ + 一个节点仍可读/修复（剩 3 份）——3 副本 2/3 仲裁在「AZ 故障 + 任一独立故障」的相关性故障下会丢仲裁，这是 6 副本的理由；
- 存储节点持续异步 apply redo、gossip 补洞、后台合并页版本、持续备份到 S3——**崩溃恢复不需要在计算节点重放日志**，故障转移典型 < 30 秒（AWS 口径）；
- 读副本最多 **15 个**，共享同一存储卷，副本只接收 redo 流更新缓存，延迟典型毫秒级（AWS 宣称 < 10 ms）。

**边界/代价**：单写者架构（写不能水平扩展）；存储层是 AWS 专有服务，**深度锁定**（无法把 Aurora 存储搬下云）；「5 倍于 MySQL」是 AWS 自家 sysbench 基准的营销口径，不是独立测试；binlog 兼容但复制拓扑与社区版有差异。Global Database 提供跨 region 复制（RPO 秒级、RTO < 1 分钟口径）。

**实践/追问**：追问「Aurora 为什么快？」——期望答案：不是引擎魔法，而是**写路径重构**：只写 redo 到 6 副本存储（4/6 仲裁即确认），省掉数据页/doublewrite/checkpoint 的网络与磁盘 IO；恢复/备份变成存储层的持续异步操作，不再占用前台。追问「为什么是 6 副本不是 3 副本？」——AZ 故障是相关性故障，3 副本 2/3 仲裁扛不住「AZ + 1」；6 副本 4/6 写、3/6 读才能同时保住写可用与数据不丢。 redo 与崩溃恢复的社区版对照见 [redo-undo-and-binlog.md](redo-undo-and-binlog.md)。

### 6.3 PolarDB：共享存储、一写多读

**结论**：阿里云 PolarDB MySQL 版走的是另一条计算存储分离路线——**共享分布式存储（PolarStore）+ 一写多读**：所有计算节点共享同一份数据，加只读节点不复制数据。

**机制**（阿里云官方文档核实）：

- 计算节点只存元数据、处理 SQL；数据文件与 redo 在远端分布式存储，**RDMA 高速网络**互联；
- 集群版 = **1 个主节点 + 最多 15 个只读节点**，内置读写分离（PolarProxy）；
- 存储多副本 + **Parallel-Raft** 保证强一致；主节点故障 **RTO < 10s、RPO = 0**（Active-Active failover，官方口径）；
- 只读节点通过同步 redo 元数据保持缓存一致，复制延迟远低于传统 binlog 复制；
- 存储按量自动扩展，官方宣称 PB 级；另有**多主集群（Limitless）**形态：多写多读、写能力随节点扩展（官方口径）。

**边界/代价**：与 Aurora 同样是单写者为主（Limitless 多写是另一产品形态，有跨节点事务开销）；共享存储意味着存储层故障影响全集群；深度绑定阿里云。与 Aurora 的对照：Aurora 是「日志下推、存储生成页」，PolarDB 是「共享存储 + 计算节点缓存页 + redo 元数据同步」——前者存储层更「智能」，后者计算层改动更接近原生 MySQL。

### 6.4 HeatWave：MySQL 集成的 HTAP

**结论**：HeatWave 是 Oracle 的 **内存、大规模并行、混合列式查询加速器**，与 MySQL InnoDB 组成单一服务：OLTP 走 InnoDB，分析查询由优化器**基于代价透明下推**到 HeatWave 集群，无需 ETL、应用零改动（官方文档口径）。

**机制**（HeatWave User Guide 核实）：

- 数据持久化仍在 InnoDB；加载进 HeatWave 集群后按节点分片、列式内存表示；InnoDB 的变更**自动传播**到 HeatWave（change propagation），分析读到的是新数据；
- 下推条件：查询的算子/函数都被 HeatWave 支持，且估算代价比 InnoDB 执行更低；9.0 起引入 Autopilot 动态下推（机器学习修正启发式误判）；
- 同一服务集成 AutoML、GenAI（向量存储 + 库内 LLM）、Lakehouse（直接查对象存储的 CSV/Parquet 等）；**DISTANCE() 与向量索引只在 HeatWave 提供**（4.2）。

**边界/代价**：HeatWave 集群是额外付费的内存资源；不支持的算子/函数会回退 InnoDB（混合负载下要关注回退率）；绑定 Oracle 云（OCI/AWS/Azure 上的 HeatWave 服务）；「400 倍」等数字是 Oracle 自家 TPC-DS 基准口径。它回答的是「MySQL 分析能力有限」的官方解法——但代价是云锁定与成本。

### 6.5 TiDB / OceanBase：分布式路线

当单机写成为瓶颈、又不想接受云存储锁定，分布式 NewSQL 是第三条路：

- **TiDB**：MySQL 协议兼容，计算（tidb-server）/存储（TiKV，Raft 多副本）/分析（TiFlash 列存）分离，水平扩展写能力；向量索引在 TiFlash 上提供（beta，PingCAP 官方文章口径）。代价：分布式事务延迟、运维组件多、与 MySQL 的行为差异（隔离级别/DDL/函数兼容边界）。
- **OceanBase**：原生分布式（Paxos 多副本），MySQL/Oracle 双租户模式，HTAP 一体；金融级场景存量多。代价类似：生态与人才、迁移验证成本。

分片键设计、分布式事务与跨库查询的通用问题见 [sharding-and-distributed.md](sharding-and-distributed.md)。**选型提醒**：分布式数据库不是「更大的 MySQL」，SQL 兼容 ≠ 行为兼容，迁移前必须做双跑验证。

### 6.6 计算存储分离趋势与云锁定

三条路线的共同点是**把「数据持久性」从计算节点剥离**：Aurora 剥离到日志存储、PolarDB 剥离到共享存储、TiDB 剥离到 Raft 存储层。收益是弹性（加读节点不搬数据、存储独立扩容）与恢复速度；代价是**网络成为新瓶颈**（RDMA/高速网络是标配）、**存储层专有化**（Aurora/PolarDB 无法下云）。HeatWave 则代表另一个方向：存储不动，把**分析计算**剥离到专用引擎。面试里把「计算存储分离」当成一个东西是粗糙的——要分清分离的是持久性、缓存还是分析算力。

---

## 7. 选型建议：什么时候用 MySQL，什么时候不该用

### 7.1 决策框架

| 维度 | 问自己 | MySQL 的得分点 | 失分点 |
| --- | --- | --- | --- |
| 业务规模 | 单表/单库多大？写 QPS 上限？ | 单机 OLTP 成熟、读扩展方案多（副本/共享存储） | 单机写上限、超大表 DDL/备份成本 |
| 团队能力 | 团队熟悉什么？DBA 供给？ | 人才存量大、中文生态完善 | 复杂分析/扩展开发能力弱 |
| 生态 | 需要 CDC？托管？ORM？ | binlog CDC 全家桶、云托管选择最多 | 扩展机制弱，新能力只能等官方 |
| 成本 | 许可/云费用/运维人力？ | 社区版免费、托管价格竞争充分 | 云原生形态锁定、HeatWave 额外成本 |
| 长期风险 | 路线图谁控制？EOL 时钟？ | LTS 5+3 年支持明确 | Oracle 单一主导、8.0 EOL 后的迁移压力 |

### 7.2 什么时候 MySQL 不合适

| 场景 | 更合适的选择 | 原因 |
| --- | --- | --- |
| 复杂分析/BI/大宽表聚合 | ClickHouse、PG、或 MySQL + HeatWave | InnoDB 行存 + 经典优化器不适合重分析；超图优化器（9.7）缓解但不改变行存本质 |
| 极大规模写、水平扩展 | TiDB/OceanBase、或分库分表中间件 | 单机写上限；分库分表的运维与跨库查询代价见 [sharding-and-distributed.md](sharding-and-distributed.md) |
| 自由文档模型、频繁 schema 变化 | MongoDB（或 MySQL Duality Views 折中） | JSON 列仍受关系 schema 与函数边界约束 |
| 向量检索/RAG 主存储 | PG + pgvector、专用向量库、HeatWave | 社区版 MySQL 无 DISTANCE/向量索引（4.2） |
| GIS 重度场景 | PG + PostGIS | 功能深度差距 |
| 闭源分发/嵌入式 | PG、SQLite | GPL 传染性 |

### 7.3 版本选择 checklist（2026-11）

1. 新项目默认 **LTS**：保守 8.4（生态最熟）、进取 9.7（超图/Duality/telemetry 社区版）；
2. 存量 8.0 立即排期升级（已无安全补丁），路径 8.0 → 8.4（→ 9.7）；5.7 必须经 8.0 中转；
3. 升级前跑第 3.5 节 checklist：native_password 账号、旧复制语法、FLOAT/DOUBLE 自增、keyring 插件、TLS cipher；
4. innovation（26.x）只用于 PoC 与有季度升级能力的团队；
5. 云托管单独核对厂商的版本支持表与 Extended Support 计费（RDS/HeatWave 口径与社区不同）；
6. 把「下一个 LTS（预计 28.4）」写进三年技术规划，避免再次踩 EOL 突袭。

---

## 8. 高频追问集

**Q1：8.0 相对 5.7 的主要差异？**

期望答案：分五层说——① SQL：窗口函数、CTE（含递归）、LATERAL（8.0.14）、CHECK 真正生效（8.0.16）；② 优化器：hash join（8.0.18）、EXPLAIN ANALYZE（8.0.18）、直方图、函数索引（8.0.13）、不可见/降序索引；③ DDL：instant ADD COLUMN（8.0.12）、原子 DDL、事务数据字典（.frm 消失）；④ 安全与默认值：caching_sha2_password 默认（8.0.4）、角色、utf8mb4 默认；⑤ JSON：部分更新（8.0.2）、JSON_TABLE（8.0.4）、多值索引（8.0.17）。加分项：说出「8.0 的 patch 也加特性（continuous delivery），8.0.34 起转 bugfix」这段发布模型史。

**Q2：8.4 LTS 和 9.x 怎么选？（2026 年口径）**

期望答案：先纠正口径——9.0 ~ 9.6 是 innovation（只支持到下一版），9.7 已是第二个 LTS（2026-04-21 GA），innovation 最新是日历版本 26.10。生产选 LTS：8.4 适合要最成熟迁移路径与生态兼容的存量团队；9.7 适合要超图优化器、Duality DML、社区版 telemetry/GR 组件的团队。innovation 只适合能季度升级、有自动化回归的团队。能说出「LTS 系列内不增删特性、5 年 Premier + 3 年 Extended」「innovation 不能跨大版本升级、8.3 要先经 8.4 才能到 9.0」是加分项。

**Q3：MySQL vs PostgreSQL 怎么选？**

期望答案：按机制差异推导而非站队——MVCC（undo 链 + purge vs 死元组 + vacuum）、存储（索引组织表 vs 堆表 + GIN/GiST/BRIN）、复制（binlog 逻辑 + CDC 生态 vs WAL 物理流复制）、扩展（组件机制受限 vs extension 框架）、license（GPLv2 vs 类 MIT）。互联网 OLTP + CDC + 托管生态 → MySQL；复杂查询/GIS/向量/闭源分发 → PG。加分项：指出「MySQL 的 purge 就是它的 vacuum」，以及社区版 MySQL 向量能力只有存储这一事实。

**Q4：Aurora 为什么快？**

期望答案：写路径重构——计算节点只写 redo log 到分布式存储（6 副本跨 3 AZ，4/6 写仲裁确认），省掉数据页/checkpoint/doublewrite 的 IO；存储节点异步 apply redo 生成页，崩溃恢复与备份变成存储层持续异步操作；读副本共享存储、只收 redo 流，延迟毫秒级、最多 15 个。边界：单写者、AWS 锁定、「5x/400x」类数字是厂商基准。能解释「为什么 6 副本而不是 3 副本」（AZ+1 相关性故障）是高级分水岭。

**Q5：窗口函数和 CTE 怎么用？**

期望答案：窗口函数 = 不折叠行的分组计算，`ROW_NUMBER() OVER (PARTITION BY … ORDER BY …)` 做 Top-N per group，`SUM() OVER (ORDER BY … ROWS …)` 做运行合计；过滤窗口结果要套派生表（窗口函数在 WHERE 之后计算）。递归 CTE = 锚成员 UNION ALL 递归成员，受 cte_max_recursion_depth 限制，适合层级展开/序列生成。能写出可运行 SQL（见 2.1）并说出「大窗口的 temp table 开销」「递归防环」是加分项。

**Q6：VECTOR 类型是什么？MySQL 能做向量检索吗？**

期望答案：9.0 引入的列类型，float32 数组（默认 2048 维、上限 16383），仅 InnoDB，不能做任何键、只能相等比较。**关键纠偏**：DISTANCE() 只在 HeatWave on OCI/MySQL AI 提供，社区版与商业版都没有；社区版也没有向量索引——所以社区版 VECTOR 只能存，相似度计算要么应用层做、要么上 HeatWave/外部向量库/PG pgvector/MariaDB。能引用官方手册原文（「not included in MySQL Commercial or Community distributions」）是强加分项。

**Q7：8.4 认证插件变更对老客户端的影响？**

期望答案：8.4 默认禁用 mysql_native_password（可 --mysql-native-password=ON 临时启用），9.0 彻底移除服务端插件。影响链：老驱动不支持 caching_sha2 → 连接失败；账号仍是 native_password → 9.x 无法连接。迁移方案：升级驱动 → 清点 mysql.user.plugin → ALTER USER 迁移到 caching_sha2_password → 移除兼容开关。default_authentication_plugin 已移除，改用 authentication_policy。

**Q8：innovation 版本能上生产吗？**

期望答案：官方说两条轨道都是 production-grade，但 innovation 只支持到下一个版本（季度），行为变化/移除是常态（9.5 改 gtid_mode 默认、9.6 移走 MD5/SHA1），9.0.0 还因严重 bug 被撤回，9.3 起系列内不可降级。结论：能，但前提是有季度滚动升级与自动化回归能力；否则用 LTS。Percona 未跟进任何 9.0~9.6、云厂商把 innovation 放 Preview，是生态层面的佐证。

**Q9：8.0 EOL 了怎么办？**

期望答案：2026-04-21 起 8.0 转入 Sustaining，不再有新安全补丁。路径：8.0 → 8.4 LTS（官方主路径，先跑 3.5 checklist），需要 9.x 特性再 8.4 → 9.7；5.7 必须先经 8.0。云托管注意厂商时钟：HeatWave 8.0 补丁延到 2027-04 后自动升 8.4，RDS 8.0 自 2026-08-01 进入付费 Extended Support。升级不可降级，回退靠备份。

**Q10：为什么改日历版本号？升级规则变了吗？**

期望答案：YY.M.P 让「这条线何时开始」一目了然，季度节奏对齐 Oracle CPU；9.7 是最后一个顺序版本线。版本号本身不决定轨道与升级兼容性——每个日历版本归属一个以 LTS 为锚的 compatibility lineage：innovation 只能本谱系内升级，LTS 可升入紧邻下一谱系、不能跳（8.4 不能直达 28.4）；只有 9.7.x 能直接升入第一个日历谱系。工具链要适配版本号解析。

---

## 9. 参考资料

### MySQL 官方 release notes 与手册（版本号与特性归属的核实来源）

- MySQL 8.0 Release Notes 索引（含 8.0.46 EOL 声明、各版本日期）— https://dev.mysql.com/doc/relnotes/mysql/8.0/en/ （本轮经镜像 https://docs.oracle.com/cd/E17952_01/mysql-8.0-relnotes-en/index.html 抓取）
- 8.0.0（2016-09-12，角色/不可见索引/SET PERSIST/数据字典）— https://dev.mysql.com/doc/relnotes/mysql/8.0/en/news-8-0-0.html
- 8.0.4（caching_sha2_password 默认）— https://dev.mysql.com/doc/relnotes/mysql/8.0/en/news-8-0-4.html
- 8.0.11（2018-04-19 GA）— https://dev.mysql.com/doc/relnotes/mysql/8.0/en/news-8-0-11.html
- 8.0.13（函数索引）— https://dev.mysql.com/doc/relnotes/mysql/8.0/en/news-8-0-13.html
- 8.0.14（LATERAL）— https://dev.mysql.com/doc/relnotes/mysql/8.0/en/news-8-0-14.html
- 8.0.16（CHECK 约束）— https://dev.mysql.com/doc/relnotes/mysql/8.0/en/news-8-0-16.html
- 8.0.17（多值索引）— https://dev.mysql.com/doc/relnotes/mysql/8.0/en/news-8-0-17.html
- 8.0.18（hash join、EXPLAIN ANALYZE）— https://dev.mysql.com/doc/relnotes/mysql/8.0/en/news-8-0-18.html
- 8.0.20（hash join 扩展到 non-equi/semi/anti/outer join，BNL 被替换）— https://dev.mysql.com/doc/relnotes/mysql/8.0/en/news-8-0-20.html
- MySQL 8.4 Switchable Optimizations（hash_join 开关 8.4 起无效、由 block_nested_loop 控制）— https://dev.mysql.com/doc/refman/8.4/en/switchable-optimizations.html
- What Is New in MySQL 8.0（instant 8.0.12、JSON 部分更新 8.0.2、JSON_TABLE 8.0.4、redo 动态 8.0.30 等）— https://dev.mysql.com/doc/refman/8.0/en/mysql-nutshell.html
- MySQL 8.1 FAQ（5.6/5.7/8.0 GA 日期、8.0.34 转 bugfix、8.1.0 首个 Innovation）— https://dev.mysql.com/doc/refman/8.1/en/faqs-general.html
- Introducing MySQL Innovation and LTS（2023-07-18，双轨制公告）— https://dev.mysql.com/blog-archive/introducing-mysql-innovation-and-long-term-support-lts-versions/
- 8.3.0（EXPLAIN FORMAT=JSON INTO、explain_json_format_version）— https://dev.mysql.com/doc/relnotes/mysql/8.4/en/news-8-3-0.html
- 8.4.0（2024-04-30，native_password 禁用、复制语法移除、默认值变更、5.7 不可直升）— https://dev.mysql.com/doc/relnotes/mysql/8.4/en/news-8-4-0.html
- What Is New in MySQL 8.4（移除/弃用/默认值全清单）— https://dev.mysql.com/doc/refman/8.4/en/mysql-nutshell.html
- 9.0.0（2024-07-01，VECTOR/JS/EXPLAIN ANALYZE INTO/native_password 移除/9.0.0 撤回警告）— https://dev.mysql.com/doc/relnotes/mysql/9.0/en/news-9-0-0.html
- The VECTOR Type（限制清单）— https://dev.mysql.com/doc/refman/9.0/en/vector.html
- Vector Functions（**DISTANCE() 仅 HeatWave on OCI** 原文）— https://dev.mysql.com/doc/refman/9.0/en/vector-functions.html
- 9.1.0 / 9.2.0 / 9.3.0 / 9.4.0 / 9.5.0 / 9.6.0 release notes — https://dev.mysql.com/doc/relnotes/mysql/9.7/en/news-9-1-0.html （9-2-0 / 9-3-0 / 9-4-0 / 9-5-0 / 9-6-0 同路径；本轮经 docs.oracle.com/cd/E17952_01/mysql-9.7-relnotes-en/ 镜像逐页抓取）
- 9.7.0（2026-04-21，社区版组件/超图/Duality DML）— https://dev.mysql.com/doc/relnotes/mysql/9.7/en/news-9-7-0.html
- MySQL Releases: Innovation and LTS（LTS 5+3 年、innovation 支持到下一版、升级路径与日历谱系规则）— https://dev.mysql.com/doc/refman/26.7/en/mysql-releases.html
- MySQL Product Support EOL Announcements（5.7/8.0 Sustaining 日期）— https://www.mysql.com/support/eol-notice.html
- Oracle Lifetime Support Policy（Premier/Extended/Sustaining 相位定义）— https://www.oracle.com/support/lifetime-support/
- MySQL Bug #120408（社区版缺 DISTANCE/向量索引的 Verified 功能请求）— https://bugs.mysql.com/bug.php?id=120408
- New JSON format for EXPLAIN（8.3 引入 JSON v2 的官方博客）— https://dev.mysql.com/blog-archive/new-json-format-for-explain/

### 2026 年版本动态（官方博客）

- MySQL 9.7.0 LTS Is Now Available（2026-04-21）— https://blogs.oracle.com/mysql/mysql-9-7-0-lts-is-now-available-expanded-community-capabilities-and-dynamic-data-masking-for-enterprise
- MySQL 9.7 Is Out and the Community Wins（2026-05-06）— https://blogs.oracle.com/mysql/mysql-9-7-is-out-and-the-community-wins
- A More Predictable MySQL Release Model: Calendar Versions（2026-06-16，28.4 LTS 示例）— https://blogs.oracle.com/mysql/a-more-predictable-mysql-release-model-calendar-versions-lts-and-innovation
- MySQL July 2026 GA Releases（26.7.0 / 9.7.2 / 8.4.11）— https://blogs.oracle.com/mysql/mysql-july-2026-ga-releases-now-available
- MySQL October 2026 GA Releases（26.10 / 9.7.4 / 8.4.13）— https://blogs.oracle.com/mysql/mysql-october-2026-ga-releases-now-available
- Extending MySQL 8.0 support in MySQL HeatWave（2026-02-05，延至 2027-04）— https://blogs.oracle.com/mysql/extending-mysql-8-0-support-in-mysql-heatwave
- HeatWave Service 版本支持表（innovation/LTS GA 与弃用日期）— https://docs.oracle.com/en-us/iaas/mysql-database/doc/mysql-server-versions.html

### 云原生与分布式（厂商官方文档/论文）

- Amazon Aurora SIGMOD'17 论文（log is the database、6 副本 3 AZ、V=6/Vw=4/Vr=3、AZ+1）— https://www.cs.purdue.edu/homes/bb/cs542-23Fall/readings/impl/sigmod-17-amazon-aurora-design.pdf
- Aurora storage demystified（AWS re:Invent 官方演讲材料）— https://d1.awsstatic.com/events/reinvent/2019/REPEAT_Amazon_Aurora_storage_demystified_How_it_all_works_DAT309-R.pdf
- Aurora Global Database 官方材料（15 副本、<30s failover、跨 region RTO/RPO 口径）— https://d1.awsstatic.com/events/reinvent/2019/REPEAT_1_Amazon_Aurora_global_database_in_action_DAT348-R1.pdf
- PolarDB MySQL 企业版产品简介（计算存储分离/PolarStore/一写 15 读/Parallel-Raft/RDMA/RTO<10s）— https://help.aliyun.com/zh/polardb/polardb-for-mysql/product-introduction-1/
- PolarDB 产品系列（Cluster Edition 与多主 Limitless）— https://help.aliyun.com/en/polardb/polardb-for-mysql/enterprise-edition-product-series
- About MySQL HeatWave（内存混合列式加速器、change propagation、透明下推）— https://dev.mysql.com/doc/heatwave/en/mys-hw-about-heatwave.html
- MySQL HeatWave Features（超图优化器/Autopilot/GenAI）— https://www.oracle.com/heatwave/features/
- Amazon RDS for MySQL 9.7 GA（2026-11-18；RDS Extended Support 时钟）— https://aws.amazon.com/blogs/database/amazon-rds-for-mysql-lts-version-9-7-is-now-generally-available/
- TiDB 向量相似搜索（MySQL 生态向量方案对比，TiFlash 向量索引 beta）— https://www.pingcap.com/article/revolutionizing-mysql-with-vector-similarity-search/

### 对比对象与第三方佐证

- PostgreSQL MVCC 文档 — https://www.postgresql.org/docs/current/mvcc.html
- PostgreSQL License — https://www.postgresql.org/about/licence/
- MySQL 许可（GPL/商业双许可）— https://www.mysql.com/about/legal/
- MySQL EOL 日期跟踪（Premier/Extended 日期交叉核对）— https://endoflife.date/mysql
- InfoQ：MySQL 9.7 LTS 报道（社区对 Oracle 投入的担忧）— https://www.infoq.com/news/2026/05/mysql-97-lts/
- Bytebase：Notes on MySQL 9.7 LTS（超图 DPhyp 背景、Duality 示例）— https://www.bytebase.com/blog/notes-on-mysql-9-7-lts-release/

### 未逐项核实项（诚实声明）

1. **8.0 Premier/Extended 的精确日期**（2025-04 / 2026-04）：相位划分来自 Oracle Lifetime Support Policy，具体日期经 endoflife.date 等第三方跟踪器交叉核对；Oracle 逐产品日期表本轮未抓取。mysql.com 官方公告只直接确认 Sustaining 起始日（2026-04-21）。
2. **8.4 / 9.7 的 Premier/Extended 结束年份**（2029-04/2032-04、2031-04/2034-04）：由官方「5 年 Premier + 3 年 Extended」政策 + GA 日期推得，第三方跟踪器一致；非官方逐产品表原文。
3. **窗口函数/CTE/NOWAIT/SKIP LOCKED/资源组/降序索引/直方图的 DMR 精确小版本**：官方 nutshell 统一归属「MySQL 8.0」，本文从之；社区常引用的 8.0.1/8.0.2/8.0.3 等 DMR 归属未逐项核实。
4. **instant DDL 在 8.0.29 扩展 DROP COLUMN 等操作**：通行口径，对应 release notes 本轮未逐字抓取，正文已弱化为「后续版本持续扩大范围」。
5. **26.7.0 / 26.10.0 的精确 GA 日**：以官方博客公告日期（2026-07-31 / 2026-10-21）为准，release notes 页标题未单独抓取。
6. **Aurora「5x MySQL」、HeatWave「400x」、PolarDB「RTO<10s/RPO=0」**：均为厂商自家基准/口径，非独立测试。
7. **PostgreSQL 侧对比**：机制级通行口径（MVCC/vacuum、索引类型、WAL 复制、license），未对 PG 具体版本特性逐项核实；正文不涉及 PG 版本号断言。
8. **Percona 未跟进 9.0~9.6、innovation 采用率约 1%**：社区观察（VONNG 博客等第三方），非官方统计。
9. **超图优化器「8.0.23 开发者预览」起源**：第三方（Bytebase）口径，正文未采用该精确版本断言。

---

## 附：一页速记

1. **发布模型**：5.x 大版本 → 8.0 continuous delivery（2018-04-19 GA 8.0.11）→ 2023-07 双轨（8.0.34 转 bugfix，8.1.0 首个 innovation）→ 8.4.0 首个 LTS（2024-04-30）→ 9.0~9.6 季度 innovation → **9.7.0 第二个 LTS（2026-04-21）** → 26.7 起日历版本 YY.M.P（当前 26.10）。LTS = 5 年 Premier + 3 年 Extended、系列内冻结特性；innovation 只支持到下一版。**8.0 已 EOL（8.0.46，2026-04-21）**。
2. **升级路径**：5.7 → 8.0 → 8.4 → 9.7，不能跳 LTS；innovation 跨大版本要先经 LTS（8.3 → 8.4 → 9.0）；innovation 降级要逻辑 dump，9.3 起系列内也不可降；日历版本按 compatibility lineage 升级。
3. **8.0 特性版本**：窗口函数/CTE/角色/不可见索引/SET PERSIST/数据字典（8.0/8.0.0）、caching_sha2 默认（8.0.4）、JSON 部分更新（8.0.2）、JSON_TABLE（8.0.4）、instant（8.0.12）、函数索引（8.0.13）、LATERAL（8.0.14）、CHECK（8.0.16）、多值索引（8.0.17）、hash join + EXPLAIN ANALYZE（8.0.18）、redo 动态（8.0.30）。
4. **8.4 清算**：native_password 默认禁用（--mysql-native-password=ON 可启用，9.0 彻底移除）；CHANGE MASTER/START SLAVE 等旧语法移除即报错；默认值重调（AHI OFF、change_buffering none、io_capacity 10000、O_DIRECT、log_buffer 64M、GR BEFORE_ON_PRIMARY_FAILOVER）；FLOAT/DOUBLE 自增表必须先改否则升级失败。
5. **9.x/26.x**：9.0 VECTOR + JS 存储程序（Enterprise）+ EXPLAIN ANALYZE INTO（9.0.0 被撤回）；9.2 CREATE LIBRARY；9.3 DECIMAL/mysqldump --users；9.4 Duality Views + WASM；9.5 explain 默认 TREE/JSON v2、gtid_mode 默认 ON；9.6 外键上移 SQL 层、MD5/SHA1 组件化；**9.7 超图优化器/PGO/Duality DML/五组件（含 telemetry）下放社区版**；26.7 Change Stream Applier + PQC；26.10 Health Monitor/WebAuthn 社区版 + REST 组件化。
6. **VECTOR 真相**：社区版只能存（float32 ≤16383 维、不能做键、只能相等比较）；**DISTANCE() 仅 HeatWave on OCI**，社区版无距离函数无向量索引（官方手册原文 + bug#120408）。
7. **MySQL vs PG**：undo 链 + purge vs 死元组 + vacuum；索引组织表 vs 堆表 + GIN/GiST/BRIN；binlog 逻辑 + CDC vs WAL 物理流复制；GPLv2 vs 类 MIT；扩展机制弱 vs extension 框架。
8. **云原生**：Aurora = log is the database（只写 redo，6 副本 3 AZ，4/6 写 3/6 读，AZ+1，15 副本）；PolarDB = 共享存储一写 15 读（Parallel-Raft/RDMA/RTO<10s）；HeatWave = 内存列式加速器 + 优化器透明下推 + change propagation；TiDB/OceanBase = 分布式 NewSQL。共同趋势：计算存储分离；共同代价：云锁定。
9. **选型**：生产 LTS（8.4 保守 / 9.7 进取），innovation 只做 PoC；互联网 OLTP + CDC → MySQL，复杂查询/GIS/向量/闭源分发 → PG，重分析 → ClickHouse/HeatWave，极大写规模 → 分布式；2026-11 了还在 8.0 的，升级排期就是安全排期。
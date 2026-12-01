# ES|QL、9.x 演进与生态选型

> 一句话概括：ES|QL 是 Elasticsearch 在 Lucene 之上新造的一层**只读、管道式、列式执行**的查询语言，它把「过滤 → 变换 → 聚合 → 关联 → 排序」压进一条语句，但**不替代 Query DSL**——写操作、映射管理、相关性调优仍然只能走 DSL；
> 而 9.x 的真正主线是把 ES 从「文档检索引擎」扩成「搜索 + 列式分析 + 时序 + 向量」的多模数据平台，代价是**大量能力以技术预览交付、版本口径需要逐条核对**。

预计阅读时间：大约 95 分钟

所属主题：[Elasticsearch 常见面试题总结](summary.md)

版本基线：本文以 **Elasticsearch 9.5**（2026-11-23 最新补丁 **9.5.7**）为基线；**9.6** 已于 2026-11-23 在 Elastic Cloud Serverless 上线，ECH 与自建预计 2026-12 初跟进；**8.19.26** 同日发布，8.x 仍在维护。9.0 发布于 2025-04-15，基于 **Lucene 10.1.0**、要求 **JDK 21**；9.1 ~ 9.6 的关键特性与 preview/GA 状态逐条对照官方 release notes、9.x 发布博客与 ES|QL 参考文档（抓取时间 2026-11-30），无法逐字核实的条目在文末「未核实项」中单独声明。**版本状态以官方文档的 applicability 标签为准，博客口径与文档口径冲突时本文两者都标出**——这不是文字游戏，第 9 章会解释为什么它直接影响选型。

---

## 0. 阅读路线

| 读者 | 建议阅读 | 关注点 |
| --- | --- | --- |
| 初级 / 刚开始写 ES\|QL | 1.1 ~ 1.2、2.1 ~ 2.2、3.0 的能力总表、4.1 | 能读懂一条管道查询、知道 `FROM … / STATS … BY …` 怎么写、知道默认只返回 1000 行 |
| 中级 / 日常开发 | 全部，重点 1.3 ~ 1.6、2.3、3.1 ~ 3.5、4.2、5.1 | pushdown 边界、LOOKUP JOIN 的基数陷阱、`METADATA _score`、TS 两级聚合 |
| 高级 / 准备面试 | 1.2 ~ 1.5、3.1、7.2、8.1 ~ 8.2、9.2、11.2 | 执行管线与列式模型、Columnar 与 doc values 的本质区别、Entitlements、preview/GA 标注纪律、「什么时候不该选 ES」 |
| 选型 / 架构评审 | 1.6、6.3、7.4、9、10、11 | 联邦查询的边界、Columnar 的适用面、三许可与 OpenSearch 分叉、六系统对比与决策树 |

目录：

1. ES|QL 是什么：管道、列式与 pushdown
2. 语法与命令：一条查询的逐行拆解
3. 关键字能力：JOIN、子查询、视图、schema-on-read、LIMIT BY、FORK
4. 全文检索与打分：与 DSL 的一致性边界
5. 时序与 PromQL：从 TS 命令到 Grafana 迁移
6. 数据联邦：9.6 的 S3 原位查询
7. Columnar Mode：不建倒排之后
8. Lucene 10 / ES 9 的架构与升级
9. 版本时间线与「preview/GA」标注纪律
10. 许可与生态：三许可、OpenSearch、Serverless
11. 选型对比：ES vs OpenSearch vs Solr vs ClickHouse vs pgvector/Milvus
12. 面试表达：三个必答题
13. 高频追问集
14. 参考资料
附：一页速记

---

## 1. ES|QL 是什么：管道、列式与 pushdown

### 1.1 结论：一门「只读的管道查询语言」，不是 SQL，也不是 DSL 的替代品

**结论**：ES|QL（Elasticsearch Query Language）是 Elastic 自研的**管道式查询语言**：数据从 `FROM` 或 `TS` 进入，之后每个 `|` 接一个处理命令，前一步的输出表就是后一步的输入表。它在 8.11 以技术预览出现，**8.14（2024-06-06）正式 GA**；到 9.x，它已经覆盖过滤、变换、聚合、关联、时序与全文检索，但**始终是只读的**——没有 `UPDATE`、`DELETE`、`INSERT`，没有事务，也没有任意表之间的 JOIN。

三个必须分清的概念：

| 概念 | 它是什么 | 它不是什么 |
| --- | --- | --- |
| ES\|QL | 一门查询语言 + 独立计算引擎，入口是 `POST /_query` | 不是 SQL 方言，不支持 DML/DDL/事务 |
| Query DSL | Elasticsearch 的原生请求体查询协议，也是**所有 API 的底座** | 没有被 ES\|QL 取代：写文档、改映射、scroll/PIT、function_score 仍只能用 DSL |
| Lucene | 单机索引与检索库，负责倒排、BKD、doc values、BM25 | 不是分布式系统，也不认识 ES\|QL 语法 |

一句话记忆：**ES|QL 负责「问」，DSL 负责「改」与「精细调」，Lucene 负责「存与查」**。三者是上下层关系，不是替代关系。

**边界**：ES|QL 的「只读」是设计约束而非暂时缺失——它没有跨文档事务，也没有行级更新语义，所以订单状态机、账务流水这类「读-改-写」场景仍然属于 DSL + 数据库的领域。

**实践/追问**：面试官常问「有了 ES|QL 还需要学 DSL 吗？」标准答法是：**日常分析用 ES|QL，写入/建模/调相关性用 DSL**；而且 ES|QL 内部最终也会编译成 Lucene 查询，理解 DSL 才能解释它的执行计划（见 1.4）。

### 1.2 执行管线：从文本到 Page

**结论**：一条 ES|QL 查询在协调节点上经历「解析 → 预分析/分析 → 优化 → 物理计划 → 分发到数据节点执行 → 汇总」六步；`EsqlSession` 把这条链路封装成一个会话对象，并在 `PlanSnapshot` 里保留每个阶段的计划快照，供 `PROFILE` 与调试使用。

```mermaid
flowchart LR
    Q["ES 查询文本"] --> P["EsqlParser<br/>解析成未解析 LogicalPlan"]
    P --> A["PreAnalyzer + Analyzer<br/>解析索引/视图/数据集、字段类型、权限"]
    A --> O["Optimizer<br/>谓词下推、常量折叠、列裁剪、TopN 合并"]
    O --> PH["PhysicalPlan<br/>EsQueryExec / LookupJoinExec / AggregateExec"]
    PH --> DN["数据节点 LocalExecutionPlanner<br/>LuceneSourceOperator 产出列式 Block"]
    DN --> EX["ExchangeService<br/>节点间 Page 交换"]
    EX --> CO["协调节点<br/>最终聚合、排序、LIMIT、输出"]
```

源码锚点（`elastic/elasticsearch` 主干，本轮已逐字核对）：

- `x-pack/plugin/esql/src/main/java/org/elasticsearch/xpack/esql/session/EsqlSession.java`：类注释即「combines the components needed for the coordinating node to plan and execute an ESQL query」；核心方法是 `execute(EsqlQueryRequest, EsqlExecutionInfo, PlanRunner, CancellableTask, ActionListener<Versioned<Result>>)`，内部走 `doExecute → analysedPlan → optimizedPlan → executeOptimizedPlan`。
- 同文件的 `public record PlanSnapshot(LogicalPlan parsed, LogicalPlan analyzed, LogicalPlan optimized, PhysicalPlan physical, ResolvedSettings settings)`——四个阶段一目了然，这也是 `PROFILE` 能看到「解析/优化/执行」分段时间的结构基础。
- `x-pack/plugin/esql/src/main/java/org/elasticsearch/xpack/esql/plan/QueryPlan.java`：抽象类 `QueryPlan<PlanType extends QueryPlan<PlanType>> extends Node<PlanType>`，持有 `planId`、`origin`、`exchange`，并提供 `output()`、`inputSet()`、`transformExpressionsUp/Down` 等树改写基础设施。**优化器的本质就是在这棵树上反复做等价改写**。

**机制**：解析阶段只做语法；分析阶段才把索引表达式解析成具体索引/视图/外部数据集，并把字段名绑定到 mapping 类型（这也是「未映射字段」在 9.4 后才可用的原因，见 3.4）；优化阶段做谓词下推与列裁剪；物理阶段决定哪些算子落在数据节点、哪些落在协调节点。

**边界/代价**：每次请求都要重新解析与分析（视图在分析阶段展开），不要指望像数据库 prepared statement 那样复用计划；超高频、极短小的点查仍应走 DSL 的 `GET /index/_doc/id`，而不是 ES|QL。

**实践/追问**：追问「`PROFILE` 里 `LuceneSourceOperator` 的时间很高说明什么？」——说明瓶颈在扫描/解压与过滤，优先考虑：过滤条件是否能下推、是否该用 `index.mode: columnar`、分片是否过多、字段是否该用 `doc_values`。

### 1.3 列式执行与向量化：Block、Page 与算子流水线

**结论**：ES|QL 的计算引擎不是「一行一行处理文档」，而是**按列组织、按批处理**：一列数据是一个 `Block`，一批行是一个 `Page`，算子对整列做循环，天然适合 CPU 缓存与自动向量化。

| 层次 | 数据结构 | 作用 |
| --- | --- | --- |
| 列 | `Block`（`IntBlock`、`LongBlock`、`BytesRefBlock`…） | 同类型值连续存放，便于批量比较、哈希、聚合 |
| 批 | `Page`（若干 Block + 行数） | 算子之间传递的单位，通常几千行一批 |
| 算子 | `PageProcessor` / `Operator` | `Filter`、`Eval`、`HashAggregation`、`TopN`、`LookupJoin` 等 |
| 交换 | `ExchangeService` | 节点间按分区键 shuffle Page，支撑分布式 `STATS BY` |

这解释了三个现象：

1. **为什么 ES|QL 的聚合通常比 DSL 的 terms agg 更省内存**：DSL 聚合要在每个分片上构建桶再归并；ES|QL 先做列式过滤与部分聚合，再按分组键 shuffle，中间结果更紧凑。
2. **为什么 `KEEP`/`DROP` 很重要**：列裁剪能减少 Page 宽度，直接降低内存带宽与网络传输。
3. **为什么 `LIMIT` 通常能大幅提速**：`SORT … | LIMIT n` 会被改写成 TopN 算子，只维护 n 个候选，而不是全量排序。

**边界/代价**：列式执行假设「同列同类型」；一旦遇到多值字段、`NULL`、动态类型（schema-on-read 推断出的列），就要走通用的多值/空值路径，性能会明显下降。这也是「先建模、再查询」仍然成立的原因。

**实践/追问**：追问「ES|QL 和 ClickHouse 的向量化是一回事吗？」——思想相同（列式 + 批处理 + 算子流水线），但 ES|QL 的存储底座是 Lucene 的 doc values 与倒排，ClickHouse 是 MergeTree 列文件；前者胜在全文检索与更新语义，后者胜在纯扫描吞吐与压缩率（见第 11 章）。

### 1.4 pushdown：哪些工作真正交给了 Lucene

**结论**：ES|QL 的性能上限取决于**有多少计算被下推到 Lucene/存储层**。能下推的过滤会在 `EsQueryExec` 里编译成 Lucene `Query`，只把命中的文档拉进计算引擎；不能下推的表达式只能在计算引擎里逐列求值。

| 类别 | 典型写法 | 下推行为 | 代价 |
| --- | --- | --- | --- |
| 比较/范围 | `status == 500`、`duration > 100` | 下推为 `TermQuery`/`RangeQuery`/BKD | 低 |
| 集合/空值 | `IN (...)`、`IS NULL` | 多数可下推 | 低 |
| 模式匹配 | `LIKE`、`STARTS_WITH`、`ENDS_WITH` | 8.19/9.1 起可下推 | 中（取决于模式选择性） |
| 正则匹配 | `RLIKE` | 下推版本需核实（按部署版本 release notes） | 高（全列扫描风险） |
| IP/地理 | `CIDR_MATCH`、`ST_*` | 可下推（8.13 起 CIDR_MATCH） | 低 |
| 全文 | `MATCH`、`MATCH_PHRASE`、`QSTR`、`KQL` | 下推为 Lucene 全文查询并计算 BM25 | 中 |
| 任意表达式 | `EVAL` 后的字段过滤、正则函数、字符串拼接 | **不下推**，计算引擎求值 | 高（全列扫描） |
| 跨索引关联 | `LOOKUP JOIN` | 不走 Lucene join，走 lookup 服务批量查询 | 取决于基数 |

**机制**：优化器先做「谓词下推」把 `WHERE` 尽量推到 `FROM` 之后、`EVAL` 之前；再做「列裁剪」只保留后续用到的字段；`STATS` 会拆成数据节点部分聚合 + 协调节点最终聚合；`SORT + LIMIT` 合成 TopN。

**边界/代价**：**在 `EVAL` 之后过滤通常无法下推**。例如 `| EVAL day = DATE_TRUNC(1 day, @timestamp) | WHERE day == "2026-11-30"` 会先算整列再过滤；写成 `| WHERE @timestamp >= "2026-11-30" AND @timestamp < "2026-12-01"` 才能利用索引。这是一个非常常见的性能事故。

**实践/追问**：用 `PROFILE` 看 `LuceneSourceOperator` 的 `processed` 行数——如果它等于索引总文档数，说明过滤基本没下推。追问「为什么 `MATCH` 比 `LIKE '%foo%'` 快？」——前者走倒排 + BM25，后者即使下推也只能做代价很高的 wildcard/automaton 匹配。

### 1.5 与 DSL 的关系：共用 Lucene，不共用 API

**结论**：ES|QL 与 DSL **最终都编译成 Lucene 查询**，所以同一个过滤条件在两者下的召回集合一致；但它们的 API 表面、能力边界与调优手段完全不同。

| 维度 | Query DSL | ES\|QL |
| --- | --- | --- |
| 入口 | `_search`、`_msearch`、`_bulk`、`_update_by_query` 等 | `POST /_query`（可 `format=txt/csv/json`） |
| 读写 | 读 + 写（update/delete by query、bulk） | **只读** |
| 查询形态 | JSON 树，嵌套 bool/agg | 管道文本，线性可读 |
| 聚合 | 聚合桶、子聚合、管道聚合，控制最细 | `STATS … BY`、`INLINE STATS`，表达力较弱但组合自由 |
| 相关性调优 | `function_score`、`rescore`、`script_score`、字段 boost、`minimum_should_match` | 仅 `MATCH` 等函数的有限参数；**不能写脚本打分** |
| 分页 | `from/size`、`search_after`、PIT、scroll | `LIMIT`；深分页需借助 `SORT` + 游标式翻页（无 scroll） |
| 事务/一致性 | 无跨文档事务，但有 refresh/visibility 语义 | 同左；额外有「部分结果」语义（见 2.4） |
| 适合 | 写入、建模、精细召回/排序、管理 API | 分析、日志探索、告警、跨源关联、时序 |

**边界**：ES|QL 不支持 `nested` 查询的完整语义、不支持 `has_child/has_parent`、不支持 script 查询、不支持 `collapse`。遇到这些需求不要硬套 ES|QL，直接在 DSL 里写。

**实践/追问**：追问「ES|QL 会不会让 DSL 消失？」——不会。Elastic 的定位是「DSL 是底层协议，ES|QL 是面向分析者的高层语言」；所有 ES|QL 请求本身也是 JSON，最终仍由同一套 search 基础设施执行。

### 1.6 适用与不适用

| 场景 | 是否适合 ES\|QL | 理由 |
| --- | --- | --- |
| 日志探索（过滤 + 聚合 + top N） | ✅ 很适合 | 一条语句替代「DSL 聚合 + 客户端后处理」 |
| 告警规则（阈值/同比/分组） | ✅ 适合 | 可保存为规则查询，9.x 的 alerting 原生支持 ES\|QL |
| 安全分析（多源关联、lookup enrich） | ✅ 适合 | `LOOKUP JOIN` + `IN` 子查询 + `DISSECT/GROK` |
| 指标分析（TSDB/PromQL） | ✅ 适合 | `TS` + `RATE` + `TBUCKET`，9.5 起 PromQL GA |
| 跨集群/跨存储关联 | ⚠️ 有条件 | CCS 可用；S3 联邦仍为技术预览（第 6 章） |
| 文档写入/更新/删除 | ❌ 不支持 | 只读语言 |
| 复杂相关性调优 | ❌ 不适合 | 无 function_score/script_score/rescore |
| 强事务、账务、订单状态机 | ❌ 不适合 | ES 本身就不是事务数据库 |
| 高频单文档点查 | ❌ 不适合 | 走 `GET /_doc/{id}` 或 `mget` 更直接 |

**实践/追问**：面试里把 ES|QL 说成「Elastic 版 SQL」会立刻暴露没上手过。准确说法是：**管道式、只读、面向分析与可观测性的查询语言，语法借用了 SQL 的直觉，但执行模型是列式算子流水线**。

---

## 2. 语法与命令：一条查询的逐行拆解

### 2.1 命令全景

ES|QL 的命令分四类：**源命令**（产生表）、**处理命令**（变换表）、**聚合命令**（压缩行）、**输出/关联命令**。

| 命令 | 类别 | 作用 | 典型写法 |
| --- | --- | --- | --- |
| `FROM` | 源 | 从索引/别名/视图/数据集读数据，支持多源与子查询 | `FROM logs-*, metrics-*` |
| `TS` | 源 | 从时间序列索引读数据，启用时序聚合 | `TS metrics-*` |
| `ROW` | 源 | 构造一行常量，常用于测试函数 | `ROW x = 1, y = "a"` |
| `SHOW` | 源 | 查看元信息（如 `SHOW INFO`） | `SHOW INFO` |
| `WHERE` | 处理 | 过滤行 | `WHERE status >= 500` |
| `EVAL` | 处理 | 新增/覆盖列 | `EVAL ms = duration * 1000` |
| `KEEP` / `DROP` | 处理 | 选列/删列（列裁剪） | `KEEP @timestamp, message` |
| `RENAME` | 处理 | 重命名列 | `RENAME old AS new` |
| `DISSECT` | 处理 | 按分隔符模式拆字段（快，无正则） | `DISSECT message "%{ip} %{method} %{path}"` |
| `GROK` | 处理 | 按正则模式拆字段（灵活，较慢） | `GROK message "%{IP:ip} %{WORD:method}"` |
| `ENRICH` | 处理 | 用 enrich policy 补列 | `ENRICH policy ON key` |
| `LOOKUP JOIN` | 关联 | 左外连接 lookup 索引 | `LOOKUP JOIN hosts ON host.id` |
| `STATS` | 聚合 | 分组聚合，输出每组一行 | `STATS c = COUNT(*) BY service` |
| `INLINE STATS` | 聚合 | 聚合结果作为新列**附加**，不压缩行 | `INLINE STATS avg = AVG(ms) BY service` |
| `SORT` | 处理 | 排序 | `SORT @timestamp DESC` |
| `LIMIT` | 处理 | 截断行数（默认 1000） | `LIMIT 100` |
| `LIMIT BY` | 处理 | 每组取前 N 行 | `LIMIT 3 BY service` |
| `FORK` | 分支 | 同一输入并行跑多条子管道并合并 | `FORK (STATS a=COUNT(*)) (STATS b=SUM(x))` |
| `RERANK` | 处理 | 调推理端点做语义重排 | `RERANK "query" ON title` |
| `COMPLETION` | 处理 | 调 LLM 生成列 | `COMPLETION prompt WITH {"inference_id":"llm"} AS answer` |
| `PROMQL` | 源/处理 | 在 ES\|QL 中执行 PromQL | `PROMQL index=metrics-* ...` |
| `MV_EXPAND` | 处理 | 多值列展开成多行 | `MV_EXPAND tags` |
| `CHANGE_POINT` | 处理 | 变化点检测 | `CHANGE_POINT value ON @timestamp` |

### 2.2 一条完整可执行查询

目标：找出过去 24 小时内错误数超过 100 的服务，给出错误数与 P95 延迟，并附带服务负责人（来自 lookup 索引）。

```json
POST /_query?format=txt
{
  "query": """
FROM logs-*
| WHERE @timestamp >= NOW() - 24 hours
    AND log.level == "error"
    AND service.name IS NOT NULL
| EVAL is_5xx = response.status_code >= 500
| STATS errors = COUNT(*),
        server_errors = COUNT(*) WHERE is_5xx,
        p95_ms = PERCENTILE(duration_ms, 95)
    BY service.name
| WHERE errors > 100
| LOOKUP JOIN service_owners ON service.name
| KEEP service.name, errors, server_errors, p95_ms, owner, team
| SORT errors DESC
| LIMIT 10
"""
}
```

结果（`format=txt`，节选）：

```text
service.name | errors | server_errors | p95_ms | owner  | team
checkout     | 1842   | 903           | 812.4  | lin.w  | payments
gateway      | 611    | 88            | 233.1  | zhao.y | platform
```

> 写法说明：`"""…"""` 是 Kibana Dev Tools 对多行字符串的语法糖；直接用 curl/客户端调 `_query` 时，要把它改成标准 JSON 字符串（换行写成 `\n`）。下文的视图与数据集示例同理。

逐行解释：

| 行 | 做了什么 | 容易被忽略的点 |
| --- | --- | --- |
| `FROM logs-*` | 选定数据源，解析为具体索引/数据流 | 通配符在 9.x 不允许未加引号的括号（9.0 breaking change） |
| `WHERE @timestamp >= NOW() - 24 hours` | 时间过滤，下推为 range 查询 | 用 `NOW() - 24 hours` 而不是 `DATE_TRUNC` 后再过滤，才能下推 |
| `AND log.level == "error"` | 等值过滤 | `log.level` 是带点字段名，ES\|QL 直接支持 |
| `EVAL is_5xx = ...` | 新增布尔列 | `EVAL` 在过滤之后，避免对全量数据计算 |
| `STATS … WHERE is_5xx` | **带条件的聚合**（per-aggregation WHERE，8.16 起） | 比 `SUM(CASE WHEN …)` 更直观，也更容易优化 |
| `BY service.name` | 分组键 | 高基数分组是内存杀手，必要时先 `LIMIT BY` 或采样 |
| `WHERE errors > 100` | 聚合后过滤（HAVING 语义） | 这个过滤在 `STATS` 之后，不能下推到 Lucene |
| `LOOKUP JOIN service_owners ON service.name` | 左外连接 lookup 索引 | lookup 索引必须 `index.mode: lookup`，且 join 键不能是多值（见 3.1） |
| `KEEP …` | 列裁剪，减少输出与网络 | 放在 JOIN 之后可去掉 lookup 索引带来的无用列 |
| `SORT errors DESC` | 排序 | 与 `LIMIT` 合并为 TopN |
| `LIMIT 10` | 截断 | 不写 `LIMIT` 时默认只返回 **1000** 行，不是全量 |

### 2.3 表达式、类型与函数

| 主题 | 规则 | 例子 |
| --- | --- | --- |
| 字段引用 | 直接写字段名；带点字段名视为一个整体 | `service.name`、`@timestamp` |
| 字符串 | 双引号；单引号不是字符串 | `"error"` |
| 类型转换 | `::` 显式转换 | `"200"::integer`、`@timestamp::date` |
| 空值 | `NULL` 参与运算结果为 `NULL`；用 `COALESCE` 兜底 | `COALESCE(owner, "unknown")` |
| 多值 | 数组字段是「多值列」，多数标量函数逐值作用 | `MV_COUNT(tags)`、`MV_EXPAND(tags)` |
| 时间 | `NOW()`、`DATE_TRUNC`、`TBUCKET`、`TRANGE` | `TBUCKET(5 minutes)` |
| 全文 | `MATCH`、`MATCH_PHRASE`、`QSTR`、`KQL` | `WHERE MATCH(message, "timeout")` |
| 正则 | `LIKE`（通配）、`RLIKE`（正则） | `WHERE message LIKE "*timeout*"` |

### 2.4 四个常见坑

1. **默认 `LIMIT 1000`**：不写 `LIMIT` 不等于全量。做导出/对账时必须显式放大或分页。
2. **部分结果（partial results）**：从 **8.19** 起，ES|QL 默认**返回部分结果**而不是整体失败。分片故障时你可能拿到「少了几个分片」的聚合值。对账类查询要设 `allow_partial_results=false`（请求级）或 `esql.query.allow_partial_results=false`（集群级）。
3. **`WHERE` 位置决定性能**：过滤尽量写在 `EVAL`/`STATS` 之前，且只引用原始字段。
4. **`LOOKUP JOIN` 会放大行数**：lookup 侧一个键匹配多条文档时，输出是**笛卡尔组合**，不是「取第一条」。join 前先确认 lookup 索引的键唯一性。

**实践/追问**：追问「ES|QL 能不能做深分页？」——没有 `from/size` 与 scroll，通常用「按排序键递增 + `WHERE sort_key > last` + `LIMIT n`」的游标式翻页；这也是它面向分析而非列表页的体现。

---

## 3. 关键字能力：JOIN、子查询、视图、schema-on-read、LIMIT BY、FORK

### 3.0 能力与状态总表

| 能力 | 引入 / GA | 9.6 状态 | 适用 | 主要限制 |
| --- | --- | --- | --- | --- |
| `LOOKUP JOIN`（单字段） | 9.0 预览；**9.1 GA**（8.19 同步） | GA | 用维表补列（主机、资产、负责人） | lookup 索引必须 `index.mode: lookup`；索引名不能带通配符/远程前缀 |
| 多字段 join | 9.2 GA | GA | 复合键 | 字段必须两侧同名或显式 `RENAME` |
| 表达式谓词（`>`, `!=`…） | 9.2 预览 | **预览** | 区间匹配（SLA 阈值、价格有效期） | 每个字段名只能出现在一侧 |
| 全文谓词（`MATCH`） | 9.3 预览 | **预览** | 维表侧全文匹配 | 至少一个条件关联左右两侧 |
| `_coordinator:` 协调节点模式 | 9.6 | Serverless **GA**；Stack 侧文档标 **Planned** | lookup 索引只在协调集群 | 仅 Enterprise；跨集群需显式前缀 |
| `FROM` 子查询 | 9.x | GA | 多源分别过滤后再合并 | 各分支列类型需兼容 |
| `IN` / `NOT IN` 子查询 | 9.6 GA | GA | 动态白/黑名单 | 子查询须单列（9.6 起支持多列返回） |
| Logical Views | 9.6 GA | GA | 复用查询、统一口径 | 视图只读；按调用者权限执行 |
| schema-on-read | 9.4 | GA | 查询未映射字段 | 无法下推、类型靠推断、性能差 |
| `LIMIT BY` | 9.x | GA | 每组 Top N | 需先 `SORT` 才有确定语义 |
| `FORK` | 9.1 预览；**9.4 GA** | GA | 一次扫描多路聚合 | 默认最多 8 个分支；9.4/9.5 不允许多个 `FORK` 串联 |

### 3.1 LOOKUP JOIN：左外连接一张「维表索引」

**结论**：`LOOKUP JOIN` 用 lookup 索引给主表补列，语义是**左外连接**——左表每一行都保留，匹配不到时新增列为 `null`；匹配到多条时输出多行（笛卡尔放大）。它替代了过去「enrich policy + ingest pipeline」的很多场景，但**只适合「小维表 × 大事实表」**。

```mermaid
sequenceDiagram
    participant C as 协调节点
    participant L as 左表分片（logs-*）
    participant K as lookup 索引分片
    C->>L: 执行 FROM + WHERE，取回一批 Page（含 join key）
    C->>C: 收集本批去重后的 key 集合
    C->>K: 按 key 批量查询（terms/query）
    K-->>C: 匹配文档（可能一个 key 多条）
    C->>C: 按 key 做哈希连接，左表行 × 匹配行
    C-->>C: 进入后续算子（KEEP/SORT/LIMIT）
```

**机制**：lookup 索引走 `index.mode: lookup`，其存储与查询路径为「按键批量取文档」优化，而不是常规检索；协调节点按批收集 key、批量查询、内存哈希连接。因此 join 的成本约等于 `左表行数 / 批大小 × 一次 lookup 查询`，与左表总量线性相关。

**边界/代价**：

- lookup 索引**必须是具体索引名或别名**，不支持通配符，也不支持 `remote:` 前缀；跨集群时 lookup 索引必须存在于每个参与的远程集群，或者用 `_coordinator:` 把 lookup 拉回协调集群（9.6 Serverless GA，Stack 侧仍标 Planned）。
- join 键是**多值字段时不会匹配**（新增列为 `null`），需要先 `MV_EXPAND` 或改模型。
- 匹配多条 → 行数放大；做聚合前务必确认维表键唯一。
- lookup 索引是维表，规模应远小于事实表；**不要拿它做「大表 join 大表」**——ES|QL 没有分布式 shuffle join。
- 表达式谓词与全文谓词仍是预览（9.2/9.3 起），生产使用要接受行为变化。

**实践/追问**：追问「LOOKUP JOIN 和 ENRICH 怎么选？」——`ENRICH` 基于 enrich policy（本质是预构建的 lookup 索引，按 match/range 匹配），适合静态维表且与 ingest 复用；`LOOKUP JOIN` 更灵活（多字段、表达式、可查任意 lookup 索引、可与 `STATS` 组合），但只存在于查询期。新项目优先 `LOOKUP JOIN`。

### 3.2 FROM 子查询与多源 FROM

两种写法容易混淆。**多源 `FROM`** 是一个扫描列表，所有源共享后续处理：

```esql
FROM logs-2026.11.*, metrics-*
| STATS c = COUNT(*) BY service.name
```

**`FROM` 子查询**是每个分支独立过滤/聚合，再按 UNION ALL 合并：

```esql
FROM (FROM logs-* | WHERE log.level == "error" | STATS e = COUNT(*) BY service.name),
     (FROM metrics-* | WHERE metricset.name == "transaction" | STATS e = COUNT(*) BY service.name)
| STATS total = SUM(e) BY service.name
```

| 写法 | 语义 | 适用 |
| --- | --- | --- |
| `FROM a, b` | 一个扫描列表，字段取并集 | 同构数据（同类日志滚动索引） |
| `FROM (…), (…)` | 各分支独立执行后 UNION ALL | 异构数据、不同过滤/聚合口径 |
| `FROM view_name` | 引用 Logical View | 复用与治理（见 3.3） |

**边界**：子查询分支的列名与类型必须兼容；不兼容的列会被补 `null` 或直接报错。`FROM` 子查询不是相关子查询，不能引用外层字段。

### 3.3 Logical Views：把查询变成「虚拟索引」

**结论**：Logical View 是**保存下来的 ES|QL 查询**，可以像索引一样出现在 `FROM` 里；它不物化数据，每次查询都基于实时数据、以**调用者权限**执行。9.6 GA。

```json
PUT _query/view/error_by_service
{
  "query": """
FROM logs-*
| WHERE log.level == "error"
| STATS errors = COUNT(*), p95 = PERCENTILE(duration_ms, 95) BY service.name
"""
}
```

```esql
FROM error_by_service
| WHERE errors > 100
| SORT errors DESC
```

**机制**：视图在分析阶段被展开（inline）进查询计划，等价于把视图文本拼进去；因此优化器仍能做谓词下推与列裁剪。权限按「调用者」而非「创建者」检查，避免视图成为越权读取的跳板（对比 SQL 的 `SECURITY DEFINER` 视图）。

**边界/代价**：视图是逻辑复用，**没有物化与缓存收益**；每次查询仍扫描底层索引。视图嵌套过深会让 `PROFILE` 难以阅读；视图改名/删除会影响所有引用方，需要像 API 一样治理。

**实践/追问**：追问「视图能不能当物化视图用？」——不能。需要预聚合就建独立索引（transform 或写入时聚合），视图只解决「口径复用」。

### 3.4 schema-on-read：查询未映射字段

**结论**：9.4 起，ES|QL 可以查询、过滤、聚合**存在于文档中但没有显式 mapping** 的字段，类型在查询时推断。这把「先改 mapping 再查」变成了「先查再决定是否建模」。

**机制**：分析阶段从索引的 `_source`/字段上限信息里发现未映射字段，给它推断一个类型（字符串/数字/布尔/日期），然后在计算引擎里按该类型求值；由于没有索引结构，**这类字段的过滤无法下推**，只能扫描。

**边界/代价**：

| 限制 | 影响 |
| --- | --- |
| 无法下推 | 大索引上过滤未映射字段 = 全列扫描 |
| 类型推断可能错 | `"00123"` 可能被当字符串，聚合结果不符合预期 |
| 字段爆炸风险 | 动态字段过多会撑大 mapping 与集群状态 |
| 不支持所有类型 | 复杂对象/嵌套仍需显式映射 |

**实践/追问**：正确姿势是「用 schema-on-read 做探索，确认价值后补 mapping 并 reindex」。把它当成「永久免建模」是事故的开始。

### 3.5 LIMIT BY：每组 Top N

```esql
FROM logs-*
| WHERE log.level == "error"
| SORT @timestamp DESC
| LIMIT 3 BY service.name
| KEEP service.name, @timestamp, message
```

**语义**：先按 `SORT` 的顺序，在每个 `BY` 分组内取前 N 行。**没有 `SORT` 时结果不确定**——不要依赖「默认顺序」。

**边界**：`LIMIT BY` 是「每组截断」，不是窗口函数；需要「组内排名/累计」时用 `INLINE STATS` + 过滤，或者退回 DSL 的 `terms` + `top_hits`。

**实践/追问**：追问「`LIMIT BY` 和 `STATS` + `TOP` 的区别」——前者保留原始行（适合「每个服务最近 3 条错误日志」），后者只保留聚合值（适合「每个服务的错误总数」）。

### 3.6 FORK：一次输入，多路输出

**结论**：`FORK` 把同一份输入复制到多条子管道并行执行，结果按 `UNION ALL` 合并，并附加 `_fork` 列标识来源。适合「一次扫描同时算总量与 TopN」这类需求。

```esql
FROM books METADATA _score
| WHERE author:"Faulkner"
| EVAL score = ROUND(_score, 2)
| FORK (SORT score DESC | LIMIT 5 | KEEP author, score)
       (STATS total = COUNT(*))
| SORT _fork, score DESC
```

| 维度 | 规则 |
| --- | --- |
| 状态 | 9.1~9.3 预览，**9.4 GA** |
| 分支上限 | 默认 8 个（`esql.query.max_branch_count_per_merge`） |
| 列对齐 | 同名同类型；缺失列补 `null` |
| 行顺序 | 分支内有序，跨分支可能交错；用 `SORT _fork` 归组 |
| 9.4/9.5 限制 | 一条查询里不支持多个 `FORK`；9.6 起允许非连续管道中的多个 `FORK` |
| 打分 | `FORK` 后若分支含 `LIMIT`/`STATS`，全文检索退化为 runtime search，**不再贡献 `_score`** |

**边界**：`FORK` 不是「并行加速开关」——它复制输入，分支越多内存与 CPU 越高；在 9.1~9.3 预览期每个分支还有隐式 `LIMIT 1000`，升级到 9.4 后该隐式限制消失，**结果集可能突然变大**，这是升级回归测试的必查项。

**实践/追问**：追问「`FORK` 与 `FROM` 子查询的区别」——子查询是**不同数据源/不同过滤**各跑各的；`FORK` 是**同一份已过滤输入**分叉，适合对比多种聚合口径，且只扫描一次。

---

## 4. 全文检索与打分：与 DSL 的一致性边界

### 4.1 四个检索函数

| 函数 | 语义 | 例子 |
| --- | --- | --- |
| `MATCH(field, query)` | 对字段做分析后的全文匹配，返回布尔并参与打分 | `WHERE MATCH(message, "connection timeout")` |
| `MATCH_PHRASE(field, query)` | 短语匹配（位置连续） | `WHERE MATCH_PHRASE(message, "connection timeout")` |
| `QSTR("query string")` | 复用 Lucene query_string 语法 | `WHERE QSTR("status:500 AND service:checkout")` |
| `KQL("kql")` | 复用 Kibana Query Language | `WHERE KQL("log.level : \"error\"")` |

这些函数在 8.17 之后逐步下推到 Lucene；9.0 起 `KQL` 函数进入技术预览。它们与 DSL 的 `match`/`match_phrase`/`query_string` 使用**同一套分析器与 BM25**，因此同一个查询文本的召回与排序应当一致。

### 4.2 拿到分数：METADATA _score

ES|QL 默认不返回 `_score`，必须显式声明：

```esql
FROM articles METADATA _score
| WHERE MATCH(title, "elasticsearch query") OR MATCH(body, "esql")
| EVAL score = ROUND(_score, 3)
| SORT _score DESC
| KEEP title, score
| LIMIT 10
```

三个细节：

1. `METADATA _score` 是**源命令的一部分**，不能在中途 `KEEP _score` 凭空拿到。
2. 只有查询里存在全文函数时 `_score` 才有意义；纯过滤查询的分数通常是 0 或常量。
3. 一旦进入 `STATS`，分数就没有承载行，聚合结果里不会保留 `_score`；需要「先取 TopN 再聚合」时用 `FORK` 或子查询。

### 4.3 与 DSL 打分结果的一致性

| 维度 | 是否一致 | 说明 |
| --- | --- | --- |
| 分析器/分词 | ✅ 一致 | 共用 mapping 中的 analyzer |
| BM25 参数（k1/b） | ✅ 一致 | 共用索引级 similarity 设置 |
| 查询改写（同义词、停用词） | ✅ 一致 | 共用 analysis chain |
| 字段 boost | ⚠️ 部分 | `MATCH` 支持有限参数；复杂 boost 需 DSL |
| `function_score`/`rescore` | ❌ 不支持 | 排序调优必须回 DSL |
| 多字段融合（RRF） | ⚠️ 需 `FUSE` | ES\|QL 提供 `FUSE` 做混合检索融合，但不是 DSL 的 `rrf` 逐参数等价 |
| 分片间 IDF | ✅ 默认一致 | 两者默认都不做全局 IDF 预查询；ES\|QL 未暴露 `dfs_query_then_fetch` 参数 |

**结论**：**召回一致，排序「基本一致但不可承诺完全一致」**——因为 ES|QL 的 TopN 与 DSL 的 collector 可能在「同分文档的 tie-break」上不同。对排序有强契约的业务（搜索页）仍应使用 DSL 并写排序回归测试。

**边界/代价**：ES|QL 没有 `explain` 式的打分解释；调相关性时要回到 DSL 的 `_explain` 与 `search profiler`。

**实践/追问**：追问「ES|QL 能不能替代搜索页的查询？」——可以承担「召回 + 粗排 + 聚合」，但精排（function_score、rescore、脚本）仍建议 DSL；混合检索可以用 ES|QL 的 `FUSE` 把 BM25 与 kNN 结果融合（向量细节见 [vector-search-and-hybrid.md](vector-search-and-hybrid.md)）。

---

## 5. 时序与 PromQL：从 TS 命令到 Grafana 迁移

### 5.1 TS 命令：两级聚合

**结论**：`TS` 是专门面向 **TSDS（time series data stream）** 的源命令。它要求索引处于 `time_series` 模式（有 `@timestamp`、维度字段与指标字段），并把聚合拆成两级：

- **内层**：对每个时间序列（`_tsid`）单独计算，如 `RATE(counter)`、`AVG_OVER_TIME(gauge)`；
- **外层**：跨序列聚合，如 `SUM(...) BY host.name, TBUCKET(5m)`。

```esql
TS metrics-*
| WHERE TRANGE(1 hour)
| STATS requests = SUM(RATE(http_requests_total)),
        avg_latency = AVG(AVG_OVER_TIME(request_duration_ms))
    BY host.name, bucket = TBUCKET(5 minutes)
| SORT bucket DESC, requests DESC
```

| 函数/命令 | 作用 | 注意 |
| --- | --- | --- |
| `RATE(counter)` | 计数器每秒速率，自动处理 reset | 只对 counter 语义正确 |
| `*_OVER_TIME` | 在时间窗口内聚合（`AVG_OVER_TIME`、`MAX_OVER_TIME`、`PERCENTILE_OVER_TIME`…） | 9.3 扩充了方差/标准差/分位/导数 |
| `TBUCKET(span)` | 时间桶对齐 | 只能用于 `TS` 查询的分组 |
| `TRANGE(start, end)` | 时间范围过滤（相对/绝对） | 比裸 `@timestamp` 更符合 TSDB 剪枝 |
| `DERIV` | 线性回归求导 | 适合趋势而不是计数器 |
| 滑动窗口 | `AVG_OVER_TIME(x, 1h)` 在 5m 桶上滑动 | 两阶段计算，避免重复扫描 |

**版本状态**：`TS` 与 `RATE`/`TBUCKET` 在 **9.2 技术预览**，**9.4 GA**；9.3 把时序查询延迟降低约 5 倍并补齐函数库；9.4 起 TSDB 存储全面列式（维度与指标只存 doc values）。

**边界/代价**：`TS` 只能用于 TSDS；普通索引会报错。TSDB 要求写入按 `_tsid` 有序、维度基数可控；高基数维度会让 `_tsid` 数量爆炸，压缩率与查询并行度都会下降。

### 5.2 PromQL：9.5 GA，但别把它当 ES|QL 的子集

**结论**：9.4 以技术预览引入原生 Prometheus/PromQL 支持，**9.5 GA**：包括 `PROMQL` 命令、Prometheus HTTP API（`/api/v1/query`、`/api/v1/query_range`、`/api/v1/metadata`）以及 **remote write v1** 摄入。官方口径：9.5 覆盖真实语料中 80%+ 的 PromQL 工作流；**9.6 覆盖 top 100 Grafana 仪表盘查询的 92%**（9.4 为 43.4%）。

```http
# Prometheus remote write 直写（9.5 GA）
POST /_prometheus/api/v1/write
Content-Encoding: snappy
Content-Type: application/x-protobuf

# 即时查询
POST /_prometheus/api/v1/query
{"query": "rate(http_requests_total[5m])", "time": "2026-11-30T12:00:00Z"}
```

```esql
PROMQL index=metrics-* start="2026-11-30T00:00:00Z" end="2026-11-30T12:00:00Z" step="1m"
       sum(rate(http_requests_total{job="api"}[5m])) by (instance)
| RENAME value AS rps
| WHERE rps > 100
```

> `PROMQL` 命令的参数顺序与可选项以当前版本参考文档为准（9.5 GA 的是 HTTP API 与 remote write，命令本身也在同一版本 GA）。

**机制**：PromQL 与 ES|QL 共用同一套 TSDB 存储与向量化计算引擎；PromQL 的 selector 被翻译成对 TSDB 的扫描与聚合，标签映射为维度字段。因此同一份指标既能被 PromQL 查（兼容 Grafana），也能被 ES|QL 查（与日志关联）。

**边界/代价**：

| 限制 | 说明 |
| --- | --- |
| 仅指标 | PromQL 只能查 TSDB 指标，不能查日志/文档 |
| 语法覆盖非 100% | 9.6 为 92%（top 100 Grafana 查询），长尾函数仍可能不支持 |
| remote write 版本 | 9.5.x 明确拒绝 remote write 2.0 请求（9.5.5 release notes） |
| 语义差异 | `histogram_quantile` 等对原生直方图有版本要求；counter/gauge 类型必须正确 |
| 迁移成本 | Grafana 数据源、告警规则、Recording rules 都要逐项验证 |

**实践/追问**：追问「有了 PromQL，ES 能替代 Prometheus 吗？」——对「指标 + 日志 + 追踪统一存储与关联」的场景，ES 的卖点是**一个集群、一门 ES|QL、一套权限**；但 Prometheus 生态（exporter、Operator、recording rules、长期社区习惯）仍是护城河。合理答案是「可以合并，但要按 Grafana 查询覆盖率做验收」，而不是「全面替代」。

---

## 6. 数据联邦：9.6 的 S3 原位查询

### 6.1 改变了什么

**结论**：9.6 的 **ES|QL Data Federation（技术预览）** 允许直接查询 S3 上的 **Parquet / CSV / TSV / NDJSON** 文件，**不写入索引**；查询语法、Kibana 工作流与查索引数据一致，并且可以和索引数据在一条查询里关联。

它改变的是「冷数据的可达性」：归档在 S3 的 CloudTrail、历史日志、供应商数据不再需要先 ETL 进 ES 才能分析。

### 6.2 三个对象：data source、dataset、view

第一步，注册 data source（S3 的端点、区域与凭证；具体请求字段以 `_query/data_source` API 文档为准）。第二步，注册 dataset：

```json
PUT _query/dataset/cloudtrail_parquet
{
  "data_source": "my_s3",
  "resource": "s3://audit-archive/cloudtrail/2026/**/*.parquet",
  "settings": { "format": "parquet" }
}
```

第三步，像查索引一样查它：

```esql
FROM cloudtrail_parquet
| WHERE eventName == "ConsoleLogin"
| STATS logins = COUNT(*) BY sourceIPAddress
| SORT logins DESC
| LIMIT 10
```

**机制**：dataset 是「命名了的外部数据」，在索引命名空间里与索引、别名、视图并列；查询时优化器把外部扫描拆成独立分支，做**分区/目录裁剪**（按时间路径跳过不相关文件）与 **Parquet 谓词下推**（利用 row group 统计）；`MATCH`/`MATCH_PHRASE` 在外部数据集上也可用（预览），返回相关性分数。

### 6.3 边界：不落库不等于没有代价

| 维度 | 边界 | 工程影响 |
| --- | --- | --- |
| 许可 | **Enterprise 订阅** | 非企业版不可用 |
| 部署形态 | 9.6 技术预览**仅 Stateful（ECH/自建）**，Serverless「coming soon」 | 不能默认全形态可用 |
| 数据源 | **仅 Amazon S3** | 其他对象存储需等后续 |
| 状态 | 技术预览 | 行为/API 可能变化，不进关键链路 |
| 性能 | 受 S3 延迟、GET 请求数、文件数影响；无索引级剪枝 | 大范围扫描慢，需分区裁剪 + 列裁剪 |
| 权限 | 数据源凭证 + ES 角色；**没有行级安全** | 不能把联邦查询直接暴露给多租户 |
| 格式 | 只读；schema 靠推断或声明；不支持更新 | 不适合作为主存储 |
| 成本 | S3 请求费 + 跨区流量 | 高频查询可能比入索引更贵 |

**实践/追问**：正确用法是「**冷归档 + 热索引**」：最近 7~30 天入 ES 走常规检索，更早的数据留在 S3，用联邦查询做追溯与合规审计；并在 view 里封装好过滤条件，避免每个分析师都写一遍路径。追问「联邦查询能不能替代 reindex？」——不能，它不建立索引、不做持久化优化，重复查询会重复付费。

---

## 7. Columnar Mode：不建倒排之后

### 7.1 结论：把「文档存储」切换成「列存储优先」

**结论**：Columnar Mode 是 9.5 引入的**可选索引模式**（技术预览）：每个字段只以 **doc values** 形式存一份，**默认不建倒排索引**；mapping 强制扁平化（object/passthrough 自动展开），多值字段保留原始顺序，`nested` 不支持。它的目标是「更小的存储、更快的分析扫描、更长的保留」，而不是替代搜索型索引。

```json
PUT logs_archive_2026
{
  "settings": { "index.mode": "columnar" },
  "mappings": {
    "properties": {
      "@timestamp": { "type": "date" },
      "service":    { "type": "keyword" },
      "status":     { "type": "integer" },
      "duration_ms":{ "type": "double" }
    }
  }
}
```

需要全文检索的 `message` 字段不要放进纯 `columnar` 索引——用 `logsdb_columnar`，它会为 message 保留一个倒排索引。

`logsdb_columnar` 是它的日志专用 profile：**只为 `message` 保留一个倒排索引**，其余字段全列式——这样全文检索仍然快，存储却显著下降。

### 7.2 与 doc values 的区别：不是「有没有列存」，而是「要不要倒排」

这是最容易答错的一点：

| 维度 | 传统索引（standard/logsdb） | Columnar Mode |
| --- | --- | --- |
| doc values | **有**（排序/聚合用） | **有，且是唯一存储** |
| 倒排索引 | **有**（全文/等值过滤） | **默认没有**（`logsdb_columnar` 仅 message 有） |
| BKD 树 | 数值/地理字段有 | 默认没有 |
| 字段存储份数 | 倒排 + doc values（+ stored fields） | 1 份列存（`_source` 另计） |
| 过滤方式 | 倒排/BKD 精确定位 | **扫描 doc values + skipper 跳读** |
| 适用查询 | 点查、全文、范围 | 大范围扫描、聚合、分析 |
| 写入成本 | 建倒排 + doc values | 只写 doc values，索引更快 |
| 更新成本 | 段合并重建倒排 | 段合并重写列文件（无倒排重建） |

**机制**：为了让「没有倒排也能查」，Elastic 做了两件事：① Lucene doc values API 支持**批量读取**（以前只能逐文档 lookup），ES 自己的 doc values 格式也支持 bulk read；② 引入 **doc value skippers**（分层的跳表结构），让范围过滤可以跳过大量 doc ID。这两点是 Columnar Mode 能成立的前提。

### 7.3 适用与不适用

| 场景 | 建议 | 原因 |
| --- | --- | --- |
| 日志长期归档 + 聚合分析 | ✅ `logsdb_columnar` | 保留 message 倒排，全文检索不受影响 |
| 指标/事件宽表扫描 | ✅ `columnar` | 列裁剪 + 向量化聚合收益最大 |
| 产品目录/知识库搜索（相关性优先） | ❌ 用 standard | 需要倒排与 BM25 精细控制 |
| 高频单文档更新 | ❌ 用 standard | 列存更新/合并代价高 |
| `nested` 数据模型 | ❌ 不支持 | mapping 强制扁平化 |
| 向量检索（9.5） | ❌ 不支持 | `semantic_text`/`dense_vector` 在 Columnar Mode 不可用，后续才有向量 profile |
| 高频点查（按 `_id`） | ❌ 用 standard | 没有倒排/BKD，点查退化为扫描 |

### 7.4 opt-in 与既有索引

- **完全 opt-in**：通过 `index.mode` 在创建索引/模板时指定；既有索引**不受影响**，不需要 reindex 也不会被自动迁移。
- **可以共存**：同一集群里 standard、logsdb、time_series、lookup、columnar 索引可以并存，查询时 ES|QL/DSL 都能读。
- **不能原地切换**：已有索引不能把 `index.mode` 从 standard 改成 columnar（索引模式是创建期属性），要新建 + reindex。
- **API 不变**：文档、搜索、聚合 API 表面不变，变化在存储与执行路径。

### 7.5 状态口径：9.5 预览，9.6 的「GA」说法要打问号

- 9.5 发布博客明确写 **technical preview**，并强调「opt-in、既有索引不受影响」。
- 一篇 Elastic Search Labs 的架构文章（2026-08）写「technical preview lands in 9.5 and **GA in 9.6**」。
- 但 **9.6 官方发布博客的状态表**只把两个**新增能力**标为技术预览：`Columnar Mode: High-cardinality aggregations`、`Columnar Mode: Columnar codec`；基础 Columnar Mode 本身没有出现「GA」字样。

本文的处理：**按「9.5 技术预览、9.6 基础能力状态未明确公告」书写**，并在第 9 章把这条列为「口径冲突」的典型例子。生产采用前，以你所部署版本的 release notes 与文档 applicability 标签为准。

**实践/追问**：追问「Columnar Mode 会不会取代普通索引？」——不会。官方明确「document modes 没有被弃用」，搜索优先、频繁更新、nested、向量这些场景仍应留在文档模式。Columnar 是**多一种存储形态**，不是下一代默认。

---

## 8. Lucene 10 / ES 9 的架构与升级

### 8.1 Lucene 10 带来了什么

| 变化 | 内容 | 对 ES 的影响 |
| --- | --- | --- |
| JDK 基线 | ES 9.0 要求 **JDK 21** | 运行时升级；虚拟线程等特性可用，但 ES 未全量采用 |
| Lucene 大版本 | 9.0 内置 **Lucene 10.1.0**；9.5.6 已到 **10.5.2** | 索引格式向前兼容，但行为有 breaking change（见 8.3） |
| 并发与并行 | Lucene 10 改进 top-k 评估、并发段搜索 | 多分片/多段查询的 CPU 利用率提升 |
| 向量格式 | 标量量化、BBQ、DiskBBQ 等持续演进 | 9.0 BBQ GA；9.2 DiskBBQ；9.5 自动校准 |
| doc values 批量读 | 新增 bulk read API 与 skipper | Columnar Mode 的地基（第 7 章） |
| 分析器升级 | Snowball 词干、Persian、Nori 词典 | **已有索引可能需要 reindex** |

### 8.2 Entitlements：SecurityManager 的替代品

**结论**：Java 的 `SecurityManager` 自 JDK 17 起弃用、JDK 24 起完全禁用。ES 9.0 **永久用 Entitlements 取代 SecurityManager**：由 ES 自己实现「插件/模块可以访问哪些文件、网络、系统属性」的策略检查。

**机制**：每个模块声明自己的 entitlement policy（允许的网络出站、文件读写路径、系统属性），运行时由 ES 的检查器拦截越权访问；违规抛 `NotEntitledException`（而不是 `AccessControlException`）。

**边界/代价**：

- 第三方插件如果依赖旧 SecurityManager 行为，升级到 9.x 可能直接不可用；需要插件作者提供 entitlement 声明。
- 部分「绕过」行为（如读取用户 home 下的凭证文件）会从「静默允许」变成「显式拒绝」，需要在 `jvm.options.d` 里打补丁策略（官方 known issues 里就有 GCS ADC 的例子）。
- 它不是沙箱的等价替代：Entitlements 保护的是「模块边界」，不是「恶意代码隔离」。

**实践/追问**：追问「Entitlements 和容器隔离的关系」——互补。Entitlements 防的是插件越权访问宿主资源，容器/seccomp 防的是进程逃逸；生产上两者都要。

### 8.3 升级到 9.x 的 breaking change 清单

| 变更 | 影响 | 动作 |
| --- | --- | --- |
| Snowball 词干升级（Lucene 10） | 已有索引的分词结果可能与新版本不一致 | 受影响索引 **reindex**；`german2` 变为 `german` 别名 |
| Persian analyzer 默认加词干 | 新索引行为变化 | 需要旧行为则自定义 analyzer |
| Nori 韩语词典更新 | 分词结果变化 | 全文索引建议 reindex |
| boolean 字段的 `date_histogram` 移除 | 对布尔字段做日期直方图会报错 | 改用 `terms` 聚合 |
| rollup API 弃用告警 | 8.15 起未使用 rollup 的集群不能再新建 job | 迁移到 downsample / transform |
| `_knn_search` 移除 | 旧向量查询 API 不可用 | 改用 `knn` 检索 |
| CLDR locale 默认 | 文本日期格式/周计算变化 | 检查自定义 date format |
| TLS 1.1 移除 | 老客户端握手失败 | 升级客户端/负载均衡配置 |
| ES\|QL 部分结果默认开启（8.19 起） | 分片故障时返回不完整结果 | 对账查询显式 `allow_partial_results=false` |
| ES\|QL 索引名括号限制 | 含括号的未加引号索引模式解析失败 | 给索引名加引号 |

### 8.4 升级 checklist

1. **先读 breaking changes 页**，按「9.0 之前必须先到最后一个 8.x」的路径升级（官方明确要求）。
2. 用 Deprecation Info API 扫索引与集群设置，重点看 analysis、aggregation、rollup。
3. 对使用 Snowball/Persian/Nori 的全文索引做 reindex 演练，评估时间与磁盘。
4. 跑 ES|QL 回归：`LIMIT` 默认值、partial results、`FORK` 分支上限、lookup join 键唯一性。
5. 验证插件 entitlement：第三方插件、自定义 ingest processor、安全插件。
6. 升级后观察 `PROFILE` 与慢查询日志，确认下推行为没有退化。

**实践/追问**：追问「9.x 是 LTS 吗？」——Elasticsearch 不按 MySQL 的 LTS/Innovation 双轨命名；9.x 是滚动 minor 版本，每个 minor 有维护窗口，官方建议跟随与订阅级别匹配的最新版本。**不要套用「9.0 是 LTS」的说法**。

---

## 9. 版本时间线与「preview/GA」标注纪律

### 9.1 时间线（9.0 → 9.6）

| 版本 | 发布 | 关键里程碑 | 状态提醒 |
| --- | --- | --- | --- |
| **9.0** | 2025-04-15 | Lucene 10.1、JDK 21；`semantic_text` GA；BBQ GA；`rank_vectors` Preview（9.0 起）；ES\|QL `LOOKUP JOIN` 技术预览；Entitlements 取代 SecurityManager；Snowball 升级需 reindex；boolean `date_histogram` 移除 | 大版本，breaking change 多 |
| **9.1** | 2025 | `LOOKUP JOIN` **GA**（8.19 同步）；ES\|QL 查询日志；全文函数 GA | 8.19 是 8.x 最后一站 |
| **9.2** | 2025-10-23 | DiskBBQ；新索引默认不把向量写入 `_source`；`TS`/`RATE`/`TBUCKET`/`*_OVER_TIME` 技术预览；LOOKUP JOIN 多字段 GA、表达式预览、支持远程集群 | 时序能力起步 |
| **9.3** | 2026-02-03 | 时序查询延迟约 5×；`PERCENTILE_OVER_TIME`/`STDDEV_OVER_TIME`/`DERIV`/`TRANGE`/滑动窗口 | 时序函数补齐 |
| **9.4** | 2026-05-05 | **TS 与时间序列函数 GA**；PromQL 技术预览；schema-on-read（可查未映射字段）；原生指数直方图 GA；FIPS 140-3 | 指标能力成型 |
| **9.5** | 2026-08-04 | **Columnar Mode + Columnar Logs 技术预览**；VectorDB index mode；DiskBBQ 自动校准；**PromQL GA**（含 remote write v1、HTTP API）；ES95 codec 约 3 字节/样本 | 列式分析与 Prometheus 迁移 |
| **9.6** | 2026-11-23（Serverless） | ES\|QL **S3 数据联邦技术预览**；**Logical Views GA**；**coordinator 模式 LOOKUP JOIN Serverless GA（Stack 侧文档标 Planned）**；**IN/NOT IN 子查询 GA**；Columnar 高基数聚合/columnar codec 技术预览；PromQL 覆盖 92% | ECH/自建预计 2026-12 初 |
| 8.19.26 | 2026-11-23 | 8.x 维护版 | 与 9.5.7 同日 |

> 9.1 的精确公告日与 9.3 的日期未逐条抓取官方公告，表中 9.3 采用任务给定日期；其余日期来自官方发布博客/发布说明，见参考资料与文末声明。

### 9.2 标注纪律：四种状态，别混着说

Elastic 的文档与博客混用多个词，含义不同：

| 标签 | 含义 | 能否上生产 |
| --- | --- | --- |
| **Generally available (GA)** | 功能完整、有支持承诺、API 稳定 | 可以（仍要看订阅/部署形态） |
| **Technical preview** | 功能可用、API 可能变、不保证向后兼容 | 可以试点，不建议关键链路 |
| **Experimental** | 更早期，可能默认关闭、需要开关 | 只做评估 |
| **Planned** | 文档已写、尚未在对应形态发布 | 不能依赖 |

三个真实的口径冲突，正好用来练「标注纪律」：

1. **Columnar Mode**：9.5 博客 = technical preview；Search Labs 文章 = 9.6 GA；9.6 发布博客只把两个新增子能力标 preview。→ 结论：**基础模式按「9.5 预览、9.6 未明确 GA」处理**。
2. **coordinator 模式 LOOKUP JOIN**：9.6 发布博客 = GA（Enterprise）；官方 LOOKUP JOIN 参考页（2026-11-30 抓取）= Serverless GA、**Stack Planned**。→ 结论：**「Serverless 已 GA、Stack 9.6 待发」**，说「9.6 GA」时要补运行形态。
3. **PromQL 覆盖率**：9.5 官方说「80%+ 的真实语料工作流」；9.6 官方说「top 100 Grafana 查询的 92%，9.4 为 43.4%」。→ 两个分母不同，**不能混成「9.5 覆盖 92%」**。

**实践/追问**：面试里被问「9.6 有什么新东西」，先答三条 GA（Logical Views、IN 子查询、coordinator LOOKUP JOIN），再答一条预览（S3 联邦），最后补一句「9.6 目前只在 Serverless 上线，ECH/自建 12 月初」——这个顺序既准确又显得你真的跟过发布。

### 9.3 截至 9.6 仍在预览/实验的能力

| 能力 | 状态 | 备注 |
| --- | --- | --- |
| ES\|QL S3 数据联邦 | 技术预览 | Enterprise、Stateful、S3 only |
| Columnar Mode 基础能力 | 技术预览（口径冲突） | 9.5 起 |
| Columnar 高基数聚合 / columnar codec | 技术预览 | 9.6 |
| LOOKUP JOIN 表达式谓词 | 预览 | 9.2 起 |
| LOOKUP JOIN 全文谓词 | 预览 | 9.3 起 |
| `rank_vectors` | Preview（9.0 起） | 官方状态词是 Preview，口语「实验」不等于官方标签 |
| `_coordinator:` LOOKUP JOIN（Stack） | Planned | Serverless GA |
| Agent Builder / 多模态语义字段 | 预览 | 9.5/9.6，非本文重点 |

**纪律总结**：**「哪个版本 GA」必须以 release notes 的 Breaking changes / Features 小节 + 文档页的 applicability 标签为准；博客是二手证据，Search Labs 文章是三手。** 三者冲突时，取「最保守且注明运行形态」的写法。

---

## 10. 许可与生态：三许可、OpenSearch、Serverless

### 10.1 三许可：ELv2 / SSPL / AGPLv3

| 时间 | 事件 | 许可格局 |
| --- | --- | --- |
| 2021-01（7.11 前） | 从 Apache 2.0 改为 SSPL + Elastic License 2.0 双许可 | 源码二选一；默认发行版 ELv2；不再产出 Apache 2.0 发行版 |
| 2024-09（8.16 GA 前） | 增加 **AGPLv3** 作为源码许可选项 | 源码**三选一**：ELv2 / SSPL 1.0 / AGPLv3；发行版仍是 ELv2 |

三个许可的关键差异：

| 许可 | 性质 | 主要约束 | 对谁有影响 |
| --- | --- | --- | --- |
| **Elastic License 2.0** | 源码可见、非 OSI | 不得把产品作为托管服务提供；不得移除品牌/许可声明 | 云厂商、二次分发者 |
| **SSPL 1.0** | 源码可见、非 OSI | 提供服务时须开源「服务栈」 | 托管服务商 |
| **AGPLv3** | OSI 开源 | 修改后通过网络提供服务须开源修改 | 修改源码的产品团队 |

**边界/代价**：三许可只覆盖**源码**；Elastic 官方发行版仍是 ELv2。客户端库保持 Apache 2.0。企业采购时要区分「用发行版」「用源码自编译」「基于源码做 SaaS」三种形态，对应的义务完全不同。

**实践/追问**：追问「AGPL 是不是意味着可以随便拿去开云服务？」——不是。AGPL 要求你把修改与衍生作品同样以 AGPL 提供，商业上仍需评估；而且官方发行版不是 AGPL。这是「开源 ≠ 无条件商用」的典型。

### 10.2 OpenSearch：7.10.2 的分叉

**结论**：2021 年 Elastic 改许可后，AWS 基于 **7.10.2（Apache 2.0）** 分叉出 OpenSearch，延续 Apache 2.0。它共享同一份 Lucene 底座与大量 API，但**已经独立演进了五年左右**，不能假设「ES 的新特性 OpenSearch 都有」。

| 维度 | Elasticsearch 9.x | OpenSearch（2.x/3.x） |
| --- | --- | --- |
| 许可 | ELv2 / SSPL / AGPLv3（源码三选一） | Apache 2.0 |
| 查询语言 | DSL + **ES\|QL** + EQL + PromQL | DSL + SQL 插件 + PPL（OpenSearch 自有管道语言） |
| 全文检索 | Lucene + BM25，成熟 | Lucene + BM25，基本对等 |
| 向量 | `dense_vector`、BBQ、DiskBBQ、混合检索 | k-NN 插件（HNSW/IVF），支持混合检索 |
| 生命周期 | ILM + data stream lifecycle | ISM（Index State Management） |
| 安全 | 内置 security（免费层含基础 RBAC） | security 插件（部分能力依赖发行版） |
| 可观测性 | Elastic Agent/Integrations、APM | Data Prepper、OTel 生态 |
| 跨集群 | CCS/CCR（CCR 收费） | Cross-cluster replication（收费插件） |
| 托管 | Elastic Cloud（ECH/Serverless） | Amazon OpenSearch Service / Serverless |
| 生态惯性 | Kibana、大量现成集成 | OpenSearch Dashboards、AWS 深度集成 |

**差异的工程含义**：

- **ES|QL 是 ES 独有**：OpenSearch 没有等价物，PPL 的成熟度与函数覆盖不同；从 ES 迁到 OpenSearch，所有 ES|QL 资产要重写。
- **向量能力分叉**：ES 的 DiskBBQ/自动校准与 OpenSearch 的 k-NN 插件是两套调优模型，benchmark 不可直接对比。
- **托管绑定**：选 OpenSearch 往往等于选 AWS 托管；选 ES 往往等于选 Elastic Cloud 或自建。**许可证只是第一层，运维与支持合同才是总成本**。

**实践/追问**：追问「Apache 2.0 一定比 ELv2 好吗？」——对「要把搜索能力嵌进商业产品并对外提供」的团队，Apache 2.0 更省心；对「只是自用 + 买官方支持」的团队，ELv2 的限制通常不构成问题，而 ES 的功能与生态领先更值钱。

### 10.3 Elastic Cloud Serverless：versionless

**结论**：Serverless 不暴露版本号，功能「就绪即上线」。9.2 的发布博客就明确说「很多 9.2 功能早已在 Serverless 可用」，9.6 也是**先在 Serverless 上线**（2026-11-23），ECH/自建要等到 12 月初。

| 维度 | Serverless | ECH / 自建 |
| --- | --- | --- |
| 版本 | versionless | 明确 minor/patch |
| 功能节奏 | 持续交付，可能先于正式版 | 跟随 release |
| 容量 | 自动扩缩、按用量计费 | 自己规划节点/分片 |
| 能力差异 | 部分能力（如联邦查询）反而**未上线** | 联邦查询先支持 Stateful |
| 适用 | 不想管集群的团队、快速试验 | 合规/成本/插件定制要求高的团队 |

**边界**：Serverless 的「versionless」意味着**你不能 pin 版本，也不能假设某个 API 永远不变**；对稳定性要求极高的系统，ECH 的明确版本反而更好治理。

---

## 11. 选型对比：ES vs OpenSearch vs Solr vs ClickHouse vs pgvector/Milvus

### 11.1 第一组：全文检索三强

| 维度 | Elasticsearch 9.x | OpenSearch | Solr 9.x |
| --- | --- | --- | --- |
| 底座 | Lucene 10 | Lucene（版本滞后） | Lucene |
| 分布式 | 原生（Zen2 选主、分片复制） | 原生（fork 自 ES 7.10） | SolrCloud + ZooKeeper（或 ZK 替代） |
| 查询语言 | DSL、ES\|QL、EQL、SQL（部分）、PromQL | DSL、SQL 插件、PPL | Solr Query Syntax、JSON Request API |
| 聚合/分析 | 强（terms/date_histogram/管道聚合） | 强（同源） | 强（facet 传统优势） |
| 向量 | 原生 dense_vector、BBQ/DiskBBQ、混合检索 | k-NN 插件 | 向量搜索（9.x 起） |
| 运维复杂度 | 中 | 中 | 高（ZK + SolrCloud） |
| 生态 | Kibana、Agent、大量集成 | Dashboards、AWS | 老牌企业搜索、社区插件 |
| 许可 | ELv2/SSPL/AGPLv3 | Apache 2.0 | Apache 2.0 |
| 典型场景 | 搜索 + 日志 + 安全 + 指标一体化 | AWS 上的日志/搜索、许可证敏感 | 传统企业搜索、faceting 重度 |

### 11.2 第二组：分析/向量专用系统

| 维度 | Elasticsearch | ClickHouse | pgvector（PostgreSQL） | Milvus |
| --- | --- | --- | --- | --- |
| 定位 | 多模：搜索 + 分析 + 时序 + 向量 | 纯 OLAP 列式数据库 | 关系库 + 向量扩展 | 分布式向量数据库 |
| 数据模型 | JSON 文档 + 列式 doc values | 宽表（MergeTree） | 关系表 + vector 列 | collection + 向量 + 标量 |
| 全文检索 | 强（BM25、分析器、高亮） | 有限（tokenbf/ngram 索引） | 中（tsvector） | 无 |
| 大宽表聚合 | 中→强（Columnar 后提升） | **极强** | 弱→中 | 无 |
| 向量规模 | 亿级（DiskBBQ 降内存） | 有限（实验性） | 百万~千万级（受内存限制） | **十亿级** |
| 事务 | 无 | 有限（无跨行事务） | **完整 ACID** | 无 |
| 更新 | 近实时、按文档 | 异步 mutation/merge | 行级更新 | 插入/删除，更新弱 |
| 运维 | 中 | 中 | 低（复用 PG） | 高（etcd/MinIO/Pulsar 等组件） |
| 许可 | ELv2/SSPL/AGPLv3 | Apache 2.0 | PostgreSQL | Apache 2.0 |
| 典型场景 | 统一日志/搜索/指标 | 亿级行 OLAP、报表 | 中小规模 RAG、事务 + 向量 | 大规模相似检索平台 |

### 11.3 什么场景不该选 ES

| 场景 | 为什么不选 ES | 更合适的选择 |
| --- | --- | --- |
| 强事务（订单、账务、库存扣减） | 无跨文档事务、无行锁、近实时可见 | MySQL/PostgreSQL |
| 纯 OLAP 大宽表 + 多表 JOIN | 列式能力仍在追赶，JOIN 只有 LOOKUP JOIN | ClickHouse / Doris / 数仓 |
| 十亿级向量、极致召回延迟 | 向量索引内存/磁盘权衡仍在演进 | Milvus / 专用向量库 |
| 成本极敏感的 PB 级日志 | 热存成本高；冷存要联邦/对象存储 | S3 + Athena/ClickHouse/冷热分层 |
| 强关系约束、复杂外键 | 无外键、无 JOIN 优化器 | 关系数据库 |
| 高频更新同一批大文档 | 段合并与 reindex 成本高 | 行存数据库 / KV |
| 需要严格 SQL 兼容（BI 工具直连） | ES\|QL 不是 SQL，SQL 支持有限 | ClickHouse / PostgreSQL / Trino |

### 11.4 决策树

```mermaid
flowchart TD
    A["需求"] --> B{"需要全文相关性/搜索页？"}
    B -- 是 --> C{"需要强事务或复杂关系？"}
    C -- 是 --> PG["PostgreSQL（+ pgvector 做向量）"]
    C -- 否 --> D{"主要是日志/安全/指标，还是产品搜索？"}
    D -- 日志/安全/指标 --> ES["Elasticsearch（ESQL + TSDB）"]
    D -- 产品搜索 --> E{"许可证敏感或已深度绑定 AWS？"}
    E -- 是 --> OS["OpenSearch"]
    E -- 否 --> ES
    B -- 否 --> F{"主要负载是向量检索？"}
    F -- 是 --> G{"规模 > 亿级？"}
    G -- 是 --> MV["Milvus / 专用向量库"]
    G -- 否 --> PG
    F -- 否 --> H{"主要是大宽表聚合/报表？"}
    H -- 是 --> CH["ClickHouse"]
    H -- 否 --> ES
```

**一句话立场**：**ES 的护城河是「一个集群同时做搜索、日志、指标、安全、向量」**；一旦你的负载是单一形态且对成本/延迟极敏感，专用系统通常赢。选型时先问「我是不是真的需要多模」，再问「谁更便宜」。

---

## 12. 面试表达：三个必答题

### 12.1 「ES 9 有什么新东西？」

**30 秒版**：ES 9 的主线是「Lucene 10 + 多模平台」。底层升级到 Lucene 10.1、JDK 21；查询侧 ES|QL 从 8.14 GA 后持续补齐 LOOKUP JOIN（9.1 GA）、TS/时序函数（9.4 GA）、PromQL（9.5 GA）；存储侧 9.5 引入 Columnar Mode 与 Columnar Logs（技术预览），把 ES 变成可选列存；9.6 又把数据联邦（S3 原位查 Parquet/CSV）带进来（技术预览）。运维侧 9.0 用 Entitlements 永久替代 SecurityManager。

**加分点**：

- 说清「哪些是 GA、哪些是预览」——Logical Views/IN 子查询 9.6 GA，S3 联邦 9.6 预览。
- 说清「9.6 先在 Serverless 上线，ECH/自建 12 月初」。
- 说清「Columnar 不是取代文档模式，而是 opt-in 的第二种存储形态」。

### 12.2 「ES|QL 和 DSL 怎么选？」

| 判断维度 | 选 ES\|QL | 选 DSL |
| --- | --- | --- |
| 任务 | 分析、探索、告警、跨源关联 | 写入、建模、精细召回/排序 |
| 查询形态 | 多步变换 + 聚合 | 单次检索 + 聚合树 |
| 相关性调优 | 不需要或很轻 | 需要 function_score/rescore/script |
| 深分页 | 游标式翻页 | search_after + PIT |
| 事务/更新 | 不涉及 | update/delete by query、bulk |
| 团队技能 | 分析师/SRE 友好 | 搜索工程师友好 |

**标准答法**：不是二选一，而是分层——**ES|QL 做「问」，DSL 做「改」和「调」**；ES|QL 内部也编译成 Lucene 查询，所以两者共享召回与 BM25，差异在 API 表面与调优能力。

### 12.3 「ES 和 OpenSearch 怎么选？」

**答法框架**：

1. **许可证**：ELv2/SSPL/AGPLv3 vs Apache 2.0——先看「是否要把搜索作为托管服务对外提供」。
2. **能力**：ES|QL、DiskBBQ、TSDB/PromQL、Agent 集成是 ES 独有或领先；OpenSearch 在 AWS 生态、纯 Apache 许可上更强。
3. **总成本**：托管绑定（Elastic Cloud vs Amazon OpenSearch Service）、迁移成本（ES|QL/PPL 重写）、支持合同。
4. **风险**：分叉已五年，API 兼容但行为不保证；不要把「7.10 兼容」当成「9.x 等价」。

**收尾句**：如果团队已经在 AWS 上、且只需要「日志 + 基础搜索」，OpenSearch 的许可与托管省心；如果要「搜索 + 指标 + 安全 + 向量一体化」并且愿意为功能付费，ES 9.x 更合适。

---

## 13. 高频追问集

**Q1：ES|QL 是 SQL 吗？**

不是。它借用了 SQL 的直觉（`FROM`/`WHERE`/`STATS`），但执行模型是管道 + 列式算子，且只读：没有 `UPDATE/DELETE/INSERT`、没有事务、没有任意 JOIN。把它叫「Elastic 的管道查询语言」更准确。

**Q2：ES|QL 会不会替代 DSL？**

不会。DSL 是所有 API 的底座，负责写入、映射、scroll/PIT、function_score、script 查询等 ES|QL 不覆盖的能力。ES|QL 是面向分析者的高层语言，最终仍编译成 Lucene 查询。

**Q3：LOOKUP JOIN 的适用边界？**

「小维表 × 大事实表」的左外连接。lookup 索引必须 `index.mode: lookup`、索引名不能带通配符/远程前缀；多值 join 键不匹配；匹配多条会放大行数；不支持大表 join 大表。跨集群时 lookup 索引要在每个集群存在，或用 `_coordinator:` 拉回协调集群（9.6 Serverless GA，Stack 侧 Planned）。

**Q4：ES|QL 的 `LIMIT` 有什么坑？**

不写 `LIMIT` 默认只返回 **1000** 行。另外从 8.19 起默认返回**部分结果**，分片故障时聚合值可能不完整，对账查询要显式关闭 `allow_partial_results`。

**Q5：Columnar Mode 和 doc values 有什么区别？**

doc values 一直都有，传统索引是「倒排 + doc values」两份；Columnar Mode **只保留 doc values**，默认不建倒排/BKD，靠批量读 + doc value skippers 做过滤。它适合扫描/聚合，不适合搜索相关性、频繁更新、nested、向量（9.5）。

**Q6：Columnar Logs 为什么还保留 message 倒排？**

因为日志场景既要做聚合，也要做全文检索。只给 `message` 保留一个倒排索引，是在「存储下降」与「全文检索体验不变」之间的折中。

**Q7：PromQL 9.5 GA 意味着什么？**

意味着 Prometheus HTTP API（query/query_range/metadata）、remote write v1、ES|QL `PROMQL` 命令可以上生产；但语法覆盖不是 100%（9.6 为 top 100 Grafana 查询的 92%），remote write 2.0 在 9.5.x 被拒绝，迁移要按实际 dashboard 验收。

**Q8：S3 数据联邦能替代 reindex 吗？**

不能。它不建索引、不做持久化优化，每次查询都打 S3；适合冷归档追溯与跨源关联。边界：Enterprise、Stateful（9.6）、S3 only、技术预览、无行级安全。

**Q9：9.x 升级最容易踩的坑？**

Snowball/Persian/Nori 分词变化需 reindex；boolean `date_histogram` 移除；rollup 弃用；`_knn_search` 移除；ES|QL partial results 默认开启；插件 Entitlements 不兼容。升级前必须用 Deprecation Info API + 回归查询清单。

**Q10：ES 和 OpenSearch 的差异，一句话怎么说？**

同源（Lucene + 7.10 分叉）但已分道：ES 9.x 有 ES|QL、TSDB/PromQL、DiskBBQ、Columnar，许可是 ELv2/SSPL/AGPLv3；OpenSearch 是 Apache 2.0、深度绑定 AWS、用 SQL/PPL 而非 ES|QL。选型先看许可与托管，再看能力缺口。

---

## 14. 参考资料

### 官方发布与文档（抓取时间 2026-11-30）

- Elasticsearch release notes 总览（9.5.7、9.4.10、9.5.6 等补丁与 Lucene 10.5.2）— https://www.elastic.co/docs/release-notes/elasticsearch
- Elasticsearch 9.0 release notes（Lucene 10.1.0 #119308、Entitlements 永久替代 SecurityManager #124865、`rank_vectors`、LOOKUP JOIN 预览、`semantic_text` GA）— https://www.elastic.co/docs/release-notes/elasticsearch
- Elasticsearch 9.0 breaking changes（Snowball 升级、boolean date_histogram 移除、rollup 弃用、CLDR、`_knn_search` 移除）— https://www.elastic.co/guide/en/elastic-stack/9.0/release-notes-elasticsearch-9.0.0.html
- Elastic 9.0 / 8.18 发布博客（2025-04-15、Lucene 10、BBQ GA、JDK 与平台变化）— https://www.elastic.co/blog/whats-new-elastic-9-0-0
- Elastic 9.2 发布博客（2025-10-23、DiskBBQ、向量默认不入 `_source`、Smart Lookup Joins、TS 预览）— https://www.elastic.co/blog/whats-new-elastic-9-2-0
- ES|QL in 9.2：多字段 join、表达式谓词、CCS 支持 — https://www.elastic.co/search-labs/blog/esql-elasticsearch-9-2-multi-field-joins-ts-command
- Elastic 9.3 metrics 5× 提速（函数库、OTLP、直方图）— https://www.elastic.co/observability-labs/blog/elastic-metrics-analytics
- Elastic 9.4 发布博客（2026-05-05、TS GA、PromQL 技术预览、schema-on-read、FIPS）— https://www.elastic.co/blog/whats-new-elastic-9-4-0
- Elastic 9.5 发布博客（2026-08-04、Columnar Mode 技术预览、Columnar Logs、VectorDB index mode、PromQL GA）— https://www.elastic.co/blog/whats-new-elastic-9-5-0
- Elasticsearch 9.6 发布博客（2026-11-23、S3 Data Federation 预览、Logical Views GA、coordinator LOOKUP JOIN Serverless GA、IN 子查询 GA、PromQL 92%）— https://www.elastic.co/search-labs/blog/elasticsearch-9-6-whats-new
- Elastic 9.6 Serverless 上线与 ECH/自建时间 — https://www.elastic.co/whats-new
- ES|QL 8.14 GA 公告（2024-06-06）— https://www.elastic.co/blog/whats-new-elastic-8-14-0
- ES|QL 命令参考：LOOKUP JOIN（index.mode、多匹配语义、`_coordinator:` 状态）— https://www.elastic.co/docs/reference/query-languages/esql/commands/lookup-join
- ES|QL 命令参考：FORK（`_fork` 列、分支上限、隐式 LIMIT 变化）— https://www.elastic.co/docs/reference/query-languages/esql/commands/fork
- ES|QL 数据集 API（dataset 结构、schema 推断、mapping 覆盖）— https://www.elastic.co/docs/api/doc/elasticsearch/v9/operation/operation-esql-get-dataset
- ES|QL 查询性能与版本改进表（各版本 pushdown 与 TS 能力）— https://www.elastic.co/docs/reference/query-languages/esql/esql-query-performance
- Elasticsearch 许可 FAQ（2021 双许可、2024-09 增加 AGPLv3、发行版 ELv2）— https://www.elastic.co/pricing/faq/licensing
- Elastic 平台 consolidation 文章（Columnar 9.5 预览 / 9.6 GA 的口径、适用边界）— https://www.elastic.co/search-labs/blog/data-platform-consolidation-elasticsearch
- Elasticsearch 指标列式引擎拆解（doc values 批量读、skippers、TS 两级聚合）— https://www.elastic.co/search-labs/blog/elasticsearch-columnar-metrics-engine-30x-faster-prometheus
- Columnar 索引模式说明（字段只存 doc values、扁平 mapping、多值顺序）— https://www.elastic.co/docs/reference/elasticsearch/columnar

### 源码锚点（`elastic/elasticsearch` 主干，本轮核对）

- `x-pack/plugin/esql/src/main/java/org/elasticsearch/xpack/esql/session/EsqlSession.java`：`execute(...)`、`PlanSnapshot(parsed, analyzed, optimized, physical, settings)`、构造函数中的 `ViewResolver`/`DatasetResolver`/`ExternalSourceResolver`（视图与联邦的执行入口）。
- `x-pack/plugin/esql/src/main/java/org/elasticsearch/xpack/esql/plan/QueryPlan.java`：`QueryPlan<PlanType extends QueryPlan<PlanType>> extends Node<PlanType>`，`planId`/`origin`/`exchange`、`output()`/`inputSet()`、`transformExpressionsUp/Down`。
- `server/src/main/java/org/elasticsearch/index/IndexMode.java`：枚举常量 **STANDARD、TIME_SERIES、LOGSDB、LOOKUP、COLUMNAR、LOGSDB_COLUMNAR、VECTORDB_DOCUMENT、VECTORDB_COLUMNAR**（8 个），以及 `isColumnar()`/`isStrictColumnar()`/`isTsdb()`/`availableModes()`。
- `LookupJoinExec` / `EsqlFunctionRegistry`：类名在 ES|QL 模块中存在（`LookupJoinExec` 在物理计划层对接 lookup 服务，`EsqlFunctionRegistry` 负责函数注册与解析），但**本轮未取得稳定的 raw 文件路径**，不作行号引用；如需引用请按所用 tag 自行定位。

### 未核实项（诚实声明）

1. **9.1 的精确发布日期**：任务只给「2025」，官方 9.1/8.19 发布页本轮未逐字抓取；表中不写具体日。
2. **9.3 的发布日期（2026-02-03）**：采用任务给定值；9.3 博客与 Observability Labs 文章确认「9.3 已发布」及 5× 时序提速，但未显示日期。
3. **Columnar Mode 在 9.6 是否 GA**：官方 9.6 发布博客与 Search Labs 文章口径冲突（详见 7.5 与 9.2），本文按「未明确 GA」处理。
4. **`_coordinator:` LOOKUP JOIN 在 Stack 9.6 的状态**：博客写 GA，参考文档写 Planned；按「Serverless GA / Stack 待发」处理。
5. **JDK 21 是否为 9.0 的最低运行时**：来自 9.0 安装要求与 Lucene 10 的 JDK 基线常识，release notes 亮点页未逐字列出。
6. **Solr / OpenSearch / ClickHouse / pgvector / Milvus 的具体版本行为**：对比表为通行架构口径，未逐项抓取各项目 2026-11 的 release notes；选型前需按实际版本复核。
7. **`LookupJoinExec`、`EsqlFunctionRegistry` 的文件路径与行号**：未取得，正文只做类名级引用。
8. **9.2 之前各 minor 的 Lucene 小版本**：仅核实 9.0=10.1.0、9.5.6=10.5.2，中间版本不逐一断言。

---

## 附：一页速记

1. **ES|QL 定位**：8.11 预览、**8.14 GA**；管道式、只读、列式执行；入口 `POST /_query`；不替代 DSL（写入/建模/调优仍走 DSL），也不是 SQL（无 DML/事务/任意 JOIN）。
2. **执行管线**：`EsqlParser → PreAnalyzer/Analyzer → Optimizer → PhysicalPlan → 数据节点 LuceneSourceOperator（Block/Page）→ Exchange → 协调节点`；`EsqlSession.PlanSnapshot` 保留四阶段计划。
3. **性能关键在下推**：比较/范围/`LIKE`/`MATCH`/`CIDR_MATCH` 可下推；`EVAL` 之后再过滤通常不下推；`SORT+LIMIT` 合成 TopN；`LOOKUP JOIN` 走批量 lookup 而非 Lucene join。
4. **能力状态**：LOOKUP JOIN 9.1 GA；多字段 9.2 GA、表达式预览；TS 9.2 预览/9.4 GA；FORK 9.1 预览/9.4 GA；PromQL 9.4 预览/9.5 GA；Logical Views、IN 子查询 9.6 GA；S3 联邦 9.6 技术预览（Enterprise/Stateful/S3）。
5. **打分**：`METADATA _score` + `SORT _score DESC`；与 DSL 共用分析器与 BM25，召回一致、排序 tie-break 不承诺完全一致；function_score/rescore 仍走 DSL。
6. **Columnar Mode**：9.5 技术预览；字段只存 doc values、默认无倒排；`logsdb_columnar` 仅 message 保留倒排；mapping 扁平、无 nested、9.5 不支持向量；opt-in、既有索引不变；不适合搜索优先/高频更新。
7. **9.0 升级坑**：Lucene 10.1 + JDK 21；Snowball/Persian/Nori 需 reindex；boolean `date_histogram` 移除；rollup 弃用；`_knn_search` 移除；Entitlements 取代 SecurityManager；ES|QL partial results 默认开启（8.19）。
8. **许可**：2021 起 SSPL + ELv2，2024-09 增加 AGPLv3 → 源码三选一；发行版仍是 ELv2。OpenSearch 是 7.10.2 的 Apache 2.0 分叉，已独立演进（无 ES|QL，用 SQL/PPL）。
9. **选型**：搜索+日志+指标+向量一体化 → ES；AWS/许可敏感 → OpenSearch；纯 OLAP 大宽表 → ClickHouse；事务+中小向量 → PostgreSQL+pgvector；十亿级向量 → Milvus；强事务/复杂关系 → 关系数据库。
10. **口径纪律**：博客 < release notes < 文档 applicability；说「GA」必须带版本与部署形态；9.6 当前只有 Serverless，ECH/自建 2026-12 初。

# Elasticsearch 集群架构、分片与选主

> 一句话概括：Elasticsearch 的集群能力可以压缩成三条规则——**文档按路由哈希落到固定的主分片、每个分片是一份可独立服务的 Lucene 索引、集群元数据由多数派选出的 master 串行写入**；
> 分片数、节点角色与选主配置的几乎所有取舍，都是这三条规则的推论，而不是可以单独调优的"参数"。

预计阅读时间：大约 90 分钟

所属主题：[Elasticsearch 常见面试题总结](summary.md)

版本基线：本文以 Elasticsearch **9.5**（2026-11-23 最新补丁 9.5.7）为基线。9.6 已于 2026-11-23 在 Elastic Cloud Serverless 上线，ECH 与自建预计 2026-12 初跟进；8.19.26 同日发布，仍在维护。9.0（2025-04）基于 Lucene 10、要求 JDK 21；9.5 引入 Columnar Mode 技术预览、VectorDB index mode 与 PromQL GA——这些新特性不改变本文讨论的分配与选主骨架。文中源码锚点按 `elastic/elasticsearch` 的 `v9.5.0` 标签核对，类名后标方法名；行为随版本变化的地方单独注明。

---

## 0. 阅读路线

| 读者 | 建议阅读 | 关注点 |
| --- | --- | --- |
| 初级 / 刚接触 ES | 第 1、2 章，第 3.1~3.5 节，第 10.1 节 | 能画清 index → shard → segment → doc 的层次，能解释"单节点为什么 yellow" |
| 中级 / 日常开发与运维 | 全部，重点 3、4、5、6 章 | 搜索两阶段、路由公式、分片估算、unassigned 排查 |
| 高级 / 准备面试 | 3.6~3.7、4.4、5.3、6.4~6.6、第 7 章 | `from+size` 放大推导、主分片不可变的根因、Zen2 的 quorum 与 term |
| 选型 / 架构评审 | 2.3、5.2、6.7、第 7.7 节、第 9 章 | 角色分离的代价、分片上限、跨 AZ 选主拓扑、CCS 边界 |

目录：

1. Elasticsearch 是什么：分布式 Lucene 封装
2. 节点角色：master-eligible、data tier、ingest、coordinating
3. 一次搜索请求的路径：query then fetch
4. 路由：文档如何落到某个分片
5. 分片设计：大小、数量与 split/shrink
6. 集群状态与分片分配
7. 选主与脑裂：Zen2 的多数派
8. 扩容与故障恢复
9. 跨集群搜索（CCS）的边界
10. 常见追问与反例

---

## 1. Elasticsearch 是什么：分布式 Lucene 封装

### 1.1 结论：Lucene 管"单机索引"，ES 管"分布式"

**结论**：Elasticsearch 不是"另一个搜索引擎内核"，而是**在 Lucene 之上补了一层分布式系统**：Lucene 提供不可变段、倒排索引、打分与 doc values；ES 提供进程与集群、REST/Transport 协议、文档路由、副本复制、集群状态、映射与生命周期管理。**所有"分布式"的复杂度都在 ES 层，所有"检索"的能力都在 Lucene 层。**

| 能力 | Lucene（库） | Elasticsearch（服务） |
| --- | --- | --- |
| 数据结构 | 倒排索引、BKD 树、doc values、stored fields | 无自己的存储格式，直接复用 Lucene |
| 写入单位 | 不可变 segment + 删除标记 | 文档 → 分片 → segment，另有 translog |
| 检索单位 | 一个 `IndexReader`（单机、单目录） | 一个分片 = 一个 Lucene index 实例 |
| 分布式 | **没有** | 路由、副本、分配、选主、集群状态 |
| 事务/一致性 | 单 index 的 commit 点 | 无跨文档事务；刷新后可见（near-real-time） |
| 对外接口 | Java API | REST + 各语言客户端 |

这个边界解释了很多"ES 为什么不能像数据库那样用"的问题：Lucene 的 segment 一旦写出就不可变，所以更新 = 标记删除 + 写新文档；没有跨分片的 join 与事务，因为分片之间本来就没有共享的读视图。

### 1.2 概念层次：cluster → index → shard → segment → document

```mermaid
flowchart TB
    CL["cluster（集群）<br/>一组共享 cluster.name 的节点"] --> IX["index: orders（逻辑索引）<br/>映射 + 设置 + 一组主分片"]
    IX --> P0["primary shard 0<br/>一个 Lucene 索引实例"]
    IX --> P1["primary shard 1"]
    IX --> P2["primary shard 2"]
    P0 --> R0["replica shard 0<br/>另一节点上的完整副本"]
    P0 --> S0["segment 0（不可变）"]
    P0 --> S1["segment 1（不可变）"]
    S0 --> D["document<br/>_source + 倒排 + doc_values + stored fields"]
    S1 --> D2["document"]
```

| 概念 | 归属 | 作用 | 关键性质 |
| --- | --- | --- | --- |
| cluster | ES | 节点集合与元数据边界 | 一个 `cluster.name` 一个集群；集群之间不会自动合并 |
| node | ES | 一个 JVM 进程 | 角色决定它参与选主、存数据、跑 ingest 还是只做协调 |
| index | ES | 逻辑命名空间（类似"表"） | 映射、设置、别名、主分片数在创建时确定 |
| primary shard | ES + Lucene | 数据的唯一写入入口 | 数量创建后不可改；路由的模数 |
| replica shard | ES + Lucene | 读扩展与故障接管 | 与主分片不在同一节点；可随时增减 |
| segment | Lucene | 最小可搜索单元 | 不可变；refresh 产生新段，merge 合并旧段 |
| document | Lucene | 一条 JSON 文档 | `_id` 唯一（索引内），`_source` 是原始 JSON |

**记住三个"单位"**：**分片是分配与恢复的单位**（master 搬的是分片，不是文档）；**segment 是搜索与合并的单位**（查询先落到段，再合并结果）；**文档是写入与路由的单位**（一条文档只属于一个主分片）。

### 1.3 索引、分片、副本、段、文档的关系

- **一个 index = N 个 primary shard**，N 在创建时固定；每个 primary 可以有 0~N 个 replica。
- **一个 shard = 一个完整的 Lucene index**，有自己的 translog、段文件、文件句柄与搜索线程任务。
- **一个 segment = 一批不可变文档**，包含倒排、doc values、stored fields、删除位图；查询时每个段独立打分，再归并。
- **一条 document 只存在于一个 primary shard 及其副本中**，由路由函数决定是哪一个（见第 4 章）。
- 副本不是"备份文件"，而是**可读、可被提升为主分片的完整 Lucene 索引**；写请求先到主分片，再由主分片同步转发给 in-sync 副本。

**边界**：以上是逻辑模型。物理上，分片可能处于 `STARTED`、`RELOCATING`、`INITIALIZING`、`UNASSIGNED` 等状态；一个"green"的索引只说明所有主分片与副本都已分配，不说明数据是最新的、查询是快的。段与刷新的细节见 [写入路径与近实时](write-path-and-near-real-time.md)，倒排与段合并见 [倒排索引与 Lucene](inverted-index-and-lucene.md)。

### 1.4 什么时候"不该把它当数据库"

| 诉求 | ES 的现实 | 应对 |
| --- | --- | --- |
| 跨文档事务 | 不支持；批量写只有部分成功语义 | 用外部数据库做事实源，ES 做检索副本 |
| join | 不支持（除 nested/parent-child 的受限形式） | 写入时反范式、宽表化 |
| 实时读己之写 | 默认 1s refresh，写入后立刻**搜索**可能搜不到 | 按 `_id` GET（real-time GET 走 translog）或 `refresh=wait_for` |
| 精确聚合 | 分布式聚合是"各分片算再合并"，`terms` 可能不精确 | 调大 `shard_size`，或换 ClickHouse/Doris 做 OLAP |
| 唯一约束 | `_id` 唯一，但没有跨文档唯一索引 | 业务层保证，或用数据库唯一键 |

**一句话**：ES 是"带分布式外壳的检索库"，不是"带搜索功能的数据库"。把它当事实源，迟早要为一致性写补偿逻辑。

### 1.5 实践与追问

**实践**：线上通常让 MySQL/PostgreSQL 做事实源，通过 binlog（Canal/Debezium）或双写把宽表同步到 ES；ES 侧只保证"最终可检索"，用 `_version`/`_id` 做幂等覆盖。

**追问：一个分片最多能放多少文档？**
Lucene 的硬上限是 `2,147,483,519`（`(2^31)-129`），且计入已删除文档；官方建议单分片保持在 2 亿文档以内、10~50GB 之间。硬上限不是设计目标，**按硬上限规划分片几乎一定会先撞上查询与恢复的性能墙**。

---

## 2. 节点角色：谁负责什么

### 2.1 结论：角色是"能力声明"，不是"性能档位"

**结论**：`node.roles` 决定一个节点参与哪些职责。**master-eligible 决定它能否被选为 master；data tier 决定它存哪类分片；ingest 决定它能否执行 pipeline；协调（coordinating）不是可配置角色，而是所有节点都具备的能力**——把 `node.roles` 设为空数组，才得到"只协调、不存数据、不参与选主"的专用协调节点。

| 角色 | 职责 | 典型配置 | 关键边界 |
| --- | --- | --- | --- |
| `master` | 参与选主、提交集群状态（创建索引、分配分片、映射变更） | 3 台专用，4~8GB 堆 | 不存数据；堆过大反而 GC 停顿长 |
| `voting_only` | 修饰符：有投票权但不能当选 master | `[master, voting_only]` | 只能与 `master` 组合；用于见证节点 |
| `data` | 通用数据节点（所有 tier） | 小集群常用 | 与专用 tier 混用时会**覆盖** tier 角色 |
| `data_content` | 存业务内容索引 | 通用业务集群 | 与 `data_hot` 一起满足最低要求 |
| `data_hot` | 热数据（频繁写与查） | 热节点 | 通常配本地 NVMe |
| `data_warm` | 温数据（只读、查询较少） | 温节点 | 常配较大磁盘 |
| `data_cold` | 冷数据（几乎不查） | 冷节点 | 可用可搜索快照 |
| `data_frozen` | 冻结数据（部分挂载的搜索快照） | 冻结节点 | 依赖对象存储与共享缓存 |
| `ingest` | 执行 ingest pipeline（预处理文档） | 与协调节点合并部署 | 没有 ingest 角色的集群无法跑 pipeline |
| `ml` | 机器学习任务 | 专用或与数据节点混部 | 吃 CPU/内存，别和 master 混 |
| `transform` | 持续 transform 任务 | 与 ingest 类似 | 长期占用资源 |
| `remote_cluster_client` | 作为 CCS/CCR 的客户端连接远端 | 协调节点需要 | 专用协调节点做 CCS 时要显式加上 |
| `[]`（空数组） | 仅协调：接收请求、分发、归并 | 大集群的网关层 | 仍需堆与网络，不存数据 |

### 2.2 默认角色：单节点"什么都是"

**结论**：不设置 `node.roles` 时，9.x 文档口径下节点拥有 `master`、`data`、全部 `data_*` tier、`ingest`、`ml`、`remote_cluster_client`、`transform`——也就是**开发环境的一键全功能节点**。生产环境如果不显式收敛角色，每个节点都可能是 master，也都可能因为数据查询把堆打满而拖垮选主。

**机制上的两个坑**：

1. **`data` 优先于专用 tier**：同一节点同时写 `data` 和 `data_hot` 时，`data` 生效，tier 过滤失效。文档明确建议不要混用。
2. **角色是"加入集群时"的能力**：改 `node.roles` 必须重启节点；集群不会把已有分片"自动搬走"以匹配新角色，需要配合 allocation filter 或重新分配。

### 2.3 角色分离：收益与代价

| 分离 | 收益 | 代价 |
| --- | --- | --- |
| 专用 master（3 台） | 选主与集群状态不受数据查询/写入的 GC 与 CPU 抖动影响；master 故障域独立 | 多 3 台机器；master 堆通常只需 4~8GB，资源利用率低 |
| 专用协调节点 | 把 scatter/gather、归并、fetch 的 CPU 与堆从数据节点剥离；网关层可独立扩缩 | 多一跳网络；协调节点内存要能承载 `shards × (from+size)` 的归并结果 |
| hot/warm/cold 分层 | 热数据用快盘、冷数据用大容量盘；ILM 自动迁移 | 迁移本身消耗恢复带宽；查询跨层时延迟不稳定 |
| 专用 ingest | pipeline 的 CPU 峰值不抢占搜索线程池 | 多一跳；pipeline 失败会阻塞写入 |
| 专用 ml/transform | 训练任务不影响在线查询 | 资源孤岛，利用率低 |

**边界**：角色分离不是"越多越好"。3 个数据节点的小集群拆出 3 个专用 master，等于把一半机器变成低利用率组件；**当节点数少于 6~8 台时，master 与 data 混部通常是更合理的选择，但要保证 master-eligible 节点不承载最热的查询**。

### 2.4 实践：从单机到专用角色

```yaml
# 开发 / 单机验证：一个节点全角色（默认即可）
# 中大型生产（10 台以上）：3 台专用 master，N 台 hot，M 台 warm，2 台协调
# master-1.yml
node.name: master-1
node.roles: [ master ]
# coordinating-1.yml
node.name: coordinating-1
node.roles: [ ]
# hot-1.yml
node.name: hot-1
node.roles: [ data_hot, data_content, ingest ]
```

**追问：master-eligible 和 master 有什么区别？**
master-eligible 是"有被选举资格"，master 是"当前被选中的那一个"。同一时刻只有一个 active master；其余 master-eligible 节点处于 follower 状态，参与投票与状态发布确认。

### 2.5 追问：协调节点会不会成为瓶颈？

会，但只在特定形态下：**大结果集、深分页、跨大量分片的聚合、fetch 阶段大量 `_source` 回传**。协调节点要保存每个分片返回的 `from+size` 条候选、做全局排序、再发起 fetch。查询选择性高、`size` 小、分片数适中时，协调开销可以忽略。判断方法看协调节点的 `search` 线程池队列与 GC，而不是看 CPU 平均值。

---

## 3. 一次搜索请求的路径：query then fetch

### 3.1 结论：两阶段，先算"哪些文档"，再取"文档内容"

**结论**：默认搜索是 **query_then_fetch**：协调节点把查询发给每个分片，每个分片返回**排好序的 doc id + 排序值 + 分数**（不返回 `_source`）；协调节点全局归并、截取 `[from, from+size)`；再发起第二轮 fetch，按 doc id 到对应分片取 `_source`、`stored_fields`、高亮等。**归并发生在协调节点，取内容发生在数据分片。**

```mermaid
sequenceDiagram
    participant C as Client
    participant N as Coordinating node
    participant S0 as Shard 0（某个副本）
    participant S1 as Shard 1（某个副本）
    C->>N: GET orders/_search {from, size, query, sort}
    N->>N: 解析索引 → 分片列表 → 每个分片选一个副本
    N->>S0: query phase：返回 top (from+size)
    N->>S1: query phase：返回 top (from+size)
    S0-->>N: docId + sort values + score + 聚合部分结果
    S1-->>N: docId + sort values + score + 聚合部分结果
    Note over N: 全局归并排序，截取 [from, from+size)
    N->>S0: fetch phase：按 docId 取 _source
    N->>S1: fetch phase：按 docId 取 _source
    S0-->>N: _source / stored_fields / highlight
    S1-->>N: _source / stored_fields / highlight
    N-->>C: hits + total + aggregations
```

### 3.2 query phase：每个分片多算一点

**机制**：

1. 协调节点解析索引表达式（别名、通配、data stream），得到目标分片集合；
2. 对每个分片选一个可用副本（默认自适应副本选择，见 3.6）；
3. 构造 shard-level 请求，带上 `from`、`size`、`sort`、`query`、`aggs`、`track_total_hits` 等；
4. 分片在本地 Lucene 上执行：每个段先算出候选，再用优先队列维护 `from+size` 条 top 结果；
5. 返回 doc id、排序值、分数、匹配总数（默认最多精确到 10000）、聚合的部分结果。

源码入口是 `SearchQueryThenFetchAsyncAction`（9.5 中为包级类，继承 `AbstractSearchAsyncAction`）：`executePhaseOnShard` 调 `getSearchTransport().sendExecuteQuery(...)`；`nextPhase` 在 query 结束后构造 `FetchSearchPhase`。9.x 还引入了按节点批量下发 query 的 `NODE_SEARCH_ACTION_NAME` 路径，减少跨节点请求数，但两阶段的语义不变。

### 3.3 fetch phase：只取被选中的文档

**机制**：协调节点拿到全局 top 列表后，按"分片 → doc id 列表"分组，向持有该分片的节点发 fetch 请求；分片按 doc id 读 `_source`（或 `stored_fields`）、执行高亮与脚本字段，返回给协调节点组装响应。

**边界**：

- fetch 的是**查询时命中的那个副本**（`SearchShardTarget` 里带着 shard 与 node）；如果该副本在两阶段之间失效，请求可能失败或重试，极端情况下出现 `SearchPhaseExecutionException`。
- `_source` 很大时，fetch 阶段的网络与序列化成本可能超过 query 阶段；用 `_source: false` + `stored_fields`/`docvalue_fields` 可以只取需要的列。
- 只有 query 阶段参与打分；fetch 阶段不再过滤文档。需要"命中过滤但不影响聚合"时用 `post_filter`，它在 query 之后执行。

### 3.4 为什么 `from+size` 会随分片数放大

**结论**：全局第 `from+1` 到 `from+size` 名，可能来自任意一个分片；因此**每个分片都必须返回自己的前 `from+size` 名**，协调节点才能保证不漏。总候选数是 `shards × (from+size)`，协调节点的堆与归并成本随之线性增长。

| 分片数 | `from` | `size` | 每分片返回 | 协调节点候选总数 |
| --- | --- | --- | --- | --- |
| 1 | 0 | 10 | 10 | 10 |
| 5 | 0 | 10 | 10 | 50 |
| 5 | 9000 | 10 | 9010 | 45,050 |
| 20 | 9000 | 10 | 9010 | 180,200 |
| 50 | 9000 | 10 | 9010 | 450,500 |

这就是"深分页 + 多分片"的经典事故形态：单看 `size=10` 很无辜，乘上分片数就是几十万条候选驻留堆内存。

**硬保护**：`index.max_result_window` 默认 `10000`，要求 `from + size <= 10000`，否则直接报错。它限制的是**单次请求的窗口大小**（间接限制了每个分片要维护的候选数），不是"总结果数"的限制。

**正确做法**：

- 翻页用 `search_after`（带唯一 tiebreaker，如 `_id` 或 PIT 的 `_shard_doc`），成本与页码无关；
- 需要稳定视图时配 PIT（point-in-time），避免翻页期间 refresh/merge 导致顺序漂移；
- 导出全量用 PIT + `search_after`（scroll 已不推荐用于新系统）；跨索引复制才用 `_reindex`。

```json
GET orders/_search
{
  "size": 100,
  "query": { "range": { "created_at": { "gte": "2026-11-01" } } },
  "sort": [
    { "created_at": "desc" },
    { "_id": "asc" }
  ],
  "search_after": ["2026-11-30T10:00:00Z", "order-88231"]
}
```

### 3.5 `track_total_hits`：总数不是免费的

默认 `track_total_hits: 10000`，即"最多精确数到 1 万，超过就返回 `gte 10000`"。把它设为 `true` 会让每个分片精确统计全部匹配数，深分页场景会显著增加 CPU。**只有确实需要精确总数时才开**；UI 上显示"约 1.2 万条"通常足够。

### 3.6 `preference`：让同一个副本反复服务同一个查询

默认情况下，每个分片请求会在可用副本间做**自适应副本选择**（`cluster.routing.use_adaptive_replica_selection` 默认 `true`），按队列长度、响应时间等挑一个。这有利于负载均衡，但会让"同一个查询两次打到不同副本"，在副本数据略有差异（refresh 时点不同）或依赖分片级缓存时产生不一致。

`preference` 的取值：

| 值 | 行为 | 适用 |
| --- | --- | --- |
| `_local` | 优先本地节点上的分片副本 | 减少一跳网络 |
| `_only_local` | 只用本地副本，没有就失败/降级 | 调试、单节点验证 |
| `_prefer_nodes:a,b` | 优先指定节点 | 灰度、就近读 |
| `_only_nodes:a,b` | 只用指定节点 | 强制路由到特定节点（慎用） |
| `_shards:2,3` | 只用指定分片 | 排查单分片问题 |
| 自定义字符串 | 同一字符串稳定映射到同一副本 | 需要结果稳定/缓存友好 |

**机制**：自定义字符串不是"随便写"，`OperationRouting#preferenceActiveShardIterator` 用 `31 * Murmur3HashFunction.hash(preference) + shardId.hashCode()` 选副本，所以同一个 preference 会稳定落到同一个副本。源码里这段逻辑在 9.5 仍存在。

**代价**：固定副本会破坏负载均衡，热点副本可能过载；它只保证"同一 preference 稳定"，不保证"跨请求强一致"。

### 3.7 `dfs_query_then_fetch`：先收集全局词频，再打分

**结论**：默认 `query_then_fetch` 让每个分片用**本地**的文档频率（IDF）打分，分片间数据分布差异大时，同一文档在不同分片的分数不可比；`dfs_query_then_fetch` 先发一轮"只收集词项统计"的请求，协调节点汇总全局 IDF，再发第二轮真正的查询。**代价是多一轮网络往返，通常只在相关性调优、小索引或测试时使用。**

用法是在搜索 URL 上加 `search_type=dfs_query_then_fetch`，请求体不变。

**边界**：全局 IDF 让分数更"正确"，但分布式检索的默认目标本来就是"每个分片内部排序正确、全局归并近似"；对大索引开启 DFS 会增加协调节点负担，且不会改变召回集合，只改变排序分数。真正影响召回的是分析器与查询结构，见 [Mapping、分词与中文检索](mapping-analysis-and-chinese.md)。

### 3.8 实践与追问

**实践**：搜索接口默认 `size <= 50`、禁用任意深分页；列表页用 `search_after`；聚合与命中分开（`size: 0` + `aggs`）；对 `_source` 大的索引关闭不需要的字段。

**追问：query 阶段返回 `_source` 会怎样？**
会显著放大第一阶段的数据量与堆占用，而且 fetch 阶段仍要做一次组装；默认实现刻意不在 query 阶段传 `_source`，就是为了让"候选集"保持轻量。

---

## 4. 路由：文档如何落到某个分片

### 4.1 结论：一个取模公式，没有路由表

**结论**：文档落到哪个主分片，由 **`shard = floorMod(hash(routing), number_of_primary_shards)`** 决定；不指定 `_routing` 时，`routing = _id`。ES 不维护"文档 → 分片"的映射表，**分片号是算出来的**——这正是主分片数不可变的根本原因。

**9.5 的实现路径**：`OperationRouting#shardId` 委托给 `IndexRouting`，后者由 `IndexRouting#fromIndexMetadata` 按索引创建版本构造路由函数：

```java
// IndexRouting#fromIndexMetadata（9.5，节选）
if (shouldUseShardCountModRouting(metadata.getCreationVersion())) {
    routingFunction = RoutingFunction.moduloNumberOfShards(metadata.getNumberOfShards());
} else {
    routingFunction = RoutingFunction.legacyRoutingNumberOfShards(
        metadata.getRoutingNumShards(), metadata.getRoutingFactor());
}
```

未分区索引的取模逻辑（`IndexRouting#shardId`）：

```java
protected int shardId(String id, @Nullable String routing) {
    return routingFunction.shardNum(effectiveRoutingToHash(routing == null ? id : routing));
}

private static int effectiveRoutingToHash(String effectiveRouting) {
    return Murmur3HashFunction.hash(effectiveRouting);
}
```

**版本差异（重要）**：`index.number_of_routing_shards` 的官方状态是**计划废弃**（标题为 "Planned for deprecation"，描述里写作 deprecated），不是"已废弃"；9.4+ 新建索引的文档路由不再使用它，直接用 `hash(_routing) % number_of_shards`，但 **split 仍会读取该值**——不影响路由 ≠ 对 split 无用（见 5.6 的因子约束）。老索引仍走 legacy 路径（先对 routing shards 取模，再除以 routing factor），所以**升级后新旧索引的文档分布可能不同**，迁移/对比时要按创建版本判断，不能假设"公式永远一样"；新索引如果未来打算 split，仍要按目标因子设好这个值。

### 4.2 默认 `_id` 与自定义 `_routing`

| 维度 | 默认（`_id`） | 自定义 `_routing` |
| --- | --- | --- |
| 分布 | 由 `_id` 哈希决定，通常均匀 | 由业务键决定，可能倾斜 |
| 查询 | 按业务键查询没有分片线索，必须扫全部分片 | 带 routing 的查询只打一个分片 |
| 写入 | 天然分散 | 同一 routing 的文档集中在一个分片 |
| GET/UPDATE/DELETE | 用 `_id` 即可 | **必须带 `routing`**，否则 404 或路由错误 |
| 典型场景 | 日志、商品等无共同查询维度 | 订单按 `user_id`、会话按 `session_id` 聚合查询 |

```json
PUT orders/_doc/order-1001?routing=user-42
{
  "order_id": "order-1001",
  "user_id": "user-42",
  "amount": 199.00
}

GET orders/_search?routing=user-42
{
  "query": { "term": { "user_id": "user-42" } }
}
```

**收益**：把"同一用户的订单"放在同一分片，查询只扇出一个分片，避免 `shards × from+size` 的放大。

**代价**：

- **热点**：大客户/大租户的 routing 会把一个分片打成热点，其他分片空闲；
- **必须携带 routing**：任何按 `_id` 的读改删都要显式带 routing，客户端容易漏；
- **无法均匀再平衡**：分片迁移只能整片搬，routing 倾斜不会因为加节点自动消失。

### 4.3 `routing_partition_size`：在"集中"与"分散"之间折中

**结论**：设置 `routing_partition_size = R`（`1 < R < number_of_shards`）后，路由不再直接落到单个分片，而是先按 routing 哈希定位到一个"分片组"，再用 `_id` 哈希在组内偏移：**同一 routing 的文档会分散到 R 个分片之一**，降低单分片热点；代价是**不带 routing 的查询要扇出 R 个分片**。

源码里的分区索引路由（`IndexRouting`，9.5）：

```java
protected int shardId(String id, @Nullable String routing) {
    if (routing == null) {
        throw new IllegalArgumentException(
            "A " + requiredRoutingParameterName() + " value is required for gets from a partitioned index");
    }
    int offset = Math.floorMod(effectiveRoutingToHash(id), routingPartitionSize);
    return routingFunction.shardNum(effectiveRoutingToHash(routing) + offset);
}
```

注意两点：

1. **分区索引强制要求 routing**，GET 不带 routing 直接报错；
2. `routing_partition_size` **不能与 `routing_path` 共用**（源码显式抛异常），因为 routing_path 索引（TSDB/LogsDB）从 `_id` 中提取哈希，语义冲突。

**边界**：R 不是越大越好。R 增大，写入更均匀，但"按 routing 查询"的扇出从 1 变成 R，深分页与聚合的成本同步放大。**只有"热点明显且查询必须按 routing"时才值得引入**。

### 4.4 为什么主分片数不可变

**结论**：因为分片号是 `hash(routing) % N` 算出来的。N 一旦改变，**几乎所有文档的落点都会变**；ES 没有"原地重分布"的能力，只能重建索引。所以 `index.number_of_shards` 在创建后不可修改，这不是"懒得实现"，而是路由模型的直接后果。

工程后果：

| 需求 | 可行手段 | 代价 |
| --- | --- | --- |
| 分片太少，要扩 | `_split`（按因子增加）或 reindex | 只读、green、routing shards 因子、磁盘/时间 |
| 分片太多，要缩 | `_shrink`（按因子减少） | 所有副本在同一节点、只读、green |
| 分片数不合适且因子不匹配 | 新建索引 + `_reindex` + 别名切换 | 双倍存储与写入放大，切换要双写/校验 |
| 时间序列持续增长 | rollover + ILM，每个新索引重新定分片数 | 查询跨多索引，需 alias/data stream |

**实践**：创建索引时按"未来 1~2 年的数据量 / 目标分片大小"定 N，并预留 split 因子；不要按"当前数据量刚好 1 个分片"来建，否则半年后就要 reindex。

### 4.5 追问：自定义 routing 后，按 `_id` GET 为什么会 404？

因为 GET 默认用 `_id` 计算分片；文档当初是用 `routing=user-42` 写进去的，落在另一个分片。必须 `GET orders/_doc/order-1001?routing=user-42`。这是自定义 routing 最常见的线上事故，客户端封装时要把 routing 作为一等参数，而不是可选参数。

---

## 5. 分片设计：大小、数量与 split/shrink

### 5.1 结论：分片数是"并行度、容量、故障域"的三方折中

**结论**：分片太少，无法水平扩展、单分片恢复慢、写入集中；分片太多，集群状态膨胀、文件句柄耗尽、查询扇出放大、恢复变慢。**没有"正确分片数"，只有"针对当前数据量、节点数、查询模式与恢复 SLA 的合理区间"**。

### 5.2 经验值：哪些数字可信，哪些是口头传说

| 经验 | 数值 | 出处/可信度 | 边界 |
| --- | --- | --- | --- |
| 单分片大小 | **10~50GB** | 官方 "Size your shards" 明确建议 | 不是硬限制；网络与查询模式不同可调整 |
| 单分片文档数 | **< 2 亿** | 官方建议 | Lucene 硬上限约 21.4 亿（含删除） |
| 每节点非冻结分片 | **≤ 1000** | 官方集群分片限制 | 超过会拒绝创建，`cluster.max_shards_per_node` |
| master 堆与索引数 | **每 GB 堆 ≤ 3000 个索引** | 官方当前口径 | 这是"绝对上限"，不保证性能 |
| 每 GB 堆的分片数 | **≤ 20 个分片/GB 堆** | 早期官方容量规划与社区长期沿用的经验法则 | 当前官方文档已改用"索引数/堆"和"分片数/节点"表述；把它当保守上限，不要当精确公式 |

**为什么"20 分片/GB 堆"仍然值得记**：每个分片都有固定的堆开销（段元数据、分片级结构、搜索时的优先队列与缓冲），堆越小、分片越多，GC 压力越大。30GB 堆的节点放 600 个分片，正好是 20 分片/GB 的上限；再叠加高并发聚合，很容易 OOM。

**当前官方口径的换算**：1000 分片/节点是硬闸门，20 分片/GB 是软经验；两者取小。比如 3 台 31GB 堆的数据节点，硬上限 3000 分片，软经验约 1860 分片，实际建议控制在 1000~1500 以内。

### 5.3 分片过多的代价

| 代价 | 机制 | 表现 |
| --- | --- | --- |
| 集群状态膨胀 | 每个分片在 cluster state 里有 routing 条目，master 每次发布要广播 | master CPU 高、发布慢、节点加入变慢 |
| 文件句柄 | 每个分片是独立 Lucene index，持有段文件句柄 | `too many open files`、节点无法恢复 |
| 恢复时间 | 恢复以分片为单位，每片都要建 Lucene index、回放 translog | 节点重启后长时间 yellow/red |
| 查询扇出 | 一次搜索要等最慢的分片，协调节点候选数 = 分片数 × (from+size) | 长尾延迟、协调节点堆压力 |
| 段合并 | 每个分片独立 merge，分片多则小段多 | 合并线程与 IO 放大，写入抖动 |
| 内存 | 每分片固定开销 + 段元数据 | 堆压力、GC 频繁 |

### 5.4 分片过少的代价

- **无法水平扩展**：一个分片只能落在一个节点，单分片写入/查询受单机限制；
- **恢复慢**：50GB 的分片恢复要拷贝 50GB，节点故障后恢复窗口长；
- **热点**：所有写入打到一个分片，CPU/IO 无法分摊；
- **split 受限**：如果创建时 routing shards 没留因子，后续想拆也拆不了。

### 5.5 估算方法：从数据量与堆反推

**步骤**：

1. 估算一年后的主数据量（含副本前的原始大小）；
2. 用目标分片大小（如 40GB）除，得到主分片数，向上取整到便于 split 的数（如 2 的幂或含 2/3 因子）；
3. 检查每节点分片数是否超过 1000、是否超过"20 × 堆 GB"；
4. 检查单分片文档数是否超过 2 亿；
5. 检查恢复 SLA：单分片恢复时间 ≈ 分片大小 / 恢复带宽（40MB/s 默认，见第 8 章）。

**例子**：2TB 原始数据、1 副本、目标 40GB/分片 → 约 50 个主分片；3 台热节点 → 主分片每节点约 17 个，加上副本共 100 个分片、每节点约 33 个，远低于 1000；31GB 堆 → 软上限约 620 分片，安全。

### 5.6 split 与 shrink 的前提

| 操作 | 前提 | 因子约束 | 代价 |
| --- | --- | --- | --- |
| split | 索引只读（`index.blocks.write=true`）、集群 green、目标索引不存在、磁盘足够 | 目标主分片数必须是源分片数的整数倍，且必须整除源索引的 `routing_shards`（9.4+ 新索引的路由不再用它，但 split 仍读取，见 4.1） | 新建索引、硬链接/拷贝段、切换别名 |
| shrink | 索引只读、**每个分片的一份副本在同一节点**、green、目标索引不存在 | 目标主分片数必须是源分片数的因子 | 新建索引、拷贝段、需要临时单节点聚集 |

把 5 个主分片 split 成 10 个（前提是 routing shards 允许 2 倍）：

```json
PUT orders_v1/_block/write

POST orders_v1/_split/orders_v2
{
  "settings": {
    "index.number_of_shards": 10,
    "index.number_of_replicas": 1
  },
  "aliases": {
    "orders": {}
  }
}
```

shrink 的请求形状相同：先把所有分片收到同一节点（`index.routing.allocation.require._name`），再 `POST orders_v1/_shrink/orders_v2`；目标 `index.number_of_shards` 取源分片数的因子，并在目标 settings 里清掉只读块与节点过滤（`null`）。

**边界**：

- split 的"硬链接"只在同一文件系统内有效；跨节点/跨盘仍要拷贝，别假设"split 不占空间"。
- shrink 要求"每个分片的一份副本在同一节点"，8 分片索引意味着该节点要能容纳整份索引；生产上常用"先减副本、再聚集、再 shrink、最后加回副本"。
- 两者都是**新建索引 + 别名切换**，不是原地修改；切换期间要处理双写或短暂停写。
- 单主分片索引不能 shrink（没有更小的因子）。

### 5.7 追问：分片越多，查询一定越快吗？

不一定。分片带来并行度，但也带来扇出与归并成本。**当单分片数据量已经很小、查询选择性很高时，增加分片只会增加协调开销**。判断标准是"单分片扫描量是否仍然显著"，而不是"分片数是否够多"。

---

## 6. 集群状态与分片分配

### 6.1 green / yellow / red 的准确含义

**结论**：颜色是**自下而上聚合**的：分片状态 → 索引状态（取最差分片）→ 集群状态（取最差索引）。

| 颜色 | 分片层面 | 索引/集群层面 | 业务影响 |
| --- | --- | --- | --- |
| green | 主分片与所有副本都已分配 | 所有分片 green | 读写在所有副本上可用 |
| yellow | 主分片已分配，至少一个副本未分配 | 至少一个索引 yellow | **读写仍可用**；少一份冗余，节点故障时可能丢数据或变 red |
| red | 至少一个**主分片**未分配 | 至少一个索引 red | 该分片的数据不可读写；其他分片不受影响 |

**关键澄清**：

- yellow **不是故障**，是"副本没地方放"；单节点集群默认 1 副本，所以必然 yellow。
- red 只说明"有主分片没分配"，不说明"整个索引不可用"；一个 10 分片索引 red，可能只影响 1/10 的数据。
- green 只说明"分配完整"，不说明"数据最新、查询快、磁盘没满"。**green + 高延迟是完全可能的**。

用 `GET _cluster/health?level=indices` 可以看每个索引的颜色，重点关注 `unassigned_shards`、`unassigned_primary_shards`、`delayed_unassigned_shards`、`initializing_shards`、`relocating_shards`。`unassigned_primary_shards > 0` 才是 red 的直接原因。

### 6.2 unassigned 的常见原因

| `unassigned_info.reason` | 典型场景 | 处理 |
| --- | --- | --- |
| `NODE_LEFT` | 节点掉线，副本/主分片待重新分配 | 等延迟窗口（默认 1m）或手动恢复节点 |
| `ALLOCATION_FAILED` | 分配尝试失败（磁盘、权限、损坏） | 看 `failed_allocation_attempts` 与节点日志，修复后 `?retry_failed` |
| `INDEX_CREATED` | 新建索引，分片尚未分配 | 正常瞬态；持续则查 decider |
| `CLUSTER_RECOVERED` | 集群重启后从磁盘恢复 | 正常瞬态；检查是否所有节点都加入 |
| `REPLICA_ADDED` | 增加副本数，新副本待分配 | 检查节点数与磁盘 |
| `PRIMARY_FAILED` | 主分片所在节点故障 | 提升副本；无副本则 red |
| `FORCED_EMPTY_PRIMARY` | 人工强制空主分片（数据可能丢失） | 仅在明确接受丢数据时使用 |

**注意**：`delayed: true` 表示分片在"节点离开延迟"窗口内，尚未真正开始分配；此时不要急着 `reroute`，等窗口结束或确认节点不会回来。

### 6.3 allocation decider：谁在阻止分配

**结论**：每个 unassigned 分片会被一组 decider 逐个检查；**全部返回 YES 才分配**，任一 NO 就保持 unassigned，原因写入 `unassigned_info`，并在 `_cluster/allocation/explain` 中逐节点展开。

| Decider | 作用 | 常见 NO 原因 |
| --- | --- | --- |
| `disk_threshold` | 磁盘水位 | 节点超过 low/high/flood stage |
| `awareness` | 感知属性（机架/AZ） | 同一 awareness 值已有副本，且未开启 force |
| `filter` | `index.routing.allocation.*` 过滤 | include/exclude/require 不匹配 |
| `same_shard` | 同一分片的两份不能在同一节点 | 副本与主分片同节点；开启 `cluster.routing.allocation.same_shard.host` 后还限制同主机 |
| `shards_limit` | 单节点分片数上限 | 超过 `cluster.max_shards_per_node` 或索引级限制 |
| `max_retry` | 分配重试次数 | 超过 5 次，需 `?retry_failed` |
| `throttling` | 并发恢复限流 | 达到 `node_concurrent_recoveries` |
| `replica_after_primary_active` | 副本必须等主分片 active | 主分片还在初始化 |
| `cluster_rebalance` / `concurrent_rebalance` | 再平衡开关与并发 | 正在搬迁或禁用了 rebalance |
| `node_version` | 版本兼容 | 升级过程中新旧版本不兼容 |

**边界**：decider 是"必要条件"，不是"充分条件"。即使所有 decider 都是 YES，分片也可能因为"没有有效副本数据"而无法分配（例如主分片的所有副本都丢失），这时需要 `allocate_stale_primary` 或 `allocate_empty_primary` 人工介入——**后者意味着接受数据丢失**。

### 6.4 磁盘水位：85% / 90% / 95% 到底怎么算

| 水位 | 默认 | 触发行为 |
| --- | --- | --- |
| low | 85% | 不再向该节点分配新分片；**不影响新建索引的主分片，但阻止其副本** |
| high | 90% | 尝试把分片迁走；新分配若会使节点超过 high 也拒绝 |
| flood_stage | 95% | 对该节点上有分片的索引加 `index.blocks.read_only_allow_delete`，阻止写入；降到 high 以下自动解除 |

**最重要的边界：max headroom 让百分比"失真"。**

水位本质是"要求空闲空间 ≥ `(1 - p) × 总量`"，而 max headroom 给这个"要求"封顶：low 默认 200GB、high 默认 150GB、flood 默认 100GB。于是：

- 1TB 盘，low 要求 150GB 空闲（15%），小于 200GB 上限 → 实际就是 85%；
- 10TB 盘，low 要求 1.5TB 空闲，但被 200GB 上限截断 → **实际在剩余 200GB（约 98% 使用率）时才触发**。

所以在超大磁盘的节点上，"85% 水位"并不意味着 85% 就开始搬数据；**要按字节重新核算，而不是看百分比**。另外，百分比与字节值不能混用：全用百分比，或全用字节（字节表示"空闲空间"，语义与百分比相反）。

单节点集群同样受水位约束；早期用于豁免单数据节点的 `cluster.routing.allocation.disk.watermark.enable_for_single_data_node` 在 9.0 已作为 breaking change 移除。

### 6.5 `_cluster/allocation/explain` 怎么读

```json
POST _cluster/allocation/explain
{
  "index": "orders",
  "shard": 0,
  "primary": false
}
```

输出（截断）：

```json
{
  "index": "orders",
  "shard": 0,
  "primary": false,
  "current_state": "unassigned",
  "unassigned_info": {
    "reason": "NODE_LEFT",
    "at": "2026-11-30T02:10:11.000Z",
    "delayed": true,
    "allocation_status": "no_attempt"
  },
  "can_allocate": "no",
  "allocate_explanation": "cannot allocate because allocation is not permitted to any of the nodes",
  "node_allocation_decisions": [
    {
      "node_id": "node-b",
      "node_name": "data-2",
      "node_decision": "no",
      "deciders": [
        {
          "decider": "disk_threshold",
          "decision": "NO",
          "explanation": "the node is above the high watermark cluster setting [90%], having less than the minimum required [150gb] free space"
        }
      ]
    }
  ]
}
```

**阅读顺序**：

1. `current_state`：`unassigned` / `initializing` / `started` / `relocating`；
2. `unassigned_info.reason`：先判断是"节点走了"还是"分配失败"；
3. `can_allocate` 与 `allocate_explanation`：一句话结论；
4. `node_allocation_decisions[].node_decision`：哪些节点说 no；
5. `deciders[]`：具体是哪条规则说 no，`decision` 可能是 `NO` / `YES` / `THROTTLE` / `ALWAYS`；
6. 需要看磁盘明细时加 `?include_disk_info=true`，需要看 YES 决策时加 `?include_yes_decisions=true`（默认只显示 NO/THROTTLE，避免输出过长）。

**实践**：线上排 yellow/red 的第一条命令不是重启节点，而是 `_cluster/allocation/explain` + `_cat/shards?v&h=index,shard,prirep,state,unassigned.reason,node`。

### 6.6 rebalance：均衡不是"每节点分片数相等"

**机制**：master 的分配器在每次 reroute 时决定"搬哪个分片能让整体更均衡"，受 `cluster.routing.rebalance.enable`（默认 `all`）与并发恢复限制。9.5 源码里能看到两层实现：`DesiredBalanceShardsAllocator` **异步**刷新 `DesiredBalanceComputer` 维护的目标分布，再由 `DesiredBalanceReconciler` 逐步逼近；`BalancedShardsAllocator` 提供具体的均衡算法与 explain。均衡目标是**加权后的分片分布**，不是简单的数量相等；不同 tier、不同磁盘容量、不同 awareness 值都会影响权重。

**关键设置**：

| 设置 | 默认 | 作用 |
| --- | --- | --- |
| `cluster.routing.allocation.enable` | `all` | `primaries` / `new_primaries` / `none` 可暂停分配（滚动重启常用） |
| `cluster.routing.rebalance.enable` | `all` | 控制哪些分片参与再平衡；设为 `none` 则只做故障恢复 |
| `cluster.routing.allocation.node_concurrent_recoveries` | `2` | 单节点并发恢复数 |
| `indices.recovery.max_bytes_per_sec` | `40mb` | 单节点恢复带宽（见第 8 章） |

**9.0 的变化**：9.0 的 breaking change 之一是"提高分片均衡器的最小阈值"（#115831），准确说是**禁止**把 `cluster.routing.allocation.balance.threshold` 配成小于 1.0 的值（这种值从 8.6.1 起就被忽略，9.0 起直接拒绝），并不是让均衡器"容忍不均衡"或"变懒"。但升级后确实不要用"每节点分片数完全相等"判断集群是否健康：均衡是启发式的，按权重与阈值判断，不追求绝对相等，分片数不完全相等是正常的。

**边界**：rebalance 会和恢复、查询抢带宽；大规模扩容时建议先限速、观察恢复队列，再逐步放开，而不是一次性把节点全加进来。

### 6.7 实践：yellow 的排查顺序

| 观察 | 下一步 |
| --- | --- |
| unassigned 都是副本，且节点数不足 | 加节点；临时降副本只是改颜色 |
| `allocation/explain` 报 `disk_threshold` | 清磁盘/扩容；调水位要谨慎，别把 flood stage 调成常态 |
| 报 `awareness` / `filter` | 检查 rack/AZ 配置与 `index.routing.allocation.*` |
| 报 `same_shard` | 正常：同一节点不能放两份，等新节点或减少副本 |
| 有主分片 unassigned（red） | 先恢复主分片（副本提升/人工 reroute），再谈副本 |

---

## 7. 选主与脑裂：Zen2 的多数派

### 7.1 结论：选举靠"投票配置的多数派 + term"，不靠"每节点预期的节点数"

**结论**：7.0 起的 Zen2 把选主建模成一次**带 term 的多数派投票**：集群状态里保存一份 voting configuration（有投票权的 master-eligible 节点集合），候选人必须拿到该配置的多数票才能当选；每次选举递增 term，旧 term 的 master 看到更高 term 会主动退位。**不存在"两个 master 同时提交状态"的窗口**，因为提交状态同样需要多数派确认。

### 7.2 机制拆解

| 组件 | 作用 | 源码锚点（9.5） |
| --- | --- | --- |
| voting configuration | 有投票权的节点集合，通常等于全部 master-eligible，偶数时自动剔除一个保持奇数 | `GET _cluster/state?filter_path=metadata.cluster_coordination.last_committed_config` |
| quorum | 超过半数；3 或 4 个节点容忍 1 个故障，≤2 个节点必须全部在线 | `VoteCollection#isQuorum`（由 `ElectionStrategy#isElectionQuorum` 调用） |
| term | 单调递增的任期号；新选举 = `max(currentTerm, maxTermSeen) + 1` | `Coordinator#getTermForNewElection` |
| pre-vote | 候选人先"试探"能否赢，避免分区节点反复发起 disruptive election | `Coordinator#startElectionScheduler` 中的 `preVoteCollector` |
| join | 候选人向其他节点拉票，同时同步集群状态 | `Coordinator#joinLeaderInTerm` / `#handleJoin` |
| publication | 新 master 发布状态需多数派 ack | `Coordinator` 的 publication 流程 |
| 选举约束 | 必须同时获得 last committed 与 last accepted 配置的多数派 | `ElectionStrategy#isElectionQuorum` |

```mermaid
sequenceDiagram
    participant A as master-eligible A（原 master）
    participant B as master-eligible B
    participant C as master-eligible C
    Note over A,C: A 失联，B、C 仍可达
    B->>B: pre-vote：先判断自己能否赢，不递增 term
    B->>C: StartJoinRequest(term = 8)
    C-->>B: Join(term = 8，投票)
    Note over B: 拿到 voting configuration 的多数票（2/3）
    B->>C: publish cluster state(term = 8)
    C-->>B: ack（多数派）
    Note over B: B 成为新 master；A 恢复后看到 term=8 主动退位
```

**为什么 pre-vote 重要**：网络分区中的少数派节点如果直接递增 term 拉票，会在恢复连接后不断打断稳定 master；pre-vote 让它先确认"我有机会赢"再真正竞选，避免无谓的 term 膨胀。

### 7.3 为什么不再需要 `minimum_master_nodes`

6.x 的 `discovery.zen.minimum_master_nodes` 是**每个节点上的静态预期**："我认为集群至少要有这么多 master-eligible 才能选主"。它有两个方向的事故：

| 配置 | 后果 |
| --- | --- |
| 配小了（如 3 节点配 1） | 网络分区后两边都能选出 master → **双主/脑裂**，各自接受写入，恢复后无法合并 |
| 配大了（如 3 节点配 3，实际只剩 2 台） | 永远凑不齐票 → **集群无 master**，元数据操作全停 |

Zen2 的做法是把"谁有投票权"写进**集群状态里的 voting configuration**，由 master 在节点加入/离开时自动调整，并保证奇数规模；节点不需要在本地维护一份"预期数量"。**配置不再可能漂移，因此这个参数被移除**。

**边界**：Zen2 也不是"任意分区都安全"。如果运维把 `cluster.initial_master_nodes` 配错，或者用错误的数据目录重建节点，仍可能**引导出两个独立集群**——这不是脑裂，而是"两个合法集群"，且无法自动合并。

### 7.4 `cluster.initial_master_nodes` 的引导陷阱

**结论**：这个设置只用于**集群第一次启动**，作用是告诉节点"初始投票集合是谁"。集群形成后必须移除；留在配置里，未来一次误操作（如清空数据目录）就可能再引导出一个新集群。

```yaml
# 首次启动（3 台 master-eligible 都写同一份列表）
cluster.name: prod-search
node.name: master-1
node.roles: [ master ]
discovery.seed_hosts: ["master-1:9300", "master-2:9300", "master-3:9300"]
cluster.initial_master_nodes: ["master-1", "master-2", "master-3"]
```

**四条硬规则**（官方文档明确）：

1. **只在首次启动设置**；加入已有集群的节点、重启的节点、全集群重启都不要设；
2. **所有设置它的节点必须用完全相同的列表**，否则可能引导出多个集群；
3. **名字必须与 `node.name` 精确匹配**（FQDN 与短主机名不能混用）；
4. 集群形成后**移除**；两个已形成的集群无法合并，只能清空数据目录重建。

**排查**：怀疑引导错误时，对每个节点 `GET /` 看 `cluster_uuid`；UUID 不同就是两个集群。

### 7.5 master 故障期间，集群还能读写吗

**结论**：**数据面通常继续，控制面暂停**。

| 操作 | master 故障期间 |
| --- | --- |
| 已有分片的 GET/搜索/写入 | 继续（数据节点有本地集群状态与分片） |
| 动态映射更新（新字段） | 阻塞/失败，需要 master 提交 mapping |
| 创建/删除索引、改设置、rollover | 阻塞，报 `master_not_discovered_exception` 或超时 |
| 分片分配、副本提升 | 暂停，等新 master |
| ILM、snapshot、transform | 暂停或排队 |
| `GET _cluster/health` | 可能等待 master 选出，超时报 `master_not_discovered_exception` |

**时间尺度**：3 个 master-eligible 的集群，master 失联后通常几秒内完成选举（fault detection 的 follower check 间隔 1s、超时 10s；选举本身有 100ms~10s 的退避与超时参数）。**但如果 master 是"假死"（长 GC、网络半通），检测时间会拉长到 10s 级别**，这期间元数据操作会明显卡顿。

**参数**（9.x 文档口径，均为静态设置）：

| 设置 | 默认 | 含义 |
| --- | --- | --- |
| `cluster.fault_detection.follower_check.interval` | `1s` | master 检查其他节点的间隔 |
| `cluster.fault_detection.follower_check.timeout` | `10s` | master 等待节点响应的超时 |
| `cluster.fault_detection.leader_check.interval` | `1s` | 节点检查 master 的间隔 |
| `cluster.election.back_off_time` | `100ms` | 选举失败后的线性退避起点 |
| `cluster.election.duration` | `500ms` | 一轮选举的等待窗口 |
| `cluster.election.max_timeout` | `10s` | 选举超时上限 |

### 7.6 脑裂的历史与 6.x 的坑

- **6.x 及以前**：靠 `minimum_master_nodes` 手工防脑裂；这个值必须等于 `floor(master_eligible / 2) + 1`，但节点扩缩容时经常忘记改。
- **典型事故**：3 个 master-eligible 配 `minimum_master_nodes: 1`，机房网络分区后两边各自选出 master，两边都接受写入；网络恢复后，一边的数据被覆盖或需要人工重建。
- **另一类事故**：配成 3 但实际只有 2 台在线，集群永远选不出 master，所有元数据操作停摆。
- **7.0 起**：Zen2 用 voting configuration + quorum + term 替代，参数移除；**"配置漂移导致脑裂"这一类根因被消除**，但"错误引导两个集群"仍然可能。

### 7.7 拓扑边界：为什么 2 个 master-eligible 比 1 个更糟

| master-eligible 数 | quorum | 可容忍故障 | 评价 |
| --- | --- | --- | --- |
| 1 | 1 | 0 | 单点；开发可用，生产不可 |
| 2 | 2 | 0 | **没有任何容错**，还不如 1 个（多一台机器却不增加可用性） |
| 3 | 2 | 1 | 生产底线 |
| 4 | 3 | 1 | 与 3 的容错相同，多一台浪费 |
| 5 | 3 | 2 | 跨 3 个 AZ 的常见选择 |

**跨 AZ 的注意事项**：

- 3 个 AZ 各放 1 个 master-eligible，任意一个 AZ 故障仍有多数派；
- 2 个 AZ 各放 1 个 + 第 3 个见证节点（`voting_only`，通常不存数据）也能凑出 3 票；
- 不要把 3 个 master-eligible 放在同一个机架/同一台宿主机；`cluster.routing.allocation.awareness.attributes` 管的是数据分片，不是选主投票，选主的故障域要靠部署拓扑保证。

### 7.8 实践与追问

**实践**：3 台专用 master（4~8GB 堆）、跨 AZ、`discovery.seed_hosts` 指向这 3 台；`cluster.initial_master_nodes` 只在首次启动写一次，形成后从配置里删掉；监控 `cluster.coordination` 相关指标与 master 变更日志。

**追问：master-eligible 节点能不能同时是 data 节点？**
能，小集群常见。但 data 节点的长 GC、磁盘 IO 抖动会直接影响选主稳定性；**当集群规模超过 6~8 台，或对元数据可用性有要求时，应拆出专用 master**。

---

## 8. 扩容与故障恢复

### 8.1 加节点后发生了什么

**结论**：新节点加入 → master 更新 cluster state（voting config、routing table）→ 分配器决定搬哪些分片 → 源节点与目标节点建立恢复连接 → 拷贝段文件 + 回放 translog → 分片 `STARTED` → 再平衡继续。**整个过程受恢复限流与并发数约束，不是"插上机器就立刻变快"**。

```mermaid
flowchart LR
    A["新节点启动<br/>discovery.seed_hosts"] --> B["加入集群<br/>master 更新 voting config"]
    B --> C["分配器计算迁移计划<br/>desired balance → 逐步逼近"]
    C --> D["并发恢复<br/>node_concurrent_recoveries=2"]
    D --> E["拷贝段 + 回放 translog<br/>max_bytes_per_sec 限流"]
    E --> F["分片 STARTED"]
    F --> C
```

### 8.2 恢复限流：默认 40MB/s，且是"每节点"

| 设置 | 默认 | 说明 |
| --- | --- | --- |
| `indices.recovery.max_bytes_per_sec` | `40mb` | **每节点**的入站+出站恢复总带宽；不是集群总量 |
| 同上（专用 cold/frozen 节点） | 40~250MB/s，按内存档位 | ≤4GB: 40；≤8GB: 60；≤16GB: 90；≤32GB: 125；>32GB: 250 |
| `cluster.routing.allocation.node_concurrent_recoveries` | `2` | 单节点同时进行的恢复数 |

**边界**：

- 恢复带宽是**每节点**限制，多个节点同时恢复时集群总流量会超过 40MB/s；
- 恢复与查询/写入共享磁盘与网络；默认值偏保守，是为了避免"恢复把在线流量打死"；
- 大分片恢复慢是数学问题：50GB / 40MB/s ≈ 21 分钟（理想情况），再叠加并发限制与校验；
- snapshot 恢复、CCR 也走类似的带宽预算，不要只盯着 peer recovery。

### 8.3 主分片故障：副本提升与丢数据窗口

**机制**：master 通过 follower check 判定节点失效（默认 1s 间隔、10s 超时），把该节点上的分片标记为 failed；`AllocationService#applyFailedShards` 选择一个 in-sync 副本提升为主分片；若没有可用副本，主分片保持 unassigned → 索引 red。

源码入口：`AllocationService#applyFailedShards(ClusterState, List<FailedShard>, List<StaleShard>)`；节点离开时还会调用 `#disassociateDeadNodes`。

**会丢数据吗？**

- ES 的写入是"主分片写本地 + 转发给 in-sync 副本"，客户端确认通常在副本响应后；因此**已确认的写入一般不会因主分片故障丢失**；
- 但如果副本落后被移出 in-sync 集合，或副本所在节点也同时故障，仍可能丢最近写入；
- `wait_for_active_shards` 控制"写入前至少有多少份 active"，默认 1；把它设为 `all` 可以提高写入时的冗余保证，但会降低可用性。

**red 的恢复手段**：

| 情况 | 手段 | 风险 |
| --- | --- | --- |
| 副本存在但未分配 | `_cluster/reroute` 或修 decider | 低 |
| 副本数据落后 | `allocate_stale_primary` | 接受丢失部分数据 |
| 所有副本丢失 | `allocate_empty_primary` | **接受该分片数据全部丢失** |
| 节点只是暂时离线 | 等延迟窗口，恢复节点 | 低 |

### 8.4 节点掉线后的延迟判断

**结论**：节点离开后，master 不会立刻搬走它的分片，而是等 `index.unassigned.node_left.delayed_timeout`（默认 `1m`）。**这是为了避免"重启 30 秒就触发全量恢复"的恢复风暴**；如果节点在窗口内回来，分片直接复用本地数据，几乎零成本。

```json
PUT orders/_settings
{
  "settings": {
    "index.unassigned.node_left.delayed_timeout": "5m"
  }
}
```

**边界**：延迟窗口内，副本缺失（yellow）是预期状态；主分片的重新分配同样可能落在这个窗口里，所以 red 不一定会"立刻自愈"。如果节点确认不会回来，应主动缩短延迟或 `POST _cluster/reroute?retry_failed`，别干等。

### 8.5 滚动重启与扩容的操作顺序

1. 确认集群 green（或至少没有 red）；
2. 暂停分片分配：`cluster.routing.allocation.enable: primaries`（或 `none`，视版本与策略）；
3. `POST _flush`（8.0 起 `_flush/synced` 已移除，不要再用）；
4. 逐个停止/升级/启动节点，等节点加入且分片恢复；
5. 恢复分配：`cluster.routing.allocation.enable: all`；
6. 观察恢复队列与 yellow 收敛，再处理下一个节点。

**扩容**则不需要暂停分配，但建议**一次加少量节点**，观察恢复带宽与查询延迟，避免"一次加 10 台，恢复流量打满网络"。

### 8.6 追问：为什么扩容后查询反而变慢？

常见原因：

- 新分片在恢复，磁盘/网络被占满；
- 分片数增加，协调节点扇出变大，`from+size` 候选数上升；
- 均衡器把热分片搬走，短期内缓存失效；
- 新节点 CPU/磁盘规格低于老节点，成为长尾。

**判断**：看恢复队列（`_cat/recovery`）、协调节点 search 队列、各节点 `search` 线程池 rejected 数，而不是只看平均 CPU；排查方法见 [性能与排障](performance-and-troubleshooting.md)。

---

## 9. 跨集群搜索（CCS）的边界

### 9.1 结论：CCS 是"查询时联邦"，不是"数据复制"

**结论**：CCS 允许一个集群的协调节点把查询转发到远端集群，合并结果返回。**数据不复制、不落本地**；远端集群的索引在本地只是一个"远程索引表达式"。它适合"按地域/业务分集群，但偶尔要全局查"的场景，不适合高频、大结果集、强一致的联合分析。

```json
PUT _cluster/settings
{
  "persistent": {
    "cluster.remote.eu.seeds": ["es-eu-1:9300", "es-eu-2:9300"],
    "cluster.remote.eu.skip_unavailable": true
  }
}

GET eu:orders,eu:logs-2026.11/_search
{
  "size": 20,
  "query": { "match": { "status": "paid" } }
}
```

### 9.2 `skip_unavailable` 的语义

`skip_unavailable` 默认 `false`：远端不可用时整个查询失败；设为 `true` 则跳过该远端、返回部分结果（响应里可能带 `_clusters.skipped`）。它是**按远端集群**配置的，不是全局开关；跳过后聚合结果会偏小，业务要能识别"部分结果"。

**边界**：

- CCS 需要本地协调节点有 `remote_cluster_client` 角色；
- 远端索引的 mapping 必须兼容（字段类型冲突会导致查询失败或结果异常）；
- CCS 不支持跨集群写入；跨集群复制是 CCR，另一套机制。

**什么时候不该用**：需要全局高频聚合、强一致全量结果或跨集群 join 时，更合适的做法是把数据汇聚到一个分析集群（ETL/CCR）、单集群多 AZ，或写入时宽表化；CCS 每次跨网归并，不适合大结果集。

运维细节（远端证书、代理、CCR、快照）见 [运维、生命周期与可用性](ops-lifecycle-and-availability.md)。

---

## 10. 常见追问与反例

### 10.1 单节点为什么 yellow？

**答**：默认索引 `number_of_replicas: 1`，而副本不能与主分片在同一节点（`same_shard` decider），所以副本永远 unassigned，集群 yellow。

三种处理：

| 做法 | 适用 | 代价 |
| --- | --- | --- |
| 接受 yellow | 开发/单机验证 | 无冗余，节点故障即 red |
| `number_of_replicas: 0` | 单节点生产（可接受丢数据） | 没有副本，恢复要靠快照 |
| 加节点 | 生产 | 成本；但这是唯一"既 green 又有冗余"的路 |

**反例**：把单节点集群的副本数设为 0 后变 green，并不代表"高可用"；它只代表"分配完整"。

### 10.2 为什么 3 个 master-eligible 是底线？

**答**：quorum = 多数派。1 个节点没有容错；2 个节点的 quorum 是 2，挂 1 个就选不出 master，**比 1 个还差**；3 个节点 quorum 是 2，可以容忍 1 个故障。4 个节点 quorum 是 3，仍然只能容忍 1 个，所以"3 或 5"是常见选择，4 不划算。

### 10.3 协调节点会不会成为瓶颈？

**会，条件明确**：

- 查询命中大量分片（扇出大）；
- `from+size` 大或深分页；
- 聚合的桶多、`shard_size` 大；
- fetch 阶段 `_source` 很大；
- 协调节点堆不足，归并结果触发 GC。

**不会**：查询选择性高、`size` 小、分片数适中、数据节点本地完成大部分过滤。判断看 search 线程池队列与 GC，而不是 CPU 平均值。

### 10.4 分片数到底怎么定？

**决策顺序**：

1. 先按"数据量 / 目标分片大小（10~50GB）"算主分片数；
2. 保证单分片文档数 < 2 亿；
3. 保证每节点分片数 < 1000，且尽量 < 20 × 堆 GB；
4. 留出 split 因子（便于未来扩容）；
5. 用真实查询压测，观察协调节点与长尾，而不是只看写入吞吐。

**反例**：为了"并行"把 100GB 数据切成 100 个 1GB 分片——写入可能变快，但查询扇出、集群状态、恢复时间都会变差，而且每个分片都太小，段合并效率低。

### 10.5 其他反例

| 说法 | 问题 |
| --- | --- |
| "green 就是健康" | green 只代表分配完整；慢查询、磁盘将满、副本落后都可能是 green |
| "yellow 必须马上修" | 单节点/延迟窗口内的 yellow 是预期；盲目降副本只是改颜色 |
| "主分片数不能改，所以只能重建" | split/shrink 可以在满足因子时改；只是都需要新索引 + 别名切换 |
| "自定义 routing 一定更快" | 只在"查询总带 routing"时更快；否则热点与运维成本更高 |
| "加更多副本读更快" | 副本增加读容量，但也增加写入复制与恢复成本；副本不解决热点分片 |
| "master 挂了就不能读写" | 数据面通常继续；控制面（建索引、映射、分配）暂停 |

### 10.6 面试表达模板

> **结论**：ES 的集群设计围绕"分片是分配单位、路由是取模、元数据靠多数派"三件事展开。
> **机制**：文档按 `hash(routing) % 主分片数` 落片，所以主分片数不可变；搜索是 query then fetch 两阶段，`from+size` 会按分片数放大；选主用 voting configuration 的多数派 + term，不再需要 `minimum_master_nodes`。
> **边界**：分片不是越多越好，受堆、文件句柄、恢复带宽与查询扇出约束；yellow 不等于故障，green 不等于健康；两节点 master 集群没有容错。
> **实践**：我们按 40GB/分片、3 个专用 master、热温分层来规划；深分页改 `search_after`；用 `_cluster/allocation/explain` 而不是重启来排查 unassigned。

---

## 高频追问集

**Q1：ES 和 Lucene 的边界在哪？**
Lucene 提供单机索引结构（段、倒排、doc values、打分），ES 提供分布式层（路由、副本、分配、选主、REST）。一个分片 = 一个 Lucene index；ES 不自己实现存储格式。

**Q2：为什么主分片数创建后不能改？**
路由是 `hash(routing) % N`，N 变则几乎所有文档落点变化；ES 没有原地重分布，只能 split/shrink（受因子约束）或 reindex。这是路由模型的直接后果，不是配置限制。

**Q3：为什么单节点集群是 yellow？**
默认 1 副本，副本不能与主分片同节点（`same_shard`），所以副本永远 unassigned。解决：接受 yellow、设 0 副本、或加节点。

**Q4：`from+size` 为什么要按分片数放大？**
全局第 `from+1` 名可能来自任一分片，每个分片必须返回自己的前 `from+size` 名；协调节点候选数 = 分片数 × (from+size)。`max_result_window` 默认 10000 是保护阈值。

**Q5：深分页怎么优化？**
`search_after` + 唯一 tiebreaker（或 PIT 的 `_shard_doc`）；导出用 PIT + `search_after`；不要靠调大 `max_result_window`。

**Q6：`preference` 有什么用？**
固定查询落到同一副本（`_local`、`_prefer_nodes`、自定义字符串），减少跨副本差异与缓存失效；代价是破坏负载均衡。自定义字符串通过 `31 * hash(preference) + shardId.hashCode()` 选副本。

**Q7：`dfs_query_then_fetch` 什么时候用？**
分片间词频分布差异大、需要全局 IDF 时；多一轮往返，通常用于相关性调优/小索引/测试，不作为默认。

**Q8：为什么 3 个 master-eligible 是底线？**
quorum 是多数派：1 个无容错；2 个挂 1 个就选不出；3 个容忍 1 个；4 个仍只容忍 1 个，不如 3 或 5。

**Q9：`minimum_master_nodes` 为什么被移除？**
它是每节点的静态预期，配小会脑裂、配大会无 master，且扩缩容易漂移。Zen2 用集群状态里的 voting configuration + quorum + term 取代，自动保持奇数规模。

**Q10：`cluster.initial_master_nodes` 有什么坑？**
只能首次启动设置，所有节点列表必须一致，名字必须匹配 `node.name`，形成后必须移除；否则可能引导出两个无法合并的集群。用 `GET /` 的 `cluster_uuid` 排查。

**Q11：master 挂了，集群还能读写吗？**
已有分片的数据读写通常继续；创建索引、改映射、分配、rollover 等控制面操作暂停，可能报 `master_not_discovered_exception`。3 节点集群通常几秒内选出新 master。

**Q12：green 就代表健康吗？**
不代表。green 只说明主副本都分配了；慢查询、磁盘水位、副本落后、热点分片都可能是 green。健康要看延迟、队列、磁盘、恢复队列。

**Q13：unassigned 怎么排查？**
先 `_cat/shards?v&h=index,shard,prirep,state,unassigned.reason`，再 `_cluster/allocation/explain` 看 `unassigned_info.reason` 与逐节点 decider；不要先重启。

**Q14：磁盘 85% 水位为什么不是 85%？**
水位要求"空闲 ≥ (1-p)×总量"，但 max headroom 给这个要求封顶（low 200GB、high 150GB、flood 100GB）。10TB 盘上 low 实际约在剩余 200GB（≈98%）才触发。

**Q15：分片数怎么定？**
按 10~50GB/分片、<2 亿文档、每节点 <1000 分片、尽量 <20 分片/GB 堆来估算，再留 split 因子；最终用真实查询压测校准。

**Q16：协调节点会瓶颈吗？**
在大扇出、深分页、大聚合、大 `_source` 时会；看 search 队列与 GC。解决：专用协调节点、`search_after`、减小 `size`、预计算。

**Q17：split / shrink / reindex 怎么选？**
split 增加分片（整数倍、受 routing shards 约束、只读+green）；shrink 减少分片（因子、所有副本同节点、只读+green）；因子不匹配或要改映射时用 reindex。三者都是新索引 + 别名切换。

**Q18：`routing_partition_size` 解决什么？**
自定义 routing 导致热点时，把同一 routing 的文档分散到 R 个分片之一；代价是不带 routing 的查询要扇出 R 个分片，且分区索引强制要求 routing。

**Q19：扩容后为什么查询变慢？**
恢复占满磁盘/网络、分片扇出增加、缓存失效、新节点规格更低成为长尾。看 `_cat/recovery`、search 队列、各节点 rejected 数。

**Q20：9.4 的路由变化会影响什么？**
9.4+ 新建索引使用 `hash(_routing) % number_of_shards`，`index.number_of_routing_shards` 对其不再生效；老索引仍走 legacy（routing shards + routing factor）。升级/迁移时不能假设新旧索引分布一致。

---

## 参考资料

官方文档：

- Cluster health API：<https://www.elastic.co/docs/api/doc/elasticsearch/operation/operation-cluster-health>
- Node roles：<https://www.elastic.co/docs/deploy-manage/distributed-architecture/clusters-nodes-shards/node-roles>
- Size your shards：<https://www.elastic.co/docs/deploy-manage/production-guidance/optimize-performance/size-shards>
- Cluster-level shard allocation and routing settings：<https://www.elastic.co/docs/reference/elasticsearch/configuration-reference/cluster-level-shard-allocation-routing-settings>
- Cluster allocation explain API：<https://www.elastic.co/docs/api/doc/elasticsearch/operation/operation-cluster-allocation-explain>
- Voting configurations：<https://www.elastic.co/docs/deploy-manage/distributed-architecture/discovery-cluster-formation/modules-discovery-voting>
- Bootstrapping a cluster：<https://www.elastic.co/docs/deploy-manage/distributed-architecture/discovery-cluster-formation/modules-discovery-bootstrap-cluster>
- Discovery and cluster formation settings：<https://www.elastic.co/docs/reference/elasticsearch/configuration-reference/discovery-cluster-formation-settings>
- Index modules（`index.number_of_routing_shards`）：<https://www.elastic.co/docs/reference/elasticsearch/index-settings/index-modules>
- Split index API：<https://www.elastic.co/docs/api/doc/elasticsearch/operation/operation-indices-split>
- Shrink index API：<https://www.elastic.co/docs/api/doc/elasticsearch/operation/operation-indices-shrink>
- Paginate search results：<https://www.elastic.co/docs/reference/elasticsearch/rest-apis/paginate-search-results>
- Search API（`preference`）：<https://www.elastic.co/docs/api/doc/elasticsearch/operation/operation-search>
- Index recovery settings：<https://www.elastic.co/docs/reference/elasticsearch/configuration-reference/index-recovery-settings>
- Breaking changes（9.x）：<https://www.elastic.co/docs/release-notes/elasticsearch/breaking-changes>

源码锚点（`elastic/elasticsearch`，`v9.5.0`，本轮已核对）：

| 锚点 | 路径 | 本文用途 |
| --- | --- | --- |
| `OperationRouting#shardId`、`#preferenceActiveShardIterator` | `server/src/main/java/org/elasticsearch/cluster/routing/OperationRouting.java` | 4.1 路由入口、3.6 preference 选副本 |
| `IndexRouting#fromIndexMetadata`、`IndexRouting#shardId` | `server/src/main/java/org/elasticsearch/cluster/routing/IndexRouting.java` | 4.1 取模路由与版本分支、4.3 分区路由 |
| `Murmur3HashFunction#hash` | `server/src/main/java/org/elasticsearch/cluster/routing/Murmur3HashFunction.java` | 路由哈希函数 |
| `SearchQueryThenFetchAsyncAction#executePhaseOnShard`、`#nextPhase` | `server/src/main/java/org/elasticsearch/action/search/SearchQueryThenFetchAsyncAction.java` | 3.2 query phase 与 fetch 切换 |
| `FetchSearchPhase` | `server/src/main/java/org/elasticsearch/action/search/FetchSearchPhase.java` | 3.3 fetch phase |
| `Coordinator#startElection`、`#getTermForNewElection`、`#startElectionScheduler` | `server/src/main/java/org/elasticsearch/cluster/coordination/Coordinator.java` | 7.2 选举、term、pre-vote |
| `ElectionStrategy#isElectionQuorum` | `server/src/main/java/org/elasticsearch/cluster/coordination/ElectionStrategy.java` | 7.2 选举 quorum 约束 |
| `AllocationService#applyFailedShards`、`#disassociateDeadNodes`、`#reroute` | `server/src/main/java/org/elasticsearch/cluster/routing/allocation/AllocationService.java` | 6.3、8.3 故障分配与 reroute |
| `DiskThresholdDecider#canAllocate`、`#canRemain` | `server/src/main/java/org/elasticsearch/cluster/routing/allocation/decider/DiskThresholdDecider.java` | 6.4 水位判定与主分片豁免 |
| `BalancedShardsAllocator` / `DesiredBalanceShardsAllocator` | `server/src/main/java/org/elasticsearch/cluster/routing/allocation/allocator/` | 6.6 再平衡（9.5 中位于 `allocation/allocator/` 子包） |

> 口径说明：源码锚点只保留本轮在 `v9.5.0` 标签下核对到的类与方法；quorum 的判定由 `ElectionStrategy#isElectionQuorum` 调用 `VoteCollection#isQuorum`，本文只描述行为，不展开后者细节。9.4 的路由函数切换依据官方索引设置文档与 `IndexRouting` 的版本分支；split 的 `routing_shards` 因子约束以 9.5 API 文档为准。

---

## 附：一页速记

1. **三层边界**：Lucene 管单机索引与段，ES 管路由/副本/分配/选主；一个分片 = 一个 Lucene index；segment 不可变。
2. **搜索两阶段**：query 阶段每分片返回 top `from+size`（docId + 排序值），协调节点归并；fetch 阶段按 docId 取 `_source`。候选数 = 分片数 × (from+size)。
3. **深分页**：`max_result_window` 默认 10000；用 `search_after` + tiebreaker/PIT，不要调大窗口。
4. **路由**：`floorMod(murmur3(routing), 主分片数)`，默认 routing = `_id`；9.4+ 新索引直接取模，老索引走 routing shards + routing factor。
5. **主分片不可变**：因为分片号是算出来的；只能 split（因子增）、shrink（因子减）或 reindex + 别名切换。
6. **分片设计**：10~50GB/分片、<2 亿文档、每节点 <1000 分片、尽量 <20 分片/GB 堆；master 每 GB 堆 <3000 索引。
7. **颜色**：green = 主副本都分配；yellow = 主在、副本缺（读写仍可用）；red = 主分片缺（部分数据不可用）。green ≠ 健康。
8. **分配**：decider 全 YES 才分配；常见 NO 是 `disk_threshold`、`awareness`、`filter`、`same_shard`、`max_retry`。
9. **水位**：85/90/95%，但 max headroom（200/150/100GB）会让大磁盘的实际触发点远高于百分比；flood stage 加只读块，降到 high 以下自动解除。
10. **选主**：Zen2 = voting configuration + 多数派 + term + pre-vote；3 个 master-eligible 是底线，2 个不如 1 个；`minimum_master_nodes` 已移除。
11. **引导**：`cluster.initial_master_nodes` 只用于首次启动，列表必须一致，形成后移除；错误引导会得到两个无法合并的集群。
12. **master 故障**：数据面继续，控制面暂停；3 节点通常几秒恢复；`follower_check` 1s/10s、election 100ms~10s。
13. **恢复**：`indices.recovery.max_bytes_per_sec` 默认 40MB/s **每节点**；`node_concurrent_recoveries` 默认 2；节点离开延迟 1m 再搬分片。
14. **扩容**：加节点 → 更新状态 → 再平衡 → 限流恢复；一次少加几台，观察恢复队列与查询长尾。
15. **CCS**：查询时联邦，不复制数据；`skip_unavailable` 控制远端故障时失败还是部分结果；跨集群写入走 CCR。

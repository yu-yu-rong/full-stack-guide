# Elasticsearch 常见面试题总结

> 一句话概括：Elasticsearch 面试考的不是"会不会写 DSL"，而是"你能不能说清 **倒排索引 + 不可变段 + 分片路由** 这三件事如何共同决定了它的检索能力、近实时语义与使用边界"——它为什么快、写完多久能搜到、什么时候根本不该用它。

预计阅读时间：大约 85 分钟

版本基线：本文以 **Elasticsearch 9.5**（2026-11-23 最新补丁 9.5.7）为基线。9.6 已于 2026-11-23 在 Elastic Cloud Serverless 上线，ECH 与自建预计 2026-12 初跟进；8.19.26 同日发布、仍在维护，是 8.x 的收尾线。9.0（2025-04）起以 **Lucene 10.1 + JDK 21** 为底座，semantic_text 与 BBQ 技术转 GA，ES|QL（本身已于 8.14 GA）的 LOOKUP JOIN 进入技术预览，Entitlements 取代 SecurityManager；9.1 让 LOOKUP JOIN GA；9.2（2025-10）带来 DiskBBQ、向量默认不进 `_source`、ES|QL 时序函数；9.5（2026-08）推出 Columnar Mode 技术预览、VectorDB index mode 与 PromQL GA；9.6 把 S3 Data Federation 放进技术预览，Views 与 IN/NOT IN 子查询转 GA。默认值按 9.5 官方文档核对，与 7.x/8.x 老资料不一致处会标注「8.x 口径」。

本文按面试真实提问顺序组织：定位与边界 → 倒排与写入 → mapping 与分词 → 查询与打分 → 分页与聚合 → 分片与集群 → 数据同步 → 性能与排障 → 搜索应用 → 向量检索 → ES|QL 与选型 → 运维 → 快问快答。每题给出**一句话结论 + 展开要点 + 追问方向**，机制细节交给专题，方便临场组织语言。

---

## 0. 怎么用这篇文档

### 0.1 答题四段式

面试官问"倒排索引为什么快"，答"因为它倒着存"只能拿到 30 分。用四段式：

| 层次 | 内容 | 作用 |
| --- | --- | --- |
| ① 结论 | 一句话给出判断，最好带代价 | 让面试官知道你有整体认知 |
| ② 机制 | 关键实现原理，2~4 个点 | 证明不是背的 |
| ③ 边界 | 什么时候不成立 / 代价是什么 | **区分中级和高级的分水岭** |
| ④ 实践 | 你在项目里怎么用、踩过什么坑 | 把知识变成经验 |

例：

> **结论**：倒排索引把"文档 → 词"翻成"词 → 文档列表"，查询从"逐篇扫文档"变成"按词查表再求交集"，代价从 O(文档数) 降到 O(命中文档数)。
> **机制**：词典以 FST 形式常驻堆内存，共享词的前后缀；posting list 按 docID 递增存储，delta 编码 + 分块位打包压缩，两级 skip 支持跳读；query 阶段只对命中文档算分，fetch 阶段才取 `_source`。
> **边界**：快只发生在"词级精确匹配"上——前缀、通配、正则需要遍历词典，短语要读 position，模糊要算编辑距离；分词错了，倒排再快也召回不到，所以"搜不到"多半是 mapping/分词问题，不是性能问题。
> **实践**：商品标题建 `text`（ik_max_word）+ `keyword` 子字段，筛选全走 `filter`（可缓存），前缀补全用 completion suggester 而不是 `wildcard`，列表页 P99 从 300ms 降到 40ms。

### 0.2 面试官的四个考察层次

| 层次 | 典型问法 | 期望 |
| --- | --- | --- |
| 会不会用 | mapping 怎么建、DSL 怎么写、bulk 怎么导数据 | 知道日常开发动作，不踩 `term` 查 `text` 这类坑 |
| 懂不懂原理 | 倒排为什么快、refresh 与 flush 区别、update 为什么贵 | 能讲清 Lucene 段模型与 ES 分布式层如何咬合 |
| 能不能扛事 | 集群 red 怎么办、写入 429 怎么处理、深分页怎么改 | 有排查路径、有降级与恢复预案 |
| 有没有判断力 | 这个场景该不该上 ES、分片怎么定、ES 还是 OpenSearch | 能说"不该用"的理由，而不是所有检索都塞 ES |

### 0.3 阅读路线

| 读者 | 建议章节 |
| --- | --- |
| 初级（1 年内） | 1、2.1~2.3、3.1~3.3、4.1、5.1~5.2、13 快问快答 |
| 中级（1~3 年） | 2、3、4、5 全部，6.1~6.3、7、8.1~8.3 |
| 高级（3 年+） | 5.4~5.5、6.2~6.5、7.2、8.4、10、11、12 |
| 选型/架构 | 1.3、6.1、10.4、11.2~11.4、12.3，重点看每节"边界"与第 14 章模板 |

本文目录：

1. ES 是什么：与 Lucene、关系库的边界
2. 倒排索引与写入
3. 分词与 mapping
4. 查询与打分
5. 分页与聚合
6. 分片与集群
7. 数据同步与一致性
8. 性能与排障
9. 搜索应用工程
10. 向量与混合检索
11. ES|QL、9.x 演进与选型
12. 生命周期、快照与高可用运维
13. 快问快答 42 题
14. 面试答题模板与反问
15. 参考资料
附：一页速记

### 0.4 本主题文档与目录

本主题按「一份总结 + 若干专题」组织，深入细节见下表（新增专题后请同步补充，并在专题文档开头加回本文的链接）：

| 专题 | 内容 |
| --- | --- |
| [集群架构、分片与选主](architecture-and-cluster.md) | 节点角色、两阶段查询、路由公式、分片设计、allocation、Zen2 选举与脑裂 |
| [倒排索引、Lucene 段与查询执行](inverted-index-and-lucene.md) | FST、posting list 压缩、doc values、段合并、query/fetch 阶段、缓存体系 |
| [Mapping、分词与中文搜索建模](mapping-analysis-and-chinese.md) | 字段类型、dynamic mapping、text/keyword、IK/拼音/同义词、nested、mapping 爆炸、零停机重建 |
| [写入链路、refresh 与近实时语义](write-path-and-near-real-time.md) | 主副本写、translog、refresh/flush/merge、bulk、乐观锁、update 本质 |
| [Query DSL、BM25 与相关性排序](query-dsl-and-scoring.md) | query/filter、bool、BM25、function_score、rescore、排序陷阱 |
| [分页、深分页与聚合](search-pagination-and-aggregations.md) | from/size、search_after+PIT、scroll、terms 精度、cardinality、composite |
| [MySQL 到 ES 的数据同步与一致性](data-sync-and-consistency.md) | 双写、CDC、全量+增量、幂等与版本、零停机重建、对账 |
| [容量规划、性能调优与故障排查](performance-and-troubleshooting.md) | 堆与分片规划、写入/查询优化、慢查询、熔断、red/yellow、429 |
| [搜索应用工程](search-application-engineering.md) | 补全、纠错、高亮、业务排序/LTR、评测、多租户 |
| [向量检索、HNSW 与混合检索](vector-search-and-hybrid.md) | dense_vector、kNN、HNSW、int8/BBQ/DiskBBQ、RRF、semantic_text |
| [ES\|QL、9.x 演进与生态选型](esql-and-new-versions.md) | ES\|QL、LOOKUP JOIN、Columnar Mode、Lucene 10、许可与 OpenSearch 对比 |
| [索引生命周期、快照、CCR 与高可用运维](ops-lifecycle-and-availability.md) | ILM/冷热分层、快照与 SLM、CCR、部署拓扑、滚动升级、安全 |
| [interview-high-frequency.md](interview-high-frequency.md) | 高频面试题速记（80% 场景版）：只收约 80% 面试场景的高频题，面试前 15 分钟速览 |

---

## 1. ES 是什么：与 Lucene、关系库的边界

### 1.1 一句话定位：分布式 Lucene 封装

**结论**：ES 不是"另一个搜索引擎内核"，而是**在 Lucene 之上补了一层分布式系统**——检索能力全部来自 Lucene（不可变段、倒排、doc values、BM25），分布式复杂度全部来自 ES（进程、路由、副本、集群状态、REST 接口、生命周期管理）。

| 能力 | Lucene（库） | Elasticsearch（服务） |
| --- | --- | --- |
| 检索单位 | 一个 `IndexReader`（单机单目录） | 一个分片 = 一个 Lucene 索引实例 |
| 写入单位 | 不可变 segment + 删除标记 | 文档 → 分片 → segment，外加 translog |
| 分布式 | **没有** | 路由、副本、分配、选主、集群状态 |
| 事务 | 单 index 的 commit 点 | 无跨文档事务；单文档写入原子 |

记住三个"单位"：**分片是分配与恢复的单位**（master 搬的是分片），**段是搜索与合并的单位**（查询先落段再归并），**文档是写入与路由的单位**（一条文档只属于一个主分片）。这三句话能解释后面 80% 的"为什么"。

**追问：为什么说"分片就是一个 Lucene 索引"？**
分片内才有完整的倒排与 doc values；跨分片既没有共享读视图，也没有 join 和事务——所有跨分片能力（排序、聚合、分页）都是协调节点在内存里**归并**出来的，这就是深分页与 `terms` 聚合误差的根源。

### 1.2 与关系型数据库对照

**结论**：ES 是**面向检索的文档存储**，不是"带搜索功能的数据库"；把它当 MySQL 用，最先崩的通常是更新与一致性，而不是查询。

| 维度 | MySQL | Elasticsearch |
| --- | --- | --- |
| 逻辑结构 | 库 / 表 / 行 | index / `_doc` / document（7.0 起取消 type） |
| Schema | 可 ALTER，可在线改类型 | mapping **基本不可变**，改类型要 reindex |
| 事务 | 跨行跨表 ACID | 无跨文档事务；单条文档原子 |
| join | 支持 | 原生不支持（ES\|QL LOOKUP JOIN 是查询期补维表） |
| 更新 | 原地更新 | **删旧 + 写新**，旧数据等 merge 回收 |
| 一致性 | 主从，可强一致读 | 近实时（默认 1s 可见），副本同步复制 |
| 分页 | `LIMIT` 任意偏移 | `from+size` 默认上限 10000，深分页要换方案 |
| 聚合 | 精确 | 分布式近似（`terms`、`cardinality`） |

**追问：ES 能当主库吗？**
不能。没有事务、没有跨表约束、更新是删+写、刷新前不可见、副本复制不是多数派确认——任何一条都足以让订单/账务数据出错。正确位置是「**source of truth 在 MySQL/对象存储，ES 是可重建的检索副本**」；能随时从主库重建，才敢放心用。

### 1.3 什么时候不该用 ES

**结论**：当需求核心是**事务、强一致、频繁原地更新、复杂 join 或精确报表**时，ES 是错误工具；它的性价比区间是"读多写少、以检索/筛选/排序为主、能接受秒级可见"。

| 场景 | 为什么不该用 | 更合适的 |
| --- | --- | --- |
| 订单、账务、库存扣减 | 无事务、更新昂贵、非实时 | MySQL / PostgreSQL |
| 计数器、状态频繁翻转 | 每次全文档重写 + 段膨胀 | Redis / MySQL 行更新 |
| 多表 join、复杂报表 | 无 join，聚合近似且吃内存 | OLAP（ClickHouse/Doris） |
| 精确去重计数、精确分位数 | `cardinality`/`percentiles` 是近似 | 明细表 + SQL |
| 数据量很小（几十万） | 运维成本 > 收益 | MySQL `LIKE` / 全文索引 |
| 强一致"写后立即可查" | 默认 1s 才可见 | 主库读，或 `refresh=wait_for` 兜底 |

**边界**：日志看似适合，但全量日志检索放在专用日志平台（ES 的 logsdb/TSDS 或 Loki/ClickHouse）更省钱；ES 更适合"需要相关性排序与多维筛选"的搜索型负载。

**追问方向**：概念层次、两阶段查询、节点角色 → [集群架构、分片与选主](architecture-and-cluster.md)。

---

## 2. 倒排索引与写入

### 2.1 倒排索引为什么快

**结论**：倒排把"文档 → 词"翻成"词 → 文档列表（posting list）"，点查从"扫全部文档"变成"查词典 + 取 posting + 求交"，成本与**命中文档数**成正比，而不是与总量成正比。

```text
正排（doc values 方向）        倒排（检索方向）
doc1: [手机, 苹果, 15]    →    "手机" → [doc1, doc3, doc9]
doc2: [手机, 华为]             "苹果" → [doc1, doc7]
doc3: [手机, 小米]             "华为" → [doc2]
```

- **词典（term dictionary）**：词项按字典序组织，前缀部分以 **FST** 常驻堆内存，共享公共前后缀，查词近似 O(词长)；
- **posting list**：docID 递增，delta 编码 + 每 128 个一组位打包压缩，两级 skip list 支持整块跳过；positions/offsets 供短语与高亮使用，属于额外存储。

**边界**：倒排只擅长"词级精确匹配"。前缀 `app*`、通配 `*phone`、正则要**遍历词典**；`match_phrase` 要读 position 校验顺序；`fuzzy` 要算编辑距离；前置 `wildcard` 基本等于全词典扫描。**"ES 查询慢"十有八九是这几类查询**，不是倒排本身慢。

**追问：为什么词典不用哈希表？**
哈希表 O(1) 但不能做范围/前缀遍历、内存开销大；FST 把公共前后缀压成共享路径，既省内存又支持字典序遍历——前缀、范围、拼写纠错都依赖它。

**追问方向**：FST 三文件结构、skip list 细节、doc values 与 stored fields 的分工 → [倒排索引、Lucene 段与查询执行](inverted-index-and-lucene.md)。

### 2.2 一条文档的写入链路

**结论**：写入走"**协调节点路由 → 主分片校验 mapping、写 Lucene buffer + translog → 同步转发所有 in-sync 副本 → 全部成功后应答**"；此刻数据还**不可搜**，要等 refresh 把内存 buffer 变成新段。

```text
client → coordinating node
          │ shard = hash(_routing) % number_of_shards
          ▼
       primary shard
          ├─ 写入 Lucene in-memory buffer
          ├─ 追加 translog（durability=request 时 fsync）
          └─ 并行转发 replica ──► 写 buffer + translog ──► ack
          ◄──────────── 所有 in-sync 副本成功 ────────────┘
          └─ 应答客户端（此时搜不到）

后台：refresh（默认 1s）→ 新 segment → 打开 reader → 可搜
      flush（translog 达阈值/显式）→ Lucene commit + 清空旧 translog
      merge（持续）→ 合并小段、物理删除 tombstone
```

两个容易答错的点：

- **ES 没有 quorum 写**：主分片等**所有** in-sync 副本确认才应答，一个慢副本会拖慢整条写；`wait_for_active_shards` 默认 1，只保证主分片可用；
- **translog 是持久化担当**：refresh 前宕机靠它重放恢复，默认 `durability=request`，每个请求 fsync；**flush ≠ refresh**——refresh 让数据可搜（新段 + 新 reader），flush 是 Lucene commit + 推进 translog generation，解决持久化与恢复速度。

**追问方向**：主副本写细节、translog 结构、peer recovery → [写入链路、refresh 与近实时语义](write-path-and-near-real-time.md)。

### 2.3 写完多久能搜到：近实时（NRT）

**结论**：默认**最多 1 秒**（`index.refresh_interval: 1s`）——写入进 buffer 后，要等下一次 refresh 生成新段并打开 reader 才能被 `_search` 看到；这就是 "near real-time" 里 "near" 的全部含义。

| 操作 | 何时可见 |
| --- | --- |
| 写入后立刻 `GET /idx/_doc/1` | **立刻**（GET 走 translog 实时读，不经过 refresh） |
| 写入后 `_search` | 下一次 refresh 后（默认 ≤1s） |
| 写入带 `?refresh=true` / `wait_for` | 立即 refresh / 阻塞到下次 refresh 完成 |

**边界**：`refresh=wait_for` 只是"等到可见"，不是"等副本持久化"；高频 refresh 产生大量小段，merge 压力上升，批量导入应设 `refresh_interval: -1`；读己之写在 ES 里没有免费方案——写后读主库，或 `wait_for`，或容忍 1s。

**追问：既然 GET 是实时的，为什么搜索不是？**
GET 按 `_id` 直接定位文档（routing 后从 translog/段里取），不需要倒排；搜索要走倒排，而倒排只存在于已生成的段里，未 refresh 的 buffer 还没有倒排结构。

### 2.4 update 为什么贵

**结论**：Lucene 段**不可变**，所谓 update 是"**标记删除旧文档 + 写入一条新文档**"；旧文档空间要等 segment merge 才真正回收，所以**更新越频繁，段越多、merge 越忙、磁盘与 CPU 越贵**。

- `IndexWriter#updateDocument` = delete by term + add document，对 reader 原子；删除只是 tombstone（`.liv` 位图），merge 时才物理清除；`_update` 的 partial update 也不是原地改——默认读出 `_source` → 合并字段 → 重新索引整条文档；
- `_update_by_query` 会扫描所有匹配文档并逐条重写，大索引上是一次写放大事故。

**反例（面试高频）**：用 ES 存"库存/点赞数/浏览量"，每次 +1 都全文档重写，几百万次更新会把段和 merge 打满。正确做法是**计数放 Redis/MySQL，ES 只存检索字段**，或接受"搜索页展示稍旧的计数"。

**追问方向**：`detect_noop`、`_update_by_query` 的 slices/conflicts、merge 策略 → [写入链路、refresh 与近实时语义](write-path-and-near-real-time.md)、[倒排索引、Lucene 段与查询执行](inverted-index-and-lucene.md)。

### 2.5 bulk：为什么必须批量

**结论**：单条写入要为每条文档付一次协调、路由、translog fsync 与副本同步的往返；**bulk 把成百上千条合并成一个请求**，摊薄固定开销，是 ES 写入吞吐的第一生产力。

- 单批 **5~15MB**（社区经验，非官方默认；官方方法是从 100 条起逐步倍增、单请求控制在几十 MB 内）；太小摊不薄开销，太大易触发 `http.max_content_length`（默认 100MB）与长 GC；单节点 2~4 个并发 bulk 线程通常足够，再高只会把线程池队列打满；
- **HTTP 200 不代表全成功**：逐条检查 `items[].status`，429/503 可重试，4xx 是数据问题重试无用；
- 导入期组合：`refresh_interval: -1` + `number_of_replicas: 0`，`translog.durability: async` 只用于**可重放的日志/指标**（最多丢 5s 已 ack 写），权威数据/订单保持 `request`；导完逐项恢复；重试靠业务主键作 `_id` 保证幂等。

**追问方向**：bulk 协调线程池、rejected execution、写入成本模型 → [写入链路、refresh 与近实时语义](write-path-and-near-real-time.md)、[容量规划、性能调优与故障排查](performance-and-troubleshooting.md)。

---

## 3. 分词与 mapping

### 3.1 mapping 是"不可变"的

**结论**：mapping 定义每个字段**怎么索引**（类型、分析器、是否 doc_values），字段类型一旦建好就**不能修改**——`PUT _mapping` 只能加新字段，改类型只能新建索引 + reindex + 切别名。

- 三个来源，优先级从低到高：动态推断 → 动态模板 → 显式声明；生产一律显式建 mapping + index template；
- 改 analyzer 看似可以（`PUT _mapping` 不报错），但**已写入文档的 token 不会变**，新旧分词口径不一致，等于埋雷——只能 reindex；
- `_source` 保存原始 JSON，是 reindex、update、脚本的唯一原料；关掉省空间，但失去重建能力（9.0 起 synthetic source 可部分替代，有代价）。

**追问：为什么不能像 MySQL 那样 ALTER 字段类型？**
倒排与 doc values 按类型编码：`keyword` 的字典序、`integer` 的 BKD 树、`date` 的 epoch 值，二进制布局完全不同；原地改类型等于重写整个索引，Lucene 没这个能力，ES 只能"新建 + 迁移"。

### 3.2 text vs keyword：最高频的一道题

**结论**：`text` **分词后建倒排**，用于全文检索，不能直接排序/聚合（`fielddata` 默认关闭）；`keyword` **整串作为一个 term**，用于精确匹配、排序、聚合、前缀查询。

| 维度 | text | keyword |
| --- | --- | --- |
| 是否分词 | 是（standard/ik/…） | 否，整串一个 term |
| 典型查询 | `match`、`match_phrase` | `term`、`terms`、`prefix` |
| 排序/聚合 | 默认不行（需 fielddata，吃堆） | 可以（doc values） |
| 常见错误 | 用 `term` 查 text，查不到 | 用 `match` 查 keyword，多一层开销 |

标准做法是多字段：

```json
"title": { "type": "text", "analyzer": "ik_max_word",
  "fields": { "keyword": { "type": "keyword", "ignore_above": 256 } } }
```

**边界**：`ignore_above: 256` 只作用于**动态生成的 `.keyword` 子字段**，显式声明的 keyword 没这个默认值；超长值不被索引，排序/聚合会丢数据。`term` 查 `text` 查不到，是因为索引里存的是分词后的 token（"苹果手机" → "苹果"、"手机"），不是整串。

**追问方向**：normalizer、`ignore_above` 真实默认值、多字段与 `copy_to` → [Mapping、分词与中文搜索建模](mapping-analysis-and-chinese.md)。

### 3.3 中文分词：standard 按字切，IK 是第三方插件

**结论**：内置 `standard` 对中文**逐字切分**（"搜索技术" → 搜/索/技/术），召回高但 precision 差、短语与打分失真；中文生产环境基本都用 **IK**（`ik_smart` 粗粒度 / `ik_max_word` 细粒度），它是**第三方插件，版本必须与 ES 版本严格一致**。

| 分析器 | 切分 | 适用 |
| --- | --- | --- |
| `standard` | 中文按单字 | 兜底、中英混排、不装插件时 |
| `ik_smart` | 粗粒度 | 查询侧，减少无意义组合 |
| `ik_max_word` | 细粒度，穷举成词 | 索引侧，提高召回 |

- **索引期细、搜索期粗**是常见组合（`ik_max_word` 建索引、`ik_smart` 查询），兼顾召回与精度；**词典热更新**用 `remote_ext_dict`，但只影响新文档与查询，**老文档要 reindex**；
- **同义词**优先放搜索期（`synonym_graph`），改同义词不用重建；索引期同义词改动必须 reindex；简繁/拼音/首字母用多字段并行建。

**追问：为什么"搜索工程师"能命中"工程师 搜索"？**
`match` 默认 OR，`operator` 可设 `and`；短语顺序要靠 `match_phrase`（读 position），跨词距离用 `slop`。分词把词切对，才有后面的顺序与打分可言。

### 3.4 字段类型选型与 mapping 爆炸

**结论**：选型只看三件事——**要不要分词、要不要范围/排序/聚合、要不要保留原始值**；不确定时优先 `keyword` + 显式 mapping，而不是让 dynamic mapping 猜。

| 需求 | 类型 | 备注 |
| --- | --- | --- |
| 全文检索 | `text` | 配 `keyword` 子字段做精确/排序 |
| 精确过滤、聚合、排序 | `keyword` | 枚举、标签、SKU、路径 |
| 数值范围 | `integer`/`long`/`double` | 金额用 `scaled_float` 或 long 存分 |
| 日期 | `date` | 默认 `strict_date_optional_time\|\|epoch_millis` |
| 一对多对象且要独立匹配 | `nested` | 每对象一条 Lucene 文档，贵 |
| 未知 KV / 标签集合 | `flattened` | 全按 keyword，不支持高亮 |

**mapping 爆炸**：每多一个字段就多一份倒排 + doc values + 集群状态；`index.mapping.total_fields.limit` 默认 **1000**，失控后写入变慢、cluster state 膨胀、master 更新 mapping 超时。三类典型触发：日志里带业务 JSON、多租户共用索引、把用户输入的 key 当字段名。防御：`dynamic: strict/false/runtime`、未知 KV 用 `flattened`、动态模板统一映射、字段数监控。

**边界**：`text` 存枚举会让聚合依赖 fielddata（吃堆、默认禁用）；`keyword` 存长文本会被 `ignore_above` 截断；数值不要用 `keyword` 存（范围查询变字典序，"10" < "9"）。

**追问方向**：类型地图、`scaled_float`、`flattened` 限制、nested 限额（9.5 默认 `nested_fields.limit: 100`、`nested_objects.limit: 10000`）→ [Mapping、分词与中文搜索建模](mapping-analysis-and-chinese.md)。

### 3.5 零停机重建：别名是唯一正解

**结论**：字段类型/分析器要变，只能**新建索引 + 回填数据 + 原子切别名**；用别名（alias）让应用永远只认一个逻辑名，切换对应用无感。

1. 建 `goods_v2`（新 mapping/settings），应用**双写** v1 与 v2（或至少保证增量可重放）；
2. `_reindex` 灌历史数据（`slices=auto` 并行、`requests_per_second` 限速保护集群）；
3. 追平双写/CDC 增量，按 `update_time` 补一段，防止 reindex 期间漏写；
4. 抽样对账（count、主键 diff、关键字段 checksum），`POST /_aliases` 原子切写别名，保留 v1 可回滚。

**边界**：`_reindex` 读 `_source`，关掉就无法重建；reindex 不复制旧索引的 settings/mappings，必须显式建新索引；超大索引可能跑数小时，优先用 CDC 重放或离线导入。

**追问方向**：别名 `is_write_index`、`_reindex` 参数、模板与 data stream → [Mapping、分词与中文搜索建模](mapping-analysis-and-chinese.md)、[MySQL 到 ES 的数据同步与一致性](data-sync-and-consistency.md)。

---

## 4. 查询与打分

### 4.1 query context、filter context 与 bool

**结论**：`query` 要**算相关性分数**，`filter` 只判断"匹配/不匹配"，**不算分、可缓存、通常更快**；结构化条件（状态、时间、类目、权限、价格区间）都应放 `filter`。

| 维度 | query context | filter context |
| --- | --- | --- |
| 是否算 `_score` | 是 | 否（score 为 0） |
| 缓存 | 不缓存 | node query cache（bitset，按段缓存） |
| 典型子句 | `must`、`should` | `filter`、`must_not` |
| 适用 | 全文相关性 | 精确筛选、范围、权限 |

`bool` 四个子句：`must`（算分、必须匹配）、`filter`（不算分、必须匹配）、`should`（算分，语义看情况）、`must_not`（不算分、必须不匹配）。`should` 的默认规则是必考点：

- `bool` 里**只有 should**（没有 must/filter）→ 至少匹配 **1** 个；
- 有 must/filter 时 → should **不强制**，只影响分数；显式 `minimum_should_match` 覆盖默认值，可写百分比（`"75%"`）。

**边界**：filter 缓存默认只占堆 10%，高基数 filter（如用户 ID）命中率低、还会挤掉别的缓存；`must_not` 是 filter context，只排除、不算分。

**追问方向**：`constant_score`、缓存失效、bool 嵌套的分数合并 → [Query DSL、BM25 与相关性排序](query-dsl-and-scoring.md)。

### 4.2 BM25：公式、参数与分片统计陷阱

**结论**：BM25 的核心是"**词频饱和 + 长度归一 + 逆文档频率**"，默认 `k1=1.2`、`b=0.75`；它在**单个分片内**用局部统计计算，跨分片分数严格来说不可比。

```text
score(q, d) = Σ IDF(t) · [ tf · (k1 + 1) ] / [ tf + k1 · (1 - b + b · dl / avgdl) ]
IDF(t) = ln(1 + (N - n + 0.5) / (n + 0.5))
```

- `tf` 饱和：一个词出现 10 次不会比 2 次高 5 倍，`k1` 控制饱和速度；`b` 控制长度归一（0 不惩罚长文档，1 完全按长度折算）；
- 字段越短，同样命中得分越高——标题天然比正文"权重高"，不需要额外 boost；
- **分片陷阱**：每个分片用自己的 `N`/`avgdl` 算 IDF；某词集中在少数分片时，各片 IDF 不同、排序会抖。`search_type=dfs_query_then_fetch` 先收集全局词频再算分，多一轮往返，**只在调试时用**。

**边界**：BM25 只看"词是否匹配"，不理解语义、不区分字段重要性（要 boost）、不处理业务信号（要 function_score）；同义词扩展会拉低 IDF。

**追问方向**：`_explain` 逐项拆解、`similarity` 替换、`dfs_query_then_fetch` 实测 → [Query DSL、BM25 与相关性排序](query-dsl-and-scoring.md)。

### 4.3 相关性调优的正确顺序

**结论**：先保证**召回**（分词、同义词、字段覆盖），再调**权重**（boost/multi_match），再加**业务信号**（function_score），最后才上**重排模型**（rescore/LTR）——顺序反了，就是在噪声上做精排。

| 阶段 | 手段 | 代价 |
| --- | --- | --- |
| 召回 | 分析器、同义词、`multi_match` 字段覆盖、`minimum_should_match` | 分析器改动要 reindex |
| 粗排权重 | 字段 `boost`、`tie_breaker`、`rank_feature` | 需要评测集调参 |
| 业务信号 | `function_score`（销量、评分、`gauss` 时间衰减） | 脚本慢，尽量用内置函数 |
| 精排 | `rescore` 对 Top-N 重算、LTR 模型 | 只改前 N 条，成本可控 |

**边界**：`boost` 是静态乘子，表达不了"新内容优先"（用 `gauss` 衰减）；`script_score` 每条文档跑 Painless，高 QPS 会成为瓶颈；**没有评测集就不要调相关性**，你无法判断改动是变好还是变坏。

**追问方向**：`function_score` 各函数、`rescore` 两阶段、LTR/query rules 的位置 → [Query DSL、BM25 与相关性排序](query-dsl-and-scoring.md)、[搜索应用工程](search-application-engineering.md)。

### 4.4 排序的四个陷阱

**结论**：显式 `sort` 会**让 `_score` 变成 null**（除非 `track_scores: true`）；`text` 不能直接排序；排序字段必须有 doc values；深分页 + 排序必须换 `search_after`。

- 指定 `sort` 后默认按排序值返回，相关性分数不再计算——"先按销量、同销量再按相关性"要显式 `track_scores`；
- `text` 没有 doc values（`fielddata` 默认 false），排序/聚合会报错，要用 `.keyword` 子字段；
- 多字段排序要处理 `missing`（`_last`/`_first`）与数组字段的 `mode`（min/max/avg）；按 `_id` 或高基数字段排序很贵（要加载全局序数），尽量用数值型业务字段；**索引排序**（`index.sort.field`）能让早终止更有效，但只适合固定排序模式的索引。

**追问方向**：`search_after` 的 tiebreaker、索引排序、`numeric_type` → [Query DSL、BM25 与相关性排序](query-dsl-and-scoring.md)、[分页、深分页与聚合](search-pagination-and-aggregations.md)。

---

## 5. 分页与聚合

### 5.1 from/size 的真相

**结论**：`from/size` **不是游标**，而是"每个分片各取 `from+size` 条，协调节点归并后切掉前 `from` 条"；`from` 越大，每个分片做的无用功越多，成本随分片数线性放大。

以 5 个主分片、`from=9990, size=10` 为例：协调节点要收 `5 × 10000 = 50000` 条候选，排序后只留 10 条——**99.98% 的计算被丢弃**。`from+size` 受 `index.max_result_window` 限制，默认 **10000**。

**边界**：这个上限是**保护**不是性能承诺；10000 条以内也可能很慢（`size` 大、排序字段没 doc values、分片多）。调大上限不会让深分页变快，只会让 OOM 来得更晚。

### 5.2 三种翻页方案

**结论**：浅分页用 `from/size`；**无限翻页/导出用 `search_after` + PIT**；离线全量遍历用 `scroll`。三者不是性能技巧，而是三种不同的语义。

| 方案 | 适用 | 优点 | 代价 |
| --- | --- | --- | --- |
| `from/size` | 前 1 万条、跳页 | 简单、可跳页 | 深了必慢，上限 10000 |
| `search_after` + PIT | 无限下拉、导出 | 每页成本恒定、无上限 | 不能跳页；必须有唯一 tiebreaker |
| `scroll` | 离线全量导出 | 快照语义、吞吐高 | 占堆与句柄、不适合用户交互 |

`search_after` 的三个硬要求：

- 排序必须**全局唯一**，通常 `sort: [{"price":"asc"}, {"_id":"asc"}]`；用 PIT 时可用 `_shard_doc` 作 tiebreaker；
- 必须配 **PIT（point-in-time）** 固定索引视图，否则翻页中 refresh/merge 会导致漏页/重页；PIT 有 `keep_alive`，用完要 `DELETE /_pit`；
- **调大 `max_result_window` 是错误答案**：它只是把"每片取 from+size"的上限抬高，10 万页时每片仍要取 10 万条，堆、网络、排序全爆——把问题推迟，不是解决。

**追问：为什么 `search_after` 不能跳页？**
它只记"上一页最后一条的排序值"，下一页从该值之后继续取；没有"第 N 页"的偏移概念。产品上要跳页，要么限制页数，要么用估算 + 近似跳转。

### 5.3 track_total_hits：总数为什么停在 10000

**结论**：精确统计总命中数要遍历所有匹配文档，代价高；ES 默认 `track_total_hits: 10000`，超过就返回 `"relation": "gte"`，只保证"至少 1 万"。

- 需要精确总数：`true`，大结果集会明显变慢；只需要"有没有超过 N"：设成具体数字（如 1000）；只关心当前页：`false`，连 10000 都不数；单独要总数用 `_count` API，比 `_search` 轻。

**边界**：前端"共 12345 条"如果依赖 `hits.total.value`，默认只能显示"10000+"；要么接受，要么付出精确计数代价，要么用近似计数。

### 5.4 terms 聚合为什么不准

**结论**：`terms` 聚合是**两阶段近似**——每个分片只返回自己 Top `shard_size` 个桶，协调节点合并；某个 term 在某个分片排不进 Top N，它的计数就**整段丢失**，所以 `doc_count` 只会偏小，不会偏大。

```text
分片 A: a=100, b=90, c=80  → 返回 top 2: a=100, b=90
分片 B: a=10,  b=20, c=200 → 返回 top 2: c=200, b=20
全局合并: a=110, b=110, c=200   ← c 在 A 的真实计数 80 被漏掉
```

- `shard_size` 默认 `size * 1.5 + 10`；调大能降低误差，但内存与网络成本上升；
- 响应里的 `doc_count_error_upper_bound` 是误差上界，`sum_other_doc_count` 是被截断的桶计数和；
- 需要精确/全量：用 **`composite`** 聚合分页遍历，或按维度 routing 让同一 key 落同一分片，或换 OLAP 引擎；别用 `terms` 做"精确去重计数"。

**边界**：误差在长尾分布（少数大桶 + 大量小桶）时最明显；高基数维度配大 `size` 会触发 `search.max_buckets`（默认 65536）熔断。**追问方向**：两阶段归并、`shard_size` 误差上界、`composite` 分页 → [分页、深分页与聚合](search-pagination-and-aggregations.md)。

### 5.5 cardinality 与 composite

**结论**：`cardinality` 用 **HyperLogLog++** 做近似去重计数，`precision_threshold` 默认 **3000**（最大 40000），低于阈值基本精确，超过后误差约 1%~5%；`composite` 是"聚合结果的分页游标"，用于大基数维度的全量遍历。

- `cardinality` 内存固定（与基数无关），这是它快的原因，也是它近似的代价；`percentiles` 用 TDigest，同样近似，尾部更差；
- **精确去重**没有低成本方案：`scripted_metric` 单分片内存爆炸；真需要精确值就回源 OLTP/OLAP。`composite` 用 `after` 游标翻页，支持多字段与 `missing_bucket`，但**不支持按子聚合排序**，适合"导出全部分组"而不是"取 Top N"。

**追问方向**：HLL 误差公式、`shard_size` 推导、`max_buckets`、`filter`+`aggs` 分面 → [分页、深分页与聚合](search-pagination-and-aggregations.md)。

---

## 6. 分片与集群

### 6.1 分片数怎么定

**结论**：按"**单分片 10~50GB、单分片文档数不超过 2 亿、每 GB 堆不超过 20 个分片**"三条经验线估算，再为增长留一倍余量；其中"每 GB 堆 20 个分片"是**早期官方容量规划与社区沿用的经验值**，当前官方硬指标是每节点 1000 个非冻结分片、每 GB 堆 3000 个索引。分片不是越多越好，**分片数是集群状态、恢复时间与查询 fan-out 的乘数**。

| 约束 | 经验值 | 超过的后果 |
| --- | --- | --- |
| 单分片大小 | 10~50GB | 太大恢复慢、merge 重；太小分片过多 |
| 单分片文档数 | < 2 亿 | 段元数据占堆、查询变慢 |
| 每 GB 堆分片数（经验值） | < 20 | 集群状态与 master 压力 |
| 每节点分片数 | `cluster.max_shards_per_node` 默认 1000 | 拒绝创建/分配 |

估算示例：1TB 数据、目标单分片 30GB → 约 34 个主分片 → 取 32 或 36（结合节点数与增长）；日志按天/按大小 rollover，不要一次定死一年。

**边界**：主分片数只在**创建时**能定，所以宁可"略少 + 后续 split/rollover"，也不要一上来 100 片；3 节点小集群上几百个分片会先压垮 master。**追问方向**：分片容量估算、hot/warm 分层、`cluster.max_shards_per_node` → [集群架构、分片与选主](architecture-and-cluster.md)。

### 6.2 路由与主分片不可变

**结论**：默认 `shard = hash(_routing) % number_of_shards`，`_routing` 默认取 `_id`；自定义 routing 可把"同一用户/租户"固定到同一分片，减少 fan-out，但滥用会造成热点。

- 哈希是 Murmur3，`_id` 随机时分布均匀；写入、GET、DELETE、`_search` 带 `routing` 必须**一致**，否则查不到。按 `user_id` 路由后"查我的订单"只打一个分片，代价是大客户形成热点分片；
- **9.4 起新建索引直接 `hash(_routing) % number_of_shards`**，`index.number_of_routing_shards` 不再影响这些索引；老索引仍走 legacy 路径，升级后新旧分布可能不同。

主分片数创建后不可改（模数变了等于全量重路由），要变只能：

| 手段 | 方向 | 约束 | 适用 |
| --- | --- | --- | --- |
| split | 增（倍数） | 目标主分片数必须是源分片数的整数倍，且能整除源索引的 routing shards；先只读 | 单分片过大、提升并行度 |
| shrink | 减（因子） | 目标数整除源分片数；先只读 | 小索引分片过碎 |
| rollover | 换新索引 | 别名 + 条件触发 | 日志/时序按大小或时间滚动 |

**追问方向**：路由源码、`IndexRouting`、split 的 routing shards 约束 → [集群架构、分片与选主](architecture-and-cluster.md)。

### 6.3 green / yellow / red 到底意味着什么

**结论**：**green** = 主副本全部分配；**yellow** = 主分片全部分配、**副本未分配**（数据完整但无冗余）；**red** = **至少一个主分片未分配**（该分片数据不可用，查询会缺结果）。

| 状态 | 含义 | 常见原因 |
| --- | --- | --- |
| green | 全部就绪 | — |
| yellow | 副本缺失，能读能写但无冗余 | 单节点集群、副本数 > 节点数-1、磁盘水位、分配规则 |
| red | 主分片缺失，受影响分片不可读写；其他分片正常 | 节点离线且无副本、磁盘满、分片损坏 |

排查：`GET _cluster/health?level=indices` 定位索引 → `GET _cluster/allocation/explain` 看未分配原因 → 检查节点数、水位（85%/90%/95%）、分配过滤、`_cat/shards` 的 UNASSIGNED 原因。

**边界**：单节点集群必然 yellow（副本无处放），不是故障；副本设 0 可变 green 但失去冗余。**red 时不要急着删索引**，先确认能否恢复节点或从快照恢复。**追问方向**：unassigned 原因、allocation filtering、恢复限速 → [集群架构、分片与选主](architecture-and-cluster.md)、[容量规划、性能调优与故障排查](performance-and-troubleshooting.md)。

### 6.4 选主与脑裂：Zen2 的多数派

**结论**：7.0 起用 **Zen2** 选举：master-eligible 节点投票，候选需拿到 **quorum = ⌊n/2⌋ + 1** 票才能当选；term 单调递增，每个节点每个 term 只投一票，**少数派永远选不出 master**。

- 3 个 master-eligible 是最小生产配置（容忍 1 个故障）；2 个是**反模式**——quorum 为 2，挂一个就选不出 master；
- `cluster.initial_master_nodes` **只在首次 bootstrap 时使用**，集群形成后必须删除——残留会导致重启时形成"两个独立集群"；日常发现靠 `discovery.seed_hosts`；偶数节点可加 **voting-only** 节点凑 quorum，它投票但不适合当选。

**边界**：现代"脑裂"更多是**配置错误**（bootstrap 列表残留、节点被克隆、网络分区叠加错误配置）导致的"两个集群"，而不是 Zen2 允许少数派当选。另一个高频追问是"master 挂了会怎样"：重新选举期间**元数据变更**暂停，但**读写不受影响**，因为数据节点仍持有分片。

### 6.5 节点角色与磁盘水位

**结论**：生产按角色拆分——**专用 master（通常 3 个，跨 3 AZ 可 5 个，轻量、不存数据）+ data 节点（按 hot/warm/cold/frozen 分层）+ coordinating（聚合大查询）+ ingest（预处理）**；小集群可混布，但要清楚代价。

| 角色 | 职责 | 注意 |
| --- | --- | --- |
| `master` | 集群状态、分片分配、选主 | 不存数据，网络要稳 |
| `data_hot/warm/cold/frozen` | 存分片 | 按访问频率分层，cold/frozen 可配可搜索快照 |
| `coordinating` / `ingest` | 查询归并 / pipeline 预处理 | 大聚合减压 / CPU 密集，可与 coordinating 合并 |

磁盘水位：**low 85%** 不再分配新分片，**high 90%** 尝试迁走分片，**flood 95%** 索引被置为只读（`index.blocks.read_only_allow_delete`）；磁盘降到 **high 以下会自动解除**该只读块，只有异常未解除时才手动清。

**边界**：9.0 起 `cluster.routing.allocation.balance.threshold` 不允许低于 1.0（8.6.1 起这类小值已被忽略），均衡本身是启发式，分片数"不完全相等"是正常现象；专用 master 按故障域选 3 或 5——3 个容忍 1 个故障，5 个容忍 2 个（跨 3 AZ 常见），代价是更多选举通信。

---

## 7. 数据同步与一致性

### 7.1 四种同步方案与双写为什么不可靠

**结论**：MySQL → ES 的同步本质是"**把 binlog 变成幂等的索引写入**"；主流是 CDC（Canal/Debezium）为主、MQ 解耦、定时对账兜底，双写只适合极小规模或非核心数据。

| 方案 | 原理 | 优点 | 缺点 |
| --- | --- | --- | --- |
| 双写 | 业务代码同时写 DB 和 ES | 简单、实时 | 无事务、失败无补偿、并发乱序 |
| MQ 异步 | 写 DB 后发消息，消费者写 ES | 解耦、可重试、削峰 | 消息可能丢/重、有延迟 |
| CDC | 订阅 binlog | 对业务零侵入、有序、可全量+增量 | 组件多、DDL/大事务要处理 |
| JDBC 轮询 | 定时查 `update_time` | 简单 | 延迟高、压力大、删除难捕获 |

双写必然存在三个窗口：① DB 成功、ES 失败 → 搜索缺数据；② ES 成功、DB 回滚 → 幽灵数据；③ 并发更新时后发先到 → 旧值覆盖新值。**双写只能作为过渡方案**，且必须配"失败重试 + 版本号 + 定时对账"；核心链路一律以 CDC 为准。

### 7.2 幂等与版本控制

**结论**：用**业务主键作 `_id`** 获得天然幂等（重复写只是覆盖）；要防"旧值覆盖新值"，用**外部版本号**或**序列号 + 主 term**。

| 手段 | 写法 | 语义 |
| --- | --- | --- |
| 业务主键 | `PUT /idx/_doc/{order_id}` | 覆盖写，幂等 |
| 外部版本 | `?version=123&version_type=external` | 小于当前版本的写入被拒（409） |
| 外部版本（允许相等） | `version_type=external_gte` | 相等也接受，适合重放 |
| 乐观锁 | `if_seq_no=..&if_primary_term=..` | 读-改-写冲突检测 |

**边界**：`external` 版本号必须由业务保证单调（binlog 位点、`update_time` 毫秒值），否则误拒；`external` 与内部版本不能混用；`_update_by_query` 默认 `conflicts=abort`，批量修复要设 `conflicts=proceed` 并检查失败项。

**追问方向**：CDC 位点、版本冲突处理、`_update_by_query` 的 slices → [MySQL 到 ES 的数据同步与一致性](data-sync-and-consistency.md)。

### 7.3 延迟、对账与零停机重建

**结论**：同步延迟 = **binlog 采集 + MQ 堆积 + 写入 + refresh（≤1s）**；一致性靠"**幂等写 + 版本号 + 定时对账 + 可重放**"四件套，而不是靠"保证不丢"。

- 监控：CDC 位点 lag、MQ 堆积、ES 写入 429、refresh 延迟；读己之写直接读主库，或关键请求带 `refresh=wait_for`；
- 对账：按天抽样比对 count、主键集合、关键字段 checksum；差异按主键回补，不要全量重灌；
- 全量 + 增量的顺序：**先全量、再增量**，增量起点必须是全量开始前的位点（否则中间变更丢失）；全量期间的新写入靠双写/重放补齐；
- 零停机重建：新索引 + 双写 + 全量 + 追增量 + 对账 + 切别名，任何一步失败都能回滚。

**边界**：ES 不是强一致系统，"最终一致"是设计前提；如果业务要求"下单后立刻按任意条件搜到"，这个查询就不该走 ES。

---

## 8. 性能与排障

### 8.1 堆与容量：31GB 与 page cache

**结论**：堆不超过物理内存的 **50%**，且尽量不超过 **~31GB**（压缩指针边界）；剩下的一半留给操作系统 **page cache**——Lucene 段文件读取几乎全靠它，堆给多了反而拖慢查询。

- 堆里放：段元数据、fielddata、聚合桶、请求/响应缓冲、translog 缓冲；堆外由 page cache 缓存索引文件；
- 超过 31GB 后对象指针从 4 字节变 8 字节，同样堆能放的对象变少——**"堆越大越好"是错的**；
- 单节点分片数按"每 GB 堆 20 个分片"这一**早期官方/社区经验值**控制，分片元数据是堆的固定开销；当前官方硬指标是每节点 1000 个非冻结分片、每 GB 堆 3000 个索引；容器里要给 ES 留足 page cache。

### 8.2 写入调优清单

**结论**：写入优化按"**减少每次写的固定成本 → 减少段的数量 → 减少索引结构**"三层做，而不是先调线程池。

| 层 | 手段 | 代价 |
| --- | --- | --- |
| 请求 | bulk 5~15MB（社区经验）、并发 2~4、避免单条循环 | 失败要逐条重试 |
| 可见性 | 导入期 `refresh_interval: -1`，导完恢复 | 期间不可搜 |
| 持久化 | 可重放的日志/指标导入期可切 `async`；权威数据/订单保持 `request` | 异步最多丢 5s 已 ack 写 |
| 副本 | 导入期 `number_of_replicas: 0`，导完加回 | 期间无冗余 |
| 结构 | 不检索的字段 `index: false`、不聚合的 `doc_values: false` | 失去对应能力 |

**边界**：`refresh_interval: -1` 只适合批量导入，长期关闭会让"写完多久能搜到"变成"下次手动 refresh"；`async` 的 `sync_interval` 默认 5s，要明确说出"接受丢 5 秒"。**追问方向**：写入成本模型、merge 压力、index buffer → [容量规划、性能调优与故障排查](performance-and-troubleshooting.md)、[写入链路、refresh 与近实时语义](write-path-and-near-real-time.md)。

### 8.3 查询调优清单

**结论**：查询优化按"**减少扫描文档数 → 减少参与打分文档数 → 减少传输与堆占用**"三层做；大部分慢查询不是 ES 慢，而是查询写法让它在扫全索引。

- 结构化条件全进 `filter`，只让影响相关性的条件进 `must`；用 `_source` 过滤或 `stored_fields`，别把大字段全拉回来；
- 避免前置通配、`regexp`、`script`、`fuzzy`、`query_string` 通配；前缀补全用 completion suggester 或 `search_as_you_type`；
- 能按 routing 定位就别全分片 fan-out；大聚合用 `composite` 分页、预聚合或走 OLAP，控制 `size`/`shard_size`；
- 只读索引可 `force_merge` 成 1 个段（提升查询、降段开销），但**不要在活跃写入索引上做**；用 `profile: true` 看各阶段耗时，用 slow log 找长尾。

### 8.4 熔断、429 与排障路径

**结论**：ES 用**熔断器**防 OOM（父级 95%、fielddata 40%、request 60%、in-flight 100%），用**线程池队列**做背压；写入返回 429 说明队列满，正确反应是**降速/扩容**，而不是无限重试。

| 信号 | 含义 | 处理 |
| --- | --- | --- |
| `circuit_breaking_exception`（parent） | 堆使用逼近上限 | 降聚合/分页规模，查大查询 |
| fielddata 熔断 | 对 text 做排序/聚合 | 改 keyword + doc values |
| 429 `es_rejected_execution_exception` | 线程池队列满 | 客户端退避、降并发、加节点 |

排障顺序：先看**集群健康与分片状态**，再看**线程池与节点资源**，最后看**单条查询**：

| 现象 | 第一现场 | 常见根因 |
| --- | --- | --- |
| 查询变慢 | `_nodes/stats`、slow log、`profile` | 大聚合、深分页、脚本、前置通配、分片过多 |
| 写入 429 | `_cat/thread_pool`、bulk 响应 | 并发过高、merge 跟不上、磁盘慢 |
| 集群 red | `_cat/shards`、allocation explain | 节点掉线无副本、磁盘满、分片损坏 |
| 节点频繁掉出 | GC 日志、`_nodes/stats/jvm` | 堆过大/过小、fielddata、大查询 |

**追问方向**：慢查询日志配置、熔断阈值、red 恢复流程 → [容量规划、性能调优与故障排查](performance-and-troubleshooting.md)。

---

## 9. 搜索应用工程

### 9.1 补全：completion suggester 而不是 wildcard

**结论**：前缀补全用 **completion suggester**——候选词建成 FST 常驻内存，前缀查询接近 O(前缀长度)，还支持权重与上下文过滤；用 `wildcard`/`prefix` 查倒排做补全是典型的杀鸡用牛刀。

- 字段类型 `completion`，写入提供 `input`/`weight`，查询用 `suggest`；`context` 可按城市、类目过滤候选；
- 中文补全要配拼音/首字母多字段，否则用户打"sj"出不来"手机"；
- `search_as_you_type` 是另一条路：edge n-gram 建索引，支持中间词匹配，但索引膨胀明显；
- 补全候选通常来自业务词表，不要指望它做语义理解。

### 9.2 纠错与高亮

**结论**：纠错用 **term/phrase suggester**（基于词典编辑距离），高亮用 **unified highlighter**（9.x 默认）；两者服务"让用户看懂为什么这条被召回"，不是召回本身。

- `term suggester` 单词级纠错；`phrase suggester` 整句纠错，需 `collate` 用原查询验证候选是否真能召回；
- 纠错会改变召回集，必须"原文优先、纠错兜底"，并监控纠错率；
- 高亮有 CPU 与响应体积成本，列表页控制 `fragment_size`/`number_of_fragments`；`nested` 字段要高亮必须用 `inner_hits`。

### 9.3 排序治理：相关性之上的业务排序

**结论**：搜索排序 = **相关性（BM25）+ 业务信号（销量/评分/时效）+ 规则（置顶/屏蔽/多样性）**；三者分层治理，不能把所有逻辑塞进一个 `script_score`。

| 层 | 手段 | 说明 |
| --- | --- | --- |
| 相关性 | boost、`multi_match`、同义词 | 决定"文本有多相关" |
| 业务信号 | `function_score`、`rank_feature` | 销量、评分、上新时间 |
| 规则 | query rules、pin/unpin | 运营干预、合规屏蔽 |
| 精排 | `rescore`、LTR | 只对 Top-N 重排，成本可控 |

**边界**：`function_score` 的分数与 BM25 量纲不同，直接相乘/相加要归一化；LTR 需要标注数据与特征工程，**没有评估集的 LTR 是玄学**。

### 9.4 评测与多租户

**结论**：相关性调优必须可度量——离线用 **NDCG@k / MRR / Recall@k**（标注集或点击日志构造），在线用 **CTR、转化率、无结果率、改写率**，并通过 A/B 或灰度验证；多租户则是"隔离性 / 成本 / 运维复杂度"的三角取舍。

- 评测集覆盖头部词、长尾词、零结果词；NDCG 看好结果是否靠前，MRR 看第一个正确结果位置，Recall 看该召回的有没有召回。在线指标会被位置偏差污染，点击率高不等于相关性强；每次改 boost/同义词/分析器都跑同一套评测集；
- 多租户三种模式：共享索引 + `tenant_id` filter（最省、隔离差）、共享索引 + routing（少 fan-out、易热点）、独立索引（隔离最好、分片爆炸）；折中是"大租户独立、小租户共享 + routing"，应用层必须强制注入租户条件防越权。

**追问方向**：completion suggester 参数、LTR/query rules、评测指标 → [搜索应用工程](search-application-engineering.md)。

---

## 10. 向量与混合检索

### 10.1 dense_vector 与 HNSW

**结论**：`dense_vector` 存 embedding，`index: true` 时用 **HNSW** 建近似最近邻图；查询用 `knn`，通过 `num_candidates` 控制"候选越多越准、越慢"。

```json
"embedding": { "type": "dense_vector", "dims": 768, "similarity": "cosine",
  "index_options": { "type": "hnsw", "m": 16, "ef_construction": 100 } }
```

- `similarity`：`cosine`（文本常用）、`dot_product`、`l2_norm`、`max_inner_product`；
- HNSW 参数：`m`（每层连接数，默认 16，越大越准越占内存）、`ef_construction`（建图候选，默认 100）；
- 查询：`knn: { field, query_vector, k, num_candidates }`，`num_candidates` 默认约 `1.5 × k`，调大提升召回、增加延迟；`dims` 上限 4096。

**边界**：HNSW 是**近似**算法，召回率不是 100%；向量相似不等于业务相关，必须用 recall@k 评测；embedding 模型换了，旧向量全部失效，要重建索引。**追问方向**：HNSW 构建、`num_candidates` 调参、向量索引内存账本 → [向量检索、HNSW 与混合检索](vector-search-and-hybrid.md)。

### 10.2 filtered kNN 与量化

**结论**：带过滤的 kNN 不能简单"先图搜索再过滤"——过滤掉太多会导致结果不足；ES 支持在 HNSW 搜索时应用 filter，但**过滤选择性极高时召回与延迟都会退化**。向量最大的成本是内存，量化用少量召回损失换数倍内存下降。

- 高选择性过滤（如只查某商户的 100 条商品）时，暴力扫描反而更快，可考虑 `flat` 索引；过滤字段用 keyword/数值，不要对 text 做 filter。

量化选项：

| 量化 | 压缩比 | 说明 |
| --- | --- | --- |
| `int8_hnsw` | 4× | 每维 1 字节，精度损失小，常用 |
| `bbq_hnsw`（BBQ 技术 9.0 GA，索引类型 9.1 GA） | ~32× | Better Binary Quantization，二值 + 旋转/校正 |
| `bbq_disk`（9.2，DiskBBQ） | 磁盘驻留 | 向量放磁盘、内存只留量化索引 |

**边界**：量化后要做 **oversample + rescore**（多取候选、用原始向量重算）才能保住召回；`bbq_disk` 适合"内存装不下、能接受略高延迟"的冷/温向量；任何量化都要用真实数据测 recall，不要只看压缩比。

### 10.3 混合检索与 semantic_text

**结论**：关键词擅长精确匹配（型号、SKU、人名），向量擅长语义相似；两者**分数不可比**，融合要么归一化后加权，要么用 **RRF 按排名融合**。

```text
RRF score(d) = Σ_i 1 / (rank_constant + rank_i(d))     # rank_constant 默认 60
```

- RRF 只看"在第 i 路召回里排第几"，不需要分数归一化，工程上最稳；ES 的 `rrf` retriever 可组合 `standard`（BM25）与 `knn`，`rank_window_size` 控制每路取多少；
- **semantic_text（9.0 GA）** 把"文本 → embedding → 写入 → 查询时 embedding"全托管：mapping 声明 `inference_id`，写入自动推理、查询自动向量化；
- 边界：semantic_text 推理有延迟与成本，**换模型/换 `inference_id` 要 reindex**；混合检索的收益要用 A/B + recall@k 证明，不是"上了向量就一定更好"。

### 10.4 边界与选型：向量不是替代关键词

**结论**：向量检索解决"语义相似"，不解决"精确匹配、过滤、聚合、排序治理"；生产搜索几乎都是**倒排 + 向量 + 业务规则**的组合，而不是二选一。

- 专用向量库（Milvus/Qdrant/pgvector）在纯向量规模、索引算法上更专；ES 胜在**全文 + 过滤 + 聚合 + 运维统一**；
- 向量维度、量化方式、`num_candidates` 都要用真实数据压测；`rank_vectors`（9.0 起 Preview）是 late-interaction 字段，精度更高但存储大，**Preview 特性不要上生产**；
- 选型判断：已有 ES 且查询带大量结构化过滤 → 先用 ES 的 kNN；纯语义检索、十亿级向量、成本敏感 → 评估专用向量库。

**追问方向**：HNSW 构建、量化召回、RRF 参数、VectorDB index mode → [向量检索、HNSW 与混合检索](vector-search-and-hybrid.md)。

---

## 11. ES|QL、9.x 演进与选型

### 11.1 ES|QL 与 LOOKUP JOIN

**结论**：ES|QL 是 ES 自研的**管道查询语言**，用 `FROM | WHERE | STATS | SORT | LIMIT` 描述"数据怎么流"，在服务端计算、只返回结果列；ES|QL 本身于 **8.14（2024-06）GA**，9.0 技术预览、**9.1 GA** 的 `LOOKUP JOIN` 让它在查询期补一个小维表。

```text
FROM logs-*
| WHERE @timestamp > NOW() - 1 hour
| STATS errors = COUNT(*) BY service.name
| SORT errors DESC
| LIMIT 10
```

- 端点：`POST /_query?format=json|csv|txt`；优势是服务端过滤/聚合、减少传输、语法接近 SQL；
- `LOOKUP JOIN`：维表索引设 `index.mode: lookup`，语法 `FROM orders | LOOKUP JOIN products ON product_id`，适合类目名、门店、汇率等**小且相对静态**的维表；
- **边界**：ES|QL 不是 SQL 全兼容（FROM 子查询 9.5 GA，IN/NOT IN 子查询 9.6 GA）；LOOKUP JOIN 不是通用 join，右表必须小；客户端/ORM 生态还不如 DSL 成熟。

### 11.2 9.x 版本时间线

**结论**：9.x 的主线是"**Lucene 10 底座 + 向量能力 + ES|QL 补齐 + 列存探索**"；面试能报出关键版本与特性，比背参数更能体现跟踪能力。

| 版本 | 时间 | 关键变化 |
| --- | --- | --- |
| 8.19 | 2025~2026 | 8.x 收尾线，2026-11 仍有 8.19.26 补丁 |
| **9.0** | 2025-04 | Lucene 10.1 / JDK 21；semantic_text GA、BBQ 技术 GA；rank_vectors Preview；LOOKUP JOIN 预览；Entitlements 取代 SecurityManager |
| 9.1 | 2025 | LOOKUP JOIN GA；bulk 协调独立线程池 |
| 9.2 | 2025-10 | DiskBBQ；向量默认不进 `_source`；ES\|QL 时序函数 |
| 9.5 | 2026-08 | Columnar Mode 技术预览；VectorDB index mode；PromQL GA；FROM 子查询 GA |
| **9.6** | 2026-11-23（Serverless 首发） | S3 Data Federation 技术预览；Views GA；IN/NOT IN 子查询 GA |

**边界**：9.6 先在 Elastic Cloud Serverless 上线，ECH 与自建预计 2026-12 初跟进；生产升级不要追"最新"，要等目标版本补丁与插件（IK 等）就绪。

### 11.3 Columnar Mode、PromQL 与 Lucene 10

**结论**：新特性代表三个方向——**列存降分析成本、PromQL 降迁移成本、Lucene 10 抬高性能底座**；Columnar Mode 与 VectorDB mode 仍是预览，PromQL 与 Lucene 10 已 GA，生产选型要按成熟度区分。

- **Columnar Mode（9.5 技术预览）**：列式存储组织索引，`_source` 可由 doc_values 重建；对日志/分析型负载有吸引力，但仍是 Preview——`ignore_above` 不生效、`dynamic: false` 的新字段会丢、部分 API 不完整；**VectorDB index mode（9.5）** 则面向向量负载，简化向量库式使用；
- **PromQL（9.5 GA）**：用 PromQL 查 metrics，方便从 Prometheus 迁移，仅适合时序指标；
- **Lucene 10 + JDK 21**：向量 API 让 kNN 更快，但带来插件重编译、Snowball 词干算法变化（官方明确相关索引应 reindex）、deprecated API 移除等连锁反应。

**面试口径**：能说"Columnar Mode 是技术预览，我会先在日志集群做 PoC，不放进核心搜索"就是加分项。

### 11.4 许可与 OpenSearch 对比

**结论**：许可上 ES 从 2021 年的 SSPL/Elastic License 双许可，到 **AGPLv3 于 2024-08/09 宣布加入、随 8.16（2024-11-13）GA 提供**；OpenSearch 是 AWS 主导的 **7.10.2 Apache 2.0 分叉**。选型不是"谁更强"，而是"许可合规、功能差距、托管生态"三者的权衡。

| 维度 | Elasticsearch | OpenSearch |
| --- | --- | --- |
| 许可 | AGPLv3 / Elastic License 2.0 / SSPL（8.16 起三选一） | Apache 2.0 |
| 血统 | 原厂持续演进（9.x） | 7.10.2 分叉，独立演进 |
| 向量/混合检索 | kNN、BBQ、DiskBBQ、RRF、semantic_text | k-NN 插件、混合搜索，节奏不同 |
| 托管 | Elastic Cloud、各家云托管 | AWS OpenSearch Service 深度集成 |

**判断**：已有 ES 技能与 Kibana 体系、需要向量+全文一体 → ES；强 Apache 许可诉求、深度绑定 AWS → OpenSearch；两者 API 有兼容但不完全等价，迁移要逐项验证（尤其向量、ILM、安全）。

**追问方向**：ES|QL 语法与限制、breaking changes、许可细节 → [ES|QL、9.x 演进与生态选型](esql-and-new-versions.md)。

---

## 12. 生命周期、快照与高可用运维

### 12.1 ILM 与 TSDS

**结论**：ILM 用"**阶段 + 动作 + 最小年龄**"管理索引一生：hot（写入）→ warm（只读、合并/缩分片）→ cold（完全挂载的可搜索快照）→ frozen（共享缓存快照）→ delete；rollover 是 hot 阶段的核心动作。

| 阶段 | 典型动作 | 目的 |
| --- | --- | --- |
| hot | rollover（`max_age`/`max_docs`/`max_primary_shard_size`） | 控制单索引大小 |
| warm | `forcemerge`、`shrink`、`allocate` | 降段数、降分片数、迁到廉价节点 |
| cold | `searchable_snapshot`（完全挂载 `full_copy`，`restored-` 前缀） | 存储降本，查询仍可用 |
| frozen | `searchable_snapshot`（部分挂载 `shared_cache`，`partial-` 前缀） | 极低成本长期留存 |

- `min_age` 从**索引创建或最近一次 rollover 的时间**算，不是从上一阶段结束算；`searchable_snapshot` 需要相应订阅；rollover 条件设错会产出大量小索引；
- **data stream** 是"只追加、按 rollover 生成后备索引"的逻辑名，写入自动进当前写索引，查询跨所有后备索引，适合日志/指标/事件，不支持按文档更新/删除；
- **TSDS**（`index.mode: time_series`）要求声明 `time_series_dimension` 与 `time_series_metric`，排序与压缩针对时序优化；`logsdb` 索引模式进一步压缩日志存储。

### 12.2 快照与 CCR

**结论**：快照是**段级增量**备份，第一次全量、后续只传新段；用 **SLM** 定时执行并保留 N 份，是集群级灾备基线。CCR 则把 leader 索引的写入**异步复制**到另一个集群，用于异地灾备与就近读。

- 仓库用 S3/GCS/Azure/HDFS，生产不要用节点本地盘；恢复前索引要 close 或删除；`wait_for_completion=false` 异步执行，监控 `_snapshot/_status`；
- 快照不能替代主库备份：ES 是检索副本，真正的 source of truth 在 MySQL/对象存储；**没演练过的快照等于没有**；
- CCR 需要 Platinum/Enterprise 订阅，follower 只读、冲突以 leader 为准，复制异步有延迟；`auto_follow` 可按 pattern 自动跟随新索引。

### 12.3 部署拓扑与滚动升级

**结论**：生产最小拓扑是 **3 个专用 master-eligible + N 个 data 节点**，master 分布在不同 AZ；滚动升级逐节点、保 quorum、先备份、先读 breaking changes。

1. 读 breaking changes 与弃用清单（`GET _migration/deprecations`），确认插件（IK 等）有对应版本；
2. 全量快照 + 验证可恢复；
3. 逐节点：`cluster.routing.allocation.enable=primaries`（避免副本搬迁风暴）→ 停节点 → 升级 → 启动 → 等加入 → 设回 `null` → 等 green 后再处理下一个节点；
4. **同一时刻只停一个 master-eligible 节点**，保证多数派始终在线；升级后验证查询、写入、ILM、CCR、安全配置。

**边界**：跨大版本不能直接跳——必须先到 8.19 最新补丁，再升级到 9.x；进入 9.x 后可直接到目标 minor（如 9.5.7）。快照只保证相邻大版本恢复；升级期间不要做 mapping 变更。

### 12.4 安全基线

**结论**：8.0 起 **security 默认开启**（TLS + 用户认证），生产必须配 RBAC、API key、网络隔离与审计；9.0 用 **Entitlements** 替代 SecurityManager，限制插件/脚本越权访问。

- 角色支持索引级/字段级/文档级权限，`role_mapping` 对接 LDAP/SAML/OIDC；服务间用 **API key**，不共享超级用户密码；
- 传输层 TLS、节点间 TLS、HTTPS 三件套都要开；审计日志、IP 过滤按合规要求配置；
- 不要把 ES 端口暴露公网，Kibana 也要独立认证。

**追问方向**：ILM 策略细节、快照仓库配置、CCR 拓扑、升级检查清单 → [索引生命周期、快照、CCR 与高可用运维](ops-lifecycle-and-availability.md)。

---

## 13. 快问快答 42 题

| # | 问题 | 一句话答案 |
| --- | --- | --- |
| 1 | 默认主分片/副本数 | 各 1（7.0 起） |
| 2 | 默认 refresh 间隔 | 1s |
| 3 | 写入后多久能搜到 | 默认下一次 refresh（≤1s）；`GET _doc` 实时 |
| 4 | update 的本质 | 标记删除旧文档 + 写入新文档，段不可变 |
| 5 | translog 的作用 | refresh 前宕机靠它恢复；默认 `durability=request` |
| 6 | refresh 与 flush 的区别 | refresh 让数据可搜；flush 是 Lucene commit + 清 translog |
| 7 | merge 做什么 | 合并小段、物理删除 tombstone、降低查询开销 |
| 8 | 倒排为什么快 | 词 → 文档列表，查词典 + 取 posting + 求交 |
| 9 | doc values 是什么 | 列式正排，磁盘存储，服务排序/聚合/脚本 |
| 10 | text 能直接排序吗 | 不能，fielddata 默认关；用 keyword 子字段 |
| 11 | term 查 text 为什么空 | 索引里是分词后的 token，不是整串 |
| 12 | 中文 standard 的问题 | 按单字切分，精度差；生产用 IK |
| 13 | mapping 能改类型吗 | 不能，只能新建索引 + reindex |
| 14 | nested 解决什么 | 数组对象交叉匹配；代价是每对象一条 Lucene 文档 |
| 15 | query 与 filter 的区别 | 是否算分、是否可缓存 |
| 16 | should 什么时候可选 | 有 must/filter 时只影响分数，否则至少匹配 1 个 |
| 17 | BM25 的两个参数 | `k1=1.2`（词频饱和）、`b=0.75`（长度归一） |
| 18 | 分片间分数可比吗 | 默认局部 IDF，不可比；调试用 `dfs_query_then_fetch` |
| 19 | 深分页的错误答案 | 调大 `max_result_window`，每片仍要取 from+size |
| 20 | 三种翻页方案 | from/size、search_after+PIT、scroll |
| 21 | max_result_window 默认值 | 10000（from+size 之和） |
| 22 | track_total_hits 默认 | 10000，超过返回 `relation: gte` |
| 23 | terms 聚合为什么不准 | 各分片只回 Top `shard_size` 桶，长尾被截断 |
| 24 | shard_size 默认公式 | `size * 1.5 + 10` |
| 25 | cardinality 的精度 | HLL++，`precision_threshold` 默认 3000 |
| 26 | 路由公式 | `hash(_routing) % number_of_shards` |
| 27 | 主分片数能改吗 | 不能；split/shrink/rollover/reindex |
| 28 | yellow 是什么意思 | 主分片全分配、副本未分配，数据完整但无冗余 |
| 29 | red 是什么意思 | 至少一个主分片未分配，部分数据不可用 |
| 30 | 选主 quorum | `⌊n/2⌋+1`，Zen2，term 单调 |
| 31 | initial_master_nodes 何时删 | bootstrap 完成后立即删，否则可能形成双集群 |
| 32 | 为什么不能当主库 | 无事务、近实时、更新贵、副本非多数派 |
| 33 | 双写为什么不可靠 | 无分布式事务 + 并发乱序；应走 CDC + 版本号 |
| 34 | 防旧值覆盖用什么 | `version_type=external` / `if_seq_no+if_primary_term` |
| 35 | 堆怎么设 | ≤ 物理内存 50%，且尽量 ≤ 31GB，留 page cache |
| 36 | bulk 单批多大 | 5~15MB（社区经验），逐条检查 `items[].status` |
| 37 | 429 说明什么 | 线程池队列满，应降速/扩容而不是死重试 |
| 38 | kNN 的关键参数 | 建图 `m/ef_construction`，查询 `num_candidates` |
| 39 | BBQ / DiskBBQ | BBQ 技术 9.0 GA、`bbq_hnsw` 索引类型 9.1 GA（~32×）/ DiskBBQ 磁盘驻留（9.2） |
| 40 | 混合检索怎么融合 | RRF 按排名融合（`rank_constant` 默认 60） |
| 41 | ES\|QL LOOKUP JOIN 版本 | 9.0 技术预览，9.1 GA |
| 42 | Columnar Mode 能上生产吗 | 9.5 技术预览，不建议核心业务 |

---

## 14. 面试答题模板与反问

### 14.1 范例一："ES 写入后多久能搜到？"

> **结论**：默认最多 1 秒——写入先进内存 buffer 和 translog，refresh 生成新段后才可被搜索，这是"近实时"而不是"实时"。
> **机制**：写请求路由到主分片，写 Lucene buffer + translog，同步复制到所有 in-sync 副本后应答；后台每 1s refresh 一次，把 buffer 变成新 segment 并打开新 reader；GET by id 走 translog 实时读，不受 refresh 影响。
> **边界**：`refresh=wait_for` 能等到可见但拖慢写；高频 refresh 产生小段、merge 压力大；副本复制不是多数派确认，主分片故障仍可能丢最近写入（取决于 translog durability）。
> **实践**：批量导入时 `refresh_interval=-1`、副本设 0，导完恢复；搜索页接受 1s 延迟，下单后的"我的订单"直接读主库。

### 14.2 范例二："线上 ES 查询突然变慢，怎么排查？"

> **结论**：先分清"集群级"还是"单查询级"——集群级看线程池、GC、merge、磁盘；单查询级看 profile 与 slow log，不要一上来就改分片。
> **机制**：`_cat/thread_pool` 看 search/write 的 queue 与 rejected；`_nodes/stats` 看 JVM/segment/merge；slow log 找长尾；`profile: true` 看 query/fetch/aggregation 各阶段耗时；`_nodes/hot_threads` 看 CPU 热点。
> **边界**：慢查询日志只记服务端耗时，不含网络与客户端排队；`profile` 本身有开销，不要在生产长时间开；分片过多会放大 fan-out，但加分片不一定更快。
> **实践**：曾遇到大 `terms` 聚合把堆打到 90%、触发熔断拖慢全集群；改成 `composite` 分页 + 预聚合，并把 `search.max_buckets` 纳入告警。

### 14.3 范例三："为什么不该把 ES 当主库？"

> **结论**：ES 是检索副本，不是事务型数据库；近实时、无事务、删+写更新、非多数派复制，任何一条都会让业务数据出错。
> **机制**：写入 refresh 前不可见；更新是 delete+index，旧数据等 merge 回收；副本同步是主分片等所有 in-sync 副本，不是 quorum；没有跨文档事务与外键约束。
> **边界**：可以用 `refresh=wait_for`、外部版本号、CDC 对账把一致性做到"工程可接受"，但成本高于直接用 MySQL；ES 的价值在检索，不在存储。
> **实践**：MySQL 为 source of truth，CDC 同步到 ES，索引可随时重建；"ES 数据丢了"按"重建 + 对账"处理，而不是把 ES 当账本。

### 14.4 不会答时怎么办

不要编。可以说："这块我没在生产踩过，我的理解是……（讲机制），如果是我会先用 `_analyze`/`profile` 在测试集群验证。" 也可以拉回相邻领域："这和 MySQL 深分页类似，本质都是 offset 越大、无效扫描越多。" 面试官更怕"张口就来"，不怕"知道边界"。

### 14.5 可以反问的问题

- 你们 ES 集群规模多大、分片数怎么规划的？有没有踩过分片过多的坑？
- 数据同步走 CDC 还是双写？延迟和一致性怎么监控？
- 相关性/向量检索有评测集吗？排序效果怎么衡量？
- 9.x 升级计划怎么排？插件（IK 等）和快照恢复路径验证过吗？

---

## 15. 参考资料

- Elasticsearch 9.5 官方文档：<https://www.elastic.co/guide/en/elasticsearch/reference/9.5/index.html>
- 当前版本文档入口：<https://www.elastic.co/guide/en/elasticsearch/reference/current/index.html>
- Mapping 与字段类型：<https://www.elastic.co/guide/en/elasticsearch/reference/current/mapping.html>
- Query DSL：<https://www.elastic.co/guide/en/elasticsearch/reference/current/query-dsl.html>
- 分页与 search_after/PIT：<https://www.elastic.co/guide/en/elasticsearch/reference/current/paginate-search-results.html>
- 聚合：<https://www.elastic.co/guide/en/elasticsearch/reference/current/search-aggregations.html>
- 索引生命周期管理：<https://www.elastic.co/guide/en/elasticsearch/reference/current/index-lifecycle-management.html>
- 快照与恢复：<https://www.elastic.co/guide/en/elasticsearch/reference/current/snapshot-restore.html>
- 跨集群复制：<https://www.elastic.co/guide/en/elasticsearch/reference/current/xpack-ccr.html>
- kNN 与向量检索：<https://www.elastic.co/guide/en/elasticsearch/reference/current/knn-search.html>
- ES|QL：<https://www.elastic.co/guide/en/elasticsearch/reference/current/esql.html>
- 9.0 迁移与 breaking changes：<https://www.elastic.co/guide/en/elasticsearch/reference/9.0/migrating-9.0.html>
- Release notes：<https://www.elastic.co/guide/en/elasticsearch/reference/current/release-notes.html>
- Lucene 10 文档：<https://lucene.apache.org/core/10_1_0/index.html>
- OpenSearch 官方站：<https://opensearch.org/>
- 《Elasticsearch 源码解析与优化实战》—— 写入、段合并与集群机制的国内经典

> 口径说明：默认值按 9.5 官方文档核对；分片大小、每 GB 堆分片数、bulk 大小均为经验值而非硬限制，其中"每 GB 堆 20 个分片"是早期官方容量规划与社区沿用经验、"bulk 5~15MB"是社区经验，官方硬指标与调参方法见 §6.1、§8.2；9.6 的 Serverless 首发与 ECH/自建时间线以官方发布公告为准；Columnar Mode、VectorDB index mode、rank_vectors 均为预览特性，生产可用性以目标版本 release notes 为准。

---

## 附：一页速记

**定位层**
1. ES = 分布式 Lucene 封装：检索靠 Lucene，分布式靠 ES；分片是分配单位、段是搜索单位、文档是写入单位。
2. 不是主库：无事务、近实时、更新=删+写、副本非多数派；source of truth 在 MySQL/对象存储，ES 可重建。

**索引与写入层**
3. 倒排 = 词 → posting list；FST 管词典，delta+位打包+skip 管 posting；前缀/通配/正则要遍历词典。
4. 写入：路由 → 主分片写 buffer+translog → 同步所有 in-sync 副本 → 应答；refresh（1s）后才可搜，GET 实时。
5. flush = Lucene commit + 清 translog；merge 合并段并清 tombstone；update 是 delete+index，频繁更新会段膨胀。
6. bulk 5~15MB（社区经验，非官方默认；官方方法是 100 条起倍增、单请求几十 MB 内），逐条看 `items[].status`；导入期关 refresh、副本设 0，仅可重放数据把 translog 设 async。

**Mapping 与查询层**
7. mapping 不可变：改类型只能 reindex + 别名切换；text 分词、keyword 精确；中文用 IK，standard 按字切。
8. query 算分、filter 可缓存；结构化条件全进 filter；should 在有 must/filter 时只影响分数。
9. BM25：k1=1.2、b=0.75；分片局部 IDF，跨片分数不可比；调相关性先召回、再权重、再业务信号、最后 LTR。
10. 排序会丢 `_score`；text 不能排序；深分页换 `search_after`+PIT，调大 `max_result_window` 是错的。

**分页与聚合层**
11. from/size 是"每片取 from+size 再归并"，深了必慢；上限 10000 是保护。
12. track_total_hits 默认 10000；terms 各片只回 Top shard_size，doc_count 偏小；cardinality 是 HLL 近似（默认 3000 阈值）。

**集群层**
13. 单分片 10~50GB、每 GB 堆 <20 分片、每节点 1000 分片上；主分片不可改，用 split/shrink/rollover。
14. 路由 `hash(_routing) % 主分片数`；9.4+ 新索引直接取模，老索引走 legacy。
15. green/yellow/red：副本缺失是 yellow，主分片缺失是 red；单节点 yellow 是正常。
16. Zen2：quorum = n/2+1；`initial_master_nodes` 只在 bootstrap 用，之后必须删；2 个 master 是反模式。

**同步与运维层**
17. 双写不可靠（无事务+乱序）；CDC 为主，业务主键幂等 + external version 防旧覆盖 + 定时对账。
18. 堆 ≤50% 且 ≤31GB，留 page cache；429 是线程池满，降速/扩容；熔断父级 95%。
19. ILM：hot→warm→cold→frozen→delete；快照段级增量 + SLM；CCR 异步复制，follower 只读。
20. 滚动升级逐节点、保 quorum、先快照；快照只保证相邻大版本恢复。

**新版本层**
21. 9.0：Lucene 10.1 + JDK 21、semantic_text GA、BBQ 技术 GA、LOOKUP JOIN 预览、Entitlements；9.1 JOIN GA；9.2 DiskBBQ + 向量不进 `_source`。
22. 9.5：Columnar Mode 预览、VectorDB index mode、PromQL GA；9.6：S3 Data Federation 预览、Views/IN 子查询 GA。
23. 向量：HNSW（m/ef_construction/num_candidates），量化 int8/BBQ/DiskBBQ，混合检索用 RRF（rank_constant 60）。
24. 许可：AGPLv3/ELv2/SSPL（8.16 起）；OpenSearch 是 7.10.2 的 Apache 2.0 分叉，API 兼容但不等价。

**一句话**
> ES 的所有面试题，最终都指向同一个判断：**你知不知道自己在用"不可变段 + 近实时刷新 + 分片归并"换取检索性能，并且清楚这个交换在更新、深分页、聚合精度与一致性上会在哪里失效、代价由谁承担。**

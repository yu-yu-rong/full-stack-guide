# Query DSL、BM25 与相关性排序：从查询树到打分公式

> 一句话概括：Query DSL 不是「拼一个 JSON 查数据」，而是「把业务意图编译成一棵 Lucene 查询树」——叶子查询决定召回，bool 决定布尔语义，BM25 决定打分，boost / function_score / rescore 决定最终排序；当结果「搜得到但排不对」时，顺序永远是先查分词、再查统计、最后才动参数。

预计阅读时间：大约 80 分钟

所属主题：[Elasticsearch 常见面试题总结](summary.md)

版本基线：本文以 **Elasticsearch 9.5**（2026-11-23 补丁 9.5.7）为基线。9.0（2025-04）起底层为 **Lucene 10.x（9.0 为 10.1）+ JDK 21**；8.0 起 URL 中不再有 type（`/index/_search`），`query_string` 仍保留但官方推荐 `simple_query_string`。向量与混合检索不在本篇范围，见 [向量检索与混合检索](vector-search-and-hybrid.md)；分词与倒排结构见 [倒排索引与 Lucene](inverted-index-and-lucene.md)。

---

## 0. 阅读路线

| 读者 | 建议阅读 | 关注点 |
| --- | --- | --- |
| 初级 / 刚写 DSL | 第 1 章、第 3 章、7.1、第 10 章 | 会选叶子查询、知道 term 与 match 的区别、能看懂 `_explain` |
| 中级 / 日常开发 | 全部，重点 2、4、5.1~5.4、6.3、6.4、9 | bool 默认语义、BM25 各因子、function_score 与 rescore 的取舍 |
| 高级 / 准备面试 | 1.4、2.2、3.4、4.2、5.2~5.5、6.4、9.3、第 11 章 | 查询树编译链、分片统计偏差、boost 不归一化、`_score` 不可比 |
| 资深 / 做搜索治理 | 5.5、6.5、8、9、10 | 相关性评估闭环、成本边界、线上排障方法论 |

目录：

1. DSL 全景：请求骨架、叶子查询与复合查询
2. query context 与 filter context
3. term 与 match：分析器决定生死
4. bool 语义与评分合并
5. BM25：公式、解释与分片统计
6. 打分控制：boost、boosting、function_score 与 rescore
7. 排序：sort 与 `_score` 的取舍
8. 相关性工程：从「搜得到」到「排得对」
9. 反例与边界
10. 调试方法论
11. 高频追问集
12. 参考资料
13. 附：一页速记

全文共用一个示例索引，先建索引并写入（Dev Tools 里 `_bulk` 末尾必须留一个换行）：

```json
PUT /products
{
  "settings": { "number_of_shards": 2, "number_of_replicas": 0 },
  "mappings": {
    "properties": {
      "title": { "type": "text" }, "description": { "type": "text" },
      "brand": { "type": "keyword" }, "category": { "type": "keyword" },
      "tags": { "type": "keyword" }, "price": { "type": "double" },
      "sales": { "type": "integer" }, "rating": { "type": "rank_feature" },
      "created_at": { "type": "date" }, "location": { "type": "geo_point" }
    }
  }
}
```

```json
POST /products/_bulk
{"index":{"_id":"1"}}
{"title":"Apple iPhone 15 Pro","description":"钛金属机身 A17 Pro 芯片","brand":"apple","category":"phone","tags":["phone","5g"],"price":8999,"sales":1200,"rating":4.8,"created_at":"2025-09-20","location":{"lat":31.23,"lon":121.47}}
{"index":{"_id":"2"}}
{"title":"Apple iPhone 14","description":"经典双摄 性价比之选","brand":"apple","category":"phone","tags":["phone","4g"],"price":5999,"sales":3000,"rating":4.5,"created_at":"2024-09-15","location":{"lat":39.90,"lon":116.40}}
{"index":{"_id":"3"}}
{"title":"Xiaomi 14 Pro","description":"徕卡影像 骁龙 8 Gen 3","brand":"xiaomi","category":"phone","tags":["phone","5g"],"price":4999,"sales":2000,"rating":4.6,"created_at":"2025-03-10","location":{"lat":22.54,"lon":114.06}}
{"index":{"_id":"4"}}
{"title":"Apple iPhone 15 Pro 官翻","description":"官方翻新 含一年保修","brand":"apple","category":"phone","tags":["phone","refurbished"],"price":6999,"sales":300,"rating":4.2,"created_at":"2026-06-01","location":{"lat":31.23,"lon":121.47}}
```

下面所有查询都能直接在这套数据上跑；文中的分数只用于说明结构，实际值随分片统计与版本变化。

---

## 1. DSL 全景：请求骨架、叶子查询与复合查询

### 1.1 一条搜索请求的骨架

**结论**：`_search` 的顶层键各司其职——`query` 决定「召回谁、打多少分」，`_source` 决定「返回什么」，`sort` / `from` / `size` 决定「怎么截断」，`aggs` 决定「顺带算什么」。把这五件事混在一个 `query` 里写，是 DSL 难维护的根源。

| 顶层键 | 作用 | 常见坑 |
| --- | --- | --- |
| `query` | 召回 + 打分（query context） | 业务过滤写成 `must`，白付算分成本 |
| `_source` | 返回原始文档的哪些字段 | 大字段全量返回，网络与序列化开销翻倍 |
| `sort` | 排序规则；不写默认 `_score` 降序 | 按字段排序后 `_score` 默认不再计算 |
| `from` / `size` | 分页窗口，`from + size ≤ 10000` | 深分页让每个分片都构造 `from + size` 的堆 |
| `aggs` | 聚合统计，可与 query 组合 | 在 `filter` 聚合里重复写查询条件 |
| `post_filter` | 聚合后再过滤 | 不影响聚合结果，且与 `query` 重复过滤 |
| `track_total_hits` | 精确统计命中总数 | 默认只保证到 10000，前端「共 N 条」会失真 |
| `search_after` + `pit` | 无状态深分页 | 官方建议提供全局唯一的排序键；不加会静默漏读/重复 |

一个最小的请求只需要 `query`；`_source` / `sort` / `from` / `size` / `aggs` 按需叠加即可。

### 1.2 叶子查询速查

**结论**：叶子查询分两类——**会分析输入的**（`match` 家族，面向 `text`）和**不分析输入的**（`term` 家族，面向 `keyword` / 数值 / 日期）。选错家族的后果不是「慢一点」，而是「查不到」。

| 查询 | 是否分析输入 | 作用对象 | 典型用途 | 代价 / 边界 |
| --- | --- | --- | --- | --- |
| `match` | 是（字段的 search analyzer） | `text` | 全文检索 | 默认 OR，短词会放大结果 |
| `match_phrase` | 是 + 位置 | `text` | 短语、专有名词 | 要读 positions，比 term 贵约一个量级 |
| `multi_match` | 是 | 多个 `text` 字段 | 标题 + 描述联合召回 | 三种模式语义差别很大，见 3.4 |
| `term` | 否 | `keyword` / 数值 / 日期 | 精确过滤、ID 过滤 | 对 `text` 传原始词几乎查不到 |
| `terms` | 否 | 同上，多值 | `IN` 语义的批量过滤 | 子句数受 `index.max_terms_count`（默认 65536）限制 |
| `range` | 否（日期支持 date math） | 数值 / 日期 / `keyword` | 价格、时间区间 | `keyword` 上是字典序，不是数值序 |
| `exists` | — | 任意 | 「有头像的用户」 | `null` 与空数组不算；空字符串视字段类型而定 |
| `prefix` | 否 | `keyword` / `text` 的 term | 前缀召回 | `text` 上匹配的是 **token 前缀**，不是原文前缀 |
| `wildcard` | 否 | `keyword` | 通配 | 前导 `*` 要扫词典，禁止放在用户热路径 |
| `regexp` | 否 | `keyword` | 正则 | 自动机构造受 `max_determinized_states`（默认 10000）约束 |
| `fuzzy` | 否 | `keyword` / `text` | 拼写容错 | 每个词做编辑距离扩展，`max_expansions` 默认 50 |
| `ids` | — | `_id` | 按主键批量取 | 走 `_id` 索引，适合「按榜单 ID 回表」 |
| `geo_distance` / `geo_bounding_box` | — | `geo_point` | 附近的人、矩形范围 | 距离计算比普通数值过滤贵 |
| `geo_shape` | — | `geo_shape` | 多边形相交 | 索引与查询都重，非必要不用 |

几个容易忽略的语义：

- `prefix` 作用在**词典里的 term** 上：`title` 被切成 `iphone`、`15`、`pro`，所以 `prefix: "iph"` 能命中，`prefix: "iPhone 15"` 不能——后者不是一个 term。
- `range` 在 `keyword` 上按字节字典序比较，`"10" < "9"` 成立；价格、库存必须用数值类型。
- `exists` 判断「有没有被索引的值」，不是「字段在 `_source` 里存不存在」。

### 1.3 复合查询速查

| 查询 | 语义 | 分数行为 | 典型场景 |
| --- | --- | --- | --- |
| `bool` | AND / OR / NOT 组合 | `must` 与 `should` 的分数**相加** | 绝大多数查询的骨架 |
| `boosting` | 正向召回 + 负向降权 | 命中 `negative` 时乘以 `negative_boost`（0~1） | 降权「翻新机」「广告」 |
| `dis_max` | 多个子查询取最优 | `max(子分) + tie_breaker × 其余子分之和` | 多字段「一个字段最相关就够了」 |
| `constant_score` | 过滤 + 固定分 | 所有命中文档同分（默认 1，可设 `boost`） | 纯过滤、把打分查询降级为过滤 |
| `function_score` | 用函数改写分数 | 由 `boost_mode` / `score_mode` 组合 | 销量、距离、时间衰减、随机 |
| `script_score` | 用 Painless 脚本算分 | 脚本返回值即分数 | 自定义线性组合、向量点积 |

`nested`、`has_child` / `has_parent` 也属于复合查询，但解决的是「关联文档」问题，本文不展开。

### 1.4 从 JSON 到 Lucene 查询树

**结论**：DSL 在协调节点只做解析，真正的编译发生在**每个分片**上：`QueryBuilder#toQuery` 拿到分片的 `SearchExecutionContext`（7.x 里叫 `QueryShardContext`），把字段名解析成字段类型、取到 similarity 与 `now`，产出一棵 Lucene `Query`；`Query` 再 `rewrite` 成更高效的形态，由 `createWeight` 生成 `Weight`，`Weight#scorer` 生成逐文档的 `Scorer`，把分数交给 collector。

```mermaid
flowchart LR
    A["查询 JSON"] --> B["QueryBuilder<br/>toQuery(context)"]
    B --> C["SearchExecutionContext<br/>字段类型 / similarity / now<br/>（7.x: QueryShardContext）"]
    C --> D["Lucene Query 树<br/>BooleanQuery / TermQuery / PhraseQuery"]
    D --> E["Query#rewrite<br/>提前展开、合并、降级"]
    E --> F["Weight#scorer<br/>逐段生成 Scorer"]
    F --> G["Collector<br/>Top-K 堆 / 聚合"]
```

这条链路解释三件事：**字段类型在查询期才生效**（同一个 `term` 打在 `text` 与 `keyword` 上行为不同）；**`rewrite` 会改变查询形态**（`match` 可能被改写成 `TermQuery`，`bool` 的纯过滤子句会被包成 `ConstantScoreQuery`）；**`_validate/query?explain` 看到的是 rewrite 之后的形态**，这是排查「到底查了什么」最直接的入口。

---

## 2. query context 与 filter context

### 2.1 算不算分

**结论**：同一个查询放在 `query context` 会算分、参与排序；放在 `filter context` 只回答「命中与否」，分数恒为 0，并且可以进查询缓存。区分二者的标准不是「查询类型」，而是「它被放在哪个位置」。

| 位置 | 上下文 | 是否算分 | 是否可缓存 | 典型写法 |
| --- | --- | --- | --- | --- |
| `query` 顶层 | query | 是 | 否 | 全文相关性 |
| `bool.must` | query | 是 | 否 | 必须相关 |
| `bool.should` | query | 是 | 否 | 加分项 |
| `bool.filter` | filter | 否 | 是 | 类目、价格、状态 |
| `bool.must_not` | filter | 否 | 是 | 排除下架、黑名单 |
| `constant_score.filter` | filter | 否 | 是 | 固定分召回 |
| `filter` 聚合内部 | filter | 否 | 是 | 分面统计 |

### 2.2 查询缓存只缓存 filter

**结论**：节点级 query cache 只缓存 **filter context** 下的查询，默认占堆的 10%（`indices.queries.cache.size`）；它按段缓存「哪些 doc 命中」，段合并或 refresh 产生新段后旧条目自然失效。

**机制**：缓存键是查询结构 + 段，命中后直接拿到 `DocIdSet`，跳过倒排表遍历。它缓存的是**命中集合**而不是分数——这也解释了为什么 query context 的查询不进这个缓存：分数依赖统计信息，缓存命中集合没有意义。

**边界/代价**：

- 只有「可缓存」的查询才进缓存：脚本查询、含 `now` 的日期数学查询、部分地理查询不缓存；一个 `bool` 里只要有一个子句不可缓存，整体通常也不缓存。
- refresh 越频繁，段变化越快，命中率越低；写多读少的索引收益有限。
- `size: 0` 的聚合请求还有一层 **request cache**（默认 1% 堆），缓存整个响应，和 query cache 不是一回事。
- 缓存的是 doc id 集合，内存与命中规模成正比；调太大只会挤压别处。

### 2.3 `bool.filter` 与 `bool.must` 的真实差异

**结论**：`filter` 不只「不算分」这么简单，它让 Lucene 走 **no-score** 路径：不读 norms、不算 tf/idf、不需要构造评分用的 `Scorer`，纯过滤子句还能合并成位图/迭代器直接求交。同一条件从 `must` 挪到 `filter`，通常既省 CPU 又让结果可缓存。

```json
GET /products/_search
{
  "query": {
    "bool": {
      "filter": [{ "term": { "brand": "apple" } }, { "range": { "price": { "gte": 5000 } } }],
      "must":   [{ "match": { "title": "iphone" } }]
    }
  }
}
```

执行形状是：先用两个 filter 把候选收敛到「苹果、5000 元以上」，再只对这批文档算 BM25。反过来把品牌和价格放进 `must`，结果一样，但每个候选都要算分，且没有缓存收益。

**边界/代价**：

- `filter` 里的查询**仍然会执行分析器**。`constant_score` 包一个 `match` 不会让它变成 `term`，只是不算分；该查不到的还是查不到。
- `must_not` 天然在 filter context，但只负责「排除」，不能单独构成召回；只有 `must_not` 的 bool 会匹配「所有不满足该条件的文档」。
- 过滤条件的选择性决定收益：命中 90% 文档的 filter 省不了多少事，反而多一次集合求交。

**实践/追问**：判断一个条件该放哪，问三个问题——它影响相关性吗？它来自业务约束吗？它会重复出现吗？三个答案依次是「否 / 是 / 是」，就放 `filter`。

### 2.4 `constant_score` 的用法

**结论**：`constant_score` 把「召回」与「打分」解耦——`filter` 负责召回，所有命中文档得到同一个 `boost` 分（默认 1）。它适合两种场景：纯过滤后还要按别的规则排序；或把某个子查询的分数「拉平」，避免它干扰主查询。

```json
GET /products/_search
{
  "query": {
    "constant_score": {
      "filter": { "terms": { "tags": ["phone", "5g"] } },
      "boost": 1.5
    }
  }
}
```

**边界/代价**：固定分是「绝对分」，一旦放进 `bool.should` 与 BM25 子句组合，1.5 与 8.7 不在一个量纲上，容易把相关性彻底压过去。需要组合时优先用 `function_score` 的 `weight` 或 `boost_mode` 显式控制。

---

## 3. term 与 match：分析器决定生死

### 3.1 term 不走分析器

**结论**：`term` 把输入原样拿去查词典，不分词、不小写化、不展开同义词。对 `text` 字段，索引里存的是**分析后的 token**，所以命中与否完全取决于「输入是否恰好等于某个 token」。

```json
POST /products/_analyze
{ "field": "title", "text": "Apple iPhone 15 Pro" }
```

返回的 token 是 `apple`、`iphone`、`15`、`pro`。于是 `{"term": {"title": "iPhone"}}` 命中 0 条——索引里是 `iphone`，大小写不同就是两个 term；改成 `"iphone"` 就能命中。

这正是 `term` 最危险的地方：**它不是永远查不到，而是时灵时不灵**。用户输入全小写单词时碰巧命中，输入 `iPhone 15` 或首字母大写时又查不到，表现为「偶发搜不到」，极难排查。

| 需求 | 写法 |
| --- | --- |
| 全文检索 | `match` |
| 精确值过滤（品牌、状态、枚举） | 字段映射为 `keyword`，用 `term` / `terms` |
| 既要全文又要精确聚合 | `text` + `fields.keyword` 多字段 |

### 3.2 match 会分析，而且默认 OR

**结论**：`match` 先用字段的 search analyzer 分析输入，再把每个 token 变成一个 `TermQuery`，用 `bool.should` 串起来（ES 的 `MatchQueryBuilder` 最终交给 `org.elasticsearch.index.search.MatchQuery` 构造 Lucene 查询）——所以默认是 **OR**：`"iphone pro"` 会召回「只含 iphone」或「只含 pro」的文档。

```json
GET /products/_search
{
  "query": {
    "match": { "title": { "query": "iphone pro", "operator": "and" } }
  }
}
```

`operator: and` 等价于把每个 token 提升为 `must`；更细的控制用 `minimum_should_match`：

```json
GET /products/_search
{
  "query": {
    "match": {
      "title": { "query": "apple iphone 15 pro", "minimum_should_match": "75%" }
    }
  }
}
```

| 写法 | 含义 |
| --- | --- |
| `3` | 至少命中 3 个 token |
| `75%` | 至少命中 75%（向下取整） |
| `-1` | 允许缺 1 个（总数减 1） |
| `-25%` | 允许缺 25% |
| `"2<-25% 9<-3"` | 条件式：≤2 个全要；3~9 个时允许缺 25%；>9 个时允许缺 3 个 |

**边界/代价**：百分比按**分析后的 token 数**算，不是按用户看到的字数。中文分词后 token 数可能翻倍，`75%` 的实际严格程度与英文不同；停用词被去掉后分母也会变。

### 3.3 match_phrase 与 position / slop

**结论**：`match_phrase` 要求 token 按顺序、连续出现；`slop` 放宽「允许挪动几步」。它依赖倒排里的 **positions**（默认 `index_options: positions`），这也是它比 `term` 贵的原因：要读出每个词的位置列表再做交集。

```json
GET /products/_search
{
  "query": {
    "match_phrase": { "title": { "query": "iphone pro", "slop": 1 } }
  }
}
```

`slop` 的语义是「把文档里的词移动到查询顺序，需要移动多少次」。文档 `apple iphone 15 pro` 中 `iphone` 与 `pro` 隔了一个 `15`，查询 `iphone pro` 需要挪 1 步，`slop: 1` 命中；`slop: 0` 要求严格相邻。

**边界/代价**：

- 短语查询要读 positions；Lucene 旧基准里 term 查询通常比 phrase 快约一个数量级、比高 slop 的 proximity 快约两个数量级（量级参考）。
- `slop` 调大不是免费午餐：候选位置组合爆炸，尤其在高频重复词（日志、DNA 序列）上会显著变慢。
- 字段映射成 `index_options: docs`（不存 positions）时，短语查询直接报错。
- 中文短语还受分词粒度影响：「钛金属」能否命中取决于它是否被切成同一个 token。

### 3.4 multi_match 的三种模式与 tie_breaker

**结论**：`multi_match` 不是「多个字段的 match 简单相加」，它有三种截然不同的打分哲学；选错模式，字段长度和字段数量会系统性扭曲排序。

| 模式 | 行为 | 分数 | 适合 |
| --- | --- | --- | --- |
| `best_fields`（默认） | 每个字段各跑一个 `match`，取最高分 | `max(字段分) + tie_breaker × 其余字段分` | 「命中标题就够」，标题/正文二选一 |
| `most_fields` | 每个字段的 `match` 分数相加 | `sum(字段分)` | 同一实体的多个同义字段（`title` + `aliases`） |
| `cross_fields` | 把所有字段当成一个大字段，按 term 跨字段匹配 | 每个 term 在「最匹配它的字段」上计分后相加 | 结构化字段（`first_name` + `last_name`），要求同一分析器 |
| `phrase` / `phrase_prefix` | 同 `best_fields`，但子查询是短语 | 同 `best_fields` | 标题短语优先 |

```json
GET /products/_search
{
  "query": {
    "multi_match": {
      "query": "iphone pro",
      "fields": ["title^3", "description^1"],
      "type": "best_fields",
      "tie_breaker": 0.3,
      "minimum_should_match": "50%"
    }
  }
}
```

`tie_breaker` 取值 0~1、默认 0：为 0 时完全「胜者通吃」，另一个字段命中再多也不加分；设成 0.3 表示「次优字段的分数按 30% 计入」。它解决的正是「标题命中一次」与「标题 + 描述都命中」分数相同的问题。

**边界/代价**：

- `most_fields` 会把长字段的 tf 累加进来，`description` 越长越占便宜；配合 `operator: and` 时每个字段都必须包含全部词，召回骤降。
- `cross_fields` 要求所有字段使用相同分析器，否则同一个词在不同字段被切成不同 token，跨字段的 term 统计失去意义。
- 字段 boost（`title^3`）是**静态乘子**，只改变字段间权重，不改变字段内部排序（见 4.4）。

---

## 4. bool 语义与评分合并

### 4.1 四种 occur

**结论**：`bool` 只有四种位置。记住一句话：**`must` / `should` 负责「算分」，`filter` / `must_not` 负责「筛人」**。

| 子句 | 逻辑 | 是否必须命中 | 是否算分 | 是否可缓存 |
| --- | --- | --- | --- | --- |
| `must` | AND | 是 | 是 | 否 |
| `filter` | AND | 是 | 否（0 分） | 是 |
| `should` | OR（默认可选） | 视 `minimum_should_match` | 是 | 否 |
| `must_not` | NOT | 必须不命中 | 否（0 分） | 是 |

```mermaid
flowchart TD
    Q["bool"] --> M["must: match title<br/>算分，参与排序"]
    Q --> F["filter: term brand / range price<br/>只筛人，0 分，可缓存"]
    Q --> S["should: match tags<br/>可选，命中就加分"]
    Q --> N["must_not: term status=deleted<br/>只排除，0 分"]
    M --> R["最终 _score = must 分 + should 分"]
    S --> R
    F --> R
    N --> R
```

### 4.2 should 的默认规则（必须记准）

**结论**：官方文档的原话是——**如果 `bool` 至少有一个 `should`，且没有 `must` 也没有 `filter`，`minimum_should_match` 默认为 1；否则默认为 0。**

| 形态 | 默认 `minimum_should_match` | 结果 |
| --- | --- | --- |
| 只有 `should` | 1 | 至少命中一个，等价于 OR |
| 有 `must` 或 `filter`，也有 `should` | 0 | `should` 不参与「是否命中」，但**命中就加分** |
| 有 `must`，`should` 显式设 2 | 2 | 除 must 外，还必须至少命中 2 个 should |

```json
GET /products/_search
{
  "query": {
    "bool": {
      "must":   [{ "match": { "title": "iphone" } }],
      "should": [{ "term": { "brand": "apple" } },
                 { "term": { "tags": "5g" } }],
      "minimum_should_match": 1
    }
  }
}
```

这里 `minimum_should_match: 1` 把 should 从「加分项」提升为「必须项」——不写的话，只命中 `title` 的文档也会返回，只是分数低。

**机制**：Lucene 的 `BooleanQuery` 里 `minimumNumberShouldMatch` 默认为 0；ES 的 bool builder 在「没有任何 must/filter」时把它设为 1。`BooleanWeight` 构造 scorer 时，如果 should 子句数恰好等于 `minShouldMatch`，会直接把 should 提升为 must（没有可选余地），这也是「只写 should 时性能并不差」的原因。

**边界/代价**：`minimum_should_match` 只对 `should` 计数，与 `must` 无关；嵌套 bool 里每一层的 `minimum_should_match` 各自独立，不会继承。

### 4.3 嵌套 bool 的评分合并

**结论**：bool 的分数是**所有参与打分的子句分数之和**，嵌套 bool 先算出自己的和，再作为父级的一个子分参与相加；`filter` / `must_not` 贡献 0。整体是「more matches is better」，不是「取最大值」——想要取最大值用 `dis_max`。

```json
GET /products/_search
{
  "query": {
    "bool": {
      "should": [
        { "bool": { "must":   [{ "match": { "title": "iphone" } }],
                    "should": [{ "term": { "brand": "apple" } }] } },
        { "match": { "description": "钛金属" } }
      ]
    }
  }
}
```

内层 bool 的分数 = `title` 分 + `brand` 分；外层再把内层分与 `description` 分相加。`_explain` 会显示一层套一层的 `"sum of:"`（见 5.3）。

**边界/代价**：子句越多，分数越容易「堆高」——命中 5 个 should 的长文档，可能压过精准命中标题的短文档。这正是 `dis_max`、`tie_breaker`、`function_score` 存在的理由。

### 4.4 boost 是静态乘子

**结论**：`boost` 只是把某个子句（或字段）的分数乘以一个常数，不改变子句内部排序，也不做全局归一化。它解决「相对权重」，不解决「绝对分数」。

```json
GET /products/_search
{
  "query": {
    "bool": {
      "should": [
        { "match": { "title":       { "query": "iphone", "boost": 3 } } },
        { "match": { "description": { "query": "iphone", "boost": 1 } } }
      ]
    }
  }
}
```

`boost: 3` 等价于「标题分 ×3」，但不会让标题里排第 2 的文档超过标题里排第 1 的文档——同一子句内部，boost 是公因子。

**边界/代价**：

- 字段级 index-time boost 早已移除（5.0 起废弃），今天的 `boost` 全部在查询期生效，改 boost 不需要重建索引。
- boost 是乘法，链式嵌套会连乘：`bool(boost:2)` 里套 `match(boost:3)`，最终 ×6。排查分数异常先看这条链路。
- boost 不改变「是否命中」，但配合 `min_score` 会把排序问题变成召回问题，见 9.3。

---

## 5. BM25：公式、解释与分片统计

### 5.1 公式拆解

**结论**：Lucene 的 BM25 把每个 term 的贡献拆成三块——**IDF（词有多稀有）× TF（出现多少次，饱和）× 长度归一（文档有多长）**，再乘 boost。默认 `k1 = 1.2`、`b = 0.75`。

```mermaid
flowchart LR
    A["term t 在文档 d 中"] --> B["IDF<br/>ln(1 + (N-n+0.5)/(n+0.5))"]
    A --> C["TF 饱和<br/>f / (f + k1·(1-b+b·dl/avgdl))"]
    D["长度归一<br/>dl / avgdl"]
    B --> E["score = boost × idf × tf"]
    D --> C
    C --> E
    E --> F["短语查询：各 term 的 idf 相加"]
```

对照 Lucene `BM25Similarity` 源码（`org.apache.lucene.search.similarities`）：

```java
// idf：恒为正，且随 df 增大平滑下降
protected float idf(long docFreq, long docCount) {
  return (float) Math.log(1 + (docCount - docFreq + 0.5D) / (docFreq + 0.5D));
}
// weight = boost * idf；tf = freq / (freq + k1*(1-b+b*dl/avgdl))
// 源码把 freq/(freq+norm) 改写成 1 - 1/(1+freq/norm)，保证 float 单调性并省一次除法
return weight - weight / (1f + freq * normInverse);
```

Lucene 实际形式（省略分子常数 `(k1 + 1)`）：

```text
score(t, d) = boost × idf(t) × tf(t, d)
idf(t)     = ln(1 + (N - n + 0.5) / (n + 0.5))
tf(t, d)   = f / (f + k1 × (1 - b + b × dl / avgdl))
```

其中 `N` 是**含该字段的文档数**（不是索引总文档数），`n` 是含该 term 的文档数，`f` 是 term 在该文档该字段的出现次数，`dl` 是字段长度，`avgdl` 是该字段平均长度。

两个实现细节值得知道：

- **教科书（论文）形式在分子上还有 `(k1 + 1)`**：`score = boost × idf × tf × (k1 + 1)`，也就是 summary 中写的形式。Lucene 省略了它——它对同一字段、同一查询是常数，只缩放绝对值，不改变排序。所以 `_explain` 里的分数通常比论文公式小，这不影响比较。
- **`dl` 是近似值**。Lucene 把字段长度编码进 1 字节的 norms（`SmallFloat`），超过一定长度后只能给出近似 `dl`；`_explain` 会标注 `"dl, length of field (approximate)"`。这是用精度换内存：每文档每字段只花 1 字节。

### 5.2 词频饱和与长度归一：为什么这样更合理

**结论**：TF-IDF 的 tf 是线性的（出现 100 次就是 10 次的 10 倍），容易被关键词堆砌利用；BM25 的 tf 是**饱和函数**，出现次数越多边际收益越小；再用 `b` 做长度归一，惩罚「靠堆长度刷词频」的文档。

固定 `dl = avgdl`、`k1 = 1.2` 时 tf 随词频的变化：

| 词频 f | tf | 相对 f=1 的增幅 |
| --- | --- | --- |
| 1 | 0.455 | — |
| 2 | 0.625 | +37% |
| 3 | 0.714 | +57% |
| 5 | 0.806 | +77% |
| 10 | 0.893 | +96% |
| 20 | 0.943 | +107% |
| 50 | 0.977 | +115% |
| 100 | 0.988 | +117% |

从 1 次到 5 次，tf 提升 77%；从 20 次到 100 次（5 倍词频），只再提升约 4.7%。这就是「饱和」：**关键词重复 100 遍，不会比重复 20 遍强多少**。

再看长度归一（`f = 3`、`b = 0.75`）：

| dl / avgdl | tf | 相对平均长度文档 |
| --- | --- | --- |
| 0.5（短文档） | 0.800 | +12% |
| 1.0（平均） | 0.714 | 基准 |
| 2.0（两倍长） | 0.588 | −18% |
| 5.0（五倍长） | 0.385 | −46% |

同样出现 3 次，五倍长的文档分数只有平均长度文档的 54%。`b = 0` 关闭长度归一，`b = 1` 完全按长度归一；`b = 0.75` 是「大部分归一，但保留一点长度信息」。

IDF 的行为（`N = 10000`）：

| 含该词的文档数 n | idf |
| --- | --- |
| 1 | 8.805 |
| 10 | 6.859 |
| 100 | 4.600 |
| 1000 | 2.302 |
| 5000 | 0.693 |
| 9000 | 0.105 |

因为 log 里有 `+1`，idf **恒为正**：即使一个词出现在 90% 的文档里，也只是「贡献很小」，不会变成负数拉低总分。这是 Lucene BM25 与朴素 `log(N/n)` 的重要区别。

| 维度 | 经典 TF-IDF | BM25 |
| --- | --- | --- |
| 词频 | 线性或 log 平滑 | 饱和，`k1` 控制饱和速度 |
| 文档长度 | 通常不处理或简单除法 | `b` 控制归一强度，配合 `avgdl` |
| IDF | `log(N/n)`，可能为负/无上界 | `ln(1 + ...)`，恒正、平滑 |
| 可调参数 | 少 | `k1`、`b`、`discount_overlaps` |
| 默认地位 | Lucene 6 之前 | ES 5.0 起默认 |

**追问：为什么 `k1` 默认 1.2？**
期望答案：`k1` 控制饱和速度，越小饱和越快。1.2 是 TREC 评测上「短文本 + 普通查询」的常用经验值；调到 2.0 会让高频词更有优势，调到 0.5 更接近布尔。它不是理论最优，改之前必须先有评估集。

### 5.3 读 `_explain`

**结论**：`_explain` 返回一棵 Lucene `Explanation` 树，每个节点有 `value`、`description`、`details`；读法是「从叶子往根看」——先确认 idf、tf、dl/avgdl 是否符合预期，再看 boost 与 sum。

```json
GET /products/_explain/1
{ "query": { "match": { "title": "iphone pro" } } }
```

返回结构（数值为示意，字段名与嵌套关系是真实的）：

```json
{
  "_index": "products", "_id": "1", "matched": true,
  "explanation": {
    "value": 1.69,
    "description": "sum of:",
    "details": [
      {
        "value": 0.80,
        "description": "weight(title:iphone in 0) [BM25Similarity], result of:",
        "details": [
          { "value": 0.80, "description": "score(freq=1.0), computed as boost * idf * tf from:" },
          { "value": 1.609, "description": "idf, computed as log(1 + (N - n + 0.5) / (n + 0.5)) from:" },
          { "value": 0.495, "description": "tf, computed as freq / (freq + k1 * (1 - b + b * dl / avgdl)) from:" },
          { "value": 7.5, "description": "avgdl; dl=6.0, k1=1.2, b=0.75" }
        ]
      },
      { "value": 0.89, "description": "weight(title:pro in 0) [BM25Similarity], result of:", "details": ["..."] }
    ]
  }
}
```

读的顺序：

1. **根节点是 `sum of:`** → 该文档命中了两个 term，分数相加。
2. **每个 term 是 `boost * idf * tf`** → 先看 `idf`：`iphone` 的 1.6 说明它不算稀有；某个查询词的 idf 接近 0，它基本不贡献分数。
3. **再看 `tf` 与 `dl/avgdl`** → `dl=6`、`avgdl=7.5`，文档偏短，长度归一给了轻微加成；`tf` 0.495 说明词频只有 1 次、远未饱和。
4. **最后看 `boost`** → explanation 里只有 boost ≠ 1 时才单列；总分异常高时先查是不是某层 boost 连乘。

**边界/代价**：`_explain` 只解释「单个文档为什么得这个分」，不解释「为什么它排在别人后面」。比较两个文档要用 `"explain": true` 的搜索结果，或把两次 `_explain` 的 idf/tf 并排看。explanation 里的浮点数按 float 精度展示，末尾几位不要当真。

### 5.4 分片局部统计与 `dfs_query_then_fetch`

**结论**：BM25 的 `N`、`n`、`avgdl` 都来自**分片本地的统计**（分片内所有段的 `CollectionStatistics` 汇总）。同一份文档在不同分片上可能得到不同的 idf，因此 `_score` 在分片之间不是严格可比的。

**机制**：默认 `search_type=query_then_fetch`，协调节点把查询发给每个分片，各分片用自己的统计算分、返回 top-K，协调节点只做归并排序——它不会再重算分数。于是「词主要集中在一个分片」时，该分片 idf 偏低、另一个偏高，跨分片排序被统计偏差扭曲。

```json
GET /products/_search?search_type=dfs_query_then_fetch
{ "query": { "match": { "title": "iphone" } } }
```

`dfs` = distributed frequency search：先做一轮「只取 term 统计」的请求，汇总出全局 `N`、`n`、`avgdl`，再带着全局统计执行真正的查询。

**代价**：多一次网络往返，协调节点要等所有分片返回统计；高并发下这轮额外请求本身就是成本。

| 场景 | 建议 |
| --- | --- |
| 小索引、分片少、排序敏感 | 开 `dfs_query_then_fetch` |
| 大索引、分片多、吞吐优先 | 用默认 `query_then_fetch`，接受近似 |
| 需要严格可比的排序 | 单分片、按业务键 routing，或改用 `search_after` + 稳定排序字段 |

### 5.5 替换 similarity

**结论**：BM25 是字段级可替换的。索引设置里可以改默认 similarity，mapping 里可以给单个字段指定；常用替代是 `boolean`（不算 tf/idf）与 `scripted`（自定义公式），此外还有 LMDirichlet、LMJelinekMercer、DFR、DFI、IB 等。

改默认相似度要在 `_settings` 里设 `index.similarity.default`；由于是静态设置，需要 close/open，不需要重建索引，但分数会整体变化。字段级指定则在 mapping 里写 `"similarity": "my_bm25"`（需先在 settings 里定义）。

| 类型 | 行为 | 适用 |
| --- | --- | --- |
| `BM25` | 默认，tf 饱和 + 长度归一 | 绝大多数全文场景 |
| `boolean` | 忽略 tf/idf，按命中与否给分 | 严格布尔语义、字段值只有「有/无」 |
| `scripted` | Painless 自定义，可用 `weight_script` | 研究型调参、特殊业务公式 |
| `LMDirichlet` | 语言模型，`mu` 默认 2000 | 长文档、查询词概率建模 |
| `LMJelinekMercer` | 语言模型，`lambda` 默认 0.1 | 长查询（`lambda` 可到 0.7） |
| `DFR` / `DFI` / `IB` | 信息论系模型 | 特定语料上的实验 |

`scripted` 相似度有三条硬约束（官方文档明确写出，违反会导致 top hits 错误或内部异常）：返回分数必须为正；其他条件不变时 `doc.freq` 增大分数不能下降；`doc.length` 增大分数不能上升。

**边界/代价**：自定义 similarity 是专家特性，内置的通常够用。更常见的错误是「排序不好就调 k1/b」——如果分词错了、字段 boost 没设、同义词没配，调参只是在错误的输入上做拟合。

---

## 6. 打分控制：boost、boosting、function_score 与 rescore

### 6.1 boost：最轻的排序干预

**结论**：`boost` 是乘在查询分数上的常数，适合表达「这个字段/条件更重要」。便宜、可解释、不需要脚本，是排序干预的第一选择。

**边界/代价**：boost 只改变相对权重，不改变「谁被召回」；boost 之间是乘法、没有归一化，所以「标题 ^3、品牌 ^2」并不意味着标题一定压过品牌——还要看两边原始分的量级。调 boost 要有评估集，否则只是把一批 query 的排序换了个方向。

### 6.2 boosting：正向召回 + 负向降权

**结论**：`boosting` 用 `positive` 召回，用 `negative` 标记要降权的文档，命中 negative 的文档分数乘以 `negative_boost`（0~1）。它比 `must_not` 直接排除温和，比 function_score 简单。

```json
GET /products/_search
{
  "query": {
    "boosting": {
      "positive": { "match": { "title": "iphone" } },
      "negative": { "term": { "tags": "refurbished" } },
      "negative_boost": 0.2
    }
  }
}
```

**边界/代价**：`negative_boost` 只能降权不能提权；negative 子句不参与召回，只影响分数；多个负向条件要合并成一个 bool 放进 `negative`。它不会把翻新机排到「完全不相关」之后，只是把分数压到 20%。

### 6.3 function_score：把业务信号折进分数

**结论**：`function_score` 是「查询相关性 + 业务函数」的组合器：`query` 给基础分，`functions` 各自算函数分，先按 `score_mode` 合并函数分，再按 `boost_mode` 与基础分合并（Lucene 侧对应 `FunctionScoreQuery` 的 `ScoreMode` / `BoostMode`）。默认两边都是 `multiply`。

```json
GET /products/_search
{
  "query": {
    "function_score": {
      "query": { "match": { "title": "iphone" } },
      "functions": [
        { "filter": { "term": { "brand": "apple" } }, "weight": 2 },
        { "field_value_factor": {
            "field": "sales", "factor": 1.2, "modifier": "log1p", "missing": 1 } },
        { "gauss": { "created_at": {
            "origin": "now", "scale": "30d", "offset": "7d", "decay": 0.5 } } }
      ],
      "score_mode": "sum", "boost_mode": "multiply", "max_boost": 5
    }
  }
}
```

| 参数 | 默认 | 作用 |
| --- | --- | --- |
| `boost_mode` | `multiply` | 基础分与函数分怎么合：`multiply` / `replace` / `sum` / `avg` / `max` / `min` |
| `score_mode` | `multiply` | 多个函数分怎么合：`multiply` / `sum` / `avg` / `first` / `max` / `min` |
| `max_boost` | `FLT_MAX` | 函数分的上限（不限制基础分） |
| `min_score` | 无 | 低于阈值的文档直接丢弃，**会强制给所有文档算分** |

| 函数 | 关键参数 | 说明 / 坑 |
| --- | --- | --- |
| `weight` | `weight` | 常数分；只写 `weight` 时等价于一个返回该值的函数 |
| `field_value_factor` | `field` / `factor` / `modifier` / `missing` | 字段必须是数值且有 doc values；多值字段只取**第一个**；`log` / `sqrt` / `reciprocal` 对 0 或负数会报错；分数必须非负 |
| `gauss` / `exp` / `linear` | `origin` / `scale` / `offset` / `decay` | `offset` 默认 0，`decay` 默认 0.5（在 `scale` 处降到 0.5）；数值字段缺失时函数返回 1 |
| `random_score` | `seed` / `field` | 不传 `field` 时用内部 doc id，**不可复现**（段合并会重编号）；传 `seed` + `field` 才稳定，`_seq_no` 是常用选择 |
| `script_score` | `script` | 逐文档执行 Painless，最灵活也最贵，见 6.5 |

衰减函数是「让新内容占优」的常用手段：`origin: now`、`scale: 30d` 表示 30 天前的文档分数衰减到 0.5，`offset: 7d` 表示 7 天内不衰减。日期字段的 `origin` 默认就是 `now`，但 `scale` 必须显式给。

**边界/代价**：

- `field_value_factor` 直接乘原始值会让「销量 100 万」压过一切，务必用 `log1p` / `sqrt` 压缩，或用 `max_boost` 封顶。
- 多个函数默认 `score_mode: multiply`，很容易出现「一个函数为 0，全盘为 0」；不确定时显式写 `sum` 或 `avg`。
- `min_score` 会破坏 WAND 之类的「跳过不可能进 top-K 的文档」优化，让查询退化为全量打分，线上慎用。
- 所有分数最终是 32 位 float，`script_score` 的高精度结果会被舍入；负分直接报错。

### 6.4 rescore：两阶段重排

**结论**：rescore 先用便宜的一阶查询召回 top-N，再只用**更贵的**二阶查询给这 N 条重新打分（ES 侧由 `RescorePhase` 在每个分片上执行）：一阶在每个分片取 top `window_size`，二阶只对这批文档重排，最后协调节点归并。它把短语、脚本这类高成本算法限制在小窗口内，是相关性调优的性价比之王。

```json
GET /products/_search
{
  "query": { "match": { "title": { "query": "iphone pro", "minimum_should_match": "50%" } } },
  "rescore": {
    "window_size": 50,
    "query": {
      "rescore_query": { "match_phrase": { "title": { "query": "iphone pro", "slop": 2 } } },
      "query_weight": 0.7,
      "rescore_query_weight": 1.2,
      "score_mode": "total"
    }
  }
}
```

| 参数 | 默认 | 说明 |
| --- | --- | --- |
| `window_size` | 10 | 每个分片参与重排的 top 文档数；上限受 `index.max_rescore_window` 约束（默认 10000） |
| `query_weight` | 1 | 原始分的权重 |
| `rescore_query_weight` | 1 | 重排分的权重 |
| `score_mode` | `total` | `total` 相加 / `multiply` / `avg` / `max` / `min` |

**边界/代价**：

- **只在分片内重排**：每个分片各自对 top window 重排，协调节点再归并。一阶查询在某分片前 50 名里没有好文档，rescore 也救不回来——一阶召回是天花板。
- **window 要覆盖分页**：`window_size` 应 ≥ `from + size`，翻页过程中保持不变，否则每页候选集不同，会出现「翻页结果漂移」。
- **不能与显式排序共存**：一旦指定 `_score` 以外的排序，rescore 报错；按业务字段排序时别指望 rescore 改顺序。
- 多级 rescore 可以串行，但每级都要付窗口成本，2 级以后收益通常很小。

### 6.5 script_score 的成本与 Painless 沙箱

**结论**：`script_score` 用 Painless 逐文档算分，灵活度最高，但**逐文档**执行的成本随候选集线性增长，且无法享受 BM25 的跳读优化。能用内置函数表达的，不要写脚本。

```json
GET /products/_search
{
  "query": {
    "script_score": {
      "query": { "match": { "title": "iphone" } },
      "script": {
        "source": "Math.log1p((double) doc['sales'].value) + params.boost",
        "params": { "boost": 0.5 }
      }
    }
  }
}
```

**机制**：Painless 是沙箱脚本语言：没有网络、文件、线程，只能调用白名单方法；`doc['field']` 走列式 doc values，`params` 是外部参数。脚本按源码哈希编译并缓存，默认 `script.max_compilations_rate` 是 150 次 / 5 分钟，动态拼接脚本一旦超阈值会被拒绝执行。脚本返回的分数必须**非负**，负分直接报错。

| 成本项 | 说明 |
| --- | --- |
| 逐文档执行 | 候选 10 万就是 10 万次脚本调用，无法像 BM25 那样提前剪枝 |
| doc values 访问 | 每字段一次列式读取，字段多时内存带宽成为瓶颈 |
| 编译与缓存 | 动态脚本容易触发编译限流；用 `params` 复用编译结果 |
| 可解释性 | `_explain` 只显示脚本结果，不显示中间量 |

**实践**：脚本存成 stored script（`PUT _scripts/my_score`），查询里用 `"id"` 引用；参数全放 `params`；先用 `filter` 把候选压到几千条，再上脚本。

---

## 7. 排序：sort 与 `_score` 的取舍

### 7.1 默认按分数，显式排序就丢分

**结论**：不写 `sort` 时按 `_score` 降序；一旦写了字段排序，ES 默认**不再计算分数**（`_score` 与 `max_score` 为 `null`）。这是「按销量排序后相关性完全消失」的根本原因。

```json
GET /products/_search
{
  "track_scores": true,
  "query": { "match": { "title": "iphone" } },
  "sort": [{ "sales": { "order": "desc" } }, "_score"]
}
```

**边界/代价**：

- `track_scores: true` 只是「顺便算分」，排序仍以 `sales` 为主；`_score` 放第二排序键，只在销量相同时起作用。
- 按字段排序走 doc values、不读倒排，通常比按分数排序省 CPU；但 `text` 字段默认没有 doc values，排序直接报错，需要 `keyword` 子字段或显式开 `fielddata`（堆内存代价高）。
- `sort` 里用 `_script` 是逐文档脚本排序，比 `script_score` 更贵，深分页时尤其危险。

### 7.2 多字段排序与选项

```json
GET /products/_search
{
  "query": { "match": { "title": "iphone" } },
  "sort": [
    { "sales": { "order": "desc", "missing": "_last" } },
    { "price": { "order": "asc", "mode": "min",
                 "numeric_type": "double", "unmapped_type": "double" } }
  ]
}
```

| 选项 | 默认 | 作用 |
| --- | --- | --- |
| `order` | `asc`（`_score` 为 `desc`） | 升/降序 |
| `missing` | `_last` | 缺值放最后 / `_first` / 自定义值 |
| `mode` | `asc` 取 `min`，`desc` 取 `max` | 数组字段取哪个值：`min` / `max` / `avg` / `sum` / `median` |
| `numeric_type` | 自动 | 跨索引字段类型不一致时强制按 `double` / `long` / `date_nanos` 比较 |
| `unmapped_type` | 无 | 某索引没有该字段时按此类型忽略，否则**默认报错** |

**边界/代价**：

- 多字段排序的字段顺序就是优先级；前面的字段区分度低时，后面的字段几乎决定不了结果，必要时加 `_id` / `_shard_doc` 做稳定 tie-breaker。
- 数组字段的 `mode` 会掩盖分布：`min` 让「有一个低价 SKU」的商品排前面，未必符合业务直觉。
- 排序字段的 doc values 常驻内存/磁盘，高基数字符串排序会显著增加段体积。

### 7.3 按业务字段排序的陷阱

**结论**：业务排序（销量、价格、上新时间）与相关性排序是两套目标。直接把 `sort` 换成业务字段，等于宣布「相关性不重要」；更常见的做法是把业务信号**折进分数**，而不是替换排序。

| 做法 | 效果 | 代价 |
| --- | --- | --- |
| `sort: sales desc` | 纯业务排序，相关性完全丢失 | 搜「钛金属」也按销量出无关商品 |
| `sort: [sales, _score]` + `track_scores` | 销量优先，同销量看相关性 | 相关性只影响并列项 |
| `function_score` 折进分数 | 相关性与销量兼顾 | 需要调权重，分数不再可解释为「相关度」 |
| `rescore` + 业务函数 | 相关性召回，业务重排 top-N | 只影响 top window |

把业务信号折进分数时，用 `field_value_factor` + `log1p` 压缩量级、`boost_mode: sum`，让销量只作为「加分项」，不至于把不相关的高销量商品顶上来。

---

## 8. 相关性工程：从「搜得到」到「排得对」

### 8.1 为什么「搜得到但排不对」

**结论**：召回与排序是两条独立链路。召回由分析器、字段映射、查询类型决定；排序由 BM25 统计、字段权重、业务函数决定。排不对时，先定位是「该出现的没出现」还是「出现了但顺序不对」，修复手段完全不同。

| 症状 | 常见根因 | 先查什么 |
| --- | --- | --- |
| 搜不到 | `term` 打了 `text`、分析器不一致、字段没索引 | `_analyze` + `_validate?explain` |
| 搜到太多无关 | `match` 默认 OR、`minimum_should_match` 太低 | 查询的 rewrite 结果 |
| 精确词排不到前面 | 没配短语/字段 boost、长文档被长度归一压低 | `_explain` 看 tf/idf/dl |
| 新品排不上来 | 纯 BM25 没有时间信号 | 加 decay function 或 rank_feature |
| 同义词搜不到 | 索引/搜索分析器没配同义词 | `_analyze` 对比两侧 |
| 翻页结果抖动 | 排序键不唯一、分片统计不一致 | 加 tie-breaker、考虑 dfs |

### 8.2 字段 boost 与 multi_match

字段 boost 是最便宜的相关性杠杆：标题命中通常比正文重要，品牌命中比描述重要。写成 `fields: ["title^3", "brand^2", "description^1"]` 即可，配合 `best_fields` + `tie_breaker` 使用。

**边界**：boost 是乘子，字段间原始分的量级差异可能比 boost 更大；先用 `_explain` 看各字段 idf/tf 的量级，再决定 boost，而不是凭感觉写 `^10`。

### 8.3 同义词与短语

同义词解决「召回」，短语解决「精度」，两者经常一起用：索引期或搜索期同义词（`synonym_graph`）把「iphone」与「苹果手机」映射到同一组 token，扩大召回；搜索期同义词更灵活，但会带来位置重叠（overlap token），BM25 的 `discount_overlaps`（默认 true）会把这些 token 排除在长度归一之外。同义词展开后 `match_phrase` 可能因位置重叠误判，必要时用 `synonym_graph` + `match_phrase` 并用 `_analyze` 验证位置。

### 8.4 rank_feature：把数值特征变成打分信号

**结论**：`rank_feature` 查询直接对 `rank_feature` / `rank_features` 字段的数值打分，支持 `saturation`、`log`、`linear` 三种缩放，并能跳过「不可能进 top-K」的文档。它比 `function_score` 更轻，适合把评分、热度、转化率这类单值特征折进相关性。

```json
GET /products/_search
{
  "query": { "bool": {
    "must":   [{ "match": { "title": "iphone" } }],
    "should": [{ "rank_feature": { "field": "rating", "saturation": 2, "boost": 2 } }]
  } }
}
```

**边界/代价**：字段必须是 `rank_feature`（单值正数）或 `rank_features`（多值），普通数值字段不能直接用；特征值域差异大时必须用 `saturation` / `log` 压缩，否则一个 4.8 的评分会压过所有文本相关性；它只适合静态、单值、可预先计算的特征。

### 8.5 LTR 与 query rules 的位置

Learning to Rank 和 query rules 属于「产品级相关性」：前者用训练好的模型对 top-N 重排，后者按查询词命中规则直接改写结果（置顶、屏蔽、改排序）。它们建立在本篇的召回与打分之上，但涉及特征工程、模型部署与评估体系，放到 [搜索应用工程](search-application-engineering.md) 展开。

### 8.6 评估：没有评估集就没有调参

**结论**：相关性调优的本质是「在固定评估集上比较两个排序」，而不是「凭感觉改 boost」。最小闭环：构造查询集 + 人工标注（每个 query 的相关文档分级）→ 计算 NDCG@10 / MRR → 每次只改一个变量 → 回归对比。

| 指标 | 看什么 | 适用 |
| --- | --- | --- |
| NDCG@k | 前 k 条的排序质量，支持分级相关性 | 综合评估 |
| MRR | 第一个相关结果的位置 | 导航类、唯一答案 |
| Recall@k | 前 k 条召回多少相关文档 | 召回评估 |
| 线上 CTR / 转化 | 真实用户行为 | 最终验收，但受展示位置影响 |

**边界**：离线指标涨、线上不涨很常见（标注偏差、位置偏置、Query 分布漂移）；线上 A/B 又要控制变量。没有评估集时，至少用 20~50 条真实 query 做人工对比。

---

## 9. 反例与边界

### 9.1 wildcard、regexp、fuzzy 的成本

**结论**：这三种查询都在「词典」上做模式匹配，代价与词典大小、匹配模式相关，而不是与文档数线性相关。前导通配（如 `*pple`）和复杂正则会把查询退化成「扫描整个 term 词典」。

| 查询 | 成本来源 | 关键参数 | 替代方案 |
| --- | --- | --- | --- |
| `wildcard` | 非前导 `*` 可走前缀；前导 `*` 必须扫词典 | `case_insensitive` | `edge_ngram` 字段、`search_as_you_type` |
| `regexp` | 构造自动机 + 词典求交 | `max_determinized_states`（默认 10000） | 前缀/通配、ngram、应用层枚举 |
| `fuzzy` | 每个 term 做编辑距离扩展 | `max_expansions`（默认 50）、`prefix_length`、`transpositions` | ngram + `match`、拼写纠错词典 |

**替代方案**：自动补全用 `edge_ngram`（`min_gram: 2, max_gram: 10`）或 `search_as_you_type`，查询期用普通 `match`；拼写容错用 ngram 字段粗召回 + `match` 精排，`fuzzy` 只用于短词、低频字段；后缀匹配额外建一个反转字段，把「后缀」变成「前缀」。

**边界**：`fuzzy` 的 `AUTO` 规则是「0~2 个字符不纠错、3~5 个字符允许 1 次编辑、超过 5 个允许 2 次」；`prefix_length` 默认 0，设大可以减少扩展但会漏掉前缀就错的词。

### 9.2 query_string 的语法复杂度与「注入式」风险

**结论**：`query_string` 暴露 Lucene 完整查询语法——`AND` / `OR` / `NOT`、`+` / `-`、`field:term`、范围、通配、正则、模糊、boost、分组。它适合「开发者写死的查询模板」，不适合直接拼接用户输入。

| 风险 | 例子 | 后果 |
| --- | --- | --- |
| 语法错误 | 用户输入 `C++ (入门` | 直接 400，整个搜索失败 |
| 字段越权 | 输入 `title:foo OR price:[0 TO 999999]` | 绕过业务过滤条件 |
| 昂贵查询 | 输入 `*` 或前导通配 | 全词典扫描，拖垮集群 |
| 子句爆炸 | 输入一长串 OR | 触发 `too_many_clauses` |

**正确姿势**：用户输入优先走 `match` / `multi_match`，用结构化 DSL 拼查询；需要「用户能写简单语法」时用 `simple_query_string`（不会抛异常、无法识别的部分直接忽略，支持 `+` / `|` / `-` / `"..."` / `*` / `~N`）；必须用 `query_string` 时限制 `default_field`、关闭 `allow_leading_wildcard`、设 `lenient: true` 并限制 `max_clause_count`。

### 9.3 `_score` 不可跨查询比较

**结论**：`_score` 是「同一查询内可排序」的相对值，不是概率、不是相似度百分比，不能跨查询、跨索引、跨时间比较。原因有四：

1. **依赖查询**：不同查询的 term 集合不同，idf 与 tf 的加和没有共同基准；
2. **依赖分片统计**：默认 `query_then_fetch` 下每个分片用自己的 `N` / `n` / `avgdl`；
3. **依赖索引状态**：merge、refresh、删除都会改变统计，昨天的 12.3 与今天的 12.3 不是一回事；
4. **依赖 similarity 与 boost**：改 `k1` / `b` 或任意一层 boost，绝对值整体漂移。

因此：**不要**用 `min_score` 做「相关性阈值」的业务判断，它会把「分数低但相关」的文档误杀，且阈值随索引变化；**不要**把 `_score` 存进数据库做排序或对比；需要「绝对质量分」时，用 `script_score` / `rank_feature` 构造可解释的业务分，并接受它同样依赖配置。

### 9.4 深分页与打分的关系

**结论**：`from + size` 受 `index.max_result_window`（默认 10000）限制；每个分片都要构造 `from + size` 大小的 top-K 堆。按分数排序时，堆里存「分数最高的前 from+size 条」，`from` 越大，每个分片要算分的候选越多；按字段排序时不需算分，但仍有堆与归并成本。

```json
POST /products/_pit?keep_alive=1m
```

```json
GET /_search
{
  "size": 2,
  "query": { "match": { "title": "iphone" } },
  "pit": { "id": "<上一步返回的 pit_id>", "keep_alive": "1m" },
  "sort": [{ "sales": "desc" }, { "_shard_doc": "asc" }],
  "search_after": [1200, 42], "track_total_hits": false
}
```

`search_after` 用「上一页最后一条的排序值」做游标，避免协调节点持有大堆；`_shard_doc` 是 PIT 内的稳定 tie-breaker。

**边界/代价**：`search_after` 官方建议排序键全局唯一且稳定（ES 不校验唯一性，缺失会静默漏读/重复），只按 `sales` 排序会在同销量时跳页/重复；PIT 会持有段引用，`keep_alive` 太长会阻止段合并；`from + size` 的总成本是 `分片数 × (from + size)`，不是 `size`；按分数深分页没有便宜解法，正确方向是「缩小候选 + 换排序键 + 游标」。

### 9.5 其他常见上限

| 限制 | 默认值 | 触发后的表现 |
| --- | --- | --- |
| `index.max_result_window` | 10000 | `from + size` 超限报错 |
| `index.max_rescore_window` | 同 `max_result_window` | `window_size` 超限报错 |
| `indices.query.bool.max_clause_count` | 8.0 起废弃、不再生效；现按 search 线程池与堆动态推导（最小 1024），7.x 及以前为 1024 | `too_many_clauses` |
| `index.max_terms_count` | 65536 | `terms` 查询子句过多 |
| `track_total_hits` | 10000 | 总数被截断为「≥10000」 |
| `index.mapping.total_fields.limit` | 1000 | 映射爆炸，集群状态过大 |

> 注意：`multi_match` 等旧文档里仍残留「`max_clause_count` 默认 4096」的文案，那是更早版本文档的残留文案；9.x 下该设置已不生效，上限由 search 线程池与堆动态推导。

---

## 10. 调试方法论

### 10.1 先看分词：`_analyze`

**结论**：90% 的「搜不到」可以在 `_analyze` 这一步定位。把索引期与查询期的分析结果并排看，确认 token、大小写、位置是否一致。

```json
POST /products/_analyze
{
  "field": "title",
  "text": "Apple iPhone 15 Pro",
  "attributes": ["position", "offset"]
}
```

用 `"field"` 会走该字段的 search analyzer，用 `"analyzer"` 则显式指定。两者结果不同往往就是问题根源（例如索引期用了 `ik_max_word`、查询期用了 `standard`）。

### 10.2 再看改写：`_validate/query?explain=true`

**结论**：`_validate` 不执行查询，只返回「是否合法」以及 rewrite 之后的 Lucene 查询串。它是确认「term 到底查了什么」「bool 被改成了什么」的最快方式。

```json
GET /products/_validate/query?explain=true
{ "query": { "match": { "title": { "query": "iphone pro", "operator": "and" } } } }
```

返回（节选，示意）：

```json
{
  "_shards": { "total": 2, "successful": 2, "failed": 0 },
  "valid": true,
  "explanations": [
    { "index": "products", "shard": 0, "valid": true,
      "explanation": "+title:iphone +title:pro" }
  ]
}
```

把 `operator` 去掉再看，explanation 会变成 `title:iphone title:pro`（两个 should）。这一步能直接暴露「我以为是 AND，实际是 OR」。

### 10.3 再看分数：`_explain` 与 `"explain": true`

**结论**：`_explain/{id}` 解释单个文档；搜索请求里加 `"explain": true` 会给每条 hit 附带 explanation。排查「为什么 A 排在 B 前面」时，把两条的 idf/tf/dl 并排比。

### 10.4 最后看耗时：`profile`

**结论**：分数对但慢，或「慢得不像这个查询」，用 `profile: true` 看每个 Lucene 查询节点的 `time_in_nanos`、`breakdown`（`create_weight` / `build_scorer` / `next_doc` / `score`）与 `children`。

**边界**：profile 有额外开销、输出很大，只在排查时开；单分片结果包含 query / rewrite / collector / fetch 各阶段的耗时，但不含网络、排队与协调节点的归并。完整的性能排查（段合并、refresh、GC、慢日志）见 [性能与排障](performance-and-troubleshooting.md)。

### 10.5 一条可复用的排查路径

1. **搜不到** → `_analyze` 对比索引期/查询期 token → `_validate?explain` 看 rewrite 后的 Lucene 查询 → 确认字段类型是 `text` 还是 `keyword`。
2. **排不对** → `_explain` 看 idf / tf / dl / boost，判断分数是否合理。
3. **分数合理但顺序不对** → 检查业务排序是否压掉了 `_score`。
4. **都正确但慢** → `profile` 看耗时 → `filter` 收敛候选 → 评估集回归。

一个实战原则：**先用 `filter` 把候选集压小，再谈打分**。候选从 100 万降到 1 万，任何打分函数的成本都降两个数量级；反过来，在 100 万文档上跑 `script_score` 再优化脚本，通常是本末倒置。

---

## 11. 高频追问集

**Q1：term 和 match 的本质区别？**
`term` 不分析输入，直接查词典；`match` 先用 search analyzer 分析，再把 token 组成 bool should（默认 OR）。对 `text` 用 `term` 传用户输入，命中与否取决于输入是否恰好等于某个 token，表现为「时灵时不灵」。精确值应使用 `keyword` + `term`。

**Q2：`bool.filter` 和 `bool.must` 性能差多少？为什么？**
filter 不算分：不读 norms、不算 tf/idf、走 no-score 的 scorer，还能进 query cache 并参与纯过滤子句的位图求交。省掉的是评分与 norms 访问，量级取决于字段数与候选规模；在高基数字段上，filter 往往快一个可观测的档次，而且可缓存。

**Q3：`should` 什么时候是必须的？**
只有 `should`、没有 `must` / `filter` 时，`minimum_should_match` 默认 1，必须命中至少一个；有 `must` 或 `filter` 时默认 0，`should` 只加分不筛人。要「必须命中 N 个」就显式写 `minimum_should_match`。

**Q4：BM25 的 `k1` 和 `b` 分别控制什么？默认值？**
`k1 = 1.2` 控制词频饱和速度，越小越快饱和；`b = 0.75` 控制长度归一强度，0 关闭、1 完全归一。两者都是字段级可配的工程默认值，不是理论最优。

**Q5：为什么 `_explain` 的分数和 BM25 论文公式对不上？**
Lucene 省略了分子上的 `(k1 + 1)`，它对同一字段、同一查询是常数，只缩放绝对值不影响排序；另外 `dl` 是 1 字节 norms 里的近似值。所以绝对值偏小是正常的，比较相对大小即可。

**Q6：`_score` 能跨查询比较吗？能做阈值吗？**
不能。分数依赖查询的 term 集合、分片统计、索引状态、similarity 与 boost；`min_score` 做业务阈值会随索引漂移而误杀。需要绝对分就用 `script_score` / `rank_feature` 构造业务分。

**Q7：分片数多为什么排序会漂？怎么解？**
BM25 的 `N`、`n`、`avgdl` 是分片本地的，默认 `query_then_fetch` 下各分片用自己的统计算分，协调节点只归并。解法：`search_type=dfs_query_then_fetch`（多一轮统计请求）、单分片、按业务键 routing，或接受近似并用稳定排序键。

**Q8：`boost_mode` 和 `score_mode` 有什么区别？**
`score_mode` 管「多个函数之间怎么合」，`boost_mode` 管「函数总分与查询分怎么合」，默认都是 `multiply`。最常见的坑是乘法链上一个函数为 0，导致全盘为 0。

**Q9：rescore 能改变所有结果的顺序吗？**
不能。它只对每个分片的一阶 top `window_size` 重排，窗口外不参与；一阶召回错了，rescore 救不回来。`window_size` 还要覆盖分页窗口并保持稳定。

**Q10：为什么按销量排序后相关性没了？**
显式按字段 `sort` 后，ES 默认不再计算 `_score`（`max_score` 为 null）。要么 `track_scores: true` 并把 `_score` 作为次级排序键，要么用 `function_score` 把销量折进分数，而不是替换排序。

**Q11：`wildcard` 为什么慢？有替代吗？**
前导 `*` 无法利用词典有序性，必须扫描全部 term；`regexp` 还要构造自动机。替代：`edge_ngram` / `search_as_you_type` 做前缀补全，ngram 做拼写容错，反转字段做后缀匹配。`max_expansions` 只是止损。

**Q12：`query_string` 为什么危险？**
它暴露完整 Lucene 语法：用户输入可以改变字段作用域、构造昂贵通配、触发语法错误（400），甚至绕过业务过滤。用户输入优先用 `match` / `multi_match` 或 `simple_query_string`；必须用时限制字段、关闭前导通配、开 `lenient`。

---

## 12. 参考资料

- Elasticsearch Reference：`bool` query（`minimum_should_match` 默认规则）、`match` / `multi_match`、`function_score`（`boost_mode` / `score_mode` / 衰减函数默认值）、`rescore`（`window_size` 默认 10、`index.max_rescore_window`）、`similarity`（`k1=1.2`、`b=0.75` 与 scripted 三条约束）、query cache、`search_type=dfs_query_then_fetch`。
- Apache Lucene 源码：`org.apache.lucene.search.similarities.BM25Similarity`（`idf`、`score`/`explain`、默认构造 `1.2f, 0.75f`）、`org.apache.lucene.search.BooleanQuery` 与 `BooleanWeight`（`minimumNumberShouldMatch`、filter 的 `COMPLETE_NO_SCORES`）、`org.apache.lucene.search.FunctionScoreQuery`、`org.apache.lucene.search.Explanation`。
- Elasticsearch 源码：`org.elasticsearch.index.query.SearchExecutionContext`（7.x 的 `QueryShardContext`）、`org.elasticsearch.index.query.MatchQueryBuilder`、`org.elasticsearch.index.search.MatchQuery`、`org.elasticsearch.search.rescore.RescorePhase`。
- Stephen Robertson, Hugo Zaragoza, *The Probabilistic Relevance Framework: BM25 and Beyond*, 2009 —— BM25 公式与参数含义。
- Shane Connelly, *Practical BM25*（Elastic 博客 Part 1~3）—— `k1` / `b` 的直觉解释与调参经验。
- 兄弟专题：[倒排索引与 Lucene](inverted-index-and-lucene.md)、[分页与聚合](search-pagination-and-aggregations.md)、[搜索应用工程](search-application-engineering.md)、[向量检索与混合检索](vector-search-and-hybrid.md)、[性能与排障](performance-and-troubleshooting.md)。

---

## 13. 附：一页速记

| 主题 | 记住这一句 |
| --- | --- |
| 请求骨架 | `query` 召回打分，`_source` 裁剪返回，`sort` / `from` / `size` 截断，`aggs` 统计 |
| 查询家族 | `match` 家族分析输入面向 `text`；`term` 家族不分析面向 `keyword` |
| 上下文 | `must` / `should` 算分不缓存；`filter` / `must_not` 不算分可缓存 |
| bool 默认 | 只有 should 时默认至少 1 个；有 must/filter 时默认 0 个（命中仍加分） |
| 分数合并 | bool 是「匹配越多分越高」的求和；要取最大用 `dis_max` |
| BM25 | Lucene 形式 `score = boost × idf × tf`（省略 `(k1+1)`）；`idf = ln(1+(N-n+0.5)/(n+0.5))`，恒正 |
| 饱和 | `k1=1.2`：词频 20 → 100 只涨约 4.7%，堆词无效 |
| 长度 | `b=0.75`：五倍长文档同词频分数约为平均长度的一半 |
| 统计范围 | BM25 统计是分片局部的；跨分片排序要 `dfs_query_then_fetch` |
| 排序 | 显式 `sort` 字段后 `_score` 默认不计算；`track_scores` 或 `_score` 兜底 |
| 干预顺序 | 先 filter 收敛 → 再字段 boost → 再 `function_score` → 最后 rescore / 脚本 |
| 深分页 | `from+size ≤ 10000`；用 `search_after` + PIT + 稳定 tie-breaker |
| 排障 | `_analyze` → `_validate?explain` → `_explain` → `profile` |
| 一句话 | **先保证召回对，再保证分数可解释，最后才谈调参** |

# 搜索应用工程：补全、纠错、高亮与排序治理

> 一句话概括：一个能用的搜索框，不是「把 query 丢给 `_search`」——它是一条**理解 → 召回 → 排序 → 展示 → 反馈**的流水线，链路上每一层都有自己的默认值、内存账本和失败模式；补全、纠错、高亮、业务排序这些「体验功能」，本质上都是在**延迟、内存、索引体积、可解释性**之间做交易，并且必须用离线评测和线上日志把交易结果量化出来。

预计阅读时间：大约 100 分钟

所属主题：[Elasticsearch 常见面试题总结](summary.md)

版本基线：本文以 **Elasticsearch 9.5**（2026-11-23 补丁 **9.5.7**）为基线；9.0（2025-04）起底层为 **Lucene 10 + JDK 21**。`completion`、`search_as_you_type`、`rank_feature`、query rules 是官方能力；**IK 与拼音是第三方插件**（`infinilabs/analysis-ik`、`infinilabs/analysis-pinyin`，原 `medcl/*`），版本必须与 ES 主版本对齐，不是官方内置。LTR 也不是内置能力：`o19s/elasticsearch-learning-to-rank` 是独立插件，截至 2026-11-30 其最新预编译版本面向 **ES 9.3.5**（2026-06-16），9.5 需自行编译或暂缓升级（见 6.5）。文中默认值对照 9.5 官方文档与源码核实，第三方插件参数以各自仓库 README 为准。

---

## 0. 阅读路线

### 0.1 四类读者

| 读者 | 建议阅读 | 关注点 |
| --- | --- | --- |
| 初级 / 刚接搜索需求 | 1、2.1~2.3、3.1、4.1、5.1~5.2、10 | 一条请求经过哪些层、补全为什么不是普通 `prefix`、高亮为什么对不上 |
| 中级 / 日常开发 | 全部，重点 2.4~2.7、3.3~3.4、4.2~4.3、5.3~5.5、6.1~6.4、8 | IK 词典与同义词热更新、三种补全方案的账本、纠错参数、多租户过滤 |
| 高级 / 准备深挖 | 1.2、2.2、3.2、4.4、5.4~5.5、6.5~6.6、7、9 | FST 常驻堆、`synonym_graph` 的图与 offset、LTR 在线一致性、多路召回分数不可比 |
| 选型 / 架构 | 1.2、3.4、6.7、8.2、9、10.6 | 补全方案怎么选、排序治理放哪层、租户隔离底线、从 0 到 1 的演进 |

### 0.2 目录

1. 搜索应用完整链路：五层职责与延迟预算
2. 中文搜索的工程化：词典、同义词、简繁、拼音与数字
3. 自动补全：completion、edge_ngram、search_as_you_type
4. 纠错：term、phrase、did-you-mean 与业务词表冲突
5. 高亮：三种 highlighter、跨字段与性能
6. 业务排序：function_score、rank_feature、rescore、LTR 与 query rules
7. 评测：离线标注、NDCG/MRR、A/B 与搜索日志
8. 多租户：过滤、routing、别名与数据泄露防线
9. 边界清单：堆内存、更新延迟、热更新与缓存冲突
10. 完整案例：电商搜索从 0 到 1
11. 高频追问集
12. 参考资料
附：一页速记

---

## 1. 搜索应用完整链路：五层职责与延迟预算

### 1.1 一张图看全链路

**结论**：搜索质量不是「查询时调一下 boost」调出来的，而是五层各自交付一部分：**query 理解决定召回上限，召回决定候选集，排序决定顺序，展示决定用户感知，反馈决定下一轮迭代**。任何一层缺失，后面都补不回来。

```mermaid
flowchart LR
    Q["用户输入<br/>iphone 15 128g"] --> U["Query 理解<br/>归一化 / 分词 / 纠错<br/>同义词 / 意图"]
    U --> R1["文本召回<br/>match / bool / filter"]
    U --> R2["向量召回<br/>kNN / semantic"]
    R1 --> F["融合与去重<br/>按 _id 归并"]
    R2 --> F
    F --> S1["一阶排序<br/>BM25"]
    S1 --> S2["业务排序<br/>function_score / rank_feature"]
    S2 --> S3["重排<br/>rescore / LTR / query rules"]
    S3 --> P["展示<br/>高亮 / facet / 分页"]
    P --> L["反馈<br/>曝光 / 点击 / 改写日志"]
    L -. "离线评估与训练" .-> U
    L -. "特征与模型迭代" .-> S3
```

**机制**：一次请求在 ES 内部拆成 `query` 与 `fetch` 两阶段。query 阶段在每个分片执行倒排/向量检索并算出 top-K（`from + size`，`size` 默认 10）；**suggester 同样在 query 阶段由 `SuggestPhase#execute` 执行，结果挂在 `QuerySearchResult` 上**，随后由协调节点归并。fetch 阶段只回命中分片取 `_source`、执行高亮。所以**高亮、补全不是免费附带**：高亮发生在 fetch 阶段，按返回条数付费；补全发生在 query 阶段，按候选/分片计算。

**边界/代价**：每一层都可能成为瓶颈，但排查入口不同：

| 层 | 输入 → 输出 | 典型组件 | 失败表现 | 第一现场 |
| --- | --- | --- | --- | --- |
| Query 理解 | 原始串 → 归一化 term/意图 | `char_filter`、IK、`synonym_graph`、suggester | 零结果、错召回、改写过度 | `_analyze`、`_validate/query?explain` |
| 召回 | term → 候选 doc | `match`、`bool`、`term`、`knn` | 长尾商品搜不到 | `_explain`、`profile` |
| 排序 | 候选 → 顺序 | BM25、`function_score`、`rank_feature`、`rescore`、LTR | 搜得到但排不对 | `_explain`、评测集 |
| 展示 | 顺序 → 高亮/分页/facet | highlighter、聚合、`search_after` | 高亮错位、翻页漂移 | highlight 响应、PIT |
| 反馈 | 行为 → 标签/特征 | 日志管道、离线表 | 评估偏差、模型退化 | CTR、零结果率 |

**实践/追问**：

> **追问：为什么很多团队「搜索不好用」的根因在 query 理解，而不是排序？**
> 因为排序只能在候选集里排。query 被 IK 切错、同义词没覆盖、型号被纠错改掉，候选集里根本没有对的文档，后面再上 LTR 也只是「在错的集合里排得更精致」。排查顺序应是：先看零结果率与改写日志，再看召回，最后才看排序。

### 1.2 延迟预算：把 300ms 拆给谁

| 环节 | 经验预算（示例，非官方默认值） | 控制手段 |
| --- | --- | --- |
| 前端输入防抖 | 150~300ms | 输入 2~3 字符才发请求；取消上一次请求 |
| 补全请求 | 50~100ms | completion / edge_ngram，限制 `size` |
| 首次搜索结果 | 150~250ms | 控制候选集、避免深分页、`filter` 缓存 |
| 重排（LTR/rescore） | +30~80ms | 只对 top 100~200 重排 |
| 高亮 | +10~50ms | 只高亮当前页；标题整段、正文分片 |
| 总预算 | 300~500ms | 任一层超时则降级（去补全、去个性化） |

**边界/代价**：ES 的 `timeout` 是协调节点等待超时，不是硬杀查询；超时后可能返回部分结果（`allow_partial_search_results` 默认 `true`），也可能继续后台执行。要限制扫描量用 `terminate_after`（按文档数）或压小候选集；`msearch` 能把多路请求合并成一次往返，但不减少总计算量。

> **追问：为什么补全要单独超时、单独降级？**
> 补全是「打字即触发」的高频请求，量级可能是搜索的 5~10 倍。一旦拖慢会占满连接池并拖垮正式搜索。常见做法是补全走独立索引/独立协调层，超时 50ms 直接返回空。

---

## 2. 中文搜索的工程化：词典、同义词、简繁、拼音与数字

### 2.1 IK 词典与热更新

**结论**：IK 解决「中文按词切分」，不解决语义理解。它靠**主词典 + 自定义词典 + 停用词**工作，词典变更只影响**之后的查询与新写入文档**；要让老文档按新词被切出来，必须 reindex。

**机制**：

- IK 提供 `ik_smart`（粗粒度）与 `ik_max_word`（细粒度）两个 analyzer/tokenizer；`ik_smart` **不是** `ik_max_word` 的子集，输出可能互不包含。
- 自定义词典配 `ext_dict`，停用词配 `ext_stopwords`；远程词典配 `remote_ext_dict` / `remote_ext_stopwords`，插件按周期轮询，用 HTTP 的 `Last-Modified` / `ETag` 判断更新，内容为「一行一词、UTF-8」。
- 配置文件位置：`{conf}/analysis-ik/IKAnalyzer.cfg.xml` 或 `{plugins}/elasticsearch-analysis-ik-*/config/IKAnalyzer.cfg.xml`。

```xml
<properties>
  <entry key="ext_dict">custom/brand.dic;custom/model.dic</entry>
  <entry key="ext_stopwords">custom/stop.dic</entry>
  <entry key="remote_ext_dict">http://dict.internal/ik/brand.txt</entry>
  <entry key="remote_ext_stopwords">http://dict.internal/ik/stop.txt</entry>
</properties>
```

**边界/代价**：

- **热更新不是实时**：轮询周期由插件内部定时器决定，README 未承诺具体秒数；生效还叠加 refresh（默认 `1s`）与查询侧 analyzer 缓存延迟。运营词发布后要主动验证。
- **老文档不会自动重切**：倒排存的是写入时的 term。新增「折叠屏手机」后，历史文档仍按旧切分；要么 reindex，要么接受「新词只对新数据有效」。
- **词典冲突**：自定义词与主词典重叠时，切分取决于匹配策略与词频；索引期与搜索期不要随意混用（常见是索引 `ik_max_word`、搜索 `ik_smart`，但必须用 `_analyze` 验证 term 对得上）。
- 插件版本必须与 ES 主版本严格对齐；IK README 的安装示例是 9.1.4，9.5 需找对应构建或自行编译。

**实践/追问**：

> **追问：加完自定义词，搜索还是没变化？**
> 三步查：① `_analyze` 看查询是否真切出新词（XML 没加载、词典非 UTF-8、远程词典没更新）；② 目标文档是不是热更新前写入的（老文档要 reindex）；③ 字段用的是 `search_analyzer` 还是 `analyzer`，查询是否走了另一个字段（如 `title.keyword`）。

### 2.2 同义词：索引期还是搜索期

**结论**：同义词优先放**搜索期**，用 `synonym_graph` + `updateable: true`，改词典后 `_reload_search_analyzers` 生效；索引期 `synonym` 会把同义词写进倒排，改一次就要 reindex 一次。

| 维度 | 索引期 `synonym` | 搜索期 `synonym_graph` |
| --- | --- | --- |
| 生效方式 | 写入时展开，查询无需处理 | 查询时展开，写入不变 |
| 更新代价 | 改词典必须 reindex | `updateable: true` + reload |
| 索引体积 | 变大 | 不变 |
| 查询开销 | 小 | 每次查询做图展开，略高 |
| 适用 | 词典极稳定、查询量极大 | 绝大多数业务场景 |

```json
PUT /products/_settings
{"analysis": {
  "filter": {"cn_synonyms": {"type": "synonym_graph", "synonyms_path": "analysis/synonyms.txt",
    "updateable": true, "lenient": true}},
  "analyzer": {"ik_syn_search": {"tokenizer": "ik_smart", "filter": ["lowercase", "cn_synonyms"]}}
}}
```

改完 `synonyms.txt` 后执行 `POST /products/_reload_search_analyzers`。

**机制**：`synonym_graph` 生成**图 token 流**（一个位置可有多个 token），所以只能用于搜索分析器，不能用于索引分析器；`updateable` 默认 `false`，开启后 `lenient` 默认跟随为 `true`（无法解析的规则被忽略，而不是让索引不可用）。9.5 还提供 `synonyms_set` 与默认 **10 万条/集** 上限（`synonyms.max_synonym_rules`），以及 9.4 起的内存熔断保护。

**边界/代价**：

- **多词同义词改变位置**：`"iphone 15" => "苹果15"` 展开后，`match_phrase`、高亮、`span_near` 行为都可能变化；需要短语语义时配 `auto_generate_synonyms_phrase_query`。
- **不能与 `ngram`、`word_delimiter_graph` 等产生堆叠位置的 filter 串联**，否则抛错；`asciifolding` 放在同义词前会让规则匹配不到原词。按「先归一化、后同义词」排序并用 `_analyze` 验证。
- `updateable` 只对**搜索分析器**有效；字段的 `search_analyzer` 必须显式指向带同义词的 analyzer。
- 索引期同义词写入后固化；改成搜索期方案时，旧索引 term 仍带旧同义词，必要时仍需 reindex 清理。

> **追问：热更新后为什么有些查询生效、有些没生效？**
> 只有走 `search_analyzer` 的字段才会重新加载。字段只写了 `analyzer` 而没有 `search_analyzer` 时，查询复用索引分析器，reload 不覆盖；`multi_match` 跨字段时每个字段 analyzer 可能不同，要逐个 `_analyze`。

### 2.3 简繁、全半角与大小写归一化

**结论**：简繁转换和全半角归一化属于**字符级归一化**，应在 tokenizer 之前用 `char_filter` 完成；能接受插件依赖就用 `analysis-icu`，不能就用同义词表/`pattern_replace` 兜底。

方案选择：繁体 → 简体用 `icu_transform` char filter（`id: "Traditional-Simplified"`，依赖 `analysis-icu`，一简对多繁有歧义）；全角/Unicode 归一用 `icu_normalizer` token filter（`name: "nfkc_cf"`，会改变字符形态）；大小写用 `lowercase`（几乎无成本）；不能装插件时用 `mapping` char filter 或同义词表兜底（覆盖不全、维护成本高）。

```json
PUT /products
{"settings": {"analysis": {
  "char_filter": {"ts_convert": {"type": "icu_transform", "id": "Traditional-Simplified"}},
  "analyzer": {"ik_ts": {"char_filter": ["ts_convert"], "tokenizer": "ik_smart", "filter": ["lowercase"]}}
}}, "mappings": {"properties": {"title": {"type": "text", "analyzer": "ik_ts", "search_analyzer": "ik_ts"}}}}
```

**边界/代价**：`icu_transform` 的简繁转换不是一一映射（「干」可能对应「乾/幹」），品牌名、人名容易转错；`nfkc_cf` 会把全角数字、兼容字符折叠，展示层要保留原文就必须依赖 `_source`。keyword 字段没有 analyzer，只有 `normalizer`，而 `normalizer` 不支持 `icu_transform` 这类 char filter，简繁归一要落到 text 字段或写入前预处理。

> **追问：为什么不在应用层把 query 转成简体再发？**
> 可以，很多团队这么做。但要保证**写入侧也做同样归一化**，否则「繁体 query + 简体文档」仍对不上；同时应用层转换会丢失原始 query，影响日志与纠错。更稳的是索引与查询共用同一个 char_filter，并保留原始 query 日志。

### 2.4 拼音：全拼、首字母与 multi-field

**结论**：拼音不是「把中文转成拼音再搜」，而是提供**全拼、首字母、混合输入**三种入口；标准做法是拼音插件建多个子字段，查询按输入形态路由，且**不要让拼音字段参与高亮**。

**机制**：拼音插件提供 `pinyin` analyzer/tokenizer/token filter。关键参数与默认值（README 口径）：

| 参数 | 默认 | 作用 |
| --- | --- | --- |
| `keep_first_letter` | `true` | 保留首字母：刘德华 → `ldh` |
| `keep_separate_first_letter` | `false` | 首字母拆开：`l`、`d`、`h`，增加 term 与歧义 |
| `keep_full_pinyin` | `true` | 逐字全拼：`liu`、`de`、`hua` |
| `keep_joined_full_pinyin` | `false` | 拼接全拼：`liudehua` |
| `keep_none_chinese` | `true` | 保留非中文的字母/数字 |
| `keep_none_chinese_in_first_letter` | `true` | 首字母串保留英文数字：`ldhat2016` |
| `none_chinese_pinyin_tokenize` | `true` | 把非中文的拼音串再切分 |
| `remove_duplicated_term` | `false` | 去重省空间，但可能影响位置查询 |
| `ignore_pinyin_offset` | `true` | 允许重叠 token；**位置/高亮不准**，需要 offset 时设 `false` |

```json
PUT /products
{"settings": {"analysis": {
  "filter": {
    "py_full": {"type": "pinyin", "keep_full_pinyin": true, "keep_joined_full_pinyin": true, "keep_original": true},
    "py_first": {"type": "pinyin", "keep_first_letter": true, "keep_separate_first_letter": false,
      "keep_full_pinyin": false, "keep_none_chinese": true, "keep_none_chinese_in_first_letter": true}},
  "analyzer": {
    "py_full_analyzer": {"tokenizer": "ik_smart", "filter": ["lowercase", "py_full"]},
    "py_first_analyzer": {"tokenizer": "ik_smart", "filter": ["lowercase", "py_first"]}}}},
 "mappings": {"properties": {"title": {"type": "text", "analyzer": "ik_max_word", "search_analyzer": "ik_smart",
  "fields": {"pinyin": {"type": "text", "analyzer": "py_full_analyzer"},
    "pinyin_prefix": {"type": "text", "analyzer": "py_first_analyzer"},
    "keyword": {"type": "keyword", "ignore_above": 256}}}}}}
```

查询按输入形态路由：纯英文且长度 ≤ 6 时同时查 `title.pinyin` 与 `title.pinyin_prefix`；含中文时只查 `title`。多字段用 `multi_match`，给拼音字段较低 `boost`，避免拼音误命中压过原文。

**边界/代价**：

- 拼音字段 token 数是中文的数倍，**索引膨胀明显**；`keep_separate_first_letter` 与 `none_chinese_pinyin_tokenize` 会进一步放大。
- `ignore_pinyin_offset: true` 让多个 token 共享/重叠位置，`match_phrase`、高亮、`span` 查询不可靠；拼音只做召回。
- 多音字（「重庆」`chongqing` vs `zhongqing`）覆盖不全；品牌名、型号直接进自定义词典。
- 拼音插件同样是第三方插件，README 只承诺「支持主要版本」，没有 9.5 的明确矩阵，落地前在目标版本实测。

> **追问：为什么 `ldh` 和 `liudehua` 都能搜到「刘德华」？**
> `py_first` 存首字母 token，`py_full` 存全拼/拼接全拼 token，查询分别命中不同子字段。只建一个字段同时开 `keep_first_letter` 与 `keep_joined_full_pinyin` 也能工作，但 term 更多、打分更杂，排错时难判断命中了哪种形态。

### 2.5 数字、单位与中英混排

**结论**：数字和单位不要指望分词器「理解」——**用于过滤/排序的数字必须落成数值字段，用于文本匹配的单位要归一化**，否则 `128G`、`128GB`、`128 GB` 是三个世界。

| 问题 | 错误做法 | 推荐做法 |
| --- | --- | --- |
| `128G` vs `128GB` | 只靠 `match` | 写入时归一为 `128gb`，查询同样归一 |
| 价格区间 | 对 `price` 文本做 range | `price` 用 `scaled_float`/`integer`（分），`range` 查询 |
| 尺寸 `6.7英寸` | 文本匹配 | 数值字段 `screen_inch` + 文本归一 |
| 中文数字「一千」 | 指望分词 | 应用层转阿拉伯数字，或维护同义词 |
| 中英混排 `iPhone15Pro` | 整串一个 term | `word_delimiter_graph` 或 IK + `lowercase`，并验证切分 |

```json
PUT /products/_settings
{"analysis": {
  "char_filter": {"unit_norm": {"type": "pattern_replace",
    "pattern": "(?i)(\\d+)\\s*(gb|g)\\b", "replacement": "$1gb"}},
  "analyzer": {"ik_unit": {"char_filter": ["unit_norm"], "tokenizer": "ik_smart", "filter": ["lowercase"]}}
}}
```

**边界/代价**：`pattern_replace` 写错会误伤（把 `5g` 网络制式当成 `5gb` 容量）；单位归一最好在写入管道做一次，并保留原始值到 `_source`。中英混排时 IK 对连续英文/数字的处理与 `standard` 不同，`iPhone15Pro` 可能整串保留，导致 `iphone 15` 查不到；要么加 `word_delimiter_graph`，要么写入时拆字段。

> **追问：为什么 `term` 查 `128GB` 查不到，`match` 却可以？**
> `match` 会走查询分析器，把 `128GB` 归一成 `128gb` 再查；`term` 不做分析，拿原串去倒排找，自然对不上。凡是「归一化后才有意义」的字段，查询都必须用会分析的 query。

### 2.6 停用词：省空间还是保位置

**结论**：停用词能减小倒排、提升常见词查询速度，但会**破坏位置信息**，影响短语、邻近查询和高亮；中文更常见的做法是只去掉极高频虚词，而不是套英文停用词表。

**机制**：`stop` token filter 在索引期/搜索期删除 token，并默认保留位置空洞；IK 自带停用词表，也可通过 `ext_stopwords` / `remote_ext_stopwords` 扩展。

**边界/代价**：索引期删了停用词，搜索期也必须删，否则 query 里的停用词永远匹配不到；删词后 `match_phrase` 的 slop 语义会变，高亮可能把前后片段拼错；停用词表过激会删掉品牌名/人名里的「的」「和」。现代 ES 的 `standard` analyzer **不再默认使用停用词表**。

> **追问：搜索期加停用词过滤器能减少开销吗？**
> 能减少参与打分的 term，但收益通常不如减少候选集、用 `filter` 缓存明显；如果只是不想让「的」影响打分，用 `minimum_should_match` 或极简 `stop` 更直接。不要为省一点 CPU 牺牲短语与高亮正确性。

### 2.7 `_analyze`：分析器问题的第一现场

**结论**：任何「搜不到 / 切错 / 同义词没生效 / 拼音不对」的问题，第一步都是 `_analyze`。用 `field` 时默认走**索引分析器**；要验证搜索期 analyzer 必须显式指定 `analyzer`，或用 `_validate/query?explain` 看最终 term。

```json
GET /products/_analyze
{"field": "title", "text": "苹果iPhone 15 Pro 128GB"}

GET /products/_analyze
{"analyzer": "ik_syn_search", "text": " iphone15 ", "explain": true}
```

`explain: true` 返回每个 token 的 `bytes`、`start_offset`、`end_offset`、`position`、`positionLength`：

| 现象 | 看什么 |
| --- | --- |
| term 查不到 | 查询侧切出的 term 与索引侧是否一致 |
| 同义词没生效 | 同义词输出是否同 position、`positionLength` 是否 > 1 |
| 高亮错位 | `start_offset`/`end_offset` 是否合理（拼音、同义词图最易出问题） |
| 短语不匹配 | 停用词是否留下位置空洞、同义词是否改变位置 |

**边界/代价**：`_analyze` 只展示分析链，不展示 query 重写、`minimum_should_match`、`bool` 合并；传 `field` 不会自动用 `search_analyzer`，这是最常见的误判来源。验证最终查询用：

```json
GET /products/_validate/query?explain=true
{"query": {"match": {"title": "iphone15"}}}
```

> **追问：`_analyze` 显示 token 正确，为什么还零结果？**
> 可能：① 查询字段是 `title.keyword` 而非 `title`；② 文档写入时 analyzer 不同（建索引后改过 analyzer，老文档没重切）；③ `filter` 把文档过滤了；④ `minimum_should_match` 太严；⑤ 查询被纠错/同义词改写过。按「字段 → 索引期 token → 查询期 token → filter → 重写」逐层排除。

---

## 3. 自动补全：completion、edge_ngram、search_as_you_type

### 3.1 completion suggester：为前缀而生的 FST

**结论**：`completion` 字段把输入建成**加权 FST**，前缀查找接近 O(前缀长度)，是最快的补全方案；代价是**整个补全索引常驻堆内存**，且不支持排序、聚合、普通查询，只适合「输入 → 候选词」。

**机制**：

- 类型 `completion`，默认 `analyzer: simple`，`search_analyzer` 默认跟随；`max_input_length` 默认 **50 个 UTF-16 code point**，超长在索引期截断。
- `preserve_separators` 默认 `true`，`preserve_position_increments` 默认 `true`；关掉前者可让 `foof` 命中 `Foo Fighters`。
- 写入用 `input`（字符串或数组）+ `weight` + `contexts`；查询用 `prefix`（或 `regex`）+ `completion` 对象。
- contexts 有 `category` / `geo` 两类，一个字段最多 **10 个**；配置后**索引和查询都必须提供**。geo 的 `precision` 默认 geohash **6**。
- `skip_duplicates` 默认 `false`；官方明确设为 `true` 会变慢，因为要多访问候选才能凑够 top N。

```json
PUT /products
{"mappings": {"properties": {"title_suggest": {"type": "completion", "analyzer": "ik_smart",
  "search_analyzer": "ik_smart", "preserve_separators": true, "preserve_position_increments": true,
  "max_input_length": 50, "contexts": [{"name": "category", "type": "category"}]}}}}

POST /products/_doc/1
{"title": "iPhone 15 Pro 128GB", "title_suggest": {"input": ["iPhone 15 Pro", "苹果 iPhone 15 Pro"],
  "weight": 80, "contexts": {"category": ["phone"]}}}

POST /products/_search
{"suggest": {"s": {"prefix": "iphone 1", "completion": {"field": "title_suggest", "size": 8,
  "skip_duplicates": true, "contexts": {"category": ["phone"]},
  "fuzzy": {"fuzziness": "AUTO", "prefix_length": 2}}}}}
```
**边界/代价**：

- **堆内存**：官方明确「completion index is entirely heap resident」，加 context 还会增大索引体积。它不参与普通查询，也不能懒加载；用 `GET _nodes/stats/indices/completion` 观察 `size_in_bytes`。
- **分片放大**：补全请求打到所有分片，每分片返回 top N，协调节点归并；官方建议补全放**单分片索引**以获最佳性能。`skip_duplicates` 官方只承诺过滤重复建议，并未承诺跨分片全局去重，因此工程上建议在协调层再按文本去重。
- **更新代价**：completion 随 refresh 可见（默认 1s），但大量更新带来 FST 重建/合并成本；不是「实时输入实时可搜」。
- **能力边界**：不能排序、聚合、范围过滤；contexts 只能过滤/加权，**不是权限系统**（见 8.2）。
- 支持 `regex`（`flags` 默认 `ALL`，`max_determinized_states` 默认 10000），复杂正则会变慢；**不支持 wildcard**。

> **追问：`weight` 和查询 boost 是什么关系？**
> `weight` 是写入时给候选的静态权重，同一前缀下按权重排序；context 的 `boost` 默认 1，与权重相乘。它表达「这个词有多重要」，不是「这个文档有多相关」——补全返回的是词，不是文档排序。

### 3.2 edge_ngram：用索引膨胀换灵活查询

**结论**：edge_ngram 在索引期把每个 token 的前缀都切出来（`i`、`ip`、`iph`…），查询用普通 `match` 即可；它比 completion 灵活（可过滤、排序、聚合），代价是**索引显著膨胀**，且只适合前缀。

**机制**：`edge_ngram` 的 `min_gram` 默认 **1**、`max_gram` 默认 **2**（官方原话「这些默认值几乎没用」），必须显式配置；`index.max_ngram_diff` 默认 **1**，即 `max_gram - min_gram <= 1`，要开更大范围得先调索引设置。

```json
PUT /products
{"settings": {"index": {"max_ngram_diff": 13}, "analysis": {
  "analyzer": {
    "edge_index": {"tokenizer": "ik_smart", "filter": ["lowercase", "edge_ngram_2_15"]},
    "edge_search": {"tokenizer": "ik_smart", "filter": ["lowercase"]}
  },
  "filter": {"edge_ngram_2_15": {"type": "edge_ngram", "min_gram": 2, "max_gram": 15}}
}}, "mappings": {"properties": {"title": {"type": "text", "analyzer": "edge_index", "search_analyzer": "edge_search"}}}}
```

**边界/代价**：

- **索引膨胀**：长度 L 的 token 产生约 `L - min_gram + 1` 个 term；标题 20 字、千万文档就是数亿级 posting。`max_gram` 通常 10~15 已够。
- **只支持前缀**：`phone` 不命中 `iphone`；任意子串要用 `ngram`，膨胀更严重。
- **查询侧不要再切 gram**：`search_analyzer` 用 `standard`/`keyword`/`ik_smart`，否则查询词也被切成前缀，召回爆炸。
- **短词问题**：`min_gram: 2` 意味着单字输入不命中；中文单字要用 completion 或单独短词字段。
- 走普通倒排，能参与 `bool` 过滤、排序、聚合，但延迟更高、索引更大。

> **追问：为什么 `max_gram` 不能随便开到 50？**
> 每个 token 的 term 数随 `max_gram` 线性增长，倒排体积、段合并成本、查询访问的 term 都上升；超过实际查询长度的 gram 永远用不到。按「用户最多输入多少字符」定，而不是按字段最大长度。

### 3.3 search_as_you_type：官方封装的边打边搜

**结论**：`search_as_you_type` 是内置字段类型，自动生成 `_2gram`、`_3gram`、`_index_prefix` 子字段，配合 `multi_match` 的 `bool_prefix`，开箱即用；代价是**多套子字段带来的索引膨胀**，且 `max_shingle_size` 建好后不能改。

**机制**：字段 `my_field` 自动创建：

| 子字段 | 分析方式 |
| --- | --- |
| `my_field` | 按 mapping 配置的 analyzer |
| `my_field._2gram` | analyzer 外套 shingle size 2 |
| `my_field._3gram` | analyzer 外套 shingle size 3 |
| `my_field._index_prefix` | 在 `_3gram` 外套 edge ngram |

`max_shingle_size` 默认 **3**，允许 **2~4**；每加一级多一套子字段。官方推荐查询：

```json
GET /products/_search
{"query": {"multi_match": {"query": "iphone pro", "type": "bool_prefix",
  "fields": ["title_sayt", "title_sayt._2gram", "title_sayt._3gram"]}}}
```

**边界/代价**：

- `bool_prefix` 允许词序打乱，但在 shingle 子字段中按序命中得分更高；严格按序用 `match_phrase_prefix`，但更慢。
- 根字段/子字段上的 `prefix` 查询会被重写到 `._index_prefix`，比普通 text 的 prefix 高效；但只覆盖到 `max_gram`。
- **索引膨胀**：根字段 + 2gram + 3gram + prefix，约为普通 text 的 3~5 倍（取决于文本长度与 shingle 数），要按实际测量。
- `max_shingle_size` 是 mapping 参数，建索引后不能原地改；调整只能新索引 + reindex。
- 仍走倒排，能过滤/排序，但不具备 completion 的 FST 级前缀速度；适合「要与普通查询共享过滤条件」的边打边搜。

> **追问：`search_as_you_type` 和 edge_ngram 有什么区别？**
> `search_as_you_type` 是「预置多子字段 + 推荐查询」的封装，省去自己配 shingle/prefix，但灵活性低、字段多；edge_ngram 是底层原语，可只建一个前缀字段、控制 `min_gram`/`max_gram`，索引更省，但要自己处理查询分析与短语语义。

### 3.4 三方案对比与选型

| 维度 | completion | edge_ngram | search_as_you_type |
| --- | --- | --- | --- |
| 数据结构 | 加权 FST（常驻堆） | 倒排（前缀 term） | 倒排（多套 shingle/prefix 子字段） |
| 前缀延迟 | 最低，接近 O(前缀长度) | 中 | 中 |
| 索引膨胀 | 中（输入串 + context） | 高（前缀 term 数） | 高（多子字段） |
| 堆内存 | 高，整个补全索引常驻 | 低（走 page cache） | 低 |
| 过滤/排序/聚合 | 否（只有 contexts） | 是 | 是 |
| 模糊/纠错 | 内置 fuzzy | 需另配 suggester | 需另配 suggester |
| 更新代价 | FST 重建/合并 | 普通段合并 | 普通段合并 |
| 典型场景 | 搜索框下拉、品牌/商品名 | 自定义前缀字段、需要过滤 | 快速落地边打边搜 |

选型顺序：① 只要「前缀 → 候选词」且量大，用 completion，放独立单分片索引，控制 context；② 补全结果要和商品一起过滤/排序/聚合，用 edge_ngram 或 `search_as_you_type`；③ 不想维护 analyzer、要快速上线，用 `search_as_you_type`；④ 需要纠错/拼音，completion 的 fuzzy 只处理编辑距离，拼音要在输入侧或独立字段做。

**边界**：三种方案不是越多越好。同时建 completion + edge_ngram + 拼音字段会让写入放大、段合并变慢、mapping 复杂；通常「主补全 + 兜底查询」两条路就够。

> **追问：为什么 completion 不建议和主索引混在一起？**
> 补全索引常驻堆、更新频繁、查询模式单一，与主索引的倒排/聚合负载相互干扰；独立索引还能单独设分片数（通常 1 个）、单独扩容、单独重建。

---

## 4. 纠错：term、phrase、did-you-mean 与业务词表冲突

### 4.1 term suggester：单词级编辑距离

**结论**：`term` suggester 按编辑距离为**单个 term** 找候选，适合一个词拼错；它不结合 query 上下文、不做短语校验，默认只在 term **不存在于分片** 时才建议。

```json
POST /products/_search
{"suggest": {"spell": {"text": "iphon", "term": {"field": "title", "suggest_mode": "missing",
  "max_edits": 2, "prefix_length": 1, "min_word_length": 4, "max_inspections": 5,
  "size": 5, "string_distance": "internal"}}}}
```

| 参数 | 默认 | 说明 |
| --- | --- | --- |
| `suggest_mode` | `missing` | `missing` 只对索引中不存在的词建议；`popular` 只对比原词更常见的词建议；`always` 总是建议 |
| `max_edits` | `2` | 最大编辑距离，取值 1~2 |
| `prefix_length` | `1` | 必须匹配的前缀长度，防止品牌名被改坏 |
| `min_word_length` | `4` | 短于该长度的词不参与 |
| `max_inspections` | `5` | 每词检查的候选数，越大越准越慢 |
| `min_doc_freq` | `0` | 候选最低文档频率，默认不启用 |
| `max_term_freq` | `0.01` | 候选最高文档频率（占分片文档比例） |
| `string_distance` | `internal` | 可选 `damerau_levenshtein`、`jaro_winkler` |

**边界/代价**：

- **按分片统计**：`missing` / `popular` 判断当前分片有没有，多分片下同一 term 可能给出不同建议，协调节点再合并。
- **不校验结果**：只算编辑距离，不保证业务有意义，也不保证组合成短语后能搜到。
- **短词/型号容易被改坏**：`iphone 15` 的 `15` 可能被建议成 `14`；要用 `prefix_length`、白名单或「仅零结果时纠错」控制。
- 中文场景作用在分词后的 term 上，拼音/同义词造成的错配它管不了。

> **追问：`suggest_mode: always` 更适合搜索框吗？**
> 不适合默认开。`always` 对所有词给建议，哪怕原词正确，容易把 `iPhone` 改成 `iphone` 这类无意义变化，也增加延迟。常见策略是：有结果时用 `missing` 或不纠错，零结果时才用 `always` + `collate`。

### 4.2 phrase suggester：整句纠错与 `collate` 校验

**结论**：`phrase` 在 term 候选之上用 n-gram 语言模型选**整句**最可能的组合，适合多个词都拼错；`collate` 把候选拿去实际查询，**搜不到文档的建议直接剪掉**，这是它更适合直接展示的原因。

**机制**：phrase 需要一个带 shingle 的字段做语言模型（`gram_size` 不显式给时，若字段有 shingle filter，取 `max_shingle_size`）；`max_errors` 默认 **1.0**（最多一个词错），`confidence` 默认 **1.0**（只返回比原句得分高的），`real_word_error_likelihood` 默认 **0.95**，`size` 默认 **5**。

```json
POST /products/_search
{"suggest": {"spell": {"text": "iphnoe 15 pro", "phrase": {"field": "title.trigram", "gram_size": 3,
  "max_errors": 1, "confidence": 1.0, "size": 3,
  "direct_generator": [{"field": "title", "suggest_mode": "always", "max_edits": 2, "prefix_length": 1}],
  "collate": {"query": {"source": {"match_phrase": {"title": {"query": "{{suggestion}}", "slop": 1}}}},
    "prune": true},
  "highlight": {"pre_tag": "<em>", "post_tag": "</em>"}}}}}
```

**边界/代价**：

- `collate` **只在生成本地建议的分片上执行**，不是全局校验；跨分片仍可能出现偏差。
- `collate` 的 query 必须含 `{{suggestion}}` 变量与 `query`；`prune: true` 剪掉无命中，默认 `false`。
- 语言模型依赖 shingle 字段，索引要多存一份 n-gram；`gram_size` 与 shingle 配置不一致时效果明显变差。
- `max_errors` 设为浮点表示「错误词占比」，设为 ≥1 的整数表示绝对词数，不要混用。
- phrase + direct generator + collate 是多次查询，补全过程要独立超时。

> **追问：为什么 `collate` 之后建议变少但质量变高？**
> 它把「语言模型觉得像」的建议拿去做真实查询，剪掉索引里不存在的组合。代价是每候选多一次查询，且只在本分片校验；如果业务要求「建议必须能搜到」，这值得。

### 4.3 did-you-mean：一个 UX 模式，不是 ES API

**结论**：ES 没有名为 `did_you_mean` 的独立接口，它指「无结果/结果很少时展示『您是不是想搜：X』」的产品模式；实现是把 `term`/`phrase` suggester 的返回按业务规则筛选后展示，**不要自动改写用户的 query**。

```json
POST /products/_search
{"size": 0, "query": {"match": {"title": "iphnoe 15"}},
 "suggest": {"did_you_mean": {"text": "iphnoe 15", "phrase": {"field": "title.trigram", "max_errors": 1,
   "direct_generator": [{"field": "title", "suggest_mode": "always"}],
   "collate": {"query": {"source": {"match_phrase": {"title": {"query": "{{suggestion}}"}}}}, "prune": true}}}}}
```

返回在 `suggest.phrase[0].options`（`typed_keys` 时键名带 `phrase#` 前缀），应用层取第一个候选展示。判断规则：

| 条件 | 动作 |
| --- | --- |
| 原始 query 命中数 = 0 | 展示纠错，允许一键搜索 |
| 命中数 > 0 但 CTR 低 | 可展示「相关搜索」，不要强行纠正 |
| 纠错候选与原 query 只差大小写/空格 | 不展示，直接归一化 |
| 纠错候选是品牌/型号白名单 | 不纠错 |
| 纠错后仍零结果 | 不展示 |

**边界**：自动改写会让用户困惑「我明明搜的是 A」，也污染日志与评估；「展示但不自动跳转」是更稳的默认。纠错候选排序不等于相关性排序，别把第一个候选当唯一真理。

> **追问：纠错在高亮之前还是之后？**
> 纠错是 query 理解的一部分，发生在召回之前；高亮在 fetch 阶段。若展示建议但实际仍用原 query 搜索，高亮的是原词；用户点击建议重新搜索后才用新 query 高亮。不要假设「建议词会被高亮」。

### 4.4 纠错与业务词表的冲突

**结论**：纠错最大的敌人不是算法，而是**业务专有名词**——品牌、型号、人名、类目词在通用词典里「不存在」，却最该原样保留。治理手段是白名单 + 前缀保护 + 只在零结果时纠错 + 人工反馈闭环。

| 冲突 | 例子 | 处理 |
| --- | --- | --- |
| 型号被改 | `XR-2000` → `XR-1000` | 型号进白名单；`prefix_length` 覆盖型号前缀；数字段不纠错 |
| 品牌被改 | `徕卡` → `莱卡` | 品牌词典 + 同义词；候选必须 `collate` 有结果 |
| 新品未收录 | 新发布的商品名 | 先补词典/索引，再开纠错 |
| 中英混排 | `iPhone 15` 被拆成 `iphone` + `15` | 保留连写；数字 token 跳过纠错 |
| 方言/缩写 | `奶茶` vs `珍珠奶茶` | 用同义词而非纠错，纠错只处理拼错 |

**机制**：把业务词表作为纠错前置过滤器：suggester 之前查控制索引/本地缓存里的白名单/黑名单；命中白名单跳过纠错，命中黑名单禁用候选。`collate` 只保证「有文档」，不保证「业务正确」，仍需人工审核队列。

**边界/代价**：白名单会膨胀，维护成本高；黑名单容易误杀长尾。更可持续的是把「纠错后 CTR / 零结果率」回流，自动发现「纠错反而变差」的 query，再沉淀规则。

> **追问：为什么不用「编辑距离最近的词」直接替换？**
> 距离近不等于业务正确：`128G` 与 `128GB` 距离近但语义可能不同，`XR-2000` 与 `XR-1000` 只差一位却是两个产品。纠错必须是「候选生成 + 业务校验 + 用户确认」。

---

## 5. 高亮：三种 highlighter、跨字段与性能

### 5.1 三种 highlighter 的分工

**结论**：`unified` 是默认且通用性最好的；`plain` 适合小文本/简单查询；`fvh` 适合大字段、多字段合并，但必须预先开 `term_vector`。三者是不同 offset 来源与打分策略的取舍，不是「新替代旧」。

| 维度 | `unified`（默认） | `plain` | `fvh` |
| --- | --- | --- | --- |
| 底层 | Lucene UnifiedHighlighter | 标准 Lucene highlighter | Fast Vector Highlighter |
| 原理 | 按句切分，用 BM25 给句子打分 | 内存里重建小索引，重跑查询 | 读 term vectors 定位 |
| 前置要求 | 无；有 `index_options: offsets` 或 `term_vector` 更快 | 无 | `term_vector: with_positions_offsets` |
| 大字段 | 好（有 offsets 不用重分析） | 差（逐字段逐文档重分析） | 好 |
| 多字段合并 | 支持 `matched_fields` | 不支持 | 支持 `matched_fields` |
| 短语/多 term | 好 | 一般 | 好，但受 `phrase_limit` 限制 |
| 不支持 | — | 复杂查询下很慢 | **不支持 span 查询** |
| 典型场景 | 正文、标题、混合查询 | 短文本、简单 match | 大正文、跨字段高亮 |

### 5.2 unified：默认高亮的工作方式

**结论**：`unified` 优先用 postings 的 offsets（`index_options: offsets`），其次 term vectors，最后回退到重分析；它按句打分，返回片段更像「摘要」而非「第一个匹配窗口」。

**机制**：

- 字段没存 `store: true` 时，高亮从 `_source` 取原文；`_source` 被裁掉的字段无法高亮。
- 默认按 `sentence` 边界切片段（`boundary_scanner` 对 unified 默认 `sentence`），`boundary_max_scan` 默认 **20**，`boundary_chars` 默认 `.,!? \t\n`。
- 超过 `index.highlight.max_analyzed_offset`（默认 **1,000,000** 字符）会报错；查询里可用 `max_analyzed_offset` 提前截断（传正数），但不会覆盖更低的索引设置。

```json
GET /products/_search
{"_source": ["title", "description"],
 "query": {"multi_match": {"query": "iphone 15", "fields": ["title", "description"]}},
 "highlight": {"pre_tags": ["<em>"], "post_tags": ["</em>"], "fields": {
   "title": {"number_of_fragments": 0},
   "description": {"fragment_size": 80, "number_of_fragments": 2, "no_match_size": 60}}}}
```

### 5.3 plain 与 fvh：什么时候值得换

**结论**：`plain` 只在「文本短、查询简单、不想维护 offsets/term vectors」时有价值；`fvh` 在「单个大字段、需要按位置加权、愿意付 term vector 存储」时最快，但不支持 span 查询。

**选择**：`plain` 适合标题/短摘要、`match` 为主的场景，代价是大文本重分析；`fvh` 适合正文 > 1MB、跨字段、需要 phrase 位置，代价是索引变大、`phrase_limit` 默认 256、span 查询不可用；`unified` 是默认，大字段也建议先加 `index_options: offsets`，否则仍会重分析。

`fvh` 的 mapping 要求 `"term_vector": "with_positions_offsets"`；`term_vector` 显著增大索引，只对需要 fvh 的字段开。

**边界**：`phrase_limit` 限制每个字段考虑的短语数，调大更准但更耗内存；`fvh` 对 `span_near` 等直接不支持，混合查询用 `unified`。

### 5.4 `require_field_match` 与跨字段高亮

**结论**：`require_field_match` 默认 **`true`**，只高亮「查询命中的字段」；想让 `multi_match` 同时高亮多个字段，要么设 `false`，要么用 `matched_fields` 把多个字段的匹配合并到一个字段的片段里——两者语义不同。

| 需求 | 做法 | 注意 |
| --- | --- | --- |
| 只高亮命中字段 | 默认 `true` | 最安全，不高亮无关字段 |
| 多字段都高亮 | `false` + `fields` 列多个字段 | 可能高亮未命中字段，需确认语义 |
| 同一字段多个子字段合并 | `matched_fields: ["title", "title.pinyin"]` | 仅 `unified`/`fvh`；各字段 offsets 要兼容 |
| 用另一个 query 高亮 | `highlight_query` | 不校验与主 query 一致，可能高亮不到 |

**机制**：`matched_fields` 是「把 `title` 与 `title.pinyin` 的匹配合并，输出到 `title` 的片段里」，适合同一内容的多种分析形态；它不是把 title 和 description 的片段拼在一起。跨字段展示仍靠多个 `fields`。

**边界**：`require_field_match: false` 会检查所有请求字段，成本更高，也可能把仅用于召回的拼音字段高亮出来；`matched_fields` 要求 offsets 体系一致，拼音的 `ignore_pinyin_offset: true` 会破坏它。

> **追问：为什么拼音字段高亮经常错位？**
> 拼音 filter 默认 `ignore_pinyin_offset: true`，多个拼音 token 共享/重叠原中文位置，高亮按 offset 切片就切到错误字符。正确做法是拼音只做召回，高亮原文 `title`。

### 5.5 为什么高亮要在服务端做

**结论**：服务端高亮的核心价值是**只传片段、保证分词一致、避免泄露整篇文档**；代价是每个命中都要 offset 定位/重分析，属于按返回条数付费的操作。

| 理由 | 说明 |
| --- | --- |
| 分词一致性 | 高亮需要知道 query term 在原文的位置，客户端没有索引期 analyzer 信息 |
| 传输成本 | 只回传 2~3 个片段，而不是整篇正文 |
| 安全 | 不必把完整文档交给前端；敏感字段可先过滤 `_source` |
| 一致性 | 同义词、短语、多字段匹配的 offset 只有服务端知道 |

**代价**：`unified` 无 offsets 时要重分析，CPU 随命中数线性增长；`plain` 更慢；`fvh` 吃 term vector 存储。大文本受 `max_analyzed_offset` 限制；高亮也不完全反映布尔逻辑（`minimum_should_match`、嵌套 bool），可能出现「高亮了但不算命中」的片段。

**实践**：只高亮当前页；标题 `number_of_fragments: 0` 整段返回；正文限制 `fragment_size` 与 `number_of_fragments`；大字段加 `index_options: offsets`；不要对 keyword 聚合字段做无意义高亮。

> **追问：`number_of_fragments: 0` 和 `fragment_size` 什么关系？**
> 设为 0 时不切片段，**整个字段**被高亮返回，`fragment_size` 被忽略；适合标题、地址。正文不要这么用，否则整篇文档塞进响应。

---

## 6. 业务排序：function_score、rank_feature、rescore、LTR 与 query rules

### 6.1 function_score：业务信号的第一站

**结论**：`function_score` 用「相关性分 × 业务函数分」表达销量、时效、随机等目标，是成本最低的业务排序；但它改的是 `_score`，会牺牲可解释性，也容易让某个信号压垮相关性。

```json
GET /products/_search
{"query": {"function_score": {"query": {"match": {"title": "iphone"}}, "functions": [
  {"field_value_factor": {"field": "sales", "modifier": "log1p", "missing": 1}},
  {"gauss": {"created_at": {"origin": "now", "scale": "30d", "offset": "7d", "decay": 0.5}}},
  {"random_score": {"seed": 42, "field": "_seq_no"}}],
  "score_mode": "sum", "boost_mode": "multiply", "max_boost": 5}}}
```

完整参数表见 [Query DSL 与打分](query-dsl-and-scoring.md) 第 6 章。三个工程点：`field_value_factor` 必须压缩量纲（`log1p`/`sqrt`），否则「销量 100 万」压过一切；`score_mode` 默认 `multiply`，任一函数为 0 会全盘为 0；`random_score` 不传 `field` 时不可复现（段合并重编号），分页/缓存要用 `seed + field`。

**边界**：分值与 BM25 混在一个 float 里，调参靠试；`min_score` 会强制全量打分，破坏跳读优化；`max_boost` 只封顶函数分，不封顶基础分。

### 6.2 rank_feature / rank_features：为排序而生的数值字段

**结论**：`rank_feature` 把数值特征以专用编码存起来，查询用 `saturation`/`log`/`sigmoid`/`linear` 转成分数，**比 `script_score` 快且可跳读**；它只支持单值正数，不能排序/聚合，精度只有 9 位有效数字。

```json
PUT /products
{"mappings": {"properties": {
  "sales_rank": {"type": "rank_feature"}, "rating_rank": {"type": "rank_feature", "positive_score_impact": true},
  "url_length": {"type": "rank_feature", "positive_score_impact": false}, "topics": {"type": "rank_features"}}}}

GET /products/_search
{"query": {"bool": {"must": [{"match": {"title": "iphone"}}], "should": [
  {"rank_feature": {"field": "sales_rank", "saturation": {"pivot": 100}, "boost": 0.5}},
  {"rank_feature": {"field": "rating_rank", "saturation": {}, "boost": 0.3}},
  {"rank_feature": {"field": "topics.phone", "boost": 0.2}}]}}}
```

| 参数/函数 | 默认/要求 | 说明 |
| --- | --- | --- |
| `positive_score_impact` | `true` | `false` 表示值越大越不相关（如 URL 长度） |
| `boost` | `1.0` | 乘在特征分上 |
| `saturation` | **默认函数** | `S/(S+pivot)`，分数在 (0,1)；`pivot` 省略时用索引内特征的近似几何平均 |
| `log` | 仅正相关 | `log(scaling_factor + S)`，无上界 |
| `sigmoid` | 需 `pivot`、`exponent` | `S^exp/(S^exp+pivot^exp)` |
| `linear` | 空对象 | 直接用索引值（负相关用 `1/S`） |

**边界/代价**：

- **只支持单值、严格正数**；销量为 0 的文档不能直接建 `rank_feature`，要先 `log1p` 并保证 > 0。
- 不能查询、排序、聚合，只能出现在 `rank_feature` 查询里。
- 精度只有 **9 个有效位**，相对误差约 **0.4%**；不要放精确金额、库存。
- 放在 `should` 是**加分**，不是替代 BM25；要「销量优先」需显式调大 boost 或改用 `sort`，但会削弱相关性。
- 负相关特征缺失时 `should` 不加分，反而让「有该特征」的文档占优；官方建议参与查询的文档都有值。

### 6.3 rescore 与 script_score：贵算法只用在少数候选上

**结论**：`rescore` 先用便宜查询召回 top-N，再对 N 条用短语/脚本重排；`script_score` 灵活但逐文档执行，能不用就不用。二者都是「把昂贵计算限制在小窗口」的工具，细节见 [Query DSL 与打分](query-dsl-and-scoring.md) 6.4~6.5。

```json
GET /products/_search
{"query": {"match": {"title": "iphone pro"}}, "rescore": {"window_size": 50,
 "query": {"rescore_query": {"match_phrase": {"title": {"query": "iphone pro", "slop": 2}}},
 "query_weight": 0.7, "rescore_query_weight": 1.2}}}
```

**边界**：rescore 只在分片内重排，一阶召回是天花板；`window_size` 要覆盖 `from + size`，否则翻页漂移；用了字段排序后 rescore 不能改顺序。

### 6.4 query rules：运营可配置的置顶与排除

**结论**：query rules 让运营不改代码就能对「特定 query / 用户属性」置顶或排除文档；它改变的是**结果集合与位置**，不是相关性分数，适合活动、合规、应急，不适合细粒度相关性调优。

**机制**（9.x）：规则集通过 `PUT /_query_rules/{ruleset_id}` 管理，规则 `type: pinned` 或 `exclude`，`criteria` 支持 `exact`、`fuzzy`、`prefix`、`suffix`、`contains`、`lt`/`lte`/`gt`/`gte`、`always`；`actions` 的 `ids` 与 `docs` 二选一（单索引 vs 多索引），**不能同时用**。应用顺序：规则集顺序 → 规则在集合中的顺序 → actions 中文档顺序；同一文档同时命中 pinned 与 exclude 时，**exclude 优先**。

```json
PUT /_query_rules/promo_rules
{"rules": [
 {"rule_id": "pin_new_iphone", "type": "pinned",
  "criteria": [{"type": "contains", "metadata": "query_string", "values": ["iphone 15"]}],
  "actions": {"ids": ["sku_1001", "sku_1002"]}},
 {"rule_id": "hide_recall", "type": "exclude",
  "criteria": [{"type": "exact", "metadata": "query_string", "values": ["iphone 15"]}],
  "actions": {"docs": [{"_index": "products_v1", "_id": "sku_0999"}]}}]}

GET /products/_search
{"retriever": {"rule": {
  "retriever": {"standard": {"query": {"match": {"title": "iphone 15"}}}},
  "match_criteria": {"query_string": "iphone 15", "user_country": "cn"}, "ruleset_ids": ["promo_rules"]}}}
```

**边界/代价**：

- 默认每规则集 **100 条规则**（`xpack.applications.rules.max_rules_per_ruleset` 可调到 1000），一次最多 **10 个规则集**；规则太多会拖慢匹配。
- pinned 文档会**跳过相关性排序**直接置顶，可能把不相关商品放最前；要有审核与效果监控。
- `rule` 查询不能与 reranking 同时用，需要 rerank 时用 `rule` retriever。
- 规则匹配的是 `match_criteria` 元数据，不是文档字段；不要把「类目过滤」误当规则。

> **追问：query rules 和 `pinned` query 的区别？**
> `pinned` query 是 DSL 里硬编码「置顶这些 `_id`」；query rules 把「什么 query 命中什么规则」外置到规则集，运营可改、可按用户属性匹配、可 exclude。前者适合代码内固定逻辑，后者适合频繁变更的运营策略。

### 6.5 LTR：插件、特征、模型与冷启动

**结论**：LTR 用机器学习模型替代手写加权，效果上限更高，但它是**独立插件**，需要离线特征、在线特征一致性、模型部署与回退；截至 2026-11-30，`o19s/elasticsearch-learning-to-rank` 最新预编译版本面向 **ES 9.3.5**，9.5 没有现成包。

**机制**：特征集用模板从文档取特征，通常通过多条 `_msearch`/模板查询批量算分；模型（RankLib、XGBoost、LightGBM 等训练）上传到插件维护的模型存储；查询时用 `sltr` 指定 `model`、`featureset`、`params`，通常作为 `rescore` 的二阶查询，只对 top 100~200 生效。特征分为 query 特征、doc 特征、query-doc 交叉特征，训练数据来自人工标注或点击日志。

| 风险 | 说明 | 缓解 |
| --- | --- | --- |
| 版本 | 插件随 ES 主版本编译，9.5 需自行构建 | 锁定 9.3.x 或预留升级窗口 |
| 特征一致性 | 离线用日志特征、在线用 doc values/脚本，口径不一致效果骤降 | 在线也记录特征快照，复用同一套计算 |
| 冷启动 | 新商品无点击/销量 | 内容特征 + BM25 兜底；探索流量 |
| 延迟 | 每候选多一次特征计算 | 只重排 top N；特征预计算进 doc values |
| 可解释性 | 模型黑盒 | 特征重要度、A/B、人工抽检 |
| 回退 | 模型/插件故障 | 一键切回 BM25 + 业务规则 |

**实践**：LTR 不是从 0 到 1 的第一步。先把召回、同义词、业务规则、评测做扎实，有稳定标注集和点击日志后再上；否则模型学到的只是当前系统的偏差。

> **追问：为什么 LTR 常放在 rescore 阶段？**
> 逐候选算特征很贵，召回阶段候选成千上万算不起；rescore 只对一阶 top N 重排，成本可控。代价是一阶没召回的好文档，LTR 也救不回来。

### 6.6 多路召回的分数不可比

**结论**：BM25、向量相似度、`rank_feature`、业务函数量纲完全不同，**不能直接相加**；要么归一化后加权（不稳定），要么用排名融合（RRF），要么让每一路只负责召回、排序交给统一模型。

| 信号 | 典型范围 | 问题 |
| --- | --- | --- |
| BM25 | 0~几十，随 query/分片变化 | 无上界、分片统计依赖 |
| 余弦相似度 | -1~1 或 0~1 | 与 BM25 不同量纲 |
| `rank_feature` | (0,1)（saturation） | 只是特征分，不是相关性 |
| `function_score` | 任意 | 乘/加后可能压垮基础分 |

RRF 只用排名，避免量纲问题：每个文档的融合分 = Σ `1 / (rank_constant + rank_i)`，`rank_constant` 默认 **60**，越大越平滑。

```json
GET /products/_search
{"retriever": {"rrf": {"rank_constant": 60, "rank_window_size": 50, "retrievers": [
  {"standard": {"query": {"match": {"title": "iphone 15"}}}},
  {"knn": {"field": "title_vec", "query_vector": [0.12, 0.03, 0.91],
    "k": 50, "num_candidates": 200}}]}}}
```

**边界**：归一化（min-max/z-score）依赖每次查询的候选分布，同一文档在不同 query 下不可比，且对异常值敏感；线性加权要大量调参。RRF 简单稳健，但对「某一路明显更可信」不够敏感，可用加权 RRF 或两阶段（RRF 召回 → LTR 重排）。

> **追问：为什么不能把 BM25 分和 cosine 直接相加？**
> BM25 可能是 12.3，cosine 是 0.82；相加后 BM25 完全主导，cosine 只在 BM25 相同时起作用。反过来把 cosine 缩放到 0~100 又会压过 BM25。量纲不统一时，任何固定权重都只在特定 query 分布下成立。

### 6.7 排序治理的分层

把排序拆成四层，每层只做擅长的事、可单独回退：**相关性**（BM25、同义词、短语、字段 boost，变更低）→ **业务**（`function_score`、`rank_feature`、rescore，变更中）→ **运营**（query rules 的 pin/exclude、活动位，变更高）→ **个性化**（LTR、画像，变更低~中）。层数越多排查越难，每层都要有生效日志与开关；运营置顶过多会让相关性层失效，必须限制数量并监控 CTR。

---

## 7. 评测：离线标注、NDCG/MRR、A/B 与搜索日志

### 7.1 离线评测：先有 judgment，才有调优

**结论**：没有标注集的相关性调优都是拍脑袋。离线评测的核心是**query 集合 + 文档相关性分级 + 指标**；query 要按头部/腰部/长尾分层抽样，judgment 要覆盖多个系统的结果（避免只标注当前系统 top 10 的池偏）。

**做法**：query 集取 500~2000 条、按流量分层并覆盖零结果/品牌/型号/长尾；相关性分 0~3 级，不要只标二元；标注池合并多个系统/策略的 top-K 去重，避免只标当前系统导致的池偏；每 query 至少 2~3 人标注并计算一致性；季度全量 + 大改增量更新，防止标注集过期。

### 7.2 指标：NDCG、MRR、Recall@K、MAP

| 指标 | 公式/定义 | 适合 | 局限 |
| --- | --- | --- | --- |
| NDCG@K | `DCG@K = Σ (2^rel_i - 1) / log2(i+1)`，再除以 IDCG@K | 多级相关性、看重头部 | 依赖标注分级与 K |
| MRR | `mean(1 / rank_first_relevant)` | 单答案（导航、问答） | 忽略其余相关文档 |
| Recall@K | 前 K 条相关数 / 全部相关数 | 召回评估 | 需要知道「全部相关」 |
| MAP | 每个相关位置精度的平均，再对 query 平均 | 二元相关性 | 对多级相关性不敏感 |
| Precision@K | 前 K 条相关占比 | 运营位、首屏 | 不关心顺序 |

**边界**：NDCG 对「相关文档没被标注」很敏感——未标注不等于不相关，池偏会系统性低估新策略；MRR 只适合单答案；Recall@K 需要完整 judgment，成本高。离线涨了不代表线上涨，必须 A/B。

### 7.3 线上 A/B 与搜索日志

**结论**：线上实验回答「用户是否更满意」，日志指标回答「哪里出了问题」；两者不能互相替代。A/B 以用户/会话为随机单位，提前算样本量，并设护栏指标。

| 指标 | 定义 | 用途 | 陷阱 |
| --- | --- | --- | --- |
| 零结果率 | 命中 0 条的 query 占比 | 召回/理解问题 | 长尾天然高 |
| CTR@K | 点击 / 曝光 | 排序吸引力 | 位置偏差严重 |
| 首次点击位置 | 第一个点击的 rank | 头部质量 | 受 UI 影响 |
| 改写率 | 同会话内修改 query 的比例 | 用户不满意 | 口语化输入天然高 |
| 放弃率 | 搜索后无点击离开 | 整体满意度 | 受页面其他入口影响 |
| 停留/长点击 | 点击后停留时长 | 结果质量 | 需要前端埋点 |
| 转化率 | 搜索后下单/收藏 | 业务价值 | 周期长、归因难 |

**位置偏差**：用户倾向点前排，CTR 高不代表相关。可用**逆倾向加权（IPS）**（用 `1/曝光概率` 给点击加权）或**互换实验（interleaving）**，后者比 A/B 更敏感。

### 7.4 相关性调优的闭环

闭环是「日志发现 bad case → 按 query 聚类归因（分词/同义词/召回/排序）→ 修复（词典/规则/特征/模型）→ 离线 NDCG/Recall → A/B → 全量监控 → 回到日志」。最大成本是归因与标注，不是改代码；还要保留 holdout 集，防止反复调参过拟合评测集。

> **追问：离线 NDCG 涨 5%，线上 CTR 没变，为什么？**
> 可能：① 评测集不代表线上流量（池偏/分层不对）；② 提升集中在低频 query；③ 线上受 UI、价格、库存影响，排序不是唯一变量；④ CTR 有位置偏差。要拆分层看，并结合零结果率、转化率。

---

## 8. 多租户：过滤、routing、别名与数据泄露防线

### 8.1 三种隔离形态

**结论**：隔离粒度从弱到强是「共享索引 + 强制 filter」→「共享索引 + routing」→「每租户独立索引/别名」；隔离越强，成本越高，运维越复杂。

| 形态 | 做法 | 隔离性 | 成本 | 适用 |
| --- | --- | --- | --- | --- |
| 共享索引 + filter | 每条文档带 `tenant_id`，查询强制 `term` 过滤 | 逻辑隔离，依赖代码正确 | 最低 | 大量小租户、SaaS 标准版 |
| 共享索引 + routing | `_routing = tenant_id`，查询带 `routing` | 同租户落同分片，减少扫描 | 低~中 | 租户数据量中等、查询频繁 |
| 每租户索引/别名 | `tenant_{id}` 独立索引，别名聚合 | 物理隔离，可单独扩容/删除 | 高（分片/集群状态膨胀） | 大客户、合规要求高 |
| 每租户集群 | 独立集群 | 最强 | 最高 | 金融/政企专属部署 |

```json
POST /products/_doc/1?routing=t42
{"tenant_id": "t42", "title": "iPhone 15"}

GET /products/_search
{"query": {"bool": {"filter": [{"term": {"tenant_id": "t42"}}],
  "must": [{"match": {"title": "iphone"}}]}}, "routing": "t42"}
```

### 8.2 租户数据泄露的防线

**结论**：租户隔离不能靠「前端传 tenant_id 然后后端拼 filter」——**tenant 必须来自认证上下文，且在查询构造层强制注入**；补全、聚合、缓存、导出每个出口都要检查。

| 防线 | 做法 | 作用 |
| --- | --- | --- |
| 身份派生 | 从 token/session 取 tenant，拒绝请求体覆盖 | 防止改参数越权 |
| 查询模板强制注入 | 所有查询经统一 builder，自动加 `term` | 防止漏写 |
| 过滤别名 | 每租户一个 filtered alias | 查询漏 filter 时兜底 |
| 文档级安全（DLS） | Security 角色里配 `query` | 平台层兜底 |
| 独立 API Key | 每租户/每服务独立凭证，最小权限 | 限制爆炸半径 |
| 补全隔离 | completion context 或独立补全索引 | 防止建议词泄露 |
| 缓存隔离 | 缓存 key 含 tenant；个性化结果不共享 | 防止跨租户命中 |
| 审计与测试 | 跨租户访问测试、审计日志 | 发现回归 |

```json
POST /_aliases
{"actions": [{"add": {"index": "products_v1", "alias": "products_t42",
  "filter": {"term": {"tenant_id": "t42"}}, "routing": "t42"}}]}

PUT /_security/role/tenant_t42
{"indices": [{"names": ["products_*"], "privileges": ["read"],
  "query": "{\"term\":{\"tenant_id\":\"t42\"}}"}]}
```

**边界/代价**：

- **completion contexts 不是权限**：它只过滤/加权建议，不能阻止恶意请求拿到别的 context 的建议；补全要么按租户独立索引，要么返回后按 `_id` 校验租户。
- **聚合也会泄露**：即使命中文档被过滤，`terms` 聚合仍可能暴露他租户的类目/品牌；确认 filter 在聚合前生效。
- **别名 filter 不能替代查询 filter**：别名可以被绕过（直接访问底层索引），权限要收到索引/角色层。
- 每租户索引会导致分片数爆炸（几百租户 × 3 分片），集群状态与恢复时间上升；小租户应合并。

> **追问：routing 能当租户隔离用吗？**
> 不能。routing 只决定文档落在哪个分片，不提供访问控制；查询不带 routing 仍会打到所有分片。它优化的是「同租户查询只扫一个分片」，隔离仍靠 filter/别名/权限。

---

## 9. 边界清单：堆内存、更新延迟、热更新与缓存冲突

### 9.1 completion 的堆内存

**结论**：completion 索引**整个常驻堆**，带 context 更大；它不是「磁盘索引按需加载」，容量规划要按最坏情况预留。

**机制**：completion 字段用加权 FST 存储，节点启动/分片恢复时加载，查询直接查 FST。官方明确「completion index is entirely heap resident」，并建议补全放单分片索引。

**边界**：堆占用随「输入条数 × 平均长度 × context 数」增长；`max_input_length` 默认 50 只是截断上限，不是内存上限。大量更新会导致 FST 重建/段合并，带来 GC 与延迟抖动；补全索引应与主索引分开部署/扩容。用 `GET _nodes/stats/indices/completion` 看 `size_in_bytes`，按节点堆固定比例设告警。

> **追问：completion 能用 circuit breaker 兜底吗？**
> 不要假设它一定被某个熔断器精确覆盖。官方文档只说明常驻堆，没有「补全专用熔断阈值」的承诺；容量规划以实测 `size_in_bytes` 为准，并在索引设计上限制输入数量/长度/context。

### 9.2 索引更新延迟

**结论**：搜索是近实时，不是实时；默认 `refresh_interval` 为 **1s**（Serverless 为 5s），写入后最多约 1s 才能被搜到，补全/聚合同样受约束。

**机制**：写入先进 translog 与内存 buffer，refresh 生成新 segment 后才对搜索可见；`refresh=wait_for` 可让写请求等到下一次 refresh，但增加写延迟。

**边界**：用户「刚发布商品就搜不到」通常是 refresh 延迟；强一致场景用 `refresh=wait_for` 或写后读主库。大量小 refresh 会产生很多小段，增加合并压力；批量导入时临时调大 `refresh_interval`（如 `30s`）或设 `-1`，导入后恢复。补全索引也遵循 refresh。

### 9.3 同义词/词典热更新的 reindex 需求

| 变更 | 是否要 reindex | 说明 |
| --- | --- | --- |
| 搜索期 `synonym_graph` + `updateable: true` | 否 | reload 搜索分析器即可 |
| 索引期 `synonym` | 是 | 同义词已写进倒排 |
| IK 新增自定义词 | 否（新文档/新查询）；老文档要 reindex 才能被新词切出 | 倒排 term 不会自动重切 |
| 修改 analyzer（换 tokenizer） | 是 | 老文档 token 不变 |
| 修改 `search_analyzer` | 否 | 只影响查询侧 |
| 修改 `max_shingle_size` / 字段类型 | 是 | mapping 不可原地改 |

**边界**：reindex 不是后台无感——它消耗 CPU/IO，可能影响在线查询；大索引要用 slices、限速、别名切换，并考虑增量双写。

### 9.4 LTR 特征在线一致性

**结论**：LTR 最脆弱的环节不是模型，而是**离线训练特征与在线服务特征的口径差异**；同一特征离线用日志字段、在线用 doc values/脚本，任何一处不一致都会让模型失效。

**防线**：在线也记录特征快照（feature logging），离线训练复用同一份计算逻辑；特征版本化，模型与特征集绑定；上线前做离线回放对比；监控特征缺失率、分布漂移，异常时自动回退 BM25；特征尽量用 doc values/预计算字段，避免在线跑重脚本。

### 9.5 个性化与缓存冲突

**结论**：个性化结果**不能进共享缓存**；ES 的 request cache 只对 `size: 0` 的聚合请求生效，shard request cache 默认关闭且 key 不含用户身份，缓存个性化结果会造成跨用户串结果。

**缓存边界**：request cache 默认开但只对 `size: 0` 生效（聚合/count，无文档返回，个性化风险低）；shard request cache 由 `index.requests.cache.enable` 控制、默认 `false`，且 key 不含用户身份；应用层/CDN 缓存适合热门匿名 query，必须按租户/用户分桶，不能缓存带用户态的结果。

**实践**：只缓存与用户无关的召回候选或聚合；个性化排序在缓存之后做；缓存 key 至少含 tenant、归一化 query、分页参数、实验分桶。

> **追问：为什么 request cache 只对 `size: 0` 生效？**
> 它缓存的是分片级查询结果，不包含文档内容与排序后的 top hits；返回文档的请求还要 fetch，缓存命中率低且容易与个性化冲突。聚合/计数才是它的主场景。

---

## 10. 完整案例：电商搜索从 0 到 1

### 10.1 需求与指标

**场景**：中等规模电商，商品 500 万，日搜索 200 万次，租户 200 个（B 端 SaaS），需要中文分词、拼音、补全、纠错、销量/时效排序、运营置顶。

| 指标 | 上线目标（示例） | 监控方式 |
| --- | --- | --- |
| 零结果率 | < 5% | 搜索日志 |
| NDCG@10 | ≥ 0.60（基线 0.52） | 800 条标注集 |
| 补全采纳率 | ≥ 25% | 前端埋点 |
| 搜索 P95 延迟 | < 250ms | APM |
| 跨租户泄露 | 0 | 安全测试 |

### 10.2 Mapping：一套可用的商品索引

```json
PUT /products_v1
{"settings": {"number_of_shards": 6, "number_of_replicas": 1, "refresh_interval": "1s",
 "analysis": {
  "filter": {
   "py_full": {"type": "pinyin", "keep_full_pinyin": true, "keep_joined_full_pinyin": true, "keep_original": true},
   "py_first": {"type": "pinyin", "keep_first_letter": true, "keep_full_pinyin": false, "keep_none_chinese": true},
   "cn_synonyms": {"type": "synonym_graph", "synonyms_path": "analysis/synonyms.txt",
     "updateable": true, "lenient": true}},
  "analyzer": {
   "py_full_analyzer": {"tokenizer": "ik_smart", "filter": ["lowercase", "py_full"]},
   "py_first_analyzer": {"tokenizer": "ik_smart", "filter": ["lowercase", "py_first"]},
   "ik_syn_search": {"tokenizer": "ik_smart", "filter": ["lowercase", "cn_synonyms"]}}}},
 "mappings": {"dynamic": "strict", "properties": {
  "tenant_id": {"type": "keyword"},
  "title": {"type": "text", "analyzer": "ik_max_word", "search_analyzer": "ik_syn_search",
   "fields": {"pinyin": {"type": "text", "analyzer": "py_full_analyzer"},
    "pinyin_prefix": {"type": "text", "analyzer": "py_first_analyzer"},
    "keyword": {"type": "keyword", "ignore_above": 256}}},
  "brand": {"type": "keyword"}, "category": {"type": "keyword"}, "tags": {"type": "keyword"},
  "price": {"type": "scaled_float", "scaling_factor": 100}, "sales": {"type": "integer"},
  "sales_rank": {"type": "rank_feature"}, "rating_rank": {"type": "rank_feature"},
  "created_at": {"type": "date"}, "title_suggest": {"type": "completion", "analyzer": "ik_smart",
   "search_analyzer": "ik_smart", "contexts": [{"name": "category", "type": "category"}]}}},
 "aliases": {"products": {}}}
```

关键点：`sales_rank` 不是 `sales` 本身，写入前做 `log1p(sales)` 并保证 > 0；`title_suggest` 与主字段分开，补全失败不影响搜索；拼音只做召回，`title` 才是高亮字段；`dynamic: strict` 防未知字段污染 mapping。

### 10.3 召回与排序 DSL

```json
GET /products/_search
{"size": 20, "query": {"function_score": {
 "query": {"bool": {
  "filter": [{"term": {"tenant_id": "t42"}}, {"term": {"category": "phone"}},
    {"range": {"price": {"gte": 300000, "lte": 800000}}}],
  "must": [{"multi_match": {"query": "iphone 15", "type": "best_fields", "minimum_should_match": "70%",
    "fields": ["title^3", "brand^2", "title.pinyin^1.2", "title.pinyin_prefix^0.8"]}}],
  "should": [
   {"rank_feature": {"field": "sales_rank", "saturation": {"pivot": 100}, "boost": 0.6}},
   {"rank_feature": {"field": "rating_rank", "saturation": {"pivot": 4.5}, "boost": 0.3}},
   {"term": {"tags": {"value": "in_stock", "boost": 2}}}]}},
 "functions": [{"gauss": {"created_at": {"origin": "now", "scale": "30d", "offset": "7d", "decay": 0.5}}}],
 "score_mode": "multiply", "boost_mode": "multiply", "max_boost": 3}},
 "highlight": {"fields": {"title": {"number_of_fragments": 0}}},
 "suggest": {"title_suggest": {"prefix": "iphone 1", "completion": {
   "field": "title_suggest", "size": 8, "skip_duplicates": true, "contexts": {"category": ["phone"]}}}}}
```

注意：`filter` 里的 `tenant_id` 由查询构造层注入，**不接受前端传参**；`should` 里的 `rank_feature` 是加分项，不改变召回；`minimum_should_match` 只作用于 `must` 的 `multi_match`（有 `must` 时 `should` 只影响分数）。不要在高亮里列 `title.pinyin`，原因见 5.4。

### 10.4 补全与纠错请求

补全单独走轻量请求（可与主搜索并行）：

```json
POST /products/_search
{"suggest": {"s": {"prefix": "pingguo", "completion": {"field": "title_suggest", "size": 6,
  "skip_duplicates": true, "fuzzy": {"fuzziness": "AUTO", "prefix_length": 2},
  "contexts": {"category": ["phone"]}}}}}
```

纠错只在主搜索零结果或低结果时触发：

```json
POST /products/_search
{"size": 0, "query": {"match": {"title": "iphon 15"}},
 "suggest": {"correction": {"text": "iphon 15", "phrase": {"field": "title.trigram", "max_errors": 1,
  "direct_generator": [{"field": "title", "suggest_mode": "always"}],
  "collate": {"query": {"source": {"match_phrase": {"title": {"query": "{{suggestion}}"}}}}, "prune": true}}}}}
```

### 10.5 评测与上线步骤

上线顺序：① 基线（`match` + BM25）跑 800 条标注集，记录 NDCG@10、零结果率、P95；② 加 IK/同义词/拼音/`minimum_should_match`，看 Recall@100 与零结果率；③ 加 `rank_feature`、时间衰减、库存 boost，看 NDCG@10 与 CTR；④ 补全/纠错/高亮/query rules，看补全采纳率与首次点击位置；⑤ A/B 7~14 天（用户级分流，主指标显著且护栏不退化）→ 灰度 10%/50%/100%。

### 10.6 演进路线

0→1：单索引 + IK + 同义词 + BM25 + 业务 boost + completion；1→2：拼音、纠错、query rules、评测集、零结果监控；2→3：向量召回 + RRF、LTR/重排、个性化、租户隔离升级；3→4：语义检索、query 理解模型、端到端评估。每一步都要能回退，向量/LTR 上线后必须保留纯 BM25 降级路径。

---

## 11. 高频追问集

1. **搜索链路分几层？** 理解 → 召回 → 排序 → 展示 → 反馈；召回定上限，排序定顺序，展示定感知。
2. **为什么 query 理解最重要？** 召回集里没有对的文档，排序无法补救；零结果与改写日志是第一现场。
3. **`ik_smart` 和 `ik_max_word` 怎么选？** 索引期常用 `ik_max_word` 提召回，搜索期常用 `ik_smart` 降噪；二者不是子集，必须 `_analyze` 验证。
4. **IK 热更新后老文档为什么没变？** 倒排存写入时的 term；热更新只影响新文档与新查询，老文档要 reindex。
5. **同义词放索引期还是搜索期？** 优先搜索期 `synonym_graph` + `updateable: true`；索引期改一次要 reindex 一次。
6. **`synonym_graph` 为什么不能用于索引？** 它产生图 token 流，索引分析器不支持；索引期用 `synonym`。
7. **reload 之后同义词没生效？** 字段必须有 `search_analyzer` 指向带同义词的 analyzer；`analyzer` 不会被 reload 覆盖。
8. **拼音字段能高亮吗？** 默认 `ignore_pinyin_offset: true` 破坏 offset，不建议；拼音只做召回。
9. **completion 为什么快？** 加权 FST 前缀查找；代价是常驻堆、单分片最佳。
10. **`skip_duplicates` 能跨分片去重吗？** 官方只承诺过滤重复建议，未承诺跨分片全局去重；跨分片重复要在协调层再按文本处理。
11. **edge_ngram 默认 gram？** `min_gram` 1、`max_gram` 2，官方说几乎没用；`index.max_ngram_diff` 默认 1。
12. **`search_as_you_type` 生成哪些子字段？** `_2gram`、`_3gram`、`_index_prefix`（默认 `max_shingle_size` 3，范围 2~4）。
13. **term suggester 默认模式？** `missing`；`max_edits` 2、`prefix_length` 1、`min_word_length` 4。
14. **phrase suggester 的 `collate` 有什么用？** 把候选拿去做真实查询，剪掉搜不到的建议；只在本分片执行，`prune` 默认 false。
15. **三种 highlighter 怎么选？** 默认 `unified`；短文本/简单查询 `plain`；大字段/跨字段 `fvh`（需 term vector，不支持 span）。
16. **`require_field_match` 默认值？** `true`；多字段高亮设 `false`，同一字段多分析形态用 `matched_fields`（unified/fvh）。
17. **`rank_feature` 的限制？** 单值、严格正数、9 位有效精度（约 0.4% 误差）、不能排序/聚合；默认 `saturation`。
18. **LTR 是内置的吗？** 不是，是插件；最新预编译面向 9.3.5，9.5 需自行构建。
19. **query rules 怎么置顶？** 规则集 `type: pinned` + `actions.ids/docs`；exclude 优先于 pinned；`rule` 在 8.15 起替代 `rule_query`。
20. **多租户怎么防泄露？** tenant 从认证派生、查询构造层强制 filter、过滤别名、DLS、独立 API Key；补全/聚合/缓存逐个检查。

---

## 12. 参考资料

官方文档（Elastic 9.5 / 9.x 文档站，2026-11 核验）：

- Search suggesters（completion / term / phrase，含 `skip_duplicates`、fuzzy、contexts）：<https://www.elastic.co/docs/reference/elasticsearch/rest-apis/search-suggesters>；Completion field 参数：<https://www.elastic.co/docs/reference/elasticsearch/mapping-reference/completion>
- `search_as_you_type`（子字段、`max_shingle_size`、`bool_prefix`）：<https://www.elastic.co/docs/reference/elasticsearch/mapping-reference/search-as-you-type>；`edge_ngram` tokenizer：<https://www.elastic.co/docs/reference/text-analysis/analysis-edgengram-tokenizer>
- `synonym_graph`（`updateable`、`synonyms_set`、9.5 规则上限）：<https://www.elastic.co/docs/reference/text-analysis/analysis-synonym-graph-tokenfilter>；`refresh_interval`：<https://www.elastic.co/docs/reference/elasticsearch/index-settings/index-modules>
- Highlighting（三种 highlighter、`matched_fields`、offset 策略）：<https://www.elastic.co/docs/reference/elasticsearch/rest-apis/highlighting>；Highlighting settings（`fragment_size`、`require_field_match`、`phrase_limit`）：<https://www.elastic.co/docs/reference/elasticsearch/rest-apis/highlighting-settings>
- `rank_feature` mapping：<https://www.elastic.co/docs/reference/elasticsearch/mapping-reference/rank-feature>；`rank_feature` query（saturation/log/sigmoid/linear、pivot）：<https://www.elastic.co/docs/reference/query-languages/query-dsl/query-dsl-rank-feature-query>
- Query rules（规则集、criteria、pinned/exclude）：<https://www.elastic.co/docs/reference/elasticsearch/rest-apis/searching-with-query-rules>；`rule` query（8.15 起替代 `rule_query`）：<https://www.elastic.co/docs/reference/query-languages/query-dsl/query-dsl-rule-query>

第三方插件（非 ES 内置，版本需与 ES 主版本对齐）：

- IK 分词：<https://github.com/infinilabs/analysis-ik>（`IKAnalyzer.cfg.xml`、`ext_dict`、`remote_ext_dict`、`Last-Modified`/`ETag`）
- 拼音：<https://github.com/infinilabs/analysis-pinyin>（`keep_first_letter`、`keep_full_pinyin`、`ignore_pinyin_offset` 等默认值）
- LTR：<https://github.com/o19s/elasticsearch-learning-to-rank>（截至 2026-11-30 最新预编译版本面向 ES 9.3.5，9.5 需自行构建）

源码锚点（elastic/elasticsearch `main` 分支，2026-11-30 核对；行号会漂移，按类名/方法名检索）：

- `server/src/main/java/org/elasticsearch/index/mapper/CompletionFieldMapper.java`：`DEFAULT_MAX_INPUT_LENGTH = 50`、`COMPLETION_CONTEXTS_LIMIT = 10`、默认 `simple` analyzer、`preserve_separators`/`preserve_position_increments` 默认 `true`、Javadoc 说明 weighted FST
- `server/src/main/java/org/elasticsearch/search/suggest/SuggestPhase.java`：`execute(SearchContext)`，遍历 `SuggestionContext` 调 `Suggester#execute`，超时按 `allowPartialSearchResults` 处理
- `server/src/main/java/org/elasticsearch/search/suggest/completion/CompletionSuggester.java`：completion 查询入口（FST 查找与 fetch 两阶段）
- `server/src/main/java/org/elasticsearch/search/suggest/phrase/PhraseSuggester.java`：phrase 候选、`collate` 与平滑模型
- Lucene `org.apache.lucene.search.spell.DirectSpellChecker`：term/`direct_generator` 的编辑距离与候选检查（ES 侧 `DirectCandidateGenerator` 包装）
- Lucene `org.apache.lucene.search.uhighlight.UnifiedHighlighter`：unified highlighter 的 Lucene 实现；ES 侧入口为 `DefaultHighlighter` / `HighlightPhase`（`search/fetch/subphase/highlight` 包，9.x 已无名为 `UnifiedHighlighter` 的 ES 类）
- `RankFeatureQueryBuilder`、`QueryRuleset`：9.x 源码模块经过重构，包路径可能随版本变化，按类名检索；不要依赖固定行号

口径说明：completion 的 `skip_duplicates` 官方未承诺跨分片全局去重，本文按「官方过滤重复建议 + 协调层兜底」表述；IK 远程词典轮询周期 README 未给默认值，文中不写具体秒数；`search_as_you_type` 的 `max_shingle_size` 默认 3、范围 2~4 来自 9.5 文档；高亮默认值来自 `highlighting-settings` 页；LTR 版本状态来自 GitHub Releases（2026-11-30 查询）。

---

## 附：一页速记

1. **五层链路**：理解 → 召回 → 排序 → 展示 → 反馈；召回定上限，排序定顺序，展示定感知。
2. **延迟预算**：补全 50~100ms、搜索 150~250ms、重排 +30~80ms；补全独立超时、独立降级。
3. **IK 是插件**：`ik_smart` 粗、`ik_max_word` 细，二者不是子集；词典热更新只影响新文档/新查询，老文档要 reindex。
4. **同义词优先搜索期**：`synonym_graph` + `updateable: true` + `_reload_search_analyzers`；索引期 `synonym` 要 reindex。
5. **`synonym_graph` 只能做搜索分析器**：图 token 流、同位置多 token；`ngram`/`word_delimiter_graph` 不能串在它前面。
6. **拼音是多字段**：全拼、首字母分开建；默认 `ignore_pinyin_offset: true`，拼音不可高亮。
7. **completion = 加权 FST**：前缀最快、常驻堆、单分片最佳；`max_input_length` 50、context 上限 10、`skip_duplicates` 默认 false。
8. **edge_ngram 默认 1/2 几乎没用**：`index.max_ngram_diff` 默认 1；索引膨胀随 `max_gram` 线性增长。
9. **`search_as_you_type`**：自动生成 `_2gram`/`_3gram`/`_index_prefix`，默认 `max_shingle_size` 3；`multi_match` + `bool_prefix`。
10. **term suggester**：`suggest_mode` 默认 `missing`，`max_edits` 2、`prefix_length` 1、`min_word_length` 4；不校验结果。
11. **phrase suggester**：`max_errors` 1.0、`confidence` 1.0；`collate` + `prune` 剪掉搜不到的建议，只在本分片执行。
12. **高亮默认 unified**：`fragment_size` 100、`number_of_fragments` 5、`require_field_match` true；`phrase_limit` 256（fvh）。
13. **`rank_feature`**：单值正数、9 位精度、不能排序/聚合；默认 `saturation`，`pivot` 省略用几何平均。
14. **LTR 是插件**：最新预编译面向 9.3.5，9.5 需自建；特征在线一致性比模型更关键。
15. **query rules**：pinned/exclude，`ids`/`docs` 二选一，exclude 优先；`rule` 在 8.15 起替代 `rule_query`。
16. **多路召回不可直接加**：BM25/余弦/特征分量纲不同；用 RRF（`rank_constant` 60）或两阶段重排。
17. **评测闭环**：标注集（分层、多系统池）→ NDCG/MRR/Recall → A/B（用户级分流）→ 日志（零结果/CTR/改写）。
18. **多租户与边界**：tenant 来自认证、查询构造层强制 filter、过滤别名、DLS；completion contexts 不是权限。completion 常驻堆、refresh 默认 1s、索引期词典变更要 reindex；个性化结果不进共享缓存。

**一句话**：搜索应用工程的核心不是「用哪个高级功能」，而是**把每一层的默认值、内存/延迟账本和失败模式讲清楚，并用评测集与日志证明每一次排序/补全/纠错的改动真的让用户更满意**。

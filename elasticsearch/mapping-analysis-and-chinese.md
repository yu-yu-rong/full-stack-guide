# Mapping、分词与中文搜索建模

> 一句话概括：Elasticsearch 的搜索效果，八成在写入之前就决定了——**mapping 决定字段以什么类型、什么结构落进 Lucene，分析器决定文本被切成哪些 term，两者都写死在不可变的索引文件里**；中文搜索的工程问题，本质都是在「词典、切分粒度、同义词、拼音、对象结构」之间做取舍，并为每次取舍准备好重建索引的路径。

预计阅读时间：大约 95 分钟

所属主题：[Elasticsearch 常见面试题总结](summary.md)

版本基线：本文以 **Elasticsearch 9.5**（2026-11-23 补丁 **9.5.7**）为基线，9.6 已在 Elastic Cloud Serverless 上线，自管集群仍以 9.5.x 为稳定线。9.0（2025-04）起底层升级到 **Lucene 10 + JDK 21**，mapping types 早在 8.0 移除；9.0 起 `_source` 可通过索引设置 `index.mapping.source.mode` 选择 `synthetic`；9.5 的 **Columnar Mode** 仍是技术预览（本文只在边界一节提一句）。IK、拼音均为**第三方插件**（`medcl/elasticsearch-analysis-ik`、`medcl/elasticsearch-analysis-pinyin`，现由 INFINI Labs 维护、仓库迁至 `infinilabs/analysis-ik` 与 `infinilabs/analysis-pinyin`），版本必须与 ES 主版本严格对齐，不是官方内置能力。

---

## 0. 阅读路线

### 0.1 四类读者

| 读者 | 建议阅读 | 关注点 |
| --- | --- | --- |
| 初级 / 刚接搜索需求 | 1.1、2.1~2.3、3.1、4.1~4.3、5.1~5.3、6.1、11 的前 8 题 | mapping 与关系表的区别、字符串为什么默认 text+keyword、term 为什么查不到、中文为什么被按字切开 |
| 中级 / 日常开发 | 全部，重点 2.4、4.4~4.5、5.4~5.8、6.2~6.8、7.1~7.2、9.2~9.3 | 动态模板、normalizer、多字段、索引/搜索分析器、IK 热更新、nested 查询、别名重建 |
| 高级 / 准备深挖 | 1.3、2.2、4.3、5.5、7.2~7.4、8、9.1、10 | `_source` 与 synthetic、`ignore_above` 真实默认值、同义词图、nested 物理模型、mapping 爆炸、不可变索引 |
| 选型 / 架构 | 3.1、6.8、7.5、8.3、9.4~9.6、10.5 | 类型选型、对象建模取舍、模板与 data stream、零停机重建、Columnar Mode 成熟度 |

### 0.2 目录

1. Mapping 是什么：一份「不可变的文档模型」
2. 动态映射：推断规则、`dynamic` 四档与动态模板
3. 字段类型地图：类型 → 用途 → 不能做什么
4. text vs keyword：分析、原样与多字段
5. 分析器：三件套、IK、同义词与拼音
6. 中文搜索建模：从按字切分到一套可用的 mapping
7. 对象与数组：object、nested、flattened、join
8. mapping 爆炸：默认上限、真实代价与防御
9. 演进与零停机重建：别名、`_reindex`、模板与 data stream
10. 边界清单：nested、基数、fielddata 与分析器变更
11. 高频追问集
12. 参考资料
附：一页速记

---

## 1. Mapping 是什么：一份「不可变的文档模型」

### 1.1 与关系型 schema 的差异

**结论**：mapping 是「每个字段叫什么、什么类型、怎么分析、是否索引/存储」的声明，但它是**索引级、可增量、类型不可变**的——和关系库 `ALTER TABLE` 的心智完全不同。

| 维度 | 关系型 schema | Elasticsearch mapping |
| --- | --- | --- |
| 定义方式 | 建表时静态定义，改要走 DDL | 可显式定义，也可由第一条文档**动态推断** |
| 加字段 | `ALTER TABLE ADD COLUMN`，可带默认值 | `PUT _mapping` 增量加字段；旧文档该字段为空，除非 reindex |
| 改字段类型 | `ALTER COLUMN TYPE`，多数数据库可重建 | **不允许**（少数参数可改，类型本身不行），只能新索引 + reindex |
| 约束能力 | 主键、外键、唯一、CHECK、NOT NULL | 只有字段集合约束（`dynamic: strict`）与类型强制（`coerce`），**没有外键、唯一约束、事务** |
| 关联 | JOIN | 没有真正 JOIN；`join` 字段与 `nested` 都是写入时预关联的模拟 |
| 稀疏字段 | 列固定，空值占位 | 每条文档可有不同字段；但字段一旦进 mapping 就永久存在 |

**机制**：mapping 落在索引 metadata 里，`MapperService` 为每个字段建一个 `Mapper`（`KeywordFieldMapper`、`TextFieldMapper`、`NestedObjectMapper` 等），`DocumentMapper#parse` 把一条 JSON 按这些 Mapper 解析成 Lucene 文档。字段类型决定底层编码：`text` 走倒排 postings，数值/日期走 BKD points 与列式 `doc_values`，`keyword` 走 SortedSetDocValues。Lucene 段写完即不可变，**没有「把已有 term 按另一种类型就地重编码」的操作**——这是类型不能改的物理原因，第 9 章展开。

**边界/代价**：

- mapping **不是 schema 校验器**。`dynamic: strict` 只拒绝未声明的字段名，不校验值域；类型不匹配靠 `coerce`（默认 `true`，字符串 `"123"` 会转数字）或 `ignore_malformed`（默认 `false`，直接拒文档）处理。
- 字段一旦写入 mapping 就占坑：后续文档不再带它，它仍计入字段上限、仍占 cluster state；废弃只能重建索引。
- 没有唯一约束：去重只能靠 `_id` 覆盖写或应用层/`terms` 聚合。

**实践/追问**：

> **追问：mapping 能不能像 MySQL 一样加个字段就给历史数据补上？**
> 不能。`PUT _mapping` 只改「未来文档怎么解析」，历史文档的倒排里没有新字段的 term；要让老数据可搜必须 `_reindex`。所以核心索引的正确姿势是：**显式 mapping + index template 管住新建索引 + 用 `flattened` 兜住未知键**，而不是上线后频繁改 mapping。

### 1.2 mapping 的组成与三个来源

```json
{
  "dynamic": "strict",
  "date_detection": false,
  "properties": {
    "title": { "type": "text", "analyzer": "ik_max_word" },
    "sku":   { "type": "keyword" }
  },
  "runtime": {
    "price_with_tax": { "type": "double", "script": { "source": "emit(doc['price'].value * 1.13)" } }
  }
}
```

| 来源 | 作用范围 | 典型用途 |
| --- | --- | --- |
| 显式 mapping | 单索引 | 核心业务字段，类型/分析器必须精确可控 |
| 动态推断 | 单条新字段 | 日志、探索性数据、第三方 JSON |
| 动态模板 | 匹配到的动态字段 | 按字段名/类型批量套规则，如 `*_id` → keyword |
| index / component template | 新建索引 | 统一 settings + mappings + alias，避免每个索引手写 |

优先级上显式 mapping 永远压过动态推断；动态模板只作用于动态新增字段，不会回头修正已显式声明的字段。模板体系见 9.4。

### 1.3 `_source`：比 mapping 更容易被忽视的一半

**结论**：`_source` 保存写入时的原始 JSON，是 `GET`、`update`、`_reindex`、脚本、部分高亮的**主要数据源**（向量字段是例外，见下）；关掉它换来存储，失去的是「可重建性」。

**机制**：

- 默认 `"_source": { "enabled": true }`，原文压缩后存在独立段文件中，命中后按需加载。
- `_source.includes` / `excludes` 可在写入时裁剪字段，减少存储，但裁掉的字段**永远拿不回来**。
- 9.0 起 `index.mapping.source.mode: synthetic` 可不存原文，检索时用 `doc_values`/stored fields 重建；代价是重建有额外延迟、数组结构被规整（`[{"a":1},{"a":2}]` → `{"a":[1,2]}`），且官方文档标注 synthetic `_source` **需要相应订阅**。默认仍是 `stored`。
- 9.5 的 Columnar Mode 还提供 `columnar_stored` 源模式（Preview），不要在生产押注。
- 9.2 起 `index.mapping.exclude_source_vectors` 默认开启，`dense_vector`/`sparse_vector`/`rank_vectors` 的向量不再写入磁盘上的 `_source`；但 `reindex`/`update`/recovery 会自动 rehydrate，不会丢。只有需要保留原始 double 精度时，才需在建索引时关闭该设置或从上游重灌。

**边界**：`_source.enabled: false` 后 `reindex`、`update`、`update_by_query` 的脚本都拿不到原值，只有 `stored` 字段能取——这是「省 30% 存储、换来不可迁移」的典型交易。synthetic source 对 `ignore_malformed`/`ignore_above` 丢弃的值需要额外存储，字段顺序与数组形态也会变，依赖原文的脚本要改用 `field('a.b').get(null)` 这类访问方式。

> **追问：为什么说「保留 `_source` 是给未来留退路」？**
> 因为 reindex 通常只能从 `_source` 读（9.2+ 被排除的向量会自动 rehydrate，是例外）。分析器升级、字段类型改错、同义词重做，所有重建方案的前提都是原文还在。除非字段是纯指标且可上游重放，否则不要关 `_source`。

### 1.4 metadata 字段：谁还在、谁已经没了

| 元字段 | 状态（9.5） | 说明 |
| --- | --- | --- |
| `_id` | 保留 | 文档唯一标识；默认路由 `hash(_id) % 分片数` |
| `_index` | 保留 | 所属索引，查询/聚合可用 |
| `_routing` | 保留 | 自定义路由值，父子文档同分片的前提 |
| `_source` | 保留（可配置） | 原始 JSON，见 1.3 |
| `_ignored` | 保留 | 因 `ignore_malformed`、字段超限等被跳过的字段名 |
| `_type` | **8.0 移除** | 7.x 的 mapping type 遗留；8.0 起一个索引只有一种文档结构 |
| `_all` | **6.0 废弃、7.0 移除** | 把所有字段文本拼成一个大字段；6.0 起废弃且不可新启用，7.0 移除，由 `query_string` 的 all-fields 模式替代 |

**机制**：`_all` 的移除是「索引体积换查询便利」的取舍——它让每个字段的文本多存一份倒排，且无法按字段调分析器；替代方案是显式 `copy_to` 一个 `search_field`，字段集合可控、分析器可调。`copy_to` 只在写入时复制 token，不保留原文。

> **追问：面试官说「`_all` 是 8.0 删的」，要不要纠正？**
> 要。`_all` 是 **7.0 移除**（6.0 废弃且不可新启用），`_type` 是 8.0 移除。分清这两个时间点，能立刻区分「背过博客」和「读过迁移文档」。

---

## 2. 动态映射：方便与失控只隔一条文档

### 2.1 JSON 类型推断规则

**结论**：不开显式 mapping 时，ES 只对少数 JSON 类型做推断：字符串默认 `text` + `.keyword` 子字段，数字区分 `long`/`float`，布尔 `boolean`，像日期的字符串变 `date`，对象变 `object`，数组看第一个非 `null` 元素。

| JSON 值 | `dynamic: true` 推断 | `dynamic: runtime` 推断 |
| --- | --- | --- |
| `null` | 不加字段 | 不加字段 |
| `true` / `false` | `boolean` | `boolean` |
| 整数 | `long` | `long` |
| 小数 | `float` | `double` |
| `object` | `object`（递归推断子字段） | **不加字段** |
| 数组 | 看第一个非 `null` 元素 | 同左 |
| 能通过日期探测的字符串 | `date` | `date` |
| 能通过数字探测的字符串 | `float` 或 `long` | `double` 或 `long` |
| 其他字符串 | `text` + `.keyword` 子字段 | `keyword` |

两个容易忽略的点：`dynamic: runtime` 下字符串**不会**变成 `text` 而是 `keyword`，且不建索引、查询时从 `_source` 现算；数组类型只看第一个非 `null` 元素，`[1, "2"]` 按 `long` 建，后续写入 `"abc"` 直接报解析错误。

### 2.2 日期探测与数字探测

**结论**：`date_detection` 默认**开启**，默认格式是 `strict_date_optional_time` 与 `yyyy/MM/dd HH:mm:ss Z||yyyy/MM/dd Z`；`numeric_detection` 默认**关闭**。

```json
PUT logs-default
{ "mappings": {
    "date_detection": true,
    "dynamic_date_formats": ["strict_date_optional_time", "yyyy/MM/dd HH:mm:ss Z||yyyy/MM/dd Z"],
    "numeric_detection": false } }
```

**机制**：动态映射按 `dynamic_date_formats` 顺序尝试解析，命中第一个就建 `date` 字段并**把该格式写进 mapping**；之后同一字段再来别的格式，要么被 `format` 接受，要么报错。`numeric_detection` 打开后，`"123"` 变 `long`、`"1.5"` 变 `float`。

**边界**：误判是常态——ISBN、订单号、身份证号是纯数字字符串，开 `numeric_detection` 会被建成 `long`，前导零丢失、范围语义也变；`"2026-11-30"` 这种业务编号会被建成 `date`，之后写入 `"2026-11-31"` 直接拒文档。关闭 `date_detection` 后日期字符串变 `text`，范围查询/排序全部失效。**探测是双刃剑，核心字段一律显式声明。**

> **追问：日志索引要不要开 `numeric_detection`？**
> 一般不开。日志里大量「看起来像数字」的 ID、耗时、状态码混在字符串里，自动转数值既丢精度又改变查询语义；需要数值聚合的字段用显式 mapping 或 ingest pipeline 的 `convert` 处理器，把「推断」变成「声明」。

### 2.3 `dynamic` 四档：true / runtime / false / strict

| 取值 | 新字段进 mapping | 可搜索 | `_source` 里还在 | 新字段出现时 |
| --- | --- | --- | --- | --- |
| `true`（默认） | 是 | 是 | 是 | 自动加字段 |
| `runtime` | 是（runtime field） | 是，但查询时现算、不建索引 | 是 | 加 runtime 字段；对象类型不加 |
| `false` | 否 | **否** | 是（非 columnar） | 忽略，字段不可搜、`exists` 查不到 |
| `strict` | 否 | — | — | **抛异常，整条文档被拒** |

**机制**：`dynamic` 是对象级参数，内层对象默认继承外层；`strict` 的检查发生在解析阶段，报 `strict_dynamic_mapping_exception`。`false` 与 `strict` 的区别是「容忍未知字段」还是「拒绝未知字段」，不是「索引不索引」。

**边界**：`dynamic: false` 最隐蔽的坑是字段没进 mapping 但 `_source` 里有；之后想补 mapping，**必须 reindex** 才能让老文档可搜。它适合「明确知道这批字段永远不会搜」的场景。`strict` 适合字段集合完全可控的核心索引（商品、订单），不适合日志/第三方回调。columnar 模式下 `dynamic: false` 的新字段**连 `_source` 都不保留**，直接丢失。

> **追问：三类索引怎么配 `dynamic`？**
> 核心业务索引用 `strict` + 完整显式 mapping；半结构化业务（商品扩展属性）用 `false` 或 `flattened`；日志/采集类用 `true` + 总量上限 + `ignore_dynamic_beyond_limit: true` 兜底。不要全集群一个默认值。

### 2.4 动态模板：把「推断」变成「规则」

**结论**：动态模板是「按字段名/JSON 类型匹配，命中后套用指定 mapping」的规则集；它只作用于动态新增字段，是控制 `text`/`keyword`、日期格式、分析器的第一道闸门。

```json
PUT _index_template/app-logs
{
  "index_patterns": ["app-logs-*"],
  "template": {
    "mappings": {
      "dynamic_templates": [
        { "ids_as_keyword": { "match": "*_id", "match_mapping_type": "string",
            "mapping": { "type": "keyword", "ignore_above": 256 } } },
        { "labels_as_flattened": { "path_match": "labels.*", "mapping": { "type": "keyword" } } },
        { "default_strings": { "match_mapping_type": "string",
            "mapping": { "type": "text", "analyzer": "ik_max_word" } } }
      ]
    }
  }
}
```

| 参数 | 作用 |
| --- | --- |
| `match_mapping_type` | 按 JSON 推断出的类型匹配（`string`、`long`、`double`、`boolean`、`date`、`object` 等） |
| `match` / `unmatch` | 按字段名通配匹配 / 排除 |
| `path_match` / `path_unmatch` | 按完整路径（如 `labels.*`）匹配 |
| `match_pattern: regex` | 把 `match` 从通配改成正则 |
| `mapping` / `runtime` | 命中后套用的字段定义或 runtime 字段 |

**机制**：模板按声明顺序检查，**第一个命中的生效**；因此「特殊规则放前面、兜底规则放最后」是硬约定。`match_mapping_type` 看到的是**推断后的类型**——日期样子的字符串在这里是 `date`，不会被 `match_mapping_type: string` 命中，这是最常见的「模板为什么不生效」。

**边界**：动态模板不能修正已存在字段；改模板只影响新索引/新字段，老索引要重建。模板里的 `analyzer` 引用的分析器必须已在 settings 里定义，否则新索引创建失败。

> **追问：为什么给 `*_id` 设 `match_mapping_type: string` 经常不生效？**
> 因为 `20261130` 先被推断成 `long`、`2026-11-30` 被推断成 `date`，根本走不到 `string` 分支。要么从源头关掉 `numeric_detection`/`date_detection`，要么只用 `match` 按字段名匹配、不限制 JSON 类型。

---

## 3. 字段类型地图：类型 → 用途 → 不能做什么

### 3.1 一张表看懂选型

| 类型 | 典型用途 | 关键能力 | 不能做什么 / 代价 |
| --- | --- | --- | --- |
| `text` | 正文、标题 | 分析后建倒排，`match`/`match_phrase`/高亮 | **不能**排序/聚合（无 doc_values）、不能精确等值；term 只匹配单个 token |
| `keyword` | ID、状态、标签、邮箱 | 精确 `term`、排序、聚合、`doc_values` | 不分词，长文本全文检索差；高基数排序/聚合吃内存 |
| `long`/`integer`/`short`/`byte` | 计数、年龄、状态码 | 范围查询、排序、聚合 | 不做全文检索；超范围报错；`coerce` 截断小数 |
| `double`/`float`/`half_float`/`scaled_float` | 价格、评分 | 数值范围/聚合 | 浮点精度问题；金额用 `scaled_float` 或整数分 |
| `unsigned_long` | 超过 2^63-1 的 ID | 大整数范围查询 | 生态支持不如 `long` 普遍 |
| `date` | 时间点 | 毫秒精度、日期数学、时区解析 | 需要 `format` 兼容多种写法 |
| `date_nanos` | 高精度事件时间 | 纳秒精度、排序/聚合 | 查询日期数学按毫秒精度；范围约 1677~2262 年 |
| `boolean` | 布尔标记 | 过滤、聚合 | 不做全文检索 |
| `ip` | IP 地址 | IPv4/IPv6、CIDR 查询 | 不能当前缀字符串搜 |
| `geo_point` | 经纬度点 | 距离排序、`geo_distance`、`geo_bounding_box` | 多边形用 `geo_shape` |
| `geo_shape` | 行政区、配送范围 | 相交/包含/距离等空间关系 | 索引与查询都更重 |
| `object` | 普通嵌套 JSON | 子字段独立查询 | **数组被扁平化**，无法保证同一对象内字段同时成立 |
| `nested` | 对象数组，需对象内独立性 | `nested` 查询/聚合、`inner_hits` | 每对象独立 Lucene 文档；更新整块、查询更贵、有上限 |
| `flattened` | 键不固定的标签/属性 | 一个字段兜住任意 key，防 mapping 爆炸 | 所有值按字符串处理；无真正数值范围；**不支持高亮** |
| `join` | 父子文档（1:N） | `has_child`/`has_parent` | 一个索引只能一个 join 字段；父子同分片；查询开销大 |
| `alias` | 字段重命名/兼容旧名 | 查询时指向另一字段，零存储 | 只读、不能写入、不能链式指向 alias、不出现在 `_source` |
| `completion` | 自动补全 | FST 前缀补全，低延迟 | 只适合前缀补全；`max_input_length` 默认 50；内存常驻 |
| `search_as_you_type` | 边输边搜 | 2~3 gram，支持中间词匹配 | 索引膨胀明显 |
| `dense_vector` | 语义向量 kNN | 维度、相似度、量化 | 维度/内存成本高，不是全文检索替代品 |
| `semantic_text` | 托管语义检索 | 写入/查询时自动生成向量并分块 | 依赖推理服务；可解释性弱；不能替代精确匹配 |

### 3.2 五组最容易混的类型

**① `object` / `nested` / `flattened` / `join`**

| 维度 | `object` | `nested` | `flattened` | `join` |
| --- | --- | --- | --- | --- |
| 物理结构 | 子字段平铺进父文档 | 每个对象独立 Lucene 文档 | 所有 key 变成一个字段的 term | 父子文档同分片、用 join key 关联 |
| 对象内独立性 | 无（交叉匹配） | 有 | 无（key 可区分） | 有（父子语义） |
| 查询成本 | 最低 | 高（block join） | 低~中 | 高（global ordinals） |
| 更新成本 | 整条文档 | 整条文档（含所有 nested 对象） | 整条文档 | 单文档 |
| 适用 | 固定结构、无数组 | 少量对象数组、需独立过滤 | 键未知/极多、只需关键词过滤 | 1:N 且子文档远多于父文档 |

**② `alias`**：查询层的软链接，不占存储、不进 `_source`，适合「字段改名但不想让老代码挂」；不能写入，不能链式指向另一个 alias，`doc_values`/`analyzer` 等参数跟随目标字段。

**③ 其余三组**：`completion` 是 FST 前缀补全（内存换延迟），`search_as_you_type` 用 2~3 gram 支持词中间命中（索引更大），两者都不能替代 `text`；`date` 毫秒精度、生态最全，`date_nanos` 纳秒精度但日期数学按毫秒、范围到 2262 年；`dense_vector` 是自己写向量，`semantic_text`（8.15 技术预览、9.0 GA）是 ES 调模型分块生成向量，后者解决语义召回，不解决精确过滤/聚合/排序。

### 3.3 选型流程

选型可以按这条路径判断：先问「是否全文检索」——是则 `text` + 分析器（需要排序/聚合再加 keyword 子字段）；否则问「是否精确等值/排序/聚合」——是则按值是字符串还是数值/日期分别选 `keyword` 或数值类型；都不是，再看是不是「对象数组且需要对象内独立」（`nested`）、「键不固定且只需关键词过滤」（`flattened`），最后才落到 `object`。

真实建模往往是组合：`title` 是 `text` + `keyword` 子字段，`price` 是 `scaled_float` + 展示串，`attrs` 是 `flattened` + 少量提升为独立数值字段。组合的代价见第 4、7 章。

---

## 4. text vs keyword：分析、原样与多字段

### 4.1 两种字符串的本质区别

| 维度 | `text` | `keyword` |
| --- | --- | --- |
| 写入 | 经分析器切成多个 term | 整个值作为一个 term（可配 `normalizer`） |
| 倒排 | 有，带位置信息（默认 `positions`） | 有，但只有一个 term |
| `doc_values` | **无**（默认 false，也不能开） | 有（默认 true） |
| 排序/聚合 | 不支持 | 支持 |
| 精确查询 | `term` 只能匹配某个 token | `term` 匹配整个值 |
| 典型查询 | `match`、`match_phrase`、`query_string` | `term`、`terms`、`prefix`、`wildcard` |
| 典型用途 | 正文、标题、描述 | ID、状态、标签、枚举、邮箱 |

### 4.2 term 查 text 为什么查不到

**结论**：`term` 查询**不做分析**，拿原字符串直接去倒排找 term；而 `text` 写入时已被分析器改写过（小写、切词、去停用词），两边对不上就查不到。

```json
PUT books/_doc/1
{ "title": "Elasticsearch 实战" }

GET books/_analyze
{ "field": "title", "text": "Elasticsearch 实战" }
```

`standard` 分析器输出大致是 `elasticsearch`、`实`、`战` 三个 token。于是 `term: { "title": "Elasticsearch" }` **0 命中**——倒排里是小写 `elasticsearch`；改成小写能命中，但只匹配这一个 token；查 `"实战"` 永远不会命中，因为倒排里是 `实`、`战` 两个单字。

| 查询 | 对 `text` 字段 | 对 `keyword` 字段 |
| --- | --- | --- |
| `term: "Elasticsearch"` | 原样找 term，大小写/分词不匹配就 0 命中 | 精确匹配整个值，区分大小写 |
| `match: "Elasticsearch 实战"` | 先分析再查，能命中 | 不分析，整个字符串精确匹配（通常 0 命中） |
| `match_phrase` | 分析后按位置相邻匹配 | 整个字符串精确匹配 |

**边界**：`term` 查 `text` 并非永远错——查单个小写 token（`term: "elasticsearch"`）有效，但语义脆弱，分析器一改（加词干、加同义词）就失效。**精确查询走 `keyword`，全文查询走 `match`**，是最省心的分工。

### 4.3 `ignore_above` 的 256 到底是谁的默认值

**结论**：「keyword 默认 `ignore_above: 256`」**只对动态映射生成的 `.keyword` 子字段成立**；显式声明的 `keyword` 默认 `2147483647`（标准索引，等于不限制），logsdb 索引默认 `8191`。

| 场景 | 默认 `ignore_above` | 说明 |
| --- | --- | --- |
| 动态映射生成的 `.keyword` 子字段 | **256** | 超过 256 字符的值不进该子字段，但仍在 `_source` |
| 显式 `"type": "keyword"`（标准索引） | **2147483647** | 实际不限制；超过 Lucene 32766 字节会拒文档 |
| logsdb / logsdb_columnar | 8191 | 保证 4 字节 UTF-8 字符也不撞 32766 字节上限 |
| columnar 索引模式 | **不生效** | `_source` 从 doc_values 重建，所有值都保留 |

**机制**：`ignore_above` 按**字符数**判断，但 Lucene 的 term 上限是 **32766 字节**；中文 UTF-8 最多 4 字节/字符，所以文档建议上限设在 `32766 / 4 = 8191` 以内。超限值不建索引、不进聚合，但 `_source` 里还在。

**边界**：`ignore_above` 可在已有字段上更新，但只影响之后的写入；已索引的长值不会自动删除。用它防超长 URL/堆栈可以，用它做业务长度校验不行——校验该在应用层或 ingest pipeline 做。

### 4.4 normalizer：给 keyword 做「轻量分析」

**结论**：`normalizer` 是 keyword 的「单 token 分析器」——只允许不改变 token 数量的 char filter / token filter（如 `lowercase`、`asciifolding`），让精确匹配忽略大小写/重音，但**不切词**。

```json
PUT products
{
  "settings": { "analysis": { "normalizer": {
    "lower_ascii": { "type": "custom", "filter": ["lowercase", "asciifolding"] } } } },
  "mappings": { "properties": {
    "brand": { "type": "keyword", "normalizer": "lower_ascii" } } }
}
```

写入 `"Nike"` 后 `term: { "brand": "nike" }` 能命中，聚合结果也是小写。**代价**：原始大小写丢失，展示要用 `_source`；不能挂 `synonym`、`stemmer` 这类会改变 token 数量/形态的过滤器。

### 4.5 多字段：text + keyword 的标准解法

**结论**：同一个值既要全文检索、又要排序/聚合时，用 `fields` 建多字段：主字段 `text` 负责搜，子字段 `keyword` 负责精确与聚合。

```json
PUT products
{
  "mappings": { "properties": {
    "title": { "type": "text", "analyzer": "ik_max_word",
      "fields": { "keyword": { "type": "keyword", "ignore_above": 256 } } } } }
}
```

```json
GET products/_search
{
  "query": { "match": { "title": "无线 耳机" } },
  "sort": [{ "title.keyword": "asc" }],
  "aggs": { "titles": { "terms": { "field": "title.keyword", "size": 10 } } }
}
```

**代价**：同一个值存两份倒排 + 一份 doc_values，索引体积和写入 CPU 都增加；`title.keyword` 基数等于标题去重数，高基数聚合仍吃内存。`ignore_above` 必须设在子字段上，否则超长标题会让整个文档写入失败。

> **追问：为什么不能直接对 `text` 排序？**
> 排序需要按「每个文档一个值」随机访问，`text` 只有倒排（term → 文档列表），没有列式 doc_values；从倒排反推每个文档的 term 只能靠 fielddata 把所有 term 加载进堆，代价极高且默认禁用。正解就是加 `keyword` 子字段。

---

## 5. 分析器：三件套、IK、同义词与拼音

### 5.1 char_filter → tokenizer → token_filter

**结论**：分析器由三段流水线组成：**字符过滤器**在切词前清洗/替换原始字符，**分词器**把字符串切成 token，**词项过滤器**对 token 做小写、去停用词、同义词、词干等变换。顺序固定，不能颠倒。

```mermaid
flowchart LR
    A["原始文本"] --> B["char_filter<br/>html_strip / mapping / pattern_replace"]
    B --> C["tokenizer<br/>standard / keyword / ik_max_word / pattern"]
    C --> D["token_filter<br/>lowercase / stop / synonym_graph / pinyin / stemmer"]
    D --> E["写入倒排的 term 流"]
```

| 阶段 | 内置例子 | 典型用途 |
| --- | --- | --- |
| char_filter | `html_strip`、`mapping`、`pattern_replace` | 去 HTML 标签、繁简/全半角映射、正则替换 |
| tokenizer | `standard`、`keyword`、`whitespace`、`pattern`、`ik_max_word`、`ik_smart` | 决定「按什么边界切」 |
| token_filter | `lowercase`、`stop`、`synonym_graph`、`stemmer`、`asciifolding`、`pinyin` | 归一化、扩展、收缩、转写 |

char_filter 改的是文本本身，影响位置与偏移；token_filter 改的是 token 流，可能改变位置（同义词、停用词）。两者都会让 `_source` 与倒排不一致，过度替换会导致高亮错位。

### 5.2 内置分析器速查

| 分析器 | 切分方式 | 是否小写 | 停用词 | 适用 |
| --- | --- | --- | --- | --- |
| `standard` | Unicode UAX#29 词边界 | 是 | 默认无 | 英文/通用；中文按字切 |
| `simple` | 按非字母切 | 是 | 无 | 简单英文 |
| `whitespace` | 按空白切 | **否** | 无 | 需要保留大小写/标点 |
| `keyword` | 整个输入一个 token | 否 | 无 | 精确值、配合 normalizer |
| `stop` / `pattern` / `fingerprint` | 停用词 / 正则 / 指纹 | 视配置 | 视配置 | 特定清洗与去重 |
| 语言分析器 | 各语言词干/停用词 | 是 | 有 | `english`、`french` 等 |

> `standard` 自 5.x 起默认**不删停用词**（stopwords 为空），「standard 会去 the/a」是老版本记忆。

### 5.3 中文分词：IK 是第三方插件

**结论**：ES 官方没有中文分词器，生产几乎都用 IK（`medcl/elasticsearch-analysis-ik`，现 `infinilabs/analysis-ik`）。它提供 `ik_max_word`（最细粒度）与 `ik_smart`（最粗粒度）两种 analyzer/tokenizer。

```bash
# 版本必须与 ES 主版本完全一致；下面把 <version> 换成与集群一致的版本号
bin/elasticsearch-plugin install https://get.infini.cloud/elasticsearch/analysis-ik/<version>
```

```json
PUT articles
{ "mappings": { "properties": {
    "content": { "type": "text", "analyzer": "ik_max_word", "search_analyzer": "ik_smart" } } } }
```

`POST _analyze { "analyzer": "ik_max_word", "text": "中华人民共和国国歌" }` 会输出 `中华人民共和国`、`中华人民`、`中华`、`华人`、`人民共和国`、`人民`、`人`、`民`、`共和国`、`共和`、`和`、`国国`、`国歌`；`ik_smart` 只输出 `中华人民共和国`、`国歌`。

**机制**：IK 基于词典做最大匹配，`ik_max_word` 枚举所有可能的词（提高召回），`ik_smart` 选一条最粗的切分（提高精度）。README 明确写着 **`ik_smart` 不是 `ik_max_word` 的子集**——两者是不同粒度的切分结果，不是简单裁剪。

**边界**：词典决定一切，品牌名、型号、新词不在词典里就会被切成单字或错词；插件与 ES 版本强绑定，升级 ES 必须同步升级 IK；`ik_max_word` 产生大量重叠 token，索引体积和查询 term 数都更高。

### 5.4 索引期与搜索期分析器可以不同

**结论**：写入时用 `analyzer`（索引期），查询时默认用 `search_analyzer`；不配时 `search_analyzer` 等于 `analyzer`。两边不一致是**允许且常用**的，但只有两边产出的 token 能对上才能命中。

| 配置 | 索引期 | 搜索期 | 效果 |
| --- | --- | --- | --- |
| 默认 | `ik_max_word` | `ik_max_word` | 召回高，但查询词也被切得很碎，精度一般 |
| 常见组合 | `ik_max_word` | `ik_smart` | 索引侧尽量多切，查询侧按语义切，兼顾召回与精度 |
| 短语查询 | `ik_max_word` | `ik_smart` + `search_quote_analyzer` | 引号短语走单独分析器，避免同义词把短语拆散 |

**机制**：`match` 把查询串交给 `search_analyzer` 切词，再逐个 term 去倒排匹配；`match_phrase` 还要求位置相邻。索引期 token 是「候选池」，搜索期 token 是「探针」，探针必须是池子里的 term 才能命中。

**边界**：两边差异过大（索引期 `keyword`、搜索期 `standard`）会系统性漏召回；同义词只在搜索期加时，查询会被扩展，能命中索引期未扩展的旧文档；反过来索引期扩展、搜索期没扩展也能命中——两种方向不要混用。

### 5.5 同义词：`synonym_graph` 与热更新

**结论**：同义词用 `synonym_graph`，**只应放在搜索分析器**；需要热更新时设 `updateable: true`，通过 `_reload_search_analyzers` 重新加载。索引期同义词请用普通 `synonym`。

```json
PUT products
{
  "settings": { "analysis": {
    "filter": { "my_synonyms": { "type": "synonym_graph", "synonyms_path": "analysis/synonyms.txt",
                                 "updateable": true, "expand": true } },
    "analyzer": { "ik_syn": { "type": "custom", "tokenizer": "ik_smart",
                              "filter": ["lowercase", "my_synonyms"] } } } },
  "mappings": { "properties": {
    "title": { "type": "text", "analyzer": "ik_max_word", "search_analyzer": "ik_syn" } } }
}
```

同义词文件每行一条：`手机, 移动电话, 手提电话`、`wifi => 无线网络`。改完执行 `POST products/_reload_search_analyzers`。

**机制**：`synonym_graph` 构建「同义词图」，正确处理多词同义词与位置；普通 `synonym` 在索引期展开会把多个 token 压到同一位置，容易造成短语查询误命中。`expand: true`（默认）双向展开；`updateable: true` 只允许用于搜索分析器，且要求同义词来自文件（`synonyms_path`），不能内联。`lenient` 默认跟随 `updateable`（为 true 时解析失败的规则被忽略，而不是让分析器失败）。同义词文件必须存在于**每个节点的 config 目录**，否则节点间结果不一致。

**边界**：同义词只改 token、不改 `_source`；搜索期规则 reload 后立即生效，索引期扩展的旧文档不会自动更新。同义词会膨胀 term 数、稀释 IDF，高召回场景要配合 `minimum_should_match` 或 `constant_score`。规则写错在 `lenient: false` 时会让 reload 失败，生产先在测试索引用 `_analyze` 验证。

> **追问：同义词到底放索引期还是搜索期？**
> 绝大多数放搜索期：改规则不用重建索引，成本最低。只有「同义词非常稳定、且希望用索引体积换查询性能」时才放索引期，并接受「改同义词必须 reindex」。两者混用会出现「老文档能互相命中、新文档不能」的诡异现象。

### 5.6 停用词与词干

| 过滤器 | 作用 | 风险 |
| --- | --- | --- |
| `stop` | 删除停用词 | 位置空洞；短语查询可能跨洞误匹配 |
| `stemmer` / `snowball` | 英文等语言词干化 | 词根不一定是真词；跨语言规则差异大 |
| `asciifolding` | 重音转 ASCII | 可能把不同词合并（`résumé`/`resume`） |

**9.0 的真实案例**：Lucene 10 升级了 Snowball 词干算法，官方迁移文档明确写「使用 Snowball stemmer 的既有索引应 reindex」；`german2` 变成 `german` 的别名，带变音符号的词 token 会变。这不是配置改一下的问题——**旧倒排里的词根和新算法产出的词根对不上，只能重建**。

### 5.7 拼音：第三方插件 + 多字段

**结论**：拼音检索靠 `analysis-pinyin` 插件，把汉字转成全拼/首字母；标准做法是给同一字段加 `pinyin` 子字段，而不是替换主分析器。

```json
PUT contacts
{
  "settings": { "analysis": {
    "tokenizer": { "my_pinyin": { "type": "pinyin", "keep_first_letter": true,
      "keep_full_pinyin": true, "keep_joined_full_pinyin": false,
      "limit_first_letter_length": 16, "lowercase": true } },
    "analyzer": { "pinyin_analyzer": { "tokenizer": "my_pinyin" } } } },
  "mappings": { "properties": {
    "name": { "type": "text", "analyzer": "ik_max_word",
      "fields": { "pinyin": { "type": "text", "analyzer": "pinyin_analyzer" } } } } }
}
```

`"刘德华"` 会产出 `liu`、`de`、`hua`、`ldh`。查 `ldh` 或 `liudehua` 走 `name.pinyin`。

| 参数 | 默认 | 说明 |
| --- | --- | --- |
| `keep_first_letter` | `true` | 保留整串首字母（`刘德华` → `ldh`） |
| `keep_separate_first_letter` | `false` | 每字首字母单独成 token，增加模糊度 |
| `keep_full_pinyin` | `true` | 每字全拼（`liu`、`de`、`hua`） |
| `keep_joined_full_pinyin` | `false` | 全拼连写（`liudehua`） |
| `limit_first_letter_length` | `16` | 首字母串最大长度 |
| `none_chinese_pinyin_tokenize` | `true` | 非中文拼音串再切开 |
| `remove_duplicated_term` | `false` | 去重省空间，但影响位置相关查询 |

**边界**：拼音 tokenizer 产生大量重叠 token，`ignore_pinyin_offset` 默认 `true` 会忽略偏移——**拼音子字段不适合高亮**；多音字按词典默认读音，姓名/地名要维护自定义拼音词典；插件同样是第三方、版本强绑定。

### 5.8 `_analyze`：分析器问题的第一现场

**结论**：任何「为什么搜不到」的问题，第一步都是 `_analyze` 看两边到底切成了什么。

```json
// 1. 用字段的索引期分析器
GET products/_analyze
{ "field": "title", "text": "无线蓝牙耳机" }

// 2. 指定分析器
POST _analyze
{ "analyzer": "ik_smart", "text": "无线蓝牙耳机" }

// 3. 临时拼一条流水线
POST _analyze
{ "char_filter": ["html_strip"], "tokenizer": "ik_max_word",
  "filter": ["lowercase"], "text": "<p>WiFi 6 路由器</p>" }
```

加 `"explain": true` 可看到每个阶段的 token 与偏移；验证 normalizer 用 `"normalizer": "lower_ascii"`。**注意**：`GET index/_analyze` 默认用索引期分析器，要看搜索期分析器得显式传 `"analyzer": "ik_syn"`，否则永远复现不了「索引和搜索不一致」。

| 现象 | 原因 | 验证 |
| --- | --- | --- |
| `term` 查不到 | 大小写/分词不一致 | `_analyze` 对比 term 与 token |
| `match` 能查、`term` 不能 | 正常，term 不分词 | 同上 |
| 短语查询误命中 | 停用词造成位置空洞/同义词展开 | `explain: true` 看位置 |
| 改了 analyzer 没效果 | 只影响新写入，旧文档未重建 | 对比新旧文档 `_analyze` |
| 高亮错位 | char_filter 替换原文/拼音重叠 token | 看偏移与 `ignore_pinyin_offset` |

---

## 6. 中文搜索建模：从按字切分到一套可用的 mapping

### 6.1 `standard` 对中文按字切分的后果

**结论**：`standard` 遵循 Unicode UAX#29，对中文没有词典，**每个汉字一个 token**。搜索不会完全不可用（位置还在），但「词」的统计意义消失，产生大量假命中。

`POST _analyze { "analyzer": "standard", "text": "南京市长江大桥" }` 输出 `南`、`京`、`市`、`长`、`江`、`大`、`桥` 七个单字。于是：

- `match: "国中"` 会命中「中国」，因为两个单字都在倒排里，OR 语义下顺序无关；
- `match_phrase: "国中"` 不会命中「中国」，因为位置相反；
- `term: "中国"` 永远不命中，倒排里没有「中国」这个 term；
- IDF 按单字统计，「的」「一」这类高频字会稀释评分。

按字切分对短词、专有名词、代码/型号尤其糟糕；唯一优势是零词典依赖、不会 OOV。生产中文搜索基本都要换 IK。

### 6.2 IK 词典热更新

**结论**：IK 自定义词典通过 `IKAnalyzer.cfg.xml` 配置，支持本地与远程词典；远程词典靠 HTTP 的 `Last-Modified` / `ETag` 判断是否更新，**不需要重启节点**。

```xml
<properties>
    <entry key="ext_dict">custom/mydict.dic;custom/single_word_low_freq.dic</entry>
    <entry key="ext_stopwords">custom/ext_stopword.dic</entry>
    <entry key="remote_ext_dict">http://dict.internal/ik/brand.dic</entry>
    <entry key="remote_ext_stopwords">http://dict.internal/ik/stop.dic</entry>
</properties>
```

**机制**：插件周期性请求 `remote_ext_dict` 的 URL；响应必须带 `Last-Modified` 与 `ETag`，任一变化就重新拉取；正文是 UTF-8、一行一个词。词典服务不可用时节点继续用旧词典。

**边界**：热更新只影响**之后的查询与新写入的文档**；新词加进词典后，老文档倒排里没有该词 token，用新词查老数据仍查不到，必须 reindex。每个节点各自拉取，词典服务要对所有节点可达；节点间版本不一致会导致同一查询在不同分片结果不同。

> **追问：产品说「今天加了个新品牌词，为什么历史商品搜不到？」**
> 因为词典热更新只改了「查询时怎么切」和「新文档怎么写」，历史文档的倒排还是旧切分。要么 reindex 历史数据，要么在查询侧用同义词/别名兜住（把新词映射到旧词），后者是临时方案。

### 6.3 最大匹配与歧义

**结论**：IK 用词典做最大匹配，歧义靠「长词优先 + 粒度选择」处理；`ik_smart` 选一条最粗的切分，`ik_max_word` 枚举所有可能，两者不是子集关系。

以「南京市长江大桥」为例：

| 分析器 | 可能输出 | 特点 |
| --- | --- | --- |
| `ik_smart` | `南京市`、`长江大桥` | 语义最通顺，召回少 |
| `ik_max_word` | `南京`、`南京市`、`京市`、`长江`、`长江大桥`、`大桥` | 覆盖所有词典词，召回高、噪声多 |

**边界**：最大匹配对未登录词无能为力——新品牌、型号、缩写会被切成单字；对组合歧义也只能靠词典和粒度选择，不能真正理解语义。工程补丁是自定义词典 + 同义词 + 拼音/首字母兜底 + 向量召回。

### 6.4 同义词与简繁

**结论**：中文同义词（「手机/移动电话」）用 5.5 的 `synonym_graph`；简繁转换有两种做法——**char_filter 一对一映射**（索引期，改原文）或**同义词文件**（搜索期，不改原文）。

**边界**：简繁不是一一对应（「发」对应「發/髮」，「干」对应「乾/幹/干」），char_filter 的一对多映射会把语义压扁；更稳的做法是搜索期同义词把「台湾, 臺灣, 台灣」放进同一组，索引期保留原文。char_filter 改了原文，高亮会显示转换后的字。

### 6.5 拼音首字母

**结论**：拼音检索的标准结构是「主字段 `text` + `pinyin` 子字段」，首字母查询走 `name.pinyin`，补全走 `completion` 或 `search_as_you_type` 的独立字段。

```json
GET contacts/_search
{
  "query": {
    "bool": {
      "should": [
        { "match": { "name": "刘德华" } },
        { "match": { "name.pinyin": "ldh" } }
      ],
      "minimum_should_match": 1
    }
  }
}
```

**边界**：首字母冲突率高（`ldh` 可能是「刘德华」「李大海」「蓝定华」），必须和主字段/其它条件组合；拼音子字段不参与高亮；多音字要词典干预。

### 6.6 数字与单位

**结论**：数字和单位在文本分析器里会被拆成「数字 + 字母」，`128GB`、`128 GB`、`128gb` 通常都能归一；但**范围过滤/排序必须用独立数值字段**。

`POST _analyze { "analyzer": "standard", "text": "128GB" }` 输出 `128`、`gb`；`128 GB` 也是 `128`、`gb`。所以精确匹配「128GB」用 `match` 查 text 或 `term` 查 `spec.keyword`；「容量 ≥ 128GB」必须有 `capacity_gb` 数值字段，text 做不到；单位同义词（`gb`、`g`、`gigabyte`）用搜索期 `synonym_graph` 展开或写入时统一单位。

**边界**：`numeric_detection` 不会把「128GB」整体变数值；`scaled_float` 适合价格（`scaling_factor: 100`），`integer` 适合「GB 数」这种离散量。单位混用（MB/GB/TB）要在写入时归一，否则聚合没有意义。

### 6.7 中英文混排

**结论**：中英混排时中文走 IK 词典、英文/数字按字母数字边界切分；大小写必须靠 `lowercase` 归一，不要假设 IK 自动小写。

`POST _analyze { "analyzer": "ik_max_word", "text": "iPhone 15 Pro 手机壳" }` 的典型输出包含 `iphone`（或 `iPhone`，取决于版本/配置）、`15`、`pro`、`手机`、`机壳`、`手机壳` 等。**务必用 `_analyze` 实测你装的 IK 版本**，不同版本对英文大小写、连字符的处理可能不同。稳妥做法是在 IK 之后追加 `lowercase`，并让索引期/搜索期一致。

**边界**：`iPhone15` 连写、`Type-C` 带连字符、`Wi-Fi` 这类写法，不同 tokenizer 切法不同；型号检索建议额外建 `keyword` 子字段做精确匹配，文本字段只负责召回。

### 6.8 一套完整的中文商品 mapping

```json
PUT products_v1
{
  "settings": { "analysis": {
    "normalizer": { "lower_ascii": { "type": "custom", "filter": ["lowercase", "asciifolding"] } },
    "filter": { "cn_synonyms": { "type": "synonym_graph",
      "synonyms_path": "analysis/synonyms.txt", "updateable": true } },
    "tokenizer": { "my_pinyin": { "type": "pinyin", "keep_first_letter": true, "keep_full_pinyin": true } },
    "analyzer": {
      "cn_index":  { "type": "custom", "tokenizer": "ik_max_word", "filter": ["lowercase"] },
      "cn_search": { "type": "custom", "tokenizer": "ik_smart", "filter": ["lowercase", "cn_synonyms"] },
      "pinyin_analyzer": { "tokenizer": "my_pinyin" } } } },
  "mappings": {
    "dynamic": "strict",
    "properties": {
      "product_id": { "type": "keyword" },
      "title": { "type": "text", "analyzer": "cn_index", "search_analyzer": "cn_search",
        "fields": { "keyword": { "type": "keyword", "ignore_above": 256 },
                    "pinyin": { "type": "text", "analyzer": "pinyin_analyzer" } } },
      "brand": { "type": "keyword", "normalizer": "lower_ascii" },
      "price": { "type": "scaled_float", "scaling_factor": 100 },
      "stock": { "type": "integer" },
      "attributes": { "type": "flattened", "depth_limit": 20 },
      "skus": { "type": "nested", "properties": {
        "sku_id": { "type": "keyword" }, "color": { "type": "keyword" },
        "price": { "type": "scaled_float", "scaling_factor": 100 } } },
      "created_at": { "type": "date" }
    }
  }
}
```

```json
GET products/_search
{
  "query": { "bool": {
    "must": [{ "multi_match": { "query": "无线 蓝牙 耳机", "fields": ["title^3", "title.pinyin"] } }],
    "filter": [
      { "term": { "brand": "sony" } },
      { "range": { "price": { "gte": 100, "lte": 2000 } } },
      { "nested": { "path": "skus", "inner_hits": { "size": 3 },
          "query": { "bool": { "filter": [
            { "term": { "skus.color": "black" } },
            { "range": { "skus.price": { "lte": 1500 } } } ] } } } }
    ] } }
}
```

**边界**：`dynamic: strict` 意味着上游加字段必须同步改 mapping/模板；`title.keyword` 只用于排序/聚合；`attributes` 用 `flattened` 兜住未知键，但其中数值只能按字符串过滤，价格/容量这类需要范围的属性要提升为独立字段。

---

## 7. 对象与数组：object、nested、flattened、join

### 7.1 object 的扁平化与交叉匹配

**结论**：`object` 不保留数组元素边界——数组里每个子字段都被平铺成多值字段，查询时不同对象的字段会**交叉匹配**。

```json
PUT orders/_doc/1
{ "items": [
    { "product": "手机", "color": "black" },
    { "product": "耳机", "color": "white" } ] }
```

在 `object` 映射下，倒排等价于 `items.product = [手机, 耳机]`、`items.color = [black, white]`。于是下面查询会命中，尽管没有任何一个对象同时满足「手机 + white」：

```json
GET orders/_search
{
  "query": { "bool": { "must": [
    { "match": { "items.product": "手机" } },
    { "match": { "items.color": "white" } } ] } }
}
```

**边界**：如果业务查询永远只按单个子字段过滤（如「包含手机」），`object` 够用且最便宜；一旦需要「同一对象内多个条件同时成立」，必须换 `nested`。

### 7.2 nested 的物理模型：每个对象一条 Lucene 文档

**结论**：`nested` 把数组里的每个对象写成**独立的隐藏 Lucene 文档**，与父文档组成 block；查询时用 `nested` 查询在 block 内做 join，因此能保证「同一对象内」的字段同时成立。

```json
PUT orders
{
  "mappings": { "properties": {
    "order_id": { "type": "keyword" },
    "items": { "type": "nested", "properties": {
      "product": { "type": "keyword" }, "color": { "type": "keyword" },
      "price": { "type": "scaled_float", "scaling_factor": 100 } } } } }
}
```

```json
GET orders/_search
{
  "query": { "nested": {
    "path": "items",
    "query": { "bool": { "filter": [
      { "term": { "items.product": "手机" } },
      { "term": { "items.color": "white" } } ] } },
    "inner_hits": { "size": 5 } } }
}
```

聚合用 `nested` + `reverse_nested`：先在 `items` 上 `terms`，再用 `reverse_nested` 回到父文档字段。

**机制**：一个含 100 个 `items` 的父文档，在 Lucene 里是 1 条父文档 + 100 条 nested 文档；`nested` 查询先在子文档上匹配，再通过 block join 回到父文档；`inner_hits` 返回命中的具体子对象，`reverse_nested` 可以从子文档回到父字段聚合。

**边界**：**更新是整块的**——改一个 nested 对象，整个父文档（含所有 nested 子文档）都要重新索引，高频局部更新代价很高；每次 `nested` 查询都要做 join，深分页/大聚合时内存与 CPU 放大；9.5 默认 `nested_fields.limit: 100`（8.x 为 50）、`nested_objects.limit: 10000`、`nested_parents.limit: 50`，另有 `array_objects.limit: 50000` 防毒文档；排序、高亮都要显式走 nested 模式。

### 7.3 `flattened`：未知键的逃生舱

**结论**：`flattened` 把整个 JSON 对象映射成**一个字段**，所有 key 变成 term 的路径、所有值按字符串处理；适合「键完全不固定、只需关键词过滤」的属性袋，不适合做主数据。

```json
PUT products
{ "mappings": { "properties": {
    "attributes": { "type": "flattened", "depth_limit": 20 } } } }
```

`{"color":"black","screen_size":"6.1"}` 会被拆成 `attributes.color=black`、`attributes.screen_size=6.1` 这样的 term，只产生一个字段映射，从根本上避免「每个 SKU 属性都新增字段」。

**边界**：所有值按 keyword 字符串处理，`range` 也是字典序（`"10" < "9"`），数值/日期范围都不对；**不支持高亮**，聚合是 keyword 风格，`wildcard` 不能作用于 key；`depth_limit` 默认 20，不能设 `store`；synthetic source 下数组会被规整、排序、去重（9.4 起可用 `exact` 保留叶子数组顺序，但有代价）。官方明确：不要把整篇文档都塞 `flattened`。

### 7.4 `join`：父子文档的取舍

**结论**：`join` 字段用「同一分片内的父子文档」模拟 1:N 关系；它能让子文档独立更新，但查询要付 global ordinals 与 join 的代价，**不是关系库 JOIN 的替代品**。

```json
PUT orders
{ "mappings": { "properties": {
    "order_id": { "type": "keyword" },
    "relation": { "type": "join", "relations": { "order": "item" } } } } }

PUT orders/_doc/order-1?routing=order-1
{ "order_id": "order-1", "relation": { "name": "order" } }

PUT orders/_doc/item-1?routing=order-1
{ "order_id": "order-1", "relation": { "name": "item", "parent": "order-1" }, "sku": "A-100" }
```

查询用 `has_child`（父找子）或 `has_parent`（子找父）。

**硬规则**：一个索引**只能有一个** `join` 字段；父子必须落在**同一分片**，子文档写入/更新/删除都要带与父文档相同的 `routing`；一个元素只能有**一个父**，可以有多个子；新增子文档时父文档必须已经存在；支持多层，但官方明确不推荐用多层关系复刻关系模型。

**代价**：`has_child`/`has_parent` 依赖 global ordinals，索引每次 refresh 后重建会拖慢；join 查询本身有明显 CPU 开销。适用场景是「一侧数量远大于另一侧」的 1:N，如「少量商品 + 大量报价」。

### 7.5 选型表

| 需求 | 选择 | 理由 |
| --- | --- | --- |
| 固定结构嵌套对象，不按对象内组合过滤 | `object` | 最便宜，查询直接走子字段 |
| 对象数组，必须「同一对象内」多条件成立 | `nested` | 独立 Lucene 文档保证隔离 |
| 对象数量少、更新不频繁 | `nested` | 更新整块的代价可接受 |
| 对象数量很大、更新频繁 | 拆成独立索引/文档 + 应用层关联 | 避免整块重写与 nested 上限 |
| 键完全不固定，只需关键词过滤 | `flattened` | 一个字段兜住，防 mapping 爆炸 |
| 键固定但需要数值范围/排序 | 显式字段，不用 `flattened` | `flattened` 的值都是字符串 |
| 1:N，子文档远多于父文档，且需独立更新 | `join` | 避免父子整体重建 |
| 需要跨实体任意 JOIN/聚合 | 不要用 ES 硬做 | 回到关系库/数仓，或写入时宽表化 |

---

## 8. mapping 爆炸：默认上限、真实代价与防御

### 8.1 触发条件与默认上限

**结论**：`index.mapping.total_fields.limit` 默认 **1000**；字段、对象映射、字段别名、已映射的 runtime 字段都计入。超过后默认**拒绝写入**（`Limit of total fields [1000] has been exceeded`）。

| 设置 | 9.5 默认 | 作用 |
| --- | --- | --- |
| `index.mapping.total_fields.limit` | 1000 | 单索引字段总数上限 |
| `index.mapping.total_fields.ignore_dynamic_beyond_limit` | logsdb 系 `true`，其他 `false` | 超限时忽略新字段（进 `_ignored`）而不是拒文档 |
| `index.mapping.depth.limit` | 20 | 对象嵌套深度 |
| `index.mapping.nested_fields.limit` | 100（8.x 为 50） | 不同 nested 映射个数 |
| `index.mapping.nested_parents.limit` | 50 | 作为其它 nested 父级的 nested 字段数 |
| `index.mapping.nested_objects.limit` | 10000 | 单文档 nested 对象总数 |
| `index.mapping.array_objects.limit` | 50000（9.5 GA） | 单文档所有数组里的对象元素总数 |
| `index.mapping.field_name_length.limit` | `Long.MAX_VALUE` | 字段名最大长度，默认不限制 |

典型触发：把用户 ID、SKU、日期、租户 ID 当 JSON key（`{"u_123": {...}}`）；`path_match` 动态模板给每个新 key 建字段；第三方回调 payload 字段无限扩张；多租户共用索引且字段前缀带租户名。

### 8.2 真实代价

**结论**：字段多的代价不止「mapping 文件大」，而是**集群状态、master 合并、每个节点的 mapper 对象、查询改写**四条链路同时放大。

| 链路 | 代价 |
| --- | --- |
| cluster state | mapping 存在集群状态里，每次新增字段都要 master 合并并发布到所有节点；字段上千后发布与收敛变慢 |
| 堆内存 | 每个字段一个 Mapper/FieldType 对象，字段数 × 分片数 × 节点数放大 |
| 查询 | 查询改写、`query_string` 展开、字段胶囊 API 变慢；可能撞到 `max_clause_count` |
| 索引 | 每个字段的 doc_values/norms 都有固定开销；稀疏字段多时大部分段里是空列，仍占元数据 |
| 运维 | `GET _mapping` 返回巨大 JSON，客户端解析变慢；快照元数据变大 |

**边界**：把上限调到 10000 不是解法——只是把「写入报错」推迟成「集群变慢/OOM」。官方建议：需要大量任意键时用 `flattened`，而不是调大上限。

### 8.3 防御组合拳

| 手段 | 做法 | 适用 |
| --- | --- | --- |
| 显式 mapping + `dynamic: strict` | 核心索引字段白名单 | 商品、订单、用户等可控模型 |
| `dynamic: false` | 未知字段不索引但保留 `_source` | 半结构化、以后可能补 mapping |
| `flattened` | 任意键收敛成一个字段 | 标签、扩展属性、第三方 payload |
| `subobjects: false` | 不把点号路径展开成对象映射，减少 mapper 数 | 键里带点、层级无意义（8.3 GA） |
| `ignore_dynamic_beyond_limit: true` | 超限字段进 `_ignored`，不拒文档 | 日志/采集类，优先保写入 |
| `field_name_length.limit` | 限制字段名长度 | 防异常超长 key |
| 模板里收紧 `path_match` | 只给已知前缀建字段 | 多租户、动态属性 |

**9.5 的新护栏**：`index.mapping.array_objects.limit` 默认 50000，统计「文档 source 里所有数组中的 JSON 对象元素」，在解析阶段、mapping 应用之前拦截，防止「一个数组塞十万个对象」的毒文档把堆打爆。

### 8.4 怎么发现已经爆了

```json
GET products/_mapping
GET products/_field_caps?fields=*
GET products/_field_usage_stats
POST products/_disk_usage?run_expensive_tasks=true
```

`_field_usage_stats` 看每个字段在倒排、doc_values、stored fields 中的实际使用，长期零查询的字段是重建时该删的候选；`_disk_usage` 按字段拆磁盘占用，定位「哪个字段吃掉了空间」。监控上在字段数到 800 左右就告警，而不是等 1000 报错。

> **追问：字段上限到了，能不能直接调大？**
> 能调，但这是把「确定性报错」换成「不确定的慢和 OOM」。正确顺序是：看 `_field_usage_stats` 删无用字段/重建 → 把自由键收敛到 `flattened` → 按租户拆索引 → 最后才评估调大上限，并同步评估堆与 `max_clause_count`。

---

## 9. 演进与零停机重建：别名、`_reindex`、模板与 data stream

### 9.1 为什么字段类型不能改

**结论**：不是 ES 不想支持，而是**Lucene 索引文件按字段类型编码，改类型等于把所有段里的该字段重写一遍**——这本质上就是 reindex，ES 只是不把它包装成一条 `ALTER` 命令。

具体地：`text` 的 term 存在 postings（term dictionary + postings list），带位置/偏移；数值/日期存在 BKD tree（points）与列式 `doc_values`，编码是定长/块压缩；`keyword` 的 doc_values 是 SortedSetDocValues，按 ord 排列；字段的 mapper 参数在索引创建时写进 metadata，段文件里还记录了字段编号与编码方式。把 `keyword` 改成 `long`，既要重写倒排/points，又要改 doc_values 编码，还要处理旧文档解析失败——**没有任何就地操作能保证一致性**。少数参数（`ignore_above`、给 `fields` 加子字段、`dynamic`、`meta`、`analyzer`）可 `PUT _mapping` 更新，但 `analyzer` 只影响新文档（见 10.4）。

### 9.2 别名 + 新索引 + `_reindex` + 切换

**结论**：零停机重建的标准四步是「建新索引（新 mapping）→ reindex 老数据 → 校验 → 原子切别名」，应用只认别名，不认具体索引名。

```mermaid
flowchart LR
    A["应用读写<br/>alias: products"] --> B["products_v1<br/>旧 mapping"]
    B -->|"_reindex"| C["products_v2<br/>新 mapping + 新分析器"]
    C --> D["校验文档数/抽样/聚合对比"]
    D --> E["_aliases 原子切换<br/>add v2 + remove v1"]
    E --> F["应用继续读写 products"]
```

```json
PUT products_v2
{ "mappings": { "properties": { "title": { "type": "text", "analyzer": "ik_max_word" } } } }

POST _reindex?wait_for_completion=false
{ "source": { "index": "products_v1" }, "dest": { "index": "products_v2" } }
```

```json
POST _aliases
{ "actions": [
    { "add":    { "index": "products_v2", "alias": "products" } },
    { "remove": { "index": "products_v1", "alias": "products" } } ] }
```

**机制**：`_aliases` 的多个 action 在**同一个集群状态更新**里原子生效，不存在「新别名已加、旧别名未删」的中间态；写别名可配 `"is_write_index": true` 指定唯一写索引。

**边界**：reindex 期间老索引仍在接收写入，**新索引会漏掉这段增量**；必须配合双写、或 reindex 后按更新时间补一次、或切别名前短暂停写。reindex 读 `_source`，`_source` 关了就不能重建。新索引的 settings/mappings 不会自动从旧索引复制，必须显式建（或用 9.0 的 Create index from source API/模板）。

### 9.3 `_reindex` 的关键参数

| 参数 | 默认 | 说明 |
| --- | --- | --- |
| `slices` | 1 | 并行切片数；`auto` 按分片数决定；切片越多越快，但压源/目标集群 |
| `conflicts` | `abort` | 版本冲突时中止；`proceed` 跳过冲突继续 |
| `version_type` | `internal` | `internal` 覆盖目标；`external` 按外部版本比较，适合幂等重放 |
| `requests_per_second` | `-1`（不限速） | 限速保护源/目标；运行中用 `_rethrottle` 调整 |
| `max_docs` | 不限 | 先灌一小批做验证 |
| `wait_for_completion` | `true` | 大任务设 `false`，用 Task API 跟踪 |
| `script` | 无 | reindex 时改写文档（补字段、改格式） |

**实践**：先在低峰跑 `max_docs: 1000` 验证 mapping/分析器；再全量 + `slices: auto` + 适度限速；用 `_tasks/<id>` 看进度；完成后对比 `_count`、抽样 `_source`、关键聚合，再切别名。

### 9.4 模板体系：component + index template

**结论**：新建索引的 settings/mappings/aliases 应该由 **composable index template** 统一管；可复用片段（IK 分析器、通用字段）抽成 **component template**，用 `composed_of` 组合。

```json
PUT _component_template/cn-analysis
{ "template": { "settings": { "analysis": { "analyzer": {
    "cn_index": { "type": "custom", "tokenizer": "ik_max_word", "filter": ["lowercase"] } } } } } }

PUT _index_template/products-template
{
  "index_patterns": ["products-*"],
  "priority": 100,
  "composed_of": ["cn-analysis"],
  "template": {
    "settings": { "number_of_shards": 3 },
    "mappings": { "dynamic": "strict", "properties": {
      "product_id": { "type": "keyword" },
      "title": { "type": "text", "analyzer": "cn_index" } } },
    "aliases": { "products": {} }
  }
}
```

**机制**：创建索引时按 `index_patterns` 匹配模板，`priority` 高者优先，同优先级冲突报错；component template 只做片段复用，不直接匹配索引。`MetadataIndexTemplateService#putComponentTemplate` / `#putIndexTemplateV2` 是写入入口。

**边界**：模板只影响**新建**索引，已有索引不会因模板更新而改变。所以「改模板」必须配合 rollover/新建索引 + reindex 才能落到老数据。

### 9.5 data stream 与 rollover

**结论**：追加型数据（日志、指标、事件）用 **data stream**：写入指向流名，流自动管理多个隐藏的后备索引，按 rollover 条件切换；mapping 变更只能通过「更新模板 + rollover 出新后备索引」生效。

```json
PUT _index_template/logs-app
{
  "index_patterns": ["logs-app-*"],
  "data_stream": {},
  "template": { "mappings": { "properties": {
    "message": { "type": "text" }, "@timestamp": { "type": "date" } } } }
}
```

**边界**：data stream 只适合「只追加、不原地更新」的数据；需要按 `_id` 更新/删除的文档不要用。rollover 条件、ILM、分片设计属于运维篇，细节指向 [性能与排障](performance-and-troubleshooting.md)。

### 9.6 双写与校验

严格零停机分五步：**双写**（应用同时写 v1/v2，失败重试、用业务 ID 做 `_id` 保证幂等）→ **追平**（reindex 存量，限速与任务监控）→ **校验**（文档数、抽样、关键聚合，设差异阈值与回滚预案）→ **切读**（`_aliases` 原子切到 v2）→ **停旧写**（观察期后停 v1 写入，保留只读一段时间可回滚）。只靠一次 `_reindex` 只能做到「短暂停写」级别的准零停机。

---

## 10. 边界清单

### 10.1 nested 不是银弹

`nested` 解决了对象内独立性问题，但把成本转嫁到「写入放大 + 查询 join + 数量上限」：一个父文档带 100 个子对象，更新一个子对象要重写 101 条 Lucene 文档；`nested` 聚合要先切子文档再 join 回来；`nested_objects.limit` 默认 10000，超了直接拒文档。**对象数组很大且频繁更新时，正确做法往往是拆成独立索引 + 应用层关联，而不是硬上 nested。**

### 10.2 keyword 基数与内存

`keyword` 的排序/聚合依赖 doc_values 与 global ordinals：global ordinals 是「每个 segment 的 term → 全局 ord」的映射，首次聚合/排序时构建（或 `eager_global_ordinals: true` 在 refresh 时预建）。基数越高（UUID、URL、长标题），ordinals 越大、构建越慢、堆占用越高；`terms` 聚合的 `size` 过大还会触发 `search.max_buckets`（默认 65536）。实践：高基数字段不要做 `terms` 聚合的 `field`，改用 `composite` 分页或采样；排序尽量用数值/日期。

### 10.3 `fielddata` 为什么被弃用

`text` 没有 doc_values（分析后的多 token 无法列式存储），想在 `text` 上排序/聚合只能开 `fielddata`：把 term 加载进 **JVM 堆**，按 segment 常驻，无压缩、无磁盘回退。高基数文本一开就是几十 GB 堆，直接 OOM；官方从 5.x 起就把它标为不推荐/默认关闭。**正解是加 `keyword` 子字段**，用 doc_values 在磁盘上做列式访问。

### 10.4 分析器变更必须 reindex

这是最容易被低估的一条：`PUT _mapping` **允许**改 `analyzer`/`search_analyzer`，不会报错——但已写入的文档不会重新分析，旧倒排里的 term 还是旧分析器的产物。后果是「新文档能搜到、老文档搜不到」，且没有任何报错。

三类典型触发：换 IK 版本/词典（新词只影响新文档与查询侧，老文档要 reindex）；改同义词从索引期到搜索期（或反向，老文档 token 已定型）；升级 ES 大版本导致分析器行为变化（9.0 的 Snowball 升级就是官方明示要 reindex 的案例）。**判断方法**：拿一条老文档和一条新文档，分别 `_analyze` 同一字段，对比 token；不一致就说明需要重建。

### 10.5 Columnar Mode（9.5，技术预览）

9.5 的 Columnar Mode 用列式存储组织索引，`_source` 可由 doc_values 重建（`columnar_stored` 源模式，Preview）。它对日志/分析型负载有吸引力，但仍是技术预览：`ignore_above` 在该模式下不生效（所有值都保留）、`dynamic: false` 的新字段会直接丢失、部分 API/特性不完整。**生产选型不要把它当稳定能力**，等 GA 与生态验证。

---

## 11. 高频追问集

**Q1：mapping 和 MySQL 表结构最大的区别？**
索引级、可动态推断、可增量加字段，但**字段类型不可改**；没有外键/唯一约束/事务；字段一旦存在就永久占坑。改类型只能新建索引 + reindex。

**Q2：为什么字符串默认映射成 text 加 keyword 子字段？**
同时满足「全文检索」与「精确匹配/排序/聚合」：text 走分析后的倒排，keyword 子字段走单 term + doc_values。代价是同一个值存两份索引。

**Q3：`term` 查 text 为什么查不到？**
term 不分词，拿原字符串直接找 term；text 写入时已小写/切词。用 `_analyze` 对比即可复现。精确查询用 keyword，全文查询用 match。

**Q4：`ignore_above` 默认是 256 吗？**
只有动态映射生成的 `.keyword` 子字段默认 256；显式 keyword 在标准索引默认 2147483647，logsdb 默认 8191。它按字符数判断，但 Lucene term 上限是 32766 字节。

**Q5：`dynamic: false` 和 `strict` 的区别？**
false 忽略未知字段（不索引，但 `_source` 保留），strict 直接拒文档。两者都不会自动补 mapping；补 mapping 后老文档仍需 reindex 才可搜。

**Q6：动态模板为什么不生效？**
常见原因：模板顺序在前面的规则先命中；`match_mapping_type` 看到的是推断后的类型（日期字符串是 `date`，不是 `string`）；模板只作用于动态字段，显式 mapping 不受影响。

**Q7：索引期和搜索期分析器可以不同吗？**
可以，`search_analyzer` 默认等于 `analyzer`。常见组合是索引 `ik_max_word`、搜索 `ik_smart`；短语查询可用 `search_quote_analyzer` 单独控制。两边 token 对不上就会漏召回。

**Q8：同义词应该索引期还是搜索期？**
优先搜索期 `synonym_graph`，可热更新、不用重建；索引期同义词用普通 `synonym`，改了必须 reindex。两者不要混用，否则新旧文档行为不一致。

**Q9：IK 词典热更新后，老数据为什么搜不到？**
热更新只改变查询切分与新文档写入；老文档倒排里没有新词 token。要覆盖老数据只能 reindex，或查询侧用同义词/别名兜底。

**Q10：object 数组为什么会交叉匹配？**
object 把数组元素平铺成多值字段，丢失「同一对象」边界；`product=手机` 与 `color=white` 可以来自不同元素。需要对象内独立就用 nested。

**Q11：nested 的代价是什么？**
每个子对象是独立 Lucene 文档，更新一个子对象要重写整个父文档块；查询要做 block join；有 `nested_objects.limit` 等上限；聚合/排序/高亮都要显式走 nested。

**Q12：mapping 爆炸的默认上限和防御？**
`total_fields.limit` 默认 1000，字段/对象/别名/runtime 字段都计入。防御：显式 mapping + strict、`flattened` 收敛未知键、`dynamic: false`、`ignore_dynamic_beyond_limit`、`subobjects: false`；不要靠调大上限解决。

**Q13：为什么字段类型不能改？**
Lucene 段按类型编码（postings/points/doc_values），改类型要重写所有段与文档；ES 不提供就地 ALTER，标准做法是别名 + 新索引 + reindex + 原子切换。

**Q14：`_reindex` 怎么做到不停机？**
`_reindex` 本身不追增量；要配合双写或切别名前短暂停写。参数上用 `slices` 并行、`requests_per_second` 限速、`conflicts: proceed` 处理冲突、`wait_for_completion: false` + Task API 跟踪。

---

## 12. 参考资料

官方文档（Elastic 9.5 / 9.x 文档站，2026-11 核验）：

- Mapping 总览：<https://www.elastic.co/docs/manage-data/data-store/mapping>
- 动态映射与动态模板：<https://www.elastic.co/docs/manage-data/data-store/mapping/dynamic-mapping>
- 动态字段推断规则（含 `dynamic_date_formats` 默认值）：<https://www.elastic.co/guide/en/elasticsearch/reference/8.19/dynamic-field-mapping.html>
- `dynamic` 参数四档：<https://www.elastic.co/docs/reference/elasticsearch/mapping-reference/dynamic>
- mapping 参数索引：<https://www.elastic.co/docs/reference/elasticsearch/mapping-reference/mapping-parameters>
- keyword 与 `ignore_above`：<https://www.elastic.co/docs/reference/elasticsearch/mapping-reference/keyword>、<https://www.elastic.co/docs/reference/elasticsearch/mapping-reference/ignore-above>
- mapping 上限设置：<https://www.elastic.co/docs/reference/elasticsearch/index-settings/mapping-limit>
- `_source` 与 synthetic source：<https://www.elastic.co/docs/reference/elasticsearch/mapping-reference/mapping-source-field>
- `flattened`：<https://www.elastic.co/docs/reference/elasticsearch/mapping-reference/flattened>
- `join`（parent-join）：<https://www.elastic.co/docs/reference/elasticsearch/mapping-reference/parent-join>
- `synonym_graph`：<https://www.elastic.co/docs/reference/text-analysis/analysis-synonym-graph-tokenfilter>
- `_analyze` API：<https://www.elastic.co/docs/api/doc/elasticsearch/operation/operation-indices-analyze>
- `_reindex` API：<https://www.elastic.co/docs/api/doc/elasticsearch/operation/operation-reindex>
- 9.0 迁移与升级：<https://www.elastic.co/docs/deploy-manage/upgrade/deployment-or-cluster>
- Lucene Snowball 升级 issue：<https://github.com/apache/lucene/issues/13209>

第三方插件（非 ES 内置，版本需与 ES 主版本对齐）：

- IK 分词：<https://github.com/infinilabs/analysis-ik>（原 `medcl/elasticsearch-analysis-ik`）
- 拼音：<https://github.com/infinilabs/analysis-pinyin>（原 `medcl/elasticsearch-analysis-pinyin`）

源码锚点（elastic/elasticsearch `main` 分支，2026-11-30 核对；行号会漂移，按方法名检索）：

- `server/src/main/java/org/elasticsearch/index/mapper/MapperService.java`：`INDEX_MAPPING_TOTAL_FIELDS_LIMIT_SETTING`（约 155 行）、`INDEX_MAPPING_DEPTH_LIMIT_SETTING`（约 190 行）、`merge`（约 455/601 行）
- `.../index/mapper/DocumentMapper.java#parse(SourceToParse)`（约 119 行）
- `.../index/mapper/ObjectMapper.java#parse(String, Map, MappingParserContext)`（约 721 行）
- `.../index/mapper/DynamicTemplate.java`：`MatchType#matches` 实现 `match`/`unmatch`/`path_match`
- `.../index/mapper/NestedObjectMapper.java`、`KeywordFieldMapper.java`、`TextFieldMapper.java`
- `.../index/mapper/SourceFieldMapper.java`：`Mode` 枚举（约 82 行，`STORED`/`SYNTHETIC`）
- `.../cluster/metadata/MetadataIndexTemplateService.java#putComponentTemplate`（约 276 行）、`#putIndexTemplateV2`（约 592 行）
- `.../index/reindex/ReindexRequest.java`：slices/限速/冲突参数
- Lucene `org.apache.lucene.analysis.synonym.SynonymGraphFilterFactory`（Lucene 侧，不在 ES 仓库）

口径说明：`nested_fields.limit` 在 9.5 文档中默认值为 100（8.x 为 50），本文按 9.5 口径；`ignore_above` 的 256 仅指动态 `.keyword` 子字段，显式 keyword 默认值以 9.5 keyword 文档为准；IK/拼音默认参数取自各自仓库 README，插件行为随版本变化，落地前用 `_analyze` 复核。

---

## 附：一页速记

1. **mapping = 不可变的文档模型**：可增量加字段，类型不能改；没有外键/唯一/事务；`dynamic: strict` 只校验字段名。
2. **`_source` 是重建的唯一退路**：get/update/reindex/脚本都靠它；关掉省存储但失去可迁移性；9.0 起可配 synthetic（需订阅）。
3. **`_all` 是 7.0 移除（6.0 废弃），`_type` 是 8.0 移除**——别把两个时间点说反。
4. **动态推断**：字符串 → text + `.keyword`；日期探测默认开、数字探测默认关；数组看第一个非 null；`dynamic: runtime` 的字符串是 keyword。
5. **dynamic 四档**：true 加字段、runtime 加 runtime 字段、false 忽略但留 `_source`、strict 拒文档；false 补 mapping 后仍需 reindex。
6. **动态模板按顺序第一个命中生效**；`match_mapping_type` 看到的是推断后的类型，日期字符串不会走 `string` 分支。
7. **text 搜、keyword 精确/排序/聚合**；term 不分词，查 text 常 0 命中；`ignore_above: 256` 只属于动态 `.keyword` 子字段。
8. **分析器三件套**：char_filter → tokenizer → token_filter；索引期 `ik_max_word`、搜索期 `ik_smart` 是常见组合；两边 token 必须对得上。
9. **同义词放搜索期**：`synonym_graph` + `updateable: true` + `_reload_search_analyzers`；索引期同义词用 `synonym`，改了必须 reindex。
10. **中文按字切的后果**：standard 把「南京」切成「南」「京」，match 会假命中、term 永不命中；生产用 IK + 自定义词典。
11. **IK 热更新只影响查询与新文档**：老文档要 reindex 才能被新词命中；远程词典靠 `Last-Modified`/`ETag` 判断更新。
12. **object 数组会交叉匹配**；nested 每个对象独立 Lucene 文档，更新整块、查询更贵、有上限；`flattened` 兜未知键但全是字符串、不支持高亮。
13. **mapping 爆炸**：`total_fields.limit` 默认 1000；防御靠显式 mapping、`flattened`、`dynamic: false`、`ignore_dynamic_beyond_limit`，不是调大上限。
14. **改类型 = 重建**：别名 + 新索引 + `_reindex`（slices/限速/冲突）+ 原子 `_aliases`；reindex 不追增量，要双写或短暂停写。
15. **分析器变更必须 reindex**：`PUT _mapping` 改 analyzer 不报错，但老文档 token 不变；9.0 Snowball 升级就是官方明示的案例。

**一句话**：Elasticsearch 的搜索质量不是查询时调出来的，而是**写入时用 mapping 定结构、用分析器定 token、用别名和模板预留重建路径**换来的——每一次「先这样，以后再改」的 mapping 决定，最终都要用一次 reindex 偿还。

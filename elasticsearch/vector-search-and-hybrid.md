# 向量检索、HNSW 与混合检索：从 embedding 到 RRF 的召回链路

> 一句话概括：Elasticsearch 的向量检索不是「装个 embedding 插件」，而是把 **Lucene 的段级 HNSW 图 + 量化编码 + 过滤感知遍历** 嵌进倒排索引体系，再用 **kNN / RRF / linear retriever** 与 BM25 拼成一条召回链——每一步都在用召回率换内存、延迟或准确率，能不能说清这笔交换的边界，决定了你是「会调 `k`」还是「懂向量检索」。

预计阅读时间：大约 100 分钟

所属主题：[Elasticsearch 常见面试题总结](summary.md)

版本基线：本文以 **Elasticsearch 9.5**（2026-11-23 补丁 9.5.7）为基线，9.0 起底层为 **Lucene 10 + JDK 21**。关键时间线：BBQ 在 8.16 技术预览、9.0 GA；`semantic_text` 9.0 GA；`rank_vectors` 9.0 起 **Preview**（官方 `applies_to` 口径，不是 GA）；DiskBBQ（`bbq_disk`）9.2 引入；**9.2 起新建索引默认把向量排除出 `_source`**；9.5 引入 `vectordb_document` 索引模式与 DiskBBQ 自动校准。倒排与段结构见 [倒排索引与 Lucene](inverted-index-and-lucene.md)，BM25 与打分见 [Query DSL、BM25 与相关性排序](query-dsl-and-scoring.md)。

---

## 0. 阅读路线

| 读者 | 建议阅读 | 关注点 |
| --- | --- | --- |
| 初级 / 刚接向量需求 | 1、2.1、3.1~3.2、7.1、第 12 章 Q1~Q3 | 会建 `dense_vector`、会写 `knn`、知道 `k` 与 `num_candidates` 各管什么 |
| 中级 / 做 RAG 与语义搜索 | 2、3、5.2~5.3、6、7、8.1~8.3 | 量化与 rescore、过滤后召回、RRF 与 linear 的差别、`semantic_text` 边界 |
| 高级 / 准备面试 | 4、5.3~5.5、6.2~6.4、9、11 | HNSW 分层与参数三角、段级图与合并、内存账本、量化的召回代价 |
| 资深 / 做选型与容量规划 | 5.5、9、10、11.3~11.5 | ES 与专用向量库的边界、1000 万级容量估算、运维税 |

目录：

1. 语义检索基础：embedding、维度与相似度
2. `dense_vector` 映射：参数、类型与默认值
3. kNN 查询：参数、精确与近似、与 query 组合
4. HNSW 原理：分层图、参数三角与内存账本
5. 量化：int8、int4、BBQ 与 DiskBBQ
6. 过滤后搜索：pre-filter、ACORN 与暴力回退
7. 混合检索：BM25 + kNN、RRF、linear 与 rescore
8. `semantic_text`、EIS 与稀疏/多向量检索
9. 规模与运维：容量、段合并与自动校准
10. 选型：ES 向量库 vs 专用向量库
11. 边界与反例
12. 高频追问集
13. 参考资料与核验锚点

全文用一个小索引贯穿示例（向量维度取 4 只为可读，真实模型通常是 384~3072 维）：

```json
PUT /kb-articles
{
  "settings": { "number_of_shards": 1, "number_of_replicas": 0 },
  "mappings": { "properties": {
    "title":        { "type": "text" },
    "category":     { "type": "keyword" },
    "tenant_id":    { "type": "keyword" },
    "published_at": { "type": "date" },
    "embedding": {
      "type": "dense_vector", "dims": 4, "similarity": "cosine",
      "index_options": { "type": "int8_hnsw", "m": 16, "ef_construction": 100 },
      "rescore_vector": { "oversample": 3.0 }
    }
  } }
}
```

```json
POST /kb-articles/_bulk
{"index":{"_id":"1"}}
{"title":"倒排索引与段合并","category":"search","tenant_id":"t1","published_at":"2026-01-10","embedding":[0.90,0.10,0.20,0.30]}
{"index":{"_id":"2"}}
{"title":"向量检索的召回率","category":"vector","tenant_id":"t1","published_at":"2026-03-02","embedding":[0.10,0.92,0.15,0.25]}
```

---

## 1. 语义检索基础：embedding、维度与相似度

### 1.1 embedding 把「语义」变成可比较的方向

**结论**：embedding 是一个把文本/图片映射到高维实数向量的函数，语义相近的输入在向量空间里方向接近；检索的本质是「在同一个模型、同一套归一化下找最近邻」，模型一换，向量空间就整体失效。

**机制**：双塔模型分别编码 query 与 document，检索时只算向量距离、不算 token 交互，所以可以预计算、可以上 ANN 索引。维度是模型输出的一部分：常见 384（MiniLM/E5-small）、768（BGE-base、E5-base）、1024（BGE-large、voyage-code）、1536/3072（OpenAI `text-embedding-3-*`，支持降维）。向量本身没有「含义」，含义来自训练分布——同一个词在不同模型里的近邻可能完全不同。

**边界**：embedding 擅长「语义相似」，不擅长精确串匹配——错误码、订单号、配置键、人名在向量空间里几乎没有稳定表示，这类查询必须留给 BM25/term（见第 7 章）。

**实践/追问**：选模型先看「你的语言 + 你的领域」上的召回评测，而不是通用榜单；同一索引内**写入与查询必须同模型、同维度、同归一化**。追问：换模型怎么办？→ 新建索引、全量重嵌、别名切换，不能原地混写（见 11.5）。

### 1.2 三种相似度与它们的分数映射

**结论**：`dense_vector` 支持 `cosine`、`dot_product`、`l2_norm`（以及历史选项 `max_inner_product`）；三者对「向量是否要归一化」的要求不同，`_score` 的映射也不同，**排序可能等价，但分数不可直接跨字段相加**。

| `similarity` | 距离/内积 | `_score` 映射 | 对输入的要求 | 适用 |
| --- | --- | --- | --- | --- |
| `cosine` | `1 - cos(q,v)` | `(1 + cos(q,v)) / 2`，落在 `[0,1]` | 写入时 ES 自动归一化为单位向量；零向量不允许 | 文本 embedding 默认 |
| `dot_product` | `q·v` | `(1 + q·v) / 2` | **要求单位向量**；ES 不会替你归一化 | 已归一化的模型 |
| `l2_norm` | `‖q-v‖²` | `1 / (1 + ‖q-v‖²)` | 无 | 图像/未归一化特征；`bit` 走 Hamming |
| `max_inner_product` | `q·v` | 负值 `1/(1-ip)`，非负 `ip+1` | 不要求归一化 | 兼容旧映射；新代码不用 |

**机制**：`cosine` 把归一化放在**写入时**做一次，查询向量也在查询时归一化，线上只算点积；`dot_product` 把归一化的责任交给调用方，换来「分数就是内积」的可解释性。

**边界**：`dot_product` 写入非单位向量**不会报错**，但分数会被向量模长放大，长文档/高范数向量系统性占优——这是「模型一样、排序却不对」的常见原因。`bit` 向量只支持 `l2_norm`（内部按 Hamming 距离算，`_score = (numBits - hamming) / numBits`）；`byte` 向量的 `dot_product` 分数是 `0.5 + ip/(32768 × dims)`，与 float 映射不同。

**实践/追问**：文本检索统一 `cosine` 最省心；模型输出已 L2 归一化时，`dot_product` 与 `cosine` 排序一致，可按压测选快的。追问：为什么 `_score` 不能直接和 BM25 相加？→ BM25 无上界、cosine 有界，量纲不同（见 7.2）。

### 1.3 归一化与 `max_inner_product` 的状态

**结论**：归一化不是「可选优化」，而是**相似度语义的一部分**：`cosine` 由 ES 代劳，`dot_product` 必须自己保证；`max_inner_product` 在 9.5 映射文档中**仍是合法取值、未标注 deprecated**，但它与 `dot_product` 排序等价、分数映射更绕，新代码没有理由再选。

**机制**：

```text
cosine：v ← v / ‖v‖₂（写入时）；q ← q / ‖q‖₂；score = (1 + q·v)/2
dot_product：不做变换；score = (1 + q·v)/2，q·v 可能远超 1
l2_norm：不做变换；score = 1/(1 + ‖q-v‖²)，对模长敏感
```

`max_inner_product` 与 `dot_product` 都算内积，区别只在分数：`q·v=0.8` 时前者 `1.8`、后者 `0.9`；`q·v=-0.5` 时前者 `0.667`、后者 `0.25`——单调性相同，但前者不保证落在 `[0,1]`。

**边界**：零向量在 `cosine` 下会报错，全零 embedding 往往意味着模型调用失败，应在入库前拦截；`cosine` 的归一化有损（只保留方向），依赖模长的任务要用 `dot_product` 并自己保留模长。

**实践/追问**：在 embedding 服务侧统一做一次 L2 归一化，索引侧用 `cosine` 或 `dot_product` 都不会错；不要把「有的字段归一化、有的没有」带进同一个 RRF/linear 融合。追问：`max_inner_product` 会被移除吗？→ 官方目前没有时间表，本文只按 9.5 文档口径陈述。

---

## 2. `dense_vector` 映射：参数、类型与默认值

### 2.1 参数全景

**结论**：一个 `dense_vector` 字段只有五组决策——**维度、元素类型、相似度、是否索引、索引用什么算法与量化**；`dims` 与 `element_type` 决定存储，`similarity` 决定打分，`index_options` 决定召回方式与内存。

| 参数 | 默认 | 取值/上限 | 说明 |
| --- | --- | --- | --- |
| `dims` | 首个写入向量的长度 | **≤ 4096** | 必须与模型输出一致；建索引后不可改 |
| `element_type` | `float` | `float` / `bfloat16` / `byte` / `bit` | `bfloat16` 9.3 GA，2 字节/维；`bit` 维度须为 8 的倍数 |
| `similarity` | `cosine`（`bit` 为 `l2_norm`） | 四种（见 1.2） | 仅 `index: true` 时可设 |
| `index` | `true` | `true` / `false` | `false` 只存不算，不能 kNN |
| `index_options.type` | 见 2.4 | `flat` / `hnsw` / `int8_*` / `int4_*` / `bbq_*` / `bbq_disk` | 仅 `index: true` 时可设 |
| `index_options.m` | `16` | HNSW 系专用，文档未给硬上限 | 每层邻居数 |
| `index_options.ef_construction` | `100` | HNSW 系专用，文档未给硬上限 | 建图时每节点候选队列长度 |
| `rescore_vector.oversample` | BBQ 默认 `3.0` | `>1 且 <10`，或 `0` 关闭 | 量化索引的过采样倍率 |

**边界**：`dims ≤ 4096` 是硬限制，3072 维模型已接近上限；`bfloat16` 不是 IEEE float16，尾数更少、动态范围更大，精度损失要用评测确认。

**实践/追问**：建索引前把「模型版本 + 维度 + 归一化方式 + 相似度」写进索引模板的 `_meta`，否则半年后没人说得清这个索引该用哪个模型查询。

### 2.2 `element_type`：float、bfloat16、byte、bit

**结论**：元素类型是**存储精度的第一道闸门**：`float` 4B/维、`bfloat16` 2B/维、`byte` 1B/维、`bit` 1/8B/维；但它与「量化索引」是两件事——`element_type` 决定原始存储格式，`index_options` 决定是否在原始向量之外再存一份量化码。

| 类型 | 每维字节 | 适用 | 注意 |
| --- | --- | --- | --- |
| `float` | 4 | 通用、精度优先 | 默认；1000 万 × 768 维 ≈ 30.7GB |
| `bfloat16` | 2 | 内存/磁盘敏感，9.3+ | 9.5 的 `vectordb_document` 模式默认用它 |
| `byte` / `bit` | 1 / 1/8 | 模型原生 int8 / 已二值化 | `byte` 只能配 `hnsw`/`flat`；`bit` 维度须为 8 的倍数、只支持 `l2_norm` |

**机制**：`byte`/`bit` 字段**不会**再被 `index_options` 自动量化（它们本身就是压缩表示）；`float`/`bfloat16` 才会走 int8/int4/BBQ 量化索引，原始 float 仍留在磁盘上供 rescore 用。

**边界**：`bfloat16` 的精度损失对「已经训练得很紧凑的 embedding」可能可见，尤其低维、区分度靠小幅差异的模型；上线前用同一批 query 对比 `float` 与 `bfloat16` 的 Recall@10。

**实践/追问**：模型服务已输出 int8 时，直接用 `element_type: byte` + `hnsw`，比「float 存进去再 int8 量化」少一次精度损失与磁盘放大。追问：`byte` 的 `cosine` 怎么算？→ 仍按浮点语义归一化后计算，但存储是 1 字节整数，务必确认模型的量化口径。

### 2.3 `index_options` 全景：从 flat 到 DiskBBQ

**结论**：`index_options.type` 是「召回算法 × 量化方式」的笛卡尔积：`flat` 系暴力精确、`hnsw` 系图近似；前缀 `int8`/`int4`/`bbq` 表示在 HNSW 或 flat 之上再加一层量化；`bbq_disk` 是 9.2 引入的磁盘聚类路线。

| 类型 | 算法 | 量化 | 内存倍数 | 典型场景 |
| --- | --- | --- | --- | --- |
| `flat` | 暴力扫描 | 无 | 1× | 小数据、合规/去重、召回基线 |
| `hnsw` | HNSW | 无 | 1× + 图 | 需要高召回、内存充足 |
| `int8_flat` / `int8_hnsw` | 暴力 / HNSW | int8 | 1/4× | 9.0 的 float 默认；低维/高召回 |
| `int4_flat` / `int4_hnsw` | 暴力 / HNSW | int4 | 1/8× | 内存极紧、可接受召回下降 |
| `bbq_flat` / `bbq_hnsw` | 暴力 / HNSW | 1 bit/维 | 1/32× | 9.1+ 高维默认；大规模首选 |
| `bbq_disk` | 层次 K-means + 磁盘 | 1/2/4/7 bit | 远低于 HNSW | 9.2+；内存受限的超大规模 |

**机制**：`int8`/`int4` 用标量量化把 float 映射到整数桶（Lucene `ScalarQuantizer` 按分位数定区间），`bbq` 用 1 bit/维做符号量化，`bbq_disk` 先把向量聚成小簇、簇心与倒排放在内存/磁盘，查询只扫最近的若干簇。

**边界**：`int4` 要求**偶数维**；`bbq` 要求**维度 > 64**；`bbq_disk` 官方标注需要 **Enterprise 订阅**。量化类型只支持 `float`/`bfloat16`，`byte`/`bit` 不能叠加。

**实践/追问**：先 `flat` 跑一份精确 top-k 作为基线，再换 `int8_hnsw`/`bbq_hnsw` 对比 Recall@k 与 P99；不要一上来就 `bbq_disk`——它的收益在「内存装不下 HNSW」时才明显。

### 2.4 默认值随版本变化：不要背错

**结论**：`float` 向量的默认 `index_options.type` 在 9.x 里改过三次，**「默认」取决于版本与维度**；生产上建议显式写死，不要依赖默认值。

| 版本 | 默认类型 | 条件 |
| --- | --- | --- |
| 9.0 | `int8_hnsw` | 所有 `float` |
| 9.1+ | `bbq_hnsw` | 维度 ≥ 384 |
| 9.1+ | `int8_hnsw` | 维度 < 384 |
| 9.4+ | `bbq_disk` | 当前许可可用时（否则回落到上面两档） |

**机制**：高维向量的 BBQ 召回损失相对可接受，且 32× 压缩收益最大；低维向量二值化后区分度不够，所以保留 int8。9.4 起把「磁盘聚类」作为默认，是因为大多数集群的内存增长远慢于向量增长。

**边界**：默认值变化**不会重写已有段**——老索引仍按建索引时的类型；要统一只能 reindex 或 force merge（见 9.3）。`bbq_disk` 的 GA 标注不一致：映射页同时出现 9.2 与 9.4 两个标签、优化指南另有 9.3 口径；以部署版本的 release notes 为准。

**实践/追问**：在索引模板里显式写 `index_options`，并把选择理由写进注释；追问：升级小版本会改变默认吗？→ 新建索引会，已有索引不会，升级后抽查 `GET /idx/_mapping`。

> 变更边界：`dims`、`element_type`、`similarity`、`index` 建索引后不可改；`index_options.type` 在 9.1+ 可按 `flat → int8_flat → int4_flat → bbq_flat → hnsw → int8_hnsw → int4_hnsw → bbq_hnsw` 升级，但旧段保持原类型，真正转换要 reindex 或 force merge；`m` 只能不变或增大。

---

## 3. kNN 查询：参数、精确与近似

### 3.1 顶层 `knn` 的参数

**结论**：一个 `knn` 子句只需要 `field` + `query_vector`；`k` 是「每个分片取多少」，`num_candidates` 是「每个段探索多少」（文档写作每分片，实现按段执行），`filter` 是「在遍历时就生效的前置过滤」，`boost` 只影响与其他子句合并时的权重。

| 参数 | 必填 | 默认 | 约束 | 作用 |
| --- | --- | --- | --- | --- |
| `field` | 是 | — | `dense_vector`（`semantic_text` 用 `knn` 查询） | 目标字段 |
| `query_vector` | 是 | — | 维度/类型与字段一致 | 查询向量；也可用 `query_vector_builder` |
| `k` | 否 | 请求 `size` | **≤ `num_candidates`** | 每个分片返回的最近邻数 |
| `num_candidates` | 否 | `1.5 × k`（无 `k` 时 `1.5 × size`） | **≤ 10000** | 每个段探索的候选数（文档写作每分片；近似搜索的 `ef` 预算） |
| `filter` | 否 | 无 | 单个 query 或数组（AND） | **前置过滤**，不参与打分 |
| `boost` | 否 | `1.0` | ≥ 0 | 与其他 `knn`/`query` 合并时的乘子 |
| `similarity` | 否 | 无 | 与字段 `similarity` 同口径 | 最低相似度阈值，先过滤再打分 |

**机制**：协调节点把请求发给每个分片；分片内**每个 segment 各自在自己的 HNSW 图上探索 `num_candidates` 个候选**，分片归并各段结果后保留 top `k`，协调节点再归并出全局 top `k`，最后按 `size` 截断。

**边界**：`k` 没有单独的「10000」常量，但因为 `k ≤ num_candidates ≤ 10000`，实际上限就是 10000；`num_candidates` 超过 10000 直接报错。`k` 设得比 `size` 大不会多返回，只会多算。

**实践/追问**：RAG 的典型写法是 `k: 50~100`、`num_candidates: 200~500`，再交给 rerank；追问：`k` 是全局还是分片？→ **分片级**，全局结果是归并后的 top `k`，这也是「分片越多、同样 `k` 越容易漏」的原因。

### 3.2 `k` 与 `num_candidates`：召回率的两个旋钮

**结论**：`k` 决定「要几名」，`num_candidates` 决定「找得多努力」；提高 `num_candidates` 通常提升召回，但延迟近似线性上升，且超过一定值后收益递减。

| 调整 | 召回 | 延迟 | 内存/CPU | 什么时候调 |
| --- | --- | --- | --- | --- |
| `k` ↑ | 不变（只是多返回） | ↑（归并与 rescore 变多） | ↑ | 下游 rerank 需要更多候选 |
| `num_candidates` ↑ | ↑ | ↑ | ↑（图遍历更多节点） | 召回不达标、过滤选择性强 |
| `m` ↑（建索引） | ↑ | 查询略↑ | 图内存线性↑ | 高召回、内存充足 |
| `ef_construction` ↑ | ↑（建图质量） | 查询不变 | 建索引 CPU/时间↑ | 一次性建索引、追求高召回 |

**机制**：HNSW 查询在每层做 beam search，第 0 层的 beam 宽度近似由 `num_candidates` 决定；候选越多，越不容易被「局部最近」困住，但每多访问一个节点都要算一次距离。

**边界**：`num_candidates` 在实现上是**每段级**的（ES 文档写成「每个分片考察数」是逻辑口径）：分片内每个 segment 各自探索 `num_candidates` 个候选，分片再把各段结果归并保留 top `k`。所以**段越多，图越多、总探索量越大、延迟越高**——单段探索量并不因段多而变浅，增加的是总工作量；force merge 减少段/图数量，主要收益是降低延迟，并让更大的段图更完整、跨段近似合并更少（见 4.5）。

**实践/追问**：先用 `flat` 算精确 top-10 作为 ground truth，再扫 `num_candidates ∈ {50,100,200,500,1000}` 画 Recall@10–P99 曲线，选拐点；不要凭感觉写 `num_candidates: 10000`。

### 3.3 精确搜索：flat、`dense_vector` 查询与 `script_score`

**结论**：需要 100% 召回时有三条路——**`index_options: flat`**（字段级，查询仍用 `knn`）、**`dense_vector` 查询**（9.x 的精确 kNN 查询）、**`script_score` + `cosineSimilarity`**（最灵活、最慢，能与其他函数组合）。

| 方式 | 召回 | 代价 | 适用 |
| --- | --- | --- | --- |
| `index_options: flat` + `knn` | 精确 | 每段全扫，O(N·d) | 小数据、需要精确的线上查询 |
| `dense_vector` 查询 | 精确 | 同上，语法更贴近 `knn` | 想保留 `knn` 参数语义的精确检索 |
| `script_score` + `cosineSimilarity` | 精确 | 脚本逐文档打分，无法用 ANN | 向量分与业务函数组合、离线评估 |
| `script_score` + `maxSimDotProduct` | 精确（后期交互） | 候选 × 每文档向量数 × 查询向量数 | `rank_vectors` 重排（见 8.6） |

**机制**：`flat` 把向量按 doc values 顺序存放，查询时逐条算距离；`script_score` 走通用脚本框架，除了距离还要付脚本解释/编译与函数调用开销，通常比 `flat` 慢一个量级。

**边界**：`script_score` 的 `query` 子句先做召回，若 `query` 是 `match_all` 就是全表扫，线上不要对百万级索引裸跑；`flat` 的精确只保证「在 live docs 上精确」，删除的文档仍占存储。

**实践/追问**：小索引（每分片 < 10 万向量）直接用 `flat` 往往比 HNSW 更快且零召回损失；9.4+ 还有 `flat_index_threshold`，可让小段自动跳过建图。追问：`script_score` 能用 ANN 吗？→ 不能，ANN 只在 `knn`/`dense_vector` 查询里。

### 3.4 `knn` 与 `query` 组合：disjunction + 分数相加

**结论**：顶层 `knn` 与 `query` 是**逻辑或（disjunction）**关系，最终分数是两路分数按 `boost` 加权后**相加**；多个 `knn` 子句同理，各自有 `k` 与 `boost`。

```json
POST /kb-articles/_search
{
  "query": { "match": { "title": { "query": "向量 召回", "boost": 0.9 } } },
  "knn": { "field": "embedding", "query_vector": [0.12, 0.90, 0.18, 0.28],
           "k": 5, "num_candidates": 50, "boost": 0.1 },
  "size": 10, "_source": false, "fields": ["title", "category"]
}
```

**机制**：`score = 0.9 × BM25 + 0.1 × knn_score`；`knn` 先取全局 top `k`（跨分片归并），再与 `query` 的命中做并集，最后按 `size` 截断。

**边界**：两个分数**量纲不同**（BM25 无上界、cosine 在 `[0,1]`），`boost` 只能手工调，换一批数据就可能失衡；官方也建议「需要稳定融合时用 `rrf` 或 `linear` retriever」（见 7.2）。如果把权限条件写成 `bool.should` 里的 `term`，它会变成「命中权限词就加分」而不是「没权限就排除」——这是权限泄漏的经典 bug。

**实践/追问**：如果只是「过滤 + 向量」，把条件放进 `knn.filter`，不要写成 `bool.filter` 的兄弟节点；要做「关键词 + 语义」的稳定融合，直接上 RRF。追问：组合时 `k` 还要等于 `size` 吗？→ 不需要，`k` 是向量路贡献的候选数。

> 聚合陷阱：kNN 查询上的聚合只作用于**每个分片的前 `k` 篇**，总样本是 `k × 分片数`，不是全量；拿它做「类目分布」会系统性偏小，需要全量统计时改用 filter-first 或两步查询。

---

## 4. HNSW 原理：分层图、参数三角与内存账本

### 4.1 分层图：用「高速公路」把近邻搜索降到对数级

**结论**：HNSW（Hierarchical Navigable Small World）是一张**多层 proximity graph**：上层稀疏、跨度大，下层稠密、精度高；查询从最高层入口点开始贪心下降，到第 0 层再做 beam search。

```mermaid
flowchart LR
    subgraph L2["L2：最稀疏，跨度最大"]
        direction LR
        a2((入口)) --> b2((节点)) --> c2((节点))
    end
    subgraph L1["L1：中等密度"]
        direction LR
        a1((入口)) --> b1((节点)) --> c1((节点)) --> d1((节点))
    end
    subgraph L0["L0：全量向量 + 每节点最多 2M 条边"]
        direction LR
        a0((入口)) --> b0((节点)) --> c0((节点)) --> d0((节点)) --> e0((节点))
    end
    a2 -.->|"贪心下降"| a1
    b2 -.->|"跨层边"| d1
    a1 -.->|"贪心下降"| a0
    c1 -.->|"跨层边"| e0
```

**机制**：每个新节点以 `ml = 1 / ln(M)` 的概率衰减被分配到某一层，层数越高节点越少（Lucene `HnswGraphBuilder` 的 `getRandomGraphLevel`）；第 0 层包含全部节点，每节点最多 `2M` 条边，上层每节点最多 `M` 条边；查询在当前层反复走到「距离更近的邻居」，走不动就下降一层。

**边界**：分层只保证**期望**对数复杂度，不保证最坏；图的质量依赖建图时的 `ef_construction` 与多样性裁剪，建得差会让查询在局部绕圈。

**实践/追问**：面试常问「为什么不用单层 NSW」——单层图在低维/高维都会有「局部陷阱」，分层用长边先跳到目标区域，把搜索步数从 O(N^{1/d}) 降到 O(log N) 量级。追问：入口点怎么选？→ 最高层的任意节点（通常是第一个插入的节点或随机点）。

### 4.2 插入与查询：贪心下降 + beam search

**结论**：插入分三步——**从顶层贪心找到插入位置 → 在目标层用 beam search 收集 `ef_construction` 个候选 → 按「多样性启发式」选 `M` 个邻居连边**；查询在最高层做宽度 1 的贪心，到第 0 层做宽度为 `num_candidates` 的 beam。

```text
insert(q): 逐层 greedy 到 target+1；在 target..0 每层
            candidates = search_layer(q, ef_construction)
            connect(q, select_diverse(candidates, M))   # 双向连边并裁剪

search(q,k,ef=num_candidates):
            results = 大小 k 的最大堆；visited = 大小 ef 的最小堆
            while visited 非空：弹出最近 c；若比 results 最差还远则停；
            否则把 c 的邻居入 visited 并维护 results
```

**机制**：`select_diverse` 不是简单取最近的 `M` 个，而是「候选 c 与已选集合中任一节点的距离 < c 与 q 的距离」时跳过——这条启发式让边分布更均匀，避免所有边都指向同一个簇，从而提升长距离跳跃能力。

**边界**：`ef_construction` 越大，候选越多、图越好，但建索引越慢、内存峰值越高；`M` 越大，连通性越好，但每条边都要存，内存线性上升。Lucene 的默认值是 `M=16`、`beamWidth=100`（源码常量 `DEFAULT_MAX_CONN=16`、`DEFAULT_BEAM_WIDTH=100`）。

**实践/追问**：建索引慢的常见原因是 `ef_construction` 调得过高（如 500）而 `m` 没动；先把 `m` 提到 24~32，再看 `ef_construction`。追问：为什么第 0 层是 `2M`？→ 底层节点最多，需要更多边保证连通与召回；上层节点少，`M` 条足够。

### 4.3 参数三角：召回率、延迟、内存

**结论**：HNSW 的三个参数各自控制一个角——`m` 控**内存与连通性**，`ef_construction` 控**建图质量与建索引成本**，`num_candidates`（查询期 `ef`）控**查询召回与延迟**；没有「全都好」的配置。

| 参数 | 提高它 | 召回 | 查询延迟 | 内存 | 建索引成本 |
| --- | --- | --- | --- | --- | --- |
| `m` | 16 → 32 | ↑ | 略↑ | **线性↑**（`n×4×m`） | ↑ |
| `ef_construction` | 100 → 200 | ↑ | 不变 | 建图峰值↑ | **明显↑** |
| `num_candidates` | 100 → 500 | ↑ | **线性↑** | 不变 | 不变 |

**机制**：内存账本近似为 `n × d × bytes_per_dim + n × 4 × m`；查询成本近似为「访问节点数 × 距离计算成本」，单段访问节点数与 `num_candidates` 同阶，分片总成本再按段数累加。

**边界**：`m` 的收益在 16→32 明显，32→64 递减；`ef_construction` 超过 200 后收益也很小。真正的瓶颈往往是**段数**与**过滤选择性**，而不是这三个参数。

**实践/追问**：调参顺序是「先定 `m`（按内存预算）→ 再定 `ef_construction`（按建索引时间）→ 最后扫 `num_candidates`（按召回目标）」。追问：为什么 `m` 对查询延迟影响不大？→ 查询只走当前节点的邻居，`m` 增大只是每步多比较几个候选。

### 4.4 内存账本：1000 万 × 768 维到底要多少

**结论**：向量检索的内存分两块——**原始/量化向量**与**HNSW 图**；官方估算公式是 `向量字节 = n × d × 每维字节`、`图字节 = n × 4 × m`，两者相加才是常驻工作集（不含副本）。

| 配置（1000 万 × 768，`m=16`） | 向量内存 | 图内存 | 合计 | 相对 float |
| --- | --- | --- | --- | --- |
| `float` + `hnsw` | 10,000,000 × 768 × 4 = **30.72GB** | **0.64GB** | **31.36GB** | 1× |
| `bfloat16` + `hnsw` | 15.36GB | 0.64GB | 15.99GB | 0.51× |
| `int8_hnsw` | 7.68GB | 0.64GB | 8.32GB | 0.27× |
| `int4_hnsw` | 3.84GB | 0.64GB | 4.48GB | 0.14× |
| `bbq_hnsw` | 0.96GB | 0.64GB | **1.60GB** | 0.05× |

**机制**：图的大小只与 `n` 和 `m` 有关，与维度无关；所以维度越高，量化收益越大。到了 BBQ，**图反而占了 40%**——这时再降维度收益有限，降 `m` 或换 DiskBBQ 更有效。

**边界**：这是**单副本**估算，副本数要乘；JVM heap 不装向量（mmap 到 page cache），但 page cache 不够就会频繁读盘，P99 直接崩。ES 官方估算把第 0 层的 `2M` 边简化为 `m`，实际 Lucene 第 0 层最多 `2M` 条边，所以 `n×4×m` 应视为**下限/经验值**。

**实践/追问**：容量规划按「向量 + 图 + 20% 余量」申请 off-heap/page cache，不要把向量算进 JVM heap。追问：`m=32` 会怎样？→ 图内存翻倍到 1.28GB（1000 万条），召回提升但收益递减。

### 4.5 段级 HNSW 与 merge：为什么段越少越快

**结论**：Lucene 的 HNSW 图是**段级**的——每个 segment 一张图，查询要在**每个段**的图上各自探索 `num_candidates` 个候选、各取 top-k，再在分片内归并、协调节点跨分片归并；**段越多，图越多、总探索量越大、延迟越高**，跨段近似归并也越多。

**机制**：写入产生新段、后台 merge 把多个小段合成大段；合并时向量随文档写入新段，**图在新段上重建**（Lucene 的 concurrent merge builder），旧段的图随之删除。

**边界**：merge 是重 I/O 操作，`forcemerge` 会阻塞/限流合并并可能打满磁盘；对持续写入的索引做 `forcemerge` 通常得不偿失。默认 `index.merge.policy.max_merged_segment` 是 `5GB`，对高维向量偏小，官方建议可调到 `10GB`~`20GB`。

**实践/追问**：只读索引（如离线知识库快照）可以 `POST /idx/_forcemerge?max_num_segments=1`，把段降到 1 个；写入型索引靠「批量导入时 `refresh_interval: -1` + 足够大的 indexing buffer」减少小段。追问：`forcemerge` 能提升召回吗？→ 主要是降延迟：段/图变少、总探索量下降，且大段图更完整、跨段近似归并更少，召回通常也会略升，但机制不是让单段探索更深。

> 源码锚点：`HnswGraphBuilder` 的 `DEFAULT_MAX_CONN=16`、`DEFAULT_BEAM_WIDTH=100`、第 0 层 `2M` 边，`ScalarQuantizer` 的 `bits ≤ 8` 与 25,000 采样上限，完整对照表见 13.2。

---

## 5. 量化：int8、int4、BBQ 与 DiskBBQ

### 5.1 为什么量化，以及 int8/int4/BBQ 的机制

**结论**：向量检索的成本主要是**内存带宽与 page cache**，不是 CPU；把 4 字节/维压到 1 字节、半字节甚至 1 bit，是在「召回略降」与「内存降 4~32 倍」之间做交换。int8 是标量量化（4×）、int4 是半字节标量量化（8×）、BBQ 是二值量化（1 bit/维，32×）。

| 方案 | 每维比特 | 压缩比 | 机制 | 召回特点 |
| --- | --- | --- | --- | --- |
| int8 | 8 | 4× | 按分位数把 float 映射到 0~255 | 损失小，通常 <1~2 个点 |
| int4 | 4 | 8× | 映射到 0~15 | 损失中等，低维更明显 |
| BBQ | 1 | 32× | 每维取符号位（±1） | 损失大，靠过采样 + rescore 拉回 |

**机制**：Lucene 的 `ScalarQuantizer` 先用样本估计 `minQuantile`/`maxQuantile`（默认最多采样 25,000 条向量），再线性映射；BBQ 把每个维度二值化，距离用位运算加速（Hamming/异或 + popcount）。量化负责「找得广」，rescore 负责「排得准」。

**边界**：量化不是无损压缩，召回一定下降；官方给的倍数是**内存**倍数，不是精度倍数；磁盘反而会增加（原始 float 仍要保留用于 rescore，int8 +25%、int4 +12.5%、BBQ +3.1%）。`int4` 要求偶数维，`bbq` 要求维度 > 64；二值化对「各维尺度差异大」的模型不友好，最好先归一化/白化。

**实践/追问**：384/768/1024 维优先 `bbq_hnsw` + `oversample: 3.0`；维度 <384 先试 `int8_hnsw`，不要硬上 BBQ。追问：int4 为什么是 8×？→ int8 是 1 字节/维，int4 是半字节/维，相对 float 的 4 字节就是 8×。

### 5.2 过采样 + rescore：把召回「买」回来

**结论**：量化索引的查询分两阶段——**用量化码召回 `k × oversample` 个候选**，再**用原始 float 对这批候选重新打分**取 top-k；`oversample` 越大，召回越接近 float，延迟与磁盘读越高。

| 参数 | 位置 | 默认 | 约束 | 说明 |
| --- | --- | --- | --- | --- |
| `rescore_vector.oversample` | mapping 或查询 | `bbq_hnsw` 为 `3.0`；int8/int4 不默认开 | `>1 且 <10`，或 `0` 关闭 | 候选放大倍数；查询级覆盖 mapping |
| `on_disk_rescore` | mapping | `false`（9.3 Preview） | 仅量化 HNSW / bbq_disk | 从磁盘读原始向量，省内存 |
| `num_candidates` | `knn` 子句 | `max(1.5k, k×oversample)` | ≤10000 | 量化候选的访问预算 |

**机制**：`num_candidates` 会自动被抬到 `max(num_candidates, k × oversample)`，保证过采样后的候选都进入 rescore；rescore 读磁盘上的 `.vec` 原始向量（或 `on_disk_rescore` 的按需读），不占常驻内存。

**边界**：`oversample` 不是越大越好——超过 5 之后召回曲线趋平，延迟却线性上升；BBQ 的召回上限受「量化阶段是否把正确候选捞进 top `k×oversample`」限制，`num_candidates` 再大也救不回没进候选的文档。

**实践/追问**：BBQ 调参顺序是「先 `oversample: 3` → 再 `num_candidates: 200~500` → 最后看 Recall@10 是否达标」。追问：为什么 int8 默认不 rescore？→ int8 量化误差小，默认召回已可接受，开 rescore 反而增加磁盘读。

### 5.3 DiskBBQ：把「图」换成「磁盘上的簇」

**结论**：DiskBBQ（`bbq_disk`，9.2 引入）用**层次 K-means 把向量聚成小簇**，簇心与倒排索引放在内存/磁盘，查询只读「离 query 最近的若干簇」的量化向量；它不要求整张图常驻内存，适合「内存装不下 HNSW」的超大规模。

| 参数 | 默认 | 说明 |
| --- | --- | --- |
| `cluster_size` | `384` | 每簇向量数；越小越准、越慢 |
| `default_visit_percentage` | 每 100 万向量约 `1%` | 查询访问的簇比例；`0` 表示按 `num_candidates` 推算 |
| `bits` | `1` | 可取 `1`/`2`/`4`/`7`；`bits=1` 默认 3.0× 过采样，`2` 为 1.5×，`4`/`7` 关闭过采样 |
| `precondition` | `false` | 随机正交投影，建索引后不可改 |
| `auto_calibrate` | 9.5 默认 `false` | 按合并后的段自动选编码/过采样/预处理 |

**机制**：查询先找最近的簇心，再读这些簇的倒排与量化码做簇内打分，最后用原始向量 rescore。

**边界**：DiskBBQ 在召回 ~95% 以内表现好；追求 99%+ 时要访问大量簇，反而不如 `bbq_hnsw`。它需要 **Enterprise 订阅**，且官方页面 GA 标注不一致（映射页同时有 9.2/9.4 标签、优化指南有 9.3 口径），以部署版本的 release notes 为准。

**实践/追问**：收益在「数据量 > 单机内存、但 QPS 不算极高」；如果 QPS 很高且内存够，HNSW 仍是更低延迟的选择。追问：为什么它省内存？→ 常驻的只有簇心与部分倒排，量化码按需从磁盘读，内存不再与向量总数线性绑定。

### 5.4 9.5 自动校准：解决「参数拍脑袋」

**结论**：`auto_calibrate`（9.5 GA，默认关闭、建字段后不可改）让 ES 在**每次段合并后**，按该段的数据分布自动选择量化编码、过采样倍率与预处理；小于 10,000 个向量的段不参与校准，直接用 3.0× 过采样。

**机制**：DiskBBQ 的最优 `bits`/簇数/访问比例与段内向量数、维度、分布强相关；手工调参只能针对「全索引一个值」，而合并后的段大小差异很大。自动校准把参数从索引级下移到**段级**，按段实测选优。

**边界**：9.5 里它只支持布尔值、默认关闭、创建后不能改；9.6 起改为可接受 profile 名，并在 `iso_sizing` profile 下对新索引默认开启（老索引仍关闭）。小于 1 万向量的段不校准，意味着「很多小段」的索引享受不到收益。

**实践/追问**：新集群可以直接开；已有索引要么重建、要么接受「不校准」。追问：自动校准会不会让查询变慢？→ 它优化的是给定召回目标下的延迟，但段级参数不同会让延迟分布更不均匀，要看 P99 而不是均值。

### 5.5 9.2 的默认变更：向量不再进 `_source`

**结论**：9.2 起，新建索引默认 `index.mapping.exclude_source_vectors: true`——`dense_vector`/`sparse_vector`/`rank_vectors` 的值不再写入磁盘上的 `_source`，只保留其余字段；reindex、update、recovery 时会从内部格式**自动回填（rehydration）**。

**机制**：检索时想拿向量用 `"fields": ["embedding"]`，或 `"_source": { "exclude_vectors": false }`；`_update` 部分更新、`_reindex`、快照恢复都会自动回填；回填精度是**索引内部格式**（float32；`sparse_vector` 是 9 位有效位），不是原始 JSON 里的 double/long 精度。

**边界**：该设置**只能在建索引时设定**，已有索引不受影响；用通用 `_source.excludes` 排除向量**不会**自动回填，`_reindex` 可能丢字段——要用 `index.mapping.exclude_source_vectors`。外部消费 `_source` 的管道（数仓同步、特征回灌）会突然拿不到向量，必须改用 `fields` 或关闭该设置。

**实践/追问**：这本质是用「原始精度」换「磁盘与响应体积」；如果业务需要「按原样 round-trip 向量」（审计、迁移），建索引时显式设 `false`。追问：关掉它会不会让 kNN 变慢？→ 查询不走 `_source`，变慢的是「取回大向量」的响应序列化与网络。

---

## 6. 过滤后搜索：pre-filter、ACORN 与暴力回退

### 6.1 pre-filter 与 post-filter：位置决定语义

**结论**：只有写在 **`knn` 子句内部**的 `filter` 才是 pre-filter（遍历时生效，保证返回 `k` 条）；写在 `bool.filter` 里、与 `knn` 平级的条件是 **post-filter**（先取 top-k 再过滤，可能不足 `k` 条甚至为空）。

| 写法 | 过滤时机 | 能否保证 `k` 条 | 代价 |
| --- | --- | --- | --- |
| `knn.filter` | 遍历时（pre） | 能 | 选择性越强，图遍历越深 |
| `knn` 查询内的 `filter` | 遍历时（pre） | 能 | 同上 |
| `knn` retriever 的 `filter` | 遍历时（pre） | 能 | 同上 |
| `bool.filter` 与 `knn` 平级 | kNN 之后（post） | **不能** | 便宜，但会漏结果 |

**机制**：pre-filter 把过滤条件编译成 `Bits`（live docs 的子集），HNSW 遍历时只接受命中的节点；post-filter 则在 kNN 返回的 top-k 上再跑一次布尔查询。

**边界**：post-filter 在「过滤条件命中大多数文档」时是合理优化；一旦过滤选择性强（命中 <10%），post-filter 会返回远少于 `k` 的结果，业务上表现为「明明有数据却搜不到」。

**实践/追问**：多租户/权限过滤必须放在 `knn.filter` 里。追问：`knn.filter` 会影响打分吗？→ 不会，它只决定哪些文档有资格进入候选。

### 6.2 HNSW 里的过滤：为什么过滤反而更慢

**结论**：在 HNSW 上做过滤会**变慢**而不是变快——图遍历必须探索更多节点，才能凑够「满足过滤条件的 `num_candidates` 个候选」；这与传统「过滤越严越快」的直觉相反。

**机制**：Lucene 有两个自动兜底：① **段内命中数 ≤ `num_candidates`**：跳过图，直接对命中文档暴力打分；② **遍历访问数 > 命中文档数**：停止图遍历，改为暴力扫描命中集合。另外，9.1+ 创建的索引默认启用 **ACORN** 过滤启发式（Preview since 9.1）：只遍历「满足过滤条件的向量」，在可比召回下通常更快，但极高召回目标时仍要抬高 `num_candidates`。

**边界**：ACORN 只对「建索引时 9.1+」的索引生效，老索引要 reindex；启发式可通过 `index.dense_vector.hnsw_filter_heuristic` 调整，但不要为了调参而关掉它。

**实践/追问**：过滤选择性 `s` 时，粗略估算需要 `num_candidates ≳ k / s`，再受 10000 上限约束；如果 `k/s > 10000`，说明该过滤条件不适合「先向量后过滤」，应改成「先按过滤条件缩小索引范围」（按租户分索引/路由）。

### 6.3 选择性越强，`num_candidates` 越要放大

**结论**：`num_candidates` 是「访问预算」，不是「命中预算」；过滤会消耗预算但不产生候选，所以**有效候选 ≈ `num_candidates × 选择性`**，想要 `k` 条结果就得按比例放大。

| 过滤命中率 | `k=10` 的建议 `num_candidates` | 说明 |
| --- | --- | --- |
| 10% | 100~200 | 约 `10 / 0.1 × 2` 的安全系数 |
| 1% | 1000~2000 | 接近上限，考虑分索引 |
| 0.1% | >10000（不可行） | 改用 filter-first / 分区索引 |

**机制**：Lucene 在每个段内的访问上限由 `num_candidates` 约束，过滤掉的节点也计入访问；当命中集合很小时，它会退化为「对命中集合暴力扫」，此时 `num_candidates` 反而不再重要。

**边界**：上表是**数量级估算**，不是官方公式；真实值取决于数据分布、段数与 ACORN 效果，必须用评测集扫出来。`num_candidates` 上限 10000 是硬约束，超过就只能改索引结构。

**实践/追问**：多租户优先「一租户一索引/一分片」+ alias，而不是「所有租户共享索引 + `tenant_id` 过滤」；后者在租户多、单租户数据少时会把 HNSW 逼进暴力回退。

### 6.4 `filter` 子句与 `query` 的语义差异

**结论**：`knn.filter` 只做**布尔筛选**、不参与打分、要求「文档同时满足向量近邻与过滤条件」；顶层 `query` 是**独立的召回与打分通道**，与 `knn` 是 OR 关系（见 3.4）。两者混用会让「过滤」变成「加分」。

```text
knn.filter:  candidates = { d | d ∈ topN(vector) ∧ filter(d) }   # 集合交
knn + query: score(d) = boost_k × sim(d) + boost_q × bm25(d)      # 分数和，OR 语义
```

**边界**：权限、租户、状态这类「必须满足」的条件一律进 `knn.filter`；写成 `bool.should` 的 `term` 会变成「命中就加分」，没命中的文档仍可能返回——这是权限泄漏的经典 bug。

**实践/追问**：`knn.filter` 能写 `range`/`terms`/`geo`，但越重的过滤越应该前置到索引设计（分区、路由）。追问：`knn.filter` 能保证返回 `k` 条吗？→ 只要命中数 ≥ `k` 且 `num_candidates` 够大，能；否则 Lucene 会回退暴力扫，仍可能不足。

---

## 7. 混合检索：BM25 + kNN、RRF、linear 与 rescore

### 7.1 为什么要两路召回

**结论**：BM25 擅长**精确词、稀有词、可解释**，向量擅长**同义改写、语义泛化**；两者的失败模式互补，混合检索的目标不是「谁替代谁」，而是「用两路的并集覆盖更多查询类型」。

| 查询类型 | BM25 | 向量 | 混合后 |
| --- | --- | --- | --- |
| 精确错误码 `ORA-01555` | 强 | 弱 | 强 |
| 「怎么让检索更准」 | 弱（词不匹配） | 强 | 强 |
| 产品型号 `iPhone 15 Pro` | 强 | 中 | 强 |
| 多语言/口语化 | 弱 | 中强 | 强 |

**机制**：两路各自召回 top-N，再融合成一个排名；融合可以在**分数层**（linear）或**排名层**（RRF）做。

**边界**：混合检索的收益依赖「两路都召回到一些正确结果」；如果向量路整体跑偏（模型不匹配），RRF 也救不回来，只会把噪声带进最终列表。

**实践/追问**：先分别测 BM25 与向量的 Recall@50，再看融合后的 Recall@10；如果向量路单独很差，先修模型/归一化，不要指望融合。

### 7.2 直接相加的坑：量纲不同

**结论**：`knn` 与 `query` 的分数可以直接相加（3.4），但**不可跨查询类型、跨字段稳定比较**：BM25 随分片统计变化、cosine 固定在 `[0,1]`，`boost` 只是手工配平。

**机制**：BM25 的 IDF 依赖分片内文档频率，同一个 query 在不同分片上的分数尺度不同；向量分数依赖模型与相似度函数。两者相加后，排序对「哪一路分数更大」极其敏感。

**边界**：小数据集上手工 `boost` 可能「看起来能用」，数据增长/分片变化后立刻失衡；这就是官方推荐 RRF/linear 的原因。

**实践/追问**：临时调试可以用 `boost` 相加；生产融合用 RRF（只吃排名）或 linear（先归一化再加权）。追问：RRF 会不会丢掉「分数差距」？→ 会，见 7.3 的边界。

### 7.3 RRF：只吃排名的融合

**结论**：RRF（Reciprocal Rank Fusion）把每个子检索的排名转成 `1 / (rank_constant + rank)` 再相加，**只用排名、不用原始分数**，天然规避量纲问题；`rank_constant` 默认 **60**，`rank` 从 **1** 开始。

```text
score(d) = Σ_i 1 / (rank_constant + rank_i(d))
默认 rank_constant = 60；rank 从 1 开始
```

| 参数 | 默认 | 约束 | 作用 |
| --- | --- | --- | --- |
| `rank_constant` | `60` | ≥ 1 | 越大，排名差异越平缓，长尾文档影响越大 |
| `rank_window_size` | RRF retriever 页写 `10`；RRF API 页写「等于 `size`」 | ≥ `size` 且 ≥ 1 | 每路取多少名参与融合 |
| 子 retriever 数量 | — | **至少 2 个** | 单路没有融合意义 |
| `weight` | `1.0` | ≥ 0 | 9.2+ 支持加权 RRF |

> 口径提示：`rank_window_size` 的默认值在官方两个页面不一致（retriever 页 10、RRF API 页等于 `size`），以你实际使用的接口文档为准；生产上建议显式写。

**机制**：RRF 对「第一名」给 `1/(60+1)`、「第十名」给 `1/(60+10)`，差距被压缩得很小；这让「在多路都排得靠前」的文档胜出，而不是「某一路分数爆炸」的文档。

**边界**：RRF 丢掉「领先多少」的信息——如果 BM25 第一名远超第二名，RRF 只记它是第一。对「精确匹配几乎等于答案」的查询（错误码、订单号），可以在融合后加硬规则「词法完全匹配置顶」，或给词法路更高 `weight`。

**实践/追问**：RAG 的默认融合就用 RRF；`rank_window_size` 取 50~100，保证两路都有足够候选。追问：`rank_constant` 调大调小的效果？→ 调大更「民主」（长尾更容易进榜），调小更「精英」（头部通道更强势）。

### 7.4 linear：先归一化再加权

**结论**：linear retriever 对每个子检索的分数做归一化，再按 `weight` 加权求和；默认归一化是 `none`（9.2+ 可设顶层 normalizer），**生产必须显式设 `minmax` 或 `l2_norm`**，否则等于直接相加。

```text
Score = Σ_i weight_i × Normalizer(Score_i)
normalizer: none | minmax（(s-min)/(max-min)） | l2_norm（9.1+）
```

| 参数 | 默认 | 说明 |
| --- | --- | --- |
| `normalizer`（子级） | 继承顶层；顶层默认 `none` | 每个子检索单独归一化 |
| `weight` | `1.0` | ≥ 0 |
| `rank_window_size` | `10` | 每路参与融合的候选数 |

**机制**：`minmax` 把每路分数压到 `[0,1]`，保留「分数差距」；`l2_norm` 按向量范数归一化，适合分数分布长尾的场景。加权求和后，`weight` 才真正表示「这一路有多重要」。

**边界**：`minmax` 对异常值敏感（一个超高分会把其余压到接近 0）；`none` 会让 BM25 主导（数值范围通常远大于 cosine）。归一化是**每路独立**做的，不能保证跨查询稳定。

**实践/追问**：需要「关键词略优先」时用 linear + `minmax` + `weight: 2:1`；需要「稳健、少调参」时用 RRF。追问：能不能 RRF 之后再 linear？→ 可以嵌套 retriever，但收益通常不值得复杂度。

### 7.5 rescore：两阶段重排的轻量版

**结论**：`rescore` 在**召回之后**对 top-N 用更贵的查询（通常是 `script_score` 或向量函数）重新打分，只影响排序、不改变召回集合；`window_size` 默认每分片 10。

```json
POST /kb-articles/_search
{
  "query": { "match": { "title": "向量 检索" } },
  "rescore": {
    "window_size": 50,
    "query": { "rescore_query": { "script_score": {
      "query": { "match_all": {} },
      "script": { "source": "cosineSimilarity(params.q, 'embedding') + 1.0",
                  "params": { "q": [0.12, 0.90, 0.18, 0.28] } }
    } }, "query_weight": 0.7, "rescore_query_weight": 0.3 }
  },
  "size": 10
}
```

**机制**：先用便宜查询召回 `window_size` 条，再对这批文档跑 `rescore_query`，按 `query_weight`/`rescore_query_weight` 合并；每分片独立 rescore，再归并。

**边界**：`rescore` 只能「重排已召回的」，救不回没召回的正确文档；`script_score` 逐文档执行，`window_size` 越大越慢。它适合「BM25 召回 + 向量精排」的轻量混合，不适合替代 ANN 召回。

**实践/追问**：RAG 里更常见的是「ES 召回 top-50 → 外部 cross-encoder rerank」；`rescore` 适合不想引入外部服务、且重排逻辑能用 Painless 表达的场景。追问：rescore 与 RRF 能一起用吗？→ 可以，先融合召回，再 rescore 精排。

### 7.6 retriever 语法：9.x 的状态

**结论**：9.x 的 retriever 体系已经 GA，`standard`/`knn`/`rrf`/`linear`/`pinned`/`rescorer`/`rule` 等可用；使用 `retriever` 时，顶层不能再写 `query`、`knn`、`sort`、`rescore`、`search_after` 等。

| retriever | 作用 | 状态（9.5 文档） |
| --- | --- | --- |
| `standard` / `knn` | 包装传统 query / kNN | GA |
| `rrf` | 排名融合 | GA；加权 9.2+ |
| `linear` | 归一化加权融合 | GA |
| `pinned` | 置顶指定文档 | GA since 9.1 |
| `rescorer` / `rule` / `diversify` | 包装 rescore / 查询规则 / 结果多样化（Preview 9.3） | GA（`diversify` 除外） |

```json
POST /kb-articles/_search
{
  "retriever": { "rrf": {
    "retrievers": [
      { "retriever": { "standard": { "query": { "match": { "title": "向量 检索" } } } } },
      { "retriever": { "knn": { "field": "embedding",
          "query_vector": [0.12, 0.90, 0.18, 0.28], "k": 10, "num_candidates": 100 } } }
    ],
    "rank_constant": 60, "rank_window_size": 50
  } },
  "size": 10
}
```

**边界**：retriever 是「声明式管线」，排查时看不到中间分数（除非开 `explain`/profile）；复杂业务逻辑（多路加权 + 规则 + 去重）写成 retriever 树后可读性会下降，必要时退回 `knn` + `query` + 应用层融合。

**实践/追问**：新项目直接用 retriever；老项目可以先用 `knn` + `query`，再逐步迁移。追问：`rrf` 里 `knn` 的 `k` 与 `rank_window_size` 谁大？→ `k` 大于 `rank_window_size` 会被截断到 `rank_window_size`，反向则不补。

---

## 8. `semantic_text`、EIS 与稀疏/多向量检索

### 8.1 `semantic_text`：把「切块 + 推理 + 映射」收进字段类型

**结论**：`semantic_text`（9.0 GA）是一个**推理字段**：写入原文，ES 自动切块、调用 inference endpoint 生成 embedding、把每个 chunk 存成嵌套文档；查询时自动把 query 文本转成向量。它省掉了手写 pipeline，但把「模型选择、切块、endpoint 可用性」变成了运维问题。

```json
PUT /kb-semantic
{
  "mappings": { "properties": {
    "title":   { "type": "text" },
    "content": { "type": "semantic_text", "inference_id": "my-embedding-endpoint",
      "chunking_settings": { "strategy": "word", "max_chunk_size": 120, "overlap": 40 } }
  } }
}
```

| 能力 | 说明 |
| --- | --- |
| 自动切块 | chunk 以「起止字符偏移」存储，不是复制原文；每个 chunk 一个嵌套文档 |
| 默认量化 | dense embedding ≥64 维自动 `bbq_hnsw`；9.5 起 float dense 默认 `bfloat16` |
| 查询 | `match`（9.x 推荐）或 `semantic` 查询；`knn` 查询也可用于 `semantic_text` |
| endpoint | `inference_id` 可省略（用默认 endpoint）；`search_inference_id` 可单独指定查询端 |

**机制**：写入时调用 `text_embedding`/`sparse_embedding` 任务；查询时用同一个 endpoint 把 query 转成向量。`chunking_settings` 覆盖 endpoint 的默认切块；默认切块按「对 Elastic Rerank 最优」的口径设置，具体值随 endpoint 变化，不要硬编码假设。

**边界**：`inference_id` 省略时会用「默认 endpoint」，升级后新建索引可能换模型，**跨索引一起查询会出现不可比的排名**；改 `chunking_settings` 不会重切已有文档，必须 reindex；`semantic_text` 只接受文本，图片/音频/PDF 要用 9.5 Preview 的 `semantic` 字段类型（多模态）。

**实践/追问**：生产上显式写 `inference_id`，并把模型版本记进索引 `_meta`。追问：chunk 多了会不会拖慢查询？→ 会，chunk 是独立嵌套文档，召回与聚合都按 chunk 算，切太碎会放大索引与查询成本。

### 8.2 `semantic` 查询：GA 但已「legacy」

**结论**：`semantic` 查询（9.0 GA）在 `semantic_text` 字段上做语义检索，参数只有 `field` 与 `query`；但 9.5 文档已明确**不建议新项目使用**，推荐直接用 `match` 查询（Query DSL 或 ES|QL）。

| 查询 | 输入 | 适用 | 状态 |
| --- | --- | --- | --- |
| `semantic` | 自然语言 | 老的 `semantic_text` 用法 | GA，但 legacy |
| `match` | 自然语言 | `semantic_text` 字段的新用法 | 推荐 |
| `knn` | 向量 | 显式控制 `k`/`num_candidates`/`filter` | GA（`semantic_text` 字段可用） |

**机制**：`semantic` 查询内部把文本发给字段配置的 endpoint，拿到向量后走 kNN；`match` 对 `semantic_text` 字段会自动走同一条推理路径，但语法与普通全文查询一致，便于和 BM25 组合。

**边界**：`semantic` 查询不能直接指定 `k`/`num_candidates`（由字段与请求 `size` 推断），调试与容量控制不如显式 `knn`；`semantic` **字段类型**（多模态）是 9.5 Preview，和 `semantic` 查询不是一回事。

**实践/追问**：新代码用 `match`；需要精细控制召回时用 `knn` 查询 + `query_vector_builder`。追问：`semantic` 查询会不会被移除？→ 官方说「保留以支持已有实现」，没有移除时间表。

### 8.3 EIS：不部署模型的推理服务

**结论**：EIS（Elastic Inference Service）把 embedding/rerank/chat 模型托管在 Elastic 侧，集群通过 `service: "elastic"` 的 inference endpoint 调用，**不需要 ML 节点**；Stack 自管集群经 Cloud Connect 接入，按 token 计费。

```json
PUT _inference/text_embedding/my-embedding-endpoint
{ "service": "elastic", "service_settings": { "model_id": "jina-embeddings-v3" } }
```

| 维度 | EIS | 自建 ML 节点 |
| --- | --- | --- |
| 部署 | 无需节点，默认 endpoint 可用 | 要 `ml` 节点、模型部署、扩缩容 |
| 计费 | 按百万 token | 按 VCU/资源 |
| 数据边界 | 文本出集群到 Elastic 服务 | 数据留在集群内 |
| 可用性 | 依赖外部服务与网络 | 自己负责 |

**机制**：`PUT _inference/<task_type>/<inference_id>` 注册 endpoint；`semantic_text`、`knn` 的 `query_vector_builder`、`text_similarity_reranker` 都通过 `inference_id` 引用。默认 endpoint 已预配置，自定义 endpoint 用于「固定模型版本/特殊配置」。

**边界**：EIS 的模型列表与状态随版本变化（部分 Jina 模型仍是 Preview）；数据出境/合规场景不能把文本发给外部服务，要自建或本地模型；endpoint 被删会导致依赖它的索引写入/查询失败。

**实践/追问**：先用默认 endpoint 快速验证，再按合规要求决定是否自建。追问：EIS 挂了怎么办？→ 写入会失败、查询会报错，必须把「推理可用性」纳入 SLO，必要时降级到 BM25。

### 8.4 稀疏向量：ELSER v2 的另一种混合

**结论**：稀疏检索用 `sparse_vector` 字段 + ELSER v2（`.elser_model_2`；9.2 起可用 EIS 的 `.elser-2-elastic` 端点）生成「token → 权重」的稀疏表示，查询用 `sparse_vector` 查询（8.x 早期叫 `text_expansion`）；它介于 BM25 与 dense 之间，擅长「词级语义扩展」。

| 维度 | BM25 | sparse（ELSER） | dense |
| --- | --- | --- | --- |
| 表示 | 词频统计 | 模型给词加权重 | 单向量 |
| 可解释 | 强 | 中（能看 token 权重） | 弱 |
| 同义扩展 | 无 | 有 | 强 |
| 存储 | 倒排 | 倒排（稀疏） | 向量索引 |

**机制**：ELSER 对输入文本预测每个 token 的权重，只保留非零项存进倒排；查询时同样展开成加权 token，用倒排求交/求和。它不需要 dense 向量索引，能和 BM25 共用倒排基础设施。

**边界**：ELSER 是英文为主训练的模型，中文/多语言效果要用评测确认；稀疏向量的索引体积与「非零项数量」成正比，长文档会膨胀；它不能替代 dense 的跨语言/多模态能力。

**实践/追问**：英文知识库可以「BM25 + ELSER」两路 RRF，成本低于 dense；中文优先 dense 多语言模型。追问：ELSER 要不要 GPU？→ 推理可以在 ML 节点/EIS 上跑，索引侧只存稀疏权重。

### 8.5 自建 embedding 模型怎么接

**结论**：自建模型有三条接入路径——**应用侧算好向量直接写 `dense_vector`**（最可控）、**`query_vector_builder` 在查询时调 endpoint**、**`semantic_text` 让 ES 托管切块与推理**；区别是「谁负责调用模型、谁负责切块」。

| 路径 | 写入 | 查询 | 适合 |
| --- | --- | --- | --- |
| 应用侧直写 | 应用调用模型，写 `embedding` 数组 | 应用算 query 向量，传 `query_vector` | 已有 embedding 服务、要完全控制 |
| `query_vector_builder` | 同上 | ES 调用 inference endpoint 生成 query 向量 | 想统一模型调用入口 |
| `semantic_text` | ES 切块 + 调用 endpoint | ES 调用 endpoint | 想少写管道、接受托管 |

**机制**：`query_vector_builder` 的 `text_embedding` builder 接受 `model_id`/`inference_id` 与 `model_text`，在查询时生成向量；它要求 endpoint 与索引侧模型一致。

**边界**：应用侧直写最容易出现「写入用模型 A、查询用模型 B」的事故；`semantic_text` 最省事但可观测性差（切块、调用失败都在 ES 内部）；自建模型还要处理「模型版本升级 → 全量重嵌」。

**实践/追问**：把「模型 ID + 版本 + 维度 + 归一化」写进索引名或 `_meta`，查询侧从同一配置读。追问：能不能一个索引混多个模型？→ 不能，同一字段同一维度同一相似度，混模型只会得到无意义的近邻。

### 8.6 `rank_vectors`：ColBERT 式后期交互（Preview）

**结论**：`rank_vectors`（9.0 起 **Preview**）存「每文档多个向量」，用 `script_score` 里的 `maxSimDotProduct` 做 late interaction：对每个 query 向量取文档向量的最大点积，再求和；它**只做二阶段重排**，本身没有 ANN 索引。

```json
PUT /colbert-docs
{ "mappings": { "properties": {
  "dense_passage":   { "type": "dense_vector", "dims": 2, "similarity": "cosine" },
  "passage_vectors": { "type": "rank_vectors", "dims": 2, "element_type": "float" }
} } }
```

```json
POST /colbert-docs/_search
{ "query": { "script_score": {
  "query": { "knn": { "field": "dense_passage", "query_vector": [0.1, 0.2],
                      "k": 100, "num_candidates": 500 } },
  "script": { "source": "Math.max(0, maxSimDotProduct(params.q, 'passage_vectors'))",
              "params": { "q": [[0.1, 0.2], [0.3, 0.4]] } }
} }, "size": 10 }
```

**机制**：`maxSimDotProduct(q_vecs, field)` 对每个 query 向量取「与文档所有向量的最大点积」，再对 query 向量求和；文档最多 8192 个向量、维度 ≤4096，只存 doc values，不建 ANN。

**边界**：`rank_vectors` 字段不能单独检索，`knn` 会拒绝它；必须先用一个便宜的 `knn`/`match` 召回候选，再在候选上跑 `maxSim`。缺失字段会直接报错（不是 0 分），要用 `exists` 保护；点积可能为负，`script_score` 不允许负分，要 `Math.max(0, ...)`。

**实践/追问**：它适合「召回 100 条 → ColBERT 重排 20 条」的 RAG 管线，成本是「候选数 × 每文档向量数 × query 向量数」。追问：为什么不直接用它做召回？→ 没有 ANN 索引，全量 maxSim 是 O(N×V×Q)，只能做重排。

---

## 9. 规模与运维：容量、段合并与自动校准

### 9.1 容量估算：先算向量，再算图，最后算副本

**结论**：向量索引的容量分三层——**磁盘**（原始 + 量化码 + 图）、**page cache/off-heap**（查询工作集）、**JVM heap**（段元数据、查询上下文，不装向量）；三者要分开算，混在一起会得出「内存够但 P99 崩」的结论。

| 层级 | 1000 万 × 768 维 float + `hnsw(m=16)` | 说明 |
| --- | --- | --- |
| 原始向量磁盘 | 30.72GB | `n × d × 4` |
| HNSW 图磁盘/内存 | 0.64GB | `n × 4 × m` |
| 单副本合计 | 31.36GB | 不含倒排、`_source`、副本 |
| `bbq_hnsw` 单副本 | 1.60GB | 向量 0.96GB + 图 0.64GB |

**机制**：量化索引的原始 float 仍留在磁盘（rescore 用），所以**磁盘不会按 32× 缩小**，只有常驻内存缩小；官方给的磁盘增量是 int8 +25%、int4 +12.5%、BBQ +3.1%。

**边界**：上表不含 `_source` 里的其他字段、倒排、translog、段开销；实际磁盘按 1.2~1.5 倍留余量。`n×4×m` 是官方估算，Lucene 第 0 层最多 `2M` 条边，高召回配置下实际图会更大。

**实践/追问**：容量评审时分别问「磁盘多大、page cache 多大、JVM heap 多大」，不要只报一个「向量 30GB」。追问：为什么 1000 万 × 768 是 30GB 而不是 3GB？→ 768 × 4B = 3KB/条，×1000 万 = 30GB。

### 9.2 分片、副本与查询扇出

**结论**：向量索引**不是分片越多越好**——每个分片独立建图、独立搜索，查询要扇出到所有分片再归并；分片太多会让「每片数据少、图质量差、归并开销大」，分片太少则无法并行。

| 选择 | 倾向 | 理由 |
| --- | --- | --- |
| 分片数 | 少而大（单分片 100 万~500 万向量） | 段/图数量更少、总探索量更小、图更完整 |
| 副本数 | 按 QPS 与可用性 | 副本分摊查询，但每副本都占 page cache |
| 路由 | 按租户/类目路由 | 把过滤变成「少查分片」，避免 HNSW 过滤回退 |

**机制**：协调节点把 kNN 请求发给每个分片，分片返回 top-k，协调节点归并；分片越多，固定开销（网络、归并、每片建图）越大。

**边界**：单分片过大（>1000 万向量）会让 merge 与恢复变慢，故障恢复时间不可控；「少而大」也有上限，按恢复时间目标反推。

**实践/追问**：新索引先按「单分片 200 万~500 万向量」估，再压测调整。追问：副本能提升召回吗？→ 不能，副本只是同一份数据的拷贝。

### 9.3 段合并与 `forcemerge`

**结论**：每个段一张 HNSW 图，查询要访问所有段；`forcemerge` 把段降到 1 个能显著降低延迟（段/图数量减少、总探索量下降），但它是**重 I/O、不可逆、会短期拖慢集群**的操作，只适合只读索引或维护窗口。

| 操作 | 效果 | 代价 | 适用 |
| --- | --- | --- | --- |
| 后台 merge | 自动合并小段 | 持续 I/O | 所有索引 |
| `forcemerge?max_num_segments=1` | 段降到 1，图重建 | 大量 I/O、CPU，可能数小时 | 只读快照、离线知识库 |
| 调大 `max_merged_segment` | 允许更大的段 | 单段恢复变慢 | 批量导入后的向量索引 |
| 批量导入时 `refresh_interval: -1` | 减少小段 | 导入期间不可搜 | 离线重建 |

**机制**：merge 把多个段的文档重写到新段，向量随文档写入，图在新段上重建；旧段删除后，其图占用的 page cache 才释放。

**边界**：对持续写入的索引 `forcemerge` 往往「刚合完又写出一堆小段」；`on_disk_rescore: true`（9.3 Preview）要求 reindex 或 force merge 才对新数据生效。

**实践/追问**：知识库类「每天全量重建」的索引，在别名切换前对**新索引**做 forcemerge，再切流量。追问：forcemerge 会改变向量值吗？→ 不会，向量原样重写，图重建。

> 运维看板至少盯四项：段数与段大小（`_cat/segments`）、page cache 命中与向量内存（9.2+ 的节点统计）、kNN 的 P99（慢日志/APM）、离线 Recall@k。page cache 不足时 P99 是「台阶式」恶化，不是平滑变慢；JVM heap 使用率不是向量内存指标。

---

## 10. 选型：ES 向量库 vs 专用向量库

### 10.1 一张表看清边界

**结论**：ES 的优势不在「ANN 最快」，而在**过滤、聚合、BM25、权限、运维一体化**；专用向量库的优势在**超大规模、极低延迟、索引算法多样性（GPU/IVF/DiskANN）与多租户隔离**。

| 维度 | Elasticsearch 9.5 | Milvus / Qdrant / Weaviate | pgvector |
| --- | --- | --- | --- |
| 召回算法 | HNSW、flat、int8/int4/BBQ、DiskBBQ | HNSW、IVF、PQ、DiskANN、GPU 索引 | HNSW、IVFFlat |
| 标量过滤 | 强（倒排 + ACORN） | 强（payload/index） | 中（B-tree/GIN） |
| 聚合/分析 | 强（terms/date_histogram/ES\|QL） | 弱~中 | 强（SQL） |
| 混合检索 | 原生 BM25 + kNN + RRF/linear | 支持（dense+sparse，RRF/DBSF） | 需手写 SQL 融合 |
| 事务/一致性 | 近实时、无跨文档事务 | 视产品 | 强（与业务同库事务） |
| 超大规模（10^8+） | 可水平扩，但运维重 | 分布式/GPU 更成熟 | 单机为主，扩展有限 |
| 运维 | 一套集群管搜索+日志+向量 | 多一套系统 | 复用 PG |
| 适合 | 已有 ES、要混合检索与过滤 | 纯向量、超大规模、低延迟 | 已有 PG、数据量中小 |

**机制**：ES 把向量放在 Lucene 段里，天然继承倒排的过滤、聚合、打分、段合并；专用库把向量当一等公民，索引结构与存储引擎为 ANN 优化，但「过滤 + 聚合 + 全文」通常要另建系统。

**边界**：ES 的 ANN 延迟在 10^7 级、内存充足时与专用库差距不大；到 10^8+ 或要求 sub-10ms P99 时，专用库的 DiskANN/GPU/分片隔离更合适。反过来，专用库做「按类目聚合 + 关键词 + 权限过滤」通常要应用层拼。

**实践/追问**：选型先问「数据量、QPS、P99、过滤复杂度、是否已有 ES/PG」，而不是「谁 benchmark 高」。追问：能不能 ES + 专用库双写？→ 能，但一致性、双写失败、成本都要兜，除非规模真的到了边界，否则不值得。

### 10.2 什么时候 ES 就够了

**结论**：数据量在 **10^6~10^7**、需要「关键词 + 语义 + 过滤 + 聚合」、团队已经在用 ES 时，ES 单栈通常比「再引入一个向量库」更划算。

| 场景 | 建议 |
| --- | --- |
| 企业知识库/RAG（百万级 chunk） | ES 单栈：BM25 + dense + RRF + 权限过滤 |
| 电商搜索（千万级 SKU） | ES：类目/价格过滤 + 向量 + 业务排序 |
| 推荐候选召回（亿级） | 评估专用库/特征平台，ES 可能不够 |
| 多租户 SaaS（万级租户） | 按租户分索引/路由，ES 可做但运维要设计 |

**机制**：ES 的过滤与聚合是「免费」的，因为向量字段和其他字段在同一文档、同一段里；专用库要额外维护 payload 索引与聚合管道。

**边界**：ES 的向量查询会受「段数、过滤选择性、page cache」影响，参数没调好时延迟可能比专用库差一个量级；「够用」的前提是做过容量规划与召回评测。

**实践/追问**：先用 ES 做 MVP，把「召回评测 + 延迟基线」建起来；真的触到边界再拆。追问：拆的时候怎么迁？→ 双写 + 双读对比 + 灰度切流，别一次性切。

### 10.3 RAG 场景的分工

**结论**：RAG 的检索层通常分三段——**召回（ES：BM25 + dense/sparse + 过滤）→ 融合（RRF）→ 重排（cross-encoder/ColBERT）**；ES 负责前两段与「带着权限/元数据过滤」，专用向量库只在召回规模超出 ES 时替换第一段。

```mermaid
flowchart LR
    Q["用户问题"] --> R["查询改写<br/>关键词/过滤条件"]
    R --> B["BM25 召回<br/>top 50"]
    R --> V["向量召回<br/>k=50, nc=200"]
    B --> F["RRF 融合<br/>top 50"]
    V --> F
    F --> RR["cross-encoder / ColBERT 重排<br/>top 10"]
    RR --> L["LLM 生成"]
```

**机制**：RAG 的瓶颈通常在「召回不到」与「chunk 切得不好」，而不是 ANN 的微秒级差异；把预算花在切块、评测、rerank 上，回报远高于换向量库。

**边界**：如果语料是 10^8 级、或多租户隔离要求「物理分库」，ES 的运维成本会超过专用库；如果只需要「单机、百万级、低 QPS」，pgvector 更简单。

**实践/追问**：RAG 的评测要分「检索层 Recall@k」与「端到端答案质量」，详见 [仓库级检索与代码 RAG](../ai-coding/repo-retrieval-and-rag.md)。追问：ES 的 RRF 与外部 rerank 会不会重复？→ 不会，RRF 是召回融合，rerank 是精排。

---

## 11. 边界与反例

### 11.1 小数据量不必上 HNSW

**结论**：每分片向量数在**几万以内**时，`flat` 的暴力扫描往往比 HNSW 更快、更准、更省心——没有建图开销、没有召回损失、没有参数可调。

| 数据量（每分片） | 建议 | 理由 |
| --- | --- | --- |
| < 1 万 | `flat` | 全扫毫秒级，精确 |
| 10 万 ~ 100 万 | `int8_hnsw` / `bbq_hnsw` | 图开始有收益 |
| > 100 万 | `bbq_hnsw` / `bbq_disk` | 内存与延迟压力出现 |

**机制**：HNSW 的查询是 O(log N) 但常数大（多层跳转、堆操作），暴力扫描是 O(N) 但常数小（顺序内存访问、SIMD）；N 小的时候后者赢。

**边界**：`flat` 的延迟随 N 线性增长，且每次查询都扫全量，QPS 高时会打满 CPU；「小数据」的阈值取决于维度、硬件与 QPS，必须压测。

**实践/追问**：新索引先用 `flat` 建基线，再按数据增长切 `int8_hnsw`。追问：`flat_index_threshold` 是什么？→ 9.4+ 的段级阈值，段内文档数低于它就不建图/IVF，直接暴力扫，默认 `-1`（不启用）。

### 11.2 量化导致召回下降：怎么发现、怎么救

**结论**：量化的召回下降是**确定会发生的**，区别只是「降多少」；发现靠「同一批 query 对比精确 top-k」，救法只有三种——提高 `oversample`、提高 `num_candidates`、换更细的量化（BBQ → int8 → float）。

| 现象 | 可能原因 | 处理 |
| --- | --- | --- |
| Recall@10 降 1~2 点 | int8 量化误差 | 可接受；或开 `rescore_vector` |
| 降 3~5 点 | BBQ 过度压缩、维度低 | 提高 `oversample: 5`、换 `int8_hnsw` |
| 降 10 点以上 | 模型维度 <384 却用 BBQ | 换 `int8_hnsw` 或 `hnsw` |
| 只有过滤查询降 | 过滤 + 量化双重损失 | 放大 `num_candidates`、按租户分索引 |

**机制**：量化误差在「近邻距离差距小」的数据上最容易改变排序；低维、聚类紧密的数据更敏感。

**边界**：`oversample` 最多 <10，`num_candidates` 最多 10000；两者都到顶还救不回，只能换量化类型或放弃量化。

**实践/追问**：上线前用 200~500 条真实 query 建评测集，记录每种配置的 Recall@10/NDCG@10。追问：能不能对「难 query」动态关量化？→ 不能按 query 切索引类型，只能按索引/字段选；可以把难 query 路由到 float 索引。

### 11.3 过滤字段与向量同文档：取舍

**结论**：ES 的过滤只能作用于**同一文档的字段**；租户、权限、类目、状态必须和向量写进同一条文档。这带来三个代价——**文档变胖、更新耦合、跨系统一致性**。

| 代价 | 表现 | 缓解 |
| --- | --- | --- |
| 文档变胖 | 每个 chunk 都带一份租户/权限字段 | 只存必要字段；权限用位图/短 ID |
| 更新耦合 | 改权限要重写文档（连带向量） | 权限变更走「删旧+写新」批量任务；或用外层过滤 |
| 一致性 | 业务库改了权限，ES 要同步 | CDC/消息队列 + 版本号；接受最终一致 |
| 过滤选择性 | 租户小、共享索引 → HNSW 回退 | 按租户分索引/路由 |

**机制**：Lucene 的 `Bits` 过滤来自文档字段；跨索引/跨系统的条件无法在 HNSW 遍历时使用，只能 post-filter（漏召回）或应用层再过滤（多取候选）。

**边界**：按租户分索引能根治过滤选择性，但租户数上万时索引/分片爆炸；折中是「大租户独立索引 + 小租户共享索引 + 路由」。

**实践/追问**：权限模型最好在「文档 ID → 权限」之外，再存一份「文档内权限标签」，让过滤能走进 HNSW。追问：能不能用 join 字段？→ 不能用于 kNN 的 pre-filter，join 是查询期的，代价高且不支持向量遍历。

### 11.4 向量更新是 delete + insert

**结论**：Lucene 段不可变，更新一条带向量的文档 = **旧文档标记删除 + 新文档写入新段**；旧向量在段合并前仍占图节点与内存，查询时靠 live docs 过滤，删除比例高会拖慢检索。

**机制**：`PUT /idx/_doc/1` 第二次写入时旧 doc 标记 deleted（不立即物理删除），新 doc 写入当前段或新段；查询时 HNSW 仍会遍历旧节点，但 `acceptDocs` 过滤掉；merge 后旧节点才真正消失。

**边界**：频繁更新向量（如「每次点击都更新用户兴趣向量」）会产生大量小段与删除，图质量与内存都变差；这类场景更适合「批量重算 + 定期重建索引」，而不是逐条 update。

**实践/追问**：监控 `_cat/segments` 的 deleted docs 比例，超过 20%~30% 考虑 forcemerge 或重建。追问：`_update` 只改标量字段会重写向量吗？→ 会重写整条文档（`_source` 重建），向量也会重新索引；9.2+ 的 rehydration 让「向量不在 `_source`」也能完成更新。

### 11.5 多语言与模型选择

**结论**：多语言检索的第一原则是「**一个索引一个模型**」；跨语言查询要么选多语言模型（如 multilingual-e5、bge-m3），要么按语言分索引 + 查询路由，不能把不同模型的向量混在一个字段里。

| 场景 | 建议 | 注意 |
| --- | --- | --- |
| 单语言（中文） | 中文/多语言模型 + 中文分词 BM25 | 分词器与模型都要中文优化 |
| 多语言混合 | 多语言 embedding，同一索引 | 低资源语言效果要单独评测 |
| 跨语言检索（中→英） | 多语言模型，或翻译后检索 | 翻译误差会叠加 |
| 每语言独立索引 | 按语言路由 + 各自模型 | 索引多、运维复杂 |

**机制**：多语言模型把不同语言映射到同一语义空间，所以「中文 query 查英文文档」可行；单语言模型做不到，硬混只会得到随机近邻。

**边界**：多语言模型在「专业术语、代码、缩写」上通常弱于单语言/领域模型；BM25 侧的语言分析器也要匹配（中文要分词，不要用 standard）。

**实践/追问**：先用 50~100 条跨语言 query 评测「单模型 vs 分语言」，再决定架构。追问：维度不同的模型能放同一索引吗？→ 不能，同一字段 `dims` 固定；不同维度只能分字段/分索引。

### 11.6 其他高频坑

三类高频事故：**维度不匹配**（模型升级后维度变了，直接报 `dimension mismatch`）、**归一化不一致**（`dot_product` 未归一化，高范数向量占优）、**把 `k` 当召回旋钮**（`k` 只是返回数，召回调 `num_candidates`）。它们的共同点不是「配置错」，而是「语义理解错」。

---

## 12. 高频追问集

**Q1：`k`、`num_candidates`、`size` 到底什么关系？**

`k` 是每个分片要返回的最近邻数（默认等于 `size`），`num_candidates` 是每个段探索的候选数（文档写作每分片；默认 `1.5×k`，上限 10000），`size` 是最终返回给客户端的条数。约束是 `k ≤ num_candidates ≤ 10000`；协调节点把各分片的 top-k 归并后再按 `size` 截断。调召回调 `num_candidates`，调返回数调 `k`/`size`。

**Q2：HNSW 为什么能比暴力扫快？**

它用多层图先做「长跳」定位到目标区域，再在第 0 层做局部 beam search；每层只访问少量邻居，总访问节点数近似 O(log N)，而暴力扫是 O(N)。代价是图占内存、建图慢、召回是近似的（通常 95%~99%）。

**Q3：`m`、`ef_construction`、`num_candidates` 怎么调？**

`m` 控图连通性与内存（`n×4×m`），先按内存预算定（默认 16，高召回 24~32）；`ef_construction` 控建图质量与建索引时间（默认 100，高召回 200）；`num_candidates` 控查询召回与延迟，用评测集扫拐点。顺序是「内存 → 建索引时间 → 查询召回」。

**Q4：BBQ 掉了 5 个点召回，怎么办？**

先确认维度和 `oversample`：BBQ 默认 3.0，可提到 5；再把 `num_candidates` 提到 200~500；还不行就换 `int8_hnsw`。BBQ 的召回上限受「量化阶段是否把正确候选捞进 top `k×oversample`」限制，单纯加 `num_candidates` 不一定有用。

**Q5：过滤条件该放哪？**

必须满足的条件（权限、租户、状态）放 `knn.filter`，它是 pre-filter，保证返回 `k` 条；放 `bool.filter` 与 `knn` 平级会变成 post-filter，可能返回不足 `k` 条。过滤选择性强时要放大 `num_candidates`，或按租户分索引。

**Q6：`semantic_text` 和手写 `dense_vector` 怎么选？**

`semantic_text` 省掉 pipeline/切块/映射，适合快速上线与文本为主的知识库；但它把模型调用、切块、endpoint 可用性都交给 ES，可观测性差、升级可能漂移。要完全控制模型/切块/归一化，或要做多字段融合，用手写 `dense_vector` + 应用侧 embedding。

**Q7：ES 能不能替代 Milvus/Qdrant？**

10^6~10^7 级、需要过滤/聚合/BM25/权限一体化的场景，ES 单栈通常够且更省运维；10^8+、sub-10ms P99、GPU/多租户物理隔离的场景，专用库更合适。选型看「数据量 × 延迟 × 过滤复杂度 × 已有栈」，不是看 benchmark 排名。

**Q8：向量更新为什么慢？**

Lucene 段不可变，更新 = 删旧 + 写新；旧向量在 merge 前仍占图节点，查询要靠 live docs 过滤。频繁更新会产生大量小段与删除，建议批量重算 + 定期重建，而不是逐条 update。

**Q9：9.2 之后 `_source` 里没有向量了，会影响什么？**

影响「直接读 `_source` 拿向量」的管道（数仓同步、特征回灌、审计）：要改用 `fields` 或 `_source.exclude_vectors: false`。reindex/update/recovery 会自动回填，不受影响；但回填精度是 float32，不是原始 double。该设置只能在建索引时定，已有索引不变。

---

## 13. 参考资料与核验锚点

### 13.1 官方文档

- `dense_vector` 映射（dims、similarity、index_options、rescore、默认类型）：<https://www.elastic.co/docs/reference/elasticsearch/mapping-reference/dense-vector>
- kNN 查询参考（k、num_candidates、filter、boost、similarity）：<https://www.elastic.co/docs/reference/query-languages/query-dsl/query-dsl-knn-query>
- 近似 kNN 概览与 `vectordb_document` 模式：<https://www.elastic.co/docs/solutions/search/vector/knn/approximate-knn>
- 过滤后 kNN（pre/post-filter、ACORN、暴力回退）：<https://www.elastic.co/docs/solutions/search/vector/knn/filtered-knn-search>
- 近似 kNN 调优（内存公式、DiskBBQ、force merge 建议）：<https://www.elastic.co/docs/deploy-manage/production-guidance/optimize-performance/approximate-knn-search>
- BBQ 与 `bbq_disk`（簇、bits、召回区间、许可）：<https://www.elastic.co/docs/reference/elasticsearch/mapping-reference/bbq>
- RRF retriever（rank_constant/rank_window_size）：<https://www.elastic.co/docs/reference/elasticsearch/rest-apis/retrievers/rrf-retriever>
- RRF 公式与 1-based rank：<https://www.elastic.co/docs/reference/elasticsearch/rest-apis/reciprocal-rank-fusion>
- linear retriever（normalizer/weight/window）：<https://www.elastic.co/docs/reference/elasticsearch/rest-apis/retrievers/linear-retriever>
- `semantic_text`：<https://www.elastic.co/docs/reference/elasticsearch/mapping-reference/semantic-text>
- `semantic` 查询（legacy 提示）：<https://www.elastic.co/docs/reference/query-languages/query-dsl/query-dsl-semantic-query>
- `rank_vectors`（Preview、maxSim、8192 上限）：<https://www.elastic.co/docs/reference/elasticsearch/mapping-reference/rank-vectors>
- 向量排除出 `_source` 的设计说明：<https://www.elastic.co/search-labs/blog/elasticsearch-exclude-vectors-from-source>
- Elastic 9.2 发布说明（DiskBBQ、向量默认排除 `_source`）：<https://www.elastic.co/blog/whats-new-elastic-9-2-0>
- EIS 与 inference endpoint：<https://www.elastic.co/docs/explore-analyze/elastic-inference/eis>

### 13.2 源码与论文锚点

| 锚点 | 链接/位置 | 用于核实 |
| --- | --- | --- |
| ES `DenseVectorFieldMapper` | Elasticsearch `server` 模块映射层 | `dims`/`element_type`/`index_options` 校验 |
| ES `KnnSearchBuilder` | `org.elasticsearch.search.vectors` | `numCands`、`filterQueries`、`boost` 字段 |
| Lucene `KnnFloatVectorField` | `org.apache.lucene.document` | float 向量字段与相似度绑定 |
| Lucene `HnswGraphBuilder` | `org.apache.lucene.util.hnsw` | `DEFAULT_MAX_CONN=16`、`DEFAULT_BEAM_WIDTH=100`、第 0 层 `2M` 边 |
| Lucene `HnswGraphSearcher` | `org.apache.lucene.util.hnsw` | 贪心下降 + beam search |
| Lucene `ScalarQuantizer` | `org.apache.lucene.util.quantization` | int8 量化区间、`bits ≤ 8`、25,000 采样 |
| HNSW 原始论文 | Malkov & Yashunin, IEEE TPAMI 2018（arXiv:1603.09320） | 分层图、`ml=1/ln(M)`、参数语义 |
| RRF 原始论文 | Cormack, Clarke, Büttcher, SIGIR 2009 | `1/(k+rank)` 与 `k=60` 的经验值 |

> 口径说明：`m`、`ef_construction` 的官方文档只给默认值（16/100），**没有给硬性上限**，本文不编造上限；`rank_window_size` 的默认值在 RRF retriever 页（10）与 RRF API 页（等于 `size`）不一致，已在 7.3 标注；DiskBBQ 的 GA 标注不一致（映射页同时有 9.2/9.4 标签、优化指南有 9.3 口径），已在 5.3 标注。BBQ 的二进制量化实现类名、ES 的 RRF ranker 类名（`RrfRanker`/`RRFRanker` 在不同版本有差异）都随版本迁移过，本文只引用官方文档口径，不把类名当参数依据。

---

## 附：一页速记

**基础层**

1. embedding 是「同模型、同维度、同归一化」下的方向比较；换模型 = 重建索引，不能混写。
2. `cosine` 自动归一化、`dot_product` 要求单位向量、`l2_norm` 对模长敏感；`max_inner_product` 仍合法但新代码用 `dot_product`。
3. `dims ≤ 4096`；`element_type` float/bfloat16/byte/bit；`bit` 只支持 Hamming（`l2_norm`）。

**映射与查询层**

4. `index_options` = 算法 × 量化：flat/hnsw、int8/int4（4×/8×）、BBQ（32×）、DiskBBQ（磁盘簇）。
5. 默认类型随版本变：9.0 int8_hnsw → 9.1+ 高维 bbq_hnsw → 9.4+ 许可允许时 bbq_disk；生产显式写死。
6. `k` 每分片返回数（默认 `size`），`num_candidates` 每段探索数（文档写作每分片；默认 `1.5k`，上限 10000）；`k ≤ num_candidates`。
7. 精确搜索用 `flat` / `dense_vector` 查询 / `script_score`；`script_score` 是暴力，不要对百万级裸跑。
8. `knn` + `query` 是 OR，分数按 `boost` 相加；量纲不同，稳定融合用 RRF/linear。

**HNSW 层**

9. 分层图：上层稀疏长跳、第 0 层全量；插入 = 贪心下降 + `ef_construction` beam + 多样性裁剪；查询 = 贪心下降 + `num_candidates` beam。
10. 内存 ≈ `n×d×每维字节 + n×4×m`；1000 万 × 768 float ≈ 30.7GB + 0.64GB，副本另算。
11. 图是**段级**的：每个段各自探索 `num_candidates` 个候选；段越多，图越多、总探索量越大、延迟越高；只读索引可 forcemerge 到 1 段。

**量化层**

12. int8 4×、int4 8×、BBQ 32×；量化只省内存，磁盘因保留原始 float 反而增加（+25%/+12.5%/+3.1%）。
13. 量化召回靠 `oversample`（默认 3.0，范围 1~10）+ rescore 拉回；BBQ 适合 ≥384 维。
14. DiskBBQ 用层次 K-means 从磁盘读簇，内存低、召回 ~95% 内好；9.5 `auto_calibrate` 按段自动调参（默认关）。
15. 9.2+ 新索引向量不进 `_source`；用 `fields` 取，reindex/update 自动回填，精度是 float32。

**过滤与混合层**

16. 只有 `knn` 内部的 `filter` 是 pre-filter；放 `bool.filter` 是 post-filter，会漏结果。
17. HNSW 过滤会变慢：命中少时 Lucene 回退暴力扫；9.1+ 索引用 ACORN；选择性 `s` 时 `num_candidates ≳ k/s`。
18. RRF：`Σ 1/(rank_constant + rank)`，`rank_constant=60`，rank 从 1 开始；`rank_window_size` 默认口径有 10 / `size` 两种。
19. linear：`Σ weight × Normalizer(score)`，默认 normalizer 是 `none`，生产设 `minmax`。

**推理与选型层**

20. `semantic_text` 9.0 GA，托管切块 + embedding；`semantic` 查询 GA 但 legacy，新代码用 `match`；`semantic` 字段类型 9.5 Preview。
21. EIS 免部署模型、按 token 计费；自建模型走应用侧直写 / `query_vector_builder` / `semantic_text`。
22. `rank_vectors` 是 9.0 Preview 的后期交互重排，无 ANN，必须「先召回再 maxSim」。
23. 小数据用 `flat`；10^6~10^7 且要过滤/聚合/BM25，ES 单栈够；10^8+、极低延迟再考虑专用库。
24. 向量更新 = delete + insert；删除比例高会拖慢图；多语言「一索引一模型」。

**一句话**

> 向量检索的胜负不在「用了 HNSW 还是 DiskBBQ」，而在**你是否清楚每一次压缩、每一次过滤、每一次融合把召回率交给了谁**——量化交给 rescore，过滤交给 pre-filter 与分区，融合交给 RRF；这三笔账算不清，参数调得再细也只是在噪声上优化。

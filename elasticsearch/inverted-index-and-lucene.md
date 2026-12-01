# 倒排索引、Lucene 段与查询执行

> 一句话概括：Elasticsearch 的检索能力不是"一个神秘的搜索引擎"，而是三样东西的组合——**按词组织的倒排索引**（term → docID 列表，负责"哪些文档命中"）、**按文档组织的 doc values**（docID → 值，负责排序与聚合）、以及**不可变的 Lucene 段**（refresh 让新段可见，merge 让旧段消失）；一次搜索则在「query phase 每个分片打分取 Top-K → fetch phase 只取回这几十条原文」两段里完成。

预计阅读时间：大约 80 分钟

所属主题：[Elasticsearch 常见面试题总结](summary.md)

**版本基线**：

| 维度 | 基线 |
| --- | --- |
| Elasticsearch | 9.5（2026-11-23 补丁 9.5.7）；9.0（2025-04）起底层为 Lucene 10.1 |
| Lucene | 10.1（9.0 起）；本文只写到 "Lucene 10.x" 级别的类名与行为，不猜具体补丁版本号 |
| JDK | 21+（Lucene 10 的运行时下限） |
| 与前代的关键差异 | 8.0 移除 mapping types；`_source` 的存储模式从 mapping 级参数迁移到 index 级 `index.mapping.source.mode`（旧写法已废弃）；synthetic source 在 9.x 可用但文档标注需要订阅；9.5 新增 `columnar_stored` 模式（preview） |

源码锚点：Lucene 层对照 10.1，ES 层对照 9.5 分支核实（类名可能随补丁漂移，按方法名检索）；凡未逐字核实的实现细节只写行为、不写常量。Lucene 的小版本会随 ES 补丁包一起滚动，**类名可能变，机制不会**。

---

## 0. 阅读路线

| 读者 | 建议阅读 | 关注点 |
| --- | --- | --- |
| 初级 / 刚接触 ES | 第 1、5.1~5.4、7.1~7.3 节，第 11 章 Q1/Q2/Q9 | 倒排到底是什么、为什么 refresh 之后才搜得到、为什么分页有上限 |
| 中级 / 日常开发 | 全部，重点第 1~4、7、8 章 | term 怎么来、doc values 与 `_source` 的区别、四层缓存何时失效 |
| 高级 / 准备面试深挖 | 2.2~2.4、3.2~3.6、5.5~5.6、6.2~6.4、7.4~7.6、9 | FST 为什么在堆里、posting 怎么压、merge 策略、query/fetch 两段的开销归属 |
| 资深 / 做架构取舍 | 4.3~4.5、5.6、8.3、10 | `_source` 关不关、force merge 该不该做、为什么 ES 不能当主库 |

目录：

1. 正排与倒排：为什么"按词找文档"快
2. 词典：FST 在堆里，block tree 在磁盘上
3. posting list：增量编码、位打包与两级跳跃
4. 列存：doc values、stored fields 与 `_source`
5. 段的不可变模型：refresh、删除、更新与 merge
6. 提交点与恢复：commit point、translog 与 flush
7. 查询执行：query phase 与 fetch phase
8. 缓存体系：page cache、query cache、request cache、fielddata
9. Lucene 10 / ES 9 带来了什么变化
10. 反例与边界：ES 不适合做什么
11. 高频追问集
12. 参考资料

---

## 1. 正排与倒排：为什么"按词找文档"快

### 1.1 结论

倒排索引把"**文档 → 它包含哪些词**"翻转成"**词 → 哪些文档包含它**"。于是"哪些文档含有『倒排』"这个问题，从"逐篇读一遍再判断"（O(文档数)）变成"词典里定位一次『倒排』，然后只读命中列表"（O(log V + df)，V 是词典大小、df 是命中数）。**检索快不是因为 ES 写得快，而是因为它从一开始就不打算在查询时读原文。**

### 1.2 两种方向的对照

| 维度 | 正排（forward index / doc values） | 倒排（inverted index） |
| --- | --- | --- |
| 组织方式 | docID → 该文档的字段值 / term 列表 | term → 含该 term 的 docID 列表（posting list） |
| 回答的问题 | "第 42 号文档的 price 是多少" | "哪些文档包含『倒排』" |
| 典型用途 | 排序、聚合、脚本取列值 | 全文检索、term 过滤、phrase、前缀 |
| 写入形态 | 按 docID 顺序追加，天然适合压缩 | 需要维护词典，并把同一 term 的 posting 归并到一起 |
| 查询代价 | O(1) 随机访问一篇文档（块内解压） | O(log V) 定位 term + O(df) 遍历 posting |

一个字段在磁盘上通常**同时有三份表示**：倒排（能检索）、doc values（能排序聚合）、stored fields / `_source`（能取回原文）。这就是"倒排索引大"的第一层原因（见 4.2、10.2）。

### 1.3 从文本到 term：分析链决定索引长什么样

写入时，字段值先过一遍 **analyzer**：character filter → tokenizer → token filter（小写、去停用词、词干、同义词……），输出的每个 token 就是一个 **term**，term 才是倒排的最小单位。

```console
GET /books/_analyze
{
  "analyzer": "standard",
  "text": "Quick Brown Foxes"
}
```

`standard` analyzer 会做小写化，得到 `quick`、`brown`、`foxes` 三个 token——注意它默认**不做词干还原**，所以 `foxes` 不会变成 `fox`。换成 `english` analyzer，`foxes` 才会被 Snowball 词干化成 `fox`；此时用 `fox` 搜索能命中，用 `foxes` 反而未必（取决于查询侧是否也过同一个 analyzer）。**"为什么搜不到"这类问题，八成是写入侧与查询侧的 analyzer 不一致。**

```mermaid
flowchart LR
    A["原文<br/>Quick Brown Foxes"] --> B["tokenizer<br/>切词"]
    B --> C["token filter<br/>小写 / 词干 / 同义词"]
    C --> D["terms<br/>quick / brown / fox"]
    D --> E["倒排：每个 term 追加一个 docID"]
    A2["原文原样"] --> F["stored field _source"]
    D --> G["doc values 另存一份<br/>供排序聚合"]
```

同一条原文被推导出多个 term（分词、ngram、同义词展开）时，倒排会成倍膨胀；这是"analyzer 选得越激进，索引越大"的机制解释。

### 1.4 docID 是什么：段内的局部编号

**结论**：Lucene 内部的 docID 是**段内局部编号**，从 0 开始、连续递增，只在当前段里有意义。它不是 ES 的 `_id`，也不是任何稳定标识。

- 一个段写出后，文档按写入顺序拿到 0、1、2……；
- 跨段访问时，复合 reader 用 `docBase + 段内 docID` 换算；
- 一旦 merge，旧段的文档被重写进新段，**docID 全部重排**；删除只会在 `.liv` 里打标记，之后 docID 出现空洞（见 5.3）；
- 所以"按 docID 做游标"只在同一个 reader 生命周期内成立——这正是 `search_after` 要配 PIT（point-in-time）的原因（见 7.5）。

ES 的 `_id` 是另一回事：它是一个被索引的字段，`GET /books/_doc/1` 走的是"用 `_id` 这个 term 查倒排 → 拿到段内 docID → fetch 原文"的路径。因此 `_id` 稳定可引用，docID 不行。

### 1.5 边界与代价

| 代价 | 说明 |
| --- | --- |
| 只回答"命中集合" | 倒排不存原文，取字段值要靠 stored fields / doc values，多一次随机读 |
| 词典可能爆炸 | 高基数字段（message 原文、UUID、URL）产生的 term 数逼近文档数，词典与 FST 一起变大 |
| 范围/排序不擅长 | 倒排按 term 字典序组织，数值区间与"按值排序"都要靠 doc values |
| 写入是"倒着写" | 同一个 term 的 posting 要跨文档归并，只能靠段内 buffer + merge 收敛 |

### 1.6 实践与追问

```console
# 看一个字段最终被切成了什么
GET /books/_analyze
{ "field": "title", "text": "倒排索引与 Lucene 段" }

# 看查询被改写成什么（term / phrase / 前缀各不同）
GET /books/_search
{ "query": { "match_phrase": { "title": "倒排索引" } }, "profile": true }
```

追问方向：为什么 `match` 和 `term` 结果不一样？（`match` 会过 analyzer，`term` 原样查词典；对 `text` 字段用 `term` 查"倒排索引"通常查不到，因为词典里的 term 已被分词。）分析器与中文分词的取舍见 [mapping、分析与中文分词](mapping-analysis-and-chinese.md)。

---

## 2. 词典：FST 在堆里，block tree 在磁盘上

### 2.1 结论

词典要回答两个问题："这个 term 在不在？"和"它的 posting 在哪？"。Lucene 的答案是**两级结构**：磁盘上的 **block tree**（term 按前缀分块存放，块内共享前缀）+ 内存里的 **FST**（只索引"每个块的开头"，负责快速定位到块）。FST 常驻堆，块内容按需读盘——**用少量堆换掉绝大部分词典 IO**。

### 2.2 机制：三个文件各管一段

| 文件 | 内容 | 是否常驻内存 |
| --- | --- | --- |
| `_X.tim` | term 词典正文：按前缀分块的 term blocks，块内只存后缀与前缀长度 | 否，按需读 |
| `_X.tip` | terms index：`FST<BytesRef>`，key 是块的首 term 前缀，value 是块在 `.tim` 的指针 | **是**，打开段时加载 |
| `_X.tmd` | 元数据：字段的 term 数、`sumTotalTermFreq`、`sumDocFreq`、词典与索引的起始指针 | 是（很小） |

扩展名与职责在 `Lucene90BlockTreeTermsReader` 里可以逐一核对：`TERMS_EXTENSION = "tim"`、`TERMS_INDEX_EXTENSION = "tip"`、`TERMS_META_EXTENSION = "tmd"`；`FST_OUTPUTS = ByteSequenceOutputs.getSingleton()`。类 javadoc 把设计说得很直白：

> "A block-based terms index and dictionary that assigns terms to variable length blocks according to how they share prefixes. The terms index is a prefix trie whose leaves are term blocks. … seekExact is often able to determine a term cannot exist without doing any IO, and intersection with Automata is very fast."

三个推论直接来自这段 javadoc：

1. **"不存在"常常零 IO**：FST 上就能判定"这个前缀根本没有块"，不必读 `.tim`；
2. **前缀/正则查询在 FST 上做自动机交集很快**（见 2.4）；
3. 块大小（`minItemsInBlock` / `maxItemsInBlock`）直接决定 FST 有多大——源码默认 `DEFAULT_MIN_BLOCK_SIZE = 25`、`DEFAULT_MAX_BLOCK_SIZE = 48`。块越大，FST 条目越少、堆越省，但块内线性扫描越长。

```mermaid
flowchart LR
    A["term: 倒排"] --> B["FST（.tip，堆内）<br/>找 ≤ term 的最大块前缀"]
    B --> C["term block（.tim，磁盘）<br/>块内二分：共享前缀 + 后缀"]
    C --> D["posting 指针<br/>docStartFP / skipFP / posFP"]
    D --> E["postings（.doc/.pos）<br/>docID + freq + positions"]
```

### 2.3 为什么是 FST，而不是哈希表或纯 trie

| 结构 | 精确查找 | 前缀/范围 | 自动机交集 | 内存 |
| --- | --- | --- | --- | --- |
| 哈希表 | O(1) | **不支持**（无序） | 不支持 | 每个 key 一份完整 term |
| 纯 trie | O(len) | 支持 | 支持 | 每个字符一个节点，尾部不共享，最费 |
| **FST** | O(len) | 支持（有序） | 支持 | 共享前缀**和**后缀，最省的有序结构 |

词典需要"有序 + 省内存 + 能跑自动机"，三条同时满足的只有 FST。代价是**构建成本高**（要等所有 term 有序后再编译），所以只适合"段写完、不再改"的不可变场景——段模型正好提供了这个前提（见第 5 章）。

### 2.4 前缀、通配、正则为什么贵

**结论**：它们不是在查倒排，而是在**枚举词典**。通配/正则被编译成自动机，在 FST 上遍历出所有匹配的 term，再对每个 term 的 posting 求并集；命中的 term 越多，代价越大，与"命中多少文档"没有直接关系。

- `prefix` / `wildcard` / `regexp` 都属于 multi-term query，默认 `max_expansions = 50`：超过就截断展开，**不报错，但结果可能不完整**（被截掉的 term 对应的文档不会出现）；`timed_out` / `terminated_early` 不是它的信号——前者来自 search timeout，后者来自 `terminate_after`；
- 前置通配 `*foo` 无法利用前缀，必须扫过整棵自动机可达的词典；
- 对 `keyword` 字段可以开 `index_prefixes`，额外索引 2~5 字符的前缀（默认 `min_chars: 2`、`max_chars: 5`），把 `prefix` 查询变成一次 term 查找，代价是索引变大；
- `profile` 里能直接看到改写后的查询：`ConstantScore(...)` 包着一个 `MultiTermQueryConstantScoreBlendedWrapper`，耗时落在 `createWeight` 与 posting 求并集上。

### 2.5 边界与代价

| 现象 | 机制 | 缓解 |
| --- | --- | --- |
| 堆里 FST 很大、GC 压力高 | 每个段的 `.tip` 都常驻堆；term 基数大时单片 FST 可达数十 MB | 控制字段基数；避免把 UUID/日志原文建成 `keyword` |
| wildcard 查询打满 CPU | 遍历词典 + 多路 posting 求并集 | 用 `index_prefixes`、ngram、或在写入侧做归一化 |
| `max_expansions` 截断导致漏结果 | multi-term 查询是"最多展开 N 个 term" | 提高上限要评估内存与延迟，或改用 `terms` 精确列举 |
| merge 后 FST 重建 | 段被重写，词典重新编译 | 属于正常开销，force merge 会一次性放大它（见 5.6） |

### 2.6 实践与追问

```console
# 看前缀查询被展开成什么
GET /books/_search
{
  "query": { "prefix": { "isbn": "978" } },
  "profile": true
}

# keyword 字段加速前缀
PUT /books2
{
  "mappings": {
    "properties": {
      "isbn": { "type": "keyword", "index_prefixes": { "min_chars": 2, "max_chars": 5 } }
    }
  }
}
```

追问方向：为什么词典不整体放堆里？（term 数 × 平均长度，几十 GB 级索引根本放不下；FST 只索引块首，把堆占用压到"块数"量级。）`_X.tip` 在 Lucene 10 里还会以 `ReadAdvice.RANDOM_PRELOAD` 打开，等于让内核预读整份 terms index 到 page cache——这是"热索引第一次查询也很快"的一个细节。

---

## 3. posting list：增量编码、位打包与两级跳跃

### 3.1 结论

posting list 是"一串递增的 docID（+ 频率 + 位置）"。它快的三个原因是：**docID 递增所以只存差值**、**差值按 128 个一组用最小位宽打包**、**每 128/4096 个文档留一个跳跃点**。三者叠加，让"随机 advance 到某个 docID"和"顺序扫完"都便宜。

### 3.2 机制一：delta 编码 + 分块位打包

```text
docIDs:   3,   7,   8,   15,  16,  20, ...
delta:    3,   4,   1,    7,   1,   4, ...
块(128):  [3,4,1,7,1,4,...] → 本块最大 delta = 7 → 3 bit/值
          → 128 × 3 / 8 = 48 字节（而不是 128 × 4 字节）
```

Lucene 10 的 `ForUtil`（`BLOCK_SIZE = 128`，`BLOCK_SIZE_LOG2 = 7`）就是做这件事：把 128 个整数按"本块所需位宽"打包，类注释写明目标是 SIMD-like 加速——`bitsPerValue <= 8` 时一个 int 里塞 4 个值，`<= 16` 时塞 2 个，否则退回标量。

- **FOR（Frame Of Reference）**：整块用同一个位宽；
- **PFOR（Patched FOR）**：块里偶发一个离群值（比如 delta = 1000）时，不为它把整块位宽拉到 10 bit，而是把离群值放进"例外表"，其余值仍按低位宽打包；
- 频率、位置偏移同理（positions 也是 delta + 位打包）。

### 3.3 机制二：两级 skip

| 层级 | 间隔 | 记录内容 |
| --- | --- | --- |
| level 0 | 每 1 个 block（128 个 docID） | 本块最后一个 docID、本块字节数、指向块头的文件指针 |
| level 1 | 每 32 个 block（4096 个 docID） | 汇总指针 + impacts（块内最大打分上界） |

源码里能直接读到这个关系：`Lucene101PostingsWriter` 中 `if ((docCount & LEVEL1_MASK) == 0) { // true every 32 blocks (4,096 docs)`，而 `LEVEL1_NUM_DOCS = LEVEL1_FACTOR * BLOCK_SIZE`（`BLOCK_SIZE = ForUtil.BLOCK_SIZE = 128`）。

skip 的作用是**求交/求并时的"跳"**：两个 posting list 做交集，谁当前 docID 小谁就 `advance(target)`；有了 level 1，可以先跳到"最后一个 docID < target 的 4096 边界"，再走 level 0，最后在 128 个 docID 内线性/二分。没有 skip，就只能一个 docID 一个 docID 地爬。

`impacts` 是给 **block-max WAND / BMW** 用的：每个块记录该块内能贡献的最大分数上界，查询可以整块跳过"即使全命中也不可能进入 Top-K"的块。这也是"`_score` 越高、查询越慢"这类直觉的反面——ES 的打分算法是**带剪枝**的。

### 3.4 机制三：filter 场景用位图

filter context 不需要分数，只需要"命中/不命中"，于是结果可以表示成**按 docID 的位图**：

- 稀疏集合用 **RoaringDocIdSet**：按 docID 高 16 位分桶，桶内根据密度选"有序数组"或"65536 位定长位图"，兼顾稀疏与稠密；
- 稠密集合退化为 **FixedBitSet**（每 docID 1 bit）；
- 多个 filter 求交/求并 = 按 64 位字做 AND/OR，O(文档数/64)，比逐个 docID 归并快一个量级；
- ES 的 query cache 正是把"某个 filter 在某段上的 DocIdSet"缓存下来（见 8.3），命中时直接拿位图求交，连倒排都不用读。

### 3.5 边界与代价

| 选择 | 省了什么 | 失去了什么 |
| --- | --- | --- |
| `index_options: docs` | 不存 freq/positions，索引最小 | 无法 phrase、无法高亮、无法按词频打分（只能按出现与否） |
| `index_options: freqs` | 不存 positions | 不能做 `match_phrase`、不能高亮精确定位 |
| `index_options: positions`（text 默认） | 支持 phrase/highlight | 索引明显变大（positions 是主要的体积来源之一） |
| `norms: false` | 省掉每文档的长度归一化字节 | BM25 失去"短字段更相关"的加成 |

另外两个边界：

- **skip 只在块粒度跳**：块内 128 个 docID 仍要顺序解压，所以"命中极稀疏但分布很散"的查询（如 `docID in {1, 1000000, ...}`）并不会因为 skip 就变成 O(1)；
- **位图只适合"集合语义"**：一旦需要分数、需要 positions（phrase），还是得回到 posting 迭代器。

### 3.6 实践与追问

```console
# 看一个 term 的 posting 规模与统计
GET /books/_termvectors/1?fields=title&term_statistics=true&positions=true

# 看 filter 与 query 两种上下文的差异（前者可缓存、后者要打分）
GET /books/_search
{
  "query": {
    "bool": {
      "filter": [ { "term": { "lang": "zh" } } ],
      "must":   [ { "match": { "title": "倒排" } } ]
    }
  }
}
```

追问方向：为什么 `filter` 比 `must` 快？（filter context 是 `COMPLETE_NO_SCORES`，收益来自不算分、位图集合运算与 query cache；WAND/BMW 之类的剪枝是 scoring 侧的事，filter 不走那条路径，而 `must` 要逐条算 BM25。）`term` 查询命中的文档很多时为什么反而慢？（df 大 → 要遍历/求并的 posting 长，位图构建也贵。）

---

## 4. 列存：doc values、stored fields 与 `_source`

### 4.1 结论

排序、聚合、脚本读字段，靠的是 **doc values**（docID → 值的列式存储）；返回原文，靠的是 **stored fields**，而 `_source` 只是其中"整条 JSON"那一个 stored field。**倒排回答"谁命中"，doc values 回答"它的值是多少"，stored fields 回答"原文长什么样"。**

### 4.2 四种存储的职责对照

| 结构 | 方向 | 谁在用 | 典型文件 |
| --- | --- | --- | --- |
| 倒排 postings | term → docID | 检索、过滤、phrase | `.tim/.tip/.doc/.pos` |
| doc values | docID → 值（列式） | 排序、聚合、脚本、`sort`、`join` | `.dvd/.dvm` |
| stored fields | docID → 字段原值 | fetch、highlight、`store: true` | `.fdt/.fdx/.fdm` |
| `_source` | docID → 整条 JSON | 返回文档、reindex、update | 就是 stored fields 里的一个字段 |

同一个字段如果既要检索又要排序，**两份都会写**：倒排一份、doc values 一份。所以"给所有字段开 doc values"会让索引明显变大，而"为了省空间关掉 doc values"会让排序聚合直接不可用。

doc values 的物理形态值得记一句：

- 数值型：按 docID 顺序连续存放，块内用 GCD/位宽压缩，支持 O(1) 随机访问；
- 字符串型：先建 **ordinal**（字典序编号），列里只存 ordinal，聚合时按 ordinal 分组，最后再映射回原字符串；
- 这也是 `terms` 聚合要先构建 **global ordinals** 的原因——跨段比较字符串太贵，先把每个段的 ordinal 映射到分片级序号，再按序号聚合（`eager_global_ordinals` 可以在 refresh 时预构建，降低查询时的延迟）。

```mermaid
flowchart TB
    Q["聚合 / 排序请求"] --> DV["doc values<br/>docID → ordinal / 数值"]
    DV --> GO["global ordinals<br/>段内 ordinal → 分片级序号"]
    GO --> AGG["按序号分组、求和、取 Top-N"]
    AGG --> MAP["ordinal → 原字符串"]
    F["fetch 请求"] --> SF["stored fields<br/>加载 _source"]
    SF --> HIT["SearchHit"]
```

### 4.3 `doc_values: false` 的边界

| 场景 | 关掉 doc values 后 |
| --- | --- |
| `sort` / `aggs` / `script` 读该字段 | 直接报错：no doc values |
| `exists` 查询 | 仍可用，但会退化到 `_field_names` 或 norms（取决于字段配置），更慢 |
| 仅用于 `term`/`range` 过滤 | 没问题，过滤走倒排，不需要 doc values |
| 磁盘与写入 | 省空间、写得更快（少一份列存） |

判断标准很简单：**这个字段会不会出现在 `sort`、`aggs`、`script`、`docvalue_fields` 里？** 会，就必须留着；只做过滤的字段（比如一个只用于 `term` 的枚举）可以关。注意这是 mapping 级决定，改回来要 reindex。

### 4.4 stored fields 与 `_source` 的区别

- `_source` 默认开启，把整条文档的 JSON 原样存进一个 stored field，读取时按 `_source_includes`/`_source_excludes` 过滤；
- 单字段 `store: true` 是"额外再存一份该字段的原值"，用于 `stored_fields` 精确取字段、或 `_source` 关闭后仍能返回少量字段；
- stored fields 按块压缩，压缩算法由 `index.codec` 决定：`default` 用 LZ4（快），`best_compression` 用 DEFLATE（省盘、慢）；
- `_source` 是**被压缩后的整条 JSON**，不是逐字段解压——所以"只取一个字段"并不能少读多少磁盘，只能少解析。

`_source: false` 的代价是硬性的（官方文档列得很清楚）：`update`、`update_by_query`、`reindex` 不可用，Kibana Discover、高亮、跨版本 reindex 全部失效。**省磁盘请优先调 `index.codec: best_compression`，而不是关 `_source`。**

### 4.5 synthetic source 与 `columnar_stored`

`_source` 的存储模式在 9.x 是一个 index setting：

```console
PUT /logs-synthetic
{
  "settings": {
    "index.mapping.source.mode": "synthetic"
  },
  "mappings": {
    "properties": {
      "message":   { "type": "text" },
      "service":   { "type": "keyword" },
      "timestamp": { "type": "date" }
    }
  }
}
```

| 模式 | 行为 | 代价 |
| --- | --- | --- |
| 默认（stored） | 原样存整条 JSON | 磁盘占用最高，读取最快 |
| `disabled` | 不存 `_source` | update/reindex/highlight 全废；`logsdb`/`time_series` 索引不允许 |
| `synthetic` | 不存原文，返回时用 doc values + stored fields **重建** | 读取更慢；数组结构会被"摊平"（`[{"a":1},{"b":2}]` 可能变成 `{"a":1,"b":2}`）；字段按 mapping 名而非原样返回；`ignore_malformed`/`ignore_above` 的丢弃值需要额外存储；**9.5 文档标注需要订阅** |
| `columnar_stored` | 9.5 新增，preview | 更偏列存，细节以版本文档为准，不建议现在押注 |

两条实践结论：

1. 旧写法是在 mapping 里写 `"_source": { "mode": "synthetic" }`，ES 9 已把它标记为废弃，并提示改用 `index.mapping.source.mode`（`SourceFieldMapper` 里的废弃文案就是这个意思）；新集群直接用 index setting。
2. synthetic 适合"日志/指标这类字段结构固定、只要原文用于展示"的场景；**不适合**依赖原始 JSON 结构（嵌套数组、动态字段）的业务。开之前先确认：你的应用是否用 `_source` 做 update 或 reindex。

### 4.6 实践与追问

```console
# 只取需要的字段，减少网络与解析
GET /books/_search
{
  "_source": { "includes": ["title", "price"] },
  "query": { "match": { "title": "倒排" } }
}

# 直接从 doc values 取列值（不解析 _source）
GET /books/_search
{ "size": 5, "docvalue_fields": ["price", "publish_date"], "query": { "match_all": {} } }
```

追问方向：为什么 text 字段不能排序？（text 默认没有 doc values——分词后的 term 排序没有业务意义；要排序请用 `.keyword` 子字段，或显式开 `fielddata`，后者是堆内构建，见 8.5。）为什么聚合结果和 `_source` 里的值偶尔对不上？（`_source` 是原文，doc values 是索引时的规范值：日期被转成 epoch、`ignore_above` 超长被丢弃、`scaled_float` 被缩放。）

---

## 5. 段的不可变模型：refresh、删除、更新与 merge

### 5.1 结论

Lucene 索引是"一堆不可变的段（segment）"。**写入先进内存 buffer + translog，refresh 把 buffer 刷成一个新段并打开新 reader，数据才可见；删除只是标记；更新 = 删旧 + 建新；merge 把多个段重写成一个，顺带物理清掉墓碑。** 这一条模型解释了 ES 的近实时、写放大、以及"删了数据磁盘不降"。

段目录里常见的文件（按角色记，不必背全）：

| 文件 | 角色 |
| --- | --- |
| `segments_N` | **提交点**：本次快照由哪些段组成、各自的删除文件、版本号 |
| `_X.si` | 段元信息（docCount、排序、codec 等） |
| `_X.tim/.tip/.tmd` | 词典与 terms index（第 2 章） |
| `_X.doc/.pos/.pay` | postings、positions、payload/offsets |
| `_X.dvd/.dvm` | doc values 数据与元数据 |
| `_X.fdt/.fdx/.fdm` | stored fields（`_source` 在这里） |
| `_X.nvd/.nvm` | norms（长度归一化） |
| `_X.liv` | live docs：哪些 docID 还活着 |
| `_X.cfs/.cfe` | 复合文件（小段把多个文件打包，减少 fd） |

### 5.2 refresh：新段诞生，可见性切换

```mermaid
flowchart LR
    A["index / bulk 请求"] --> B["写 translog（按 durability 刷盘）"]
    A --> C["写入 IndexWriter 内存 buffer"]
    C --> D["refresh（默认每 1s）"]
    D --> E["IndexWriter flush：buffer 写成新段文件"]
    E --> F["打开新的 DirectoryReader"]
    F --> G["搜索可见（尚未 commit、未 fsync）"]
```

关键点：

- refresh 的触发是 `index.refresh_interval`（默认 `1s`），也可以手动 `POST /idx/_refresh` 或请求级 `?refresh=true|wait_for`；
- refresh 只**写段 + 换 reader**，既没有 fsync 段文件，也没有写新的 `segments_N`；
- 每个段一旦写出就不可变：文档不能原地改，字段不能原地加，postings 不能原地插；
- 段越多，查询时"每段都要定位一次词典、遍历一次 posting"的固定开销越大——这是 merge 存在的第一个理由。

### 5.3 删除：tombstone 与 `.liv`

删除不会重写段，只是在段的 **live docs** 位图（`.liv`）里把对应 docID 标成 0：

- 查询时 `Bits` 过滤掉死文档，`_stats` 里体现为 `docs.deleted`；
- `doc_count` 与 `docs.count` 的差异、`aggs` 里"文档数对不上"的疑惑，多半来自这里；
- 死文档占的磁盘**不会因为删除而释放**，要等包含它的段被 merge 重写；
- 段内 docID 出现空洞，posting 遍历要跳过——死文档比例高时查询会变慢（这也是 `deleted docs` 比例要监控的原因）。

### 5.4 更新：delete + index

ES 的"更新"在 Lucene 层就是**先按 `_id` 找到旧文档并标记删除，再写入一条新文档**：

- 旧文档变 tombstone，新文档可能落在同一个段，也可能落到新段；
- `_version` 递增，`if_seq_no`/`if_primary_term` 做乐观并发控制；
- 因此"更新一个文档"的代价 ≈ "删一个 + 写一个"，**更新越频繁，墓碑越多，merge 压力越大**；
- `_update` / `_update_by_query` 也走这条路；`scripted_upsert` 只是把脚本放在写入前执行，不改变物理模型。

### 5.5 merge 与 TieredMergePolicy

merge 把若干小段重写成一个更大的段：**重排 docID（压缩掉空洞）、丢弃 tombstone、重建词典/postings/doc values、生成新的 `segments_N`**。

ES 默认用 `TieredMergePolicy`，核心参数（Lucene 10.1 源码字段默认值，已核对）：

| 参数 | 默认值 | 含义 |
| --- | --- | --- |
| `segmentsPerTier` | 10 | 同一"大小层"里最多保留多少段 |
| `maxMergeAtOnce` | 10 | 一次常规 merge 最多合并多少段 |
| `floorSegmentMB` | 2 MB | 小于它的段视为同一层，优先合并 |
| `maxMergedSegmentMB` | 5 GB | 单段上限，超过就不再参与常规 merge |
| `deletesPctAllowed` | 20% | 死文档比例超过它就优先触发 merge |
| `forceMergeDeletesPctAllowed` | 10% | `only_expunge_deletes` 的触发阈值 |

策略直觉：**大小相近的段才值得合并**（tiered），小段快速收敛、大段尽量不动；死文档多、段数多的 shard 优先被挑中。merge 是后台线程做的，但会抢 IO 与 CPU，并且**merge 期间新写入继续产生新段**，所以"段数"是一个动态平衡，不是"merge 完就永远 1 个段"。

```mermaid
flowchart LR
    A["段: 2MB, 3MB, 4MB, 60MB, 200MB"] --> B["TieredMergePolicy<br/>按大小分层挑候选"]
    B --> C["合并 2/3/4MB → 新段 9MB<br/>丢弃 tombstone、重排 docID"]
    C --> D["写新 segments_N（提交点切换）"]
    D --> E["旧段文件延迟删除（还有读者在用时不能删）"]
```

### 5.6 force merge：收益与风险

```console
# 只对不再写入的索引做；合并成 1 个段
POST /logs-2026.10.01/_forcemerge?max_num_segments=1

# 只清理删除率高的段
POST /logs-2026.10.01/_forcemerge?only_expunge_deletes=true
```

**收益**：

- 段数降到 1，查询时只定位一次词典、只遍历一份 posting；
- 死文档被物理清除，磁盘与查询都受益；
- 单段可以用更简单的数据结构与更少的文件句柄，压缩率通常也更好。

**风险**（官方文档逐条列过，这里转述）：

| 风险 | 细节 |
| --- | --- |
| 临时磁盘膨胀 | 合并到 1 段时，shard 可能临时需要**最多 3 倍**空间 |
| 长任务、不可取消 | 默认阻塞到完成；`wait_for_completion=false` 返回 task id，但该任务**不可取消** |
| 大段不再参与常规 merge | force merge 产出的 >5GB 段不会被 TieredMergePolicy 再合并，之后软删除会持续累积，磁盘只增不减 |
| 只该对只读索引做 | 对仍在写入的索引反复 force merge，会让新文档无法增量备份（快照变贵），并为每次写入支付重写成本 |
| 线程池很窄 | `force_merge` 线程池固定为 `max(1, allocatedProcessors / 8)`，多 shard 并行度有限，容易打满 IO |

**"删除后磁盘不降"的正确解释**：删除只写 `.liv`，空间要等 merge（常规 merge 或 `_forcemerge`）重写段才释放；`_forcemerge?only_expunge_deletes=true` 只重写"删除率超过 10%"的段，删除率低的段不会被碰。

### 5.7 实践与追问

```console
GET /books/_segments          # 每个 shard 有哪些段、各多大、有多少删除
GET /books/_stats             # docs.count / docs.deleted / segments.count
```

追问方向：为什么 refresh 间隔调大能提升写入吞吐？（refresh 越频繁，产生的段越多、merge 越频繁；写入吞吐与"可见延迟"是一对直接 trade-off。）为什么 merge 会导致搜索毛刺？（merge 抢 IO，同时旧段在新段写完前不能删，page cache 被两边挤占。）

---

## 6. 提交点与恢复：commit point、translog 与 flush

### 6.1 结论

**refresh 让数据"可见"，flush 才让数据"持久"。** 持久化的完整含义是两件事：Lucene 层写下一个新的 **commit point**（`segments_N`，并 fsync 段文件与目录），ES 层把 **translog** 截断到"这次 commit 之后不再需要重放"的位置。崩溃恢复 = 找最新 commit point 打开段 + 重放 translog 里 commit 之后的操作。

### 6.2 Lucene commit：`segments_N` 就是"快照清单"

`IndexWriter#commit` 做的事可以概括为：

1. 把内存 buffer 里剩下的文档 flush 成段（和 refresh 共用同一套写段逻辑）；
2. 对所有新段文件、删除文件执行 `fsync`；
3. 写一个新的 `segments_N`（内容是"这次快照包含哪些段、各自的删除位图、版本号、用户数据"），`fsync` 它；
4. `fsync` 目录项，保证"新文件存在"这件事本身落盘。

`segments_N` 是**原子切换点**：旧文件不会被原地改，只会新增一个 N+1。打开索引时取 N 最大的那个，就得到一份一致的段集合。删除、合并都是"写新清单 → 旧清单作废"，所以任何时刻磁盘上总有一份完整可用的快照。

### 6.3 translog：ES 层的 WAL

translog 是**每个 shard 一份**的追加日志，记录"这次写入了什么"，在 Lucene commit 之前承担持久化责任：

| 配置 | 默认 | 行为 |
| --- | --- | --- |
| `index.translog.durability` | `request` | 每个 index/bulk 请求返回前 `fsync` translog——**已确认的写不会因为进程崩溃丢失** |
| `index.translog.durability: async` | — | 每 `index.translog.sync_interval`（默认 5s）`fsync`，崩溃可能丢最近一个窗口 |
| `index.translog.flush_threshold_size` | 10 GB（8.15+；8.11 及更早 512mb） | translog 超过它就触发一次 flush（避免恢复时重放太久） |

注意 `request` 只保证"translog 落盘"，不保证"段文件落盘"。段还在 page cache 里也没关系：重启后从 commit point + translog 重放，数据一样能回来——这是 WAL 的标准套路。

### 6.4 flush：把两条线对齐

```mermaid
flowchart TD
    A["POST /idx/_flush"] --> B["Lucene commit<br/>fsync 段 + 写 segments_N + fsync 目录"]
    B --> C["translog roll<br/>开新 generation"]
    C --> D["旧 generation 文件可删<br/>（其内容已进段）"]
    D --> E["恢复时只需重放<br/>commit 之后的 translog"]
```

`_flush` 的收益是**缩短恢复时间**（要重放的 translog 更短）和**释放 translog 磁盘**；代价是一次真实的 fsync 与潜在的段增多。所以：

- 不要定时高频 `_flush`，让 `flush_threshold_size` 自然触发即可；
- 计划内重启/升级前手动 flush 一次，能显著缩短启动恢复；
- 真正控制"可见延迟"的是 refresh，不是 flush——两者常被混为一谈，这是面试高频陷阱。

### 6.5 边界与代价

| 误解 | 事实 |
| --- | --- |
| "refresh 之后数据就安全了" | 只可见，未 fsync、未 commit；进程崩溃后靠 translog 重放 |
| "flush 之后就不会丢" | `durability: async` 下，flush 之前的写入仍可能丢一个 sync 窗口 |
| "translog 是全局的" | 每 shard 一份，主副分片各自维护；恢复也按 shard 进行 |
| "关掉 translog 能提速" | `index.translog.durability: async` 能提速，但丢写窗口变大；完全关闭不在正常选项里 |

### 6.6 实践与追问

```console
GET /books/_stats/translog
GET /books/_recovery?human      # 看每个 shard 恢复时重放了多少 translog
```

追问方向：为什么 translog 不能替代 Lucene commit？（translog 是"操作流水"，重放它需要重新分析、重新写段；commit 是"结果快照"，打开就能查。前者保证不丢，后者保证快速启动。）为什么大 bulk 之后容易看到 merge 与 flush 同时发生？（一次 bulk 产生大量段，`flush_threshold_size` 与 merge 策略同时被触发。）

写入路径的完整链路（shard 路由、主副复制、`wait_for_active_shards`）见 [写入路径与近实时](write-path-and-near-real-time.md)。

---

## 7. 查询执行：query phase 与 fetch phase

### 7.1 结论

一次搜索是**两段式**：query phase 在每个分片本地跑查询、打分、用优先队列留下 `from + size` 条候选，只把 docID 与分数（或排序值）回给协调节点；协调节点归并出全局 Top-K，再发 fetch phase 只取回这几十条的 `_source`/stored fields。**原文永远只取"要返回的那一页"，不取"参与竞争的全部"。**

### 7.2 机制：两段的职责划分

```mermaid
sequenceDiagram
    participant C as 协调节点
    participant S1 as shard 1
    participant S2 as shard 2
    C->>S1: QuerySearchRequest（query, from, size, sort, aggs）
    C->>S2: QuerySearchRequest
    S1->>S1: rewrite → Weight → 遍历 posting → 打分 → Top-K 堆
    S2->>S2: 同上
    S1-->>C: TopDocs（docID + score）+ total hits + aggs
    S2-->>C: TopDocs（docID + score）+ total hits + aggs
    C->>C: TopDocs.merge → 全局 Top-K，切出 [from, from+size)
    C->>S1: FetchSearchRequest（docIdsToLoad）
    C->>S2: FetchSearchRequest（docIdsToLoad）
    S1-->>C: SearchHit（stored fields + _source）
    S2-->>C: SearchHit
    C->>C: 拼装 hits，返回客户端
```

对应源码：`QueryPhase#execute` 里构建 `CollectorManager` 并调用 `searcher.search(query, collectorManager)`；每个分片的 collector 管理器里同时挂着 TopDocs collector 与 aggs collector。fetch 侧 `FetchPhase#execute(SearchContext context, int[] docIdsToLoad, ...)` 的签名直接说明它只处理"协调节点点名要的那批 docID"。

### 7.3 `_score` 在哪个阶段算

**在 query phase、在分片本地算**，算完就随 TopDocs 回给协调节点，协调节点不重算。

- BM25 需要三样东西：term 在本段的 `docFreq`、全字段的 `sumTotalTermFreq`、文档长度（norms）。这些统计都来自**本地段的词典元数据**，所以打分天然是"分片本地视角"；
- 默认 `search_type=query_then_fetch` 下，各分片的 idf 略有差异，跨分片分数严格来说不可比；
- 需要全局统计时用 `search_type=dfs_query_then_fetch`：先跑一轮 DFS 收集全局 term 统计，再在 query phase 打分，代价是多一轮往返；
- 只排序不打分时（`sort` + 不设 `track_scores`），Lucene 用 `ScoreMode.COMPLETE_NO_SCORES`，直接跳过打分——这是"加 `sort` 之后查询变快"的原因之一。

打分公式、`boost`/`function_score` 的取舍见 [Query DSL 与打分](query-dsl-and-scoring.md)。

### 7.4 Top-K 是怎么维护的

- 每个分片为每个段建一个大小为 `from + size` 的**优先队列（小顶堆）**，逐文档打分、比堆顶、必要时替换；
- 多段结果在分片内先归并一次（Lucene 的 `CollectorManager` 支持按 slice 并行收集再 reduce）；
- 协调节点把各分片的 TopDocs 做 k-way merge，取全局前 `from + size`，再切掉前 `from` 条。

两个直接推论：

1. **`from` 越大，堆越大、每个分片要维护的候选越多**，协调节点归并的输入也越多——这就是深分页贵的根源，而不是"跳过前 N 条"本身；
2. `track_total_hits` 默认只精确统计到 10000（超过就返回 `"relation": "gte"`），因为精确计数要遍历全部命中，代价与 `size` 无关、与 `df` 有关。

### 7.5 `search_after` 与聚合为什么"不需要 fetch"

需要把两件事分开说：

| 场景 | 需要 fetch 吗 | 省掉的是什么 |
| --- | --- | --- |
| 普通 `from + size` 深分页 | 只 fetch 返回页 | 不 fetch 被跳过的文档，但**要在每个分片维护 from+size 的堆** |
| `search_after` + PIT | 只 fetch 返回页 | 省掉"每个分片维护 from+size 堆"和"协调节点归并 from+size"；跳过前缀不产生任何 fetch |
| 聚合 / 计数（`size: 0`） | **完全不 fetch** | 结果在 query phase 由 aggs collector 产出，协调节点只做 reduce |

`search_after` 的机制是：拿上一页最后一条的**排序值**（sort values），拼成一个"严格大于该排序值"的查询条件，下一页从那里继续。它要求排序**全序且稳定**，所以实践中配 PIT（固定 reader 视图）+ `_shard_doc` 作为 tiebreaker：

```console
POST /books/_pit?keep_alive=1m
# → 返回 pit_id

GET /_search
{
  "size": 100,
  "query": { "match": { "title": "倒排" } },
  "sort": [ { "price": "asc" }, { "_shard_doc": "desc" } ],
  "search_after": [ 59.9, 123456 ],
  "pit": { "id": "<pit_id>", "keep_alive": "1m" }
}
```

注意：**`search_after` 并不减少 fetch 的条数**（每页仍要取回原文），它减少的是"参与竞争与归并的候选集"。把这一点讲清楚，比笼统说"search_after 不需要 fetch"更经得起追问。深分页的完整方案对比见 [搜索分页与聚合](search-pagination-and-aggregations.md)。

### 7.6 边界与代价

| 边界 | 说明 |
| --- | --- |
| 深分页 | `from + size` 有 `index.max_result_window`（默认 10000）上限，且内存/归并成本随 from 线性增长 |
| 分片数放大成本 | 每个分片都要跑一遍 query、维护一份堆；分片越多，协调节点归并越贵（"分片不是越多越好"的机制解释） |
| 分数不可比 | 默认本地统计；需要全局 idf 时用 DFS，但多一轮 |
| fetch 是随机读 | 按 docID 取 stored fields，段内是随机访问；返回字段越多、`_source` 越大，fetch 越慢 |
| 聚合吃内存 | `terms` 高基数、`cardinality` 精度、`nested` 聚合都会放大堆占用；`size:0` 只省 fetch，不省聚合本身 |

### 7.7 实践与追问

```console
GET /books/_search
{
  "profile": true,
  "query": { "match": { "title": "倒排" } },
  "size": 10
}
```

`profile` 输出会把时间拆成 `query`、`rewrite_time`、`collector` 和每个查询节点的 `advance`/`score`/`build_scorer` 次数——判断"慢在打分、慢在词典展开、还是慢在 fetch"最快的手段。

追问方向：为什么 `size: 0` 的聚合比 `size: 10` 的搜索快一截？（少一次 fetch 与 `_source` 解析，尤其文档大时差异明显。）为什么加了 `sort` 之后 `_score` 是 `null`？（不打分；需要分数就加 `track_scores: true`。）

---

## 8. 缓存体系：page cache、query cache、request cache、fielddata

### 8.1 结论

ES 有四层缓存，重要性排序是：**OS page cache ≫ query cache > request cache > fielddata**。page cache 在堆外、由内核管理、缓存的是"段文件的页"；后三者都在堆内、各自只解决一类重复计算。**把堆都给 page cache 是错的，把 page cache 当不存在也是错的**——段文件读取几乎全靠它。

### 8.2 四层缓存对照

| 缓存 | 位置 | 缓存什么 | 默认大小 | 失效时机 |
| --- | --- | --- | --- | --- |
| OS page cache | 内核（堆外） | 段文件的数据页（`.tim/.doc/.dvd/.fdt`…） | 无显式上限，吃满空闲内存 | 内存压力回收、文件被重写 |
| query cache | 节点堆 | filter context 在**每个段**上的 DocIdSet | `indices.queries.cache.size` = **10%** 堆（static） | 段变化（refresh/merge）、LRU 淘汰 |
| request cache | 节点堆（按 shard） | `size:0` 请求的完整响应（`hits.total`、aggs、suggest） | `indices.requests.cache.size` = **1%** 堆 | shard refresh、mapping 更新、LRU、`_cache/clear` |
| fielddata cache | 节点堆 | text 字段的"倒排 → 列式"展开结果 | `indices.fielddata.cache.size` 默认 `-1`（文档口径 unbounded，不主动淘汰） | 段被回收、手动 clear；靠断路器兜底 |

### 8.3 page cache：真正的主力

- 段文件通过 directory 读取（默认 `hybridfs`：小文件 mmap、大文件 NIO），读到的页留在内核 page cache；
- 热索引的查询几乎不产生真实磁盘 IO——第一次读之后，词典块、postings、doc values、stored fields 都在内存里；
- Lucene 10 对 `.tip`（terms index）用 `ReadAdvice.RANDOM_PRELOAD` 打开，等于主动预读整份 terms index，减少"第一次查询的冷启动"；
- 这也是"ES 堆不要超过物理内存一半、剩下留给 page cache"的经验来源：堆太大反而挤压 page cache，查询变慢、GC 变长。

### 8.4 query cache：只服务 filter，且按段存

官方文档口径（已核对）：

- 只有 **filter context** 的查询结果会被缓存；"Term queries and queries used outside of a filter context are not eligible for caching"；
- **每个节点一个 query cache，所有 shard 共享**；
- 缓存粒度是**段**：只有"段内文档数 ≥ 10000 且 ≥ 该 shard 总文档数的 3%"的段才会被缓存，最多缓存 10000 个查询；
- `index.queries.cache.enabled` 可以按索引关闭；
- 段被 merge 后，旧段的缓存条目自然失效（key 里的段对象没了），所以**频繁 refresh/merge 的索引，query cache 命中率天然低**。

命中时省掉的是"重新遍历 posting 求交集"：直接拿缓存的 DocIdSet 与其它条件做位运算（见 3.4）。因此它对**高选择性、重复出现的 filter**（比如 `status = "paid"`、`tenant_id = 42`）收益最大；对一次性 filter 只是白占内存。

### 8.5 request cache：缓存"整个分片结果"

- 只缓存 `size: 0` 的请求（聚合、计数、suggest），`hits` 数组本身不缓存；文档明确写了"it will cache `hits.total`, aggregations, and suggestions"；
- `index.requests.cache.enable` 默认 `true`，可按索引关、也可请求级 `?request_cache=false` 覆盖；
- **key 是整个请求体的 hash**，JSON 键顺序不同就不命中（客户端最好用 canonical JSON）；
- 失效时机是 **shard refresh**——文档一变，缓存就作废。所以它适合"索引几乎不变、聚合反复跑"的场景（报表、看板），不适合高频写入的索引；
- 带 `now` 的查询、含随机函数的 script query 不会被缓存。

### 8.6 fielddata：text 排序聚合的代价

text 字段没有 doc values（4.3），要对它排序/聚合，只能把倒排"反转"成 `docID → term` 的列式结构，这就是 **fielddata**：

- 在**堆内**按段构建，构建后常驻，不随查询结束释放；
- `indices.fielddata.cache.size` 默认 `-1`（官方口径 unbounded），含义是"不主动淘汰"，堆只增不减——这是 ES 最经典的 OOM 来源；
- 兜底是 fielddata 断路器（`indices.breaker.fielddata.limit`，默认 40% 堆）：超限直接拒绝请求，而不是把节点打死；
- 即便设了 cache size 让它淘汰，淘汰后下次查询又要重建，表现为"周期性延迟尖刺"。

正确做法不是调大 fielddata，而是**加 `.keyword` 子字段**（`"fields": { "keyword": { "type": "keyword", "ignore_above": 256 } }`），让排序聚合走 doc values：

```console
PUT /books
{
  "mappings": {
    "properties": {
      "title": {
        "type": "text",
        "fields": { "keyword": { "type": "keyword", "ignore_above": 256 } }
      }
    }
  }
}

# 会报 "Fielddata is disabled on text fields by default"
GET /books/_search
{ "size": 0, "aggs": { "by_title": { "terms": { "field": "title" } } } }

# 正确：走 keyword 子字段的 doc values
GET /books/_search
{ "size": 0, "aggs": { "by_title": { "terms": { "field": "title.keyword" } } } }
```

### 8.7 边界与排查

```console
GET /_nodes/stats/indices/query_cache,request_cache,fielddata?human
GET /_stats/request_cache?human
POST /books/_cache/clear?query=true&request=true&fielddata=true   # 仅排查用
```

| 症状 | 先看 | 常见结论 |
| --- | --- | --- |
| 查询 P99 周期性抖动 | merge 频率、fielddata 是否反复重建 | 段太多或 fielddata 在淘汰重建 |
| 堆老年代缓慢上涨 | fielddata 大小、FST（`segments.memory`） | text 聚合没走 keyword 子字段 |
| 首次查询慢、之后快 | page cache 命中、`_segments` 段数 | 冷启动，属正常 |
| 聚合结果变慢但 CPU 不高 | request cache 命中率、refresh 间隔 | 索引频繁 refresh，缓存一直失效 |

---

## 9. Lucene 10 / ES 9 带来了什么变化

### 9.1 结论

9.0 的底层换成了 **Lucene 10 + JDK 21**，变化集中在四类：**postings 解码的向量化**、**向量检索的 API 与量化收敛**、**分析器（Snowball 等）的行为变化**、**`_source` 存储模式的可配置化**。前三类里，只有分析器变化会**直接让存量索引"查不到"**，所以升级时最该关注 reindex。

### 9.2 变化清单

| 变化 | 具体内容 | 对使用者的影响 |
| --- | --- | --- |
| 运行时 | Lucene 10 的运行时下限是 **JDK 21**；向量化依赖 Panama Vector API，没有则回退标量实现 | 插件/自定义 analyzer 要按 JDK 21 重新编译验证 |
| postings 格式 | 新 codec `Lucene101Codec` / `Lucene101PostingsFormat`；压缩块为 **128 个文档**（`ForUtil.BLOCK_SIZE = 128`），skip 的 level 1 仍是每 32 块（4096 doc） | 段格式与 8.x 不通用；升级必须让 Lucene 重写段（ES 升级流程会处理） |
| 向量 | `KnnVectorValues` 转向随机访问；Lucene 10 移除的是 **Lucene 9.11 的 8-bit scalar quantization 格式**（该格式有 bug）。ES 自己的 `int8_hnsw` / `int8_flat` 是独立实现，9.x 仍支持且是默认量化之一 | 受限的是 Lucene 9.11 原生 8-bit 索引，不是 ES 的 int8 向量；这类旧索引通常直接 reindex 更干净 |
| 分析器 | Snowball 升级：**German2 并入 German**；`RomanianAnalyzer` 把 cedilla 形式规范化为逗号形式；`PersianAnalyzer` 新增 `PersianStemFilter` | 这些语言的分析结果变化 → 旧索引里的 term 与新查询的 term 对不上，**官方明确建议 reindex**（Romanian 在迁移指南里点名） |
| API 清理 | 移除 memory codec、`IndexReader#document`/`getTermVectors` 等旧 API；doc values update 只允许"纯 doc values 字段" | 自研插件/直接调 Lucene 的应用要改代码 |
| `_source` 模式 | 从 mapping 参数 `_source.mode` 迁移到 index setting `index.mapping.source.mode`；旧写法有废弃警告 | 新建索引直接用 index setting；旧索引升级时留意告警 |
| ES 9.5 新增 | `columnar_stored` 模式（preview） | 观望，不要在生产押注 |

### 9.3 为什么"分析器变了必须 reindex"

倒排里存的是**分析后的 term**，查询时也用同一套 analyzer 生成 term。分析器版本一变：

- 旧文档的 term 是旧算法产出的（比如 `German2` 的词干结果）；
- 新查询的 term 是新算法产出的；
- 两者不再相等 → 词典里找不到 → **召回率静默下降**，不报错、不告警。

这解释了为什么"升级 ES 后某些德语/罗马尼亚语查询结果变少"是真实存在的升级事故形态。判断方法：对比升级前后 `_analyze` 的输出；处置方法：reindex（这也是为什么不能随手 `_source: false`——没有原文就没法 reindex）。

### 9.4 边界与代价

- **段格式兼容 ≠ 查询兼容**：Lucene 能读旧段，但读出来的 term 不会自动重新分析；
- **reindex 成本**：要读 `_source` + 重新分析 + 重新写段，索引越大越久；可以用 `_reindex` 的 `slices` 并行、`wait_for_completion=false` 异步；
- **不能只 reindex 一部分**：同一索引里新旧 term 混存时，查询只能命中一半，必须整索引重建；
- **别指望 force merge 解决**：merge 只是重写已有 term，不会重新过 analyzer。

### 9.5 实践与追问

```console
# 升级前抽查：分析结果是否变化
GET /legacy/_analyze
{ "analyzer": "german", "text": "Häuser" }

# 并行 reindex
POST /_reindex?wait_for_completion=false
{
  "source": { "index": "legacy" },
  "dest":   { "index": "legacy_v2" },
  "script": { "source": "ctx._source.remove('legacy_field')" }
}
```

追问方向：为什么 postings 用 128 的块？（按 128 个 docID/块做位打包，解码、skip 都以块为组织单位；skip 分两级——块内仍顺序解压，块间每 32 块（4096 doc）一跳。块再大压缩率略好，但随机 advance 的块内扫描变长；128 是解压吞吐与随机访问的平衡点。）升级 ES 大版本时你的检查清单是什么？（分析器输出、`_source` 是否可重建、插件兼容、int8 向量、快照/回滚路径。）

---

## 10. 反例与边界：ES 不适合做什么

### 10.1 为什么不能当主库

| 缺口 | 机制原因 | 后果 |
| --- | --- | --- |
| 无跨文档事务 | Lucene 只有单文档原子性；ES 没有跨 shard 的 2PC | 转账、库存扣减这类"多行一致"要么业务补偿，要么放回关系库 |
| 近实时而非实时 | 写入先进 buffer，refresh 后才可见（默认 1s） | 写后立刻读可能读不到；`?refresh=wait_for` 有性能代价 |
| 更新是删+建 | 段不可变，update = tombstone + 新文档 | 高频更新 → 墓碑膨胀 + merge 压力 + 写放大 |
| 无约束/外键/join | 只有 `join` 字段（同一 shard 内的父子文档），没有参照完整性 | 唯一性、级联删除都要应用层兜 |
| 深分页与聚合有内存上限 | Top-K 堆、`max_result_window`、聚合桶内存 | 报表类"随便翻到第 10 万条"做不到 |
| 一致性与脑裂 | 写关注 `wait_for_active_shards`、主分片选举 | 网络分区时的取舍需要理解 quorum，不是"写了就一定在" |

一句话：**把 ES 当"可搜索的副本"，而不是"唯一真相"**；真相放关系库/对象存储，ES 通过 CDC/binlog 同步，允许重建。

### 10.2 为什么"倒排索引大"

同一份数据被存了多份，且每份都有自己的放大因子：

| 放大来源 | 说明 |
| --- | --- |
| 多份表示 | 倒排 + doc values + stored fields（`_source`）+ norms，一个字段最多四份 |
| term 展开 | 分词、ngram、同义词、`index_prefixes` 都会让 term 数成倍增长 |
| positions | 支持 phrase/highlight 的代价，通常比纯 docID 列表大一个量级 |
| 词典与 FST | 高基数字段的词典本身就很大，FST 还要常驻堆 |
| 段碎片 | 未 merge 的小段各自带一份词典/元数据，重复开销 |
| 墓碑 | 删除/更新留下的死文档直到 merge 才释放 |

所以"ES 磁盘占用是原始 JSON 的 2~3 倍"这类经验值，本质是"多份表示 + term 展开 + 未 merge"的叠加，不是一个固定系数。

### 10.3 为什么不建议对 text 字段排序/聚合

- text 没有 doc values，排序聚合要么报错，要么走 fielddata（堆内构建、不淘汰、易 OOM）；
- 即便开了 fielddata，按"分词后的 term"排序也没有业务语义（"倒排索引"会被拆成两个词，按哪个排？）；
- 正确姿势是加 `.keyword` 子字段：索引时多存一份未分词的整串，排序聚合走它的 doc values，检索仍走 text。

### 10.4 其它高频反例

| 用法 | 问题 | 替代 |
| --- | --- | --- |
| 用 `wildcard`/`regexp` 做"模糊搜索" | 遍历词典，CPU 与延迟不可控 | ngram、`index_prefixes`、写入侧归一化 |
| 用 `script` 访问 `_source` 做计算 | 每次都要解析 JSON，且无法利用列存 | `docvalue_fields`、`script` 里用 `doc['f'].value` |
| 把 `_id` 当业务主键做范围查询 | `_id` 是 term 索引，范围/排序都要 fielddata | 另建业务字段（keyword/numeric） |
| 单索引无限增长 | 段与词典持续变大，reindex/恢复越来越慢 | 按时序 rollover + ILM，冷索引 force merge |
| 分片数按"未来三年数据量"一次给足 | 每分片都有固定开销，查询要广播到所有分片 | 从少量分片开始，按容量与并发增长 |

性能排查的完整方法（线程池、断路器、hot threads、慢日志）见 [性能与排障](performance-and-troubleshooting.md)；集群层面的分片/副本/选举见 [架构与集群](architecture-and-cluster.md)。

---

## 11. 高频追问集

**Q1：倒排索引为什么快？**
因为把"逐文档判断是否包含词"翻转成"term → 文档列表"：查询时先在词典定位 term（FST + block tree，O(log V)），再只遍历命中的 posting（O(df)）。快的前提是"查询时不需要读原文"——原文由 fetch phase 按需取。

**Q2：docID 是什么？能当主键用吗？**
段内局部编号，从 0 连续递增，merge 后全部重排，删除后出现空洞。它只是段内的物理定位，不能跨段、跨 refresh 引用。业务主键用 `_id` 或自己的字段。

**Q3：FST 为什么放在堆里，词典为什么不放？**
FST 只索引"每个 term block 的开头"，体积与块数成正比，可以常驻；词典正文是 term 数 × 平均长度，几十 GB 级索引放不进堆，只能按块读盘。块大小（默认 25~48 个 term）就是"堆占用 vs 块内扫描"的旋钮。

**Q4：为什么 prefix/wildcard/regexp 慢？**
它们要枚举词典（自动机在 FST 上遍历出所有匹配 term），再对每个 term 的 posting 求并集；代价与"匹配的 term 数"相关，而不是与"命中的文档数"相关。`max_expansions`（默认 50）会截断，结果是近似的。

**Q5：posting list 怎么压缩？**
docID 递增 → 存 delta；每 128 个 delta 一块，按块内最大位宽做 FOR 位打包，离群值用 PFOR 例外表；freq/positions 同理。skip 每 128 个文档一层、每 4096 个文档再一层，用于求交时跳跃。

**Q6：filter 为什么比 must 快？**
filter 不打分（`ScoreMode.COMPLETE_NO_SCORES`）、结果可表示成位图（Roaring/FixedBitSet）、可进 query cache 按段复用；WAND/BMW 剪枝属于 scoring 侧，filter 不走那条路径，而 must 要逐条算 BM25。

**Q7：doc values 和倒排的区别？**
方向相反：倒排 term → docID（检索），doc values docID → 值（排序/聚合/脚本）。排序聚合必须走 doc values，text 字段默认没有，所以要么用 keyword 子字段，要么开 fielddata（堆内、易 OOM）。

**Q8：`_source` 和 stored fields 什么关系？**
`_source` 就是一个 stored field，存整条 JSON；`store: true` 是额外再存单个字段。关掉 `_source` 会失去 update/reindex/highlight；想省盘优先 `index.codec: best_compression` 或 synthetic source，而不是关闭。

**Q9：为什么 refresh 之后才能搜到？refresh 和 flush 什么区别？**
refresh 把内存 buffer 写成新段并换 reader（可见），但不 fsync、不 commit；flush 才做 Lucene commit（fsync 段 + 写 `segments_N`）并截断 translog（持久）。可见 ≠ 持久，持久靠 translog 兜底。

**Q10：删除文档后磁盘为什么没降？**
删除只写 `.liv` 位图，段不可变；空间要等 merge 重写段才释放。`_forcemerge?only_expunge_deletes=true` 只重写删除率超过 10% 的段。

**Q11：update 的代价是什么？**
delete + index：旧文档变墓碑，新文档另写一份；频繁更新导致墓碑膨胀、merge 压力、写放大。所以"频繁改的字段"不适合放 ES 做"实时更新"。

**Q12：merge 策略怎么选段？force merge 该不该做？**
TieredMergePolicy 按大小分层，`segmentsPerTier=10`、`maxMergeAtOnce=10`、`floor=2MB`、单段上限 5GB、删除率 20% 触发。force merge 只对只读索引做：收益是段数降到 1、清墓碑；风险是 3 倍临时磁盘、任务不可取消、>5GB 段不再参与常规 merge。

**Q13：query cache 什么时候失效？**
段变化就失效（refresh 产生新段、merge 重写段），外加 LRU 淘汰；只有 filter context、且段文档数 ≥ 10000 且 ≥ shard 的 3% 才会被缓存。所以高频写入索引的 query cache 命中率天然低。

**Q14：request cache 缓存什么？为什么我的聚合没命中？**
只缓存 `size: 0` 的请求（`hits.total`、aggs、suggest），key 是请求体 hash，shard refresh 即失效。JSON 键顺序变了、带了 `now`、或 `size > 0` 都不会命中。

**Q15：`search_after` 和 `from/size` 的本质区别？**
`from/size` 每个分片要维护 `from+size` 的堆、协调节点归并 `from+size`；`search_after` 用上一页的排序值做"严格大于"过滤，跳过前缀不产生候选与 fetch，但仍要 fetch 返回的那一页，且必须配 PIT 保证排序稳定。

**Q16：为什么 ES 不能当主库？**
没有跨文档事务、近实时可见、更新是删+建、无约束/外键、深分页与聚合有内存上限。定位是"可搜索副本"，真相在关系库/对象存储，允许重建。

---

## 12. 参考资料

官方文档（Elasticsearch 9.x）：

- Query cache 设置（`indices.queries.cache.size` 默认 10%、按段、段文档数阈值）：<https://www.elastic.co/docs/reference/elasticsearch/configuration-reference/node-query-cache-settings>
- Shard request cache（只缓存 `size:0`、key 为请求体 hash、refresh 失效）：<https://www.elastic.co/docs/reference/elasticsearch/rest-apis/shard-request-cache>
- Shard request cache 设置（`indices.requests.cache.size` 默认 1%）：<https://www.elastic.co/docs/reference/elasticsearch/configuration-reference/shard-request-cache-settings>
- `_source` 字段与 `index.mapping.source.mode`（synthetic / columnar_stored / disabled 的取舍）：<https://www.elastic.co/docs/reference/elasticsearch/mapping-reference/mapping-source-field>
- Force merge API（`max_num_segments`、3 倍临时空间、>5GB 段、只读索引建议）：<https://www.elastic.co/docs/api/doc/elasticsearch/operation/operation-indices-forcemerge>

Lucene 10.1 源码与文档（apache/lucene，`releases/lucene/10.1.0`）：

- `Lucene90BlockTreeTermsReader`：`.tim/.tip/.tmd` 扩展名、`FST_OUTPUTS = ByteSequenceOutputs`、terms index 的 javadoc
- `Lucene90BlockTreeTermsWriter`：`DEFAULT_MIN_BLOCK_SIZE = 25`、`DEFAULT_MAX_BLOCK_SIZE = 48`
- `Lucene101PostingsFormat` / `Lucene101PostingsWriter` / `Lucene101PostingsReader`：`BLOCK_SIZE`、level 1 skip 每 32 块（4096 docs）
- `ForUtil`：`BLOCK_SIZE = 128`、按位宽打包与 SIMD-like 解码
- `TieredMergePolicy`：`maxMergeAtOnce=10`、`maxMergedSegmentBytes=5GB`、`floorSegmentBytes=2MB`、`segsPerTier=10`、`deletesPctAllowed=20`、`forceMergeDeletesPctAllowed=10`
- Lucene 10 迁移指南（Snowball/German2、Romanian 规范化、8bit 量化移除、memory codec 移除）：<https://lucene.apache.org/core/10_0_0/MIGRATE.html>

Elasticsearch 9.5 源码（`v9.5.0` 标签 / 9.5 分支）：

- `org.elasticsearch.search.query.QueryPhase#execute / #addCollectorsAndSearch`
- `org.elasticsearch.search.fetch.FetchPhase#execute`
- `org.elasticsearch.index.mapper.SourceFieldMapper`：`Mode { DISABLED, STORED, SYNTHETIC }`、mapping 级配置的废弃文案

延伸阅读：

- Mike McCandless, *Visualizing Lucene's term dictionary*（block tree 与 25~48 块大小的图解）：<https://blog.mikemccandless.com/2013/08/visualizing-lucenes-term-dictionary.html>
- Adrien Grand, *Frame of Reference and Roaring Bitmaps*（FOR 与位图在 Lucene 里的用法）：<https://www.elastic.co/blog/frame-of-reference-and-roaring-bitmaps>

> 口径说明：本文的 Lucene 内部细节以 10.1.0 源码为准，但 ES 各补丁版打包的 Lucene 小版本会滚动，具体类名/常量可能随小版本调整；`_source` 的许可与 GA 状态以官方 9.5 文档为准（synthetic 在 9.5 文档中标注"requires a subscription"）。未逐字核实的实现行为已在文中以"行为描述"呈现，未编造常量。

---

## 附：一页速记

1. **两种方向**：倒排 term → docID（检索）；doc values docID → 值（排序聚合）；stored fields / `_source` 存原文（fetch）。一个字段最多四份，所以索引比原文大。
2. **docID 是段内局部编号**：merge 后重排、删除后空洞；`_id` 才是稳定标识。
3. **词典两级**：`.tip` 的 FST 常驻堆（只索引块首），`.tim` 的 block tree 按需读（25~48 个 term 一块，共享前缀）；"不存在"常常零 IO。
4. **multi-term 查询贵在枚举词典**：`prefix/wildcard/regexp` 在 FST 上跑自动机，`max_expansions` 默认 50 会截断。
5. **posting 压缩**：docID delta + 每 128 个一块 FOR/PFOR 位打包；skip 每 128 一层、每 4096 再一层，带 impacts 供 WAND 剪枝。
6. **filter 用位图**：RoaringDocIdSet（稀疏）/ FixedBitSet（稠密），按 64 位字做集合运算。
7. **段不可变**：refresh 写新段换 reader（可见）；删除写 `.liv`；update = delete + index；merge 重写段并清墓碑。
8. **TieredMergePolicy**：10 段一层、一次最多 10 段、floor 2MB、单段上限 5GB、删除率 20% 触发。
9. **force merge 只对只读索引**：3 倍临时空间、任务不可取消、>5GB 段不再参与常规 merge。
10. **可见 ≠ 持久**：refresh 不 commit；flush = Lucene commit（fsync 段 + `segments_N`）+ translog 截断；`durability=request` 时 translog 每请求 fsync。
11. **查询两段**：query phase 每分片打分取 Top-(from+size)（`_score` 在本地算）→ fetch phase 按 docID 取 `_source` → 协调节点归并。
12. **省 fetch 的只有 `size:0`（聚合）**；`search_after` 省的是"候选集与归并"，不是返回页的 fetch。
13. **缓存优先级**：page cache ≫ query cache（10% 堆、仅 filter、按段、段≥10000 文档且≥3%）> request cache（1% 堆、`size:0`、refresh 失效）> fielddata（text 聚合，默认不淘汰，靠 40% 断路器兜底）。
14. **text 不排序聚合**：没有 doc values，fielddata 会 OOM；用 `.keyword` 子字段。
15. **升级看分析器**：Lucene 10 的 Snowball/Romanian 变化会让旧 term 与新查询对不上，**必须 reindex**——这也是不能随手 `_source: false` 的原因。

**一句话**：ES 的所有"快"都建立在"写入时多存几份、查询时只碰需要的那几份"上；所有"坑"都来自同一件事的另一面——段不可变，所以更新=删+建、删除不还盘、可见不等于持久、分析器一改就得重建。

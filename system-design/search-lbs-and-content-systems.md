# 搜索、LBS 与内容系统设计：倒排索引、地理索引与对象存储

> 一句话概括：搜索、LBS 与内容存储看似三套系统，本质都是「把事实数据投影成可高效检索的形态」——搜索把文本投影成倒排索引、LBS 把坐标投影成空间编码、内容系统把字节流投影成「对象 + 元数据」；决定成败的不是选了哪个引擎，而是**投影有多新、召回是什么形状、存储怎么分层**。

预计阅读时间：大约 100 分钟

所属主题：[系统设计常见面试题总结](summary.md)

版本基线（2026 年 11 月）：Elasticsearch **9.x**（8.x 有差异处单独标注；refresh、translog、深分页参数以 elastic.co 当前文档为准）、OpenSearch 3.x、Redis 8.x、MySQL 8.4 LTS（仅作事实源示意）、Google S2 geometry、Uber H3 4.x、AWS S3（2020-12-01 起 GET/PUT/LIST 强一致）。官方值均标注出处，其余数字明确标为「估算」。CDN 调度、分片算法、Snowflake 结构与 Kafka 机制分别交给 [DNS、CDN 与负载均衡](../network/dns-cdn-and-load-balancing.md)、[一致性哈希与分片](../distributed-systems/consistent-hashing-and-sharding.md)、[分布式 ID](../distributed-systems/distributed-id-generation.md)、[Kafka 总结](../kafka/summary.md)，本文只在接缝处给结论。

---

## 0. 阅读路线

| 读者 | 建议阅读 | 关注点 |
| --- | --- | --- |
| 初级（建立直觉） | 1、2.1、4.3、8.2、12.1、15.1 | 三种索引各解决什么、refresh 为什么是 1 秒、Haversine 怎么算、预签名 URL 是什么 |
| 中级（能落地） | 2~6 全部、9.1、13 | mapping 怎么设计、深分页怎么做、GeoHash 怎么用、上传链路怎么串 |
| 高级（扛故障） | 4.4、5.2~5.4、7、10、17 | 段合并与写放大、mapping 爆炸、零结果降级、位置写放大、失败路径 |
| 架构/选型 | 1.2、5.3、9.5、11、14.4、15.1 | 引擎选型、索引与事实源的一致性边界、成本分层、短链容量假设 |

目录：

1. 三个系统，一条主线
2. 倒排索引：搜索为什么不用 B+ 树
3. 相关性：TF-IDF 到 BM25 与排序漏斗
4. ES/OpenSearch 架构与写入链路
5. 查询类型与坑
6. 自动补全
7. 搜索的工程边界
8. LBS 基础：坐标、距离与「附近」
9. 地理索引：GeoHash、S2、H3 与 Redis GEO
10. 位置更新与在线状态
11. 三个 LBS 案例
12. 对象存储语义
13. 上传链路
14. 元数据建模与成本分层
15. 短链服务
16. 内容审核与合规
17. 失败路径
18. 高频追问集
19. 参考资料

附：一页速记

---

## 1. 三个系统，一条主线

### 1.1 共同骨架：事实 → 投影 → 查询

**结论**：三者都是**派生数据系统**。事实存在主存储里，另建一份为特定查询形态优化的投影；投影坏了可以重建，主存储不能。

| 系统 | 事实源 | 投影形态 | 查询形态 | 投影坏了怎么办 |
| --- | --- | --- | --- | --- |
| 搜索 | MySQL/文档库 | 倒排索引（term → doc 列表） | 多词、模糊、按相关性排序 | 全量重建索引 |
| LBS | 位置上报流 | 空间编码（geohash/S2/H3/网格） | 范围 + 距离排序 | 位置本身易失，重建即「等人再上报」 |
| 内容存储 | 原始字节流 | 对象（key → bytes）+ 元数据表 | 按 key 读、按目录/权限查 | 对象不可重建，元数据可重建 |

这条骨架直接推出三个结论：**投影永远落后于事实**（搜索近实时、位置秒级），所以「刚发的搜不到」是架构属性，要靠「发布后回查主库/跳详情页」补偿；**投影必须可重建**，写入链路要能从头重放；**投影必须可降级**，索引不可用时退回「按 ID 查 + 简单筛选」。

### 1.2 三种投影的对照

| 维度 | 倒排索引 | 地理索引 | 对象存储 |
| --- | --- | --- | --- |
| 索引键 | 词项（term） | 空间编码（cell） | object key |
| 强项 | 词项交并、短语、前缀 | 范围、包含、最近邻 | 精确 GET |
| 弱项 | 精确相等（要 keyword）、事务 | 任意多边形精确判定、跨 cell 排序 | 列表、搜索、事务 |
| 一致性 | 近实时（秒级） | 最终一致（秒级） | 单对象强一致（S3 2020 起） |
| 常见组件 | Lucene/ES/OpenSearch | Redis GEO、ES geo、S2/H3 库 | S3/OSS/COS |
| 成本主项 | 堆内存 + 磁盘 + 副本 | 内存（Redis）或索引（ES） | 存储量 + 请求数 + 流量 |

**选型第一问不是「用 ES 还是 MySQL」，而是「这是不是投影」**：权威数据先写主存储，查询加速才谈索引。把搜索结果当权威数据用（用 ES 里的库存做扣减），是这类系统最常见的事故来源。

### 1.3 本文边界

分布式 ID 的算法见 [分布式 ID 生成](../distributed-systems/distributed-id-generation.md)，短链只说「用号段/Snowflake 取号」；分片算法与扩容见 [一致性哈希与分片](../distributed-systems/consistent-hashing-and-sharding.md)，本文只讲「按 geohash 前缀/城市分片」的业务取舍；CDN 调度与缓存键见 [DNS、CDN 与负载均衡](../network/dns-cdn-and-load-balancing.md)，本文只讲「对象存储怎么和 CDN 配合」。

---

## 2. 倒排索引：搜索为什么不用 B+ 树

### 2.1 正排与倒排：一份数据，两个方向

**结论**：正排是 `docId → 内容`，倒排是 `term → [docId...]`。搜索输入是「词」、输出是「文档集合」，所以必须按词建索引；B+ 树组织的是「完整键的有序」，适合「给定键找一行」，不适合「给定词的一部分找一批行」。

```text
正排：doc1 = "无线蓝牙耳机 降噪"；doc2 = "有线耳机 高音质"
倒排：无线 -> [doc1]  蓝牙 -> [doc1]  耳机 -> [doc1, doc2]
      降噪 -> [doc1]  有线 -> [doc2]  高音质 -> [doc2]
```

**边界**：倒排不存原始文档（`_source` 是额外存的），也不保证事务；它只回答「哪些文档包含这些词、在哪里、几次」。排序、过滤、聚合都在候选集上再做。

### 2.2 三段结构：term dictionary、term index、posting list

| 层 | 内容 | 存放 | 作用 |
| --- | --- | --- | --- |
| term index | 词项前缀 → 词典块偏移 | 堆内（FST） | 判断「词大概在哪一块」，常驻内存、远小于词典 |
| term dictionary | 排序后的词项 + posting 指针 | 磁盘（可 mmap） | 二分/前缀定位到具体词项 |
| posting list | docId 列表 + 词频 + 位置 | 磁盘 | 求交、求并、算分、短语匹配 |

**term index 为什么用 FST**：FST（有限状态转换器）把有序词表压成一张共享前后缀的有向图，查询沿字符逐位转移；内存占用比整份词典小一个量级，代价是构建慢、只读。自动补全的 completion suggester 是同一思路（6.1）。

### 2.3 posting list 的编码：delta、跳表与位图

| 编码 | 做法 | 适用 | 代价 |
| --- | --- | --- | --- |
| delta + varint | 存 `docId[i]-docId[i-1]`，每字节 7 位有效位 | 通用、稀疏倒排 | 需顺序解码 |
| 跳表（skip list） | 每隔 N 个 doc 建跳跃指针 | 多词 AND 求交 | 额外指针（Lucene 的 skip data） |
| Roaring bitmap | 按高 16 位分桶，桶内数组/位图自适应 | 稠密倒排（几乎全命中的过滤） | 构建成本 |
| frame of reference | 每 128 个 docId 一组，按组内最大值定位宽 | Lucene 默认 posting 编码 | 组内必须单调 |

**机制**：两个词求交时短 posting 驱动、长 posting 靠跳表跳过不可能命中的区间，代价近似 `O(min(|A|,|B|) · log(|long|/block))`，而不是逐条比对——这就是「高频词 + 低频词」比「两个高频词」快得多的原因。

**边界**：posting 只回答「包含」，不回答「相关」。`freq`（BM25 的 tf）、`positions`（短语/邻近）、`norms`（长度归一化）是额外编码的；`index_options: docs` 能省空间，但短语查询与高亮失效。`norms` 单独存是因为字段长度是文档级的，逐词项重复太浪费。

### 2.4 为什么搜索不用 B+ 树

| 需求 | B+ 树 | 倒排索引 |
| --- | --- | --- |
| 完整主键点查 | 强项，O(log n) | 不适合 |
| 按词查全部文档 | 只能把整段文本当键，无法拆词 | 直接取 posting list |
| 多词 AND/OR | 多次回表再求交 | posting 求交 |
| 前缀/拼写容错 | `LIKE 'x%'`，左模糊全扫 | FST 自动机、模糊自动机 |
| 相关性排序 | 无 tf/idf 概念 | 打分模型内建 |
| 数值/时间范围 | 强项 | 用 BKD 树而非倒排 |

**边界**：ES 内部并不排斥树——数值/日期/geo_point 用的是 **BKD 树**（B+ 树思想向 k 维推广）。准确说法是「全文用倒排，数值与空间用多维树」。另一个常见误解是「给文本建 B+ 树再 `LIKE '%耳机%'` 也能搜」——只在数据极小、无排序/高亮/聚合需求时成立。

### 2.5 分词：把文本切成可索引的 term

**结论**：分词器决定「什么算同一个词」，比索引结构更易错——**改了分词器必须重建索引**，否则同一字段同时存在两种切分。

| 环节 | 英文 | 中文 | 要点 |
| --- | --- | --- | --- |
| 切分 | 空格/标点 | 词典 + 统计模型（IK/jieba/Ansj） | 中文要选细粒度 vs 智能；电商/医疗配领域词典 |
| 归一化 | 小写、去变音 | 全半角、繁简 | `lowercase`、`icu_normalizer` |
| 过滤 | 停用词、词干 | 停用词 | 现代实践多保留停用词，靠 IDF 自然降权 |
| 扩展 | 同义词 | 同义词 | 索引期扩展（生效需重建）vs 查询期扩展（灵活但有噪声） |

```json
"analyzer": {
  "zh_index":  { "tokenizer": "ik_max_word", "filter": ["lowercase", "synonym_filter"] },
  "zh_search": { "tokenizer": "ik_smart",    "filter": ["lowercase", "synonym_filter"] }
}
```

索引期 `ik_max_word`（多切、提召回）、查询期 `ik_smart`（少切、提精度）是中文搜索最常见的配置手法。

**边界**：同义词是双刃剑——「苹果→apple」会让「苹果手机」召回 apple watch，同义词表越大噪声越多，要靠精排兜；停用词删了会让短语位置错位；`keyword` 字段不能分词，否则 `term` 永远查不到。

---

## 3. 相关性：TF-IDF 到 BM25 与排序漏斗

### 3.1 TF-IDF 的直觉

```text
tf(t,d) = 词 t 在 d 中出现次数
idf(t)  = log(N / df(t))        # N 总文档数，df 含 t 的文档数
score   = tf × idf
```

**两句话**：词在本文出现越多越相关（TF），但在全库越稀有越有区分度（IDF）。**问题**：TF 无上限（出现 100 次就是 10 次的 10 倍相关），长文档天然占优。BM25 就是给这两点各加「饱和」与「归一化」。

### 3.2 BM25：两个旋钮把 TF 压住

**结论**：BM25 是 ES/Lucene 的**默认相似度**，默认 `k1=1.2`、`b=0.75`（elastic.co similarity 文档逐字核实）。`k1` 控制 TF 饱和速度，`b` 控制长度归一化强度（0 = 完全不看长度）。

```text
                  tf · (k1 + 1)                          N - df + 0.5
score(D,Q) = Σ  ──────────────────────────── · ln(1 + ───────────────)
             t∈Q  tf + k1·(1 - b + b·|D|/avgdl)             df + 0.5
```

| 参数 | 默认 | 调大 | 调小 |
| --- | --- | --- | --- |
| `k1` | 1.2 | TF 影响更久，更词频驱动 | 更快饱和，接近「出现即满分」 |
| `b` | 0.75 | 长文档惩罚更重 | 0 = 不看长度（短字段常用 0~0.3） |

**边界**：**分数不可跨查询比较**——同一个 `_score=12` 在不同 query/索引里含义不同，分片间 IDF 也各自统计（除非 `dfs_query_then_fetch`）。只用 `_score` 排序，不要拿它做阈值。BM25 也不懂语义（「手机壳」vs「保护套」），只能靠同义词或向量补。

### 3.3 字段权重、boost 与函数评分

```json
"query": {
  "function_score": {
    "query": { "multi_match": { "query": "蓝牙耳机",
               "fields": ["title^3", "brand^2", "description"], "type": "best_fields", "tie_breaker": 0.3 } },
    "functions": [
      { "filter": { "term": { "is_stock": true } }, "weight": 1.5 },
      { "gauss": { "created_at": { "origin": "now", "scale": "30d", "decay": 0.5 } } },
      { "field_value_factor": { "field": "sales_7d", "factor": 0.1, "modifier": "log1p" } }
    ],
    "score_mode": "sum", "boost_mode": "multiply"
  }
}
```

| 手段 | 解决什么 | 代价 |
| --- | --- | --- |
| 字段 boost（`title^3`） | 结构性重要性 | 人工调权，换语料要重调 |
| `function_score` | 库存、时效、销量、距离等业务因子 | 表达式复杂、难解释 |
| `script_score` | 任意公式 | 逐文档执行脚本，CPU 高 |
| 学习排序（LTR） | 用点击日志训练排序 | 样本、特征平台、A/B |

**边界**：boost 会被编码进 `norms`，与长度归一化混在一起；多个 `should` 的 boost 叠加可能压过 BM25 本身的区分度。顺序应是「先保召回、再调 boost、最后上 LTR」。

### 3.4 排序漏斗：召回 → 粗排 → 精排 → 重排

```mermaid
flowchart LR
    A["查询理解<br/>分词/纠错/同义/意图"] --> B["召回<br/>倒排 + 向量 + 规则<br/>千~万级"]
    B --> C["粗排<br/>轻量特征/BM25<br/>百~千级"]
    C --> D["精排<br/>CTR/CVR 模型<br/>几十~百级"]
    D --> E["重排<br/>打散/多样性/业务规则"]
    E --> F["展示 + 埋点"] -.->|"点击/成交回流"| G["样本与特征"] -.-> D
```

| 层 | 候选量级（估算） | 延迟预算（估算） | 手段 |
| --- | --- | --- | --- |
| 召回 | 10^3~10^4 | 10~30 ms | 倒排、向量 ANN、热门兜底 |
| 粗排 | 10^2~10^3 | 10~20 ms | 轻量模型、规则加权 |
| 精排 | 10^1~10^2 | 20~50 ms | GBDT/DNN，几十~几百维特征 |
| 重排 | 10~50 | <10 ms | 类目打散、去重、多样性、强插 |

**边界**：每层都会漏掉正确答案——召回没召回的，后面再准也没用，所以评估要分层（召回率看召回层，NDCG 看排序层）。中小系统往往只需「召回 + BM25 + 规则重排」两层，别为架构图硬上四层。ES 做精排不划算（`script_score` 无法向量化），主流是 ES 只召回、外部排序服务精排。

---

## 4. ES/OpenSearch 架构与写入链路

### 4.1 节点角色

**结论**：角色是「职责拆分」而非层级；小集群一个节点全包，大集群按角色隔离故障域。官方 node 文档列出的角色（未设 `node.roles` 时全部生效）：

| 角色 | 职责 | 生产建议 |
| --- | --- | --- |
| `master` | 集群状态（索引、分片分配、成员） | 至少 3 个专用 master-eligible |
| `data`（及 `data_content/hot/warm/cold/frozen`） | 存分片、执行检索与写入 | 按热温冷分层，hot 用 SSD |
| `ingest` | 写入前预处理（pipeline） | 与 data 分离，避免 CPU 干扰检索 |
| `ml` / `transform` | 机器学习、数据转换 | 独立节点 |
| `remote_cluster_client` | 跨集群搜索/复制 | 需要 CCS 时开启 |
| `voting_only` | 只投票、不参选 master | 双可用区凑奇数投票节点 |
| 协调节点 | 只转发、合并结果，不存数据 | `node.roles: []`；聚合重的集群可加 |

**机制**：请求可以打到任意节点，该节点成为本次请求的**协调节点**——拆分到各分片、收集、全局排序/聚合后返回。所以「协调节点」不是必须显式配置的角色，而是「任何接收请求的节点」的临时身份。

### 4.2 分片、副本与路由

**结论**：索引切成 `number_of_shards` 个主分片（ES 7.0 起默认 1），每个主分片有 `number_of_replicas` 个副本（默认 1）；文档落片由 `shard = hash(routing) % number_of_primary_shards` 决定，`routing` 默认 `_id`。

| 概念 | 含义 | 工程影响 |
| --- | --- | --- |
| 主分片数 | 创建时固定，**不可改** | 估小只能 reindex；估大浪费资源 |
| 副本数 | 可动态调整 | 提读吞吐与可用性，代价是写放大 |
| routing | 决定落片 | 自定义 routing 可让同用户文档同片，代价是倾斜 |
| 分片大小 | 官方经验值单分片几十 GB 量级 | 太大恢复/合并慢，太小元数据开销大 |

**边界**：分片数不可改（`_shrink`/`_split` 是重写索引）；标准做法是「按时间建索引 + 别名」，让扩容变成「加新索引」。

### 4.3 near-real-time：refresh、translog、flush

**结论**：ES 把「可搜索」与「已持久」拆给三个机制（这套语义自 7.x 起稳定，8.x 与本文基线 9.x 一致；具体默认值仍以对应版本文档为准）：

| 机制 | 触发 | 做了什么 | 保证 |
| --- | --- | --- | --- |
| refresh | 默认每 1 秒（且仅对最近 30 秒有查询的索引） | 内存 buffer 写成新 segment 并打开 | 近实时可见（1 秒内） |
| translog | 每次 index/delete/bulk | 追加事务日志；默认 `durability=request` 时请求级 fsync | 已确认的写不丢 |
| flush | translog 达阈值或手动 | Lucene commit，落新 commit point，滚动 translog 代 | 可截断日志、加速恢复 |

官方原文（near-real-time 页）：「By default, Elasticsearch periodically refreshes indices every second, but only on indices that have received one search request or more in the last 30 seconds.」官方原文（translog 页）：「By default, `index.translog.durability` is set to `request` meaning that Elasticsearch will only report success of an index, delete, update, or bulk request to the client after the translog has been successfully `fsync`ed and committed on the primary and on every allocated replica.」

```mermaid
sequenceDiagram
    participant C as 客户端
    participant N as 协调节点
    participant P as 主分片
    participant R as 副本分片
    C->>N: bulk(index doc)
    N->>P: 转发写请求
    P->>P: 写 Lucene buffer + 追加 translog + fsync
    P->>R: 复制写请求
    R->>R: 写 buffer + translog + fsync
    R-->>P: ACK
    P-->>N: ACK
    N-->>C: 成功（已持久，但还搜不到）
    Note over P: 最多 1s 后 refresh：buffer → segment → 可搜索
    Note over P: translog 到阈值后 flush：Lucene commit + 滚动 translog
```

三个推论：**「成功」不等于「能搜到」**，可见性要等 refresh（要立刻可见用 `?refresh=wait_for`，写延迟被拉到秒级）；**refresh 不是 flush**，它只写文件系统缓存并打开 segment，没有 commit，崩溃靠 translog 重放，所以「关 refresh 提性能」安全、只是搜不到；**`durability=async` 会丢数据**，它按 `index.translog.sync_interval`（默认 5s）批量 fsync，崩溃丢最后一段已确认写，不要为吞吐改它。

**边界**：每次 refresh 产生新 segment，越多查询越慢（要逐个打开合并），所以需要 4.4 的段合并；refresh 调到 30s 能把写吞吐拉高，但「刚发的搜不到」窗口也变成 30s；`index.translog.flush_threshold_size` 默认 10GB，translog 占盘不超过磁盘 1%。

**实践/追问**：面试被问「ES 写一条数据的过程」，答「路由 → buffer + translog → 副本 ACK → 1s 后 refresh 可见 → 阈值后 flush」；能补一句「默认 `durability=request`，成功响应时 translog 已 fsync 到主分片与每个副本」，就超过了大多数只背「先写内存再刷盘」的答案。

### 4.4 段合并与写放大

**结论**：segment 一旦写出**不可修改**；删除只是打 `.del` 标记，更新是「标旧删 + 写新文档」。merge 把多个小 segment 合成大 segment，物理清除已删文档，代价是持续磁盘 IO。

| 现象 | 原因 | 观测 | 应对 |
| --- | --- | --- | --- |
| 写吞吐周期性抖动 | merge 抢 IO/CPU | `_nodes/stats` merge 指标、iostat | 限流、错峰 bulk |
| 磁盘先涨后降 | 合并期新旧 segment 并存 | 磁盘曲线锯齿 | 预留 1.5~2 倍空间 |
| 大量更新后查询变慢 | 删除标记多、有效密度低 | `_segments` 看 deleted 比例 | 只读索引 `_forcemerge` |
| scroll 期间磁盘暴涨 | 打开的搜索上下文阻止旧 segment 删除 | 官方 scroll 文档明确警告 | 控制数量与生命周期 |

**边界**：`_forcemerge` 是重操作，只应对只读索引（如按天归档日志）；对持续写入的索引做会与后台 merge 打架。

### 4.5 写入链路：DB → CDC → MQ → bulk

**结论**：索引写入不能放在业务事务里（拖慢主链路、且无法保证一致），标准形态是「binlog/CDC → MQ 缓冲 → 消费者批量 bulk」。

```mermaid
flowchart LR
    A["业务写 MySQL"] --> B["binlog"] --> C["CDC（Canal/Debezium）"]
    C --> D["MQ（Kafka，按主键分区）"] --> E["索引消费者"]
    E --> F["组装文档（回查/宽表）"] --> G["bulk 批量写 ES"]
    G -->|"失败/限流"| H["重试队列 + 死信"] --> E
    G --> I["位点提交"]
```

| 环节 | 关键设计 | 坑 |
| --- | --- | --- |
| CDC | 订阅 binlog，保留前后镜像 | 只有增量没有历史，首次要全量初始化 |
| MQ 分区 | **按文档主键分区** | 按表/随机分区会让同文档更新乱序，旧值覆盖新值 |
| 消费 | 至少一次 + 按 `_id` 覆盖（天然幂等） | 用自增 `_id` 会重复插入 |
| 回查 | 事件带主键，消费时回查整行 | 放大 DB 压力，可用宽表缓解 |
| bulk | 每批几千条、几十 MB（估算） | 单条失败不影响整批，要逐条解析 `items` |
| 顺序 | 同文档变更保序 | 跨分区无序，用版本号/时间戳「后写胜」 |

**边界**：CDC 有秒级延迟；**首次全量 + 增量衔接**最易错——全量快照必须记录 binlog 位点，否则漏掉快照期间的变更。

### 4.6 mapping 设计：显式化、text vs keyword、doc_values、nested

**结论**：生产索引必须**显式 mapping + 关闭动态映射**，否则一个上游字段变更就能让 mapping 爆炸（5.4）。

| 决策点 | 做法 | 说明 |
| --- | --- | --- |
| text vs keyword | 分词字段用 `text`，精确匹配/聚合/排序用 `keyword` | 同字段两用加 `fields.raw` |
| doc_values | 聚合排序靠它（磁盘列存） | `text` 默认关闭；对 text 聚合会触发 `fielddata` 进堆，高基数直接 OOM |
| nested vs 宽表 | 需要「同一对象内字段关联」用 `nested`，否则拍平/宽表 | object 数组会被扁平化，`color=红 AND size=L` 会错误命中 |
| 动态映射 | `"dynamic": "strict"` | 一个 `"price":"待定"` 就能把 price 变成 text，毁掉所有范围查询 |

```json
"name": { "type": "text", "analyzer": "zh_index",
          "fields": { "raw": { "type": "keyword", "ignore_above": 256 } } },
"skus": { "type": "nested",
          "properties": { "color": { "type": "keyword" },
                          "size":  { "type": "keyword" },
                          "price": { "type": "double" } } }
```

```json
"query": { "nested": { "path": "skus", "query": { "bool": { "filter": [
  { "term": { "skus.color": "红" } }, { "term": { "skus.size": "L" } } ] } }, "inner_hits": {} } }
```

**边界**：`nested` 的文档数会膨胀（N 个 SKU = N 个隐藏文档），聚合要 `nested` + `reverse_nested`，写放大明显；多数商品搜索会把可检索 SKU 属性拍平成宽表字段，只在必须精确关联时用 nested。

---

## 5. 查询类型与坑

### 5.1 term、match、range、bool

**结论**：`term` 精确匹配索引里的 term，`match` 先分词再匹配——混用是最常见的「查不到数据」原因。

| 查询 | 查询串是否分词 | 作用对象 | 典型误用 |
| --- | --- | --- | --- |
| `term` / `terms` | 否 | `keyword`/数值/布尔 | 对 `text` 用 `term` 查「蓝牙耳机」→ 永不命中 |
| `match` / `match_phrase` | 是 | `text` | `match_phrase` 依赖 positions |
| `range` | — | 数值/日期/keyword | 日期格式不一致导致解析失败 |
| `bool` | — | 组合 | `must` 参与算分、`filter` 不算分但可缓存 |

```json
"query": { "bool": {
  "must":   [ { "match": { "title": "蓝牙耳机" } } ],
  "filter": [ { "term": { "status": "on_sale" } },
              { "range": { "price": { "gte": 100, "lt": 500 } } } ],
  "must_not": [ { "term": { "is_deleted": true } } ],
  "should": [ { "term": { "brand": "sony" } } ] } }
```

**为什么筛选放 `filter`**：不参与打分，结果可进 filter cache（`term`/`range` 尤其），且价格区间不会污染相关性。经验法则：**影响排序的放 `must/should`，只做筛选的放 `filter`**。**边界**：`bool` 子句有上限（`indices.query.bool.max_clause_count`，默认 1024），几千个 ID 塞进 `terms` 会报错，要用 `ids` 或分批。

### 5.2 聚合：doc_values、fielddata 与高基数

**结论**：聚合走 `doc_values`（磁盘列存），不是倒排；对 `text` 聚合会退化成 `fielddata`（堆内存），高基数直接打爆节点。

| 聚合 | 机制 | 代价 |
| --- | --- | --- |
| `terms` | 按值分桶，堆内维护桶 | 高基数爆炸，受 `search.max_buckets`（默认 65536）限制 |
| `date_histogram` | 按时间区间分桶 | 区间过细同样爆炸 |
| `cardinality` | HyperLogLog++ 近似去重 | 近似值，精度与内存权衡 |
| `composite` | 分页式多字段聚合 | 替代深分页式 terms，适合导出全量桶 |

**边界**：高基数 `terms` 是陷阱——对千万级 `user_id` 聚合，即使 `size:10` 也要在协调节点合并所有分片的桶；正确做法是 `composite` 分页或写入时预聚合。`fielddata is disabled on text fields` 不是 bug 是保护，真要做用 `keyword` 子字段。

### 5.3 深分页：`from+size`、`search_after`、scroll/PIT

**结论**：`from+size` 上限是 `index.max_result_window`，**默认 10000**；超过换 `search_after`（配 PIT），scroll 只适合离线导出。

| 方案 | 机制 | 上限 | 适用 | 代价 |
| --- | --- | --- | --- | --- |
| `from+size` | 每片取 `from+size` 条再归并截取 | 10000 | 前几页、跳页 | 深页时每片都要加载到堆 |
| `search_after` | 用上页最后一条的 sort 值做游标 | 无硬上限 | 无限下拉、导出 | 只能顺序翻 |
| `scroll` | 搜索上下文快照，逐批拉取 | 无硬上限 | 离线重建/全量导出 | 占堆与句柄，官方已不推荐 |
| PIT + `search_after` | 时间点快照 + 游标 | 无硬上限 | 在线深分页推荐方案 | 要管理 PIT 生命周期 |

官方原文（paginate 页）：「By default, you cannot use `from` and `size` to page through more than 10,000 hits. This limit is a safeguard set by the `index.max_result_window` index setting.」以及「We no longer recommend using the scroll API for deep pagination.」

```json
{ "size": 20, "pit": { "id": "gc4...A==", "keep_alive": "1m" },
  "sort": [ { "price": "asc" }, { "_shard_doc": "asc" } ],
  "search_after": [ 199.0, 12345 ], "track_total_hits": false }
```

**边界**：`search_after` 的 sort 必须**全局唯一且稳定**，同秒数据多时要补 `_id`/`_shard_doc`（官方：「If you don't include a tiebreaker field, your paged results could miss or duplicate hits.」）；`track_total_hits` 默认只精确到 10000；产品真要「跳第 500 页」，应改成「筛选 + 游标」。

### 5.4 mapping 爆炸

**结论**：动态映射 + 用户可控字段名（自定义属性、标签 JSON）= mapping 爆炸。官方默认 `index.mapping.total_fields.limit=1000`、`index.mapping.depth.limit=20`，超过直接写入报错。

| 触发场景 | 表现 | 处理 |
| --- | --- | --- |
| 上游把 JSON 当字段名 | 字段数随数据增长 | `flattened` 或 KV 数组 |
| 多租户共用索引、各自自定义字段 | 字段数 = 租户数 × 字段数 | 一租户一索引 |
| 日志字段名带动态 ID | 每天新增字段 | 索引模板 + `dynamic: strict` |
| 深层嵌套 | 超 depth 20 | 拍平或改 nested |

**`flattened` 的取舍**：整个对象当一个字段，所有叶子值进同一倒排，能查「任意 key=value」但不能对子字段做精确类型/排序/聚合。它是「字段名不可控」的止损方案，不是默认选择。

---

## 6. 自动补全

### 6.1 三条路线

| 方案 | 数据结构 | 延迟 | 能力 | 代价 |
| --- | --- | --- | --- | --- |
| `completion` suggester | FST（Lucene `FSTCompletion`），**全量常驻堆** | 最低 | 前缀、fuzzy、regex、权重、context | 堆内存大；只适合短词条 |
| `edge_ngram` | 倒排（索引期拆前缀） | 低 | 前缀 + BM25 | 索引膨胀数倍 |
| `prefix`/`wildcard` | 倒排词典 | 高（左模糊尤甚） | 任意前缀 | 大数据量不可用 |

官方描述（search-suggesters 页）：「The `completion` suggester is optimized for speed. The suggester uses data structures that enable fast lookups, but are costly to build and are stored in-memory.」以及「The completion index is entirely heap resident」。

**FST 一句话**：把有序词条压成共享前后缀的状态机，查「蓝」就是从根走一条边，命中后沿状态收集后续词条；空间远小于哈希表，查询 O(词长)。

```json
POST /suggest_idx/_search
{ "suggest": { "s": { "prefix": "蓝牙耳",
    "completion": { "field": "suggest", "size": 10, "skip_duplicates": true,
                    "contexts": { "city": ["上海"] }, "fuzzy": { "fuzziness": "AUTO" } } } } }
```

**边界**：completion 的词典是「建议词条」不是文档，要单独维护一张 suggestion 索引（离线任务生成：热搜 + 标题 + 品牌）；官方建议「index completions into a single shard index」；堆占用要监控 `_stats` 的 `size_in_bytes`。

### 6.2 纠错、热搜与个性化

| 能力 | 做法 | 边界 |
| --- | --- | --- |
| 拼写纠错 | `term`/`phrase` suggester（编辑距离） | 中文效果差（无空格、同音字多），常用拼音/形近字模型 |
| 拼音补全 | 同时索引全拼/首字母字段 | 多音字要词典，索引膨胀 |
| 热搜 | 离线统计 query→次数，写 suggestion 并带权重 | 要反作弊（刷词） |
| 个性化 | context boost、召回前置 | 冷启动、隐私、可解释性 |

**实践**：补全排序权重 = 热度 × 质量 × 个人偏好；热度必须**时间衰减**（7/30 天滑动窗口），否则去年的爆款永远第一。

### 6.3 延迟预算与防抖

**结论**：输入即搜索端到端预算通常 100ms 量级（估算），网络就占一半，**客户端防抖 + 请求取消 + 缓存**比优化引擎更重要。

| 手段 | 参数（经验值） |
| --- | --- |
| 防抖 debounce | 150~300 ms |
| 最小输入长度 | 2 个字符 |
| 请求取消 | 新请求发出时 `AbortController` 中止旧请求 |
| 本地/服务端缓存 | 会话级 LRU；热门前缀 Redis TTL 秒~分钟 |
| 降级 | 超时 50~80 ms 返回热搜兜底 |

**边界**：防抖太长「打字顿感」，太短打爆后端；弱网下应「防抖 + 本地历史/热搜」，把「必须等网络」的路径缩到最短。

---

## 7. 搜索的工程边界

### 7.1 一致性、删除与重建

**结论**：索引与主库只能**最终一致**，工程上做的是「控制不一致窗口 + 让用户不撞上窗口」。

| 问题 | 机制 | 应对 |
| --- | --- | --- |
| 写入延迟 | refresh 默认 1s | 发布后跳详情页；关键场景 `refresh=wait_for` |
| 删除延迟 | 删除是打标记，merge 才物理清除 | 查询侧加 `status != deleted`，别只依赖删除 |
| 更新乱序 | 多分区并发消费 | 按主键分区 + 版本比较，旧版本丢弃 |
| 漏消息 | MQ 丢消息/消费失败 | 位点提交在写成功之后；定期全量对账 |
| 全量重建 | mapping/分词器变更 | 新索引 + 别名原子切换 |

```bash
POST /_aliases
{ "actions": [ { "remove": { "index": "products_v1", "alias": "products" } },
               { "add":    { "index": "products_v2", "alias": "products" } } ] }
```

**边界**：别名切换是原子的，但**切换瞬间 v2 必须已追平**；回滚是反向再切，所以 v1 要保留到确认无问题。

### 7.2 零结果与降级

**结论**：零结果不是「没数据」，而是「查询与索引的匹配失败」，要分层兜底。

| 层级 | 手段 | 例子 |
| --- | --- | --- |
| 查询改写 | 去停用词、纠错、同义扩展 | 「蓝牙耳几」→「蓝牙耳机」 |
| 放宽条件 | 逐级去 must、放宽 range、扩类目 | 价格区间无结果 → 忽略价格 |
| 语义召回 | 向量/意图识别 | 「能听歌的耳塞」→ 耳机 |
| 热门兜底 | 类目热销/热搜 | 「为您推荐」 |
| 明确空态 | 告知并引导改词 | 不返回空白页 |

**边界**：降级要可观测（记录原始 query、命中层级、是否兜底），否则分不清是数据问题还是召回问题；兜底推荐不能计入搜索质量评估。

### 7.3 质量评估：NDCG 与人工评估

```text
DCG@p  = Σ_{i=1..p} (2^{rel_i} - 1) / log2(i + 1)
NDCG@p = DCG@p / IDCG@p        ∈ [0, 1]     # IDCG = 理想排序的 DCG
```

出处：Järvelin & Kekäläinen, *Cumulated gain-based evaluation of IR techniques*, ACM TOIS 2002。`rel_i` 是人工标注等级（0 不相关 ~ 3 完全满足）。

| 指标 | 衡量 | 采集 | 局限 |
| --- | --- | --- | --- |
| NDCG@10 | 前 10 条排序质量 | 人工标注 + 离线回放 | 标注贵、滞后 |
| Recall@K | 召回层是否漏 | 标注集/全量池 | 依赖「相关」定义 |
| 零结果率 | 体验底线 | 线上日志 | 可被兜底「作弊」降低 |
| CTR/转化 | 真实效果 | 埋点 + A/B | 位置偏差，需无偏估计 |

**边界**：NDCG 只对有标注的 query 集有效，且不同评估集的 NDCG 不可直接比较；上线决策要看「固定评估集 + A/B」两条腿。

### 7.4 成本与向量检索

| 成本项 | 驱动因素 | 优化 |
| --- | --- | --- |
| 存储 | 文档 + 倒排 + doc_values，×(1+副本数) | 冷热分层、`_source` 裁剪 |
| 内存 | segment 元数据、聚合桶、FST、fielddata | 控分片数、避免高基数聚合、completion 独立索引 |
| CPU | 查询并发、脚本、merge | filter 缓存、少用 script、错峰 merge |
| 副本 | 可用性与读吞吐 | 读多写少加副本，写多则副本是写放大 |

**向量检索一句带过**：文本/图片编码成向量后用 ANN（近似最近邻）做召回，解决「语义相似但字面不重合」；工程形态通常是「倒排 + 向量并行召回 → 融合排序」。索引选型、切块、调参与评估细节属于 [AI 应用架构](ai-application-architecture.md)，本文不展开。

---

## 8. LBS 基础：坐标、距离与「附近」

### 8.1 坐标系：先统一基准，再谈算法

| 坐标系 | 用途 | 说明 |
| --- | --- | --- |
| WGS84 | GPS 原始坐标、国际标准 | 设备 GPS、S2/H3 的输入 |
| GCJ-02 | 国测局「火星坐标」，高德/腾讯 | 在 WGS84 上做非线性偏移 |
| BD-09 | 百度 | 在 GCJ-02 上再偏移一次 |

**边界**：服务端统一存 WGS84，展示层按地图厂商转换；「同一地点高德和百度差几百米」通常不是 bug，而是没做坐标转换。

### 8.2 Haversine：球面距离的标准算法

**结论**：Haversine 把地球当正球体算大圆距离；误差来自「地球不是正球」，Redis GEO 文档明确「in the worst case, the error may be up to 0.5%」。

```java
static final double R = 6371.0088;   // IUGG 平均半径，km

static double haversine(double lat1, double lon1, double lat2, double lon2) {
    double dLat = Math.toRadians(lat2 - lat1);
    double dLon = Math.toRadians(lon2 - lon1);
    double a = Math.sin(dLat / 2) * Math.sin(dLat / 2)
             + Math.cos(Math.toRadians(lat1)) * Math.cos(Math.toRadians(lat2))
               * Math.sin(dLon / 2) * Math.sin(dLon / 2);
    return 2 * R * Math.asin(Math.sqrt(a));   // 城市尺度足够；对跖点附近改用 atan2(sqrt(a), sqrt(1-a))
}
```

**平面近似**（小范围更快）：`1° 纬度 ≈ 111.32 km`，`1° 经度 ≈ 111.32 × cos(纬度) km`，`d ≈ sqrt((Δlat×111.32)² + (Δlon×111.32×cos(lat))²)`。误差量级（按公式估算）：几十公里内可忽略，千公里量级约 0.4%，再远必须用 Haversine。

**边界**：Haversine 假设正球，极地/长距离/米级精度不够；更高精度用 Vincenty（椭球迭代）或投影到局部平面（UTM/墨卡托）。

### 8.3 「附近的人」的本质：范围查询 + 距离排序

```text
WHERE geo_cell IN (9 个相邻 cell)             -- 粗筛（索引）
  AND haversine(lat, lon, ?, ?) <= r          -- 精筛（精确距离）
ORDER BY distance ASC LIMIT 20;               -- 排序
```

**结论**：所有 LBS 查询都是这三步；索引只为「别全表算距离」。**边界**：粗筛 cell 必须覆盖查询圆，不能只取圆心所在格，否则边界漏召回（9.1）。

---

## 9. 地理索引：GeoHash、S2、H3 与 Redis GEO

### 9.1 GeoHash：把二维坐标压成一维前缀

**结论**：经纬度交替二分，每 5 位映射成一个 Base32 字符；**前缀相同 = 空间邻近**，于是「范围查询」变成「前缀/区间查询」，可直接架在 B 树或有序集合上。

**编码规则**：经度 `[-180,180]`、纬度 `[-90,90]`，交替二分——偶数步分经度、奇数步分纬度，命中右半区记 1；每 5 位转一个字符（字母表 `0123456789bcdefghjkmnpqrstuvwxyz`，去掉 `a/i/l/o`）。

```java
private static final String BASE32 = "0123456789bcdefghjkmnpqrstuvwxyz";

static String encode(double lat, double lon, int precision) {
    double latMin = -90, latMax = 90, lonMin = -180, lonMax = 180;
    StringBuilder sb = new StringBuilder(precision);
    boolean even = true;  int bit = 0, ch = 0;
    while (sb.length() < precision) {
        if (even) {                              // 经度
            double mid = (lonMin + lonMax) / 2;
            if (lon >= mid) { ch = (ch << 1) | 1; lonMin = mid; }
            else            { ch = ch << 1;       lonMax = mid; }
        } else {                                 // 纬度
            double mid = (latMin + latMax) / 2;
            if (lat >= mid) { ch = (ch << 1) | 1; latMin = mid; }
            else            { ch = ch << 1;       latMax = mid; }
        }
        even = !even;
        if (++bit == 5) { sb.append(BASE32.charAt(ch)); bit = 0; ch = 0; }
    }
    return sb.toString();
}
// encode(31.2304, 121.4737, 9) → "wtw3sjq6q"（上海人民广场附近）
```

**精度表**（1~8 位取自 Wikipedia/CTA-5009 公开表，逐值核实；总位数 = 5 × 字符数）：

| 字符数 | 纬度位 | 经度位 | 总位数 | 纬度误差 | 经度误差 | 约误差 |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | 2 | 3 | 5 | ±23° | ±23° | ±2500 km |
| 2 | 5 | 5 | 10 | ±2.8° | ±5.6° | ±630 km |
| 3 | 7 | 8 | 15 | ±0.70° | ±0.70° | ±78 km |
| 4 | 10 | 10 | 20 | ±0.087° | ±0.18° | ±20 km |
| 5 | 12 | 13 | 25 | ±0.022° | ±0.022° | ±2.4 km |
| 6 | 15 | 15 | 30 | ±0.0027° | ±0.0055° | ±0.61 km |
| 7 | 17 | 18 | 35 | ±0.00068° | ±0.00068° | ±76 m |
| 8 | 20 | 20 | 40 | ±0.000085° | ±0.00017° | ±19 m |

9 位约 5 m、10 位约 0.6 m、11 位约 7 cm（量级），已细于民用 GPS 精度（3~5 m 量级），工程上 6~8 位就够。

**两个坑**：

1. **边界问题**：前缀相同只保证「同一个 cell」，相邻 cell 的两个点可能前缀完全不同（跨了边界）。查询**必须取「九宫格」**——中心 + 周围 8 个 cell。
2. **不能只按前缀 LIKE**：`LIKE 'wtw3%'` 只覆盖中心 cell；正确做法是算 9 个邻格的前缀/区间，做 9 次范围查询再合并，最后用精确距离过滤。

```mermaid
flowchart LR
    A["坐标 (lat, lon)"] --> B["算 geohash 前缀<br/>如 7 位"]
    B --> C["取周围 8 个 cell<br/>共 9 宫格"]
    C --> D["9 次前缀/区间查询<br/>合并候选集"]
    D --> E["Haversine 精确过滤 r"]
    E --> F["按距离排序 + 分页"]
```

**边界**：半径远大于 cell 尺寸时 9 宫格不够（按半径扩成 N×N）；高纬度地区经度方向 cell 物理宽度变窄，同精度下东西向覆盖变小。

**实践/追问**：前缀长度按「格宽略大于查询半径」选——短了候选太多、过滤贵，长了要多扩几圈格；半径跨城时不要用 geohash 硬撑，直接换 S2/H3 或空间数据库。

### 9.2 Google S2：球面投影成 6 个面的四叉树

**结论**：S2 把球面投影到立方体 6 个面，每面四叉树递归 30 层；每个 cell 用 64 位 `S2CellId` 表示，ID 沿 Hilbert 曲线排布，**同层同面内的绝大多数邻域会落在连续或接近的 ID 区间**，范围查询因此可以退化成「枚举若干 ID 区间再合并」。关键限定：是「若干」而不是「一个」——立方体面接缝与父格边界处 ID 会跳变，覆盖查询必须枚举多个区间，不能假设一个区间覆盖全部邻近格。

官方文档关键事实（s2geometry.io 逐字核实）：

- 「Cells levels range from 0 to 30.」
- `S2CellId` 位布局：`s = [face] [child]k 1 0^(60-2k)`，face 是 3 位（0..5），每个 child 2 位。
- 「The top level of the hierarchy is obtained by projecting the six faces of a cube onto the unit sphere.」
- level 30 叶子 cell「each about 1cm across on the Earth's surface」，总数 `6 * 4^30`。

| 特性 | 说明 | 工程价值 |
| --- | --- | --- |
| 层级 0~30 | 大陆 → 厘米 | 按查询半径选层级，天然多精度 |
| Hilbert 曲线 | 同层同面内，一维 ID 大体保持二维邻近 | 多数邻域可合并为少量 ID 区间 |
| 区域覆盖 | `S2RegionCoverer` 用 cell 并集逼近任意区域 | 多边形/圆/沿线统一成 cell 集合 |
| 面接缝跳变 | 6 个立方体面之间 ID 不连续；父格/子格边界亦有跳变 | 覆盖查询要合并多个区间，不能只扩一个区间 |

**边界**：S2 的 cell 是四边形（投影变形导致大小不一），等面积性不如 H3；覆盖算法有精度/数量权衡（官方默认 `max_cells=8`，覆盖面积比中位数约 1.98 倍）。工程上不要把「ID 连续」当成全局性质——同层同面内的局部邻近成立，跨面、跨层级时必须按 cell 并集处理。

### 9.3 Uber H3：六边形网格

**结论**：H3 用**六边形**铺球面，16 个分辨率（0~15），每个 cell 有 6 个等距邻居——解决四边形网格「角邻居更远」的问题，适合邻域扩散、供需热力。

官方 cell 统计表（h3geo.org 逐值核实，摘录常用分辨率；WGS84 authalic 半径球面模型）：

| 分辨率 | 平均六边形面积（km²） | 平均边长（km） |
| --- | --- | --- |
| 0 | 4,357,449.416 | 1281.256 |
| 5 | 252.904 | 9.854 |
| 7 | 5.161 | 1.406 |
| 8 | 0.737 | 0.531 |
| 9 | 0.105 | 0.201 |
| 10 | 0.0150 | 0.0759 |
| 15 | 0.000000895 | 0.000584 |

| 特性 | 说明 | 取舍 |
| --- | --- | --- |
| 六边形 | 6 个邻居等距 | 邻域均匀；但不能像四叉树那样精确四分 |
| 孔径 7 | 每层面积约 1/7 | 父子 1:7（含中心），不是 1:4 |
| 12 个五边形 | 球面无法全用六边形铺满 | 五边形附近邻接特殊，代码要处理 |
| 层级 0~15 | 全球到米级 | 常用 7~9（街区~百米） |

**边界**：H3 不能递归四分，多精度聚合要按 `cellToParent` 映射，父子面积比是 7。

### 9.4 四叉树与 R 树：通用空间索引的取舍

| 结构 | 原理 | 优点 | 缺点 | 典型 |
| --- | --- | --- | --- | --- |
| 四叉树 | 递归四分平面 | 简单、适合均匀分布 | 倾斜时树深暴涨 | 内存索引、瓦片地图 |
| R 树 | 用最小外接矩形组织对象 | 适合矩形/多边形 | 插入贵、MBR 重叠多路搜索 | PostGIS、MySQL 空间索引 |
| BKD 树 | 多维点分块 | 磁盘友好、点/范围均衡 | 只适合点 | Lucene 数值/geo_point |
| 网格编码 | 预切格，查询枚举格 | 可架任意 KV、易分片 | 边界要扩格、精度固定 | Redis、HBase、自建 LBS |

**选型口径**：**要不要自己控存储**——能接受 ES/PostGIS 就用现成空间索引；要在 Redis/HBase 上自建或跨机房分片，就用网格编码。

### 9.5 Redis GEO 与 ES geo 的对比

**Redis GEO 的机制**（redis.io 逐字核实）：数据存为 sorted set，score 是「Latitude and Longitude bits are interleaved to form a unique 52-bit integer」；查询时「checking the 1+8 areas needed to cover the whole shape」（九宫格）；没有 `GEODEL`，用 `ZREM`；经纬度上限 `-180~180` / `-85.05112878~85.05112878`；距离用 Haversine，最坏误差 0.5%。

```bash
GEOADD drivers:sh 121.4737 31.2304 "driver:1001" 121.4800 31.2350 "driver:1002"

# 半径 3km，按距离升序，取前 20
GEOSEARCH drivers:sh FROMLONLAT 121.4737 31.2304 BYRADIUS 3 km ASC COUNT 20 WITHDIST

# 以成员为中心 / 矩形视野
GEOSEARCH riders FROMMEMBER "rider:88" BYRADIUS 5 km ASC WITHDIST
GEOSEARCH poi FROMLONLAT 121.47 31.23 BYBOX 4 2 km ASC

# 结果落盘（做分页/缓存）
GEOSEARCHSTORE nearby:u1 drivers:sh FROMLONLAT 121.4737 31.2304 BYRADIUS 3 km ASC COUNT 50 STOREDIST
```

| 维度 | Redis GEO | ES `geo_point` | ES `geo_shape` |
| --- | --- | --- | --- |
| 数据模型 | ZSET，score = 52 位 geohash | 点（lat/lon） | 任意形状（点线面） |
| 查询 | 半径/矩形 + 距离排序 | `geo_distance`、`geo_bounding_box`、`geo_polygon`、距离排序 | 相交/包含/不相交 |
| 精度 | 球面 Haversine，≤0.5% | 球面，多单位 | 平面/球面可选 |
| 规模 | 单 key 内存态，十万~百万级（估算） | 分片 + 磁盘，亿级 | 同左，索引更重 |
| 适合 | 实时在线状态、司机/骑手 | 门店、POI、带过滤的附近搜索 | 行政区划、配送围栏 |

**边界**：Redis GEO 是「单 key 一个 ZSET」，全国司机塞一个 key 会成热点（10.2）；ES 的 `geo_distance` 排序在候选集大时也贵，通常先 `geo_bounding_box` 过滤再排序。

---

## 10. 位置更新与在线状态

### 10.1 写放大：位置是最高频的写

**结论**：位置上报大部分是「覆盖旧值」——不需要历史、不需要事务，只需最后位置。这决定了它必须走内存 + 覆盖写 + TTL。

**算一笔账**（估算）：100 万在线司机、每 5 秒一报 → `1,000,000 / 5 = 200,000 写/s`；若每次写 MySQL 并留历史，一天 `200,000 × 86,400 ≈ 1.7×10^10` 行，不可接受。

| 手段 | 效果 | 代价 |
| --- | --- | --- |
| 只存最新位置 | 写量 = 上报量，存储 = 在线数 | 无历史，无法回溯 |
| 采样/降频 | 静止不上报、移动阈值触发 | 位置略旧，轨迹锯齿 |
| 批量合并 | 客户端攒 N 点一次发 | 延迟增加，服务端拆包 |
| 内存 + TTL | Redis，过期自动清 | 重启丢位置（可接受，等重报） |
| 异步落盘 | 在线状态与轨迹分表 | 两套存储，口径要对齐 |

**边界**：位置是**易失数据**——丢了只影响「附近有没有车」，不影响资金/订单；允许最终一致、允许重启丢、允许降级到「上次位置」。按强一致设计，成本高一个数量级。

### 10.2 分片与热点

**结论**：LBS 的分片键几乎总是「地理单元」——按城市、geohash 前缀或 S2/H3 cell，让附近查询尽量落在一个分片内。

| 分片方式 | 优点 | 缺点 |
| --- | --- | --- |
| 按城市 | 查询单分片、运维直观 | 城市规模差异大 |
| 按 geohash 前缀（5 位） | 粒度细、可按需合并 | 热点商圈集中少数格 |
| 按 S2/H3 cell | 层级可调、与查询半径对齐 | 要维护 cell→分片映射 |
| 按司机 ID 哈希 | 分布均匀 | 附近查询要扫全部分片（不可用） |

**热点商圈**：一个 CBD 可能占全城 30% 的司机与订单；手段是「热格拆细（6~7 位）」或「热格独立分片」，与 [一致性哈希与分片](../distributed-systems/consistent-hashing-and-sharding.md) 的热 key 治理同构。**边界**：跨格查询要在网关合并并重排——分片解决存储与写吞吐，不解决「跨片 top-K 归并」。

### 10.3 距离排序与分页

**结论**：LBS 不能用 offset 翻页——位置在变、排序值在变，翻到第 5 页时前面的人已移动。正确做法是「游标 + 短 TTL 快照」。

| 方案 | 做法 | 问题 |
| --- | --- | --- |
| `LIMIT offset, size` | 直接偏移 | 位置漂移导致重复/漏；深 offset 扫全候选 |
| 距离游标 | `WHERE dist > last_dist ORDER BY dist LIMIT size` | 只能顺序翻，同距离补 ID |
| 快照缓存 | 首查结果存 Redis（TTL 30s），翻页读快照 | 数据略旧（可接受） |
| 视野查询 | 按地图可视区框查，缩放重查 | 与「翻页」语义不同 |

**边界**：`GEOSEARCH ... COUNT n` 不支持 offset；要第 2 页只能多拉再截断，或 `GEOSEARCHSTORE` 落盘后分页。

---

## 11. 三个 LBS 案例

### 11.1 打车派单（简版）

**结论**：派单 = 附近查询 + 供需匹配 + 状态机；难点不在找车，而在**并发抢单、超时重派、拒单降级**。

```mermaid
sequenceDiagram
    participant P as 乘客
    participant D as 派单服务
    participant G as Redis GEO
    participant O as 订单服务
    participant R as 司机端
    P->>D: 叫车（起点、车型）
    D->>G: GEOSEARCH 3km ASC COUNT 50
    G-->>D: 候选司机（按距离）
    D->>D: 过滤（在线/接单中/服务分/方向）
    D->>O: 创建订单（派单中）
    D->>R: 推送 Top1（30s 超时）
    alt 接单
        R-->>D: 接单 → 订单状态=已接单
    else 超时/拒单
        D->>O: 记录拒单 → 扩半径/换下一个
    end
```

| 设计点 | 做法 | 代价 |
| --- | --- | --- |
| 候选召回 | 半径查询 + 逐步扩半径（3→5→8km） | 扩半径降低接驾体验 |
| 过滤 | 在线、空闲、车型、服务分、方向 | 过滤后可能无人可派 |
| 抢单并发 | 订单状态 CAS（`WHERE status='派单中'`） | 高并发 CAS 失败率高 |
| 超时重派 | 定时器/延时队列 | 规模大要分片 |
| 位置新鲜度 | TTL 30~60s，过期视为离线 | 隧道/弱网误判 |

**边界**：最优不是「最近」——还要看司机方向、接驾时间、订单价值、公平性；纯距离贪心会让近的司机被短单占满、远的乘客等不到车。

### 11.2 外卖骑手

| 问题 | 方案 | 说明 |
| --- | --- | --- |
| 商家配送范围 | 多边形围栏（`geo_shape`/S2 cover/射线法） | 先 cell 粗筛再精确判定，或下单时预算配送站 |
| 骑手位置 | Redis GEO + 高频覆盖写 | 与打车同构 |
| 顺路拼单 | 取餐/送达顺序 + 绕路距离增量 | 组合优化，通常启发式 |
| 预计送达 | 路网距离/骑行速度模型 | 直线距离显著低估 |
| 轨迹回放 | 时序库按时间存点 | 与「最新位置」分表 |

**边界**：围栏精确判定很贵，常用「cell 粗筛 + 精确判定」；轨迹与在线位置是两份数据，口径要对齐。

### 11.3 社交「附近的人」

**结论**：最纯粹的 LBS——没有订单状态机，只有「谁在线、离我多远、愿不愿被看到」；难点是**隐私**与**位置模糊化**。

| 设计点 | 做法 | 代价 |
| --- | --- | --- |
| 位置精度 | 只展示「500m 内/1km 内」或加随机扰动 | 精度与体验取舍 |
| 在线状态 | 位置 TTL（如 5 分钟） | 可能「假在线」 |
| 分页 | 距离游标/快照 | 见 10.3 |
| 反骚扰 | 过近不展示、拉黑、频控 | 规则复杂 |
| 合规 | 位置属敏感个人信息，需授权与最小化 | 各国法规不同 |

**边界**：精确到米级展示等于提供跟踪能力；产品上必须模糊化（网格化/距离分段），这是安全要求而非技术限制。

---

## 12. 对象存储语义

### 12.1 bucket / object / key：一个巨大的 KV

**结论**：对象存储是「扁平命名空间 + HTTP 语义」的 KV：bucket 是命名空间与计费/权限边界，object key 是完整路径字符串（`/` 只是名字的一部分，不是目录）。

| 概念 | 含义 | 注意 |
| --- | --- | --- |
| bucket | 全局唯一命名空间 | 名字全局唯一；创建后区域不可改 |
| object | 字节流 + 元数据 | 最大对象 48.8 TiB（2026-11 核实当前 S3 文档；旧资料常写 5 TiB，引用时注明版本） |
| key | 完整对象名，1~1024 字节 | `a/b/c.jpg` 不是目录，`list prefix=a/b/` 只是前缀匹配 |
| ETag | 对象内容标识 | 分片上传时不是整体 MD5，不能当内容哈希用 |

**一致性**：AWS 于 2020-12-01 宣布「all S3 GET, PUT, and LIST operations ... are now strongly consistent」，覆盖新对象写、覆盖写、删除与 LIST，且「in all AWS Regions」。**但 bucket 配置（如版本控制开关）仍最终一致**：S3 的版本控制文档说明，首次开启版本控制后配置需要一段时间传播，建议等约 15 分钟再执行对象写操作——这是**特定配置的传播窗口**，不是「所有 S3 操作都要等 15 分钟」的普适规则。**边界**：跨区域复制是异步的；强一致只保证同一区域内单 key 的读写。

### 12.2 预签名 URL：把上传/下载权限外包给客户端

**结论**：预签名 URL 是「用服务端凭证签一个带过期时间的 URL」，客户端直连对象存储，服务端不中转字节流。

| 维度 | 说明 |
| --- | --- |
| 权限来源 | 创建者的 IAM 权限（bearer token） |
| 有效期 | SDK/CLI 最长 7 天；控制台 1 分钟~12 小时；临时凭证不能超过凭证本身 |
| 可撤销性 | 不能单独撤销；只能撤销/轮换底层凭证或加 bucket policy 条件 |
| 安全要点 | 限定 key 前缀、Content-Type、Content-Length；用短期 STS 签发 |

**边界**：URL 一旦泄露，有效期内任何人可用——上传 URL 只允许写自己前缀，下载 URL 短有效期并绑定条件。对象存储只按 key 精确取；列表与检索要走元数据表。

### 12.3 分段上传与断点续传

**结论**：S3 的分片规则是「5 MiB ~ 5 GiB/片、最多 10000 片、最后一片可小于 5 MiB」，单片 PUT 上限 5 GiB。

```text
1. InitiateMultipartUpload → uploadId
2. UploadPart(uploadId, partNumber, bytes) × N → 每片 ETag
3. CompleteMultipartUpload(uploadId, [{partNumber, ETag}...])
   失败则 AbortMultipartUpload（否则残留分片一直计费）
```

| 设计点 | 做法 |
| --- | --- |
| 分片大小 | `ceil(size/10000)` 向上取 5 MiB 倍数；大文件常用 8~64 MiB/片 |
| 断点续传 | 持久化 `uploadId + partNumber/ETag`，重连 `ListParts` 对账 |
| 并发 | 多片并行，限制 4~8 避免打满上行 |
| 校验 | 每片 ETag + 完成后整体 SHA-256 存元数据 |
| 残留清理 | 生命周期 `AbortIncompleteMultipartUpload`（如 7 天） |

**边界**：分片上传的 ETag 是「片 MD5 拼接再 MD5」，不等于文件 MD5；要内容哈希必须自己算并存元数据。

### 12.4 版本控制、生命周期与复制

| 能力 | 作用 | 代价 |
| --- | --- | --- |
| 版本控制 | 保留覆盖/删除的历史 | 存储翻倍；删除只是加 delete marker |
| 生命周期 | 转低频/归档/过期删除 | 规则配错误删；转换有最小存储时长 |
| 跨区域复制 | 灾备、就近读 | 异步、有延迟与流量成本 |
| 对象锁（WORM） | 合规保留、防篡改 | 保留期内不可删 |

### 12.5 对象存储不适合做什么

| 场景 | 原因 | 替代 |
| --- | --- | --- |
| 小文件高频随机写 | 每对象元数据/请求开销，PUT 按次计费 | 合并大文件、数据库、本地盘 |
| 事务/多对象原子写 | S3 明确「no way to make atomic updates across keys」 | 数据库 + 补偿 |
| 按内容检索 | 只能按 key/前缀列 | 搜索索引/元数据表 |
| 毫秒级随机读 | 首字节延迟远高于本地盘/内存 | 缓存/本地盘 |
| 目录重命名 | 无目录，重命名 = 逐个 copy+delete | 元数据表维护逻辑路径 |

---

## 13. 上传链路

### 13.1 客户端直传 vs 服务端中转

**结论**：默认选直传——字节流不过业务服务器，省带宽、省内存、天然支持大文件；代价是「上传完成」与「业务确认」变成两步。

```mermaid
sequenceDiagram
    participant C as 客户端
    participant A as 业务 API
    participant S as 对象存储
    participant Q as MQ
    C->>A: 1. 申请凭证（文件名、大小、类型、sha256）
    A->>A: 鉴权 + 配额 + 生成 objectKey
    A-->>C: 2. 预签名 URL + objectKey
    C->>S: 3. PUT/POST 直传（可分片）
    S-->>C: 4. 成功（ETag）
    C->>A: 5. 确认（objectKey、ETag、sha256）
    A->>S: 6. HEAD 校验（大小/类型/ETag）
    A->>Q: 7. 发「已上传」事件
    Q->>Q: 8. 异步：病毒扫描、转码、审核
```

| 维度 | 直传 | 服务端中转 |
| --- | --- | --- |
| 带宽 | 不占业务服务器 | 占（上传+回源双份） |
| 大文件 | 天然支持分片/断点 | 流式转发易超时 |
| 安全 | 需 CORS、预签名策略、事后校验 | 可同步扫描/校验 |
| 一致性 | 两步，需确认与孤儿清理 | 一步，事务性好 |
| 成本 | 低 | 高（带宽/CPU） |

**边界**：直传必须防「绕过业务直接传」——objectKey 由服务端生成且带用户前缀，bucket 策略禁止客户端任意写；上传后 HEAD 校验大小/类型，不能信任客户端声明。

### 13.2 秒传：内容寻址与去重

**结论**：秒传 = 客户端先算 SHA-256，服务端查「哈希是否已存在」，存在则直接建引用、不重复存字节。

| 步骤 | 说明 |
| --- | --- |
| 1. 客户端算哈希 | 大文件分片增量算，避免整文件读两遍 |
| 2. 查询 | `SELECT object_key FROM blobs WHERE sha256=?` |
| 3. 命中 | 校验归属/权限后插入 `file` 记录指向同一 object_key，引用计数 +1 |
| 4. 未命中 | 走正常上传，完成后写 `blobs` |

**边界与代价**：引用计数必须与删除配对（最后一个引用才删对象）；秒传会泄露「文件是否存在」，对策是只对本人已上传哈希开放或租户隔离；哈希碰撞工程上可忽略，严格场景用「SHA-256 + size」；**秒传不能跳过审核**，只允许命中已审核通过的对象。

### 13.3 扫描、转码与缩略图

| 环节 | 做法 | 注意 |
| --- | --- | --- |
| 病毒扫描 | ClamAV 等异步扫描 + 隔离区 | 扫描前不可公开访问（私有 bucket + 审核态） |
| 图片处理 | 实时缩放、WebP/AVIF | 派生图可重建，原图不可 |
| 视频转码 | FFmpeg → HLS/DASH 多码率 | 耗 CPU，走异步队列，失败可重试 |
| 缩略图/封面 | 抽帧 + 多尺寸 | 存储成本 vs 首屏体验 |
| 元数据 | EXIF、时长、分辨率 | 注意 EXIF 里的 GPS 隐私 |

**边界**：派生文件是**可重建的投影**，可按需生成 + 缓存；原图是权威数据，必须多副本/版本控制。

### 13.4 CDN 分发与防盗链

| 手段 | 强度 | 说明 |
| --- | --- | --- |
| Referer 白名单 | 弱 | 可伪造、可被隐私设置清空，只挡「顺手盗链」 |
| 时间戳 + 签名 URL | 中 | `sign = HMAC(secret, path+expire+ip)`，边缘校验 |
| 签名 Cookie | 中 | 适合 HLS 多分片，一次鉴权覆盖整段 |
| 私有 bucket + 预签名 | 强 | 存储层拒绝匿名访问，CDN 用回源凭证 |
| DRM | 强 | 视频版权场景，成本高 |

**边界**：签名 URL 一旦分享就失效不了（除非短过期）；浏览器里「防下载」本质不可实现，只能提高成本。CDN 缓存键与回源策略见 [DNS、CDN 与负载均衡](../network/dns-cdn-and-load-balancing.md)。

---

## 14. 元数据建模与成本分层

### 14.1 文件树、权限与分享

**结论**：对象存储只有扁平 key，**目录树是元数据表造出来的幻觉**；文件夹、重命名、移动、权限全是数据库操作。

```sql
CREATE TABLE files (
  id         BIGINT PRIMARY KEY,
  owner_id   BIGINT NOT NULL,
  parent_id  BIGINT NOT NULL DEFAULT 0,  -- 0 表示根；不要用 NULL
  name       VARCHAR(255) NOT NULL,
  type       TINYINT NOT NULL,    -- 1 文件 2 文件夹
  size       BIGINT,
  object_key VARCHAR(512),        -- 文件夹为 NULL
  sha256     CHAR(64),
  status     TINYINT NOT NULL,    -- 上传中/正常/回收站/已删除
  UNIQUE KEY uk_parent_name (owner_id, parent_id, name)
);
```

| 需求 | 方案 | 代价 |
| --- | --- | --- |
| 目录树查询 | 邻接表 / 物化路径 / 闭包表 | 递归深；移动要批量改 |
| 权限 | ACL（文件→用户/组）+ 角色 | 继承与冲突解决复杂 |
| 分享链接 | 独立 token 表（scope、过期、密码、次数） | 泄露=越权，要可撤销 |
| 越权防护 | 每次访问校验「当前用户对 file_id 的权限」 | 不能只靠 URL 猜不到（IDOR） |

**边界**：`UNIQUE(owner_id,parent_id,name)` 只能防**非根目录**重名——`parent_id` 用 NULL 表示根时，MySQL 唯一索引把多个 NULL 视为互不相等，根目录仍可建同名文件；所以根用哨兵值 **0**（或加生成列参与唯一键）。移动文件时也要检查目标目录重名，否则唯一键冲突以 500 暴露。

### 14.2 去重、引用计数与回收站

**结论**：去重单位是「内容」（`sha256`），引用单位是「文件记录」；删除走「软删 → 计数归零 → 延迟物理删」。

```text
blobs(sha256 PK, object_key, size, ref_count)
files(id, ..., sha256)

删除：status='trash'，ref_count -= 1
      ref_count == 0 → 进入「待删对象」队列（延迟 7 天）
恢复：status='normal'，ref_count += 1（对象还在才可恢复）
```

| 风险 | 说明 | 对策 |
| --- | --- | --- |
| 误删共享对象 | 两文件指向同一对象，删一个把对象删了 | 引用计数 + 延迟删除 |
| 计数漂移 | 并发/失败导致不准 | 定期扫 files 重算对账 |
| 回收站成本 | 软删仍占存储 | 回收站 TTL + 生命周期归档 |
| 秒传 + 回收站 | 恢复时对象已被清 | 延迟删除窗口 > 回收站保留期 |

### 14.3 大文件与小文件

| 类型 | 问题 | 策略 |
| --- | --- | --- |
| 大文件（视频/安装包） | 上传慢、转码贵、流量大 | 分片上传、CDN、多码率、按需转码 |
| 小文件（头像/缩略图/附件） | 每对象开销大、LIST 慢、请求成本高 | 合并打包（tar/zip/har）、按业务聚合、边缘缓存 |
| 海量小图标 | 数量爆炸 | 雪碧图/字体图标、CDN 长缓存 |

**边界**：对象存储按「请求次数 + 存储量」计费，小文件多时**请求成本可能超过存储成本**；合并降本但牺牲「单文件更新」灵活性。

### 14.4 成本分层

| 层 | 介质 | 延迟 | 适用 | 取舍 |
| --- | --- | --- | --- | --- |
| 标准 | SSD/多副本 | 毫秒 | 热数据 | 贵 |
| 低频 | 同标准但检索费 | 毫秒 | 月级访问 | 存储便宜、取回收费 |
| 归档 | 冷存储/磁带 | 分钟~小时 | 合规留存、备份 | 极便宜、取回慢且贵 |
| 深度归档 | 离线介质 | 小时级 | 极少访问 | 最便宜、恢复最慢 |

**策略**：写入即标准层 → 按「最后访问/对象年龄」转低频 → 到期归档或删除；派生文件（缩略图）可重建，优先级低于原图。估算方法见 [容量估算与性能基线](capacity-estimation-and-performance-baseline.md)。

---

## 15. 短链服务

### 15.1 发号 + Base62：容量怎么算

**结论**：短链 = 全局唯一自增数 → Base62 编码 → 存储映射；发号用号段或 Snowflake，机制见 [分布式 ID 生成](../distributed-systems/distributed-id-generation.md)。本节只算**容量与短链特有的工程增量**；QPS/存储/缓存/机器数的权威算例在 [容量估算与性能基线](capacity-estimation-and-performance-baseline.md) §13.1（1 亿 DAU），完整答题演示在 [面试方法论](interview-framework-and-requirement-clarification.md) §10，本文不复述。

```java
private static final String ALPHABET =
    "0123456789ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz"; // 62

static String base62(long n) {
    StringBuilder sb = new StringBuilder(7);
    while (n > 0) { sb.append(ALPHABET.charAt((int) (n % 62))); n /= 62; }
    return sb.reverse().toString();
}
```

**假设**：码长 `len`、每天新增 `N` 条、短码不回收；可用年数 = `62^len / N / 365`。下表两列分别对应 **1 亿/天**（与 [容量估算](capacity-estimation-and-performance-baseline.md) §13.1 的 1 亿 DAU 算例一致）与 1000 万/天：

| 长度 | 容量（62^len） | 按 1 亿/天 | 按 1000 万/天 |
| --- | --- | --- | --- |
| 5 | 916,132,832（约 9.2 亿） | 约 9 天 | 约 3 个月 |
| 6 | 56,800,235,584（约 568 亿） | 约 1.6 年 | 约 15 年 |
| 7 | 3,521,614,606,208（约 3.5 万亿） | 约 96 年 | 约 965 年 |

**边界**：容量结论**必须带日增量假设**——同一 7 位，1 亿/天约 96 年、1000 万/天约 965 年，脱离假设说「够用一百年」没有意义。自增号可被按序遍历，敏感场景要加随机盐/混淆，或随机生成 + 冲突重试；随机码还要算生日碰撞（62^6 在 1 亿/天 的量级下只够约 1.6 年）。

### 15.2 跳转与防遍历：一句话 + 回链

**结论**：跳转默认 **302**——301 会被浏览器/CDN 长期缓存，导致丢点击统计、改不了目标、封不掉恶意链接；302 多出来的 QPS 用边缘短 TTL 缓存摊掉。完整取舍见 [容量估算与性能基线](capacity-estimation-and-performance-baseline.md) §13.1 的「边界/追问」，机制不在此展开。

**防遍历一句话**：布隆过滤器挡「确定不存在」的短码、空值缓存挡重复无效请求、再叠 IP/设备限流；三者的原理与代价见 [Redis 场景设计](../redis/scenario-design-cookbook.md) 的「缓存穿透」一节与 [Redis 总结](../redis/summary.md)。短链侧的增量只有一条：**短码必须不可枚举**（随机盐/随机码），否则布隆与限流只是提高遍历成本。

### 15.3 点击统计与防刷

| 环节 | 做法 |
| --- | --- |
| 采集 | 302 时发 `{code, ts, ip, ua, referer}` 到 MQ |
| 聚合 | 流式聚合分钟级 PV/UV → 落 OLAP/时序库 |
| 去重 | UV 按 `code+设备/IP+天`，HyperLogLog 近似 |
| 防刷 | IP/设备频控、UA 黑名单、行为特征、验证码 |
| 对账 | 与广告平台/渠道数据对账，识别刷量 |

**边界**：302 必须**先返回再统计**，MQ 抖动不能影响跳转；统计链路可丢少量事件，但不能阻塞主链路。

### 15.4 自定义短码与恶意链接

| 需求 | 做法 | 风险 |
| --- | --- | --- |
| 自定义短码 | 唯一索引 + 保留字黑名单 | 抢注、仿冒品牌 |
| 短码回收 | 长期未访问回收 | 原链接失效、被抢注 |
| 恶意链接 | 安全检测（钓鱼/恶意软件库）、举报下架 | 误判、检测滞后 |
| 跳转中间页 | 高风险链接先展示「即将离开」 | 体验变差 |

**边界**：短链是钓鱼高发载体，必须「创建者实名/配额 + 内容检测 + 快速封禁」；纯技术手段挡不住「正常创建的恶意内容」。

---

## 16. 内容审核与合规（简版）

**结论**：UGC 审核是「机审 + 人审 + 举报」流水线，且**审核必须在公开之前**（先审后发）或「公开后秒级可撤」（先发后审），取决于业务风险。

| 层 | 手段 | 延迟 | 覆盖 |
| --- | --- | --- | --- |
| 机审 | 文本关键词/模型、图片 OCR/涉黄涉暴、音频 ASR | 毫秒~秒 | 大部分明显违规 |
| 人审 | 抽样 + 机审不确定项 | 分钟~小时 | 边界内容 |
| 举报 | 用户举报 → 优先复核 | 分钟 | 长尾 |
| 事后 | 巡检、回扫历史 | 天级 | 模型升级后的存量 |

合规要点：版权（上传即声明授权、通知-删除机制、指纹比对）；删除请求（元数据 + 对象 + 备份 + CDN 缓存都要清）；数据驻留（区域化存储）；留存期限；未成年人保护。**边界**：审核结果要可追溯（谁、何时、依据什么），否则申诉与监管检查无法应对；「删除」要考虑对象版本、CDN 缓存、搜索索引三处。多租户与合规细节见 [多租户、安全与成本](multi-tenancy-security-and-cost.md)。

---

## 17. 失败路径

| 症状 | 根因 | 排查 | 处置 |
| --- | --- | --- | --- |
| 「刚发的搜不到」 | refresh 未到或 CDC 延迟 | `_count`、CDC lag、消费位点 | 发布后跳详情页；关键场景 `refresh=wait_for` |
| 搜索重复/漏数据 | 深分页无 tiebreaker；CDC 乱序 | 对比 `search_after` 结果、看版本号 | 加唯一 tiebreaker/PIT；按主键分区 + 版本比较 |
| 库里明明有却搜不到 | `term` 查了 `text`；分词器不一致 | `_analyze` 看分词、`_mapping` 看类型 | 改 `keyword` 子字段；索引/查询分词器配对 |
| 聚合把节点打挂 | text 触发 fielddata；高基数 terms | 堆、fielddata 指标、慢日志 | 改 `keyword`；`composite`；预聚合 |
| 附近的人漏召回 | 只查中心 cell，没扩九宫格 | 用边界点构造用例复现 | 九宫格/N×N 扩格 + 精确距离过滤 |
| 位置延迟/漂移 | 上报频率低、TTL 太长 | 位置时间戳分布 | 调上报策略；展示「x 分钟前」 |
| 上传中断无法续传 | 未持久化 uploadId/part 列表 | `ListParts` | 客户端持久化进度；生命周期清残留 |
| 上传成功但业务查不到 | 客户端没调「确认」；HEAD 校验失败 | 对象是否存在、确认接口日志 | 补确认重试；定时扫孤儿对象 |
| CDN 回源打爆 | 缓存键含随机参数、大文件未预热、签名 URL 每次不同 | 命中率、回源 QPS、缓存键 | 规范缓存键；预热；签名用路径而非 query |
| 短链缓存击穿 | 热点短码过期瞬间大量请求 | Redis/DB QPS | 逻辑过期/互斥重建；热点本地缓存 |
| 短链被遍历 | 自增码可枚举 + 无限流 | 404 率、单 IP QPS | 布隆过滤器 + 限流 + 随机码 |

---

## 18. 高频追问集

**Q1：为什么搜索不用 B+ 树？**
期望答案：B+ 树按完整键有序，适合点查与范围；搜索要「按词取集合、多词求交、前缀/模糊、相关性排序」，这些是倒排的原生能力。数值/日期/地理这些多维点，ES 内部用 BKD 树，所以准确说法是「全文用倒排，数值与空间用多维树」。加分点：`LIKE '%x%'` 左模糊全扫，无法排序与聚合。

**Q2：ES 写一条数据，什么时候能搜到？什么时候算持久化？**
期望答案：协调节点按 `hash(_id) % 主分片数` 路由 → 主分片写 buffer + translog → 默认 `durability=request` 时 fsync 并同步副本 → 返回成功（已持久）→ 最多 1 秒后 refresh 才可搜索 → translog 到阈值后 flush。所以「成功 ≠ 可搜」，但「成功 = 不丢」。

**Q3：refresh、flush、merge 有什么区别？**
期望答案：refresh 把 buffer 变成可搜索 segment（不 commit、不 fsync）；flush 做 Lucene commit 并滚动 translog（截断日志、加速恢复）；merge 把小 segment 合成大 segment 并物理删已删文档（代价 IO/CPU）。关 refresh 只影响可见性，改 async 才影响持久性。

**Q4：深分页怎么做？为什么 `from+size` 有上限？**
期望答案：每个分片都要取 `from+size` 条到堆里再归并，深页时内存与 CPU 爆炸，所以默认上限 10000。超过换 `search_after` + 唯一 sort（PIT 自动加 `_shard_doc`），只能顺序翻；scroll 是快照，官方已不推荐用于在线深分页。产品上优先改「筛选 + 游标」。

**Q5：mapping 怎么设计？text 和 keyword 怎么选？**
期望答案：显式 mapping + `dynamic: strict`；分词的用 `text`，精确匹配/聚合/排序用 `keyword`，同字段用 `fields` 多类型；聚合靠 doc_values，别对 text 开 fielddata；对象数组有字段关联用 `nested`，否则拍平/宽表；字段名不可控用 `flattened`；默认上限 1000 字段、深度 20。

**Q6：GeoHash 的原理和边界？**
期望答案：经纬度交替二分，每 5 位一个 Base32 字符，前缀相同代表同格；查询必须取九宫格，否则跨格漏召回；精度 6 位约 ±0.61km、7 位约 ±76m、8 位约 ±19m。它把二维查询降成一维前缀/区间，可架 B 树或 ZSET；缺点是格边界突变、格大小随纬度变化。

**Q7：Redis GEO 底层是什么？怎么查附近？**
期望答案：就是 ZSET，score 是经纬度位交错成的 52 位 geohash 整数；`GEOADD` 写，`GEOSEARCH`（6.2+，替代废弃的 `GEORADIUS`）按 `FROMLONLAT/FROMMEMBER + BYRADIUS/BYBOX` 查，内部查 1+8 个格再按 Haversine 过滤；没有 `GEODEL`，用 `ZREM`。距离误差最坏 0.5%，纬度只支持 ±85.05112878。

**Q8：S2、H3、GeoHash 怎么选？**
期望答案：GeoHash 最简单、可架任意 KV，适合自建与粗粒度；S2 是四叉树 + Hilbert，层级 0~30，同层同面内 ID 大体连续、可做区间扫描，但面接缝与父格边界要合并多个区间；H3 是六边形、邻居等距，适合邻域扩散/热力/供需。有现成引擎（ES/PostGIS）就别自研网格。

**Q9：位置数据为什么可以最终一致？怎么写放大？**
期望答案：位置是易失数据，丢了只影响「附近有没有」，不影响资金/订单，所以允许覆盖写、TTL、重启丢。写放大靠「只存最新 + 采样降频 + 批量 + 内存」压；100 万司机 5 秒一报 ≈ 20 万写/s，落 MySQL 留历史一天 170 亿行不可行。分片按城市/geohash 前缀，热商圈再拆细。

**Q10：对象存储的强一致到底保证什么？**
期望答案：S3 自 2020-12-01 起对同区域的新对象 PUT、覆盖 PUT、DELETE、LIST 都强一致（读后写、列后写），单 key 更新原子；但 bucket 配置（版本控制开关等）仍最终一致，跨区域复制是异步的。所以「上传后立刻读」没问题；「开版本控制后立刻写」的 15 分钟只是版本控制文档给的配置传播窗口，不是所有操作的普适规则。

**Q11：秒传怎么实现？有什么坑？**
期望答案：客户端算 SHA-256 → 服务端查 `blobs` → 命中则插文件记录指向同一 object_key 并引用计数 +1；未命中走正常上传。坑：引用计数必须与删除配对（最后一个引用才删对象）、秒传泄露「文件是否存在」、命中已审核对象才能跳过审核、用「SHA-256 + size」双条件更稳。

**Q12：短链的容量与防遍历怎么答？**
期望答案：先摆假设——日增 N 条、码不回收，可用年数 = 62^len / N / 365；7 位（62^7≈3.5 万亿）按 1 亿/天约 96 年、1000 万/天约 965 年，与 [容量估算 §13.1](capacity-estimation-and-performance-baseline.md) 的 1 亿 DAU 算例对齐时取前者。跳转用 302（301 缓存会丢统计、改不了目标），防遍历靠「不可枚举短码 + 布隆/空值缓存 + 限流」，机制见 [容量估算](capacity-estimation-and-performance-baseline.md) §13.1 与 [面试方法论](interview-framework-and-requirement-clarification.md) §10，不展开。

---

## 19. 参考资料

**搜索**

- Elasticsearch Reference · Near real time（默认每秒 refresh、仅对有查询的索引）：<https://www.elastic.co/guide/en/elasticsearch/reference/current/near-real-time.html>
- Elasticsearch Reference · Translog（`durability=request` 默认、`sync_interval=5s`）：<https://www.elastic.co/guide/en/elasticsearch/reference/current/index-modules-translog.html>
- Elasticsearch Reference · Flush API（Lucene commit、translog 代）：<https://www.elastic.co/guide/en/elasticsearch/reference/current/indices-flush.html>
- Elasticsearch Reference · Paginate search results（`max_result_window=10000`、`search_after`、PIT、scroll 不推荐）：<https://www.elastic.co/guide/en/elasticsearch/reference/current/paginate-search-results.html>
- Elasticsearch Reference · Similarity（BM25 默认、`k1=1.2`、`b=0.75`）：<https://www.elastic.co/guide/en/elasticsearch/reference/current/index-modules-similarity.html>
- Elasticsearch Reference · Search suggesters（completion 常驻堆、context、fuzzy）：<https://www.elastic.co/guide/en/elasticsearch/reference/current/search-suggesters.html>
- Elasticsearch Reference · Mapping settings limit（`total_fields.limit=1000`、`depth.limit=20`）：<https://www.elastic.co/guide/en/elasticsearch/reference/current/mapping-settings-limit.html>
- Elasticsearch Reference · Node roles（角色列表、coordinating only）：<https://www.elastic.co/guide/en/elasticsearch/reference/current/modules-node.html>
- Järvelin & Kekäläinen, *Cumulated gain-based evaluation of IR techniques*, ACM TOIS 2002（NDCG）：<https://doi.org/10.1145/582415.582418>

**LBS**

- Redis · GEOADD（ZSET + 52 位 geohash、经纬度范围、Haversine 0.5% 误差、无 GEODEL）：<https://redis.io/docs/latest/commands/geoadd/>
- Redis · GEOSEARCH（6.2+、FROMMEMBER/FROMLONLAT、BYRADIUS/BYBOX、替代 GEORADIUS）：<https://redis.io/docs/latest/commands/geosearch/>
- S2 Geometry · S2 Cell Hierarchy（30 层、64 位 CellId、6 个面、level 30 约 1cm）：<https://s2geometry.io/devguide/s2cell_hierarchy>
- H3 · Tables of Cell Stats（分辨率 0~15 的面积/边长）：<https://h3geo.org/docs/core-library/restable/>
- Wikipedia · Geohash（编码规则、1~8 位精度表）：<https://en.wikipedia.org/wiki/Geohash>

**对象存储与短链**

- AWS · S3 Strong Consistency 公告（2020-12-01，GET/PUT/LIST 强一致）：<https://aws.amazon.com/blogs/aws/amazon-s3-update-strong-read-after-write-consistency/>
- AWS · S3 consistency model（单 key 原子、bucket 配置最终一致、跨 key 无原子更新）：<https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html>
- AWS · S3 Versioning（首次开启后的配置传播窗口建议）：<https://docs.aws.amazon.com/AmazonS3/latest/userguide/Versioning.html>
- AWS · Presigned URLs（7 天上限、权限继承、临时凭证限制）：<https://docs.aws.amazon.com/AmazonS3/latest/userguide/using-presigned-url.html>
- AWS · Multipart upload limits（5 MiB~5 GiB/片、10000 片、最大对象 48.8 TiB）：<https://docs.aws.amazon.com/AmazonS3/latest/userguide/qfacts.html>

**交叉链接**

- 同主题：[summary.md](summary.md)、[面试方法论](interview-framework-and-requirement-clarification.md)、[容量估算](capacity-estimation-and-performance-baseline.md)、[数据建模](data-modeling-and-storage-selection.md)、[高并发设计](high-concurrency-design-patterns.md)、[社交与消息](social-feed-im-and-notification-systems.md)、[AI 应用架构](ai-application-architecture.md)、[多租户与安全](multi-tenancy-security-and-cost.md)
- 跨主题：[Redis 总结](../redis/summary.md)、[Redis 场景设计](../redis/scenario-design-cookbook.md)、[分布式 ID](../distributed-systems/distributed-id-generation.md)、[一致性哈希与分片](../distributed-systems/consistent-hashing-and-sharding.md)、[幂等与去重](../distributed-systems/idempotency-and-dedup.md)、[DNS、CDN 与负载均衡](../network/dns-cdn-and-load-balancing.md)、[HTTP 语义与缓存](../network/http-semantics-caching-and-cookies.md)、[Kafka 总结](../kafka/summary.md)

**核验说明**

- ES 的 refresh/translog/flush 语义、`max_result_window`、BM25 参数、mapping 上限、节点角色均对照 elastic.co 当前文档核实，引用处保留英文原文。
- Redis GEO 的 52 位 geohash、九宫格、0.5% 误差、纬度范围对照 redis.io 命令文档核实。
- S3 强一致生效日期取自 AWS 官方博客（2020-12-01）；「bucket 配置最终一致」「跨 key 无原子更新」取自 S3 用户指南。
- GeoHash 精度表 1~8 位对照 Wikipedia 表逐值核实；9 位以上仅给量级，未逐值核实；S2/H3 的面积与层级数值对照官方文档核实。
- 延迟、容量、QPS 等数字为经验估算，文中已标注「估算」。

---

## 附：一页速记

**搜索**
1. 三种系统都是「事实 → 投影」；投影必然滞后、必须可重建、必须可降级。
2. 倒排 = term dictionary + term index（FST）+ posting list（delta/跳表/roaring）；全文用倒排，数值/geo 用 BKD。
3. 不用 B+ 树的原因：要按词取集合、多词求交、前缀模糊、相关性排序。
4. BM25 默认 `k1=1.2`、`b=0.75`；分数不可跨查询比较，只用于排序。
5. 排序漏斗：召回（千~万）→ 粗排（百~千）→ 精排（十~百）→ 重排；召回漏了后面全白搭。
6. 写入：主分片 buffer + translog（默认 request 级 fsync）→ 副本 → ACK；1 秒后 refresh 可搜；阈值后 flush。
7. 深分页：`from+size` 上限 10000；改用 `search_after` + PIT + `_shard_doc`；scroll 只做离线导出。
8. mapping：显式 + strict；text/keyword 分工；聚合靠 doc_values；对象关联用 nested；字段名不可控用 flattened。
9. 一致性靠「发布后跳详情页 + 别名重建」；零结果分层降级；质量看 NDCG + A/B。

**LBS**
10. 先统一坐标系（WGS84/GCJ-02/BD-09）；Haversine 球面误差 ≤0.5%。
11. 「附近」= 空间索引粗筛 + 精确距离过滤 + 距离排序；索引只为「别全表算距离」。
12. GeoHash：交替二分 + Base32，前缀=邻近，必须查九宫格；6 位约 610m、7 位约 76m。
13. S2：6 面四叉树 30 层，64 位 CellId；Hilbert 只保证同层同面内局部邻近，面接缝要合并多区间；H3：六边形、16 级、邻居等距。
14. Redis GEO = ZSET + 52 位 geohash，`GEOSEARCH` 查 1+8 格；没有 GEODEL，用 ZREM。
15. 位置是易失数据：覆盖写 + TTL + 采样；100 万司机 5s 一报 ≈ 20 万写/s；按城市/geohash 分片。

**内容存储**
16. 对象存储是扁平 KV；S3 自 2020-12 起同区域 GET/PUT/LIST 强一致，但 bucket 配置与跨区域复制不是。
17. 预签名 URL 最长 7 天，是 bearer token；上传必须限定前缀 + 事后 HEAD 校验。
18. 大文件分片：5 MiB~5 GiB/片、最多 10000 片；断点续传靠 uploadId + part 列表 + ListParts 对账。
19. 秒传 = SHA-256 查重 + 引用计数；坑是共享对象误删、存在性泄露、跳过审核。
20. 元数据造出目录树；去重单位是内容，删除走「软删 → 计数归零 → 延迟物理删」；成本按标准/低频/归档分层。
21. 短链 = 发号 + Base62；7 位按 1 亿/天约 96 年、1000 万/天约 965 年（必须带假设）；302 + 不可枚举码 + 布隆/限流，统计异步。详见 [容量估算 §13.1](capacity-estimation-and-performance-baseline.md)。

**一句话**
> 搜索、LBS、内容存储的难点都不在「索引结构长什么样」，而在「投影落后多少你能接受、召回漏了什么你能兜住、存储贵在哪里你能分层」——把这三笔账算清楚，选 ES、Redis 还是 S3 只是执行细节。

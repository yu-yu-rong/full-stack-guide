# 分页、深分页与聚合：从 from/size 到 search_after + PIT 与分布式聚合

> 一句话概括：Elasticsearch 的分页不是数据库的 `OFFSET`——`from/size` 会让每个分片各取 `from+size` 条再归并，页码越深代价越线性；
> 能翻到深处的只有「带唯一 tiebreaker（官方建议）的 `search_after` + PIT」或「快照式 scroll」，而聚合结果的准确性取决于你能否接受 `terms`、`cardinality`、`percentiles` 的分布式近似。

预计阅读时间：大约 80 分钟

所属主题：[Elasticsearch 常见面试题总结](summary.md)

版本基线：Elasticsearch 9.5（2026-11-23 补丁 9.5.7），底层 Lucene 10.x（9.0 为 10.1）、JDK 21（9.0 自 2025-04 起）；`search_after + PIT` 自 7.10 起提供。本文示例统一基于 `orders`、`products` 两个示例索引结构；首次运行需先建索引与 mapping，否则会 `index_not_found`。ES|QL 的聚合能力见 [ES|QL 与新版本](esql-and-new-versions.md)，本文不重复。

---

## 0. 阅读路线

| 读者 | 建议阅读 | 关注点 |
| --- | --- | --- |
| 初级 / 刚接触 ES | 第 1、2、5 章，第 11 章的分面搜索与导出 | 为什么翻到 10000 条就报错、三种翻页怎么选、总数为什么是 `gte` |
| 中级 / 日常开发 | 全部，重点 1.2~1.4、3.1~3.4、6、7.4、8.2、11 | `from+size` 的分片代价、PIT 的作用、`post_filter` 只影响 hits、`terms` 计数为何不准 |
| 高级 / 准备面试 | 1.2~1.4、3.2~3.5、4.1~4.4、8.3、9.1~9.3、10.4 | 归并链路、tiebreaker 的必要性、`collect_mode`、HLL/TDigest 的误差来源、request cache 失效 |
| 选型 / 做搜索架构 | 2、4.5、5.4、8.4、10、11 | 用户翻页 vs 全量导出 vs 遍历的边界、大基数聚合、熔断与资源账本 |

目录：

1. `from/size` 的真相
2. 三种翻页方案对比
3. `search_after` 与 PIT
4. `scroll`：快照游标
5. `track_total_hits`：总数为什么停在 10000
6. `collapse`：按字段折叠
7. 聚合分类与执行顺序
8. `terms` 的分布式近似
9. 近似算法：HLL 与 TDigest
10. 性能与边界
11. 常见业务问题
12. 高频追问集
13. 参考资料
附：一页速记

---

## 1. `from/size` 的真相

### 1.1 结论：它不是游标，是「每片取够、全局再切」

**结论**：`from/size` 的语义是「跳过前 `from` 条、返回 `size` 条」，但执行方式不是跳过——**每个分片都要先收集 `from+size` 条候选，协调节点把它们全部归并排序，再切出目标区间**。所以翻第 1000 页和翻第 1 页，单次请求的代价相差三个数量级。

```mermaid
sequenceDiagram
    participant C as 协调节点
    participant P0 as 分片 P0
    participant P1 as 分片 P1
    C->>P0: query phase：from=9990, size=10
    C->>P1: query phase：from=9990, size=10
    P0-->>C: TopK 10000（_id + sort，不含 _source）
    P1-->>C: TopK 10000（_id + sort，不含 _source）
    C->>C: 归并 20000 条，切出第 9991~10000 条
    C->>P0: fetch phase：只取这 10 个 _id 的 _source
    C->>P1: fetch phase：只取这 10 个 _id 的 _source
```

**机制**（对应源码链路）：

1. 协调节点把请求改写成 `from=0, size=from+size` 下发到每个分片（`SearchService#parseSource` 负责解析并设置 `SearchContext` 的 from/size）。
2. 每个分片在 query phase 用**容量为 `from+size` 的优先队列**收集排序后的 TopK（`TopScoreDocCollector` 一类收集器），只回传 `_id`、`_score`、`sort` 值。
3. 协调节点在 `SearchPhaseController#reducedQueryPhase` 里做多路归并：把 `分片数 × (from+size)` 条候选合成一个有序序列，再取 `[from, from+size)` 这一段。
4. fetch phase 只对最终 `size` 条文档取 `_source`，这一步的代价与页码无关。

**边界/代价**：

| 成本项 | 量级 | 说明 |
| --- | --- | --- |
| 分片内存 | `O(from+size)` / 片 | 每片维护一个大小为 `from+size` 的堆 |
| 协调节点内存 | `O(shards × (from+size))` | 所有分片的候选同时进归并 |
| 网络 | `O(shards × (from+size))` | 回传的是轻量 hit，但条数相同 |
| CPU | 归并 `O(shards × (from+size) · log shards)` | 排序键比较，字段越多越贵 |

以 5 个主分片、`from=9990, size=10` 为例：协调节点要收 `5 × 10000 = 50000` 条候选，而用户只看到 10 条——**99.98% 的工作是丢弃**。

### 1.2 页码越深越慢的定量直觉

把「翻到第 `p` 页」写成公式（每页 `size` 条，`S` 个分片）：单次请求 ≈ `S × (p × size)`，翻完前 `p` 页累计 ≈ `S × size × p(p+1)/2`。

- 单页是**线性**增长；连续翻到第 `p` 页是**平方级**增长——这正是「用户一路往下翻，ES 越来越卡」的原因；
- 而 `search_after` 的累计代价是 `p × S × size`，只有线性。

这也是「深分页」在 ES 里比在 MySQL 里更危险的原因：MySQL 的 `LIMIT off,n` 慢在单机扫描，ES 的 `from/size` 慢在**每个分片都要维护深堆 + 协调节点全量归并**，还会放大到整个集群的堆压力。

### 1.3 `index.max_result_window` 默认 10000 的由来

**结论**：`index.max_result_window` 是索引级动态设置，默认 `10000`，限制的是**单次请求的 `from + size`**；超限直接报错，错误形如 `Result window is too large, from + size must be less than or equal to: [10000] but was [10010]`。

官方文档对它的解释只有一句，但把因果关系说透了：

> "The maximum value of `from + size` for searches to this index. Defaults to `10000`. Search requests take heap memory and time proportional to `from + size` and this limits that memory."

拆开看三层含义：

1. **它是保护阈值，不是技术上限**：Lucene 本身没有「只能翻一万条」的限制，10000 是 ES 早期拍下的经验值，用来防止一个 `from=1000000` 的请求把协调节点打挂。
2. **它按索引设置**：不同索引可以有不同窗口；工程上建议集群内统一，避免跨索引搜索时口径不一。
3. **它只约束 `from+size`**：不约束 `search_after`、`scroll`、聚合的桶数——后三者各有自己的限制（`search.max_buckets`、scroll 上下文数等）。

**边界**：还有一个容易混淆的 `index.max_inner_result_window`，默认 `100`，限制的是 `inner_hits` 与 `top_hits` 聚合里的 `from+size`，跟主分页无关。

### 1.4 为什么「调大它」是错误答案

这是面试里最能区分「用过」和「想过」的一问。调大 `max_result_window` 的问题不在「能不能调」，而在「调了之后成本曲线一点没变」：

| 调大的后果 | 机制 |
| --- | --- |
| 堆压力线性上升 | 每个分片的优先队列变成 `O(from+size)`，`from=100000` 时单请求就要在每片维护十万级堆 |
| 协调节点归并爆炸 | `shards × (from+size)` 条候选同时进内存，10 分片 × 10 万 = 100 万条 |
| 长尾延迟与 GC | 大对象存活时间短但体积大，容易触发 young GC 抖动，拖累同节点其他请求 |
| 仍不解决一致性 | 翻页期间 refresh 会让新文档进入结果、旧文档改变位置，出现重复或漏读（见 3.3） |
| 掩盖产品问题 | 「必须能跳到第 5000 页」往往意味着交互该改成筛选/排序/游标加载 |

**正确姿势**（按优先级）：

1. 用户翻页：限制最大页深（如前 100 页），或改成「加载更多」用 `search_after`；
2. 深分页遍历：`search_after + PIT`；
3. 全量导出/离线：`scroll` 或 PIT + `_shard_doc` 切片；
4. 大基数分组：`composite` 聚合分页，而不是把 `terms.size` 调到几万。

真正需要「随机跳页到很深」的业务极少；如果确有（如后台按 ID 定位），应该用业务主键做过滤条件，而不是靠 offset。

**实践**：把 `index.max_result_window` 当成「熔断线」而不是「性能参数」。浅页、必须随机跳页、结果集本来就只有几百条时，`from/size` 仍是正解；但线上要监控 `from` 的分布，超过 2000 的请求单独打点，产品侧把「第 N 页」换成「按销量/时间排序的前 N 条」，比任何调参都有效。

**追问**：`from` 不能为负；`size` 为 0 时只返回聚合与总数、不返回 hits——这是聚合请求的标准写法。

---

## 2. 三种翻页方案对比

### 2.1 横向对比表

| 维度 | `from/size` | `search_after + PIT` | `scroll` |
| --- | --- | --- | --- |
| 语义 | 随机访问第 N 页 | 有状态游标（记住上一页末尾的 sort 值） | 快照游标（服务端保存整个遍历上下文） |
| 能否跳页 | **能** | 不能，只能顺序往后 | 不能 |
| 稳定排序要求 | 建议唯一（否则同值顺序不稳） | **建议**全序（唯一 tiebreaker） | 内部快照，`_doc` 排序最快 |
| 单页成本 | `O(shards × (from+size))` | `O(shards × size)`（查询仍要执行） | `O(shards × size)` |
| 快照一致性 | 无，每次请求都是新视图 | PIT 提供（同一批 reader） | scroll context 提供 |
| 服务端状态 | 无 | PIT 上下文（`keep_alive`） | scroll 上下文（`keep_alive`，默认上限 500 个） |
| 主要失效条件 | `from+size > max_result_window` | PIT 过期、排序值类型不匹配 | `keep_alive` 到期、上下文泄漏、超过 `search.max_open_scroll_context` |
| 能否并行 | 天然可并行 | 天然可并行（每页独立请求） | 需 sliced scroll |
| 典型用途 | 浅页、后台筛选、随机跳页 | 深分页、信息流、导出、遍历 | 全量导出、reindex、离线批处理 |

### 2.2 决策树

```mermaid
flowchart TD
    A["需要翻页/遍历"] --> B{"需要随机跳到第 N 页？"}
    B -- 是 --> C{"from+size 是否可控（几千以内）？"}
    C -- 是 --> D["from/size"]
    C -- 否 --> E["产品改造：限制页深 / 换筛选 / 改加载更多"]
    B -- 否 --> F{"在线用户交互，还是离线批量？"}
    F -- 在线 --> G{"需要一致快照？"}
    G -- 是 --> H["search_after + PIT"]
    G -- 否 --> I["search_after（自备唯一 tiebreaker）"]
    F -- 离线 --> J{"数据量/耗时？"}
    J -- 中等，可断点续传 --> H
    J -- 超大，追求吞吐 --> K["scroll（或 PIT + slice）"]
```

选型看三点：**交互形态**（有页码 → `from/size`；无限滚动 → `search_after`；后台导出 → `scroll`）、**一致性要求**（对账必须用快照，否则翻页期间的写入会重复/漏行）、**资源模型**（在线怕长上下文，离线怕往返次数）。

---

## 3. `search_after` 与 PIT

### 3.1 机制：把「偏移量」换成「上一页的排序值」

**结论**：`search_after` 不传 `from`，而是传**上一页最后一条文档的完整 sort 值数组**；每个分片据此在有序序列上定位起点，只收集 `size` 条。它没有服务端的「游标位置」，请求本身是无状态的（PIT 只负责固定视图）。

```json
GET /orders/_search
{ "size": 20, "sort": [{ "created_at": "desc" }, { "order_id": "asc" }],
  "search_after": ["2026-11-20T10:00:00.000Z", "A202611200001"] }
```

**机制细节**：

- 官方建议排序为**全序**：`created_at desc, order_id asc` 里 `order_id` 是 tiebreaker，保证同一时间戳内也有确定顺序；
- 每个分片仍然要执行 query（过滤出匹配文档），但只需要维护大小为 `size` 的堆，从 `search_after` 位置之后开始收集——**省掉的是「收集并归并前 from 条」，不是「不执行查询」**；
- 协调节点归并 `shards × size` 条，取前 `size` 条，比 `from/size` 少了一个数量级的候选；
- 响应里每条 hit 都带 `sort` 数组，下一页直接取最后一条的 `sort`。

**边界/代价**：

- `from` 必须为 `0` 或 `-1`（默认 0），传正数会报错；
- 每页仍要跑一遍 query，深翻 1000 页就是 1000 次查询——CPU 成本不低，但内存可控、可并行、可重试；
- 排序值类型必须与索引映射一致；跨 `date` / `date_nanos` 索引时要显式指定 `format` 与 `numeric_type`，否则 `search_after` 解析错位；
- 一旦排序值重复且没有 tiebreaker，翻页会**漏读或重复**（见 3.2）。

### 3.2 为什么官方建议唯一 tiebreaker

假设只按 `created_at desc` 排序，有三条文档时间戳相同：

```text
doc A: 10:00:00
doc B: 10:00:00
doc C: 10:00:00
```

第一页 `size=2` 可能返回 A、B，`search_after=[10:00:00]` 的下一页会从「第一个严格小于 10:00:00」的位置开始——C 被跳过；如果分片间顺序不同，也可能 B 再出现一次。**同值排序在分布式归并下没有稳定顺序**，因为每个分片的 Lucene 内部 doc id 不同。

三种 tiebreaker 的取舍：

| tiebreaker | 唯一性 | 代价 | 适用 |
| --- | --- | --- | --- |
| `_shard_doc` | 唯一（分片序号 + Lucene doc id） | 零额外字段，PIT 内稳定 | **首选**，PIT 搜索自动附加 |
| 业务唯一键（`order_id`） | 唯一 | 需要 keyword/numeric 字段与索引 | 跨 PIT 续传、结果要可复现 |
| `_id` | 唯一 | 排序/聚合需要 fielddata，官方不推荐 | 不推荐 |
| `_doc` | 不保证跨请求稳定 | 最便宜 | 只用于 scroll/一次性遍历 |

`_shard_doc` 的定义（官方口径）：**分片在 PIT 中的序号 + Lucene 内部 doc id**，对每个文档唯一，且在同一个 PIT 内保持不变。这也是「PIT 搜索会自动在 sort 末尾补一个 `_shard_doc`」的原因——你甚至不需要显式写。

```json
GET /_search
{
  "size": 100,
  "pit": { "id": "<pit_id>", "keep_alive": "1m" },
  "sort": [{ "@timestamp": "asc" }, { "_shard_doc": "desc" }],
  "track_total_hits": false
}
```

**性能提示**（官方明确）：当排序是 `_shard_doc` 且不统计总数时，`search_after` 有专门优化，是「遍历全部文档」最快的方式——因为它可以按 doc id 顺序直接推进，而不是维护排序堆。

### 3.3 PIT 解决什么：固定索引视图

**结论**：PIT（Point In Time）在打开时对一组分片做一次「reader 快照」，后续所有搜索都基于同一批 Lucene segment。它解决的是**翻页期间 refresh/merge 导致的结果漂移**，而不是「读到最新数据」。

没有 PIT 时会发生什么：

```mermaid
sequenceDiagram
    participant App
    participant ES
    App->>ES: 第 1 页：sort by created_at desc
    Note over ES: refresh 发生，新文档 X 写入并可见
    ES-->>App: 第 1 页（10 条）
    App->>ES: 第 2 页：search_after=第 1 页末尾
    Note over ES: X 排在更前面，但已错过第 1 页
    ES-->>App: 第 2 页（X 永远不会出现 → 漏读）
```

- **新文档**：在两次请求之间 refresh，排序靠前的新文档会「插队」，但已经翻过的页不会重来 → 漏读；
- **更新/删除**：文档位置变化或消失 → 重复或漏读；
- **merge**：段合并会改变内部 doc id，`_shard_doc` 在没有 PIT 时并不稳定。

有了 PIT：

- 打开 PIT 时确定参与的分片与 segment 视图；
- 期间的新写入**不可见**（写入本身不被阻止，只是不会进入这个 PIT）；
- 已删除的文档在 PIT 内仍然可见（Lucene 的删除是标记，segment 未被回收）；
- `_shard_doc` 在 PIT 内稳定，可以作为 tiebreaker。

**边界/代价**：

- PIT 会**阻止旧 segment 被合并删除**，长期持有会让磁盘占用上涨；
- 每个 PIT 占一个 search context，受节点 search context 与堆资源约束；
- PIT 不是备份：它只固定「当前节点上的 reader」，节点重启/分片迁移后 PIT 失效；
- PIT id 里编码了节点与 reader 信息，必须在同一集群内使用，不能跨集群复制。

### 3.4 `keep_alive` 与资源释放

**结论**：PIT 是「租约」模型——打开时给 `keep_alive`，之后每次搜索可以带新的 `keep_alive` 续期；到期未续则自动释放。用完必须显式删除。

```console
POST /orders/_pit?keep_alive=1m
# 响应：{ "id": "46ToAwMDaWR5BXV1aWQyKwZub2RlXzM..." }

DELETE /_pit
{ "id": "46ToAwMDaWR5BXV1aWQyKwZub2RlXzM..." }
```

实践规则：

| 规则 | 原因 |
| --- | --- |
| `keep_alive` 只覆盖「两批之间」的间隔，不覆盖整个遍历 | 官方口径：不需要长到处理完全部数据，只需长到处理完上一批 |
| 每次搜索都续期 | 长遍历里单批可能很慢，靠续期滚动窗口 |
| `try/finally` 里 `DELETE /_pit` | 异常退出不删，PIT 会一直占着 segment 直到过期 |
| 监控打开中的 PIT 数 | 泄漏通常来自「翻页中途抛异常」或「客户端超时未清理」 |
| 导出任务用短 `keep_alive` + 频繁续期 | 降低节点故障后的残留时间 |

### 3.5 PIT 与 alias / 索引视图的关系

这是容易答错的一问，关键在「什么时候解析」。

| 问题 | 答案 |
| --- | --- |
| PIT 打开时传 alias，之后 alias 指向新索引，PIT 会跟着变吗？ | **不会**。PIT 在打开时把 alias 解析成具体的索引与分片，之后 alias 切换、rollover 都不影响已打开的 PIT |
| PIT 打开后新创建的索引会被搜到吗？ | 不会。PIT 的分片集合在打开时固定 |
| 能否同时用 PIT 和索引名？ | 不能。用 PIT 的搜索请求路径里不能再写索引（`GET /_search`） |
| PIT 能替代 alias 做灰度吗？ | 不能。alias 管「读写指向」，PIT 管「一次遍历的视图一致性」 |
| rollover 期间用 PIT 导出安全吗？ | 安全，导出的是 rollover 前的视图；但旧索引在 PIT 释放前不能被删除 |

一句话：**alias 是「当前指向谁」，PIT 是「这次遍历看哪一份」**。二者正交。

### 3.6 完整 Dev Tools 示例

```console
# 1) 打开 PIT
POST /orders/_pit?keep_alive=2m

# 2) 第一页（路径是 /_search，不带索引）
GET /_search
{ "size": 100, "pit": { "id": "<pit_id>", "keep_alive": "2m" },
  "query": { "range": { "created_at": { "gte": "2026-11-01" } } },
  "sort": [{ "created_at": "asc" }, { "_shard_doc": "asc" }], "track_total_hits": false }

# 3) 下一页：取上页最后一条的 sort 数组
GET /_search
{ "size": 100, "pit": { "id": "<pit_id>", "keep_alive": "2m" },
  "query": { "range": { "created_at": { "gte": "2026-11-01" } } },
  "sort": [{ "created_at": "asc" }, { "_shard_doc": "asc" }],
  "search_after": ["2026-11-20T10:00:00.000Z", 4294967298], "track_total_hits": false }

# 4) 结束
DELETE /_pit
{ "id": "<pit_id>" }
```

**边界**：`query` 与 `sort` 必须**逐字不变**（官方明确要求），只有 `search_after` 与 `pit.id` 推进；改排序会让游标语义失效。

### 3.7 `search_after` 的限制清单

| 限制 | 说明 |
| --- | --- |
| `from` 只能 0 或 -1 | 不能与偏移量混用 |
| 不能跳页 | 没有「第 N 页」概念，只能顺序推进 |
| 排序建议全序 | 否则静默漏读/重复；优先 `_shard_doc` |
| 与 `collapse` 同用受限 | 只能在「排序字段 = 折叠字段」时使用，且不允许次级排序 |
| 排序值类型要对齐 | 跨 date/date_nanos 要指定 `format`、`numeric_type` |

---

## 4. `scroll`：快照游标

### 4.1 机制与快照语义

**结论**：`scroll` 在首次搜索时创建一个**服务端搜索上下文**，把每个分片的 reader 固定成一个快照；之后每次 `POST /_search/scroll` 只是让每个分片从自己的游标继续吐下一批。官方定义就是「snapshot in time」。

```json
POST /orders/_search?scroll=1m
{ "size": 1000, "query": { "range": { "created_at": { "gte": "2026-01-01" } } }, "sort": ["_doc"] }

POST /_search/scroll
{ "scroll": "1m", "scroll_id": "DXF1ZXJ5QW5kRmV0Y2gBAAAAAAAAAD4WYm9laVYtZndUQlNsdDcwakFMNjU1QQ==" }
```

关键语义（官方口径）：

- 返回结果反映**初始搜索时刻**的索引状态；之后的 index/update/delete 只影响后续的新搜索；
- `scroll` 参数是「上下文存活时间」，不需要覆盖整个遍历，只需覆盖「处理完上一批」；
- 每次 scroll 请求都会重置过期时间；**不传 `scroll` 参数的那次请求会顺便释放上下文**；
- 只有**首次**响应包含聚合结果，后续批次只有 hits。

### 4.2 `size` 是「每分片」条数

**结论**：scroll 的 `size` 不是「每批总数」，而是**每个分片**返回的条数上限；所以单批最多 `size × 主分片数` 条，实际可能略少（某分片先耗尽）。

机制：每个分片的 search context 各自维护一个「按 `_doc` 或排序键」的游标，`size` 是它一次吐出的条数。这一「每分片」语义是机制推论（按分片 search context 行为推导），官方未逐字写明，接入前请用多分片索引实测单批条数。因此：

- 5 个分片、`size=1000` → 单批最多约 5000 条；
- 想要「单批 1000 条」的稳定语义，要按分片数折算 `size`；
- `size` 太小 → 往返次数多；太大 → 单次响应大、协调节点内存高。常见取值 1000~5000。

**边界**：scroll 的 `size` 不受 `index.max_result_window` 约束（没有 `from`）。

### 4.3 `clear_scroll` 与上下文上限

| 动作 | 写法 | 说明 |
| --- | --- | --- |
| 清理单个 | `DELETE /_search/scroll` + `{"scroll_id": "..."}` | 最常用 |
| 批量清理 | `scroll_id` 传数组 | 一次清多个 |
| 全清 | `DELETE /_search/scroll/_all` | 慎用，会清掉别人的 |
| 自动过期 | 超过 `scroll` 时间 | 到期自动释放 |

- 默认最多 **500** 个打开的 scroll 上下文（`search.max_open_scroll_context`），超了会拒绝新 scroll；
- 上下文持有 segment 引用，**会阻止 merge 回收旧段**，长任务期间磁盘可能上涨；
- 客户端超时/进程崩溃是泄漏主因——务必在 `finally` 里 clear。

### 4.4 为什么不适合实时用户翻页

| 问题 | 说明 |
| --- | --- |
| 快照不新鲜 | 用户翻页期望看到刚发布的商品，scroll 看不到 |
| 只能顺序 | 没有「跳到第 5 页」；分页控件无法实现 |
| 状态在服务端 | 每个用户一个上下文，500 的上限很快被打满；扩容/重启会丢 |
| 不能与 collapse 同用 | 商品去重场景直接出局 |
| 聚合只在首批 | 后续页拿不到 facet 计数 |
| 资源滞留 | 用户关掉页面但没 clear，上下文白占 |

### 4.5 为什么 7.x 之后推荐 `search_after` + PIT

官方在分页文档里写得很直接：

> "We no longer recommend using the scroll API for deep pagination. If you need to preserve the index state while paging through more than 10,000 hits, use the `search_after` parameter with a point in time (PIT)."

原因可以归纳为四点：

1. **无状态、可重试**：每页是独立请求，失败重发即可；scroll 的 `_scroll_id` 可能变化、上下文可能丢；
2. **可并行/可分片**：search_after 天然可以多线程拉不同区间；scroll 需要 sliced scroll，且 slice 数固定、易倾斜；
3. **资源可控**：PIT 只固定 reader，不保存「游标堆」；用完即删；
4. **`_shard_doc` 优化**：PIT + `_shard_doc` + 不统计总数时，遍历是专门优化过的路径，吞吐不输 scroll。

**scroll 仍然适合**：一次性 reindex、离线导出、对数仓灌数——这些场景不在乎新鲜度，追求「一次上下文、连续吞吐」，且能接受上下文上限。

---

## 5. `track_total_hits`：总数为什么停在 10000

### 5.1 默认行为与 `relation`

**结论**：`track_total_hits` 默认 `10000`——精确统计到 1 万条就停；响应里 `hits.total` 是一个对象：

```json
{ "hits": { "total": { "value": 10000, "relation": "gte" } } }
```

- `relation: "eq"`：`value` 是精确总数；
- `relation: "gte"`：`value` 是下界（「至少这么多」）；
- 只有精确统计（`true`，或不小于命中数的整数）时，`relation` 才会是 `eq`；默认 10000 且命中超过它时是 `gte`。

这个默认值与 `index.max_result_window` 的 10000 **是两个独立的东西**：前者限制「统计多少个」，后者限制「能翻到多深」。把 `max_result_window` 调大，不会让 `hits.total` 变准；反之亦然。

### 5.2 `true` 的代价

**结论**：精确总数要求**访问所有匹配文档**，无法提前终止。命中文档按分片切分，成本约为「各分片命中数累加 + 每分片固定开销」，且会拖慢首字节时间。

| 取值 | 行为 | 代价 |
| --- | --- | --- |
| `10000`（默认） | 统计到 10000 就停止精确计数 | 低；结果可能是 `gte` |
| `true` | 精确统计全部命中 | 高；大结果集时可能翻倍耗时 |
| `false` | 完全不统计 | 最低；`hits.total` 不返回 |
| 整数 `N` | 精确统计到 N | 介于两者之间 |

注意：**聚合不受 `track_total_hits` 影响**——`terms`、`date_histogram` 仍然会看到所有匹配文档；这个参数只控制 `hits.total` 的统计深度（以及某些 top hits 收集路径的优化）。

### 5.3 `_count` API 的替代

如果页面只需要「共 N 条」而不需要 hits，用 `_count`：

```json
GET /orders/_count
{ "query": { "term": { "status": "paid" } } }
```

- 返回 `{"count": 123456, "shards": {...}}`，**精确、无 10000 上限**；
- 不走 fetch、不排序、不收集 hits，比 `track_total_hits: true` 的 `_search` 轻；
- 但仍然是「访问所有匹配」的量级，超大数据集依然慢；高并发下建议加缓存或改用近似计数。

### 5.4 工程建议

| 场景 | 建议 |
| --- | --- |
| 前台列表「共 xx 条」 | 默认 10000 + 前端显示「1 万+」，或单独异步 `_count` |
| 后台精确对账 | `_count` 或 `track_total_hits: true`，并接受延迟 |
| 导出/遍历 | `track_total_hits: false`，不要总数 |
| 聚合报表 | `size: 0` + 默认 `track_total_hits`，总数不是重点 |
| 分页控件算页数 | 必须看 `relation`：`gte` 时不能算总页数，只能显示「下一页」 |

---

## 6. `collapse`：按字段折叠

### 6.1 机制：每组只留排序最靠前的一条

**结论**：`collapse` 按指定字段的值分组，**每组只返回排序最靠前的那条文档**；它作用在 top hits 上，**不影响聚合**。

```json
GET /products/_search
{ "query": { "match": { "title": "手机" } },
  "collapse": { "field": "spu_id",
    "inner_hits": { "name": "variants", "size": 3, "sort": [{ "price": "asc" }] } },
  "sort": [{ "sales": "desc" }] }
```

- `collapse.field` 必须是**单值** `keyword` 或 `numeric` 且开启 `doc_values`；
- 折叠后的代表文档由 `sort` 决定（上例是销量最高的 SKU）；
- `inner_hits` 把同组的其它文档带出来（上例是价格最低的 3 个变体）；
- `hits.total` 仍然是**折叠前的匹配总数**，不是组数——「有多少个不同 SPU」这个数字它不告诉你。

### 6.2 `inner_hits` 的成本

`inner_hits` 不是免费的：**每个折叠组、每个 inner_hits 定义，都会额外发一次查询**。官方原话是「an additional query for each `inner_hit` request for each collapsed hit returned」。

| 参数 | 作用 | 建议 |
| --- | --- | --- |
| `size` | 每组取几条 | 只取展示需要的（3~5） |
| `sort` | 组内排序 | 与业务一致，避免全量取回再排 |
| `max_concurrent_group_searches` | 并发组查询数 | 默认按数据节点数与搜索线程池推导；组多时调低防打爆 |
| `name` | 多个 inner_hits 时区分结果 | 需要多视图时使用 |

经验：20 个折叠组 × 每组 1 个 inner_hits = 20 次额外查询，延迟可能翻几倍；如果只是为了「每组取 1 条」，不需要 inner_hits。

### 6.3 与「去重聚合」的区别

很多人用 `terms` + `top_hits` 做去重，它和 `collapse` 是两种东西：

| 维度 | `collapse` | `terms` + `top_hits` |
| --- | --- | --- |
| 输出形态 | 正常的 hits 列表（可分页、可排序） | 聚合桶，桶里嵌 hits |
| 组数 | 受 `size` 限制，**组总数不可知** | 桶数可知（受 `max_buckets` 限制） |
| 分页 | `from/size`（浅页）、`search_after`（受限） | `composite` 分页，或 terms 的 `size` |
| 聚合 | 不影响其它 aggs | 本身就是 agg，可继续嵌套 metric |
| 代表文档选择 | 由全局 `sort` 决定 | 由 `top_hits.sort` 决定 |
| 典型场景 | 商品列表按 SPU 去重展示 | 报表「每个类目 Top 3」 |
| 成本 | inner_hits 有额外查询 | 一次聚合，`top_hits` 有 fetch 成本 |

**边界（官方限制）**：

- `collapse` **不能与 `scroll` 同用**；
- 与 `search_after` 同用时，**只能在「排序字段 = 折叠字段」**，且**不允许次级排序**；
- 折叠字段必须是单值；多值字段会报错；
- 二级折叠（collapse 里再 collapse）不允许 `inner_hits`；
- 用 `sort` 排序字段时默认不计算 `_score`，需要分数要加 `"track_scores": true`；
- `rescorer` 不会作用到 `inner_hits`。

**一个需要实测的细节**：折叠在分片本地先执行、协调节点再按 key 归并；同一个 key 若在多个分片都有文档，归并后的组数可能少于 `size`。需要「精确 N 组」时，优先用 `terms` + `top_hits` 或 `composite`，不要依赖 collapse 的条数。

---

## 7. 聚合分类与执行顺序

### 7.1 三类聚合一览

| 类别 | 作用 | 代表 | 输出 |
| --- | --- | --- | --- |
| metric（指标） | 对文档的数值字段算一个数 | `avg`、`sum`、`min`、`max`、`stats`、`percentiles`、`cardinality`、`value_count` | 单个值或一组值 |
| bucket（桶） | 按条件把文档分堆 | `terms`、`date_histogram`、`histogram`、`range`、`date_range`、`filter`、`filters`、`nested`、`reverse_nested`、`geohash_grid`、`composite` | 多个桶，桶内可再嵌套 |
| pipeline（管道） | 对「其它聚合的输出」再做计算 | `derivative`、`cumulative_sum`、`moving_fn`、`bucket_script`、`bucket_selector`、`bucket_sort`、`avg_bucket`、`stats_bucket` | 基于兄弟/父聚合的结果 |

### 7.2 metric 速查

| 聚合 | 语义 | 备注 |
| --- | --- | --- |
| `avg` / `sum` / `min` / `max` | 均值/求和/极值 | 可对字段或脚本；缺失值默认忽略 |
| `stats` | count/min/max/avg/sum 一次返回 | 常用作概览 |
| `extended_stats` | 再加方差、标准差、偏度、峰度 | 方差是总体方差口径 |
| `value_count` | 非空值个数 | 不是去重计数 |
| `cardinality` | 去重计数（近似） | HLL++，见 9.1 |
| `percentiles` | 分位数（近似） | TDigest，见 9.2 |
| `percentile_ranks` | 给定值处于第几百分位 | 与 percentiles 互逆 |
| `top_hits` | 桶内取 TopN 文档 | 带 fetch 成本，见 6.3 |
| `scripted_metric` | 自定义 map/reduce 脚本 | 灵活但慢，慎用 |

### 7.3 bucket 速查

| 聚合 | 分桶依据 | 关键参数 | 典型用途 |
| --- | --- | --- | --- |
| `terms` | 字段每个值一个桶 | `size`、`shard_size`、`order`、`min_doc_count` | 类目分布、Top-N |
| `date_histogram` | 时间区间 | `calendar_interval` / `fixed_interval`、`time_zone`、`min_doc_count` | 日报、趋势 |
| `histogram` | 数值区间 | `interval`、`offset`、`min_doc_count` | 价格带、延迟分布 |
| `range` | 手工区间 | `ranges`、`keyed` | 自定义分段 |
| `date_range` | 手工日期区间 | `ranges`、`format` | 最近 7/30/90 天 |
| `filter` | 单个过滤条件 | `filter` | 单个子集的指标 |
| `filters` | 多个命名过滤条件 | `filters`、`other_bucket` | 多口径对比 |
| `nested` | 进入 nested 文档 | `path` | 嵌套属性聚合 |
| `reverse_nested` | 从 nested 回到父文档 | `path`（多层嵌套时） | 按父文档字段再分组 |
| `geohash_grid` | 地理网格 | `precision` | 地图聚合（官方推荐优先用 `geotile_grid`） |
| `composite` | 多字段组合、可分页 | `sources`、`size`、`after` | 大基数全量分组 |
| `sampler` / `diversified_sampler` | 采样后聚合 | `shard_size`、`max_docs_per_value` | 大数据集探索性分析 |
| `rare_terms` | 低频词 | `max_doc_count` | 长尾异常值 |

### 7.4 执行顺序：query → aggs → post_filter

**结论**：`query` 先过滤文档，聚合在**过滤后的文档集**上计算；`post_filter` 在聚合**之后**才作用于 hits，所以它不会改变聚合结果。

```mermaid
flowchart LR
    A["全部文档"] --> B["query（含 bool filter）"]
    B --> C["匹配文档集"]
    C --> D["各分片计算聚合（局部桶 + 局部 metric）"]
    C --> E["收集 top hits"]
    D --> F["协调节点归并聚合"]
    E --> G["post_filter：只过滤 hits"]
    F --> H["aggs 结果（不受 post_filter 影响）"]
    G --> I["hits 结果"]
```

三段式的关键差别：

| 位置 | 影响 hits | 影响 aggs | 能否走 filter cache | 用途 |
| --- | --- | --- | --- | --- |
| `query` | 是 | 是 | 是（filter 上下文） | 主过滤条件 |
| `post_filter` | 是 | **否** | 部分 | 分面搜索里「当前选中的 facet」 |
| 聚合内的 `filter` | 否 | 只影响该子聚合 | 是 | 计算某个子集的指标 |

**`post_filter` 的经典用法**（分面搜索）：把所有「其它筛选」放进 `query`，把「当前 facet 的选择」放进 `post_filter`，这样 facet 列表仍然显示「如果选别的品牌会有多少」。

```json
GET /products/_search
{ "size": 20, "query": { "match": { "title": "手机" } },
  "post_filter": { "term": { "brand": "apple" } },
  "aggs": { "brands": { "terms": { "field": "brand", "size": 20 } },
    "selected": { "filter": { "term": { "brand": "apple" } },
      "aggs": { "avg_price": { "avg": { "field": "price" } } } } } }
```

- `brands` 桶统计的是「标题匹配手机」的全部品牌（不受 `brand=apple` 限制）→ facet 计数正确；
- `hits` 只返回 Apple 的商品；
- `selected.avg_price` 只算 Apple 的均价。

**注意**：`post_filter` 会让 `hits.total` 变成「过滤后的数量」，而聚合桶里的 `doc_count` 是「过滤前」——两个数字对不上是正常的，不是 bug。

### 7.5 pipeline 聚合：在协调节点上算

**结论**：pipeline 聚合**不在分片执行**，而是在协调节点拿到各分片的聚合结果之后，对「桶序列」再做一次计算；它必须通过 `buckets_path` 引用兄弟或父聚合。

```json
GET /orders/_search
{ "size": 0, "aggs": { "daily": {
  "date_histogram": { "field": "created_at", "calendar_interval": "1d", "time_zone": "+08:00" },
  "aggs": { "revenue": { "sum": { "field": "amount" } },
    "delta": { "derivative": { "buckets_path": "revenue" } },
    "cum": { "cumulative_sum": { "buckets_path": "revenue" } } } } } }
```

| pipeline | 作用 | 典型坑 |
| --- | --- | --- |
| `derivative` | 相邻桶差分 | 第一个桶没有前值，结果为空；`gap_policy` 处理空桶 |
| `cumulative_sum` | 累计和 | 依赖桶顺序（`date_histogram` 默认按 key 升序） |
| `moving_fn` | 滑动窗口自定义函数 | 实验性；`moving_avg` 已在 8.0 移除 |
| `bucket_script` | 用多个桶的值算表达式 | 除零要 `bucket_selector` 先过滤 |
| `bucket_selector` | 按表达式过滤桶 | 过滤发生在聚合之后，不能减少分片计算量 |
| `bucket_sort` | 桶排序/截断 | 大桶数时在协调节点排序，内存高 |
| `avg_bucket` / `sum_bucket` / `stats_bucket` | 对桶序列再做统计 | 只作用于同级桶 |

**边界**：pipeline 的计算发生在协调节点，桶数越多、协调节点越吃力；`bucket_sort` 截断能减少返回体积，但**不能减少分片侧的计算**。另外，`buckets_path` 的语法（`agg>child`、`_count`）写错时报错信息不直观，调试时先用 `size: 1` 验证结构。

---

## 8. `terms` 的分布式近似

### 8.1 两阶段归并：为什么 `doc_count` 会偏小

**结论**：`terms` 聚合是「各分片先选本地 Top N，协调节点再合并」，不是「把所有 term 的全量计数汇总」。一个 term 如果在某个分片排不进本地 Top `shard_size`，它在那个分片上的文档就被丢掉，最终 `doc_count` 只会偏小、不会偏大。

```mermaid
sequenceDiagram
    participant C as 协调节点
    participant P0 as 分片 P0
    participant P1 as 分片 P1
    C->>P0: terms(field=brand, size=10)
    C->>P1: terms(field=brand, size=10)
    P0-->>C: 本地 Top 25（size*1.5+10）
    P1-->>C: 本地 Top 25
    C->>C: 按 term 求和，取全局 Top 10
    Note over C: 某 term 在 P1 排第 30 → P1 的计数丢失 → doc_count 偏小
```

偏差的三种来源：

1. **分片间分布不均**：某个 term 在 A 分片很多、在 B 分片很少，B 分片不会把它送上来；
2. **`shard_size` 太小**：本地候选集不足；
3. **`min_doc_count` / `shard_min_doc_count` 过滤**：本就被主动丢弃。

### 8.2 `shard_size` 的默认公式与误差上界

**结论**：`shard_size` 默认 `size * 1.5 + 10`；`shard_size` 不能小于 `size`（小于时 ES 会强制改成 `size`）。响应里两个字段告诉你误差：

- `doc_count_error_upper_bound`：`doc_count` 的误差上界，等于「各分片上未进入 `shard_size` 的最大桶的大小之和」；按 `_count` 降序时可计算，按 term 值排序时误差为 0，按子聚合或 `_count` 升序时无法确定、返回 `-1`；
- `sum_other_doc_count`：没有进入全局 Top `size` 的文档数；大于 0 说明有桶被丢弃。

```json
GET /orders/_search
{ "size": 0, "aggs": { "brands": {
  "terms": { "field": "brand", "size": 10, "shard_size": 25, "show_term_doc_count_error": true } } } }
```

响应片段（结构示意）：

```json
{ "aggregations": { "brands": {
  "doc_count_error_upper_bound": 37,
  "sum_other_doc_count": 1204,
  "buckets": [ { "key": "apple", "doc_count": 9821 }, { "key": "huawei", "doc_count": 8730 } ]
} } }
```

读法：

- `doc_count_error_upper_bound: 37` 表示某个桶的计数最多可能少了 37 条（不是「总数误差 37」）；
- `sum_other_doc_count: 1204` 表示 Top 10 之外还有 1204 条文档；
- **排序正确、计数可能错**：按 `_count` 降序时，Top N 的「谁入选」通常是稳的，但每个桶的数字可能偏小。

**调参取舍**：

| 做法 | 效果 | 代价 |
| --- | --- | --- |
| 调大 `shard_size` | 提高计数准确性 | 每个分片多算、多传；协调节点内存上升 |
| 调大 `size` | 返回更多桶 | 比调 `shard_size` 贵得多（全局桶数上升） |
| 两者都调大 | 接近精确 | 逼近 `search.max_buckets` 熔断 |
| 改用 `composite` | 精确、可分页 | 需要多次请求，不能按 `_count` 排序 |

官方给的优先级很明确：**优先加 `shard_size`，而不是加 `size`**。

### 8.3 `collect_mode`：`breadth_first` vs `depth_first`

**结论**：`collect_mode` 决定「先收集文档再算子聚合」还是「边收集边算子聚合」。

| 模式 | 机制 | 内存 | 适用 |
| --- | --- | --- | --- |
| `breadth_first`（默认启发式） | 先算出每个桶的文档集合（bitset），再回放给子聚合 | 与匹配文档数线性相关 | 高基数、子聚合多 |
| `depth_first` | 每收集一条文档，就地更新所有子聚合 | 低 | 低基数（桶数 < `size`） |

默认规则（官方口径）：**基数大于 `size` 或基数未知时用 `breadth_first`**，否则用 `depth_first`。可以显式覆盖：

```json
{ "terms": { "field": "brand", "size": 10, "collect_mode": "breadth_first" } }
```

**边界**：`breadth_first` 的内存开销「与匹配文档数线性相关」（官方原话），在大结果集 + 多子聚合时可能很吃堆；`depth_first` 省内存但会重复计算子聚合。不要盲目设 `depth_first`——它是给低基数场景的。

### 8.4 大基数用 `composite`，不要调大 `size`

**结论**：需要「遍历所有分组」时，`terms.size` 再大也只是「一次请求的 Top N」；正确做法是 `composite` 聚合分页——它按组合键排序、用 `after` 翻页，结果**确定且无 `doc_count_error`**。

```json
GET /orders/_search
{ "size": 0, "aggs": { "pages": {
  "composite": { "size": 1000, "sources": [
    { "region": { "terms": { "field": "region" } } },
    { "day": { "date_histogram": { "field": "created_at", "calendar_interval": "1d" } } } ] },
  "aggs": { "revenue": { "sum": { "field": "amount" } } } } } }
```

下一页把响应里的 `after_key` 原样塞进 `after`（`sources` 保持不变）：

```json
{ "composite": { "after": { "region": "east", "day": 1793491200000 } } }
```

| 特性 | `terms` | `composite` |
| --- | --- | --- |
| 能否取全量分组 | 不能（Top N） | 能（分页遍历） |
| 计数准确性 | 近似 | 每页内精确 |
| 排序 | 可按 `_count` / 子聚合 | 只能按 key（源顺序） |
| 分页 | 无 | `after` 游标 |
| 适用 | Top-N 报表、facet | 全量导出、对账、大基数组合 |

`composite` 的 `size` 是「每页桶数」，默认 10；它只能按组合键排序，不支持按子聚合排序，也不支持 `min_doc_count` 这类桶过滤——这些限制换来的是「可遍历 + 确定性」。

---

## 9. 近似算法：HLL 与 TDigest

### 9.1 `cardinality`：HyperLogLog++

**结论**：`cardinality` 用 HyperLogLog++ 做去重计数，**固定内存、可合并、结果是近似值**；精度由 `precision_threshold` 控制。

| 参数 | 值 | 说明 |
| --- | --- | --- |
| `precision_threshold` 默认 | **3000** | 低于它的基数通常较准（官方措辞是 accurate，不是 exact） |
| `precision_threshold` 上限 | **40000** | 超过按 40000 处理 |
| 内存 | 约 `c × 8` 字节 | `c` 为阈值；与真实基数无关 |
| 误差 | 低个位数百分比 | 官方示例：阈值 100 时，百万级计数误差 1~6% |

机制要点：

- 对每个值做哈希，用哈希的「前导零个数」估计基数，寄存器数量由精度决定；
- **分片各自建 HLL，协调节点合并**——合并也是近似的，且 `precision_threshold` 是**每个分片**的开销，总内存约 `分片数 × c × 8`；
- 低基数时用线性计数（linear counting），所以「小数据准、大数据近似」；同一数据多次查询也可能略有波动（哈希分布、合并顺序）。

**边界**：`cardinality` 不能用于「需要精确对账」的场景；要精确去重，只能 `composite` 遍历所有 key 再计数，或把去重放到应用层/数仓。另外，`cardinality` 对 `text` 字段需要 fielddata（见 10.1）。

```json
{ "aggs": { "uv": { "cardinality": { "field": "user_id", "precision_threshold": 3000 } } } }
```

### 9.2 `percentiles`：TDigest

**结论**：`percentiles` 用 TDigest 近似分位数，**压缩参数 `compression` 默认 100**，节点数上限 `20 × compression`；精度与内存、数据分布都相关，且结果**非确定性**。

| 维度 | 行为 |
| --- | --- |
| 算法 | TDigest（Ted Dunning） |
| `compression` 默认 | `100`（节点上限 2000） |
| 单节点内存 | 约 32 字节；最坏情况约 64KB（默认压缩） |
| 精度 | 与 `q(1-q)` 成正比——**尾部（P99）比中位数更准** |
| 小样本 | 数据量小时可能完全精确 |
| 合并 | 多分片各自 TDigest 再合并，合并有精度损失 |
| 确定性 | 否，同一数据多次查询可能略有差异 |

```json
{ "aggs": { "latency": { "percentiles": { "field": "latency_ms", "percents": [50, 95, 99], "keyed": false } } } }
```

**边界**：

- 不要用 `percentiles` 做 SLO 对账的「精确 P99」；需要精确分位数只能把原始值取回（`top_hits` 或明细）另算；
- 分片多、数据倾斜时，合并误差会放大；可以调大 `compression` 换精度，但内存与 CPU 上升；
- 需要「固定误差上界」而不是「压缩旋钮」时，用 HDR histogram（`hdr` 参数，按有效数字位数控制）。

### 9.3 `search.max_buckets`：桶数熔断

**结论**：`search.max_buckets` 默认 **65536**，限制**单个响应**里的总桶数（含嵌套子聚合的桶）；超过直接报错（`TooManyBucketsException`），不会静默截断。

- 它是集群级动态设置，保护协调节点堆；
- `terms.size` 调得过大、`date_histogram` 区间过密、多层嵌套聚合相乘，都会撞上它；
- 与 `index.max_result_window` 无关：一个限制 hits 深度，一个限制聚合桶数；
- 报错信息会提示「Trying to create too many buckets」，按提示缩小 `size`、放宽 interval、或改 `composite`。

**实践**：估算桶数 = 各层桶数之积。例如 `terms(1000) × date_histogram(365)` 就是 36.5 万桶，必然超限；应改为「先按天聚合再分页」或 `composite`。

---

## 10. 性能与边界

### 10.1 text 字段聚合：fielddata 的代价

**结论**：`text` 字段默认只有倒排索引、没有 doc values，直接聚合会报错；打开 `fielddata: true` 会在**堆上构建 uninverted index**，代价高且受 40% 堆的熔断限制。

| 方案 | 做法 | 代价 |
| --- | --- | --- |
| 推荐：`keyword` 子字段 | mapping 里 `"fields": {"keyword": {"type": "keyword"}}`，聚合用 `name.keyword` | 额外存储，但走 doc values，列式、可缓存 |
| `fielddata: true` | 在 text 字段上开启 | 堆内构建、GC 压力大、默认 40% 熔断 |
| `fielddata_frequency_filter` | 只加载高频词 | 降低内存，但会漏掉低频值 |
| `eager_global_ordinals` | 预加载 global ordinals | 提升频繁聚合的字段性能，增加 refresh 开销 |

`indices.breaker.fielddata.limit` 默认 **40% JVM 堆**；父熔断器 `indices.breaker.total.limit` 在 `use_real_memory=true`（当前默认）时为 **95%**，把它设为 `false` 时才回落到 70%。一旦触发，请求失败而不是降级。

**判断**：如果某个 text 字段经常被聚合/排序，说明 mapping 设计错了——应该在写入时就用 `keyword`（或 `keyword` 子字段 + `ignore_above`）。

### 10.2 `date_histogram`：时区与两种 interval

**结论**：`calendar_interval` 按日历单位分桶（受时区、夏令时影响），`fixed_interval` 按固定毫秒分桶；**两者不能混用**，`interval` 参数已在 8.0 移除。

| 参数 | 支持单位 | 语义 | 适用 |
| --- | --- | --- | --- |
| `calendar_interval` | `1m`、`1h`、`1d`、`1w`、`1M`、`1q`、`1y` | 按日历边界切分，`1d` 就是本地日期的 00:00 | 日报、月报、按自然日/自然月 |
| `fixed_interval` | `ms`、`s`、`m`、`h`、`d` | 固定毫秒数，不受时区影响 | 固定窗口（如每 5 分钟） |
| `time_zone` | UTC 偏移或 IANA 时区 | 影响日历桶的边界与 `key_as_string` | 业务时区统计 |
| `offset` | 时间偏移 | 把「每天 00:00」平移成「每天 08:00」 | 跨时区对齐 |

```json
{ "aggs": { "daily": { "date_histogram": {
  "field": "created_at", "calendar_interval": "1d", "time_zone": "+08:00", "min_doc_count": 0
} } } }
```

**边界**：

- `date_histogram` 的 `min_doc_count` 默认是 **0**（与 `terms` 默认 1 不同）——它会**补空桶**，长区间会产生大量空桶，撞 `max_buckets`；
- 用 `hard_bounds` 限制范围，`extended_bounds` 只扩展边界、不裁剪；
- 夏令时切换日，`calendar_interval: 1d` 可能只有 23/25 小时，`fixed_interval: 24h` 则始终 24 小时——按「自然日」统计必须用 calendar；
- 时区写错会导致「日报跨天」，这是线上报表最常见的口径 bug。

### 10.3 nested 聚合与 `reverse_nested`

**结论**：`nested` 聚合先进入 nested 文档上下文，子聚合按 nested 文档计数；要回到父文档维度再分组，必须用 `reverse_nested`。

```json
{ "aggs": { "comments": { "nested": { "path": "comments" }, "aggs": {
  "by_tag": { "terms": { "field": "comments.tag" } },
  "back_to_product": { "reverse_nested": {}, "aggs": { "by_brand": { "terms": { "field": "brand" } } } } } } } }
```

| 问题 | 说明 |
| --- | --- |
| 计数口径 | `nested` 里的 `doc_count` 是 nested 文档数，不是父文档数；父文档数要在 `reverse_nested` 后统计 |
| 多层嵌套 | `reverse_nested` 的 `path` 指向要回到的层级；省略则回到根 |
| 性能 | nested 文档是独立 Lucene 文档，聚合要遍历它们；嵌套越深、文档越多越慢 |
| 替代 | 如果只是「按属性筛选 + 统计」，`nested` 查询 + 普通聚合可能更简单 |

### 10.4 request cache：什么时候会失效

**结论**：request cache 缓存的是**聚合结果**（只对 `size: 0` 的搜索生效），key 是「索引 + 请求体」；**只要分片发生 refresh（产生新 segment），该分片的缓存就失效**。

| 条件 | 是否命中缓存 |
| --- | --- |
| `size: 0`，请求体完全相同，期间无 refresh | 命中 |
| `size > 0`（要返回 hits） | 不缓存 |
| 请求体差一个字符（含 `track_total_hits`） | 不命中 |
| 分片 refresh 过 | 失效 |
| 索引有持续写入（每秒 refresh） | 基本不命中 |
| 用 `request_cache=false` 或 `index.requests.cache.enable=false` | 关闭 |

**实践**：

- 报表类聚合（按天/按小时、数据不再变）适合开缓存；
- 实时写入的索引（如订单流水）不要指望 request cache，命中率接近 0；
- 缓存的是「分片级部分结果」，协调节点仍要做最终归并，所以不是「零成本」；
- 缓存大小受 `indices.requests.cache.size` 限制（默认 1% 堆），淘汰是 LRU。

---

## 11. 常见业务问题

### 11.1 分面搜索：filter + aggs 同时返回

需求：搜索「手机」，展示品牌 facet（每个品牌多少件），同时只返回选中品牌的商品。

```json
GET /products/_search
{ "size": 20,
  "query": { "bool": { "must": { "match": { "title": "手机" } }, "filter": [{ "term": { "in_stock": true } }] } },
  "post_filter": { "term": { "brand": "apple" } },
  "aggs": { "brands": { "terms": { "field": "brand", "size": 20, "shard_size": 50 } },
    "price_stats": { "filter": { "term": { "brand": "apple" } },
      "aggs": { "avg": { "avg": { "field": "price" } } } } } }
```

要点：

- 「其它筛选」（库存）放 `query.filter`，对 hits 和 aggs 都生效；
- 「当前 facet 选择」（品牌）放 `post_filter`，只过滤 hits，不影响 facet 计数；
- facet 的 `shard_size` 要比 `size` 大，避免计数偏差；
- 需要「选中项的均价」时用 `filter` 子聚合。

### 11.2 去重计数

需求：统计「有多少个独立用户下单」。

```json
GET /orders/_search
{ "size": 0, "query": { "range": { "created_at": { "gte": "2026-11-01" } } },
  "aggs": { "uv": { "cardinality": { "field": "user_id", "precision_threshold": 3000 } } } }
```

- 结果是近似值；`precision_threshold` 调大更准、更吃内存（每分片 `c × 8` 字节）；
- 需要精确值：`composite` 按 `user_id` 遍历所有桶再计数（慢），或在应用层用 Redis Set/HLL 去重；
- 不要用 `value_count` 代替——它统计的是「非空值个数」，含重复。

### 11.3 Top-N 分组

需求：每个类目销量 Top 3 的商品。

```json
GET /products/_search
{ "size": 0, "aggs": { "categories": {
  "terms": { "field": "category", "size": 50, "shard_size": 200 },
  "aggs": { "top3": { "top_hits": { "size": 3, "sort": [{ "sales": "desc" }],
    "_source": ["name", "price", "sales"] } } } } } }
```

- `terms.size` 是类目数，`shard_size` 要放大以减小计数误差；
- `top_hits` 每条都要 fetch `_source`，类目多时开销明显；
- 如果只要「每组一条」，`collapse` 更省（但组数不可知，见 6.3）。

### 11.4 时间序列统计

需求：最近 30 天每天的订单额、累计额、环比。

```json
GET /orders/_search
{ "size": 0, "query": { "range": { "created_at": { "gte": "now-30d/d" } } },
  "aggs": { "daily": {
    "date_histogram": { "field": "created_at", "calendar_interval": "1d", "time_zone": "+08:00",
      "min_doc_count": 0, "hard_bounds": { "min": "now-30d/d", "max": "now/d" } },
    "aggs": { "revenue": { "sum": { "field": "amount" } },
      "cum": { "cumulative_sum": { "buckets_path": "revenue" } },
      "dod": { "derivative": { "buckets_path": "revenue" } } } } } }
```

- `time_zone` 必须与业务口径一致；
- `hard_bounds` 防止空桶无限扩张；
- `derivative` 第一个桶为空是正常的；
- 环比百分比用 `bucket_script` 基于 `revenue` 与 `dod` 计算，注意除零。

### 11.5 深分页导出

需求：导出某月全部订单（百万级）。

```console
# 方案 A：search_after + PIT（推荐，可断点续传）
POST /orders/_pit?keep_alive=2m

GET /_search
{ "size": 1000, "pit": { "id": "<pit_id>", "keep_alive": "2m" },
  "query": { "range": { "created_at": { "gte": "2026-11-01", "lt": "2026-12-01" } } },
  "sort": [{ "_shard_doc": "asc" }], "track_total_hits": false }

# 方案 B：scroll（超大导出、追求吞吐）
POST /orders/_search?scroll=2m
{ "size": 5000,
  "query": { "range": { "created_at": { "gte": "2026-11-01", "lt": "2026-12-01" } } }, "sort": ["_doc"] }
```

选型：

| 场景 | 选择 | 理由 |
| --- | --- | --- |
| 需要断点续传/失败重试 | PIT + `search_after` | 无状态，记住最后 sort 值即可 |
| 任务时间长、批量大 | scroll | 一次上下文，连续拉取，往返少 |
| 多线程导出 | PIT + slice 或 sliced scroll | 并行消费 |
| 结果要排序 | PIT + `search_after`（自定义 sort） | scroll 按 `_doc` 最快但不保证顺序 |

**共同注意**：导出期间不要删 PIT/scroll 以外的索引；注意目标索引的 refresh 不影响快照；导出完成后务必 `DELETE /_pit` 或 `clear_scroll`。

---

## 12. 高频追问集

**Q1：`from/size` 为什么深了就慢？**
每个分片都要收集 `from+size` 条候选，协调节点再归并 `shards × (from+size)` 条。慢的不是「跳过」，而是「每片都维护深堆 + 全局归并」；翻到第 p 页的累计成本是平方级。

**Q2：`index.max_result_window` 默认多少？为什么不能随便调大？**
10000，限制单次 `from+size`。调大只是抬高熔断线，不改变「每片取 from+size」的成本曲线；堆、归并、GC 压力都会线性上升，还不解决翻页期间 refresh 导致的一致性漂移。

**Q3：三种翻页怎么选？**
浅页/需跳页 → `from/size`；在线深翻 → `search_after + PIT`；离线全量导出 → `scroll`（或 PIT + slice）。判据是「是否要跳页、是否要快照、是否怕长上下文」。

**Q4：`search_after` 为什么官方建议唯一 tiebreaker？**
排序值相同的文档在分布式归并下顺序不稳定（各分片 Lucene doc id 不同），没有唯一 tiebreaker 会漏读或重复。首选 PIT 自动附加的 `_shard_doc`（分片序号 + doc id，PIT 内唯一且稳定）。

**Q5：PIT 到底解决什么问题？**
固定一次遍历的索引视图：翻页期间 refresh/merge 不会让新文档插队、旧文档移位；`_shard_doc` 也在 PIT 内稳定。它不阻止写入，也不提供最新数据。

**Q6：PIT 和 alias 是什么关系？**
alias 决定「当前读写指向谁」；PIT 在打开时把 alias 解析成具体索引/分片并固定，之后 alias 切换、rollover 都不影响已打开的 PIT。二者正交。

**Q7：`keep_alive` 该怎么设？**
只需覆盖「两批之间的间隔」，不需要覆盖整个遍历；每次搜索续期；用完 `DELETE /_pit`。设太长会导致故障后残留、旧 segment 无法回收。

**Q8：scroll 的 `size` 是总数还是每片？**
每片。单批最多 `size × 主分片数`，实际可能略少。想要稳定批量要按分片数折算。

**Q9：为什么 7.x 后推荐 `search_after` 而不是 scroll？**
scroll 是有状态上下文：不可随机访问、不可断点续传、占用固定资源、有 500 上限、不能与 collapse 同用；`search_after + PIT` 无状态、可并行、可重试，且 `_shard_doc` 路径有专门优化。

**Q10：`hits.total` 为什么是 10000 且 `relation: gte`？**
`track_total_hits` 默认 10000，统计到阈值就停，所以给下界。要精确设 `true`（访问全部命中，代价高）或单独调 `_count`；算总页数前必须看 `relation`。

**Q11：`post_filter` 和 `query` 有什么区别？**
`query` 在聚合前过滤，影响 hits 和 aggs；`post_filter` 在聚合后过滤，只影响 hits。分面搜索里把「当前 facet 的选择」放 `post_filter`，其它筛选放 `query`，这样 facet 计数才正确。

**Q12：`terms` 的 `doc_count` 为什么不准？**
各分片只上报本地 Top `shard_size`，某个 term 在某个分片没进候选，它的文档就丢了，计数只偏小。`doc_count_error_upper_bound` 给误差上界（按 `_count` 降序时可算；按 term 值排序为 0；其它情况为 `-1`），`sum_other_doc_count` 给被丢弃的文档数。

**Q13：`shard_size` 默认多少？调 `size` 还是 `shard_size`？**
默认 `size * 1.5 + 10`，且不能小于 `size`。优先调 `shard_size`——它只增加分片侧候选，成本远低于调 `size`（后者增加全局桶数与协调节点内存）。

**Q14：`cardinality` 准吗？**
HLL++ 近似，`precision_threshold` 默认 3000、上限 40000，内存约 `c × 8` 字节/分片。低基数较准，高基数误差低个位数百分比，且多次查询可能有波动。精确去重只能遍历或换系统。

**Q15：`percentiles` 为什么 P99 比 P50 准？**
TDigest 的误差与 `q(1-q)` 成正比，尾部 `q` 接近 1 时 `q(1-q)` 小，所以更准；中位数附近反而误差最大。且结果非确定性，跨分片合并会再损失精度。

---

## 13. 参考资料

### 官方文档

- 分页与深分页（`from/size`、`search_after`、PIT、scroll）：<https://www.elastic.co/docs/reference/elasticsearch/rest-apis/paginate-search-results>
- `index.max_result_window` 等索引设置：<https://www.elastic.co/docs/reference/elasticsearch/index-settings/index-modules>；搜索集群设置（`search.max_buckets` 65536）：<https://www.elastic.co/docs/reference/elasticsearch/configuration-reference/search-settings>
- 熔断器设置（fielddata 40%、total 95%（`use_real_memory=true`，默认）/70%（`false`））：<https://www.elastic.co/docs/reference/elasticsearch/configuration-reference/circuit-breaker-settings>
- `terms` 聚合（`shard_size = size * 1.5 + 10`、误差字段、`collect_mode`）：<https://www.elastic.co/docs/reference/aggregations/search-aggregations-bucket-terms-aggregation>；`composite`：<https://www.elastic.co/docs/reference/aggregations/search-aggregations-bucket-composite-aggregation>
- `cardinality`（HLL++）：<https://www.elastic.co/docs/reference/aggregations/search-aggregations-metrics-cardinality-aggregation>
- `percentiles`（TDigest、compression 100）：<https://www.elastic.co/docs/reference/aggregations/search-aggregations-metrics-percentile-aggregation>
- `collapse`（不能与 scroll 同用、`search_after` 限制）：<https://www.elastic.co/docs/reference/elasticsearch/rest-apis/collapse-search-results>
- `track_total_hits`（默认 10000、`relation` 语义）：<https://www.elastic.co/docs/reference/elasticsearch/rest-apis/paginate-search-results>
- PIT API：<https://www.elastic.co/docs/reference/elasticsearch/rest-apis/point-in-time-api>；`date_histogram`：<https://www.elastic.co/docs/reference/aggregations/search-aggregations-bucket-datehistogram-aggregation>

### 源码锚点（`elastic/elasticsearch`，类名级）

| 锚点 | 看什么 |
| --- | --- |
| `SearchService` | `parseSource` 校验 `from+size` 与 `max_result_window`；scroll/PIT 上下文的创建与释放 |
| `SearchPhaseController` | `reducedQueryPhase`：多分片 TopDocs 归并与 `from/size` 切片 |
| `SearchAfterBuilder` | 把上一页 `sort` 值组装成 `FieldDoc`（含 `_shard_doc`） |
| `PointInTimeBuilder` | `keep_alive`、`id` 的序列化与搜索上下文绑定 |
| `CollapseBuilder` | 折叠字段校验、`inner_hits` 构造 |
| `InternalTerms` | `docCountError`、`sumOtherDocCount` 的归并 |
| `TermsAggregator` / `TermsAggregatorFactory` | `shard_size` 计算、`collect_mode` 选择 |
| `GlobalOrdinalsStringTermsAggregator` | keyword 字段的 global ordinals 计数路径 |
| `InternalCardinality` / `HyperLogLogPlusPlus` | HLL++ 的精度推导与合并 |
| `InternalTDigestPercentiles` | TDigest 的压缩与跨分片合并 |

### 口径说明

- 本文默认值（10000、3000、40000、65536、`size * 1.5 + 10`、compression 100、fielddata 40%）均对照 9.x 官方文档核验；`precision_threshold` 的 3000/40000 与 `track_total_hits` 的 10000 已在 9.x 文档核验。
- `search_after + PIT` 自 7.10 起提供；`_shard_doc` 是 PIT 搜索的隐式 tiebreaker，不需要手动开启。
- 文中的 Dev Tools 请求为结构示意，`<pit_id>`、索引名、字段名需按实际环境替换；响应数字为示意值。
- collapse 的「跨分片归并后组数可能少于 `size`」属于实现细节，未在官方文档中明文承诺，接入前请按所用版本实测。

---

## 附：一页速记

1. **`from/size` 的真相**：每片各取 `from+size` 条，协调节点归并 `shards × (from+size)` 再切；页码线性、连续翻页平方级。
2. **10000 是熔断线**：`index.max_result_window` 默认 10000，限制 `from+size`；调大不改变成本曲线，只推迟 OOM。
3. **三种翻页**：浅页/跳页 → `from/size`；在线深翻 → `search_after + PIT`；离线导出 → `scroll`（或 PIT + slice）。
4. **`search_after` 要全序**：唯一 tiebreaker 首选 `_shard_doc`（PIT 内唯一且稳定）；`from` 只能 0 或 -1；不能跳页。
5. **PIT 固定视图**：打开时解析 alias 为具体分片，期间 refresh/merge 不影响；`keep_alive` 只覆盖两批间隔，用完 `DELETE /_pit`。
6. **scroll 是快照游标**：`size` 是每片条数，单批最多 `size × 分片数`；默认上限 500 个上下文；不能与 collapse 同用；只适合离线。
7. **总数默认 10000**：`hits.total.relation = gte` 表示下界；精确要 `track_total_hits: true` 或 `_count`；导出用 `false`。
8. **collapse 只影响 hits**：每组留排序最前一条，`inner_hits` 每组一次额外查询；组总数不可知；字段必须单值 keyword/numeric + doc_values。
9. **聚合顺序**：query 先过滤 → 分片局部聚合 → 协调节点归并 → `post_filter` 只过滤 hits。facet 计数用 `post_filter` + `filter` 子聚合。
10. **`terms` 是近似**：各片只报 Top `shard_size`（默认 `size*1.5+10`），计数只偏小；看 `doc_count_error_upper_bound` 与 `sum_other_doc_count`；优先调 `shard_size`。
11. **大基数用 `composite`**：按 key 分页、结果确定、无计数误差；不能按 `_count` 排序。
12. **近似算法**：`cardinality` = HLL++（阈值 3000/上限 40000，约 `c×8` 字节/片）；`percentiles` = TDigest（compression 100，尾部更准，结果非确定）。
13. **熔断与缓存**：`search.max_buckets` 65536；text 聚合走 fielddata（40% 堆）；request cache 只缓存 `size:0` 且 refresh 即失效。

> 一句话收束：**ES 的分页与聚合，本质都是「分布式归并」——你付出的每一次代价，不是「跳过多少条」，而是「让多少个分片各自准备了多少条、又在协调节点合并了多少条」。**

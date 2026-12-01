# Elasticsearch 容量规划、性能调优与故障排查

> 一句话概括：ES 的性能问题几乎都能归到三本账上——**堆与 page cache 怎么分、每个分片干了多少活、每次请求在哪个阶段花了时间**；容量规划是把这三本账提前算出来，调优是让每个分片少干活，排障则是用工具把「慢在哪一段」变成可验证的证据，而不是靠猜参数。

预计阅读时间：大约 90 分钟

所属主题：[Elasticsearch 常见面试题总结](summary.md)

版本基线：本文以 Elasticsearch **9.5**（2026-11-23 最新补丁 9.5.7）为基线。9.0（2025-04）基于 Lucene 10.x（9.0 为 10.1）、要求 JDK 21，是本文多数机制的起点；9.5 的 Columnar Mode 仍是技术预览，只影响列存实验，不改变本文的容量与排障口径。文中默认值按 9.5.0 源码与官方文档逐项核对（2026-11），与 7.x/8.x 不同的地方显式标注；源码锚点给到 `elastic/elasticsearch` 的 `v9.5.0` 标签，类路径在 9.x 经历过包重构，只列已核验的路径。写入路径与 refresh 机制见 [写入路径与近实时](write-path-and-near-real-time.md)，分片分配与选主见 [集群架构、分片与选主](architecture-and-cluster.md)，查询打分与 DSL 见 [Query DSL 与打分](query-dsl-and-scoring.md)，分页与聚合见 [搜索分页与聚合](search-pagination-and-aggregations.md)，生命周期与高可用见 [运维生命周期与高可用](ops-lifecycle-and-availability.md)。

---

## 0. 阅读路线

| 读者 | 建议阅读 | 关注点 |
| --- | --- | --- |
| 初级 / 刚接触 ES 运维 | 1.1~1.3、2.1~2.3、4.1~4.3、6.1 | 堆为什么只给一半、分片多大合适、集群红黄怎么先看一眼 |
| 中级 / 日常开发与排障 | 全部，重点 2、3、6、7 | 写入与查询各阶段的成本、十一个故障案例的处置命令、慢查询五步法 |
| 高级 / 准备面试 | 1.5、2.6、3.1、5、7、8、10 | 容量公式推导、熔断层级与 BigArrays 记账、调优反模式背后的机制 |
| 选型 / 架构与容量评审 | 1、5、6.9、8、9 | 磁盘与堆的倍数关系、分片上限、运维底盘与成本边界 |

目录：

1. 容量规划：先把「够不够」算清楚
2. 写入优化：refresh、副本、translog 与 mapping 逐个拆
3. 查询优化：让每个分片少干活
4. 排查工具链：每个工具回答什么问题
5. 熔断与内存：堆里到底记了什么账
6. 常见故障案例：现象 → 根因 → 处置
7. 慢查询定位方法论：一个完整案例
8. 调优的反面：五个「看起来有用」的坏主意
9. 运维底盘：swap、mlock 与 bootstrap checks
10. 面试高频：速答表
11. 深挖追问
12. 参考资料

附：一页速记

---

## 1. 容量规划：先把「够不够」算清楚

**结论**：ES 的容量规划只回答三个问题——**堆放多大、数据切成多少分片、磁盘买多少**。三者由同一条约束串起来：堆不能超过物理内存的一半、不能越过压缩指针阈值，剩下的内存要留给 filesystem cache 去缓存 Lucene 段文件；分片大小与数量既决定查询扇出，也决定每 GB 堆能背多少分片。

### 1.1 三条硬约束：50%、31GB、page cache

| 约束 | 数值 | 机制 | 违反后的表现 |
| --- | --- | --- | --- |
| 堆 ≤ 物理内存 50% | 官方上限，不是目标 | JVM 堆之外还要放 Netty direct buffer、线程栈、Lucene 的 mmap 映射与 OS page cache | 堆外内存不足 → swap / OOM killer；page cache 变小 → 查询物理读上升 |
| 堆 ≤ 压缩 oops 阈值 | 官方口径 26GB 安全、部分系统可到 30GB；工程常取 30~31GB | 开启 compressed ordinary object pointers 时对象引用是 4 字节，按 8 字节对齐可寻址 32GB；超过阈值引用变 8 字节，同样数据占更多堆 | 堆「看起来更大」，实际能装的对象反而变少，GC 压力上升 |
| 剩余 ≥ 50% 给 filesystem cache | 越大约好 | Lucene 段不可变，读路径大量依赖 mmap 与 page cache；缓存命中时查询不落盘 | 缓存命中率下降，聚合与排序变成磁盘密集型 |

**机制补充：31GB 这个数字是怎么来的。** JVM 的零基压缩 oops 用 32 位偏移 × 8 字节对齐覆盖 4GB×8 = 32GB 地址空间，但 JVM 自身、元空间、线程栈、direct memory 都要占地址；所以实际安全线低于 32GB。官方文档给的是「26GB 在多数系统安全，部分系统可到 30GB」，社区与 Elastic 博客常取 30~31GB。**别把 31GB 当成性能最优点**——它只是「压缩指针还能用」的上限。

**验证方法**：

```json
GET _nodes/_all/jvm
```

看每个节点的 `jvm.using_compressed_ordinary_object_pointers` 是否为 `true`，以及启动日志里的 `heap size [16gb], compressed ordinary object pointers [true]`。

**边界**：9.x 默认会根据节点角色与总内存自动推导堆大小，官方建议大多数生产环境直接用默认值；但自建集群仍常见手工固定 `-Xms`/`-Xmx`（两者必须相等，避免运行时扩缩堆）。**「堆越大越快」是最常见的误解**：16GB 堆 + 48GB page cache 的搜索节点，通常比 31GB 堆 + 33GB page cache 更快，因为前者 GC 停顿更短、缓存更厚。

### 1.2 堆与 page cache 的分工账

堆里放的是**集群状态、mapping、分片与段元数据、fielddata、聚合中间结果、请求/响应缓冲与 index buffer**，大小与分片数、字段数、聚合基数正相关；page cache 里放的是 **Lucene 段文件**（倒排、doc values、stored fields），命中时几乎零磁盘读；堆外 direct memory 给 Netty 网络缓冲，另算一本账。**调优方向因此很明确：堆内少放常驻对象，内存尽量留给 page cache。**

**实践**：专用搜索节点常见配置是「物理内存 64GB / 堆 16GB」或「128GB / 堆 30GB」，而不是「128GB / 堆 64GB」。日志类写入节点可以适当加大堆（index buffer 与 translog 压力），但同样不越过 31GB。

### 1.3 分片容量：10~50GB 与经验校验 20 分片/GB 堆

**结论**：官方建议单个分片 **10~50GB**、文档数控制在 2 亿以内；同时用「**每 GB 堆不超过 20 个分片**」这个**经验上限**（早期官方容量规划口径）做交叉校验。前者约束恢复时间与查询粒度，后者约束堆与文件句柄开销；当前官方硬指标是 **1000 个非冻结分片/节点**与 **3000 个索引/GB 堆**。

| 场景 | 单分片目标 | 理由 |
| --- | --- | --- |
| 日志 / 指标（写多、按时间删） | 30~50GB | 减少分片总数，rollover 后整索引删除成本低 |
| 搜索型业务索引（读多、要均衡） | 10~30GB | 分片小一些，扇出与热点更均匀 |
| 小索引（< 10GB） | 1 个主分片或直接合并 | 分片开销大于收益 |
| 超大单索引（> 50GB/分片） | 拆分或 shrink | 单分片恢复慢、重平衡代价高、查询长尾 |

**分片数估算**：

```text
主分片数 ≈ ceil(索引总数据量 / 目标单分片大小)
再向上取整到数据节点数的整数倍（让分片均匀落盘）
校验（经验）：总分片数（含副本）/ 总堆 GB < 20
```

**机制：为什么主分片数不能随便改。** 路由公式是 `hash(_id) % 主分片数`，改主分片数会让几乎所有文档的路由变化，所以只能通过 `_split`（倍增）或 `_shrink`（整除）重建。**这意味着分片数要按 2~3 年增长规划，宁少勿多**——少了可以 split，多了只能 reindex。

**边界**：每 GB 堆 20 个分片是早期经验上限，不是目标值，也不是当前官方硬指标（后者是 1000 非冻结分片/节点、3000 索引/GB 堆）。分片元数据、段 reader、文件句柄、集群状态都随分片数线性增长；一个有 3 万个分片的集群，即使堆够，master 发布集群状态与节点间心跳也会明显变慢（见 6.9）。

### 1.4 副本与磁盘倍数

**结论**：磁盘需求不是「原始数据 × 副本数」，而是**原始数据 × 索引膨胀 × (1 + 副本数) × 安全余量**，还要额外留出 merge 临时空间、translog 与快照仓库。

| 组成 | 经验倍数 | 说明 |
| --- | --- | --- |
| 原始 JSON 大小 | 1.0 | `_source` 的压缩前体积 |
| 索引膨胀 | 1.3~2.0 | 倒排、doc values、stored fields、正排；字段多、分词细、doc_values 全开时更高 |
| 副本 | × (1 + N) | 1 副本 = 2 倍；2 副本 = 3 倍，且写放大同步增加 |
| 安全余量 | × 1.15~1.25 | 给段合并、水位线（85/90/95%）、增长留空间 |
| merge 峰值 | 额外 ≈ 0.5~1.0 倍单索引 | forcemerge 时新旧段并存，磁盘可能短时翻倍 |
| translog | 单分片数十 MB~数 GB | `flush_threshold_size` 默认 10GB（旧版本 512MB） |

**边界：副本不是备份。** 副本同步的是「逻辑删除」与「段损坏」，误删索引、mapping 写错、磁盘静默损坏会一起复制。**备份只能靠 snapshot 仓库**，且要定期做恢复演练。

### 1.5 写入与查询 QPS 的估算方法

**写入侧**：写入是「每分片串行处理 bulk」的模型，吞吐上限近似为：

```text
单节点写入吞吐(docs/s) ≈ 分片数 / 单条文档在该分片上的平均处理时间(s)
集群写入吞吐 ≈ min(各节点吞吐之和, 客户端并发 × 单批条数 / 单批耗时)
所需数据节点数 ≈ 目标写入 docs/s ÷ 单节点实测 docs/s × 1.3~1.5
```

实测方法比公式可靠：单节点、固定 mapping、`bulk` 500 条、并发 1/2/4 各跑一遍，记录 docs/s 与 P99，找到平台期；再按目标流量的 1.3~1.5 倍留余量。**bulk 大小与并发要一起调**：批次太小是请求开销，批次太大是内存与 429。

**查询侧**：用 Little's law 先算并发，再乘扇出：

```text
并发请求数 ≈ 目标 QPS × 平均延迟(s)
分片级并发 ≈ 目标 QPS × 平均延迟(s) × 平均命中分片数
所需 search 线程 ≈ 分片级并发 ÷ 目标利用率(0.5~0.7)
```

**一个必须算的例子**：目标 200 QPS、平均延迟 30ms、查询命中 12 个分片。分片级并发 = 200 × 0.03 × 12 = 72 个「分片搜索秒/秒」；3 个数据节点、每节点 search 线程约 8 个（默认按核数推导），总线程 24 个 → 利用率 300%，必然排队。**要么把分片数降下来，要么加节点，要么让查询带 routing 收敛到一个分片。** 只盯着「QPS 200 不高」会漏掉扇出这个乘数。

### 1.6 一个完整算例：200GB/天的日志集群

假设：每天原始日志 200GB，保留 30 天，1 副本，索引膨胀 1.5，单分片目标 40GB。

| 步骤 | 计算 | 结果 |
| --- | --- | --- |
| 保留数据量 | 200GB × 30 天 | 6TB 原始 |
| 索引后 | 6TB × 1.5 | 9TB 主分片数据 |
| 加副本 | 9TB × 2 | 18TB |
| 加余量 | 18TB ÷ 0.75（按 75% 实际可用） | 24TB 裸盘 |
| 分片数 | 9TB ÷ 40GB | ≈ 225 个主分片 |
| 节点数 | 24TB ÷ 单节点 4TB 可用 | 6 台 |
| 每节点分片 | 225 × 2 ÷ 6 | ≈ 75 个 |
| 堆校验 | 75 ÷ 20 | ≈ 3.75GB，选 8GB 堆（16GB 内存）即可 |

结论：6 台「16GB 内存 / 8GB 堆 / 5TB 盘」的节点可以承载；真正的瓶颈通常不是堆，而是写入吞吐、merge IO 与查询扇出——这三项必须用压测校准。

### 1.7 边界：容量规划是区间，不是点

- **增长曲线**：按日增量的 1.3 倍规划，而不是当前总量；时间序列索引要配合 ILM 的 rollover 与 delete。
- **峰值与均值**：大促、批量导入、forcemerge、快照恢复都会叠加 IO；容量按峰值算，不按日均。
- **扩容时间**：加节点后重平衡本身消耗网络与 IO，分片越大越慢；把「扩容窗口」写进预案。
- **成本**：冷热分层、可搜索快照能把冷数据放到对象存储，但会引入查询延迟与恢复依赖（见 [运维生命周期与高可用](ops-lifecycle-and-availability.md)）。

---

## 2. 写入优化：refresh、副本、translog 与 mapping 逐个拆

**结论**：写入成本可以拆成五段——**协调与路由、主分片解析与建索引、translog 持久化、副本同步、后台 refresh/merge**。调优的本质是：批量摊薄固定开销、导入期牺牲可见性与冗余、精简 mapping 减少每文档工作量、把 merge 的 IO 峰值挪到低峰。

### 2.1 一条文档的写入成本

| 阶段 | 做什么 | 成本特征 | 可控参数 |
| --- | --- | --- | --- |
| 协调节点 | 解析 bulk、按 `_id` 路由到分片 | CPU、内存 | bulk 大小、并发 |
| 主分片 | mapping 解析、analyze、写 index buffer、追加 translog | CPU + 内存 | mapping 精简、analyzer、index buffer |
| translog 持久化 | `request` 模式下每次请求 fsync | 磁盘 fsync（组提交摊薄） | `translog.durability`、`sync_interval` |
| 副本同步 | 主分片把操作转发给 in-sync 副本，副本重复建索引 | 网络 + 副本节点 CPU/IO | 副本数 |
| refresh | 内存 buffer → 新 segment，打开 reader | 每 1s 一次，段越多越贵 | `refresh_interval` |
| merge | 后台合并小段、回收删除 | 磁盘 IO + CPU，周期性尖峰 | merge 策略、forcemerge 时机 |

**记住**：`refresh` 决定「何时可搜」，`flush` 决定「Lucene 提交点」，`merge` 决定「段何时回收」——三者不是一件事，具体机制见 [写入路径与近实时](write-path-and-near-real-time.md)。

### 2.2 bulk 批量化：5~15MB 起步，倍增到平台期

**结论**：bulk 是写入调优的第一杠杆。官方建议从每批 100 条开始，逐次翻倍直到吞吐不再上升；工程上常用 **5~15MB / 500~2000 条**一批，并发 2~4 倍数据节点数。

```json
POST _bulk
{"index":{"_index":"orders","_id":"1"}}
{"order_id":"1","user_id":42,"amount":99.5,"created_at":"2026-11-30T10:00:00Z"}
{"index":{"_index":"orders","_id":"2"}}
{"order_id":"2","user_id":43,"amount":12.0,"created_at":"2026-11-30T10:00:01Z"}
```

**机制**：bulk 把 N 条文档合并成一次网络往返、一次 translog 批量追加、一次 refresh 周期内的多次建索引；固定开销被摊薄。但每条文档仍然要单独 analyze、单独写倒排，所以**bulk 不会让单条文档变便宜，只让「每批的固定成本」变便宜**。

**边界**：
- bulk 不是事务，部分成功会返回 `errors: true` 与逐条 `items[].error`，客户端必须检查并重试失败项（按 `_id` 幂等覆盖）。
- 单批过大会撑爆协调节点内存、触发 429 或超时（官方口径「几十 MB 以内」）；并发过高会让 write 线程池排队（默认队列 10000；9.1 起 bulk 协调走 `write_coordination` 池，9.2 起 write 队列按处理器数放大为 `max(10000, procs×750)`），表现为 `es_rejected_execution_exception`（见 6.2）。

### 2.3 导入期 `refresh_interval: -1`

```json
PUT orders/_settings
{ "index": { "refresh_interval": "-1", "number_of_replicas": 0 } }
```

导入完成后恢复：

```json
PUT orders/_settings
{ "index": { "refresh_interval": "1s", "number_of_replicas": 1 } }
```

**机制**：关闭周期 refresh 后，内存 buffer 累积更大，refresh 次数从「每秒一次」降到「手动一次」，段数量与 merge 压力显著下降。**代价是数据不可搜索**：`refresh=-1` 时 `refresh=wait_for` 会无限等待，依赖「写完立刻查」的业务会挂住。

**边界**：导入期不要忘记恢复；长期 `-1` 的索引一旦被查询，第一次查询会触发一次大 refresh，可能造成秒级抖动。日志类索引可以用 `30s` 代替 `-1`，在可见性与写入之间折中。

### 2.4 副本临时设为 0

**结论**：导入期把 `number_of_replicas` 设为 0，可以省掉副本的同步建索引与网络复制，写入吞吐经验上可提升 30%~50%（视负载而定）；导入完成后再恢复副本。

**代价**：
- 导入期间没有冗余，任一数据节点故障都会丢分片（red）；
- 恢复副本时会产生大量 peer recovery 网络与磁盘流量，**不要在导入刚结束时立刻全量恢复**，应错峰、分批，或先恢复一部分索引；
- 如果索引是「一次导入、长期只读」，可以在导入后 forcemerge 再恢复副本，减少后续 merge。

### 2.5 translog：`request` 是默认，`async` 是取舍

| `index.translog.durability` | fsync 时机 | 已 ack 写入的丢失窗口 | 适用 |
| --- | --- | --- | --- |
| `request`（默认） | 每次请求（含 bulk）后 fsync + commit | 0（硬件正常时） | 订单、账务、任何不可重放数据 |
| `async` | 每 `index.translog.sync_interval`（默认 5s） | 最多 5s | 日志、指标、可从上游重放的数据 |

**机制**：`request` 模式下每个写请求都要等一次 translog fsync，但多个并发请求会组提交，实际 fsync 次数远小于请求数；`async` 把 fsync 挪到后台，牺牲持久性换吞吐。

**边界**：`sync_interval` 小于 100ms 不被允许；`async` 不是「不写磁盘」，只是「晚点 fsync」，进程崩溃与主机掉电的丢失窗口不同（进程崩溃时 OS page cache 还在，掉电才真正丢）。金融场景不要用 `async`。

### 2.6 mapping 精简：每关一个开关，省的是每文档成本

| 设置 | 默认 | 关掉后省什么 | 代价 |
| --- | --- | --- | --- |
| `index: false` | `true` | 不建倒排，写入更快、索引更小 | 该字段不能 search；仍可 `doc_values` 聚合/排序 |
| `doc_values: false` | `true` | 不建列存，省磁盘与写入 | 不能排序、聚合、脚本访问；`_source` 仍在 |
| `norms: false` | `true` | 省约 1 字节/字段/文档，评分不再做长度归一化 | 只影响 `text` 字段的 BM25 评分 |
| `store: false` | `false` | 不额外存 stored fields | 不能 `stored_fields` 单独取；`_source` 仍可 |
| `enabled: false` | `true` | 整个对象不解析、不索引 | 只能从 `_source` 取，不能查询 |
| `dynamic: strict/false` | `true` | 阻止未知字段进入 mapping | 写入未知字段会报错（strict）或被忽略（false） |

示例：

```json
PUT orders
{
  "mappings": {
    "dynamic": "strict",
    "properties": {
      "order_id":   { "type": "keyword" },
      "user_id":    { "type": "keyword" },
      "amount":     { "type": "scaled_float", "scaling_factor": 100 },
      "raw_payload":{ "type": "object", "enabled": false },
      "remark":     { "type": "text", "index": false },
      "created_at": { "type": "date" }
    }
  }
}
```

**机制**：mapping 越宽，每个文档的倒排项、doc values 列、norms 数组越多；字段数还会放大 cluster state 与 segment 元数据。**「不该搜的字段别索引」通常比调任何写入参数都有效。**

**边界**：`index: false` 与 `doc_values: false` 不能同时乱关——需要聚合的字段必须保留 doc values；需要全文检索的字段必须保留 index。改 mapping 需要 reindex（或新建索引 + 别名切换）。

### 2.7 避免大 nested 与 parent-child

**结论**：`nested` 的每个子文档在 Lucene 里都是**独立文档**，查询时要先定位父文档再遍历子文档；一个父文档带 100 个子文档，实际文档数放大 100 倍，聚合与排序的内存也同步放大。

| 结构 | 成本 | 建议 |
| --- | --- | --- |
| `nested` | 子文档独立存储、独立倒排；`nested` 查询/聚合有额外 join 开销 | 控制子文档数量；能扁平化就扁平化 |
| `parent-child` | 父子文档共享路由，join 查询要两次检索 | 写少读多、关系稳定的场景才用；否则反范式 |
| 对象数组（`object`） | 数组内字段被扁平化，失去字段间关联 | 需要保留关联才用 `nested`，否则接受扁平 |

相关上限：`index.mapping.nested_fields.limit` 默认 100，`index.mapping.nested_objects.limit` 默认 10000（每个文档）。

### 2.8 控制段合并：别在活跃索引上 forcemerge

**机制**：Lucene 后台按策略合并小段；merge 是 IO 与 CPU 密集型，且会与查询、写入争抢。refresh 越频繁、段越多，merge 越频繁。

| 手段 | 做法 | 代价 |
| --- | --- | --- |
| 降低 refresh 频率 | 导入期 `-1`，日志类 `30s` | 可见性下降 |
| 限制 merge 线程 | `index.merge.scheduler.max_thread_count` 按盘调（机械盘 1，SSD 可默认） | 合并更慢，段回收更晚 |
| 只读索引 forcemerge | 低峰执行 `POST idx/_forcemerge?max_num_segments=1` | 峰值磁盘近 2 倍、长时间 IO；之后新写入仍会产生新段 |
| 不要频繁 forcemerge | 只在索引不再写入后做一次 | 反复 forcemerge 是纯浪费 |

**边界**：forcemerge 不会让后续写入「保持 1 段」；活跃索引 forcemerge 会制造巨大的段，后续删除只能标记，反而增加查询负担。**forcemerge 是「收尾动作」，不是「日常调优」。**

### 2.9 index buffer：10% 是共享池，不是每分片

`indices.memory.index_buffer_size` 默认是 JVM 堆的 **10%**，**所有分片共享**；单个重度写入分片的软上限约 512MB。调大它会让更多文档在内存中累积、refresh 时生成更大的段，但会挤占 fielddata、聚合与请求缓冲。

**实践**：写入型节点可以把 10% 调到 15%~20%，但要同步观察 GC 与 breaker；搜索型节点保持默认甚至更小。

### 2.10 写入调优优先级

**先修 mapping（收益最高、风险是要 reindex）→ 再压 bulk 与并发到平台期 → 导入期降 refresh、副本 0 → 日志类评估 translog async → 避免大 nested → 最后才是低峰 forcemerge 只读索引。** 顺序反过来（先调参数、后修 mapping）通常白忙一场。

---

## 3. 查询优化：让每个分片少干活

**结论**：一次搜索的成本 = **分片数 × 单分片查询成本 + 协调节点归并成本 + fetch 阶段网络与反序列化成本**。优化顺序应该是：先减少「每个分片要扫的文档」（filter、避免昂贵查询），再减少「打到的分片数」（routing），最后减少「返回与归并的数据量」（`_source` 过滤、`track_total_hits`、深分页）。

### 3.1 查询两阶段与成本分解

**流程**：协调节点解析并广播 → 各分片执行 query phase、构建 Top-K → 协调节点归并 → fetch phase 按 doc id 取 `_source` → 返回。

| 阶段 | 成本 | 放大因子 | 优化手段 |
| --- | --- | --- | --- |
| query phase | 每分片倒排扫描、打分、构建 Top-K | 分片数 | filter、routing、避免 wildcard/script |
| 归并 | 协调节点对 `shards × (from+size)` 个候选排序 | 分片数 × 页深 | `search_after`、减小 `size` |
| fetch | 按 doc id 读 stored fields/`_source`、反序列化、网络传输 | 返回条数 × 字段大小 | `_source_includes`、`fields`、只取必要字段 |

### 3.2 filter 先行：不算分、可缓存

**结论**：把「只是过滤、不参与相关性」的条件放进 `filter` 上下文，而不是 `must`。filter 不计算 BM25 分数，且结果可以被 **query cache** 复用。

```json
GET orders/_search
{
  "query": {
    "bool": {
      "filter": [
        { "term":  { "user_id": "42" } },
        { "range": { "created_at": { "gte": "2026-11-01" } } }
      ],
      "must": [
        { "match": { "title": "phone" } }
      ]
    }
  }
}
```

**机制**：filter 的结果是文档 ID 的 bitset，按**段**缓存；`indices.queries.cache.size` 默认堆的 10%，refresh 后失效；`indices.queries.cache.all_segments=false`（默认）时，只有段文档数 ≥ 10000 且 ≥ 该 shard 总文档数 3% 的段才会缓存，小段不缓存。`constant_score` 可以把一个 filter 包成固定分数，避免打分开销。

**边界**：filter 缓存对「高基数、每次条件都不同」的查询几乎无用；缓存的是 doc id 集合，不是最终结果，`from/size`、排序、聚合仍要每次算。

### 3.3 昂贵查询清单：少用或禁用

| 查询 | 为什么贵 | 替代方案 |
| --- | --- | --- |
| 前导通配 `*phone*`、`?hone` | 无法用词典前缀定位，退化为逐词条/逐文档扫描 | `match`/`match_phrase`、ngram、`keyword` 精确匹配 |
| `regexp` | 自动机状态可能爆炸，逐词条匹配 | 写入时抽取结构化字段；`prefix` 仅用于真前缀 |
| `script` / `script_score` | 每文档执行 Painless，JIT 也救不了高基数 | 写入时预计算字段、`runtime field` 谨慎用 |
| `fuzzy` 大编辑距离 | 词条扩展数量指数增长 | 拼写纠错放应用层或专用 suggester |
| 超大 `terms` 列表 | bool 子句数与内存上升；`max_clause_count` 动态上限 | 用 `terms` lookup、拆分请求、改模型 |
| 深 `nested` 查询 | 父子文档 join 开销 | 扁平化建模 |

**边界**：`search.allow_expensive_queries` 默认 `true`（允许昂贵查询）；生产可以设为 `false` 作为防线，但会连带禁用 `script`、`regexp`、`fuzzy` 等，需评估业务。**「能查」不等于「该查」**——前导通配在数据量小时看不出问题，数据一涨就是全集群慢查询。

### 3.4 routing：把扇出从 N 收到 1

```json
PUT orders/_doc/1?routing=user_42
{ "user_id": "user_42", "title": "phone" }
```

```json
GET orders/_search?routing=user_42
{ "query": { "term": { "user_id": "user_42" } } }
```

**机制**：写入时 `routing` 参与 `hash(routing) % 主分片数`，查询带同一 routing 只会打到那一个分片，扇出从 N 降到 1，query phase 成本与归并成本都按比例下降。

**代价**：
- 数据倾斜：少数 routing 值承载大量文档 → 热分片（见 6.7）；
- routing 写入后不可改，改路由要 reindex；
- 跨 routing 的聚合/搜索要发多次请求再合并，复杂查询反而更贵。

**适用**：多租户（按 tenant_id）、按用户/订单查询占主导、单租户数据量可控的场景。

### 3.5 `_source` filtering 与 `fields`

**结论**：fetch 阶段的成本大头是「读 `_source` + 解压 + JSON 反序列化 + 网络传输」。只返回需要的字段，能显著降低大文档场景的延迟。

```json
GET orders/_search
{
  "_source": false,
  "fields": ["order_id", "amount", "created_at"],
  "query": { "term": { "user_id": "42" } }
}
```

| 方式 | 作用 | 代价 |
| --- | --- | --- |
| `_source_includes` / `_source_excludes` | 在 `_source` 层过滤字段 | 仍要加载整条 `_source` 再裁剪，省网络不省磁盘 |
| `fields`（9.x 推荐） | 按字段取值，支持日期格式、runtime field | 需要字段可从中取（`_source` 或 doc values） |
| `stored_fields` | 只取显式 `store: true` 的字段 | 需要额外存储；不依赖 `_source` |
| `docvalue_fields` | 从列存取排序/聚合字段 | 只适合 doc values 字段 |

**边界**：`_source: false` 会让「需要原始文档」的功能（如 reindex、 update）失效；只读展示可以关，写入/更新链路不要关。

### 3.6 `track_total_hits: false`

```json
GET orders/_search
{ "track_total_hits": false, "query": { "match_all": {} }, "size": 20 }
```

**机制**：默认 `track_total_hits` 为 `10000`——每个分片最多精确统计到 1 万条，超过则返回 `relation: "gte"`。设为 `false` 后完全不统计总数，分片只需维护 Top-K，省掉「遍历所有匹配文档累加计数」的成本；设为整数 N 则精确统计到 N。

**边界**：分页组件若显示「共 X 条」就不能关；可以设 `track_total_hits: 1000`，在 UI 上显示「1000+」。**总数统计在低选择性查询上很贵**（匹配文档多），这是它值得关的原因。

### 3.7 避免深分页：`from+size` 的二次放大

**结论**：`from + size` 不能超过 `index.max_result_window`（默认 **10000**）。更关键的是：每个分片都要保留 `from+size` 个候选文档，协调节点要归并 `分片数 × (from+size)` 个候选——**深分页的成本是分片数与页深的乘积**。

```json
GET orders/_search
{
  "size": 20,
  "query": { "match": { "title": "phone" } },
  "sort": [ { "created_at": "desc" }, { "_id": "asc" } ],
  "search_after": [ "2026-11-30T10:00:00Z", "12345" ]
}
```

**替代方案**：
- `search_after` + 稳定的排序键（含 `_id` 去重），适合「下一页」式浏览；
- PIT（point-in-time）+ `search_after`，保证翻页期间索引刷新不改变结果；
- `scroll` 适合离线导出，不适合在线交互（占用上下文、默认 500 个上限，见 `search.max_open_scroll_context`）。

**边界**：`search_after` 不支持跳页；`scroll` 的上下文有 keep-alive 与数量上限，忘记清理会占堆。

### 3.8 避免 text 聚合：fielddata 是堆上的定时炸弹

**结论**：`text` 字段默认 `fielddata: false`，直接聚合/排序会报 `Fielddata is disabled on text fields by default`。正确做法是用 `keyword` 子字段 + doc values；打开 `fielddata: true` 会把词条加载到堆上，高基数时直接 OOM。

```json
PUT orders
{
  "mappings": {
    "properties": {
      "brand": {
        "type": "text",
        "fields": { "keyword": { "type": "keyword", "ignore_above": 256 } }
      }
    }
  }
}
```

```json
GET orders/_search
{
  "size": 0,
  "aggs": { "by_brand": { "terms": { "field": "brand.keyword", "size": 20 } } }
}
```

**机制**：`keyword` 的 doc values 是列存、落盘、走 page cache；`text` 的 fielddata 是堆内正排，按词条构建全局序数，基数是「唯一词条数」，不是文档数。高基数字段开 fielddata，堆会被词条表吃光。

**边界**：高基数 `terms` 聚合即使走 doc values 也贵：`search.max_buckets` 默认 **65536**，超过报 `too_many_buckets_exception`；`terms` 的 `doc_count_error_upper_bound` 提醒结果可能不精确，需要调大 `shard_size` 或改用 `composite` 分页聚合。

### 3.9 `preference`：让缓存打到同一个副本

**结论**：不带 `preference` 时，请求会在主分片与副本之间轮询，同一个查询可能落到不同副本，各自的 request cache 都是冷的；用 `preference` 固定到同一副本（或 `_local`），能提高缓存命中率。

```json
GET orders/_search?preference=user_42_session
{ "size": 0, "query": { "term": { "user_id": "42" } } }
```

**边界**：固定 preference 会让负载集中在部分副本，热点场景要配合副本数评估；request cache 只对 `size: 0` 的请求生效，普通搜索不命中它。

### 3.10 查询改写与 profile 验证

**流程**：慢日志定位 → `_profile` 看 query/fetch/collector 各占多少 → 改写 → 再 profile 对比 → 压测回归。

```json
GET orders/_search
{
  "profile": true,
  "query": { "bool": { "filter": [ { "term": { "user_id": "42" } } ] } }
}
```

profile 输出里重点看：

| 字段 | 含义 | 判断 |
| --- | --- | --- |
| `query[].time_in_nanos` | 该查询子句耗时 | 哪个子句最贵 |
| `rewrite_time` | 查询重写耗时 | 通配/前缀/多词条重写是否爆炸 |
| `collector[].time_in_nanos` | 收集与排序耗时 | 深分页、排序字段是否拖累 |
| `children` | 子查询递归耗时 | 定位到具体 `term`/`range` |

**边界**：profile 本身有开销，且只反映**单分片**的执行时间，不含网络、排队、归并与 fetch 的传输；要看端到端必须结合 slowlog（按分片）与客户端埋点（按请求）。

**一句话速查**：`rewrite_time` 高 → 改查询；所有分片都慢 → 减少扫描；少数分片慢 → routing/热点；`collector` 高 → 深分页；fetch 慢 → 减字段；聚合慢 → keyword + 降基数。

---

## 4. 排查工具链：每个工具回答什么问题

**结论**：排障不是「把所有 API 都打一遍」，而是按**集群 → 节点 → 分片 → 请求 → 单查询**五层逐级下钻，每一层只回答一个问题。先看颜色与分配，再看资源与线程，最后才看单条查询的 profile。

### 4.1 五层下钻

```mermaid
flowchart TD
    A["现象：慢 / 报错 / 红黄"] --> B["集群层<br/>_cluster/health"]
    B -->|"red/yellow"| C["分片层<br/>_cat/shards + allocation/explain"]
    B -->|"green 但慢"| D["节点层<br/>_nodes/stats + hot_threads"]
    D -->|"CPU/IO/GC 异常"| E["定位资源与线程"]
    D -->|"资源正常"| F["请求层<br/>_tasks + slowlog"]
    F --> G["单查询层<br/>_profile + _explain"]
```

### 4.2 工具速查表

| 工具 | 回答什么问题 | 开销 | 关键字段/用法 |
| --- | --- | --- | --- |
| `_cluster/health` | 集群整体颜色、未分配分片数、进行中的任务 | 低 | `status`、`unassigned_shards`、`number_of_pending_tasks`、`active_shards_percent_as_number` |
| `_cat/indices?v&h=...` | 每个索引的健康、文档数、存储、段数 | 低 | `health,pri,rep,docs.count,store.size,pri.store.size,segments.count` |
| `_cat/shards?v&h=...` | 每个分片落在哪个节点、状态、未分配原因 | 低 | `state`、`node`、`unassigned.reason`、`docs`、`store` |
| `_nodes/stats` | 节点的 JVM、GC、线程池、breaker、IO、merge、search/index 统计 | 中（大集群返回大） | `jvm.mem.heap_used_percent`、`thread_pool.*.rejected`、`breakers.*.tripped` |
| `_nodes/hot_threads` | 当前最忙的线程与栈 | 中（采样 500ms） | `threads`、`interval`、`snapshots`、`type=cpu/block/wait` |
| `_tasks` | 正在执行的任务、父任务、耗时 | 低~中 | `?detailed=true`、`actions=*search*`、`running_time` |
| `_cluster/allocation/explain` | 某个分片为什么没分配 | 低 | `current_state`、`deciders[].decision/explanation` |
| `_profile` | 单条查询在每个分片的 query/fetch/collector 耗时 | 高（真实执行） | `query[].time_in_nanos`、`rewrite_time` |
| `_explain` | 某文档为什么得这个分 | 低 | `value`、`description`、`details` |
| 慢查询日志 | 哪些查询/写入超过阈值、发生在哪个分片 | 低（写日志） | `index.search.slowlog.threshold.*`、`index.indexing.slowlog.*` |
| Stack Monitoring | 趋势、历史、跨节点对比 | 中（采集） | 集群/节点/索引三层指标 |

### 4.3 常用 Dev Tools 合集

```json
# 集群与索引
GET _cluster/health?pretty
GET _cluster/health/orders?level=indices&pretty
GET _cat/indices?v&h=index,health,pri,rep,docs.count,store.size,pri.store.size,segments.count
GET _cat/shards/orders?v&h=index,shard,prirep,state,docs,store,node,unassigned.reason

# 节点资源
GET _nodes/stats/jvm,thread_pool,breaker,fs,indices?pretty
GET _nodes/hot_threads?threads=10&interval=1s&snapshots=10&type=cpu
GET _tasks?detailed=true&actions=*search*&group_by=parents

# 分配与恢复
GET _cluster/allocation/explain?pretty
GET _cat/recovery?v&active_only=true&h=index,shard,time,source_node,target_node,files_percent,bytes_percent

# 单查询
GET orders/_search?profile=true
```

### 4.4 慢查询日志：按分片记录，query 与 fetch 分开

所有慢日志阈值默认都是 `-1`（关闭），需要显式开启：

```json
PUT orders/_settings
{
  "index.search.slowlog.threshold.query.warn": "10s",
  "index.search.slowlog.threshold.query.info": "2s",
  "index.search.slowlog.threshold.fetch.warn": "1s",
  "index.search.slowlog.threshold.fetch.info": "500ms",
  "index.indexing.slowlog.threshold.index.warn": "10s",
  "index.indexing.slowlog.source": 1000
}
```

| 配置 | 默认 | 说明 |
| --- | --- | --- |
| `index.search.slowlog.threshold.query.*` | `-1` | query phase 超过阈值记录，**按分片**各记一条 |
| `index.search.slowlog.threshold.fetch.*` | `-1` | fetch phase 超过阈值记录 |
| `index.indexing.slowlog.threshold.index.*` | `-1` | 单条文档建索引超过阈值记录 |
| `index.indexing.slowlog.source` | `1000` | 日志里截取的 `_source` 字符数；`false/0` 关闭，`true` 全量 |
| `index.indexing.slowlog.reformat` | `true` | 把 `_source` 压成单行 |

日志 logger 为 `index.search.slowlog.query` / `index.search.slowlog.fetch` 与 `index.indexing.slowlog`。**一条搜索慢日志只代表一个分片的 query 或 fetch 慢**，端到端慢还要看协调节点与网络；反过来，客户端慢而 slowlog 干净，先查排队、fetch 传输与网络。

### 4.5 工具边界

- `_nodes/hot_threads` 是**采样**（默认 500ms、3 个最忙线程、10 次快照），抓不到瞬时尖峰；要抓毛刺用 `type=block`/`type=wait` 或连续采样。
- `_tasks` 只到「分片级任务」，看不到 query 内部子句；细粒度必须 `_profile`。
- `_profile` 是真实执行且开销高，不要在生产对高频查询常开；用一次代表性请求即可。
- `_cat` API 适合人看，不适合高频程序轮询；监控应走 `_nodes/stats`/`_cluster/health` 的 JSON 接口并做差分。
- Stack Monitoring 看趋势，slowlog/profile 看单点，两者不能互相替代。

---

## 5. 熔断与内存：堆里到底记了什么账

**结论**：ES 的熔断器是**父子层级**的堆内存预算系统——父熔断器管总账，子熔断器分别管 fielddata、request、in-flight 等专项。熔断触发说明「这次操作申请的内存会让节点超过预算」，它是**保护机制**，不是限流；把限额调大只是把失败点从「熔断异常」推迟到「OOM」。

### 5.1 熔断器层级与默认值

```mermaid
flowchart TD
    P["parent breaker<br/>indices.breaker.total.limit<br/>默认 95%（real memory）"] --> F["fielddata<br/>40%"]
    P --> R["request<br/>60%"]
    P --> I["in-flight requests<br/>100%"]
    P --> A["accounting<br/>100%"]
    P --> C["custom / eql / model inference<br/>50% 等"]
```

| 熔断器 | 设置 | 默认 | 记账对象 |
| --- | --- | --- | --- |
| parent | `indices.breaker.total.limit` | 95%（`use_real_memory=true`）/ 70%（`false`） | 所有子熔断器之和 |
| fielddata | `indices.breaker.fielddata.limit` | 40%（overhead 1.03） | `text` 字段的 fielddata、全局序数 |
| request | `indices.breaker.request.limit` | 60%（overhead 1.0） | 聚合桶、排序缓冲、BigArrays、脚本 |
| in-flight | `network.breaker.inflight_requests.limit` | 100%（overhead 2.0） | 请求/响应体在途字节 |
| accounting | `indices.breaker.accounting.limit` | 100% | Lucene 段/reader 的堆内记账 |
| script compilation | `script.max_compilations_rate` | `150/5m` | 脚本编译频率（不是内存） |

**关键细节**：`indices.breaker.total.use_real_memory` 默认 `true`，父熔断器用 JVM 真实内存（而不是各子熔断器估算值之和）判断；此时 total 默认是 95%。如果设为 `false`，total 默认回到 70%——**网上常见的「70% 总熔断」是 `use_real_memory=false` 时的口径，不是当前默认**。

### 5.2 parent breaker：真实内存与 G1 兜底

**机制**：`HierarchyCircuitBreakerService#checkParentLimit` 先比较 `MemoryUsage.totalUsage` 与父限额；在 `use_real_memory=true` 时，它还会通过 G1 的 over-limit 策略尝试「分配半区大小的数组触发 young GC、必要时 `System.gc()`」来回收内存，仍超限才抛 `CircuitBreakingException`。异常消息形如：

```text
[parent] Data too large, data for [<http_request>] would be [1234567890/1.1gb],
which is larger than the limit of [996147200/950mb], real usage: [...],
new bytes reserved: [...], usages [request=..., fielddata=..., ...]
```

**边界**：父熔断器是最后一道防线，触发时整个请求失败（HTTP 429）；G1 兜底会带来 STW 停顿，频繁触发说明堆已经不够或查询太贪。

### 5.3 fielddata breaker：text 聚合的代价

**机制**：对 `text` 字段做排序/聚合时，ES 要把词条加载成堆内正排（fielddata），按字段记账；`fielddata.limit` 默认 40% 堆。未显式开启 fielddata 会直接报 `Fielddata is disabled on text fields by default`；开启后超过限额则抛 `CircuitBreakingException`（`Data too large, data for [fielddata]`）。

**处置**：
1. 优先改用 `keyword` 子字段 + doc values（落盘，不进 fielddata）；
2. 必须用 text fielddata 时，限制字段基数、只对必要字段开启、加 `eager_global_ordinals` 预热；
3. 不要靠调大 `fielddata.limit` 解决——那只是把 OOM 推后。

### 5.4 request breaker：聚合、排序与脚本

**机制**：聚合桶、排序缓冲、脚本、`BigArrays` 都记在 request breaker 上；默认 60% 堆。高基数 `terms`、深层 `nested` 聚合、超大 `size` 是最常见的触发者。

**配套限流**：`search.max_buckets` 默认 **65536**，单个聚合请求的桶数超过即报 `too_many_buckets_exception`，这是独立于熔断的「桶数保护」。

**处置**：降低聚合基数（先 filter 再聚合）、用 `composite` 分页、减小 `size`、避免 `script` 聚合；调大 request limit 只在确认「堆还有余量且查询确实需要」时做。

### 5.5 BigArrays：页式数组与「堆外记账」的真相

**结论**：`BigArrays` 是 ES 对大数组的封装——超过页大小的数组会被拆成多个页（`PageCacheRecycler` 复用，常见页大小 16KB），并通过 **request breaker** 以 `<reused_arrays>` 标签记账。

**机制**（9.5 源码）：

- 构造时传入 `breakerName`，`CircuitBreakerService#getBreaker(breakerName)` 取得对应熔断器；`BigArrays.NON_RECYCLING_INSTANCE` 用的是 `CircuitBreaker.REQUEST`。
- 分配大数组前按估算大小 `adjustBreaker(estimate, false)` 预检，超限抛 `CircuitBreakingException`；小数组先分配再 `validate` 按实际大小记账；数据已创建但熔断抛出时仍补记字节，保证 `close` 时账目一致。

**边界（重要纠正）**：`BigArrays` 的页仍然是**堆内** `byte[]`/`long[]`，不是堆外内存；它绕开的是「普通对象分配不计账」的问题，由 breaker 显式记账。真正的堆外内存是 Netty direct buffer，由 `network.breaker.inflight_requests` 记账。把 BigArrays 说成「堆外内存」是常见误读。

### 5.6 熔断日志怎么读

```json
GET _nodes/stats/breaker?pretty
```

输出里看四个字段：`limit_size_in_bytes`（限额）、`estimated_size_in_bytes`（已记账）、`overhead`（估算放大系数）、`tripped`（累计触发次数，父熔断器看 `parent`）。先看哪个 breaker 的 `tripped` 在涨，再回到请求类型：fielddata 涨 → text 聚合；request 涨 → 聚合/排序/脚本；parent 涨而子项不高 → 多类请求叠加或真实内存超限。**熔断次数是「症状指标」，不是「根因指标」。**

### 5.7 边界：熔断保护的是节点，不是集群

- 熔断只阻止「本节点继续申请内存」，不会让请求自动降级；客户端要处理 429 并退避。
- 调大限额会让单节点撑更久，但会让故障从「可恢复的请求失败」变成「节点 OOM / GC 死亡」，影响副本与选主。
- 正确的顺序永远是：先减少内存申请（查询/mapping/聚合），再评估加堆或加节点，最后才动限额。

---

## 6. 常见故障案例：现象 → 根因 → 处置

**结论**：ES 的故障可以按「集群状态、写入、内存、IO、分片分布、元数据、选主、恢复」八类归位。每一类都有固定的第一现场命令；**先拿证据确认类别，再执行处置**，不要一上来就重启或调参。

### 6.1 集群 red / yellow

| 现象 | 根因 | 处置 |
| --- | --- | --- |
| red：主分片 unassigned，部分数据不可读 | 节点下线、磁盘水位、分配被禁用、分片损坏、`allocate` 过滤 | 先 `_cat/shards` + `_cluster/allocation/explain` 看 `unassigned.reason` 与 decider；恢复节点/清磁盘/解除 `index.routing.allocation.enable=none`；损坏分片评估 `allocate_stale_primary`（可能丢数据） |
| yellow：副本 unassigned，读写正常但无冗余 | 单节点、副本数 > 可用节点数、awareness 限制、磁盘水位 | 加节点；临时降副本只是「改颜色」不解决问题；检查 `same_shard`、`awareness`、`disk_threshold` |
| 大面积 red 且节点都在 | master 认为节点失联、网络分区、`cluster.routing.allocation.enable` 被改 | 查 `_cluster/health` 的 `number_of_pending_tasks`、master 日志；不要急着重启所有节点 |

```json
GET _cat/shards?v&h=index,shard,prirep,state,node,unassigned.reason
GET _cluster/allocation/explain
{
  "index": "orders",
  "shard": 0,
  "primary": true
}
```

**边界**：`allocate_empty_primary` 会让分片以空数据启动，等于接受数据丢失；只在确认原分片不可恢复时使用。**red 不等于「全丢」**，先确认是哪个索引、哪个分片。

### 6.2 写入 429：`es_rejected_execution_exception`

**现象**：bulk 返回 429，`items[].status=429`，错误类型 `es_rejected_execution_exception`；写入吞吐突然下降。

**根因**：write 线程池队列满（历史默认队列 10000，线程数约等于核数；9.1 起 bulk 协调另走 `write_coordination` 池，9.2 起 write 队列按处理器数放大为 `max(10000, procs×750)`，两者都要看 `thread_pool.*.rejected`）。常见触发：客户端并发过高、bulk 太大、merge/refresh 占满 IO、分片太少导致单分片排队、节点 CPU 饱和。

**处置**：
1. 客户端**指数退避重试**，不要立即重试（重试风暴会让队列更满）；
2. 降低并发或减小 bulk，找到「吞吐平台」而不是「队列上限」；
3. 增加分片/节点，让写入并行度上去；
4. 检查 merge/refresh 是否在抢 IO（`_nodes/stats/indices/merge`、`refresh`）；
5. 长期方案是扩容与建模优化，不是调大队列。

```json
GET _nodes/stats/thread_pool,indices/indexing,indices/merge?pretty
```

**边界**：调大 write 队列只会让请求在内存里排更久，延迟更高、OOM 风险更大；队列是「缓冲」，不是「容量」。

### 6.3 circuit breaker：parent / fielddata / request

| 类型 | 典型报错 | 根因 | 处置 |
| --- | --- | --- | --- |
| parent | `[parent] Data too large` | 多类请求叠加，或真实堆内存超 95% | 降低并发/聚合规模；查 `_nodes/stats/breaker` 与 GC；最后才评估加堆 |
| fielddata | `Data too large, data for [fielddata]` | text 字段聚合/排序打开 fielddata | 改 `keyword` + doc values；限制基数 |
| request | `Data too large, data for [request]` | 高基数聚合、大 `size`、脚本 | 降基数、`composite`、减小 `size`、去脚本 |
| in-flight | `Data too large, data for [<http_request>]` | 请求/响应体过大、并发过高 | 减小返回字段与批量、限制并发 |

**边界**：熔断是「节点自我保护」，不是「查询写错了」的同义词；同样的查询在小数据量下不触发，数据涨上来才触发——要按增长后的基数评估。

### 6.4~6.6 内存与 IO：fielddata、GC、merge

| 案例 | 现象 | 根因 | 处置 |
| --- | --- | --- | --- |
| fielddata OOM | 堆持续上涨、fielddata breaker 频繁触发、最终 OOM 或长 GC | 高基数 `text` 字段开 `fielddata:true` 做聚合/排序；fielddata 常驻堆，全局序数按段加载 | 改 `keyword` 子字段；限制字段与时间范围；`_nodes/stats/indices/fielddata` 找最大字段；重启只能暂时清空 |
| GC 停顿 | P99 周期性尖刺、`gc.collectors.old.collection_time_in_millis` 增长、heap 高位 | 堆过大（单次 Full GC 长）、fielddata/聚合/分片元数据多、分配速率高、swap | 降低堆内常驻；检查 swap；必要时把堆从 31GB 降到 16GB 并扩大 page cache；**别用「调大堆」治 GC** |
| 段合并 IO 打满 | `iostat` 的 `%util` 接近 100、写入与查询同时变慢 | refresh 太频繁、导入后集中 merge、高峰 forcemerge、磁盘 IOPS 不足 | 降 refresh；只读索引低峰 forcemerge；机械盘限制 merge 线程；换 SSD/NVMe |

### 6.7 分片不均 / hot shard

**现象**：某节点 CPU/IO 明显高于其他节点，查询长尾集中；`_cat/shards` 显示某分片 docs/store 远大于其他。

**根因**：routing 倾斜（少数 routing 值数据多）、时间序列索引「当天索引」写入集中、分片数不能整除节点数、`awareness`/`filter` 限制、大分片未 rebalance。

**处置**：`_cat/allocation?v` 看每节点分片与磁盘；用 `_cluster/reroute` 手动迁移（谨慎）；调整 routing 或改用复合 routing；对时间序列用 rollover 让写入分散到多个索引；必要时 split 大分片。

**边界**：`_cat/shards` 的 `store` 是磁盘占用，不等于查询热度；热点要看 `_nodes/stats/indices/search` 的 `query_total` 与 `query_time_in_millis` 按节点分布。

### 6.8 mapping 爆炸

**现象**：cluster state 越来越大、master 发布变慢、创建索引/更新 mapping 超时；`_nodes/stats/indices/segments` 的 `memory_in_bytes` 高。

**根因**：动态 mapping 把每个新字段都加进 mapping（如日志里的 JSON 键、用户自定义标签）；`index.mapping.total_fields.limit` 默认 **1000**，接近上限时写入报 `Limit of total fields [1000] has been exceeded`。

**处置**：`dynamic: strict/false`；用 `flattened` 类型收纳未知键；用 `runtime field` 代替物化字段；清理无用字段并 reindex；不要靠调大 `total_fields.limit` 掩盖问题。

### 6.9 shard 过多导致集群状态慢

**现象**：`_cluster/health` 的 `number_of_pending_tasks` 长期非零；创建索引、更新设置、节点加入都很慢；master CPU 高但数据节点不高。

**根因**：分片数过多（每天一个索引、副本过多、小分片），cluster state 与 master 发布/确认开销随分片数增长；`cluster.max_shards_per_node` 默认 1000 只是硬上限，不是健康线。

**处置**：用 ILM + rollover 合并小索引；shrink 小分片；减少副本；删除空索引；按经验上限「每 GB 堆 < 20 分片」重新规划；不要把 `cluster.max_shards_per_node` 当成扩容手段。

### 6.10 脑裂与 master 选举卡住

**现象与根因**：集群无 master、`_cat/master` 为空或频繁切换；常见原因是 master-eligible 节点少于 quorum（voting configuration 的多数派）、网络分区、master 长时间 GC、`cluster.initial_master_nodes` 配置错误形成两个集群、磁盘故障导致状态无法持久化。

**处置**：确认 master-eligible 节点数与 voting configuration；恢复网络/节点；查 master 日志与 GC；**不要删除数据目录**；`cluster.initial_master_nodes` 只用于首次引导，形成集群后应移除。7.x 起 Zen2 已移除 `minimum_master_nodes`，不存在「配一个数就防脑裂」的说法，机制见 [集群架构、分片与选主](architecture-and-cluster.md)。

### 6.11 replica 恢复慢

**现象与根因**：节点重启/扩容后 yellow 持续很久、`_cat/recovery` 的 `bytes_percent` 缓慢上升；常见原因是分片太大、恢复限速（`indices.recovery.max_bytes_per_sec` 默认 **40mb**，按节点算）、并发恢复 2、网络/磁盘瓶颈、translog 缺失导致全量 peer recovery。

**处置**：`GET _recovery?human&detailed=true` 看是 `peer` 还是 `snapshot`、`translog` 还是 `file`；在带宽允许时临时提高 `indices.recovery.max_bytes_per_sec`（每节点）；避免同时恢复大量索引；控制单分片大小；保证 `index.translog.retention.size` 足够，让重启后能做 ops-based 恢复。

---

## 7. 慢查询定位方法论：一个完整案例

**结论**：慢查询定位的顺序是固定的——**先用 slowlog 判断慢在 query 还是 fetch，再用 profile 判断是查询结构、扇出、聚合基数还是 fetch 数据量，最后才改写**。跳过 slowlog 直接 profile 高频查询，既贵又容易看错。

### 7.1 五步法

| 步骤 | 动作 | 产出 |
| --- | --- | --- |
| 1 确认范围 | 单查询慢、某类查询慢、还是全集群慢？对齐时间线与变更 | 排除发布/导入/备份等外因 |
| 2 看 slowlog | query 阈值 vs fetch 阈值，哪个分片、哪个索引 | 慢在 query 还是 fetch |
| 3 看 profile | `query`/`rewrite`/`collector` 占比 | 慢在哪个子句/阶段 |
| 4 归因 | 查询结构、分片扇出、聚合基数、fetch `_source` | 对应手段 |
| 5 改写与回归 | 改写后 profile 对比 + 压测 + 监控 | 可量化的改善 |

### 7.2 决策树

```mermaid
flowchart TD
    A["慢查询"] --> B{"slowlog 有记录?"}
    B -->|"无"| C["排队/网络/协调节点<br/>_tasks + 客户端埋点"]
    B -->|"query 慢"| D{"profile: rewrite 高?"}
    D -->|"是"| E["通配/前缀/regexp/大 terms<br/>改写查询"]
    D -->|"否"| F{"单分片慢还是所有分片慢?"}
    F -->|"所有分片"| G["扫描文档多<br/>filter / 减少字段 / analyzer"]
    F -->|"少数分片"| H["routing / 热点分片 / 大分片<br/>_cat/shards"]
    B -->|"fetch 慢"| I{"返回条数/字段多?"}
    I -->|"是"| J["_source 过滤 / fields / 减小 size"]
    I -->|"否"| K["磁盘读 / stored fields<br/>page cache / IO"]
    B -->|"聚合慢"| L["基数与 fielddata<br/>keyword + doc values + composite"]
```

### 7.3 完整案例：商品搜索 P99 从 80ms 涨到 2.3s

**现象**：商品搜索接口 P99 从 80ms 涨到 2.3s，QPS 没变，代码没发布；集群 green，CPU 60%。（以下数字是排障记录的量级抽象，用于展示方法，不是某一集群的精确快照。）

**第 1 步：slowlog**。query 阈值 1s，日志显示 24 个分片里有 24 条 query 慢日志（1.8~2.1s），fetch 日志少量（200~300ms）。说明**慢在 query phase，且所有分片都慢**，不是单分片热点。

**第 2 步：profile**。对一条代表性请求开 profile：

```json
GET products/_search
{
  "profile": true,
  "from": 9000,
  "size": 50,
  "query": {
    "bool": {
      "must": [ { "wildcard": { "title": "*phone*" } } ],
      "filter": [ { "term": { "status": "on_sale" } } ]
    }
  },
  "aggs": { "brands": { "terms": { "field": "brand", "size": 100 } } }
}
```

profile 显示：

| 指标 | 数值 | 解读 |
| --- | --- | --- |
| `rewrite_time` | 1.2s | 前导通配重写成大量词条，重写本身爆炸 |
| `query[0].time_in_nanos` | 1.5s | wildcard 逐词条扫描 |
| `collector` | 400ms | `from=9000` 让每分片保留 9050 个候选 |
| 聚合 | 300ms | `brand` 是 text 字段，开了 fielddata |
| fetch | 250ms | 返回整条 `_source`（含大描述字段） |

**第 3 步：归因**。四个问题叠加：
1. `wildcard *phone*` 前导通配无法用词典前缀，退化为逐词条/逐文档；
2. `from=9000` 深分页，24 个分片 × 9050 个候选，协调节点归并压力大；
3. `brand` 是 `text`，聚合走 fielddata，堆与 CPU 都吃紧；
4. `_source` 全量返回，fetch 传输与反序列化偏慢。

**第 4 步：改写**。

```json
GET products/_search
{
  "size": 50,
  "track_total_hits": false,
  "_source": ["product_id", "title", "price"],
  "query": {
    "bool": {
      "filter": [
        { "term": { "status": "on_sale" } },
        { "match": { "title": "phone" } }
      ]
    }
  },
  "sort": [ { "updated_at": "desc" }, { "product_id": "asc" } ],
  "search_after": [ "2026-11-30T09:00:00Z", "p_123456" ],
  "aggs": {
    "brands": { "terms": { "field": "brand.keyword", "size": 20 } }
  }
}
```

同时把 `brand` 改为 `keyword` 子字段（`ignore_above`），把 `from/size` 翻页改成 `search_after`，并对 `title` 用 `match` 代替前导通配（若必须支持子串，写入时加 ngram 字段）。注意 mapping 变更不能原地改：需新建索引 + reindex + 别名切换才能上线。

**第 5 步：验证**。同一请求 profile：`rewrite_time` 降到 3ms，query 80ms，collector 20ms，fetch 40ms；P99 回落到约 150ms（组件耗时之和之上再加网络与排队）。回归时对比压测基线与 slowlog 条数，确认没有把慢查询转移到其他接口。

**通用结论**：`rewrite_time` 高改查询；所有分片都慢就减少扫描；`collector` 高就治深分页；聚合慢/堆涨就换 keyword + 降基数；fetch 慢就减字段与 `size`。

---

## 8. 调优的反面：五个「看起来有用」的坏主意

**结论**：ES 调优的坑大多来自「把保护机制当成瓶颈」。下面五个动作在短期内可能让某个指标变好，但会把问题转移到更贵的地方。

### 8.1 盲目 forcemerge

**看起来有用，实际代价**：段少了查询更快、磁盘更省，但 forcemerge 要重写所有段，峰值磁盘接近 2 倍、持续大量 IO；对活跃索引 forcemerge 后，新写入又产生新段，旧的大段无法再合并删除标记，查询反而更慢。

**正确做法**：只对**不再写入**的索引、在低峰执行一次 `max_num_segments=1`；日常靠 refresh 策略与 merge 策略控制段数，而不是反复 forcemerge。

### 8.2 盲目加副本

**看起来有用，实际代价**：读吞吐与可用性上去了，但每个副本都要同步建索引，写放大 N 倍、磁盘 ×(1+N)、恢复/重平衡数据量翻倍；副本不能提升单次查询速度（除非并发读打满主分片）。

**正确做法**：先确认瓶颈是「读并发」还是「单查询慢」。读并发不足加副本；单查询慢要优化查询与分片，副本救不了。

### 8.3 盲目调大 `max_result_window`

**看起来有用，实际代价**：终于能翻到第 5 万条，但每个分片要保留 `from+size` 个候选，协调节点要归并 `分片数 × (from+size)` 个排序值，堆与 CPU 按乘积增长，深翻页会拖垮集群。

**正确做法**：用 `search_after` + PIT 做「下一页」，或用 `scroll` 做离线导出；产品上避免「跳到第 N 页」。

### 8.4 把 refresh 设到 1s 以下

**看起来有用，实际代价**：写入后更快可见，但每次 refresh 生成一个新段，段数量爆炸 → merge 压力、文件句柄、查询变慢；`refresh_interval: 1ms` 等于每个请求都 refresh，写入吞吐断崖。

**正确做法**：默认 `1s` 已经足够；需要「写完立刻查」用 `refresh=wait_for`（最多等一个 `refresh_interval`，默认 1s，且受 listener 上限约束），或按 `_id` GET（实时 GET 走 translog）。导入期用 `-1`，日志类用 `30s`。

### 8.5 堆开太大

**看起来有用，实际代价**：缓存更多、GC 更少，但超过压缩 oops 阈值后引用变 8 字节，同样数据占更多堆；堆越大 Full GC 越慢；page cache 变小，查询物理读上升；堆外内存被挤压，可能 swap/OOM。

**正确做法**：搜索节点 16~30GB 堆 + 尽可能大的 page cache；写入节点可略高但不超过 31GB；用 `_nodes/stats/jvm` 与 GC 日志验证，而不是凭感觉。

**另外三个同源反模式**：为「减少分片」把索引 shrink 到很小（元数据与扇出反而增加）；关闭熔断器「避免报错」（把可恢复的 429 变成 OOM）；把所有字段 `doc_values:false`（排序/聚合全部失效）。它们的共同错误都是「把保护机制当成瓶颈」。

---

## 9. 运维底盘：swap、mlock 与 bootstrap checks

> 本节是操作系统与部署层的前置条件，数值随发行版与官方文档版本变化；生产以当前版本的 bootstrap checks 输出为准。

### 9.1 禁用 swap 与锁定内存

| 项 | 做法 | 原因 |
| --- | --- | --- |
| swap | 关闭 swap，或 `vm.swappiness=1` | 堆被换出会让查询出现毫秒~秒级断崖；GC 也依赖内存访问延迟 |
| `bootstrap.memory_lock: true` | 启动时 `mlockall` 锁定堆 | 防止堆被换出；需要 `ulimit -l unlimited` 或 systemd `LimitMEMLOCK=infinity` |
| 容器 | 堆 ≤ 容器 memory limit 的 50% | 容器内“总内存”是 cgroup 限额，不是宿主机内存 |

**注意**：`bootstrap.memory_lock` 失败会导致节点启动失败（生产模式），不是静默降级；先确认 memlock 限额。

### 9.2 内核与资源限制

| 项 | 常见值 | 说明 |
| --- | --- | --- |
| `vm.max_map_count` | 历史文档 262144；9.x 文档示例给到 1048576 | Lucene 用 mmap 打开大量段文件，太低会 `Map failed`；以当前文档与发行版为准 |
| 文件描述符 | ≥ 65535 | 每个段/分片/连接都占 fd |
| 线程数 | ≥ 4096 | 搜索/写入/merge/网络线程 |
| `net.ipv4.tcp_retries2` | 适当调低 | 更快发现节点/网络故障（按官方建议与网络环境评估） |

### 9.3 bootstrap checks 与文件系统

生产模式（`discovery.type` 非 single-node、绑定非 loopback）启动时会执行 bootstrap checks：堆大小、`max_map_count`、fd、线程数、memory lock、发现配置等。**检查失败会拒绝启动**，这是「让配置错误在启动时暴露」，而不是运行时随机故障。数据盘用本地 SSD/NVMe，避免 NFS 承载数据目录；读写混合节点关注 IOPS 而不只是容量；容器部署要给 page cache 留空间——cgroup 的 memory limit 包含 page cache，堆开满会触发 cgroup OOM。

---

## 10. 面试高频：速答表

### 10.1 ES 变慢怎么排查（四段式）

> **结论**：先分层定位——集群颜色/分配 → 节点资源（CPU/IO/GC/线程池）→ 请求（slowlog/`_tasks`）→ 单查询（profile），不要一上来就调参数。
> **机制**：`_cluster/health` 排除 red/yellow 与未分配分片；`_nodes/stats` 看 heap、GC、thread_pool rejected、breaker、merge；slowlog 区分 query 与 fetch；profile 看 rewrite/query/collector；最后判断是查询结构、扇出、聚合基数还是 fetch 数据量。
> **边界**：slowlog 按分片记录，不代表端到端；profile 只反映单分片且开销高；监控是趋势，不能替代单点证据。
> **实践**：先对齐「发布/导入/备份/大促」时间线；多数「突然变慢」能在变更线上找到交点。

### 10.2 写入瓶颈在哪（四段式）

> **结论**：写入瓶颈按概率排序是——mapping/字段太多、bulk 太小或并发不当、refresh/merge 抢 IO、副本同步、translog fsync。
> **机制**：每条文档都要 analyze、写倒排/doc values、追加 translog；bulk 摊薄固定开销但不减少单文档工作；副本让写放大；refresh 产生段，merge 回收段，二者都是后台 IO。
> **边界**：`async` translog 与副本 0 是「牺牲可靠性/冗余换吞吐」，不是免费加速；429 是队列保护，不是容量。
> **实践**：先修 mapping（不搜的字段关索引），再压测 bulk 与并发到平台期，再看 merge/refresh 与磁盘 IOPS。

### 10.3 三个高频追问（表格速答）

| 问题 | 结论 | 机制与边界 | 实践 |
| --- | --- | --- | --- |
| 为什么堆不要超过 31GB | 保住压缩 oops，并给 page cache 留内存 | 零基压缩 oops 覆盖约 32GB 地址空间，超过后引用从 4 字节变 8 字节，对象膨胀、Full GC 更慢；31GB 不是性能最优点，16GB 堆 + 大缓存往往更快 | `GET _nodes/_all/jvm` 确认 `using_compressed_ordinary_object_pointers=true`；搜索节点优先缓存 |
| 分片多少合适 | 单分片 10~50GB、文档 < 2 亿；每 GB 堆 < 20 分片是早期经验上限，当前硬指标是 1000 非冻结分片/节点、3000 索引/GB 堆 | 分片是分配、恢复与查询扇出的单位；分片越多，cluster state、文件句柄、归并与堆元数据线性增长；主分片数不可改 | 按数据量算主分片，再用经验上限校验、按硬指标兜底，最后压测确认扇出 |
| 429 怎么处理 | 客户端退避 + 降并发/批次 + 提升并行度 | 429 是线程池队列满的保护，不是主动限流；立即重试会形成重试风暴，调大队列只会增加排队延迟与内存 | 指数退避 + 幂等 `_id`；压测找吞吐平台；扩容/加分片；监控 `thread_pool.write.rejected` |

### 10.4 速答表（20 题）

> 分工：这一节用一句话覆盖广度；§11 只对高频题展开「为什么 / 边界 / 追问」，不逐字重复本节。

| # | 问题 | 一句话答案 |
| --- | --- | --- |
| 1 | 堆最大多少 | 不超过物理内存 50%，且不超过压缩 oops 阈值（约 30~31GB） |
| 2 | 为什么留一半内存 | 给 page cache 缓存 Lucene 段，给堆外/线程/OS 留空间 |
| 3 | 单分片多大 | 10~50GB，文档 < 2 亿 |
| 4 | 每 GB 堆多少分片 | 经验上限 < 20 个（含副本）；硬指标 1000 非冻结分片/节点、3000 索引/GB 堆 |
| 5 | 磁盘怎么算 | 原始 × 膨胀 × (1+副本) × 余量 |
| 6 | 副本是备份吗 | 不是，快照才是 |
| 7 | bulk 多大 | 5~15MB 起步，倍增到平台期 |
| 8 | 导入期怎么调 | `refresh_interval=-1`、副本 0、必要时 translog async |
| 9 | index buffer 默认 | 堆的 10%，所有分片共享 |
| 10 | `index:false` 与 `doc_values:false` 区别 | 前者不建倒排（不能搜），后者不建列存（不能排序/聚合） |
| 11 | filter 与 must 区别 | filter 不算分、可缓存；must 算分 |
| 12 | 深分页为什么慢 | 每分片保留 `from+size` 候选，归并量 = 分片数 × 页深 |
| 13 | `track_total_hits:false` 省什么 | 省掉全量匹配计数，只维护 Top-K |
| 14 | text 聚合怎么办 | 用 keyword 子字段 + doc values，别开 fielddata |
| 15 | `search.max_buckets` 默认 | 65536 |
| 16 | parent 熔断默认 | 95%（`use_real_memory=true`）；false 时 70% |
| 17 | fielddata / request 熔断默认 | 40% / 60% |
| 18 | disk 水位默认 | low 85%、high 90%、flood 95%（带 max headroom） |
| 19 | 慢日志默认阈值 | 全部 `-1`（关闭），需显式开启 |
| 20 | `_profile` 能看端到端吗 | 不能，只看单分片 rewrite/query/collector/fetch，不含网络、排队与协调归并 |

---

## 11. 深挖追问

> 在 §10.4 速答结论之上，补追问链、边界与反例。

**Q1：ES 突然变慢，你的第一步是什么？**
先对齐时间线与变更（发布、导入、备份、扩容），再看 `_cluster/health` 与 `_cat/shards` 排除 red/yellow 和未分配；green 但慢则进 `_nodes/stats` 看 GC、thread_pool rejected、breaker、merge，再用 slowlog 分 query/fetch，最后 profile。

**Q2：为什么堆不能超过 31GB？**
压缩 oops 的地址空间上限约 32GB，超过后引用从 4 字节变 8 字节，对象占用膨胀、GC 更重；同时堆越大 page cache 越小。官方给 26GB 安全/30GB 部分系统，工程取 30~31GB 为上限。

**Q3：分片数怎么定？**
按「总数据量 / 40GB」估主分片，再用「总分片数 / 堆 GB < 20」这个早期经验上限校验（当前硬指标是 1000 非冻结分片/节点、3000 索引/GB 堆），并考虑节点数与增长；主分片不可改，宁少勿多，后续 split。

**Q4：429 是限流吗？**
不是主动限流，是线程池队列满的拒绝（`es_rejected_execution_exception`）。处理是客户端退避、降并发/批次、增加并行度；调大队列只会延迟更高。

**Q5：熔断触发说明什么？**
说明本次操作申请的内存会让节点超过预算；它是节点保护。要看是哪个 breaker（fielddata/request/parent）并减少内存申请，而不是调大限额。

**Q6：`indices.breaker.total.limit` 默认 70% 还是 95%？**
当前默认 95%，因为 `indices.breaker.total.use_real_memory=true`；只有把它设为 false 时默认才是 70%。「70% 总熔断」是旧口径。

**Q7：磁盘 70% 水位对吗？**
不对。9.5 默认 low 85%、high 90%、flood 95%，且 low/high/flood 还有 200GB/150GB/100GB 的 max headroom；70% 不是 9.5 的默认值，仅见于更早版本的口径。

**Q8：慢日志为什么按分片记？**
query/fetch 在分片级执行，每个分片独立计时并各写一条；协调节点的排队、归并与网络不在 slowlog 里，所以端到端要结合客户端埋点与 `_tasks`。

**Q9~Q20 追问速览**（每题一句，展开见对应章节）：

| # | 问题 | 一句话答案 |
| --- | --- | --- |
| 9 | `_profile` 开销大吗 | 大，真实执行、只看单分片，适合代表性请求单次使用 |
| 10 | forcemerge 能让查询一直快吗 | 不能，只对只读索引有意义；活跃索引会制造无法回收删除标记的大段 |
| 11 | 加副本能提升写入吗 | 不能，副本让写放大；提升的是读并发与可用性 |
| 12 | `refresh_interval` 设 1ms 会怎样 | 段数量爆炸、merge 压力与 fd 上升，写入吞吐断崖 |
| 13 | 为什么 text 聚合会 OOM | fielddata 是堆内正排 + 全局序数，基数即唯一词条数 |
| 14 | BigArrays 是堆外内存吗 | 不是，页仍在堆内，只是由 request breaker 以 `<reused_arrays>` 记账 |
| 15 | `search.max_buckets` 与 request breaker 的关系 | 前者限桶数（65536），后者限堆字节；两者独立 |
| 16 | red 与 yellow 的区别 | red = 主分片缺失、部分数据不可用；yellow = 副本缺失、无冗余 |
| 17 | 副本恢复为什么慢 | 默认 40MB/s/节点、并发 2、分片大、网络/磁盘瓶颈、translog 不足 |
| 18 | 还能靠 `minimum_master_nodes` 防脑裂吗 | 不能，7.x 已移除；Zen2 用 voting configuration 多数派 |
| 19 | `_source:false` 有什么风险 | reindex/update/高亮/脚本等依赖原始文档的功能失效 |
| 20 | 容量规划最容易漏什么 | 索引膨胀、merge 峰值、副本恢复流量与 page cache |

---

## 12. 参考资料

### 官方文档（elastic.co/docs，2026-11 核验）

- Circuit breaker settings（total 95%/70%、fielddata 40%、request 60%、inflight 100%、overhead）：<https://www.elastic.co/docs/reference/elasticsearch/configuration-reference/circuit-breaker-settings>
- Cluster-level shard allocation and routing（disk 85/90/95、headroom 200/150/100GB、recovery 并发 2/2/4）：<https://www.elastic.co/docs/reference/elasticsearch/configuration-reference/cluster-level-shard-allocation-routing-settings>
- JVM settings（堆 ≤ 50%、compressed oops 26GB/30GB、Xms=Xmx）：<https://www.elastic.co/docs/reference/elasticsearch/jvm-settings>
- Important system configuration（swap、memory lock、max_map_count、fd 65535、线程 4096）：<https://www.elastic.co/docs/deploy-manage/deploy/self-managed/important-system-configuration>
- Index settings: slow log（阈值默认 -1、query/fetch、source 1000）：<https://www.elastic.co/docs/reference/elasticsearch/index-settings/slow-log>
- Search settings（`search.max_buckets` 65536、`indices.query.bool.max_clause_count` 动态）：<https://www.elastic.co/docs/reference/elasticsearch/configuration-reference/search-settings>
- Translog settings（durability=request、sync_interval=5s、flush_threshold_size=10GB）：<https://www.elastic.co/docs/reference/elasticsearch/index-settings/translog>
- Index recovery settings（max_bytes_per_sec=40mb/节点、file chunks=2、operations=1）：<https://www.elastic.co/docs/reference/elasticsearch/configuration-reference/index-recovery-settings>
- Tune for indexing/search speed（bulk 100 起倍增、index buffer 10%/512MB、filesystem cache、doc values）：<https://www.elastic.co/docs/deploy-manage/production-guidance/optimize-performance/indexing-speed>、<https://www.elastic.co/docs/deploy-manage/production-guidance/optimize-performance/search-speed>
- Cluster health / cat APIs / nodes stats / hot threads / tasks / profile：<https://www.elastic.co/docs/api/doc/elasticsearch/group/endpoint-cluster>、<https://www.elastic.co/docs/api/doc/elasticsearch/group/endpoint-cat>、<https://www.elastic.co/docs/api/doc/elasticsearch/operation/operation-nodes-stats>、<https://www.elastic.co/docs/api/doc/elasticsearch/operation/operation-nodes-hot-threads>
- Allocation explain：<https://www.elastic.co/docs/api/doc/elasticsearch/operation/operation-cluster-allocation-explain>
- Search your data: pagination（`max_result_window` 10000、`search_after`、PIT）：<https://www.elastic.co/docs/reference/elasticsearch/rest-apis/paginate-search-results>
- Mapping limits（total_fields 1000、nested_fields 100、nested_objects 10000）：<https://www.elastic.co/guide/en/elasticsearch/reference/current/mapping-settings-limit.html>

### 源码锚点（`elastic/elasticsearch` v9.5.0）

| 锚点 | 内容 | 核验状态 |
| --- | --- | --- |
| `HierarchyCircuitBreakerService#checkParentLimit` | 父熔断判定、`MemoryUsage`、G1 over-limit、`CircuitBreakingException` | 已核验（默认值 95%/70%、40%、60%、100%；overhead 1.03/1.0/2.0） |
| `HierarchyCircuitBreakerService#getBreaker` | 子熔断器查表；parent 单独构建 | 已核验 |
| `CircuitBreakerService#getBreaker/stats` | 抽象 API：取熔断器与统计 | 已核验 |
| `BigArrays#adjustBreaker` / `#overSize` | 页式数组、`<reused_arrays>` 记账、预检与补记 | 已核验 |
| `DiskThresholdSettings` | 85/90/95 与 max headroom 200/150/100GB、`threshold_enabled=true` | 已核验（`DiskThresholdDecider` 读取这些设置） |
| `HotThreads` | 默认 3 线程、500ms 采样、10 快照、CPU/TOTAL、忽略 idle | 已核验 |
| `SearchService` | 分片级 query/fetch/DFS 执行、`search.max_open_scroll_context=500`、`search.default_search_timeout=-1`、request breaker 与 search 线程池 | 已核验 |
| `SearchSlowLog` / `IndexingSlowLog` | 慢日志按分片/按文档输出，logger 为 `index.search.slowlog.*` 与 `index.indexing.slowlog` | 类名与行为按官方文档核验；9.x 包路径经过重构，未锁定具体文件路径 |
| `ThrottlingAllocationDecider` | 恢复并发限流（`node_concurrent_recoveries` 2、`node_initial_primaries_recoveries` 4） | 设置项已按官方文档核验；类文件路径未逐一核验 |

> 口径说明：`index.translog.flush_threshold_size` 的 10GB 为 9.5 文档口径，旧版本（7.x）默认 512MB；`vm.max_map_count` 的 262144 是长期历史要求，9.x 文档示例已给到 1048576，部署时以当前 bootstrap checks 与发行版为准。`index.merge.scheduler.max_thread_count`、write 线程池队列 10000、`index.mapping.total_fields.limit` 1000、`cluster.max_shards_per_node` 1000、`indices.breaker.accounting.limit=100%` 为长期稳定默认值，本文按 9.x 口径引用，未在 9.5 页面逐项复核；其余熔断与水位数值均已在 9.5.0 源码/文档核验。

---

## 附：一页速记

**容量**
1. 堆 ≤ 物理内存 50%，且 ≤ 压缩 oops 阈值（约 30~31GB）；另一半留给 page cache。
2. 单分片 10~50GB、文档 < 2 亿；每 GB 堆 < 20 分片是早期经验上限（硬指标 1000 非冻结分片/节点、3000 索引/GB 堆）；主分片按 2~3 年规划，宁少勿多。
3. 磁盘 = 原始 × 膨胀 × (1+副本) × 余量；副本不是备份；QPS 用 Little's law × 扇出算（200×12×30ms = 72 线程秒/秒）。

**写入**
4. 五段成本：路由 → 建索引 → translog → 副本 → refresh/merge；bulk 只摊薄固定开销。
5. 导入期 `refresh_interval=-1`、副本 0、日志类可 `translog async`（丢 5s）；mapping 精简优先。

**查询**
6. 成本 = 分片数 × 单分片 + 归并 + fetch；先 filter、再 routing、再减返回字段。
7. 前导通配/regexp/script 慎用；text 聚合用 keyword；深分页用 `search_after`；`track_total_hits:false`。

**熔断**
8. parent 95%（real memory）/70%（false）；fielddata 40%、request 60%、inflight 100%。
9. `search.max_buckets` 65536；BigArrays 是堆内记账不是堆外；熔断先减申请，别调限额。

**故障**
10. red/yellow 先 `_cat/shards` + `allocation/explain`；429 退避 + 降并发 + 扩容。
11. 水位 85/90/95；慢日志默认全关；profile 只看单分片。
12. 分片过多拖慢 cluster state；mapping 爆炸看 1000；恢复 40MB/s；五个反模式。

**一句话**
> ES 调优不是「把参数调大」，而是**让每个分片少扫一点、让每次请求少返回一点、让堆和 page cache 各司其职**；排障不是「重启试试」，而是用 slowlog、profile 与节点指标把「慢在哪一段」变成证据。

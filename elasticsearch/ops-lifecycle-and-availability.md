# 索引生命周期、快照、CCR 与高可用运维
> 一句话概括：ES 的数据不会自己变老，也不会自己灾备——**ILM 决定"何时搬到更便宜的层、何时删"，快照决定"删错了/机房没了怎么回来"，CCR 决定"另一个集群要有一份可读副本"，高可用部署决定"坏一个节点/机架时谁接管"**；
> 这四件事共享同一个前提：副本只防节点故障，不防误删、逻辑错误与机房级灾难，所以必须组合设计，缺一项就有一类故障没有兜底。

预计阅读时间：大约 90 分钟

所属主题：[Elasticsearch 常见面试题总结](summary.md)

版本基线：Elasticsearch **9.5**（2026-11-23 补丁 **9.5.7**）。9.6 已于 2026-11-23 在 Elastic Cloud Serverless 上线，ECH 与自建随后跟进；**8.19.26** 同日发布，仍在维护。9.0（2025-04）基于 Lucene 10、最低 JDK 21；9.5 引入 Columnar Mode 技术预览、VectorDB index mode、PromQL GA，以及 data stream lifecycle 的 frozen 转换 GA。默认值与 API 名称按 9.5 文档核实，源码锚点按 `elastic/elasticsearch` 的 `v9.5.0` 标签核对；**9.x 有几个类名与旧资料不同**，见文末更正说明。

---

## 0. 阅读路线
| 读者 | 建议阅读 | 关注点 |
| --- | --- | --- |
| 初级 / 刚接触 ES 运维 | 1、2.1~2.3、4.1~4.5、6.1~6.3 | 索引/数据流/别名、ILM 五阶段、快照怎么建怎么恢复、单节点为什么 yellow |
| 中级 / 日常开发与运维 | 全部，重点 1.4~1.6、2.4~2.7、3.3~3.5、4.6~4.8、9.1~9.4 | rollover 条件、`min_age` 起算点、挂载类型、恢复改名、磁盘水位与 unassigned |
| 高级 / 准备面试 | 2.4、2.7、3.4~3.6、4.3~4.5、5.3~5.5、6.3~6.5、7.4 | `min_age` 的坑、段级增量、CCR 提升、法定人数与 AZ 感知 |
| 选型 / 架构评审 | 1.1、3.5、4.8、5.5、6.5、7.1、8.6、第 10 章 | 成本模型、CCR 与快照取舍、单 AZ 边界、许可要求、升级不可回退 |

目录：

1. 索引组织：索引、数据流、别名与模板
2. ILM：五个阶段与动作
3. 冷热分层与可搜索快照
4. 快照与恢复
5. 跨集群复制（CCR）
6. 高可用部署
7. 从 8.19 升级到 9.x
8. 安全基线
9. 容量与运维 SOP
10. 边界与反例清单
高频追问集 / 参考资料与源码锚点 / 附：一页速记

---

## 1. 索引组织：索引、数据流、别名与模板
### 1.1 结论：三种"索引名"各管一件事
**结论**：索引是物理存储单位，数据流是面向时间序列的写入单位，别名是查询/写入入口。三者不是替代关系，而是分层：数据流底层是一串隐藏索引，对外只暴露一个名字；别名既能指向单索引，也能指向多索引并指定写索引。

| 概念 | 是什么 | 关键约束 |
| --- | --- | --- |
| 索引 | 主/副本分片 + 映射 + 设置 | 主分片数创建后不可改 |
| 数据流 | 按时间递增的后备索引 + 一个写索引 | 必须有 `@timestamp`；只能经模板创建；写入自动进写索引 |
| 别名 | 指向一个或多个索引的名字 | `is_write_index` 指定唯一写入口；可带 filter/routing |

**选型**：日志/指标等只追加、按时间查询的数据用数据流；需要精确控制每次滚动或非时间序列数据用索引 + 写别名；只想做零停机重建、灰度切换用别名。

### 1.2 数据流的物理形态
数据流不是特殊索引，而是普通索引的编排，命名固定：

```text
.ds-<data-stream-name>-<yyyy.MM.dd>-<generation>
.ds-logs-app-prod-2026.11.30-000042
```

- `.ds-` 前缀表示后备索引，Kibana 默认隐藏；日期是创建日；`generation` 六位递增；
- **最大 generation 就是写索引（write index）**；数据流名本身是查询别名，查询会扇出到所有后备索引；
- rollover 新建 generation+1 的索引，旧索引变只读；
- 创建方式：`PUT _data_stream/logs-app-prod`，或向匹配模板的名字写第一份文档自动创建；模板必须有 `"data_stream": {}`，映射必须有 `@timestamp`（`date` 类型），否则写入被拒。

**边界**：数据流为追加设计。按 `_id` 单条 update/delete 受限，改历史数据通常要走 `_update_by_query`/`_delete_by_query` 或 reindex，代价远高于普通索引。

### 1.3 别名与写索引
```json
# 建初始索引并指定写别名
PUT logs-app-000001
{ "aliases": { "logs-app": { "is_write_index": true } } }

# 按别名 rollover：新索引继承别名，旧索引 is_write_index 变 false
POST /logs-app/_rollover
{ "conditions": { "max_primary_shard_size": "50gb" } }
```

别名的能力：指向多索引（查询合并）、`filter`（多租户隔离）、`routing`（固定路由）、`is_write_index`（rollover 前提）。**数据流不要配 `index.lifecycle.rollover_alias`**，它的写索引由 generation 决定，rollover 由数据流自身完成。

### 1.4 索引模板：composable + component template
**结论**：9.x 的模板体系是**可组合模板**：`_index_template` 管"索引模式、优先级、由哪些组件组成"，`_component_template` 管可复用的 mappings/settings/aliases 片段。旧 `_template` 仍可用但不再推荐，二者不要混用。

| 能力 | `_index_template` | 旧 `_template` |
| --- | --- | --- |
| 组合复用 | `composed_of` 引用多个组件 | 不支持 |
| 优先级 | `priority` 数值大者优先 | `order` |
| 匹配规则 | 同一索引只应用一个最高优先级模板 | 可叠加多个 |
| 数据流 | 支持 `"data_stream": {}` | 不支持 |
| 预览 | `POST _index_template/_simulate_index/<name>` | 无同等能力 |

```json
PUT _component_template/logs-mappings
{ "template": { "mappings": { "properties": {
  "@timestamp": { "type": "date" },
  "message":    { "type": "text" },
  "service":    { "type": "keyword" }
} } } }

PUT _index_template/logs-template
{
  "index_patterns": ["logs-app-*"], "data_stream": {}, "priority": 200,
  "composed_of": ["logs-mappings"],
  "template": { "settings": {
    "index.number_of_shards": 1, "index.number_of_replicas": 1,
    "index.lifecycle.name": "logs-30d" } }
}
```

**边界**：模板只在创建索引时生效；改模板不会改已有索引的 mappings/settings，已有数据要改结构只能 reindex 或增量加字段。"我改的模板没生效"通常是因为优先级更高的模板赢了——先用 `_simulate_index` 看合并结果。

### 1.5 rollover 的触发条件
**结论**：rollover 在**任一 `max_*` 满足且所有 `min_*` 满足**时创建下一代索引。9.5 可用条件如下，**没有任何数值默认值**，必须至少写一个 `max_*`，空 rollover 动作非法。

| 条件 | 含义 | 备注 |
| --- | --- | --- |
| `max_age` | 从**索引创建时间**起算的年龄 | 设了 `origination_date` 也不改这个起算点 |
| `max_docs` | 索引总文档数（不含副本） | 上次 refresh 后的文档不计 |
| `max_size` | 所有主分片总大小 | **9.3 起弃用**，改用 `max_primary_shard_size` |
| `max_primary_shard_size` | 最大主分片大小 | 生产最常用 |
| `max_primary_shard_docs` | 最大主分片文档数 | 设到 2 亿以上无效 |
| `min_age` / `min_docs` / `min_size` / `min_primary_shard_size` / `min_primary_shard_docs` | 下限条件 | 与对应 `max_*` 配对 |

两个硬规则：**空索引默认不 rollover**（可用 `"min_docs": 0` 或 `indices.lifecycle.rollover.only_if_has_documents: false` 放开）；**任一主分片达到 2 亿文档强制 rollover**。

```json
# dry run：确认会滚到哪一代、满足哪个条件
POST /logs-app/_rollover?dry_run=true
{ "conditions": { "max_primary_shard_size": "50gb", "max_age": "1d" } }
```

**边界**：rollover 不搬数据、不改旧索引映射，只新建空索引并移动写指针。太频繁会产生大量小索引（分片/段/文件句柄开销），太稀疏则单分片过大、恢复慢。经验值：单主分片 10~50GB、单分片 < 2 亿文档，再按查询与保留周期定 `max_age`。

### 1.6 写入与查询路径
```mermaid
flowchart LR
    W["写入 logs-app-prod/_doc"] --> DS["数据流 logs-app-prod"]
    DS --> WI["写索引 .ds-...-000042"]
    DS -.->|查询扇出| B1[".ds-...-000041 只读"]
    DS -.->|查询扇出| B2[".ds-...-000040 只读"]
    WI --> P["主分片"] --> R1["副本"]
```

应用只认数据流名/别名，不认 `.ds-*` 物理名；否则 rollover 后会写到只读索引而报错。运维排查才用 `GET _data_stream/<name>` 看写索引与 generation。

**追问：rollover 后旧索引还能写吗？**
不能，只有最新 generation 可写。应用缓存物理索引名会在 rollover 后立刻收到写入被拒的错误，这是"只认别名"的直接理由。

### 1.7 TSDS 与 logsdb：两种索引模式怎么选
**结论**：TSDS（`index.mode: time_series`）和 logsdb（`index.mode: logsdb`）不是生命周期策略，而是**索引模式**：前者为「维度 + 指标」的时序数据优化存储与聚合，后者为「只追加日志」优化压缩与检索；两者都可以挂在数据流下，由 ILM/DSL 管 rollover 与保留，TSDS 还可配 downsampling。

| 维度 | TSDS | logsdb |
| --- | --- | --- |
| 适用数据 | metrics：`time_series_dimension` + `time_series_metric` | 日志/事件：message + 结构化字段 |
| 关键约束 | 必须有 `@timestamp`；维度基数要低；指标类型决定聚合口径 | 只追加；依赖 synthetic `_source` 与默认排序 |
| 存储优化 | 按 `_tsid` 聚簇、时序编码 | doc-value-only、synthetic source、压缩 |
| downsampling | 支持（ILM 或 DSL；DSL 侧 Stack 9.3+ Preview） | 不适用 |
| 典型生命周期 | ILM（分 tier）或 DSL | DSL 为主，也可 ILM |

**机制**：TSDS 写入时按 `_tsid`（维度组合）路由，同一序列落在同一分片并按时间排序，查询可按序列裁剪；downsampling 把固定间隔内的样本压成一条 `aggregate_metric_double` 摘要（gauge 保 min/max/sum/value_count，counter 保 last_value），维度保持不变，因此**只能粗化、不能还原**。

**边界**：TSDS 不适合高基数维度（如 request_id、user_id），否则 `_tsid` 爆炸、压缩与查询都退化；也不适合日志全文检索。logsdb 适合「写多读少、按时间范围查」的日志，不适合频繁 update/delete、强依赖 `_source` 原样回取的场景；它也不能替代 TSDS，metrics 聚合仍应选 TSDS。

---

## 2. ILM：五个阶段与动作
### 2.1 结论：按年龄推进的状态机
**结论**：ILM 把索引一生分成 **hot → warm → cold → frozen → delete**，每阶段挂一组动作；索引满足当前阶段 `min_age` 后进入下一阶段，动作按固定顺序执行。ILM 不判断"数据该不该热"，只忠实执行你写的策略——策略写错，它会非常认真地把数据删掉。

```mermaid
stateDiagram-v2
    [*] --> Hot: 创建/首次写入
    Hot --> Warm: min_age 满足
    Warm --> Cold: min_age 满足
    Cold --> Frozen: min_age 满足
    Frozen --> Delete: min_age 满足
    Hot --> Delete: 也可直接删
    Delete --> [*]: delete 不可逆
```

| 阶段 | 数据特征 | 典型动作 | 节点 |
| --- | --- | --- | --- |
| hot | 正在写、频繁查 | `rollover`、`set_priority` | `data_hot`/`data_content` |
| warm | 不再写、查询变少 | `shrink`、`forcemerge`、`allocate` | `data_warm` |
| cold | 很少查、要保留 | `searchable_snapshot`（完全挂载） | `data_cold` |
| frozen | 几乎不查、长期归档 | `searchable_snapshot`（部分挂载） | `data_frozen` |
| delete | 到期 | `delete`、`wait_for_snapshot` | 无 |

**机制**：ILM 由 master 上的 `IndexLifecycleService` 周期调度，默认每 **10 分钟**轮询（`indices.lifecycle.poll_interval`），把每个索引的 phase/action/step 写进集群状态再推进。**阶段切换不是精确到秒的定时任务**，最多延迟一个轮询周期。

**边界**：`min_age` 是"最早可进入"，不是"一定此时进入"；加上轮询与 shrink/forcemerge 的耗时，实际切换会晚于策略值。

### 2.2 阶段与动作矩阵
| 动作 | hot | warm | cold | frozen | delete | 作用 |
| --- | --- | --- | --- | --- | --- | --- |
| `rollover` | ✅ | — | — | — | — | 滚到下一代 |
| `shrink` | ✅ | ✅ | — | — | — | 减少主分片 |
| `forcemerge` | ✅ | ✅ | — | — | — | 合并段 |
| `allocate` | ✅ | ✅ | ✅ | — | — | 改副本/分配规则 |
| `searchable_snapshot` | ✅ | — | ✅ | ✅ | — | 挂载可搜索快照 |
| `downsample` | ✅ | ✅ | ✅ | — | — | 时间序列降采样 |
| `delete` | — | — | — | — | ✅ | 删除索引 |
| `set_priority` | ✅ | ✅ | ✅ | ✅ | — | 恢复优先级 |
| `wait_for_snapshot` | — | — | — | — | ✅ | 等 SLM 快照完成再删 |

完整日志策略示例：

```json
PUT _ilm/policy/logs-30d
{ "policy": { "phases": {
  "hot": { "actions": {
    "rollover": { "max_primary_shard_size": "50gb", "max_age": "1d" },
    "set_priority": { "priority": 100 } } },
  "warm": { "min_age": "2d", "actions": {
    "shrink": { "number_of_shards": 1 },
    "forcemerge": { "max_num_segments": 1 },
    "allocate": { "number_of_replicas": 1 } } },
  "cold": { "min_age": "30d", "actions": {
    "searchable_snapshot": { "snapshot_repository": "backup-repo" } } },
  "delete": { "min_age": "180d", "actions": { "delete": {} } } } } }
```

### 2.3 `min_age` 的语义：最容易踩的坑
**结论**：`min_age` 的起算点取决于索引是否已 rollover：

| 场景 | `min_age` 起算 |
| --- | --- |
| 已 rollover | **从 rollover 时刻**（索引年龄被重置） |
| 未 rollover | 从索引创建时间 |
| 设了 `index.lifecycle.origination_date` | 用该时间替代"创建时间"参与年龄计算 |

而 rollover 动作里的 `max_age` 不同：**始终从创建时间起算，即使设了 `origination_date` 也不变**（rollover 动作文档明确写了这一点）。

两个经典误解：① "`delete.min_age: 30d` = 写入后 30 天删"——错；若 hot 在第 7 天 rollover，实际保留约 37 天。② "hot 阶段写 `min_age` 能延迟滚动"——hot 是起始阶段，`min_age` 对它没有意义；要控制最早滚动时间应用 rollover 的 `min_age` 条件。

**实践**：保留周期 = rollover 周期 + 阶段 `min_age`。`max_age: 1d` + `delete.min_age: 29d` 实际约 30 天。需要对齐业务口径时用 `origination_date` 调早"出生时间"，或按自然日切索引。

### 2.4 各动作的机制与代价
**rollover**：新建 generation+1 索引、移动写指针、旧索引只读。代价是频繁滚动产生大量小索引；本身是轻量元数据操作，不搬数据。

**shrink**：把源索引所有分片副本收拢到同一节点，硬链接/复制段，生成分片更少的新索引。要求源索引只读、green，目标分片数是源分片数的因子；ILM 自动完成 allocation 与只读切换。代价是收拢期间占用单节点磁盘与网络。

**forcemerge**：把多个 segment 合成更少段（通常 1 个），减少查询打开的段与删除位图。**非常吃 IO/CPU**，大索引可能跑几十分钟；只对只读索引有意义，正在写的索引不要做。合到 1 段即可，过度合并反而慢。

**allocate**：改 `number_of_replicas`、`total_shards_per_node` 或 include/exclude/require 规则。warm 降副本、cold 降到 0 是常见用法；降副本会降低读吞吐与故障容忍。

**searchable_snapshot**：对索引做快照并挂载为可搜索索引。关键参数 `snapshot_repository`（必填）、`force_merge_index`（默认 `true`）、`replicate_for`（临时保留副本时长）、`total_shards_per_node`。仓库是唯一完整副本，删快照等于删数据。

**delete**：删除索引；若为挂载的可搜索快照，默认连带删除快照（`delete_searchable_snapshot: true`）。**不可逆，没有回收站**。

### 2.5 策略与模板绑定
| 绑定方式 | 写法 | 适用 |
| --- | --- | --- |
| 索引设置 | `index.lifecycle.name: logs-30d` | 单索引、已有索引 |
| 模板设置 | `_index_template.template.settings` | 新建索引/数据流批量绑定 |
| 数据流生命周期 | `PUT _data_stream/<name>/_lifecycle` | 仅数据流（DSL） |

```json
# 给已有索引挂策略
PUT logs-app-000001/_settings
{ "index": { "lifecycle": { "name": "logs-30d" } } }

# 看 ILM 卡在哪一步；失败后重试
GET logs-app-000001/_ilm/explain

POST logs-app-000001/_ilm/retry
```

`_ilm/explain` 是排障第一入口：看 `phase`、`action`、`step`、`failed_step`、`error`、`phase_time`。常见失败：仓库不存在/不可写、shrink 时索引不 green、forcemerge 被只读阻塞、权限不足。

### 2.6 ILM 与数据流：DSL 的崛起
**结论**：ILM 可以管数据流的后备索引，但 9.x 更推荐 **data stream lifecycle（DSL）**。DSL 在 8.11 引入、**8.14 GA**，把 rollover、tail merge、downsampling、retention、frozen 转换做成数据流自带属性。

| 维度 | ILM | DSL |
| --- | --- | --- |
| 作用对象 | 索引 + 数据流 | **仅数据流** |
| 配置位置 | 索引设置/模板 | 数据流级 `PUT _data_stream/<name>/_lifecycle` |
| 分层 | hot/warm/cold/frozen 完整阶段 | 无显式阶段；9.5 起支持 frozen 转换 |
| rollover | 显式动作与条件 | 自动，默认 `max_age=auto,max_primary_shard_size=50gb,min_docs=1,max_primary_shard_docs=200000000` |
| 保留 | 各阶段 `min_age` + `delete` | `data_retention`（**最短保留**，可能更晚删） |
| shrink/forcemerge | 支持 | 无 shrink，用 tail merge 替代整体合并 |
| 许可 | Basic | Basic |

两者同时配置时由 `index.lifecycle.prefer_ilm` 决定谁管后备索引，**默认 `true`（ILM 优先）**。迁移时把它设为 `false`，新后备索引由 DSL 接管，老索引继续由 ILM 淘汰。

```json
PUT _data_stream/logs-app-prod/_lifecycle
{ "data_retention": "30d" }
```

**边界**：`data_retention` 是"至少保留这么久"，按后备索引的 `generation_time`（rollover 时间或 `origination_date`）计算，同样存在"rollover 周期叠加"。

### 2.7 边界与反例
| 反例 | 后果 | 正确做法 |
| --- | --- | --- |
| 以为 `min_age` 从写入时间起算 | 数据多留一个 rollover 周期 | 按 rollover 时间重算，或用 `origination_date` |
| hot 阶段写 `min_age` 想延迟滚动 | 不生效 | 用 rollover 的 `min_age` 条件 |
| `delete.min_age: 0d` | 下一轮询周期开始删 | 先在测试集群 `_ilm/explain` 验证 |
| 只配 ILM 不配模板 | 新索引不挂策略，停在 hot | 策略写进模板并 `_simulate_index` |
| forcemerge 越多越好 | IO 打满、查询变慢 | warm 阶段合到 1 段，只对只读索引做 |
| `searchable_snapshot` 放 hot 和 cold 两处 | 迁 cold 失败 | 只在一个阶段挂载 |

**追问：ILM 能保证"精确 30 天删除"吗？**
不能。它是 10 分钟轮询的状态机，加上 `min_age` 起算点与动作耗时，实际删除是一个区间。要精确审计保留期，用 `ilm-history-*` 与索引的 `creation_date`/`phase_time` 对账，而不是假设"写了 30d 就是 30d"。

---

## 3. 冷热分层与可搜索快照
### 3.1 结论：用查询频率换存储成本
**结论**：data tiers 把同一份数据按访问频率放到不同性价比的硬件：hot 用本地 NVMe 扛写入与高频查询，warm 用大容量盘扛低频查询，cold/frozen 把完整副本移到对象存储、本地只留缓存或元数据。**省的是本地磁盘钱，付出的是查询延迟、恢复复杂度与对快照仓库的强依赖**。

### 3.2 五个 tier 与节点角色
| tier | 节点角色 | 数据状态 | 介质 | 查询延迟 |
| --- | --- | --- | --- | --- |
| content | `data_content` | 通用业务数据 | 本地 SSD | 低 |
| hot | `data_hot` | 正在写、频繁查 | 本地 NVMe | 最低 |
| warm | `data_warm` | 只读、查询变少 | 大容量 SSD/HDD | 中 |
| cold | `data_cold` | 很少查、需保留 | 可搜索快照（完全挂载） | 较高 |
| frozen | `data_frozen` | 几乎不查、长期归档 | 可搜索快照（部分挂载） | 最高 |

索引用 `index.routing.allocation.include._tier_preference` 声明优先落哪个 tier，格式是 fallback 链（如 `data_hot,data_warm,data_cold`）。ILM 迁移阶段时会自动改写；手工迁移也可直接改：

```json
PUT logs-app-2026.11.01-000010/_settings
{ "index.routing.allocation.include._tier_preference": "data_warm,data_hot" }
```

**边界**：`data` 角色会覆盖所有专用 tier 角色。节点同时写 `data` 和 `data_hot`，tier 过滤对它不生效，分片可能落到"不该落"的节点——这是角色配置最常见的坑。

### 3.3 分配规则：tier 之上还有 awareness 与 filter
| decider | 作用 | 常见失败原因 |
| --- | --- | --- |
| `same_shard` | 主副本不能同节点 | 单节点集群副本永远 unassigned |
| `data_tier`/`_tier_preference` | 按 tier 过滤 | 没有对应角色节点 |
| `awareness` | 按机架/AZ 分散 | 可用区不够，副本无处放 |
| `filter` | 按节点属性/名称过滤 | 排除规则把唯一可用节点排掉 |
| `disk_threshold` | 磁盘水位 | 超 high/flood |
| `max_retries` | 分配失败重试上限 | 重试耗尽，需手工 `reroute` |

排障永远从 `_cluster/allocation/explain` 开始，它逐个 decider 告诉你"为什么不能去这个节点"。

### 3.4 可搜索快照：完全挂载 vs 部分挂载
| 维度 | 完全挂载 | 部分挂载 |
| --- | --- | --- |
| 9.x mount API `storage` | `full_copy`（默认） | `shared_cache` |
| 索引前缀 | `restored-` | `partial-` |
| 本地数据 | 完整分片副本 | 只缓存最近查询的块，其余按需读仓库 |
| 缓存 | 每个分片自己的本地副本 | 节点级共享缓存（`xpack.searchable.snapshot.shared_cache.size`） |
| 典型阶段 | hot / cold | frozen |
| 查询性能 | 接近普通索引 | 明显较慢，命中后改善 |
| 节点重启 | 本地数据仍在 | 缓存清空，需重新预热 |
| 默认副本 | 0 | 0 |

> 口径更正：旧资料常写 `storage: shared_cache` 表示完全挂载、`local` 表示部分挂载；**9.x mount API 已改为 `full_copy`（完全挂载，默认）与 `shared_cache`（部分挂载）**，`local` 不再是合法值。ILM 按阶段决定：cold 完全挂载、frozen 部分挂载，前缀分别是 `restored-` 与 `partial-`。

**机制**：可搜索快照索引的 segment 不在本地，而是通过目录实现从仓库按块读取。完全挂载把整个分片拉到本地磁盘；部分挂载只保留固定大小的共享缓存，未命中时同步读仓库。共享缓存默认在**专用 frozen 节点**上占磁盘 90%，并保留 100GB `max_headroom`；只有 `data_frozen` 节点能配置它，且这类节点只能有一个数据路径。

```json
PUT _ilm/policy/logs-cold
{ "policy": { "phases": { "cold": {
  "min_age": "30d",
  "actions": { "searchable_snapshot": {
    "snapshot_repository": "backup-repo",
    "force_merge_index": true
  } }
} } } }
```

### 3.5 存储与查询代价
| 代价 | 完全挂载 | 部分挂载 |
| --- | --- | --- |
| 本地磁盘 | 约等于原索引大小（无副本） | 只有共享缓存（默认 90% 磁盘） |
| 查询延迟 | 接近普通索引，恢复期间可能变慢 | 命中接近本地，未命中走仓库，尾延迟高 |
| 冷启动 | 从仓库恢复/下载 | 首次查询按块读取 |
| 节点故障 | 从仓库重新下载 | 缓存丢失，重新预热 |
| 仓库依赖 | 强 | 更强（每次 miss 都依赖） |
| 适用 | cold、可接受延迟的归档查询 | frozen、极低频查询/合规留存 |

**成本模型（示意，不是报价）**：

```text
月成本 ≈ 热层数据量 × (1+副本数) × 本地盘单价
       + 温层数据量 × (1+副本数) × 大容量盘单价
       + 冷/冻层数据量 × 对象存储单价
       + 冷/冻层缓存容量 × 本地盘单价
       + 仓库请求/取回费用
```

假设 30TB 日志：热层 10TB（1 副本，NVMe）、冷层 20TB（无副本，对象存储 + 10% 缓存）。若本地盘单价是对象存储的 10 倍，"冷层放本地"成本约是"对象存储 + 10% 缓存"的 `(1×10)/(1+0.1×10) ≈ 5` 倍。**前提是查询量低、缓存命中率高**；每天全量扫冷数据会把请求费与延迟吃回来。

### 3.6 边界：不是"免费存储"
| 误解 | 现实 |
| --- | --- |
| "快照在对象存储，不占本地资源" | 完全挂载占本地盘，部分挂载占共享缓存，查询占堆与 IO |
| "挂了快照就不用管仓库" | 仓库是唯一完整副本，删了就是永久丢数据 |
| "可以随便删挂载的快照" | 删了挂载中的快照，索引直接损坏 |
| "跨区域挂载更省钱" | 跨区读取有 egress，通常比本地盘还贵；只在同区域挂载 |

**实践**：上可搜索快照前先确认仓库与集群同区域、带宽足够；用 Repository analysis API 评估仓库随机读能力；对冷/冻索引做真实查询压测。上线后监控共享缓存命中率与仓库读延迟，而不是只看磁盘用量。

---

## 4. 快照与恢复
### 4.1 结论：段级增量 + 元数据
**结论**：ES 快照以**分片**为单位，把分片当前的 Lucene segment 上传到仓库；segment 不可变，所以**新快照只上传新增 segment**，旧 segment 被多个快照共享。快照是增量、去重的，但**不是实时的，也不是跨分片同一时刻的**。

### 4.2 仓库类型与参数
| 类型 | 说明 |
| --- | --- |
| `fs` | 共享文件系统（NFS 等），每个 master/data 节点挂同一路径并配 `path.repo` |
| `s3` / `gcs` / `azure` | 对象存储，内置；凭据放 keystore |
| `hdfs` | 需要 `repository-hdfs` 插件 |
| `url` | 只读 URL 仓库，只能恢复 |
| `source-only` | 只存元数据，不存数据 |

```yaml
# elasticsearch.yml：fs 仓库前置条件（静态配置，需重启）
path.repo: ["/mnt/es-snapshots"]
```

```json
PUT _snapshot/backup-repo
{ "type": "fs", "settings": { "location": "/mnt/es-snapshots/prod", "compress": true } }
```

`fs` 仓库参数（9.5 文档口径）：

| 参数 | 默认 | 说明 |
| --- | --- | --- |
| `chunk_size` | `null`（不限） | 大文件切块上限 |
| `compress` | `true` | **只压元数据**，数据文件不压缩 |
| `max_snapshot_bytes_per_sec` | `40mb` | 每节点快照写入限速 |
| `max_restore_bytes_per_sec` | 不限 | 每节点恢复限速（仍受 recovery 设置约束） |
| `readonly` | `false` | 只读；多集群共享仓库时只有一个可写 |
| `max_number_of_snapshots` | `2147483647` | 仓库内快照数上限 |

**边界**：多集群同时写同一仓库会损坏仓库，灾备集群应设 `readonly: true`。`compress` 不压数据文件，别指望它显著减小体积。

### 4.3 增量、段共享与仓库结构
| 文件 | 内容 |
| --- | --- |
| `index-N` | `RepositoryData` 代际文件，记录快照 ID 与索引元数据引用 |
| `snap-<uuid>.dat` | `SnapshotInfo`：包含哪些索引、状态、起止时间 |
| `meta-<uuid>.dat` | 每个索引的 `IndexMetadata`（映射、设置、别名） |
| `indices/<index-uuid>/<shard>/...` | 分片 segment 与分片级元数据 |

删快照只删**不被其他快照引用**的 blob；`POST _snapshot/<repo>/_cleanup` 清理失败/中断留下的孤儿文件。**不要手工删仓库文件**，否则 `RepositoryData` 与磁盘不一致，整个仓库可能不可用。

### 4.4 创建、查看与恢复
```json
PUT _snapshot/backup-repo/snap-2026.11.30-0100?wait_for_completion=false
{ "indices": "logs-app-*", "ignore_unavailable": true, "include_global_state": false }

GET _snapshot/_status

GET _snapshot/backup-repo/_all

POST _snapshot/backup-repo/snap-2026.11.30-0100/_restore
{
  "indices": "logs-app-2026.11.29-000042",
  "rename_pattern": "(.+)", "rename_replacement": "restored-$1",
  "include_global_state": false, "include_aliases": false,
  "index_settings": { "index.number_of_replicas": 0 }
}
```

恢复的硬规则：

1. **目标索引不能已存在且 open**；要么先 close，要么用 `rename_pattern` 改名；
2. `include_global_state: false` 只恢复索引数据，不恢复模板/ILM/安全配置；`true` 会合并快照里的集群状态，容易覆盖线上配置；
3. `feature_states` 用于恢复系统索引（如 `security`），恢复安全配置时尤其小心，可能覆盖当前用户/角色；
4. 恢复受 `indices.recovery.max_bytes_per_sec` 与 `max_restore_bytes_per_sec` 限速，大索引可能几小时。

### 4.5 一致性：全局 vs 索引级
| 维度 | 全局快照（不指定 indices） | 索引级快照（指定 indices） |
| --- | --- | --- |
| 包含内容 | 所有索引 + 集群状态 + feature states | 指定索引的元数据与数据 |
| 集群状态 | 包含（模板、ILM、安全等，取决于 feature states） | **不包含** |
| 用途 | 整集群重建/迁移 | 单索引找回、跨集群搬数据 |
| 一致性范围 | 每个分片各自取 Lucene 提交点 | 同左 |
| 风险 | 恢复可能覆盖线上集群状态 | 需自己重建模板/策略/别名 |

**关键认知**：即使全局快照也不是跨分片同一时刻。每个分片在快照开始时取自己的最新提交点，分片间没有全局事务边界。日志/检索场景通常没问题；"订单表和明细必须同一时刻"这种要求，快照给不了，要在业务层停写或使用外部一致性快照。快照也不包含 translog 中未刷新的写入。

### 4.6 SLM：定时快照策略
**结论**：SLM 是"快照的 cron"：按计划创建快照、按保留策略删除旧快照。它只负责"拍"，不负责"恢复"，也不负责 ILM 的 `delete`。

```json
PUT _slm/policy/nightly-snapshots
{
  "schedule": "0 30 1 * * ?",
  "name": "<nightly-snap-{now/d}>",
  "repository": "backup-repo",
  "config": { "indices": ["*"], "include_global_state": true },
  "retention": { "expire_after": "30d", "min_count": 5, "max_count": 50 }
}

POST _slm/policy/nightly-snapshots/_execute

GET _slm/status
```

`name` 支持日期数学，`<nightly-snap-{now/d}>` 让快照名按天唯一。保留策略在每次执行后运行：`expire_after` 到期删、`min_count` 至少留几份、`max_count` 最多留几份。

**边界**：SLM 删的是快照，不是索引；如果快照被可搜索快照索引引用，删快照会破坏挂载索引。**SLM 保留期不能短于 ILM 的 cold/frozen 阶段**，否则挂载索引会指向已删除的快照。

### 4.7 RPO / RTO：快照能兜住什么
| 故障 | 快照能救吗 | RPO | RTO 主要构成 |
| --- | --- | --- | --- |
| 单节点/单盘 | 不需要（副本接管） | 0 | 分片重分配，分钟级 |
| 索引误删/误配 ILM | 能（恢复到删除前） | 上次快照 | 恢复 + 校验 + 切别名，小时级 |
| 逻辑错误（脏数据） | 能（恢复到污染前） | 上次快照 | 恢复到新索引 + 对比 + 回灌，小时级 |
| 机房/区域灾难 | 能（异地仓库副本） | 上次异地快照/CCR lag | 新建集群 + 恢复，小时到天 |
| 仓库本身损坏 | 不能（除非有第二份仓库） | 第二份仓库时间 | 依赖备份的备份 |

**实践**：RPO 由快照频率 + 异地复制决定，RTO 由恢复速度 + 验证 + 切流决定。3-2-1：至少 3 份副本、2 种介质、1 份异地。**没演练过的快照等于没有快照**，每季度至少做一次"从仓库恢复到隔离集群"并计时。

---

## 5. 跨集群复制（CCR）
### 5.1 结论：主动-被动的索引级复制
**结论**：CCR 把 leader 集群的一个索引持续复制到 follower 集群的只读索引。**写入只能发生在 leader**，follower 只读；复制是 follower **主动拉取**（pull）。它解决"另一个集群要有一份近实时可读副本"，不是"两个集群都能写"。

### 5.2 配置：remote cluster + follow
```json
PUT _cluster/settings
{ "persistent": { "cluster.remote.leader_cluster.seeds":
  ["leader-1.example.com:9300", "leader-2.example.com:9300"] } }

PUT /logs-app-follower/_ccr/follow?wait_for_active_shards=1
{ "remote_cluster": "leader_cluster", "leader_index": "logs-app-prod" }

PUT /_ccr/auto_follow/logs-app
{ "remote_cluster": "leader_cluster",
  "leader_index_patterns": ["logs-app-*"],
  "follow_index_pattern": "{{leader_index}}-follower" }
```

**机制**：follower 为每个分片创建 `ShardFollowNodeTask`，由 `ShardFollowTasksExecutor` 调度；通过 `CcrRepository`（把远端 leader 当仓库读的实现）拉取 translog 操作与 segment。首次 follow 走 **remote recovery** 传全量段，之后增量。leader 必须开 soft deletes（7.0+ 默认），保留租约 `index.soft_deletes.retention_lease.period` 默认 **12 小时**——follower 离线超过这个窗口，可能因操作被丢弃而无法自动追上，只能重建。

**边界**：follower 写请求一律拒绝；mapping/alias 只能在 leader 改（alias 会复制，但 `is_write_index` 在 follower 强制 false）；leader 删除索引不会删 follower；`index.lifecycle.name` 会复制但 **ILM 策略定义不会**；安全配置不复制，每个集群独立配置；follower 分片数必须与 leader 一致。

### 5.3 许可与版本兼容
| 项目 | 口径 |
| --- | --- |
| 许可 | **CCR 是 Platinum 档**；2026 年起 Platinum 不再向新客户出售，新合同实际落在 Enterprise |
| Serverless | 不可用 |
| 版本方向 | follower 必须 **≥** leader，补丁号也要满足（leader 9.4.3，follower 至少 9.4.3） |
| 跨大版本 | follower 9.0 可跟 8.18+；9.1+ 可跟 8.19+；9.5 不能跟 8.18 及以下 |
| 安全模型 | 8.14 起 API key 模式 GA；9.0 起证书模式弃用，建议迁移到 API key |

**边界**：CCR 有真实写放大——leader 一次写入要在 follower 再索引一遍，并叠加跨区传输与段合并；follower 也占本地磁盘（默认 1 副本）。它不是免费双活，只做低频灾备时，快照 + 异地仓库通常更便宜；要"灾备可读、分钟级切换"，CCR 才值得。

### 5.4 运维：暂停、查看、提升
| 操作 | 请求 |
| --- | --- |
| 查看跟随信息/统计 | `GET /<follower>/_ccr/follow_info`、`GET /<follower>/_ccr/stats` |
| 暂停/恢复 | `POST /<follower>/_ccr/pause_follow`、`POST /<follower>/_ccr/resume_follow` |
| 提升为可写索引 | 依次 `pause_follow` → `_close` → `_ccr/unfollow` → `_open` |

**提升的语义**：`unfollow` 后 follower 不再是 follower，`_open` 后就是普通索引，可接受写入；它只包含"截至暂停时刻"的数据，暂停后 leader 的新写入不会补过来。切换前必须：leader 停止写入；follower checkpoint 追平（看 `_ccr/stats` 的 leader/follower global checkpoint）；写端点切到 follower；旧 leader 被 fence，防止双写。

**边界**：CCR 没有自动选主、没有冲突解决。双向复制只适用于"文档不可变、按地域分片写"；一旦更新冲突，后写覆盖先写且无提示。

### 5.5 CCR 与快照的取舍
| 维度 | 快照 + 异地仓库 | CCR |
| --- | --- | --- |
| 粒度 | 索引/集群，按快照周期 | 索引级，近实时（秒级 lag） |
| 灾备可读 | 恢复后才可读 | 始终只读可读 |
| RPO | 上次快照（分钟到小时） | 秒级（受网络与 follower 处理能力） |
| RTO | 恢复全量，分钟到小时 | 提升 follower，秒到分钟 |
| 成本 | 仓库存储 + 跨区传输 | 双份集群 + 持续跨区流量 |
| 复杂度 | 低（定时任务 + 演练） | 高（remote cluster、auto-follow、权限、版本） |
| 适用 | 合规归档、低频灾备、跨版本迁移 | 同城/异地读副本、分钟级切换、集中报表 |

**一句话**：**要"能回来"用快照，要"马上能读/能切"用 CCR**；两者不互斥，生产常见"CCR 热备 + 快照兜底"。

**追问：CCR 能当双活吗？**
不能。标准 CCR 单向、leader 可写、follower 只读；双向只在"两边写不同文档、不更新同一文档"时可行，且无冲突检测。真正双活需要业务分片写 + 冲突解决，ES 不提供。

---

## 6. 高可用部署
### 6.1 结论：故障域 × 法定人数 × 数据副本
**结论**：ES 高可用不是"多买机器"，而是三个正交条件同时成立：**master 选举在故障域内仍能达到多数派**、**数据副本不在同一故障域**、**剩余节点有足够容量接管**。缺一个，集群就会在"看似有副本"时不可用。

| 角色 | 数量 | 作用 | 备注 |
| --- | --- | --- | --- |
| `master` | 3（专用） | 选主、集群状态、分配决策 | 堆 4~8GB；不要与 hot 混部 |
| `data_hot` | ≥3 | 写入与热查询 | 本地 NVMe |
| `data_warm` | ≥2 | 温数据 | 大容量盘 |
| `data_cold`/`data_frozen` | 按需 | 冷/冻数据 | frozen 需共享缓存 |
| coordinating（`node.roles: []`） | ≥2 | 接收、扇出、归并 | 大集群才需专用 |
| `ingest` | ≥2 | pipeline 预处理 | 可与 coordinating 合并 |

```yaml
node.name: master-1
node.roles: [ master ]
discovery.seed_hosts: ["master-1", "master-2", "master-3"]
```

**边界**：3 个专用 master 在小于 6~8 个数据节点的集群里性价比不高；小集群可混部，但要保证 master-eligible 节点不承载最热查询，否则 GC 抖动拖垮选主。

### 6.2 法定人数：为什么必须奇数
| master-eligible | 多数派 | 容忍故障 |
| --- | --- | --- |
| 1 | 1 | 0 |
| 2 | 2 | **0**（挂一个就选不出） |
| 3 | 2 | 1 |
| 4 | 3 | 1（不如 3 或 5） |
| 5 | 3 | 2 |

生产至少 3 个 master-eligible，分布在 3 个故障域；偶数不增加容错，4 个和 3 个一样只容忍 1 个。**两节点集群没有高可用**。

### 6.3 机架/AZ 感知
```yaml
# 每个节点声明故障域
node.attr.zone: zone-a

# 集群级：按 zone 分散分片
cluster.routing.allocation.awareness.attributes: zone

# 强制感知：只在这些 zone 分配
cluster.routing.allocation.awareness.force.zone.values: zone-a,zone-b,zone-c
```

开启 awareness 后，同一分片的主副本不会落同一 `zone`；`force` 进一步限定只在这些 zone 分配，保证"坏一个 AZ，每个分片至少还有一份"。

**边界**：**两个 AZ + 3 个 master 仍没有容错**——若 master 分布是 2+1，坏掉有 2 个的那侧就失去多数派。两 AZ 要么加一个 `voting_only` witness 放第三处，要么接受"坏一个 AZ 集群不可用"。三个 AZ 最省心。

### 6.4 单 AZ 部署的边界
| 场景 | 副本能救吗 | 说明 |
| --- | --- | --- |
| 单节点故障 | 能 | 副本在其他节点 |
| 单机架故障 | 能（配了 rack awareness） | 需要 `node.attr.rack` + awareness |
| 整个 AZ 故障 | **不能** | 所有节点一起没，副本也在同一 AZ |
| 区域级灾难 | 不能 | 需要异地快照或 CCR |

单 AZ 只能承诺节点级高可用，不能承诺机房级。要跨 AZ，必须把 master 与 data 都铺到至少 3 个 AZ 并配 awareness；只在单 AZ 加副本，等于鸡蛋放同一个篮子。

### 6.5 其他容易忽略的细节
- **`cluster.max_shards_per_node` 默认 1000**：分片太多会在节点故障后无法全部重分配，表现为大面积 unassigned。
- **`index.unassigned.node_left.delayed_timeout` 默认 1 分钟**：节点短暂重启时副本不立刻重分配；滚动重启可利用这个窗口。
- **`auto_expand_replicas: 0-1`**：单节点开发集群用它自动补副本；生产不要依赖它做容量规划。
- **green ≠ 高可用**：green 只说明主副本都分配了；全在一个 AZ 或磁盘只剩 3%，依然 green 但随时出事。

**追问：master 挂了，集群还能读写吗？**
已有分片的读写通常继续（数据面不依赖 master 实时参与），但创建索引、改映射、rollover、分配、ILM 推进等控制面操作暂停，可能报 `master_not_discovered_exception`。3 节点通常几秒选出新 master；2 节点挂一个就彻底停摆。

---

## 7. 从 8.19 升级到 9.x
### 7.1 结论：单行道，先备退路
**结论**：ES **不支持降级**。一旦有节点跑过 9.x，集群可能已写入不可回退的元数据，只能把整轮升级做完；中途停下只能"重建 8.19 空集群 + 从快照恢复"。所以第一件事不是改配置，而是**确认快照可恢复、升级路径合法、阻断项清零**。

| 版本 | 时间 | 关键点 |
| --- | --- | --- |
| 8.19 | 维护中（8.19.26，2026-11-23） | 升 9.x 的必经版本；先到最新 8.19 补丁 |
| 9.0 | 2025-04 | Lucene 10、最低 JDK 21、Entitlements 取代 SecurityManager |
| 9.5 | 维护中（9.5.7，2026-11-23） | 当前基线；DSL frozen 转换 GA |
| 9.6 | 2026-11-23 | 已上线 Elastic Cloud Serverless，ECH/自建随后 |

**路径**：**必须先到 8.19 的最新补丁（8.19.26），再升级到 9.x**，跨大版本不能跳；进入 9.x 后可直接升到目标 minor（如 9.5.7），不必逐个小版本停。9.x 只保证对"上一大版本创建的索引"的读写兼容。

### 7.2 升级前检查清单
| 检查项 | 命令/动作 | 不通过的后果 |
| --- | --- | --- |
| 7.x 及更早索引 | `GET _migration/deprecations` 看 "Index created before 8.0" | 节点启动失败，报 incompatible index |
| Snowball 词干索引 | 9.0 起分词行为有细微变化，需 reindex | 老索引与新查询词项不匹配，召回异常 |
| boolean `date_histogram` | 9.0 移除，改用两个聚合并行或 `filter` | 查询报错 |
| 插件兼容 | 逐个确认有 9.x 版本 | 节点无法启动 |
| JVM/系统 | JDK 21+；堆、文件句柄、`vm.max_map_count` | 启动失败或性能异常 |
| 快照 | 升级前全量快照并**实际恢复验证** | 出问题没有退路 |
| 客户端/Beats/Logstash | 先升到兼容 9.x 的版本 | 写入失败或字段解析异常 |
| 集群健康 | green、无 unassigned、无 ILM 失败 | 升级过程放大问题 |

```json
GET _migration/deprecations

# 7.x 索引 reindex 典型步骤
PUT old-index/_block/read_only

POST _reindex
{ "source": { "index": "old-index" }, "dest": { "index": "reindexed-v9-old-index" } }
```

### 7.3 滚动升级：节点顺序与操作
```mermaid
flowchart TD
    A["1. 全量快照 + 恢复演练"] --> B["2. 升到最新 8.19，清空 deprecations"]
    B --> C["3. 停写入（可选）/ 按官方要求先停 ML 任务、处理 ML 升级模式"]
    C --> D["4. 逐节点：禁用分配 primaries → flush → 停 → 换包 → 启动"]
    D --> E["5. 等加入、等 green → 恢复分配"]
    E --> F{"还有节点？"}
    F -- 是 --> D
    F -- 否 --> G["6. 全集群 9.x，验证 ILM/CCR/快照/查询"]
```

**节点顺序（官方 9.x 文档）**：

1. data 节点按 tier 从冷到热：`data_frozen` → `data_cold` → `data_warm` → `data_hot` → 其他 `data`（如 `data_content`）；
2. 其余非 master-eligible、非 data 节点（`ml`、`ingest`、专用 coordinating、`transform`、`remote_cluster_client`），组内顺序无所谓；
3. **最后**升级 `master` 与 `voting_only` 节点。

**为什么 master 最后**：升级后的节点能加入旧 master 的集群，但旧节点不一定能加入新 master 的集群；先升数据节点保证"新节点能进旧集群"，master 最后升避免"旧数据节点进不了新 master"。

```json
# 可选：只允许主分片分配，避免停节点时副本搬迁风暴（官方建议 primaries，不是 none）
PUT _cluster/settings
{ "persistent": { "cluster.routing.allocation.enable": "primaries" } }

POST _flush

# 停节点、替换安装包、合并配置、启动……
# 节点加入后恢复分配，等 green 再升下一个
PUT _cluster/settings
{ "persistent": { "cluster.routing.allocation.enable": null } }

GET _cluster/health?wait_for_status=green&timeout=10m
```

**边界**：同一集群最多同时存在**两个版本**，且只在升级窗口内；不要同时停一半以上 master-eligible 节点，否则失去法定人数；滚动期间不要做 mapping/rollover/ILM 变更；升级前把 `cluster.initial_master_nodes` 去掉（只用于首次引导）。

### 7.4 9.0 的关键变化
| 变化 | 影响 | 应对 |
| --- | --- | --- |
| Lucene 10 + 最低 JDK 21 | 旧 JVM 参数/插件可能不兼容 | 用自带 JDK，重审 `jvm.options.d` |
| Entitlements 取代 Java SecurityManager | 9.0 起永久替换（#124865）；内部权限机制，不是用户配置 | 不要依赖 SecurityManager 开关，插件需适配 |
| Snowball 词干行为变化 | 老索引词项与新查询不匹配 | 对使用 Snowball 的全文索引 reindex |
| boolean `date_histogram` 移除 | 旧查询报错 | 改写成两个 `date_histogram` + `filter` |
| 证书型 remote cluster 安全模型弃用 | 9.0 起产生弃用日志 | 迁移到 API key 模式（8.14 GA） |
| TLS_RSA 套件在 JDK 24 下移除 | 老客户端握手失败 | 升级客户端/启用现代套件 |

### 7.5 升级后验证与反例
| 验证项 | 命令 |
| --- | --- |
| 集群健康/版本 | `GET _cluster/health`、`GET _cat/nodes?v` |
| 分片分配 | `GET _cat/shards?v&h=index,shard,prirep,state,unassigned.reason` |
| ILM | `GET _ilm/status`、`GET <index>/_ilm/explain` |
| SLM | `GET _slm/status`、`GET _slm/policy` |
| CCR | `GET <follower>/_ccr/stats` |
| 快照 | 小索引快照并恢复 |
| 查询/写入 | 关键 DSL、聚合、排序、分页各跑一遍 |

| 反例 | 后果 |
| --- | --- |
| 不备份直接升级 | 中途失败只能重建，数据回到"没有" |
| 从 8.10 直接升 9.5 | 路径不合法，索引/元数据不兼容 |
| 先升 master | 旧数据节点可能加不进新 master，分配失败 |
| 升级中途停下 | 不能降级，只能重建 8.19 + 快照恢复 |
| 升级窗口做 ILM/rollover 变更 | 问题归因困难，容易误判 |

**追问：升级能不能回滚？**
不能。官方明确不支持降级，混合版本只在滚动升级期间合法。"回滚"只能是"新建旧版本集群 + 从升级前快照恢复"，RTO 取决于快照恢复速度，不是改回版本号。

---

## 8. 安全基线
### 8.1 结论：安全不是可选项
**结论**：从 8.0 起 ES 默认开启安全（`xpack.security.enabled: true`），自动配置会生成 CA 与节点证书。生产最低基线是：**传输层 TLS + HTTP 层 TLS + 内置用户/角色 + 应用用 API key 而非超级用户 + 审计日志（按合规要求）**。关掉安全"图省事"，等于把 9200 变成公网可读写的数据库。

| 层 | 配置 | 作用 | 是否必须 |
| --- | --- | --- | --- |
| transport（9300） | `xpack.security.transport.ssl.enabled: true` | 节点间加密与认证 | **生产必须** |
| HTTP（9200） | `xpack.security.http.ssl.enabled: true` | 客户端到集群加密 | 强烈建议；合规必须 |

```yaml
xpack.security.enabled: true
xpack.security.transport.ssl.enabled: true
xpack.security.transport.ssl.verification_mode: certificate
xpack.security.transport.ssl.keystore.path: certs/elastic-certificates.p12
xpack.security.transport.ssl.truststore.path: certs/elastic-certificates.p12
xpack.security.http.ssl.enabled: true
xpack.security.http.ssl.keystore.path: certs/http.p12
```

**机制**：传输层 TLS 不只加密，还承担节点身份认证——没有它，任何能连 9300 的进程都可能伪装成节点加入集群。`verification_mode: certificate` 只校验证书链，`full` 还校验主机名，生产建议 `full`（或保证 SAN 正确）。

**边界**：开 HTTP TLS 后，Kibana、Beats、Logstash、自研客户端都要用 `https://` 并信任 CA。只开传输层不开 HTTP 层，等于"内部加密、对外明文"，合规审计通常不通过。

### 8.2 内置用户、realm 与 RBAC
| realm | 用途 | 许可 |
| --- | --- | --- |
| `native` | 内置用户库（`elastic`、`kibana_system` 等） | Basic |
| `file` | 文件定义用户/角色 | Basic |
| `ldap` / `active_directory` | 企业目录 | 按订阅矩阵 |
| `pki` | 证书认证 | 按订阅矩阵 |
| `saml` / `oidc` / `kerberos` | 单点登录 | **Enterprise** |
| `service_account` | 服务账号 | Basic |

内置用户（保留用户，不能删）：`elastic`、`kibana_system`、`logstash_system`、`beats_system`、`apm_system`、`remote_monitoring_user`。**应用绝不要用 `elastic`**——它绕过索引级限制，泄露一次就是全库。

```json
POST /_security/role/logs_reader
{ "indices": [{ "names": ["logs-app-*"],
  "privileges": ["read", "view_index_metadata"] }] }

POST /_security/user/app_reader
{ "password": "***", "roles": ["logs_reader"] }
```

**边界**：RBAC 粒度到索引/别名/字段/文档。字段级与文档级安全（FLS/DLS）属于付费档（Platinum/Enterprise，具体以订阅矩阵为准）；Basic 只有索引级权限。不要用"超级用户 + 应用侧过滤"代替 RBAC，应用被攻破时没有第二道防线。

### 8.3 API key：应用访问的正确姿势
**结论**：应用/Agent 应该用 **API key**，而不是用户名密码。API key 可限定角色、设过期、单独吊销，泄露影响面远小于超级用户。

```json
POST /_security/api_key
{
  "name": "logs-writer",
  "expiration": "30d",
  "role_descriptors": {
    "logs_writer": {
      "cluster": ["monitor"],
      "index": [{ "names": ["logs-app-*"],
        "privileges": ["write", "create_index", "auto_configure"] }]
    }
  }
}
```

响应里的 `encoded` 就是客户端凭据（`Authorization: ApiKey <encoded>`），**只返回一次**，丢了只能重建。`ApiKeyService` 负责创建、缓存、认证与吊销，哈希存在 `.security` 系统索引；9.0 起支持 SSHA-256 凭据哈希（#120997）。

**边界**：API key 默认可长期有效，必须显式设 `expiration`；轮换要"先建新 key、双 key 并行、再吊销旧 key"，不要直接删导致业务中断。CCS/CCR 的 remote cluster 也应使用 API key 模式（8.14 GA），证书模式 9.0 已弃用。

### 8.4 审计日志与许可边界
```yaml
xpack.security.audit.enabled: true
# 7.0 起只支持写文件；入索引需 Filebeat 采集
```

| 能力 | 档位 | 说明 |
| --- | --- | --- |
| TLS、RBAC、API key、native/file realm | **Basic** | 免费，生产基线 |
| 审计日志 | **Enterprise** | 历史 Gold 合同按原合同 |
| SAML/OIDC/Kerberos/JWT SSO | **Enterprise** | 企业 SSO |
| CCR | **Platinum** | 2026 年起新客户实际落在 Enterprise |
| 可搜索快照 / frozen tier | **Enterprise** | 冷/冻层成本优化的前提 |
| 字段级/文档级安全 | 付费档（Platinum/Enterprise） | 以订阅矩阵为准 |

**边界**：审计日志本身不阻止操作，只提供追溯；它产生大量日志，必须配轮转与异地归档。没有审计日志，安全事件只能靠应用日志拼凑。

### 8.5 常见反例
| 反例 | 风险 | 正确做法 |
| --- | --- | --- |
| 关闭 `xpack.security.enabled` | 9200 裸奔 | 保持开启；自动配置或 certutil 生成证书 |
| 只用 HTTP 明文 | 凭据与数据被嗅探 | 开 HTTP TLS，客户端信任 CA |
| 应用共用 `elastic` | 泄露即全库失守 | 每应用独立 API key + 最小权限 |
| API key 不过期 | 泄露后长期有效 | 设 `expiration`，定期轮换 |
| 不备份 `security` feature state | 灾备重建后用户/角色全丢 | 快照含 `security`，或 IaC 管理 |
| 审计日志只留本机 | 攻击者删日志 | 实时采集到独立平台 |

**追问：`xpack.security.enabled: false` 能不能只在内网用？**
不建议。内网不等于可信网络，横向移动、误配置、临时暴露都可能发生。至少开传输层 TLS + 基本认证，把"关安全"限制在一次性本地实验。

---

## 9. 容量与运维 SOP
### 9.1 结论：把故障变成已知步骤
**结论**：日常运维可归纳为五类 SOP：**扩容/替换节点、磁盘水位处置、unassigned 恢复、快照演练、灾备切换演练**。每类都要有"判断条件 → 操作步骤 → 验证标准 → 回退方案"，而不是临场发挥。

### 9.2 扩容与替换节点
扩容：新节点配好角色（只加需要的 tier）、`node.attr.zone`、发现配置；启动后 `GET _cat/nodes?v` 确认加入；观察 `_cat/recovery` 与 `_cat/allocation` 确认分片迁入；确认 awareness 不会被破坏。

替换节点：

```json
# 1. 排除目标节点，让分片先迁走
PUT _cluster/settings
{ "persistent": { "cluster.routing.allocation.exclude._name": "data-hot-3" } }

# 2. 等分片迁完（unassigned 不增加、relocating 归零）
GET _cat/shards?v&h=index,shard,prirep,state,node

# 3. 停节点、换机器、启动
# 4. 清除排除规则
PUT _cluster/settings
{ "persistent": { "cluster.routing.allocation.exclude._name": null } }
```

**边界**：排除节点会触发大量分片搬迁，占用网络与 IO；低峰期做，并确认剩余节点容量足够。不要 `kill -9` 后立刻换机，副本重分配可能与恢复风暴叠加。

### 9.3 磁盘水位处置
| 水位 | 默认 | 行为 | 处置 |
| --- | --- | --- | --- |
| low | 85% | 不再往该节点分配新分片 | 扩容/删旧索引/迁 tier |
| high | 90% | 尝试把分片迁走 | 立即扩容或清理 |
| flood | 95% | 索引设为只读（`index.blocks.read_only_allow_delete`） | 最高优先级清盘/扩容，再解除只读 |

水位还受 `max_headroom` 封顶（low 200GB、high 150GB、flood 100GB）：大磁盘上实际触发点可能远高于百分比，例如 10TB 盘 low 约在剩余 200GB（约 98%）。

**处置顺序**：① `_cat/allocation?v` 确认哪块盘/哪个节点；② 删过期索引或让 ILM 提前删；③ 迁 tier/节点；④ 扩容；⑤ 最后才调阈值——调阈值只是掩盖问题。flood 阶段解除只读前必须先把磁盘降到 high 以下，否则会被立刻重新加上。

### 9.4 unassigned 分片恢复
- `GET _cat/shards?v&h=index,shard,prirep,state,unassigned.reason`
- `GET _cluster/allocation/explain?pretty`
- `POST _cluster/reroute?retry_failed=true`（确认原因后）

| 原因 | 表现 | 处置 |
| --- | --- | --- |
| `NODE_LEFT` | 节点下线，副本未分配 | 等节点回来/加节点/降副本 |
| `DISK_THRESHOLD_EXCEEDED` | 目标节点超水位 | 清盘/扩容/迁 tier |
| `AWARENESS` | 没有满足 zone 约束的节点 | 补 zone/调整 awareness |
| `SAME_SHARD` | 主副本只能同节点 | 加节点（单节点无解） |
| `ALLOCATION_FAILED` | 多次分配失败 | 看 explain 的 decider，修复后 `retry_failed` |
| `CLUSTER_RECOVERED` | 集群重启恢复中 | 等恢复，看 `_cat/recovery` |

**纪律**：先 explain 再动手；不要一上来就 `reroute` 强制分配，可能把分片放到错误节点或造成数据丢失（主分片强制分配尤其危险）。

### 9.5 快照与灾备演练
**快照演练**：选最近一份快照 → 隔离集群恢复（`restored-` 前缀）→ 校验索引数/文档数/字段抽样/映射别名 → 计时对比 RTO → 记录失败项并整改。每季度至少一次，升级前必须一次。

**CCR 灾备演练**：确认 `_ccr/stats` checkpoint 追平 → 停 leader 写入 → `pause_follow` → `_close` → `unfollow` → `_open` → 切写 → 校验数据 → 回切。记录实际 RTO/RPO（切换瞬间 lag）。`unfollow` 后不再自动同步，回切要重建 follow 并接受一次全量 remote recovery。

### 9.6 监控指标体系
| 类别 | 指标 | 采集 | 告警建议 |
| --- | --- | --- | --- |
| 集群状态 | `status`、`unassigned_shards` | `GET _cluster/health` | red 立即；yellow 持续 > 10min |
| 节点 | 节点数、角色分布、离线 | `GET _cat/nodes` | 任何非预期离线 |
| JVM | 堆使用率、old GC 次数/时长 | `GET _nodes/stats/jvm` | 堆 > 75% 持续、old GC > 1s |
| 磁盘 | 各节点使用率、水位 | `GET _cat/allocation` | > 85% 预警，> 90% 严重 |
| 写入 | `write` rejected、队列 | `GET _nodes/stats/thread_pool` | rejected 持续增长 |
| 查询 | `search` rejected、P99 | 线程池 + 应用埋点 | P99 超 SLO、rejected > 0 |
| 恢复 | 进行中分片、速率 | `GET _cat/recovery` | 长时间无进展 |
| ILM | `_ilm/status`、失败 step | `GET _ilm/status`、`_ilm/explain` | 任何索引卡 error |
| SLM | 最近成功时间、失败次数 | `GET _slm/status` | 连续 2 次失败 |
| CCR | follower checkpoint 落后 | `GET <follower>/_ccr/stats` | 落后超 RPO 阈值 |
| 快照 | 耗时、仓库容量 | `GET _snapshot/_status` | 耗时突增、容量 > 80% |

监控要覆盖"集群层 + 节点层 + 业务层"。只看 green 会漏掉磁盘将满、线程池拒绝、ILM 卡死；只看 CPU 会漏掉段合并/缓存导致的慢查询。

### 9.7 变更检查单
| 变更 | 必查项 |
| --- | --- |
| 改 ILM 策略 | `_ilm/explain` 当前 phase；是否有 delete；`min_age` 起算点 |
| 改模板 | `_simulate_index` 预览；已有索引不会自动生效 |
| 加节点 | 角色、zone、`path.repo`、证书、发现配置 |
| 升级 | 快照恢复演练、deprecations 清零、节点顺序、回退方案 |
| 删索引 | 是否有快照、是否被别名/数据流引用、是否挂载可搜索快照 |
| 改安全 | 先加新 key/角色再删旧的；确认 Kibana/Beats 同步 |

**追问：线上突然大面积 unassigned，第一步做什么？**
不是重启，而是 `_cat/shards` + `_cluster/allocation/explain`：先分清是节点没了、磁盘满了、awareness 不满足还是分配重试耗尽。重启会丢现场，还可能放大恢复风暴。

---

## 10. 边界与反例清单
| # | 常见说法 | 为什么错 | 正确认知 |
| --- | --- | --- | --- |
| 1 | "有副本就不用备份" | 副本同步所有变更，误删会一起复制 | 副本防节点故障，快照防误删/灾难 |
| 2 | "快照是实时备份" | 按分片取提交点，不含未刷新写入，跨分片不同时刻 | RPO 取决于快照频率 |
| 3 | "可搜索快照是免费存储" | 完全挂载占本地盘，部分挂载占缓存 | 省本地容量，付出延迟/请求费/仓库依赖 |
| 4 | "CCR 是双活" | follower 只读，无冲突解决 | 主动-被动，切换需人工提升 |
| 5 | "`min_age: 30d` 就是写入后 30 天" | 已 rollover 的从 rollover 起算 | 保留期 = rollover 周期 + min_age |
| 6 | "delete 阶段可以反悔" | 删除不可逆，没有回收站 | 测试集群验证 + 生产审批 |
| 7 | "green 就是高可用" | 可能全在一个 AZ/磁盘将满 | 看故障域、水位、法定人数 |
| 8 | "单 AZ 多副本就够了" | 副本也在同一 AZ | 跨 AZ + awareness，或异地快照/CCR |
| 9 | "rollover 会重写数据" | 只新建索引、移动写指针 | 改映射/分片数要 reindex |
| 10 | "升级失败可以降级" | ES 不支持降级 | 重建旧集群 + 快照恢复 |
| 11 | "ILM 是精确定时器" | 默认 10 分钟轮询，动作还有耗时 | 按区间设计保留期 |
| 12 | "forcemerge 越多越好" | 过度合并吃 IO，单段过大也慢 | 只读索引合到 1 段 |
| 13 | "多个集群可同时写一个快照仓库" | 并发写会损坏仓库 | 只允许一个写集群，其余 `readonly` |
| 14 | "关掉 security 内网就安全" | 内网也会横向移动/误暴露 | 至少 TLS + 认证 + 最小权限 |

**一句话**：所有反例最终都指向同一个问题——**把"副本、快照、CCR、分层"中的某一个当成万能兜底**。它们各自只覆盖一类故障，必须组合使用并定期演练。

---

## 高频追问集
**Q1：数据流和索引 + 别名怎么选？**
只追加、按时间查询、需要自动 rollover → 数据流；需要精确控制滚动或非时间序列 → 索引 + 写别名。数据流要求 `@timestamp`，写入只认流名，不能随便改历史文档。

**Q2：rollover 的触发条件与默认值？**
`max_age`、`max_docs`、`max_size`（9.3 弃用）、`max_primary_shard_size`、`max_primary_shard_docs`，以及 `min_*` 下限。**没有数值默认值**，必须至少一个 `max_*`；空索引默认不滚，2 亿文档强制滚。

**Q3：`min_age` 从什么时候算？**
已 rollover 从 rollover 时刻；未 rollover 从创建时间；`origination_date` 可替代创建时间。rollover 的 `max_age` 始终从创建时间起算，不受 origination date 影响。

**Q4：ILM 五阶段分别做什么？**
hot 写入与 rollover；warm shrink/forcemerge/降副本；cold 完全挂载可搜索快照；frozen 部分挂载；delete 删除（默认连带删快照）。阶段间用 `min_age` 推进，10 分钟轮询。

**Q5：ILM 和 DSL 的区别？**
ILM 管索引和数据流，有完整五阶段与 shrink/allocate；DSL 只管数据流，配置在数据流上，自动 rollover、tail merge、retention，9.5 起支持 frozen 转换。同时配置时 `prefer_ilm` 默认 true。

**Q6：可搜索快照两种挂载方式？**
完全挂载（`full_copy`，`restored-`，本地完整副本，hot/cold）与部分挂载（`shared_cache`，`partial-`，节点共享缓存，frozen）。默认 0 副本，仓库是唯一完整副本。

**Q7：快照为什么是增量的？**
Lucene segment 不可变，新快照只上传新增 segment，旧段被多个快照共享；删快照只删无引用 blob。`RepositoryData`（`index-N`）、`SnapshotInfo`、`IndexMetadata` 记录引用关系。

**Q8：快照能保证跨索引同一时刻吗？**
不能。按分片取各自提交点，分片间无全局事务边界；全局快照只多包含集群状态，不代表跨分片一致。

**Q9：恢复时怎么避免覆盖线上索引？**
`rename_pattern`/`rename_replacement` 改名，或先 close；`include_global_state: false` 避免覆盖集群状态；恢复后校验再切别名。

**Q10：SLM 与 ILM delete 的关系？**
SLM 管快照创建与保留，ILM 管索引删除。可搜索快照索引依赖快照，SLM 保留期不能短于 ILM cold/frozen 阶段。

**Q11：CCR 的复制原理？**
follower 按分片拉取 leader 的操作与 segment；首次 remote recovery 传全量段，之后增量；leader 需 soft deletes，保留租约默认 12 小时，落后超租约需重建 follower。

**Q12：怎么把 follower 提升为可写索引？**
`pause_follow` → `_close` → `_ccr/unfollow` → `_open`。提升后只含暂停前数据，必须先停 leader 写入并确认 checkpoint 追平。

**Q13：CCR 和快照怎么选？**
要"能回来"用快照（便宜，RPO 分钟到小时）；要"马上能读/能切"用 CCR（贵，RPO 秒级、RTO 秒到分钟）。生产常见两者并用。

**Q14：为什么 master 要 3 个且奇数？**
选举需多数派；3 个容忍 1 个，2 个挂一个就选不出，4 个仍只容忍 1 个。生产 3 个专用 master，分布在不同 AZ。

**Q15：单 AZ 能保证高可用吗？**
只能节点级；AZ 故障时副本一起没。跨 AZ 需要 master 与 data 都铺到 3 个 AZ 并配 awareness，否则只能靠异地快照/CCR。

**Q16：升级为什么不能降级？**
ES 不支持降级；有节点跑过新版本后，集群可能已写入不可回退元数据。中途失败只能重建旧集群 + 从升级前快照恢复。

**Q17：升级节点顺序？**
data 从冷到热（frozen → cold → warm → hot → 其他 data），然后非 master/data 节点，最后 master 与 voting_only。每节点禁用分配 → flush → 重启 → 等 green → 恢复分配。

---

## 参考资料与源码锚点
官方文档（默认值与 API 口径出处）：

- ILM rollover 动作：<https://www.elastic.co/docs/reference/elasticsearch/index-lifecycle-actions/ilm-rollover>
- ILM 生命周期与 `min_age`：<https://www.elastic.co/docs/reference/elasticsearch/index-lifecycle-actions/ilm-index-lifecycle>
- ILM 配置与阶段：<https://www.elastic.co/docs/manage-data/lifecycle/index-lifecycle-management/configure-lifecycle-policy>
- 可搜索快照：<https://www.elastic.co/docs/deploy-manage/tools/snapshot-and-restore/searchable-snapshots>
- ILM `searchable_snapshot`：<https://www.elastic.co/docs/reference/elasticsearch/index-lifecycle-actions/ilm-searchable-snapshot>
- Mount snapshot API（`storage` 取值）：<https://www.elastic.co/guide/en/elasticsearch/reference/current/searchable-snapshots-api-mount-snapshot.html>
- 快照与恢复：<https://www.elastic.co/docs/deploy-manage/tools/snapshot-and-restore/self-managed>
- `fs` 仓库设置：<https://www.elastic.co/docs/reference/elasticsearch/configuration-reference/fs-repository-settings>
- 快照/恢复设置：<https://www.elastic.co/docs/reference/elasticsearch/configuration-reference/snapshot-restore-settings>
- CCR：<https://www.elastic.co/docs/deploy-manage/tools/cross-cluster-replication>
- 数据流生命周期：<https://www.elastic.co/docs/manage-data/lifecycle/data-stream>
- DSL 设置（`prefer_ilm`）：<https://www.elastic.co/docs/reference/elasticsearch/configuration-reference/data-stream-lifecycle-settings>
- 滚动升级：<https://www.elastic.co/docs/deploy-manage/upgrade/deployment-or-cluster/elasticsearch>
- 升级规划：<https://www.elastic.co/docs/deploy-manage/upgrade/plan-upgrade>
- 升级准备（7.x 索引 reindex）：<https://www.elastic.co/docs/deploy-manage/upgrade/prepare-to-upgrade>
- 9.0 迁移与 breaking changes：<https://www.elastic.co/guide/en/elasticsearch/reference/master/migrating-9.0.html>
- 订阅矩阵：<https://www.elastic.co/subscriptions>
- 集群分配与路由设置：<https://www.elastic.co/docs/reference/elasticsearch/configuration-reference/cluster-level-shard-allocation-routing-settings>
- ILM 设置（`poll_interval`）：<https://www.elastic.co/docs/reference/elasticsearch/configuration-reference/index-lifecycle-management-settings>

源码锚点（`elastic/elasticsearch`，`v9.5.0`，本轮已核对文件存在性）：

| 锚点 | 路径 | 用途 |
| --- | --- | --- |
| `IndexLifecycleService` | `x-pack/plugin/ilm/.../xpack/ilm/IndexLifecycleService.java` | ILM 调度与状态推进 |
| `TimeseriesLifecycleType` | `x-pack/plugin/core/.../xpack/core/ilm/TimeseriesLifecycleType.java` | 阶段顺序、`min_age`/动作校验 |
| `SnapshotsService` | `server/.../org/elasticsearch/snapshots/SnapshotsService.java` | 快照创建/删除协调 |
| `RestoreService` | `server/.../org/elasticsearch/snapshots/RestoreService.java` | 恢复、改名、设置覆盖 |
| `RepositoryData` | `server/.../org/elasticsearch/repositories/RepositoryData.java` | 快照清单与仓库代际 |
| `MetadataRolloverService` | `server/.../action/admin/indices/rollover/MetadataRolloverService.java` | rollover 元数据与新索引 |
| `RolloverConditions` 等 | `server/.../action/admin/indices/rollover/` | rollover 条件判定 |
| `CcrRepository` | `x-pack/plugin/ccr/.../xpack/ccr/repository/CcrRepository.java` | 把 leader 当仓库读 |
| `TransportFollowIndexAction` | `x-pack/plugin/ccr/.../xpack/ccr/action/TransportFollowIndexAction.java` | 创建 follower |
| `AutoFollowCoordinator` | `x-pack/plugin/ccr/.../xpack/ccr/action/AutoFollowCoordinator.java` | auto-follow 模式匹配 |
| `ShardFollowTasksExecutor` / `ShardFollowNodeTask` | `x-pack/plugin/ccr/.../xpack/ccr/action/` | 分片级增量复制 |
| `ApiKeyService` | `x-pack/plugin/security/.../xpack/security/authc/ApiKeyService.java` | API key 创建/认证/吊销 |
| `AllocationService` | `server/.../cluster/routing/allocation/AllocationService.java` | 分片分配与故障处理 |
| `DataStreamLifecycle` | `server/.../cluster/metadata/DataStreamLifecycle.java` | DSL 保留期模型 |

> **锚点更正**：任务描述里的 `LifecycleService` 在 9.5 已不存在，实际类名是 `IndexLifecycleService`；`SnapshotService` 实际为 `SnapshotsService`；`FollowIndexTask` 在 9.5 不存在，对应实现是 `TransportFollowIndexAction`（创建 follower）、`AutoFollowCoordinator`（自动跟随）与 `ShardFollowTasksExecutor`/`ShardFollowNodeTask`（分片复制）。按旧类名检索源码会一无所获。

> **口径说明**：① 默认值按 9.5 文档核实；rollover 条件**没有数值默认值**，旧文里的"默认 50GB"是 Kibana 向导默认，不是 API 默认。② `max_size` 自 9.3 弃用，9.5 仍可用但告警。③ mount API 的 `storage` 在 9.x 为 `full_copy`/`shared_cache`，旧资料的 `local` 已不是合法值。④ CCR/可搜索快照/审计/SSO 许可以订阅矩阵为准，Platinum 自 2026 年起不再向新客户出售。⑤ 字段级/文档级安全的具体档位未逐项核对，标注为"付费档（Platinum/Enterprise）"。⑥ 9.0 的 boolean `date_histogram` 移除与 Snowball reindex 依据官方 9.0 迁移文档；9.5 是否保留兼容层未逐项核对。

---

## 附：一页速记
**索引组织**
1. 索引是物理单位，数据流是时间序列写入单位，别名是查询/写入入口；数据流写索引 = 最大 generation。
2. 数据流后备索引 `.ds-<name>-<yyyy.MM.dd>-<gen>`，必须有 `@timestamp`，只能经模板创建。
3. 模板 = `_index_template`（优先级、`composed_of`）+ `_component_template`；只在创建时生效。
4. rollover 条件无默认值，至少一个 `max_*`；空索引默认不滚，2 亿文档强制滚；`max_size` 9.3 弃用。

**ILM**
5. 五阶段 hot/warm/cold/frozen/delete；rollover 只能在 hot；默认 10 分钟轮询。
6. `min_age` 已 rollover 从 rollover 起算，未 rollover 从创建起算；`max_age` 始终从创建起算。
7. shrink 减分片、forcemerge 合段、allocate 改副本/分配、searchable_snapshot 挂快照、delete 不可逆。
8. 策略必须通过模板/索引设置绑定；`_ilm/explain` 看卡点，`_ilm/retry` 重试。
9. DSL 8.14 GA，只管数据流；`prefer_ilm` 默认 true；9.5 支持 frozen 转换。

**分层与快照存储**
10. tier：content/hot/warm/cold/frozen；`_tier_preference` 决定落点；`data` 角色覆盖专用 tier。
11. 完全挂载 `full_copy`（`restored-`，本地完整副本）；部分挂载 `shared_cache`（`partial-`，共享缓存）。
12. 可搜索快照默认 0 副本，仓库是唯一完整副本；跨区 egress 可能比本地盘更贵。

**快照**
13. 快照 = 段级增量 + 元数据；段不可变，旧段被多快照共享；删快照只删无引用 blob。
14. 仓库：fs（`path.repo`）、s3/gcs/azure 内置、hdfs 需插件；`compress` 只压元数据，`max_snapshot_bytes_per_sec` 40mb。
15. 恢复用 `rename_pattern` 改名，`include_global_state: false`；快照不保证跨分片同一时刻。
16. SLM 定时拍快照，保留期不能短于 ILM cold/frozen；`wait_for_snapshot` 防删早。

**CCR**
17. CCR = leader 可写、follower 只读、follower 拉取；分片级复制，leader 需 soft deletes（租约 12h）。
18. 提升 follower：pause → close → unfollow → open；先停写、确认 checkpoint。
19. CCR 是 Platinum（新客户实际 Enterprise），不是双活；leader 删除/ILM 策略/安全配置不复制。

**HA 与升级**
20. 3 个 master-eligible 分布 3 AZ，容忍 1 个故障；2 个 master 无容错；单 AZ 只保证节点级 HA。
21. 升级不可降级；先升最新 8.19、清 deprecations、备快照；data 从冷到热，master 最后。
22. 9.0：Lucene 10/JDK 21、Entitlements 取代 SecurityManager、Snowball reindex、boolean date_histogram 移除。

**安全与运维**
23. 安全默认开启；传输层 TLS 必须，HTTP TLS 强烈建议；应用用 API key，不用 `elastic`。
24. 审计 Enterprise（历史 Gold 合同按原合同）、SSO Enterprise、CCR Platinum、可搜索快照 Enterprise；TLS/RBAC/API key 在 Basic。
25. 磁盘 85/90/95% 三档水位；flood 后索引只读；unassigned 先 `allocation/explain`，不要重启。
26. 监控五件套：集群状态、JVM/GC、磁盘、线程池 rejected、ILM/SLM/CCR 状态；快照与切换必须演练。

**一句话**
> ES 的高可用不是"多副本"三个字，而是**ILM 管时间、快照管可恢复、CCR 管跨集群、故障域管物理分布**；四者各覆盖一类故障，任何一项缺失，都会在某一类灾难里变成"数据在，但服务不在"或"服务在，但数据回不来"。

# 写入链路、refresh 与近实时语义：一条文档从 ack 到可搜索

> 一句话概括：Elasticsearch 的写入不是「存进数据库再查」，而是「先让 Lucene 收下、再写 translog 保命、等 refresh 生成新 segment 才可搜、等 flush 才有新的 commit point、等 merge 才真正回收旧数据」——把这五个时间点分清，才能回答「为什么刚写完查不到」「refresh 了为什么还会丢」「bulk 为什么会 429」。

预计阅读时间：大约 90 分钟

所属主题：[Elasticsearch 常见面试题总结](summary.md)

版本基线：Elasticsearch 9.5（截至 2026-11 最新补丁 9.5.7）；9.0（2025-04）起以 Lucene 10 / JDK 21 为基线；9.2 起新建索引默认 `index.mapping.exclude_source_vectors: true`，`dense_vector`、`sparse_vector`、`rank_vectors` 不再写入磁盘上的 `_source`（检索时可按需 rehydrate），这会直接影响写入体积与存储估算。本文所有默认值都对照 9.x 官方文档核实过，与 7.x/8.x 老资料不一致的地方会显式标注。

---

## 0. 怎么读这篇

### 0.1 阅读路线

| 读者 | 建议阅读 | 关注点 |
| --- | --- | --- |
| 初级 / 刚接触 ES | 第 1、2、3 章，第 11 章 Q1~Q6 | 一次写入经过谁、refresh 和 flush 到底差在哪，能解释「刚写完为什么搜不到」 |
| 中级 / 日常开发 | 全部，重点 1.3~1.6、3.2~3.5、4.2~4.4、5.2~5.5 | 路由与副本 ack、refresh 参数、translog 持久化、bulk 部分失败与 429 |
| 高级 / 准备面试 | 1.5、3.3、4.3、6.3、7.2、8.2、第 10 章 | 源码链路、`RefreshListeners`、丢失窗口推导、乐观锁与语义边界 |
| 资深 / 做架构选型 | 第 9、10 章，5.3~5.4、7.4、8.4 | 写入容量模型、参数取舍、ES 能不能当权威存储 |

### 0.2 目录

1. 写请求全链路：协调、路由、主分片、副本与 ack
2. buffer、refresh、flush、merge：四件事别混
3. refresh 与近实时：1 秒的承诺是怎么兑现的
4. translog 与持久化边界：refresh 可见不等于落盘
5. bulk：为什么快、怎么批量、429 与部分失败
6. 并发控制：`_version`、`if_seq_no` 与乐观锁的边界
7. update 的真相：全量替换、读改写与 `_update_by_query`
8. 删除：tombstone、`.liv` 与 merge 才回收磁盘
9. 写入性能与容量：mapping、副本、refresh、buffer 与段合并
10. 语义边界：NRT 的「近」、无跨文档原子性与写后读
11. 高频追问集
12. 参考资料与源码锚点
附：一页速记

### 0.3 先把默认值钉死

面试里最容易翻车的不是原理，而是把老版本的默认值当现状。下表是本文用到的数字，均已核实：

| 参数 / 行为 | 9.x 默认值 | 备注与常见误传 |
| --- | --- | --- |
| `index.refresh_interval` | `1s` | Serverless 为 `5s`；`-1` 关闭周期 refresh |
| `index.search.idle.after` | `30s` | 未显式设置 refresh 间隔时，30s 无搜索的分片停止后台 refresh |
| `index.translog.durability` | `request` | 每次请求 fsync；`async` 才按间隔刷 |
| `index.translog.sync_interval` | `5s` | 仅 `async` 模式下生效，最小 `100ms` |
| `index.translog.flush_threshold_size` | `10GB` | **8.11 及更早是 `512mb`，8.15 起是 `10GB`**（8.12–8.14 未逐版核实），老资料常写错 |
| `indices.memory.index_buffer_size` | JVM 堆的 `10%` | 所有分片共享；单分片重度写入的经验上限约 512MB |
| `index.max_refresh_listeners` | `1000` | 等待 refresh 的 listener 上限，超了强制 refresh |
| `wait_for_active_shards` | `1` | 只等主分片 active，不代表副本写成功 |
| `retry_on_conflict` | `0` | 只对 `_update` 生效 |
| `delete_by_query` 的 `conflicts` | `abort` | 可改 `proceed`，冲突计数不中断 |
| bulk 协调线程池队列 | `10000` | 9.1 起 bulk 协调走 `write_coordination` 池 |

两个特别容易传错的点，先在这里纠正：

- **「`consistency` 参数在 7.0 被 `wait_for_active_shards` 取代」不准确。** 早在 5.0.0-alpha5 的发布说明里就写明「`write_consistency` 参数已重命名为 `wait_for_active_shards`」（2016-08）；到 6.8 的 Index API 文档里已经找不到 `consistency`。7.0 真正的破坏性变更之一是「internal versioning 不再用于乐观并发控制，改用 seq_no」。
- **「bulk 一次 1000 条」没有官方依据。** bulk 没有条数上限，只有 HTTP 请求体上限（默认 100MB）；最接近「1000」的默认值是 `index.max_refresh_listeners: 1000` 和线程池队列 10000，别混为一谈。

---

## 1. 写请求全链路：协调、路由、主分片、副本与 ack

### 1.1 结论

**一次写请求至少经过「客户端 → 协调节点 → 主分片 → 副本」四跳；协调节点只做解析、路由和汇总，真正的写入发生在主分片，主分片同步转发给当时在同步集合里的副本，等它们都完成才向客户端返回成功。** 默认 `durability=request` 时，返回成功代表「已写入并完成 translog 持久化」，**不代表「已经可被 search 搜到」**——后者要等 refresh。

五个阶段：

| 阶段 | 在哪里发生 | 关键动作 | 失败后果 |
| --- | --- | --- | --- |
| ① 解析 | 协调节点 | 解析 NDJSON/JSON，取出 `_index`、`_id`、`_routing`、`if_seq_no` 等 | 请求级 400，整批不执行 |
| ② 路由 | 协调节点 | 按 `_routing`（缺省用 `_id`）哈希取模选主分片 | 找不到 active 主分片 → 503/超时 |
| ③ 主分片写入 | 主分片所在节点 | Lucene 收文档 → 写 translog → 更新 version map → 分配 `_seq_no` | 整体失败，客户端收到错误 |
| ④ 副本复制 | 主分片 → 副本所在节点 | 同步转发操作，副本重放并 fsync | 主分片成功、副本失败会出现在 `_shards.failed` |
| ⑤ 汇总返回 | 协调节点 | 汇总 `_shards`、`_seq_no`、`_primary_term` | 超时后客户端不知道写没写成功 |

### 1.2 全景时序

```mermaid
sequenceDiagram
    participant C as Client
    participant Co as 协调节点
    participant P as 主分片 P0
    participant R1 as 副本 R0-1
    participant R2 as 副本 R0-2
    C->>Co: POST /orders/_doc/1（NDJSON 或 JSON）
    Co->>Co: 解析；取 _id=1、_routing（缺省=id）
    Co->>Co: shard = floorMod(murmur3(routing ?: id), N)
    Co->>Co: wait_for_active_shards 检查（默认 1）
    Co->>P: 转发写请求（BulkShardRequest / 单条写）
    P->>P: Lucene 收文档进内存 buffer
    P->>P: translog.add + fsync（durability=request）
    P->>P: 更新 LiveVersionMap，分配 _seq_no/_primary_term
    P->>R1: 同步复制（携带 seq_no、primary_term）
    P->>R2: 同步复制
    R1-->>P: ack（副本也已写 translog）
    R2-->>P: ack
    P-->>Co: shard 级响应（_seq_no、_primary_term、_shards）
    Co-->>C: 200 OK
    Note over C,P: 此刻文档已持久化，但未必可被 search 搜到<br/>要等下一次 refresh
```

这张图有两个容易被忽略的点：

1. **副本是同步复制，不是异步追日志。** 与 MySQL 主从异步复制不同，ES 的写请求在返回前就要求副本完成（至少是当时在同步集合里的副本）；「主从延迟」在 ES 写入路径上主要表现为**慢副本拖高尾延迟**，而不是「从库还没追上」。
2. **`wait_for_active_shards` 是写之前的检查，不是写之后的保证。** 它只确认「有这么多份 shard 处于 active」，检查通过后副本仍可能在复制阶段失败。

### 1.3 协调节点：解析与路由

**结论**：协调节点不存数据，只做三件事——解析请求、按路由算出目标分片、把请求转发给主分片并汇总结果。路由公式是 `floorMod(murmur3(routing 或 id), routingNumShards) / routingFactor`，默认路由值就是文档 `_id`。

**机制**（源码按 9.2 分支核实）：

- NDJSON 的解析在 `BulkRequestParser`：`parseActionLine` 读第一行 action/metadata，`parseAndConsumeDocumentLine` 读第二行 source；`delete` 没有第二行。官方文档特别说明：「只有 `action_meta_data` 在接收节点侧被解析」，source 行按字节切片转发，避免协调节点把大文档反序列化一遍。
- 9.x 的路由**不在 `TransportBulkAction` 里**。`TransportBulkAction` 现在只负责补齐索引、自动建索引、rollover 等前置动作，然后把请求交给同包的 `BulkOperation`；`BulkOperation#groupRequestsByShards` 对每个 item 调：

```java
IndexRouting indexRouting = concreteIndices.routing(concreteIndex);
docWriteRequest.preRoutingProcess(indexRouting);
int shardId = docWriteRequest.route(indexRouting);
docWriteRequest.postRoutingProcess(indexRouting);
```

- `IndexRouting` 的默认实现 `Unpartitioned` 最终落到：

```java
Math.floorMod(Murmur3HashFunction.hash(routing == null ? id : routing), routingNumShards)
    / routingFactor
```

**边界/代价**：

- 自定义 `_routing` 会把同一路由值的文档钉在同一分片。用 `tenant_id` 做路由，大租户会变成热点分片；用随机 `_id`（自动 ID）则分布均匀。**路由的收益是「同路由的查询只打一个分片」，代价是「热点与数据倾斜」**。
- 路由值一旦写入就绑定分片。后续 `GET`、`UPDATE`、`DELETE` 必须带**同一个** `_routing`，否则会找不到文档；改路由值等于在新分片写一条新文档，旧文档还在。
- 路由分片数在索引创建时固定（`number_of_routing_shards` 允许未来 split），不能靠改 `number_of_shards` 重分布已有数据。

**实践/追问**：

```json
PUT /orders/_doc/1001?routing=user-42
{ "order_id": "1001", "user_id": "user-42", "amount": 99 }

GET /orders/_doc/1001?routing=user-42
```

追问「为什么默认用 `_id` 路由」：因为 `_id` 天然唯一且（自动生成时）随机，哈希后分布均匀；代价是「按业务键的范围查询」无法只打一个分片，只能 scatter-gather。

### 1.4 wait_for_active_shards：写之前的门槛

**结论**：`wait_for_active_shards` 默认 `1`，含义是「每个主分片 active 就开写」；可以设成 `all` 或 `1 ~ number_of_replicas+1` 的整数，用来降低「写到一个孤零零的主分片」的概率。**它在写入开始前检查，不能保证写入后副本一定成功。**

| 取值 | 含义 | 适用 |
| --- | --- | --- |
| `1`（默认） | 只等主分片 active | 普通业务，追求可用性 |
| `2` / `3` … | 等指定份数的 shard active | 关键写入，愿意用可用性换冗余 |
| `all` | 等 `number_of_replicas+1` 份全部 active | 最严格，副本缺失时直接写不进去 |
| `index-setting` | 沿用索引级 `index.write.wait_for_active_shards` | 统一治理 |

官方文档对它的边界写得很直白：

> "It is important to note that this setting greatly reduces the chances of the write operation not writing to the requisite number of shard copies, but it does not completely eliminate the possibility, because this check occurs before the write operation starts."

也就是说：检查通过之后，复制仍可能失败；真实结果要看响应的 `_shards` 段。

```json
{
  "_index": "orders",
  "_id": "1001",
  "result": "created",
  "_shards": { "total": 2, "successful": 1, "failed": 0 },
  "_seq_no": 0,
  "_primary_term": 1
}
```

`total: 2` 是「主 + 1 副本」，`successful: 1` 说明副本当时没分配或没写成功——请求仍然成功，因为 `wait_for_active_shards=1`。

**实践**：3 副本的索引可以把 `wait_for_active_shards` 设为 `2`，避免「只剩主分片还活着时仍然接受写入」。代价是副本不足时写入直接失败（503/超时），这是**用可用性换冗余**的显式决策，不是免费的可靠性。

### 1.5 主分片：Lucene 先收，translog 后写

**结论**：主分片收到请求后，**先把文档交给 Lucene 的 `IndexWriter`（进入内存 buffer），成功后再追加 translog，最后更新 `LiveVersionMap` 并分配 `_seq_no`；三者都完成才允许 ack。** 这看起来与「先写 WAL 再改内存」的教科书顺序相反，原因是 Lucene 的 RAM buffer 本身不是持久结构，先写它不会破坏崩溃一致性。

`InternalEngine#index` 的核心顺序（9.2 源码，节选）：

```java
@Override
public IndexResult index(Index index) throws IOException {
    // ... 版本检查、Lucene 写入计划 ...
    indexResult = indexIntoLucene(index, plan);
    if (index.origin().isFromTranslog() == false) {
        final Translog.Location location;
        if (indexResult.getResultType() == Result.Type.SUCCESS) {
            location = translog.add(new Translog.Index(index, indexResult));
        } else {
            // 文档级失败也写一个 NoOp，保证 seq_no 连续
            location = innerNoOp(noOp).getTranslogLocation();
        }
        indexResult.setTranslogLocation(location);
    }
    if (plan.indexIntoLucene && indexResult.getResultType() == Result.Type.SUCCESS) {
        versionMap.maybePutIndexUnderLock(index.uid(),
            new IndexVersionValue(translogLocation, plan.versionForIndexing,
                index.seqNo(), index.primaryTerm()));
    }
    localCheckpointTracker.markSeqNoAsProcessed(indexResult.getSeqNo());
    return indexResult;
}
```

三个细节：

- `origin().isFromTranslog() == false` 的判断说明：**从 translog 回放的操作不会再写一遍 translog**，否则恢复会自我复制。
- 文档级失败（比如 mapping 冲突）不是「什么都不留」，而是写一个 `NoOp` 占住 `seq_no`，保证同一分片上的序号连续，副本才能按序号对齐。
- `LiveVersionMap` 是实时 GET 的加速层：刚写入、还没 refresh 的文档，`GET /index/_doc/id` 可以靠它 + translog 读到；`_search` 读不到。

**边界**：Lucene 内存 buffer 不是持久化；掉电后它里面的东西会没，但 translog 可以重放。**ack 的持久性来自 translog，不来自 buffer。**

**追问**：「为什么 seq_no 是 per-shard 的？」因为它只需要在分片内单调，用来做副本一致性、乐观锁和恢复对齐；跨分片没有全局顺序。

### 1.6 副本与 ack：同步复制，但不是「所有配置副本」

**结论**：主分片把操作同步转发给**当前 in-sync 的副本**，等它们完成后才向协调节点返回；副本失败不会回滚主分片，但会体现在 `_shards.failed`，并由主分片把该副本移出同步集合。

**机制**：

- 副本执行的是 `IndexShard#applyIndexOperationOnReplica`，带着主分片分配的 `seq_no` 和 `primary_term`，**不重新生成 ID/版本**；
- `durability=request` 时，主分片和每个已分配副本都要 fsync translog 才算成功（官方文档原话：success is reported "after the translog has been successfully fsync'ed and committed on the primary and on every allocated replica"）；
- `BulkShardRequest` 会继承顶层请求的 `wait_for_active_shards`，但真正的复制由 `TransportReplicationAction` 的 primary/replica 两段完成。

**边界/代价**：

- **副本不是越多越好**：写放大 = 1 + 副本数，网络与磁盘都按这个倍数增长；3 副本意味着一份文档写 4 次。
- **慢副本会拖尾延迟**：主分片要等所有 in-sync 副本；一个副本 GC 或磁盘抖动，整条写请求变慢。ES 会把长期跟不上的副本踢出 in-sync 集合，但这需要时间。
- **副本失败不等于写失败**：主分片成功、副本失败时，客户端仍可能收到 200，只是 `_shards.failed > 0`。要不要因此告警，是业务决策。

**实践**：把 `_shards.failed`、`thread_pool.write.rejected`、`indexing_pressure` 一起看；只盯 `took` 会漏掉「副本悄悄失败、主分片独自扛」的情况。

### 1.7 失败路径与重试语义

| 失败点 | 客户端看到 | 数据状态 | 重试建议 |
| --- | --- | --- | --- |
| 协调节点解析失败 | 400 `mapper_parsing_exception` / `illegal_argument_exception` | 整批未执行 | 修数据，不要重试 |
| 无 active 主分片 | 503 `unavailable_shards_exception` / 超时 | 未写入 | 退避重试，等分片恢复 |
| 主分片 Lucene 写失败 | 500 / item 级 error | 该条未成功 | 视错误类型重试 |
| 副本复制失败 | 200，`_shards.failed > 0` | 主分片已写，副本缺 | 靠副本恢复/重新分配补齐 |
| 客户端等待超时 | 超时，无明确结果 | **可能已写入** | 用 `_id` 幂等重试，先查再写 |

**重试的幂等性是分水岭**：

- `PUT /index/_doc/<显式 id>`：同 id 重试是覆盖，幂等；
- `POST /index/_doc`（自动 ID）：每次生成新 id，重试会**产生重复文档**；
- `PUT /index/_create/<id>`：已存在返回 409，重试安全但需要处理冲突；
- `_bulk` 里的 `index` 与 `create` 同上。

所以「至少一次」的写入链路，应该用**显式业务 ID + index**，或者用 `create` + 冲突视为成功；不要用自动 ID 做可重试写入。

---

## 2. buffer、refresh、flush、merge：四件事别混

### 2.1 一张表分清

| 机制 | 作用对象 | 触发方式 | 结果 | 是否可搜 | 是否持久 |
| --- | --- | --- | --- | --- | --- |
| Lucene buffer | 内存中的待索引文档 | 每次写入 | 文档进入 `IndexWriter` 的 RAM buffer | 否 | 否 |
| translog | 追加写的 WAL 文件 | 每次写入 + fsync | 操作可重放 | 否 | `request` 模式下是 |
| refresh | Lucene 内存 buffer → 新 segment | 默认每 1s / `?refresh` / `_refresh` | 生成并打开新 segment | **是** | 段文件在 page cache，未必 fsync |
| flush | Lucene commit + translog 滚动 | translog 超 `flush_threshold_size`（10GB）或超 `flush_threshold_period`（默认 30m）/ `_flush` / 恢复前 | 新 commit point；旧 translog 可清理 | 是（本来就可搜） | **是** |
| merge | 多个 segment 合并 | 后台 merge 策略 | 段变少、删除被物理回收 | 不改变可见性 | 是（新段写盘后替换） |

一句话：**buffer 是「还没整理」，refresh 是「可以看了」，flush 是「签字画押」，merge 是「把旧纸扔掉重抄」**。

`flush_threshold_period`（默认 30m）是低写入分片的兜底：即使 translog 没到 10GB，长时间没有 flush 也会强制触发一次，避免恢复时重放窗口无限拉长。

### 2.2 数据流

```mermaid
flowchart LR
    W["写请求"] --> B["Lucene 内存 buffer<br/>不可搜"]
    B -->|"索引成功"| T["translog 追加<br/>request 模式立即 fsync"]
    B -->|"refresh（默认 1s）"| S["新 segment<br/>在 page cache 中打开<br/>可搜"]
    S -->|"flush / commit"| D["Lucene commit point<br/>段文件落盘"]
    T -->|"flush 后旧 generation 可清理"| D
    S -->|"后台 merge"| M["合并后的大 segment"]
    M -->|"替换旧段"| D
    D -.->|"merge 回收删除"| F["磁盘空间释放"]
```

### 2.3 可见性与持久性的四象限

| 状态 | 可被 search 搜到 | 掉电后还在 | 说明 |
| --- | --- | --- | --- |
| 写完，未 refresh | 否 | 是（`request`） | translog 已 fsync；GET 可按 id 读到 |
| refresh 后，未 flush | 是 | 大概率（段在 page cache，未 fsync） | 掉电后靠 translog 重放重建 |
| flush 后 | 是 | 是 | 有新 commit point，旧 translog 可清理 |
| merge 后 | 是 | 是 | 删除的文档被物理回收，磁盘下降 |

这张表是本文最重要的一张：**「可搜」和「持久」是两个独立维度**。refresh 只改前者，flush 才同时改后者；merge 只改「磁盘占用」，不改前两者。

### 2.4 时间线的三个关键点

一条文档的典型时间线是：`t=0` 写入并 fsync translog；`t=0~1s` 不可 search、但可按 id GET；`t=1s` refresh 后可 search；之后某次 flush 生成 commit point，某次 merge 回收旧段。**记住三个断点——ack、refresh、flush——就不会把「可见」「持久」「回收」混为一谈。**

---

## 3. refresh 与近实时：1 秒的承诺是怎么兑现的

### 3.1 默认值不是「固定 1 秒刷新所有索引」

**结论**：默认 `index.refresh_interval: 1s`，但有两个重要限定：**只对最近 30 秒有过搜索的索引做后台 refresh**；**如果索引显式设置了 refresh 间隔，就不再享受「search idle 跳过」的优化**。

官方文档：

> "By default, Elasticsearch periodically refreshes indices every second, but only on indices that have received one search request or more in the last 30 seconds."

7.0 的破坏性变更里也写了：

> "Shards belonging to an index that does not have an explicit `index.refresh_interval` configured will no longer refresh in the background once the shard becomes 'search idle'..."

这两句话合起来解释了一个常见现象：**一个没人查的索引，写入后可能很久都搜不到**——不是坏了，是它进入了 search idle，后台 refresh 停了；下一次搜索会把请求「park」到下一次 refresh。

**实践**：如果业务依赖「写入后 1 秒内可搜」，要么显式设置 `refresh_interval`（比如 `1s`），要么在查询侧接受第一次查询可能触发 refresh 的额外延迟。别把「默认 1s」当成「任何索引都 1s」。

### 3.2 `?refresh` 的三种语义

| 取值 | 行为 | 返回时机 | 代价 |
| --- | --- | --- | --- |
| `false`（默认） | 不做任何 refresh 动作 | 写入完成即返回 | 最便宜；可见性交给周期 refresh |
| `true`（或空 `?refresh`） | **强制**对受影响的分片立即 refresh | refresh 完成后返回 | 生成小段，影响其他请求的搜索性能 |
| `wait_for` | 不强制，**等下一次 refresh** 把自己的变更带出来 | 该变更可见后返回 | 最多等一个 refresh 间隔；占用 listener 名额 |

官方对 `true` 的警告很重：它会产生 "tiny segments"，在写入、搜索、merge 三个阶段都要付代价。对 `wait_for` 的定义则是「不强制立即 refresh，而是等一次 refresh 发生」。**系统正在跑时用 `wait_for`，一次性脚本要立刻看到结果才用 `true`。**

### 3.3 `refresh=wait_for` 为什么不保证「立刻可见」

**结论**：`wait_for` 只是「登记一个 listener，等下一次 refresh 把我的 translog 位置带过可见水位」，它不触发 refresh。所以正常情况下它要等**最多一个 `refresh_interval`**；如果 refresh 被关掉（`-1`），它会**无限等**。

**机制**（`RefreshListeners`，9.2 源码核实）：写入完成后 `IndexShard` 把「这条操作在 translog 里的位置」交给 `addOrNotify(location, listener)`；如果已可见就直接回调，否则登记 listener 挂起；`beforeRefresh` 记录当前位置，`afterRefresh` 触发所有 `location <= currentRefreshLocation` 的 listener。listener 上限是 `index.max_refresh_listeners`（默认 1000），**超限时不再排队，而由当前线程强制 refresh，并在响应里返回 `"forced_refresh": true`**。

**边界/代价**：`wait_for` 会占住 listener 名额，高并发「写完立刻查」很快打满 1000 个，然后退化成强制 refresh——**你以为在等，其实在制造小段**；`refresh_interval: -1` 时它会无限等；bulk 在每个分片只占一个名额，与修改条数无关；官方建议不要串行发多个 `wait_for`，合并成一个 bulk。

**实践**：`PUT /orders/_doc/1001?refresh=wait_for` 适合系统运行中、不想扰动别人搜索的场景；`refresh=true` 只用于「一次性脚本必须立刻看到结果」，并接受小段与后续 merge 成本。

### 3.4 refresh 的代价：小段、搜索放大、merge

每次 refresh 都会生成一个新 segment，哪怕只有一条文档。后果有三条：段数量上升，搜索要遍历更多段；小段碎片让 merge 写放大；新 reader 与 page cache 抖动带来额外 CPU/内存开销。**1s 是「近实时」与「索引效率」的折中；日志类允许 30s 延迟时，调大间隔能显著提升写入吞吐。** 缓解手段只有两个：控制 refresh 频率，别每条都 `refresh=true`；给文件系统 cache 留足内存（官方建议至少一半）。

### 3.5 批量导入时设 `refresh_interval: -1`

**结论**：批量导入时关闭周期 refresh，可以避免「一边写一边生成大量小段」，吞吐通常明显提升；代价是**导入期间数据不可搜**，且必须记得恢复设置。

标准做法（官方 Tune for indexing speed 的口径）：

```json
PUT /logs-2026.11/_settings
{ "index": { "refresh_interval": "-1", "number_of_replicas": 0 } }

# 导入 bulk ...

PUT /logs-2026.11/_settings
{ "index": { "refresh_interval": "1s", "number_of_replicas": 1 } }

POST /logs-2026.11/_forcemerge?max_num_segments=5
```

**收益**：不在导入过程中反复生成小段，减少 merge 压力；副本数为 0 时写放大从 `1+R` 降到 1；translog 仍是 `request` fsync，持久性不变。

**风险**：导入期间 `_search` 看不到新数据，依赖搜索的校验会失败；此时发 `refresh=wait_for` 会**一直挂着**（`-1` 不会自动 refresh）；忘记恢复设置会让索引长期「写完很久才可搜」；`number_of_replicas: 0` 期间节点故障会丢数据；`_forcemerge` 很重，只对只读索引做。

一句话：**关 refresh 换的是吞吐，不是正确性；持久性仍由 translog 负责。**

### 3.6 Dev Tools 实验：亲眼看「写入 ≠ 可搜」

```json
PUT /nrt-demo
{ "settings": { "index": { "number_of_shards": 1, "number_of_replicas": 0 } } }

PUT /nrt-demo/_doc/1
{ "msg": "hello" }

GET /nrt-demo/_count        # 大概率 0，取决于是否恰好跨过 refresh 周期
GET /nrt-demo/_doc/1        # realtime GET，能读到
POST /nrt-demo/_refresh
GET /nrt-demo/_count        # 1
```

预期：`_count` 第一次可能是 `0`，`GET /_doc/1` 一定返回文档，`_refresh` 之后 `_count` 变成 `1`——把「search 可见性」与「按 id 读取」两条路径的差异摆在台面上。

---

## 4. translog 与持久化边界：refresh 可见不等于落盘

### 4.1 translog 是什么

**结论**：translog 是 **ES 在 Lucene 之上实现的 WAL**——所有 index/delete/update 操作在 ack 之前追加到 translog，分片恢复时重放「最后一个 Lucene commit 之后」的操作。它保证的是**崩溃恢复**，不是**搜索可见性**。

- 每个分片一个 translog，按 generation 滚动；flush 后旧 generation 可清理；
- 操作记录包含 `_id`、`_source`、`seq_no`、`primary_term` 等，足够重建 Lucene 文档；
- 从 translog 回放时 `origin().isFromTranslog() == true`，不会再写一遍 translog。

### 4.2 `request` vs `async`

| 维度 | `request`（默认） | `async` |
| --- | --- | --- |
| fsync 时机 | 每次 index/delete/update/bulk 请求后 | 每 `sync_interval`（默认 5s） |
| ack 前是否落盘 | 是（主分片 + 每个已分配副本） | 否 |
| 掉电丢失窗口 | 已 ack 的基本不丢（除非磁盘/缓存撒谎） | 最多约 `sync_interval` 的已 ack 写 |
| 写入延迟 | 多一次 fsync，延迟高 | 延迟低，吞吐高 |
| 适用 | 权威数据、订单、账务 | 可重放的日志/指标、批量导入 |

官方文档对 `async` 的后果写得很直接：

> "In the event of a failure, all acknowledged writes since the last automatic commit will be discarded."

注意「acknowledged」三个字：**`async` 下客户端已经收到 200 的写入，也可能在掉电后消失**。这是它和 `request` 的本质区别。

### 4.3 掉电到底丢什么

| 场景 | `request` | `async` |
| --- | --- | --- |
| JVM 进程崩溃（操作系统正常） | 已 ack 不丢；未 ack 的可能丢 | 最多丢 `sync_interval` 内已 ack 的写 |
| 操作系统崩溃 / 主机掉电 | 已 ack 且 fsync 成功的写不丢；fsync 之后的页缓存丢失由磁盘保证 | 最多丢 `sync_interval` 内已 ack 的写 |
| 磁盘损坏 / 静默错误 | fsync 也不保证；靠副本与快照 | 同左，且窗口更大 |
| 分片所在节点失联后恢复 | 从 translog 重放未 commit 的操作 | 同左，但重放点更旧 |

两个容易被忽略的边界：

- **fsync 只保证「数据到了存储设备」，不保证「存储设备不撒谎」**。企业级 SSD 的写缓存、虚拟化层的缓存都可能让 fsync 的语义打折；真正的兜底是副本 + 快照 + 可重放的上游数据。
- **`request` 不是「每个副本都 fsync 后才回主分片」的强一致协议**。副本失败会被记录并移出同步集合，主分片仍然可以成功；它不是 Raft，没有多数派提交的概念。

### 4.4 为什么「refresh 可见」不等于「落盘」

这是面试最爱挖的一层。拆开看：

1. **refresh 做的事**：把 Lucene 内存 buffer 里的文档写成一个新 segment 文件，**写入文件系统页缓存**，然后打开一个新的 `IndexReader` 让搜索能看到。它**没有调用 `fsync`**。
2. **搜索读的是什么**：页缓存。段文件在 page cache 里就能被读，所以「可见」不需要落盘。
3. **掉电后怎么办**：页缓存里的段没了，但 translog 里有操作记录；分片恢复时重放 translog，重建这些文档。
4. **flush 做的事**：调用 Lucene `IndexWriter#commit`，把段文件与 `segments_N` 提交点 fsync 到磁盘；然后 translog 滚动到新 generation，旧的可以清理。

所以：

> **refresh = 可见性边界；flush = 持久化边界；translog = 崩溃恢复的保险。**

把这三者混为一谈，就会得出「refresh 了所以数据安全了」的错误结论。

### 4.5 `flush_threshold_size`：10GB 不是「攒够 10GB 才安全」

**结论**：`index.translog.flush_threshold_size` 现行默认 **10GB**（8.11 及更早是 `512mb`，8.15 起是 10GB；8.12–8.14 未逐版核实）。它的作用是**限制「未 commit 操作」的总大小，避免恢复时重放太久**，不是持久化阈值。

- translog 里存的是「还没进入 Lucene commit point」的操作；这些操作已经可读（通过 translog/version map），但恢复时要重放；
- 阈值到了就触发 flush，生成新的 Lucene commit point，旧 translog 才能清理；
- 阈值越大，写入越少触发 flush，短期吞吐更好；但崩溃恢复要重放的日志更多，恢复时间更长；
- 很多团队会主动把它调到 `512mb ~ 2GB`，用「更频繁的 flush」换「更短的恢复时间」。这是**恢复时间 vs 写入吞吐**的取舍。

查看 translog 状态：

```json
GET /orders/_stats/translog?human

POST /orders/_flush
```

**边界**：flush 本身也会产生 IO（commit 要 fsync 段文件），频繁 flush 会拖低写入吞吐；不要把它当「越频繁越安全」的旋钮。持久性由 `durability=request` 保证，flush 只影响恢复速度与 translog 清理。

### 4.6 实践建议

| 场景 | durability | refresh | 说明 |
| --- | --- | --- | --- |
| 订单/账务等权威数据 | `request` | `1s` 或按业务 | 不省 fsync；副本 ≥ 1；快照兜底 |
| 日志/指标，可重放 | `request` 或 `async` | `30s` 或 `-1`（导入期） | 先确认上游能重放，再接受丢失窗口 |
| 批量导入 | 可重放的日志/指标可切 `async`（最多丢 5s 已 ack 写）；权威数据/订单保持 `request` | `-1` | 关 refresh 提吞吐；导入后恢复 |
| 搜索型只读副本 | `request` | `1s` | 读多写少，refresh 成本可接受 |

**追问**：「`async` 能省多少？」取决于磁盘 fsync 成本与批量大小；在 NVMe 上收益可能不如预期，在网络存储上更明显。**不要在没有压测的情况下把权威数据切到 `async`。**

---

## 5. bulk：为什么快、怎么批量、429 与部分失败

### 5.1 为什么 bulk 比单条快

**结论**：bulk 快的主要原因是**摊薄固定开销**——一次网络往返、一次 HTTP/JSON 解析、一次按分片分组、一次线程池调度、一次 translog fsync（每个分片每个请求一次），而不是「批量事务」或「批量锁」。

| 开销 | 单条 N 次 | 一次 bulk N 条 | 收益 |
| --- | --- | --- | --- |
| 网络往返 | N 次 RTT | 1 次 RTT | 高延迟链路收益最大 |
| HTTP 请求/连接开销 | N 次请求 | 1 次请求（action 行逐条解析，source 按字节切片） | 减少 RTT 与连接开销 |
| 路由/分片分组 | 每条一次 | 一次分组 | 减少重复计算 |
| 线程池任务 | N 个任务 | 每个分片一个任务 | 减少调度与队列压力 |
| translog fsync | 每条一次（request） | 每个分片每个 bulk 一次 | **最大的收益之一** |
| 显式 refresh | 每条一次（若逐条 `refresh=true`） | 每个分片一次（bulk 结束） | 减少小段与重复 refresh |

**边界**：bulk **不是事务**。每条 item 独立执行、独立成功/失败，没有跨条回滚，也没有隔离级别。一次 bulk 里第 1 条成功、第 2 条失败，第 1 条不会撤销。

### 5.2 NDJSON 格式与常见错误

格式规则：

```text
action_and_meta_data\n
optional_source\n
action_and_meta_data\n
optional_source\n
...
```

- `index` / `create`：第一行 action，第二行 source；
- `update`：第一行 action，第二行是 `doc` / `script` / `upsert`；
- `delete`：只有 action 行，没有 source 行；
- **最后一行必须以换行结尾**；
- `Content-Type` 用 `application/json` 或 `application/x-ndjson`；
- 不要 pretty print，换行就是分隔符；
- `curl` 必须用 `--data-binary`，`-d` 会吃掉换行。

```json
POST /_bulk
{"index":{"_index":"orders","_id":"1"}}
{"order_id":"1","amount":99}
{"create":{"_index":"orders","_id":"2"}}
{"order_id":"2","amount":199}
{"update":{"_index":"orders","_id":"1","retry_on_conflict":3}}
{"doc":{"amount":109}}
{"delete":{"_index":"orders","_id":"2"}}
```

常见报错：

| 报错 | 原因 | 处理 |
| --- | --- | --- |
| `The bulk request must be terminated by a newline` | 最后一行没换行 | 补 `\n` |
| `Malformed action/metadata line` | action 行不是 `create/index/update/delete`，或 JSON 不合法 | 检查首行 |
| `Update requests do not support versioning` | update 行用了 `version` | 改用 `if_seq_no` + `if_primary_term` |
| `explicit index in bulk is not allowed` | 请求路径已指定索引，item 里又写 `_index` | 去掉 item 的 `_index` |
| 413 `too_large` | 请求体超过 100MB | 拆批 |

### 5.3 批量大小：官方方法论 vs 民间经验

官方文档没有给「固定 5~15MB / 几千条」的硬指标，它给的是**方法**：「从 100 条开始，每轮翻倍（200、400……），直到吞吐进入平台期；即使更大请求看起来更快，也别超过几十 MB，因为并发大 bulk 会造成内存压力。」HTTP 请求体上限默认 100MB，超过直接 413。

「5~15MB、几千条」是社区经验，**不是官方默认值**。最优值取决于单文档大小（10MB/1KB ≈ 1 万条，10KB 文档只有 1000 条）、目标索引分片数、副本与 `durability`、磁盘类型。**按字节而不是按条数控制，通常更稳。**

### 5.4 并发度、429 与背压

**结论**：bulk 的并发不是越高越好。协调节点和分片都有有界队列，队列满时请求被拒绝，对外表现为 **HTTP 429 + `es_rejected_execution_exception`**；正确做法是**降低并发 + 指数退避重试**，而不是继续加线程。

关键默认值（9.x）：

- 9.1 起 bulk 协调走独立线程池 `write_coordination`：`size = 处理器数`，`queue_size = 10000`；
- `write` 池（写操作与 ingest）：`size = 处理器数`，`queue_size = max(10000, 处理器数 × 750)`；
- 9.0 及更早，bulk 协调与写操作共用 `write` 池，队列也是 10000；9.2 起 `write` 队列按处理器数放大。

**背压链**：并发 bulk 过多 → 队列满 → 任务被拒绝（`EsRejectedExecutionException`）→ 客户端收到 429 → 继续重试/加并发会让队列更满。

正确处理：**降低并发**（先砍半，观察 429 是否消失）、**指数退避 + 随机抖动**、客户端侧也设有界队列、监控 `thread_pool.write_coordination.rejected` 与 `thread_pool.write.rejected`、用显式 `_id` 保证重试幂等。**429 不是「ES 坏了」，而是背压信号**；盲目重试会把过载变成雪崩。

### 5.5 部分失败：HTTP 200 也可能有错

`_bulk` 的顶层 HTTP 状态码通常只表示「请求被处理了」，**每条 item 有自己的 `status` 和 `error`**。响应示例：

```json
{ "took": 30, "errors": true, "items": [
  { "index": { "_index": "orders", "_id": "1", "status": 201, "result": "created" } },
  { "index": { "_index": "orders", "_id": "2", "status": 400,
      "error": { "type": "mapper_parsing_exception", "reason": "failed to parse field [amount]" } } },
  { "update": { "_index": "orders", "_id": "3", "status": 409,
      "error": { "type": "version_conflict_engine_exception", "reason": "[3]: version conflict" } } }
] }
```

处理策略：

| 错误类型 | 是否重试 | 说明 |
| --- | --- | --- |
| `mapper_parsing_exception` / `illegal_argument_exception` | 否 | 数据问题，重试还是错 |
| `version_conflict_engine_exception` | 是（重新取版本） | 乐观锁冲突，需要重新读改写 |
| `document_missing_exception` | 视业务 | update 的文档不存在；可用 upsert |
| `es_rejected_execution_exception` / `circuit_breaking_exception` | 是（退避/降载） | 请求级 429 或内存压力，不是单条问题 |

只看 `errors` 不够，要解析 `items[].error`；Dev Tools 可用 `POST /_bulk?filter_path=errors,items.*.error` 只看错误。

**实践**：把 bulk 响应按 `_id` 回填到业务侧的重试队列；对 4xx 数据错误直接进死信，对 429/5xx 做退避重试。不要「整批重发」——那会把已经成功的条目再写一遍（虽然 `index` 幂等，但会浪费带宽与版本）。

### 5.6 自动 ID、路由热点与实践清单

| 维度 | 自动 ID（`POST /index/_doc`） | 显式 ID（`PUT /index/_doc/<id>`） |
| --- | --- | --- |
| 是否检查文档存在 | 否（append-only 优化） | 是（版本查找，索引越大越慢） |
| 重试幂等 | 否（会重复） | 是（覆盖） |
| 适用 | 日志、事件、可重复导入 | 业务实体、需要幂等 |

**路由热点**：`_routing` 相同 → 同一分片。用 `user_id` 做路由，超级用户会把一个分片打满；用 `_id`（默认）最均匀，但按用户查要扫所有分片——这是「查询局部性」与「写入均匀性」的取舍。

实践清单：用 `_bulk` 而不是循环单条；按字节控制批量（5~15MB 起试，按官方方法压测）；默认 `refresh=false`，导入结束再恢复；显式 ID 做幂等；解析 `items[].error` 分类重试；控制客户端并发并监控 `rejected`；大 bulk 注意协调节点内存与 100MB 上限。

---

## 6. 并发控制：`_version`、`if_seq_no` 与乐观锁的边界

### 6.1 为什么 ES 没有悲观锁和事务

**结论**：ES 的存储模型是「不可变 segment + 每文档版本」，没有行锁、没有多文档事务、没有隔离级别。它提供的是**单文档原子性**与**乐观并发控制**，跨文档一致性要业务自己兜。

原因：

- Lucene 的段是不可变的，更新 = 旧文档标记删除 + 新文档写入新段；没有「原地锁一行」的概念；
- 数据分布在多个分片/节点，持锁跨网络等待的代价与故障模型都不可接受；
- ES 的定位是搜索/分析引擎，不是 OLTP 数据库；把事务做进来会牺牲它的水平扩展与吞吐。

**边界**：`_bulk` 不是事务；`_update_by_query` 不是事务；`refresh` 不是提交；`_seq_no` 只保证分片内顺序。任何「多条文档要么全成功」的需求，都不应该指望 ES 原生解决。

### 6.2 `_version` 的三种类型

| `version_type` | 语义 | 适用 |
| --- | --- | --- |
| `internal`（默认） | ES 维护的递增版本；每次写 +1 | 普通覆盖写；**7.0 起不能用于乐观并发控制** |
| `external` | 用户提供版本号，必须**大于**当前版本才写入 | 从外部系统同步，按上游版本去重 |
| `external_gte` | 用户提供版本号，**大于等于**当前版本即可写入 | 允许同版本覆盖的场景 |
| `force` | 强制写入，不做版本检查 | 管理/修复，慎用 |

7.0 的破坏性变更原文：

> "Until 7.0.0 the API allowed using that field for optimistic concurrency control... Sadly, that approach is flawed because the value of the version doesn't always uniquely represent a change to the document. If a primary fails while handling a write operation, it may expose a version that will then be reused by the new primary. Due to that issue, internal versioning can no longer be used and is replaced by a new method based on sequence numbers. Note that the external versioning type is still fully supported."

所以今天做乐观锁，**不要用 `?version=N` 配 `version_type=internal`**，要用 `if_seq_no` + `if_primary_term`。

### 6.3 `if_seq_no` + `if_primary_term`

**结论**：`_seq_no` 是分片内单调递增的操作序号；`_primary_term` 是主分片任期，每次主分片切换 +1。两者一起用，才能唯一标识「某个分片在某段任期内的某个版本」。

为什么不能只用 `_seq_no`：

- 主分片故障切换后，新主分片可能从更旧的 translog 开始，`_seq_no` 会**回退/重复**；
- 旧主分片如果「脑裂」后仍接受写入，它的 `_seq_no` 可能和新主分片撞车；
- `_primary_term` 相当于 fencing token：任期不匹配的写入会被拒绝。

```json
GET /orders/_doc/1001
# 返回 _seq_no: 5, _primary_term: 2

PUT /orders/_doc/1001?if_seq_no=5&if_primary_term=2
{ "order_id": "1001", "status": "paid" }
# 成功：_seq_no 变成 6

PUT /orders/_doc/1001?if_seq_no=5&if_primary_term=2
{ "order_id": "1001", "status": "cancelled" }
# 409 version_conflict_engine_exception：版本已经不是 5
```

**边界**：

- 冲突返回 409，不会自动重试（`index`/`delete` 没有 `retry_on_conflict`）；
- 需要重新 GET 最新版本再决定，业务要能处理「读-改-写」的循环；
- 它保证的是「这条文档没被别人改过」，不保证「关联的其他文档没变」——跨文档仍要业务锁/事务。

**实践**：状态机流转（订单从 created → paid → shipped）用 `if_seq_no` 最合适；纯覆盖写（整条文档以最新为准）可以不用，直接 `index`。

### 6.4 `retry_on_conflict`：只属于 `_update`

**结论**：`retry_on_conflict` 默认 `0`，只对 `_update` 生效；冲突时它会在分片内部重新 get、重新执行脚本、重新 index，最多重试 N 次。它不是分布式锁，也不是万能重试。

```json
POST /orders/_update/1001?retry_on_conflict=3
{ "script": { "source": "ctx._source.retry_count += 1" } }
```

**边界**：

- `index` / `delete` 没有这个参数；它们冲突就返回 409；
- 重试的是「整个 update 流程」，如果脚本本身有副作用（比如写外部系统），重试会重复执行；
- 高冲突场景下，重试次数越多，延迟越高、越容易失败；更好的办法是**用脚本做原子更新**，减少「读-改-写」窗口。

### 6.5 乐观锁的适用范围

| 场景 | 推荐做法 | 不推荐 |
| --- | --- | --- |
| 计数器 +1 | `_update` + Painless `ctx._source.count += 1` | 客户端 GET 后 PUT |
| 状态机流转 | `if_seq_no` + `if_primary_term` | 无版本检查的覆盖写 |
| 外部系统同步 | `version_type=external`（上游版本号） | 用 `_version` internal |
| 多文档一致性 | 业务事务/补偿/对账 | 指望 bulk 原子性 |
| 分布式锁 | Redis/ZooKeeper/etcd | 用 ES 文档存在性做锁 |

**追问**：「ES 能不能做分布式锁？」技术上可以用 `create` + TTL 模拟，但延迟高、没有 watch、故障语义弱，不如专用协调系统。**不要因为「已经有 ES」就把锁放进去。**

### 6.6 与 MySQL 的并发控制对比

MySQL 用行锁/间隙锁做悲观并发，支持多语句事务与 RC/RR 隔离；ES 没有行锁、没有多文档事务，只提供单文档原子性与 `if_seq_no`/`_version` 乐观并发。所以交易、账务类写 MySQL，搜索、日志、分析类写 ES；不要把「ES 有版本号」误当成「ES 有事务」。

---

## 7. update 的真相：全量替换、读改写与 `_update_by_query`

### 7.1 `index` vs `_update`

| 维度 | `index`（PUT/POST） | `_update` |
| --- | --- | --- |
| 语义 | 全量替换（或创建） | 读出旧文档 → 合并/脚本 → 重新索引 |
| 是否需要读旧文档 | 否 | 是（需要 `_source`） |
| 是否支持部分字段 | 否（没给的字段会丢） | 是（`doc` 合并） |
| 是否支持脚本 | 否（ingest pipeline 另说） | 是（Painless） |
| 性能 | 更快 | 多一次读 + 合并，更慢 |
| 并发冲突 | 覆盖写，可用 `if_seq_no` | 可用 `retry_on_conflict` |
| 底层 | Lucene add | Lucene **delete + add** |

**结论**：`_update` 不是「原地修改」，而是「读出来、改一改、重新写一条」；在 Lucene 层面，它仍然是**旧文档标记删除 + 新文档写入**，和全量 `index` 的最终物理结果一样，只是省了客户端一次 GET 和部分网络往返。

### 7.2 `_update` 的内部流程

官方文档对 `_update` 的描述只有三步：

> "Gets the document (collocated with the shard) from the index. Runs the specified script. Indexes the result."

服务端实现（`TransportShardBulkAction#executeBulkItemRequest`，9.2 源码）先用 `updateHelper.prepare(...)` 把 update **翻译成 `IndexRequest` 或 `DeleteRequest`**，再走 `primary.applyIndexOperationOnPrimary(...)`。Lucene 的 `IndexWriter#updateDocument` javadoc 把语义说死了：「Updates a document by first deleting the document(s) containing term and then adding the new document. The delete and then add are atomic as seen by a reader on the same index.」

**边界**：

- `_source` 必须开启，否则 `_update` 无法读旧文档；
- 旧文档不会立刻从磁盘消失，只是进了删除位图（见第 8 章）；
- `_update` 的「原子」只对**单条文档**成立，不对多条文档成立；
- 脚本能访问 `ctx._source`、`ctx.op`，可以 `noop` 或 `delete`，但脚本执行在分片线程上，复杂脚本会拖慢写入。

### 7.3 脚本更新的代价

```json
POST /orders/_update/1001
{ "script": { "source": "ctx._source.amount += params.delta", "params": { "delta": 10 } } }
```

代价来自四层：读旧文档（反序列化 `_source`，文档越大越慢）、脚本编译/执行（Painless 有缓存，但复杂脚本仍耗 CPU）、整个文档重新分析写段（不是只改一个字段）、冲突时 `retry_on_conflict` 重跑全流程。`detect_noop` 默认 `true`，无变化时返回 `noop`，省一次写。**能用短脚本原子更新就不要客户端「GET → 改 → PUT」，但别在脚本里做重计算或跨文档查询。**

### 7.4 `_update_by_query`：批量读改写

**结论**：`_update_by_query` 对满足查询的文档逐条执行「读 → 改 → 写」，**开始时取快照，用 internal versioning 做冲突检测**；默认 `conflicts=abort`，遇到版本冲突就停；可以设 `conflicts=proceed` 跳过冲突继续。

| 参数 | 默认 | 说明 |
| --- | --- | --- |
| `conflicts` | `abort` | `proceed` 时冲突计数但不中断 |
| `max_docs` | 无 | 限制处理条数 |
| `slices` | 1 | 并行切片，加快大任务 |
| `refresh` | `false` | 完成后是否 refresh |
| `wait_for_completion` | `true` | 同步等待；大任务设 `false` 拿 task id |

```json
POST /orders/_update_by_query?conflicts=proceed&slices=auto
{
  "query": { "term": { "status": "pending" } },
  "script": { "source": "ctx._source.status = 'processing'" }
}
```

**边界**：

- 不是原子操作：中途失败，已处理的文档不会回滚；
- 快照只保证「查询时看到的文档集合」，不保证「处理时文档没变」；变了就冲突；
- 大任务会持续占用分片资源，建议低峰执行、限制 `max_docs`、用 `slices` 并行但别打满；
- 它仍然是「逐条 delete + add」，会产生大量删除位图与 merge 压力。

一句话选型：整条替换用 `index`，部分字段用 `_update`，原子计数用脚本，条件更新用 `if_seq_no`，批量改状态用 `_update_by_query`，跨索引迁移用 `_reindex`。

---

## 8. 删除：tombstone、`.liv` 与 merge 才回收磁盘

### 8.1 删除只是「打个标记」

**结论**：删除一条文档不会立刻从 segment 文件里抹掉它，而是在该段的**删除位图**（Lucene 的 live docs，新版本文件后缀 `.liv`，老版本 `.del`）里把对应 bit 置 0；搜索时跳过这些文档。**磁盘空间要等 merge 才真正释放。**

Elastic 官方博客把机制说得很清楚：

> "When a document is deleted or updated (= delete + add), Apache Lucene simply marks a bit in a per-segment bitset to record that the document is deleted. All subsequent searches simply skip any deleted documents. It is not until segments are merged that the bytes consumed by deleted documents are reclaimed."

后果：删了大量文档磁盘不降（只改 `.liv`）；搜索变慢（仍要解码被删 postings 再跳过）；「幽灵词项」仍占统计/空间；`_forcemerge` 后磁盘骤降（merge 把删除的文档物理丢弃）。

### 8.2 merge 才回收：代价与边界

- merge 是后台按策略（TieredMergePolicy）挑选段合并，合并时只保留 live docs；
- merge 会重写整个段，**写放大大**：合并 10GB 段可能产生 10GB 新文件 + 临时空间；
- `_forcemerge` 是手动触发，**只对只读索引做**；在活跃写入索引上跑会与正常 merge 抢 IO，甚至造成段爆炸；
- 删除比例高的段更容易被 merge 选中，但「什么时候合并完」不可控；
- 段合并期间搜索仍可用，但磁盘 IO 与 CPU 会上升。

```json
GET /orders/_segments?human
POST /orders/_forcemerge?max_num_segments=1
```

**边界**：`_forcemerge` 不是「删除优化」的日常手段。对每天滚动的日志索引，正确的做法是「删除整个旧索引」而不是「delete_by_query + forcemerge」。

### 8.3 `delete_by_query` 的版本冲突

`_delete_by_query` 和 `_update_by_query` 一样：开始时取快照，逐条删除，用 internal versioning 检测冲突。

官方文档：

> "If a document changes between the time that the snapshot is taken and the delete operation is processed, it results in a version conflict and the delete operation fails."

| 参数 | 默认 | 说明 |
| --- | --- | --- |
| `conflicts` | `abort` | 冲突即停 |
| `conflicts=proceed` | — | 跳过冲突，继续删，响应里计数 |
| `max_docs` | 无 | 限制删除条数 |
| `slices` | 1 | 并行 |
| `refresh` | `false` | 完成后 refresh |

```json
POST /logs-2026.10/_delete_by_query?conflicts=proceed&slices=auto
{
  "query": { "range": { "@timestamp": { "lt": "2026-10-01" } } }
}
```

**边界**：

- `conflicts=proceed` 可能「删了超过 `max_docs` 的候选」才凑够数（官方明确说明），别把它当精确计数；
- 批处理失败会重试最多 10 次（指数退避），仍失败则中止，已成功的删除不回滚；
- 版本号为 0 的文档不能被 delete_by_query 删除（internal versioning 不接受 0）；
- 删除后磁盘不降，原因见 8.1。

### 8.4 大批删除的正确姿势

| 场景 | 推荐 | 理由 |
| --- | --- | --- |
| 删少量文档（< 5%） | `_delete_by_query` + `conflicts=proceed` | 简单；merge 会慢慢回收 |
| 删大量文档（> 30%） | 建新索引 + `_reindex` 保留数据 + alias 切换 | 避免「删完再 merge」的双倍 IO |
| 按时间滚动日志 | 直接删整个旧索引 | 最快、最干净 |
| 合规删除（按用户） | `_delete_by_query` + 校验 + 快照策略 | 需要可审计；注意副本与备份 |

**实践**：删除前先 `_count` 估算比例；删除后看 `_segments` 的 deleted docs 比例与磁盘；不要在生产高峰跑 `_forcemerge`。

---

## 9. 写入性能与容量：mapping、副本、refresh、buffer 与段合并

### 9.1 写入成本模型

| 资源 | 消耗点 | 优化方向 |
| --- | --- | --- |
| CPU | 分词/分析、Lucene 索引、脚本、merge | 精简 mapping、避免复杂 analyzer、控制脚本 |
| 内存 | index buffer、segment 元数据、field data、refresh listener | 控制分片数/段数、避免 fielddata |
| 磁盘 | segment 写、translog、merge 写放大、副本 | 副本数、merge 策略、磁盘类型 |
| 网络 | 协调→主分片、主分片→副本 | 批量、减少副本、就近路由 |
| 线程 | write/write_coordination 池队列 | 控制并发、退避 |

写入吞吐的瓶颈通常不在「ES 不会写」，而在**段合并的写放大**与**副本 fsync**。调优前先用 `_nodes/stats`、`_index/stats`、`hot_threads` 定位是 CPU、IO 还是队列。

### 9.2 mapping 精简：不用的索引结构就别建

| 设置 | 默认 | 关闭后的收益 | 代价 |
| --- | --- | --- | --- |
| `index: false` | `true` | 不建倒排索引，省磁盘/CPU | 不能按该字段搜索 |
| `doc_values: false` | `true` | 不建列存，省磁盘 | 不能排序/聚合/脚本访问 |
| `norms: false` | `true` | 不存长度归一化，省内存/磁盘 | 该字段的评分失真（`_score` 不准确） |
| `enabled: false`（object） | `true` | 整个对象不解析/不索引 | 只能从 `_source` 读 |
| `store: false` | `false` | 不额外存 stored field | 不能 `fields` 单独取（但 `_source` 还在） |
| `index_options: docs` | `positions` | 不存 positions，省空间 | 不能短语查询 |

示例：

```json
PUT /logs
{
  "mappings": {
    "properties": {
      "message":   { "type": "text" },
      "trace_id":  { "type": "keyword", "index": false, "doc_values": false },
      "raw":       { "type": "object", "enabled": false },
      "title":     { "type": "text", "norms": false }
    }
  }
}
```

**边界**：这些设置是**索引创建时**定的（部分可改，但代价大）；字段一旦不需要搜索/排序/聚合，就应该关掉对应结构。不要为了「以后可能用」给所有字段全开。

9.2 起的向量默认也属于这一类：`index.mapping.exclude_source_vectors: true` 让 `dense_vector` 不再进磁盘 `_source`，需要原文时从内部表示 rehydrate；如果业务要求「原样取回用户传入的 double 精度向量」，必须在建索引时设为 `false`。

### 9.3 关键旋钮与取舍

| 旋钮 | 默认 | 调大/调小的效果 | 风险 |
| --- | --- | --- | --- |
| `refresh_interval` | `1s` | 调大 → 写入吞吐↑、可见延迟↑；`-1` 关闭 | 搜索延迟；`wait_for` 挂起 |
| `number_of_replicas` | `1` | 调小 → 写放大↓、可用性↓ | 节点故障丢数据 |
| `translog.durability` | `request` | 改 `async` → 吞吐↑ | 掉电丢已 ack 写 |
| `translog.flush_threshold_size` | `10GB` | 调小 → 恢复快、flush 频繁 | 写入抖动 |
| `indices.memory.index_buffer_size` | `10%` | 调大 → 缓冲更多、段更大 | 挤占其他堆内存 |
| bulk 大小/并发 | 无默认 | 压测找平台期 | 429、内存压力 |
| 分片数 | 1（7.x 起默认） | 多分片 → 并行↑、开销↑ | 小索引过度分片 |

### 9.4 index buffer：10% 是共享池，不是每分片

`indices.memory.index_buffer_size` 默认是 JVM 堆的 10%，**所有分片共享**。官方 Tune for indexing speed 的说法：

- 10GB 堆 → 约 1GB index buffer，「enough to host two shards that are heavily indexing」；
- 单个重度写入分片最多吃到约 512MB，再大收益不明显；
- 文件系统 cache 建议至少占系统内存的一半——Lucene 的段文件靠 page cache 读，不给 cache 留内存会拖慢搜索与 merge。

**边界**：调大 index buffer 会挤占堆，可能触发 GC 或 circuit breaker；分片数很多时，每个分片分到的 buffer 更少，段更小、merge 更频繁。**分片数、堆大小、写入并发是一组联动参数，不能单看一个。**

### 9.5 段合并压力

写入越快，生成的段越多，后台 merge 越忙。merge 的代价：

- 读旧段 + 写新段，磁盘带宽双倍占用；
- 合并期间搜索仍可用，但 page cache 会被新段冲刷；
- 大段合并可能持续数分钟，表现为写入延迟毛刺；
- `_forcemerge` 只适合只读索引；对活跃索引跑 `max_num_segments=1` 是反模式。

**实践**：用 `_segments` 看段数与 deleted docs 比例；写入毛刺时先看 merge 指标与磁盘 util，不要盲目加线程。

### 9.6 容量估算

粗算：`磁盘 ≈ 原始数据量 × (1 + 索引膨胀系数) × (1 + 副本数) × 1.1`。膨胀系数取决于 mapping（全字段 text + doc_values + norms 可能 1.5~3 倍，只留 keyword + 少量 text 接近 1 倍）；写入吞吐按「每秒文档数 × 单文档字节 × (1+副本)」估。**这只是规划起点，真实容量要用生产样本 + 真实 mapping + 真实查询压测。**

### 9.7 写入调优的顺序

先修 mapping（不该索引的字段关掉，比调任何参数都有效）→ 再压测 bulk 大小/并发到平台期 → 再按业务可见性要求设 refresh（`1s/30s/-1`）→ 再评估副本与 durability（可靠性取舍，不是纯性能）→ 最后看磁盘 IOPS、文件系统 cache 与网络。

---

## 10. 语义边界：NRT 的「近」、无跨文档原子性与写后读

### 10.1 NRT 的「近」是 1 秒级，而且可配置

官方定义：

> "When a document is stored in Elasticsearch, it is indexed and fully searchable in near real-time—within 1 second."

但「1 秒」有三个前提：

- `refresh_interval` 是默认 `1s`（显式设成 `30s` 就是 30 秒）；
- 索引最近 30 秒有过搜索（否则 search idle 会跳过后台 refresh）；
- 搜索打到已经 refresh 的分片（副本的 refresh 是独立的，可能比主分片晚）。

所以更准确的说法是：**默认配置下，写入后通常 1 秒内可搜；极端情况下可能更久，甚至要等下一次搜索触发 refresh。** 「近实时」不是「实时」，更不是「强一致读」。

### 10.2 跨文档没有原子性

| 操作 | 原子性 |
| --- | --- |
| 单条 index/update/delete | 单文档原子（读者要么看到旧版，要么看到新版） |
| `_bulk` | 每条独立，无跨条回滚 |
| `_update_by_query` | 逐条，无整体回滚 |
| `_delete_by_query` | 逐条，无整体回滚 |
| 跨索引写 | 无 |

**边界**：如果业务需要「订单主表 + 订单明细 + 库存」一起成功，ES 不是合适的事务边界。正确做法是 MySQL/事务型数据库做权威写入，ES 通过 binlog/CDC 做异步索引（见 [数据同步与一致性](data-sync-and-consistency.md)）。

### 10.3 下单后立刻搜订单列表搜不到

这是最经典的「NRT 事故」：

```text
1. 用户下单，写 MySQL（成功）
2. 同步写 ES（ack 成功）
3. 跳转订单列表页，ES 查询「我的订单」
4. 查不到刚下的单 → 用户以为下单失败 → 重复下单
```

原因不是「写失败了」，而是：

- 写请求 ack 只代表 translog 持久化（默认 `request`），**不代表 refresh**；
- 列表查询走 `_search`，只能看到已 refresh 的 segment；
- 如果查询打到副本，副本的 refresh 还可能更晚；
- 而 `GET /orders/_doc/<id>` 是 realtime 的，能读到——所以「按 id 查得到、按条件查不到」是典型症状。

四种解法：

| 方案 | 做法 | 代价 |
| --- | --- | --- |
| 写后按 id 读 | 下单成功后直接 `GET /_doc/<id>` 渲染详情 | 只适合单条详情，不适合列表 |
| `refresh=wait_for` | 写请求带 `refresh=wait_for` | 最多等 1s；高并发占 listener；`-1` 时会挂死 |
| `refresh=true` | 强制 refresh 后返回 | 小段、影响其他搜索；只用于关键写 |
| 业务兜底 | 前端乐观插入刚下的单；或列表查询重试 1~2 次 | 不改变 ES 语义，体验最好 |

**推荐**：列表页不要依赖「写后立刻搜到」。要么用业务侧的「刚写入的本地缓存/乐观更新」，要么接受 1 秒延迟并在 UI 上处理。**不要为了一个列表页把全链路写成 `refresh=true`。**

### 10.4 与 MySQL 主从延迟的类比（以及关键差异）

| 维度 | MySQL 主从 | Elasticsearch |
| --- | --- | --- |
| 复制方式 | 默认异步 binlog；半同步可等 ACK | 写请求同步复制到 in-sync 副本 |
| 「延迟」指什么 | 从库回放落后 | refresh 未发生 / 副本 refresh 更晚 |
| 写后读主库 | 可以强制读主 | 没有「读主」概念；GET 是 realtime，search 不是 |
| 一致性兜底 | 半同步、GTID 等待、强制主库 | `refresh=wait_for`、按 id GET、业务兜底 |
| 事务 | 支持 | 不支持跨文档 |

关键差异：**MySQL 的复制延迟发生在「提交之后」，ES 的可见性延迟发生在「提交已完成后、refresh 之前」。** ES 的写 ack 已经包含了副本复制，所以「主从复制延迟」不是它写后读问题的主因；主因是 refresh。

### 10.5 ES 该不该做权威存储

**结论**：大多数业务不应该。ES 适合做**搜索引擎/分析引擎/二级索引**，权威数据放事务型数据库。理由：没有多文档事务与隔离级别；近实时可见性不是强一致读；更新是 delete + add，写放大高；删除不立即回收磁盘；分片/副本的故障恢复语义与数据库不同（没有 Raft 多数派提交）。

**例外**：日志、指标、全文检索、只追加的事件流——这些场景「近实时 + 最终一致」可接受，ES 可以做主存储（仍要快照与副本）。

---

## 11. 高频追问集

**Q1：一条文档写入 ES 经过哪些步骤？**
协调节点解析 → 按 `_routing`/`_id` 哈希路由到主分片 → `wait_for_active_shards` 检查（默认 1）→ 主分片 Lucene 收文档、写 translog、更新 version map、分配 `_seq_no` → 同步复制到 in-sync 副本 → 全部完成后协调节点返回。默认 `request` 下返回成功 = 已持久化，但不等于已可搜。

**Q2：`wait_for_active_shards` 能保证副本写成功吗？**
不能。它在写入前检查 active 份数，检查通过后复制仍可能失败；真实结果看 `_shards.successful/failed`。它降低「写到孤立主分片」的概率，不是复制保证。

**Q3：refresh 和 flush 的区别？**
refresh 把内存 buffer 写成新 segment 并打开 reader，让文档**可搜**；flush 调 Lucene `IndexWriter#commit` 生成新 commit point，并滚动/清理 translog，让数据**落盘**。refresh 不等于持久化，flush 不影响「是否可搜」。

**Q4：refresh 之后掉电会丢吗？`durability` 怎么选？**
可能丢「段文件在 page cache、尚未 fsync」的部分，但 translog 可重放。权威数据用 `request`（默认），每次请求 fsync，已 ack 不丢；可重放数据可用 `async`，换吞吐，但掉电最多丢 `sync_interval`（默认 5s）内已 ack 的写。

**Q5：`refresh=wait_for` 为什么可能等 1 秒？**
它不触发 refresh，只登记 listener，等下一次周期 refresh 把 translog 位置带过可见水位。默认间隔 1s，所以最多等约 1s；`refresh_interval=-1` 时会无限等。

**Q6：批量导入为什么设 `refresh_interval=-1`？风险是什么？**
避免边写边生成大量小段，提升吞吐、减少 merge 压力。风险：导入期间不可搜；`wait_for` 会挂起；忘记恢复导致长期延迟可见；副本设 0 时节点故障会丢数据。

**Q7：bulk 为什么快？它是事务吗？**
快在摊薄网络、解析、路由、线程池调度和 translog fsync（每分片每请求一次）。它不是事务：每条独立成功/失败，没有跨条回滚，HTTP 200 也可能有 item 级错误。

**Q8：bulk 返回 429 或部分失败怎么办？**
429 是背压：队列满，降低并发、指数退避加抖动、客户端有界队列，不要无限重试。部分失败解析 `items[].error`：4xx 数据错误进死信，409 重新读版本，429/5xx 退避；用显式 `_id` + `index` 保证幂等，不要整批重发。

**Q9：为什么 ES 没有悲观锁/事务？**
Lucene 段不可变、更新是 delete+add；数据跨分片/节点，持锁跨网络的代价与故障模型不可接受。ES 只提供单文档原子性与乐观并发，跨文档一致性交给业务。

**Q10：`if_seq_no` 为什么还要 `if_primary_term`？**
`_seq_no` 只在分片内单调，主分片切换后可能回退/重复；`_primary_term` 是任期 fencing token，两者一起才能唯一标识版本，防止旧主分片/脑裂写入。

**Q11：`_update` 是原地更新吗？删除后磁盘为什么没降？**
`_update` 是「读旧文档 → 合并/脚本 → 重新索引」，Lucene 层面仍是 delete + add；删除只改 `.liv` 位图，旧文档进删除位图，要等 merge 把 live docs 重写成新段，磁盘才释放。

**Q12：下单后立刻搜订单列表搜不到，怎么办？**
写 ack ≠ refresh。按 id GET 可以读到；列表 `_search` 要等 refresh。解法：业务乐观更新/本地缓存、`refresh=wait_for`、关键写 `refresh=true`，或列表重试。不要把全链路写成强制 refresh。

---

## 12. 参考资料与源码锚点

官方文档（默认值以此为准，2026-11 核实）：

- Index settings（`index.refresh_interval` 1s、`-1` 关闭）：<https://www.elastic.co/docs/reference/elasticsearch/index-settings/index-modules>
- Translog settings（`durability=request`、`sync_interval=5s`、`flush_threshold_size=10GB`）：<https://www.elastic.co/docs/reference/elasticsearch/index-settings/translog>
- Refresh parameter（`true`/`false`/`wait_for`、`max_refresh_listeners=1000`、`forced_refresh`）：<https://www.elastic.co/docs/reference/elasticsearch/rest-apis/refresh-parameter>
- Near real-time search（1 秒、search idle 30s）：<https://www.elastic.co/docs/manage-data/data-store/near-real-time-search>
- Bulk API（NDJSON、`refresh`、100MB 上限、只有 action metadata 在接收节点解析）：<https://www.elastic.co/docs/api/doc/elasticsearch/operation/operation-bulk>
- Index API（`wait_for_active_shards` 默认 1、边界说明）：<https://www.elastic.co/docs/api/doc/elasticsearch/operation/operation-create>
- Update API（get→script→index、`retry_on_conflict=0`、`detect_noop`）：<https://www.elastic.co/docs/api/doc/elasticsearch/operation/operation-update>
- Delete by query（`conflicts=abort`、快照、internal versioning、重试 10 次）：<https://www.elastic.co/docs/api/doc/elasticsearch/operation/operation-delete-by-query>
- Thread pool settings（`write_coordination` 队列 10000、`write` 队列 `max(10000, procs×750)`）：<https://www.elastic.co/docs/reference/elasticsearch/configuration-reference/thread-pool-settings>
- Tune for indexing speed（100 条起倍增、几十 MB 上限、index buffer 10%/512MB、副本 0）：<https://www.elastic.co/docs/deploy-manage/production-guidance/optimize-performance/indexing-speed>
- Dense vector 9.2 `_source` 默认排除：<https://www.elastic.co/docs/reference/elasticsearch/mapping-reference/dense-vector>
- 7.0 breaking changes（internal versioning 不再用于 OCC）：<https://www.elastic.co/guide/en/elasticsearch/reference/7.0/breaking-changes-7.0.html>
- 5.0.0-alpha5 发布说明（`write_consistency` 重命名为 `wait_for_active_shards`）：<https://www.elastic.co/blog/elasticsearch-5-0-0-alpha5-released>
- Lucene's Handling of Deleted Documents（删除位图、merge 回收）：<https://www.elastic.co/blog/lucenes-handling-of-deleted-documents>

源码锚点（elastic/elasticsearch `9.2` 分支；9.5 同属 9.x 线，若签名有微调以 9.5 为准）：

| 锚点 | 路径 | 本文用途 |
| --- | --- | --- |
| `BulkRequestParser#parseActionLine` / `#parseAndConsumeDocumentLine` | `server/src/main/java/org/elasticsearch/action/bulk/BulkRequestParser.java` | NDJSON 两行解析、action 白名单、update 不支持 version |
| `BulkOperation#groupRequestsByShards` | `.../action/bulk/BulkOperation.java` | `docWriteRequest.route(indexRouting)`、按 `ShardId` 分组、复制 `waitForActiveShards` |
| `IndexRouting.IdAndRoutingOnly#shardId` | `.../cluster/routing/IndexRouting.java` | `murmur3(routing ?: id) mod N / routingFactor` |
| `TransportBulkAction#doInternalExecute` / `#executeBulk` | `.../action/bulk/TransportBulkAction.java` | 9.x 只做建索引/rollover，分片路由已移到 `BulkOperation` |
| `TransportShardBulkAction#performOnPrimary` / `#executeBulkItemRequest` / `#performOnReplica` | `.../action/bulk/TransportShardBulkAction.java` | 主分片逐条执行、update 翻译、失败 item、副本重放 |
| `IndexShard#applyIndexOperationOnPrimary` / `#applyIndexOperationOnReplica` | `.../index/shard/IndexShard.java` | 主/副本写入口，最终调 `engine.index(...)` |
| `InternalEngine#index` | `.../index/engine/InternalEngine.java` | Lucene 收文档 → `translog.add` → `LiveVersionMap` |
| `Translog#add` | `.../index/translog/Translog.java` | WAL 追加（`Translog.Index` / `NoOp`） |
| `IndexWriter#updateDocument` / `#commit` | `lucene/core/src/java/org/apache/lucene/index/IndexWriter.java` | delete+add 的原子语义、commit 提交点 |
| `RefreshListeners#addOrNotify` / `#afterRefresh` | `.../index/shard/RefreshListeners.java` | `wait_for` 注册、可见水位、超限强制 refresh |
| `LiveVersionMap#maybePutIndexUnderLock` | `.../index/engine/LiveVersionMap.java` | 实时 GET 的版本映射 |
| `IndexSettings#getRefreshInterval` / `DEFAULT_REFRESH_INTERVAL` | `.../index/IndexSettings.java` | 1s 默认值、`-1` 语义 |

口径说明：

- 本文默认值按 2026-11 的 9.x 官方文档核实；`flush_threshold_size` 的 512mb 是 8.11 及更早的文档口径，8.15 起为 10GB（8.12–8.14 未逐版核实），文中已标注。
- `consistency` 参数被 `wait_for_active_shards` 取代发生在 5.0（2016），不是 7.0；7.0 的相关变更是 internal versioning 不再用于乐观并发控制。
- 「5~15MB / 几千条」是社区经验，不是官方默认值；官方给的是「100 条起倍增、避免超过几十 MB」的方法论。
- 源码锚点按 9.2 分支核实，未逐行核对 9.5；类/方法名在 9.x 内相对稳定，但以你实际使用的版本为准。

---

## 附：一页速记

1. **写链路**：协调节点解析 → 按 `murmur3(routing ?: id) mod N` 路由 → `wait_for_active_shards`（默认 1）→ 主分片 Lucene 收文档 + translog + version map + `_seq_no` → 同步复制副本 → 全部完成才 ack。
2. **ack ≠ 可搜**。默认 `request` 下 ack 只代表 translog 已持久化；search 要等 refresh。`GET /_doc/id` 是 realtime 的，`_search` 不是。
3. **四件事**：buffer（不可搜）→ refresh（可搜，默认 1s）→ flush（Lucene commit + 新 translog）→ merge（回收删除、减少段）。
4. **refresh 参数**：`false` 默认、`true` 强制（小段、影响别人）、`wait_for` 等下一次（最多 1s，`-1` 时无限等，1000 listener 上限会强制 refresh）。
5. **translog**：`durability=request` 每次 fsync（默认），`async` 每 5s，掉电最多丢 5s 已 ack 的写；`flush_threshold_size` 现行 10GB（旧 512mb），管恢复时间不管持久性。
6. **bulk**：一次网络/解析/分组/每分片一次 fsync；不是事务；HTTP 200 也可能有 `items[].error`；429 是背压，降并发 + 退避 + 幂等。
7. **并发**：没有悲观锁/事务；`if_seq_no` + `if_primary_term` 做乐观锁；`retry_on_conflict` 只对 `_update`，默认 0；internal `_version` 自 7.0 起不能做 OCC。
8. **update**：读旧文档 → 脚本/合并 → 重新索引，Lucene 层面仍是 delete + add；`_update_by_query` 默认 `conflicts=abort`，可 `proceed`。
9. **删除**：只改 `.liv` 删除位图，merge 才回收磁盘；`_forcemerge` 只对只读索引；大批删除优先「新索引 + reindex + alias」。
10. **语义**：NRT 是「默认 1s、可配置、可能更久」；跨文档无原子性；下单后搜不到是 refresh 问题，不是写失败；ES 不适合当权威存储。
11. **一句话**：ES 的写入是一条「先保命、再可见、后落盘、最后回收」的流水线——**把 ack、refresh、flush、merge 四个时间点分清，90% 的「写丢/写慢/搜不到」问题都能定位。**

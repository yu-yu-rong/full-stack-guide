# MySQL 到 ES 的数据同步与一致性：把「检索副本」喂对的工程学

> 一句话概括：ES 不是权威存储，而是 MySQL 的一份**可重建的检索副本**；所以「同步」要解决的不是「如何让两个库强一致」，而是「在允许丢失、重复、乱序、延迟的现实链路里，如何保证副本最终收敛，并且能证明它收敛了」。

预计阅读时间：大约 80 分钟

所属主题：[Elasticsearch 常见面试题总结](summary.md)

版本基线：Elasticsearch **9.5**（截至 2026-11-23 最新补丁 **9.5.7**）；9.0（2025-04）起以 **Lucene 10 / JDK 21** 为基线。本文所有默认值按 9.x 官方文档核实，与 8.x 老资料不一致处会显式标注。贯穿全文的前提：**权威数据在 MySQL（或其它事务型数据库），ES 只做检索副本**；凡是把这个前提倒过来的方案，后面都要用更多补偿去还债。

---

## 0. 怎么读这篇

### 0.1 阅读路线

| 读者 | 建议阅读 | 关注点 |
| --- | --- | --- |
| 初级 / 刚接触搜索同步 | 第 1 章、第 2 章、第 7.2 节、第 12 章 Q1~Q5 | 能说清 ES 为什么不能当主库，常见同步方案各自解决什么问题 |
| 中级 / 日常开发 | 全部，重点 3.3~3.5、4.3~4.7、5.2~5.5、9.2~9.4 | 双写失败怎么补、CDC 位点怎么提交、重复与乱序怎么防、对账怎么做 |
| 高级 / 准备面试 | 3.4、4.4~4.6、5.4~5.5、6.3、8.3~8.6、11.1~11.4 | outbox、快照与增量衔接、墓碑与版本、零停机重建、背压与 429 |
| 选型 / 做架构决策 | 1.3~1.4、2.1~2.2、7.1、11.2 | 什么数据不该进 ES、CDC 与 outbox 的边界、CCR 能不能替代同步 |

### 0.2 目录

1. 定位：ES 是检索副本，不是 source of truth
2. 同步方案全景：六种做法与一张决策表
3. 同步双写：顺序、事务边界与 outbox
4. CDC：位点、快照衔接、顺序与职责边界
5. 幂等与版本：`_id`、external version、`if_seq_no` 与墓碑
6. 路由与顺序：同一文档必须落到同一分片
7. 一致性窗口：写后搜不到与读己之写
8. 零停机重建：别名、双写、`_reindex` 与回滚
9. 对账与补偿：count、checksum、抽样与删除同步
10. 常见故障：字段漂移、部分失败、积压、429 与 reindex 风暴
11. 版本相关：remote reindex、CCR、data stream 与 9.x 背压
12. 高频追问集
13. 参考资料与源码锚点
附：一页速记

---

## 1. 定位：ES 是检索副本，不是 source of truth

### 1.1 结论

**ES 可以做「查得快」的副本，做不了「写得对」的主库。** 它缺的不是某一个功能，而是事务型数据库赖以成立的一整套约束：跨文档原子性、唯一约束、外键、可重复读、全局顺序、写后立刻可读。把订单主库放在 ES，等于把这些保证逐条降级成业务代码里的补偿逻辑。

### 1.2 五条硬边界

| 边界 | ES 的真实行为 | 对订单类业务的后果 |
| --- | --- | --- |
| 无跨文档事务 | `_bulk` 每条独立成功/失败；`_update_by_query` 逐条执行，无整体回滚 | 「订单主表 + 明细 + 库存」无法一起成功；搜索可能看到「有订单头、没有明细」的半成品 |
| 近实时而非实时 | 写 ack 只代表 translog 持久化，`_search` 要等 refresh（默认 1s） | 下单后跳订单列表可能查不到，用户以为失败而重复下单 |
| 更新代价高 | 更新 = 旧文档标记删除 + 新文档写入；删除要等 merge 才回收磁盘 | 高频状态流转（待支付→已支付→已发货）带来持续写放大与段合并压力 |
| 无 join、无强约束 | `nested`/parent-child 只是有限建模；没有唯一索引、外键、CHECK | 订单号唯一性、库存非负、状态机合法性都只能靠上游 DB 保证 |
| 分片内有序、分片间无序 | `_seq_no` 只在单分片单调；跨分片没有全局顺序，也没有跨分片事务 | 同一业务实体的多条记录若散在不同分片，无法用 ES 自身排序出「最终状态」 |

补充一条常被忽略的：**ES 的写入是「先收下、后可见」**。默认 `index.translog.durability: request` 下，写成功只保证主分片 translog 已 fsync、同步集合内的副本已确认，**不保证 refresh**；`GET /index/_doc/<id>` 是 realtime 的，`_search` 不是。这个差异是「写后搜不到」的机制根源，详见 [写入链路与近实时语义](write-path-and-near-real-time.md)。

### 1.3 订单主库的反例

假设真的用 ES 存订单：

```text
用户下单
  ├─ 写 order 文档（成功）
  ├─ 写 order_item 文档（第 3 条失败，bulk 部分失败）
  └─ 扣库存文档（网络超时，状态未知）
搜索结果：订单头存在，明细缺 2 条，库存未扣
```

没有任何一个 ES API 能把这三步包成一个可回滚的事务。你可以引入 Saga/补偿，但那就等于承认「ES 不是事务边界」，只是把事务编排搬到了应用层——既然应用层本来就要做补偿，为什么不把权威数据放在天生支持事务的 MySQL，让 ES 只承担「查」？

### 1.4 职责边界

| 维度 | MySQL（权威） | Elasticsearch（副本） |
| --- | --- | --- |
| 数据角色 | source of truth | 可重建的检索视图 |
| 事务 | 单库 ACID、跨文档事务 | 单文档原子，无跨文档事务 |
| 约束 | 主键/唯一/外键/CHECK | 只有 mapping 的「写入时类型检查」 |
| 读语义 | 事务隔离级别内可重复读 | refresh 后可见，近实时 |
| 更新 | 原地更新（undo/redo） | delete + add，段合并回收 |
| 查询 | 点查、范围、join、聚合 | 全文检索、倒排、聚合、地理 |
| 恢复 | binlog + 备份 PITR | 快照 + 从上游重建 |
| 扩容 | 分库分表（应用感知） | 分片/副本（自动分配） |

一句话：**MySQL 负责「对不对」，ES 负责「找不找得到、排得好不好看」**。

### 1.5 什么数据可以让 ES 做主存储

例外只有一类：**只追加、不原地更新、允许近实时、且能从上游或快照重建的数据**——日志、指标、事件流、审计流水。即便如此，仍要副本 + 快照 + ILM，且要明确「丢多少可接受」。凡是需要「读到自己刚写的那条」「多条记录一起成功」「唯一性约束」的场景，都不要把 ES 当主库。

### 1.6 一致性目标怎么定

派生数据谈的不是「强一致」，而是三个可度量的问题：

1. **收敛窗口**：从 DB 提交到 ES 可搜，P99 是多少秒？
2. **收敛保证**：链路中断、重复、乱序之后，靠什么机制最终对齐？
3. **可证明性**：怎么知道现在对齐了？——对账。

把这三件事写进设计文档，比在评审会上说「我们最终一致」有用得多。

---

## 2. 同步方案全景：六种做法与一张决策表

### 2.1 六种方案总表

| 方案 | 一致性 | 业务侵入 | 端到端延迟 | 漏数据风险 | 运维成本 | 典型适用 |
| --- | --- | --- | --- | --- | --- | --- |
| 同步双写（DB 提交后同请求写 ES） | 弱：两边无原子性 | 高：每个写入口都要改 | 毫秒级（多一次 ES RTT） | 中：ES 失败/超时即漏 | 低 | 写少、实时性要求高、入口收敛 |
| 先写 ES 再写 DB | 最弱：DB 回滚留下脏文档 | 高 | 毫秒级 | 高：脏数据需反向删除 | 低 | 基本不推荐 |
| 异步双写（提交后发 MQ） | 最终一致 | 中：写路径发消息 | 毫秒~秒级 | 中：消息丢失/发送失败 | 中 | 已有 MQ、写入口可控 |
| CDC（binlog 订阅） | 最终一致 | 低：应用不改 | 秒级 | 低：捕获所有提交，含删除 | 中高 | 多写入口、要捕获删除、表结构稳定 |
| 定时全量（JDBC 轮询） | 最终一致，窗口=调度周期 | 低 | 分钟~小时 | 高：抓不到删除与中间态 | 低 | 小表、维表、兜底对账 |
| 事务表/outbox | 最终一致，事件与业务同事务 | 中：写 outbox | 毫秒~秒级 | 低：事件不丢（除非库丢） | 中 | 不能改表结构/不能开 CDC、要明确事件契约 |

### 2.2 决策路径

```mermaid
flowchart TD
    A["需要把 MySQL 数据同步到 ES"] --> B{"写入口是否收敛、能否改代码？"}
    B -- "能，且写少" --> C{"能接受毫秒级同步失败即漏吗？"}
    C -- "能" --> D["同步双写 + 失败重试 + 对账"]
    C -- "不能" --> E["outbox / 异步 MQ"]
    B -- "不能，或写入口很多" --> F{"需要捕获删除与历史存量吗？"}
    F -- "需要" --> G["CDC：Canal / Debezium / Flink CDC"]
    F -- "不需要，只要最终覆盖" --> H["定时全量 JDBC 轮询"]
    G --> I["消费端做业务映射 + 幂等写入 + 对账"]
    E --> I
    D --> I
    H --> I
```

### 2.3 组合拳才是生产形态

单一方案很少够用。常见组合是：

- **CDC 做主线**：捕获所有 insert/update/delete，延迟秒级；
- **定时全量做对账**：按天/小时比对 count 与关键聚合，修补 CDC 漏掉的事件；
- **别名 + 重建做兜底**：mapping 改不了、分析器升级、链路长期不一致时，整索引重建。

把「实时链路」和「批处理对账」当成一套系统设计，而不是二选一。

### 2.4 选型的三个问题

1. **能不能接受「这一条永远没同步过去」？** 不能 → 必须有 outbox/CDC + 对账，而不是同步双写。
2. **删除要不要同步？** 要 → CDC 或 outbox；JDBC 轮询默认抓不到物理删除。
3. **业务映射有多重？** 多表 join、枚举翻译、金额换算、权限裁剪 → 传输层只负责把事件送到，映射必须自己写。

---

## 3. 同步双写：顺序、事务边界与 outbox

### 3.1 先 DB 后 ES，还是先 ES 后 DB

**结论：先 DB 后 ES。** 先 DB 至少保证「ES 里有的，DB 大概率有」；先 ES 则可能出现「ES 有、DB 没有」的幽灵文档，而搜索是面向用户的，幽灵文档比暂时搜不到更糟。

| 失败点 | 先 DB 后 ES | 先 ES 后 DB |
| --- | --- | --- |
| DB 提交失败 | ES 未写，干净 | **ES 已写，DB 回滚 → 幽灵文档** |
| DB 成功、ES 失败 | 漏索引，可重试/对账补 | 不存在此路径 |
| ES 成功、DB 回滚 | 不存在此路径 | 必须反向删除 ES，删除也可能失败 |
| 请求超时（状态未知） | DB 可能已提交、ES 可能未写；按 `_id` 查 ES 再决定 | 两边都可能成功或失败，无法判定 |
| 并发写乱序 | 旧值可能覆盖新值 | 同样乱序，且脏数据更多 |

**边界**：先 DB 后 ES 只解决了「脏文档」的方向问题，**没有解决原子性**。DB 提交成功、进程在发 ES 请求前崩溃，这条就永久漏了——除非有 outbox 或 CDC 兜底。

### 3.2 本地事务边界：`@Transactional` 包不住 ES

很多事故来自一个直觉错误：「把 DB 写和 ES 写放在同一个 `@Transactional` 方法里，失败就一起回滚」。这是错的：

- Spring 事务只管理 DataSource 连接，**ES 客户端不在事务资源里**；
- 方法内先写 DB 再写 ES，ES 成功、事务最后回滚 → ES 有脏文档；
- 方法内先写 ES 再写 DB，DB 回滚 → 同样脏；
- 把 ES 调用放进事务还会**拉长事务持有时间**，放大锁等待与主从延迟。

正确姿势是**事务提交后再发**，并且发送失败要能被补偿：

```java
@Transactional
public void createOrder(Order order) {
    orderMapper.insert(order);
    // 同一个本地事务里写 outbox，保证「业务成功 ⇔ 事件存在」
    outboxMapper.insert(OutboxEvent.of("order", order.getId(), toJson(order)));
}

// 事务提交后由独立 relay 线程/任务扫描 outbox 并投递
@Scheduled(fixedDelay = 1000)
public void relay() {
    for (OutboxEvent e : outboxMapper.lockBatch(100)) {
        try {
            kafka.send("order-sync", e.aggregateId(), e.payload());
            outboxMapper.markSent(e.getId());
        } catch (Exception ex) {
            outboxMapper.markRetry(e.getId(), ex.getMessage()); // 下轮再试
        }
    }
}
```

如果不用 outbox，至少用 `TransactionSynchronization#afterCommit` 把发送挪到提交后，并配重试队列：

```java
TransactionSynchronizationManager.registerSynchronization(new TransactionSynchronization() {
    @Override public void afterCommit() {
        retryQueue.submit(() -> esIndexer.index(order)); // 失败进死信 + 告警
    }
});
```

**边界**：`afterCommit` 只保证「提交后尝试」，进程崩溃、队列丢失仍然会漏；它适合「漏了也能靠对账补」的场景，不适合「一条都不能少」的订单搜索。

### 3.3 失败补偿的三层

| 层 | 做法 | 能兜住什么 | 兜不住什么 |
| --- | --- | --- | --- |
| 同步重试 | 捕获异常，退避重试 2~3 次 | 网络抖动、ES 短暂 429 | 进程崩溃、长时间不可用 |
| 异步重试队列 | 失败投 MQ/本地表，独立消费者重试 | 短时间故障、限流 | 队列本身丢失、消息过期 |
| 对账修复 | 定时比对 DB 与 ES，差异回灌 | 所有「最终没写进去」的情况 | 实时性；对账本身的成本 |

三层不是二选一，而是**越往后越慢、越往后越全**。只做第一层是事故的常见起点。

### 3.4 为什么需要 outbox

**结论**：outbox 把「跨系统的双写」降级成「单库内的一次事务 + 一次至少一次投递」。业务行与事件行在同一个 MySQL 事务里提交，要么都成功、要么都失败；relay 只负责把事件送出去，重复由消费端幂等消化。

```mermaid
flowchart LR
    A["业务写请求"] --> B["MySQL 本地事务<br/>业务表 + outbox 表"]
    B -->|"提交"| C["outbox 待投递"]
    C --> D["relay 扫描/CDC 订阅 outbox"]
    D --> E["MQ / 直接调用索引器"]
    E --> F["ES bulk（_id 幂等）"]
    F -->|"成功"| G["标记已发送 / 提交位点"]
    F -->|"失败"| D
```

| 维度 | outbox | CDC 订阅业务表 |
| --- | --- | --- |
| 事件契约 | 显式定义，字段可控 | 表结构即契约，改表即改事件 |
| 业务侵入 | 写路径要写 outbox | 应用零改动 |
| 捕获删除 | 需要业务显式写删除事件 | binlog 天然有 delete |
| 历史存量 | 需要额外初始化 | 需要快照 + 位点 |
| 运维 | 多一张表、relay 任务 | 多一套 CDC 组件 |
| 适用 | 核心实体、事件语义稳定 | 多写入口、遗留系统、全表同步 |

**边界与代价**：

- outbox 表会膨胀，必须有清理/归档策略（已发送 N 天后删除）；
- relay 是单点/并发点，要保证「同一聚合键按序投递」，否则事件乱序；
- 至少一次投递意味着重复，消费端必须用 `_id` + 版本做幂等；
- outbox 只覆盖「经过这段代码」的写；运维手工改库、其它服务直连写库仍会漏——这类入口要靠 CDC 或对账。

### 3.5 两个真实形态的不一致

**案例一：支付状态永远停在「待支付」。** 支付回调里先 `UPDATE order SET status='PAID'`，再同步 `POST /orders/_doc/<id>`；ES 返回 429，代码 `catch` 后只打了日志。订单详情页走 DB 正常，订单列表走 ES 一直显示待支付。修复不是「加大重试」，而是把 ES 写改成 outbox + 消费重试，并加「按 `update_time` 增量对账」。

**案例二：搜索里出现一笔不存在的订单。** 下单接口先写 ES 再写 DB，DB 因库存不足回滚，ES 文档留了下来。用户搜到一笔「待支付」订单，点进去 404。修复是反向删除 + 把顺序改成先 DB 后 ES + 用 outbox 保证事件只在提交后产生。

### 3.6 实践/追问

- 追问「为什么不直接用分布式事务（2PC/Seata）？」——ES 不参与 XA，2PC 的 prepare 阶段没有对应的资源管理器；强行包一层只会得到「本地事务 + 补偿」，复杂度更高。
- 追问「同步双写能不能只写 ES、异步落 DB？」——那是把 ES 当主库，回到第 1 章的问题。
- 实践：所有 ES 写必须**显式 `_id` + `index`**，禁止自动 ID；所有失败必须可观测（日志带 `_id`、错误类型、重试次数）。

---

## 4. CDC：位点、快照衔接、顺序与职责边界

### 4.1 结论

**CDC 把「应用主动推送」换成「数据库提交日志被动订阅」**：不改业务代码、天然捕获 insert/update/delete、按提交顺序产出事件。它解决的是「漏写」和「多入口」问题，但**不解决**「业务语义映射」「重复投递」「跨表顺序」，这些仍是消费端的责任。

### 4.2 数据流

```mermaid
flowchart LR
    A["业务应用"] -->|"INSERT/UPDATE/DELETE"| B[("MySQL<br/>ROW binlog")]
    B -->|"binlog 流"| C["Canal / Debezium / Flink CDC"]
    C -->|"变更事件"| D["MQ（按主键分区）"]
    D --> E["映射与清洗<br/>宽表/枚举/单位/权限"]
    E --> F["ES bulk<br/>_id + 版本"]
    F -->|"失败"| D
    F --> G["位点提交 / checkpoint"]
```

### 4.3 位点：binlog position 与 GTID

| 位点形式 | 长什么样 | 优点 | 代价 |
| --- | --- | --- | --- |
| `binlog file + position` | `mysql-bin.000123:456789` | 直观、所有版本可用 | 主库切换/日志清理后可能失效，需要重新对齐 |
| GTID set | `3E11FA47-...:1-500` | 故障转移后自动找断点，不依赖文件名 | 需要开启 GTID；集合会增长，需压缩管理 |

**位点提交的铁律：先写 ES，成功后再提交位点。** 反过来会丢数据：位点已推进、ES 写失败，重启后从新位点开始，这条永远补不回来。由此得到「至少一次」语义：

```text
读取事件 → 转换 → bulk 写 ES
  ├─ 成功 → 提交位点（checkpoint）
  └─ 失败/进程崩溃 → 位点不推进 → 重启后重放 → 可能重复
```

重复不可怕，**不幂等才可怕**。用业务主键做 `_id`、用 `index` 覆盖写，重复就是一次无害的覆盖（详见第 5 章）。

### 4.4 全量初始化与增量衔接

**结论**：全量快照必须对应一个确定的 binlog 位点，之后从该位点继续消费；快照期间发生的变更要么被快照包含，要么在增量阶段重放。两者对不上，就会出现「快照里的旧值覆盖增量里的新值」或「增量丢一段」。

| 工具 | 全量能力 | 衔接方式 | 边界 |
| --- | --- | --- | --- |
| `mysqldump` / 备份工具 | 一致性快照 | `--single-transaction` + `--source-data` 记录位点（8.0.26 前叫 `--master-data`） | 只导数据，不建增量链路；大表导出慢 |
| Debezium | `snapshot.mode=initial` 初始快照 | 记录快照开始/结束位点，快照后转 streaming；快照期间事件按位点去重 | 快照期间大表会占资源；`schema_only` 只同步结构不导存量 |
| Flink CDC | 增量快照（incremental snapshot） | 分片读存量 + 并行读 binlog，靠 checkpoint 保证衔接 | 依赖 Flink 状态与 checkpoint；作业恢复要规划 |
| Canal | 核心是增量订阅 | 全量通常由业务侧导出工具或独立任务承担；Canal 本身不提供一致性快照，位点需自行对齐 | 不要把 Canal 当「自动全量+增量」的完整方案 |
| Logstash JDBC input | 轮询全量/增量 | `sql_last_value` 记录上次跟踪列的值 | 抓不到物理删除；周期内变更只取最终值 |

一个常见的错误衔接：

```text
1. 09:00 开始导全量（耗时 40 分钟，读到 09:40 的数据）
2. 09:40 导完后，从「09:00 的位点」开始消费
3. 09:00~09:40 之间的更新被重放，但其中一些行的旧值已在快照里
   → 如果重放顺序晚于快照写入，最终是新值（正确）
   → 如果消费端并发、乱序，旧值可能覆盖新值（错误）
```

所以衔接不仅要「位点对」，还要「**同一主键的写入串行**」，见 4.5 与第 6 章。

### 4.5 顺序保证

**binlog 的顺序是「MySQL 实例级提交顺序」**，但到了消费端，顺序会被三件事打乱：

1. **多分区/多消费者**：同一主键的事件被分到不同分区，并发处理；
2. **批量与重试**：一批里后面的成功、前面的失败重试，后写的先到；
3. **多表映射到同一文档**：订单主表与明细表是两条流，谁后到不确定。

工程解法：

| 乱序来源 | 解法 |
| --- | --- |
| MQ 分区 | **按 ES 的 `_id`（或 routing 值）做消息 key**，保证同一文档进同一分区、单消费者串行 |
| 批量内失败 | 整批成功后再提交位点；或逐条重试但保持同 key 串行 |
| 多表同文档 | 用统一版本号（如 `update_time` + 序列 / 全局递增版本列）；或在消费端做窗口聚合后整体覆盖 |
| 多实例消费 | 同一分区只能有一个消费者；扩消费者先扩分区 |

**边界**：即使 MQ 保证同 key 有序，ES 内部对同一分片的并发 bulk 仍可能交错；真正兜底的是**外部版本号**（第 5 章），顺序只是减少冲突概率。

### 4.6 重复投递

CDC 的默认语义是 **at-least-once**，不是 exactly-once：

- 位点在 ES 写成功后提交，提交前崩溃 → 重放；
- 网络超时但 ES 已写成功 → 客户端重试；
- Flink checkpoint 与 sink 事务不匹配 → 重复。

「Exactly-once」在 ES 上无法由 ES 自身保证（没有事务 ID 去重），只能做到「**幂等写入 + 可重放**」，效果等价于 exactly-once。具体手段：

- `_id` = 业务主键，`index` 覆盖；
- 外部版本号单调递增，旧事件被 409 拒绝；
- 删除用墓碑 + 版本，防止「删除后旧更新复活」；
- 消费端记录「已处理位点」只用于监控，不作为唯一正确性依据。

### 4.7 DDL 变更

CDC 对 DDL 的敏感度取决于工具，但风险是共通的：

| 变更 | 风险 | 处理 |
| --- | --- | --- |
| 加列 | 新字段进入事件；dynamic mapping 可能猜错类型 | 先更新 ES mapping/template，再发版；核心索引 `dynamic: strict` |
| 改列类型 | 事件里的 JSON 类型变化；旧文档 mapping 不兼容 | 不能原地改 ES 类型，必须新索引 + reindex |
| 改名/删列 | 事件里字段消失；ES 旧字段仍在 `_source`/mapping | 显式 `_source` 过滤或重建；不要让旧字段参与查询 |
| 大表 DDL | 长时间 DDL、binlog 事件突增、CDC 解析延迟 | 低峰执行；监控 lag；必要时暂停消费 |
| gh-ost/pt-osc 切换 | 影子表 rename 产生额外事件；表名变化 | CDC 过滤影子表；切换窗口加强监控 |

**实践**：把「schema 变更」纳入发布流程——DDL 评审必须同时评审 ES mapping 变更与 CDC 兼容性。不要指望 `dynamic: true` 自动接住所有新字段，它只会把类型猜错的问题推迟到第一次查询。

### 4.8 职责边界：传输层不做业务映射

| 工具 | 它负责 | 它不负责 |
| --- | --- | --- |
| Canal | 伪装 MySQL 从库、解析 ROW binlog、维护位点、投递到 Kafka/RocketMQ/TCP | 多表 join、字段重命名、枚举翻译、ES 建模 |
| Debezium | Kafka Connect source、快照+流、schema history、轻量 SMT 转换 | 跨表聚合、复杂业务规则、ES 写入策略 |
| Flink CDC | 快照+增量、流式 join/聚合、状态与 checkpoint | 替你定义「什么是一条 ES 文档」 |
| Logstash JDBC | 按 SQL 轮询、`sql_last_value` 增量 | 捕获删除、捕获中间态、低延迟 |

所以生产链路的正确分层是：

```text
CDC（传输） → 消息（缓冲/分区） → 映射服务（业务语义） → 索引器（bulk/重试/限流） → ES
```

映射服务是最容易被低估的一层：它要决定「一张宽表由哪几张表拼成」「金额用分还是元」「状态枚举怎么翻译」「权限字段怎么裁剪」「删除是物理删还是打标记」。这些都不该塞进 CDC 配置里。

### 4.9 运维边界

- **binlog 保留期必须大于最长消费延迟**：MySQL 8.0 用 `binlog_expire_logs_seconds` 控制；如果消费者停了两天而 binlog 只留一天，位点已失效，只能重新全量。
- **监控三件事**：源端位点差（秒）、MQ 消费 lag（条）、ES 写入失败率/429。
- **全量重跑要有预案**：大表重跑会打满源库与目标集群，必须限速、分批、低峰。
- **不要用「重启试试」处理位点错乱**：先确认位点是否已提交、ES 是否已写，再决定重放还是重灌。

---

## 5. 幂等与版本：`_id`、external version、`if_seq_no` 与墓碑

### 5.1 业务主键做 `_id`

**结论**：所有可重试的同步写入都必须用**显式、稳定、唯一的业务主键**做 `_id`，并使用 `index`（upsert）语义。自动 ID（`POST /index/_doc`）每次生成新 ID，重试就是重复文档，不能用于同步。

| 写入方式 | 幂等 | 适用 |
| --- | --- | --- |
| `PUT /index/_doc/<业务ID>` | 是（同 ID 覆盖） | 实体同步、CDC 消费 |
| `POST /index/_doc`（自动 ID） | 否 | 日志、事件、一次性导入 |
| `PUT /index/_create/<ID>` | 冲突 409，可视为「已存在」 | 只允许创建一次的场景 |
| `_bulk` 的 `index` + 显式 `_id` | 是 | 批量同步 |

复合实体要拼稳定的复合键，例如 `order_id:item_id`。`_id` 有长度上限（512 字节），不要把整行 JSON 或超长 URL 塞进去；需要长键时先哈希，但哈希会牺牲可读性与排障便利。

### 5.2 外部版本：`version_type=external`

**结论**：当事件可能乱序、重复、跨实例重放时，给每个文档一个**单调递增的外部版本号**，写入时带 `version_type=external`；ES 只接受严格大于当前版本的写入，旧事件被 409 拒绝，从机制上阻止「旧值覆盖新值」。

```json
PUT /orders/_doc/1001?version=1733011200123&version_type=external
{ "order_id": "1001", "status": "PAID", "updated_at": "2026-11-30T20:00:00+08:00" }
```

| `version_type` | 语义 | 适用 | 风险 |
| --- | --- | --- | --- |
| `internal`（默认） | ES 自己维护，每次写 +1 | 普通覆盖写 | 不能用于外部顺序控制 |
| `external` | 用户版本必须**严格大于**当前版本才写 | CDC 重放、多实例同步 | 版本必须单调，回退会被持续拒绝 |
| `external_gte` | 大于等于即可写 | 极少数「同版本覆盖」场景 | 官方明确：特殊场景，误用可能丢数据 |

**版本号怎么选**：

- 数据库行上的 `version` 列（每次更新 +1）最直观，但要求所有写路径都维护它；
- `update_time`（毫秒/微秒）容易受时钟回拨与同毫秒多更新影响，必须配「同毫秒序列」；
- binlog 位点/GTID 全局单调，适合「一条源表记录 → 一条 ES 文档」，但多表映射到同一文档时不可比；
- 业务事件序号（如状态机版本）语义最清晰，但需要业务改造。

**边界**：外部版本是**每文档**单调，不是全局单调。同一个 `_id` 的所有写入必须共用同一个版本源；如果订单主表用 `update_time`、明细表用自增 ID，合并到同一文档时版本不可比，必须先在映射层统一。

### 5.3 `if_seq_no` + `if_primary_term`：读改写用

**结论**：`_seq_no` 是分片内单调的操作序号，`_primary_term` 是主分片任期；两者一起构成「某分片某任期内的某个版本」。它适合「先读、再改、再写」的乐观锁，不适合同步链路的盲写。

```text
GET /orders/_doc/1001
# _seq_no: 5, _primary_term: 2

PUT /orders/_doc/1001?if_seq_no=5&if_primary_term=2
{ "order_id": "1001", "status": "SHIPPED" }
# 成功则 _seq_no 变 6；不匹配返回 409 version_conflict_engine_exception
```

**边界**：

- 冲突返回 409，不会自动重试（`index`/`delete` 没有 `retry_on_conflict`）；
- 只保证「这条文档没被别人改过」，不保证关联文档；
- 主分片切换后 `_seq_no` 可能回退/重复，所以必须带 `_primary_term`；
- 同步链路里你通常**不想先读**（多一次 RTT、且读到的版本可能立刻过期），所以盲写 + external version 更合适。

### 5.4 删除墓碑

**结论**：删除不是「把文档抹掉」，而是写入一个删除标记（tombstone），并保留该文档的版本号一段时间。ES 用 **`index.gc_deletes`** 控制保留时长，默认 **`60s`**（官方原文：deleted document's version number remains available for further versioned operations）。

这带来两个直接后果：

1. **带外部版本的删除**可以阻止「删除后迟到的旧更新」复活文档：删除时带一个更高的 external version，墓碑期间旧版本写入被 409 拒绝；
2. **超过 `gc_deletes` 窗口后**，旧版本可能重新创建文档——如果上游存在「延迟超过 60s 的旧事件」，就会复活一条已删除的数据。

```json
DELETE /orders/_doc/1001?version=1733011300000&version_type=external
```

| 删除方式 | 墓碑 | 旧更新复活风险 | 适用 |
| --- | --- | --- | --- |
| `DELETE` + internal version | 内部版本递增，墓碑保留 60s | 对**不带版本**的迟到写入没有拦截力，会立即重建 | 普通删除、可接受重建 |
| `DELETE` + external version | 墓碑记录外部版本 | 窗口内安全，窗口外仍可能 | CDC 删除同步 |
| 逻辑删除（`deleted=true`） | 文档仍在 | 不会「复活」，但会被查询漏过滤 | 需要保留/恢复的业务 |
| 软删除 + 定期物理清理 | 两阶段 | 清理窗口内安全 | 合规删除、GDPR |

**实践**：删除事件必须带版本，且消费端要保证「删除事件不会早于同版本的更新事件被处理」；对延迟可能超过 60s 的链路，把 `index.gc_deletes` 调大（代价是墓碑占用更多空间），或者改用逻辑删除。

### 5.5 乱序更新的防护矩阵

| 场景 | 无版本控制 | `external` | `if_seq_no` |
| --- | --- | --- | --- |
| 旧更新晚到 | **覆盖新值（错）** | 409 拒绝（对） | 409 冲突（对，但需读改写） |
| 重复同一事件 | 覆盖（无害） | 相等版本被拒（无害） | 冲突（需处理） |
| 删除后旧更新晚到 | **复活文档（错）** | 墓碑窗口内拒绝（对） | 文档不存在，可能重建（错） |
| 多实例并发写 | 最后到达者赢（不确定） | 版本大者赢（确定） | 先读后写者赢（易冲突） |
| 跨表合并同一文档 | 无法判断 | 需统一版本源 | 不适用 |

一句话：**同步链路默认选 `external`；只有「人机交互式读改写」才用 `if_seq_no`。**

### 5.6 实践/追问

- 追问「版本号用时间戳有什么坑？」——时钟回拨、同毫秒多次更新、不同节点时钟不一致都会导致版本非单调；必须加序列或使用数据库生成的单调值。
- 追问「409 了要不要重试？」——对同步链路，409 通常意味着「有更新的版本已写入」，**不要重试旧事件**；记录冲突计数即可。
- 实践：把「版本冲突率」作为同步链路的核心指标；持续偏高说明上游版本源不单调或消费并发乱序。

---

## 6. 路由与顺序：同一文档必须落到同一分片

### 6.1 结论

**一条文档的分片由 `routing` 决定，默认就是 `_id`。** 只要所有写入都用同一个 `_id`、不带自定义 routing，同一文档必然落到同一分片；同一分片内的操作有 `_seq_no` 顺序，跨分片没有。**自定义 routing 的前提是「同一实体的所有文档用同一个 routing 值」，否则会把一条逻辑记录拆成多个物理文档。**

### 6.2 机制

```text
shard = floorMod(murmur3(routing == null ? _id : routing), routingNumShards) / routingFactor
```

- `routing` 一旦写入就绑定分片；后续 `GET`/`UPDATE`/`DELETE` 必须带**同一个** routing，否则找不到文档；
- 改 routing 值等于在新分片写一条新文档，旧文档还在；
- 索引创建后主分片数固定（`number_of_routing_shards` 允许未来 split），不能靠改 `number_of_shards` 重分布；
- 父文档与子文档（join field）必须使用相同 routing，否则无法在同一分片内 join；分片与副本的基础模型见 [架构与集群](architecture-and-cluster.md)。

### 6.3 为什么顺序依赖路由

如果同步链路对同一业务实体用了不同的 `_id` 或不同的 routing：

```text
order:1001 的「创建」事件 → _id=1001        → 分片 0
order:1001 的「支付」事件 → _id=1001:paid   → 分片 2
搜索结果里出现两条「订单」，一条待支付、一条已支付
```

这不是「更新乱序」，而是**建模错误**：一条逻辑实体被拆成了两条文档。正确的做法是「一个实体一条文档」，所有状态变更都写同一个 `_id`；如果确实需要保留事件历史，用独立的事件索引，不要混在实体索引里。

### 6.4 按业务键 routing 的取舍

| routing 选择 | 收益 | 代价 |
| --- | --- | --- |
| 默认 `_id` | 分布均匀、写入无热点 | 按用户/租户查询要 scatter-gather |
| `user_id` / `tenant_id` | 同一用户的查询只打一个分片；便于按租户隔离 | 大租户变热点分片；数据倾斜 |
| `order_id` | 订单主文档与明细/子文档同分片，join 可行 | 按用户查订单要扫全部分片 |
| 复合键（`tenant:user`） | 兼顾隔离与分布 | 键设计复杂，扩容时迁移成本高 |

**边界**：routing 的收益是「查询局部性」，代价是「热点与倾斜」。没有「既均匀又局部」的免费方案；如果查询模式多样，默认 `_id` + 应用层聚合往往更稳。

### 6.5 重建与扩容时的 routing

- 重建到新索引时，**routing 值必须保持不变**，否则同一文档在新旧索引落在不同分片，双写期间的版本比较仍以 `_id` 为准（版本是文档级，不是分片级），但按 routing 的查询会错位；
- 改变主分片数必须 reindex；别名切换后客户端必须继续使用相同 routing；
- 跨集群/远程 reindex 时，`dest.routing` 默认 `keep`，保留源 routing；改成 `discard` 会让父子文档散开。

### 6.6 消费端的分区策略

**按 ES 的 `_id`（或 routing 值）做 MQ 消息 key**，而不是按表、按租户、轮询。这样才能保证「同一文档的事件」进入同一分区、被同一消费者串行处理。如果一条文档由多张表拼成，先按文档 ID 聚合，再投递。

### 6.7 实践/追问

- 追问「同一分片内就一定有序吗？」——同一分片内的写入按 `_seq_no` 排序，但多个并发请求的到达顺序不确定；顺序只能减少乱序，不能替代版本控制。
- 追问「routing 能不能改？」——不能原地改；只能删旧文档、用新 routing 重写，或整索引重建。
- 实践：把 routing 规则写进索引模板文档，禁止各服务自行决定；routing 变化视为破坏性变更。

---

## 7. 一致性窗口：写后搜不到与读己之写

### 7.1 窗口由哪些部分组成

**结论**：从 DB 提交到「用户能搜到」，总延迟是整条链路各段之和，不是单个 refresh 的 1 秒：

```text
T_visible ≈ T_commit_to_binlog     （通常很小，但受大事务/组提交影响）
          + T_cdc_capture          （CDC 拉取与解析）
          + T_queue                （MQ 排队与消费 lag）
          + T_transform            （映射/聚合/外部调用）
          + T_bulk                 （ES 写入 + 副本 ack）
          + T_refresh              （默认 ≤1s，search idle 时可能更久）
          + T_replica_refresh      （副本独立 refresh，可能更晚）
```

| 环节 | 典型量级 | 监控指标 |
| --- | --- | --- |
| binlog 产生到 CDC 读取 | 毫秒~秒 | 源端位点差、binlog 文件增长 |
| MQ 排队 | 毫秒~分钟（积压时无上限） | consumer lag、分区堆积 |
| 映射/转换 | 毫秒~秒 | 处理耗时 P99、外部依赖错误率 |
| ES bulk + 副本 | 毫秒~秒 | bulk took、429、`_shards.failed` |
| refresh | ≤1s（默认），显式设置可能更长 | refresh 次数/耗时、search idle |
| 副本 refresh | 与主分片独立，通常再晚一点 | 分片级搜索延迟差异 |

**边界**：`refresh_interval` 只在「索引最近 30 秒有搜索」时才后台执行；没人查的索引可能进入 search idle，写入后很久都搜不到。这不是同步坏了，是 refresh 策略。

### 7.2 读己之写的四种做法

| 方案 | 做法 | 适用 | 代价 |
| --- | --- | --- | --- |
| 按 ID 读 DB | 写成功后详情页直接查 MySQL | 单条详情、强一致 | 列表页不适用；DB 压力 |
| 前端乐观展示 | 提交成功后把新对象插入本地列表，等搜索追上再替换 | 下单、发帖、评论 | 需要处理「搜索里还没有」的去重 |
| 同步水位等待 | 写后拿到 DB 位点/GTID，等消费端 checkpoint ≥ 该位点再查 ES | 有 CDC、要求「写后能搜到」 | 增加延迟；需要暴露水位服务 |
| 强制 refresh | 直接写 ES 的链路用 `refresh=wait_for`/`true` | 应用自己写 ES | 只对直写有效；CDC 链路无此参数可带 |

**CDC 链路的正确做法是「同步水位等待」**，而不是在查询侧盲目重试：

```text
1. 业务提交事务，记下 commit 的 GTID / binlog position（或业务版本号）
2. 查询前调用 sync-watermark 服务：wait_until(checkpoint >= commit_position, timeout=300ms)
3. 水位满足后再查 ES；超时则降级为查 DB 或返回「处理中」
```

这相当于把 MySQL 的 `WAIT_FOR_EXECUTED_GTID_SET` 思路搬到 ES 同步链路上：**用「已知的同步进度」换「可证明的读己之写」**。

### 7.3 延迟监控

必须端到端，而不是只看某一跳：

| 指标 | 采集方式 | 告警建议 |
| --- | --- | --- |
| 端到端新鲜度 | 文档里写 `source_updated_at`，查询时 `now - max(source_updated_at)` | P99 超过 SLO 持续 5 分钟 |
| CDC 位点差 | 当前 binlog position vs 已消费 position | 秒级阈值 + 趋势 |
| MQ lag | 分区 lag 总和/最大值 | 持续增长即告警 |
| bulk 失败率 | `items[].error` 比例，按错误类型分 | 映射错误单独告警（不可重试） |
| 429/拒绝 | `thread_pool.write.rejected`、`indexing_pressure` 拒绝数 | 突增即降载 |
| refresh 耗时 | `_stats/refresh` | 与基线比翻倍 |
| 对账差异 | 每日 count/聚合差异 | 超过阈值阻断发布 |

### 7.4 SLO 怎么定

- **搜索新鲜度 SLO**：P99 端到端 ≤ 3s（按业务定），用「文档年龄」而不是「队列长度」度量；
- **可用性 SLO**：搜索接口成功率 ≥ 99.9%，同步链路中断时降级为 DB 查询；
- **正确性 SLO**：每日对账差异率 < 0.01%，差异必须可解释（如删除延迟）。

**实践**：把「同步延迟」当成产品指标，而不是运维指标。用户能感知的是「我刚发的帖子搜不到」，不是「Kafka lag 多少」。

### 7.5 实践/追问

- 追问「为什么不能靠查询重试解决？」——重试会增加延迟且不保证收敛；如果链路本身卡住，重试只是把超时放大。
- 追问「refresh 调到 30s 会怎样？」——写入吞吐上升、可见延迟变大；对搜索型副本可以，对「写后立刻搜」的场景不行。
- 实践：对「创建后立刻跳列表」的路径，优先前端乐观 + 按 ID 查 DB，不要为了一个页面把全链路改成同步双写。

---

## 8. 零停机重建：别名、双写、`_reindex` 与回滚

### 8.1 什么时候必须重建

| 触发 | 能否原地改 | 说明 |
| --- | --- | --- |
| 字段类型改（`keyword`→`long`） | 不能 | Lucene 按类型编码，改类型等于重写所有段 |
| 分析器/分词器升级 | 不能 | 旧倒排的 term 与新分析器不一致，老文档搜不到 |
| 主分片数调整 | 不能 | 路由基数变了，必须重分布 |
| 大版本升级（Lucene 10） | 视情况 | 分析器行为变化、索引格式变化，官方可能要求 reindex |
| 只加字段 | 能（`PUT _mapping`） | 但旧文档该字段为空，要可搜仍需 reindex |

**结论**：mapping 的「类型」和「分析器」是不可变的；所谓「改 mapping」在生产上等于「建新索引 + 重建 + 切别名」。

### 8.2 别名模式

```mermaid
flowchart LR
    A["应用<br/>只认别名 orders"] --> B["orders_v1<br/>旧 mapping"]
    A -.->|"双写窗口"| C["orders_v2<br/>新 mapping"]
    B -->|"_reindex 存量"| C
    C --> D["校验：count/聚合/抽样"]
    D -->|"_aliases 原子切换"| E["orders → orders_v2"]
    E --> F["观察期后停写 v1<br/>保留只读用于回滚"]
```

应用永远只认别名，不认具体索引名。别名切换用 `_aliases` 的多个 action 在**同一次集群状态更新**里原子生效：

```json
POST /_aliases
{
  "actions": [
    { "add":    { "index": "orders_v2", "alias": "orders", "is_write_index": true } },
    { "remove": { "index": "orders_v1", "alias": "orders" } }
  ]
}
```

**机制锚点**：别名定义存在集群状态的 `AliasMetadata` 里；`is_write_index` 指定别名指向多个索引时唯一的写索引。

### 8.3 六步流程与检查点

| 步骤 | 动作 | 检查点 | 失败怎么退 |
| --- | --- | --- | --- |
| ① 建新索引 | 用 index template 建 `orders_v2`，mapping/settings 显式声明 | 索引健康 green/yellow、mapping 符合预期 | 删除 v2，重来 |
| ② 开双写 | 应用或同步消费端同时写 v1/v2 | 两边写入成功率、版本一致 | 停双写，v1 仍在服务 |
| ③ 灌存量 | `_reindex` v1 → v2，限速 + 切片 | 任务进度、429、版本冲突 | 停任务，删 v2 重来 |
| ④ 校验 | count、关键聚合、按 ID 抽样、差异阈值 | 差异在阈值内 | 修数据或重跑 |
| ⑤ 切读 | `_aliases` 原子切到 v2 | 搜索错误率、延迟 | 切回 v1（需反向补写） |
| ⑥ 停旧写 | 观察期（小时~天）后停 v1 写入 | 无回滚需求 | 保留 v1 只读一段时间 |

### 8.4 `_reindex` 的关键参数

| 参数 | 默认 | 说明 | 实践 |
| --- | --- | --- | --- |
| `slices` | `1` | 并行切片；`auto` 按分片数自动决定 | 大索引用 `auto`，但注意压目标集群；**远程 reindex 不支持切片** |
| `requests_per_second` | `-1`（不限速） | 全局限速（含所有切片） | 生产必须限速，运行中用 `_rethrottle` 调整 |
| `conflicts` | `abort` | 版本冲突即停；`proceed` 跳过并计数 | 先 `abort` 暴露问题，确认后再 `proceed` |
| `version_type` | `internal` | `internal` 盲写覆盖；`external` 保留源版本并只写更新版本 | 双写场景用 `external`，避免旧值覆盖新值 |
| `max_docs` | 不限 | 限制条数 | 先 `1000` 条验证 mapping/分析器 |
| `wait_for_completion` | `true` | 大任务设 `false`，用 Task API 跟踪 | 必须设 `false`，否则 HTTP 超时 |
| `_source` | 需要可读的 `_source`（stored 或 synthetic/rehydrate 可用） | reindex 从 `_source` 读原文 | 关了 `_source` 的索引无法重建 |
| `dest.op_type` | `index` | 写入 data stream 必须是 `create` | 见 11.3 |

```json
POST _reindex?wait_for_completion=false&requests_per_second=5000
{
  "source": { "index": "orders_v1" },
  "dest":   { "index": "orders_v2", "version_type": "external" },
  "conflicts": "proceed"
}
```

**版本细节**：9.5 起本地 reindex 用 **PIT** 而不是 scroll 做分页（官方文档：stack ≥ 9.5 使用 PIT，只有 reindex 自 7.10 以前的远程集群才用 scroll）；`scroll` 参数在新版本里基本被忽略。

### 8.5 切换与回滚

- **切换**：只切读别名，写仍双写一段时间；确认无问题后再停旧写；
- **回滚**：把别名切回 v1 很简单，但**切换后写入 v2 的新数据不在 v1**；回滚前要么反向双写，要么从 v2 反向 reindex 增量，否则会丢一段；
- **写别名**：多索引别名用 `is_write_index` 指定唯一写索引，避免「写请求落到只读旧索引」；
- **只读保护**：旧索引在观察期可以加 `index.blocks.write: true`（`PUT /orders_v1/_block/write`），防止误写；需要回滚时再解除。

**机制锚点**：`TransportAddIndexBlockAction`（9.5 位于 `action/admin/indices/readonly` 包）负责 `_block` API；`AliasMetadata` 保存别名与写索引标记。

### 8.6 reindex 的五个坑

1. **一边写一边 reindex**：源索引持续写入，reindex 读到的是某个时间点的视图，之后的新数据不会自动进目标；必须双写或 reindex 后按 `update_time` 追增量。
2. **不限速**：reindex 会同时压源集群、目标集群和网络；不限速可能打满磁盘/CPU，挤掉在线搜索。
3. **切片过多**：`slices: auto` 在分片多时可能开很多并发；目标集群的 bulk 队列会被打满，出现 429。
4. **版本冲突**：目标已有双写数据时，`internal` 会盲覆盖；用 `external` 才能让「更新的版本赢」，但前提是源索引的 `_version` 与双写使用同一版本源，否则 reindex 会拿小版本号去比，可能整批被拒。
5. **忽略 settings**：reindex 不复制 settings/mappings/副本数/分片数；目标索引必须提前按模板建好。

### 8.7 data stream 的重建

data stream 不能像普通索引那样直接切别名到「另一个索引」，它的重建路径不同：

- 改 mapping：更新 index template → `rollover` 出新后备索引，新数据用新 mapping，旧后备索引保持旧 mapping；
- 全量重建：新建一个 data stream（新模板）→ `_reindex` 旧 stream 到新 stream（`op_type=create`）→ 切换读写别名/应用写入目标；
- 旧数据要「改类型」只能重建，不能靠 rollover 改变已有后备索引的 mapping。

### 8.8 实践/追问

- 追问「能不能不双写，直接 reindex + 短暂停写？」——可以，但那是「准零停机」；停写窗口内业务不可写，且 reindex 后仍要追增量。
- 追问「别名切换是原子的吗？」——`_aliases` 的多个 action 在一次集群状态更新中生效，不存在中间态；但客户端缓存/连接池可能短暂看到旧视图。
- 实践：把「重建 runbook」写成可执行脚本：建索引 → 双写开关 → reindex 任务 → 校验 SQL/DSL → 切别名 → 回滚命令，每一步都有负责人和回滚点。

---

## 9. 对账与补偿：count、checksum、抽样与删除同步

### 9.1 为什么必须对账

即使 CDC + 幂等 + 版本都做对了，仍然会漂移：

- 消费端遇到无法解析的消息，跳过并记日志；
- mapping 把新字段丢弃（`dynamic: false`）或类型不兼容导致整条失败；
- DDL 期间事件格式变化，老消费者解析失败；
- 人工改库、历史数据迁移绕过 CDC；
- 索引重建时增量没追平。

**对账不是「不信任链路」，而是「证明链路仍然正确」的唯一手段。**

### 9.2 对账的四个层次

| 层次 | 做法 | 成本 | 能发现 |
| --- | --- | --- | --- |
| 计数对账 | 按时间桶/租户比 `COUNT(*)` | 低 | 整条丢失、重复 |
| 聚合对账 | 比 `SUM(amount)`、`COUNT(DISTINCT)`、`MIN/MAX(update_time)` | 中 | 字段错、部分丢失、值被截断 |
| 抽样对账 | 按 ID 随机抽样，逐字段比对 | 中 | 字段映射错误、类型转换 |
| 全量对账 | 分页扫描两边，逐条比 hash | 高 | 所有差异，但慢且压集群 |

生产组合：**每日计数 + 聚合；每周抽样；每月低峰全量（或按变更窗口增量全量）**。

### 9.3 差异修复

```text
发现差异（DB 有、ES 无 / ES 有、DB 无 / 两边都有但值不同）
  ├─ DB 有、ES 无或旧 → 按主键回查 DB，index 覆盖（带当前版本）
  ├─ ES 有、DB 无     → delete（带版本墓碑）
  └─ 值不同           → 以 DB 为准覆盖；若 DB 版本更旧，检查是否读到了从库旧值
```

修复必须**幂等、限速、可重入**：同一批差异重复修复不会产生副作用；修复任务要低峰跑，避免把对账变成第二次事故。

**边界**：如果 ES 的版本比 DB 新（例如 DB 回滚/闪回），「以 DB 为准」会覆盖掉 ES 里较新的数据；这时要先确认权威源到底是什么，不能机械覆盖。

### 9.4 删除同步的三种模型

| 模型 | DB 行为 | ES 行为 | 优点 | 坑 |
| --- | --- | --- | --- | --- |
| 物理删除 | `DELETE` 行 | CDC delete → ES delete（带版本） | 干净、省空间 | 删除事件丢失 → 孤儿文档；无法恢复 |
| 逻辑删除 | `UPDATE deleted=1` | 更新 `deleted` 字段，查询过滤 | 可恢复、可审计 | 所有查询必须带过滤；聚合/计数易错；存储膨胀 |
| 软删除 + 延迟物理清理 | 先标记，N 天后真删 | 先过滤，后 delete | 兼顾恢复与合规 | 两阶段状态机；清理任务漏跑会永久残留 |

### 9.5 软删除的五个坑

1. **漏过滤**：商品下架后，某个聚合/推荐查询忘了 `deleted=false`，已删除商品仍然出现；
2. **唯一性**：逻辑删除后重新创建同名记录，DB 唯一索引冲突（需要把删除时间/删除标记纳入唯一键，例如 `deleted_at + name`）；
3. **计数**：`COUNT(*)` 把已删除算进去，报表与搜索对不上；
4. **合规**：软删除的数据仍在 ES 的 `_source` 与倒排里，GDPR「被遗忘权」要求真删；
5. **恢复**：恢复一条软删除记录时，ES 里的文档可能已被物理清理，需要重新回灌。

### 9.6 对账任务设计

- **扫描方式**：MySQL 按主键/更新时间分页（避免深分页）；ES 用 PIT + `search_after` 做一致视图扫描；
- **比较口径**：金额用「分」的整数或字符串，不要用 double 直接比（MySQL `DECIMAL` 与 ES `double` 精度不同，checksum 必然对不上）；
- **时间字段**：统一时区与精度（毫秒 vs 秒），否则全量对账全是「差异」；
- **差异落库**：记录 `id`、差异类型、两边版本、修复状态，形成可追踪工单；
- **指标**：差异率、修复成功率、对账耗时；差异率突增往往意味着上游链路刚变更。

### 9.7 实践/追问

- 追问「为什么不直接用 `CHECKSUM TABLE` 和 ES 的 checksum 比？」——两者算法、字段范围、类型精度都不同，不可比；要比就比业务口径的聚合（`SUM`/`COUNT`/`MAX`）。
- 追问「对账发现 ES 多了一条怎么办？」——先确认 DB 是否真的没有（可能读到了从库/分片路由错），再删除；不要直接按「ES 多」处理。
- 实践：把「对账差异」接入发布门禁：重建/大版本升级后，差异未收敛不允许切流。

---

## 10. 常见故障：字段漂移、部分失败、积压、429 与 reindex 风暴

### 10.1 字段类型漂移

**结论**：ES 的 mapping 是「第一次见到字段时定型」，之后同名字段必须兼容；不兼容的文档会被拒绝（或静默丢弃），而**错误往往在几天后的一次查询才暴露**。

| `dynamic` | 新字段 | 类型冲突 | 典型后果 |
| --- | --- | --- | --- |
| `true`（默认） | 自动加 mapping，类型靠猜 | 拒绝该文档（`mapper_parsing_exception`） | 第一条是 `"123"` → `text`，后面数字变成字符串；日期格式猜错 |
| `false` | 不加 mapping，但保留 `_source` | 不报错，字段不可搜 | 「字段明明在，却搜不到」；补 mapping 必须 reindex |
| `strict` | 拒绝未知字段 | 拒绝 | 核心索引推荐；上游加字段必须同步发版 |
| `runtime` | 不建索引，查询时从 `_source` 算 | 不报错 | 查询慢；字符串默认 `keyword` 而非 `text` |

**修复**：核心实体（订单、商品、用户）用显式 mapping + `dynamic: strict`；半结构化数据用 `flattened` 或 `dynamic: false`；发现类型错了只能新索引 + reindex。不要指望 `coerce`/`ignore_malformed` 兜底——它们会让错误数据静默通过。mapping 与分析器的完整规则见 [mapping、分析与中文分词](mapping-analysis-and-chinese.md)。

### 10.2 `_source` 缺失

- `_source.enabled: false` 后，`_reindex`、`_update`、`_update_by_query` 都拿不到原文，**索引不可重建**；
- 9.0 起可用 `synthetic` source 从 doc_values 重建，但数组结构会被规整、部分字段丢失，且依赖订阅；
- 9.2 起 `dense_vector` 等向量字段默认不写磁盘上的 `_source`（`index.mapping.exclude_source_vectors: true`），但 **reindex/update/recovery 会自动 rehydrate，不会丢向量**；丢的是原始 double 精度（索引内部为 float32），需要时建索引时关闭该设置或从上游重灌。

**实践**：除非字段是纯指标且上游可重放，否则保留 `_source`；重建是最后的退路，退路不能提前拆掉。

### 10.3 bulk 部分失败

`_bulk` 的 HTTP 200 只代表「请求被处理」，每条 item 有自己的 `status`/`error`：

| 错误 | 是否重试 | 处理 |
| --- | --- | --- |
| `mapper_parsing_exception` | 否 | 数据/mapping 问题，进死信并告警 |
| `version_conflict_engine_exception` | 否（旧事件） | 丢弃或记录；不要重试旧版本 |
| `es_rejected_execution_exception` (429) | 是（退避） | 降并发、指数退避 + 抖动 |
| `circuit_breaking_exception` | 是（降载） | 降批量、加内存/扩容 |
| `document_missing_exception` | 视业务 | update 目标不存在；改用 upsert |

**实践**：按 `items[].error.type` 分类重试，不要整批重发；整批重发会把已成功的条目再写一遍，浪费带宽并制造版本冲突。

### 10.4 CDC 延迟与积压

| 症状 | 可能原因 | 处理 |
| --- | --- | --- |
| 位点差持续增大 | 消费能力不足、下游 ES 慢、映射服务阻塞 | 扩分区/消费者、批量、限流下游、加索引资源 |
| 位点突然失效 | binlog 被清理、主库切换 | 重新全量 + 新位点；检查 `binlog_expire_logs_seconds` |
| 事件解析失败 | DDL 变更、字符集、大字段 | 升级 CDC 版本、加兼容解析、死信队列 |
| 同一文档反复冲突 | 多表映射同一文档、版本源不一致 | 统一版本源；按文档 ID 聚合后再写 |

### 10.5 写入拒绝（429）与背压

**结论**：429 不是「ES 坏了」，而是**有界队列/内存压力在拒绝新工作**。继续加并发或无限重试，会把过载变成雪崩。

9.x 的两层背压：

- **线程池队列**：`write`/`write_coordination` 池队列满 → `EsRejectedExecutionException` → HTTP 429；
- **indexing pressure**：`indexing_pressure.memory.limit` 默认 **10% 堆**；协调/主分片阶段的未完成字节超过上限就拒绝新请求，副本阶段阈值是 **1.5 倍**上限。

正确处理：

```text
收到 429
  ├─ 降低并发（先砍半）
  ├─ 指数退避 + 随机抖动（不要固定 1s 重试）
  ├─ 减小 bulk 体积/条数
  ├─ 检查 indexing_pressure / thread_pool 拒绝指标
  └─ 仍不降 → 扩容或把非核心流量降级
```

### 10.6 reindex 打爆集群

- `slices: auto` + 不限速 → 目标集群 bulk 队列满、429、搜索延迟飙升；
- 源集群被大量 scroll/PIT 请求拖慢；
- 大段合并与 reindex 写入叠加，磁盘 IO 打满。

**实践**：`requests_per_second` 从低到高试；`slices` 不超过目标分片数；低峰执行；先 `max_docs: 1000` 验证；全程看 429 与搜索 P99。

### 10.7 其它高频故障

| 故障 | 根因 | 修复 |
| --- | --- | --- |
| mapping 爆炸（字段数超 1000） | 动态字段无限增长 | `dynamic: strict/false`、`flattened`、按租户拆索引 |
| routing 不一致 | 写入/查询用了不同 routing | 统一 routing 规则；重建 |
| 别名写错 | 多索引别名未设 `is_write_index` | 显式指定写索引；发布前校验 |
| 删除后复活 | 旧更新晚于删除、超过 `gc_deletes` | 删除带 external version；调大 `gc_deletes`；逻辑删除 |
| 重建后老数据搜不到 | 只改了 mapping 没 reindex | 新索引 + reindex + 切别名 |

---

## 11. 版本相关：remote reindex、CCR、data stream 与 9.x 背压

### 11.1 `_reindex` from remote

跨集群搬运数据时，源集群通过 `source.remote` 指定：

```json
POST _reindex?wait_for_completion=false
{
  "source": {
    "remote": {
      "host": "https://source-es:9200",
      "username": "reindexer",
      "password": "..."
    },
    "index": "orders_v1"
  },
  "dest": { "index": "orders_v2" }
}
```

要点：

- 目标集群必须把源主机加入 **`reindex.remote.whitelist`**（节点设置），否则请求被拒绝；
- **远程 reindex 不支持手动/自动切片**（`slices` 无效），大索引只能单任务慢慢跑；
- 源端用户至少需要 `monitor` 集群权限 + 源索引 `read`；
- 版本兼容：从很老的集群（< 7.10）reindex 才走 scroll；9.5 本地/新远程用 PIT；
- 跨网络要注意 TLS、超时、带宽与限速；不要在生产高峰跨机房拉全量。

### 11.2 CCR：复制索引，不替代同步

**结论**：CCR（cross-cluster replication）是**集群间的索引级复制**，leader 索引接收写，follower 索引只读地拉取变更。它解决「异地容灾/就近读」，不解决「MySQL → ES 的业务映射」。

| 维度 | CCR | MySQL → ES 同步 |
| --- | --- | --- |
| 复制对象 | ES 索引（Lucene 段/操作） | 数据库行/事件 |
| 业务转换 | 无（原样复制） | 映射、join、枚举、裁剪 |
| 写方向 | 只能写 leader，follower 只读 | 写 MySQL，ES 派生 |
| 版本要求 | 本地集群版本 ≥ 远程（含 patch） | 取决于 CDC 工具 |
| 许可 | **Platinum 级订阅功能**（官方博客口径） | 取决于工具 |
| 故障切换 | 手动 pause/unfollow/reopen | 重新对齐位点 |

**边界**：CCR 的 follower 不能直接改 mapping/alias（跟随 leader）；删除 leader 索引不会删除 follower；它不能把「订单表 + 明细表」拼成一条宽文档——那是映射层的活。

### 11.3 data stream 对同步的影响

data stream 是「只追加」的时间序列抽象，写入约束直接影响同步设计：

- **只支持 `create`**：`PUT /<stream>/_doc/<id>` 不允许，必须用 `PUT /<stream>/_create/<id>` 或 bulk 的 `create`；重复 `create` 返回 409，可作为幂等信号；
- **不能按 ID 原地更新**：要更新只能定位到具体后备索引，并用 `if_seq_no` + `if_primary_term`；
- **rollover**：写入总落在当前写索引；旧后备索引只读，迟到数据不会写回旧索引；
- **mapping 变更**：更新模板 + rollover，新后备索引生效；旧索引的 mapping 不变；
- **ILM 删除**：按时间滚动的索引会被策略删除，同步端不要假设「文档永远在」。

**同步策略**：日志/事件类数据用 data stream + `create`；实体类数据（需要更新/删除）用普通索引 + `_id` + `index`，不要硬套 data stream。

### 11.4 9.x 的写入拒绝与背压

| 机制 | 默认/行为 | 对同步链路的影响 |
| --- | --- | --- |
| `indexing_pressure.memory.limit` | 10% 堆；副本阶段 1.5 倍 | 大批量同步会先触发拒绝，必须限速 |
| `write` 线程池 | 有界队列，满则 429 | 消费端要能识别 429 并退避 |
| `write_coordination`（9.1+） | bulk 协调独立池，队列 10000 | 协调层不再和写操作抢同一队列 |
| `wait_for_active_shards` | 默认 1 | 副本缺失时写入仍可能成功，`_shards.failed` 要监控 |

### 11.5 9.5 的 reindex 细节

- 本地 reindex 用 **PIT** 做一致视图，`scroll` 参数仅对 < 7.10 的远程源有效；
- 任务类在 9.5 更名为 **`BulkByPaginatedSearchTask`**（9.0~9.4 叫 `BulkByScrollTask`）；如果你按老类名查源码/日志，会找不到；
- reindex 仍不复制 settings/mappings，目标必须预建；
- `slices: auto` 的上限与分片数相关，远程源不支持切片。

### 11.6 升级与重建

- 9.0 起 Lucene 10 / JDK 21，分析器行为可能变化（例如 Snowball 词干算法升级），官方迁移文档明确要求相关索引 reindex；
- 升级前用 `_analyze` 对比新旧版本的 token；不一致就必须重建；
- 升级后先跑对账，再切流量；不要假设「版本升级不影响已有索引」。

---

## 12. 高频追问集

**Q1：为什么不能让 ES 做订单主库？**
没有跨文档事务、近实时而非实时、更新是 delete+add、无 join/唯一约束、分片间无全局顺序。订单需要「多条记录一起成功 + 唯一 + 写后立刻读」，这些 ES 都给不了。

**Q2：同步双写先写 DB 还是先写 ES？**
先 DB。先 ES 会在 DB 回滚时留下幽灵文档；先 DB 最坏是漏索引，可以重试/对账补。但两者都不是原子，真正可靠要 outbox 或 CDC。

**Q3：outbox 解决什么问题？**
把「业务写 + 事件发」放进同一个本地事务，消除「业务成功但事件没发」的窗口； relay 至少一次投递，消费端用 `_id` + 版本幂等。代价是 outbox 表膨胀、relay 运维、只能覆盖走这段代码的写。

**Q4：CDC 位点什么时候提交？**
ES 写成功之后。先提交位点再写 ES 会丢数据；先写 ES 再提交会重复，但重复可以用幂等消化。所以 CDC 是 at-least-once。

**Q5：全量快照和增量怎么衔接？**
快照必须对应一个确定的 binlog 位点（`--source-data`/Debezium snapshot/ Flink checkpoint），快照期间的变更要么包含在快照里、要么从该位点重放；同一主键的写入必须串行，否则旧值可能覆盖新值。

**Q6：如何保证同一文档的更新顺序？**
消息 key 用 `_id`/routing，保证同一文档进同一分区串行消费；多表映射同一文档时统一版本源；最终兜底是 external version。

**Q7：重复消息怎么处理？**
`_id` = 业务主键 + `index` 覆盖写；有顺序要求时带 `version_type=external`，重复/旧版本被 409 拒绝。不要用自动 ID。

**Q8：`external` 和 `external_gte` 怎么选？**
默认 `external`（严格大于）；`external_gte` 只用于「同版本允许覆盖」的特殊场景，官方明确警告误用可能丢数据。

**Q9：删除为什么要墓碑？**
删除保留版本文档一段时间（`index.gc_deletes` 默认 60s），用于拦住「删除后迟到的旧更新」；超过窗口旧版本可能复活文档。删除事件应带 external version，或改用逻辑删除。

**Q10：什么时候自定义 routing？**
需要「同一实体的多条文档同分片」（父子文档、订单+明细）或「按租户查询只打一个分片」时。代价是热点与倾斜；routing 一旦写入不可改。

**Q11：写后立刻搜不到怎么办？**
先分清是 refresh 还是同步链路延迟。直写 ES 可用 `refresh=wait_for`；CDC 链路要等同步水位（checkpoint ≥ 提交位点），或详情页按 ID 查 DB，列表页前端乐观展示。

**Q12：零停机重建的步骤？**
建新索引 → 双写 → reindex 存量（限速/切片）→ 校验 count/聚合/抽样 → `_aliases` 原子切读 → 观察后停旧写。回滚要补「切换后写入新索引的增量」。

**Q13：`_reindex` 的关键参数？**
`slices`（默认 1，`auto` 按分片）、`requests_per_second`（默认 -1，生产必须限速）、`conflicts`（默认 abort）、`version_type`（双写用 external）、`wait_for_completion=false` + Task API。远程 reindex 不支持切片。

**Q14：对账怎么做？**
计数 → 聚合 checksum → 抽样 → 全量，按成本递进；金额用整数/字符串避免 double 精度；差异按「DB 有 ES 无 / ES 有 DB 无 / 值不同」分类修复；删除用墓碑或逻辑删除。

**Q15：字段类型漂移怎么防？**
核心索引显式 mapping + `dynamic: strict`；半结构化用 `flattened`/`dynamic: false`；DDL 与 mapping 变更同批评审；类型错了只能新索引 + reindex。

**Q16：429 怎么处理？**
识别为背压：降并发、减小 bulk、指数退避 + 抖动；看 `thread_pool.write.rejected` 与 indexing pressure；不要无限重试，必要时扩容/降级非核心流量。

**Q17：data stream 能同步可更新的实体吗？**
不适合。data stream 只支持 `create`，不能按 ID 原地更新；实体用普通索引 + `_id` + `index`，日志/事件才用 data stream。

**Q18：CCR 能替代 MySQL → ES 同步吗？**
不能。CCR 只复制 ES 索引，不做业务映射；它解决异地容灾/就近读，且是 Platinum 功能。MySQL → ES 仍要 CDC/outbox + 映射层。

**Q19：同步延迟怎么监控？**
端到端看「文档年龄」（`now - source_updated_at`），分段看 binlog 位点差、MQ lag、bulk 429、refresh 耗时；用 P99 而不是平均值，并对差异率设告警。

**Q20：ES 重建时 `_source` 关了会怎样？**
reindex/update 都读不到原文，索引不可重建；9.2 起向量字段默认不进磁盘 `_source`，但 reindex/update/recovery 会自动 rehydrate，不会丢向量，跨集群场景建议实测精度与 rehydrate 行为。保留 `_source` 是给未来留退路。

---

## 13. 参考资料与源码锚点

官方文档（默认值以 2026-11 的 9.x 文档为准）：

- Reindex API（`slices=1`、`requests_per_second=-1`、`conflicts=abort`、远程不支持切片、9.5 用 PIT）：<https://www.elastic.co/docs/api/doc/elasticsearch/operation/operation-reindex>
- Index API（`version`/`version_type` 语义、`external_gte` 警告）：<https://www.elastic.co/docs/api/doc/elasticsearch/operation/operation-create>
- Index settings（`index.gc_deletes` 默认 60s、`refresh_interval` 1s）：<https://www.elastic.co/docs/reference/elasticsearch/index-settings/index-modules>
- Indexing pressure（`indexing_pressure.memory.limit` 默认 10% 堆、副本 1.5 倍）：<https://www.elastic.co/docs/reference/elasticsearch/configuration-reference/indexing-pressure-settings>
- Data stream 写入约束（只支持 `create`、按 ID 更新需定位后备索引）：<https://www.elastic.co/docs/manage-data/data-store/data-streams/use-data-stream>
- Cross-cluster replication（leader/follower、只读、版本要求）：<https://www.elastic.co/docs/deploy-manage/tools/cross-cluster-replication>
- CCR Platinum 许可（官方博客口径）：<https://www.elastic.co/blog/follow-the-leader-an-introduction-to-cross-cluster-replication-in-elasticsearch>
- Bulk API 与部分失败：<https://www.elastic.co/docs/api/doc/elasticsearch/operation/operation-bulk>
- 近实时搜索（refresh 1s、search idle 30s）：<https://www.elastic.co/docs/manage-data/data-store/near-real-time-search>
- MySQL binlog/GTID：<https://dev.mysql.com/doc/refman/8.4/en/replication-gtids.html>、<https://dev.mysql.com/doc/refman/8.4/en/binary-log.html>
- Debezium 文档（snapshot、schema history、at-least-once）：<https://debezium.io/documentation/>
- Flink CDC 文档（增量快照、checkpoint）：<https://nightlies.apache.org/flink/flink-cdc-docs-stable/>
- Canal（阿里开源，MySQL binlog 订阅）：<https://github.com/alibaba/canal>
- Logstash JDBC input（`sql_last_value`、`schedule`）：<https://www.elastic.co/docs/reference/logstash/plugins/plugins-inputs-jdbc>

源码锚点（elastic/elasticsearch `9.5` 分支，2026-11 核实）：

| 锚点 | 9.5 路径 | 本文用途 |
| --- | --- | --- |
| `VersionType` | `server/src/main/java/org/elasticsearch/index/VersionType.java` | `INTERNAL`/`EXTERNAL`/`EXTERNAL_GTE` 的版本比较语义 |
| `TransportBulkAction` | `server/src/main/java/org/elasticsearch/action/bulk/TransportBulkAction.java` | bulk 入口；9.x 分片路由在 `BulkOperation` |
| `ReindexAction` | `server/src/main/java/org/elasticsearch/index/reindex/ReindexAction.java` | action type `indices:data/write/reindex`；9.5 的 reindex 包中无同名 `TransportReindexAction` 文件 |
| `ReindexRequest` | `server/src/main/java/org/elasticsearch/index/reindex/ReindexRequest.java` | `slices`、`remote`、`version_type` 的请求解析 |
| `BulkByPaginatedSearchTask` | `server/src/main/java/org/elasticsearch/index/reindex/BulkByPaginatedSearchTask.java` | 9.5 的切片/限速任务；9.0~9.4 对应 `BulkByScrollTask` |
| `TransportAddIndexBlockAction` | `server/src/main/java/org/elasticsearch/action/admin/indices/readonly/TransportAddIndexBlockAction.java` | `_block` API（write/read_only） |
| `AliasMetadata` | `server/src/main/java/org/elasticsearch/cluster/metadata/AliasMetadata.java` | 别名与 `is_write_index` 的集群状态元数据 |

口径说明：

- `TransportReindexAction` 在 9.5 源码树的 `org.elasticsearch.index.reindex` 包中未找到同名文件（8.19~9.4 也未在该路径命中）；reindex 的 action type 由 `ReindexAction` 定义，任务实现为 `BulkByPaginatedSearchTask`（9.5）/`BulkByScrollTask`（9.4 及以前）。引用源码时以实际分支为准，不要照搬老博客的类名。
- Canal/Debezium/Flink CDC 只描述产品能力（快照、位点、schema history、增量快照），不引用其内部类；具体配置以对应版本文档为准。
- 「端到端延迟」为链路各段的量级描述，不是官方 SLA；生产 SLO 必须用真实链路压测与监控校准。

---

## 附：一页速记

1. **定位**：ES 是检索副本，不是 source of truth；无跨文档事务、近实时、更新 delete+add、无 join/唯一约束，所以订单主库必须留在 MySQL。
2. **方案**：同步双写最实时但最脆；outbox 用本地事务保证事件不丢；CDC 捕获所有写入口与删除；定时全量只适合维表与对账。生产形态是「CDC 主线 + 对账 + 重建兜底」。
3. **双写**：先 DB 后 ES；`@Transactional` 包不住 ES；提交后用 afterCommit/outbox；失败三层补偿（同步重试 → 异步队列 → 对账）。
4. **CDC**：先写 ES 再提交位点；快照必须对应确定位点；消息 key 用 `_id` 保序；at-least-once 靠幂等消化；DDL 与 mapping 同批评审。
5. **幂等**：业务主键做 `_id` + `index`；乱序用 `version_type=external`（严格大于）；读改写用 `if_seq_no`+`if_primary_term`；删除墓碑默认保留 60s（`index.gc_deletes`）。
6. **路由**：同一文档必须同 `_id`/routing；自定义 routing 换查询局部性，代价是热点与倾斜；routing 写入后不可改。
7. **窗口**：可见延迟 = CDC + 队列 + 转换 + bulk + refresh（1s）+ 副本 refresh；读己之写用「同步水位」或按 ID 查 DB，不要盲目重试。
8. **重建**：别名 + 新索引 + 双写 + reindex + 校验 + 原子切别名；`slices` 默认 1、`requests_per_second` 默认 -1 必须限速、`conflicts` 默认 abort；远程 reindex 不支持切片。
9. **对账**：count → 聚合 → 抽样 → 全量；金额用整数/字符串；删除分清物理/逻辑/墓碑；软删除的坑在「漏过滤」。
10. **故障**：字段类型第一次定型、`dynamic: false` 静默丢字段、bulk 200 也可能部分失败、429 是背压不是故障、reindex 不限速会打爆集群。
11. **版本**：9.5 reindex 用 PIT；`BulkByScrollTask` 在 9.5 更名 `BulkByPaginatedSearchTask`；CCR 是 Platinum 的索引复制，不替代业务同步；data stream 只支持 create。
12. **一句话**：同步与一致性的全部功夫，最终都落在三个可回答的问题上——**这条数据丢了怎么发现、重复/乱序怎么不被覆盖、以及你拿什么证明它已经对齐。**

> 最后提醒：任何「最终一致」的方案，如果说不清**收敛窗口、收敛机制、验证手段**这三件事，它就只是「暂时没出事」。

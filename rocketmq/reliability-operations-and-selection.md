# RocketMQ 高可用、运维治理与选型

> 一句话概括：RocketMQ 的"高可用"从来不是某个开关，而是 **主备形态（主从 / DLedger / Controller）→ 刷盘与复制组合 → 消费位点提交时机** 三层选择叠加出来的结果；运维治理的本质，是在"切换时丢多少、平时花多少、出事后怎么查"之间做一次可解释的取舍。

预计阅读时间：大约 90 分钟

所属主题：[RocketMQ 常见面试题总结](summary.md)

版本基线：Apache RocketMQ **5.5.x**（最新 5.5.1，2026-08-20；5.5.0 2026-04-10、5.4.0 2025-12-24、5.3.4 2025-11-26、5.3.0 2024-07-10、5.0.0 2022-09）。版本归属与发布时间以官方 release notes / 下载页为准；Controller、Broker 的默认值对照官方部署文档与 GitHub tag `rocketmq-all-5.5.1` 的 `ControllerConfig`、`ConsumerProgressSubCommand`、`BrokerConfig`、`MessageStoreConfig`、`SendMessageProcessor` 源码核实；无法逐字核实的项在文末「未核实项」列明。

---

## 0. 阅读路线

### 0.1 四类读者的关注点

| 读者 | 建议章节 | 读完应该能回答 |
| --- | --- | --- |
| 初级（刚接业务） | 1.1、2.4、4.1、7.4、第 12 章前 5 题 | 消息可能在哪丢、堆积怎么看、报错先查什么 |
| 中级（日常开发/值班） | 1、2、3、4、5.1、6.1、7 全部 | 配置组合怎么选、重复怎么兜、积压怎么处理 |
| 高级（面试/架构） | 1.2~1.5、2.2、2.4、5.2~5.3、8.1、9、10 | 三种主备的代价差异、Controller 默认配置的丢数据窗口、升级路径 |
| 选型/技术负责人 | 1.4、10、11，重点看每节「边界与代价」 | 什么场景不该用 RocketMQ、双栈成本怎么算 |

### 0.2 目录

1. 高可用架构：三种主备形态与切换代价
2. 可靠性三段：生产端、Broker 端、消费端
3. 消息幂等与去重
4. 消息堆积：观测、归因、处置
5. 容量与性能：量级、账本、压测
6. 监控与告警
7. 常见故障与排查
8. 运维实践：升级、规划、权限、容灾
9. 5.x 生态与新特性
10. 选型：RocketMQ vs Kafka vs RabbitMQ vs Pulsar
11. 版本演进表（4.9 → 5.5）
12. 高频追问集（15 题）
13. 参考资料
附：一页速记

### 0.3 先建立坐标系：一条消息的"宣布成功"时刻

**结论**：和 Kafka 一样，RocketMQ 的可靠性问题全部来自"宣布成功早于真正安全"。区别只在**宣布成功的粒度**：Kafka 以分区 HW 为单位，RocketMQ 以单条 `PutMessageStatus` / `SendStatus` 为单位。

```mermaid
flowchart LR
    A["业务 send()"] --> B["Producer：重试 + 故障规避"]
    B --> C["Broker 追加 CommitLog<br/>（mmap 页缓存）"]
    C --> D{"flushDiskType"}
    D -->|ASYNC_FLUSH| E["页缓存即认为写入"]
    D -->|SYNC_FLUSH| F["GroupCommit fsync 后返回"]
    C --> G{"brokerRole"}
    G -->|ASYNC_MASTER| H["master 本地完成即 ack"]
    G -->|SYNC_MASTER| I["等 slave 复制 ack"]
    C --> J["DispatchService 建 ConsumeQueue"]
    J --> K["Consumer 拉取"]
    K --> L["业务处理"]
    L --> M["提交消费位点"]
```

三个"宣布成功"的位置对应三章：**生产端收到 `SEND_OK`**、**Broker 返回 `PutMessageStatus.PUT_OK`**、**消费端位点被持久化**。任何一处提前，后面的"安全"都是假的。整体组件与请求流转见 [架构与消息流转](architecture-and-message-flow.md)；CommitLog / ConsumeQueue 的文件布局与 dispatch 细节见 [存储引擎专题](storage-engine-commitlog-and-consumequeue.md)，发送链路见 [生产者专题](producer-and-message-sending.md)。

---

## 1. 高可用架构：三种主备形态

### 1.1 主从模式：RocketMQ 最原始的 HA

**结论**：一组 `brokerName` 相同的 Broker 构成主备组，`brokerId=0` 是 Master、`>0` 是 Slave（通常 `1`）。Master 承担读写，Slave 主动连上 Master 后**持续读取 Master 推来的 CommitLog** 并回报 ack 偏移。默认 `brokerRole=ASYNC_MASTER`、`flushDiskType=ASYNC_FLUSH`——**开箱配置既不同步刷盘也不同步复制**。

| 配置 | 默认值（4.x/5.x 官方配置表） | 含义 |
| --- | --- | --- |
| `brokerId` | `0` | 0 为主，大于 0 为从 |
| `brokerRole` | `ASYNC_MASTER` | 可选 `SYNC_MASTER` / `SLAVE` |
| `flushDiskType` | `ASYNC_FLUSH` | 可选 `SYNC_FLUSH` |
| `defaultTopicQueueNums` | `8` | 新建 Topic 每 Broker 的写队列数 |
| `sendMessageThreadPoolNums` | `min(availableProcessors, 4)` | 发送线程池（DLedger 官方部署建议调到 CPU 核数） |

**机制**（源码位置：`HAService` / `HAConnection` / `DefaultMessageStore`）：

- Master 启动 `HAService` 监听 slave 连接，Slave 主动连上来后，Master 把新写入的 CommitLog 通过 `HAConnection` 推给 Slave；Slave 写本地 CommitLog 后回报 ack 偏移。
- `SYNC_MASTER` 下，`CommitLog#handleDiskFlushAndHA` 会等 Slave 的 ack 到达（受 `syncFlushTimeout` 约束，默认 5s）才返回成功；`ASYNC_MASTER` 不等。
- Slave 只读：不处理写入、不跑定时消息投递、不跑事务回查等"只有 Master 做"的服务；消费端默认从 Master 拉，Master 繁忙时可配置从 Slave 拉。

**边界与代价**：

- **没有自动切换**。Master 挂掉后，Slave 仍可被消费（存量消息不丢服务），但**不能写入**；定时/延时消息、事务消息回查会停摆，直到人工把 Slave 提为 Master。
- 异步复制下，Master 整机故障会丢掉"已 ack 但未复制到 Slave"的尾部消息；同步复制下可用性换可靠性：Slave 慢或挂，Master 的发送 RT 直接抬升甚至超时。
- `enableSlaveActingMaster=true`（RIP-32，5.0 起）可以让 Slave 在 Master 故障时**接管读与部分消费管理**，缓解"只能读不能写"的尴尬，但它不是选主，写入仍然要等人工恢复 Master。

**实践/追问**：面试问"RocketMQ 主从能自动切换吗"——4.x 主从**不能**；5.x 要靠 Controller 模式或 DLedger 模式。追问"主从同步复制性能损失多少"——官方部署文档对"同步双写"给的口径是**性能约低 10%**（单条 RT 略高），但这是理想网络下的量级，跨 AZ 会放大；同步刷盘的影响远大于同步复制。

### 1.2 DLedger 模式：把 CommitLog 换成 Raft 日志

**结论**：DLedger 模式用 `DLedgerCommitLog` 替换原生 `CommitLog`，让一组 Broker 变成一个 Raft Group：**至少 3 副本，写入需要多数派（2/3）确认，Leader 自动选举**。它是 4.5.0（2019）引入的方案，在 5.5.1 被**标记弃用**。

配置（注意官方 key 的拼写就是 `dLeger`，少一个 `d`）：

| 配置 | 示例 | 说明 |
| --- | --- | --- |
| `enableDLegerCommitLog` | `true` | 总开关 |
| `dLegerGroup` | `RaftNode00` | Raft Group 名，建议与 `brokerName` 一致 |
| `dLegerPeers` | `n0-10.0.0.1:40911;n1-...;n2-...` | 组内全部节点，三台以上 |
| `dLegerSelfId` | `n0` | 本节点 id，必须在 peers 中 |
| `sendMessageThreadPoolNums` | CPU 核数 | 官方部署建议 |

**机制**：

- `DLedgerCommitLog` 内部持有一个 `DLedgerServer`，append 时不是直接写本地文件，而是走 Raft：Leader 把 entry 发给 Follower，**多数派持久化后 commit**，再应用到状态机（也就是真正落成本地日志），最后才 dispatch 出 ConsumeQueue。
- Leader 由 Raft 选举产生；Leader 挂掉后，剩余多数派在秒级内选出新 Leader（官方快速部署文档的验证方式是 kill Leader 后等 10s 再看 `clusterList`）。
- Broker 的 `brokerId` 由 DLedger 角色决定（Leader 为 0），不再手工配 `brokerRole`。

**边界与代价**：

- **成本翻倍起**：至少 3 副本，存储 ×3；跨 3 个故障域才有意义，小团队容易部署成"3 台在同一机架"，等于没做。
- **写延迟由多数派决定**：一次写入要等最慢的那个多数派节点，P99 比主从异步复制差；批量/大消息场景更明显。
- **不能用 RocketMQ 原生 HA 的积累**：官方 Controller 设计文档明确指出，Raft 模式"无法利用 RocketMQ 原生存储能力"，且 Broker 组内副本数必须 ≥3、ack 必须走多数派——这正是后来要做 Controller 模式的动机。
- **5.5.1 起被弃用**（issue #10641，"deprecate legacy Broker DLedger mode"）。release notes 没有给移除时间表，但新部署不应再选它；存量集群要规划迁移到 Controller 模式。

**实践/追问**：追问"DLedger 和 Controller 都有 DLedger，是一回事吗"——不是。DLedger 模式里 DLedger 是**数据面的 CommitLog**；Controller 模式里 DLedger 只是**控制面的元数据 Raft**，数据面仍是原生 CommitLog + HA 复制。这是最高频的混淆点。

### 1.3 Controller 模式：5.x 推荐的主备自动切换

**结论**：Controller 模式（RIP-44，5.0.0 引入）在 Broker 之外增加一个 **Controller 集群**，负责维护每个 Broker 组的 `SyncStateSet` 并**主动发起选主**；Broker 不再自己决定谁是 Master，而是向 Controller 注册、心跳、接受角色变更。数据复制仍走 RocketMQ 原生 HA，因此不需要 3 副本起步，也可以按需在"同步/异步"之间调。

**部署形态（官方部署文档）**：

| 形态 | 做法 | 适用 |
| --- | --- | --- |
| 独立部署 | `nohup sh bin/mqcontroller -c controller.conf &` | 生产推荐，Controller 与 NameServer 解耦 |
| 内嵌 NameServer | NameServer 配置 `enableControllerInNamesrv=true` + Controller 配置 | 小集群、少一套进程；NameServer 仍对外表现为无状态 |
| Controller 副本数 | **3 副本及以上**（Raft 多数派）；单副本也能完成 Failover，但 Controller 挂掉后失去切换能力 | 生产必须 3 副本、跨故障域 |

Controller 自身的一致性由 **DLedger** 保证（`controllerType` 默认 `"DLedger"`；5.2.0 的 RIP-67 增加了 `"jRaft"` 实现，可用 `controllerType=jRaft` 切换）。**这里的 DLedger 只复制"谁是 Master、SyncStateSet 是谁"这类元数据，不复制消息。**

Broker 侧配置（官方文档默认值，逐一核对）：

| 配置 | 默认值 | 作用 |
| --- | --- | --- |
| `enableControllerMode` | `false` | 总开关，`true` 才进入自动切换模式 |
| `controllerAddr` | 无（必填） | 多个 Controller 用 `;` 分隔 |
| `syncBrokerMetadataPeriod` | `5000` ms | 向 Controller 同步副本信息 |
| `checkSyncStateSetPeriod` | `5000` ms | 检查并可能收缩 SyncStateSet |
| `syncControllerMetadataPeriod` | `10000` ms | 获取 Active Controller 地址 |
| `haMaxTimeSlaveNotCatchup` | `15000` ms | Slave 落后超过该时长被移出 SyncStateSet |
| `allAckInSyncStateSet` | `false` | `true` 时需 SyncStateSet 全部副本确认才成功 |
| `inSyncReplicas` | `1` | 需保持同步的副本数（`allAck...=true` 时失效） |
| `minInSyncReplicas` | `1` | SyncStateSet 小于该值时直接拒写 |
| `asyncLearner` | `false` | `true` 则只异步复制、不进入 SyncStateSet、不参选 |
| `storePathEpochFile` | store 目录下 | epoch 文件，**不可删** |

Controller 侧（`ControllerConfig` 源码）：`controllerType=DLedger`、`scanNotActiveBrokerInterval=5000` ms、`enableElectUncleanMaster=false`、`notifyBrokerRoleChanged=true`、`controllerThreadPoolNums=16`、`electMasterMaxRetryCount=3`。

**机制**（源码锚点：`ControllerManager`、`ReplicasManager`、`AutoSwitchHAService`、`DLedgerController`）：

```mermaid
sequenceDiagram
    participant B as Broker（原 Master）
    participant C as Active Controller
    participant S as Slave（SyncStateSet 成员）
    B->>C: registerBroker（brokerName、地址、epoch）
    B->>C: 周期同步元数据（5s）
    B-->>S: HA 复制 CommitLog
    S->>C: 心跳（带上本副本 maxOffset）
    Note over C: Master 心跳超时（scanNotActiveBrokerInterval=5s）
    C->>C: 从 SyncStateSet 中选 maxOffset 最大者
    C->>S: ChangeBrokerRole → Master（带新 epoch）
    S->>S: AutoSwitchHAService 截断日志到 epoch 边界
    S-->>B: 原 Master 恢复后降级为 Slave 并按 epoch 截断
```

- **SyncStateSet**：Master 周期性判断哪些 Slave"跟得上"（差距小于阈值），把集合同步给 Controller；掉队超过 `haMaxTimeSlaveNotCatchup` 的 Slave 被移出。选主只在 SyncStateSet 内进行，`enableElectUncleanMaster=false` 保证不会选一个明显落后的副本。
- **epoch**：每次角色变更递增，落盘在 `storePathEpochFile`。新 Master 用 epoch 决定"哪些尾部数据是上任 Master 没复制完的"，`AutoSwitchHAService` 在握手阶段截断，避免新旧 Master 日志分叉。epoch 文件丢了，等于切换的安全性失去依据。
- **写入确认**：默认 `allAckInSyncStateSet=false`、`inSyncReplicas=1`——**只保证 Master 自己写完就返回**，Slave 是异步跟。这和主从模式的 `ASYNC_MASTER` 在数据安全上是同一档，只是"挂了能自动换人"。

**边界与代价**：

- **默认配置不保证切换零丢失**。Master 整机故障时，未复制到 Slave 的尾部消息随机器消失；要零丢失必须 `allAckInSyncStateSet=true`（全部 SyncStateSet 确认），代价是任何一个副本抖动/掉队都让写入变慢，SyncStateSet 收缩到不足 `minInSyncReplicas` 时直接拒写。
- **切换是秒级但不是零中断**：Controller 心跳超时 5s + 选主 + Slave 提升 + 客户端路由刷新，业务侧通常感知为秒级发送失败/重试窗口。
- **Controller 自身要 3 副本**：单副本 Controller 挂掉不影响存量收发，但"再挂一台 Broker 就没人切了"。
- **不能和静态主从混部同一组**：Controller 模式下 Broker 不配 `brokerId`/`brokerRole`，由 Controller 分配；迁移要按 Broker 组做蓝绿，不能原地改配置后指望它自己收敛。

**实践/追问**：面试标准答法是"三层说清"——① Controller 是控制面，DLedger 只保证元数据一致；② 数据面还是原生 HA，所以副本数可以 2 也可以 3；③ 默认异步复制，零丢失要显式开 `allAckInSyncStateSet`，这是可用性换可靠性的开关。

### 1.4 三种切换方式的代价对比

| 维度 | 手动切换（主从） | DLedger 模式 | Controller 模式 |
| --- | --- | --- | --- |
| 引入版本 | 一直有 | 4.5.0（2019） | 5.0.0（RIP-44） |
| 副本数要求 | 1 主 1 从即可 | **≥3** | 2 副本即可（3 更稳） |
| 切换触发 | 人工发现 + 改配置重启 | Raft 自动选举 | Controller 检测心跳后主动切换 |
| 切换耗时 | 分钟级（含人工决策） | 秒~十秒级（选举 + 客户端重连） | 秒级（心跳超时 5s + 选主 + 路由刷新） |
| 数据丢失窗口 | 取决于同步/异步复制 | 多数派已 commit 的不丢；未 commit 的丢 | 默认丢未复制尾部；`allAckInSyncStateSet=true` 才零丢失 |
| 写入可用性 | Master 挂即不可写，直到人工恢复 | 多数派存活即可写；少数派分区不可写 | SyncStateSet 内有健康副本即可写 |
| 存储成本 | ×2（可异步） | ×3 起 | ×2 起 |
| 运维复杂度 | 低，但故障时最累人 | 中：Raft 组、端口、日志排查 | 中高：多一套 Controller + epoch 文件 |
| 现状 | 仍可用，适合非核心/小规模 | **5.5.1 起弃用** | 5.x 推荐 |

**一句话记忆**：**手动切换用"人"换成本，DLedger 用"存储 ×3 + 多数派延迟"换一致性，Controller 用"一套控制面"换灵活性**——它把"副本数"和"确认级别"解耦了，这是它取代 DLedger 模式的根本原因。

### 1.5 选型建议

- 新集群、要自动切换：**Controller 模式 + 3 Controller 副本**；核心链路 `allAckInSyncStateSet=true` + `minInSyncReplicas=2`。
- 已有 4.x 主从、暂时不想动：保持主从，但把"Master 故障预案"写成 runbook（谁改配置、改哪几个 key、如何校验 offset），并监控 Master 存活。
- 已在 DLedger 模式：5.5.1 只是弃用不是移除，但要在下一个大版本前迁到 Controller；迁移按 Broker 组蓝绿，别原地改。

---

## 2. 可靠性三段

### 2.1 生产端：`SendStatus` 才是真相

**结论**：`send()` 不抛异常不等于成功，必须看 `SendResult.getSendStatus()`。四个状态里只有 `SEND_OK` 代表"按当前刷盘/复制配置完成了"，其余三个都可能是"消息已在 Master，但没达到你要求的持久化级别"。

| SendStatus | 含义 | 消息在哪 | 业务该怎么做 |
| --- | --- | --- | --- |
| `SEND_OK` | 按配置完成 | Master（同步配置下含 Slave） | 正常继续 |
| `FLUSH_DISK_TIMEOUT` | 已写入 Master，同步刷盘超时（`syncFlushTimeout`，默认 5s） | Master 页缓存 | 视为**不确定**：可能已落盘，重试会重复 |
| `FLUSH_SLAVE_TIMEOUT` | 已写入 Master，同步复制到 Slave 超时 | Master | 同上 |
| `SLAVE_NOT_AVAILABLE` | 配了 `SYNC_MASTER` 但 Slave 不可用 | Master | 同上，且要告警"复制链路已断" |

**机制**：

- 同步发送默认重试 `retryTimesWhenSendFailed=2`（共 3 次尝试），单次超时 `sendMsgTimeout=3000` ms；异步发送另有 `retryTimesWhenSendAsyncFailed`；**单向发送（oneway）不重试、不返回结果**，只适合日志类可丢数据。
- 重试会在不同 Broker 之间做故障规避（`sendLatencyFaultEnable=true` 时按延迟剔除节点），所以**重试天然带来重复**——RocketMQ 没有 Kafka 那种 PID + 序列号的服务端幂等。
- 事务消息把"本地事务"和"发消息"绑在一起：先发**半消息**（对消费者不可见）→ 执行本地事务 → 返回 commit/rollback/unknown → Broker 对 unknown 的消息**回查**生产者的 `checkLocalTransaction`。默认口径（5.5.1 `BrokerConfig`）：超过 `transactionTimeOut`（6s）未决开始回查，最多 `transactionCheckMax=15` 次；回查间隔 `transactionCheckInterval` **源码默认 30s**（官方参数页/云产品文档写 60s，属文档口径）。回查仍未知，消息由 `resolveDiscardMsg` 转存 `TRANS_CHECK_MAXTIME_TOPIC`（不投业务 Topic），需人工或对账介入。

**边界与代价**：

- 重试只覆盖可重试错误（网络、超时、`SYSTEM_BUSY`）；`MESSAGE_ILLEGAL`、`TOPIC_NOT_EXIST`、权限错误重试无意义。
- `FLUSH_DISK_TIMEOUT` 后盲目重试，可能一条消息变两条；正确姿势是**业务幂等**（第 3 章）或落本地消息表后由补偿任务决定。
- 事务消息的回查是"至少一次"：回查接口必须幂等，且要能根据事务 ID 查到本地事务的真实结果；回查次数耗尽后的行为要提前和业务确认（丢 vs 人工介入）。

**实践/追问**：面试问"RocketMQ 怎么保证发送不丢"——答"同步发送 + 检查 `SendStatus` + 失败落库/告警 + 关键链路本地消息表"，再主动补一句"`SEND_OK` 的含金量取决于 `flushDiskType` 与 `brokerRole`，异步刷盘 + 异步复制下它只代表写进了 Master 页缓存"。

### 2.2 Broker 端：刷盘 × 复制，两维四象限

**结论**：Broker 的持久化强度由两个正交配置决定——`flushDiskType`（内存 → 磁盘）和 `brokerRole`/Controller 的确认级别（本机 → 副本）。**只开一个，挡不住另一类故障**。

| 组合 | 配置 | 能挡住 | 挡不住 | 吞吐/延迟 | 适用 |
| --- | --- | --- | --- | --- | --- |
| 异步刷盘 + 异步复制 | 默认 | 单进程崩溃（页缓存还在 OS） | Master 整机掉电、磁盘坏、Slave 未跟上就切换 | 最高，ms 级 | 日志、监控、可容忍极小丢失 |
| 同步刷盘 + 异步复制 | `SYNC_FLUSH` + `ASYNC_MASTER` | 进程崩溃、OS 崩溃但磁盘还在 | Master 整机消失且 Slave 未复制 | 明显下降（fsync 次数决定） | 单机持久化要求高、但能接受切换丢尾部 |
| 异步刷盘 + 同步复制 | `ASYNC_FLUSH` + `SYNC_MASTER` | Master 整机故障（数据在 Slave 页缓存） | 两台同时掉电 | 约低 10%（官方口径），跨 AZ 更高 | 多副本容灾、单机掉电可接受 |
| 同步刷盘 + 同步复制 | `SYNC_FLUSH` + `SYNC_MASTER` | 单机故障 + 单机掉电 | 全组同时掉电、磁盘静默损坏 | 最低 | 金融级核心、量不大 |
| DLedger 多数派 | `enableDLegerCommitLog=true` | 少数派故障、Leader 挂 | 多数派同时掉电；未 commit 的尾部 | 中低（多数派 RT） | 4.x 时代方案，5.5.1 弃用 |
| Controller + 全确认 | `allAckInSyncStateSet=true` | Master 故障（确认过的消息在全部 SyncStateSet） | SyncStateSet 全部同时掉电 | 中（等最慢副本） | 5.x 推荐的核心链路 |

**机制细节**：

- **刷盘**：`ASYNC_FLUSH` 由 `FlushRealTimeService` 周期性刷（默认 500ms 量级），写入即返回；`SYNC_FLUSH` 由 `GroupCommitService` 每 10ms 唤醒一批，等 `FileChannel.force` 完成再唤醒等待的发送线程。`transientStorePoolEnable=true` 会先用堆外写缓冲再刷盘，只对异步刷盘有意义，进程崩溃会丢写缓冲里的数据。
- **PageCache 是瓶颈也是缓冲**：CommitLog 用 mmap 写，正常路径是"写页缓存 → 后台刷盘"。当脏页比例过高、内核回写跟不上时，写入会卡在 page cache 上；Broker 用 `osPageCacheBusyTimeOutMills`（默认 1000ms）判定"页缓存繁忙"，超过就返回 `OS_PAGE_CACHE_BUSY`（5.3 起映射为 `SYSTEM_BUSY`，让客户端快速失败而不是无限堆请求）。
- **复制**：`SYNC_MASTER` 等 Slave ack；Slave 落后太多会触发"复制跟不上"的告警，但不会自动降级（除非配了 `enableAutoInSyncReplicas` 之类）。Controller 模式下由 SyncStateSet 的收缩/扩张替代这个判断。
- **主从切换的丢数据窗口**：切换点 = 新 Master 的 `maxOffset`。旧 Master 上"已 ack 但未复制"的区间就是丢失区间；有 epoch 截断只能保证**不分叉**，不能保证**不丢**。

**边界与代价**：

- 同步刷盘不是"每条都 fsync 一次"那么贵，GroupCommit 会合并；但在云盘/普通 SATA 上，fsync 延迟仍是数量级差异，容量规划要按压测值算，不能按异步刷盘的 TPS 打折估算。
- `SYNC_MASTER` 的 10% 是理想网络；跨可用区 RTT 1~2ms 时，单条同步发送 RT 直接翻倍，"10%"不再成立。
- Controller 的 `allAckInSyncStateSet=true` 与 `minInSyncReplicas=2` 同时开，等于"3 副本里挂 2 个就拒写"——这是有意的：**宁可不可写，也不要静默丢**。

**实践/追问**：追问"同步刷盘 + 同步复制是不是绝对不丢"——不是。全组同时掉电（同机架断电、同 AZ 故障）、磁盘静默损坏、文件系统 bug 都兜不住；工程答案是"配置组合把概率压到业务可接受 + 业务侧对账"。

### 2.3 消费端：先处理后提交，失败进重试

**结论**：RocketMQ 的消费语义是 **at-least-once**：PushConsumer 在监听器返回 `CONSUME_SUCCESS` 后才推进位点；返回 `RECONSUME_LATER` 或抛异常，消息被发回 Broker 进入 `%RETRY%{group}` 重试队列，按递增延迟重投，超过最大次数后（并发由 Broker 转 `%DLQ%`，顺序见下表）进入死信链路。

| 环节 | 机制 | 丢失/重复窗口 |
| --- | --- | --- |
| 位点存储 | 集群模式存 Broker（`ConsumerOffsetManager`），默认每 5s 持久化一次 | 处理成功但未持久化时崩溃 → 重复（不是丢） |
| 失败重试 | 发回 Broker → `%RETRY%group` → 按延迟级别重投 | 重试必然重复，必须幂等 |
| 最大重试（并发） | Broker `SubscriptionGroupConfig.retryMaxTimes=16` 是服务端默认上限；客户端 `maxReconsumeTimes=-1` 时并发等价 16 | 超限由 Broker 转 `%DLQ%group` |
| 最大重试（顺序） | 客户端 `-1` 时顺序等价 `Integer.MAX_VALUE`（几乎无限重试、阻塞队列）；显式设上限后，remoting 客户端把消息发回 `%RETRY%group` 并提交位点、继续消费后续消息 | Broker 收到该重试消息时，若该组仍有未过期顺序锁（活跃顺序消费的常态），会直接转 `%DLQ%group`（`handleRetryAndDLQ`）；5.x gRPC 顺序消费达到组上限后进 DLQ |
| 死信 | `%DLQ%group` 创建时权限是 `PERM_WRITE + PERM_READ`（读写），不是"只读"；需**新建消费组**订阅，不能复用原组 | 需要人工/工具重投，且要先修根因 |
| POP 消费 | ack + 不可见时间（invisibleTime），超时未 ack 自动重投 | 处理超时/进程崩溃 → 重复；无 rebalance |

**边界与代价**：

- **顺序消费的失败代价更高**：一条消息失败会 suspend 当前队列（默认 1s）后重试，后面的消息全部排队等待；`maxReconsumeTimes` 对顺序消费默认极大，等于"一条毒消息卡死一个队列"。这是顺序性的必然代价，见 [顺序与事务专题](transaction-and-ordered-messages.md)。
- **重试队列也是普通 Topic**：`%RETRY%group` 的堆积同样占磁盘、同样要监控；重试消息实际落在 `%RETRY%group`，原 Topic 保存在 `RETRY_TOPIC` 属性里（`MessageConst.PROPERTY_RETRY_TOPIC`），消费时要读属性还原。
- **DLQ 不是垃圾桶**：进 DLQ 等于"业务失败但没人知道"，必须配告警与重放 SOP。
- **POP 的 ack 是显式的**：不 ack 就会重投，ack 太晚（超过 invisibleTime）也会重投；`changeInvisibleDuration` 可以续期，但长任务要评估。

重试延迟级别的递进规则、`%RETRY%` 的队列组织方式与 Tag/SQL 过滤的边界，见 [延迟、重试与过滤](delay-retry-and-filtering.md)。

**实践/追问**：追问"并发消费重试 16 次后消息去哪"——`%DLQ%group`，且 DLQ 里的消息保留时间受 `fileReservedTime` 约束，过期一样会被删；所以 DLQ 监控必须和保留期一起设计。顺序消费的路径不同：默认几乎是无限重试，显式设上限后走"客户端发回 `%RETRY%` → Broker 按顺序锁判定是否转 DLQ"（见上表）。

### 2.4 配置组合表与"配置也兜不住"的场景

**推荐基线（核心业务）**：

| 层 | 配置 | 说明 |
| --- | --- | --- |
| 生产 | 同步发送 + 检查 `SendStatus` | 失败落本地消息表/告警，不吞异常 |
| 生产 | `retryTimesWhenSendFailed=2`（默认）+ 幂等键 | 重试会重复，靠业务兜 |
| Broker | Controller 模式，3 Controller 副本 | 自动切换 |
| Broker | `allAckInSyncStateSet=true` + `minInSyncReplicas=2` | 确认过的消息至少 2 副本 |
| Broker | `SYNC_FLUSH`（按业务定） | 防"进程崩溃但磁盘还在" |
| Broker | `fileReservedTime` > 最坏积压时长 | 防"没消费就被删" |
| 消费 | 处理成功再返回 `CONSUME_SUCCESS` | 不提前 ack |
| 消费 | 幂等（唯一键/状态机） | at-least-once 的必选项 |
| 运维 | 磁盘水位、DLQ、堆积、主备延迟告警 | 没有监控的可靠性等于没有 |

**"配置组合也兜不住"的极端场景**：

| 场景 | 为什么兜不住 | 兜底 |
| --- | --- | --- |
| 同 AZ / 同机架整体掉电 | 副本相关性故障，全部页缓存丢失 | 跨 AZ 部署；核心数据落业务库 |
| 磁盘静默损坏 / 文件系统 bug | 副本可能"一起坏"或校验没覆盖 | 端到端对账、定期抽样校验 |
| 业务处理成功但下游副作用已发生、位点未提交 | 重复执行副作用 | 幂等 + 对账 |
| 生产者 `kill -9` 前消息只在客户端缓冲 | 客户端内存消失 | 同步确认 / 本地消息表 |
| DLQ 过期被清理 | 保留期与处理流程脱节 | DLQ 保留期 > 处理 SLA，且告警 |
| 人为误删 Topic / 误重置位点 | 配置与权限问题 | ACL、审批、软删除流程 |

**追问**：为什么 RocketMQ 的可靠性讨论总落在"业务幂等"上？因为它只承诺 at-least-once，且没有跨系统的 exactly-once；所有"不重"的保证都只能由业务自己给。

---

## 3. 消息幂等与去重

### 3.1 重复的五个来源

| 来源 | 触发条件 | 能否在 MQ 层消除 |
| --- | --- | --- |
| 生产重试 | 超时/`FLUSH_*_TIMEOUT` 后重发，实际第一次已写入 | 不能（无服务端幂等） |
| 消费失败重试 | `RECONSUME_LATER` / 异常 → `%RETRY%` 重投 | 不能，语义就是至少一次 |
| 位点回退 | 位点未持久化就崩溃、重置位点、Slave 切换后位点回退 | 不能 |
| 主从切换 | 新 Master 的位点可能落后于旧 Master（Slave 同步有间隔） | 不能 |
| 事务消息回查/重投 | 回查期间消息被重复投递、commit 重试 | 不能，回查接口本身要幂等 |

**主从切换为什么会导致重复**：消费位点在 Master 上更新，Slave 通过 `SlaveSynchronize` 周期同步（秒级）。切换时如果新 Master 的位点落后，已经处理过的消息会被再投一次。这不是 bug，是"位点复制也是异步"的必然结果。

### 3.2 三种去重方案

| 方案 | 做法 | 一致性 | 代价 | 适用 |
| --- | --- | --- | --- | --- |
| 业务唯一键 + DB 唯一索引 | 订单号/流水号建唯一索引，重复插入冲突即忽略 | 强（DB 保证） | 需要天然唯一键；冲突处理要写对 | 创建订单、入账、扣减 |
| Redis `SETNX` | `SET msgKey NX EX ttl`，成功才处理 | 弱（有"占坑后崩溃"窗口） | 快；TTL 与重放窗口要匹配 | 高吞吐、可容忍极小概率 |
| 状态机 | `UPDATE ... WHERE id=? AND status=旧`，影响行数 0 即跳过 | 强 | 只适用于有状态流转 | 订单状态推进、审批 |

选型口诀：**钱相关用 DB 唯一约束/同事务去重表，流量相关用 Redis，有状态流转用状态机，天然幂等（覆盖写、set）什么都不用做**。去重键必须来自业务（订单号、业务流水号），**不能用 offset 或 messageId**——重放、跨集群、重试后 messageId 会变。

更完整的幂等模式（去重表同事务、Redis 两段式、幂等 token）见 [分布式幂等与去重](../distributed-systems/idempotency-and-dedup.md)。

### 3.3 边界：RocketMQ 不保证 exactly-once

**结论**：RocketMQ 官方只承诺 **at-least-once**。事务消息保证的是"本地事务与消息发送的最终一致"，不是"消费端只处理一次"；POP 的 ack 机制也一样，超时/崩溃就重投。

- 事务消息的"exactly-once"只发生在"生产者本地事务 + 消息是否可见"这一层：commit 后消息一定可见，rollback 后一定不可见；但消费者处理几次，它管不了。
- 5.x 没有 Kafka 那样的 PID + 序列号去重；同一个 Producer 实例重试，Broker 不会识别"这是同一条"。
- 所以"RocketMQ 能不能做到 exactly-once"的标准答案是：**不能端到端保证；能做的是 at-least-once + 业务幂等，效果上等价于 exactly-once**。

---

## 4. 消息堆积

### 4.1 怎么看：`consumerProgress` 的四列

**结论**：RocketMQ 的堆积不是单一数字，而是 `Diff` 与 `Inflight` 两个口径：

```bash
sh bin/mqadmin consumerProgress -n 127.0.0.1:9876 -g order-consumer
```

输出列（源码 `ConsumerProgressSubCommand` 核实）：

| 列 | 含义 | 计算 |
| --- | --- | --- |
| `#Broker Offset` | 队列当前最大位点（Broker 侧） | `offsetWrapper.getBrokerOffset()` |
| `#Consumer Offset` | 消费组已提交位点 | `offsetWrapper.getConsumerOffset()` |
| `#Diff` | **未消费总量**（含已拉取未提交） | `brokerOffset - consumerOffset` |
| `#Inflight` | 已拉取但未提交（在客户端处理中） | `pullOffset - consumerOffset` |
| `#LastTime` | 最后一次消费时间 | 为 0 显示 `N/A` |

表尾还有三行汇总：`Consume TPS`、`Consume Diff Total`、`Consume Inflight Total`。

**两个口径怎么用**：

- `Diff` 大、`Inflight` 小 → 消息堆在 Broker，消费者没拉或拉不动（消费能力/卡住/没人消费）。
- `Diff` 大、`Inflight` 也大 → 拉回来了但处理/提交慢（下游慢、线程池满、批量太小）。
- `Diff` 不涨但 `LastTime` 很旧 → 消费者可能已经掉线，或者该队列没有消费者（`consumerConnection` 看连接）。
- `-s true` 会多一列 `#Client IP`，用来定位"哪个实例分到了哪些队列、谁在拖"。

不带 `-g` 时输出组级汇总：`#Group #Count #Version #Type #Model #TPS #Diff Total`，适合巡检；Dashboard 的"消费位点/堆积量"本质是同一组数据。

### 4.2 四类原因：先分类再动手

| 原因 | Diff 形态 | 佐证 | 典型诱因 |
| --- | --- | --- | --- |
| 消费能力不足 | 所有队列均匀上涨 | 消费 TPS 低于生产 TPS，实例 CPU 高 | 大促、流量翻倍、单条处理变重 |
| 消费卡住 | 某队列 Diff 不动，`LastTime` 停住 | 线程栈卡在 DB/RPC；顺序消费被一条消息阻塞 | 下游超时、死锁、毒消息 |
| 发送突增 | 所有队列同时陡增 | Broker `putTps` 陡增，消费 TPS 不变 | 上游补数、批量任务、重试风暴 |
| 队列倾斜 | 个别队列独大 | 热点 key、默认 8 队列但 key 集中 | 大商家、爆款商品、分区键设计不当 |

**容易漏看的第五类**：Broker 侧限流/拒写。`disableConsumeIfConsumerReadSlowly=true` 时，消费组堆积超过 `consumerFallbehindThreshold`（默认 16GB）会被 Broker **禁止继续消费**（默认 `false`，但有人打开后忘了）；表现是"消费者活着但拉不到消息"。

### 4.3 处理手段：按代价从低到高

```mermaid
flowchart TD
    A["发现堆积"] --> B{"能丢吗?"}
    B -- 能 --> C["重置位点到最新<br/>（resetOffsetByTime）"]
    B -- 不能 --> D{"消费者数 < 队列数?"}
    D -- 是 --> E["扩消费者到队列数<br/>（Push 自动 rebalance）"]
    D -- 否 --> F{"单条处理能优化吗?"}
    F -- 能 --> G["批量写、异步化、去同步 RPC"]
    F -- 不能 --> H{"有顺序约束吗?"}
    H -- 无 --> I["扩读队列 + 扩消费者"]
    H -- 有 --> J["新建 N 倍队列 Topic 迁移<br/>或临时中转"]
```

| 手段 | 生效速度 | 代价/风险 |
| --- | --- | --- |
| 扩消费者 | 分钟级 | 超过队列数无效；触发 rebalance 短暂停顿 |
| 优化单条处理 | 小时级（改代码） | 批量/异步后要重新设计 ack 时机 |
| 扩读队列 | 分钟级 | 新队列从最新位点开始，历史不补（见 4.4） |
| 新建 Topic 迁移 | 十分钟级 | 双写/双读切换复杂，顺序可能破坏 |
| 临时中转 | 十分钟级 | 多一跳、多一个单点 |
| 重置位点 | 秒级 | 直接丢消息，只适用于可丢数据 |

### 4.4 扩队列后，历史消息去哪了

**结论**：**新队列从"最新位点"开始消费，不会自动补历史**。5.x 官方对初始消费位点的定义是"消费者首次获取消息时队列的最大位点"；4.x/3.x 则受队列消息状态影响（消息在 3 天内从最小位点开始，否则从最新）。所以扩队列能提升并行度，但**扩队列之前积压在该 Topic 老队列里的消息，仍然只能由老队列的消费者消化**。

要补历史，只能显式重置：

```bash
# 把某个组在指定 Topic 上的位点重置到某个时间点（会对该 Topic 的全部队列生效，谨慎）
sh bin/mqadmin resetOffsetByTime -n 127.0.0.1:9876 \
  -g order-consumer -t OrderTopic -s "2026-11-30#12:00:00"
```

边界：重置会让消费者**从指定时间重放**，重复量可能极大；消费者在线时是否允许重置、以及 `-f` 等参数的确切语义各版本略有差异，执行前先用 `mqadmin resetOffsetByTime -h` 确认。顺序消费的 Topic 不要随便重置，否则同队列内顺序会乱。

---

## 5. 容量与性能

### 5.1 量级：先给数量级，再谈数字

| 指标 | 量级 | 口径/说明 |
| --- | --- | --- |
| 单 Broker 发送 TPS | **十万级/s** | 1KB 左右小消息、异步刷盘 + 异步复制、多队列并发；官方无统一基准 |
| 单集群容量 | 官方定位"万亿级消息" | 集群级累计容量，不是单机指标 |
| 单队列堆积 | 百万级 | 官方 README 口径（"million-level message accumulation in a single queue"） |
| 端到端延迟 | **ms 级** | 同机房、异步刷盘；同步刷盘/跨 AZ 会抬升 |
| 单条消息上限 | 默认 4MB 量级 | 超过要调 `maxMessageSize`，更推荐对象存储 + 引用 |

**边界**：这些数字对消息大小、刷盘方式、复制方式、磁盘类型极度敏感。面试时给"单 Broker 十万级/ms 级"即可，追问就补"我们的压测口径是 1KB、异步刷盘、三副本异步复制"。

### 5.2 容量账本：三份数据要一起算

RocketMQ 的磁盘占用不是"消息体 × 条数"这么简单：

| 数据 | 大小 | 说明 |
| --- | --- | --- |
| CommitLog | 消息体 + 属性 + 固定头 | 所有 Topic 混写，默认单文件 1GB（`mappedFileSizeCommitLog`） |
| ConsumeQueue | **20 字节/条** | 8 字节 offset + 4 字节 size + 8 字节 tag hash；每文件约 30 万条（6MB） |
| IndexFile | 可选 | 按 messageKey 建索引，消息查询用；量大时不可忽略 |

**算例**：1KB 消息、1 万 TPS、保留 3 天、2 副本：

```text
消息量   = 10,000 × 86,400 × 3 ≈ 25.9 亿条
CommitLog = 25.9 亿 × 1KB ≈ 2.59 TB
ConsumeQueue = 25.9 亿 × 20B ≈ 51.8 GB
两份副本 ≈ (2.59TB + 0.05TB) × 2 ≈ 5.3 TB
```

再叠加：保留期内尚未删除的"当前写文件"、Index、DLQ/重试队列、以及磁盘水位红线（默认 `diskMaxUsedSpaceRatio=75`，超过 Broker 拒写）；`fileReservedTime` 5.5.1 源码默认 72h（3 天）。**容量规划要按"峰值 TPS × 最长保留 × 副本数 × 1.3"留余量**。

**文件句柄**：每个 Topic 的每个队列在每个 Broker 上都有一个 ConsumeQueue 目录，里面是滚动文件；CommitLog 每 1GB 一个文件。Topic 数 × 队列数 × 副本 + CommitLog 文件数，很容易上万。`ulimit -n` 要给到 65535 以上，且要监控"打开文件数"而不是等 `Too many open files`。

**PageCache**：Broker 堆不用给太大（经验值 8~16GB，视消息吞吐与 GC 调优），**剩余内存尽量留给页缓存**。页缓存命中时读是内存速度；被冷读挤掉后退化为磁盘读，所有 Topic 的延迟一起抖。`transientStorePoolEnable` 用堆外内存做写缓冲，能减少页缓存压力，但只适用于异步刷盘，且进程崩溃会丢缓冲数据。

### 5.3 压测与瓶颈定位

**压测方法**：

1. 用官方 example 模块的 benchmark Producer/Consumer（或自写固定大小、固定线程数的压测程序），**消息大小、Topic 数、队列数、刷盘/复制配置与生产一致**。
2. 分阶段加压：先测单 Broker 单队列，再测多队列，再测多 Broker；记录发送 TPS、P99 RT、Broker CPU、磁盘 IOPS/吞吐、页缓存命中、GC。
3. 消费侧压测要带**真实业务逻辑**（DB/RPC），否则测出来的是"空消费"上限，不是业务上限。

**瓶颈定位表**（`mqadmin brokerStatus` 的 runtime 信息是主要入口）：

| 现象 | 先看 | 常见根因 |
| --- | --- | --- |
| 发送 RT 高、Broker CPU 不高 | `pageCacheLockTimeMills`、`remainHowManyDataToFlush`、磁盘 await | 刷盘跟不上、页缓存回写拥塞、云盘 IOPS 打满 |
| 发送 RT 高、Slave 落后 | Slave 的 HA 连接、跨 AZ 网络 | `SYNC_MASTER` 等复制；网络抖动 |
| TPS 上不去、CPU 高 | `putTps`、线程池队列、GC 日志 | 消息体大导致序列化/拷贝多；GC 停顿 |
| 消费 RT 高、Broker 正常 | 消费端线程栈、下游 RT、`Consume TPS` | 下游 DB/RPC 慢、单条处理重、批量太小 |
| 磁盘写满/拒写 | `commitLogDiskRatio`、`consumeQueueDiskRatio` | 保留期过长、Topic 膨胀、冷数据没清 |

**追问**：为什么 CommitLog 混写所有 Topic 还能快？因为**全局顺序追加**把随机写变成顺序写，ConsumeQueue 只是轻量索引（20B/条），消费时先读索引再随机读 CommitLog 的一小段——用"一次顺序写 + 一次索引读"换掉了"每 Topic 独立文件的随机写"。代价是 ConsumeQueue 与 CommitLog 的 dispatch 有一致性窗口，以及单文件 1GB 的清理粒度。

---

## 6. 监控与告警

### 6.1 关键指标清单

| 层 | 指标 | 含义 | 告警建议 |
| --- | --- | --- | --- |
| 生产 | 发送 TPS / P99 RT / 失败率 | 客户端侧 | 失败率 > 0.1% 持续 5 分钟 |
| 生产 | `SendStatus` 非 `SEND_OK` 计数 | 刷盘/复制超时 | 任何非 OK 都告警（至少 WARN） |
| Broker | `putTps` / `getTransferedTps` | 写入/读出吞吐 | 相对基线突降 50% |
| Broker | `pageCacheLockTimeMills` | 页缓存等待 | 持续 > 100ms |
| Broker | `commitLogDiskRatio` / `consumeQueueDiskRatio` | 磁盘水位 | > 75% 预警，> 85% 紧急 |
| Broker | `remainHowManyDataToFlush` | 未刷盘字节 | 持续上涨 → 刷盘瓶颈 |
| 复制 | 主备 offset 差 / SyncStateSet 变化 | 复制延迟 | 差值持续扩大、SyncStateSet 收缩 |
| Controller | Active Controller 存在性、选主次数 | 控制面健康 | 无 Active 立即告警；频繁选主排查网络 |
| 消费 | `Diff`（堆积）/ `Consume TPS` / `LastTime` | 消费进度 | Diff 持续增长 10 分钟；LastTime > 5 分钟不动 |
| 消费 | `%DLQ%` 堆积 | 死信 | > 0 立即告警 |
| 消费 | `Inflight` | 在途 | 长期高位 → 处理慢/线程池满 |
| 连接 | 客户端连接数、线程池队列 | 容量 | 连接数接近上限、队列持续非空 |

### 6.2 采集方案

| 方案 | 覆盖 | 适用 |
| --- | --- | --- |
| Dashboard（2.1.0，2025-08-01） | Topic/消费组/堆积/ Broker 状态，人工排查 | 值班台、临时排查 |
| rocketmq-exporter + Prometheus | Broker/Producer/Consumer 指标，Grafana 面板 | 生产标准方案 |
| OpenTelemetry（5.x 内建 metrics） | Broker/Proxy 指标，标准化导出 | 已有 OTel 体系 |
| 消息轨迹（Trace） | 单条消息的生产/存储/消费链路 | 排障、审计；`enableTrace` 5.3 起默认 `false` |

Exporter 常用指标名（以所用版本 `/metrics` 为准）：`rocketmq_broker_tps`、`rocketmq_broker_qps`、`rocketmq_producer_tps`、`rocketmq_consumer_offset`、`rocketmq_group_diff`（堆积）、`rocketmq_group_get_latency_by_storetime`（按存储时间的消费延迟）、`rocketmq_group_dlqdiff`（死信堆积），以及 `rocketmq_brokeruntime_*` 系列的磁盘/页缓存/线程池指标。

### 6.3 告警设计的三条经验

- **堆积告警看趋势不看绝对值**：业务有高低峰，`Diff > 10 万` 在大促是正常；用"连续 N 个采集周期单调上涨"或"追平时间 > SLA"更准。
- **`LastTime` 比 `Diff` 更早发现"卡死"**：Diff 不涨也可能是没消息，但 LastTime 长时间不动 + 有生产，就是消费停了。
- **主备/Controller 指标必须有**：只监控业务指标，会在"切换后重复/丢消息"时毫无感知。

---

## 7. 常见故障与排查

### 7.1 发送类

| 现象 | 排查路径 | 常见根因 |
| --- | --- | --- |
| 发送超时 | 看 `SendStatus`、Broker `putTps`、`pageCacheLockTimeMills`、Slave 延迟、GC | 同步刷盘慢、同步复制等 Slave、Broker 过载、网络 |
| `No route info of this topic` | `mqadmin topicRoute -t X`、`topicList`、Broker 是否注册、`autoCreateTopicEnable` | Topic 未创建、Broker 未上报路由、NameServer 地址错、自动建 Topic 被关 |
| `MQBrokerException: CODE: 2 DESC: [TIMEOUT_CLEAN_QUEUE]` | Broker 发送线程池队列积压 | 写入过载/刷盘卡住，请求在队列里等到超时 |
| `CODE: 10 FLUSH_DISK_TIMEOUT` | 磁盘 fsync 延迟、`remainHowManyDataToFlush` | 磁盘 IOPS 打满、云盘限流 |
| `CODE: 11 SLAVE_NOT_AVAILABLE` / `12 FLUSH_SLAVE_TIMEOUT` | Slave 进程/网络/HA 端口 | Slave 挂、跨 AZ 网络抖动 |
| `CODE: 13 MESSAGE_ILLEGAL` | 消息体大小、属性、Topic 名 | 超过 `maxMessageSize`、非法字符 |
| `CODE: 17 TOPIC_NOT_EXIST` | Topic 是否在目标 Broker 创建 | 只在一部分 Broker 建了 Topic、权限不足 |

常见 `ResponseCode` 速查（以 `ResponseCode` 源码为准）：`1 SYSTEM_ERROR`、`2 SYSTEM_BUSY`、`10 FLUSH_DISK_TIMEOUT`、`11 SLAVE_NOT_AVAILABLE`、`12 FLUSH_SLAVE_TIMEOUT`、`13 MESSAGE_ILLEGAL`、`14 SERVICE_NOT_AVAILABLE`、`16 NO_PERMISSION`、`17 TOPIC_NOT_EXIST`。Controller 模式下 SyncStateSet 不足时，Broker 端 `PutMessageStatus` 为 `IN_SYNC_REPLICAS_NOT_ENOUGH`，客户端通常表现为发送失败/`SYSTEM_BUSY`。

### 7.2 消费类

| 现象 | 排查路径 | 常见根因 |
| --- | --- | --- |
| 消费卡住（Diff 不降） | `consumerProgress` 看 `LastTime`/`Inflight`；`consumerStatus` 拉客户端栈；看是否顺序消费 | 单条消息阻塞顺序队列、线程池满、下游死锁 |
| 消费组掉线/反复 rebalance | `consumerConnection` 看实例；客户端日志看 rebalance；GC/心跳 | 处理超时被踢、实例频繁发布、网络 |
| 位点丢失/回到很早 | `consumerOffset` 是否过期、CommitLog 是否已删（offset < minOffset） | 消费者长期离线、保留期太短、误重置 |
| 切换后大量重复 | 对比切换时间点与 `LastTime`；看 Slave 位点同步间隔 | 位点回退、未 ack 消息重投 |
| 消息进 DLQ | 看 `%DLQ%group`、消费日志异常栈 | 业务异常、反序列化失败、下游长期不可用 |
| 订阅关系不一致 | `consumerConnection`、`SAME_GROUP_DIFFERENT_TOPIC` | 同组实例订阅了不同 Topic/Tag |

### 7.3 存储与主机类

| 现象 | 排查路径 | 处置 |
| --- | --- | --- |
| 磁盘写满，Broker 拒写 | `df -h`、`commitLogDiskRatio`、`fileReservedTime`、Topic 膨胀 | 临时调小保留期/删无用 Topic；扩盘；恢复后确认可写 |
| PageCache 被挤占 | 是否有回溯消费/冷读；`pageCacheLockTimeMills`；同机其他进程 | 限速回溯、隔离集群、分层存储、加内存 |
| 消息体过大 | 生产端异常、Broker `maxMessageSize` | 压缩/拆包/对象存储引用；同步调大各端限制 |
| 主从延迟大 | Slave HA 连接、网络、磁盘 | 降级为异步、扩容网络、检查 Slave 磁盘 |
| 频繁 Full GC | GC 日志、堆大小、消息体 | 调堆/换 G1，堆别开太大，把内存留给页缓存 |
| 客户端版本不兼容 | 客户端版本、协议、是否走 Proxy | 4.x remoting 客户端可连 5.x Broker；5.x gRPC 客户端必须经 Proxy |

### 7.4 一页排查顺序

1. **先看是不是全局**：所有 Topic 都慢 → Broker/磁盘/网络；单个 Topic → 该 Topic 的队列/消费者。
2. **再看是哪一段**：生产失败看 `SendStatus` 与 Broker 指标；消费不动看 `Diff`/`Inflight`/`LastTime`。
3. **最后看变更**：最近有没有发布、扩缩容、改配置、切主、磁盘扩容——RocketMQ 的故障八成和变更相关。

---

## 8. 运维实践

### 8.1 平滑升级：4.x → 5.x

**结论**：5.x Broker 兼容 4.x remoting 客户端，因此升级顺序是 **NameServer → Broker（从节点先、主节点后）→ Proxy → 客户端**；真正难的不是"能不能升"，而是"要不要切 Controller 模式"和"客户端什么时候迁到 gRPC"。

| 阶段 | 动作 | 注意 |
| --- | --- | --- |
| 1. 评估 | 客户端版本、是否用 DLedger、Topic 类型、ACL | 4.x 老客户端能否连 5.x；DLedger 集群要规划迁 Controller |
| 2. NameServer | 滚动升级（无状态，逐个重启） | 保证至少一台可用；客户端会重连 |
| 3. Broker | 每组先升 Slave，再升 Master；或蓝绿整组 | 升级期间避免主备切换；Controller 模式需整组切 |
| 4. Proxy | 部署 Proxy（Local 或 Cluster），灰度 gRPC 流量 | Cluster 模式要先有 Proxy 集群再接客户端 |
| 5. 客户端 | 新业务用 5.x gRPC；老业务保持 remoting | 不要一次全切；POP 与 Push 的语义差异要回归 |
| 6. 可选 | 开 ACL 2.0、Trace、Tiered Storage | 5.3 起 ACL 2.0，5.3.3 起 ACL 1.0 被移除 |

**DLedger → Controller 的迁移**：不能原地混跑。做法是**按 Broker 组蓝绿**：新建 Controller 集群 → 新组以 Controller 模式启动 → 双写/切流 → 下线旧 DLedger 组。迁移前确认 `storePathEpochFile` 的落盘位置与备份策略（epoch 文件丢了你就不敢切）。

### 8.2 Topic 规划

| 项 | 建议 | 原因 |
| --- | --- | --- |
| 命名 | `{业务线}-{域}-{用途}-{环境}`，全小写、可读 | 排查/权限/计费都靠名字 |
| 队列数 | 默认 8（每 Broker），按"消费并行度上限"调 | 队列是并行单位；扩容易、缩难 |
| 读写队列 | 一般相等；读放大场景可读 > 写 | 读队列多可提升消费并行，但顺序语义要小心 |
| Topic 类型 | 普通/FIFO/DELAY/TRANSACTION 按业务声明 | 5.x 的 Topic 有 `message.type` 属性，类型不匹配会报错 |
| 自动创建 | 生产关掉 `autoCreateTopicEnable` | 防止错拼 Topic 名悄悄建出一个新 Topic |
| 数量 | 控制 Topic 总数，定期清理 | 每个 Topic × 队列都有 ConsumeQueue 文件与 dispatch 成本 |

**顺序消息的 Topic** 要单独规划：FIFO Topic 的队列数决定最大并行度，扩队列会改变 key 的路由（如果按 hash），已有顺序可能被破坏；顺序消费失败会阻塞队列，必须有 DLQ 与人工介入流程。细节见 [顺序与事务专题](transaction-and-ordered-messages.md)。

### 8.3 权限、轨迹与审计

- **ACL**：5.3.0 引入 ACL 2.0（RIP-68），5.3.3 起不再支持 ACL 1.0。开启后按 accessKey/secretKey + 资源（Topic/Group）授权；生产要给"生产/消费/运维"分角色，禁止共用超级账号。
- **消息轨迹**：`enableTrace` 在 5.3.0 起默认 `false`（release notes 核实），需要显式开启；轨迹能回答"消息到没到 Broker、被谁消费了、耗时多少"，是排障与审计的核心证据，但会带来存储与性能开销。
- **审计**：`mqadmin` 的删 Topic、重置位点、改配置都要走审批与操作日志；这些操作比"消息丢了"更常见地造成事故。

### 8.4 多机房容灾

| 形态 | 做法 | RPO/RTO | 代价 |
| --- | --- | --- | --- |
| 同城双活（同城三 AZ） | Broker 组跨 AZ、Controller 3 副本跨 AZ、NameServer 跨 AZ；同步复制 | RPO≈0（同步复制），RTO 秒级 | 跨 AZ RT 进入发送路径，成本上升 |
| 同城双活（异步复制） | 主 AZ 写、备 AZ 异步跟 | RPO 秒级，RTO 分钟级 | 切换可能丢尾部 |
| 异地容灾 | 独立集群 + 消息同步（EventBridge / Connect / 自研双写消费者） | 取决于同步方式 | 多一套集群、重复/顺序问题 |
| 单元化 | 按用户/租户拆分 Broker 组，流量闭环 | 单元内 RPO≈0 | 路由与迁移复杂 |

RocketMQ 没有 Kafka MirrorMaker 那样的"开箱跨集群复制"；5.x 的方向是 EventBridge（事件路由）与 Connect（连接器）。异地场景要明确"业务能否接受 RPO 秒级/分钟级"，再决定同步复制还是异步。

---

## 9. 5.x 生态与新特性

### 9.1 Proxy：计算与存储分离的入口

**结论**：Proxy 是 5.0 引入的**无状态接入层**，把协议适配、鉴权、消费管理、流量治理从 Broker 上移；Broker 专注存储。两种部署模式：

| 模式 | 部署 | 特点 |
| --- | --- | --- |
| Local | Proxy 与 Broker 同进程（`proxyMode=LOCAL`） | 少一跳、升级平滑，适合从 4.x 演进 |
| Cluster | Proxy 独立集群，与 Broker 集群一一对应 | 独立扩缩容、真正计算存储分离；多一跳网络 |

Proxy 支持 gRPC（主推）与 remoting 协议；5.1.0 的 RIP-55 把 remoting 协议接进 Proxy，老客户端也能走 Proxy。Proxy 无状态，所以可以挂 LB 水平扩，但**它不存消息**，Broker 仍是状态与容量的核心。

### 9.2 gRPC 客户端与 POP 消费

- **gRPC 多语言 SDK**：Java/Go/C++/Rust/Python/Node.js/C# 等，API 轻量、不可变、错误码统一；相比 4.x 富客户端，把重试、负载均衡、位点管理下沉到服务端/Proxy。
- **POP 消费**：无状态消费模型——客户端 `pop` 一批消息，Broker 返回 receipt handle + 不可见时间；处理完 `ack`，超时未 ack 自动重投。它没有 rebalance，消费者数量不受队列数限制，适合 Serverless/弹性场景；代价是 **at-least-once + 不保证队列内顺序**（POP 顺序消费是另一套机制）。
- 5.2.0 引入 **POP 重试 Topic v2**（`enableRetryTopicV2`，用 `+` 分隔），把重试消息的 Topic 组织方式改得更轻；细节见 [消费与重平衡专题](consumer-and-rebalance.md)。

### 9.3 定时消息、优先级与 Lite Mode

| 能力 | 版本 | 说明 |
| --- | --- | --- |
| 18 级延迟消息 | 4.x | 固定档位（1s/5s/10s/30s/1m...2h），改档位要改 Broker 配置 |
| 任意时间定时消息 | 5.0（RIP-43） | 按到期时间投递；官方文档常写"默认最大 24h"，5.5.1 源码 `timerMaxDelaySec` 默认 3 天（见本节末注）；内部用时间轮 + TimerLog |
| 定时消息 RocksDB 化 | 5.4.0（RIP-82） | Timer/事务/索引迁到 RocksDB，降低大数量下的写放大 |
| 优先级消息 | 5.4.0（RIP-80） | 同一队列内按优先级出队，适合在线业务与离线任务混跑 |
| LiteTopic / Lite Mode | 5.5.0（RIP-83） | 面向 AI Agent 会话的百万级轻量 Topic，RocksDB 索引、事件驱动拉取、低资源占用 |

**边界**：任意定时消息不是"无限期"——官方文档常写 24h 上限、源码默认 3 天（见下注），超长延迟要自己拆；定时消息与事务消息不应混用（5.5.0 明确"事务消息不应发送自定义延迟消息"）。LiteTopic 是 5.5 的新模型，生产使用前要评估社区成熟度与运维工具链。

> 注：5.5.1 `MessageStoreConfig.timerMaxDelaySec = 3600 * 24 * 3`（259200s，3 天）；官方 5.0 延时消息文档与云产品文档多写 24h，属文档/产品口径。生产以 `getBrokerConfig` 实际值为准；延迟档位与上限细节见 [延迟、重试与过滤](delay-retry-and-filtering.md)。

### 9.4 周边生态

| 组件 | 定位 | 一句话 |
| --- | --- | --- |
| RocketMQ Streams | 轻量流计算 | 部署在业务侧的库，做过滤/聚合，不是 Flink 替代 |
| RocketMQ Connect | 数据集成 | source/sink 连接器，CDC/同步 |
| EventBridge | 事件驱动 | 事件路由、跨域/跨云分发，5.x 云原生方向 |
| RocketMQ MQTT | IoT 接入 | MQTT 协议接入，消息落到 RocketMQ |
| Dashboard 2.1.0 | 运维控制台 | Topic/消费组/堆积/消息查询 |

### 9.5 5.3 ~ 5.5 版本要点（以 release notes 为准）

| 版本 | 日期 | 要点 | 面试价值 |
| --- | --- | --- | --- |
| 5.3.0 | 2024-07-10 | **ACL 2.0（RIP-68）**；分层存储增强（Topic 保留时间、按 Tag 快速过滤）；jRaft Controller 参数文档；`enableTrace` 默认改 `false`；修复同步刷盘崩溃丢消息（#8239） | "5.3 为什么重要"：安全模型换代 + 可观测性默认值变化 |
| 5.3.1 | 2024-09-26 | 稳定性修复；ConsumeQueue 用 FileChannel 写；timer 查询 | 生产补丁版本 |
| 5.3.2 | 2025-03-08 | 大量稳定性/性能修复 | — |
| 5.3.3 | 2025-05-06 | **移除 ACL 1.0**（RIP-77）；分层存储/位点修复 | 升级前必须迁 ACL 2.0 |
| 5.3.4 | 2025-11-26 | 维护版本（12 分钟 release notes），Store/Proxy/Controller 修复 | 5.3 线收尾 |
| 5.4.0 | 2025-12-24 | **优先级消息（RIP-80）**；**Timer/事务/索引 RocksDB 化（RIP-82）** | "消息中间件怎么做优先级/大规模定时" |
| 5.5.0 | 2026-04-10 | **Lite Mode / LiteTopic（RIP-83）**，面向 AI Agent 百万级会话；Broker/Proxy/客户端增强 | 5.5 的核心叙事：AI-native |
| 5.5.1 | 2026-08-20 | **弃用 legacy Broker DLedger mode**（#10641）；原生 RocksDB CQ CompactionFilter；分层存储背压/并发/资源泄漏修复；fastjson 1.x 移除 | "为什么现在不该新上 DLedger 模式" |

**注意**：5.5.1 是"弃用"（deprecate）不是"移除"，release notes 没有给移除时间表；不要对外说"5.5 删了 DLedger"。

---

## 10. 选型：RocketMQ vs Kafka vs RabbitMQ vs Pulsar

### 10.1 详细对比表

> 口径说明：吞吐/延迟沿用 [Kafka 总结第 9.5 节](../kafka/summary.md) 的量级（Kafka 百万级/s、RocketMQ 十万级/s、RabbitMQ 万级/s、Pulsar 高）。本文把"吞吐"拆成"单 Broker / 单集群"两行：RocketMQ 单 Broker 十万级、集群按 N × 单 Broker 可到百万级；Kafka 的"百万级"也是集群口径。**与 9.5 的差异仅在口径**：9.5 的"RocketMQ 十万级"是单 Broker/保守口径，本文补上集群量级后与 Kafka 的"百万级"同为集群口径，但达成方式不同（RocketMQ 靠多 Broker 扩展 + CommitLog 混写，Kafka 靠分区批量）。RocketMQ 列按 5.5.x 更新。

| 维度 | RocketMQ 5.5 | Kafka 4.4 | RabbitMQ 4.x | Pulsar 4.0.x |
| --- | --- | --- | --- | --- |
| 定位 | 业务消息中间件（金融级） | 日志/事件流平台 | 传统消息代理 | 云原生消息 + 流统一 |
| 架构 | NameServer（无状态路由）+ Broker（CommitLog 混写）+ 可选 Proxy；Controller 管选主 | Broker + KRaft Controller；分区日志在本地盘 | Erlang 集群；quorum queue 基于 Raft | 无状态 Broker + BookKeeper + 元数据存储 |
| 存储模型 | **所有 Topic 混写一个 CommitLog**，ConsumeQueue 做逻辑队列索引 | 每分区独立日志段 + 稀疏索引 | 每队列独立存储（quorum queue 为 Raft 日志） | topic → managed ledger → bookie 副本 |
| 吞吐（单 Broker） | 十万级/s | 十万级/s（批量可更高） | 万级/s | 高（受 bookie 影响） |
| 吞吐（单集群） | 百万级/s（N × 单 Broker，受 CommitLog 混写与 dispatch 限制） | 百万级/s | 万级/s | 高（加 bookie 扩容） |
| 延迟 | ms 级 | ms ~ 几十 ms | 微秒 ~ ms | ms 级 |
| 顺序 | 队列内有序；FIFO Topic 按 MessageGroup 有序 | 分区内有序 | 单队列单消费者有序（重投递会乱序） | 分区内有序；Key_Shared 按 key |
| 延迟/定时消息 | **原生**：5.x 任意时间（官方文档写默认上限 24h，源码 `timerMaxDelaySec` 默认 3 天）；4.x 18 级 | 无原生，需自建 | 4.4+ quorum 原生（`x-opt-delivery-time`）；4.3 delayed retry；≤4.2 TTL+DLX/插件（插件已归档，4.3+ 不可用） | 原生延迟投递 |
| 事务消息 | **原生半消息 + 回查**（业务最终一致） | 事务面向流处理 EOS | 无分布式事务消息（有 publisher confirm） | 事务（PIP-31，跨 topic 原子写） |
| 重试/死信 | **原生** `%RETRY%` + `%DLQ%`，按延迟级别重投 | 消费组自建；4.4 起 Share Groups 原生 DLQ | 原生 DLX、ack/nack | 原生 ack 超时重投、死信策略 |
| 消息过滤 | Tag：Broker 用 8B tag hash 粗筛，remoting 客户端再精确匹配；SQL92：Broker 求值（需 `enablePropertyFilter`）；gRPC `FilterExpression` 下推到服务端求值 | 无 Broker 侧过滤（消费端过滤） | header 路由 / exchange binding | 订阅过滤 |
| 消息回溯 | 按时间/位点重置（受保留期约束） | offset 任意 seek，天然可重放 | 不支持（消费即删） | 支持（cursor + 保留策略） |
| 消费模型 | Push（队列 + rebalance）/ POP（无状态 + ack） | 消费组（分区独占）/ Share Groups（4.2+） | 队列竞争消费 | 四种订阅（Exclusive/Shared/Failover/Key_Shared） |
| 多语言 | Java 为主；5.x gRPC 多语言 | 官方 Java，社区多语言 | AMQP 多语言最广 | 官方多语言 |
| 运维复杂度 | 中：NameServer + Broker（+ Controller/Proxy） | 中：KRaft 后降低；分层存储引入对象存储 | 低~中：Erlang 栈是门槛 | 高：Broker + Bookie + 元数据三套 |
| 生态 | 阿里系业务生态、Dashboard、Connect/Streams/EventBridge/MQTT | Connect/Streams/MM2/大数据全家桶最强 | 插件丰富、协议多 | 多租户、geo-replication、Functions |
| 典型场景 | 订单/支付/库存、延迟任务、事务消息、金融核心 | 日志、埋点、CDC、流处理、数据管道 | 复杂路由、企业集成、低延迟小消息 | 多租户、海量 Topic、跨地域 |

### 10.2 分场景结论

- **业务消息、要延迟/事务/重试死信全家桶** → RocketMQ。尤其是"下单后 30 分钟未支付取消""本地事务 + 发消息最终一致"这类需求，RocketMQ 是原生一等公民。
- **日志、埋点、CDC、流处理、多下游重放** → Kafka。吞吐、生态、分层存储、Share Groups 的组合目前最完整。
- **复杂路由（exchange/binding）、多协议接入、低延迟小消息** → RabbitMQ。
- **多租户、海量 Topic、存算分离、跨地域复制** → Pulsar（代价是 BookKeeper 运维）。
- **已有阿里云/阿里系技术栈** → RocketMQ 的运维工具与人才储备通常更顺。

### 10.3 什么时候不该用 RocketMQ

| 场景 | 为什么不适合 | 更合适的选择 |
| --- | --- | --- |
| 超大吞吐日志管道（百万级/s 持续） | 单 Broker 十万级、CommitLog 混写在极高吞吐下 dispatch 压力大 | Kafka |
| 需要"永久保留 + 任意时间重放"的数据湖入口 | 保留期受磁盘约束，分层存储仍在演进 | Kafka + Tiered Storage |
| 海量 Topic / 多租户强隔离 | Topic 数与队列数带来文件与元数据成本 | Pulsar |
| 复杂路由（exchange/binding）、AMQP 多协议生态 | RocketMQ 是 Topic/队列模型，没有 exchange/binding；5.4 虽有优先级消息，但不是通用路由能力 | RabbitMQ |
| 团队没有 Java 运维能力、规模很小 | 组件不少（NameServer/Broker/Controller/Proxy），小规模不划算 | 云 MQ / RabbitMQ |
| 要求端到端 exactly-once | 任何 MQ 都不保证；RocketMQ 只到 at-least-once | 没有"换 MQ 能解决"的选项，只能业务幂等 |

### 10.4 与 Kafka 文档口径的对齐说明

- Kafka 文档 9.5 节写"RocketMQ 吞吐十万级/s、延迟 ms 级、队列内有序、原生延迟消息、半消息事务、原生重试 + DLQ、CommitLog 存储"——本文全部沿用；9.5 的"十万级"按**单 Broker/保守口径**理解，本文补上集群"百万级"（N × 单 Broker），与 Kafka 的集群"百万级"同量级但达成方式不同。
- Kafka 文档说"RocketMQ 5.x 任意时间定时消息、默认上限 24h"——本文沿用"官方文档 24h"口径并加注：5.5.1 源码 `timerMaxDelaySec=3600*24*3`（3 天），以实际配置为准；补充 5.4 起 Timer 元数据 RocksDB 化。
- Kafka 文档说"RocketMQ 事务消息是业务场景的半消息 + 回查"——本文一致，并补充"它不等于消费端 exactly-once"。
- 需要更新的点：Kafka 文档的对比表未提 **5.4 优先级消息** 与 **5.5 LiteTopic**，本文补上；这两项不改变"业务消息选 RocketMQ、日志流选 Kafka"的结论。

---

## 11. 版本演进表（4.9 → 5.5）

| 版本 | 时间 | 关键特性 | 面试价值 |
| --- | --- | --- | --- |
| 4.9.x | 2021~2024（4.9.8 2024-01） | 成熟 4.x 线：主从、18 级延迟、事务消息、DLedger 模式（4.5+） | "4.x 时代的默认答案"；很多公司仍在此 |
| **5.0.0** | 2022-09 | Proxy（Local/Cluster）、gRPC 多语言 SDK、POP 无状态消费、**任意时间定时消息（RIP-43）**、**DLedger Controller（RIP-44）**、静态 Topic、SlaveActingMaster、Quorum 写与自适应降级 | 5.x 的分水岭：云原生 + 自动切换 + 任意定时 |
| 5.1.0 | 2023-02 | 可观测性（RIP-46）、服务端位点管理（RIP-48）、事务消息增强（RIP-50）、POP 顺序（RIP-51）、Proxy 支持 remoting（RIP-55）、**分层存储技术预览（RIP-57）**、Compaction Topic（RIP-30） | 可观测性与分层存储的起点 |
| 5.2.0 | 2024-01/02 | 海量消息随机索引（RIP-65）、**ConsumeQueue RocksDB 化（RIP-66）**、**jRaft Controller（RIP-67）**、POP 重试 Topic v2、Namespace v2 | 存储引擎与 Controller 的双线演进 |
| 5.3.0 | 2024-07 | **ACL 2.0（RIP-68）**、分层存储增强、jRaft 参数、`enableTrace=false`、同步刷盘崩溃丢消息修复 | 安全与可观测性默认值变化 |
| 5.3.3 | 2025-05 | **移除 ACL 1.0** | 升级必查项 |
| 5.4.0 | 2025-12-24 | **优先级消息（RIP-80）**、**Timer/事务/索引 RocksDB 化（RIP-82）** | 在线/离线混跑、大规模定时 |
| 5.5.0 | 2026-04-10 | **Lite Mode / LiteTopic（RIP-83）**：百万级轻量会话，面向 AI Agent | 5.5 的叙事：AI-native |
| 5.5.1 | 2026-08-20 | **弃用 Broker DLedger 模式**、原生 RocksDB CQ CompactionFilter、分层存储修复、fastjson 1.x 移除 | 当前最新；HA 选型的明确信号 |

**一句话串起来**：5.0 解决"云原生 + 自动切换"，5.1~5.2 解决"可观测 + 存储引擎 + Controller 双实现"，5.3 解决"安全"，5.4 解决"优先级 + 大规模定时"，5.5 转向"AI 会话"。

---

## 12. 高频追问集

**Q1：RocketMQ 有几种主备形态？**
三种：主从（`brokerId=0/1`，手动切换）、DLedger（Raft 日志，≥3 副本，自动选主，5.5.1 弃用）、Controller（5.0 引入，Controller 管 SyncStateSet 与选主，数据面仍走原生 HA）。答的时候要补一句"三种的副本数要求和丢数据窗口不同"。

**Q2：Controller 模式和 DLedger 模式都有 DLedger，区别是什么？**
DLedger 模式里 DLedger 是**数据面 CommitLog**（消息写在 Raft 日志里）；Controller 模式里 DLedger 只是**控制面元数据**（谁是 Master、SyncStateSet），消息仍写原生 CommitLog、走 HA 复制。前者要求 ≥3 副本、多数派 ack；后者 2 副本即可，确认级别可配。

**Q3：Controller 默认配置能保证切换不丢消息吗？**
不能。默认 `allAckInSyncStateSet=false`、`inSyncReplicas=1`，Master 写完就 ack，Slave 异步跟；Master 整机故障会丢未复制的尾部。要零丢失必须 `allAckInSyncStateSet=true`（全部 SyncStateSet 确认），代价是任何一个副本慢都拖高 RT，SyncStateSet 不足 `minInSyncReplicas` 时拒写。

**Q4：同步刷盘 + 同步复制就万无一失吗？**
不是。它只覆盖"单机故障/单机掉电"，挡不住同 AZ 整体掉电、磁盘静默损坏、文件系统 bug；而且 `SYNC_MASTER` 的 10% 性能损失在跨 AZ 时会放大。工程答案是配置组合 + 跨故障域 + 业务对账。

**Q5：5.5.1 为什么弃用 DLedger 模式？**
官方 release notes 只写了"deprecate legacy Broker DLedger mode"（#10641），没给详细理由；从设计文档可以推断：DLedger 模式要求 ≥3 副本、多数派 ack，无法利用 RocketMQ 原生 HA 与存储能力，而 Controller 模式把"选主"和"复制"解耦，副本数与确认级别可配，更适合作为统一方案。注意是"弃用"不是"移除"。

**Q6：发送返回 `FLUSH_DISK_TIMEOUT` 算成功吗？**
不算"按你的配置成功"，但消息可能已经在 Master 页缓存里。正确做法是视为不确定：不要盲目重试（会重复），用业务幂等键 + 本地消息表/对账兜底，并告警刷盘瓶颈。

**Q7：事务消息的回查怎么工作？回查失败怎么办？**
半消息 → 本地事务 → commit/rollback/unknown；unknown 的消息由 Broker 回查生产者的 `checkLocalTransaction`，默认 6s 未决开始、最多 15 次；回查间隔源码默认 30s（官方参数页写 60s）。回查接口必须能根据事务 ID 查到本地事务真实结果且幂等；次数耗尽后按实现丢弃/回滚，核心链路要有人工补偿。

**Q8：RocketMQ 保证 exactly-once 吗？**
不保证。官方是 at-least-once；事务消息只保证"本地事务与消息可见性"的最终一致，不保证消费端只处理一次；没有 Kafka 的 PID + 序列号去重。端到端 exactly-once 只能靠业务幂等实现"效果等价"。

**Q9：并发消费重试 16 次后消息去哪？**
进 `%DLQ%{group}`（创建时权限为读写 `PERM_WRITE + PERM_READ`）；它不是给原消费组继续消费的，需要**新建一个消费组**订阅 `%DLQ%{group}` 才能读取。DLQ 也受保留期约束，过期会被删。要配 DLQ 堆积告警、重放工具和"先修根因再重放"的 SOP。

**Q10：`consumerProgress` 的 `Diff` 和 `Inflight` 有什么区别？**
`Diff = brokerOffset - consumerOffset`（未消费总量，含在途）；`Inflight = pullOffset - consumerOffset`（已拉取未提交）。`Diff` 大 `Inflight` 小 → 堆在 Broker；两者都大 → 拉回来了处理慢。

**Q11：积压千万怎么处理？扩队列后历史消息呢？**
先分类（能力不足/卡住/突增/倾斜），再按代价处理：扩消费者（≤ 队列数）→ 优化单条 → 扩读队列 → 新 Topic 迁移 → 可丢则重置位点。扩队列后**新队列从最新位点开始**，不会补历史；要补历史得 `resetOffsetByTime`。

**Q12：为什么 CommitLog 混写所有 Topic 还能快？**
全局顺序追加把随机写变成顺序写；ConsumeQueue 只是 20B/条的轻量索引，消费时先读索引再读 CommitLog 的一小段。代价是 dispatch 一致性窗口、1GB 文件清理粒度、以及单队列顺序仍受 ConsumeQueue 约束。

**Q13：主从切换后为什么大量重复消费？**
消费位点在 Master 更新、Slave 异步同步；切换时新 Master 的位点可能落后，已处理但位点未同步的消息会重投。再加上未 ack 的在途消息、POP 的 invisibleTime 超时，重复是切换的常态，必须幂等。

**Q14：4.x 升 5.x 的步骤和坑？**
NameServer → Broker（Slave 先、Master 后）→ Proxy → 客户端；5.x Broker 兼容 4.x remoting 客户端。坑：DLedger 集群要迁 Controller（不能原地混跑）、ACL 1.0 在 5.3.3 被移除、5.x gRPC 客户端必须经 Proxy、`enableTrace` 默认变 false、Topic 类型（FIFO/DELAY/TRANSACTION）要声明对。

**Q15：RocketMQ 和 Kafka 怎么选？**
按主场景：业务消息（订单/支付/延迟/事务/重试死信）选 RocketMQ；日志/埋点/CDC/流处理/多下游重放选 Kafka。不要指望一个 MQ 全覆盖；双栈的成本要算运维、监控、人才三份账。

---

## 13. 参考资料

### 官方文档与 release notes

- RocketMQ 官方文档入口：<https://rocketmq.apache.org/docs/>
- 主备自动切换模式部署（Controller、`enableControllerMode`、`controllerAddr`、SyncStateSet 默认值）：<https://rocketmq.apache.org/docs/deploymentOperations/03autofailover/>
- DLedger 部署（`enableDLegerCommitLog`、`dLegerGroup`、`dLegerPeers`）：<https://rocketmq.apache.org/docs/bestPractice/05dledger/>
- 部署方式（Proxy Local/Cluster、同步双写性能口径）：<https://rocketmq.apache.org/docs/deploymentOperations/01deploy/>
- 消费进度管理（初始位点 = 最大位点，5.x 口径）：<https://rocketmq.apache.org/docs/featureBehavior/09consumerprogress/>
- 管理命令（`consumerProgress`、`consumerStatus` 等）：<https://rocketmq.apache.org/docs/deploymentOperations/02admintool/>
- RocketMQ Exporter：<https://rocketmq.apache.org/docs/deploymentOperations/05Exporter/>
- 常见问题（重试、DLQ、主备故障时的消费行为）：<https://rocketmq.apache.org/docs/bestPractice/06FAQ/>
- Release notes 索引：<https://rocketmq.apache.org/release-notes/>
  - 5.5.1（2026-08-20，弃用 Broker DLedger 模式）：<https://rocketmq.apache.org/release-notes/2026/08/20/5.5.1/>
  - 5.5.0（2026-04-10，Lite Mode / RIP-83）：<https://rocketmq.apache.org/release-notes/2026/04/10/5.5.0/>
  - 5.4.0（2025-12-24，RIP-80 / RIP-82）：<https://rocketmq.apache.org/release-notes/2025/12/24/5.4.0/>
  - 5.3.0（2024-07-10，ACL 2.0 / RIP-68）：<https://rocketmq.apache.org/release-notes/2024/07/10/5.3.0/>
  - 5.2.0（2024-01-30，RIP-65/66/67）：<https://rocketmq.apache.org/release-notes/2024/01/30/5.2.0/>
  - 5.1.0（2023-02-16，RIP-46/48/50/51/55/57）：<https://rocketmq.apache.org/release-notes/2023/02/16/5.1.0/>
  - 5.0.0（2022-09-09，RIP-43/44 等）：<https://rocketmq.apache.org/release-notes/2022/09/09/5.0.0/>
- 5.0 速览（Proxy/gRPC/POP 的设计动机）：<https://rocketmq.apache.org/zh/version/>
- 下载页（各版本发布日期）：<https://rocketmq.apache.org/download/>

### GitHub 源码锚点（`apache/rocketmq`，tag `rocketmq-all-5.5.1`，按类名检索）

| 锚点 | 模块 | 本篇用途 |
| --- | --- | --- |
| `DLedgerCommitLog` | `store/.../dledger/` | DLedger 模式用 Raft 日志替换原生 CommitLog |
| `ControllerManager` | `broker/.../controller/` | Broker 向 Controller 注册、心跳、接受角色变更 |
| `ReplicasManager` | `broker/.../controller/` | 副本状态、epoch 文件、SyncStateSet 协作 |
| `AutoSwitchHAService` | `store/.../ha/` | 主备角色切换与握手阶段日志截断 |
| `DLedgerController` | `controller/.../impl/` | Controller 的 Raft 元数据状态机与选主 |
| `ControllerConfig` | `common/.../` | `controllerType` 默认 `DLedger`、`scanNotActiveBrokerInterval=5000` 等 |
| `BrokerController#shutdown` | `broker/.../` | 优雅停机顺序（先停写入/注册，再刷盘/关存储），升级时的关键路径 |
| `ConsumerProgressSubCommand` | `tools/.../consumer/` | `consumerProgress` 的 `Diff`/`Inflight` 列与汇总口径 |
| `BrokerConfig` / `MessageStoreConfig` | `common/...`、`store/.../config/` | `transactionCheckInterval=30s`、`sendMessageThreadPoolNums=min(cores,4)`、`fileReservedTime=72h`、`timerMaxDelaySec=3d` 等默认值 |
| `SendMessageProcessor#handleRetryAndDLQ` | `broker/.../processor/` | `%RETRY%` → `%DLQ%` 的判定（含顺序锁 shortcut）、DLQ 权限 `PERM_WRITE + PERM_READ` |
| `DefaultMQProducerImpl#sendDefaultImpl` | `client/.../producer/` | 发送重试、故障规避、`SendStatus` 的返回路径 |

### 未核实项（诚实声明）

1. **`syncFlushTimeout`**：未在 5.5.1 `BrokerConfig`/`MessageStoreConfig` 中定位到（可能随版本迁移或由 HA 配置控制），文中按 5s 量级表述。其余默认值本轮已对照 5.5.1 源码核实：`osPageCacheBusyTimeOutMills=1000`、`diskMaxUsedSpaceRatio=75`、`mappedFileSizeCommitLog=1GB`、`maxMessageSize=4MB`、`transactionCheckInterval=30s`、`transactionTimeOut=6s`、`transactionCheckMax=15`、`sendMessageThreadPoolNums=min(cores,4)`、`fileReservedTime=72h`、`timerMaxDelaySec=3d`；生产前仍建议以 `mqadmin getBrokerConfig` 的实际值为准。
2. **`fileReservedTime`**：5.5.1 `MessageStoreConfig.fileReservedTime = 72`（小时）。历史口径：4.x 参数页表格写 `120`、同页描述写"默认 72 小时"、FAQ 说"最多保存 3 天"，更早资料还有 48h 的说法；本文统一按 72h 写，升级/扩容时以 `getBrokerConfig` 实际值为准。
3. **单 Broker 十万级 TPS、同步双写"约低 10%"**：前者是工程量级（官方无统一基准），后者来自官方部署文档的定性描述，非严格 benchmark。
4. **5.5.1 弃用 DLedger 模式后的迁移路径**：release notes 未给迁移指南与移除时间表，本文的"按 Broker 组蓝绿"是工程建议，不是官方步骤。
5. **`mqadmin` 的 Controller 相关子命令**（如 `getControllerMetaData`、`getSyncStateSet`）随版本变化，本文未逐条核实命令名与参数，使用前以 `mqadmin -h` 为准。
6. **POP 的 invisibleTime 默认值、5.x PushConsumer `maxAttempts` 默认值**：不同 SDK/版本口径不一致，本文只描述机制不给具体默认值。

---

## 附：一页速记

**高可用**
1. 主从：`brokerId=0/1`，`ASYNC_MASTER` + `ASYNC_FLUSH` 是默认，**不能自动切换**；`SYNC_MASTER` 等 Slave ack，官方口径性能约低 10%。
2. DLedger：`DLedgerCommitLog` 把 CommitLog 换成 Raft 日志，≥3 副本、多数派 ack；4.5 引入，**5.5.1 弃用**。
3. Controller：5.0 引入，Controller（DLedger 或 jRaft 做元数据 Raft）管 SyncStateSet 与选主；数据面仍是原生 HA，2 副本即可。
4. Controller 默认 `allAckInSyncStateSet=false`、`inSyncReplicas=1` → 切换会丢未复制尾部；零丢失要显式开全确认，代价是可用性。
5. 手动切换用"人"换成本，DLedger 用"存储 ×3 + 延迟"换一致，Controller 用"控制面"换灵活性。

**可靠性**
6. 生产端只看 `SendStatus`：`SEND_OK` 才是按配置成功；`FLUSH_DISK_TIMEOUT`/`FLUSH_SLAVE_TIMEOUT`/`SLAVE_NOT_AVAILABLE` 都是"可能已写入"，重试会重复。
7. Broker 端两维：刷盘（内存→磁盘）× 复制（本机→副本）；只开一个挡不住另一类故障；全组掉电谁都挡不住。
8. 消费端：处理成功再 ack；失败进 `%RETRY%`，16 次后进 `%DLQ%`；顺序消费失败会阻塞队列。
9. 兜底：业务幂等 + 对账；RocketMQ 只承诺 at-least-once，不保证 exactly-once。

**堆积**
10. `Diff = brokerOffset - consumerOffset`（未消费总量），`Inflight = pullOffset - consumerOffset`（在途）；`LastTime` 停住比 Diff 上涨更早暴露"卡死"。
11. 四类原因：能力不足、卡住、突增、倾斜；处理顺序：扩消费者 → 优化单条 → 扩队列 → 迁 Topic → 重置位点（可丢才做）。
12. 扩队列后新队列从最新位点开始，**不补历史**；补历史要 `resetOffsetByTime`。

**容量/运维**
13. 单 Broker 十万级 TPS、ms 级延迟（1KB、异步刷盘口径）；磁盘 = CommitLog + ConsumeQueue（20B/条）+ Index，按副本数翻倍。
14. 堆不用太大，内存留给 PageCache；页缓存被冷读挤占会让所有 Topic 一起抖。
15. 升级 4.x→5.x：NameServer → Broker（Slave 先）→ Proxy → 客户端；DLedger 迁 Controller 要按组蓝绿；ACL 1.0 在 5.3.3 被移除。

**选型**
16. 业务消息/延迟/事务/重试死信 → RocketMQ；日志/流/回放/生态 → Kafka；复杂路由/多协议 → RabbitMQ；多租户/存算分离 → Pulsar。
17. 不该用 RocketMQ：百万级日志管道、永久保留重放、海量 Topic 多租户、纯 AMQP 路由、要求端到端 exactly-once。

**一句话**
> RocketMQ 的运维与选型，最终都落在同一个判断上：**你选的不是"哪个 MQ 更强"，而是"你愿意为切换时的丢数据窗口、平时的存储与延迟、出事后的排查成本，分别付多少"。**

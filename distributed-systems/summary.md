# 分布式系统常见面试题总结

> 一句话概括：分布式系统面试考的从来不是"背协议"，而是"你能不能为**部分失败、无全局时钟、网络分区**这三个物理现实说清楚：系统在哪里会出错、用什么机制把错误收敛到业务可接受的范围、以及这个收敛的代价由谁承担"。

预计阅读时间：大约 90 分钟

本文按面试真实提问顺序组织：理论地基 → 共识与复制 → 分布式事务 → 分布式锁 → 分布式 ID → 幂等 → RPC 与服务治理 → 限流熔断降级 → 分片与一致性哈希 → 时钟与顺序 → 分布式追踪 → 综合场景 → 快问快答。每题都给出**一句话结论 + 展开要点 + 追问方向**，机制细节交给专题，方便临场组织语言。Kafka 专属的副本与消息语义见 [Kafka 总结](../kafka/summary.md)，Redis 专属的锁实现与缓存治理见 [Redis 总结](../redis/summary.md)，本文只讲跨系统的通用机制与选型，不复述。

---

## 0. 怎么用这篇文档

### 0.1 答题四段式

面试官问"分布式锁怎么保证正确性"，答"用 Redis SETNX"只能拿到 30 分。用四段式：

| 层次 | 内容 | 作用 |
| --- | --- | --- |
| ① 结论 | 一句话给出判断 | 让面试官知道你有整体认知 |
| ② 机制 | 关键实现原理，2~4 个点 | 证明不是背的 |
| ③ 边界 | 什么时候不成立 / 代价是什么 | **区分中级和高级的分水岭** |
| ④ 实践 | 你在项目里怎么用、踩过什么坑 | 把知识变成经验 |

例：

> 分布式锁没有"绝对正确"的银弹。Redis 锁靠 `SET NX PX` + Lua 校验释放解决互斥与死锁，**但它的边界是"主从异步复制 + 过期时间"**——主节点加锁成功未同步就宕机，锁会丢；客户端 GC 停顿醒来时锁已过期，仍会并发写入。所以我的实践是分级：效率锁（防重复任务）用 Redisson + 看门狗 + 业务幂等；正确性锁（资金、库存）优先把约束下沉到资源端——唯一索引、乐观锁、fencing token，锁只用来降低冲突概率，而不是承担正确性。

### 0.2 面试官的四个考察层次

| 层次 | 典型问法 | 期望 |
| --- | --- | --- |
| 会不会用 | 分布式锁怎么写、ID 怎么生成、幂等怎么做 | 知道最小实现与常见方案 |
| 懂不懂原理 | CAP 的 C 到底是什么、Raft 怎么保证不丢已提交日志、Snowflake 为什么趋势递增 | 能讲清定义、规则与推导 |
| 能不能扛事 | 主从切换丢锁怎么办、消息重复消费怎么排查、时钟回拨怎么防 | 有故障预案，知道降级与兜底 |
| 有没有判断力 | 这个场景该用 TCC 还是消息最终一致、该不该上分布式事务 | 能说"不该用"的理由与取舍 |

### 0.3 阅读路线

| 读者 | 建议章节 |
| --- | --- |
| 初级（1 年内） | 1.1~1.2、4.2、5、6、13 快问快答 |
| 中级（1~3 年） | 1 全部、2.3~2.6、3、4.3~4.7、7、8、9 |
| 高级（3 年+） | 2.9 共识工程优化、3.7 Seata 边界、4.7 fencing、8.5 自适应、10、11、12 场景题 |
| 选型/架构 | 1.3~1.4、2.7~2.8、3.8、4.8、5.2、7.3、9.4，重点看每节的"边界"段落 |

### 0.4 本主题文档与目录

本主题按「一份总结 + 若干专题」组织，深入细节见下表（新增专题后请同步补充，并在专题文档开头加回本文的链接）：

| 专题 | 文件 | 一句话内容 |
| --- | --- | --- |
| CAP、BASE 与一致性模型：分布式系统的理论地基 | [cap-and-consistency-models.md](cap-and-consistency-models.md) | CAP/BASE/PACELC、一致性谱系、FLP、NWR、复制一致性 |
| 共识算法：从 Paxos 到 Raft 与 ZAB | [consensus-and-raft.md](consensus-and-raft.md) | Paxos/Raft/ZAB/Gossip、脑裂、etcd/ZK 工程实现 |
| 分布式事务：从 2PC 到 Seata 与消息最终一致性 | [distributed-transactions.md](distributed-transactions.md) | 2PC/3PC/XA、TCC、Saga、本地消息表、事务消息、Seata |
| 分布式锁：Redis、ZooKeeper 与 etcd 的实现与选型 | [distributed-locks.md](distributed-locks.md) | 三方案对比、Redlock 争议、fencing、续期、选型 |
| 分布式 ID：Snowflake、号段与 UUID 的取舍 | [distributed-id-generation.md](distributed-id-generation.md) | UUID/号段/Snowflake/时钟回拨/Leaf/UidGenerator |
| 幂等与去重：分布式系统的正确性防线 | [idempotency-and-dedup.md](idempotency-and-dedup.md) | 唯一索引/token/状态机/乐观锁/去重表、MQ 重复消费 |
| RPC 与服务治理：注册发现、负载均衡与无状态化 | [rpc-and-service-governance.md](rpc-and-service-governance.md) | RPC 原理、注册发现 CAP、负载均衡、分布式会话、Mesh |
| 限流、熔断与降级：分布式系统的过载保护 | [rate-limiting-and-circuit-breaking.md](rate-limiting-and-circuit-breaking.md) | 四种限流算法、分布式限流、熔断状态机、降级、自适应 |
| 一致性哈希与数据分片：分布、路由与扩容 | [consistent-hashing-and-sharding.md](consistent-hashing-and-sharding.md) | 一致性哈希/虚拟节点、16384 槽、分片键、扩容迁移 |
| 时钟与顺序：从 Lamport 时钟到 TrueTime 与 HLC | [clocks-and-ordering.md](clocks-and-ordering.md) | NTP/TrueTime、Lamport/向量/HLC、顺序性、时钟回拨 |
| 分布式追踪：Dapper 模型与 OpenTelemetry 实践 | [distributed-tracing.md](distributed-tracing.md) | Dapper 模型、上下文透传、OTel、采样 |
| 高频面试题速记（80% 场景版） | [interview-high-frequency.md](interview-high-frequency.md) | 只收约 80% 面试场景的高频题，面试前 15 分钟速览 |

本文目录：

1. 理论地基：CAP、BASE 与一致性模型
2. 共识与复制
3. 分布式事务
4. 分布式锁
5. 分布式 ID
6. 幂等与去重
7. RPC 与服务治理
8. 限流、熔断与降级
9. 分片与一致性哈希
10. 时钟与顺序
11. 分布式追踪
12. 综合场景题
13. 快问快答 40 题
14. 面试答题模板与反问
15. 参考资料

---

## 1. 理论地基：CAP、BASE 与一致性模型

### 1.1 CAP 的准确定义与「三选二」误区

**结论**：CAP 的三个字母有严格定义（Gilbert & Lynch 2002）——**C 是线性一致性（原子一致性），A 是"每个被非失败节点收到的请求都必须最终产生响应"，P 是"网络允许丢失任意多的节点间消息"**。正确读法是条件句：**分区发生时，C 与 A 二选一**，而不是设计时从三个里挑两个。

| 字母 | 论文定义 | 最容易答错的点 |
| --- | --- | --- |
| C | 所有操作存在一个全序，看起来像在单节点上逐个瞬间完成（线性一致） | **不是 ACID 的 C**（完整性约束），两者正交 |
| A | 非失败节点收到的每个请求都必须响应 | **不含延迟上界**，10s 后才响应也算"可用"；比"99.9% 可用"强得多 |
| P | 网络可以丢任意多消息 | P 是**环境属性**不是设计选项，分区会自己发生 |

「三选二」为什么误导：① 你无法选择"不要 P"，放弃 P 只是假设网络永远可靠；② 无分区时 C 与 A 完全可以同时满足（论文 §3.2 明确）；③ 真正的选型是"**分区时保 C（拒绝服务）还是保 A（返回可能陈旧的数据）**"。ZooKeeper/etcd 是 CP（少数派侧不可写），Eureka 是 AP（接受陈旧注册表），Cassandra 默认 PA/EL 但按操作可调。

**追问：CP 系统是不是完全不可用？** 不是。CP 只是分区时**少数派侧**不可用，多数派侧照常服务；且"CP"描述的是默认行为快照，不是每时每刻的一致性强度——ZK 的读由所连服务器本地服务，可能读到旧值（需 `sync()`），etcd 读默认线性一致但可显式 `serializable`。定义、证明思想实验与系统归类详见 [CAP 专题](cap-and-consistency-models.md) §2。

### 1.2 BASE：放弃强一致的工程翻译

**结论**：BASE = **Basically Available（基本可用）+ Soft state（软状态）+ Eventually consistent（最终一致）**，是对 CAP 中"分区时保 A"的工程化表述：允许损失部分可用性（响应变慢、功能降级）、允许中间状态存在、保证最终收敛。

与 ACID 的关系不是对立而是**分层**：单库内仍然 ACID，跨库/跨服务退到 BASE。代价必须主动说：最终一致意味着**中间态会被读到**（订单已创建但积分未到账），需要业务容忍 + 对账兜底，而不是"上了 MQ 就自动一致"。详见 [CAP 专题](cap-and-consistency-models.md) §3。

### 1.3 PACELC：CAP 没说的另一半权衡

**结论**：PACELC（Abadi）补上了 CAP 的盲区——**if Partition, choose A or C; Else, choose Latency or Consistency**。即使没有分区，复制延迟与一致性也在互相拉扯：同步复制保一致但延迟高，异步复制延迟低但可能读到旧值。

| 系统 | 归类 | 含义 |
| --- | --- | --- |
| ZooKeeper / etcd / HBase | PC/EC | 分区保 C，平时也保 C（牺牲延迟） |
| Eureka / Cassandra（默认）/ Dynamo | PA/EL | 分区保 A，平时保低延迟 |
| MongoDB / Cassandra（QUORUM） | 可调 | 按 writeConcern/readConcern 或 consistency level 逐操作选 |

**追问：为什么面试要主动提 PACELC？** 因为它说明你理解"一致性不是开关而是旋钮"——读写分离、缓存双写、跨机房复制的延迟问题都发生在"无分区"的平时，CAP 解释不了，PACELC 才能。详见 [CAP 专题](cap-and-consistency-models.md) §4。

### 1.4 一致性模型谱系

**结论**：一致性模型是"合法历史的集合"，从强到弱：**严格可串行化 → 线性一致 → 顺序一致 → 因果一致 → 最终一致**，越强约束越多、实现代价越高。

| 模型 | 保证 | 不保证 | 典型实现 |
| --- | --- | --- | --- |
| 严格可串行化（Strict Serializability） | 多个对象的操作像单个原子事务生效，且**尊重实时顺序**（可串行化 + 实时） | — | Spanner（外部一致性）、etcd 多 key 事务 |
| 线性一致（Linearizability） | 每个操作像在 invocation 与 response 之间某瞬间完成，**尊重实时顺序** | — | etcd 默认读、Raft ReadIndex、单机锁 |
| 顺序一致（Sequential） | 存在一个全局顺序，且与**每个进程内部**的顺序一致 | 不尊重跨进程实时顺序 | ZK 写路径（zxid 全序） |
| 因果一致（Causal） | 有因果关系（happens-before）的操作保序 | 并发操作可任意序 | COPS、向量时钟系统 |
| 最终一致（Eventual） | 停止写入后，副本**最终**收敛到同一值 | 收敛前读到什么都可能 | DNS、Gossip、异步复制 |

补充一层：**会话保证**（读己之写、单调读、单调写、写随读动）比最终一致强、比因果一致弱，是工程上性价比最高的档位——读写分离"写后立刻读走主库"就是读己之写。谱系的精确定义、图示与 Jepsen 判定见 [CAP 专题](cap-and-consistency-models.md) §5.7。

**追问：线性一致和顺序一致差在哪？** 差在"实时顺序"。顺序一致允许把两个并发写排成任意全局序（只要各进程内部序不变）；线性一致 additionally 要求：写完成之后的读必须看到该写。面试能说出"实时顺序"四个字就到位了。

### 1.5 FLP 不可能性：一句话

**结论**：FLP（Fischer/Lynch/Paterson 1985）——**在异步网络中，确定性共识算法即使只容忍一个节点崩溃，也无法保证一定终止**。它否定的是活性（liveness），不是安全性（safety）。

工程绕过方式：引入**部分同步假设**（超时）或**随机化**——Raft 的随机选举超时、Paxos 的活锁重试都是"用概率换终止"。FLP 与 CAP 的区别：CAP 说分区时 C/A 互斥，FLP 说异步下共识可能永远不结束；两者不矛盾，共同划定了理论天花板。详见 [CAP 专题](cap-and-consistency-models.md) §6。

### 1.6 Quorum NWR：W+R>N 的机制与边界

**结论**：N 副本、写成功需 W 个确认、读成功需 R 个响应；**W+R>N 时读写 quorum 必然相交**，读到的副本里至少有一个持有最新已完成的写——这是"读到最新写"的机制基础（Dynamo/Cassandra）。

但必须主动说边界：**W+R>N ≠ 线性一致**。① 并发写没有全序，相交副本可能持不同版本，需冲突解决（LWW/向量时钟）；② sloppy quorum + hinted handoff 把写暂存到非责任节点，quorum 相交前提被破坏；③ 读修复（read repair）是异步的，读的瞬间仍可能返回旧值。NWR 推导、四个反例与 Cassandra 一致性级别速查见 [CAP 专题](cap-and-consistency-models.md) §7；异步/半同步/同步复制与读写分离延迟见该专题 §8。

**追问：W=N、R=1 是什么语义？** 写最强（全部确认）、读最弱（任一副本），写慢读快，且任一副本挂掉就不可写——适合读多写少、能容忍写不可用的场景。反过来 W=1、R=N 是 Dynamo 式"always writeable"。

---

## 2. 共识与复制

### 2.1 为什么需要共识：复制状态机

**结论**：高可用的本质是**复制**，复制的本质是**让所有副本对"操作顺序"达成一致**——这就是共识（consensus）。复制状态机（Replicated State Machine）模型：每个副本维护相同日志，按相同顺序执行相同命令，则状态必然相同。共识算法负责"日志的顺序与内容"，状态机负责"执行"。

**追问：主从异步复制为什么不算共识？** 因为主库写完即返回、不等从库确认，主库宕机时未同步的写会丢——副本间没有对"哪些写已提交"达成一致。共识用多数派确认把"已提交"变成不可丢失的承诺。

### 2.2 Paxos 两阶段：一句话

**结论**：Basic Paxos 两阶段——**Prepare**（proposer 向多数派要承诺：不再接受编号更小的提案，并带回已接受的最大编号值）→ **Accept**（若收到多数派承诺，用带回的最大编号值或自己的值发起接受请求，多数派接受即选定）。Multi-Paxos 选一个稳定 leader 跳过 Prepare，把两阶段摊薄成一阶段，是工程常态。

Paxos 的难点不在协议而在**活锁**（两个 proposer 互相抢占编号）与**工程化**（日志空洞、成员变更、快照）。面试一句话答出"多数派 + 编号 + 两阶段"即可，深挖交给 [共识专题](consensus-and-raft.md) §2。

### 2.3 Raft：选举、日志复制与安全性

**结论**：Raft 把共识拆成三个可独立理解的子问题——**领导者选举、日志复制、安全性**，用"强 leader + 日志只从 leader 流向 follower"换取可理解性。等价于 Multi-Paxos，但状态空间小得多。

```mermaid
sequenceDiagram
    participant F as Follower
    participant C as Candidate
    participant L as Leader
    Note over F: 选举超时（随机 150~300ms）未收到心跳
    F->>C: term++，投自己，发 RequestVote
    C->>L: 获多数派选票 → 成为 leader
    L->>F: 心跳（空 AppendEntries）维持权威
    Note over L: 客户端写请求
    L->>L: 追加本地日志（index, term, cmd）
    L->>F: AppendEntries（prevLogIndex/prevLogTerm 一致性检查）
    F-->>L: 匹配则追加并 ACK；不匹配则拒绝
    L->>L: 多数派 matchIndex ≥ N 且 log[N].term == currentTerm → commitIndex = N
    L->>F: 后续 AppendEntries 携带 leaderCommit，follower 应用日志
```

三条主线速记：

| 子问题 | 关键规则 |
| --- | --- |
| 选举 | term 单调递增；每节点每 term 最多投一票（持久化）；**随机超时**避免瓜分选票；多数派当选 |
| 日志复制 | AppendEntries 带 prevLogIndex/prevLogTerm 做一致性检查；不匹配则 leader 递减 nextIndex 重试；follower 删除冲突后缀 |
| 安全性 | **选举限制**：candidate 日志必须至少和多数派一样新（先比最后一条 term，再比 index）；**leader 只追加不覆盖**；**只直接提交当前 term 的日志**，旧 term 日志随当前 term 日志提交而间接提交 |

Raft 的五条安全性质（Election Safety / Leader Append-Only / Log Matching / Leader Completeness / State Machine Safety）是面试深挖的锚点，选举与复制见 [共识专题](consensus-and-raft.md) §3~4，逐条证明与 Figure 8 反例见 §5。

**追问：为什么不能直接提交旧 term 的日志？** 论文 Figure 8：旧 term 日志即使已复制到多数派，仍可能被新 leader 覆盖——因为新 leader 可能没看到它。只有当前 term 的日志复制到多数派后，选举限制才保证后续 leader 必然包含它，旧日志随之安全。这是 Raft 最精妙也最容易答错的一条。

### 2.4 ZAB 对照

**结论**：ZAB（ZooKeeper Atomic Broadcast）是为主备（primary-backup）架构设计的原子广播协议，与 Raft 同属多数派共识，但多了显式的**恢复阶段**：新 leader 必须先与多数派同步（补齐/截断事务）、提交 NEW_LEADER 提案后才能广播新事务。

| 维度 | Raft | ZAB |
| --- | --- | --- |
| 事务标识 | (term, index) 二元组 | **zxid：64 位 = 高 32 位 epoch + 低 32 位 counter** |
| 阶段划分 | 选举与复制交织 | 明确分恢复（leader activation）与广播两阶段 |
| 日志方向 | leader → follower | leader → follower（同） |
| 读语义 | 默认线性一致（ReadIndex） | 读由所连服务器本地服务，**可能陈旧**（需 sync()） |
| 典型系统 | etcd、Consul、TiKV、Kafka KRaft | ZooKeeper |

epoch 与 Raft 的 term 同构：都是"领导任期"的 fencing 编号，旧 leader 的提案带着旧 epoch，会被多数派拒绝。zxid 结构与恢复流程的官方依据（ZooKeeper Internals）见 [共识专题](consensus-and-raft.md) §9。

### 2.5 Gossip：最终一致的传播

**结论**：Gossip 是**去中心化、最终一致**的状态传播协议：每个节点周期性随机挑几个邻居交换状态，O(log N) 轮收敛。适合**成员管理、故障检测、元数据 dissemination**，不适合需要强一致的决策。

典型：Redis Cluster 用 gossip 传播节点状态与槽位表（见 [Redis 总结](../redis/summary.md) §5.3）；SWIM 协议用 ping / ping-req / suspicion 机制做大规模故障检测（Consul/Serf）。代价：收敛有延迟、消息冗余、无法保证"所有节点同时看到同一视图"。SWIM 机制与收敛推演见 [共识专题](consensus-and-raft.md) §10。

### 2.6 脑裂与 quorum

**结论**：脑裂（split-brain）= 网络分区后两侧各自选出 leader、各自接受写，恢复后数据分歧。**防脑裂的根本手段是多数派 quorum + 任期 fencing**：任何决策需要多数派确认，而两个多数派必然相交，所以同一 term 不可能有两个合法 leader；少数派侧拒绝写。成因与防线推演见 [共识专题](consensus-and-raft.md) §11。

| 手段 | 机制 |
| --- | --- |
| 多数派 quorum | 2f+1 节点容忍 f 故障；选举与提交都需多数派 |
| term / epoch fencing | 旧 leader 带着过期 term 的请求被拒绝 |
| 第三方仲裁 | 哨兵/仲裁节点决定哪侧继续服务（Redis Sentinel，见 [Redis 总结](../redis/summary.md) §5.2） |
| 资源端 fencing | 存储侧拒绝旧 token 写入（见 4.7） |

**追问：3 节点集群挂 1 个和挂 2 个分别怎样？** 挂 1 剩 2（多数派）仍可读写；挂 2 剩 1 不足多数派，**拒绝写**（CP 取舍）。这就是"奇数节点"的原因：4 节点多数派是 3，容忍故障数与 3 节点相同（都是 1），多一台只增加成本不增加容错。

### 2.7 ZooKeeper vs etcd 选型

**结论**：两者都是 CP 协调服务，选型主要看**生态与数据模型**，不是"谁更强"。

| 维度 | ZooKeeper | etcd |
| --- | --- | --- |
| 共识 | ZAB | Raft |
| 数据模型 | 树形 znode（临时/顺序节点） | 扁平 KV + MVCC（全局 revision） |
| 存活语义 | session 绑定临时节点 | lease（TTL）绑定 key，KeepAlive 续租 |
| watch | 一次性触发（3.6+ 持久 watch） | 基于 revision 的增量流，可从历史重放 |
| 读一致性 | 本地读可能陈旧 | 默认线性一致，可 serializable |
| 生态 | Java/Dubbo/Hadoop/Kafka（旧） | K8s/Go/云原生 |
| 典型用途 | 分布式锁、leader 选举、配置、命名 | K8s 元数据、锁、选举、服务发现 |

锁场景的三方案（含 Redis）对比与 fencing 细节见 [分布式锁专题](distributed-locks.md) §7；注册发现场景的 CAP 分析见 [RPC 专题](rpc-and-service-governance.md) §4。

### 2.8 Kafka 的选择：ISR 与 KRaft

**结论**：Kafka **数据副本不用多数派 quorum，而用 ISR**（f+1 副本容忍 f 故障，写入 ISR 全部即 committed），换取更高吞吐；**元数据则用 Raft**（KRaft，4.0 起仅 KRaft）。这是"按数据语义选一致性"的示范：消息流要吞吐，元数据要强一致。

ISR/HW/LEO、Leader Epoch、acks × min.insync.replicas 组合、ELR 等 Kafka 专属机制**本文不复述**，见 [Kafka 总结](../kafka/summary.md) §4（副本与一致性）与 §2.4（KRaft）。面试被问"Kafka 为什么不用 Raft"时，答"ISR 只需 f+1 副本、写入延迟取决于当前同步集合而非固定多数派，吞吐更高；代价是 ISR 收缩时可靠性下降，所以配 min.insync.replicas 兜底"即可。

### 2.9 共识的工程优化（高级加分项）

**结论**：论文 Raft 到生产 Raft 之间有一层工程优化，面试能说出名字与动机就超过大多数候选人：

| 优化 | 解决什么 | 机制一句话 |
| --- | --- | --- |
| Pre-Vote | 分区恢复后旧节点反复发起选举扰动集群 | 先预投票确认能赢再真正 term++ |
| CheckQuorum | 旧 leader 不知道自己已被取代，提供陈旧读 | leader 定期检查多数派心跳，不足则主动退位 |
| ReadIndex | 线性一致读不必写日志 | 记录 commitIndex → 一轮心跳确认多数派领导权 → 等 apply ≥ readIndex → 本地读 |
| LeaseRead | ReadIndex 每次一轮心跳仍有开销 | 在 leader lease 有效期内免心跳确认（牺牲一点正确性换性能） |
| Multi-Raft | 单 Raft 组吞吐天花板 | 数据分片成多个 Raft 组并行（TiKV 每 Region 一组、CockroachDB 每 Range 一组） |

ReadIndex 的完整步骤（含"新 leader 必须先提交一条当前 term 的 no-op 日志"这个易错点）出自 Ongaro 博士论文 §6.4，etcd/TiKV 实现细节见 [共识专题](consensus-and-raft.md) §8。

---

## 3. 分布式事务

### 3.1 为什么本地事务不够

**结论**：本地 ACID 的物理边界是**单库单连接**；跨库、跨服务、跨消息源时，三个经典失败窗口必然出现：① 服务 A 成功、服务 B 失败；② DB 写成功、MQ 发送失败；③ 调用超时——**超时 = 结果未知，不是失败**。分布式事务要解决的就是"多个独立资源的操作要么都生效、要么都补偿"。

两条路线：**刚性事务**（2PC/XA，强一致、低吞吐）与**柔性事务**（TCC/Saga/消息最终一致，BASE、高吞吐、需兜底）。问题定义与失败窗口推演见 [分布式事务专题](distributed-transactions.md) §1。

### 3.2 2PC / XA 与三个致命伤；3PC 为什么救不了

**结论**：2PC = **prepare 投票 + commit 执行**：协调者问所有参与者"能否提交"，全票 yes 才发 commit。三个致命伤：

| 致命伤 | 机制 |
| --- | --- |
| 同步阻塞 | prepare 后参与者持有资源锁等待 commit，协调者慢则全局慢 |
| 协调者单点 | 协调者宕机，参与者悬停在 prepare 状态（锁不释放） |
| 二阶段不一致 | commit 指令只发到部分参与者时网络分区 → 一部分提交一部分没提交 |

3PC 插入 CanCommit 阶段并给参与者加**超时自动提交**，缓解阻塞，但**网络分区下超时自动提交仍会导致不一致**——它没有解决"分区两侧各自决策"的根本问题。XA 是 2PC 的数据库标准接口（MySQL `XA START/END/PREPARE/COMMIT`），吞吐低、锁窗口长，适合单应用多库低并发强一致。协议细节与 MySQL 8.0 XA 限制清单见 [分布式事务专题](distributed-transactions.md) §2。

**追问：协调者单点怎么解？** 把协调者本身做成共识集群——Seata 2.0 的 Raft 存储模式正是此思路（3.7），"3PC 救不了分区、共识才能"。

### 3.3 TCC 与三大坑

**结论**：TCC = **Try（预留资源，不是直接扣减）/ Confirm（使用预留）/ Cancel（释放预留）**，把一致性责任从数据库上移到业务层，无 DB 长锁、吞吐高，代价是**每个服务写三个接口 + 防御三大坑**：

| 坑 | 场景 | 防御 |
| --- | --- | --- |
| 空回滚 | Try 没到（网络丢/超时），Cancel 先到 | Cancel 发现无 Try 记录 → 记录"已回滚"并返回成功 |
| 悬挂 | Cancel 比 Try 先到，Try 随后才到 | Try 执行前检查"已回滚"标记，有则拒绝执行 |
| 幂等 | Confirm/Cancel 被重试 | 去重表/唯一键 + 状态判断，重复执行直接返回 |

三大坑的时序图与防御代码见 [分布式事务专题](distributed-transactions.md) §3；幂等防御的通用手法见 [幂等专题](idempotency-and-dedup.md) §3、§7。

### 3.4 Saga：补偿与隔离

**结论**：Saga = **正向操作序列 T1…Tn + 失败时反向补偿 C(n-1)…C1**，每步是独立本地事务，长流程拆短事务，吞吐高。分编排式（中央状态机驱动，Seata Saga/Temporal）与协同式（事件驱动，各服务监听）。

**最大边界：缺乏隔离性**——中间态对外可见，可能脏写/丢失更新。对策：语义锁（业务字段标记"处理中"）、版本号/乐观锁、把不可逆操作（发短信、扣外部积分）放到最后或设计预防。补偿必须**幂等**且尽量可交换。详见 [分布式事务专题](distributed-transactions.md) §4。

### 3.5 本地消息表 / Transactional Outbox

**结论**：把"业务写"与"待发消息"放进**同一个本地事务**，后台任务（定时扫描或 CDC/binlog 订阅）投递到 MQ，消费端幂等——将"DB 与 MQ 的原子性"转化为"**至少一次投递 + 幂等消费**"。这是互联网最主流的最终一致方案，比分布式事务简单可靠。

代价：消息表膨胀要归档、投递有延迟、消费端必须幂等。与 Kafka 的 outbox + Debezium 组合见 [Kafka 总结](../kafka/summary.md) §7.6；表设计与可运行示例见 [分布式事务专题](distributed-transactions.md) §5。

### 3.6 RocketMQ 事务消息

**结论**：RocketMQ 事务消息 = **half 消息（对消费者不可见）→ 执行本地事务 → commit/rollback → broker 回查**。本地事务成功则 commit 让消息可见，失败则 rollback 丢弃；producer 宕机/超时未决时，broker 定期**回查**producer group 的事务状态。

与 Kafka 事务的本质区别（高频对比）：RocketMQ 事务消息解决"**DB 本地事务 + 发消息**"的原子性（业务场景）；Kafka 事务解决"**多分区写入 + 消费位点**"的原子性（Kafka→Kafka 流处理），**不覆盖外部 DB**。两者都不能保证消费端副作用恰好一次——端到端靠幂等。half/op 双 topic 与回查线程源码见 [分布式事务专题](distributed-transactions.md) §6；Kafka 事务边界见 [Kafka 总结](../kafka/summary.md) §7。

### 3.7 Seata AT 与全局锁

**结论**：Seata AT 是**低侵入的自动补偿模式**：一阶段解析 SQL、记录 before/after image 到 `undo_log`、注册分支并获取**全局锁**、本地事务直接提交（释放本地锁）；二阶段提交则异步删 undo_log，回滚则用 before image 生成反向 SQL 补偿（先校验 after image == 当前值，检测脏写）。

| 关键点 | 说明 |
| --- | --- |
| 全局锁 | 防止两个 Seata 全局事务同时改同一行（写隔离）；**防不住绕过 Seata 的写** |
| 默认隔离 | 全局**读未提交**；需要读已提交时用 `SELECT FOR UPDATE` 代理（会拿全局锁） |
| TC 高可用 | 2.0 起 **Raft 存储模式**：TC 自带共识复制，决议与锁状态走 Raft 日志，不再只靠外部 db/redis |
| 2.x 演进 | 2.1 支持 RocketMQ 事务消息、2.2 NamingServer、2.3 gRPC 通信、2.4 Raft 注册到 NamingServer |

**版本注**：2.0.0 在 GitHub 标注 Not Apache release（进入 Apache 孵化器前的版本），引用时注明。AT 全流程 mermaid、源码锚点、隔离级别与脏写边界见 [分布式事务专题](distributed-transactions.md) §7；2.x 版本演进以官方 release notes 核实（该专题 §7.7）。

### 3.8 选型口诀与总表

**口诀**：**强一致 XA，低侵入 AT，资金 TCC，长流程 Saga，DB-MQ 消息表/事务消息，跨企业通知 + 对账。**

| 方案 | 一致性 | 吞吐 | 侵入 | 隔离 | 适用 |
| --- | --- | --- | --- | --- | --- |
| XA/2PC | 强 | 低 | 低 | DB 锁 | 单应用多库、低并发 |
| Seata AT | 最终（默认读未提交） | 中高 | 低 | 全局锁 | 常规微服务、存量改造 |
| TCC | 最终 | 高 | **高** | 业务预留 | 资金/库存核心链路 |
| Saga | 最终 | 高 | 中 | **无** | 跨多服务长流程 |
| 本地消息表 | 最终 | 高 | 中 | 无 | DB→MQ 可靠事件 |
| 事务消息 | 最终 | 高 | 中 | 无 | DB→MQ（不自建表） |
| 最大努力通知 | 弱（对账收敛） | 最高 | 低 | 无 | 跨企业/支付回调 |

**资深立场**：多数"必须强一致"的诉求拆开后是"不能超卖/不能重复扣款"——那是**约束与幂等**问题，用预留 + 唯一键就能解，不必上 XA。任何柔性方案都要回答三问：中间态被读到怎么办、补偿失败怎么办、极端场景谁发现（对账）。决策树与选型三问见 [分布式事务专题](distributed-transactions.md) §9；对账兜底见该专题 §8。

---

## 4. 分布式锁

### 4.1 锁解决什么：效率锁 vs 正确性锁

**结论**：分布式锁解决**跨进程互斥**。选型前先问一个问题：**锁失效会不会损坏数据/资损？** 不会 → 效率锁（防重复任务、缓存重建），Redis 足够；会 → 正确性锁，必须 CP 锁或把约束下沉到资源端（fencing/唯一索引/乐观锁）。这个分级是 [分布式锁专题](distributed-locks.md) §1.3 的核心，也是面试判断力的体现。

### 4.2 Redis 最小实现

**结论**：`SET lock:order:123 <uuid> NX PX 30000` 加锁（原子地"不存在才设置 + 过期"），释放用 **Lua 校验持有者再删**（避免误删别人的锁）。三个为什么：value 放 uuid 防误删、NX+PX 必须一条命令（SETNX+EXPIRE 两步会死锁）、校验+删除必须 Lua 原子（GET 后 DEL 中间锁会过期）。

完整代码、常见错误清单与续期见 [Redis 总结](../redis/summary.md) §7，本文不复述。

### 4.3 主从丢锁与 Redlock 争议

**结论**：Redis 主从**异步复制**——主节点加锁成功但未同步就宕机，从节点升主后锁丢失，两个客户端同时持锁。Redlock 想用 **5 个独立 master 的多数派（≥3）** 解决，但 **Kleppmann 批评它依赖各节点本地时钟、无法防 GC/网络停顿**，不满足严格安全性。**antirez 的反驳**：① Redlock 不需要绝对时钟同步，只需各进程以相近速率计量相对时间（半同步模型）；② 承认 Redis 应改用单调时钟；③ 认为资源端无法校验时恰恰需要强互斥锁（Redlock 属于此类），资源端有其他保护时才可用弱锁——与"Redlock 只适合效率场景"相反。Redisson 已废弃 `RedissonRedLock`。

**面试一句话**：Redlock 解决的是主从丢锁，但引入时钟依赖、且不提供 fencing；正确性升级方向是 CP 锁或 fencing，不是 Redlock。两个攻击时序与 antirez 反驳要点见 [分布式锁专题](distributed-locks.md) §3；Redis 侧口径见 [Redis 总结](../redis/summary.md) §7.4。

### 4.4 Redisson 看门狗

**结论**：固定 TTL 有两难（太短提前释放、太长宕机后不可用），Redisson Watch Dog 解决：加锁默认 TTL **30s**，后台每 **10s（TTL/3）** 检查若仍持有则重置为 30s；客户端宕机 → 续期停止 → 锁 30s 内自动释放。**显式指定 leaseTime 则不续期**（代表你确定业务上限）。

看门狗的边界（续期失败、主从切换仍丢锁）见 [分布式锁专题](distributed-locks.md) §4.4；与 [Redis 总结](../redis/summary.md) §7.3 口径一致。

### 4.5 ZooKeeper：临时顺序节点

**结论**：在锁路径下创建**临时顺序节点**，序号最小者持锁；其余节点**只 watch 前驱**（不是父节点，避免羊群效应）；前驱删除（释放或 session 超时）即被唤醒。session 断开 → 临时节点自动删除 → 锁自动释放，**不依赖客户端时钟**。

CP 优势：写走 ZAB 多数派，主从切换不丢锁。陷阱：GC 停顿导致 session 过期，锁仍会被释放——CP 解决"锁丢失"，不解决"过期后仍写"（4.7）。Curator 源码路径与羊群效应推演见 [分布式锁专题](distributed-locks.md) §5。

### 4.6 etcd：lease + revision + Txn

**结论**：etcd 锁三原语——**lease（TTL 租约，KeepAlive 续期，到期 key 自动删）+ 全局单调 revision + Txn（CAS：CreateRevision==0 才创建）**。`concurrency.Mutex` 用 Txn 抢锁、用 `waitDeletes` watch 前驱 revision 实现公平等待。与 ZK 同构但租约是显式对象（一个 lease 可挂多个 key），revision 天然可当 fencing token。

Session/KeepAlive、可重入性与 IsOwner 易错点见 [分布式锁专题](distributed-locks.md) §6。

### 4.7 fencing token：正确性的最后一道防线

**结论**：**任何基于过期时间的锁都无法单靠自身保证正确性**——客户端拿到锁后 GC 停顿/网络延迟，醒来时锁已过期但它不知道，仍会写资源。fencing token = **单调递增版本号**，每次持锁写入都带上它，**资源端拒绝旧 token 的写入**。

| 方案 | token 来源 |
| --- | --- |
| ZooKeeper | zxid / 顺序节点序号 |
| etcd | 全局 revision |
| Redis | 无原生单调 token，需外部 INCR 或独立发号 |

fencing 与乐观锁/分布式事务的关系、工程落地代价见 [分布式锁专题](distributed-locks.md) §8。**面试立场**：正确性场景优先资源端约束（唯一索引/乐观锁/fencing），锁降级为效率锁。

### 4.8 三方案对比与选型

| 维度 | Redis（Redisson） | ZooKeeper（Curator） | etcd（concurrency） |
| --- | --- | --- | --- |
| CAP | AP | CP | CP |
| 性能 | 最高（10万+ ops/s 量级） | 中（写走多数派+fsync） | 中 |
| 互斥原语 | SET NX / hash Lua | 临时顺序节点最小序号 | Txn CreateRevision==0 |
| 释放 | TTL + 看门狗 | session 超时删节点 | lease 过期删 key |
| 公平性 | 默认非公平，fairLock 可选 | 天然 FIFO | 天然 FIFO |
| 主从切换丢锁 | **会** | 不会 | 不会 |
| GC 误释放 | 会 | 会（session 过期） | 会（lease 过期） |
| 适用 | 效率锁、高并发、已有 Redis | 正确性锁、Java 生态 | 正确性锁、Go/K8s、需 fencing |

选型决策树与三个常见误区（"CP 锁就绝对安全""Redis 锁不能用""Redlock 是升级版"）见 [分布式锁专题](distributed-locks.md) §7。

---

## 5. 分布式 ID

### 5.1 需求维度

**结论**：一个 ID 要同时满足五个维度，且彼此冲突：**全局唯一、趋势递增（MySQL 聚簇索引友好）、高可用、低延迟、长度/安全（不可推测业务量）**。无中心（本地生成）与有序（依赖时间/中心）天然矛盾，选型就是在这五维里取舍。

为什么趋势递增重要：InnoDB 二级索引叶子节点存主键值，随机主键（UUIDv4）导致**页分裂与碎片**、写放大；趋势递增让插入集中在 B+ 树右侧。维度冲突与本地/远程取号对照见 [分布式 ID 专题](distributed-id-generation.md) §1。

### 5.2 四方案对照

| 方案 | 唯一性 | 有序性 | 可用性 | 性能 | 主要代价 |
| --- | --- | --- | --- | --- | --- |
| UUIDv4 | 本地随机，极高 | **无序** | 最高（无中心） | 最高 | 128 位/36 字符，索引不友好 |
| UUIDv7 | 时间戳+随机 | **趋势递增** | 最高 | 最高 | 128 位，仍比 long 宽 |
| 号段（Leaf-segment） | DB 段内自增 | 递增 | 高（双 buffer） | 高（本地取号） | 依赖 DB，重启丢段 |
| Redis INCR | 原子自增 | 递增 | 中 | 高 | 持久化/主从切换可能重复 |
| Snowflake | 时间+节点+序列 | 趋势递增 | 高（本地生成） | 最高 | **时钟回拨**、workerId 分配 |

号段双 buffer（当前段消费到阈值时异步预取下一段，避免 DB 抖动阻塞取号）、Redis INCR 的持久化软肋见 [分布式 ID 专题](distributed-id-generation.md) §3~4。

### 5.3 Snowflake 结构与时钟回拨

**结论**：Snowflake 64 位 = **1 符号 + 41 毫秒时间戳 + 10 节点 + 12 序列**。时间戳在最高位保证趋势递增；41 位 ≈ **69.7 年**（从 twepoch 起算，原始 2010 起点用到约 2080）；10 位 = 1024 节点（原始 5 datacenter + 5 worker）；12 位 = **4096 个/毫秒/节点**，单节点理论峰值 409.6 万/s。

```text
id = ((timestamp - twepoch) << 22) | (datacenterId << 17) | (workerId << 12) | sequence
```

**时钟回拨是最大软肋**：NTP 步进、闰秒、VM 暂停都可能让时间倒退，直接生成会**重复 ID**。处理策略：回拨小（如 ≤5ms）→ 等待追上；回拨大 → 拒绝发号 + 告警，或切换备用 workerId；**绝不盲目生成**。位分配可定制（UidGenerator 切成 28+22+13，秒级时间换节点容量）。结构逐段拆解、容量计算、原始 IdWorker.scala 位移常量与回拨处理见 [分布式 ID 专题](distributed-id-generation.md) §5。

### 5.4 UUIDv7：时间有序的救赎

**结论**：**UUIDv7 属 RFC 9562（2024-05，obsoletes RFC 4122）**，共 **128 位 = 48 位 Unix 毫秒时间戳 + 4 位版本（7）+ 2 位 variant + 74 位随机（rand_a 12 + rand_b 62）**（可选部分用作亚毫秒计数器保证单调）。它让 UUID 兼具"无中心本地生成"与"趋势递增索引友好"，是 UUIDv4 在 DB 主键场景的现代替代；存储用 `BINARY(16)` / `UUID_TO_BIN` 而非 36 字符串。布局与 Java 示例见 [分布式 ID 专题](distributed-id-generation.md) §2.2。

### 5.5 Leaf 与 UidGenerator：一句话

**结论**：**Leaf-snowflake**（美团）用 ZooKeeper 顺序节点分配 workerId + 本地缓存 + 启动时钟校验，解决"workerId 怎么分、回拨怎么防"；**UidGenerator**（百度）用 RingBuffer 预生成 + **借未来时间** + CacheLine 填充伪共享，把发号做成无锁高吞吐。两者对时钟回拨态度不同：Leaf 检测拒绝；UidGenerator Default 抛异常拒绝、Cached 借未来时间。详见 [分布式 ID 专题](distributed-id-generation.md) §6。

---

## 6. 幂等与去重

### 6.1 为什么必须幂等

**结论**：分布式里**超时 = 结果未知**，重试是常态；重复请求有四个来源：用户重复提交、RPC 超时重试、MQ 至少一次投递（重平衡/重投）、对账补偿。**幂等 = 同一操作执行一次与执行多次对状态和副作用的影响相同**——它是分布式正确性的防线，不是可选优化。

天然幂等：`SELECT`、`SET x=5`、`DELETE WHERE id=1`；非幂等：`INCR`、`INSERT`（无唯一键）、`UPDATE balance=balance-100`。HTTP 语义（RFC 9110）：GET/PUT/DELETE 幂等，POST 不幂等。定义与分类见 [幂等专题](idempotency-and-dedup.md) §1~2。

### 6.2 五板斧对照

| 方案 | 机制 | 适用 | 边界 |
| --- | --- | --- | --- |
| 唯一索引 | 业务唯一键 INSERT，冲突即跳过 | 创建类（订单号、流水号） | 分库分表下唯一键要含分片键 |
| Token | 申请 → 携带 → **原子校验并删除**（Redis GETDEL/Lua 或 DB DELETE 影响行数） | 表单防重提交 | 先删后执行 vs 先执行后删的取舍 |
| 状态机 | 条件更新 `UPDATE ... WHERE status=A`，影响行数=0 即已处理 | 订单流转 | 防不住"流转内的副作用" |
| 乐观锁 | `version` CAS，`WHERE version=old` | 余额/库存扣减 | ABA、高冲突重试风暴 |
| 去重表 | 唯一键记录 + **与业务同事务** | MQ 消费、通用 | 跨库时原子性难保证 |

各方案的代码、原子性关键与踩坑清单见 [幂等专题](idempotency-and-dedup.md) §3~6；接口层 Idempotency-Key（Stripe 风格四要素）见该专题 §9。

### 6.3 MQ 消费幂等

**结论**：MQ 默认 at-least-once，消费幂等三板斧：**① 业务唯一键 + DB 唯一索引；② Redis SETNX 去重键 + TTL；③ 状态机校验**。两条铁律：**去重键来自业务（订单号），不能用 msgId/offset**（重放/跨集群会变）；**去重与业务结果同事务提交**（或消费-去重原子模式），否则"去重成功但业务失败"会永久丢处理。

Kafka 侧重复来源（生产重试、重平衡、offset 提交失败）与幂等消费见 [Kafka 总结](../kafka/summary.md) §8.2；消费与去重原子性的三种模式见 [幂等专题](idempotency-and-dedup.md) §8。

### 6.4 锁 ≠ 幂等

**结论**：**锁只防并发，不防重复**。锁释放后（或过期后）重试/重复消息仍会再次执行；GC 停顿让锁过期后两个客户端同时进入临界区。正确组合是"**锁内去重检查 + 同事务落键**"——锁降低冲突概率，幂等承担正确性。

这也是 4.1"效率锁 vs 正确性锁"分级的另一面：与其追求锁的绝对正确，不如让业务幂等。推演与组合代码见 [幂等专题](idempotency-and-dedup.md) §7。

---

## 7. RPC 与服务治理

### 7.1 RPC 调用链

**结论**：RPC 卖的是**位置透明**（远程调用像本地），代价是**网络不确定性**（延迟、丢包、超时、部分失败）。一次调用经历：动态代理 → 序列化 → 协议编码 → 网络传输 → 服务端解码 → 分发 → 业务执行 → 原路返回。

```mermaid
flowchart LR
    A["调用方"] --> B["动态代理<br/>拦截接口方法"]
    B --> C["序列化<br/>对象 → byte[]"]
    C --> D["协议编码<br/>魔数/长度/请求ID"]
    D --> E["网络传输<br/>Netty / HTTP2"]
    E --> F["服务端解码"]
    F --> G["分发到业务线程池"]
    G --> H["执行业务"]
    H --> I["响应原路返回<br/>请求ID 匹配 Future"]
```

自定义协议头解决粘包半包（长度字段）、请求 ID 实现异步转同步；gRPC 把这些问题交给 HTTP/2。Dubbo 3.3 调用链锚点与六十行玩具 RPC 见 [RPC 专题](rpc-and-service-governance.md) §1、§3。

### 7.2 序列化对照

| 方案 | 体积 | 速度 | 跨语言 | 契约演进 | 典型 |
| --- | --- | --- | --- | --- | --- |
| JSON | 大 | 中 | 好 | 弱（无 schema） | REST/调试 |
| Protobuf | 小 | 快 | 好 | **字段编号即契约** | gRPC |
| Hessian2 | 中 | 中 | 好 | 中 | Dubbo 默认 |
| Kryo/FST | 小 | 最快 | Java only | 需注册 | 内部高性能 |
| JDK | 大 | 慢 | Java only | 差 | 不推荐 |

Protobuf 字段编号不可复用、反序列化攻击面（不可信数据不要直接反序列化成任意类）见 [RPC 专题](rpc-and-service-governance.md) §2。

### 7.3 注册发现的 CAP 取舍

**结论**：注册中心普遍偏 **AP**，因为**地址列表天然容忍短暂过期**（拿到死地址 failover 换一个即可），而注册中心不可用是全局瘫痪（新实例上不了线、扩容失效）。误摘健康实例的代价远大于保留死实例。

| 注册中心 | CAP | 机制 | 分区时行为 |
| --- | --- | --- | --- |
| Eureka | AP | 客户端心跳 30s/90s 剔除 + **自我保护**（续约率 <85% 停止剔除） | 各侧独立读写，接受陈旧 |
| ZooKeeper | CP | 临时节点 + ZAB 多数派 | 少数派不可写，注册/摘除停摆 |
| Nacos 2.x/3.x | 临时 AP / 持久 CP | 临时实例 Distro（AP）；持久实例 JRaft（CP）；**2.x gRPC 长连接替代 HTTP+UDP**，端口 9848/9849 | 临时各侧可注册；持久少数派不可写 |
| etcd | CP | lease + Raft | 少数派不可写 |

Nacos 2.x 的 gRPC 升级（连接即健康信号、Redo 重连重做、JRaft 端口 7848）与"注册中心全挂了调用还能继续吗（本地缓存盲飞）"见 [RPC 专题](rpc-and-service-governance.md) §4。

### 7.4 负载均衡算法

| 算法 | 机制 | 适用 |
| --- | --- | --- |
| 轮询/加权随机 | 按权重分配 | 实例同构 |
| 平滑加权轮询 | Nginx：currentWeight 动态调整，避免突发集中 | 权重差异大 |
| 最小活跃数 | 选正在处理请求最少的 | 请求耗时差异大 |
| **P2C**（Power of Two Choices） | 随机挑两个选较优（Dubbo adaptive 的 P2C 骨架；shortestresponse 是另一策略） | 大规模、避免全局统计开销 |
| 一致性哈希 | 同 key 落同实例 | 有状态/缓存亲和 |
| locality 优先 | 同机房/同区域优先 | 跨机房降延迟 |

P2C 的数学（两个选择把最大负载从 O(log N) 降到 O(log log N)）与 Dubbo 实现见 [RPC 专题](rpc-and-service-governance.md) §5。

### 7.5 超时、重试与幂等

**结论**：超时分层（调用方超时 < 被调方处理预算，留重试余量）；**重试只用于幂等操作**；重试要有预算（如总请求的 10%）+ 指数退避 + 抖动，否则下游故障时重试风暴会把它彻底打死。超时 ≠ 失败（结果未知），重试前要么幂等要么先查询。

重试风暴治理与超时/熔断配合见 [RPC 专题](rpc-and-service-governance.md) §6；幂等防御见 [幂等专题](idempotency-and-dedup.md)。

### 7.6 分布式会话与无状态化

**结论**：无状态化是水平扩展的前提——会话状态外置，实例可随时增删。四方案：

| 方案 | 机制 | 代价 |
| --- | --- | --- |
| Session 复制 | 实例间广播 session | 网络风暴，实例多不可行 |
| Sticky Session | LB 按 IP/hash 固定路由 | 实例挂会话丢，扩缩容不均 |
| **Session 外置**（Redis） | session 存集中存储 | 主流；多一次网络往返 |
| JWT/Token | 状态在客户端签名 token | 无服务端存储；**吊销难**（短 TTL + refresh + 黑名单） |

JWT 结构（header.payload.signature）、验签与吊销难题见 [RPC 专题](rpc-and-service-governance.md) §7。

### 7.7 Service Mesh：一句话

**结论**：Mesh 把治理逻辑（发现、LB、熔断、追踪、mTLS）从 SDK **下沉到 Sidecar 代理**（Envoy/Istio），业务零侵入、多语言统一；代价是**每调用多一跳延迟 + 运维复杂度**。SDK 治理（Dubbo/Spring Cloud）与 Mesh 的对照、什么时候不该上 Mesh 见 [RPC 专题](rpc-and-service-governance.md) §9。

---

## 8. 限流、熔断与降级

### 8.1 四种限流算法

**结论**：限流是**过载保护的第一道闸**——宁可拒绝部分请求，也不让系统雪崩。四算法：

| 算法 | 机制 | 优点 | 缺点 |
| --- | --- | --- | --- |
| 固定窗口 | 单位时间计数，到期清零 | 最简单 | **临界突刺**（窗口交界各打满一次） |
| 滑动窗口 | 细分格子/zset 按时间戳统计 | 精确平滑 | 内存/计算随精度增长 |
| 漏桶 | 请求入桶，**恒定速率流出** | 强制平滑 | 无法应对突发（桶满即拒） |
| 令牌桶 | **恒定速率放令牌**，请求取令牌 | 允许突发（桶容量内） | 实现稍复杂 |

**追问：令牌桶和漏桶本质区别？** 漏桶限制**流出速率**（绝对平滑），令牌桶限制**平均速率但允许突发**（桶里攒的令牌可一次用完）。Sentinel 的匀速排队是漏桶思想，Warm Up 是令牌桶变体。Redis 实现（zset 滑动窗口、Lua 令牌桶）见 [Redis 总结](../redis/summary.md) §10.3；算法细节见 [限流熔断专题](rate-limiting-and-circuit-breaking.md) §2。

### 8.2 分布式限流

**结论**：单机限流无法精确控制**集群总量**（流量不均时"总量没到、个别机器先限"）。两条路：

| 方案 | 机制 | 边界 |
| --- | --- | --- |
| Redis + Lua | 集中计数/令牌桶，Lua 原子"检查+扣减" | 多一次 RTT；Redis 故障需降级 |
| Sentinel 集群限流 | **token server / token client**；**1.4.0 引入**；embedded（嵌入应用进程）/ alone（独立进程）两种部署；阈值分单机均摊/全局 | server 故障 `fallbackToLocalWhenFail` 退化单机限流 |

Sentinel 集群限流的 namespace、flowId 全局唯一、重连退避与生产管控（server 选举/failover）见 [限流熔断专题](rate-limiting-and-circuit-breaking.md) §4；官方 wiki 口径已核实。

### 8.3 熔断三态状态机

**结论**：熔断器是**下游故障时的快速失败开关**，三态：

```mermaid
stateDiagram-v2
    [*] --> CLOSED
    CLOSED --> OPEN: 失败率/慢调用率 ≥ 阈值<br/>（达到最小调用数）
    OPEN --> HALF_OPEN: 等待 waitDuration 到期
    HALF_OPEN --> CLOSED: 探测调用全部达标
    HALF_OPEN --> OPEN: 探测仍失败
```

| 状态 | 行为 |
| --- | --- |
| CLOSED | 正常放行，滑动窗口统计失败率/慢调用率 |
| OPEN | **全部拒绝**（快速失败），不再打下游 |
| HALF_OPEN | 放行 N 个探测调用，成功→CLOSED，失败→OPEN |

Resilience4j 默认：失败率阈值 50%、OPEN 等待 60s、HALF_OPEN 探测 10 个（2.x 起要求 Java 17）；Sentinel 支持慢调用比例/异常比例/异常数三种策略。**追问：为什么需要 HALF_OPEN？** 直接 CLOSED 会在下游未恢复时再次被打垮；HALF_OPEN 用少量探测验证恢复，是"试探性合闸"。状态机与参数治理见 [限流熔断专题](rate-limiting-and-circuit-breaking.md) §5。

### 8.4 降级与隔离

**结论**：降级 = **有损服务**：返回兜底值/缓存旧值/默认值、写转异步、关闭非核心功能。隔离 = **防止一个依赖拖死全局**：线程池隔离（Hystrix，每依赖独立池）vs 信号量隔离（Sentinel/Resilience4j，限制并发数，无线程切换开销）。

降级要提前设计（fallback 逻辑、开关、演练），不是故障时临时写。隔离与降级的工程清单见 [限流熔断专题](rate-limiting-and-circuit-breaking.md) §6~7。

### 8.5 自适应过载保护（高级）

**结论**：静态阈值难定（机器规格/流量模式变化），自适应保护按**系统实时负载**动态调节：Sentinel 系统规则（load/RT/线程数/入口 QPS，BBR 思想：maxQPS × minRT 估算容量）；Netflix concurrency-limits 用 Gradient/BBR 算法动态调并发上限。核心思想：**把"限多少"从人拍脑袋变成系统自己测**。详见 [限流熔断专题](rate-limiting-and-circuit-breaking.md) §8。

---

## 9. 分片与一致性哈希

### 9.1 取模扩容的痛点

**结论**：`hash(key) % N` 在 N→N+1 时**约 N/(N+1) 的 key 需要迁移（3→4 即 75%），接近全量**——缓存场景等于几乎全量失效（雪崩），DB 场景等于接近全量迁移。扩容成本与数据量成正比，这是分片方案要解决的核心问题。

### 9.2 一致性哈希 + 虚拟节点

**结论**：一致性哈希（Karger 1997）把哈希空间组织成**环**（如 2^32），节点与 key 都映射到环上，key 归属**顺时针第一个节点**。节点增减只影响环上**相邻一段**，其余不动。**虚拟节点**（每个物理节点映射多个环上位置）解决数据倾斜与节点异构。

代价：实现比取模复杂、需要维护环/映射表、范围查询不友好。Redis Cluster **不用**一致性哈希而用预分片槽（9.3）。环推演与虚拟节点数选择见 [一致性哈希与分片专题](consistent-hashing-and-sharding.md) §3。

### 9.3 Redis Cluster：16384 槽

**结论**：Redis Cluster 是**预分片（pre-sharding）**：固定 **16384 个 slot**，`CRC16(key) % 16384` 定槽，槽→节点映射表可迁移。为什么 16384：心跳包带槽位位图 `16384/8 = 2KB`（65536 则 8KB，gossip 带宽翻 4 倍），且作者判断集群一般 ≤1000 节点。多 key 操作须同槽（hash tag `{user1}`），`MOVED` 永久迁移 / `ASK` 临时重定向。

槽位机制、MOVED/ASK 与集群限制见 [Redis 总结](../redis/summary.md) §5.3，本文不复述；与一致性哈希的对照见 [一致性哈希与分片专题](consistent-hashing-and-sharding.md) §4。

### 9.4 分片键选择

**结论**：分片键决定数据分布与查询路由，四原则：**高频查询维度**（避免广播）、**分布均匀**（避免热点）、**不可变**（变了要迁数据）、**尽量让关联数据同片**（避免跨片 join/事务）。电商常用 user_id（C 端查询按用户）而非 order_id；订单号可用基因法兼容（9.6）。四原则与 ShardingSphere 分片算法见 [一致性哈希与分片专题](consistent-hashing-and-sharding.md) §5。

### 9.5 扩容迁移

| 方案 | 做法 | 适用 |
| --- | --- | --- |
| 停写迁移 | 短暂停写 → 搬数据 → 切路由 | 数据量小、能接受停机窗口 |
| **双写** | 新旧库同时写 → 校验一致 → 切读 → 停旧写 | 在线扩容主流 |
| 槽迁移 | Redis `--cluster reshard`，迁移中 ASK 重定向 | Redis Cluster |
| 一致性哈希 | 只迁相邻段 | 缓存/去中心化存储 |

双写的一致性校验、回滚预案与灰度切流见 [一致性哈希与分片专题](consistent-hashing-and-sharding.md) §6。

### 9.6 非分片键查询：基因法与异构索引

**结论**：按 user_id 分片后，"按 order_id 查订单"无法路由。三条路：

| 方案 | 机制 | 代价 |
| --- | --- | --- |
| **基因法** | 生成 order_id 时**嵌入 user_id 的分片哈希位**（如低 N 位），使同一用户的订单落同片，按 order_id 也能直接路由 | ID 生成与分片规则耦合 |
| 异构索引表 | 另建 order_id→user_id 映射表（或 ES） | 多一次查询 + 一致性维护 |
| 广播查询 | 小表全片查再合并 | 大表不可行 |

基因法的位嵌入推演与分库分表下的唯一键问题见 [一致性哈希与分片专题](consistent-hashing-and-sharding.md) §7.5；幂等唯一键与分片键的关系见 [幂等专题](idempotency-and-dedup.md) §3.4。

---

## 10. 时钟与顺序

### 10.1 没有全局时钟

**结论**：分布式系统**没有全局时钟**——石英晶振有 ppm 级漂移，NTP 校正分步进（step，可能回拨）与渐进（slew），闰秒让 UTC 自己"多出一秒"，VM 暂停让时钟停走。Java 里 `currentTimeMillis` 是墙钟（可回拨），`nanoTime` 是单调时钟（测间隔用它）。

时钟回拨的真实来源与 Java 双时钟对照见 [时钟与顺序专题](clocks-and-ordering.md) §1。

### 10.2 Lamport / 向量 / HLC 对照

**结论**：物理时钟不可靠，逻辑时钟用**因果关系**定义顺序：

| 方案 | 结构 | 能做什么 | 不能做什么 |
| --- | --- | --- | --- |
| Lamport 时钟 | 标量计数器 | a→b ⇒ L(a)<L(b)；加 pid 可成全序 | **逆命题不成立**（L(a)<L(b) 推不出因果）；无法识别并发 |
| 向量时钟 | 每进程一个分量的向量 | 精确判定因果/并发（分量偏序） | O(N) 空间，节点膨胀 |
| **HLC**（混合逻辑时钟） | ⟨物理时间 l, 逻辑计数 c⟩ | 因果序 + **贴近物理时间**、漂移有界 | 不等于 TrueTime（无误差上界保证） |

HLC 是 CockroachDB/YugabyteDB 的选择：l 跟踪见过的最大物理时间，c 处理同物理时间内的因果，既保留"大致几点几分"的可读性又不丢因果。Lamport 三条规则、向量比较推演、HLC ⟨l,c⟩ 更新规则与 CockroachDB max offset 见 [时钟与顺序专题](clocks-and-ordering.md) §3~6。

### 10.3 TrueTime 与 commit wait

**结论**：Spanner 的 TrueTime 用 **GPS + 原子钟**把时钟误差压到极小，API `TT.now()` 返回**区间 [earliest, latest]** 而非点（ε 锯齿约 1~7ms、均值约 4ms）。**commit wait**：事务提交前等到 `TT.now().earliest > commit timestamp`，确保提交时间戳在真实时间上已过去——从而用"等待"换**外部一致性**（≈ 严格可串行化：可串行化 + 实时顺序；Spanner 论文表述为 external consistency ≡ linearizability）。

普通 NTP 做不到（误差几十 ms 且无界），所以 TrueTime 是硬件投入换语义。ε 假设违反的后果与性能代价见 [时钟与顺序专题](clocks-and-ordering.md) §5。

### 10.4 顺序性分级

**结论**：顺序不是"有或没有"，而是分级：**全局有序**（单分区/单 leader，牺牲并行）→ **分区有序**（Kafka 同 key 同分区）→ **因果有序**（会话/happens-before）。面试先问"业务到底需要哪一级"，多数场景分区有序 + 业务版本号就够，不必追求全局有序。

Kafka/RocketMQ 的消息顺序与业务版本号/状态机见 [时钟与顺序专题](clocks-and-ordering.md) §7；Kafka 顺序边界见 [Kafka 总结](../kafka/summary.md) §5.4。

### 10.5 时钟回拨的影响清单

**结论**：回拨不只影响 Snowflake——**TTL/lease 提前过期、分布式锁提前释放、日志时间倒序、TCC 超时误判、对账窗口错乱**都受影响。防御体系：测间隔用单调时钟、NTP 用 slew 不用 step、发号/锁组件内置回拨检测、对账按业务时间切窗口。影响清单与 Java 检测示例见 [时钟与顺序专题](clocks-and-ordering.md) §8。

---

## 11. 分布式追踪

### 11.1 Dapper 模型：trace / span

**结论**：追踪把一次请求的跨服务调用链建模成**树**：**trace**（全局 traceId 标识一次请求）由 **span**（一个命名、计时的操作单元，含 spanId/parentSpanId/tags/logs）组成。Dapper（Google 2010）奠基，核心是**低侵入、低开销、应用级透明**。

经典 annotation：cs（client send）/ sr（server receive）/ ss（server send）/ cr（client receive），四者时间差拆出网络延迟与服务处理延迟。模型与术语见 [分布式追踪专题](distributed-tracing.md) §2。

### 11.2 上下文透传

**结论**：追踪的难点是**上下文不丢**：进程内靠 ThreadLocal（线程池/异步会丢，需 TransmittableThreadLocal 或显式传递）；跨进程靠载体——HTTP header、RPC attachment、MQ message properties。**异步线程池丢 traceId 是最经典 bug**。进程内异步断层与跨进程载体见 [分布式追踪专题](distributed-tracing.md) §3~4。

### 11.3 W3C traceparent 与 OTel

**结论**：**W3C Trace Context** 标准化了透传格式：`traceparent: version-traceid-parentid-traceflags`，即 `00-<32 hex>-<16 hex>-<2 hex>`（如 `00-4bf92f3577b34da6a3ce929d0e0e4736-00f067aa0ba902b7-01`，末位 01 表示 sampled）。**OpenTelemetry**（OpenTracing + OpenCensus 合并，CNCF）默认采用 W3C 格式，提供 SDK + Collector + OTLP 协议 + 自动插桩，统一 traces/metrics/logs 三支柱。

格式字段与 OTel 组件见 [分布式追踪专题](distributed-tracing.md) §4~5；W3C 规范已核实。

### 11.4 头采样 vs 尾采样

**结论**：**头采样**在 root span 决定采不采（概率/远程动态配置），便宜但**可能漏掉错误/慢请求**（决定时还不知道结果）；**尾采样**收集完整 trace 后再决定（可保留所有错误/慢请求），代价是要缓冲全量 span、成本高。OTel Collector 的 tail_sampling processor 是现成实现。生产常用组合：头采样保底 + 错误/慢请求强制采样。详见 [分布式追踪专题](distributed-tracing.md) §6。

---

## 12. 综合场景题

### 12.1 设计一个秒杀/库存扣减系统

**答题框架**：先画**流量漏斗**（逐层拦截，越往下流量越小），再讲**一致性兜底**（Redis 拦截超额、DB 承担真相、对账收敛）。

```mermaid
flowchart TD
    A["用户请求"] --> B["CDN/静态化 + 答题/验证码错峰"]
    B --> C["网关限流（令牌桶/集群限流）"]
    C --> D["Redis Lua 原子预扣库存<br/>（含已购集合幂等）"]
    D -->|库存不足/已购| E["直接拒绝"]
    D -->|扣减成功| F["发 MQ 异步下单"]
    F --> G["订单服务：DB 条件更新扣库存<br/>UPDATE ... WHERE stock >= n"]
    G --> H["超时未支付 → 回补库存"]
    H --> I["对账：Redis vs DB 库存核对"]
```

要点（每点对到一个专题）：

| 环节 | 机制 | 链接 |
| --- | --- | --- |
| 限流 | 网关令牌桶 + Sentinel 集群限流 | [限流熔断专题](rate-limiting-and-circuit-breaking.md)、8 |
| 原子扣减 + 幂等 | Lua 脚本"判断库存 + 扣减 + 已购集合"一次原子完成，**无需分布式锁** | [Redis 总结](../redis/summary.md) §10.7、§8 |
| 异步下单 | MQ 削峰，消费端幂等（订单号唯一键） | [幂等专题](idempotency-and-dedup.md) §8 |
| DB 兜底 | 条件更新防超卖，Redis 只是拦截层 | [分布式事务专题](distributed-transactions.md) §9 |
| 缓存治理 | 库存预热、热 key 本地缓存、防击穿 | [Redis 总结](../redis/summary.md) §6 |
| 对账 | Redis 与 DB 库存定期核对，回补失败告警 | [分布式事务专题](distributed-transactions.md) §8 |

**主动说边界**：Redis 扣减成功但 MQ 发送失败 → 库存少卖（可回补）；DB 扣减失败 → 回补 Redis；**不超卖靠 DB 条件更新，不重复购买靠幂等，Redis 只负责挡掉超额流量**。秒杀 Lua 与 hash tag 同槽约束见 [Redis 总结](../redis/summary.md) §10.7。

### 12.2 「你们系统怎么保证一致性/高可用」的分级回答

**结论**：不要笼统答"用分布式事务/主从"，要**按数据分级**：

| 数据级别 | 例子 | 一致性手段 | 高可用手段 |
| --- | --- | --- | --- |
| 强一致（不能错） | 资金、库存 | DB 事务/共识/TCC 预留 + 唯一约束 | 多数派复制、故障转移 |
| 最终一致（可短暂错） | 积分、通知、报表 | MQ + 幂等 + 对账 | 异步解耦、重试死信 |
| 可容忍陈旧 | 缓存、feed、配置 | TTL + 异步刷新 | 多级缓存、降级兜底 |

然后讲**故障预案**（限流/熔断/降级/对账）与**监控**（一致性差错率、复制延迟、lag）。答题框架与"按业务分级声明一致性需求"见 [CAP 专题](cap-and-consistency-models.md) §9。**资深立场**：一致性不是全局开关，是每类数据的契约；高可用不是"不挂"，是"挂了有损但可控"。

### 12.3 跨服务下单链路设计

**答题框架**：订单 → 库存 → 账户 → 积分，四步跨服务。

| 维度 | 设计 |
| --- | --- |
| 事务选型 | 核心（订单+库存+账户）TCC 预留或 Seata AT；非核心（积分/通知）MQ 最终一致 |
| 幂等 | orderId 作幂等键贯穿全链路，每服务唯一索引/去重表 |
| 追踪 | traceId 透传（HTTP/RPC/MQ），下单链路全 span 可查 |
| 超时重试 | 分层超时 + 重试预算 + 只重试幂等步骤 |
| 兜底 | 补偿失败进差错池 + T+1 对账 + 告警 |

**主动说边界**：TCC 三大坑防御（3.3）、Saga 无隔离（3.4）、消息消费幂等（6.3）、追踪异步透传（11.2）——把前面各章的机制串成一条链路，就是综合题的满分答法。事务决策树见 [分布式事务专题](distributed-transactions.md) §9.2。

---

## 13. 快问快答 40 题

| # | 问题 | 一句话答案 |
| --- | --- | --- |
| 1 | CAP 的 C 是什么一致性 | 线性一致性（原子一致性），不是 ACID 的 C |
| 2 | CAP 是"三选二"吗 | 不是；P 是必选现实，分区时 C 与 A 互斥，无分区可兼得 |
| 3 | BASE 与 PACELC 各说什么 | BASE=基本可用/软状态/最终一致；PACELC=无分区时也在 Latency 与 Consistency 间权衡 |
| 4 | FLP 一句话 | 异步系统中确定性共识即使只容忍一个崩溃故障也无法保证终止 |
| 5 | W+R>N 保证什么 | 读写 quorum 必相交，能读到最新已完成写；但不等于线性一致 |
| 6 | Raft 怎么防脑裂、容忍 f 故障要几节点 | 多数派 quorum + term fencing；2f+1 |
| 7 | Raft 选举限制 | candidate 日志至少和多数派一样新（先比最后一条 term，再比 index） |
| 8 | Raft 何时算日志 committed | 复制到多数派且是当前 term 的日志；旧 term 日志间接提交 |
| 9 | ZAB 的 zxid 结构 | 64 位：高 32 位 epoch + 低 32 位 counter |
| 10 | ReadIndex 是什么 | 不写日志的线性一致读：记 commitIndex + 心跳确认多数派领导权 + 等 apply 追上 |
| 11 | Multi-Raft 是什么 | 数据分片成多个 Raft 组并行共识（TiKV 每 Region 一组），破单组吞吐天花板 |
| 12 | 2PC 三个致命伤 | 同步阻塞、协调者单点、二阶段网络分区不一致 |
| 13 | TCC 三大坑 | 空回滚、悬挂、幂等 |
| 14 | Saga 缺什么 | 隔离性；中间态可见，需语义锁/版本号防脏写，补偿要幂等 |
| 15 | 本地消息表核心 | 业务与消息同库同事务，后台投递 + 消费端幂等 |
| 16 | RocketMQ 事务消息流程 | half 消息 → 本地事务 → commit/rollback → broker 回查 |
| 17 | Seata AT 怎么回滚 | 一阶段本地提交 + undo_log 前后镜像 + 全局锁；二阶段异步删或反向补偿 |
| 18 | Seata 2.x 关键演进 | 2.0 Raft 存储模式（TC 自带共识高可用）、2.1 支持 RocketMQ 事务消息、2.2 NamingServer |
| 19 | Redis 锁最小实现 | SET key uuid NX PX；Lua 校验持有者释放 |
| 20 | Redis 锁最大缺陷与 Redlock | 主从异步复制切换丢锁；Redlock 多节点多数派但依赖时钟、防不住 GC 停顿，有争议 |
| 21 | Redisson 看门狗 | 默认 30s TTL，每 10s 续期；显式指定 leaseTime 则不续期 |
| 22 | ZK/etcd 锁怎么互斥与自动释放 | ZK 临时顺序节点 + watch 前驱；etcd lease + revision + Txn CAS |
| 23 | fencing token 解决什么 | 锁过期后的写入：单调递增 token，资源端拒绝旧 token |
| 24 | Snowflake 64 位结构 | 1 符号 + 41 毫秒时间戳 + 10 节点 + 12 序列（4096/ms/节点） |
| 25 | Snowflake 时钟回拨怎么办 | 小回拨等待、大回拨拒绝/告警或切 workerId，绝不盲目生成 |
| 26 | UUIDv7 是什么 | RFC 9562（2024）：48 位 Unix 毫秒时间戳 + 74 位随机，时间有序、索引友好 |
| 27 | MQ 消费去重键怎么选 | 业务唯一键（订单号），不用 msgId/offset；去重与业务同事务 |
| 28 | 加了分布式锁就幂等吗 | 不；锁防并发不防重复，锁释放/过期后重试仍需幂等 |
| 29 | 注册中心 CAP 怎么选 | Eureka AP、ZK/etcd CP、Nacos 临时 AP（Distro）/持久 CP（JRaft） |
| 30 | Nacos 2.x 通信升级 | gRPC 长连接替代 HTTP+UDP 推送，端口 9848/9849（主端口 +1000/+1001），JRaft 7848 |
| 31 | 令牌桶 vs 漏桶 | 令牌桶允许突发（攒令牌），漏桶强制恒定速率流出 |
| 32 | Sentinel 集群限流 | token server/client，embedded/alone 两模式，1.4.0 引入；失败退化单机限流 |
| 33 | 熔断三态 | CLOSED→OPEN（失败/慢调用率超阈值）→HALF_OPEN（探测）→CLOSED/OPEN |
| 34 | Redis Cluster 为什么 16384 槽 | 心跳位图 2KB、gossip 带宽取舍；是预分片不是一致性哈希 |
| 35 | 一致性哈希虚拟节点解决什么 | 数据倾斜与节点增减影响范围；环 + 每物理节点多个虚拟位置 |
| 36 | 基因法是什么 | 把分片键哈希位嵌入 ID，非分片键查询也能直接路由 |
| 37 | HLC 是什么 | ⟨物理时间, 逻辑计数⟩ 混合时钟，贴近物理时间又保因果（CockroachDB） |
| 38 | TrueTime commit wait | Spanner 提交前等过时钟不确定区间 ε，换外部一致性 |
| 39 | traceparent 格式 | version-traceid(32hex)-parentid(16hex)-flags，W3C Trace Context；OTel 默认采用 |
| 40 | 秒杀扣库存核心链路 | 限流 → Redis Lua 原子扣减（含幂等）→ MQ 异步下单 → DB 条件更新兜底 + 对账 |

---

## 14. 面试答题模板与反问

### 14.1 万能结构：背景 → 方案 → 权衡 → 结果

问"你处理过什么分布式相关的线上问题"：

> **背景**：大促时订单服务偶发"重复扣款"，客诉率上升。
> **排查**：追踪发现支付回调超时后网关重试，而扣款接口用 `balance=balance-100` 非幂等；分布式锁只防了并发，没防重试（锁释放后第二次回调照样执行）。
> **方案**：扣款改条件更新 + 流水唯一索引（幂等），回调带 Idempotency-Key，去重表与扣款同事务；锁保留为效率锁降低冲突。
> **权衡**：没有上 TCC/2PC——这是幂等问题不是事务问题，唯一约束 + 条件更新成本最低；对账兜底极端场景。
> **结果**：重复扣款归零，沉淀了"写接口必须幂等"的评审检查项。

### 14.2 三个高频场景题的答题骨架

- **"设计一个不超卖的秒杀"**：流量漏斗（限流→Lua 原子扣减→MQ→DB 条件更新）+ 幂等防重购 + 对账兜底；主动说"Redis 只拦截、DB 是真相"（12.1）。
- **"你们怎么保证一致性"**：按数据分级（强一致/最终一致/可陈旧）→ 每级机制 → 故障预案 → 监控对账（12.2）。
- **"分布式锁怎么保证正确性"**：效率锁 vs 正确性锁分级 → Redis 边界（主从丢锁/GC）→ CP 锁或 fencing/资源端约束（4）。

### 14.3 不会答时怎么办

不要编。可以说：

- "这块我没在生产实践过，我的理解是……（讲机制），如果是我会先做 X 验证。"
- 把问题拉回熟悉的相邻领域："这个和我们处理 MQ 重复消费的思路类似，本质都是把正确性下沉到幂等……"

面试官更怕"张口就来"，不怕"知道边界"。

### 14.4 可以反问的问题

- 你们跨服务一致性主要靠分布式事务还是消息最终一致 + 对账？对账差错率怎么监控？
- 分布式锁用 Redis 还是 ZK/etcd？有没有遇到过主从切换丢锁或 GC 导致的并发写入？
- 注册中心选型是 AP 还是 CP？分区时有没有触发过自我保护/保护阈值？
- 追踪采样是头还是尾？错误请求的采样率怎么保证？

这些问题能让面试官感觉你真的运维过分布式系统，而不是只背过协议。

---

## 15. 参考资料

**论文与经典文章**

- CAP 定理：Gilbert & Lynch, *Brewer's Conjecture and the Feasibility of Consistent, Available, Partition-Tolerant Web Services* (2002)：<https://groups.csail.mit.edu/tds/papers/Gilbert/Brewer2.pdf>
- Brewer 回顾（修正"三选二"口径）：*CAP Twelve Years Later: How the "Rules" Have Changed* (2012)：<https://www.infoq.com/articles/cap-twelve-years-later-how-the-rules-have-changed/>
- BASE：Dan Pritchett, *BASE: An Acid Alternative* (ACM Queue 2008)：<https://queue.acm.org/detail.cfm?id=1394128>
- PACELC：Daniel Abadi, *Problems with CAP, and Yahoo's little known NoSQL revival* (2010)：<http://dbmsmusings.blogspot.com/2010/04/problems-with-cap-and-yahoos-little.html>
- FLP：Fischer, Lynch, Paterson, *Impossibility of Distributed Consensus with One Faulty Process* (1985)：<https://groups.csail.mit.edu/tds/papers/Lynch/jacm85.pdf>
- Raft：Ongaro & Ousterhout, *In Search of an Understandable Consensus Algorithm* (2014)：<https://raft.github.io/raft.pdf>；博士论文（ReadIndex §6.4）：<https://web.stanford.edu/~ouster/cgi-bin/papers/OngaroPhD.pdf>
- Paxos：Lamport, *The Part-Time Parliament* (1998)：<https://lamport.azurewebsites.net/pubs/lamport-paxos.pdf>
- ZAB：Junqueira, Reed, Serafini, *Zab: High-performance broadcast for primary-backup systems* (2011)：<https://www.microsoft.com/en-us/research/publication/zab-high-performance-broadcast-for-primary-backup-systems/>
- Dynamo：DeCandia et al., *Dynamo: Amazon's Highly Available Key-value Store* (2007)：<https://www.allthingsdistributed.com/files/amazon-dynamo-sosp2007.pdf>
- Spanner/TrueTime：Corbett et al., *Spanner: Google's Globally-Distributed Database* (2012)：<https://research.google/pubs/pub39966/>
- Dapper：Sigelman et al., *Dapper, a Large-Scale Distributed Systems Tracing Infrastructure* (2010)：<https://research.google/pubs/pub36356/>
- Lamport 时钟：*Time, Clocks, and the Ordering of Events in a Distributed System* (1978)：<https://lamport.azurewebsites.net/pubs/time-clocks.pdf>
- HLC：Kulkarni et al., *Logical Physical Clocks and Consistent Snapshots in Globally Distributed Databases* (2014)：<https://cse.buffalo.edu/tech-reports/2014-04.pdf>
- 一致性哈希：Karger et al., *Consistent Hashing and Random Trees* (1997)：<https://www.akamai.com/site/en/documents/research-paper/consistent-hashing-and-random-trees-distributed-caching-protocols-for-relieving-hot-spots-on-the-world-wide-web.pdf>
- SWIM：Das et al., *SWIM: Scalable Weakly-consistent Infection-style Process Group Membership Protocol* (2002)：<https://www.cs.cornell.edu/projects/Quicksilver/public_papers/2002-SWIM.pdf>
- Redlock 批评：Martin Kleppmann, *How to do distributed locking* (2016)：<https://martin.kleppmann.com/2016/02/08/how-to-do-distributed-locking.html>；antirez 回应 *Is Redlock safe?*：<http://antirez.com/news/101>
- 《Designing Data-Intensive Applications》(DDIA), Martin Kleppmann —— 分布式系统最佳工程入门

**官方文档**

- etcd：<https://etcd.io/docs/>（API guarantees、Raft、concurrency）
- ZooKeeper：<https://zookeeper.apache.org/doc/current/>（Internals、ZAB、zxid）
- Redis：<https://redis.io/docs/latest/>（Cluster 规范、分布式锁）
- Seata：<https://seata.apache.org/>（AT/TCC/Saga/XA、2.x release notes）
- Sentinel：<https://sentinelguard.io/>（集群流控 wiki：1.4.0 引入、embedded/alone）
- Nacos：<https://nacos.io/>（2.x gRPC 架构、Distro/JRaft）
- RocketMQ：<https://rocketmq.apache.org/>（事务消息 half + 回查）
- Resilience4j：<https://resilience4j.readme.io/docs/circuitbreaker>（熔断三态与默认参数）
- OpenTelemetry：<https://opentelemetry.io/docs/>；W3C Trace Context：<https://www.w3.org/TR/trace-context/>
- RFC 9562（UUIDv7，2024-05，obsoletes 4122）：<https://www.rfc-editor.org/rfc/rfc9562>
- Kafka：<https://kafka.apache.org/documentation/>（ISR/KRaft，详见 [Kafka 总结](../kafka/summary.md)）
- TiKV Multi-Raft：<https://tikv.org/deep-dive/scalability/multi-raft/>
- Snowflake 原始实现：<https://github.com/twitter-archive/snowflake>；美团 Leaf：<https://tech.meituan.com/2017/04/21/mt-leaf.html>；百度 UidGenerator：<https://github.com/baidu/uid-generator>

> 说明：本文关键结论已对照官方文档/论文核实——CAP 定义（Gilbert & Lynch §2）、Raft 选举限制与提交规则（论文 §5.2~5.4）、ZAB zxid（ZooKeeper Internals）、Snowflake 位数（原始 IdWorker.scala）、UUIDv7（RFC 9562 §5.7）、16384 槽（Redis Cluster 规范）、熔断三态（Resilience4j）、Sentinel 集群限流（官方 wiki，1.4.0）、Nacos 2.x gRPC（官方 ebook）、ReadIndex（Ongaro 博士论文 §6.4）、traceparent（W3C §3.2）。版本归属：UUIDv7 属 RFC 9562（2024）、Nacos gRPC 属 2.x、Seata Raft 存储属 2.0、Sentinel 集群限流属 1.4.0、Kafka 仅 KRaft 属 4.0。与 [Redis 总结](../redis/summary.md)、[Kafka 总结](../kafka/summary.md) 既有口径一致。

---

## 附：一页速记

**理论层**
1. CAP：C=线性一致、A=非失败节点必响应（无延迟上界）、P=网络可丢任意消息；分区时 C/A 二选一，"三选二"是误区。
2. BASE=基本可用/软状态/最终一致；PACELC=无分区时也在延迟与一致间权衡。
3. 谱系：线性 > 顺序 > 因果 > 最终；会话保证（读己之写）是性价比档位。
4. FLP：异步下共识活性不可能；NWR：W+R>N 读写相交，但 ≠ 线性一致。

**共识层**
5. Raft：选举（随机超时/每 term 一票/多数派）+ 日志复制（一致性检查）+ 安全（选举限制/只提交当前 term）。
6. ZAB：zxid=32 epoch+32 counter，恢复+广播两阶段；Gossip 最终一致传播，不做强一致决策。
7. 脑裂靠多数派 + term fencing；2f+1 容忍 f；Kafka 数据用 ISR（f+1）、元数据用 KRaft。
8. 工程优化：Pre-Vote/CheckQuorum/ReadIndex/LeaseRead/Multi-Raft。

**事务层**
9. 2PC 三伤：阻塞/协调者单点/二阶段不一致；3PC 超时救不了分区。
10. TCC 三坑：空回滚/悬挂/幂等；Saga 无隔离需语义锁；消息表/outbox=同事务+投递+幂等。
11. RocketMQ half+回查（DB+MQ）≠ Kafka 事务（Kafka→Kafka）；Seata AT=undo_log+全局锁，2.0 Raft TC。
12. 口诀：强一致 XA、低侵入 AT、资金 TCC、长流程 Saga、DB-MQ 消息表、跨企业通知+对账。

**锁与 ID 层**
13. 锁分级：效率锁 Redis 够，正确性锁 CP/fencing/资源端约束；SET NX PX+Lua 释放，看门狗 30s/10s。
14. 主从异步丢锁；Redlock 依赖时钟有争议；fencing token 防过期后写。
15. Snowflake=1+41+10+12（69 年/1024 节点/4096 个/ms·节点）；回拨等待/拒绝/切 workerId；UUIDv7=RFC 9562 时间有序。

**幂等与治理层**
16. 超时=结果未知；幂等五板斧：唯一索引/token/状态机/乐观锁/去重表；锁≠幂等。
17. MQ 去重用业务键不用 offset，去重与业务同事务。
18. 注册中心偏 AP（地址可过期）；Nacos 2.x gRPC 9848/9849；超时重试只用于幂等+预算+退避。
19. 限流四算法（令牌桶允许突发/漏桶强制平滑）；Sentinel 集群 token server 1.4.0；熔断 CLOSED/OPEN/HALF_OPEN。

**分片与时钟层**
20. 取模扩容全量重映射；一致性哈希+虚拟节点只动相邻段；Redis 16384 槽是预分片；基因法解非分片键查询。
21. 无全局时钟；Lamport 单向蕴含/向量判并发/HLC 贴近物理；TrueTime commit wait 换外部一致性。
22. 顺序分级：全局>分区>因果；回拨影响 TTL/锁/发号/对账，测间隔用单调时钟。

**追踪与场景层**
23. trace/span 树；透传 ThreadLocal+header/attachment/MQ；W3C traceparent=00-32hex-16hex-flags；OTel 统一三支柱。
24. 头采样便宜漏错误，尾采样保错误成本高；秒杀=限流→Lua 原子扣减→MQ→DB 兜底+对账。
25. 一致性按数据分级答；正确性下沉到幂等/约束，锁与事务只降冲突概率。

**一句话**
> 分布式系统的所有面试题，最终都指向同一个判断：**你知不知道自己正在用"复制 + 异步 + 妥协"换取可用性与吞吐，并且清楚这个交换在一致性、顺序与正确性上的代价，以及线上由谁来兜底。**

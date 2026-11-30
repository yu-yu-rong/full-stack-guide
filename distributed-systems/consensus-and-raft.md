# 共识算法：从 Paxos 到 Raft 与 ZAB

> 一句话概括：共识算法让一组节点在崩溃与网络分区下，对「同一份日志的顺序」达成不可反悔的一致——
> Paxos 给出理论地基，Raft 用「强 leader + 任期 + 多数派」把它拆成可理解的子问题，ZAB 为 ZooKeeper 的协调语义做了另一组取舍；本文讲清三者的机制、边界与工程选型。

预计阅读时间：大约 120 分钟

所属主题：[分布式系统常见面试题总结](summary.md)

本文以 **Raft 论文**（Ongaro & Ousterhout，USENIX ATC 2014 扩展版，含 Figure 8 与 Joint Consensus）、**Ongaro 博士论文**（*Consensus: Bridging Theory and Practice*，Stanford 2014，PreVote 与单步成员变更的出处）、**Paxos Made Simple**（Lamport 2001）、**etcd 3.5/3.6 的 raft 库**（3.5 为 `go.etcd.io/etcd/raft/v3`，3.6 起独立仓库 `etcd-io/raft`、模块 `go.etcd.io/raft/v3`）、**ZooKeeper 3.8/3.9** 为基线。源码锚点用 `类名#方法名`（Java）或 Go 函数名标注，版本差异单独注明；etcd raft 锚点核实自 `etcd-io/raft` main 分支与 etcd `release-3.5`，ZooKeeper 锚点核实自 `apache/zookeeper` master（类名与方法名在 3.8/3.9 一致）。总结文档给结论，本文给机制与证据：每个机制按「结论 → 机制 → 边界/代价 → 实践/追问」展开。

---

## 0. 阅读路线

| 读者 | 建议阅读 | 关注点 |
| --- | --- | --- |
| 初级（1 年内） | 1、2.1、3.1~3.2、4.1、9.1、11.1~11.2、13 快问 | 共识解决什么、多数派、Raft 角色与选举、脑裂为什么不会双写 |
| 中级（1~3 年） | 全部，重点 2.2~2.3、3.3、4.2~4.3、5.1、8.1~8.3、9.2~9.4 | 两阶段活锁、选举限制、提交规则、Figure 8、PreVote/ReadIndex、ZAB 恢复与广播 |
| 高级（3 年+） | 5、6、7、8.4~8.5、9.5、10、11.3~11.4 | 安全性证明直觉、快照、成员变更双多数派、lease read 时钟边界、fencing、gossip 收敛 |
| 选型/架构 | 1.3、8.5、9.4~9.5、12 | CFT 边界、Multi-Raft、ZAB vs Raft、ZooKeeper vs etcd vs 自研、什么时候不该造轮子 |

目录：

1. 共识解决什么问题：复制状态机、多数派与理论边界
2. Basic Paxos 与 Multi-Paxos
3. Raft：角色、任期与 Leader 选举
4. Raft：日志复制与提交规则
5. Raft：安全性——Figure 8 与 Leader 完整性
6. Raft：日志压缩与快照
7. Raft：成员变更——单步与 Joint Consensus
8. Raft 工程优化（etcd raft 锚点）
9. ZAB：ZooKeeper 的原子广播
10. Gossip：弱一致的另一条路
11. 脑裂：成因与防线
12. 选型与面试表达
13. 高频追问集
14. 参考资料

---

## 1. 共识解决什么问题：复制状态机、多数派与理论边界

### 1.1 复制状态机（RSM）：共识的标准用法

**结论**：共识（consensus）要解决的问题是——**一组节点对「一系列值的顺序」达成一致，且一旦决定不可反悔**；工程上最常见的用法是复制状态机（Replicated State Machine, RSM）：每个节点维护一份相同的日志和一个确定性状态机，只要日志顺序一致，各节点的状态就一致。

```mermaid
flowchart LR
    C["客户端命令<br/>set x = 3"] --> L["共识模块<br/>决定命令在日志中的位置"]
    L --> Log1["节点 A 日志<br/>[1: set x=3][2: incr y]…"]
    L --> Log2["节点 B 日志<br/>[1: set x=3][2: incr y]…"]
    L --> Log3["节点 C 日志<br/>[1: set x=3][2: incr y]…"]
    Log1 --> SM1["状态机 A"]
    Log2 --> SM2["状态机 B"]
    Log3 --> SM3["状态机 C"]
```

Raft 论文对 RSM 的描述是：每个服务器有一个状态机和一份日志，状态机从日志中按序取出命令执行；**只要「第 n 条命令是什么」在所有节点上一致，对外就表现为一个单一、可靠的状态机**，即使少数节点故障。etcd、ZooKeeper、TiKV、Kafka KRaft 的元数据管理都是这个模型（KRaft 见 [Kafka 总结 §2.4](../kafka/summary.md) 与 [KRaft 专题](../kafka/kraft-and-controller.md)）。

**机制**：共识保证的是日志的**全序**（total order）与**不可变**（agreement）。两个关键性质：

- **Agreement（一致性）**：任何两个节点不会在同一日志位置应用不同的命令；
- **Validity（合法性）**：被决定的值必须是某个节点提出过的值（不能凭空造一个）。

**边界与代价**：RSM 要求状态机**确定性**——同样的命令序列必须产生同样的状态。`time.Now()`、随机数、遍历无序 map 这类非确定性操作不能直接进状态机，要把「时间戳/随机种子」本身作为命令写进日志。这是用 Raft 做业务状态机时最容易踩的坑。

**追问：共识和「主从复制」有什么区别？** 主从复制（如 Redis 主从、MySQL 异步复制）只保证数据从主流向从，**不保证主挂后从能安全接管**——从可能缺最后几条写入，选谁当新主、会不会丢已确认数据，复制协议本身不管。共识协议把「谁当 leader、哪些写入算已确认、故障后如何安全恢复」一起解决了。Redis 主从异步复制的丢数据窗口见 [Redis 总结 §5.1](../redis/summary.md)。

### 1.2 多数派：为什么是 2f+1

**结论**：CFT（Crash Fault Tolerance）共识用**多数派（quorum）** 容错：`2f+1` 个节点容忍 `f` 个崩溃故障。任何两个多数派**必然相交**，交集节点保证「已决定的值不会被推翻」。

| 节点数 | 多数派 | 容忍崩溃数 | 说明 |
| --- | --- | --- | --- |
| 3 | 2 | 1 | 最小生产配置 |
| 5 | 3 | 2 | 常见生产配置 |
| 7 | 4 | 3 | 写延迟随节点数上升，收益递减 |
| 4 | 3 | 1 | **偶数不划算**：4 节点和 3 节点一样只容 1 故障，还多一个投票者拖慢写 |

**机制**：多数派相交是安全性的几何基础。Raft 里它出现在三处：选举要拿多数派选票、日志提交要多数派匹配、ReadIndex 要多数派心跳确认（§8.3）。ZAB 里是多数派 ACK（§9.3）。**写入延迟取决于「多数派中最慢的那个」**，所以节点不是越多越好——5 节点通常比 7 节点写延迟更低、容错只差 1。

**边界与代价**：多数派只防**崩溃/失联**，不防**拜占庭**（节点撒谎、伪造消息）。BFT（Byzantine Fault Tolerance）需要 `3f+1` 个节点容忍 `f` 个拜占庭故障，且消息复杂度与密码学开销高一个量级——PBFT、HotStuff 属于这一支，**本篇只讨论 CFT**，BFT 一句话带过：联盟链/公链场景才需要，互联网基础设施（etcd/ZooKeeper/Kafka）默认节点是「诚实但可能挂」的。

**追问：为什么偶数节点不划算？** 4 节点多数派是 3，容 1 故障；3 节点多数派是 2，也容 1 故障。多一个节点只增加写延迟和脑裂时的投票复杂度，不增加容错。所以生产部署清一色 3/5/7。

### 1.3 共识与 CAP / FLP 的关系

**结论**：共识协议是 **CP** 系统——网络分区（P）发生时，少数派侧凑不齐多数派，**拒绝写入（牺牲可用性 A）保住一致性（C）**；多数派侧继续服务。FLP 不可能定理则说明：**异步网络 + 哪怕一个崩溃故障，不存在确定性算法能保证共识在有限时间内终止**——工程协议用超时与随机化绕过 FLP，但只把时钟用于**活性（liveness）**，不用于**安全性（safety）**。

| 理论 | 说了什么 | 工程怎么绕 |
| --- | --- | --- |
| CAP（Gilbert & Lynch 2002） | P 发生时 C 与 A 不可兼得 | 共识选 CP：少数派不可写；读可用但可能脏（§9.5、§11.4） |
| FLP（Fischer, Lynch, Paterson 1985） | 异步 + 1 崩溃 → 无确定性终止保证 | 超时（election timeout）+ 随机化打破对称；时钟只影响「多快选出 leader」，不影响「选出的 leader 是否安全」 |

ZooKeeper 官方 Internals 文档对此有直接表述：

> "FLP proved that consensus cannot be achieved in asynchronous distributed systems if failures are possible. To ensure that we achieve consensus in the presence of failures we use timeouts. However, **we rely on time for liveness, not for correctness**. So, if timeouts stop working (e.g., skewed clocks) the messaging system may hang, but it will not violate its guarantees."

**边界与代价**：「时钟只用于活性」有一个例外——**lease read**（§8.3）把时钟用于安全性，假设时钟漂移有界；这是用一致性风险换读性能的显式取舍。CAP/一致性模型的完整谱系（线性一致、顺序一致、因果一致、最终一致）见 [CAP 与一致性模型](cap-and-consistency-models.md)，时钟与全序的关系见 [时钟与顺序](clocks-and-ordering.md)。

**追问：Raft 违反 FLP 吗？** 不违反。FLP 说的是「不存在**确定性**算法在**纯异步**模型下保证终止」。Raft 用随机化超时（概率性打破对称）+ 部分同步假设（超时最终会生效），保证的是「概率 1 终止」而非「确定性有限步终止」，且安全性不依赖时钟。面试答出「FLP 限制的是 liveness 不是 safety，工程用超时绕」即可。

---

## 2. Basic Paxos 与 Multi-Paxos

### 2.1 角色与两阶段

**结论**：Basic Paxos 用 **Prepare/Promise + Accept/Accepted** 两阶段，让多个 Proposer 在互相竞争的情况下仍不会对同一个实例（instance）决定出两个不同的值。角色三分：**Proposer** 提议、**Acceptor** 投票、**Learner** 学习决议（一个节点可以兼任多角）。

| 角色 | 职责 | 持久状态 |
| --- | --- | --- |
| Proposer | 发起提案（编号 n + 值 v），收多数派响应后推进 | 提案编号单调递增 |
| Acceptor | 承诺不再接受编号更小的提案；记录已接受的最大编号提案 | `minProposal`（承诺过的最大编号）、`acceptedProposal`/`acceptedValue` |
| Learner | 收集多数派 Accepted，得知决议 | — |

```mermaid
sequenceDiagram
    participant P as Proposer
    participant A1 as Acceptor 1
    participant A2 as Acceptor 2
    participant A3 as Acceptor 3
    participant L as Learner
    P->>A1: Prepare(n=1)
    P->>A2: Prepare(n=1)
    P->>A3: Prepare(n=1)
    A1-->>P: Promise(n=1, acceptedValue=null)
    A2-->>P: Promise(n=1, acceptedValue=null)
    Note over P: 收到多数派 Promise<br/>若 Promise 带回已接受值，必须选编号最大的那个值
    P->>A1: Accept(n=1, v=X)
    P->>A2: Accept(n=1, v=X)
    A1-->>P: Accepted(n=1)
    A2-->>P: Accepted(n=1)
    Note over P: 多数派 Accepted → X 被选定（chosen）
    P->>L: 广播决议（Learner 也可自行收集 Accepted）
```

**机制**（Paxos Made Simple 的核心规则）：

1. **Prepare(n)**：Acceptor 若 `n > minProposal`，承诺不再接受编号 `< n` 的提案，并返回**已接受的编号最大的提案值**（若有）；否则拒绝。
2. **Accept(n, v)**：Acceptor 若 `n >= minProposal`（承诺未被更大编号推翻），接受 `(n, v)`；否则拒绝。
3. **Proposer 的选值约束**：收到多数派 Promise 后，若其中带回过已接受值，**必须选编号最大的那个值**，不能自由提议——这是「已 chosen 的值不会被推翻」的关键。
4. **chosen 的判定**：多数派 Acceptor 接受了同一个 `(n, v)`，值 v 即被选定；此后任何更高编号的提案都必须携带 v。

**边界与代价**：Basic Paxos 每个实例要 **2 轮 RTT + 多次磁盘 fsync**（Promise 与 Accepted 都要持久化），且**多个 Proposer 并发会活锁**（见 2.2）。它只解决「单个值」的共识；要复制一份日志（多个值），需要 Multi-Paxos。

**追问：为什么 Promise 要带回已接受值？** 防止「新 Proposer 用更高编号覆盖旧决议」。设想 v=X 已被多数派接受但 Proposer 崩溃、Learner 还不知道；新 Proposer 若自由提议 v=Y，就会把已 chosen 的 X 推翻。Promise 带回 X 并强制新 Proposer 继续提 X，决议才不可反悔。

### 2.2 为什么需要两阶段：活锁示例

**结论**：两阶段不是冗余——**Prepare 阶段是「抢占提案权 + 发现已有决议」**。没有它，多个 Proposer 直接 Accept 会互相覆盖；但即使有两阶段，**两个 Proposer 交替 Prepare 仍会活锁**，这正是 Multi-Paxos 选主的动机。

活锁时间线（P1、P2 竞争同一个实例，Acceptor 3 个）：

| 时刻 | 事件 | Acceptor 状态 | 结果 |
| --- | --- | --- | --- |
| t1 | P1 Prepare(n=1)，获多数派 Promise | minProposal=1 | P1 准备 Accept(1, X) |
| t2 | P2 Prepare(n=2)，获多数派 Promise | minProposal=2 | P1 的 Accept(1) 将被拒绝 |
| t3 | P1 Accept(1, X) 被拒；P1 Prepare(n=3) | minProposal=3 | P2 的 Accept(2) 将被拒绝 |
| t4 | P2 Accept(2, Y) 被拒；P2 Prepare(n=4) | minProposal=4 | P1 的 Accept(3) 将被拒绝 |
| … | 交替升级编号，谁也 Accept 不成功 | 编号无限增长 | **活锁**：安全性没破坏，但永不终止 |

**机制**：活锁的根源是**对称竞争**——两个 Proposer 地位对等，互相抢占。打破对称的标准手段是**选一个 leader（distinguished proposer）**，只让它提议，其余节点把请求转发给它。Raft 的随机化选举超时（§3.2）也是打破对称的思路，和 Paxos 选主同源。

**边界与代价**：活锁不违反安全性（不会决定出两个值），只违反活性。FLP 告诉我们活性本就无法在纯异步下保证，工程上靠「选主 + 超时 + 随机退避」把活锁概率压到可忽略。

### 2.3 Multi-Paxos：选主跳过 Prepare、日志空洞

**结论**：Multi-Paxos 的核心思想是——**选一个稳定的 leader，对后续日志实例跳过 Prepare 阶段，直接 Accept**，把每个值的 2 轮 RTT 降为 1 轮。代价是引入「日志空洞」与更复杂的恢复逻辑。

| 维度 | Basic Paxos | Multi-Paxos（稳定 leader） |
| --- | --- | --- |
| 每个值的消息轮次 | 2（Prepare + Accept） | 1（仅 Accept） |
| Proposer 数量 | 任意多个，竞争 | 一个 leader，其余转发 |
| 日志连续性 | 实例独立，可乱序决定 | **允许空洞**：实例 5 已 chosen，实例 3 可能还没决定 |
| 恢复复杂度 | 单实例独立恢复 | leader 切换后要补齐空洞、重确认未决实例 |

**机制**：leader 对实例 i 直接发 Accept(i, v)；若某实例因网络分区未达多数派，就留下空洞。新 leader 上任后要对每个未决实例重新跑 Prepare（或用自己的值填充），把日志补连续。**「日志空洞」是 Multi-Paxos 与 Raft 最直观的区别**：Raft 日志严格连续、无空洞，leader 完整性由选举限制保证（§3.3），不需要「补洞」逻辑。

**边界与代价**：Multi-Paxos 的论文描述（Lamport 2001）只给了骨架，**日志空洞处理、leader 切换、成员变更、快照**都要实现者自己补全——这正是「Paxos 难实现」的根源：论文到生产系统之间有一大片未规定的空白。Raft 论文则把这些子问题全部规定死了（见 §3~§7），这是它「易理解」的工程含义。

**追问：Raft 和 Multi-Paxos 等价吗？** 容错与性能量级等价（都是强 leader + 多数派 + 1 轮复制），但 Raft 用「日志连续 + 选举限制 + 当前任期提交规则」换来了更简单的恢复逻辑；Multi-Paxos 允许空洞与乱序决定，灵活但实现复杂。面试答「Raft 是强 leader 的 Multi-Paxos 变体，用约束换可理解性」即可。

---

## 3. Raft：角色、任期与 Leader 选举

### 3.1 三种角色与 term

**结论**：Raft 把共识拆成三个相对独立的子问题——**leader 选举、日志复制、安全性**。每个节点处于 Follower / Candidate / Leader 三种状态之一；**term（任期）是单调递增的逻辑时钟**，每次选举开启新 term，每个 term 至多一个 leader。

```mermaid
stateDiagram-v2
    [*] --> Follower
    Follower --> Candidate : 选举超时，term+1，发起 RequestVote
    Candidate --> Leader : 赢得多数派选票
    Candidate --> Follower : 收到合法 leader 的 AppendEntries/心跳
    Candidate --> Candidate : 选举超时，term+1 重来（瓜分选票）
    Leader --> Follower : 发现更高 term（或 CheckQuorum 主动退位）
```

| 状态 | 行为 | 源码锚点（etcd raft） |
| --- | --- | --- |
| Follower | 被动响应 leader/candidate 的 RPC；选举超时内没收到心跳就转 Candidate | `stepFollower`、`raft#tickElection` |
| Candidate | 自增 term、给自己投票、并行发 RequestVote；收多数派选票转 Leader | `raft#campaign`、`stepCandidate`、`raft#poll` |
| Leader | 接受客户端提案、复制日志、发心跳维持权威 | `stepLeader`、`raft#tickHeartbeat` |

**机制**：term 的作用有三：

1. **逻辑时钟**：节点发现对方 term 比自己大，立即更新 term 并转 Follower（`raft#Step` 的 term 处理分支）；发现自己 term 更大，拒绝对方消息。
2. **过期信息检测**：旧 leader（term 5）收到新 leader（term 6）的心跳，立刻退位——**term 是 fencing 的第一道防线**（§11）。
3. **每 term 至多一个 leader**：每个节点在一个 term 内只投一票（`r.Vote` 持久化），多数派相交 → 不可能两个 candidate 同 term 都拿多数派。

etcd raft 的消息分发入口是 `raft#Step`，按当前状态路由到 `stepLeader`/`stepFollower`/`stepCandidate`（`r.step(r, m)`）；term 处理在路由之前统一做。注意两个例外（`raft#Step`）：**`MsgPreVote` 与投赞成票的 `MsgPreVoteResp` 不改变本地 term**——这是 PreVote 不扰动集群的关键（§8.1）。

**边界与代价**：term 不是物理时间，**不同节点的 term 可以暂时不一致**（分区侧各自选举）；term 只保证「同一 term 至多一个 leader」，不保证「任意时刻全集群只有一个 leader」——旧 leader 在被通知前仍自认 leader，这正是脑裂读脏的窗口（§11.4）。

**追问：Candidate 收到 AppendEntries 会怎样？** 若对方 term >= 自己 term，承认其 leader 地位、转 Follower（`stepCandidate` 的 `MsgApp`/`MsgHeartbeat` 分支先 `becomeFollower`）；若对方 term 更小，拒绝。这保证「已当选的 leader 能收编还在竞选的节点」。

### 3.2 选举流程与随机化超时

**结论**：Follower 在 **election timeout** 内没收到 leader 心跳就发起选举；**随机化超时**是避免「瓜分选票（split vote）」的关键——它让节点大概率不同时发起选举，从而一轮就选出 leader。

```mermaid
sequenceDiagram
    participant F1 as Follower A
    participant F2 as Follower B
    participant F3 as Follower C
    Note over F1: 选举超时（随机 150~300ms 中先醒）
    F1->>F1: term+1，转 Candidate，自投一票
    F1->>F2: RequestVote(term, lastLogIndex, lastLogTerm)
    F1->>F3: RequestVote(term, lastLogIndex, lastLogTerm)
    F2-->>F1: 投票（日志不旧于自己 + 本 term 未投过）
    F3-->>F1: 投票
    Note over F1: 多数派（含自己）→ 转 Leader
    F1->>F2: 心跳 AppendEntries（空）确立权威
    F1->>F3: 心跳
```

**机制**：

- **投票限制**（`raft#Step` 的 `MsgVote` 分支）：`canVote`（本 term 未投过，或已投给该 candidate）且 `r.raftLog.isUpToDate(candLastID)`（candidate 日志不旧于自己，§3.3）才投赞成票；投赞成票后重置选举计时器。
- **随机化超时**：论文推荐从固定区间随机取（如 **150–300ms**）。etcd raft 的实现是 `raft#resetRandomizedElectionTimeout`：

```go
// etcd raft raft.go（简化）
func (r *raft) resetRandomizedElectionTimeout() {
    r.randomizedElectionTimeout = r.electionTimeout + globalRand.Intn(r.electionTimeout)
}
// 即 randomizedElectionTimeout ∈ [electionTimeout, 2*electionTimeout)
```

- **为什么随机化能避免瓜分选票**：若所有节点超时相同，会同时转 Candidate、同时给自己投票，谁也拿不到多数派，term 空转。随机化让「最先醒的节点」大概率在其他节点超时前就拿到多数派并广播心跳，其余节点收到心跳后重置计时器、放弃竞选。论文实测：150–300ms 区间下选举通常在几十毫秒内完成。

**边界与代价**：随机化是**概率性**保证，不是确定性——极端情况下仍可能连续瓜分选票（term 递增重试），但概率随重试指数下降。超时区间要远大于心跳间隔与网络 RTT（论文建议 election timeout 比广播时间长一个量级），否则 leader 频繁被误判死亡、触发无谓选举。

**追问：为什么选举超时不能太短？** 太短则一次 GC 停顿、一次网络抖动就触发选举，集群频繁换主、写吞吐抖动。etcd 生产中心跳间隔与选举超时通常保持 1:10 量级（如心跳 100ms、选举 1000ms），给 GC 与网络留余量。

### 3.3 选举限制：为什么必须比较日志新旧

**结论**：RequestVote 携带 candidate 的 `lastLogIndex`/`lastLogTerm`，**投票者若发现自己的日志更新，就拒绝投票**。这条「选举限制（Election Restriction）」保证：**新 leader 一定包含所有已提交条目**，无需上任后再向别人补数据。

```go
// etcd raft log.go —— raftLog#isUpToDate（核实自 etcd-io/raft main）
func (l *raftLog) isUpToDate(their entryID) bool {
    our := l.lastEntryID()
    return their.term > our.term || their.term == our.term && their.index >= our.index
}
```

比较规则（论文 §5.4.1）：**先比最后一条的 term，term 大者更新；term 相同再比 index，长者更新**。

**机制**：为什么这条规则能保证 leader 完整性？直觉证明：

1. 已提交条目必然存在于**多数派**节点上（提交定义）；
2. candidate 要当选必须拿到**多数派**选票；
3. 两个多数派必相交 → 至少一个投票者持有该已提交条目；
4. 该投票者只会投给「日志不旧于自己」的 candidate → candidate 的日志至少和它一样新 → **candidate 必然持有该条目**（严格证明见 §5.2）。

**边界与代价**：选举限制让 Raft 的日志**只从 leader 流向 follower**，leader 永不覆盖自己的日志——这是 Raft 比 Multi-Paxos 简单的核心原因之一（不需要「新 leader 补数据」逻辑）。代价是：**日志落后的节点永远选不上 leader**，即使它网络最好、性能最强。落后节点只能先追日志（§4.3、§6）。

**追问：为什么先比 term 再比 index，而不是直接比 index？** 因为 term 代表「哪个 leader 的权威更晚」。一个节点可能 index 很长但都是旧 term 的未提交条目（Figure 8 的 S5 场景），另一个节点 index 短但含新 term 的已提交条目——**term 新才是真的新**。直接比 index 会让持有大量未提交旧条目的节点当选，可能覆盖已提交数据。

---

## 4. Raft：日志复制与提交规则

### 4.1 AppendEntries 与日志一致性检查

**结论**：leader 用 **AppendEntries RPC** 把日志条目复制给 follower；每个 RPC 携带 `prevLogIndex`/`prevLogTerm` 做**一致性检查**——follower 只有在「前一条日志的 index 和 term 都匹配」时才接受新条目，否则拒绝。这保证 **Log Matching Property**：若两个日志在某个 index 上的条目 term 相同，则该 index 之前的所有条目都相同。

```mermaid
flowchart TD
    A["leader: sendAppend(follower)<br/>取 pr.Next 起的条目"] --> B["AppendEntries<br/>prevLogIndex=Next-1, prevLogTerm<br/>entries[], leaderCommit"]
    B --> C{"follower: matchTerm(prev)<br/>前一条 index+term 匹配？"}
    C -->|否| D["拒绝：Reject=true<br/>RejectHint + LogTerm 提示冲突位置"]
    D --> E["leader: MaybeDecrTo 回退 Next<br/>重发（probe 状态）"]
    C -->|是| F["findConflict：找第一条同 index 不同 term 的条目"]
    F --> G["截断冲突后缀，追加新条目<br/>commitTo(min(leaderCommit, lastNewIndex))"]
    G --> H["响应 MsgAppResp(index=lastNewIndex)"]
    H --> I["leader: pr.MaybeUpdate<br/>推进 Match/Next → maybeCommit"]
```

**机制**（etcd raft 锚点）：

- leader 侧 `raft#sendAppend` → `raft#maybeSendAppend`：从 `pr.Next` 取条目，`prevIndex = pr.Next - 1`；若取不到前一条的 term（已被快照压缩），转 `maybeSendSnapshot` 发快照（§6）。
- follower 侧 `raft#handleAppendEntries`：把消息转成 `logSlice`（`m.Index` 即 prevLogIndex、`m.LogTerm` 即 prevLogTerm），交给 `raftLog#maybeAppend`：

```go
// etcd raft log.go —— raftLog#maybeAppend（简化，核实自 main）
func (l *raftLog) maybeAppend(a logSlice, committed uint64) (lastnewi uint64, ok bool) {
    if !l.matchTerm(a.prev) {          // 一致性检查：prev 的 index+term 必须匹配
        return 0, false
    }
    lastnewi = a.prev.index + uint64(len(a.entries))
    ci := l.findConflict(a.entries)    // 第一条「同 index 不同 term」的冲突条目
    switch {
    case ci == 0:                      // 无冲突
    case ci <= l.committed:            // 冲突落在已提交区间 → 不可能，直接 panic
        l.logger.Panicf("entry %d conflict with committed entry", ci)
    default:
        l.append(a.entries[ci-offset:]...)  // 截断冲突后缀，追加新条目
    }
    l.commitTo(min(committed, lastnewi))    // follower 的 commit 不超过 leader 告知值
    return lastnewi, true
}
```

- 拒绝时 follower 带回 `RejectHint`（建议回退到的 index）与 `LogTerm`，leader 用 `raftLog#findConflictByTerm` 按 term 快速定位冲突，而不是每次只回退 1 条（§4.3）。

**边界与代价**：一致性检查是**归纳法**的工程化——只要每次追加都保证「前一条匹配」，日志就从头到尾一致。冲突条目（同 index 不同 term）一定是**未提交**的（已提交条目不可能冲突，代码直接 panic 兜底），所以截断它们不违反安全性。follower 的 `commitIndex` 只能由 leader 告知推进，**自己不能凭「本地存了多数派」就提交**——这是 Figure 8 的教训（§5.1）。

**追问：follower 日志比 leader 长怎么办？** 多出来的后缀一定是旧 leader 留下的未提交条目，`findConflict` 找到冲突点后截断。若 follower 日志比 leader 短，leader 会从 `pr.Next` 逐步补齐（或发快照）。**leader 永远不覆盖自己的日志，follower 永远以 leader 为准**。

### 4.2 commitIndex 推进：多数派匹配 + 当前任期

**结论**：leader 的 `commitIndex` 推进规则是——**存在一条当前任期的条目，已被多数派匹配（Match >= 该 index），则提交它，并间接提交它之前的所有条目**。**前任任期的条目不能靠数副本直接提交**（Figure 8，§5.1）。

```go
// etcd raft raft.go —— raft#maybeCommit（核实自 main）
func (r *raft) maybeCommit() bool {
    // r.trk.Committed() 返回多数派 Match 的中位数（quorum 匹配位置）
    return r.raftLog.maybeCommit(entryID{term: r.Term, index: r.trk.Committed()})
}

// etcd raft log.go —— raftLog#maybeCommit
func (l *raftLog) maybeCommit(at entryID) bool {
    // at.term 由调用方传入 leader 当前任期；matchTerm 要求该 index 的条目 term 与之相等
    if at.term != 0 && at.index > l.committed && l.matchTerm(at) {
        l.commitTo(at.index)
        return true
    }
    return false
}
```

**机制**：`matchTerm(at)` 要求 `at.index` 处的条目 term **等于 leader 当前任期**——这就是「只提交当前任期条目」的代码体现。一旦当前任期条目提交，Log Matching 保证它之前的所有条目（含前任任期）也一致，于是**间接提交**。

新 leader 上任时 `commitIndex` 可能落后（它不知道前任哪些条目已提交）。论文 §8（Client interaction）的做法是**上任即提交一条空白 no-op 条目**，把 commitIndex 推到当前任期；etcd raft 的等价实现是 `raft#committedEntryInCurrentTerm`：

```go
// etcd raft raft.go
func (r *raft) committedEntryInCurrentTerm() bool {
    return r.raftLog.zeroTermOnOutOfBounds(r.raftLog.term(r.raftLog.committed)) == r.Term
}
```

ReadIndex 请求在当前任期首条提交前会被挂起（`pendingReadIndexMessages`），提交后统一释放（§8.3）。

**边界与代价**：「当前任期 + 多数派」是 Raft 安全性的核心约束，**不是性能优化而是正确性要求**。代价是新 leader 上任后要多复制一条（no-op 或首条业务条目）才能推进旧条目的提交——多一次 RTT，换来不需要「补洞/重编号」逻辑。

**追问：committed 和 applied 有什么区别？** committed 是「多数派已持久化、不可反悔」，applied 是「状态机已执行」。条目先 committed 后 applied，**客户端读到的状态可能落后于 commitIndex**（apply 是异步的）。线性一致读要等 `appliedIndex >= readIndex`（§8.3），不能只看 committed。

### 4.3 nextIndex / matchIndex 与回退

**结论**：leader 为每个 follower 维护两个游标——**`nextIndex`（下一条要发的 index，乐观猜测）** 与 **`matchIndex`（已确认匹配的最高 index，保守事实）**。复制成功推进两者，拒绝则回退 `nextIndex` 重试。etcd raft 用 `tracker.Progress` 承载，并加了**三态流控**避免探测风暴。

```go
// etcd raft tracker/progress.go（核实自 main，简化）
type Progress struct {
    Match uint64   // 已确认匹配的最高 index
    Next  uint64   // 下一条要发送的 index（Match < Next）
    State StateType // StateProbe / StateReplicate / StateSnapshot
    RecentActive bool
    MsgAppFlowPaused bool
    Inflights *Inflights // 在途消息滑动窗口
    // ...
}

func (pr *Progress) MaybeUpdate(n uint64) bool {
    if n <= pr.Match { return false }
    pr.Match = n
    pr.Next = max(pr.Next, n+1)   // 不变式：Match < Next
    pr.MsgAppFlowPaused = false
    return true
}
```

| 状态 | 行为 | 何时进入 |
| --- | --- | --- |
| `StateProbe` | 每个心跳间隔至多发 1 条探测，等响应再推进 | 新 follower、复制被拒、快照失败 |
| `StateReplicate` | 乐观推进 Next，批量流水线发送，受 Inflights 窗口流控 | 探测成功、日志追上 |
| `StateSnapshot` | 停发日志，等快照安装完成（`PendingSnapshot`） | follower 落后太多，日志已被压缩（§6） |

**机制**：拒绝回退 `Progress#MaybeDecrTo`：

- `StateReplicate` 下收到拒绝：`Next = Match + 1`（回到已确认位置重探）；
- `StateProbe` 下：`Next = max(min(rejected, matchHint+1), Match+1)`——利用 follower 带回的 `RejectHint`/`LogTerm` **按 term 跳跃回退**，而不是每次减 1。

**边界与代价**：朴素实现「每次拒绝回退 1 条」在 follower 落后很多时会产生 O(N) 轮探测；`RejectHint` + `findConflictByTerm` 把回退降到 O(冲突 term 数)。`StateProbe` 的「每心跳一条」是刻意限速——避免对落后节点狂发无效 AppendEntries 打满网络。代价是落后节点追平需要时间，期间它不参与多数派（但不影响已有多数派的提交）。

**追问：matchIndex 和 nextIndex 为什么不能合成一个？** nextIndex 是**乐观猜测**（发出去还没确认），matchIndex 是**保守事实**（已确认匹配）。提交判定只能用 matchIndex（事实），发送起点用 nextIndex（猜测）。合成一个就无法区分「在途」与「已确认」，要么重复发送要么漏发。

---

## 5. Raft：安全性——Figure 8 与 Leader 完整性

### 5.1 Figure 8：为什么不能数副本提交前任任期条目

**结论**：**一条前任任期的条目即使被多数派存储，也不能直接提交**——它仍可能被未来的 leader 覆盖。Raft 只通过「提交当前任期条目」来间接提交旧条目。这是 Raft 论文 Figure 8 的核心反例，也是面试区分「背过 Raft」与「懂 Raft」的分水岭。

反例时间线（5 节点 S1~S5，index 1 已全部提交 term 1，关注 index 2）：

| 步骤 | 事件 | index 2 的分布 | 能否提交 index 2？ |
| --- | --- | --- | --- |
| (a) | S1 是 term 2 leader，把 term 2 条目复制到 S1、S2 后崩溃 | S1/S2: term2；S3/S4/S5: 空 | 否，未达多数派 |
| (b) | S5 以 term 3 当选（S3/S4/S5 投票），在 index 2 写入 term 3 的**不同**条目后崩溃 | S5: term3 | — |
| (c) | S1 重启，以 term 4 当选，继续把 term 2 条目复制到 S3 | **S1/S2/S3 多数派都是 term2**；S5: term3 | **仍不能**：term 2 是前任任期 |
| (d) | S1 再崩溃；S5 以 term 5 当选（S2/S3/S4 投票：S5 最后日志 term3 > S2/S3 的 term2），用 term3 条目**覆盖** index 2 | index 2 被改写为 term3 | 若 (c) 已提交，这里就**违反一致性** |
| (e) | 正确做法：S1 在崩溃前先把 **term 4（当前任期）** 的一条条目复制到多数派 | term4 条目提交 → index 2 **间接提交** | S5 无法当选（最后 term3 < 4），index 2 安全 |

**机制**：(c) 的陷阱在于——「多数派存储」看起来满足提交条件，但 S5 的日志（term 3）比 S2/S3（term 2）新，选举限制（§3.3）反而**允许 S5 当选并覆盖**。只有当 S1 提交了一条**当前任期（term 4）** 的条目后，S5 的 term 3 日志才「不够新」，选不上 leader，index 2 才真正安全。

代码层面，`raftLog#maybeCommit` 的 `matchTerm(at)`（at.term = leader 当前任期）就是这条规则的强制执行（§4.2）。

**边界与代价**：这条规则让 Raft 的提交判定多了一个「当前任期」约束，新 leader 需要 no-op/首条提交来推进旧条目（§4.2）。论文也承认存在「旧条目已存于所有节点则可安全提交」的特例，但 Raft 为简单起见一律走保守规则。

**追问：为什么其他共识算法（如 Multi-Paxos）没有这个问题？** 因为它们的新 leader 会**用自己的任期号重新复制旧条目**（重编号），旧条目以新任期身份被提交。Raft 选择**保留条目原始 term**（不重编号），日志更易推理、新 leader 发送的旧条目更少，代价就是必须加「当前任期提交」规则。需要说明：§5.4.2 只解释了「为何保留原始 term」，与 Multi-Paxos 重编号的对比是本文的归纳，论文未直接给出。

### 5.2 Leader 完整性证明直觉

**结论**：**Leader Completeness Property**——若某条目在 term T 被提交，则所有 term > T 的 leader 都包含该条目。证明用反证法，关键是找到「既接受过该条目、又给新 leader 投过票」的**交集投票者（voter）**。

证明骨架（论文 §5.4.3，Figure 9）：

1. 假设 term T 的 leader 提交了条目 e，但某个更高 term U 的 leader（leaderU）**不含** e；取满足条件的**最小** U。
2. e 在 term T 提交 → 多数派存了 e；leaderU 当选 → 多数派投了票。**两个多数派相交**，存在 voter 既存了 e 又投了 leaderU。
3. voter 必然**先接受 e 再投票**（否则它会因 term 更高而拒绝 leaderT 的 AppendEntries）；且投票时仍存着 e（中间 leader 都含 e、leader 不删条目、follower 只删与 leader 冲突的条目）。
4. voter 投了 leaderU → leaderU 日志**不旧于** voter（选举限制）。分两种情况矛盾：
   - **最后 term 相同**：leaderU 日志至少和 voter 一样长 → 含 e，矛盾；
   - **leaderU 最后 term 更大**：该 term 的 leader 由「最小 U」假设也含 e → 由 Log Matching，leaderU 也含 e，矛盾。
5. 故假设不成立，Leader Completeness 成立。再由它推出 **State Machine Safety**：同一 index 不会在不同节点应用不同命令。

**边界与代价**：证明依赖三个前提——**多数派相交、选举限制、leader 不覆盖自己日志**。三者缺一不可，这也解释了为什么 Raft 的每条规则都不是冗余。面试不要求背证明，但能说出「交集投票者 + 日志新旧比较 → 矛盾」就体现了理解深度。

### 5.3 状态机安全与客户端语义

**结论**：Leader Completeness + Log Matching → **State Machine Safety**：若某节点在 index i 应用了命令 c，其他节点永远不可能在 index i 应用不同的命令。但**共识只保证日志一致，不保证客户端「恰好执行一次」**——leader 提交后、响应前崩溃，客户端重试会导致命令被执行两次。

**机制**：论文 §8（Client interaction）的解法是**客户端为每条命令分配唯一序列号**，状态机记录每个客户端已处理的最新序列号与响应；收到重复序列号直接返回缓存响应，不重新执行。这是「exactly-once apply」的标准做法，与业务层幂等（去重表、唯一键）同源，见 [幂等与去重](idempotency-and-dedup.md)。

**边界与代价**：共识层去重只覆盖「同一客户端的重试」；跨客户端、跨会话的重复要靠业务幂等键。etcd 的 MVCC revision、ZooKeeper 的 zxid 都可充当单调 fencing 标识（§11.3），但**它们不是业务幂等键**——业务去重仍要用订单号等业务标识。

**追问：Raft 能保证线性一致吗？** 日志复制本身保证全序，但**读**要额外处理（§8.3）：直接读 leader 本地可能读到已被废黜的旧 leader 的脏数据。线性一致读需要 ReadIndex 或 lease；写请求的线性一致由「提交后响应」保证。

---

## 6. Raft：日志压缩与快照

### 6.1 为什么需要快照

**结论**：日志不能无限增长——**磁盘会满、重启回放会越来越慢、落后太多的 follower 无法靠 AppendEntries 追平**。快照（snapshot）把「某一时刻的状态机状态」固化，丢弃该点之前的日志，是 RSM 的必需品而非可选优化。

| 问题 | 没有快照 | 有快照 |
| --- | --- | --- |
| 磁盘占用 | 日志无限增长 | 只保留快照点之后的日志 |
| 重启恢复 | 回放全部日志，O(N) | 加载快照 + 回放少量增量 |
| 落后节点追平 | 逐条 AppendEntries，可能追不上 | InstallSnapshot 一次到位 |
| 成员变更 | 新节点要全量日志 | 新节点装快照即可参与 |

**机制**：每个节点**独立**对自己的状态机做快照（不需要共识），记录快照的 `lastIncludedIndex`/`lastIncludedTerm` 与当时的集群配置 `ConfState`，然后丢弃该 index 之前的日志。论文 §7 强调快照必须包含**配置信息**，否则成员变更历史会丢失。

**边界与代价**：快照是**写时复制（COW）** 或 fork 子进程做的，避免阻塞状态机 apply（Redis RDB 的 fork+COW 同理，见 [Redis 总结 §3.1](../redis/summary.md)）。快照太大则生成与传输都贵；太小则压缩收益低。etcd 用 `--snapshot-count` 控制每多少条 apply 触发一次快照。

### 6.2 InstallSnapshot 与 etcd 实现

**结论**：当 follower 落后太多、leader 已无它需要的日志（`pr.Next` 之前的条目被压缩），leader 改发 **InstallSnapshot RPC**（论文 Figure 13），把整个快照推给 follower；follower 用快照替换自己的状态机与日志前缀。

```mermaid
flowchart TD
    A["leader: maybeSendAppend<br/>取 pr.Next-1 的 term 失败（已压缩）"] --> B["maybeSendSnapshot<br/>pr.RecentActive 为真才发"]
    B --> C["pr.BecomeSnapshot(sindex)<br/>PendingSnapshot=sindex，停发日志"]
    C --> D["MsgSnap（分块传输快照）"]
    D --> E{"follower: handleSnapshot → restore"}
    E -->|快照 index > committed| F["丢弃旧日志前缀，加载快照<br/>重建 ProgressTracker 与配置"]
    E -->|快照 index <= committed| G["忽略（本地已更新）"]
    F --> H["MsgAppResp(index=lastIndex)"]
    H --> I["leader: MsgSnapStatus 成功<br/>pr 转 StateProbe → 追平后 StateReplicate"]
```

**机制**（etcd raft 锚点，核实自 main）：

- leader：`raft#maybeSendAppend` 取不到 `pr.Next-1` 的 term 时转 `raft#maybeSendSnapshot`；`pr.BecomeSnapshot(sindex)` 进入 `StateSnapshot`（`IsPaused()` 恒真，停发日志）；快照临时不可用（`ErrSnapshotTemporarilyUnavailable`）则本轮不发、下轮重试。
- follower：`raft#handleSnapshot` → `raft#restore`：若 `snapshot.Index <= committed` 直接忽略；否则 `raftLog.restore(s)` 重建日志，`confchange.Restore` 恢复配置，再回 `MsgAppResp`。
- 快照失败/成功都经 `MsgSnapStatus` 把 progress 转回 `StateProbe`，失败时清 `PendingSnapshot`。

**边界与代价**：InstallSnapshot 是**全量传输**，大状态机（GB 级）会打满网络——所以 TiKV 等系统用 Region 分片把单个 Raft 组的状态控制在较小粒度（§8.5）。快照期间 leader 仍正常服务其他 follower，但对该 follower 的复制暂停。

**追问：快照会破坏一致性吗？** 不会。快照只压缩**已提交**日志的前缀，`lastIncludedIndex/Term` 保留了 Log Matching 所需的锚点；后续 AppendEntries 的一致性检查仍能从快照点接续。follower 装快照等价于「快速回放完前缀日志」，状态机结果相同。

---

## 7. Raft：成员变更——单步与 Joint Consensus

### 7.1 直接切换为什么危险：双多数派

**结论**：集群从旧配置 Cold 直接切换到新配置 Cnew，**切换瞬间可能同时存在两个不相交的多数派**，各自选出 leader、各自提交冲突日志——安全性被破坏。成员变更必须保证「任意时刻的多数派都相交」。

反例（3 节点 {S1,S2,S3} 扩到 5 节点 {S1,S2,S3,S4,S5}，直接切换）：

| 时刻 | 事件 | 多数派 |
| --- | --- | --- |
| t1 | S1 是 Cold leader；配置变更条目发出，S3、S4、S5 先收到并切到 Cnew | S1 仍按 Cold 计票 |
| t2 | S1 与 S3/S4/S5 分区；S1 只有 S2 跟随 | Cold 多数派 = {S1,S2}（2/3） |
| t3 | S3/S4/S5 侧按 Cnew 选举，S4 当选 | Cnew 多数派 = {S3,S4,S5}（3/5） |
| t4 | 两个 leader 各自提交日志 | **{S1,S2} ∩ {S3,S4,S5} = ∅** → 双写、数据分歧 |

**机制**：根源是 Cold 的多数派（2/3）与 Cnew 的多数派（3/5）**可能不相交**。只要变更过程中存在「一部分节点用 Cold、另一部分用 Cnew」的窗口，且两个多数派不相交，就可能双 leader。

### 7.2 Joint Consensus（Cold,new）

**结论**：论文 §6 的解法是**联合共识（Joint Consensus）**：引入中间配置 `Cold,new`，**任何决定都要同时拿到 Cold 多数派和 Cnew 多数派**。两个多数派各自内部相交，且联合配置下不可能出现「Cold 多数派 + Cnew 多数派互不相交却都通过」的情况。

```mermaid
flowchart LR
    A["Cold<br/>{S1,S2,S3}"] -->|提交 Cold,new 条目| B["Cold,new<br/>决定需 Cold 多数派 ∧ Cnew 多数派"]
    B -->|提交 Cnew 条目| C["Cnew<br/>{S1,S2,S3,S4,S5}"]
```

**机制**：

1. leader 提交 `Cold,new` 配置条目；此后所有日志提交都要**双多数派**确认。
2. `Cold,new` 提交后，leader 提交 `Cnew` 条目；Cnew 生效后变更完成。
3. 不在 Cnew 中的节点（被移除者）在 Cnew 提交后下线。

**边界与代价**：Joint Consensus 正确但**复杂**——要维护两套配置、双多数派计票、中间态恢复。Ongaro 博士论文 §4.3 保留了它作为「任意配置变更」的通用方案，但**推荐更简单的单步变更**（§7.3）。etcd raft 两者都支持：`pb.ConfChangeV2` 经 `raft#applyConfChange` 分派到 `confchange.Changer#EnterJoint`/`#LeaveJoint`/`#Simple`：

```go
// etcd raft raft.go —— applyConfChange 的分派（核实自 main）
if cc.LeaveJoint() {
    return changer.LeaveJoint()
} else if autoLeave, ok := cc.EnterJoint(); ok {
    return changer.EnterJoint(autoLeave, cc.Changes...)  // autoLeave=true 时提交后自动 LeaveJoint
}
return changer.Simple(cc.Changes...)  // 单步变更
```

`EnterJoint` 把当前 incoming 配置复制到 outgoing（`(1 2 3)&&()` → `(1 2 3)&&(1 2 3)`），再对 incoming 施加变更；`LeaveJoint` 清空 outgoing、把暂存的 `LearnersNext` 提升为 learner。`AutoLeave` 让联合配置在提交后自动退出，无需第二条显式命令。

### 7.3 单步变更：一次只加/减一个节点

**结论**：博士论文 §4.1 的**单步变更（single-server change）**——每次只增加或移除一个节点——天然保证新旧多数派相交，**不需要 Joint Consensus**。这是 etcd、TiKV 等系统的默认做法。

**机制**：为什么一次一个就安全？设旧配置 n 个节点、新配置 n±1 个：

- 旧多数派 = `⌊n/2⌋+1`，新多数派 = `⌊(n±1)/2⌋+1`；
- 两者之和 > n（节点总数），由鸽巢原理**必然相交**。

例如 3→4：旧多数派 2、新多数派 3，和为 5 > 4，必相交；4→3：旧 3、新 2，和 5 > 4，必相交。**任意两个相邻配置的多数派都相交**，所以单步切换不会双 leader。多节点变更拆成一系列单步即可。

**etcd raft 的工程约束**（README + `stepLeader` 核实）：

- **一次只允许一个未提交的配置变更**：`pendingConfIndex > applied` 时拒绝新变更（"possible unapplied conf change"）；
- **配置在 apply 时生效，而非 append 时**：变更条目按旧配置提交，apply 后才切新配置——避免「用新配置提交自己的变更条目」的循环；
- `Changer#Simple` 显式拒绝一次改多个 voter（"more than one voter changed without entering joint config"）。

**边界与代价**：

- **新节点先以 learner 加入**：learner 只收日志不投票，追平后再升 voter——避免空日志节点拉低多数派质量、拖慢提交。这是 etcd/TiKV 的标准实践。
- **单步变更并非绝对无坑**：博士论文仓库 README 明确标注单步变更曾发现一个微妙 bug（见 raft-dev 讨论 t4xj6dJTP6E），修复后才安全。这提醒我们：**成员变更是共识里最易错的部分，能用成熟库就别手写**。
- 被移除的旧 leader 要等变更提交后才退位，期间它仍可能接受提案（但无法在新配置下提交）。

**追问：为什么配置变更条目本身也要走共识？** 因为「集群有哪些节点」本身就是状态机的一部分，必须全序一致。若 leader 私自改配置不复制， follower 的配置会与 leader 分歧，多数派计票就乱了。配置变更条目和普通日志条目一样提交、apply，只是 apply 时额外切换计票配置。

---

## 8. Raft 工程优化（etcd raft 锚点）

### 8.1 PreVote：防止分区恢复后 term 暴涨

**结论**：节点被分区后会不断自增 term 发起选举（选不上）；**分区恢复时它的高 term 会传染全集群，迫使健康 leader 退位、触发无谓重选**。PreVote（博士论文 §9.6）在正式选举前加一轮「预投票」：**先确认多数派愿意投我，才自增 term**。

**机制**：

- 分区期间：节点发 PreVote（term = 当前+1），但多数派收不到/拒绝 → **本地 term 不递增**；
- 恢复后：其他节点一直收到健康 leader 心跳，拒绝 PreVote → 该节点 term 仍不涨；收到 leader 心跳后直接转 Follower，**集群无扰动**。

```go
// etcd raft raft.go —— raft#campaign（核实自 main，简化）
func (r *raft) campaign(t CampaignType) {
    if t == campaignPreElection {
        r.becomePreCandidate()
        voteMsg = pb.MsgPreVote
        term = r.Term + 1   // 预投票用「下一任期」，但不递增 r.Term
    } else {
        r.becomeCandidate()
        voteMsg = pb.MsgVote
        term = r.Term
    }
    // 自投一票 + 向其他 voter 发 voteMsg
}
```

`raft#Step` 对 `MsgPreVote` 与赞成的 `MsgPreVoteResp` **不更新本地 term**；预投票获多数派后才 `campaign(campaignElection)` 正式自增 term 竞选。

**边界与代价**：PreVote 多一轮 RTT，选举略慢（论文实测影响可忽略）。**etcd 中 PreVote 通常与 CheckQuorum 一起开**：CheckQuorum 开启时，租约内（最近收到 leader 心跳）的 follower 会忽略更高 term 的投票请求（`raft#Step` 的 `inLease` 守卫，`campaignTransfer` 除外）——这正是博士论文要求的「投票者至少一个选举超时没收到合法 leader 心跳才考虑投票」。只开 PreVote 不开 CheckQuorum，这层保护会打折。

**追问：PreVote 和随机化超时都解决选举问题，区别是什么？** 随机化超时解决「同时竞选瓜分选票」（对称竞争）；PreVote 解决「分区节点高 term 扰动健康集群」（不对称信息）。两者正交，生产建议都开。

### 8.2 CheckQuorum：leader 失去多数派主动退位

**结论**：CheckQuorum 让 leader **每个选举超时检查一次「最近是否收到多数派 follower 的消息」**，收不到就主动退位为 Follower。它防止「旧 leader 在少数派侧苟活、继续接受无法提交的写」，也是 lease read 的安全前提。

**机制**（etcd raft 锚点）：

```go
// raft#tickHeartbeat（leader 每个 tick 调用，简化）
r.heartbeatElapsed++
r.electionElapsed++
if r.electionElapsed >= r.electionTimeout {   // 注意：用非随机化的 electionTimeout
    r.electionElapsed = 0
    if r.checkQuorum {
        r.Step(&pb.Message{From: r.id, Type: pb.MsgCheckQuorum})
    }
}

// stepLeader 的 MsgCheckQuorum 分支
if !r.trk.QuorumActive() {   // 多数派 RecentActive 为假
    r.becomeFollower(r.Term, None)   // 主动退位
}
r.trk.Visit(func(id uint64, pr *tracker.Progress) {
    if id != r.id { pr.RecentActive = false }   // 重置，下轮重新统计
})
```

`RecentActive` 在收到 follower 任何消息（`MsgAppResp`/`MsgHeartbeatResp`）时置真。

**边界与代价**：CheckQuorum 让 leader 在分区后**更快退位**（不必等更高 term 来通知），缩小脑裂窗口；代价是网络短暂抖动可能让 leader 误退位、触发重选。它与 PreVote 配合：退位的 leader 重新竞选要走 PreVote，不会拿高 term 扰动集群。`Config.validate` 强制 **`ReadOnlyLeaseBased` 必须开启 CheckQuorum**（§8.3）。

### 8.3 线性一致读：ReadIndex vs lease read

**结论**：**leader 不能直接读本地状态返回**——它可能已被废黜而不自知（旧 leader），或刚上任还不知道哪些条目已提交。线性一致读有两条路：**ReadIndex（多数派心跳确认，安全）** 与 **lease read（租约内直接读，依赖时钟）**。

**为什么不能直接读本地**（论文 §8 Client interaction；lease 的详细讨论见博士论文 §6.4.1）：

1. leader 可能已被更高 term 的新 leader 取代，本地状态是旧的；
2. 新 leader 上任时 commitIndex 可能落后，不知道前任哪些条目已提交（§4.2）。

**ReadIndex 机制**（etcd raft `ReadOnlySafe`，默认）：

```mermaid
sequenceDiagram
    participant App as 应用层
    participant L as Leader
    participant F1 as Follower 1
    participant F2 as Follower 2
    App->>L: ReadIndex(ctx, rctx)
    Note over L: 当前任期首条未提交 → 挂起 pendingReadIndexMessages
    L->>L: readOnly.addRequest(commitIndex, m)<br/>记录 readIndex = 当前 commitIndex
    L->>F1: 心跳（携带 heartbeatCtx）
    L->>F2: 心跳
    F1-->>L: MsgHeartbeatResp（回显 ctx）
    F2-->>L: MsgHeartbeatResp
    L->>L: recvAck → 多数派确认 → advance/maybeAdvance
    L-->>App: Ready.ReadStates{Index, RequestCtx}
    Note over App: 等 appliedIndex >= Index 后读本地状态机
```

- leader 收到 `MsgReadIndex`：若 `!committedEntryInCurrentTerm()` 先挂起；否则单 voter 集群走快路径，多 voter 集群 `readOnly.addRequest(r.raftLog.committed, m)` + 自 ack + `bcastHeartbeat`；
- 多数派心跳 ack 后，`readOnly` 推进，产出 `ReadState{Index, RequestCtx}` 经 `Ready.ReadStates` 交给应用；
- **follower 也能发起 ReadIndex**：`stepFollower` 把 `MsgReadIndex` 转发给 leader，leader 回 `MsgReadIndexResp`，follower 拿到安全 readIndex 后等本地 apply 追上再读——**读流量可分散到 follower**。

**版本差异（read_only.go）**：

| 版本 | 结构 | 关键方法 |
| --- | --- | --- |
| etcd 3.5（`go.etcd.io/etcd/raft/v3`） | `pendingReadIndex map[string]*readIndexStatus` + `readIndexQueue []string`；`readIndexStatus{req, index, acks map[uint64]bool}` | `addRequest`/`recvAck`/`advance`/`lastPendingRequestCtx` |
| etcd 3.6+（`go.etcd.io/raft/v3` main） | `acks map[uint64]uint64` + `unconfirmedReads []*readIndexRequest` + `confirmedReads` 计数 | `addRequest`/`recvAck`/`maybeAdvance`/`heartbeatCtx`（按队列位置而非原始 ctx 计 ack） |

**etcd 服务端的线性一致读链路**（核实自 etcd `release-3.5` `server/etcdserver/v3_server.go`）：

```text
Range(!Serializable)
  → EtcdServer#linearizableReadNotify      // 通知 readwaitc，等 notifier
  → linearizableReadLoop
  → EtcdServer#requestCurrentIndex         // 等 readStateC，按 requestID 匹配，500ms 重试
  → EtcdServer#sendReadIndex → s.r.ReadIndex(ctx, ctxToSend)
  → 拿到 confirmedIndex 后 applyWait.Wait(confirmedIndex)   // 等 apply 追上
  → nr.notify(nil) → doSerialize → 读 MVCC
```

`Serializable=true` 的读**跳过** ReadIndex，直接读本地（可能脏，换性能）——这是 etcd 给用户的显式取舍开关。

**lease read 机制**（`ReadOnlyLeaseBased`）：leader 在「租约有效」内**直接返回 commitIndex，不发心跳**。租约由心跳维持：leader 刚收到多数派心跳响应，则认为「在一个选举超时内自己仍是 leader」（因为 follower 在这段时间内不会投票给别人）。

```go
// etcd raft raft.go —— stepLeader MsgReadIndex 的 lease 分支（核实自 main）
case ReadOnlyLeaseBased:
    // 直接用 r.raftLog.committed 响应，无心跳轮次
    if resp := r.responseToReadIndexReq(m, r.raftLog.committed); resp.GetTo() != None {
        r.send(resp)
    }
```

与 ReadIndex 一样，lease 模式也要求**当前任期首条已提交**——`stepLeader` 在分派 `ReadOnlySafe`/`ReadOnlyLeaseBased` 之前统一检查 `committedEntryInCurrentTerm()`，未满足则挂起（`pendingReadIndexMessages`）。

**边界与代价**：

| 维度 | ReadIndex | lease read |
| --- | --- | --- |
| 每次读的开销 | 一轮多数派心跳 RTT | 无网络开销，本地读 |
| 安全性依赖 | 多数派相交（不依赖时钟） | **服务器间时钟漂移有上界**（博士论文 §6.4.1；假设被违反时可能返回任意陈旧信息） |
| 前置条件 | 当前任期首条已提交 | 当前任期首条已提交 + **必须开 CheckQuorum**（`Config.validate` 强制） |
| 风险 | 无（安全） | 时钟跳变/GC 停顿可能让旧 leader 在租约内读到脏数据 |

lease read 把时钟用于**安全性**，是 §1.3「时钟只用于活性」的显式例外。博士论文 §6.4.1 专门讨论「用时钟减少读消息」。生产默认 ReadIndex；读极热且时钟可信（NTP 严格同步、无长 GC）才考虑 lease。时钟与一致性的完整讨论见 [时钟与顺序](clocks-and-ordering.md)。

**追问：ReadIndex 为什么要等 appliedIndex >= readIndex？** readIndex 只是「该位置已提交」，状态机可能还没 apply 到那。直接读会读到落后状态，违反线性一致。etcd 用 `applyWait.Wait(confirmedIndex)` 阻塞到 apply 追上。

### 8.4 pipeline、批量与并行落盘

**结论**：稳定 leader 复制日志的热路径上，etcd raft 用**乐观流水线 + 滑动窗口流控 + 消息/条目批量 + leader 并行落盘**把吞吐拉满。这些是 README 明确列出的优化，也是博士论文 §10.2 的工程落地。

| 优化 | 机制 | 锚点 |
| --- | --- | --- |
| 乐观流水线 | `StateReplicate` 下不等响应就推进 Next 继续发，用响应回填 Match | `Progress#MaybeUpdate`、`SentEntries` |
| 滑动窗口流控 | `Inflights` 限制在途消息数/字节数（`MaxInflight`/`MaxInflightBytes`），满则 `MsgAppFlowPaused` | `Progress#IsPaused`、`Inflights.Full()` |
| 消息批量 | 多个 Raft 消息合并一次网络 IO | README "Batching Raft messages" |
| 条目批量 | 多条日志合并一次 fsync | README "Batching log entries" |
| leader 并行落盘 | leader 写本地磁盘与复制 follower 并行，不互相等待 | README "Writing to leader's disk in parallel"（博士论文 §10.2.1） |
| 异步存储写（3.6+） | `AsyncStorageWrites`：磁盘 IO 移出 raft 主循环，经 `MsgStorageAppend`/`MsgStorageApply` 异步完成 | `node#run` 的 `asyncStorageWrites` 分支 |

**机制**：`raft#appendEntry` 给条目打上当前 term/index 后，**给自己发一条 `MsgAppResp`**，这条自 ack 被路由到 `msgsAfterAppend`——**必须等本地持久化完成才计入多数派**，保证「leader 自己也算一票」的票是持久的。`bcastAppend` 遍历所有 follower 调 `sendAppend`。

**边界与代价**：流水线用「乐观猜测 + 事后回退」换吞吐，拒绝时回退成本由 `RejectHint` 摊薄（§4.3）。批量增大吞吐但增加单条延迟（攒批等待），与 Kafka 的 `linger.ms` 取舍同源（见 [Kafka 总结 §5.1](../kafka/summary.md)）。异步存储写（3.6）进一步解耦 raft 状态机与磁盘 IO，但应用层要正确处理 `MsgStorageAppend`/`MsgStorageApply` 的完成通知，编程模型更复杂。

### 8.5 Multi-Raft：用分片绕开单组吞吐天花板

**结论**：单个 Raft 组的写吞吐受「leader 单点 + 多数派 RTT」限制，**Multi-Raft 把数据分成多个 Region，每个 Region 一个独立 Raft 组**，leader 分散在不同节点，写吞吐随分片数水平扩展。这是 TiKV、CockroachDB 的核心架构（概念级）。

**机制**（TiKV 官方 deep-dive 口径）：

- **Region 是 Raft 组单位**：一段连续 key 范围（如 `[a, c)`）对应一个 Raft 组，默认 3 副本；
- **分裂/合并**：Region 过大分裂（`[a,c) → [a,b)+[b,c)`），过小且相邻则合并——分裂/合并本身也是共识命令；
- **批量驱动**：一个事件循环每 ~1000ms tick 遍历所有 Raft 组，用 RocksDB `WriteBatch` 批量落盘所有组的日志，复用节点间连接批量发消息，再批量 apply。

```mermaid
flowchart TB
    subgraph Node1["节点 1"]
        R1L["Region A leader"]
        R2F["Region B follower"]
    end
    subgraph Node2["节点 2"]
        R1F["Region A follower"]
        R2L["Region B leader"]
    end
    subgraph Node3["节点 3"]
        R1F2["Region A follower"]
        R2F2["Region B follower"]
    end
    R1L --> R1F
    R1L --> R1F2
    R2L --> R2F
    R2L --> R2F2
```

**边界与代价**：Multi-Raft 把「单组共识」变成「调度问题」——心跳/消息/落盘都要批量，否则上万 Region 的独立定时器与网络请求会压垮节点。跨 Region 事务要额外协议（见 [分布式事务](distributed-transactions.md)）；Region 分裂瞬间的路由与一致性由 PD（Placement Driver）协调。分片策略本身见 [一致性哈希与分片](consistent-hashing-and-sharding.md)。

**追问：Multi-Raft 和 Kafka 分区有什么区别？** 都是分片并行，但 Kafka 分区用 ISR 模型（f+1 副本容 f 故障，见 [Kafka 总结 §4.1](../kafka/summary.md)），Multi-Raft 每个 Region 是标准多数派 Raft（2f+1）。Kafka 的 ISR 换吞吐与动态成员，Raft 换强一致与简单恢复——两者是不同取舍，不是谁替代谁。

---

## 9. ZAB：ZooKeeper 的原子广播

### 9.1 ZXID：epoch + counter

**结论**：ZAB（ZooKeeper Atomic Broadcast）用 **ZXID** 标识每个提案（proposal）：**64 位 = 高 32 位 epoch（leader 任期）+ 低 32 位 counter（任期内递增计数）**。epoch 随 leader 更替递增，counter 每任期内从 0 重新计。

```java
// ZooKeeper ZxidUtils（核实自 apache/zookeeper master）
public static long makeZxid(long epoch, long counter) {
    return (epoch << 32L) | (counter & 0xffffffffL);
}
public static long getEpochFromZxid(long zxid)   { return zxid >> 32L; }
public static long getCounterFromZxid(long zxid) { return zxid & 0xffffffffL; }
```

**机制**：新 leader 上任时取「见过的最大 epoch」e，把下一个 zxid 设为 `(e+1, 0)`（官方 Internals 文档）。**leader activation 保证一个 epoch 只有一个 leader 使用**，所以「leader 简单递增 zxid」就能保证全局唯一。counter 溢出（低 32 位到 `0xffffffff`）时 `Leader#propose` 抛 `XidRolloverException` 强制重新选举、开启新 epoch——这是 zxid 空间的自我保护。

**边界与代价**：ZXID 与 Raft 的 `(index, term)` 神似但不同：**Raft 的 index 全局连续、term 标在每条条目上；ZXID 的 counter 每任期重置，epoch 标在整个任期上**。ZXID 可直接当 fencing token（单调递增，§11.3），也可作分布式 ID 的单调来源（见 [分布式 ID 生成](distributed-id-generation.md)），但 counter 每任期重置意味着**跨任期不能只看 counter**。

### 9.2 崩溃恢复：选举 + 数据同步

**结论**：ZAB 的崩溃恢复分两步——**FastLeaderElection 选出 leader**（保证它见过最高 zxid），然后**leader 与 follower 数据同步 + NEW_LEADER 提案多数派确认**，之后才进入广播。官方 Internals 称之为 **Leader activation** 阶段。

**选举**（`FastLeaderElection#lookForLeader`，核实自 master）：

```java
// totalOrderPredicate：比较优先级 peerEpoch → zxid → server id
return ((newEpoch > curEpoch)
        || ((newEpoch == curEpoch)
            && ((newZxid > curZxid)
                || ((newZxid == curZxid) && (newId > curId)))));
```

- 每轮选举 `logicalclock`（electionEpoch）递增，节点先投自己（`updateProposal(getInitId(), getInitLastLoggedZxid(), getPeerEpoch())`），广播 notification；
- 收到更优提案（epoch 大 → zxid 大 → sid 大）就改投并重新广播；`recvset` 收集投票，`voteSet.hasAllQuorums()` 判定多数派收敛；
- 收敛后再等 `finalizeWait`（200ms）确认无更优提案，才结束选举；通知超时按指数退避（`notTimeout << 1`，上限 60s）。

**数据同步**（`Leader#lead` + `LearnerHandler#syncFollower`）：

```mermaid
sequenceDiagram
    participant F as Follower
    participant L as 新 Leader
    Note over L: FastLeaderElection 当选（epoch/zxid/sid 最优）
    F->>L: FOLLOWERINFO（peerLastZxid, peerEpoch）
    L->>F: LEADERINFO（newEpoch）
    F->>L: ACKEPOCH
    L->>L: syncFollower：判定 DIFF / TRUNC / SNAP
    L->>F: 缺失提案 / 截断指令 / 全量快照
    L->>F: NEWLEADER（zxid=(e+1,0)）
    F->>L: ACK NEWLEADER（同步完成后）
    Note over L: 多数派 ACK NEWLEADER → COMMIT
    L->>F: UPTODATE
    Note over L: 进入 BROADCAST，开始接受写
```

`LearnerHandler#syncFollower` 的三种同步策略（核实自 master）：

| 策略 | 触发条件 | 动作 |
| --- | --- | --- |
| **DIFF** | follower 的 zxid 在 leader 的 committedLog 范围内（或已同步） | 增量补发缺失提案 |
| **TRUNC** | follower 的 zxid **超前** leader（旧 leader 的未确认残留），且同 epoch | 让 follower 截断到 leader 的 maxCommittedLog |
| **SNAP** | follower 落后太多（超出 committedLog + txnlog），或跨 epoch 无法 TRUNC | 发全量快照 |

**关键约束**：TRUNC **不能跨 epoch**（`queueCommittedProposals` 显式检查，跨 epoch 转 SNAP）；NEWLEADER 必须多数派 ACK 并 COMMIT 后 leader 才激活。这里要区分「清除残留」的边界：**凡是被旧 epoch 多数派 ACK 过的提案，必然被新 leader 保留**——FastLeaderElection 选出的是 quorum 内 zxid 最大的节点，任何多数派 ACK 的提案都至少存在于一个 quorum 成员上，因而必在新 leader 日志中，并在 leader activation 阶段随 NEW_LEADER 一并提交；**只有未被多数派 ACK 的少数派残留**（旧 leader 发出但未凑齐多数派）才会被 TRUNC/SNAP 清除。（该结论由 ZooKeeper Internals 的提交/选举规则推导，ZAB 论文未逐字给出。）

**边界与代价**：ZAB 的恢复是**显式同步阶段**（DIFF/TRUNC/SNAP + NEWLEADER），比 Raft 的「选举限制 + 隐式日志追平」更重，但换来「leader 激活前状态已确定」。Internals 把「leader 见过最高 zxid」与「多数派承诺跟随」并列为选举必须满足的两个条件：**选举协议保证 leader 见过最高 zxid；NEW_LEADER 的多数派 ACK 把「多数派承诺跟随」从投票意图落实为可提交的事实**。

### 9.3 消息广播：类两阶段提交

**结论**：ZAB 的广播阶段（Active messaging）是**类 2PC**：leader 发 PROPOSAL → follower 写本地 txnlog 后 ACK → leader 收**多数派 ACK** 后发 COMMIT → follower apply。官方文档称之为「similar to a classic two-phase commit」，但**它不是分布式事务**（没有回滚、没有跨资源协调，见 [分布式事务](distributed-transactions.md)）。

```mermaid
sequenceDiagram
    participant C as Client
    participant L as Leader
    participant F1 as Follower 1
    participant F2 as Follower 2
    C->>L: 写请求
    L->>L: propose：分配 zxid，写本地 txnlog
    L->>F1: PROPOSAL(zxid)
    L->>F2: PROPOSAL(zxid)
    F1->>F1: 写 txnlog
    F2->>F2: 写 txnlog
    F1-->>L: ACK(zxid)
    F2-->>L: ACK(zxid)
    L->>L: processAck → tryToCommit<br/>多数派 ACK 且 zxid-1 已提交
    L->>F1: COMMIT(zxid)
    L->>F2: COMMIT(zxid)
    L->>C: 响应（apply 后）
```

**机制**（`Leader#processAck` → `tryToCommit`，核实自 master）：

```java
p.addAck(sid);                          // 记录该 follower 的 ACK
boolean hasCommitted = tryToCommit(p, zxid, followerAddr);

// tryToCommit 关键约束：
if (outstandingProposals.containsKey(zxid - 1)) return false;  // 必须按 zxid 顺序提交
if (!p.hasAllQuorums()) return false;                          // 多数派 ACK
// 通过后：commit(zxid) + inform(p)，广播 COMMIT
```

**顺序提交约束**（`zxid-1` 未提交则当前不能提交）保证 COMMIT 全序——这与 Raft 的 commitIndex 单调推进等价。reconfig 期间 `hasAllQuorums` 要在**新旧两套配置**下都满足（`qvAcksetPairs`），这是 ZAB 的成员变更安全机制。

**边界与代价**：ZAB 广播**没有「当前任期才能提交」的限制**，原因不在「旧提案被清掉」，而在 leader activation 已把旧 epoch 的**多数派已 ACK 提案**完整保留并随 NEW_LEADER 提交：新 leader 是 quorum 内 zxid 最大的节点，任何被多数派 ACK 的旧提案都必然在它日志中；只有**未被多数派 ACK 的少数派残留**才会被 TRUNC/SNAP 清除。因此进入广播阶段时，不存在「旧 epoch 条目已被多数派存储却仍可能被覆盖」的 Figure 8 窗口。这是 ZAB 与 Raft 提交语义的核心差异（§9.4）。该结论由 ZooKeeper Internals 的提交/选举规则推导，ZAB 论文未逐字给出。

### 9.4 ZAB vs Raft 对照表

| 维度 | Raft | ZAB |
| --- | --- | --- |
| 日志标识 | `(index, term)`：index 全局连续，term 标在每条条目 | `zxid = (epoch, counter)`：counter 每任期重置 |
| 任期递增 | 每次**选举尝试**都 term+1（失败选举也涨） | epoch 只在**新 leader 激活**时递增（选举轮次用 logicalclock） |
| 提交规则 | 只数**当前任期**条目的多数派，旧条目间接提交（Figure 8） | 多数派 ACK 即提交，**按 zxid 顺序**；无「当前任期」限制（leader activation 保留并提交多数派已 ACK 的旧提案，仅清除少数派残留） |
| 日志空洞 | **无空洞**，严格连续 | 同 epoch 内连续；跨 epoch 可有**未被多数派 ACK 的少数派残留**（恢复时 TRUNC/SNAP 清除） |
| 恢复机制 | 选举限制保证 leader 完整性 + 隐式日志追平 | 显式同步阶段（DIFF/TRUNC/SNAP）+ NEWLEADER 多数派确认 |
| 选举 | 随机化超时 + RequestVote（日志新旧比较） | FastLeaderElection：epoch → zxid → sid 全序比较，notification 收敛 |
| 线性一致读 | ReadIndex / lease read（§8.3） | **读本地，默认不线性一致**；sync+read 也不严格（ZOOKEEPER-1675） |
| 成员变更 | 单步 / Joint Consensus（§7） | 动态 reconfig（reconfig 提案 + 新旧 quorum verifier 双多数派） |
| 设计目标 | 通用 RSM，可理解性优先 | 协调服务（watch/临时节点/顺序节点），广播吞吐与恢复确定性优先 |

**追问：ZAB 为什么不需要 Figure 8 的规则？** Raft 的 leader 可以在「旧条目已多数派存储但未提交」时直接上任（选举限制只保证含已提交条目，不保证知道哪些已提交），所以要靠当前任期提交规则兜底。ZAB 在 leader activation 阶段用 NEW_LEADER + 显式同步**先把状态对齐**：新 leader 是 quorum 内 zxid 最大者，必然保留所有被多数派 ACK 的旧提案，并随 NEW_LEADER 一并提交；只有少数派残留被 TRUNC/SNAP 清除，进入广播时不存在「多数派已存储却未提交」的旧条目，自然不需要额外规则。**两者用不同手段达到同一安全性**。

### 9.5 ZooKeeper 为什么是 CP

**结论**：ZooKeeper 的**写是线性一致的**（多数派 ACK + 全序 COMMIT），**读默认不是**（本地直接返回，可能脏）；分区时少数派侧选不出 leader、无法写——**牺牲可用性保一致性**，所以是 CP。但「CP」主要指写/协调语义，读侧有显式取舍。

官方 Internals 文档（r3.9.2/r3.10.0）的精确表述：

> "Write operations in ZooKeeper are **linearizable**."
> "Read operations in ZooKeeper are **not linearizable** since they can return stale data. A read in ZooKeeper is not a quorum operation — a server will respond immediately to a client performing a read. **ZooKeeper prioritizes performance over consistency for reads.**"
> "A common workaround is to issue a `sync` before a `read`. This too does **not** strictly guarantee up-to-date data because sync is not currently a quorum operation (ZOOKEEPER-1675)."

**机制**：

- 写：走 ZAB 广播，多数派确认才返回 → 线性一致；
- 读：任意 server 本地返回 → 顺序一致（尊重单客户端操作顺序），但可能落后于最新写；
- `sync + read`：sync 让该 server 追平 leader，但 sync 本身非 quorum 操作，极端双 leader 场景仍可能脏（文档给了 TCP 超时 < syncLimit*tickTime 的反例）；
- **要真正线性一致读，读前做一次 quorum 操作（如写）**。

**边界与代价**：ZK 的读取舍是**刻意的性能选择**——协调场景（服务发现、配置）读极热，允许短暂陈旧换吞吐；需要强一致读的业务要自己加 sync 或写前置。这与 etcd 默认 ReadIndex 线性一致读形成对比（§12）。CAP 谱系与「CP 到底牺牲了什么」的完整讨论见 [CAP 与一致性模型](cap-and-consistency-models.md)。

**追问：ZooKeeper 和 etcd 都是 CP，区别在哪？** 写都线性一致；**读默认语义不同**：etcd 默认线性一致读（ReadIndex），ZK 默认本地读（可能脏）。watch 机制也不同：ZK 一次性触发、etcd 基于 MVCC revision 的持续流（§12）。Kafka 4.0 起用 KRaft（Raft）取代 ZK 管元数据，正是看中了 Raft 日志模型的可快照/增量传播与去外部依赖（见 [Kafka 总结 §2.4](../kafka/summary.md)、[KRaft 专题](../kafka/kraft-and-controller.md)）。

---

## 10. Gossip：弱一致的另一条路

### 10.1 反熵与谣言传播

**结论**：Gossip（流行病协议）不追求强一致，而是让信息像病毒一样**随机节点间互相传播，最终收敛到全集群**。两种模式：**反熵（anti-entropy）** 交换全量状态修复分歧，**谣言传播（rumor mongering）** 只传播新事件。它是成员管理、故障检测、最终一致复制的基础，**不做共识**。

| 模式 | 做什么 | 代价 | 典型用途 |
| --- | --- | --- | --- |
| 反熵 | 周期性交换**全量状态**（常配 Merkle 树定位差异） | 带宽大、收敛慢 | 副本修复（Cassandra repair、Dynamo） |
| 谣言传播 | 只把**新事件**随机转发给若干节点，收到者再转发 | 带宽小、可能漏 | 成员变更、故障通知、心跳 |

**机制**：每个节点周期性（如每秒）随机选一个 peer 交换状态；新信息被「感染」的节点继续传播。理论上**期望 O(log N) 轮**即可传遍 N 个节点（流行病传播的经典结论）。收敛性是**概率性最终一致**，不保证任意时刻全集群一致。

**边界与代价**：Gossip **没有全序、没有多数派、没有 leader**——它回答「大家最终都知道 X」，不回答「大家对 X 的顺序达成一致」。所以它适合**成员列表、存活状态、监控指标**这类「可容忍短暂分歧、最终一致即可」的信息，**不适合**需要强一致的元数据/锁/选主。把 gossip 当共识用是常见误区。

### 10.2 工业应用：Redis Cluster 与 Cassandra

**Redis Cluster**：节点间通过集群总线（服务端口 +10000）gossip 传播节点状态与槽位表，故障判定（PFAIL→FAIL）要多数主节点确认，故障转移选举要多数主节点授权。**gossip 负责传播，多数派负责裁决**——两者分工明确。机制细节见 [Redis 总结 §5.3](../redis/summary.md)，此处不复述。

**Cassandra**（官方 4.1 文档 Dynamo 页口径）：

- 每秒 gossip 一次：更新本地 heartbeat（version）、随机选一个 peer 交换状态、概率性尝试不可达节点、必要时 gossip seed 节点；
- 状态用 **(generation, version)** 向量时钟版本化：generation 是单调时间戳（节点重启递增），version 是逻辑时钟（约每秒递增），靠比较版本忽略旧状态；
- 故障检测用 **Phi Accrual Failure Detector**：每个节点独立根据心跳间隔历史计算「怀疑值 φ」，φ 超过 `phi_convict_threshold`（默认 8）才判 DOWN——**自适应网络抖动**，比固定超时更稳；
- **UP/DOWN 是本地判定，不随 gossip 传播**；gossip 只传播 heartbeat 状态，节点要真正能通信才标 UP。

**追问：Cassandra 为什么不用 Raft 管成员？** 因为 Cassandra 是 AP 倾向的最终一致存储（可调一致性），成员列表只需最终一致 + 自适应故障检测，gossip 的去中心化与扩展性更匹配；Raft 的强一致与 leader 单点反而是负担。**一致性需求决定协议选择**，不是越强的协议越好。

### 10.3 SWIM 一句话

**SWIM**（Das, Gupta, Motivala，DSN 2002）把**故障检测**与**成员传播**解耦：用 `ping` / `ping-req`（请第三方代 ping）做间接探测降低误判，再把「某节点疑似/确认故障」的信息**piggyback 在探测消息上**传播——比纯 gossip 收敛更快、误判更低。Consul、Serf、Uber Ringpop 的成员管理都基于 SWIM 变体。

---

## 11. 脑裂：成因与防线

### 11.1 成因：网络分区 + 旧 leader 不自知

**结论**：脑裂（split-brain）= **网络分区让集群分成两侧，旧 leader 在少数派侧仍自认 leader，多数派侧另选新 leader**，出现「两个 leader」的表象。根源是**旧 leader 无法即时感知自己被废黜**——它收不到新 leader 的消息，只能靠超时/term 通知推断。

```mermaid
flowchart TB
    subgraph P1["分区 1（少数派）"]
        L1["N1：旧 leader（term 5）<br/>仍接受写，但凑不齐多数派"]
        F1["N2"]
    end
    subgraph P2["分区 2（多数派）"]
        L2["N3：新 leader（term 6）"]
        F2["N4"]
        F3["N5"]
    end
    L1 -.->|心跳/复制被分区阻断| L2
    L1 -->|写入无法 commit，客户端超时| C1["客户端 A"]
    L2 -->|正常提交| C2["客户端 B"]
```

**机制**：5 节点 {N1..N5}，N1 是 term 5 leader；分区成 {N1,N2} 与 {N3,N4,N5}。多数派侧选举超时后 N3 以 term 6 当选；N1 侧只有 2 节点，凑不齐多数派（3），**N1 的写入永远无法 commit**。分区恢复后 N1 收到 term 6 消息，立即退位。

### 11.2 quorum 为什么能防双写

**结论**：脑裂**表象**是两个 leader，但**多数派机制保证不会有两个 leader 同时提交冲突日志**——这是安全性的核心。防线有三层：

| 防线 | 机制 | 效果 |
| --- | --- | --- |
| 每 term 至多一个 leader | 一节点一 term 一票 + 多数派相交 | 同 term 不可能双 leader |
| 提交需多数派 | 旧 leader 在少数派侧凑不齐多数派 | 旧 leader 的写**无法 commit**，客户端超时 |
| term/epoch fencing | 旧 leader 收到更高 term 立即退位；恢复后未提交日志被截断 | 旧 leader 的残留写入被清除 |

**机制**：旧 leader 在分区期间**仍可能接受提案并写本地日志**（它不知道自己被废黜），但这些条目**没有多数派确认、不算 committed**；分区恢复后，新 leader 的 AppendEntries 一致性检查会把旧 leader 的冲突未提交后缀截断（§4.1）。**客户端看到的是超时/失败，不是「写成功又丢失」**——只要客户端正确处理失败重试（幂等，见 [幂等与去重](idempotency-and-dedup.md)）。

**边界与代价**：quorum 防的是**已提交数据的双写**，不防「旧 leader 本地未提交残留」与「旧 leader 的脏读」（§11.4）。CheckQuorum（§8.2）让旧 leader 更快主动退位，缩小窗口；PreVote（§8.1）防止分区节点高 term 扰动。Redis 主从的 `min-replicas-to-write` 是同类思路（见 [Redis 总结 §5.2](../redis/summary.md)），但 Redis 复制异步，防丢能力弱于共识。

### 11.3 fencing token：下游拒绝旧 leader

**结论**：即使共识层保证了提交安全，**旧 leader 仍可能向下游存储/服务发出过期写**（它本地还没退位）。**fencing token**（单调递增令牌）让下游拒绝旧 token 的写，是脑裂的最后一道防线。

**机制**：每次 leader 更替/锁获取产生一个单调递增 token（Raft term、ZAB zxid、etcd revision、ZooKeeper 顺序节点序号都可充当）；客户端写下游时携带 token，**下游只接受 token 不小于已见最大值的写**。旧 leader 拿旧 token 来写，下游直接拒绝。

```text
新 leader（term 6）写存储：store(key, value, token=6)  → 接受，记录 maxToken=6
旧 leader（term 5）写存储：store(key, value, token=5)  → 拒绝（5 < 6）
```

**边界与代价**：fencing 要求**下游配合校验 token**——如果下游是无状态的第三方 API（如发短信），token 机制无处施展，只能靠业务幂等。Martin Kleppmann 对 Redlock 的批评核心正是「锁服务无法保证客户端持锁期间不 GC 停顿/不过期，必须 fencing」，完整讨论见 [分布式锁](distributed-locks.md) 与 [Redis 总结 §7.4](../redis/summary.md)。

**追问：term 能直接当 fencing token 吗？** 能用于「同一 Raft 组内的 leader 更替」 fencing（term 单调递增）。但跨系统、跨锁的 fencing 要用锁服务发放的单调序号（如 ZK 顺序节点、etcd lease + revision），因为 term 只在单个共识组内有意义。

### 11.4 旧 leader 的读为什么可能脏

**结论**：脑裂期间**旧 leader 的读可能返回脏数据**——它本地状态落后于新 leader 已提交的写，却仍自认 leader 并响应读。这是 lease read 的时钟边界，也是 ZK 本地读脏的根源。

**机制**：

- **lease read**：旧 leader 在「租约有效」内直接读本地（§8.3）。若它已被废黜但租约未过期（时钟漂移/GC 停顿让它误判租约仍有效），就会返回旧状态。lease read 的安全性**依赖时钟漂移有界**，这正是它把时钟用于安全性的代价。
- **ReadIndex**：旧 leader 发 ReadIndex 心跳，多数派已跟随新 leader、不会 ack 它 → ReadIndex 失败/超时 → **不会返回脏数据**。这是 ReadIndex 比 lease read 安全的根本原因。
- **ZooKeeper**：读本地直接返回，旧 leader（或落后 follower）的读天然可能脏；`sync+read` 也不严格（§9.5，ZOOKEEPER-1675）。

**边界与代价**：要绝对避免脏读，用 ReadIndex（etcd 默认）或读前 quorum 操作（ZK）；lease read 与 ZK 本地读都是「用一致性风险换性能」的显式取舍。时钟漂移与一致性的关系见 [时钟与顺序](clocks-and-ordering.md)。

**追问：客户端怎么知道自己读到了脏数据？** 通常不知道——这正是脏读的危险。工程上：强一致读走 ReadIndex/quorum；可容忍陈旧的读（服务发现、监控）用本地读 + 短 TTL；关键决策（扣库存、选主）读后加 fencing 或版本校验。

---

## 12. 选型与面试表达

### 12.1 ZooKeeper vs etcd vs 自研 Raft

| 维度 | ZooKeeper（3.8/3.9） | etcd（3.5/3.6） | 自研 Raft（基于成熟库） |
| --- | --- | --- | --- |
| 语言/生态 | Java，Hadoop/Kafka(旧)/Dubbo 生态 | Go，Kubernetes/云原生生态 | Go（etcd raft/hashicorp raft）、Java（SOFAJRaft）、Rust（raft-rs） |
| 共识协议 | ZAB | Raft | Raft（或 Multi-Paxos 变体） |
| 一致性读 | 默认本地读（可能脏），sync+read 不严格 | **默认 ReadIndex 线性一致**，Serializable 可降级 | 取决于实现（ReadIndex/lease） |
| watch/通知 | **一次性触发**，需重复注册；临时节点 + 顺序节点 | **基于 MVCC revision 的持续流**，lease TTL | 自己实现 |
| 数据模型 | 树形 znode（类文件系统） | 扁平 KV + MVCC 多版本 | 自定义状态机 |
| 典型用途 | 分布式锁/选主/配置/命名（老系统） | K8s 元数据、服务发现、分布式锁、配置 | 定制存储/数据库/消息系统内部复制 |
| 运维 | JVM 调优、ensemble 3/5、四字命令 | 单二进制、gRPC、snapshot/defrag、3/5 | 自己背正确性/测试/运维 |
| 成员变更 | 动态 reconfig（3.5+） | 单步 learner→voter / ConfChangeV2 | 取决于库 |

**选型结论**：

- **云原生/K8s 栈、要线性一致读与持续 watch** → etcd；
- **Java 老系统、已有 ZK 运维经验、用临时节点/顺序节点做锁与选主** → ZooKeeper；
- **做数据库/存储/消息系统，需要把共识嵌进自己的日志与存储** → 基于 etcd raft / SOFAJRaft 等成熟库自研，**不要从零写协议**。

### 12.2 什么时候不该自己实现共识

**结论**：共识是**正确性极其敏感的基础设施**，从零实现协议的成本远超想象——论文到生产之间有大片未规定的空白（恢复、快照、成员变更、读优化、流控），每一处都可能是隐蔽 bug。

不该自研的信号：

- 只是要「分布式锁/选主/配置中心」→ 直接用 etcd/ZK 的现成语义，别自己造；
- 团队没有共识协议的形式化验证/故障注入测试能力 → 用成熟库；
- 业务状态机非确定性（时间/随机/无序遍历）还没解决 → 先解决确定性，再谈共识；
- 数据量/吞吐单组 Raft 扛不住 → 先考虑 Multi-Raft 分片（§8.5）或换 ISR 模型（Kafka），而不是重写协议。

该自研（基于库）的场景：定制存储引擎的复制（TiKV/CockroachDB）、定制日志格式与快照策略、深度集成 Multi-Raft 调度。**自研的是「状态机 + 存储 + 调度」，共识核心交给库**。

**追问：etcd raft 库和 etcd 服务端什么关系？** etcd raft 是**纯算法库**（README："the library only implements the Raft algorithm; both network and disk IO are left to the user"），应用层负责网络、磁盘、状态机；etcd 服务端是它的一个用户（加了 MVCC、gRPC、lease、watch）。自研系统可以只用 raft 库，不必背 etcd 服务端的全部。

### 12.3 面试表达模板

问「你们怎么保证分布式系统的一致性」：

> **背景**：订单服务多实例部署，需要全局唯一的订单状态机与分布式锁，避免并发扣库存超卖。
> **方案**：用 etcd 做协调——库存扣减走 etcd 事务（CAS revision）+ 分布式锁（lease + fencing token）；服务发现用 etcd watch；关键读走默认线性一致（ReadIndex），监控类读用 Serializable 降级。
> **权衡**：etcd 写吞吐受单 Raft 组限制（万级 QPS），所以只把「协调元数据」放 etcd，业务数据仍在 MySQL；锁的强一致靠 fencing token 兜底下游，而不是只信锁服务。
> **结果**：超卖事故归零；踩过的坑是早期用 ZK 本地读做库存判断读到脏数据，后来改 etcd 线性一致读 + 版本校验。

问「Raft 为什么比 Paxos 易理解」：

> 不是性能更强，而是**分解 + 约束**：把共识拆成选举/复制/安全性三个独立子问题；用强 leader 简化日志流向（只 leader→follower）；用日志连续 + 选举限制免去 Multi-Paxos 的补洞逻辑；用当前任期提交规则保证安全。论文连成员变更、快照、读优化都规定死了，Paxos 论文只给骨架。**易理解 = 实现者要自己填的坑少**。

---

## 13. 高频追问集

**Q1：Raft 为什么比 Paxos 易理解？**
期望答案：分解（选举/复制/安全性独立）+ 强 leader（日志单向流动）+ 日志连续无空洞（选举限制保证 leader 完整性，免补洞）+ 当前任期提交规则 + 论文规定了成员变更/快照/读优化等全部子问题。Multi-Paxos 论文只给骨架，实现空白多。容错与性能量级等价，易理解是工程含义。

**Q2：日志出现空洞怎么办？**
期望答案：分协议。**Raft 日志严格连续无空洞**——选举限制保证新 leader 含所有已提交条目，follower 落后靠 AppendEntries 回退或 InstallSnapshot 追平。**Multi-Paxos 允许空洞**（实例独立决定），新 leader 要补齐未决实例。**Kafka compact 后 offset 有空洞**但语义不变（见 [Kafka 总结 §3.4](../kafka/summary.md)），那是日志清理不是共识空洞。面试要先分清「哪种日志」。

**Q3：为什么选举要比较日志新旧？**
期望答案：保证新 leader 含所有已提交条目（Leader Completeness）。已提交条目在多数派上，candidate 当选也要多数派选票，两多数派相交 → 至少一个投票者有该条目；选举限制（先比 lastLogTerm 再比 lastLogIndex）让 candidate 日志不旧于投票者 → 必含该条目。先比 term 是因为 term 新才是真新，长但旧的未提交日志不算新。

**Q4：ReadIndex 和 lease read 区别？**
期望答案：ReadIndex 读前发一轮多数派心跳确认自己仍是 leader，拿到 commitIndex 后等 apply 追上再读，**不依赖时钟、安全**，代价一轮 RTT；lease read 在租约有效内直接本地读，**无网络开销但依赖时钟漂移有界**，必须开 CheckQuorum，时钟跳变/GC 可能脏读。etcd 默认 ReadIndex；lease 是读极热 + 时钟可信时的优化。两者都要先解决「新 leader 不知道哪些已提交」（no-op/当前任期首条提交）。

**Q5：成员变更为什么危险？**
期望答案：直接切换 Cold→Cnew 可能出现两个不相交多数派（如 3→5，{S1,S2} 与 {S3,S4,S5}），各自选 leader 提交冲突日志。解法：Joint Consensus（Cold,new 双多数派）或单步变更（一次一个节点，新旧多数派必相交）。etcd 工程约束：一次一个未提交变更、apply 时生效、新节点先 learner 追平再升 voter。单步变更也曾有微妙 bug（raft-dev），能用库就别手写。

**Q6：Figure 8 为什么不能直接提交旧任期条目？**
期望答案：旧任期条目即使多数派存储，仍可能被未来 leader 覆盖——S1(term2) 复制 index2 到多数派后崩溃，S5(term3) 日志更新可当选并覆盖 index2。只有 S1 提交一条当前任期(term4)条目后，S5 才选不上，index2 才间接安全。所以 Raft 只数当前任期条目的副本，旧条目靠 Log Matching 间接提交。代码体现：`raftLog#maybeCommit` 的 `matchTerm(当前任期)`。

**Q7：PreVote 解决什么？CheckQuorum 呢？**
期望答案：PreVote 防分区节点恢复后高 term 传染集群、迫使健康 leader 退位——预投票获多数派才自增 term，分区期间 term 不涨。CheckQuorum 让 leader 每个选举超时检查多数派活跃，失去多数派主动退位，缩小脑裂窗口，也是 lease read 的前提。两者正交，生产都开；etcd 中 CheckQuorum 开启时租约内 follower 忽略更高 term 投票（inLease 守卫）。

**Q8：ZAB 和 Raft 提交语义区别？**
期望答案：Raft 只数当前任期条目多数派，旧条目间接提交（Figure 8）；ZAB 多数派 ACK 即提交、按 zxid 顺序，无当前任期限制——因为新 leader 是 quorum 内 zxid 最大者，leader activation 会保留所有被多数派 ACK 的旧提案并随 NEW_LEADER 一并提交，只清除少数派残留；进入广播时没有「多数派已存储但未提交」的旧条目窗口。Raft 用选举限制 + 提交规则隐式保证，ZAB 用显式恢复阶段保证，手段不同安全性等价。

**Q9：脑裂时旧 leader 的写会怎样？**
期望答案：旧 leader 在少数派侧仍可能接受提案写本地，但凑不齐多数派 → 无法 commit → 客户端超时/失败。分区恢复后旧 leader 收到更高 term 退位，未提交冲突后缀被新 leader 截断。已提交数据不会双写（多数派相交）。但旧 leader 的读可能脏（lease/本地读），下游写要 fencing token 拒绝旧 term/zxid。

**Q10：共识和分布式事务什么关系？**
期望答案：共识解决「一组节点对日志顺序一致」，是复制层；分布式事务（2PC/TCC/Saga）解决「跨资源/跨服务的原子提交」，是业务层。ZAB 广播类 2PC 但不是分布式事务（无回滚、无跨资源协调）。共识可以作事务的协调者（如 Spanner 用 Paxos 组做 2PC 参与者），但两者不互相替代。见 [分布式事务](distributed-transactions.md)。

**Q11：ZooKeeper 读可能脏，为什么还用？**
期望答案：协调场景（服务发现、配置、监控）读极热、可容忍短暂陈旧，本地读换吞吐是刻意取舍；写仍线性一致，锁/选主走写路径不受影响。需要强一致读就 sync+read（仍不严格）或读前 quorum 操作，或换 etcd 默认 ReadIndex。**按读的一致性需求选系统，不是越强越好**。

**Q12：5 节点挂 2 个还能写吗？挂 3 个呢？**
期望答案：挂 2 剩 3 = 多数派，能选主能写；挂 3 剩 2 < 多数派 3，选不出 leader、拒绝写（CP 牺牲可用性），读可能仍可用但脏。所以 5 节点容 2 故障，生产 3/5/7 奇数部署；偶数 4 节点也只容 1，不划算。

---

## 14. 参考资料

**论文与官方文档**

- Raft 论文（扩展版）：Ongaro & Ousterhout, *In Search of an Understandable Consensus Algorithm (Extended Version)*, USENIX ATC 2014（Best Paper）：<https://raft.github.io/raft.pdf>（本文核实：§5.2 随机化超时 150–300ms、§5.4.1 选举限制、§5.4.2 + Figure 8、§5.4.3 安全性证明、§6 Joint Consensus、§7 InstallSnapshot/Figure 13、§8 线性一致/no-op/客户端序列号与只读查询；lease read 的详细讨论见博士论文 §6.4.1）
- Ongaro 博士论文：*Consensus: Bridging Theory and Practice*, Stanford 2014：<https://github.com/ongardie/dissertation>（PDF：`online.pdf`；本文核实：§4.1 单步成员变更 Safety、§4.3 Joint Consensus、§6.4.1 lease read（用时钟减少读消息）、§9.6 PreVote、§10.1.1 leader 失去多数派退位、§10.2 批量/流水线；仓库 README 标注单步变更 bug 与 raft-dev 讨论 <https://groups.google.com/d/msg/raft-dev/t4xj6dJTP6E/d2D9LrWRza8J>）
- Paxos Made Simple：Lamport 2001：<https://lamport.azurewebsites.net/pubs/paxos-simple.pdf>
- ZooKeeper Internals（官方，r3.9.2 与 r3.10.0 内容一致）：<https://zookeeper.apache.org/doc/r3.9.2/zookeeperInternals.html>、<https://zookeeper.apache.org/doc/r3.10.0/miscellaneous/internals>（本文核实：Leader activation/Active messaging 两阶段、NEW_LEADER 规则、zxid epoch+counter、读不线性一致/sync 非 quorum（ZOOKEEPER-1675）、FLP 超时只用于活性）
- ZAB 论文：Junqueira, Reed, Serafini, *Zab: High-performance broadcast for primary-backup systems*, DSN 2011（本文 ZAB 机制以官方 Internals 文档与源码核实为准）
- etcd raft 库：<https://github.com/etcd-io/raft>（模块 `go.etcd.io/raft/v3`，文档 <https://pkg.go.dev/go.etcd.io/raft/v3>）；etcd 3.5 用 `go.etcd.io/etcd/raft/v3`（`release-3.5/go.mod` replace => ./raft），3.6 用 `go.etcd.io/raft/v3 v3.6.0`（`release-3.6/go.mod`）
- TiKV Multi-Raft deep-dive：<https://tikv.org/deep-dive/scalability/multi-raft/>（Region/分裂合并/事件循环批量/WriteBatch）
- Cassandra Dynamo（gossip/phi accrual）：<https://cassandra.apache.org/doc/4.1/cassandra/architecture/dynamo.html>
- SWIM：Das, Gupta, Motivala, *SWIM: Scalable Weakly-consistent Infection-style Process Group Membership Protocol*, DSN 2002：<https://www.cs.cornell.edu/projects/Quicksilver/public_pdfs/SWIM.pdf>
- FLP：Fischer, Lynch, Paterson, *Impossibility of Distributed Consensus with One Faulty Process*, JACM 1985
- CAP：Gilbert & Lynch, *Brewer's conjecture and the feasibility of consistent, available, partition-tolerant web services*, 2002
- Kleppmann, *How to do distributed locking*（fencing token）：<https://martin.kleppmann.com/2016/02/08/how-to-do-distributed-locking.html>

**源码锚点（本文核实）**

- etcd raft（`etcd-io/raft` main，`go.etcd.io/raft/v3`）：`raft#Step`/`stepLeader`/`stepFollower`/`stepCandidate`、`raft#campaign`（`campaignPreElection`/`campaignElection`/`campaignTransfer`）、`raft#handleAppendEntries`、`raft#maybeCommit`/`committedEntryInCurrentTerm`、`raft#tickElection`/`tickHeartbeat`/`resetRandomizedElectionTimeout`、`raft#sendAppend`/`maybeSendAppend`/`maybeSendSnapshot`/`handleSnapshot`/`restore`、`raft#appendEntry`/`bcastAppend`、`raft#applyConfChange`；`raftLog#maybeAppend`/`maybeCommit`/`isUpToDate`/`findConflictByTerm`/`commitTo`；`tracker.Progress#MaybeUpdate`/`MaybeDecrTo`/`IsPaused`（`StateProbe`/`StateReplicate`/`StateSnapshot`）；`readOnly#addRequest`/`recvAck`/`maybeAdvance`/`heartbeatCtx`（3.6+）与 `#advance`/`lastPendingRequestCtx`（3.5）；`confchange.Changer#EnterJoint`/`LeaveJoint`/`Simple`；`node#run`/`ReadIndex`/`Propose`（`Ready`/`AsyncStorageWrites`）
- etcd 服务端（`release-3.5` `server/etcdserver/v3_server.go`）：`EtcdServer#linearizableReadNotify`/`requestCurrentIndex`/`sendReadIndex`/`Range`（Serializable 分支）
- ZooKeeper（`apache/zookeeper` master，3.8/3.9 同名）：`FastLeaderElection#lookForLeader`/`totalOrderPredicate`/`checkLeader`、`Leader#lead`/`propose`/`processAck`/`tryToCommit`、`LearnerHandler#syncFollower`/`queueCommittedProposals`/`run`、`ZxidUtils#makeZxid`/`getEpochFromZxid`/`getCounterFromZxid`

**兄弟专题**

- [CAP 与一致性模型](cap-and-consistency-models.md)、[时钟与顺序](clocks-and-ordering.md)、[分布式锁](distributed-locks.md)、[分布式事务](distributed-transactions.md)、[幂等与去重](idempotency-and-dedup.md)、[一致性哈希与分片](consistent-hashing-and-sharding.md)、[分布式 ID 生成](distributed-id-generation.md)
- [Redis 总结](../redis/summary.md)（§5 哨兵/Cluster、§7 分布式锁/Redlock）、[Kafka 总结](../kafka/summary.md)（§2.4 KRaft、§4 ISR）、[KRaft 专题](../kafka/kraft-and-controller.md)

> 核验说明：本文源码锚点与论文段落均经 WebFetch 对照官方源码/文档核实；ZAB 论文（DSN 2011）未逐字核对原文，机制描述以 ZooKeeper 官方 Internals 文档与 apache/zookeeper 源码为准。etcd 服务端默认心跳/选举超时等运行参数未在本轮逐一核实，文中仅引用论文推荐区间与 raft 库公式。

---

## 附：一页速记

**模型层**
1. 共识 = 对日志全序达成不可反悔的一致；RSM = 相同日志 + 确定性状态机 → 相同状态。
2. 多数派 2f+1 容 f 崩溃，任意两多数派必相交；偶数节点不划算。CFT 防崩溃，BFT（3f+1）防撒谎，本篇只谈 CFT。
3. 共识是 CP：分区时少数派拒写保一致。FLP：异步 +1 崩溃无确定性终止；工程用超时/随机化绕，时钟只用于活性（lease read 例外）。

**Paxos 层**
4. Basic Paxos 两阶段：Prepare/Promise（抢占 + 发现已有决议）→ Accept/Accepted；Promise 带回已接受值，Proposer 必须选最大编号的值。
5. 两 Proposer 交替 Prepare 会活锁 → Multi-Paxos 选主跳过 Prepare（1 轮），代价是日志空洞与复杂恢复。

**Raft 层**
6. 三角色 Follower/Candidate/Leader；term 单调递增，每 term 至多一个 leader（一票 + 多数派相交）。
7. 随机化选举超时 [T,2T) 避免瓜分选票；选举限制先比 lastLogTerm 再比 lastLogIndex，保证新 leader 含所有已提交条目。
8. AppendEntries 一致性检查（prevLogIndex/prevLogTerm）→ Log Matching；冲突后缀必未提交，截断安全。
9. 提交 = 当前任期条目多数派匹配（`maybeCommit` 的 matchTerm），旧条目间接提交；新 leader 靠 no-op/首条推进 commitIndex。
10. Figure 8：旧任期条目多数派存储仍可被覆盖 → 不能数副本直接提交。Leader 完整性证明靠交集投票者 + 日志新旧矛盾。
11. nextIndex 乐观发送 / matchIndex 保守事实；Probe/Replicate/Snapshot 三态流控，RejectHint 按 term 跳跃回退。
12. 快照压缩已提交前缀，InstallSnapshot 追平落后节点；快照含 ConfState。
13. 成员变更：直接切换可能双多数派 → Joint Consensus（双多数派）或单步（一次一个，必相交）；etcd 一次一个未提交变更、apply 生效、learner 先追平。

**工程层**
14. PreVote：预投票获多数派才涨 term，防分区恢复扰动；CheckQuorum：失去多数派主动退位，lease read 前提。
15. ReadIndex：多数派心跳确认 + 等 apply 追上，安全不依赖时钟；lease read：租约内本地读，依赖时钟漂移有界。etcd 默认 ReadIndex，Serializable 降级。
16. 流水线 + Inflights 流控 + 消息/条目批量 + leader 并行落盘；3.6 AsyncStorageWrites 异步存储。
17. Multi-Raft：Region 为单位多 Raft 组，leader 分散，批量驱动；TiKV/CockroachDB。

**ZAB 层**
18. zxid = epoch(高32) + counter(低32)，新 leader 用 (e+1,0)；counter 溢出强制重选。
19. 崩溃恢复 = FastLeaderElection（epoch→zxid→sid）+ 同步（DIFF/TRUNC/SNAP）+ NEWLEADER 多数派确认；TRUNC 不跨 epoch。
20. 广播类 2PC：PROPOSAL→ACK→多数派→COMMIT，按 zxid 顺序提交；无当前任期限制（多数派已 ACK 的旧提案随 NEW_LEADER 提交，仅清少数派残留）。
21. ZK 写线性一致、读本地可能脏（sync 非 quorum，ZOOKEEPER-1675）；CP 主要指写/协调。

**Gossip 与脑裂**
22. Gossip 反熵（全量修复）/谣言（新事件），期望 O(log N) 收敛，最终一致不做共识；Redis Cluster/Cassandra 成员与故障检测；SWIM 解耦探测与传播。
23. 脑裂 = 分区 + 旧 leader 不自知；quorum 防双写（旧 leader 无法 commit），term/epoch fencing + 下游 fencing token 拒旧写；旧 leader 读可能脏（lease/本地读），ReadIndex 不会。

**选型层**
24. 云原生/线性一致读/持续 watch → etcd；Java 老系统/临时节点锁 → ZooKeeper；定制存储 → 基于成熟 raft 库自研，别从零写协议。
25. 共识是复制层，分布式事务是业务层，不互相替代；业务状态机必须确定性；exactly-once apply 靠客户端序列号 + 业务幂等。

**一句话**
> 共识的所有面试题，最终都指向同一个判断：**你知不知道自己正在用「多数派 + 任期 + 强 leader」换取不可反悔的一致，并且清楚这个交换在可用性、读新鲜度、成员变更与时钟假设上的代价，以及脑裂时由谁来兜底。**

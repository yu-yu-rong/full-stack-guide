# CAP、BASE 与一致性模型：分布式系统的理论地基

> 一句话概括：CAP 告诉你「分区发生时，一致性与可用性不可兼得」，PACELC 补上「没有分区时，一致性与延迟也在互相交换」，一致性模型谱系则告诉你「你到底买到了多强的一致性」——
> 这三件事合起来，就是分布式系统选型与面试表达的理论地基；本文讲清每个结论的精确定义、证明直觉、边界与工程翻译。

预计阅读时间：大约 75 分钟

所属主题：[分布式系统常见面试题总结](summary.md)

本篇为理论主题：以 CAP 定理 Gilbert & Lynch 2002 证明、PACELC（Abadi 2012）、Dynamo 论文（SOSP 2007）、Raft/etcd 3.5+ 与 ZooKeeper 3.8+ 的公开行为为基线。理论锚点用论文/官方文档（章节号或页面名标注），代码锚点仅在可核实时使用；系统归类区分「官方自述」与「社区/论文归类」，未验证项在文中明确说明。

---

## 0. 阅读路线

| 读者 | 建议阅读 | 关注点 |
| --- | --- | --- |
| 初级（1 年内） | 1、2.1、2.4、3.1~3.2、5.5、10 | CAP/BASE 说的是什么、CP/AP 系统长什么样、最终一致是什么意思 |
| 中级（1~3 年） | 全部，重点 2.2~2.3、4、5.1~5.6、7.1~7.4 | 证明直觉、PACELC 四象限、一致性模型的可区分示例、NWR 推导 |
| 高级（3 年+） | 2.3、5.2~5.4、6、7.2、7.5、8 | 部分同步模型、历史反例、FLP 与 Raft 的关系、NWR 的失效边界、复制一致性 |
| 选型/架构 | 2.4~2.5、4.2~4.3、8.1、9 | 系统归类的口径、按操作可调的一致性、业务分级声明、答题框架 |

目录：

1. 分布式系统为什么难
2. CAP 定理：精确定义与证明
3. BASE：放弃强一致的工程翻译
4. PACELC：CAP 没说的另一半权衡
5. 一致性模型谱系：从线性一致到最终一致
6. FLP 不可能性：共识的活性天花板
7. Quorum NWR：「读到最新写」的机制与边界
8. 复制与读写分离的一致性
9. 工程选型与面试表达
10. 高频追问集
11. 参考资料

---

## 1. 分布式系统为什么难

**结论**：分布式系统的难，不是「机器多」，而是四个单机程序里不存在的事实——**部分失败、网络不确定性、无全局时钟、并发与顺序**。后面所有定理（CAP、FLP）都是对这四个事实的形式化，所有一致性模型都是对「什么算正确」的契约。

### 1.1 部分失败：系统的一半坏了，另一半还活着

单机程序的失败模型很简单：要么整个进程活着，要么整个进程死了。分布式系统里，**失败是局部的、且对你不可见**：

| 场景 | 你观察到的 | 实际可能的状态 |
| --- | --- | --- |
| 调用下游超时 | 没收到响应 | ① 对方没收到请求；② 对方执行了但响应丢了；③ 对方还在执行 |
| 节点心跳丢失 | ping 不通 | ① 节点宕机；② 网络分区；③ 节点长 GC 停顿 |
| 写入返回成功 | 收到 ack | ① 只有主节点落盘；② 多数派落盘；③ 全部副本落盘——取决于复制协议 |

**思想实验**：你调用支付服务扣款，超时了。重试可能重复扣款，不重试可能漏扣——**仅凭本地信息无法区分「执行了」和「没执行」**。这不是代码 bug，是分布式系统的固有属性。工程答案只有三件套：幂等（重试无害）、确认（查询/对账）、补偿（冲正），见 [幂等与去重](idempotency-and-dedup.md) 与 [分布式事务](distributed-transactions.md)。

### 1.2 网络不确定性：延迟、丢包、分区

网络不是函数调用，而是「尽力而为」的消息传递：

- **延迟无上界**：消息可能 1ms 到，也可能 10s 到，还可能永远不到；
- **丢包**：任何一条消息都可能丢失；
- **分区（partition）**：节点集合被切成若干互不通信的组。Gilbert & Lynch 论文对分区的形式化是：**一个组件发往另一个组件的所有消息都丢失**；并且任何丢包模式都可以建模为「消息丢失瞬间把通信双方隔开的临时分区」（§2.3）。

一个重要的工程视角（Brewer 2012 回顾文章的原话）：**「分区本质上是通信的时间上界」**（"essentially, a partition is a time bound on communication"）。你的 RPC 超时设 3s，那么「3s 内没回音」在你的系统里就等价于分区——哪怕网线根本没断。这解释了为什么超时、熔断（见 [限流与熔断](rate-limiting-and-circuit-breaking.md)）不是可选优化，而是分布式系统的生存必需品。

### 1.3 无全局时钟

每台机器有自己的时钟，晶振漂移、NTP 校时跳变让它们**永远无法精确对齐**。后果：

- 不能用「时间戳大小」严格判定跨节点事件的先后（LWW 冲突解决因此有丢更新风险）；
- 「同时」这个词在分布式里没有定义，只有「并发」（时间区间重叠）；
- 需要逻辑时钟（Lamport clock、向量时钟）或带误差界的物理时钟（Spanner TrueTime）来重建顺序。

展开见 [时钟与顺序](clocks-and-ordering.md)，本文只在因果一致性（5.4）与 LWW 边界（7.5）处引用其结论。

### 1.4 并发与顺序：一致性模型是「合法历史的集合」

多个客户端同时读写同一个 key，消息乱序到达不同副本——系统应该表现出什么行为？Jepsen 给一致性模型下了一个精确的定义：

> "A consistency model is a safety property which declares what a system can do. Formally, a consistency model defines a set of *histories* that a system can legally execute."
> （一致性模型是一种安全性质的声明：它定义了一个系统可以合法执行的历史（history）集合。）

**历史**就是一组带调用/返回时间的操作记录。模型越强，合法历史集合越小，系统要做的协调越多，延迟与可用性代价越大。第 5 章的谱系就是按「集合包含关系」排出来的。

---

## 2. CAP 定理：精确定义与证明

### 2.1 三个字母的精确定义

**结论**：CAP 的三个字母在论文里有严格定义，和日常口语里的「一致性」「可用性」差别很大。面试里能把定义说准，就已经超过大多数候选人。

| 字母 | 论文定义（Gilbert & Lynch 2002，§2） | 关键细节 |
| --- | --- | --- |
| C（Consistency） | **原子一致性 / 线性一致性**（atomic / linearizable）：所有操作存在一个全序，每个操作看起来像在某一瞬间完成；等价于「所有请求像在单节点上逐个执行」（§2.1） | 是线性一致性，**不是** ACID 的 C（见 2.5） |
| A（Availability） | **每个被非失败节点收到的请求都必须最终产生响应**（"every request received by a non-failing node in the system must result in a response"，§2.2） | 没有响应时间上界；但要求 100% 响应，比「99.9% 可用」强得多 |
| P（Partition tolerance） | 网络允许丢失任意多的节点间消息；分区时，跨组件的所有消息丢失（§2.3） | P 描述的是**网络环境**，不是系统功能 |

两个容易忽略的细节：

1. **A 的定义不含延迟**：一个永远在 10s 后才响应的系统在 CAP 意义下仍然「可用」。所以 CAP 的 A 和工程上的「低延迟高可用」不是一回事——延迟的权衡由 PACELC 的 ELC 接管（第 4 章）。
2. **P 不是「容忍分区后还正确」**：论文的表述是，原子性要求即使在任意消息丢失时每个响应仍是原子的，可用性要求即使任意消息丢失每个请求仍要响应——两者叠加才是「分区容忍」的完整含义。

### 2.2 证明直觉：一个能在面试里讲完的思想实验

**定理 1**（异步网络模型）：不可能实现一个读写数据对象，在**所有公平执行（包括丢消息的执行）**中同时保证可用性与原子一致性。

证明用反证法，构造一个「分区两侧无法同时满足 C 与 A」的执行。设两个节点 N1、N2 各持有一份数据 x，初值 v0，N1 与 N2 之间所有消息丢失：

```mermaid
sequenceDiagram
    participant CA as 客户端 A
    participant N1 as N1（分区侧 G1）
    participant N2 as N2（分区侧 G2）
    participant CB as 客户端 B
    Note over N1,N2: 网络分区：G1 ⇄ G2 的所有消息丢失
    CA->>N1: write(x, v1)
    N1-->>CA: OK（可用性 A 要求必须响应）
    Note over N1: x = v1，但 v1 传不到 G2
    CB->>N2: read(x)（在 write 完成之后才发起）
    N2-->>CB: 返回 v0（G2 对 v1 一无所知）
    Note over N2: 违反线性一致性 C：<br/>写已完成，之后的读必须返回 v1
```

逐步拆解（对应论文 §3.1 的 α1 / α2 构造）：

1. **α1**：只有 G1 侧发生一次写 v1，由可用性，写必须完成并返回；
2. **α2**：只有 G2 侧发生一次读，由可用性，读必须返回；G2 从未见过任何写，只能返回 v0；
3. **α = α1 + α2**：先写后读。对 G2 的节点来说，**α 与 α2 不可区分**（indistinguishable）——两个执行里 G2 收到的消息完全一样（都是零），所以读仍然返回 v0；
4. 但读发生在写**完成之后**，线性一致性要求它返回 v1。矛盾。∎

**推论 1.1**（更狠的一刀）：**即使要求「所有公平执行都可用」、且只要求「在不丢消息的执行中保证原子一致性」，在异步模型里也做不到**——因为节点**无法区分「消息丢了」和「消息被无限延迟」**：为了在可疑时仍能响应（保可用），它只能返回手里的旧值，而这个旧值在不丢消息的执行里同样会违反原子性（那个「被无限延迟」的消息其实只是慢了）。你以为「平时强一致、分区时降级」很合理？在纯异步模型里，你连「现在是不是分区」都判断不了。

### 2.3 为什么 P 是必选项，「三选二」为什么是误导

**结论**：CAP 的正确读法是条件句——**「当分区发生时，C 与 A 二选一」**，而不是「设计时从三个里挑两个」。

三个论据：

1. **P 是环境属性，不是设计选项**。分区会自己发生：交换机故障、光纤被挖断、BGP 误配置、甚至一次长 GC 让节点「看起来死了」。你无法选择「不要 P」，正如无法选择不要重力。放弃 P 的系统不是「CA 系统」，而是「假设网络永远可靠的系统」——这个假设在分布式环境里不成立。
2. **「CA」只在无分区假设下存在**。论文 §3.2 明确说：无分区时，原子 + 可用完全可以做到（一个中心化单节点算法就行）。单机 MySQL、理想化 LAN 属于这一类——但它们要么不是分布式系统，要么把分区风险转嫁给了网络假设。
3. **加时钟也救不了**。论文的**定理 2**：即使在**部分同步模型**（每个节点有时钟、消息要么在已知上界 t_msg 内送达要么丢失）里，「所有执行中同时保证 A 与原子 C」仍然不可能——证明构造同定理 1，只是用一段足够长的空闲期保证读写在真实时间上分离。**不可能性的根源是分区本身，不是没有时钟。**

但部分同步模型给了工程一条活路（论文 §4.3~4.4）：

- 节点可以用**超时**判断「消息大概丢了」，无分区时返回原子数据，分区时返回**陈旧但可用**的数据；
- 论文进一步定义了 **t-Connected 一致性**（Definition 3）：无丢消息时是原子的；丢消息时允许陈旧，但只要存在一段长度超过 t 的「消息全通」窗口，窗口前完成的操作与窗口后开始的操作就必须恢复正确顺序。**定理 4** 给出了满足它的算法（带超时与周期重传的中心化协议）。

这正是工程上「**平时强一致 / 分区时降级 / 恢复后对账收敛**」的理论原型。Brewer 在 2012 年的回顾文章里也明确修正了口径：无分区时系统可以同时拥有强一致与高可用。

**面试表达**：「CAP 不是说三选二，而是说分区期间 C 和 A 互斥。P 是必须面对的现实，所以真正的选型是：分区时保 C（拒绝服务）还是保 A（返回可能陈旧的数据）。」

### 2.4 CP 系统与 AP 系统实例对照

**结论**：CP/AP 是对系统**默认行为**的归类，描述的是「分区发生时站哪边」，不是「每时每刻的一致性强度」。

| 系统 | 归类 | 机制 | 分区时的行为 | 依据 |
| --- | --- | --- | --- | --- |
| ZooKeeper | CP | 写走 ZAB 多数派提交；读由所连服务器本地服务 | 少数派侧不可写；多数派侧继续服务 | 官方 Programmer's Guide（3.8）+ 社区归类 |
| etcd | CP | Raft 多数派提交；读默认线性一致（走共识） | 少数派侧拒绝读写（线性一致读） | 官方 v3.5 API guarantees + 社区归类 |
| HBase | CP（PC/EC） | 每行单 RegionServer 负责，元数据经 ZooKeeper | 负责节点不可达时该行不可用 | Abadi 2012 论文明确归类 |
| Eureka | AP | 客户端本地缓存注册表 + peer 间异步复制 + 自我保护模式 | 客户端靠缓存继续工作，接受陈旧/已失效实例 | 官方 wiki 描述行为；**AP 为社区归类，官方未自贴 CAP 标签** |
| Cassandra | 默认 PA/EL，**按操作可调** | Dynamo 式去中心化复制 + 一致性级别（ONE/QUORUM/ALL…） | 低级别照常读写；QUORUM 在少数派侧失败 | Abadi 2012（默认配置）+ 官方 architecture/dynamo 文档 |
| Dynamo（2007 内部系统） | PA/EL | sloppy quorum + hinted handoff + 向量时钟读时合并 | 「always writeable」：只要有一个节点活着就接受写（W=1 时） | Dynamo 论文 §2.3、§4.6 |

三个必须主动说清的边界：

1. **CP ≠ 完全不可用**：ZooKeeper/etcd 分区时只是**少数派侧**不可用，多数派侧照常服务；无分区时完全可用。
2. **AP ≠ 完全不一致**：Eureka 接受注册表短暂陈旧，但客户端缓存 + 心跳 + 重试让服务发现「大部分时候是对的」；Cassandra 用 QUORUM+QUORUM 可以在无分区时拿到很强的一致性（但仍非线性一致，见 7.2）。
3. **归类是默认快照**：Cassandra 的 consistency level 是**每操作**参数，etcd 可以显式要 serializable 读，MongoDB 的 writeConcern/readConcern 同理。说「Cassandra 是 AP」必须补一句「默认配置下」。

**追问：ZooKeeper 是 CP，为什么读还可能读到旧值？**
官方文档明确：ZooKeeper 的读由客户端所连的服务器本地服务，**不保证跨客户端同时一致视图**（"Simultaneously Consistent Cross-Client Views" 是它明确不做的保证）；客户端 A 把 /a 从 0 改成 1 后通知客户端 B 去读，B 可能读到 0，取决于它连的是哪台服务器。需要读到最新值时，B 要先调 `sync()` 再读。这说明「CP」描述的是**写路径的多数派约束与分区时的取舍**，不等于每个读都线性一致。etcd 则相反：KV 读默认线性一致（要走 Raft），显式 `serializable` 才允许陈旧。

### 2.5 CAP 的 C 与 ACID 的 C 不是一回事

**结论**：这是面试高频陷阱。CAP 的 C 是**线性一致性**（单操作的实时顺序），ACID 的 C 是**事务不破坏完整性约束**（应用层不变量）。

| 维度 | CAP 的 C | ACID 的 C | ACID 的 A |
| --- | --- | --- | --- |
| 含义 | 所有操作像一个单节点顺序执行，读必须反映已完成的写 | 事务前后数据库满足完整性约束（如转账总额不变） | 事务全做或全不做 |
| 作用对象 | 单个读写操作的历史 | 一个事务 | 一个事务 |
| 谁来保证 | 分布式协议（复制、共识、quorum） | 约束定义 + 事务机制 + **应用正确性** | 事务机制（undo/redo） |
| 例子 | 写完成后的读必须返回新值 | 「A+B 总额恒为 100」不被任何事务破坏 | 扣款与入账要么都成功要么都失败 |

Gilbert & Lynch 论文脚注 3 专门澄清：原子一致性讨论的是**单个请求/响应序列**的性质，与数据库事务的一致性不同，且它实际上涵盖了 ACID 中 A 与 C 的数据库含义。一个系统可以完全满足 ACID（单机事务），却在分布式读路径上违反 CAP 的 C（读写分离读到旧值）——两者正交。

---

## 3. BASE：放弃强一致的工程翻译

### 3.1 三个词各说什么

**结论**：BASE 是 ACID 的工程对立面，由 Eric Brewer 提出（2008 年前后），eBay 架构师 Dan Pritchett 在《BASE: An Acid Alternative》（ACM Queue, 2008）中给出了经典工程阐述。它不是定理，是一种**设计立场**。

| 词 | 含义 | 工程表现 |
| --- | --- | --- |
| Basically Available（基本可用） | 允许损失部分可用性，但核心可用 | 分区时降级而非整体拒绝：返回旧值、关闭非核心功能、限流排队；响应时间从 10ms 放宽到 1s 也算「基本可用」 |
| Soft state（软状态） | 允许状态存在中间态，且中间态不影响整体可用 | 副本间数据可以暂时不一致；「同步中」「待对账」是合法状态 |
| Eventually consistent（最终一致） | 停止写入后，所有副本最终收敛到同一值 | 不承诺任意时刻读到最新写；靠复制传播 + read repair + anti-entropy + 对账收敛 |

### 3.2 ACID vs BASE 对照

| 维度 | ACID | BASE |
| --- | --- | --- |
| 一致性目标 | 事务级强一致 + 约束不变量 | 最终一致，接受不一致窗口 |
| 可用性取向 | 冲突时宁可拒绝/回滚 | 冲突时宁可先接受、后合并 |
| 状态观 | 硬状态：任意时刻数据正确 | 软状态：中间态合法 |
| 冲突处理 | 写时解决（锁、串行化），读简单 | 写永远接受，**读时/后台解决**（Dynamo 的核心取舍） |
| 扩展性 | 受协调成本约束 | 去中心化、水平扩展友好 |
| 典型系统 | 单机 RDBMS、Spanner、VoltDB | Dynamo、Cassandra（默认）、Eureka、DNS |
| 代价由谁承担 | 系统承担（锁、等待、拒绝） | **应用承担**（合并冲突、幂等、对账、补偿） |

### 3.3 工程含义与代价

**结论**：BASE 的本质交换是——**把「系统保证正确」换成「系统保证收敛 + 应用保证业务不变量」**。可用性提升不是免费的，复杂度转移到了业务代码里。

落地必须配套四件事：

1. **收敛机制**：最终一致不会自己发生。要有复制传播、read repair、anti-entropy（7.4）、定时对账，并**监控收敛延迟**——「最终」在定义上没有时间上界（5.5），SLA 要自己定。
2. **冲突解决策略**：并发写产生分叉版本时怎么办——LWW（最后写入胜，依赖时钟，有丢更新风险，见 [时钟与顺序](clocks-and-ordering.md)）、向量时钟 + 应用合并（Dynamo 购物车：合并分叉版本，代价是**已删除的商品可能复活**，论文 §4.4 明确承认）、CRDT（可交换合并）。
3. **业务不变量自保**：「不超卖」「不重复扣款」这类约束，BASE 存储不会替你守。靠幂等键（[幂等与去重](idempotency-and-dedup.md)）、状态机校验、补偿事务（[分布式事务](distributed-transactions.md)）。
4. **降级预案**：基本可用的「基本」要事先定义——哪些功能可关、哪些数据可旧、旧到什么程度。

**边界/代价**：BASE 不适合「错误答案比没有答案更糟」的场景——资金余额、库存扣减、分布式锁。这类场景要么用强一致存储，要么把不变量下沉到单个事务边界内（9.1 的分级表）。

**追问：BASE 是不是「不要一致性」？**
不是。是**把一致性的兑现时间推迟**，并明确推迟期间的行为契约（能读旧值、能写分叉、最终收敛）。没有收敛机制和冲突策略的「最终一致」只是「不一致」。

---

## 4. PACELC：CAP 没说的另一半权衡

### 4.1 CAP 的盲区：无分区时也在权衡

**结论**：CAP 只约束**分区发生时**的行为；而系统 99.9% 的时间没有分区，这段时间里真正支配设计的是**一致性与延迟的权衡**。Abadi 2012 论文的核心论点：

> "It is wrong to assume that DDBSs that reduce consistency in the absence of any partitions are doing so due to CAP-based decision-making."
> （认为「无分区时降低一致性也是 CAP 导致的」是错误的。）

机制推导（论文 §Consistency/Latency Tradeoff）：

1. 高可用要求数据必须**复制**——否则任何组件故障都会让数据不可用；
2. 注意区别：**CAP 的权衡由「故障的发生」触发，复制的权衡由「故障的可能性」触发**——只要系统要跑足够久，故障可能性就永远存在，所以复制是常态；
3. 一旦复制，每次写都面临选择：**等副本确认再返回**（一致，但延迟 = 最慢副本的往返），还是**本地落盘就返回、后台传播**（快，但副本暂时不一致）；
4. 这个选择**每次写都要做**，与有没有分区无关。跨洲复制时，强一致写的代价是 100ms+ 的洲际 RTT——这不是分区场景，是日常。

### 4.2 四象限与系统归类

PACELC 的原文表述（Abadi 2012，p.41）：

> "if there is a partition (P), how does the system trade off availability and consistency (A and C); else (E), when the system is running normally in the absence of partitions, how does the system trade off latency (L) and consistency (C)?"

即：**有分区（P）→ 在 A 与 C 之间选；否则（E）→ 在 L 与 C 之间选**。前半就是 CAP，后半是新增的 ELC。

| 系统 | PACELC | 分区时（PAC） | 平时（ELC） | 归类依据 |
| --- | --- | --- | --- | --- |
| Dynamo / Cassandra / Riak（默认） | **PA/EL** | 保可用，接受分叉，事后合并 | 保延迟，R+W 常 ≤ N，接受陈旧读 | Abadi 2012 原文明确归类 |
| VoltDB / H-Store、Megastore | **PC/EC** | 拒绝服务保一致 | 付协调延迟保一致（完全 ACID） | Abadi 2012 原文明确归类 |
| BigTable / HBase | **PC/EC** | 单负责节点不可达即不可用 | 写路径同步，读单点 | Abadi 2012 原文明确归类 |
| Spanner | **PC/EC** | Paxos 多数派，少数派侧不可写 | 每次写付 commit-wait（TrueTime 误差界）换外部一致性 | Spanner 论文（OSDI 2012）行为；**PC/EC 为社区通行归类，不在 Abadi 2012 原表中** |
| MongoDB（2012 原始设计） | **PA/EC** | 旧主未复制的写进 rollback 目录，新主继续服务（一致性受损大于可用性受损） | 读写走主，基线一致 | Abadi 2012 原文归类；**现代版本默认 w:majority，行为已演进，引用需注明年代** |
| PNUTS（Yahoo） | **PC/EL** | 主节点在少数派侧时拒绝更新 | 异步跨洲复制 + 任意副本可读，接受陈旧 | Abadi 2012 原文归类 |
| etcd / ZooKeeper | **PC/EC**（通行归类） | 少数派侧拒绝写 | 写走多数派共识，付一轮 RTT | 官方文档行为推导 |

两个解读要点（都来自 Abadi 原文）：

1. **PC ≠ 完全一致**：PC 只表示「分区时不把一致性降到基线以下」，而是降可用性。PNUTS 平时就是弱一致的，分区时反而「显得更一致」——Abadi 专门解释了这个看似矛盾的现象。
2. **PA/EL 的设计自洽性**：一旦系统为分区写了冲突合并代码，顺手在平时也复用这份灵活性换延迟，是自然的工程选择——「两个 C 都放弃让设计更简单」。

### 4.3 怎么用 PACELC

**实践**：

- **选型表达升级**：「它是 AP 系统」只说了紧急时刻的行为；「它是 PA/EL」还说了它**每天**如何对待你的 p99。面试与架构评审里用双标签。
- **按操作移动象限**：Cassandra 的 consistency level、etcd 的 serializable/linearizable、MongoDB 的 readConcern/writeConcern，都是把 PACELC 选择暴露成**每请求参数**。同一集群可以同时服务「PA/EL 的展示读」和「接近 PC/EC 的关键写」。
- **ELC 的账要算进容量规划**：跨 AZ quorum 写约 1~2ms RTT，跨洲约 100ms+。强一致不是开关，是**每次写都付的延迟税**。

**边界**：归类是「默认配置 + 特定年代」的快照。MongoDB 从 PA/EC 演进到默认多数派写就是例子——引用任何系统的 CAP/PACELC 标签时，先问「哪个版本、什么配置」。

---

## 5. 一致性模型谱系：从线性一致到最终一致

### 5.1 先学会读「历史」

**结论**：区分一致性模型的唯一严格方法是构造**可区分的历史**（distinguishing history）——一段操作时间线，它被模型 X 允许、被模型 Y 禁止。

记号约定：

- 每个操作有**调用时刻**（invocation）与**返回时刻**（response）；
- 两个操作**并发** = 时间区间有重叠；
- **实时顺序**（real-time order）：A 的返回早于 B 的调用 ⇒ A 必须排在 B 前；
- **进程顺序**（process order）：同一进程内先发起的操作排在前。

模型强弱 = 合法历史集合的包含关系（Jepsen："A implies B if A is a subset of B"）。下面每节给定义 + 一个可区分示例。

### 5.2 线性一致性（Linearizability）

**定义**（Herlihy & Wing 1990；Jepsen 表述）：

> "every operation appears to take place atomically, in some order, consistent with the real-time ordering of those operations: e.g., if operation A completes before operation B begins, then B should logically take effect after A."

即：存在一个全序，每个操作像在调用与返回之间的某一瞬间原子完成，且**全序尊重实时顺序**。它是**单对象**模型（一个 key、一个寄存器；多对象事务的对应物是 strict serializability）。

**示例（合法）**：客户端 A 在 t1 完成 write(x, v1)；客户端 B 在 t2 > t1 发起 read(x)——无论 B 连哪个副本，必须返回 v1 或更新的值。etcd 官方文档用的正是这个例子。

**反例（违反）**：上述读返回了 v0。即使系统辩称「副本还没同步到」，也违反线性一致——实时顺序不允许。

**机制与代价**：实现需要协调——共识（Raft/Paxos）、quorum 读写 + 版本、或单点串行化。Jepsen 的可用性结论：**线性一致无法 totally available**，分区时部分或全部节点必须停止进展。这就是 CAP 的 C 在谱系里的位置。

**实践**：etcd KV 默认线性一致；ZooKeeper 需要 `sync()` + 读；Spanner 论文的表述是 "external consistency (or equivalently, linearizability)"——在**跨对象事务**语境下，它对应**严格可串行化**（可串行化 + 实时顺序），比单对象线性一致多了跨对象的实时约束（机制见 [时钟与顺序](clocks-and-ordering.md) §5.3）。

### 5.3 顺序一致性（Sequential Consistency）

**定义**（Lamport 1979）：

> "the result of any execution is the same as if the operations of all the processors were executed in some sequential order, and the operations of each individual processor appear in this sequence in the order specified by its program."

即：存在一个全序，尊重**每个进程自己的操作顺序**，但**不要求尊重跨进程的实时顺序**。

**与线性一致的区别**：线性一致 = 顺序一致 + 实时约束。去掉实时约束后，系统可以「整体慢半拍」——只要所有进程看到同一个全序。

**可区分历史**（顺序一致合法、线性一致非法）：

```text
真实时间 ────────────────────────────────────────────────▶
P1:   |── write(x,1) ──|                      （t1 完成）
P2:                      |── read(x) → 0 ──|  |── read(x) → 1 ──|
                          t2 > t1
```

- **顺序一致视角**：取全序 `read→0, write(1), read→1`。P2 的两个读保持进程顺序，P1 只有一个操作，全序合法。✓
- **线性一致视角**：write 在 t1 已完成，第一个 read 在 t2 > t1 才开始，实时顺序要求 write 排在 read 前，read 必须返回 1。✗

直觉：顺序一致允许「全世界一起延迟」，不允许「有人时光倒流」——Jepsen 的表述：一旦进程 A 观察到了进程 B 的某个操作，A 就再也不能看到 B 之前的状态。

**边界/代价**：顺序一致仍然**无法 totally available**（Jepsen），分区时同样要停。它比线性一致弱的部分（实时性）在工程上 rarely 单独售卖——纯顺序一致系统很少见，更多是作为理论台阶。

**命名陷阱（高级追问点）**：ZooKeeper 文档里的 "Sequential Consistency" 指的是「**同一客户端的更新按发送顺序应用**」，这是进程级的写顺序保证（接近 monotonic writes / PRAM），**不是** Lamport 的全局顺序一致性。同名不同义，面试里点破这个陷阱是加分项。

### 5.4 因果一致性（Causal Consistency）

**定义**（Jepsen；源自 Lamport happens-before 与 Ahamad et al. 1993）：

> "causally-related operations should appear in the same order on all processes—though processes may disagree about the order of causally independent operations."

即：**有因果关系的操作，所有进程看到相同顺序；并发（无因果）的操作，不同进程可以看到不同顺序**。因果关系的来源：同一进程内的先后 + 跨进程的消息传递（读到了某写，之后的操作就因果依赖于它）。

**示例**（Jepsen 的午餐聊天室）：Attiya 问「吃午饭吗？」，Barbarella 答「好」，Cyrus 答「不」。「好」和「不」都因果依赖于问题，但彼此并发：

- 允许：有人看到「问题, 好, 不」，有人看到「问题, 不, 好」；
- 禁止：任何人先看到「好」或「不」，后看到问题。

**工程对应**：社交动态必须先看到原帖再看到评论；购物车的「加购→修改数量」必须保序，但两个用户同时加购的相对顺序无所谓。

**边界**：

- 因果一致**不要求全序**，所以可以做得比顺序一致更可用：Jepsen 结论是 **sticky available**——分区时客户端只要**粘住同一台服务器**就能继续进展；换服务器则可能破坏保证。
- 并发写的冲突解决留给实现（返回所有分叉版本，或要求收敛）。**收敛因果**（convergent causal / causal+，如 COPS）额外要求：看到相同操作集合后，所有副本收敛到相同值。
- **有向量时钟 ≠ 因果一致**：Dynamo 用向量时钟追踪版本因果，但它的读可能返回分叉兄弟版本、不保证因果顺序的读——机制和模型是两回事。

### 5.5 最终一致性（Eventual Consistency）

**定义**（Bailis & Ghodsi《Eventual Consistency Today》2013 的非形式表述）：

> "if no additional updates are made to a given data item, all reads to that item will eventually return the same value."

即：**停止写入后，所有副本最终收敛，所有读最终返回同一个值**。注意两个「没有」：

1. **没有时间上界**：定义不承诺多久收敛。任何时刻返回任何值都不违反最终一致——「总有一天会好」是它唯一的承诺。
2. **没有顺序保证**：收敛前的读可以时光倒流、可以读到分叉。

**示例**：DNS 记录更新后全球生效要几分钟到几小时；Dynamo 购物车在分区期间各侧独立演化，恢复后合并。

**「最终一致到底多久」的工程答案**：定义无上界，**SLA 自己定**。无故障时传播延迟通常是毫秒~秒级（Dynamo 论文 §4.4：无故障时更新传播有界）；故障/分区时取决于恢复时间 + 修复机制（hinted handoff 投递、anti-entropy 周期、对账任务周期）。所以要**监控收敛延迟**（复制 lag、repair 积压、对账差异），把「最终」变成可运维的数字。

**实践**：最终一致是谱系里最弱的实用模型，也是 totally available 的（Jepsen：弱于会话保证的模型可以完全可用）。用它的前提是业务能回答「读到旧值会怎样」——展示类无所谓，资金类致命（9.1）。

### 5.6 会话保证（Session Guarantees）

**结论**：会话保证是「**单个客户端视角**」的一致性补丁（Terry et al. 1994 提出），比全局模型弱得多，但恰好覆盖绝大多数用户可感知的异常。四个保证：

| 保证 | 定义 | 违反时的用户体验 | 常见实现 |
| --- | --- | --- | --- |
| Read-your-writes（读己之写） | 同一进程写 w 后的读必须看到 w 的效果 | 发完评论刷新，评论消失了 | 写后读主；会话粘滞；读携带「至少看到我的写」的版本号 |
| Monotonic reads（单调读） | 同一进程读到某状态后，后续读不能看到更早的状态 | 刷新前余额 100，刷新后变 90，再刷新又 100 | 会话粘滞到同一副本；会话记录已读版本，读时要求 ≥ 该版本 |
| Monotonic writes（单调写） | 同一进程的写 w1、w2 按序执行，所有进程都先见 w1 后见 w2 | 先改昵称再改头像，别人先看到头像变化后看到昵称变化 | 写走同一主/同一分区；写携带序号，乱序到达时重排 |
| Writes-follow-reads（写随读后） | 进程读到 w1 产生的值后发起的写 w2，必须排在 w1 之后被观察到 | 基于「余额 100」发起的转账，被排到「余额变成 100」那笔写之前 | 写携带所读版本的依赖（因果元数据） |

要点：

- **作用域是会话**：read-your-writes 不保证「我写的别人可以读到」——那是全局模型的事（Jepsen 明确强调）。
- **谱系位置**（Jepsen 模型图）：causal ⇒ PRAM ⇒ {read-your-writes, monotonic reads, monotonic writes}；causal ⇒ writes-follow-reads。会话保证是因果一致的「单会话投影」。
- **可用性分层**（Jepsen 各模型页结论）：read-your-writes 与 causal 是 **sticky available**（客户端不能换服务器）；monotonic reads、monotonic writes、writes-follow-reads 可以 **totally available**。这解释了为什么「会话粘滞」是实现读己之写最便宜的手段。
- **实现三板斧**：① 路由层粘滞（同一用户固定副本，代价是副本故障时保证失效、负载不均）；② 会话版本令牌（读返回 version，后续请求携带，副本落后则等待或重定向）；③ 因果依赖追踪（写携带依赖列表，重排/等待，COPS 路线）。

### 5.7 谱系总览与 Jepsen 测试

```mermaid
flowchart TD
    SS["strict serializable<br/>（多对象事务 + 实时顺序）"] --> L["linearizable<br/>线性一致：全序 + 实时 + 进程序"]
    L --> S["sequential<br/>顺序一致：全序 + 进程序，无实时"]
    S --> C["causal<br/>因果一致：只保因果序"]
    C --> WFR["writes-follow-reads"]
    C --> PRAM["PRAM<br/>每进程写序全局可见"]
    PRAM --> RYW["read-your-writes"]
    PRAM --> MR["monotonic reads"]
    PRAM --> MW["monotonic writes"]
    E["eventual<br/>最终一致：仅收敛"]
    WFR -.-|"更弱，但非蕴含"| E
```

（箭头 = 蕴含关系：起点的合法历史集合是终点的子集。**会话保证整体强于最终一致**——「读己之写」「单调读」这类顺序承诺比「只承诺收敛」多得多；但两者之间不是严格蕴含（会话保证并不承诺收敛），故用无箭头虚线连接。最终一致不在 Jepsen 主图内，此处补在谱系最下方。）

| 模型 | 全序 | 实时顺序 | 进程顺序 | 因果序 | 收敛 | 分区时可用性上限（Jepsen） |
| --- | --- | --- | --- | --- | --- | --- |
| linearizable | ✓ | ✓ | ✓ | ✓ | ✓ | 部分/全部节点停 |
| sequential | ✓ | ✗ | ✓ | ✓ | ✓ | 部分/全部节点停 |
| causal | ✗ | ✗ | ✓ | ✓ | 收敛变体要求 | sticky available |
| read-your-writes | ✗ | ✗ | 会话内 | 会话内 | ✗ | sticky available |
| monotonic reads / writes、writes-follow-reads | ✗ | ✗ | 会话内 | 部分 | ✗ | totally available |
| eventual | ✗ | ✗ | ✗ | ✗ | ✓ | totally available |

**Jepsen 在验证什么**：Jepsen 是 Kyle Kingsbury 的分布式系统测试框架与方法论——对真实系统注入故障（网络分区、进程崩溃、时钟偏移），记录并发操作的完整历史，再用模型检查器判定该历史是否违反宣称的一致性模型（如线性一致）。它的价值在于：**厂商文档宣称的模型 ≠ 实测行为**。引用任何系统的一致性保证时，「官方文档 + Jepsen 实测报告」双锚点比单锚点可靠。其一致性模型文档（jepsen.io/consistency）本身也是本节的定义来源。

---

## 6. FLP 不可能性：共识的活性天花板

### 6.1 定理陈述与直觉

**结论**（Fischer, Lynch, Paterson 1985，JACM 32(2):374-382）：

> "every protocol for this problem has the possibility of nontermination, even with only one faulty process."

即：在**异步**消息传递系统中，即使**只允许一个进程崩溃故障**，也**不存在确定性协议能保证共识在有限时间内终止**。

模型假设要记准（这是与 CAP 区分的关键）：

- 异步：无时钟、无延迟上界，进程速度与消息延迟任意；
- 消息**最终都会送达**（可靠信道，只是延迟无上界）——注意 FLP 不需要丢消息；
- 故障模型：至多一个进程 crash（不是拜占庭）；
- 协议是确定性的。

**证明直觉**（valency 论证，面试讲到这个深度即可）：

1. 无法区分「进程崩溃」与「进程/消息极慢」——等它可能永远等不到，不等它可能它其实活着并投了另一票；
2. 存在**双价（bivalent）初始配置**：系统既可能决定 0 也可能决定 1；
3. 关键引理：从任何双价配置出发，总存在一个调度，让系统到达**另一个双价配置**（把「决定性的一步」永远推迟）；
4. 对手调度器可以无限重复第 3 步——系统永远不决定。甚至存在**没有任何进程真正崩溃**的不终止执行。

**正确解读**：FLP 说的是「**不能保证所有执行都终止**」（活性），不是「共识永远达不成」，更不是「安全性保不住」。实践中绝大多数执行都会正常终止，FLP 刻画的是最坏情况的存在性。

### 6.2 FLP 与 CAP 的区别

| 维度 | FLP（1985） | CAP（2002） |
| --- | --- | --- |
| 研究对象 | 共识问题（进程对某个值达成一致） | 读写共享对象（分布式存储） |
| 不可能的是什么 | **终止性**（活性）：无法保证有限时间决定 | **分区期间** C（安全）与 A（活性）同时成立 |
| 网络模型 | 异步，消息可靠但延迟无上界 | 异步/部分同步，**允许任意丢消息（分区）** |
| 故障假设 | 至多一个进程 crash | 任意消息丢失；节点故障可建模为单节点分区 |
| 时钟 | 无 | 部分同步版本允许本地时钟/超时 |
| 工程出路 | 部分同步假设、随机化、故障检测器 | 分区时在 C/A 间选边 + 恢复后收敛 |

联系：两者都是「异步 + 故障 ⇒ 必须放弃点什么」的形式化。Gilbert & Lynch 2012 回顾文章把可用性归为活性性质（"eventually, every request receives a response"），把原子一致性归为安全性质——CAP 是「分区期间安全与活性不可兼得」，FLP 是「异步下共识的活性无法保证」。**FLP 不依赖分区，CAP 不依赖崩溃**，两个不可能性定理刻画的是不同维度的天花板。

### 6.3 工程如何绕过 FLP

**结论**：绕过方式都是**修改模型假设或弱化问题**，而不是「证明 FLP 错了」。

| 路线 | 机制 | 代表 |
| --- | --- | --- |
| 部分同步假设 | 假设延迟上界与处理速度上界**最终会成立**（允许暂时违反）；算法在同步期保证终止 | Dwork-Lynch-Stockmeyer 1988；Paxos/Raft 的活性都依赖这个假设 |
| 随机化 | 用随机数打破对手调度的对称性，**以概率 1 终止**（而非所有执行保证） | Ben-Or / Rabin 随机共识；**Raft 的随机选举超时**（论文 §5.2，典型 150~300ms）避免瓜分选票 |
| 故障检测器 | 用超时+心跳近似「谁 crashed」，把不可靠检测器逐步收敛到可靠 | Chandra-Toueg 理论；ZooKeeper/etcd 的会话租约与心跳是工程近似 |
| 弱化问题 | 放弃「恰好一个值」或「所有进程决定」 | k-set agreement、近似一致（工程少用） |

**Raft 的正确表述**（链接 [共识与 Raft](consensus-and-raft.md)）：Raft **任何时候都保证安全性**（不会选出两个冲突的 leader、已提交日志不丢），**活性只在「足够同步」的时期保证**——随机选举超时让系统在绝大多数情况下快速选出 leader，但理论上仍存在永不终止的调度。FLP 没有否定 Raft，它解释了**为什么 Raft 需要随机超时、为什么 leader lease 依赖时钟假设**。

**追问：随机化为什么能绕过 FLP？**
FLP 的对手调度器依赖协议的确定性来「永远推迟决定性一步」。引入随机性后，对手无法预知协议下一步，构造不出无限推迟的调度——终止以概率 1 成立。注意这仍是「概率保证」，不是 FLP 意义下的「所有执行保证」，所以不矛盾。

---

## 7. Quorum NWR：「读到最新写」的机制与边界

### 7.1 定义与 W+R>N 推导

**结论**：NWR 是 Dynamo 式复制系统的一致性旋钮：N 个副本，写要 W 个确认，读要 R 个响应。**W+R>N 时读写副本集合必然相交**，读因此有机会拿到最新写——但「有机会」不等于「线性一致」（7.2）。

**推导**（鸽笼原理）：读集合 R 与写集合 W 都是 N 个副本的子集，

```text
|R ∩ W| = |R| + |W| − |R ∪ W| ≥ R + W − N
```

W+R>N ⇒ R+W−N ≥ 1 ⇒ 交集非空。交集中的副本参与了最近一次成功写，持有最新版本；读协调者比较各响应的版本号，取最新者返回。

**示例**：N=3, W=2, R=2。写落在 {a,b}，读问 {b,c}——b 是交集，持有新值。即使 c 还是旧值，协调者比较版本后返回 b 的新值。

| 配置（N=3） | W+R | 特点 | 适用 |
| --- | --- | --- | --- |
| W=2, R=2 | 4 > 3 | 读写延迟均衡， Dynamo 生产常用 (3,2,2)（论文 §6） | 通用 |
| W=3, R=1 | 4 > 3 | 写慢（等全部）、读快 | 读多写少 |
| W=1, R=3 | 4 > 3 | 写快、读慢 | 写多读少 |
| W=1, R=1 | 2 ≤ 3 | 无交集保证，可能读旧 | 只要可用性 |
| W=2, R=1 | 3 ≤ 3 | 无交集保证 | 低延迟读，容忍陈旧 |

**延迟代价**（Dynamo 论文 §4.5）：get/put 的延迟由 R/W 个响应中**最慢的那个**决定——所以 R、W 通常设小于 N，用「等得起的少数」换尾延迟。

### 7.2 W+R>N ≠ 强一致：四个边界反例

**结论**：这是高频追问「NWR 中 W+R>N 就一定强一致吗」的答案——**不一定**。Abadi 2012 论文明确说：Dynamo/Cassandra/Riak 即使调成 R+W>N，也达不到 Gilbert & Lynch 定义的完全一致性。原因有四：

1. **并发写没有「最新」**：w1 写 {a,b}，w2 写 {b,c}，两者都成功（W=2）。读 {a,c} 拿到 w1 和 w2——**交集论证只保证「读到某个成功写」，不保证并发写之间有全序**。Dynamo 用向量时钟判定 w1、w2 无因果关系，把两个兄弟版本都返回给应用合并（§4.4）。没有版本机制的朴素 NWR 在这里直接返回不确定结果。
2. **sloppy quorum 偷换了集合**：故障时写落在**替代节点**上（7.3），读 quorum 仍按名义上的 N 个节点选——实际写集合与读集合可能**不相交**，鸽笼论证的前提（都是同一个 N 的子集）被破坏。
3. **read repair 发生在响应之后**：Dynamo 的读协调者**先返回结果，再**用最新版本修复落后副本（论文 §5）。修复窗口内，R=1 的后续读仍可能命中旧副本。W+R>N 保证的是「本次读能拿到」，不是「所有副本立刻一致」。
4. **没有实时顺序**：单阶段 quorum 读不建立全局操作序。并发读写之间可能出现「写已完成、读返回旧值」的实时顺序违反——quorum 交集只解决「版本传播」，不解决「操作排序」。

**正面结论**：quorum **可以**做到线性一致，但要加料——**ABD 算法**（Attiya-Bar-Noy-Dolev 1995）用「读 quorum + 把最新值写回 quorum」的两阶段读 + 全序版本号实现原子寄存器；共识协议（Raft/Paxos）则直接给出线性一致日志。**Dynamo 式单阶段 NWR 是「高可用的弱一致 quorum」，不是 ABD，更不是共识**——这三者的区分是高级面试的分水岭。

### 7.3 Dynamo 的 sloppy quorum 与 hinted handoff

**结论**：传统严格 quorum 在节点故障/分区时会拒绝读写；Dynamo 为了「always writeable」改用 **sloppy quorum**——读写落在 preference list 上**前 N 个健康节点**，而不是环上固定的前 N 个节点（论文 §4.6）。

```mermaid
flowchart LR
    subgraph S1["正常"]
        W1["put(key)"] --> A1["A"] & B1["B"] & C1["C"]
    end
    subgraph S2["A 故障"]
        W2["put(key)"] --> B2["B"] & C2["C"] & D2["D（替代节点）<br/>副本带 hint：本应给 A"]
    end
    subgraph S3["A 恢复"]
        D2 -.->|"扫描 hint 库<br/>投递副本"| A3["A"]
        A3 -->|"投递成功"| DEL["D 删除本地副本"]
    end
```

**hinted handoff**：替代节点 D 把「本应属于 A」的副本存进**独立的本地 hint 库**，周期扫描；发现 A 恢复后投递，成功后删除本地副本（总副本数不变）。

**边界/代价**：

- hint 期间，「N 副本」实际分布在替代节点上——**持久性与一致性窗口都变弱**：若 D 在投递前也挂了，hint 副本丢失，只能靠 anti-entropy 兜底（§4.7 开头明说 hinted handoff 适合「成员变化少、故障短暂」的场景）；
- W=1 时「只要系统里有一个节点能写就接受写」——可用性拉满，但**持久性脆弱窗口**最大（论文 §6：低 W 在返回成功与实际持久化之间引入 vulnerability window）；
- sloppy quorum 正是 7.2 反例 2 的来源：**它用一致性换可用性，是 PA 选择的直接体现**。

### 7.4 read repair 与 anti-entropy

**结论**：最终一致不会自己发生，Dynamo 用两层修复机制兜底：

| 机制 | 触发 | 时机 | 覆盖 | 代价 |
| --- | --- | --- | --- | --- |
| read repair（读修复） | 读请求发现副本版本落后 | **返回响应之后**，协调者把最新版本推给落后副本（§5） | 只修复被读到的 key | 几乎免费（顺路），但冷 key 永远修不到 |
| anti-entropy（反熵） | 后台周期任务 | 节点间比对 **Merkle 树**：每个 key range 一棵树，根哈希相同则整段跳过，不同则逐层下钻定位差异 key，只同步差异（§4.7） | 全量 key，含冷数据 | 建树/比对耗 CPU 与磁盘；节点增删导致 key range 变化要重建树 |

**Merkle 树的价值**：两副本比对不需要传全量数据——根哈希相等即整段一致，不等才逐层交换子哈希，传输量与差异量成正比。Cassandra 的 `nodetool repair` 是同一思路的工程化。

**边界**：

- 两层机制都**不承诺收敛时间上界**——repair 周期、hint 投递时机、节点故障时长共同决定实际窗口，要监控；
- Cassandra 的删除是墓碑（tombstone）：墓碑在 `gc_grace_seconds` 后进入**可清除窗口**，由 compaction 实际清除；repair 必须在该窗口内跑完，否则已删除数据可能「复活」——这是运维上「repair 必须周期跑」的硬理由（官方 repair 文档原话）。

### 7.5 Cassandra 一致性级别速查

**结论**：Cassandra 把 NWR 封装成**每操作**的一致性级别菜单（官方 architecture/dynamo 文档）：写**总是发给所有副本**，级别只决定**等几个确认**；读只问够数的副本。

| 级别 | 含义 | 备注 |
| --- | --- | --- |
| ONE / TWO / THREE | 1/2/3 个副本响应 | ONE 最快最弱 |
| QUORUM | 多数派（n/2+1）响应 | RF=3 时为 2；读写都 QUORUM ⇒ W+R>RF |
| ALL | 全部副本响应 | 任一副本故障即失败，可用性最低 |
| LOCAL_QUORUM | 本数据中心多数派 | 跨 DC 时只保证本 DC 内读到最新写 |
| EACH_QUORUM | 每个数据中心各多数派 | 跨 DC 强一致写，延迟最高 |
| LOCAL_ONE | 本 DC 单副本 | 低延迟，不出 DC |
| ANY | 单副本或协调者存 hint 即可 | 仅写；最弱持久性 |

两个官方文档强调的边界：

1. **W+R>RF 的「强」是读己之写级别的强**，不是线性一致（7.2 的四个反例全部适用）；
2. **冲突解决靠 LWW 时间戳**：所有 mutation 带客户端或协调者时钟的时间戳，最后写入胜——官方原文提醒「Cassandra 的正确性依赖这些时钟，务必跑 NTP」。时钟跳变会丢更新，展开见 [时钟与顺序](clocks-and-ordering.md)。

---

## 8. 复制与读写分离的一致性

### 8.1 异步 / 半同步 / 同步复制对照

**结论**：复制协议的本质是「**写确认要等谁**」，等待范围决定一致性强度、延迟与故障时的丢数据窗口。

| 模式 | 确认时机 | 丢数据窗口 | 延迟 | 故障时可用性 | 典型 |
| --- | --- | --- | --- | --- | --- |
| 异步复制 | 主节点本地落盘即返回 | 主挂时未传播的写全丢 | 最低 | 从库随时可提升（但可能丢数据） | Redis 主从（默认）、MySQL 异步 |
| 半同步复制 | 至少 1 个从库确认收到后返回 | 窗口缩小到「确认前」；**超时降级为异步**时窗口恢复 | 多一轮 RTT | 从库全挂时退化或拒写（取决于配置） | MySQL rpl_semi_sync（after_sync/after_commit 两种时点） |
| 同步 / 多数派复制 | 全部或多数派确认后返回 | 多数派存活即不丢已确认写 | 最慢多数派成员的 RTT | 少数派侧拒写（CP） | Raft/Paxos（[共识与 Raft](consensus-and-raft.md)）、Spanner |

三个边界：

1. **「同步」也有语义梯度**：从库「收到日志」≠「落盘」≠「回放完成」。PostgreSQL 的 `synchronous_commit` 分 remote_write / remote_apply 等档位，MySQL 半同步分 after_sync / after_commit——「确认了」到底确认到哪一步，决定读从库能不能读到。
2. **半同步的降级是隐藏陷阱**：超时后自动退化为异步，监控上「半同步开着」不等于「此刻是半同步」。
3. **Kafka 的 ISR 是第四种**：不是固定多数派，而是「当前同步集合全部确认」，f+1 副本容忍 f 故障（多数派要 2f+1）；ISR 收缩时可靠性下降，靠 min.insync.replicas 兜底。细节见 [Kafka 副本与 ISR](../kafka/replication-and-isr.md)，本文不复述。

### 8.2 复制延迟导致的读不一致与对策

**结论**：读写分离把读流量分给从库，代价是**复制 lag 期间违反会话保证**——这是「最终一致」在日常业务里最常见的现身方式。

典型违反场景：

- 用户下单成功（写主）→ 跳转订单列表（读从）→ 订单不见了：**违反 read-your-writes**；
- 用户刷新看到余额 100（从库 A）→ 再刷新变 90（从库 B，更落后）：**违反 monotonic reads**。

| 对策 | 机制 | 代价/边界 |
| --- | --- | --- |
| 强制读主 | 关键读（写后读、资金读）路由到主库 | 失去读写分离收益；主库压力回升 |
| 会话粘滞 | 同一会话固定读同一从库 | 保单调读；从库故障切换后保证失效；负载不均 |
| 等待位点 | 读前等从库追上指定位点：MySQL `WAIT_FOR_EXECUTED_GTID_SET`、Redis `WAIT`、PG 比较回放 LSN | 把 lag 转成读延迟；lag 大时读超时，要设等待上限与降级 |
| 版本/因果读 | 写返回版本号，读携带「至少此版本」，从库落后则等待或重定向 | 需要存储/中间件支持；本质是把会话保证做进协议 |
| 业务分级容忍 | 展示类读从库，接受秒级陈旧 | 必须事先声明哪些读可旧（9.1） |

**实践口径**：没有银弹——「写后读主 + 展示读从 + 关键读等位点」的组合拳，比「全局强一致」便宜得多。Redis 主从异步复制、哨兵脑裂丢写的细节见 [Redis 总结 §5](../redis/summary.md)；缓存与数据库双写一致性见 [Redis 总结 §6](../redis/summary.md)，本文不复述。

---

## 9. 工程选型与面试表达

### 9.1 按业务分级声明一致性需求

**结论**：「我们要强一致」是不合格的需求描述。正确做法是**按读写路径声明模型**，再选机制。

| 业务 | 一致性需求 | 典型机制 | 兜底 |
| --- | --- | --- | --- |
| 资金 / 余额 | 线性一致 + 事务不变量（总额守恒） | 单库事务；跨库用分布式事务或「单边界事务 + 异步通知」 | 对账、冲正；**绝不读异步从库** |
| 库存扣减 | 「不超卖」不变量（比线性一致更本质的约束） | DB 行锁/乐观锁；Redis Lua 预扣 + DB 最终落账 | 幂等键、超时回补、对账 |
| 订单状态机 | 单调写 + 幂等（状态只能前进） | 同 key 同分区保序、状态机校验拒绝回退 | 去重表、补偿 |
| 计数 / 点赞 | 最终一致 + 单调读（用户视角不倒退） | 异步聚合、周期合并 | 定时对账修正 |
| 展示 / feed | 最终一致 + 读己之写（自己发的自己可见） | 缓存 + TTL、写后读主 | TTL 兜底 |
| 服务发现（地址列表） | AP：过期地址可容忍，绝不能因注册中心分区而无法发现服务 | Eureka / Nacos 临时实例（客户端缓存 + 心跳剔除；见 [RPC 与服务治理](rpc-and-service-governance.md) §4.3） | 重试、熔断、实例健康检查 |
| 配置 / 锁 / 元数据 | CP：错误值比没有值更糟 | etcd / ZooKeeper（[分布式锁](distributed-locks.md)） | 租约 + fencing token |

原则：**一致性需求声明在「读路径」上，而不是「系统」上**——同一个订单库，资金读要线性一致，列表展示读最终一致就够。

### 9.2 「你们系统怎么保证一致性」答题框架

五步：**分级 → 模型 → 机制 → 兜底 → 监控**。

> **分级**：我们把读写路径分了级——资金与库存是不变量级，订单状态是顺序级，展示与计数是最终一致级。
> **模型**：资金读要求线性一致（写后读必须见新值）；订单要求单调写 + 幂等；展示接受秒级陈旧但保读己之写。
> **机制**：资金走单库事务、不读从库；库存 Redis Lua 原子预扣 + DB 落账；订单消息同 key 同分区 + 状态机校验；展示走缓存 + 写后读主。
> **兜底**：所有异步链路配幂等键与去重表，跨系统用本地消息表 + 补偿，每日对账。
> **监控**：复制 lag、消息积压、对账差异三个指标告警——「最终一致」的「最终」被我们定义成了可运维的 SLA。

这个框架的杀伤力在于：它展示了你知道**一致性不是开关而是谱系**，并且知道每一档的代价由谁承担。

### 9.3 常见误区清单

| # | 误区 | 为什么错 | 正确说法 |
| --- | --- | --- | --- |
| 1 | 「CAP 三选二，我们选 CA」 | P 是环境属性不是选项；分布式系统必然面对分区 | 「分区时我们在 C/A 间选了 X」 |
| 2 | 把最终一致当强一致（「过一会儿就一致了，所以没问题」） | 最终一致不承诺任意时刻读最新，也不承诺时间上界 | 声明不一致窗口 + 收敛机制 + 监控 |
| 3 | 把 CAP 当架构口号（为延迟选弱一致，却说「CAP 要求的」） | 无分区时的弱一致是 ELC 权衡，与 CAP 无关（Abadi 原文批评） | 用 PACELC 双标签解释 |
| 4 | CAP 的 C = ACID 的 C | 前者是线性一致（操作历史），后者是事务不变量 | 见 2.5 对照表 |
| 5 | W+R>N 就是强一致 | 并发写、sloppy quorum、read repair 时机、实时顺序四个反例 | 「读到某个成功写」≠ 线性一致 |
| 6 | CP = 一直不可用，AP = 一直不一致 | CP 只在分区时少数派侧不可用；AP 也可有会话保证 | 归类描述的是分区时的取舍 |
| 7 | FLP 证明共识不可能，所以 Raft 是错的 | FLP 否定的是「所有执行保证终止」；Raft 保安全、活性靠部分同步 | 见 6.3 |
| 8 | 最终一致有默认时间上界 | 定义无上界；传播延迟是工程属性 | SLA 自己定并监控 |
| 9 | ZooKeeper/etcd 的读永远最新 | ZK 读可陈旧需 sync()；etcd serializable 读可陈旧 | 区分写路径共识与读路径默认值 |
| 10 | 读写分离是免费午餐 | 复制 lag 违反读己之写/单调读 | 分级 + 读主/粘滞/等位点组合 |

---

## 10. 高频追问集

**Q1：CAP 为什么不能同时满足 CA？**
期望答案：先纠正口径——无分区时 C 与 A 可以兼得（论文 §3.2），「CA 系统」只是假设网络永不分区。分布式系统必须面对 P，而分区一旦发生，两侧无法通信：写侧要响应（A）就必须接受写，读侧要响应（A）就只能返回旧值，违反 C；要保 C 就必须拒绝响应，违反 A。证明核心是「分区两侧的执行不可区分」（2.2 的 α1/α2 构造）。加时钟也没用（定理 2，部分同步模型仍不可能）。

**Q2：最终一致性到底多久？**
期望答案：定义上**没有时间上界**——「停止写入后最终收敛」是唯一承诺。工程上分两种情况：无故障时传播延迟有界（毫秒~秒级，取决于复制协议与网络）；故障/分区时取决于恢复时间 + 修复机制周期（hinted handoff、anti-entropy、对账）。所以要把「最终」定义成 SLA：监控复制 lag、repair 积压、对账差异，超阈值告警。答「几秒」而不加前提是不严谨的。

**Q3：线性一致和顺序一致的区别，举例？**
期望答案：都要求全序 + 进程顺序，线性一致额外要求**实时顺序**（A 完成后 B 才开始 ⇒ A 排 B 前）。反例：P1 写 x=1 完成；P2 之后读 x 得 0、再读得 1。顺序一致合法（全序取 read0 → write1 → read1，进程顺序未破坏），线性一致非法（写已完成，第一个读必须见 1）。直觉：顺序一致允许「全世界一起慢半拍」，不允许「有人时光倒流」。加分项：指出 ZooKeeper 文档的 "Sequential Consistency" 是客户端写序，不是 Lamport 顺序一致。

**Q4：NWR 中 W+R>N 就一定强一致吗？**
期望答案：不一定。鸽笼原理只保证读写集合相交、读能拿到**某个成功写**。四个反例：① 并发写各自达到 W，无全序，「最新」未定义（Dynamo 返回兄弟版本）；② sloppy quorum 把写放到替代节点，读集合与实际写集合可能不相交；③ read repair 在响应之后，修复窗口内后续读仍可旧；④ 单阶段 quorum 不建立实时顺序。要线性一致需 ABD 两阶段读 + 版本号，或共识协议。Abadi 论文明确：Dynamo/Cassandra 即使 R+W>N 也达不到 Gilbert-Lynch 一致性。

**Q5：FLP 和 CAP 什么关系？**
期望答案：都是不可能性定理，但维度不同。FLP：异步 + 至多一个 crash，共识**无法保证终止**（活性），消息可靠、不需要分区；CAP：允许丢消息的网络里，读写对象**分区期间** C（安全）与 A（活性）不可兼得。联系：都形式化了「异步 + 故障 ⇒ 必须放弃点什么」；CAP 的 A 是活性、C 是安全（Gilbert-Lynch 2012 回顾）。工程出路也不同：FLP 靠部分同步/随机化/故障检测器（Raft 随机选举超时），CAP 靠分区时选边 + 恢复后收敛。

**Q6：ZooKeeper 是 CP，为什么读可能旧？**
期望答案：CP 描述写路径（ZAB 多数派）与分区取舍（少数派拒写）。读由所连服务器本地服务，官方明确不保证跨客户端同时一致视图，timeliness 只承诺「数十秒量级」内追上；要读最新需先 `sync()`。对比 etcd：KV 读默认线性一致（走 Raft），serializable 才允许陈旧。

**Q7：Cassandra 是 CP 还是 AP？**
期望答案：默认配置是 AP（Abadi 归类 PA/EL），但它是**按操作可调**的：QUORUM+QUORUM 满足 W+R>RF，无分区时能读到最新成功写（仍非线性一致）；ALL 级别任一副本故障即失败，表现得像 CP。正确说法是「默认 PA/EL，一致性级别把选择权交给每次操作」。

**Q8：BASE 是 ACID 的反面吗？**
期望答案：是设计立场的对立，不是逻辑否定。BASE 放弃的是「任意时刻强一致」，换来基本可用与分区容忍；代价是应用承担冲突合并、幂等、对账。它不排斥局部 ACID——实践中常见「单边界内 ACID + 跨边界 BASE」（本地事务 + 消息最终一致）。

**Q9：FLP 说共识不可能，Raft/Paxos 怎么解释？**
期望答案：FLP 否定的是「异步模型下所有执行保证终止」。Raft 的安全性（不选双主、已提交不丢）任何时候都成立；活性依赖部分同步假设——延迟上界最终成立时保证进展，随机选举超时打破瓜分选票的对称调度。理论上仍存在不终止的执行，实践中概率趋于零。FLP 解释了 Raft 为什么需要这些设计，而不是否定它。

**Q10：单机 MySQL 是 CA 系统吗？**
期望答案：严格说单机系统不在 CAP 讨论域内（CAP 针对分布式读写对象）。说它「CA」是借用：无副本则无分区问题，一致性与可用性兼得；但一旦加异步从库做读写分离，读路径就落入 ELC 权衡（读从库快但可能旧），再加故障切换就面对分区取舍。「CA」只存在于「不复制、不分布式」的假设里。

---

## 11. 参考资料

论文与官方文档（理论锚点）：

- Gilbert & Lynch, *Brewer's Conjecture and the Feasibility of Consistent, Available, Partition-Tolerant Web Services*, ACM SIGACT News 33(2):51-59, 2002：<https://dl.acm.org/doi/10.1145/564585.564601>（PDF：<https://sites.cs.ucsb.edu/~rich/class/cs293b-cloud/papers/cap-proof.pdf>）——§2 三定义、§3.1 定理 1 与推论 1.1、§3.2 任意两者可得、§4 定理 2 / Definition 3（t-Connected）/ 定理 4、脚注 3（C 与 ACID 辨析）
- Gilbert & Lynch, *Perspectives on the CAP Theorem*, IEEE Computer 45(2):30-36, 2012：<https://groups.csail.mit.edu/tds/papers/Gilbert/Brewer2.pdf>——安全/活性视角、与 FLP 的关系
- Brewer, *CAP Twelve Years Later: How the "Rules" Have Changed*, IEEE Computer 45(2):23-29, 2012——「分区是通信的时间上界」「无分区时 C/A 可兼得」的出处（本文转引自公开引述，未逐字核对原文页码）
- Abadi, *Consistency Tradeoffs in Modern Distributed Database System Design: CAP is Only Part of the Story*, IEEE Computer 45(2):37-42, 2012：<https://www.cs.umd.edu/~abadi/papers/abadi-pacelc.pdf>——p.41 PACELC 表述、p.42 系统归类（Dynamo/Cassandra/Riak PA/EL、VoltDB/Megastore/HBase PC/EC、MongoDB PA/EC、PNUTS PC/EL）、「R+W>N 仍达不到完全一致性」
- DeCandia et al., *Dynamo: Amazon's Highly Available Key-value Store*, SOSP 2007：<https://www.allthingsdistributed.com/files/amazon-dynamo-sosp2007.pdf>——§4.4 向量时钟与购物车合并、§4.5 NWR、§4.6 sloppy quorum / hinted handoff、§4.7 Merkle 树 anti-entropy、§5 read repair、§6 (3,2,2) 配置与持久性窗口
- Fischer, Lynch, Paterson, *Impossibility of Distributed Consensus with One Faulty Process*, JACM 32(2):374-382, 1985：<https://dl.acm.org/doi/10.1145/3149.214121>——FLP 定理与 valency 证明
- Herlihy & Wing, *Linearizability: A Correctness Condition for Concurrent Objects*, ACM TOPLAS 12(3):463-492, 1990：<http://cs.brown.edu/~mph/HerlihyW90/p463-herlihy.pdf>——线性一致原始定义
- Lamport, *How to Make a Multiprocessor Computer That Correctly Executes Multiprocess Programs*, IEEE Trans. Computers C-28(9), 1979——顺序一致原始定义
- Terry et al., *Session Guarantees for Weakly Consistent Replicated Data*, PDIS 1994——四个会话保证的出处
- Attiya, Bar-Noy, Dolev, *Sharing Memory Robustly in Message-Passing Systems*, JACM 42(1):124-142, 1995——ABD quorum 原子寄存器（Abadi 2012 参考文献 11）
- Dwork, Lynch, Stockmeyer, *Consensus in the Presence of Partial Synchrony*, JACM 35(2):288-323, 1988——部分同步模型
- Ongaro & Ousterhout, *In Search of an Understandable Consensus Algorithm (Extended Version)*, USENIX ATC 2014：<https://raft.github.io/raft.pdf>——§5.2 随机选举超时
- Corbett et al., *Spanner: Google's Globally-Distributed Database*, OSDI 2012：<https://research.google/pubs/pub39966/>——TrueTime、commit-wait、外部一致性
- Pritchett, *BASE: An Acid Alternative*, ACM Queue 6(3), 2008：<https://queue.acm.org/detail.cfm?id=1394128>——BASE 工程阐述
- Bailis & Ghodsi, *Eventual Consistency Today: Limitations, Extensions, and Beyond*, ACM Queue 11(3), 2013：<https://dl.acm.org/doi/10.1145/2447976.2447992>——最终一致定义与局限
- Viotti & Vukolić, *Consistency in Non-Transactional Distributed Storage Systems*, ACM Computing Surveys 49(1), 2016：<https://arxiv.org/abs/1512.00168>——一致性模型形式化综述（Jepsen 各页引用的定义来源）

官方文档（系统行为锚点）：

- Jepsen 一致性模型：<https://jepsen.io/consistency>（模型图与蕴含关系、可用性结论）；各模型页 `/consistency/models/linearizable`、`/sequential`、`/causal`、`/read-your-writes`、`/monotonic-reads`、`/monotonic-writes`、`/writes-follow-reads`
- ZooKeeper 3.8 Programmer's Guide：<https://zookeeper.apache.org/doc/r3.8.0/zookeeperProgrammers.html#ch_zkGuarantees>——五项一致性保证、读可陈旧、sync()
- etcd v3.5 API guarantees：<https://etcd.io/docs/v3.5/learning/api_guarantees/>——默认线性一致、serializable 读、watch 不保证线性一致
- Cassandra architecture/dynamo：<https://cassandra.apache.org/doc/latest/cassandra/architecture/dynamo.html>——一致性级别、写总发全部副本、LWW 依赖时钟、anti-entropy repair
- Eureka wiki：<https://github.com/Netflix/eureka/wiki/Eureka-at-a-glance>——客户端缓存、peer 复制、分区韧性
- Redis 主从/哨兵/Cluster 与双写一致性：[../redis/summary.md](../redis/summary.md) §5、§6
- Kafka ISR/HW/min.insync.replicas：[../kafka/replication-and-isr.md](../kafka/replication-and-isr.md)、[../kafka/summary.md](../kafka/summary.md) §4

> 核验说明：① Eureka 官方 wiki 未自贴 CAP/AP 标签，本文 AP 归类是基于其公开行为（客户端缓存、异步 peer 复制、接受陈旧实例）的社区通行归类；② Spanner 不在 Abadi 2012 原表中，PC/EC 为社区通行归类，依据是其论文描述的 Paxos 多数派 + commit-wait 行为；③ MongoDB 的 PA/EC 是 Abadi 对 2012 年原始设计的归类，现代版本默认多数派写，行为已演进；④ Cassandra 官方文档不自称 AP，归类依据 Abadi 论文对默认配置的判断；⑤ Brewer 2012 的两处引文转引自公开引述，未逐字核对原文。其余理论结论均对照上列论文原文核验。

---

## 附：一页速记

**理论层**
1. CAP 精确定义：C=线性一致（全序+实时），A=非失败节点每个请求必响应（无上界），P=任意丢消息。
2. CAP 正确读法：分区时 C/A 二选一；P 是环境不是选项；「三选二」「CA 系统」是误导。
3. 证明核心：分区两侧执行不可区分——写侧接受写，读侧只能返回旧值。加时钟也救不了（定理 2）。
4. 部分同步的活路：无分区强一致、分区返回陈旧、恢复后收敛（t-Connected 一致性）——工程最终一致的理论原型。
5. CAP 的 C ≠ ACID 的 C：前者是操作历史的线性一致，后者是事务不变量。
6. FLP：异步 + 一个 crash ⇒ 共识无法保证终止（活性）；消息可靠、不需要分区；与 CAP 维度不同。
7. 绕过 FLP：部分同步假设、随机化（Raft 随机选举超时）、故障检测器；安全性永远保，活性看条件。

**模型层**
8. 谱系：linearizable ⇒ sequential ⇒ causal ⇒ 会话保证；最终一致最弱。强=合法历史集合小。
9. 线性 vs 顺序：差一个实时约束。反例：写完成后读到旧值——顺序一致合法，线性一致非法。
10. 因果：因果相关全序一致，并发写可各看各序；sticky available。
11. 最终一致：停止写后收敛，**无时间上界**；SLA 自己定并监控。
12. 会话保证四件套：读己之写、单调读、单调写、写随读后；作用域是单会话；粘滞路由最便宜。
13. Jepsen：故障注入 + 历史检查，验证「宣称的模型」是否属实。

**权衡层**
14. PACELC：P→A/C，E→L/C。复制的权衡由「故障可能性」触发，每次写都在付。
15. 归类：Dynamo/Cassandra/Riak 默认 PA/EL；Spanner/VoltDB/HBase PC/EC；PNUTS PC/EL；MongoDB(2012) PA/EC。归类是默认快照，按操作可调。
16. BASE：基本可用 + 软状态 + 最终一致；复杂度从系统转移到应用（合并、幂等、对账）。

**机制层**
17. NWR：W+R>N ⇒ 读写集合相交（鸽笼）；但并发写、sloppy quorum、read repair 时机、实时顺序四个反例 ⇒ 不等于线性一致。
18. Dynamo：sloppy quorum（前 N 个健康节点）+ hinted handoff（hint 库投递）+ read repair（响应后）+ Merkle 树 anti-entropy（后台全量）。
19. 复制三档：异步（主挂丢未传播写）、半同步（等 1 从，超时降级是陷阱）、同步/多数派（CP）。Kafka ISR 是第四种：f+1 容 f。
20. 读写分离对策：写后读主、会话粘滞、等 GTID/位点、版本因果读、业务分级容忍。

**表达层**
21. 选型按读写路径分级声明模型：资金线性一致、库存守不变量、状态单调写、计数最终一致、展示保读己之写、服务发现 AP、配置/锁/元数据 CP。
22. 答题五步：分级 → 模型 → 机制 → 兜底 → 监控。
23. 十大误区之首：把最终一致当强一致、把 CAP 当三选二口号、W+R>N 当线性一致。

**一句话**
> 分布式理论的全部要点，是让你说清三件事：**分区时你站哪边（CAP）、平时你付多少延迟税（PACELC）、以及你卖给业务的到底是哪一档一致性（模型谱系）**——说不清这三件事的「高可用强一致」，都是口号。

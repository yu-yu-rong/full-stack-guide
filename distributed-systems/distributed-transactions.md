# 分布式事务：从 2PC 到 Seata 与消息最终一致性

> 一句话概括：分布式事务没有银弹——2PC/XA 用「同步阻塞 + 协调者」换强一致，TCC/Saga 用「业务补偿」换性能与长流程，消息最终一致性用「可靠投递 + 幂等消费」换解耦；
> 选型的本质是回答三个问题：**业务能容忍多久的不一致、愿意付出多少侵入与吞吐代价、兜底由谁负责**。本文把每条路线的机制、边界与代价讲透。

预计阅读时间：大约 90 分钟

所属主题：[分布式系统常见面试题总结](summary.md)

本文以 **Seata 2.x（源码锚点对照 `apache/incubator-seata` 的 `2.x` 分支核实，最新稳定 release 2.6.0；2.7.0 尚为 RC，以 releases 页为准）、RocketMQ 5.x（源码锚点对照 `rocketmq-all-5.3.1` tag 核实）、MySQL 8.0 XA（官方 Reference Manual 核实）、Spring Boot 3.x** 为基线。源码锚点用 `类名#方法名` 标注，版本差异单独注明（尤其注意 Seata 2.1.0 起的包名迁移与拦截器重构、MySQL 8.0.30 的 XA 崩溃恢复修复）。每个机制按「结论 → 机制 → 边界/代价 → 实践/追问」展开；本地事务的 ACID 边界与 Spring 事务机制不复述，见 [Spring 事务详解](../backend/java/spring/transaction.md)；Kafka 事务见 [Kafka Exactly-Once 专题](../kafka/exactly-once-and-transactions.md)。

---

## 0. 阅读路线

| 读者 | 建议阅读 | 关注点 |
| --- | --- | --- |
| 初级（1 年内） | 1、2.1、3.1、5.1~5.2、6.1、9.1、文末速记 | 分布式事务是什么、有哪些方案、各方案一句话结论 |
| 中级（1~3 年） | 全部，重点 2.2~2.3、3.2~3.4、4.2~4.3、5.3、6.2~6.3、7.1~7.3 | XA 语法与限制、TCC 三大坑、Saga 两种编排、消息表与事务消息落地、Seata AT 全流程 |
| 高级（3 年+） | 2.4、3.5、4.4、6.4、7.4~7.6、8.2、10 | 2PC 部分失败推演、MySQL XA 崩溃窗口、回查源码、AT 脏写边界与隔离级别、对账设计 |
| 选型/架构 | 1.3、2.5、4.2、6.5、7.7、9 | 刚性 vs 柔性、XA 为什么少用、RocketMQ vs Kafka 事务、Seata 四模式与 2.x 演进、决策树 |

目录：

1. 问题定义：本地事务的边界与刚性/柔性两条路
2. 2PC 与 XA：教科书答案及其三个致命伤
3. TCC：资源预留与三大坑
4. Saga：长事务拆分与补偿
5. 本地消息表：最朴素的最终一致性
6. 事务消息（RocketMQ 5.x）：half 消息与回查
7. Seata 2.x：AT 模式全流程与另外三种模式
8. 最大努力通知 + 对账兜底
9. 选型总表与决策树
10. 高频追问集
11. 参考资料

---

## 1. 问题定义：本地事务的边界与刚性/柔性两条路

### 1.1 本地 ACID 的物理边界：单库单连接

**结论**：数据库事务的 ACID 由**一个存储引擎在一条连接上**保证。Spring 的 `@Transactional` 只是把一条 `autoCommit=false` 的 JDBC 连接绑到当前线程的 ThreadLocal 上——同线程、同 DataSource 的 SQL 才在同一个事务里（机制详见 [Spring 事务详解 §2](../backend/java/spring/transaction.md)）。一旦操作跨越这条边界，就没有任何一层基础设施能替你保证原子性。

三类典型越界：

| 越界形态 | 例子 | 原子性为什么破了 |
| --- | --- | --- |
| 跨库 | 订单库写订单 + 库存库扣库存，两个 DataSource | 两个独立的本地事务，各自提交/回滚，没有共同的提交点 |
| 跨服务 | 订单服务 RPC 调账户服务扣款 | 两次网络调用 + 两个库；RPC 超时后**对方到底执行没执行是不确定的**（超时 ≠ 失败） |
| 跨消息源 | 写订单库 + 发 MQ 通知积分服务 | DB 提交与 MQ 发送是两个独立动作，中间任何一步崩溃都留下不一致 |

### 1.2 三个经典失败窗口

以「下单扣款 + 发积分消息」为例，朴素写法 `先写库 → 再发消息` 的失败窗口：

```mermaid
sequenceDiagram
    participant S as 订单服务
    participant DB as 订单库
    participant MQ as 消息队列
    S->>DB: ① 本地事务：写订单
    DB-->>S: 提交成功
    Note over S,MQ: 窗口 A：进程此刻崩溃 → 订单已落库，消息永远没发
    S->>MQ: ② 发送积分消息
    MQ-->>S: 发送失败 / 超时
    Note over S,MQ: 窗口 B：MQ 实际已写入但响应丢失 → 重发则重复
    Note over S,DB: 反过来「先发消息再写库」：窗口 C：消息已投递，本地事务回滚 → 下游白做
```

三个窗口对应三条治理思路，也正好是后文方案的分类依据：

- **窗口 A/C（两个动作不原子）**→ 把两个动作绑进一个原子单元：XA（第 2 章）、本地消息表（第 5 章）、事务消息（第 6 章）、Seata AT（第 7 章）。
- **窗口 B（结果不确定）**→ 不追求「恰好一次发送」，改为**至少一次投递 + 消费端幂等**（见 [幂等与去重专题](idempotency-and-dedup.md)）。
- **RPC 超时不确定**→ 要么预留资源可安全撤销（TCC，第 3 章），要么查询对方状态后补偿（Saga，第 4 章），要么接受最终一致 + 对账（第 8 章）。RPC 重试与超时治理本身见 [RPC 与服务治理专题](rpc-and-service-governance.md)。

### 1.3 刚性事务 vs 柔性事务（BASE）

**结论**：分布式事务方案分两大阵营——**刚性事务**追求任何时刻读到的都是全局一致状态（XA/2PC、Seata XA 模式）；**柔性事务**接受中间态可见，只保证最终一致（BASE：Basically Available、Soft state、Eventually consistent），用业务手段兜底。

| 维度 | 刚性事务（XA/2PC） | 柔性事务（TCC/Saga/消息/Seata AT） |
| --- | --- | --- |
| 一致性 | 强一致（提交点全局原子） | 最终一致（中间态对外可见） |
| 隔离性 | 数据库锁保证 | 大多缺失或降级（AT 默认全局读未提交，Saga 无隔离） |
| 资源占用 | prepare 后锁一直持有到 commit | 一阶段即释放本地锁/连接（AT/TCC/消息） |
| 吞吐 | 低（同步阻塞 + 锁窗口长） | 高 |
| 业务侵入 | 低（数据库层协议） | 中~高（TCC 三接口、Saga 补偿、消息表） |
| 理论定位 | CP 倾向：故障时宁可阻塞 | AP 倾向：故障时保可用，事后收敛 |

BASE 与 CAP 的完整推演见 [CAP 与一致性模型专题](cap-and-consistency-models.md)。这里只强调一个面试立场：**「最终一致」不是「不一致」的遮羞布——它把一致性责任从基础设施转移给了业务代码（幂等、补偿、对账），代价必须有人显式承担**。

---

## 2. 2PC 与 XA：教科书答案及其三个致命伤

### 2.1 协议机制：prepare 投票 + commit 执行

**结论**：2PC（Two-Phase Commit）引入一个**协调者（TM，Transaction Manager）**，把提交拆成两阶段：第一阶段让所有**参与者（RM，Resource Manager）**执行到「可提交」状态并投票；第二阶段根据投票结果统一下发 commit 或 rollback。XA 是 X/Open 组织定义的 TM↔RM 接口规范，MySQL/Oracle/PostgreSQL 都实现了 RM 侧。

```mermaid
sequenceDiagram
    participant TM as 协调者 TM
    participant R1 as RM1（订单库）
    participant R2 as RM2（库存库）
    rect rgb(235, 245, 255)
    Note over TM,R2: 阶段一：prepare（投票）
    TM->>R1: XA END + XA PREPARE
    TM->>R2: XA END + XA PREPARE
    R1-->>TM: OK（已持久化 redo/undo，承诺可提交）
    R2-->>TM: OK
    end
    rect rgb(235, 255, 235)
    Note over TM,R2: 阶段二：commit（执行）
    TM->>TM: 写全局提交决议（持久化）
    TM->>R1: XA COMMIT
    TM->>R2: XA COMMIT
    R1-->>TM: done
    R2-->>TM: done
    end
```

关键语义：**prepare 成功 = 参与者做出了不可反悔的承诺**——数据已持久化、锁已持有，无论之后发生什么（包括自己崩溃重启），都必须能在收到决议后完成提交。这是 2PC 正确性的根基，也是它一切代价的来源。

### 2.2 三个致命伤

| 致命伤 | 机制 | 后果 |
| --- | --- | --- |
| 同步阻塞 | prepare 后到 commit 前，参与者的行锁/资源一直持有，且必须等待协调者指令 | 锁窗口 = 两阶段网络往返 + 协调者决策时间；任一参与者慢，全体跟着等 |
| 协调者单点 | 决议只存在协调者处 | 协调者在「发出部分 commit」后崩溃：收到 commit 的已提交，没收到的卡在 PREPARED 持锁等待——**数据不一致 + 资源悬挂** |
| 二阶段部分失败 | commit 指令下发后网络分区/参与者宕机 | 部分提交部分未提交；协议本身没有「重新投票」机制，只能靠协调者重试 + 参与者恢复后补提交 |

**协调者挂了怎么办（高频追问的完整推演）**：

- 挂在阶段一之前/之中：参与者超时后**单方面回滚**是安全的（还没人承诺提交）。
- 挂在「全局决议已写、部分 commit 已发」之后：新协调者（或恢复后的原协调者）读决议日志，对未完成的参与者**重发 commit**；参与者重启后通过 `XA RECOVER` 找出 PREPARED 事务等待决议。所以工程上 2PC 的协调者必须**决议持久化 + 高可用部署**，参与者必须支持崩溃恢复后重新挂载 PREPARED 事务。
- 参与者超时策略的保守性：进入 PREPARED 后，参与者**不能**因超时而自行回滚（可能别人已提交），只能阻塞等待——这就是「2PC 是阻塞协议」的准确含义。协调者的高可用本质是共识问题，见 [共识与 Raft 专题](consensus-and-raft.md)。

### 2.3 MySQL 8.0 XA：语法与状态机

MySQL 里「外部 XA」的角色分工：**客户端程序是 TM，MySQL Server 是 RM**（Server 内部 binlog 与 InnoDB 之间还有一层「内部 XA」，那是另一回事）。官方语法（MySQL 8.0 Reference Manual · XA Statements）：

```sql
XA {START|BEGIN} xid [JOIN|RESUME]
XA END xid [SUSPEND [FOR MIGRATE]]
XA PREPARE xid
XA COMMIT xid [ONE PHASE]
XA ROLLBACK xid
XA RECOVER [CONVERT XID]

-- xid: gtrid [, bqual [, formatID]]
-- gtrid/bqual 为字符串字面量，各最长 64 字节（不是字符）；bqual 默认 ''，formatID 默认 1
```

一个跨两个库（两条连接）的最小示例（**语法来自官方文档，本文未实际执行**）：

```sql
-- 连接 1（订单库）：分支 1
XA START 'order-20261130-001', 'branch-order';
INSERT INTO orders(id, amount) VALUES (1001, 99.00);
XA END 'order-20261130-001', 'branch-order';
XA PREPARE 'order-20261130-001', 'branch-order';   -- 进入 PREPARED，锁持有，承诺可提交

-- 连接 2（库存库）：分支 2
XA START 'order-20261130-001', 'branch-stock';
UPDATE stock SET count = count - 1 WHERE sku = 'A';
XA END 'order-20261130-001', 'branch-stock';
XA PREPARE 'order-20261130-001', 'branch-stock';

-- TM 确认两个分支都 PREPARE 成功后，逐个下发二阶段：
XA COMMIT 'order-20261130-001', 'branch-order';
XA COMMIT 'order-20261130-001', 'branch-stock';

-- 崩溃恢复：重启后找出所有悬挂的 PREPARED 事务（需要 XA_RECOVER_ADMIN 权限）
XA RECOVER CONVERT XID;
-- 返回 formatID / gtrid_length / bqual_length / data 四列，data 是 gtrid+bqual 拼接
-- TM 按决议对每个 xid 补发 XA COMMIT 或 XA ROLLBACK
```

状态机要点：`XA START` → ACTIVE → `XA END` → IDLE → `XA PREPARE` → PREPARED → `XA COMMIT/ROLLBACK` 终结；IDLE 状态可直接 `XA COMMIT ... ONE PHASE` 跳过 prepare（单分支优化，退化为 1PC）。**PREPARED 状态是持久的**：官方文档明确「an XA transaction in PREPARED state is now persistent until an explicit XA COMMIT or XA ROLLBACK statement is issued」——崩溃重启后事务仍在，这正是 `XA RECOVER` 存在的原因。

### 2.4 边界与代价：官方限制清单（MySQL 8.0）

以下均核实自 MySQL 8.0 Reference Manual「Restrictions on XA Transactions」：

| 限制 | 官方口径 | 工程含义 |
| --- | --- | --- |
| 存储引擎 | 「XA transaction support is limited to the InnoDB storage engine」 | MyISAM 等直接出局 |
| JOIN/RESUME/SUSPEND | 「recognized but have no effect」 | 语法认、语义无，别指望事务迁移 |
| bqual 唯一性 | 同一全局事务内各分支 bqual 必须不同，「a limitation of the current MySQL XA implementation. It is not part of the XA specification」 | MySQL 私有约束，跨库 TM 生成 xid 时要遵守 |
| binlog 两段式 | XA 事务写 binlog 分两段：到 PREPARE 为止一段（`XA_prepare_log_event`，独立 GTID），COMMIT/ROLLBACK 另一段（第二个 GTID）；两段**可能交错、甚至落在不同 binlog 文件** | 下游 CDC/订阅工具必须能处理两段式 XA 事件 |
| 复制过滤器 | XA 与 replication filters / binlog filters 组合**不支持**；被过滤成空的 XA 事务会让 replica 停止（`ER_XA_REPLICATION_FILTERS`） | 用了 XA 就别配库表级复制过滤 |
| 语句复制 | XA 对 SBR 是 unsafe：两个 XA 事务在源端并行提交、在副本上以相反顺序 prepare 时可能死锁；`binlog_format=ROW/MIXED` 时 DML 按行记录，无此问题 | XA 场景强制 ROW 格式 |
| 崩溃恢复窗口（**版本分水岭**） | **8.0.30 之前**：在 `XA PREPARE`/`XA COMMIT`/`XA ROLLBACK`/`XA COMMIT ... ONE PHASE` **执行中途**意外宕机，Server 与 binlog 可能不一致（binlog 多出或缺少事务、GTID_EXECUTED 失真）；**8.0.30 起**修复：XA PREPARE 实现为两阶段操作，保证状态先在本节点一致且持久再广播 | 8.0.30 前的版本，XA + 复制的崩溃一致性有已知窗口；另有一个已知问题：同一 XID 顺序复用且在 `XA COMMIT ... ONE PHASE` 中途断裂时仍可能失同步 |
| 副本上的可见性 | PREPARED 后事务从 applier 线程 detach，任何线程都可提交/回滚；Performance Schema 里状态可能失真 | 排查悬挂事务用 `XA RECOVER`，别信 P_S 事务表 |

**性能代价**（定性，官方未给量化数字）：prepare 强制在提交前多一个持久化点与一轮网络往返；锁持有时间从「本地事务执行期」拉长到「两阶段全程」；分支越多，木桶效应越明显。这就是「XA 性能差」的机制来源，而不是玄学。

### 2.5 3PC：超时改进为什么救不了分区

**结论**：3PC 在 2PC 前插入 CanCommit 阶段，并给**双方**都加超时，试图解决「协调者单点导致的无限阻塞」：

| 阶段 | 动作 | 超时策略 |
| --- | --- | --- |
| CanCommit | 协调者问「你能提交吗」，参与者评估（不执行、不持锁） | 参与者超时 → 拒绝；协调者超时 → 中断 |
| PreCommit | 全票通过 → 下发预提交（执行事务、写 undo/redo、持锁）；有拒绝 → 中断 | 参与者超时 → 中断 |
| DoCommit | 下发正式提交 | **参与者超时未收到指令 → 自行提交**（这是与 2PC 的本质区别） |

改进点：CanCommit 不持锁，把「不可反悔承诺」推迟到 PreCommit，缩小了阻塞窗口；DoCommit 阶段参与者超时默认提交，协调者挂了也不至于全体卡死。

**为什么工业界仍然少用**：DoCommit 的「超时默认提交」在网络分区下是错的——协调者实际发出的是 **abort**（比如某参与者 PreCommit 后失联），但指令被分区吞掉，其余参与者超时后**自行 commit**，于是「一部分提交、一部分回滚」，不一致照样发生。3PC 只是把不一致的概率从「协调者崩溃」挪到了「网络分区 + 超时误判」，还多了一轮网络往返。**要真正解决协调者单点，需要的是共识协议（Raft/Paxos）而不是更多阶段**——这也是 Seata 2.x 给 TC 引入 Raft 存储模式的思路（7.7）。

**追问：为什么互联网少用 XA？** 标准答案四连：① 同步阻塞 + 锁窗口长，吞吐撑不住高并发；② 协调者单点与二阶段部分失败需要额外工程兜底；③ 跨服务场景里 RM 不一定是数据库（缓存、外部接口根本无法 prepare）；④ 多数业务能接受秒级最终一致，没必要为强一致付这个价。XA 的合理位置：单应用多库、低并发、强一致刚需（传统金融核心、部分政务系统），以及 Seata XA 模式这类「把 XA 管起来」的框架化用法。

---

## 3. TCC：资源预留与三大坑

### 3.1 职责划分：Try 预留，而不是直接扣减

**结论**：TCC（Try-Confirm-Cancel）把一个业务操作拆成三个接口，**核心思想是「先预留、后生效」**——Try 阶段冻结资源而非直接扣减，把「可反悔」的窗口留到二阶段：

| 阶段 | 职责 | 扣减 100 元的例子 | 幂等要求 |
| --- | --- | --- | --- |
| Try | 检查 + **预留**资源（业务层锁定） | `balance` 不动，`frozen_amount += 100`，校验 `balance - frozen_amount >= 100` | 必须（网络重试） |
| Confirm | 真正生效，**只使用 Try 预留的资源** | `balance -= 100; frozen_amount -= 100` | 必须（TC 会重试） |
| Cancel | 释放预留 | `frozen_amount -= 100` | 必须（TC 会重试） |

```mermaid
sequenceDiagram
    participant TM as 事务发起方（TM）
    participant A as 账户服务
    participant B as 积分服务
    TM->>A: Try：冻结 100 元
    TM->>B: Try：预增积分（记 pending）
    alt 全部 Try 成功
        TM->>A: Confirm：真扣 100
        TM->>B: Confirm：积分生效
    else 任一 Try 失败/超时
        TM->>A: Cancel：解冻 100
        TM->>B: Cancel：撤销 pending
    end
```

与 2PC 的本质区别：**锁定粒度从数据库行锁上移到业务字段**（frozen_amount），Try 结束即提交本地事务、释放数据库锁与连接——锁窗口由业务控制，吞吐远高于 XA。代价是这一切都要业务自己写。

### 3.2 坑一：空回滚（Try 未到，Cancel 先到）

**场景**：Try 请求因网络拥堵/服务宕机**根本没执行**，TM 等不到响应判定失败，发起 Cancel——Cancel 到达时没有任何预留可释放。若 Cancel 直接执行 `frozen_amount -= 100`，会把别人的冻结额减掉，甚至减成负数。

```mermaid
sequenceDiagram
    participant TM
    participant A as 账户服务
    TM->>A: Try（网络丢失，未执行）
    Note over TM: 超时，判定全局回滚
    TM->>A: Cancel 到达
    Note over A: 没有 Try 记录！直接减 frozen 就是事故
    A-->>TM: 空回滚：识别「无 Try」，直接返回成功
```

**解决**：Cancel 先查**事务控制表**（按 xid + branchId），无 Try 记录 → 判定空回滚，**插入一条「已 Cancel」记录后返回成功**（插入是为了防悬挂，见 3.3）。

### 3.3 坑二：悬挂（Cancel 比 Try 先到，Try 随后才到）

**场景**：空回滚之后，那个「迟到」的 Try 终于到达并执行了预留——但全局事务早已结束，这份预留**永远没人来 Confirm/Cancel**，资源被永久冻结。

```mermaid
sequenceDiagram
    participant TM
    participant A as 账户服务
    TM->>A: Cancel（先到，空回滚，留下 Cancel 记录）
    TM--xA: Try（网络恢复后迟到）
    A->>A: 查控制表：已有 Cancel 记录
    A-->>TM: 拒绝执行 Try，直接返回失败
    Note over A: 若不做此检查 → 预留悬挂，资源永久冻结
```

**解决**：Try 执行前查控制表，**发现已有 Cancel 记录则拒绝执行**。空回滚时插入 Cancel 记录，正是给这一步留的「占位符」——两个坑必须一起解。

### 3.4 坑三：幂等（Confirm/Cancel 被重试）

**场景**：TC/TM 对二阶段是**无限重试直到成功**的（网络抖动、服务重启都会触发重复投递），Confirm 执行两次就是扣两次钱。

**解决**：三个接口全部按 xid + branchId 做状态机幂等。事务控制表的最小设计（示意 DDL，未实际执行）：

```sql
CREATE TABLE tcc_transaction_log (
    id           BIGINT PRIMARY KEY AUTO_INCREMENT,
    xid          VARCHAR(128) NOT NULL,          -- 全局事务 ID
    branch_id    BIGINT       NOT NULL,          -- 分支 ID
    action_name  VARCHAR(64)  NOT NULL,          -- 业务动作名
    status       TINYINT      NOT NULL,          -- 1=TRIED 2=CONFIRMED 3=CANCELLED
    gmt_create   DATETIME     NOT NULL,
    gmt_modified DATETIME     NOT NULL,
    UNIQUE KEY uk_xid_branch (xid, branch_id)    -- 唯一键是幂等的物理基础
);
```

三个接口的状态机逻辑（伪代码，标注：**未编译运行**）：

```text
Try:
  INSERT (xid, branch, TRIED)          -- 唯一键冲突 → 已 Try 过，幂等返回
  若冲突且已有记录 status=CANCELLED → 悬挂，拒绝执行
  执行资源预留（与插入控制表同一本地事务）

Confirm:
  SELECT status FOR UPDATE
  status=CONFIRMED → 幂等返回成功
  status=CANCELLED → 异常！人工介入（正常流程不该出现）
  status=TRIED → 执行扣减，UPDATE status=CONFIRMED（同一本地事务）

Cancel:
  SELECT status FOR UPDATE
  无记录 → 空回滚：INSERT (xid, branch, CANCELLED)，返回成功
  status=CANCELLED → 幂等返回成功
  status=TRIED → 释放预留，UPDATE status=CANCELLED（同一本地事务）
```

**关键纪律**：控制表写入与业务资源操作**必须在同一个本地事务里**，否则「状态改了资源没动」又是一致性事故。幂等的通用模式（唯一键、状态机、去重表）见 [幂等与去重专题](idempotency-and-dedup.md)。

### 3.5 边界与代价

| 代价 | 说明 |
| --- | --- |
| 业务侵入极高 | 每个参与服务 × 每个操作都要写三个接口 + 控制表；存量系统改造成本大 |
| 资源锁定粒度上移到业务 | 冻结字段、pending 状态都要建模；「预留」语义不是所有业务都有（发短信怎么 Try？） |
| 中间态可见 | Try 后 Confirm 前，冻结额对外可见——本质仍是最终一致，不是强一致 |
| 二阶段只能成功 | Confirm/Cancel 被假定「最终一定能成功」，失败只能重试 + 告警人工，**没有再回滚的回滚** |

**适用场景**：资金、库存这类**天然有「预留」语义、一致性要求高、并发高**的核心链路（账户冻结/解冻、库存预占/释放）。Seata 的 TCC 模式把 TM/TC 的重试与状态管理框架化，业务只写三个接口（2.2.0 起还支持 TCC 三阶段 hook，见 7.7）；但三大坑的防御逻辑仍然要业务自己保证。

**追问：TCC 和 2PC 的关系？** TCC 是「业务层的 2PC」：Try≈prepare（但提交本地事务、释放 DB 锁），Confirm/Cancel≈commit/rollback（但由业务代码实现而非数据库）。它把协议从资源层搬到业务层，换来性能，付出侵入。

---

## 4. Saga：长事务拆分与补偿

### 4.1 机制：正向操作序列 + 失败时反向补偿

**结论**：Saga 把一个长事务拆成 N 个**各自独立提交的本地事务** T1..TN，每个 Ti 配一个补偿操作 Ci；某步失败时，按**逆序**执行已完成步骤的补偿（C(i-1)..C1），把系统拉回业务等价的一致状态。

```mermaid
flowchart LR
    T1["T1 创建订单<br/>（已提交）"] --> T2["T2 扣库存<br/>（已提交）"]
    T2 --> T3["T3 扣款<br/>失败！"]
    T3 --> C2["C2 回补库存"]
    C2 --> C1["C1 取消订单"]
```

两种恢复方向：

| 方向 | 做法 | 适用 |
| --- | --- | --- |
| 反向补偿（backward recovery） | 失败后逆序执行 Ci 撤销 | 主流；要求每个正向操作可补偿 |
| 正向恢复（forward recovery） | 失败后**重试 Ti 直到成功**，继续走完流程 | 业务上「必须成功」的步骤（如已收款必须发货）；要求 Ti 幂等且最终可成功 |

### 4.2 编排式 vs 协同式

| 维度 | 编排式（orchestration） | 协同式（choreography） |
| --- | --- | --- |
| 流程知识在哪 | 中央协调器（状态机）显式定义每一步与补偿 | 无协调器，各服务订阅事件、自行决定下一步 |
| 通信 | 协调器命令式调用各服务 | 服务间事件驱动（MQ） |
| 可见性 | 流程状态集中可查，排查容易 | 流程散落在各服务的事件订阅里，全局视图要靠追踪 |
| 耦合 | 服务依赖协调器，但服务间解耦 | 服务间通过事件契约隐式耦合，易形成循环依赖 |
| 典型实现 | Seata Saga 状态机、Camunda/Temporal 类工作流 | 订单事件 → 库存消费 → 库存事件 → 支付消费 |
| 适用 | 步骤多、分支复杂、需要审计的长流程 | 步骤少（2~4 步）、事件天然存在的简单链路 |

```mermaid
flowchart TB
    subgraph O["编排式"]
        ORC["Saga 协调器<br/>状态机：T1→T2→T3，失败→C2→C1"] --> S1["订单服务"]
        ORC --> S2["库存服务"]
        ORC --> S3["支付服务"]
    end
    subgraph C["协同式"]
        E1["订单服务"] -->|OrderCreated| E2["库存服务"]
        E2 -->|StockDeducted| E3["支付服务"]
        E3 -->|PaymentFailed| E2
        E2 -->|StockReleased| E1
    end
```

### 4.3 边界：缺乏隔离性 → 脏写与丢失更新

**结论**：Saga 的每个 Ti 都是**立即提交的本地事务**，中间态对外完全可见，且没有任何全局锁——这是它与 AT/TCC 最大的语义差距。两类事故：

- **脏写**：Saga A 的 T1 把余额改成 900（已提交），Saga B 此时读到 900 并基于它改成 800；随后 A 失败执行 C1「把余额改回 1000」——**B 的更新被覆盖丢失**。
- **丢失更新**：两个 Saga 并发对同一行做「读-改-写」，后提交者覆盖前者。

对策（按侵入从低到高）：

| 对策 | 机制 | 代价 |
| --- | --- | --- |
| 语义锁（semantic lock） | 业务字段标记「处理中」（如订单状态 PENDING、账户 frozen 标记），其他事务看到标记就拒绝/排队/重试 | 本质是业务层悲观锁，要处理标记泄漏（崩溃后残留） |
| 版本号/乐观锁 | 更新带 `WHERE version = ?`，补偿也校验版本；冲突则重试或走异常分支 | 高冲突行重试风暴 |
| 可交换操作 | 把「set balance=900」改成「balance -= 100」这类可交换更新，补偿做反向增量 | 只适用于增减类语义 |
| 重排流程 | 把易冲突的步骤放到 Saga 末尾（如先扣款后发货），减少中间态暴露窗口 | 业务约束未必允许 |

语义锁与版本号的落地同样依赖幂等设计（补偿可能重试），见 [幂等与去重专题](idempotency-and-dedup.md)。

### 4.4 补偿的幂等与不可逆操作

- **补偿必须幂等**：C1 可能被执行多次（协调器重试），「取消订单」要按状态机判断（已取消 → 直接返回），「回补库存」要按补偿流水去重。
- **补偿必须可交换/防空回滚**：与 TCC 同理——Ti 超时但实际已执行时，协调器可能先发起补偿，迟到的 Ti 又要防悬挂。Saga 框架（如 Seata Saga）不替你解决这些，状态机里要显式建模。
- **不可逆操作怎么办**：发短信、调第三方出款这类操作没有补偿。标准做法是**把不可逆步骤尽量后置**，并在其前面安排「预检/预留」步骤（先冻结额度，最后一步才真正出款）；实在无法预留的（通知类），接受「补偿不了就人工 + 对账」，或改为最大努力通知（第 8 章）。

**适用场景**：跨多服务、步骤多、耗时长（分钟~天级）的业务流程：旅行预订（机票+酒店+租车）、订单履约、跨系统开户。长流程里任何一步都可能人工介入，Saga 的状态机天然支持暂停/续跑。

---

## 5. 本地消息表：最朴素的最终一致性

### 5.1 机制：业务与消息同库同事务

**结论**：本地消息表（transactional outbox）把「写业务 + 记录待发消息」放进**同一个本地事务**，用数据库的原子性消灭 1.2 的窗口 A/C；消息的实际投递交给后台任务，**至少一次投递 + 消费端幂等**消灭窗口 B。

```mermaid
sequenceDiagram
    participant S as 订单服务
    participant DB as 订单库（业务表 + 消息表）
    participant J as 投递任务（定时扫描）
    participant MQ as 消息队列
    participant C as 积分服务（消费端）
    S->>DB: 本地事务：INSERT 订单 + INSERT 消息表(status=NEW)
    DB-->>S: 一起提交（原子）
    loop 定时扫描
        J->>DB: 捞 status=NEW/FAILED 且到期的消息
        J->>MQ: 投递
        MQ-->>J: ack
        J->>DB: UPDATE status=SENT
    end
    MQ->>C: 投递（可能重复）
    C->>C: 幂等消费（业务唯一键去重）
    C-->>MQ: ack
```

注意「UPDATE status=SENT」与「MQ ack」之间仍有崩溃窗口——消息会被重复投递，所以**消费端幂等是方案的组成部分，不是可选项**（去重表/唯一键/状态机见 [幂等与去重专题](idempotency-and-dedup.md)）。

### 5.2 表设计与可运行示例

```sql
CREATE TABLE local_message (
    id             BIGINT PRIMARY KEY AUTO_INCREMENT,
    biz_key        VARCHAR(64)  NOT NULL,           -- 业务唯一键（订单号），消费端幂等依据
    topic          VARCHAR(64)  NOT NULL,
    payload        TEXT         NOT NULL,
    status         TINYINT      NOT NULL DEFAULT 0, -- 0=NEW 1=SENT 2=FAILED
    retry_count    INT          NOT NULL DEFAULT 0,
    next_retry_at  DATETIME     NOT NULL,           -- 退避重试的到期时间
    gmt_create     DATETIME     NOT NULL,
    KEY idx_status_retry (status, next_retry_at)    -- 扫描走索引，别全表扫
);
```

Spring Boot 3.x + `TransactionTemplate` 的写法（**伪代码级示例，未编译运行**；`TransactionTemplate` 与声明式事务共用基础设施，见 [Spring 事务详解 §2.4](../backend/java/spring/transaction.md)）：

```java
@Service
@RequiredArgsConstructor
public class OrderService {
    private final TransactionTemplate txTemplate;
    private final OrderMapper orderMapper;
    private final LocalMessageMapper messageMapper;

    public void placeOrder(Order order) {
        txTemplate.executeWithoutResult(status -> {
            orderMapper.insert(order);                       // 业务写
            messageMapper.insert(LocalMessage.builder()      // 消息记录，同库同事务
                .bizKey(order.getOrderNo())
                .topic("order-created")
                .payload(toJson(order))
                .status(0)
                .nextRetryAt(LocalDateTime.now())
                .build());
        });
        // 事务提交后消息必然已落库；投递由独立任务负责，主流程不碰 MQ
    }
}

@Component
@RequiredArgsConstructor
public class MessageRelayJob {
    private final LocalMessageMapper messageMapper;
    private final MqProducer producer;

    @Scheduled(fixedDelay = 1000)
    public void relay() {
        // 多实例部署时防重复捞取：SELECT ... FOR UPDATE SKIP LOCKED（MySQL 8.0 支持）
        // 或用分布式锁保证单实例执行，见 distributed-locks.md
        List<LocalMessage> batch = messageMapper.pickDue(200);
        for (LocalMessage m : batch) {
            try {
                producer.send(m.getTopic(), m.getBizKey(), m.getPayload());
                messageMapper.markSent(m.getId());
            } catch (Exception e) {
                // 指数退避：next_retry_at = now + min(2^retry_count, 上限)
                messageMapper.markRetry(m.getId());
            }
        }
    }
}
```

两个工程细节：

- **投递成功后改状态失败** → 消息重复投递，消费端幂等兜住；反过来「先改状态再投递」则是丢消息，顺序不能反。
- **多实例竞争**：`FOR UPDATE SKIP LOCKED` 让多个投递实例各捞各的批次互不阻塞；或者用分布式锁收敛为单活投递（[分布式锁专题](distributed-locks.md)）。消息表主键/业务键的全局唯一性设计见 [分布式 ID 生成专题](distributed-id-generation.md)。

### 5.3 边界与代价

| 代价 | 说明 | 缓解 |
| --- | --- | --- |
| 时效性 | 消息延迟 = 扫描间隔 + 投递耗时，秒级起步 | 缩短间隔 / 提交后触发一次即时投递（仍保留扫描兜底） |
| 耦合 | 消息表压在业务库里，业务库 schema 多一张「基础设施表」 | 独立消息库 + 同事务写不了 → 只能同库；接受它 |
| 扫表压力 | 高频扫描 + 消息堆积时索引膨胀 | status+next_retry_at 联合索引；SENT 消息定期归档删除 |
| 消费端责任 | 幂等、乱序、重试全在消费端 | 幂等三板斧；乱序用业务版本号/状态机拒绝旧事件（顺序语义见 [时钟与顺序专题](clocks-and-ordering.md)） |

**与 afterCommit 的关系**：Spring 的 `afterCommit`/`@TransactionalEventListener(AFTER_COMMIT)` 也能「提交后再发消息」，但**提交成功与发送之间进程崩溃，消息就丢了**（[Spring 事务详解 §7.3](../backend/java/spring/transaction.md) 已论证）。本地消息表把这个窗口也关掉了——消息在提交前就已持久化。强可靠链路选消息表，弱可靠通知选 afterCommit。

**变体：CDC 投递**。用 Debezium 等工具订阅消息表（或业务表）的 binlog 直接投 MQ，业务库零扫描压力、延迟更低；代价是引入 CDC 组件与两段式 XA binlog 等边界（2.4）。Kafka 侧的 outbox 实践见 [Kafka 总结 §5.6/§7.6](../kafka/summary.md)。

---

## 6. 事务消息（RocketMQ 5.x）：half 消息与回查

### 6.1 机制：half → 本地事务 → commit/rollback → 回查

**结论**：RocketMQ 事务消息 = **本地消息表的「中间件化」**：把「消息先持久化但不可见」做进 broker（half 消息），把「扫描兜底」做进 broker 的回查线程，业务只需提供「执行本地事务」和「回查时报告事务状态」两个回调。它保证的是**「本地事务结果」与「消息最终可见性」的一致**，不保证消费端执行结果。

```mermaid
sequenceDiagram
    participant P as Producer
    participant B as Broker
    participant DB as 业务库
    participant C as Consumer
    P->>B: ① 发送 half 消息（TRAN_MSG=true）
    B->>B: 写入 RMQ_SYS_TRANS_HALF_TOPIC（对消费者不可见）
    B-->>P: half 发送成功
    P->>DB: ② 执行本地事务（写订单）
    alt 本地事务成功
        P->>B: ③ Commit
        B->>B: 还原真实 topic/queue，写 op 消息标记 half 已处理
        B->>C: 消息可见，投递
    else 本地事务失败
        P->>B: ③ Rollback
        B->>B: 写 op 消息标记 half 已处理（不再投递）
    else 二次确认丢失 / Producer 崩溃 / 返回 UNKNOWN
        B->>B: ④ 回查线程超时后发现 half 无 op 标记
        B->>P: CHECK_TRANSACTION_STATE（发给同 producer group 的任一实例）
        P->>DB: ⑤ 按业务键查本地事务真实状态
        P-->>B: ⑥ Commit / Rollback / UNKNOWN（继续等下轮回查）
    end
```

### 6.2 源码机制：half/op 双 topic 与回查线程（5.3.1 核实）

**half 消息的存储**：`SendMessageProcessor#sendMessage` 检测消息属性 `MessageConst.PROPERTY_TRANSACTION_PREPARED`（字面值 `TRAN_MSG`）为 true 时，不走普通 `putMessage`，改走 `TransactionalMessageService#prepareMessage / asyncPrepareMessage`——把真实 topic/queue 存进属性（`PROPERTY_REAL_TOPIC` 等），消息本体改写进系统 topic `RMQ_SYS_TRANS_HALF_TOPIC`（常量在 `TopicValidator`），因此消费者永远看不到它。**批量发送路径 `sendBatchMessage` 没有事务分支——事务消息不支持批量**。

**二阶段与 op 消息**：Commit 时 broker 从 half 消息还原真实 topic/queue 重新写入（消息可见），Rollback 时不还原；两种结果都向 `RMQ_SYS_TRANS_OP_HALF_TOPIC`（op topic，由 `TransactionalMessageUtil#buildOpTopic` 构造）写一条 op 消息，body 是**已处理 half 消息的 queueOffset 列表**（tag 为 `REMOVE_TAG`）。op 消息就是「half 已处理」的标记。

**回查线程**（锚点 `TransactionalMessageCheckService`：4.9.x 与 5.x 均位于 `org.apache.rocketmq.broker.transaction` 包；`.transaction.queue` 包放的是 `TransactionalMessageServiceImpl`、`TransactionalMessageBridge` 等实现类）：

```java
// TransactionalMessageCheckService extends ServiceThread（rocketmq-all-5.3.1）
public void run() {
    while (!this.isStopped()) {
        long checkInterval = brokerController.getBrokerConfig().getTransactionCheckInterval();
        this.waitForRunning(checkInterval);
    }
}
protected void onWaitEnd() {
    long timeout = brokerController.getBrokerConfig().getTransactionTimeOut();
    int checkMax = brokerController.getBrokerConfig().getTransactionCheckMax();
    this.brokerController.getTransactionalMessageService()
        .check(timeout, checkMax, this.brokerController.getTransactionalMessageCheckListener());
}
```

`TransactionalMessageServiceImpl#check` 的核心逻辑（源码核实）：

1. 遍历 half topic 的每个 queue，拉取配对 op queue 的消息，构建 `removeMap`（halfOffset → 已处理）；
2. 从 half 队列游标向前扫描：offset 在 removeMap 里 → 已 commit/rollback，跳过并推进游标；
3. 不在 removeMap 且超过免疫期（`transactionTimeOut`，或消息自带的 `PROPERTY_CHECK_IMMUNITY_TIME_IN_SECONDS`）→ 需要回查；
4. 回查前先 `putBackHalfMsgQueue`：**把 half 消息重新写回 half 队列**（获得新 offset，旧 offset 由 op 标记），再 `listener.resolveHalfMsg` 向 producer 发起回查——所以每回查一次，half 消息就「滚动」一次；
5. 回查次数记在消息属性 `PROPERTY_TRANSACTION_CHECK_TIMES`（**不是 reconsumeTimes**），`needDiscard` 判断 `checkTime >= transactionCheckMax`；另有 `needSkip`：消息年龄超过 commitlog 保留时长（`fileReservedTime`）也放弃；
6. 超限走 `listener.resolveDiscardMsg`——默认实现 `DefaultTransactionalMessageCheckListener#resolveDiscardMsg` 把消息**转存到系统 topic `TRANS_CHECK_MAXTIME_TOPIC`**（日志原话："discard it by moving it to system topic"），不再投递到业务 topic，等效丢弃/回滚，但消息本体保留可供人工排查。

**关键参数默认值**（`BrokerConfig`，rocketmq-all-5.3.1 源码核实）：

| 参数 | 代码默认值 | 语义 |
| --- | --- | --- |
| `transactionTimeOut` | 6000ms（6s） | half 消息的**首次回查免疫期**：存满这么久才允许被回查 |
| `transactionCheckInterval` | 30000ms（30s） | 回查线程扫描间隔 |
| `transactionCheckMax` | 15 | 最大回查次数，超过即 discard（注释原话："if exceed this value, this message will be discarded"） |
| `rejectTransactionMessage` | false | broker 级拒绝事务消息开关 |

> 口径差异说明：RocketMQ 官方 5.x 文档「参数约束」页写的是「回查间隔默认 60 秒、半消息最大超时 4 小时后强制回滚」，与开源代码默认值（30s、按 fileReservedTime 跳过）不一致——文档页描述偏云服务口径，**开源部署以 BrokerConfig 代码默认值为准**。面试引用数字时注明出处。

### 6.3 客户端写法（RocketMQ 5.x API）

5.x 客户端用 `ProducerBuilder` + `setTransactionChecker`（**示例未编译运行**；topic 必须声明为事务类型：`mqadmin updateTopic ... -a +message.type=TRANSACTION`，NORMAL topic 会拒收事务消息）：

```java
ClientServiceProvider provider = ClientServiceProvider.loadService();
Producer producer = provider.newProducerBuilder()
    .setClientConfiguration(config)
    .setTopics("order-created")
    .setTransactionChecker(messageView -> {
        // 回查回调：必须查业务库的真实状态，不能依赖内存变量（进程可能已重启）
        String orderNo = messageView.getProperties().get("orderNo");
        Order order = orderMapper.findByOrderNo(orderNo);
        if (order == null) {
            // 本地事务还在执行中或已回滚：执行中返回 UNKNOWN 等下轮，已回滚返回 ROLLBACK
            return TransactionResolution.UNKNOWN;
        }
        return order.isPaid() ? TransactionResolution.COMMIT : TransactionResolution.ROLLBACK;
    })
    .build();

Message message = provider.newMessageBuilder()
    .setTopic("order-created")
    .addProperty("orderNo", orderNo)
    .setBody(payload)
    .build();
// beginTransaction → send → 执行本地事务 → commit/rollback
Transaction transaction = producer.beginTransaction();
transaction.send(message);
try {
    orderService.createOrderLocally(order);   // 本地事务
    transaction.commit();
} catch (Exception e) {
    transaction.rollback();
}
```

官方文档特别强调的回查纪律：**本地事务还在执行中时，回查必须返回 UNKNOWN**，不能草率 Commit/Rollback；若大量事务长期 UNKNOWN，回查会拖慢整体处理——要么调大首次回查免疫期，要么让程序能准确识别「进行中」状态。

### 6.4 边界与代价

- **只保证生产侧一致**：消息可见 ≠ 消费成功。消费端失败靠 RocketMQ 消费重试 + 死信队列，业务幂等仍是必需品（[幂等与去重专题](idempotency-and-dedup.md)）。
- **不保证顺序**：事务消息与普通消息一样不承诺全局/分区顺序；回查还会让 half 消息「滚动」重写，依赖顺序的业务要自己按业务版本处理。
- **不支持批量、不支持延迟**（5.x 事务消息与定时消息是两种消息类型，不能叠加）。
- **回查依赖 producer group 存活**：回查发给同 group 的任一实例，group 全灭则只能等 discard；回查逻辑必须无状态（查库）。
- **中间态可见性**：half 期间下游看不到消息，最终一致窗口 = 本地事务时长 + 回查间隔（异常时最长 15 轮）。

### 6.5 与 Kafka 事务的本质区别（高频对比）

| 维度 | RocketMQ 事务消息 | Kafka 事务 |
| --- | --- | --- |
| 解决的问题 | **业务本地事务**与消息可见性的一致 | **Kafka 内部**跨分区原子写 + 消费位点原子提交 |
| 与业务 DB 的关系 | 通过回查绑定本地事务状态 | **完全不感知业务 DB**；DB 写入不在事务边界内 |
| 二阶段形态 | half 消息 + commit/rollback + 回查 | TransactionCoordinator + PREPARE/COMMIT marker + LSO |
| 消费端语义 | 普通消费 + 重试，幂等自理 | `read_committed` 隔离级别过滤未提交数据 |
| 典型场景 | 下单成功后必发积分消息（DB→MQ） | consume-transform-produce 流处理（Kafka→Kafka） |
| 兜底机制 | broker 回查（最多 15 次） | 事务超时 coordinator 主动 abort |

一句话：**RocketMQ 事务消息是「DB 与 MQ 之间」的桥梁，Kafka 事务是「Kafka 自己内部」的原子性**。DB→Kafka 的可靠投递 Kafka 给不了现成答案，要靠本地消息表/outbox + CDC。Kafka 事务的 PID/epoch、LSO、KIP-890 等机制细节见 [Kafka Exactly-Once 专题](../kafka/exactly-once-and-transactions.md) 与 [Kafka 总结 §7](../kafka/summary.md)，此处不复述。

---

## 7. Seata 2.x：AT 模式全流程与另外三种模式

### 7.1 角色与入口：TM / RM / TC

**结论**：Seata 是「一站式」分布式事务框架，三个角色：**TM**（事务管理器，定义全局事务边界，发起 begin/commit/rollback）、**RM**（资源管理器，管理分支事务，向 TC 注册与上报）、**TC**（事务协调器，独立部署的 seata-server，维护全局/分支会话与全局锁，驱动二阶段）。AT 模式的核心交换是：**一阶段就提交本地事务（释放 DB 锁与连接），把「可回滚」的责任交给 undo_log + 全局锁**。

入口锚点（**2.x 版本归属，高频易错点**）：

- 1.x：`io.seata.spring.annotation.GlobalTransactionalInterceptor#invoke`；2.0.0 仍沿用此结构（包名 `io.seata`，Spring 侧经 `AspectTransactionalInterceptor` 织入）。
- **2.1.0 起：包名整体迁到 `org.apache.seata`，核心处理变为 `org.apache.seata.integration.tx.api.interceptor.handler.GlobalTransactionalInterceptorHandler`**（位于 `integration-tx-api` 模块），Spring 侧由 `GlobalTransactionScanner`（`spring/seata-spring` 模块）织入。注意区分：2.0.0 的 PR #5165 只是引入 `integration-tx-api` 模块与 TCC API 接入的结构性重构，**拦截器类名切换发生在 2.1.0**。网上大量文章仍写 1.x 类名，引用时注意版本。

```java
// GlobalTransactionalInterceptorHandler#doInvoke（2.1.0+ 源码，简化）
if (globalTransactionalAnnotation != null || this.aspectTransactional != null) {
    return handleGlobalTransaction(invocation, transactional);   // @GlobalTransactional
} else if (globalLockAnnotation != null) {
    return handleGlobalLock(invocation, globalLockAnnotation);   // @GlobalLock
}
return invocation.proceed();
```

`handleGlobalTransaction` 委托 `TransactionalTemplate#execute`：begin 拿 XID → 执行业务（XID 随 RPC 传播到下游，下游 RM 自动注册分支）→ 正常则全局 commit，异常按 `rollbackFor` 规则全局 rollback。它还内置**降级开关**：`client.degradeCheck` 开启后周期性向 TC 发起探测事务（begin+commit 一个名为 "degradeCheck" 的全局事务），连续失败达到阈值自动降级为本地事务、恢复后自动升回——这是框架级的熔断思路（[限流与熔断专题](rate-limiting-and-circuit-breaking.md)）。XID 的全链路透视与排查见 [分布式追踪专题](distributed-tracing.md)。

### 7.2 AT 全流程（mermaid + 源码锚点）

```mermaid
sequenceDiagram
    participant TM as TM（@GlobalTransactional）
    participant TC as TC（seata-server）
    participant RM as RM（DataSourceProxy/ConnectionProxy）
    participant DB as 业务库
    TM->>TC: begin → 返回 XID
    TM->>RM: 业务 SQL（XID 已绑到 RootContext）
    RM->>DB: 解析 SQL → 查前镜像（before image）
    RM->>DB: 执行业务 SQL
    RM->>DB: 查后镜像（after image）→ 生成 undo_log
    RM->>TC: register：注册分支 + 申请全局锁（lockKeys=表名:主键）
    TC-->>RM: branchId（全局锁冲突则重试/失败）
    RM->>DB: 本地事务提交：业务数据 + undo_log 一起提交，释放本地锁
    RM->>TC: 上报分支状态
    alt 全局提交
        TM->>TC: commit
        TC->>RM: 分支提交（异步）
        RM->>DB: 删除 undo_log（批量、异步，极快）
        TC->>TC: 释放全局锁
    else 全局回滚
        TM->>TC: rollback
        TC->>RM: 分支回滚
        RM->>DB: 开本地事务：按 xid+branchId 查 undo_log（FOR UPDATE）
        RM->>RM: 校验：后镜像 vs 当前数据（脏写检测）
        RM->>DB: 用前镜像反向补偿 → 删 undo_log → 提交
        TC->>TC: 释放全局锁
    end
```

一阶段提交的关键源码（`ConnectionProxy`，`org.apache.seata.rm.datasource`，2.x 分支核实）：

```java
// ConnectionProxy#doCommit：三分支路由
private void doCommit() throws SQLException {
    if (context.inGlobalTransaction()) {
        processGlobalTransactionCommit();        // AT 全局事务内
    } else if (context.isGlobalLockRequire()) {
        processLocalCommitWithGlobalLocks();     // @GlobalLock：只查全局锁，不开全局事务
    } else {
        targetConnection.commit();               // 普通本地事务
    }
}

// ConnectionProxy#processGlobalTransactionCommit：顺序是 register → flush undo → 本地 commit
private void processGlobalTransactionCommit() throws SQLException {
    try {
        register();                              // 向 TC 注册分支 + 拿全局锁
    } catch (TransactionException e) {
        recognizeLockKeyConflictException(e, context.buildLockKeys());  // 锁冲突 → LockConflictException
    }
    try {
        UndoLogManagerFactory.getUndoLogManager(this.getDbType()).flushUndoLogs(this);
        targetConnection.commit();               // 业务数据 + undo_log 同一本地事务提交
    } catch (Throwable ex) {
        report(false);                           // 上报 PhaseOne_Failed
        throw new SQLException(ex);
    }
    if (IS_REPORT_SUCCESS_ENABLE) {
        report(true);                            // 成功上报受 client.reportSuccessEnable 开关控制
    }
    context.reset();
}

// ConnectionProxy#register：没有 undo_log 或 lockKey 就不注册（纯读分支不占全局锁）
private void register() throws TransactionException {
    if (!context.hasUndoLog() || !context.hasLockKey()) { return; }
    Long branchId = DefaultResourceManager.get().branchRegister(
        BranchType.AT, getDataSourceProxy().getResourceId(), null,
        context.getXid(), context.getApplicationData(), context.buildLockKeys());
    context.setBranchId(branchId);
}
```

`register()` 抛出的 `LockKeyConflict` 由外层 `LockRetryPolicy` 按 `lockRetryInterval/lockRetryTimes` 重试，超限则回滚本地事务——对应官方文档「拿全局锁的尝试被限制在一定范围内，超出范围将放弃，并回滚本地事务，释放本地锁」。

**undo_log 的生成与回滚**（`AbstractUndoLogManager`，`org.apache.seata.rm.datasource.undo`，2.x 分支核实）：

- `flushUndoLogs`：把 `BranchUndoLog`（xid + branchId + 各 SQL 的前后镜像）经 `UndoLogParser` 序列化、超阈值压缩后 `insertUndoLogWithNormal` 写入 undo_log 表，**与业务数据同一本地事务**。
- `undo`：开本地事务 → `SELECT ... FOR UPDATE` 按 branch_id+xid 查 undo_log → 仅 `log_status=Normal(0)` 可回滚 → 多条 SQLUndoLog **逆序**执行反向补偿 → 删 undo_log → 提交。
- **数据校验（脏写检测）**：回滚前拿 undo_log 的后镜像与当前数据比对，不一致说明数据被全局事务之外的写改过 → 抛 `SQLUndoDirtyException`，分支状态 `BranchRollbackFailed_Unretriable`，错误信息原话要求「please delete the relevant undolog after manually calibrating the data」——**人工介入**。
- **防悬挂的 AT 版本**：回滚时若 undo_log 不存在（分支一阶段还没提交，回滚先到），插入一条 `log_status=GlobalFinished(1)` 的占位记录；迟到的分支提交时 `insertUndoLogWithNormal` 撞唯一键失败，`canUndo` 也只认 Normal——与 TCC 的「空回滚占位防悬挂」同构（3.2/3.3）。

undo_log 表核心列：`branch_id`、`xid`、`context`（序列化器/压缩器元信息）、`rollback_info`（前后镜像）、`log_status`（0=Normal，1=GlobalFinished）；每个业务库都要建这张表。

### 7.3 隔离级别：默认全局读未提交 + SELECT FOR UPDATE 代理

**结论**（官方 AT 文档口径，v2.6）：在数据库本地隔离级别读已提交或以上的基础上，**Seata AT 的默认全局隔离级别是读未提交**——因为一阶段本地事务已提交，其他事务立刻能读到「全局尚未提交」的中间态。需要全局读已提交时，用 `SELECT FOR UPDATE` 代理。

`SelectForUpdateExecutor#doExecute`（2.x 分支核实）的机制：

1. 执行 `SELECT ... FOR UPDATE`（拿到数据库本地锁）；
2. 用选中行的主键构建 lockKeys，调 `ConnectionProxy#checkLock` → TC `lockQuery` **只查询全局锁是否被占，不申请**；
3. 全局锁被其他全局事务持有 → 抛 `LockConflictException` → **回滚到 savepoint 释放本地锁**（autoCommit=true 时先关 autoCommit 以持有本地锁；原本 autoCommit=false 时建 savepoint）→ `LockRetryController#sleep` 退避 → 重试整条查询；
4. 直到全局锁空闲（对方全局事务已结束）才返回——此时读到的必然是已提交数据。

```java
// SelectForUpdateExecutor#doExecute 核心（简化，2.x 源码）
rs = statementCallback.execute(statementProxy.getTargetStatement(), args);
String lockKeys = buildLockKey(buildTableRecords(getTableMeta(), selectPKSQL, paramAppenderList));
if (RootContext.inGlobalTransaction() || RootContext.requireGlobalLock()) {
    statementProxy.getConnectionProxy().checkLock(lockKeys);   // 只查不占
}
// catch LockConflictException: conn.rollback(sp) 释放本地锁 → sleep → while(true) 重试
```

出于性能考虑，**Seata 只代理 FOR UPDATE 的 SELECT，普通 SELECT 一律不代理**——普通读就是读未提交。配套轻量注解 `@GlobalLock`：不开全局事务（省去 begin 的 RPC），只在本地提交前 `checkLock`（`processLocalCommitWithGlobalLocks`），适合「我不想被全局事务的中间态脏写/脏读，但我自己不是全局事务」的旁路写读场景。

### 7.4 边界：全局锁防不住「绕过 Seata 的写」

**结论**：AT 的写隔离承诺有明确边界——**全局锁只约束经过 Seata 代理的全局事务之间的写**。官方文档的「不会发生脏写」结论，前提是 tx1/tx2 都走 Seata。以下写路径不在保护范围内：

| 绕过路径 | 后果 |
| --- | --- |
| 同一应用里用未代理的原始 DataSource 写同一行 | 本地事务直接提交，不查全局锁 |
| 运维/脚本/其他系统直连数据库改数据 | 同上 |
| 本地事务（无 @GlobalTransactional/@GlobalLock）写热点行 | `doCommit` 走 else 分支直接提交 |

这些写发生后，Seata 全局回滚时**后镜像校验失败 → SQLUndoDirtyException → 不可重试，人工校准**。所以 AT 不是「上了框架就绝对不脏写」，而是「脏写会被检测出来并阻断自动回滚，代价是人工」。工程纪律：**凡是可能被全局事务修改的表，所有写路径都必须经过 Seata 代理**（或显式 @GlobalLock），做不到就换 TCC 或接受对账兜底。

其他边界与代价：

- **TC 成为新的依赖与瓶颈**：每个分支注册/上报/锁查询都是 RPC；TC 挂了全局事务无法推进（客户端降级开关可保业务可用，但失去全局一致性）。TC 存储模式 db/redis/raft 与高可用见 7.7。
- **全局锁限制热点行并发**：秒杀热点 SKU 上全局锁串行化，吞吐反而不如业务层预扣（TCC/Redis 预扣 + 异步落库）。
- **SQL 解析限制**：AT 靠解析 SQL 生成镜像，复杂 SQL（部分多表 update、无主键表、某些批量写法）支持有限；前后镜像查询带来额外读放大，undo_log 带来写放大与存储成本。
- **一阶段已提交**：全局回滚是「反向补偿」而非「从未发生」——中间态被读到的历史无法撤销，审计类业务要留意。

### 7.5 排查套路（高级）

1. **全局事务卡住**：查 TC 的 global_table/branch_table/lock_table（db 存储模式）或控制台，看全局状态与持锁分支；常见原因是某分支二阶段回滚一直失败（脏写、本地锁被长事务占住）。
2. **回滚失败 Unretriable**：日志搜 `dirty undo log`，按错误信息里的 xid/branchId 找到 undo_log，人工比对后镜像与当前数据，校准后删除 undo_log 让重试通过。
3. **LockConflictException 频发**：热点行全局锁竞争；调 `lockRetryInterval/lockRetryTimes` 只是缓解，根治要拆热点或换方案。
4. **分支没注册**：确认数据源被 `DataSourceProxy` 代理、XID 是否随 RPC 传到下游（`RootContext` 绑定）、SQL 是否产生了 undo_log（纯读/无主键表不注册）。
5. **全链路定位**：XID 打进日志与 trace（2.0.0 起支持按 XID 追踪事务链路，PR #5600），配合 [分布式追踪专题](distributed-tracing.md) 的方法定位跨服务分支。

### 7.6 TCC / Saga / XA 模式一句话对照

| 模式 | 一句话机制 | 一阶段是否提交本地事务 | 侵入 | 适用 |
| --- | --- | --- | --- | --- |
| AT | 代理数据源，前后镜像 + undo_log，全局锁防脏写，二阶段异步删/反向补偿 | **是**（undo_log 同事务） | 低（注解 + 代理） | 常规微服务、低侵入改造 |
| TCC | 业务写 Try/Confirm/Cancel 三接口，框架管重试与状态 | Try 提交（预留） | 高 | 资金/库存高并发核心链路 |
| Saga | 状态机编排长流程，正向服务 + 补偿服务 | 是 | 中（每步配补偿） | 跨多服务长流程、可人工介入 |
| XA | 框架代理 XA 数据源，TC 当协调者驱动 XA PREPARE/COMMIT | **否**（PREPARED 持锁） | 低 | 强一致刚需、低并发、数据库支持 XA |

Seata XA 模式的价值是把 2.2 的协调者单点工程化（TC 持久化决议 + 恢复重试），但 XA 本身的阻塞与数据库限制（2.4）一个不少。

### 7.7 2.x 版本演进（官方 release notes 核实）

| 版本 | 关键特性（PR 号） | 意义 |
| --- | --- | --- |
| 2.0.0 | **Raft 集群与存储模式**（#5226）；引入 integration-tx-api 模块、TCC 支持 API 接入（#5165）；按 XID 追踪事务链路（#5600）；SQL Server AT 支持 | TC 高可用不再只靠外部 db/redis；集成层结构就位（**注意：包名仍是 `io.seata`，拦截器未换名**） |
| 2.1.0 | **包名迁移到 `org.apache.seata`，核心处理变为 `GlobalTransactionalInterceptorHandler`**（7.1）；**支持 RocketMQ 事务消息**（#6230）；Raft 节点元数据同步（#6326）；Saga 与 Spring 解耦（#6370） | 拦截器类名切换的分水岭；Seata 开始整合消息最终一致性路线 |
| 2.2.0 | **NamingServer**（#6536/#6537/#6538）；TCC 三阶段 hook（#6766） | Raft 集群的寻址/治理组件独立化 |
| 2.3.0 | gRPC 通信（#6881）；**Saga 注解**（#6973）；Raft 节点 SSL（#6926） | 通信与 Saga 易用性 |
| 2.4.0 | **Raft 模式注册到 NamingServer**（#7114）、客户端经 NamingServer 发现 Raft 节点（#7183）；虚拟线程支持（#7073） | Raft + NamingServer 体系闭环 |
| 2.5.0 | server HTTP/2（#7451）；netty-http 替换 tomcat（#7346） | 通信性能 |
| 2.6.0 | **复用连接合并分支事务**（#7509）；fory 序列化（#7503）；控制台集群管理 | 减少分支 RPC 开销 |

**TC 高可用与存储模式**：file（单机，仅开发）、db/redis（外部存储，TC 无状态可水平扩展）、**raft（2.0.0 起，TC 自带共识复制，决议与锁状态走 Raft 日志）**。Raft 模式把「协调者单点」问题收敛为共识问题——多数派存活即可继续决议，这正是 2.5 里「3PC 救不了分区、共识才能」的工程答案（机制见 [共识与 Raft 专题](consensus-and-raft.md)）。注意 2.0.0 在 GitHub 上标注「Not Apache release」（进入 Apache 孵化器前的版本），引用时注明。

---

## 8. 最大努力通知 + 对账兜底

### 8.1 最大努力通知：跨企业的现实选择

**结论**：最大努力通知是**一致性要求最低、侵入最小**的方案：发起方尽最大努力（按衰减间隔重试 N 次）把结果通知接收方，同时提供**查询接口**供接收方主动核对；不保证对方一定收到，靠对账收敛。

适用场景的共同点：**对方不在你的控制域内**——跨企业支付回调（支付宝/微信通知商户）、银行回执、开放平台事件推送。你无法要求对方参与 TCC/2PC，甚至无法要求对方幂等，只能「通知 + 可查 + 对账」。

机制要点：

- 重试策略衰减：以微信支付 API v3 的公开策略为例——15s/15s/30s/3m/10m/20m/30m/30m/30m/60m/3h/3h/3h/6h/6h，**最多 15 次**，合计约 24h4m（以后续官方文档版本为准）；超过上限停止并落「通知失败」记录；
- 通知内容带业务唯一键与状态，接收方按幂等消费处理；
- **必须配套主动查询接口**：通知只是加速器，查询才是最终一致的保证；
- 接收方长时间未确认 → 发起方对账任务主动核对。

### 8.2 对账系统设计要点

**结论**：对账是所有柔性方案的**最后一道防线**——前面任何方案的兜底逻辑失效（消息 discard、回滚 Unretriable、通知超限），最终都靠对账发现并修复。

| 设计点 | 要点 |
| --- | --- |
| 数据源 | 双方各出一份权威流水（本地业务表 vs 对方账单/查询接口）；以「资金/资源实际变动」为准，不以「消息是否送达」为准 |
| 频率与窗口 | T+1 全量对账 + 准实时增量核对（分钟级）；**留缓冲窗口**（如只对账 5 分钟前的数据），避免把「正在途中的最终一致」误判为差错 |
| 差错分类 | 长款（对方有我方无）/ 短款（我方有对方无）/ 金额状态不一致；每类有明确处理 SOP |
| 差错处理 | 自动修复（补单/冲正，必须幂等）→ 无法自动的进差错池人工处理；修复动作本身也要留痕可对账 |
| 幂等与防重 | 补单按业务唯一键去重；对账任务多实例用分布式锁或分片（[分布式锁专题](distributed-locks.md)） |
| 时间基准 | 双方时钟可能漂移，对账按业务时间而非机器时间切窗口（[时钟与顺序专题](clocks-and-ordering.md)） |
| 监控 | 差错率、差错池积压、对账任务延迟都要告警——对账系统自己不能静默失败 |

**面试立场**：说出「我们用的是消息最终一致，**但核心链路有 T+1 对账 + 分钟级核对兜底**」，比单纯背方案高一个档次——它表明你知道柔性事务的一致性责任最终落在哪里。

---

## 9. 选型总表与决策树

### 9.1 选型总表

| 方案 | 一致性强度 | 性能/吞吐 | 业务侵入 | 隔离性 | 适用场景 | 典型实现 |
| --- | --- | --- | --- | --- | --- | --- |
| XA/2PC | 强一致 | 低（同步阻塞、锁窗口长） | 低 | 数据库锁 | 单应用多库、低并发强一致 | MySQL XA、Seata XA 模式、JTA |
| Seata AT | 最终一致（默认全局读未提交） | 中高（一阶段即释放本地锁；全局锁限热点） | 低 | 全局锁防（Seata 间）脏写 | 常规微服务、存量低侵入改造 | Seata 2.x |
| TCC | 最终一致 | 高（业务级预留，无 DB 长锁） | **高**（三接口 + 三大坑防御） | 业务预留字段 | 资金、库存高并发核心链路 | Seata TCC、Hmily、自研 |
| Saga | 最终一致 | 高 | 中（每步配补偿） | **无**（需语义锁/版本号） | 跨多服务长流程、可人工介入 | Seata Saga 状态机、Temporal |
| 本地消息表 | 最终一致 | 高 | 中（消息表 + 投递任务 + 幂等） | 无 | 互联网主流：DB→MQ 可靠事件 | outbox + 定时/CDC 投递 |
| 事务消息 | 最终一致 | 高 | 中（两个回调 + 幂等） | 无 | DB→MQ 可靠事件（不想自建消息表） | RocketMQ 5.x |
| 最大努力通知 | 弱（靠对账收敛） | 最高 | 低 | 无 | 跨企业/支付回调 | 重试通知 + 查询接口 + 对账 |

### 9.2 决策树

```mermaid
flowchart TD
    A["跨库/跨服务/跨消息源的一致性问题"] --> B{"所有写都在<br/>自己控制域内？"}
    B -- 否（跨企业/第三方） --> N["最大努力通知 + 查询接口 + 对账"]
    B -- 是 --> C{"业务能接受<br/>秒级~分钟级最终一致？"}
    C -- 否（强一致刚需） --> D{"参与者都是<br/>支持 XA 的数据库？"}
    D -- 是 --> E["XA / Seata XA 模式<br/>（接受低吞吐）"]
    D -- 否 --> F["重新审视需求：<br/>多数『强一致』可拆解为<br/>预留 + 最终一致（TCC）"]
    C -- 是 --> G{"不一致的两端是<br/>DB 与 MQ？"}
    G -- 是 --> H["本地消息表 或 RocketMQ 事务消息<br/>+ 消费端幂等 + 对账"]
    G -- 否 --> I{"流程长/步骤多/<br/>需人工介入？"}
    I -- 是 --> J["Saga（编排式状态机）<br/>+ 语义锁/版本号防脏写"]
    I -- 否 --> K{"资金/库存类<br/>高并发核心链路？"}
    K -- 是 --> L["TCC（预留语义）<br/>+ 空回滚/悬挂/幂等防御"]
    K -- 否 --> M["Seata AT（低侵入）<br/>全局锁防脏写 + 脏写检测兜底"]
    H --> Z["对账兜底（所有柔性方案的最后防线）"]
    J --> Z
    L --> Z
    M --> Z
```

### 9.3 选型三问（资深视角）

1. **业务真的接受不了秒级不一致吗？** 多数「必须强一致」的诉求，拆开后是「不能超卖/不能重复扣款」——那是**约束与幂等**问题，不是分布式事务问题，用预留 + 唯一键就能解，不必上 XA。
2. **复杂度预算花在哪？** TCC 的三接口 × N 服务、Saga 的补偿建模、消息表的投递与归档，都是长期维护成本。团队没有专人兜底时，低侵入的 AT 或消息表 + 对账往往比「理论上更优雅」的方案更可靠。
3. **兜底由谁负责？** 任何柔性方案都要回答：中间态被读到怎么办（隔离对策）、补偿失败怎么办（重试 + 人工）、极端场景谁发现（对账 + 告警）。答不出这三个问题的选型都是半成品。

---

## 10. 高频追问集

**Q1：为什么互联网少用 XA？**
期望答案：同步阻塞 + prepare 后锁持有到二阶段，吞吐撑不住高并发；协调者单点与二阶段部分失败需要决议持久化 + 恢复重试兜底；跨服务场景很多资源（缓存、外部接口）根本无法 prepare；多数业务接受最终一致。XA 的合理位置是单应用多库、低并发、强一致刚需。加分项：说出 MySQL 8.0.30 之前 XA 执行中途宕机的 binlog 一致性窗口（2.4）。

**Q2：Seata AT 和 TCC 怎么选？**
期望答案：AT 低侵入（代理数据源 + undo_log 自动生成），适合常规业务快速接入；代价是全局锁限制热点并发、默认全局读未提交、脏写检测失败要人工。TCC 高侵入（三接口 + 控制表 + 三大坑防御），但资源锁定在业务字段、无 DB 长锁，适合资金/库存高并发核心链路。一句话：改造成本敏感选 AT，性能与锁定粒度敏感选 TCC。

**Q3：消息最终一致性算不算分布式事务？**
期望答案：算柔性事务（BASE）的一种实现，但不提供 ACID 意义上的原子性与隔离性——它把「全局原子」替换为「本地原子 + 可靠投递 + 幂等消费 + 对账收敛」。面试要主动说边界：中间态可见、消费端执行结果不在保证范围、一致性责任转移给业务。只答「算」或「不算」都不完整。

**Q4：TCC 空回滚怎么防？悬挂呢？**
期望答案：事务控制表按 xid+branchId 记录分支状态。Cancel 查无 Try 记录 → 空回滚，插入 CANCELLED 记录后返回成功；Try 执行前查到 CANCELLED 记录 → 拒绝执行（防悬挂）。两个坑必须一起解：空回滚留下的占位记录正是防悬挂的依据。Confirm/Cancel 还要按状态机幂等（3.2~3.4）。

**Q5：Saga 脏写怎么办？**
期望答案：Saga 无隔离性，中间态已提交可见。对策：语义锁（业务状态标记处理中）、版本号乐观锁（补偿也校验版本）、可交换操作（增量更新替代覆盖写）、把易冲突步骤后置。并说明补偿必须幂等、不可逆操作要后置或预留（4.3~4.4）。

**Q6：2PC 协调者挂了怎么办？**
期望答案：分阶段讨论。阶段一中挂：参与者超时回滚是安全的。决议已写、部分 commit 已发后挂：恢复/接管的协调者读决议日志重发 commit；参与者重启后 XA RECOVER 找出 PREPARED 事务等待决议。关键：PREPARED 后参与者不能自行回滚（保守阻塞），所以协调者必须决议持久化 + 高可用；根治单点靠共识（Seata TC 的 Raft 模式）而不是 3PC（2.2、2.5、7.7）。

**Q7：RocketMQ 事务消息回查超限会怎样？**
期望答案：回查次数记在 PROPERTY_TRANSACTION_CHECK_TIMES，默认上限 transactionCheckMax=15；超限（或消息年龄超过 fileReservedTime）走 resolveDiscardMsg，默认实现把消息转存系统 topic TRANS_CHECK_MAXTIME_TOPIC，不再投递业务 topic——等效回滚但保留消息供人工排查。所以回查回调必须查库且准确：执行中返回 UNKNOWN，不能乱 Commit（6.2~6.3）。

**Q8：Seata AT 上了框架就绝对不脏写吗？**
期望答案：不是。全局锁只约束经过 Seata 代理的全局事务之间的写；绕过代理的本地写/脚本直连仍可能脏写。此时回滚的后镜像校验失败，抛 SQLUndoDirtyException、分支 Unretriable，需人工校准数据后删 undo_log。工程纪律：相关表的所有写路径都过代理或 @GlobalLock（7.4）。

**Q9：本地消息表和事务消息怎么选？**
期望答案：同构方案（都是「先持久化意图 + 异步投递 + 幂等消费」）。消息表不依赖特定 MQ、可控性强，代价是业务库多一张表 + 自建投递任务 + 扫表压力；事务消息把 half 存储与回查做进 RocketMQ，业务只写两个回调，代价是绑定 RocketMQ、不支持批量/延迟、回查逻辑必须无状态。已有 RocketMQ 基础设施选事务消息，MQ 中立或需要完全自主可控选消息表（5、6）。

**Q10：3PC 比 2PC 好在哪，为什么还是没人用？**
期望答案：CanCommit 不持锁缩小阻塞窗口；DoCommit 参与者超时默认提交，缓解协调者单点阻塞。但网络分区下「超时默认提交」与协调者实际的 abort 决议冲突，照样不一致；还多一轮往返。解决协调者单点的正路是共识协议（2.5）。

**Q11：MySQL XA 事务崩溃后怎么恢复？**
期望答案：PREPARED 状态持久，重启后 XA RECOVER（需 XA_RECOVER_ADMIN）列出悬挂事务，TM 按全局决议补 XA COMMIT/ROLLBACK。注意 8.0.30 前在 XA 语句执行中途宕机有 binlog 不一致窗口；副本上排查用 XA RECOVER 而非 Performance Schema；XA 与复制过滤器不兼容、SBR unsafe（2.3~2.4）。

**Q12：Seata AT 的隔离级别到底是什么？**
期望答案：本地隔离级别（RC 及以上）之上，默认**全局读未提交**——一阶段已提交，普通 SELECT 能读到全局未提交的中间态。要全局读已提交用 SELECT FOR UPDATE 代理：查全局锁（只查不占），冲突则回滚 savepoint 释放本地锁并重试，直到锁空闲才返回；@GlobalLock 是不开全局事务的轻量查锁版本（7.3）。

---

## 11. 参考资料

**官方文档**

- MySQL 8.0 Reference Manual · XA Transactions：<https://dev.mysql.com/doc/refman/8.0/en/xa.html>（语法 <https://dev.mysql.com/doc/refman/8.0/en/xa-statements.html>、限制 <https://dev.mysql.com/doc/refman/8.0/en/xa-restrictions.html>；本文经 Oracle 镜像 <https://docs.oracle.com/cd/E17952_01/mysql-8.0-en/xa-restrictions.html> 核实，含 8.0.30 崩溃恢复修复与复制限制）
- RocketMQ 5.x 文档 · 事务消息：<https://rocketmq.apache.org/docs/featureBehavior/04transactionmessage>；参数约束：<https://rocketmq.apache.org/docs/introduction/03limits>（注意文档口径与开源代码默认值的差异，见 6.2）
- Seata AT 模式（v2.6 文档）：<https://seata.apache.org/zh-cn/docs/dev/mode/at-mode/>（写隔离/读隔离/全局锁原文）；官方博客《详解 Seata AT 模式事务隔离级别与全局锁设计》：<https://seata.apache.org/zh-cn/blog/seata-at-lock/>（文中锚点为 1.x 的 io.seata 包名，2.x 已迁移）
- Seata releases（2.x 演进核实）：<https://github.com/apache/incubator-seata/releases>
- Spring 事务（本地事务边界）：<https://docs.spring.io/spring-framework/reference/data-access/transaction.html>

**源码锚点（均已对照源码核实）**

- RocketMQ（tag `rocketmq-all-5.3.1`）：`SendMessageProcessor#sendMessage`（TRAN_MSG 检测 → prepareMessage/asyncPrepareMessage；sendBatchMessage 无事务分支）、`TransactionalMessageCheckService#run/onWaitEnd`（5.x 位于 `org.apache.rocketmq.broker.transaction` 包）、`TransactionalMessageServiceImpl#check/needDiscard/needSkip/putBackHalfMsgQueue`、`DefaultTransactionalMessageCheckListener#resolveDiscardMsg`（转存 TRANS_CHECK_MAXTIME_TOPIC）、`BrokerConfig`（transactionTimeOut=6s / transactionCheckInterval=30s / transactionCheckMax=15）、`TopicValidator.RMQ_SYS_TRANS_HALF_TOPIC`、`TransactionalMessageUtil#buildOpTopic`
- Seata（`apache/incubator-seata` 分支 `2.x`，包名 `org.apache.seata`）：`GlobalTransactionalInterceptorHandler#doInvoke/handleGlobalTransaction/handleGlobalLock`（integration-tx-api 模块，**2.1.0 起**；2.0.0 及 1.x 为 `io.seata.spring.annotation.GlobalTransactionalInterceptor`）、`GlobalTransactionScanner`、`ConnectionProxy#doCommit/processGlobalTransactionCommit/register/checkLock/processLocalCommitWithGlobalLocks`、`AbstractUndoLogManager#flushUndoLogs/undo/deleteUndoLog`（State.Normal/GlobalFinished）、`SelectForUpdateExecutor#doExecute`、`UndoLogManagerFactory`
- 兄弟专题：[CAP 与一致性模型](cap-and-consistency-models.md)、[共识与 Raft](consensus-and-raft.md)、[分布式锁](distributed-locks.md)、[分布式 ID 生成](distributed-id-generation.md)、[幂等与去重](idempotency-and-dedup.md)、[RPC 与服务治理](rpc-and-service-governance.md)、[限流与熔断](rate-limiting-and-circuit-breaking.md)、[时钟与顺序](clocks-and-ordering.md)、[分布式追踪](distributed-tracing.md)、[Spring 事务详解](../backend/java/spring/transaction.md)、[Kafka Exactly-Once 专题](../kafka/exactly-once-and-transactions.md)、[Kafka 总结](../kafka/summary.md)

> 验证说明：本文 Java/SQL 示例除标注「源码核实」的片段外，均为教学示例，**未编译运行**；MySQL XA 脚本语法来自官方文档，未实际执行。Seata 锚点核实于 2.x 开发分支（`GlobalTransactionalInterceptorHandler` 自 2.1.0 起存在，2.0.0 及之前为 `io.seata` 的 `GlobalTransactionalInterceptor`），个别行为在 2.0~2.6 各 release 间可能有细节差异，引用时以所用版本源码为准。

---

## 附：一页速记

**问题与分类**
1. 本地 ACID 边界 = 单库单连接（ThreadLocal 绑定）；跨库/跨服务/跨消息源都没有共同提交点。
2. 三个失败窗口：写库后崩溃没发消息、发消息后写库回滚、发送结果不确定 → 原子绑定 + 至少一次 + 幂等。
3. 刚性（XA：强一致、阻塞）vs 柔性（BASE：最终一致、业务兜底）；最终一致把一致性责任转移给业务。

**2PC/XA**
4. prepare = 不可反悔承诺（持久化 + 持锁）；三致命伤：同步阻塞、协调者单点、二阶段部分失败。
5. PREPARED 后参与者不能自行回滚；协调者恢复靠决议日志重发，参与者靠 XA RECOVER。
6. MySQL XA：仅 InnoDB；JOIN/RESUME/SUSPEND 无效；binlog 两段式；复制过滤器不兼容；SBR unsafe；**8.0.30 修复执行中途宕机的 binlog 不一致窗口**。
7. 3PC 超时默认提交在网络分区下照样不一致；协调者单点的正解是共识（Raft），不是加阶段。

**TCC/Saga**
8. TCC = 业务层 2PC：Try 预留（冻结字段）而非扣减，一阶段即释放 DB 锁；Confirm/Cancel 只能重试到成功。
9. 三大坑一套解：控制表 xid+branchId 唯一键；空回滚插 CANCELLED 占位，Try 见占位拒绝（防悬挂），状态机幂等。
10. Saga = 独立提交的 Ti 序列 + 逆序补偿；编排式（状态机）vs 协同式（事件）；无隔离 → 语义锁/版本号/可交换操作。
11. 补偿必须幂等；不可逆操作后置或前置预留。

**消息路线**
12. 本地消息表 = 业务与消息同库同事务 + 定时投递 + 消费幂等；关掉 afterCommit 的崩溃窗口；代价是时效/耦合/扫表。
13. RocketMQ 事务消息 = half（RMQ_SYS_TRANS_HALF_TOPIC）→ 本地事务 → commit/rollback（op topic 标记）→ 回查；默认免疫 6s、间隔 30s、上限 15 次，超限转存 TRANS_CHECK_MAXTIME_TOPIC。
14. 回查必须查库、执行中返回 UNKNOWN；事务消息不批量、不延迟、不保顺序、不管消费端。
15. RocketMQ 事务消息桥接 DB↔MQ；Kafka 事务只管 Kafka 内部跨分区原子写 + 位点，不绑定业务 DB。

**Seata**
16. AT：一阶段本地提交（业务 + undo_log），二阶段异步删/反向补偿；全局锁防 Seata 间脏写，绕过代理的写靠后镜像校验 → 脏写则人工。
17. 默认全局读未提交；SELECT FOR UPDATE 代理查全局锁（只查不占，冲突回滚 savepoint 重试）；@GlobalLock 轻量查锁。
18. 2.x 锚点：2.1.0 起 `GlobalTransactionalInterceptorHandler`（2.0.0 及 1.x 仍是 `GlobalTransactionalInterceptor`）、`ConnectionProxy#processGlobalTransactionCommit`（register → flushUndoLogs → commit）、`AbstractUndoLogManager#undo`；包名 io.seata → org.apache.seata 也自 2.1.0 起。
19. 2.x 演进：2.0.0 Raft 存储 + integration-tx-api/TCC API 接入 → 2.1.0 包名迁移与拦截器换名 → 2.2.0 NamingServer → 2.4.0 Raft 注册进 NamingServer；TC 高可用 = db/redis/raft。

**兜底与选型**
20. 最大努力通知用于跨企业（衰减重试 + 查询接口）；对账是所有柔性方案的最后防线（缓冲窗口、差错分类、幂等修复）。
21. 选型三问：真接受不了秒级不一致吗？复杂度预算花在哪？兜底由谁负责？多数「强一致」诉求其实是约束 + 幂等问题。

**一句话**
> 分布式事务的尽头不是某个框架，而是「本地原子 + 可靠投递/预留补偿 + 幂等 + 对账」这套组合拳——知道每个方案把一致性责任交给了谁，才算真正会用。

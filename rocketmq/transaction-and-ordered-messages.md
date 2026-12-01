# RocketMQ 事务消息与顺序消息

> 一句话概括：事务消息用「半消息 + 本地事务 + Broker 回查」把**发送方本地事务与一条消息是否可见**绑成最终一致，顺序消息用「同 key 同队列 + 队列锁串行消费」把**同一业务键的生产、存储、消费**串成一条线；
> 两者都是**有明确边界的最终一致**——事务消息管不了消费结果，顺序消息换不来吞吐，而且二者不能叠加。

预计阅读时间：大约 80 分钟

所属主题：[RocketMQ 常见面试题总结](summary.md)

版本基线：Apache RocketMQ **5.5.x（最新 5.5.1，GitHub Releases 标注 Latest）**。源码锚点按 `apache/rocketmq` 标签 `rocketmq-all-5.5.1` 逐一核实；参数默认值以 `BrokerConfig` / `MessageStoreConfig` / `DefaultMQPushConsumer` 的源码定义为准。remoting 客户端（`TransactionMQProducer` + `TransactionListener`、`MessageQueueSelector` + `MessageListenerOrderly`）与 5.x gRPC 客户端（`Transaction` / `TransactionChecker`、`MessageBuilder#setMessageGroup`）分别说明。**回查口径以源码为准：`transactionCheckInterval=30s`、`transactionTimeOut=6s`、`transactionCheckMax=15`；官方参数页标注的 60 秒 / 4 小时属文档与云产品口径——开源代码没有 4 小时强制回滚定时器，`fileReservedTime=72h` 是 half topic 保留期，超期是 `needSkip` 后转存而非回滚。文中逐项标注。**

---

## 0. 阅读路线

| 读者 | 建议阅读 | 关注点 |
| --- | --- | --- |
| 初级 / 刚接触 RocketMQ | 1、2.1~2.3、7.1~7.3、10.1~10.2、速记 | 事务消息解决什么问题、半消息是什么、顺序消息怎么写 |
| 中级 / 日常开发 | 全部，重点 2.4、3.2~3.4、7.4~7.6、8、9.2 | half/op 双 topic、回查默认值与状态机、队列锁、队头阻塞 |
| 高级 / 准备面试 | 3.2~3.6、4、5、6.3、8.2、11 | 回查源码、主从切换的丢失窗口、与 Kafka 事务的边界 |
| 资深 / 做技术选型 | 1.2、5、6.2~6.3、9、11 | 事务消息 vs 消息表 vs Seata、顺序的吞吐代价与替代方案 |

目录：

1. 事务消息要解决的问题与方案定位
2. 半消息机制：half → 本地事务 → commit/rollback
3. 回查机制：扫描、重试上限与回调约定
4. 事务状态与存储：op 标记、可见性与清理
5. 边界与代价：事务消息管不到的地方
6. 工程实践：完整链路、不该用的场景、与 Kafka 事务对比
7. 顺序消息：全局顺序与分区顺序
8. 顺序消息的失效场景
9. 顺序消息的可用性代价与替代方案
10. 示例代码：remoting 与 5.x gRPC
11. 高频追问集
12. 参考资料

---

## 1. 事务消息要解决的问题与方案定位

### 1.1 结论：只解决「本地事务 + 消息发送」的原子性

**结论**：RocketMQ 事务消息保证——**发送方的本地事务成功，则消息最终一定可见；本地事务回滚，则消息一定不可见**。它不保证消费者处理成功，不保证只投递一次，也不协调第二个服务。

「下单落库 + 发积分消息」的三个失败窗口（完整推演见 [分布式事务专题](../distributed-systems/distributed-transactions.md) §1.2）：

| 窗口 | 现象 | 事务消息是否覆盖 |
| --- | --- | --- |
| A | 订单已提交，进程崩溃，消息没发 | 覆盖：half 先落盘，本地事务提交后由 commit 或回查补投 |
| B | 消息已发出，本地事务回滚 | 覆盖：half 对消费者不可见，rollback 后永不投递 |
| C | 发送结果不确定（超时但对方可能已写入） | 部分覆盖：commit/rollback 丢失时靠回查收敛，但仍可能重复 |

机制上，它把本地消息表的「消息记录」换成 Broker 上的**半消息**，把「后台扫描」换成 Broker 的**回查线程**，业务只提供两个回调——所以常被称为「本地消息表的中间件化」。

### 1.2 五种方案对比

| 方案 | 原子性范围 | 关键机制 | 业务侵入 | 时效 | 适用 |
| --- | --- | --- | --- | --- | --- |
| **RocketMQ 事务消息** | 发送方本地事务 ↔ 一条消息的可见性 | half + 本地事务 + Broker 回查 | 中（两个回调 + 幂等消费） | 正常毫秒~秒；异常取决于回查 | 已有 RocketMQ、DB→MQ 可靠事件 |
| **本地消息表** | 同上 | 业务表与消息表同库同事务 + 定时投递 | 中（一张表 + 投递任务） | 秒级（扫描间隔） | MQ 中立、要求自主可控 |
| **outbox + CDC** | 同上 | 同库事务写 outbox，CDC 读 binlog 投递 | 中（引入 CDC） | 秒级 | 已有 Debezium 等基础设施 |
| **Seata AT** | 跨库 / 跨服务的多个本地事务 | 前后镜像 + undo_log + 全局锁 | 低（代理数据源） | 毫秒~秒 | 多服务写多库、可接受全局读未提交 |
| **TCC / Saga** | 跨服务长流程 | 预留/确认/取消，或正向 + 补偿 | 高 / 中 | 毫秒~天 | 资金库存核心链路、长流程 |

**定位**：事务消息的参与者只有「发送方本地事务」和「Broker 上的一条消息」；一致性是消息可见性的最终一致，不提供隔离性；消费侧就是普通消费 + 重试 + DLQ，**消费幂等与对账必须业务自理**。一句话：它是「DB 与 MQ 之间的桥」，不是「服务与服务之间的分布式事务」。跨服务长事务用 Seata/Saga/TCC，强一致用 XA/2PC。

---

## 2. 半消息机制：half → 本地事务 → commit/rollback

### 2.1 结论与时序

**结论**：生产者先发一条 `TRAN_MSG=true` 的**半消息**，Broker 把它改写进 `RMQ_SYS_TRANS_HALF_TOPIC`（消费者不可见）并返回 ACK；生产者执行本地事务后发 commit/rollback；commit 时 Broker 从半消息**还原真实 topic/queue 重新写一条消息**，rollback 只写 op 标记。**「转投」不是移动，而是复制一条新消息。**

```mermaid
sequenceDiagram
    autonumber
    participant P as Producer
    participant B as Broker
    participant H as RMQ_SYS_TRANS_HALF_TOPIC
    participant DB as 业务库
    P->>B: send(msg, TRAN_MSG=true, PGROUP)
    B->>H: parseHalfMessageInner：保存 REAL_TOPIC/REAL_QID，topic 改 half，queueId=0
    B-->>P: SEND_OK（消费者不可见）
    P->>DB: 执行本地事务（写订单）
    alt 本地事务成功
        P->>B: END_TRANSACTION(COMMIT, commitLogOffset)
        B->>B: buildTransactionalMessageFromHalfMessage → 写入真实 topic/queue
        B->>B: 向 OP topic 写 op 消息（tag=d，body=half offset）
        Note over B: 真实消息可见，正常投递
    else 本地事务失败
        P->>B: END_TRANSACTION(ROLLBACK)
        B->>B: 不还原消息，只写 op 消息（半消息永不可见）
    else 响应丢失 / 进程崩溃 / 返回 UNKNOW
        B->>P: 免疫期后仍无 op 标记 → CHECK_TRANSACTION_STATE（同 group 任一实例）
        P->>DB: 按业务键查本地事务真实状态
        P-->>B: COMMIT / ROLLBACK / UNKNOW（下轮再查，超限丢弃）
    end
```

### 2.2 生产端：half 标记与本地事务

`DefaultMQProducerImpl#sendMessageInTransaction`（5.5.1 核实，节选）：

```java
ensureNotDelayedForTransactional(msg);                    // 事务消息禁止延迟，直接抛错
MessageAccessor.putProperty(msg, MessageConst.PROPERTY_TRANSACTION_PREPARED, "true"); // TRAN_MSG
MessageAccessor.putProperty(msg, MessageConst.PROPERTY_PRODUCER_GROUP, producerGroup); // PGROUP
SendResult sendResult = this.send(msg);                   // 普通发送通道

LocalTransactionState state = LocalTransactionState.UNKNOW;
Throwable localException = null;
switch (sendResult.getSendStatus()) {
    case SEND_OK:
        try {
            state = localTransactionListener.executeLocalTransaction(msg, arg);
            if (null == state) state = LocalTransactionState.UNKNOW;
        } catch (Throwable e) {
            localException = e;                          // 异常不抛出，落到 UNKNOW
        }
        break;
    case FLUSH_DISK_TIMEOUT:
    case FLUSH_SLAVE_TIMEOUT:
    case SLAVE_NOT_AVAILABLE:
        state = LocalTransactionState.ROLLBACK_MESSAGE;   // 存储异常 → 不执行本地事务
        break;
}
this.endTransaction(msg, sendResult, state, localException); // oneway，失败只打日志
```

三个容易忽略的细节：本地事务**只在 `SEND_OK` 时执行**，刷盘超时 / 从节点不可用直接回滚；`executeLocalTransaction` 抛异常不中断流程，状态落为 `UNKNOW`；`endTransaction` 是 **oneway**，失败只 `log.warn` 不重试——这正是「必须依赖回查」的原因。

### 2.3 Broker 端：半消息写入与「真正消息」还原

**写入**（`TransactionalMessageBridge#parseHalfMessageInner`，5.5.1 原文节选）：

```java
MessageAccessor.putProperty(msgInner, MessageConst.PROPERTY_REAL_TOPIC, msgInner.getTopic());
MessageAccessor.putProperty(msgInner, MessageConst.PROPERTY_REAL_QUEUE_ID,
    String.valueOf(msgInner.getQueueId()));
msgInner.setSysFlag(
    MessageSysFlag.resetTransactionValue(msgInner.getSysFlag(), MessageSysFlag.TRANSACTION_NOT_TYPE));
msgInner.setTopic(TransactionalMessageUtil.buildHalfTopic());   // 或 buildHalfTopicForRocksDB()
msgInner.setQueueId(0);
```

| 动作 | 结果 | 影响 |
| --- | --- | --- |
| 保存 `REAL_TOPIC` / `REAL_QID` | 原 topic 与 queueId 进属性 | commit 时据此还原 |
| topic 改为 half topic | 消费者订阅不到 | 「不可见」的本质是**换 topic** |
| `queueId = 0` | 单 Broker 所有半消息进同一队列 | 半消息写入串行，吞吐上限之一 |
| sysFlag 重置 `TRANSACTION_NOT_TYPE` | 半消息不是「已提交事务」 | prepared 标记在真实消息上 |

**还原**（`TransactionalMessageUtil#buildTransactionalMessageFromHalfMessage`，节选）：

```java
msgInner.setTopic(msgExt.getProperty(MessageConst.PROPERTY_REAL_TOPIC));       // 还原 topic
String realQueueIdStr = msgExt.getProperty(MessageConst.PROPERTY_REAL_QUEUE_ID);
if (StringUtils.isNumeric(realQueueIdStr)) {
    msgInner.setQueueId(Integer.parseInt(realQueueIdStr));                     // 还原 queueId
}
MessageAccessor.setProperties(msgInner, msgExt.getProperties());
MessageAccessor.putProperty(msgInner, MessageConst.PROPERTY_TRANSACTION_PREPARED, "true");
MessageAccessor.clearProperty(msgInner, MessageConst.PROPERTY_REAL_QUEUE_ID);
msgInner.setSysFlag(msgExt.getSysFlag() | MessageSysFlag.TRANSACTION_PREPARED_TYPE);
```

**关键推论**：commit 后的消息在真实队列里是**全新消息**，queueOffset 是写入时刻的新值。它在真实队列中的位置取决于 commit 时间而非原始发送时间——这直接导致**事务消息不保序**（8.4）。

### 2.4 rollback、op 消息与生命周期

rollback 不还原消息，但必须留下「已处理」凭据，否则回查线程会一直查它。凭据是 **op 消息**：`TransactionalMessageServiceImpl#getOpMessage` 构造 `Message(opTopic, REMOVE_TAG, body)`，topic 为 `RMQ_SYS_TRANS_OP_HALF_TOPIC`，tag 固定 `"d"`，body 是逗号分隔的 queueOffset。

| 项 | 值 | 说明 |
| --- | --- | --- |
| op topic | `RMQ_SYS_TRANS_OP_HALF_TOPIC` | 与 half topic 同 queueId 配对 |
| tag | `"d"`（`REMOVE_TAG`） | 读取时只认这个 tag |
| body | `queueOffset1,queueOffset2,` | 逗号分隔的半消息 queueOffset，不是 commitLogOffset |
| 写入 | 按 queueId 在 `deleteContext` 攒批后 `writeOp` | 降低写放大 |
| 语义 | 「这些半消息已决」 | Broker 不维护状态表，**op 标记就是状态** |

commit 与 rollback 的差别只有一个：commit 多写一条真实消息，rollback 不写；两者都写 op。

```mermaid
stateDiagram-v2
    [*] --> HalfStored: 发送 TRAN_MSG
    HalfStored --> Committed: COMMIT 或回查 COMMIT
    HalfStored --> RolledBack: ROLLBACK 或回查 ROLLBACK
    HalfStored --> Checking: 超过免疫期且无 op 标记
    HalfStored --> Discarded: 年龄超 fileReservedTime（needSkip）
    Checking --> Committed: checkLocalTransaction = COMMIT
    Checking --> RolledBack: checkLocalTransaction = ROLLBACK
    Checking --> Checking: UNKNOW / 回查通道不可用
    Checking --> Discarded: 达 transactionCheckMax
    Committed --> [*]: 真实消息按普通消息保留
    RolledBack --> [*]: 半消息随 half topic 清理
    Discarded --> [*]: 转存 TRANS_CHECK_MAXTIME_TOPIC
```

---

## 3. 回查机制：扫描、重试上限与回调约定

### 3.1 结论与扫描线程

**结论**：Broker 的 `TransactionalMessageCheckService` 按固定周期扫描 half topic，把「没有 op 标记且超过免疫期」的半消息通过 `CHECK_TRANSACTION_STATE` 发给**同 producer group 的任一存活实例**；生产者用 `checkLocalTransaction` 查本地事务真实状态；超过 `transactionCheckMax` 次仍不确定则转存系统 topic（业务视角等同丢弃）。

```java
// org.apache.rocketmq.broker.transaction.TransactionalMessageCheckService（5.5.1 原文）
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

`checkInterval` 每轮读取、`timeout` / `checkMax` 每轮检查时读取，改配置无需重启。

### 3.2 `check()` 的六个步骤

| 步骤 | 动作 |
| --- | --- |
| ① 配对队列 | 取 half topic 每个队列及其同 queueId 的 op 队列，读取 half/op 游标 |
| ② 构建 removeMap | 拉最多 32 条 op 消息，得到 `halfOffset → opOffset` 映射，命中即「已决」 |
| ③ 扫描 | 从 half 游标向前，命中 removeMap 则跳过并推进；否则拉半消息 |
| ④ 免疫期 | 年龄在免疫期内本轮不查（`break`） |
| ⑤ 回查 | 先 `putBackHalfMsgQueue` 把半消息**重写回 half 队列拿新 offset**，再 `listener.resolveHalfMsg` |
| ⑥ 计数与丢弃 | 回查次数记在 `TRANSACTION_CHECK_TIMES`；`needDiscard` / `needSkip` 命中则 `resolveDiscardMsg` |

「重新写回」意味着每回查一次半消息就在 half topic 里「滚动」一次，旧 offset 由 op 标记回收——**长期 UNKNOW 会放大 half topic 写入量**，是 Broker 的真实负担。

### 3.3 默认值（源码 vs 文档）

| 参数 | 源码默认值 | 语义 |
| --- | --- | --- |
| `transactionTimeOut` | `6 * 1000`（6s） | 半消息**首次回查免疫期** |
| `transactionCheckInterval` | `30 * 1000`（30s） | 回查线程扫描周期 |
| `transactionCheckMax` | `15` | 最大回查次数，超过即转存（业务视角等同丢弃） |
| `fileReservedTime`（`MessageStoreConfig`） | `72` 小时 | half topic **保留期**；超期 `needSkip` + `resolveDiscardMsg` 转存，**不是回滚** |

**口径差异（重要）**：源码 `BrokerConfig` 是 30s 扫描、6s 免疫期、15 次上限；官方参数页标注 60 秒 / 4 小时。**开源代码里没有「4 小时强制回滚」定时器**——4 小时是官方文档/云产品口径。OSS 侧的 72 小时是 half topic 的保留期（`fileReservedTime`）：半消息年龄超过它会被 `needSkip` 跳过，再由 `resolveDiscardMsg` 转存到 `TRANS_CHECK_MAXTIME_TOPIC`，语义是「放弃回查并留存排查」，**不是「回滚本地事务」**。自建集群以 `BrokerConfig` 为准；面试引用数字时注明出处。

### 3.4 回查回调的约定

```java
// org.apache.rocketmq.client.producer.TransactionListener（5.5.1 原文）
LocalTransactionState executeLocalTransaction(final Message msg, final Object arg);
LocalTransactionState checkLocalTransaction(final MessageExt msg);
```

| 返回值 | Broker 行为 | 业务语义 |
| --- | --- | --- |
| `COMMIT_MESSAGE` | 走 commit 路径，消息可见 | 本地事务已成功提交 |
| `ROLLBACK_MESSAGE` | 走 rollback 路径，消息不可见 | 本地事务已回滚 / 确定失败 |
| `UNKNOW` | 本轮不决议，下轮再查 | **本地事务还在执行中**，或状态查不清 |

三条纪律：**回查必须查持久化状态**（可能被路由到同 group 另一个实例，进程也可能已重启）；**本地事务还在执行时必须返回 UNKNOW**（官方文档明确警告，大量 UNKNOWN 会拖慢回查）；**「查不到」不等于「已回滚」**——半消息发出后进程立刻崩溃时本地事务尚未开始，查库也是空，正确做法是用**事务流水表**记录「已开始 / 已提交 / 已回滚」三态。

### 3.5 超过上限：discard 去哪了

`needDiscard`：`TRANSACTION_CHECK_TIMES` 不存在时置 1；已存在且 `>= transactionCheckMax` 返回 true；否则 +1 写回。命中后 `resolveDiscardMsg` 并推进游标，不再回查。

`DefaultTransactionalMessageCheckListener#resolveDiscardMsg` 的做法是：把消息转存到系统 topic `TRANS_CHECK_MAXTIME_TOPIC`（queueId=0），不投递业务 topic，并打 error 日志。业务视角等价于回滚，但本地事务可能其实已提交——这正是需要**对账**的原因。

### 3.6 回查的设计前提

| 前提 | 不满足时的后果 |
| --- | --- |
| 本地事务状态**可查**（有落库凭据） | 无法回答回查，只能 UNKNOW 到超限丢弃 |
| 回查逻辑**无状态、幂等** | 多实例、重复回查时给出矛盾答案 |
| producer group **至少一个实例存活** | `getAvailableChannel(groupId)` 为 null，回查失败；group 全灭则直到超限丢弃 |
| 本地事务时长**远小于回查窗口** | 长时间 UNKNOW，half topic 滚动放大，消息迟迟不可见 |

`sendCheckMessage` 把请求发给 `producerManager.getAvailableChannel(groupId)`——**同 group 任一可用连接**，不保证是发送那条消息的实例，这就是「回查必须无状态」的源码依据。

---

## 4. 事务状态与存储：op 标记、可见性与清理

### 4.1 结论：Broker 没有「事务状态表」

**结论**：RocketMQ 不维护 `transaction_id → status` 的表。事务是否已决，由「half topic 里是否有对应 op 标记」推断；真实状态由**生产者的本地事务**持有。这是它与 Kafka 事务协调器（`__transaction_state`）最根本的结构差异。状态载体分四层：生产者的本地数据库事务与 `LocalTransactionState` 返回值（业务代码维护）、Broker 的 half + op 消息（`TransactionalMessageService` 维护）、消息 sysFlag（`TRANSACTION_NOT_TYPE` / `PREPARED` / `COMMIT` / `ROLLBACK`，写入路径维护）、消费端的普通消息（无事务概念）。

### 4.2 关键常量

| 常量 | 值 | 用途 |
| --- | --- | --- |
| `TransactionalMessageUtil.REMOVE_TAG` | `"d"` | op 消息 tag |
| `TransactionalMessageUtil.OFFSET_SEPARATOR` | `","` | op body 分隔符 |
| `TransactionalMessageUtil.TRANSACTION_ID` | `"__transactionId__"` | 事务 ID 属性 |
| `buildHalfTopic()` / `buildOpTopic()` | `RMQ_SYS_TRANS_HALF_TOPIC` / `RMQ_SYS_TRANS_OP_HALF_TOPIC` | 双 topic |
| `buildConsumerGroup()` | `CID_SYS_RMQ_TRANS` | 回查进度的系统消费组 |
| `PROPERTY_TRANSACTION_PREPARED` | `"TRAN_MSG"` | 标记半消息 |
| `PROPERTY_TRANSACTION_PREPARED_QUEUE_OFFSET` | `"TRAN_PREPARED_QUEUE_OFFSET"` | 自定义免疫期游标 |
| `PROPERTY_REAL_TOPIC` / `PROPERTY_REAL_QUEUE_ID` | `"REAL_TOPIC"` / `"REAL_QID"` | 还原目标 |
| `PROPERTY_TRANSACTION_CHECK_TIMES` | `"TRANSACTION_CHECK_TIMES"` | 回查次数 |
| `PROPERTY_PRODUCER_GROUP` | `"PGROUP"` | 回查路由到哪个 group |

`LocalTransactionState`（源码原文，注意拼写）：`COMMIT_MESSAGE`、`ROLLBACK_MESSAGE`、`UNKNOW`（不是 `UNKNOWN`）。

### 4.3 消费可见性与清理

| 时间点 | half topic | 真实 topic | 消费者 |
| --- | --- | --- | --- |
| 半消息写入后 | 有 | 无 | 看不到 |
| commit 后 | 有（待清理） | **新写入一条** | 能看到 |
| rollback 后 | 有（待清理） | 无 | 永远看不到 |
| 回查 UNKNOW | 有（被重写滚动） | 无 | 看不到 |

「消费可见」不是把 half 原地改成可见，而是**在真实 topic 复制一条新消息**。所以真实消息的 queueOffset、msgId、存储时间都是 commit 时刻的；半消息与真实消息是两条独立记录，各自按所属 topic 的保留策略清理；同一条业务消息在 half topic 可能出现多份（回查滚动），在真实 topic 只应有一份（除非重复 commit）。

清理方式：已决半消息由 op 标记 + 回查线程推进 half topic 消费位点（`CID_SYS_RMQ_TRANS`，位点持久化在 Broker）；长期未决的半消息回查至 `transactionCheckMax` 后转存 `TRANS_CHECK_MAXTIME_TOPIC`，年龄超 `fileReservedTime` 直接 skip；op 消息随 op topic 保留策略清理；真实消息走普通消息保留策略。

5.4+ 可选 RocksDB 事务存储（RIP-82）：`transRocksDBEnable=true` 且 `transWriteOriginTransHalfEnable=false` 时半消息写 `RMQ_SYS_ROCKSDB_TRANS_HALF_TOPIC`，op 对应 `..._OP_HALF_TOPIC`；默认仍是经典 commitlog 路径。它改变存储介质与扫描方式，不改变「half + op + 回查」的语义。

---

## 5. 边界与代价：事务消息管不到的地方

### 5.1 一张边界表

| 边界 | 事实 | 工程后果 |
| --- | --- | --- |
| 只保证生产侧 | 消息可见 ≠ 消费成功 | 消费失败仍走重试 / DLQ，业务幂等必需 |
| 不保证只投递一次 | 半消息发送重试、commit 重试、消费重试都可能重复 | 消费端按业务键幂等 |
| 回查有上限 | 默认 15 次后丢弃 | 本地事务状态必须长期可查；核心链路配对账 |
| 依赖 producer group 存活 | group 全灭时回查失败 | 事务生产者至少双实例；下线前确认无未决事务 |
| 不支持延迟 / 批量 | `ensureNotDelayedForTransactional` 抛错；只接收单条 `Message` | 延迟用定时消息；批量改本地消息表 |
| 不支持顺序 | commit 后是新写入，位置由提交时刻决定 | 顺序 + 事务不可叠加（8.4） |
| 半消息串行写入 | `parseHalfMessageInner` 强制 `queueId=0` | 单 Broker 的半消息写入是单队列瓶颈 |
| 写放大 | 至少写 half + op，commit 再写真实消息 | 吞吐约为普通消息的 1/2~1/3（量级判断，以压测为准） |

### 5.2 重复从哪来

半消息发送时 `send()` 内部失败重试，可能首次其实已写入但 ACK 丢失，于是 half topic 出现两份半消息；客户端只对第二份 commit，第一份没有 op 标记，回查查到本地事务已提交便返回 COMMIT，真实 topic 就出现两条相同业务消息。

所以事务消息的端到端语义是 **at-least-once**：它消除「本地事务成功但消息丢失」，不消除重复。再加上消费失败重试，幂等是前提。

### 5.3 Broker 重启与主从切换

| 场景 | 影响 | 依据 / 缓解 |
| --- | --- | --- |
| Broker 正常重启 | half / op / 位点都在 commitlog 与消费位点里，重启后继续扫描 | `CID_SYS_RMQ_TRANS` 位点持久化 |
| 主从异步复制时主挂 | 已 ACK 但未同步的半消息可能丢失；本地事务却可能已提交 | 核心链路同步复制 + 对账 |
| 主从切换后新主接管 | 新主回查线程扫描 half topic，未决半消息继续回查 | half topic 是普通 topic，随副本同步 |
| `enableSlaveActingMaster` 且从节点代主 | `check()` 走 `escapeMessage` 特殊分支，而非普通回查 | 主从切换的可用性处理，语义按版本确认 |
| 回查通道不可用 | `getAvailableChannel` 为 null，本轮不决议，下轮再试 | 生产者保持多实例在线 |

**关键认知**：事务消息的可靠性上限 = **半消息的存储可靠性**。若半消息在 ACK 后丢失而本地事务已提交，没有机制能补发——只能靠对账。

### 5.4 性能开销

开销主要有四项：**双写**（half + 真实消息，缓解是别把事务切得太细）、**op 写**（每次 commit/rollback 写 op，靠按队列攒批摊薄）、**回查扫描**（长期 UNKNOW 会滚动重写，要控制本地事务时长）、**单队列半消息**（`queueId=0`，靠多 Broker 分散）。

---

## 6. 工程实践：完整链路、不该用的场景、与 Kafka 事务对比

### 6.1 事务消息 + 消费幂等的完整链路

链路是：发半消息 → half 落盘 → 执行本地事务（订单 + 事务流水）→ commit/rollback → 真实消息可见 → 消费端按业务唯一键去重后处理 → 失败进重试/DLQ。每个环节的责任：

| 环节 | 必做 | 说明 |
| --- | --- | --- |
| 本地事务 | 业务写与「事务流水/状态」同库同事务 | 回查才有据可依 |
| 消息 | 业务唯一键（订单号）进 property / key | 回查与消费幂等都用它 |
| 回查 | 查库返回三态；执行中返回 UNKNOW | 不要用内存 Map（官方示例用 Map 仅为演示） |
| 消费 | 唯一键 upsert / 去重表 / 状态机 | 去重键必须来自业务，不能用 offset |
| 兜底 | 对账任务 + 未决事务监控 | 回查超限、group 全灭、主从切换都靠它 |

### 6.2 什么时候不该用事务消息

| 场景 | 为什么不适合 | 替代 |
| --- | --- | --- |
| 跨多个服务的长事务（下单 + 扣库存 + 扣款） | 只绑定「一个本地事务 + 一条消息」，协调不了多个参与者 | Seata AT / TCC / Saga（[分布式事务专题](../distributed-systems/distributed-transactions.md)） |
| 强一致（读到的必须是已提交状态） | 只有最终一致，中间态不可见但也不保证实时 | XA/2PC，或重新审视需求 |
| 本地事务状态无法持久化查询 | 回查无从回答，只能 UNKNOW 到丢弃 | 本地消息表 + 明确状态表 |
| 吞吐极高的日志/埋点链路 | 双写 + 回查成本不划算 | 普通消息 + at-least-once + 幂等 |
| 需要延迟 / 批量 / 严格顺序 | 与事务消息互斥 | 定时消息、批量普通消息、顺序消息分别选型 |
| 不想绑定 RocketMQ | 事务消息是 RocketMQ 专有协议 | 本地消息表 / outbox + CDC |

### 6.3 与 Kafka 事务逐项对比

| 维度 | RocketMQ 事务消息 | Kafka 事务 |
| --- | --- | --- |
| 解决的问题 | **发送方本地事务**与消息可见性的一致（DB↔MQ） | **Kafka 内部**多分区写入 + 消费位点提交的原子性（Kafka↔Kafka） |
| 事务边界 | 一条半消息 + 一个本地事务 | 一组分区写入 + `__consumer_offsets` 提交 |
| 协调者 | Broker 的 `TransactionalMessageCheckService`（无状态表） | `TransactionCoordinator` + `__transaction_state` |
| 二阶段 | half → commit/rollback → 真实消息重写 | Prepare → COMMIT/ABORT marker → LSO 前移 |
| 回查 | 有：Broker 主动查生产者，默认最多 15 次 | 无：超时由协调器主动 abort，不询问生产者 |
| 跨分区 | 不涉及（一条消息一个队列） | 原生支持多分区原子写 |
| 消费位点纳入事务 | 不支持 | 支持 `sendOffsetsToTransaction` |
| 隔离级别 | 无：half 不可见，commit 后即普通消息 | `read_committed` / `read_uncommitted`，ABORT 读时过滤 |
| 与业务 DB 关系 | 通过回查绑定本地事务状态 | **完全不感知业务 DB** |
| 失败兜底 | 回查 + 超限转存 + 对账 | 超时 abort + fencing + 业务幂等 |
| 典型场景 | 下单成功必发积分/履约消息 | consume-transform-produce 流处理 |

**明确结论（面试可直接说）**：

> RocketMQ 事务消息解决的是「**发送方本地事务与消息**」的一致性，Kafka 事务解决的是「**流处理的读-处理-写**」原子性。前者靠回查把业务 DB 纳入协调范围，后者靠两阶段提交与 LSO 把 Kafka 分区写入与 offset 纳入同一事务。**二者不能互相替代**：Kafka 事务管不了「DB 提交了但消息没发」，RocketMQ 事务管不了「多分区写入 + 位点原子提交」。

Kafka 侧的 PID/epoch、LSO、KIP-890 见 [Kafka Exactly-Once 专题](../kafka/exactly-once-and-transactions.md)；RocketMQ 在分布式事务谱系中的位置见 [分布式事务专题](../distributed-systems/distributed-transactions.md) §6。

### 6.4 与本地消息表怎么选

- **依赖与存储**：事务消息绑定 RocketMQ、消息在 half topic；消息表 MQ 中立、消息在业务库。
- **扫描与代码**：事务消息靠 Broker 回查线程 + 两个回调；消息表靠自建定时任务（扫表压力）+ 一张表 + 投递任务。
- **可观测与兜底**：消息表在表里一目了然、可人工重投；事务消息要看 Broker 系统 topic / 日志，超限转存后需人工。
- **适用**：已有 RocketMQ、想少建表选事务消息；要求自主可控、需要人工干预选消息表。

---

## 7. 顺序消息：全局顺序与分区顺序

### 7.1 结论：只承诺「队列内有序」

**结论**：RocketMQ 的顺序单位是 **MessageQueue**。同一队列内消息按存储顺序投递、按消费成功顺序推进位点；跨队列不保证任何顺序。「分区顺序」= 同一业务 key 路由到同一队列；「全局顺序」= 把 topic 压成单队列，代价是并行度归零。

| 类型 | 做法 | 并行度 | 适用 |
| --- | --- | --- | --- |
| 全局顺序 | topic 读写队列数都为 1 | 1 | 极少数强顺序场景（配置变更、单号发号） |
| 分区顺序 | 按业务 key 选队列，队列数 = 并行度 | 队列数 | 订单、支付、物流等「同单有序、跨单可并行」 |
| 无序 | 轮询 / 故障规避选择 | 队列数 | 绝大多数场景 |

### 7.2 生产端（remoting）：MessageQueueSelector

接口只有一个方法（5.5.1 原文）：`MessageQueue select(List<MessageQueue> mqs, Message msg, Object arg)`，通过 `send(msg, selector, arg)` 传入。

```java
producer.send(msg, (mqs, m, orderNo) -> {
    List<MessageQueue> sorted = new ArrayList<>(mqs);
    sorted.sort(Comparator.comparingInt(MessageQueue::getQueueId)); // 让映射跨客户端稳定
    return sorted.get(Math.floorMod(orderNo.hashCode(), sorted.size()));
}, orderNo);
```

**为什么先排序**：`mqs` 是客户端从路由信息解析出的列表，不同生产者实例拿到的**顺序不保证一致**；直接用下标取模，同一 key 可能落到不同队列。按 `queueId` 排序后再取模，只要队列数不变，映射就稳定。

### 7.3 消费端：MessageListenerOrderly 与两层队列锁

```java
consumer.registerMessageListener((MessageListenerOrderly) (msgs, context) -> {
    for (MessageExt msg : msgs) {
        handle(msg);                       // 必须同步处理完
    }
    return ConsumeOrderlyStatus.SUCCESS;   // 成功才推进位点
});
```

`ConsumeMessageOrderlyService.ConsumeRequest#run`（5.5.1 核实，简化）：

```java
final Object objLock = messageQueueLock.fetchLockObject(this.messageQueue);
synchronized (objLock) {
    if (BROADCASTING.equals(messageModel)
        || this.processQueue.isLocked() && !this.processQueue.isLockExpired()) {
        // 逐条/小批消费；SUCCESS 才 commit，SUSPEND 则 makeMessageToConsumeAgain + 延迟重投
    } else {
        this.tryLockLaterAndReconsume(...);   // 拿不到 Broker 队列锁，稍后重试
    }
}
```

| 锁 | 位置 | 作用 |
| --- | --- | --- |
| 本地队列锁 | `MessageQueueLock`：`ConcurrentMap<MessageQueue, ConcurrentMap<Integer, Object>>` | 同一消费者进程内，一个队列同一时刻只有一个线程消费 |
| Broker 队列锁 | `lockMQPeriodically` → `RebalanceImpl#lockAll` | 集群模式下，一个队列同一时刻只属于组内一个消费者实例 |

`MessageQueueLock` 的键是 `MessageQueue` + `shardingKeyIndex`（默认 `-1`），类注释原文：*"Message lock, strictly ensure the single queue only one thread at a time consuming"*。

### 7.4 消费进度：成功才推进

| 返回状态 | 位点 | 后续 |
| --- | --- | --- |
| `SUCCESS` | `processQueue.commit()`，更新 offset | 继续取下一条 |
| `SUSPEND_CURRENT_QUEUE_A_MOMENT` | **不推进**，`makeMessageToConsumeAgain` | `submitConsumeRequestLater`，默认 1000ms 后重试 |
| `ROLLBACK`（非自动提交） | `processQueue.rollback()` | 同样延迟重试 |
| 监听器抛异常 / 返回 null | 视为 SUSPEND | 延迟重试 |
| `COMMIT` / `ROLLBACK`（自动提交模式） | 记 warn，按 SUCCESS 处理 | 兼容旧语义 |

`submitConsumeRequestLater` 把延迟**钳制在 10ms ~ 30000ms**；传 `-1` 时取 `DefaultMQPushConsumer#suspendCurrentQueueTimeMillis`，源码默认 **1000ms**。

### 7.5 Broker 侧：没有「顺序开关」

Broker 不为顺序消息做特殊编排：消息按到达顺序追加到 CommitLog，再按队列分发到 ConsumeQueue；同一队列的 ConsumeQueue 天然按 queueOffset 递增。所谓「顺序」是**生产端固定队列 + 消费端串行 + 位点只在成功后推进**三者共同的结果。存储细节见 [存储引擎专题](storage-engine-commitlog-and-consumequeue.md)。

### 7.6 5.x gRPC：MessageGroup

5.x gRPC 不用 `MessageQueueSelector`，改用**消息组**：

```java
Message message = messageBuilder.setTopic("fifo-topic")
    .setKeys("orderNo").setTag("TagA")
    .setMessageGroup("order-1001")     // 顺序的唯一依据
    .setBody(body).build();
producer.send(message);
```

| 要求 | 说明 |
| --- | --- |
| topic 类型 | 必须是 FIFO（`mqadmin updateTopic ... -a +message.type=FIFO`） |
| 生产者 | 同一 message group 必须**单生产者 + 串行发送**；多线程并发发送无法定序 |
| 消费者组 | 必须开启顺序投递（`mqadmin updateSubGroup ... -o true`），否则并发消费 |
| PushConsumer | 按存储顺序逐条回调，返回 `ConsumeResult.SUCCESS` 表示成功 |
| SimpleConsumer | 同一 group 内上一条未 ACK，`receive` 拿不到下一条 |
| 重试 | 有上限；重试期间后续消息等待（队头阻塞） |

gRPC 的 message group 由 Broker 映射到队列：同组消息进同一队列，生产端不需要知道队列数量。**这与 remoting 的 selector 是两套 API，不要混用。**

---

## 8. 顺序消息的失效场景

### 8.1 生产端

| 场景 | 是否破坏顺序 | 原因与对策 |
| --- | --- | --- |
| 多线程并发发送同一 key | **是** | 官方文档明确：多线程并发发送时无法确定线程间顺序；按 key 单线程或加锁 |
| 业务重试换了 key / arg | **是** | 重试必须复用同一个业务 key，selector 才能算出同一队列 |
| 队列数扩容 | **是（迁移窗口）** | `hash % size` 变化，同 key 落到新队列；停写迁移或双写过渡 |
| `mqs` 列表顺序不一致 | **是** | 不同客户端解析出的队列顺序可能不同；先按 queueId 排序再取模 |
| 异步发送多请求在途 | **可能** | 同一队列多个在途请求，失败重试会让完成顺序与发送顺序不一致；顺序场景用同步串行 |
| 使用普通 `send` 不加 selector | **是** | 默认路径会在多个队列 / Broker 间选择 |

### 8.2 发送失败会「换队列重试」吗（核实结论）

**不会——但代价是发送失败必须业务自己重试。**

5.5.1 的 `DefaultMQProducerImpl#sendSelectImpl` **没有重试循环**：`selector.select(...)` 只调用一次，解析出 `mq` 后只调用一次 `sendKernelImpl`，异常直接抛给调用方。对比普通发送 `sendDefaultImpl`：它有 `timesTotal` 重试循环，把 `lastBrokerName` 传给 `selectOneMessageQueue`，重试可能换 Broker/队列。

| 路径 | 是否自动重试 | 重试是否换队列 |
| --- | --- | --- |
| `sendDefaultImpl`（普通发送） | 是（`retryTimesWhenSendFailed`） | 可能换 Broker/队列 |
| `sendSelectImpl`（selector 发送） | **否** | 不涉及（只发一次） |
| 异步 selector 发送 | 底层 remoting 可能重试同一 Broker | 不重新调用 selector，但多个在途请求仍可能乱序 |

**结论**：顺序消息不会因为「客户端自动重试换队列」而乱序；真正的乱序来源是**业务重试换了 key**、**并发发送**、**异步在途**、**扩容改变映射**。业务重试务必复用同一 key 与同一 selector 逻辑。

### 8.3 主从切换与消费端

| 场景 | 影响 |
| --- | --- |
| Broker 主从切换（异步复制） | 可能丢最后一批消息，队列出现空洞——剩余消息仍有序，但业务「少了几条」；要求不丢需同步复制 + 对账 |
| 消费端自建线程池异步处理 | **破坏顺序**：返回 SUCCESS 时实际没处理完，位点已推进 |
| 批量消费多条后并发处理 | **破坏顺序**：官方文档明确，一次消费多条可能重复处理导致乱序 |
| 消费失败后跳过继续 | **破坏顺序**：位点越过失败消息 |
| rebalance | 短暂重复消费，但 Broker 队列锁保证同一时刻只有一个实例持有队列；顺序通常保持，重复靠幂等消化 |

### 8.4 事务消息与顺序消息不能叠加

| 约束 | 依据 |
| --- | --- |
| 事务消息只能发到 `MessageType=TRANSACTION` 的 topic | 官方文档「事务消息只能用于 MessageType 为 Transaction 的 Topic」 |
| 顺序消息（gRPC）只能用于 `MessageType=FIFO` 的 topic | 官方 FIFO 文档 |
| topic 类型是单值 | 二者互斥 |
| 事务 commit 是**重新写入**真实队列 | 写入位置由 commit 时刻决定，与原始顺序无关 |

即使绕过类型限制，commit 重写也会让消息在真实队列中的位置变化，顺序语义无法成立。**要顺序就不要用事务消息；要事务就接受无序，用业务版本号/状态机兜底。**

---

## 9. 顺序消息的可用性代价与替代方案

### 9.1 吞吐上限与热点

消费并行度 ≤ 队列数（集群模式下一个队列只给一个消费者）；单队列吞吐 ≈ 单线程处理能力（由 DB 写入、RPC 延迟决定）；扩容只能加队列（破坏 key 映射）或优化单条处理；全局顺序则队列数 = 1、吞吐 = 单线程。

热点 key（商家 ID、城市、租户 ID）会把单个队列打满而其他队列空闲。对策：选更细的 key（订单号而非商家 ID）、热点单独拆 topic/队列、业务允许时用「商家 ID + 订单号」组合 key。

### 9.2 队头阻塞：一条失败，全队列等待

```text
消费失败 → SUSPEND_CURRENT_QUEUE_A_MOMENT
        → makeMessageToConsumeAgain（消息回到 ProcessQueue）
        → submitConsumeRequestLater(1000ms，钳制 10~30000ms)
        → 重试；期间该队列后续消息全部等待
```

| 项 | 值 / 行为 | 说明 |
| --- | --- | --- |
| `suspendCurrentQueueTimeMillis` | `1000` | 失败后暂停当前队列多久再重试 |
| `maxReconsumeTimes` | `-1` | 顺序模式下 `-1` 解释为 `Integer.MAX_VALUE`（`DefaultMQPushConsumer` Javadoc 原文），**几乎无限重试** |
| 达到上限后的投递 | 客户端 `sendMessageBack` 构造新消息直接发到 `%RETRY%group` | `delayTimeLevel = 3 + reconsumeTimes`，不走 Broker 的 `consumerSendMsgBack` |
| 死信 | **活跃顺序消费组会进 `%DLQ%`** | 客户端把消息转投 `%RETRY%group`；Broker `SendMessageProcessor#handleRetryAndDLQ` 发现该组顺序锁未过期（或 `reconsumeTimes > maxReconsumeTimes`）时，直接把这条 retry 消息转 `%DLQ%group`；若组锁已过期（消费者离线 >60s），消息留在 `%RETRY%` 等重投。5.x gRPC 顺序消费达上限则显式 `ForwardMessageToDeadLetterQueue` |

**最危险的默认值**：顺序消费不显式设置 `maxReconsumeTimes` 时，毒丸消息会**永久阻塞该队列**（理论上要到 21 亿次才触发 `sendMessageBack`）。显式设置后，达到上限的消息转投 `%RETRY%`，Broker 通常因该组顺序锁未过期而直接把它转入 `%DLQ%`；生产仍要配 DLQ 告警与人工补偿，不能假设「一定进 DLQ」——消费者离线超过锁有效期时消息会留在重试队列。

### 9.3 重试、死信与替代方案

| 阶段 | 行为 |
| --- | --- |
| 消费失败（未超上限） | 消息回到 ProcessQueue，1s 后重试，队列阻塞 |
| 超过 `maxReconsumeTimes` | 客户端 `sendMessageBack` 构造新消息发到 `%RETRY%group`（`delayLevel = 3 + n`），不走 Broker 的 `consumerSendMsgBack`；但 Broker 在 retry topic 的普通发送路径上由 `handleRetryAndDLQ` 判定 |
| Broker 判定 | 该组顺序锁未过期（活跃消费者）或次数超限 → 直接转 `%DLQ%group`；组锁已过期（消费者离线）→ 留在 `%RETRY%` 反复重投，需监控兜底 |
| 顺序保证 | 进入重试队列后原队列继续处理后续消息——**失败消息被跳过，顺序在业务视角已断** |

「顺序 + 重试」本身就是矛盾：阻塞保顺序、牺牲可用性；跳过保可用性、牺牲顺序。工程上必须显式选择。这也是 remoting 顺序消费与并发消费最大的差异：并发消费走 `CONSUMER_SEND_MSG_BACK` → Broker `consumerSendMsgBack`，超限直接写 `%DLQ%`；顺序消费由客户端直发 `%RETRY%`，再经 Broker `handleRetryAndDLQ` 按「顺序锁是否未过期 + 重试次数」决定是否转 DLQ——两条路径最终都可能进 DLQ，但顺序消费多一次中转，且组锁过期时会滞留在重试队列；5.x gRPC 顺序消费则在达到上限时显式 `ForwardMessageToDeadLetterQueue`。

| 替代方案 | 做法 | 代价 |
| --- | --- | --- |
| 按 key 二次分发 | 消费端并发拉取，按 key 投递到内存队列，单线程消费每个 key | 位点提交与内存队列可靠性要自己设计；进程崩溃丢内存消息 |
| 状态机兜底 | 消息带版本号/状态，消费端拒绝旧状态 | 需要业务建模；不能替代「必须按序执行」 |
| 拆 topic | 热点业务独立 topic / 独立队列 | 运维复杂度上升 |
| 串行化到单库单行 | 用 DB 行锁/版本号保证同一聚合根串行 | 吞吐受 DB 限制 |
| 不用 MQ 保序 | 直接 RPC 同步调用，或业务表加锁 | 解耦性下降 |

**面试立场**：顺序消息是「用并行度换顺序」的交易。能接受「同 key 有序、跨 key 并行」就用分区顺序；要求全局顺序时先质疑需求，多数「全局顺序」其实是「同一聚合根有序」。

---

## 10. 示例代码：remoting 与 5.x gRPC

> 以下为教学代码，API 已按 5.5.1 核实，但未在真实集群编译运行；topic 类型、队列数、消费者组顺序属性需提前用 `mqadmin` 创建。

### 10.1 remoting 事务生产者 + TransactionListener

```java
ExecutorService checkExecutor = Executors.newFixedThreadPool(4);  // 回查线程池
TransactionMQProducer producer = new TransactionMQProducer("pg_order_tx");
producer.setNamesrvAddr("127.0.0.1:9876");
producer.setExecutorService(checkExecutor);        // 回查线程池，与业务隔离
producer.setTransactionListener(new OrderTransactionListener());
producer.start();

String orderNo = "ORDER-20261130-0001";
Message msg = new Message("order-tx", "OrderCreated", orderNo,
        ("{\"orderNo\":\"" + orderNo + "\"}").getBytes(StandardCharsets.UTF_8));
msg.putUserProperty("orderNo", orderNo);           // 回查与消费幂等都用它
producer.sendMessageInTransaction(msg, orderNo);

class OrderTransactionListener implements TransactionListener {
    @Override
    public LocalTransactionState executeLocalTransaction(Message msg, Object arg) {
        try {
            orderRepository.createOrderAndTxLog((String) arg, msg.getBody()); // 订单 + 流水同事务
            return LocalTransactionState.COMMIT_MESSAGE;
        } catch (DuplicateKeyException e) {
            return LocalTransactionState.COMMIT_MESSAGE;                  // 重复下单，业务已成功
        } catch (Exception e) {
            // 明确失败才回滚；不确定（超时/连接中断）返回 UNKNOW 等回查
            return LocalTransactionState.ROLLBACK_MESSAGE;
        }
    }
    @Override
    public LocalTransactionState checkLocalTransaction(MessageExt msg) {
        TxState state = txLogRepository.findState(msg.getUserProperty("orderNo"));
        if (state == TxState.COMMITTED) return LocalTransactionState.COMMIT_MESSAGE;
        if (state == TxState.ROLLED_BACK) return LocalTransactionState.ROLLBACK_MESSAGE;
        return LocalTransactionState.UNKNOW;                              // RUNNING 或查不到
    }
}
```

`TransactionMQProducer` 必须 `setTransactionListener`，否则抛 `MQClientException("TransactionListener is null")`；回查线程池不设置会默认生成，但生产建议隔离；回查里的 `findState` 必须查库。topic 必须是事务类型：

```bash
mqadmin updateTopic -n 127.0.0.1:9876 -t order-tx -c DefaultCluster -a +message.type=TRANSACTION
```

### 10.2 remoting 顺序生产与消费

```java
String orderNo = "ORDER-20261130-0001";
Message msg = new Message("order-events", "Paid", orderNo,
        "step-1".getBytes(StandardCharsets.UTF_8));
producer.send(msg, (mqs, m, arg) -> {                      // 同一 orderNo 命中同一队列
    List<MessageQueue> sorted = new ArrayList<>(mqs);
    sorted.sort(Comparator.comparingInt(MessageQueue::getQueueId));
    return sorted.get(Math.floorMod(arg.hashCode(), sorted.size()));
}, orderNo);

consumer.subscribe("order-events", "*");
consumer.registerMessageListener((MessageListenerOrderly) (msgs, context) -> {
    for (MessageExt m : msgs) handle(m);                   // 同步处理，不要再丢线程池
    return ConsumeOrderlyStatus.SUCCESS;
});
```

### 10.3 5.x gRPC 事务消息

以下示例按官方 5.x 事务消息文档的 Builder 形式编写：`setTransactionChecker`、`beginTransaction`、`send(message, transaction)`、`commit/rollback` 均已对照官方示例；`ClientServiceProvider.loadService()` 与 `TransactionResolution.UNKNOWN` 的具体写法可能随客户端版本略有差异，以官方 5.x 示例为准。

```java
ClientServiceProvider provider = ClientServiceProvider.loadService();
Producer producer = provider.newProducerBuilder()
        .setClientConfiguration(config)
        .setTopics("order-tx")                                 // 必须绑定 topic，供回查还原
        .setTransactionChecker(messageView -> {
            String orderNo = messageView.getProperties().get("orderNo");
            if (orderNo == null || orderNo.isEmpty()) return TransactionResolution.ROLLBACK;
            TxState state = txLogRepository.findState(orderNo);
            if (state == TxState.COMMITTED) return TransactionResolution.COMMIT;
            if (state == TxState.ROLLED_BACK) return TransactionResolution.ROLLBACK;
            return TransactionResolution.UNKNOWN;              // 进行中
        })
        .build();

Message message = provider.newMessageBuilder()
        .setTopic("order-tx").setKeys("ORDER-20261130-0001").setTag("OrderCreated")
        .addProperty("orderNo", "ORDER-20261130-0001").setBody("{}".getBytes()).build();

Transaction transaction = producer.beginTransaction();
producer.send(message, transaction);                           // 半消息
try {
    orderService.createOrderLocally("ORDER-20261130-0001");
    transaction.commit();
} catch (Exception e) {
    transaction.rollback();
}
```

| 维度 | remoting | 5.x gRPC |
| --- | --- | --- |
| 入口 / 半消息 | `TransactionMQProducer`；`sendMessageInTransaction` | `ProducerBuilder#setTransactionChecker`；`send(message, transaction)` |
| 本地事务回调 | `TransactionListener#executeLocalTransaction` | 业务自己执行，再 `commit/rollback` |
| 回查回调 / 结果 | `checkLocalTransaction(MessageExt)` / `LocalTransactionState` | `TransactionChecker#check(MessageView)` / `TransactionResolution` |
| topic 绑定 | 无 | **必须** `setTopics(...)`，否则回查无法还原 topic |
| 事务分支 | 无显式对象 | `Transaction` 接口（`commit` / `rollback`） |

### 10.4 5.x gRPC 顺序消息

```java
// 生产：message group 决定顺序；topic 必须是 FIFO
Message message = provider.newMessageBuilder()
        .setTopic("order-events-fifo").setKeys("ORDER-20261130-0001")
        .setMessageGroup("ORDER-20261130-0001")
        .setBody("step-1".getBytes()).build();
producer.send(message);

// 消费：PushConsumer 逐条回调，返回 SUCCESS 表示成功
PushConsumer consumer = provider.newPushConsumerBuilder()
        .setClientConfiguration(config)
        .setConsumerGroup("cg_order_events_fifo")
        .setSubscriptionExpressions(Collections.singletonMap("order-events-fifo", "*"))
        .setMessageListener(messageView -> {
            handle(messageView);                              // 同步处理
            return ConsumeResult.SUCCESS;
        })
        .build();
```

```bash
mqadmin updateTopic -n 127.0.0.1:9876 -t order-events-fifo -c DefaultCluster -a +message.type=FIFO
mqadmin updateSubGroup -n 127.0.0.1:9876 -g cg_order_events_fifo -c DefaultCluster -o true
```

---

## 11. 高频追问集

**Q1：半消息消费者能看到吗？** 不能。半消息被改写到 `RMQ_SYS_TRANS_HALF_TOPIC`，消费者订阅的是业务 topic；「不可见」是换了 topic，不是打删除标记。commit 时 Broker 还原真实 topic/queue **重新写一条**，消费者看到的是这条新消息。

**Q2：回查几次？间隔多少？** `transactionCheckMax` 默认 15 次；`transactionCheckInterval` 源码默认 30s（官网 5.0 参数页标注 60s，属文档口径；自建集群以 `BrokerConfig` 为准）；首次回查要等 `transactionTimeOut` 默认 6s 的免疫期。超过 15 次转存 `TRANS_CHECK_MAXTIME_TOPIC`；半消息年龄超过 `fileReservedTime`（72h）直接 skip。

**Q3：回查时本地事务还在执行怎么办？** 必须返回 `UNKNOW`（gRPC 是 `TransactionResolution.UNKNOWN`），让 Broker 下轮再查。官方文档明确警告：不要对进行中的事务返回 Commit/Rollback。本地事务经常超过 6s 时，可调大 `transactionTimeOut` 或设置自定义免疫期（`PROPERTY_CHECK_IMMUNITY_TIME_IN_SECONDS`），代价是可见延迟变大。

**Q4：事务消息能保证 exactly-once 吗？** 不能。它保证「本地事务成功 → 消息最终可见」，但半消息发送重试、commit 重试、消费重试都会产生重复；回查超限还可能丢消息。端到端是 at-least-once，去重靠消费端业务唯一键，兜底靠对账。

**Q5：事务消息和 Kafka 事务有什么区别？** RocketMQ 的事务边界是「发送方本地事务 + 一条消息」，通过 half + 回查把业务 DB 纳入协调；Kafka 的事务边界是「多分区写入 + 消费位点」，通过 TransactionCoordinator + 两阶段 marker + LSO 保证 Kafka 内部原子性，完全不感知业务 DB。前者解决 DB↔MQ，后者解决 Kafka↔Kafka，不能互相替代。

**Q6：事务消息支持延迟、批量、顺序吗？** 都不支持。5.5.1 的 `sendMessageInTransaction` 调用 `ensureNotDelayedForTransactional`，延迟消息直接抛「Transactional messages do not support delayed delivery」；只接收单条 `Message`；commit 是重新写入真实队列，位置由提交时刻决定。事务 topic（TRANSACTION）与 FIFO topic 类型互斥。

**Q7：回查超限的消息去哪了？** `DefaultTransactionalMessageCheckListener#resolveDiscardMsg` 把消息转存到系统 topic `TRANS_CHECK_MAXTIME_TOPIC`（queueId=0），不投递业务 topic，并打 error 日志。业务视角等价于回滚，但本地事务可能已提交——必须靠对账发现。

**Q8：本地消息表和事务消息怎么选？** 同构方案：消息表把「待发消息」放业务库，事务消息把「半消息」放 Broker。选事务消息的前提是已有 RocketMQ、能接受绑定、回查逻辑能查库；选消息表的好处是 MQ 中立、消息在表里可人工重投、可观测性好。

**Q9：顺序消息怎么保证？** 三件事缺一不可：生产端把同一业务 key 路由到同一队列（remoting `MessageQueueSelector` / gRPC `setMessageGroup`）；Broker 同队列按存储顺序投递；消费端 `MessageListenerOrderly` 用队列锁串行处理，且**成功才推进位点**（`SUCCESS` 才 commit，失败 `SUSPEND` 不推进）。同一 key 还必须单线程串行发送。

**Q10：顺序消息性能怎么优化？** 先接受「并行度 = 队列数」的天花板，然后：① 选细粒度 key（订单号），避免热点；② 优化单条处理（批量写 DB、异步化非关键步骤，但**不能**在 listener 内异步返回 SUCCESS）；③ 热点 key 单独拆 topic；④ 消费端按 key 二次分发做本地串行；⑤ 业务允许时用状态机/版本号替代严格顺序。

**Q11：顺序消息发送失败会乱序吗？** 5.5.1 的 `sendSelectImpl` 没有重试循环，selector 只调一次，失败直接抛给业务，因此**不会自动换队列重发**；普通发送 `sendDefaultImpl` 才有重试并可能换 Broker。真正的乱序来源是业务重试换了 key、多线程并发、异步在途、扩容改变映射。

**Q12：顺序消费失败会怎样？会阻塞多久？** `SUSPEND_CURRENT_QUEUE_A_MOMENT` → 消息回到 ProcessQueue → 延迟 `suspendCurrentQueueTimeMillis`（默认 1000ms，钳制 10~30000ms）后重试，期间整条队列阻塞。`maxReconsumeTimes` 默认 -1，顺序模式下解释为 `Integer.MAX_VALUE`，几乎无限重试——不显式配置会永久阻塞。

**Q13：事务消息在主从切换时会丢吗？** 可能。半消息的可靠性取决于复制方式：异步复制下主节点 ACK 后挂掉，未同步的半消息丢失，而生产者本地事务可能已提交，没有机制补发。核心链路用同步复制，并配 T+1 对账。half topic 本身是普通 topic，会随副本同步；新主接管后回查线程继续处理未决半消息。

**Q14：为什么事务消息 commit 后不保序？** commit 时 Broker 用 `buildTransactionalMessageFromHalfMessage` 还原真实 topic/queue 并**重新写入**，queueOffset 是提交时刻的新值。消息在真实队列中的位置由 commit 时间决定，与原始发送顺序无关；回查还会让消息延迟可见。要顺序就不要用事务消息。

**Q15：5.x gRPC 的顺序消息和 remoting 有什么不同？** remoting 用 `MessageQueueSelector` 让客户端选队列，消费端 `MessageListenerOrderly`；gRPC 用 `setMessageGroup` 让 Broker 按组路由，topic 必须是 FIFO，消费者组必须开顺序投递（`-o true`），PushConsumer 逐条回调、SimpleConsumer 上一条未 ACK 拿不到下一条。

---

## 12. 参考资料

**官方文档**

- 事务消息（5.x）：<https://rocketmq.apache.org/docs/featureBehavior/04transactionmessage/>
- 顺序消息（5.x）：<https://rocketmq.apache.org/docs/featureBehavior/03fifomessage/>
- 参数约束（5.x，注意与源码默认值的差异）：<https://rocketmq.apache.org/docs/introduction/03limits/>
- 4.x remoting 事务消息示例：<https://rocketmq.apache.org/docs/4.x/producer/06message5/>
- Releases（5.5.1 为 Latest）：<https://github.com/apache/rocketmq/releases>
- 源码标签：<https://github.com/apache/rocketmq/tree/rocketmq-all-5.5.1>

**源码锚点（均已对照 `rocketmq-all-5.5.1` 核实）**

| 锚点 | 模块 | 本文用途 |
| --- | --- | --- |
| `DefaultMQProducerImpl#sendMessageInTransaction` / `sendSelectImpl`；`TransactionMQProducer` / `TransactionListener` / `LocalTransactionState` | client | 2.2、3.4、4.2、5.2、8.2、10.1 |
| `MessageQueueSelector#select`；`ConsumeMessageOrderlyService`（`ConsumeRequest#run` / `processConsumeResult` / `submitConsumeRequestLater`）；`MessageQueueLock#fetchLockObject`；`DefaultMQPushConsumer`（`suspendCurrentQueueTimeMillis=1000`、`maxReconsumeTimes=-1`） | client | 7.2~7.4、9.2 |
| `TransactionalMessageBridge#parseHalfMessageInner / putHalfMessage / writeOp`；`TransactionalMessageUtil#buildTransactionalMessageFromHalfMessage` 及常量 | broker | 2.3、2.4、4.2 |
| `TransactionalMessageCheckService#run / onWaitEnd`；`TransactionalMessageServiceImpl#check / needDiscard / needSkip / putBackHalfMsgQueue / getOpMessage` | broker | 3.1、3.2、3.5、4.3 |
| `AbstractTransactionalMessageCheckListener#sendCheckMessage / resolveDiscardMsg`；`DefaultTransactionalMessageCheckListener#resolveDiscardMsg` | broker | 3.4~3.6 |
| `BrokerConfig`（`transactionTimeOut=6000`、`transactionCheckMax=15`、`transactionCheckInterval=30000`）；`MessageStoreConfig`（`fileReservedTime=72`、`transRocksDBEnable=false`） | common / store | 3.3、4.3 |
| `MessageConst`（`TRAN_MSG`、`REAL_TOPIC`、`REAL_QID`、`TRANSACTION_CHECK_TIMES`、`PGROUP`） | common | 4.2 |

**兄弟文档**

- [RocketMQ 常见面试题总结](summary.md)
- [架构与消息流转](architecture-and-message-flow.md)
- [存储引擎：CommitLog 与 ConsumeQueue](storage-engine-commitlog-and-consumequeue.md)
- [生产者与消息发送](producer-and-message-sending.md)
- [消费者与重平衡](consumer-and-rebalance.md)
- [延迟、重试与过滤](delay-retry-and-filtering.md)
- [可靠性、运维与选型](reliability-operations-and-selection.md)
- [分布式事务：从 2PC 到 Seata 与消息最终一致性](../distributed-systems/distributed-transactions.md)
- [幂等与去重：分布式系统的正确性防线](../distributed-systems/idempotency-and-dedup.md)
- [Kafka 消息语义：幂等、事务与 Exactly-Once](../kafka/exactly-once-and-transactions.md)

> 口径与未验证项：官网 5.0 文档的「回查间隔 60s / 半消息 4 小时」与 5.5.1 源码（30s / `fileReservedTime` 72h）不一致——4 小时属文档/云产品口径，开源代码没有该强制回滚定时器；72h 是 half topic 保留期，超期为 `needSkip` + 转存。本文以源码为准并在 3.3 标注；`escapeMessage` 在主从切换场景的完整语义未逐版本比对；示例代码未在真实集群编译运行。

---

## 附：一页速记

1. **事务消息只解决生产侧**：本地事务成功则消息最终可见，失败则永不投递；不管消费结果、不管第二个服务。
2. **流程**：half（`TRAN_MSG=true`）→ 写 `RMQ_SYS_TRANS_HALF_TOPIC`（queueId=0，保存 `REAL_TOPIC`/`REAL_QID`）→ 本地事务 → commit/rollback。
3. **commit 是重新写一条真实消息**（`buildTransactionalMessageFromHalfMessage` 还原 topic/queue），rollback 只写 op；两者都写 op（tag `"d"`，body 是 half 的 queueOffset 列表）。
4. **Broker 没有事务状态表**：half 是否有 op 标记就是「已决」，真实状态在生产者本地事务里。
5. **回查**：按 `transactionCheckInterval`（源码 30s，文档 60s）扫描；免疫期 `transactionTimeOut` 6s；最多 `transactionCheckMax` 15 次；超限转存 `TRANS_CHECK_MAXTIME_TOPIC`，年龄超 `fileReservedTime` 72h 直接 skip。
6. **回查纪律**：查库、无状态、执行中返回 `UNKNOW`；「查不到」不等于「已回滚」，用事务流水三态。
7. **事务边界**：at-least-once、消费失败仍走重试/DLQ、不支持延迟/批量/顺序、主从异步复制可能丢 half、group 全灭无法回查。
8. **与 Kafka 事务**：RocketMQ 管 DB↔MQ（回查），Kafka 管 Kafka↔Kafka（两阶段 marker + LSO + offset），不能互相替代。
9. **顺序单位是队列**：全局顺序 = 单队列（并行度 1）；分区顺序 = 同 key 同队列（并行度 = 队列数）。
10. **remoting**：`MessageQueueSelector` 选队列（先按 queueId 排序再取模）；`MessageListenerOrderly` 消费。
11. **两层锁**：本地 `MessageQueueLock`（一队列一线程）+ Broker 队列锁（一组一实例）；`SUCCESS` 才 commit，失败 `SUSPEND` 不推进。
12. **gRPC**：`setMessageGroup` + FIFO topic + 消费者组 `-o true`；同组单生产者串行发送。
13. **失效场景**：多线程并发发送、业务重试换 key、异步在途、扩容改映射、消费端自建线程池、批量消费、事务消息叠加。
14. **5.5.1 的 `sendSelectImpl` 没有重试循环**——不会自动换队列重发，但失败要业务自己重试且必须复用同一 key。
15. **代价**：单队列吞吐上限、热点倾斜、队头阻塞（`suspendCurrentQueueTimeMillis` 默认 1000ms，钳制 10~30000ms）、`maxReconsumeTimes=-1` 在顺序模式下等于无限重试（必须显式设置）；remoting 顺序超限转投 `%RETRY%`，Broker 对活跃顺序组直接转 `%DLQ%`，组锁过期则滞留重试队列。
16. **顺序与重试天然矛盾**：阻塞保顺序、跳过保可用；工程上按业务选，并用状态机/版本号兜底。

> 事务消息买的是「本地事务与消息不撕裂」，顺序消息买的是「同 key 串行」，两者都用**并行度或一致性窗口**付账——先确认业务真正需要哪一半，再决定要不要付这笔账。

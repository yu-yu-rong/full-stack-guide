# Kafka 消费者、消费组与重平衡

> 一句话概括：Kafka 用「消费组 + 分区独占分配」把一条 topic 的负载切给多个消费者，用「重平衡」在成员变化时重新切分；
> 经典协议的重平衡是一场全员停顿的集合仪式，而 4.0 GA 的 KIP-848 把它改造成「服务端算目标分配 + 各成员增量收敛」的异步过程——理解这两代协议的机制差异，以及 offset 提交与处理顺序的排列组合，就掌握了消费端几乎所有线上问题的钥匙。

预计阅读时间：大约 85 分钟

所属主题：[Kafka 常见面试题总结](summary.md)

**版本基线**：本文以 Apache Kafka 4.x（4.0 ~ 4.4，仅 KRaft）为基线。参数默认值与源码锚点已对照 apache/kafka GitHub `4.0` 分支源码（`ConsumerConfig`、`GroupCoordinatorConfig`、`ConsumerCoordinator`、`AbstractCoordinator`、`AsyncKafkaConsumer`、`GroupMetadataManager` 等）与官方文档核实；KIP-848 新消费组协议自 4.0 起 GA，经典（classic）协议在 4.x 中仍然完整支持。个别未能在线核验的实现细节在文中与「参考资料」中明确标注。

---

## 0. 阅读路线

| 读者 | 建议阅读 | 关注点 |
| --- | --- | --- |
| 初级 / 刚接触 Kafka | 第 1 章、第 4 章、第 7 章浅层题 | 消费组是什么、poll 循环怎么写、自动提交为什么会丢/重 |
| 中级 / 日常开发 | 全部，重点 2.3 ~ 2.7、3.2 ~ 3.4、4.2 ~ 4.5 | 经典重平衡全流程、cooperative 与静态成员、手动提交姿势、seek 重放 |
| 高级 / 准备面试与排查 | 2.7、3.3、3.6、第 5 章、第 6 章 | generation 防脑裂、增量 reconciliation、新线程模型、频繁 rebalance 排查、多线程消费 |
| 资深 / 做技术选型 | 3.7 ~ 3.9、5.3、6.4、第 7 章深层题 | classic → consumer 升级路径与限制、消费语义选型、worker 池方案设计 |

目录：

1. 消费模型：消费组、独占分配与 poll 循环
2. 重平衡：触发、代价与经典协议
3. KIP-848 新消费组协议（4.0 GA）
4. offset 管理：提交时机决定语义
5. 消费语义与幂等消费
6. 边界与排查：频繁 rebalance、lag、poison pill、多线程消费
7. 高频追问集
8. 参考资料
9. 附：一页速记

---

## 1. 消费模型：消费组、独占分配与 poll 循环

### 1.1 消费组与分区独占分配

**结论**：同一个消费组（consumer group）内，一个分区在任一时刻最多被一个成员消费；不同消费组之间互不影响，各自独立消费全量数据。分区数是组内并行度的上限。

**机制**：

- 组内分配由 group coordinator 管理。coordinator 是某个 broker：`group.id` 哈希后对 `__consumer_offsets` 的分区数（默认 50，`offsets.topic.num.partitions`）取模，落到哪个分区，该分区的 leader broker 就是这个组的 coordinator。`__consumer_offsets` 本身的存储与 compact 机制见 [log-storage-and-index.md](log-storage-and-index.md)。
- 成员通过 `subscribe(topics)` 加入组，coordinator 触发重平衡把分区切给各成员；每个成员只 fetch 自己名下的分区。
- 消费者多于分区数时，多出来的成员分不到任何分区，处于空转状态——**加机器不会超过分区数的并行度**。
- 不用组管理也可以消费：`assign(partitions)` 手动指定分区，不参与重平衡、没有组协调，适合精确控制分区与位点的场景（如重放工具、测试）。

| 维度 | `subscribe` | `assign` |
| --- | --- | --- |
| 组管理 / 重平衡 | 有，coordinator 自动分配 | 无，手动指定分区 |
| 分区数变化 | 自动感知并重新分配 | 不感知，需自行处理 |
| 自动提交 | 可用（`enable.auto.commit`） | 无 `group.id` 时强制关闭自动提交（`ConsumerConfig` 后处理逻辑） |
| offset 存储 | 按 group 存入 `__consumer_offsets` | 可手动 commit 到自定义 group，或完全自管位点 |
| 典型场景 | 在线业务消费 | 位点重放、分区级工具、精确控制 |

**边界/代价**：独占分配意味着「组内有序」只能保证到分区级——同一分区内消息按 offset 顺序被一个成员处理；跨分区无顺序保证。需要业务顺序时，用 key 把相关消息路由到同一分区（见 [producer-and-partitioning.md](producer-and-partitioning.md)）。

**实践/追问**：面试常问「消费者数 > 分区数会怎样」——答案是多余成员空闲，且它们仍参与心跳与重平衡，白白增加协调开销。扩容消费者之前先扩分区。

### 1.2 poll 循环与经典双线程模型

**结论**：`KafkaConsumer` 不是线程安全的（除 `wakeup()` 外所有方法都必须在同一线程调用）；经典实现是「应用线程跑 poll 循环 + 后台心跳线程保活」的双线程模型。

**机制**：经典协议下，`KafkaConsumer#poll` 内部委托 `ConsumerCoordinator#poll` 做组管理家务（更新订阅元数据、执行 offset commit 回调、触发自动提交），再走 fetch 路径取数据。心跳由 `AbstractCoordinator` 的内部类 `HeartbeatThread`（线程名前缀 `kafka-coordinator-heartbeat-thread`）独立发送，与 poll 所在线程通过 `synchronized (AbstractCoordinator.this)` 共享状态。4.0 源码中 `HeartbeatThread#run` 的主循环（节选）：

```java
// AbstractCoordinator.HeartbeatThread#run（4.0，节选）
synchronized (AbstractCoordinator.this) {
    if (closed) return;
    if (!enabled) { AbstractCoordinator.this.wait(); continue; }
    ...
    client.pollNoWakeup();
    long now = time.milliseconds();
    if (coordinatorUnknown()) {
        ... lookupCoordinator();
    } else if (heartbeat.sessionTimeoutExpired(now)) {
        markCoordinatorUnknown("session timed out without receiving a heartbeat response");
    } else if (heartbeat.pollTimeoutExpired(now)) {
        handlePollTimeoutExpiry();
    } else if (!heartbeat.shouldHeartbeat(now)) {
        AbstractCoordinator.this.wait(rebalanceConfig.retryBackoffMs);
    } else {
        heartbeat.sentHeartbeat(now);
        final RequestFuture<Void> heartbeatFuture = sendHeartbeatRequest();
        ...
    }
}
```

注意两个超时检查都在**心跳线程**里做：session 超时意味着「太久没收到心跳响应」，标记 coordinator 未知并重新发现；poll 超时意味着「应用线程太久没调 poll」，走 `handlePollTimeoutExpiry()`（见 1.3）。

一个最小可用的 poll 循环（手动提交版本，语义分析见第 4 章）：

```java
Properties props = new Properties();
props.put(ConsumerConfig.BOOTSTRAP_SERVERS_CONFIG, "broker1:9092,broker2:9092");
props.put(ConsumerConfig.GROUP_ID_CONFIG, "order-service");
props.put(ConsumerConfig.ENABLE_AUTO_COMMIT_CONFIG, "false");
props.put(ConsumerConfig.AUTO_OFFSET_RESET_CONFIG, "earliest");
props.put(ConsumerConfig.MAX_POLL_RECORDS_CONFIG, "200");

try (KafkaConsumer<String, String> consumer = new KafkaConsumer<>(props)) {
    consumer.subscribe(List.of("orders"));
    while (running) {
        ConsumerRecords<String, String> records = consumer.poll(Duration.ofMillis(500));
        for (ConsumerRecord<String, String> r : records) {
            handle(r);                       // 业务处理：必须幂等，见第 5 章
        }
        consumer.commitSync();               // 先处理后提交：at-least-once
    }
}
```

**边界/代价**：

- 多线程同时调 `poll`/`commit` 会抛 `ConcurrentModificationException`（新实现用 `acquire()`/`release()` 轻量锁显式检测，见 3.6）。想在多线程里消费，正确姿势是「单线程 poll + worker 池处理」，见 6.4。
- `wakeup()` 是唯一线程安全的方法，用于从另一个线程打断阻塞中的 poll（优雅停机常用）。
- poll 线程里做重活（同步 RPC、慢 SQL）会挤占心跳与下次 poll 的时间预算，是频繁 rebalance 的头号来源。

**实践/追问**：「为什么消费者设计成单线程 poll？」期望答案见第 7 章 Q1：简化线程安全模型、让位点推进与处理顺序天然一致、把并发交给业务侧按需设计；fetch 本身是批量 + 预取的，单线程 poll 并不等于低吞吐。

### 1.3 四个关键参数：各管一段超时

**结论**：`session.timeout.ms` 管「成员还活着吗」，`heartbeat.interval.ms` 管「多久报一次平安」，`max.poll.interval.ms` 管「应用还在正常消费吗」，`max.poll.records` 管「一次 poll 最多拿多少条」。四者职责不同，超时后果也不同。

以下默认值均核实自 4.0 分支 `ConsumerConfig.java` 与 `GroupCoordinatorConfig.java`：

| 参数 | 默认值 | 职责 | 超时/越界后果 |
| --- | --- | --- | --- |
| `session.timeout.ms` | 45000（45s） | 成员与 coordinator 的会话保活；须在 broker 的 `group.min.session.timeout.ms`（6000）~ `group.max.session.timeout.ms`（1800000）之间 | coordinator 判定成员死亡，踢出组并触发重平衡 |
| `heartbeat.interval.ms` | 3000（3s） | 心跳发送间隔，经验值 ≤ session 超时的 1/3 | 本身不超时；间隔过大导致 session 超时误判 |
| `max.poll.interval.ms` | 300000（5min） | 两次 poll 之间的最大间隔，即「处理一批消息的时间预算」 | 心跳线程判定应用卡死：动态成员主动 LeaveGroup，触发重平衡；静态成员不发 LeaveGroup，等 session 超时才被踢 |
| `max.poll.records` | 500 | 单次 poll 返回的最大记录数（不影响 fetch 拉取量，只影响返回给应用的批量） | 不超时，但批量越大，处理完一批的耗时越长，越容易撞 poll 超时 |

poll 超时的处理逻辑在 4.0 源码中可以直接读到（`AbstractCoordinator#handlePollTimeoutExpiry` → `maybeLeaveGroup`）：

```java
// AbstractCoordinator#handlePollTimeoutExpiry（4.0，节选）
log.warn("consumer poll timeout has expired. ... max.poll.interval.ms ...");
maybeLeaveGroup("consumer poll timeout has expired.");

// maybeLeaveGroup 内部：只有动态成员才发 LeaveGroup
if (isDynamicMember() && !coordinatorUnknown() &&
    state != MemberState.UNJOINED && generation.hasMemberId()) {
    // 发送 LeaveGroupRequest ...
}
resetGenerationOnLeaveGroup();
```

**机制推演**：一条消息的处理预算 ≈ `max.poll.interval.ms / max.poll.records`。默认配置下是 300000 / 500 = 600ms/条。如果单条处理要 1s，500 条就要 500s > 5min，必然 poll 超时——**这不是 Kafka 的 bug，是预算超支**。解法要么调小 `max.poll.records`，要么调大 `max.poll.interval.ms`，要么把处理挪出 poll 线程（6.4）。

**边界/代价**：

- session 超时与 poll 超时是两条独立的死亡判定线：心跳线程活着但应用卡死 → poll 超时；应用正常但网络断/GC 停顿 → session 超时。排查时先分清是哪条线（6.1）。
- **KIP-848 新协议下 `session.timeout.ms` 与 `heartbeat.interval.ms` 改由服务端控制**，客户端设置这两个参数会直接抛 `ConfigException`（`ConsumerConfig` 中 `CONSUMER_PROTOCOL_UNSUPPORTED_CONFIGS` 显式列出它们与 `partition.assignment.strategy`）；`max.poll.interval.ms` 仍由客户端配置并上报给服务端（3.5）。

**实践/追问**：「处理慢导致反复 rebalance 怎么办」是高频场景题，完整排查链见 6.1；追问方向：为什么静态成员 poll 超时不立即踢出（2.5）。

---

## 2. 重平衡：触发、代价与经典协议

### 2.1 触发条件

**结论**：重平衡（rebalance）= 组内分区所有权的重新分配。触发源归为三类：成员变更、订阅变更、分区数变更。

| 类别 | 具体事件 | 说明 |
| --- | --- | --- |
| 成员变更 | 新成员加入；成员正常关闭（LeaveGroup）；成员崩溃或 session 超时；poll 超时被踢 | 滚动发布、扩缩容、OOM、长 GC 都会触发 |
| 订阅变更 | `subscribe` 的 topic 集合变化；正则订阅匹配到新 topic；订阅 topic 的元数据变化 | 正则订阅在经典协议由客户端匹配，新协议改由服务端匹配（3.7） |
| 分区数变更 | 订阅 topic 扩分区 | 分区只能增不能减；新分区需要分配给成员 |

此外 coordinator 自身故障（`__consumer_offsets` 分区 leader 切换）会让成员重新发现 coordinator 并 rejoin，表现也是一轮重平衡。

### 2.2 代价：为什么大家怕 rebalance

**结论**：经典 eager 协议下，重平衡是 stop-the-world 的：全组所有成员先交出全部分区，等分配完成才能继续消费。

三重代价：

1. **消费停顿**：从第一个成员发起 JoinGroup 到最后一个成员拿到分配，全组停摆。组越大、成员越慢（`max.poll.interval.ms` 越大），停顿窗口越长——rebalance 超时上限取成员的 rebalance timeout（≈ `max.poll.interval.ms`，默认 5min），极端情况一轮重平衡能拖到分钟级。
2. **重复消费**：成员处理完但尚未提交 offset 的消息，分区易主后会被新 owner 从上次提交位点重新拉取。重平衡越频繁，重复越多——这是「消费必须幂等」的直接原因（第 5 章）。
3. **处理中断**：正在处理到一半的批次被 revoke，业务侧若没有清理逻辑（回滚半成品、释放锁），会留下脏状态。`ConsumerRebalanceListener#onPartitionsRevoked` 就是留给业务做收尾的钩子。

cooperative 协议与 KIP-848 依次削减了第 1 项（见 2.4、第 3 章），但**只要分区会易主，第 2、3 项就永远存在**——幂等与收尾逻辑不可省略。

### 2.3 经典协议全流程：JoinGroup / SyncGroup / Heartbeat / LeaveGroup

**结论**：经典协议把「谁来算分配」放在客户端——coordinator 只组织集合与分发结果，leader consumer 负责计算分配方案。

```mermaid
sequenceDiagram
    participant C1 as 成员 C1（leader）
    participant GC as GroupCoordinator
    participant C2 as 成员 C2（follower）
    Note over GC: 触发：新成员加入 / 心跳收到 REBALANCE_IN_PROGRESS
    C1->>GC: JoinGroup（订阅信息, generation）
    C2->>GC: JoinGroup（订阅信息）
    Note over GC: PreparingRebalance：等所有已知成员到齐<br/>（超时上限 = rebalance timeout）
    GC-->>C1: JoinGroup 响应：你是 leader + 全体成员订阅
    GC-->>C2: JoinGroup 响应：你是 follower
    Note over C1: 客户端执行 assignor.assign()<br/>算出每个成员的分区方案
    C1->>GC: SyncGroup（携带全组分配方案）
    C2->>GC: SyncGroup（空，等结果）
    Note over GC: CompletingRebalance：generation + 1
    GC-->>C1: SyncGroup 响应：你的分配
    GC-->>C2: SyncGroup 响应：你的分配
    Note over C1,C2: Stable：各自 onPartitionsAssigned，恢复消费
    loop 每 heartbeat.interval.ms
        C1->>GC: Heartbeat
        GC-->>C1: OK / REBALANCE_IN_PROGRESS（则重新 JoinGroup）
    end
```

源码锚点（4.0 客户端，均已核实）：

- 入组主循环：`AbstractCoordinator#ensureActiveGroup` → `joinGroupIfNeeded` → `initiateJoinGroup`（发送 JoinGroup，状态置 `PREPARING_REBALANCE`）；JoinGroup 响应后状态转 `COMPLETING_REBALANCE` 并启用心跳线程，SyncGroup 成功后转 `STABLE`。
- leader 计算分配：`ConsumerCoordinator#onLeaderElected`，核心一行是 `assignor.assign(metadata.fetch(), new GroupSubscription(subscriptions)).groupAssignment()`；follower 走 `onJoinFollower` 发空 SyncGroup。
- 订阅与分配的序列化：`ConsumerProtocol#serializeSubscription`（协议类型 `ConsumerProtocol.PROTOCOL_TYPE = "consumer"`）。
- 重平衡回调：`ConsumerCoordinator#onJoinPrepare`（revoke 侧）与 `#onJoinComplete`（assign 侧），见 2.4。
- 服务端：core 模块（Scala）的 `kafka.coordinator.group.GroupCoordinator` 与 `GroupMetadataManager` 负责收 JoinGroup/SyncGroup、维护组状态机（PreparingRebalance → CompletingRebalance → Stable）与 generation 递增。*注：经典服务端的方法级锚点本轮未逐一在线核验，此处仅给类级引用。*

**边界/代价**：

- 「等所有成员到齐」是全局同步屏障：任何一个成员处理慢、迟迟不 rejoin，全组都要等它（直到 rebalance timeout 把它踢掉）。这是经典协议慢的结构性根源。
- leader 是普通消费者进程：分配计算消耗客户端 CPU，leader 崩溃则本轮重平衡作废重来。
- `group.initial.rebalance.delay.ms`（默认 3000）让组的首次重平衡延迟一小段时间，攒齐启动中的成员，减少启动风暴下的连续 rebalance。

**实践/追问**：追问「为什么分配放客户端而不是服务端」——历史原因是保持 broker 轻量、允许用户自定义 assignor；代价是协议复杂与全局屏障，KIP-848 正是把这笔账反过来算（第 3 章）。

### 2.4 eager → cooperative：KIP-429 增量重平衡（2.4+）

**结论**：eager 协议每轮重平衡 revoke 全部分区；cooperative（KIP-429）只 revoke「需要易主」的分区，其余分区全程继续消费。

**机制**：cooperative 把一轮重平衡拆成两轮：

1. 第一轮：成员带着「当前 owned partitions」信息 JoinGroup；assignor（`CooperativeStickyAssignor`）算出目标分配，各成员只 revoke 目标中不再属于自己的分区，然后**立即再次 JoinGroup**；
2. 第二轮：把第一轮释放出来的分区分配给新 owner。

4.0 源码中两种协议的差异就在 `ConsumerCoordinator#onJoinPrepare` 的分支里（节选）：

```java
// ConsumerCoordinator#onJoinPrepare（4.0，节选）
switch (protocol) {
    case EAGER:        // 全量 revoke
        revokedPartitions.addAll(subscriptions.assignedPartitions());
        exception = rebalanceListenerInvoker.invokePartitionsRevoked(revokedPartitions);
        subscriptions.assignFromSubscribed(Collections.emptySet());
    case COOPERATIVE:  // 只 revoke 订阅中已不存在的 topic 的分区
        revokedPartitions.addAll(ownedPartitions.stream()
            .filter(tp -> !subscriptions.subscription().contains(tp.topic())) ...);
        ...
}
```

而 `#onJoinComplete` 中，cooperative 成员拿到新分配后若发现自己还持有「应易主」的分区，会先 revoke 差集并 `requestRejoin("need to revoke partitions and re-join")`——这就是第二轮的由来。

**边界/代价**：

- cooperative 不是零停顿：被移动的分区仍要经历 revoke → 重新 assign，期间这些分区暂停消费；「不停顿」的只是未移动的分区。
- 两轮 JoinGroup 意味着协议交互次数变多，但每轮影响面小，总停顿时间通常远小于 eager。
- 从 eager 升级到 cooperative 需要滚动升级且中间态兼容（默认策略列表同时含两种 assignor 就是为此，见 2.6）。

**实践**：启用 cooperative 只需把策略设为单一的 `CooperativeStickyAssignor`：

```properties
partition.assignment.strategy=org.apache.kafka.clients.consumer.CooperativeStickyAssignor
```

### 2.5 静态成员：KIP-345 与 group.instance.id

**结论**：给消费者配置固定的 `group.instance.id` 后，成员在 session 超时内重启**不触发重平衡**——coordinator 把分区给它留着。

**机制**：

- 动态成员（默认）：每次入组分配临时 `member.id`，关闭即 LeaveGroup，立刻触发重平衡。滚动发布 N 个实例 = 2N 轮重平衡。
- 静态成员：`group.instance.id` 是稳定身份。短暂离开（重启、发布）后以同一 instance id 重新 JoinGroup，coordinator 直接归还它原有的分配，不触发重平衡。
- poll 超时时静态成员也特殊：1.2 节源码已见 `maybeLeaveGroup` 只对 `isDynamicMember()` 生效——静态成员 poll 超时后不发 LeaveGroup，coordinator 要等 session 超时才踢它。这给了卡住的进程「缓过来继续消费」的机会，代价是故障检测变慢。
- 新协议同样支持静态成员：`ConsumerGroupHeartbeat` 携带 `InstanceId`，临时离开用 member epoch = -2 表达，session 超时内以同一 instance id 回归即恢复分配；若旧成员还在组内就有新成员用同一 instance id 加入，报 `UNRELEASED_INSTANCE_ID`（KIP-848 设计文档，已核实）。

**边界/代价**：

- instance id 必须全局唯一且稳定（常用 StatefulSet 序号、主机名+序号）；两个进程配同一 id 会互相 fencing（经典协议 `FencedInstanceIdException`）。
- 「重启不 rebalance」的前提是**重启耗时 < session.timeout.ms**（默认 45s）。发布慢于这个窗口，照样触发。
- 静态成员不解决「成员真的死了」的场景——那本来就该 rebalance。

**实践/追问**：K8s 滚动发布 + 静态成员 + cooperative 是经典协议下抑制 rebalance 风暴的标准组合；追问「为什么静态成员 poll 超时不立即踢」——为了区分「进程卡住但会恢复」与「进程已死」，用 session 超时做最终裁决。

### 2.6 客户端 assignor 对比

**结论**：经典协议的分配策略是客户端插件（`ConsumerPartitionAssignor`），四种内置策略在「均衡性、粘性、co-partition、协议」四个维度上取舍不同。

| assignor | 分配方式 | 均衡性 | 粘性（少移动） | co-partition | 协议 |
| --- | --- | --- | --- | --- | --- |
| `RangeAssignor` | 按 topic 逐个切连续区间：`n = 分区数/成员数`，余数分给前几个成员 | 单 topic 均衡；多 topic 时余数累积，头部成员偏重 | 无 | 支持（同分区号对齐） | eager |
| `RoundRobinAssignor` | 所有订阅 topic 的分区打散轮询分发 | 全局均衡 | 无 | 不支持 | eager |
| `StickyAssignor` | 均衡前提下尽量保留上一轮分配 | 均衡 | 强 | 尽量保持 | eager |
| `CooperativeStickyAssignor` | 与 Sticky 同目标，但按 cooperative 协议增量执行 | 均衡 | 强 | 尽量保持 | eager + cooperative |

两个容易忽略的事实（核实自 4.0 `ConsumerConfig` 与 `ConsumerCoordinator` 构造器）：

1. **默认策略列表是 `[RangeAssignor, CooperativeStickyAssignor]`**（KIP-726 起），但协议取所有 assignor 支持协议的**交集**（`supportedProtocols.retainAll(...)`），Range 只支持 eager，所以默认配置实际跑的是 **eager + Range**。想用 cooperative 必须显式只配 `CooperativeStickyAssignor`（2.4）。
2. 策略由 coordinator 在 JoinGroup 阶段按全体成员共同支持的集合选出（默认列表下即第一个 Range），leader 只负责执行服务端选定的策略（`lookupAssignor`）；滚动升级时列表里同时保留新旧策略就是为了协商兼容。

**边界/代价**：Sticky 系为了少移动分区，计算复杂度显著高于 Range/RoundRobin（大组时 leader 计算耗时可观）；Range 的多 topic 倾斜在「一个组订阅几十个 topic」时很明显。

**实践/追问**：「流式 join 两个 topic 该选谁」——Range（co-partition：同分区号落到同一成员，本地 join）；「只想要均衡」——RoundRobin 或 Sticky；「新协议下还有这些吗」——没有，客户端 assignor 在 KIP-848 中被移除，见 3.4。

### 2.7 generation 与防脑裂

**结论**：每完成一轮重平衡，组的 `generationId` 加 1；成员的一切组内请求（Heartbeat、OffsetCommit 等）都携带 `(generationId, memberId)`，旧代际的请求被拒绝——这就是 fencing（防僵尸成员）。

**机制**：

- 客户端用 `AbstractCoordinator.Generation`（`generationId + memberId + protocolName` 三元组）记录当前代际；JoinGroup 响应后更新。
- 场景：成员 A 长 GC 被 session 超时踢出，分区已分给 B；A 苏醒后继续用旧 generation 提交 offset → coordinator 返回 `ILLEGAL_GENERATION` / `UNKNOWN_MEMBER_ID`，A 的提交失败并被强制 rejoin。没有这道闸，A 会把 B 正在消费的分区位点覆盖掉。
- 4.0 源码中 `AbstractCoordinator#joinGroupIfNeeded` 的失败分支对 `UnknownMemberIdException | IllegalGenerationException | RebalanceInProgressException` 直接 `continue` 重新入组，与上述语义一致。
- 新协议用 member epoch 替代 generation 做同样的事（3.3），错误码换成 `FENCED_MEMBER_EPOCH`。

**边界/代价**：fencing 只保护「组内元数据操作」（提交位点、心跳）。僵尸成员在发现自己被 fence 之前仍可能从 broker fetch 到数据（fetch 不带 generation）——所以**业务幂等是最后一道防线**，fencing 不能替代它。

**实践/追问**：「重平衡期间旧消费者还在处理消息怎么办」——它处理完也提交不上去（generation 已过期），这批消息会被新 owner 重复消费；`onPartitionsRevoked`/`onPartitionsLost` 里应停止处理并清理状态。

---

## 3. KIP-848 新消费组协议（4.0 GA）

### 3.1 经典协议慢在哪

**结论**：经典协议的慢是结构性的——全局同步屏障 + 客户端计算 + 多 RPC 往返。KIP-848 把这三点全部反转。

| 经典协议的结构性开销 | KIP-848 的反转 |
| --- | --- |
| 等所有成员 JoinGroup 到齐才开始算分配（全局屏障） | 服务端收到心跳即算目标分配，成员各自增量收敛，无全局屏障 |
| leader consumer 计算分配，再经 SyncGroup 分发（两跳） | coordinator 本地计算，随心跳响应直接下发（零额外 RPC） |
| JoinGroup + SyncGroup + Heartbeat + LeaveGroup 四种 RPC | 单一 `ConsumerGroupHeartbeat` RPC 承担全部职责 |
| eager 全量 revoke；cooperative 也要两轮 JoinGroup | 只 revoke 易主分区，revoke 与 assign 在成员间流水化重叠 |
| 客户端各配各的 session/heartbeat，易错 | 服务端统一控制超时并随心跳下发 |

### 3.2 单一 RPC 与三个 epoch

**结论**：新协议只有一个组管理 RPC——`ConsumerGroupHeartbeat`（apiKey 68，核实自 4.0 消息 schema）。加入、保活、上报订阅与持有分区、领取分配、离开，全靠它。

请求关键字段（KIP-848 设计文档，已核实）：`MemberId`、`MemberEpoch`、`InstanceId`（静态成员）、`RebalanceTimeoutMs`、`SubscribedTopicNames` / `SubscribedTopicRegex`、`ServerAssignor`、`TopicPartitions`（当前持有分区）。语义约定：

- `MemberEpoch = 0`：请求加入（或 fenced 后重新加入）；
- `MemberEpoch = -1`：永久离开（动态成员，替代 LeaveGroup）；
- `MemberEpoch = -2`：静态成员临时离开，session 超时内可回归（客户端锚点：`ConsumerMembershipManager#leaveGroupEpoch` 按有无 `groupInstanceId` 选择 `LEAVE_GROUP_STATIC_MEMBER_EPOCH` / `LEAVE_GROUP_MEMBER_EPOCH`，已核实）；
- 首次心跳或出错后的心跳必须携带全量字段，让服务端重建完整状态。

响应关键字段（核实自 4.0 `ConsumerGroupHeartbeatResponse.json`）：`MemberId`、`MemberEpoch`、`HeartbeatIntervalMs`（服务端下发的心跳间隔）、`Assignment.TopicPartitions`（可立即使用的目标分区）。*注：KIP 原文设计中的 `PendingTopicPartitions`、`ShouldComputeAssignment` 等字段在 4.0 GA 实现中已不存在——客户端计算分配的入口被整体移除（3.7 限制）。*

服务端维护三个 epoch（KIP-848，已核实）：

| epoch | 含义 | 递增时机 |
| --- | --- | --- |
| group epoch | 组元数据版本 | 成员/订阅/assignor/topic 元数据变化 |
| assignment epoch | 计算目标分配所用的元数据版本 | 目标分配重算时追上 group epoch |
| member epoch | 成员当前收敛到的分配版本 | 成员确认收敛后推进；用于 fencing |

组状态机：`EMPTY → ASSIGNING → RECONCILING → STABLE`（另有 `DEAD`）。服务端 assignor 场景下 ASSIGNING 几乎瞬间完成（coordinator 本地计算），RECONCILING 阶段各成员**独立**向目标收敛，允许不同成员暂时处于不同 member epoch。

### 3.3 增量 reconciliation：目标分配如何落地

**结论**：coordinator 算出的是「目标分配」（target assignment），成员通过心跳逐步收敛到它：先 revoke 不再属于自己的分区并确认，再领取新分区；其他成员还没释放的分区不会提前发放。

服务端入口锚点（4.0 `group-coordinator` 模块，已核实）：

```java
// GroupMetadataManager#consumerGroupHeartbeat（4.0，签名节选）
private CoordinatorResult<ConsumerGroupHeartbeatResponseData, CoordinatorRecord> consumerGroupHeartbeat(
    RequestContext context, String groupId, String memberId, int memberEpoch,
    String instanceId, String rackId, int rebalanceTimeoutMs,
    List<String> subscribedTopicNames, String subscribedTopicRegex,
    String assignorName,
    List<ConsumerGroupHeartbeatRequestData.TopicPartitions> ownedTopicPartitions)
```

其 javadoc 描述的流程即四步：创建/更新成员 → 订阅变化则 bump group epoch → 需要时重算目标分配 → 把成员当前分配与目标分配做 reconciliation。目标分配与成员状态持久化为 `__consumer_offsets` 上的记录（coordinator 的 event-loop 模型与请求处理框架见 [architecture-and-request-flow.md](architecture-and-request-flow.md)）。

```mermaid
flowchart TD
    A["成员心跳：上报 owned partitions + member epoch"] --> B{"coordinator：<br/>目标分配是否变化？"}
    B -- 否 --> C["响应：无 Assignment，继续消费"]
    B -- 是 --> D["响应：下发目标分配中<br/>『当前持有 ∩ 目标』的部分"]
    D --> E["客户端：停止 fetch 被 revoke 的分区<br/>（自动提交则先提交）<br/>回调 onPartitionsRevoked"]
    E --> F["立即心跳确认 revoke<br/>（须在 RebalanceTimeoutMs 内）"]
    F --> G["coordinator：更新该成员当前分配为目标"]
    G --> H["后续心跳：逐步下发新分区<br/>（其他成员尚未释放的分区暂缓）"]
    H --> I["客户端：onPartitionsAssigned<br/>开始 fetch 新分区"]
    I --> J["全员收敛 → 组回到 STABLE"]
```

客户端锚点（4.0，已核实）：`ConsumerMembershipManager#onHeartbeatSuccess` 收到响应后更新 member epoch，若有 `Assignment` 则调 `AbstractMembershipManager#processAssignmentReceived` 做「目标 vs 当前」的差集 reconciliation；revoke 前通过 `signalReconciliationStarted` → `CommitRequestManager#maybeAutoCommitSyncBeforeRebalance` 先同步提交位点；用户回调（`onPartitionsRevoked`/`onPartitionsAssigned`）被封装成 `ConsumerRebalanceListenerCallbackNeededEvent` 抛回**应用线程**执行——回调慢依然会阻塞 poll，这一点与经典协议相同。

**fencing**：请求携带过期 member epoch → `FENCED_MEMBER_EPOCH`；未知成员 → `UNKNOWN_MEMBER_ID`；成员收到后放弃所有分区、以 epoch 0 重新加入。offset 类 API 遇到 `STALE_MEMBER_EPOCH` 则等下一次心跳拿到新 epoch 后重试。

**边界/代价**：

- 「无全局屏障」不等于「零影响」：易主分区仍要经历 revoke → assign 的暂停；收益是**未受影响的成员完全无感**，且各成员的 revoke/assign 在时间上重叠而非串行等待。
- revoke 有硬时限：成员上报的 `RebalanceTimeoutMs`（≈ 客户端 `max.poll.interval.ms`）内不确认 revoke 就被踢出。处理慢的成员在新协议下同样会被淘汰。
- 分配计算移到 coordinator，大组频繁变更时 coordinator CPU 与 `__consumer_offsets` 写入压力上升——这是把开销从「全组停顿」换成「服务端集中负载」的权衡。

**实践/追问**：「KIP-848 为什么快」的完整期望答案见第 7 章 Q4。

### 3.4 服务端 assignor：uniform 与 range

**结论**：新协议的分配策略是**服务端插件**（`ConsumerGroupPartitionAssignor` 接口），4.0 内置 `uniform` 与 `range` 两种，`group.consumer.assignors` 默认列表为 `[uniform, range]`，**列表第一个是默认 assignor**（核实自 `GroupCoordinatorConfig`：`CONSUMER_GROUP_BUILTIN_ASSIGNORS = List.of(new UniformAssignor(), new RangeAssignor())`）。

两个 assignor 的行为（4.0 源码，已核实）：

- `UniformAssignor#assign`（`NAME = "uniform"`）：目标是均衡分配。它是个分派器——全体成员订阅相同（`SubscriptionType.HOMOGENEOUS`）时走 `UniformHomogeneousAssignmentBuilder`，订阅不同走 `UniformHeterogeneousAssignmentBuilder`。KIP-848 描述其「类似 sticky，尽量最小化分区移动」。
- `RangeAssignor#assign`（`NAME = "range"`）：按 topic 切连续区间，javadoc 明确支持 co-partition（「Each member receives the same partition number from every subscribed topic when co-partitioning is possible」）。核心配额计算：

```java
// RangeAssignor（4.0，节选）
minQuota = numPartitions / numMembers;        // 每人至少分到的分区数
extraPartitions = numPartitions % numMembers; // 余数逐个 +1 分给前面的成员
...
int start = topicMetadata.nextRange;
int quota = topicMetadata.minQuota;
if (topicMetadata.extraPartitions > 0) { quota++; topicMetadata.extraPartitions--; }
int end = Math.min(start + quota, topicMetadata.numPartitions);
```

成员排序上静态成员（有 `instanceId`）排在前面、按 instance id 排序，保证成员数与元数据不变时分配稳定（源码 `sortMemberIds`）。

客户端用 `group.remote.assignor` 显式选择服务端 assignor（默认 null = 用服务端列表第一个）；指定了服务端不支持的名字会报 `UNSUPPORTED_ASSIGNOR`。

**边界/代价**：客户端自定义 assignor 在新协议下**不支持**（官方运维页明确列出，KAFKA-18327）；rack-aware 分配尚不完整（KAFKA-17747）。依赖自定义分配策略的系统升级前必须评估。

**实践/追问**：「uniform 和 range 怎么选」——需要跨 topic co-partition（流式 join）选 range；一般业务消费选 uniform（更均衡、带粘性）。追问「为什么把 assignor 搬到服务端」——分配需要全局视图，放服务端才能去掉 leader 选举与 SyncGroup 分发，也才能做增量 reconciliation。

### 3.5 服务端控制的超时

**结论**：新协议下 session 超时与心跳间隔由 broker 配置、随心跳响应下发，客户端不再各自为政。默认值核实自 4.0 `GroupCoordinatorConfig.java`：

| 配置（broker 侧） | 默认值 | 说明 |
| --- | --- | --- |
| `group.consumer.session.timeout.ms` | 45000 | 超过此时长未收到心跳则踢出成员 |
| `group.consumer.heartbeat.interval.ms` | 5000 | 下发给成员的心跳间隔（响应字段 `HeartbeatIntervalMs`） |
| `group.consumer.min.session.timeout.ms` | 45000 | 组级 session 超时允许下限 |
| `group.consumer.max.session.timeout.ms` | 60000 | 组级 session 超时允许上限 |
| `group.consumer.max.size` | Integer.MAX_VALUE | 组成员数上限 |
| `group.consumer.migration.policy` | BIDIRECTIONAL | classic ⇄ consumer 在线互转策略（3.7） |

客户端的 `max.poll.interval.ms`（默认 5min）仍然有效：它作为 `RebalanceTimeoutMs` 上报，服务端用它限定「成员完成 revoke 的时限」，同时客户端继续用它做本地 poll 超时自检。也就是说新协议把两条死亡判定线拆成：**session 线归服务端，poll 线归客户端 + 服务端 revoke 时限**。

**边界/代价**：默认 min session = 45s 意味着新协议下不能把 session 超时调得比 45s 更短（除非改 broker 的 min 配置）——故障检测灵敏度与经典协议可调到 6s 不同，这是「服务端统一管控」的代价之一。超时参数支持按组动态覆盖（`IncrementalAlterConfigs` 的 GROUP 资源类型，KIP-848）。

### 3.6 新线程模型：应用线程 + 后台网络线程

**结论**：`group.protocol=consumer` 时，`KafkaConsumer` 门面委托给 `AsyncKafkaConsumer`：应用线程只做 poll/业务回调，**所有网络 I/O（心跳、fetch、commit、元数据）都在专用后台线程 `ConsumerNetworkThread` 完成**，两线程通过事件队列通信。

```mermaid
flowchart LR
    subgraph AT["应用线程"]
        P["poll() / commitSync() / seek()"] --> AE["applicationEventQueue<br/>(ApplicationEvent)"]
        BP["processBackgroundEvents()<br/>执行用户 rebalance 回调"]
    end
    subgraph BT["ConsumerNetworkThread（后台）"]
        RM["RequestManagers：<br/>CoordinatorRequestManager<br/>ConsumerHeartbeatRequestManager<br/>ConsumerMembershipManager<br/>CommitRequestManager<br/>OffsetsRequestManager<br/>FetchRequestManager<br/>TopicMetadataRequestManager"]
        NC["NetworkClientDelegate<br/>（实际收发请求）"]
        RM --> NC
    end
    AE --> RM
    NC --> FB["FetchBuffer（线程安全共享）"]
    FB --> FC["FetchCollector.collectFetch()<br/>（应用线程取走记录）"]
    RM --> BE["backgroundEventQueue<br/>(BackgroundEvent：错误 / 回调请求)"]
    BE --> BP
```

锚点与关键事实（4.0 `AsyncKafkaConsumer.java`、`RequestManagers.java`，已核实）：

- `poll()` 的一轮：入队 `PollEvent` → 等待 `reconcileAndAutoCommit` 完成（保证先提交再拉新数据）→ `updateAssignmentMetadataIfNeeded` → `pollForFetches`（从 `FetchBuffer` 收集，空则 `sendFetches` 让后台发 Fetch 请求并 `awaitNotEmpty` 等待）→ 返回前 `sendPrefetches` 预取下一批。
- 后台线程的 RequestManagers 清单：`CoordinatorRequestManager`（发现 coordinator）、`ConsumerHeartbeatRequestManager`（发 `ConsumerGroupHeartbeat`）、`ConsumerMembershipManager`（成员状态与 reconciliation）、`CommitRequestManager`（提交）、`OffsetsRequestManager`（位点查询）、`FetchRequestManager`（拉取）、`TopicMetadataRequestManager`（元数据）。
- 两线程唯一共享的可变数据结构是线程安全的 `FetchBuffer`；用户 rebalance 回调经 `ConsumerRebalanceListenerCallbackNeededEvent` 回到应用线程执行。
- 线程互斥用 `acquire()`/`release()`（`AtomicLong currentThread` + 引用计数）检测，跨线程调用抛 `ConcurrentModificationException("KafkaConsumer is not safe for multi-threaded access...")`。

**边界/代价**：

- 心跳不再依赖应用线程「顺便」发送，应用处理慢不会直接饿死心跳——但 poll 超时自检仍在，处理慢照样被踢（3.5）。
- 事件队列引入一次线程间交接，`poll` 返回路径上的延迟构成与经典实现不同；排查延迟时要看新消费者专属指标（KIP-1068，如后台事件队列等待时间）。
- fetch 的零拷贝、批量与预取机制本身不变，见 [high-performance-and-zero-copy.md](high-performance-and-zero-copy.md)。

### 3.7 启用方式、在线升级与限制

**结论**：服务端自 4.0 起自动启用新协议（`group.version` feature flag 控制）；**客户端默认仍是 classic**，必须显式 `group.protocol=consumer` 才切换。classic 组与 consumer 组可以在线互转。

启用与升级路径（官方 4.0 运维页 + `GroupCoordinatorConfig`，已核实）：

```properties
# 客户端启用新协议（broker 需 4.0+）
group.protocol=consumer
# 可选：指定服务端 assignor（默认用服务端列表第一个 uniform）
group.remote.assignor=uniform
# 可选：静态成员
group.instance.id=order-service-0
```

| 路径 | 做法 | 代价 |
| --- | --- | --- |
| 离线转换 | 停掉全组所有消费者（组变 Empty），再以新协议启动；空组双向自动转换，不受 migration policy 限制 | 需要停消费窗口 |
| 在线升级 classic → consumer | 滚动重启，逐个加 `group.protocol=consumer`；**第一个新协议成员加入时组即转换为 consumer 组**，coordinator 把仍在组内的 classic 成员的 JoinGroup/SyncGroup/Heartbeat 翻译到新协议上（锚点：`GroupMetadataManager#classicGroupJoinToConsumerGroup`、`#convertToConsumerGroup`，已核实） | 前提：classic 组使用的 assignor 不嵌入自定义元数据 |
| 在线降级 consumer → classic | 最后一个新协议成员离开时组转回 classic | 由 `group.consumer.migration.policy` 控制 |

`group.consumer.migration.policy` 默认 `BIDIRECTIONAL`（双向允许），可选 `UPGRADE` / `DOWNGRADE` / `DISABLED`；`DISABLED` 时 classic 成员不允许加入非空 consumer 组（配置 doc 原文，已核实）。

新协议下的客户端限制（官方运维页 + `ConsumerConfig`，已核实）：

- `partition.assignment.strategy`、`heartbeat.interval.ms`、`session.timeout.ms` 不可设置（设置即 `ConfigException`）；客户端自定义 assignor 不支持；
- `enforceRebalance()` 不再支持（`AsyncKafkaConsumer` 中仅打日志 "Operation not supported in new consumer group protocol"）；
- 正则订阅改用 **RE2J 语法**且由服务端求值（新 API `subscribe(SubscriptionPattern)`），与经典协议的 Java 正则不完全兼容；
- rack-aware 分配尚不完整（KAFKA-17747）。

**实践/追问**：升级检查清单——① broker 全部 4.0+；② 客户端无自定义 assignor / 未依赖 `enforceRebalance`；③ 正则订阅改 RE2J；④ 灰度一个实例观察组转换与 lag，再全量滚动。追问「混跑期间 classic 成员怎么活」——coordinator 做协议翻译，classic 成员无感知。

### 3.8 新旧协议对比总表

| 维度 | classic（eager / cooperative） | consumer（KIP-848，4.0 GA） |
| --- | --- | --- |
| 组管理 RPC | JoinGroup / SyncGroup / Heartbeat / LeaveGroup | 单一 ConsumerGroupHeartbeat |
| 分配计算方 | leader consumer（客户端 assignor） | coordinator（服务端 assignor：uniform / range） |
| 同步模型 | 全局屏障：等全员到齐；cooperative 需两轮 | 无全局屏障：目标分配 + 各成员增量收敛 |
| 停顿范围 | eager 全组全分区；cooperative 仅易主分区（两轮） | 仅易主分区，未受影响成员无感 |
| 代际 fencing | generationId + memberId | group / assignment / member 三 epoch |
| session / heartbeat | 客户端配置（45s / 3s 默认） | 服务端配置并下发（45s / 5s 默认） |
| poll 超时 | 客户端 max.poll.interval.ms（5min） | 仍客户端配置，上报为 RebalanceTimeoutMs |
| 静态成员 | group.instance.id（KIP-345） | InstanceId + epoch -2 临时离开 |
| 线程模型 | poll 线程 + 心跳线程 | 应用线程 + ConsumerNetworkThread（事件队列） |
| 正则订阅 | 客户端 Java 正则 | 服务端 RE2J |
| 自定义 assignor | 支持（客户端插件） | 不支持客户端插件；服务端可插件化 |
| 启用 | 默认 | 客户端显式 group.protocol=consumer |

### 3.9 与 Share Groups 的一句话区分

消费组（无论新旧协议）始终是**分区独占**的队列-分区混合模型；Kafka 4.x 引入的 Share Groups（KIP-932）则允许**多个成员共享同一分区**、按记录级 ack，是纯队列语义——两者解决不同问题，不是替代关系。细节与版本状态见 [ecosystem-and-new-features.md](ecosystem-and-new-features.md)。另：4.2 起 KIP-848 仍在持续演进（如自适应 coordinator linger 等优化），同见该专题。

---

## 4. offset 管理：提交时机决定语义

### 4.1 __consumer_offsets：位点存在哪

**结论**：消费位点存在内部 topic `__consumer_offsets` 里——默认 50 分区、3 副本、compact 清理策略；key 是 `(group.id, topic, partition)`，value 是 offset + 元数据 + 提交时间戳。它就是一个普通的 Kafka topic，存储与索引机制见 [log-storage-and-index.md](log-storage-and-index.md)。

两个相关默认值（核实自 4.0 `GroupCoordinatorConfig`）：`offsets.topic.num.partitions = 50`、`offsets.topic.replication.factor = 3`。位点过期由 `offsets.retention.minutes`（默认 10080 = 7 天）控制：对使用组管理的消费组，位点在**组变空之后**超过保留期才清理（KIP-211 语义，避免活跃组的位点被误删）；但有一个例外（KIP-496，2.4+）：组仍活跃时，**不再订阅的 topic** 的位点同样会过期清理。长期不用的组，其位点最终会被 compact 掉，重启时按 `auto.offset.reset` 兜底。

### 4.2 自动提交：机制与丢失/重复推演

**结论**：`enable.auto.commit` 默认 `true`、`auto.commit.interval.ms` 默认 5000（核实自 `ConsumerConfig`）。自动提交发生在 **poll 内部**，提交的是「上一次 poll 已返回记录之后的 position」——它不知道业务有没有处理完。

4.0 源码锚点（`ConsumerCoordinator#poll` → `#maybeAutoCommitOffsetsAsync`，已核实）：

```java
// ConsumerCoordinator#maybeAutoCommitOffsetsAsync（4.0，节选）
nextAutoCommitTimer.update(now);
if (nextAutoCommitTimer.isExpired()) {
    nextAutoCommitTimer.reset(autoCommitIntervalMs);
    autoCommitOffsetsAsync();   // 提交 subscriptions.allConsumed()，即各分区当前 position
}
```

**丢失场景推演**（异步处理 + 自动提交）：

| 时刻 | 事件 | 位点状态 |
| --- | --- | --- |
| t0 | poll 返回批次 A（offset 100~199），position 推进到 200 | 已提交位点仍是 100 |
| t1 | A 交给 worker 线程异步处理，主线程继续 poll | — |
| t2 | 下一次 poll 触发自动提交，**提交 200**（A 尚未处理完） | 已提交位点 = 200 |
| t3 | 进程崩溃，worker 里 A 的后半部分没处理 | — |
| t4 | 重启后从 200 继续 | **A 的后半部分永久丢失** |

**重复场景推演**（同步处理 + 自动提交）：t0 poll 返回 A → t1 处理完 A → t2 崩溃（还没到下次 poll 的提交点）→ 重启从 100 重放 → A 全部重复。此外重平衡时 `onJoinPrepare` 也会先自动提交当前 position（2.3/3.3 已见源码），处理到一半的批次同样可能被「提前盖章」。

**边界/代价**：自动提交不是「一定丢」或「一定重」，而是**丢失与重复都可能**，取决于崩溃落在提交点前还是后。单线程「处理完再 poll」的循环里自动提交近似先处理后提交，但重平衡与 close 路径仍会引入窗口。

**实践/追问**：生产环境关键链路一律 `enable.auto.commit=false` + 手动提交；期望答案见第 7 章 Q3。

### 4.3 手动提交：commitSync 与 commitAsync

**结论**：`commitSync` 阻塞重试直到成功或不可恢复错误；`commitAsync` 不重试——因为重试可能让旧提交覆盖新提交（乱序）。

| 方式 | 失败行为 | 适用 |
| --- | --- | --- |
| `commitSync()` | 可恢复错误自动重试；阻塞 poll 线程 | 循环内兜底、close/revoke 前必须用 |
| `commitAsync()` | 不重试，回调里拿到异常 | 循环内常规提交，吞吐优先 |

为什么 async 不重试：t1 提交 offset 200 失败，t2 提交 300 成功，若 t1 的请求此时重试成功，位点被回退到 200 → 100 条重复。sync 没有这个问题，因为它阻塞到成功才继续，提交天然有序。

生产常用组合——**循环内 async + 收尾 sync**：

```java
try {
    while (running) {
        ConsumerRecords<String, String> records = consumer.poll(Duration.ofMillis(500));
        process(records);
        consumer.commitAsync((offsets, ex) -> {
            if (ex != null) log.warn("async commit failed, will be covered by next sync", ex);
        });
    }
} finally {
    try {
        consumer.commitSync();          // 关闭前兜底：确保最后一批不重放
    } finally {
        consumer.close();
    }
}
```

rebalance 钩子里同理（cooperative 下只处理被 revoke 的分区）：

```java
consumer.subscribe(List.of("orders"), new ConsumerRebalanceListener() {
    @Override public void onPartitionsRevoked(Collection<TopicPartition> parts) {
        flushInFlight(parts);            // 停止/收尾这些分区的在途处理
        consumer.commitSync(currentOffsets(parts));  // 交出分区前提交
    }
    @Override public void onPartitionsAssigned(Collection<TopicPartition> parts) {
        // 初始化分区级状态（缓存、连接等）
    }
});
```

**边界/代价**：提交越频繁，重复窗口越小，但 `__consumer_offsets` 写入与 commit RPC 开销越大；按批提交（每 poll 一次）是常见折中。`onPartitionsLost`（分区已被强制收走，如 session 超时）里**不要再提交**——代际已过期，提交必然失败，只做本地清理。

### 4.4 先处理后提交 vs 先提交后处理

**结论**：提交与处理的先后顺序直接决定语义，没有第三种免费选项。

| 顺序 | 语义 | 崩溃后果 | 适用 |
| --- | --- | --- | --- |
| 先处理，后提交 | at-least-once | 重复（处理完未提交） | 主流生产选择，配合业务幂等 |
| 先提交，后处理 | at-most-once | 丢失（提交了未处理） | 可丢弃的日志/指标类 |
| 处理与提交同事务 | exactly-once（限定范围） | 不丢不重 | Kafka→Kafka 事务，或业务库事务绑定位点 |

**实践/追问**：「Kafka 不是支持 exactly-once 吗，为什么还要幂等」——Kafka 事务只覆盖 Kafka 内部的读-处理-写闭环；一旦处理涉及外部系统（DB、HTTP），事务帮不上忙，见第 5 章与 [exactly-once-and-transactions.md](exactly-once-and-transactions.md)。

### 4.5 auto.offset.reset 与 seek 重放

**结论**：`auto.offset.reset` 只在「没有已提交位点」或「位点越界」时生效，默认 `latest`（核实自 `ConsumerConfig`：`AutoOffsetResetStrategy.LATEST`）。

| 取值 | 行为 | 风险 |
| --- | --- | --- |
| `latest`（默认） | 从分区末尾开始，只消费启动后的新消息 | 新组上线会漏掉历史消息 |
| `earliest` | 从分区最早可用消息开始 | 新组上线可能瞬间涌入大量历史数据 |
| `none` | 无位点则抛 `NoOffsetForPartitionException` | 显式失败，适合位点必须受控的场景 |

注意它**不是**「每次启动都生效」的开关——有已提交位点时永远从提交位点继续。想重放必须显式移动位点：

```java
// 按时间戳重放：找到 >= 指定时刻的第一条消息
Map<TopicPartition, Long> query = consumer.assignment().stream()
    .collect(Collectors.toMap(tp -> tp, tp -> startTimestamp));
Map<TopicPartition, OffsetAndTimestamp> found = consumer.offsetsForTimes(query);
found.forEach((tp, ot) -> {
    if (ot != null) consumer.seek(tp, ot.offset());
});
// 其他：seekToBeginning(parts) / seekToEnd(parts) / seek(tp, offset)
```

`offsetsForTimes` 底层是 ListOffsets 按时间戳查询，依赖消息时间戳（CreateTime / LogAppendTime）。seek 只影响本进程下次 fetch 的位置；要让组永久回到该位点，还需 commit。

**边界/代价**：重放 = 主动制造重复消费，下游必须幂等；`seekToBeginning` 受日志保留策略限制，最早位点之前的数据已被删除，无法找回。

---

## 5. 消费语义与幂等消费

### 5.1 主流生产选择：at-least-once + 业务幂等

**结论**：绝大多数生产系统的实际语义是「at-least-once 投递 + 业务幂等去重」，而不是追求端到端 exactly-once。原因：重平衡、崩溃重试、seek 重放都会产生重复，而幂等的成本远低于分布式事务。

常见幂等手段：

| 手段 | 做法 | 边界 |
| --- | --- | --- |
| 唯一键约束 | 业务表以消息唯一键（订单号、msgId）建唯一索引，重复插入直接冲突忽略 | 需要消息携带稳定唯一键；「插入」类操作最自然 |
| 去重表 | 处理前查/插去重表（msgId → 已处理），与业务操作同库事务 | 去重表要随业务增长清理；跨库则退化为两阶段问题 |
| 状态机 | 业务对象按状态迁移（待支付→已支付），非法迁移拒绝 | 适合有明确状态流转的实体；天然防重放 |
| Redis SETNX 等前置去重 | 处理前占坑 | 坑与业务处理不是原子的，崩溃窗口内仍可能重复，只能做「尽力去重」 |

**机制要点**：幂等键必须来自**消息内容**（生产端生成的业务 ID），不能用 `(topic, partition, offset)`——重放、事务重试、跨集群镜像都可能让同一条业务消息出现在不同 offset 上。

### 5.2 exactly-once 的适用边界

Kafka 事务（`read_committed` 隔离级别 + 事务性 producer）能做到 **Kafka → 处理 → Kafka** 闭环内的 exactly-once：消费位点作为事务的一部分提交（`sendOffsetsToTransaction`），失败整体回滚。一旦处理链路涉及外部副作用（写 DB、调接口），Kafka 事务覆盖不到，仍回到 5.1 的幂等方案。完整机制（事务协调器、两阶段提交、LSO 与 read_committed 的可见性规则）见 [exactly-once-and-transactions.md](exactly-once-and-transactions.md)。

### 5.3 选型视角

| 场景 | 推荐语义方案 |
| --- | --- |
| 订单/支付等关键业务 | at-least-once + 唯一键/状态机幂等 |
| Kafka→Kafka 流处理 | Kafka 事务 exactly-once（或流框架的 checkpoint 机制） |
| 监控指标、可丢弃日志 | at-most-once 也可接受，换取最简链路 |
| 写外部 DB 且要求不丢不重 | 业务事务内绑定位点（位点与业务同库提交），或幂等兜底 |

追问方向：「位点和业务同库事务」为什么能等价 exactly-once——重启后从业务库里读位点再 seek，处理与位点原子一致；代价是位点脱离 `__consumer_offsets` 管理，lag 监控要自建。

---

## 6. 边界与排查：频繁 rebalance、lag、poison pill、多线程消费

### 6.1 频繁 rebalance 排查清单

**结论**：频繁 rebalance 的根因几乎总是「某条超时线被反复触碰」或「成员反复进出」。先定位是哪条线，再对症。

| 症状/日志线索 | 根因 | 验证手段 | 处置 |
| --- | --- | --- | --- |
| `consumer poll timeout has expired`（`AbstractCoordinator#handlePollTimeoutExpiry` 的 warn 日志） | 单批处理超过 `max.poll.interval.ms` | 统计每批处理耗时 vs 500 条 × 单条耗时 | 调小 `max.poll.records`；调大 `max.poll.interval.ms`；处理异步化（6.4） |
| session 超时踢人、coordinator 反复重发现 | 长 GC、网络抖动、心跳线程饿死 | GC 日志、心跳响应时间指标 | 治 GC；检查网络；经典协议下避免 poll 线程长时间阻塞 |
| 滚动发布期间连续 rebalance | 动态成员每次进出都触发 | 发布事件与 rebalance 时间对齐 | 静态成员（2.5）+ cooperative（2.4）；或直接上 KIP-848 |
| 组内订阅不一致、正则频繁匹配新 topic | 订阅变更触发 | 检查各实例订阅配置 | 统一订阅；避免动态建 topic 命中正则 |
| 大组 rebalance 一轮拖很久 | 全局屏障等慢成员（经典协议） | rebalance 耗时指标 | 减小 rebalance timeout；升级 KIP-848 |

常用观测指标（consumer-coordinator-metrics）：`rebalance-total`、`failed-rebalance-rate`、`last-rebalance-seconds-ago`、`heartbeat-response-time-max`；新协议另有 KIP-1068 引入的专属指标（如后台事件队列时间）。

**边界**：调大超时只是把问题推迟——处理慢的根因（下游慢、锁竞争、批量过大）不解决，lag 会持续堆积。排查顺序建议：先看 lag 趋势确认消费能力，再看 rebalance 频率确认稳定性，两者互为因果。

### 6.2 consumer lag 监控

lag = HW − committed 位点（工具 LAG = HW − committed，`LOG-END-OFFSET` 列实为 HW，与可靠性篇口径一致）。命令行 `kafka-consumer-groups.sh --describe --group <g>` 给出逐分区 lag；客户端指标 `records-lag-max` 反映本成员视角。注意「已提交位点 lag」与「处理中位点 lag」的差异：提交滞后会让 lag 虚高。积压的成因分析、扩容决策与 HW 语义详见 [reliability-and-backlog.md](reliability-and-backlog.md) 与 [replication-and-isr.md](replication-and-isr.md)。

### 6.3 poison pill（毒丸消息）

**结论**：一条无法反序列化的消息会让 poll 直接抛异常、位点无法推进，消费者卡死在同一条消息上反复重试。

**机制**：反序列化发生在 poll 内部的取数路径上，异常抛出时该批记录没有返回给应用，位点自然不前进——下一轮 poll 又拉到同一条。

处置选项：

- 自定义 `Deserializer` 捕获异常，返回 null/特殊标记并记录告警，让应用层跳过或转入死信队列（Spring Kafka 的 `ErrorHandlingDeserializer` 是现成实现）；
- 应用层捕获 poll 异常后，用 `seek(tp, offset + 1)` 跳过毒丸（需要能从异常或上下文定位分区与位点）；
- 生产端把关：schema 校验、序列化兼容性测试，从源头减少毒丸。

**边界**：跳过 = 主动丢一条消息，必须配告警与死信留存；「卡死重试」与「静默跳过」都不可接受，显式死信是唯一可审计的折中。

### 6.4 多线程消费：poll 单线程 + worker 池

**结论**：`KafkaConsumer` 不能多线程共享，但「单线程 poll + worker 线程池处理」是标准扩展模式；难点不在并发本身，而在**乱序完成后的 offset 提交**与**背压**。

两个必须解决的问题：

1. **提交顺序**：offset 语义是「该位点之前全部处理完」。分区内消息 1、2、3 并发处理，3 先完成——不能提交 4，否则 1/2 崩溃即丢。只能提交「连续完成前缀」的末尾（滑动窗口最小未完成位点）。
2. **背压**：poll 速度远快于处理速度时，在途消息无限堆积 → OOM 或 poll 超时。用 `pause`/`resume` 按分区限流。

骨架（每分区一个有序队列 + 连续前缀提交）：

```java
// 单线程 poll；每个分区维护 in-flight 窗口
while (running) {
    ConsumerRecords<String, String> records = consumer.poll(Duration.ofMillis(200));
    for (TopicPartition tp : records.partitions()) {
        for (ConsumerRecord<String, String> r : records.records(tp)) {
            inflight.get(tp).submit(r, () -> onComplete(tp, r.offset())); // worker 池执行
        }
        if (inflight.get(tp).size() >= HIGH_WATERMARK) {
            consumer.pause(List.of(tp));          // 背压：暂停该分区 fetch
        }
    }
    // 只提交各分区「连续完成前缀」的下一位点
    Map<TopicPartition, OffsetAndMetadata> committable = new HashMap<>();
    inflight.forEach((tp, w) -> {
        long prefixEnd = w.contiguousCompletedPrefix(); // 最小未完成 offset
        if (prefixEnd > lastCommitted.get(tp)) {
            committable.put(tp, new OffsetAndMetadata(prefixEnd));
        }
        if (w.size() <= LOW_WATERMARK) consumer.resume(List.of(tp));
    });
    if (!committable.isEmpty()) consumer.commitAsync(committable, callback);
}
```

**边界/代价**：

- 分区内顺序被并发打破：若业务要求分区内严格有序，worker 池只能按分区串行（每分区单 worker），并行度 = 分区数；
- rebalance 时 `onPartitionsRevoked` 必须等待/丢弃在途任务再提交，否则提交位点与真实处理进度错位；
- pause 的分区在 cooperative/新协议下被 revoke 时，pause 状态随之清除（`ConsumerMembershipManager` 对 paused 分区被 revoke 有专门日志处理，已核实），恢复分配后需按窗口状态重新 pause。

**实践/追问**：「为什么不直接每线程一个 consumer」——可以（每线程独立 consumer 实例是另一种合法模式），但组内成员数随之膨胀，rebalance 开销与分区独占约束仍在；线程池方案用更少的组成员换更细的处理并发，代价是自己管理位点窗口。

---

## 7. 高频追问集

**Q1：消费者为什么设计成单线程 poll？**
期望答案：① `KafkaConsumer` 的状态（订阅、position、fetch 缓冲）不是线程安全的，单线程模型免去锁开销与竞态；② 位点推进与记录返回在同一线程天然有序，提交语义简单；③ fetch 是批量 + 预取的，单线程 poll 不等于低吞吐；④ 需要更高处理并发时，用「单线程 poll + worker 池」或「每线程独立 consumer」，把并发决策交给业务。新协议进一步把网络 I/O 拆到后台线程，但用户 API 仍是单线程约束。

**Q2：rebalance 什么时候不停顿？**
期望答案：严格说「易主分区」永远有 revoke → assign 的暂停；「不停顿」指未受影响的成员与分区。经典 cooperative（KIP-429）只 revoke 需移动的分区，未移动分区继续消费；KIP-848 更进一步：无全局屏障，目标分配没变的成员完全无感，各成员增量收敛。eager 协议则是全组 stop-the-world。

**Q3：自动提交为什么可能丢消息？**
期望答案：自动提交在 poll 内按时间间隔触发，提交的是「已返回记录的 position」，与业务是否处理完无关。若记录已返回（或交给异步 worker）但没处理完，下一次 poll/close/rebalance 把位点提交过去，此时崩溃，这段消息永久丢失。反过来处理完但没到提交点崩溃则重复。所以关键链路用手动提交 + 先处理后提交 + 幂等。

**Q4：KIP-848 为什么快？**
期望答案：四个结构性原因——① 去掉全局同步屏障：不再等全员 JoinGroup 到齐，coordinator 收到心跳即算目标分配；② 分配计算移到服务端：省去 leader 选举与 SyncGroup 分发两跳；③ 单一 ConsumerGroupHeartbeat RPC 替代四种 RPC，往返更少；④ 完全增量：只 revoke 易主分区，各成员的 revoke/assign 流水化重叠，未受影响成员零停顿。代价是 coordinator 集中承担分配计算与状态持久化。

**Q5：session.timeout.ms 和 max.poll.interval.ms 有什么区别？**
期望答案：前者是「成员 ↔ coordinator」的会话保活（心跳线，默认 45s），超时由 coordinator 踢人；后者是「应用 ↔ poll 循环」的处理活性线（默认 5min），超时由客户端心跳线程自检，动态成员主动 LeaveGroup。GC 断网触发前者，处理慢触发后者。新协议下前者改服务端控制（`group.consumer.session.timeout.ms`），后者仍客户端配置并上报为 revoke 时限。

**Q6：静态成员为什么重启不触发 rebalance？什么时候仍会触发？**
期望答案：`group.instance.id` 提供稳定身份，短暂离开后以同一 id 回归，coordinator 归还保留的分配。前提是回归发生在 session 超时内（默认 45s）；重启超过该窗口、或 instance id 冲突（`FencedInstanceIdException` / `UNRELEASED_INSTANCE_ID`），仍会触发重平衡。静态成员 poll 超时也不发 LeaveGroup，等 session 超时才裁决。

**Q7：generation（或 member epoch）有什么用？**
期望答案：fencing。每轮重平衡代际 +1，Heartbeat/OffsetCommit 携带代际，过期请求被拒（`ILLEGAL_GENERATION` / `FENCED_MEMBER_EPOCH`），防止被踢的僵尸成员覆盖新 owner 的位点。注意 fetch 不带代际，僵尸在被 fence 前仍可能拉到数据，所以业务幂等不可省。

**Q8：commitAsync 为什么不重试？**
期望答案：异步提交可能乱序到达——旧提交重试成功会覆盖新提交，造成位点回退与重复消费。所以 async 失败只回调不重试，靠后续提交覆盖；close 与 onPartitionsRevoked 里用 commitSync 兜底保证最终一致。

**Q9：subscribe 和 assign 怎么选？**
期望答案：要组管理、自动分配、故障转移 → subscribe；要精确控制分区与位点（重放、工具、测试）→ assign。assign 没有组协调，无 group.id 时自动提交被强制关闭；分区扩容不自动感知。

**Q10：消费者数超过分区数会怎样？**
期望答案：多出的成员分不到分区，空转但仍占组成员名额、参与心跳与重平衡。组内并行度上限 = 分区数；扩容消费能力应先扩分区（分区只能增不能减），或改用 Share Groups 类队列语义（4.x 新特性）。

**Q11：uniform 和 range 怎么选？客户端自定义 assignor 还能用吗？**
期望答案：range 按 topic 切连续区间、支持 co-partition（流式 join 对齐分区号）；uniform 追求均衡且带粘性，是一般业务默认。新协议下客户端 assignor 不支持（KAFKA-18327），策略只能选服务端内置或服务端插件；依赖自定义 assignor 的系统不能直接切 `group.protocol=consumer`。

**Q12：多线程消费怎么保证不丢不重？**
期望答案：单线程 poll + worker 池；每分区维护在途窗口，只提交「连续完成前缀」的下一位点（不能提交最大已完成 offset）；用 pause/resume 做分区级背压；revoke 时先收尾在途任务再提交；业务侧幂等兜底。分区内严格有序则每分区只能串行处理。

**Q13：先提交后处理行不行？**
期望答案：得到 at-most-once：提交后崩溃会丢消息。只适合可丢弃数据。主流是先处理后提交（at-least-once）+ 幂等；Kafka→Kafka 闭环可用事务 exactly-once；写外部系统要「位点与业务同事务」或幂等。

---

## 8. 参考资料

官方文档：

- Consumer Rebalance Protocol（4.0 运维页，新协议启用/升级/限制的权威口径）：https://kafka.apache.org/40/operations/consumer-rebalance-protocol/
- Kafka 4.0 配置文档（consumer configs / broker configs）：https://kafka.apache.org/40/documentation/ （注：文档站为重定向壳页，本文默认值均改从 4.0 源码核实）
- KIP-848: The Next Generation of the Consumer Rebalance Protocol：https://cwiki.apache.org/confluence/display/KAFKA/KIP-848%3A+The+Next+Generation+of+the+Consumer+Rebalance+Protocol
- KIP-429: Incremental Cooperative Rebalancing：https://cwiki.apache.org/confluence/display/KAFKA/KIP-429%3A+Kafka+Consumer+Incremental+Rebalance+Protocol
- KIP-345: Static Membership：https://cwiki.apache.org/confluence/display/KAFKA/KIP-345%3A+Introduce+static+membership+protocol+to+reduce+consumer+rebalances
- KIP-726（默认 assignor 列表变更）、KIP-211（offset 保留语义）、KIP-496（活跃组中不再订阅 topic 的位点过期）、KIP-1068（新消费者指标）：见 Apache Kafka KIP 索引 https://cwiki.apache.org/confluence/display/KAFKA/Kafka+Improvement+Proposals

源码锚点（apache/kafka GitHub `4.0` 分支，本轮已在线核实）：

- 客户端配置默认值：`clients/.../consumer/ConsumerConfig.java`（含 `CONSUMER_PROTOCOL_UNSUPPORTED_CONFIGS`、无 group.id 时强制关闭自动提交的后处理）
- 服务端组配置默认值：`group-coordinator/.../GroupCoordinatorConfig.java`（`group.consumer.*`、`offsets.*`、migration policy doc）
- 经典客户端：`ConsumerCoordinator#poll`、`#maybeAutoCommitOffsetsAsync`、`#onJoinPrepare`、`#onJoinComplete`、`#onLeaderElected`；`AbstractCoordinator.HeartbeatThread#run`、`#handlePollTimeoutExpiry`、`#maybeLeaveGroup`、`#joinGroupIfNeeded`、`#initiateJoinGroup`、`Generation`；`ConsumerProtocol#serializeSubscription`
- 新协议客户端：`AsyncKafkaConsumer#poll`、`#pollForFetches`（应用线程/ConsumerNetworkThread、事件队列、FetchBuffer）；`RequestManagers`（七个 RequestManager 清单）；`ConsumerMembershipManager#onHeartbeatSuccess`、`#leaveGroupEpoch`；`AbstractMembershipManager#processAssignmentReceived`；`CommitRequestManager#maybeAutoCommitSyncBeforeRebalance`
- 新协议服务端：`GroupMetadataManager#consumerGroupHeartbeat`、`#convertToConsumerGroup`、`#classicGroupJoinToConsumerGroup`；`UniformAssignor#assign`（homogeneous/heterogeneous 分派）；`RangeAssignor#assign`（minQuota/extraPartitions、静态成员排序）
- 消息 schema：`clients/src/main/resources/common/message/ConsumerGroupHeartbeatResponse.json`（apiKey 68，Assignment 仅含 TopicPartitions）

未验证项说明：

- 服务端 `ConsumerGroup.java` 的内部实现（目标分配构建器等）本轮多次尝试均未能在线拉取（404），相关机制按 KIP-848 设计文档与 `GroupMetadataManager#consumerGroupHeartbeat` 的 javadoc 描述，未引用其内部类/方法名。
- 经典协议服务端（core 模块 Scala `kafka.coordinator.group.GroupCoordinator` / `GroupMetadataManager`）仅给类级引用，方法级锚点未逐一核验。
- 4.2 起的持续改进（如自适应 coordinator linger）为任务给定的已核实事实，本文未展开细节，亦未标注 KIP 编号，详见 [ecosystem-and-new-features.md](ecosystem-and-new-features.md)。

---

## 附：一页速记

1. **组内分区独占**：一个分区同一时刻只归一个成员；分区数 = 并行度上限；多组互不影响。
2. **两条死亡线**：session 超时（心跳线，默认 45s，coordinator 踢人）与 poll 超时（处理线，默认 5min，客户端自判）；`max.poll.records` 默认 500，处理预算 = 5min / 批量。
3. **经典协议**：JoinGroup 集合 → leader 客户端算分配 → SyncGroup 分发；generation 防僵尸；eager 全停，cooperative（KIP-429）只动易主分区，静态成员（KIP-345）session 内重启免 rebalance。
4. **KIP-848（4.0 GA）**：服务端自动启用（group.version），客户端显式 `group.protocol=consumer`；单一 ConsumerGroupHeartbeat；服务端算目标分配（uniform/range），成员增量收敛，无全局屏障；session/heartbeat 服务端控制（45s/5s）；classic ⇄ consumer 可在线互转；客户端自定义 assignor 不支持。
5. **新线程模型**：应用线程 + ConsumerNetworkThread，事件队列 + 线程安全 FetchBuffer；用户回调仍在应用线程。
6. **offset**：存 `__consumer_offsets`（50 分区、compact、7 天过期）；自动提交在 poll 内提交 position，丢失重复都可能；关键链路手动提交。
7. **语义**：先处理后提交 = at-least-once（主流）+ 业务幂等（唯一键/去重表/状态机）；先提交后处理 = at-most-once；Kafka 事务只保 Kafka→Kafka 闭环。
8. **commitAsync 不重试**（防乱序回退），close/revoke 用 commitSync 兜底；onPartitionsLost 里只清理不提交。
9. **排查频繁 rebalance**：先分清 poll 超时还是 session 超时；处理慢调批量/超时/异步化，发布风暴用静态成员 + cooperative，结构性解法是 KIP-848。
10. **多线程消费**：单线程 poll + worker 池；只提交连续完成前缀；pause/resume 背压；revoke 先收尾再提交；幂等永远是最后防线。

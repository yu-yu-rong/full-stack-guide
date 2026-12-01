# RocketMQ 定时/延迟消息、消费重试与消息过滤

> 一句话概括：RocketMQ 把「按时间投递」做进了 Broker——4.x 用 18 个固定延迟级别 + 定时扫描线程，5.x 用时间轮 + 定时日志做任意时刻定时消息；同一套机制上再长出消费重试、死信队列和 Broker 侧消息过滤。搞清它们各自「在哪一层生效、精度由谁决定、失效时表现成什么样」，比背 API 重要得多。

预计阅读时间：大约 70 分钟

所属主题：[RocketMQ 常见面试题总结](summary.md)

版本基线：Apache RocketMQ 5.5.x（本文核对到 5.5.1，2026-08-20 发布）。4.x 行为以 4.9.x 的 remoting 客户端 + Broker 为准；5.x 新 gRPC 客户端（rocketmq-clients）的 API 与 remoting 客户端不同，文中单独标注。凡标「未核实」「口径不一致」的地方，是官方文档与源码没有对齐或本文未逐行验证的项，请以你实际部署的版本为准。

---

## 0. 阅读路线与目录

### 0.1 阅读路线

| 读者 | 建议章节 | 关注点 |
| --- | --- | --- |
| 初级（会用） | 1、2.2、3.1、5.1、6.1、7.1 | 怎么发延迟消息、失败怎么重试、tag 怎么订阅 |
| 中级（懂原理） | 2、3、5.2~5.5、6.2、7.2~7.3 | 4.x 与 5.x 两套实现的差别、重试延迟怎么算、过滤在哪一侧做 |
| 高级（能扛事） | 3.4~3.6、4、8、9 | 时间轮恢复与主从切换、延迟边界、治理闭环与排查 |
| 选型/架构 | 1.2、4.3、6.5、7.3、8.3 | 原生延迟 vs 自建、DLQ 方案对比、过滤 vs 分 Topic |

### 0.2 目录

1. 延迟消息的三类需求与方案选型
2. 4.x：18 个固定延迟级别
3. 5.x：任意时间定时消息（时间轮 + 定时日志）
4. 延迟消息的边界：存储、事务、长延迟、时钟与主从
5. 消费重试：%RETRY%、级别递增与顺序消费的差异
6. 死信队列：%DLQ% 的进入条件、消费方式与方案对比
7. 消息过滤：Tag 哈希粗筛、SQL92 与 5.x gRPC 表达式
8. 实践：订单超时、重试/死信治理闭环、过滤与分 Topic
9. 边界与排查清单
10. 高频追问集
11. 参考资料与源码锚点
12. 附：一页速记

---

## 1. 延迟消息的三类需求与方案选型

### 1.1 三类需求，三种语义

**结论**：业务嘴上都说「延迟消息」，实际是三种不同语义，对精度的要求和失败后的处理完全不同。先分清需求，再决定用原生延迟、重试机制还是业务自建。

| 需求 | 典型场景 | 时间语义 | 精度要求 | 关键风险 |
| --- | --- | --- | --- | --- |
| 定时任务 | 每天 9 点推报表、整点刷新缓存 | **绝对时刻**（wall clock） | 秒级够用，但不能错日 | 时区、客户端时钟漂移、错过触发窗口 |
| 延迟重试 | 下游超时后 10s/1m/10m 再试 | **相对延迟**（从现在起 N 秒） | 不要求精确，要求能退避 | 重试风暴、顺序被破坏、无限重试 |
| 超时取消 | 订单 30 分钟未支付自动关单 | 相对延迟，但业务上等价于「截止时刻」 | 分钟级即可，**宁可晚不可早** | 与支付回调竞态、消息丢失导致永不关单 |

**边界**：这三类需求不要用一套参数硬套。定时任务依赖绝对时间戳，受客户端时钟影响；超时取消依赖「至少延迟这么久」，而 5.x 的精度量化可能让消息略早投递（见 3.3），必须靠消费时的状态校验兜底。**延迟消息只是「触发器」，业务状态才是事实源。**

### 1.2 原生能力 vs 业务自建

**结论**：RocketMQ 原生的价值是「消息和延迟调度在同一个存储/同一个事务边界里」，省掉一套调度系统；代价是延迟语义受 Broker 实现约束（级别、精度、最大时长）。自建方案（Redis zset、时间轮、DB 扫描）灵活但多一个有状态组件和一致性缺口。

| 方案 | 机制 | 精度 | 可靠性来源 | 代价 | 适用 |
| --- | --- | --- | --- | --- | --- |
| RocketMQ 4.x 延迟级别 | Broker 内 18 个固定档位 + 定时扫描 | 约 1s，档位粒度 | Broker 主从 + CommitLog | 档位固定、长延迟占存储 | 重试退避、分钟级超时 |
| RocketMQ 5.x 定时消息 | TimerWheel + TimerLog | 默认 1s（`timerPrecisionMs`） | TimerCheckpoint + 主从 | 调优参数多、主从切换有窗口 | 任意时刻、超时取消 |
| Redis ZSet | `ZADD delay:queue score=到期时间`，轮询 `ZRANGEBYSCORE` | 轮询周期（百 ms~s） | Redis 主从/AOF | 多一套 Redis；弹出与投递不是原子；大 key | 量小、已有 Redis、允许丢后补偿 |
| 内存时间轮 | Netty `HashedWheelTimer` / Kafka `TimingWheel` | ms 级 | 进程存活 | 重启丢任务，必须持久化兜底 | 单机短延迟、可重建任务 |
| DB 扫描 | 到期时间列 + 定时任务 `WHERE due_at <= now` | 扫描周期 | DB 事务 | DB 压力、扫描空转、需要索引与分片 | 量小、强一致、已有 DB |
| 分级延迟 Topic | delay-5s/1m/10m，消费者到期转发 | 档位粒度 | MQ 自身 | 多跳、转发程序自身会积压 | 重试、档位少 |

**实践判断**：

- 延迟是**核心业务语义**（订单超时、预约提醒）且已有 RocketMQ → 用 5.x 定时消息，别自建；
- 只是**失败退避** → 直接用消费重试机制（第 5 节），不要自己造延迟消息；
- 量不大、不想引 MQ → DB 扫描 + 幂等；已有 Redis 且能接受「弹出后投递失败靠对账补」→ ZSet 可行，但别当唯一事实源。

**追问：为什么不用「消费者 sleep 到点再处理」？** sleep 占住消费线程和队列，长延迟直接把消费组拖死，进程重启任务就丢。延迟必须落在 Broker/调度侧。

---

## 2. 4.x：18 个固定延迟级别

### 2.1 结论

**结论**：4.x 的延迟消息不是独立数据结构，而是**把消息临时改写到一个内部 Topic 的不同队列里，由每个级别一个定时任务扫描到期后「恢复原 Topic 再写一次」**。所以它天然只有 18 个档位、精度约秒级、每条延迟消息至少写两次 CommitLog。

### 2.2 默认延迟级别

`MessageStoreConfig` 里的默认值（5.5.1 源码已核对，4.x 相同）：

```java
private String messageDelayLevel = "1s 5s 10s 30s 1m 2m 3m 4m 5m 6m 7m 8m 9m 10m 20m 30m 1h 2h";
```

共 18 级，**level 从 1 开始**：

| level | 延迟 | level | 延迟 | level | 延迟 |
| --- | --- | --- | --- | --- | --- |
| 1 | 1s | 7 | 3m | 13 | 9m |
| 2 | 5s | 8 | 4m | 14 | 10m |
| 3 | 10s | 9 | 5m | 15 | 20m |
| 4 | 30s | 10 | 6m | 16 | 30m |
| 5 | 1m | 11 | 7m | 17 | 1h |
| 6 | 2m | 12 | 8m | 18 | 2h |

常用档：level 3（10s）是首次消费重试，level 16（30m）是订单超时，level 18（2h）是默认上限。

配置方式是 Broker 的 `broker.conf`：`messageDelayLevel=1s 5s 10s ...`，格式是「数字 + s/m/h/d」。**改配置在 Broker 启动加载时生效**（源码里没找到热更新钩子），且 `parseDelayLevel()` 只 put 不清空旧表，缩短列表会留下高 level 的孤儿偏移（`ScheduleMessageService#parseDelayLevel`，5.5.1 已核对）。

### 2.3 发送与 Broker 改写流程

**机制**：Producer 只设一个整数 `delayTimeLevel`；Broker 在 `HookUtils#handleScheduleMessage` 里把 Topic 改成 `SCHEDULE_TOPIC_XXXX`、队列改成 `level - 1`，并把原 Topic/队列存进 `REAL_TOPIC` / `REAL_QUEUE_ID` 属性。

```mermaid
flowchart LR
    P["Producer<br/>msg.setDelayTimeLevel(16)"] --> B["Broker HookUtils<br/>transformDelayLevelMessage"]
    B --> S["SCHEDULE_TOPIC_XXXX<br/>queueId = 16-1 = 15"]
    S --> T["ScheduleMessageService<br/>每 level 一个定时任务"]
    T -->|到期| R["messageTimeUp<br/>恢复 REAL_TOPIC / REAL_QUEUE_ID"]
    R --> CL["重新写入 CommitLog"]
    CL --> C["Consumer 正常消费"]
```

关键源码（5.5.1 `HookUtils#transformDelayLevelMessage`）：

```java
if (msg.getDelayTimeLevel() > brokerController.getScheduleMessageService().getMaxDelayLevel()) {
    msg.setDelayTimeLevel(brokerController.getScheduleMessageService().getMaxDelayLevel());
}
MessageAccessor.putProperty(msg, MessageConst.PROPERTY_REAL_TOPIC, msg.getTopic());
MessageAccessor.putProperty(msg, MessageConst.PROPERTY_REAL_QUEUE_ID, String.valueOf(msg.getQueueId()));
msg.setPropertiesString(MessageDecoder.messageProperties2String(msg.getProperties()));
msg.setTopic(TopicValidator.RMQ_SYS_SCHEDULE_TOPIC);
msg.setQueueId(ScheduleMessageService.delayLevel2QueueId(msg.getDelayTimeLevel()));
```

- `RMQ_SYS_SCHEDULE_TOPIC` 的字面值是 `SCHEDULE_TOPIC_XXXX`；`delayLevel2QueueId(level) = level - 1`，所以 18 个级别正好 18 个队列；
- **超过最大级别的 level 会被钳到 18**，不会报错——这是「设了 19 以为延迟更久、实际只有 2h」的经典坑。

### 2.4 ScheduleMessageService：每个级别一个扫描任务

**机制**：`start()` 为每个 level 起一个 `DeliverDelayedMessageTimerTask`，线程池大小 = `maxDelayLevel`（默认 18），初始延迟 `FIRST_DELAY_TIME = 1000ms`：

```java
// 线程池大小 = maxDelayLevel（默认 18），每个 level 一个任务
this.deliverExecutorService = ThreadUtils.newScheduledThreadPool(this.maxDelayLevel,
    new ThreadFactoryImpl("ScheduleMessageTimerThread_"));
for (Map.Entry<Integer, Long> entry : this.delayLevelTable.entrySet()) {
    this.deliverExecutorService.schedule(
        new DeliverDelayedMessageTimerTask(entry.getKey(), offsetTable.getOrDefault(entry.getKey(), 0L)),
        FIRST_DELAY_TIME, TimeUnit.MILLISECONDS);
}
```

每个任务干三件事：

1. 从持久化的 `offset` 开始，顺序读本 level 对应 ConsumeQueue 的条目；
2. 用 `storeTimestamp + delayLevelTable.get(level)` 算到期时间，未到期就 `scheduleNextTimerTask(currOffset, DELAY_FOR_A_WHILE=100ms)` 轮询等待；
3. 到期则 `messageTimeUp`：清掉 `DELAY_TIME_LEVEL` 等属性、恢复 `REAL_TOPIC`/`REAL_QUEUE_ID`，把消息**重新 put 一次**，然后推进 offset。

`offset` 通过 `delayOffset.json` 持久化（`DelayOffsetSerializeWrapper`），周期由 `flushDelayOffsetInterval` 控制；Broker 重启后从文件恢复，`correctDelayOffset()` 会把越界偏移钳回 `[cqMin, cqMax]`。

**边界**：

| 局限 | 原因 | 表现 |
| --- | --- | --- |
| 只有 18 档 | 队列数 = 级别数，扫描任务按队列固定 | 要 45 分钟只能用 30m 或 1h；改配置要重启 |
| 精度约 1s | 扫描粒度 100ms + 存储时间与投递时间差 | 大批量同级别消息可能延迟数秒投递 |
| 单级别单队列、单线程扫描 | 一个 level 的 CQ 是一个队列 | 某档位堆积时这一档整体变慢 |
| 长延迟占存储 + 写放大 | 消息一直躺在 SCHEDULE_TOPIC，到期重写 CommitLog + 建新索引 | 2h 档堆积放大占用；延迟消息存储/IO 成本约 2 倍 |
| 不可直接消费 | `SCHEDULE_TOPIC_XXXX` 是系统 Topic，客户端订阅会被拒 | 排查要看内部 CQ/管理工具，不能建个消费者直接读 |

### 2.5 示例：4.x 发一条 30 分钟延迟消息

```java
DefaultMQProducer producer = new DefaultMQProducer("pg_order");
producer.setNamesrvAddr("127.0.0.1:9876");
producer.start();
Message msg = new Message("TP_ORDER_TIMEOUT", "ORDER", orderId, body);
msg.setDelayTimeLevel(16);              // 16 -> 30m，对应默认表第 16 档
SendResult result = producer.send(msg); // result.getSendStatus() 应检查
```

**实践建议**：在配置中心维护「业务语义 → level」的映射（如 `ORDER_TIMEOUT_30M = 16`），不要让业务代码里散落魔法数字；改 `messageDelayLevel` 前先确认所有历史映射仍然指向预期时长。

**追问：4.x 延迟消息为什么精度只能到秒级？**
因为它是「定时任务轮询队列」而不是「按到期时间精确调度」：任务每 100ms 看一次队头，未到期就再等 100ms，加上同档位消息是单队列顺序处理，队头一旦堵住后面全部顺延。

---

## 3. 5.x：任意时间定时消息

### 3.1 结论

**结论**：5.x 保留 4.x 的延迟级别（兼容老客户端与重试机制），同时新增**任意时刻**定时消息：消息带 `TIMER_DELIVER_MS` 属性进 Broker 后，被改写进 `rmq_sys_wheel_timer`，由 `TimerMessageStore` 用「时间轮定位槽位 + 定时日志存索引」的方式调度，默认精度 1s，可通过 `timerPrecisionMs` 调。

### 3.2 三个组件各干什么

| 组件 | 位置 | 职责 | 一句话 |
| --- | --- | --- | --- |
| `TimerWheel` | `store/.../timer/TimerWheel.java` | 槽位索引：`delayedTime → {firstPos, lastPos, num, magic, timeMs}` | 「哪个时间点有哪些消息」的目录 |
| `TimerLog` | `store/.../timer/TimerLog.java` | 定长单元 append-only 日志，每个单元记录 `prevPos/offsetPy/sizePy/delayedTime/magic` | 「消息索引本体」，按槽位串成链表 |
| `TimerMessageStore` | `store/.../timer/TimerMessageStore.java` | 编排写入/读取/恢复/主从同步的调度器 | 时间轮与 CommitLog 之间的搬运工 |

**为什么拆成时间轮 + 日志两层？**
时间轮槽位只需要存「链表头尾 + 数量」，常驻内存、体积小；真正的索引（CommitLog 偏移、长度、到期时间）落在 `TimerLog` 的顺序日志里，可持久化、可恢复。两者叠加，既避免「一个大 PriorityQueue 全在内存、重启全丢」，又避免「每次都扫 DB 找到期消息」。

### 3.3 写入路径：从属性到时间轮

**机制**（`HookUtils#transformTimerMessage`，5.5.1 已核对）：

1. 客户端设置 `TIMER_DELIVER_MS`（绝对毫秒时间戳）、`TIMER_DELAY_SEC` 或 `TIMER_DELAY_MS`（相对延迟）之一；Broker 算出 `deliverMs`（相对延迟用 Broker 当前时间 + 延迟）；
2. 校验：`deliverMs > now` 且（没有 delayLevel 时）`deliverMs - now <= timerMaxDelaySec * 1000`，否则返回 `WHEEL_TIMER_MSG_ILLEGAL` 拒写；
3. 按 `timerPrecisionMs` 量化（`deliverMs / precision * precision`，整除时再减一个 precision）；流控 `isReject(deliverMs)` 命中返回 `WHEEL_TIMER_FLOW_CONTROL`；
4. 写属性 `TIMER_OUT_MS`、`REAL_TOPIC`、`REAL_QUEUE_ID`，Topic 改为 `rmq_sys_wheel_timer`、队列固定 0。

```java
if (deliverMs > System.currentTimeMillis()) {
    if (delayLevel <= 0 && deliverMs - System.currentTimeMillis()
            > storeConfig.getTimerMaxDelaySec() * 1000L) {
        return new PutMessageResult(PutMessageStatus.WHEEL_TIMER_MSG_ILLEGAL, null);
    }
    int p = storeConfig.getTimerPrecisionMs();
    deliverMs = (deliverMs % p == 0) ? deliverMs - p : deliverMs / p * p;  // 量化
    ...
    MessageAccessor.putProperty(msg, MessageConst.PROPERTY_TIMER_OUT_MS, deliverMs + "");
    msg.setTopic(TimerMessageStore.TIMER_TOPIC);   // rmq_sys_wheel_timer
    msg.setQueueId(0);
}
```

写入之后，`TimerMessageStore` 内部还有两级服务：

- `TimerEnqueueGetService`：消费 `rmq_sys_wheel_timer` 的 ConsumeQueue，解析 `TIMER_OUT_MS`，构造 `TimerRequest`；
- `TimerEnqueuePutService`：`doEnqueue` 把定长单元 append 到 `TimerLog`，并更新对应槽位的 `firstPos/lastPos/num`。

若消息的投递时间已经早于当前写时间（写延迟了），直接塞进 `dequeuePutQueue` 立即投递，不再进日志。

### 3.4 读取路径：槽位链表 + 回写真实 Topic

```mermaid
flowchart LR
    Q["rmq_sys_wheel_timer<br/>queue 0"] --> EG["TimerEnqueueGetService<br/>读 CQ + 解析 TIMER_OUT_MS"]
    EG --> EP["TimerEnqueuePutService<br/>TimerLog 追加 + 更新槽位"]
    EP --> W["TimerWheel 槽位<br/>按 precision 对齐"]
    W --> DG["TimerDequeueGetService<br/>读当前槽位，prevPos 反向遍历"]
    DG --> DM["TimerDequeueGetMessageService<br/>按 offsetPy 读 CommitLog"]
    DM --> DP["TimerDequeuePutMessageService<br/>恢复 REAL_TOPIC 重投"]
    DP --> C["Consumer"]
```

要点：

- **读取是「按时间推进」而不是「按 offset 顺序」**：`currReadTimeMs` 每次加一个 `precisionMs`，取该槽位链表，用 `prevPos` 从尾部往回走（`addFirst`）恢复时间顺序；
- **删除/回滚优先**：`needDelete(magic)` 的单元先投递「删除意图」再投正常消息，避免业务先收到再收到删除；
- **roll（滚动）**：到期时间超出轮覆盖窗口（`timerRollWindowSlot`，默认 2 天）时放进较近槽位并打 `MAGIC_ROLL`，到期再重新入轮——固定大小的时间轮因此能表达很长延迟；
- **重投失败重试 3 次**：`TimerDequeuePutMessageService` 用 `doPut` 写真实 Topic，失败最多 3 次（除非开 `timerEnableRetryUntilSuccess`）。

### 3.5 参数表（5.5.1 源码已核对默认值）

| 参数 | 默认值 | 作用 | 调优方向 |
| --- | --- | --- | --- |
| `timerPrecisionMs` | `1000` | 槽位精度；setter 向下归一（600→500、1500→1000，不报错） | 调小精度更高但扫描开销大 |
| `timerMaxDelaySec` | `3600*24*3`（3 天，源码默认；官方文档称 24h） | 单条定时消息最大延迟 | 调大需评估存储 |
| `timerWheelEnable` | `true` | 关闭后 timer 消息被拒（`WHEEL_TIMER_NOT_ENABLE`） | 紧急开关 |
| `timerCongestNumEachSlot` | `Integer.MAX_VALUE` | 单槽位上限，超限流控（1x~2x 随机拒绝） | 防同刻消息打爆 |
| `timerRollWindowSlot` | `3600*24*2`（2 天） | 滚动窗口，超出则 roll | 与最大延迟配套 |
| `timerFlushIntervalMs` | `1000` | 时间轮/日志刷盘周期 | 可靠性优先可调小 |
| `timerStopEnqueue` / `timerStopDequeue` | `false` | 分别停止入库/投递 | 运维止血，不丢消息只停推进 |
| `timerSkipUnknownError` / `timerEnableRetryUntilSuccess` | `false` | 未知错误跳过；回写失败无限重试（默认 3 次） | 可用性 vs 正确性 |

内部常量（`TimerMessageStore`）：`TIMER_WHEEL_TTL_DAY = 7`（时间轮覆盖 7 天）、`TIMER_BLANK_SLOTS = 60`（末尾留空槽避免读到未写入区域）、`TIMER_TOPIC = rmq_sys_wheel_timer`。

**边界（很关键）**：源码注释明确写着——时间轮总跨度 7 天，**Broker 停机超过这个窗口会导致定时消息丢失**（`// If the broker shutdown last more than the configured days, will cause message loss`）。所以「定时消息持久化」不等于「无限期可靠」，长停机必须靠业务补偿扫描兜底。

### 3.6 精度与吞吐的权衡

| 维度 | 4.x 级别 | 5.x 定时消息 |
| --- | --- | --- |
| 可选时刻/精度 | 18 个固定档位，约 1s | 任意时刻，默认 1s，可调 100ms |
| 调度结构 | 每 level 一个队列 + 一个线程 | 时间轮槽位 + 定时日志链表 |
| 长延迟 | 受档位限制 | 受 `timerMaxDelaySec` 限制，超出用 roll |
| 堆积观测 | 各 level 的 `delayOffset/maxOffset` | `TimerMetrics` + `calcTimerDistribution` |

**为什么 5.x 能任意时刻？** 它不再用「一个级别一个队列」表达延迟，而是用「到期时间 → 槽位」映射：槽位数固定（`TIMER_WHEEL_TTL_DAY * 86400` = 604800 个，精度 1s 时覆盖 7 天），每个槽位可挂任意多条消息，时间轴因此连续。代价是索引结构（TimerLog）更复杂、恢复要重建时间轮、同刻消息会挤在同一个槽。

### 3.7 5.x 对 4.x `delayTimeLevel` 的兼容

**结论**：5.x Broker 同时保留两条路径，**`delayTimeLevel` 优先**：

- 客户端设了 `delayTimeLevel > 0` → `checkIfTimerMessage` 直接返回 false，并清掉 timer 属性，走 4.x 的 `SCHEDULE_TOPIC_XXXX` + `ScheduleMessageService`；
- 没设 delayLevel、只带 timer 属性 → 走 5.x 时间轮；
- **remoting 并发消费**的重试消息（第 5 节）本质是 `delayTimeLevel = 3 + reconsumeTimes`，在 5.x 上仍走 4.x 那套级别延迟、不是时间轮；5.x gRPC/POP 消费不走级别，而是 RetryPolicy 的指数退避 / 消息不可见时间（invisibleDuration）。

兼容性边界：

| 场景 | 行为 |
| --- | --- |
| 4.x 客户端 + 5.x Broker | 正常：delayLevel 走老路径 |
| 5.x 客户端（remoting）+ 4.x Broker | **timer 属性不识别**，消息立即投递（属性只是普通属性），延迟失效 |
| 5.x 客户端 + 5.x Broker，同时设 level 和 timer / Broker 关闭 `timerWheelEnable` | level 优先且 timer 属性被清掉；关闭后 timer 消息被拒，delayLevel 不受影响 |

**实践**：升级顺序必须「先 Broker 后客户端」，回滚时先回滚客户端；灰度期间不要依赖「客户端设了绝对时间就一定有延迟」，要在消费端做「是否已到期」的校验（见 8.1）。

### 3.8 示例：5.x 定时消息 API（重要纠偏）

**remoting 客户端没有 `setDeliveryTimestamp` 方法**（5.5.1 `Message.java` 已核对），正确的是：

```java
Message msg = new Message("TP_ORDER_TIMEOUT", "ORDER", orderId, body);
msg.setDeliverTimeMs(System.currentTimeMillis() + 30 * 60 * 1000L); // 绝对时刻，客户端时钟
msg.setDelayTimeSec(30 * 60);      // 相对延迟，Broker 时钟（二选一）
producer.send(msg);
```

| API | 属性键 | 语义 | 时钟依赖 |
| --- | --- | --- | --- |
| `setDeliverTimeMs(long)` | `TIMER_DELIVER_MS` | 绝对毫秒时间戳 | 客户端时钟 |
| `setDelayTimeSec(long)` | `TIMER_DELAY_SEC` | 相对秒 | Broker 时钟 |
| `setDelayTimeMs(long)` | `TIMER_DELAY_MS` | 相对毫秒 | Broker 时钟 |
| `setDelayTimeLevel(int)` | `DELAY_TIME_LEVEL` | 4.x 档位 | 无 |

新 gRPC SDK 里对应的是 `MessageBuilder#setDeliveryTimestamp(...)`，官方示例传入的是毫秒时间戳 `long`（如 `System.currentTimeMillis() + 10*60*1000`），与 remoting 的 `setDeliverTimeMs(long)` 不是同一个类；具体参数类型以所用 SDK 版本为准（gRPC SDK 本文未逐行核源码）。

**实践建议**：订单超时这类「从现在起 N 分钟」用 `setDelayTimeSec`，避免客户端时钟快 5 分钟导致实际只延迟 25 分钟；「每天 9 点」这类绝对时刻用 `setDeliverTimeMs`，同时保障 NTP。

---

## 4. 延迟消息的边界

### 4.1 在 Broker 端怎么存、怎么计数

| 维度 | 4.x | 5.x |
| --- | --- | --- |
| 延迟消息所在 Topic | `SCHEDULE_TOPIC_XXXX`（18 个队列） | `rmq_sys_wheel_timer`（1 个队列） |
| 索引/进度 | 普通 ConsumeQueue（20B）+ `delayOffset.json` | TimerLog 定长单元 + 时间轮槽位 + `TimerCheckpoint` |
| 能否直接订阅 | 不能，系统 Topic 校验会拒 | 不能，同上 |
| 计数口径 | 算 SCHEDULE_TOPIC 的写入；`scheduleMessageOffset` 统计每 level 的 offset | `TimerMetrics` 的 enqueue/dequeue/delete 计数 + 槽位分布 |
| 到期后的消息 | 重写 CommitLog，原消息变成「已消费」 | 重写 CommitLog 到真实 Topic |

**排查含义**：延迟消息堆积在 `SCHEDULE_TOPIC_XXXX` 或 `rmq_sys_wheel_timer` 里，**不会体现在业务 Topic 的堆积上**。看业务 Topic 的 lag 是 0，不代表延迟消息没积压。

### 4.2 不支持事务与批量

- **批量**：`MessageBatch#generateFromList` 对 `delayTimeLevel` / `delayTimeMs` / `delayTimeSec` / `deliverTimeMs` 任一大于 0 直接抛 `UnsupportedOperationException("Delayed messages are not supported for batching")`（5.5.1 已核对，timer 属性同样被拒）；要延迟就逐条发。
- **事务**：事务消息**禁止**自定义延迟/定时——remoting 客户端 `DefaultMQProducerImpl#ensureNotDelayedForTransactional` 在 `sendMessageInTransaction` 入口检查上述四类属性，命中即抛 `MQClientException("Transactional messages do not support delayed delivery")`；5.5.1 的 gRPC 发送路径同样拒绝。正确做法是拆成「事务消息保证本地事务与消息的原子性」+「另一条独立定时消息做超时触发」。

### 4.3 延迟过长与时钟依赖

| 限制/设置 | 4.x | 5.x |
| --- | --- | --- |
| 最大延迟 | 18 档最大 2h（加档要重启，且影响重试映射） | 官方文档：最大 24h；源码 `timerMaxDelaySec` 默认 3 天（`3600*24*3`） |
| 超限行为 | 静默钳到最大 level | 5.5.1 源码返回 `WHEEL_TIMER_MSG_ILLEGAL` 拒写；官方文档称超限「定时不生效、立即投递」；自建集群以部署配置与实测为准 |
| 更长延迟方案 | 多级延迟 + 到期续投 | 调大 `timerMaxDelaySec`；或「短延迟 + 到期续投」；或 DB 定时表 |
| 时钟依赖 | 无（Broker 存储时间 + 档位） | `setDelayTimeSec/Ms` 用 Broker 时钟；`setDeliverTimeMs` 用客户端时钟，快则延迟变长、慢则可能立即投递 |

**边界**：`timerMaxDelaySec` 调大不是免费的——延迟消息一直占 CommitLog，超过时间轮窗口（7 天）的部分要靠 roll 反复重入。超过 7 天的业务（如 30 天会员到期提醒）更适合「每天扫描 + 当天再发短延迟」的两段式。所有机器必须 NTP；「不能早于」的业务消费时再校验时间。

### 4.4 主从切换与重启恢复

- **4.x**：进度在 `delayOffset.json`，主从切换后新主从持久化 offset 继续扫；可能重复投递（至少一次），消费端必须幂等；offset 文件损坏会被 `correctDelayOffset` 钳回队列范围，可能重复也可能跳过（取决于损坏位置）。
- **5.x**：`TimerCheckpoint` 记录 `lastReadTimeMs`、`lastTimerLogFlushPos`、`lastTimerQueueOffset`、`masterTimerQueueOffset`；重启时从 checkpoint 之后扫描 TimerLog 重建槽位并截断脏数据。从库升主时用 `masterTimerQueueOffset` 对齐，源码注释提示 **master→slave→master 的切换窗口内 readTime 前移可能丢消息**。
- **共同边界**：延迟消息的可靠性是「至少一次 + 可能丢窗口」，不能当精确闹钟；关键业务必须有「到期未处理」的对账扫描。

### 4.5 监控什么

| 指标/对象 | 含义 | 告警建议 |
| --- | --- | --- |
| 4.x `scheduleMessageOffset_{level}` | 每 level 的 `delayOffset,maxOffset` | 差值持续上涨 → 该档位堆积 |
| 5.x `TimerMetrics` enqueue/dequeue | 入轮/出轮速率 | 入 >> 出 持续 → 投递侧异常 |
| 5.x 槽位分布 | 未来各时间段的定时消息量 | 某时刻尖峰 → 打散投递时间 |
| `WHEEL_TIMER_FLOW_CONTROL` / `MSG_ILLEGAL` | 流控拒绝 / 参数非法 | 同刻消息过多 / 业务配置错 |
| DLQ 消息数（第 6 节） | `%DLQ%group` 增长 | > 0 即告警 |

---

## 5. 消费重试

### 5.1 结论与全景

**结论**：消费失败不是「原队列重放」，而是**客户端把消息发回 Broker，Broker 把它写进 `%RETRY%{consumerGroup}` 并附加延迟级别**；并发重试耗尽后进 `%DLQ%{consumerGroup}`（顺序消费默认原地无限重试，显式设上限后同样经 `%RETRY%` 落 DLQ）。并发消费与顺序消费的重试路径完全不同：前者「退回 Broker 延迟重投」，后者「原地挂起重试」。

```mermaid
flowchart TD
    F["消费失败"] --> M{"消费模式"}
    M -->|并发 CONCURRENTLY| SB["sendMessageBack<br/>Broker 计算 delayLevel = 3 + reconsumeTimes"]
    SB --> RT["%RETRY%group（默认 1 个队列）"]
    RT --> DL{"reconsumeTimes >= retryMaxTimes(16)?"}
    DL -->|否| RE["按延迟级别重投"]
    RE --> F
    DL -->|是| DQ["%DLQ%group"]
    M -->|顺序 ORDERLY| SU["原地 SUSPEND<br/>suspendCurrentQueueTimeMillis"]
    SU --> OD{"超过 maxReconsumeTimes?"}
    OD -->|否| SU
    OD -->|是| DQ2["转投 %RETRY%<br/>Broker 判死信 → %DLQ%"]
```

### 5.2 并发消费：退回 Broker，按级别递增

**机制**（5.5.1 `AbstractSendMessageProcessor#consumerSendMsgBack` 已核对）：

1. 客户端 `ConsumeMessageConcurrentlyService#processConsumeResult` 收到 `RECONSUME_LATER`，把 `ackIndex` 置 -1（整批都算失败），对每条消息调 `sendMessageBack`（请求带 `group`/`offset`/`originTopic`/`delayLevel`/`maxReconsumeTimes`）；
2. Broker 读回原消息，构造新消息写入 `%RETRY%group`：
   - `delayLevel == 0` 时算 `delayLevel = 3 + msgExt.getReconsumeTimes()`；
   - `reconsumeTimes + 1` 写进新消息；
   - 首次重试时把原 Topic 记到 `RETRY_TOPIC` 属性；
   - `ORIGIN_MESSAGE_ID` 记录最初的消息 ID；
3. 新消息带 delayLevel 进 CommitLog 时又被 `transformDelayLevelMessage` 改写到 `SCHEDULE_TOPIC_XXXX`，到期后回到 `%RETRY%group` 被再次消费。

```java
if (msgExt.getReconsumeTimes() >= maxReconsumeTimes || delayLevel < 0) {
    isDLQ = true;
    newTopic = MixAll.getDLQTopic(requestHeader.getGroup());   // %DLQ%group
    queueIdInt = randomQueueId(DLQ_NUMS_PER_GROUP);            // 1
    ...
} else {
    if (0 == delayLevel) { delayLevel = 3 + msgExt.getReconsumeTimes(); }
    msgExt.setDelayTimeLevel(delayLevel);
}
```

**边界**：

- `%RETRY%group` 的队列数由订阅组 `retryQueueNums` 决定，**默认 1**——同一组的所有重试挤在一个队列，重试风暴时这里是瓶颈；重试消息的文件在 `%RETRY%` 名下，索引却先进 `SCHEDULE_TOPIC_XXXX`，所以堆积可能在两处都体现；
- 广播消费（BROADCASTING）**不会退回 Broker**，失败只打日志丢弃；`sendMessageBack` 本身失败时客户端把 `reconsumeTimes+1` 并在本地 5s 后重投，不经过级别机制。

### 5.3 16 次重试的延迟序列

默认 `retryMaxTimes = 16`（`SubscriptionGroupConfig`，5.5.1 已核对），`retryQueueNums = 1`。因为 `delayLevel = 3 + reconsumeTimes`，而 level 3 是 10s：

| 重试 | level | 延迟 | 累计 | 重试 | level | 延迟 | 累计 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | 3 | 10s | 10s | 9 | 11 | 7m | 28m40s |
| 2 | 4 | 30s | 40s | 10 | 12 | 8m | 36m40s |
| 3 | 5 | 1m | 1m40s | 11 | 13 | 9m | 45m40s |
| 4 | 6 | 2m | 3m40s | 12 | 14 | 10m | 55m40s |
| 5 | 7 | 3m | 6m40s | 13 | 15 | 20m | 1h15m40s |
| 6 | 8 | 4m | 10m40s | 14 | 16 | 30m | 1h45m40s |
| 7 | 9 | 5m | 15m40s | 15 | 17 | 1h | 2h45m40s |
| 8 | 10 | 6m | 21m40s | 16 | 18 | 2h | 4h45m40s |

第 17 次消费再失败（`reconsumeTimes = 16`）即转 `%DLQ%`。

**结论**：默认策略是「约 4 小时 46 分内重试 16 次，间隔从 10s 递增到 2h」。对「下游抖动几分钟」够用，对「下游维护 2 小时」不够——要么调大 `retryMaxTimes`（会拉长死信到达时间），要么把这类失败直接判死信并走补偿。

### 5.4 顺序消费：原地重试，不丢顺序

**机制**（`ConsumeMessageOrderlyService`）：

- 消费失败返回 `SUSPEND_CURRENT_QUEUE_A_MOMENT`，客户端**不把消息发回 Broker**，而是让当前队列暂停一段时间（`suspendCurrentQueueTimeMillis`，默认 1000ms）后从同一条消息重试；
- 这样保证「前一条没成功，后一条绝不处理」，顺序不破；代价是**队头阻塞**，一条毒消息能把整个队列卡住；
- 默认 `maxReconsumeTimes = -1`（内部按 `Integer.MAX_VALUE` 处理）表示不限次数；显式设上限后，达到上限的消息由客户端作为普通消息投到 `%RETRY%group`，Broker 对有序组（rebalance 锁未过期）会直接转 `%DLQ%`，同时当前队列继续消费后续消息。

```java
consumer.registerMessageListener((MessageListenerOrderly) (msgs, context) -> {
    try { handle(msgs.get(0)); return ConsumeOrderlyStatus.SUCCESS; }
    catch (Exception e) {
        context.setSuspendCurrentQueueTimeMillis(1000);  // 暂停 1s 再试
        return ConsumeOrderlyStatus.SUSPEND_CURRENT_QUEUE_A_MOMENT;
    }
});
```

**边界**：顺序消费的「无限重试」在毒消息场景下等于「永久卡死」。生产上必须给顺序消费设 `maxReconsumeTimes`（如 16），让超限消息转投 `%RETRY%` 后由 Broker 落 `%DLQ%` 并告警，否则一个反序列化 bug 能让整个队列停摆。

### 5.5 重试消息上有什么属性

| 属性 | 含义 | 谁写 |
| --- | --- | --- |
| `RETRY_TOPIC` | 原始业务 Topic（首次重试时写入） | 并发：Broker；顺序：客户端 |
| `ORIGIN_MESSAGE_ID` / `reconsumeTimes` | 最初 msgId / 已重试次数（每次 +1） | Broker |
| `DELAY_TIME_LEVEL` | 本次重试的延迟级别 | Broker |
| `REAL_TOPIC` / `REAL_QUEUE_ID` | 延迟消息（含重试消息）改写前的真实 Topic/队列 | `transformDelayLevelMessage` |

**注意纠偏**：重试消息记录原始 Topic 用的是 `RETRY_TOPIC`，不是 `REAL_TOPIC`；`REAL_TOPIC` 是「延迟消息改写」用的。重试次数看消息属性 `reconsumeTimes`，别用消费日志次数推断（Broker 拒绝退回后客户端会本地补投）。

**5.x gRPC 差异**：新客户端（rocketmq-clients）不用延迟级别，而是 `setRetryPolicy(RetryPolicy)` 的指数退避（`maxAttempts`/`initialBackoff`/`maxBackoff`/`backoffMultiplier`），超限进 `%DLQ%group`；默认值与秒数本文未逐行核实。同一 Broker 上 remoting 老客户端走级别重试，排查先看客户端类型。

---

## 6. 死信队列

### 6.1 什么时候进 DLQ

**结论**：`%DLQ%{consumerGroup}` 不是可以手动「打开」的开关，而是重试到顶后的兜底：并发消费由 Broker 在 `consumerSendMsgBack` 里按次数转，顺序消费由客户端转投 `%RETRY%` 后经 `handleRetryAndDLQ` 转：

- 并发消费：`msgExt.getReconsumeTimes() >= maxReconsumeTimes`（默认 16）或客户端显式 `delayLevel < 0` → DLQ；
- 顺序消费：默认 `-1` 一直原地重试；显式设上限且达到后，客户端转投 `%RETRY%group`，Broker 因有序组 rebalance 锁未过期（`RebalanceLockManager#isLockAllExpired`，或 `reconsumeTimes > max`）转 `%DLQ%`。

### 6.2 DLQ 的创建、权限与队列数（源码纠偏）

5.5.1 `AbstractSendMessageProcessor#consumerSendMsgBack` 的实际行为：

```java
newTopic = MixAll.getDLQTopic(requestHeader.getGroup());   // %DLQ% + group
queueIdInt = randomQueueId(DLQ_NUMS_PER_GROUP);            // DLQ_NUMS_PER_GROUP = 1
topicConfig = masterBroker.getTopicConfigManager().createTopicInSendMessageBackMethod(
    newTopic, DLQ_NUMS_PER_GROUP, PermName.PERM_WRITE | PermName.PERM_READ, 0);
```

由此可以纠正两个流传很广的说法：

| 流传说法 | 源码事实（5.5.1） |
| --- | --- |
| 「DLQ Topic 默认只有写权限，要改成读写才能消费」 | 创建时就是 `PERM_WRITE \| PERM_READ`，**不是只写**；老版本/控制台口径可能不同，但 5.5.1 不是这样 |
| 「DLQ 需要 Broker 开开关才会创建」 | 没有开关；重试耗尽即创建（`createTopicInSendMessageBackMethod`）。真正的约束是**生产环境通常关闭自动建 Topic/订阅组**，所以需要运维预先建 `%DLQ%group` 和消费组 |

真正会挡住你消费 DLQ 的是：

1. 订阅组不存在：消费 DLQ 要新建一个消费者组（不能复用原组），`autoCreateSubscriptionGroup=false` 时要先建组；
2. Topic 不存在且 `autoCreateTopicEnable=false`：要预建 `%DLQ%group`；
3. ACL/命名空间：`%DLQ%` 前缀在部分控制台被当系统 Topic，权限策略要单独放行；
4. 原订阅组的 `retryQueueNums <= 0` 时，Broker 直接返回成功但**不写重试也不写 DLQ**（源码里有这个提前返回），这点最隐蔽。

### 6.3 怎么消费 DLQ

```java
// 用专门的消费组订阅死信 Topic，不要复用原消费组
DefaultMQPushConsumer dlqConsumer = new DefaultMQPushConsumer("cg_order_dlq_inspector");
dlqConsumer.subscribe("%DLQ%cg_order_timeout", "*");
dlqConsumer.registerMessageListener((MessageListenerConcurrently) (msgs, ctx) -> {
    for (MessageExt msg : msgs) {
        // 记录 RETRY_TOPIC / ORIGIN_MESSAGE_ID / reconsumeTimes；修数据后幂等重投原 Topic
    }
    return ConsumeConcurrentlyStatus.CONSUME_SUCCESS;
});
dlqConsumer.start();
```

**边界**：DLQ 消费也是「至少一次」，重放会重复；重放前必须先修根因（否则再进一次 DLQ），并用业务唯一键去重。控制台的重发功能底层就是「读出来再投一次」。

### 6.4 排查与补偿闭环

1. **看增长**：`%DLQ%group` 的消息量/速率，按 `RETRY_TOPIC` 分组看是哪个业务 Topic；
2. **看原因**：抽样消息的异常栈（消费端日志按 `ORIGIN_MESSAGE_ID` 关联）、`reconsumeTimes` 分布；
3. **分类**：数据问题（脏数据/格式变更）、依赖问题（下游长时间不可用）、代码问题（反序列化 bug）；
4. **补偿**：数据问题修数据后重放；依赖问题等下游恢复后重放；代码问题修复后灰度重放；
5. **防复发**：DLQ 数量 > 0 即告警、每日对账、重放工具幂等。

### 6.5 与 Kafka 自建 DLQ、RabbitMQ DLX 对比

| 维度 | RocketMQ | Kafka（自建） | RabbitMQ |
| --- | --- | --- | --- |
| 触发方式 | Broker 按重试次数自动转 | 客户端/框架（Spring `DefaultErrorHandler`、`@RetryableTopic`） | Broker 按 DLX 规则自动转 |
| 重试位置 | `%RETRY%group` + 延迟级别 | retry topic（阻塞式或独立 topic） | 原队列重入或 retry 队列 |
| 延迟能力 | 原生级别/定时 | 无原生，靠 retry topic + 定时器 | TTL + DLX 组合 |
| 死信存放 | `%DLQ%group`（系统 Topic，1 队列） | 自定义 `xxx.DLT` Topic | 指定 exchange/routing key |
| 消费方式 | 新消费组订阅 `%DLQ%group` | 普通消费者订阅 DLT | 绑定死信 exchange 的队列 |
| 运维成本 | 低（内置）但可观测性弱 | 高（全靠自建） | 中（DLX 配置复杂） |
| 典型坑 | DLQ 无人消费、组/Topic 未预建 | 重试阻塞 poll、顺序破坏 | DLX 循环、TTL 队列粒度 |

**选型判断**：RocketMQ 的 DLQ 胜在「开箱即用」，输在「默认 1 个队列 + 可观测性弱」；Kafka 的 DLQ 完全靠自己搭，但灵活；RabbitMQ 的 DLX 表达力最强，配置也最绕。

---

## 7. 消息过滤

### 7.1 Tag 过滤：Broker 哈希粗筛 + 客户端精确匹配

**结论**：Tag 过滤是两级的——Broker 用 ConsumeQueue 里存的 **tag hashCode** 做一次廉价粗筛（避免读 CommitLog），客户端再用 tag 字符串做精确匹配。**哈希冲突只会导致多投递，不会误过滤**。

**机制**：

- 消息的 tags 字符串在写入时被 `tagsString2tagsCode` 转成 `String.hashCode()`（Java 32 位 int），存进 ConsumeQueue 条目的最后 8 字节（20B = 8B offset + 4B size + 8B tag hash 字段）；
- 订阅表达式 `TagA || TagB` 被解析成 `SubscriptionData#codeSet`（hash 集合）；
- Broker 的 `ExpressionMessageFilter#isMatchedByConsumeQueue` 只做 `codeSet.contains(tagsCode)`；
- 客户端 `PullAPIWrapper#processPullResult` 再用 `subscriptionData.getTagsSet().contains(msg.getTags())` 精确匹配。

```mermaid
flowchart LR
    P["Pull 请求<br/>TagA || TagB"] --> BQ["遍历 ConsumeQueue<br/>20B: offset + size + tagHash"]
    BQ --> H{"tagHash ∈ codeSet?"}
    H -->|否| SKIP["跳过，不读 CommitLog"]
    H -->|是| CL["读 CommitLog 返回消息"]
    CL --> C["客户端 tagsSet.contains(tags)<br/>字符串精确匹配"]
```

**哈希冲突原理**：`String.hashCode()` 是 32 位，两个不同 tag 完全可能撞到同一个值（tag 集合越大越容易）。Broker 看到 hash 命中就放行，客户端随后用字符串比对发现不匹配而丢弃——所以**不会漏消息，只会多传一点**。这也是「tag 过滤不保证 Broker 侧 100% 精确」的原因，但对业务无感。

**边界**：

| 边界 | 说明 |
| --- | --- |
| 单值语义 | 一条消息的 tags 是一个字符串，不要拿它做多维路由；多维条件用属性 + SQL92 |
| 表达式复杂度 / 订阅 `*` | `||` 的 tag 越多 `codeSet` 越大、粗筛越弱；订阅 `*` 全部放行，退化为全量拉取 |
| 空 tag | 消息没 tag 而订阅有 tag → 客户端直接丢弃 |
| 不能改 tag | tag 是消息属性，消费侧无法重写 |

**过滤在哪一侧做？** 两级都在做，但职责不同：Broker 只做 hash 粗筛省 IO，客户端做精确匹配保正确。所以「tag 过滤省不省带宽」取决于 hash 命中率——tag 少、命中率低时省得多，订阅 `*` 或表达式很宽时几乎不省。

### 7.2 SQL92 过滤：属性 + BloomFilter + 表达式求值

**结论**：SQL92 过滤让 Broker 按消息属性做条件筛选，支持 `>、>=、<、<=、=、<>、BETWEEN、IN、IS NULL、IS NOT NULL` 和 `AND/OR/NOT`；代价是要开 `enablePropertyFilter`、依赖 ConsumeQueue 扩展存 BloomFilter 位图、并对每条候选消息在 Broker 侧求值。

**开启方式**（Broker `broker.conf`）：

```properties
enablePropertyFilter=true
enableConsumeQueueExt=true   # SQL 过滤的 BloomFilter 位图存在 CQ Ext 里，不开则退化为逐条读 CommitLog 求值
```

**机制**：

1. 生产者在消息上 `putUserProperty("amount", "199")`、`putUserProperty("region", "sh")`；订阅用 `MessageSelector.bySql("amount > 100 AND region IN ('sh','bj')")`，`ExpressionType = SQL92`；
2. Broker 为每个订阅维护 `ConsumerFilterData`（编译后的表达式 + BloomFilter 数据）；
3. 扫描 ConsumeQueue 时先查 CQ Ext 里的属性位图（BloomFilter）——**一定不满足的直接跳过**，可能满足的才读 CommitLog；
4. 读出来后 `ExpressionMessageFilter#isMatchedByCommitLog` 用 `MessageEvaluationContext` 对属性求值，返回 Boolean。

```java
consumer.subscribe("TP_ORDER",
    MessageSelector.bySql("amount > 100 AND region IN ('sh','bj')"));
```

**边界与代价**：

| 边界 | 说明 |
| --- | --- |
| 只能过滤属性 | 不能过滤消息体（body），body 里的字段要先提取成属性 |
| 属性是字符串 | 数值比较靠运行时解析，类型不一致会得到意外结果 |
| 无属性索引 | BloomFilter 只回答「可能/一定不」，不是精确索引；命中率高时退化为逐条求值 |
| Broker CPU 成本 | 每条候选消息一次表达式求值，高吞吐 Topic 上开销明显 |
| 语法受限 | 没有 `LIKE`、没有函数、没有子查询；比较的是属性键值 |
| 未开开关 | Broker 不支持时 SQL92 订阅会在拉取阶段报错（提示 broker 不支持该过滤类型），不会静默全量投递 |
| 与 Tag 互斥 | 一个订阅只能用一种表达式类型，不能「tag 且 sql」 |

**实践判断**：SQL92 适合「属性维度多、组合条件动态、量中等」的场景（如按地区 + 金额筛订单事件）；高吞吐、条件固定的场景，**分 Topic 或 tag 更划算**——过滤省下的是带宽，付出的是 Broker CPU 和运维复杂度。

### 7.3 5.x gRPC 的过滤表达式

新 gRPC 客户端用统一的 `FilterExpression`（proto `apache.rocketmq.v2.FilterExpression`）：

```java
pushConsumer.subscribe("TP_ORDER", new FilterExpression()
        .setType(ExpressionType.TAG).setExpression("PAID || REFUND"));
// SQL92：setType(ExpressionType.SQL92).setExpression("amount > 100 AND region IN ('sh','bj')")
```

- `ExpressionType` 只有 `TAG` 和 `SQL92` 两种；
- SQL92 仍然依赖 Broker 的 `enablePropertyFilter`；
- gRPC 客户端的过滤在 Proxy/Broker 侧执行，语义与 remoting 一致，但**客户端不做二次 tag 匹配**（过滤完全下推），排查时不要假设「客户端还会兜一层」。

（gRPC 细节为协议口径，本文未逐行核 proxy 源码。）

---

## 8. 实践

### 8.1 订单超时的完整设计

**目标**：下单后 30 分钟未支付自动关单；支付回调与关单并发时不能既关闭又扣款；消息丢失时不能永远不关单。

```mermaid
sequenceDiagram
    participant O as 订单服务
    participant MQ as RocketMQ
    participant C as 关单消费者
    participant DB as 订单库
    O->>DB: INSERT order(status=UNPAID)
    O->>MQ: 发送延迟消息（30m，body 只带 orderId）
    Note over MQ: 4.x: setDelayTimeLevel(16)<br/>5.x: setDelayTimeSec(1800)
    MQ-->>C: 30 分钟后投递
    C->>DB: UPDATE orders SET status=CLOSED<br/>WHERE id=? AND status=UNPAID
    alt 影响行数 = 1
        C->>MQ: 发 OrderClosed 事件
    else 影响行数 = 0（已支付/已关闭）
        C-->>C: 幂等跳过
    end
```

设计要点：

1. **消息体只放 orderId**：消费时回查 DB，避免消息体与 DB 状态不一致；
2. **消费时校验状态**：`UPDATE ... WHERE status='UNPAID'` 是原子 CAS，天然处理「支付回调先到」的竞态；不要先 `SELECT` 再 `UPDATE`；同一订单可能收到多条延迟消息，幂等靠 CAS + 唯一事件 ID；
3. **兜底扫描 + 延迟选择**：延迟消息可能丢（5.x 停机超窗口、4.x offset 损坏），必须有「每 5 分钟扫 `status=UNPAID AND created_at < now-30m`」的对账任务；发送用相对延迟（`setDelayTimeSec`）避免客户端时钟偏差，「整点关单」才用绝对时间 + NTP；
4. **支付回调侧也要防**：支付成功时 `UPDATE ... WHERE status='UNPAID'`，与关单互斥，失败则走退款。

**追问：延迟消息和定时扫表能不能只留一个？**
不能。延迟消息负责「准时」，扫表负责「兜底」；只留延迟消息会因丢消息/停机出现永不关单，只留扫表则精度受扫描周期限制、DB 压力大。生产上两者都要，且以 DB 状态为准。

### 8.2 重试 + 死信 + 告警的治理闭环

```mermaid
flowchart LR
    A["业务消费失败"] --> B["RECONSUME_LATER<br/>进入 %RETRY%"]
    B --> C{"16 次内恢复?"}
    C -->|是| OK["成功"]
    C -->|否| D["%DLQ%group"]
    D --> E["告警：DLQ > 0"]
    E --> F["排查：RETRY_TOPIC / ORIGIN_MESSAGE_ID / 异常栈"]
    F --> G{"根因"}
    G -->|数据| H["修数据 → 重放"]
    G -->|依赖| I["等恢复 → 重放"]
    G -->|代码| J["修复 → 灰度重放"]
    H --> K["幂等重放 + 观察"]
    I --> K
    J --> K
```

治理清单：

- **重试策略**：按业务设 `maxReconsumeTimes`，顺序消费必须设上限；注意 `retryQueueNums=1` 的瓶颈，别把重试当「免费重投」。
- **DLQ 与重放**：DLQ > 0 即告警、按 `RETRY_TOPIC` 拆分；重放要幂等 + 限速 + 灰度，一次性全量重放会打垮下游。
- **对账**：每日核对「业务完成量 vs 消息量」，别只信 MQ 的「发送成功」。

### 8.3 过滤与分 Topic 的取舍

| 场景 | 推荐 | 理由 |
| --- | --- | --- |
| 订单事件按「已支付/已退款」两类下游 | Tag | 两类固定、量大、成本最低 |
| 按地区 + 金额 + 会员等级组合筛选 | SQL92 | 维度多、组合动态 |
| 交易与营销消息 | 分 Topic | SLA/权限/容量完全不同，物理隔离 |
| 低频运维事件 / Tag 膨胀到几十个 | 消费端过滤 / 分 Topic 或 SQL92 | 量小不值得建索引；表达式过长会让粗筛退化 |

**判断口诀**：**分类稳定且少 → Tag；条件组合且动态 → SQL92；SLA 不同或量级悬殊 → 分 Topic；量小且懒得改 → 消费端过滤。**

---

## 9. 边界与排查清单

| 现象 | 可能根因 | 定位方式 | 处置 |
| --- | --- | --- | --- |
| 延迟消息立即投递 / 时间不符 | level 为 0；5.x 属性发给了 4.x Broker；`deliverMs` 已过期；精度量化可能早一个 precision；客户端时钟偏差；4.x 超 18 档被钳到 2h | 看消息属性、Broker 版本、`WHEEL_TIMER_*` 错误码；对比设置值与实际时间 | 修正 level/属性；升级 Broker；NTP；用相对延迟 |
| 延迟消息不投递 | 4.x `delayOffset.json` 损坏；5.x 停机超过 7 天窗口；`timerStopDequeue=true`；主从切换窗口 | 看 `scheduleMessageOffset` 是否推进；TimerMetrics；Broker 日志 | 修 offset/重启；补偿扫描；恢复开关 |
| 定时投递尖峰 | 大量消息同一投递时刻，槽位流控 `WHEEL_TIMER_FLOW_CONTROL` | 槽位分布、流控计数 | 打散投递时间（加随机抖动） |
| 重试消息堆积 | 下游持续故障；`%RETRY%` 单队列；重试风暴 | `%RETRY%group` lag、`SCHEDULE_TOPIC` offset | 修下游；扩容；临时降级 |
| DLQ 无人消费 | 未建消费组/Topic；无告警；以为会自动处理 | 查 `%DLQ%group` 增长与订阅关系 | 建组、接告警、补 SOP |
| SQL 过滤慢 | 未开 `enableConsumeQueueExt`；属性命中率高；Broker CPU 打满 | Broker CPU、CQ Ext 状态、过滤命中率 | 开 CQ Ext；改用 Tag/分 Topic；降订阅范围 |
| Tag 过滤多收/收不到 | 多收是 hash 冲突（正常）；收不到是 tag 写错、消息无 tag、多 tag 字符串不匹配 | 对比消息 tags 与订阅表达式 | 多收无需处理；收不到修正表达式/生产端 tag |
| 顺序消费卡死 | 毒消息无限原地重试 | 队列消费停滞、同一条消息反复出现 | 设 `maxReconsumeTimes`；超限转投 `%RETRY%` 后由 Broker 落 `%DLQ%`、告警 |

---

## 10. 高频追问集

| # | 问题 | 一句话答案 |
| --- | --- | --- |
| 1 | RocketMQ 延迟消息怎么实现？ | 4.x 改写进 `SCHEDULE_TOPIC_XXXX` 按 18 个级别扫描；5.x 改写进 `rmq_sys_wheel_timer` 用时间轮 + TimerLog 调度 |
| 2 | 4.x 能改成任意延迟吗？ | 不能，只能加/改档位且要重启；任意时刻用 5.x |
| 3 | 5.x 时间轮为什么能做到任意时刻？ | 用「到期时间 → 槽位」映射替代「级别 → 队列」，槽位固定但每槽可挂任意多消息；TimerLog 单独存索引，可恢复不全内存 |
| 4 | `timerPrecisionMs` 调小会怎样？ | 精度更高，但槽位推进/恢复更频繁，CPU 与 IO 开销上升 |
| 5 | 延迟消息精度受什么影响？ | 4.x 扫描粒度 + 单队列串行；5.x precision 量化 + 同刻消息量 + 流控 |
| 6 | 延迟消息会重复吗？能当闹钟吗？ | 会重复且可能丢窗口；精度/时钟/主从都有误差，关键业务要状态校验 + 对账 |
| 7 | 延迟消息支持事务和批量吗？ | 都不支持：批量对 delay/timer 属性直接抛异常；事务消息禁止延迟/定时，需拆成事务消息 + 独立定时消息 |
| 8 | 消费重试的延迟怎么算？重试几次？ | `delayLevel = 3 + reconsumeTimes`（10s、30s、1m…2h）；16 次后进 `%DLQ%` |
| 9 | 顺序消费失败怎么办？ | 原地挂起重试（`suspendCurrentQueueTimeMillis`），不退回 Broker，保证顺序但会队头阻塞 |
| 10 | DLQ 怎么消费？ | 新消费组订阅 `%DLQ%group`；需要预建组/Topic，排查后幂等重放 |
| 11 | Tag 过滤在 Broker 还是客户端？ | 两边都做：Broker 用 tag hash 粗筛省 IO，客户端用字符串精确匹配；冲突只多传不漏 |
| 12 | SQL92 过滤为什么慢？ | 依赖 CQ Ext 的 BloomFilter 粗筛 + Broker 逐条表达式求值，命中率高时接近全量扫描 |

---

## 11. 参考资料与源码锚点

**官方文档**

- 定时/延时消息：<https://rocketmq.apache.org/zh/docs/featureBehavior/02delaymessage/>；消费重试：<https://rocketmq.apache.org/zh/docs/featureBehavior/10consumerretrypolicy/>
- 消息过滤：<https://rocketmq.apache.org/zh/docs/featureBehavior/07messagefilter/>；死信队列：<https://rocketmq.apache.org/zh/docs/featureBehavior/11deadletterqueue/>
- 5.0 版本速览：<https://rocketmq.apache.org/zh/version/>

**源码锚点（5.5.1，路径以 tag `rocketmq-all-5.5.1` 为准）**

| 锚点 | 位置 | 用途 |
| --- | --- | --- |
| `MessageStoreConfig#messageDelayLevel` | `store/.../store/config/MessageStoreConfig.java` | 18 档默认值、`timerPrecisionMs`、`timerMaxDelaySec`、`timerWheelEnable` |
| `HookUtils#transformDelayLevelMessage` / `#transformTimerMessage` | `broker/.../broker/util/HookUtils.java` | 4.x 级别改写与钳位；5.x 定时改写、量化、maxDelay、流控 |
| `ScheduleMessageService#start` / `#parseDelayLevel` | `broker/.../broker/schedule/ScheduleMessageService.java` | 每 level 一个 `DeliverDelayedMessageTimerTask`、`delayOffset.json`、`delayLevel2QueueId` |
| `TimerMessageStore` / `TimerWheel` / `TimerLog` / `TimerCheckpoint` | `store/.../store/timer/` | 入轮/出轮/roll/恢复/主从 checkpoint、槽位与定长索引 |
| `AbstractSendMessageProcessor#consumerSendMsgBack` | `broker/.../broker/processor/AbstractSendMessageProcessor.java` | 重试 Topic、`3 + reconsumeTimes`、DLQ 创建与权限 |
| `SubscriptionGroupConfig#retryMaxTimes` | `remoting/.../protocol/subscription/SubscriptionGroupConfig.java` | 默认 16、`retryQueueNums=1` |
| `ConsumeMessageConcurrentlyService#processConsumeResult` / `ConsumeMessageOrderlyService` | `client/.../client/impl/consumer/` | 并发 `RECONSUME_LATER` → `sendMessageBack`；顺序原地重试与 suspend |
| `ExpressionMessageFilter` / `PullAPIWrapper#processPullResult` | `broker/.../broker/filter/`、`client/.../client/impl/consumer/` | tag hash 粗筛、SQL Bloom 预判与求值；客户端 tag 精确匹配 |

**口径说明（务必注意）**

1. **5.x 定时消息的版本归属**：官方定时消息文档标注「版本 5.0」，本文按 5.0.0 引入处理；未逐 PR 核实首个 GA 小版本，升级前请查对应版本的发布说明；
2. **定时消息上限**：官方文档写「最大 24 小时、超限定时不生效并立即投递」；5.5.1 源码 `timerMaxDelaySec` 默认 `3600*24*3`（3 天），超限返回 `WHEEL_TIMER_MSG_ILLEGAL` 拒写。两者不一致，自建集群以部署的 `broker.conf` 与实际版本源码为准；
3. **5.x gRPC `RetryPolicy` 与 `FilterExpression`** 的默认参数本文未逐行核源码；4.x 源码锚点对应 4.9.x（`ScheduleMessageService` 在 store 模块，5.x 移到 broker 模块），类名相同但包路径不同。

---

## 12. 附：一页速记

**延迟消息**
- 4.x：`delayTimeLevel`（1~18）→ `SCHEDULE_TOPIC_XXXX` 的 `level-1` 队列 → 每 level 一个定时任务扫描 → 到期恢复原 Topic 重写。精度约 1s，最大 2h，写放大 2 倍。
- 5.x：`TIMER_DELIVER_MS`/`TIMER_DELAY_SEC` → `rmq_sys_wheel_timer` → TimerLog 定长单元 + TimerWheel 槽位 → 到期恢复 `REAL_TOPIC` 重投。默认 precision 1000ms；`timerMaxDelaySec` 源码默认 3 天、超限拒写，官方文档称最大 24h、超限立即投递。
- 兼容与 API：`delayTimeLevel` 优先，4.x Broker 不认识 timer 属性会立即投递；remoting 用 `setDeliverTimeMs/setDelayTimeSec/setDelayTimeMs`，**没有 `setDeliveryTimestamp`**，gRPC 用 `setDeliveryTimestamp(long 毫秒时间戳，以所用 SDK 为准)`。
- 边界：量化可能略早；停机超 7 天窗口会丢；主从不保证不重不丢；不支持批量；事务消息禁止延迟/定时（客户端直接抛异常），需拆分。

**重试**
- 并发：`RECONSUME_LATER` → `%RETRY%group` → `delayLevel = 3 + reconsumeTimes` → 10s/30s/1m…2h → 16 次后 `%DLQ%`，累计约 4h46m。
- 顺序：原地 suspend（默认 1000ms）无限重试，不退回 Broker，必须设 `maxReconsumeTimes` 防卡死；属性看 `RETRY_TOPIC`（原 Topic）、`ORIGIN_MESSAGE_ID`、`reconsumeTimes`，`REAL_TOPIC` 是延迟改写用的。

**死信与过滤**
- `%DLQ%group`：1 个队列，创建时权限 READ|WRITE（不是「只写」）；门槛是预建订阅组/Topic，DLQ > 0 必须告警。
- Tag：CQ 存 8 字节 hash → Broker `codeSet.contains` 粗筛 → 客户端 `tagsSet.contains` 精确匹配，冲突只多传不漏。
- SQL92：`enablePropertyFilter=true`（+ `enableConsumeQueueExt` 才有 Bloom 位图）→ Broker 逐条求值；不能过滤 body、无 `LIKE`。
- 5.x gRPC：`FilterExpression` 的 `TAG` / `SQL92` 两种类型，过滤全下推。

**一句话**
> 延迟、重试、死信、过滤都是「Broker 侧的一层调度/筛选」：延迟决定「什么时候可见」，重试决定「失败后怎么再来」，死信决定「再来也不行时放哪」，过滤决定「谁能看见」。四者的共同底线是——**业务状态才是事实源，MQ 的消息只是触发器**。


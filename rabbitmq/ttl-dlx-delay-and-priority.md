# RabbitMQ TTL、死信、延迟与优先级

> 一句话概括：RabbitMQ 的「延迟」从来不是一个开关，而是 TTL 过期、DLX 死信、quorum 队列内部延迟三套机制在不同版本上的组合；TTL 决定消息「什么时候算过期」，DLX 决定「过期或失败后去哪」，优先级决定「谁先被投递」——三者的共同前提是：**过期与死信都是惰性的、队头驱动的，延迟消息只是触发器，业务状态才是事实源**。

预计阅读时间：大约 70 分钟

所属主题：[RabbitMQ 常见面试题总结](summary.md)

**版本基线**：RabbitMQ 4.4（官方 Release Information / 4.4 Highlights 日期为 2026-10-20；GitHub release 页标注 2026-10-19）。4.3、4.2 及更早版本的差异随文标注。本文以官方文档 4.4 版、4.3/4.4 Highlights 博客、4.4.0 release notes 与源码为准；凡标「未核实」「文档未写明」的地方，是官方材料没有明确口径或本文未做实机验证的项。

---

## 0. 阅读路线与目录

### 0.1 阅读路线

| 读者 | 建议章节 | 关注点 |
| --- | --- | --- |
| 初级（会用） | 1.1~1.4、2.1~2.2、3.2、5.1、8 | TTL 怎么配、死信怎么触发、延迟队列怎么搭、优先级怎么开 |
| 中级（懂原理） | 1.4~1.5、2.3~2.6、3.3~3.5、5.2~5.4 | 队头扫描、x-death、三种延迟实现的差别、quorum 优先级演进 |
| 高级（能扛事） | 2.7、3.5、4、6、7 | at-least-once 死信、延迟堆积与丢失、毒丸治理、排查清单 |
| 选型/架构 | 0.2、3.5、5.6、7 | 4.3/4.4 原生延迟 vs 插件 vs TTL+DLX，classic/quorum/stream 的能力边界 |

### 0.2 版本事实速查

| 版本 | 关键事实 |
| --- | --- |
| 4.0 | quorum 消息优先级只有 **normal / high 两档**，按 **2:1** 分发（4.0~4.2）；quorum `delivery-limit` 默认改为 **20** |
| 4.2 | Khepri 成为新集群默认元数据存储；Mnesia 仍可用，延迟插件还能工作 |
| 4.3 | quorum 支持 **32 级严格优先级（0~31）**；新增 **delayed retry**；拆分 `acquired-count`/`delivery-count`，支持 **unlimited returns**；**Mnesia 被彻底移除** |
| 4.4 | quorum 原生 **delayed messages**（`x-opt-delivery-time`）与 **deferred messages**；`delivery-limit` 策略变更可作用于存量队列；classic queue 共享存储新增 v2 格式（`.sqs`），新文件默认 v2、存量 v1（`.rdq`）保留，含 v2 文件的节点不能降级到 4.3 及更早 |

**版本纠偏**：4.3 Highlights 里的 “Message delivery delay / Message Scheduler” 是 **VMware Tanzu 商业版**的 Delayed Queue 插件，不是开源 4.3 的能力。开源 4.3 只有 **delayed retry**（消费者退回后的延迟重投），开源 4.4 才有**生产者侧的原生延迟投递**。

### 0.3 目录

1. TTL：队列级与消息级
2. 死信（DLX）：触发、路由与 x-death
3. 延迟队列的三种实现
4. 工程实践：订单超时取消
5. 优先级：classic、quorum 与 stream
6. 毒丸消息与重试边界
7. 边界与排查清单
8. 高频追问集
9. 参考资料与源码锚点

附：一页速记

---

## 1. TTL：队列级与消息级

### 1.1 结论

**结论**：RabbitMQ 有两层 TTL——**队列级 `x-message-ttl`（或策略 `message-ttl`）** 和 **消息级 `expiration` 属性**；同时存在时**取较小值**。TTL 只保证「过期消息不会再被投递」，**不保证到点立即删除**：删除是队头驱动的惰性过程，这是 TTL+DLX 延迟队列精度问题的根源。消息模型本身见 [AMQP 模型与架构](amqp-model-and-architecture.md)。

### 1.2 两种 TTL 的差异

| 维度 | 队列级 TTL | 消息级 TTL |
| --- | --- | --- |
| 配置方式 | 声明参数 `x-message-ttl`；或策略 `message-ttl` | 发布时 `basic.properties.expiration` |
| 值类型 | 非负整数，毫秒 | **数字的字符串形式**，毫秒（如 `"60000"`） |
| 作用范围 | 队列内所有消息（策略方式可追溯已存在的消息） | 单条消息 |
| 动态调整 | 策略可动态改；声明参数声明后不可变 | 发布时决定，之后不可改 |
| 同时存在 | 与消息级取**较小值** | 同左 |
| 典型用途 | 统一保留期；TTL+DLX 延迟队列 | 少量消息需要不同过期时间 |
| 主要风险 | 全队列同一 TTL，无法表达阶梯延迟 | **队头阻塞**：长 TTL 消息挡住短 TTL 消息 |

补充：一条消息被路由到多个队列时，**在每个队列里独立过期**；消息被 requeue 时**原始过期时间保留**，不重新计时；`expiration` 写 `"60"` 就是 60 毫秒，不是 60 秒。

### 1.3 谁先生效：取小，不是覆盖

队列 TTL 60s、消息 `expiration=600000`（10 分钟）时，消息 60s 过期；队列 TTL 60s、消息 `expiration=10000` 时，消息 10s 过期。消息没有 `expiration` 时只看队列 TTL；两者都没有则不过期。线上「我设了 10 分钟，怎么 1 分钟就没了」，通常是队列上还挂着更短的 `message-ttl` 策略。

**TTL = 0**：消息**到达队列时立即过期**，除非它恰好能被立即投递；常被当作 AMQP `immediate` 标志的替代品。与 `immediate` 不同，TTL=0 **不产生 `basic.return`**，发布者不会收到「无法立即投递」的通知；配了 DLX 会直接死信，也是 DLX 热循环的常见来源。注意 `x-expires`（队列空闲过期）与消息 TTL 是两回事，`x-expires` **必须是正整数，不能为 0**；队列整体过期时，队列里的消息**不会**被死信。

### 1.4 过期消息的清理时机：队头驱动

**结论**：RabbitMQ 保证过期消息**不会被投递**（`basic.deliver` 与 `basic.get-ok` 都不返回过期消息），但物理删除/死信是**惰性**的：只有消息到达队头时才真正被丢弃或死信。

| 队列类型 | 过期消息何时被移除/死信 | 备注 |
| --- | --- | --- |
| classic | 消息到达**队头**；队列收到**影响它的策略变更**时也会触发扫描 | 队头后面的过期消息继续占内存/磁盘，并计入队列统计 |
| quorum | 消息到达**队头** | 4.3+ 有优先级时，TTL 扫描**逐优先级层**进行，每层遇到第一条未过期消息即停止 |
| stream | **不支持 TTL** | 用 retention（`max-age` / `max-length-bytes`）按段丢弃最旧数据 |

**为什么队头才删**：队列是 FIFO，broker 不想为每条消息维护定时器（内存与调度成本不可接受），只维护「队头什么时候过期」。这带来两个经典现象：

1. **per-message TTL 会被队头阻塞**：队头是 10 分钟后过期的消息，后面 10 秒后过期的消息只能等前者被消费或过期；期间它已「过期」但仍占资源、计入 `messages_ready`；
2. **TTL 精度不等于配置精度**：即使队列级 TTL 统一，实际删除也取决于队头扫描与队列/消费者推进节奏，通常是「秒级到分钟级」，不是精确闹钟。

classic 与 quorum 的差异：classic 除队头外，策略变更通知也会触发扫描（事后给已有消息加 TTL 策略可能较快生效）；quorum 只在队头推进时处理。两者都**不保证到点即删**。classic 优先级队列里，低优先级的过期消息可能一直排在高优先级消息后面，超过 TTL 也不被删除，只是不投递；quorum 的 TTL 扫描覆盖所有优先级层。

### 1.5 过期对堆积与内存的影响

**结论**：过期但未到队头的消息**仍然占用资源并计入队列统计**，「TTL 配了，队列还是涨」是正常现象，不是 TTL 失效。

| 现象 | 原因 | 处置 |
| --- | --- | --- |
| 队列深度不降 | 过期消息在队头后面，尚未被清理 | 让消费者在线推进队头；或改用队列级统一 TTL |
| 内存/磁盘不释放 | 过期消息仍被存储 | purge、删除队列，或给队列设 `x-expires` |
| quorum 内存偏高 | 每条消息至少 32B 元数据；**使用消息 TTL 时每条再加约 16B** | 控制队列长度，避免超长积压 |
| 消费端看不到消息但队列有量 | 消息已过期，只是还没被移除 | 看 `messages_ready` 与队头时间戳，不要只看消费者日志 |

如果目标是「保留 N 秒后统一丢弃」，用**队列级 TTL**，队头顺序与过期顺序天然一致；如果目标是「每条消息不同延迟」，不要用一个队列配 per-message TTL 硬扛，改用分档队列或 4.4 原生延迟。

### 1.6 示例：声明 TTL 并发布带过期时间的消息

```java
ConnectionFactory factory = new ConnectionFactory();
factory.setHost("localhost");
try (Connection conn = factory.newConnection();
     Channel ch = conn.createChannel()) {
    Map<String, Object> args = new HashMap<>();
    args.put("x-message-ttl", 60_000);                 // 队列级：60 秒
    ch.queueDeclare("cache.invalidation", true, false, false, args);

    AMQP.BasicProperties props = new AMQP.BasicProperties.Builder()
            .expiration("10000")                       // 消息级：10 秒
            .build();
    ch.basicPublish("", "cache.invalidation", props,
            "cache-key-42".getBytes(StandardCharsets.UTF_8));
}
```

**追问：TTL 到期消息为什么没被删除？** 因为删除是队头驱动的；过期消息如果还在队头后面，就会继续占资源。检查 `messages_ready`、队头消息时间戳，以及队列是否根本没有消费者在推进队头。**队列级与消息级同时设置听谁的？** 取较小值，不是互相覆盖。

---

## 2. 死信（DLX）：触发、路由与 x-death

### 2.1 结论

**结论**：死信不是一种特殊队列，而是**队列在四种事件下把消息重新发布到指定 exchange** 的行为。DLX 是普通 exchange，可以是 direct/topic/fanout/headers；死信后的消息带 `x-death` 头，记录「从哪个队列、因为什么、死了几次」。exchange 与 binding 的基础见 [Exchange 与路由](exchanges-and-routing.md)。

### 2.2 四个触发条件

| # | 触发条件 | `x-death.reason` | 说明 |
| --- | --- | --- | --- |
| 1 | 消费者 `basic.reject` / `basic.nack` 且 `requeue=false`；AMQP 1.0 `rejected` | `rejected` | `requeue=true` 只是退回队列，**不触发死信** |
| 2 | 消息 TTL 到期 | `expired` | 官方 DLX 文档写 “per-message TTL”；**队列级 `x-message-ttl` 到期同样走 DLX**，TTL+DLX 延迟队列正依赖此行为 |
| 3 | 队列超过长度限制 | `maxlen` | `x-max-length` / `x-max-length-bytes`；`drop-head` 丢弃队头旧消息，`reject-publish` 拒绝新消息 |
| 4 | quorum 投递次数超过 `delivery-limit` | `delivery_limit` | 默认 20；未配 DLX 时消息被**直接丢弃** |

**容易混淆的两点**：队列整体过期（`x-expires`）**不会**死信队列里的消息；`reject-publish` 默认只拒绝新消息、不产生死信，classic 可用 `reject-publish-dlx` 让被拒新消息进入 DLX，quorum **不支持** `reject-publish-dlx`。

### 2.3 配置：exchange、routing key 与优先级

**结论**：队列通过 `x-dead-letter-exchange` 指定 DLX，通过 `x-dead-letter-routing-key` 指定死信后的 routing key；两者都可用策略（`dead-letter-exchange` / `dead-letter-routing-key`）配置，**声明参数与策略同时存在时，声明参数优先**。

| 配置项 | 说明 |
| --- | --- |
| `x-dead-letter-exchange` | DLX 名称，必须与队列在**同一 vhost**；声明队列时 exchange 可以还不存在，但**死信发生时必须存在**，否则消息被**静默丢弃** |
| `x-dead-letter-routing-key` | 死信后使用的 routing key；不设则沿用消息**原始的所有 routing key**（包括 `CC`，不含 `BCC`） |
| 权限 | 声明队列的用户除队列 configure 权限外，还需要队列的 **read** 权限和 DLX 的 **write** 权限 |
| DLX 类型 | 任意普通 exchange 类型；DLX 自己也可以再配 DLX，形成链式死信 |
| 默认 exchange | DLX 设为 `""` 时走默认 exchange，routing key 通常是队列名，**极易死信回原队列** |

```java
Map<String, Object> args = new HashMap<>();
args.put("x-dead-letter-exchange", "order.dlx");
args.put("x-dead-letter-routing-key", "order.failed");
channel.queueDeclare("order.work", true, false, false, args);

channel.exchangeDeclare("order.dlx", BuiltinExchangeType.DIRECT, true);
channel.queueDeclare("order.dlq", true, false, false, null);
channel.queueBind("order.dlq", "order.dlx", "order.failed");
```

### 2.4 死信时消息被改了什么

死信不是「原样搬运」：`exchange` 字段被替换为**最近一次 DLX** 的名称；routing key 可能被替换为队列配置的 `x-dead-letter-routing-key`；如果 routing key 被替换，**`CC` 头被移除**，`BCC` 头按 Sender-selected distribution 规则移除；**消息原本的 TTL 被移除**，避免在目标队列再次过期，原 TTL 记录在 `x-death.original-expiration`（AMQP 0.9.1）或 `x-death.ttl`（AMQP 1.0）；追加/更新 `x-death` 与 `x-first-death-*` / `x-last-death-*` 头。

### 2.5 x-death 的结构与读法

**结论**：`x-death` 是一个**按最近事件在前排序的数组**，每个元素对应「从某个队列、因某个原因」的死信聚合记录；同一个 `{queue, reason}` 组合会被压缩成一条并累加 `count`。

| 字段（AMQP 0.9.1） | 类型 | 含义 |
| --- | --- | --- |
| `queue` | longstr | 从哪个队列死信出来 |
| `reason` | longstr | `rejected` / `expired` / `maxlen` / `delivery_limit` |
| `count` | long | 该消息**从该队列、因该原因**被死信的次数 |
| `exchange` | longstr | 该消息**因该原因第一次**从该队列死信前所在的 exchange：首次死信就是原始发布 exchange，多跳时是上一跳 DLX |
| `routing-keys` | array of longstr | 该消息因该原因第一次从该队列死信前的 routing keys（含 `CC`，不含 `BCC`）；多跳时是上一跳的 routing keys |
| `time` | timestamp | 该 `{queue, reason}` **第一次**死信的时间（4.4 文档口径） |
| `original-expiration` | longstr | 死信前的 `expiration` 属性（可选） |

AMQP 1.0 对应 `x-opt-deaths` 注解，字段为 `queue`、`reason`、`count`、`first-time`、`last-time`、`exchange`、`routing-keys`、`ttl`。此外还有 `x-first-death-queue/reason/exchange`（**永不修改**）和 `x-last-death-queue/reason/exchange`（每次死信更新）。

**读法纠偏**：`count` 不是「消费者拒绝了几次」，而是「从该队列因该原因死信了几次」，`requeue=true` 的拒绝不计入；数组第一个元素是**最近一次**死信，消息可能有多条不同 `{queue, reason}` 的记录；`time` 在 4.4 文档里写的是**第一次**死信时间，老版本/老文章常按「最后一次」解释；消息被应用重新发布后 `x-death` 默认继续携带，重放工具必要时主动清理。

### 2.6 死信循环与防护

**结论**：消息死信后又被路由回同一个队列就形成死信环。RabbitMQ 会检测「整个环里没有任何 reject」的纯 TTL/超长循环并**丢弃消息**；但只要环里存在拒绝，循环就可能持续。

典型成环方式：DLX 设为默认 exchange（`""`）又没配 `x-dead-letter-routing-key`，routing key 仍是原队列名；DLQ 被绑定回原 exchange 且 routing key 能命中原队列；`TTL=0` + DLX 指回原队列，形成「入队即过期、过期即回队」的热循环。

防护：配 DLX 时**显式指定 `x-dead-letter-routing-key`**，不要依赖原始 routing key；用 `x-death.count` 做业务侧熔断，同一 `{queue, reason}` 超过 N 次就转人工/隔离队列；quorum 依赖 `delivery-limit` 兜底，classic 没有投递上限，必须自己控；监控 DLX 的 publish 速率与 `x-death` reason 分布，热循环会表现为某 exchange 入队速率异常高、队列深度不降。

### 2.7 quorum 的 delivery-limit 与死信

**结论**：quorum 从 4.0 起默认 `delivery-limit=20`，消息被退回（且被计为失败）超过 20 次后，**有 DLX 就死信，没有 DLX 就丢弃**。这是 quorum 相对 classic 最重要的「毒丸兜底」。

| 维度 | 说明 |
| --- | --- |
| 默认值 | 20（4.0 起；3.13 时代默认无限制） |
| 配置 | 队列参数 `x-delivery-limit`，或策略 `delivery-limit`；`-1` 表示不限制（不推荐） |
| 4.4 变化 | 策略变更**对存量队列生效**；删除策略后回到默认 20 |
| 计数口径 | 4.3 起只看 `delivery-count`（失败次数），不看 `acquired-count`（获取次数） |
| 超限行为 | 配了 DLX → 死信，`reason=delivery_limit`；没配 → 丢弃 |

**at-least-once 死信**：quorum 默认仍是 **at-most-once 死信**（重新发布不等 publisher confirm，目标不可用会丢）。开启 at-least-once 需要 `dead-letter-strategy=at-least-once` + `overflow=reject-publish` + DLX，建议同时配 `max-length`。代价：源队列保留死信消息直到目标确认，死信消息计入长度限制、占用内存与 CPU；DLX 不存在、消息不可路由、目标未确认时内部死信消费者会周期性重试，**可能产生重复**；`overflow=drop-head` 时 at-least-once 会退化回 at-most-once。投递语义的整体权衡见 [可靠性与投递语义](reliability-and-delivery-semantics.md)。

### 2.8 DLQ 的运维：监控、重放、清理

| 动作 | 做法 | 注意 |
| --- | --- | --- |
| 监控 | DLQ 深度 > 0 即告警；按 `x-death.reason`、`x-first-death-queue` 分组 | 只看总量无法定位是哪个业务队列在死信 |
| 采样 | 读消息头看 `x-death`、异常栈（Spring `RepublishMessageRecoverer` 会带 `x-exception-*` 头） | 不要在生产 DLQ 上无限 `basic.get` 不 ack |
| 重放 | 管理 UI 的 Get/Move、Shovel、或自写重放消费者 | 重放必须幂等、限速、灰度；先修根因再重放 |
| 清理 | 给 DLQ 配 `message-ttl` / `max-length` 做保留期；或归档到对象存储后 purge | DLQ 不是永久存储，不配保留期会无限涨 |

**追问：DLQ 消息能直接重放回原队列吗？** 可以，但 `x-death` 会保留，重放工具最好清理历史；`delivery-count` 是队列内部状态，直接以新消息 publish 时从 0 开始，但用 Shovel / 管理 UI Move 等工具重放时消息头（含 `x-death`，可能还有残留的 `x-delivery-count`）会被保留，是否继续累计取决于工具与队列类型——不要假设重放一定清零，重放前清理并在预发验证，避免 DLQ 消息再次因 `delivery-limit` 被丢弃；业务幂等仍必须做，根因没修重放只会再死一次。

---

## 3. 延迟队列的三种实现

### 3.1 先分清三种「延迟」

4.4 Highlights 的分类表值得先记住：

| 类型 | 谁决定时间 | 何时决定 | 消息等在哪 | 可用版本 |
| --- | --- | --- | --- | --- |
| **Delayed message**（生产者延迟） | 生产者 | 发送时 | 队列内部，到点才对消费者可见 | 4.4+，仅 quorum |
| **Delayed retry**（消费者延迟重试） | 消费者 | 拒绝/退回时 | 队列内部，到点可重投 | 4.3+，仅 quorum |
| **Deferred message**（消费者主动暂存） | 消费者 | 结算时 | 队列内部，等消费者用 token 取回 | 4.4+，仅 quorum |

三者不是替代关系：订单超时是第一种，失败退避是第二种，乱序事件重排是第三种。

```mermaid
flowchart TB
    subgraph A["方案① TTL + DLX（classic / quorum，全版本）"]
        PA["Producer"] --> DA["delay.queue<br/>x-message-ttl=30m"]
        DA -->|"TTL 到期<br/>dead-letter"| XA["DLX"]
        XA --> WA["work.queue"]
        WA --> CA["Consumer"]
    end
    subgraph B["方案② delayed-message-exchange 插件（≤4.2，已归档）"]
        PB["Producer<br/>header x-delay"] --> EB["x-delayed-message exchange<br/>Mnesia + Erlang timer"]
        EB -->|"到期后内部 publish"| WB["目标队列"]
        WB --> CB["Consumer"]
    end
    subgraph C["方案③ 4.4 原生延迟（仅 quorum）"]
        PC["Producer<br/>x-opt-delivery-time"] --> QC["quorum queue<br/>消息已入队但不可见"]
        QC -->|"到点变为可见"| CC["Consumer"]
    end
```

### 3.2 方案①：TTL + DLX

**结论**：把消息先放进「延迟队列」，队列配 TTL 和 DLX；TTL 到期后消息被死信到真正的工作队列。它不依赖插件，所有版本、classic/quorum 都能用，但**精度和可靠性都受 TTL/死信机制约束**。

**正确姿势：队列级统一 TTL + 分档队列**。按业务需要建多个档位（`5s`、`30s`、`1m`、`5m`、`30m`、`1h`…），生产者按「最接近且不早于目标时间」的档位投递。档位越细，延迟越准，但队列数量、绑定关系和运维复杂度越高。

```java
// 30 分钟档：队列级 TTL，所有进入该队列的消息 30 分钟后死信
Map<String, Object> args = new HashMap<>();
args.put("x-message-ttl", 30 * 60 * 1000);
args.put("x-dead-letter-exchange", "order.dlx");
args.put("x-dead-letter-routing-key", "order.timeout");
channel.queueDeclare("order.delay.30m", true, false, false, args);
```

**为什么不能用一个队列 + 每条消息自己的 `expiration`**：

```text
队列：[A: TTL 10m][B: TTL 10s][C: TTL 1m] ...
                  ↑ 队头
B、C 已经过期，但 A 还没到期/没被消费，B、C 只能继续排队
```

这就是 **per-message TTL 的队头阻塞**：短延迟消息排长延迟消息后面，实际延迟被拉长到前者的 TTL；过期消息还占资源、计入队列深度。分档队列的本质是「让同一队列内的 TTL 一致」，从而让队头顺序与过期顺序一致。

| 边界 | 说明 |
| --- | --- |
| 精度 | 秒级到分钟级，取决于 TTL 扫描与队列推进；不是精确闹钟 |
| 延迟表达 | 只能表达有限档位；任意延迟要靠「最接近档位 + 消费时校验」 |
| 死信可靠性 | classic 默认 at-most-once 死信，DLX 目标不可用时可能丢；quorum 可开 at-least-once，但资源开销更大 |
| 死信顺序 | 过期消息在队头逐个死信，可能与其他消息交错；不保证严格按到期时间全局有序 |
| 队列数量 | 档位越多队列越多，绑定、监控、权限都翻倍 |
| 取消 | 没有原生取消；只能消费时校验业务状态 |

### 3.3 方案②：rabbitmq_delayed_message_exchange 插件

**结论**：插件注册一个自定义 exchange 类型 `x-delayed-message`，消息带 `x-delay` 头进入 exchange 后先被存起来，到期后由 exchange 内部重新发布到目标队列。它支持任意毫秒延迟，但**已归档、不再维护，且 4.3 起不可用**。

**机制**：声明 exchange 时指定 `x-delayed-type`（底层语义，如 `direct` / `topic` / `fanout`）；发布时在 headers 里放 `x-delay`（毫秒）；exchange 把消息持久化到**本节点的 Mnesia 表**（单个磁盘副本），并用 **Erlang timer** 调度；到期后 exchange 内部 publish 到目标队列；timer 本身不持久化，节点重启/插件激活时从 Mnesia 表重建；单次发布尝试，**不支持 `mandatory`**（未来时刻无法保证有可路由队列）；Erlang timer 上限 `2^32-1` 毫秒，约 **49.7 天**。集群以 Khepri 为元数据存储时，插件仍会另起一个节点本地的 Mnesia 副本（README 口径）。

```java
Map<String, Object> exArgs = new HashMap<>();
exArgs.put("x-delayed-type", "direct");
channel.exchangeDeclare("delay.exchange", "x-delayed-message", true, false, exArgs);
Map<String, Object> headers = new HashMap<>();
headers.put("x-delay", 30 * 60 * 1000);   // 30 分钟
AMQP.BasicProperties props = new AMQP.BasicProperties.Builder()
        .headers(headers).build();
channel.basicPublish("delay.exchange", "order.timeout", props, body);
```

| 边界 | 说明 |
| --- | --- |
| 持久化 | 消息只存在**当前节点**的 Mnesia 表，单副本；节点丢失/磁盘损坏会丢该节点上的延迟消息 |
| 重启 | timer 不持久化，重启后从表重建；重建期间不投递，重建后可能重复（极端崩溃窗口） |
| 关闭插件 | README 明确：禁用插件会**丢失所有尚未投递的延迟消息** |
| 规模 | 官方明确不适合「数十万到百万级」延迟消息；定时器与单表是瓶颈 |
| 可观测性 | 延迟消息存在 exchange 的 Mnesia 表，**不在队列里**；队列深度为 0，常规队列监控看不到它们 |
| 语义 | 单次 publish、at-most-once；不可路由时静默丢；不支持 mandatory |

**版本纠偏**：准确说法是**仓库仍可访问、历史版本仍可下载，但项目已于 2026-09-24 归档、不再维护，4.3+ 不可用**（Mnesia 被移除）；4.4 的官方替代是 quorum 原生延迟。4.3 Highlights 的原话是 “that plugin has been deprecated and archived”。

### 3.4 方案③：4.3 delayed retry 与 4.4 原生延迟

**4.3 delayed retry（消费者退回后的延迟重投）**：quorum 把被退回的消息**留在队列内部**，按 `min(min_delay × delivery_count, max_delay)` 线性退避，到点后才重新对消费者可见；不重写消息、不经过 DLX，规避了 TTL+DLX 的两倍写放大与死信丢失风险。

| 配置 | 队列参数 | 策略键 | 说明 |
| --- | --- | --- | --- |
| 重试类型 | `x-delayed-retry-type` | `delayed-retry-type` | `disabled`（默认）/ `all` / `failed` / `returned` |
| 最小延迟 | `x-delayed-retry-min` | `delayed-retry-min` | 毫秒；启用时必填 |
| 最大延迟 | `x-delayed-retry-max` | `delayed-retry-max` | 毫秒；默认等于 min |

```java
Map<String, Object> args = new HashMap<>();
args.put("x-queue-type", "quorum");
args.put("x-delayed-retry-type", "failed");
args.put("x-delayed-retry-min", 1_000);
args.put("x-delayed-retry-max", 30_000);
channel.queueDeclare("order.retry", true, false, false, args);
```

**关键边界**：`delivery-count` 只在**失败**时增加（`basic.reject(requeue=true)`、带 `delivery_failed=true` 的 AMQP 1.0 `modified`、连接/通道崩溃）；`basic.nack(requeue=true)`、AMQP 1.0 `released` 不增加。所以 `type=failed` 只延迟 `delivery-count` 增加的失败，`type=returned` 只延迟 `delivery-count` 未增加的显式返回（如 `nack`），`type=all` 两者都延迟；业务用 `nack` 做退避却配了 `failed`，消息会**立即重投**，看起来像「延迟重试没生效」。AMQP 1.0 消费者还可以在 `modified` outcome 里带 `x-opt-delivery-time`，**覆盖**线性退避，指定精确的重投时刻（例如按 HTTP 429 的 `Retry-After`）。

**4.4 delayed messages（生产者指定绝对时刻）**：生产者给消息设置 `x-opt-delivery-time`（Unix 毫秒时间戳），quorum 队列**立即路由、入队、复制并确认**，但在该时刻之前不对消费者可见。没有内部重发布，所以不存在「到期时目标队列不可用」的丢失窗口。

```java
long deliverAt = Instant.now().plus(Duration.ofMinutes(30)).toEpochMilli();
Map<String, Object> headers = new HashMap<>();
headers.put("x-opt-delivery-time", deliverAt);  // AMQP 0.9.1：long header
AMQP.BasicProperties props = new AMQP.BasicProperties.Builder()
        .headers(headers).build();
// 目标队列必须是 quorum；消息立即入队，30 分钟后才可见
channel.basicPublish("", "order.timeout.q", props,
        orderId.getBytes(StandardCharsets.UTF_8));
```

| 维度 | 4.4 原生延迟的语义 |
| --- | --- |
| 队列类型 | **仅 quorum**；classic 不理解该 header，会按普通消息立即投递（推断，官方未逐一说明 classic 行为） |
| 协议 | AMQP 1.0 用 message annotation；AMQP 0.9.1 用 `long` header（4.4.0 release notes 明确） |
| 路由 | 发送时立即路由；队列复制成功后就向生产者确认 |
| 长度限制 | 延迟消息**计入队列长度限制**，会出现在管理 UI 的 **Delayed** 列 |
| 重投延迟 | AMQP 1.0 消费者可在 `modified` outcome 里带 `x-opt-delivery-time` 延迟重投 |
| 重启恢复 | 官方只说明「立即存储并复制」；按 quorum 的 Raft 复制语义应能随队列恢复，但博客未逐字承诺重启后的投递时刻精度（**未核实**） |
| 最大延迟 | 文档未写明上限（**未核实**）；不要假设和插件的 49.7 天一致 |
| 过去时间戳 | 文档未写明；合理推断是立即可见，但生产上应保证时间戳在未来并做 NTP（**未核实**） |
| 取消/改期 | 没有原生取消/改期 API；只能消费时校验业务状态，或接受「取消 = 到点后空跑一次」 |

**4.4 deferred messages（消费者主动暂存）**：deferred 解决的不是「定时」，而是「消息来早了」。消费者收到暂时无法处理的消息（例如群组事件 5 先于事件 4 到达），用 **deferral token** 暂存在队列里，等前置条件满足后再按 token 取回；`x-opt-delivery-time` 是兜底截止时间，防止消息永远卡住。操作上：**Defer** = AMQP 1.0 `modified` outcome + `x-opt-deferral-token`（≤256 字节）+ `x-opt-delivery-time`；**Retrieve** = 任意消费者发送 `flow` frame，`rabbitmq:deferral-tokens` 属性列出 token；同一 token 下多条消息**最旧优先**；消息随 quorum 复制，节点故障可恢复；**仅 AMQP 1.0**。适用于乱序事件重排（Resequencer）、人工审批、等待外部回调的长流程；不适用于整个下游不可用时「逐条延迟」——此时应该暂停消费者。

### 3.5 四种能力对比

| 维度 | TTL + DLX | delayed-message-exchange | 4.3 delayed retry | 4.4 原生 delayed |
| --- | --- | --- | --- | --- |
| 谁决定延迟 | 生产者（选档位） | 生产者（`x-delay`） | 消费者（退回时） | 生产者（绝对时间戳） |
| 精度 | 秒~分钟，受队头/扫描影响 | 毫秒级 timer，受负载影响 | 线性退避，按 `delivery-count` | 毫秒时间戳，受消费者可用性影响 |
| 任意延迟 | 只能分档近似 | 是（≤约 49.7 天） | 按公式/单条覆盖 | 是（上限文档未写明） |
| 持久化 | 消息在队列，随队列持久化 | Mnesia 单副本，节点丢失即丢 | quorum 复制 | quorum 复制 |
| 重启恢复 | 队列恢复后继续 TTL | timer 重建；单副本有丢失风险 | 队列内延迟状态恢复 | 队列内状态恢复（官方未逐字说明精度） |
| 投递语义 | DLX 默认 at-most-once | at-most-once，单次 publish | 原消息不重写，无丢/重窗口 | 入队即确认，无内部重投 |
| 吞吐/规模 | 中；档位多则队列多 | 低；10 万+ 不适用 | 高（quorum） | 高（quorum） |
| 运维复杂度 | 低，但队列/绑定多 | 中；插件已归档 | 低 | 低 |
| 适用版本 | 全版本 | ≤4.2（3.8+ 历史版本均可，本库只讨论 3.13 线） | 4.3+，仅 quorum | 4.4+，仅 quorum |

**选型口诀**：4.4+ 且用 quorum → **原生 delayed message**，不要再引入插件或 TTL+DLX；4.3 且只需要失败退避 → **delayed retry**，不要自己搭 TTL+DLX 重试环；4.2 及更早、延迟量小 → TTL+DLX 分档；延迟量大且必须任意时刻 → 评估升级，而不是硬上插件；插件只应作为历史系统兼容，不应在新系统选型里出现。版本与运维取舍另见 [运维、选型与版本演进](operations-selection-and-version-evolution.md)。

---

## 4. 工程实践：订单超时取消

### 4.1 完整设计

**目标**：下单后 30 分钟未支付自动关单；支付回调与关单并发时不能既关闭又扣款；延迟消息丢失时不能永远不关单。

```mermaid
sequenceDiagram
    participant O as 订单服务
    participant DB as 订单库
    participant MQ as RabbitMQ
    participant C as 超时消费者
    O->>DB: INSERT order(status=UNPAID)
    O->>MQ: 发送 30m 延迟消息（body 只带 orderId）
    Note over MQ: 4.4: x-opt-delivery-time<br/>4.3-: TTL+DLX 分档
    MQ-->>C: 30 分钟后投递
    C->>DB: UPDATE orders SET status='CLOSED'<br/>WHERE id=? AND status='UNPAID'
    alt 影响行数 = 1
        C->>MQ: 发 OrderClosed 事件
    else 影响行数 = 0（已支付/已关闭）
        C-->>C: 幂等跳过，ack
    end
```

### 4.2 设计要点

| 要点 | 做法 | 原因 |
| --- | --- | --- |
| 消息体只放 orderId | 消费时回查 DB | 避免消息体与 DB 状态不一致；消息可能重复/延迟 |
| 状态 CAS | `UPDATE ... WHERE status='UNPAID'` | 原子处理「支付回调先到」的竞态；不要先 SELECT 再 UPDATE |
| 幂等 | CAS 影响行数为 0 视为成功并 ack | 同一订单可能收到多条延迟消息 |
| 发送时机 | DB 事务提交后发；失败落本地消息表/outbox 由补偿任务重发 | 避免「订单回滚但消息已发」或「订单成功但消息没发」 |
| 兜底扫描 | 每 1~5 分钟扫 `status='UNPAID' AND created_at < now-30m` | 延迟消息可能丢（插件节点故障、DLX 目标不可用、4.4 延迟消息被长度限制丢弃） |
| 时钟 | 用相对延迟或保证 NTP；绝对时间戳依赖生产者时钟 | 客户端时钟快 5 分钟会导致实际只延迟 25 分钟 |
| 长度限制 | 延迟消息计入 `max-length`；不要给延迟队列设过小的上限 | 4.4 官方明确延迟消息计入长度限制，`drop-head` 可能丢掉尚未到期的订单消息 |
| 失败处理 | 业务「已支付」是成功，ack；技术异常才 `nack(requeue=false)` 进 DLQ | 不要把「已支付」当失败反复重投 |

### 4.3 消费端：CAS + 手动 ack

```java
channel.basicConsume("order.timeout.q", false, (tag, delivery) -> {
    String orderId = new String(delivery.getBody(), StandardCharsets.UTF_8);
    try {
        boolean closed = orderService.closeIfUnpaid(orderId); // UPDATE ... WHERE status='UNPAID'
        if (closed) orderEventPublisher.publishClosed(orderId);
        channel.basicAck(delivery.getEnvelope().getDeliveryTag(), false);
    } catch (Exception e) {
        // 技术失败：requeue=false，进 DLX/DLQ；业务「已支付」不算失败
        channel.basicNack(delivery.getEnvelope().getDeliveryTag(), false, false);
    }
}, tag -> { });
```

```sql
UPDATE orders SET status = 'CLOSED', closed_at = NOW()
WHERE id = ? AND status = 'UNPAID';
```

### 4.4 兜底扫描

```sql
SELECT id FROM orders
WHERE status = 'UNPAID' AND created_at < NOW() - INTERVAL 30 MINUTE
ORDER BY created_at
LIMIT 500;
```

扫描任务对每条记录执行同一个 `closeIfUnpaid` CAS；多实例用分布式锁或 `SELECT ... FOR UPDATE SKIP LOCKED` 分片。**扫描是兜底，不是主路径**：它保证「最终一定关单」，延迟消息保证「尽量准时」。

### 4.5 延迟消息与死信的配合

延迟消息本身消费失败（DB 超时、下游异常）→ `nack(requeue=false)` 进 DLQ，由人工/补偿处理；延迟消息「到点但业务已支付」→ **ack**，不是死信；延迟队列的 DLX 目标（工作队列）必须高可用，classic 的 at-most-once 死信在目标不可用时会丢消息，兜底扫描是最后防线；quorum 建议配 `delivery-limit` + DLX，4.3+ 可用 delayed retry 做退避，而不是自己搭 TTL 重试环。

### 4.6 监控什么

| 指标/对象 | 含义 | 告警建议 |
| --- | --- | --- |
| 延迟队列 `messages_ready` | 尚未到期的延迟消息量 | 持续上涨 → 生产量大于到期/消费速度，或消费者挂了 |
| 管理 UI **Delayed** 列（4.4） | quorum 延迟消息数量 | 突增/突降都要看：突降可能是被长度限制丢弃 |
| DLQ 深度 | 死信积压 | > 0 即告警，按 `x-death.reason` 分组 |
| 兜底扫描补单量 | 延迟消息漏掉的订单数 | 持续 > 0 说明延迟链路不可靠，优先修链路 |
| 消息年龄 | 队头消息时间戳 | 超过业务 SLA 说明消费停滞 |

**追问：延迟消息和定时扫表能不能只留一个？** 不能。延迟消息负责「准时」，扫表负责「兜底」；只留延迟消息会因丢消息/停机出现永不关单，只留扫表则精度受扫描周期限制、DB 压力大。生产上两者都要，且以 DB 状态为准。

---

## 5. 优先级：classic、quorum 与 stream

### 5.1 classic：x-max-priority

**结论**：classic 通过声明参数 `x-max-priority` 开启优先级，取值 **1~255**（消息 `priority` 属性 0~255）；内部为**每个优先级维护一个子队列**，投递时优先取高优先级。它默认关闭，且**声明后不能改**。

| 规则 | 说明 |
| --- | --- |
| 开启方式 | 仅队列声明参数 `x-max-priority`；**不支持用 policy 配置**（优先级数量声明后不可变） |
| 取值范围 | `x-max-priority` 1~255；消息 `priority` 0~255 |
| 缺省优先级 | 消息没有 `priority` 属性按 **0** 处理（最低） |
| 超上限 | 消息优先级大于队列最大值时，按队列最大值处理（不报错） |
| 推荐值 | 官方建议 **2~4 档**，单数字级别足够绝大多数场景 |
| 顺序 | 只保证「就绪消息按优先级投递」；竞争消费者、requeue、连接断开自动重投都会改变顺序 |

```java
Map<String, Object> args = new HashMap<>();
args.put("x-max-priority", 4);   // priority 0 为默认最低
channel.queueDeclare("jobs", true, false, false, args);

AMQP.BasicProperties props = new AMQP.BasicProperties.Builder()
        .priority(3).build();    // 数字越大优先级越高
channel.basicPublish("", "jobs", props, body);
```

### 5.2 内部实现与性能代价

`rabbit_priority_queue` 是 classic 队列的装饰层，状态里保存 `bq`（当前子队列）、`bqss`（各优先级子队列集合）和 `max_priority`；消息按 `priority` 分发到对应子队列，投递时从高优先级子队列取。源码注释写得很直白：**每个优先级一个 backing queue**。

代价：每个优先级都有独立内存/磁盘结构与 Erlang 进程，**档位越多 CPU 与内存开销越大**；消费路径要在多个子队列之间切换，调度开销高于普通 FIFO；官方建议「低单数字档位」，不要开 255 档；`x-max-priority` 声明后不可变，改档位只能删队列重建。

### 5.3 饿死、prefetch 与 max-length

**饿死**：官方 4.4 文档说 classic 通过**轮转子队列**防止饿死——每个投递周期先取最高优先级子队列，再取下一档，如此循环；周期中途新到的高优先级消息要等下一周期，所以低优先级不会被完全饿死。但源码注释与社区经验都提示：**高优先级持续高 ingress 时，低优先级吞吐会被显著挤压**。不要把优先级当 SLA，严格分级请用独立队列。

**prefetch 是关键**：消费者 prefetch 无限（或很大）时，broker 会把一批消息一次性推给消费者，队列来不及排序，优先级形同虚设。要配合 `basic.qos(prefetch_count)` 手动 ack，让消息在队列里排队等待被优先选择；prefetch 与流控细节见 [流控、集群与高可用](flow-control-cluster-and-ha.md)。

**requeue 与 max-length**：requeue 的消息按退回顺序重新入队，不保留原优先级顺序；队列超长时从**队头**丢弃消息，队头可能是高优先级消息——**高优先级消息可能先被丢掉**，为低优先级消息腾位置。

**TTL 的坑**：classic 优先级队列里，低优先级的过期消息可能一直排在高优先级消息后面，**超过 TTL 也不被删除**，只是不投递；它会一直出现在队列统计里。

### 5.4 quorum：从两档到 32 级

**结论**：quorum 的优先级经历三个阶段：4.0 之前**不支持**；4.0~4.2 只有 **normal / high 两档相对优先级**，按 **2:1** 比例分发；4.3 起支持 **32 级严格优先级（0~31）**。

| 版本 | 能力 | 行为 |
| --- | --- | --- |
| < 4.0 | 无消息优先级 | 只有 FIFO（消费者优先级另说） |
| 4.0~4.2 | normal / high 两档 | 两种消息同时存在时，按 **2 条 high : 1 条 normal** 分发；不是严格优先级 |
| 4.3+ | 0~31 共 32 级，严格 | 高优先级严格先于低优先级；受 prefetch 与「返回消息」例外约束 |

4.3+ 的规则：**不需要 `x-max-priority`**，quorum 始终提供完整 0~31，`x-max-priority` 只对 classic 有效、quorum 忽略；消息没有 `priority` 属性时按 **4** 处理（classic 默认 0）；超出 0~31 的值被钳制；每个优先级维护独立消息计数，管理 UI 可见；被 `reject`/`nack`/`modify` 退回的消息**不保留原优先级**，进入 returns 队列按退回顺序重投；TTL 扫描覆盖所有优先级层，每层遇到第一条未过期消息即停止；**严格优先级意味着低优先级可能被无限期延迟**，需要保证低优先级份额的场景用**每类一个独立队列**，而不是一个队列 32 档。

```java
// quorum：不传 x-max-priority，发布时设 priority 即可
Map<String, Object> args = new HashMap<>();
args.put("x-queue-type", "quorum");
channel.queueDeclare("jobs.quorum", true, false, false, args);
AMQP.BasicProperties props = new AMQP.BasicProperties.Builder()
        .priority(20).build();    // 0~31
channel.basicPublish("", "jobs.quorum", props, body);
```

### 5.5 stream：不支持优先级

stream 是 append-only 日志，官方能力矩阵明确：**TTL 不支持、队列长度限制不支持、消息优先级不支持、DLX 不支持**；只能用 retention（`max-age` / `max-length-bytes`）按段丢弃最旧数据。需要优先级/延迟/死信，不要在 stream 上硬做，换 quorum 或 classic。

### 5.6 三种队列类型对比

| 能力 | classic | quorum | stream |
| --- | --- | --- | --- |
| 消息优先级 | 支持，`x-max-priority` 1~255，默认关 | 4.0~4.2 两档；4.3+ 32 级严格，默认开 | **不支持** |
| TTL | 支持 | 支持（队头驱动） | **不支持**（用 retention） |
| DLX | 支持 | 支持，可 at-least-once | **不支持** |
| 长度限制 | 支持 | 支持（无 `reject-publish-dlx`） | 不支持（用 retention） |
| 延迟消息（4.4） | **不支持** | 支持 | 不支持 |
| 适用 | 低延迟、临时队列、优先级 | 需要复制与数据安全的业务队列 | 大容量回放、多消费者重复读 |

队列类型的存储与适用场景详见 [队列类型与存储](queue-types-and-storage.md)。

**追问：优先级为什么开了没效果？** 常见原因：队列声明时没带 `x-max-priority`（classic）；消息没设 `priority`（按 0）；prefetch 太大导致消息一次性推给消费者；用的是 4.0~4.2 的 quorum（只有两档）；用的是 stream（不支持）；消息被 requeue 后失去优先级。

---

## 6. 毒丸消息与重试边界

### 6.1 什么是毒丸

**结论**：毒丸（poison message）是「消费者每次处理都失败、又被无限重投」的消息。它会占住队列/消费者，导致后面的消息永远处理不到；根因通常是反序列化失败、数据格式变更、依赖永久不可用、代码 bug。

### 6.2 classic：没有投递上限

classic 队列**没有** `delivery-limit`。如果消费者 `basic.nack(requeue=true)` 或连接反复断开，消息会无限重投：单消费者 + 低 prefetch 时队列被这一条消息卡住；多消费者时每个消费者都可能拿到它、失败、退回，形成重试风暴；没有 DLX 时消息永远不会离开队列。

处置：`basic.nack(requeue=false)` / `basic.reject(requeue=false)` → 进 DLX；用 TTL+DLX 重试队列做退避（注意 3.2 的代价）；应用层重试设上限，超过后转 DLQ 并告警；升级到 quorum，用 `delivery-limit` 兜底（推荐）。

### 6.3 quorum：delivery-limit 与计数口径

**结论**：quorum 默认 `delivery-limit=20`；消息被计为失败并退回超过 20 次后，有 DLX 就死信，没有就丢弃。4.3 起区分 `acquired-count` 与 `delivery-count`，只有「真失败」才计入投递上限，因此**显式退回（nack/released）可以无限次**，这就是 “unlimited returns”。

| 触发器 | `acquired-count` +1 | `delivery-count` +1（失败） |
| --- | --- | --- |
| AMQP 1.0 `released` | ✅ | ❌ |
| AMQP 1.0 `rejected` | ✅ | ✅ |
| AMQP 1.0 `modified` + `delivery-failed=false` | ✅ | ❌ |
| AMQP 1.0 `modified` + `delivery-failed=true` | ✅ | ✅ |
| AMQP 0.9.1 `basic.nack(requeue=true)` | ✅ | ❌ |
| AMQP 0.9.1 `basic.reject(requeue=true)` | ✅ | ✅ |
| 客户端崩溃 / 连接丢失 | ✅ | ✅ |
| 集群内网络分区（消费者节点疑似宕机） | ✅ | ❌ |
| 消费者超时（未在时限内 ack） | ✅ | ❌ |

消息头里可以看到 `x-delivery-count` 与 `x-acquired-count`，`acquired-count` 永远 ≥ `delivery-count`。边界：`delivery-limit=-1` 关闭限制，官方不推荐——重复退回可能拖垮队列；4.4 起策略变更对存量队列生效，删除策略回到 20；没有 DLX 时超限消息**直接丢**，生产上必须配 DLX 或至少配一个低成本兜底（如 stream）；`x-delivery-count` 是 broker 维护的，不要自己用 `x-death` 推算投递次数。

### 6.4 requeue、延迟重试与 DLX 的分工

| 手段 | 行为 | 适用 | 风险 |
| --- | --- | --- | --- |
| `nack(requeue=true)` | 立即退回队列，可能马上重投 | 瞬时竞争、偶发失败 | 热循环、毒丸卡队列 |
| 4.3 delayed retry | 队列内延迟，线性退避后重投 | 下游抖动、需要退避 | 配错 type 会不生效；不解决永久失败 |
| TTL+DLX 重试环 | 死信到带 TTL 的队列，到期再回原队列 | 老版本、需要跨队列退避 | 两次重写、at-most-once 丢失风险、队列多 |
| `nack(requeue=false)` + DLX | 直接进 DLQ | 不可重试、超过重试上限 | DLQ 需要有人处理 |
| Spring 内存重试 + recoverer | 应用内重试 N 次后发布到 DLQ | 简单场景 | 进程崩溃丢失重试状态；不跨实例 |

**重要边界**：如果整个下游都不可用（数据库宕机），不要给每条消息做延迟重试——应该**暂停消费者**，恢复后再开。逐条延迟只会制造海量延迟消息和无效重试。

### 6.5 Spring AMQP 的重试与 DLQ 配置

```yaml
spring:
  rabbitmq:
    listener:
      simple:
        acknowledge-mode: auto          # 处理成功后由容器 ack
        default-requeue-rejected: false # 重试耗尽后不 requeue，走 DLX/recoverer
        retry:
          enabled: true
          max-attempts: 3               # 含首次
          initial-interval: 1s
          multiplier: 2
          max-interval: 10s
```

```java
@Bean
MessageRecoverer messageRecoverer(RabbitTemplate rabbitTemplate) {
    // 重试耗尽后发布到 DLX，并附带 x-exception-* 头
    return new RepublishMessageRecoverer(rabbitTemplate, "order.dlx", "order.failed");
}
```

边界：`default-requeue-rejected=false` 是防无限重投的关键，默认 `true` 会让失败消息反复回队列；Spring 的 `retry` 是**进程内**重试，进程崩溃会丢重试状态，需要持久化退避就用 4.3 delayed retry 或 TTL+DLX 重试队列；`RepublishMessageRecoverer` 发布失败时不会自动重试，要有日志/告警；手动 ack 模式下重试拦截器与 ack 时机的配合更复杂，非必要不要混用。

**追问：quorum 的 `delivery-limit` 到了会怎样？** 有 DLX 就死信（`reason=delivery_limit`），没有就丢弃。默认 20，4.0 起生效；4.4 起策略改动对存量队列生效。**为什么 4.3 要拆 acquired-count 和 delivery-count？** 为了支持「无限次显式退回」：`nack`/`released` 是消费者主动交还，不代表投递失败，不应触发毒丸熔断；只有 reject、崩溃、`delivery_failed=true` 才算失败，这样延迟重试不会被误判为毒丸。

---

## 7. 边界与排查清单

| 现象 | 可能根因 | 定位方式 | 处置 |
| --- | --- | --- | --- |
| TTL 不生效，消息一直不消失 | per-message TTL 被队头长 TTL 消息阻塞；没有消费者推进队头；策略未应用到队列；队列类型是 stream | 看队头消息时间戳、`messages_ready`、队列参数/策略、队列类型 | 改队列级统一 TTL 或分档；让消费者在线；确认策略 pattern/apply-to |
| 设了消息 TTL 却按队列 TTL 过期 | 两者取较小值，队列 TTL 更短 | 对比 `x-message-ttl` / `message-ttl` 与 `expiration` | 统一配置来源，去掉更短的那个 |
| TTL=0 消息瞬间消失/进 DLQ | 队列不支持立即投递，消息入队即过期；配了 DLX | 看 `x-death.reason=expired` | 预期行为；检查是否形成 DLX 环 |
| 死信不触发 | `requeue=true`；队列没配 DLX；DLX 不存在（静默丢）；队列超长用的是 `reject-publish` 而非 `drop-head` | 看队列参数、exchange 是否存在、`x-death` | 改 `requeue=false`；补 DLX；用 `drop-head` 或 classic 的 `reject-publish-dlx` |
| 消息在 DLX 里绕圈 | 默认 exchange + 无 DL routing key；DLQ 绑回原队列；TTL=0 回环 | 看 `x-death` 的 `{queue,reason}` 是否重复增长、DLX publish 速率 | 显式 routing key；拆环；用 `x-death.count` 熔断 |
| `x-death.count` 越看越糊涂 | count 是「该队列该原因」的累计，不是总拒绝次数；数组最近在前；`time` 是首次时间 | 打印完整 `x-death` 数组与 `x-first-*`/`x-last-*` | 按 `{queue,reason}` 分组读；不要用 count 推断消费者重试次数 |
| 延迟插件消息重启后丢了 | Mnesia 单副本在故障节点；插件被禁用；节点磁盘损坏 | 看节点日志、插件状态、Mnesia 表 | 换 4.4 原生延迟；或 TTL+DLX；插件不可作为可靠调度 |
| 延迟插件消息重复 | 到期 publish 后、删除前崩溃；重建 timer 后重投 | 看消费端重复、插件日志 | 消费幂等；换原生延迟 |
| 延迟插件不投递 | 延迟超过 `2^32-1` ms；exchange 类型/参数写错；目标队列不存在（不支持 mandatory，静默丢） | 看插件日志、exchange 声明、目标绑定 | 拆分长延迟；修正 `x-delayed-type`；补绑定 |
| quorum 延迟消息在 classic 队列不生效 | 4.4 延迟仅 quorum；classic 把 header 当普通头 | 看 `x-queue-type` | 改 quorum；或退回 TTL+DLX |
| 4.4 延迟消息被提前丢掉 | 延迟消息计入 `max-length`，`drop-head` 丢了未到期消息 | 看队列 `max-length`、Delayed 列、`x-death.reason=maxlen` | 放大长度上限；`reject-publish`；监控 Delayed 列 |
| 优先级不生效 | classic 未带 `x-max-priority`；消息没设 priority；prefetch 太大；quorum 是 4.0~4.2 两档；stream 不支持；requeue 丢优先级 | 看队列参数、消息属性、prefetch、队列类型/版本、是否 requeue | 重建队列带 `x-max-priority`；设 priority；限 prefetch；升级 4.3+；换队列类型 |
| quorum 低优先级被饿死 | 4.3+ 严格优先级，高优先级持续涌入 | 看各优先级计数 | 拆独立队列；不要用一个队列 32 档做 SLA |
| 毒丸无限重投 | classic 无 delivery-limit；`requeue=true`；Spring `default-requeue-rejected=true` | 看同一条消息反复出现、`x-delivery-count` | 改 `requeue=false`；配 DLX；升级 quorum；改 Spring 配置 |
| quorum 超限消息直接消失 | 没配 DLX，`delivery-limit` 超限后丢弃 | 看 `x-death` 是否有 `delivery_limit`；看队列是否有 DLX | 补 DLX；监控丢弃 |
| at-least-once 死信没生效 | `overflow=drop-head`；没配 `dead-letter-strategy=at-least-once`；DLX 不可用 | 看策略、overflow、源队列日志 | 改 `reject-publish`；补策略；修 DLX |

---

## 8. 高频追问集

| # | 问题 | 一句话答案 |
| --- | --- | --- |
| 1 | RabbitMQ 怎么实现延迟队列？ | 4.4+ 用 quorum 的 `x-opt-delivery-time` 原生延迟；4.3 用 delayed retry 做失败退避；老版本用 TTL+DLX 分档；插件已归档，不应新用 |
| 2 | TTL+DLX 有什么坑？ | per-message TTL 队头阻塞、精度受扫描影响、classic 死信 at-most-once 可能丢、档位多导致队列爆炸 |
| 3 | 死信什么时候触发？ | `reject/nack(requeue=false)`、TTL 过期、超长（`maxlen`）、quorum 超 `delivery-limit`；队列整体过期不死信 |
| 4 | x-death 怎么看？ | 数组最近在前，按 `{queue,reason}` 聚合 `count`；`time` 是首次时间；配 `x-first-*`/`x-last-*` |
| 5 | 优先级怎么实现？ | classic 用 `x-max-priority`（1~255，每档一个子队列）；quorum 4.0~4.2 两档 2:1，4.3+ 32 级严格；stream 不支持 |
| 6 | 延迟插件和原生延迟怎么选？ | 新系统一律 4.4 原生（quorum）；4.2 及更早才考虑 TTL+DLX；插件只做遗留兼容，已归档 |
| 7 | TTL 过期为什么没删？ | 删除是队头驱动的；过期消息在队头后面会继续占资源、计入统计 |
| 8 | 队列级 TTL 和消息级 TTL 谁生效？ | 取较小值；不是覆盖 |
| 9 | quorum 会丢消息吗？ | 超 `delivery-limit` 且无 DLX 会丢；at-most-once 死信目标不可用会丢；持久化消息在确认后仍受 Raft 保护 |
| 10 | 毒丸怎么处理？ | classic 改 `requeue=false` + DLX；quorum 用 `delivery-limit` + DLX；4.3+ 用 delayed retry 退避；Spring 关 `default-requeue-rejected` |
| 11 | 4.3 为什么引入 acquired-count？ | 区分「显式退回」与「投递失败」，让 nack/released 不触发毒丸熔断，支持无限退回 |
| 12 | 延迟消息能取消吗？ | 没有原生取消；消费时用业务状态 CAS 空跑一次；4.4 deferred 是「暂存待取」不是取消 |
| 13 | 延迟消息会重复吗？ | 会（至少一次语义、插件重建、死信重投）；消费必须幂等，订单场景用状态 CAS |
| 14 | 订单超时为什么还要扫表？ | 延迟消息负责准时，扫表负责兜底；丢消息、停机、长度限制都可能让延迟消息失效 |
| 15 | 4.4 延迟支持 classic 吗？ | 不支持，仅 quorum；classic 会把 `x-opt-delivery-time` 当普通 header 立即投递（推断） |

---

## 9. 参考资料与源码锚点

**官方文档**：TTL <https://www.rabbitmq.com/docs/ttl>；死信 <https://www.rabbitmq.com/docs/dlx>；优先级 <https://www.rabbitmq.com/docs/priority>；quorum 队列 <https://www.rabbitmq.com/docs/quorum-queues>；stream <https://www.rabbitmq.com/docs/streams>；发布确认 <https://www.rabbitmq.com/docs/confirms>。

**版本发布材料**：4.3 Highlights（2026-04-23）<https://blog.rabbitmq.com/blog/2026/04/23/rabbitmq-4.3-release>；4.4 Highlights（2026-10-20）<https://blog.rabbitmq.com/blog/2026/10/20/rabbitmq-4.4-release>；4.4.0 release notes（2026-10-20；GitHub release 页标注 10-19）<https://github.com/rabbitmq/rabbitmq-server/releases/tag/v4.4.0>；延迟插件仓库（已归档）<https://github.com/rabbitmq/rabbitmq-delayed-message-exchange>。

| 源码锚点（v4.4.0） | 位置 | 用途 |
| --- | --- | --- |
| `rabbit_classic_queue:deliver/3` | `deps/rabbit/src/rabbit_classic_queue.erl`（L452） | classic 投递路径；过期消息在队头推进时被丢弃/死信 |
| `rabbit_dead_letter:publish/5` | `deps/rabbit/src/rabbit_dead_letter.erl`（L27） | 死信重新发布、`x-death` 头写入 |
| `rabbit_dead_letter:detect_cycles/3` | 同上（L48） | 死信环检测：整个环没有 reject 时丢弃消息 |
| `rabbit_priority_queue` | `deps/rabbit/src/rabbit_priority_queue.erl`（record L39、注释 L49~64） | 「每个优先级一个 backing queue」的实现与代价 |
| `rabbit_quorum_queue` | `deps/rabbit/src/rabbit_quorum_queue.erl` | quorum 投递、`delivery-limit`、delayed retry、延迟消息状态 |
| `rabbit_delayed_message_exchange` | 已归档插件仓库 | 自定义 exchange 类型、Mnesia 表、Erlang timer |

**口径说明**：① 4.3 的 “Message delivery delay / Message Scheduler” 是 Tanzu 商业版能力，不是开源 4.3；开源 4.3 只有 delayed retry，开源 4.4 才有生产者侧 delayed messages。② 4.4 延迟消息的持久化/重启行为，官方只说明「立即入队并复制、复制成功后确认」，没有逐字承诺重启后的投递时刻精度；本文按 quorum 复制语义推断「消息不丢」，精确到点恢复**未核实**。③ 4.4 延迟消息的最大延迟、过去时间戳行为官方未写明，标为未核实；生产上不要假设上限，也不要发送过去时间戳。④ classic 优先级的饿死行为，官方文档说轮转子队列防饿死，源码注释又提示高 ingress 会挤压低优先级；本文按「不保证 SLA」表述。⑤ `x-death.time` 在 4.4 文档写「第一次死信时间」，老版本/老文章常按「最后一次」解释；跨版本排障以实际字段和 `x-first-*`/`x-last-*` 为准。⑥ 官方 DLX 页第 2 条写 “per-message TTL”，但 queue-level `x-message-ttl` 到期同样会死信（TTL+DLX 延迟队列依赖此行为）；这是文档措辞与实现口径的细节差异，建议在目标版本实测确认。

---

## 附：一页速记

**TTL**：两层——队列级 `x-message-ttl` / `message-ttl`，消息级 `expiration`（字符串毫秒）；同时存在**取小**。保证「过期不投递」，不保证「到点即删」，删除是**队头驱动**的惰性过程。per-message TTL 会被队头长 TTL 消息阻塞；延迟队列要用**队列级统一 TTL + 分档**。TTL=0 入队即过期（除非立即投递），不产生 `basic.return`，配 DLX 会死信。stream 不支持 TTL；`x-expires` 是队列空闲过期，不是消息 TTL，且不能为 0。

**死信**：四种触发——`reject/nack(requeue=false)`、TTL 过期、超长 `maxlen`、quorum 超 `delivery-limit`；队列整体过期不死信。`x-dead-letter-exchange` + `x-dead-letter-routing-key`；声明参数优先于策略；DLX 必须在死信时存在，否则静默丢。死信会改写 exchange/routing key、移除原 TTL、追加 `x-death`；`x-death` 按 `{queue,reason}` 聚合、最近在前。默认死信 at-most-once；quorum 可开 at-least-once（`dead-letter-strategy` + `reject-publish`）。死信环：默认 exchange + 无 routing key 最常见；无 reject 的环会被检测并丢弃。

**延迟**：4.4 原生 = quorum + `x-opt-delivery-time`（AMQP 1.0 annotation / 0.9.1 long header），立即路由入队、到点可见、计入长度限制、无内部重投。4.3 delayed retry = `x-delayed-retry-type/min/max`，`delay = min(min × delivery_count, max)`，仅 quorum。TTL+DLX 全版本可用，队列级 TTL 分档，per-message TTL 有队头阻塞，classic 死信可能丢。插件 `x-delayed-message` + `x-delay`，Mnesia 单副本 + Erlang timer，≤49.7 天，**已归档，4.3+ 不可用**。4.4 deferred 用 AMQP 1.0 `modified` + deferral token 暂存、`flow` 取回，解决乱序而非定时。

**优先级**：classic `x-max-priority` 1~255，消息 priority 0~255，默认 0；每档一个子队列，档位越多越贵；声明后不可改，不支持 policy。quorum 4.0~4.2 两档 normal/high（2:1）；4.3+ 32 级严格 0~31，无需参数，默认 4；退回消息丢优先级；严格优先级可能饿死低优先级。stream 不支持优先级、TTL、DLX、长度限制。

**毒丸**：classic 无 delivery-limit，`requeue=true` 会无限重投，改 `requeue=false` + DLX。quorum 默认 `delivery-limit=20`，超限有 DLX 死信、无 DLX 丢弃；4.4 策略可动态改。4.3 起 `delivery-count` 只计失败，`acquired-count` 计所有获取；nack/released 不计失败 → unlimited returns。Spring：`default-requeue-rejected=false` + `retry` + `RepublishMessageRecoverer`；内存重试不持久化。

> RabbitMQ 的延迟与死信，本质都是「队列在正确的时间把消息推到正确的位置」；TTL 决定可见性，DLX 决定失败后的去处，优先级决定顺序——而它们全都**不保证精确**。工程上永远要用业务状态校验、兜底扫描和幂等消费，把 MQ 当触发器，而不是事实源。

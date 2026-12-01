# RabbitMQ 可靠性：Confirm、Ack 与投递语义

> 一句话概括：RabbitMQ 的可靠性不是「打开一个开关」，而是把一条消息从 `basic.publish` 到消费端 `basic.ack` 的每一段都变成「可证实」——confirm 证实 broker 接下了这次发布，mandatory/return 证实路由到了队列，durable + persistent + quorum 证实落到了多数派，手动 ack 证实业务处理完成；每一段只证实自己那一段，拼起来才是 at-least-once，而 at-least-once 的重复必须由业务幂等收尾。

预计阅读时间：大约 80 分钟

所属主题：[RabbitMQ 常见面试题总结](summary.md)

版本基线：RabbitMQ 4.4（2026-10-20 发布，当前补丁 4.4.1）、Java 客户端 5.x（`com.rabbitmq.client`）、Spring AMQP 3.2+/4.x。文中 API 与默认值已对照官方 `confirms`、`publishers`、`consumers`、`consumer-prefetch`、`quorum-queues`、`maxlength` 文档，以及 rabbitmq-server、rabbitmq-java-client、spring-amqp 的 `main` 分支源码核实；源码行号会随分支漂移，只作定位参考，无法逐字核实的条目见 12.3。

---

## 0. 阅读路线

| 读者 | 建议阅读 | 关注点 |
| --- | --- | --- |
| 初级 | 1、2.1~2.3、4.1、5.1~5.2、一页速记 | 消息在哪丢；confirm 与 ack 各管哪段；三个 durable 分别是什么 |
| 中级 | 全部，重点 2.6、3、5.4~5.5、6、9 | Spring 怎么配；prefetch 怎么定；重试与死信怎么落地 |
| 高级 | 1.4、2.4~2.5、3.1、5.3、6.1、7、9.5、10 | confirm 的语义边界；nack 何时出现；配置兜不住的残余风险 |
| 选型/架构 | 1、4.2、5.4、6.2、9.1、9.5、10 | quorum 与 classic 的可靠性-吞吐账本；延迟重试三条路线；上线前的排查边界 |

目录：1 投递语义全景 → 2 生产端 confirm → 3 路由兜底 → 4 持久化 → 5 消费端 ack 与 prefetch → 6 失败与重试 → 7 事务 channel → 8 重复与幂等 → 9 完整可靠性组合 → 10 边界与排查 → 11 高频追问 → 12 参考资料。

---

## 1. 投递语义全景：三种语义与六个丢失点

### 1.1 RabbitMQ 只承诺 at-most-once 与 at-least-once

**结论**：RabbitMQ 没有端到端 exactly-once。它能做到 **at-least-once**（confirm + 手动 ack + 持久化），再往前只能靠**消费端幂等**得到「效果上恰好一次」（effectively-once）。

| 语义 | 含义 | 达成方式 | 代价 |
| --- | --- | --- | --- |
| at-most-once | 最多一次，可能丢 | 不开 confirm；`autoAck=true` 或先 ack 后处理 | 丢消息，吞吐最高 |
| at-least-once（推荐） | 至少一次，可能重 | confirm + durable/persistent + 手动 ack | 重复，必须幂等 |
| exactly-once | 恰好一次 | **协议层不存在**；只能「至少一次 + 去重」在效果上模拟 | 去重存储、幂等改造、窗口管理 |

为什么协议层做不到？因为两段确认**互不知情**。官方 `confirms` 文档原文：

> "Publisher confirms are not aware of consumers ... Consumer acknowledgements are not aware of publishers ... The two features, however, are entirely orthogonal and unaware of each other."

confirm 只回答「broker 是否接下了这条 publish」，ack 只回答「这条 delivery 是否处理完」。两者之间没有事务、没有全局序号、没有「消费完成后回溯通知生产端」的通道。所以消费成功但 ack 丢失时，broker 只能重投——重复不可避免。

### 1.2 一条消息的旅程与六个丢失点

```mermaid
flowchart LR
    A["basicPublish"] --> B["L1 生产端 → exchange<br/>写 socket / confirm 丢失"]
    B --> C["exchange 路由"]
    C --> D["L2 exchange → queue<br/>无绑定 / 路由键不匹配"]
    D --> E["L3 queue 内存<br/>transient / 非 durable"]
    E --> F["L4 queue 磁盘<br/>刷盘窗口 / 副本不足"]
    F --> G["L5 queue → consumer<br/>autoAck 一发出就算送达"]
    G --> H["L6 consumer 处理中<br/>先 ack 后失败 / ack 后崩溃"]
    H --> I["basic.ack"]
```

| # | 丢失点 | 典型场景 | 本质 |
| --- | --- | --- | --- |
| L1 | 生产 → exchange | TCP 写成功但 broker 没收到；confirm 超时后没重发；channel 被关闭 | 「发出去了」≠「broker 接下了」 |
| L2 | exchange → queue | 没绑定、routing key 拼错、exchange 名写错；`mandatory=false` 时静默丢弃 | confirm 对「无处可去」的消息也会 ack |
| L3 | queue 内存 | `delivery_mode=1`；队列非 durable；节点重启 | 只活在内存/非持久队列里 |
| L4 | queue 磁盘 | 持久消息未 fsync 时整机掉电；quorum **永久**失去多数派或副本磁盘损坏（临时失去多数派只是不可用，数据仍在） | ack 的持久化保证有边界 |
| L5 | queue → consumer | `autoAck=true`，broker 写入 TCP socket 就删除；消费者崩溃 | 「投递」被当成「处理成功」 |
| L6 | consumer 处理中 | 先 ack 再写库，写库失败；ack 后进程崩溃 | ack 是「删除许可」，不是「处理完成」 |

L5 是**消费模式**导致的丢，L6 是**ack 时机**导致的丢。两者都靠「手动 ack + 业务成功后再 ack」消除，代价是重复窗口转移到「业务成功、ack 未送达」。

### 1.3 「丢失点 → 对策」总表

| 丢失点 | 直接对策 | 关键配置 / API | 残余风险 |
| --- | --- | --- | --- |
| L1 未确认 | 开 publisher confirm，失败重发 | `confirmSelect`、`ConfirmListener`、`waitForConfirmsOrDie` | 超时重发产生重复，需幂等 |
| L1 channel 关闭 | 未确认消息视为「未知」并重发 | shutdown 回调 + 本地待确认表 | 未知 ≠ 失败，可能已入队 |
| L2 不可路由 | `mandatory=true` + return；或 AE | `basicPublish(..., true, ...)`、`addReturnListener`、`x-alternate-exchange` | return 处理器没注册等于没开 |
| L3 内存态 | durable queue + `delivery_mode=2` | `queueDeclare(..., true, ...)`、`PERSISTENT_TEXT_PLAIN` | 非持久队列重启即消失 |
| L4 落盘窗口 | quorum queue（多数派）；classic 接受 fsync 批量窗口 | `x-queue-type=quorum` | 全副本掉电、磁盘损坏仍可能丢 |
| L5 自动 ack | 改手动 ack | `basicConsume(queue, false, ...)` | 忘记 ack 会堆积并触发 consumer_timeout |
| L6 ack 过早 | 业务提交后再 ack；失败 nack/reject | `basicAck` 放在事务提交之后 | ack 丢失会重复，需幂等 |
| 处理失败 | 有限重试 + 死信队列 | `x-dead-letter-exchange`、`x-delivery-limit` | DLQ 也会积压、丢失、无人处理 |
| 重复 | 业务唯一键 / 去重表 / 状态机 | 见第 8 节与[幂等专题](../distributed-systems/idempotency-and-dedup.md) | 去重窗口短于重放窗口时失效 |

一句话：**confirm 管 L1，mandatory/return 管 L2，durable + persistent + quorum 管 L3/L4，手动 ack 管 L5/L6，幂等管「以上都做了仍然重复」**。

### 1.4 为什么「近似 exactly-once」只能落在消费端

**结论**：RabbitMQ 事务（第 7 节）只保证**同一 channel 上 publish 与 ack 的原子提交**，不覆盖业务数据库、不覆盖下游 RPC；跨系统 exactly-once 在协议层无解。

1. **confirm 成功 ≠ 被消费**：只到「队列接受」，消息可能永远没人消费。
2. **ack 成功 ≠ 业务成功**：ack 只是「可以删了」，业务在 ack 之后失败，消息永不回来。
3. **没有消费者事务**：没有 Kafka 那种「位点与输出同事务」的机制，「读—处理—ack」天然三段，任何两段之间崩溃都会重复或丢失。

所以正确表述是：**RabbitMQ 提供 at-least-once 的传输底座，业务用幂等把它收敛成 effectively-once**。面试说「RabbitMQ 支持 exactly-once」是典型减分项。

---

## 2. 生产端确认：publisher confirm

### 2.1 结论：confirm 是「broker 对这次 publish 的收据」

**结论**：channel 进入 confirm 模式后，broker 为每条 publish 分配从 1 开始递增的序号，处理完回 `basic.ack`（成功）或 `basic.nack`（失败）。客户端据此判断「broker 是否接手」，而不是「是否入队」「是否被消费」。

官方语义：`confirm.select` 后序号从 1 开始；每条消息**恰好被 ack 或 nack 一次**，但不保证多久返回，也不会既 ack 又 nack。三个易忽略点：

- **序号是 channel 级的**，换 channel 从 1 重新开始；ack 必须在同一 channel 上处理。
- **confirm 可能乱序到达**："acknowledgements can arrive in a different order compared to their respective messages"，不要依赖顺序。
- **`multiple=true` 是累积确认**：确认「小于等于该 tag 的所有未确认消息」。

### 2.2 confirm 的完整时序

```mermaid
sequenceDiagram
    autonumber
    participant P as Producer
    participant C as Channel
    participant B as Broker（exchange）
    participant Q as Queue（leader）
    P->>C: confirmSelect()
    C->>B: confirm.select
    B-->>C: confirm.select-ok（序号从 1 开始）
    P->>C: basicPublish ×3
    C->>B: basic.publish #1 #2 #3
    B->>Q: 路由 + 入队（持久消息写盘 / quorum 复制）
    Q-->>B: 接受
    B-->>C: basic.ack deliveryTag=3, multiple=true
    C-->>P: handleAck(3, true)
    Note over P: 只证明 broker 处理完这次 publish<br/>既不证明路由到了队列，也不证明被消费
```

`basic.ack` 的触发时机取决于消息与队列属性：可路由消息在「所有目标队列接受」后 ack；持久消息到 durable queue 意味着**已落盘**；quorum queue 意味着**多数派已接受**。官方特别说明，消息存储会按间隔（几百毫秒）或队列空闲时批量 fsync——所以**持久消息的 confirm 延迟可能是几百毫秒**，不是网络慢。异步处理 confirm 或批量等待，不要逐条等。

### 2.3 Java 客户端 5.x 的三种用法

**异步 `ConfirmListener`（生产推荐）**：

```java
ConnectionFactory cf = new ConnectionFactory();
cf.setHost("broker1");
try (Connection conn = cf.newConnection(); Channel ch = conn.createChannel()) {
    ch.confirmSelect();
    ConcurrentNavigableMap<Long, String> pending = new ConcurrentSkipListMap<>();
    ch.addConfirmListener(new ConfirmListener() {
        @Override public void handleAck(long tag, boolean multiple) {
            if (multiple) pending.headMap(tag, true).clear();
            else pending.remove(tag);
        }
        @Override public void handleNack(long tag, boolean multiple) {
            // nack = broker 拒绝负责：取出并重发（换 channel/重连后）
            // 生产上应落本地消息表或重试队列，不能只打日志
            Map<Long, String> failed = multiple
                    ? new HashMap<>(pending.headMap(tag, true))
                    : Map.of(tag, pending.get(tag));
            failed.values().forEach(payload -> republish(payload));
        }
    });
    long seq = ch.getNextPublishSeqNo();       // 必须在 publish 前取
    pending.put(seq, payload);
    ch.basicPublish("orders.exchange", "order.created",
            MessageProperties.PERSISTENT_TEXT_PLAIN, body);
}
```

`getNextPublishSeqNo()` 必须在 `basicPublish` **之前**取，否则 off-by-one——这是异步 confirm 最常见的错误。

**批量发送 + 等待全部确认**：

```java
ch.confirmSelect();
for (OrderEvent e : batch) {
    ch.basicPublish("orders.exchange", "order.created",
            MessageProperties.PERSISTENT_TEXT_PLAIN, e.toBytes());
}
try {
    ch.waitForConfirmsOrDie(5_000);   // 有 nack 抛 IOException，超时抛 TimeoutException
} catch (IOException | TimeoutException ex) {
    republish(batch);                  // 整批状态未知，整批重发 + 消费端幂等
}
```

`waitForConfirms()` 返回 boolean，`waitForConfirmsOrDie()` 有 nack 直接抛异常；两者都有带超时的重载（`Channel.java` L1355、L1375）。

**逐条 publish + 逐条等待是反模式**。官方称 "publish-and-wait" 会 "very significant negative effect on throughput"，它等价于批大小为 1 的等待，每条都要一次 broker 往返（持久消息还要等 fsync）。三种策略的选择很简单：默认异步 `ConfirmListener`；批量导入用 `waitForConfirmsOrDie(timeout)` 整批等；逐条等只用于「绝不能丢且量极小」。

### 2.4 nack 到底什么时候出现

这是最容易答错的一题。官方 `confirms` 文档说 `basic.nack` 「only be delivered if an internal error occurs in the Erlang process responsible for a queue」；但这不是全部——队列溢出策略 `reject-publish` 也会让 publisher 收到 nack（官方 `maxlength` 文档）：被拒队列不收，**其他队列照常入队**，所以 nack 不等于「全部失败」。

| 场景 | 是否 nack | 说明 |
| --- | --- | --- |
| 负责队列的 Erlang 进程内部错误 | 是 | broker「拒绝负责」，客户端应重发 |
| 队列溢出且 `x-overflow=reject-publish` | 是 | 被拒队列不收，其他队列照常入队 |
| 队列溢出且 `reject-publish-dlx` | 是 | 同上，且被拒消息进 DLX |
| 交换机不存在 | 否 | channel 级 404，直接关闭 channel |
| 队列不存在（只是没有指向它的 binding） | 否 | 若无其他匹配 binding 则 unroutable：confirm 仍 ack；`mandatory=true` 时先 `basic.return` |
| 队列非 durable、消息 transient | 否 | 不是错误；ack 照发，只是重启会丢 |
| 磁盘慢、fsync 排队 | 否 | 表现为 ack 变慢 |
| 内存/磁盘资源告警 | 否 | 连接被阻塞，publish 卡住或写超时 |
| 没有消费者 | 否 | 与 publish 无关，消息留在队列 |

两个推论：**nack 后必须重发**，且不能原地重发到已满队列；**nack 的 `requeue` 字段要忽略**（官方："the `requeue` field should be ignored"），它不是消费者侧的 requeue。

### 2.5 confirm 与事务 channel 互斥

**结论**：同一个 channel 不能既开事务又开 confirm，两个方向都报错。源码（`rabbit_channel.erl`）：

```erlang
%% L1781：已处于事务模式，再 confirm.select
handle_method(#'confirm.select'{}, _, #ch{tx = {_, _}}) ->
    rabbit_misc:precondition_failed("cannot switch from tx to confirm mode");
%% L1744：已处于 confirm 模式，再 tx.select
handle_method(#'tx.select'{}, _, #ch{confirm_enabled = true}) ->
    rabbit_misc:precondition_failed("cannot switch from confirm to tx mode");
```

工程含义：**一个 channel 只能选一条可靠性路线**。事务吞吐极差（第 7 节），生产统一用 confirm；Spring 若设了 `channelTransacted=true`，就不要再开 publisher confirms。

### 2.6 Spring AMQP：CORRELATED 模式 + CorrelationData

Spring AMQP 把 confirm 封装成 `SIMPLE`（内部 `waitForConfirms`）和 `CORRELATED`（回调 + `CorrelationData`，生产推荐）。注意：**2.x 时代的 `setPublisherConfirms(true)` 在 3.x/4.x 已被 `setPublisherConfirmType` 取代**，当前源码只剩只读的 `isPublisherConfirms()`。

```java
@Bean
CachingConnectionFactory connectionFactory() {
    var cf = new CachingConnectionFactory("broker1");
    cf.setPublisherConfirmType(CachingConnectionFactory.ConfirmType.CORRELATED);
    cf.setPublisherReturns(true);          // 配合 mandatory 接收 basic.return
    return cf;
}

@Bean
RabbitTemplate rabbitTemplate(CachingConnectionFactory cf) {
    var t = new RabbitTemplate(cf);
    t.setMandatory(true);
    t.setConfirmCallback((correlation, ack, cause) -> {   // ack=false 即 nack
        if (!ack) outbox.markFailed(correlation == null ? null : correlation.getId(), cause);
    });
    t.setReturnsCallback(returned -> log.error(
            "unroutable: exchange={}, routingKey={}, reply={} {}",
            returned.getExchange(), returned.getRoutingKey(),
            returned.getReplyCode(), returned.getReplyText()));
    return t;
}
```

发送时携带 `CorrelationData`（id 用业务键，便于对账），需要同步等结果就用它的 future：

```java
CorrelationData cd = new CorrelationData(orderId);
template.convertAndSend("orders.exchange", "order.created", event, cd);
CorrelationData.Confirm confirm = cd.getFuture().get(5, TimeUnit.SECONDS);  // Spring AMQP 2.3+
if (!confirm.isAck()) outbox.markFailed(orderId, confirm.getReason());
```

Boot 配置：`publisher-confirm-type=correlated`、`publisher-returns=true`、`template.mandatory=true`。三个边界：`SIMPLE` 吞吐差且拿不到业务关联；`setReturnsCallback` 需要 `mandatory` 与 `publisherReturns` 同时开启；confirm 回调在异步线程，不要做重阻塞操作。

### 2.7 confirm 的边界与代价

confirm **不代表入队**（不可路由也会 ack，3.1），**不代表被消费**（只到「队列接受」），持久消息的 ack **可能延迟数百毫秒**（等批量 fsync / 多数派）。channel 关闭时未确认消息处于「未知」状态：`waitForConfirms` 抛 `ShutdownSignalException`，不会逐条补 nack，所以必须自维护 pending 表、整批视为未知重发；而重发又可能「其实已入队」，最终仍要靠消费端幂等。

---

## 3. 路由兜底：mandatory、return 与 alternate exchange

### 3.1 先讲清边界：confirm ack 不等于入队

**结论**：confirm 证明「broker 处理完了这次 publish」，处理结果有两种——**入队**，或**确认无处可去**。后者也会 ack。官方 `confirms` 文档：

> "For unroutable messages, the broker will issue a confirm once the exchange verifies a message won't route to any queue ... If the message is also published as mandatory, the `basic.return` is sent to the client before `basic.ack`."

- 路由不到任何队列 → **仍然 ack**；
- `mandatory=true` → 先 `basic.return`，再 `basic.ack`；
- 所以「confirm 全绿」只说明 broker 没内部错误，**不说明消息进了队列**。

只开 confirm、不开 mandatory 的系统，最常见事故就是：绑定丢失或 routing key 写错后，生产端一切正常（confirm 全 ack），消息却全被丢弃，直到对账发现少数据。

### 3.2 mandatory + ReturnListener

`mandatory` 是 `basic.publish` 的标志位，默认 `false`；设为 `true` 后不可路由的消息退回生产端而不是丢弃。

```java
ch.addReturnListener(new ReturnListener() {
    @Override public void handleReturn(int replyCode, String replyText,
                                       String exchange, String routingKey,
                                       AMQP.BasicProperties props, byte[] body) {
        // 典型 replyCode = 312 NO_ROUTE
        log.error("returned: exchange={}, routingKey={}, reply={} {}",
                exchange, routingKey, replyCode, replyText);
        outbox.markUnroutable(exchange, routingKey, body);   // 落库/告警/重发
    }
});
ch.confirmSelect();
ch.basicPublish("orders.exchange", "order.created", true,
        MessageProperties.PERSISTENT_TEXT_PLAIN, body);
```

三个细节：**`ReturnListener` 必须在 publish 之前注册**；**return 一定先于对应 ack**；**return 的 body 是原始消息**，可据此重发（重发会重复，消费端仍需幂等）。Spring 侧就是 2.6 的 `setMandatory(true)` + `setReturnsCallback`。

### 3.3 alternate exchange：把「无处可去」变成「有处可去」

**结论**：AE 是 exchange 级兜底——主 exchange 路由不到任何队列时，把消息转到 AE，再由 AE 的绑定决定去哪。适合兜底收集 + 监控，不替代 mandatory。

```java
Map<String, Object> args = Map.of("alternate-exchange", "orders.ae");
channel.exchangeDeclare("orders.exchange", "topic", true, false, args);
channel.exchangeDeclare("orders.ae", "fanout", true);
channel.queueDeclare("orders.unroutable", true, false, false, null);
channel.queueBind("orders.unroutable", "orders.ae", "");
```

| 方案 | 触发条件 | 消息去向 | 生产端感知 | 适用 |
| --- | --- | --- | --- | --- |
| confirm 单独用 | 永远 ack（除非 nack） | 不可路由则丢弃 | 无 | 不推荐 |
| mandatory + return | 不可路由 | 退回生产端 | `basic.return` | 精确处理每条不可路由消息 |
| alternate exchange | 主 exchange 不可路由 | 转到 AE 的绑定队列 | 无 | 兜底收集、监控、统一降级 |
| DLX | 消费失败/过期/超限 | 转到 DLX | 无 | 消费侧失败治理（第 6 节） |

**边界**：AE 自己也路由不到时消息仍会丢，也不解决「进了队列没人消费」。生产常见组合是 **mandatory + return 做精确告警，AE 做兜底收集**；监控 `unroutable_dropped` 与 `unroutable_returned`，>0 即告警。

---

## 4. 持久化：三个 durable 与 quorum 的多数派

### 4.1 三者缺一不可

**结论**：消息要在 broker 重启后还在，必须同时满足 **exchange durable、queue durable、`delivery_mode=2`**，缺一不可。

| exchange durable | queue durable | delivery_mode | 重启后消息还在？ | 说明 |
| --- | --- | --- | --- | --- |
| 是 | 是 | 2 | 是（还需落盘/多数派） | 标准持久化组合 |
| 是 | 是 | 1 | 否 | transient 消息，重启即丢 |
| 是 | 否 | 2 | 否 | 队列本身不持久，重启后消失 |
| 否 | 是 | 2 | 已入队的在；但 exchange 没了，重启后无法再发布 | 半持久化，极易误用 |
| 否 | 否 | 2 | 否 | 全丢 |

三个概念的分工：**exchange durable** 只保证 exchange 的元数据（名字、类型、绑定）重启后还在，不决定消息是否持久；**queue durable** 保证队列元数据与消息重启后还在（消息还要看 delivery_mode），非 durable 队列重启时被删除；**`delivery_mode=2`** 表示消息写盘（classic）或被复制（quorum），`1` 是 transient。常见误解是「exchange durable 了消息就安全」——exchange 只是路由表，消息存在队列里。

### 4.2 quorum queue 与 classic queue 的落盘差异

存储模型与副本细节见 [队列类型与存储](queue-types-and-storage.md)。

| 维度 | classic queue（4.x 默认 v2） | quorum queue |
| --- | --- | --- |
| 副本 | 单副本（4.0 起移除镜像） | Raft 多副本；`x-quorum-initial-group-size` 默认 3，实际受集群节点数上限约束 |
| confirm 时机 | 持久消息写入磁盘后（消息存储批量 fsync） | 多数派成员接受并确认后 |
| 数据安全 | 节点/磁盘故障即可能丢 | 容忍少数派故障 |
| 吞吐/延迟 | 更高、更低延迟 | 多数派复制，延迟更高 |
| 适用 | 可容忍节点故障丢失的普通业务 | 订单、支付、通知等不能丢的消息 |

quorum 的 confirm 在「成功复制到多数派」后发出；classic 的 fsync 不是每条一刷，消息存储按间隔（几百毫秒）或队列空闲时批量刷盘，以降低 `fsync` 次数。所以 classic 持久消息的 confirm 可能等几百毫秒，这是吞吐换延迟，不是故障。

### 4.3 「三者缺一不可」的崩溃推演

官方 `confirms` 文档给过一个值得背的例子：客户端发布持久消息到 durable queue，消费到这条消息（消息持久、队列 durable），但**没开 confirm**；broker 故障重启后消息丢了，客户端却以为会被重投。如果 channel 在 confirm 模式，生产端就**不会**收到这条丢失消息的 ack（它还没写盘）。深意：**「消费到了」不等于「已持久化」**——消息可能还在页缓存/批量写盘队列里，消费者已经处理过，生产端却不知道。只有 confirm 能暴露这个窗口。

### 4.4 持久化的代价

代价有四块：**吞吐下降**（每条持久消息要落盘/复制，classic 批量 fsync 可缓解，quorum 多数派更贵）、**延迟上升**（confirm 等 fsync/多数派，可达数百毫秒）、**磁盘与内存占用**（消息写盘、quorum 日志、未确认积压）、**运维复杂度**（quorum 少数派故障时队列不可用，保数据优先）。**实践**：核心链路用 durable exchange + durable quorum queue + persistent + confirm；非核心、可重算的链路才考虑 transient 换吞吐，且要明确「丢了能重算」。

---

## 5. 消费端确认：ack、nack、reject 与 prefetch

### 5.1 三种确认方法与 `multiple`

| 方法 | 方向 | 能批量？ | `requeue` 语义 | 备注 |
| --- | --- | --- | --- | --- |
| `basic.ack(tag, multiple)` | 成功 | 是 | 无 | 标记已处理，可删除 |
| `basic.nack(tag, multiple, requeue)` | 失败 | 是 | true 回队 / false 丢或 DLX | RabbitMQ 对 AMQP 0-9-1 的扩展 |
| `basic.reject(tag, requeue)` | 失败 | 否 | true 回队 / false 丢或 DLX | 4.3+ 按 delivery-count，只有 reject/连接断开等失败计入；4.2 及更早 nack 也计入 |

`multiple=true`：确认「小于等于该 tag 的所有未确认 delivery」。官方例子：channel 上有 5、6、7、8 四条未确认，`ack(8, true)` 后 5~8 全确认；`multiple=false` 只确认 8。三个硬约束：**ack 必须在收到消息的同一个 channel 上发**（换 channel 报 `PRECONDITION_FAILED - unknown delivery tag` 并关闭 channel）；**不能重复 ack 同一个 tag**；**`basic.reject` 不能批量**，这就是 `basic.nack` 被引入的原因。

### 5.2 自动 ack 的风险：投递即确认

**结论**：`autoAck=true` 时，broker 把消息写入 TCP socket 就认为送达并删除；消费者崩溃、连接断开、处理失败，消息都不会回来。官方原文明确："automatic message acknowledgement **should be considered unsafe** and not suitable for all workloads."

另一个副作用：自动 ack 下**没有 prefetch 上限**，broker 会尽可能快推送，消费者可能被压垮、堆内存爆掉。它只适合日志采集、监控打点、可重算统计等「丢了无所谓」的链路，且要限流；核心业务一律手动 ack。

### 5.3 channel 关闭：未 ack 消息重新入队

**结论**：手动 ack 模式下，channel/connection 关闭时所有未 ack 的 delivery 自动重新入队，重投消息 `redelivered=true`。这是 at-least-once 的核心机制，也是重复的主要来源。官方原文：未 ack 的消息"is automatically requeued when the channel (or connection) on which the delivery happened is closed"，包括 TCP 断连、消费者进程失败、channel 级协议异常。

```mermaid
sequenceDiagram
    autonumber
    participant B as Broker
    participant A as Consumer A
    participant Q as Queue
    participant C as Consumer B
    B->>A: basic.deliver tag=5（redelivered=false）
    A->>A: 业务处理中……
    Note over A: 崩溃 / 连接断开，未发送 basic.ack
    B->>B: 心跳超时后发现连接不可用
    B->>Q: 将 tag=5 重新入队
    B->>C: basic.deliver tag=1（redelivered=true）
    C->>C: 处理成功
    C->>B: basic.ack tag=1
    B->>Q: 删除消息
```

两个工程要点：**`redelivered` 只能作为提示，不能作为去重依据**（它只表示「之前投递过」，不保证同一业务）；**故障发现需要时间**，这段时间消息既没 ack 也不会立刻重投，`consumer_timeout`（默认 30 分钟，quorum）是另一道兜底。

### 5.4 prefetch：默认 0 无限制，但生产几乎不该用 0

**结论**：`basic.qos(prefetchCount)` 限制「一个 consumer 上未确认 delivery 的最大数量」。**0 表示无限制**；不调用 `basic.qos` 时等价于 0。官方只明确「0 = no limit」，没有给出 broker 的数字默认值——「默认 0」是协议行为，不是配置表里的数字。

RabbitMQ 的 prefetch 语义与 AMQP 0-9-1 规范不同：

| 维度 | AMQP 0-9-1 规范 | RabbitMQ 实现 |
| --- | --- | --- |
| `prefetch_count` 作用域 | channel 上所有 consumer 共享 | 分别应用于 channel 上的每个**新** consumer |

`global=true`（channel 级）在 **4.3 起弃用且默认禁用**，调用会报错；应使用 per-consumer prefetch。取值建议（官方 `confirms` 文档）：100~300 通常吞吐最优且不会压垮消费者；prefetch=1 最保守但吞吐最低，尤其在高延迟网络。

| prefetch | 吞吐 | 公平性 | 在途/内存 | 适用 |
| --- | --- | --- | --- | --- |
| 0（无限制） | 高 | 差：快消费者囤积 | 手动 ack 下无限在途，可能爆内存；autoAck 下没有 unacked 计数，prefetch 不生效 | 不推荐；手动 ack 必须设上限 |
| 1 | 最低 | 最好（严格轮转） | 最小 | 慢处理、强公平、低延迟 |
| 100~300 | 高 | 较好 | 可控 | 生产默认区间 |
| 2000+ | 边际收益递减 | 差：单消费者可能拿走大部分 | 大 | 不推荐；quorum 内部封顶 2000 |

补充边界：**autoAck 下没有 unacked 计数，prefetch 根本不生效**，0 的风险只存在于手动 ack 的无限在途；quorum queue 把 prefetch 上限压到 2000 以限制 Raft log 增长；`basic.get` 不受 prefetch 影响，且官方标为低效、不建议生产使用；运行中改 prefetch 有竞态。

### 5.5 Spring AMQP 的 `acknowledgeMode`：AUTO 不是 broker 自动 ack

| Spring 模式 | broker 侧 `autoAck` | 谁发 ack | 监听器抛异常时 | 风险 |
| --- | --- | --- | --- | --- |
| `AUTO`（默认） | `false` | **容器**在监听器正常返回后 ack | 容器 nack/reject；默认 `defaultRequeueRejected=true` 会回队 | 异常 → 立即 requeue → 热循环 |
| `MANUAL` | `false` | **业务代码**自己 ack/nack | 容器不替你 ack；不 ack 就一直未确认 | 忘记 ack → 堆积 / consumer_timeout |
| `NONE` | `true` | broker 在投递时即确认 | 无 | 丢消息，等价 fire-and-forget |

源码注释明确："Auto - the container will issue the ack/nack based on whether the listener returns normally, or throws an exception. Do not confuse with RabbitMQ `autoAck` which is represented by `NONE` here." **所以 Spring 的 `AUTO` 是「容器代你 ack」，不是「broker 自动 ack」；真正危险的是 `NONE`。** 生产要么 `AUTO` + `default-requeue-rejected=false` + 重试/DLX，要么 `MANUAL` 精确控制。

```java
var c = new SimpleMessageListenerContainer(cf);
c.setQueueNames("orders.q");
c.setAcknowledgeMode(AcknowledgeMode.MANUAL);
c.setPrefetchCount(100);
c.setMessageListener((ChannelAwareMessageListener) (message, channel) -> {
    long tag = message.getMessageProperties().getDeliveryTag();
    try {
        orderService.handle(message);          // 含 DB 事务提交
        channel.basicAck(tag, false);          // 成功后才 ack
    } catch (DuplicateKeyException dup) {
        channel.basicAck(tag, false);          // 幂等命中：也算成功
    } catch (Exception ex) {
        channel.basicNack(tag, false, false);  // 不重回原队列，交给 DLX
    }
});
```

Boot：`spring.rabbitmq.listener.simple.acknowledge-mode=manual`、`prefetch=100`、`default-requeue-rejected=false`。

### 5.6 `consumer_timeout`：未 ack 不能无限拖

quorum queue 限制消费者持有未确认 delivery 的时长：默认 **30 分钟**（`consumer_timeout=1800000`）。超时后消息回队重投；AMQP 0-9-1 消费者若支持 consumer cancel notification 会收到 `basic.cancel`，否则 channel 被以 `PRECONDITION_FAILED` 关闭。长耗时任务必须调大或拆分，否则处理到一半被收回、重投后可能重复；超时收回**不增加 delivery-count**；4.3 起只对 quorum queue 生效。

---

## 6. 消费失败与重试：从 requeue 死循环到延迟重试

### 6.1 requeue 的立即重投与毒丸消息

**结论**：`basicNack(tag, false, true)` / `basicReject(tag, true)` 把消息放回队列，且**可能立刻再次投给同一个消费者**。确定性失败（格式错误、业务规则拒绝）就会形成 requeue/redelivery 死循环——毒丸消息。官方原文："if all consumers requeue because they cannot process a delivery due to a transient condition, they will create a requeue/redelivery loop ... costly in terms of network bandwidth and CPU resources."

RabbitMQ 的护栏是 quorum queue 的 **delivery limit**：**4.0 起默认 20**，超过后消息被丢弃或进入 DLX（若配置 `x-dead-letter-exchange`）。但「哪些操作计入 delivery limit」非常反直觉：

| 操作（4.3+） | acquired-count | delivery-count（4.3+ 决定 delivery limit） |
| --- | --- | --- |
| `basic.nack(requeue=true)` | 增加 | **不增加** |
| `basic.reject(requeue=true)` | 增加 | 增加 |
| 客户端崩溃 / 连接断开（有未 ack） | 增加 | 增加 |
| consumer timeout | 增加 | 不增加 |
| 集群内网络分区、消费者节点被怀疑下线 | 增加 | 不增加 |

实战含义：**4.3+ 下 `basic.nack(requeue=true)` 做重试不触发 delivery limit**，可能无限循环；**4.2 及更早 nack 与 reject 都会计入**。4.3+ 要触发 limit 用 `basic.reject(requeue=true)`，或让连接断开；最稳妥的是「有限次重试 + 延迟 + 最终 DLX」。

### 6.2 延迟重试的三条路线（附 4.4 延迟消息）

TTL、DLX、延迟插件与优先级的完整对比见 [TTL、DLX、延迟与优先级](ttl-dlx-delay-and-priority.md)。

| 方案 | 机制 | 精度 | 优点 | 代价/边界 |
| --- | --- | --- | --- | --- |
| TTL + DLX（死信循环） | 失败消息 reject 到重试队列，队列设 `x-message-ttl`，过期后 DLX 回原队列 | 秒级 | 不依赖插件，经典做法 | 消息被重写；TTL 队列头阻塞；死信重发默认无 confirm |
| 延迟消息插件 | `x-delayed-message` exchange + `x-delayed-type` | 毫秒~秒 | 使用简单，单 exchange | 需装插件；消息重写；维护成本 |
| quorum 延迟重试（4.3+） | 按 `x-delayed-retry-type` 决定：`failed` 只延迟 delivery-count 增加的失败（reject/连接断开）；`basic.nack`/AMQP 1.0 `released` 不增加，故在 `failed` 下立即重投、在 `returned` 下才延迟；`all` 延迟所有返回 | 线性退避 | 不重写、不丢、无插件、支持 per-message 覆盖 | 仅 quorum queue；需 4.3+ |
| 4.4 延迟消息（生产者指定） | `x-opt-delivery-time`（AMQP 1.0 annotation / 0-9-1 header） | 指定 Unix 毫秒 | 生产者可控的定时投递 | 4.4+；与「消费失败重试」不是同一机制 |

4.3 的 quorum delayed retry 是当前推荐做法：

```java
Map<String, Object> args = Map.of(
        "x-queue-type", "quorum",
        "x-dead-letter-exchange", "orders.dlx",
        "x-dead-letter-routing-key", "order.failed",
        "x-delivery-limit", 20,
        "x-delayed-retry-type", "failed",   // disabled（默认）/ all / failed / returned
        "x-delayed-retry-min", 5_000,       // 首次延迟 5s
        "x-delayed-retry-max", 60_000       // 上限 60s
);
channel.queueDeclare("orders.q", true, false, false, args);
```

公式：`delay = min(min_delay × delivery_count, max_delay)`。第 1 次返回 5s、第 2 次 10s、第 3 次 15s……到 60s 封顶。`x-delayed-retry-type`：`disabled`（默认）、`all`、`failed`（只延迟 delivery-count 增加的失败）、`returned`（只延迟未增加 delivery-count 的显式返回）。**4.3 起**消费者可在 AMQP 1.0 的 modified outcome 中用 `x-opt-delivery-time` 覆盖单条延迟；**4.4 新增的是生产者侧延迟消息**（publish 时指定投递时间），两者不是同一机制。

**TTL + DLX 的两个坑**：① **队列头阻塞**——只检查队头是否过期，队头 TTL 长、后面短 TTL 不会先过期，重试队列应按档位拆分；② **死信重发默认不开 publisher confirm**，官方明确在集群环境不安全，quorum queue 支持 at-least-once 死信（内部开 confirm），classic 不保证。

### 6.3 死信队列的声明与路由

```java
channel.exchangeDeclare("orders.dlx", "direct", true);
channel.queueDeclare("orders.dlq", true, false, false, null);
channel.queueBind("orders.dlq", "orders.dlx", "order.failed");
// 业务队列声明时带 x-dead-letter-exchange / x-dead-letter-routing-key（见 6.2）
```

死信触发条件（官方 `dlx` 文档）：`basic.reject`/`basic.nack` 且 `requeue=false`；消息 TTL 过期；队列超长被丢弃；quorum 的 delivery 次数超过 `delivery-limit`。**DLQ 不是垃圾桶**：必须配深度告警、消费/巡检程序、重放 SOP；否则「进死信」等于「丢了但没人知道」，重放前要修根因。

### 6.4 Spring AMQP 的重试：`RetryInterceptor` 而不是 Kafka 的 `DefaultErrorHandler`

**`DefaultErrorHandler` 是 Spring Kafka 的类，不是 Spring AMQP 的**。Spring AMQP 的对应物是 `RetryInterceptorBuilder` 构建的 `RetryInterceptor`，加上 `MessageRecoverer`（`RejectAndDontRequeueRecoverer` 进 DLX、`RepublishMessageRecoverer` 重发到指定 exchange/routingKey），再用容器的 `setDefaultRequeueRejected(false)` 防止异常消息立即回队。

```java
@Bean
public RetryInterceptor retryInterceptor(RabbitTemplate template) {
    return RetryInterceptorBuilder.stateless()
            .maxAttempts(5)
            .backOffOptions(1_000, 2.0, 10_000)      // 初始 1s，倍数 2，上限 10s
            .recoverer(new RepublishMessageRecoverer(
                    template, "orders.dlx", "order.failed"))
            .build();
}
```

容器侧 `c.setDefaultRequeueRejected(false); c.setAdviceChain(retryInterceptor);`。边界：`stateless` 重试是**阻塞式**的，总时长要远小于 `consumer_timeout`（默认 30 分钟），否则消息被收回、重试白做；`RepublishMessageRecoverer` 会产生新消息，重复必然；确定性失败应直接进 DLQ + 告警。

### 6.5 重试与幂等是配套的

任何重试机制（requeue、延迟重试、DLX 重放、Spring recoverer）都会让同一条消息被处理多次。**没有幂等的重试就是重复事故放大器**，手段见第 8 节与[幂等与去重专题](../distributed-systems/idempotency-and-dedup.md)。

---

## 7. 事务 channel：txSelect / txCommit / txRollback

### 7.1 语义

**结论**：`txSelect` 把 channel 置为事务模式；之后的 publish 与 ack 不立即生效，缓存在 channel 上，直到 `txCommit` 才原子提交，`txRollback` 则丢弃。它是 AMQP 0-9-1 的同步确认机制，**吞吐极差**。

```java
channel.txSelect();
channel.basicPublish("orders.exchange", "order.created",
        MessageProperties.PERSISTENT_TEXT_PLAIN, body);
channel.basicAck(deliveryTag, false);   // 消费 ack 也可进事务
channel.txCommit();                      // 阻塞等 tx.commit-ok；失败则 txRollback()
```

要点：**`txCommit` 是同步 RPC**，阻塞等 `tx.commit-ok`，期间同一 channel 不能发其他帧；**事务是 channel 级的**，一个 channel 一个事务；**只覆盖 AMQP 操作**（publish、ack 的原子提交），**不覆盖业务数据库**，不能实现「DB 写 + 发消息」的原子性；**回滚语义有限**，已投递的消息、已执行的业务副作用无法回滚。

### 7.2 性能与选型

官方原文：事务"unnecessarily heavyweight and decrease throughput by a factor of 250. To remedy this, a confirmation mechanism was introduced." 250 倍不是夸张，而是同步 commit + fsync + 往返的综合结果。所以生产不要用事务做 publish 可靠性，用 confirm；事务的唯一合理场景是「多条 publish 和 ack 必须原子提交、且量极小」的批处理/迁移工具。Spring 的 `channelTransacted=true` 也是事务模式，不要与 confirm 混用。

对比一句话：事务以「一次 commit 内所有操作」为单位、同步阻塞、失败信号是 commit 失败/rollback；confirm 以「每条 publish 一个 seq」为单位、异步回调或批量等待、失败信号是 `basic.nack`。两者互斥，且都不覆盖业务 DB/下游。

---

## 8. 重复与幂等：at-least-once 的影子

### 8.1 重复的来源

| 来源 | 场景 | broker 层能否消除 |
| --- | --- | --- |
| confirm 超时后重发 | broker 已入队，ack 在网络中丢失，生产端重发 | 不能；confirm 没有去重语义 |
| ack 丢失 / channel 关闭 | 消费成功，ack 未送达，消息重新入队 | 不能；这是 at-least-once 的定义 |
| 消费者崩溃 | 处理到一半进程挂了，未 ack | 不能 |
| requeue / 延迟重试 | 失败后回队或延迟重投 | 不能 |
| DLX / recoverer 重发 | 死信重放、`RepublishMessageRecoverer` 产生新消息 | 不能 |
| 网络分区 | 消费者被判定失联，消息重投给另一实例；原实例仍在处理 | 不能；可能双处理 |
| 运维操作 | shovel/federation 复制、手动重放、备份恢复 | 不能 |

**关键认知**：confirm 不是幂等生产者。Kafka 有 PID + 序列号去重，RabbitMQ 没有「同一生产者会话内去重」的机制；confirm 只告诉你「这条 publish 被接受了」，不告诉你「它是不是之前那条的重发」。

### 8.2 幂等三板斧 + 业务唯一键

完整方法论见[幂等与去重：分布式系统的正确性防线](../distributed-systems/idempotency-and-dedup.md)，这里只给 RabbitMQ 场景的落地要点：

| 手段 | 做法 | 适用 | RabbitMQ 场景注意 |
| --- | --- | --- | --- |
| 业务唯一键 | 业务表 `UNIQUE(biz_key)`，冲突即跳过 | 订单、流水、积分 | 键来自消息体（订单号 + 事件类型） |
| 去重表同事务 | 去重表 INSERT 与业务写入同一 DB 事务 | 无天然唯一键 | 事务提交后再 ack |
| 状态机 | `UPDATE ... WHERE status=期望值` | 订单状态推进 | rows=0 要区分「重复」与「非法」 |

**为什么不能用 `deliveryTag` / `messageId` 做幂等键**：`deliveryTag` 是 channel 级的，重投/换 channel 就变；`messageId` 重发时可能重新生成，即使不变也不能区分「同一消息的重复」与「两条合法相同内容的消息」。只有业务键（订单号、支付流水号、业务事件 ID）在重试、重投、重放之间稳定。

### 8.3 消费幂等的正确顺序

```java
channel.basicQos(100);
channel.basicConsume("orders.q", false, (consumerTag, delivery) -> {
    long tag = delivery.getEnvelope().getDeliveryTag();
    String bizKey = extractOrderNo(delivery.getBody()) + ":PAID";
    try {
        txTemplate.executeWithoutResult(status -> {
            dedupMapper.insert(bizKey);          // 唯一键 uk(biz_key)
            orderService.markPaid(bizKey);       // 业务写入，同一事务
        });
        channel.basicAck(tag, false);            // 事务提交后才 ack
    } catch (DuplicateKeyException dup) {
        channel.basicAck(tag, false);            // 已处理过：幂等成功
    } catch (Exception ex) {
        channel.basicNack(tag, false, false);    // 失败：进 DLX / 延迟重试
    }
}, consumerTag -> { });
```

顺序必须是 **业务事务提交 → ack**。反过来（先 ack 再提交）就是 L6 丢失点：ack 之后进程崩溃，消息永远不会回来。

### 8.4 为什么「至少一次」是必然的

消费者告诉 broker「处理完了」只能发 ack；ack 是网络消息，**发送方无法确定它是否到达**。ack 到达而业务没完成 → 丢；业务完成而 ack 没到达 → 重。要同时消除两者，需要「业务状态与 ack 的原子提交」，而 RabbitMQ 没有消费者事务，业务 DB 也不在 broker 的事务里。所以：**at-least-once 是 RabbitMQ 能给出的最强传输保证；exactly-once 只能由「至少一次 + 幂等」在业务效果上逼近。**

---

## 9. 完整可靠性组合：配置、代码与兜不住的场景

### 9.1 配置清单

| 层 | 配置/动作 | 推荐值 | 堵住的问题 |
| --- | --- | --- | --- |
| 生产端 | `confirmSelect()` / `publisher-confirm-type=correlated` | 开启 | L1 未确认 |
| 生产端 | `mandatory=true` + return 回调 | 开启 | L2 不可路由 |
| 生产端 | 失败重发 + 本地待确认表 | 必须 | confirm 超时/未知 |
| 生产端 | 优雅停机，等待未确认 confirm | 关闭前 flush | 进程退出丢在途 |
| exchange | `durable=true` | 是 | 元数据丢失 |
| queue | `durable=true` + `x-queue-type=quorum` | 核心链路 | L3/L4 |
| 消息 | `delivery_mode=2` | 是 | 重启丢消息 |
| 队列 | `x-delivery-limit` | 20（默认）或按业务 | 毒丸无限循环 |
| 队列 | `x-dead-letter-exchange` | 必配 | 失败消息有去处 |
| 队列 | `x-delayed-retry-*`（4.3+） | 按退避策略 | 立即重投风暴 |
| 消费端 | `autoAck=false` + 手动 ack | 必须 | L5/L6 |
| 消费端 | `basicQos(100~300)` | 100~300 | 内存/公平性 |
| 消费端 | ack 在业务提交后 | 必须 | ack 过早丢业务 |
| 消费端 | 幂等（唯一键/去重表） | 必须 | 重复 |
| 运维 | DLQ 深度告警、对账 | 必须 | 配置兜不住的长尾 |

### 9.2 生产端最小可靠片段

```java
public void publish(String exchange, String routingKey, byte[] body, String bizId) throws IOException {
    outbox.save(bizId, exchange, routingKey, body);   // 1) 先落本地消息表（与业务同库事务）
    long seq = ch.getNextPublishSeqNo();              // 2) seq 必须在 publish 前取
    pending.put(seq, new Pending(bizId, exchange, routingKey, body));
    ch.basicPublish(exchange, routingKey, true,
            MessageProperties.PERSISTENT_TEXT_PLAIN, body);
}
// handleAck：multiple 时清空 headMap(tag,true)，否则 remove(tag)
// handleNack：取出 pending，查业务是否已成功，再决定重发
// close()：先 waitForConfirmsOrDie(10s) 给未确认消息一个窗口，再关连接
```

完整类还需 `confirmSelect()`、`addConfirmListener`、未确认表、重发队列、shutdown 钩子。要点是**先落库再发 MQ**，以及**重发前查业务是否已成功**。

### 9.3 Spring Boot 等价配置

```yaml
spring:
  rabbitmq:
    publisher-confirm-type: correlated
    publisher-returns: true
    template:
      mandatory: true
    listener:
      simple:
        acknowledge-mode: manual
        prefetch: 100
        default-requeue-rejected: false
        retry:
          enabled: true
          max-attempts: 5
          initial-interval: 1s
          multiplier: 2
          max-interval: 10s
```

### 9.4 失败处理流程

失败处理流程：

1. 业务处理成功 → `basicAck`；
2. 失败且异常不可重试（参数/业务拒绝）→ `basicNack(requeue=false)` → DLX；
3. 失败但可重试且有预算 → 延迟重试（quorum delayed retry / TTL+DLX）→ 回到第 1 步；
4. 预算耗尽 → 进 DLQ → 告警 + 人工排查 → 修复后幂等重放，或归档/丢弃并记录。

### 9.5 配置也兜不住的场景

| 场景 | 为什么兜不住 | 兜底手段 |
| --- | --- | --- |
| 磁盘静默损坏 / 文件系统错误 | broker 认为写成功了，数据实际坏了 | 多副本 + 备份 + 端到端对账 |
| 发布瞬间网络分区 | confirm 未返回，可能已入队也可能没有 | 视为未知重发 + 消费端幂等 |
| ack 已发、业务事务回滚 | ack 已让 broker 删除消息 | **ack 必须在事务提交后**；对账发现缺口 |
| 业务成功、ack 丢失 | 消息重投，业务重复 | 幂等 |
| DLQ 自身积压/未消费 | 失败消息进了 DLQ 但没人处理 | DLQ 深度告警 + 巡检 + 重放 SOP |
| quorum 失去多数派 | 临时：队列不可用但数据仍在；永久失去多数派或副本磁盘损坏：已确认数据可能丢失 | 恢复节点；多副本跨故障域 + 备份 + 对账 |
| 非持久队列/transient 消息 | 重启即丢 | 核心链路禁止 |
| 消费者处理超时被收回 | 消息重投，可能双处理 | 幂等 + 调大 timeout + 拆分任务 |
| 跨系统副作用（短信/支付） | RabbitMQ 事务覆盖不了外部系统 | 业务幂等键 + 副作用任务表 + 对账 |

**结论**：配置组合把丢失概率压到很低，但**压不到零**。最后一道防线永远是：**业务落库为准 + 幂等 + 对账**。对账的最小实现：生产端本地消息表记「应发」，消费端业务表记「已处理」，定时比对「应发未发」「已发未处理」「处理重复」；任务本身要幂等、可重入、有告警，窗口覆盖 DLQ 人工处理的数天跨度。

---

## 10. 边界与排查：八个高频故障

| # | 现象 | 根因 | 定位 | 处置 |
| --- | --- | --- | --- | --- |
| 1 | confirm 一直不返回 | 连接被资源告警阻塞；队列 leader 选举；积压过大；网络写卡住 | `rabbitmqctl list_connections` 看 state/blocked；`list_queues` 看 leader；看 alarms | 解除告警；加超时；不要无限等 |
| 2 | 生产端全绿但消息没了 | `mandatory=false`，不可路由被静默丢弃 | `unroutable_dropped` 指标；exchange 绑定 | 开 mandatory + return；加 AE |
| 3 | 消费不均，一个实例忙死 | prefetch 过大，快消费者囤积 | 各实例 unacked 数；consumer capacity | 降到 100~300 |
| 4 | 消费者重启后消息丢了 | `autoAck=true` | 消费声明处的 `autoAck` 参数 | 改手动 ack |
| 5 | CPU/网络被打满，日志刷屏 requeue | 毒丸消息 + `requeue=true` 立即重投 | 同一消息反复投递；redelivered 全 true | `requeue=false` + DLX；延迟重试 |
| 6 | channel 异常后一批消息状态未知 | channel 关闭，未确认 publish/ack 全部悬空 | 客户端 shutdown 回调；broker 日志 | 重建 channel；未确认集合视为未知重发；幂等 |
| 7 | 多线程共用一个 channel 报 framing error | channel 不是线程安全的 | 异常栈 `COMMAND_INVALID` / 连接关闭 | 一线程一 channel 或 channel 池 |
| 8 | 消费到一半 channel 被关闭 | 处理超过 `consumer_timeout`（默认 30 分钟） | broker 日志 `PRECONDITION_FAILED` | 调大 timeout / 拆分任务 / 幂等 |

几个容易忽略的细节：**confirm 不返回不一定是对端挂了**——也可能连接 `blocked`、quorum 正在选主、持久消息在等批量 fsync（几百毫秒正常，几秒要查磁盘）、或根本没开 confirm（`waitForConfirms` 抛 `IllegalStateException("Confirms not selected")`）。**return 未注册等于没开 mandatory**：Java 客户端没有 `ReturnListener` 时 return 会被丢弃，Spring 只设 `publisher-returns=true` 而没设 `template.mandatory=true` 同样收不到；上线前用不存在的 routingKey 做演练。**channel 级异常会批量影响未确认消息**：未 ack 的 delivery 重新入队（会重复），未 confirm 的 publish 在 Java 客户端里不会逐条补 nack，`waitForConfirms` 直接抛 `ShutdownSignalException`（`ChannelN#waitForConfirms` L226-227），异步模式必须在 shutdown 回调里把 pending 表标记为未知。**`Channel` 不是线程安全的**：并发 `basicPublish` 会导致帧交错、连接关闭，正确做法是「一线程一 channel」或「channel 池 + 串行使用」。**`basic.qos(10, true)` 在 4.3 会报错**，global 已默认禁用，改成 per-consumer 的 `basicQos(10)`。

---

## 11. 高频追问集

**Q1：RabbitMQ 怎么保证消息不丢？**
四段答：① confirm + 失败重发；② `mandatory=true` + return 防不可路由；③ durable + `delivery_mode=2` + 核心链路 quorum；④ 手动 ack、业务成功后再 ack、失败进重试/DLX。最后补：只到 at-least-once，重复靠幂等，极端故障靠对账。

**Q2：confirm 和事务有什么区别？**
事务同步、阻塞、批量原子提交，吞吐降约 250 倍；confirm 异步、逐条收据、吞吐高。同一 channel 互斥。生产用 confirm；两者都不覆盖业务 DB，都不能跨系统 exactly-once。

**Q3：自动 ack 有什么问题？**
broker 把消息写入 TCP socket 就认为送达并删除；消费者崩溃、连接断开、处理失败，消息都不会回来。且自动 ack 下没有 prefetch 上限，消费者可能被压垮。官方明确 "should be considered unsafe"。

**Q4：prefetch 怎么设？**
默认 0（无限制），生产不要用 0。官方建议 100~300；prefetch=1 最保守但吞吐最低；quorum 内部封顶 2000。注意 RabbitMQ 的 prefetch 是 per-consumer 而非 per-channel（与 AMQP 规范不同），global 4.3 起默认禁用。Spring 容器默认 250。

**Q5：消息重复怎么办？**
先承认重复不可避免（confirm 超时重发、ack 丢失重投、requeue、DLX 重放），再用业务唯一键 + 去重表同事务 + 状态机做幂等。键必须用业务键（订单号 + 事件类型），不能用 deliveryTag/messageId。

**Q6：ack 之后消费者崩了会怎样？**
消息已被 broker 删除，不会再投递；业务没完成就永久丢了。所以 ack 必须在业务事务提交之后；ack 后崩溃只能靠对账/补偿发现，不能靠 MQ 重投。

**Q7：confirm 返回 ack 就说明消息进队列了吗？**
不一定。不可路由的消息也会 ack，只是不入队；要区分必须开 mandatory + return 或配 AE。对可路由的持久消息，ack 表示已被所有目标队列接受（落盘）；quorum 表示多数派接受。

**Q8：basic.nack 什么时候出现？**
官方 confirms 文档说「负责队列的 Erlang 进程内部错误」时 nack；此外队列溢出 `reject-publish` 也会 nack（maxlength 文档）。不是「队列非持久化」「磁盘慢」「没有消费者」。nack 的 requeue 字段要忽略，收到后应重发。

**Q9：requeue=true 为什么会死循环？**
消息回队后可能立刻再投给同一个消费者；确定性失败就无限循环。quorum 有 delivery-limit（默认 20），4.3+ 下 `basic.nack(requeue=true)` **不增加 delivery-count**、不触发 limit（4.2 及更早 nack 也计入）；`basic.reject(requeue=true)` 才增加。正确做法是有限重试 + 延迟 + DLX。

**Q10：延迟重试怎么做？**
TTL + DLX（注意队头阻塞与死信重发无 confirm）、延迟插件（`x-delayed-message`）、4.3+ quorum 原生 delayed retry（推荐，线性退避、不重写消息）。4.4 还支持生产者用 `x-opt-delivery-time`。Spring 用 `RetryInterceptor` + `MessageRecoverer`，不是 Kafka 的 `DefaultErrorHandler`。

**Q11：Spring 的 acknowledgeMode=AUTO 是自动 ack 吗？**
不是。`AUTO` 是「容器在监听器正常返回后替你 ack」，broker 侧仍是手动模式；真正等于 broker autoAck 的是 `NONE`。`AUTO` + 默认 `defaultRequeueRejected=true` 会在异常时立即回队、容易热循环，生产要设 false 并配重试/DLX。

**Q12：RabbitMQ 能实现 exactly-once 吗？**
协议层不能。confirm 和 consumer ack 互不知情，没有消费者事务，也没有跨系统原子提交。能做的是 at-least-once + 消费端幂等，得到效果上的 exactly-once。

**Q13：quorum queue 和 classic queue 怎么选？**
核心链路、不能丢的选 quorum（多副本、多数派 confirm、delivery limit、delayed retry、consumer timeout）；可容忍故障丢失、追求低延迟的普通消息用 classic。quorum 的代价是复制延迟、磁盘/内存开销、少数派故障时不可用。

**Q14：生产端 confirm 一直不返回怎么排查？**
先看连接是否 blocked（资源告警）、队列 leader 是否在选举、磁盘 fsync 是否变慢、是否根本没开 confirm；再看客户端是否在等一个永远不会来的 ack（channel 已关闭但没处理 shutdown）。给 confirm 加超时，超时视为未知并重发。

**Q15：为什么说「confirm 全绿」仍可能丢消息？**
① 不可路由的消息也会 ack（没开 mandatory 就静默丢弃）；② confirm 只到「队列接受」，消费端 autoAck/ack 过早仍会丢处理。confirm 只是链条的一段。

---

## 12. 参考资料与源码锚点

### 12.1 官方文档

- Confirms：<https://www.rabbitmq.com/docs/confirms>
- Publishers：<https://www.rabbitmq.com/docs/publishers>
- Consumers：<https://www.rabbitmq.com/docs/consumers>
- Consumer Prefetch：<https://www.rabbitmq.com/docs/consumer-prefetch>
- Quorum Queues：<https://www.rabbitmq.com/docs/quorum-queues>
- Queue Length Limit：<https://www.rabbitmq.com/docs/maxlength>
- Dead Letter Exchanges：<https://www.rabbitmq.com/docs/dlx>
- RabbitMQ 4.3 / 4.4 Highlights：<https://blog.rabbitmq.com/blog/2026/04/23/rabbitmq-4.3-release>、<https://blog.rabbitmq.com/blog/2026/10/20/rabbitmq-4.4-release>
- Release Information：<https://www.rabbitmq.com/release-information>
- Spring AMQP Reference：<https://docs.spring.io/spring-amqp/reference/>

### 12.2 源码锚点

| 锚点 | 位置 | 用途 |
| --- | --- | --- |
| `rabbit_channel:handle_method/3` `#'basic.ack'{}` | `deps/rabbit/src/rabbit_channel.erl` L1375-1385 | 消费 ack 收集、`multiple`、事务分支 |
| `rabbit_channel:handle_method/3` `#'basic.nack'{}` | 同文件 L1364-1373 | requeue / settle 分支 |
| `rabbit_channel:handle_method/3` `#'basic.qos'{}` | 同文件 L1554-1608 | prefetch 设置、global 处理 |
| `rabbit_channel:handle_method/3` `#'confirm.select'{}` | 同文件 L1781-1786 | confirm 与 tx 互斥（confirm 方向） |
| `rabbit_channel:handle_method/3` `#'tx.select'{}` | 同文件 L1744-1751 | confirm 与 tx 互斥（tx 方向） |
| `rabbit_channel:send_confirms/3`、`send_nacks/3` | 同文件 L2369-2392 | broker 侧 confirm/nack 帧的合并发送 |
| `rabbit_queue_consumers` 导出 `record_ack/3`、`process_credit/5`、`deliver/5` | `deps/rabbit/src/rabbit_queue_consumers.erl` L10-17 | prefetch credit 与 ack 计数 |
| `rabbit_amqqueue:basic_consume/12` | `deps/rabbit/src/rabbit_amqqueue.erl` L1911-1917 | 消费注册入口 |
| `Channel#confirmSelect` / `#waitForConfirms` / `#waitForConfirmsOrDie` | rabbitmq-java-client `Channel.java` L1339 / L1355 / L1375 | 客户端 confirm API |
| `Channel#basicAck` / `#basicNack` / `#basicQos` / `#addConfirmListener` | 同文件 L801 / L817 / L213、L228、L241 / L136 | 客户端 ack 与 prefetch API |
| `ConfirmListener#handleAck` / `#handleNack` | `ConfirmListener.java` L30-33 | confirm 回调签名 |
| `ReturnListener#handleReturn` | `ReturnListener.java` L29-35 | return 回调签名 |
| `ChannelN#waitForConfirms` / `#finishProcessShutdownSignal` | `impl/ChannelN.java` L219-245 / L310-318 | channel 关闭时 confirm 行为 |
| `RabbitTemplate#setConfirmCallback` / `#setReturnsCallback` / `#setMandatory` | spring-amqp `RabbitTemplate.java` L494 / L504 / L515 | Spring confirm/return 配置 |
| `RabbitTemplate.ConfirmCallback#confirm` | 同文件 L2856-2864 | `(correlationData, ack, cause)` 签名 |
| `CachingConnectionFactory#setPublisherConfirmType` / `#setPublisherReturns` | `CachingConnectionFactory.java` L422 / L404 | 连接工厂 confirm/return 开关 |
| `AbstractMessageListenerContainer#DEFAULT_PREFETCH_COUNT` | `AbstractMessageListenerContainer.java` L114 | Spring 默认 prefetch=250 |
| `AcknowledgeMode` | `spring-amqp/core/AcknowledgeMode.java` | NONE=broker autoAck、AUTO=容器代 ack、MANUAL=业务 ack |

### 12.3 未核实项

- broker 侧「consumer prefetch 的数字默认值」：官方只明确 `0 = no limit`，没有给出配置表中的数字默认；本文按「不调用 `basic.qos` 即无限制」表述。
- classic queue 的 fsync 批量间隔来自官方文档的「a few hundred milliseconds」，未逐行核对 Erlang 源码。
- Spring AMQP 4.x 与 3.2 可能有细微 API 差异；文中以 `main` 分支源码为准，行号会漂移。4.4.0 于 2026-10-20 发布（GitHub release 页标注 10-19）。

---

## 附：一页速记

1. **三种语义**：RabbitMQ 只给 at-most-once / at-least-once；exactly-once 靠「至少一次 + 幂等」在效果上逼近。
2. **六个丢失点**：L1 生产未确认、L2 不可路由、L3 内存态、L4 落盘窗口、L5 自动 ack、L6 ack 过早。
3. **confirm**：`confirm.select` 后序号从 1 开始；`basic.ack/nack` + `multiple`；只证明 broker 处理完这次 publish。
4. **confirm 不等于入队**：不可路由也会 ack；必须 `mandatory=true` + `ReturnListener`（return 先于 ack）。
5. **nack**：负责队列的 Erlang 进程内部错误；队列溢出 `reject-publish` 也会 nack；不是「队列非持久化」。
6. **confirm vs tx**：同一 channel 互斥；事务同步、批量、吞吐降约 250 倍；生产用 confirm。
7. **持久化三件套**：exchange durable + queue durable + `delivery_mode=2`，缺一不可。
8. **quorum vs classic**：quorum 多数派接受后 confirm，默认 delivery-limit 20；classic 单副本、批量 fsync。
9. **消费 ack**：`basic.ack` / `basic.nack(multiple,requeue)` / `basic.reject(requeue)`；必须同一 channel；重复 ack 报 unknown delivery tag。
10. **自动 ack**：写入 TCP 即删除，消费者崩溃就丢；官方称 unsafe；且 autoAck 下没有 unacked 计数、prefetch 不生效。
11. **channel 关闭**：未 ack 消息自动回队，`redelivered=true`；故障发现需要时间。
12. **prefetch**：0=无限制（默认不调用即 0）；生产 100~300；per-consumer 而非 per-channel；global 4.3 弃用；Spring 默认 250。
13. **Spring ack 模式**：AUTO=容器代 ack（默认），MANUAL=业务 ack，NONE=broker autoAck（危险）。
14. **requeue 死循环**：4.3+ 下 `basic.nack(requeue=true)` 不计 delivery-count、不触发 limit，reject/连接断开才计；4.2 及更早 nack 也计。
15. **延迟重试**：TTL+DLX、延迟插件、4.3 quorum delayed retry（`min(min_delay×delivery_count,max_delay)`）；4.3 消费端可在 modified outcome 覆盖延迟，4.4 生产端可用 `x-opt-delivery-time` 指定投递时间。
16. **Spring 重试**：`RetryInterceptorBuilder` + `MessageRecoverer`；`DefaultErrorHandler` 是 Kafka 的，别混。
17. **消费幂等**：业务唯一键 + 去重表同事务 + 状态机；键用订单号/事件类型，不用 deliveryTag/messageId。
18. **正确顺序**：业务事务提交 → ack；失败 → nack(requeue=false) → DLX；重试 → 延迟 + 有限次 + 幂等。
19. **兜不住**：磁盘损坏、分区期间未知、ack 后业务失败、DLQ 无人处理；最后一道防线是落库 + 幂等 + 对账。
20. **一句话**：confirm 管「broker 接没接」，return 管「路由到没到」，持久化管「重启还在不在」，ack 管「业务做没做完」；四段各自成立才是 at-least-once，重复永远是它的影子。

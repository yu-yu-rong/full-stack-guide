# RabbitMQ 常见面试题总结

> 一句话概括：RabbitMQ 面试考的从来不是"会不会 `basicPublish`"，而是"你能不能讲清 **AMQP 的 exchange/binding 路由模型 + Erlang 进程与 credit 流控 + 三类队列（classic/quorum/stream）** 如何共同决定**消息去哪、会不会丢、堆不堆得起、坏了怎么恢复**，以及这些机制各自的边界与代价"。

预计阅读时间：大约 95 分钟

本文以 **RabbitMQ 4.4（2026-10-20 发布，当前补丁 4.4.1）** 为版本基线。4.x 是当前主线：4.0（2024-09）原生支持 AMQP 1.0、移除经典镜像队列；4.1（2025-04）优化 quorum queue 读路径；4.2（2025-10）Khepri 成为新集群默认元数据存储；4.3（2026-04）Khepri 成为唯一元数据存储、quorum queue 32 级严格优先级与 delayed retry；4.4 补上原生延迟消息、deferred message 与 AZ-aware 副本放置。旧 3.x 的行为只在对比时出现，并明确标注"3.x 时代"。

按面试真实提问顺序组织：基础认知 → 架构与流转 → 交换机与路由 → 队列与存储 → 可靠性 → 流控与集群 → TTL/死信/延迟 → 运维与选型 → 版本演进 → 快问快答 → 答题模板。每题给「一句话结论 + 展开要点 + 追问方向」，并主动写边界。

---

## 0. 怎么用这篇文档

### 0.1 答题四段式

面试官问"RabbitMQ 怎么保证消息不丢"，只答"持久化 + ack"只能拿 30 分——那只覆盖存储一段，漏了路由与重复。

| 层次 | 内容 | 作用 |
| --- | --- | --- |
| ① 结论 | 一句话给出判断 | 让面试官知道你有整体认知 |
| ② 机制 | 关键实现原理，2~4 个点 | 证明不是背的 |
| ③ 边界 | 什么时候不成立 / 代价是什么 | **区分中级和高级的分水岭** |
| ④ 实践 | 项目里怎么用、踩过什么坑 | 把知识变成经验 |

完整示例答案：

> RabbitMQ 没有单个"不丢"开关，它把可靠性拆成**生产、路由、存储、消费**四段。
>
> **生产端**：exchange/queue 声明为 durable，消息 `delivery_mode=2`；开 publisher confirm，拿到 `basic.ack` 才算成功，`basic.nack` 或超时重发（或落本地消息表）；同时开 `mandatory`，让"路由不到任何队列"的消息以 `basic.return` 回来，而不是被静默丢弃。
> **Broker 端**：用 quorum queue（3 副本 Raft），confirm 在多数派副本落盘后才返回；classic queue 在 4.x 已不再复制，节点挂了这个队列就没了。
> **消费端**：关 `autoAck`，业务处理成功再 `basicAck`；失败 `basicNack(requeue=false)` 进 DLX/重试队列；`basicQos` 限制在途条数，避免一次推太多、崩溃后大面积重投。
>
> **边界**：confirm 只证明"队列收下了"，不证明消费者处理成功；重复是必然的（响应丢失重发、连接断开 redelivery、分区恢复重放），必须业务幂等；三副本同时故障、DLX 目标队列不可用、消费端"处理成功但事务回滚"都兜不住，核心链路要有对账。我们线上是"quorum 3 + confirm + mandatory + 手动 ack + 幂等表 + 日终对账"，而不是只调两个参数。

### 0.2 面试官的四个考察层次

| 层次 | 典型问法 | 期望 |
| --- | --- | --- |
| 会不会用 | exchange/queue/binding 是什么，四种交换机区别，confirm 与 ack 怎么写 | 知道 AMQP 模型与基本 API |
| 懂不懂原理 | 消息怎么路由、为什么一个队列只有一个 Erlang 进程、quorum queue 为什么用 Raft | 讲清路由、进程模型与复制协议 |
| 能不能扛事 | 消息丢了/重了/堆了怎么查，内存告警为什么发布被 block | 有排查路径、配置组合与预案 |
| 有没有判断力 | 该用 RabbitMQ 还是 Kafka/RocketMQ，4.x 该不该升级、镜像队列为什么删 | 能说"不该用"与迁移代价 |

### 0.3 阅读路线

| 读者 | 建议章节 |
| --- | --- |
| 初级（1 年内） | 1、2.1~2.2、3.1~3.3、5.1~5.5、10 快问快答 |
| 中级（1~3 年） | 3 全部、4 全部、5.6~5.9、6.1~6.3、7 全部 |
| 高级（3 年+） | 2.4~2.6、6.4~6.8、8.1~8.5、9 版本演进 |
| 选型/架构 | 1.2、1.5、4.1、6.7、8.4~8.6，重点看每节"边界"段 |

### 0.4 本主题文档与目录

本主题按「一份总结 + 若干专题」组织，细节见下表（新增专题后请同步补充，并在专题开头加回本文链接）：

| 文档 | 内容 |
| --- | --- |
| [RabbitMQ 架构与 AMQP 模型](amqp-model-and-architecture.md) | Connection/Channel/vhost、Erlang 进程模型、插件、AMQP 1.0、Khepri、消息全链路 |
| [RabbitMQ 交换机类型与路由机制](exchanges-and-routing.md) | 四种 exchange、绑定匹配、默认/备用交换机、一致性哈希、路由性能 |
| [RabbitMQ 队列类型与存储：classic、quorum 与 stream](queue-types-and-storage.md) | 三类队列对比、Raft 复制、消息存储与索引、优先级、惰性队列 |
| [RabbitMQ 可靠性：Confirm、Ack 与投递语义](reliability-and-delivery-semantics.md) | confirm/return、ack/nack、prefetch、持久化、事务 channel、幂等 |
| [RabbitMQ 流控、集群与高可用](flow-control-cluster-and-ha.md) | credit flow、内存/磁盘告警、集群与分区、quorum 部署、federation/shovel |
| [RabbitMQ TTL、死信、延迟与优先级](ttl-dlx-delay-and-priority.md) | TTL、DLX、延迟三种实现、优先级、毒丸消息 |
| [RabbitMQ 运维排查、版本演进与选型](operations-selection-and-version-evolution.md) | 监控指标、故障排查、性能调优、MQ 对比、4.x 演进与升级 |
| [interview-high-frequency.md](interview-high-frequency.md) | 高频面试题速记（80% 场景版）：只收约 80% 面试场景的高频题，面试前 15 分钟速览 |

本文目录：

1. 基础认知
2. 架构与消息流转
3. 交换机与路由
4. 队列类型与存储
5. 可靠性
6. 流控与集群
7. TTL、死信、延迟与优先级
8. 运维与选型
9. 版本演进（加分项）
10. 快问快答 40 题
11. 面试答题模板与反问
12. 参考资料

---

## 1. 基础认知

### 1.1 RabbitMQ 是什么

**结论**：RabbitMQ 是**以 AMQP 模型为核心的传统消息代理（broker）**：生产者把消息发给 **exchange**，exchange 按 **binding + routing key** 把消息路由到一个或多个 **queue**，消费者从 queue 拉取（`basic.consume` 是服务端推送的封装）并逐条确认。它把"路由"做成了一等公民，把"投递状态"记在 broker 上——这与 Kafka 的日志模型、RocketMQ 的 CommitLog 模型是三条不同的路。

**追问：RabbitMQ 是推还是拉？**
协议层是**拉**（consumer 发 `basic.consume` 注册后，broker 按 credit/prefetch 主动 `basic.deliver`），客户端表现为"推"。本质是 broker 在消费者允许的在途窗口内推送，窗口满了就停——所以既有低延迟，又不会无限压垮慢消费者。

### 1.2 与 Kafka / RocketMQ 的定位差异

| 维度 | RabbitMQ 4.4 | Kafka 4.x | RocketMQ 5.x |
| --- | --- | --- | --- |
| 核心模型 | exchange/binding 路由 + queue | 分区提交日志 + 消费组 | CommitLog + ConsumeQueue |
| 投递单位 | 单条消息、逐条 ack | 分区 offset（批量提交） | 队列 offset / 消息级 ack（POP） |
| 吞吐量级 | 万级/s（单节点，强依赖队列数与消息大小） | 百万级/s | 十万级/s |
| 延迟 | 微秒~毫秒 | 毫秒~几十毫秒 | 毫秒 |
| 路由能力 | **最强**：direct/topic/fanout/headers、AE、一致性哈希 | 弱：按 key 选分区 | 中：Tag/SQL92 |
| 堆积能力 | 弱~中：受内存/流控约束，quorum 落盘但吞吐随堆积下降 | 强 | 强 |
| 重放 | 不支持（消费即删） | 支持 seek | 有限（按位点重置） |
| 延迟消息 | 4.4 原生（quorum）；此前靠 TTL+DLX/插件 | 无原生 | 原生（任意时间） |
| 事务消息 | 无（只有 AMQP 事务 channel，语义不同） | 仅 Kafka 内部 | 半消息 + 回查 |
| 典型场景 | 企业集成、任务队列、复杂路由、RPC 回复 | 日志/埋点/CDC/流处理 | 交易/支付/履约 |

**一句话选型**：**要"消息怎么走"选 RabbitMQ，要"消息存多久、多快"选 Kafka，要"业务消息全家桶"选 RocketMQ。** 详见 [Kafka 总结](../kafka/summary.md) 与 [RocketMQ 总结](../rocketmq/summary.md)。

**追问：RabbitMQ 吞吐为什么上不去？**
三个结构原因：① **一个队列一个 Erlang 进程**，单队列处理能力受单核上限约束；② 每条消息要经过 exchange 路由、queue 进程、消息存储多跳，逐条 confirm/ack 有协议开销；③ quorum queue 每条写入要走 Raft 多数派，副本越多吞吐越低。堆吞吐要靠**多队列 + 多节点**水平扩，而不是把单队列调快。

### 1.3 AMQP 0-9-1 核心概念速查

| 概念 | 含义 | 一句话备注 |
| --- | --- | --- |
| Connection | 客户端到 broker 的 TCP 连接（可 TLS） | 一条连接一个 reader/writer 进程 |
| Channel | 连接上的逻辑多路复用通道 | 大多数 API 的操作单位；**非线程安全** |
| vhost | 虚拟主机，逻辑隔离 Namespace | 有独立权限、exchange/queue 不跨 vhost |
| Exchange | 接收发布、按规则路由的实体 | 不存消息（除内部实现），路由失败即丢 |
| Queue | 存消息的实体 | 单队列单 Erlang 进程，FIFO |
| Binding | exchange 到 queue 的绑定规则 | 可带 binding key / arguments |
| Routing Key | 发布时带的路线字符串 | exchange 类型决定怎么用它匹配 |
| Consumer | 订阅队列的客户端 | 同一队列可多消费者竞争 |
| Consumer Tag | 消费者在 channel 内的标识 | `basic.cancel` 用它取消 |
| Delivery Tag | 投递在 channel 内的递增序号 | ack/nack 必须同一 channel |
| Frame | AMQP 的传输单元 | method/header/body/heartbeat |

**追问：Channel 为什么不是线程安全的？**
一个 channel 内的 delivery tag、confirm 序号、事务状态都是**有状态且递增**的；多线程并发 publish/ack 会打乱序号与帧顺序。正确做法是"一线程一 channel"或加锁，连接可以共享，channel 不要共享。

### 1.4 为什么用 MQ 及代价

**结论**：解耦、异步、削峰三件套；RabbitMQ 额外提供**复杂路由**（一个消息按 header/topic 扇出到多队列）、**逐条确认与重投**、**DLX 失败兜底**——这些是它相对日志型 MQ 的差异化价值。

| 价值 | 典型用法 | 代价 |
| --- | --- | --- |
| 解耦 | 订单事件按 topic 路由给积分/库存/风控 | 多一个强依赖；链路排查跨系统 |
| 异步 | 主流程写库 + 发消息，短信/报表异步 | 最终一致窗口，要补偿 |
| 削峰 | 突发流量先入队列，消费者按能力拉 | 堆积会触发流控/告警，容量要规划 |
| 路由 | 一个事件按 `order.created.cn` 扇出多队列 | 绑定关系变成需要治理的"拓扑代码" |
| 失败兜底 | nack → DLX → 重试队列 → 人工 | DLX 本身可能失败，需要监控 |

**边界（必须主动说）**：引入 MQ 换异步与解耦，代价是**可用性多一个依赖点、一致性退到最终一致、消息可能重复/乱序**。RabbitMQ 还多一层代价：**broker 要维护每个队列的投递状态与索引**，这既是它路由/确认能力的来源，也是它堆积能力弱于 Kafka 的根因。能不用就不用；用了就要有幂等 + 对账 + 堆积告警。

### 1.5 适用与不适用场景

**适合**：

- 业务事件分发：一个订单事件按路由键扇出到多个下游；
- 任务队列：图片处理、邮件发送、报表生成，要求逐条确认与失败重试；
- RPC 回复队列：`reply_to` + `correlation_id` 的请求-响应模式；
- 企业集成：AMQP/MQTT/STOMP 多协议接入，和现有系统对接。

**不适合 / 要三思**：

- **TB 级日志/埋点管道**：Kafka 的批量、压缩、分层存储成本低一个量级；
- **需要重放/流处理**：RabbitMQ 消费即删（stream 例外，但生态不如 Kafka）；
- **海量堆积**：RabbitMQ 为"快速清空"设计，百万级堆积会显著拖慢消费与恢复；
- **严格全局顺序**：单队列才有 FIFO，多队列并行即无序；
- **把 MQ 当数据库/审计日志**：消息被 ack 后就删除，不留历史。

---

## 2. 架构与消息流转

### 2.1 Erlang/OTP 进程模型

**结论**：RabbitMQ 用 Erlang 的**轻量进程**做并发单元：**每个连接一个 reader 进程 + 一个 writer 进程，每个 channel 一个进程，每个队列一个进程**，消息存储另有共享进程。进程之间不共享内存，只靠消息传递与 **credit（信用）** 做背压。BEAM 默认为每个 CPU 核一个 scheduler，进程按 reduction 抢占，所以"一个进程"大致等于"一个核的处理能力"。

```mermaid
flowchart LR
    P["Publisher"] -->|AMQP 帧| R["Connection reader 进程"]
    R -->|credit| C1["Channel 进程"]
    C1 -->|credit| Q["Queue 进程<br/>（单队列串行）"]
    Q -->|credit| MS["Message store / 磁盘"]
    MS -.->|grant| Q
    Q -.->|grant| C1
    C1 -.->|grant| R
    Q -->|basic.deliver| C2["Channel 进程（消费者）"]
    C2 -->|basic.ack| Q
```

关键推论：

- **单队列吞吐有天花板**：队列进程串行处理入队/出队，一个队列吃不满多核；要并行就拆队列（按业务 key 分片），不是调大线程数；
- **一个慢队列会拖住整条连接**：reader 进程不认识 channel，只要下游任一队列不授信，整条连接的读就被阻塞——这就是"生产和消费分开连接"的工程理由；
- **进程邮箱会吃内存**：下游跟不上时消息堆在邮箱，内存告警本质上是在保护 BEAM 不被邮箱撑爆。

**追问：为什么不用 Java 线程模型？**
Erlang 进程创建成本极低（KB 级）、调度由 VM 接管、崩溃隔离（一个队列进程挂了不影响其他队列），适合"数万连接 + 数十万队列"的并发形态；代价是单进程无法利用多核，且生态/调试工具与 JVM 不同。

### 2.2 vhost 与权限

**结论**：vhost 是**逻辑隔离单元**：每个 vhost 有独立的 exchange、queue、binding、policy、权限；用户对 vhost 内的资源有 configure/write/read 三种权限，用正则匹配资源名。连接时必须指定 vhost（默认 `/`）。

| 权限 | 覆盖操作 |
| --- | --- |
| configure | 声明/删除 exchange、queue，修改 policy |
| write | 向 exchange 发布消息 |
| read | 从 queue 消费、`basic.get` |

要点：DLX 要求对源队列有 read、对目标 exchange 有 write，声明队列时校验；跨 vhost 不能绑定，跨 vhost 复制只能靠 shovel/federation；多租户用 vhost 隔离比多集群便宜，但**故障域仍共享**（同一节点内存/磁盘告警会影响所有 vhost）。

**追问：vhost 能当租户隔离的银弹吗？**
不能。vhost 只隔离命名空间与权限，不隔离 CPU、内存、磁盘、连接数；一个租户打满内存，全节点发布都会被 block。真隔离要拆集群或用配额（`rabbitmqctl set_vhost_limits`）。

### 2.3 插件体系

**结论**：RabbitMQ 的能力大量以**插件**形式提供：协议（AMQP 1.0 已在 4.0 进核心、MQTT 3.1/3.1.1/5.0 自 3.12 起原生、STOMP 4.4 原生）、管理（`rabbitmq_management`）、federation/shovel、延迟消息（`rabbitmq_delayed_message_exchange`，已归档）、一致性哈希（`rabbitmq_consistent_hash_exchange`）等。插件用 Erlang 编写，跑在同一个 BEAM 里，**故障域与 broker 相同**。

要点：`rabbitmq-plugins enable/disable/list` 管理；运行时 `rabbitmq-plugins enable/disable` 逐节点生效，通常无需重启（改动 `enabled_plugins` 文件或涉及监听器的插件除外）；插件版本必须与 broker 版本匹配；第三方插件质量参差，升级前要验证。4.x 的趋势是**把常用插件收进核心**（AMQP 1.0、STOMP），减少"插件版本地狱"。

**追问：插件会不会成为性能瓶颈？**
会。插件与 broker 同进程，同步回调会占 scheduler；例如延迟消息插件把消息存在本地表里，量大时既吃内存又拖慢路由。选型时要问"这个能力是核心还是插件"，插件的可靠性通常低于核心路径。

### 2.4 一条消息从 publish 到 deliver 的全链路

```mermaid
sequenceDiagram
    participant P as Producer
    participant C as Connection/Channel
    participant E as Exchange
    participant Q as Queue 进程
    participant S as Message Store
    participant C2 as Consumer Channel
    P->>C: basic.publish(exchange, routingKey, props, body)
    C->>E: 路由：查 binding 表
    alt 路由到 N 个队列
        E->>Q: 入队（每队列一份）
        Q->>S: 持久化（delivery_mode=2）
        S-->>Q: 落盘/多数派确认
        Q-->>C: 入队完成
    else 路由不到
        E-->>C: 无队列（mandatory 则 basic.return）
    end
    C-->>P: basic.ack（confirm 模式）
    C2->>Q: basic.consume / basic.get
    Q-->>C2: basic.deliver(deliveryTag, redelivered)
    C2->>Q: basic.ack / basic.nack / basic.reject
```

要点：

- **路由发生在 exchange**，exchange 不存消息；路由到 N 个队列就有 N 份拷贝（"一份消息扇出多队列"是逻辑概念，物理上是复制）；
- **confirm 的时机**是"所有目标队列都接受了"：持久化消息要等落盘/多数派，未路由消息在 exchange 确认无法路由后立即 ack；
- **deliver 受 prefetch 限制**：消费者在途未 ack 达到 `basic.qos` 上限就停止投递；
- **ack 之后消息才删除**：未 ack 的连接断开，消息重新入队并标记 `redelivered=true`。

**追问：一条消息扇出到 100 个队列，代价是什么？**
100 次入队、100 份存储（持久化时）、100 份网络投递；confirm 要等 100 个队列都接受。扇出是 RabbitMQ 的强项也是它的放大器：**队列数直接决定写放大**，大扇出场景要评估磁盘与 confirm 延迟。

### 2.5 AMQP 1.0 与 AMQP 0-9-1 的差异

**结论**：4.0 起 **AMQP 1.0 是核心协议并默认启用**（不再是插件）。两者不是版本升级关系，而是**两套不同的编程模型**：0-9-1 以 exchange/queue/binding 为中心；1.0 以 container/session/link 为中心，用"节点地址 + 源/目标"表达路由，**没有 exchange 概念**（RabbitMQ 把地址映射到 exchange/queue）。

| 维度 | AMQP 0-9-1 | AMQP 1.0 |
| --- | --- | --- |
| 模型 | connection/channel/exchange/queue/binding | connection/session/link（sender/receiver） |
| 路由 | exchange 类型 + routing key | 目标地址（node address），由 broker 解释 |
| 流控 | `basic.qos` prefetch + 内部 credit | **link credit**、drain、echo，逐 link 精细控制 |
| 确认语义 | ack/nack/reject | accepted/rejected/released/modified |
| 消息属性 | headers/properties | properties + application-properties + **message annotations** |
| 扩展能力 | 靠 headers 约定 | filter expressions、modified outcome、delayed/deferred（4.4） |
| 客户端 | Java client 5.x、Spring AMQP、amqplib 等 | 官方 1.0 客户端、Qpid JMS、rhea 等 |

要点：1.0 的 **modified outcome** 让消费者在返回消息时携带注解（4.3 的 delayed retry、4.4 的 deferred 就建立在它上面）；1.0 的 **link credit** 比 0-9-1 的 channel 级 prefetch 更细，天然支持"每个订阅独立限流"；4.4 还加了 **connection uniqueness（同一 container ID 在 vhost 内唯一）**。

**边界**：两套协议**共享同一套 exchange/queue 存储**，但客户端 API 不通用；0-9-1 的 `basic.qos(global=true)` 在 4.3 起默认禁用；1.0 的部分高级特性（如 filter expressions）只在 stream 上可用。选客户端时先确认协议，不要假设"AMQP 1.0 客户端能直接用 0-9-1 的 exchange 语义"。

**追问：新项目该用 1.0 还是 0-9-1？**
看客户端生态：Java/Spring 生态 0-9-1 最成熟；需要 JMS、跨厂商互操作、细粒度流控、message annotations 时选 1.0。两者可以共存，同一个 vhost 里 0-9-1 生产的消息 1.0 也能消费（都落到 queue）。

### 2.6 Khepri 元数据存储

**结论**：RabbitMQ 的元数据（vhost、exchange、queue、binding、user、policy）存在 **Khepri** 里——一个基于 **Raft** 的分布式数据库。**4.2 起新集群默认 Khepri，4.3 起是唯一支持的元数据存储**，Mnesia 被移除。

为什么换：

| Mnesia 的问题 | Khepri 的解法 |
| --- | --- |
| 网络分区时容易不一致，要靠 `pause_minority`/`autoheal` 等策略人工取舍 | Raft 多数派，分区时只有多数派侧可写，语义确定 |
| 高并发事务抢同一把库锁，出现人为延迟 | 事务串行执行，无库锁，并发下更可预测 |
| 与 quorum queue/stream 的复制语义割裂 | 三者统一用 Raft，故障行为一致 |

要点：元数据变更（声明队列、建 binding）需要**多数派在线**；集群节点数建议奇数（3/5/7）。升级路径是 **3.13 保持 Mnesia → 升 4.0/4.1/4.2 → 在 4.2 启用 `khepri_db` feature flag → 升 4.3**；不要在 3.13 启用实验性 Khepri（这样的集群不能原地升 4.0，只能蓝绿），也不要等到 4.3 启动时才被动迁移（有停机风险）。

**追问：Khepri 会不会成为写瓶颈？**
会——所有元数据变更都走 Raft 日志，声明/删除队列的频率远低于消息写入，通常不是瓶颈；但"频繁建删临时队列"（如 RPC 回复队列）会放大元数据写，工程上要用 `x-expires`/复用队列，而不是每个请求建一个。

---

## 3. 交换机与路由

### 3.1 四种 exchange

| 类型 | 路由规则 | 典型用法 | 代价 |
| --- | --- | --- | --- |
| direct | routing key **完全相等**才投递 | 按事件类型/租户精确分发 | 绑定多时要维护 key 命名 |
| fanout | **忽略** routing key，投给所有绑定队列 | 广播、缓存刷新、多下游扇出 | 队列数 = 写放大 |
| topic | routing key 按 `.` 分段，`*` 匹配一段、`#` 匹配零或多段 | `order.created.cn`、`log.*.error` | 通配符滥用会放大匹配与扇出 |
| headers | 按消息 headers 匹配，`x-match=all/any` | 多维属性路由（region、type、version） | 比 topic 慢，headers 不能太大 |

**结论**：选型顺序是 **direct → topic → fanout → headers**：能用精确 key 就别用通配，能用通配就别用 headers；headers 是"路由键表达不了多维条件"时的补充，不是默认选择。

**追问：topic 的 `*` 和 `#` 到底怎么算？**
routing key 以 `.` 分段：`*` 恰好匹配**一个**词，`#` 匹配**零个或多个**词。`order.*` 匹配 `order.created` 不匹配 `order.created.cn`；`order.#` 两者都匹配。绑定 key 里 `#` 放中间也可以（`a.#.z`），但匹配成本更高。

### 3.2 默认交换机与默认绑定

**结论**：每个 vhost 有一个**无名默认 exchange（名字是空字符串 `""`）**，类型是 direct，**自动与所有队列建立隐式绑定**，binding key 等于队列名。发布到 `""` 且 routing key 为 `order.q`，消息直接进 `order.q`。

要点：默认 exchange **不能显式绑定/解绑，不能删除**；它存在的意义是"点对点直发"，省掉声明 exchange；很多框架（包括 Spring AMQP 的 `convertAndSend("queueName", msg)`）就是走默认 exchange。代价是**路由逻辑隐式化**：队列改名、删队列，消息就静默丢失（不开 mandatory 时）。

**追问：生产环境该不该用默认 exchange？**
小规模、点对点可以用；中大型系统建议显式声明 exchange + binding，把拓扑写进代码/配置，否则"消息去哪了"无法从 exchange 配置里看出来，排障只能猜。

### 3.3 绑定与 routing key 匹配

**结论**：binding 是 `(exchange, queue, binding key, arguments)` 四元组；**同一队列可以绑定同一 exchange 多次**（不同 key），路由时按 key 命中一次还是多次取决于 key 是否重复。发布时的 routing key 由生产者指定，exchange 只负责匹配，**不修改消息**。

要点：

- direct：binding key 与 routing key 字符串相等；topic：按词匹配，binding key 可含 `*`/`#`；
- 一个消息可以命中多个 binding，**每个命中的队列各收一份**。

**追问：绑定关系存在哪、改绑定要重启吗？**
存在元数据存储（Khepri）里，路由表由元数据构建；RabbitMQ **没有 per-exchange 进程**，路由在 channel 进程内执行。`queue.bind`/`queue.unbind` 立即生效，不需要重启，但高频绑定/解绑会产生元数据写与路由表重建，别在热路径上做。

### 3.4 Alternate exchange（备用交换机）

**结论**：给 exchange 声明 `alternate-exchange` 参数（或 policy），**路由不到任何队列的消息**会转投 AE，而不是被丢弃。AE 可以是任意类型，形成"主路由失败 → 兜底路由"的两级结构，常用于"未路由消息进审计/告警队列"。

要点：AE 只在**主 exchange 一个队列都没命中**时触发；AE 自己再路由失败，消息才真正丢弃（除非 AE 也配了 AE，但不建议链式）；开了 `mandatory` 时，消息若被 AE 接住，就**不会**再 `basic.return`；AE 的名字拼错不会报错，消息会被静默丢弃。

**追问：AE 和 mandatory 怎么选？**
AE 是"拓扑级兜底"，适合把所有未路由消息收进一个队列做审计/补偿；mandatory 是"单条消息级兜底"，适合生产者想知道"这条没路由到"。两者可以并用：AE 接住的不再 return，没配 AE 的才 return。

### 3.5 一致性哈希交换机

**结论**：`rabbitmq_consistent_hash_exchange` 插件提供 `x-consistent-hash` 类型：按 **routing key 的哈希**把消息分布到绑定队列，binding key 是**权重**（字符串数字），用于"同一 key 固定到同一队列"的分片/有序场景。4.4.0 起核心还内置了 `x-modulus-hash`（从 `rabbitmq_sharding` 插件移入），减少对插件的依赖。

要点：哈希环在**队列增减时会重分布**，只有部分 key 迁移（一致性哈希的优点）；权重控制队列在环上占的 **bucket** 数；它**不保证**全局顺序，只保证同 key 同队列；队列不可用时的路由行为取决于插件版本，可靠性仍由队列类型决定。

**边界**：不要把它当"分区副本"——它只做路由，不复制；队列本身是 classic 还是 quorum 决定可靠性；节点/队列变化期间会有短暂错位，消费端要能处理"同一 key 短暂落到两个队列"。

**追问：为什么不用普通 direct + 取模？**
`hash(key) % N` 在 N 变化时几乎全部 key 重映射；一致性哈希只迁移相邻区间，扩缩容成本低。代价是实现复杂、需要多个 bucket 缓解倾斜。

### 3.6 路由性能与边界

**结论**：路由是**内存操作**，通常不是瓶颈；真正的成本在"命中多少个队列"——**扇出数决定写放大与 confirm 延迟**。direct 用哈希索引，topic 用词法匹配（近似 trie），fanout 直接遍历绑定列表，headers 要逐条比较。

| 因素 | 影响 |
| --- | --- |
| 绑定数量 | 单 exchange 数万 binding 时，声明/删除与匹配都会变慢 |
| 扇出队列数 | 每个队列一份入队 + 存储 + 投递，线性放大 |
| 通配符复杂度 | `#` 越多匹配越贵，深层次 key 更贵 |
| AE 链 | 多一次路由查找，链越长越贵 |

**边界**：exchange 不持久化消息，**路由失败就是丢**（除非 AE/mandatory）；topic 的 `#` 不是正则，别拿它做复杂过滤；路由表变更（bind/unbind）会短暂阻塞该 exchange 的处理，热路径别频繁改拓扑。

**追问：一个大 fanout 和多个小 direct，哪个好？**
看下游是否需要"同一份消息给很多队列"。fanout 简单但写放大；多个 direct 让生产者显式选择目标，写放大可控但拓扑复杂。经验：**扇出超过几十个队列时，考虑 stream 或在上游做一次聚合**，别让 broker 复制几百份。

---

## 4. 队列类型与存储

### 4.1 三类队列对比

**结论**：4.x 只有三种队列：**classic（单机、非复制）、quorum（Raft 复制、持久化）、stream（追加日志、可重放）**。4.0 起**经典镜像队列被移除**，需要复制就用 quorum；**默认队列类型仍是 classic**（除非 vhost 级 `default_queue_type` 被覆盖），生产上要数据安全就得显式声明 `x-queue-type=quorum` 或把 vhost 默认设为 quorum。

| 维度 | classic | quorum | stream |
| --- | --- | --- | --- |
| 复制 | 无（4.0 起非复制） | Raft 多数派 | Raft 多数派 |
| 存储 | 索引 + 每队列/共享消息存储 | Raft 日志（全落盘） | 分段追加日志 |
| 消费语义 | 消费即删 | 消费即删 | **非破坏性**，按 offset 重读 |
| 优先级 | 0~255（建议 2~4 级） | 0~31 严格（4.3+） | 不支持 |
| TTL/DLX | 支持 | 支持（DLX at-least-once） | 不支持（用 retention） |
| 堆积能力 | 弱，内存/流控敏感 | 中，落盘但吞吐随堆积下降 | **强**，为大队列设计 |
| 内存告警 | 受影响 | 受影响 | 基本不受影响 |
| 典型场景 | 低延迟、可丢、临时队列 | 需要高可用的工作队列 | 大扇出、重放、日志型 |

**追问：默认队列类型到底是什么？**
**classic**。官方 4.4 文档原话是"Classic queues are the default queue type as long as the default queue type is not overridden for the virtual host"——不传 `x-queue-type` 会建出**非复制**的 classic 队列。网上"4.0 起默认 quorum"的说法是对"quorum 是推荐的复制队列"的误读。生产上要么显式声明 `x-queue-type=quorum`，要么把 vhost 默认改成 quorum（`rabbitmqctl add_vhost --default-queue-type quorum` 或 `default_queue_type = quorum`），并用 `rabbitmqctl list_queues name type` 核实存量队列。

### 4.2 classic queue 与 v2 存储

**结论**：classic 是"单机 FIFO + 磁盘索引"，4.x 使用 **v2 存储**：索引只存**段文件中的位置**，消息本体放在**每队列消息存储**（小消息）或 **vhost 共享消息存储**（大于嵌入阈值，默认 4096 字节）。它不复制，节点挂了队列就不可用。

要点：

- 短队列最多约 **2048 条**留在内存，超过后从磁盘按消费速率加载；
- 4.4 起共享存储新文件用 **`.sqs`** 格式，旧 `.rdq` 仍可读但不自动重写；**有 `.sqs` 文件的节点不能降级到 4.3**；
- 4.3 起**非 durable 且非 exclusive 的 classic 队列默认禁用**（transient exclusive 仍可用），要么 durable，要么 exclusive；
- `x-max-priority` 只对 classic 生效，每加一级优先级就多一个内部子队列，CPU/内存随级数上升。

**边界**：classic 的"快"建立在"不复制、少落盘"上；一旦要求节点故障不丢，就必须换 quorum，代价是 Raft 写入延迟与更低的单队列吞吐。

**追问：classic 还能用吗？**
能，但只适合"丢了可重建"的数据：临时 RPC 回复队列、低价值通知、缓存刷新。核心业务队列在 4.x 应该用 quorum，否则节点故障就是数据丢失。

### 4.3 quorum queue：Raft 复制队列

**结论**：quorum queue 是**每个队列一个 Raft 组**：一个 leader 处理读写，多个 follower 复制日志，**多数派落盘后才 confirm**；leader 挂了在多数派侧重新选举，通常几秒内恢复。默认 **3 副本**（`x-quorum-initial-group-size=3`），集群建议 3/5/7 个节点。

要点：

- **写入路径**：publish → leader 追加 Raft 日志 → 复制到多数派 → 提交 → confirm；读/ack 也走 leader；
- **成员管理**：可在线增删副本；新增副本先以 **non-voter** 追日志，追平后再转 voter，避免拖慢多数派；
- **delivery limit 默认 20**（4.0 起的破坏性变更）：消息被重新投递超过 20 次，进 DLX 或丢弃；4.3 起按 **delivery-count**（失败投递）而非 acquired-count 计数，`basic.nack(requeue=true)` 不再消耗额度，实现"无限重试"；
- **优先级**：4.3 起 0~31 严格优先级，始终启用，`x-max-priority` 被忽略；无 priority 的消息按 4 处理；
- **不支持 exclusive**，需要"单消费者"用 Single Active Consumer（SAC）；

**边界**：副本越多吞吐越低（每次写要多数派确认）；**2 节点集群没有容错**（多数派仍是 2，挂 1 个就不可写）；跨 AZ 部署时副本可能集中在同一 AZ（4.4 用 `quorum_queue.member_placement_tag` 按节点标签分散）；quorum 不是"无限堆积"方案，百万级堆积的消费与恢复会明显变慢。

**追问：quorum queue 的一条消息什么时候算"安全"？**
leader 收到、写入本地 Raft 日志、并复制到多数派（含 leader 在内）后才 commit 并 confirm。此时挂掉少数派节点不丢；挂掉多数派则队列不可写，但已 commit 的消息不会丢。

### 4.4 stream：追加日志与 super stream

**结论**：stream 是**持久化、复制的追加日志**，消费是**非破坏性**的：消费者按 offset 读，消息按 `max-age`/`max-length-bytes` 过期删除，可反复读、可从任意位置读。它补的是 RabbitMQ 最弱的"大扇出 + 重放 + 大堆积"。

要点：

- **retention**：`max-age`（如 `7D`）与 `max-length-bytes` 可组合，按段淘汰，至少保留一个含消息的段；段大小默认 **500MB**；
- **消费**：`x-stream-offset` 可取 `first`/`last`/`next`/具体 offset/时间戳/相对区间；消费必须设 prefetch，ack 作为推进 offset 的 credit；
- **协议**：专用 stream 协议性能最好；也可用 AMQP 0-9-1 当普通队列消费（要求手动 ack）、AMQP 1.0；
- **复制**：每个 stream 一个 leader + 多个 replica，confirm 在多数派复制后返回，但**不 fsync**（依赖页缓存），极端掉电可能丢最后一段（可从其他副本补）；
- **super stream**：3.11 起，把大 stream 分成多个分区 stream，用 direct exchange + binding 组织，客户端库屏蔽分区细节；分区数决定并行度。

**边界**：stream **不支持** TTL、DLX、优先级、exclusive、非持久化；不响应内存告警（因为几乎不用内存）；offset 跟踪只有 stream 协议插件提供；super stream 增加拓扑复杂度，不是默认方案。

**追问：stream 能替代 Kafka 吗？**
在"RabbitMQ 内做大扇出/重放"可以；但 Kafka 的分区 rebalance、Connect/Streams 生态、分层存储、百万级吞吐不是 stream 的强项。**同一套 broker 内解决路由 + 重放**是 stream 的价值，不是替代 Kafka。

### 4.5 持久化与消息索引

**结论**：RabbitMQ 的"持久化"是三层组合：**durable exchange + durable queue + `delivery_mode=2` 的消息**。缺一层都可能丢：exchange 不 durable 重启后绑定没了；queue 不 durable 重启后队列没了；消息不持久化，队列在但消息没了。

| 层 | 配置 | 作用 |
| --- | --- | --- |
| Exchange | `durable=true` | 重启后 exchange 与 binding 还在 |
| Queue | `durable=true` | 重启后队列还在（classic 才有意义；quorum 天然持久） |
| Message | `delivery_mode=2` | 消息写磁盘（classic）；quorum 全落盘 |
| 确认 | publisher confirm | 确认"已落盘/多数派"而非"已发出" |

要点：消息存储按批 fsync（几百毫秒一次），所以 confirm 延迟可能是几百毫秒而非每条一次磁盘；classic 的索引记录"消息在哪个段文件的什么位置"，删除消息只改索引，空间由段回收；quorum 用 Raft 日志 + 快照，恢复时重放日志；stream 用分段文件 + offset 索引。

**追问：`delivery_mode=2` 就一定不丢吗？**
不一定。它只保证"消息被要求持久化"，还要 queue durable、confirm 开启、节点不在落盘前挂掉。3.x 时代有个经典坑：持久化消息 + 自动 ack + broker 在 fsync 前崩溃，消息丢了；confirm 能让生产端知道"没落盘"，但已经消费掉的无法追回。

### 4.6 优先级与惰性队列的历史与现状

**结论**：**优先级**在 classic 是 0~255（每级一个子队列，建议 2~4 级）；quorum 在 4.0~4.2 只有 normal/high 两档（2:1 配比），**4.3 起 0~31 严格优先级**。**惰性队列（lazy queue）**是 3.6 引入的"尽量把消息放磁盘"模式，3.12 起 CQv2 默认就按需从磁盘加载，**4.0 移除了 lazy 模式**——不是功能消失，而是变成了默认行为。

要点：优先级与 prefetch 会打架——消费者 prefetch 满了，高优先级消息也得排队；`x-max-length` 从队头丢弃，可能丢掉高优先级消息；quorum 的优先级在 4.3 前不是严格序，别拿它做"必须绝对优先"的语义。

**追问：为什么 quorum 早期不做 32 级优先级？**
Raft 日志是顺序的，严格优先级需要维护多个可扫描的子序列并保证复制一致，成本高；4.3 通过"每个优先级独立计数 + 优先级感知的过期扫描"实现，代价是每队列内存与扫描开销上升。

### 4.7 队列类型选型

| 需求 | 选择 |
| --- | --- |
| 节点故障不丢、工作队列 | **quorum** |
| 大扇出、重放、日志型、百万级堆积 | **stream**（super stream 扩分区） |
| 临时 RPC 回复、可丢的低价值消息 | classic + exclusive/auto-delete |
| 需要 0~255 细粒度优先级 | classic（但建议收敛到个位数） |
| 需要 32 级严格优先级 | quorum（4.3+） |
| 需要 TTL/DLX | classic 或 quorum（stream 不支持） |

---

## 5. 可靠性

### 5.1 Publisher confirm

**结论**：confirm 是**生产端的异步确认机制**：channel 执行 `confirmSelect()` 进入 confirm 模式，broker 对每条消息回 `basic.ack`（或异常时 `basic.nack`），**ack 表示消息已被所有目标队列接受**——持久化消息意味着落盘，quorum 意味着多数派接受。

```java
channel.confirmSelect();                       // Java client 5.x
channel.addConfirmListener(onAck, onNack);     // ack 删除待确认记录；nack 重发
channel.basicPublish("order.exchange", "order.created", props, body);
// 批量同步：channel.waitForConfirmsOrDie(5_000);
```

要点：

- confirm 与事务 channel **互斥**，同一 channel 不能既 confirm 又事务；
- ack 可能**乱序**到达（不同队列落盘时间不同），不要依赖顺序；
- `basic.nack` 表示 broker 无法接收（内部错误、队列 `max-length=reject-publish` 拒收等），客户端应重发或降级；
- **未路由消息**：exchange 确认"没有任何队列"后立即 ack（除非 mandatory，先 `basic.return` 再 ack）；
- 吞吐优化：异步 confirm + 批量等待（如每 100 条或 200ms 检查一次），不要每条 `waitForConfirms`。

**追问：confirm 能保证消费者收到吗？**
不能。confirm 只到"队列接受"为止；消费者是否处理、处理是否成功，要靠消费端 ack。confirm + 消费 ack 两段合起来才是端到端。

### 5.2 mandatory 与 basic.return

**结论**：`mandatory=true` 时，消息**路由不到任何队列**会触发 `basic.return`（含 reply code 312 `NO_ROUTE` 与原始消息），而不是静默丢弃；生产者必须注册 `ReturnListener`（Java client）或 `ReturnsCallback`（Spring AMQP）才能收到。

要点：return 在 confirm 的 ack **之前**到达；不设 mandatory 时，未路由消息直接被丢弃，confirm 仍然 ack（因为 exchange 处理完了）——这是"以为发了、其实没人收"的经典事故；`immediate` 标志 RabbitMQ **不支持**（3.0 起移除），别用它做"没有消费者就退回"。

**追问：AE 和 mandatory 同时开会怎样？**
消息先走主 exchange，未命中转 AE；AE 接住就不算"未路由"，不会 return；AE 也没接住才 return。所以 AE 是"拓扑兜底"，mandatory 是"最后一道通知"。

### 5.3 持久化：durable + delivery_mode=2

**结论**：见 4.5。补充三个易错点：① **queue 的 durable 与消息的 persistent 是两件事**；② **auto-delete/exclusive 队列重启即消失**，别把核心消息放进去；③ **quorum queue 不需要 `delivery_mode=2`**，它默认全落盘，但消息属性仍建议设 persistent 以保持跨队列类型一致。

**追问：持久化消息为什么还会丢？**
常见原因：队列非 durable、exchange 非 durable 导致绑定丢失、confirm 没开导致"发出去但没落盘"、节点磁盘损坏、消息在 auto-ack 模式下被消费后 broker 崩溃。持久化是"必要条件"，不是"充分条件"。

### 5.4 Consumer ack / nack / reject

**结论**：手动 ack 模式下，消费者处理成功后 `basicAck(deliveryTag, multiple)`；失败可 `basicNack(deliveryTag, multiple, requeue)` 或 `basicReject(deliveryTag, requeue)`。**`requeue=true` 放回队列（可能立即重投），`requeue=false` 进 DLX 或丢弃**。

| 方法 | 批量 | requeue=false 时 | 备注 |
| --- | --- | --- | --- |
| `basic.ack` | 支持 multiple | — | 成功确认 |
| `basic.nack` | 支持 multiple | 进 DLX | RabbitMQ 扩展，AMQP 标准没有 |
| `basic.reject` | **不支持** | 进 DLX | quorum 的 delivery-limit 计数见下方要点（随版本不同） |

要点：ack 必须与 deliver 在**同一 channel**，否则 `PRECONDITION_FAILED - unknown delivery tag`；连接/通道关闭时所有未 ack 消息自动重新入队并标记 `redelivered=true`；`autoAck=true` 在消息发出时就视为确认，消费者崩溃即丢，**生产禁用**。

**追问：nack(requeue=true) 会不会死循环？**
会。消息立即回到队头，又被同一个消费者拿到，形成热循环。正确做法是 `requeue=false` 进 DLX/重试队列（带延迟），或限制重试次数。quorum 的 delivery-limit 计数分版本：**4.0~4.2** 对所有 requeue（含 `nack(requeue=true)`）计数；**4.3+** 只按 delivery-count 计——`basic.reject`、连接断开/未 ack 回队、AMQP 1.0 `modified(delivery-failed=true)` 计入，`nack(requeue=true)` 与 consumer timeout 不计入。

### 5.5 prefetch 与公平分发

**结论**：`basicQos(prefetchCount)` 限制**每个消费者**未 ack 的在途消息数；默认 **0 = 不限制**（危险），生产建议 **100~300**（低延迟/公平优先可降到 10~50）。prefetch 越小越公平（不会一个消费者囤一堆），越大吞吐越高但故障重投与内存压力越大。

要点：RabbitMQ **偏离 AMQP 0-9-1 规范**，prefetch 是**每消费者**而非每 channel；`global=true` 的 channel 级 prefetch 在 4.3 起**默认禁用**；quorum queue 的在途上限约 **2000**（即使 prefetch=0）；prefetch 不影响 `basic.get`；stream 必须设 prefetch（ack 即 credit）。

**追问：prefetch=1 是不是最公平？**
最公平但吞吐最差：每条消息都要等 ack 才发下一条，网络 RTT 成为瓶颈。经验是"单条处理耗时 × 目标吞吐"估算在途量，再留 2~3 倍余量；有慢消费者时用 SAC 或独立队列隔离，别用一个 prefetch 打天下。

### 5.6 事务 channel

**结论**：AMQP 0-9-1 的事务（`txSelect` / `txCommit` / `txRollback`）让**发布与 ack 成批原子提交**，但它是**同步、重量级**的：官方文档说吞吐会下降约 **250 倍**。它只保证"这一批 publish/ack 要么都生效要么都不生效"，**不保证消费者处理成功**，也不是分布式事务。

要点：事务与 confirm 互斥；事务提交要等 broker 落盘/同步，延迟高；实际工程几乎不用事务 channel，用 **confirm + 手动 ack + 幂等**替代；需要"DB 与消息一致"时用本地消息表/outbox（见 [分布式事务专题](../distributed-systems/distributed-transactions.md)），RabbitMQ 没有 RocketMQ 那种半消息回查。

**追问：事务 channel 能替代 confirm 吗？**
语义上更"强"（批量原子），但性能差两个数量级，且仍然解决不了"消费者处理失败"。confirm 是 RabbitMQ 官方推荐的轻量方案。

### 5.7 不丢消息的完整组合

**结论**：**durable 拓扑 + persistent 消息 + publisher confirm + mandatory + quorum 3 副本 + 消费者手动 ack + 失败进 DLX/重试 + 幂等 + 对账**，缺一段就有一类丢失场景。

| 环节 | 丢失场景 | 对策 |
| --- | --- | --- |
| 生产 | 未开 confirm，broker 未落盘就挂；未开 mandatory，路由不到被丢 | confirm + mandatory + 失败重发/本地消息表 |
| 路由 | exchange 拼错、binding 丢失、队列被删 | 拓扑声明幂等化、AE 兜底、监控 unroutable |
| 存储 | classic 单副本节点挂；磁盘满；未持久化 | quorum 3 副本、磁盘告警、delivery_mode=2 |
| 消费 | autoAck 后崩溃；处理失败但已 ack；DLX 目标不可用 | 手动 ack、nack 进 DLX、DLX 监控与重试 |
| 极端 | 三副本全挂、全机房掉电、DLX 目标队列不可用 | 跨 AZ/多集群、对账、补偿任务 |

### 5.8 重复与幂等

**结论**：RabbitMQ 默认 **at-least-once**，重复来自：生产端 confirm 超时重发、消费端处理完未 ack 就断连、`requeue=true` 重投、网络分区后未 ack 消息重放、DLX 重试。**幂等必须由业务做**，broker 不提供去重。

三种落地：① 业务唯一键 + DB 唯一索引（insert 冲突即跳过）；② Redis `SETNX` 去重键 + TTL（注意 TTL 与重放窗口）；③ 状态机/版本号（已支付则忽略重复支付）。去重键必须来自业务（订单号），**不能用 delivery tag/message id**——重投会变。

完整方案见 [幂等与去重专题](../distributed-systems/idempotency-and-dedup.md)。

**追问：RabbitMQ 有 exactly-once 吗？**
没有端到端的。confirm + ack 只能做到 at-least-once；stream 的 producer name + publishing ID 去重是"发布侧幂等"，消费侧仍要自己做。任何声称"RabbitMQ exactly-once"的说法都要追问"哪一段"。

### 5.9 at-least-once 的本质

**结论**：ack 的语义是"**处理完成后才删除**"，所以"处理成功 + ack 丢失"必然导致重投——这是 at-least-once 的结构性来源，不是配置错误。想 at-most-once 就 autoAck（丢消息），想 exactly-once 只能靠业务幂等 + 事务性落库。

**追问：为什么设计成 at-least-once 而不是 exactly-once？**
因为"确认"与"处理"无法原子：broker 不知道消费者业务事务是否提交。分布式系统里"至少一次 + 幂等"比"恰好一次"便宜且可靠，这是工程共识。

---

## 6. 流控与集群

### 6.1 credit flow：进程间背压

**结论**：RabbitMQ 的内部流控是**信用（credit）机制**：reader → channel → queue → message store 每一跳都要"先借信用、处理完还信用"，信用耗尽上游就停。`credit_flow_default_credit` 是**二元组 `{InitialCredit, MoreCreditAfter}`（不是单值）**：旧资料常见 `{200, 50}`，新版本有 `{400, 200}` 说法；该键只能在 `advanced.config` 调整，具体默认值以部署版本源码为准（待核）。

要点：连接在管理 UI 显示 `state: flow` 表示"正在被 credit 限流"，这是**正常背压**，不是告警；它只影响该连接，不阻塞全集群；一个慢队列会让**整条连接**（包括其他 channel）停读，因为 reader 不认识 channel；所以生产/消费分连接、慢队列独立连接是标准做法。

**追问：flow 和 blocked 有什么区别？**
`flow` 是 credit 级、单连接、瞬时的背压；`blocked`/`blocking` 是资源告警（内存/磁盘）级、集群范围、发布被冻结。看到大量连接持续 `flow`，要查磁盘 IO、热队列、集群间链路；看到 `blocked`，要查内存/磁盘水位。

### 6.2 内存/磁盘告警与 block

**结论**：**内存高水位默认 60%（`vm_memory_high_watermark.relative=0.6`）**，**磁盘剩余默认 50MB（`disk_free_limit`）**。任一触发，节点进入告警并**阻塞所有发布连接**（集群内会传播），但消费者继续工作、可以 drain 消息；水位恢复后自动解除。

| 告警 | 默认阈值 | 行为 |
| --- | --- | --- |
| 内存 | 60% of RAM | 阻塞发布；尝试把消息 page out 到磁盘 |
| 磁盘 | 50MB 空闲 | 阻塞发布；停止 page out（防止写满） |

要点：`vm_memory_high_watermark` 是"发布节流点"，**不是硬上限**，进程仍可能超过；容器里建议用 absolute 值（relative 检测的是宿主内存）；`rabbitmqctl set_vm_memory_high_watermark 0` 可立即全局停发（应急）；磁盘告警是**集群级**的，一个节点低磁盘，所有节点都停发。

**追问：内存告警时消费者还能消费吗？**
能。设计上就是"停生产、放消费"，让队列把内存里的消息投递出去、ack 后释放。所以内存告警的正确处置是"查谁在堆积 + 加速消费/扩容"，而不是重启 broker。

### 6.3 连接与通道流控

**结论**：除了资源告警，还有**连接/通道级限制**：`max_connections`、`max_channels`（4.4 从 `connection_max`/`channel_max` 改名），以及客户端侧的 `basic.qos`。超限时新连接/通道被拒绝（`NOT_ALLOWED`），已有连接不受影响。

要点：channel 泄漏是常见事故——每次 `createChannel()` 不 close，最终打满 `max_channels`；连接数暴涨通常是"没复用连接/没设心跳"；心跳（`heartbeat`，默认 60s）用于检测半开连接，太小会误判、太大发现慢；`rabbitmqctl list_connections`/`list_channels` 是排查入口。

**追问：一个应用该开多少连接/通道？**
连接按"进程/线程池"复用（一条连接多 channel），channel 按"并发操作单元"开（如每个消费者一个 channel）；不要每条消息开 channel，也不要多线程共享一个 channel。

### 6.4 集群

**结论**：RabbitMQ 集群是**Erlang 分布式集群**：节点用 node name + cookie 互信，元数据经 Khepri 复制，quorum queue/stream 按各自 Raft 组复制。客户端可以连任意节点，但**队列的 leader 在某个节点**，跨节点访问会多一跳。

要点：`rabbitmqctl cluster_status` 看成员与告警；`rabbitmqctl join_cluster` 加入；节点名 `rabbit@host` 必须可解析；端口 4369（epmd）、25672（Erlang 分布）、5672（AMQP）、15672（管理）；集群**不做数据分片**——每个队列的副本分布在部分节点，队列本身不拆分（要分片得靠多队列/一致性哈希/stream 分区）；节点数建议奇数。

**追问：RabbitMQ 集群能水平扩展吞吐吗？**
能，但粒度是"队列"：把队列分散到不同节点、客户端连不同节点，吞吐随节点数上升；单个队列仍受单进程 + Raft 多数派限制。**没有 Kafka 那种分区自动再平衡**，扩容要手工迁移队列（`rabbitmq-queues grow`/shovel）。

### 6.5 网络分区处理

**结论**：4.3 起**分区处理策略（`pause_minority`/`autoheal`/`pause_if_all_down`/`ignore`）全部移除**，因为元数据、quorum queue、stream 都统一用 Raft：**多数派侧继续工作并选主，少数派侧不能写（发布、ack、元数据变更都卡住或超时）**，网络恢复后少数派增量追日志。旧配置键（`cluster_partition_handling` 等）仍被接受，但**无任何效果**。

| 集群节点数 | 容忍节点故障 | 容忍网络分区 |
| --- | --- | --- |
| 1 | 0 | 不适用 |
| 2 | 0 | 否 |
| 3 | 1 | 是（2/1 必有多数派） |
| 4 | 1 | 仅当一侧过半；2/2 对称分裂两侧都不能写 |
| 5 | 2 | 是 |
| 6 | 2 | 仅当一侧过半；3/3 对称分裂两侧都不能写 |
| 7 | 3 | 是 |

要点：分区期间**少数派侧的 publisher confirm 可能被 nack 或超时**，客户端要重试；未 ack 的投递会重新入队，重复不可避免；Khepri 的**缓存读**在少数派侧仍可用（最终一致），但线性化读会暂停；quorum queue 的投递必须经过 leader，少数派侧直接暂停投递；stream 消费者可从本地副本读已复制数据。

**追问：为什么 2 节点集群没有意义？**
Raft 多数派是 2，挂 1 个或分区 1 个，剩下 1 个也凑不齐多数派，队列不可写。要容错至少 3 节点；要容忍 2 个故障要 5 节点。

### 6.6 quorum queue 部署

**结论**：生产用 **3 或 5 节点**，quorum 副本数默认 3；副本跨机架/AZ 分布（4.4 用 `quorum_queue.member_placement_tag=az` + 每节点 `node_tags.az=az1`），保证单 AZ 故障不丢多数派；滚动升级一次一个节点，升级前用 `rabbitmq-diagnostics check_if_node_is_quorum_critical` 确认不会失去多数派。

要点：`rabbitmq-queues quorum_status <queue>` 看 leader/followers；`add_member`/`delete_member` 在线扩缩副本；新增副本先 non-voter；leader 默认在声明客户端所在节点（`queue-leader-locator=client-local`），可改 `balanced`；不要把所有队列 leader 放在同一节点。

**追问：quorum 副本越多越可靠吗？**
可靠性上升但吞吐线性下降（每次写要更多副本确认），且恢复/同步成本更高。3 副本是"容忍 1 个故障"的性价比点；跨 AZ 的 5 副本用于容忍整 AZ 故障，不要盲目加。

### 6.7 Federation 与 Shovel

**结论**：两者都是**跨 broker/跨集群搬消息**的插件，但定位不同：**federation** 是"上游-下游"的持续复制（exchange 或 queue 级），适合多机房/多集群的松耦合；**shovel** 是"源队列 → 目标 exchange/queue"的点对点搬运，适合迁移、灾备、跨 vhost 复制。

| 维度 | Federation | Shovel |
| --- | --- | --- |
| 粒度 | exchange/queue | 队列 → exchange/queue |
| 拓扑 | 上游定义 + policy 匹配 | 显式配置 source/destination |
| 语义 | 至少一次，可能重复 | 至少一次，可能重复 |
| 典型 | 多活/多机房事件同步 | 集群迁移、跨 vhost、灾备 |
| 协议 | AMQP 0-9-1/1.0 | AMQP 0-9-1/1.0/**local（4.2）** |

要点：federation 用 `amq.federation.<upstream>` 内部 exchange，按 policy 匹配；shovel 有 `local` 协议（同集群内节点间，基于内部 API，少一次 TCP）；两者都**不保证顺序**、**可能重复**，消费端要幂等；federation 是异步的，上游不可用会积压在本地上游队列。

**追问：多机房该用 federation 还是集群跨机房？**
不要跨机房做单一集群——Raft 多数派跨机房会把写延迟绑到 RTT，分区时一边不可写。用**独立集群 + federation/shovel**，接受异步与重复。

### 6.8 经典镜像队列为何移除

**结论**：镜像队列是 3.x 的 HA 方案：queue 在多个节点做 master/slave 镜像，但复制是**异步、无一致性协议**的。4.0 **彻底移除**，原因是它在故障时**不能保证不丢**，却带来复杂的脑裂与运维负担。

| 镜像队列的问题 | quorum queue 的解法 |
| --- | --- |
| 异步复制，master 挂了可能丢未同步消息 | Raft 多数派提交后才 confirm |
| 分区时可能出现双 master/脑裂 | Raft 任期与多数派，单 leader |
| 所有镜像都执行全部操作，性能随副本数下降 | 日志复制，follower 不参与路由 |
| 与 Mnesia 元数据耦合，恢复行为难推理 | 统一 Raft 语义 |
| 不支持 poison message、delivery limit 等新特性 | 原生支持 |

迁移：4.0 **不提供原地改队列类型**——只能转换 definitions、新建 quorum 队列，再用 shovel 或蓝绿切换迁移；且语义不完全等价（优先级从 255 级变 2 级/32 级、delivery limit 20、exclusive 不支持），迁移前要评估；3.x 集群升级 4.x 前必须先移除镜像 policy 并迁到 quorum，否则升级被阻断。

**追问：镜像队列当年为什么流行？**
在 quorum queue（3.8 引入）成熟前，它是唯一的多副本方案，配置简单（一个 policy）。但它的"高可用"是**可用性优先**的：master 挂了 slave 顶上，可能丢最后一段；Raft 是**一致性优先**：多数派确认才返回，宁可不可写也不丢。

---

## 7. TTL、死信、延迟与优先级

### 7.1 TTL 的三种形态

| 形态 | 配置 | 作用 | 注意 |
| --- | --- | --- | --- |
| 队列消息 TTL | `x-message-ttl` / policy `message-ttl` | 队列内消息存活时间（毫秒） | 所有消息同一 TTL |
| 单消息 TTL | publish 时 `expiration` 属性（字符串毫秒） | 每条消息自己的 TTL | 与队列 TTL 取**较小值** |
| 队列过期 | `x-expires` / policy `expires` | 队列**未被使用**多久后删除 | 不是消息 TTL；stream 不支持 |

**结论**：TTL 到期消息**不会投递**，但 classic 只在消息**到达队头**时才真正删除——如果队头有长 TTL 消息，后面的短 TTL 消息会"过期但仍占资源"（head-of-line blocking）。quorum 4.3 起按优先级扫描，缓解了这个问题。

**追问：TTL=0 有什么用？**
消息到达队列时若没有消费者立即取走就过期（可配 DLX 转走），等价于"没有消费者就退回"，是对不支持的 `immediate` 标志的替代；但它**不发 `basic.return`**，生产者只能通过 DLX/监控感知。

### 7.2 死信交换机（DLX）触发条件

**结论**：消息进入 DLX 只有**四种**触发：① 消费者 `basic.reject`/`basic.nack` 且 `requeue=false`；② 消息 TTL 过期；③ 队列超过 `x-max-length`/`x-max-length-bytes` 被丢弃；④ quorum queue 超过 delivery-limit。**队列整体过期（`x-expires`）不会死信**。

配置：`x-dead-letter-exchange`（同 vhost）、`x-dead-letter-routing-key`（可选，不设则沿用原 routing key）；建议用 policy 而非硬编码参数，便于动态调整。消息带 `x-death` 头记录"从哪个队列、什么原因、该 `{queue, reason}` 组合的累计次数"（`count` 是聚合值，不是总拒绝次数），以及 `x-first-death-*`/`x-last-death-*`。

**边界**：DLX 本身是**一次新的 publish**，可能失败——目标队列不存在/不可用，消息会被**静默丢弃**（classic 默认 at-most-once 死信）；quorum 支持 **at-least-once 死信**（内部开 confirm），更安全；死信循环（A→DLX→A）会被检测，若整个循环中没有 reject，消息会被丢弃以防无限循环；死信会**移除原 TTL**，避免在下游再次过期。

**追问：DLX 和重试队列是什么关系？**
DLX 只是"失败消息的出口"，重试队列是"出口接到一个带 TTL 的队列，过期后再死信回原队列"的拓扑。RabbitMQ 没有原生"重试 N 次"语义，要靠 `x-death` 计数 + TTL 队列自己搭；quorum 4.3 的 delayed retry 是原生替代。

### 7.3 延迟队列的三种实现

| 方案 | 做法 | 优点 | 代价 |
| --- | --- | --- | --- |
| TTL + DLX | 每个延迟档位一个队列（TTL=延迟），过期死信到目标 exchange | 不依赖插件，语义简单 | 档位固定；同队列只能一个 TTL；队头阻塞；队列数膨胀 |
| 延迟消息插件 | `rabbitmq_delayed_message_exchange`，`x-delayed-message` exchange + `x-delay` 头 | 支持任意延迟，使用简单 | **已归档（2026-09-24）**；依赖 Mnesia，4.3 起因 Mnesia 移除不可用，仅遗留兼容；消息存本地表、不复制、可能丢，量大吃内存 |
| 4.3 delayed retry / 4.4 原生延迟 | quorum 队列原生支持 | 复制、落盘、无插件、无内部重发 | 仅 quorum；4.3 只覆盖"重投延迟"，4.4 才支持生产者指定投递时间 |

**4.4 原生延迟消息**：发布时设 `x-opt-delivery-time`（AMQP 1.0 message annotation，或 0-9-1 的 long header），值是**绝对 Unix 毫秒时间戳**；消息立即路由、复制、confirm，但到时间才对消费者可见；**不需要插件/exchange 类型/队列参数**，计入队列长度限制，管理 UI 有 Delayed 列。

**4.4 deferred message**：消费者"暂时不能处理"时，用 AMQP 1.0 `modified` outcome 结算，带 `x-opt-deferral-token`（≤256 字节，客户端自定义）与 `x-opt-delivery-time`（兜底截止时间）；之后任何消费者用 flow 帧的 `rabbitmq:deferral-tokens` 取回。用于"等前置事件到达再处理"的重排序场景（Resequencer）。

**追问：TTL+DLX 的队头阻塞怎么破？**
每个延迟档位独立队列（不同 TTL），或改用 4.4 原生延迟（按消息时间戳排序，没有队头问题）；插件方案没有队头阻塞，但有可靠性与内存代价。

### 7.4 优先级

**结论**：classic 支持 0~255，但每级一个子队列，**建议 2~4 级**；quorum 4.3 起 **0~31 严格优先级**，始终启用，`x-max-priority` 被忽略，无 priority 的消息按 4 处理。优先级只在**队列内部**生效，不跨队列。

**边界**：prefetch 会削弱优先级——消费者手里已有一批低优先级消息，高优先级消息得等；`x-max-length` 从队头丢弃，可能丢高优先级；quorum 4.0~4.2 是 2:1 的"公平份额"而非严格序；优先级不解决"饿死"，低优先级可能长期得不到消费。

**追问：为什么建议经典队列只用个位数优先级？**
每个优先级一个内部子队列，255 级就是 255 个子队列的扫描/内存开销；业务上通常"高/中/低"三级足够，级数越多收益越小、成本越高。

### 7.5 毒丸消息

**结论**：毒丸是"永远处理失败、反复重投"的消息，会卡住队列（尤其单消费者/顺序场景）。RabbitMQ 的防线是 **quorum queue 的 delivery-limit（默认 20）**：超过后进 DLX 或丢弃；4.3 起按 delivery-count 计数，并支持**consumer timeout**（消费者持有未 ack 消息超时，broker 收回并只取消该消费者）。

处置：给队列配 `delivery-limit` + DLX（进"人工处理"队列 + 告警）；消费端区分"可重试"（网络/超时）与"不可重试"（参数错误/脏数据），后者直接 `reject(requeue=false)`；顺序队列尤其要设上限，否则一条毒丸卡死整条队列。

**追问：classic 队列有毒丸保护吗？**
没有原生 delivery-limit。只能靠消费端计数（`x-death` 或自建重试表）+ DLX；所以"需要毒丸隔离"本身就是选 quorum 的理由之一。

---

## 8. 运维与选型

### 8.1 关键监控指标

| 层 | 指标 | 告警含义 |
| --- | --- | --- |
| 队列 | `messages_ready` / `messages_unacknowledged` | ready 持续涨 = 消费跟不上；unacked 高 = prefetch 过大或消费者卡住 |
| 队列 | publish/deliver/ack rate、redelivered | 入出不平衡、重投率高 |
| 队列 | consumer count | 掉零即无人消费 |
| 节点 | memory used / `mem_alarm` | 接近 60% 触发发布阻塞 |
| 节点 | disk free / `disk_free_alarm` | 低于 50MB 全局停发 |
| 节点 | file descriptors、Erlang processes | 连接/通道泄漏 |
| 集群 | `partitions`、quorum critical | 分区/多数派风险 |

命令：`rabbitmqctl list_queues name messages_ready messages_unacknowledged consumers`、`rabbitmq-diagnostics check_local_alarms`、`check_if_node_is_quorum_critical`、`rabbitmq-queues quorum_status`；HTTP API `15672/api/queues`；`rabbitmqadmin v2`（4.1）。

### 8.2 常见故障

- **发布被 block**：内存/磁盘告警，查堆积与磁盘；不要重启，先消费/扩容/清队列；
- **队列堆积**：消费者不足/处理慢/下游超时；扩消费者、拆队列、优化单条、临时转发；
- **unacked 高**：prefetch 太大或消费者 hang；调小 prefetch、加超时；
- **连接/通道泄漏**：没 close channel、没复用连接；看 `list_connections`；
- **`PRECONDITION_FAILED`**：队列参数（durable/type/args）与已存在队列不一致；改队列要删重建或换名；
- **消息"丢了"**：先查是否 mandatory/confirm、exchange/binding 是否存在、是否 autoAck、是否被 TTL/长度限制丢弃。

### 8.3 性能调优

| 手段 | 说明 | 代价 |
| --- | --- | --- |
| 批量 confirm | 异步 confirm + 每 N 条/每 100ms 检查 | 失败重发批量变大 |
| 提高 prefetch | 100~300，按处理耗时估算 | 重投与内存上升 |
| 多队列分片 | 单队列单进程，按 key 拆队列并行 | 顺序性丧失、拓扑复杂 |
| 生产/消费分连接 | 避免慢队列拖住发布连接 | 连接数上升 |
| 合理副本数 | quorum 3 副本，不盲目加 | 副本越多越慢 |
| 消息瘦身 | 大对象放对象存储，消息带引用 | 多一次取数 |
| 用 stream 扛大扇出 | 非破坏性读，避免 N 份复制 | 不支持 TTL/DLX |

**追问：RabbitMQ 单节点能跑多少 TPS？**
量级是**万级/秒**（受消息大小、持久化、队列数、confirm 模式影响极大），不是精确基准。quorum + confirm + 持久化会显著低于纯内存 classic；要更高吞吐就多节点多队列，或换 Kafka。

### 8.4 与 Kafka / RocketMQ 对比及选型

| 维度 | RabbitMQ 4.4 | Kafka 4.x | RocketMQ 5.x |
| --- | --- | --- | --- |
| 定位 | 传统消息代理 / 路由中枢 | 事件流平台 | 业务消息中间件 |
| 吞吐 | 万级/s | 百万级/s | 十万级/s |
| 延迟 | 微秒~ms | ms~几十 ms | ms |
| 顺序 | 单队列 FIFO | 分区内有序 | 队列内 FIFO |
| 路由 | exchange/binding 最强 | 弱 | Tag/SQL92 |
| 堆积 | 弱~中 | 强 | 强 |
| 重放 | 否（stream 可） | 是 | 有限 |
| 延迟消息 | 4.4 原生（quorum） | 无 | 原生 |
| 事务消息 | 无 | 仅内部 | 半消息+回查 |
| 死信 | 原生 DLX | 自建/4.4 Share Groups DLQ | 原生 |

**选型结论**：

- **复杂路由、任务队列、企业集成、低延迟小消息** → RabbitMQ；
- **日志/埋点/CDC/流处理/多下游重放** → Kafka（见 [Kafka 总结](../kafka/summary.md)）；
- **交易/支付/履约，要延迟/事务消息/强堆积** → RocketMQ（见 [RocketMQ 总结](../rocketmq/summary.md)）；
- **多租户/跨地域/存算分离** → Pulsar（代价是 BookKeeper 运维）。

**追问：RabbitMQ 4.4 有了原生延迟消息，是不是可以替代 RocketMQ？**
只补了"延迟投递"一块；事务消息回查、强堆积、队列级重试阶梯、Dashboard 生态仍不如 RocketMQ。按主场景选，别用一个特性做选型。

### 8.5 4.x 升级注意事项

- **先升 3.13 最新补丁**，再升 4.x；4.0 要求 Erlang 26+，4.1 要求 26.2+；
- **移除经典镜像队列**：4.0 不再支持，升级前迁到 quorum；
- **Khepri**：4.2 默认、4.3 唯一；3.13 保持 Mnesia 升到 4.2 后启用 `khepri_db`，再升 4.3；3.13 已启用实验性 Khepri 的集群不能原地升 4.0，只能蓝绿；
- **默认队列类型仍是 classic**：若把 vhost 默认改为 quorum，不显式声明类型的代码会建出 quorum——delivery limit 20、无 exclusive、优先级语义都会变；升级前确认 vhost 默认值；
- **移除/禁用项**：lazy 模式（4.0）、全局 QoS（4.3 默认禁用）、非 durable 且非 exclusive 的 classic 队列（4.3 默认拒绝；transient exclusive 仍可用）、classic queue v1（4.0 移除）；
- **topic binding 校验**：4.4 起 binding key 最多两个 `#`，升级前扫描并改写超限绑定；
- **客户端**：Java client 5.x、amqplib 新版本；老客户端可能不兼容 4.x 的协议行为；
- **feature flags**：`rabbitmqctl list_feature_flags`，升级后 `enable_feature_flag all`（确认兼容后）；
- **回滚**：4.4 的 `.sqs` 共享存储文件**不能降级到 4.3**，升级前留快照/蓝绿。

### 8.6 什么时候不该用 RabbitMQ

- 每天 TB 级日志/埋点，要便宜存储与高吞吐 → Kafka；
- 需要流处理（窗口、join、状态）→ Kafka Streams/Flink；
- 需要百万级堆积且消费要快 → Kafka/RocketMQ；
- 需要事务消息（DB 与消息最终一致的回查）→ RocketMQ 或本地消息表；
- 团队没有 Erlang/AMQP 运维经验且流量很小 → 云 MQ 或 Redis Stream 更划算。

---

## 9. 版本演进（加分项）

| 版本 | 时间 | 关键特性 | 面试价值 |
| --- | --- | --- | --- |
| 3.11（2022） | 2022-09 | **stream/super stream**、Single Active Consumer | 补重放与大扇出 |
| 3.13（2024-02） | 2024-02 | Khepri 实验性、CQv2 成熟、AMQP 1.0 插件 | 4.x 的跳板 |
| **4.0** | 2024-09 | **原生 AMQP 1.0 默认**、**移除经典镜像队列**、quorum 优先级（2 档）、delivery limit 20、lazy 移除 | 当代基线，破坏性变更最多 |
| 4.1 | 2025-04 | quorum 读路径 offload（吞吐/并行提升）、AMQP 1.0 filter expressions（stream）、rabbitmqadmin v2、K8s peer discovery | 性能与运维增强 |
| 4.2 | 2025-10 | **Khepri 默认**、local shovel、stream SQL 过滤（Bloom filter） | 元数据与 stream 增强 |
| 4.3 | 2026-04 | **Khepri 唯一**、**quorum 32 级严格优先级**、**delayed retry**、consumer timeout、**unlimited returns**（acquired/delivery 双计数）、内存降 50%、分区策略移除、全局 QoS 禁用 | 4.x 功能分水岭 |
| **4.4** | 2026-10 | **原生延迟消息**（`x-opt-delivery-time`）、**deferred message**、AZ-aware 副本放置、原生 STOMP、post-quantum TLS（OTP 29）、CQ 共享存储 `.sqs`、AMQP 1.0 连接唯一性、`x-modulus-hash` 进核心、**topic binding 最多两个 `#`** | 当前最新 |

**能说清"4.0 为什么敢删镜像队列""4.3 为什么能移除分区策略""4.4 的延迟消息和插件方案差在哪"，就已经超过大多数候选人。**

---

## 10. 快问快答 40 题

| # | 问题 | 一句话答案 |
| --- | --- | --- |
| 1 | RabbitMQ 的本质 | AMQP 消息代理：exchange 路由 + queue 存储 + 逐条确认 |
| 2 | AMQP 0-9-1 核心概念 | connection/channel/vhost/exchange/queue/binding/routing key |
| 3 | channel 线程安全吗 | 不安全，一线程一 channel |
| 4 | 四种 exchange | direct/fanout/topic/headers |
| 5 | topic 的 `*` 与 `#` | `*` 匹配一个词，`#` 匹配零或多个词 |
| 6 | 默认 exchange | 无名 direct，自动绑定所有队列，routing key = 队列名 |
| 7 | 默认 exchange 能删吗 | 不能，也不能显式绑定 |
| 8 | AE 是什么 | 主 exchange 未路由时的备用 exchange |
| 9 | durable 与 persistent 区别 | 队列/exchange 的持久化 vs 消息的 `delivery_mode=2` |
| 10 | exclusive 队列 | 仅声明连接可用，连接关闭即删 |
| 11 | auto-delete 队列 | 最后一个消费者取消后删除 |
| 12 | 三类队列 | classic（非复制）、quorum（Raft）、stream（追加日志） |
| 13 | 4.x 还有镜像队列吗 | 没有，4.0 移除 |
| 14 | 默认队列类型 | classic（除非 vhost 覆盖为 quorum） |
| 15 | quorum 默认副本数 | 3，集群建议 3/5/7 节点 |
| 16 | quorum 何时 confirm | 多数派落盘后 |
| 17 | quorum 优先级 | 4.3 起 0~31 严格；此前 2 档 2:1 |
| 18 | stream 的特点 | 非破坏性读、按 offset 重放、retention 过期 |
| 19 | stream 支持 DLX 吗 | 不支持 |
| 20 | publisher confirm 保证什么 | 所有目标队列接受（持久化=落盘/多数派） |
| 21 | confirm 与事务能共存吗 | 不能，同一 channel 互斥 |
| 22 | mandatory 作用 | 未路由时 `basic.return`，否则静默丢 |
| 23 | basic.return 何时到 | confirm ack 之前 |
| 24 | ack/nack/reject 区别 | nack 可批量、reject 不可；都支持 requeue |
| 25 | requeue=false 去哪 | DLX，没有则丢弃 |
| 26 | autoAck 风险 | 发出即确认，消费者崩溃丢消息 |
| 27 | prefetch 默认值 | 0（不限），建议 100~300 |
| 28 | prefetch 是每消费者还是每 channel | RabbitMQ 是每消费者（偏离规范） |
| 29 | 事务 channel 性能 | 比 confirm 慢约 250 倍 |
| 30 | 不丢消息组合 | durable + persistent + confirm + mandatory + quorum + 手动 ack + 幂等 |
| 31 | 重复从哪来 | 重发、未 ack 断连、requeue、分区重放 |
| 32 | 有 exactly-once 吗 | 没有端到端，只能 at-least-once + 幂等 |
| 33 | credit flow 是什么 | 进程间信用背压，连接显示 `flow` |
| 34 | 内存告警默认值 | 60%，阻塞发布，消费者继续 |
| 35 | 磁盘告警默认值 | 50MB，集群级阻塞发布 |
| 36 | 分区策略还在吗 | 4.3 移除，Raft 多数派侧可写 |
| 37 | 2 节点集群能容错吗 | 不能，多数派是 2 |
| 38 | DLX 触发条件 | reject/nack(requeue=false)、TTL、maxlen、delivery-limit |
| 39 | 延迟队列怎么实现 | TTL+DLX、已归档插件（4.3+ 不可用）、4.3 delayed retry/4.4 原生 |
| 40 | 和 Kafka 怎么选 | 路由/任务队列选 RabbitMQ，日志/流选 Kafka |

---

## 11. 面试答题模板与反问

### 11.1 完整项目案例：背景 → 方案 → 权衡 → 结果

> **背景**：订单中心要把"下单成功"事件分发给 12 个下游（积分、库存、风控、通知、报表……），原来同步 RPC 串行，峰值 RT 800ms，任一 downstream 抖动都拖垮下单。
>
> **方案**：改成"本地事务 + outbox + RabbitMQ"：订单库同事务写 outbox 表，后台任务投递到 `order.topic` exchange（topic 类型，routing key 形如 `order.created.<region>`），下游各自建 queue + binding；核心下游（库存、履约）用 quorum 3 副本 + 手动 ack + prefetch 100；非核心（报表、通知）用 classic 可丢；失败 nack 进 DLX → 重试队列（TTL 30s/5m/30m 三档）→ 最终 DLQ + 告警；消费端用"订单号 + 状态机"幂等。
>
> **权衡**：① 没上事务 channel——confirm 足够且快两个数量级；② 没把所有下游做成 fanout——topic 让下游只订阅自己关心的 region/type，减少写放大；③ 延迟关单用 4.4 原生延迟消息（quorum），不再维护 TTL+DLX 的档位队列；④ 接受 at-least-once，用 outbox + 幂等 + 日终对账兜底。
>
> **结果**：下单 RT 从 800ms 降到 120ms；大促峰值 3 万 TPS，队列堆积靠"扩消费者 + 临时转发"10 分钟追平；沉淀了"exchange 命名/队列类型/prefetch/DLX 档位"的接入规范。
>
> **踩过的坑**：早期没开 mandatory，exchange 拼错导致消息静默丢失；quorum 默认 delivery limit 20 把重试消息提前丢进 DLQ；prefetch=0 导致一个消费者囤了 5 万条 unacked，扩容后重投风暴。

### 11.2 三个高频场景题的骨架

- **"设计一条不丢消息的链路"**：durable 拓扑 + persistent + confirm + mandatory → quorum 3 副本跨 AZ → 手动 ack + prefetch + DLX/重试 → 幂等 + 对账。收尾主动说边界（5.7）。
- **"消息堆积百万怎么办"**：先看 `messages_ready` 分布（均匀/单队列）与消费速率 → 判断是生产突增还是消费变慢 → 扩消费者/拆队列/优化单条 → 临时消费者转发到新队列 → 非核心降级。强调"单队列单进程是并行度天花板"。
- **"消息重复/丢失怎么排查"**：丢失看 confirm 是否开、mandatory/return、exchange/binding、TTL/maxlen、autoAck；重复看 redelivered、未 ack 断连、requeue、DLX 重试，用业务唯一键去重。强调"重复是设计内 behavior，不是 bug"。

### 11.3 不会答时怎么办

不要编。可以说："这块我没在生产踩过，我的理解是……（讲机制），如果是我会先用 `rabbitmqctl list_queues` / 管理 UI 的 ready/unacked 指标验证，再决定扩容还是改消费逻辑。" 或把问题拉回相邻领域："这和 Kafka 的 rebalance 重复本质一样，都是确认窗口内的重投，靠幂等兜底。" 面试官更怕"张口就来"，不怕"知道边界"。

### 11.4 可以反问的问题

- 你们 RabbitMQ 是 3.13 还是 4.x？镜像队列迁 quorum 了吗？Khepri 开了吗？
- 队列类型怎么选？核心链路用 quorum 几副本，跨 AZ 怎么放？
- 延迟消息用 TTL+DLX、插件还是 4.4 原生？重试档位与 DLQ 谁消费？
- 可靠性靠 confirm + 手动 ack 还是 outbox + 对账？堆积告警阈值怎么定？集群分区与内存/磁盘告警的处置流程是什么？

---

## 12. 参考资料

- RabbitMQ 官方文档（4.4）：<https://www.rabbitmq.com/docs>
  - 发布信息与支持周期：<https://www.rabbitmq.com/release-information>
  - Quorum Queues：<https://www.rabbitmq.com/docs/quorum-queues>；Streams：<https://www.rabbitmq.com/docs/streams>；Classic Queues：<https://www.rabbitmq.com/docs/classic-queues>
  - Publisher Confirms：<https://www.rabbitmq.com/docs/confirms>；Consumer Prefetch：<https://www.rabbitmq.com/docs/consumer-prefetch>；TTL：<https://www.rabbitmq.com/docs/ttl>；DLX：<https://www.rabbitmq.com/docs/dlx>
  - Memory/Disk Alarms：<https://www.rabbitmq.com/docs/memory>、<https://www.rabbitmq.com/docs/disk-alarms>；Partitions：<https://www.rabbitmq.com/docs/partitions>
  - Metadata Store（Khepri）：<https://www.rabbitmq.com/docs/metadata-store>；AMQP 1.0：<https://www.rabbitmq.com/docs/amqp>
  - Priority：<https://www.rabbitmq.com/docs/priority>；Consumers：<https://www.rabbitmq.com/docs/consumers>
- 官方博客（版本特性与设计动机）：
  - 4.4 Highlights（2026-10-20）：<https://blog.rabbitmq.com/blog/2026/10/20/rabbitmq-4.4-release>
  - 4.3 Highlights（2026-04-23）：<https://blog.rabbitmq.com/blog/2026/04/23/rabbitmq-4.3-release>
  - 4.1.0 Released（2025-04-15）：<https://blog.rabbitmq.com/blog/2025/04/15/rabbitmq-4.1.0-is-released>
  - 4.0 Quorum Queue Features（2024-08-28）：<https://blog.rabbitmq.com/blog/2024/08/28/rabbitmq-4.0-new-quorum-queue-features>
  - Native AMQP 1.0 / AMQP 1.0 Flow Control / AMQP 1.0 Modified Outcome：<https://blog.rabbitmq.com/blog/tags/amqp-1-0>
- 源码与仓库：<https://github.com/rabbitmq/rabbitmq-server>（队列实现 `rabbit_quorum_queue`、`rabbit_classic_queue`、`rabbit_stream_queue`；流控 `rabbit_credit_flow`；元数据 `khepri`）
- 客户端：Java client 5.x（`com.rabbitmq.client`）、Spring AMQP 3.2+（Boot 3.2+）/4.x；AMQP 1.0 客户端与 JMS 客户端见官方客户端页
- 关联文档：[Kafka 总结](../kafka/summary.md)、[RocketMQ 总结](../rocketmq/summary.md)、[分布式事务](../distributed-systems/distributed-transactions.md)、[幂等与去重](../distributed-systems/idempotency-and-dedup.md)

**未核实 / 口径不一致项**：

1. **4.2 的发布时间**：有资料写作 2026-02，官方 release information 显示 **4.2.0 为 2025-10-28**（2026-02-17 是 4.2.4）；本文按官方口径。
2. **默认队列类型**：官方 4.4 classic-queues 文档明确"classic 是默认，除非 vhost 覆盖"；"4.0 起默认改为 quorum"是流传较广的误读，本文已按官方口径修正。升级前仍建议用 `list_queues type` 核对存量队列。
3. **credit flow 默认值**：类型是二元组 `{InitialCredit, MoreCreditAfter}`，不是单值；旧资料常见 `{200, 50}`，新版本有 `{400, 200}` 说法，具体以部署版本源码/`advanced.config` 为准（待核）。
4. **lazy queue 移除版本**：本文按 4.0（CQv2 默认按需加载），官方 classic 页面未单列该条。
5. **4.3 delayed retry 的策略键名与默认值**：`delayed-retry-type`（disabled/all/returned/failed）、`delayed-retry-min`/`max` 的精确默认值未在发布说明中核实。
6. **`max_channels` 默认 2047**：沿用历史默认值，4.4 仅改名，未在本次核实的页面中确认。
7. **吞吐数字**（万级/s、250 倍事务开销）：量级/官方文档口径，强依赖消息大小、持久化、副本与硬件，不宜当基准。
8. **Java client 5.x / Spring AMQP 4.x 的最低 JDK 与 Boot 版本**：未逐版本核实，引用时以官方兼容矩阵为准。

---

## 附：一页速记

**模型**
1. RabbitMQ = exchange 路由 + queue 存储 + 逐条确认；连接多路复用 channel，vhost 做逻辑隔离。
2. 四种 exchange：direct 精确、fanout 广播、topic 按词通配（`*` 一词、`#` 零或多词）、headers 按属性；默认 exchange 是无名 direct，routing key = 队列名。
3. 路由不到就丢（除非 AE/mandatory）；扇出 N 个队列 = N 份入队/存储/投递。

**进程与流控**
4. 一连接 reader/writer、一 channel 一进程、一队列一进程；单队列单核天花板，慢队列拖整条连接。
5. credit flow 逐跳背压（二元组 `{初始, 补给}`，常见 400/200 说法，以版本源码为准），连接显示 `flow`；内存 60%、磁盘 50MB 触发 `blocked`，停发布不停消费。

**队列**
6. classic 非复制、快、可丢；quorum 每队列一个 Raft 组、默认 3 副本、多数派 confirm、delivery limit 20；stream 追加日志、按 offset 重放、retention 过期。
7. 4.0 移除镜像队列与 lazy 模式；4.3 Khepri 唯一、quorum 32 级严格优先级；4.4 原生延迟/deferred 消息。

**可靠性**
8. 不丢组合：durable 拓扑 + `delivery_mode=2` + confirm + mandatory + quorum 3 + 手动 ack + DLX + 幂等 + 对账。
9. confirm 到"队列接受"为止；ack 到"消费者处理完"为止；两段之间靠重投，必然 at-least-once。
10. 重复来源：重发、未 ack 断连、requeue、分区重放；幂等键用业务号，不用 delivery tag。

**延迟与死信**
11. DLX 四触发：reject/nack(requeue=false)、TTL 过期、maxlen、delivery-limit；队列过期不死信。
12. 延迟三方案：TTL+DLX（档位/队头阻塞）、插件（已归档，4.3+ 不可用）、4.3 delayed retry / 4.4 原生（quorum，推荐）。
13. 毒丸靠 delivery-limit + consumer timeout + DLQ 告警；classic 无原生保护。

**集群**
14. 4.3 起分区策略移除，Raft 多数派侧可写；2 节点无容错，3 节点容 1 故障，5 节点容 2。
15. quorum 副本跨 AZ（4.4 `member_placement_tag`），滚动升级一次一个节点，先查 `check_if_node_is_quorum_critical`。
16. 多机房用独立集群 + federation/shovel，不要跨机房单集群。

**选型**
17. 路由/任务队列/企业集成 → RabbitMQ；日志/流/重放 → Kafka；业务消息/延迟/事务 → RocketMQ。

**一句话**
> RabbitMQ 的所有面试题，最终都指向同一个判断：**你能不能说清"用 exchange 路由 + 逐条确认 + 每队列一个 Erlang 进程"换来了灵活投递与低延迟，并且知道这份交换在吞吐、堆积、重复与故障恢复上的代价，以及线上由谁兜底。**

# RabbitMQ 架构与 AMQP 模型

> 一句话概括：RabbitMQ 不是一个"更慢的 Kafka"，而是把「**exchange 路由 + 队列进程 + 逐条确认**」做成一套 Erlang/OTP 进程拓扑的 AMQP 消息代理；
> 一条消息从 TCP 帧到被 ack，穿过的每一个进程、每一次跨进程消息、每一处背压，决定了它的延迟下限、吞吐上限和故障形态。

预计阅读时间：大约 80 分钟

所属主题：[RabbitMQ 常见面试题总结](summary.md)

版本基线：**RabbitMQ 4.4**（4.4.0 于 2026-10-20 发布，4.4.1 于 2026-11-16 发布）。4.0（2024-09）、4.1（2025-04）、4.2（2025-10）、4.3（2026-04）的关键变化在文中单独标注；源码锚点采用 `模块:函数/参数` 或 `类名#方法名`，指向 `rabbitmq/rabbitmq-server` 主分支与 4.4 版本文档；3.x 差异逐处注明。标注 ✔ 的数值/结论在本轮对照官方文档或源码核实，未标注者见第 10 章「核实状态」。

---

## 0. 阅读路线

| 读者 | 建议阅读 | 关注点 |
| --- | --- | --- |
| 初级（会发消息即可） | 1、2.1~2.4、6.3、附：一页速记 | exchange/queue/binding/vhost 是什么，连接和 channel 怎么用，Java 客户端怎么写对 |
| 中级（日常开发与排障） | 2 全部、3、4、6.2~6.4、8.1~8.5 | 帧与消息属性、channel 级错误、进程模型、publish→ack 全链路、prefetch 与 credit |
| 高级（架构与面试） | 3.4~3.7、4.2~4.5、5、7.4~7.5、8.6~8.8、9 | 单队列单进程的边界、Khepri 迁移、AMQP 1.0 流控、4.x 特性删除的连锁影响 |
| 选型 / 平台负责人 | 1.1、5.3、6.1~6.2、7.5、8.7、9 中「边界」段落 | 什么时候不该用 RabbitMQ、协议怎么选、版本与 Erlang 基线怎么定 |

目录：

1. 定位与全景
2. AMQP 0-9-1 模型
3. Erlang/OTP 进程模型
4. 消息从 publish 到 deliver 的全链路
5. 元数据与 Khepri
6. 协议与客户端
7. 插件体系与扩展点
8. 边界与排查
9. 高频追问集
10. 参考资料与核实状态
- 附：一页速记

---

## 1. 定位与全景

### 1.1 结论：它是"消息代理"，不是"日志系统"

**结论**：RabbitMQ 的核心抽象是**被路由到队列、被消费、被确认后删除**的消息；broker 维护每条消息的投递状态。Kafka 的核心抽象是**分区追加日志 + 消费者自管 offset**，broker 不关心谁读了哪条。两者不是快慢之分，而是**状态归属**之分。

| 维度 | RabbitMQ | Kafka | 结论 |
| --- | --- | --- | --- |
| 数据生命周期 | ack 后删除（或 TTL/DLX 转移） | 按 retention 过期，消费不删除 | RabbitMQ 的队列长度≈待办量；Kafka 的长度≈时间窗 |
| broker 状态 | 每队列的消费者、未确认消息、prefetch 信用 | 每分区的 HW/LEO、每组的 offset | RabbitMQ 状态更重，换来复杂投递控制 |
| 路由能力 | exchange 四种类型 + binding + headers + 优先级 | 按 key 分区，无 broker 侧路由 | 复杂路由是 RabbitMQ 的主场 |
| 顺序 | 单队列 FIFO；多消费者并发时不再全局有序 | 分区内严格有序 | 都要靠"单消费单元"换顺序 |
| 扩展方式 | 加队列、加节点、加 consumer | 加分区、加 broker | RabbitMQ 并行单位是队列/消费者，不是分区 |
| 典型吞吐 | 万级/s（单节点，受消息大小/确认/持久化/队列数影响；3 节点 quorum、1KB 约 3 万/s）；十万级只在非持久化、多队列 benchmark 下可能 | 百万级 msg/s（批量+顺序写） | 别拿 RabbitMQ 做日志管道 |

对比细节见 [Kafka 架构总览与请求处理全流程](../kafka/architecture-and-request-flow.md)；RabbitMQ 内部的队列类型与存储在 [队列类型与存储](queue-types-and-storage.md) 展开。

**边界（选型时必须主动说）**：RabbitMQ 不适合"一份数据多下游反复重放""按时间回溯""超高吞吐日志采集"；把 RabbitMQ 当 Kafka 用（海量队列 + 长积压）会同时踩到内存、单进程队列与确认开销三个天花板。

### 1.2 核心组件图

```mermaid
flowchart LR
    P["Producer 应用"] -->|"TCP 5672<br/>AMQP 0-9-1 或 1.0"| R["rabbit_reader<br/>每连接一个进程"]
    R --> C1["rabbit_channel<br/>channel 1"]
    R --> C2["rabbit_channel<br/>channel 2"]
    C1 -->|"basic.publish"| X["Exchange<br/>类型 + bindings"]
    X -->|"routing key / headers"| Q1["Queue A<br/>rabbit_amqqueue_process"]
    X --> Q2["Queue B<br/>quorum: Ra group"]
    Q1 -->|"basic.deliver"| D["Consumer 应用"]
    Q2 --> D
    subgraph META["元数据存储（4.3+ 仅 Khepri，Raft）"]
        M["vhosts / users / exchanges / queues / bindings / policies"]
    end
    X -.-> M
    Q1 -.-> M
```

四层隔离要分清：

| 层 | 作用 | 隔离粒度 | 典型数量级 |
| --- | --- | --- | --- |
| vhost | 逻辑租户：exchange/queue/binding/权限的命名空间 | 租户/环境 | 几个到几十个 |
| connection | 一条 TCP 连接 + 一个 reader 进程 | 进程/应用实例 | 百到万级 |
| channel | 连接内的多路复用单元，协议操作都在 channel 上 | 线程/协程/任务 | 每连接个位数到几十 |
| queue | 消息存储与投递的串行单元（一个 Erlang 进程） | 队列 | 千到数万；十万级需重新设计（stream/分片/多集群） |

**边界**：vhost 不是安全边界之外的"免费隔离"——它隔离命名与权限，但共享同一节点的 CPU、内存、磁盘与调度器；一个 vhost 里的数万队列同样会拖垮整节点。真正的租户隔离要靠独立集群或至少独立节点池。

### 1.3 最小可运行示例

```bash
# 单节点启动（Docker），管理 UI 15672，AMQP 5672
docker run -d --name rabbitmq -p 5672:5672 -p 15672:15672 \
  rabbitmq:4.4-management

# 声明 vhost、用户与权限（最小权限：只给业务 vhost 配置/写/读）
rabbitmqctl add_vhost orders
rabbitmqctl add_user app 'change-me'
rabbitmqctl set_permissions -p orders app '.*' '.*' '.*'

# 看连接、channel、队列（排查第一步）
rabbitmqctl list_connections name channels -q
rabbitmqctl list_queues name type messages consumers -q
```

Java 客户端版本要求：**5.x 系列要求 JDK 8+**（官方 Java 客户端指南原文）；5.27.0 起支持 Netty 作为网络 IO。完整收发示例见 6.3。

---

## 2. AMQP 0-9-1 模型

### 2.1 连接握手：从 8 字节协议头到 vhost 授权

**结论**：AMQP 0-9-1 建连是**五步握手**：协议头 → `connection.start/start-ok`（SASL 鉴权）→ `connection.tune/tune-ok`（协商 channel-max、frame-max、heartbeat）→ `connection.open/open-ok`（选择 vhost）。RabbitMQ 4.x 的同一个 5672 端口还同时接受 AMQP 1.0，靠**协议头**分流。

```mermaid
sequenceDiagram
    participant C as Client
    participant R as rabbit_reader
    C->>R: "AMQP" 0 0 9 1（8 字节）
    R-->>C: connection.start（mechanisms / server-properties）
    C->>R: connection.start-ok（PLAIN，用户名/密码，client-properties）
    R-->>C: connection.tune（channel-max / frame-max / heartbeat）
    C->>R: connection.tune-ok（取双方较小值）
    C->>R: connection.open（virtual-host）
    R-->>C: connection.open-ok
    Note over R: 鉴权 + vhost 授权通过<br/>启动 channel_sup_sup 与 heartbeater
```

源码依据（`rabbit_reader.erl`）：

- 握手只读 **8 字节**：`handle_input(handshake, <<"AMQP", A, B, C, D, Rest/binary>>, ...)`；`{0,0,9,1}` 进入 0-9-1 分支，`{1,1,0,9}` 按 0-9-1 兼容处理。
- 协议 ID 为 3（`?PROTOCOL_ID_SASL = 3`）时判定为 **AMQP 1.0**，进程 `become` 成 `rabbit_amqp_reader`；若 1.0 客户端不使用 SASL，直接 `refuse_connection({sasl_required, ProtocolId})`。
- 握手阶段任何非法字节都会被识别：TLS ClientHello 报 `{bad_header, detected_tls}`，HTTP `GET` 报 `{bad_header, detected_http_get}`——这就是"把 HTTP 探活打到 5672 端口"在日志里的样子。
- `connection.tune` 携带 `frame_max`、`channel_max`、`heartbeat` 三个值，客户端在 `tune-ok` 里回填协商结果；`channel_max` 取双方较小值（客户端不能超过服务端上限）。
- `connection.open` 才带 `virtual_host`，服务端此时依次检查节点连接数、vhost 连接数、用户连接数、vhost 访问权限（`rabbit_access_control:check_vhost_access/4`），失败即关闭连接。

**SASL 机制**：默认 `PLAIN`、`AMQPLAIN`、`EXTERNAL`（x509，需 `rabbitmq_auth_mechanism_ssl` 插件）；`start-ok` 可带 `client-properties`（`connection_name`、`product`、`capabilities` 如 `publisher_confirms`、`basic.nack`、`connection.blocked`）。

**边界**：整个握手由 `handshake_timeout` 封顶（默认 **10000 ms**；TLS 另有 `ssl_handshake_timeout`，默认 5000 ms）；`?NORMAL_TIMEOUT = 3s` 是进入 `connection.start` 之后等待下一帧的超时，不是握手总预算。鉴权失败前还有 3s 静默延迟（`?SILENT_CLOSE_DELAY`）用于削弱连接风暴；这意味着"错误密码 + 高频重连"会把连接数打满，而不是快速失败，生产上要在客户端做指数退避。

### 2.2 帧：方法帧 + 内容头帧 + 内容体帧 + 心跳帧

**结论**：AMQP 0-9-1 把一次 `basic.publish` 拆成**三类帧**：method 帧（方法名+参数）、content header 帧（消息属性 + body 总长度）、一个或多个 content body 帧（受 frame-max 切分），外加独立的心跳帧。帧头固定 **7 字节**：`Type:8 | Channel:16 | PayloadSize:32`，帧尾 1 字节结束标记（规范值 `0xCE`），reader 会校验。

| 帧类型 | 承载 | 说明 |
| --- | --- | --- |
| method（1） | 方法 ID + 参数 | `basic.publish`、`queue.declare`、`basic.ack` 等 |
| header（2） | class-id、weight、body-size、property flags、属性表 | 一条消息只有一帧 |
| body（3） | 消息体分片 | 按 `frame_max` 切；大消息多帧 |
| heartbeat（8） | 空载荷 | 连接级保活，channel 号必须为 0 |

源码里帧的组装在 `rabbit_reader:handle_input(frame_header, <<Type:8, Channel:16, PayloadSize:32, _/binary>>, ...)`，随后读 `PayloadSize + 1` 字节（含帧尾）；超过 `frame_max` 直接 `fatal_frame_error({frame_too_large, ...})`。解出的帧交给 `rabbit_command_assembler`，返回 `{method, ...}` / `{content_header, ...}` / `{content_body, ...}` / `heartbeat` / `error`。

**边界**：

- `frame_max` 决定单帧上限，不决定单消息上限；消息可以跨多帧。但**帧越小，协议开销越大**（每帧 8 字节头尾 + 方法帧），高吞吐场景通常保持默认 128 KiB 级别，而不是为了"低延迟"调到 4 KiB。
- `heartbeat` 是**连接级**的：它在 channel 0 上收发，与业务 channel 无关；两倍心跳周期没收到对端任何帧就判定连接不可达（详见 6.1）。
- 所有 channel 的帧共享一条 TCP 流，**帧交错由协议保证**；这也是共享 channel 并发 publish 会打乱帧的根源（2.5）。

### 2.3 消息属性：哪些影响语义，哪些只是业务标签

| 属性 | 类型 | 作用 | 工程要点 |
| --- | --- | --- | --- |
| `delivery_mode` | 1/2 | 1=transient，2=persistent | **必须为 2 且队列 durable** 才谈持久化；quorum 队列本身持久 |
| `priority` | 0~255 | 消息优先级 | classic 需声明 `x-max-priority`（1~255，建议 2~4 级，每级一个子队列）；quorum 4.0~4.2 只有 normal/high 两档（2:1 配比），4.3 起固定 0~31 严格优先级且 `x-max-priority` 被忽略；无 priority 时 classic 按 0、quorum 按 4 |
| `expiration` | string（毫秒） | 单条消息 TTL | 与队列 `x-message-ttl` 取小；过期进 DLX |
| `headers` | table | 任意 KV | headers exchange 的路由依据；也是死信原因 `x-death` 的载体 |
| `correlation_id` | string | RPC 请求-响应关联 | 配合 `reply_to` 实现 RPC |
| `reply_to` | string | 回复队列名 | 可直接配合 Direct Reply-To（`amq.rabbitmq.reply-to`） |
| `message_id` | string | 业务消息 ID | 幂等去重的常用键 |
| `timestamp` | timestamp | 应用时间 | 不参与 TTL 计算（TTL 从入队算） |
| `type` | string | 应用自定义类型 | 仅业务语义 |
| `content_type` / `content_encoding` | string | MIME 类型/编码 | RabbitMQ 不解析，透传 |
| `user_id` | string | 发布者身份 | 设置后 broker 会校验，必须等于登录用户 |
| `app_id` | string | 应用名 | 观测用 |

**边界**：`delivery_mode=2` 不等于"一定不丢"——它只要求 broker 把消息写到磁盘（classic 队列还可能先落页缓存），真正的不丢需要 **durable exchange + durable queue + persistent message + publisher confirm + 消费端手动 ack** 五件套；quorum 队列则用 Raft 多数派把"写入成功"定义得更强。可靠性细节见 [可靠性与投递语义](reliability-and-delivery-semantics.md)。

### 2.4 basic 方法族与 QoS

| 方法 | 方向 | 作用 | 关键参数 |
| --- | --- | --- | --- |
| `basic.publish` | C→S | 发布到 exchange | exchange、routing_key、mandatory、immediate |
| `basic.consume` | C→S | 注册消费者（推模式） | queue、consumer_tag、no_ack、exclusive、arguments |
| `basic.deliver` | S→C | 投递消息 | consumer_tag、delivery_tag、redelivered、exchange、routing_key |
| `basic.ack` | C→S | 确认 | delivery_tag、multiple |
| `basic.nack` | C→S | 否定确认（RabbitMQ 扩展） | delivery_tag、multiple、requeue |
| `basic.reject` | C→S | 拒绝单条 | delivery_tag、requeue |
| `basic.get` | C→S | 同步拉一条 | queue、no_ack |
| `basic.qos` | C→S | 设置 prefetch | prefetch_count、global |

**QoS 的语义**：`basic.qos(prefetch_count=N)` 限制"该消费者手上未 ack 的消息数"，broker 只有在未确认数 < N 时才继续投递。它是**消费端背压**，与 3.5 的 credit flow（broker 内部流控）是两套机制。

版本变化：**4.3 起 global QoS（`global=true`，按 channel 计）被弃用且默认禁用**，per-consumer prefetch 是唯一推荐用法；如果代码里还写着 `basicQos(200, true)`，升级 4.3 会直接收到 channel 级错误。

**边界**：`basic.get` 是同步轮询，每条一次往返，吞吐极低，只适合运维脚本/低频补偿；不要用它写消费者。`no_ack=true`（autoAck）在投递瞬间就删除消息，消费者崩溃即丢，只适合可丢的指标类消息。

### 2.5 channel 复用与两级错误

**结论**：channel 是"共享一条 TCP 连接的轻量连接"。协议操作都带 16 位 channel 号，broker 按 channel 号把帧分发给对应的 `rabbit_channel` 进程。错误分两级：

| 级别 | 典型错误码 | 触发场景 | 后果 |
| --- | --- | --- | --- |
| channel（soft） | `404 NOT_FOUND` | 向不存在的 exchange publish；绑定/消费不存在的 queue | 只关闭该 channel，连接与其他 channel 存活 |
| channel（soft） | `406 PRECONDITION_FAILED` | 用不同参数重复声明同名 queue/exchange | 同上 |
| channel（soft） | `403 ACCESS_REFUSED` | 无权限访问资源 | 同上 |
| channel（soft） | `405 RESOURCE_LOCKED` | 其他连接访问 exclusive queue | 同上 |
| connection（hard） | `501 frame-error` / `503 command-invalid` / `504 channel-error` | 帧格式错误、同一 channel 号重复 open、channel 数超上限 | 关闭整条连接及其全部 channel |

源码路径：`rabbit_channel:handle_exception/2` → `rabbit_binary_generator:map_exception/2`；channel 级错误把 `channel.close` 发给 writer，channel 号 0 的错误则 `ReaderPid ! {channel_exit, Channel, Reason}` 关连接。`rabbit_channel` 中大量错误用 `rabbit_misc:protocol_error(precondition_failed, ...)` / `protocol_error(channel_error, ...)` 构造。

**关键细节（面试常错）**：channel 级错误是**异步通知**的——导致错误的那个 `basic.publish` 调用本身可能正常返回（fire-and-forget），随后客户端收到 `channel.close` 回调。所以"publish 没抛异常"不代表路由成功；要确认送达必须用 publisher confirm。

**channel 上限**：客户端与服务端在 tune 阶段协商，取较小值；服务端配置 `max_channels_per_connection`（`channel_max` 是别名），节点级还有 `channel_max_per_node`。超过上限是**连接级**异常，日志形如：

```text
channel 23: operation none caused a connection exception not_allowed:
  'number of channels opened (22) has reached the negotiated channel_max (22)'
```

### 2.6 channel 的线程安全边界

**结论**：**Channel 不是线程安全的**。官方 Java 客户端指南写得很直白：

> "Sharing `Channel` instances between threads should be avoided... Concurrent publishing on a shared channel can result in incorrect frame interleaving on the wire."

正确模型是**一线程一 channel**（或协程/任务一 channel），channel 作为长生命周期对象复用；"每条消息开一个 channel"是反模式（每次 open 是一次网络往返）。同一 channel 上"一个线程消费、另一个线程发布"通常安全，但并发 publish、并发 ack 必须自己加锁。

**为什么协议允许复用、实现却不安全？** broker 侧有独立进程串行处理，但客户端 `Channel` 内部维护 frame 序列、confirm 序号、delivery tag 等可变状态；并发调用会写乱这些状态，在 wire 上表现为帧交错或重复确认，broker 只能以 connection 级异常终止。

### 2.7 vhost：权限三元组与隔离的真实边界

**结论**：vhost 是"命名空间 + 权限边界"，不是资源边界。连接在 `connection.open` 时绑定一个 vhost，此后所有 exchange/queue/binding 操作都只在该 vhost 内解析；同名资源在不同 vhost 是不同实体。

权限是 **configure / write / read 三个正则**，按 vhost 分别授予（`rabbitmqctl set_permissions -p vhost user conf write read` 的参数顺序）：

| 权限 | 覆盖的协议操作 | 典型授予对象 |
| --- | --- | --- |
| configure | `exchange.declare/delete`、`queue.declare/delete` | 声明拓扑的服务 |
| write | `basic.publish`（exchange）、`queue.bind`（目标 queue）、`exchange.bind`（目标 exchange） | 生产者 |
| read | `basic.consume`、`basic.get`、`queue.purge`（queue）、`queue.bind`（源 exchange） | 消费者/运维 |

两个容易踩的细节：

- `queue.bind` 需要 **write 目标 queue + read 源 exchange**；`exchange.bind` 需要 write 目标 exchange + read 源 exchange。图省事可给 `.*` 三件套，做最小权限就得按这张表拆。
- 声明带 DLX 的队列额外需要 **write DLX exchange + read 源 queue**；`x-dead-letter-exchange` 必须是**同 vhost** 的 exchange（policy 本身也按 vhost 生效），跨 vhost 死信只能靠 shovel/federation 搬运。

**限额**：`rabbitmqctl set_vhost_limits -p orders '{"max-connections": 256, "max-queues": 1024}'`；`-1` 表示不限，`max-connections: 0` 可直接封禁该 vhost 的新连接。也可在 `rabbitmq.conf` 用 `default_limits.vhosts.<n>.pattern / max_connections / max_queues` 按名字模式预置。

**故障域**：vhost 之间只隔离命名、权限与元数据，**共享节点的内存、CPU、磁盘、调度器与元数据存储**；官方定性是"防误操作而非防恶意"的软隔离，资源告警与流控是全局的。互不信任的租户要独立集群。

**边界/实践**：权限检查结果会被缓存，改权限后老连接可能仍按旧权限运行直到重连；回收权限最稳的做法是删用户（其连接会被关闭）。若用户对该 vhost 没有任何权限，`connection.open` 直接失败——这是"用户建了、vhost 建了、却连不上"的最常见原因。

---

## 3. Erlang/OTP 进程模型

### 3.1 进程拓扑全景

```mermaid
flowchart TB
    subgraph CONN["连接 1（rabbit_reader 特殊进程）"]
        RD["reader<br/>解析帧 / 握手 / 心跳"]
        QC["queue collector<br/>exclusive queue 生命周期"]
        HB["heartbeater"]
        CS["channel_sup_sup"]
        subgraph CH1["channel 1"]
            C1["rabbit_channel<br/>gen_server"]
            W1["writer<br/>出站帧"]
            L1["limiter<br/>prefetch 信用"]
        end
        subgraph CH2["channel 2"]
            C2["rabbit_channel"]
            W2["writer"]
            L2["limiter"]
        end
    end
    Q1["classic queue<br/>rabbit_amqqueue_process<br/>1 个 gen_server2"]
    Q2["quorum queue 副本<br/>Ra server × 3 节点<br/>状态机 rabbit_fifo"]
    C1 -->|"deliver（cast + credit）"| Q1
    C2 -->|"deliver"| Q2
    Q1 -->|"basic.deliver"| W1
```

一句话记：**连接一个进程、channel 一个进程、队列一个进程**；每个 channel 还额外带 writer 与 limiter 两个依赖进程。

### 3.2 连接：reader 是特殊进程，不是 gen_server

`rabbit_reader` 模块头注释直接写明：

```erlang
%% Every connection (as in, a process using this module)
%% is a controlling process for a server socket.
```

它用 `proc_lib:spawn_link` 启动，自己实现 `system_continue/3`、`system_terminate/4`、`system_code_change/4`，主循环是 `mainloop/4` + `rabbit_net:recv/1` + `recvloop/4` + `handle_input/3` 的状态机（`handshake` → `frame_header` → `{frame_payload, Type, Channel, Size}`）。连接状态机为 `pre_init | securing | running | blocking | blocked | closing | closed`。

**为什么不用 gen_server？** 它需要自己控制 `{active, once}`、动态接收缓冲区（`maybe_resize_buffer/3`，128B~128KiB）与背压节流（`control_throttle/1`）；通用调用语义反而累赘，只在需要与 channel 通信时用 `gen:call(Pid, rabbit_call, ...)`。

**连接级资源**：Ranch 握手、queue collector（`tune_ok` 后启动）、heartbeater、stats timer、`channel_sup_sup`（`connection.open` 后启动）；它们随连接生灭，连接断则 exclusive/auto-delete 队列清理。

### 3.3 channel：gen_server + writer + limiter

`rabbit_channel` 头注释：

```erlang
%% rabbit_channel processes represent an AMQP 0-9-1 channels.
%% Every channel has a number of dependent processes:
%%  * A writer which is responsible for sending frames to clients.
%%  * A limiter which controls how many messages can be delivered to
%%    consumers according to active QoS prefetch and internal flow control logic.
```

channel 进程负责：方法校验、权限检查、exchange 查找与路由、队列声明/绑定、事务与 confirm 序号、consumer 注册与投递记账。writer 只做"把帧写出 socket"，limiter 只做"还能给这个 channel 投多少条"——**三者分离让慢客户端只堵 writer，不堵 channel 的路由逻辑**（但也意味着 writer 队列会积压，监听内存）。

channel 进程 hibernate 阈值 `?HIBERNATE_AFTER = 6_000` ms：空闲 6 秒后压缩堆并休眠，这是"几万空闲 channel 仍然可控"的原因之一。

### 3.4 队列：classic 单进程，quorum 是 Raft 组

**classic 队列**：`rabbit_amqqueue_process` 是 `gen_server2`，`start_link/2` 为每个队列起**一个**进程，进程名注册为队列名（`?store_proc_name(amqqueue:get_name(Q))`）。它持有 `#q{}` 状态：`backing_queue`（默认 `rabbit_variable_queue`）、`consumers`、`senders`、`msg_id_to_channel`、`ttl`、`dlx`、`max_length` 等。发布入口是异步 cast：

```erlang
handle_cast({deliver, Delivery = #delivery{sender = Sender, flow = Flow}, Delivered},
            State = #q{senders = Senders}) ->
    ... credit_flow:ack(Sender), pmon:monitor(Sender, Senders) ...
    maybe_deliver_or_enqueue(Delivery, Delivered, State);
```

**quorum 队列**：`rabbit_quorum_queue` 不再是一个本地进程，而是 **Ra（Raft 库）集群**：每个副本节点一个 Ra server，状态机是 `rabbit_fifo`，Ra system 名为 `quorum_queues`，WAL 为 `ra_log_wal`。声明队列走 `ra:start_cluster(?RA_SYSTEM, RaConfs, ...)`，扩缩容走 `ra:add_member/3` / `ra:remove_member/3`，队列记录里的 `pid` 是 `{RaName, Node}` 而不是 Erlang pid。

| 维度 | classic 队列 | quorum 队列 |
| --- | --- | --- |
| 进程数 | 1 个 gen_server2 / 队列 | 每副本 1 个 Ra server（+ 客户端 `rabbit_fifo_client` 状态） |
| 复制 | 无（4.0 起明确非复制） | Raft 多数派，默认 3 副本 |
| 顺序 | 单进程串行 | leader 串行 + Raft 日志顺序 |
| 确认语义 | 落盘即返回（非复制） | 多数派 commit 才返回 |
| 适用 | 短队列、低延迟、可丢/可重建 | 数据安全、HA、毒丸处理（`delivery-limit`） |

**边界**：quorum 队列的每个副本都是独立 Raft 组，**队列数 × 副本数 = Raft server 数**；几千个 quorum 队列意味着几万个 Raft 进程与 WAL 文件句柄，内存和恢复时间都会成为瓶颈。队列类型选择的细节见 [队列类型与存储](queue-types-and-storage.md)。

### 3.5 进程隔离与背压：credit flow

**结论**：RabbitMQ 的 broker 内部流控是**信用制（credit flow）**，不是无界投递。channel → queue 的每次 `deliver` 消耗信用，queue 处理完（或积压到阈值）后回 `{bump_credit, ...}`；channel 侧 `credit_flow:handle_bump_msg/1` 恢复，reader 侧 `control_throttle/1` 在全局 blocked 时暂停读 socket。

链路是：

```text
队列进程 mailbox 堆积 / 内存水位告警
  → queue 不再给 channel 发 credit
  → channel 的 credit_flow 进入 blocked
  → reader 的 control_throttle 停止读该连接（不再 recv）
  → TCP 接收窗口收缩，客户端 publish 阻塞
  → 若客户端声明 connection.blocked 能力，还会收到 connection.blocked 通知
```

源码证据：`rabbit_channel:init/1` 读 `classic_queue_flow_control`（默认 true）决定 `delivery_flow = flow | noflow`；`handle_cast({method, Method, Content, Flow}, ...)` 里 `credit_flow:ack(Reader)`；`handle_info({bump_credit, Msg}, ...)` 调 `credit_flow:handle_bump_msg/1`。reader 侧 `handle_other({bump_credit, Msg}, ...)` 带注释"Here we are receiving credit by some channel process"。默认信用是二元组 `{400, 200}`（初始 400 条，每处理 200 条补 200），只能在 `advanced.config` 的 `credit_flow_default_credit` 调整（老版本 `{200, 50}`）。

**边界**：credit flow 保护的是 **broker 内存**，不是"端到端不丢"；它会让 `Channel#basicPublish` 阻塞（资源告警时），所以**发布与消费连接要分开**，否则消费 ack 会被 publish 侧拖住。

### 3.6 调度器与 dirty IO 调度器

Erlang VM 有两类调度器：**普通 scheduler**（`+S`）按 reduction 调度 Erlang 进程，数量默认等于可用核数（RabbitMQ 启动脚本会感知容器 CPU 配额）；**dirty scheduler**（`+SDio` 等）跑可能阻塞的原生操作，消息存储的批量写与 fsync 走 dirty IO，不占普通 scheduler 的时间片。

这解释了 RabbitMQ 的一个反直觉现象：**消息落盘很重，但连接进程仍能及时处理心跳与 ack**——写盘在 dirty IO 上，普通 scheduler 只做内存与进程调度。用 `rabbitmq-diagnostics runtime_thread_stats` 看调度器忙闲，`scheduler_stats` 看单调度器利用率。

**边界**：dirty IO 调度器数量有限（默认与核数相关），**所有队列共享**；当大量队列同时刷盘（例如策略批量变更、节点恢复），dirty IO 会成为全局瓶颈，表现为 publish 延迟整体抬升而非单队列变慢。

### 3.7 "Erlang 进程很轻"的边界

| 成本项 | 量级 | 何时变成问题 |
| --- | --- | --- |
| 进程初始堆 | 几百字（KB 量级） | 单机几万进程仍可控 |
| 每进程 mailbox | 无界，按需增长 | 慢消费者/慢队列导致消息堆积 |
| 每 channel 进程数 | 3（channel + writer + limiter） | 10 万 channel ≈ 30 万进程，内存与调度压力显著 |
| 每 quorum 队列 | 副本数 × Ra server | 数千 quorum 队列时 WAL 与恢复时间爆炸 |
| atom 表 | 默认约 100 万，不回收 | quorum 队列名会被转成 atom（源码注释明确警告），海量随机队列名可能耗尽 |

**结论**：Erlang 进程轻在"创建与切换"，不轻在"每进程持有的业务状态"；内存问题多来自"队列/消息/连接上挂的数据太多"，而非"进程太多"。监控入口：`rabbitmq-diagnostics memory_breakdown -q --unit mb`，重点看 `connection_channels`、`queue_procs`、`quorum_ra`。

---

## 4. 消息从 publish 到 deliver 的全链路

### 4.1 时序图

```mermaid
sequenceDiagram
    participant P as Producer
    participant RD as rabbit_reader
    participant CH as rabbit_channel
    participant EX as rabbit_exchange
    participant Q as rabbit_amqqueue_process
    participant BQ as rabbit_variable_queue
    participant ST as 共享消息存储
    participant CO as Consumer
    P->>RD: method(basic.publish) + header + body 帧
    RD->>RD: 组帧、校验 frame_max、找 channel
    RD->>CH: handle_cast({method, Method, Content, Flow})
    CH->>CH: 校验 exchange 存在/写权限/消息大小/confirm 序号
    CH->>EX: rabbit_exchange:route(Exchange, Message)
    EX-->>CH: 目标队列名列表
    CH->>Q: deliver（cast，消耗 credit）
    Q->>Q: 溢出检查 / 去重 / TTL
    Q->>BQ: publish
    BQ->>ST: 大消息写共享存储，小消息内嵌索引
    Q-->>CH: confirm（开启 confirms 时）
    CH-->>P: basic.ack（publisher confirm）
    Q->>CO: basic.deliver（受 prefetch 与 credit 限制）
    CO->>Q: basic.ack
    Q->>BQ: 删除索引项 / 释放存储引用
```

### 4.2 源码走读：一次 publish 经过哪些校验

`rabbit_channel:handle_method/2` 的 `basic.publish` 分支按顺序做（4.x 源码）：

1. `check_tx_size/2`、`check_msg_size/2`：事务缓冲上限与 `max_message_size` 校验；
2. `check_write_permitted/3`：exchange 级写权限（含 topic 授权）；
3. `rabbit_exchange:lookup_or_die(ExchangeName)`：**exchange 不存在 → channel 级 404**；`check_internal_exchange/1` 拒绝直接 publish 内部 exchange；
4. `ensure_content_decoded/1`、`override_reply_to/2`、`check_expiration_header/1`、`check_routing_headers/1`：内容与 header 预处理；
5. `DoConfirm = Tx =/= none orelse ConfirmEnabled`，分配 `publish_seqno`；
6. `mc_amqpl:message/3` 转成内部格式，检查 `user_id` 与 topic 权限；
7. `rabbit_exchange:route(Exchange, Message, #{return_binding_keys => true})` 得到队列名，`rabbit_db_queue:get_targets/1` 映射为队列，最后 `rabbit_queue_type:deliver/4` 投递。

注意路由这一步：**路由在 channel 进程内完成**，是纯内存 binding 匹配；exchange 不是进程，是元数据 + 路由函数（`rabbit_exchange_type_*`）。路由无网络/磁盘开销，但 binding 数量直接影响每次 publish 的 CPU。

### 4.3 入队与持久化：小消息内嵌，大消息进共享存储

classic 队列（CQv2）的存储规则（官方 classic queues 文档）：

- 每个 vhost 有两个共享消息存储：persistent 与 transient 各一个，所有队列共用；
- **小于嵌入阈值（默认 4096 字节）的消息写进队列自己的 per-queue store/索引**，大消息进共享存储，队列索引只记位置；
- persistent 与 transient 消息**都会落盘**，区别是节点重启后 transient 被丢弃；
- 队列内存中最多保留约 **2048 条**消息，每个队列最多约 **6 个文件描述符**（索引 4 + 存储 1~2）。

4.4 变化：共享存储新文件使用 **`.sqs` 格式**（原 `.rdq` 仍可读、不自动重写），**含 `.sqs` 文件的节点不能降级到 4.3 及更早**。4.0 起 CQv1 不再支持，classic 队列明确为非复制队列。

quorum 队列则走 Ra：leader 把命令写入 Raft log，多数派持久化后 apply 到 `rabbit_fifo` 状态机；返回 confirm 的时机是**多数派 commit**，不是本地写。

**边界**：小消息内嵌 → 深队列直接吃索引内存；大消息进共享存储，多队列投递只存一份，但单队列消费反而多一次寻址。取舍见 [队列类型与存储](queue-types-and-storage.md)。

### 4.4 投递与 ack：prefetch、credit 与 requeue

队列进程按消费者优先级与 round-robin 选择消费者，投递前检查：

1. 消费者所在 channel 的 **limiter** 是否还有 prefetch 额度；
2. channel 的 credit flow 是否 blocked；
3. 消息是否过期（过期直接丢弃/进 DLX）。

投递后消息进入 `unacked` 集合，`msg_id_to_channel` 记录 `{channel pid, seq}`。收到 `basic.ack` 后从队列索引删除；收到 `basic.nack/reject(requeue=true)` 则重新入队（可能改变位置）；收到 `requeue=false` 则丢弃或进 DLX。

**channel 关闭时**：未确认消息自动 requeue；刚 ack 完立刻关 channel，ack 可能未到达队列，消息仍会重投。"短命 channel + 手动 ack"会制造重复，消费端必须幂等。细节见 [可靠性与投递语义](reliability-and-delivery-semantics.md)。

### 4.5 各阶段的失败点与代价

| 阶段 | 失败表现 | 代价/边界 |
| --- | --- | --- |
| 组帧 | 帧过大 → connection 级关闭 | frame_max 是硬上限 |
| channel 校验 | exchange 不存在 → 404 关 channel | publish 调用可能"看起来成功" |
| 路由 | 无 binding → 消息丢弃（mandatory=false）或 basic.return | 需要 alternate exchange 兜底 |
| 入队 | 队列达到 max-length → drop-head / reject-publish | `overflow` 策略决定丢旧还是拒新 |
| 持久化 | 磁盘满 → 内存/磁盘告警 → 阻塞发布 | 需要磁盘水位告警 |
| 投递 | prefetch 满 → 消息留在队列 | 消费者并行度受 prefetch 限制 |
| ack | channel 关闭 → 未确认消息重投 | 重复消费，需要幂等 |

---

## 5. 元数据与 Khepri

### 5.1 Mnesia 时代的问题

RabbitMQ 3.x 用 Erlang/OTP 自带的 Mnesia 存元数据：vhost、用户与权限、exchange/queue/binding 定义、policy、runtime parameters。Mnesia 的问题不是"不能用"，而是**网络分区时的行为不可推理**：它的复制算法假设分区时可以丢弃一侧数据，RabbitMQ 只能靠 `pause_minority`、`autoheal`、`pause_if_all_down` 等策略打补丁；分区恢复后两侧可能都写过同一实体，需要人工判断冲突；高并发元数据操作还会因表锁产生人为延迟。

### 5.2 Khepri：基于 Ra/Raft 的树形元数据存储

Khepri 是 RabbitMQ 自研的元数据存储（项目 `rabbitmq/khepri`），与 quorum queue/stream 共用 **Raft**：写入需多数派确认，分区时少数派不可写。数据组织成**路径树**，节点上挂 vhost/queue/binding，天然支持前缀遍历（`list_queues` 等）。

| 维度 | Mnesia | Khepri |
| --- | --- | --- |
| 共识 | 自定义复制 + 分区策略 | Raft 多数派 |
| 分区行为 | 可能双写冲突，需要策略 | 少数派不可写，行为确定 |
| 并发写 | 表锁，可能人为延迟 | 串行事务，无锁 |
| 运维 | 备份/恢复心智成熟 | 4.0 起支持，4.3 起唯一 |
| 启动恢复 | 大集群可能分钟级 | 官方基准显著更快（见 5.3） |

官方基准（1000 vhosts 场景）：`start_app` 从 419s 降到 16s，滚动重启从 1447s 降到 106s；但 100,000 classic queues 场景 Khepri 的滚动重启反而更慢（307s vs 185s）——"Khepri 全面更快"不成立，取决于元数据形状。

### 5.3 版本时间线（必须记准）

| 版本 | Khepri 状态 | 操作 |
| --- | --- | --- |
| 3.13 | 实验性，**不支持**，且 3.13 启用后无法升级到 4.x | 生产不要开 |
| 4.0 | 完全支持，**Mnesia 仍是默认** | `rabbitmqctl enable_feature_flag --opt-in khepri_db` |
| 4.2 | **新集群默认 Khepri**；老集群升级后仍用 Mnesia，直到显式启用 | 建议升级后 `enable_feature_flag all` |
| 4.3 | **唯一支持的元数据存储**；Mnesia 及 `pause_minority`/`autoheal` 等分区策略被移除 | 未启用则在 4.3 启动时自动迁移 |
| 4.4 | 仅 Khepri（库 0.19.3） | 无迁移动作 |

**边界**：4.3 的"启动时自动迁移"让首次启动时间不可控（百万实体可能几十分钟），且要求集群健康，升级窗口要预留；迁移后**不能回退 Mnesia**，只能蓝绿。

### 5.4 迁移、备份与恢复的变化

- **迁移**由 `khepri_mnesia_migration` 完成：先同步成员视图，再用 Mnesia backup/restore 做一致性拷贝（期间可写，末尾短暂暂停），失败整体回滚。启用要求所有节点在线且集群健康，不能停机启用。
- **definitions 与存储无关**：`rabbitmqctl export_definitions` 在 Mnesia 节点导出的 JSON 可直接导入 Khepri 节点，这是跨版本/跨集群迁移拓扑的推荐方式。
- **备份心智要换**：Khepri 是 Raft 集群，单节点数据目录只是副本之一；一致性备份应"停写 + 全节点快照"或"导出 definitions + 队列数据单独迁移"，不能照搬"Mnesia 直接拷目录"的做法。

**边界**：Khepri 写超时会以异常形式抛给上层（Raft 无法达成多数派时），RabbitMQ 大部分路径已适配"元数据写可能失败"，但仍有边角路径可能让某些 Erlang 进程崩溃；4.2 的 known issues 明确列了"批量删除比 Mnesia 慢"和"节点数据永久丢失后难以重新加入"两点。

---

## 6. 协议与客户端

### 6.1 协议矩阵

| 协议 / 接口 | 端口（默认） | 实现方式 | 适用 |
| --- | --- | --- | --- |
| AMQP 0-9-1 | 5672（TLS 5671） | 核心，`rabbit_reader` | 传统客户端、插件生态最全 |
| AMQP 1.0 | **5672 共用**（协议头分流） | 4.0 起核心，`rabbit_amqp_reader` | 新应用推荐；细粒度流控 |
| MQTT | 1883 / 8883 | `rabbitmq_mqtt` 插件 | IoT、弱网设备 |
| STOMP | 61613 | `rabbitmq_stomp` 插件（4.4 起独立实现，不再基于 0-9-1） | 简单文本协议集成 |
| Web-STOMP / Web-MQTT | 15674 / 15675 | 插件 | 浏览器 |
| HTTP 管理 API | 15672 | `rabbitmq_management` | 运维、拓扑管理、监控 |
| Prometheus | 15692 | `rabbitmq_prometheus` | 指标采集 |

**边界**：不是所有特性跨协议等价。AMQP 1.0 **不支持事务**；channel interceptor（Sharding 等插件依赖）只支持 0-9-1；管理 UI 的 exchange/queue 速率只对 0-9-1 展示；跨协议转换有信息损失（headers 与 annotations 映射见官方 Inter-Protocol Property Conversions）。

### 6.2 AMQP 1.0：好在哪、代价是什么

**结论**：AMQP 1.0 是 ISO/OASIS 标准，模型是 **connection → session → link**（link 是单向的发送或接收端点），而不是 0-9-1 的 connection → channel。4.0 把它变成核心协议（原 `rabbitmq_amqp1_0` 插件变成 no-op，只为升级兼容），官方称峰值吞吐比 3.13 翻倍以上。

| 维度 | AMQP 0-9-1 | AMQP 1.0 |
| --- | --- | --- |
| 复用单元 | channel | session，内含多条 link |
| 流控 | `basic.qos` prefetch（按 consumer/channel） | link credit，可按 link 精细控制、可暂停/恢复 |
| 路由表达 | exchange + routing key | address + terminus（可带 filter） |
| 事务 | 有限支持（tx class） | **不支持** |
| 消息模型 | properties + headers | properties / application-properties / annotations / body sections |
| 生态 | 插件、拦截器、管理 UI 速率 | 新应用首选，部分运维功能缺失 |

**1.0 的独特能力**：link 级细粒度流控（可暂停/恢复、单连接高效双向）、streams 的服务端过滤、队列本地性、`modified` outcome 控制重投与延迟、`x-opt-delivery-time`、sender settle mode `mixed`。

**代价**：客户端生态不如 0-9-1；Spring AMQP 默认抽象仍以 0-9-1 为主；消息速率等管理功能缺失。**选型**：新项目/跨语言/精细流控 → 1.0；依赖插件的老体系 → 0-9-1，两者可同集群共存。

### 6.3 Java 客户端 5.x：可运行示例

依赖（Maven）：

```xml
<dependency>
  <groupId>com.rabbitmq</groupId>
  <artifactId>amqp-client</artifactId>
  <version>5.27.0</version>
</dependency>
```

完整示例（发布端开启 confirm，消费端手动 ack + prefetch，一线程一 channel）：

```java
import com.rabbitmq.client.*;

public class AmqpDemo {
    public static void main(String[] args) throws Exception {
        ConnectionFactory cf = new ConnectionFactory();
        cf.setHost("localhost");
        cf.setPort(5672);                 // TLS 用 5671
        cf.setVirtualHost("orders");
        cf.setUsername("app");
        cf.setPassword("change-me");
        cf.setRequestedHeartbeat(30);     // 服务端默认建议 60s，客户端只能调小
        cf.setAutomaticRecoveryEnabled(true); // 5.x 默认开启

        try (Connection conn = cf.newConnection("demo:publisher");
             Channel ch = conn.createChannel()) {   // 自动分配 channel 号
            ch.exchangeDeclare("order.events", BuiltinExchangeType.TOPIC, true);
            ch.queueDeclare("order.created", true, false, false, null);
            ch.queueBind("order.created", "order.events", "order.created.#");

            ch.confirmSelect();                       // publisher confirm
            AMQP.BasicProperties props = new AMQP.BasicProperties.Builder()
                    .deliveryMode(2)                  // persistent
                    .messageId("order-1001")
                    .contentType("application/json")
                    .build();
            ch.basicPublish("order.events", "order.created.cn",
                    props, "{\"id\":1001}".getBytes());
            ch.waitForConfirmsOrDie(5_000);           // 等 broker 确认
        }

        // 消费端：独立连接，prefetch=20，手动 ack
        try (Connection conn = cf.newConnection("demo:consumer");
             Channel ch = conn.createChannel()) {
            ch.basicQos(20);
            ch.basicConsume("order.created", false, (tag, d) -> {
                System.out.println(new String(d.getBody()));
                ch.basicAck(d.getEnvelope().getDeliveryTag(), false);
            }, tag -> {});
            Thread.sleep(Long.MAX_VALUE);
        }
    }
}
```

要点：

- `Connection` / `Channel` 在 5.x 实现 `AutoCloseable`，try-with-resources 可用；
- `confirmSelect()` + `waitForConfirmsOrDie()` 是确认送达 broker 的**最常用手段之一**；也可用异步 `ConfirmListener` 批量回调，或事务 channel（吞吐代价约 250 倍，不推荐）。publish 本身是异步的；
- `basicQos(20)` 必须在 `basicConsume` 之前设置，且不要用 `global=true`（4.3 起弃用）；
- 消费失败用 `basicNack(..., requeue=true)` 会立刻重投，容易形成毒丸循环——生产上应配合重试计数/DLX。

### 6.4 客户端线程安全边界速查

| 对象 | 线程安全 | 正确用法 |
| --- | --- | --- |
| `ConnectionFactory` / `Connection` | 是 | 启动时建工厂；每实例 1~2 条连接（发布/消费分离） |
| `Channel` | **否** | 一线程一 channel，或加锁 |
| `Consumer` 回调 | 同一 channel 内串行 | 回调里不做长阻塞，需要并行就分 channel |
| delivery tag | channel 内唯一，重连后重置 | ack 必须用当前 channel 的 tag |

**恢复语义**：5.x 默认自动恢复，会重连、重建 channel/topology/consumer，但**不重发断连期间 publish 的消息**（直接丢失，靠 confirm + 业务重发）；channel 级异常与已关闭 channel 不触发恢复。

---

## 7. 插件体系与扩展点

### 7.1 启用方式与清单

```bash
rabbitmq-plugins list                 # 看可用/已启用
rabbitmq-plugins enable rabbitmq_management rabbitmq_prometheus
rabbitmq-plugins disable rabbitmq_mqtt
rabbitmq-diagnostics status           # 确认插件与监听端口
```

插件持久化在 `enabled_plugins`；启用/禁用是**节点级**操作，集群需逐节点执行（部分要求全集群一致）。4.0 起 `rabbitmq_amqp1_0` 是 no-op，只为兼容老配置。

### 7.2 管理与可观测插件

`rabbitmq_management`（UI/HTTP API 15672，大集群查询很重）、`rabbitmq_management_agent`（指标采集，队列多时耗 CPU）、`rabbitmq_prometheus`（`/metrics` 15692）、`rabbitmq_top`（进程排行，短开）。

### 7.3 Shovel 与 Federation：两种"跨 broker 移动消息"

**Shovel** 从源队列消费并转发到目标 exchange/queue，语义是"移动"，适合迁移、跨机房汇聚、灾备；**Federation** 把上游 exchange/queue 联邦到下游，语义是"按需复制"，适合多活与边缘聚合。边界：Shovel 是"另一个消费者"，会与业务消费者竞争源队列消息；Federation 依赖上游可用，上游挂了下游只能读已缓存部分；两者都受网络与确认语义约束。

### 7.4 路由扩展：consistent-hash 与 4.x 的变化

- **consistent-hash exchange**（历史插件 `rabbitmq_consistent_hash_exchange`）按 routing key 哈希把消息分散到绑定队列，用哈希环减少扩缩容时的重排，适合拓扑会变的"同 key 固定队列"分片消费。
- **`x-modulus-hash` 在 4.4.0 从 `rabbitmq_sharding` 插件移入 core**（4.4.0 release notes 原文：moved from rabbitmq_sharding to the core），并改为稳定路由：binding 集合不变时，同 routing key 永远落到同一目标（含节点重启）。它按 `hash(routing key) mod N` 选目标，**N 变化会整体重排**，适合静态拓扑；与上面的 `x-consistent-hash` 正好是"简单稳定 vs 动态少迁移"的取舍。
- **exchange-to-exchange binding**、**alternate exchange**、**sender-selected distribution** 都是 0-9-1 扩展，用于多级路由与不可路由兜底。

### 7.5 delayed-message exchange：3.x 心智必须更新

**3.x 的做法**：安装社区插件 `rabbitmq-delayed-message-exchange`，声明 `x-delayed-message` exchange，消息带 `x-delay` header，由插件暂存到点再投递；该实现依赖"消息可被插件持有"，在 CQv2/quorum 时代出现严重架构限制。

**4.x 的现状**（官方 4.3 发布说明）：

> "Historically, scheduling relied on the community-supported rabbitmq-delayed-message-exchange plugin. Due to severe architectural limitations, that plugin has been deprecated and archived."

替代路径分三类：

| 需求 | 4.x 方案 | 版本 |
| --- | --- | --- |
| 失败重试退避（quorum） | `x-delayed-retry-type` + `x-delayed-retry-min/max`，按 `min(min * delivery-count, max)` 退避，消息不重写 | 4.3 |
| 指定投递时间（quorum） | AMQP 1.0 `x-opt-delivery-time`（绝对时间）；消费端 `modified` outcome 延迟重投 | 4.4 |
| 任意延迟消息（业务级） | TTL + DLX 两级队列，或外部调度器/定时服务 | 一直可用 |

**边界**：`x-delayed-retry-*` 只作用于**重投**（returned/failed），不是"生产者指定任意延迟"；真正的"延迟 2 小时发优惠券"仍需 TTL+DLX 或调度服务。TTL+DLX 的坑（队头阻塞、TTL 精度）见 [TTL、死信、延迟与优先级](ttl-dlx-delay-and-priority.md)。

---

## 8. 边界与排查

### 8.1 单连接 / 单 channel 打满

| 症状 | 根因 | 处理 |
| --- | --- | --- |
| 单连接吞吐上不去，CPU 单核高 | 一个 reader 进程串行解析该连接所有帧 | 拆多连接（发布/消费分离、按业务拆） |
| publish 延迟抖动，confirm 变慢 | 单 channel 进程串行处理 + confirm 记账 | 多 channel（每线程一个），但别超过几十 |
| 连接数暴涨后新连接被拒 | `connection_max`、vhost/user 连接限额 | 用连接池/共享连接；查客户端泄漏 |
| `channel_max` 报错 | 每连接 channel 超协商上限 | 提高 `max_channels_per_connection` 或复用 channel |

### 8.2 channel 泄漏

**识别**：

```bash
rabbitmqctl list_connections name channels -q     # 每连接 channel 数
rabbitmqctl list_channels -q                      # pid user consumer_count messages_unacknowledged
rabbitmq-diagnostics memory_breakdown -q --unit mb  # connection_channels 项
```

管理 UI 的 channel churn 图：**open 速率长期高于 close 速率**就是泄漏。常见原因：每次请求 `createChannel()` 不 close、异常路径没关 channel、连接池只池化 connection 不池化 channel。

**代价**：每 channel 在 broker 侧是 3 个进程 + 状态；泄漏表现为 RAM/CPU 双高，且 `channel_max` 先耗尽。

### 8.3 大消息对内存的影响

- `max_message_size` 限制单条消息（**4.x 默认 16 MiB = 16,777,216 B，可配上限 512 MiB**；3.13 及以前默认 128 MiB，4.0 下调）；大消息进共享存储，但**投递时要读入内存**再分帧；队列积压 + 大消息 = 内存告警 → 阻塞发布，形成"消费慢 → 内存高 → 发布停"的连锁。

**实践**：消息体超过几百 KB 就改用对象存储 + 消息只带引用；必须发大消息时同步调大 `max_message_size`、客户端 `requestedFrameMax`，并给队列设 `max-length-bytes`。

### 8.4 vhost 与权限误配

| 现象 | 原因 | 排查 |
| --- | --- | --- |
| `403 ACCESS_REFUSED` 关 channel | 用户无 configure/write/read 权限 | `rabbitmqctl list_permissions -p <vhost>` |
| 连接建立成功但一操作就断 | vhost 不存在或用户无 vhost 访问权 | `rabbitmqctl list_vhosts`、连接日志 |
| 消费者收不到消息 | 绑定键写错 / exchange 类型不匹配 | 管理 UI 的 exchange bindings、`rabbitmqctl list_bindings` |
| 声明队列 406 | 已有队列参数不同（durable/args） | 对比 `rabbitmqctl list_queues name durable arguments` |

### 8.5 协议版本不匹配

`rabbit_reader` 会把典型误配写进日志，这是最快的定位线索：

| 日志 | 含义 | 处理 |
| --- | --- | --- |
| `{bad_header, detected_tls}` | 把 TLS 客户端打到了明文端口 | 客户端改 5671 或服务端开 TLS listener |
| `{bad_header, detected_http_get}` | HTTP 探活打到了 5672 | 探活改 15672 或 TCP 探活 |
| `{sasl_required, 3}` | AMQP 1.0 客户端未启用 SASL | 客户端开启 SASL PLAIN |
| `invalid_frame_end_marker` | 帧尾错误/代理截断 | 查中间代理、抓包 |
| `frame_too_large` | 客户端 frame_max 大于服务端 | 对齐 `frame_max` |

### 8.6 Khepri 迁移失败与恢复

| 阶段 | 失败表现 | 处理 |
| --- | --- | --- |
| 启用前/迁移中 | 节点离线；迁移报错回滚 | 先恢复集群再启用；修日志后重试 |
| 4.3 首次启动 | 自动迁移耗时长、启动超时 | 预留窗口；提前在 4.2 启用 flag |
| 迁移后 | 无法回退 Mnesia | 只能蓝绿；definitions 可导出导入 |
| 节点数据丢失 | 无法重新加入（丢了 feature flags/成员状态） | 按 failure-recovery 文档重建节点 |

### 8.7 Erlang/OTP 版本基线（易错点）

| RabbitMQ | 最低 OTP | 最高 OTP | 备注 |
| --- | --- | --- | --- |
| 4.4.0 / 4.4.1 / 4.3.8 / 4.3.7 | 27.0 | **29.x** | Erlang 29 自 4.4.0/4.3.7 起支持；Erlang 28 自 4.4.0/4.3.6 起完整支持 |
| 4.3.6 | 27.0 | 28.x | — |
| 4.3.5 / 4.3.4 / 4.3.3 / 4.2.9 | 27.0 | 27.x | 最高 27.x，Erlang 28/29 不支持 |
| 4.2.0~4.2.8 / 4.1.x / 4.0.4~4.0.9 | **26.2** | 27.x | 4.0.4 起支持 OTP 27；4.2.0 起 Erlang 28 仅限全新集群 |
| 4.0.1~4.0.3 | 26.2 | 26.2.x | 4.0 初期只支持 OTP 26 |
| 3.13.x | 26.0 | 26.2.x | 已 EOL，Erlang 26 也已 EOL |

**重要纠偏**：官方矩阵把 **4.2.0~4.2.8** 的最低 OTP 定为 **26.2**（最高 27.x），而 **4.2.9 与 4.3.3~4.3.5 并列在 27.0**——4.2.9 是 4.2 系列里单独抬高门槛的补丁。因此"4.2 全线要求 27"不成立，"4.3 起最低 27"成立（4.2.9 按 4.3 门槛对待）。

### 8.8 排查命令与指标

常用：`rabbitmq-diagnostics status/alarms`、`memory_breakdown -q --unit mb`、`rabbitmqctl list_queues/list_connections`；重点看 `messages_ready`（积压）、`messages_unacknowledged`（prefetch 占满）、churn、`disk_free`、`mem_used`。集群与流控体系见 [流控、集群与高可用](flow-control-cluster-and-ha.md)。

---

## 9. 高频追问集

**Q1：Connection 和 Channel 的区别？**
Connection 是一条 TCP 连接 + 一个 reader 进程 + 鉴权/vhost 上下文；Channel 是连接内的多路复用单元，broker 侧一个 `rabbit_channel` 进程 + writer + limiter。Connection 贵（TCP、TLS、鉴权），Channel 便宜（一次 open 往返），所以"连接共享、channel 按线程开"。

**Q2：为什么 Channel 不是线程安全的？**
客户端 `Channel` 维护帧序列、confirm 序号、delivery tag 等可变状态；并发调用会打乱帧顺序与确认记账，broker 只能以 connection 级异常关闭。官方要求一线程一 channel；"一线程消费、另一线程发布"通常安全，并发 publish 必须加锁。

**Q3：RabbitMQ 为什么用 Erlang？**
消息代理的本质是"海量连接 + 每连接/每队列的隔离状态 + 轻量定时器"。Erlang 的抢占式轻量进程、无共享消息传递、监督树正好匹配：一个连接或队列崩溃不影响其他，队列进程串行保证 FIFO，心跳成本极低。代价是运维要懂 Erlang VM（调度器、内存、atom），生态工具不如 JVM。

**Q4：队列为什么是单进程？**
为了**顺序与简单**：入队、出队、ack、TTL、DLX 都在一个进程内串行，无需锁；FIFO 与 delivery tag 记账天然正确。并行度靠"多队列 + 多消费者"，而不是"一个队列多进程"。边界是单队列吞吐受单核与单进程 mailbox 限制——这也是 quorum 队列要把复制拆到多个 Ra server、但**排序仍由 leader 串行**的原因。

**Q5：AMQP 1.0 好在哪？**
标准协议（ISO/OASIS）、connection/session/link 模型、link 级 credit 流控（可暂停/恢复）、`modified` outcome、`x-opt-delivery-time`、streams 服务端过滤。4.0 起原生、性能翻倍；代价是不支持事务、部分管理功能缺失、生态不如 0-9-1。

**Q6：Khepri 解决什么？**
Mnesia 分区时可能双写冲突、靠策略打补丁，高并发元数据操作有锁延迟。Khepri 用 Raft：多数派才可写、行为确定、串行事务无锁。4.0 可选、4.2 新集群默认、4.3 唯一。

**Q7：channel 级错误和 connection 级错误怎么区分？**
404/403/405/406 是 channel 级（soft）：关 channel，连接可用，客户端应重建 channel；帧错误、重复 channel 号、channel 数超限是 connection 级（hard）：关整条连接，所有 channel 失效。判断依据：错误码 + 客户端收到 `channel.close` 还是 `connection.close`。

**Q8：prefetch 和 credit flow 是一回事吗？**
不是。prefetch 是**消费端 QoS**：限制某 consumer 未 ack 的消息数，由 `basic.qos` 设置，作用在 limiter；credit flow 是 **broker 内部流控**：队列按处理能力给 channel 发信用，channel 阻塞后 reader 停止读 socket。前者决定"给消费者多少"，后者决定"broker 还能不能收"。

**Q9：一条消息 publish 后经历了什么？**
reader 组帧 → channel 校验（exchange/权限/大小/confirm 序号）→ exchange 路由（纯内存 binding 匹配）→ 投递到每个目标队列进程（cast + credit）→ 入队/落盘（小消息内嵌、大消息共享存储；quorum 走 Raft）→ confirm 回发布者 → 按 prefetch 投递给消费者 → ack 后删除。

**Q10：4.x 为什么移除镜像队列和 lazy queue？**
镜像队列在分区下语义差、性能差，被 quorum（Raft）取代；lazy 在 3.12 起被 CQv2 的"默认近似 lazy"吸收（`x-queue-mode=lazy` 被忽略），4.0 随 CQv1 退出。要 HA 用 quorum，不要再配 `ha-mode`/`x-queue-mode`。

**Q11：怎么判断 channel 泄漏？**
`list_connections name channels` 看单连接 channel 数是否持续增长；churn 图 open 长期高于 close；`memory_breakdown` 的 `connection_channels` 持续上涨。修复：复用 channel、异常路径 finally close、按线程池限制总数。

**Q12：RabbitMQ 4.4 升级前最该检查什么？**
① OTP 27~29；② 是否还有 mirroring/lazy 配置（4.0 起无效）；③ Khepri 是否已启用（4.3 强制）；④ 是否有 `basicQos(global=true)`、transient 非独占队列等 4.3 弃用项；⑤ 客户端版本与协议；⑥ `.sqs` 文件不可降级。

---

## 10. 参考资料与核实状态

官方文档（RabbitMQ 4.4）：

- 元数据存储与 Khepri：<https://www.rabbitmq.com/docs/metadata-store>；启用与迁移：<https://www.rabbitmq.com/docs/metadata-store/how-to-enable-khepri>
- Erlang/OTP 兼容矩阵：<https://www.rabbitmq.com/docs/which-erlang>
- 连接：<https://www.rabbitmq.com/docs/connections>；channel：<https://www.rabbitmq.com/docs/channels>；心跳：<https://www.rabbitmq.com/docs/heartbeats>
- AMQP 1.0：<https://www.rabbitmq.com/docs/amqp>；AMQP 0-9-1 规范与扩展：<https://www.rabbitmq.com/docs/specification>
- classic 队列：<https://www.rabbitmq.com/docs/classic-queues>；quorum 队列：<https://www.rabbitmq.com/docs/quorum-queues>
- Java 客户端指南：<https://www.rabbitmq.com/client-libraries/java-api-guide>
- 发布信息（4.4.0 2026-10-20、4.4.1 2026-11-16）：<https://www.rabbitmq.com/release-information>
- 4.0 新特性：<https://www.rabbitmq.com/docs/4.0/whats-new>；4.3 发布说明：<https://www.rabbitmq.com/blog/2026/04/23/rabbitmq-4.3-release>

源码锚点（`rabbitmq/rabbitmq-server`，主分支；4.x 模块名已核实）：

| 锚点 | 路径 | 本文用途 |
| --- | --- | --- |
| `rabbit_reader:handle_input/3`、`version_negotiation/2`、`handle_frame/4`、`process_frame/3`、`create_channel/2` | `deps/rabbit/src/rabbit_reader.erl` | 握手、协议分流、帧解析、channel 懒创建 |
| `rabbit_channel:handle_method/2`、`deliver_to_queues/3`、`handle_exception/2` | `deps/rabbit/src/rabbit_channel.erl` | publish 校验与路由、channel/connection 错误分流 |
| `rabbit_amqqueue_process:init/1`、`handle_cast/2`（`{deliver, ...}`）、`maybe_deliver_or_enqueue/3` | `deps/rabbit/src/rabbit_amqqueue_process.erl` | classic 队列单进程与入队 |
| `rabbit_quorum_queue:declare/2`、`start_server/1`、`recover/2`、`do_add_member/4` | `deps/rabbit/src/rabbit_quorum_queue.erl` | quorum 队列 = Ra 集群，状态机 `rabbit_fifo` |
| `rabbit_exchange:route/3`、`rabbit_exchange:lookup_or_die/1` | `deps/rabbit/src/rabbit_exchange.erl` | 路由与 exchange 查找 |
| `rabbit_db_queue:get_targets/1`、`rabbit_queue_type:deliver/4` | `deps/rabbit/src/rabbit_db_queue.erl`、`rabbit_queue_type.erl` | 路由结果到队列投递 |
| `rabbit_msg_store`（共享消息存储） | `deps/rabbit/src/rabbit_msg_store.erl` | 大消息落盘（4.4 `.sqs`） |
| `ConnectionFactory#newConnection`、`Channel#basicPublish`、`Channel#basicConsume`、`Channel#basicAck` | `rabbitmq-java-client` 5.x | 客户端用法与线程安全 |

**核实状态**（本轮逐项对照官方文档/源码）：

- ✔ 4.4.0 发布日 2026-10-20、4.4.1 2026-11-16；which-erlang：4.4.0/4.4.1 最低 OTP 27.0、最高 29.x；4.2.0~4.2.8 最低 26.2，4.2.9 与 4.3.x 同为 27.0。
- ✔ 默认值：`max_message_size` 16 MiB（上限 512 MiB，4.0 从 128 MiB 下调）、`handshake_timeout` 10000 ms、`frame_max` 131072、`channel_max` 2047、`credit_flow_default_credit={400,200}`。
- ✔ 优先级：classic 0~255（`x-max-priority`，建议 2~4 级）；quorum 4.3 前 normal/high 2:1，4.3+ 0~31 严格且忽略 `x-max-priority`。
- ✔ Khepri：3.13 实验、4.0 可选、4.2 新集群默认、4.3 唯一并移除 Mnesia/分区策略；AMQP 1.0 自 4.0 为核心、插件 no-op、不支持事务；CQv1 4.0 起不支持、lazy 3.12 起被忽略。
- ✔ channel 软错误（404/406/403/405）、超 channel_max 为连接级、关闭 channel 未确认消息重投；心跳 60s、双方 0 才关闭。
- ✔ Java 5.x 需 JDK 8、5.27 支持 Netty、自动恢复默认开、共享 channel 并发 publish 会触发连接级异常；延迟消息插件已归档，4.3 delayed retry、4.4 `x-opt-delivery-time`。

**未在本轮逐项核实**（部署前以 `rabbitmq-diagnostics environment` 与实际版本为准）：quorum 默认 3 副本、每 Erlang 进程内存的精确数字；`vm_memory_high_watermark` / `disk_free_limit` 的默认值本文未展开。

---

## 附：一页速记

1. **定位**：RabbitMQ 是"路由 + 逐条确认 + ack 后删除"的消息代理；Kafka 是"分区日志 + offset"。选型看状态归属与路由需求，不看单纯吞吐。
2. **四层隔离**：vhost（命名/权限）→ connection（TCP + reader 进程）→ channel（多路复用单元）→ queue（串行存储与投递单元）。
3. **握手与帧**：`AMQP 0 0 9 1` → start/start-ok（SASL）→ tune/tune-ok（channel-max/frame-max/heartbeat）→ open/open-ok（vhost）；5672 同收 1.0，靠协议头分流。帧 = method/header/body/heartbeat，帧头 7 字节（Type 8 + Channel 16 + Size 32）+ 1 字节帧尾；publish = 方法帧 + 属性帧 + N 体帧。
4. **两级错误**：404/406/403/405 关 channel；帧错误、重复 channel 号、channel 超限关连接；publish 不抛异常 ≠ 路由成功。
5. **进程模型**：连接 1 个 reader；每 channel 1 个 gen_server + writer + limiter；classic 队列 1 个 gen_server2（单进程换 FIFO，并行靠多队列）；quorum 每副本 1 个 Ra server（Raft，状态机 rabbit_fifo）。
6. **背压两条链**：prefetch（未 ack 上限）与 credit flow（队列发信用 → reader 停读 → TCP 窗口收缩 → publish 阻塞）；发布与消费连接要分离。
7. **全链路**：reader 组帧 → channel 校验/路由 → 队列 cast → 落盘（小消息内嵌、大消息共享存储、quorum 走 Raft）→ confirm → 按 prefetch 投递 → ack 删除。
8. **元数据**：Mnesia → Khepri（Raft 树）；3.13 实验、4.0 可选、4.2 新集群默认、4.3 唯一；未启用则 4.3 启动时迁移，迁移后不可回退。
9. **协议**：0-9-1（插件/事务/channel）、1.0（session+link、link credit、无事务、4.0 原生且更快）、MQTT/STOMP、HTTP API 15672、Prometheus 15692。
10. **客户端**：Connection 可共享、Channel 不可并发；一线程一 channel；confirm + 手动 ack + prefetch；5.x 自动恢复但不重发断连期间的 publish。
11. **插件与排查**：management/prometheus/shovel/federation；延迟消息插件心智已死（4.3 delayed retry / TTL+DLX）；排查先看 alarms、memory_breakdown、channel 数，协议误配看 `bad_header` 日志。
12. **一句话**：性能与稳定最终落在"一连接一 reader、一 channel 一进程、一队列一进程"的拓扑上——队列数、channel 数、消息大小与确认方式决定它是在舒服搬消息，还是在 mailbox 与内存告警之间挣扎。

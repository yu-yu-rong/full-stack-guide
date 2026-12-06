# Dubbo 常见面试题总结

> 一句话概括：Dubbo 面试真正考的不是"背十层、背六种容错"，而是"你能否说清一条 Java 接口调用如何被拆成**代理 → 选址 → 编解码 → 传输**四段，以及每一段在什么条件下会失效、代价由谁承担"。

预计阅读时间：大约 90 分钟

本文按面试真实提问顺序组织：基础认知 → 架构与一次调用 → SPI 扩展 → 服务暴露与引用 → 协议与线程模型 → 序列化 → 注册发现 → 集群容错 → 治理与可靠性 → Triple 与跨语言 → 可观测与运维 → 版本与选型 → 快问快答 → 答题模板。每题都给出**一句话结论 + 展开要点（2~4 点）+ 追问方向**；机制深挖不在这里展开，统一链接到专题文档。

> 版本基线：**Dubbo 3.3.x**（写作时最新 3.3.7，2026-10 发布；3.3.6 引入 Affinity Router、方法级 TPS 限流、Mutiny 与 Spring 6 安全插件）。**JDK 基线仍是 Java 8**，3.3.7 的 Release note 写的是 "Add JDK 25 support"；官方兼容矩阵列的是 8/17/21，9–16、18–20、22–24 未逐一声明——面试时说"3.3.x 仍支持 Java 8，3.3.7 起可跑 JDK 25"比说"支持 8 到 25"更准确。下文默认值——`timeout=1000ms`、`retries=2`、端口 `20880`、QoS `22222`、`payload=8MB`、业务线程 `200`——取自 3.2.6/3.3 源码常量与官方文档，**均为默认值、以所用版本的官方文档为准**；2.7 与 3.x 的差异在相关章节单独标注。

---

## 0. 怎么用这篇文档

### 0.1 答题四段式

面试官问"为什么 Dubbo 默认单连接"，只答"因为性能好"只能拿 30 分。用四段式组织：

| 层次 | 内容 | 作用 |
| --- | --- | --- |
| ① 结论 | 一句话给出判断 | 让面试官知道你有整体认知 |
| ② 机制 | 2~4 个关键点，最好带一个类名或参数 | 证明不是背的 |
| ③ 边界 | 什么时候不成立、代价是什么 | **区分中级与高级的分水岭** |
| ④ 实践 | 项目里怎么用、踩过什么坑 | 把知识变成经验 |

**示例一：为什么 Dubbo 默认单连接？**

> **结论**：因为 dubbo 协议跑在 **NIO 异步 IO** 上，一条 TCP 连接可以同时挂大量未完成请求，并发度由服务端线程池决定，不由连接数决定。
>
> **机制**：消费端每次调用登记一个 `DefaultFuture` 就返回，响应靠 **request id 配对、允许乱序**；服务端每个请求派发到业务线程池并行执行。加连接不会提高并发上限，只会增加 fd 与调度开销，所以默认 `connections=0`（共享一条连接）。
>
> **边界**：单连接在**字节层**仍有队头阻塞——一个 MB 级响应会让同连接上的小响应排队；这正是"响应体很大、p99 被拖长，但 CPU 和线程池指标都正常"的典型现场。业务层没有队头阻塞，因为响应本来就不要求按序返回。
>
> **实践**：默认不动；真遇到单连接写缓冲打满，先减小报文（分页、压缩、裁字段），再考虑 `connections=2~4`。连接数是最贵的扩容方式。

**示例二：重试为什么会重复下单？**

> **结论**：Dubbo 的默认 `failover` 在"超时"时也会换实例重试，而**超时只是消费端放弃等待，服务端可能已经执行成功**。
>
> **机制**：默认 `timeout=1000ms`、`retries=2`，一次业务调用最多发 3 次；`FailoverClusterInvoker` 只对业务异常（`isBiz()`）不重试，超时、网络、序列化异常都会重试。
>
> **边界**：实例数少于 3 台时，重试必然打到同一台或重复打到已成功的实例；重试放大在下游还有重试时会按跳数相乘。
>
> **实践**：写接口 `retries=0` 或改 `failfast`，同时用业务幂等键 + 数据库唯一索引兜底；超时按 P99 设置，别用"调大重试"掩盖慢。

四段式的价值在于：**结论让人愿意继续听，机制证明你懂，边界证明你踩过，实践证明你能负责。**

### 0.2 面试官的四个考察层次

| 层次 | 典型问法 | 期望的回答 |
| --- | --- | --- |
| 会不会用 | `@DubboService` 和 `@DubboReference` 怎么配？`timeout` 配在哪？ | 知道注解、XML、API 三种接入方式与常用参数 |
| 懂不懂原理 | 一次调用经过了哪些对象？为什么要有 Cluster 层？ | 能画出主干链路，说清 Invoker/URL 的作用 |
| 能不能扛事 | 线程池打满怎么办？注册中心挂了还能调用吗？ | 有排查顺序、止血手段和回滚预案 |
| 有没有判断力 | 这个场景该用 Dubbo 还是 gRPC / Spring Cloud？ | 能说出"不该用"的理由和迁移代价 |

多数候选人卡在第二层到第三层之间：原理能背，但一问"线上怎么定位"就只剩"看日志"。本文第 9、11 章就是补这一层。

### 0.3 阅读路线

| 读者 | 建议章节 | 关注点 |
| --- | --- | --- |
| 初级（1 年内） | 1、2.1~2.2、4.1~4.2、7.1、13 快问快答 | Dubbo 是什么、角色有哪些、调用大概怎么走 |
| 中级（1~3 年） | 3、5、6、7.4~7.5、8、9.1~9.3 | SPI 怎么扩展、协议与线程、注册发现、容错与超时 |
| 高级（3 年+） | 5.3~5.5、6.3、7.6、8.6、9.4~9.7、10、11 | 队头阻塞、反序列化安全、迁移、优雅上下线、故障排查 |
| 选型/架构 | 1.3~1.4、10.5、12 全部 | 与 Spring Cloud/gRPC 的边界、Mesh、升级路径 |

### 0.4 本主题文档与目录

本主题按「一份总结 + 若干专题」组织，深入细节见下表（专题开头均有回链）：

| 文档 | 内容 |
| --- | --- |
| [Dubbo 架构分层与核心对象模型：URL、Invoker 与一次调用的全链路](architecture-and-core-model.md) | 十层架构、URL 统一模型、Invoker/Protocol/Exporter/Directory/Cluster 职责、调用全链路、3.x ScopeModel 域模型 |
| [Dubbo SPI 与扩展点机制：从 ExtensionLoader 到 Adaptive、Activate 与 Wrapper](spi-and-extension.md) | JDK SPI 对比、@SPI/@Adaptive/@Activate、ExtensionLoader 缓存与 IOC、Wrapper 包装、自定义扩展实战与边界 |
| [服务暴露与服务引用：从注解到代理，Dubbo 如何把接口变成远程调用](service-export-and-reference.md) | ServiceConfig#export / ReferenceConfig#createProxy 时序、Spring 集成、本地暴露、Invoker 包装链、泛化调用、stub/mock |
| [Dubbo 协议与网络传输：报文格式、编解码、连接管理与线程模型](protocol-transport-and-thread-model.md) | dubbo 协议 16 字节头、粘包半包、Exchange/DefaultFuture、连接共享与心跳、Dispatcher 与线程池、线程池打满 |
| [Dubbo 序列化与编解码：Hessian2 默认选择的代价、跨语言方案与反序列化安全](serialization-and-codec.md) | hessian2 原理与坑、fastjson2/kryo/protobuf 对比、反序列化 RCE 与白名单、接口演进兼容规则 |
| [Triple 协议与跨语言调用：HTTP/2、gRPC 兼容、流式与服务网关穿透](triple-and-cross-language.md) | Triple 设计、四种流式模式、IDL 与 Java 接口、gRPC 互操作与网关穿透、多语言生态、迁移选型 |
| [注册中心、元数据中心与服务发现：从接口级到应用级的演进](registry-and-service-discovery.md) | 三中心职责、ZK/Nacos 实现、接口级容量问题、应用级服务发现、迁移三阶段、本地缓存与容灾 |
| [集群容错、路由与负载均衡：从 Directory 到八种容错策略与选址算法](cluster-routing-and-load-balancing.md) | Directory/Router/Cluster/LoadBalance、八种容错（官方常讲六种）、条件/标签/脚本/Affinity 路由、六种负载均衡算法与预热 |
| [服务治理与可靠性：超时、重试、限流熔断、优雅上下线与上下文透传](governance-and-reliability.md) | 超时优先级与传递、重试幂等与重试风暴、限流熔断降级、优雅停机与预热、RpcContext 与异步上下文 |
| [可观测性、运维与性能调优：Metrics、Tracing、QoS 与故障排查](observability-ops-and-tuning.md) | 内置 Metrics/Tracing、accesslog、QoS 命令与 Admin、故障排查 SOP、性能调优与压测 |
| [版本演进与生态选型：Dubbo 3.x 云原生路线、Mesh 与 Spring Cloud/gRPC 对比](ecosystem-evolution-and-selection.md) | 2.6→3.3 演进、兼容矩阵、升级路径、K8s/Proxyless Mesh、多语言、横向对比与不该用的场景 |
| [interview-high-frequency.md](interview-high-frequency.md) | 高频面试题速记（80% 场景版）：只收约 80% 面试场景的高频题，面试前 15 分钟速览 |

**本文目录：**

1. 基础认知
2. 架构与一次调用
3. SPI 与扩展性
4. 服务暴露与引用
5. 协议与线程模型
6. 序列化
7. 注册中心与服务发现
8. 集群容错与负载均衡
9. 服务治理与可靠性
10. Triple 与跨语言
11. 可观测性与运维
12. 版本演进与选型
13. 快问快答 40 题
14. 面试答题模板与反问
15. 参考资料

---

## 1. 基础认知

### 1.1 Dubbo 是什么

**结论**：Dubbo 是"**以 Java 接口为契约、以 SDK 内置治理为特色**"的 RPC 框架；3.x 起扩展为"RPC + 服务治理 + 可观测 + 多语言接入"的微服务框架。

它回答三类问题：

| 层次 | 问题 | Dubbo 的答案 |
| --- | --- | --- |
| 通信 | 怎么让远程调用写起来像本地方法 | 动态代理 + 序列化 + 私有协议 + 长连接 |
| 治理 | 实例动态变化时发给谁、失败怎么办、怎么灰度 | 注册发现 + 路由 + 负载均衡 + 容错 + 限流熔断 |
| 可观测 | 慢在哪、错在哪、谁在调我 | Metrics + Tracing + Access Log + QoS |

**边界**：三层有依赖顺序，没有通信层，治理无从附着；**只把 Dubbo 当"更快的 Feign"用，却承担整套 SDK 的运维成本，是最常见的错配**。Dubbo 也不是网关、不是消息队列、不是服务网格——它解决的是"东西向的进程间调用"。

**追问：Dubbo 的"透明"体现在哪？**
调用方只依赖接口 jar，不写 URL、不写序列化、不写重试；代价是这份"透明"建立在一层代理和一套配置体系上，出问题时栈很深，必须能沿着代理 → Cluster → Invoker → Codec 往下定位。

### 1.2 一张图看清核心角色

```mermaid
flowchart LR
    P["Provider 提供者"] -->|"暴露 + 注册地址"| R["Registry 注册中心"]
    C["Consumer 消费者"] -->|"订阅地址"| R
    C -->|"长连接 RPC 调用"| P
    P -.->|"上报元数据 / revision"| MD["Metadata Center 元数据中心"]
    C -.->|"拉取接口元数据"| MD
    C -.->|"监听 / 拉取配置"| CFG["Config Center 配置中心"]
    P -.->|"上报调用统计"| M["Monitor 监控（可选）"]
```

| 角色 | 职责 | 出问题时的表现 |
| --- | --- | --- |
| Provider | 暴露服务、注册地址、处理请求 | 注册不上 → 消费端 `No provider available` |
| Consumer | 订阅地址、选址、发起调用 | 配置错 → 调不通或调错版本 |
| Registry | 存地址、推送变更 | 挂了 → 存量可调、增量失效（7.2） |
| Metadata Center | 存接口→应用映射、方法签名等元数据 | 缺失 → 应用级发现无法把接口映射到实例 |
| Config Center | 存动态配置、路由规则、override | 挂了 → 规则停在最后一份，改不动 |
| Monitor | 旁路统计调用量/耗时/成功率 | 挂了不影响主链路 |

**一句话区分**：**注册中心管"有哪些实例"，元数据中心管"实例能提供哪些接口"，配置中心管"运行时行为怎么调"。** 2.7 之前三者混在注册中心里，3.x 拆开是为了让地址变更与元数据变更解耦。

### 1.3 和 Spring Cloud、gRPC 的一句话区别

| 维度 | Dubbo 3.3 | Spring Cloud（OpenFeign 路线） | gRPC |
| --- | --- | --- | --- |
| 契约 | Java 接口（jar 共享，编译期强约束） | 注解/OpenAPI（弱契约） | `.proto` IDL（多语言代码生成） |
| 默认协议 | dubbo 私有 TCP；Triple 核心 HTTP/2（3.3 扩展 HTTP/1/3） | HTTP/1.1 + JSON | HTTP/2 + Protobuf |
| 治理位置 | **SDK 内置**（注册/路由/容错/限流在进程内） | 组件拼装（LoadBalancer + Resilience4j） | 框架不管，交给 Mesh 或自建 |
| 多语言 | Java 为主，Triple 改善互通 | 任何语言可发 HTTP | 官方 10+ 语言 |
| 典型场景 | Java 单语言、内部高频、要开箱治理 | Spring 生态、对外 API | 多语言、强契约、流式 |

**一句话分工**：对外/跨团队/浏览器 → REST；多语言内部高频、要流式 → gRPC；Java 单语言栈、要 SDK 级治理 → Dubbo。三者不互斥：Triple 的核心/gRPC 兼容子协议基于 HTTP/2 + Protobuf（3.3 还支持 HTTP/1 unary 与 HTTP/3），能与 gRPC 互通；常见架构是"**Dubbo 做东西向，REST 做南北向**"。

**追问：Dubbo 能替代 Spring Cloud 吗？**
能替代其中的"服务调用 + 注册发现 + 负载均衡"部分，替代不了配置中心、网关、消息、分布式事务等外围；实际项目常是"Dubbo 管 RPC，Nacos 同时做注册与配置，网关做南北向"。

### 1.4 什么场景不该用 Dubbo

能主动说出"不该用"，比背十个特性更加分：

- **服务数很少（少于 5 个）或团队很小**：模块化单体 + 进程内调用更便宜，引入 RPC 只会把"方法调用"变成"网络问题"；
- **对外 OpenAPI、浏览器直连**：HTTP/JSON 才是通用语言，Dubbo 的接口契约要求对方也有 Java jar；
- **多语言且非 Java 为主**：gRPC 的 IDL 与代码生成更省心；
- **已在 K8s + Mesh 上、只需基础流量治理**：治理可下沉 Sidecar，不必每个服务引 SDK。

**代价清单**：SDK 版本升级要推动所有业务方；注册中心/配置中心要运维；超时、重试、路由的语义要团队统一理解；排障要懂调用链。**Dubbo 买的是"治理能力的下限"，付的是"平台化运维的上限"。**

---

## 2. 架构与一次调用

### 2.1 十层架构的一句话版

**结论**：Dubbo 把一次 RPC 拆成十层，**上层依赖下层、单向依赖**，每层都可被剥离后复用。

| # | 层 | 一句话职责 | 代表类 |
| --- | --- | --- | --- |
| 1 | Service | 你写的业务接口与实现 | `OrderService` |
| 2 | Config | 合并配置，产出 URL | `ServiceConfig`、`ReferenceConfig` |
| 3 | Proxy | 生成接口代理 / 反向生成 Invoker | `ProxyFactory` |
| 4 | Registry | 地址注册、订阅与变更推送 | `Registry` |
| 5 | Cluster | 把多个 Invoker 伪装成一个 | `Directory`、`Router`、`Cluster`、`LoadBalance` |
| 6 | Monitor | 调用统计的旁路埋点 | `Monitor` |
| 7 | Protocol | 服务暴露与引用，RPC 核心 | `Protocol`、`Invoker`、`Exporter` |
| 8 | Exchange | 请求-响应语义、请求 ID、超时 | `Exchanger`、`DefaultFuture` |
| 9 | Transport | 抽象 Netty，管连接与单向消息 | `Transporter`、`Channel` |
| 10 | Serialize | 对象与字节互转 | `Serialization` |

**记忆口诀：服配代注簇，监协换传序。** 前五个字管"调用语义与治理"，后五个字管"字节与连接"；分界线在 Monitor/Protocol 之间——之上关心"发给谁、失败怎么办"，之下关心"怎么变成字节、怎么传过去"。

**边界**：十层是**逻辑分层，不是物理隔离**。官方自己承认 Registry/Monitor"不算一层"，Proxy/Cluster 去掉也能跑；不可省的骨架是 `Protocol + Invoker + Exporter + Exchange + Transport + Serialize`。被问"十层是不是过度设计"，最好的回答是指出**哪些层可剥离、剥离后失去什么**。

**追问：为什么 Registry 不在调用链上？**
调用时用的是消费端内存里的地址列表，注册中心只在"地址变更"时参与；所以它挂了存量调用照常（7.2）。

### 2.2 一次调用的全链路

```mermaid
sequenceDiagram
    autonumber
    participant App as 业务代码
    participant PX as 代理 / InvokerInvocationHandler
    participant CL as Mock/ClusterInvoker
    participant F as 选中 provider 的 Consumer Filter 链
    participant INV as DubboInvoker
    participant NET as Exchange + Netty
    participant SRV as 服务端 Handler
    participant IMPL as 实现类

    App->>PX: orderService.findById(1)
    PX->>PX: Method + args → RpcInvocation
    PX->>CL: invoke(invocation)
    CL->>CL: Directory 列表 → Router 过滤 → LoadBalance 选址
    CL->>F: 选中的 provider Invoker（已带 Filter 链）
    F->>INV: 限流/上下文/日志等 Filter 逐个执行；超时在 DubboInvoker 计算
    INV->>INV: 计算 timeout，构造 Request
    INV->>NET: request + 登记 DefaultFuture
    NET->>SRV: 16 字节头 + 序列化 body
    SRV->>SRV: 解码 → 按 serviceKey 查 exporterMap
    SRV->>IMPL: Filter → AbstractProxyInvoker → Wrapper
    IMPL-->>SRV: 返回值
    SRV-->>NET: Response（同 request id）
    NET-->>INV: future.complete
    INV-->>App: 同步模式在 recreate 处取值
```

**口述版**：代理把方法调用翻成 `RpcInvocation` → `MockClusterInvoker`（可选，负责 mock）→ `ClusterInvoker` 做"列列表、过滤、选一个、失败怎么办" → 选中某个 provider 的 **Consumer Filter 链**（Filter 在 Cluster 内、单地址 Invoker 外，每次重试重走；超时不在 Filter 里算）→ `DubboInvoker` 计算 timeout 并构造 `Request` → `DefaultFuture` 登记请求 ID → 编码 → Netty → 服务端解码后按 `serviceKey` 找回 Invoker → 提供端 Filter → `Wrapper` 分派到实现类 → 同 ID 的 `Response` 原路返回 → future 完成 → 同步调用在 `recreate()` 处拿到业务对象。

**两个关键转折**：**"同步"发生在消费端取值那一刻，底层始终是异步 + 请求 ID 配对**；**服务端靠 `serviceKey` 从 `exporterMap` 找回 Invoker**，找不到就是 `Not found exported service`——这不是"服务没启动"，而是 version/group/path 对不上。

**追问：栈有多深？**
消费端至少 10 层框架调用，服务端再反一遍，20+ 帧是常态。所以排障不能靠读栈，要先按异常类型定位段位（9.7）。

### 2.3 URL 模型为什么重要

**结论**：URL 在 Dubbo 里不是"地址"，而是**配置总线 + 服务坐标 + 扩展点参数包**三合一。

它同时承担四件事：

- **服务坐标**：`serviceKey = group/interface:version`，`protocolServiceKey = serviceKey:protocol`；
- **配置载体**：超时、重试、负载均衡、序列化、线程数、连接数全部是 query 参数；
- **扩展点选择器**：`@Adaptive("loadbalance")` 从 URL 取参数，决定加载哪个 SPI 实现；
- **路由/过滤输入**：Router 匹配 `tag`、`region`，Filter 读 URL 做限流与日志。

**为什么用字符串 map 而不是强类型对象？** 因为配置必须能在**运行期**被配置中心覆盖、被注册中心传输、被路由规则拼接；强类型对象每加一个参数就要改核心类，字符串 map 让"新增参数零接口改动"成立。

**边界**：弱类型——`timeOut` 拼错不会编译报错，只会"没生效"；方法级参数依赖 URL 的 `methods` 列表，方法名不在列表里会被静默忽略；URL 会进注册中心，等于把配置广播给所有消费者。

**追问：怎么排查"配了不生效"？**
先 dump 最终 URL（QoS `ls` 或 Admin），确认参数在不在、值是什么、方法级有没有覆盖；再看消费端还是提供端生效（超时会经 URL 合并，提供端的值会成为消费端默认值）。

### 2.4 核心对象各自解决什么问题

| 对象 | 一句话职责 | 没有它会怎样 |
| --- | --- | --- |
| `ProxyFactory` | 生成接口代理 / 反向生成 Invoker | 调用方要手拼 `Invocation` |
| `Invoker` | 统一的"可调用实体"抽象 | 每层各定义一套调用接口，无法组合 |
| `Protocol` | 暴露与引用，隔离协议差异 | 换协议要改 Cluster/Proxy |
| `Exporter` | 一次暴露的句柄 + 服务端寻址表的 value | 无法反注册，服务端找不到实现 |
| `Directory` | 提供候选列表并感知变更 | Cluster 不知道有哪些实例 |
| `Router` | 按规则过滤候选 | 灰度、机房优先无法表达 |
| `Cluster` | 容错策略，把多实例伪装成一个 | 调用方自己处理重试与失败 |
| `LoadBalance` | 从候选里选一个 | 流量全打一台 |
| `Filter` | 横切逻辑（日志、限流、上下文） | 每个服务重复写 |
| `Exchange` | 请求-响应语义与超时 | 只有单向消息，没有"返回结果" |

**记忆骨架**：**Proxy 把 Invoker 伪装成接口，Cluster 把多个 Invoker 伪装成一个，Protocol 把本地 Invoker 伪装成远程，Exporter 把 Invoker 挂到端口上。**

**追问：`Protocol` 和 `Invoker` 什么关系？**
`Protocol` 是动词（`export`/`refer`），`Invoker` 是名词（`invoke`）。`Protocol#refer` 产出远程 Invoker，`Protocol#export` 消费本地 Invoker 并产出 `Exporter`。

### 2.5 3.x 的 ScopeModel 一句话

| 模型 | 作用域 | 解决的问题 |
| --- | --- | --- |
| `FrameworkModel` | 进程 | 多个应用共存时的框架级资源 |
| `ApplicationModel` | 一个应用 | 应用名、注册中心、应用级配置 |
| `ModuleModel` | 一个模块 | 模块级服务仓库、配置、生命周期 |
| `ServiceModel` | 一个服务 | Provider/Consumer 元数据与方法模型 |

**为什么 3.x 必须引入？** 2.7 的扩展加载器、配置、服务仓库大量是**进程级静态单例**，一个 JVM 跑多个应用、多模块、多 ClassLoader 时会互相污染；应用级服务发现又要求"接口 → 应用 → 模块"的映射有地方安放。

**边界**：ScopeModel 给的是"隔离的骨架"，不是"隔离的纪律"——ClassLoader 泄漏、TCCL 错乱、静态缓存仍靠代码规范。

### 2.6 分层的代价

| 代价 | 表现 | 缓解 |
| --- | --- | --- |
| 链路长 | 异常栈一半是框架帧 | 按异常类型定段位，先看 `NO_INVOKER`/`TIMEOUT`/`SERIALIZATION` |
| URL 弱类型 | 参数拼错运行期才暴露 | `URLBuilder`、启动校验、契约测试 |
| 参数膨胀 | 方法多时 URL 达数 KB | 应用级服务发现、精简参数 |
| 抽象泄漏 | Config 层直接 `new URL`，Protocol 层直接读字符串 | 只当"逻辑分层"，别指望编译器帮你守边界 |

**判断标准**：团队是否真的用到了"换协议/换注册中心/换序列化不改上层"的能力。用不到，就是在为一个用不上的可替换性付排障成本。

---

## 3. SPI 与扩展性

### 3.1 为什么 Dubbo 可扩展

**结论**：Dubbo 有 20+ 个 SPI 扩展点，覆盖协议、序列化、注册中心、路由、负载均衡、容错、Filter、线程池等；**"换一个实现"通常只改一行配置，不改业务代码**。

它要解决的核心问题是**参数化多态**：同一个 JVM 里，订单服务要 `leastactive`，用户服务要 `consistenthash`，支付服务要 `protobuf`——**同一接口、不同服务、不同方法用不同实现，且由运行期 URL 决定**。JDK SPI 的"一个接口一组实现"模型表达不了这个。

**边界**：扩展点多不等于"什么都该自己写"。自定义 Protocol/LoadBalance 的维护成本远高于收益，优先用配置与现成扩展；真正值得写的是 Filter（治理横切）和少量 Router。

### 3.2 JDK SPI 的四个缺陷

| # | 缺陷 | 表现 | Dubbo 的补丁 |
| --- | --- | --- | --- |
| 1 | 全量实例化 | 遍历就把所有实现 `new` 出来，构造器有副作用就炸 | `key=value` 按名索引，只创建要用的那个 |
| 2 | 无命名 | 只能靠类型判断 + 遍历顺序选实现 | 每行 `name=class`，名字成为配置值 |
| 3 | 无法按需 | 没有"按名字拿一个"的 API | 类扫描一次缓存，实例按名懒创建 |
| 4 | 无 IOC、无顺序 | 实现拿不到其他组件，链式扩展无法排序 | setter 注入 + `@Activate(group, order)` |

**追问：JDK 9+ 的 `ServiceLoader.stream()` 不是能先筛类型吗？**
能解决"全量实例化"的一半，但仍无命名、无默认实现、无注入、无顺序；报错也只有 `ServiceConfigurationError`，不像 Dubbo 能定位到"哪一行、哪个 jar"。

### 3.3 三个核心注解

| 注解 | 标在哪 | 作用 |
| --- | --- | --- |
| `@SPI` | 扩展接口 | 声明这是扩展点，值是该接口的**默认扩展名** |
| `@Adaptive` | 实现类或接口方法 | 生成自适应类，运行期按 URL 参数选实现 |
| `@Activate` | 实现类 | 声明自动激活条件（group、order、key） |

**目录约定**：`META-INF/dubbo/internal/`（框架内部）、`META-INF/dubbo/`（用户扩展）、`META-INF/services/`（兼容 JDK SPI）。放错目录的直接后果是"扩展写了但加载不到"。

### 3.4 Adaptive 的意义

**结论**：`@Adaptive` 把"选哪个实现"从**启动期**推迟到**调用期**，且选择依据是 URL 参数，不是硬编码。

两种用法：

- **类级**：一个实现类标 `@Adaptive`，成为该扩展点唯一的手写自适应类（如 `AdaptiveExtensionFactory`、`AdaptiveCompiler`）；
- **方法级**：标在接口方法上，`ExtensionLoader` 生成字节码，从 URL 取 key（如 `getExtension(url.getParameter("loadbalance", "random"))`），拿不到就用 `@SPI` 的默认值。

**意义**：`Protocol$Adaptive` 按 scheme 选 `dubbo`/`tri`/`injvm`；`Cluster$Adaptive` 按 `cluster` 参数选容错策略；`LoadBalance$Adaptive` 按 `loadbalance` 选算法——**一条调用链上的每一层都能被 URL 参数化**。

**边界**：自适应类生成有缓存，key 拼错只会在运行期报"找不到扩展"；方法级 `@Adaptive` 的 value 是 URL 参数名数组，按顺序取第一个非空值，容易配错。

### 3.5 Wrapper 的作用

**结论**：Wrapper 是**不需要注解的装饰器**——只要某个扩展实现有一个"以扩展接口为唯一参数的构造器"，`ExtensionLoader` 就把它识别为 Wrapper，自动套在真实实现外面。

它的价值是**把横切逻辑从实现里拿出来**：

- `ProtocolFilterWrapper`：在 `export`/`refer` 时织入 Filter 链；
- `ProtocolListenerWrapper`：织入 Exporter/Invoker 监听器；
- `QosProtocolWrapper`：给协议加上 QoS 能力。

多个 Wrapper 按 `order` 形成洋葱，**顺序错了会导致"超时统计把重试时间算进去"这类问题**。

**追问：Wrapper 和 Filter 有什么区别？**
Wrapper 包的是**扩展实现**（SPI 层），在扩展加载时织入，所有同类型扩展共享；Filter 包的是**某次服务调用的 Invoker**，按 group 和 order 激活。前者改"能力"，后者改"调用"。

### 3.6 SPI 的边界与代价

| 坑 | 原因 | 规避 |
| --- | --- | --- |
| 扩展加载不到 | 文件不在 `META-INF/dubbo`，或类名写错 | 启动时用 QoS `ls` 看 URL 上合并后的参数 |
| 同名扩展覆盖 | 多个 jar 注册同名 key | 用前缀命名，避免与框架内置名冲突 |
| 缓存污染 | 扩展实例按 Scope/ClassLoader 缓存 | 用 `ScopeModel` 的 ExtensionLoader，别碰进程级静态缓存 |
| 初始化副作用 | 构造器里做 IO/远程调用 | 构造器只做赋值，重活放懒加载方法 |

---

## 4. 服务暴露与引用

### 4.1 服务暴露做了什么

**结论**：暴露是"**把实现类变成一个挂在端口上的服务，并让注册中心知道**"，四步：配置合并成 URL → 生成 Invoker → `Protocol#export` 打开端口并登记 Exporter → 注册地址。

```text
ServiceConfig#export
  → 校验 + 合并配置，生成 provider URL
  → ProxyFactory#getInvoker(ref)       // 实现类 → AbstractProxyInvoker
  → Protocol#export(invoker)           // 打开端口，创建 Exporter
  → RegistryProtocol#register          // 写注册中心（接口级 + 应用级）
```

**顺序很重要**：先本地暴露、再注册。否则消费端可能拿到地址却连不上（端口还没开）。

**追问：本地暴露是什么？**
`injvm` 协议让同 JVM 调用不走网络；3.x 里它仍存在，但可见性受 `ModuleModel` 限制——**不要假设"同 JVM 就能本地调用"**。同进程测试想覆盖序列化与网络，显式配 `scope=remote`。

### 4.2 服务引用做了什么

**结论**：引用是"**拿到地址、生成 Invoker、生成代理**"：合并配置 → 确定地址来源（直连或订阅）→ `Protocol#refer` 生成 Invoker → `ProxyFactory#getProxy` 生成接口代理 → `check=true` 时做启动检查。

与暴露端最大的不同：引用端没有"打开端口"这种不可逆副作用，失败可重试；但多了"订阅"这种持续性副作用，`destroy` 必须取消订阅、关闭连接。

**追问：`ReferenceConfig#get()` 之前调用会怎样？**
3.x 的代理是懒的：`get()` 才触发 `refresh()` 与订阅；`lazy=true` 时连连接都推迟到第一次调用。好处是启动快，代价是"启动成功"不代表"能调通"。

### 4.3 代理与 Invoker 的关系

| 侧 | 代理工厂做什么 | 产物 |
| --- | --- | --- |
| 消费端 | `getProxy(invoker)` | 实现业务接口的代理，方法调用转成 `Invocation` |
| 提供端 | `getInvoker(ref, type)` | `AbstractProxyInvoker`，把 `Invocation` 还原成方法调用 |

默认 Javassist，失败回退 JDK 代理。**代理只负责"翻译"，不负责"选址"**——选址在 Cluster，传输在 Protocol。这个分工让"换代理实现"不影响治理。

### 4.4 泛化调用

**结论**：泛化调用让消费端**没有接口 jar 也能调**，用 `GenericService.$invoke(方法名, 参数类型数组, 参数值数组)` 传字符串与 Map。

| 场景 | 是否适合 |
| --- | --- |
| 网关聚合多服务、不想依赖所有 API jar | ✅ 典型场景 |
| 测试平台、临时调用、脚本化验证 | ✅ |
| 高频核心链路 | ❌ 失去编译期契约、参数靠字符串、序列化开销更高 |

**边界**：泛化调用把"强类型契约"退化成"运行期约定"，方法名/参数类型拼错只能在调用时报错；3.x 已不推荐 `generic=true` 的注解写法（按注入类型自动判断），但 `GenericService` 本身仍是网关的常用手段。

### 4.5 stub 与 mock

| 机制 | 在哪一端 | 作用 | 代价 |
| --- | --- | --- | --- |
| `stub` | 消费端 | 本地存根，可在远程调用前后做校验/容错 | 增加一层调用，逻辑别写重 |
| `mock` | 消费端 | 失败时返回兜底值或走 Mock 实现 | 容易掩盖真实故障，必须配监控 |

**追问：mock 和 `failsafe` 有什么区别？**
`mock` 是"这个服务失败时用本地假实现/默认值"，粒度是服务/方法；`failsafe` 是集群容错策略，失败直接吞异常返回空。两者都能"让调用不报错"，但 mock 可定制返回值，failsafe 只会返回空。

### 4.6 边界：部分成功与优雅停机

暴露不是原子的：端口开了、注册失败了，或注册成功、端口没起来，都会出现"半个服务"。**实践**：注册放在本地暴露成功之后；停机时先反注册、再等在途请求、最后关端口与线程池（9.4）。

**追问：`Not found exported service` 怎么查？**
先比对请求里的 `path + version + group` 与提供者暴露时的 `serviceKey`；多版本、多分组、`contextPath` 配错是三大原因。这不是网络问题，别去翻 Netty 日志。

---

## 5. 协议与线程模型

### 5.1 dubbo 协议的报文格式

**结论**：dubbo 协议是"**16 字节定长头 + 变长 body**"的二进制私有帧，头里带魔数、请求 ID、body 长度与序列化 ID。

```text
+-------- 16 bytes --------+------- body (bodyLen) -------+
| magic(2) | flag(1) | status(1) | requestId(8) | len(4) | serialized payload |
+--------------------------+-----------------------------+
```

| 字段 | 作用 |
| --- | --- |
| magic `0xdabb` | 快速识别"这是不是一个 Dubbo 帧" |
| flag | 请求/响应、是否双向、是否事件；低 5 位是序列化 ID |
| status | 仅响应使用：OK、超时、线程池打满、序列化错误等 |
| requestId | 请求与响应配对，**允许响应乱序** |
| bodyLen | body 字节数，不含头；受 `payload`（默认 8MB）限制 |

**边界**：头里不带协议版本，版本在 body 的第一个字段（固定 `"2.0.2"`）——抓包看到 `2.0.2` 是协议版本，不是发行版本；序列化 ID 只有 5 位，**最多 32 种序列化**，这是硬上限。

### 5.2 为什么长连接、为什么单连接

| 决定 | 收益 | 代价 | 何时失效 |
| --- | --- | --- | --- |
| 长连接 | 省三次握手/TLS 握手，避免大量 `TIME_WAIT` | 服务端 fd 常驻；中间设备会空闲断链 | 调用极稀疏、对端频繁发布 |
| 单连接 | fd 少、握手少；一条连接承载大量 in-flight 请求 | 字节层队头阻塞 | 大报文、慢消费者、写缓冲打满 |

**为什么单连接够用？** NIO 多路复用让一条连接同时挂成千上万个未完成请求，**并发度由服务端线程池决定**；响应靠 request id 配对，不要求按序返回，所以**业务层没有队头阻塞**。剩下的只是字节层排队：一个 MB 级响应会占住发送窗口，让小响应排队——这是"CPU、线程池都正常但 p99 很高"的隐藏原因。

**追问：什么时候该 `connections>1`？**
只有当"单连接字节吞吐成为瓶颈"时，典型是大响应体、写缓冲打满；**不要为了"提高并发"加连接**，那只会让 provider 的 fd 先崩。

### 5.3 粘包与半包

**结论**：TCP 是字节流，没有消息边界；Dubbo 靠"**先读 16 字节头拿到 bodyLen，再读满 bodyLen**"来切帧。

三种典型现象：

- **粘包**：一次 read 读到两个完整帧 → 解码器按长度循环切分；
- **半包**：一次 read 只有半个帧 → 保留缓冲区，等下次数据到齐再解；
- **魔数不匹配**：向后搜索下一个 `0xdabb`；找不到就交给 Telnet 文本解析（用于 QoS/调试）。

**边界**：`bodyLen` 是 4 字节 int，理论 2GB，但实际受 `payload` 限制；调大 `payload` 要算内存账——8MB × 200 线程 = 1.6GB 瞬时缓冲风险。

### 5.4 IO 线程与业务线程

```mermaid
flowchart LR
    IO["Netty IO 线程<br/>读字节 / 解帧 / 心跳"] --> D{"Dispatcher<br/>默认 all"}
    D --> POOL["业务线程池<br/>fixed, 200, 队列 0"]
    POOL --> DEC["反序列化 body"]
    DEC --> F["Provider Filter"]
    F --> INV["AbstractProxyInvoker"]
    INV --> IMPL["业务实现"]
```

**为什么必须分开？** 一个 event loop 通常服务多个 channel；只要有一个 channel 的处理阻塞了 event loop，**这个 loop 上的所有连接**都会停止读写。所以默认让业务逻辑进池，IO 线程只做字节搬运。

**心跳的特殊性**：`HeartbeatHandler` 在 Dispatcher **之前**，线程池打满时心跳仍能回。这意味着**"心跳正常"不代表"业务线程池健康"**——排障时要分开看。

**边界**：配 `dispatcher=direct` 会让业务跑在 IO 线程上，一个慢方法能拖死整条 event loop；只有"确定不阻塞"的极低延迟场景才考虑。

### 5.5 线程池策略与打满

| 项 | 默认值（以官方文档为准） | 说明 |
| --- | --- | --- |
| `threadpool` | `fixed` | 固定 200 线程 |
| `threads` | 200 | 最大并发处理数 |
| `queues` | 0（`SynchronousQueue`） | **刻意不排队**：宁可快速拒绝，也不要把拒绝拖成超时 |
| 拒绝策略 | `AbortPolicyWithReport` | 抛异常并 dump 线程栈到日志 |
| `iothreads` | `min(cpu+1, 32)` | Netty worker 数，不是越大越好 |
| `dispatcher` | `all` | 请求、连接事件、异常都进业务池 |

**打满的表现**：消费端收到 `SERVER_THREADPOOL_EXHAUSTED`（协议 status 100），日志出现 `Thread pool is EXHAUSTED` 并带线程栈。**处置顺序**：先摘流量/扩容 → 再看慢方法（DB、下游、锁）→ 最后才考虑调大 `threads`；只调大线程数通常只是把崩溃推迟。

**追问：`fixed` 和 `limited` 怎么选？**
`queues=0` 时两者几乎一样；`queues>0` 时 `fixed` 先扩到 200 再排队，`limited` 先排队、满了才扩。**`limited` + 大队列等于把"拒绝"换成"长时间排队"**，通常更难排查。

### 5.6 连接管理：共享、心跳与重连

- **共享连接**：`connections=0` 时以 `host:port` 为 key，同一消费端进程内、同一地址的所有服务引用共享连接；
- **心跳**：默认 60s（`heartbeat`），最坏 180s 才发现死连接；心跳只负责"连接是否活着"，止损靠调用超时；
- **重连**：断开后在途请求立刻失败（`DefaultFuture.closeChannel`），不等待业务超时；重连要有退避，避免发布时的重连风暴。

**边界**：共享粒度是**地址**，不是服务——一个慢服务的大报文会影响同地址其它服务；要隔离只能拆端口/拆应用。

---

## 6. 序列化

### 6.1 默认选择与选型

**结论**：dubbo 协议默认 **Hessian2**。Triple 要分两种模式：**protobuf IDL 模式走 Protobuf**；**Java 接口 wrapper 模式沿用所选序列化**——3.3 默认 hessian2，3.2 默认 fastjson2。Hessian2 胜在"Java 对象开箱即用"，代价是跨语言差、体积大、有历史安全包袱。

| 方案 | 优点 | 缺点 | 适用 |
| --- | --- | --- | --- |
| Hessian2 | 无需 IDL、Java 对象直接序列化、兼容性好 | 跨语言弱、体积大、枚举/泛型/时间类型有坑 | dubbo 协议；Triple Java 接口 wrapper（3.3 默认） |
| Fastjson2 | JSON 可读、体积中等、生态好 | 需要处理 autoType 安全、性能不如二进制 | 调试友好、与前端/网关交互；3.2 的 wrapper 默认 |
| Kryo | 体积小、速度快 | 需要注册类、跨版本兼容差 | 内网高性能、契约稳定 |
| Protobuf | 体积最小、跨语言、强 schema | 需要 IDL/代码生成、不适合随意改字段 | Triple IDL、多语言 |

**两种 Triple 模式别混**：IDL 模式的 body 是 protobuf；Java 接口模式的 body 是 `TripleRequestWrapper`（方法名/参数类型/参数值 + 所选序列化），3.3 默认 hessian2、3.2 默认 fastjson2。

**边界**：序列化是**双端契约**，不是单端配置。消费端配 `fastjson2`、提供端只支持 `hessian2`，调用直接失败；升级序列化要按"先升提供端、再升消费端"或"双序列化灰度"推进。

### 6.2 Hessian2 的高频坑

| # | 坑 | 现象 | 修法 |
| --- | --- | --- | --- |
| 1 | `BigDecimal` 比较 | 精度没丢，但 `1.2300` 与 `1.23` 的 `equals` 为 false | 统一 scale，比较用 `compareTo` |
| 2 | `java.time` | 旧版本/跨语言读不了；时区语义丢 | 边界用 epoch millis 或 ISO 字符串 |
| 3 | 枚举演进 | 新增常量后旧消费端 `No enum constant` | 先升读端再产生新值，留 `UNKNOWN` |
| 4 | 泛型擦除 | 空 `List<Foo>` 变 `ArrayList`；`Object` 字段还原成意外类型 | 契约不用 `Object`/裸集合/接口 |
| 5 | 字段改名/改类型 | 加字段兼容，改名/改类型炸 | 只加不改，改类型用新字段迁移 |
| 6 | 不可变集合 | 旧 hessian-lite / 跨语言可能无法反序列化 `List.of()`；3.3 的 hessian-lite 4.0 已支持 `ImmutableCollections` | 用 `ArrayList`；基本类型用包装类 |

还有两个隐蔽项：`serialVersionUID` 在 Hessian2 里**不生效**；父子类同名字段会导致父类字段值丢失。

**追问：为什么 `BigDecimal` 精度没丢却"不相等"？**
Hessian2 把 `BigDecimal` 当字符串写，scale 被保留；`equals` 比较 scale，`compareTo` 只比值。金额比较用 `compareTo` 是硬规矩。

### 6.3 反序列化安全

**结论**：反序列化 RCE 的本质是"**让远端字节流决定本端实例化什么类、填什么字段、触发什么回调**"；Dubbo 的防线是**类名白名单 + 检查级别 + 序列化 ID 白名单**。

| 级别 | 行为 | 默认版本 |
| --- | --- | --- |
| `STRICT` | 只允许白名单内的类，未命中直接拒绝 | **3.2 起默认** |
| `WARN` | 只拒绝黑名单，白名单外放行但告警 | 3.1 默认；升级时建议先设 WARN |
| `DISABLE` | 不检查 | 仅排障，生产禁用 |

**关键配置**：`dubbo.application.serialize-check-status`（`STRICT`/`WARN`/`DISABLE`）、`check-serializable`、`auto-trust-serialize-class`；底层由 `DefaultSerializeClassChecker` 做类加载闸门，`PermittedSerializationKeeper` 校验请求头里的序列化 ID 是否属于该服务允许的集合。

**边界**：同一个 `FrameworkModel` 下多个应用配不同级别时，**以最宽松的生效**——"我配了 STRICT"不等于进程内真的严格；白名单自动扫描接口相关类，但多态子类、泛型元素未必覆盖，需要显式加。

**追问：为什么升级 3.2 时官方建议先 WARN？**
STRICT 会拒绝所有未命中的类，历史 DTO、第三方库类型可能不在白名单里，直接 STRICT 会造成大面积反序列化失败；先 WARN 收集日志、补白名单，再切 STRICT。

### 6.4 接口演进规则

| 变更 | 兼容性 | 说明 |
| --- | --- | --- |
| 新增字段 | ✅ | 旧端忽略未知字段（Hessian2 按字段名） |
| 删除字段 | ✅（读旧数据时） | 新端忽略旧字段；但旧数据回滚会丢 |
| 字段改名 | ❌ | 等价于删 + 加，值丢失 |
| 字段改类型 | ❌ | 反序列化失败或精度丢失 |
| 新增方法 | ✅ | 老消费端不调用即可 |
| 修改方法签名 | ❌ | 参数描述符变了，找不到方法 |
| 枚举新增常量 | ⚠️ | 旧读端不认识；先升读端 |
| 枚举改名/删除 | ❌ | 历史数据全断 |

**实践**：契约只加不改；用新字段 + 双写迁移替代改类型；枚举留兜底值；跨语言场景用显式 `code` 而不是枚举名。

---

## 7. 注册中心与服务发现

### 7.1 三个中心各存什么

| 中心 | 存什么 | 变更频率 | 挂了的影响 |
| --- | --- | --- | --- |
| 注册中心 | 实例地址（IP:port）、应用名 | 高（扩缩容/发布） | 存量可调，增量失效 |
| 元数据中心 | 接口 → 应用映射、方法签名、revision | 中（发版） | 应用级发现无法映射接口 |
| 配置中心 | 超时/重试/路由/override 规则 | 中（治理变更） | 规则停在最后一份，改不动 |

**为什么 3.x 要拆？** 2.7 之前所有东西都塞进注册中心：接口级 URL 带全量参数，一个接口一份地址，实例一多注册中心就爆炸。拆开后，注册中心只存"应用 → 实例"，元数据按 revision 存，**地址变更与元数据变更解耦**。

### 7.2 注册中心挂了还能调用吗

**结论**：**存量调用能继续，系统进入"盲飞"**；盲飞期间扩容、发布、摘除全部失效。

| 场景 | 能否调用 | 原因 |
| --- | --- | --- |
| 已启动、内存有列表 | ✅ | 调用不经过注册中心 |
| 重启、磁盘缓存存在 | ✅（有限） | 从 `~/.dubbo/*.cache` 恢复；新扩容实例看不到 |
| 重启、无缓存 | ❌ | 首次订阅失败；`check=false` 能启动但无地址 |
| 新服务首次上线 | ❌ | 没有历史缓存 |
| 实例下线/故障 | ⚠️ | 收不到推送，死实例继续吃流量，靠重试/熔断兜底 |

**实践**：容器化要挂载 `~/.dubbo` 或显式配 `dubbo.registry.file`，否则重启后缓存丢失，注册中心不可用时无法冷启动。

### 7.3 check=false 的真实代价

| 配置 | 语义 | 代价 |
| --- | --- | --- |
| `dubbo.consumer.check=false` | 启动时没有可用提供者也不报错 | 首次调用才炸，错误从"启动失败"推迟到"首个请求 500" |
| `dubbo.registry.check=false` | 注册中心连不上也继续启动 | 进程起来了但订阅为空 |
| `lazy=true` | 首次 `get()` 才建连/订阅 | 首次调用延迟高；与 `check` 是两件事 |

**结论**：`check=false` 是"允许启动"，不是"保证可用"；必须配合**就绪探针自检**，否则只是把故障从启动期挪到流量期。

### 7.4 接口级 vs 应用级服务发现

| 维度 | 接口级（2.x） | 应用级（3.x） |
| --- | --- | --- |
| 注册单位 | 接口 + 版本 + 分组 | 应用 |
| 注册中心数据量 | O(接口 × 实例) | O(应用 × 实例) |
| 消费端如何知道接口 | URL 里直接带接口 | 元数据中心按 revision 映射 |
| 容量问题 | 接口多、实例多时爆炸 | 显著收敛 |
| 兼容性 | 老版本只认这个 | 需要元数据服务 |

**一句话**：接口级是"每个接口一份地址清单"，应用级是"每个应用一份实例清单 + 一份接口目录"。

### 7.5 迁移三阶段

```mermaid
flowchart LR
    A["阶段一<br/>双注册 + 双订阅<br/>provider: register-mode=all<br/>consumer: APPLICATION_FIRST"] --> B["阶段二<br/>灰度收敛<br/>按接口/应用切 FORCE_APPLICATION"]
    B --> C["阶段三<br/>清理<br/>provider: register-mode=instance<br/>确认无 2.x 消费者"]
    C -.->|"应急回滚"| D["FORCE_INTERFACE"]
```

| 阶段 | 做什么 | 验收信号 | 回滚 |
| --- | --- | --- | --- |
| 1 双注册/双订阅 | 提供者同时写接口级与应用级；消费者同时订阅两套 | 两套地址数接近 | 消费者改 `FORCE_INTERFACE` |
| 2 灰度收敛 | 按接口/应用切 `FORCE_APPLICATION` | 无 `NO_INVOKER`，错误率不升 | 规则改回 `APPLICATION_FIRST` |
| 3 清理 | 提供者改 `register-mode=instance` | 接口级地址消失且无 2.x 消费者 | 保留 `all` 一个版本周期 |

**关键顺序**：**先升提供端、再升消费端，最后才收敛**。反过来（先 `instance`）会让 2.x 消费者直接失联。默认值：`register-mode=all`、`migration=APPLICATION_FIRST`（以官方文档与源码常量为准）。

**追问：双订阅期间消费端内存为什么上涨？**
同时持有接口级与应用级两套 Invoker 与元数据，官方口径约 30%~40%，收敛后回落；切换窗口要避开大促。

### 7.6 本地缓存与容灾

三层缓存：注册中心服务端、消费端内存（`urlInvokerMap`）、消费端磁盘（`*.cache`、`.metadata`）。**推送风暴**的成因是"N 个实例上下线 × M 个消费者全量 diff"，缓解手段是 `registry.delay` 合并通知、应用级发现、分批发布。

**边界**：`registry.delay` 会让故障摘除也延迟；应用级发现把"注册中心的计算成本"转移到了"消费端的 CPU"——滚动发布时消费端 CPU 尖刺是正常现象。

---

## 8. 集群容错与负载均衡

### 8.1 四个工位与执行顺序

| 对象 | 职责 | 输入 → 输出 |
| --- | --- | --- |
| `Directory` | 提供候选并感知变更 | 注册中心/静态配置 → `List<Invoker>` |
| `Router` | 按规则过滤 | 全量列表 + Invocation → 子集 |
| `LoadBalance` | 选一个 | 过滤后的列表 → 一个 Invoker |
| `Cluster` | 容错：调几次、失败怎么办 | Directory + LB → 一个 ClusterInvoker |

**顺序**：`list`（Directory + Router）→ `checkInvokers`（空列表直接失败）→ `initLoadBalance`（方法级优先）→ `doInvoke`（容错策略里再 `select`）。

**关键**：**Router 在 Directory 内部**，Cluster 拿到的是"过滤后的候选"。所以"路由写错"的表现是 `No provider available`，不是"调用失败后重试"。

**追问：Cluster 和 LoadBalance 的边界？**
Cluster 决定"调几次、失败怎么办"，LoadBalance 决定"这一次选谁"；重试时 Cluster 会重新 `select`，并优先排除已调用过的实例。

### 8.2 容错策略

| 策略 | 重试 | 失败行为 | 适用 | 典型坑 |
| --- | --- | --- | --- | --- |
| `failover`（默认） | `retries+1` 次 | 换实例再试 | 幂等读、偶发抖动 | 写接口重复执行；重试放大 |
| `failfast` | 否 | 立即抛 | 非幂等写、强一致 | 一次抖动即失败 |
| `failsafe` | 否 | 吞异常返回空 | 日志、审计、通知 | 失败无人知晓 |
| `failback` | 后台定时 | 立即返回空，失败进时间轮 | 消息补偿、状态同步 | 结果丢失、内存积压 |
| `forking` | 并发多份 | 取最先成功者 | 延迟敏感的幂等读 | 流量翻倍（`forks` 默认 2） |
| `broadcast` | 全量串行 | 逐个调用 | 缓存刷新、配置广播 | 一台慢全链路慢 |
| `available` | 否 | 选第一个可用的 | 双机主备 | 不做负载均衡 |
| `mergeable` | 否 | 按 group 并行后合并 | 多分组结果归并 | 每组都要有实例；合并需顺序无关 |

**面试口径**：官方文档常讲"六种"（failover/failfast/failsafe/failback/forking/broadcast），3.x 另有 `available` 与 `mergeable`，SPI 共注册 8 个业务策略；`zone-aware` 是多注册中心包装，不是容错策略。

### 8.3 默认 Failover 与重试放大

**结论**：`failover` 的核心是 `retries+1` 次循环，每次**重新拉列表、重新选址、排除已调过的实例**；**业务异常不重试**，超时/网络/序列化异常都会重试。

三个必须说清的边界：

- **`retries=2` 是"首次之外再 2 次"，共 3 次**，不是"总共 2 次"；
- **默认每次重试重新计完整超时**，最坏等待是 `(retries+1) × timeout`（3 次约 3s），不是 1s；
- **重试按跳数相乘**，每层 `retries=2` 时：两跳 `3 × 3 = 9` 倍、三跳 `3 × 3 × 3 = 27` 倍流量。

**默认模式 vs countdown 模式**：默认（`enable-timeout-countdown=false`）下，每次尝试都重新计算完整 `timeout`、不从总预算扣减，最坏 `(retries+1) × timeout`；开启 countdown 后（首跳需显式开 `enable-timeout-countdown=true`），各跳共享上游剩余预算、逐跳扣减，预算耗尽时 `DubboInvoker` 直接返回 `TIMEOUT_TERMINATE`、不再发请求。两种模式都不改变"超时只是消费端放弃、服务端继续执行"这一事实。

**追问：重试会不会打到同一台？**
会。实例数少于 `retries+1` 时重复是必然的；`reselect` 只在"全部实例都调过"时才允许重选已调过的。所以**幂等是重试的前提，不是可选项**。

### 8.4 负载均衡算法

| 算法 | 依据 | 适用 | 代价 |
| --- | --- | --- | --- |
| `random`（默认） | 权重随机 | 通用、实例同质 | 不感知实时负载 |
| `roundrobin` | 权重轮询 | 实例同质、要均匀 | 慢节点会被均匀打中 |
| `leastactive` | 活跃调用数最少 | 慢节点多、处理时长差异大 | 需要统计，实例少时抖动 |
| `consistenthash` | 一致性哈希 | 有状态缓存、要粘住同一台 | 节点变更会迁移部分流量 |
| `shortestresponse` | 最短响应时间 | 延迟敏感 | 统计窗口有滞后 |
| `adaptive` | P2C 自适应 | 动态负载 | 3.2 起，行为随版本演进 |

**追问：`leastactive` 为什么能缓解慢节点？**
它统计的是"当前未完成的调用数"，慢节点积压的请求多、活跃数高，自然少被选中；但它不解决"新实例冷启动"，需要配合预热（权重从低到高）。

### 8.5 路由规则

| 路由 | 作用 | 典型用法 |
| --- | --- | --- |
| 条件路由 | 按参数/地址表达式过滤 | 灰度、黑白名单、机房优先 |
| 标签路由 | 按 `tag` 过滤 | 全链路灰度（请求带 tag） |
| 脚本路由 | 用脚本决定 | 复杂规则、临时实验 |
| Affinity 路由 | 按亲和性（如本机/同 zone） | 3.3.6 引入，降低跨区延迟 |

**边界**：`Router#isForce()` 决定"路由结果为空时是否直接失败"。强制路由在无匹配时抛异常，是灰度最常见的坑——上线前先确认目标标签有实例。

### 8.6 放大效应与爆炸半径

| 风险 | 机制 | 缓解 |
| --- | --- | --- |
| 重试放大 | 每跳 `retries+1` | 只在一层重试，下游 `retries=0` |
| 超时预算 | 默认 `(retries+1) × timeout`；只有 countdown 才共享剩余预算 | 上游超时 > 下游总预算，或开 countdown 逐跳扣减 |
| 写接口重复 | 超时≠失败 | 幂等键 + 唯一索引 |
| 慢节点放大 | LB 不感知负载 | `leastactive`/`shortestresponse` + 熔断 |
| 全量广播 | `broadcast` 打所有实例 | 只用于副作用型调用，控制实例数 |

---

## 9. 服务治理与可靠性

### 9.1 超时体系

**结论**：业务超时默认 **1000ms**，只约束"消费端等响应的时间"；它既不是连接超时，也不是服务端执行超时。

| 超时 | 默认值 | 管什么 | 超了会怎样 |
| --- | --- | --- | --- |
| 业务超时 `timeout` | 1000ms | 消费端从发出到收到响应 | 消费端抛 `TIMEOUT_EXCEPTION`，**服务端继续执行** |
| 连接超时 `connect.timeout` | 3000ms | TCP 建连 | `NETWORK_EXCEPTION` |
| 服务端执行超时 | 无 | —— | Dubbo 不提供"到点杀线程" |

**优先级**：`RpcContext` 附件 → `Invocation` 附件 → 方法级 URL → 接口级 URL → 默认值。方法级优先不是额外引擎，而是 `URL#getMethodParameter` 的两级回退。

**边界**：URL/方法级的非正数会被当成"未配置"回退 1000ms；但 `RpcContext` 附件传 0 不会回退，`DubboInvoker` 看到 `timeout<=0` 会直接返回 `TIMEOUT_TERMINATE`、不发起调用——"0"在不同入口语义不同。提供端配的 `timeout` 会经 URL 合并成为消费端默认值——"我只在提供端配了"也会生效。

**追问：超时能终止服务端执行吗？**
不能。`TimeoutFilter` 的类注释写明 "Log any invocation timeout, but don't stop server from running"；Java 没有安全的强制停止手段。Triple/gRPC 可以用 RST_STREAM 做协议层取消，dubbo 私有协议默认不做。

### 9.2 重试与幂等

**结论**：重试是"**多打几次**"，不是"多一次机会"；默认模式下每次尝试都重新计算完整超时（最坏 `(retries+1) × timeout`），只有开启 countdown 才共享剩余预算（8.3）。没有幂等的写接口，重试就是重复扣款/重复下单的制造机。

| 场景 | 建议 |
| --- | --- |
| 查询、幂等读 | `failover` + `retries=1~2` |
| 下单、扣款、支付 | `retries=0` 或 `failfast`，配幂等键 |
| 通知、日志 | `failsafe`/`failback`，但必须配监控 |
| 缓存刷新 | `broadcast`，控制实例数 |

**实践**：幂等键放业务字段（订单号、请求号）+ 数据库唯一索引；不要用"Redis setnx 就算幂等"——失败重试与并发重复是两件事，唯一索引才是最后防线。

### 9.3 限流、熔断与降级

| 手段 | 位置 | 语义 | 代价 |
| --- | --- | --- | --- |
| `executes` | 提供端 | 限制方法并发执行数，超限立即拒绝 | 拒绝会变成上游错误 |
| `actives` | 消费端 | 限制客户端并发调用数，超限**阻塞等待** | 占调用线程，放大延迟 |
| 方法级 TPS 限流 | 提供端 | 3.3.6 引入，按方法限 QPS | 需要准确阈值 |
| 熔断 | 消费端 | 失败率超阈值后快速失败 | 阈值/半开策略要调 |
| 降级 | 消费端 | mock/默认值/备用逻辑 | 容易掩盖故障 |

**边界**：`actives` 的等待上限取 `timeout`，默认 0 时是"等到有并发释放"，高并发下会惊群；**限流保护的是服务端，熔断保护的是调用方**，两者不能互相替代。

### 9.4 优雅上下线与预热

**停机顺序**（提供者）：

```text
反注册（unregister） → 等待在途请求 → 关闭端口 → 销毁线程池/连接
```

| 配置 | 默认值 | 说明 |
| --- | --- | --- |
| `dubbo.service.shutdown.wait` | 10000ms | 全局停机预算（以官方文档为准） |
| `dubbo.shutdownHook.listenIgnore` | false | 由容器管生命周期时置 true |

**边界**：注册中心不可用时 `unregister` 失败，节点会在会话超时后才消失，这段窗口是"幽灵实例"；Spring Boot 的 `server.shutdown=graceful` 只管 HTTP 入口，与 Dubbo 停机是**串行**的，两边预算相加不能超过 K8s 宽限期。

**预热**：新实例注册后权重从低到高，避免"已注册但 JIT 未热"的慢请求；Dubbo 的 `warmup` 参数控制预热时长。

### 9.5 上下文透传与异步

**结论**：`RpcContext` 是 **ThreadLocal**，同线程内隐式参数可透传；**跨线程、异步回调、线程池切换会丢**。

| 场景 | 是否透传 | 处理 |
| --- | --- | --- |
| 同线程同步调用 | ✅ | 默认 |
| 异步 `CompletableFuture` | ❌ | 手动复制附件，或用框架的上下文传播 |
| 提供端再调下游 | ✅（入站附件默认继续传） | `ContextFilter` 清理 `tag`/`timeout` 等 key |
| 自定义线程池 | ❌ | 包装 Runnable 复制 `RpcContext` |

**追问：为什么 traceId 有时丢？**
traceId 放在 `RpcContext` 附件里，跨线程就没了；要么用支持上下文传播的 Tracing 组件，要么显式传递。异步调用还会让"调用线程"和"回调线程"分离，MDC 同理。

### 9.6 异步调用

| 模式 | 调用线程行为 | 返回值 | 配置 |
| --- | --- | --- | --- |
| 同步（默认） | 阻塞等 `recreate()` | 业务对象 | `async=false` |
| 异步 | 立即返回 future | `CompletableFuture` | `async=true` |
| 单向 | 发送即返回 | `null` | `return=true` |
| 流式（Triple） | 背压驱动 | `StreamObserver`/Reactor | Triple 协议 |

**边界**：异步不等于"更快"，它只是把等待从业务线程移到回调线程；线程池、连接、下游容量仍是瓶颈。`async=true` 时异常不会同步抛出，必须处理 future 的异常分支。

### 9.7 故障排查：先定段位

| 异常/现象 | 发生在哪 | 先看什么 |
| --- | --- | --- |
| `No provider available` | Cluster/Directory | 注册中心有没有地址、路由是否过滤空、group/version 是否一致 |
| `Not found exported service` | 服务端寻址 | `path + version + group` 与暴露时是否一致 |
| `TIMEOUT_EXCEPTION` | Exchange | 服务端是否还在跑、是否 GC/慢 SQL、超时与重试配置 |
| `NETWORK_EXCEPTION` | Transport | 连接、端口、防火墙、TLS |
| `SERIALIZATION_EXCEPTION` | Codec | 双端序列化是否一致、类是否在白名单 |
| `SERVER_THREADPOOL_EXHAUSTED` | 提供端线程池 | 慢方法、下游、锁；线程栈 |
| 调用慢但 CPU 正常 | 字节层/下游 | 响应大小分布、单连接吞吐、下游 RT |

**口诀**：**先看异常类型定段位，再 dump URL 看配置，最后才进源码。** 一上来翻 Netty 日志是最低效的排查方式。

---

## 10. Triple 与跨语言

### 10.1 Triple 是什么

**结论**：Triple 是 Dubbo 3.x 的 RPC 协议族：核心/gRPC 兼容子协议基于 **HTTP/2**，3.3 的 Triple X 另支持 **HTTP/1 unary 与 HTTP/3**；IDL 模式用 Protobuf，Java 接口模式用 wrapper + 所选序列化。它把 RPC 投影到 HTTP 语义上：`:path` 是服务名/方法名，`content-type` 区分 gRPC 与 Triple wrapper，gRPC 兼容路径用 trailer 带状态码。

**为什么需要它？** dubbo 私有协议有三个天花板：

- **过不了七层网关**：网关不认识私有二进制帧，只能四层转发；
- **跨语言要重写协议栈**：每种语言都得实现一遍 Dubbo 协议；
- **没有标准流式语义**：服务端流、双向流要自己造。

Triple 用 HTTP 语义（核心是 HTTP/2）解决这三点：网关只需读 HTTP 语义就能路由；多语言用标准 gRPC 栈即可互通；流式直接映射到 HTTP/2 stream。

### 10.2 与 gRPC 的关系

| 维度 | 关系 |
| --- | --- |
| 传输 | 核心/gRPC 兼容子协议都是 HTTP/2，帧格式兼容；Triple 3.3 另有 HTTP/1 unary 与 HTTP/3 |
| 编码 | IDL 模式都用 Protobuf；Java 接口 wrapper 模式用所选序列化（3.3 默认 hessian2、3.2 fastjson2），包在 `TripleRequestWrapper` 里 |
| 服务名 | `package.Service/Method`，必须与 proto 完全一致 |
| 互通 | **protobuf IDL 模式可与标准 gRPC 双向互调**；Java 接口模式 gRPC 客户端解不了 |
| 治理 | Dubbo 客户端调 gRPC 服务端时，Cluster/LB/路由仍生效 |

**一句话**：Triple 不是"另一个 gRPC"，而是"**带 Dubbo 治理能力的 gRPC 兼容协议**"；纯 gRPC 没有内置的注册发现、路由、容错。

**追问：Dubbo 服务能被 gRPC 客户端直接调吗？**
能，前提是用 **proto IDL 模式**发布，且服务名/包名与 proto 一致；Java 接口模式发布的服务，gRPC 客户端不认 content-type。

### 10.3 四种调用模式

| 模式 | 请求 | 响应 | 典型场景 | 重试友好度 |
| --- | --- | --- | --- | --- |
| Unary | 1 | 1 | 常规 RPC | 高（幂等时可重试） |
| Server Streaming | 1 | N | 大结果集、订阅、导出 | 低（重发会重复消费） |
| Client Streaming | N | 1 | 批量上传、聚合 | 低（难判断已发送部分） |
| Bidirectional | N | N | 实时对话、推送 | 最低（无断点续传） |

**方向规则**：Java 接口里，方法参数中的 `StreamObserver` 是**响应流**，方法返回的 `StreamObserver` 是**请求流**；`onCompleted()` 只能调一次，回调里不要做阻塞操作。

### 10.4 网关穿透

```text
客户端 --HTTP/2--> 七层网关 --按 :path 路由--> Triple 实例
                      |-- 透传 HEADERS/DATA/trailers
```

**能穿透的本质**：网关不需要懂 Dubbo，只需要读 HTTP 语义。**底线**：走 gRPC 兼容或流式时，HTTP/2 必须端到端（h2/h2c）且不缓冲响应（否则 trailers 与流式数据会被攒到最后）；HTTP/1 unary 可以降级为普通 POST，但只有 unary。Nginx 用 `grpc_pass`、Envoy 原生支持、APISIX/Higress 有 Triple 代理示例。

**边界**：中间任何一跳降级到 HTTP/1.1，流式直接失效；网关的超时要大于流式持续时间，否则长连接会被网关先掐断。

### 10.5 什么时候用 Triple

| 场景 | 建议 |
| --- | --- |
| 新服务、要过网关、要跨语言 | ✅ 首选 Triple |
| 已有 dubbo 协议存量、纯 Java 内网 | ⚠️ 可保留，按需双协议灰度 |
| 需要双向流/服务端流 | ✅ Triple |
| 极致低延迟、小报文、纯 Java | dubbo 协议仍更轻（16 字节头 vs HTTP/2 帧开销） |
| 浏览器直连 | ❌ 用 REST/gRPC-Web，别直连 Triple |

**迁移**：双协议暴露（dubbo + tri）→ 消费端按服务灰度切 `protocol=tri` → 观察网关与流式行为 → 收敛。不要在同一批次同时改"协议 + 序列化 + 注册模型"。

### 10.6 边界与代价

- **队头阻塞转移**：HTTP/2 的 stream 级多路复用解决了 HTTP/1.1 的队头阻塞，但 TCP 层丢包仍会阻塞所有 stream；
- **网关超时**：流式请求容易被网关的 idle timeout 掐断；
- **调试方式变了**：不再能简单 telnet，需要 `grpcurl`/HTTP/2 工具；
- **Java 接口模式与 IDL 模式不互通**：选型时先定契约方式。

---

## 11. 可观测性与运维

### 11.1 核心指标

| 维度 | 指标 | 用途 |
| --- | --- | --- |
| 流量 | QPS、请求数、按服务/方法 | 容量与异常检测 |
| 延迟 | RT 分位（P50/P95/P99）、按方法 | 定位慢服务 |
| 错误 | 失败率、异常类型分布 | 区分业务异常与框架异常 |
| 资源 | 线程池活跃数/队列、连接数 | 判断打满与泄漏 |
| 依赖 | 注册中心推送次数、元数据 revision | 判断推送风暴 |

**边界**：平均 RT 会掩盖长尾；线程池指标正常不代表没有队头阻塞（5.2）。**看 p99 + 响应大小分布**，比看平均值有用。

### 11.2 QoS 命令

QoS 默认开启、监听 **22222**、默认只允许本机访问（以官方文档为准）：

| 命令 | 作用 |
| --- | --- |
| `ls` | 列出服务与 URL（看合并后的最终配置） |
| `ps` / `ps -l` | 列出端口/连接 |
| `count` | 单方法调用统计 |
| `metrics` | 指标快照 |
| `getAddress` | 查某服务的地址 |
| `offline` / `online` | 摘流量/恢复（只反注册，不断连） |
| `invoke` | 在线调用（会真实执行写操作） |
| `switchLogLevel` | 动态调日志级别 |
| `startup`/`ready`/`live` | 探针 |
| `gracefulShutdown` | 优雅停机 |

**边界**：QoS 无强认证，能摘流量、在线调用、改日志；**只绑 localhost，K8s 不建 Service**，安全组绝不能放通 22222。匿名访问的默认权限，官方文档存在 **PUBLIC 与 NONE 两种口径**（新版本趋严），生产按 **NONE** 规划，并显式配置 `permission-level`。

### 11.3 故障排查 SOP

```text
1. 看现象：全量失败 / 部分失败 / 变慢 / 报错类型
2. 定段位：NO_INVOKER → Cluster；TIMEOUT → Exchange；SERIALIZATION → Codec；
           THREADPOOL → 提供端；Not found exported → 服务端寻址
3. dump 配置：QoS ls 看最终 URL（超时/重试/路由/序列化）
4. 看拓扑：注册中心地址数、实例健康、是否路由过滤空
5. 看单机：线程池、GC、连接数、慢 SQL、下游 RT
6. 止血：摘流量/回滚配置/扩容/降级；再做根因
```

**追问：为什么"重启就好了"是危险信号？**
说明问题与"进程内状态"有关（连接泄漏、线程池泄漏、本地缓存、注册订阅卡住），重启只是清了状态；不找到根因，下次发布还会复现。

### 11.4 性能调优基线

| 参数 | 默认值（以官方文档为准） | 调优方向 |
| --- | --- | --- |
| `timeout` | 1000ms | P99 × 1.5~2；长任务方法级单独设 |
| `retries` | 2 | 写接口 0；读接口 ≤1 |
| `threads` | 200 | 按 IO/CPU 密集评估，配合压测 |
| `queues` | 0 | 保持 0 或小队列，避免排队掩盖过载 |
| `connections` | 0（共享 1 条） | 仅大报文/写缓冲瓶颈时加 |
| `payload` | 8MB | 按业务调小，别为偶发大报文全局调大 |
| `iothreads` | `min(cpu+1,32)` | 通常不动 |

**压测口径**：先压单实例找拐点（线程池打满/RT 陡增），再算集群容量；注意 `retries=2` 会让"挂 1/3 实例"时的实际流量变成 `1 + 2 × 1/3 ≈ 1.67` 倍（1.5 倍对应挂 1/4）；区分冷启动（JIT 未热）与稳态。

### 11.5 边界

可观测性本身有成本：Metrics 基数爆炸（按方法/参数打标签）、Tracing 采样丢失关键请求、accesslog 写盘拖慢 IO。**默认采样 + 按需开 debug**，比"全量打开"更可持续。

---

## 12. 版本演进与选型

### 12.1 3.x 改了什么

| 版本 | 关键变化 | 面试价值 |
| --- | --- | --- |
| 2.6 | 经典 RPC、XML 配置、ZK 注册 | 老系统血缘 |
| 2.7 | 异步 `CompletableFuture`、元数据/配置中心拆分、标签/条件路由 | 高频考点 |
| 3.0 | **应用级服务发现**、**Triple**、ScopeModel、K8s 集成 | 必答 |
| 3.1 | xDS Proxyless Mesh、Fastjson2、端口复用 | Mesh 话题 |
| 3.2 | **内置 Metrics/Tracing**、Native Image、**JDK 17 + Boot 3**、P2C | 高频 |
| 3.3 | **Triple X（HTTP/1/2/3）**、Loom 虚拟线程、AOT 成熟 | 新版本 |

**一句话记忆**：2.7 解决"怎么治"，3.0 解决"怎么规模化发现"，3.2 解决"怎么可观测 + 上云原生"，3.3 解决"怎么和 HTTP 世界说同一种话"。

### 12.2 版本归属易错清单

| 易错说法 | 事实 |
| --- | --- |
| "3.0 支持 Spring Boot 3" | 错，**3.2.0 才官方支持 JDK 17 与 Boot 3** |
| "应用级发现是 3.1 引入" | 错，**3.0.0 的核心功能** |
| "Metrics/Tracing 是 3.3 才有" | 错，**3.2.0 内置** |
| "Triple 是 3.3 才有" | 错，**3.0 就有**，3.3 是 Triple X |
| "3.3.7 官方认证 JDK 8–25" | 不准确，官方矩阵列 8/17/21，3.3.7 Release 写的是 "Add JDK 25 support" |
| "3.x 默认只用应用级发现" | 错，默认 `register-mode=all`，双注册 + 双订阅 |
| "线程池隔离默认开启" | 不准确，官方博客明确默认共享线程池 |

**3.3 破坏性变更（升级前逐项核对）**

| 变更 | 影响 | 迁移 |
| --- | --- | --- |
| REST 协议实现移除 | 原 `rest://` 提供者不可用 | 提供者改 `protocol=tri`（Triple REST）；消费者按需加 `dubbo-rpc-rest` |
| ZooKeeper 3.4 支持移除 | ZK 3.4 客户端不可用 | 升 ZK 3.8+ / Curator 5，换 curator5 starter |
| JDK 序列化默认不提供 | `serialization=java` 直接失败 | 引 `org.apache.dubbo.extensions:dubbo-serialization-jdk:3.3.0`，并评估 gadget 风险 |
| Nacos legacy 订阅默认关闭 | 2.7.3 及以前的服务名发现不到 | 需要时配 `-Dnacos.subscribe.legacy-name=true` |
| `register=false` 语义变化 | 3.3 起用 QoS `online` 也无法注册 | 优雅上线改 `delay=-1` + `-Ddubbo.application.manual-register=true` |

### 12.3 升级路径

```text
2.7 → 3.0/3.1：先升依赖与配置，开双注册双订阅，验证 Triple 可选
3.1 → 3.2：JDK 17 / Boot 3 迁移（jakarta 命名空间），开 Metrics/Tracing
3.2 → 3.3：hessian-lite 4.0（JDK 17+ 类可见性）、Triple X、按需开虚拟线程
```

**升级的三条纪律**：

- **一次只改一个维度**：注册模型、协议、序列化、JDK 版本不要同批；
- **保留回滚开关**：`FORCE_INTERFACE`、旧协议端口、旧序列化配置至少留一个版本周期；
- **契约测试覆盖序列化**：本地调用会掩盖 DTO 不兼容，必须强制远程。

### 12.4 Mesh 与云原生

| 形态 | 治理位置 | 优点 | 代价 |
| --- | --- | --- | --- |
| SDK（传统） | 进程内 | 性能好、功能全 | 多语言难、升级要推业务 |
| Proxyless Mesh | xDS 控制面 + SDK 数据面 | 保留性能，治理可集中 | 依赖控制面，复杂度上升 |
| Sidecar Mesh | 独立代理 | 语言无关、业务零侵入 | 多一跳、资源开销、协议支持受限 |

**边界**：Sidecar 对 dubbo 私有协议支持有限，Triple（HTTP/2）才是 Mesh 友好的形态；"上 Mesh"不等于"去掉 SDK"，服务发现、序列化、契约仍在进程内。

### 12.5 与 Spring Cloud 的选型

| 判断项 | 倾向 Dubbo | 倾向 Spring Cloud |
| --- | --- | --- |
| 语言 | Java 单语言 | 多语言/多栈 |
| 契约 | 要编译期强约束 | 要弱契约、快速迭代 |
| 治理 | 要 SDK 级灰度/路由/容错 | 组件拼装即可 |
| 团队 | 有平台能力维护注册中心/治理 | 希望用现成组件 |
| 对外 | 内部东西向 | 南北向 API |

**结论**：不是二选一。常见是"Dubbo 做内部 RPC，Spring Cloud Gateway 做南北向，Nacos 同时做注册与配置"。

### 12.6 选型决策树

```text
需要跨语言/流式？ → 是 → gRPC 或 Triple
        ↓ 否
需要编译期契约 + SDK 治理？ → 是 → Dubbo
        ↓ 否
只是少量服务互调？ → 是 → REST/模块化单体
        ↓ 否
已在 Mesh 上且只需基础治理？ → 是 → Sidecar/xDS，慎引 SDK
```

---

## 13. 快问快答 40 题

| # | 问题 | 一句话答案 |
| --- | --- | --- |
| 1 | Dubbo 是什么 | 以 Java 接口为契约、SDK 内置治理的 RPC 框架 |
| 2 | 和 Spring Cloud 的区别 | Dubbo 治理在 SDK 内，Spring Cloud 靠组件拼装 |
| 3 | 和 gRPC 的区别 | gRPC 是 IDL + HTTP/2，治理要自建；Triple 可互通 |
| 4 | 核心角色 | Provider、Consumer、Registry、Metadata、Config、Monitor |
| 5 | 三个中心各存什么 | 地址 / 接口元数据 / 动态配置 |
| 6 | 十层口诀 | 服配代注簇，监协换传序 |
| 7 | 一次调用的主干 | 代理 → Mock/ClusterInvoker → 选中 provider 的 Consumer Filter → Invoker → Exchange → Netty → 服务端 |
| 8 | URL 是什么 | 配置总线 + 服务坐标 + 扩展点参数包 |
| 9 | Invoker 是什么 | 统一的"可调用实体"，贯穿所有层 |
| 10 | Exporter 为什么存在 | 反注册句柄 + 服务端寻址表的 value |
| 11 | Directory/Router/Cluster/LB | 候选 / 过滤 / 容错 / 选一个 |
| 12 | 默认容错策略 | failover，`retries=2`（共 3 次） |
| 13 | `retries=2` 含义 | 首次之外再 2 次，不是总共 2 次 |
| 14 | 六种负载均衡 | random、roundrobin、leastactive、consistenthash、shortestresponse、adaptive |
| 15 | 一致性哈希用在哪 | 有状态缓存、要粘住同一实例 |
| 16 | SPI 相比 JDK SPI | 命名、按需实例化、IOC、Activate 排序 |
| 17 | @Adaptive 作用 | 运行期按 URL 参数选实现 |
| 18 | Wrapper 作用 | 无注解装饰器，织入 Filter/Listener |
| 19 | 暴露做什么 | 生成 Invoker、开端口、登记 Exporter、注册 |
| 20 | 引用做什么 | 订阅地址、生成 Invoker、生成代理 |
| 21 | 本地暴露 | injvm，同 JVM 不走网络；可见性受 Module 限制 |
| 22 | 泛化调用 | 无接口 jar 也能调，网关常用，失去编译期契约 |
| 23 | dubbo 协议头 | 16 字节，魔数 `0xdabb`，含 requestId 与 bodyLen |
| 24 | 为什么长连接 | 摊薄握手成本，避免大量 TIME_WAIT |
| 25 | 为什么单连接 | NIO 多路复用，并发由线程池决定 |
| 26 | 粘包半包怎么解 | 先读 16 字节头拿长度，再读满 body |
| 27 | IO/业务线程为何分开 | 慢业务会阻塞整个 event loop |
| 28 | 默认线程池 | fixed、200 线程、队列 0、AbortPolicyWithReport |
| 29 | 线程池打满会怎样 | 拒绝并抛 `SERVER_THREADPOOL_EXHAUSTED` |
| 30 | 默认序列化 | dubbo 协议 hessian2；Triple IDL 模式 protobuf，Java 接口 wrapper 沿用所选序列化（3.3 默认 hessian2、3.2 fastjson2） |
| 31 | hessian2 的坑 | BigDecimal equals、java.time、枚举、泛型、不可变集合 |
| 32 | 反序列化安全默认 | 3.2 起 STRICT，白名单类检查 |
| 33 | 注册中心全挂 | 存量可调，增量失效（盲飞） |
| 34 | check=false 代价 | 允许启动但不保证可用，故障推迟到首个请求 |
| 35 | 接口级 vs 应用级 | O(接口×实例) vs O(应用×实例) |
| 36 | 迁移三阶段 | 双注册双订阅 → 灰度收敛 → 清理 |
| 37 | 默认超时 | 1000ms，只约束消费端等待 |
| 38 | 超时能终止服务端吗 | 不能，服务端继续执行 |
| 39 | 优雅停机顺序 | 反注册 → 等在途 → 关端口 → 销毁资源 |
| 40 | Triple 与 gRPC | 核心/gRPC 兼容子协议走 HTTP/2 + Protobuf（IDL）；3.3 另有 HTTP/1/3，Java wrapper 用所选序列化 |

---

## 14. 面试答题模板与反问

### 14.1 一个完整的线上问题叙事

问"讲一个你排查过的 Dubbo 线上问题"，按**背景 → 排查 → 方案 → 权衡 → 结果**讲：

> **背景**：订单服务偶发重复下单，比例约 0.3%，集中在晚高峰。
>
> **排查**：先按订单号聚合日志，发现同一订单有两条创建记录，间隔约 1.2s；再看消费端配置，`timeout=800ms`、`retries=2`。定位到第一次请求在服务端执行成功，但响应超过 800ms，消费端超时后 `failover` 换实例重试，第二次又创建了一单。根因是写接口用了默认重试，且没有业务幂等键。
>
> **方案**：① 写接口改 `retries=0` + `failfast`；② 订单号作为幂等键 + 数据库唯一索引；③ 慢 SQL 优化，把 P99 压到 300ms 以内；④ 监控 `CLUSTER_FAILED_MULTIPLE_RETRIES` 日志。
>
> **权衡**：没有引入分布式事务——单库场景唯一索引足够；也没有把超时调得很大，那只会把故障从"重复"变成"线程池打满"。
>
> **结果**：重复归零；把"写接口禁止默认重试"写进团队规范，代码评审加检查项。

**为什么这个叙事有效**：它有具体数字（0.3%、800ms、1.2s）、有因果链（超时 → 重试 → 重复）、有取舍（为什么不是调大超时）、有沉淀（规范）。

### 14.2 不会答时怎么办

不要编。可以说：

- "这块我没在生产实践过，我的理解是……（讲机制），如果是我会先写个最小 demo 验证。"
- 把问题拉回熟悉的相邻领域："这个和我们排查超时重试的思路类似，本质都是'消费端放弃、服务端还在跑'。"
- 明确边界："我只确认到 X，Y 部分没验证过，不敢下结论。"

面试官更怕"张口就来"，不怕"知道边界"。

### 14.3 可以反问的问题

- 你们的 Dubbo 版本和注册中心是什么？应用级发现收敛完了吗？
- 写接口的重试和幂等有团队规范吗？踩过重复调用的坑吗？
- 线程池是共享还是隔离？有没有因为慢方法打满过？
- 协议是 dubbo 还是 Triple？有跨语言或网关穿透的需求吗？
- 可观测性用的是内置 Metrics 还是自建？排障主要看什么？

这些问题能让面试官感觉你真的维护过 RPC 工程，而不是只写过 `@DubboReference`。

---

## 15. 参考资料

**官方文档**

- Apache Dubbo 官方文档（3.x，概念、配置、迁移、Triple）：<https://cn.dubbo.apache.org/zh-cn/overview/what/>
- Dubbo 3.x 开发指南（Java SDK，服务发现、序列化安全、QoS）：<https://cn.dubbo.apache.org/zh-cn/overview/mannual/java-sdk/>
- Dubbo 框架设计（十层架构、依赖方向、三域模型、URL 设计原则）：<https://dubbo.apache.org/zh/docsv2.7/dev/design/>
- Dubbo 源码仓库（3.3 分支）：<https://github.com/apache/dubbo/tree/3.3>
- 版本发布说明：[3.3.6](https://github.com/apache/dubbo/releases/tag/dubbo-3.3.6)、[3.3.7](https://github.com/apache/dubbo/releases/tag/3.3.7)
- 序列化类检查（白名单机制）：<https://dubbo.apache.org/en/overview/mannual/java-sdk/tasks/security/class-check/>

**专题内已核对的关键源码锚点**

- 调用链：`InvokerInvocationHandler#invoke`、`AbstractClusterInvoker#invoke`、`DubboInvoker#doInvoke`、`HeaderExchangeHandler#handleRequest`、`AbstractProxyInvoker#invoke`
- 协议：`ExchangeCodec`（16 字节头、魔数 `0xdabb`）、`DubboCodec#encodeRequestData`
- 集群：`FailoverClusterInvoker#doInvoke`、`AbstractClusterInvoker#select`
- 注册：`MigrationRule#getStep`、`RegistryDirectory`、`AbstractRegistry`（本地缓存）
- 安全：`DefaultSerializeClassChecker#loadClass`、`PermittedSerializationKeeper#checkSerializationPermitted`

**未逐项核验的表述**：各版本补丁级特性以对应 GitHub Release note 为准；默认值随版本可能调整，落地前请核对所用版本文档；Triple 与部分网关的兼容性、gRPC reflection 默认行为未逐项验证。

---

## 附：一页速记

**分层与模型**

1. 服配代注簇，监协换传序；前五层管语义与治理，后五层管字节与连接。
2. URL = 配置总线 + 服务坐标 + 扩展点参数包；`serviceKey = group/interface:version`。
3. Proxy 伪装接口，Cluster 伪装单实例，Protocol 伪装远程，Exporter 挂端口。

**调用与协议**

4. 调用主干：代理 → Mock/Cluster（列表/过滤/选址/容错）→ 选中 provider 的 Consumer Filter → Invoker → Exchange → Netty。
5. 同步发生在 `recreate()`；底层始终异步 + requestId 配对，响应允许乱序。
6. 16 字节头：魔数 `0xdabb` + flag + status + requestId + bodyLen；body 首字段是协议版本 `"2.0.2"`。
7. 单连接的前提是 NIO；业务层无队头阻塞，字节层有；大报文/慢消费者会拖 p99。

**线程与序列化**

8. IO 线程只搬字节，业务进池；默认 fixed/200/队列 0，宁可拒绝不排队。
9. dubbo 协议默认 hessian2；Triple IDL 走 protobuf，Java 接口 wrapper 沿用所选序列化（3.3 hessian2、3.2 fastjson2）。
10. 3.2 起反序列化默认 STRICT；白名单、序列化 ID、类检查三道闸。
11. 契约只加不改；枚举留兜底，金额用 `compareTo`。

**注册与治理**

12. 三中心：地址 / 元数据 / 配置；默认 `register-mode=all`、`APPLICATION_FIRST`。
13. 迁移顺序：提供端 all → 消费端 APPLICATION_FIRST → 灰度 FORCE_APPLICATION → 提供端 instance。
14. 默认 `failover + random + retries=2`；写接口 `retries=0`，幂等键 + 唯一索引。
15. 默认超时 1000ms，只约束消费端；超时不会终止服务端。
16. 优雅停机：反注册 → 等在途 → 关端口 → 销毁；QoS 22222 只绑本机。

**版本与选型**

17. 3.0 应用级发现 + Triple（核心 HTTP/2）；3.2 Metrics/Tracing + Boot 3；3.3 Triple X（HTTP/1/3）+ Loom。
18. 3.3.6 Affinity Router、方法级 TPS、Mutiny；3.3.7 JDK 25 支持。
19. 对外 REST、多语言/流式 gRPC/Triple、Java 单栈要治理选 Dubbo；服务少就别上 RPC。

> 一句话收束：**Dubbo 的复杂度不是"层多"，而是"每一层都对应一个你可能要换的东西"——协议、序列化、注册中心、路由、容错。面试时能把"换什么、怎么换、换了失去什么"讲清楚，比背全十层更有说服力。**

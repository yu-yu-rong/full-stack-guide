# 分布式追踪：Dapper 模型与 OpenTelemetry 实践

> 一句话概括：分布式追踪用「traceId 串起一棵 span 树」回答**一次请求在分布式系统里到底走了哪条路、每一段花了多久**；
> 它的全部工程难点不在「记一条日志」，而在**上下文如何不丢地穿过线程池、RPC 与 MQ**，以及**如何把观测开销压到业务无感**——Dapper 给出了模型与两个设计目标，W3C Trace Context 给出了跨厂商传播标准，OpenTelemetry 把这两者变成了今天的行业事实标准。

预计阅读时间：大约 100 分钟

所属主题：[分布式系统常见面试题总结](summary.md)

**版本基线**：本文以 **Dapper 论文（Google 技术报告 dapper-2010-1，2010）**、**W3C Trace Context（Recommendation，2021-11-23 版）**、**OpenTelemetry 规范 1.x（trace API/SDK 已 stable，Java agent 2.x / opentelemetry-java 1.6x）**、**SkyWalking 9.x/10.x（OAP 文档 v10.4.0/v11.0.0，skywalking-java agent main 分支）**、**JDK 17+** 为基线。源码锚点用 `类名#方法名` 标注，版本差异单独注明；论文与规范的关键表述均给出原文出处，未逐条核实的项在文中明确说明。ThreadLocal/TTL 的存储与清理机制归 [../backend/java/concurrency/threadlocal.md](../backend/java/concurrency/threadlocal.md)，MQ 本身的机制归 [../kafka/summary.md](../kafka/summary.md)，本文不复述，只在真正相关处链接。

---

## 0. 阅读路线

| 读者 | 建议阅读 | 关注点 |
| --- | --- | --- |
| 初级（1 年内） | 1、2.1~2.2、4.3、8.1 | 追踪解决什么问题、trace/span 是什么、traceparent 长什么样、traceId 怎么进日志 |
| 中级（1~3 年） | 全部，重点 3、4、5.3、6.2 | 跨线程/跨进程传播机制、agent 埋点原理、头采样配置与语义约定 |
| 高级（3 年+） | 2.3~2.4、3.2、6.3、7、8.2~8.5 | RPC 耗时分解与时钟偏差、尾采样代价、缓冲丢弃策略源码、断链排查 |
| 选型/架构 | 1.3、5.5、6.4、7.4、9 | OTel vs SkyWalking 定位差异、采样组合策略、追踪系统自保护、成本账 |

目录：

1. 为什么需要分布式追踪
2. Dapper 数据模型：trace、span、annotation
3. 进程内传播：ThreadLocal 与异步断层
4. 跨进程传播：HTTP、RPC、MQ 与 W3C Trace Context
5. OpenTelemetry：标准，不是后端
6. 采样：头采样 vs 尾采样
7. 性能开销与上报：追踪不能成为故障源
8. 工程实践与排查
9. 高频追问集
10. 参考资料

---

## 1. 为什么需要分布式追踪

### 1.1 一次请求，N 个服务、N 个线程、一条 MQ

**结论**：单体时代「一个请求 = 一个线程里的一段调用栈」，栈就是因果链；微服务时代一次请求被拆成**跨进程、跨线程、跨消息队列**的碎片，没有任何一台机器持有完整现场——分布式追踪就是把碎片按因果关系重新拼起来的机制。

Dapper 论文用 Google 的 universal search 描述过这个困境（§1）：一次搜索查询会扇出到数百个查询服务器，外加广告、拼写检查、图片/视频等子系统，「thousands of machines and many different services might be needed to process one universal search query」。工程师只看总延迟知道有问题，但猜不出是哪个服务、为什么慢——因为服务每周都在增改、每个服务由不同团队维护、机器还被多个应用共享。

落到一个典型电商链路：

```text
用户 → 网关 → 订单服务 A ─┬→ 库存服务 B（RPC）
                          ├→ Redis 缓存（同步 IO）
                          └→ Kafka: order-created（异步）
                                   └→ 积分服务 C（消费，可能几秒后才执行）
```

没有追踪时，三个经典问题都答不了：

| 问题 | 为什么难 |
| --- | --- |
| 这次请求慢在哪一段？ | 总耗时散落在 4 个进程的日志里，时间戳对不齐，还有 MQ 里的排队时间 |
| 这次报错是谁引起的？ | A 的超时可能是 B 慢，B 慢可能是缓存击穿；异常日志各自孤立 |
| 谁依赖谁？ | 依赖关系动态变化，配置和文档都追不上（Dapper §6.3 专门用 trace 数据自动推断服务依赖） |

**机制**：追踪的做法是给每次请求分配一个全局 **traceId**，请求经过的每个工作单元记一个 **span**（带 spanId 与 parentSpanId），所有 span 共享 traceId，靠 parentSpanId 重建成一棵树。于是「一次请求的完整路径」变成一个可以按 traceId 精确检索的数据对象。

**边界**：追踪不是万能的。Dapper 论文自己承认（§7）：它能定位「哪一段慢」，但不总能给出根因——比如请求慢是因为**别的请求排在它前面**（排队效应），这需要应用层 annotation 补充队列长度等信息；批处理/合并写（coalescing）场景下，一个 span 的工作量会被错误地记到某一个请求头上。

### 1.2 可观测性三支柱：各回答不同的问题

**结论**：Logging、Metrics、Tracing 不是三选一的竞争关系，而是三个正交视角；**traceId 是把三者缝起来的线**。

| 支柱 | 回答的问题 | 数据形态 | 成本特征 | 典型工具 |
| --- | --- | --- | --- | --- |
| Logging | **发生了什么**（离散事件明细） | 文本/结构化事件流 | 量大、全文检索贵 | ELK、Loki |
| Metrics | **系统整体怎么样**（趋势、水位、告警） | 聚合时间序列（低基数） | 最便宜，可长期保留 | Prometheus |
| Tracing | **这一次请求走了哪条路**（因果链、单请求耗时分解） | span 树（高基数、带上下文） | 单条贵，靠采样控制 | Jaeger、Zipkin、SkyWalking、Tempo |

三者的协作路径（也是面试的标准答法）：

1. **Metrics 发现异常**：P99 延迟告警、错误率升高；
2. **Tracing 定位现场**：按服务/耗时/错误筛出一条具体 trace，看到慢在哪个 span；
3. **Logging 深挖根因**：拿 span 里的 traceId 去日志系统检索该请求的全部明细日志。

第 3 步成立的前提是 **traceId 进了日志的 MDC**（见 8.1）——这是「三支柱关联」最便宜也最必须做的一步。OTel 的 Context Propagation 文档还提到反向关联：SDK 可把 traceId/spanId 自动注入日志记录，metrics 也能按 trace 上下文聚合（exemplar 思路）。

### 1.3 Tracing、APM、日志的边界

**结论**：**Tracing 是一种数据模型与采集机制；APM 是一个产品品类**（Application Performance Monitoring，通常 = metrics + tracing + 告警 + 拓扑 + 有时含 profiling）；日志是另一条独立的数据管道。三者边界常被混用，面试要能分清。

- SkyWalking 官方协议文档对自己的定位很直白：「SkyWalking is more akin to an APM system, rather than a common distributed tracing system」——它的 sw8 传播头比通用追踪系统复杂得多，为的是 OAP 侧的分析性能（见 4.3 与 5.5）。
- Dapper 论文也明确：「it is not intended to replace all other tools」，追踪数据的作用是**把性能调查聚焦到某个局部**，再让其他工具（日志、profiler）上场。
- 反过来，日志替代不了追踪：把 traceId 打进日志只解决了「关联」，没有解决「结构化因果 + 耗时分解 + 跨服务检索」——你仍然要人肉拼调用树。

**追问：有了全量结构化日志，还需要追踪吗？** 期望答案：需要。日志是事件流，缺少 parentSpanId 表达的因果结构与统一的耗时语义；从日志重建调用树等于重新实现一遍追踪后端，且跨服务检索成本远高于按 traceId 直查。但小系统（两三个服务）确实可以「日志 + traceId」过渡，这是诚实的成本判断。

---

## 2. Dapper 数据模型：trace、span、annotation

### 2.1 trace 是一棵 span 树

**结论**：Dapper 的核心模型只有三个词——**trace（调用树）、span（树节点，一次工作单元）、annotation（节点上的带时间戳记录）**。论文 §2.1 原文：「In a Dapper trace tree, the tree nodes are basic units of work which we refer to as spans. The edges indicate a casual relationship between a span and its parent span.」

一个 span 携带（论文 §2.1 + OTel 概念文档的现代化表述）：

| 字段 | 含义 | 备注 |
| --- | --- | --- |
| name | 人类可读的操作名 | 如 `POST /orders`、`Helper.Call` |
| traceId | 整棵树共享的 ID | Dapper 用 64 位概率唯一整数；W3C/OTel 用 **128 位**（见 8.4） |
| spanId | 本工作单元的 ID | Dapper 64 位；W3C/OTel 64 位 |
| parentSpanId | 父 span 的 ID | **没有 parent 的就是 root span** |
| 起止时间戳 | 工作单元的开始/结束 | 跨主机时间戳有时钟偏差问题（见 2.3） |
| annotations / attributes / events | 附加信息 | 见 2.3 |

用第 1 节的电商链路画一棵 trace 树（span kind 见 2.2）：

```mermaid
flowchart TD
    GW["网关<br/>SERVER: POST /api/orders<br/>root span"] --> A["订单服务 A<br/>SERVER: POST /orders"]
    A --> B1["A→B 调用<br/>CLIENT: inventory.reserve"]
    B1 --> B["库存服务 B<br/>SERVER: reserve"]
    A --> RD["A→Redis<br/>CLIENT: GET stock:{id}"]
    A --> MQ["A→Kafka<br/>PRODUCER: order-created send"]
    MQ -.->|"消息里携带上下文<br/>（异步，可能延迟数秒）"| C["积分服务 C<br/>CONSUMER: order-created process"]
```

注意两条边的区别：实线是**同步因果**（父 span 还没结束，子 span 在它的生命周期内发生）；虚线是**异步因果**（PRODUCER span 早已结束，CONSUMER span 才刚开始）——这正是 MQ 追踪与 RPC 追踪的本质差异（见 4.2）。

**机制**：重建 trace 只需要「同 traceId + parentSpanId 指向」两条规则，不需要任何中心协调——每个进程独立生成 span、独立上报，后端按 ID 拼装。这是追踪系统能水平扩展的根基。

**边界**：树模型假设「一个请求一个 traceId」。批处理场景（一次 DB 批量写服务了 10 个请求）只能记到一个 trace 头上，Dapper §7 称之为 coalescing effects；OTel 用 **span links** 表达「一个 span 与多个因果前驱」的关系（如批量消费关联 10 条消息的 producer span），是对树模型的补充——链路从树变成了 DAG。

### 2.2 span kind：五种角色

**结论**：OTel 规范给每个 span 标一个 kind，告诉后端「这个 span 在调用关系里扮演什么角色、该怎么拼装」。五种取值（OTel Traces 概念文档原文语义）：

| kind | 含义 | 典型例子 |
| --- | --- | --- |
| SERVER | 同步入站远程调用的服务端 | 收到一个 HTTP 请求 / RPC 请求 |
| CLIENT | 同步出站远程调用的客户端 | 发出一个 HTTP 请求 / DB 查询（「同步」指不被排队延后处理，与 async/await 无关） |
| PRODUCER | 创建一个可能被异步处理的作业 | 向 MQ 发一条消息 |
| CONSUMER | 处理 producer 创建的作业，**可能在 producer 结束很久之后才开始** | 消费一条 MQ 消息 |
| INTERNAL | 不跨进程边界的内部操作（默认值） | 本地方法、内部计算 |

规范给出的拼装规则：「the parent of a server span is often a remote client span, and the child of a client span is usually a server span. Similarly, the parent of a consumer span is always a producer」。

**一个重要的模型差异**（高频深挖点）：

| 系统 | 一次 RPC 记几个 span |
| --- | --- |
| Dapper / Zipkin | **一个** span，由客户端与服务端共同贡献 annotation（论文 §2.1：「every RPC span contains annotations from both the client and server processes, making two-host spans the most common ones」） |
| OTel | **两个** span：调用方 CLIENT + 被调方 SERVER，各自独立上报，靠 parentSpanId 关联 |
| SkyWalking | 调用方 ExitSpan + 被调方 EntrySpan，跨进程引用叫 **reference**（携带 traceId、segmentId、spanId、服务/实例/端点、目标地址） |

OTel 拆成两个 span 的好处：两端时钟各自记录、互不污染，网络耗时 = CLIENT 时长 − SERVER 时长的近似计算更自然；代价是 span 数量翻倍、后端拼装逻辑更复杂。

SkyWalking 还多一层 **segment** 概念（Trace Data Protocol v3 原文）：「The segment is a unique concept in SkyWalking. It should include all spans for each request in a single OS process」——**一个进程内一次请求的所有 span 打包成一个 segment 上报**，span 分 Entry（服务提供方/MQ 消费方）、Exit（服务调用方/MQ 生产方）、Local（普通本地方法）三类。映射关系：Entry≈SERVER+CONSUMER，Exit≈CLIENT+PRODUCER，Local≈INTERNAL。

### 2.3 annotation → attributes/events：RPC 耗时分解

**结论**：Dapper 的 annotation 是「span 上带时间戳的记录」，分两类（论文 §2.3）：文本 annotation（`TRACEPRINTF("cache hit ...")`）与 key-value annotation。OTel 把它拆成了两个概念：

| Dapper | OTel 对应物 | 区别 |
| --- | --- | --- |
| 带时间戳的文本 annotation | **span event**（「a structured log message (or annotation) on a Span」） | 时间点有意义 → event |
| key-value annotation | **span attribute** | 时间点无意义 → attribute；创建时设置才对采样器可见 |

Zipkin 把 RPC 场景的 annotation 规范化为四个（Zipkin instrumenting 文档原文定义）：

| annotation | 全称 | 含义 |
| --- | --- | --- |
| cs | Client Send | 客户端发出请求，span 开始 |
| sr | Server Receive | 服务端收到请求开始处理 |
| ss | Server Send | 服务端处理完毕发回响应 |
| cr | Client Receive | 客户端收到响应，span 结束 |

于是 RPC 耗时可以分解（Zipkin 文档的文字表述转成公式）：

```text
总耗时        = cr − cs
服务端处理    = ss − sr
网络 + 时钟偏差 = sr − cs   （Zipkin 原文：combination of network latency and clock jitter）
```

**边界/代价**：`sr − cs` **不是纯网络延迟**——cs/sr 来自两台机器的时钟，跨主机时间戳直接相减会混入时钟偏差。Dapper 论文的处理办法是利用因果约束：客户端一定先发、服务端一定后收，用这个事实给服务端时间戳定上下界（§2.1）。工程上要么依赖 NTP 把偏差压到毫秒级，要么只做「同主机 span 内部」的精确减法；跨主机比较出现负数时先怀疑时钟而不是代码。时钟偏差的系统性讨论见 [clocks-and-ordering.md](clocks-and-ordering.md)。

**实践**：OTel 时代不再手工记 cs/cr/ss/sr，而是 CLIENT/SERVER 两个 span 各自的起止时间天然提供同样的分解；MQ 场景 SkyWalking 用 sw8-x 头携带客户端发送时间戳，消费端自动算出 `transmission.latency`（消息在途/排队时间）打进 span——这是「异步链路耗时分解」的现成实现（见 4.2）。

### 2.4 两个设计目标：低侵入、低开销

**结论**：Dapper 论文摘要给出的设计目标是 **low overhead、application-level transparency、ubiquitous deployment**（外加 scalability）。前两个是追踪系统能不能活下来的关键，本文第 3~7 节全部是这两个目标的展开。

论文原文（§1）：

> Low overhead: the tracing system should have negligible performance impact on running services. … Application-level transparency: programmers should not need to be aware of the tracing system. A tracing infrastructure that relies on active collaboration from application-level developers … becomes extremely fragile.

两个目标各自的实现路径：

| 目标 | Dapper 的做法 | 今天的对应物 |
| --- | --- | --- |
| 低侵入（application-level transparency） | 把埋点限制在**少数公共库**：线程/控制流/RPC 库（核心代码 C++ <1000 行、Java <800 行）；trace context 挂 thread-local；回调自动携带创建者的 context | OTel Java agent 字节码增强（5.3）、SkyWalking agent 插件、框架内置埋点 |
| 低开销（low overhead） | **采样**（自适应，§4.4）+ **带外异步收集**（§2.5：span 写本地日志 → daemon 拉取 → Bigtable，不在 RPC 响应里捎带） | 头/尾采样（6）、环形队列 + 批量异步上报（7） |

**为什么收集必须带外（out-of-band）**？论文 §2.5.1 给了两个理由，面试能答出第二个才算读懂：

1. **网络动力学失真**：一条 trace 可能有数千 span，而 RPC 响应本身可能不到 10KB——把 trace 数据塞进响应头会「dwarf the application data」，观测行为本身改变了被观测对象；
2. **非嵌套执行**：很多中间件在自己的后端全部返回之前就先给调用方回结果，in-band 收集假设 RPC 完美嵌套，覆盖不了这种模式。

**追问：为什么埋点要放在公共库而不是业务代码？** 期望答案：业务埋点依赖开发者自觉，漏埋/错埋会让链路断掉且无人察觉（fragile）；公共库埋点一次覆盖所有应用，新服务上线即被追踪（ubiquitous）。代价是公共库必须极其稳定——它被链接进海量进程，出 bug 就是全局事故，这也是 agent 需要严格异常隔离与版本兼容检查的原因（7.4）。

---

## 3. 进程内传播：ThreadLocal 与异步断层

### 3.1 Context 存在 ThreadLocal 里

**结论**：进程内追踪上下文的载体是 **ThreadLocal**——Dapper 论文 §2.2 原文：「When a thread handles a traced control path, Dapper attaches a trace context to thread-local storage.」OTel Java 的 `Context` 同样如此：一个**不可变的 key-value 束**（官方 API 文档原文：「An immutable bundle of key value pairs」），当前线程的 Context 存在线程局部存储里，`Context.current()` 读取，`context.makeCurrent()` 绑定并返回 `Scope`，`Scope.close()` 恢复原值。

```java
// OTel Java API（opentelemetry-java 1.x，文档示例同构）
Span span = tracer.spanBuilder("doWork").startSpan();
try (Scope scope = span.makeCurrent()) {   // 绑定到当前线程；新 span 默认以 Context.current() 里的 span 为父
    // 业务逻辑：这里创建的任何子 span 自动挂在 span 下
} finally {
    span.end();
}
```

ThreadLocal 的存储结构（ThreadLocalMap、弱引用 key）、清理算法、泄漏与串号机制**全部归 [../backend/java/concurrency/threadlocal.md](../backend/java/concurrency/threadlocal.md)**，本文只强调追踪视角的三个推论：

1. **Context 不可变 + Scope 恢复**的设计，正是为了避免线程池复用时的上下文串号——对应 threadlocal 专题 §4.3 的模式 A（§5.1 串号事故）；
2. `Scope` 忘记 close 等价于 ThreadLocal 忘记 remove：上下文残留给同线程的下一个请求（官方文档警告「Failure to call Scope.close() is an error and may cause memory leaks」）；
3. **ThreadLocal 只管进程内**。跨线程要显式搬运（3.2），跨进程要显式协议透传（4）——这是追踪断链的两大来源。

### 3.2 线程池/异步：提交时捕获，执行时恢复

**结论**：线程池的 worker 与提交任务的线程**没有创建关系**，ThreadLocal（含 InheritableThreadLocal）都传不过去；解法统一是「**提交时捕获快照 → 执行前设置到执行线程 → 执行后恢复原状**」三段式。TTL 的 capture/replay/restore 与 OTel 的 `Context.wrap` 是同一个模式的两种实现（机制细节见 [../backend/java/concurrency/threadlocal.md](../backend/java/concurrency/threadlocal.md) 第 7 节，此处不复述）。

OTel Java 的现成 API（官方 API 文档原文：「These utilities wrap utility classes like Scheduler, ExecutorService, ScheduledExecutorService, Runnable, Callable … and modify their behavior to call Context.makeCurrent() before running」）：

```java
// 方式一：装饰线程池——该池所有任务自动携带提交时的 Context
ExecutorService tracedPool = Context.current().wrap(rawPool);
tracedPool.submit(() -> {
    // Span.current() 仍是提交线程里的那个 span，子 span 正确挂树
});

// 方式二：装饰单个任务
rawPool.submit(Context.current().wrap(() -> doWork()));
```

各异步场景的方案对照：

| 场景 | 方案 | 边界 |
| --- | --- | --- |
| 普通线程池 | `Context.current().wrap(pool/task)`；或 TTL 装饰；或 OTel agent 自动增强 executor（以 supported-libraries 清单为准） | 装饰必须覆盖**所有提交入口**，漏一个断一处 |
| CompletableFuture | 默认走 ForkJoinPool，同样需要 wrap/TTL Agent；编排语义见 [../backend/java/concurrency/forkjoin-and-completable-future.md](../backend/java/concurrency/forkjoin-and-completable-future.md) | `thenApplyAsync` 换池后上下文再断一次，每个异步跳板都要覆盖 |
| Reactor / 响应式流 | 线程模型完全脱离 ThreadLocal，需 micrometer `context-propagation` 库 + `Hooks.enableAutomaticContextPropagation()`（Reactor 3.5.3+，具体以 Reactor/Micrometer 官方文档为准）；OTel agent 对 Reactor Netty 等有自动埋点 | ThreadLocal 快照模式在响应式里根本不适用，必须走显式 Context 传递 |
| @Async / Spring 异步 | TaskDecorator 搬运 MDC 与 Context | 见 threadlocal 专题 9.2 的 Spring 上下文清单 |
| MQ 消费线程 | 不是「搬运线程上下文」，而是**从消息里 extract 远程上下文**（4.2） | 消费线程与生产线程可能隔了几天，ThreadLocal 方案无意义 |

**Dapper 的原始做法**（论文 §2.2）值得对照：Google 的公共控制流库在构造回调时就「store the trace context of their creator」，回调被调度到任何线程执行时再关联回去——**框架级统一解决，而不是让每个开发者自己 wrap**。这正是「低侵入」目标在异步场景的体现：今天 OTel agent 对 executor 的自动增强是同一思路。

**追问：为什么 InheritableThreadLocal 救不了线程池？** 期望答案：ITL 只在**线程创建时**拷贝父线程的值，池线程创建后反复复用、与提交线程无创建关系，继承语义完全错位（完整反例见 threadlocal 专题 6.3）。追踪上下文要的是「任务粒度」传递，不是「线程粒度」继承。

### 3.3 ScopedValue 一句话

JDK 21 的 ScopedValue 仍是 preview（JEP 446），**JDK 25 才转正（JEP 506）**：不可变绑定、作用域结束自动解绑、StructuredTaskScope 内零拷贝共享继承，对百万虚拟线程的上下文传递比 ThreadLocal 副本语义更省内存——但 ForkJoinPool 不继承它，且 JDK 25 之前生产不可用，完整版本链与边界见 [../backend/java/concurrency/threadlocal.md](../backend/java/concurrency/threadlocal.md) 第 8 节。追踪框架（OTel/SkyWalking）当前仍以 ThreadLocal 为默认存储，ScopedValue 适配属于演进方向而非现状。

---

## 4. 跨进程传播：HTTP、RPC、MQ 与 W3C Trace Context

### 4.1 inject/extract：传播的通用骨架

**结论**：跨进程传播 = **发送侧 inject（把上下文序列化进载体）+ 接收侧 extract（从载体反序列化并作为新 span 的父上下文）**。OTel Context Propagation 概念文档原文：「On the side of the sender, the context is injected into the carrier … On the receiving side, the context is extracted from the carrier.」载体（carrier）可以是 HTTP header、RPC attachment、MQ message property——**骨架相同，载体不同**。

```mermaid
sequenceDiagram
    participant A as 服务 A（CLIENT span）
    participant N as 网络 / MQ
    participant B as 服务 B（SERVER/CONSUMER span）
    A->>A: 创建 CLIENT span，makeCurrent
    A->>N: inject：traceId + A 的 spanId + 采样标志<br/>写入 header / attachment / message property
    N->>B: 请求 / 消息到达
    B->>B: extract：还原远程 SpanContext
    B->>B: 创建新 span：同 traceId，parentSpanId = A 的 spanId
    B-->>A: 响应（同步 RPC 才有）
```

关键认知：**传播的是 SpanContext（traceId、spanId、flags、tracestate），不是 span 本身**。span 数据走独立的上报通道（7），绝不捎带在业务响应里——这就是 Dapper 的 out-of-band 原则（2.4）。

### 4.2 三种载体：HTTP header / RPC attachment / MQ property

**① HTTP**：上下文放请求头，标准格式是 W3C `traceparent`（4.3）。网关/代理必须透传这些头——nginx 默认会转发请求头，但自定义 header 白名单、header 重写、跨域 CORS 配置都可能把它剥掉（断链排查见 8.2）。

**② RPC**：以 Dubbo 为例，上下文放 `RpcContext` 的 attachment 随调用透传（Dubbo 的 attachment 机制与服务治理见 [rpc-and-service-governance.md](rpc-and-service-governance.md)）；OTel agent 对 Dubbo 有自动埋点（以 supported-libraries 清单为准），自动完成 consumer 侧 inject、provider 侧 extract。gRPC 则用 Metadata。

**③ MQ**：生产者把上下文 inject 进**消息属性**，消费者 extract 后创建 CONSUMER span。以 Kafka 为例（Kafka 的发送/消费模型见 [../kafka/summary.md](../kafka/summary.md)，此处只写追踪相关部分）：

```java
// 生产者：inject 进 ProducerRecord.headers()（Kafka 消息头随消息持久化、随消费传递）
ProducerRecord<String, String> record = new ProducerRecord<>("order-created", orderId, payload);
openTelemetry.getPropagators().getTextMapPropagator().inject(
    Context.current(), record.headers(),
    (headers, key, value) -> headers.add(key, value.getBytes(StandardCharsets.UTF_8)));
producer.send(record);

// 消费者：extract 出远程上下文，作为 CONSUMER span 的父
Context remote = openTelemetry.getPropagators().getTextMapPropagator().extract(
    Context.current(), record.headers(), new TextMapGetter<Headers>() {
        public Iterable<String> keys(Headers headers) { /* 遍历 header key */ }
        public String get(Headers headers, String key) { /* 取最后一个同名 header，UTF-8 解码 */ }
    });
Span span = tracer.spanBuilder("order-created process")
    .setSpanKind(SpanKind.CONSUMER)
    .setParent(remote)          // 父 = 生产者的 PRODUCER span（远程）
    .startSpan();
```

（实际项目直接用 OTel 的 kafka-clients 自动埋点即可，手写仅用于理解机制与自定义消息协议。）

MQ 追踪的三个特有边界：

| 边界 | 说明 |
| --- | --- |
| 时间上解耦 | CONSUMER span 可能在 PRODUCER span 结束数秒乃至数天后才开始；「在途/排队时间」= 消费开始 − 发送结束，SkyWalking 用 sw8-x 头的发送时间戳自动算出 `transmission.latency`  tag |
| 一对多因果 | 一条消息被多个消费组消费：每个消费者是 producer span 的**不同子 span**（Zipkin 文档：「messaging spans never share a span ID」）；批量消费 N 条消息聚合成一个处理单元时用 **span links** 关联 N 个 producer |
| 上下文随消息持久化 | header 写进消息体，重放/死信/跨集群镜像都会带着旧 traceId——重放产生的消费 span 仍挂在原 trace 上，排查时注意时间线 |

**追问：MQ 消费者为什么不能直接复用生产者的 spanId？** 期望答案：spanId 标识「一次工作单元」，发送与消费是两个独立工作单元（可能不同进程、不同时间），必须各记各的 span，用 parentSpanId（或 link）表达因果；共享 spanId 会把两端时间戳混进一个 span，时钟偏差与耗时分解全乱。

### 4.3 W3C Trace Context：traceparent 与 tracestate

**结论**：W3C Trace Context（**Recommendation，2021-11-23**）定义了跨厂商互通的传播格式：`traceparent`（必选，统一身份）+ `tracestate`（可选，厂商私有数据）。OTel 的默认 propagator 就是它（官方文档：「The default propagator uses the headers specified by the W3C TraceContext specification」）。

**为什么需要标准**？规范 §2.1 列的问题就是答案：不同厂商的 trace 没有共享 ID 无法关联（「Traces that are collected by different tracing vendors cannot be correlated as there is no shared unique identifier」）、跨厂商边界无法传播、中间件会丢掉厂商私有元数据。现实场景：前端用厂商 A 的 RUM SDK、网关用厂商 B、后端用 OTel + SkyWalking——没有统一格式，链路在每一处厂商边界断掉。规范的合规底线是「**至少透传 traceparent/tracestate 保证链路不断**（forwarding a trace），参与追踪时才修改它们」。

**traceparent 格式**（规范 ABNF，version 00）：

```text
traceparent: 00-a0892f3577b34da6a3ce929d0e0e4736-f03067aa0ba902b7-01
             ─┬ ────────────────┬──────────────── ───────┬──────── ─┬
           version          trace-id                parent-id    trace-flags
           2 hex            32 hex（16 字节）        16 hex（8 字节） 2 hex（8 位）
```

| 段 | 长度 | 约束（规范原文要点） |
| --- | --- | --- |
| version | 2 个小写 hex | 当前固定 `00`；`ff` 非法；更高版本按「前 55 字符解析、未知字段不假设」的规则兼容 |
| trace-id | 32 个小写 hex | **全零非法**；非法则整个 traceparent 必须被忽略（重启新 trace） |
| parent-id | 16 个小写 hex | 即父 spanId；**全零非法**；非小写 hex 同样忽略 |
| trace-flags | 2 个小写 hex | 8 位位域，**目前只定义 bit0 = sampled**（`01` 采样、`00` 不采样）；其余位保留必须置 0 |

两个容易答错的细节：

1. **flags 要按位掩码判断**，不能字符串等于 `01`：规范原文举例「a flag `00000001` could be encoded as `01` in hex, or `09` in hex if present with the flag `00001000`」——`09` 同样表示 sampled；
2. **parent-id 是「父 span 的 id」而不是「本 span 的 id」**：接收方 extract 后创建的新 span 有自己的新 spanId，traceparent 里带的是上游的 spanId。

**tracestate**：厂商私有 key=value 列表（逗号分隔），规范约束：最多 **32 个条目**；value ≤256 个可打印 ASCII（不含逗号与等号）；同一 key 只允许一条（重入时覆盖）；中间件应至少透传 512 字符，超长时**整条截断**（优先删 >128 字符的条目）。它的用途是让厂商在统一身份之外携带自己的路由/采样信息，且「traceparent 解析失败则不得解析 tracestate」。

**与另外两种格式对照**（选型与排查都要认得）：

| 格式 | 载体 | 身份字段 | 采样表达 | 出处 |
| --- | --- | --- | --- | --- |
| W3C traceparent | 单 header | 128 位 traceId + 64 位 parent-id | flags bit0 | W3C Recommendation |
| B3（Zipkin） | `X-B3-TraceId`/`X-B3-SpanId`/`X-B3-ParentSpanId`/`X-B3-Sampled`/`X-B3-Flags` 多 header（也有单 header 变体） | 64 或 128 位 traceId + 64 位 spanId | Sampled=1/0；Flags=1 强制采样（debug） | openzipkin/b3-propagation |
| sw8（SkyWalking） | 单 header，8 段 `-` 分隔，字符串段 BASE64 | traceId + **segmentId** + 整数 spanId（从 0 起） | 第 1 段 sample=0/1 | SkyWalking Cross Process Propagation Headers v3 |

sw8 的 8 段：`sample-traceId-parentSegmentId-parentSpanId-parentService-parentInstance-parentEndpoint-targetAddress`。它比 traceparent 多带了服务/实例/端点/目标地址——官方解释这是 APM 定位使然：「The reason behind their complexity is for better analysis performance of the OAP」（上游身份随请求直达，OAP 不必等上游 span 上报就能建拓扑）。另有 `sw8-x`（tracing mode、MQ 发送时间戳）与 `sw8-correlation`（业务自定义透传）两个扩展头。**安全注意**：SkyWalking 官方 Security Notice 明确要求对来自不可信区域的 sw8/sw8-x/sw8-correlation 头做校验或直接剥除——这些字段会被渲染进 UI，攻击者可注入脚本（XSS 甚至 RCE）。W3C 规范同样规定 traceparent/tracestate **MUST NOT** 携带任何 PII 或敏感信息。

### 4.4 baggage：随链路透传的业务上下文，与它的风险

**结论**：W3C Baggage（OTel 的另一个官方 propagator）允许把**任意业务 key-value**（如租户 ID、灰度标签、压测标记）随调用链全程透传，与 trace 上下文共用 inject/extract 骨架。它和 tracestate 的区别：tracestate 是**厂商追踪元数据**，baggage 是**业务数据**。

**边界/代价**（OTel 官方文档的安全警告原文）：「avoid putting sensitive information (like user credentials, API keys, or PII) in baggage, as it might be logged or sent to untrusted downstream services」。三条军规：

1. **不放敏感信息**：baggage 会到达链路上每一个下游（包括第三方），且常被顺手打进日志；
2. **控制体积**：baggage 每个请求都带、**不受采样控制**——采样只决定 span 是否上报，header 照样全量传播，塞大对象等于给每个请求加固定税；
3. **出口剥除**：调用外部不可信服务前清掉内部 baggage（OTel 文档同样提醒出站 context 可能泄露内部架构）。

**追问：baggage 能替代 RPC 显式传参吗？** 期望答案：不能。baggage 是横切环境信息（租户、灰度）的隐式通道，业务输入仍应显式传参——隐式全局状态撒进每个方法的可读性与可测试性代价，见 threadlocal 专题 9.3 的同一判断。

---

## 5. OpenTelemetry：标准，不是后端

### 5.1 三层架构：API / SDK / Collector

**结论**：OTel 是**规范 + 各语言 API/SDK + 采集工具**的集合，**不提供存储与查询 UI**——官方组件文档把可视化明确指向外部后端（「To visualize your telemetry, export it to a backend such as Jaeger, Zipkin, Prometheus, or a vendor-specific backend」）。面试说「OTel 是一个追踪系统」是不准确的，说「OTel 是遥测数据的标准与采集层，后端可插拔」才对。

```mermaid
flowchart LR
    subgraph APP["应用进程"]
        BIZ["业务代码 / 埋点库"] -->|"依赖"| API["OTel API<br/>数据类型与操作定义<br/>（无 SDK 时为 no-op）"]
        API --> SDK["OTel SDK<br/>采样 Sampler<br/>处理 SpanProcessor<br/>导出 Exporter"]
        AGENT["Java agent<br/>字节码增强"] -.->|"自动调用"| API
    end
    SDK -->|"OTLP"| COL["OTel Collector<br/>receivers → processors → exporters<br/>（厂商无关代理）"]
    COL --> J["Jaeger"]
    COL --> Z["Zipkin"]
    COL --> SW["SkyWalking OAP"]
    COL --> V["厂商后端 / Tempo …"]
```

三层职责（官方组件文档原文）：

| 层 | 职责 | 关键设计 |
| --- | --- | --- |
| API | 「Defines data types and operations for generating and correlating tracing, metrics, and logging data」 | 库作者只依赖 API；没有 SDK 时是 no-op，**埋点代码不绑架运行时** |
| SDK | 「Defines requirements for a language-specific implementation of the API. Configuration, data processing, and exporting concepts are also defined here」 | 采样、批处理、导出都在这里；应用所有者配置 |
| Collector | 「a vendor-agnostic proxy that can receive, process, and export telemetry data」 | 多格式接收（OTLP/Jaeger/Prometheus…）、处理过滤（含尾采样）、多后端导出；官方最佳实践是生产环境经 Collector 中转 |

**边界/代价**：API/SDK 分离让「埋点」与「实现」解耦，但多了一层抽象与版本兼容问题（API 1.x stable，部分能力仍在 incubator/Development）；Collector 是可选组件而非必须——小系统可以 SDK 直连后端，代价是采样/脱敏/路由逻辑散落在每个应用里，改一次要发版 N 个服务。

### 5.2 OTLP：统一上报协议

**结论**：OTLP（OpenTelemetry Protocol，规范 1.11.1，traces/metrics/logs 三信号 **Stable**）是 OTel 的原生上报协议：**Protobuf 编码、请求/响应式（Export）**，两种传输：

| 传输 | 默认端口 | 要点 |
| --- | --- | --- |
| OTLP/gRPC | **4317** | unary Export 请求，可并发提高吞吐；按 gRPC 状态码决定重试（UNAVAILABLE 可重试，INVALID_ARGUMENT 不可） |
| OTLP/HTTP | **4318** | POST `/v1/traces`、`/v1/metrics`、`/v1/logs`；binary（application/x-protobuf）或 JSON；429/502/503/504 可重试 |

规范建议请求体上限 64MiB；两种传输共用同一套 Protobuf schema。**版本注**：opentelemetry-java 通用默认协议是 grpc，但 **Java agent 2.x 与 Spring Boot starter 默认 http/protobuf**（官方配置文档脚注），所以 agent 默认 endpoint 是 `http://localhost:4318`——排查「agent 起了但 Collector 没收到」时先核对端口与协议是否对齐。

### 5.3 Java agent：字节码增强与手动 span

**结论**：OTel Java agent 是「低侵入」目标的当代实现：一个 `-javaagent` JAR 挂到任何 **Java 8+** 应用上，「dynamically injects bytecode to capture telemetry from a number of popular libraries and frameworks」（仓库 README 原文），业务代码零改动。

**机制（源码锚点，已对照 opentelemetry-java-instrumentation main 分支核实）**：入口 `AgentInstaller#installBytebuddyAgent` 构建 **ByteBuddy** 的 `net.bytebuddy.agent.builder.AgentBuilder`（`new AgentBuilder.Default(byteBuddy)`，RETRANSFORMATION 策略、忽略规则 trie），最终 `AgentBuilder#installOn(Instrumentation)` 注册 ClassFileTransformer；各框架的 Advice 拦截逻辑由 instrumentation 模块经 `AgentExtension#extend(agentBuilder, …)` 挂载。类加载/重转换时命中 type matcher 的类被织入「方法前后创建/结束 span、inject/extract 上下文」的代码——与 Spring AOP 的运行时代理不同，这是**直接改字节码**，没有代理边界（对比见 [../backend/java/spring/ioc-and-aop.md](../backend/java/spring/ioc-and-aop.md) 7.4 的 AspectJ 织入）。

启动与配置（配置项已对照官方 Java configuration 文档核实；`OTEL_*` 环境变量与 `otel.*` 系统属性等价，**同时存在时系统属性优先**）：

```bash
java -javaagent:opentelemetry-javaagent.jar \
  -Dotel.service.name=order-service \
  -Dotel.traces.sampler=parentbased_traceidratio \
  -Dotel.traces.sampler.arg=0.01 \
  -Dotel.exporter.otlp.endpoint=http://otel-collector:4318 \
  -jar order-service.jar
```

自动埋点覆盖框架边界（HTTP 入口/出口、DB、MQ、executor），**业务内部的关键方法**用手动 span 补充（API 已对照官方 Java API 文档核实）：

```java
// agent 在场时复用全局实例；纯 SDK 场景用 AutoConfiguredOpenTelemetrySdk.initialize()
OpenTelemetry otel = GlobalOpenTelemetry.get();
Tracer tracer = otel.getTracerProvider().tracerBuilder("com.example.order").build();

Span span = tracer.spanBuilder("riskCheck")
    .setSpanKind(SpanKind.INTERNAL)
    .setAttribute("risk.rule_set", "v3")     // 创建时设置的属性对采样器可见
    .startSpan();
try (Scope scope = span.makeCurrent()) {
    return doRiskCheck(order);
} catch (Exception e) {
    span.recordException(e);                 // 语法糖：特定形状的 span event
    span.setStatus(StatusCode.ERROR);
    throw e;
} finally {
    span.end();                              // 必须 end，否则 span 永远不上报
}
```

agent 还提供 `@WithSpan` 注解（官方 annotations 文档）把任意方法变成 span，以及 logger MDC 自动注入（`docs/logger-mdc-instrumentation.md`，见 8.1）。

**边界/代价**：agent 增强有启动期开销（类重转换）与运行期拦截开销；`-Dotel.javaagent.debug=true` 的排障日志「extremely verbose … negatively impacts the performance」（README 原文警告），生产禁开；框架版本不在 supported-libraries 矩阵内时埋点静默缺失（muzzle 机制做版本兼容检查），升级框架后要回归验证链路完整性。

### 5.4 语义约定：从 http.method 到 http.request.method

**结论**：Semantic Conventions（semconv）规定「什么属性叫什么名、什么场景必填」，让不同语言/框架产生的 span 在后端可比较。HTTP 约定已 **Stable**，关键属性（官方 http-spans 文档）：

| 属性 | 要求级别（SERVER span） | 说明 |
| --- | --- | --- |
| `http.request.method` | Required | 未知方法置 `_OTHER` |
| `url.path` / `url.scheme` | Required | path 与 scheme 分离 |
| `http.response.status_code` | Conditionally Required | 有响应才填 |
| `http.route` | Conditionally Required | **匹配到的路由模板**，必须低基数（`/users/:id`），框架不支持时不得填 |

**新旧命名演进**（版本差异高频点）：旧实验性约定（v1.20.0 及以前）用 `http.method`、`http.status_code` 等名字；稳定化后改为 `http.request.method`、`http.response.status_code` 等。官方给出的迁移开关是环境变量 **`OTEL_SEMCONV_STABILITY_OPT_IN`**：`http` = 只发新约定，`http/dup` = 新旧双发（平滑过渡，优先级更高），默认继续发旧约定。升级 OTel agent/SDK 后后端查询语句、告警规则里的属性名要同步迁移，否则「数据还在、图表空了」。

**span 命名与基数纪律**：HTTP span 名应为 `{method} {target}`（server 的 target 取 `http.route`），规范明确 **「Instrumentation MUST NOT default to using URI path as a target」**——把 `/users/12345` 这种原始 path 当 span 名或属性，会让时间序列基数爆炸（每个用户一个序列），这是追踪/指标系统最经典的自毁方式。同理，自定义属性不要把 userId、订单号塞进**用于聚合的维度**；它们适合放 span attribute/event 供单条检索，不适合做 metric label。

### 5.5 与 SkyWalking / Zipkin / Jaeger 对照

**结论**：OTel 与它们**不是同层竞争**——OTel 是标准与采集层，Zipkin/Jaeger 是「追踪后端」，SkyWalking 是「APM 全家桶」。OTel 数据可以导出到三者（SkyWalking OAP 通过 `receiver-otel` 的 `otlp-traces` handler 接收 OTLP traces，**先转成 Zipkin trace 格式**再走 Zipkin 查询/Lens UI——官方 otlp-trace 文档原文：「SkyWalking can receive traces from Traces in OTLP format and convert them to Zipkin Trace format eventually」，需同时启用 zipkin receiver 与 query）。

| 维度 | OpenTelemetry | SkyWalking 9.x/10.x | Zipkin | Jaeger |
| --- | --- | --- | --- | --- |
| 定位 | 标准 + API/SDK + Collector，**无存储无 UI** | APM：agent + OAP 分析 + UI + 告警 + 拓扑 | 轻量追踪后端（Twitter 开源） | 追踪后端（Uber 开源，CNCF） |
| 数据模型 | span 树 + kind + links | **segment**（进程内一次请求的 span 包）+ Entry/Exit/Local + reference | span + cs/cr/ss/sr annotation | OTel 兼容模型（原生支持 OTLP） |
| 传播格式 | W3C traceparent/tracestate（默认）、B3 等可配 | **sw8**（8 段 BASE64）+ sw8-x/sw8-correlation；兼容接收 Zipkin 格式 | B3（X-B3-*） | W3C / B3 / Jaeger 头 |
| 上报协议 | **OTLP**（gRPC 4317 / HTTP 4318） | gRPC 客户端流式 / HTTP（`POST /v3/segment`） | HTTP/Thrift/Kafka 等 | OTLP/gRPC、Thrift |
| 存储 | 无（交给后端） | Elasticsearch / BanyanDB（自研）/ MySQL 等（以官方 storage 文档为准） | 内存 / MySQL / Cassandra / Elasticsearch（以官方文档为准） | 内存 / Cassandra / Elasticsearch / OpenSearch / Badger（以官方 storage 文档为准） |
| 采样 | SDK 头采样 + Collector 尾采样 | agent 采样率 + OAP 侧策略 | 边缘采样（B3 sampled 位） | SDK/Collector 采样、远程采样配置 |
| 生态 | 语言覆盖最广、厂商中立 | Java agent 插件生态强、中文社区活跃、开箱即用 | 简单、教学与中小规模常用 | 云原生集成好、自适应采样 |

**选型判断**（资深层）：

- **新建多语言系统**：埋点层直接 OTel（agent/SDK），后端按需选 Jaeger/Tempo/厂商；避免被单一 APM 的私有协议锁死——这正是 W3C 标准与 OTLP 的价值。
- **Java 为主、要开箱即用的 APM**（拓扑、告警、JVM 监控一体）：SkyWalking 仍是最省心的选择；它的 sw8 私有协议换来 OAP 分析性能，代价是跨厂商互通要额外配置。
- **两者混用**：OTel agent 采集 + OTLP 导出到 SkyWalking OAP 是官方支持的路径（注意上文「转 Zipkin 格式」的语义损失与查询入口差异）；反过来 SkyWalking agent 的数据进 OTel 生态则没有对等原生通道。**传播格式统一成 W3C 是混用时的第一纪律**。

---

## 6. 采样：头采样 vs 尾采样

### 6.1 为什么必须采样：一笔成本账

**结论**：全量追踪的成本在高吞吐系统里不可接受，而**低采样率并不损失代表性**——Dapper 论文 §4.5 的经验：「If a notable execution pattern surfaces once in such systems, it will surface thousands of times」，高流量服务采 1/1024 仍足够分析；OTel 采样文档同样给出「1% or lower to very accurately represent the other 99%」的口径。

Dapper 在 Web search 集群上的实测（论文 Table 2，非自适应采样；实验误差：延迟 2.5%、吞吐 0.15%）：

| 采样率 | 平均延迟变化 | 平均吞吐变化 |
| --- | --- | --- |
| 1/1（全采） | **+16.3%** | −1.48% |
| 1/4 | +6.38% | −0.30% |
| 1/16 | +2.12% | −0.08% |
| 1/1024 | −0.20% | −0.06% |

**1/16 以下的延迟/吞吐惩罚全部落在实验误差内**——这是「采样是低开销目标的必要条件」最硬的证据。

存储成本估算示例（量级账，面试可直接用）：

```text
10,000 QPS × 每请求 20 span × 每 span 约 500 B（Dapper 实测均值 426 B）
≈ 100 MB/s ≈ 8.6 TB/天（全采，未计索引与副本）
采样 1%  → ≈ 86 GB/天；再叠加索引放大与多副本，仍是数量级差异
```

### 6.2 头采样：ParentBased + TraceIdRatioBased

**结论**：头采样（head-based）在**链路入口、span 创建时**做决策，之后整条链路跟随同一个决策。OTel 规范原文：「A decision to sample or drop a span or trace is not made by inspecting the trace as a whole」——它看不到未来，所以**无法保证错误链路被采到**。

OTel SDK 的采样器体系（规范 trace/sdk 已核实）：

| Sampler | 行为 |
| --- | --- |
| AlwaysOn / AlwaysOff | 恒 RECORD_AND_SAMPLE / 恒 DROP |
| TraceIdRatioBased(ratio) | 对 traceId 做**确定性哈希**按比例采样；忽略父 sampled 标志 |
| **ParentBased(root)** | 装饰器：root span 委托 root 采样器；有父则按「远程/本地 × 父采样/未采样」四路委托（默认远程父已采样→AlwaysOn、未采样→AlwaysOff，本地同理） |
| JaegerRemoteSampler | 从后端周期性拉取采样配置（远程动态调参） |

**限速型（rate limiting）采样同样属于头采样**：按单位时间固定条数决策（或由 Jaeger remote 等远程配置下发目标速率/概率），决策同样发生在入口、不依赖整条 trace——与概率采样同属「头采样」大类，只是参数从「比例」换成「速率」（自适应采样的目标速率口径见 6.4）。

**默认采样器是 `ParentBased(root=AlwaysOn)`**（规范原文），即默认全采——生产必须显式配置。Java 侧配置（官方 configuration 文档已核实）：`otel.traces.sampler=parentbased_traceidratio` + `otel.traces.sampler.arg=0.01`。

三个机制要点：

1. **确定性**：规范要求「A trace identified by a given TraceId is sampled or not independent of language, time」，且低比例采样器采到的 trace 集合必须是高比例者的子集（单调性）——这保证**同一 trace 在任何服务、任何语言 SDK 里决策一致**，链路不会采一半丢一半。Dapper 的收集端二次采样同理：对 traceId 哈希到 [0,1]，整条 trace 同采同弃（论文 §4.6）。
2. **决策三态**：`DROP`（不记录不导出）/ `RECORD_ONLY`（记录、span processor 可见，但**不置 sampled 标志、不导出**）/ `RECORD_AND_SAMPLE`（记录且导出）。RECORD_ONLY 是「本地留痕供 processor 加工、但不传播采样标志」的中间态。
3. **决策时机**：SDK 创建 span 的顺序是「定 traceId → 调 ShouldSample → 生成 spanId → 按决策建 span」；sampled 标志随 SpanContext 传播给子 span，下游默认尊重上游决策（Zipkin 文档原文：「Downstream services must honour the sampling decision of the upstream system」）。

**边界（规范自己写的 WARNING）**：TraceIdRatioBased 的**精确哈希算法从未跨 SDK 标准化**，不同语言/版本对同一 traceId 可能算出不同结果，规范建议**只在 root span 上使用**（配合 ParentBased）；新一代 ProbabilitySampler（Development 状态，基于 W3C Trace Context Level 2 的 56 位随机性）正在取代它，规范要求旧采样器行为至少保留到 2027-01-01。面试答「TraceIdRatioBased 跨语言绝对一致」要加这个限定。

### 6.3 尾采样：Collector 按结果决定

**结论**：尾采样（tail-based）把决策推迟到**整条（或大部分）span 到齐之后**，在 Collector 侧按结果筛选——错误全采、慢请求全采、正常流量按比例采。OTel 文档原文：「Tail sampling is where the decision to sample a trace takes place by considering all or most of the spans within the trace」，典型策略「Always sampling traces that contain an error」「Sampling traces based on overall latency」。

Collector `tail_sampling` processor 的配置骨架（schema 以官方 tailsamplingprocessor README 为准，数值为示例）：

```yaml
processors:
  tail_sampling:
    decision_wait: 10s        # 等一条 trace 的 span 到齐的窗口
    num_traces: 100000        # 内存中缓冲的 trace 数上限
    policies:
      - name: errors-always
        type: status_code
        status_code: { status_codes: [ERROR] }
      - name: slow-always
        type: latency
        latency: { threshold_ms: 1000 }
      - name: baseline-1pct
        type: probabilistic
        probabilistic: { sampling_percentage: 1 }
```

**代价（OTel 采样文档原文归纳，三条都要能答）**：

| 代价 | 机制 |
| --- | --- |
| 内存与状态 | 决策前必须**缓冲整条 trace 的所有 span**（decision_wait 窗口 × 全量流量），是有状态组件，「Depending on traffic patterns, this can require dozens or even hundreds of compute nodes」 |
| 延迟 | trace 要等窗口期满才可见；窗口内到达不全的 span 会被误判 |
| 路由约束 | 同一 trace 的 span 必须落到**同一个 Collector 实例**才能聚齐——多实例部署需按 traceID 做亲和路由（loadbalancing exporter，见官方 README）；扛不住时还要「fall back」到更便宜的采样 |

**边界**：尾采样不是「更高级的头采样」，而是把成本从「存储」搬到了「Collector 内存 + 运维复杂度」；策略要随系统演进持续维护（「not always a 'set and forget' kind of thing」）。另外它容易形成厂商锁定——最强的尾采样能力常在商业后端里。

### 6.4 选型与组合；自适应采样一句话

| 维度 | 头采样 | 尾采样 |
| --- | --- | --- |
| 决策位置 | 入口 SDK，span 创建时 | Collector，trace 完成后 |
| 决策依据 | traceId + 比例（看不到内容） | 错误/延迟/属性等全链路特征 |
| 错误链路 | **可能丢**（采样率 1% 时错误也只剩 1%） | 可全采 |
| 应用侧开销 | 最低（未采样的 span 不记录） | 应用侧仍需全量记录并上报，开销在 Collector |
| 实现复杂度 | 一个配置项 | 有状态集群 + 亲和路由 + 策略维护 |
| 适用 | 高吞吐、流量同质、预算敏感 | 错误/慢请求必须可见、流量中等 |

**组合策略**（OTel 文档明确支持）：超高流量服务先头采样粗筛（如 10%），Collector 再尾采样精选（错误/慢全留 + 基线 1%）——两级漏斗把内存压力降一个数量级。另有「未采样数据路由到低成本存储」的折中（文档原文：route unsampled data to low-cost storage systems）。

**自适应采样一句话**：Dapper §4.4 的方案是把参数从「统一采样概率」换成「**单位时间期望采到的 trace 数**」——低流量服务自动升采样率、高流量自动降，且实际采样概率随 trace 记录以便分析时还原真实频率；JaegerRemoteSampler 的远程配置下发是同一思想的现代形态。

**追问：采样率 1%，线上一个偶发错误为什么查不到 trace？** 期望答案：头采样在入口就决定了这条 trace 不采，错误发生时 span 根本没记录（DROP 态连 event 都不留）；解法是尾采样错误全采、或对该接口单独提高采样率、或用 debug 标志强制采样（B3 Flags=1 / OTel 调试请求），而不是事后抱怨采样。

---

## 7. 性能开销与上报：追踪不能成为故障源

### 7.1 开销在哪：Dapper 的实测账

**结论**：追踪开销分三段——**生成**（span/annotation 创建）、**缓冲与写盘**、**收集上报**；其中生成在业务线程上，是最敏感的一段。Dapper 论文 §4 的实测（2.2GHz x86）：

| 操作 | 开销 |
| --- | --- |
| root span 创建 + 销毁 | 平均 204 ns（含分配全局 traceId） |
| 非 root span 创建 + 销毁 | 平均 176 ns |
| 未采样 span 上加 annotation | ~9 ns（一次 thread-local 查找） |
| 已采样 span 上加字符串 annotation | ~40 ns |
| 收集 daemon CPU | 单核的 **<0.3%**（且调度优先级压到最低） |
| 网络占用 | 每 span 平均 426 B，占生产网络流量 **<0.01%** |

两个设计细节值得注意：**未采样时 annotation 几乎免费**（9ns）——采样决策前置让业务代码可以放心埋点；**写盘是最贵操作但异步合并**（「each disk write coalesces multiple log file write operations and executes asynchronously」），业务线程不等待 IO。

当代 agent 的额外开销：字节码拦截的方法前后逻辑、上下文 inject/extract 的 header 编解码、span 对象分配带来的 GC 压力。量级结论与 Dapper 一致：**正常配置下对 RT 的影响应在个位数百分比以内**（Dapper 全采 +16.3% 是上界警示，1/16 采样即落入误差）；若压测发现追踪开启后 RT 显著恶化，先查采样率、span 数量（是否埋了热点循环）、队列是否阻塞，而不是直接归咎「追踪就是慢」。

### 7.2 缓冲与异步上报：SkyWalking DataCarrier 走读

**结论**：span 生成与网络上报之间必须隔一个**有界缓冲 + 独立消费线程**，业务线程只做入队。SkyWalking Java agent 的实现（源码锚点已对照 skywalking-java main 分支核实）：

```mermaid
flowchart LR
    BT["业务线程<br/>TracingContext  finish"] -->|"afterFinished(TraceSegment)<br/>carrier.produce(segment)"| Q["DataCarrier<br/>多 channel × Buffer 环形队列<br/>（Object[] + AtomicRangeInteger）"]
    Q -->|"consume(List<TraceSegment>)<br/>独立消费线程批量拉取"| G["gRPC 客户端流式上报<br/>TraceSegmentReportServiceGrpc#collect"]
    G --> OAP["SkyWalking OAP"]
```

源码要点：

- `Buffer` 是**自实现环形队列**（源码注释「Self implementation ring queue」）：`Object[] buffer` + `AtomicRangeInteger` 循环索引，**不是** ArrayBlockingQueue，也没有 Disruptor——「SkyWalking 用 Disruptor 做 span 缓冲」是流传甚广的误传，当前实现就是数组环形队列（历史版本曾有不同实现，以源码为准）；
- `TraceSegmentServiceClient#boot` 创建 `new DataCarrier<>(CHANNEL_SIZE, BUFFER_SIZE, BufferStrategy.IF_POSSIBLE)` 并 `carrier.consume(this, 1)`；
- 生产入口是 `TracingContextListener#afterFinished` 回调：`carrier.produce(traceSegment)` 返回 false（队列满）时**只打一条 debug 日志**（「One trace segment has been abandoned, cause by buffer is full.」），业务无感；
- 消费侧 `consume(List<TraceSegment>)` 批量转 `SegmentObject`，经 gRPC **客户端流式** `collect` 上报（proto 定义 `rpc collect (stream SegmentObject) returns (Commands)`，请求侧流式、响应侧单条，不是双向流）；channel 未连接时丢弃并累加 `segmentAbandonedCounter`（注意：这个计数是**连接断开**的丢弃，不是队列满的丢弃——队列满只有 debug 日志，排查时别找错指标）。

OTel Java SDK 的对应物是 **BatchSpanProcessor**：span end 后入队，独立线程按批导出。默认值（官方 configuration 文档已核实）：队列 `otel.bsp.max.queue.size=2048`、导出间隔 `otel.bsp.schedule.delay=5000ms`、单批 `otel.bsp.max.export.batch.size=512`、导出超时 `otel.bsp.export.timeout=30000ms`。队列满时同样丢弃（SDK 记录丢弃日志），不阻塞业务线程。

### 7.3 丢弃策略：丢新、丢旧，还是阻塞

**结论**：有界队列满了怎么办，是追踪系统「自保护」的核心决策。SkyWalking `BufferStrategy` 枚举只有两个值（源码核实），但**名字和行为有出入**，值得逐个看清：

| 策略 | `Buffer#save` 的实际行为（源码） | 语义 |
| --- | --- | --- |
| `IF_POSSIBLE` | 槽位非空 → `return false`，**丢弃当前新数据** | 丢新：保已入队的旧数据 |
| `BLOCKING`（default 分支） | 槽位非空 → **直接覆盖旧值** | 丢旧：保最新数据；**当前实现并不阻塞等待**，名字是历史遗留 |

SkyWalking 追踪上报选择 **IF_POSSIBLE（丢新）**。为什么丢新比丢旧合理？追踪数据的价值随时间衰减很快，但**已入队的数据可能属于一条正在聚齐的 trace**——覆盖旧值会让同一条 trace 缺 span（断链），而丢新至少保证旧 trace 完整；且丢新对业务线程是 O(1) 返回，绝不反压。

| 策略 | 优点 | 代价 | 适用 |
| --- | --- | --- | --- |
| 丢新（IF_POSSIBLE） | 业务零阻塞；已缓冲 trace 完整 | 高峰期新 trace 缺失 | 追踪上报（SkyWalking 选择） |
| 丢旧（覆盖） | 永远留最新现场 | 旧 trace 被挖洞、断链 | 只关心最新状态的监控缓冲 |
| 阻塞等待 | 不丢数据 | **业务线程被上报速度绑架**——追踪成为故障源 | 追踪场景禁用 |

**追问：为什么追踪系统宁可丢数据也不能阻塞业务？** 期望答案：追踪是旁路观测，可用性优先级必须低于业务；阻塞意味着 Collector 抖动/网络分区会直接放大成业务 RT 飙升甚至线程池耗尽——观测系统引发被观测系统故障，是最讽刺也最常见的事故模式。Dapper 论文同样把「tracing 可以整体关闭」作为生产安全措施（§3.2）。

### 7.4 追踪系统自保护清单

1. **异步 + 有界队列 + 满则丢**（7.2/7.3），业务线程永不等待上报；
2. **采样前置**：未采样 span 不记录不导出，生成开销降到 ns 级（7.1）；
3. **agent 异常隔离**：埋点代码抛异常不得影响业务调用（OTel agent 对 instrumentation 异常有捕获与日志，框架版本不匹配时 muzzle 拒绝织入而不是带病运行）；
4. **上报失败静默降级**：gRPC/OTLP 导出失败只影响观测数据，重试有上限（OTLP 规范明确 400 类永久错误不重试）；
5. **Collector 独立部署 + 限流**：接收端过载时返回 429/503 让客户端退避，而不是拖垮自己再反压全网 agent；
6. **全局开关**：`otel.sdk.disabled=true` / SkyWalking agent 采样率调 0，事故时一键摘除观测层；
7. **span 体积纪律**：annotation 总量有上限（Dapper §2.3：「individual trace spans have a configurable upper-bound on their total annotation volume」，应用注解不能挤掉结构性数据）；别把请求体/大响应塞进 attribute。

---

## 8. 工程实践与排查

### 8.1 traceId 贯穿日志：MDC 与日志 pattern

**结论**：三支柱关联的落地点是「**每条日志都带 traceId**」：MDC（Mapped Diagnostic Context）是日志框架的线程私有上下文 Map，把 traceId 放进去、在 pattern 里引用即可。

最省事的路径：**OTel Java agent 自带 logger MDC 注入**（官方 `docs/logger-mdc-instrumentation.md`），自动向 logback/log4j2 的 MDC 写入 `trace_id`、`span_id`、`trace_flags`，业务零代码。手动埋点或自定义框架时自己维护：

```java
// 请求入口（Filter/Interceptor）或 span 创建后：
SpanContext sc = Span.current().getSpanContext();
if (sc.isValid()) {
    MDC.put("trace_id", sc.getTraceId());
    MDC.put("span_id", sc.getSpanId());
}
// 出口 finally 里 MDC.remove / MDC.clear —— 线程池复用防串号
```

```xml
<!-- logback pattern：trace_id 为空时输出空串，不影响无上下文日志 -->
<pattern>%d{HH:mm:ss.SSS} [%thread] %-5level [trace_id=%X{trace_id} span_id=%X{span_id}] %logger{36} - %msg%n</pattern>
```

**边界**：MDC 底层也是 ThreadLocal（logback 的 LogbackMDCAdapter），**跨线程一样丢**——线程池任务要么用 agent 的 executor 增强，要么 TaskDecorator/TTL 搬运 MDC（机制与现成方案见 [../backend/java/concurrency/threadlocal.md](../backend/java/concurrency/threadlocal.md) 第 7、9 节）。日志里 traceId 为空 ≠ 没有 trace：可能只是 MDC 没搬运，span 数据仍在后端。

### 8.2 断链排查清单

**结论**：断链 = 某个环节没有把上下文传下去，表现为「trace 树缺枝」或「下游自成一棵新 trace」。按载体逐项排查：

| 断点 | 典型原因 | 排查/修复 |
| --- | --- | --- |
| 跨线程 | 线程池未装饰；ITL 误用；CompletableFuture 换池 | 抓下游 span 的 parentSpanId 是否为空/新 root；统一 wrap/TTL/agent 增强（3.2） |
| 跨 MQ | 生产者没 inject；消费者没 extract；自定义序列化把 header 丢了；消息中间件不支持属性透传 | 抓消息 header 里有没有 traceparent；核对 PRODUCER/CONSUMER span 是否同 traceId（4.2） |
| 跨 HTTP | 网关/代理剥 header；CORS 白名单没放行 traceparent；异步 HTTP 客户端不在埋点清单 | 在网关出口抓包看 traceparent 是否还在；核对 supported-libraries |
| 跨 RPC | 自定义协议没留 attachment 位；泛化调用/滤镜链吞掉上下文 | 抓 attachment；对照 rpc-and-service-governance.md 的透传链路 |
| 定时任务/启动任务 | **本来就没有上游上下文**，不是 bug | 每个任务自建 root trace；跨任务关联用业务 ID（订单号）做 attribute，别指望 traceId |
| 采样不一致 | 下游忽略上游 sampled 标志、各自独立采样 | 统一 ParentBased；核对各服务 sampler 配置（6.2） |
| 格式不互通 | 上游 B3、下游只认 W3C（或反之） | propagator 配成复合（W3C + B3）；混用系统统一 W3C（5.5） |

**排查手法**：从日志拿 traceId → 后端查 trace → 看缺失 span 的**上一个已知 span** 是什么类型（CLIENT/PRODUCER/INTERNAL），断点就在它到下一个 span 之间的那次「边界穿越」上。

### 8.3 慢调用定位：span 耗时分解

**结论**：拿到慢 trace 后按「**总耗时 → 关键路径 → 单段分解**」三步走：

1. **看时间线**：span 按起止时间排布，先分清**串行累加**还是**并行扇出**——总耗时取决于关键路径（最长依赖链），不是所有 span 之和；Dapper §6.2 的长尾延迟治理正是靠关键路径分析发现「网络瞬时退化不影响吞吐但深刻影响 outlier 延迟」。
2. **分解单段 RPC**：CLIENT span 时长 ≈ 网络往返 + 服务端处理 + 两端排队；SERVER span 时长 ≈ 服务端处理。两者差值大 → 网络/连接池/服务端入口排队；SERVER 内部某个子 span 独大 → 继续下钻（DB 慢查询、缓存 miss、锁等待）。
3. **警惕「没有 span 的时间」**：父 span 时长远大于子 span 之和，说明时间花在**未埋点的本地计算、GC 停顿、线程池排队**上——排队时间尤其隐蔽：请求在 executor 队列里等待时没有任何 span 记录它（Dapper §7 的 root cause 局限），需要补队列长度 annotation 或线程池指标。

**边界**：跨主机 span 的时间戳减法混入时钟偏差（2.3），差值出现负数或离谱值先查 NTP；MQ 链路的「慢」要拆成在途/排队（transmission.latency）与消费处理两段，别把积压算到消费代码头上（积压治理见 [../kafka/summary.md](../kafka/summary.md)）。

### 8.4 traceId 生成：128 位随机 vs Snowflake

**结论**：traceId 用 **128 位随机数**（OTel SDK 默认 RandomIdGenerator，基于 ThreadLocalRandom），spanId 用 64 位随机；**不要用 Snowflake 这类有序 ID**。理由：

| 维度 | 128 位随机 | Snowflake（时间戳+机器位+序列号） |
| --- | --- | --- |
| 协调成本 | 零：本地生成，无需 workerId 分配 | 要分配/管理机器位，时钟回拨要处理 |
| 碰撞概率 | 128 位空间下可忽略（生日界远超任何系统规模） | 依赖机器位不重复 |
| 采样友好 | 低位均匀随机，TraceIdRatioBased 哈希采样分布均匀 | 高位时间戳聚集，若采样算法取位不当会周期性偏斜 |
| 信息泄露 | 无 | 可反解生成时间与机器，暴露内部拓扑 |
| 存储/索引 | 无序写入对 LSM/倒排更分散（无热点） | 有序写入集中，可能形成索引热点 |

traceId 的职责是「**概率唯一 + 不可预测 + 免协调**」，不是「有序可排序」——后者是业务 ID 的需求，两者不要混用。Snowflake 的完整机制、时钟回拨与机器位方案见 [distributed-id-generation.md](distributed-id-generation.md)。Dapper 当年用 64 位概率唯一 ID（论文 §2.1），W3C 升到 128 位是为了超大规模下的碰撞余量与采样随机性；Zipkin 兼容 64/128 位 traceId（B3 文档）。

### 8.5 「为什么我的请求查不到 trace」

按概率排序的排查清单（面试场景题的标准展开）：

1. **没被采样**：入口 traceparent flags=00，整条链路 DROP——查采样配置与该请求的 flags；偶发错误查不到是头采样的固有代价（6.4）；
2. **队列满被丢**：高峰期缓冲丢弃（SkyWalking 只有 debug 日志「One trace segment has been abandoned」；OTel BatchSpanProcessor 有丢弃日志）——查 agent 侧丢弃指标/日志与 Collector 水位；
3. **断链**：trace 存在但缺枝，你找的那段根本没挂上来（8.2）；
4. **保留期过期**：trace 存储 TTL 通常远短于日志（成本决定），查时间范围；
5. **上报通道故障**：Collector 连不上、协议/端口错配（agent 2.x 默认 http/protobuf 4318，别对着 4317 查）、服务名配错导致查错租户；
6. **查错了地方**：SkyWalking 接收的 OTLP trace 走 Zipkin 查询/Lens UI 而非原生 trace 查询（5.5）——入口不对，数据在也查不到。

---

## 9. 高频追问集

**Q1：traceId 怎么跨线程传递？**
期望答案：ThreadLocal 只绑当前线程，线程池 worker 与提交线程无创建关系，ITL 也无效。统一模式是「提交时捕获快照 → 执行前设置 → 执行后恢复」：OTel 用 `Context.current().wrap(pool/task)`，阿里 TTL 用 capture/replay/restore，agent 可自动增强 executor。响应式流脱离 ThreadLocal，要走显式 Context 传播。机制底座见 threadlocal 专题。

**Q2：MQ 消息怎么追踪？**
期望答案：生产者把 SpanContext inject 进消息属性（Kafka header / RocketMQ property），消费者 extract 后创建 CONSUMER span，父指向 PRODUCER span；两端时间解耦，在途时间单独度量（SkyWalking transmission.latency）；一对多消费各记子 span，批量聚合用 span links；上下文随消息持久化，重放会带着旧 traceId。

**Q3：头采样和尾采样怎么选？**
期望答案：头采样入口决策、开销最低、确定性传播，但看不到结果，错误链路按比例丢；尾采样 Collector 缓冲整条 trace 按错误/延迟精选，代价是有状态内存、决策延迟、traceID 亲和路由。高吞吐同质流量用头采样；错误必须可见用尾采样或「头粗筛 + 尾精选」组合；未采样数据可落低成本存储兜底。

**Q4：span 和日志什么关系？**
期望答案：span 是带因果结构（parentSpanId）与耗时语义的工作单元记录，日志是离散事件明细；span event ≈ 挂在 span 上的结构化日志。二者用 traceId 关联（MDC），分工是「trace 定位现场、日志深挖根因」；Dapper 明说追踪不替代其他工具。全量日志重建调用树等于重造追踪后端，不划算。

**Q5：OTel 和 SkyWalking 什么关系？**
期望答案：不同层。OTel 是标准 + API/SDK + Collector，无存储无 UI；SkyWalking 是 APM 全家桶（sw8 协议、segment 模型、OAP、UI）。可组合：OTel 采集 → OTLP → SkyWalking OAP（otlp-traces handler，转 Zipkin 格式查询）；混用时传播格式统一 W3C。说「OTel 替代 SkyWalking」或「两者同类竞品」都不准确。

**Q6：追踪开销怎么控制？**
期望答案：四件事——采样前置（未采样 span 不记录，annotation 降到 ~9ns）；异步有界队列批量上报（业务线程只入队，满则丢新不阻塞）；埋点收敛在公共库/agent（避免业务热点循环里手动埋 span）；Collector 独立部署限流、全局开关可摘除。证据：Dapper 实测 1/16 采样延迟惩罚落入实验误差，全采 +16.3%。

**Q7：W3C traceparent 各段含义？**
期望答案：`00-<32hex traceId>-<16hex parent-id>-<2hex flags>`：version 当前 00（ff 非法）；traceId 128 位全零非法；parent-id 是**父 span 的 id**（64 位）；flags bit0=sampled，按位掩码判断（09 也是 sampled）。非法则整个头忽略、重启新 trace。tracestate 是厂商私有 kv（≤32 条），两者都禁止携带 PII。

**Q8：traceId 为什么用 128 位随机而不是 Snowflake？**
期望答案：traceId 要免协调、概率唯一、不可预测、采样哈希分布均匀；Snowflake 的有序性带来机器位管理、时钟回拨、时间/拓扑泄露与索引热点，对追踪全是负资产。有序是业务 ID 的需求，见 distributed-id-generation 专题。

**Q9：Dapper/Zipkin 的一次 RPC 一个 span，OTel 为什么两个？**
期望答案：Dapper 的 RPC span 是 two-host span，客户端服务端共同贡献 annotation（cs/cr/ss/sr），跨主机时间戳混在一个 span 里有时钟偏差问题；OTel 拆 CLIENT/SERVER 两个 span，各自时钟独立、网络耗时近似可算，代价是 span 数翻倍与后端拼装。SkyWalking 是 Exit/Entry + reference 的类似拆分，且多一层 segment 打包。

**Q10：追踪系统自己会不会成为故障源？怎么防？**
期望答案：会——阻塞式上报、无界队列、Collector 反压、agent 异常外溢都可能把观测故障放大成业务故障。防线：异步有界队列满则丢、采样降生成开销、agent 异常隔离与版本兼容检查、导出失败静默降级、Collector 限流独立部署、全局开关一键摘除。原则一句话：**观测的可用性优先级永远低于业务**。

---

## 10. 参考资料

论文与规范：

- Dapper 论文：*Dapper, a Large-Scale Distributed Systems Tracing Infrastructure*，Google Technical Report dapper-2010-1（2010），Sigelman 等：<https://research.google/pubs/pub36356/>（PDF：<https://research.google.com/archive/papers/dapper-2010-1.pdf>）。本文引用章节：§1 设计目标、§2.1 trace/span 模型、§2.2 埋点点、§2.3 annotation、§2.5 带外收集、§4 开销实测与自适应采样、§7 局限。
- W3C Trace Context（Recommendation 2021-11-23）：<https://www.w3.org/TR/trace-context/>（traceparent ABNF、tracestate 约束、互操作问题陈述、PII 禁令）。
- W3C Baggage：<https://www.w3.org/TR/baggage/>
- B3 Propagation（Zipkin）：<https://github.com/openzipkin/b3-propagation>；Zipkin instrumenting 文档（cs/cr/ss/sr、采样纪律）：<https://zipkin.io/pages/instrumenting.html>
- OTLP 规范 1.11.1：<https://opentelemetry.io/docs/specs/otlp/>（gRPC 4317 / HTTP 4318、重试规则）

OpenTelemetry 官方文档（本文均已对照核实）：

- Traces 概念（span 字段、kind、links、status）：<https://opentelemetry.io/docs/concepts/signals/traces/>
- Context Propagation（inject/extract、默认 W3C、baggage 安全）：<https://opentelemetry.io/docs/concepts/context-propagation/>
- Sampling 概念（head/tail、代价、组合）：<https://opentelemetry.io/docs/concepts/sampling/>
- Trace SDK 规范（Sampler、ParentBased 委托表、决策三态、TraceIdRatioBased WARNING）：<https://opentelemetry.io/docs/specs/otel/trace/sdk/>
- Components（API/SDK/Collector 职责）：<https://opentelemetry.io/docs/concepts/components/>
- Java API（Context/Scope/wrap、spanBuilder）：<https://opentelemetry.io/docs/languages/java/api/>
- Java 配置（OTEL_* 映射、bsp 默认值、sampler 取值、agent 2.x 默认 http/protobuf）：<https://opentelemetry.io/docs/languages/java/configuration/>
- Java agent：<https://opentelemetry.io/docs/zero-code/java/agent/>；MDC 注入：opentelemetry-java-instrumentation `docs/logger-mdc-instrumentation.md`
- HTTP 语义约定（stable 属性、OTEL_SEMCONV_STABILITY_OPT_IN）：<https://opentelemetry.io/docs/specs/semconv/http/http-spans/>
- Collector tail_sampling processor（配置 schema 与亲和路由）：<https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/main/processor/tailsamplingprocessor>

SkyWalking 官方文档与源码（v10.4.0/v11.0.0 文档 + skywalking-java main）：

- Trace Data Protocol v3（segment、Entry/Exit/Local、reference）：<https://skywalking.apache.org/docs/main/v11.0.0/en/api/trace-data-protocol-v3/>
- sw8 传播协议 v3（8 段格式、sw8-x、transmission.latency）：<https://skywalking.apache.org/docs/main/v10.4.0/en/api/x-process-propagation-headers-v3/>
- OTLP trace 接入（otlp-traces handler、转 Zipkin 格式）：<https://skywalking.apache.org/docs/main/v10.4.0/en/setup/backend/otlp-trace>
- Security Notice（sw8 头校验）：<https://skywalking.apache.org/docs/main/v10.1.0/en/security/readme/>
- Java Plugin Development Guide（ContextManager/ContextCarrier/ContextSnapshot）：<https://github.com/apache/skywalking-java/blob/main/docs/en/setup/service-agent/java-agent/Java-Plugin-Development-Guide.md>

源码锚点汇总（版本为撰文时快照，以 `类名#方法名` 为准）：

| 锚点 | 项目 | 内容 |
| --- | --- | --- |
| `AgentInstaller#installBytebuddyAgent` / `#newAgentBuilder` | opentelemetry-java-instrumentation（main） | ByteBuddy `AgentBuilder` 构建与 `#installOn(Instrumentation)` 安装；Advice 经 `AgentExtension#extend` 挂载 |
| `Buffer#save` / `#obtain`、`BufferStrategy`（BLOCKING/IF_POSSIBLE） | skywalking-java apm-datacarrier（main） | 自实现环形队列；IF_POSSIBLE 丢新、default 分支覆盖丢旧 |
| `TraceSegmentServiceClient#boot` / `#afterFinished` / `#consume` | skywalking-java apm-agent-core（main） | DataCarrier(IF_POSSIBLE) 缓冲、gRPC 流式 `TraceSegmentReportServiceGrpc#collect` 上报、队列满 debug 日志 |
| `ContextManager#createEntrySpan` / `#createExitSpan` / `#inject`、`ContextCarrier`、`ContextSnapshot` | skywalking-java | 跨进程 carrier 与跨线程 snapshot 传播 |
| `Context#wrap` / `#makeCurrent`、`Span#current`、`BatchSpanProcessor` | opentelemetry-java（1.x） | 上下文装饰、Scope 绑定、批量异步导出（默认 2048/512/5s/30s） |

JDK 相关：JEP 446（ScopedValue Preview，JDK 21）<https://openjdk.org/jeps/446>；JEP 506（ScopedValue 转正，JDK 25）<https://openjdk.org/jeps/506>。

> 核实说明：本文的论文数字、W3C 格式约束、OTel 规范行为、SkyWalking 源码行为均已对照上述一手来源核实；对照表中标注「以官方文档为准」的存储选项、Reactor 上下文传播的具体版本要求、agent 对特定框架的埋点覆盖清单未逐条复核，引用时请以对应官方文档为准。

兄弟专题：[RPC 与服务治理](rpc-and-service-governance.md)、[分布式 ID 生成](distributed-id-generation.md)、[时钟与顺序](clocks-and-ordering.md)、[幂等与去重](idempotency-and-dedup.md)；跨主题：[ThreadLocal 与上下文传递](../backend/java/concurrency/threadlocal.md)、[Fork/Join 与 CompletableFuture](../backend/java/concurrency/forkjoin-and-completable-future.md)、[Kafka 常见面试题总结](../kafka/summary.md)。

---

## 附：一页速记

**模型**
1. trace = span 树；span = 工作单元（name、traceId、spanId、parentSpanId、起止时间、attributes/events）；无 parent 即 root。
2. Dapper/Zipkin 一次 RPC 一个 two-host span（cs/cr/ss/sr）；OTel 拆 CLIENT/SERVER 两个；SkyWalking 多一层 segment（进程内打包），Entry/Exit/Local ≈ SERVER+CONSUMER / CLIENT+PRODUCER / INTERNAL。
3. 耗时分解：总 = cr−cs，服务端 = ss−sr，sr−cs 是网络+时钟偏差；跨主机减法先怀疑时钟。

**传播**
4. 进程内靠 ThreadLocal（Context 不可变 + Scope 恢复）；线程池要「提交时捕获→执行前设置→执行后恢复」：Context.wrap / TTL / agent 增强；ITL 无效。
5. 跨进程靠 inject/extract：HTTP header、RPC attachment、MQ message property；传播的是 SpanContext 不是 span 数据（带外上报）。
6. W3C traceparent：`00-<32hex>-<16hex>-<2hex>`，全零非法、flags bit0 sampled 按掩码判断；tracestate 厂商 kv ≤32 条；两者禁 PII。sw8 八段带服务/实例/端点，是 APM 取舍。
7. MQ：PRODUCER→CONSUMER 父子（异步），在途时间单独算；批量消费用 links；上下文随消息持久化。
8. baggage 传业务横切信息，不受采样控制、每请求都带；禁敏感信息、控体积、出口剥除。

**OTel**
9. OTel = 标准 + API/SDK + Collector，无存储无 UI；OTLP protobuf，gRPC 4317 / HTTP 4318；agent 2.x 默认 http/protobuf。
10. agent = ByteBuddy AgentBuilder 字节码增强（AgentInstaller#installBytebuddyAgent → installOn）；手动 span：spanBuilder→startSpan→makeCurrent→end。
11. semconv：http.request.method（新 stable）取代 http.method（旧实验），OTEL_SEMCONV_STABILITY_OPT_IN=http/http/dup 迁移；span 名用低基数 route，禁用原始 URI path。

**采样与开销**
12. 头采样入口定（ParentBased 默认 root=AlwaysOn，生产配 parentbased_traceidratio）；确定性哈希保证整链一致；TraceIdRatioBased 算法跨 SDK 未标准化，只用于 root。
13. 尾采样 Collector 按错误/延迟精选，代价 = 缓冲内存 + 决策延迟 + traceID 亲和路由；组合 = 头粗筛 + 尾精选。
14. Dapper 实测：全采延迟 +16.3%，1/16 落入误差；span 创建 ~200ns，未采样 annotation ~9ns；1/1024 仍够分析。
15. 上报 = 有界环形队列 + 独立线程批量异步；SkyWalking IF_POSSIBLE 丢新不阻塞（BLOCKING 名不副实，实为覆盖丢旧）；OTel bsp 默认 2048/512/5s。

**排查**
16. traceId 进 MDC（agent 自动注入 trace_id/span_id），日志 pattern %X{trace_id}；MDC 跨线程同样要搬运。
17. 断链按载体查：线程池/MQ header/网关剥头/定时任务本无上游/采样不一致/B3 vs W3C。
18. 查不到 trace 六因：没采样、队列丢、断链、过保留期、通道/端口错、查询入口错（SkyWalking 的 OTLP 数据走 Zipkin 查询）。
19. traceId = 128 位随机（免协调、采样均匀、不泄露拓扑），不用 Snowflake。

**一句话**
> 追踪的本质是「上下文不丢地穿过每一个边界 + 开销不侵入业务」：前者靠 ThreadLocal 搬运与 W3C 标准传播，后者靠采样、有界缓冲与带外上报——知道链路在哪里会断、开销在哪里会炸，就知道追踪系统怎么建、怎么查、怎么保命。

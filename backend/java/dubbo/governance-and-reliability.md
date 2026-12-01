# 服务治理与可靠性：超时、重试、限流熔断、优雅上下线与上下文透传

> 一句话概括：Dubbo 的可靠性不是「失败自动重试」一句口号，而是超时预算、失败重试、并发/速率闸门、熔断降级、优雅上下线与上下文透传
> 六件事在**消费端与提供端各自生效**的组合；本文沿一次调用的时间轴，讲清每个开关的默认值、优先级、源码位置与失效边界。

预计阅读时间：大约 80 分钟

所属主题：[Dubbo 常见面试题总结](summary.md)

本文以 **Dubbo 3.3.x** 为基线（写作时最新 3.3.7），逐行核对基于本地 3.2.6 源码树（携程分支），3.3 差异单独标注。版本要点：3.3.6 支持方法级 TPS 限流、新增 Affinity Router、拆出 `dubbo-spring6-security`（见 [3.3.6 发布说明](https://github.com/apache/dubbo/releases/tag/dubbo-3.3.6)）；3.3 的 `RpcUtils` 新增 `timeoutSource` 与调用级 deadline。**未核验项会明确标注**。

源码锚点用 `类名#方法名`。治理通用理论见 [限流、熔断与降级](../../../distributed-systems/rate-limiting-and-circuit-breaking.md)，容错策略算法见 [集群、路由与负载均衡](cluster-routing-and-load-balancing.md)，指标与排障见 [可观测性与运维调优](observability-ops-and-tuning.md)——本文只写 **Dubbo 怎么把这些能力接到调用链上，以及接上之后的坑**。

---

## 0. 阅读路线

| 读者 | 建议阅读 | 关注点 |
| --- | --- | --- |
| 初级（1 年内） | 1、2.1~2.2、3.1、4.1、5.3、7.1、9.2 | 超时默认多少、重试几次、executes/actives 是什么、mock 怎么配、优雅停机在做什么 |
| 中级（1~3 年） | 全部，重点 2.3~2.6、3.2~3.5、4.2~4.5、6.2~6.3、7.2~7.5 | 优先级与预算、哪些异常会重试、TPS 方法级、标签/条件路由、停机时序 |
| 高级（3 年+） | 2.4~2.5、3.5、4.3、6.1、7.2、7.6、9.3、11 | 服务端不可取消、`_TO` 传递、3.2.6 TPS 计数键缺陷、规则下发链路、drain 语义、ThreadLocal 边界 |
| 选型/架构 | 1、3.5、4.5、5.3、7.4、11、12 | 治理放 SDK 还是 Mesh、停机预算与发布速度、阈值与超时的定法 |

目录：1 治理全景 · 2 超时体系 · 3 重试与幂等 · 4 限流与过载保护 · 5 熔断与降级 · 6 流量治理 · 7 优雅停机 · 8 优雅启动 · 9 上下文与隐式参数 · 10 异步调用 · 11 边界与代价总表 · 12 高频追问集 · 13 参考资料 · 附 一页速记

---

## 1. 治理全景：配置从哪来，在哪一端生效

**结论**：治理参数几乎都以 URL query 参数存在，但**生效端不同**——超时、重试、actives 在消费端；executes、tps 在提供端；路由与权重在消费端选址时生效；`group`/`version` 是两端都要对齐的契约参数，`tag` 只是消费端路由标签。

| 能力 | 配置键 | 生效端 | 读取方（源码锚点） |
| --- | --- | --- | --- |
| 业务超时 | `timeout` / `<method>.timeout` | **消费端**（提供端只作兜底） | `RpcUtils#calculateTimeout` |
| 连接超时 | `connect.timeout` | 消费端建连 | Netty 客户端（默认 3000ms） |
| 重试 | `retries` | 消费端（Cluster） | `FailoverClusterInvoker#calculateInvokeTimes` |
| 客户端并发 | `actives` | 消费端 Filter | `ActiveLimitFilter#invoke` |
| 服务端并发 | `executes` | 提供端 Filter | `ExecuteLimitFilter#invoke` |
| TPS | `tps` / `tps.interval` | 提供端 Filter | `DefaultTPSLimiter#isAllowable` |
| 降级伪装 | `mock` | 消费端 Cluster 外层 | `MockClusterInvoker#invoke` |
| 灰度标签 / 权重 | `tag` / `weight`+`warmup` | 消费端 Router / LoadBalance | `TagStateRouter#route` |

**机制：提供端的配置怎么「跑到」消费端？** 消费端拿到提供者 URL 后做参数合并（`DefaultProviderURLMergeProcessor#mergeUrl`，3.2.6 第 50~120 行）：以提供者参数打底（`putAll(remoteUrl.getParameters())`），再用消费端参数覆盖（`putAll(copyOfLocalMap)`）；`group`、`version`、`generic`、`tag`、`methods`、`timestamp` 等描述「提供者是谁」的 key 排除在覆盖之外，线程池类参数也不继承。所以 **`timeout` 配在提供端也会生效**，方式是成为消费端 URL 的默认值；消费端显式配了就以消费端为准。

**边界**：合并发生在地址变更时，**改了提供端配置但地址没变，消费端不保证重新合并**——「提供端调了 timeout 没反应」的经典原因；URL 弱类型，`timeOut` 拼错不报错只是不生效（见 [架构篇 §3.5](architecture-and-core-model.md)）；`timeout` 既是业务超时又是 actives 的等待上限，排障要看「谁在读它」。**实践**：先看 QOS `ls` 或 `dubbo-admin` 里**合并后的最终 URL**。

---

## 2. 超时体系

### 2.1 默认 1000ms 与三种「超时」

**结论**：业务超时默认 **1000ms**（`CommonConstants.DEFAULT_TIMEOUT`，3.2.6 第 151 行），只约束**消费端等响应的时间**，既不是连接超时，也不是服务端执行超时。

| 超时 | 默认值 | 管什么 | 超了会怎样 | 配置键 |
| --- | --- | --- | --- | --- |
| 业务超时 | **1000ms** | 消费端从发出请求到收到响应 | 消费端抛 `TIMEOUT_EXCEPTION`，**服务端继续执行** | `timeout`、`<method>.timeout` |
| 连接超时 | **3000ms** | TCP 建连 | `NETWORK_EXCEPTION` / 建连失败 | `connect.timeout` |
| 服务端执行超时 | **无** | —— | Dubbo 不提供「到点杀掉业务线程」 | 无（`TimeoutFilter` 只打日志） |

**机制**：`DubboInvoker#doInvoke` 算出超时后交给 `HeaderExchangeChannel#request`，内部 `DefaultFuture.newFuture(channel, request, timeout, executor)` 把 future 登记到 `FUTURES`，并用 `HashedWheelTimer`（tick **30ms**，`DefaultFuture` 第 65、105~107 行）挂超时任务——所以超时判定有几十毫秒误差，**不要把 1000ms 当精确 SLA 边界**。

### 2.2 优先级：方法 > 接口 > 全局，provider 打底

**结论**：消费端超时的解析顺序是 **RpcContext 附件 → invocation 附件 → 方法级 URL 参数 → 接口级 URL 参数 → 默认 1000ms**；「方法 > 接口」不是额外引擎，而是 `URL#getMethodParameter` 自带的两级回退。

```java
// RpcUtils#getTimeout(URL, methodName, context, invocation, defaultTimeout)（3.2.6）
long timeout = defaultTimeout;
Object fromContext = context.getObjectAttachment(TIMEOUT_KEY);         // ① RpcContext 附件
Object fromInvocation = invocation.getObjectAttachment(TIMEOUT_KEY);   // ② invocation 附件
if (fromContext != null)          timeout = convertToNumber(fromContext, defaultTimeout);
else if (fromInvocation != null)  timeout = convertToNumber(fromInvocation, defaultTimeout);
else if (url != null)             timeout = url.getMethodPositiveParameter(methodName, TIMEOUT_KEY, defaultTimeout); // ③④
```

3.3 的 `RpcUtils#timeoutSource` 直接返回「本次超时来自哪一层」，顺序为 `propagated-countdown → client-context → invocation → method-url → service-url → default`（3.3 分支已核对）。

**边界**：`getMethodPositiveParameter` 把**非正数**当「未配置」回退默认值（第 874~880 行），所以 `timeout=0` 不是无限等待而是 1000ms；方法级参数要求方法名在 URL 的 `methods` 列表里，否则静默忽略。**「全局」不是独立层级**：`dubbo.consumer.timeout=3000` 最终写进每个引用 URL 的接口级 `timeout`，优先级仍最低。

### 2.3 一次超时的时序：谁在等，谁在跑

```mermaid
sequenceDiagram
    autonumber
    participant App as 业务线程
    participant CL as Failover
    participant INV as DubboInvoker
    participant DF as DefaultFuture
    participant P as Provider 线程池

    App->>CL: findById(1)
    CL->>INV: invoke（第 1 次）
    INV->>DF: newFuture(timeout=1000)
    INV->>P: 经 Netty 发送 Request
    P->>P: 业务执行 2500ms（无超时中断）
    DF-->>INV: 1000ms 到点 → TimeoutException
    INV-->>CL: TIMEOUT_EXCEPTION
    CL->>INV: retries 未耗尽 → 换实例重试
    P-->>DF: 2500ms 后返回（future 已移除）
```

**结论**：超时是**消费端的单方面放弃**，不是分布式事务里的回滚信号。最危险的是「服务端还在跑、消费端已经在重试」——同一个业务可能被执行两次（第 3 章）。

### 2.4 超时之后：服务端仍在执行

**证据一**是 `TimeoutFilter` 的类注释（3.2.6 第 36 行）：`Log any invocation timeout, but don't stop server from running`——`invoke` 什么都不做，只在 `onResponse` 检查 `TimeoutCountDown#isExpired()` 打 warn 日志，**过滤器链里没有任何「中断业务线程」的动作**。**证据二**是消费端：超时后 future 被移除，服务端迟到的 `Response` 按请求 ID 查不到 future，打一条 warn 后丢弃（`DefaultFuture#received` 第 203~208 行，关键字 `The timeout response finally returned at`）——这条日志就是「超时后服务端仍在执行」的铁证。

**为什么不能中断？** `Thread#stop` 会留下半更新状态（锁未释放、写了一半的数据），JDK 早已废弃；协作式取消要求业务配合，框架替不了。Dubbo 3.x 的 `CancellationContext` 可让 Triple/gRPC 映射成 HTTP/2 的 RST_STREAM，但 **dubbo 私有协议默认没有把客户端超时转成服务端中断**——答「超时能终止服务端」是错的。

**边界与代价**：超时过短 = 白算 + 放大重复执行；超时过长 = 调用线程被占住、线程池打满、故障向上游扩散（见 [限流熔断总论 §1.1](../../../distributed-systems/rate-limiting-and-circuit-breaking.md)）。真正止损只能靠**幂等 + 重试预算 + 熔断**；确需「到点停止」的长任务改异步任务 + 状态查询 + 取消接口。

### 2.5 超时传递：`_TO`、countdown 与跨跳预算

**结论**：Dubbo 默认**不把超时传给服务端**；要传，消费端需开 `enable-timeout-countdown=true`，此后服务端拿到的剩余时间作为 `_TO` 附件继续向下一跳传递，预算耗尽时以失败 `Result` 返回 `TIMEOUT_TERMINATE` 而不发起调用。

**机制**：`RpcUtils#calculateTimeout` 先看 client attachment 里有没有 `TIME_COUNTDOWN_KEY`——没有就按 URL 算超时，并**仅当 `enable-timeout-countdown=true`** 才把结果写进 `TIMEOUT_ATTACHMENT_KEY`（`_TO`）；有 countdown 就只算 `timeRemaining` 并继续写 `_TO`，把剩余预算交给下一跳。

**四个环节**：①第一跳传不传由消费端 `calculateTimeout` 决定，仅当 `enable-timeout-countdown=true`（默认 false）才写 `_TO`；②提供端 `ContextFilter#invoke`（第 121~125 行）读 `_TO`，在 `getServerAttachment()` 放 `TimeoutCountDown`；③提供端再调下游时，`ConsumerContextFilter#invoke`（第 98~113 行）把 countdown 复制到 client attachment，**下游默认开**，已过期直接以失败 `Result` 返回 `TIMEOUT_TERMINATE`；④`DubboInvoker#doInvoke`（第 105 行）在 `timeout <= 0` 时不再发请求。

这里有**不对称**：第一跳必须手动开，后续跳默认开——「第一跳的超时是业务语义（我等你多久）」，后续跳才是链路预算。3.3 的调用级 deadline（`TimeoutCountDown.CALL_ATTRIBUTE`）会在 `calculateTimeout` 里与 URL 超时取 `min` 并覆盖 `_TO`。

**边界**：开了传递后，下游超时会被上游剩余时间压小（配 3000ms 的下游可能只拿到 200ms），表现为「压测单接口没问题、整条链路偶发超时」；`_TO` 只是提示，业务不会被打断；跨语言 metadata 映射不能默认成立（未核验）。**实践**：核心链路开启并给每跳留 50~100ms 余量，按「入口 SLA → 各跳预算」自上而下分配。

### 2.6 超时与重试叠加：真实的最坏延迟

**结论**：默认 `enable-timeout-countdown=false` 时，Failover 每次尝试都**重新计算一次完整超时**，不从总预算扣减；默认 `timeout=1000`、`retries=2` 下，最坏等待是 **(retries + 1) × timeout = 3 × 1000ms** 再加建连/排队开销，不是 1s。只有开启 countdown（2.5）后，各跳才共享上游剩余预算。

```text
attempt 1: 1000ms 超时 → attempt 2: 1000ms 超时（重新 select）→ attempt 3: 1000ms 超时
= 最坏 3000ms 后才抛最后一个异常
```

**机制**：`FailoverClusterInvoker#doInvoke` 循环里没有剩余预算判断；`invokeWithContext` → `DubboInvoker#doInvoke` → `calculateTimeout` 每次都用完整 URL 超时。唯一能压缩总时长的是 2.5 的 countdown。**联合预算三条规则**：① `外层超时 ≥ 内层超时 × 内层尝试次数 + 余量`；② 写接口 `retries=0`，读接口也建议 ≤1；③ 每层设 deadline（或开 countdown），让预算沿链路衰减。Dubbo **没有独立的「总超时」参数**，要整链路预算就用 countdown，或在自定义 Filter 里记 `startTime` 做绝对截止（3.3 的 `CALL_ATTRIBUTE` 就是框架层支持）。

### 2.7 动态调整与常见误区

**结论**：动态改超时不是改字段，而是配置中心下发 `override` 规则（如 `override://10.20.153.10:20880/com.example.OrderService?category=configurators&timeout=5000&retries=0&dynamic=true`），消费端 `RegistryDirectory` 经 `overrideWithConfigurator`（第 533 行）重建 URL，**下一次调用**生效。已有连接和执行中的调用不受影响；scope 写错会「看似下发、无人命中」；**改超时会同时改变重试放大倍数**，必须成对调；配置中心不可用时保留最后一次有效规则（AP）。

---

## 3. 重试与幂等

### 3.1 retries=2 的准确含义

**结论**：默认 `retries=2`，语义是「**首次之外再重试 2 次**」，共 **3 次尝试**（`CommonConstants.DEFAULT_RETRIES = 2`，3.2.6 第 408 行）；它是 **Failover** 的行为，只在消费端生效。

```java
// FailoverClusterInvoker#calculateInvokeTimes（3.2.6）
int len = getUrl().getMethodParameter(methodName, RETRIES_KEY, DEFAULT_RETRIES) + 1;
Object retry = RpcContext.getClientAttachment().getObjectAttachment(RETRIES_KEY);
if (retry instanceof Number) { len = ((Number) retry).intValue() + 1; rpcContext.removeAttachment(RETRIES_KEY); } // 运行时覆盖
if (len <= 0) len = 1;
```

三个细节：①`len` 是尝试总数，`retries` 是额外次数，`len = retries + 1`；②支持 invocation 级覆盖，`setAttachment("retries", 0)`（必须是 `Number`，字符串无效）；③`retries` 是方法级参数，可写 `createOrder.retries=0`；只在 `cluster=failover` 下有意义（细节见 [集群篇](cluster-routing-and-load-balancing.md)）。

### 3.2 哪些异常会重试

**结论**：判据只有一条——**`RpcException#isBiz()` 为 true 不重试，其余一律重试**（`FailoverClusterInvoker#doInvoke` 第 94~100 行：`if (e.isBiz()) throw e;`）。

| 异常（code） | 重试 | 说明 |
| --- | --- | --- |
| `BIZ_EXCEPTION (3)` | **否** | 业务异常，重试只会重复失败 |
| `TIMEOUT_EXCEPTION (2)` | **是** | 最危险：服务端可能已执行成功（2.4） |
| `NETWORK_EXCEPTION (1)` / `SERIALIZATION_EXCEPTION (5)` | 是 | 网络换实例有意义；序列化重试基本无用 |
| `NO_INVOKER_AVAILABLE_AFTER_FILTER (6)` | 不进入重试循环 | 在选择阶段抛出，说明路由/地址为空 |
| `LIMIT_EXCEEDED_EXCEPTION (7)` | **是** | `executes`/`actives` 拒绝是普通非 biz 异常，**直接放大过载** |
| `FORBIDDEN_EXCEPTION (4)` | 是 | token 失败，重试无意义 |
| `TIMEOUT_TERMINATE (8)` | **否** | `DubboInvoker#doInvoke` 在 `timeout <= 0` 时返回失败 `Result`（不抛异常），Failover 视为正常返回，重试循环终止 |

最该记住 `TIMEOUT` 与 `LIMIT_EXCEEDED`：前者导致重复执行，后者导致「越限流越挨打」。对策：写接口 `retries=0`；识别 `BlockException`/`LIMIT_EXCEEDED` 不重试；序列化/token 错误在 Filter 里转 biz 提前止损。**追问：非 `RpcException` 异常呢？** `catch (Throwable e)` 也会包成 `RpcException` 继续重试（第 99~101 行），所以「异常类型决定重试」只在 `ExceptionFilter` 转换之后成立。

### 3.3 Failover 源码：为什么重试会换实例

```java
// FailoverClusterInvoker#doInvoke（3.2.6，简化）
for (int i = 0; i < len; i++) {
    if (i > 0) { copyInvokers = list(invocation); checkInvokers(copyInvokers, invocation); } // ① 重拉候选
    Invoker<T> invoker = select(loadbalance, invocation, copyInvokers, invoked);            // ② 排除已调过
    invoked.add(invoker);
    try { return invokeWithContext(invoker, invocation); }
    catch (RpcException e) { if (e.isBiz()) throw e; le = e; }
}
```

**重试前重新 `list`** 让扩容/摘流立刻反映到重试目标；**`select` 传入 `invoked`** 优先排除本次已失败实例——但只有一个提供者时重试仍打同一台，**重试救不了单实例故障**。**边界**：Dubbo **没有内置退避与抖动**，3 次尝试背靠背发起，下游抖动时三次落在同一时间窗形成同步脉冲；要退避只能自定义 Filter/Cluster（sleep 占调用线程），或交给 Sentinel 削峰。

### 3.4 幂等：重试的准入条件

**结论**：重试的正确性前提是「同一请求执行 N 次与执行 1 次等价」。Dubbo 不提供幂等，**幂等必须业务自己设计**；框架只能「不对明显不幂等的接口重试」。

| 接口类型 | 建议 `retries` | 幂等实现 |
| --- | --- | --- |
| 纯查询 / 幂等写（upsert、状态机 CAS） | 2（默认）/ 1~2 | 天然幂等 / 唯一键、版本号、条件更新 |
| 非幂等写（下单、扣款、发消息）/ 有副作用通知 | **0** | 先做幂等键 / 去重表 + 业务唯一 ID |

**关键细节**：幂等键必须由**发起方**生成并透传（附件或 DTO 字段），不能由提供端生成，否则每次重试都是新键，去重失效（附件写法见 9.2）。三种落地：唯一索引（`uk_request_id` 重复插入失败后查已存在订单）、状态机 CAS（`update ... where status='UNPAID'`，影响行数 0 = 已处理）、Redis `SETNX`（快，但要处理过期与一致性）。**边界**：幂等键只防「同一请求重复到达」，防不了「用户点了两次」——后者要防重令牌。

### 3.5 重试风暴与联合预算

**结论**：重试是**流量乘法器**。三层链路每层 `retries=2`（3 次尝试）时，最底层一次故障最多放大成 **3³ = 27 次**调用，再叠加超时不当就是「越失败越重试、越重试越失败」。

```text
网关 ──3 次──> 订单 ──3 次──> 库存 ──3 次──> DB    一次用户请求 → 最多 27 次库存调用
```

放大口径要先对齐：[限流熔断总论 §1.3](../../../distributed-systems/rate-limiting-and-circuit-breaking.md) 用「每层重试 1 次 = 2 次尝试 → 8 倍」，本章用「每层共 3 次尝试 → 27 倍」，公式一致：**∏(每层尝试次数)**；引用时必须说清是额外次数还是总次数。四条止血规则：①重试流量占比设上限（10%~20%）；②只重试幂等读，写接口 `retries=0`；③不重试被限流/熔断拒绝的请求；④外层超时 > 内层总耗时。

**追问：Dubbo 能做退避吗？** 内置 Failover 不能。自定义 Cluster/Filter 可以实现指数退避，但 sleep 会占用调用线程，在同步模型下等于「把重试变成延迟放大」；更稳的是交给 Sentinel 匀速排队或直接快速失败。**实践清单**：读接口 `retries=2` + 按 P99.9 设超时；写接口 `retries=0` + 幂等键 + `cluster=failfast`；弱依赖用 `cluster=failsafe` 且不重试；强一致写 `retries=0` + 对账补偿。

---

## 4. 限流与过载保护

### 4.1 四种内置过载保护手段

**结论**：Dubbo 内置四种过载保护手段，都不是完整限流器（无令牌桶、无集群维度、无预热），定位是「兜底防打穿」，真正的流量治理交给 Sentinel。注意 `executor-management-mode` 是**线程池隔离模式**（资源隔离），不是限流/拒绝策略；它的「拒绝」来自各自线程池满。

| 手段 | 维度 | 端 | 超限行为 | 默认 | 源码 |
| --- | --- | --- | --- | --- | --- |
| `executes` | 方法级并发执行数 | 提供端 | **立即抛** `LIMIT_EXCEEDED` | 0（不限） | `ExecuteLimitFilter#invoke` |
| `actives` | 方法级客户端并发 | 消费端 | **阻塞等待**，超时后抛 | 0（不限） | `ActiveLimitFilter#invoke` |
| `tps` / `tps.interval` | 服务/方法级速率 | 提供端 | 返回 `RpcException` | -1（不限），interval 60s | `TpsLimitFilter` / `DefaultTPSLimiter` |
| `executor-management-mode=isolation` | 线程池隔离（非限流） | 提供端 | 各自线程池满时拒绝 | `default`（共享） | `CommonConstants.EXECUTOR_MANAGEMENT_MODE` |

**边界**：这四个都是**单机语义**——`executes=10` 是每台 10 个并发，`tps=100` 是单机 100；集群限流靠 Sentinel 或网关。

### 4.2 executes 与 actives

**结论**：`executes` 在提供端限制「同一方法在当前进程内同时执行的数量」，超限**直接拒绝**而非排队；`actives` 在消费端限制「当前进程对某方法的并发调用数」，超限**阻塞等待**，等待上限取该方法的 `timeout`（默认 0，即 `wait(0)` 等到有并发释放被唤醒）。

```java
// ExecuteLimitFilter#invoke（3.2.6）：直接拒绝
if (!RpcStatus.beginCount(url, methodName, url.getMethodParameter(methodName, EXECUTES_KEY, 0))) {
    throw new RpcException(RpcException.LIMIT_EXCEEDED_EXCEPTION, "The service using threads greater than executes limited.");
}
```

**要点**：`executes` 用 `RpcStatus` 按 `url + method` 计数，成功/异常都 `endCount`；`@Activate(group=PROVIDER, value=EXECUTES_KEY)` 保证不配不加载；异常码 `LIMIT_EXCEEDED_EXCEPTION (7)`，在消费端**会被 Failover 重试**（3.2）。`actives` 用 `Object#wait` 并持有 `rpcStatus` 监视器，高并发下所有等待线程竞争同一把锁、`notifyAll` 惊群；它占住的是**调用方线程**，限流本身会放大延迟；`timeout=0` 时 `wait(0)` 是「无限等直到被通知」，与注释里的「0 秒超时」并不一致。**实践**：`actives` 更好的位置是 Sentinel 线程数模式；`executes` 按「线程池大小 × 方法耗时占比」估算并压测校准，**不要靠调大它解决过载**。

### 4.3 tps：固定窗口计数器与方法级修复

**结论**：`tps` 是**固定窗口计数器**（不是令牌桶）：每个 `tps.interval`（默认 60s）重置配额，窗口内扣 token，扣到负数拒绝。3.3.6 修复了「方法级配置共用同一个计数器」的缺陷。

**机制**：`StatItem#isAllowable`（3.2.6）就是「窗口到期重置 `token`、否则 `decrementAndGet` 判断是否 ≥ 0」——窗口内允许恰好 `rate` 个。

另外要纠正一个口径：**`DefaultTPSLimiter` 的 `rate` 与 `interval` 都是用 `getMethodParameter` 读的，但 3.2.6 的计数 key 只有 `serviceKey`**——同一服务多方法**共享一个令牌桶**，谁先创建 `StatItem` 谁说了算，另一个方法被静默套用错误速率。3.3.6 在方法级配置时把 key 改为 `serviceKey + "#" + methodName`（3.3 分支已核对）。

**边界**：固定窗口临界突刺可达 2× 阈值（算法固有）；单机语义；拒绝异常非 biz，消费端可能重试；无预热、无排队、无热点参数。**实践**：适合内部接口粗粒度防刷，配 `tps.interval=1000` 更贴近 QPS 语义；真正按 QPS 限流用 Sentinel 的 `FlowRule`。

### 4.4 线程池隔离与连接数

**结论**：Dubbo 默认**同一端口所有服务共享一个业务线程池**，一个慢服务能吃掉整个进程的线程；3.x 提供 `executor-management-mode=isolation` 按服务隔离（`fixed` 池默认 200 线程、队列 0/SynchronousQueue，线程池满时 `AbortPolicyWithReport` 抛 `SERVER_THREADPOOL_EXHAUSTED`，在消费端是**非 biz**、会被重试）。`connections`（默认 0 = 共享连接）控制消费端到每个提供者的长连接数，可提并行度但不是限流手段。**边界**：`isolation` 让线程总数随服务数增长（N × 200），内存与切换成本上升，隔离粒度是「服务」不是「方法」。

### 4.5 Sentinel 接入与阈值

**结论**：引入 `sentinel-apache-dubbo3-adapter` 后，每个接口/方法自动成为 Sentinel 资源，**Filter 默认开启**；限流、熔断、系统保护规则在 Sentinel 侧配置，Dubbo 只负责喂调用信息、把拒绝结果转成 RPC 响应。资源名：接口为 `interfaceName`，方法为 `interfaceName:methodName(paramTypes)`；消费端 `SentinelDubboConsumerFilter`、提供端 `SentinelDubboProviderFilter` 默认激活；关闭用 `dubbo.provider.filter="-sentinel.dubbo.provider.filter"`；调用方识别靠自动透传的 `dubboApplication` attachment（规则可用 `limitApp` 只限某调用方）；降级回调（fallback）用 `DubboAdapterGlobalConfig.setProviderFallback/setConsumerFallback`；**消费端用线程数模式**（`FLOW_GRADE_THREAD`）、提供端用 QPS 模式。

```java
FlowRule rule = new FlowRule();
rule.setResource("com.example.OrderService:findById(long)");
rule.setGrade(RuleConstant.FLOW_GRADE_THREAD);
rule.setCount(20);
FlowRuleManager.loadRules(Collections.singletonList(rule));   // 消费端线程数模式
DubboAdapterGlobalConfig.setConsumerFallback((invoker, invocation, ex) ->
    AsyncRpcResult.newDefaultAsyncResult(new OrderDTO(invocation.getArguments()[0]), invocation));
```

**边界**：规则是**进程内**的，推送依赖控制台/配置中心（挂了不影响已加载规则，但新规则下发不了）；`BlockException` 包装后**默认会被 Failover 重试**，必须配 fallback；资源名带参数类型，**改方法签名会让规则静默失效**；适配器与 Sentinel 核心版本要对齐（1.8.x）。

**阈值怎么定**：并发闸门用利特尔法则——`并发 ≈ QPS × RT`；速率闸门用「压测拐点 × 0.7~0.8」。例：线程池 200、目标 RT 50ms → 理论 4000 QPS，`executes` 配 160（留 20%）；RT 劣化到 200ms 时吞吐跌到 1000，此时要熔断/降级，**不是调大 executes**。阈值与实例数、规格、依赖状态强相关，抄来的数字都不可靠；必须能动态调整并配监控（见 [可观测性篇](observability-ops-and-tuning.md)）。

---

## 5. 熔断与降级

### 5.1 Sentinel 熔断

**结论**：Dubbo 自身没有熔断器，熔断由 Sentinel `DegradeRule`（慢调用比例/异常比例/异常数）提供；适配器把判定放在 Filter 里，熔断打开时抛 `BlockException`，再由 fallback 转成兜底结果。

| 维度 | 取值 | 说明 |
| --- | --- | --- |
| 策略 | 慢调用比例 / 异常比例 / 异常数 | RT 模式官方已不推荐，优先慢调用比例 |
| 统计窗口 / 最小请求数 | `statIntervalMs` / `minRequestAmount` | 滑动窗口（`LeapArray`，见 [总论 §2.2](../../../distributed-systems/rate-limiting-and-circuit-breaking.md)）；样本不足不熔断 |
| 熔断时长 / 半开 | `timeWindow` / 放一个请求探测 | 探测成功关闭，失败继续打开 |

**边界**：熔断统计**按资源（接口/方法）**而非按实例——一个实例坏、其他健康时会误伤整个方法；需配合异常比例阈值与「重试换实例」使用。

### 5.2 Resilience4j 与 mock

**结论**：Resilience4j 没有 Dubbo 官方适配器，接入方式是写 `@Activate` Filter，用 `CircuitBreaker` 包住 `invoker.invoke`（注册 `META-INF/dubbo/org.apache.dubbo.rpc.Filter` 后 `dubbo.consumer.filter=circuitBreaker`）：正常时 `breaker.executeCallable(() -> invoker.invoke(invocation))`；`CallNotPermittedException` 是**保护性拒绝**，直接返回 fallback 结果（不计入失败率、不应被重试）。`mock` 则是 Dubbo 内置的**本地伪装**，`force` 无条件走 mock、`fail` 只在非业务异常时走 mock，是**消费端 Cluster 外层**行为，不经过网络。

```java
// Resilience4j：关键是把「保护性拒绝」与「下游失败」分开
try { return breaker.executeCallable(() -> invoker.invoke(invocation)); }
catch (CallNotPermittedException e) { return AsyncRpcResult.newDefaultAsyncResult(fallback(invocation), invocation); }

// MockClusterInvoker#invoke（3.2.6，简化）
if (value.startsWith(FORCE_KEY)) result = doMockInvoke(invocation, null);   // force：直接 mock
else {
    try { result = this.invoker.invoke(invocation);                        // fail：先真实调用
          if (result.getException() instanceof RpcException e && !e.isBiz()) result = doMockInvoke(invocation, e);
    } catch (RpcException e) { if (e.isBiz()) throw e; result = doMockInvoke(invocation, e); } // 非 biz 才降级
}
```

**四类玩法**：`mock=force:return null`（永远返回 null，演练下游全挂/紧急切断）、`mock=fail:return null`（失败时兜底）、`mock=force:throw com.example.BizException`（故障注入异常路径）、`mock=com.example.OrderServiceMock`（本地桩）。

**边界**：`CallNotPermittedException` 是保护性拒绝，不应计入失败率、也不应被重试；Resilience4j 2.x 要求 Java 17，与 Dubbo 的 Java 8 基线冲突。`mock` 的 `fail` 判据同样是 `isBiz()`，**超时/网络/限流都会被掩盖**——线上「数据莫名变 null」先查 `mock`；`force` 会让写请求静默丢弃，写接口禁用；mock 数据与真实数据一致性无保证，且可被配置中心动态开关。

### 5.3 兜底返回值与故障注入

**结论**：降级返回值要满足「**可识别、可降级、不误导**」：返回 `null` 会 NPE 且无法区分「没有/挂了」，空对象会与「真实无数据」混淆，**带 `degraded=true` 标记的兜底对象**可埋点、可前端提示，最推荐；写接口应用「明确失败 + 幂等补偿」，绝不静默成功，且降级路径必须打点。

**故障注入**：3.2.6 SDK 源码里 **grep 不到独立的延迟/异常注入 Filter**（`faultinject`/`FaultInject` 无匹配）。Mesh 路线用 Istio `VirtualService` 的 `fault` 字段（xDS 规则由 `dubbo-xds` 消费），SDK 路线自写受配置中心控制的 Filter。注入 Filter 会 sleep 占线程、抛异常触发重试，**只能在预发 + 白名单流量使用**；生产演练用 ChaosBlade 在 JVM/网络层注入。

---

## 6. 流量治理

### 6.1 规则从配置中心到生效

**结论**：路由/权重/超时最终都变成「消费端 URL 参数」或「Router 列表」；链路是**配置中心（dubbo-admin / Nacos / ZK）→ `DynamicConfiguration` 变更通知 → `RegistryDirectory` 的 configurator 监听（或 `RouterChain` 的 StateRouter 更新）→ 下一次选址/下一次读参数才生效**，全程不重启。源码：`RegistryDirectory#overrideWithConfigurator`（第 533 行）把 configurator 叠加到 URL；`TagStateRouter`/`ConditionRouter` 实现 `ConfigurationListener`，规则变更时重建内部规则对象。已建连接、已发出的调用都不受影响——这就是「规则下发了但还有旧行为」的原因。

### 6.2 标签路由：灰度标准做法

**结论**：标签路由用 `tag` 给实例分组，消费端带 tag 的请求只路由到同 tag 实例；`force` 决定「找不到同 tag 时失败还是回退」。

**配置三件**：提供者 `dubbo.provider.tag=gray` 打标；消费端 `dubbo.consumer.tag=gray` 或 `RpcContext.getClientAttachment().setAttachment("dubbo.tag", "gray")` 选标；规则存 `${application}.tag-router`（`tags: [{name: gray, addresses: ["ip:port"]}]`），`force` / `force.use.tag` 控制回退。

**要点**：`TagStateRouter#route` 先从 invocation attachment 取 `tag`，取不到再用 URL 参数（第 104~105 行）；有动态规则时按 `tagnameToAddresses` 过滤，`force=true` 时结果为空也直接返回；无动态规则时按提供者 URL 静态 `tag` 匹配，匹配不到且未开 `force.use.tag` 就回退「无 tag 实例」（第 187~196 行）。**不带 tag 的普通请求，在有 tag 规则时只会路由到无 tag 实例**（第 142 行）——灰度时「老流量打到新实例」的常见原因。**边界**：`tag` 不是 `group`（group 是契约的一部分，两个 group 是两个服务）；`force=true` + 实例全下线 = 调用直接失败，回滚要先摘规则再缩容；标签路由只做过滤不做权重，按比例灰度要「多副本 + 规则 + 实例权重」组合；切换受注册中心推送延迟影响。

### 6.3 条件路由

**结论**：条件路由用 `when => then` 描述「什么请求 → 去哪组实例」，支持按 host、method、参数、应用名匹配，适合黑白名单、读写分离、按租户路由。

```text
=> host != 10.20.1.11                                  # 黑名单：摘掉某地址
method = createOrder,updateOrder => host = 10.20.1.20  # 写走主库组
arguments[0] = 'vip' => host = 10.20.1.30              # 按参数路由
```

**要点**：`when => then`，左边为空表示所有请求，条件用 `&` 连接；支持 `$host`、`$method`、`$arguments[0]` 等占位符；`isForce()` 为 true 时过滤为空直接失败；多条规则按 `priority` 排序；消费端执行（Router 在 `Directory#list` 内）。**边界**：表达式弱类型，写错不报错、只是不匹配；`force` 配错会让所有请求失败；规则越复杂选址越慢（每次 `list` 都跑 Router），高 QPS 服务控制在几条以内。

### 6.4 同机房优先、单元化与动态权重

**结论**：同机房优先（zone-aware）不是 Router，而是 `ZoneAwareCluster`：按注册中心的 `zone` 分组，优先同 zone，跨机房只做兜底。配置：注册中心 `zone=shanghai` 给地址打机房标；`preferred=true` 标记首选注册中心；`cluster=zone-aware` 启用；消费端 `RpcContext.getClientAttachment().setAttachment("registry_zone", "shanghai")`、`setAttachment("registry_zone_force", "true")` 按请求指定 zone（`RegistryConstants`，URL 参数仍是 `zone`）。源码 `ZoneAwareClusterInvoker#doInvoke`（第 67~106 行）先选 `preferred` 注册中心，再按 `zone` 匹配，匹配不到时 `force` 抛 `IllegalStateException`，否则回退任意可用。**单元化**在此基础上按用户 ID 分片到不同单元、单元内闭环，Dubbo 只提供「同 zone 优先」原语，单元路由通常由网关/业务层实现。

**动态权重**：实例权重 `weight`（默认 100）由消费端 LoadBalance 读取，可用配置中心 `override`（`?category=configurators&weight=10&dynamic=true`）动态调整；`AbstractLoadBalance#getWeight`（第 76~103 行）先取方法级/接口级 `weight`，再用「启动时长 / warmup」线性缩权（详见 8.2）。**边界**：权重主要影响 random/roundrobin；`leastactive` 在活跃数并列时用权重做随机、`shortestresponse`/`adaptive` 也有权重兜底，**只有 `consistenthash` 完全忽略 weight**；动态改权重只影响新请求，不迁移已建连接。

### 6.5 offline/online：不杀进程的摘流

**结论**：QOS（默认 22222）提供 `offline`/`online`（及 `offlineApp`），`offline` 只做 `registry.unregister(providerUrl)`（`BaseOffline#doUnexport`）——**不 unexport、不断开已有连接、不停服务**，靠消费端刷新地址后自然摘流；因此它只适合「不杀进程的摘流」（发布前预摘、隔离故障实例），与优雅停机（进程退出、等连接关闭）是两件事。**边界**：只影响注册中心地址，**已拿旧列表且未刷新的消费端仍可能打过来**；摘流后要等「推送 + 客户端刷新」窗口（几秒到十几秒）再停进程，这个窗口就是 K8s `preStop` sleep 的依据（7.4）。

### 6.6 Affinity Router（3.3.6）

**结论**：按「亲和属性」（如 `region`）把请求尽量收敛到同一批实例，用于有状态/缓存局部性场景；用 `ratio` 防止过度收敛导致容量不足。规则字段：`configVersion: v3.1`、`scope`、`key`、`affinityAware.key`、`affinityAware.ratio`。**机制（3.3 分支 `AffinityStateRouter` 已核对）**：按 key 匹配子集，子集大小 ≥ `ratio`% 原实例数才返回子集，否则 warn 并返回全量。**边界**：属性必须由提供者 URL 携带（如 `region=shanghai`）；`ratio` 是「最小占比」不是「流量比例」；该能力 3.3.6 起提供。

---

## 7. 优雅停机

### 7.1 一次发布为什么有 5xx

**结论**：滚动发布的 5xx 多数不是「新代码有 bug」，而是**旧实例还有流量就把自己关了**：注册中心没来得及摘地址、消费端还拿着旧地址、连接上还有在途请求，进程就 `System.exit` 了。优雅停机要解决四件事：**先摘流量、再拒绝新请求、等在途完成、最后关资源**。

### 7.2 停机链路：从 ShutdownHook 到连接关闭

**结论**：Dubbo 3.x 的停机是「预算 + 顺序」问题：JVM ShutdownHook 启动后先建立全局预算（默认 10s），再广播只读、注销注册中心、关闭服务端并等待连接断开，预算逐环节递减。

```mermaid
sequenceDiagram
    autonumber
    participant H as DubboShutdownHook
    participant G as DubboGracefulShutdown
    participant C as 消费端
    participant RG as Registry
    participant P as DubboProtocol

    H->>H: setExpectedShutdownTime(now + 10s)
    H->>G: readonly() → 所有连接广播 READONLY_EVENT
    G->>C: channel 标只读 → DubboInvoker 不可用
    H->>H: 若模块由 Spring 托管，等 Spring 关闭
    H->>RG: applicationModel.destroy() → preDestroy → unregister
    H->>P: postDestroy → DubboProtocol.destroy()
    P->>P: server.close(reCalShutdownTime(10s))
    P->>C: 再次发 READONLY_EVENT
    P->>P: 轮询 isRunning()（还有连接就等）到预算耗尽
    P->>P: doClose() + Netty server.close(timeout)
```

| # | 步骤 | 源码锚点（3.2.6） | 关键行为 |
| --- | --- | --- | --- |
| 1~2 | 注册 ShutdownHook、建立预算 | `DefaultApplicationDeployer#registerShutdownHook`、`DubboShutdownHook#doDestroy` | 进程级只注册一次；默认 `DEFAULT_SERVER_SHUTDOWN_TIMEOUT = 10000` ms |
| 3~4 | 广播只读、消费端感知 | `DubboGracefulShutdown#readonly`、`HeaderExchangeHandler#handlerEvent` | 所有 channel 发 `READONLY_EVENT`；消费端标 `CHANNEL_ATTRIBUTE_READONLY_KEY`，`DubboInvoker#isAvailable` 返回 false |
| 5 | 让位 Spring | `DubboShutdownHook#doDestroy` 第 94~134 行 | `isLifeCycleManagedExternally()` 时先等 Spring，最多到预算 |
| 6 | 注销 | `DefaultApplicationDeployer#preDestroy` → `#offline` | 逐个 `registry.unregister(providerUrl)` |
| 7 | 释放资源 | `DefaultApplicationDeployer#postDestroy` | 销毁注册中心客户端、shutdown callbacks、executor |
| 8~9 | 关服务端、关底层 | `DubboProtocol#destroy` → `HeaderExchangeServer#close(int)` | 再发只读；轮询 `isRunning()`；超时后 `doClose()` 并等 Netty 关闭 |

**三个容易忽略的细节**：①**只读与注销的顺序有路径差异**——ShutdownHook 路径先 readonly 再注销；Spring 托管路径的 `preDestroy` 只做 `offline()` 注销、不发只读，只读要到第 8 步才发；且只读事件依赖长连接。②**第 8 步等的是「连接」不是「请求数」**——`HeaderExchangeServer#isRunning` 是 `getChannels().stream().anyMatch(Channel::isConnected)`（第 84~88 行），只要还有客户端连着就继续等，**Dubbo 没有在途请求计数器级别的 drain**。③**预算是全局递减的**——`reCalShutdownTime(expected)` 返回「距全局截止还剩多少」，第 8 步不会重新获得完整 10s。

| 边界 | 说明 |
| --- | --- |
| 只读事件不保证送达 | 依赖长连接与对端版本；跨语言客户端未必实现 |
| 等待粒度粗 | 等连接而非等请求，客户端不主动断开就等满预算 |
| 预算过短 / 过长 | 长请求被强杀（`Connection reset`）/ 发布变慢，K8s 可能先 SIGKILL |
| 多协议/多端口 | 每个 `ProtocolServer` 独立关闭，injvm/tri 语义不同（未逐一核验） |

### 7.3 等待时间与配置

| 配置 | 默认 | 说明 |
| --- | --- | --- |
| `dubbo.service.shutdown.wait` | 10000（ms） | 全局停机预算（`SHUTDOWN_WAIT_KEY`） |
| `dubbo.service.shutdown.wait.seconds` | —— | 以秒为单位，二者取其一 |
| `dubbo.shutdownHook.listenIgnore` | false | 不注册 ShutdownHook，由容器管生命周期 |

**实践**：预算按「最长业务执行 + 推送延迟 + 余量」设，通常 10~30s，写进启动参数。

### 7.4 与 K8s 配合

**结论**：K8s 的 `SIGTERM` 是通知不是协商；必须用 `preStop` 制造「先摘流量、后停进程」的时间差，并让 `terminationGracePeriodSeconds` 覆盖「preStop + Dubbo 预算」。

```yaml
spec:
  terminationGracePeriodSeconds: 60      # 必须 > preStop + Dubbo 预算
  containers:
    - name: order-provider
      lifecycle:
        preStop:
          exec: { command: ["sh", "-c", "sleep 15"] }   # 等 Endpoint 摘除 + 注册中心推送 + 消费端刷新
      env: [{ name: DUBBO_SERVICE_SHUTDOWN_WAIT, value: "20000" }]
```

时间轴：`t=0` 发 SIGTERM 并异步摘 Endpoint；`t=0~15` preStop 等待摘除/推送/刷新；`t=15` Dubbo ShutdownHook 开始；`t=15~35` 只读→注销→等在途→关连接（预算 20s）；`t=60` SIGKILL，必须晚于 35。**边界**：`preStop` 越久发布越慢，一般 5~15s；宽限期必须 > preStop + 预算 + 余量；**没有 `preStop` 时 SIGTERM 与 Endpoint 摘除并发，5xx 几乎必然出现**。

### 7.5 与 Spring Boot 协同

**结论**：Spring Boot 的 `server.shutdown=graceful` 管 **HTTP 入口**在途请求，Dubbo 优雅停机管 **RPC 入口**；两者要串行，不要并发。

| 组件 | 配置 | 作用 |
| --- | --- | --- |
| Spring Boot | `server.shutdown=graceful` + `spring.lifecycle.timeout-per-shutdown-phase=30s` | 停止接收新 HTTP 请求，等待在途完成，并给每个关闭阶段设上限 |
| Dubbo | `dubbo.service.shutdown.wait=20000` | Dubbo 自身停机预算 |
| Dubbo | `lifeCycleManagedExternally=true`（`DubboSpringInitializer` 第 143 行） | 生命周期交给 Spring，避免双重销毁 |

**机制**：Spring 容器关闭发布 `ContextClosedEvent`，Dubbo 的 Spring 集成随之销毁 `DubboBootstrap`；`DubboShutdownHook` 检测到模块由 Spring 托管（`ModuleModel#isLifeCycleManagedExternally`）时，先等 Spring 关闭（最多到预算），再执行自己的销毁。**目标是「先停 Web、再停 RPC」**，但实际顺序由 Spring 生命周期阶段与 Bean 依赖决定；需要强顺序时把 Dubbo 停机放到靠后的 `SmartLifecycle` 阶段，或在 `preStop` 里先调 QOS `offline`。**边界**：两边等待是**串行**的，预算相加不能超过 K8s 宽限期；纯 API 启动走 7.2 的 ShutdownHook 路径。

### 7.6 优雅停机不是「零丢失」

**五个假设都不成立**：只读事件依赖长连接；注销后消费端有本地地址缓存、刷新前仍会调用；Dubbo 等的是连接关闭而非请求计数；预算超过 K8s 宽限期会被 SIGKILL；优雅停机不能替代幂等。**实践**：把「发布时的 5xx」做成按实例维度的指标，核心写接口在优雅停机之外仍要幂等与补偿。

---

## 8. 优雅启动

### 8.1 delay：延迟暴露

**结论**：`delay` 让服务在应用启动后延迟 N 毫秒再暴露/注册（`dubbo.provider.delay=5000`），用于「依赖还没就绪」或「JVM 还没预热」。**机制**：`ServiceConfig#export` 判断 `shouldDelay()`（`delay != null && delay > 0`），为 true 走 `doDelayExport()`，用 `serviceExportExecutor` 调度 `doExport`（第 355~364 行）。**版本差异**：2.x 的 `delay=-1`（等 Spring 初始化完成）在 3.x 不成立——`-1` 不被 `shouldDelay()` 识别，只在与 `dubbo.application.manual-register=true` 组合时走「手动注册」分支（第 320~324 行）；3.3 是否恢复旧语义未核验。**边界**：`delay` 是盲等不是等依赖，更好的做法是就绪探针 + `check=false` + 启动预热。

### 8.2 warmup：预热权重

**结论**：`warmup` 让新实例在启动后的 N 毫秒内按比例拿流量，权重从 **1** 线性增长到 `weight`（`calculateWarmupWeight` 返回 `ww < 1 ? 1 : min(ww, weight)`，最低为 1）；默认 10 分钟（`DEFAULT_WARMUP`），由消费端 LoadBalance 计算，提供端无需配合。

```text
weight_effective = min(weight, max(1, uptime / (warmup / weight)))
例：weight=100、warmup=600000ms、启动 60s → 100 × (60000/600000) = 10，只拿 10% 流量
```

**机制**：`AbstractLoadBalance#getWeight`（第 76~103 行）用提供者 URL 里的 `timestamp` 算 `uptime`，小于 `warmup` 时调用 `calculateWarmupWeight` 缩权；`timestamp` 由提供者启动时写入，**实例时间不同步会算错权重**。**边界**：只对加权负载均衡有效；默认 10 分钟对短生命周期实例（Serverless、频繁扩缩容）太长；warmup 不解决 JIT 未编译、连接池未建立，真正预热要在启动时跑一遍核心路径。

### 8.3 lazy 与 check

**结论**：`check` 控制「启动时是否强校验提供者可用」，`check=true`（默认）找不到提供者直接失败、发布顺序耦合，`check=false` 把失败推迟到第一个请求。`lazy` 的语义**按版本核实**：3.2.6 源码里只找到 getter/setter、未找到 `getLazy()` 消费点（grep `isLazy` 无结果），因此不要断言它会延迟建连或延迟引用创建，也不要依赖它做启动优化。**实践**：生产 `check=true`（失败早暴露）+ 发布顺序管理；预发/本地 `check=false` 提升体验。

### 8.4 健康检查与就绪

**结论**：Dubbo 不提供 K8s readiness 探针；优雅启动的最后一环是「**确认能服务了再放流量**」：Spring Boot 用 `/actuator/health/readiness` 检查 DB/Redis/Dubbo 端口；QOS 用 `ls` 看已暴露服务；在 `ApplicationRunner` 里预热核心 RPC/缓存；用 `delay` 保证「注册到中心时已经能服务」。**边界**：readiness 通过 ≠ 业务能服务（依赖的下游可能刚挂）；探针要检查关键依赖而非只检查端口；readiness 失败只摘 Endpoint，liveness 失败才重启。

---

## 9. 上下文与隐式参数

### 9.1 RpcContext 的五个槽位

**结论**：3.x 把 `RpcContext` 拆成五个 `InternalThreadLocal` 槽位，分别承载出站参数、入站参数、服务上下文、客户端响应、服务端响应；**两端读写位置不同**，用错槽位就「拿不到」。

| 槽位 | 获取方式 | 谁写 → 谁读 | 典型内容 |
| --- | --- | --- | --- |
| 客户端附件 | `getClientAttachment()` | 消费端业务/Filter → 消费端 Filter（写入 invocation） | 出站 `traceId`、`tenant`、`tag`、`timeout` |
| 服务端附件 | `getServerAttachment()` | 提供端 `ContextFilter` → 提供端业务 | 入站 `traceId`、`tenant`、`dubboApplication` |
| 服务上下文 | `getServiceContext()` | 两端 Filter → 业务/框架 | `Invoker`、`Invocation`、远端应用名、地址、`Future` |
| 客户端/服务端响应 | `getClientResponseContext()` / `getServerResponseContext()` | 提供端 Filter/业务 → 两端的 `onResponse` | 响应头、回传元数据 |

**机制**：每个槽位都是 `InternalThreadLocal`（Dubbo 自己的 ThreadLocal 实现，基于数组索引，不是 `InheritableThreadLocal`）——值不会被子线程继承，也不会跨线程池传递（9.3）。

### 9.2 透传链路与 UNLOADING_KEYS

**结论**：消费端设置的 attachment 随 invocation 序列化到提供端；提供端 `ContextFilter` **丢弃一部分框架内部 key**（`UNLOADING_KEYS`：PATH/INTERFACE/GROUP/VERSION/DUBBO_VERSION/TOKEN/TIMEOUT/`_TO`/ASYNC/TAG/FORCE_USE_TAG），其余放进 `getServerAttachment()`；提供端再调下游时，`ConsumerContextFilter` 会把入站附件**继续向下游传播**（默认行为）。写法上，消费端 `RpcContext.getClientAttachment().setAttachment("traceId", traceId)`，提供端用 `RpcContext.getServerAttachment().getAttachment("traceId")` 读，远端应用名用 `getServiceContext().getRemoteApplicationName()`。

两个必须知道的行为：① **`dubbo.tag` 会被清掉**（`TAG_KEY` 在 `UNLOADING_KEYS` 里）：提供端拿不到 `dubbo.tag`，想读灰度标要用自定义 key，不要复用它；② **入站附件默认继续传播**：`ConsumerContextFilter#invoke` 在没有 `PenetrateAttachmentSelector` 时，把 `getServerAttachment()` 的附件全量加进本次 invocation（第 83~85 行）——traceId 自动透传多跳，但**内部参数一路泄漏到最下游**，附件越传越大。**其他代价**：attachment 进 header/body，高频调用累积可观；可被伪造，**不要用它传权限凭证**；Triple/gRPC 的 metadata 映射有命名与大小限制（未逐一核验）。**实践**：约定 key 前缀（如 `x-`），只放链路元数据，用 `PenetrateAttachmentSelector` 做白名单。

### 9.3 跨线程：ThreadLocal 的边界

**结论**：`RpcContext` 线程绑定，**异步线程、线程池、`CompletableFuture` 回调里默认拿不到**；必须在发起线程快照、执行线程恢复。

```java
// 反例：线程池里拿不到
executor.submit(() -> RpcContext.getServerAttachment().getAttachment("traceId")); // null

// 正解：快照 → 恢复 → finally 清理
Map<String, Object> snapshot = new HashMap<>(RpcContext.getServerAttachment().getObjectAttachments());
executor.submit(() -> {
    snapshot.forEach((k, v) -> RpcContext.getServerAttachment().setObjectAttachment(k, v));
    try { orderService.createOrder(req); }
    finally { RpcContext.removeServerAttachment(); }   // 避免线程复用污染
});
```

另外两种方案：`TransmittableThreadLocal` + `TtlExecutors` 包装线程池（**TTL 不会自动复制 `RpcContext`**）；Spring 的 `TaskDecorator` 复制 MDC。**边界**：跨线程恢复的是快照，主线程后续修改不同步；异步回调里恢复上下文必须在 `finally` 清理，否则线程复用会串味；异步框架回调的上下文保存/恢复见 10.2。

---

## 10. 异步调用

### 10.1 三种形态

**结论**：异步有两种声明方式，底层都是 `AsyncRpcResult` + `CompletableFuture`；「同步」只是调用线程在 future 上等待。

| 形态 | 声明 | 返回 | `InvokeMode` |
| --- | --- | --- | --- |
| 同步（默认） | 普通方法 | 业务对象 | `SYNC` |
| 异步（`async=true`） | `@DubboReference(async=true)` | 方法签名不变，future 经 `RpcContext.getServiceContext().getFuture()` 取 | `ASYNC` |
| 服务端异步 | 方法返回 `CompletableFuture<T>` | `CompletableFuture` | `FUTURE` |
| 单向 | `return=false` | `null` | —— |

**机制（服务端）**：`AbstractProxyInvoker#invoke` 拿到返回值后调用 `wrapWithFuture`（第 140~148 行）：返回值是 `CompletableFuture` 就直接构造 `AsyncRpcResult` 并打 `PROVIDER_ASYNC_KEY`，否则包成 `completedFuture`。**服务端异步不需要额外配置，返回类型就是契约**；消费端把 `CompletableFuture<Order> findAsync(long id)` 声明在接口上即可，比 `async=true` + `getFuture()` 更类型安全。

### 10.2 异步下的超时、异常与上下文

**结论**：异步超时仍由消费端 `DefaultFuture` 计时，与同步一致；区别是异常不抛在调用点，而是完成在 future 里，必须显式处理。四个坑：①**双重超时**——Dubbo 超时与业务 `f.get(1500, MILLISECONDS)` 是两套，后者应 ≥ 前者，`TimeoutException` 时 `f.cancel(true)` 只取消本地等待，服务端可能继续执行（2.4）；②**异常吞掉**——`thenApply` 里抛异常变 `CompletionException`，不 `handle` 就静默丢失；③**线程池隔离**——`thenApply` 默认在完成线程（Netty IO 线程）执行，重逻辑必须 `thenApplyAsync(..., bizPool)`；④**异常读取**——`ExecutionException#getCause()` 才是 `RpcException(TIMEOUT/NETWORK/BIZ...)`。

**上下文**：`AsyncRpcResult` 在构造时如果判断是异步（`PROVIDER_ASYNC_KEY` 或非 SYNC 且 future 未完成），会 `RpcContext.clearAndStoreContext()` 把当前上下文拿走，在回调执行前恢复（第 74~84 行）——只覆盖**框架自己的回调**。它还会清空当前线程上下文，所以「异步调用后 RpcContext 变空」；提供端异步时 `ContextFilter` 在 `finally` 里 `removeContext()`，业务线程池里晚于 Filter 执行的代码也拿不到。**实践**：异步链路把 traceId/tenant 作为方法参数或 DTO 字段显式传递，比依赖 `RpcContext` 可靠。

---

## 11. 边界与代价总表

| # | 边界 | 后果 | 对策 |
| --- | --- | --- | --- |
| 1 | 超时不能停止服务端执行 | 重复计算、重复写 | 幂等 + 重试预算 + 熔断 |
| 2 | 重试不解决超时、还会放大流量 | 3 次 = 3 倍延迟；3 层 × 3 次 = 27 倍 | 调小 retries、开 countdown、写接口 retries=0 |
| 3 | 限流/熔断都是单机语义、拒绝还会被重试 | 集群阈值失真、越限流越挨打 | 集群限流用 Sentinel/网关；识别 `LIMIT_EXCEEDED` 不重试 |
| 4 | 降级数据未必一致、mock 掩盖故障 | 前端展示错误状态 | 带标记的兜底对象 + 变更审计 + 打点 |
| 5 | 停机等连接不等请求、时长与发布速度冲突 | 客户端不断开就等满预算；短则 5xx | preStop + 预算，K8s 宽限期兜底 |
| 6 | 阈值拍脑袋、规则弱类型 | 形同虚设或误杀、配错静默不生效 | 压测拐点 × 0.7~0.8、URL dump、契约测试 |
| 7 | RpcContext 不跨线程、attachment 全量透传 | 丢 traceId / 参数泄漏 | 快照恢复、显式传参、`PenetrateAttachmentSelector` 白名单 |
| 8 | 框架无内置故障注入 | 演练靠外部工具 | ChaosBlade/Mesh fault + 自写 Filter（预发） |

---

## 12. 高频追问集

**Q1：超时怎么定？默认多少？配在哪一端生效？**
默认 1000ms，消费端生效；顺序是 RpcContext 附件 → invocation 附件 → 方法级 → 接口级 → 默认。提供端配的值经 URL 合并成为消费端兜底默认值，消费端显式配置优先。按 P99.9 × 1.2~1.5 定，并保证「外层 ≥ 内层 × 尝试次数 + 余量」。

**Q2：重试几次？会不会重复下单？**
默认 `retries=2`，即额外 2 次、共 3 次尝试（Failover）。会重复：超时/网络异常都会重试，而超时后服务端可能已执行成功。写接口必须 `retries=0`；要重试必须做幂等（请求 ID + 唯一索引 / 状态机 CAS / 去重表），幂等键由发起方生成并透传。

**Q3：哪些异常会/不会重试？**
判据只有 `RpcException#isBiz()`：业务异常不重试，其余（超时、网络、序列化、限流拒绝、token 失败）都重试。最危险的是 `TIMEOUT_EXCEPTION`（重复执行）与 `LIMIT_EXCEEDED_EXCEPTION`（越限流越重试）；`NO_INVOKER_AVAILABLE_AFTER_FILTER` 在选择阶段抛出，不进重试循环。

**Q4：超时能终止服务端执行吗？**
不能。超时是消费端 `DefaultFuture` 的单方面放弃，服务端线程继续跑（`TimeoutFilter` 只 log）；Java 没有安全的线程强制停止手段，dubbo 私有协议默认也不把客户端超时转成服务端中断。

**Q5：如何优雅停机？**
ShutdownHook → 建立 10s 预算 → 广播 READONLY_EVENT（消费端把连接标只读、不再选它）→ 若由 Spring 托管则等 Spring → 注销注册中心 → 关闭协议服务端（再发只读、轮询连接是否断开、超时后关闭）→ 销毁线程池/注册中心客户端。K8s 配 `preStop sleep`，并让 `terminationGracePeriodSeconds > preStop + Dubbo 预算`。

**Q6：`RpcContext` 怎么跨线程传递？**
它是 `InternalThreadLocal`，不继承、不跨线程池。三种做法：发起线程快照 attachments、执行线程恢复并在 `finally` 清理；`TransmittableThreadLocal` + `TtlExecutors` 包装线程池（TTL 不自动复制 RpcContext）；Spring `TaskDecorator` 复制 MDC。最稳是把 traceId/tenant 作为方法参数显式传。

**Q7：限流和熔断的区别？Dubbo 内置了什么？**
限流是主动阈值（我每秒只处理这么多），熔断是被动反应（你一直失败我先不调你）。Dubbo 内置 `executes`（提供端并发）、`actives`（消费端并发）、`tps`（固定窗口速率）、`executor-management-mode=isolation`（线程池隔离），都是单机语义；熔断靠 Sentinel `DegradeRule` 或自写 Resilience4j Filter。

**Q8：Sentinel 怎么接 Dubbo？**
引入 `sentinel-apache-dubbo3-adapter`，Filter 默认开启，接口/方法自动成为资源（`interface:method(paramTypes)`）；消费端用线程数模式、提供端用 QPS 模式；用 `DubboAdapterGlobalConfig.setProviderFallback/setConsumerFallback` 做兜底；关闭 Filter 用 `dubbo.provider.filter="-sentinel.dubbo.provider.filter"`。资源名带参数类型，改签名会让规则失效。

---

## 13. 参考资料

**官方文档**

- Dubbo 3.x 用户文档：<https://cn.dubbo.apache.org/zh-cn/overview/what/>；源码 3.3 分支：<https://github.com/apache/dubbo/tree/3.3>
- [Dubbo 3.3.6 发布说明](https://github.com/apache/dubbo/releases/tag/dubbo-3.3.6)（Affinity Router、方法级 TPS、Mutiny、Spring 6 Security）
- Sentinel 与 Dubbo 集成：<https://cn.dubbo.apache.org/zh-cn/overview/mannual/java-sdk/tasks/rate-limit/sentinel/>；Adapter 源码：<https://github.com/alibaba/Sentinel/tree/master/sentinel-adapter/sentinel-apache-dubbo3-adapter>

**本文源码锚点**（除注明外按本地 3.2.6 源码逐行核对）

- 超时：`RpcUtils#calculateTimeout` / `#getTimeout` / `#timeoutSource`(3.3)、`DubboInvoker#doInvoke`、`DefaultFuture#newFuture` / `#received`、`TimeoutFilter#onResponse`、`ContextFilter#invoke`、`ConsumerContextFilter#invoke`、`DefaultProviderURLMergeProcessor#mergeUrl`
- 重试 / 限流：`FailoverClusterInvoker#doInvoke` / `#calculateInvokeTimes`、`RpcException#isBiz`、`ExecuteLimitFilter#invoke`、`ActiveLimitFilter#invoke`、`DefaultTPSLimiter#isAllowable`
- 降级 / 路由：`MockClusterInvoker#invoke`、`MockInvoker#parseMockValue`、`TagStateRouter#route`、`ZoneAwareClusterInvoker#doInvoke`、`RegistryDirectory#overrideWithConfigurator`、`AbstractLoadBalance#getWeight`
- 停机 / 启动 / 上下文：`DubboShutdownHook#doDestroy`、`DubboGracefulShutdown#readonly`、`HeaderExchangeHandler#handlerEvent`、`DefaultApplicationDeployer#preDestroy` / `#postDestroy`、`DubboProtocol#destroy`、`HeaderExchangeServer#close(int)` / `#isRunning`、`ConfigurationUtils#reCalShutdownTime`、`ServiceConfig#doDelayExport`、`ServiceConfigBase#shouldDelay`、`AsyncRpcResult` 构造器、`AbstractProxyInvoker#wrapWithFuture`

**未核验项**：3.3 的 `DubboInvoker#doInvoke`、`FailoverClusterInvoker#doInvoke`、`ExecuteLimitFilter`、`ActiveLimitFilter` 与 3.2.6 的一致性（3.3 只核对了 `RpcUtils`、`DefaultTPSLimiter`、`AffinityStateRouter`）；`lazy` 在 3.3 是否仍无消费点；QOS `live` 的完整语义、Triple 的 `_TO` 映射、`mock` 在 Triple 下的行为；Affinity Router `ratio` 的计算细节（只核对到「子集 ≥ ratio% 才生效」）。

**兄弟专题**：[架构与核心对象模型](architecture-and-core-model.md)、[SPI 与扩展机制](spi-and-extension.md)、[服务暴露与引用](service-export-and-reference.md)、[协议、传输与线程模型](protocol-transport-and-thread-model.md)、[序列化与编解码](serialization-and-codec.md)、[Triple 与跨语言](triple-and-cross-language.md)、[注册中心与服务发现](registry-and-service-discovery.md)、[集群、路由与负载均衡](cluster-routing-and-load-balancing.md)、[可观测性与运维调优](observability-ops-and-tuning.md)、[生态演进与选型](ecosystem-evolution-and-selection.md)

---

## 附：一页速记

**超时**
1. 默认 **1000ms**，消费端生效；优先级：RpcContext 附件 → invocation 附件 → 方法级 → 接口级 → 默认；提供端只做合并兜底。
2. 连接超时 `connect.timeout` 默认 3000ms；Dubbo **没有**服务端执行超时；超时 = 消费端放弃，服务端继续跑。
3. `enable-timeout-countdown=true` 才传 `_TO`；后续跳默认继承预算，过期 `TIMEOUT_TERMINATE`；默认重试下最坏延迟 = 3 × timeout。

**重试**
4. `retries=2` = 额外 2 次、共 3 次；读可用，写必须 0。
5. 只有 `isBiz()` 不重试；超时、网络、序列化、限流拒绝都会重试。
6. 重试前重新 `list` 并尽量换实例；单实例仍打同一台；无内置退避；放大倍数 = ∏(每层尝试次数)，三层 3 次 = 27 倍。
7. 幂等键由发起方生成并透传，提供端去重。

**限流与熔断**
8. `executes` 提供端并发、立即拒绝；`actives` 消费端并发、阻塞等待；`tps` 固定窗口（60s），3.3.6 修方法级 key。
9. 都是单机语义；集群限流用 Sentinel；`isolation` 做服务级线程池隔离；Sentinel 资源名 `interface:method(paramTypes)`，消费端线程数模式、提供端 QPS 模式。
10. `mock=force:` 无条件伪装，`mock=fail:` 只在非 biz 失败时兜底；写接口禁用 force。

**停机与启动**
11. 停机：ShutdownHook → readonly → 等 Spring → unregister → 关服务端（等连接）→ 销毁线程池；预算默认 10s。
12. K8s：`preStop sleep` + `terminationGracePeriodSeconds > preStop + 预算`；Dubbo 等的是连接不是请求。
13. 启动：`delay` 只对 >0 生效，`warmup` 默认 10 分钟线性缩权，`check=false` 推迟失败，`lazy` 在 3.2.6 未见消费点。

**上下文与异步**
14. 五槽位：clientAttachment / serverAttachment / serviceContext / clientResponse / serverResponse；`ContextFilter` 会清掉 `tag`、`timeout` 等 key。
15. 入站附件默认继续向下游传播，用 `PenetrateAttachmentSelector` 白名单防泄漏；`RpcContext` 是 `InternalThreadLocal`，跨线程要快照恢复（TTL 不会自动复制它）。
16. 异步：`async=true` / 返回 `CompletableFuture` 都是 `AsyncRpcResult`；超时仍由 `DefaultFuture` 管；`thenApplyAsync` 要指定业务线程池。

> 一句话：**Dubbo 的可靠性是一组「默认值 + 边界」的组合拳——超时管等待、重试管偶发、限流管容量、熔断管依赖、停机管发布、上下文管可观测；每一项都有管不到的地方，知道边界比记住参数更重要。**

# 集群容错、路由与负载均衡：从 Directory 到八种容错策略与选址算法

> 一句话概括：Dubbo 的集群层只回答四个问题——**有哪些实例（Directory）、哪些能用（Router）、这次选谁（LoadBalance）、失败怎么办（Cluster）**；
> 四个工位串成一条不到 200 行的决策链，却承担了灰度、同机房优先、重试放大与故障自愈的全部语义。

预计阅读时间：大约 80 分钟

所属主题：[Dubbo 常见面试题总结](summary.md)

本文以 **Dubbo 3.3.x** 为基线（写作时最新 3.3.7，3.3.6 新增 Affinity Router）。源码锚点用 `类名#方法名` 标注，逐行核对基于本地 3.2.6 源码树（携程分支，`org/apache/dubbo/rpc/cluster/...`），3.3 新增内容用 [apache/dubbo 3.3 分支](https://github.com/apache/dubbo/tree/3.3) 核对；标「未核验」的结论请勿当作事实引用。

```text
Directory.list(invocation)   → 有哪些实例（订阅、Invoker 重建）
  → RouterChain.route(...)   → 哪些可用（标签/条件/脚本/机房/亲和）
  → LoadBalance.select(...)  → 这次选谁（随机/轮询/最少活跃/最短响应/哈希/P2C）
  → Cluster.doInvoke(...)    → 失败怎么办（重试/快速失败/忽略/后台重试/并行/广播/聚合）
```

---

## 0. 阅读路线

| 读者 | 建议阅读 | 关注点 |
| --- | --- | --- |
| 初级（1 年内） | 1.1、2.1、3.2、4.1、5.1、6.1 | 四个对象各干什么、默认策略、`retries` 默认几次、怎么配灰度标签 |
| 中级（1~3 年） | 1.2~1.4、2.2、3.1~3.4、4.2~4.3、5.2~5.5、7.1~7.3 | 源码逐跳、容错对比、LB 适用与失效、规则热更新 |
| 高级（3 年+） | 1.5、2.3、3.6~3.8、4.4、5.6~5.8、8 | 主备路由链、预热、重试×LB 放大、统计偏差、爆炸半径 |
| 选型/架构 | 3.2~3.3、4.1、5.8、8.6 | 灰度用标签还是条件、默认容错要不要改、何时换 LB |

目录：1 集群层总览 · 2 Directory · 3 Router 家族 · 4 容错策略 · 5 负载均衡 · 6 预热与权重 · 7 动态调整 · 8 边界与代价 · 9 高频追问集 · 10 参考资料

---

## 1. 集群层总览：四个工位与一次调用的决策链

### 1.1 结论：一次调用只做四次决策

**结论**：消费端一次 RPC 在集群层内部分四步，**顺序固定、职责不重叠**：先拿列表、再过滤、再选一个、最后决定失败怎么办。

| 步骤 | 对象 | 输入 | 输出 | 扩展点 |
| --- | --- | --- | --- | --- |
| ① 有哪些实例 | `Directory` | 注册中心推送 / 静态配置 | `List<Invoker>`（**已过滤**） | 由 `RegistryProtocol` 构造，非 SPI |
| ② 哪些可用 | `RouterChain` | 全量列表 + Invocation + 消费端 URL | 子集（可为空） | `StateRouterFactory` |
| ③ 这次选谁 | `LoadBalance` | 过滤后的列表 | 一个 `Invoker` | `LoadBalance` |
| ④ 失败怎么办 | `Cluster` | Directory + LoadBalance | 一个 `ClusterInvoker` | `Cluster` |

**最容易答错的地方**：Router 不在 Cluster 之后，而在 **Directory 内部**——`Directory#list(invocation)` 返回的已经是路由后的结果；Cluster 只负责「调几次、换不换实例」。这解释了为什么「路由写错」的报错是 `No provider available after filter`，而不是「调用失败后重试」。

### 1.2 源码走读：`AbstractClusterInvoker#invoke`

```java
// AbstractClusterInvoker#invoke（3.2.6，第 324~348 行，省略埋点）
public Result invoke(final Invocation invocation) throws RpcException {
    checkWhetherDestroyed();                                  // 销毁后拒绝调用
    List<Invoker<T>> invokers = list(invocation);             // directory.list()，已过路由链
    checkInvokers(invokers, invocation);                      // 空 → NO_INVOKER_AVAILABLE_AFTER_FILTER
    LoadBalance loadbalance = initLoadBalance(invokers, invocation);
    RpcUtils.attachInvocationIdIfAsync(getUrl(), invocation);
    return doInvoke(invocation, invokers, loadbalance);       // 模板方法，由具体 Cluster 实现
}
```

| 细节 | 源码事实 | 含义 |
| --- | --- | --- |
| 路由先于校验 | `list()` 内部走 `RouterChain`，`checkInvokers` 在其后 | 空列表可能是「没提供者」也可能是「全被路由掉」，需看 router snapshot |
| LB 取自第一个 Invoker 的 URL | `invokers.get(0).getUrl().getMethodParameter(methodName, "loadbalance", "random")` | 策略是**方法级**的；多实例参数不一致时以列表第一个为准 |
| 空列表也能拿到 LB | `initLoadBalance` 在 `invokers` 为空时回退 `random` | 避免 NPE 掩盖真正原因 |

`checkInvokers` 抛 `RpcException.NO_INVOKER_AVAILABLE_AFTER_FILTER`，消息含 `serviceKey`、`registry`、消费端 IP 与版本——排障先看 `from registry` 段，区分「订阅到空地址」与「订阅到但路由后为空」。

**边界/代价**：`list()` 每次调用（含每次重试）都执行，实例多、路由多时是纯 CPU 开销；3.x 用 `BitList`（位图 + 原始列表引用）把过滤降级成按位与，并用主备双链避免读到半更新结果（3.8）。自定义 `StateRouter` 不要在 `route` 里做 IO 或重计算——那是每请求都要付的钱。

### 1.3 包装层次：Consumer Filter 在 Cluster 内

**结论**：`cluster.join(directory, true)` 返回的 `ClusterInvoker` 是 `Invoker`；`buildFilterChain=true` 时 `AbstractCluster#join` 外层套 `ClusterFilterInvoker`（Cluster 级），但 **Consumer Filter 不在这里**：每个 provider Invoker 由 `RegistryDirectory#toInvokers` 调 `protocol.refer(dubbo://…)` 生成，`ProtocolFilterWrapper#refer` 对非 registry URL 用 `buildInvokerChain(..., CONSUMER)` 包一层。顺序为 **ClusterFilterInvoker → Wrapper → ClusterInvoker → Directory → provider Invoker（Consumer Filter 链）→ DubboInvoker**；每个 Filter 每次重试都重新执行，只覆盖单次尝试。

**边界**：超时不是某一层 Filter 统一计时：每次尝试在 `DubboInvoker#doInvoke` 用 `RpcUtils.calculateTimeout` 算 timeout（有 `timeout-countdown` 取 `timeRemaining`，否则回退 URL/方法级 `timeout`），`<= 0` 直接返回 `TIMEOUT_TERMINATE` 失败 `Result`（Failover 不重试）；默认未开 countdown，每次尝试重新计完整 timeout（4.4）。

### 1.4 Router 与 LoadBalance 的分工（高频混淆点）

| 维度 | Router | LoadBalance |
| --- | --- | --- |
| 回答的问题 | 「哪些实例**不允许**被选中」 | 「允许的里面选**哪一个**」 |
| 输出 | 子集（可为空） | 单个 Invoker |
| 典型实现 | tag / condition / script / mesh / affinity | random / roundrobin / leastactive / shortestresponse / consistenthash / adaptive |
| 状态 | 持有规则（volatile 规则对象） | Random 无状态；RR/CH 有进程内缓存 |
| 写错的表现 | 全量被过滤 → `NO_INVOKER` | 流量倾斜、慢节点堆积 |
| 能否感知调用参数 | 能（`arguments`、`attachments`） | 一般不能（一致性哈希按参数做 key） |

一句话：**Router 做减法，LoadBalance 做选择；Router 决定「谁能接」，LoadBalance 决定「这次谁接」**。灰度用 Router，性能优化用 LoadBalance。

### 1.5 选址决策链

```mermaid
flowchart TD
    A["业务调用"] --> B["AbstractClusterInvoker#invoke"]
    B --> C["Directory#list(invocation)：RouterChain 过滤"]
    C --> E{"过滤后为空？"}
    E -->|是| F["抛 NO_INVOKER_AVAILABLE_AFTER_FILTER"]
    E -->|否| G["initLoadBalance：读第一个 Invoker 的方法级 loadbalance"]
    G --> H["Cluster#doInvoke：Failover 循环 retries+1 次"]
    H --> I["select(loadbalance, invokers, invoked)"]
    I --> L["LoadBalance#select：random / rr / leastactive / ..."]
    L --> M{"命中 selected 或不可用？"}
    M -->|是| N["reselect：排除已调用 + 可用性校验（默认 10 个候选）"]
    M -->|否| O["invokeWithContext(invoker)"]
    N --> O
    O --> P{"成功？"}
    P -->|成功| Q["返回 Result"]
    P -->|业务异常 e.isBiz| R["立即抛出，不重试"]
    P -->|其他异常| S["invoked.add(invoker)，i++ 后重新 list 再选"]
    S --> H
```

三个分叉就是全部可调之处：**路由阶段**决定集合大小，**select 阶段**决定单次落点，**容错循环**决定尝试次数。所有灰度、机房、权重、重试配置最终都落在这三处。

---

## 2. Directory：候选列表从哪来

### 2.1 Directory 的三个实现

**结论**：`Directory` 是「候选列表 + 变更感知」的抽象，生产上分三类：`StaticDirectory`（不订阅）、`RegistryDirectory`（接口级订阅）、`ServiceDiscoveryRegistryDirectory`（应用级订阅），后两者随注册中心推送刷新。

| 维度 | `StaticDirectory` | `RegistryDirectory` |
| --- | --- | --- |
| 列表来源 | 构造器传入的 `List<Invoker>`（直连、多注册中心聚合） | 注册中心 `notify(List<URL>)` |
| 是否订阅 | 否，需显式 `setInvokers` | 是（`subscribe`/`unSubscribe`） |
| 实例变化 | 框架不感知 | 推送触发 `refreshInvoker`，自动重建/销毁 Invoker |
| 路由 | 可传 `RouterChain`（多注册中心各一条） | 内部持有 `RouterChain`，随地址通知切换 |
| 典型场景 | 点对点压测、`url=` 直连、`zone-aware` | 绝大多数线上调用 |

`StaticDirectory` 构造器在列表为空时直接抛 `IllegalArgumentException("invokers == null")`，没有「刷新」概念。多注册中心场景下每个注册中心对应一个 `StaticDirectory`，由 `ZoneAwareClusterInvoker` 在外层按 zone 首选。应用级目录的 Map key 是 `ProtocolServiceKeyWithAddress`——**一个实例可派生多个 Invoker**，见 [注册中心篇 §6.5](registry-and-service-discovery.md)。

### 2.2 RegistryDirectory：一次推送做了什么

**结论**：一次推送 = **分类 → 合并覆盖参数 → 转 Invoker（能复用就复用）→ 销毁多余**，全程 `synchronized`，**推送线程就是刷新线程**。

`RegistryDirectory#notify`（3.2.6，第 179~210 行）先按 `judgeCategory` 把 URL 分成 `providers`/`routers`/`configurators` 三类，再拿 `providers` 调 `refreshOverrideAndInvoker`：**先合并覆盖规则，再刷新 Invoker**。整个方法 `synchronized`。

| 阶段 | 锚点 | 关键行为 |
| --- | --- | --- |
| 空地址保护 | `#refreshInvoker` | 收到**空列表且无 `empty://`** 时复用 `cachedInvokerUrls` 并打 `REGISTRY_EMPTY_ADDRESS` 告警 |
| 显式清空 | `#refreshInvoker` | 收到 `empty://` 时 `forbidden = true` + `destroyAllInvokers()` |
| 转 Invoker | `#toInvokers` | `mergeUrl` 后以 **URL 为 key** 查旧 Map：命中复用，未命中才 `protocol.refer` |
| 销毁 | `#destroyUnusedInvokers` | 旧 Map 中未 `remove` 的（已消失实例）逐个 `destroy()` |

**为什么复用重要**：`protocol.refer` 会新建 `DubboInvoker`（持有连接客户端引用），远贵于一次 Map 查找；全量重建会让消费端 GC 抖动。源码注释写明：**URL 已转成 Invoker 就不再重新引用，但 URL 任何参数变化都会重新引用**——所以「改一个 weight」也会触发该实例的 Invoker 重建（7.1 的根因）。

### 2.3 刷新语义与边界

| 场景 | 行为 | 代价 |
| --- | --- | --- |
| 新增 / 下线实例 | 新 URL `refer`；消失的 `destroy` | 一次建连；在途调用不受影响 |
| 参数变化（weight/timeout） | URL 变 → 缓存不命中 → 重建 Invoker | 连接可能重建，实例短暂「消失再出现」 |
| 推空（非 `empty://`） | 复用缓存列表 + 告警 | 可能继续调已死实例，靠 `isAvailable` 与容错兜底 |
| 推送延迟/丢失 | 列表是**最终一致快照** | 新实例短期无流量；死实例被选中后由重试补救 |

**边界**：`destroyUnusedInvokers` 是立即销毁，不等待在途请求结束；真正的平滑上下线要靠发布系统「先摘流量、等超时窗口、再停进程」，而不是指望 Directory。

**追问：3.x 为什么把 `RouterChain` 做成主备双链？** 推送是「换一份列表」，若路由结果与列表切换不同步，调用方会拿到「用新列表算出的旧路由结果」。`RouterChain#setInvokers` 先切到备用链、在备用链刷新、再切回主链，读路径全程无锁（3.8）。

---

## 3. Router 家族：两代模型与六类路由器

### 3.1 `Router` 与 `StateRouter`

**结论**：3.x 的路由是**状态路由**——`StateRouter` 以链表串起，节点接收 `BitList<Invoker>` 并返回过滤后的 `BitList`，可通过 `RouterResult#needContinueRoute` 提前终止。与 legacy `Router` 的差异：老接口按 `getPriority()` 排序后顺序过滤 `List<Invoker>`、规则更新要重建实例；新模型用位图克隆、规则对象常驻（`CacheableStateRouterFactory`），并支持中途终止。老的 `Router` 接口仍保留（2.6 的 `route://` 兼容），但标签、条件、脚本、Mesh、亲和全部实现为 `StateRouter`。

**源码证据**：`ConditionStateRouter#isRuntime` 里有一行注释掉的 `// return true;`，注释是「We always return true for previously defined Router, that is, old Router doesn't support cache anymore」。诚实含义：**3.x 不再按 `isRuntime` 做「只算一次」的结果缓存**，改用位图运算压低每次路由成本。面试说「3.x 路由每次调用都执行」比说「非 runtime 路由会缓存」准确。

**边界**：每调用一次就跑整条链，**链越长、自定义 Router 越重，单次调用越慢**；默认链通常 4~5 个节点，每个节点一次 `BitList` 克隆。

### 3.2 条件路由：`condition://`

**结论**：条件路由是「如果匹配 when，就只在 then 命中的子集里选」的通用规则，语法为 `when => then`，支持 `method`、`arguments[i]`、`attachments[key]`、URL 任意参数四类匹配，值支持精确、通配 `*`、数值区间 `1~100` 与 `!=`。

**机制**：`ConditionStateRouter#doRoute`（第 194~245 行）三条分支：`when` 不命中 → 原样放行；`then` 为空 → 返回空（黑名单语义）；`then` 过滤为空时 `force=true` 返回空、`force=false` 回退全量。

```yaml
configVersion: v3.0
scope: service
key: com.example.OrderService
enabled: true
force: false          # 关键：匹配为空时是否让调用失败
conditions:
  - method=findById => region=hangzhou
  - method=create & arguments[0]=vip => address=*:20881
  - method=query => region!=beijing
```

| 匹配 key | 含义 | 示例 |
| --- | --- | --- |
| `method` | 方法名 | `method=findById` |
| `arguments[i]` | 第 i 个入参（`toString` 后比较） | `arguments[0]=vip` |
| `attachments[key]` | Invocation 附件 | `attachments[tenant]=t1` |
| 其他任意 key | 提供者 URL 参数（`region`、`host`…） | `region=hangzhou`、`address=*:20881`；`&` 与、`!=` 非 |

**三个必须知道的实现细节**：

1. **`consumer.` / `provider.` 前缀在 3.x 被直接剥掉**（`#init` 中 `rule.replace("consumer.", "").replace("provider.", "")`）。2.7 用前缀表达「站在哪一侧匹配」，3.x 只是删掉这两段字符串，**不再有方向语义**——2.7 规则原样搬到 3.x 可能悄悄变味。
2. **`then` 为空等于黑名单**：`thenCondition == null` 直接返回空列表，不需要写 `=> false`。
3. **`force` 是爆炸半径开关**：`force=false`（默认）空则回退全量，写错最多「不生效」；`force=true` 时空列表原样返回，上层抛 `NO_INVOKER`，**一次笔误可让整个服务不可用**。

**实践**：灰度优先用标签路由（3.3），条件路由留给「按参数/机房硬隔离」；`force=true` 上线前先在 `dubbo-admin` 预览并准备「全量放行」回滚规则。**追问：条件路由能改权重吗？** 不能，Router 只做集合运算；按比例分流用标签 + 权重，或 Mesh 的 weighted destination。

### 3.3 标签路由：灰度发布的标准做法

**结论**：标签路由把实例按标签分组，调用方通过 Invocation 附件 **`dubbo.tag`** 表达「走哪一组」。它比条件路由安全：**找不到对应标签实例时默认回退到无标签实例，而不是报错**。

| 顺序 | 判断 | 结果 |
| --- | --- | --- |
| 1 | 规则未加载 / `enabled=false` | `filterUsingStaticTag`：有请求 tag 时按实例静态 `tag` 过滤，无匹配且未 `force.use.tag` → 返回无 tag 实例；无请求 tag 时只保留无静态 tag 实例 |
| 2 | 附件 `dubbo.tag`（或消费端 URL `tag`）非空 | 进入动态标签匹配 |
| 3 | `tagnameToAddresses.get(tag) != null` 且过滤非空，或规则 `force=true` | 返回该动态组 |
| 4 | `tagnameToAddresses.get(tag) == null`（动态列表无该 tag） | 回退实例静态 `tag`；仍空且未 `force.use.tag` → FAILOVER（无标签实例） |
| 5 | 动态列表存在但过滤为空，且 `force=false` | **直接 FAILOVER：返回不在动态组且无静态 tag 的实例，不回退静态 tag** |
| 6 | 请求无 tag | 排除动态组地址，再过滤掉带静态 tag 的 |

```yaml
configVersion: v3.0
force: false
enabled: true
key: com.example.OrderService
tags:
  - name: gray
    addresses: ["10.0.0.11:20880", "10.0.0.12:20880"]
```

调用方用 `RpcContext.getClientAttachment().setAttachment("dubbo.tag", "gray")` 打标，调用后 `removeAttachment`——同一进程内不同请求可以走不同组。

**边界/代价**：

- **标签是「请求级」不是「线程级」**：`RpcContext` 是 ThreadLocal，异步线程/线程池切换后标签会丢，必须在提交任务前显式透传（与 MDC 同病）。
- **回退是默认行为**：灰度实例全挂时流量瞬间回到基线组——可用性优先，但意味着灰度组不具备失败隔离；要硬隔离开 `force.use.tag=true`（附件 `dubbo.force.tag`），代价是灰度组挂了请求直接失败。
- **动态标签按地址绑定**：实例扩缩容后地址变化，规则要跟着改；用应用级静态 `tag` 更省维护，但改标签要重启或走配置覆盖。

**实践**：灰度 = 新实例打 `gray` → 规则登记地址 → 入口按用户/租户打 `dubbo.tag` → 观察 → 全量时删规则。**回滚只需删规则**，不重启任何服务。

### 3.4 脚本路由：`script`（可用，但慎用）

**结论**：脚本路由允许用一段脚本（默认 JavaScript）对 `invokers` 做任意过滤，灵活度最高、**代价也最高**：`ScriptStateRouter#doRoute` 每次调用都 `createBindings`（注入 `invokers`/`invocation`/`context`）并 `eval`，把返回值与入参求交集，**没有结果缓存**。

```javascript
// 规则示例（绑定变量由框架注入）
(function (list) {
    var out = [];
    for (var i = 0; i < list.length; i++) {
        if ("hangzhou" === list[i].getUrl().getParameter("region")) out.push(list[i]);
    }
    return out.length > 0 ? out : list;   // 自己实现「空则回退全量」
})(invokers)
```

| 代价 | 说明 |
| --- | --- |
| 每请求解释执行 | 高 QPS 下是实打实的 CPU |
| 引擎依赖 | JDK 15 起移除 Nashorn；未引入 `nashorn-core`/GraalJS 时规则静默失效（日志 `CLUSTER_SCRIPT_EXCEPTION`） |
| 无类型与测试 | 规则是字符串，写错只在运行期报错 |
| 返回值契约 | 必须返回 `List`/`Invoker[]`；非法类型导致路由异常并回退全量 |

**实践**：脚本路由适合临时验证复杂筛选，验证完应翻译成条件/标签规则或自定义 `StateRouter`；生产热路径不要用它做逐请求决策。

### 3.5 Mesh 规则路由：xDS 与 `standard-mesh-rule`

**结论**：Dubbo 3.x 能消费 Istio 风格的 `VirtualService`/`DestinationRule`，把「按 header 路由 + 权重分流 + 子集」下沉到控制面，扩展为 `standard-mesh-rule` 与 `xds`（3.2.6 SPI 各占一项）。与 SDK 路由的重叠点是 header 匹配（二选一），Mesh 的增量是**按比例权重分流**（SDK 无原生能力）；超时/重试/熔断则是双层配置，必须明确以谁为准。

**边界**：Mesh 路由要求控制面可用，控制面挂了只能沿用最后快照；SDK 与 Sidecar 同时重试是典型事故源——**重试只能有一层**。

### 3.6 StateRouter 的链序与「同机房/单元化」

**结论**：状态路由按 `@Activate(order = ...)` 升序串成链，3.2.6 的顺序是 **mock(-100) → standard-mesh-rule(-50) → tag/xds(100) → service 条件(140) → provider-app(145) → app 条件(150) → script(200)**：`MockStateRouterFactory` -100、`StandardMeshRuleRouterFactory` -50 最先执行；`TagStateRouter`/`XdsRouterFactory` 100；`ServiceStateRouter` 140（`key` 是接口）；`ProviderAppStateRouter` 145；`AppStateRouter` 150；`AppScriptRouterFactory` 200。顺序意味着「mock/Mesh 先筛，标签再筛，条件收窄」，交集才是最终候选。

**同机房优先的三条路径**：① 标签路由 + 实例 `tag=zone-a`，语义清晰可回退，但每个 zone 一条规则；② 条件路由 `=> region=zone-a`，一条规则搞定，但 `region` 需实例上报、写错 + `force=true` 会全挂；③ `zone-aware` Cluster，故障时自动跨 zone 兜底，仅适用于「一个 zone 一个注册中心」。

**单元化**（set 化）通常把「同单元优先」做成标签或条件路由，再配合「单元内闭环、跨单元只读」的业务约束——路由只能保证「优先」，**不能保证「不跨单元」**，硬约束要在业务层或 Mesh 层做。

### 3.7 Affinity Router：3.3.6 的「亲和」路由

**结论**：Affinity Router（扩展名 `affinity`，类 `AffinityStateRouter`）按**消费端 URL 上的一个参数值**筛选提供者，并要求筛选结果不少于 `ratio%`，否则回退全量。它不是「粘住某个 IP」，而是「**粘住某一类实例**」。

```yaml
configVersion: v3.1
scope: service
key: com.example.OrderService
enabled: true
runtime: true
affinityAware:
  key: region      # 用哪个 URL 参数做亲和键
  ratio: 20        # 命中比例低于 20% 就放弃亲和，回退全量
```

**机制**（按 3.3 分支源码）：亲和键名由 `key` 指定，期望值取自**规则/消费端 URL 的同名参数**而非 Invocation 附件（`matchInvoker` 传 `null`）；逐个比对提供者 URL 的同名参数，命中者留下；命中数/总数 ≥ `ratio/100` 才采用，否则记 `CLUSTER_CONDITIONAL_ROUTE_LIST_EMPTY` 并**返回全量**，异常也一律回退全量。

**边界**：没有「上一次选的实例」记忆（不是 session sticky）；`ratio` 太低等于没配，太高会在缩容时频繁放弃亲和；亲和键必须在提供者 URL 上稳定存在，否则命中为 0、永远回退。**实践**：多租户隔离、读写分离、分片亲和用它比写条件路由省规则；「同一用户固定落同一台」仍是一致性哈希（5.6）的职责。

### 3.8 路由链的刷新与读路径

**结论**：路由规则更新是「**换规则对象，不换路由链**」；地址列表更新是「**主备双链切换**」。两者都不阻塞调用线程，代价是短暂的双份状态。

`RouterChain#setInvokers`（3.2.6，第 129~203 行）的六步：**读请求切备用链 → 等主链在途调用结束 → 主链换新列表 → 切换 Directory 的列表引用 → 切回主链 → 备用链追平**。`getSingleChain` 会比对 `availableInvokers.getOriginList()` 与 `notifyingInvokers`，保证「用新列表的调用只走新链、用旧列表的调用只走旧链」。

| 场景 | 触发 | 做什么 | 调用方感知 |
| --- | --- | --- | --- |
| 地址推送 | `RegistryDirectory#notify` | `setInvokers` 主备切换 + `toInvokers` | 无锁读，最多短暂用旧列表 |
| 条件/标签规则变更 | 配置中心 listener → `notify(rule)` | 替换 volatile 规则对象 | 下一次调用即生效 |
| 路由链重建 | 2.6 兼容的 `route://` URL 变化 | `addRouters` 重建 legacy 列表 | 少见 |
| 规则写错 | 解析失败 | 记 `CLUSTER_TAG_ROUTE_INVALID`/忽略规则 | **静默回退到上一条规则或全量** |

**排障**：`RpcContext.getServiceContext().setNeedPrintRouterSnapshot(true)` 会走 `routeAndPrint`，打印每个路由节点的输入/输出；日志里的 `Empty return. Reason: ...` 直接说明哪一级把列表清空。QOS 的 `metrics`/`ls` 与 `dubbo-admin` 规则预览是同一份数据的另两个视图。

**边界**：`RouterChain#setInvokers` 用写锁等在途调用结束，**推送过于频繁会出现写饥饿**——默认 60s 一次心跳没问题，把心跳调成秒级就是在制造抖动。

---

## 4. 八种容错策略：六种经典 + available/mergeable

### 4.1 八种策略一张表

**结论**：`Cluster` SPI 注册了 8 个业务策略（官方常讲 6 种，`available`、`mergeable` 属补充；另有 `mock`、`scope`、`zone-aware` 三个包装/特殊策略）。**默认 `failover`、`retries=2`**，对读接口合理，对写接口危险。

| 策略 | 配置值 | 重试 | 并发 | 失败行为 | 适用场景 | 典型坑 |
| --- | --- | --- | --- | --- | --- | --- |
| Failover | `failover`（默认） | 是，`retries+1` 次 | 串行 | 换一个 Invoker 再试 | 幂等读、偶发抖动 | 写接口重复执行 |
| Failfast | `failfast` | 否 | 单次 | 立即抛 `RpcException` | 非幂等写、强一致 | 一次抖动即失败 |
| Failsafe | `failsafe` | 否 | 单次 | **吞异常**，返回空结果 | 日志、审计、通知 | 失败无人知晓 |
| Failback | `failback` | 后台定时 | 异步 | 立即返回空，失败任务进时间轮 | 消息补偿、状态同步 | 默认 3 次、结果丢失 |
| Forking | `forking` | 并发多份 | 并行 | 取最先成功者 | 延迟敏感的幂等读 | 流量翻倍（默认 2） |
| Broadcast | `broadcast` | 否 | 串行全量 | 按失败比例决定是否抛 | 缓存刷新、配置广播 | 一台慢全链路慢 |
| Available | `available` | 否 | 单次 | 选第一个 `isAvailable()` 的 | 双机主备 | 不做负载均衡 |
| Mergeable | `mergeable` | 否 | 并行（分组） | 按 group 各调一个后合并 | 分组聚合、多机房归并 | 每组都要有实例 |

`zone-aware` 不是容错策略，而是**多注册中心路由包装**（先按 zone 选注册中心，再委托内层 Cluster）；`mock` 是降级包装，不参与选址。

### 4.2 Failover：默认策略的完整源码

**结论**：核心是 `retries + 1` 次循环，每次**重新 `list` + `select` 并排除已调用过的 Invoker**；**业务异常不重试**，其余异常记录后继续。

```java
// FailoverClusterInvoker#doInvoke（3.2.6，第 58~115 行，简化）
int len = calculateInvokeTimes(methodName);              // retries + 1，且 >= 1
RpcException le = null;
List<Invoker<T>> invoked = new ArrayList<>(copyInvokers.size());
for (int i = 0; i < len; i++) {
    if (i > 0) {                                          // 重试前重新拉列表：拓扑可能已变
        checkWhetherDestroyed();
        copyInvokers = list(invocation);
        checkInvokers(copyInvokers, invocation);
    }
    Invoker<T> invoker = select(loadbalance, invocation, copyInvokers, invoked);  // invoked 为排除集
    invoked.add(invoker);
    RpcContext.getServiceContext().setInvokers((List) invoked);   // 让 Filter 看到重试轨迹
    try {
        return invokeWithContext(invoker, invocation);
    } catch (RpcException e) {
        if (e.isBiz()) throw e;                           // 业务异常：立即抛
        le = e;
    } catch (Throwable e) {
        le = new RpcException(e.getMessage(), e);
    }
}
throw new RpcException(le.getCode(), "Failed to invoke ... Tried " + len + " times ...", le.getCause());
```

| 源码点 | 行为 | 为什么这样设计 |
| --- | --- | --- |
| `calculateInvokeTimes` | `getMethodParameter(method, "retries", 2) + 1`，并支持 `RpcContext` 附件临时覆盖（用后移除） | 方法级优先；附件覆盖让「某次调用临时不重试」可行 |
| `len <= 0` 置 1 | `retries=-1` 等价于不重试 | 防止配置笔误导致「一次都不调」 |
| `i > 0` 重新 `list` | 重试前刷新候选 | 第一次失败常伴随实例故障，重拉能拿到最新拓扑 |
| `select(..., invoked)` / `reselect` | 优先选不在 `invoked` 里的；全都调用过才允许重复 | 保证「重试换实例」语义 |
| `e.isBiz()` 直接抛 | `RpcException` 的 `code == BIZ_EXCEPTION(3)` | 业务异常重试无意义，还会放大副作用 |
| 全失败抛最后一次异常 | 带 `providers` 集合与 `Tried N times` | 排障能看出试了几台、哪些地址失败 |
| 成功但有失败前序 | 打 `CLUSTER_FAILED_MULTIPLE_RETRIES` 警告 | 「重试成功」本身是故障信号 |

**哪些异常不重试？** 严格说只有**业务异常**（`isBiz()`）。超时、网络、序列化、线程池耗尽都会重试——**超时不是「一定失败」，Dubbo 仍会换一台再试**；但 `DubboInvoker#doInvoke` 在 `timeout <= 0` 时**返回失败的 `Result` 而非抛异常**，Failover 捕获不到 `RpcException`，会把它当成功结果返回、**直接终止重试**（4.4 算这笔账）。

**边界**：`retries` 是**每跳**的：两跳（A→B→C）每层配 2 最坏 3×3=9 倍，三跳才是 27 倍；默认 `enable-timeout-countdown=false` 时每次尝试重新计完整 `timeout`，总耗时上界 `(retries+1) × timeout`。

**重试是否打同一台，由三个参数共同决定**：`cluster.sticky`（默认 false；为 true 时同一方法复用上次 `stickyInvoker`）、`cluster.availablecheck`（默认 true，select/reselect 时剔除 `isAvailable()=false` 的实例）、`reselectCount`（默认 10，限制每次重选的随机抽样候选数）。实例数 ≤ `retries+1` 时重复仍不可避免。

### 4.3 其余七种：一行源码与适用边界

| 策略 | 关键实现 | 失败语义 | 什么时候用 |
| --- | --- | --- | --- |
| Failfast | `select` 一次 → `invoke`，`catch` 包成 `RpcException` | 立即失败 | 下单、扣款等**非幂等写** |
| Failsafe | `catch (Throwable)` → `AsyncRpcResult.newDefaultAsyncResult(invocation)` | 静默成功（空结果） | 打点、审计；**必须配监控** |
| Failback | `addFailed` 进 `HashedWheelTimer`，每 5s（`RETRY_FAILED_PERIOD`）重试；次数读 `retries`（默认 3），`failbacktasks`（默认 100）是时间轮并行补偿任务数 | 立即返回空，后台补 | 消息最终一致、缓存同步 |
| Forking | `forks`（默认 2）个线程并发 `invoke`，`ref.poll(timeout)` 取第一个 | 全部失败才抛 | 幂等读、P99 敏感；**不要用于写** |
| Broadcast | 遍历全部，`broadcast.fail.percent`（0~100，默认 100）控制何时抛 | 逐个执行，取最后一个结果 | 刷新本地缓存、广播配置 |
| Available | 遍历找第一个 `isAvailable()` | 全不可用抛 `No provider available` | 双机主备 |
| Mergeable | 无 `merger` 退化为「选一个可用的」；有则按 group 并行调用后合并 | 合并失败抛 | 多分组结果归并 |

**Mergeable 的两个细节**：① 按 `serviceKey`（含 group）区分结果，**每个 group 至少要有一个实例**；② 合并函数由 `merger` 指定（`.方法名` 表示调用返回类型上的方法），**必须与顺序无关**，否则结果不稳定。**Broadcast 的坑**：返回值只取最后一次，前面结果被丢弃，适合副作用型调用（刷缓存），不适合收集所有节点返回值。

### 4.4 重试 × 超时 × 负载均衡的叠加

**结论**：默认 `enable-timeout-countdown=false`，重试不是「共享一个预算」，而是**每次尝试都重新拿完整 `timeout`**：总耗时上界 `(retries+1) × timeout`，服务端最多 3 份请求；只有开启 countdown，才按链路剩余预算递减，后面的尝试可能一开始就 `TIMEOUT_TERMINATE`。

```text
timeout=1000ms，retries=2，未开 countdown（默认）
t=0     发往 A（完整 1000ms）
t=1000  A 超时（RpcException）→ 换 B，重新计 1000ms
t=2000  B 超时 → 换 C，再 1000ms
t≈3000  三次都失败，抛最后一次异常（用户等约 3s）
服务端：A 可能在 t=1500 处理完（结果被丢弃），B、C 各执行一次
```

若某次返回的是 `TIMEOUT_TERMINATE` **失败 `Result`**，Failover 不捕获、不重试，直接返回给上层。

| 叠加项 | 公式/表现 | 缓解 |
| --- | --- | --- |
| 链路放大 | 每跳 `retries+1`：两跳 9 倍、三跳 27 倍 | 只在一层重试；下游 `retries=0` |
| 超时预算 | 默认 `(retries+1) × timeout`；开 countdown 才递减 | 上游超时 > 下游总预算；用 deadline 逐跳扣减 |
| 写接口重复 | 超时≠失败，请求可能已执行 | `retries=0` + 幂等键（见 [治理与可靠性](governance-and-reliability.md)） |
| LB 重复选中 | `invoked` 只排优先序，实例少时仍重复 | 靠幂等兜底 |
| 慢节点放大 | 随机/轮询不感知负载，重试继续打慢节点 | leastactive/shortestresponse + 熔断 |

**追问：重试会不会打到同一台？** 会（见 4.2 的 `cluster.sticky`/`availablecheck`/`reselectCount`）。`reselect` 在「全部实例都被调用过」时会回查 `selected` 中仍可用的实例（源码第 288~303 行）；实例数少于 `retries+1` 时重复是必然的。

---

## 5. 负载均衡：六种算法的 Dubbo 实现

### 5.1 接口、扩展名与选择时机

**结论**：`LoadBalance` 是 SPI 扩展，3.3 的绑定只有六个：`random`（默认）、`roundrobin`、`leastactive`、`consistenthash`、`shortestresponse`、`adaptive`。策略在**每次 `invoke`** 时由 `initLoadBalance` 从 URL 读取，方法级优先。

| 扩展名 | 实现类 | 感知实时负载 | 有状态 |
| --- | --- | --- | --- |
| `random` | `RandomLoadBalance` | 否（只看权重） | 无 |
| `roundrobin` | `RoundRobinLoadBalance` | 否 | 有（每方法每实例 current） |
| `leastactive` | `LeastActiveLoadBalance` | 是（活跃数） | 依赖 `RpcStatus` 全局计数 |
| `shortestresponse` | `ShortestResponseLoadBalance` | 是（窗口 RT × 并发） | 有（`SlideWindowData`） |
| `consistenthash` | `ConsistentHashLoadBalance` | 否 | 有（虚拟节点环） |
| `adaptive` | `AdaptiveLoadBalance` | 是（P2C + 负载指标） | 依赖 `AdaptiveMetrics` |

```java
@DubboReference(
    loadbalance = "leastactive",
    methods = @Method(name = "queryStock", loadbalance = "roundrobin")
)
```

**边界**：`initLoadBalance` 取**第一个 Invoker 的 URL**；多应用实例混在一起时，第一个实例的参数决定全局策略，要按实例区分只能拆接口或换注册中心。

### 5.2 Random：加权随机与两条快路径

**结论**：Random 最简单也最稳——**权重前缀和 + 一个随机数**。3.2.6 还加了两条优化：权重全同则直接均匀随机；实例数 > 4 时用二分查找定位。

```java
// RandomLoadBalance#doSelect（3.2.6，第 56~105 行，简化）
if (!needWeightLoadBalance(invokers, invocation)) return invokers.get(ThreadLocalRandom.current().nextInt(length));
int[] weights = new int[length]; int totalWeight = 0;          // 前缀和
for (int i = 0; i < length; i++) { totalWeight += getWeight(invokers.get(i), invocation); weights[i] = totalWeight; }
int offset = ThreadLocalRandom.current().nextInt(totalWeight);  // length > 4 时用 binarySearch
```

手算：A=5、B=1、C=1，前缀和 `[5, 6, 7]`，`offset ∈ [0,7)`——0~4 选 A（5/7）、5 选 B（1/7）、6 选 C（1/7）。

**边界/代价**：

- **慢节点持续吃流量**：权重不变，慢节点请求越堆越多，直到超时触发重试（重试又可能回到它）。
- **权重 0 不是「绝对不选」**：0 权重不贡献 `totalWeight`，正常不被选中；但**所有实例都为 0 时退化为均匀随机**。彻底摘流量请用 `disabled=true` 覆盖规则或注册中心下线。
- 随机数用 `ThreadLocalRandom` 无锁；`sameWeight` 通过「前缀和是否等于 `weight×(i+1)`」判断，省一次遍历。

### 5.3 RoundRobin：平滑加权轮询的 Dubbo 版

**结论**：`RoundRobinLoadBalance` 沿用 Nginx 平滑加权轮询的思想（算法推导见 [RPC 与服务治理](../../../distributed-systems/rpc-and-service-governance.md) 第 5.3 节），状态存放在**消费端进程内**：每个 `serviceKey.method` 一张 Map，每个实例一个 `WeightedRoundRobin(current)`。

```java
// RoundRobinLoadBalance#doSelect（3.2.6，第 92~131 行，简化）
String key = invokers.get(0).getUrl().getServiceKey() + "." + methodName;
ConcurrentMap<String, WeightedRoundRobin> map = methodWeightMap.computeIfAbsent(key, k -> new ConcurrentHashMap<>());
for (Invoker<T> invoker : invokers) {
    String id = invoker.getUrl().toIdentityString();          // 实例身份（含关键参数）
    int weight = getWeight(invoker, invocation);
    WeightedRoundRobin wrr = map.computeIfAbsent(id, k -> new WeightedRoundRobin(weight));
    if (weight != wrr.getWeight()) wrr.setWeight(weight);      // 权重变了：current 归零
    long cur = wrr.increaseCurrent();                           // current += weight
    if (cur > maxCurrent) { maxCurrent = cur; selected = invoker; selectedWRR = wrr; }
}
selectedWRR.sel(totalWeight);                                   // current -= totalWeight
```

手算 A=5、B=1、C=1（total=7），连续 7 次：

| 轮次 | 累加后 current (A,B,C) | 选中 | 选中后 |
| --- | --- | --- | --- |
| 1 | (5,1,1) | A | (-2,1,1) |
| 2 | (3,2,2) | A | (-4,2,2) |
| 3 | (1,3,3) | B | (1,-4,3) |
| 4 | (6,-3,4) | A | (-1,-3,4) |
| 5 | (4,-2,5) | C | (4,-2,-2) |
| 6 | (9,-1,-1) | A | (2,-1,-1) |
| 7 | (7,0,0) | A | (0,0,0) |

序列 `A A B A C A A`：比例精确（5:1:1），A 最多连续 2 次——「平滑」的含义是高权重节点**均匀地多**，而非**集中地多**。

实现细节：Map 按 `serviceKey.method` 隔离，实例 key 用 `url.toIdentityString()`（参数变化生成新 key，旧 key 靠 `RECYCLE_PERIOD` 60s 清理）；权重变化时 `setWeight` 把 `current` 归零，短期比例抖动；清理只在 `invokers.size() != map.size()` 时触发；并发靠 `ConcurrentHashMap` + `AtomicLong`，单实例内仍有 CAS 竞争。

**边界**：轮询状态是**每消费端进程独立**的，10 个消费端各有 current 值；合起来比例正确，但「全局第 N 次请求落第 N%k 台」不成立，权重差异大时实际分布有秒级偏差。

### 5.4 LeastActive：活跃数最少者优先

**结论**：遍历全部实例，用 `RpcStatus.getStatus(invoker.getUrl(), methodName).getActive()` 取活跃数，选出最小活跃集；并列时按权重随机。它把实时负载引入选址，能自动避开正在被慢请求占用的节点。

**必须知道的前提（高频盲点）**：3.2.6 源码里，`RpcStatus` 的 `active`/`succeeded`/`succeededElapsed` **只由两个 Filter 维护**——消费端 `ActiveLimitFilter`（配了 `actives` 才激活）与提供端 `ExecuteLimitFilter`（配了 `executes` 才激活）。**没配 `actives` 时所有实例 active 都是 0，LeastActive 退化为权重随机**。

| 现象 | 原因 | 处理 |
| --- | --- | --- |
| 配了 leastactive 但流量像 random | 未配 `actives`，活跃数恒 0 | 消费端加 `actives=100`（或接受退化） |
| 活跃数偏低 | 每个消费端只统计**自己发出的**在途请求 | 多消费端是局部视图，不是全局负载 |
| 长尾误判 | 一个慢请求占用 active，实例被长期避开 | 期望行为；但超时后 active 才释放，释放延迟造成短暂偏差 |

**适用**：实例能力不均、有明显慢请求的服务。**不适用**：QPS 极低（活跃数长期 0/1）、实例很少。

### 5.5 ShortestResponse：按「预估响应时间」选

**结论**：用「**滑动窗口内平均成功 RT × (活跃数 + 1)**」估算响应时间，选最小者。相比 LeastActive 只看并发，它把「这个实例本身多快」也纳入考量。

```java
// ShortestResponseLoadBalance#doSelect（3.2.6，第 99~169 行，简化）
long estimate = slideWindowData.getEstimateResponse();   // avgElapsed * (active + 1)

// SlideWindowData#getEstimateResponse（第 92~95 行）
public long getEstimateResponse() {
    int active = rpcStatus.getActive() + 1;
    return getSucceededAverageElapsed() * active;
}
```

机制：窗口默认 30s（`SHORTEST_RESPONSE_SLIDE_PERIOD`），到期用共享线程池**异步** `reset()` 记新基线、不阻塞调用；数据来自 `RpcStatus` 的 `succeeded`/`succeededElapsed`（只统计成功）；并列时按权重随机。

**边界/代价**：

- **冷启动无数据**：窗口内 `succeed == 0` 时平均 RT 为 0，estimate 为 0，新实例会被误判「最快」而瞬间吃满流量——**这不是预热效果**，必须配合 `warmup` 或其他慢启动保护，否则新实例刚上线就被打满。
- **失败不计数**：一直失败的实例 RT 统计为 0，会被误判为「最快」，必须与熔断/可用性检查配合。
- **统计偏差**：`succeededElapsed` 同样依赖 Filter（与 5.4 同一前提），未配 `actives`/`executes` 时窗口为空，**退化为纯随机**。

**适用**：实例能力差异大、RT 分布差异明显的读服务。**不适用**：对尾延迟极敏感（它优化加权平均，不是 P99）。

### 5.6 ConsistentHash：同参数落到同实例

**结论**：把「调用参数」映射到哈希环，顺时针找第一个虚拟节点，保证**同一组参数总落同一实例**。默认取第 0 个参数做 key，`hash.nodes` 控制虚拟节点数（默认 160），`hash.arguments` 指定参与哈希的参数下标。

**机制**：`ConsistentHashSelector` 为每个实例生成 160 个虚拟节点：对 `address + i` 做 MD5，每个 digest 取 4 段拼成 4 个环点放进 `TreeMap`；选点时对参数 key 做 MD5，取 `ceilingEntry`（找不到则 `firstEntry`）。`hash.nodes` 控制虚拟节点数，`hash.arguments` 用逗号分隔参数下标（默认 `0`）；环在 `invokers.hashCode()` 变化时重建（O(n×40) 次 MD5，实例频繁上下线时是成本）。

| 参数 | 默认 | 含义 | 调优 |
| --- | --- | --- | --- |
| `hash.nodes` | 160 | 每实例虚拟节点数 | 实例少时调大（320）让环更均匀；多时 160 够 |
| `hash.arguments` | `0` | 参与哈希的参数下标，可写 `0,1` | 只选**稳定且区分度高**的参数（userId/orderId） |

**边界/代价**：

- **扩容漂移**：新增一台，约 `1/(n+1)` 的 key 迁移；虚拟节点只让分布更均匀，**迁移不可避免**，有状态服务需「读旧写新」或双读。
- **参数 `toString` 必须稳定**：默认 `String.valueOf(arg)`，参数是没重写 `toString` 的对象（默认含 identity hash）时**每次 key 都不同，哈希退化为随机**。
- **null 参数被跳过**（`toKey` 里 `if (i >= 0 && args != null && i < args.length)`），全为 null 时 key 为空串，**所有请求落到同一节点**——「一个参数没传打崩单机」的经典事故。
- **不适合无状态均匀分流**：目标是「同 key 同节点」，不是「均匀」。

### 5.7 Adaptive / P2C：两次随机取轻者

**结论**：`adaptive` 的骨架是 **P2C**：`AdaptiveLoadBalance#selectByP2C` 随机取两个实例（第二个用错位映射保证不重复），比较负载指标，选轻的；相等时按权重随机兜底。

P2C 的数学结论（最大负载从 `O(log n / log log n)` 降到 `O(log log n)`）见 [RPC 与服务治理](../../../distributed-systems/rpc-and-service-governance.md) 第 5.5 节。**Dubbo 侧要点**：负载值来自 `AdaptiveMetrics#getLoad(serviceKey, weight, timeout)`，依赖实例上报指标，**缺失或失真时退化为随机**；3.3 的 SPI 绑定只有 `adaptive`，文档里的 `p2c` 不是独立绑定。

### 5.8 选型表与版本差异

| 场景 | 推荐 | 理由 |
| --- | --- | --- |
| 通用无状态服务 | `random` | 简单、无状态、权重可表达性能差异 |
| 实例性能一致、要严格比例 | `roundrobin` | 平滑、比例精确 |
| 有慢请求、实例能力不均 | `leastactive`（配 `actives`） | 避开在途请求多的节点 |
| RT 差异大、压平均延迟 | `shortestresponse` | 用历史 RT 做估计 |
| 同 key 固定落点 | `consistenthash` | 本地缓存/分片 |
| 大规模、指标可观测 | `adaptive` | 两次采样近似全局最优 |

| 项 | 2.7 | 3.x |
| --- | --- | --- |
| 内置策略 | random / roundrobin / leastactive / consistenthash / shortestresponse（2.7.7+） | 增加 `adaptive`（P2C 骨架） |
| 路由模型 | `Router` + `RouterChain`，`isRuntime=false` 时按列表缓存结果 | `StateRouter` 链 + 主备双链，位图运算，每次调用都路由 |
| 条件路由前缀 | `consumer.`/`provider.` 有方向语义 | 前缀被剥离，无方向语义 |
| Failover 重试次数 | 仅 URL 参数 | 支持 `RpcContext` 附件临时覆盖 |
| 亲和路由 | 无 | 3.3.6 新增 `affinity` |

**未核验**：`RandomLoadBalance#needWeightLoadBalance` 快路径与 `RECYCLE_PERIOD` 清理**从哪个 3.x 小版本引入未逐版本核对**；2.7 是否已有同样优化未核验。

---

## 6. 预热与权重：新实例为什么先吃少量流量

### 6.1 权重的三个来源

**结论**：权重最终都变成 URL 上的 `weight`（默认 100），优先级「**方法级 > 接口级 > 默认**」，来源有三：**提供者配置**（`@DubboService(weight = 200)`，注册时写进 URL）、**消费端覆盖**（`@DubboReference(parameters = {"weight", "50"})`，合并 URL 时覆盖）、**动态覆盖**（配置中心 `configurators` 规则，推送后合并并重建 Invoker）。

**边界**：`weight` 是方法级参数（`url.getMethodParameter(method, "weight", 100)`），同一实例可对不同方法设不同权重；但改权重意味着**换一个 URL 的 Invoker**（2.2 的缓存 key），不是给现有 Invoker 改字段。

### 6.2 预热：从 1 爬到 weight

**结论**：实例刚启动时 JIT 未编译、连接池未建满、缓存为空，直接满权重会被打垮。Dubbo 按 `uptime / (warmup / weight)` 线性爬坡，结果夹在 `[1, weight]`：`AbstractLoadBalance#getWeight` 从 Invoker URL 取 `timestamp` 与 `warmup`（默认 600000ms），算出 uptime 后交给 `#calculateWarmupWeight`；`uptime < 0`（时钟回拨/未来时间戳）直接返回 1，`weight <= 0` 则跳过预热。

手算：`weight=200`、`warmup=600000ms`、启动 1 分钟：`ww = 60000 / (600000/200) = 20`（满权重 1/10）；5 分钟得 100，10 分钟得 200，之后不再爬。

| 事实 | 含义 |
| --- | --- |
| 默认 `warmup=600000`（10 分钟） | 与「真正热起来」无强绑定，JIT/缓存慢的服务应调大 |
| `uptime < 0` 返回 1 | 生产/消费时钟不一致时可能长期以权重 1 服务 |
| 权重夹在 `[1, weight]` | 预热期**不会完全没流量**，至少 1 |
| 权重 0 不走预热 | 直接返回 0 |

**边界**：`timestamp` 来自提供者 URL，消费端用本机时钟相减——**跨机时钟偏差直接扭曲预热曲线**；容器内时间被回拨几分钟时，新实例会长时间权重为 1。**实践**：预热是发布流水线的一环——「摘流量 → 停旧 → 起新 → 等预热 → 接流量」，比只依赖 `warmup` 可靠。

### 6.3 权重为 0 的含义

**结论**：`weight=0` 的语义是「**不参与加权**」，不是「绝对不选」——有正权重实例时不会被选中；全部为 0 时 Random 退化为均匀随机，RoundRobin 的 `totalWeight=0` 也使 current 全为 0、退化为「取第一个」。

| 想要的语义 | 正确做法 |
| --- | --- |
| 临时摘一台流量 | 配置中心下发 `disabled=true` 覆盖规则（`toInvokers` 里 `disabled` 时不 refer），或注册中心下线 |
| 降权但保留兜底 | `weight=1`（仍可能被选中，概率极低） |
| 完全停用 | 停进程 / 反注册；不要用 `weight=0` |

---

## 7. 动态调整：权重、上下线、规则热更新

### 7.1 运行时改权重

**结论**：两条路——**配置中心覆盖规则**（推荐）与**注册中心重新注册**（粗暴）。前者不重启，后者要求提供者重新上报 URL。

```yaml
# 配置中心 override 规则（dubbo-admin「动态配置」）
configVersion: v3.0
scope: application
key: order-provider
enabled: true
configs:
  - side: provider
    parameters: { weight: "50" }
```

| 路径 | 机制 | 生效延迟 | 风险 |
| --- | --- | --- | --- |
| 配置中心覆盖 | 规则推送 → `refreshOverrideAndInvoker` → URL 变 → 重建 Invoker | 一次推送（通常 < 1s） | 重建 Invoker 会短暂断连 |
| 提供者重新注册 | 改配置重启或调注册中心 API | 取决于注册中心 | 重启有损；旧 URL 可能并存 |
| QOS `offline`/`online` | `BaseOffline#offline` 只调 `registry.unregister`（`online` 反向 `register`），不断连、不 unexport；`disabled` 覆盖是另一条路径 | 立即 | 在途请求与连接仍在，需配合优雅停机 |

**边界**：改权重后 `RoundRobinLoadBalance` 会把该实例 `current` 归零（5.3），短期比例抖动；`RandomLoadBalance` 无状态，下一次调用即生效。

### 7.2 上下线：Directory 视角

**结论**：从消费端看，「上线」= 列表多一个 `isAvailable()` 的 Invoker；「下线」= 列表少一个。**摘流量的最佳位置是注册中心（反注册）**，其次是 `disabled` 覆盖规则，最后才是进程退出。优雅上线是「启动 → 本地 export/注册（URL 带 `timestamp`）→ 消费端在 `AbstractLoadBalance#getWeight` 里按 `warmup` 逐步加权」，不存在「先预热再注册」的窗口；优雅下线是「反注册 → 等 `timeout` 窗口 → 停服务」，新调用不再选它、在途请求靠窗口完成；直接 kill 则要等推送/心跳过期，期间失败靠重试兜底。

**边界**：`destroyUnusedInvokers` 立即销毁，不等待在途请求；真正的优雅只能靠发布系统控制「先反注册、后停进程」的时间差。K8s 里尤其容易踩：Pod 收到 SIGTERM 后若立刻停服务而注册中心还没推送，消费端会持续打过来——`preStop` 里先反注册并 sleep 一个超时窗口是标准做法。

### 7.3 路由规则热更新

**结论**：条件/标签/脚本/Mesh/亲和路由的规则更新都是「**替换 volatile 规则对象**」，路由链不重建；解析失败时保留旧规则或直接忽略，**不会让调用中断**：标签记 `CLUSTER_TAG_ROUTE_INVALID`，条件抛 `ParseException` 后忽略，脚本记 `CLUSTER_SCRIPT_EXCEPTION`，亲和抛 `IllegalArgumentException("Illegal affinity rule!")`。

**排障三步**：① 开 `RouterSnapshot` 看每级路由的输入/输出；② 看 `Empty return. Reason` / `Directly return. Reason`；③ 用 `dubbo-admin` 规则预览确认规则是否推到了这个消费端。

---

## 8. 边界与代价：放大效应、统计偏差与爆炸半径

### 8.1 重试 × 负载均衡的放大效应

**结论**：重试与 LB 是**乘法关系**。一次「慢」被重试放大成 N 次请求，LB 若仍选到同一批慢节点，放大就变成雪崩。

| 组合 | 放大 | 典型表现 |
| --- | --- | --- |
| Failover(2) × 两跳 | 9（三跳 27） | 下游只是慢，被重试打成不可用 |
| Forking(2) × 高 QPS | 2 | P99 下降，但吞吐与连接数翻倍 |
| Failback × 持续故障 | 每 5s 重试，默认 3 次 | 时间轮任务堆积，内存上涨 |
| 一致性哈希 × 扩容 | `1/(n+1)` 的 key 迁移 | 迁移期缓存击穿、RT 抖动 |

**缓解**：只在一层重试（通常入口层）、下游 `retries=0`、重试预算（全局限额）、熔断联动，详见 [治理与可靠性](governance-and-reliability.md) 与 [RPC 与服务治理](../../../distributed-systems/rpc-and-service-governance.md) 第 6 章。

### 8.2 Forking 的资源消耗

**结论**：`forks=2` 不是「多一条命」，而是「**每次调用多占一个线程 + 一条连接 + 一份服务端处理**」：每次调用提交 `forks` 个任务到共享池，连接与在建连接数上升，服务端同一逻辑请求被处理 `forks` 次，CPU 与下游依赖压力翻倍；结果只取第一个成功，其余丢弃，**写操作会产生重复副作用**。线程池被占满时还会反噬其他调用。

### 8.3 一致性哈希的扩容漂移

**结论**：一致性哈希解决「扩容时尽量少迁移」，不是「不迁移」。新增一台，平均 `1/(n+1)` 的 key 换主人（3→4 台约 25%，10→11 台约 9%）；虚拟节点只让分布更均匀，不减少迁移量。扩容仍应**增实例**（权重不增加总容量），一致性哈希下用双读/预热/分批迁移降低漂移，权重只适合临时再平衡。

**边界**：`ConsistentHashSelector` 在 `invokers.hashCode()` 变化时重建，**列表顺序变化也会触发**（`List.hashCode` 对顺序敏感）；注册中心推送顺序不稳定时环会被无谓重建，这是「key 分布偶尔跳变」的隐蔽原因。

### 8.4 LeastActive / ShortestResponse 的统计偏差

| 偏差来源 | 表现 | 缓解 |
| --- | --- | --- |
| 只在配了 `actives`/`executes` 时才有计数 | 活跃数恒 0，退化为随机 | 显式配置，监控里确认指标非零 |
| 消费端局部视图 | N 个消费端各自统计，可能同时指向同一台 | 接受偏差；用 P2C 降低共振 |
| 长尾请求 / 只统计成功 | 慢请求长期占用 active；失败实例 RT 看起来最快 | 合理 `timeout`；与熔断联动 |
| 窗口重置有延迟 | 故障后指标恢复慢（最长一个窗口 30s） | 接受，或缩短 `slidePeriod` |

### 8.5 路由规则的爆炸半径

**结论**：路由是**全局开关**，一条规则可影响整个服务的所有调用。`force=true` + 写错 `then` 等于「全量 404」；标签回退写错等于「灰度流量打到生产」。

| 风险 | 触发条件 | 后果 | 防护 |
| --- | --- | --- | --- |
| `force=true` + 空结果 | then 写错/目标实例全挂 | 全服务 `NO_INVOKER` | 默认 `force=false`；变更前预览；备回滚规则 |
| 脚本异常 | 语法错/引擎缺失 | 规则被忽略，**表现为「没生效」** | 灰度环境先验证 |
| 亲和 `ratio` 过高 | 实例缩容 | 频繁放弃亲和，等于没配 | `ratio` 取 20~40 |
| Mesh 与 SDK 双重重试 | 两边都配 retries | 流量平方级放大 | 只保留一层重试 |

### 8.6 什么时候不该改默认值

**结论**：默认 `failover + random + retries=2` 是「读多写少、实例充足」的合理起点。**没有幂等保障时不要调大 `retries`，实例少于 3 台时不要迷信 Failover**——它只会在两台之间来回重试。读接口且实例 ≥ 3 可保持默认（必要时 `retries=1` 控延迟上界）；写接口 `retries=0` 或 `failfast` + 幂等；旁路用 `failsafe` + 丢失率监控；多分组聚合用 `mergeable`（每组至少一个实例）；缓存刷新用 `broadcast`；延迟极敏感读用 `forking`（实例充足）或 `shortestresponse`。

---

## 9. 高频追问集

**Q1：平滑加权轮询怎么算？和 Nginx 一样吗？**
一样的思想：每轮 `current += weight`，选最大者，选中后 `current -= totalWeight`。Dubbo 的差异在状态位置——每个消费端进程内、按 `serviceKey.method` 一张 Map，实例 key 用 `url.toIdentityString()`，权重变化时 `current` 归零。A=5/B=1/C=1 的序列是 `A A B A C A A`。

**Q2：一致性哈希解决什么？扩容漂移多少？**
解决「同一 key 固定落同一实例」，用于本地缓存、会话、分片。扩容 n→n+1 时约 `1/(n+1)` 的 key 迁移；虚拟节点（默认 160/实例）只改善均匀度。参数 `toString` 不稳定或为 null 时退化为随机/单点。

**Q3：为什么默认 Failover？`retries` 默认几次？**
默认 `failover`、`retries=2`（**不含首次**，最多 3 次）。它在「偶发抖动/单实例故障」下性价比最高；但写接口危险——超时≠失败，重试可能重复执行，应 `retries=0` 或 `failfast` + 幂等。

**Q4：重试会不会打到同一台？**
会。`reselect` 在「全部实例都被调用过」时会回查已选集合中仍可用的实例（`AbstractClusterInvoker#reselect` 第 288~303 行）；实例数 ≤ `retries+1` 时重复是必然的。

**Q5：Router 和 LoadBalance 的区别？**
Router 做减法（哪些不允许被选中），LoadBalance 做选择（允许的里选哪一个）。Router 能看到 Invocation 参数/附件；LoadBalance 一般只看权重与实时指标。

**Q6：配了 leastactive 流量还是像随机？**
`RpcStatus` 的 active 计数只由 `ActiveLimitFilter`（消费端 `actives`）与 `ExecuteLimitFilter`（提供端 `executes`）维护；没配 `actives` 时所有实例 active=0，LeastActive 退化为权重随机。

**Q7：Failover 哪些异常不重试？**
只有业务异常（`RpcException#isBiz()`，code=3）不重试；同步抛出的异常会重试，而 `timeout <= 0` 返回的 `TIMEOUT_TERMINATE` 是失败 `Result`，Failover 不捕获、直接终止。

**Q8：标签路由找不到灰度实例会怎样？**
默认回退到「不带任何标签」的实例（FAILOVER 分支）；`force.use.tag=true`（附件 `dubbo.force.tag`）时直接失败。标签经附件 `dubbo.tag` 传递，`RpcContext` 是 ThreadLocal，异步线程要显式透传。

**Q9：条件路由的 `force` 有什么用？**
`force=false`（默认）时空结果回退全量，写错最多「不生效」；`force=true` 时空列表原样返回，上层抛 `NO_INVOKER`——**一次笔误可让整个服务不可用**。

**Q10：Affinity Router 和一致性哈希有什么区别？**
Affinity 是「按 URL 参数把请求粘到某一**类**实例」，结果是子集，子集内仍由 LB 选一台，命中比例低于 `ratio%` 会回退全量；一致性哈希是「按调用参数粘到某一**台**」，结果是单个 Invoker，扩容会漂移。

---

## 10. 参考资料

**官方文档与源码**

- [Dubbo 集群容错](https://cn.dubbo.apache.org/zh-cn/overview/mannual/java-sdk/advanced-features-and-usage/service/fault-tolerent-strategy/)（8 种策略定义）
- [Dubbo 负载均衡](https://cn.dubbo.apache.org/zh-cn/overview/mannual/java-sdk/advanced-features-and-usage/service/load-balance/)（6 种策略与配置）
- [Dubbo 路由规则](https://cn.dubbo.apache.org/zh-cn/overview/mannual/java-sdk/advanced-features-and-usage/traffic-management/)（条件/标签/脚本/Mesh）
- [apache/dubbo 3.3 分支](https://github.com/apache/dubbo/tree/3.3)、[3.3.6 发布说明](https://github.com/apache/dubbo/releases/tag/dubbo-3.3.6)（Affinity Router）

**本文源码锚点**（除注明外按本地 3.2.6 源码逐行核对）

- 集群入口：`AbstractClusterInvoker#invoke` / `#select` / `#doSelect` / `#reselect` / `#initLoadBalance` / `#checkInvokers` / `#invokeWithContext`
- 容错：`FailoverClusterInvoker#doInvoke` / `#calculateInvokeTimes`、`FailbackClusterInvoker#addFailed`、`ForkingClusterInvoker#doInvoke`、`BroadcastClusterInvoker#doInvoke`、`AvailableClusterInvoker#doInvoke`、`MergeableClusterInvoker#doInvoke`
- 路由：`RouterChain#buildSingleChain` / `#setInvokers`、`SingleRouterChain#simpleRoute`、`ConditionStateRouter#init` / `#doRoute`、`TagStateRouter#notify` / `#doRoute`、`ScriptStateRouter#doRoute`
- Directory：`RegistryDirectory#notify` / `#refreshOverrideAndInvoker` / `#refreshInvoker` / `#toInvokers` / `#destroyUnusedInvokers`
- 负载均衡：`AbstractLoadBalance#getWeight` / `#calculateWarmupWeight`、`RandomLoadBalance#doSelect`、`RoundRobinLoadBalance#doSelect`、`LeastActiveLoadBalance#doSelect`、`ShortestResponseLoadBalance#doSelect`、`ConsistentHashLoadBalance#ConsistentHashSelector`、`RpcStatus#getStatus`、`ActiveLimitFilter#invoke`、`ExecuteLimitFilter#invoke`

**3.3 核对项**：`AffinityStateRouter`/`AffinityStateRouterFactory`（`router.affinity`）、`FailoverClusterInvoker` 与 3.2.6 一致。

**未核验项**：3.3 的 `AdaptiveLoadBalance#selectByP2C` 与 3.2.6 的一致性（只核对 `AdaptiveMetrics` 调用骨架）；`RpcStatus` 计数在 3.3 是否新增其他入口（本次只在 3.2.6 全量搜到两个 Filter）。

**兄弟专题**：[架构分层与核心对象模型](architecture-and-core-model.md)、[SPI 与扩展机制](spi-and-extension.md)、[服务暴露与引用](service-export-and-reference.md)、[协议、传输与线程模型](protocol-transport-and-thread-model.md)、[序列化与编解码](serialization-and-codec.md)、[Triple 与跨语言](triple-and-cross-language.md)、[注册中心与服务发现](registry-and-service-discovery.md)、[治理与可靠性](governance-and-reliability.md)、[可观测性与运维调优](observability-ops-and-tuning.md)、[生态演进与选型](ecosystem-evolution-and-selection.md)

---

## 附：一页速记

1. 集群四问：**Directory 有哪些 → Router 哪些能用 → LoadBalance 选谁 → Cluster 失败怎么办**；Router 在 Directory 内部。
2. `AbstractClusterInvoker#invoke` = `list` → `checkInvokers` → `initLoadBalance`（第一个 Invoker 的方法级参数）→ `doInvoke`；空列表抛 `NO_INVOKER_AVAILABLE_AFTER_FILTER`。
3. `RegistryDirectory` 一次推送：分类 → 合并覆盖 → `toInvokers`（URL 命中缓存则复用）→ 销毁多余；空列表复用缓存，`empty://` 才清空。
4. 3.x 路由是 `StateRouter` 链（mock -100 → mesh -50 → tag 100 → condition 140/145/150 → script 200），主备双链切换，每次调用都跑，`isRuntime` 缓存语义已废弃。
5. 条件路由 `when => then`，`consumer.`/`provider.` 前缀在 3.x 被剥离；`force=true` + 空结果 = 全服务不可用。
6. 标签路由用附件 `dubbo.tag`；无匹配时回退无标签实例，`force.use.tag` 才硬隔离。
7. 默认 `failover` + `retries=2`（最多 3 次）；业务异常 `isBiz` 不重试；实例不足时重试必然重复。
8. 六种 LB：random（默认）、roundrobin（平滑加权）、leastactive（活跃数，需配 `actives`）、shortestresponse（窗口 RT×并发）、consistenthash（160 虚拟节点）、adaptive（P2C）。
9. 权重默认 100，预热默认 10 分钟，`ww = uptime / (warmup/weight)` 夹在 `[1, weight]`；`weight=0` 是「不参与加权」，全 0 时退化为均匀。
10. 放大效应：每跳 `retries+1`，两跳 9 倍、三跳 27 倍；Forking 流量×forks；一致性哈希扩容漂移 `1/(n+1)`。
11. 排障先定段位：空列表看 `RouterSnapshot` 与 `Empty return. Reason`；选中异常看 `isAvailable` 与 `invoked`；慢则确认 LB 统计是否有数据。
12. 灰度用标签；条件路由默认 `force=false`（空结果回退全量，安全），`force=true` 才硬失败；参数/租户粘性用一致性哈希或 Affinity；**重试只留一层**。

> 一句话：**集群层不是「选一台机器」那么简单，它是用四个可替换的工位，把动态拓扑、发布策略与故障自愈表达成一次可解释的选址——理解这四个工位的顺序与边界，就理解了 Dubbo 治理能力的大半。**

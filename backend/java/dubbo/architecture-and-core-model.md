# Dubbo 架构分层与核心对象模型：URL、Invoker 与一次调用的全链路

> 一句话概括：Dubbo 用十层逻辑分层，把一个 Java 接口调用拆成「代理 → 集群选址 → 协议编解码 → 网络传输 → 字节码分派」的可替换流水线；
> 而贯穿所有层的只有三样东西——**URL 携带全部配置、Invoker 承载全部调用、ScopeModel 划定全部生命周期**。本文沿着一次真实调用把这三条线走通，并说清每一层存在的理由、边界与代价。

预计阅读时间：大约 80 分钟

所属主题：[Dubbo 常见面试题总结](summary.md)

本文以 **Dubbo 3.3.x** 为基线（写作时最新为 3.3.7）。版本要点：3.3.6 引入 Affinity Router、方法级 TPS 限流、Mutiny 响应式与 Spring 6 安全插件；3.3.7 增加 JDK 25 支持并修复若干注册中心与超时问题（见 [3.3.6 发布说明](https://github.com/apache/dubbo/releases/tag/dubbo-3.3.6)、[3.3.7 发布说明](https://github.com/apache/dubbo/releases/tag/3.3.7)）。**JDK 基线仍是 Java 8**：官方发布说明只写了「Add JDK 25 support」，并没有「8–25 全线认证」的表述，面试时说「3.3.x 仍支持 Java 8，3.3.7 起可跑 JDK 25」比说「支持 8 到 25」更准确。

源码锚点用 `类名#方法名` 标注。逐行核对基于本地 3.2.6 源码树（携程分支），关键签名与 3.3 的差异单独注明；2.7 / 3.0 / 3.2 的差异也一并标注。未核验项会明确写出「未核验」。

---

## 0. 阅读路线

| 读者 | 建议阅读 | 关注点 |
| --- | --- | --- |
| 初级（1 年内） | 1.1、2.1、3.1~3.2、4.1、5.1、8.1 | Dubbo 是什么、十层叫什么、URL 长什么样、一次调用经过谁 |
| 中级（1~3 年） | 2.2、3.3~3.4、4.2~4.6、5.2~5.3、6.1~6.2 | 每层职责、方法级参数、Invoker 家族、源码逐跳、域模型 |
| 高级（3 年+） | 3.5、5.3~5.4、6.3~6.5、7 | URL 的代价、异步与线程切换、多应用隔离的坑、分层成本账 |
| 选型/架构 | 1.3~1.4、2.4、7.5 | 与 Spring Cloud/gRPC 的分工、模块化落地、什么场景不该用；选型细节见 [生态演进与选型](ecosystem-evolution-and-selection.md) |

目录：1 定位与能力全景 · 2 十层分层架构 · 3 URL 统一模型 · 4 核心对象与职责 · 5 一次调用的全链路 · 6 3.x 域模型 · 7 边界与代价 · 8 面试答法 · 9 高频追问集 · 10 参考资料

---

## 1. 定位与能力全景

### 1.1 一句话定位

**结论**：Dubbo 是「**以 Java 接口为契约、以 SDK 内置治理为特色**的 RPC 框架」，3.x 起扩展成「RPC + 服务治理 + 可观测 + 多语言接入」的微服务框架。

| 层次 | 问题 | Dubbo 的答案 |
| --- | --- | --- |
| 通信 | 怎么让远程调用写起来像本地方法 | 动态代理 + 序列化 + 自定义协议 + 长连接 |
| 治理 | 实例动态变化时发给谁、失败怎么办、怎么灰度 | 注册发现 + 路由 + 负载均衡 + 容错 + 限流熔断 |
| 可观测 | 调用慢在哪、错在哪、谁在调我 | Metrics + Tracing + Access Log + QOS |

**边界**：三层有依赖顺序——没有通信层，治理无从附着；没有治理层，RPC 只是更快的 HTTP 客户端。**把 Dubbo 当「性能更好的 Feign」只用第一层，却承担整套 SDK 的运维成本**，是最常见的错配。

### 1.2 能力矩阵

| 能力域 | 具体能力 | 入口/扩展点 |
| --- | --- | --- |
| 多协议 | `dubbo`（TCP 长连接）、`tri`（HTTP/2，兼容 gRPC）、`rest`、`injvm` | `Protocol` SPI |
| 多序列化 | Hessian2、Fastjson2、JDK、Protobuf（Triple） | `Serialization` SPI |
| 调用模型 | 同步、异步、单向、流式（Triple）、泛化调用 | `InvokeMode`、`GenericService` |
| 服务治理 | 注册发现、动态配置、条件/标签/脚本路由、负载均衡、六种容错、限流熔断、灰度 | `Registry`、`Router`、`LoadBalance`、`Cluster`、Filter |
| 可观测 | Prometheus/OTel Metrics、Tracing、Access Log、QOS | `MetricsCollector`、QosCommand |
| 扩展机制 | 20+ SPI 扩展点，支持 Adaptive/Activate/Wrapper | `ExtensionLoader`（见 [SPI 与扩展机制](spi-and-extension.md)） |

### 1.3 和 Spring Cloud、gRPC 的分工

| 维度 | Dubbo 3.3 | Spring Cloud（OpenFeign 路线） | gRPC |
| --- | --- | --- | --- |
| 契约 | Java 接口（jar 共享，编译期强约束） | 注解/OpenAPI（弱契约） | `.proto` IDL（多语言代码生成） |
| 默认协议 | dubbo 私有 TCP；Triple = HTTP/2 | HTTP/1.1 + JSON | HTTP/2 + Protobuf |
| 治理位置 | **SDK 内置**（注册/路由/容错/限流在进程内） | 组件拼装（LoadBalancer + Resilience4j） | 框架不管，交给 Mesh 或自建 |
| 多语言 | Java 为主，Triple 改善互通 | 任何语言可发 HTTP | 官方 10+ 语言 |
| 流式 | Triple 支持 | 需 SSE/WebSocket | 原生四种模式 |
| 典型场景 | Java 单语言、内部高频、要开箱治理 | Spring 生态、对外 API | 多语言、强契约、流式 |

**一句话分工**：对外/跨团队/浏览器 → REST；多语言内部高频、要流式 → gRPC；Java 单语言栈、要 SDK 级治理 → Dubbo。三者不互斥：Triple 就是 HTTP/2 + Protobuf，能与 gRPC 互通；常见架构是「Dubbo 做东西向，REST 做南北向」。选型见 [生态演进与选型](ecosystem-evolution-and-selection.md)，RPC 原理见 [RPC 与服务治理](../../../distributed-systems/rpc-and-service-governance.md)。

### 1.4 什么场景不该用 Dubbo

- **服务数很少（< 5）或团队很小**：模块化单体 + 进程内调用更便宜，引入 RPC 只会把「方法调用」变成「网络问题」；
- **对外 OpenAPI、浏览器直连**：HTTP/JSON 才是通用语言，Dubbo 的接口契约要求对方也有 Java jar；
- **多语言且非 Java 为主**：gRPC 的 IDL 与代码生成更省心；
- **已在 K8s + Mesh 上、只需基础流量治理**：治理可下沉 Sidecar，不必每个服务引 SDK。

**代价清单**：SDK 版本升级要推动所有业务方、注册中心/配置中心要运维、治理语义（超时/重试/路由）要团队统一理解、排障要懂调用链。**Dubbo 买的是「治理能力的下限」，付的是「平台化运维的上限」。**

---

## 2. 十层分层架构

### 2.1 十层总览

**结论**：Dubbo 把一次 RPC 拆成十层，**上层依赖下层、单向依赖**，每层都可被剥离后复用。

| # | 层 | 一句话职责 | 核心类/接口 |
| --- | --- | --- | --- |
| 1 | Service 服务层 | 你写的业务接口与实现，调用的起点与终点 | `OrderService` / `OrderServiceImpl` |
| 2 | Config 配置层 | 合并注解/XML/API/配置中心，产出 URL | `ServiceConfig`、`ReferenceConfig`、`DubboBootstrap` |
| 3 | Proxy 服务代理层 | 消费端生成接口代理，提供端生成可执行 Invoker | `ProxyFactory`、`InvokerInvocationHandler`、`AbstractProxyInvoker` |
| 4 | Registry 注册中心层 | 地址注册、订阅与动态变更 | `RegistryFactory`、`Registry`、`RegistryProtocol` |
| 5 | Cluster 路由层 | 把多个提供者伪装成一个 Invoker | `Directory`、`Router`、`Cluster`、`LoadBalance` |
| 6 | Monitor 监控层 | 调用次数/耗时/成功率的旁路统计 | `Monitor`、`MetricsCollector` |
| 7 | Protocol 远程调用层 | 服务暴露（export）与引用（refer），RPC 核心 | `Protocol`、`Invoker`、`Exporter` |
| 8 | Exchange 信息交换层 | 在传输层上封装 Request-Response、请求 ID、超时、心跳 | `Exchanger`、`ExchangeChannel`、`HeaderExchangeHandler` |
| 9 | Transport 网络传输层 | 抽象 Netty 等，管连接与单向消息 | `Transporter`、`Client`、`Server`、`Channel`、`Codec` |
| 10 | Serialize 序列化层 | 对象与字节互转 | `Serialization`、`ObjectInput`、`ObjectOutput` |

**记忆口诀：服配代注簇，监协换传序。**

这十个字还能再切一刀：**前五个（服配代注簇）管「调用语义与治理」，后五个（监协换传序）管「字节与连接」**。分界线在 Monitor/Protocol 之间——之上关心「发给谁、失败了怎么办」，之下关心「怎么变成字节、怎么传过去」。能说出这条分界线，比背名字高一个层次。

### 2.2 逐层职责与依赖方向

```mermaid
flowchart TD
    S["Service 服务层<br/>业务接口与实现（API）"]
    C["Config 配置层<br/>ServiceConfig / ReferenceConfig（API）"]
    P["Proxy 服务代理层<br/>ProxyFactory"]
    R["Registry 注册中心层<br/>Registry / RegistryFactory"]
    CL["Cluster 路由层<br/>Directory / Router / Cluster / LoadBalance"]
    M["Monitor 监控层<br/>Monitor / Metrics"]
    PR["Protocol 远程调用层<br/>Protocol / Invoker / Exporter"]
    E["Exchange 信息交换层<br/>Exchanger / Request / Response"]
    T["Transport 网络传输层<br/>Transporter / Channel / Codec"]
    SE["Serialize 数据序列化层<br/>Serialization"]

    S --> C --> P --> CL
    CL --> PR
    R -.->|"Cluster 桥接"| CL
    M -.->|"旁路埋点"| CL
    PR --> E --> T --> SE
```

实线是依赖/调用方向，虚线是旁路。**Registry 被 Cluster 桥接而不是 Cluster 的下层**：注册中心只提供地址列表，Cluster 才是消费地址的人；Monitor 更是旁路，丢了不影响主链路。

| 层（重点六层） | 关键机制与锚点 | 边界/代价 |
| --- | --- | --- |
| Proxy | `ProxyFactory#getProxy/getInvoker`、`InvokerInvocationHandler`、`AbstractProxyInvoker` | 只能拦接口方法；`Object` 方法被短路；官方承认「去掉 Proxy 也能跑」 |
| Registry | `RegistryProtocol` 装饰真实协议；`RegistryDirectory` 维护动态列表 | 不在调用路径上；分区时宁可保留过期地址（AP） |
| Cluster | `Cluster#join` → `AbstractClusterInvoker#invoke`（`list` → `initLoadBalance` → `doInvoke`） | 只在消费端存在；官方承认「去掉 Cluster 不影响其它层」 |
| Protocol | `export`/`refer`；`Protocol$Adaptive` 按 scheme 选实现 | 不管选址（Cluster）、不管请求配对（Exchange） |
| Exchange | `HeaderExchangeHandler#handleRequest`、`DefaultFuture` | 只关心一问一答，不关心 body 编码 |
| Transport | `Transporter`、`Channel`、`Codec`；默认 Netty 4 | 线程模型最易被忽视（IO 线程 vs 业务池） |

三处值得展开：

- **Proxy 两端不对称**：消费端 `getProxy` 生成接口代理；提供端 `getInvoker` 生成 `AbstractProxyInvoker`，把 `Invocation` 还原成「方法名 + 参数类型 + 参数值」交给 `Wrapper`。默认 Javassist，失败回退 JDK（`PROXY_FAILED` 日志），与 Spring AOP 同源，见 [代理模式](../../../design-patterns/proxy.md)。
- **Cluster 是装饰器**：`Cluster#join(Directory)` 返回的 `ClusterInvoker` 本身实现 `Invoker`，内部持有 `Directory`。官方原话是「加上或者去掉 Cluster 对其它层都不会造成影响，因为只有一个提供者时，不需要 Cluster」。
- **Protocol 是核心**：官方原话「只要有 Protocol + Invoker + Exporter 就可以完成非透明的 RPC 调用，然后在 Invoker 的主过程上 Filter 拦截点」。`Protocol$Adaptive` 按 URL 的 scheme（`dubbo://`、`tri://`、`injvm://`）选实现，`ProtocolFilterWrapper`/`ProtocolListenerWrapper` 在 SPI 加载时以 Wrapper 形式套在外面。

其余各层细节交给兄弟专题：[注册发现](registry-and-service-discovery.md)、[交换/传输/线程模型](protocol-transport-and-thread-model.md)、[序列化安全](serialization-and-codec.md)。

### 2.3 三个「不是层」的层

这是最容易被追问的细节，也是官方文档自己承认的：

| 说法 | 官方口径 | 含义 |
| --- | --- | --- |
| Registry / Monitor 是「层」吗 | **「实际上不算一层，而是一个独立的节点，只是为了全局概览，用层的方式画在一起」** | 它们不在调用主链路上 |
| Service / Config 是 SPI 吗 | **「Service 和 Config 层为 API」**，其余各层为 SPI | 这两层是开发者入口，不是可替换扩展 |
| Cluster / Proxy 可去掉吗 | **「去掉 Proxy 层 RPC 是可以 Run 的」「加上或去掉 Cluster 对其它层都不会造成影响」** | 它们是「透明性」与「多实例治理」的增强，不是通信必需 |

**结论**：十层是**逻辑分层**，不是「必须全部存在的物理模块」；不可省的是 `Protocol + Invoker + Exporter + Exchange + Transport + Serialize` 这条通信骨架。被问「十层是不是过度设计」，最好的回答不是辩护，而是指出**哪些层可剥离、剥离后失去什么**。

### 2.4 3.x 的模块化落地

**结论**：3.x 把「逻辑分层」落成 Maven 模块：3.3 分支根目录下共 19 个 `dubbo-*` 模块目录（已核对 `apache/dubbo` 3.3 分支），按层与实现再拆子模块。

| 层 | 3.x 模块（顶层） | 说明 |
| --- | --- | --- |
| 基础 | `dubbo-common`、`dubbo-metadata` | `URL`、`Wrapper`、常量；MetadataService、服务定义上报 |
| Config | `dubbo-config` | `config-api`、Spring 适配；Boot starter 在 `dubbo-spring-boot-project` |
| Proxy / Protocol | `dubbo-rpc` | `rpc-api`、`rpc-dubbo`、`rpc-triple`、`rpc-injvm`（3.2.6 构件名核对） |
| Cluster | `dubbo-cluster` | Directory / Router / Cluster / LoadBalance |
| Registry | `dubbo-registry` | `registry-api`、`registry-nacos`、`registry-zookeeper` |
| Exchange / Transport | `dubbo-remoting` | `remoting-api`、`remoting-netty4`、HTTP 子模块 |
| Serialize | `dubbo-serialization` | `api`、`hessian2`、`fastjson2`、`jdk` |
| 运维与集成 | `dubbo-metrics`、`dubbo-plugin`、`dubbo-xds`、`dubbo-spring-boot-project`、`dubbo-bom` | Micrometer/OTel、QOS、xDS、Starter、版本管理 |

**与 2.7 的区别**（按重要性）：

1. **域模型**：2.7 没有 `ScopeModel`，扩展加载器、配置、服务仓库大量是**静态单例**；3.x 引入 `FrameworkModel / ApplicationModel / ModuleModel`（第 6 章）。这是最本质的变化，不是模块拆分。
2. **模块粒度**：2.7 已有多模块，但协议实现基本捆在一个发布物里；3.x 把 `rpc-dubbo`、`rpc-triple`、各注册中心实现拆成独立构件，可按需引入。
3. **协议与发现**：3.x 新增 Triple（HTTP/2 + Protobuf）、应用级服务发现、xDS/Mesh；2.7 只有接口级发现与 dubbo 协议为主。

**边界**：模块化不等于「按需引入零成本」。`dubbo` 聚合依赖仍会传递大量可选依赖（Netty、注册中心客户端、序列化库），排除时用 `mvn dependency:tree` 看清传递链；**拆得越细，版本对齐越依赖 BOM**。另一个版本细节：Spring Boot 集成 artifact 在 2.7 是 `dubbo-spring-boot-starter`，3.x 归到 `dubbo-spring-boot-project` 下。

### 2.5 边界：分层不是物理隔离

**十层是「调用栈上的抽象层次」，不是「进程/模块间的隔离边界」**。Config 层直接 `new ServiceConfigURL(...)` 把配置拍平成字符串，Protocol 层再用 `url.getParameter(...)` 读回来——中间没有强类型对象贯穿，分层靠约定维持。

---

## 3. URL 统一模型

### 3.1 为什么一切配置最终都变成 URL

**结论**：URL 在 Dubbo 里不是「地址」，而是**配置总线 + 服务坐标 + 扩展点参数包**三合一。官方设计原则原话：「**采用 URL 作为配置信息的统一格式，所有扩展点都通过传递 URL 携带配置信息。**」

它同时承担四件事：

- **服务坐标**：`serviceKey = group/interface:version`，`protocolServiceKey = serviceKey:protocol`；
- **配置载体**：超时、重试、负载均衡、序列化、线程数、连接数……全部是 query 参数；
- **扩展点选择器**：`@Adaptive("loadbalance")` 生成的自适应类从 URL 取参数，决定加载哪个 SPI 实现；
- **路由/过滤输入**：Router 匹配 URL 参数（`tag`、`region`），Filter 读 URL 做限流/日志。

**为什么是字符串而不是强类型对象？** 因为要解决「**运行时动态可变**」：配置中心覆盖、注册中心地址、路由规则都必须能**序列化、比较、拼接、跨进程传输**；强类型对象做不到「任意扩展点加任意参数而不改核心类」，字符串 map 恰好做到了。

### 3.2 URL 的结构与关键参数

**结构**：`protocol://username:password@host:port/path?key1=value1&key2=value2`。一个裁剪过的提供者 URL：

```text
dubbo://192.168.1.10:20880/com.example.OrderService
  ?application=order-provider&side=provider&version=1.0.0&group=gray
  &methods=findById,create&timeout=3000&retries=2
  &loadbalance=random&serialization=hessian2&release=3.3.7
```

| 参数 | 示例 | 语义 | 主要读取方 |
| --- | --- | --- | --- |
| `interface` | `com.example.OrderService` | 服务接口全限定名 | Proxy、Protocol、Directory |
| `methods` | `findById,create` | 暴露的方法列表，也是方法级参数的索引 | `Wrapper`、`URLParam`、限流 |
| `side` | `provider` / `consumer` | URL 属于哪一侧，决定注册行为与 Filter 方向 | Protocol、Registry |
| `version` / `group` | `1.0.0` / `gray` | 服务版本与服务分组（灰度/隔离），`serviceKey` 的组成部分 | Registry、Cluster |
| `timeout` | `3000` | 调用超时（ms） | `DubboInvoker#doInvoke` |
| `retries` | `2` | 失败重试次数（**不含首次**） | `FailoverClusterInvoker` |
| `loadbalance` | `random` | 负载均衡策略 | `AbstractClusterInvoker#initLoadBalance` |
| `cluster` | `failover` | 容错策略 | `Cluster$Adaptive` |
| `serialization` | `hessian2` | 序列化方式 | `ExchangeCodec` |
| `application` | `order-provider` | 应用名，3.x 应用级服务发现的 key | Registry、Metadata |
| `release` | `3.3.7` | 提供者 Dubbo 版本，用于兼容判断 | Registry、监控 |
| `check` / `connections` / `payload` / `generic` | — | 启动校验 / 长连接数 / 最大报文 / 泛化调用 | Config、DubboProtocol、Codec、GenericFilter |

**注意 `protocol` 不在 query 里**：它是 URL 的 scheme（`dubbo://`），`Protocol$Adaptive` 取的就是 `url.getProtocol()`；URL 里也可能有一个名为 `protocol` 的参数（嵌套场景），二者不要混淆。

### 3.3 URL 的不可变设计与方法级参数

**结论**：3.x 的 `org.apache.dubbo.common.URL` 是**不可变、线程安全**的（类注释明确写了 `Immutable, ThreadSafe`），`addParameter` 返回新对象；方法级参数用 `方法名.参数名` 的扁平 key 表达，读取时**先方法级、后接口级**。

**机制**（3.2.6 核对）：`URL` 内部由 `URLAddress`（协议/用户名/密码/host/port/path）与 `URLParam`（参数位图 + 值表 + 方法参数表）组成；`URLParam#initMethodParameters` 遍历参数，若 key 以 `method + "."` 开头，就把后缀作为真实参数名放入 `methodParameters[method]`；`URLParam#getMethodParameter` 先查 `getMethodParameterStrict`，查不到再**回退** `getParameter(key)`——这就是「方法级 > 接口级」的实现，不需要额外的优先级引擎。`URL` 另有 `LRUCache` 做实例缓存。

```java
import org.apache.dubbo.common.URL;

public class UrlModelDemo {
    public static void main(String[] args) {
        URL url = URL.valueOf(
            "dubbo://127.0.0.1:20880/com.example.OrderService"
            + "?application=order-provider&side=provider&version=1.0.0"
            + "&group=gray&methods=findById,create&timeout=3000&retries=2");

        // addParameter 返回新对象：原 URL 不变，天然线程安全
        URL tuned = url.addParameter("loadbalance", "leastactive")
                       .addParameter("findById.timeout", "500");

        System.out.println(tuned.getParameter("loadbalance"));                     // leastactive
        System.out.println(tuned.getMethodParameter("findById", "timeout", 1000)); // 500（方法级）
        System.out.println(tuned.getMethodParameter("create", "timeout", 1000));   // 3000（回退接口级）
        System.out.println(tuned.getServiceKey());        // gray/com.example.OrderService:1.0.0
        System.out.println(tuned.getProtocolServiceKey()); // 末尾追加 :dubbo
    }
}
```

**边界**：
- 方法级参数依赖 `methods` 列表解析（源码有两个分支：有 `methods` 按前缀匹配，没有则按第一个 `.` 切分）。**`methods` 里没有该方法名时，方法级参数会被静默忽略**——这是「配了没生效」的常见原因。
- 不可变的代价是每次修改都产生新对象，高频拼接会产生垃圾；框架一般在启动/变更时拼一次，调用路径只读。
- `URL` 不是 `java.net.URL`，编码/空值/特殊字符有自己的规则；手写字符串拼接容易踩坑，优先 `URLBuilder`。

### 3.4 URL 带来的可扩展性

**结论**：URL 的最大价值是让**扩展点「零接口改动」地扩展**——新增一个参数，所有读取它的 Filter/Router/LoadBalance 自动生效，不需要改 `Invocation`、`Invoker`。

| 扩展点 | `@Adaptive` key | 对应参数/协议 |
| --- | --- | --- |
| `Protocol` | `protocol` | scheme（`dubbo` / `tri` / `rest` / `injvm`） |
| `Cluster` | `cluster` | `failover` / `failfast` / `failsafe` / `forking` / `broadcast` / `available` |
| `LoadBalance` | `loadbalance` | `random` / `roundrobin` / `leastactive` / `consistenthash` / `shortestresponse` / `adaptive` |
| `RouterFactory` | `router` | `condition` / `tag` / `script` / `affinity`（3.3.6） |
| `Serialization` | `serialization` | `hessian2` / `fastjson2` / `jdk` / `protobuf` |
| `ProxyFactory` / `Transporter` | `proxy` / `transporter` | `javassist` / `jdk`；`netty` / `netty4` |

**动态配置也是 URL**：配置中心的 override 规则本质是「用新的 URL 参数集覆盖旧 URL」；条件路由 `condition://`、标签路由 `tag://` 都是 URL 形式的规则。所以「动态改超时」不是改对象字段，而是**发布一条覆盖 URL，让引用方重新合并参数**。

**边界**：弱类型——`timeout` 写成 `timeOut` 不会编译报错，运行期只是「没生效」；两个扩展点共用同一个 key（如 `timeout`）时语义容易漂移；URL 会进注册中心，所有消费者可见，`username/password` 这类字段等于把凭据广播出去，生产要用 token/鉴权。

### 3.5 URL 的代价：参数膨胀与诊断难

| 代价 | 表现 | 缓解 |
| --- | --- | --- |
| 参数膨胀 | 每个提供者 URL 带全量参数 + `methods` + 方法级参数；方法多时可达数 KB | 3.x 应用级服务发现把「接口级 URL」换成「应用级实例 + 元数据」 |
| 注册中心容量 | ZK 节点默认有大小限制（`jute.maxbuffer`，默认 1MB） | 精简参数、拆服务、升级应用级发现 |
| 弱类型 | 拼写/类型错误运行期才暴露 | `URLBuilder`、启动期校验、契约测试 |
| 诊断难 | 参数可能来自 XML/注解/配置中心/动态覆盖 | QOS `ls`、`dubbo-admin`、日志打印 `toFullString()` |
| 泄漏实现细节 | 序列化、连接数、线程数暴露给所有消费者 | 敏感参数走配置中心，不进注册中心 |

**什么时候不成立？** 服务方法少、参数稳定时，膨胀与弱类型都不是问题，反而省去「为每个配置项定义强类型类」的成本。**URL 的债随服务规模增长，不是一开始就该还的。**

### 3.6 实践：把 URL 当「只读视图」

只用 `URLBuilder`/`addParameter` 构造，不手拼字符串；业务自定义参数统一加前缀（如 `x-team.`）避免冲突；排障先 dump URL——QOS `ls` 或 `dubbo-admin` 看到的是「合并后的最终值」，比翻多个配置文件快。

---

## 4. 核心对象与职责

### 4.1 全景：四个「伪装」

先给一句能背下来的骨架：

> **Proxy 把 Invoker 伪装成 Java 接口；Cluster 把多个 Invoker 伪装成一个 Invoker；Protocol 把本地 Invoker 伪装成远程 Invoker；Exporter 把 Invoker 挂到端口上。**

```mermaid
flowchart LR
    subgraph Consumer["消费端"]
        A["业务接口"] --> B["Proxy<br/>InvokerInvocationHandler"]
        B --> S["ScopeClusterInvoker"]
        S --> MC["MockClusterInvoker<br/>（未配 mock 透传）"]
        MC --> D["ClusterInvoker<br/>Failover 等"]
        D --> E["Directory → Router → LoadBalance"]
        E --> C["Consumer Filter 链<br/>（每个 provider）"]
        C --> H["DubboInvoker"]
        H --> I["HeaderExchangeChannel"]
        I --> J["Transporter / Netty"]
    end
    subgraph Provider["提供端"]
        K["Netty Server"] --> L["HeaderExchangeHandler"]
        L --> M["DubboProtocol.reply"]
        M --> N["Filter 链"]
        N --> O["AbstractProxyInvoker"]
        O --> P["Wrapper.invokeMethod"]
        P --> Q["OrderServiceImpl"]
    end
    J -->|"TCP / HTTP2"| K
```

### 4.2 Invoker：Dubbo 的「唯一货币」

**结论**：`Invoker` 是核心模型。官方三域模型：**`Protocol` 服务域、`Invoker` 实体域、`Invocation` 会话域**——`Invocation` 持有一次调用的变量（方法名、参数、附件）。

```java
public interface Invoker<T> extends Node {
    Class<T> getInterface();
    Result invoke(Invocation invocation) throws RpcException;
    // 继承自 Node：getUrl() / isAvailable() / destroy()
}
```

**为什么它是核心？** 因为所有层都在生产或消费它：

| 谁 | 产出/消费什么 |
| --- | --- |
| `Protocol#refer` | 产出「远程 Invoker」（`DubboInvoker`） |
| `Protocol#export` | 消费「本地 Invoker」（`AbstractProxyInvoker`），产出 `Exporter` |
| `Cluster#join` | 消费 `Directory` 的多个 Invoker，产出一个 `ClusterInvoker` |
| `ProxyFactory#getProxy` | 消费一个 Invoker，产出接口代理 |
| `ProxyFactory#getInvoker` | 消费实现类，产出本地 Invoker |
| `Filter` | 消费一个 Invoker，产出包了拦截逻辑的 Invoker |

**边界**：`Invoker` 抽象很薄，「本地还是远程、单个还是集群」必须靠**实现类**判断——排障时 `invoker.getClass()` 是 `DubboInvoker` 还是 `FailoverClusterInvoker`，决定你在链路的哪一段。

### 4.3 四件套：ProxyFactory、Protocol、Exporter、Invoker

| 对象 | 职责 | 关键方法 | 谁创建 |
| --- | --- | --- | --- |
| `ProxyFactory` | 生成接口代理 / 反向生成 Invoker | `getProxy`、`getInvoker` | SPI（默认 javassist） |
| `Protocol` | 协议实现：暴露与引用 | `export`、`refer`、`destroy` | SPI（按 scheme） |
| `Exporter` | **一次暴露的句柄** | `getInvoker`、`unexport`、`register` | `Protocol#export` |
| `Invoker` | 可调用实体 | `invoke`、`getUrl`、`isAvailable` | Protocol / Cluster / ProxyFactory |

**Exporter 为什么必须存在？** 三个理由：

1. **反注册**：`export` 后要能 `unexport`（下线、优雅停机），只返回 `void` 就失去句柄；
2. **服务端寻址**：服务端收到请求，要按 `serviceKey`（`port + path + version + group`）从 `exporterMap` 找回 Invoker——**Exporter 就是这张寻址表的 value**；
3. **多协议/多端口**：同一个 Invoker 可以被暴露多次（dubbo + injvm + tri），每次暴露产生一个 Exporter，各自独立 unexport。

源码链路：`DubboProtocol#export` 创建 `DubboExporter(invoker, key, exporterMap)`；`getInvoker` 再以 `serviceKey(port, path, version, group)` 反查 `exporterMap`，查不到就抛 `Not found exported service`。

**这也解释了一个高频故障**：`Not found exported service` 不是「服务没启动」，而是**请求里的 version/group/path 与暴露时的 serviceKey 对不上**——多版本、多分组、contextPath 配错都会触发。

### 4.4 Directory、Router、Cluster、LoadBalance

四个对象经常被混为一谈，其实是一条流水线上的四个工位：

| 对象 | 职责 | 输入 | 输出 | 典型实现 |
| --- | --- | --- | --- | --- |
| `Directory` | 提供**候选列表**并感知变更 | 注册中心通知 / 静态配置 | `List<Invoker>` | `RegistryDirectory`、`StaticDirectory` |
| `Router` | **过滤**候选列表 | 全量列表 + Invocation + URL | 子集 | 条件/标签/脚本路由、Affinity |
| `Cluster` | **容错策略**：选一个、失败了怎么办 | Directory + LoadBalance | 一个 ClusterInvoker | `FailoverClusterInvoker` 等 |
| `LoadBalance` | **选一个** | 过滤后的列表 | 一个 Invoker | random / roundrobin / leastactive / ... |

**执行顺序**（`AbstractClusterInvoker#invoke`，3.2.6 第 324 行）：

```text
list(invocation)        // Directory#list → RouterChain 过滤
  → checkInvokers       // 空列表抛 NO_INVOKER_AVAILABLE_AFTER_FILTER
  → initLoadBalance     // 从 URL 读 loadbalance（方法级优先）
  → doInvoke            // 具体容错：Failover 的 retry 循环里再 select
```

注意：**Router 在 Directory 内部**（`Directory#list` 返回的已经是过滤后的列表），Cluster 拿到的是「可用的候选」，再做容错与选址。这个顺序决定了「路由写错」的表现是「没有可用提供者」，而不是「调用失败后重试」。

**边界**：
- `Directory` 的「动态」依赖注册中心推送；延迟会导致「新实例没进列表」或「死实例还在列表」，容错只能兜底。
- `Router#isForce()` 决定路由结果为空时是否直接失败：强制路由在无匹配时抛异常，这是灰度最常见的坑。
- `LoadBalance` 只负责「选」，不负责「重试」；重试是 Cluster 的职责。

### 4.5 Filter 链：在哪一层，两端各在哪

**结论**：Filter 属于 Protocol 层的 Invoker 链，但消费端的织入点是**单个 provider Invoker 之外、ClusterInvoker 之内**——不在 Cluster 外。

- **消费端**：`ProtocolFilterWrapper#refer` 对 **registry URL 直接透传**；Consumer Filter 由 `RegistryDirectory#toInvokers` 对每个 provider URL 调 `protocol.refer(serviceType, url)` 时织入（此时是 `dubbo://`，走 Filter 分支）。选中 provider 的 Invoker 已带 Filter 链，**每次重试/换实例都会重新走一遍**；直连默认也走 `StaticDirectory` + `Cluster`（单地址），容错/重试仍生效，Filter 仍在该单地址 Invoker 外、Cluster 内；只有该 URL 的 `unloadClusterRelated=true` 才跳过 Cluster；
- **提供端**：`export` 时把 Invoker 包一层 Filter 链 → **Filter 在 AbstractProxyInvoker 之外**。

消费链：代理（可选 Stub，`StubProxyFactoryWrapper` 生成）→ `ScopeClusterInvoker` → `MockClusterInvoker`（未配 mock 时透传）→ `FailoverClusterInvoker` 等 → Directory/Router/LoadBalance → 选中 provider 的 Consumer Filter → `DubboInvoker`。`RegistryProtocol#doCreateInvoker` 的源码顺序是「建 `RegistryDirectory` → `subscribe` → `cluster.join(directory, true)`」；同一论证见 [服务暴露与引用](service-export-and-reference.md) 的 7.1/Q1。

**为什么 Mock 在 Cluster 外**：`MockClusterWrapper` 始终存在（未配 mock 时直接透传），`join` 返回 `new MockClusterInvoker(directory, this.cluster.join(...))`——它要拦截「整个集群调用失败」再降级，所以必须包在真实 ClusterInvoker 外面；`ScopeClusterWrapper`（`@Wrapper(order = -1)`）再包一层，形成 Scope → Mock → Cluster。

**边界**：Filter 拦不到 Proxy 内部的方法分派，也改不了 Cluster 的选址逻辑（那要写 Router/LoadBalance）；`TimeoutFilter` 是**提供端** Filter（`@Activate(group = PROVIDER)`），只在服务端记录「本次执行超过 timeout」的日志，不是消费端的计时器——消费端超时在 `DubboInvoker#doInvoke` 按每次尝试计算；`ActiveLimitFilter`（消费端）与 `ExecuteLimitFilter`（提供端）的计数同样按单次尝试/调用。内置 Filter 通过 `@Activate(group = CONSUMER/PROVIDER, order = ...)` 激活；3.x 的 `FilterChainBuilder` 可替换（默认 `DefaultFilterChainBuilder`）。

### 4.6 Exchange / Transport / Codec

| 对象 | 层 | 职责 | 关键方法 |
| --- | --- | --- | --- |
| `Exchanger` | Exchange | 建立「有请求-响应语义」的连接 | `connect`、`bind` |
| `ExchangeChannel` | Exchange | 发送 Request、返回 future | `request` |
| `HeaderExchangeHandler` | Exchange | 服务端处理 Request、回写 Response | `received`、`handleRequest` |
| `Transporter` | Transport | 建立底层连接 | `connect`、`bind` |
| `Client` / `Server` / `Channel` | Transport | 连接与单向消息 | `send`、`received` |
| `Codec` | Transport | 字节 ↔ 消息 | `encode`、`decode` |
| `ExchangeCodec` | Transport（懂 Exchange） | 16 字节头 + body 编解码 | `encodeRequest`、`decode` |

**一句话区分**：**Transport 只「发字节」，Exchange 才「等响应」**。`HeaderExchangeHandler` 属于 Exchange，`NettyClient/Server` 属于 Transport；`ExchangeCodec` 是粘合点——Transport 的 SPI，编码的却是 Exchange 的 `Request/Response`。

---

## 5. 一次调用的全链路

### 5.1 全链路时序：从接口方法到实现类，再回来

```mermaid
sequenceDiagram
    autonumber
    participant App as 业务代码
    participant PX as 代理<br/>InvokerInvocationHandler
    participant CL as ClusterInvoker<br/>Failover 等
    participant F as Filter 链<br/>（消费 per-provider / 提供端）
    participant INV as DubboInvoker
    participant EX as HeaderExchangeChannel
    participant NET as Netty
    participant H as HeaderExchangeHandler
    participant DP as DubboProtocol<br/>ExchangeHandlerAdapter
    participant PI as AbstractProxyInvoker
    participant IMPL as OrderServiceImpl

    App->>PX: orderService.findById(1L)
    PX->>PX: 构造 RpcInvocation（方法名/参数/附件）
    PX->>CL: invoker.invoke(rpcInvocation)
    Note over PX,CL: Cluster SPI 外层：ScopeClusterWrapper → MockClusterWrapper（未配 mock 透传）
    CL->>CL: list(invocation)：Directory + Router 过滤
    CL->>CL: select(loadbalance)：选一个 provider Invoker
    CL->>F: 选中 provider → 其外层 Consumer Filter 链
    F->>F: 超时/限流/日志（每次重试重新进入）
    F->>INV: 过滤后调用 DubboInvoker
    INV->>INV: 计算 timeout、构造 Request(twoWay=true)
    INV->>EX: request(request, timeout, executor)
    EX->>EX: DefaultFuture 登记请求 ID
    EX->>NET: channel.send(request)
    NET->>H: decode 成 Request
    H->>DP: handleRequest → handler.reply(channel, invocation)
    DP->>DP: getInvoker：按 serviceKey 查 exporterMap
    DP->>F: invoker.invoke(invocation)（提供端 Filter）
    F->>PI: access log / exception / validation
    PI->>IMPL: Wrapper.invokeMethod → 直接调用
    IMPL-->>PI: 返回值
    PI-->>H: AsyncRpcResult
    H->>NET: Response（同请求 ID）+ channel.send
    NET-->>EX: decode 成 Response
    EX-->>INV: future.complete
    INV-->>App: recreate() 返回业务对象
```

两个关键转折：**「同步」发生在客户端 `recreate()`**，底层始终是异步 + 请求 ID 配对；**服务端靠 `serviceKey` 从 `exporterMap` 找回 Invoker**，找不到就是 `Not found exported service`。

### 5.2 源码逐跳

| # | 端 | 锚点 | 关键细节 |
| --- | --- | --- | --- |
| 1 | 消费 | `InvokerInvocationHandler#invoke` | `Method + args` → `RpcInvocation`；`Object` 方法短路 |
| 2 | 消费 | `InvocationUtil#invoke` | 存/恢复 `RpcContext`，`invoke(...).recreate()`——**同步在这里** |
| 3 | 消费 | `RegistryProtocol#doCreateInvoker` → `AbstractClusterInvoker#invoke` | 先建 `RegistryDirectory`/`subscribe`，再 `cluster.join`（返回 Scope→Mock→Failover 包装链）；`list` → `checkInvokers` → `initLoadBalance` → `doInvoke` |
| 4 | 消费 | `FailoverClusterInvoker#doInvoke` | `retries + 1` 次循环；业务异常 `e.isBiz()` 不重试；重试前重新 `list` |
| 5 | 消费 | `AbstractClusterInvoker#select` / `#doSelect` | 粘滞、可用性检查、重选 |
| 6 | 两端 | `ProtocolFilterWrapper#refer` / `RegistryDirectory#toInvokers` / `#export` | registry URL 透传；每个 provider URL refer 时织入 Consumer Filter（Cluster 内、provider Invoker 外）；提供端在 ProxyInvoker 外 |
| 7 | 消费 | `DubboInvoker#doInvoke` | 算 timeout（`<= 0` 抛 `TIMEOUT_TERMINATE`）、构造 `Request`、`currentClient.request` |
| 8 | 消费 | `HeaderExchangeChannel#request` | `DefaultFuture.newFuture` + `send`；发送失败立刻 `future.cancel()` |
| 9 | 消费 | `ExchangeCodec#encodeRequest` | 16 字节头 + 序列化 body；头写魔数 `0xdabb`、请求 ID、长度 |
| 10 | 提供 | `HeaderExchangeHandler#received` / `#handleRequest` → `DubboProtocol#getInvoker` | 同 ID `Response`；`whenComplete` 回写；按 `serviceKey` 查 `exporterMap`，查不到抛 `Not found exported service` |
| 11 | 提供 | `AbstractProxyInvoker#invoke` → `JavassistProxyFactory#getInvoker` 匿名子类 → `Wrapper#invokeMethod` | 生成的分派；Javassist 失败回退 JDK；异常包成 `AppResponse` |

```java
// DubboInvoker#doInvoke（3.2.6，简化）
int timeout = RpcUtils.calculateTimeout(getUrl(), invocation, methodName, DEFAULT_TIMEOUT);
if (timeout <= 0) {   // 预算耗尽：不再发起远程调用
    return AsyncRpcResult.newDefaultAsyncResult(
        new RpcException(RpcException.TIMEOUT_TERMINATE, "No time left ..."), invocation);
}
invocation.setAttachment(TIMEOUT_KEY, String.valueOf(timeout));

Request request = new Request();
request.setData(inv);
request.setTwoWay(true);
CompletableFuture<AppResponse> future =
    currentClient.request(request, timeout, executor).thenApply(AppResponse.class::cast);
return new AsyncRpcResult(future, inv);
```

`JavassistProxyFactory#getInvoker` 的匿名子类只做一件事：`doInvoke` 里调 `wrapper.invokeMethod(proxy, methodName, parameterTypes, arguments)`；Javassist 失败会回退 JDK 代理工厂。

`Wrapper#invokeMethod` 不是反射：`Wrapper` 用 Javassist 生成 `if ("findById".equals(n)) { return ((OrderServiceImpl)w).findById((Long)v[0]); }` 这样的长链——**把「反射查找方法」换成「字符串比较 + 强转 + 直接调用」**，省掉 `Method.invoke` 的访问检查与装箱，但仍是虚调用 + 字符串比较，不是零成本。

### 5.3 同步、异步与线程模型

**结论**：Dubbo 底层是**异步 IO**，「同步调用」只是调用线程在 `CompletableFuture` 上等待。

| 模式 | 调用线程行为 | 返回值 | 配置 |
| --- | --- | --- | --- |
| 同步（默认） | 阻塞等待 `recreate()` | 业务对象 | `async=false` |
| 异步 | 立即返回 future | `CompletableFuture` | `async=true` |
| 单向 | 发送即返回 | `null` | `return=true` |
| 流式（Triple） | 背压驱动 | `StreamObserver`/Reactor | Triple 协议 |

**线程切换**：消费端业务线程 →（Netty IO 线程写）→ 业务线程等 future；提供端 Netty IO 线程 decode → **业务线程池**执行 `handler.reply` → 实现类。若把 `dispatcher` 配成 `direct`，慢业务会阻塞该连接上的所有请求——线程模型最常见的坑，详见 [协议、传输与线程模型](protocol-transport-and-thread-model.md)。

**边界**：`RpcContext` 是 ThreadLocal，**跨线程/异步回调会丢**；`InvocationUtil` 的保存/恢复只解决同线程嵌套。MDC、事务上下文同理。

### 5.4 超时与异常发生在哪一段

| 现象 | 发生在哪 | 谁抛/谁记 |
| --- | --- | --- |
| `No provider available` / 路由后为空 | Cluster：`checkInvokers`；Directory/Router | `AbstractClusterInvoker#checkInvokers`（`NO_INVOKER_AVAILABLE_AFTER_FILTER`） |
| 连接失败 | Transport：`channel.send` | `DubboInvoker#doInvoke` 包成 `NETWORK_EXCEPTION` |
| 序列化失败 | Serialize | `ExchangeCodec` → `SERIALIZATION_EXCEPTION` |
| 客户端超时 | Exchange：`DefaultFuture` 时间轮 | `RpcException.TIMEOUT_EXCEPTION` |
| 服务端业务异常 | 提供端 Filter/ProxyInvoker | `AppResponse.setException`，`ExceptionFilter` 转换后回传 |
| 找不到服务 | `DubboProtocol#getInvoker` | `Not found exported service` |
| 线程池拒绝 | 提供端线程池 | `SERVER_THREADPOOL_EXHAUSTED` |

**排障口诀**：先看异常类型定段位——`NO_INVOKER` 在 Cluster 之上，`NETWORK` 在 Transport，`TIMEOUT` 在 Exchange，`SERIALIZATION` 在 Codec，`Not found exported` 在服务端寻址。别一上来就翻 Netty 日志。

### 5.5 最小可运行示例（3.3 API，点对点无注册中心）

依赖只需 `org.apache.dubbo:dubbo:3.3.7`（Spring Boot 项目换 `dubbo-spring-boot-starter`）。

```java
public interface OrderService { String findById(long id); }

public class OrderServiceImpl implements OrderService {
    @Override public String findById(long id) { return "order-" + id; }
}
```

```java
// 提供者
ServiceConfig<OrderService> service = new ServiceConfig<>();
service.setInterface(OrderService.class);
service.setRef(new OrderServiceImpl());
service.setProtocol(new ProtocolConfig("dubbo", 20880));

DubboBootstrap.getInstance()
        .application(new ApplicationConfig("demo-provider"))
        .service(service)
        .start();
```

```java
// 消费者：setUrl 直连，绕过注册中心，最适合本地验证调用链
ReferenceConfig<OrderService> reference = new ReferenceConfig<>();
reference.setInterface(OrderService.class);
reference.setUrl("dubbo://127.0.0.1:20880");
reference.setCheck(false);

DubboBootstrap.getInstance()
        .application(new ApplicationConfig("demo-consumer"))
        .reference(reference)
        .start();

OrderService orderService = reference.get();
System.out.println(orderService.findById(1L));   // order-1
```

**这个例子能验证**代理生成、URL 解析、DubboInvoker、协议编解码、服务端寻址、Wrapper 分派全链路；**验证不了**注册发现、路由、负载均衡——那些需要至少两个提供者 + 注册中心，见 [服务暴露与引用](service-export-and-reference.md) 与 [集群、路由与负载均衡](cluster-routing-and-load-balancing.md)。想观察内部对象，可开 QOS：`telnet 127.0.0.1 22222`，用 `ls` 看 URL、`metrics` 看指标。

---

## 6. 3.x 的域模型：ScopeModel 家族

### 6.1 2.7 的静态单例为什么不够

**结论**：2.7 的扩展加载器、配置、服务仓库大量依赖**进程级静态状态**，在「一个 JVM 跑多个 Dubbo 应用」或「一个应用多个模块」时会互相污染。

| 场景 | 2.7 的表现 |
| --- | --- |
| 并行测试/多 Spring 上下文 | 静态缓存的扩展实例、配置在测试间泄漏，`destroy` 不彻底 |
| 一个 JVM 内多应用（多租户 SDK、网关聚合） | 应用名、注册中心、协议端口只能有一套「默认」 |
| 多模块（不同序列化/注册中心） | 模块级覆盖应用级配置没有清晰边界 |
| 热部署/插件化（不同 ClassLoader） | 扩展类缓存按 ClassLoader 混淆，容易 `ClassCastException` |

### 6.2 四层模型

| 模型 | 作用域 | 持有什么 | 典型创建者 |
| --- | --- | --- | --- |
| `FrameworkModel` | 进程/框架 | 多个 `ApplicationModel`、框架级扩展 | `FrameworkModel.defaultModel()` |
| `ApplicationModel` | 一个应用 | 多个 `ModuleModel`、应用级配置/服务仓库 | `ApplicationModel.defaultModel()` / `DubboBootstrap` |
| `ModuleModel` | 一个模块 | `ModuleServiceRepository`、模块配置、`ModuleDeployer` | `ApplicationModel#getDefaultModule()` |
| `ServiceModel`（`ProviderModel`/`ConsumerModel`） | 一个服务 | 服务元数据、方法模型、接口 Class | `ServiceConfig#doExportUrls` / `ReferenceConfig` |


`ScopeModel` 用 `internalId` 表达层级：`1`（Framework）、`1.2`（Application）、`1.2.0`（internal Module）、`1.2.1`（第一个用户 Module）；日志里看到 `1.2.1` 就知道是哪个应用下的哪个模块。

### 6.3 机制：三样东西逐层继承

```java
// ScopeModel#initialize（3.2.6，简化）
this.extensionDirector = new ExtensionDirector(
        parent != null ? parent.getExtensionDirector() : null, scope, this);
this.beanFactory = new ScopeBeanFactory(
        parent != null ? parent.getBeanFactory() : null, extensionDirector);
this.addClassLoader(ScopeModel.class.getClassLoader());
```

| 机制 | 作用 |
| --- | --- |
| `ExtensionDirector` | 扩展加载器的**父子链**：子 Scope 找不到的扩展回退父 Scope；同名扩展可在子 Scope 覆盖 |
| `ScopeBeanFactory` | Scope 级 Bean 容器，负责 `destroy` 时释放线程池、连接、注册中心客户端 |
| `ClassLoader` 集合 | 记录用到的 ClassLoader，销毁时清理，避免类加载器泄漏 |

**`ServiceModel` 的挂载**：`ProviderModel`/`ConsumerModel` 注册在 `ModuleServiceRepository` 上；URL 通过 `setServiceModel(...)` 反向持有模型（`url.getServiceModel()`），所以**任何一个 URL 都能回答「我属于哪个应用、哪个模块、哪个服务」**。`InvokerInvocationHandler` 的构造器就是这么拿到 `ConsumerModel` 的。

### 6.4 为什么 3.x 必须引入它

1. **应用级服务发现**：3.x 以「应用」为注册单位，消费端要知道「我订阅的是哪个应用、哪个模块的哪个接口」——没有 `ApplicationModel`/`ModuleModel`，这个映射无处安放；
2. **多协议/多注册中心共存**：一个应用可同时暴露 dubbo + tri、注册到 Nacos + ZK，配置必须按模块隔离；
3. **生命周期可控**：`DubboBootstrap#stop()` 要精确释放「这个应用」的资源；`ModuleModel#onDestroy` 按「移除模块 → 停 deployer → 释放服务」执行。

### 6.5 边界：多模块不是免费隔离

| 坑 | 原因 | 规避 |
| --- | --- | --- |
| ClassLoader 泄漏 | 模块销毁时线程/定时器仍持有类引用 | 用 `ScopeModel#destroy` 统一释放；检查线程池是否 shutdown |
| TCCL 错乱 | 服务端用错 ClassLoader 加载实现类 | `DubboProtocol#reply` 会 `setContextClassLoader(serviceModel.getClassLoader())`，自定义扩展要同样处理 |
| 静态缓存 | `Wrapper` 等缓存按类缓存，跨 ClassLoader 可能冲突 | 升级 3.x Scope 化实现；不要自己写进程级静态缓存 |

**一句话**：ScopeModel 给的是「**隔离的骨架**」，不是「**隔离的纪律**」——资源释放、TCCL、静态缓存仍靠代码规范。生产代码优先从 `URL#getScopeModel()` 或 `ScopeModelAccessor` 拿模型，别硬编码 `defaultModel()`。

---

## 7. 边界与代价

### 7.1 分层不是物理隔离

十层是**调用栈上的逻辑分层**，不是模块/进程边界。最典型的证据是 Config 层直接生成 URL、Protocol 层直接读 URL 参数：

```java
// ServiceConfig#buildUrl（3.2.6，简化）
URL url = new ServiceConfigURL(name, null, null, host, port,
        getContextPath(protocolConfig).map(p -> p + "/" + path).orElse(path), params);
```

`params` 是 `Map<String, String>`，由 `AbstractConfig.appendParameters` 把配置对象字段**反射拍平**进去。于是：配置的强类型只存在于 Config 层，出了这一层就退化成字符串 map；任何一层都能「顺手」加参数，没有 schema 约束；参数含义靠文档与约定，重构时编译器发现不了遗漏。

**代价**：拼错参数名、类型不匹配、优先级覆盖错，全是**运行期静默失败**。所以 Dubbo 排障高度依赖「dump 最终 URL」——它是唯一能反映「所有层看到的配置」的真相。只用官方参数时风险主要落在「配置写错」，靠启动期校验与集成测试能覆盖大半；分层泄漏真正咬人的地方，是自定义 Filter/Router 读参数的时候。

### 7.2 URL 参数膨胀

暴露 50 个方法的服务，`methods` 就几百字符；每个方法再配 `timeout`/`retries`，URL 轻松到数 KB。接口级发现下注册中心要为每个「接口+版本+分组」存一份——**这是 3.x 推应用级发现的直接动因之一**。

### 7.3 Wrapper 分派的开销

`Method.invoke` 有访问检查与参数装箱；`Wrapper#invokeMethod` 用启动期生成的字符串比较链 + 强转直接调用，省掉前者，但仍有虚调用与字符串比较；编译期生成（如 gRPC stub）最低。方法多时链会变长，热点方法可能多几十 ns——**相对网络 RTT（ms 级）可忽略，但在 injvm 或极限压测里会被放大**。

### 7.4 链路长带来的排障成本

一次调用在消费端至少经过：代理（Stub 可选）→ Scope → Mock → ClusterInvoker（容错）→ Directory/Router → LoadBalance → 选中 provider 的 Consumer Filter 链 → DubboInvoker → Exchange → Codec → Netty；服务端再反一遍。**栈深度 20+ 帧是常态**，异常栈里一半是框架帧。

| 排障需求 | 手段 |
| --- | --- |
| 这次调用走了哪个 Filter/路由 | `InvocationProfilerUtils`（源码有 `Router route.`、`Cluster ... invoke.` 埋点）、QOS `trace` |
| 最终生效的参数 | QOS `ls`、`dubbo-admin`、日志打印 URL |
| 慢在哪一段 | Metrics（RT 分位）、Tracing（span）、`ProfilerSwitch` |

**边界**：链路长是「可替换性」的对价——压成三层能少 10 帧，但失去「换协议/注册中心不改上层」的能力。判断标准是：团队是否真用到了这些可替换性。

### 7.5 什么时候这些代价不成立

服务少、方法少、参数稳定时，URL 弱类型与膨胀都不构成问题；内网高频 RPC 的分层开销（µs 级）远小于网络 RTT（ms 级）；只用官方扩展时分层泄漏的风险面很小；有平台团队维护注册中心/监控/发布时，运维成本被摊薄。

反过来，**以下场景要重新算账**：服务数上百、方法数千（URL 膨胀 + 注册中心压力）；团队没有平台能力（治理组件没人维护）；延迟敏感型业务；只需要简单远程调用。

---

## 8. 面试答法：怎么记、怎么画、怎么解释

### 8.1 十层记忆法

**口诀：服配代注簇，监协换传序。** 背下来只是及格，能讲出「为什么是这个顺序」才是加分：

```text
业务（Service）
  → 配置（Config）       把业务意图变成 URL
  → 代理（Proxy）        把接口调用变成 Invocation
  → 注册（Registry）     拿到地址列表
  → 集群（Cluster）      把多个地址变成一个 Invoker
  → 监控（Monitor）      旁路统计
  → 协议（Protocol）     决定怎么暴露/引用
  → 交换（Exchange）     加上请求-响应语义
  → 传输（Transport）    变成字节发出去
  → 序列化（Serialize）  对象 ↔ 字节
```

**自检三问**：输入/输出对象是什么？去掉它还能跑吗？它读 URL 的哪些参数？

### 8.2 怎么画调用链

白板上画五段就够，不要试图画全十层：

```text
[业务] → [代理] → [Cluster(Scope/Mock/容错 + 路由 + LB)] → [选中 provider] → [Consumer Filter] → [Invoker] → [编解码] → [网络]
                                                                              ↓
[实现] ← [Wrapper] ← [Filter] ← [ProxyInvoker] ← [服务端分发] ← [网络]
```

每段旁写一个类名：`InvokerInvocationHandler`、`AbstractClusterInvoker`、`DubboInvoker`、`ExchangeCodec`、`HeaderExchangeHandler`、`AbstractProxyInvoker`、`Wrapper`。**能写出类名，比画出十个框更有说服力。**

### 8.3 每个对象「为什么存在」

| 对象 | 一句话理由 | 没有它会怎样 |
| --- | --- | --- |
| `ProxyFactory` | 让接口调用透明 | 调用方要手拼 `Invocation` |
| `Invoker` | 统一「可调用」抽象 | 每层各定义一套调用接口，无法组合 |
| `Protocol` | 隔离协议差异 | 换协议要改 Cluster/Proxy |
| `Exporter` | 暴露后的句柄 + 服务端寻址 | 无法反注册、服务端找不到实现 |
| `Directory` | 提供候选列表并感知变更 | Cluster 不知道有哪些实例 |
| `Router` | 按规则过滤实例 | 灰度/机房优先无法表达 |
| `Cluster` | 把多实例伪装成一个 | 调用方自己处理重试/容错 |
| `LoadBalance` | 选一个 | 流量全打一台 |
| `Filter` | 横切逻辑 | 每个协议/服务重复写日志/限流 |
| `Exchange` | 请求-响应语义 | 只有单向消息，没有「返回结果」 |

**这张表就是「架构题」的标准答案结构**：先说对象存在的理由，再说去掉它的后果，最后说它的代价。

---

## 9. 高频追问集

**Q1：Protocol 和 Invoker 有什么区别？**
`Protocol` 是**服务域**，负责「暴露/引用」这个动作（`export`/`refer`）；`Invoker` 是**实体域**，是可被调用的实体（`invoke`）。`Protocol#refer` 产出远程 Invoker，`Protocol#export` 消费本地 Invoker 并产出 `Exporter`。一句话：**Protocol 是动词，Invoker 是名词**。追问 `ClusterInvoker` 与 `DubboInvoker` 的关系：前者是「多个后者的门面」，负责选址与容错；后者是「一个地址的远程调用」。

**Q2：Exporter 的作用是什么？为什么 `export` 不直接返回 Invoker？**
三个作用——反注册（`unexport`）、服务端寻址（`exporterMap` 的 value，按 `serviceKey` 查）、多协议多次暴露的独立句柄。`export` 的语义是「把 Invoker 挂到某个端口/路径上」，返回的应是「这次挂载的句柄」。源码：`DubboProtocol#export` 创建 `DubboExporter(invoker, key, exporterMap)`，`getInvoker` 用 `exporterMap.get(serviceKey)` 反查。

**Q3：Filter 在哪一层？消费端和提供端分别在哪？**
见 4.5：消费端 Filter **不在 Cluster 外**，而是由 `RegistryDirectory#toInvokers` 对每个 provider URL 调 `protocol.refer` 时织入，位于 ClusterInvoker **之内**、单个 provider Invoker **之外**，每次重试重走一遍（`TimeoutFilter` 按单次尝试计时）。提供端包在 `AbstractProxyInvoker` 外。Mock 是例外：`MockClusterWrapper` 始终存在（未配 mock 透传），它把 `MockClusterInvoker` 包在真实 Cluster 外。追问：改路由要写 `Router`，改选址要写 `LoadBalance`，Filter 都做不到。

**Q4：为什么要有 Cluster 层？Directory + LoadBalance 不够吗？**
不够。`Directory` 只给列表，`LoadBalance` 只选一个，**「选完之后失败了怎么办」没有人管**——重试几次、换不换实例、业务异常要不要重试、要不要并行/广播，这些是容错策略，必须有个东西把「列表 + 策略」收敛成一个 `Invoker`。这就是 `Cluster`，它用装饰器把 `Directory` 包成 `ClusterInvoker`。官方原话：「加上或去掉 Cluster 对其它层都不会造成影响」。追问边界：Cluster 决定「调几次、失败怎么办」，LoadBalance 决定「这一次选谁」；重试时 Cluster 会重新 `select`。

**Q5：URL 为什么用字符串 map，而不是强类型配置对象？**
因为「运行时动态可变 + 任意扩展点可加参数 + 可跨进程传输」：配置中心覆盖、注册中心地址、路由规则都是运行期数据，必须能序列化/比较/拼接；强类型对象每加一个参数就要改核心类。代价是弱类型、膨胀、诊断难，用 `URLBuilder`、启动期校验、QOS dump URL 兜底。

**Q6：3.x 为什么要引入 ScopeModel？2.7 有什么问题？**
2.7 的扩展加载器/配置/服务仓库大量是进程级静态单例，多应用、多模块、多 ClassLoader、并行测试会互相污染。3.x 用 `FrameworkModel → ApplicationModel → ModuleModel → ServiceModel` 层级，把 `ExtensionDirector`（带父子链）、`ScopeBeanFactory`、ClassLoader 集合、销毁监听器挂到对应 Scope，实现「隔离 + 可控销毁」。动因是应用级服务发现、多协议/多注册中心共存、`DubboBootstrap` 的精确生命周期。追问：完全隔离了吗？不，ClassLoader 泄漏、TCCL、静态缓存仍要靠纪律。

**Q7：画一下一次调用的完整链路。**
见 5.1 时序图，口述版：代理把方法调用转成 `RpcInvocation` → `ScopeClusterInvoker` → `MockClusterInvoker`（未配 mock 透传）→ `ClusterInvoker`（`list` 路由 + `select` 选址）→ 选中 provider 的 Consumer Filter 链 → `DubboInvoker` 构造 `Request` → `HeaderExchangeChannel` 登记 future 并发送 → `ExchangeCodec` 编码 → Netty → 服务端 `HeaderExchangeHandler` → `DubboProtocol#getInvoker` 查 `exporterMap` → 提供端 Filter → `AbstractProxyInvoker` → `Wrapper` → 实现类 → `Response`（同请求 ID）沿原路返回 → `DefaultFuture.complete` → `recreate()`。

**Q8：十层是不是过度设计？性能损耗有多大？**
十层是逻辑分层，Proxy/Cluster/Registry/Monitor 都可去掉（官方承认），不可省的是六件套 `Protocol + Invoker + Exporter + Exchange + Transport + Serialize`（口语可把 Invoker/Exporter 并进 Protocol 说，因为三者同属 RPC 核心，书面骨架要写全）；价值是「换协议/注册中心/序列化都不改上层」。分层开销是方法调用与对象创建，µs 级，相对网络 RTT（ms 级）可忽略；真正开销在序列化、线程切换、连接管理，不在「层数」。边界：injvm、极限压测、延迟敏感场景要重新算账。

---

## 10. 参考资料

**官方文档**

- Dubbo 框架设计（十层架构、依赖方向、三域模型、URL 设计原则）：<https://dubbo.apache.org/zh/docsv2.7/dev/design/>
- Dubbo 3.x 官方文档与源码（3.3 分支）：<https://cn.dubbo.apache.org/zh-cn/overview/what/>、<https://github.com/apache/dubbo/tree/3.3>
- [Dubbo 3.3.6 发布说明](https://github.com/apache/dubbo/releases/tag/dubbo-3.3.6)（Affinity Router、方法级 TPS、Mutiny、Spring 6 Security）
- [Dubbo 3.3.7 发布说明](https://github.com/apache/dubbo/releases/tag/3.3.7)（JDK 25、MCP、maxMessageSize）

**本文源码锚点**（除注明外按本地 3.2.6 源码逐行核对；3.3 分支已核对 `InvokerInvocationHandler`）

- 消费端与代理：`InvokerInvocationHandler#invoke`、`InvocationUtil#invoke`、`JavassistProxyFactory#getInvoker`、`AbstractProxyInvoker#invoke`、`Wrapper#invokeMethod`
- 集群：`AbstractClusterInvoker#invoke` / `#select` / `#list`、`FailoverClusterInvoker#doInvoke`
- 协议与交换：`DubboProtocol#export` / `#getInvoker`、`ProtocolFilterWrapper#refer` / `#export`、`HeaderExchangeChannel#request`、`HeaderExchangeHandler#handleRequest`、`ExchangeCodec#encodeRequest`
- URL 与域模型：`URL#getServiceKey` / `#getMethodParameter`、`URLParam#initMethodParameters`、`ScopeModel#initialize`、`ModuleModel` 构造器
- 配置：`ServiceConfig#buildUrl` / `#doExportUrl`、`ReferenceConfig#createProxy`

**未逐行核验项**：3.3 的 `DubboInvoker#doInvoke`、`AbstractClusterInvoker#invoke`、`ProtocolFilterWrapper` 与 3.2.6 的一致性（3.3 只核对了 `InvokerInvocationHandler`、模块目录与发布说明）；`dubbo-rpc` 子模块名按 3.2.6 构件核对；「JDK 8–25」按「Java 8 基线 + 3.3.7 支持 JDK 25」表述。

**兄弟专题**：[SPI 与扩展机制](spi-and-extension.md)、[服务暴露与引用](service-export-and-reference.md)、[协议、传输与线程模型](protocol-transport-and-thread-model.md)、[序列化与编解码](serialization-and-codec.md)、[Triple 与跨语言](triple-and-cross-language.md)、[注册中心与服务发现](registry-and-service-discovery.md)、[集群、路由与负载均衡](cluster-routing-and-load-balancing.md)、[治理与可靠性](governance-and-reliability.md)、[可观测性与运维调优](observability-ops-and-tuning.md)、[生态演进与选型](ecosystem-evolution-and-selection.md)

---

## 附：一页速记

1. 服配代注簇，监协换传序；前五层管「调用语义与治理」，后五层管「字节与连接」。官方承认 Registry/Monitor 不算层，Service/Config 是 API 不是 SPI，Proxy/Cluster 可去掉；最小骨架是 Protocol + Invoker + Exporter + Exchange + Transport + Serialize。
2. URL = 配置总线 + 服务坐标 + 扩展点参数包；`serviceKey = group/interface:version`，`protocolServiceKey = serviceKey:protocol`。
3. 方法级参数 key 是 `methodName.key`，读取时方法级优先、回退接口级；`methods` 里没有该方法则静默忽略。
4. URL 不可变；`addParameter` 返回新对象；用 `URLBuilder`，别手拼字符串。
5. Proxy 把 Invoker 变接口，Cluster 把多个 Invoker 变一个，Protocol 把本地 Invoker 变远程，Exporter 把 Invoker 挂到端口。
6. Exporter 是服务端寻址表的 value；`Not found exported service` = serviceKey 对不上（version/group/path）。
7. 执行顺序：ClusterInvoker#invoke（容错）→ list（Directory + Router）→ LoadBalance 选址 → 选中 provider 的 Consumer Filter → DubboInvoker；Router 在 Directory 内，Cluster 管「调几次、失败怎么办」。
8. 调用链：代理（Stub 可选）→ ScopeClusterInvoker → MockClusterInvoker（未配 mock 透传）→ ClusterInvoker(`list`/`select`) → 选中 provider 的 Consumer Filter → DubboInvoker → HeaderExchangeChannel → ExchangeCodec → Netty；Filter 在 Cluster 内，每次重试重走一遍。
9. 服务端：HeaderExchangeHandler → DubboProtocol.reply → getInvoker(exporterMap) → Filter → AbstractProxyInvoker → Wrapper → 实现类。
10. 「同步」发生在 `InvocationUtil#invoke` 的 `recreate()`；底层始终是异步 + 请求 ID 配对。
11. FrameworkModel → ApplicationModel → ModuleModel → ServiceModel；每层带 `ExtensionDirector` + `ScopeBeanFactory` + ClassLoader。
12. 3.x 引入 ScopeModel 是为了多应用/多模块隔离与可控销毁；它给骨架，不给纪律。
13. 分层是逻辑分层（Config 直接 new URL，Protocol 直接读字符串），弱类型错误运行期才暴露；Wrapper 是生成的 if/else 分派，不是反射；链路 20+ 帧，排障先看异常定段位再 dump URL。

> 一句话：**Dubbo 的十层不是在炫技，而是在回答「哪些东西将来可能要换」——协议、序列化、注册中心、路由、容错各占一层；URL 让它们不必改接口就能换，Invoker 让它们能串成一条链，ScopeModel 让它们能在同一个 JVM 里互不打扰。**

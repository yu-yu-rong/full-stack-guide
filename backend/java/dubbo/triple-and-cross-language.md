# Triple 协议与跨语言调用：HTTP/2、gRPC 兼容、流式与服务网关穿透

> 一句话概括：Triple 把 Dubbo 的 RPC 语义投影到标准 HTTP 上——用 HTTP/2 的流承载多路复用、用 protobuf 的字节布局与 gRPC 对齐、用 `:path` 与 header 让七层网关不解析 body 就能路由；
> 代价是通用性税（帧开销、TCP 队头阻塞、网关超时）和「100% 兼容 gRPC」背后的模式边界。

预计阅读时间：大约 80 分钟

所属主题：[Dubbo 常见面试题总结](summary.md)

本文以 **Dubbo 3.3.x** 为基线（写作时最新 3.3.7）。3.0 引入 Triple；3.3 的 **Triple X** 把 HTTP/1、HTTP/2、HTTP/3、REST 与 Servlet 端口复用作为一等能力；3.3.6 引入 Mutiny（PR #15537），3.3.7 补齐背压 API。**版本澄清**：Java 3.3.6 release note 中没有「Triple keepalive/连接池」条目（dubbo-go 3.3.0 有），本文对该项标注「未核验」。

源码锚点用 `类名#方法名`。3.2.6（携程分支，本地源码树）逐行核对；3.3 分支通过 GitHub 与官方文档核对，差异单独注明。未验证项会明确写出「未核验」。

---

## 0. 阅读路线

| 读者 | 建议阅读 | 关注点 |
| --- | --- | --- |
| 初级（1 年内） | 1、2.1、2.3、3.1~3.2、5.4 | Triple 解决什么问题、一次调用长什么样、unary 怎么写、怎么用 curl 调 |
| 中级（1~3 年） | 2.2~2.4、3.2~3.4、4、5.1~5.3、6 | 与 gRPC 的异同、四种流式、两种服务定义、互操作与状态码 |
| 高级（3 年+） | 3.4、3.5、7、9.2、11 | 背压实现、连接与 HPACK 成本、跨语言能力缺口、TCP 队头阻塞与重试语义 |
| 选型/架构 | 1.3、4.3、5.3、8、10、11.6 | 新项目选 tri 还是 dubbo、存量怎么灰度、REST/Pixiu 怎么摆、什么场景不该用 |

目录：

1. 为什么需要 Triple：dubbo 协议的三个天花板
2. Triple 协议设计：把 RPC 投影到 HTTP/2
3. 四种调用模式：unary 与三种流
4. 服务定义的两种方式：protobuf IDL 与 Java 接口
5. 与 gRPC 的互操作：双向调用、网关与 cURL
6. 异常与状态码映射：从 Java 异常到 gRPC status
7. 性能：多路复用、HPACK、连接池与对比口径
8. REST 与 Pixiu：对外开放的两种姿势
9. 多语言生态：现状与互通边界
10. 选型与迁移：默认协议、双协议灰度与不适用场景
11. 边界与代价：队头阻塞、网关超时、重试与调试
12. 高频追问集
13. 参考资料
附：一页速记

---

## 1. 为什么需要 Triple：dubbo 协议的三个天花板

### 1.1 dubbo 协议做对了什么、卡在哪

**结论**：dubbo 协议是一套为「Java 单语言、内网高频、SDK 对 SDK」优化的私有二进制协议：16 字节定长头 + 请求 ID + Hessian2 body，在一条 TCP 长连接上做请求复用。它在自己的目标场景里非常高效，但它的高效来自「两端都懂这套私有语义」，这正是它跨不出去的原因。

dubbo 协议的报文骨架（3.x 仍是 16 字节头）：

```text
+----------------+---------+-----------+------------------+------------------+-------------+
| magic(2)=0xdabb| flag(1) | status(1) | request id (8B)  | body length (4B) | body ...    |
+----------------+---------+-----------+------------------+------------------+-------------+
```

三个天花板可以归纳成一句话：**dubbo 协议把「方法、参数、超时、附件」都编码进了私有字节流，任何不懂这套字节流的中间设备都只能当它是 TCP 流量。**

| 天花板 | 具体表现 | 典型故障 |
| --- | --- | --- |
| 跨语言 | 非 Java 语言要实现协议头、Hessian2、泛化、治理语义，成本极高；生产成熟度最高的是 Java/Go，Rust/Python/Node 仍早期或能力不全 | 新语言团队被迫写 HTTP 适配层，或直接不用 Dubbo |
| 网关/七层负载 | L7 网关要按方法路由、按 header 灰度，必须解完整包；解包就要知道序列化方式与服务元数据 | 网关只能做四层转发，灰度/鉴权/限流下沉不到方法级 |
| HTTP 生态 | 浏览器、curl、WAF、Mesh、OpenTelemetry 的 HTTP 语义都用不上；TLS/mTLS 之外的观测手段很少 | 每次接前端或跨团队都要加一层协议转换，转换层成为瓶颈和故障点 |

**边界**：这三个天花板不是「性能不够」，而是「通用性不够」。如果系统永远只有 Java、永远在内网、永远不经过七层设备，dubbo 协议仍然是很好的选择；Triple 的价值只在跨边界时兑现。

### 1.2 Triple 要解决的三个问题

**结论**：Triple 的目标不是「把 dubbo 协议换成 HTTP」，而是**用 HTTP 的通用语义重新表达 RPC**，从而同时解决互通、穿透、流式三件事。

| 目标 | 机制 | 直接收益 |
| --- | --- | --- |
| 互通 | 复用 gRPC 的帧格式、protobuf 的字节布局、17 个标准状态码 | gRPC 客户端/服务端可以零适配互调；多语言直接用官方 gRPC SDK |
| 穿透 | 方法信息放进 `:path`，超时/版本/分组放进 header，body 只放业务消息 | 七层网关按 path/header 路由，不必解析 body；Mesh、WAF、APM 都能识别 |
| 流式 | HTTP/2 的 stream 承载多次消息，DATA 帧按序传输，窗口做背压 | 大结果集、实时推送、双向对话不必拆成多次 RPC |

一句话对比：

```text
dubbo 协议：TCP 上的一条私有字节流，请求 ID 复用，body 里什么都有
Triple    ：HTTP/2 上的一条条标准 stream，path/header 是元数据，DATA 里只有消息
```

**边界**：Triple 的「通用」是用「HTTP 的约束」换来的——必须遵守 HTTP/2 的流控、header 大小、连接生命周期；这些约束在纯内网 RPC 里是额外成本。第 11 章会把账算清楚。

### 1.3 一句话边界：什么时候 Triple 不是答案

- **纯 Java、极低延迟、无网关**：dubbo 协议头更短、CPU 更省，Triple 的 HTTP/2 帧与 HPACK 是净开销；除非需要流式或跨语言，否则没有必须换的理由。**超大报文（单次数 MB）** 也会被流控窗口、帧大小、网关缓冲放大，dubbo 协议 + 合理分片可能更简单。
- **客户端还是 Dubbo 2.x**：老客户端不会说 `tri`，必须双协议暴露或先升级。**网关只支持 HTTP/1.1 且会缓冲响应**：unary 还能走 JSON 子协议，streaming 会被截断。

---

## 2. Triple 协议设计：把 RPC 投影到 HTTP/2

### 2.1 两条子协议：这是理解 Triple 的第一把钥匙

**结论**：Triple 不是一条协议，而是**两条共享 HTTP 传输层的子协议**：一条是「精简 HTTP RPC」，只做 unary，跑 HTTP/1 和 HTTP/2；另一条是「gRPC 扩展」，跑 HTTP/2，做 unary + streaming，并保持与 gRPC 兼容。Dubbo 服务端可同时提供这两个入口，按 `content-type` 与 path 分派；但**标准 gRPC 客户端只在 protobuf IDL 模式下可用**——Java 接口模式只有 wrapper，gRPC 客户端解不了。

| 维度 | HTTP RPC 子协议 | gRPC 扩展子协议 |
| --- | --- | --- |
| 传输/模式 | HTTP/1、HTTP/2（3.3 含 HTTP/3）；仅 unary | HTTP/2（3.3 含 HTTP/3）；unary + 三种流 |
| content-type | `application/json`、`application/proto` | `application/grpc`、`application/grpc+proto`、`application/grpc+json`；Java 接口模式 `application/triple+wrapper` |
| 元数据/状态 | HTTP header（`tri-service-*`）；HTTP status + JSON body | header/trailer（`grpc-timeout`、`grpc-status`、`grpc-message`） |
| 用途/兼容 | curl/浏览器、REST、HTTP/1 unary；不兼容 gRPC | 服务间 RPC、流式、gRPC 互通；protobuf 模式下兼容 |

官方规范明确写了两条：一条「支持 HTTP/1 和 HTTP/2、仅 unary」，另一条「基于 gRPC 扩展、保持 100% 兼容、仅 HTTP/2、支持 streaming」。**很多「Triple 到底兼不兼容 gRPC」的争论，根源是把两条混成一条。**

**机制（服务端怎么分派）**：3.2.6 的 `TripleProtocol#export` 把 Invoker 注册进 `PathResolver`（`TriplePathResolver` 内部是 `ConcurrentHashMap<String, Invoker>`），请求到达后按 path 找回 Invoker；`PortUnificationExchanger` 绑定默认端口 50051（`TripleProtocol#getDefaultPort`）。3.3 增加 REST 映射、Servlet 端口复用与 `Http3Exchanger`，但「按 path 找 Invoker」的主干没变。

**边界**：共享端口不等于共享语义；排障时先看 `content-type`，就能判断请求落在哪条子协议上。

### 2.2 与 gRPC 的关系：同帧格式，不同「外壳」

**结论**：Triple 的 gRPC 扩展子协议在**线格式**上与 gRPC 一致；差异集中在**wrapper 类型、Dubbo 扩展 header、HTTP/1 支持、非 protobuf 序列化**四件事上。

具体来说，HEADERS/DATA/trailers 结构、5 字节消息前缀（1 字节压缩标志 + 4 字节大端长度）、`/{service}/{method}` path、17 个状态码、`te: trailers` 约定，Triple 与 gRPC 一致；差异在：

| 维度 | gRPC | Triple（gRPC 扩展） | 影响 |
| --- | --- | --- | --- |
| content-type | `application/grpc`、`application/grpc+proto`、`application/grpc+json`（均为 gRPC 标准） | 额外扩展 `application/triple+wrapper` | 仅 wrapper 是 Dubbo 扩展 |
| 超时 | `grpc-timeout: 1S`（带单位） | gRPC 模式用 `grpc-timeout`；HTTP RPC 模式用 `tri-service-timeout`（毫秒） | 混用时容易写错单位 |
| Dubbo 元数据 | 无 | `tri-service-version`、`tri-service-group`、`tri-consumer-appname`、`tri-trace-*` | 版本/分组/灰度可在网关按 header 做 |
| HTTP/1 与序列化 | 不支持 HTTP/1；仅 protobuf | HTTP/1 unary；Java 接口模式可用 Hessian/JSON wrapper | 跨语言只在 protobuf 模式成立 |

**「100% 兼容」的准确含义**：官方文档的表述是「Triple 在 HTTP/2 实现上（包含 Streaming RPC）保持与标准 gRPC 协议完全一致」，前提是**使用 protobuf IDL 定义服务**。Java 接口模式走 `application/triple+wrapper`，body 是 Dubbo 自己的 wrapper 编码，标准 gRPC 客户端无法解码——这时不能对外宣称「gRPC 可调」。面试里把这句话说清楚，比背「100% 兼容」更加分。

### 2.3 一次 unary 调用的 header/path/body/trailers 结构

**结论**：一次 Triple unary 调用在 HTTP/2 上就是「一个 HEADERS 帧 + 一个 DATA 帧 + 一个 trailers HEADERS 帧」，RPC 的方法、超时、版本、状态分别落在 `:path`、header、DATA、trailer 四个位置。

```mermaid
sequenceDiagram
    autonumber
    participant C as 客户端
    participant G as 七层网关
    participant S as 提供端
    C->>G: HEADERS :path=/pkg.Greeter/greet<br/>content-type=application/grpc+proto te=trailers
    C->>G: DATA [1B flag + 4B len + protobuf]
    G->>S: 按 :path 路由，透传 HEADERS/DATA（不解析 protobuf）
    S->>S: PathResolver → Invoker → 业务实现
    S-->>G: HEADERS 200 + DATA + trailers grpc-status=0
    G-->>C: 原样回传，trailers 不被缓冲丢弃
```

请求侧的关键字段：

| 位置 | 字段 | 示例 | 作用 |
| --- | --- | --- | --- |
| 伪头 | `:method` / `:path` | `POST` / `/org.apache.dubbo.samples.tri.unary.Greeter/greet` | 只接受 POST；path = 服务名 + 方法名，大小写敏感 |
| 伪头 | `:authority` | `127.0.0.1:50051` | 目标地址，网关按它选 upstream |
| header | `content-type` | `application/grpc+proto` | 决定走哪条子协议/哪种序列化 |
| header | `te` | `trailers` | 告诉中间设备「我要收 trailer」，gRPC 代理据此判断兼容性 |
| header | `grpc-timeout` | `3S` / `3000m` | 带单位；HTTP RPC 模式则用 `tri-service-timeout: 3000`（毫秒） |
| header | `tri-service-version` / `tri-service-group` | `1.0.0` / `gray` | Dubbo 版本与分组，参与发现、路由、灰度 |
| DATA | 5 字节前缀 + payload | `00 000000 0A 05 ...` | 1 字节压缩标志 + 4 字节大端长度 + 消息体 |
| trailer | `grpc-status` | `0` | 0 = OK，非 0 见第 6 章 |
| trailer | `grpc-message` | `%E4%B8%9A%E5%8A%A1...` | 百分号编码的错误描述 |

把上面的字段按帧顺序摆开就是：`HEADERS(:path/content-type/te/grpc-timeout)` → `DATA(00 + 长度 + protobuf)` → `HEADERS(grpc-status: 0)`。HTTP/2 语义如此，HPACK 只改变编码，不改变结构。

**HTTP/1 的 unary**：没有二进制帧，就是普通 POST。path 仍是 `/{service}/{method}`，`content-type: application/json`，body 是「按方法参数顺序组成的 JSON 数组」（规范原文：「将 rpc 方法的参数按顺序组装进 Array 后进行 json 序列化」）。protobuf 模式下官方 curl 示例又给了裸对象 `{"name":"Dubbo"}`，与规范的「单元素数组」表述不完全一致——**以实际版本文档/抓包为准**，这是规范文本自身的一处不一致。

**边界与代价**：
- header 是明文（HPACK 压缩但不加密），敏感信息不要放 attachment；TLS 只保护传输，不保护网关日志。
- 中间设备若丢弃 trailer，客户端只能看到 `:status=200` 而拿不到 `grpc-status`，表现为「调用成功但结果是空」——这是网关配置最常见的坑。
- `:path` 大小写敏感，Java 接口 FQN 与 proto 的 `package.Service` 必须完全一致，否则 404/找不到 Invoker。

**实践/追问**：抓包时先看 `content-type` 判子协议，再看 `:path` 判服务名，最后看 trailer 判业务结果；三者缺一，排障就会在错误的方向上打转。

### 2.4 3.0 与 3.3 的差异：从「gRPC 兼容层」到「HTTP 一等公民」

3.0 的 Triple 主要是「与 gRPC 兼容的 HTTP/2 RPC」；3.3 的 **Triple X** 把它扩成「同时覆盖南北向与东西向的 HTTP RPC」：传输从 HTTP/2 扩到 HTTP/1、HTTP/2、HTTP/3（HTTP/3 走 QUIC，默认用 Alt-Svc 协商）；服务定义增加 Spring MVC/JAX-RS 注解与 Basic REST 方言，REST 不再是独立协议扩展；端口可复用 Spring Boot Servlet 端口；响应式在 StreamObserver/Reactor 之外增加 Mutiny（3.3.6）；背压 API 在 3.3.7 补齐；扩展点增加到 20+。

**边界**：3.3 的新能力不意味着 3.0 的部署方式失效。老项目升级后，原有的 `tri://` 地址、protobuf 服务、StreamObserver 代码仍然可用；REST/HTTP3/Servlet 是增量能力，按需开启。

---

## 3. 四种调用模式：unary 与三种流

### 3.1 模式矩阵

| 模式 | `RpcType` | 请求 | 响应 | HTTP 映射 | 典型场景 | 重试友好度 |
| --- | --- | --- | --- | --- | --- | --- |
| Unary | `UNARY` | 1 条 | 1 条 | 1 个 stream，1 请求 + 1 响应 | 常规查询/下单 | 高（幂等时） |
| 服务端流 | `SERVER_STREAM` | 1 条 | N 条 | 1 个 stream，客户端半关闭后服务端连续发 | 大结果集、订阅、导出 | 低（重发会重复消费） |
| 客户端流 | `CLIENT_STREAM` | N 条 | 1 条 | 1 个 stream，客户端连续发后等一个响应 | 批量上传、聚合计算 | 低（难判断已发送部分） |
| 双向流 | `BI_STREAM` | N 条 | N 条 | 1 个 stream，两端独立读写 | 实时对话、协同、推送 | 最低（无断点续传） |

**结论**：四种模式在协议层都是「一个 HTTP/2 stream 上的多次 DATA」，区别只在「谁先发、发几条、谁先半关闭」。框架通过方法签名推断 `RpcType`，`TripleInvoker#doInvoke` 里就是 `switch (methodDescriptor.getRpcType())` 四个分支。

### 3.2 Java 接口声明与消费（无 IDL）

先看接口。**方向规则只有一条**：方法参数里的 `StreamObserver` 是**响应流**（服务端往里写），方法返回的 `StreamObserver` 是**请求流**（客户端往里写）。

```java
import org.apache.dubbo.common.stream.StreamObserver;

public interface GreeterService {

    // 1. unary
    String greet(String name);

    // 2. 服务端流：入参普通，出参是响应流
    void greetServerStream(String name, StreamObserver<String> response);

    // 3. 客户端流：入参是请求流，出参普通
    String greetClientStream(StreamObserver<String> request);

    // 4. 双向流：入参是响应流，返回值是请求流
    StreamObserver<String> greetBidiStream(StreamObserver<String> response);
}
```

服务端实现只需按签名返回单值、或往 `response` 里 `onNext`/`onCompleted`；双向流返回一个「收到请求就写响应」的 `StreamObserver`。关键约束是 `onCompleted()` 只能调一次、回调里不要阻塞、并发写要串行化（3.2.6 的 `TripleInvoker` 内部有容量 256 的 `TripleWriteQueue`）。

客户端消费：

```java
@DubboReference(protocol = "tri")
private GreeterService greeter;

public void demo() {
    greeter.greetServerStream("dubbo", new StreamObserver<String>() {
        @Override public void onNext(String data) { System.out.println("recv " + data); }
        @Override public void onError(Throwable t) { t.printStackTrace(); }
        @Override public void onCompleted() { System.out.println("done"); }
    });

    StreamObserver<String> request = greeter.greetBidiStream(/* 省略响应观察者 */);
    request.onNext("a");
    request.onCompleted();
}
```

### 3.3 proto IDL 声明与生成代码

用 IDL 时，四种模式直接写在 `service` 里：

```protobuf
syntax = "proto3";
option java_multiple_files = true;
option java_package = "com.example.demo";
package com.example.demo;

message GreeterRequest { string name = 1; }
message GreeterReply   { string message = 1; }

service Greeter {
  rpc greet            (GreeterRequest) returns (GreeterReply);
  rpc greetServerStream(GreeterRequest) returns (stream GreeterReply);
  rpc greetClientStream(stream GreeterRequest) returns (GreeterReply);
  rpc greetBidiStream  (stream GreeterRequest) returns (stream GreeterReply);
}
```

3.3.0+ 用 `org.apache.dubbo:dubbo-maven-plugin` 生成，`dubboGenerateType` 选 `tri` 或 `tri_reactor`；3.3 之前用 `protobuf-maven-plugin` + `dubbo-compiler`（`mainClass=org.apache.dubbo.gen.tri.Dubbo3TripleGenerator`），编译器版本必须与核心版本一致。

生成物里会有 `DubboGreeterTriple.java`，服务端继承 `DubboGreeterTriple.GreeterImplBase`，按 `GreeterReply greet(GreeterRequest)`、`void greetServerStream(GreeterRequest, StreamObserver<GreeterReply>)` 等签名实现即可（写法与 3.2 的 Java 接口实现一致，只是参数/返回值换成生成的消息类）。

客户端用生成的 `Greeter` stub：`ReferenceConfig<Greeter>` 设 `setInterface(Greeter.class)` 与 `setUrl("tri://127.0.0.1:50051")`，`setCheck(false)` 后 `get().greet(...)` 即可。

**边界**：IDL 模式的方法名、参数、返回值都由 proto 决定，Java 侧不能重载、不能用泛型、不能传 `null`（proto3 的标量默认值无法区分「未设置」与「设为 0」）。这些限制在 4.1 的对比表里展开。

### 3.4 流控与背压：HTTP/2 窗口 + 应用层 `request(n)`

**结论**：Triple 的背压分两层——**传输层**用 HTTP/2 的 flow-control window 防止接收缓冲区被打爆，**应用层**用 `request(n)` 让消费者按处理能力拉取消息。3.3.7 之前主要是自动流控；3.3.7 补齐了与 gRPC 兼容的手动背压 API。

**机制**：HTTP/2 每条 stream 和整条连接各有一个接收窗口。Triple 的 `TripleHttp2LocalFlowController` 继承 `DefaultHttp2LocalFlowController`，关闭 Netty 自动流控（`AUTO_STREAM_FLOW_CONTROL=false`）：每收一帧扣窗口，应用 `consumeBytes` 归还，累计到阈值（默认 50%）才发 `WINDOW_UPDATE`。应用层用 `isReady()`/`setOnReadyHandler()` 控制发送，用 `disableAutoRequestWithInitial(int)`（客户端，必须在 `beforeStart()` 里调）/`disableAutoRequest()`（服务端）+ `request(n)` 控制接收。**`request(n)` 线程安全，但忘了调用会永久卡住。**

```mermaid
flowchart LR
    P["生产者<br/>业务线程"] -->|"isReady() ?"| Q{"可写?"}
    Q -->|"是"| W["onNext(msg)"]
    Q -->|"否"| R["注册 setOnReadyHandler<br/>等下次可写"]
    W --> N["HTTP/2 DATA 帧"]
    N --> B["接收缓冲区<br/>窗口递减"]
    B --> C["消费者 onNext"]
    C -->|"处理完 request(1)"| U["consumeBytes → WINDOW_UPDATE"]
    U --> P
```

**边界与代价**：
- **背压只在 HTTP/2（及 3.3 的 HTTP/3）成立**；HTTP/1 的 unary 子协议没有流，谈不上背压。
- `request(n)` 是「信用制」，不是「限流」：它保护的是内存与消费速度，不保护下游数据库；业务限流仍要靠 Sentinel/令牌桶。
- 手动模式最容易出的故障是「忘了 `request`」——流建立后一条消息都不来，日志里没有任何错误，只有超时。
- `setOnReadyHandler` 的回调里不要调 `onNext` 以外的阻塞逻辑；发送端要自己维护待发队列，否则「可写」瞬间会被其它线程抢走。

### 3.5 流式调用的工程边界

流式把「一次调用」拉长成「一段会话」，工程问题随之变化：网关 idle timeout 会断开长时间无数据的流（需要心跳），客户端 `onCompleted` 后服务端可能还在发（半关闭要处理好），客户端断开要能让服务端停止计算（取消传播），同一 stream 内有序但不同 stream 无序（全局有序要单 stream 或业务排序），发送过快会撑大缓冲区（`isReady` + 有界队列），监控也要按 stream 而不是按请求打点。

---

## 4. 服务定义的两种方式：protobuf IDL 与 Java 接口

### 4.1 protobuf IDL：跨语言的唯一正确姿势

**结论**：IDL 是「契约先行」：`.proto` 是唯一事实源，Java/Go/Rust/Node 各自生成 stub，服务名、字段编号、类型在编译期固定。它是 gRPC 互通和跨语言的前提。

工作流：

```text
.proto ──protoc + dubbo 插件──> DubboGreeterTriple.java + Greeter.java + 消息类
   │
   ├─ 服务端：继承 GreeterImplBase，@DubboService(protocol="tri")
   └─ 客户端：ReferenceConfig<Greeter> 或 @DubboReference(protocol="tri")
```

**生成工具的两个时代**：
- 3.3.0+：`org.apache.dubbo:dubbo-maven-plugin`，`dubboGenerateType` 可选 `tri` / `tri_reactor`。
- 3.3.0 之前：`org.xolstice.maven.plugins:protobuf-maven-plugin` + `org.apache.dubbo:dubbo-compiler`，`mainClass=org.apache.dubbo.gen.tri.Dubbo3TripleGenerator`。**dubbo-compiler 版本必须与 Dubbo 核心版本一致**，否则生成代码可能编译不过。

**能力边界**（官方 Java Interface vs Protobuf 对比表的要点）：

| 特性 | Java 接口 | protobuf IDL | 说明 |
| --- | --- | --- | --- |
| 重载/泛型/继承 | 支持 | 不支持 | proto 方法名唯一、无泛型、service 不能继承 |
| null/多参数/0 参数 | 支持 | 不支持 | proto3 标量无 null；必须一个 request/response |
| 抽象类/接口/基础类型参数 | 支持 | 不支持 | 必须包成具体 message |
| 嵌套定义 | 支持 | 部分支持 | 仅 message/enum 嵌套 |

**边界与代价**：
- 工具链成本：protoc、插件、生成目录、IDE 索引；团队不熟 proto 时，review 成本会上升。
- 演进约束：字段编号一旦发布不能复用；删除字段要 `reserved`；改类型可能破坏兼容。
- `proto3` 的默认值陷阱：`int32 age = 1` 无法区分「没传」与「传 0」，需要 `optional` 或 `google.protobuf.Int32Value`。
- 生成代码体积：大 proto 会生成大量类，注意构建时间与包体积。

### 4.2 Java 接口：零 IDL 的迁移友好模式

**结论**：Java 接口模式让存量 Dubbo 服务只改一个 `protocol` 配置就能跑在 Triple 上；序列化可以用 Hessian2、Fastjson2、JSON；JDK 序列化在 3.3 默认不支持（需额外引入 `org.apache.dubbo.extensions:dubbo-serialization-jdk:3.3.0`），不推荐。服务定义完全沿用 Java 类型系统。代价是**只对 Java 友好**，且 body 是 Dubbo 自己的 wrapper 编码，标准 gRPC 客户端调不了。

```java
public interface OrderService {
    OrderDTO findById(long id);
    List<OrderDTO> query(OrderQuery query);
}

@DubboService(protocol = "tri")           // 提供端
public class OrderServiceImpl implements OrderService { /* ... */ }

@DubboReference(protocol = "tri")         // 消费端
private OrderService orderService;
```

**机制**：Java 接口模式下，Triple 仍然走 HTTP/2（或 HTTP/1 unary），但 `content-type` 是 `application/triple+wrapper`；请求体不是 protobuf，而是 Dubbo 的 wrapper（方法名/参数类型/参数值 + 所选序列化）。服务端按 `/{interface}/{method}` 找到 Invoker，再用 `Wrapper` 分派。因此：
- 它能享受 Triple 的网关穿透、HTTP/2 多路复用、流式（用 `StreamObserver` 签名）；
- 它不能享受 gRPC 的跨语言互通，因为对端必须能解 wrapper。

**边界**：
- 跨语言团队不要用 Java 接口模式定义「公共契约」；它只适合 Java 内部服务或迁移过渡。
- 序列化选 Hessian2 时，其它语言基本无法解析；选 JSON 时理论可读，但 wrapper 结构仍是 Dubbo 私有约定，不如 proto 稳定。
- Java 接口模式仍不建议重载：网关按 `/{interface}/{method}` 路由时无法区分同名重载，路径/网关语义容易冲突。3.3.7 修复了 wrapper 重载解析的部分问题（#16325），但不改变「对外契约尽量避免重载」的建议。

### 4.3 选择矩阵与迁移建议

| 场景 | 推荐 | 理由 |
| --- | --- | --- |
| 新项目、未来可能跨语言 | protobuf IDL | 契约稳定、gRPC 互通、代码生成 |
| 存量 Java 服务、只想用上 Triple 的网关/流式 | Java 接口 | 改一个配置，零 IDL 成本 |
| 需要被标准 gRPC 客户端调用 | protobuf IDL | wrapper 模式 gRPC 解不了 |
| 需要 curl/浏览器直接调 | 两者都可（unary） | IDL 用 JSON mapping；Java 接口用 JSON 数组 |
| 需要对外 REST | 3.3 Triple REST（Java 接口 + 注解） | 直接导出 REST，不必再加网关转换 |

**迁移建议**：先让存量服务以 Java 接口模式双协议暴露（`ext-protocol: tri`），把「能否过网关、能否流式」验证掉；新服务和新契约直接用 IDL。等跨语言诉求出现时，再把公共契约抽成 proto，而不是一开始就要求全公司写 proto。

**一个容易忽略的冲突**：同一个 `interfaceName` 同时用 Java 接口模式和 IDL 模式发布时，path 可能相同（都可能是 `com.example.Greeter`），`PathResolver` 会互相覆盖或抛「Already exists an invoker」。要么用不同的服务名/包名，要么分端口，不要赌框架的注册顺序。

---

## 5. 与 gRPC 的互操作：双向调用、网关与 cURL

### 5.1 方向一：Dubbo 客户端调标准 gRPC 服务

**结论**：只要 gRPC 服务用 protobuf 定义，Dubbo 客户端把协议设为 `tri`、拿到同一个 proto 生成的 stub，就能像调 Dubbo 服务一样调它。注册中心可以不用，直接 `tri://host:port` 直连。

引用侧只改协议与地址：`@DubboReference(protocol = "tri", url = "tri://10.0.0.8:9090", check = false) private Greeter greeter;`，然后像本地方法一样调 `greeter.greet(...)`。

要点：
- gRPC 服务端如果是明文，`tri://` 即可；如果是 TLS，URL 加 `ssl-enabled=true` 或走 `tri://` + TLS 配置（具体参数随版本，未逐项核验）。
- gRPC 的 service name 必须与 proto 的 `package.Service` 完全一致；改包名等于改 path。
- 多个 gRPC 实例可以配多个 `tri://` 地址，Dubbo 的 Cluster/LoadBalance 仍然生效；此时治理能力是「Dubbo 客户端 + gRPC 服务端」的组合。
- 超时用 `timeout` 配置，Dubbo 会转成 `grpc-timeout`；不要同时在两侧配不同的超时，否则排障时很难判断是谁先断。

### 5.2 方向二：标准 gRPC 客户端调 Dubbo Triple 服务

**结论**：Dubbo 服务端用 **protobuf IDL 模式**发布，标准 gRPC 客户端用同一个 proto 生成 stub，直连 `host:50051`，即可互调。**Java 接口模式不行**——content-type 是 `application/triple+wrapper`，gRPC 客户端不会解。

Dubbo 服务端用 `@DubboService(protocol = "tri")` 发布 `DubboGreeterTriple.GreeterImplBase` 的实现即可（与 3.3 节的 IDL 实现相同）。

gRPC 客户端（grpc-java）：

```java
ManagedChannel channel = ManagedChannelBuilder
        .forAddress("127.0.0.1", 50051)
        .usePlaintext()                 // Dubbo 默认明文；生产用 TLS 时换成 useTransportSecurity()
        .build();

GreeterGrpc.GreeterBlockingStub stub = GreeterGrpc.newBlockingStub(channel);
GreeterReply reply = stub.greet(
        GreeterRequest.newBuilder().setName("from-grpc").build());
System.out.println(reply.getMessage());
```

**要点**：服务名/包名必须与 proto 一致（生成代码的 `package` 就是 gRPC 的 service name）；端口默认 50051，若配了 `ext-protocol: tri` 单端口复用，gRPC 要连 dubbo 端口（如 20880）并确认 h2c/ALPN 已开；health check 可复用 `TriBuiltinService`，reflection 是否默认开启未核验；proto 里定义了 `stream` 就能流式互调。

### 5.3 七层网关穿透：网关不需要懂 protobuf

**结论**：Triple 能过七层网关，不是因为网关支持 Dubbo，而是因为**网关只需要读 HTTP 语义**：`:path` 决定路由，`content-type` 决定是否走 gRPC 处理链，header 决定灰度/超时，body 原样转发。这就是「穿透」的本质。

| 网关 | 支持方式 | 关键配置 | 注意 |
| --- | --- | --- | --- |
| Nginx | `grpc_pass`（1.13.10+） | `listen 443 ssl http2;`、`grpc_pass grpc://backend:50051;`、`grpc_buffering off;`、调大 `grpc_read_timeout` | 需要 HTTP/2 端到端；不原生支持 gRPC-Web |
| Envoy | 原生 HTTP/2 + gRPC 支持 | `codec_type: AUTO`、按 `prefix` 路由、`grpc_stats` | trailer 透传完整；适合 Mesh |
| Spring Cloud Gateway | 基于 Netty 的 HTTP 代理 | `Path` predicate、上游 HTTP/2 配置 | 响应聚合/缓冲会破坏 streaming；需按版本文档验证 |
| APISIX / Higress | triple 代理 / HTTP→Dubbo 转换 | 上游 scheme 设为 `grpc`/`http2`；协议转换配置 | APISIX 有 triple 示例；Higress 适合暴露存量 Dubbo |

**网关配置的共同底线**：客户端到网关、网关到上游都要 h2（TLS+ALPN 或 h2c）；关闭 response buffering；`grpc_read_timeout`/`grpc_send_timeout`/LB idle timeout 都要覆盖最长流；保留 trailer（上线前用一次失败调用验证 `grpc-status` 是否到达）。

**边界**：七层网关能路由，不等于能治理。按方法限流、按参数鉴权、payload 校验仍然要网关解析 body 或交给服务端 Filter；Triple 只是把「路由所需的最小元数据」放到了 header 里。

### 5.4 cURL 与浏览器直接调用

**结论**：Triple 的 unary 可以直接用 curl 调，这是它相对 gRPC 最实用的差异之一；streaming 不适合 curl（需要 HTTP/2 流式客户端）。

**protobuf IDL 模式（官方示例）**：

```bash
curl \
  --header "Content-Type: application/json" \
  --data '{"name":"Dubbo"}' \
  http://localhost:50051/org.apache.dubbo.samples.tri.unary.Greeter/greet/
```

响应是 protobuf 的 JSON mapping，如 `{"message":"hello,Dubbo"}`。

**Java 接口模式（按规范）**：body 是参数数组，需带 `tri-protocol-version`，例如 `--data '["Dubbo"]'`；参数顺序必须与方法签名一致，参数名不可靠。

**3.3 的 REST 风格（Triple X）**：默认导出到 `/{interface}/{method}`，参数走 query：

```bash
curl -v "http://127.0.0.1:8081/org.apache.dubbo.rest.demo.DemoService/hello?name=world"
# => 200, content-type: application/json, "Hello world"
```

**常见坑**：path 末尾斜杠在官方 IDL 示例（带 `/`）与 Java 接口示例（不带）之间不一致，先用服务端日志确认；`Content-Type` 必须是 `application/json` 或 `application/grpc+json`（`text/json` 会 415）；Java 接口模式的 JSON 数组顺序必须与方法参数一致；返回非 200 时 body 可能是 `{"status":20,"message":"..."}`，不要只看 HTTP status。

### 5.5 互操作边界清单

| 场景 | 可行性 | 关键前提 |
| --- | --- | --- |
| gRPC ↔ Dubbo（双向） | 可行 | 同一 proto、服务名一致、HTTP/2 明文或 TLS |
| gRPC 客户端 → Java 接口模式 | 不可行 | `application/triple+wrapper` 非 gRPC 标准 |
| curl → unary | 可行 | JSON 子协议/REST；Java 接口模式用参数数组 |
| 浏览器/curl → streaming | 不实用 | 需要 HTTP/2 流式客户端；浏览器缺 trailer 语义 |
| 七层网关 → streaming | 可行 | HTTP/2 端到端、不缓冲、超时足够 |

---

## 6. 异常与状态码映射：从 Java 异常到 gRPC status

### 6.1 gRPC 的 17 个标准状态码

**结论**：Triple 的 gRPC 扩展子协议沿用 gRPC 的状态码集合（`TriRpcStatus.Code`，3.2.6 与 3.3 都是 0~16）。这些码是跨语言错误契约的「最大公约数」，比 Java 异常类名可靠得多。

| 码 | 名称 | 何时出现 |
| --- | --- | --- |
| 0 / 1 / 2 | `OK` / `CANCELLED` / `UNKNOWN` | 成功 / 客户端取消 / 未映射异常 |
| 3 / 4 / 5 | `INVALID_ARGUMENT` / `DEADLINE_EXCEEDED` / `NOT_FOUND` | 参数非法 / 超时 / 资源不存在 |
| 6 / 7 / 8 | `ALREADY_EXISTS` / `PERMISSION_DENIED` / `RESOURCE_EXHAUSTED` | 幂等冲突 / 鉴权失败 / 限流配额 |
| 9 / 10 / 11 | `FAILED_PRECONDITION` / `ABORTED` / `OUT_OF_RANGE` | 状态非法 / 并发冲突 / 越界 |
| 12 / 13 | `UNIMPLEMENTED` / `INTERNAL` | 方法不存在 / 序列化或框架错误 |
| 14 / 15 / 16 | `UNAVAILABLE` / `DATA_LOSS` / `UNAUTHENTICATED` | 连接失败/熔断 / 解码失败 / 未认证 |

### 6.2 映射链：Java 异常 → TriRpcStatus → gRPC/HTTP

**结论**：Dubbo 不是「原样把 Java 异常扔过去」，而是先归一化成 `TriRpcStatus`（code + cause + description），再按对端能力编码。核心入口是 `TriRpcStatus#getStatus(Throwable, String)`。

源码（3.3，简化）：

```java
static TriRpcStatus getStatus(Throwable t, String desc) {
    if (t instanceof StatusRpcException) return ((StatusRpcException) t).getStatus();
    if (t instanceof HttpStatusException) {
        return new TriRpcStatus(httpStatusToGrpcCode(((HttpStatusException) t).getStatusCode()), t, desc);
    }
    if (t instanceof RpcException) {
        return new TriRpcStatus(dubboCodeToTriCode(((RpcException) t).getCode()), t, desc);
    }
    if (t instanceof TimeoutException) return new TriRpcStatus(Code.DEADLINE_EXCEEDED, t, desc);
    return new TriRpcStatus(Code.UNKNOWN, t, desc);
}
```

Dubbo 错误码 → gRPC 码（3.3 源码核对）：

| Dubbo `RpcException` 码 | gRPC 码 |
| --- | --- |
| `TIMEOUT_EXCEPTION` / `TIMEOUT_TERMINATE` | `DEADLINE_EXCEEDED` |
| `FORBIDDEN_EXCEPTION` | `PERMISSION_DENIED` |
| `AUTHORIZATION_EXCEPTION` | `UNAUTHENTICATED` |
| `LIMIT_EXCEEDED_EXCEPTION` / `NETWORK_EXCEPTION` | `UNAVAILABLE` |
| `METHOD_NOT_FOUND` | `UNIMPLEMENTED` |
| `SERIALIZATION_EXCEPTION` | `INTERNAL` |
| 其它 | `UNKNOWN` |

gRPC 码 → HTTP status（3.3 源码核对，用于 HTTP RPC 子协议/REST 场景）：

| gRPC 码 | HTTP |
| --- | --- |
| `OK` / `CANCELLED` | 200 / 499（Nginx 约定） |
| `UNKNOWN` / `DATA_LOSS` / `INTERNAL` | 500 |
| `INVALID_ARGUMENT` / `FAILED_PRECONDITION` / `OUT_OF_RANGE` | 400 |
| `UNAUTHENTICATED` / `PERMISSION_DENIED` / `NOT_FOUND` | 401 / 403 / 404 |
| `ALREADY_EXISTS` / `ABORTED` / `RESOURCE_EXHAUSTED` | 409 / 429 |
| `DEADLINE_EXCEEDED` / `UNIMPLEMENTED` / `UNAVAILABLE` | 504 / 501 / 503 |

### 6.3 业务异常能不能「原样」返回

**结论**：能返回「异常类型 + message + stacktrace」是有条件的：Dubbo 侧有异常传播机制（`ExceptionFilter` 把异常信息放进响应），但**跨 gRPC 时对端只认 status code + message + details**，Java 异常类名不会自动变成 gRPC 语义。

实践建议：
- **对外契约用状态码，不用异常类**：`NOT_FOUND`、`INVALID_ARGUMENT`、`FAILED_PRECONDITION` 跨语言都能识别；业务错误码放 `grpc-message` 或响应 body。
- 未捕获的运行时异常通常落 `UNKNOWN`/`INTERNAL`；不要把内部堆栈透给外部调用方。
- 超时映射 `DEADLINE_EXCEEDED` 而不是 `UNAVAILABLE`——后者会诱发重试。

### 6.4 错误详情（Status details）

gRPC 的标准做法是用 `google.rpc.Status` + `Any` 携带 details，放在 `grpc-status-details-bin` trailer 里。Triple 的头常量里确实有 `grpc-status-details-bin`（`TripleHeaderEnum.STATUS_DETAIL_KEY`），但 3.3 的 `TriRpcStatus` 只有 `code`、`cause`、`description` 三个字段：

```java
public final Code code;
public final Throwable cause;
public final String description;
```

**这说明**：Dubbo 自身构造错误时，details 就是 `description` 字符串，没有 `Any` 列表；对端 gRPC 返回的 `grpc-status-details-bin` 是否被解析/透传，3.3 源码中未确认——**未核验**。

工程替代方案：把结构化错误放进响应 message 的 `error` 字段（proto 定义，跨语言最稳），或放进自定义 header；真需要 `google.rpc.Status` 时用 gRPC 原生客户端/服务端。**边界**：`grpc-message` 有 1KB 限制（`limitSizeTo1KB`）且要做百分号编码，大段 JSON 会被截断。

---

## 7. 性能：多路复用、HPACK、连接池与对比口径

### 7.1 HTTP/2 多路复用 vs dubbo 协议的单连接复用

| 维度 | dubbo 协议 | Triple（HTTP/2） |
| --- | --- | --- |
| 连接 | 一条 TCP，请求 ID 配对 | 一条 TCP，多个 stream ID |
| 并发单位 | 请求 | stream |
| 响应顺序 | 可按 ID 乱序返回 | 同一 stream 内有序，不同 stream 可交错 |
| 流控 | 无应用层流控（靠 TCP + 线程池） | 连接级 + stream 级窗口 |
| 头部 | 16 字节定长 + 序列化 | HEADERS 帧 + HPACK |
| 队头阻塞 | 应用层无（ID 配对），TCP 层有 | 应用层无，TCP 层仍有 |
| 网关可见性 | 四层 | 七层 |

**结论**：两者都解决了「应用层队头阻塞」，但 Triple 多了一层「stream 级流控」和「标准头部」，换来网关可见性与流式；dubbo 协议的头更短、解析更直接，纯内网 RPC 的 CPU 开销更低。

### 7.2 HPACK：重复 header 的摊销

**机制**：HTTP/2 用 HPACK 压缩 header：静态表（常见 `:method`、`:path`、`content-type` 等）+ 动态表（本次连接内出现过的 header）+ Huffman 编码。Triple 的 `tri-service-version`、`tri-service-group`、`content-type` 在长连接上会被动态表索引，第二次之后只发一个索引号。

收益是小消息、高频调用时 header 开销显著下降，网关也能复用解码结果；代价是首次请求无收益、动态表吃内存、大 header 块可能造成 HPACK 头阻塞，配置不当还会把 token 放进动态表（敏感 header 应设为不索引）。

**边界**：HPACK 省的是 header，不省 body。如果你的 payload 是 10KB 的 JSON，header 压缩的收益可以忽略；如果 payload 只有几十字节，header 占比高，HPACK 才有意义。

### 7.3 连接池与 keepalive

**结论**：HTTP/2 的设计目标是「一条连接承载大量并发 stream」，所以 Triple 默认倾向**每个地址一条（或少量）连接**，而不是像 HTTP/1.1 那样开连接池。连接太多会浪费资源，也会让流控和拥塞控制失去意义。

**事实**：3.2.6 的 `PortUnificationExchanger.connect` 每个地址复用一条共享 HTTP/2 连接；dubbo 协议的 `connections` 参数不要盲目照搬；Java 3.3.6 release note 未列 keepalive（dubbo-go 3.3.0 有）；网关/LB 会断空闲连接，长流要心跳；`TripleInvoker` 的 `TripleWriteQueue(256)` 在高并发写时要关注队列满的背压。

**边界**：HTTP/2 的「一条连接」在丢包时会放大 TCP 队头阻塞（见 11.1）。对延迟极敏感、且无法上 HTTP/3 的场景，可以评估多连接分摊，但要用压测证明收益，而不是拍脑袋加连接。

### 7.4 与 gRPC 的性能对比口径

**结论**：在 protobuf IDL 模式下，Triple 与 gRPC 的**线格式几乎相同**，协议本身的差异很小；真正的差异来自实现（线程模型、内存分配、序列化、连接管理）和部署（网关、TLS、连接数）。任何「Triple 比 gRPC 快/慢 N 倍」的绝对结论都不可信。

**决定结论的变量**：序列化（wrapper/Hessian 与 protobuf 不可比）、线程模型与线程池、连接数与 TLS、payload 大小、是否过网关、JVM 预热/GC。任何一项不同，倍数就不可比。

**官方口径的用法**：3.3 发布博客宣称 Triple X「提升 5 倍 QPS」，但没有给出可复现的 benchmark 条件（payload、连接数、机器、对比基线）。可以提这个宣传口径，但要补一句「口径未公开，不能当作通用结论」。

**怎么测**：固定 proto 与 payload（100B / 10KB / 1MB 各一组）、固定连接数（1/4/16）与并发，预热 ≥30 秒，统计 p50/p99/p999、QPS、CPU、GC；分别测直连、过网关、TLS 三种拓扑，并记录版本、JDK、Netty、OS、内核参数。

### 7.5 性能边界

- **小消息**：Triple 的每消息开销 = HTTP/2 帧头（9 字节）+ 5 字节前缀 + HPACK 后的 header + 可能的 TLS record；dubbo 协议是 16 字节头 + 序列化。两者都在微秒级，差距主要看实现。
- **大消息**：HTTP/2 的流控窗口与 `maxMessageSize` 会限制单条消息；3.3.7 增加了 `maxMessageSize` 相关修复/配置（release note 提到），超大 payload 仍建议分片或走流式。
- **TCP 队头阻塞**：一条连接上丢一个包，所有 stream 都等重传；这是 HTTP/2 的固有代价，HTTP/3 才能缓解。
- **CPU**：HPACK、流控、帧解析、TLS 都比 dubbo 协议更吃 CPU；在极限压测里，dubbo 协议通常更省。

---

## 8. REST 与 Pixiu：对外开放的两种姿势

### 8.1 3.3 的 REST 是 Triple 的发布形态，不是另一条协议

**结论**：3.3 起，Triple 可以直接把服务导出为 REST 风格 HTTP 接口：默认路径 `/{serviceInterface}/{methodName}`，参数可以走 query、form、header、path；默认 `content-type: application/json`，可用后缀切 `text/plain`。官方 3.3 升级指南明确：框架移除了原 REST 协议实现，**仅作为提供者**使用 REST 的要手工把协议名改为 `tri`（用法不变）；**作为消费者**的要额外引入 `org.apache.dubbo.extensions:dubbo-rpc-rest:3.3.0`。存量配置按上述两条迁移。

三种方言：Basic（`@Mapping`/`@Param`，Triple 默认能力）、Spring MVC（`@RequestMapping`/`@GetMapping`）、JAX-RS（`@Path`/`@GET`），存量团队可沿用注解。服务只要 `@DubboService(protocol = "tri")` 发布，就能直接 curl：

```bash
curl "http://127.0.0.1:8081/org.apache.dubbo.rest.demo.DemoService/hello?name=world"
# "Hello world"
```

**边界**：
- REST 是「Triple 的一种发布形式」，不是「Triple 变成 REST」；底层仍然是 HTTP/1/2/3 + Triple 的序列化/路由。
- 官方说支持 Spring MVC/JAX-RS「80% 以上的功能」，不是 100%；复杂参数绑定、文件上传、拦截器行为要实测。
- 对外开放要考虑幂等、分页、版本、错误码、OpenAPI；RPC 风格的方法签名直接暴露，往往不是好的 API 设计。

### 8.2 Pixiu 的定位：协议转换网关，不是 Triple 的替代品

**结论**：Pixiu（dubbo-go-pixiu）是一个 Go 编写的**协议转换网关**，核心能力是把 HTTP/JSON 请求转成 Dubbo/Triple 调用，并叠加路由、限流、鉴权。它和 Triple 内置 REST 的差别是「进程内 vs 独立进程」「只支持 Triple vs 支持 Dubbo/Triple/HTTP」「依赖 Dubbo Filter vs 网关层统一治理」。

**什么时候还需要 Pixiu**：存量服务仍是 dubbo 协议、不能改代码；需要在网关层统一做 OAuth/JWT、配额、审计；需要把多注册中心/多协议聚合成一个 API 入口。**什么时候不需要**：新服务用 Triple 直接开 REST 即可，多一跳网关只会增加延迟和故障点。

### 8.3 对外开放 API 的边界

对外 API 与内部 RPC 是两套语义：契约用 OpenAPI/proto 定义，不要直接暴露内部 Java 接口；错误用 HTTP status + 结构化 body，别把 gRPC status 透给浏览器；POST 创建支持幂等键，PUT/DELETE 语义要真实；版本用 path/header，proto 字段只增不改；认证在边缘做，不要信任外部传入的 `tri-service-*`；网关按租户/接口限流，服务端再兜一层；trace 要能用 `tri-trace-*`/W3C traceparent 串起来。

---

## 9. 多语言生态：现状与互通边界

### 9.1 各语言实现现状

| 语言 | 当前版本（写作时） | Triple 支持 | 备注 |
| --- | --- | --- | --- |
| Java | 3.3.7 | 完整（unary + 3 种流 + REST + HTTP/3） | 参考实现，能力最全 |
| Go | 3.3.2 | Triple/gRPC 兼容、HTTP/1/2、HTTP/3 实验性 | README 明确 keepalive/连接池、泛化调用 |
| Rust | 0.2.0 | Triple 基础能力 | 版本较早期，生产采用需评估 |
| Python | 3.0.0b1 | Triple 基础能力 | 3.0 是重写版，beta |
| Node.js | 文档列为支持 | Triple 基础能力 | 官方下载页未列版本号，采用前需核实 |

官方协议表把多语言写成「Java、Go、Node.js、JavaScript、Rust」，Python 有 3.0.0b1。**注意**：宣称支持 ≠ 能力对齐，Java 的 REST、HTTP/3、Mutiny、完整背压，其它语言未必同步。

### 9.2 跨语言时哪些能力会缺失

| 能力 | Java | Go | 其它语言 | 说明 |
| --- | --- | --- | --- | --- |
| protobuf IDL | 完整 | 完整 | 视实现 | 跨语言的最小共同点 |
| Java 接口 wrapper | 完整 | 不支持 | 不支持 | `application/triple+wrapper` 是 Java 专属 |
| 泛化/Filter/治理 | 全套 | 部分 | 很少 | 路由、限流、熔断实现不完全对齐 |
| 隐式参数/RpcContext | 支持 | 部分 | 很少 | 跨语言只保证 `tri-*` header 白名单 |
| 序列化/流式 | Hessian2 等/完整 | 有限/完整 | 基本无 Hessian/视实现 | 跨语言用 proto；背压需逐语言验证 |

**结论**：跨语言时，**把契约收敛到 protobuf + gRPC 状态码 + 少量标准 header**，不要依赖 Java 特有的异常、泛型、Filter、隐式参数；治理能力要么各语言自实现，要么下沉到网关/Mesh。

### 9.3 跨语言工程建议

1. **契约先行**：`.proto` 进独立仓库/模块，CI 生成各语言代码；禁止手改生成物；字段只增不改，删除用 `reserved`。
2. **错误契约**：定义业务错误码枚举并映射 gRPC status；不要跨语言抛 Java 异常类。
3. **header 白名单**：只透传 `traceparent`、`tri-service-version`、`tri-service-group` 等约定字段。
4. **互操作测试**：Java↔Go、Java↔Python 至少各一条 unary + 一条 streaming，进 CI；非 Java 团队用标准 gRPC SDK 往往比学 dubbo-go 更划算。

---

## 10. 选型与迁移：默认协议、双协议灰度与不适用场景

### 10.1 新项目默认 Triple 还是 dubbo 协议

**结论**：**「默认值」和「推荐值」是两件事**。Dubbo 3.3 的所有发行版仍然默认使用 dubbo 协议（兼容老用户），但官方明确「对于新用户，强烈建议从一开始就明确配置使用 triple 协议」。所以答案不是「默认哪个」，而是「你的边界在哪里」。

| 判断项 | 选 dubbo 协议 | 选 Triple |
| --- | --- | --- |
| 语言 | 纯 Java | 有 Go/Rust/Node/Python |
| 流量方向 | 纯东西向、内网 | 要过七层网关、要南北向 |
| 流式 | 不需要 | 需要大结果集/推送/双向 |
| 延迟 | 极致敏感、可压测证明 dubbo 更优 | 可接受 HTTP/2 开销 |
| 网关/Mesh | 不接或只做四层 | 要接 Envoy/Nginx/APISIX |

**一句话**：Triple 是「通用性优先」的默认推荐；dubbo 协议是「纯 Java 内网极致性能」的保留选项。不要因为「Triple 是新协议」就无脑切，也不要因为「默认是 dubbo」就一直不切。

### 10.2 存量 dubbo 协议如何灰度切 Triple

**步骤**：

1. **双协议暴露**：多端口（20880 dubbo / 50051 tri）或单端口（`dubbo.protocol.name=dubbo` + `port=20880` + `ext-protocol: tri`，仅内置两协议支持）。

```yaml
dubbo:
  protocols:
    dubbo: { name: dubbo, port: 20880 }
    tri:   { name: tri,   port: 50051 }
  consumer:
    protocol: tri        # 消费端显式选 tri；也可在 @DubboReference 上单独指定
```

2. **注册中心出现两条 URL**：同一实例注册 `dubbo://` 与 `tri://`，消费端按 `protocol` 选择；默认消费端仍走 dubbo，**不显式配 tri 灰度不生效**。
3. **灰度与验证**：用 group/tag 把一小部分消费者指向 tri，gRPC/curl/网关各跑一条冒烟，确认 trailer、超时、TLS 正常；全量后再下线 dubbo 协议，保留配置中心回滚开关，最后清理 `ext-protocol` 与旧端口。

**边界**：双协议期间注册中心 URL 翻倍，优先用应用级发现；两条 URL 的 `timeout`/`serialization` 可能不同；路由规则若写死 `protocol=dubbo` 会过滤掉 tri。

### 10.3 Triple 不适用的场景

| 场景 | 原因 | 替代 |
| --- | --- | --- |
| 极低延迟、纯 Java 内网 | HTTP/2 帧 + HPACK + 流控是额外开销 | dubbo 协议；用压测证明差距 |
| 单次超大报文（数十 MB） | 流控窗口、网关缓冲、内存放大 | 分片/流式；或 dubbo 协议 |
| 客户端 Dubbo 2.x / 网关仅 HTTP/1.1 且缓冲 | 不支持 tri / streaming 被截断 | 双协议 + 升客户端 / unary + JSON 或换网关 |
| 严格全局有序 / 团队无 HTTP/2 运维能力 | HTTP/2 只保证单 stream 有序；排障复杂 | 单 stream/单分区；先 dubbo 协议补齐能力 |

### 10.4 迁移检查清单

上线前确认：双协议 URL 已注册、消费端显式 `protocol=tri`、gRPC/curl/网关冒烟、trailer 能到达、网关不缓冲且超时覆盖最长流、TLS/h2c 正常、可回滚。

---

## 11. 边界与代价：队头阻塞、网关超时、重试与调试

### 11.1 HTTP/2 的 TCP 层队头阻塞

**结论**：HTTP/2 解决了「应用层队头阻塞」（一个慢响应不挡其它响应），但没有解决「TCP 层队头阻塞」：所有 stream 共用一条有序 TCP 字节流，丢一个包，后面所有 stream 都要等重传。dubbo 协议同样有这个问题；区别是 HTTP/2 把更多逻辑流压到一条连接上，放大了影响面。

| 现象 | 原因 | 缓解 |
| --- | --- | --- |
| 一个流卡住，其它流也慢 | TCP 丢包/重传 | 多连接分摊；上 HTTP/3 |
| 大流挤占小流 | 流控/带宽分配 | 调窗口、优先级；业务隔离 |
| 弱网下吞吐骤降 | 拥塞控制 + 重传 | HTTP/3（3.3 支持，Alt-Svc 协商） |
| 网关到上游单连接 | 网关复用连接 | 网关侧多连接/连接池 |

**边界**：HTTP/3 用 QUIC 把「可靠有序」的粒度从连接缩到流，能缓解跨流队头阻塞，但带来 UDP 可达性、CPU、调试复杂度；不要默认全量开，先灰度。

### 11.2 网关超时与流式长连接

四类超时都会杀长流：idle timeout、read timeout、网关请求总时长硬上限、最隐蔽的 LB idle timeout。**实践**：流式超时单独配，别沿用 unary 的 3s/5s；服务端先发一条「accepted」避免 read timeout；客户端重连要先想清 11.3 的语义。

### 11.3 流式下的重试语义

**结论**：Triple 没有「流级断点续传」。一旦流开始传输，失败后的重试只能是**整条流重发**；已经产生的副作用可能重复。这是流式 RPC 与 unary 最大的工程差异。

| 模式 | 重试建议 |
| --- | --- |
| Unary（幂等） | 可开 failover，`retries=2`，配合幂等键 |
| Unary（非幂等） | `retries=0`，失败让上层补偿 |
| 服务端流 | 重试要能接受「从头再消费」；客户端去重 |
| 客户端流 | 不建议自动重试；记录已发送批次，人工/业务补偿 |
| 双向流 | 不建议自动重试；用会话 ID + 幂等消息 |

**边界**：
- Cluster 的 failover 是在调用入口重选实例，它不知道流里已经发了多少数据；所以「重试」在流式场景等于「重开一条流」。
- 取消（cancel）要传播到服务端，否则服务端继续算、继续占资源。
- 需要「至少一次/恰好一次」时，靠业务幂等键，不要靠 RPC 层。

### 11.4 与注册中心/路由的配合

Triple 没有改变 Dubbo 的注册/路由模型，只是多了一种协议 URL：同一实例会注册 `dubbo://` 与 `tri://` 两条，消费端按 `protocol` 选；路由规则若写死 `protocol=dubbo` 会把 tri 实例过滤掉；灰度 tag 要用 `tri-service-group` 或 URL 参数验证；`ext-protocol: tri` 后端口只有一个，网关/客户端要连同一端口且支持 h2。真正的新问题仍是「协议选择」——消费端默认走 dubbo，必须显式配置才会走 tri。

### 11.5 调试复杂度

| 现象 | 可能原因 | 排查 |
| --- | --- | --- |
| 404 / 找不到服务 | `:path` 与注册的服务名不一致 | 对比 proto `package.Service`、Java FQN、实际 path |
| 415 | `content-type` 不被支持 | 确认 `application/grpc+proto` / `application/json` |
| 调用成功但结果为空 | 网关丢了 trailer | 抓包看 `grpc-status` 是否到达 |
| 流式被截断 | 网关缓冲/超时 | 关 buffering、调大 timeout |
| 连接被拒 | h2c/ALPN 未开 | 确认端口支持 HTTP/2 |
| 超时但服务端仍在执行 | 取消未传播 | 检查 onError/cancel 处理 |
| 序列化失败 | proto 版本不一致/字段类型变更 | 对比 proto，查 `SERIALIZATION_EXCEPTION` |

**工具**：`curl --http2-prior-knowledge -v` 看 h2c、`--http3` 看 HTTP/3；`grpcurl -proto xxx.proto` 调 gRPC 模式；Dubbo QOS `telnet 127.0.0.1 22222` 用 `ls`/`metrics`；抓包看 HEADERS/DATA/trailers（TLS 需 keylog）。

### 11.6 代价一句话

Triple 用「帧/HPACK/流控的 CPU、TCP 队头阻塞、网关对 h2 与 trailer 的依赖、流式不可断点续传、调试复杂度」换取「跨语言、七层穿透、流式」——这是通用性的对价，不是 bug。

---

## 12. 高频追问集

**Q1：Triple 和 gRPC 到底是什么关系？**
Triple 有两条子协议：精简 HTTP RPC（HTTP/1、2，仅 unary）与 gRPC 扩展（HTTP/2，unary + streaming，线格式与 gRPC 一致）。protobuf IDL 模式下，帧格式、path、状态码、5 字节前缀都一致，可以互调；但 Triple 多了 HTTP/1、`application/json`、`tri-*` header、REST、Java 接口 wrapper。**「100% 兼容」只在 gRPC 扩展 + protobuf 模式下成立。**

**Q2：为什么 Triple 能过网关，dubbo 协议不能？**
Triple 把路由所需的最小元数据放进了标准 HTTP 语义：`:path` 是 `/{service}/{method}`，`content-type` 标明序列化，`tri-service-version/group` 标明灰度维度，body 在独立 DATA 帧里。七层网关按 path/header 路由即可，不必解析 body；dubbo 协议的方法、参数、附件都在私有 body 里，解包才能路由。

**Q3：流式怎么实现背压？**
两层：HTTP/2 的连接级/stream 级窗口负责「别打爆接收缓冲区」；应用层 `isReady()`/`setOnReadyHandler()`（发送端）和 `request(n)`（接收端）负责「按处理能力拉取」。3.3.7 的客户端入口是 `disableAutoRequestWithInitial(int)`（必须在 `beforeStart()` 里调），服务端是 `disableAutoRequest()` + `request(n)`；底层 `TripleHttp2LocalFlowController` 在消费后 `consumeBytes`，到阈值（默认 50%）发 `WINDOW_UPDATE`。

**Q4：Triple 比 dubbo 协议快吗？**
不能一概而论。protobuf 模式下 Triple 与 gRPC 线格式几乎相同；相对 dubbo 协议，Triple 多了 HTTP/2 帧、HPACK、流控和 TLS 的 CPU 开销，纯内网小消息通常 dubbo 协议更省。Triple 的收益在跨语言、网关穿透、流式，不在单机极限 QPS；官方「5 倍 QPS」口径未公开，别当通用结论。

**Q5：如何让标准 gRPC 客户端调 Dubbo 服务？**
服务端用 **protobuf IDL 模式**发布，`protocol=tri`，默认端口 50051；gRPC 客户端用同一份 proto 生成 stub，`forAddress(host, 50051).usePlaintext()` 直连，服务名/包名必须与 proto 一致。Java 接口模式（`application/triple+wrapper`）不行。

**Q6：Triple 的 unary 在 HTTP/1 和 HTTP/2 下有什么区别？**
HTTP/1 走精简 HTTP RPC：普通 POST，`application/json`/`application/proto`，body 是参数数组，状态用 HTTP status + JSON body，没有 trailer/背压。HTTP/2 还能走 gRPC 扩展（trailer 状态，支持 streaming）。流式只能跑在 HTTP/2/3 上。

---

## 13. 参考资料

**官方文档与规范**

- Triple 协议规范：<https://dubbo.apache.org/zh-cn/overview/reference/protocols/triple-spec/>；优势与目标：<https://dubbo.apache.org/zh-cn/overview/reference/protocols/triple/>
- 协议概述（默认端口、默认协议、单端口多协议）：<https://cn.dubbo.apache.org/zh-cn/overview/mannual/java-sdk/tasks/protocols/protocol/>
- Triple 3.3 新特性（REST、Servlet、HTTP/3）：<https://dubbo.apache.org/zh-cn/overview/mannual/java-sdk/reference-manual/protocol/triple-3.3/>
- Triple 背压机制（3.3.7 API）：<https://dubbo.apache.org/zh-cn/overview/mannual/java-sdk/reference-manual/protocol/triple-backpress/>
- 示例：Streaming <https://dubbo.apache.org/zh-cn/overview/mannual/java-sdk/tasks/protocols/triple/streaming/>、gRPC 互操作 <https://dubbo.apache.org/zh-cn/overview/mannual/java-sdk/tasks/protocols/triple/grpc/>、IDL <https://dubbo.apache.org/zh-cn/overview/mannual/java-sdk/tasks/protocols/triple/idl/>
- 3.3 发布博客（Triple X）：<https://cn.dubbo.apache.org/zh-cn/blog/2024/09/11/apache-dubbo-3.3-%E5%85%A8%E6%96%B0%E5%8F%91%E5%B8%83triple-x-%E9%A2%86%E8%A1%94%E5%BC%80%E5%90%AF%E5%BE%AE%E6%9C%8D%E5%8A%A1%E9%80%9A%E4%BF%A1%E6%96%B0%E6%97%B6%E4%BB%A3/>

**发布说明**

- Dubbo 3.3.6（Mutiny、HTTP/2 preface、TriRpcStatus 优化）：<https://github.com/apache/dubbo/releases/tag/dubbo-3.3.6>；3.3.7（注意该版本 tag 无 `dubbo-` 前缀）：<https://github.com/apache/dubbo/releases/tag/3.3.7>
- dubbo-go（3.3.x、Triple keepalive/连接池、HTTP/3 实验性）：<https://github.com/apache/dubbo-go>；各语言版本：<https://dubbo.apache.org/en/download/>

**源码锚点**

- 3.2.6（本地源码逐行核对）：`TripleProtocol#export` / `#refer` / `#getDefaultPort`、`TriplePathResolver#add` / `#resolve`、`TripleInvoker#doInvoke`（`RpcType` 四分支、`TripleWriteQueue(256)`）、`TripleConstant`（`application/grpc+proto`）、`TripleHeaderEnum`（`grpc-status`、`grpc-status-details-bin`、`tri-service-*`）、`TriRpcStatus`
- 3.3（GitHub 3.3 分支核对）：`org.apache.dubbo.rpc.TriRpcStatus`（17 个 Code、`getStatus`、`dubboCodeToTriCode`、`grpcCodeToHttpStatus`）、`TripleProtocol`（50051、`PortUnificationExchanger`、REST 映射）、`TripleHeaderEnum`（13 个头）

**未核验项**

- Java 3.3.6 的 Triple keepalive/连接池增强（release note 未见；dubbo-go 3.3.0 有）。
- `grpc-status-details-bin` 在 Dubbo 侧的解析/透传（常量存在，`TriRpcStatus` 无 details 字段）。
- gRPC reflection 是否默认开启；Node.js SDK 的版本与能力对齐；Nginx/SCG 对各 streaming 模式的支持细节。

**兄弟专题**：[架构与核心模型](architecture-and-core-model.md)、[SPI 与扩展机制](spi-and-extension.md)、[服务暴露与引用](service-export-and-reference.md)、[协议、传输与线程模型](protocol-transport-and-thread-model.md)、[序列化与编解码](serialization-and-codec.md)、[注册中心与服务发现](registry-and-service-discovery.md)、[集群、路由与负载均衡](cluster-routing-and-load-balancing.md)、[治理与可靠性](governance-and-reliability.md)、[可观测性与运维调优](observability-ops-and-tuning.md)、[生态演进与选型](ecosystem-evolution-and-selection.md)

---

## 附：一页速记

1. **三个天花板**：跨语言、七层网关、HTTP 生态；Triple 用「HTTP + protobuf」换通用性。
2. **两条子协议**：HTTP RPC（HTTP/1、2，仅 unary，`application/json|proto`）与 gRPC 扩展（HTTP/2，unary+streaming，`application/grpc[+proto]`）；Java 接口模式是 `application/triple+wrapper`。
3. **同与不同**：帧格式、path、5 字节前缀、17 个状态码与 gRPC 相同；content-type、`tri-*` header、HTTP/1、REST、wrapper 是 Dubbo 扩展。**「100% 兼容」只在 gRPC 扩展 + protobuf 模式下成立**，Java 接口模式 gRPC 客户端调不了。
4. **一次 unary**：HEADERS（`:path`、`content-type`、`te: trailers`、`grpc-timeout`）→ DATA（5 字节前缀 + 消息）→ trailers（`grpc-status`、`grpc-message`）。
5. **四种模式**：unary、server stream、client stream、bidi；方向规则——参数里的 observer 是响应流，返回的 observer 是请求流。
6. **背压两层**：HTTP/2 window + 应用层 `isReady`/`request(n)`；3.3.7 完整 API，手动模式忘了 `request` 会静默卡住。
7. **两种定义**：IDL 跨语言、契约稳；Java 接口零迁移、只 Java。
8. **互操作**：gRPC↔Dubbo 都要同一 proto；七层网关靠 path/header 路由，但必须 h2 端到端、不缓冲、保留 trailer。
9. **状态码**：Java 异常 → `TriRpcStatus` → gRPC code → HTTP status；跨语言只信 code + message，details 不是一等公民。
10. **性能**：同线格式下与 gRPC 同量级；相对 dubbo 协议多帧/HPACK/流控开销；「5 倍 QPS」是宣传口径，不是通用结论。
11. **REST/Pixiu**：3.3 REST 是 Triple 的发布形态，不是独立协议；Pixiu 是 HTTP→Dubbo/Triple 的独立网关，存量 dubbo 协议才需要。
12. **多语言与选型**：Java 最全，Go 3.3.2 次之，Rust/Python/Node 较早期；发行版默认仍是 dubbo，官方推荐新项目用 tri；纯 Java 极低延迟可保留 dubbo，灰度用双协议/`ext-protocol: tri`，消费端显式 `protocol=tri`。代价是 TCP 队头阻塞、网关超时/缓冲、流式无断点续传、调试复杂——通用性的对价，不是 bug。

> 一句话：**Triple 的聪明之处，是把 RPC 的「方法、超时、版本、状态」翻译成 HTTP 本来就有的 path、header、trailer——于是网关、Mesh、curl、gRPC 都能读懂；而它的边界，也正好是 HTTP 的边界：一条 TCP 上的所有流，仍然要一起等那个丢失的包。**

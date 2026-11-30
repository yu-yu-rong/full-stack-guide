# RPC 与服务治理：注册发现、负载均衡与无状态化

> 一句话概括：RPC 用「动态代理 + 序列化 + 自定义协议」把网络调用伪装成本地方法，而服务治理要回答的是伪装之外的真问题——
> 实例动态变化时**去哪找**（注册发现）、找到一群实例时**发给谁**（负载均衡）、调用失败时**怎么办**（超时重试）、以及服务自身如何做到**随便加机器随便挂**（无状态化）。

预计阅读时间：大约 85 分钟

所属主题：[分布式系统常见面试题总结](summary.md)

本文以 **Dubbo 3.3.x、Nacos 2.x/3.x、Spring Cloud 2023.x+（OpenFeign）、gRPC（HTTP/2 + Protobuf）、JDK 17+** 为基线。源码锚点用 `类名#方法名` 标注：Dubbo 锚点核对 `apache/dubbo` 仓库 `3.3` 分支，Spring Session 核对 `spring-projects/spring-session` main 分支，Nginx 核对 `nginx/nginx` master 分支，版本差异单独说明；未能逐行核验的结论在文中明确标注。每个机制按「结论 → 机制 → 边界/代价 → 实践/追问」展开。

---

## 0. 阅读路线

| 读者 | 建议阅读 | 关注点 |
| --- | --- | --- |
| 初级（1 年内） | 1.1~1.2、1.5、2.1、4.1、5.2、6.1~6.2、7.1~7.2 | RPC 全流程、注册发现为什么存在、常见负载均衡与超时重试结论、Session 四方案 |
| 中级（1~3 年） | 全部，重点 1.3、3、4.2~4.4、5.3~5.4、7.3 | Dubbo 调用链锚点、协议头与异步转同步、四大注册中心机制、平滑加权与 P2C、JWT 吊销 |
| 高级（3 年+） | 3.2~3.5、4.3、4.5、5.5~5.6、6.2~6.3、9 | 粘包半包、CAP 取舍推导、注册中心全挂的退化、重试风暴与预算、预热与时钟、Mesh 边界 |
| 选型/架构 | 1.5、2.1、4.3、5.2、7.5、8、9 | RPC/REST/gRPC 选型、序列化演进、注册中心 AP/CP、Session 方案、SDK 治理 vs Mesh |

目录：

1. RPC 原理：让远程调用像本地
2. 序列化：契约、体积与演进
3. 协议设计：粘包半包、请求 ID 与异步转同步
4. 注册发现：AP 与 CP 的取舍（重心）
5. 负载均衡：从加权随机到 P2C（重心）
6. 超时、重试与幂等
7. 无状态化与分布式会话
8. 配置中心：长轮询、灰度与回滚
9. 服务网格：治理逻辑下沉 Sidecar
10. 高频追问集
11. 参考资料

---

## 1. RPC 原理：让远程调用像本地

### 1.1 结论：RPC 卖的是「位置透明」，代价是「网络不确定性」

**结论**：RPC（Remote Procedure Call）让调用方写 `orderService.find(1L)` 这样的本地方法调用，框架在背后完成「找到实例 → 序列化参数 → 网络传输 → 服务端执行 → 回传结果」。业务代码不感知对方在哪台机器、用什么协议。

但「像本地」只是语法上的像，语义上永远不是本地：

| 本地调用 | 远程调用 |
| --- | --- |
| 要么成功要么抛异常，结果确定 | 多了第三种状态：**超时——不知道对方执行了没有** |
| 纳秒级，失败即进程内问题 | 毫秒级起步，失败可能是网络、对方进程、对方依赖的任何一环 |
| 参数传引用，共享内存 | 参数必须序列化拷贝，对象图、循环引用、类型信息都是成本 |
| 调用方与被调方同生共死 | 独立部署、独立扩缩容、独立故障——这正是微服务想要的，也是治理要管的 |

**实践/追问**：面试说「RPC 就是远程调用」只值 30 分；要补一句「它用代理屏蔽了位置，但屏蔽不了网络的 partial failure，所以超时、重试、幂等、熔断是 RPC 框架的内置议题，不是可选插件」。HTTP 服务端如何把请求分发到 Controller，见 [Spring MVC 请求流程](../backend/java/spring/mvc-request-flow.md)，本文不复述。

### 1.2 全流程：一次 RPC 经历了什么

```mermaid
sequenceDiagram
    participant App as 业务代码
    participant Proxy as 动态代理<br/>(InvokerInvocationHandler)
    participant Cluster as 集群层<br/>(路由/负载均衡/容错)
    participant Codec as 协议编解码<br/>(ExchangeCodec)
    participant Net as 网络(Netty/TCP)
    participant Server as 服务端分发<br/>(业务线程池)
    participant Impl as 服务实现<br/>(Wrapper 反射调用)

    App->>Proxy: orderService.find(1L)
    Proxy->>Cluster: Invocation(接口/方法/参数)
    Cluster->>Cluster: 从本地实例缓存选址(LoadBalance)
    Cluster->>Codec: 序列化参数 + 编码(请求ID/长度字段)
    Codec->>Net: 字节流发送
    Net->>Server: 按长度字段拆包 + 反序列化
    Server->>Impl: 按服务名找到 Invoker，反射执行
    Impl-->>Server: 返回值
    Server-->>Net: 响应(携带同一请求ID)
    Net-->>Codec: 解码响应
    Codec-->>Cluster: DefaultFuture.complete(结果)
    Cluster-->>Proxy: 结果(或异常)
    Proxy-->>App: Order 对象
```

六个环节各自可替换：代理（JDK/Javassist）、序列化（Hessian2/Protobuf/JSON）、协议（dubbo/Triple/HTTP）、传输（Netty/TCP）、分发（线程池模型）、容错（failover/failfast）。**RPC 框架的扩展点设计就是沿这六层切开的**。

### 1.3 Dubbo 3.3 调用链锚点

**消费端**（接口代理 → 网络）：

| 环节 | 锚点（apache/dubbo 3.3 分支） | 做什么 |
| --- | --- | --- |
| 生成代理 | `JavassistProxyFactory#getProxy` | `Proxy.getProxy(interfaces).newInstance(new InvokerInvocationHandler(invoker))`；Javassist 失败**回退 JDK 代理**（`JdkProxyFactory`） |
| 方法拦截 | `InvokerInvocationHandler#invoke` | 把 `Method + args` 转成 `Invocation`，交给 Invoker 链 |
| 集群选址 | `ClusterInvoker` + `LoadBalance` SPI | 路由过滤 → 负载均衡选一个 Invoker → 容错策略包裹（见第 5、6 章） |
| 发起请求 | `HeaderExchangeChannel#request` | 构造 `Request`（`twoWay=true`），`DefaultFuture.newFuture(...)` 登记等待，`channel.send(req)` |
| 协议编码 | `ExchangeCodec#encodeRequest` | 写 16 字节协议头 + 序列化 body（见 3.3） |

**服务端**（网络 → 实现类）：

| 环节 | 锚点 | 做什么 |
| --- | --- | --- |
| 生成执行器 | `JavassistProxyFactory#getInvoker` | `Wrapper.getWrapper(...)` 生成字节码包装器，返回匿名 `AbstractProxyInvoker` |
| 模板调用 | `AbstractProxyInvoker#invoke` → 匿名子类 `doInvoke` | `wrapper.invokeMethod(proxy, methodName, parameterTypes, arguments)`——**用生成的 switch 分派代替反射**，避免每次 `Method.invoke` |
| 协议暴露 | `Protocol` SPI（`DubboProtocol#export` / `#refer`） | export 把 Invoker 挂到端口与路径上；refer 生成远程 Invoker |
| 响应回传 | `DefaultFuture#received` | 按响应里的请求 ID 找到 future 并 complete（见 3.5） |

`getInvoker` 的核心（3.3 分支源码，简化）：

```java
// JavassistProxyFactory#getInvoker
final Wrapper wrapper = Wrapper.getWrapper(
        proxy.getClass().getName().indexOf('$') < 0 ? proxy.getClass() : type);
return new AbstractProxyInvoker<T>(proxy, type, url) {
    @Override
    protected Object doInvoke(T proxy, String methodName,
                              Class<?>[] parameterTypes, Object[] arguments) throws Throwable {
        return wrapper.invokeMethod(proxy, methodName, parameterTypes, arguments);
    }
};
```

**边界/代价**：`Wrapper` 是运行期生成的字节码（类名含 `$` 的内部类/代理类会退回用声明接口 `type` 生成，源码里有 TODO 注明此场景支持不完善）；Javassist 与 JDK 双路径意味着「代理生成失败」不是致命错误而是降级——排障时看到 `PROXY_FAILED` 日志要知道它可能已经静默换了一条路。动态代理本身的机制见 [代理模式专题](../design-patterns/proxy.md)。

### 1.4 动手：六十行写一个玩具 RPC

把「代理 → 序列化 → 传输 → 分发」四步剥到最简，JDK 17 直接可运行（演示用 Java 原生序列化，**生产禁止**，原因见 2.3）：

```java
import java.io.*;
import java.lang.reflect.Proxy;
import java.net.*;

interface EchoService { String echo(String msg); }

public class ToyRpc {
    // 服务端：读「方法名 + 参数」，分发给真实实现，写回结果
    static void serve(int port) throws IOException {
        EchoService impl = msg -> "echo:" + msg;
        try (ServerSocket ss = new ServerSocket(port)) {
            while (true) {
                try (Socket s = ss.accept();
                     ObjectInputStream in = new ObjectInputStream(s.getInputStream());
                     ObjectOutputStream out = new ObjectOutputStream(s.getOutputStream())) {
                    String method = (String) in.readObject();
                    Object[] args = (Object[]) in.readObject();
                    // 示例仅支持单 String 参数；真实框架按完整方法签名解析
                    Object result = EchoService.class
                            .getMethod(method, String.class).invoke(impl, args);
                    out.writeObject(result);
                } catch (Exception e) { /* 演示省略异常协议 */ }
            }
        }
    }

    // 客户端：动态代理把「方法调用」翻译成「网络请求」
    @SuppressWarnings("unchecked")
    static <T> T refer(Class<T> iface, String host, int port) {
        return (T) Proxy.newProxyInstance(iface.getClassLoader(), new Class<?>[]{iface},
            (p, method, args) -> {
                try (Socket s = new Socket(host, port);
                     ObjectOutputStream out = new ObjectOutputStream(s.getOutputStream());
                     ObjectInputStream in = new ObjectInputStream(s.getInputStream())) {
                    out.writeObject(method.getName());
                    out.writeObject(args);
                    out.flush();
                    return in.readObject();   // 阻塞等待 = 最朴素的「同步 RPC」
                }
            });
    }

    public static void main(String[] args) throws Exception {
        new Thread(() -> { try { serve(9000); } catch (IOException ignored) {} }).start();
        Thread.sleep(200);
        EchoService svc = refer(EchoService.class, "127.0.0.1", 9000);
        System.out.println(svc.echo("rpc"));   // echo:rpc —— 调用方不知道这是网络调用
    }
}
```

这个玩具缺的东西，恰好就是真实框架的章节地图：没有注册发现（地址写死，第 4 章）、没有负载均衡（单实例，第 5 章）、没有超时（`in.readObject()` 永久阻塞，第 6 章）、没有请求 ID（一连接一请求，3.5）、协议没有长度字段（靠连接关闭界定消息，3.2）。

### 1.5 RPC vs REST vs gRPC

这里的「REST」指 Spring Cloud OpenFeign 这类 **HTTP + JSON 声明式调用**（OpenFeign 本质是把接口注解翻译成 HTTP 请求的客户端代理，不是二进制 RPC）；「RPC」指 Dubbo 私有协议这类 TCP 长连接方案。

| 维度 | Dubbo（dubbo 协议） | REST（HTTP/1.1 + JSON，OpenFeign） | gRPC（HTTP/2 + Protobuf） |
| --- | --- | --- | --- |
| 契约 | Java 接口（语言绑定，jar 共享） | OpenAPI/Swagger（弱契约，运行期才暴露不匹配） | `.proto` IDL（强契约，编译期生成多语言代码） |
| 序列化 | Hessian2 默认，可换 | JSON（文本，自描述） | Protobuf（二进制，schema 演进规则见 2.2） |
| 传输 | TCP 长连接 + 私有协议头 | HTTP/1.1（keep-alive 复用，队头阻塞） | HTTP/2 多路复用（一条连接并发多 stream） |
| 性能 | 高（二进制 + 长连接 + 单连接多路复用） | 较低（文本解析 + 头部冗余；HTTP/2 化可缓解） | 高（二进制 + 多路复用 + 头部压缩 HPACK） |
| 跨语言 | 弱（Java 为主；Triple 协议改善互通） | 最好（任何语言有 HTTP 客户端即可） | 好（官方 10+ 语言代码生成） |
| 流式 | dubbo 协议不支持；Triple 支持 | 需 SSE/WebSocket 另起炉灶 | 原生四种模式（unary/服务端流/客户端流/双向流） |
| 浏览器直达 | 不能 | 能 | 不能（需 grpc-web + 代理转换） |
| 生态/治理 | Dubbo 全家桶（注册/路由/限流内置） | Spring Cloud 全家桶 | 语言中立，治理常交给 Mesh（第 9 章） |

**选型口径**：对外/跨团队/浏览器 → REST；多语言内部高频调用、需要流式 → gRPC；Java 单语言栈、要开箱即用的治理 → Dubbo。**边界**：性能差距的大头在序列化与连接模型，不在「RPC 还是 HTTP」这个标签——gRPC 就是 HTTP，只是 HTTP/2 + 二进制 body；把 REST 升级到 HTTP/2 + Protobuf（或 JSON 压缩）后差距会显著缩小。

---

## 2. 序列化：契约、体积与演进

### 2.1 四种序列化对照

**结论**：序列化选型是在「体积/速度、跨语言、schema 演进能力、安全性、可读性」五个维度上做取舍，没有全赢的方案。

| 维度 | JSON | Hessian2 | Protobuf | Kryo |
| --- | --- | --- | --- | --- |
| 形态 | 文本、自描述 | 二进制、自描述（带类名/字段名） | 二进制、**schema 外置**（.proto） | 二进制、schema 外置（注册类） |
| 体积 | 大（字段名重复、数字转文本） | 中 | 小（varint + 字段编号，无字段名） | 小（可注册类省类名） |
| 速度 | 慢（文本解析） | 中 | 快 | 快（Java 场景常最快之一） |
| 跨语言 | 最好 | 一般（多语言实现质量参差） | 好（官方多语言） | 差（Java 生态为主） |
| schema 演进 | 宽松（加字段天然兼容，无编号约束） | 按字段名匹配，较宽松 | **严格但明确**（编号规则，见 2.2） | 弱（字段顺序/类结构变化易碎，需 VersionFieldSerializer 等） |
| 安全 | 解析器漏洞面（如 fastjson autoType 历史漏洞） | **反序列化 gadget 攻击面** | 小（不实例化任意类，按 schema 解析） | 反序列化攻击面（需类注册白名单） |
| 可读性/调试 | 最好（抓包即读） | 差 | 差（需 protoc decode） | 差 |
| 典型使用 | REST/OpenFeign、配置 | Dubbo dubbo 协议默认 | gRPC 默认；Dubbo Triple 面向 Protobuf 设计 | 缓存/大数据内部传输（如 Spark） |

（体积/速度为定性排序，具体倍数取决于消息结构与基准，本文不引用未复现的 benchmark 数字。）

**边界/代价**：二进制序列化省下的带宽，要用「抓包不可读、排障靠工具」来换；自描述格式（JSON/Hessian2）把双端类结构耦合进报文，跨语言与长期演进都更脆。**实践**：对外契约用 JSON 或 Protobuf；Java 内部存量 Dubbo 用 Hessian2 没问题，但新接口建议 Protobuf + Triple，把演进规则显式化。

### 2.2 Protobuf：字段编号就是契约

**结论**：Protobuf 报文里**没有字段名，只有字段编号**（tag = `field_number << 3 | wire_type`），所以兼容性规则全部围绕编号展开（以下规则核对 protobuf.dev proto3 官方指南）：

1. **已使用的字段编号永不修改、永不复用**——改编号等价于删旧字段加新字段；
2. **新增字段用新编号**：旧代码解析新报文时忽略未知字段（proto3 默认保留未知字段），新代码解析旧报文时新字段取默认值——双向兼容；
3. **删除字段必须 `reserved` 编号**（建议同时 reserved 名称），防止后人复用编号造成「同一编号两种语义」的数据错乱；
4. 高频字段用 **1~15 号**（tag 只占 1 字节，16~2047 占 2 字节）；19000~19999 为 Protobuf 实现保留；
5. 类型变更只有特定组合 wire-compatible（如 int32/uint32/int64/uint64/bool 互通，string/bytes 在 UTF-8 合法时互通），且「能解析」不等于「不丢信息」。

```proto
syntax = "proto3";
package demo.order.v1;

message OrderReply {
  int64 order_id = 1;      // 高频字段用小编号
  string status  = 2;
  // 曾经有个 string remark = 3; 已删除：
  reserved 3;              // 编号永久封存
  reserved "remark";       // 名称也封存（保护 JSON/TextFormat 解析）
  int64 amount_cents = 4;  // 新增字段：旧客户端忽略它，新客户端读旧报文得 0
}
```

**边界/代价**：兼容是**二进制 wire format** 的兼容；ProtoJSON/TextFormat 的规则不同（官方指南明确区分）。另外「wire-safe」仍可能是「源码 breaking」——给 enum 加值会让穷举 switch 的代码编译失败。**追问**：为什么删除字段不能直接删？因为旧版本服务还在发编号 3 的旧语义数据，新版本若把 3 给了新字段，解析不会报错但数据已经张冠李戴——**静默数据错乱比解析失败更危险**。

### 2.3 反序列化攻击面（一句话）

**反序列化 = 让远端字节流决定本端实例化什么类、执行什么构造/回调链**，Java 原生序列化与 Hessian2 都存在 gadget chain 风险（Dubbo 历史上多个反序列化 CVE），所以生产必须开类白名单/安全检查（Dubbo 3.x 内置序列化类校验机制）、禁用 Java 原生序列化、对不可信来源只允许按 schema 解析的格式（Protobuf/JSON 绑定目标类型）。

---

## 3. 协议设计：粘包半包、请求 ID 与异步转同步

### 3.1 为什么要自定义协议头

**结论**：TCP 是**无边界的字节流**，「一次 send 不等于一条消息」。应用层协议必须自己回答四个问题，每个问题对应一类头字段：

| 问题 | 字段 | 不要它会怎样 |
| --- | --- | --- |
| 这是不是本协议的报文？版本对不对？ | 魔数 + 版本号 | 端口被其他协议/扫描器误连时无法快速拒绝；协议升级无法区分新旧 |
| 一条消息到哪里结束？ | **长度字段** | 粘包半包无解（见 3.2） |
| 响应对应哪个请求？ | **请求 ID** | 一条连接只能串行一问一答，吞吐被 RTT 锁死 |
| body 用什么序列化？是请求还是响应？要不要回包？ | 序列化标志 + 消息类型/事件标志 | 双端无法协商编码；心跳与业务混在一起；单向调用浪费响应 |

### 3.2 粘包半包与长度字段解法

发送方两次 `write("AB")`、`write("CD")`，接收方可能读到 `"ABCD"`（粘包）或 `"A"` + `"BCD"`（半包）——TCP 只保证字节有序，不保证写入边界。

```text
发送：  [msg1: 5B][msg2: 3B][msg3: 7B]
接收：  [5B+3B 一次到达] [7B 分两次到达]     ← 边界完全由内核/网络决定

解法：每条消息前置长度字段
        ┌────────┬──────────────────┐
        │ len=5  │  msg1 body (5B)  │ ...
        └────────┴──────────────────┘
接收方状态机：读满长度头 → 得知 body 长度 → 攒够 body 才交付一条消息，
不够就等下一次读事件（半包缓存），多了就切出下一条（粘包拆分）。
```

Netty 的 `LengthFieldBasedFrameDecoder` 就是这个状态机的通用实现（长度字段偏移/长度/调整值可配）。其他解法对照：固定长度（浪费）、分隔符（body 里出现分隔符要转义，HTTP 头用 `\r\n\r\n` 是特例）、**长度字段（二进制协议主流）**。

### 3.3 Dubbo 协议头：16 字节（源码核实）

`ExchangeCodec`（dubbo-remoting-api，3.3 分支）定义：

```java
protected static final int HEADER_LENGTH = 16;
protected static final short MAGIC = (short) 0xdabb;
protected static final byte FLAG_REQUEST = (byte) 0x80;   // 请求标志
protected static final byte FLAG_TWOWAY  = (byte) 0x40;   // 需要响应
protected static final byte FLAG_EVENT   = (byte) 0x20;   // 事件（如心跳）
protected static final int SERIALIZATION_MASK = 0x1f;     // 低 5 位：序列化 ID
```

| 偏移 | 长度 | 字段 | 说明 |
| --- | --- | --- | --- |
| 0~1 | 2B | 魔数 | `0xdabb`，快速识别协议 |
| 2 | 1B | flag | 最高位请求/响应，次高位 twoWay，再次事件；**低 5 位序列化 ID**（最多 32 种） |
| 3 | 1B | status | 响应状态（OK/超时/序列化错误等）；请求时不用 |
| 4~11 | 8B | 请求 ID | long，异步转同步的钥匙（3.5） |
| 12~15 | 4B | body 长度 | **不含 16 字节头**；配合 `checkPayload` 限制最大报文（默认 8MB）防内存攻击 |

`encodeRequest` 的写法是「先预留头、写完 body 再回填长度」：

```java
// ExchangeCodec#encodeRequest（简化）
byte[] header = new byte[HEADER_LENGTH];
Bytes.short2bytes(MAGIC, header);                          // 魔数
header[2] = (byte) (FLAG_REQUEST | serialization.getContentTypeId());
if (req.isTwoWay()) header[2] |= FLAG_TWOWAY;
Bytes.long2bytes(req.getId(), header, 4);                  // 请求 ID
// ... 预留 16 字节后序列化 body ...
int len = bos.writtenBytes();
checkPayload(channel, req.getPayload(), len);              // 超长直接拒绝
Bytes.int2bytes(len, header, 12);                          // 回填 body 长度
```

**追问：为什么长度字段放最后而不是最前？** 放最前就得先序列化到临时缓冲算出长度再拼接（多一次拷贝）；Dubbo 选择预留头 + 回填，一次写入完成。放最前（如 gRPC 的 Length-Prefixed-Message）则利于流式边算边发——两种都成立，是拷贝成本与流式能力的取舍。

### 3.4 gRPC：把协议问题交给 HTTP/2

gRPC 没有自造传输层，而是复用 HTTP/2（以下核对 grpc/grpc 官方 `PROTOCOL-HTTP2.md`）：

| RPC 需求 | HTTP/2 对应物 |
| --- | --- |
| 请求路由 | `:path = /包名.服务名/方法名`（区分大小写），`content-type: application/grpc[+proto]` |
| 消息边界 | DATA 帧里的 **Length-Prefixed-Message**：1B 压缩标志 + 4B 大端长度 + 消息体；**DATA 帧边界与消息边界无关**，接收方必须按长度前缀重组 |
| 请求 ID / 并发 | **一次 RPC = 一条 HTTP/2 stream**，stream-id 即调用标识；一条 TCP 连接上并发跑成百上千个 stream（多路复用，消除 HTTP/1.1 应用层队头阻塞） |
| 调用结束 | 请求方最后一个 DATA 帧置 `END_STREAM`（半关闭）；服务端以携带 Trailers 的 HEADERS 帧置 `END_STREAM` |
| 状态码 | HTTP 层恒为 `:status 200`，**真正的结果在 trailer 的 `grpc-status`**（即使 OK 也必须发）；`TE: trailers` 头用于探测不兼容的中间代理 |
| 超时 | `grpc-timeout` 头随请求传递（deadline 语义，见 6.1） |
| 连接治理 | `RST_STREAM(REFUSED_STREAM)` → 映射 UNAVAILABLE 可安全重试；服务端关连接前发 GOAWAY |

**边界/代价**：HTTP/2 只消除了**应用层**队头阻塞，TCP 层丢包重传仍会阻塞整条连接上的所有 stream（这是 HTTP/3/QUIC 的动机）；「一次 RPC 一条 stream」意味着流式 RPC 天然支持——四种调用模式只是「消息个数 + END_STREAM 位置」的差异，不需要额外协议。**追问**：为什么 grpc-status 放 trailer 不放 header？因为流式响应里错误可能发生在发了若干消息**之后**，只有 trailer 能表达「最终状态」。

### 3.5 请求 ID 与异步转同步（源码核实）

**结论**：长连接上并发发多个请求，响应乱序回来，靠**请求 ID 把响应对回请求**；「同步调用」只是框架在 future 上阻塞等待的语法糖。Dubbo 3.3 的 `DefaultFuture` **直接继承 `CompletableFuture<Object>`**：

```java
// DefaultFuture（3.3 分支，简化）
public class DefaultFuture extends CompletableFuture<Object> {
    private static final Map<Long, DefaultFuture> FUTURES = new ConcurrentHashMap<>();

    private DefaultFuture(Channel channel, Request request, int timeout) {
        this.id = request.getId();
        FUTURES.put(id, this);          // ① 发送前登记：请求ID → future
        // ...
    }

    public static void received(Channel channel, Response response, boolean timeout) {
        DefaultFuture future = FUTURES.remove(response.getId());   // ② 按响应ID取回
        if (future != null) future.doReceived(response, ...);
        // ...
    }

    private void doReceived(Response res, boolean localTimeout) {
        if (res.getStatus() == Response.OK) {
            this.complete(res.getResult());                        // ③ 正常：complete
        } else if (res.getStatus() == Response.CLIENT_TIMEOUT
                || res.getStatus() == Response.SERVER_TIMEOUT) {
            this.completeExceptionally(new TimeoutException(...)); // ④ 超时：异常完成
        } // ... 其余状态同样 completeExceptionally
    }
}
```

发送侧 `HeaderExchangeChannel#request`：`DefaultFuture.newFuture(channel, req, timeout, executor)` → `channel.send(req)`，**发送失败立刻 `future.cancel()`** 防止悬挂。超时不靠每个请求一个线程死等，而是全局共享一个 **`HashedWheelTimer`（30ms tick，线程名 `dubbo-future-timeout`）**：到期任务伪造一个 `Response`（已发出记 `SERVER_TIMEOUT`，未发出记 `CLIENT_TIMEOUT`）走同一套 `received` 路径——**超时与真实响应共用一条完成逻辑，避免两套状态机打架**。

`CompletableFuture` 的编排能力（thenCompose/allOf/超时 API）见 [Fork/Join 与 CompletableFuture](../backend/java/concurrency/forkjoin-and-completable-future.md)。

**边界/代价**：
- 请求 ID 是**进程内全局自增**：`Request.INVOKE_ID` 是 JVM 级 `static AtomicLong`（随机起点），在单 JVM 内唯一；而 `DefaultFuture.FUTURES` 也是 static map，**不同连接的未完成请求共用同一张表**，所以它不是「连接内唯一」。它也不是跨服务全局的分布式 ID——链路追踪用 traceId，两者不要混（全局 ID 方案见 [分布式 ID 生成](distributed-id-generation.md)，链路透传见 [分布式追踪](distributed-tracing.md)）。
- 超时后迟到的响应在 `FUTURES` 里找不到 future，只能记日志丢弃——**超时不代表服务端没执行**，这是第 6 章幂等要求的根源。
- `FUTURES` 是静态 map，若响应永远不来且超时任务失效就会泄漏；源码用超时兜底 + 关连接时 `closeChannel` 批量清理来防。

---

## 4. 注册发现：AP 与 CP 的取舍（重心）

### 4.1 为什么需要注册中心

**结论**：实例的 IP:Port 是**动态数据**——弹性扩缩容、故障替换、滚动发布都在改它。把地址写进配置文件，等于把「运维动作」变成「改配置 + 重启调用方」。注册中心把地址变成**可订阅的动态数据源**：

```mermaid
flowchart LR
    P1["Provider A"] -->|"① 注册 + 心跳/长连接保活"| R["注册中心集群<br/>(Eureka/Nacos/ZK/etcd)"]
    P2["Provider B"] -->|注册| R
    R -->|"② 订阅 + 变更推送"| C["Consumer<br/>(本地实例缓存)"]
    C -->|"③ 直连调用，不经过注册中心"| P1
    C -->|直连调用| P2
```

注意③：**注册中心只在「发现」路径上，不在「调用」路径上**——这是「注册中心挂了还能不能调用」（4.5）的答案前提。

三种发现模型：

| 模型 | 谁做负载均衡 | 代表 | 代价 |
| --- | --- | --- | --- |
| 客户端发现 | **调用方 SDK**（拿到全量实例列表自己选） | Dubbo、Spring Cloud LoadBalancer、Eureka 体系 | 多语言要各写一套 SDK；治理逻辑升级要业务发版 |
| 服务端发现 | **中间代理**（调用方只认识一个稳定入口） | Nginx/云 LB、K8s Service、Service Mesh Sidecar | 多一跳；代理自身要高可用；客户端失去精细选址能力 |
| DNS | 解析器返回地址列表 | 传统 DNS、Nacos DNS-F、CoreDNS | TTL 缓存导致变更感知慢；健康检查粒度粗；列表大小受 UDP 报文限制 |

Mesh 本质是「服务端发现的本地化」：代理从远端机房挪到每个实例旁边（第 9 章）。

### 4.2 四大注册中心机制

#### Eureka：AP + 自我保护

- **心跳与租约**（官方 wiki 口径）：客户端每 **30s** renew 一次；服务端 **90s**（3 个周期）没收到续约就剔除；注册随第一次心跳完成；客户端每 30s 拉增量，叠加服务端缓存，**变更扩散到所有客户端最长约 2 分钟**。
- **自我保护机制**：正常下线应显式 unregister；连续 3 次续约失败视为「非正常下线待剔除」。当**待剔除实例占比超过 15%**（等价于续约率低于 85%，阈值 `eureka.renewalPercentThreshold`，默认 0.85）时进入自我保护：**停止剔除任何实例**，直到续约回升或人工关闭（`eureka.enableSelfPreservation=false`）。
- **设计意图**（wiki 原文意译）：确保灾难性网络事件不会把注册表数据清空、并把错误列表扩散给所有下游。**宁可保留可能已过期的实例，也不大面积误摘健康实例**——网络分区时「收不到心跳」更可能是网络问题而不是实例死了。
- **边界**：自我保护期间死实例也留在列表里，调用方必须靠重试/熔断自救（第 6 章）；Eureka 2.x 已停止开发，1.x 维护模式，新项目一般不选。

#### ZooKeeper：CP + 临时节点

- 数据模型是树形 znode，服务注册用**临时节点（ephemeral）**：节点生命周期绑定客户端 **session**，会话断开（超时未心跳）节点自动删除——「会话断开即摘除」。
- 一致性走 **ZAB 协议**（原子广播，多数派确认才提交，与 Raft 同属多数派共识，见 [共识与 Raft](consensus-and-raft.md)）。**网络分区时少数派侧无法提交任何写**：新实例注册不上、下线摘除也写不进去——注册功能在少数派侧整体不可用；读仍可返回旧数据（可能过期）。
- 变更通知靠 **watch**（一次性触发，3.6+ 支持持久 watch），客户端收到通知后重新拉列表。
- **边界**：CP 保证「注册表不会出现两个矛盾的多数派」，但代价是分区期间可用性；跨机房部署时 leader 所在机房故障会触发选举窗口（秒级~更久）的写不可用。

#### Nacos 2.x/3.x：一个进程里同时跑 AP 与 CP

Nacos 把实例分成两类，**用不同的一致性协议**（官方 ebook《Nacos 注册中心的设计原理》《服务数据模型》口径）：

| | 临时实例（默认） | 持久实例 |
| --- | --- | --- |
| 典型对象 | 微服务/Dubbo  provider（能上报心跳） | MySQL、Redis 等基础组件（不会上报心跳） |
| 健康维持 | 客户端上报：1.x 每 5s 心跳，15s 未收到标不健康，30s 未收到摘除；**2.x 改为 gRPC 长连接保活，连接断开即终止实例生命周期** | 服务端主动探测（TCP/HTTP/自定义），不健康只改状态**不摘除**，需手动注销 |
| 存储 | 内存 | 持久化存储 |
| 一致性协议 | **Distro（AP，自研最终一致）** | **Raft（CP，2.x 起用蚂蚁 JRaft 实现）** |
| 适用场景 | 动态扩缩容的业务服务 | 类 DNS 的固定基础设施寻址 |

2.0 的关键架构升级：**gRPC 长连接全面替代 1.x 的 HTTP 短连接 + UDP 推送**——注册、心跳、订阅、变更推送都走同一条长连接（客户端 gRPC 端口 = 主端口 8848 + 1000 = **9848**，服务端间同步 9849，JRaft 端口 7848）。UDP 推送不可靠（1.x 还要 10s 定时拉取兜底），长连接推送可靠且连接状态本身就是健康信号。客户端另有 **Redo 机制**：重连后自动重做注册与订阅。2.0 还把「持久化属性」从实例级上移到**服务级**，同一服务不允许混挂两类实例。

3.0 在 2.x 基座（Distro + Raft + gRPC）上的变化（官方部署手册/架构博客口径）：**控制台独立部署**（独立端口 8080，与主端口解耦，收敛攻击面）、新增 **MCP Registry/AI 智能体管理**、支持 **xDS 协议**对接 Mesh 生态。注册发现的核心一致性模型与 2.x 一致。

#### etcd：CP + lease

- Raft 强一致 KV；服务注册 = 写一个 key 并绑定 **lease（TTL 租约）**，客户端持续 KeepAlive 续租，租约到期 key 自动删除——与 ZK 临时节点同构，但租约是显式对象（可一个 lease 挂多个 key）。
- 变更通知靠 **watch**（基于 revision 的增量推送，可从历史 revision 重放，比 ZK 一次性 watch 更不易丢事件）。
- K8s 的「注册中心」就是 etcd（Service/Endpoints 对象），kube-proxy 承担服务端发现。**边界**：与 ZK 同为 CP，少数派分区不可写；etcd 官方定位是「关键元数据」存储，不建议拿它当大规模高频心跳的注册中心硬扛（心跳写会放大 Raft 日志）。

### 4.3 对照表与 CAP 分析

| 维度 | Eureka | ZooKeeper | Nacos 2.x/3.x | etcd |
| --- | --- | --- | --- | --- |
| CAP 取向 | **AP** | **CP**（ZAB） | 临时 **AP**（Distro）/ 持久 **CP**（JRaft） | **CP**（Raft） |
| 健康检查 | 客户端心跳（30s/90s） | session 心跳（临时节点） | 临时：长连接/心跳；持久：服务端探测 | lease + KeepAlive |
| 变更通知 | 客户端定时拉（30s） | watch（一次性） | gRPC 长连接推送 | watch（revision 增量） |
| 分区时行为 | 各侧独立可读可写，**可能短暂不一致**；大面积失联触发自我保护 | 少数派**不可写**，注册/摘除停摆 | 临时实例各侧可注册（Distro 按责任节点分片同步）；持久实例少数派不可写 | 少数派不可写 |
| 雪崩保护 | 自我保护机制 | 无（会话超时即摘） | 保护阈值（健康实例比例低于阈值时把不健康实例也推给客户端，防全摘；`protectThreshold` **默认 0，需显式配置才生效**） | 无 |
| 配置中心 | 无 | 可兼任（不推荐） | **内置**（第 8 章） | 可兼任 |
| 现状 | 1.x 维护，2.x 停止 | 成熟稳定 | 活跃（3.x） | 活跃（K8s 底座） |

**为什么注册中心普遍偏向 AP？** 用 CAP 的语言（详见 [CAP 与一致性模型](cap-and-consistency-models.md)）：分区发生时，注册中心要在「拒绝服务保一致（CP）」与「继续提供可能过期的地址（AP）」之间二选一。而**地址列表天然容忍短暂过期**——调用方拿到死地址会连接失败，failover 换一个就好（第 6 章）；但拿到「注册中心不可用」却是全局瘫痪：新实例上不了线、扩容失效、发布卡死。**误摘一个健康实例的代价（流量损失）远大于保留一个死实例的代价（一次失败重试）**，所以 Eureka 自我保护、Nacos 保护阈值都是同一思想的落地。反过来，ZK/etcd 的 CP 适合「分布式锁、leader 选举、元数据」这类**不能容忍两个真相**的场景——选型不是「谁更好」，而是「这份数据能不能容忍过期」。

**追问：Nacos 为什么敢在一个进程里混跑 AP 和 CP？** 因为两类数据的语义不同：临时实例是「会过期的软状态」，Distro 按服务分片、各节点负责一部分写入再异步同步，分区时各侧仍可服务自己负责的分片；持久实例是「必须全局一致的硬状态」，走 JRaft 多数派。一个系统两种协议，正是「按数据语义选一致性」的工程示范。

### 4.4 健康检查：心跳 vs 主动探测

| | 心跳（客户端上报） | 主动探测（服务端反向检查） |
| --- | --- | --- |
| 方向 | 实例 → 注册中心 | 注册中心 → 实例 |
| 语义 | 「我还活着」（进程视角） | 「你能服务吗」（TCP 连通/HTTP 200/自定义脚本，服务视角） |
| 盲区 | 进程活着但依赖全挂（DB 连不上），心跳照常 → **假健康** | 探测通过但业务线程池打满 → 同样假健康；探测本身有成本与风暴风险 |
| 适用 | 能改代码的业务服务（临时实例） | 改不了代码的基础组件（MySQL/Redis，持久实例） |
| 网络分区时 | 大面积「失联」→ 需要保护阈值防误摘 | 探测失败同样分不清「死了」还是「网络断了」 |

**实践**：心跳/探测只解决「进程级生死」，**业务级健康要配合就绪探针（readiness）与优雅上下线**：发布时先摘流量（注册中心下线/权重置 0）再停进程，启动时先预热再接流量（5.6），否则健康检查再准也挡不住发布瞬间的报错。

### 4.5 注册中心全挂了，调用还能继续吗？

**结论：能，存量调用可以继续；但系统进入「盲飞」状态。** 主流客户端都维护**本地实例缓存**（内存列表 + 磁盘快照，如 Dubbo 的本地注册缓存文件、Nacos 客户端的本地 failover 缓存、Eureka 客户端的 registry 缓存），调用路径根本不经过注册中心（4.1 的③）。注册中心不可用时：

| 还能做 | 不能做 |
| --- | --- |
| 按缓存列表继续调用、负载均衡、 failover | 发现**新扩容**的实例 |
| 已建立连接的调用完全不受影响 | 感知**已下线/故障**实例的摘除推送（只能靠调用失败 + 客户端容错自己摘） |
| 客户端重启后从磁盘快照恢复列表（Dubbo/Nacos 支持） | 新服务首次订阅（无缓存可用，启动即失败——所以 Dubbo 有 `check=false` 延迟检查） |

**边界/代价**：盲飞期间死实例会持续吃到流量直到客户端容错把它隔离，所以**注册中心的高可用不能省，客户端容错也不能省**——两者是互补而不是互替。**追问**：为什么不能只靠客户端缓存、把注册中心做成单点？因为缓存的新鲜度依赖推送，单点挂掉后扩容/发布/故障摘除全部失效，时间一长缓存与真实拓扑的偏差会大到容错兜不住。

---

## 5. 负载均衡：从加权随机到 P2C（重心）

### 5.1 结论与算法地图

**结论**：客户端发现模型下，负载均衡是**调用方 SDK 的选址算法**；输入是「实例列表 + 权重 + 实时负载指标」，输出是「这一次发给谁」。Dubbo 官方文档确认：**默认策略是加权随机（`random`）**，全部内置策略与配置值如下：

| 算法 | Dubbo 配置值 | 机制一句话 | 短板 |
| --- | --- | --- | --- |
| 加权随机 | `random`（默认） | 按权重算概率随机选 | 慢节点会累积请求（慢而不死，请求越堆越多） |
| 平滑加权轮询 | `roundrobin` | 借鉴 Nginx 平滑 WRR（5.3） | 同样不感知实时负载 |
| 最少活跃 | `leastactive` | 活跃数（发出未返回的请求数）最小者优先，相同则加权随机 | 活跃数是**调用方视角**，多消费者各自统计有偏差 |
| 最短响应 | `shortestresponse` | 滑动窗口内平均 RT 最小者优先 | 流量可能过度集中到快节点 |
| 一致性哈希 | `consistenthash` | 同参数恒定落到同节点（虚拟节点环） | 节点变更时部分请求迁移；不适合无状态均匀分流 |
| P2C | `p2c`（见下注） | 随机选两个，取「连接数/负载」小者 | 需要负载指标；两个都慢时没得选 |
| 自适应 | `adaptive` | P2C 骨架 + 综合 load 指标比较（5.4） | 依赖指标采集与上报链路 |

> 注：`p2c` 为**官方文档口径**；Dubbo 3.3 的 LoadBalance SPI 文件只注册了 `random`/`roundrobin`/`leastactive`/`consistenthash`/`shortestresponse`/`adaptive` 六项，**没有 `p2c` 绑定**——3.3 上只有 `adaptive` 能解析到 P2C 骨架（见 5.4）。

（一致性哈希的环结构、虚拟节点与数据迁移量分析见 [一致性哈希与分片](consistent-hashing-and-sharding.md)，此处只讲它作为 LB 的用法：Dubbo 默认取第一个参数做哈希 key，`hash.arguments` 可指定，适合「同用户落同节点」的有状态路由。）

### 5.2 静态算法为什么不够

随机/轮询只看权重不看**实时状态**：一台机器 GC 停顿、磁盘抖动、宿主机超卖，权重没变但处理能力掉了一半，静态算法继续按原比例喂请求 → 慢节点请求堆积 → 超时 → 重试放大（6.2）。**能者多劳**（leastactive/shortestresponse/P2C）的本质是把「实时负载」引入选址。但负载指标本身有采集延迟与视角偏差，于是有了 P2C 这种「不需要全局精确指标也能大概率选对」的折中（5.5）。

### 5.3 Nginx 平滑加权轮询：算法与数值示例

朴素加权轮询 `{A:5, B:1, C:1}` 会产出 `AAAAABC`——A 连续被打 5 次，突发集中。**平滑 WRR** 让高权重节点「均匀地多」而不是「集中地多」。算法三步（核对 nginx master 分支 `ngx_http_upstream_round_robin.c` 的 `ngx_http_upstream_get_peer`）：

1. 每个节点 `current_weight += effective_weight`；
2. 选 `current_weight` **最大**者为本轮胜者（相等取先遍历到的）；
3. 胜者 `current_weight -= total`（total 为所有节点 effective_weight 之和）。

`{A:5, B:1, C:1}`，total=7，完整一轮 7 次选择：

| 轮次 | 累加后 current_weight (A,B,C) | 胜者 | 胜者减 total 后 |
| --- | --- | --- | --- |
| 1 | (5, 1, 1) | **A** | (-2, 1, 1) |
| 2 | (3, 2, 2) | **A** | (-4, 2, 2) |
| 3 | (1, 3, 3) | **B**（B/C 相等取先） | (1, -4, 3) |
| 4 | (6, -3, 4) | **A** | (-1, -3, 4) |
| 5 | (4, -2, 5) | **C** | (4, -2, -2) |
| 6 | (9, -1, -1) | **A** | (2, -1, -1) |
| 7 | (7, 0, 0) | **A** | (0, 0, 0) ← 回到原点，周期闭合 |

序列 `A A B A C A A`：7 次里 A 占 5、B/C 各 1，比例精确，且 A 从不连续超过 2 次。源码核心：

```c
/* ngx_http_upstream_get_peer（简化） */
peer->current_weight += peer->effective_weight;
total += peer->effective_weight;
if (peer->effective_weight < peer->weight) {
    peer->effective_weight++;              /* 失败降权后逐轮恢复 */
}
if (best == NULL || peer->current_weight > best->current_weight) {
    best = peer;
}
/* 循环结束后 */
best->current_weight -= total;
```

**注意 `effective_weight` 与 `weight` 的分离**：失败时（`ngx_http_upstream_free_round_robin_peer`）执行 `effective_weight -= weight / max_fails`，这是**整数除法**，并且只在结果 `< 0` 时钳到 0——它**不是**「失败 max_fails 次就归零」：例如 `weight=5, max_fails=3`，每失败一次减 `5/3=1`，三次失败后 `effective_weight` 仍为 2。真正让节点退出调度的是 `get_peer` 开头的过滤条件：`fails >= max_fails` 且仍在 `fail_timeout` 窗口内（`now - checked <= fail_timeout`）就跳过该节点，窗口过后重新参与；恢复时每轮遍历 `effective_weight++` 爬回 `weight`，成功路径在 `accessed < checked` 时把 `fails` 清零标记 live。**降权与禁用是两套机制：降权让节点「少接」，禁用让节点「不接」**——合起来才是一个微型熔断 + 预热（与第 6 章熔断、5.6 预热同构）。Dubbo 的 `RoundRobinLoadBalance` 借鉴同一算法（官方文档明确），内部用 `WeightedRoundRobin` 维护每节点的 current 值。

### 5.4 Dubbo 的 P2C 系实现（源码核实）

`AdaptiveLoadBalance`（3.3 分支，扩展名 `adaptive`）的选址就是 P2C 骨架：

```java
// AdaptiveLoadBalance#selectByP2C（简化）
int pos1 = ThreadLocalRandom.current().nextInt(length);
int pos2 = ThreadLocalRandom.current().nextInt(length - 1);
if (pos2 >= pos1) pos2 = pos2 + 1;           // 错位映射保证 pos2 != pos1 且均匀
return chooseLowLoadInvoker(invokers.get(pos1), invokers.get(pos2), invocation);

// AdaptiveLoadBalance#chooseLowLoadInvoker（简化）
long load1 = Double.doubleToLongBits(adaptiveMetrics.getLoad(key1, weight1, timeout1));
long load2 = Double.doubleToLongBits(adaptiveMetrics.getLoad(key2, weight2, timeout2));
if (load1 == load2) {                        // 负载相等 → 按权重随机兜底
    int offset = ThreadLocalRandom.current().nextInt(weight1 + weight2);
    return offset < weight1 ? invoker1 : invoker2;
}
return load1 > load2 ? invoker2 : invoker1;  // load 小者胜
```

load 的具体构成委托给 `AdaptiveMetrics#getLoad(serviceKey, weight, timeout)`（权重与超时参与计算）；该类默认 `attachmentKey = "mem,load"`，暗示会参考实例上报的内存/系统负载指标——**`AdaptiveMetrics` 内部指标公式未在本次逐行核验，此处只确认选址骨架**。另：官方文档把 `p2c` 列为独立配置值（「随机选两个，取连接数小者」），但**已核验：3.3 的 LoadBalance SPI 绑定只有 random/roundrobin/leastactive/consistenthash/shortestresponse/adaptive 六项，没有 `p2c`**；`dubbo-cluster/.../loadbalance/` 目录下也不存在独立的 `P2CLoadBalance.java`——**P2C 逻辑实际落在 `AdaptiveLoadBalance#selectByP2C`**，3.3 上要启用它只能配 `adaptive`（`p2c` 属文档口径，按 SPI 机制大概率无法解析，以 `adaptive` 为准）。

其余实现的锚点方向：`RandomLoadBalance#doSelect`（权重前缀和 + 随机偏移）、`LeastActiveLoadBalance#doSelect`（`RpcStatus#getActive` 计数）、`ShortestResponseLoadBalance#doSelect`（滑动窗口 RT）、`ConsistentHashLoadBalance#doSelect`（虚拟节点环，默认每 Invoker 160 个虚拟节点，`hash.nodes` 可配——160 为文档口径值）。

### 5.5 为什么 P2C：两个选择的数学

**结论**：随机选 1 个，n 个节点的最大负载期望是 `O(log n / log log n)`；**随机选 2 个取轻者，最大负载骤降到 `O(log log n)`**（Mitzenmacher「The Power of Two Choices」经典结果）——从「对数级」到「双对数级」，是指数级改善，而代价只是每次多一次随机与一次比较。

直觉：全选最优需要**全局实时负载视图**（采集贵、有延迟、多消费者视角不一致）；P2C 用「两次随机采样」近似全局信息——只要两个候选里有一个相对空闲，就不会把请求堆到最忙的节点上。**它不追求每次选中最优，只追求「几乎不选中最差」**，这恰好是负载均衡真正需要的性质。Envoy 的 `least_request`、gRPC 的部分 LB 策略都采用 P2C 变体。

**边界/代价**：P2C 依赖负载指标（连接数/活跃数/RT），指标失真（如采集延迟）时退化；节点数很少（1~2 个）时没有选择空间；「两个都忙」时仍会堆积——所以 P2C 要与熔断/限流配合，而不是替代它们。

### 5.6 locality 优先与预热

**locality 优先**：跨可用区/机房调用的 RTT 与故障域都更差，选址应先过滤/降权远端实例（同 zone 优先，远端只做兜底）。Dubbo 3.x 靠路由规则（Mesh Rule/条件路由）表达，Spring Cloud LoadBalancer 有 zone 偏好配置——机制都是「先按拓扑过滤，再在子集里跑 LB」。

**预热（warmup）**：新实例刚启动时 JIT 未编译、连接池未建满、缓存为空，立刻吃满权重流量会被打垮。Dubbo 在 `AbstractLoadBalance#getWeight` 里按启动时间线性爬坡（3.3 分支源码核实）：

```java
// AbstractLoadBalance#calculateWarmupWeight
static int calculateWarmupWeight(int uptime, int warmup, int weight) {
    int ww = (int) (uptime / ((float) warmup / weight));
    return ww < 1 ? 1 : Math.min(ww, weight);   // 权重夹在 [1, weight]
}
// 调用处：uptime = now - invoker.url 里的 timestamp；
// uptime < 0（时间戳在未来）直接返回 1；warmup 默认 10 分钟（文档口径）
```

即新实例权重从 1 线性爬到配置权重，10 分钟（默认）后满血。**边界**：`uptime` 用「本机当前时间 − 实例上报的启动时间戳」计算，**两台机器时钟偏差会直接扭曲预热曲线**（时钟回拨/漂移时权重异常，源码对 uptime<0 只做了返回 1 的兜底）——分布式系统里「算时间差」永远要问一句时钟可信吗，见 [时钟与顺序](clocks-and-ordering.md)。**实践**：发布系统把「摘流量 → 停旧 → 起新 → 预热 → 接流量」做成标准流水线，预热不是框架的可选参数而是发布纪律。

---

## 6. 超时、重试与幂等

### 6.1 超时分层

**结论**：「超时」不是一个值，而是一组预算，层层收紧：

| 层 | 含义 | 典型配置 | 不设会怎样 |
| --- | --- | --- | --- |
| 连接超时 | TCP 建连 + TLS 握手 | 百 ms~秒级 | 连不上的实例长时间占住调用线程 |
| 读超时 | 两次数据包之间的等待 | 秒级 | 半死连接（对端崩溃不发 FIN）永久阻塞 |
| 业务/调用超时 | 一次 RPC 的总预算 | Dubbo `timeout` **默认 1000ms** | 慢调用拖垮上游线程池 |
| 链路 deadline | 整条调用链的剩余预算 | gRPC `grpc-timeout` 头逐跳传递并扣减 | 上游已超时放弃，下游还在傻算（资源浪费 + 无效写入） |

Dubbo 超时优先级（文档口径）：**方法级 > 接口级 > 全局；消费端配置 > 提供端配置**——提供端最了解自己的耗时，给出建议值；消费端按自己的预算覆盖。**实践**：上游超时必须大于「下游超时 + 重试次数 × 下游超时」的某种收敛，否则重试还没做完上游先超时，重试全是无效功；更好的做法是传 deadline，每跳用「剩余预算」而不是固定值。

### 6.2 重试：只用于幂等操作

**结论**：Dubbo 默认集群容错 `failover`、`retries=2`（**不含第一次**，即最多打 3 次，官方配置参考核实）。这个默认值对**读接口**是合理的，对**写接口是危险的**：

- 超时 ≠ 失败：请求可能已在服务端执行成功，只是响应丢了/慢了（3.5）。重试一次扣款 = 扣两次。
- **写接口要么 `retries=0`（或 `failfast`），要么先做幂等**（幂等键、去重表、状态机，见 [幂等与去重](idempotency-and-dedup.md)）。
- 重试要换实例（failover 语义），对着同一个死实例重试三次没有意义。

**重试风暴的算术**：链路上每层都重试 3 次，三层叠加最坏放大 **3×3×3=27 倍**流量——下游本来只是慢，被重试打成彻底雪崩。治理手段：

| 手段 | 机制 |
| --- | --- |
| 指数退避 + 抖动 | 重试间隔 100ms→200ms→400ms 加随机抖动，避免同步共振 |
| **重试预算（retry budget）** | 全局限额：重试流量不超过总请求的 10%~20%（Finagle/Envoy 均有此机制），超预算直接失败——**把重试从「每请求的权利」变成「全局配给」** |
| 只重试可重试错误 | 连接拒绝/REFUSED_STREAM 可重试；业务异常、序列化错误重试无意义 |
| 熔断联动 | 错误率超阈值直接熔断，不再发起重试（见 [限流与熔断](rate-limiting-and-circuit-breaking.md)） |
| hedging（对冲请求） | 等待超过 P95 延迟后向另一实例**并发**补发一份，取先返回者——用少量冗余流量换尾延迟，同样只适用于幂等操作 |

**边界/代价**：重试解决的是**可用性**（偶发故障自愈），不解决**一致性**（跨服务的数据正确性要靠事务/消息方案，见 [分布式事务](distributed-transactions.md)）。重试预算的代价是：极端故障下部分本可重试成功的请求被直接放弃——这是「保住整体」对「保住个体」的取舍。

### 6.3 超时与熔断的配合

超时是**单次调用**的止损，熔断是**一段时间窗口**的止损：某实例连续超时/错误率超阈值 → 熔断器打开 → 后续请求快速失败（不再等满超时）→ 半开探测恢复。没有熔断，1000ms 超时 × 高 QPS 依然能占满线程池；没有超时，熔断器统计不到「失败」信号（请求永远挂着）。两者与限流、隔离的完整状态机见 [限流与熔断](rate-limiting-and-circuit-breaking.md)。

---

## 7. 无状态化与分布式会话

### 7.1 为什么要无状态

**结论**：无状态 = **实例本地不保存「下一次请求还需要」的数据**。它是水平扩容与故障转移的前提：

- 扩容：新实例不需要「搬运状态」就能接流量；
- 故障转移：任何实例挂了，请求换一台继续，用户无感；
- 弹性：Serverless/滚动发布随意起停。

状态不会消失，只会**搬家**：搬到客户端（cookie/JWT/前端存储）、搬到外部存储（Redis/DB）、或搬到「每次都能重算」的地方（缓存可重建）。**有状态服务不是不能做，而是要把状态收敛到专门的层**（数据库、Redis、有状态中间件），让计算层保持无状态。

### 7.2 分布式会话四方案

Web 会话（HttpSession）是最典型的「计算层状态」，四种搬法：

| 方案 | 机制 | 优点 | 代价/边界 |
| --- | --- | --- | --- |
| Session 复制 | Tomcat 集群（DeltaManager）把 session 变更**广播**给所有节点 | 应用零改造 | 每节点存全量 session（内存 ×N）；变更广播 O(N) 流量；节点越多越贵，只适合小集群；复制有延迟窗口 |
| Session 粘滞 | Nginx `ip_hash`（或 cookie 路由）把同用户固定到同节点 | 简单、无额外存储 | **节点挂了会话全丢**；NAT 后大量用户同 IP 导致倾斜；扩容不改变存量分布 |
| **Session 外置** | session 存 Redis，应用经 Spring Session 透明读写 | 实例彻底无状态；故障转移无损；扩容自由 | 多一跳 Redis 读写（每请求）；Redis 自身要高可用（见 [Redis 总结](../redis/summary.md)）；session 大对象要控制体积 |
| JWT | 状态签名后放客户端，服务端只验签 | 服务端零存储、跨域/跨服务天然通行 | **吊销难**（7.3）；payload 不能放敏感数据（只是编码不是加密）；token 体积进每个请求头 |

**Spring Session 外置的源码机制**（核对 spring-session main 分支）：`SessionRepositoryFilter`（`@Order(Integer.MIN_VALUE + 50)`，必须排在任何访问 HttpSession 的 Filter 之前）在 `#doFilterInternal` 里用包装器**偷换 request**：

```java
// SessionRepositoryFilter#doFilterInternal（简化）
SessionRepositoryRequestWrapper wrappedRequest =
        new SessionRepositoryRequestWrapper(request, response);
SessionRepositoryResponseWrapper wrappedResponse =
        new SessionRepositoryResponseWrapper(wrappedRequest, response);
try {
    filterChain.doFilter(wrappedRequest, wrappedResponse);
} finally {
    wrappedRequest.commitSession();      // 请求结束统一写回
}
```

业务代码照常 `request.getSession()`，实际走 `SessionRepositoryRequestWrapper#getSession`：经 `HttpSessionIdResolver`（默认 `CookieHttpSessionIdResolver`，cookie 名 **`SESSION`**）解析 id → `sessionRepository.findById(id)` 从 Redis 读 → 包装成 `HttpSessionWrapper` 返回；新建走 `createSession()`，失效走 `deleteById()`，提交走 `save()`。Redis 实现即 `RedisIndexedSessionRepository`。**业务零改动，session 的读写全部落到 Redis**——这就是「外置」的透明性。Filter 链的位置与执行顺序细节见 [Spring MVC 请求流程](../backend/java/spring/mvc-request-flow.md)。

**边界/代价**：每请求至少一次 Redis 读 + 一次写（`commitSession`），高 QPS 下 session 存储成为热点；`SessionRepositoryFilter` 之后任何提前提交响应的组件都可能让 session 写回时序出问题（源码用 `OnCommittedResponseWrapper` 在响应提交时兜底保存）。

### 7.3 JWT：结构、验签与吊销难题

**结构**：`header.payload.signature`，三段各是 Base64Url 编码：

```text
header:    {"alg":"HS256","typ":"JWT"}
payload:   {"iss":"auth.example.com","sub":"user-1001",
            "exp":1735689600,"iat":1735686000,"jti":"a1b2c3"}
signature: HMAC-SHA256(base64url(header) + "." + base64url(payload), secret)
```

| | HS256 | RS256 |
| --- | --- | --- |
| 算法 | HMAC-SHA256（对称） | RSA-SHA256（非对称） |
| 密钥 | 签发与验证**同一个 secret** | 私钥签发、**公钥验证** |
| 适用 | 单体/同信任域内部 | 多方验证：资源服务只需公钥，拿不到签发能力；开放平台 |
| 风险 | secret 分发给所有验证方，任一方泄露即可伪造 | 私钥只留在认证服务，攻击面小 |

**无状态验证**：资源服务本地验签 + 检查 `exp`，不查任何存储——这正是它「零存储」的来源，也是吊销难题的来源：**签名在过期前永远有效，服务端没有「作废」的抓手**。

吊销的三条路（按工程常用度）：

1. **短过期 + refresh token**：access token 只活 5~15 分钟，refresh token 长命但**只发给认证服务、可服务端作废**；「吊销」= 作废 refresh，access 最多再活一个短窗口。代价：客户端要处理刷新流程。
2. **黑名单**：登出/改密时把 `jti`（或用户+版本号）写进 Redis，TTL 设为 token 剩余有效期，验签后多查一次黑名单。代价：**每请求一次 Redis 查询，无状态退化为「轻状态」**——但比存全量 session 轻得多（见 [Redis 总结](../redis/summary.md)）。
3. **用户级 token 版本**：用户表存 `token_version`，签发时写进 payload，改密/封禁时版本 +1，验证时比对。代价：同样要查存储；适合「全端踢下线」语义。

**安全边界（一句话）**：必须拒绝 `alg=none` 与算法混淆攻击（拿 RS256 的公钥当 HS256 的 secret 伪造签名）——验证端**固定算法白名单**，不信任 token 头里自报的 alg。

**追问：JWT 能替代 Session 吗？** 不是替代关系而是状态位置不同：Session 外置把状态放服务端存储（可即时吊销、可存任意数据），JWT 把状态放客户端（免存储、跨域友好、吊销有窗口）。需要即时踢人/存大状态 → 外置 Session；多端/开放 API/服务间身份 → JWT（常配 RS256）。

### 7.4 SSO 一句话流程

- **CAS**：用户访问业务 A → 未登录重定向到 CAS Server → 认证后带 **ST（Service Ticket）** 回跳 A → A 后端拿 ST 向 CAS 验票 → 建立本地会话；再访问 B 时 CAS 侧已有会话（TGC cookie），免密再发一张 ST。
- **OAuth2 授权码**：客户端引导用户到授权服务器 → 用户同意 → 带 **code** 回跳 → 客户端后端用 code + client_secret 换 **access_token**（code 一次性、短命、走后端通道，token 不经过浏览器 URL）→ 用 token 调资源 API。JWT 常作为 access_token 的载体。

### 7.5 选型速查

| 场景 | 推荐 | 理由 |
| --- | --- | --- |
| 传统单体、2~4 节点、改造预算为零 | Session 粘滞或复制 | 够用；但要知道节点故障/扩容的边界 |
| 微服务 + Web 多实例、要即时踢人 | **Redis 外置 Session** | 无状态计算层 + 可控状态层，吊销即时 |
| 多端（App/小程序/Web）+ 开放 API | **JWT（RS256）+ refresh** | 跨域跨服务免共享存储；接受短吊销窗口 |
| 服务间身份传递 | JWT/mTLS | 与用户会话解耦 |

---

## 8. 配置中心：长轮询、灰度与回滚

**结论**：配置中心解决「改一个开关要重启一片服务」的问题，核心能力是**变更秒级触达 + 灰度 + 可回滚**。

| 机制 | Nacos | Apollo |
| --- | --- | --- |
| 推送 | 1.x：HTTP **长轮询**（服务端挂起约 30s，有变更立即返回，无变更超时返回再续）；2.x/3.x：**gRPC 长连接服务端推送** | HTTP 长轮询（notification 接口挂起约 60s）+ 定时拉取兜底 |
| 灰度 | Beta 发布：指定 IP 列表先生效，验证后全量 | 灰度规则（按 IP/标签）+ 灰度版本独立发布 |
| 回滚 | 历史版本列表，一键回滚到任意历史 | 发布历史 + 回滚（回滚也是一次新发布，可审计） |
| 存储 | 外置 DB（MySQL 等）+ 本地磁盘快照兜底 | 外置 DB + 多级缓存 |

**长轮询为什么是「推送」与「拉取」的折中**：纯推送要维护海量长连接与可靠投递（1.x Nacos 用 UDP 推送就吃了不可靠的亏）；纯短轮询延迟高、空请求多。长轮询用「服务端 hold 住请求」把拉的实时性逼近推，连接模型却仍是普通 HTTP——**2.x 有了 gRPC 长连接基座后才整体升级为真推送**。

**配置与注册的关系（一句话）**：注册中心管「谁在哪」（动态地址，软状态、可过期），配置中心管「行为参数」（开关/阈值/文案，要审计、要灰度、要回滚）；Nacos 把两者合进一个进程共享连接与部署，但数据模型与一致性路径各自独立——**合并的是运维入口，不是数据语义**。

**边界/代价**：配置推送是「最终一致」的——灰度期间新旧配置并存，代码必须兼容两种取值；配置热更新要处理监听回调的线程安全与 Bean 刷新语义（`@RefreshScope` 的重建成本），不是所有字段都适合热更（连接池大小、线程池参数改了要重建资源）。

---

## 9. 服务网格：治理逻辑下沉 Sidecar

### 9.1 机制：治理从 SDK 挪进代理

**结论**：Service Mesh 把第 4~6 章的治理能力（发现、LB、超时重试、熔断、mTLS、遥测）从业务进程内的 SDK **下沉到每个实例旁边的独立代理进程（Sidecar，事实标准 Envoy）**，业务只管发请求到 `localhost` 代理：

```mermaid
flowchart LR
    subgraph PodA["服务 A 实例"]
        A["业务进程<br/>(任意语言)"] --- SA["Sidecar (Envoy)"]
    end
    subgraph PodB["服务 B 实例"]
        B["业务进程"] --- SB["Sidecar (Envoy)"]
    end
    CP["控制面 istiod<br/>(Istio)"] -.->|"xDS 下发"| SA
    CP -.->|xDS| SB
    SA -->|"mTLS + 路由/重试/熔断"| SB
```

- **xDS**：Envoy 与控制面之间的发现协议族——LDS（Listener）、RDS（Route）、CDS（Cluster）、EDS（Endpoint）、SDS（Secret），ADS 把它们聚合到一条 gRPC 流上增量下发。**注册中心的实例列表，最终变成 EDS 推给每个 Sidecar**——Mesh 没有消灭注册发现，只是把消费方从业务 SDK 换成了代理。
- **Istio 控制面**：1.5 起 Pilot（流量）、Citadel（证书）、Galley（配置）合并为单体 **istiod**；K8s 场景直接 watch API Server 的 Service/Endpoints，etcd 就是它的注册中心。
- Nacos 3.0 支持 xDS（第 4 章），可作轻量 Mesh 控制面；Dubbo 3.x 也有 proxyless xDS 路线——**SDK 与 Mesh 的边界正在互相渗透**。

### 9.2 SDK 治理 vs Mesh 对照

| 维度 | SDK（Dubbo/Spring Cloud） | Mesh（Istio + Envoy） |
| --- | --- | --- |
| 多语言 | 每种语言一套 SDK，能力对齐难 | **语言无关**（代理在进程外） |
| 治理升级 | 业务改依赖、重新发版（推动全公司升级是噩梦） | **升级 Sidecar/控制面即可**，业务无感 |
| 性能 | 进程内调用，无额外跳数 | 每请求多两跳代理（进出各一），RT 与 CPU 有额外开销；localhost 通信已尽量压低 |
| 运维复杂度 | 组件少（注册中心 + 配置中心） | 多出控制面、Sidecar 注入、证书轮转、xDS 排障——**需要专职平台团队** |
| 能力深度 | 框架级精细控制（方法级超时、参数级路由） | 通用流量治理强；业务语义级治理仍需 SDK 配合 |
| 故障面 | SDK bug 随业务进程炸 | Sidecar 挂 = 该实例断网；控制面挂 = 存量流量可续（xDS 有缓存）但变更停摆 |

### 9.3 什么时候不该上 Mesh

- **单语言 Java 栈 + Dubbo/Spring Cloud 已跑顺**：Mesh 的多语言与免发版升级收益兑现不了，纯增加一跳与运维面；
- **团队没有 K8s 与专职平台能力**：istiod/证书/xDS 的排障成本会反噬；
- **极致延迟敏感**（高频交易、实时推理网关）：两跳代理的开销不可接受；
- **规模小**（几十个服务以内）：SDK 治理的升级痛点还没到临界点。

**判断口径**：Mesh 买的是「**治理与业务解耦 + 多语言统一**」，付的是「**每请求一跳 + 一套平台运维**」。服务数量、语言异构度、平台团队成熟度三个变量过了临界点才划算——能说出「不该上」的理由，比背 Istio 组件名更能体现判断力。

---

## 10. 高频追问集

**Q1：为什么 ZooKeeper 不适合做注册中心？**
期望答案：从 CAP 角度，ZK 是 CP（ZAB 多数派提交）：网络分区时少数派侧不可写，新实例注册不上、故障摘除也写不进，注册功能整体不可用；而注册表数据天然容忍短暂过期（调用方拿到死地址可以 failover），更需要分区时仍可用的 AP。ZK 的强一致适合锁/选举/元数据这类「不能有两个真相」的数据。补充：会话断开即摘除在分区抖动时可能误摘，且 watch 一次性触发需要客户端兜底重拉。

**Q2：Eureka 自我保护在防什么？**
期望答案：防「灾难性网络事件把注册表清空」。大面积心跳失联更可能是网络分区而非实例真死；当待剔除实例占比超过 15%（续约率低于 85%）时停止剔除，宁可保留过期实例也不误摘健康实例，避免错误列表扩散给所有客户端。代价是死实例滞留，调用方要靠重试/熔断自救；确认误触发可人工临时关闭。

**Q3：让你设计一个 RPC 协议，怎么设计？**
期望答案：先回答四个问题再给字段——协议识别（魔数+版本）、消息边界（长度字段解粘包半包）、请求响应配对（请求 ID 支持单连接并发）、编码协商（序列化标志+消息类型/事件位）。可举 Dubbo 16 字节头（0xdabb/flag/status/8B ID/4B 长度）或 gRPC 复用 HTTP/2（stream 即请求 ID、长度前缀消息、trailer 带状态）。加分：长度字段回填 vs 前置的取舍、payload 上限防攻击、心跳事件位。

**Q4：JWT 怎么吊销？**
期望答案：JWT 验签不查存储，过期前签名恒有效，所以没有原生吊销。三条路：短过期 access + 可作废的 refresh（接受分钟级窗口）；jti 黑名单进 Redis（TTL=剩余有效期，每请求多一次查询）；用户级 token 版本比对。本质是「用一点服务端状态换吊销能力」，按业务对即时性的要求选。安全上固定算法白名单，拒绝 alg=none 与 RS256→HS256 混淆。

**Q5：负载均衡为什么用 P2C 而不是全局最少负载？**
期望答案：全局精确负载视图采集贵、有延迟、多消费者视角不一致；P2C 随机选两个取轻者，把最大负载从随机的 O(log n/log log n) 降到 O(log log n)（power of two choices），用一次额外比较近似全局信息。它不保证选中最优，但几乎不选中最差——这正是 LB 需要的。Dubbo adaptive、Envoy least_request 都是 P2C 系。边界：指标失真时退化，需与熔断配合。

**Q6：注册中心全挂了，服务还能调用吗？**
期望答案：能。调用路径不经过注册中心，客户端有内存+磁盘的实例缓存，存量调用照常。但进入盲飞：发现不了新实例、收不到摘除推送，死实例靠调用失败+客户端容错隔离；新服务首次订阅无缓存会失败（Dubbo check=false 可延迟）。所以注册中心 HA 与客户端容错互补，缺一不可。

**Q7：同步 RPC 底层是同步的吗？请求 ID 和 traceId 什么区别？**
期望答案：不是。底层是异步 IO + 请求 ID 配对：发送前把请求 ID→CompletableFuture 登记进全局 static map，响应回来按 ID complete，超时由时间轮伪造超时响应走同一完成路径；「同步」只是调用线程在 future 上阻塞。请求 ID 是 JVM 级自增（`Request.INVOKE_ID`，随机起点），在单进程内唯一；traceId 是跨服务全局唯一、随调用链透传，两者生命周期与唯一性范围都不同。

**Q8：Session 外置和 JWT 怎么选？**
期望答案：看状态放哪与吊销要求。外置 Session：状态在 Redis，即时吊销、可存大状态，每请求多一跳存储；JWT：状态签名后在客户端，服务端零存储、跨域跨服务友好，但吊销有窗口、payload 不能放敏感数据。要即时踢人/重会话 → 外置；多端开放 API/服务间身份 → JWT（RS256 + refresh）。两者可组合：用户会话外置，服务间传递用 JWT。

---

## 11. 参考资料

**官方文档**

- Dubbo 3.x 负载均衡（策略表、默认 random、平滑加权说明）：<https://cn.dubbo.apache.org/zh-cn/overview/what/core-features/load-balance/>
- Dubbo 负载均衡配置细节（p2c/adaptive 配置值）：<https://cn.dubbo.apache.org/zh-cn/overview/mannual/java-sdk/tasks/service-discovery/loadbalance/>
- Dubbo 配置参考（timeout=1000、retries=2、cluster=failover 默认值）：<https://cn.dubbo.apache.org/zh-cn/docs/references/xml/dubbo-consumer/>
- Nacos 官方 ebook《注册中心的设计原理》《服务数据模型》（临时/持久实例、Distro/Raft、2.0 长连接）：<https://nacos.io/docs/ebook/ynstox/>、<https://nacos.io/docs/ebook/knk2h0/>
- Nacos 3.0 部署手册（端口 8848/9848/9849/7848/8080、控制台拆分）：<https://nacos.io/docs/latest/manual/admin/deployment/deployment-overview/>
- Nacos 3.0 架构博客（MCP Registry、xDS）：<https://nacos.io/en/blog/nacos-gvr7dx_awbbpb_gzlzyehxberthsng/>
- Eureka wiki · 客户端服务端通信（30s/90s、传播约 2 分钟）：<https://github.com/Netflix/eureka/wiki/Understanding-eureka-client-server-communication>
- Eureka wiki · 自我保护模式（>15% 阈值、停止剔除、退出条件）：<https://github.com/Netflix/eureka/wiki/Server-Self-Preservation-Mode>
- gRPC over HTTP/2 官方协议规范：<https://github.com/grpc/grpc/blob/master/doc/PROTOCOL-HTTP2.md>
- Protobuf proto3 语言指南（字段编号、reserved、兼容性）：<https://protobuf.dev/programming-guides/proto3/>
- Nginx 负载均衡官方文档（round-robin/least_conn/ip_hash/weight）：<https://nginx.org/en/docs/http/load_balancing.html>
- Spring Session 官方文档：<https://docs.spring.io/spring-session/reference/>
- Spring Cloud OpenFeign：<https://docs.spring.io/spring-cloud-openfeign/reference/>
- ZooKeeper 官方文档（临时节点/会话/watch）：<https://zookeeper.apache.org/doc/current/>
- etcd 官方文档（lease/watch）：<https://etcd.io/docs/>
- Apollo 配置中心：<https://www.apolloconfig.com/>
- Envoy xDS 与负载均衡：<https://www.envoyproxy.io/docs/envoy/latest/>
- Istio 架构（istiod）：<https://istio.io/latest/docs/ops/deployment/architecture/>
- JWT RFC 7519：<https://datatracker.ietf.org/doc/html/rfc7519>；OAuth2 RFC 6749：<https://datatracker.ietf.org/doc/html/rfc6749>

**本文源码锚点（已核对分支）**

- Dubbo（apache/dubbo `3.3`）：`JavassistProxyFactory#getProxy` / `#getInvoker`、`AbstractProxyInvoker#invoke`、`Wrapper#invokeMethod`、`HeaderExchangeChannel#request`、`ExchangeCodec#encodeRequest`（HEADER_LENGTH=16、MAGIC=0xdabb）、`DefaultFuture#received` / `#doReceived`（extends CompletableFuture、HashedWheelTimer 30ms）、`AdaptiveLoadBalance#selectByP2C` / `#chooseLowLoadInvoker`、`AbstractLoadBalance#getWeight` / `#calculateWarmupWeight`
- Spring Session（main）：`SessionRepositoryFilter#doFilterInternal`、`SessionRepositoryRequestWrapper#getSession` / `#commitSession`、`CookieHttpSessionIdResolver`、`RedisIndexedSessionRepository`
- Nginx（master）：`ngx_http_upstream_get_peer`（current_weight/effective_weight）、`ngx_http_upstream_free_round_robin_peer`（失败降权 weight/max_fails）

**未逐行核验项（文中已标注）**：`AdaptiveMetrics#getLoad` 的指标公式；Dubbo 预热默认 10 分钟与一致性哈希 160 虚拟节点为文档口径值；各序列化性能为定性排序。（`p2c` 无 SPI 绑定、P2C 逻辑位于 `AdaptiveLoadBalance` 一条已核验，见 5.4。）

**兄弟专题**：[CAP 与一致性模型](cap-and-consistency-models.md)、[共识与 Raft](consensus-and-raft.md)、[分布式事务](distributed-transactions.md)、[幂等与去重](idempotency-and-dedup.md)、[限流与熔断](rate-limiting-and-circuit-breaking.md)、[一致性哈希与分片](consistent-hashing-and-sharding.md)、[时钟与顺序](clocks-and-ordering.md)、[分布式追踪](distributed-tracing.md)、[分布式 ID 生成](distributed-id-generation.md)

---

## 附：一页速记

**RPC 与协议**
1. RPC = 动态代理 + 序列化 + 协议编码 + 网络传输 + 服务端分发 + 结果回传；「像本地」只是语法，超时是第三种结果状态。
2. Dubbo 链：`JavassistProxyFactory#getProxy` → `InvokerInvocationHandler` → Cluster/LoadBalance → `HeaderExchangeChannel#request` → `ExchangeCodec`；服务端 `Wrapper#invokeMethod` 字节码分派。
3. 协议头四件套：魔数版本（识别）、长度字段（粘包半包）、请求 ID（并发配对）、序列化/类型标志（协商）。Dubbo 头 16 字节，魔数 0xdabb。
4. gRPC = HTTP/2：一次 RPC 一条 stream，长度前缀消息，grpc-status 在 trailer；HTTP/2 消应用层队头阻塞，TCP 层仍在。
5. 异步转同步：`DefaultFuture extends CompletableFuture`，FUTURES 按请求 ID 配对，时间轮 30ms tick 伪造超时响应；请求 ID ≠ traceId。

**注册发现**
6. 注册中心在发现路径不在调用路径；客户端有本地缓存，注册中心全挂存量调用可续，但盲飞（不知新增与摘除）。
7. Eureka AP：30s 心跳/90s 剔除；待剔除 >15% 触发自我保护停止剔除——宁留过期不误摘。
8. ZK/etcd CP：临时节点/lease 绑会话，分区少数派不可写 → 注册不可用；适合锁/选举而非地址列表。
9. Nacos：临时实例 AP（Distro）+ 持久实例 CP（JRaft）；2.x gRPC 长连接替代 UDP 推送，连接断即摘除；3.0 控制台拆分 + MCP/xDS。
10. 地址列表容忍过期 → 注册中心偏 AP；「不能有两个真相」的数据才用 CP。

**负载均衡**
11. Dubbo 默认加权随机（random）；慢节点累积请求是静态算法通病，能者多劳靠 leastactive/shortestresponse/P2C。
12. 平滑 WRR 三步：current += effective → 选最大 → 胜者减 total；{5,1,1} → AABACAA；失败按 weight/max_fails 降权（整数除法），`fails >= max_fails` 在 fail_timeout 窗口内禁用；恢复逐轮 ++。
13. P2C：随机两个取轻者，最大负载 O(log n/log log n) → O(log log n)；不求最优、只求几乎不选最差。
14. 预热权重线性爬坡（默认 10 分钟），uptime 依赖时钟——时钟偏差扭曲预热；locality 先过滤再 LB。

**超时重试与无状态**
15. Dubbo 默认 timeout=1000ms、retries=2（failover）；写接口 retries=0 或先幂等；超时≠失败，服务端可能已执行。
16. 重试风暴三层 27 倍；治理：退避+抖动、重试预算 10%~20%、只重试可重试错误、熔断联动；hedging 换尾延迟。
17. 无状态 = 状态搬家：客户端（JWT）/外部存储（Redis Session）/可重算（缓存）。
18. Session 四案：复制（广播 O(N)）、粘滞（故障丢会话）、外置（`SessionRepositoryFilter` 偷换 request，cookie SESSION）、JWT（吊销难）。
19. JWT 吊销三招：短过期+refresh、jti 黑名单（Redis TTL）、用户 token 版本；固定算法白名单防 alg=none/混淆。
20. Mesh 买「治理与业务解耦+多语言」，付「每请求两跳代理+平台运维」；单语言 Java 栈/小团队/低延迟场景不该上。

**一句话**
> RPC 把网络伪装成本地调用，服务治理则是在伪装失效的地方兜底：注册中心容忍过期保可用，负载均衡用两个选择近似全局，超时重试只救幂等，无状态化让实例随时可弃——四件事共用一个世界观：接受 partial failure，把损失控制在局部。

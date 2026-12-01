# Dubbo 协议与网络传输：报文格式、编解码、连接管理与线程模型

> 一句话概括：一次 Dubbo 调用最终要变成「16 字节头 + 序列化 body」的一串字节，框架必须同时回答三个问题——**帧怎么划、请求怎么配对、谁来干活**；
> 本文沿 `ExchangeCodec` → `DefaultFuture` → `NettyTransporter` → `Dispatcher/ThreadPool` 讲清这三件事的机制、默认值来源与代价。

预计阅读时间：大约 80 分钟

所属主题：[Dubbo 常见面试题总结](summary.md)

本文以 **Dubbo 3.3.x** 为基线（写作时最新 3.3.7），源码锚点用 `类名#方法名`。逐行核对基于本地 3.2.6 源码树（携程分支），并用 3.3 分支复核了 `ExchangeCodec` 的常量与解码分支、`CommonConstants` 的线程池默认值；未复核的行为会写明「按 3.2.6」，未核验项集中在文末。阅读前建议先看 [架构分层与核心对象模型](architecture-and-core-model.md)，本文不重复调用链总览；TCP 字节流、Nagle 与延迟 ACK 等通用原理见 [TCP 可靠传输与流量控制](../../../network/tcp-reliability-and-flow-control.md)，这里只讲 Dubbo 的实现。

---

## 0. 阅读路线

| 读者 | 建议阅读 | 关注点 |
| --- | --- | --- |
| 初级（1 年内） | 1.2、2.1、3.2、3.3、8.1~8.3 | 默认协议、头有哪几段、请求在哪个线程跑 |
| 中级（1~3 年） | 2.4、3.4、4.2~4.4、5.2、6.3~6.4、8.4~8.6 | 逐字段解析、粘包解法、Future 配对、线程池参数 |
| 高级（3 年+） | 4.5~4.7、6.5、7.3~7.5、8.7~8.9、9、10 | 解码线程取舍、连接复用、隔离模式、打满治理 |
| 选型/架构 | 1.2~1.3、2.5、10 | dubbo 协议的边界、何时多连接、何时换 Triple |

目录：

1. 协议全景：Protocol 层决定什么
2. 三个设计决定：长连接、单连接、二进制
3. 报文格式：16 字节头 + 变长 body
4. 编解码源码：魔数、长度、粘包与半包
5. 事件、心跳与重连
6. Exchange 层：请求 ID、Future 与超时
7. 传输层与连接管理
8. 线程模型：IO 线程、业务线程与五种 Dispatcher
9. 线程池打满：现象、定位与治理
10. 边界与代价清单
11. 高频追问集
12. 参考资料

---

## 1. 协议全景：Protocol 层决定什么

### 1.1 三个决定，一个「不决定」

**结论**：Protocol 层只决定**帧格式、连接形态、线程归属**；不决定发给谁（Cluster）、不决定对象怎么序列化（Serialization）、也不决定治理规则（Filter/Router）。

| 决定 | 实现 | 本文 |
| --- | --- | --- |
| 帧格式 | `ExchangeCodec` 的 16 字节头 + `DubboCodec` 的 body | 第 3、4 章 |
| 请求-响应语义 | `Request`/`Response` + `DefaultFuture` | 第 6 章 |
| 连接形态 | `DubboProtocol#getClients`：共享单连接 / `connections=N` / 懒连接 | 第 7 章 |
| 线程归属 | `Dispatcher` + `ThreadPool` | 第 8 章 |

**边界**：Protocol 层本身很薄（`export` 建 Server、`refer` 建 Client）；能指出它把帧、连接、线程绑在一个 scheme 上，才算答到点。

### 1.2 五种协议一句话

| 协议 | 传输/帧 | 一句话定位 | 别用的场景 |
| --- | --- | --- | --- |
| `dubbo` | TCP 长连接 + 私有二进制帧 | Java 同栈内部高频调用，治理最全 | 跨语言、穿透网关、流式 |
| `tri` | HTTP/1、HTTP/2、HTTP/3；IDL 与 Java 接口 wrapper 两种模式 | 跨语言、流式、可被网关/Mesh 识别；3.3 起 REST 也由它发布 | 老客户端不能升级 |
| `rest` | HTTP/1.1 + JAX-RS（3.2 及以前） | **3.3 已移除**原 REST 协议实现，REST 能力并入 `tri`（见 [Triple 与跨语言](triple-and-cross-language.md)） | 3.3 项目直接选 `tri` |
| `injvm` | 不走网络 | 同进程 consumer/provider 本地短路 | 跨进程 |
| `rmi`/`hessian` | RMI / HTTP + Hessian | 历史兼容 | 新项目 |

默认值：`CommonConstants.DEFAULT_PROTOCOL = "dubbo"`，`DubboProtocol.DEFAULT_PORT = 20880`（3.2.6 核对，3.3 未变）。Triple 的细节见 [Triple 与跨语言](triple-and-cross-language.md)。

**边界**：一个应用可同时暴露多协议，但每个协议都带来**独立端口、独立 Server、独立线程池、独立序列化约束**——多协议不是多一个选项，而是多一份运维面。

### 1.3 分工

序列化、注册、治理、指标的细节分别见对应专题，本文只讲字节层与线程层。

---

## 2. 三个设计决定：长连接、单连接、二进制

### 2.1 一张表

| 决定 | 收益 | 代价 | 何时失效 |
| --- | --- | --- | --- |
| 长连接 | 省三次握手/TLS 握手；避免大量 `TIME_WAIT`；心跳可探测存活 | 服务端 fd 常驻；中间设备空闲断链；要维护重连状态机 | 调用极稀疏；对端频繁发布 |
| 单连接 | fd 少；一条连接承载大量 in-flight 请求；连接级治理简单 | 字节层队头阻塞；单 socket 缓冲成为上限 | 大报文、慢消费者 |
| 二进制私有帧 | 16 字节定长头、无文本解析；序列化 ID 随帧携带 | 不可读、通用网关无法直接理解；跨语言要重写协议栈 | 跨语言、七层路由 |

### 2.2 为什么长连接

**机制**：`DubboProtocol#initClient` 只在「第一次引用某地址」时 `Exchangers.connect`，之后所有调用复用同一个 `ExchangeClient`；默认开心跳（`heartbeat=60000`），由 `HeartbeatTimerTask` 与 Netty `IdleStateHandler` 保活。

**代价**：每个 consumer 实例对每个 provider 地址至少占一条连接，几千实例就是几千 fd；空闲连接会被 NAT/负载均衡按空闲超时切断，且**切断不会有 FIN 通知应用**，只能靠心跳发现。长连接还意味着「连接状态」成为系统状态：发布、扩缩容、抖动都会触发重连（见 5.4）。

### 2.3 为什么默认单连接

**结论**：因为用 NIO 异步 IO，一条 TCP 连接可同时挂成千上万个未完成请求；**并发度由服务端线程池决定，不是连接数**。加连接不提高并发上限，只增加 fd 与调度开销。

**机制**：消费端 `DubboInvoker#doInvoke` 构造 `Request` 交给 `HeaderExchangeChannel#request` 后立即返回；同一连接上的请求互不等待。服务端 `HeaderExchangeHandler#received` 每收到一个 `Request` 就派发到业务池，处理完各自回写。响应顺序与请求顺序无关，配对靠 request id。

**边界**：单连接 ≠ 单线程。连接是字节通道，线程是执行资源，二者正交；把「单连接」理解成「串行处理」是最常见的误解。

### 2.4 单连接的代价：队头阻塞发生在哪

**结论**：Dubbo 的**业务层没有队头阻塞**（响应乱序、id 配对），**字节层有**——大响应或慢消费者会让同连接后面的小响应排队。

| 层次 | 与单连接相关 | 表现 | 缓解 |
| --- | --- | --- | --- |
| 业务处理 | 否 | 请求在池内并行 | — |
| TCP 字节流 / 发送缓冲 | **是** | 大响应的字节排在前面；客户端读得慢导致窗口满、`write` 排队 | 拆大报文、压缩、`connections>1`、限流 |
| Netty event loop 写队列 | **是** | 同一 loop 上多个 channel 共享写线程 | 增加 `iothreads`、别在 IO 线程做重活 |
| 业务线程池 | 否（常被误判） | 慢方法占满 200 线程，所有连接一起慢 | 隔离、限流、异步化（第 9 章） |

**算一笔账**：1MB 响应在 100Mbps 链路上约占 80ms 发送时间，这 80ms 内同连接的小响应只能等；若客户端读取慢，发送缓冲填满后响应继续堆在待写队列。**这不是 bug，是一条字节流的物理约束。**

**追问：HTTP/1.1 的队头阻塞被骂得很惨，Dubbo 为什么能接受？** HTTP/1.1 的阻塞在**请求侧**（响应必须按序返回）；Dubbo 允许响应乱序，业务层不受影响，剩下的只是字节层排队，量级小得多。这正是「私有二进制 + 请求 id」相对 HTTP/1.1 的核心优势。

### 2.5 什么时候该多连接

只有「单连接字节层吞吐成为瓶颈」时才加：大报文、写缓冲打满、需要连接级隔离；**不要为「提高并发」加连接**。

**机制**：`connections=N` 时 `DubboProtocol#getClients` 走 `ExclusiveClientsProvider`，每个服务引用建 N 条；`DubboInvoker#doInvoke` 用 `index.getAndIncrement() % size` **按调用轮询**。

**代价**：轮询不感知负载，长尾会堆在一条连接上；`N × consumer 实例数` 就是 provider 的 fd 压力；多连接不能使同一服务的两个请求「并行」（它们本来就能），只是把字节流分开。`connections` 是**地址级**参数，同地址所有服务共享这套连接。

**实践**：默认不动；确实遇到单连接吞吐上不去时，先减小报文（分页、压缩、字段裁剪），再考虑 `connections=2~4`。**连接数是最贵的扩容方式。**

---

## 3. 报文格式：16 字节头 + 变长 body

### 3.1 总览

```text
+---------------- 16 bytes header ----------------+---- body (length bytes) ----+
| magic(2) | flag(1) | status(1) | id(8) | len(4)  | serialized payload           |
+--------------------------------------------------+------------------------------+
```

头定长 16 字节：解码器读到 16 字节就知道「是不是 Dubbo 帧、body 多长」，从而在字节流里切帧。body 变长，序列化方式由头里的 5 位 ID 决定。**头不携带协议版本**，版本号是 body 第一个字段，所以「必须先解 body 才知道对端版本」。

源码常量（`ExchangeCodec`，3.2.6 与 3.3 分支一致）：

```java
protected static final int HEADER_LENGTH = 16;
protected static final short MAGIC = (short) 0xdabb;
protected static final byte FLAG_REQUEST = (byte) 0x80;
protected static final byte FLAG_TWOWAY  = (byte) 0x40;
protected static final byte FLAG_EVENT   = (byte) 0x20;
protected static final int SERIALIZATION_MASK = 0x1f;
```

### 3.2 header 逐字节

| 偏移 | 长度 | 字段 | 含义 |
| --- | --- | --- | --- |
| 0 | 1 | magic high | 固定 `0xda` |
| 1 | 1 | magic low | 固定 `0xbb` |
| 2 | 1 | flag | bit7 请求/响应；bit6 two-way；bit5 事件；低 5 位序列化 ID |
| 3 | 1 | status | **仅响应**：20 OK、25 序列化错误、30/31 客户端/服务端超时、35 连接失效、40 坏请求、50 坏响应、60 服务未找到、70 服务端调用异常、80 服务端错误、90 客户端错误、100 线程池打满；请求此字节为 0。**业务异常不走 status**，用 20 + body 标记（见 3.4） |
| 4 | 8 | request id | `long`，大端；请求与响应必须一致 |
| 12 | 4 | body length | `int`，大端；**不含 16 字节头** |

```text
bit:   7   6   5   4   3   2   1   0
     +---+---+---+---+---+---+---+---+
     | 1 | 1 | 0 | 0 | 0 | 0 | 1 | 0 |  = 0xC2（请求 + 双向 + hessian2）
     +---+---+---+---+---+---+---+---+
       |   |   |   +---+---+---+---+
       |   |   |     serialization id = 2
       |   |   +-- event = 0
       |   +------ two-way = 1
       +---------- request = 1
```

序列化 ID（`org.apache.dubbo.common.serialize.Constants`）：`hessian2=2`、`java=3`、`compactedjava=4`、`nativejava=7`、`fastjson2=23`。低 5 位意味着**最多 32 种序列化**，是硬上限；Triple 的 protobuf 不走这 5 位。`java`/`compactedjava`/`nativejava` 是历史 ID，3.3 默认不再提供 JDK 序列化，需额外引依赖。

**边界**：`status` 只有 1 字节且无扩展位；`bodyLen` 理论可到 2GB，但实际受 `payload`（默认 8MB）约束——**字段能装不等于能发**。

### 3.3 请求体结构

**结论**：body 不是「一个对象」，而是**按固定顺序写的一串字段**；顺序由 `DubboCodec#encodeRequestData` 与 `DecodeableRpcInvocation#decode` 两端约定，改顺序就会解码错位。

```java
out.writeUTF(version);                            // 协议版本，固定 "2.0.2"
String serviceName = inv.getAttachment(INTERFACE_KEY);
if (serviceName == null) serviceName = inv.getAttachment(PATH_KEY);
out.writeUTF(serviceName);                        // 服务路径
out.writeUTF(inv.getAttachment(VERSION_KEY));     // 服务版本，可为空串
out.writeUTF(inv.getMethodName());
out.writeUTF(inv.getParameterTypesDesc());        // JVM 描述符拼接
for (int i = 0; i < args.length; i++) {
    out.writeObject(callbackServiceCodec.encodeInvocationArgument(channel, inv, i));
}
out.writeAttachments(inv.getObjectAttachments());
```

| # | 字段 | 说明 |
| --- | --- | --- |
| 1 | dubbo version | **固定 `"2.0.2"`**（协议版本，不是发行版本） |
| 2 | service path | 优先 `interface` 附件，回退 `path` 附件（3.2.6 为 #6138 兼容） |
| 3 | service version | 服务 `version`，无版本写空串 |
| 4 | method name | 方法名 |
| 5 | parameter types desc | JVM 描述符**直接拼接**：`(String, long)` → `Ljava/lang/String;J`，无参为空串 |
| 6 | arguments | 逐个 `writeObject`，个数由 desc 推导 |
| 7 | attachments | 隐式参数 Map：`path`、`version`、`group`、`timeout`、`traceId`、`token` 等 |

三个坑：

- **`"2.0.2"` 是协议版本**，不是 Dubbo 2.0.2；发行版本在 URL 的 `release` 参数与 attachments 里。
- **`group` 不在固定字段**，只在 attachments；provider 用 `serviceKey(port, path, version, group)` 查 `exporterMap`，丢了就是 `Not found exported service`。
- **描述符与实参必须严格一致**，重载方法靠它区分；不一致会导致 `desc2classArray` 解析失败或找不到方法。

`RpcInvocation#getParameterTypesDesc()` 在构造时用 `ReflectUtils.getDesc(Class[])` 生成（数组加 `[`、基本类型单字母、对象 `L...;`）；provider 端用 `ReflectUtils.desc2classArray(desc)` 还原 `Class[]` 再 `getMethod`。这是「字符串 → Class」的反射入口，也是序列化安全检查的重点（见 [序列化与编解码](serialization-and-codec.md)）。

### 3.4 响应体结构

响应体第一个字节是结果类型标记，后面才是数据；带不带 attachments 取决于协议版本是否落在 `[2.0.2, 2.0.99]`（3.x 固定发 `2.0.2`）。

| 标记 | 常量 | 含义 | 后续字节 |
| --- | --- | --- | --- |
| 0 | `RESPONSE_WITH_EXCEPTION` | 异常 | `writeThrowable` |
| 1 | `RESPONSE_VALUE` | 返回值 | 一个序列化对象 |
| 2 | `RESPONSE_NULL_VALUE` | null | 无 |
| 3/4/5 | `..._WITH_ATTACHMENTS` | 异常/值/null + 附件 | 数据 + attachments |

`DubboCodec#encodeResponseData` 用 `Version.isSupportResponseAttachment(version)` 判断：协议版本在 `[2.0.2, 2.0.99]` 才用 3/4/5。**这是隐蔽的兼容边界**：老客户端拿不到响应附件，依赖附件回传的隐式参数、`dubboVersion` 会丢。异常分两层：业务异常走 `AppResponse.setException` + 标记 0/3，由消费端 `ExceptionFilter` 还原；**协议级错误**（解码失败、找不到服务、线程池打满）走 header 的 `status` 非 20 分支，body 是 `writeUTF(errorMessage)`，由 `DefaultFuture#doReceived` 转成 `RpcException`。

### 3.5 手动解析一个请求帧（可运行）

下面只依赖 JDK（`HexFormat` 需 JDK 17+；Java 8 换成手写 hex 解析即可）。示例字节是一帧「hessian2 + 双向请求」，`body length` 按 47 示例填写——**真实长度必须从抓包或编码器输出里取**。

```java
import java.util.HexFormat;

public class DubboFrameDump {
    public static void main(String[] args) {
        byte[] f = HexFormat.of().parseHex("dabb" + "c2" + "00" + "0000000000000001" + "0000002f");
        if (((f[0] & 0xff) << 8 | (f[1] & 0xff)) != 0xdabb) throw new IllegalArgumentException("bad magic");
        int flag = f[2] & 0xff;
        long id = 0;  for (int i = 4; i < 12; i++) id  = (id  << 8) | (f[i] & 0xffL);
        int  len = 0; for (int i = 12; i < 16; i++) len = (len << 8) | (f[i] & 0xff);
        System.out.printf("request=%s twoWay=%s event=%s serialization=%d status=%d id=%d body=%d total=%d%n",
                (flag & 0x80) != 0, (flag & 0x40) != 0, (flag & 0x20) != 0,
                flag & 0x1f, f[3] & 0xff, id, len, 16 + len);
    }
}
```

输出：

```text
request=true twoWay=true event=false serialization=2 status=0 id=1 body=47 total=63
```

`ExchangeCodec#decode` 就是这段逻辑的逆过程：比 magic、读 `f[12..15]`、`readable < 16 + len` 返回 `NEED_MORE_INPUT`。

### 3.6 头部的三个硬约束

16 字节定长且**没有扩展位/版本位**，新能力只能塞 body/attachments，协议无法平滑演进（这也是 3.x 另起 Triple 的动因之一）；序列化 ID 只有 5 位，最多 32 种；body 是「顺序约定」而非自描述结构，任一端字段顺序/类型变化都会错位，错误表现为脏数据或 `ClassCastException`——只能靠两端 SDK 对齐与灰度顺序兜底。

---

## 4. 编解码源码：魔数、长度、粘包与半包

### 4.1 四个类

**结论**：编解码是**一条继承链 + 一层聚合**：`TelnetCodec` 提供文本兜底，`ExchangeCodec` 提供 16 字节头与请求/响应骨架，`DubboCodec` 提供 body 结构，`DubboCountCodec` 负责「一次读事件解出多帧」。

| 类 | 职责 | 关键方法 |
| --- | --- | --- |
| `TransportCodec` | 最朴素的「对象 ↔ 字节」 | `encode`/`decode` |
| `TelnetCodec` | 文本命令；**魔数不匹配时的兜底** | `decode` |
| `ExchangeCodec` | 16 字节头、魔数与长度校验、payload 校验 | `encodeRequest`、`encodeResponse`、`decode` |
| `DubboCodec` | body 字段顺序、`RpcInvocation`/`AppResponse` 转换 | `encodeRequestData`、`decodeBody` |
| `DubboCountCodec` | 循环解码直到 `NEED_MORE_INPUT`，多帧合成 `MultiMessage` | `decode` |

绑定关系：`AbstractEndpoint#getChannelCodec` 先看 `codec` 参数，没有就用**协议名**；`dubbo` 在 `META-INF/dubbo/internal/org.apache.dubbo.remoting.Codec2` 里指向 `DubboCountCodec`。**「协议名 = 编解码器名」是隐含约定**，自定义协议要同时提供两个扩展。

### 4.2 编码：先写 body，再回填长度

**结论**：两阶段写——`writerIndex` 先跳过 16 字节，序列化到 header 后面，算出长度再回填 header，省掉「先写临时数组再拷贝」。下面只保留主路径（节选，省略心跳分支与 `bos.flush()`/`close()`）。

```java
int savedWriteIndex = buffer.writerIndex();
buffer.writerIndex(savedWriteIndex + HEADER_LENGTH);            // 预留 16 字节
ChannelBufferOutputStream bos = new ChannelBufferOutputStream(buffer);
ObjectOutput out = serialization.serialize(channel.getUrl(), bos);
encodeRequestData(channel, out, req.getData(), req.getVersion());
out.flushBuffer();
if (out instanceof Cleanable) ((Cleanable) out).cleanup();      // Fastjson2 等需清理 ThreadLocal

int len = bos.writtenBytes();
checkPayload(channel, req.getPayload(), len);                   // 超限直接抛
Bytes.int2bytes(len, header, 12);                                // 回填长度
buffer.writerIndex(savedWriteIndex);
buffer.writeBytes(header);
buffer.writerIndex(savedWriteIndex + HEADER_LENGTH + len);
```

1. **`Cleanable`**：部分序列化器（Fastjson2）用 ThreadLocal 缓冲，必须 `cleanup()`，否则池化线程会带着上一请求的引用，造成泄漏——这是序列化器必须实现的隐性契约。
2. **`checkPayload` 在写头之前**：超限时整个 buffer 被丢弃，不会发出「头说 8MB、body 只写一半」的坏帧。
3. **`encodeResponse` 有兜底**：编码失败时清空 buffer 并回一个 `BAD_RESPONSE`/`SERIALIZATION_ERROR` 响应，避免消费端干等超时（源码注释引用 [issue #7021](https://github.com/apache/dubbo/issues/7021)）。

### 4.3 解码：魔数 → 长度 → 半包 → body

解码的判断顺序是固定的，任何一步不满足就返回 `NEED_MORE_INPUT`（半包），等下一批字节：

1. **魔数不对**：向后搜索下一个 `0xdabb` 并回退 `readerIndex`；找不到则整段交给 `TelnetCodec`（`super.decode`）；
2. `readable < HEADER_LENGTH` → 半包；
3. `len = Bytes.bytes2int(header, 12)`；若是**响应**且 `len > payload`，`finishRespWhenOverPayload` 直接构造错误响应返回；
4. `readable < len + HEADER_LENGTH` → 半包；
5. `decodeBody(channel, new ChannelBufferInputStream(buffer, len), header)` 按序列化 ID 解 body。

```mermaid
flowchart TD
    A["一次 read：可读 N 字节"] --> B{"前两字节 == 0xdabb?"}
    B -- 否 --> C["向后搜索魔法数<br/>找不到则按 telnet 文本处理"]
    B -- 是 --> D{"N >= 16?"}
    D -- 否 --> E["NEED_MORE_INPUT<br/>回退 readerIndex"]
    D -- 是 --> F["len = header[12..15]"]
    F --> G{"响应且 len > payload?"}
    G -- 是 --> H["直接构造 CLIENT_ERROR 响应"]
    G -- 否 --> I{"N >= 16 + len?"}
    I -- 否 --> E
    I -- 是 --> J["decodeBody：按序列化 ID 解 body"]
    J --> K["Request / Response"]
```

**为什么不用 `LengthFieldBasedFrameDecoder`？**（按实现推断）长度字段不在帧首而在第 12 字节，且魔数不匹配时还要兼容 telnet。`NettyCodecAdapter.InternalDecoder` 自己持有累积缓冲，循环调用 `DubboCountCodec#decode`，直到 `NEED_MORE_INPUT` 才回退 `readerIndex`。**代价是帧边界逻辑要自己保证正确**：任何一次「`readerIndex` 前进但没产出消息」都会触发 `IOException("Decode without read data.")` 保护。

### 4.4 粘包与半包：Dubbo 的具体解法

**结论**：`DubboCountCodec` 用「保存 `readerIndex` → 循环解 → 遇半包回退」把一次读事件里的多个完整帧全部解出来。**粘包在 Dubbo 里是常态，不是错误。**

```java
int save = buffer.readerIndex();
MultiMessage result = MultiMessage.create();
do {
    Object obj = codec.decode(channel, buffer);
    if (Codec2.DecodeResult.NEED_MORE_INPUT == obj) {
        buffer.readerIndex(save);        // 半包：回退到本帧起点
        break;
    }
    result.addMessage(obj);
    save = buffer.readerIndex();         // 下一帧起点
} while (true);
return result.isEmpty() ? Codec2.DecodeResult.NEED_MORE_INPUT
        : (result.size() == 1 ? result.get(0) : result);
```

| 场景 | 处理位置 | 处理 |
| --- | --- | --- |
| 一个 TCP 段里 3 个完整帧 | `DubboCountCodec#decode` | 解出 3 个对象，包成 `MultiMessage` |
| 一帧拆成两次读 | `ExchangeCodec#decode` 长度判断 | 返回 `NEED_MORE_INPUT`，回退等下一批 |
| 头都没读满 16 字节 | `readable < HEADER_LENGTH` | 同上 |
| 多帧交给下游 | `MultiMessageHandler#received` | **拆开逐个 `handler.received`**，各自进池 |

**关键细节**：`MultiMessage` 在 `HeartbeatHandler` 和 Dispatcher **之前**被拆开，所以三个粘在一起的请求会变成三个独立任务，而不是「一个任务串行处理三个」。这决定了粘包不会造成请求间相互阻塞。

**边界**：半包会持有已读字节直到下一批到达；「头声明 8MB、实际只发 1KB」会让服务端一直等、内存被占住——这是慢速攻击的一个面，靠连接数限制与读空闲超时兜底。

### 4.5 解码失败与非法魔数

| 情况 | 处理 | 对端看到 |
| --- | --- | --- |
| 请求/响应 body 反序列化失败 | `decodeBody` 捕获，`Request#setBroken(true)` 或 `Response` 置 `CLIENT_ERROR` | `BAD_REQUEST(40)` / `RemotingException` |
| 魔数不匹配 | 向后找 `0xdabb`；找不到整段交给 `TelnetCodec` | 服务端按 telnet 文本解析；客户端收到字符串打 `Dubbo client can not supported string message` |
| 长度非法（超大） | 响应立刻回错；请求等 body 收完再判 | 见 4.6 |
| 编码失败 | 清空 buffer，回 `BAD_RESPONSE`/`SERIALIZATION_ERROR` | 快速失败，不必等超时 |

**连错端口为什么表现为「超时」？** 非法魔数不产生「拒绝」语义，而是被当 telnet 文本。客户端把 dubbo 二进制发给 HTTP 端口，对方解析失败直接断连；把 HTTP 请求发给 dubbo 端口，服务端当 telnet 命令等到换行才处理，返回的文本又不是合法帧，客户端只能等到超时。**看到「连接建立成功但请求一直超时」，先怀疑端口/协议不匹配。**

### 4.6 payload 上限：默认 8MB，两端各自判定

| 位置 | 判定 | 超限后果 |
| --- | --- | --- |
| 消费端编码 | `AbstractCodec#checkPayload` | 请求发不出去，本地抛 `ExceedPayloadLimitException` |
| 服务端解码响应 | `finishRespWhenOverPayload` | 直接构造 `CLIENT_ERROR` 响应，不等 body 收完 |
| 服务端解码请求 | `DecodeableRpcInvocation#checkPayload`（仅当 provider 元数据带 `payload`） | 标记 broken，回 `BAD_REQUEST` |
| 服务端编码响应 | `encodeResponse` 的 catch | 回 `SERIALIZATION_ERROR(25)` |

`payload` 默认 8MB，是**单帧 body** 上限，不是连接总量。调整用 `dubbo.protocol.payload`，**两端都要放行**。放大上限等于允许更大的单请求占用内存：8MB × 200 并发 = 1.6GB 瞬时缓冲风险。更合理的是**按接口拆服务**：大报文接口单独端口，配更大的 payload 与独立线程池；大报文还会加剧单连接 HOL，两件事要一起考虑。

### 4.7 解码放在哪个线程

**结论**：`decode.in.io.thread`（默认 `false`）决定请求 body 的反序列化在 IO 线程还是业务线程；默认在业务线程。

**坑**：公开常量 `Constants.DECODE_IN_IO_THREAD_KEY = "decode.in.io"` 并未被 `DubboCodec` 使用，实际读取的是私有常量 `"decode.in.io.thread"`；按 `decode.in.io` 配置不会生效。

| 选择 | 收益 | 代价 |
| --- | --- | --- |
| 业务线程解码（默认） | IO 线程只搬字节，不被大对象反序列化卡住 | 每请求多一次延迟解码调度 |
| IO 线程解码（`true`） | 进池前已就绪，失败更早发现 | 大 body 会阻塞该 event loop 上的**所有连接** |

**机制**：`false` 时 `decodeBody` 只构造 `DecodeableRpcInvocation`（持字节流不反序列化），`DecodeHandler#received` 在业务线程调 `decode()`；`true` 时 `decodeBody` 内直接 `inv.decode()`。**特例**：隔离模式下 `DubboCodec#isDecodeDataInIoThread` 强制在 IO 线程解码并打日志忽略参数——选哪个服务的线程池必须先解出 `serviceKey`，这是隔离模式换来的代价（见 8.8）。

---

## 5. 事件、心跳与重连

### 5.1 四类帧

| 类型 | flag 特征 | body | 要响应 | 用途 |
| --- | --- | --- | --- | --- |
| 普通请求 | `REQUEST=1, TWOWAY=1` | `RpcInvocation` | 是 | 正常 RPC |
| 单向请求 | `REQUEST=1, TWOWAY=0` | 同上 | 否 | `return=true` |
| 响应 | `REQUEST=0` | 结果标记 + 数据 | — | 回写结果 |
| 事件 | `EVENT=1` | 心跳 `null`；只读 `"R"`/`"W"` | 心跳双向 | 保活、优雅下线 |

### 5.2 心跳：60s 发一次，180s 判死

| 参数 | 默认 | 含义 |
| --- | --- | --- |
| `heartbeat` | 60000ms | 心跳间隔；也是客户端 `IdleStateHandler` 的 readerIdle |
| `heartbeat.timeout` | `heartbeat × 3` = 180000ms | 读空闲上限；**必须 ≥ 2×heartbeat**，否则启动抛异常 |
| `close.timeout` | 默认 = idleTimeout | 服务端 `IdleStateHandler(0,0,closeTimeout)` 全空闲关闭；同样要求 ≥ 2×heartbeat |
| 检查粒度 | `heartbeat/3` = 20s | 时间轮多久检查一次该不该发心跳/关连接 |
| 重连粒度 | `max(60s, idleTimeout/3)` = 60s | 重连检测最小间隔 |

**机制**：`HeartbeatTimerTask` 每 20s 检查「距上次读或写是否超过 `heartbeat`」，超过就发 `Request(setEvent(HEARTBEAT_EVENT), twoWay=true)`，body 是该序列化器的 null 编码（hessian2 下 1 个字节）。`HeartbeatHandler#received` 更新读时间戳；心跳请求直接回 `HeartBeatResponse`（同 id、`EVENT`），**不进入业务线程池**；心跳响应直接吞掉。

**边界**：

- 心跳只证明「TCP 还能收发字节」，**不证明业务线程池有空位**；池满时心跳照常回，所以「心跳正常但调用全超时」是线程池问题的典型特征。
- 心跳间隔必须小于链路上最短空闲超时（NAT、云负载均衡、防火墙常见分钟级），否则连接被静默回收，表现为「每隔一段时间第一次调用超时，之后恢复」。

### 5.3 READONLY 事件与优雅下线

**结论**：服务端准备下线时向所有连接发 `READONLY("R")`，消费端把 channel 标记为只读，`DubboInvoker#isAvailable()` 返回 `false`，Cluster 不再把新请求路由到这台机器。

**链路**：`DubboGracefulShutdown#readonly` 遍历所有 Server 逐连接发事件 → `HeaderExchangeHandler#handlerEvent` 设 `channel.readonly=true` → `DubboInvoker#isAvailable` 检查「至少一条已连接且非只读」→ 恢复时发 `"W"` 清除。

**边界**：`READONLY` 只影响**新调用路由**，**不中断在途请求**，在途请求仍会处理完并回写。所以优雅下线 = readonly → 等在途排空（`shutdown.timeout`）→ 关连接；**只做「关端口」会让在途请求以 `CHANNEL_INACTIVE` 失败**，这是发布期报错的常见来源。

### 5.4 重连：60s 一次，没有抖动

`ReconnectTimerTask` 每 60s 检查：连接断了就 `reconnect()`（`disconnect + connect`，加锁串行）；读空闲超过 `idleTimeout` 也重连。

**代价：重连风暴**。所有消费端都在「发现断链后的 60s 内」重连，**没有随机抖动**；provider 重启后，几千个 consumer 在同一分钟集中建连，把 accept 队列、TLS 握手、注册中心推送一起打满，表现为「刚起来又被打挂」。

**缓解**：分批重启 provider、先摘流量再关进程；控制单实例连接数；调大 accept backlog / 建连限流。缩短 `heartbeat` 能让死连接更早被发现，但要评估心跳流量——**更快发现 ≠ 更快恢复**。

### 5.5 心跳与超时的区别

| 维度 | 心跳 | 调用超时 |
| --- | --- | --- |
| 目的 | 探测连接是否活着 | 限制一次调用等多久 |
| 触发 | 两端定时器 + 空闲检测 | 消费端 `DefaultFuture` 时间轮 |
| 判定 | 最后读写时间 | 登记时间 + `timeout` |
| 后果 | 关闭/重建连接 | 抛 `TimeoutException`，请求可能仍在执行 |
| 进业务池 | 否 | 是 |

**一句话**：心跳管「管道」，超时管「这一次调用」。心跳正常但调用超时，问题在业务/线程池；心跳异常，问题在连接/网络。

---

## 6. Exchange 层：请求 ID、Future 与超时

### 6.1 把单向字节流变成一问一答

Transport 只会 `send` 字节；Exchange 在其上加了三样——**请求 ID、Future 映射、超时调度**。

| 对象 | 职责 | 关键方法 |
| --- | --- | --- |
| `Request` | id、twoWay、event、data | `getId`、`isTwoWay`、`isHeartbeat` |
| `Response` | 同 id、status、result/errorMessage | `getStatus`、`getResult` |
| `HeaderExchangeChannel` | 发送并登记 Future | `request` |
| `HeaderExchangeHandler` | 服务端处理请求、客户端分发响应 | `handleRequest`、`handleResponse` |
| `DefaultFuture` | id → Future 映射、超时、完成 | `newFuture`、`received`、`doReceived` |

### 6.2 请求 ID：全局自增，允许为负

```java
private static final AtomicLong INVOKE_ID;
static {
    long startID = ThreadLocalRandom.current().nextLong();
    INVOKE_ID = new AtomicLong(startID);
}
private static long newId() { return INVOKE_ID.getAndIncrement(); }   // 溢出为负也能用
```

**为什么必须 JVM 内唯一？** `DefaultFuture.FUTURES` 是**静态 Map**，key 只有 id、不含 channel；两个连接撞 id 会互相覆盖，响应就配错。id 只用于「本进程内的请求-响应配对」，不需要跨进程唯一或全局有序，所以不用 UUID/雪花。

**边界**：随机起点避免「重启后从 1 开始」与旧连接迟到响应撞号；但**没有持久化**，跨进程重启的极小概率撞号由「旧连接已断开、FUTURES 已清空」兜底。

### 6.3 DefaultFuture：映射、时间轮、两种超时

| 步骤 | 源码 | 说明 |
| --- | --- | --- |
| 登记 | 构造器 `FUTURES.put(id, this)`、`CHANNELS.put(id, channel)` | 必须在 `send` **之前**，否则响应可能先到 |
| 超时调度 | `TIME_OUT_TIMER.newTimeout(task, timeout)` | 每请求一个时间轮任务，`HashedWheelTimer` 30ms 一格 |
| 收到响应 | `received` → `FUTURES.remove(id)` → `doReceived` | 先移除再完成，天然幂等 |
| 超时 | `TimeoutCheckTask#run` → `notifyTimeout` | `isSent() ? SERVER_TIMEOUT : CLIENT_TIMEOUT` |
| 完成 | `doReceived` 按 status 分流 | 20 完成；30/31 抛 `TimeoutException`；25 抛 `SerializationException`；其余 `RemotingException` |

**关键结论**：两种超时的区分依据是**请求有没有写出去**（`sent` 时间戳是否 > 0），不是「服务端有没有超时」：

- `CLIENT_TIMEOUT`：请求没发出去（发送阻塞、连接不可写），信息是 `Sending request timeout in client-side`；
- `SERVER_TIMEOUT`：已发出但没等到响应，信息是 `Waiting server-side response timeout`，并给出 `client elapsed` 与 `server elapsed`。

**这两段耗时是排障关键**：`client elapsed` 大说明发送/连接有问题，`server elapsed` 大说明服务端慢或响应回不来。

**代价**：每请求一个 `Timeout` 对象 + 两个 Map entry，10 万并发 3s 超时就是 10 万个待触发任务；`FUTURES` 静态持有 `Request` 与参数对象，堆压力不小；时间轮单线程推进，完成回调里做重活会拖慢所有超时判定。

### 6.4 同步如何变成异步：ThreadlessExecutor

**结论**：同步调用**没有**「一个请求占一个线程等响应」；业务线程自己从队列取响应任务并反序列化。

```java
// AbstractInvoker#getCallbackExecutor
if (InvokeMode.SYNC == RpcUtils.getInvokeMode(getUrl(), inv)) {
    return new ThreadlessExecutor();     // 同步：无执行线程，只有队列
}

// AsyncRpcResult#get
while (!responseFuture.isDone() && !threadlessExecutor.isShutdown()) {
    threadlessExecutor.waitAndDrain(Long.MAX_VALUE);   // 业务线程自己取任务
}
```

响应到达时，`AllChannelHandler#received` 通过 `getPreferredExecutorService(response)` 找到该 future 的 `ThreadlessExecutor`，把 `ChannelEventRunnable` 入队；业务线程 `waitAndDrain` 取出，**在自己的线程里**完成反序列化与 `complete`。

**收益**：消费端不需要「线程数 = 并发数」，网关类几万并发不会被线程拖死。**代价**：反序列化计入业务线程耗时；异步/回调走共享池，两条路径的上下文行为不同。

### 6.5 断链与迟到响应

- **断链**：`HeaderExchangeHandler#disconnected` → `DefaultFuture#closeChannel(channel, shutdownTimeout)`：最多等 `shutdownTimeout`，仍未完成就构造 `CHANNEL_INACTIVE(35)`，让调用方立刻失败，而不是等到业务超时。进程被强杀或机器宕机时可能既没有 FIN 也没有 readonly，只能靠心跳（180s）或调用超时发现——**这就是必须配优雅停机的原因**。
- **迟到响应**：超时后 `FUTURES.remove(id)` 已删除 future；响应再到达时 `getRequestData` 找不到 future 抛 `IllegalArgumentException`，响应被置 `CLIENT_ERROR`，并打 WARN `The timeout response finally returned at ...`。**这条日志说明服务端其实处理完了，只是超过了客户端等待时间**，该查服务端为什么慢，而不是查网络。

---

## 7. 传输层与连接管理

### 7.1 Netty pipeline

传输层入口是 `Transporter` SPI（`@SPI("netty")`，3.x 的 `netty` 指向 Netty 4 的 `NettyTransporter`）：`bind`/`connect` 分别产出 `NettyServer`/`NettyClient`，再按下面的 pipeline 装 Handler。

```mermaid
flowchart LR
    S["SocketChannel"] --> DEC["decoder<br/>ByteToMessageDecoder<br/>→ DubboCountCodec"]
    DEC --> ENC["encoder<br/>MessageToByteEncoder<br/>→ DubboCodec"]
    ENC --> IDLE["IdleStateHandler<br/>client: readerIdle=heartbeat<br/>server: allIdle=closeTimeout"]
    IDLE --> H["NettyClientHandler / NettyServerHandler<br/>→ ChannelHandlers.wrap(...)"]
```

| Handler | 作用 | 边界 |
| --- | --- | --- |
| `decoder` | 累积字节、循环解帧 | 半包保留缓冲；超大帧占内存 |
| `encoder` | 对象 → `ByteBuf`；已是 `ByteBuf` 直接透传 | 编码在 IO 线程执行 |
| `IdleStateHandler` | 客户端读空闲触发心跳；服务端全空闲关连接 | 只产生事件，发送/关闭在 Dubbo Handler |
| `NettyClient/ServerHandler` | 连接/断开/读事件转成 Dubbo `Channel` 事件 | 读后 `fireChannelRead` 给 QoS |

TLS 开启时 pipeline 最前面插 `SslClientTlsHandler`/`SslServerTlsHandler`，握手在业务帧之前完成——**长连接复用的收益不只是省三次握手，还有省 TLS 握手**。

### 7.2 关键参数

| 参数 | 默认 | 说明 |
| --- | --- | --- |
| `iothreads` | `min(cpu+1, 32)` | Netty worker event loop 数；不是越大越好 |
| `TCP_NODELAY` | true（两端） | 关闭 Nagle，避免小包 40ms 延迟（原理见 TCP 篇） |
| `SO_KEEPALIVE` | true（客户端）；服务端 `keep.alive` 默认 false | TCP 层保活，周期远大于心跳，不能替代心跳 |
| `connect.timeout` | 3000ms | 实际取 `max(3000, connect.timeout)` |
| `allocator` | `PooledByteBufAllocator` | 池化缓冲，减少 GC |

**边界**：调大 `iothreads` 只缓解「同一 loop 多 channel 争抢」；瓶颈在业务处理时调大毫无作用，反而增加线程与内存。

### 7.3 连接共享：默认一条连接服务同一地址的所有服务

**结论**：默认 `connections=0` 走共享连接，以 `url.getAddress()`（`host:port`）为 key；`shareconnections` 默认 `"1"`，即每地址一条。

```java
int connections = url.getParameter(CONNECTIONS_KEY, 0);
if (connections == 0) {
    connections = Integer.parseInt(url.getParameter(SHARE_CONNECTIONS_KEY, DEFAULT_SHARE_CONNECTIONS));
    return getSharedClient(url, connections);          // key = url.getAddress()
}
return new ExclusiveClientsProvider(IntStream.range(0, connections)
        .mapToObj(i -> initClient(url)).collect(Collectors.toList()));
```

共享连接用 `ReferenceCountExchangeClient` 包一层：每次 `refer` 加计数，`destroy` 减计数，**减到 0 才真正关底层连接**；3.x 的 `SharedClientsProvider` 还做了延迟移除，避免频繁创建/销毁。

**边界**：共享粒度是**地址**不是服务，同地址所有服务共用 socket 缓冲，大报文服务会影响小报文服务（2.4）；无法按服务做连接级隔离，要隔离只能拆端口/拆应用。引用计数错一次就会「提前关连接」或「连接泄漏」，这是自定义 Protocol 最容易踩的坑。

### 7.4 懒连接与连接可用性

- **懒连接**：`lazy=true` 返回 `LazyConnectExchangeClient`，第一次真正发请求才建连；`send.reconnect` 默认 `false`，未连接且未开启时**快速失败**。代价是「启动期失败」推迟到「第一次调用」，`check=false` 时必须配监控。多连接的建连与轮询规则见 2.5。

连接可用性上，`isAvailable` 只看连接状态，**不看线程池/下游健康**；「连接正常但服务不可用」时 Cluster 仍会送流量，需要 `leastactive`/`shortestresponse` 或熔断兜底（见 [集群、路由与负载均衡](cluster-routing-and-load-balancing.md)）。断链时 `DefaultFuture#closeChannel` 会让在途请求立刻以 `CHANNEL_INACTIVE` 失败，不等业务超时。

---

## 8. 线程模型：IO 线程、业务线程与五种 Dispatcher

### 8.1 两条线程、五个动作

**结论**：Dubbo 把 channel 操作抽象成 `connected`/`disconnected`/`sent`/`received`/`caught` 五个动作，Dispatcher 决定哪些留在 IO 线程、哪些进业务池。

| | IO 线程（Netty EventLoop） | 业务线程（ThreadPool） |
| --- | --- | --- |
| 数量 | `min(cpu+1, 32)` | 200（`fixed`） |
| 职责 | 读字节、解帧、写字节、编码响应、心跳收发 | 反序列化请求体（默认）、Filter、Invoker、业务方法 |
| 不能做 | 阻塞调用、大对象反序列化（除非配置） | 长时间阻塞且不设超时 |

`all`（默认）下 `connected`/`disconnected`/`received`/`caught` 进池，`sent` 留 IO；**心跳例外**，由 `HeartbeatHandler` 在 IO 线程直接回。一个 event loop 服务多个 channel，只要一个 channel 阻塞了 loop，**这个 loop 上的所有连接**都停止读写——这是 `direct` 危险的原因。

### 8.2 服务端处理链

```java
// HeaderExchanger#bind
new DecodeHandler(new HeaderExchangeHandler(handler))
// ChannelHandlers#wrapInternal
new MultiMessageHandler(new HeartbeatHandler(dispatcher.dispatch(handler, url)))
```

```mermaid
flowchart TD
    N["NettyServerHandler#channelRead<br/>IO 线程"] --> MM["MultiMessageHandler<br/>拆多帧"]
    MM --> HB["HeartbeatHandler<br/>心跳直接回"]
    HB --> DP["AllChannelHandler<br/>Dispatcher"]
    DP -->|"execute(ChannelEventRunnable)"| POOL["业务线程池<br/>DubboServerHandler-ip:port-thread-N"]
    POOL --> DH["DecodeHandler → HeaderExchangeHandler<br/>→ DubboProtocol → Filter → Invoker"]
```

顺序不能换：`MultiMessageHandler` 先拆多帧，才能各自派发；`HeartbeatHandler` 在 Dispatcher **之前**，心跳才不占业务线程；`DecodeHandler` 在 Dispatcher **之内**，默认让 body 反序列化发生在业务线程。**推论：心跳正常不代表业务池健康**，这是区分「连接问题」与「线程池问题」的关键证据。

### 8.3 五种 Dispatcher

默认 `all`（`@SPI(AllDispatcher.NAME)`）。

| Dispatcher | `received` | `connected`/`disconnected` | `caught` | `sent` | 适用/代价 |
| --- | --- | --- | --- | --- | --- |
| `all`（默认） | 业务池 | 业务池 | 业务池 | IO | 通用；连接抖动会占业务线程 |
| `direct` | **IO 线程** | IO | IO | IO | 极快方法；**一个慢请求阻塞整个 event loop** |
| `message` | 业务池 | IO（透传） | IO | IO | 只有消息进池；连接事件仍留 IO |
| `execution` | 仅 `Request` 进池 | IO | IO | IO | 服务端推荐；消费端非同步响应可能在 IO 反序列化 |
| `connection` | 业务池 | **独立单线程池** | 业务池 | IO | 连接抖动频繁、`onconnect` 重 |

**边界**：`connection` 的连接线程池是 `ThreadPoolExecutor(1, 1, ..., LinkedBlockingQueue)`，队列默认 `Integer.MAX_VALUE`，超过告警阈值只**告警**不拒绝，极端情况会堆任务。

### 8.4 四种 ThreadPool

**默认 `fixed`、200 线程、队列 0（`SynchronousQueue`）、拒绝策略 `AbortPolicyWithReport`。队列 0 是刻意的**：宁可快速失败让上游重试别的实例，也不在本地排队把「拒绝」拖成「超时」。

| 类型 | core / max | keepAlive | 队列 | 行为 |
| --- | --- | --- | --- | --- |
| `fixed`（默认） | 200 / 200 | 0 | 0→`SynchronousQueue`；>0→`LinkedBlockingQueue(n)`；<0→`MemorySafeLinkedBlockingQueue` | 固定并发；队列 >0 时**先扩到 core 再排队** |
| `cached` | 0 / `Integer.MAX_VALUE` | 60s | 同上三态 | 来一个建一个，空闲回收；**线程数可能打爆** |
| `limited` | 0 / 200 | `Long.MAX_VALUE` | 同上三态 | 按需建、不回收；队列 >0 时**先排队、满了才扩** |
| `eager` | 0 / `Integer.MAX_VALUE` | 60s | `TaskQueue(n)` | **先建线程、核心满了才入队**；适合突发 |

**读源码的坑**：`CommonConstants.DEFAULT_THREADPOOL = "limited"` **不是实际默认值**，真正生效的是 `ThreadPool` 接口上的 `@SPI("fixed")`；本地 3.2.6 全仓 grep，该常量只出现在定义与 `com.alibaba.dubbo` 兼容类里。另外 `fixed` 与 `limited` 在 `queues=0` 时几乎一样，差别在 `queues>0`。

### 8.5 派发与拒绝

```java
ExecutorService executor = getPreferredExecutorService(message);
try {
    executor.execute(new ChannelEventRunnable(channel, handler, ChannelState.RECEIVED, message));
} catch (Throwable t) {
    if (message instanceof Request && t instanceof RejectedExecutionException) {
        sendFeedback(channel, (Request) message, t);   // 回 status=100
        return;
    }
    throw new ExecutionException(message, channel, getClass() + " error ...", t);
}
```

- **`getPreferredExecutorService` 优先用 future 自带的 executor**：`Response` 能找到 `DefaultFuture` 时用它的 `ThreadlessExecutor`（同步）或共享池，找不到（迟到响应）才回退共享池。
- **`sendFeedback`** 是池满时唯一主动的快速失败：回 `SERVER_THREADPOOL_EXHAUSTED_ERROR(100)`，消费端不必等到超时。它只对 `Request` 生效；拒绝发生在 `connected`/`caught` 时会抛给 Netty，可能顺带打断连接。
- **`ChannelEventRunnable#run` 保存/恢复 `InternalThreadLocalMap`**，防止 `RpcContext` 在线程复用时泄漏到下一请求。

### 8.6 解码线程

默认 `decode.in.io.thread=false`：`DubboCodec` 只构造 `DecodeableRpcInvocation`，由业务线程里的 `DecodeHandler` 调 `decode()`。IO 线程只有十几到三十几个、业务池 200，把反序列化放在 IO 线程等于用少数人干多数人的活。唯一例外是隔离模式：要先解出 `serviceKey` 才能选池，所以强制 IO 线程解码（见 8.8、4.7）。

### 8.7 消费端线程模型：ThreadlessExecutor

```mermaid
sequenceDiagram
    autonumber
    participant B as 业务线程
    participant F as HeaderExchangeChannel / DefaultFuture
    participant IO as Netty IO 线程
    participant P as Provider
    B->>F: request(Request, timeout, ThreadlessExecutor)
    F->>F: FUTURES.put(id) + 时间轮登记
    F->>IO: writeAndFlush(字节)
    IO->>P: TCP
    P-->>IO: Response 字节
    IO->>F: AllChannelHandler.received(Response)
    F-->>B: 放入 ThreadlessExecutor 队列（不切线程）
    B->>B: waitAndDrain：反序列化 + complete + recreate()
```

2.7.5 之前消费端有独立线程池处理响应；之后改成业务线程自己 `waitAndDrain`，省掉一个线程池、上下文天然同线程。**代价**：反序列化计入业务线程耗时；异步调用走共享池，与同步调用是两条不同的线程路径（`RpcContext` 丢失不是 bug）。

### 8.8 线程池隔离：`executor-management-mode`

| 模式 | 粒度 | 优点 | 代价 |
| --- | --- | --- | --- |
| `default`（官方文档默认） | 协议端口 | 线程数可控、实现简单 | 一个慢服务拖垮同端口所有服务 |
| `isolation` | 服务三元组 | 故障隔离、可按服务配 `Executor` | 服务数 × 200 线程上限；强制 IO 线程解码 |

**⚠️ 版本差异（按自己的依赖核验）**：官方文档与 3.2.0-beta.3 发布说明写「默认 `default`（共享池）」；但**本地 3.2.6 携程分支**的 `ApplicationConfig#checkDefault` 在 `executorManagementMode == null` 时置为 `isolation`。不确定时按「默认共享、隔离需显式开启」表述更稳。隔离的代价是线程总数与 GC 扫描随服务数上升。

### 8.9 2.7 与 3.x 的差异

| 维度 | 2.7.x | 3.x |
| --- | --- | --- |
| 传输 | Netty 4 为主，保留 netty3 | 主推 `netty4`；3.2.6 仍保留 `netty3` 兼容扩展名，新版是否保留按实际发行版确认 |
| 消费端回调 | 2.7.5 前独立线程池；之后 `ThreadlessExecutor` | `ThreadlessExecutor`（同步）/ 共享池（异步） |
| 线程池隔离 | 无，按端口共享 | 3.2 引入 `executor-management-mode` + `ExecutorSupport` |
| 生命周期 | `ExecutorRepository` 大量静态单例 | ScopeModel 化，executor 挂在 Application/Module 上 |

### 8.10 配置与选型

```yaml
dubbo:
  application:
    name: order-provider
    # executor-management-mode: default   # 默认值按发行版核验（见 8.8）
  protocol:
    name: dubbo
    port: 20880
    dispatcher: all          # all / direct / message / execution / connection
    threadpool: fixed        # fixed / cached / limited / eager
    threads: 200
    queues: 0                # 0 = SynchronousQueue，满了立即拒绝
    iothreads: 16            # 默认 min(cpu+1, 32)
    payload: 8388608
    heartbeat: 60000
```

等价 API：`ProtocolConfig#setDispatcher/setThreadpool/setThreads/setQueues/setIothreads/setPayload/setHeartbeat`（3.2.6 核对字段存在）。选型上，通用业务用默认 `all + fixed`；方法极快且确定不阻塞才用 `direct`；服务端回调多可换 `execution`；连接抖动频繁用 `connection`；服务重要性差异大则开 isolation 按服务配池。

---

## 9. 线程池打满：现象、定位与治理

### 9.1 四个现象，四种误判

| 现象 | 真实原因 | 常见误判 |
| --- | --- | --- |
| 日志刷 `Thread pool is EXHAUSTED!` | active 到 max，队列 0 无法缓冲 | 「网络抖动」 |
| 消费端异常含 `thread pool is exhausted`（status 100） | 服务端 `sendFeedback` 快速失败 | 「服务端挂了」——进程活着，只是没线程 |
| RT 全面升高、心跳正常 | 线程被慢下游占满；心跳走 IO 不受影响 | 「连接有问题」 |
| CPU 不高但 QPS 上不去 | 线程都在等（DB/锁/下游） | 「加 CPU」 |

**一个能算的数**：200 线程、RT 50ms，上限 `200 / 0.05 = 4000 QPS`；RT 涨到 200ms 只剩 `1000 QPS`。**先算「线程数 ÷ RT」，再决定扩线程还是降 RT。**

### 9.2 定位

1. **日志**：`Thread pool is EXHAUSTED!` 后带 `Pool Size / active / core / max / largest / Task(completed)`，一眼看出是线程不够还是任务堆积。
2. **dump 文件**：`AbortPolicyWithReport` 默认开 JStack dump（`dump.enable=true`），写到 `dump.directory`（默认用户主目录）下的 `Dubbo_JStack.log.<时间>`，**最多 10 分钟一次**——池满瞬间的现场比事后 jstack 更有价值。
3. **jstack**：服务端线程名 `DubboServerHandler-<ip>:<port>-thread-<n>`，统计多少线程停在业务方法、DB、锁上。
4. **指标与区分**：`requests.processing.total` 持续高位、`requests.timeout.total` 上升，配合 RT 分位；池满一定 `active ≈ max`，active 不高但 RT 高则去看 GC/下游/网络。QoS 没有线程池视图，只能靠 dump 与 jstack。

### 9.3 治理

| 手段 | 作用 | 代价 |
| --- | --- | --- |
| 隔离（isolation/拆端口/拆应用） | 把故障限制在一个服务 | 线程总数上升；强制 IO 解码 |
| 限流（服务端 `executes`、Sentinel、3.3.6 方法级 TPS） | 压到容量以内 | 限流值要靠压测 |
| 异步化（返回 `CompletableFuture`） | 减少「等下游」占用的线程 | 编程模型复杂、上下文要自己传 |
| 扩线程 | 提高并发上限 | 只是把压力传给下游；线程栈占内存 |
| 收敛超时 | 减少「白干」的请求 | 太短会误判慢请求 |
| 保持 `queues=0` | 快速失败 + 上游重试 | 需要上游有多实例 |

**边界**：扩容是最后手段。线程池打满通常是**下游变慢的症状**，扩线程等于给下游加压，容易把「一个服务慢」升级成「全链路雪崩」。先限流 + 隔离保住核心链路，再查下游。队列则应保持 `queues=0`：设大队列只是把「拒绝」换成「排队超时」——消费端 `timeout` 先触发，表现为「大量超时但服务端日志显示处理成功」，这是最难排查的一类故障。

---

## 10. 边界与代价清单

| # | 现象 | 根因 | 处置 |
| --- | --- | --- | --- |
| 1 | p99 周期性多出 40ms/200ms | Nagle + 延迟 ACK、GC、锁 | 两端已默认 `TCP_NODELAY`；查 GC/锁 |
| 2 | 大响应期间小请求抖动 | 单连接字节层 HOL | 拆报文/压缩；必要时 `connections=2~4` |
| 3 | 心跳正常但调用全超时 | 业务线程池打满 | 限流、隔离、降 RT（第 9 章） |
| 4 | 发布期大量 `CHANNEL_INACTIVE` / 重启后又被击穿 | 未优雅下线；重连风暴（60s 内集中建连、无抖动） | readonly→排空→关连接；分批发布、连接限流、调大 backlog |
| 5 | 连接成功但请求一直超时 | 端口/协议不匹配（魔数不匹配走 telnet） | 核对端口、`protocol`、`codec` |
| 6 | `ExceedPayloadLimitException` | 单帧超 8MB | 拆服务、两端调 `payload`、分页 |
| 7 | 跨语言/网关接不进来 | 私有二进制帧 | 用 Triple |
| 8 | fd 耗尽 | `connections × consumer 实例数` | 共享连接、减少实例、调 ulimit |
| 9 | IO 线程 CPU 高、连接整体卡 | `direct` 或 `decode.in.io.thread=true` + 大 body | 改回 `all` + 业务线程解码 |

---

## 11. 高频追问集

**Q1：报文头多少字节？每段是什么？**
16 字节：`0~1` 魔数 `0xdabb`；`2` flag（bit7 请求/响应、bit6 two-way、bit5 事件、低 5 位序列化 ID）；`3` status（仅响应）；`4~11` 8 字节 request id；`12~15` 4 字节 body 长度（不含头）。

**Q2：request id 有什么用？为什么要求 JVM 内唯一？**
把响应配回请求（`FUTURES` 以 id 为 key），支持乱序、超时定位、心跳复用。`FUTURES` 是静态 Map 且 key 不含 channel，同 JVM 两个连接撞 id 会互相覆盖，所以用全局 `AtomicLong`；随机起点 + 允许溢出为负，避免重启后与迟到响应撞号。

**Q3：粘包/半包怎么解？**
三层：`ExchangeCodec` 读头拿长度，不足 `16+len` 返回 `NEED_MORE_INPUT`；`DubboCountCodec` 保存 `readerIndex` 循环解帧、半包回退、多帧包成 `MultiMessage`；`MultiMessageHandler` 在 Dispatcher 前拆开，各自进池。

**Q4：为什么默认单连接？何时多连接？**
NIO 让一条连接承载大量 in-flight 请求，并发上限由服务端线程池决定，加连接不提高并发。只有单连接字节层吞吐成为瓶颈（大报文、写缓冲打满）才用 `connections=N`，且按调用轮询、每条仍多路复用。

**Q5：五种 Dispatcher 怎么选？**
`all` 通用但连接事件占线程；`direct` 全在 IO，只适合确定不阻塞的极快方法；`execution` 只有 `Request` 进池，服务端推荐，消费端注意非同步响应在 IO 反序列化；`message` 只有 `received` 进池；`connection` 连接事件单独线程池。

**Q6：心跳和调用超时的区别？**
心跳管连接存活（60s 一次、180s 判死），走 IO 线程不进业务池；超时管一次调用等多久（`timeout`），由 `DefaultFuture` 时间轮判定。心跳正常但调用超时 → 查线程池/业务；心跳异常 → 查连接/网络。

**Q7：超过 8MB 会怎样？**
消费端编码 `checkPayload` 抛异常，请求发不出去；服务端收到超限响应直接回 `CLIENT_ERROR`；超限请求要等 body 收完才在 `DecodeableRpcInvocation#checkPayload` 判定；响应编码超限回 `SERIALIZATION_ERROR(25)`。两端都要放行 `payload`。

**Q8：为什么请求体默认在业务线程解码？**
IO 线程只有 `min(cpu+1,32)` 个、业务池 200 个，CPU 密集的反序列化放 IO 会阻塞同一 event loop 上所有连接。代价是解码失败发生在业务线程，但 `HeaderExchangeHandler` 仍能转成 `BAD_REQUEST`；isolation 模式因选池需要 `serviceKey` 而强制 IO 解码。

**Q9：线程池打满怎么定位、怎么治理？**
看 `Thread pool is EXHAUSTED!` 的池参数、`Dubbo_JStack.log.<时间>`、jstack 过滤 `DubboServerHandler-`、`requests.processing` 与 RT 分位，确认 `active ≈ max`。治理顺序：限流止血 → 隔离 → 降下游 RT → 最后扩线程；队列保持 0，让失败快速而明确。

**Q10：dubbo 协议为什么不适合跨语言？**
私有二进制帧 + JVM 描述符 + 默认 Hessian2，没有公开 IDL 与代码生成；头里没有协议版本位，扩展只能塞 body/attachments。跨语言用 Triple（HTTP/2 + Protobuf）。

---

## 12. 参考资料

**官方文档**

- [消费端/提供端线程模型](https://cn.dubbo.apache.org/zh-cn/overview/mannual/java-sdk/tasks/framework/threading-model/)：五种 Dispatcher、`ThreadlessExecutor`、隔离默认值；[线程池隔离](https://cn.dubbo.apache.org/zh-cn/overview/mannual/java-sdk/advanced-features-and-usage/service/isolation-executor/)：`executor-management-mode`、`ServiceConfig#setExecutor`
- [配置项参考](https://dubbo.apache.org/en/overview/mannual/java-sdk/reference-manual/config/properties/)：`payload`、`queues`、`iothreads`、`dispatcher` 默认值；[Dubbo 3.3 源码](https://github.com/apache/dubbo/tree/3.3)、[3.3.7 发布说明](https://github.com/apache/dubbo/releases/tag/3.3.7)

**源码锚点**（除注明外按 3.2.6 逐行核对；3.3 只核对了 `ExchangeCodec` 与 `CommonConstants`）

- 编解码：`ExchangeCodec#encodeRequest`/`#decode`、`DubboCodec#encodeRequestData`/`#decodeBody`、`DubboCountCodec#decode`、`NettyCodecAdapter`
- 心跳与交换：`HeaderExchangeHandler#handleRequest`、`HeartbeatHandler#received`、`HeartbeatTimerTask#doTask`、`ReconnectTimerTask#doTask`、`DefaultFuture#newFuture`/`#closeChannel`、`AsyncRpcResult#get`
- 连接与线程：`DubboProtocol#getClients`/`#initClient`、`ReferenceCountExchangeClient`、`NettyServer`/`NettyClient`、`ChannelHandlers#wrapInternal`、`AllChannelHandler#received`、`WrappedChannelHandler#sendFeedback`、`ChannelEventRunnable#run`、四种 `ThreadPool#getExecutor`、`AbortPolicyWithReport#rejectedExecution`

**未核验项**

- 3.3 与 3.2.6 的 `DubboCodec`、`DubboProtocol`、各 Dispatcher 是否逐行一致。
- `executor-management-mode` 默认值有**分支差异**（官方 `default` vs 本地携程分支 `isolation`），以实际依赖为准；Netty 3 去留、`enable-threadpool` 指标开关、Triple 默认端口均按文档口径，未逐行核对。

**兄弟专题**：[架构分层与核心对象模型](architecture-and-core-model.md)、[SPI 与扩展机制](spi-and-extension.md)、[服务暴露与引用](service-export-and-reference.md)、[序列化与编解码](serialization-and-codec.md)、[Triple 与跨语言](triple-and-cross-language.md)、[注册中心与服务发现](registry-and-service-discovery.md)、[集群、路由与负载均衡](cluster-routing-and-load-balancing.md)、[治理与可靠性](governance-and-reliability.md)、[可观测性与运维调优](observability-ops-and-tuning.md)、[生态演进与选型](ecosystem-evolution-and-selection.md)

---

## 附：一页速记

1. **头 16 字节**：`0xdabb` + flag（请求 0x80 / 双向 0x40 / 事件 0x20 / 序列化 ID 低 5 位）+ status（仅响应）+ 8 字节 id + 4 字节 body 长度。
2. **body 顺序**：`"2.0.2"`（协议版本）→ path → service version → method → 参数描述符 → 参数 → attachments；`group` 只在 attachments。
3. **响应体首字节**：0/1/2 = 异常/值/null，3/4/5 = 带 attachments（协议版本在 `[2.0.2, 2.0.99]`）；**五种 Dispatcher**：all / direct / message / execution / connection。
4. **粘包三层**：`ExchangeCodec` 判长度 → `DubboCountCodec` 循环解帧（半包回退）→ `MultiMessageHandler` 拆多帧各自进池。
5. **默认值**：`connections=0` 共享、`shareconnections=1`、`payload=8MB`、`heartbeat=60s`、`idleTimeout=180s`、`iothreads=min(cpu+1,32)`、`threadpool=fixed`、`threads=200`、`queues=0`、`dispatcher=all`、`decode.in.io.thread=false`。
6. **默认线程池不是 `limited`**：`DEFAULT_THREADPOOL` 是遗留常量，真正生效的是 `@SPI("fixed")`。
7. **消费端同步调用没有线程池**：`ThreadlessExecutor` 入队，业务线程 `waitAndDrain` 自己反序列化并完成 Future。
8. **两种超时**：`CLIENT_TIMEOUT` = 请求没发出去；`SERVER_TIMEOUT` = 已发出没等到响应，日志给 client/server elapsed。
9. **心跳不进业务池**：`HeartbeatHandler` 在 Dispatcher 之前，所以「心跳正常但调用超时」= 线程池问题。
10. **池满两个信号**：`Thread pool is EXHAUSTED!` 日志（dump 到 `Dubbo_JStack.log.<时间>`）与 status 100 快速失败；治理顺序是限流 → 隔离 → 降 RT → 扩线程。
11. **边界**：单连接有字节层 HOL、私有帧不跨语言、8MB 上限、无头版本位；要跨语言/网关/流式就换 Triple。

> 一句话：**Dubbo 用「16 字节头 + 请求 id」把一条 TCP 字节流变成了可并发、可配对、可超时的调用通道；剩下的所有复杂度——粘包、心跳、重连、线程池——都是在为「连接是共享的、线程是有限的」这两个事实付账。**

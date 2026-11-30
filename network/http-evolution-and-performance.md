# HTTP 版本演进与性能：从 1.1 到 HTTP/3

> 一句话概括：HTTP/2 用「二进制分帧 + 多路复用」拆掉了 HTTP/1.1 的应用层队头阻塞，却把命运继续绑在一条有序的 TCP 字节流上；HTTP/3 把可靠传输搬进用户态 QUIC，让每条流独立重传，才真正拆掉传输层队头阻塞——代价是 CPU、UDP 可达性与调试复杂度。

预计阅读时间：大约 65 分钟

所属主题：[计算机网络常见面试题总结](summary.md)

本文以 RFC 9112（HTTP/1.1）、RFC 9113（HTTP/2）、RFC 9114（HTTP/3）、RFC 9000/9002（QUIC 传输与丢包检测）为规范基线，并参考 RFC 7541（HPACK）、RFC 9204（QPACK）、RFC 9218（可扩展优先级）、RFC 7838（Alt-Svc）。浏览器、CDN 与服务器实现的支持现状以 2026 年 11 月为基线；命令输出实测于 2026-11-30 的 Darwin 25.3.0 arm64 环境，curl 8.7.1、OpenSSL 3.6.2，cf-ray 显示边缘节点为 SIN。

---

## 0. 阅读路线

| 读者 | 建议阅读 | 关注点 |
| --- | --- | --- |
| 初级 | 1、2.1~2.2、3.1~3.3、8 | 每个版本解决什么问题，能画出一次 h2 请求的帧流程 |
| 中级 | 2.3~2.5、3.4~3.9、4.1~4.6、5 | 分帧、多路复用、HPACK、QUIC 流与 0-RTT 的机制和代价 |
| 高级 | 3.5~3.9、4.3~4.8、6.4、7.2~7.3 | 两类队头阻塞的边界、连接合并、丢包放大、线上排查 |
| 选型/架构 | 1.2、5.6、6.3、7 全部 | 什么时候不值得上 h2/h3，如何灰度和回退 |

目录：

1. 版本全景：一条主线
2. HTTP/1.0 与 1.1：连接模型的得与失
3. HTTP/2：二进制分帧与多路复用
4. HTTP/3 与 QUIC：把可靠传输搬进用户态
5. 性能优化：从「省 RTT」到「别做错」
6. 部署与运维
7. 边界与选型
8. 高频追问集
9. 参考资料
10. 附：一页速记

---

## 1. 版本全景：一条主线

### 1.1 时间线与解决的问题

| 版本 | 时间 | 规范 | 关键变化 | 主要解决 |
| --- | --- | --- | --- | --- |
| HTTP/0.9 | 1991 | 无正式 RFC | 只有 `GET`，响应只有 HTML，连接关闭即结束 | 让文档能被取到 |
| HTTP/1.0 | 1996 | RFC 1945 | 请求/响应头、状态码、`Content-Type` | 元数据与内容类型 |
| HTTP/1.1 | 1997/1999，2022 重编 | RFC 9112 | 持久连接、`Host`、分块传输、缓存、Range | 连接复用与虚拟主机 |
| HTTP/2 | 2015，2022 重编 | RFC 9113 | 二进制分帧、多路复用、HPACK、服务端推送 | 应用层队头阻塞 |
| HTTP/3 | 2022 | RFC 9114 | HTTP 语义跑在 QUIC 上、QPACK | 传输层队头阻塞 |

三个里程碑各自只解决一层问题：

- **HTTP/1.1** 让连接可以复用，但同一连接上请求仍然串行，且响应必须按序返回。
- **HTTP/2** 在一条 TCP 连接里切出很多条流，请求可以交错，但所有流最终仍要落进同一条有序字节流。
- **HTTP/3** 把「可靠、有序」的粒度从连接缩小到流，某个流丢包只阻塞它自己。

RFC 9110 把 HTTP 语义单独抽出来：方法、状态码、头字段、缓存、内容协商跨版本不变，变的只是编码——1.1 是文本报文，h2 是二进制帧，h3 是 QUIC 流上的帧。升级版本不改变 REST 设计与缓存策略，只改变并发模型、握手成本和故障模式。缓存细节见 [HTTP 语义、缓存与 Cookie](http-semantics-caching-and-cookies.md)，TLS 细节见 [HTTPS 与 TLS](https-and-tls.md)。

### 1.2 两类队头阻塞

这是全篇的主线，值得先把定义钉死。

| 名称 | 发生在哪 | 触发条件 | 谁能解决 |
| --- | --- | --- | --- |
| 应用层队头阻塞 | HTTP 请求/响应排队 | 前一个响应慢或大，后一个响应不能先返回 | HTTP/2 多路复用 |
| 传输层队头阻塞 | TCP 有序字节流 | 任意一个 TCP 段丢失，后续字节即使到达也要等重传 | HTTP/3 over QUIC |

HTTP/1.1 的管道化同时受两者折磨：响应必须按请求顺序返回，一个慢接口就卡住后面所有请求；底层又只有一条 TCP，丢一个包全体等待。HTTP/2 解决了前者，后者原封不动。HTTP/3 解决了后者，但同一条流内部仍然有序，握手阶段也仍有少量跨包依赖——所以准确说法是「消除了跨流的传输层队头阻塞」，不是「消灭了所有队头阻塞」。

```mermaid
flowchart LR
    subgraph H1[HTTP/1.1]
        A1[HTTP 语义] --> A2[文本报文]
        A2 --> A3[TLS 可选]
        A3 --> A4[TCP 单条有序字节流]
    end
    subgraph H2[HTTP/2]
        B1[HTTP 语义] --> B2[二进制分帧与多路复用]
        B2 --> B3[TLS 通常必选]
        B3 --> B4[TCP 单条有序字节流]
    end
    subgraph H3[HTTP/3]
        C1[HTTP 语义] --> C2[HTTP/3 帧与 QPACK]
        C2 --> C3[QUIC 流]
        C3 --> C4[UDP 数据报]
    end
```

---

## 2. HTTP/1.0 与 1.1：连接模型的得与失

### 2.1 从短连接到持久连接

HTTP/1.0 的默认行为是「一个请求一条 TCP 连接」：请求、响应、`FIN`。一个页面有 30 个资源，就要 30 次 TCP 握手；HTTPS 还要叠加 TLS 握手。在 RTT 50 ms 的链路上，光握手就能吃掉一两秒。

HTTP/1.0 后来通过 `Connection: keep-alive` 支持连接复用，但需要双方显式协商，且默认关闭。HTTP/1.1 把持久连接变成默认：只要没有 `Connection: close`，连接就保持打开，下一个请求复用同一条连接。

**结论**：持久连接把「每资源一次握手」摊销成「每连接一次握手」，是 1.1 最大的性能收益。**边界**：复用是串行的——同一连接上，前一个响应没结束，后一个请求的响应不能开始（除非管道化，而管道化基本失败）。

### 2.2 管道化为什么失败

管道化允许客户端不等响应就连发多个请求：

```text
GET /a.css    →
GET /b.js     →
GET /c.png    →
              ← 200 a.css
              ← 200 b.js
              ← 200 c.png
```

规范要求服务器按请求顺序返回响应，于是出现三个问题：

1. **应用层队头阻塞没有消失**。`/a.css` 如果是一个慢接口，后面两个响应必须排队，收益为零甚至为负。
2. **失败语义模糊**。连接中途断开时，客户端不知道哪些请求已被处理；非幂等请求重试可能重复下单。
3. **中间设备兼容性差**。代理、网关、WAF 对管道化的支持参差不齐，有的直接关闭连接，有的把请求重排。

主流浏览器在 2015 至 2017 年间陆续移除管道化。面试里问「管道化为什么没人用」，答「响应必须按序 + 代理不兼容 + 重试语义不清」即可。不要把它和多路复用混为一谈：管道化仍然是「一条流上的串行响应」，多路复用才是「多条独立流交错」。

### 2.3 Host 头、虚拟主机与分块传输

HTTP/1.1 强制要求请求携带 `Host`：

```http
GET /index.html HTTP/1.1
Host: www.example.com
```

在这之前，一个 IP 只能对应一个站点；有了 `Host`，同一个 IP:443 可以托管成百上千个域名，反向代理据此选择证书和后端，这就是虚拟主机。它也带来两个后果：TLS 的 SNI 与 `Host` 必须一致，否则会拿到错误证书或站点；缺失或重复 `Host` 是请求走私的经典入口之一，安全边界见 [CORS 与 Web 网络安全](cors-and-web-network-security.md)。

分块传输（`Transfer-Encoding: chunked`）解决「响应长度未知」的问题：服务器先发头，再一块块发体，最后以 0 长度块结束。它让流式渲染、动态压缩、长连接推送成为可能；代价是 `Content-Length` 与 `Transfer-Encoding` 同时出现时的解析歧义，也是请求走私的另一大来源。

### 2.4 六连接上限、域名分片与反模式

浏览器对同一 origin 的并发连接数有硬限制：Chrome、Firefox、Safari 通常为 6，早期 IE 为 2。这个数字是经验折中——太少则并发不足，太多则服务器文件描述符、拥塞控制和队头阻塞都吃不消。

HTTP/1.1 时代的经典优化是**域名分片**：把静态资源分散到 `static1.example.com`、`static2.example.com`，把 6 条连接变成 6×N 条。它能提升并行下载，但每个新域名都要 DNS/TCP/TLS 握手，缓存按 origin 隔离，运维、证书、日志都更复杂。在 HTTP/2 下它彻底变成反模式：h2 一个 origin 一条连接就能承载大量并发流，分片反而拆散了连接复用，还让连接合并（见 3.8）失效。

**结论**：域名分片是「连接数受限」时代的补丁，不是通用优化。判断标准是「限制是否仍然存在」——h2/h3 下通常不存在。

### 2.5 缓存头的演进

| 年代 | 主要机制 | 解决的问题 |
| --- | --- | --- |
| HTTP/1.0 | `Expires`、`Last-Modified`、`If-Modified-Since` | 绝对过期时间与条件请求 |
| HTTP/1.1 | `Cache-Control`、`ETag`、`If-None-Match`、`Vary`、`Age` | 相对过期、实体标签、内容协商维度 |
| 扩展 | `stale-while-revalidate`、`stale-if-error`、`immutable` | 过期后后台刷新、故障兜底、指纹资源永不回源 |

HTTP/2 与 HTTP/3 没有改缓存语义，只改了传输。一个常见误区是「上了 h2 缓存就不重要了」——恰恰相反，多路复用降低了请求成本，缓存粒度可以更细，按路由、按组件拆分反而更划算。缓存策略、`Vary` 陷阱与 CDN 分层见 [HTTP 语义、缓存与 Cookie](http-semantics-caching-and-cookies.md)。

---

## 3. HTTP/2：二进制分帧与多路复用

### 3.1 帧、消息、流、连接

HTTP/2 在语义层与传输层之间插入了一个二进制分帧层，引入四个概念：

| 概念 | 定义 | 关键点 |
| --- | --- | --- |
| 帧 frame | 最小传输单位，9 字节头 + 负载 | 有类型、标志位、流 ID |
| 消息 message | 一个请求或响应 | 由一或多个帧组成，如 HEADERS + DATA |
| 流 stream | 连接内的双向逻辑通道 | 31 位 ID，有状态机，可独立重置 |
| 连接 connection | 一条 TCP（或 TLS over TCP） | 所有流共享，连接级流量控制 |

帧头固定 9 字节：

```text
+-----------------------------------------------+
|              Length (24)                      |
+---------------+---------------+---------------+
|   Type (8)    |   Flags (8)   |R| Stream ID (31)|
+=+=============================================+
|              Frame Payload                    |
+-----------------------------------------------+
```

`Length` 最大 16 MB（2^24-1）；`SETTINGS_MAX_FRAME_SIZE` 默认 16384 字节，可协商调大；`R` 是保留位；流 ID 0 专用于连接级控制帧。

### 3.2 帧类型

| 帧 | 类型码 | 作用 | 备注 |
| --- | --- | --- | --- |
| `DATA` | 0x00 | 请求/响应体 | 唯一受流量控制的帧 |
| `HEADERS` | 0x01 | 头部块 | 过大时用 `CONTINUATION` 续传 |
| `PRIORITY` | 0x02 | RFC 7540 的优先级信令 | RFC 9113 已废弃 |
| `RST_STREAM` | 0x03 | 终止单个流 | 不影响连接与其他流 |
| `SETTINGS` | 0x04 | 连接参数协商 | 如 `MAX_CONCURRENT_STREAMS` |
| `PUSH_PROMISE` | 0x05 | 服务端推送承诺 | 浏览器已移除 |
| `PING` | 0x06 | 往返探测、保活 | 需回 `ACK` |
| `GOAWAY` | 0x07 | 优雅关闭连接 | 携带最后处理的流 ID |
| `WINDOW_UPDATE` | 0x08 | 扩大流量控制窗口 | 流级或连接级 |
| `CONTINUATION` | 0x09 | 续传头部块 | 必须紧跟上一条 HEADERS |
| `ALTSVC` | 0x0a | 传递 Alt-Svc | RFC 7838 |
| `ORIGIN` | 0x0c | 声明可合并的来源 | 连接合并 |
| `PRIORITY_UPDATE` | 0x10 | RFC 9218 优先级更新 | 取代 PRIORITY 帧 |

一个容易考的细节：`HEADERS` 帧的头部块如果超过 `SETTINGS_MAX_FRAME_SIZE`，必须拆成 `HEADERS` + 若干 `CONTINUATION`，且中间不能插入其他帧——这本身是一种帧级队头约束。

### 3.3 一次请求的帧流程

```mermaid
sequenceDiagram
    participant C as 客户端
    participant S as 服务端
    C->>S: 连接前言 PRI * HTTP/2.0 与 SETTINGS
    S->>C: SETTINGS
    C->>S: SETTINGS ACK
    C->>S: HEADERS stream 1 请求 index.html
    S->>C: HEADERS stream 1 状态 200
    S->>C: DATA stream 1 END_STREAM
    C->>S: HEADERS stream 3 请求 app.css
    S->>C: HEADERS stream 3
    S->>C: DATA stream 3
    Note over C,S: 两条流交错发送，但都落在同一条 TCP 字节流里
```

注意流程里没有「等 stream 1 完成才能发 stream 3」：客户端可以在 stream 1 的响应还没结束时打开 stream 3。服务器也可以先返回 stream 3 的小响应，再继续 stream 1 的大响应——这正是应用层队头阻塞被消除的地方。

### 3.4 流 ID、并发与流量控制

**流 ID**：客户端发起的流用奇数（1、3、5…），服务端发起的流用偶数（2、4、6…，主要用于推送）。ID 单调递增，不能复用；31 位用尽后必须新建连接。收到比当前更大的 ID，意味着中间跳过的 ID 永久关闭。

**并发**：`SETTINGS_MAX_CONCURRENT_STREAMS` 限制对端同时打开的流数。规范默认不设上限，实际服务器通常给 100 到 128。超过限制时，服务端应返回 `REFUSED_STREAM` 或直接不处理，客户端需要排队或换连接。

**流量控制**：h2 有连接级和流级两个窗口，初始值都是 65535 字节；接收方通过 `WINDOW_UPDATE` 增加窗口。只有 `DATA` 帧受流量控制，`HEADERS` 不受。要区分两个概念：流量控制保护接收方缓冲区，是逐跳的、基于信用的；拥塞控制保护网络，是端到端的、基于丢包与 RTT 的。h2 的流量控制曾经是性能坑：默认窗口太小、`WINDOW_UPDATE` 发得太晚，会让高 BDP 链路上的吞吐被窗口卡住。现代服务器普遍调大初始窗口并动态调整。

### 3.5 HPACK：头压缩与它的安全边界

HTTP/1.1 的头部是纯文本，每个请求都重复发送 `User-Agent`、`Cookie`、`Accept-*`，大量小请求下头部开销甚至超过正文。HPACK（RFC 7541）用三件套压缩：

1. **静态表**：61 个常见头名/头值组合，固定不变。例如索引 2 是 `:method: GET`，索引 4 是 `:path: /`，索引 8 是 `:status: 200`，索引 31 是 `content-type`。一个 `:method: GET` 只需 1 字节 `0x82`。
2. **动态表**：连接级 FIFO 表，把本次出现过的头加入表中，后续用索引引用。默认大小 4096 字节，可通过 `SETTINGS_HEADER_TABLE_SIZE` 调整，并用 dynamic table size update 指令变更。
3. **Huffman 编码**：对字符串字面量使用静态 Huffman 表，进一步压缩。

头部块的表示有四种：带索引的字段、带增量索引的字面量、不带索引的字面量、永不索引的字面量。最后一种专门给敏感头用。

**为什么它能防 CRIME 类攻击？** CRIME/BREACH 的本质是「把攻击者可控输入和秘密放进同一个自适应压缩上下文，通过密文长度推断秘密」。HPACK 做了三件事降低攻击面：压缩上下文只包含头部、不包含响应体；Huffman 表是静态的，不随秘密自适应；动态表容量有限且可被服务端调小。但这不等于免疫：RFC 7541 第 7.1 节专门讨论了「探测动态表状态」的攻击，攻击者可以通过大量请求观察压缩后长度，推断表中是否已存在某个值。工程上的硬规则是：

- `Cookie`、`Authorization`、`Set-Cookie` 等敏感字段必须使用 **never indexed**；
- 不要把秘密放进会被压缩的可预测字段；
- 必要时调小甚至关闭动态表。

**h3 为什么不能直接复用 HPACK？** HPACK 的动态表是连接级状态，解码依赖「头部块按发送顺序到达」。h2 跑在 TCP 上，顺序天然成立；h3 的流可以乱序到达，若沿用 HPACK，一个流的头部块可能引用尚未到达的另一个流的表项，解码器只能阻塞等待，反而制造跨流队头阻塞。QPACK 因此把「插入」和「确认」拆到独立的单向流上，并显式限制可阻塞的流数（见 4.5）。

### 3.6 优先级：依赖树的失败与 RFC 9218

RFC 7540 设计了一套依赖树：每个流可以声明父流、权重（1~256）、是否独占。理想很美好——浏览器可以表达「CSS 先于图片、首屏图先于折叠下方图」。现实很骨感：Chrome 与 Firefox 的实现与规范逐渐分叉，实际调度远比依赖树简单；树信息随页面动态变化，容易过期；中间代理、CDN 普遍忽略 `PRIORITY` 帧；规范对「服务器必须如何遵守」约束不足。

结果是 RFC 9113 直接废弃了这套信令：`PRIORITY` 帧标记为 deprecated，服务器应忽略。替代方案是 RFC 9218 的「可扩展优先级」：

```http
Priority: u=1, i
```

`u` 是 urgency，0 到 7，0 最高，默认 3；`i` 表示 incremental，适合可以边下边处理的资源（如图片、流式响应），不带 `i` 表示「要么完整拿到要么没用」（如关键 CSS）。这套方案简单、可放在请求头或响应头、可被中间设备理解。h2 用 `PRIORITY_UPDATE` 帧动态更新，h3 用类型 `0xF0700` 的 `PRIORITY_UPDATE` 帧。浏览器仍然主要靠自己的启发式（预加载扫描器、`fetchpriority`、资源类型）决定顺序，`Priority` 头是补充而非万能开关。

### 3.7 服务端推送：初衷、失败与现状

**初衷**：服务器在返回 HTML 时，预判浏览器马上要 CSS/JS，于是主动推送，省掉「解析 HTML → 发现资源 → 发请求」的往返。协议上，服务器在请求流上发 `PUSH_PROMISE`，承诺一个偶数流 ID，然后在那个流上发响应。

**为什么失败**：

1. **缓存不可控**。服务器不知道浏览器缓存里有没有这个资源，推了等于浪费带宽。曾经想用 Cache-Digest 之类的机制让客户端告知缓存状态，但没有标准落地。
2. **竞争与重复**。HTML 往往先到达，预加载扫描器已经开始请求 CSS；推送的响应和浏览器自己的请求赛跑，可能重复下载。
3. **挤占关键资源**。推送的大图片会和 HTML、CSS 争抢同一条连接的带宽与拥塞窗口，反而拖慢首屏。
4. **内容协商与 Cookie**。同一 URL 可能因 `Accept-Encoding`、`Cookie`、`Vary` 返回不同内容，服务器预判的响应未必是浏览器需要的。
5. **实现与运维复杂**。服务器、CDN、代理对推送的支持不一致，HTTP/3 虽保留 `PUSH_PROMISE` 但浏览器基本不实现。

Chrome 移除公告称仅 1.25% HTTP/2 站点使用了推送；收益结论不一，常见性能回退。

**现状（2026-11）**：

| 主体 | 状态 |
| --- | --- |
| Chrome / Edge | Chrome 106（2022-09）起移除，Edge 同步 |
| Firefox | Firefox 132（2024-10）移除 |
| nginx | 1.25.1 起移除 `http2_push`、`http2_push_preload` 等指令 |
| Apache httpd | `mod_http2` 仍实现，但文档建议新部署改用 103 |
| RFC 9113 | 没有把 push 标为 deprecated，只说明「in practice, server push is difficult to use effectively」 |
| RFC 9205 | 建议应用不要依赖 push，优先考虑 103 与 preload |
| HTTP/3 | 规范保留 `PUSH_PROMISE`/`MAX_PUSH_ID`，浏览器未实现 |

面试时不要说「RFC 9113 废弃了服务端推送」——规范废弃的是 **PRIORITY 帧**；push 是「规范保留、实现退场」。替代方案是 103 Early Hints（见 5.2）、`<link rel=preload>` 与 `fetchpriority`。

### 3.8 连接合并：一个连接服务多个域名

h2 允许**连接合并**（connection coalescing）：如果 `a.example.com` 与 `b.example.com` 解析到同一个 IP，且服务器持有的证书对两个域名都有效（SAN 覆盖），浏览器可以复用同一条 h2 连接向两个 origin 发请求。条件可以记成四条：

1. DNS 解析到同一地址（同一 CDN 边缘节点）；
2. 证书对目标 origin 有效（SAN 或通配符覆盖）；
3. 服务器对目标 origin 有权威（能正确返回内容）；
4. 端口与协议一致（都是 443/TLS）。

收益是省掉一次 TCP + TLS 握手，尤其对多子域站点明显。风险与边界：

- **421 Misdirected Request**：如果服务器其实不能服务该 origin（比如虚拟主机配置缺失），必须返回 421，浏览器换新连接重试。421 比例升高是合并配置错误的信号。
- **证书暴露**：共享证书的 SAN 列表会暴露同证书下的其他域名，涉及隐私与信息泄露。
- **客户端证书与差异化 TLS 配置**：某个 origin 要求 mTLS 或不同 cipher 时无法合并。
- **`ORIGIN` 帧**：服务器可以主动声明自己还对哪些 origin 有权威，帮助浏览器做合并决策。

连接合并也是「h2 下域名分片有害」的另一个原因：分片把资源拆到多个域名，若证书与 IP 不满足条件，就白白放弃合并收益。

### 3.9 h2 仍然存在的队头阻塞

h2 的多路复用只在 HTTP 层生效。所有流最终被切成 TCP 段，按序交付。任何一个段丢失，内核 TCP 会阻塞后续所有字节，直到重传成功——这就是**TCP 层队头阻塞**。

后果在高丢包、高 BDP 链路上尤其明显：一条 h2 连接上同时跑着首屏 CSS、接口 JSON 和一张大图，大图的一个段丢失，CSS 的字节即使已经到达网卡，也要等重传补齐才能交给应用；h2 只有一个拥塞窗口，大文件下载会把窗口占满，关键小请求被拖慢；优先级只能影响发送顺序，不能绕过 TCP 重传。某些场景下，6 条 HTTP/1.1 连接反而比 1 条 h2 连接更抗丢包，因为丢包只影响一条。

这不是 h2 的实现 bug，而是「多路复用 + 单条有序字节流」的结构性代价。要真正消除它，只能把可靠性粒度下沉到流，也就是 HTTP/3。

---

## 4. HTTP/3 与 QUIC：把可靠传输搬进用户态

### 4.1 为什么跑在 UDP 上

HTTP/3 不是「UDP 上直接发 HTTP」，而是「HTTP 语义 + QUIC」。QUIC（RFC 9000）在用户态实现了可靠传输、流复用、流量控制、丢包检测与拥塞控制，UDP 只提供「数据报」这一层最小抽象。选择 UDP 的理由：

1. **避开操作系统与中间设备的僵化**。TCP 实现在内核里，升级要等操作系统；TCP 头是明文的，中间设备（NAT、防火墙、负载均衡、IDS）会检查甚至改写。新特性（如 TCP Fast Open、新的拥塞控制）部署极慢。QUIC 把大部分传输头加密，中间设备无法干涉，协议演进只需升级用户态库。
2. **把握手合并**。TCP + TLS 1.3 首次连接需要 1 RTT TCP + 1 RTT TLS，共 2 RTT 才能发请求；QUIC 把 TLS 1.3 嵌进传输握手，首次 1 RTT，恢复连接可 0 RTT。
3. **流级可靠性**。QUIC 的每条流独立编号、独立重传，一个流丢包不阻塞其他流。
4. **可插拔拥塞控制与 pacing**。拥塞控制跑在用户态，可以按连接、按业务选择 NewReno、CUBIC、BBR，升级不需要动内核。

代价也明确：用户态协议栈 CPU 开销更高（缺少内核 GSO/GRO，零拷贝需额外适配）、UDP 可能被企业网络封锁、NAT 对 UDP 超时更短、老设备可能限速。安全上还要处理放大攻击：QUIC 服务器在地址验证前，发送量不得超过接收量的 3 倍。

### 4.2 QUIC 连接、流与包

QUIC 的关键结构：

| 结构 | 作用 |
| --- | --- |
| Connection ID | 标识连接，不依赖四元组，支持连接迁移 |
| Packet Number | 每个加密级别独立递增，用于 ACK 与丢包检测 |
| 加密级别 | Initial、0-RTT、Handshake、1-RTT |
| Stream | 双向或单向，独立流量控制与重传 |
| Frame | `STREAM`、`ACK`、`CRYPTO`、`MAX_DATA`、`MAX_STREAM_DATA`、`RESET_STREAM`、`PATH_CHALLENGE` 等 |

与 h2 的对应关系值得对照记忆：

| 能力 | HTTP/2 | HTTP/3 |
| --- | --- | --- |
| 多路复用 | 流 ID + 帧 | QUIC 流 |
| 流量控制 | `WINDOW_UPDATE` 帧 | QUIC `MAX_DATA`/`MAX_STREAM_DATA` |
| 重置流 | `RST_STREAM` | QUIC `RESET_STREAM` |
| 连接关闭 | `GOAWAY` | `GOAWAY` |
| 头压缩 | HPACK | QPACK |
| 优先级 | `PRIORITY` 已废弃，`PRIORITY_UPDATE` | `Priority` 头 + `PRIORITY_UPDATE` |

HTTP/3 的帧类型也精简了：`DATA` 0x00、`HEADERS` 0x01、`CANCEL_PUSH` 0x03、`SETTINGS` 0x04、`PUSH_PROMISE` 0x05、`GOAWAY` 0x07、`MAX_PUSH_ID` 0x0d。没有 `WINDOW_UPDATE`、`RST_STREAM`、`PRIORITY`——这些职责都下沉给了 QUIC 或 RFC 9218。

```mermaid
sequenceDiagram
    participant C as 客户端
    participant S as 服务端
    C->>S: Initial 携带 ClientHello 与密钥分享
    S->>C: Initial 与 Handshake 携带 ServerHello 与证书
    C->>S: Handshake 完成并发送 1-RTT 请求
    S->>C: 1-RTT 响应
    Note over C,S: 首次约 1 RTT，恢复连接可用 0-RTT 提前发数据
```

### 4.3 0-RTT 与重放风险

恢复连接时，客户端持有上一次的 PSK（预共享密钥），可以在第一个 flight 就发送应用数据，这就是 0-RTT。它把「恢复连接的首字节时间」从 1 RTT 降到 0 RTT，对移动端和高延迟链路收益明显。风险同样明确：

- **可重放**。攻击者可以截获 0-RTT 数据并重放，服务器无法区分。RFC 9001 第 9.2 节明确把 0-RTT 的重放风险交给应用层处理。
- **前向安全性弱**。0-RTT 数据使用的密钥派生自 PSK，不具备完整的前向保密。
- **时钟与状态依赖**。服务器需要维护 anti-replay 窗口，票据过期、跨节点时钟偏差都会导致拒绝。

HTTP 层的规则由 RFC 8470 给出：客户端**不得**在 0-RTT 中发送非幂等请求（POST、PATCH、带副作用的 DELETE）；服务器如果判断请求可能被重放，返回 `425 Too Early`；应用应把 0-RTT 限制在静态资源、GET 查询等安全方法上。

nginx 的 `ssl_early_data on;` 只是允许 TLS 早期数据，应用还必须通过 `$ssl_early_data` 判断并正确处理 425，否则「开启 0-RTT」等于给重放攻击开门。实践建议：静态 CDN 资源可以开，登录、下单、支付类接口一律不碰 0-RTT。

### 4.4 连接迁移

TCP 连接由四元组（源 IP、源端口、目的 IP、目的端口）标识，手机从 Wi-Fi 切到蜂窝网络，IP 变了，连接就断了，需要重新握手。QUIC 用 **Connection ID** 标识连接，四元组变化不影响连接本身：客户端换网络后用新的源地址继续发送带同一 CID 的包；服务器收到未知路径的包，发起路径验证（`PATH_CHALLENGE`/`PATH_RESPONSE`）；验证通过后，把发送目标切到新路径，连接继续。

边界：服务器前面的负载均衡必须能按 Connection ID 路由到同一后端，否则迁移后包会落到别的节点，QUIC-LB 这类方案就是为此设计的；NAT 重绑定也会触发路径验证，增加一次 RTT 的抖动；并非所有实现都启用迁移，部分服务器为了防滥用会禁用；迁移只保证连接不断，不保证正在传输的流不重传，路径变化可能触发拥塞控制重置。

### 4.5 QPACK 与队头阻塞的权衡

QPACK（RFC 9204）是 HPACK 的 HTTP/3 版本，目标是在「流独立」的前提下仍然做头压缩。核心设计：**Encoder Stream** 与 **Decoder Stream** 是两条单向流，分别传输「插入动态表」的指令和「确认收到」的信息；头部块可以引用动态表项，如果引用的表项还没到达，该流进入 **blocked** 状态，等待插入指令；`SETTINGS_QPACK_MAX_TABLE_CAPACITY` 默认是 0，`SETTINGS_QPACK_BLOCKED_STREAMS` 默认也是 0——不显式协商就没有动态表和阻塞容忍；敏感头同样支持 never-indexed。

这是有意的权衡：QPACK 允许**有限度的**跨流阻塞，换取比「完全不用动态表」更好的压缩率。阻塞上限由 `BLOCKED_STREAMS` 控制，调大压缩率更高但队头风险更大，调小则更稳。理解这一点，就能回答「HTTP/3 不是没有队头阻塞吗」——跨流的**传输层**阻塞没有了，但头部解码仍可能因为 QPACK 表项未到而短暂阻塞，只是被显式限额约束。

### 4.6 内置 TLS 1.3 与可插拔拥塞控制

QUIC 强制使用 TLS 1.3（RFC 9001），不支持更早版本，也不支持 renegotiation。TLS 握手消息放在 `CRYPTO` 帧里，与传输握手融合：首次连接 1 RTT；恢复连接 0 RTT（受 4.3 的重放约束）；密钥更新由 QUIC 自己管理；ALPN 在 TLS 中协商，HTTP/3 的 ALPN 标识是 `h3`。

拥塞控制方面，RFC 9002 规定 NewReno 作为基准，实际实现普遍支持 CUBIC 与 BBR：用户态实现让新算法可以快速灰度，不必等内核升级；pacing 由发送端控制，减少 bursts；ACK 频率、ECN、丢包检测阈值都可调。但拥塞控制仍然是**连接级**的：一条流的大量数据会占用整个连接的拥塞窗口，影响同连接的其他流。优先级能缓解，不能消除。

这也是 h3 的边界：它解决了「丢包导致的跨流阻塞」，没有解决「带宽竞争」。大文件下载仍可能挤慢同连接的小请求。

### 4.7 发现流程：Alt-Svc、ALPN 与回退

浏览器不会凭空知道服务器支持 h3。标准发现流程是「先走 h1/h2，再升级」：

```mermaid
flowchart LR
    A[首次访问走 h2 或 h1.1] --> B[响应头 Alt-Svc h3 端口 443]
    B --> C[浏览器缓存替代服务]
    C --> D{下次连接尝试 QUIC}
    D -->|成功| E[后续走 h3]
    D -->|UDP 被阻断或超时| F[回退 TCP 并标记 broken]
```

响应头形如：

```http
Alt-Svc: h3=":443"; ma=86400
```

`ma` 是 max-age，单位秒，表示这个替代服务可缓存多久；`persist=1` 表示跨会话持久化；`Alt-Svc: clear` 用于撤销；替代服务按 origin 缓存，失败后浏览器会把它标记为 broken，在一段时间内不再尝试，避免每次访问都卡在 UDP 超时上。

另外两条路径：**HTTPS DNS 记录**（RFC 9460，SVCB/HTTPS RR）可以在 DNS 响应里直接声明 `alpn="h3,h2"`，省掉第一次 h2 请求，但依赖 DNS 解析器与浏览器支持；**ALPN** 在 TLS 握手时协商，h2 用 `h2`，h1.1 用 `http/1.1`，h3 的 ALPN 在 QUIC 的 TLS 握手中协商，标识为 `h3`。

UDP 被封锁时：企业网络、云安全组、老防火墙可能直接丢弃 UDP 443；浏览器等待超时后回退 TCP，并把 Alt-Svc 标记 broken，一段时间内不再尝试。因此「h3 首屏变慢」常见于 UDP 不通但 Alt-Svc 仍在宣传，需监控 QUIC 失败率或缩短 `ma` 灰度。

### 4.8 调试难点

HTTP/3 的调试比 h2 难，原因有三：**全加密**，QUIC 的传输头也加密，抓包看不到流 ID、包号，必须用 `SSLKEYLOGFILE` 导出密钥，Wireshark 才能解密，生产环境默认拿不到密钥；**工具链不齐**，很多抓包设备、WAF、负载均衡只认 TCP，`tcpdump` 只能看到 UDP 数据报，看不到 HTTP 语义；**客户端支持不一**，`curl --http3` 需要编译时链接 ngtcp2 或 quiche，系统自带的 curl 往往没有。

实测本机环境：

```console
$ curl -V
curl 8.7.1 (x86_64-apple-darwin25.0) libcurl/8.7.1 (SecureTransport) LibreSSL/3.3.6 zlib/1.2.12 nghttp2/1.68.0
Features: alt-svc AsynchDNS GSS-API HSTS HTTP2 HTTPS-proxy IPv6 Kerberos Largefile libz MultiSSL NTLM SPNEGO SSL threadsafe UnixSockets

$ curl -sI --http3 https://cloudflare-quic.com
curl: option --http3: the installed libcurl version doesn't support this
```

这个 curl 带 `nghttp2`、支持 HTTP/2，但没有 ngtcp2/quiche，所以 `--http3` 直接报错。要验证 h3，需要换用支持 HTTP/3 的构建，或直接用浏览器 DevTools 的 Protocol 列 / `chrome://net-export`。

| 手段 | 能看到什么 |
| --- | --- |
| Chrome DevTools Network 的 Protocol 列 | `h2`、`h3`、`http/1.1` |
| `chrome://net-export` | 连接建立、Alt-Svc、QUIC 失败原因 |
| `curl -w '%{http_version}'` | 实际协商到的版本 |
| nginx `$server_protocol` | 访问日志里的 `HTTP/2.0`、`HTTP/3.0` |
| `openssl s_client -alpn` | TLS 层 ALPN 协商结果 |
| Wireshark + `SSLKEYLOGFILE` | 解密后的 QUIC 包与流 |
| qlog | QUIC 实现的详细事件日志 |

ALPN 的真实验证（本机 OpenSSL 3.6.2）：

```console
$ echo | openssl s_client -connect www.cloudflare.com:443 -alpn h2 -servername www.cloudflare.com 2>/dev/null | grep -E "ALPN|Protocol|Cipher"
New, TLSv1.3, Cipher is TLS_AES_256_GCM_SHA384
Protocol: TLSv1.3
ALPN protocol: h2
```

这说明服务端在 TLS 1.3 下接受了 `h2`。如果把 `-alpn` 换成 `http/1.1`，会得到 `ALPN protocol: http/1.1`；换成服务端不支持的字符串，握手可能成功但 ALPN 为空，HTTP 层再退回 1.1 或直接失败——这正是「证书没问题但页面打不开」的一类原因。

---

## 5. 性能优化：从「省 RTT」到「别做错」

### 5.1 TTFB 分解

首字节时间可以拆成：

```text
TTFB = DNS 解析 + TCP 握手 + TLS 握手 + 请求上传 + 服务端处理 + 首字节回传
```

| 环节 | h2 相对 h1.1 | h3 相对 h2 |
| --- | --- | --- |
| DNS | 相同 | 可用 HTTPS RR 提前拿到 h3 信息 |
| TCP | 相同 | 无 TCP，QUIC 首包即握手 |
| TLS | 相同（1 RTT） | 与传输握手合并 |
| 连接建立总计 | 2 RTT（TCP+TLS） | 1 RTT，恢复可 0 RTT |
| 服务端处理 | 不变 | 不变 |
| 并发排队 | 显著改善 | 进一步改善 |

h2/h3 优化的是「连接与传输」，不是「服务端算得快不快」。TTFB 高先查数据库、缓存、下游 RPC，不要指望换协议能救。

实测对比（本机 curl 8.7.1，2026-11-30，Cloudflare 新加坡边缘，单次样本，仅作演示）：

```console
$ for v in --http1.1 --http2; do
    curl -so /dev/null $v -w "$v version=%{http_version} connect=%{time_connect}s tls=%{time_appconnect}s ttfb=%{time_starttransfer}s total=%{time_total}s\n" https://www.cloudflare.com
  done
--http1.1 version=1.1 connect=0.075308s tls=0.149686s ttfb=0.550626s total=1.312448s
--http2 version=2 connect=0.077905s tls=0.159279s ttfb=0.343108s total=1.235466s
```

连接与 TLS 时间几乎一致，差异主要在 TTFB，且受页面内容、缓存、103 响应影响；这不是基准测试，不能据此得出「h2 快 200 ms」的普适结论。

### 5.2 103 Early Hints

103 是信息性响应：服务器在最终响应准备好之前，先告诉浏览器「你大概会需要这些资源」。它把「服务端思考时间」利用起来，让浏览器提前 preload/preconnect。

```http
HTTP/1.1 103 Early Hints
Link: </app.css>; rel=preload; as=style
Link: <https://cdn.example.com>; rel=preconnect
```

实测（同一台机器，`curl -sI --http2 https://www.cloudflare.com`；为便于阅读，Link 头中间有省略）：

```console
HTTP/2 103
link: </fonts/Kunst%20Grotesk%20Regular.woff2>; as=font; crossorigin; rel=preload; type=font/woff2, ... </static/hero-poster.avif>; as=image; fetchpriority=high; rel=preload; type=image/avif

HTTP/2 200
date: Mon, 30 Nov 2026 08:54:39 GMT
content-type: text/html; charset=utf-8
alt-svc: h3=":443"; ma=86400
```

curl 把 103 和 200 分两段打印；浏览器只会处理第一个 103，且如果请求最终发生跨源重定向，必须丢弃这些提示。支持现状（2026-11）：

| 浏览器 | 103 支持 | preload | preconnect |
| --- | --- | --- | --- |
| Chrome / Edge | 103+ | 支持 | 支持 |
| Firefox | 120+ | 123+ | 支持 |
| Safari | 17+ | 不支持 | 支持 |

Safari 只处理 preconnect、不处理 preload，靠 103 预加载首屏大图对 iOS/macOS 用户无效。实践要点：只在 h2/h3 上发 103；不要和 HTML 里的 `<link rel=preload>` 重复，否则可能双重下载；CDN 的 Early Hints 通常在缓存未命中时生成，命中时 TTFB 已经很低；监控时区分 103 与最终 200 的到达时刻。

### 5.3 优先级与关键请求

h2/h3 让「并发」变便宜，但带宽和拥塞窗口仍然有限，优先级决定谁先走：LCP 图片用 `fetchpriority="high"` 或 `Priority: u=0`；首屏 CSS 高优先级、非 incremental；字体 preload 但避免阻塞；折叠下方图片 `loading="lazy"`、低优先级；非关键 JS `defer`/`async`、低优先级。

常见错误是「所有资源都 preload」——等于没有优先级，还会挤占关键请求。优先级是零和博弈，只应该给真正影响首屏的资源加冕。

### 5.4 压缩的位置

内容编码（`Content-Encoding`）属于 HTTP 语义层，与 h2/h3 无关；无论哪个版本，压缩都在应用/服务器层完成，传输层只负责搬字节。

| 编码 | 特点 | 适用 |
| --- | --- | --- |
| gzip | 兼容性最好，压缩率中等 | 兜底 |
| br（Brotli） | 静态文本压缩率最好，解压快 | 静态 HTML/CSS/JS |
| zstd | 压缩/解压速度快，比率接近 br | 动态内容、大文本 |

zstd 的浏览器支持（caniuse，2026-11）：Chrome/Edge 123+、Firefox 126+ 完整支持；Safari 26.0 起 partial（能解压但不主动请求，iOS 26.3 起完整），桌面端仍 partial、不能依赖。因此 `Accept-Encoding` 协商必须保留 gzip/br 兜底，不能只发 zstd。

两个边界：`Vary: Accept-Encoding` 必须正确，否则 CDN 会把 br 内容发给不支持 br 的客户端；对包含秘密的响应启用压缩，可能引入 BREACH 类攻击，敏感页面应关闭压缩或对秘密做掩码。内容协商与缓存键的细节见 [HTTP 语义、缓存与 Cookie](http-semantics-caching-and-cookies.md)。

### 5.5 连接复用、TLS 会话复用与 CDN 边缘终止

性能优化的顺序应该是「先复用，再并行，最后才谈协议」：

1. **连接复用**：h2/h3 下所有请求共享一条连接，省掉重复握手；但要注意 `GOAWAY` 与服务端 `MAX_CONCURRENT_STREAMS`，连接被打满时客户端会开新连接。
2. **TLS 会话复用**：TLS 1.3 的 PSK 恢复把完整握手降到 1 RTT（或 0-RTT）；票据轮换、密钥更新要配置合理，否则复用率上不去。
3. **CDN 边缘终止**：客户端到边缘用 h3，边缘到源站用 h2/h1.1 + keep-alive。边缘负责 TLS 终止、OCSP stapling、压缩、Early Hints、缓存，源站只处理动态请求。
4. **DNS 预解析与 preconnect**：对第三方关键域提前建连，但要限制数量，避免无谓连接。

### 5.6 哪些 HTTP/1.1 优化技巧变成反模式

| h1.1 技巧 | 原始目的 | h2/h3 下的后果 | 建议 |
| --- | --- | --- | --- |
| 域名分片 | 突破 6 连接限制 | 拆散连接复用，破坏连接合并，增加握手 | 收敛到单域或少数域 |
| 雪碧图 | 减少请求数 | 缓存粒度粗，改一个图标全图失效 | 小图标可保留，大图独立 |
| 全量内联 CSS/JS/图片 | 省 RTT | 无法单独缓存，HTML 膨胀，重复传输 | 只内联关键 CSS，其余外链 |
| 合并成巨大 bundle | 减少请求数 | 首屏加载用不到的代码，缓存失效范围大 | 按路由/组件拆分 |
| cookie-less 静态域 | 减少请求头 | 破坏同源与连接合并，增加 DNS/TLS | 同站部署，合理设置 Cookie |
| base64 内联图片 | 减少请求数 | 体积膨胀约 33%，无法独立缓存 | 独立资源 + 缓存 |
| 关闭 keep-alive 省资源 | 降低服务器连接数 | 每次请求重新握手，延迟暴涨 | 保持持久连接 |

需要强调「反模式」不是绝对的：雪碧图对大量 16×16 图标仍然有效，因为请求开销虽低但不是零，且 HTTP 缓存按 URL 粒度；关键 CSS 内联仍然是首屏优化的标准手段；合并文件的收益取决于压缩率与缓存命中率，不是一律禁止。判断标准是「这个技巧省下的是请求数，还是字节数/缓存粒度」——h2/h3 让请求数变便宜，但没有让字节数和缓存失效变便宜。

---

## 6. 部署与运维

### 6.1 nginx 配置要点

nginx 的 h2/h3 配置在 1.25 前后有明显变化：1.25.0 引入实验性 HTTP/3 模块 `ngx_http_v3_module`；1.25.1 引入 `http2 on;` 指令，`listen 443 ssl http2` 写法在变更日志中标记为 deprecated；服务端推送相关指令在 1.25.1 移除。

一个同时开 h2 与 h3 的最小配置：

```nginx
server {
    listen 443 ssl;
    listen 443 quic reuseport;          # 需要 --with-http_v3_module，实验性
    http2 on;                           # 1.25.1+，替代 listen ... http2

    ssl_certificate     /etc/ssl/fullchain.pem;
    ssl_certificate_key /etc/ssl/privkey.pem;
    ssl_protocols       TLSv1.2 TLSv1.3;

    ssl_early_data on;                  # 仅当应用能正确处理 425
    add_header Alt-Svc 'h3=":443"; ma=86400' always;

    location / {
        proxy_pass http://app;
        proxy_http_version 1.1;
        proxy_set_header Early-Data $ssl_early_data;
    }
}
```

要点：

- `listen 443 quic reuseport;` 与 `listen 443 ssl;` 共用端口，`reuseport` 让多 worker 各自监听，提升 UDP 吞吐；同一个地址端口只能出现一次 `reuseport`。
- `Alt-Svc` 必须用 `always`，否则错误响应不带该头，浏览器无法发现 h3。
- `ssl_early_data` 打开后，应用必须检查 `Early-Data: 1` 并对可能重放的请求返回 425；否则应关闭。
- HTTP/3 模块至今仍标注 experimental，升级前先在灰度环境验证。
- 若前面还有 L4 负载均衡，必须放行 UDP 443，并保证同一 QUIC 连接落到同一后端（按 Connection ID 或一致性哈希）。

### 6.2 Envoy 与 CDN

Envoy 的 HTTP/3 要点：监听器同时配置 TCP 与 UDP，UDP 侧启用 QUIC；`HttpConnectionManager` 的 `codec_type: HTTP3`，并配置 `http3_protocol_options`；通过 `alt-svc` 或响应头宣传 h3；上游可以用 h2（`http2_protocol_options`）或 h1.1，边缘与上游协议解耦；gRPC 上游保持 h2，注意 trailer 透传。

CDN 侧通常只需开关：Cloudflare、Fastly、Akamai 等提供 h3 一键开启，自动下发 `Alt-Svc`；部分 CDN 支持 Early Hints 自动生成（基于历史 `Link` 头）；开启后要观察 QUIC 失败率、h3 占比、0-RTT 拒绝率，不能只看总错误率。

### 6.3 证书、ALPN 与灰度回退

- **证书**：SAN 必须覆盖所有需要连接合并的域名；共享证书会扩大 SAN 列表，注意隐私；证书链要完整，OCSP stapling 要开。
- **ALPN**：服务端按 `h2`、`http/1.1` 顺序协商；h3 的 ALPN 是 `h3`，由 QUIC 握手协商。配置错误会导致「TLS 成功但协议回退」。
- **灰度**：先在小流量域名或小比例用户开启 h3，`ma` 设短（如 300 秒），观察 QUIC 超时、回退率、错误率；稳定后再延长。
- **回退**：下掉 `Alt-Svc` 或返回 `Alt-Svc: clear`，让浏览器停止尝试；保留 h2 路径，不要同时改 TLS 配置。
- **0-RTT**：只在静态资源域名开启，API 域名关闭；监控 425 比例。

### 6.4 监控指标

| 指标 | 来源 | 异常含义 |
| --- | --- | --- |
| 协议分布 | nginx `$server_protocol`、RUM `nextHopProtocol` | h3 占比低可能是 UDP 不通或 Alt-Svc 未生效 |
| 握手时间 p50/p95 | 浏览器 RUM、边缘日志 | h3 握手慢可能是路径 MTU 或 CPU 瓶颈 |
| TTFB 按协议拆分 | RUM、合成监控 | 某协议显著差，查回退与丢包 |
| QUIC 失败/回退率 | 边缘日志、net-export | UDP 被阻断、防火墙、LB 不支持 |
| 0-RTT 接受/拒绝率 | TLS 日志、应用 425 计数 | 票据过期、anti-replay 误杀 |
| h2 `GOAWAY`/`RST_STREAM` 计数 | 服务器日志 | 连接被频繁重建、流被取消 |
| 421 比例 | 访问日志 | 连接合并配置错误 |
| 缓存命中率 | CDN 日志 | 协议升级后缓存键变化 |

RUM 里可以直接读 `PerformanceResourceTiming.nextHopProtocol`，得到 `h2`、`h3`、`http/1.1`；合成监控可以用 `curl -w '%{http_version}'` 做定点探测。

### 6.5 内网 gRPC 与 h2

gRPC 天生依赖 HTTP/2：请求/响应体是 length-prefixed message，放在 `DATA` 帧；状态放在 trailers（`grpc-status`、`grpc-message`），h1.1 无法表达；浏览器不能直接使用 gRPC，需要 gRPC-Web 或 Connect 转码。

工程要点：内网 gRPC 通常用 h2c（明文 h2，prior knowledge），不走 TLS，减少握手与 CPU；代理必须支持 h2 端到端与 trailer 透传，Envoy、nginx（`grpc_pass`）可以；`MAX_CONCURRENT_STREAMS` 要与线程池/协程数匹配，太小会排队，太大压垮后端；长连接需要 PING keepalive，防止中间设备静默断链；滚动发布时用 `GOAWAY` 优雅摘流，避免请求被硬断；gRPC over HTTP/3 仍在早期，生产内网以 h2 为主。

---

## 7. 边界与选型

### 7.1 什么时候不值得上 HTTP/2

- **极低并发**：一个页面只有一两个请求，或者纯 API 单次调用，h2 的多路复用没有收益，h1.1 + keep-alive 足够。
- **老旧中间设备**：某些代理、WAF、抓包设备对 h2 支持不完整，强行升级会引入难查的故障。
- **调试成本高于收益**：h2 的二进制帧、HPACK 状态机让排障更复杂；内部小工具不必升级。
- **需要明文**：浏览器不支持 h2c，公网 h2 实际要求 TLS；如果无法上 TLS，h2 无从谈起。
- **单一大文件下载**：多路复用无用，瓶颈在带宽与拥塞控制。

### 7.2 HTTP/3 的 UDP 限制与企业网络

企业防火墙、云安全组、运营商可能封锁或限速 UDP 443；一些 DPI 设备不理解 QUIC，直接丢弃；老负载均衡不支持 UDP，或无法按 Connection ID 粘滞；NAT 对 UDP 的超时更短，长连接可能被静默回收；排障工具链不成熟，故障定位成本高。判断方法：先看目标用户群。To C、移动端、跨国链路收益明显；封闭企业内网、固定办公网系统，h3 收益可能被可达性问题抵消。

### 7.3 h2 单连接丢包放大与 QUIC 的 CPU 开销

h2 的结构性风险是「一条连接承载所有请求」：丢包时所有流一起等重传；一个大响应占满拥塞窗口，关键小请求被拖慢；连接级 `GOAWAY` 会影响所有流。缓解手段：调大初始拥塞窗口、启用 BBR/CUBIC、限制单连接并发流、把大文件放到独立连接、丢包严重时考虑 h3。

QUIC 的代价：用户态协议栈 CPU 开销显著高于内核 TCP，早期测量约为 TCP+TLS 的 2 到 3.5 倍，现代实现与 GSO/GRO 优化后差距缩小，但在高吞吐边缘仍然是成本项；UDP 没有内核级的 Segmentation Offload，需要应用自己批量发送；加密与解密、包号管理、ACK 处理都在用户态；DDoS 防护需要考虑 QUIC 放大与握手洪水。

### 7.4 未来演进

- **HTTP/3 扩展**：`PRIORITY_UPDATE`、WebTransport（基于 HTTP/3 的双向/单向流与数据报）、HTTP Datagrams（RFC 9297）。
- **WebTransport**：为实时通信提供比 WebSocket 更低延迟的多流/不可靠传输，细节见 [WebSocket、SSE 与实时通信](websocket-sse-and-realtime.md)。
- **发现与隐私**：HTTPS RR 让 h3 发现不再依赖首次 h2 请求；ECH 加密 ClientHello，减少 SNI 泄露。
- **可观测性与拥塞控制**：qlog/qvis 标准化，BBR v3、ECN、L4S 在 QUIC 上更容易灰度。

趋势判断：HTTP/2 已经是事实基线，HTTP/3 在移动端、跨国、CDN 场景持续渗透，但不会完全取代 h2；h1.1 会长期存在于内网、老设备和简单服务中。

### 7.5 选型速查

| 场景 | 建议 |
| --- | --- |
| 公网 Web 站点，用户分布广 | h2 + h3，CDN 边缘终止，开启 Early Hints |
| 移动端 App API | h3 优先，保留 h2 回退；0-RTT 仅用于安全方法 |
| 企业内网微服务 | h2c + gRPC，暂不上 h3 |
| 单一大文件下载 | h1.1/h2 均可，重点在拥塞控制与分片 |
| 老旧中间设备链路 | h1.1 + keep-alive，谨慎 h2 |
| 实时双向通信 | WebSocket/WebTransport，HTTP 版本只作承载 |

---

## 8. 高频追问集

### Q1：HTTP/2 多路复用了，为什么还有队头阻塞？

**期望答案**：h2 消除的是 HTTP 层的队头阻塞——多个请求可以交错在一条连接上，响应不必按请求顺序返回。但所有流最终都被切成 TCP 段，TCP 要求按序交付；任何一个段丢失，后续字节都要等重传，所有流一起停。这是传输层队头阻塞，h2 无法解决，只能靠 HTTP/3 的 QUIC 流级重传。

### Q2：HTTP/3 为什么用 UDP？UDP 不是不可靠吗？

**期望答案**：UDP 只是「数据报」的载体，可靠性由 QUIC 在用户态实现：包号、ACK、重传、流量控制、拥塞控制都有。选 UDP 是为了绕开内核 TCP 的升级僵化和中间设备对明文 TCP 头的干涉，同时把 TLS 1.3 握手合并进来，做到 1 RTT/0 RTT。可靠性没有丢，只是从内核搬到了用户态。

### Q3：0-RTT 的风险是什么？怎么用才安全？

**期望答案**：0-RTT 数据可被重放，且前向安全性弱。HTTP 层要求客户端不得在 0-RTT 发非幂等请求，服务器可用 425 Too Early 拒绝。工程上只对静态资源、GET 查询开启，登录/下单/支付关闭；nginx 开 `ssl_early_data` 时应用必须检查 `Early-Data` 并正确处理 425。

### Q4：h2 下域名分片为什么有害？

**期望答案**：h1.1 分片是为了突破每域 6 连接限制；h2 一条连接就能承载大量并发流，分片反而拆散了连接复用，增加 DNS/TCP/TLS 成本，破坏连接合并（同 IP + 证书 SAN 覆盖时本可共用一个连接），还让缓存按域碎片化。因此 h2/h3 下应尽量收敛域名。

### Q5：HTTP/2 服务端推送为什么失败？现在用什么替代？

**期望答案**：推送无法感知浏览器缓存，容易重复传输；与 HTML 预加载扫描器竞争；大资源挤占关键请求的带宽；内容协商与 Cookie 让预判不可靠；实现和 CDN 支持复杂。Chrome 106、Firefox 132 已移除，nginx 1.25.1 删除相关指令。替代方案是 103 Early Hints、`<link rel=preload>` 和 `fetchpriority`。

### Q6：HPACK 会不会有 CRIME/BREACH 风险？

**期望答案**：HPACK 只压缩头部、不压缩响应体，Huffman 表静态，动态表容量有限，攻击面比通用压缩小；但动态表可被探测（RFC 7541 §7.1），攻击者可通过压缩长度推断表项。因此 Cookie、Authorization 必须用 never indexed，必要时关闭或调小动态表。

### Q7：HTTP/2 必须用 TLS 吗？h2c 是什么？

**期望答案**：规范不强制，但浏览器只支持 TLS 上的 h2，公网事实上必须 TLS。h2c 是明文 h2，主要用 prior knowledge 建立；`Upgrade: h2c` 与 `HTTP2-Settings` 已被 RFC 9113 §3.1 废弃（never widely deployed），不应推荐。用于内网 gRPC，浏览器不支持 h2c。

### Q8：QUIC 的连接迁移怎么实现？

**期望答案**：QUIC 用 Connection ID 而不是四元组标识连接。客户端换网络后用新地址继续发送同一 CID 的包，服务器发起 PATH_CHALLENGE/PATH_RESPONSE 验证新路径，通过后切换发送目标。负载均衡必须能按 CID 路由到同一后端，否则迁移会失败。

### Q9：HTTP/3 丢包时为什么比 h2 好？边界在哪？

**期望答案**：QUIC 每条流独立编号、独立重传，丢包只阻塞包含该数据的流，不会像 TCP 那样阻塞整条连接。但拥塞控制仍是连接级的，大流会挤占小流；同一条流内部仍有序；QPACK 还可能造成有限度的头部解码阻塞；UDP 被封锁时还会回退。

### Q10：怎么确认线上真的走了 h2/h3？

**期望答案**：浏览器 DevTools 的 Protocol 列看 `h2`/`h3`；`curl -w '%{http_version}'` 或 `curl -sI --http2` 看响应行；nginx 日志看 `$server_protocol`；RUM 看 `nextHopProtocol`；`openssl s_client -alpn h2` 验证 TLS 层协商；h3 还要看 `Alt-Svc` 响应头与 `chrome://net-export` 的 QUIC 事件。

### Q11：什么场景不该上 HTTP/2 或 HTTP/3？

**期望答案**：极低并发、单一大文件、老旧中间设备、无法上 TLS、调试成本高于收益时，h1.1 + keep-alive 足够；企业内网 UDP 不通、负载均衡不支持 CID 时，h3 收益会被可达性问题抵消；不要为了「版本新」而升级。

---

## 9. 参考资料

规范：

- RFC 9110 HTTP Semantics — https://www.rfc-editor.org/rfc/rfc9110.html
- RFC 9111 HTTP Caching — https://www.rfc-editor.org/rfc/rfc9111.html
- RFC 9112 HTTP/1.1 — https://www.rfc-editor.org/rfc/rfc9112.html
- RFC 9113 HTTP/2 — https://www.rfc-editor.org/rfc/rfc9113.html
- RFC 9114 HTTP/3 — https://www.rfc-editor.org/rfc/rfc9114.html
- RFC 9000 QUIC Transport — https://www.rfc-editor.org/rfc/rfc9000.html
- RFC 9001 TLS for QUIC — https://www.rfc-editor.org/rfc/rfc9001.html
- RFC 9002 QUIC Loss Detection — https://www.rfc-editor.org/rfc/rfc9002.html
- RFC 7541 HPACK — https://www.rfc-editor.org/rfc/rfc7541.html
- RFC 9204 QPACK — https://www.rfc-editor.org/rfc/rfc9204.html
- RFC 9218 Extensible Prioritization — https://www.rfc-editor.org/rfc/rfc9218.html
- RFC 7838 Alt-Svc — https://www.rfc-editor.org/rfc/rfc7838.html
- RFC 8297 103 Early Hints — https://www.rfc-editor.org/rfc/rfc8297.html
- RFC 8470 Early Data in HTTP — https://www.rfc-editor.org/rfc/rfc8470.html
- RFC 9460 SVCB/HTTPS RR — https://www.rfc-editor.org/rfc/rfc9460.html
- RFC 9205 Building Protocols with HTTP — https://www.rfc-editor.org/rfc/rfc9205.html
- RFC 9297 HTTP Datagrams — https://www.rfc-editor.org/rfc/rfc9297.html

实现与数据：

- MDN 103 Early Hints — https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Status/103
- MDN Content-Encoding — https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Content-Encoding
- caniuse zstd — https://caniuse.com/zstd
- Cloudflare Radar — https://radar.cloudflare.com/adoption-and-usage
- Chrome: Removing HTTP/2 Server Push — https://developer.chrome.com/blog/removing-push
- Firefox 132 Release Notes — https://www.mozilla.org/en-US/firefox/132.0/releasenotes/
- nginx ngx_http_v3_module — https://nginx.org/en/docs/http/ngx_http_v3_module.html
- nginx ngx_http_v2_module — https://nginx.org/en/docs/http/ngx_http_v2_module.html
- Jake Archibald: HTTP/2 push is tougher than I thought — https://jakearchibald.com/2017/h2-push-tougher-than-i-thought/
- Google QUIC paper — https://research.google/pubs/pub46186/

采用率口径说明：Cloudflare Radar 的 [Adoption & Usage](https://radar.cloudflare.com/adoption-and-usage) 图表（HTTP/1.x vs HTTP/2 vs HTTP/3，2026-07-01 至 2026-09-30）显示 HTTP/3 约占请求的 20%、HTTP/2 约 51%、HTTP/1.x 约 27%。这是 Cloudflare 边缘请求口径，不是全网，不能外推到内网或 API。

---

## 10. 附：一页速记

| 问题 | 一句话答案 |
| --- | --- |
| 1.1 的核心改进 | 持久连接 + `Host` + 分块传输 + 缓存头 |
| 管道化为什么失败 | 响应必须按序、代理不兼容、重试语义不清 |
| h2 的核心 | 二进制分帧、流 ID、多路复用、HPACK |
| h2 解决什么 HOL | 应用层；TCP 层 HOL 仍在 |
| h2 帧头 | 9 字节：Length 24 + Type 8 + Flags 8 + R 1 + Stream ID 31 |
| HPACK 三件套 | 静态表 61 项、动态表默认 4096、Huffman |
| 推送现状 | Chrome 106 / Firefox 132 移除；RFC 9113 只说难用，未标废弃 |
| 连接合并条件 | 同 IP、证书 SAN 覆盖、服务器权威、同端口 |
| h3 的核心 | HTTP 语义 + QUIC，流级可靠、1 RTT/0 RTT |
| 0-RTT 风险 | 可重放、前向安全弱；只用于安全方法，425 兜底 |
| QPACK 权衡 | 独立编解码流 + 有限 blocked streams |
| h3 发现 | Alt-Svc、HTTPS RR、ALPN `h3` |
| 该不该上 h2 | 高并发、多资源、可控中间设备时值得 |
| 该不该上 h3 | 移动端/跨国/丢包链路值得；UDP 不通则回退 |
| 最该记住的一句 | h2 拆应用层 HOL，h3 拆传输层 HOL，拥塞控制仍在连接级 |

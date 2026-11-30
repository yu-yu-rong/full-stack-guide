# 实时通信：WebSocket、SSE 与长轮询选型

> 一句话概括：实时通信的选型不是「谁的协议更先进」，而是先判断数据方向、延迟要求和部署链路，再用最小的机制满足它——大量号称「必须上 WebSocket」的需求其实 SSE 就够了；而真正需要 WebSocket 的场景，难点从来不在握手，而在连接生命周期、水平扩展与安全。

预计阅读时间：大约 65 分钟

所属主题：[计算机网络常见面试题总结](summary.md)

本文以 RFC 6455（WebSocket）、WHATWG HTML Living Standard 的 Server-Sent Events 章节、HTTP/3 上的 WebTransport 为协议基线，浏览器与服务端实现状态以 2026 年 11 月为准；示例代码运行于 Node.js 22+（`ws` 8.x），Spring 只给关键 API 签名。

---

## 0. 阅读路线

| 读者 | 建议章节 | 关注点 |
| --- | --- | --- |
| 初级 / 刚接触实时需求 | 1、2、3.1~3.3、4.1~4.3 | 三种方案各自解决什么问题，什么时候用哪个 |
| 中级 / 日常开发 | 3.4~3.6、4.4~4.8、5 全部 | 协议格式、握手、帧、连接生命周期 |
| 高级 / 准备面试 | 5.3~5.7、6、7、8 | 弱网重连、容量估算、水平扩展与安全 |
| 选型 / 架构 | 1.2、9 全部、10 | 决策树、代价核算、反模式 |

目录：

1. 先分类，再选型
2. 轮询与长轮询
3. SSE：用 HTTP 做单向推送
4. WebSocket：握手、帧与关闭
5. 连接生命周期工程化
6. 水平扩展
7. 安全
8. WebTransport 与未来
9. 选型与边界
10. 高频追问集
11. 参考资料
12. 附：一页速记

---

## 1. 先分类，再选型

### 1.1 三类实时需求

**结论**：实时需求按「方向 + 延迟 + 频率」分三类，方案几乎是被需求本身决定的，不是被技术偏好决定的。

| 类型 | 典型场景 | 数据方向 | 延迟预期 | 消息频率 | 首选 |
| --- | --- | --- | --- | --- | --- |
| 服务端推送 | 站内通知、行情快照、任务进度、他人光标广播（上行另走通道） | S→C 单向 | 100 ms ~ 1 s | 低到中 | SSE |
| 双向低延迟 | 聊天、多人游戏、远程控制、协同编辑 | C↔S 双向 | < 100 ms | 高 | WebSocket |
| 流式输出 | LLM token 流、构建日志、`tail -f` 式日志 | S→C 单向、持续 | 首字节低、持续吞吐 | 高 | SSE 或 `fetch` 流 |

三者对连接的要求完全不同：通知只需要「服务器能主动说话」；聊天需要「双方随时说话且顺序可控」；流式输出需要「一条不会被打断的长响应」。把它们混为一谈，就会得到「用 WebSocket 推通知」这种成本高、收益低的方案。选型前只需回答三个问题：客户端要高频上行吗？消息是二进制且量大吗？链路上有会缓冲或掐断长连接的组件吗？

### 1.2 选型矩阵

| 方案 | 方向 | 底层 | 单条消息额外开销 | 自动重连 | 二进制 | 代理/CDN 友好度 | 典型场景 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 短轮询 | 请求-响应 | HTTP | 每次数百字节头部 | 无需 | 支持 | 最好 | 低频状态查询、兜底 |
| 长轮询 | 请求-响应、服务端挂起 | HTTP | 每次数百字节头部 | 需自实现 | 支持 | 好 | 老旧代理环境兜底 |
| SSE | 单向 S→C | HTTP/1.1 或 HTTP/2 | 约 10 字节 + 字段名 | 浏览器内建 | 仅 UTF-8 文本 | 好，需关缓冲 | 通知、进度、LLM 流 |
| WebSocket | 双向 | TCP + HTTP Upgrade | 典型 2~6 字节帧头 | 需自实现 | 支持 | 需网关支持 Upgrade | 聊天、游戏、协同 |
| WebTransport | 双向多流 + 不可靠数据报 | HTTP/3 over QUIC | 帧头 + QUIC 开销 | 需自实现 | 支持 | 差，需端到端 HTTP/3 | 云游戏、实时音视频辅助通道 |

**边界**：这张表只在「浏览器 + 公网 + 常规网关」的前提下成立。App 原生端、内网 gRPC streaming、IoT 的 MQTT 各有自己的最优解，不要硬套。

---

## 2. 轮询与长轮询

### 2.1 短轮询：用请求频率换实时性

**结论**：短轮询实现成本最低，但它把「实时性」直接换算成「请求量」，客户端规模一上来就是纯粹的浪费。

**机制**：客户端每隔 T 秒发一次普通 HTTP 请求，服务端立即返回当前状态，没有新数据就返回空结果。请求量估算很直接：`QPS ≈ N / T`。100 万客户端、5 秒轮询就是 20 万 QPS；如果事件平均每分钟才一条，九成以上的请求是空响应。每次请求还要重复携带 Cookie、UA、`Authorization`，移动网络下这些字节并不便宜。

**边界与代价**：

- 空转成本：绝大多数请求没有数据，仍要走完 TLS 记录层、路由、鉴权、日志。
- 实时性上限：最坏延迟接近 T，想更快只能提高频率，成本线性上升。
- 连接复用压力：高频短请求占用 HTTP/1.1 的 6 连接配额，挤占页面其他资源。
- 服务端无状态：这是它唯一的优点，任何节点都能处理，扩容简单。

短轮询真正合适的场景是「状态变化很慢、可容忍分钟级延迟」：配置变更检查、低频任务状态、客户端兜底降级。

### 2.2 长轮询：把等待放到服务端

**结论**：长轮询是短轮询的改良版——请求发出后服务端不立即返回，而是挂起连接，直到有数据或超时才响应；客户端收到响应后立刻发起下一次请求。语义上仍是请求-响应，但空转从客户端搬到了服务端。

```mermaid
sequenceDiagram
    participant C as 客户端
    participant S as 服务端
    C->>S: GET /poll?since=1041
    Note over S: 无新事件时挂起连接
    S-->>C: 200 返回事件 1042
    C->>S: GET /poll?since=1042
    Note over S: 挂起直到超时
    S-->>C: 204 无新事件
    C->>S: 立即重新发起下一次
```

这就是 2006 年前后被称作 Comet 的模式（另一支是「流式 Comet」，即今天的 SSE 雏形），曾支撑过 Gmail Chat 这类产品，因为当年浏览器没有更好的选择。

**边界与代价**：

- 每次循环仍有完整 HTTP 头部。100 万连接、30 秒超时，仅「重新挂起」就是约 3.3 万 QPS 的纯开销。
- 服务端要持有挂起请求。thread-per-request 模型下，1 万个挂起请求就是 1 万个线程，栈内存直接把机器压垮；必须用异步 Servlet、Reactive 或事件循环。
- 超时必须小于链路超时。服务端挂起 90 秒而 ALB 空闲超时 60 秒，客户端只会看到 504，且分不清「没数据」和「链路断了」。
- 消息可能丢在两次请求之间。必须带 `since` 游标，服务端保留一段事件历史，否则断线期间的事件永久丢失。

常见组件的默认超时可以直接拿来做上限参考：

| 组件 | 默认超时 | 备注 |
| --- | --- | --- |
| Nginx `proxy_read_timeout` | 60 s | 建议显式调大，或让服务端先返回 |
| AWS ALB idle timeout | 60 s | 可调至 4000 s，但客户端未必等得住 |
| AWS API Gateway REST | 29 s | 硬上限，长轮询必须小于它 |
| 家用 NAT 的 TCP 映射 | 5~30 min | 移动网络更短，空闲连接会被静默回收 |

**实践**：今天还用的长轮询应定位成「兜底通道」——主通道用 SSE 或 WebSocket，检测到 Upgrade 被代理阻断时降级。超时设 20~25 秒，服务端返回 `204 No Content`，客户端加 200~500 ms 抖动后重发，避免所有客户端在同一毫秒重新集结。

---

## 3. SSE：用 HTTP 做单向推送

### 3.1 结论

**结论**：SSE 是「一条永不结束的 HTTP 响应」，服务端以 `text/event-stream` 格式持续写入事件，浏览器用 `EventSource` 解析，并内建自动重连与 `Last-Event-ID` 断点续传。它把实时推送退化成了普通 HTTP，因此在鉴权、日志、CDN、可观测性上几乎零成本。

### 3.2 线上格式

```http
HTTP/1.1 200 OK
Content-Type: text/event-stream; charset=utf-8
Cache-Control: no-cache, no-transform
X-Accel-Buffering: no

retry: 3000

: 这是一行注释，用作心跳，客户端会忽略
id: 1041
event: price
data: {"symbol":"BTCUSDT","price":"91234.50"}

```

字段只有四个，加一种注释行：

| 行 | 含义 | 细节 |
| --- | --- | --- |
| `data: 内容` | 事件数据 | 多行 `data` 用 `\n` 拼接；末尾换行在派发时去掉 |
| `event: 名称` | 事件类型 | 缺省为 `message`，决定触发哪个 `addEventListener` |
| `id: 值` | 事件 ID | 更新「last event ID」，重连时作为 `Last-Event-ID` 请求头发送 |
| `retry: 毫秒` | 重连间隔 | 只接受纯数字；过小的值浏览器可能忽略 |
| `: 注释` | 忽略 | 心跳的标准做法，防止代理按空闲超时断链 |
| 空行 | 派发事件 | 没有 `data` 的事件不会派发 |

解析规则里容易踩的坑：行结束符可以是 `\r\n`、`\n` 或 `\r`，服务端统一用 `\n` 最省事；字段名与值之间第一个冒号后的一个空格会被去掉；`data` 缓冲区为空时空行不产生事件，所以心跳必须用注释行而不能只发空行；`id` 的值不能包含换行，含 NUL 时该字段被忽略；响应不能有 `Content-Length`，也不能被压缩中间件攒批，否则「流」会变成「一次性响应」。

### 3.3 EventSource API

```js
// 浏览器原生 EventSource，所有现代浏览器自 2020 年起可用
const es = new EventSource('/api/events', { withCredentials: true });
es.addEventListener('price', (e) => render(JSON.parse(e.data)));  // e.data 永远是字符串
es.onerror = () => {
  // readyState: 0 CONNECTING 表示浏览器正在自动重连；2 CLOSED 表示已放弃
  if (es.readyState === EventSource.CLOSED) scheduleManualRecovery();
};
```

| 能力 | EventSource | 说明 |
| --- | --- | --- |
| 自定义请求头 | 不支持 | 不能带 `Authorization`，鉴权只能靠 Cookie 或 URL 票据 |
| 请求方法 | 只有 GET | 客户端要发数据只能另发 POST |
| 断线重连 | 内建 | 默认延迟由浏览器决定，通常约 3 秒，不要依赖精确值；重连细节见 3.4 |
| 二进制 | 不支持 | 只能 UTF-8 文本，二进制要 Base64，体积膨胀约 33% |
| 跨域 | 标准 CORS | 带 Cookie 时 `Access-Control-Allow-Origin` 不能用 `*` |

如果一定要自定义头（比如 Bearer Token），两条路：改用 `fetch` + `ReadableStream` 自己解析 SSE 格式（自动重连、`Last-Event-ID` 全部要自己实现）；或者「HTTP 接口换一次性票据，SSE 用票据换连接」。

### 3.4 自动重连与 Last-Event-ID

**机制**：连接断开后，浏览器等待 `retry` 指定的时间（未指定则用实现默认值）重新发起 GET，并附带 `Last-Event-ID: <最后收到的事件 id>`，服务端据此从该 ID 之后回放事件。

这条机制要真正生效，服务端必须做三件事：给每个事件分配单调递增、可比较的 ID；保留最近一段事件历史，窗口要大于最长可能的断线时间；识别 `Last-Event-ID` 并回放，如果 ID 太旧、超出窗口，返回一个 `reset` 事件让客户端全量同步，而不是静默跳过。常见错误是「只发 `id` 不存历史」：断线 30 秒后重连，服务端从当前状态继续推，中间事件永久丢失，而客户端毫不知情。

### 3.5 服务端实现

Node.js 22+ 原生 `http` 模块：

```js
// sse.mjs — Node.js 22+
import { createServer } from 'node:http';
const clients = new Set();
let seq = 0;
const backlog = [];                      // 生产环境换成 Redis Stream 或数据库
createServer((req, res) => {
  if (req.url !== '/events') return res.writeHead(404).end();
  res.writeHead(200, {
    'Content-Type': 'text/event-stream; charset=utf-8',
    'Cache-Control': 'no-cache, no-transform',
    'X-Accel-Buffering': 'no',           // 让 Nginx 不要缓冲这条响应
  });
  res.flushHeaders();
  const lastId = Number(req.headers['last-event-id'] ?? 0);
  for (const e of backlog) if (e.id > lastId) res.write(serialize(e));
  clients.add(res);
  const ping = setInterval(() => res.write(': ping\n\n'), 15_000);
  req.on('close', () => { clearInterval(ping); clients.delete(res); });
}).listen(8080);

const serialize = (e) => `id: ${e.id}\nevent: ${e.type}\ndata: ${JSON.stringify(e.data)}\n\n`;

function publish(type, data) {
  const e = { id: ++seq, type, data };
  backlog.push(e);
  if (backlog.length > 10_000) backlog.shift();
  for (const res of clients) res.write(serialize(e));  // false 表示缓冲已满，需处理慢消费者
}
```

Spring Framework 6.2 / Spring Boot 3.5 的关键 API：`SseEmitter(Long timeout)`、`send(SseEventBuilder)`、`onTimeout(Runnable)`、`onCompletion(Runnable)`、`onError(Consumer<Throwable>)`、`complete()`。构造器参数是超时毫秒数，不传时取 MVC 异步配置默认值，未配置则取容器默认值（Tomcat 常见 30 秒），建议显式设置；推送用 `SseEmitter.event().id(...).name("price").reconnectTime(3000).data(payload, MediaType.APPLICATION_JSON)`，`id`/`name` 分别对应 SSE 的 `id`/`event` 字段。

### 3.6 边界与代价

| 限制 | 具体表现 | 缓解 |
| --- | --- | --- |
| 单向 | 客户端无法在同一条连接上发消息 | 另发 POST；或改用 WebSocket |
| 仅 UTF-8 文本 | 二进制需 Base64，膨胀 33% | 用 WebSocket 或 WebTransport |
| HTTP/1.1 每域 6 连接 | 6 个标签页就把同域配额占满，第 7 个页面资源被排队 | 上 HTTP/2；SharedWorker 复用单连接；子域分片 |
| 代理缓冲 | 事件攒成一批才到达，实时性消失 | `X-Accel-Buffering: no`；Nginx `proxy_buffering off`；每次写完 flush |
| 压缩缓冲 | gzip 中间件等缓冲区满才输出 | 对事件流禁用压缩，或 `no-transform` |
| 连接即文件描述符 | 每个客户端一条长连接 | 异步 IO；调整 `ulimit -n`；纳入容量规划 |

关于 6 连接限制要说准确：这是浏览器对 **HTTP/1.1 同源并发连接**的限制（Chrome/Firefox 均为 6），SSE 会占用其中一格，且**跨标签页共享**；两家都把「SSE 不单独放宽」标记为 Won't fix。切到 HTTP/2 后，限制变成协商的并发流上限，主流实现默认约 100（Chrome 100，Nginx 1.25+ 默认 128），问题基本消失——前提是整条链路真的协商到了 h2，用 DevTools 的 Protocol 列或 `curl --http2 -I` 确认，别假设。

工程上还有几条：心跳 15~30 秒一次，必须小于链路上最短的空闲超时；事件 ID 保留窗口要覆盖最长断线时间，超出时显式通知客户端全量刷新；单条事件不要超过几十 KB。

**追问：SSE 和 WebSocket 的协议开销差多少？** SSE 每条事件约 10 字节字段开销（`data: ` 加空行）再叠加分块传输的块头，WebSocket 典型为 2~6 字节帧头。差距真实存在，但移动网络下两者的瓶颈通常都是 RTT 和弱网重传，而不是这几个字节。

---

## 4. WebSocket：握手、帧与关闭

### 4.1 结论

**结论**：WebSocket 用一个 HTTP/1.1 Upgrade 请求把同一条 TCP 连接「过户」给一个独立的二进制帧协议，此后双向、全双工、无 HTTP 头开销。它解决的是「双向、低延迟、高频」这一档需求，代价是连接变成有状态资源，重连、鉴权、扩展、安全全部要自己做。

### 4.2 握手：从 HTTP 到 WebSocket

**机制**：客户端发一个带 `Upgrade` 的 GET，服务端返回 `101 Switching Protocols`，此后这条 TCP 连接上跑的不再是 HTTP，而是 WebSocket 帧。

```mermaid
sequenceDiagram
    participant B as 浏览器
    participant S as 服务端
    B->>S: GET /chat 带 Upgrade websocket
    S-->>B: 101 Switching Protocols
    Note over B,S: 同一 TCP 连接切换为 WebSocket 帧
    B->>S: 文本帧 客户端必须掩码
    S-->>B: 文本帧 服务端不得掩码
    B->>S: Close 帧 1000
    S-->>B: Close 帧 1000
    Note over B,S: 双向 Close 后关闭 TCP
```

```http
GET /chat?since=1041 HTTP/1.1
Host: api.example.com
Upgrade: websocket
Connection: Upgrade
Sec-WebSocket-Key: dGhlIHNhbXBsZSBub25jZQ==
Sec-WebSocket-Version: 13
Sec-WebSocket-Protocol: chat.v1
Origin: https://app.example.com
Cookie: session=...
```

```http
HTTP/1.1 101 Switching Protocols
Upgrade: websocket
Connection: Upgrade
Sec-WebSocket-Accept: s3pPLMBiTxaQ9kYGzzhZRbK+xOo=
Sec-WebSocket-Protocol: chat.v1
```

| 头部 | 作用 | 校验要点 |
| --- | --- | --- |
| `Upgrade: websocket` | 声明要切换的协议 | 大小写不敏感，值必须是 `websocket` |
| `Connection: Upgrade` | hop-by-hop 声明 | 可能含多个 token，需按逗号拆分后判断 |
| `Sec-WebSocket-Key` | 16 字节随机数的 Base64 | 客户端生成，服务端不回显原值 |
| `Sec-WebSocket-Version: 13` | 协议版本 | 不支持时返回 426 并附支持版本列表 |
| `Sec-WebSocket-Protocol` | 子协议协商 | 服务端只能从客户端列表里选一个，或干脆不选 |
| `Origin` | 浏览器自动携带的来源 | **服务端必须校验**，这是防 CSWSH 的第一道门 |

`Sec-WebSocket-Accept` 只有三步：Key 拼上固定 GUID `258EAFA5-E914-47DA-95CA-C5AB0DC85B11`，SHA-1，Base64。用 RFC 6455 的示例值验证，输出应为 `s3pPLMBiTxaQ9kYGzzhZRbK+xOo=`。

```js
import { createHash } from 'node:crypto';
const GUID = '258EAFA5-E914-47DA-95CA-C5AB0DC85B11';
const accept = createHash('sha1')
  .update('dGhlIHNhbXBsZSBub25jZQ==' + GUID)
  .digest('base64');
```

这个 Key 不用于保密或鉴权，主要作用是证明服务端确实理解并接受了 WebSocket 握手，而不是一个只会回 101 的通用端点；固定 GUID 让这套计算不能被随意复用为其他协议的握手。次要效果是降低缓存代理误判 101 的风险。

**边界**：握手失败仍走 HTTP 语义——401/403 鉴权失败、404 路径不存在、426 版本不支持。浏览器对非 101 的响应只触发 `onerror` + `onclose`，**读不到响应体**，所以别指望返回一段可读的错误 JSON。

### 4.3 帧格式

**机制**：典型小消息的帧头为 2~6 字节（服务端 2 字节，客户端另加 4 字节掩码键）；客户端掩码且负载长度用 64 位表示时最长 14 字节。

```text
 0                   1                   2                   3
 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1
+-+-+-+-+-------+-+-------------+-------------------------------+
|F|R|R|R| opcode|M| Payload len |    Extended payload length    |
|I|S|S|S|  (4)  |A|     (7)     |          (16/64)              |
|N|V|V|V|       |S|             |  当长度字段为 126 或 127 时   |
| |1|2|3|       |K|             |                               |
+-+-+-+-+-------+-+-------------+ - - - - - - - - - - - - - - - +
|     Extended payload length continued if len == 127           |
+ - - - - - - - - - - - - - - - +-------------------------------+
|                               | Masking-key if MASK set to 1  |
+-------------------------------+-------------------------------+
| Masking-key continued         |          Payload Data         |
+-------------------------------- - - - - - - - - - - - - - - - +
```

| 字段 | 位宽 | 规则 |
| --- | --- | --- |
| FIN | 1 | 1 表示消息最后一帧；分片消息只有末帧置 1 |
| RSV1~RSV3 | 3 | 扩展专用；未协商扩展时必须为 0，否则以 1002 关闭 |
| opcode | 4 | `0x0` 续帧、`0x1` 文本、`0x2` 二进制、`0x8` Close、`0x9` Ping、`0xA` Pong |
| MASK | 1 | 客户端→服务端必须为 1；服务端→客户端必须为 0 |
| Payload len | 7 | 0~125 直接表示；126 后跟 16 位长度；127 后跟 64 位长度 |
| Extended length | 16 或 64 | 64 位长度的最高位必须为 0 |
| Masking-key | 32 | 仅 MASK=1 时存在，4 字节随机数 |
| Payload | 变长 | 文本必须是合法 UTF-8，否则以 1007 关闭 |

长度分三档是因为 7 位只能表示 0~127，其中 126、127 被留作转义标记，避免和真实长度混淆。小于 126 字节的负载最省：一个 20 字节的 JSON 消息，服务端到客户端总共只花 2 字节帧头。

**掩码算法**是逐字节异或：`masked[i] = payload[i] XOR key[i mod 4]`。以 RFC 6455 的示例验证：`"Hello"` 的字节是 `48 65 6c 6c 6f`，掩码键 `37 fa 21 3d`，逐字节异或得到 `7f 9f 4d 51 58`。服务端做同样的异或即可还原，异或的对称性让编解码共用一个函数。扩展方面，permessage-deflate（RFC 7692）能显著降低文本带宽，但每连接要维护压缩上下文，且把攻击者可控数据与敏感数据混压会带来 BREACH 类风险；行情、聊天这类高频小消息通常不值得开。

### 4.4 分片与控制帧

**分片**：一条消息可以拆成「首帧 + 若干续帧 + 末帧」，首帧 opcode 是 `0x1` 或 `0x2`，后续帧 opcode 为 `0x0`，只有末帧 FIN=1。它的意义是让发送方不必把大消息完整缓冲在内存里，也可以在多路消息之间穿插；但接收方仍要重组整条消息，所以分片改善的是发送端内存，不是接收端。

**控制帧**的规则是硬性的，违反直接断连：opcode 必须是 `0x8`、`0x9`、`0xA` 之一；FIN 必须为 1，**控制帧不能分片**；负载必须 ≤ 125 字节，且不计入分片消息的长度统计；控制帧可以插在分片消息中间，接收方必须能处理这种穿插。收到 Ping 必须尽快回一个负载相同的 Pong；浏览器不暴露 Ping/Pong 的 JS API，收到 Ping 时由浏览器自动回 Pong，所以前端无法用 Ping 探测服务端，只能用应用层消息。

### 4.5 关闭码

关闭帧的负载是「2 字节状态码 + 可选 UTF-8 原因」，总长不超过 125 字节。

| 码 | 含义 | 是否可重连 |
| --- | --- | --- |
| 1000 | Normal Closure，正常关闭 | 通常不重连 |
| 1001 | Going Away，端点离开（页面卸载、服务端下线） | 可重连 |
| 1002 / 1003 | Protocol Error / Unsupported Data，协议错误或数据类型不支持 | 不重连，先修 bug |
| 1006 | Abnormal Closure，异常关闭 | **不会出现在线路上**，由本地 API 合成 |
| 1007~1010 | Payload 非法、策略拒绝、消息过大、强制扩展缺失 | 不重连 |
| 1011~1014 | 内部错误、服务重启、过载、网关错误 | 均可重连，1012~1014 需退避 |
| 1015 | TLS Handshake，TLS 握手失败 | **不会出现在线路上** |
| 3000~3999 | 由库/框架注册 | 自定义 |
| 4000~4999 | 私有使用 | 自定义，如 4001 表示票据过期 |

实践约定：`1000` 和 `1008` 不自动重连，`1001`/`1012`/`1013`/`1014` 必须重连，`4000~4999` 由业务定义并写进协议文档。`1005`（未提供状态码）与 `1006` 是本地合成码，服务端把它们写进 Close 帧属于协议错误。

### 4.6 为什么客户端必须掩码

**结论**：掩码不是为了加密，而是为了打断「攻击者可控的字节序列」在中间代理上被误认为 HTTP 请求的可能。

**机制**：早期草案允许客户端发送任意字节。攻击者可以构造一个合法 WebSocket 帧，其负载恰好是 `GET /admin HTTP/1.1\r\n...`，再通过一个不理解 WebSocket、只做透明转发的代理，让这段字节被当成新的 HTTP 请求，从而污染缓存或绕过同源策略。强制客户端对每帧使用**不可预测的随机掩码**后，攻击者无法控制线路上出现的字节，这种「协议混淆」攻击就失效了。

**为什么只要求客户端**：服务端可信；服务端到客户端方向如果也掩码，会让服务端为每个连接多做一次全量异或，成本高而收益为零。掩码防的是「客户端借代理攻击第三方」，所以只在不可信的一侧强制。掩码强度依赖随机源，用递增计数器或固定值属于实现缺陷；掩码也不能替代 TLS——`ws://` 在公网就是明文。

### 4.7 与 HTTP/2、HTTP/3 的关系

WebSocket 最初为 HTTP/1.1 设计，握手依赖 `Upgrade`。HTTP/2 没有 `Upgrade` 机制（`Connection` 头在 H2 中被禁止），于是 RFC 8441 定义了「扩展 CONNECT」：在一条 H2 流上发 `CONNECT`，带 `:protocol: websocket` 伪首部，服务端用 `SETTINGS_ENABLE_CONNECT_PROTOCOL` 宣告支持。RFC 9220 把同样的机制搬到 HTTP/3。

| 维度 | HTTP/1.1 Upgrade | RFC 8441 over HTTP/2 | RFC 9220 over HTTP/3 |
| --- | --- | --- | --- |
| 握手 | `GET` + `Upgrade: websocket` | `CONNECT` + `:protocol: websocket` | 同 H2，使用 H3 SETTINGS |
| 连接占用 | 独占一条 TCP | 共享 H2 连接中的一个流 | 共享 H3 连接中的一个流 |
| 多路复用 | 无 | 有，多个 WS 共享一条 TCP | 有，且无 TCP 层队头阻塞 |
| 浏览器支持 | 全部现代浏览器 | Chrome/Edge 自 91 起；Firefox 128 起默认启用，可用 `network.http.http2.websockets` 关闭；Safari 未见实现 | 截至 2026 年 11 月无生产实现 |
| 部署现状 | 通用 | 需服务端与每一跳网关同时支持 | 基本不可用 |

**实际部署现状**：即使浏览器支持，是否真的走 H2 还取决于服务端是否宣告 `SETTINGS_ENABLE_CONNECT_PROTOCOL`，以及中间的 Nginx/Envoy/ALB 是否转发扩展 CONNECT。绝大多数线上部署仍是 HTTP/1.1 Upgrade——这也意味着「WebSocket 不吃 HTTP/2 连接数配额」这个直觉在多数情况下成立：它是一条独立的 TCP 连接。

对 HTTP/3 要泼一盆冷水：RFC 9220 在 2022 年就发布了，但截至 2026 年 11 月没有主流浏览器或 Web 服务器提供生产实现，Chrome 仍停留在 Intent to Prototype 阶段。所以「WebSocket over HTTP/3」目前只能写在架构演进备选里，不能写进排期。

### 4.8 可运行示例

浏览器端（原生 API，无依赖；完整重连骨架见 5.3）：

```js
const ws = new WebSocket('wss://api.example.com/ws?since=1041', ['chat.v1']);
ws.binaryType = 'arraybuffer';                 // 二进制以 ArrayBuffer 交付，默认是 Blob
ws.onopen = () => ws.send(JSON.stringify({ type: 'hello', room: 'r1' }));
ws.onmessage = (e) => {
  if (typeof e.data === 'string') handleJson(JSON.parse(e.data));
  else handleBinary(new Uint8Array(e.data));
};
ws.onclose = (e) => console.log('closed', e.code, e.reason, e.wasClean);
```

服务端（Node.js 22+，`ws` 8.x），含 Origin 校验、心跳与消息大小限制：

```js
// server.mjs — Node.js 22+ / ws 8.x
import { createServer } from 'node:http';
import { WebSocketServer } from 'ws';
const server = createServer();
const wss = new WebSocketServer({ noServer: true, maxPayload: 64 * 1024 });

server.on('upgrade', (req, socket, head) => {
  const user = req.headers.origin === 'https://app.example.com'
    && verifyTicket(new URL(req.url, 'http://x').searchParams.get('ticket'));
  if (!user) { socket.write('HTTP/1.1 403 Forbidden\r\n\r\n'); return socket.destroy(); }
  wss.handleUpgrade(req, socket, head, (ws) => { ws.user = user; wss.emit('connection', ws, req); });
});

wss.on('connection', (ws) => {
  ws.isAlive = true;
  ws.on('pong', () => { ws.isAlive = true; });
  ws.on('message', (data, isBinary) => {
    if (!isBinary && data.length > 4096) return ws.close(1009, 'too big');
    handle(data, ws);
  });
  ws.on('error', () => ws.terminate());
});

// 每 30 秒一轮：上一轮没回 Pong 的，判定为半开连接
const heartbeat = setInterval(() => {
  for (const ws of wss.clients) {
    if (!ws.isAlive) { ws.terminate(); continue; }
    ws.isAlive = false;
    ws.ping();
  }
}, 30_000);
wss.on('close', () => clearInterval(heartbeat));

server.listen(8080);
```

`maxPayload` 是应用层第一道防线：超过限制的帧会被库直接以 1009 关闭，避免一个 2 GB 的消息把进程内存打爆。注意 Node 内置的 `WebSocket` 只是**客户端**，服务端仍然需要 `ws` 这类库。

---

## 5. 连接生命周期工程化

### 5.1 鉴权

**结论**：WebSocket 握手是普通 HTTP 请求，但浏览器的 WebSocket API 不能设置自定义头，鉴权方案要在安全性与可实现性之间取舍。

| 方案 | 做法 | 优点 | 风险 |
| --- | --- | --- | --- |
| Cookie + Origin 校验 | 复用现有会话 Cookie | 浏览器自动携带，前端零改动 | 必须校验 Origin；受 SameSite 限制 |
| URL query token | `wss://host/ws?token=...` | 简单，EventSource 也能用 | 进访问日志、代理日志、浏览器历史 |
| 首帧 Token | 连上后 N 秒内发 `auth` 消息 | 不暴露在 URL | 鉴权前已占用连接资源，需状态机与超时 |
| 一次性票据 | HTTP 接口换 ticket，握手带 ticket | 泄露后很快失效，可绑定 IP/UA | 多一次往返，票据要短 TTL 且单次消费 |

推荐组合：**短时票据 + Origin 白名单 + Cookie 兜底**。票据一次即焚，TTL 30~60 秒；Origin 校验在网关和业务层各做一次，防止某一层被绕过。

**追问：为什么不能只靠 Cookie？** WebSocket 不受同源策略和 CORS 约束，攻击者页面可以直接 `new WebSocket('wss://victim.com/ws')`，浏览器会带上受害者的 Cookie——这就是 CSWSH。Origin 校验是必须的，Cookie 只是身份载体。

### 5.2 心跳与半开连接

**结论**：TCP keepalive 默认 2 小时才探测一次，而 NAT、负载均衡、移动网络的空闲回收通常在几十秒到几分钟，所以必须自己做心跳。

| 层次 | 做法 | 作用 | 局限 |
| --- | --- | --- | --- |
| 协议层 Ping/Pong | 服务端定时 `ws.ping()`，浏览器自动回 Pong | 探测 TCP 是否还活、刷新链路空闲计时 | 前端拿不到事件，无法参与判活 |
| 应用层心跳 | 双方互发 `{type:"ping"}` / `{type:"pong"}` | 可携带时间戳、序号，前端可据此判断卡顿 | 多一条业务消息，需要协议约定 |

典型配置：服务端每 25~30 秒 Ping 一次，连续两轮没有 Pong 就 `terminate()`；应用层心跳每 15~20 秒一次，客户端超过 2 个周期没收到任何消息就主动重连。间隔必须小于链路上最短的空闲超时——ALB 默认 60 秒、Nginx `proxy_read_timeout` 默认 60 秒、家用 NAT 常见 300 秒。

**边界**：心跳能发现「连接已死」，但发现不了「连接还活、业务已卡」。后者要靠序号与延迟指标：心跳正常而消息序号长时间不前进，说明服务端消费侧出了问题，应该告警而不是重连。

### 5.3 断线重连

**结论**：重连必须是指数退避 + 随机抖动，否则一次服务端重启会让百万客户端在同一秒内重新握手，把刚起来的服务再打挂。

```mermaid
flowchart TD
    A[连接断开] --> B{关闭码是否可重试}
    B -->|1000 或 1008| C[停止重连并提示用户]
    B -->|其他| D[计算退避并加入抖动]
    D --> F[等待定时器]
    F --> G[发起握手]
    G --> H{握手成功}
    H -->|是| I[重置重试计数]
    H -->|否| D
```

推荐公式（full jitter 的变体）：`delay = random(0.5, 1.0) * min(cap, base * 2^attempt)`。`base` 取 300~500 ms，`cap` 取 30 秒，`attempt` 在连接成功后清零。第一次重连在 150~500 ms 内，第 8 次以后稳定在 15~30 秒，既不会瞬间打爆服务端，也不会让用户等太久。

```js
// 浏览器端重连骨架：去重、缺口检测、退避都在这里
let attempt = 0, lastSeq = 0, ws;
function connect() {
  ws = new WebSocket(`wss://api.example.com/ws?since=${lastSeq}`);
  ws.onopen = () => { attempt = 0; };
  ws.onmessage = (e) => {
    const msg = JSON.parse(e.data);
    if (msg.seq <= lastSeq) return;          // 重复投递，丢弃
    if (msg.seq > lastSeq + 1) resync();     // 中间有缺口，触发全量同步
    lastSeq = msg.seq;
    dispatch(msg);
  };
  ws.onclose = (e) => {
    if (e.code === 1000 || e.code === 1008) return;
    const cap = Math.min(30_000, 500 * 2 ** attempt++);
    setTimeout(connect, cap / 2 + Math.random() * cap / 2);
  };
}
```

**边界**：退避只能削峰，不能消除重连风暴。服务端还要配合：就绪探针摘流后再发 `1012`、给过载节点回 `1013`、握手层做连接速率限制。移动端切网时旧连接可能长时间「假活」，`online` 事件只是提示，不能当作「网络已可用」的事实。

### 5.4 消息去重与顺序

**结论**：TCP 只保证**单条连接内**的字节有序；重连之后是新连接，顺序和完整性都要应用层自己保证。

做法是「每会话单调序号 + 客户端游标 + 服务端回放」：服务端为每个会话（房间、私聊、用户 feed）分配单调递增的 `seq`，随消息一起下发；客户端记住 `lastSeq`，重连时通过 URL 参数或首帧带上 `since=lastSeq`；服务端从 `seq > lastSeq` 开始回放，回放源可以是 Redis Stream、消息表或内存环形缓冲；客户端收到 `seq <= lastSeq` 直接丢弃，收到 `seq > lastSeq + 1` 触发全量同步；上行消息带 `clientMsgId`，服务端按它做幂等，避免「客户端超时重发导致重复」。

**边界**：全局单序号会成为写热点，实践中按会话分片；跨会话的全局顺序本来就没有业务意义，不要为它付出代价。回放窗口要覆盖最长断线时间，超出窗口必须显式告知客户端「历史已截断」，而不是静默从当前开始。

### 5.5 背压

**结论**：实时系统的典型故障不是「连不上」，而是「一个慢消费者把广播循环拖死」。必须给每个连接设置发送缓冲上限，并明确超限后的策略。

| 层 | 观测点 | 超限策略 |
| --- | --- | --- |
| WebSocket | `ws.bufferedAmount`、`socket.writableLength` | 低优先级消息只保留最新一条；单条超过 maxPayload 以 1009 关闭，发送缓冲超过 8 MB 视为过载，以 1013 关闭 |
| SSE | `res.write()` 返回 `false` | 暂停该连接的推送并记录慢消费者；持续为 false 则断开 |
| 广播循环 | 单次 fanout 的总耗时 | 按房间聚合后再发；慢连接移出主循环，异步处理 |

行情类场景有一个天然优势：状态可以合并。客户端积压 1000 条报价没有意义，只保留最新价即可；聊天和指令类消息不能合并，只能堆积或断开。

### 5.6 离线消息与 ACK

**结论**：WebSocket 没有应用层 ACK，TCP 的 ACK 只代表「字节到了内核」，不代表「业务处理了」。要可靠投递，必须自己设计两层确认。

- **送达 ACK**：客户端收到消息后回 `{ack: seq}`，服务端推进该用户的投递游标；未 ACK 的消息在重连后重发。
- **已读回执**：用户真正看到消息后回执，属于业务语义，和送达 ACK 分开存储。
- **离线存储**：用户不在线时写入收件箱（消息表或 Redis Stream），上线后按游标补推，并设置保留上限（如最近 7 天、每会话 1000 条）。

投递语义要对齐：默认做「至少一次」，靠 `seq` 去重达到业务上的「恰好一次效果」；不要声称「恰好一次」，因为网络分区下无法同时保证不重和不丢（参见 [CAP、BASE 与一致性模型](../distributed-systems/cap-and-consistency-models.md)）。

### 5.7 连接数容量估算

**结论**：单机连接数的瓶颈通常不是 CPU，而是内存、文件描述符和内核参数；真正压垮系统的是「重连风暴」和「广播扇出」，不是空闲连接本身。

| 项 | 量级 | 说明 |
| --- | --- | --- |
| 每连接内存 | 10~50 KB | 用户态对象 + 内核读写缓冲 + TLS 会话 |
| 100 万空闲连接 | 10~50 GB | 不含业务状态与消息积压 |
| 文件描述符 | 1 连接 1 个 | `ulimit -n`、`fs.file-max` 要同步调大 |
| 握手与心跳 | 握手 0.5~2 ms/次；心跳 100 万 / 30 s ≈ 3.3 万帧/s | 重连是 CPU 峰值，心跳是持续的 syscall 开销 |
| 广播 | 房间人数 × 消息频率 | 1 万人房间 × 10 条/秒 = 10 万次写/秒 |

粗略估算：`单机连接上限 ≈ min(可用内存 / 每连接内存, fd 上限, 网卡 PPS / 心跳包速率, 可接受的广播扇出)`。现代 Linux + epoll + 异步 IO，32 GB 内存、16 核的机器撑 100 万空闲连接是可行的；但「100 万连接 + 每秒广播」是另一个量级的问题，需要按房间分片、按网关分层。客户端侧还有一个隐形上限：一个公网 IP 经过 NAT 后的可用端口约 6.4 万，所以「100 万客户端在同一个企业 NAT 后面」在协议层就不可能。

**追问：为什么不能只调大 `ulimit -n`？** 文件描述符只是其中一关。`net.core.somaxconn` 管 accept 队列，`net.ipv4.tcp_max_syn_backlog` 管半连接队列，`net.ipv4.ip_local_port_range` 管主动连接端口；任何一个没调，都会在特定阶段失败。调优清单见 [网络排查与调优](network-troubleshooting-and-tuning.md)。

---

## 6. 水平扩展

### 6.1 单机上限与扩展的必要性

单机再强也有天花板：内存决定连接数，网卡决定广播吞吐，重启决定可用性。一旦需要多台，立刻出现三个问题：连接落在哪台、消息如何跨节点、重启时连接怎么办。

### 6.2 三种扩展拓扑

```mermaid
flowchart LR
    C[浏览器] --> LB[四层负载均衡]
    LB --> N1[网关节点 1]
    LB --> N2[网关节点 2]
    N1 --> BUS[(Redis Pub/Sub 或 NATS)]
    N2 --> BUS
    N1 --> MQ[(Kafka 业务事件)]
    N2 --> MQ
```

| 拓扑 | 做法 | 优点 | 代价 |
| --- | --- | --- | --- |
| 粘性会话 | 按用户 ID 哈希到固定节点 | 实现最简单，节点内可直接广播 | 扩容/重启会漂移；热点房间仍集中在单节点 |
| 共享订阅 | 网关无状态，消息经 Redis Pub/Sub 或 NATS 广播 | 任意节点可服务任意用户，扩缩容平滑 | 多一跳延迟；Pub/Sub 不持久，断线期间消息丢失 |
| 消息队列 | 业务事件进 Kafka，网关各自消费 | 可回放、可削峰、天然解耦 | 延迟更高；消费位点与广播语义要自己设计 |

实践组合：**Redis Pub/Sub 做在线广播，Kafka 做业务事件与回放，收件箱表做离线补偿**。注意 Redis Pub/Sub 是「发后即忘」，Redis 7 的分片 Pub/Sub（`SSUBSCRIBE`）能缓解集群下的广播风暴，但不改变不持久的事实；需要可靠回放就换 Redis Stream 或 Kafka。

### 6.3 网关配置

```nginx
location /ws {
    proxy_pass http://ws_backend;
    proxy_http_version 1.1;
    proxy_set_header Upgrade $http_upgrade;
    proxy_set_header Connection "upgrade";
    proxy_read_timeout 3600s;     # 必须大于心跳间隔，否则空闲即断
    proxy_send_timeout 3600s;
    proxy_buffering off;          # WebSocket 不需要缓冲
}
```

Envoy 则用 `upgrade_configs` 声明 WebSocket，并把 `stream_idle_timeout` 设为 0 或大于心跳间隔。常见线上故障是「本地好好的，上了网关 60 秒必断」——九成是 `proxy_read_timeout` 或 `stream_idle_timeout` 没调。

### 6.4 多机房与优雅重启

多机房三原则：用户按 DNS/Anycast 就近接入本地网关，减少 RTT；房间或会话指定一个「归属机房」，同房间消息由归属机房的单写者定序，避免跨机房双写冲突；跨机房只传「已定序的事件」，接收方按 `seq` 去重，归属权转移要有 fencing token，防止旧机房恢复后继续写（参见 [分布式锁](../distributed-systems/distributed-locks.md)）。

优雅重启的顺序错了就会造成「重启即雪崩」：先把就绪探针置为不健康，负载均衡停止分发**新**连接；再向存量连接发送 Close `1012 Service Restart`（或 `1001 Going Away`）；然后等待 drain 窗口（20~30 秒）让客户端完成重连、在途消息写完；最后关闭监听并退出。Kubernetes 下对应 `preStop` 钩子 + `terminationGracePeriodSeconds`，drain 窗口要小于 grace period，否则进程被 SIGKILL，客户端只看到 1006。

---

## 7. 安全

### 7.1 跨站 WebSocket 劫持（CSWSH）

**结论**：WebSocket 握手不受同源策略约束，浏览器会带着目标域的 Cookie 发起连接，但不会做 CORS 预检，也不会限制响应被谁读取。攻击者页面只要 `new WebSocket('wss://victim.com/ws')`，就能用受害者的身份建立连接并收发消息。

**防御**：①校验 `Origin`，白名单精确匹配，不要用 `endsWith` 或正则通配——`https://evil-victim.com` 能骗过 `includes('victim.com')`；②不要只依赖 Cookie，结合一次性票据或 CSRF token，票据绑定会话与来源；③鉴权放在握手阶段，未鉴权的连接 5 秒超时并以 1008 关闭；④敏感写操作仍在业务层做权限校验，不能因为「连接已鉴权」就放行一切。

### 7.2 消息注入、大小与限流

所有入站消息按不可信输入处理：JSON Schema 校验、字段白名单、类型与长度限制；设置 `maxPayload`（如 64 KB）与单连接消息速率上限（令牌桶），超限以 1009 或 1008 关闭；不要用 `eval`、`new Function` 处理消息内容，富文本要按 HTML 转义规则清洗（参见 [HTML 与前端安全](../frontend/html/html-and-security.md)）；广播前做权限过滤，用户只能收到其有权限的房间/租户的消息。

限流维度至少覆盖以下三类：

- 连接速率：每 IP 每秒新建连接数，防握手洪水；并发连接：每用户最大连接数（如 5），防单账号占满资源。
- 消息速率：每连接每秒消息数，防刷屏与放大攻击；订阅数：每连接最多加入的房间数，防「一人订阅全站」。
- 未鉴权连接：5 秒内必须完成鉴权，防匿名占坑。

限流要在网关和业务层各做一次：只做网关会被慢速攻击绕过，只做业务层则洪水已经打进来了。

### 7.3 TLS 与传输安全

公网必须 `wss://`，理由和 HTTPS 相同：防窃听、防篡改、防中间人；`ws://` 只应出现在本机开发或受控内网。TLS 可以在网关终止，但网关到后端如果跨主机，也应加密或走专网。证书与 TLS 版本的选择见 [HTTPS 与 TLS](https-and-tls.md)。

---

## 8. WebTransport 与未来

### 8.1 结论与机制

**结论**：WebTransport 是「HTTP/3 上的多路复用双向传输」，在一个 QUIC 连接上同时提供可靠的多条独立流和不可靠的数据报，补的是 WebSocket 的两个短板：TCP 层队头阻塞、以及「一条连接只有一条有序字节流」。

浏览器先与服务端建立 QUIC + HTTP/3 连接（TLS 1.3，走 UDP），客户端发一个扩展 CONNECT，`:protocol: webtransport`；服务端在 HTTP/3 SETTINGS 里宣告 `SETTINGS_ENABLE_WEBTRANSPORT` 与 `SETTINGS_ENABLE_CONNECT_PROTOCOL`；服务端回 2xx 后，这个请求流变成 WebTransport 会话，双方可在其上开双向流、单向流、发数据报。每条流独立排序，一条流丢包不会阻塞另一条；数据报不重传，适合「过期即无用」的状态同步。

```js
// 浏览器原生 WebTransport；仅安全上下文，且需要服务端支持 HTTP/3
const wt = new WebTransport('https://wt.example.com/session');
await wt.ready;                                       // 会话建立
const dg = wt.datagrams.writable.getWriter();         // 不可靠数据报
await dg.write(new TextEncoder().encode('tick'));
const stream = await wt.createBidirectionalStream();  // 可靠双向流
const w = stream.writable.getWriter();
await w.write(new TextEncoder().encode('hello'));
// 服务端推送的独立流从 wt.incomingUnidirectionalStreams 异步迭代获取
```

关键 API：`ready`、`closed`、`close(info)`、`createBidirectionalStream()`、`createUnidirectionalStream()`、`incomingBidirectionalStreams`、`incomingUnidirectionalStreams`、`datagrams`（`WebTransportDatagramDuplexStream`，含 `maxDatagramSize`）。服务端没有浏览器那样的统一实现，Node 侧常用 `@fails-components/webtransport`，Go 侧有基于 quic-go 的 `webtransport-go`。

### 8.2 与 WebSocket 的对比

| 维度 | WebSocket | WebTransport |
| --- | --- | --- |
| 传输 | TCP，`wss` 可选 | QUIC over UDP，强制 TLS 1.3 |
| 队头阻塞 | 有，单条字节流 | 流之间无，单流内仍有 |
| 消息通道 | 一条有序双向流 | 多条独立流 + 数据报 |
| 不可靠传输 | 无 | 有，数据报不重传 |
| 代理/CDN | 成熟 | 差，需要端到端 HTTP/3 |
| 浏览器 | 全部 | Chrome 97、Firefox 114、Safari 26.4 |
| 服务端生态 | 极成熟 | 早期，库少、网关少 |

### 8.3 标准与支持状态（截至 2026 年 11 月）

- W3C WebTransport API 处于 **Candidate Recommendation Snapshot**（2026 年 7 月 30 日），尚未成为 Recommendation；线上协议 `draft-ietf-webtrans-http3` 仍为 Internet-Draft（2026 年 7 月的 draft-16），在工作组最后呼叫阶段，**尚未成为 RFC**。底层积木 QUIC（RFC 9000）、HTTP/3（RFC 9114）、QUIC 数据报（RFC 9221）、HTTP 数据报（RFC 9297）已是正式 RFC。
- 浏览器：Chrome 97、Edge 97、Firefox 114、Safari 26.4（2026 年 3 月）起默认支持，MDN 已标记为 Baseline 2026；Safari 的加入是「能否面向全量用户」的分水岭。**协议草案仍在变**：不同版本的库可能互不兼容，选型时要锁定服务端库版本，并在每次浏览器大版本更新后回归。

### 8.4 何时值得尝试

适合：云游戏/云渲染的输入通道、实时音视频的辅助数据、需要「可靠流 + 不可靠状态」并存的场景、对队头阻塞敏感的大规模多人同步。不适合：普通聊天、通知、后台管理——WebSocket 和 SSE 的生态、调试工具、网关支持都成熟得多。**2026 年的合理姿态是「新项目可以评估，存量系统不必迁移」**，并且必须保留 WebSocket 降级路径。

---

## 9. 选型与边界

### 9.1 决策树

```mermaid
flowchart TD
    A[需要服务端主动推送吗] -->|否| B[普通请求响应即可]
    A -->|是| C{客户端也要高频上行吗}
    C -->|否| D{数据是文本且单向}
    D -->|是| E[SSE]
    D -->|否| F[WebSocket]
    C -->|是| G{需要不可靠数据报或多条独立流}
    G -->|是| H[评估 WebTransport]
    G -->|否| F
    E --> I{链路有代理缓冲或 6 连接问题}
    I -->|是| J[上 HTTP/2 或改 WebSocket]
```

一句话版本：**能单向就 SSE，要双向就 WebSocket，要 UDP 语义才看 WebTransport，什么都不行才退回长轮询。**

### 9.2 移动端与弱网

- 切后台与切网络：iOS Safari 与多数 WebView 会挂起页面，WebSocket 可能被系统断开；Wi-Fi 与蜂窝切换会换 IP，旧 TCP 四元组失效，表现为「不报错但收不到消息」。回前台后 `readyState` 仍可能是 `OPEN`，但底层已死，靠心跳超时 + `visibilitychange` 主动重连，心跳是唯一可靠的探测器。
- 弱网：优先减小消息体积、合并状态、降低心跳频率（但不要超过链路空闲超时）；必要时用二进制而不是 Base64 文本。
- 后台送达：浏览器后台不可靠，真正的离线通知要靠系统推送（APNs/FCM/Web Push），实时连接只负责前台体验。

### 9.3 Serverless 环境下的长连接

- API Gateway WebSocket：空闲超时约 10 分钟、帧大小上限、按连接分钟计费，长连接成本随在线时长线性增长。
- 函数计算：执行时长上限、实例随时回收，无法在函数内维护全局连接表。
- 边缘运行时：部分支持 WebSocket（如 Durable Objects），需要把「连接归属」建模成有状态对象；传统 SSE 函数的响应流时长也会被平台截断。

Serverless 不是不能做实时，而是「连接」变成了平台托管的资源：推送要走平台回调 API，状态要外置，计费模型从「服务器台数」换成「连接分钟 + 消息数」。连接数大、在线时长长时，自建网关通常更便宜。

### 9.4 已经有 HTTP/2，为什么还需要 WebSocket

1. **HTTP/2 的语义仍是请求-响应**。服务端不能在没有请求的情况下新开响应；HTTP/2 Server Push 已从 Chrome 106 移除，且本来就不向 JS 暴露。
2. **SSE 只有半双工**。客户端要发消息得另开请求，多一次头部往返，且与下行流没有顺序关联。
3. **WebSocket 有原生双向帧、Ping/Pong、Close 语义**，单条消息开销典型 2~6 字节，适合高频小消息。
4. **HTTP/2 的多路复用解决的是「多个请求共享一条 TCP」**，不是「一条连接上的双向消息通道」；它甚至仍有 TCP 层队头阻塞，这正是 HTTP/3 和 WebTransport 要解决的。

反过来说：如果需求只是「服务端推、客户端听」，SSE over HTTP/2 确实比 WebSocket 更简单，这句话在面试里说出来是加分项。

### 9.5 反模式清单

- 用 WebSocket 推低频通知：多了一整套重连、鉴权、扩容，收益为零。
- 在 URL 里长期放 access token：日志、代理、浏览器历史全是泄露面。
- 不做 Origin 校验：CSWSH 的教科书案例。
- 心跳间隔大于网关空闲超时：线上表现为「每隔 60 秒断一次」。
- 重连不带退避：一次发布变成一次 DDoS。
- 广播循环里同步写慢连接：一个用户卡住，整个房间延迟飙升。
- 把「TCP 可靠」当成「消息不丢」：进程崩溃时内核缓冲里的数据照样丢。

---

## 10. 高频追问集

**1. WebSocket 和 HTTP 是什么关系？** **期望答案**：WebSocket 借 HTTP 完成握手——一个带 `Upgrade: websocket` 的 GET，服务端回 101 后，同一条 TCP 连接切换为独立的帧协议，此后不再有 HTTP 语义。所以它是「用 HTTP 敲门，进门后说自己的语言」，不是「跑在 HTTP 之上的应用协议」。也正因如此，它复用 80/443 端口、能穿过多数防火墙，但不享受 HTTP 的缓存、CORS、内容协商。

**2. 为什么客户端必须掩码，服务端却不行？** **期望答案**：掩码防的是协议混淆攻击——攻击者构造一段看起来像 HTTP 请求的帧负载，借不理解 WebSocket 的代理污染缓存或绕过同源策略。客户端不可信，所以强制用随机掩码打断字节可控性；服务端可信，且掩码会带来每连接的全量异或开销，收益为零。掩码键必须不可预测。

**3. 心跳为什么必需？TCP keepalive 不够吗？** **期望答案**：Linux 的 `tcp_keepalive_time` 默认 7200 秒，而 NAT 映射、ALB、Nginx 的空闲回收通常在 60 秒到几分钟，连接会先被中间设备静默丢弃，两端却都以为还活着。心跳（协议层 Ping/Pong 加应用层消息）既刷新链路空闲计时，也能在秒级发现半开连接。心跳间隔必须小于链路上最短的空闲超时。

**4. 如何保证消息不丢、不重、不乱序？** **期望答案**：TCP 只保证单连接内有序可靠，重连就是新连接。做法是服务端为每个会话分配单调 `seq`，客户端记录 `lastSeq`，重连带 `since`，服务端从历史回放，客户端丢弃 `seq <= lastSeq` 并对缺口触发全量同步；上行用 `clientMsgId` 做幂等。语义上是「至少一次 + 去重」，不要声称恰好一次。

**5. 百万连接怎么撑？** **期望答案**：先算账——每连接 10~50 KB 内存、1 个 fd、心跳约 3.3 万帧/秒。然后分层解决：单机用异步 IO 与 epoll，调大 `ulimit -n`、`somaxconn`、`tcp_max_syn_backlog`；多机用无状态网关 + Redis Pub/Sub/NATS 共享订阅；重启用摘流 + `1012` + drain；最后防重连风暴（退避 + 抖动 + 握手限流）。真正的难点是广播扇出，不是空闲连接。

**6. SSE 和 WebSocket 怎么选？** **期望答案**：看方向和频率。纯服务端推送（通知、进度、LLM token）选 SSE：普通 HTTP、自动重连、`Last-Event-ID` 续传、网关友好。需要客户端高频上行（聊天、协同、游戏）选 WebSocket。SSE 的硬限制是单向、仅文本、HTTP/1.1 下每域 6 连接，上 HTTP/2 可缓解连接数问题。

**7. 为什么 HTTP/2 多路复用之后还需要 WebSocket？** **期望答案**：HTTP/2 仍是请求-响应语义，服务端不能凭空发起响应，Server Push 也已被移除；SSE 只有半双工，客户端消息要另开请求；WebSocket 提供原生双向帧、Ping/Pong、Close 和典型 2~6 字节的极低头开销，适合高频小消息。HTTP/2 解决的是多请求共享连接，不是双向消息通道。

**8. WebSocket 怎么鉴权？URL 带 token 有什么问题？** **期望答案**：浏览器 WebSocket 不能设自定义头，常见方案是 Cookie + Origin 校验、URL 票据、首帧 Token、子协议携带。URL token 会进访问日志、代理日志和浏览器历史，必须短时效、一次性、绑定来源。推荐「HTTP 换一次性票据 + Origin 白名单 + 握手阶段完成鉴权」。

**9. 断线重连怎么做才不会打垮服务端？** **期望答案**：指数退避 + 随机抖动，`delay = random(0.5,1) * min(cap, base * 2^n)`，base 300~500 ms、cap 30 秒，成功后清零；按关闭码决定是否重连，1000/1008 不重连。服务端配合摘流、`1012`/`1013`、连接速率限制。否则一次发布就是一次自我 DDoS。

**10. WebTransport 会取代 WebSocket 吗？** **期望答案**：短期不会。它补的是 WebSocket 的两个短板——TCP 队头阻塞和单流限制，提供多流与不可靠数据报，适合云游戏、实时音视频辅助通道。但协议仍是 IETF 草案（draft-16），生态、网关、调试工具都远不如 WebSocket；2026 年 Safari 26.4 才让它进入 Baseline，存量系统没有迁移理由。

---

## 11. 参考资料

- RFC 6455 WebSocket：<https://www.rfc-editor.org/rfc/rfc6455>；RFC 7692 压缩扩展：<https://www.rfc-editor.org/rfc/rfc7692>
- RFC 8441 HTTP/2 WebSocket：<https://www.rfc-editor.org/rfc/rfc8441>；RFC 9220 HTTP/3 WebSocket：<https://www.rfc-editor.org/rfc/rfc9220>
- RFC 9113 HTTP/2：<https://www.rfc-editor.org/rfc/rfc9113>；RFC 9114 HTTP/3：<https://www.rfc-editor.org/rfc/rfc9114>；RFC 9000 QUIC：<https://www.rfc-editor.org/rfc/rfc9000>；RFC 9221 QUIC Datagrams：<https://www.rfc-editor.org/rfc/rfc9221>；RFC 9297 HTTP Datagrams：<https://www.rfc-editor.org/rfc/rfc9297>
- WHATWG HTML Living Standard，Server-sent events：<https://html.spec.whatwg.org/multipage/server-sent-events.html>
- W3C WebTransport（Candidate Recommendation Snapshot）：<https://www.w3.org/TR/webtransport/>；IETF draft-ietf-webtrans-http3：<https://datatracker.ietf.org/doc/draft-ietf-webtrans-http3/>
- MDN WebSocket API：<https://developer.mozilla.org/en-US/docs/Web/API/WebSocket>；MDN EventSource：<https://developer.mozilla.org/en-US/docs/Web/API/EventSource>；MDN Using server-sent events：<https://developer.mozilla.org/en-US/docs/Web/API/Server-sent_events/Using_server-sent_events>；MDN WebTransport：<https://developer.mozilla.org/en-US/docs/Web/API/WebTransport>；MDN Protocol upgrade mechanism：<https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Protocol_upgrade_mechanism>
- ws 官方文档：<https://github.com/websockets/ws>；Spring `SseEmitter` Javadoc：<https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/web/servlet/mvc/method/annotation/SseEmitter.html>
- Nginx WebSocket proxying：<https://nginx.org/en/docs/http/websocket.html>；OWASP WebSocket Security Cheat Sheet：<https://cheatsheetseries.owasp.org/cheatsheets/WebSocket_Security_Cheat_Sheet.html>

---

## 附：一页速记

- **选型一句话**：单向推送 SSE，双向高频 WebSocket，UDP 语义 WebTransport，都不行退回长轮询。
- **SSE**：`Content-Type: text/event-stream`、`data/event/id/retry` 字段、空行派发，自动重连带 `Last-Event-ID`；限制是单向、仅 UTF-8 文本、HTTP/1.1 每域 6 连接（HTTP/2 改为约 100 条并发流）。
- **WebSocket 握手**：`GET` + `Upgrade` → `101`；`Accept = Base64(SHA1(Key + 258EAFA5-E914-47DA-95CA-C5AB0DC85B11))`。
- **帧**：典型 2~6 字节头，最长 14 字节；FIN/RSV/opcode/MASK/7 位长度（126→16 位，127→64 位），客户端必须掩码；Close/Ping/Pong 控制帧不可分片、负载 ≤ 125 字节。
- **关闭码**：1000 正常、1001 离开、1008 策略、1009 过大、1011 内部错误、1012 重启、1013 过载；1006 是本地合成。
- **生命周期五件套**：鉴权、心跳、退避重连、序号去重、背压；心跳 25~30 秒，必须小于链路空闲超时，TCP keepalive 默认 2 小时不可依赖。
- **重连**：`random(0.5,1) * min(30s, 500ms * 2^n)`；1000/1008 不重连。
- **扩容与安全**：无状态网关 + Redis Pub/Sub/NATS 共享订阅，`1012` + drain 优雅重启；Origin 白名单防 CSWSH，票据代替长期 URL token，`maxPayload` 与限流防刷。
- **WebTransport**：HTTP/3 + QUIC，多流 + 数据报；W3C CR，IETF draft-16，Safari 26.4 起 Baseline；暂不替代 WebSocket。
- **HTTP/2 为什么还要 WebSocket**：H2 仍是请求-响应，Server Push 已移除；SSE 半双工；WS 才有原生双向帧。

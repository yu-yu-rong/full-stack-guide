# 计算机网络常见面试题总结

> 一句话概括：网络面试考的从来不是「背协议」，而是「从一次请求出发，把分层、连接、协议语义、安全与故障串成一条链」——给你一个 URL 或一条报错，你能说清数据包走过哪些层、每一跳可能在哪里失败、又该用什么命令去验证。

预计阅读时间：大约 80 分钟

本文按面试真实提问顺序组织：分层与全链路 → 传输层 → TCP 连接 → 可靠性与流量控制 → 拥塞控制 → DNS 与 CDN → HTTP 语义与缓存 → 版本演进 → HTTPS → 实时通信 → 跨域与安全 → 负载均衡 → 排查调优 → 快问快答。每题给出**一句话结论 + 展开要点 + 追问方向**，细节一律指向专题，本文只负责把知识点串成可讲述的链路。

---

## 0. 怎么用这篇文档

### 0.1 答题四段式

面试官问"从输入 URL 到页面展示发生了什么"，只背"DNS 解析、TCP 握手、HTTP 请求"只能拿到 40 分。用四段式：

| 层次 | 内容 | 作用 |
| --- | --- | --- |
| ① 结论 | 一句话给出整体判断 | 让面试官知道你有全局框架 |
| ② 机制 | 关键流程与协议行为，2~4 个点 | 证明不是背目录 |
| ③ 边界 | 哪一步会失败、哪个结论不再成立 | **区分中级和高级的分水岭** |
| ④ 实践 | 你怎么定位、优化、兜底 | 把知识变成经验 |

例：

> 这条链路可以拆成 DNS 解析、TCP 握手、TLS 握手、HTTP 请求响应、浏览器渲染五段，每一段都有独立的可观测信号。机制上，DNS 先查浏览器和系统缓存，再交给递归解析器迭代查询权威服务器；TCP 三次握手同步双方初始序号，建立可靠字节流；TLS 1.3 在一个 RTT 内完成密钥协商并验证证书链；HTTP 复用连接取回 HTML，浏览器再用预加载扫描器继续拉关键资源。边界在于：HTTP/3 把 TCP 加 TLS 换成 QUIC，握手合并、没有 TCP 层队头阻塞；CDN 和连接复用会把真实物理路径藏起来，`traceroute` 看到的路径不等于业务请求路径。实践里我先用 `curl -w` 看分段耗时：`time_namelookup` 高查 DNS，`time_connect` 高查 SYN 与 LB，`time_appconnect` 高查 TLS，`time_starttransfer` 高查后端和缓存。

### 0.2 面试官的四个考察层次

| 层次 | 典型问法 | 期望 |
| --- | --- | --- |
| 会不会用 | HTTP 状态码有哪些、Cookie 怎么设、跨域怎么解 | 知道常用协议行为与配置 |
| 懂不懂原理 | 为什么三次握手、滑动窗口怎么工作、TLS 1.3 快在哪 | 能讲清状态机、字段与因果 |
| 能不能扛事 | TIME_WAIT 暴涨、502 与 504 怎么查、DNS 偶发超时 | 有分层排查路径和止血手段 |
| 有没有判断力 | 该上 HTTP/3 吗、WebSocket 还是 SSE、四层还是七层 LB | 能说出"不该用"的理由与代价 |

### 0.3 阅读路线

| 读者 | 建议章节 |
| --- | --- |
| 初级（1 年内） | 1、2、3.1~3.3、7.1~7.4、14 快问快答 |
| 中级（1~3 年） | 3.4~3.7、4、5、6、7.5~7.7、8、9 |
| 高级（3 年+） | 5.4~5.6、9.3~9.5、10.4~10.5、11、12、13 |
| 选型/架构 | 2.1~2.3、8.1、8.4、9.2、10.1、12、13.4，重点看每节"边界"段落 |

### 0.4 本主题文档与目录

本主题按「一份总结 + 十二篇专题」组织，深入细节见下表（新增专题后请同步补充，并在专题开头加回本文链接）：

| 专题 | 文件 | 一句话内容 |
| --- | --- | --- |
| 分层模型与数据封装：一次请求的端到端旅程 | [network-models-and-encapsulation.md](network-models-and-encapsulation.md) | OSI/TCP-IP 分层、封装解封装、MTU/MSS、输入 URL 到响应的全链路 |
| IP 地址、子网与路由：从 CIDR 到 NAT 与 IPv6 | [ip-addressing-routing-and-nat.md](ip-addressing-routing-and-nat.md) | 子网计算、最长前缀匹配、ARP/NDP、NAT 与 conntrack、IPv6 过渡 |
| TCP 连接管理：三次握手、四次挥手与状态机 | [tcp-handshake-and-state-machine.md](tcp-handshake-and-state-machine.md) | 握手/挥手、11 状态、SYN/accept 队列、TIME_WAIT/CLOSE_WAIT、RST |
| TCP 可靠传输与流量控制：序号、重传与滑动窗口 | [tcp-reliability-and-flow-control.md](tcp-reliability-and-flow-control.md) | 累计确认、SACK、RTO/RACK、滑动窗口、Nagle 与延迟 ACK、粘包 |
| TCP 拥塞控制：从 Reno 到 BBR 的工程取舍 | [tcp-congestion-control.md](tcp-congestion-control.md) | 慢启动、AIMD、CUBIC、BBR、BDP 与 bufferbloat |
| DNS、CDN 与负载均衡：域名如何找到最近的服务器 | [dns-cdn-and-load-balancing.md](dns-cdn-and-load-balancing.md) | 递归/迭代、记录类型、缓存 TTL、DoH/DoT、CDN 调度、四层/七层 LB |
| HTTP 版本演进与性能：从 1.1 到 HTTP/3 | [http-evolution-and-performance.md](http-evolution-and-performance.md) | 持久连接、管道化、h2 分帧/HPACK、h3/QUIC、0-RTT、103 |
| HTTP 语义、缓存与 Cookie：报文、方法、状态码与浏览器缓存 | [http-semantics-caching-and-cookies.md](http-semantics-caching-and-cookies.md) | 方法与状态码、强缓存/协商缓存、Vary、Cookie 属性、Session/Token |
| HTTPS 与 TLS：握手、证书链与前向安全 | [https-and-tls.md](https-and-tls.md) | 混合加密、证书链、TLS 1.2/1.3、0-RTT、HSTS、mTLS、中间人 |
| 实时通信：WebSocket、SSE 与长轮询选型 | [websocket-sse-and-realtime.md](websocket-sse-and-realtime.md) | Upgrade 握手、帧格式、心跳重连、水平扩展、WebTransport |
| 同源策略、CORS 与常见网络攻击 | [cors-and-web-network-security.md](cors-and-web-network-security.md) | 同源、预检、credentials、CSRF/SameSite、SSRF、DDoS、纵深防御 |
| 网络排查与调优：工具链、抓包与内核参数 | [network-troubleshooting-and-tuning.md](network-troubleshooting-and-tuning.md) | 分层排查、tcpdump/ss、症状定位、内核参数、容器网络 |
| 高频面试题速记（80% 场景版） | [interview-high-frequency.md](interview-high-frequency.md) | 只收约 80% 面试场景的高频题，面试前 15 分钟速览 |

本文目录：

1. 分层模型与一次请求的全过程
2. 传输层基础：TCP 与 UDP
3. TCP 连接管理
4. TCP 可靠传输与流量控制
5. TCP 拥塞控制
6. DNS 与 CDN
7. HTTP 语义与缓存
8. HTTP 版本演进
9. HTTPS 与 TLS
10. 实时通信
11. 跨域与 Web 安全
12. 负载均衡与网关
13. 线上排查与调优
14. 快问快答 40 题
15. 面试答题模板与反问
16. 参考资料与一页速记

---

## 1. 分层模型与一次请求的全过程

### 1.1 OSI 与 TCP/IP：两套模型的分工

**结论**：OSI 七层是**教学与排障的参照系**，TCP/IP 四层是**实际落地的实现模型**；面试要能双向映射，并说清"分层是为了让每层只依赖下一层的接口"。

| OSI 七层 | TCP/IP 四层 | 数据单元 | 典型协议 | 关注点 |
| --- | --- | --- | --- | --- |
| 应用层 / 表示层 / 会话层 | 应用层 | 报文 | HTTP、DNS、TLS、WebSocket | 语义、格式、会话 |
| 传输层 | 传输层 | 段（TCP）/ 数据报（UDP） | TCP、UDP、QUIC | 端到端、可靠性、复用 |
| 网络层 | 网络层 | 包 | IP、ICMP、路由协议 | 寻址、转发、分片 |
| 数据链路层 / 物理层 | 网络接口层 | 帧 / 比特 | Ethernet、ARP、NDP、Wi-Fi、PPP | 相邻节点传输、介质 |

ARP 跨 L2/L3，本库按 RFC 1122 把它归入链路层/网络接口层；IPv6 的地址解析由 NDP 承担。

**追问：分层的好处和代价？** 好处是解耦与可替换——HTTP/3 只换传输层，应用语义不变；代价是每层加头部、跨层信息被隐藏（应用看不到 TCP 重传），所以排障必须按层拆开看。分层是设计约束，不是物理隔离，QUIC 就把传输与加密揉在了一起。

### 1.2 封装、MTU 与 MSS

**结论**：数据自上而下逐层加头，**MTU 是链路层能承载的最大 IP 包，MSS 是 TCP 单段能承载的最大应用数据**；以太网 MTU 1500 时，IPv4 的 TCP MSS 通常为 1460，IPv6 为 1440。

| 层 | 头部开销 | 说明 |
| --- | --- | --- |
| 以太网帧 | 14 字节头 + 4 字节 FCS | MTU 1500 指的是其载荷（IP 包） |
| IPv4 | 20~60 字节 | 20 字节固定 + 选项 |
| IPv6 | 固定 40 字节 | 扩展头在载荷中链式出现 |
| TCP | 20~60 字节 | 20 字节固定 + 选项（MSS、SACK、时间戳等） |
| UDP | 8 字节 | 源端口、目的端口、长度、校验和 |

- **IPv4 分片**：路径上 MTU 变小且包带 DF 位时，路由器回 ICMP Fragmentation Needed，触发 PMTUD；丢了 ICMP 就会"大包不通、小包正常"。
- **IPv6 不分片**：只有源端能分片，中间路由器一律回 ICMPv6 Packet Too Big，PMTUD 是强制项。
- **隧道与容器**：VXLAN、IPIP、VPN 会额外吃 24~60 字节，常见做法是在入口做 **MSS clamping**，把 MSS 压到 1400 以下。

**追问：为什么抓包看到 1514 字节的帧？** 1514 = 14 字节以太网头 + 1500 字节 IP 包，FCS 通常不算在抓包长度里；如果看到 9014，说明开了 jumbo frame，需要全链路一致，否则会被静默丢弃。

### 1.3 输入 URL 到页面展示

**结论**：整条链路是 **URL 解析与缓存检查 → DNS → TCP（或 QUIC）→ TLS → HTTP 请求响应 → 浏览器解析渲染**，每一段都有独立的失败表现。

```mermaid
flowchart LR
    A[输入 URL] --> B[DNS 解析]
    B --> C[TCP 三次握手]
    C --> D[TLS 握手]
    D --> E[发送 HTTP 请求]
    E --> F[服务端与上游处理]
    F --> G[返回响应]
    G --> H[解析与渲染]
```

| 阶段 | 关键动作 | 失败时的典型表现 |
| --- | --- | --- |
| URL 与缓存 | 解析协议/主机/路径，查 HSTS、Service Worker、HTTP 缓存 | 直接命中缓存，不发请求 |
| DNS | 浏览器缓存 → 系统缓存/hosts → 递归解析器 → 根/TLD/权威 | `Could not resolve host`、NXDOMAIN、SERVFAIL |
| TCP | 三次握手，SYN/SYN-ACK/ACK | `Connection refused`（RST）或连接超时（被丢包/防火墙） |
| TLS | SNI、ALPN、证书验证、密钥协商 | `certificate verify failed`、握手超时、协议版本不匹配 |
| HTTP | 请求行、头、体；LB/网关/应用/缓存/DB | 4xx、5xx、502、504、响应体为空 |
| 渲染 | HTML 解析、预加载扫描、CSS/JS、构建渲染树、布局绘制 | 白屏、FOUC、水合失败、资源 404 |

**追问：哪一步最容易被误判？** DNS。浏览器和系统都有缓存，`dig` 查到的和浏览器实际用的可能不是同一个结果；排查要区分"解析慢"和"连接慢"，前者看 `time_namelookup`，后者看 `time_connect`。

**边界**：NAT 破坏了端到端，才有 STUN/TURN 与长连接保活；中间件对 TCP 新选项的"过度理解"会阻碍协议演进，这正是 QUIC 加密头部、跑在 UDP 上的原因；CDN/代理还会让 `traceroute` 的路径不等于业务路径。完整时序见 [分层模型与数据封装](network-models-and-encapsulation.md)。

---

## 2. 传输层基础：TCP 与 UDP

### 2.1 TCP 与 UDP 对比

**结论**：TCP 是**面向连接、可靠、有序、带流量与拥塞控制的字节流**；UDP 是**无连接、不可靠、保留消息边界的数据报**。选择不是"谁更好"，而是"谁来承担可靠性成本"。

| 维度 | TCP | UDP |
| --- | --- | --- |
| 连接 | 三次握手、四次挥手 | 无连接 |
| 可靠性 | 确认、重传、排序、去重 | 不保证送达与顺序 |
| 传输单位 | 字节流，无消息边界 | 数据报，保留边界 |
| 流量/拥塞控制 | 有（rwnd + cwnd） | 无，交给应用 |
| 头部 | 20~60 字节 | 8 字节 |
| 多路复用 | 四元组连接 | 端口 + 应用自定标识 |
| 典型场景 | HTTP/1.1、HTTP/2、数据库、RPC | DNS、音视频、游戏、QUIC、DHCP |

**追问：TCP 一定比 UDP 慢吗？** 不一定。UDP 省掉握手和状态，但应用要实现重传、排序、拥塞控制才能跑好公网；QUIC 就是在 UDP 上重做了一套更高效的传输层。局域网内小包、低延迟场景 UDP 优势明显，公网大流量下差距取决于实现。

### 2.2 TCP 报文头关键字段

- **端口与序号**：源/目的端口各 16 位；seq 32 位按字节编号；ack 32 位表示期望收到的下一个字节。
- **头部与标志**：数据偏移 4 位（单位 4 字节）；8 个控制位为 CWR、ECE、URG、ACK、PSH、RST、SYN、FIN，另有 4 位保留（历史上的 NS 属实验位，RFC 9293 已归入保留）。
- **窗口、校验和与选项**：窗口 16 位，可经缩放因子扩大；校验和覆盖头、数据与伪首部；选项承载 MSS、窗口缩放、SACK、时间戳、TFO。

**必背的三个"序号语义"**：SYN 占一个序号，FIN 占一个序号，纯 ACK 不占序号。这解释了为什么握手是 `seq=x`、`ack=x+1`，挥手时 FIN 之后对方的 ACK 是 `seq+1`。

### 2.3 UDP 为什么快，QUIC 为什么基于 UDP

**结论**：UDP 快在**没有握手、没有连接状态、没有重传与拥塞控制、头部小**；QUIC 选 UDP 不是因为它可靠，而是因为**UDP 是最容易穿越现有网络、又不受传输层实现束缚的载体**。

- **部署自由**：QUIC 在用户态实现，升级不依赖操作系统内核和中间设备；TCP 的新特性会被防火墙"学死"。
- **避开头阻塞**：QUIC 在一条连接上多路复用独立流，单流丢包不阻塞其他流。
- **握手合并**：QUIC 把传输握手与 TLS 1.3 合并，1-RTT 建连、0-RTT 恢复。
- **连接迁移**：用 Connection ID 而非四元组标识连接，切 Wi-Fi/4G 不断线。

**代价**：部分企业网和运营商对 UDP 限速或封禁；用户态协议栈的 CPU 开销高于内核 TCP；NAT 映射超时更短，需要更积极的心跳。

**选型一句话**：通用 Web 用 TCP 或 QUIC，低延迟音视频与游戏用 UDP，内网 RPC 用 TCP 或 KCP/QUIC，服务发现用 DNS 或 etcd，实时推送用 WebSocket 或 WebTransport。

---

## 3. TCP 连接管理

### 3.1 三次握手

**结论**：三次握手的本质是**双方各自发送自己的初始序号（ISN），并确认对方已收到**，同时验证双向可达。

```mermaid
sequenceDiagram
    participant C as 客户端
    participant S as 服务端
    C->>S: SYN seq=x
    S->>C: SYN+ACK seq=y ack=x+1
    C->>S: ACK ack=y+1
    Note over C,S: 双方确认收发能力与初始序号
```

第一次 SYN 携带客户端 ISN 与选项（MSS、窗口缩放、SACK permitted、时间戳）；第二次 SYN+ACK 携带服务端 ISN 并确认客户端；第三次 ACK 确认服务端 ISN，之后即可携带数据。

### 3.2 为什么是三次，不是两次或四次

**结论**：两次不够，**首要原因是无法排除旧重复 SYN 误建连接**，其次是服务端无法确认客户端收到了自己的 SYN+ACK；四次不必要，因为 SYN 和 ACK 可以合并在一个报文里。

- **首要原因：旧重复 SYN**：RFC 9293 指出，如果只凭 SYN 就建连，一个早已失效的 SYN 迟到会让服务端创建客户端根本不知道的连接，浪费资源，还可能把旧数据当新数据；三次握手中客户端会用 RST 拒绝这个旧连接。
- **其次：确认双向可达**：两次握手时，服务端无法确认客户端收到了自己的 SYN+ACK，也就无法确认客户端当前的接收能力与 ISN 已被对方接受。
- **同步双向 ISN**：TCP 是全双工，两个方向各自需要同步序号；两次只能同步一个方向。
- **第三次可带数据**：ACK 不是纯控制包，可以捎带首个数据段，所以"三次"已是最小充分条件。

**追问：ISN 为什么随机？** 防止旧连接的迟到报文被新连接误收，也增加盲注入攻击的难度；现代实现还会用时间与四元组哈希生成 ISN。

### 3.3 四次挥手与 11 状态

**结论**：TCP 是全双工，**每个方向要独立关闭**，所以正常情况下是四次挥手；主动关闭方最终进入 TIME_WAIT，被动关闭方可能停在 CLOSE_WAIT。

```mermaid
sequenceDiagram
    participant A as 主动关闭方
    participant B as 被动关闭方
    A->>B: FIN seq=u
    B->>A: ACK ack=u+1
    Note over B: 半关闭，仍可发送数据
    B->>A: FIN seq=v
    A->>B: ACK ack=v+1
    Note over A: 进入 TIME_WAIT，等待 2MSL
```

| 状态 | 含义 | 常见观察点 |
| --- | --- | --- |
| CLOSED | 初始/关闭完成 | — |
| LISTEN | 服务端监听 | `ss -lnt` |
| SYN_SENT | 客户端已发 SYN | 连接慢时大量堆积 |
| SYN_RCVD | 服务端收到 SYN | SYN flood 时暴涨 |
| ESTABLISHED | 连接建立 | 正常业务连接 |
| FIN_WAIT_1 | 主动方发了 FIN | 等待对方 ACK |
| FIN_WAIT_2 | 收到 ACK，等对方 FIN | 对端迟迟不关会堆积 |
| CLOSE_WAIT | 被动方收到 FIN，应用未 close | **fd 泄漏信号** |
| CLOSING | 双方同时发 FIN | 少见 |
| LAST_ACK | 被动方发了 FIN，等最后 ACK | 短暂 |
| TIME_WAIT | 主动方等待 2MSL（Linux 实现 60 秒） | 高并发短连接时大量存在 |

**追问：为什么 FIN_WAIT_2 会堆积？** 对端收到 FIN 并 ACK 后一直不调用 `close()`，本端就停在 FIN_WAIT_2；Linux 有 `tcp_fin_timeout`（默认 60 秒）兜底，但根因是对端应用没有正确关闭。

### 3.4 TIME_WAIT：不是"等对方关"，而是"防止旧报文污染"

**结论**：TIME_WAIT 有两个目的——**最后那个 ACK 丢了还能重发**，以及**让本连接的所有旧报文在网络中消亡**；RFC 的 2MSL 理论值是 4 分钟（MSL 取 2 分钟），Linux 硬编码 `TCP_TIMEWAIT_LEN=60` 秒，60 秒是实现值，不是 2MSL 换算。

- **谁进入**：主动关闭方。服务端主动关连接、客户端先关，都会产生。
- **协议要求与实现**：RFC 要求等 2MSL，按 MSL=2 分钟计算是 4 分钟；Linux 用固定 60 秒覆盖这个等待。
- **危害**：短连接高并发时占用端口与内存，客户端可能出现 `Cannot assign requested address`。
- **处置**：客户端出站连接开 `net.ipv4.tcp_tw_reuse=1`（需时间戳）；扩大 `ip_local_port_range`；用连接池复用；监听侧用 `SO_REUSEPORT`。`tcp_tw_recycle` 在 Linux 4.12 已移除，不要再背这个答案。

**追问：服务端 TIME_WAIT 多怎么办？** 先分清是"服务端主动关"还是"客户端关"。前者说明连接生命周期管理有问题（如短连接、超时设置短于客户端），应改为长连接 + 合理 idle 超时；后者 TIME_WAIT 在客户端，不在服务端。盲目调小 `tcp_fin_timeout` 不解决 TIME_WAIT。

### 3.5 CLOSE_WAIT：应用侧的连接泄漏

**结论**：CLOSE_WAIT 表示**对端已经发了 FIN，本端内核已 ACK，但应用还没有调用 `close()`**；大量 CLOSE_WAIT 几乎一定是代码或连接池的问题。

- **看数量与对端**：`ss -tan state close-wait`；**找进程与 fd**：`lsof -p <pid>`、`ls /proc/<pid>/fd`。
- **看线程栈**：`jstack`（Java）、`py-spy`（Python）。
- **常见根因**：异常分支未 close、连接池借出未归还、线程阻塞在读写、框架未处理半关闭。

### 3.6 SYN flood 与两个队列

**结论**：服务端握手涉及**半连接队列（SYN queue）**和**全连接队列（accept queue）**；SYN flood 打满前者，应用 accept 太慢打满后者。

- **半连接队列**：收到 SYN、发出 SYN+ACK 后，连接处于 SYN_RCVD，放入 SYN queue；accept queue 上限 = `min(应用 backlog, somaxconn)`；6.x 的 SYN queue 满判断也对比 `sk_max_ack_backlog`，`tcp_max_syn_backlog` 主要在关闭 syncookies 时影响最后 1/4 的保留策略。
- **全连接队列**：三次握手完成，连接进入 ESTABLISHED，等待应用 `accept()`；容量取 `min(somaxconn, listen backlog)`，现代内核 `somaxconn` 默认 4096。
- **队列满的行为**：accept queue 满时默认**静默丢弃**最后的 ACK（`tcp_abort_on_overflow=0`），客户端重传；`ss -lnt` 的 `Recv-Q` 是当前排队数，`Send-Q` 是上限。
- **SYN flood 防御**：`tcp_syncookies=1`（队列满时无状态计算 cookie）、调大 backlog、缩短 SYN 重传、上游清洗与 anycast。SYN cookies 开启后会丢失部分 TCP 选项（如窗口缩放），是应急而非常态。

队列判断的源码与 v6.12 口径见 [TCP 连接管理](tcp-handshake-and-state-machine.md)。

**追问：`ss -lnt` 的 Recv-Q 持续接近 Send-Q 说明什么？** accept queue 快满了，应用 accept 速度跟不上握手速度；要么扩 worker、要么把阻塞逻辑移出 accept 循环，要么调大 backlog，但调大只是缓冲，不是解决。

### 3.7 keepalive 与 RST

- **TCP keepalive**：内核探测死连接，Linux 默认 `tcp_keepalive_time=7200` 秒，即空闲 2 小时才发第一个探测；对业务来说太慢，长连接要有应用层心跳。
- **HTTP keep-alive**：复用 TCP 连接，nginx 默认 `keepalive_timeout 75s`；客户端连接池的 idle 超时应小于服务端，避免拿到已被服务端关闭的连接。
- **RST 的典型来源**：端口未监听、`SO_LINGER=0` 强制关闭、收到不属于任何连接的报文、防火墙 REJECT、半开连接上写数据、accept queue 溢出且 `tcp_abort_on_overflow=1`。

**追问：为什么长连接会"莫名其妙"断开？** 中间 NAT/防火墙的表项 idle 超时（常见 5~30 分钟）会静默丢包，两端都以为连接还在。解法是心跳间隔小于 NAT 超时，并在应用层检测半开连接。

---

## 4. TCP 可靠传输与流量控制

### 4.1 可靠性从哪来

**结论**：TCP 的可靠性是**序号 + 确认 + 重传 + 排序去重 + 校验和 + 流量控制**的组合，不是单一机制。

- **定位与校验**：序号/确认号发现丢失，校验和检测比特错误。
- **重传与补齐**：超时重传兜底，快速重传 + SACK 提前补齐空洞。
- **两个窗口**：接收窗口防止压垮接收方，拥塞窗口防止压垮网络。

### 4.2 确认与重传

**结论**：ACK 是**累计确认**——`ack=1000` 表示 1000 之前的字节全收到；SACK 在其上补充"我收到了哪些不连续的块"；重传分**超时重传**与**快速重传**两条路径。

- **RTO 计算**（RFC 6298）：维护 SRTT 与 RTTVAR，`RTO = SRTT + 4×RTTVAR`，并设下限；超时后指数退避。
- **Karn 算法**：重传过的报文不拿其 ACK 更新 RTT，避免"重传歧义"；时间戳选项可以消除这个限制。
- **快速重传**：收到 3 个重复 ACK 就认为中间段丢失，不等 RTO。
- **SACK**（RFC 2018）：接收方告知已收到的离散区间，发送方只重传空洞；D-SACK 还能识别"重传了但其实没丢"。
- **RACK**（RFC 8985）：基于时间的丢包检测，用"最早未确认报文已等待超过 RTT"判断丢失，对尾部丢包和乱序更友好；配套 TLP 在尾包丢失时探测。

**追问：为什么会有"假重传"？** 报文乱序到达时，接收方重复 ACK 会让发送方误判丢包；SACK、RACK、F-RTO 都是在降低这种误判。误判的代价是白白占用带宽，并可能触发不必要的拥塞窗口收缩。

### 4.3 滑动窗口与流量控制

**结论**：接收方用 **rwnd** 告诉发送方"我还能收多少"，发送方实际可发的量是 `min(cwnd, rwnd)`；窗口缩放选项把 16 位窗口扩大到最多约 1 GB。

- **零窗口**：接收缓冲满，rwnd=0；发送方启动 persist timer 定期探测，避免死锁。
- **窗口更新丢失**：接收方缓过来后发 window update，丢了就靠 persist 探测恢复。
- **糊涂窗口综合征**：接收方每次只腾出几字节就通告，发送方发小包，效率极低；接收方用 Clark 算法（等窗口够大或缓冲一半空）抑制，发送方用 Nagle 抑制小包。
- **窗口缩放**：三次握手时协商 shift count（0~14），之后窗口字段左移；协商后不可更改。

### 4.4 粘包与拆包

**结论**：TCP 是**字节流，没有消息边界**，"粘包"不是 TCP 的缺陷，而是应用层协议没有定义边界。

- **长度前缀**：先读固定长度的长度字段，再读 body；自定义 RPC、Kafka 协议常用。
- **分隔符**：用 `\r\n`、`\0` 等分隔；HTTP/1.1 头、Redis RESP 常用。
- **固定长度 / 自描述**：定长采集协议，或 TLV、Protobuf 这类自带长度的二进制格式。

**追问：为什么 `sleep` 或 `TCP_NODELAY` 不能解决粘包？** 它们只改变发送时机，不改变字节流语义；合并与拆分仍可能发生。正确做法永远是应用层定界。

### 4.5 Nagle 与延迟 ACK

**结论**：Nagle 限制"最多一个未确认的小包"，延迟 ACK 把 ACK 攒一攒再发；两者叠加在**特定条件下**会造成约 40ms 的写-读停顿，这是很多"偶发慢"的根源。

- **Nagle**：有小包未确认时，后续小包先缓存，等 ACK 或凑够 MSS 再发；适合批量、不适合交互。
- **延迟 ACK**：Linux 通常在 40ms 量级后确认，上限约 200ms；收到乱序或满窗口时可立即 ACK。
- **组合问题**：只有 write-write-read、第一次小写未被确认、接收端延迟 ACK 且没有第二个段可立即触发确认等条件同时成立，才会出现 40ms 卡顿；一次写完、`TCP_NODELAY` 或 `TCP_QUICKACK` 都会让这个组合不成立。
- **解法**：交互式协议开 `TCP_NODELAY`；批量写用 `writev`/缓冲；HTTP/2 与 QUIC 默认不等 ACK。Nagle 与延迟 ACK 的细节见 [TCP 可靠传输与流量控制](tcp-reliability-and-flow-control.md)。

---

## 5. TCP 拥塞控制

### 5.1 经典四阶段

**结论**：Reno 系列用 **慢启动 → 拥塞避免 → 快重传 → 快恢复** 四个阶段，把"网络能承受多少"试探出来，核心是 AIMD（加性增、乘性减）。

| 阶段 | 触发 | cwnd 行为 |
| --- | --- | --- |
| 慢启动 | 连接开始或超时后 | 每个 RTT 翻倍，直到 ssthresh |
| 拥塞避免 | cwnd ≥ ssthresh | 每个 RTT 加 1 MSS，线性增长 |
| 快重传 | 3 个重复 ACK | 立即重传丢失段，不等待 RTO |
| 快恢复 | 快重传后 | ssthresh = cwnd/2，cwnd 降到 ssthresh 附近继续线性增长 |

- **初始窗口**：RFC 6928 把初始 cwnd 提到 10 MSS，Linux 默认也是 10，短连接首屏因此受益。
- **超时 vs 快速重传**：超时说明严重拥塞，cwnd 回到 1 MSS 重新慢启动；快速重传只减半，保留一定吞吐。
- **AIMD 的公平性**：多条流共享瓶颈时，加性增让它们逐步靠近，乘性减让它们一起退让，长期趋于公平。

### 5.2 cwnd 与 rwnd：两个窗口，两个对象

| 维度 | rwnd（接收窗口） | cwnd（拥塞窗口） |
| --- | --- | --- |
| 谁维护 | 接收方 | 发送方 |
| 保护对象 | 接收方缓冲区 | 网络瓶颈 |
| 通告方式 | TCP 头窗口字段 | 不直接传输，发送方内部变量 |
| 调整依据 | 应用读取速度、缓冲大小 | ACK、丢包、RTT、ECN |
| 实际发送上限 | `min(cwnd, rwnd)` | 同左 |

**追问：接收方很闲但网络很堵，哪个窗口起作用？** cwnd。反过来，接收方应用读得慢，rwnd 收缩，即使网络空闲也发不快。排障时要区分"零窗口"（接收侧慢）和"大量重传"（网络侧丢包）。

### 5.3 CUBIC：Linux 的默认答案

**结论**：CUBIC 用**三次函数**描述 cwnd 随"距上次拥塞的时间"增长，增长曲线与 RTT 无关，在高 BDP 长肥管道上比 Reno 更充分；Linux 自 2.6.19 起默认，RFC 9438 是现行规范。

- **凹形增长**：刚拥塞后增长快，接近上次拥塞点时变慢，远离后再次加速，兼顾收敛与探测。
- **RTT 公平性**：增长基于时间而非 RTT，避免低 RTT 流抢占高 RTT 流。
- **仍以丢包为信号**：缓冲区深的链路上，CUBIC 会把队列填满才降速，带来 bufferbloat。

### 5.4 BBR：把网络当成可测量的管道

**结论**：BBR 不再把"丢包"当拥塞信号，而是**持续估计瓶颈带宽与最小 RTT**，用 `BDP = bandwidth × minRTT` 决定发送速率，并用 pacing 均匀发送。

- **两个估计器**：max bandwidth filter（一段时间内的最大发送速率）与 min RTT filter（一段时间内的最小 RTT）。
- **四个状态**：Startup（指数探测）、Drain（排空启动期队列）、ProbeBW（周期性加速探测带宽）、ProbeRTT（周期性降速测最小 RTT）。
- **优势**：高丢包但未拥塞的链路（如跨洋、无线）吞吐明显更好，排队延迟更低。
- **边界**：与 CUBIC 共享瓶颈时可能不公平；深缓冲下 BBRv1 仍可能占队；v2/v3 引入 ECN、丢包与公平性修正，但部署取决于内核与 CDN。

**追问：BBR 为什么在弱网视频里效果好？** 弱网丢包多来自随机误码而非拥塞，CUBIC 会把误码当拥塞猛降 cwnd；BBR 以带宽和 RTT 为准，不会因零星丢包误降，所以更能跑满可用带宽。

### 5.5 BDP 与 bufferbloat

**结论**：**BDP = 带宽 × RTT**，它决定"在途数据量"；窗口小于 BDP 时吞吐被窗口卡住，缓冲区远大于 BDP 时排队延迟爆炸。

- 例：1 Gbps、RTT 100ms → BDP = 12.5 MB；默认 64KB 窗口只能跑约 5 Mbps，必须开窗口缩放。
- **bufferbloat**：家用路由器、虚拟化网卡的大缓冲让队列长期满载，RTT 从 20ms 涨到几百 ms；对策是 fq_codel、CAKE、合理的队列上限与 ECN。
- **观测**：`ss -ti` 看 cwnd、rtt、retrans；`tc -s qdisc` 看队列与丢包；`mtr` 看逐跳延迟。

### 5.6 QUIC 的异同

QUIC 仍需要拥塞控制，但把它放在用户态：**每个流独立流量控制 + 连接级流量控制**，ACK 帧支持更细的确认与时间戳，丢包恢复按包号而非字节序号，避免 TCP 的重传歧义。RFC 9002 的默认参考是 NewReno，CUBIC/BBR 是实现的选配，可随应用灰度切换，这是它相对内核 TCP 的工程优势。详见 [TCP 拥塞控制](tcp-congestion-control.md) 与 [HTTP 版本演进](http-evolution-and-performance.md)。

---

## 6. DNS 与 CDN

### 6.1 解析流程：递归与迭代

**结论**：**客户端到递归解析器是递归**（你办事，它跑腿），**递归解析器到根/TLD/权威是迭代**（每次只告诉你下一站）。

```mermaid
flowchart TD
    A[浏览器缓存] --> B[系统缓存与 hosts]
    B --> C[递归解析器]
    C --> D[根服务器]
    D --> E[顶级域服务器]
    E --> F[权威服务器]
    F --> C
    C --> A
```

完整顺序：浏览器 DNS 缓存 → 操作系统缓存 / hosts → 本地递归解析器（运营商或 8.8.8.8、223.5.5.5）→ 根（返回 TLD 地址）→ TLD（返回权威 NS）→ 权威（返回 A/AAAA/CNAME）→ 逐级缓存并按 TTL 返回。

**追问：递归解析器为什么能扛住全球流量？** 各级缓存 + 负缓存 + anycast。根服务器只有 13 个"标识"（a~m），但通过 anycast 部署了上千个实例；真正的压力在递归层，所以公共 DNS 的 SLA 很关键。

### 6.2 记录类型

| 类型 | 含义 | 典型用途 |
| --- | --- | --- |
| A / AAAA | IPv4 / IPv6 地址 | 站点解析 |
| CNAME | 别名，指向另一个域名 | CDN 接入、子域托管 |
| MX | 邮件交换 | 邮件路由 |
| TXT | 文本 | SPF、DKIM、域名验证 |
| NS | 权威服务器 | 区域委派 |
| SOA | 区域起始授权 | 主从、负缓存 TTL |
| SRV | 服务与端口 | 服务发现 |
| PTR | 反向解析 | IP → 域名 |
| CAA | 允许签发证书的 CA | 证书治理 |
| HTTPS / SVCB | 服务绑定与参数 | HTTP/3、ALPN、端口提示 |

**追问：为什么根域名不能直接 CNAME？** CNAME 不能与 SOA/NS 共存，根域必须有 SOA 和 NS；需要别名时用 ALIAS/ANAME 或厂商的 CNAME flattening。

### 6.3 缓存与 TTL

- **TTL 是上限不是承诺**：解析器可以提前淘汰，也可能因负缓存保留 NXDOMAIN；改解析后不是立刻全球生效。
- **负缓存**：RFC 2308 用 SOA 的 MINIMUM 与 TTL 的较小值缓存 NXDOMAIN/NODATA。
- **调度类记录 TTL 要短**：故障切换、灰度、CDN 调度通常设 30~300 秒；静态站点可以长一些。
- **CNAME 链**：每跳都增加解析延迟，链越长越容易超时；CDN 接入常见 `www → cdn.example.net → 边缘节点`。

### 6.4 安全与加密 DNS

**结论**：DNS 设计时没有认证，**缓存投毒、伪造响应、劫持**都是原生风险；DNSSEC 解决完整性，DoT/DoH/DoQ 解决机密性，两者互补但不能互相替代。

| 机制 | 解决什么 | 端口/承载 | 边界 |
| --- | --- | --- | --- |
| DNSSEC | 响应完整性与来源认证 | 53（可 TCP/UDP） | 不加密，部署复杂，验证率低 |
| DoT | 传输加密 | 853/TCP | 可被识别与阻断 |
| DoH | 传输加密并混入 HTTPS | 443/TCP | 企业难审计，需策略配合 |
| DoQ | 基于 QUIC 的加密 DNS | 853/UDP | 生态较新 |

**追问：有了 HTTPS 为什么还要 DNSSEC？** HTTPS 保护的是"连上服务器之后"，DNS 决定"连到谁"；攻击者篡改 DNS 可以把域名指向自己的服务器，再用合法证书（或用户忽略警告）完成中间人。DNSSEC 从源头保证解析结果没被改。

### 6.5 CDN：把内容搬到离用户更近的地方

**结论**：CDN 的本质是**就近接入 + 分层缓存 + 回源收敛**，调度靠 DNS、anycast 或 HTTP 302，命中率与回源率是核心指标。

- **接入方式**：CNAME 到 CDN 域名；或 NS 委派；或 anycast 同一 IP。
- **缓存层次**：边缘节点 → 区域/父层 → 源站；边缘未命中回父层，父层未命中才回源。
- **缓存键**：URL + 查询串 + Vary 头 + 设备/区域；缓存键设计不当会导致命中率低或串内容。
- **刷新与预热**：刷新让旧内容失效（有延迟），预热提前把热点内容推到边缘。
- **动态加速**：动态请求不走缓存，走优化过的骨干链路、连接复用与协议优化。
- **一致性**：CDN 是最终一致，发布后要接受短暂旧内容；用内容哈希文件名做长缓存最稳。

**追问：CDN 回源带宽突然升高怎么查？** 先看命中率与状态码：缓存键变化（多了随机参数）、TTL 太短、源站返回不可缓存头、刷新过于频繁、攻击流量绕过缓存，都会抬高回源。详见 [DNS、CDN 与负载均衡](dns-cdn-and-load-balancing.md)。

---

## 7. HTTP 语义与缓存

### 7.1 方法与幂等

**结论**：方法的核心属性是**安全（safe）**与**幂等（idempotent）**；GET 安全且幂等，POST 两者都不，PUT/DELETE 幂等但不安全。

| 方法 | 安全 | 幂等 | 可缓存 | 典型语义 |
| --- | --- | --- | --- | --- |
| GET | 是 | 是 | 是 | 获取资源 |
| HEAD | 是 | 是 | 是 | 只要头 |
| POST | 否 | 否 | 少数 | 创建/处理，非幂等 |
| PUT | 否 | 是 | 否 | 整体替换 |
| PATCH | 否 | 否 | 否 | 局部修改 |
| DELETE | 否 | 是 | 否 | 删除 |
| OPTIONS | 是 | 是 | 否 | 能力探测、CORS 预检 |

**追问：GET 和 POST 的本质区别？** 语义，不是"能不能带 body"或"谁更安全"。GET 用于获取、可缓存、可被浏览器预取；POST 用于改变状态、默认不缓存。把敏感数据放 GET 会进日志、历史记录和 Referer，这是实践问题，不是协议禁止。

### 7.2 状态码：三组最易混的

| 组别 | 码 | 含义 | 易混点 |
| --- | --- | --- | --- |
| 重定向 | 301 / 308 | 永久 | 301 可能把 POST 改成 GET，308 保持方法 |
| 重定向 | 302 / 307 | 临时 | 302 历史行为会改方法，307 保持方法 |
| 重定向 | 303 | 见其他 | 明确要求用 GET 访问新位置 |
| 客户端 | 401 / 403 | 未认证 / 无权限 | 401 应带 `WWW-Authenticate` |
| 客户端 | 404 / 410 | 不存在 / 已删除 | 410 更明确，但很少用 |
| 服务端 | 502 / 504 | 上游坏响应 / 上游超时 | 502 是"回了但不对"，504 是"没等到" |
| 限流 | 429 | 请求过多 | 配合 `Retry-After` |
| 缓存 | 304 | 未修改 | 无响应体，用于协商缓存 |

**追问：499 是什么？** nginx 的自定义日志状态码，表示客户端在服务端响应前主动断开，不是 HTTP 标准码；看到大量 499 要查客户端超时或用户取消。

### 7.3 重定向：方法保留与缓存

| 码 | 永久性 | 方法变化 | 可缓存 | 适用 |
| --- | --- | --- | --- | --- |
| 301 | 永久 | 历史实现常把 POST 变 GET | 是 | 域名迁移、HTTPS 跳转 |
| 302 | 临时 | 历史实现常把 POST 变 GET | 默认不 | 临时跳转、登录后跳回 |
| 303 | 临时 | 强制 GET | 否 | POST 后跳结果页 |
| 307 | 临时 | 保持原方法 | 否 | 需要保留 POST 的临时跳转 |
| 308 | 永久 | 保持原方法 | 是 | 永久迁移且要保留方法 |

**实践**：对外 API 的永久迁移用 308，表单提交后的结果页用 303；不要用 302 承载"必须保留 POST"的语义。

### 7.4 强缓存与协商缓存

**结论**：**强缓存命中不发请求**（`Cache-Control: max-age` / `Expires`），**协商缓存发条件请求**（`If-None-Match` / `If-Modified-Since`），命中返回 304 无 body。

```mermaid
flowchart TD
    A[请求资源] --> B{本地缓存未过期}
    B -- 是 --> C[直接使用本地副本]
    B -- 否 --> D{有 ETag 或 Last-Modified}
    D -- 有 --> E[发条件请求]
    E --> F{服务端返回 304}
    F -- 是 --> G[复用本地副本]
    F -- 否 --> H[200 新响应]
    D -- 无 --> I[完整请求]
```

| 指令 | 含义 |
| --- | --- |
| `max-age=31536000` | 强缓存一年（相对时间） |
| `s-maxage=600` | 仅共享缓存（CDN）生效，优先级高于 max-age |
| `no-cache` | 可缓存，但每次使用前必须协商 |
| `no-store` | 完全不存储（含请求与响应） |
| `must-revalidate` | 过期后必须验证，不许用旧副本 |
| `immutable` | 有效期内不发起任何验证请求 |
| `stale-while-revalidate=60` | 过期后 60 秒内先返回旧值并后台刷新 |

- **ETag 优先于 Last-Modified**：ETag 是内容指纹，Last-Modified 只有秒级精度；`If-None-Match` 与 `If-Modified-Since` 同时存在时，前者优先。
- **强 ETag vs 弱 ETag**：`W/` 前缀表示语义等价但字节可能不同，适合压缩/动态生成内容。
- **启发式缓存**：没有显式新鲜度时，浏览器可能按 `(Date - Last-Modified) × 10%` 估算；不要依赖它。
- **HTML 与静态资源策略**：HTML 用 `no-cache` 保证及时更新，带哈希的 JS/CSS 用一年 `immutable`。

**追问：`no-cache` 和 `no-store` 的区别？** `no-cache` 允许存，但每次必须回源验证（可能 304）；`no-store` 根本不落盘，适合含敏感信息的响应。很多人把 `no-cache` 当"不缓存"，是常见错误。

### 7.5 Vary 与 CDN 缓存键

**结论**：`Vary` 告诉缓存"同一个 URL 还要按哪些请求头区分副本"；漏配会导致**内容串号**，过度配置会导致**命中率暴跌**。

- 常见：`Vary: Accept-Encoding`（gzip/br 不同副本）、`Vary: Origin`（CORS 响应不同）。
- 风险：`Vary: User-Agent` 几乎每个 UA 一个副本，CDN 命中率极低；`Vary: *` 等于不可缓存。
- CDN 侧还要看缓存键是否包含查询串、Cookie、设备类型；不同厂商默认不同。

### 7.6 Cookie：作用域与安全属性

| 属性 | 作用 | 实践 |
| --- | --- | --- |
| `Domain` | 允许发送的子域 | 不设则为当前主机，设了会扩大范围 |
| `Path` | 路径前缀匹配 | 不要用来做安全隔离 |
| `Expires` / `Max-Age` | 持久化 | 会话 Cookie 不设即随浏览器关闭 |
| `Secure` | 仅 HTTPS 发送 | 生产必须 |
| `HttpOnly` | JS 不可读 | 防 XSS 窃取会话 |
| `SameSite` | 跨站发送策略 | Chrome/Edge 80+ 默认 `Lax`；Firefox、Safari 未采用该默认（Safari 靠 ITP、Firefox 靠 TCP）；`None` 必须配 `Secure` |
| `__Host-` / `__Secure-` 前缀 | 强制安全约束 | `__Host-` 要求 Secure、Path=/、无 Domain |

**关键数字**：单个 Cookie 约 4KB，单域名数量有限（浏览器实现不同，约 180 个）；Cookie 会随每个匹配请求发送，过大直接拖慢首字节，甚至触发 431。**第三方 Cookie 现状（截至 2026 年 11 月）**：Chrome 已确认不淘汰第三方 Cookie，也不再推出独立的用户选择弹窗，继续由用户在设置中管理；Safari ITP 默认阻止；Firefox TCP 默认按顶层站点分区/隔离，不是完全阻止。做跨站嵌入必须准备无 Cookie 方案。

### 7.7 Session 与 Token

| 维度 | 服务端 Session | JWT / Token |
| --- | --- | --- |
| 状态 | 服务端存储 | 客户端持有，自包含 |
| 扩展 | 需要共享存储（Redis）或粘性会话 | 天然无状态，易水平扩展 |
| 撤销 | 删除即失效 | 难撤销，需要黑名单/短过期 |
| 安全 | Cookie + HttpOnly + SameSite | 存放位置关键，避免 localStorage 被 XSS 读取 |
| 适合 | 单体、后台管理 | 开放 API、跨域、微服务 |

**追问：JWT 放在 Cookie 还是 Authorization 头？** 浏览器同站用 HttpOnly Cookie + CSRF 防护更稳；跨域 API 用 Authorization 头，避免 Cookie 自动携带带来的 CSRF。JWT 的签名只保证完整性，不保证机密性，敏感信息不要放 payload。详见 [HTTP 语义、缓存与 Cookie](http-semantics-caching-and-cookies.md)。

---

## 8. HTTP 版本演进

### 8.1 版本全景

| 版本 | 规范 | 传输 | 连接复用 | 多路复用 | 头压缩 | 主要问题 |
| --- | --- | --- | --- | --- | --- | --- |
| HTTP/1.0 | RFC 1945 | TCP | 默认短连接 | 无 | 无 | 每请求一次握手 |
| HTTP/1.1 | RFC 9112 | TCP | 默认持久连接、管道化 | 无（管道化有 HOL） | 无 | 应用层队头阻塞 |
| HTTP/2 | RFC 9113 | TCP（浏览器要求 TLS） | 单连接 | 二进制分帧、多流 | HPACK | TCP 层队头阻塞 |
| HTTP/3 | RFC 9114 | QUIC over UDP | 单连接 | 独立流 | QPACK | UDP 可达性、CPU 成本 |

### 8.2 两层队头阻塞

**结论**：HTTP/1.1 的队头阻塞在**应用层**（前一个响应不完成，后面的排队），HTTP/2 解决了它却暴露了**TCP 层**的队头阻塞（一个包丢了，所有流一起等重传），HTTP/3 才把两者都解决。

- **HTTP/1.1**：管道化理论上可并发，但响应必须按序返回，前一个慢就全堵；浏览器干脆禁用，改用每域 6 个连接。
- **HTTP/2**：流是独立的，但所有流共享一条 TCP 连接；丢一个 TCP 段，内核按序交付，所有流的数据都被卡住。
- **HTTP/3**：QUIC 的流独立排序，丢包只影响所在流；跨流仍共享拥塞控制，但不再有全局 HOL。

### 8.3 HTTP/2：分帧、流与 HPACK

- **二进制分帧**：HEADERS、DATA、SETTINGS、WINDOW_UPDATE、RST_STREAM、GOAWAY、PING、CONTINUATION；帧头含长度、类型、标志、流 ID。
- **流**：一个请求/响应是一个 stream，有独立的流量控制窗口；连接级窗口防止单连接压垮对端。
- **HPACK**：静态表（61 项常用头）+ 动态表 + Huffman 编码；动态表按连接维护，索引化重复头，大幅减少开销。
- **优先级**：RFC 9113 废弃了旧的优先级树，改用 RFC 9218 的 Extensible Priorities（`priority` 头/帧）。
- **ALPN**：TLS 握手时协商 `h2`；浏览器不支持明文 h2c。

**追问：HTTP/2 为什么没想象中快？** 单连接把所有请求放在一个拥塞窗口里，丢包时全部受影响；服务端推送命中率低；队头阻塞从应用层转移到 TCP 层。HTTP/2 的收益主要在头压缩和多路复用，弱网下未必优于优化过的 HTTP/1.1。

### 8.4 HTTP/3 与 QUIC

**结论**：HTTP/3 = HTTP 语义 + QUIC 传输 + TLS 1.3，**1-RTT 建连、0-RTT 恢复、无 TCP 层 HOL、连接迁移**；代价是 UDP 可达性与实现复杂度。

- **握手合并**：QUIC 的传输握手携带 TLS 1.3 的 ClientHello，密钥协商与传输参数一次完成。
- **0-RTT**：会话恢复时客户端可立即发早期数据，但存在**重放风险**，只应用于幂等请求，服务端要做防重放。
- **连接迁移**：手机从 Wi-Fi 切 4G，四元组变了，但 Connection ID 不变，连接不断。
- **发现方式**：响应头 `Alt-Svc: h3=":443"; ma=86400`，或 DNS 的 HTTPS/SVCB 记录。
- **部署现实**：截至 2026 年 11 月，主流浏览器与大型 CDN 已普遍支持，但是否启用要看用户网络对 UDP 的放行情况，通常与 HTTP/2 并存灰度。

### 8.5 服务端推送与 103

- **Server Push 为什么被放弃**：推送的资源客户端可能已有缓存，命中率低；推送会占用连接带宽、干扰优先级；调试与缓存语义复杂。RFC 9113 仍保留 push，只说明它「difficult to use effectively」；真正退场的是实现：Chrome 106、Firefox 132、nginx 1.25.1，规范废弃的是 PRIORITY 帧与旧优先级信令。
- **103 Early Hints**：服务端在最终响应前先回 `103`，带上 `Link: rel=preload`，让浏览器提前拉关键资源；适合 SSR 首屏，CDN 与源站都要支持。Safari 17+ 只处理其中的 `preconnect`，不处理 `preload`。

**性能实践**：优先 TLS 1.3 + HSTS、HTTP/3、连接复用与缓存分层；`preconnect`/`preload` 要克制，压缩静态资源用 Brotli、动态压缩注意 BREACH。详见 [HTTP 版本演进与性能](http-evolution-and-performance.md)。

---

## 9. HTTPS 与 TLS

### 9.1 HTTPS 解决什么

**结论**：HTTPS = HTTP + TLS，提供**机密性、完整性、身份认证**三件事；它不是"给 HTTP 加个锁"，而是把 HTTP 报文放进一个经过认证的加密通道。

- **机密性**：对称加密（AES-GCM、ChaCha20-Poly1305）加密应用数据。
- **完整性**：AEAD 同时校验，防篡改。
- **身份认证**：证书链把域名与公钥绑定，由受信 CA 背书。
- **密钥交换**：非对称算法（ECDHE）协商出对称密钥，非对称只用于握手。

### 9.2 证书链

**结论**：浏览器信任的是**根证书**（内置在信任库），服务器发送的是**叶证书 + 中间证书**，验签链一路走到根；缺中间证书是最常见的"部分客户端报错"原因。

| 检查项 | 内容 | 常见故障 |
| --- | --- | --- |
| 签名链 | 叶 → 中间 → 根，逐级验签 | 缺中间证书、顺序错 |
| 域名 | SAN 包含访问域名 | 只配了 CN，现代浏览器看 SAN |
| 有效期 | 起止时间 | 过期、时钟漂移 |
| 用途 | `serverAuth` EKU | 用了客户端证书 |
| 吊销 | CRL / OCSP / 浏览器压缩吊销集 | OCSP 超时导致握手变慢 |

**关键数字（截至 2026 年 11 月）**：公共 CA 签发的 TLS 证书最长有效期已从 398 天降到 **200 天**（CA/Browser Forum SC-081v3，2026-03-15 生效；2027-03 起进一步降到 100 天），证书自动化（ACME）从"可选"变成"必需"。

**追问：为什么有的客户端报证书错误，浏览器却正常？** 浏览器会自动补全中间证书（AIA 拉取）并缓存，命令行工具、Java 客户端、旧 Android 不一定；所以服务端必须配置完整链。

### 9.3 TLS 1.2 与 TLS 1.3

| 维度 | TLS 1.2 | TLS 1.3 |
| --- | --- | --- |
| 完整握手 RTT | 2-RTT | 1-RTT |
| 密钥交换 | RSA 或 (EC)DHE | 只允许 (EC)DHE / PSK |
| 前向安全 | 可选（取决于套件） | 默认具备 |
| 证书加密 | 否 | 是（EncryptedExtensions 之后） |
| 套件 | 多而杂（CBC、RC4 等历史包袱） | 精简为 AEAD + HKDF |
| 恢复 | Session ID / Ticket | PSK + 0-RTT |
| 压缩 | 支持（有 CRIME 风险） | 移除 |

**TLS 1.3 握手（1-RTT）**：ClientHello（带 key_share、支持的套件、SNI）→ ServerHello（选套件、key_share）+ EncryptedExtensions + Certificate + CertificateVerify + Finished → 客户端 Finished，随后即可发应用数据。证书在密钥派生之后发送，因此是加密的。

**追问：TLS 1.3 为什么更快？** 一是握手合并到 1-RTT；二是客户端在 ClientHello 里就带上 key_share，省去"协商组再交换"的一轮；三是会话恢复支持 0-RTT；四是套件精简，减少协商与历史算法开销。

### 9.4 前向安全与 0-RTT

- **前向安全**：长期私钥泄露，不会导致历史会话被解密；TLS 1.3 完整握手强制 (EC)DHE，每次会话临时密钥（PSK 恢复的会话不额外提供新的前向安全）。
- **0-RTT 的风险**：早期数据可被攻击者截获重放；只能用于幂等请求（GET/HEAD），服务端要维护 anti-replay 窗口，且不能把 0-RTT 数据用于有副作用的操作。
- **会话恢复**：Session Ticket / PSK 减少完整握手；ticket 密钥要轮换，否则长期泄露风险。

### 9.5 HSTS、mTLS 与中间人

- **HSTS**：`Strict-Transport-Security: max-age=31536000; includeSubDomains; preload`，让浏览器后续强制 HTTPS，内置 307 跳转；首次访问仍可能被降级，preload 列表把域名硬编码进浏览器。
- **mTLS**：客户端也出示证书，服务端验证；常用于服务网格、开放银行、IoT。它解决"服务端信任客户端"，不解决"客户端信任服务端"。
- **中间人**：企业代理用自签 CA 解密流量；防御靠证书固定（pinning）、HSTS、证书透明度（CT）、ECH。抓包工具能解密 HTTPS，本质是客户端信任了它的 CA。

**运维要点**：TLS 终止在 LB/CDN，证书集中管理；开启 OCSP Stapling 与会话复用；证书用 ACME 自动续签（200 天有效期下是必需项）。

**追问：TLS 握手慢怎么定位？** `curl -w '%{time_appconnect}'` 看握手总耗时；`openssl s_client -connect host:443 -servername host -tlsextdebug` 看证书链与协议版本；若 DNS 与 TCP 都快、只有 appconnect 慢，查 OCSP、证书链大小、密钥交换算法与 LB 到源站的二次握手。

---

## 10. 实时通信

### 10.1 选型：先看方向，再看协议

| 方案 | 方向 | 承载 | 自动重连 | 优点 | 局限 |
| --- | --- | --- | --- | --- | --- |
| 短轮询 | 客户端拉 | HTTP | 应用实现 | 最简单、兼容性最好 | 延迟高、空请求多 |
| 长轮询 | 客户端拉 | HTTP | 应用实现 | 准实时、兼容好 | 占连接、服务端 hold 成本 |
| SSE | 服务端推 | HTTP | 浏览器内置 | 轻量、文本、断点续传 | 单向、HTTP/1.1 受 6 连接限制 |
| WebSocket | 双向 | TCP（HTTP Upgrade） | 应用实现 | 全双工、低开销 | 有状态、扩展复杂 |
| WebTransport | 双向 | HTTP/3（QUIC） | 应用实现 | 多流、可不可靠、低延迟 | 浏览器与网络支持较新 |

### 10.2 WebSocket

**结论**：WebSocket 用一次 HTTP/1.1 Upgrade 握手把连接"升级"为全双工帧协议（RFC 6455），之后不再有 HTTP 语义。

- **握手**：`GET` + `Upgrade: websocket` + `Connection: Upgrade` + `Sec-WebSocket-Key` + `Sec-WebSocket-Version: 13`；服务端回 `101 Switching Protocols`，`Sec-WebSocket-Accept = base64(SHA1(key + 258EAFA5-E914-47DA-95CA-C5AB0DC85B11))`。
- **帧**：FIN、opcode（0x1 文本、0x2 二进制、0x8 关闭、0x9 ping、0xA pong）、mask、payload length；**客户端到服务端的帧必须掩码**，服务端不掩码。
- **关闭**：1000 正常、1001 离开、1006 异常（不会出现在线路上）、1011 服务端错误；关闭有双向挥手。
- **没有自动重连**：断线重连、心跳、去重、补偿都要应用自己做。

### 10.3 SSE 与长轮询

- **SSE**：`Content-Type: text/event-stream`，事件以 `data:`、`id:`、`retry:` 行组成；浏览器 `EventSource` 自动重连并带 `Last-Event-ID`，适合通知、日志、行情。
- **SSE 的坑**：HTTP/1.1 下同域 6 个连接会被多个标签页耗尽；代理缓冲会攒住事件，要关 buffering（nginx `X-Accel-Buffering: no`）；只支持文本，二进制要 base64。
- **长轮询**：服务端 hold 请求直到有数据或超时（30~60 秒），客户端立即重发；实现简单，但每次重建 HTTP 开销，服务端要管理大量挂起连接。

### 10.4 连接生命周期

- **心跳**：30 秒左右 ping/pong，间隔要小于 NAT/代理 idle 超时。
- **重连与恢复**：指数退避 + 抖动；用游标、`Last-Event-ID` 或消息序号补拉断线期间的数据。
- **认证与多标签页**：握手带 token 或首帧认证；多标签页共享连接或 leader 选举，避免重复订阅。
- **背压**：服务端限制发送队列，慢消费者降级或断开。

### 10.5 水平扩展

**结论**：WebSocket 是**有状态长连接**，扩展的核心是"连接落在哪台网关"与"消息如何跨节点广播"。

- **接入层**：L7 网关维持连接，按 `uid`/`room` 做一致性哈希，尽量让同一房间落在同一节点。
- **广播**：单机内用本地表，跨机用 Redis Pub/Sub、Kafka 或专用消息总线；不要用数据库轮询。
- **容量**：百万连接的关键是 epoll/IO 多路复用、每连接内存（几十 KB）、fd 上限、GC 停顿与心跳定时器；单机 10 万级是常见工程目标，百万级要专门优化。
- **降级**：连接数超限时拒绝或降级到 SSE/长轮询；发布时先摘流量再优雅关闭。

详见 [实时通信](websocket-sse-and-realtime.md)。

---

## 11. 跨域与 Web 安全

### 11.1 同源策略

**结论**：同源 = **协议 + 主机 + 端口**完全相同；同源策略限制的是**读取**（DOM、Cookie、localStorage、XHR 响应），不是"能不能发请求"。

- 跨源写请求（表单、`<img>`、`<script>`）一直可以发，这正是 CSRF 的基础。
- CORS 是服务端用响应头声明允许哪个源读取响应，浏览器据此决定是否把响应交给 JS。它只约束浏览器，`curl`、服务端到服务端调用不受影响，也不是访问控制。
- `document.domain` 已废弃；跨域隔离用 `COOP`/`COEP`/`CORP`。

### 11.2 CORS：简单请求与预检

**结论**：简单请求直接发，浏览器看响应头决定是否放行；非简单请求先发 `OPTIONS` 预检，服务端放行后才发真实请求。

- **简单请求**：GET/HEAD/POST，只带安全头，`Content-Type` 限 `text/plain`、`multipart/form-data`、`application/x-www-form-urlencoded`。
- **预检触发**：PUT/DELETE/PATCH、自定义头、`application/json` 等非安全列表内容、`ReadableStream` 或 XHR `upload` 监听；credentials 本身不触发预检，只影响响应可读性与通配符合法性。

- **响应头**：`Access-Control-Allow-Origin`、`Allow-Methods`、`Allow-Headers`、`Allow-Credentials`、`Expose-Headers`、`Max-Age`。
- **credentials**：`Allow-Origin` 不能是 `*`，必须是具体源，并加 `Vary: Origin`；`Allow-Credentials: true`。
- **预检缓存**：未下发 `Max-Age` 时规范默认 5 秒；Chrome 上限 7200 秒，Firefox 上限 86400 秒；`Max-Age` 太小会让预检风暴拖慢接口。
- **常见错误**：漏配 `OPTIONS` 路由、网关吞掉 CORS 头、`*` 与 credentials 同用、重定向后 Origin 丢失。

### 11.3 CSRF 与 SameSite

**结论**：CSRF 利用的是**浏览器自动携带 Cookie**，攻击者不需要读取响应，只要让受害者发出一个带副作用的请求。

| 防御 | 机制 | 边界 |
| --- | --- | --- |
| SameSite=Lax | 跨站 POST 不带 Cookie | 顶级 GET 导航仍会带，GET 不能有副作用 |
| CSRF Token | 服务端下发、请求带回、服务端校验 | 需要会话绑定，注意多标签页 |
| Double Submit | Cookie 与请求体/头各放一份随机值 | 子域可写 Cookie 时会失效 |
| Origin/Referer 校验 | 检查来源 | 隐私模式可能缺 Referer |
| 自定义头 | 跨站表单无法设置 | 依赖 CORS 预检 |

**现状（截至 2026 年 11 月）**：Chrome/Edge 80+ 默认 `SameSite=Lax`；Firefox、Safari 未采用该默认（Safari 靠 ITP、Firefox 靠 Total Cookie Protection）；不能把它当唯一防线，涉及资金的操作仍要 Token + 二次确认。

### 11.4 XSS 与 SSRF

- **XSS 与网络的交界**：XSS 在同源执行，CORS 管不住；防御靠输出转义、CSP、`HttpOnly` Cookie、Trusted Types。CSP 的 `connect-src` 能限制外联，但不能替代转义。
- **SSRF**：服务端被诱导访问内网/元数据地址（如 `169.254.169.254`），可窃取临时凭证。防御：目标白名单、禁止跟随重定向、解析后校验 IP、出网代理、元数据服务强制 Token（IMDSv2）。

### 11.5 DDoS

- **网络层/传输层**：SYN flood、UDP flood、DNS/NTP/memcached 反射放大；靠 anycast、清洗中心、SYN cookies、限速。
- **应用层**：HTTP Flood、Slowloris、CC；靠 WAF、人机校验、速率限制、连接超时。
- **资源层**：打满连接表、fd、带宽；靠容量冗余、弹性扩容、降级。

**结论**：DDoS 不可能靠单机参数解决，必须是**容量 + 清洗 + 应用层识别**的组合；内核参数只能提高单机存活时间。

### 11.6 纵深防御清单

- **DNS/传输**：DNSSEC、注册商锁、监控解析变更；TLS 1.2+、HSTS、禁用弱套件。
- **HTTP/会话**：CSP、`X-Content-Type-Options`、`Referrer-Policy`、CORS 最小放行；HttpOnly/Secure/SameSite、短过期、轮换。
- **应用/基础设施**：输入校验、输出转义、CSRF Token、权限校验；最小出网、WAF、限流、日志与告警。

详见 [同源策略、CORS 与常见网络攻击](cors-and-web-network-security.md)。

---

## 12. 负载均衡与网关

### 12.1 四层与七层

| 维度 | 四层 LB | 七层 LB |
| --- | --- | --- |
| 看到的信息 | 五元组：源/目的 IP、源/目的端口、协议 | HTTP 方法、URL、头、Cookie |
| 转发方式 | NAT、DR、IP 隧道 | 代理/反向代理 |
| 性能 | 高，内核或硬件转发 | 较低，需解析与重组 |
| 能力 | 连接级调度、健康检查 | 路由、灰度、重写、TLS 终止、鉴权、限流 |
| 典型 | LVS、云 SLB、IPVS | nginx、Envoy、Gateway、ALB |

**追问：为什么七层 LB 能做灰度而四层不能？** 四层按连接转发，识别五元组（源/目的 IP、源/目的端口、协议），不知道请求内容；TCP 连接本身用四元组标识。七层解析 HTTP 后可按 Header、Cookie、路径分流，但代价是必须终止或透传连接、消耗更多 CPU。

### 12.2 算法与健康检查

| 算法 | 适用 | 注意 |
| --- | --- | --- |
| 轮询 / 加权轮询 | 同构后端 | 不考虑实时负载 |
| 最少连接 | 长连接、请求耗时差异大 | 需要维护连接数 |
| 一致性哈希 | 缓存、会话、分片 | 扩缩容时迁移可控 |
| 源 IP 哈希 | 简单会话保持 | NAT 后大量用户同源 |
| 最短响应时间 | 异构后端 | 可能抖动 |

- **健康检查**：主动探活（HTTP/TCP）+ 被动摘除（连续失败）；要区分 liveness 与 readiness，避免把"启动中"当"死亡"。
- **会话保持**：Cookie 插入、源 IP 哈希、后端粘性；更好的做法是应用无状态化，把状态放 Redis。
- **超时与重试**：连接超时、读超时、重试次数要分层设置，避免重试风暴；只对幂等请求重试。

### 12.3 Kubernetes 中的 LB

| 资源 | 层次 | 作用 |
| --- | --- | --- |
| Service ClusterIP | L4 | 集群内虚拟 IP，kube-proxy 用 iptables/IPVS/nftables 转发 |
| NodePort | L4 | 在每个节点开 30000~32767 端口 |
| LoadBalancer | L4 | 云厂商 LB 接入 |
| Ingress | L7 | 基于域名/路径的 HTTP 路由，需 Ingress Controller |
| Gateway API | L7 | Ingress 的演进，支持更细的角色与协议 |

**追问：kube-proxy 的 iptables 和 IPVS 有什么区别？** iptables 用规则链做 DNAT，规模大时规则多、更新慢，负载均衡近似随机；IPVS 用哈希表，支持轮询、最少连接等算法，大规模服务性能更好。eBPF 方案（Cilium）则绕过 kube-proxy，直接在内核钩子做转发。

**边界**：LB 不是安全边界，鉴权仍要在应用层；七层重试会放大后端压力，必须配合熔断与预算；多级 LB 每层都要有超时与健康检查，否则故障定位会被层层掩盖。

---

## 13. 线上排查与调优

### 13.1 分层排查

**结论**：按 **DNS → TCP → TLS → HTTP → 应用 → 依赖** 的顺序收敛，先用一条命令判断"哪一层慢/断"，再深入该层。

| 层 | 先看什么 | 工具 |
| --- | --- | --- |
| DNS | 解析结果、耗时、TTL | `dig`、`nslookup`、`getent hosts` |
| 网络可达 | 丢包、RTT、路由 | `ping`、`mtr`、`traceroute` |
| 端口/连接 | 监听、状态、队列 | `ss`、`netstat`、`lsof` |
| TLS | 证书链、协议、握手耗时 | `openssl s_client`、`curl -w` |
| HTTP | 状态码、头、分段耗时 | `curl -v`、浏览器 DevTools |
| 应用 | 线程、GC、DB、下游 | APM、日志、`jstack`、`pprof` |
| 抓包 | 具体报文与重传 | `tcpdump`、Wireshark |

### 13.2 常用命令

```bash
# 分段耗时：DNS / TCP / TLS / 首字节 / 总耗时
curl -o /dev/null -s -w 'dns=%{time_namelookup} tcp=%{time_connect} tls=%{time_appconnect} ttfb=%{time_starttransfer} total=%{time_total}\n' https://example.com
# 连接状态、队列与 TCP 内部指标
ss -s && ss -lnt && ss -tan state time-wait | wc -l
ss -ti dst 10.0.0.1
# DNS 全链路、抓包与证书链
dig +trace example.com
tcpdump -i any -nn -s0 port 443 -w /tmp/https.pcap
openssl s_client -connect example.com:443 -servername example.com -showcerts
```

### 13.3 症状定位表

| 症状 | 高概率原因 | 下一步 |
| --- | --- | --- |
| `Connection refused` | 端口未监听、进程挂了、防火墙 REJECT | `ss -lnt`、看进程、看防火墙 |
| 连接超时 | 安全组丢包、路由不可达、SYN 队列满 | `mtr`、`ss -s`、看 LB |
| TLS 握手失败 | 证书过期/链不全、协议不匹配、SNI 错 | `openssl s_client` |
| 502 Bad Gateway | 上游进程崩、返回非法响应、连接被重置 | 看上游日志、健康检查 |
| 504 Gateway Timeout | 上游处理超时、DB 慢、线程池满 | 看上游耗时、线程栈、慢查询 |
| 499 | 客户端提前断开 | 客户端超时、用户取消、后端太慢 |
| DNS 偶发慢 | 递归超时、权威慢、负缓存 | `dig +trace`、换解析器对比 |
| TIME_WAIT 暴涨 | 短连接、主动关闭、端口耗尽 | 连接池、`tw_reuse`、扩端口 |
| CLOSE_WAIT 堆积 | 应用未 close、连接泄漏 | `lsof`、线程栈、代码审计 |
| 重传率高 | 丢包、MTU 黑洞、无线误码 | `ss -ti`、`mtr`、`tcpdump` |
| 零窗口 | 接收方应用读得慢 | 看应用消费速度、缓冲 |

### 13.4 内核参数取舍

| 参数 | 常见值 | 作用 | 风险 |
| --- | --- | --- | --- |
| `net.core.somaxconn` | 4096 | accept 队列上限 | 调大只缓冲，不解决 accept 慢 |
| `net.ipv4.tcp_max_syn_backlog` | 按内存推导，常见 1024~4096 | 关闭 syncookies 时影响 SYN queue 最后 1/4 保留 | 6.x SYN 队列满判断对比 `sk_max_ack_backlog` |
| `net.ipv4.tcp_syncookies` | 1 | SYN flood 应急 | 丢失部分选项 |
| `net.ipv4.tcp_tw_reuse` | 默认 2（仅 loopback）；对外复用设 1 | 复用 TIME_WAIT 出站连接 | 需时间戳，只影响出站 |
| `net.ipv4.tcp_fin_timeout` | 60 | FIN_WAIT_2 超时 | 不是 TIME_WAIT 时长 |
| `net.ipv4.ip_local_port_range` | 32768 60999 | 临时端口范围 | 约 2.8 万端口，NAT 场景易耗尽 |
| `net.ipv4.tcp_rmem` / `wmem` | 动态三值 | 收发缓冲 | 过大增加内存与延迟 |
| `net.ipv4.tcp_congestion_control` | cubic / bbr | 拥塞控制算法 | 需内核模块与灰度 |
| `net.core.netdev_max_backlog` | 16384 | 网卡收包队列 | 高 PPS 场景需调大 |

**原则**：先定位瓶颈，再改参数；一次只改一个，有基线、有回滚。内核参数是"止血"，不是"治病"。

### 13.5 容器网络

- **veth + bridge**：容器通过 veth pair 接到宿主机网桥，跨主机靠 overlay（VXLAN）或路由。
- **NAT 与 conntrack**：出网做 SNAT，conntrack 表满会丢包；高并发短连接要关注 `nf_conntrack_count`。
- **MTU**：VXLAN 额外 50 字节，容器 MTU 常设 1450；跨 overlay 的大包要 MSS clamping。
- **Service**：ClusterIP 是虚拟 IP，靠 kube-proxy/eBPF 转发；Pod 直接访问 Service 时也要经过 conntrack。
- **排查**：`nsenter` 进网络命名空间，`ip addr`、`ip route`、`ss`、`tcpdump` 在容器内看。

详见 [网络排查与调优](network-troubleshooting-and-tuning.md)。

---

## 14. 快问快答 40 题

| # | 问题 | 一句话答案 |
| --- | --- | --- |
| 1 | OSI 七层 | 物理、链路、网络、传输、会话、表示、应用 |
| 2 | TCP/IP 四层 | 网络接口、网络、传输、应用 |
| 3 | 封装顺序 | 应用数据 → TCP 段 → IP 包 → 以太帧 |
| 4 | MTU 与 MSS | MTU 1500，IPv4 TCP MSS 1460，IPv6 1440 |
| 5 | TCP vs UDP | 可靠有序字节流 vs 不可靠数据报 |
| 6 | UDP 为什么快 | 无握手、无状态、无重传、无拥塞控制、头小 |
| 7 | QUIC 为什么基于 UDP | 避开中间件僵化、用户态演进、多流、连接迁移 |
| 8 | 三次握手 | SYN、SYN+ACK、ACK，同步双方 ISN |
| 9 | 为什么三次 | 首要防旧重复 SYN；两次也无法确认 SYN+ACK 被收到，四次可合并 |
| 10 | 四次挥手 | 两个方向各一次 FIN+ACK，全双工独立关闭 |
| 11 | TIME_WAIT 作用 | 重发最后 ACK、让旧报文消亡 |
| 12 | TIME_WAIT 多久 | RFC 2MSL 理论 4 分钟；Linux 实现固定 60 秒 |
| 13 | CLOSE_WAIT 原因 | 对端已 FIN，本端应用未 close |
| 14 | SYN flood 防御 | syncookies、调大队列、清洗、anycast |
| 15 | accept 队列满 | 应用 accept 慢；`ss -lnt` 的 Recv-Q 接近 Send-Q |
| 16 | TCP 可靠性来源 | 序号、确认、重传、排序去重、校验和、窗口 |
| 17 | 重传机制 | 超时重传 + 3 重复 ACK 快速重传 + RACK |
| 18 | SACK 是什么 | 选择性确认，只重传缺失区间 |
| 19 | 滑动窗口 | 接收方通告 rwnd，发送方按 min(cwnd,rwnd) 发送 |
| 20 | 流量 vs 拥塞 | 保护接收方 vs 保护网络 |
| 21 | 粘包怎么解 | 应用层定界：长度前缀、分隔符、固定长度 |
| 22 | Nagle + 延迟 ACK | 特定条件下约 40ms 停顿，交互场景开 TCP_NODELAY |
| 23 | 慢启动 | 初始 10 MSS，每 RTT 翻倍到 ssthresh |
| 24 | cwnd vs rwnd | 发送方估网络 vs 接收方报缓冲 |
| 25 | CUBIC | 三次函数增长、RTT 公平，Linux 默认 |
| 26 | BBR | 估带宽与最小 RTT，pacing，不以丢包为信号 |
| 27 | BDP | 带宽 × RTT，决定在途数据量与窗口需求 |
| 28 | DNS 递归 vs 迭代 | 客户端到解析器递归，解析器到权威迭代 |
| 29 | 常用 DNS 记录 | A/AAAA、CNAME、MX、TXT、NS、SOA、HTTPS |
| 30 | DoH/DoT 端口 | DoH 443/TCP，DoT 853/TCP |
| 31 | CDN 原理 | 就近接入、分层缓存、回源收敛、DNS/anycast 调度 |
| 32 | 强缓存 vs 协商 | 不发请求 vs 发条件请求可能 304 |
| 33 | no-cache vs no-store | 可存但必须验证 vs 完全不存 |
| 34 | 301/302/307/308 | 永久/临时，307/308 保持方法，301/302 历史会改 GET |
| 35 | HTTP/2 多路复用 | 单 TCP 连接上多流并发，HPACK 压缩头 |
| 36 | HTTP/3 解决什么 | TCP 层队头阻塞、握手 RTT、连接迁移 |
| 37 | TLS 1.3 改进 | 1-RTT、强制前向安全、加密证书、套件精简 |
| 38 | 证书链 | 叶 → 中间 → 根，浏览器信任根，服务端要发中间 |
| 39 | HSTS | 强制后续 HTTPS，防降级，可 preload |
| 40 | WebSocket 握手 | HTTP Upgrade + Sec-WebSocket-Key，101 切换 |

补充的高频对比（不在 40 题内，但面试常问）：SSE 与 WebSocket 的选择看方向（单向用 SSE、双向用 WS）；CORS 预检解决非简单跨域；CSRF 靠 SameSite + Token；502 是上游坏响应、504 是上游超时。

---

## 15. 面试答题模板与反问

### 15.1 万能结构：现象 → 链路 → 定位 → 方案 → 权衡 → 结果

问"你排查过什么网络相关的线上问题"：

> **现象**：订单接口晚高峰偶发 504，监控显示 P99 从 300ms 涨到 5s，但 CPU、内存都不高。
> **链路**：请求路径是 CDN → 云 LB → Ingress → 订单服务 → MySQL。我先用 `curl -w` 分段，发现 DNS 与 TCP 正常，`time_starttransfer` 高，问题在后端。
> **定位**：`ss -s` 看到大量 CLOSE_WAIT，`ss -ti` 显示重传率不高；再看服务日志，下游库存服务连接池耗尽，线程阻塞在获取连接。根因是库存服务一次慢查询把连接占满，订单服务没有隔离。
> **方案**：库存调用加独立连接池与超时（连接 200ms、读 1s）；对非核心校验降级；Ingress 层把 504 超时从 60s 调到 10s，快速失败；补熔断与线程池隔离。
> **权衡**：没有直接扩容，因为瓶颈是慢查询而非容量；超时调短会牺牲少量成功率，但避免了请求堆积雪崩。
> **结果**：P99 回到 400ms，504 归零；沉淀了"每个下游独立超时 + 连接池隔离"的规范。

### 15.2 不会答时怎么办

- 不要编协议细节。可以说："这块我没有在生产上深挖过，我的理解是……（讲机制），不确定的地方我会查 RFC 或用 `tcpdump` 验证。"
- 把问题拉回熟悉的链路："这个问题和 TIME_WAIT 排查类似，本质都是连接生命周期与端口资源的问题……"
- 主动说出边界，比硬答更加分："这个结论在 NAT 场景下不成立，因为……"

### 15.3 可以反问的问题

- 你们的入口是四层还是七层 LB？HTTP/3 有没有灰度，UDP 放行情况怎么样？
- 线上排查主要靠什么？有没有全链路追踪和抓包平台？
- 长连接规模大概多少？WebSocket 的扩容和降级是怎么做的？
- 证书是自动续签吗？200 天有效期之后流程有没有调整？

---

## 16. 参考资料与一页速记

### 16.1 规范与权威文档

| 主题 | 文档 |
| --- | --- |
| IPv4 / IPv6 / CIDR | RFC 791、RFC 8200、RFC 4632 |
| ARP / NDP / NAT | RFC 826、RFC 4861、RFC 3022、RFC 1918 |
| TCP | RFC 9293（现行 TCP）、RFC 5681（拥塞控制）、RFC 6298（RTO）、RFC 2018（SACK）、RFC 7323（窗口缩放/时间戳）、RFC 6928（初始窗口）、RFC 8985（RACK）、RFC 9438（CUBIC）、RFC 3168（ECN）、RFC 7413（TFO） |
| UDP / QUIC | RFC 768、RFC 9000（QUIC）、RFC 9001（TLS）、RFC 9002（丢包恢复）、RFC 9369（QUIC v2）、RFC 9221（DATAGRAM） |
| DNS | RFC 1034/1035、RFC 2308（负缓存）、RFC 6891（EDNS0）、RFC 4033~4035（DNSSEC）、RFC 7858（DoT）、RFC 8484（DoH）、RFC 9250（DoQ）、RFC 9460（SVCB/HTTPS） |
| HTTP | RFC 9110（语义）、RFC 9111（缓存）、RFC 9112（HTTP/1.1）、RFC 9113（HTTP/2）、RFC 9114（HTTP/3）、RFC 7541（HPACK）、RFC 9204（QPACK）、RFC 8297（103）、RFC 6265（Cookie）、RFC 5861（stale-while-revalidate） |
| TLS / 证书 | RFC 8446（TLS 1.3）、RFC 5246（TLS 1.2）、RFC 5280（X.509）、RFC 6960（OCSP）、RFC 6962（CT）、RFC 6797（HSTS） |
| Web 平台 | WHATWG Fetch Living Standard（CORS/预检判定）、RFC 6265bis（Cookie 现行草案，截至 2026 年 11 月未分配 RFC 号） |
| 实时通信 | RFC 6455（WebSocket）、WHATWG HTML（SSE/EventSource）、W3C WebTransport |
| 运维参考 | Linux `ip-sysctl.txt`、nginx 官方文档、Kubernetes Service/Ingress 文档、MDN Web Docs |

书籍与课程：*High Performance Browser Networking*（Ilya Grigorik）、*TCP/IP 详解 卷 1*（Stevens）、《计算机网络：自顶向下方法》。

### 16.2 一页速记

**分层与链路**
1. OSI 七层是参照系，TCP/IP 四层是落地；封装逐层加头，MTU 1500 / MSS 1460。
2. 一次请求：DNS → TCP → TLS → HTTP → 渲染；每段都有独立失败信号，用 `curl -w` 分段定位。

**传输层**
3. TCP 可靠有序字节流，UDP 无连接数据报；QUIC 在 UDP 上重做可靠传输，为了演进自由与无 HOL。
4. TCP 头 20~60 字节，序号按字节，SYN/FIN 各占一个序号。

**连接管理**
5. 三次握手同步双向 ISN、防旧连接；四次挥手因全双工独立关闭。
6. TIME_WAIT 在主动关闭方，作用是重发最后 ACK + 旧报文消亡；RFC 的 2MSL 理论 4 分钟，Linux 实现固定 60 秒。
7. CLOSE_WAIT 堆积 = 应用没 close；SYN flood 打半连接队列，accept 慢打全连接队列。

**可靠性与拥塞**
8. 可靠性 = 序号 + 确认 + 重传 + 排序去重 + 校验和 + 窗口；SACK 只补空洞，RACK 按时间判丢包。
9. cwnd 保护网络，rwnd 保护接收方，实际发送取两者最小值。
10. CUBIC 以丢包为信号、三次函数增长；BBR 估带宽与最小 RTT，pacing 发送。
11. 粘包是应用层没定界；Nagle + 延迟 ACK 在 write-write-read 等条件同时成立时会造成约 40ms 停顿。

**DNS 与 HTTP**
12. 客户端到递归解析器递归，解析器到根/TLD/权威迭代；TTL 是上限，改解析不会立刻生效。
13. 强缓存不发请求，协商缓存可能 304；HTML 用 no-cache，哈希资源用 immutable。
14. `no-cache` 要验证，`no-store` 不落盘；301/302 历史会改方法，307/308 保持。
15. HTTP/2 解决应用层 HOL，HTTP/3 用 QUIC 解决 TCP 层 HOL；服务端推送规范保留、实现退场（Chrome 106、Firefox 132、nginx 1.25.1）。

**安全**
16. HTTPS = 机密性 + 完整性 + 身份认证；TLS 1.3 1-RTT、默认前向安全、证书加密。
17. 证书链叶 → 中间 → 根，服务端必须发中间证书；公共证书有效期 2026 年起 200 天。
18. CORS 是服务端声明允许哪个源读取响应，只约束浏览器；CSRF 靠 SameSite + Token；SSRF 防内网与元数据地址。

**实时与运维**
19. 单向推送用 SSE，双向用 WebSocket，QUIC 场景看 WebTransport；心跳要小于 NAT 超时。
20. 排障顺序 DNS → TCP → TLS → HTTP → 应用；先定位再调参，内核参数只止血。

**一句话**
> 网络面试的所有题，最终都指向同一个能力：**给定一条请求或一个故障，你能沿着分层把因果链讲清楚，并知道每一层的结论在哪里失效、该用什么证据去验证。**

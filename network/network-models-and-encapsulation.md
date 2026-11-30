# 分层模型与数据封装：一次请求的端到端旅程

> 一句话概括：分层模型不是要背的七层名词，而是一套「每层只解决一类问题、只依赖下层服务、只与对端同层对话」的工程约定；把一次 HTTPS 请求如何逐层加头、如何在服务端逐层剥开讲清楚，才能把「网络不通」拆成一组可验证的假设。

预计阅读时间：大约 75 分钟

所属主题：[计算机网络常见面试题总结](summary.md)

本文以 2026 年 11 月的协议现状与 Linux 6.12 LTS 之后的主线内核网络栈为基线；RFC 编号与关键字段对照 ietf.org、kernel.org 与 MDN 核对。第 4 节的命令与协议输出来自 macOS 26.3、curl 8.7.1 实机（2026-11-30），Linux 侧命令给出通用路径与可复现步骤。

---

## 0. 阅读路线

| 读者 | 建议章节 | 关注点 |
| --- | --- | --- |
| 初级 / 刚接触网络 | 1、2.1~2.4、4.1~4.6、附：一页速记 | 每层一句话职责、一次请求按顺序发生了什么 |
| 中级 / 日常开发 | 3 全部、4 全部、7.2~7.3 | 头部字段、MTU/MSS、抓包读法、时间账本 |
| 高级 / 准备面试 | 3.4、4.10、5、6、8 | 分片与 PMTUD、内核收包路径、分层的失效场景 |
| 资深 / 做架构选型 | 6.6、7.3、8 Q9 | NAT 与端到端、L4/L7 边界、什么时候不该加层 |

目录：

1. 为什么需要分层
2. 每层的职责与边界
3. 封装与解封装
4. 一次请求的端到端旅程
5. Linux 收包路径概览
6. 分层的边界与代价
7. 工程实践：排查、计时与选型
8. 高频追问集
9. 参考资料
附：一页速记

---

## 1. 为什么需要分层

### 1.1 协议、接口与对等通信

**结论**：分层的本质是把「端到端通信」拆成若干可替换的抽象；每一层只依赖下层提供的服务，只与对端同层「逻辑上」对话。

三个概念必须先分清：

- **协议（protocol）**：同层对等实体之间的规则，包含语法（字段与编码）、语义（字段含义与动作）、时序（谁先发、何时发）。TCP 的 `SYN → SYN-ACK → ACK` 是时序，IP 头的 `TTL` 是语义，以太网帧的字段布局是语法。
- **接口 / 服务（interface / service）**：相邻层之间的契约。上层不需要知道下层怎么实现，只需要知道「调用什么、得到什么」。TCP 向应用提供 `socket` API，不关心下面是以太网、Wi-Fi 还是 5G。
- **对等通信（peer-to-peer communication）**：逻辑上第 N 层只和第 N 层说话，但物理上数据是垂直穿过本机协议栈的。TCP 的「连接」只存在于两端主机的 TCP 层，中间路由器不维护 TCP 状态。

封装就是把上层的 SDU 加上本层的控制信息 PCI，变成本层的 PDU：

| 层 | SDU（上层交下来） | PCI（本层控制信息） | PDU |
| --- | --- | --- | --- |
| 应用层 | 用户数据 | HTTP 头、请求行 | 报文 message |
| 传输层 | 应用报文或字节流 | TCP 头 / UDP 头 | 段 segment / 数据报 datagram |
| 网络层 | 传输层段 | IP 头 | 包 packet |
| 链路层 | IP 包 | 帧头、帧尾 FCS | 帧 frame |
| 物理层 | 帧 | 前导码、编码 | 比特 bit |

解封装是逆过程：每一层读自己的头、做自己的校验、把载荷交给上一层。**每一层只应该「看懂」自己的头**，这是分层能独立演进的前提，也是后面所有「中间设备只能看到第几层」讨论的基础。

### 1.2 OSI 七层、TCP/IP 四层与教学五层

**结论**：OSI 是 ISO 的参考模型，TCP/IP 是互联网实际部署的模型，五层是教材为了讲清物理层而做的折中。面试时按「功能对应」回答，不要按「名字硬套」。

| OSI 七层 | TCP/IP 四层（RFC 1122） | 教学五层 | 典型协议 / 功能 |
| --- | --- | --- | --- |
| 应用层 | 应用层 | 应用层 | HTTP、DNS、SMTP、SSH |
| 表示层 | 应用层 | 应用层 | 编码、压缩、加密；常由应用或 TLS 承担 |
| 会话层 | 应用层 | 应用层 | 会话建立、维持、重建；常由应用或 TLS 承担 |
| 传输层 | 传输层 | 传输层 | TCP、UDP、QUIC |
| 网络层 | 网际层 | 网络层 | IP、ICMP、路由 |
| 数据链路层 | 网络接口层 | 链路层 | Ethernet、ARP、Wi-Fi |
| 物理层 | 网络接口层 | 物理层 | 编码、调制、光/电信号 |

面试里最容易打架的三个点，可以这样统一口径：

1. **「OSI 和 TCP/IP 怎么对应？」** 先给结论：OSI 七层是参考模型，TCP/IP 四层是事实标准，对应关系按功能而非名字。OSI 的上三层在 TCP/IP 中合并为应用层，因为会话与表示功能没有独立协议，通常由应用协议或 TLS 吸收。
2. **「TCP/IP 没有会话层，那会话在哪？」** 会话概念仍然存在：HTTP Cookie、TLS session、TCP 连接都是会话，只是不单独成层。说「没有会话层」不等于「没有会话」。
3. **「五层模型是哪来的？」** 它是 Kurose 等教材为了教学把网络接口层拆成链路层与物理层，不是 IETF 标准。面试可以用它讲封装，但不要说「互联网跑的是五层模型」。

### 1.3 分层的收益与代价

**收益**：

| 收益 | 具体表现 |
| --- | --- |
| 复用 | 「IP over everything，everything over IP」：下层换介质，上层不改 |
| 替换 | 链路层从以太网换 Wi-Fi/5G，HTTP 不变；应用从 HTTP/1.1 换 h2，IP 不变 |
| 分工 | 内核负责 L2~L4，用户态负责 L5~L7；网卡厂商、OS、应用各自演进 |
| 定位 | 把「网络不通」拆成有限个可验证假设，逐层排除 |
| 互操作 | 标准接口让不同厂商的设备可以对接 |

**代价**：

- **头部开销**：每层至少 20 字节，小包场景下开销比例惊人（见 3.3）。
- **信息隐藏**：上层看不到下层细节，跨层优化必须显式开口子，例如 ECN、PMTUD、MSS clamping、`SO_MARK`。
- **层间拷贝与上下文切换**：`sk_buff` 克隆、内核态与用户态拷贝；零拷贝只是绕过拷贝，不是消除协议处理。
- **端到端原则被中间盒破坏**：NAT、防火墙、TLS 终止、代理都让「端到端」变成「逐段」。
- **抽象泄漏**：应用以为「写 socket 就是发字节」，实际受 MTU、拥塞窗口、TLS 记录边界影响。

Saltzer、Reed、Clark 在 1984 年的端到端原则里说得很清楚：网络应尽量保持简单，把正确性放在端系统。分层是这条原则的实现手段，但 NAT 和中间盒恰恰在反向拉扯。

---

## 2. 每层的职责与边界

### 2.1 一张表看全

| 层 | 核心职责 | 典型协议 | PDU | 寻址标识 | 典型设备 | Linux 代表对象 |
| --- | --- | --- | --- | --- | --- | --- |
| 应用层 | 消息语义、表示、会话 | HTTP/1.1、HTTP/2、HTTP/3、DNS、WebSocket、gRPC | 报文 | URL、域名 | 无 | 用户态进程与库 |
| 传输层 | 进程到进程、复用分用、可靠性 | TCP、UDP、QUIC | 段 / 数据报 | 端口 | 四层负载均衡 | `struct sock`、`tcp_sock` |
| 网络层 | 主机到主机、路由、尽力而为 | IP、ICMP | 包 | IP 地址 | 路由器 | `sk_buff`、`fib_table` |
| 链路层 | 相邻节点成帧、差错检测、介质访问 | Ethernet、ARP、NDP、Wi-Fi、PPP | 帧 | MAC 地址 | 交换机、AP、网卡 | `net_device`、`napi_struct` |
| 物理层 | 比特传输、编码、调制 | 以太网 PHY、802.11 PHY、光模块 | 比特 | 无 | 中继器、集线器 | 网卡驱动、PHY |

### 2.2 应用层：协议是「语义」不是「传输」

**结论**：应用层定义「消息长什么样、什么含义」，不负责可靠到达；可靠到达由传输层或应用自己解决。

- HTTP/1.1 是文本协议，HTTP/2 是二进制分帧，HTTP/3 跑在 QUIC 上；三者语义大体一致（方法、状态码、头字段），传输形态完全不同。详见 [HTTP 版本演进与性能](http-evolution-and-performance.md)。
- DNS 负责域名到地址的解析，递归查询与迭代查询是两种不同的责任划分，细节见 [DNS、CDN 与负载均衡](dns-cdn-and-load-balancing.md)。
- WebSocket 的握手是一个 HTTP `Upgrade` 请求，握手完成后在同一条 TCP 连接上跑帧协议（RFC 6455）；它不是「另一种 HTTP」，而是借 HTTP 完成协议切换。详见 [WebSocket、SSE 与实时通信](websocket-sse-and-realtime.md)。
- 应用层协议可以自己实现可靠性，例如 QUIC 之上的 HTTP/3、基于 UDP 的 DNS 重试；「应用层 = 不可靠」是误解。

**边界**：应用层语义不能修复网络不可达或端口未监听；HTTP/1.1 的请求/响应仍依赖 TCP 的可靠有序，HTTP/3 则把可靠性下放给 QUIC，应用层只负责语义。

### 2.3 传输层：进程到进程

**结论**：传输层用端口做复用与分用，用四元组标识一条连接；TCP、UDP、QUIC 的差异决定了上层应用的形态。

- 四元组：源 IP、源端口、目的 IP、目的端口；加上协议号才能唯一标识一条连接。NAT 改的正是这个四元组。
- 端口范围：0~1023 知名端口，1024~49151 注册端口，49152~65535 动态端口（IANA）。Linux 默认临时端口范围是 `32768~60999`，见 `/proc/sys/net/ipv4/ip_local_port_range`。
- TCP 提供面向连接、可靠有序、流量控制、拥塞控制的字节流；**字节流没有消息边界**，应用要自己定长度前缀或分隔符。
- UDP 无连接、不可靠、保留消息边界、无拥塞控制；适合 DNS、音视频、游戏等「宁可丢也不等」的场景。
- QUIC 在 UDP 之上实现可靠传输、拥塞控制、多路复用与 TLS 1.3，属于传输层，但实现在用户态。

| 特性 | TCP | UDP | QUIC |
| --- | --- | --- | --- |
| 连接 | 三次握手 | 无 | 1-RTT / 0-RTT 握手 |
| 可靠有序 | 是 | 否 | 是，按流有序 |
| 拥塞控制 | 内核实现 | 无 | 用户态实现 |
| 加密 | 需外加 TLS | 需外加 DTLS | 内置 TLS 1.3 |
| 队头阻塞 | 连接级 | 无 | 无连接级；单流内仍有顺序 |
| 典型用途 | HTTP/1.1、HTTP/2、数据库 | DNS、VoIP、游戏 | HTTP/3、MASQUE |

**边界**：TCP 保证字节流可靠，但不保证应用消息边界；UDP 没有拥塞控制，大量发送会挤占同链路其他流量；QUIC 在用户态实现，CPU 开销与调试成本更高。重传、流量控制与拥塞控制的细节分别见 [TCP 可靠传输与流量控制](tcp-reliability-and-flow-control.md) 和 [TCP 拥塞控制](tcp-congestion-control.md)。

### 2.4 网络层：主机到主机

**结论**：IP 提供无连接、不可靠、尽力而为的分组交付；它不保证顺序、不重传，差错通过 ICMP 报告。

- 编址与路由：目的 IP 决定下一跳，路由表做最长前缀匹配；`ip route get` 可以直接问内核「这个目的地址会怎么走」。
- TTL（IPv4）或 Hop Limit（IPv6）每经过一个路由器减 1，减到 0 丢弃并回 ICMP Time Exceeded；`traceroute` 就是利用这个机制。
- 分片：IPv4 路由器可分片，IPv6 只允许源端分片；细节见 3.4。
- 一个容易被忽略的分层细节：BGP 跑在 TCP 179 上、OSPF 直接封装在 IP 协议号 89 里，它们是「为网络层服务的应用」，说明分层不是严格的上下级调用，而是职责划分。路由与 NAT 的细节见 [IP 编址、路由与 NAT](ip-addressing-routing-and-nat.md)。

**边界**：IP 只尽力而为，丢包、乱序、重复都可能发生；ICMP 常被防火墙过滤，依赖它的 PMTUD 与 traceroute 会失真。

### 2.5 链路层：相邻节点

**结论**：链路层负责「同一段链路上两个相邻节点」的成帧、差错检测和介质访问；它不关心端到端。

- 成帧：以太网帧有目的 MAC、源 MAC、EtherType、载荷、FCS；帧头帧尾让接收方能找到边界。
- 差错检测：FCS 是 32 位 CRC，只保证「这一段链路传输大概率没出错」，不保证端到端；出错通常直接丢弃，由上层重传。
- ARP：IPv4 地址到 MAC 的解析，广播请求、单播应答，只在同一广播域内有效；IPv6 用 NDP 的 NS/NA 完成同样的事（RFC 4861）。
- 交换机：自学习 MAC 表，按目的 MAC 转发，不修改帧（VLAN 除外）；广播帧（如 ARP 请求）会被泛洪到同一 VLAN 的所有端口。
- Wi-Fi：802.11 帧与以太网帧不同，AP 负责转换；802.11 MAC 层有自己的 ACK 与重传，和 TCP 重传是两层独立机制，别把「Wi-Fi 丢包」和「TCP 重传」混为一谈。

**边界**：ARP 不能跨广播域，FCS 只校验单段链路，链路层重传会增加延迟但不解决端到端丢包。

### 2.6 TLS 到底算哪一层

**结论**：工程上 TLS 是「传输层之上、应用层之下」的安全子层；教科书可以把它归入会话层/表示层；面试先讲事实，再补模型。

**机制**：

- TLS 提供机密性、完整性、身份认证，不改变 TCP 的字节流语义，只是在字节流上叠加记录层。
- TLS 记录层格式：ContentType 1 字节、legacy_record_version 2 字节、length 2 字节、fragment 至多 2^14 字节；AEAD 还会附加 16 字节认证标签。
- TLS 1.3（RFC 8446）把 ServerHello 之后的握手全部加密，删除静态 RSA 与静态 DH，所有公钥交换都提供前向保密；完整握手 1-RTT，会话恢复可 0-RTT。
- 与 HTTP 的关系：ALPN 协商 `h2`、`http/1.1`；SNI 在 ClientHello 中明文传输（ECH 可加密 SNI，RFC 9849 已标准化，DNS 引导见 RFC 9848；截至 2026 年 11 月部署仍有限）。
- HTTP/3 把 TLS 1.3 内嵌进 QUIC，用 CRYPTO 帧承载握手，TLS 不再是 TCP 之上的独立层，而是 QUIC 的组成部分。详见 [HTTPS 与 TLS](https-and-tls.md)。

**边界与追问**：

- 说「TLS 是表示层」在考试里能得分，但工程上会误导：TLS 不做数据格式转换（压缩、序列化），它做的是通道安全。
- TLS 终止在负载均衡时，端到端加密只到负载均衡；后面可能是明文，也可能是重新加密的 mTLS。
- TLS 不保护 IP、端口、SNI（除非 ECH），元数据仍然暴露。
- 为什么不用 IPsec 替代 TLS？IPsec 在网络层，对应用透明，但对 NAT 不友好、部署复杂、粒度粗；TLS 在传输层之上更容易穿越 NAT，也能按应用做细粒度控制。

---

## 3. 封装与解封装

### 3.1 从 HTTP 报文到比特

一个最小的 HTTP/1.1 请求：

```http
GET /index.html HTTP/1.1
Host: example.com
User-Agent: curl/8.7.1
Accept: */*

```

每行以 CRLF（`\r\n`）结尾，最后一行为空行，表示头结束。

它在协议栈里被逐层包裹：

```mermaid
flowchart TB
    A[HTTP 报文] -->|加 TCP 头| B[TCP 段]
    B -->|加 IP 头| C[IP 包]
    C -->|加以太网头与 FCS| D[以太网帧]
    D -->|加前导码与帧间隙| E[物理层比特流]
```

反过来，接收端从物理层开始逐层剥离：网卡校验 FCS、去掉帧头，内核读 IP 头决定本地交付或转发，TCP 按序号重组字节流，应用按 HTTP 语义解析。

注意前导码与 SFD 属于物理层，不属于以太网帧；FCS 属于帧尾。很多教材把「前导码 + 帧」统称为「以太网帧」，严格说并不准确。

### 3.2 各层头部关键字段

**以太网 II（DIX）帧**：

| 字段 | 长度 | 作用 |
| --- | --- | --- |
| 前导码 Preamble | 7 B | 物理层时钟同步，不属于帧 |
| SFD | 1 B | 帧起始定界符，不属于帧 |
| 目的 MAC | 6 B | 下一跳的链路层地址 |
| 源 MAC | 6 B | 发送方链路层地址 |
| 802.1Q 标签（可选） | 4 B | VLAN ID 与优先级 |
| EtherType | 2 B | 上层协议：IPv4 0x0800、IPv6 0x86DD、ARP 0x0806、VLAN 0x8100 |
| 载荷 | 46~1500 B | 上层 PDU，不足 46 B 要填充 |
| FCS | 4 B | 32 位 CRC，链路级差错检测 |

最小帧 64 字节（不含前导码/SFD），最大标准帧 1518 字节（含 VLAN 为 1522），巨型帧 9000 字节不是标准。Ethernet II 用 EtherType（≥ 0x0600），IEEE 802.3 用 Length（≤ 1500）并后接 LLC 头，二者靠该字段取值区分。

**IPv4 头**（RFC 791，20~60 字节）：

| 字段 | 长度 | 作用 |
| --- | --- | --- |
| Version / IHL | 4 + 4 bit | 版本号；首部长度，单位 4 字节 |
| DSCP / ECN | 8 bit | 服务类别与拥塞标记 |
| Total Length | 16 bit | 整个 IP 包长度，最大 65535 |
| Identification | 16 bit | 分片重组标识 |
| Flags / Fragment Offset | 3 + 13 bit | DF、MF 与片偏移 |
| TTL | 8 bit | 跳数上限，每经路由器减 1 |
| Protocol | 8 bit | 上层协议：TCP 6、UDP 17、ICMP 1 |
| Header Checksum | 16 bit | 只校验首部，逐跳重算 |
| Source / Destination | 32 + 32 bit | 源与目的 IP |
| Options | 0~40 B | 可选，较少使用 |

**IPv6 头**（RFC 8200，固定 40 字节）：

| 字段 | 长度 | 作用 |
| --- | --- | --- |
| Version / Traffic Class / Flow Label | 4 + 8 + 20 bit | 版本、流量类别、流标签 |
| Payload Length | 16 bit | 扩展头加上层数据的长度 |
| Next Header | 8 bit | 下一个头类型，扩展头链式串联 |
| Hop Limit | 8 bit | 等价于 IPv4 的 TTL |
| Source / Destination | 16 + 16 B | 源与目的 IPv6 地址 |

IPv6 把可选功能放进扩展头（逐跳选项、路由、分片、目的选项等），固定头更简单，路由器转发更快。

**TCP 头**（RFC 9293，20~60 字节）：

| 字段 | 长度 | 作用 |
| --- | --- | --- |
| Source / Destination Port | 16 + 16 bit | 源与目的端口 |
| Sequence Number | 32 bit | 本段首字节的序号 |
| Acknowledgment Number | 32 bit | 期望收到的下一个字节序号 |
| Data Offset / Reserved / Flags | 4 + 4 + 8 bit | 首部长度；4 位保留（历史 NS 位未采用）；CWR、ECE、URG、ACK、PSH、RST、SYN、FIN |
| Window | 16 bit | 接收窗口，配合窗口缩放可到 2^30 |
| Checksum | 16 bit | 覆盖伪首部、TCP 头与数据，端到端校验 |
| Urgent Pointer | 16 bit | 紧急数据指针，几乎不用 |
| Options | 0~40 B | MSS、窗口缩放、SACK、时间戳等 |

**UDP 头**（8 字节）：源端口 16 bit、目的端口 16 bit、长度 16 bit、校验和 16 bit。IPv4 中校验和可选，IPv6 中必须。

**TLS 记录层**：ContentType 1 B、版本 2 B、长度 2 B、明文片段至多 2^14 B，AEAD 追加 16 B 标签。HTTP/2 帧头固定 9 字节（长度 24 bit、类型 8 bit、标志 8 bit、流 ID 31 bit），HTTP/3 的帧则装在 QUIC STREAM 里。

**为什么每层都要有校验字段？** 因为每层解决的错误范围不同：以太网 FCS 只管一段链路，IP 头校验只管首部（TTL 每跳都变，必须逐跳重算），TCP/UDP 校验覆盖伪首部做端到端校验，TLS AEAD 再做一次密码学完整性。重复校验不是浪费，而是各管一段。

### 3.3 开销账本：1500 MTU 下每层吃掉多少

以最常见的 MTU 1500、以太网、无 VLAN 为例：

| 封装 | 头部 | MSS / 载荷 | 帧长（含 FCS） | 帧效率 | 线路效率（含前导码与 IFG） |
| --- | --- | --- | --- | --- | --- |
| HTTP over TCP/IPv4 | 14 + 20 + 20 = 54 B | 1460 B | 1518 B | 1460/1518 = 96.2% | 1460/1538 = 94.9% |
| HTTP over TCP/IPv6 | 14 + 40 + 20 = 74 B | 1440 B | 1518 B | 1440/1518 = 94.9% | 1440/1538 = 93.6% |
| UDP/IPv4 | 14 + 20 + 8 = 42 B | 1472 B | 1518 B | 1472/1518 = 97.0% | 1472/1538 = 95.7% |
| QUIC 初始数据报 | 14 + 20 + 8 + QUIC 头 + AEAD | 约 1150 B（应用载荷，数据报约 1200 B） | 约 1246 B | 约 92% | 约 91% |

线路效率要把前导码 7 B、SFD 1 B、帧间隙 12 B 共 20 B 算进去（1518 + 20 = 1538），所以一个 1500 字节的 IP 包在 1000M 链路上的线路效率约 95%，而不是 100%。

真正让开销失控的是小包：

- 一个纯 TCP ACK：以太网 14 + IPv4 20 + TCP 20 = 54 B，加 FCS 58 B，加前导码与 IFG 78 B，有效载荷 0。
- 一次 DNS 查询：UDP 载荷可能只有 40 B，头部比数据还长。
- HTTP/1.1 的每个请求都带一整套文本头，h2 用 HPACK 压缩后好很多，但仍有 9 字节帧头。

所以「减少往返次数」通常比「减少几个字节的头部」更有效；这也解释了连接复用、HTTP/2 多路复用、HTTP/3 的价值。

### 3.4 MTU、MSS 与分片

**结论**：MTU 是链路层能承载的最大 IP 包，MSS 是 TCP 能承载的最大 TCP 载荷；MSS = MTU − IP 头 − TCP 头。分片是不得已的补救，不是常态。

**三个数要分清**：

| 概念 | 定义 | 典型值 | 归属 |
| --- | --- | --- | --- |
| MTU | 链路层 payload 最大值，即一个 IP 包的最大长度 | 以太网 1500 | 链路层 |
| MSS | TCP 载荷最大值 | IPv4 1460、IPv6 1440 | 传输层，SYN 中协商 |
| 路径 MTU | 整条路径上最小的 MTU | 由 PMTUD 探测 | 网络层 |

**IPv4 分片**：

- 当 IP 包大于出接口 MTU，且 DF=0，路由器可以分片；每片有自己的 IP 头，`Identification` 相同，`Fragment Offset` 标明位置，`MF` 表示后面还有片。
- 重组只在目的主机进行，中间路由器不重组。
- 任意一片丢失，传输层都要重传整个原始报文；分片还会放大攻击面（Teardrop、重叠分片绕过防火墙）。
- DF=1 时路由器不能分片，丢弃并回 ICMP Type 3 Code 4（Fragmentation Needed）。

**IPv6 分片**：

- 路由器**不允许**分片；源端如果知道路径 MTU 不够，可以加 Fragment 扩展头在源端分片，目的端重组（RFC 8200 §4.5）。
- IPv6 最小链路 MTU 是 1280 字节，任何链路都必须支持；低于这个值的链路要在链路层做分片与重组。
- 中间路由器遇到过大包，丢弃并回 ICMPv6 Type 2（Packet Too Big），里面带它支持的 MTU。

**PMTUD（路径 MTU 发现）**：

1. 源端按出口 MTU 发包；IPv4 设 DF=1，IPv6 路由器本就不分片。
2. 中间设备发现包大于下一跳 MTU，回 ICMP「需要分片但设置了 DF」或 ICMPv6「Packet Too Big」，附带下一跳 MTU。
3. 源端调小 MTU 重发，直到不再收到该 ICMP。

IPv4 的 PMTUD 见 RFC 1191，IPv6 见 RFC 8201。**PMTUD 黑洞**是最常见的故障：中间防火墙把 ICMP 全丢了，源端一直用 1500 发，大包被静默丢弃，表现为「能 ping 通小包、SSH 能登录但一执行大命令就卡死、TLS 握手偶尔超时」。

**MSS 协商**：

- SYN 里带 MSS 选项（Kind=2，Length=4），声明「我能接收的最大 TCP 载荷」。
- 发送方实际用的 MSS = min(对端通告的 MSS，自己出口 MTU − 40 或 − 60)。
- 如果 SYN 里没有 MSS 选项，IPv4 默认 536，IPv6 默认 1220（RFC 9293 §3.7.1）。
- MSS 只影响 TCP，不影响 UDP；UDP 应用要自己做分片规避。

**常见 MTU 速查**：

| 场景 | MTU | TCP MSS（IPv4） | 说明 |
| --- | --- | --- | --- |
| 标准以太网 | 1500 | 1460 | 最常见 |
| PPPoE | 1492 | 1452 | 宽带拨号，少 8 字节 |
| WireGuard | 1420 | 1380 | 常见默认值，可调 |
| VXLAN 叠加 | 1450 | 1410 | 外层 50 字节开销 |
| 容器 bridge | 1500 | 1460 | 与宿主机一致时最省心 |
| 回环 lo | 65536 | 65496 | 本机通信不受 1500 限制 |

**可运行示例**（Linux，需 root 或相应权限）：

```bash
# 查看接口 MTU
ip link show eth0 | grep mtu

# 用 DF 位探测 1500 能否通过：1472 + 8 ICMP + 20 IP = 1500
ping -M do -s 1472 1.1.1.1

# 逐跳探测路径 MTU
tracepath 1.1.1.1

# 开启 PMTUD 黑洞探测，内核会自动尝试更小的 MSS
sysctl -w net.ipv4.tcp_mtu_probing=1
```

macOS 的 ping 参数不同（`ping -D -s 1472`），但思路一致：设 DF、逐步减小 payload，直到能通。

**什么时候该动 MTU/MSS**：跨 VPN、PPPoE、VXLAN 的链路；云厂商私有网络；容器网络插件。做法通常是「在隧道的出口做 MSS clamping」，把 SYN 里的 MSS 改小，而不是让每台主机自己去猜。

### 3.5 抓包时如何按层读

**结论**：Wireshark 的帧详情面板从外到内排列，读包顺序应该是「帧 → 链路 → 网络 → 传输 → 应用」，而不是一上来就看 HTTP。

Wireshark 的协议树顺序：

```text
Frame                帧号、时间、长度、接口
└─ Ethernet II       源/目的 MAC、EtherType
   └─ Internet Protocol Version 4  源/目的 IP、TTL、协议号、分片信息
      └─ Transmission Control Protocol  端口、seq/ack、flags、窗口、选项
         └─ Hypertext Transfer Protocol  请求行/状态行、头字段、正文
```

读包时的四个动作：

1. 先看 `Frame` 的 `frame.len` 和 `frame.protocols`，确认这帧到底封装了什么。
2. 看 EtherType 或 IP Protocol，确认上层是 IPv4/IPv6、TCP/UDP/ICMP。
3. 看 TCP 的 flags、seq/ack、窗口，判断是握手、数据还是重传。
4. 最后看应用层，确认请求/响应内容。

命令行抓包：

```bash
# 显示链路层头、详细协议信息、十六进制内容
tcpdump -i eth0 -nn -e -vvv -X 'tcp port 443'

# 只抓 SYN 包
tcpdump -i any -nn 'tcp[tcpflags] & tcp-syn != 0'

# 抓 ICMP 不可达，排查 PMTUD
tcpdump -i eth0 -nn 'icmp and icmp[icmptype] == 3'
```

**一个必须知道的坑**：开启了 GRO/TSO 的网卡上，tcpdump 可能抓到远大于 MTU 的「包」，因为抓包点在大段聚合之后、分段之前。Wireshark 里看到 64KB 的 TCP 段不一定是异常，先确认 `ethtool -k` 里的 offload 状态。反过来，抓包点也可能看不到 FCS，因为很多网卡在把帧交给内核前已经校验并剥离了 FCS。

---

## 4. 一次请求的端到端旅程

### 4.0 全景

以 `https://example.com/` 为例，从敲回车到页面可交互：

```mermaid
sequenceDiagram
    autonumber
    participant B as 浏览器
    participant OS as 本机协议栈
    participant DNS as 递归解析器
    participant GW as 网关与 NAT
    participant S as 服务端或 CDN
    B->>B: 解析 URL 并检查 HSTS
    B->>OS: 查询 DNS 缓存
    OS->>DNS: 发送 A 与 AAAA 查询
    DNS-->>OS: 返回解析结果
    OS->>GW: ARP 请求网关 MAC
    GW-->>OS: 返回网关 MAC
    OS->>S: TCP SYN
    S-->>OS: SYN 加 ACK
    OS->>S: ACK
    OS->>S: TLS ClientHello
    S-->>OS: ServerHello 与证书
    OS->>S: HTTP 请求
    S-->>OS: HTTP 响应
    OS-->>B: 交付字节流
    B->>B: 解析 HTML 并渲染
```

每一步的「发生了什么、失败长什么样」：

| # | 步骤 | 发生了什么 | 失败表现 | 对应层 / 工具 |
| --- | --- | --- | --- | --- |
| 1 | URL 解析与 HSTS | 拆出 scheme、host、port、path；查 HSTS 列表决定是否升级 HTTPS | 非法 URL、证书错误页 | 应用层 / 浏览器 DevTools |
| 2 | DNS 解析 | 浏览器缓存 → OS 缓存 → hosts → 递归解析器 → 根/TLD/权威 | `NXDOMAIN`、`SERVFAIL`、解析超时 | 应用层 / `dig` |
| 3 | 选路与 ARP/NDP | 用掩码判断同网段；同网段 ARP 目的主机，跨网段 ARP 网关 | `Destination Host Unreachable`、ARP 一直 INCOMPLETE | 链路层 + 网络层 / `ip neigh` |
| 4 | TCP 握手 | SYN、SYN-ACK、ACK，协商 MSS/窗口缩放/SACK/时间戳 | `Connection refused`、连接超时 | 传输层 / `nc`、`ss` |
| 5 | TLS 握手 | ClientHello、ServerHello、证书、Finished；TLS 1.3 为 1-RTT | 证书过期、域名不匹配、协议错误 | 应用层安全子层 / `openssl s_client` |
| 6 | HTTP 请求 | 方法、路径、Host、Cookie、Accept-Encoding | 4xx/5xx、413、429 | 应用层 / `curl -v` |
| 7 | 出口转发 | 路由表 → 默认网关 → NAT → 运营商 → 骨干 → CDN | `Network is unreachable`、NAT 端口耗尽 | 网络层 / `ip route get`、`traceroute` |
| 8 | 服务端接入 | L4 负载均衡 → L7 网关 → 应用；TLS 可能在此终止 | 502、503、504 | 传输层/应用层 / 网关日志 |
| 9 | 响应返回 | 状态行、头、正文；可能压缩、分块、多路复用 | 连接重置、响应截断 | 应用层 / `curl` |
| 10 | 浏览器渲染 | HTML → DOM，CSS → CSSOM，JS 执行，布局绘制 | 白屏、资源 404、CORS 报错 | 应用层 / DevTools |

下面逐段展开。

### 4.1 URL 解析与 HSTS

浏览器先把 URL 拆成 `scheme://host:port/path?query#fragment`，补默认端口（HTTP 80，HTTPS 443），把国际化域名转成 punycode，再判断 scheme 是否交给外部应用处理。

HSTS（RFC 6797）的作用是「让浏览器记住这个站点只能用 HTTPS」：

- 站点在 HTTPS 响应里返回 `Strict-Transport-Security: max-age=31536000; includeSubDomains`。
- 浏览器把域名记入本地 HSTS 列表，之后即使用户输入 `http://`，浏览器内部直接改成 `https://`，不发明文请求。
- 首次访问没有 HSTS 记录，仍可能先走 HTTP 再被 301 重定向；预加载列表（preload）可以消除这个窗口，但需要域名提交且满足条件。

这一步失败通常是「页面打不开」而不是「网络不通」：`ERR_NAME_NOT_RESOLVED` 是 DNS，`ERR_CONNECTION_REFUSED` 是端口没人监听，`ERR_CERT_*` 是证书问题，`ERR_SSL_PROTOCOL_ERROR` 是 TLS 协商失败。

### 4.2 DNS 解析

DNS 的缓存层级是「浏览器 → 操作系统 stub resolver → 递归解析器 → 根/TLD/权威」。递归解析器替客户端跑完迭代查询，客户端只发一次递归请求。

- 查询类型：A（IPv4）、AAAA（IPv6）、CNAME（别名）、HTTPS/SVCB（服务绑定，HTTP/3 常用）。
- TTL 决定缓存多久；TTL 太短会增加解析压力，太长会让故障切换变慢。
- 现代浏览器会并行发起 A 与 AAAA，并用 Happy Eyeballs（RFC 8305）在 IPv6 不通时快速回退 IPv4。

DNS 的细节、CDN 调度与全局负载均衡见 [DNS、CDN 与负载均衡](dns-cdn-and-load-balancing.md)。这里只强调一点：**DNS 失败和 TCP 失败在现象上很像，但排查入口完全不同**，先 `dig` 再 `nc`。

### 4.3 ARP 与 NDP

拿到目的 IP 后，主机要决定「下一跳是谁」：

- 用子网掩码判断目的 IP 是否同网段。同网段：下一跳就是目的主机；跨网段：下一跳是默认网关。
- 同网段用 ARP 请求目的 IP 的 MAC；跨网段用 ARP 请求网关的 MAC。**ARP 永远只解析同一广播域内的地址**。
- ARP 请求是广播（目的 MAC `ff:ff:ff:ff:ff:ff`），应答是单播；结果进 ARP 缓存，过一段时间老化。
- IPv6 用 NDP：NS/NA 消息跑在 ICMPv6 上，用 solicited-node 组播而不是广播；路由器用 RA 通告前缀与默认网关。

失败表现：`ping` 报 `Destination Host Unreachable`，`ip neigh` 里对应条目一直是 `INCOMPLETE`。常见原因是对端关机、VLAN 划错、掩码配错（以为同网段其实跨网段）、ARP 被防火墙拦截。

交换机在这一步的作用是「把广播帧泛洪到同一 VLAN 的所有端口」，同时学习源 MAC 建立 MAC 表；它不看 IP，也不改帧。

### 4.4 TCP 握手

```text
客户端                                     服务端
  |------------ SYN, seq=x, MSS/WS/SACK ---->|
  |<------ SYN-ACK, seq=y, ack=x+1 ----------|
  |------------ ACK, ack=y+1 ---------------->|
```

- SYN 里携带 MSS、窗口缩放因子、SACK permitted、时间戳等选项；双方取较小值。
- 三次握手的本质是「双方各自确认对方的初始序号，并确认对方收到了自己的初始序号」，同时交换参数。
- 服务端内核维护 SYN 队列与 accept 队列，`net.core.somaxconn` 与应用 `listen` 的 backlog 共同决定排队上限；SYN flood 时可能启用 syncookies。

失败表现：

- 收到 RST：端口没监听，`Connection refused`。
- 没有任何响应：防火墙 DROP、路由不可达，表现为超时。
- 握手完成但应用不 accept：连接堆在 accept 队列，最终超时或被重置。

TCP 状态机、半连接队列、TIME_WAIT 等细节见 [TCP 三次握手与状态机](tcp-handshake-and-state-machine.md)。

### 4.5 TLS 握手

TLS 1.3 的完整握手（RFC 8446）：

```text
客户端                                              服务端
  |--- ClientHello: SNI, ALPN, key_share, 版本 ------>|
  |<-- ServerHello: key_share ------------------------|
  |<-- EncryptedExtensions ---------------------------|
  |<-- Certificate -----------------------------------|
  |<-- CertificateVerify -----------------------------|
  |<-- Finished --------------------------------------|
  |--- Finished -------------------------------------->|
  |<============== 应用数据 =========================>|
```

要点：

- ServerHello 之后的所有握手消息都加密；证书也在加密通道里传输。
- TLS 1.3 删除了静态 RSA 与静态 DH，所有密钥交换都提供前向保密。
- 1-RTT 是完整握手；会话恢复（PSK）可以 0-RTT，但 0-RTT 数据有重放风险，不适合非幂等请求。
- ALPN 决定后面跑 HTTP/1.1 还是 h2；SNI 决定服务端出示哪张证书。

失败表现：证书过期、域名不匹配、证书链不完整、客户端不支持服务端要求的协议版本、SNI 被中间设备阻断。`openssl s_client -connect example.com:443 -servername example.com -tls1_3` 可以直接看握手细节。TLS 的证书链、会话恢复、0-RTT 细节见 [HTTPS 与 TLS](https-and-tls.md)。

### 4.6 HTTP 请求

握手完成后，客户端发送请求：

- HTTP/1.1：文本请求行 + 头 + 空行 + 正文；默认持久连接，但同一连接上请求是串行的（管线化基本没人用）。
- HTTP/2：二进制帧，HEADERS + DATA，多路复用，HPACK 压缩头；一条 TCP 连接上跑多个流。
- HTTP/3：帧装在 QUIC STREAM 里，流级多路复用，没有 TCP 层的队头阻塞。

请求头里常见的关键字段：`Host`（HTTP/1.1 必需）、`Cookie`、`Accept-Encoding`、`If-None-Match`、`Authorization`。服务端可能返回 301/302 跳转（比如 http 到 https、裸域到 www），每一次跳转都增加一个 RTT。

### 4.7 出口：路由、NAT、交换机、路由器、CDN

本机发出包之前，先查路由表：

```bash
# 示例输出，Linux
ip route get 1.1.1.1
# 1.1.1.1 via 192.168.1.1 dev eth0 src 192.168.1.10 uid 1000
```

这行输出的含义：目的地址匹配到默认路由，下一跳是 `192.168.1.1`，出口网卡 `eth0`，源地址 `192.168.1.10`。如果是同网段，输出里不会有 `via`，直接 `dev eth0`。

包离开主机后：

1. **交换机**按目的 MAC 转发，不碰 IP。
2. **路由器**逐跳转发：查路由表、TTL 减 1、重算 IP 头校验和、按出接口 MTU 处理分片。
3. **NAT**（家用路由器或云网关）把源 IP/端口改成公网地址/端口，维护 conntrack 表；返回包再反向改回来。NAT 改了传输层端口，所以必须重算 TCP/UDP 校验和。
4. **CDN** 可能通过 DNS 调度或 anycast 把用户带到最近边缘节点，TLS 在边缘终止，回源走另一条连接。

失败表现：`Network is unreachable` 是没有路由；能到网关但出不去可能是 NAT 或运营商问题；NAT 端口耗尽时新连接随机失败；CDN 回源超时会返回 5xx。

### 4.8 服务端接入

大型服务端通常不是「一台服务器直接监听 443」：

- **四层负载均衡**：只看五元组，做 DNAT 或 DSR，把连接分到后端；不解析 HTTP，性能高。
- **七层网关**：终止 TLS、解析 HTTP、做路由、鉴权、限流、灰度；再以 keep-alive 连接转发给上游。
- **应用**：`accept` → `read` → 业务处理 → `write`。

四层与七层的选择、健康检查、会话保持见 [DNS、CDN 与负载均衡](dns-cdn-and-load-balancing.md)。失败表现：502 是网关连不上上游或上游返回非法响应，503 是没可用实例，504 是上游超时。

### 4.9 响应与渲染

响应回来后，浏览器按内容类型处理：

- HTML → 解析器构建 DOM；遇到 CSS 构建 CSSOM；遇到同步脚本会阻塞解析。
- 子资源（图片、JS、CSS）按优先级并行加载，受同源连接数、HTTP/2 多路复用、预加载扫描器影响。
- DOM + CSSOM → render tree → layout → paint → composite。

HTTP 缓存、协商缓存、Cookie 与 CORS 分别见 [HTTP 语义、缓存与 Cookie](http-semantics-caching-and-cookies.md) 和 [CORS 与 Web 网络安全](cors-and-web-network-security.md)。这一步的「失败」往往不是网络层，而是资源 404、CORS 预检失败、CSP 拦截、证书混合内容。

### 4.10 用工具把旅程「照」出来

以下输出均来自 macOS 26.3、curl 8.7.1，2026-11-30 实机访问 `example.com`（Cloudflare 节点）。

**curl -v：把 DNS、TCP、TLS、HTTP 串起来**

```text
* Host example.com:443 was resolved.
* IPv4: 104.20.23.154, 172.66.147.243
*   Trying 104.20.23.154:443...
* Connected to example.com (104.20.23.154) port 443
* ALPN: curl offers h2,http/1.1
* (304) (OUT), TLS handshake, Client hello (1):
...
* (304) (IN), TLS handshake, Server hello (2):
...
* (304) (IN), TLS handshake, Certificate (11):
* (304) (IN), TLS handshake, CERT verify (15):
* (304) (IN), TLS handshake, Finished (20):
* (304) (OUT), TLS handshake, Finished (20):
* SSL connection using TLSv1.3 / AEAD-CHACHA20-POLY1305-SHA256
* ALPN: server accepted h2
* using HTTP/2
> GET / HTTP/2
```

逐行对应：

| 输出 | 对应层 | 说明 |
| --- | --- | --- |
| `Host ... was resolved` | 应用层 DNS | 解析完成，拿到 A 记录 |
| `Trying` / `Connected` | 传输层 TCP | 开始连接；`Connected` 出现时三次握手完成 |
| `TLS handshake, Client hello` | TLS | 握手开始 |
| `SSL connection using TLSv1.3` | TLS | 版本与密码套件协商结果 |
| `ALPN: server accepted h2` | 应用层 | 后续跑 HTTP/2 |
| `> GET / HTTP/2` | 应用层 | 请求发出 |

**dig：看 DNS 的答案与 TTL**

```text
$ dig example.com A +noall +answer
example.com.		57	IN	A	172.66.147.243
example.com.		57	IN	A	104.20.23.154
```

TTL 57 秒说明这是缓存后的剩余时间，不是权威记录的原始 TTL。`dig +trace` 则能看到从根到权威的整条委派链：

```text
.			3600000	IN	NS	A.ROOT-SERVERS.NET.
...
;; Received 239 bytes from 10.131.24.3#53(10.131.24.3) in 8 ms
com.			172800	IN	NS	a.gtld-servers.net.
...
```

第一段是根区返回的 13 个根服务器，第二段是 `.com` 的委派；如果这里就失败，问题在递归解析器或上游，而不是你的应用。

**traceroute：看每一跳与 NAT**

```text
$ traceroute -m 8 -w 1 1.1.1.1
traceroute to 1.1.1.1 (1.1.1.1), 8 hops max, 40 byte packets
 1  soho-wlan-core003 (10.18.96.2)  15.314 ms
 2  172.30.8.1 (172.30.8.1)  5.883 ms
 3  172.30.0.14 (172.30.0.14)  7.360 ms
 4  172.30.0.107 (172.30.0.107)  10.112 ms
 5  172.30.2.198 (172.30.2.198)  7.312 ms
 6  *  *  *
```

前五跳都是私有地址，说明中间经过了多层 NAT 或内网网关；`*` 表示该跳不回应 ICMP（被限速或过滤），不代表断网。traceroute 利用的是 TTL 递减与 ICMP Time Exceeded，默认 UDP 高端口，`-T` 可改用 TCP SYN，`-I` 用 ICMP。

**curl -w：把时间拆成阶段**

```text
$ curl -s -o /dev/null -w 'dns=%{time_namelookup} tcp=%{time_connect} tls=%{time_appconnect} ttfb=%{time_starttransfer} total=%{time_total}\n' https://example.com/
dns=0.003768 tcp=0.108758 tls=0.223801 ttfb=0.334673 total=0.338568
dns=0.003242 tcp=0.134915 tls=0.257560 ttfb=0.400946 total=0.401705
```

注意 curl 的这些值是**累计时间**，阶段耗时要用差值：

| 阶段 | 计算 | 第一次 | 第二次 |
| --- | --- | --- | --- |
| DNS | `time_namelookup` | 3.8 ms | 3.2 ms |
| TCP 握手 | `time_connect` − `time_namelookup` | 105 ms | 132 ms |
| TLS 握手 | `time_appconnect` − `time_connect` | 115 ms | 123 ms |
| 首字节等待 | `time_starttransfer` − `time_appconnect` | 111 ms | 143 ms |
| 总计 | `time_total` | 339 ms | 402 ms |

这台机器到 Cloudflare 边缘的 RTT 约 100 ms，所以 TCP 一次握手就占 100 ms 左右，TLS 1.3 再一次 RTT，首字节再等一次 RTT 加服务端处理。**在网络 RTT 主导的场景里，减少往返次数比压缩字节更有效**。

---

## 5. Linux 收包路径概览

初级读者可以跳过本节，不影响理解前面的旅程；但要知道「分层在实现里不是严格串行」这件事。

### 5.1 从网卡到应用

```mermaid
flowchart LR
    NIC[网卡收到帧] --> DMA[DMA 写入环形缓冲区]
    DMA --> IRQ[硬中断]
    IRQ --> SCHED[napi_schedule]
    SCHED --> SOFT[NET_RX_SOFTIRQ 软中断]
    SOFT --> POLL[napi_poll 驱动轮询]
    POLL --> GRO[GRO 合并同流分段]
    GRO --> NR[netif_receive_skb]
    NR --> IP[ip_rcv]
    IP --> LOCAL[ip_local_deliver]
    LOCAL --> TCP[tcp_v4_rcv]
    TCP --> Q[socket 接收队列]
    Q --> APP[应用 read 或 epoll]
```

### 5.2 中断、NAPI 与预算

纯中断收包在高速率下会导致「中断风暴」：每个包一次中断，CPU 全在进出中断。NAPI 的思路是「中断只负责唤醒，收包交给轮询」：

- 硬中断里调用 `napi_schedule()`，把 NAPI 实例挂到软中断队列，然后尽量屏蔽该队列中断。
- 软中断 `NET_RX_SOFTIRQ` 里执行 `napi_poll()`，驱动一次处理一批包，受 `budget` 限制。
- 预算用完后让出 CPU，稍后继续；没有包时调用 `napi_complete_done()` 重新开中断。
- 多队列网卡配合 RSS，每个队列一个 NAPI，可以绑到不同 CPU；RPS/RFS 则在软件层做分流。

相关参数：`net.core.netdev_budget`（默认 300）、`net.core.netdev_budget_usecs`（默认 2 个 jiffy，HZ=1000 时约 2000 微秒）、每轮 poll 的权重通常 64。`/proc/net/softnet_stat` 的第一列是 dropped，持续增长说明软中断处理不过来。

### 5.3 协议栈函数对照

| 层 | 入口函数 | 关键动作 |
| --- | --- | --- |
| 驱动 | `napi_poll` / 驱动 poll | 从环形缓冲区取包，构造 `sk_buff` |
| 链路 | `napi_gro_receive` → `netif_receive_skb` | GRO 合并、VLAN 处理、ptype 分发 |
| 网络 | `ip_rcv` → `ip_rcv_finish` | 校验、查路由、决定本地交付或转发 |
| 网络 | `ip_local_deliver` | 处理分片重组，按协议号分发 |
| 传输 | `tcp_v4_rcv` → `tcp_rcv_established` | 查控制块、序号校验、ACK 处理、入队 |
| 套接字 | `sk_data_ready` → `sock_def_readable` | 唤醒等待的进程或 epoll |
| 应用 | `read` / `recvmsg` | 从接收队列拷贝数据到用户态 |

发送方向大致是：`tcp_sendmsg` → `tcp_write_xmit` → `ip_queue_xmit` → `dev_queue_xmit` → qdisc → 驱动 `ndo_start_xmit`。

### 5.4 GRO、GSO、TSO 与零拷贝

- **GRO（Generic Receive Offload）**：收包时把同一流的多个 TCP 段合并成一个大的 `sk_buff`，减少上层处理次数。合并有超时与大小限制，不能无限等。
- **GSO/TSO**：发包时让协议栈生成一个大段，交给网卡在硬件里分段，减少 CPU 分段开销。
- **校验和卸载**：网卡计算或校验 TCP/UDP 校验和，内核只看标志位。
- **零拷贝**：`sendfile`、`splice` 减少内核态与用户态拷贝；`MSG_ZEROCOPY` 让发送缓冲区直接引用用户页；`io_uring` 提供批量提交与完成；AF_XDP 让包直接进用户态。

代价：offload 让抓包与真实线缆上的帧不一致；零拷贝增加生命周期管理复杂度，出问题更难排查。

### 5.5 「层」在实现里不是串行流水线

- netfilter 在 IP 层挂了 5 个钩子：PREROUTING、INPUT、FORWARD、OUTPUT、POSTROUTING；NAT、防火墙、conntrack 都在这里，不严格属于「某一层」。
- XDP 在驱动收包最早点执行 eBPF 程序，可以在协议栈之前丢包、重定向；tc eBPF 在更后面的位置。
- DPDK 完全绕过内核协议栈，在用户态轮询收包。
- 收包可以发生在硬中断、软中断、内核线程或应用忙轮询中，取决于配置。

所以「分层」是逻辑契约，不是代码里的函数调用链；实现可以跨层优化，也可以旁路。理解这一点，才不会在面试里把「分层」说成「必须一层层串行处理」。

---

## 6. 分层的边界与代价

### 6.1 NAT 如何破坏端到端

NAT（RFC 3022）的初衷是缓解 IPv4 地址短缺，但它改变了互联网的基本假设：

- **主机不再可被直接寻址**：外部无法主动连接 NAT 后的主机，P2P、VoIP、游戏联机都需要 STUN/TURN/ICE 打洞或中继。
- **应用层协议受影响**：FTP 主动模式、SIP、H.323 在载荷里携带 IP/端口，需要 ALG 做改写；ALG 本身又常出问题。
- **有状态**：conntrack 表有容量上限，端口耗尽时新连接失败；NAT 设备重启会清空表，长连接全断。
- **校验和与分片**：改 IP/端口必须重算传输层校验和；分片包过 NAT 更麻烦。
- **不是安全边界**：NAT 让外部不能主动连入，但这只是副作用，不能替代防火墙。

这也解释了为什么 IPv6 强调端到端：地址足够，理论上不需要 NAT，但现实里仍有防火墙与 NPTv6 等折中。

### 6.2 TLS 与中间盒

- TLS 终止在负载均衡/网关时，「端到端加密」实际是「客户端到网关」；网关到上游可能是明文，也可能是另一段 TLS。
- mTLS 能认证双方，但证书管理成本高；服务网格常用它做零信任。
- 0-RTT 数据可被重放，非幂等请求不应使用。
- SNI 在 TLS 1.3 中仍默认明文，中间盒可以据此做域名过滤；ECH 已由 RFC 9849 标准化（DNS 引导 RFC 9848），但截至 2026 年 11 月部署仍受支持度限制。

### 6.3 HTTP/3 把传输功能搬进用户态

QUIC 在 UDP 之上实现可靠传输、拥塞控制、丢包恢复、加密与多路复用，内核只看到 UDP 数据报。这带来几个结构性变化：

- **演进快**：不用升级内核或操作系统，浏览器/库升级即可部署新版本；HTTP/3 沿用 https URI 的默认端口 443，传输层为 UDP。
- **初始包填充**：QUIC 的 Initial 数据报会被填充到至少 1200 字节，以保证握手包能穿过常见路径 MTU。
- **无连接级队头阻塞**：一条连接上的多个流独立重传。
- **连接迁移**：主要用 Connection ID 标识连接，切换 Wi-Fi/蜂窝时不必依赖四元组保持不变。
- **代价**：用户态实现带来 CPU 开销；UDP 可能被企业防火墙阻断或限速；抓包工具对 QUIC 的解密与解析不如 TCP 成熟；内核无法像 TCP 那样按连接做拥塞控制与精细 QoS。

### 6.4 中间设备「看懂」几层

| 设备 | 能看到的信息 | 能做什么 | 局限 |
| --- | --- | --- | --- |
| 集线器 | 电信号 | 广播 | 冲突域，已淘汰 |
| 交换机 | MAC、VLAN | 按 MAC 转发、VLAN 隔离 | 不看 IP，广播域仍会泛洪 |
| 路由器 | IP、部分传输层头 | 路由、NAT、ACL、分片 | 加密后看不到应用 |
| 防火墙 | 五元组、连接状态 | 允许/拒绝、状态检测 | 应用层攻击需 L7 设备 |
| 四层负载均衡 | 五元组 | DNAT/DSR、连接分发 | 不理解 HTTP，不能按路径路由 |
| 七层网关 | HTTP 头、路径、Cookie | 路由、鉴权、限流、灰度 | 通常需终止 TLS，CPU 开销大 |
| CDN / WAF | HTTP 语义、证书、SNI | 缓存、加速、防护 | 加密流量需边缘终止或仅看元数据 |

这张表也解释了「为什么加密会让网络设备变笨」：TLS 之后，中间设备只能看到 IP、端口、SNI、证书和流量特征，应用层内容不可见。

### 6.5 eBPF、XDP 与旁路观测

eBPF 让内核在不改代码的前提下挂载可编程逻辑：

- XDP：驱动收包最早点，做 DDoS 清洗、负载均衡、快速转发。
- tc：流量控制层，做限速、重定向、NAT。
- socket filter / kprobe / tracepoint：可观测性，追踪连接、重传、延迟。

它没有「取消分层」，而是把跨层观测与优化变成可编程的钩子；代价是内核版本依赖、程序安全与可维护性。

### 6.6 什么时候不该分层、不该加层

- **单机进程通信**：Unix domain socket 绕过 TCP/IP 协议栈，仍然走 socket API；共享内存更快，但同步复杂。
- **内网低延迟 RPC**：gRPC over HTTP/2 通用但有开销；极致场景用自定义二进制协议，但会失去通用工具与生态。
- **服务网格 sidecar**：多两次用户态转发、额外延迟与运维复杂度；实例规模小、团队没有专职平台时，收益可能为负。
- **自研传输协议**：除非有明确瓶颈（弱网、实时音视频、大规模扇出）和长期投入能力，否则优先用 QUIC/TCP 的成熟实现。

分层的价值在于「让大多数人不用重新发明轮子」；当你确实要打破它时，先量化代价，再决定。

---

## 7. 工程实践：排查、计时与选型

### 7.1 为什么「网络不通」要按层排查

**结论**：分层排查不是教条，而是用最少的假设缩小故障范围；每一步都要能证伪一个层。

```mermaid
flowchart TD
    P[网络不通] --> L1{网卡与链路是否 up}
    L1 -->|否| F1[查 ip link 与网线]
    L1 -->|是| L2{能 ping 通网关}
    L2 -->|否| F2[查 ARP 掩码与 VLAN]
    L2 -->|是| L3{能解析域名}
    L3 -->|否| F3[查 DNS 与 hosts]
    L3 -->|是| L4{端口能连通}
    L4 -->|否| F4[查防火墙与监听]
    L4 -->|是| L5{TLS 能握手}
    L5 -->|否| F5[查证书与协议版本]
    L5 -->|是| F6[查 HTTP 状态与上游日志]
```

常用命令对照：

| 层 | 症状 | 命令 | 判读 |
| --- | --- | --- | --- |
| 链路 | 网卡 down、无 link | `ip link`、`ethtool eth0` | `state DOWN`、`Link detected: no` |
| 链路 | ARP 不通 | `ip neigh`、`arping` | `INCOMPLETE`、`FAILED` |
| 网络 | 网关/公网不通 | `ip route get`、`ping`、`mtr` | 无路由、丢包在哪一跳 |
| 传输 | 端口不通 | `nc -vz host 443`、`ss -lntp` | refused 还是 timeout |
| 传输 | 连接堆积 | `ss -s`、`ss -ti` | SYN_RECV 多、重传多 |
| 应用 | DNS 失败 | `dig`、`nslookup` | NXDOMAIN、SERVFAIL、超时 |
| 应用 | TLS 失败 | `openssl s_client` | 证书链、协议版本、SNI |
| 应用 | HTTP 异常 | `curl -v`、DevTools | 状态码、响应头、重定向链 |

原则：**先用最低成本的命令证伪，再抓包**。一上来就 `tcpdump` 往往会淹没在噪声里。更系统的排查清单与内核参数调优见 [网络排查与调优](network-troubleshooting-and-tuning.md)。

### 7.2 同网段为什么要 ARP，跨网段为什么需要网关

IP 包在链路上传输时必须封装成帧，帧的目的 MAC 是「下一跳」的 MAC，而不是最终目的地的 MAC（除非同网段）。

```bash
ip route get 192.168.1.20
# 192.168.1.20 dev eth0 src 192.168.1.10
ip route get 8.8.8.8
# 8.8.8.8 via 192.168.1.1 dev eth0 src 192.168.1.10
```

- 第一条没有 `via`，说明目的地址在同一子网，直接 ARP `192.168.1.20`，帧的目的 MAC 就是它。
- 第二条有 `via 192.168.1.1`，说明跨网段，ARP 网关，帧的目的 MAC 是网关；IP 头里的目的地址仍然是 `8.8.8.8`，网关负责继续转发。

所以「同网段 ARP、跨网段网关」不是两条人为规定，而是「帧只能在同一广播域内送达」这一事实的推论。掩码配错会直接破坏这个判断：主机以为同网段，发 ARP 没人应答，表现为「能上外网、不能访问同机房某台机器」。

### 7.3 一次请求的时间都花在哪

用第 4.10 节的真实数据做样本：DNS 3 ms、TCP 105 ms、TLS 115 ms、首字节 111 ms。可以看到在这个场景里，**RTT 是主导因素**，服务端处理只占很小一部分。

典型量级（仅供建立直觉，实际以测量为准）：

| 阶段 | 典型耗时 | 主要影响因素 | 优化手段 |
| --- | --- | --- | --- |
| DNS | 缓存命中 <1 ms；冷解析 20~200 ms | 递归深度、TTL、解析器位置 | DNS 缓存、预解析、HTTP/3 的 HTTPS 记录 |
| TCP 握手 | 1 RTT | 物理距离、链路质量 | CDN、连接复用、TCP Fast Open |
| TLS 握手 | TLS 1.3 1 RTT；TLS 1.2 2 RTT | 证书链、密钥交换、OCSP | TLS 1.3、会话恢复、OCSP stapling、0-RTT |
| 首字节 TTFB | 1 RTT + 服务端处理 | 后端排队、数据库、缓存 | 边缘计算、缓存、后端优化 |
| 内容传输 | 受带宽、RTT、拥塞窗口限制 | 丢包率、初始窗口、慢启动 | HTTP/2/3、压缩、CDN、增大初始窗口 |

测量方法：

```bash
# 分阶段计时
curl -w 'dns=%{time_namelookup} tcp=%{time_connect} tls=%{time_appconnect} ttfb=%{time_starttransfer} total=%{time_total}\n' -o /dev/null -s https://example.com/

# 看连接级统计：RTT、cwnd、重传
ss -ti dst example.com

# 看握手细节
openssl s_client -connect example.com:443 -servername example.com -tls1_3 </dev/null
```

注意：`time_connect` 包含 DNS，`time_appconnect` 包含 connect，`time_starttransfer` 包含前面所有阶段；比较阶段耗时一定要用差值，否则会重复计算。

### 7.4 四个常见误区

- **「ping 通就说明服务正常」**：ICMP 与 TCP 可能被防火墙区别对待；ping 通只证明网络层可达。
- **「端口通就说明应用正常」**：TCP 握手成功只证明有人监听；HTTP 可能返回 500，gRPC 可能协议不匹配。
- **「抓包看到重传就是网络问题」**：也可能是接收端窗口太小、应用读取太慢、中间设备限速。
- **「MTU 都是 1500」**：VPN、PPPoE、VXLAN、容器网络都会改变 MTU；跨网络排障必须先确认路径 MTU。

---

## 8. 高频追问集

### Q1：为什么需要分层？OSI 七层和 TCP/IP 四层怎么对应？

**期望答案要点**：

- 分层把端到端通信拆成可替换的抽象，带来复用、替换、分工、定位与互操作。
- OSI 是参考模型，TCP/IP 是事实标准，按功能对应：OSI 上三层合并为应用层，网络接口层拆成链路层与物理层就是教学五层。
- 会话层/表示层没有独立协议，功能被应用协议与 TLS 吸收；不要说「没有会话层就没有会话」。
- 代价是头部开销、信息隐藏、层间拷贝，以及中间盒对端到端的破坏。

### Q2：数据从浏览器到网卡，每层加了什么头？

**期望答案要点**：

- 应用层：HTTP 报文，包含请求行/状态行、头、正文。
- 传输层：TCP 头 20~60 字节，含端口、seq/ack、flags、窗口、校验和；UDP 头 8 字节。
- 网络层：IPv4 头 20~60 字节或 IPv6 头 40 字节，含源/目的 IP、TTL/Hop Limit、协议号。
- 链路层：以太网头 14 字节（目的 MAC、源 MAC、EtherType）+ FCS 4 字节；物理层再加前导码 8 字节与帧间隙。
- 强调「每层只加自己的控制信息，不关心上层载荷内容」。

### Q3：MTU 和 MSS 有什么区别？为什么 MSS 常见是 1460？

**期望答案要点**：

- MTU 是链路层能承载的最大 IP 包，以太网 1500；MSS 是 TCP 载荷最大值。
- MSS = MTU − IP 头 − TCP 头 = 1500 − 20 − 20 = 1460（IPv4）；IPv6 是 1500 − 40 − 20 = 1440。
- MSS 在 SYN 中协商，取双方较小值；没有 MSS 选项时 IPv4 默认 536、IPv6 默认 1220。
- MSS 只影响 TCP；UDP 没有 MSS，应用要自己控制包大小。

### Q4：IPv4 分片和 IPv6 分片有什么不同？PMTUD 黑洞怎么排查？

**期望答案要点**：

- IPv4 允许路由器分片，DF=1 时丢弃并回 ICMP Type 3 Code 4；重组只在目的端。
- IPv6 路由器不分片，只允许源端用 Fragment 扩展头分片；最小链路 MTU 1280；过大包回 ICMPv6 Type 2。
- PMTUD 依赖 ICMP，若中间防火墙丢 ICMP 就会黑洞：小包通、大包丢。
- 排查：`ping -M do -s` 逐步减小、`tracepath`、抓 ICMP、检查 `tcp_mtu_probing`；修复靠调 MTU 或 MSS clamping。

### Q5：同网段为什么要 ARP？跨网段为什么需要网关？

**期望答案要点**：

- 帧只能在同一广播域内按 MAC 交付；IP 包必须封装成帧，所以要知道下一跳 MAC。
- 同网段：下一跳是目的主机，ARP 目的 IP。
- 跨网段：下一跳是网关，ARP 网关；IP 头目的地址不变，网关继续转发。
- 掩码决定「同网段还是跨网段」，掩码错会导致 ARP 无人应答。

### Q6：TLS 属于哪一层？为什么 HTTP/3 把 TLS 放进 QUIC？

**期望答案要点**：

- 教科书可归入会话层/表示层；工程上是传输层之上、应用层之下的安全子层。
- TLS 加密字节流，不理解 HTTP 语义；通过 ALPN 协商应用协议，通过 SNI 选择证书。
- HTTP/3 把 TLS 1.3 内嵌进 QUIC，用 CRYPTO 帧承载握手；QUIC 自己提供可靠性、多路复用、连接迁移。
- 好处是用户态快速演进、无连接级队头阻塞；代价是 CPU、UDP 阻断、调试复杂。

### Q7：NAT 破坏了什么？为什么 P2P 需要打洞？

**期望答案要点**：

- NAT 让内网主机不可被直接寻址，外部无法主动发起连接。
- conntrack 有状态、有容量上限，端口会耗尽，设备重启会断长连接。
- 载荷里带 IP/端口的协议需要 ALG，ALG 常出错。
- P2P 用 STUN 发现公网映射、用 ICE 尝试直连、失败时用 TURN 中继。
- NAT 不是防火墙，不能替代安全策略。

### Q8：一次 HTTPS 请求的时间花在哪？怎么优化？

**期望答案要点**：

- DNS、TCP 握手 1 RTT、TLS 1.3 1 RTT（TLS 1.2 2 RTT）、TTFB 1 RTT + 服务端处理、内容传输。
- 用 `curl -w` 的累计值做差值，或用 DevTools 的 Timing 面板。
- 优化：CDN/边缘、连接复用、TLS 1.3、会话恢复、HTTP/2/3、减少重定向、预连接。
- RTT 主导时，减少往返次数比压缩字节更有效。

### Q9：四层和七层负载均衡有什么区别？

**期望答案要点**：

- 四层只看五元组，做 DNAT/DSR，转发连接，不解析应用数据，性能高。
- 七层解析 HTTP，能按路径/头/Cookie 路由，能做鉴权、限流、灰度，但需终止 TLS，CPU 开销大。
- 四层适合 TCP/UDP 通用流量与极致性能；七层适合 HTTP 微服务与细粒度治理。
- 常见架构是四层在前、七层在后，或云负载均衡同时提供两种模式。

### Q10：为什么 Linux 收包用 NAPI，而不是纯中断？

**期望答案要点**：

- 高速率下每包一次中断会导致中断风暴，CPU 都在进出中断。
- NAPI 让硬中断只唤醒，软中断里轮询一批包，有预算上限，兼顾吞吐与延迟。
- 多队列 + RSS 把流量分散到多核；RPS/RFS 在软件层补充分流。
- GRO 在收包时合并同流分段，减少上层处理次数；代价是延迟增加与抓包不一致。

### Q11：抓包时看到大于 MTU 的帧，是异常吗？

**期望答案要点**：

- 不一定，先看 GRO/TSO/LRO 是否开启；抓包点可能在聚合之后、分段之前。
- `ethtool -k eth0` 查看 offload 状态；关闭后对比。
- 真实链路上的帧不会超过 MTU（巨型帧除外）。
- 排查时同时看 `Frame` 长度与 `frame.protocols`，别只看 TCP 长度。

### Q12：线上「网络不通」，你怎么排查？

**期望答案要点**：

- 先定义「不通」：DNS、TCP、TLS、HTTP 哪一层失败，错误码是什么。
- 按层证伪：链路 up → 网关可达 → DNS 可解析 → 端口可连 → TLS 可握手 → HTTP 状态正常。
- 用最低成本工具：`ip route get`、`dig`、`nc`、`curl -v`、`ss`，最后才抓包。
- 关注时间维度：是持续失败还是间歇失败；间歇失败看重传、conntrack、NAT 端口、MTU。
- 记录证据与变更，避免「重启试试」掩盖根因。

---

## 9. 参考资料

**RFC（按主题分组，均可在 rfc-editor.org 检索）**

- 模型与主机要求：[RFC 1122](https://www.rfc-editor.org/rfc/rfc1122.html)（TCP/IP 四层与主机要求）
- IP 与 ICMP：[RFC 791](https://www.rfc-editor.org/rfc/rfc791.html)（IPv4）、[RFC 792](https://www.rfc-editor.org/rfc/rfc792.html)（ICMP）、[RFC 1812](https://www.rfc-editor.org/rfc/rfc1812.html)（IPv4 路由器要求）、[RFC 8200](https://www.rfc-editor.org/rfc/rfc8200.html)（IPv6）、[RFC 4443](https://www.rfc-editor.org/rfc/rfc4443.html)（ICMPv6）
- 分片与 PMTUD：[RFC 1191](https://www.rfc-editor.org/rfc/rfc1191.html)（IPv4 PMTUD）、[RFC 8201](https://www.rfc-editor.org/rfc/rfc8201.html)（IPv6 PMTUD）、[RFC 8899](https://www.rfc-editor.org/rfc/rfc8899.html)（DPLPMTUD）
- 链路与地址解析：[RFC 826](https://www.rfc-editor.org/rfc/rfc826.html)（ARP）、[RFC 4861](https://www.rfc-editor.org/rfc/rfc4861.html)（NDP）、[RFC 4862](https://www.rfc-editor.org/rfc/rfc4862.html)（SLAAC）
- 传输层：[RFC 9293](https://www.rfc-editor.org/rfc/rfc9293.html)（TCP）、[RFC 2018](https://www.rfc-editor.org/rfc/rfc2018.html)（SACK）、[RFC 7323](https://www.rfc-editor.org/rfc/rfc7323.html)（窗口缩放与时间戳）、[RFC 6928](https://www.rfc-editor.org/rfc/rfc6928.html)（初始窗口）、[RFC 8305](https://www.rfc-editor.org/rfc/rfc8305.html)（Happy Eyeballs）
- 应用与安全：[RFC 1034](https://www.rfc-editor.org/rfc/rfc1034.html) / [RFC 1035](https://www.rfc-editor.org/rfc/rfc1035.html)（DNS）、[RFC 6455](https://www.rfc-editor.org/rfc/rfc6455.html)（WebSocket）、[RFC 6797](https://www.rfc-editor.org/rfc/rfc6797.html)（HSTS）、[RFC 8446](https://www.rfc-editor.org/rfc/rfc8446.html)（TLS 1.3）、[RFC 9849](https://www.rfc-editor.org/rfc/rfc9849.html)（ECH）、[RFC 9848](https://www.rfc-editor.org/rfc/rfc9848.html)（ECH 的 DNS 引导）、[RFC 9110](https://www.rfc-editor.org/rfc/rfc9110.html)（HTTP 语义）、[RFC 9114](https://www.rfc-editor.org/rfc/rfc9114.html)（HTTP/3）
- QUIC：[RFC 9000](https://www.rfc-editor.org/rfc/rfc9000.html)（传输）、[RFC 9001](https://www.rfc-editor.org/rfc/rfc9001.html)（TLS 集成）、[RFC 9002](https://www.rfc-editor.org/rfc/rfc9002.html)（丢包恢复与拥塞控制）
- NAT 与端到端：[RFC 3022](https://www.rfc-editor.org/rfc/rfc3022.html)（传统 NAT）、Saltzer, Reed, Clark, *End-to-End Arguments in System Design*, 1984

**厂商与内核文档**

- Linux 内核文档：`Documentation/networking/napi.rst`、`scaling.rst`、`msg_zerocopy.rst`，https://docs.kernel.org/networking/
- Wireshark User's Guide：https://www.wireshark.org/docs/
- Cloudflare Learning Center：What is the OSI model、What is a NAT、What is HTTP/3
- Ilya Grigorik, *High Performance Browser Networking*：https://hpbn.co/

**版本说明**：本文协议字段以 2026 年 11 月 IETF 已发布 RFC 为准；QUIC 新扩展等仍在推进的内容以工作组最新文档为准。内核路径以 6.12 LTS 之后的主线实现为参照，函数名可能随版本调整。

---

## 附：一页速记

| 问题 | 一句话答案 |
| --- | --- |
| 为什么分层 | 把端到端通信拆成可替换抽象，换来复用、分工与可定位；代价是头部开销与抽象泄漏 |
| 三套模型 | OSI 七层是参考模型，TCP/IP 四层是事实标准，五层是教学折中 |
| 每层 PDU | 应用报文、传输段/数据报、网络包、链路帧、物理比特 |
| 封装顺序 | HTTP → TCP 头 → IP 头 → 以太网头/FCS → 前导码 |
| 1500 MTU | MSS 1460（IPv4）、1440（IPv6）；UDP 载荷 1472 |
| 分片 | IPv4 路由器可分片；IPv6 只允许源端分片；都靠 PMTUD 避免 |
| TLS 位置 | 传输层之上、应用层之下；HTTP/3 内嵌进 QUIC |
| 一次请求 | URL/HSTS → DNS → ARP/NDP → TCP → TLS → HTTP → 出口/NAT → 服务端 → 响应 → 渲染 |
| 同网段/跨网段 | 同网段 ARP 目的主机；跨网段 ARP 网关；帧只看下一跳 MAC |
| 时间大头 | RTT 主导：TCP 1 RTT、TLS 1.3 1 RTT、TTFB 1 RTT + 处理 |
| 排查顺序 | 链路 → 网关 → DNS → 端口 → TLS → HTTP，先证伪再抓包 |
| 分层边界 | NAT 破坏端到端；TLS 让中间盒变笨；HTTP/3 把传输搬进用户态 |

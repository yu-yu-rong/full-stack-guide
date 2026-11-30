# TCP 连接管理：三次握手、四次挥手与状态机

> 一句话概括：TCP 的连接管理，本质是用三次握手同步两套随机初始序号、用四次挥手独立关闭两个方向，再用一张状态机和一组定时器兜住丢包、重复与异常；面试里关于握手的每个「为什么」，最终都能落到序号、状态、定时器、队列这四件事上。

预计阅读时间：大约 75 分钟

所属主题：[计算机网络常见面试题总结](summary.md)

本文以 2026 年 11 月为时间视角：协议口径以 RFC 9293（STD 7，2022-08 发布，废止 RFC 793）为准，内核实现以 Linux 6.x 为准，源码锚点对照 mainline v6.12。RFC 9293 与 RFC 793 的差异集中在 ISN 生成、RST 处理、紧急指针和选项语义，见 1.4；sysctl 默认值会随内核版本与发行版变化，文中给出取值来源，落地前请以目标机器的 `/proc/sys/net/` 为准。

---

## 0. 阅读路线

| 读者 | 建议阅读 | 关注点 |
| --- | --- | --- |
| 初级 / 应届 | 1.1~1.3、2.1~2.3、4.1~4.3、第 9 章 Q1~Q4 | 能画握手/挥手时序、说清各状态含义 |
| 中级 / 1~3 年 | 全部，重点 2.4~2.5、3.1~3.3、5.1~5.4、6.1~6.3 | 队列、重传、TIME_WAIT/CLOSE_WAIT 的成因与排查 |
| 高级 / 3 年+ | 2.3、3.2~3.4、4.4~4.6、5.3~5.6、7.2~7.5 | 源码口径、异常边界、NAT 与移动网络 |
| 资深 / 架构与 SRE | 5.4~5.6、7、8 全部 | 容量估算、参数权衡、观测体系与事故预案 |

目录：

1. TCP 提供什么：从字节流到报文头
2. 三次握手：同步两个随机序号
3. 服务端 accept 队列：半连接、全连接与 SYN flood
4. 四次挥手：两个方向独立关闭
5. TIME_WAIT：2MSL 的真正目的与工程处置
6. CLOSE_WAIT：应用侧的连接泄漏
7. 异常与边界：RST、半开连接、NAT、TFO 与端口耗尽
8. 工程实践：容量估算、连接池与观测
9. 高频追问集
10. 参考资料
- 附：一页速记

---

## 1. TCP 提供什么：从字节流到报文头

### 1.1 四个承诺，四个代价

**结论**：TCP 向上只承诺四件事——面向连接、可靠、有序的字节流、全双工。每个承诺都由内核状态和定时器换来，也都带着明确边界。

| 承诺 | 内核靠什么实现 | 代价与边界 |
| --- | --- | --- |
| 面向连接 | 两端各维护一份 TCB，用四元组标识连接 | 握手至少 1 个 RTT 才能发数据；每条连接占内核内存；中间设备也可能维护状态 |
| 可靠 | 序号、累积确认、超时重传、快速重传、校验和 | 只保证「最终送达或明确报错」，不保证时延；校验和很弱；进程崩溃仍可能丢已确认数据 |
| 有序字节流 | 序号排序、去重、接收窗口 | 没有消息边界，应用必须自己做 framing；一个字节丢失会阻塞后续字节（队头阻塞） |
| 全双工 | 两个方向各自独立的序号、窗口和关闭流程 | 关闭要两个方向分别进行，所以是「四次」；存在半关闭状态 |

**机制**：TCP 把应用写入的字节编号，接收端按编号重组；确认号表示该编号之前的字节都已收到。一次 `send` 可能被拆成多段，多次 `send` 也可能被合并成一段——所谓「粘包」不是 TCP 的缺陷，而是应用没有定义消息边界。

**边界**：传输层可靠不等于业务可靠。服务端已扣款但响应丢失，客户端重试仍会重复扣款；所以幂等键、去重表、对账依然必要。反过来，TCP 的校验和只有 16 位反码和，抗篡改能力很弱，完整性要靠 TLS 或应用层校验。

**实践**：应用协议必须显式定义长度前缀、分隔符或定长消息；长连接必须定义心跳和重连；对「连接已建立」不能推导出「对端进程还活着」。序号、确认、重传与窗口的细节见 [TCP 可靠传输与流量控制](tcp-reliability-and-flow-control.md)，拥塞窗口的演进见 [TCP 拥塞控制](tcp-congestion-control.md)。

### 1.2 TCP 与 UDP 的本质差异

| 维度 | TCP | UDP |
| --- | --- | --- |
| 连接 | 三次握手建立，四次挥手关闭 | 无连接，直接按数据报收发 |
| 首部 | 20~60 字节 | 8 字节 |
| 可靠性 | 确认、重传、排序、去重 | 不保证送达、不保证顺序 |
| 流量/拥塞控制 | 接收窗口 + 拥塞窗口 | 无，应用自己控制 |
| 传输单元 | 字节流 | 数据报，保留边界 |
| 广播/组播 | 不支持 | 支持 |
| NAT 友好度 | 状态可被跟踪，但超时会假死 | 无状态，但需应用保活 |
| 典型场景 | HTTP/1.1、HTTP/2、数据库、RPC | DNS、音视频、游戏、QUIC、指标上报 |

**结论**：UDP 不是「不可靠的 TCP」，而是另一份契约：把可靠性、拥塞控制、多路复用的实现位置从内核移到了应用。QUIC 正是把「序号 + 确认 + 重传 + 拥塞控制」在用户态重做一遍，换取可演进、无队头阻塞和连接迁移。

### 1.3 TCP 报文头逐字段

RFC 9293 定义的 TCP 首部如下（一个刻度为 1 bit）：

```text
 0                   1                   2                   3
 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|          Source Port          |       Destination Port        |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                        Sequence Number                        |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                    Acknowledgment Number                      |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|  Data |       |C|E|U|A|P|R|S|F|                               |
| Offset| Rsrvd |W|C|R|C|S|S|Y|I|            Window             |
|       |       |R|E|G|K|H|T|N|N|                               |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|           Checksum            |         Urgent Pointer        |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                           [Options]                           |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                             Data                              |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
```

| 字段 | 长度 | 含义 | 易错点 |
| --- | --- | --- | --- |
| 源端口 / 目的端口 | 各 16 bit | 标识两端进程 | 端口不是连接的唯一标识，四元组才是 |
| 序号 Sequence Number | 32 bit | 本段第一个数据字节的编号 | SYN 置位时是 ISN，且 SYN 占 1 个序号；纯 ACK 不占序号 |
| 确认号 Acknowledgment Number | 32 bit | 期望收到的下一个序号 | 仅 ACK=1 时有效；累积确认，不能表达空洞 |
| 数据偏移 Data Offset | 4 bit | 首部长度，单位 4 字节 | 取值 5~15，对应 20~60 字节 |
| 保留位 | 4 bit | 未来使用 | RFC 9293 要求发送置 0、接收忽略 |
| 控制位 | 8 bit | CWR、ECE、URG、ACK、PSH、RST、SYN、FIN | RFC 9293 按 RFC 3168 纳入 CWR/ECE |
| 窗口 Window | 16 bit | 接收窗口大小 | 未协商窗口扩大时最大 65535；扩大后按 shift 左移 |
| 校验和 Checksum | 16 bit | 伪首部 + 首部 + 数据的反码和 | 必填；发送端网卡 offload 会让本机抓包显示「坏校验和」 |
| 紧急指针 Urgent Pointer | 16 bit | URG=1 时指向紧急数据之后 | 语义被 RFC 6093 修正，现代应用几乎不用 |
| 选项 Options | 0~40 字节 | MSS、窗口扩大、SACK、时间戳、TFO 等 | 必须 4 字节对齐，不足用 NOP/EOL 填充 |
| 数据 Data | 可变 | 上层字节流 | 握手阶段通常为空，TFO 例外 |

**实践**：用 `tcpdump -S` 看绝对序号，默认显示的是相对序号；本机抓发送方向报文看到 `bad tcp checksum`，多半是 checksum offload，不是真的坏了，应在接收端抓或关闭 offload 验证。

### 1.4 握手时协商的选项

TCP 选项只在握手阶段可靠协商，连接建立后再改通常无效。

| 选项 | Kind | 长度 | 出现位置 | 作用 | 不支持时 |
| --- | --- | --- | --- | --- | --- |
| MSS | 2 | 4 | SYN | 通告「我能接收的最大段」 | 默认按 536 字节（IPv4）/ 1220 字节（IPv6） |
| 窗口扩大 Window Scale | 3 | 3 | SYN | 窗口左移 0~14 位 | 窗口上限 64 KB，高带宽长肥管道吞吐受限 |
| SACK Permitted | 4 | 2 | SYN | 允许后续用 SACK 块描述空洞 | 只能累积确认，一次丢多段恢复慢 |
| Timestamps | 8 | 10 | SYN | RTT 测量 + PAWS 防序号回绕 | 无 RTTM、无 PAWS；`tcp_tw_reuse` 不可用 |
| TFO | 34 | 可变 | SYN | 携带 cookie 与首包数据 | 退化为普通三次握手 |

几个容易答错的点：

- **MSS 是接收能力，不是发送能力**。A 通告 MSS=1460，意思是「发给我时每段数据别超过 1460」；A 自己发多大，取决于 B 通告的 MSS 和路径 MTU。Linux 默认按出口 MTU 减 40（IPv4）或减 60（IPv6）计算。
- **窗口扩大只协商一次**。shift 最大 14，理论上窗口可到 `65535 << 14 ≈ 1 GB`；两端都发才会启用，只有一端发则退回 64 KB。
- **时间戳选项本身 10 字节**（kind+len+8 字节数据），为 4 字节对齐通常再加 2 个 NOP，线上一共占 12 字节；它同时承担 RTT 测量和 PAWS，是 `tcp_tw_reuse` 的前提。
- **TFO 的 cookie 绑定客户端 IP**，NAT 换出口或移动网络切换后 cookie 失效，需要重新申请。

**RFC 9293 与 RFC 793 的主要差异**（RFC 9293 第 5 节）：

1. 废止 RFC 793 及 879、2873、6093、6429、6528、6691，纳入其规范性内容；
2. 控制位按 RFC 3168 补齐 CWR/ECE，保留位语义明确为「发 0、收忽略」；
3. ISN 生成分层要求：时钟驱动 MUST-8，`F()` 不可外部计算 MUST-9，完整公式 `ISN = M + F(...)` 为 SHOULD（SHLD-1，RFC 6528）；
4. RST 处理引入 RFC 5961 的 challenge ACK 与严格序号校验；
5. 紧急指针语义按 RFC 6093 修正，MSS 与校验和细节按 RFC 6691、RFC 2873 澄清；
6. 明确连接由四元组定义，必须支持同时打开，TIME_WAIT 可在更高 ISN 前提下被新 SYN 复用。

### 1.5 「一条连接」到底由什么标识

一条 TCP 连接由四元组唯一标识：`(源 IP, 源端口, 目的 IP, 目的端口)`。由此推出三个工程结论：

- 服务端 `0.0.0.0:80` 只是监听端点，不是连接；每条 accepted 连接都有独立的四元组和独立 socket。
- 同一四元组可以被重用，但旧连接的延迟报文可能伤害新连接，所以需要 TIME_WAIT 和随机 ISN 双重保护。
- `SO_REUSEPORT` 允许多个进程监听同一端口，内核按四元组哈希分流；它解决的是「多 listener 并行 accept」，不是「同一连接被多个进程读」。

---

## 2. 三次握手：同步两个随机序号

### 2.1 报文与时序

```mermaid
sequenceDiagram
    participant C as 客户端
    participant S as 服务端
    Note over C: CLOSED
    Note over S: LISTEN
    C->>S: SYN seq=x
    Note over C: SYN_SENT
    S->>C: SYN+ACK seq=y ack=x+1
    Note over S: SYN_RCVD
    C->>S: ACK seq=x+1 ack=y+1
    Note over C,S: ESTABLISHED
```

RFC 9293 图 6 给出的标准示例（序号为示意值）：

```text
TCP Peer A                                           TCP Peer B

1.  CLOSED                                               LISTEN

2.  SYN-SENT    --> <SEQ=100><CTL=SYN>               --> SYN-RECEIVED

3.  ESTABLISHED <-- <SEQ=300><ACK=101><CTL=SYN,ACK>  <-- SYN-RECEIVED

4.  ESTABLISHED --> <SEQ=101><ACK=301><CTL=ACK>       --> ESTABLISHED

5.  ESTABLISHED --> <SEQ=101><ACK=301><CTL=ACK><DATA> --> ESTABLISHED
```

三个细节：

- SYN 占用 1 个序号，所以确认号是 `x+1`；纯 ACK 不占序号，所以第 5 步带数据时序号仍是 101。
- 第三个 ACK 可以顺带携带数据，RFC 9293 图 6 第 5 行就是这种写法；但第一个 SYN 携带数据在通用实现里不被可靠处理，第二个 SYN+ACK 通常也不带数据。
- 握手阶段协商的选项只在这一轮有效；之后窗口扩大、时间戳等参数固定，不能再改。

**一次 SYN 的字段示例**（示意，非实采）：

```text
Flags [S], seq 1000, win 64240,
options [mss 1460, sackOK, TS val 123456 ecr 0, nop, wscale 7]
```

`mss 1460` 表示「发给我最多 1460 字节数据」；`wscale 7` 表示窗口字段要左移 7 位；`TS val` 是本端时间戳，`ecr` 回显对端时间戳。

### 2.2 双方状态迁移

| 阶段 | 客户端状态 | 服务端状态 | 关键动作 |
| --- | --- | --- | --- |
| 初始 | CLOSED | LISTEN | 服务端调用 `listen()`，内核创建监听 socket |
| 客户端发 SYN | SYN_SENT | LISTEN | 选择随机 ISN，启动 SYN 重传定时器 |
| 服务端回 SYN+ACK | SYN_SENT | SYN_RCVD | 分配 request_sock，进入半连接队列，启动 SYN+ACK 定时器 |
| 客户端回 ACK | ESTABLISHED | SYN_RCVD | 客户端认为连接可用，可立即发数据 |
| ACK 到达服务端 | ESTABLISHED | ESTABLISHED | 内核创建子 socket，放入全连接队列，等待 `accept()` |

这里有一个常被忽略的解耦：**三次握手在内核完成，`accept()` 只是从全连接队列取走已建立的连接**。服务端进入 ESTABLISHED 不等于应用已经处理；如果应用 accept 慢，连接会堆在队列里，客户端却已经认为连接成功。

### 2.3 为什么是三次，不是两次或四次

**结论**：三次是同时满足「双方都确认自己和对方的收发能力」与「排除旧连接请求」的最小报文数；四次是逻辑上的四个步骤，因为 SYN 和 ACK 可以合并在一个报文里，所以压缩成三次。

RFC 9293 把同步拆成四步：

```text
1) A --> B  SYN my sequence number is X
2) A <-- B  ACK your sequence number is X
3) A <-- B  SYN my sequence number is Y
4) A --> B  ACK your sequence number is Y
```

第 2、3 步可以合并成一个 SYN+ACK，于是变成三次。逐条看每次报文让双方「确认」了什么：

| 报文 | 服务端新确认 | 客户端新确认 |
| --- | --- | --- |
| SYN | 客户端能发 | 无 |
| SYN+ACK | 无新信息 | 服务端能收能发；自己的 SYN 被收到 |
| ACK | 客户端能收；自己的 SYN 被收到 | 无新信息 |

**为什么两次不够**：

1. 首要原因是 RFC 9293 所说的旧连接请求：一个早已失效的 SYN 延迟到达，服务端若只凭 SYN 建立连接，会创建一个客户端根本不知道的连接，浪费资源，还可能把后续旧数据当新数据。
2. 其次，服务端发完 SYN+ACK 后不知道客户端是否收到，也无法确认自己的 ISN 被客户端认可；若 SYN+ACK 丢失，服务端已 ESTABLISHED，客户端仍 SYN_SENT，形成半开连接。

RFC 9293 明确写道：「The principal reason for the three-way handshake is to prevent old duplicate connection initiations from causing confusion.」第三个 ACK 的作用，就是让服务端在「客户端确实收到了我的 SYN+ACK，并且这个 SYN 是当前这一轮」之后才提交连接。

**为什么四次多余**：ACK 和 SYN 在同一个方向可以合并在一个报文里（全双工），没有必要分成两个包。逻辑上确实是四件事，线路上是三个包。

**边界**：三次握手只能防「旧报文」，防不了「伪造源 IP」和「中间人」。攻击者可以伪造 SYN 耗尽服务端半连接队列（SYN flood），也可以在路径上窃听/篡改（需要 TLS）。握手成功也不代表应用层可用——端口能连上但服务无响应，是另一类故障。

### 2.4 ISN 为什么必须随机

**结论**：ISN 不是从 0 或 1 开始，而是「时钟 + 带密钥的伪随机函数」生成；目的有两个：避免旧连接的延迟报文被新连接误收，以及让链路上的攻击者无法猜中序号去注入、伪造或 Reset 连接。

RFC 9293 3.4.1 的写法：

```text
ISN = M + F(localip, localport, remoteip, remoteport, secretkey)
```

- `M` 是一个约每 4 微秒递增一次的 32 位时钟（时钟驱动 MUST-8），约 4.55 小时回绕，远大于 MSL；
- `F` 是以四元组和密钥为输入的伪随机函数，必须无法从外部计算（MUST-9）；
- 完整公式本身是 SHOULD（SHLD-1）；这样即使同一四元组被快速复用，新连接的序号空间也不会和旧连接重叠。

Linux 的实现（`net/core/secure_seq.c`）：

```c
hash = siphash_3u32(saddr, daddr,
                    sport << 16 | dport, &net_secret);
return seq_scale(hash);   /* seq + (ktime_get_real_ns() >> 6) */
```

即 siphash(四元组, 每次启动随机生成的密钥) 再叠加一个 64 ns 周期的时钟项。64 ns 时钟的 32 位回绕周期约 274 秒，仍大于 Linux 的 TIME_WAIT 60 秒，满足「同一四元组的新旧序号不重叠」。

**如果 ISN 可预测会怎样**：

- 链路上的 off-path 攻击者可以盲猜序号，伪造 RST 断开连接，或注入数据；
- 同一四元组快速复用时，旧连接的延迟段可能落在新连接的接收窗口内，造成数据错乱；
- SYN cookie 也依赖 ISN 的不可预测性。

**边界**：随机 ISN 不是加密。on-path 攻击者能看到真实序号，仍可注入；防御要靠 TLS、TCP-AO 或网络层隔离。ISN 随机也不解决端口扫描——扫描器不需要猜序号就能收到 RST。

### 2.5 SYN 重传与超时

SYN 或 SYN+ACK 丢失时，TCP 只能靠定时器重传。

| 参数 | 默认值 | 控制什么 | 文档口径的总时长 |
| --- | --- | --- | --- |
| `net.ipv4.tcp_syn_retries` | 6 | 主动连接时 SYN 重传次数 | 最后一次重传约 67 s，最终放弃约 131 s |
| `net.ipv4.tcp_synack_retries` | 5 | 被动连接时 SYN+ACK 重传次数 | 最后一次约 31 s，最终放弃约 63 s |
| `net.ipv4.tcp_syn_linear_timeouts` | 4 | 主动连接前几次 SYN 重传线性退避；不影响 SYNACK | 退避序列为 1、1、1、1、1、2、4……秒 |

（默认值与时长取自 Linux 6.12 `Documentation/networking/ip-sysctl.rst`；早期内核没有线性退避，`tcp_syn_retries=6` 对应约 127 秒。）

几个工程结论：

- `connect()` 在默认参数下可能阻塞两分钟才返回 `ETIMEDOUT`。业务侧通常设更短连接超时（如 1~3 秒），但弱网丢包时过短会误判。
- 服务端在 SYN_RCVD 期间持有 request_sock，SYN+ACK 重传 5 次仍无 ACK 就丢弃；这就是半连接队列会被 SYN flood 撑爆的原因。
- SYN 重传使用同一个 ISN，不是重新随机；否则对端无法判断是不是同一次连接请求。
- 服务端的 `tcp_synack_retries` 调小可以缩短半连接占用时间，但会降低弱网下的建连成功率。

### 2.6 同时打开

双方几乎同时向对方发 SYN 时，会走「同时打开」路径：

```text
A: CLOSED -> SYN_SENT -> SYN_RCVD -> ESTABLISHED
B: CLOSED -> SYN_SENT -> SYN_RCVD -> ESTABLISHED
```

A 收到 B 的 SYN（不带 ACK）后，从 SYN_SENT 进入 SYN_RCVD，回 SYN+ACK；B 同理。双方收到对方的 SYN+ACK 后进入 ESTABLISHED。RFC 9293 要求实现必须支持同时打开（MUST-10），但实际公网场景极少见，更多出现在双向主动连接的私有协议里。

### 2.7 握手能带数据吗

这是高频追问，答案要分三种报文：

| 报文 | 能否带数据 | 说明 |
| --- | --- | --- |
| 第一个 SYN | 规范不保证，通用实现通常忽略 | RFC 9293 允许在 SYN_RCVD 处理随 SYN 到达的数据，但多数栈不把这段数据当可靠交付；TFO 是例外 |
| SYN+ACK | 通常不带 | 服务端还没收到客户端的 ACK，带了也要重传；TFO 服务端可在验证 cookie 后携带数据 |
| 第三个 ACK | 可以带 | 客户端已进入 ESTABLISHED，数据随 ACK 一起发，节省一个报文 |

所以面试里最稳的回答是：**第三个 ACK 可以携带数据；第一个 SYN 在标准里不被可靠处理，TFO 通过 cookie 机制才让 SYN 带数据变得可用；SYN+ACK 一般不带数据。**

---

## 3. 服务端 accept 队列：半连接、全连接与 SYN flood

### 3.1 两条队列

```text
客户端                服务端内核                                应用
  |                      |                                        |
  |------ SYN ---------->|  SYN queue / request_sock (SYN_RCVD)   |
  |<---- SYN+ACK --------|                                        |
  |------ ACK ---------->|  accept queue / child socket           |
  |                      |  (ESTABLISHED, 等待 accept)  --------->| accept()
  |<========= 数据 ======|                                        |
```

- **半连接队列（SYN queue）**：收到 SYN、回了 SYN+ACK、还没收到最终 ACK 的请求，内核用 `request_sock` 表示，状态 SYN_RCVD。
- **全连接队列（accept queue）**：三次握手完成、已创建子 socket、等待应用 `accept()` 取走的连接，状态 ESTABLISHED。

两条队列的容量都受 `listen()` 的 backlog 影响，但完整链路还牵扯 `somaxconn` 和 `tcp_max_syn_backlog`。

### 3.2 backlog、somaxconn、tcp_max_syn_backlog 的关系

先看内核的真实路径（Linux 6.12）：

```c
/* net/socket.c: __sys_listen_socket() */
somaxconn = READ_ONCE(sock_net(sock->sk)->core.sysctl_somaxconn);
if ((unsigned int)backlog > somaxconn)
    backlog = somaxconn;

/* net/ipv4/af_inet.c: __inet_listen_sk() */
WRITE_ONCE(sk->sk_max_ack_backlog, backlog);

/* include/net/sock.h */
static inline bool sk_acceptq_is_full(const struct sock *sk)
{
    return READ_ONCE(sk->sk_ack_backlog) > READ_ONCE(sk->sk_max_ack_backlog);
}

/* include/net/inet_connection_sock.h */
static inline int inet_csk_reqsk_queue_is_full(const struct sock *sk)
{
    return inet_csk_reqsk_queue_len(sk) >= READ_ONCE(sk->sk_max_ack_backlog);
}
```

由此得到三个结论：

1. 应用传入的 backlog 先被 `somaxconn` 截断，再写入 `sk_max_ack_backlog`；
2. 全连接队列满的判断是 `sk_ack_backlog > sk_max_ack_backlog`；
3. 半连接队列满的判断同样对比 `sk_max_ack_backlog`（v6.12 用 `>=`，等于上限即判满），而不是直接对比 `tcp_max_syn_backlog`。

| 参数 | 作用域 | 默认值 / 计算 | 说明 |
| --- | --- | --- | --- |
| `listen(fd, backlog)` | 单个监听 socket | 应用决定 | 有效值被 `somaxconn` 截断 |
| `net.core.somaxconn` | 每个 network namespace | 4096（Linux 5.4 起；此前 128） | 全局上限，容器有独立 netns |
| `net.ipv4.tcp_max_syn_backlog` | 每个监听 socket（文档口径） | `max(128, ehash_entries / 128)`，随内存增长 | 6.x 中主要用于关闭 syncookies 时的「最后四分之一保留」策略 |
| `net.ipv4.tcp_syncookies` | 全局 | 1 | 半连接队列溢出时启用 cookie |
| `net.ipv4.tcp_abort_on_overflow` | 全局 | 0 | 全连接队列满时是否回 RST |

`tcp_max_syn_backlog` 的默认值不是固定数字，而是由 TCP established 哈希表大小推导（`net/ipv4/tcp_ipv4.c: tcp_set_hashinfo()`）：

```c
net->ipv4.tcp_death_row.sysctl_max_tw_buckets = ehash_entries / 2;
net->ipv4.sysctl_max_syn_backlog = max(128U, ehash_entries / 128);
```

`ehash` 大约每 128 KB 内存一个槽位，上限 512K 槽位（`net/ipv4/tcp.c: tcp_init()`）。所以 16 GB 内存的机器大致是 `tcp_max_syn_backlog ≈ 1024`、`tcp_max_tw_buckets ≈ 65536`；64 GB 以上才接近 4096 / 262144。发行版可能通过 sysctl.d 覆盖，实际值以 `/proc/sys/net/ipv4/tcp_max_syn_backlog` 为准。

**关于「半连接队列到底多大」的准确说法**：

- 队列满判断对比的是 `sk_max_ack_backlog`（即 `min(backlog, somaxconn)`），所以只看 `tcp_max_syn_backlog` 调参是不够的；
- 当 `tcp_syncookies=0` 且队列进入最后四分之一时，内核只接受「已被证明可达」的对端（`tcp_peer_is_proven`），其余 SYN 丢弃（`net/ipv4/tcp_input.c: tcp_conn_request()`）。因此关闭 syncookies 时，`tcp_max_syn_backlog` 会成为事实上的软上限；
- 文档仍称其为 SYN_RECV 上限，属历史口径，需结合源码理解。

### 3.3 队列溢出时会发生什么

| 溢出点 | 默认行为 | 计数器 | 客户端感受 |
| --- | --- | --- | --- |
| 半连接队列满，`tcp_syncookies=1` | 不保留 request_sock，SYN+ACK 带 cookie | `TCPReqQFullDoCookies` | 可能正常建立，但选项能力下降 |
| 半连接队列满，`tcp_syncookies=0` | 丢弃 SYN | `TCPReqQFullDrop`，日志 `Possible SYN flooding` | 重传 SYN，最终超时 |
| 全连接队列满，新 SYN 到达 | 直接丢弃 SYN | `ListenOverflows` 与 `ListenDrops` 同时 +1 | 重传 SYN |
| 全连接队列满，最终 ACK 到达 | 默认丢弃 ACK，不创建子 socket；`tcp_abort_on_overflow=1` 时回 RST | 同样两者 +1；abort 时另加 `EmbryonicRsts` | 默认会重试，可能延迟建立；开 abort 则直接 `Connection reset` |

`ListenOverflows` 是 accept queue 溢出专项指标，`ListenDrops` 是所有监听丢弃的汇总；两条路径都会同时增加两者。`tcp_abort_on_overflow` 默认关闭是有原因的：突发流量下队列短暂满，丢 ACK 让客户端重试，等 accept 腾出空间后仍能建立；直接 RST 会把本可成功的连接杀掉。代价是客户端可能卡在「以为已建立」的状态直到超时。只有 accept 不过来且希望快速失败时才开。

**排查命令**：

```bash
# 全连接队列当前长度 vs 上限
ss -lnt

# 累计溢出与丢弃
nstat -az | grep -E 'ListenOverflows|ListenDrops|TCPReqQFullDrop|TCPReqQFullDoCookies'
```

`ss -lnt` 的 `Recv-Q` 是当前全连接队列长度，`Send-Q` 是配置的 backlog（`sk_max_ack_backlog`）。如果 `Recv-Q` 长期贴近 `Send-Q`，说明应用 accept 速度跟不上，调大 backlog 只能延缓，根因是 accept 循环或业务处理阻塞。

### 3.4 SYN flood 与 SYN cookies

**攻击原理**：攻击者伪造大量源 IP 发 SYN。服务端为每个 SYN 分配 request_sock、回 SYN+ACK、等待最终 ACK；由于源 IP 是伪造的，ACK 永远不会来，半连接队列被占满，合法 SYN 被丢弃。

**SYN cookie 的思路**：不保存 request_sock，把连接信息编码进 SYN+ACK 的初始序号里。SYN+ACK 的 `seq` 由 `hash(四元组, 时间计数器, 密钥)` 生成；客户端回 ACK 时确认号必须是 `cookie+1`，服务端重新计算并校验，通过才创建连接。这样服务端在握手完成前不占状态，SYN flood 的成本被推回给攻击者。

**何时启用**：`tcp_syncookies=1`（默认）只在半连接队列溢出时启用；`=2` 无条件启用，仅用于测试。

**代价**：

- 不保存 request_sock，无法针对单个半连接做精细重传和状态跟踪；
- 选项协商能力下降：Linux 会把窗口扩大、SACK、ECN 编码进时间戳的低位，如果客户端没带时间戳，这些扩展就丢了；MSS 也被压缩到少量档位；
- TFO 等依赖请求状态的特性不可用；
- cookie 密钥轮换、NAT 改变源 IP 都会导致校验失败，客户端需要重试。

所以 SYN cookies 是**兜底**，非常规手段。合法连接把队列打满时，应该先查 `tcp_max_syn_backlog`、accept 速度、backlog 和应用处理能力，而不是长期开着 `=2`。

**其他防护**：云厂商的 SYN proxy、四层负载均衡代为握手、`tcp_synack_retries` 调小、入口限速与 anycast 清洗。`tcp_abort_on_overflow` 不是 SYN flood 的防护手段，它只影响全连接队列溢出。

### 3.5 服务端 backlog 在框架与容器里的默认值

| 组件 | 默认 backlog | 说明 |
| --- | --- | --- |
| Java `ServerSocket` | 50 | 不显式设置时的默认值 |
| Tomcat | `acceptCount=100` | 全连接队列满后新连接排队上限 |
| Nginx | `listen ... backlog=511` | 未配置时 511 |
| Go `net.Listen` | 读取 `somaxconn` | 标准库自动取系统上限 |

容器环境要特别注意：`somaxconn` 是 per-netns 的，Pod/容器有独立网络命名空间，不要假设它等于宿主机；老内核或老镜像可能是 128。Kubernetes 中可通过 Pod 的 `sysctls` 或运行时配置调整 `net.core.somaxconn`，但需要确认集群的 sysctl 白名单。

---

## 4. 四次挥手：两个方向独立关闭

### 4.1 为什么是四次

TCP 是全双工，两个方向独立。A 调用 `close()` 只表示「A 没有数据要发了」，不代表 B 也没有数据要发。因此：

1. A 发 FIN，表示 A→B 方向结束；
2. B 回 ACK，表示收到 FIN，但 B 可能还有数据要发；
3. B 发完剩余数据后，再发 FIN，表示 B→A 方向结束；
4. A 回 ACK，B 关闭。

第 2、3 步不能合并，因为 B 可能还有数据没发完。**如果 B 收到 FIN 时也没有数据要发，且应用立即 close，ACK 和 FIN 可以合并在一个报文里**，线路上就只看到三个包（FIN、FIN+ACK、ACK）。所以「四次挥手」是逻辑模型，实际抓包可能是三个包。

**半关闭**：`shutdown(fd, SHUT_WR)` 只关闭写方向，仍然可以读；对端看到 FIN 后进入 CLOSE_WAIT，仍可继续发送数据。HTTP/1.0 的 `Connection: close`、某些 RPC 的「客户端发完请求就半关闭」都利用了这个能力。

### 4.2 正常路径状态机（Linux 60s）

```mermaid
stateDiagram-v2
    [*] --> CLOSED
    CLOSED --> SYN_SENT: active open / send SYN
    CLOSED --> LISTEN: passive open
    LISTEN --> SYN_RCVD: recv SYN / send SYN+ACK
    SYN_SENT --> SYN_RCVD: recv SYN / send SYN+ACK
    SYN_SENT --> ESTABLISHED: recv SYN+ACK / send ACK
    SYN_RCVD --> ESTABLISHED: recv ACK
    ESTABLISHED --> FIN_WAIT_1: close / send FIN
    ESTABLISHED --> CLOSE_WAIT: recv FIN / send ACK
    FIN_WAIT_1 --> FIN_WAIT_2: recv ACK of FIN
    FIN_WAIT_1 --> CLOSING: recv FIN / send ACK
    FIN_WAIT_1 --> TIME_WAIT: recv FIN+ACK / send ACK
    FIN_WAIT_2 --> TIME_WAIT: recv FIN / send ACK
    CLOSING --> TIME_WAIT: recv ACK of FIN
    CLOSE_WAIT --> LAST_ACK: close / send FIN
    LAST_ACK --> CLOSED: recv ACK of FIN
    TIME_WAIT --> CLOSED: timeout 60s
```

| 状态 | 谁在其中 | 含义 | 退出条件 |
| --- | --- | --- | --- |
| LISTEN | 服务端 | 等待 SYN | 收到 SYN |
| SYN_SENT | 主动连接方 | 已发 SYN，等 SYN+ACK | 收到 SYN+ACK 或超时 |
| SYN_RCVD | 被动连接方 | 已回 SYN+ACK，等 ACK | 收到 ACK 或重传超时 |
| ESTABLISHED | 双方 | 连接可用 | close 或收到 FIN/RST |
| FIN_WAIT_1 | 主动关闭方 | 已发 FIN，等 ACK 或对方的 FIN | 收到 ACK 进 FIN_WAIT_2；收到 FIN 进 CLOSING 或 TIME_WAIT |
| FIN_WAIT_2 | 主动关闭方 | 自己的 FIN 已确认，等对方 FIN | 收到 FIN 进 TIME_WAIT |
| CLOSE_WAIT | 被动关闭方 | 收到 FIN，等本地应用 close | 应用 close 后发 FIN 进 LAST_ACK |
| CLOSING | 双方同时关闭 | 都发了 FIN，等对方 ACK | 收到 ACK 进 TIME_WAIT |
| LAST_ACK | 被动关闭方 | 已发 FIN，等最后 ACK | 收到 ACK 进 CLOSED |
| TIME_WAIT | 主动关闭方 | 等 2MSL，确保最后 ACK 可达、旧报文消亡 | 超时进 CLOSED |
| CLOSED | 无连接 | 没有 TCB | — |

图中只画正常路径，超时、RST 等异常边见 4.6、7.1；`timeout 60s` 是 Linux 实现，RFC 的 2MSL 为 4 分钟。FIN_WAIT_1 同时收到 FIN 和自己 FIN 的 ACK 时可直接进 TIME_WAIT（图 5 注 2）。

### 4.3 正常关闭与真实状态观测

RFC 9293 图 12 的正常关闭（A 主动关闭，B 被动关闭）：

```text
1.  ESTABLISHED                                          ESTABLISHED
2.  (Close)
    FIN-WAIT-1  --> <SEQ=100><ACK=300><CTL=FIN,ACK>  --> CLOSE-WAIT
3.  FIN-WAIT-2  <-- <SEQ=300><ACK=101><CTL=ACK>      <-- CLOSE-WAIT
4.                                                       (Close)
    TIME-WAIT   <-- <SEQ=300><ACK=101><CTL=FIN,ACK>  <-- LAST-ACK
5.  TIME-WAIT   --> <SEQ=101><ACK=301><CTL=ACK>      --> CLOSED
6.  (2 MSL)
    CLOSED
```

下面是在 macOS（Darwin 25.3.0）arm64 本机 loopback 上真实观测到的状态迁移（Python 3 起一对 socket，客户端先 close，服务端后 close；已截去 macOS `netstat -v` 的扩展列）：

```text
# 建立后
tcp4 0 0 127.0.0.1.45678 127.0.0.1.54232 ESTABLISHED
tcp4 0 0 127.0.0.1.54232 127.0.0.1.45678 ESTABLISHED
tcp4 0 0 127.0.0.1.45678 *.* LISTEN

# 客户端 close 后：客户端 FIN_WAIT_2，服务端 CLOSE_WAIT
tcp4 0 0 127.0.0.1.45678 127.0.0.1.54232 CLOSE_WAIT
tcp4 0 0 127.0.0.1.54232 127.0.0.1.45678 FIN_WAIT_2

# 服务端也 close 后：主动关闭方进入 TIME_WAIT
tcp4 0 0 127.0.0.1.54232 127.0.0.1.45678 TIME_WAIT
```

这段输出对应四个动作：客户端 close 发 FIN；服务端内核回 ACK 但应用没 close，所以停在 CLOSE_WAIT；客户端收到 ACK 进 FIN_WAIT_2；服务端应用 close 发 FIN，客户端回 ACK 并进入 TIME_WAIT。Linux 上等价命令是：

```bash
ss -tan state established
ss -tan state close-wait
ss -tan state time-wait
```

### 4.4 同时关闭

双方几乎同时调用 close，各自发 FIN：

```text
A: ESTABLISHED -> FIN_WAIT_1 -> CLOSING -> TIME_WAIT -> CLOSED
B: ESTABLISHED -> FIN_WAIT_1 -> CLOSING -> TIME_WAIT -> CLOSED
```

A 收到 B 的 FIN 时，自己的 FIN 还没被确认，于是进入 CLOSING 并回 ACK；等收到自己 FIN 的 ACK 后再进 TIME_WAIT。双方都承担 TIME_WAIT。RFC 9293 图 13 给出了完整报文序列。

### 4.5 谁先关闭，谁承担代价

| 角色 | 进入的状态 | 代价 | 何时合适 |
| --- | --- | --- | --- |
| 主动关闭方 | FIN_WAIT_1/2、TIME_WAIT | 端口被占用约 60 秒；每条 TIME_WAIT 约几百字节内核内存 | 客户端端口充足、或服务端希望快速释放业务资源 |
| 被动关闭方 | CLOSE_WAIT、LAST_ACK | 如果应用不 close，会永久占用 fd 和内存 | 应用需要把剩余数据发完再关 |

工程上的常见选择：

- HTTP/1.1 短连接由服务端在响应后关闭，服务端承担 TIME_WAIT；长连接由客户端在空闲超时后关闭，客户端承担 TIME_WAIT。
- 客户端端口紧张时，让服务端先关（例如服务端 keepalive 超时短于客户端），客户端就不会积累 TIME_WAIT。
- 服务端 TIME_WAIT 多通常是正常的：每个客户端四元组不同，TIME_WAIT 之间不冲突，主要成本是内存和本地端口（服务端本地端口固定，通常不涉及端口耗尽）。

### 4.6 FIN 重传与孤儿连接

FIN 也会丢，也会重传。主动关闭方在 FIN_WAIT_1 等 ACK，超时重传 FIN；被动关闭方在 LAST_ACK 等 ACK，同样重传。应用已经 close、内核仍在等待对端的连接叫「孤儿连接」，受 `tcp_max_orphans` 限制；孤儿连接停在 FIN_WAIT_2 时，由 `tcp_fin_timeout`（默认 60 秒）回收。

`tcp_fin_timeout` 只作用于**孤儿 FIN_WAIT_2**，不作用于 TIME_WAIT。把它调小并不能减少 TIME_WAIT；反而会让「对端还有数据要发」的半关闭连接被提前 abort，可能丢数据。

---

## 5. TIME_WAIT：2MSL 的真正目的与工程处置

### 5.1 两个目的

TIME_WAIT 有两个理由：

1. **让最后一个 ACK 有机会重传**。主动关闭方发完最后 ACK 后，如果这个 ACK 丢了，被动关闭方会重传 FIN；主动关闭方还在 TIME_WAIT，可以再回一次 ACK。如果直接 CLOSED，收到重传 FIN 只能回 RST，对端会认为连接异常。
2. **让旧连接的重复报文在网络中消亡**。同一四元组被快速复用时，旧连接延迟的报文可能到达；等待 2MSL 后，旧报文要么已过期，要么被新连接的序号/时间戳拒绝。

RFC 9293 规定主动关闭方必须在 TIME_WAIT 停留 2×MSL（MUST-13），并把 MSL 取为 2 分钟，所以理论上是 4 分钟。

### 5.2 为什么是主动关闭方

最后一个 ACK 是主动关闭方发的，只有它需要「保留重发最后 ACK 的能力」。被动关闭方在发完自己的 FIN、收到 ACK 后就进入 CLOSED，它没有需要重传的报文；如果它也等 2MSL，只会白白占用资源。

从「谁的错误谁负责」角度看：主动关闭方发起了关闭，它承担 TIME_WAIT 的端口和内存成本，是协议设计上的对称性代价。

### 5.3 Linux 的实现：60 秒，不是 4 分钟

Linux 没有真的等 2×MSL=4 分钟，而是硬编码 60 秒（`include/net/tcp.h`）：

```c
#define TCP_TIMEWAIT_LEN (60*HZ) /* how long to wait to destroy TIME-WAIT
                                  * state, about 60 seconds */
#define TCP_FIN_TIMEOUT TCP_TIMEWAIT_LEN
```

原因很实际：现代互联网的 MSL 远小于 RFC 假设的 2 分钟，60 秒足以覆盖绝大多数延迟报文；固定值也避免了 MSL 配置带来的复杂性。所以面试里说「Linux 的 TIME_WAIT 是 2MSL，约 4 分钟」是不准确的——**协议概念是 2MSL，Linux 实现是 60 秒**。

TIME_WAIT 到期由 `tcp_tw_timer` 处理；在 `tcp_timewait_state_process()` 中，如果收到重复 FIN，会重新计时；如果收到合法 SYN 且满足条件，可以复用该 TIME_WAIT 直接建连（RFC 9293 MAY-2）。另一个边界是 TIME_WAIT assassination：TIME_WAIT 中收到 RST 时，默认 `tcp_rfc1337=0` 会立即销毁该状态，开启 `tcp_rfc1337=1` 可拒绝这种 RST；这是协议已知弱点，也说明「TIME_WAIT 一定能挡住旧报文」并不绝对。

### 5.4 TIME_WAIT 过多怎么办

先判断「多」是不是问题：

| 现象 | 是否真问题 | 判断依据 |
| --- | --- | --- |
| 服务端 TIME_WAIT 几万条 | 通常不是 | 每个四元组独立，主要占内存；`ss -s` 看总 socket 数和内存 |
| 客户端 TIME_WAIT 几万条，且连同一目标 | 可能是 | 临时端口耗尽，`connect` 报 `Cannot assign requested address` |
| TIME_WAIT 伴随大量 RST/重传 | 是 | 先查应用关闭方式和网络，而不是清 TIME_WAIT |

常见处置手段的真实语义：

| 手段 | 真实作用 | 适用场景 | 风险 / 误区 |
| --- | --- | --- | --- |
| 连接池 / 长连接 | 减少连接创建次数，从根上减少 TIME_WAIT | 所有高频短请求 | 需要保活、超时和对端配合 |
| `tcp_tw_reuse=1` | 允许**出站**连接复用 TIME_WAIT 四元组 | 客户端端口紧张 | 需要双方时间戳；默认值 2 只对 loopback 生效；不能解决服务端 TIME_WAIT |
| `tcp_max_tw_buckets` | 超过上限立即销毁 TIME_WAIT 并告警 | DoS 兜底 | 削弱 2MSL 保护，可能接受旧报文；不是常规调优项 |
| `SO_REUSEADDR` | 允许监听 socket 绑定处于 TIME_WAIT 的端口 | 服务重启 | 不解决出站端口耗尽；不能让两个活 listener 同时绑同一端口 |
| `SO_REUSEPORT` | 多个 listener 绑同一端口，内核分流 | 多进程/多线程 accept | 与 TIME_WAIT 无关 |
| `tcp_fin_timeout` | 只回收孤儿 FIN_WAIT_2 | 半关闭泄漏 | 不影响 TIME_WAIT；调小可能提前 abort |
| `tcp_tw_recycle` | 已在 Linux 4.12 移除 | 不存在 | 不要使用，NAT 下会随机丢包 |

**`tcp_tw_reuse` 的真实条件**（`net/ipv4/tcp_ipv4.c: tcp_twsk_unique()`）：

- 只用于**主动连接（出站）**，服务端 accepted 连接不会走这条路径；
- 要求 TIME_WAIT 里保存了时间戳（`tw_ts_recent_stamp` 非 0），即双方都启用了 timestamps；
- 默认 `tcp_tw_reuse=2`，只对 loopback 生效；要对公网生效必须显式设为 1；
- v6.12 用时间戳秒级比较，相当于至少 1 秒延迟；6.14+ 才引入 `tcp_tw_reuse_delay`（默认 1000 ms）显式控制，并检查新连接的 PAWS 时间戳更大；
- 复用时把新连接的 `write_seq` 设为 `tw_snd_nxt + 65535 + 2`，确保序号空间不与旧连接重叠；
- `FIN_WAIT_2` 子状态不会被复用（代码里 `reuse=0`）。

所以它只救客户端，且依赖时间戳，NAT 下要谨慎。

### 5.5 为什么不要推荐 `tcp_tw_recycle`

`tcp_tw_recycle` 曾在 Linux 2.4~4.11 存在，思路是「按目的主机缓存时间戳，快速回收 TIME_WAIT」。它在 NAT 下会出问题：

- 它假设同一个源 IP 的时间戳单调递增；
- NAT 后面有多台主机，各自时间戳基准不同，从同一公网 IP 看过来时间戳可能回退；
- PAWS 检查发现时间戳回退，直接丢包，表现为「同一个 NAT 出口下部分客户端随机连不上」。

此外，Linux 4.10 给时间戳加了随机偏移，`tcp_tw_recycle` 的假设进一步失效。该参数在 Linux 4.12 被移除（commit `4396e46187ca`），现在看到「开启 tcp_tw_recycle」的教程，直接跳过。

### 5.6 TIME_WAIT 什么时候可以接受

- 服务端每条连接约几百字节内存，十万条 TIME_WAIT 也只是几十 MB 量级；相比连接池和业务对象，通常不是瓶颈。
- TIME_WAIT 不阻塞同一本地端口接受新连接（服务端端口固定，四元组由客户端端口区分）。
- 真正要担心的是**客户端临时端口耗尽**和**内核 `tcp_max_tw_buckets` 溢出告警**，而不是 TIME_WAIT 的数字本身。

---

## 6. CLOSE_WAIT：应用侧的连接泄漏

### 6.1 含义

CLOSE_WAIT 表示：**内核已收到对端 FIN 并回了 ACK，但本地应用还没有调用 `close()`**。此时连接的另一半（本地→对端）仍然打开，应用还可以继续发数据；应用不 close，状态就一直存在。

CLOSE_WAIT 不是内核参数问题，调任何 sysctl 都不会让大量 CLOSE_WAIT 消失。

### 6.2 根因

| 根因 | 典型场景 |
| --- | --- |
| 代码漏 close | 异常分支、`return` 提前、`finally` 缺失、回调里忘记释放 |
| 连接池只借不还 | 从池里取连接后没 `close()`/`release()`，池以为还在用 |
| 线程/协程阻塞 | 业务线程卡在锁、DB、下游调用，拿不到机会 close |
| 读循环未处理 EOF | `read()` 返回 0 后没有退出并关闭，连接停在 CLOSE_WAIT |
| fd 泄漏 | 每次请求 new 一个 client，旧对象被 GC 前一直占着 fd |
| 线程池耗尽 | 所有 worker 都在等，accept 后的连接没人处理，最终连锁 |

一个典型链路：下游服务主动关闭空闲连接 → 本端内核回 ACK 进入 CLOSE_WAIT → 本端连接池认为连接还可用，继续借出 → 业务写失败才发现，但对象仍未 close → CLOSE_WAIT 越积越多，最终 fd 耗尽，`accept` 报 `Too many open files`。

### 6.3 排查步骤

```bash
# 1. 看数量与分布
ss -tan state close-wait | wc -l
ss -tanp state close-wait | awk '{print $5}' | sort | uniq -c | sort -nr | head

# 2. 找到进程和 fd
ss -tanp state close-wait
lsof -p <pid> | grep TCP

# 3. 看线程栈，找阻塞点
jstack <pid> > /tmp/jstack.txt
grep -A 20 'java.net.SocketInputStream' /tmp/jstack.txt

# 4. 检查连接池配置
# HikariCP: maximumPoolSize、leakDetectionThreshold、idleTimeout、maxLifetime
# HttpClient: connectionTimeToLive、evictIdleConnections、validateAfterInactivity
```

判断口径：

- CLOSE_WAIT 数量持续增长且不回落 → 应用泄漏，优先修代码/池配置；
- CLOSE_WAIT 短时间升高后回落 → 可能只是下游集中关闭空闲连接，应用正在处理；
- CLOSE_WAIT 伴随 fd 数量逼近 `ulimit -n` → 已经在事故边缘，先扩容 fd 并重启止血，再定位泄漏点。

### 6.4 TIME_WAIT 与 CLOSE_WAIT 的区别

| 维度 | TIME_WAIT | CLOSE_WAIT |
| --- | --- | --- |
| 谁进入 | 主动关闭方 | 被动关闭方 |
| 本质 | 内核定时器等待 2MSL/60s | 应用没有调用 close |
| 谁的责任 | 协议正常行为 | 应用代码/连接池 |
| 能否调参解决 | 部分可以（复用、池化） | 不能，必须改应用 |
| 数量大的后果 | 端口/内存压力 | fd 泄漏，最终无法 accept |
| 典型修复 | 长连接、`tcp_tw_reuse`、让对端先关 | 补 close、修池、加超时、查阻塞 |

一句话：**TIME_WAIT 多通常是「关得太快」，CLOSE_WAIT 多是「忘了关」。**

---

## 7. 异常与边界：RST、半开连接、NAT、TFO 与端口耗尽

### 7.1 RST 的触发场景

RST 是 TCP 的「立即终止」信号，不保证数据交付。常见触发点：

| 场景 | 触发方式 | 观测 |
| --- | --- | --- |
| 端口未监听 | SYN 到达无监听端口，内核回 RST+ACK | 客户端立即 `Connection refused` |
| 全连接队列满且 `tcp_abort_on_overflow=1` | 最终 ACK 无法创建子 socket | 客户端 `Connection reset by peer` |
| `SO_LINGER {1, 0}` 后 close | 丢弃发送缓冲，直接发 RST | 对端可能丢未读数据 |
| close 时接收缓冲还有未读数据 | 内核判断数据会丢，发 RST | 对端看到 reset，而不是正常 FIN |
| 进程崩溃/被 kill | 内核关闭 fd，按情况发 FIN 或 RST | 有未读数据时多为 RST |
| keepalive 或重传超时 | 内核 abort 连接 | 应用读到 `ETIMEDOUT`/`ECONNRESET` |
| 防火墙 reject | `-j REJECT --reject-with tcp-reset` | 主动拒绝，快速失败 |
| 中间设备 idle timeout | LB/NAT 清理状态后收到包 | 可能 RST，也可能静默丢 |
| 收到不合法 SYN（已建立连接） | RFC 5961 challenge ACK | 不是立即 RST，先质疑 |

**RST 与 FIN 的区别**：FIN 是「我没数据了，但连接还半开」；RST 是「立即销毁，别发了」。RST 会丢弃发送/接收缓冲，所以对端可能丢数据。需要保证数据交付时，不要用 `SO_LINGER 0` 强行 RST。

**端口未监听时的 RST 序号规则**（RFC 9293）：如果收到的段带 ACK，RST 的 seq 取 `SEG.ACK`；否则 seq=0，ack=`SEG.SEQ+SEG.LEN`。这就是为什么连一个关闭的端口，客户端会立刻收到可接受的 RST。

### 7.2 半开连接与 TCP keepalive

**半开连接**：一方已经崩溃、断电或 NAT 状态丢失，另一方仍认为连接 ESTABLISHED。此时写数据可能「成功」写入内核缓冲，但对端永远不会 ACK；直到重传超时或 keepalive 探测失败，才会报错。

Linux keepalive 默认参数：

| 参数 | 默认值 | 含义 |
| --- | --- | --- |
| `net.ipv4.tcp_keepalive_time` | 7200 s | 空闲多久后开始探测 |
| `net.ipv4.tcp_keepalive_intvl` | 75 s | 探测间隔 |
| `net.ipv4.tcp_keepalive_probes` | 9 | 失败多少次后判定断开 |

总检测时间约 `7200 + 75 × 9 = 7875 s`，约 2 小时 11 分钟。而且 keepalive 默认不开启，应用必须 `setsockopt(SO_KEEPALIVE, 1)`。

**为什么应用层还要心跳**：

1. 2 小时的检测太慢，业务无法接受；
2. keepalive 只能发现「对端协议栈不响应」，发现不了「进程活着但事件循环卡死/线程池耗尽」；
3. NAT、负载均衡的空闲超时通常只有几十秒到几分钟，2 小时的 keepalive 根本保不住映射；
4. keepalive 报文可能被中间设备丢弃或不被代理透传。

所以长连接协议普遍自带心跳：WebSocket Ping/Pong、gRPC HTTP/2 PING、数据库 `SELECT 1`、MQTT PINGREQ。心跳间隔要小于链路上最小的空闲超时（NAT、LB、防火墙），通常 30~60 秒。详见 [WebSocket、SSE 与实时通信](websocket-sse-and-realtime.md)。

### 7.3 NAT 与负载均衡超时导致的「假死」

NAT 设备/防火墙为每个连接维护映射表，空闲超时后删除。之后任一方向再发包：

- 包被丢弃，双方仍以为连接存在，表现为「连接假死」；
- 设备回 RST，应用读到 `Connection reset`；
- 新包被当成新连接，行为不可预期。

Linux netfilter 的 `nf_conntrack_tcp_timeout_established` 默认是 432000 秒（5 天），但家用路由器、云 NAT、负载均衡通常短得多，常见 300~1800 秒；云负载均衡的空闲超时常见 60 秒（如 ALB 默认）到 350 秒（如 NLB）。**应用心跳/keepalive 间隔必须小于链路最小空闲超时**，否则映射先被删，心跳发出去也没用。

排查特征：连接在固定空闲时间后批量失效；`ss` 看仍是 ESTABLISHED；抓包看到心跳发出后无响应或收到 RST。处置：缩短心跳、开启 TCP keepalive 并把时间调到小于 NAT 超时、让 LB 空闲超时大于应用心跳。

### 7.4 移动网络切换

手机从 Wi-Fi 切到 4G/5G，或 NAT 重新绑定，公网 IP 和端口会变，原 TCP 四元组失效。TCP 本身没有连接迁移能力：

- 原连接上的包会被新网络丢弃或收到 RST；
- 应用必须检测断线并重连；
- 重连要有指数退避和抖动，避免雪崩；
- 请求要幂等或可恢复，配合断点续传/事件 ID（SSE 的 `Last-Event-ID`）。

QUIC 用 Connection ID 支持连接迁移，MPTCP 用多路径同时传输，是这一问题的另外两种解法；TCP 上只能靠应用层重连。

### 7.5 TCP Fast Open：原理、现状与限制

**原理**（RFC 7413）：

1. 客户端首次连接时，在 SYN 中带一个空的 TFO 选项，请求 cookie；
2. 服务端在 SYN+ACK 中返回 cookie（由服务端密钥和客户端 IP 生成的校验值）；
3. 后续连接，客户端在 SYN 中携带 cookie 和首段数据；
4. 服务端验证 cookie 后，可以在握手完成前把数据交给应用，并在 SYN+ACK 中返回响应，省掉 1 个 RTT。

**Linux 部署现状（截至 2026 年）**：

- `net.ipv4.tcp_fastopen` 默认 `0x1`：客户端能力开启，但应用必须用 `sendto(MSG_FASTOPEN)` 或 `MSG_FASTOPEN` 标志，普通 `connect()` 不会自动带数据；
- 服务端能力（`0x2`）默认关闭，需要应用显式 `TCP_FASTOPEN` socket 选项，或 Nginx `listen ... fastopen=NNN`；
- 公网中间盒可能丢弃带数据的 SYN，导致首包重传或回退，增加尾延迟；内核的 blackhole 检测需显式开启（`tcp_fastopen_blackhole_timeout` 默认 0）；
- cookie 绑定客户端 IP，NAT 换出口、移动网络切换后失效；
- anycast/CDN 场景下，cookie 可能由不同节点签发，命中率低；
- TFO 只省 TCP 握手的 1 RTT，不省 TLS 握手；TLS 1.3 0-RTT 与 QUIC 0-RTT 解决的是另一层问题。

**结论**：TFO 是「有条件可用」的优化，不是默认收益；公网服务端开启前要确认客户端覆盖、中间盒行为和 cookie 命中率，多数 Web 业务用 HTTP/2 复用或 HTTP/3 收益更直接。

### 7.6 端口耗尽

客户端每条出站连接需要一个临时端口。Linux 默认范围：

```text
net.ipv4.ip_local_port_range = 32768 60999
```

可用端口数 `60999 - 32768 + 1 = 28232`。四元组中，源 IP、目的 IP、目的端口固定时，源端口决定唯一性；TIME_WAIT 会占用端口约 60 秒。

**症状**：

```bash
# 连接报错
connect: Cannot assign requested address

# 看 TIME_WAIT 数量与 socket 统计
ss -s
cat /proc/net/sockstat
```

**估算**（单个目的 IP:端口，短连接）：

```text
QPS_max ≈ 可用端口数 / (TIME_WAIT 时长 + 连接存活时长)
        ≈ 28232 / 60
        ≈ 470 次/秒
```

这是数量级估算，实际还受 CPU、accept 队列、后端处理能力限制。多个目的 IP 可以并行使用同一批源端口（四元组不同），所以 4 个后端 IP 理论上可到约 1880 次/秒。

**缓解**：

- 连接池/长连接，减少建连次数（最有效）；
- `tcp_tw_reuse=1` + 时间戳，允许出站复用，理论上把 60 秒等待降到约 1 秒；
- 增加客户端源 IP（多网卡、多 Pod）；
- 扩大 `ip_local_port_range`（注意避开保留端口）；
- 让服务端先关连接，客户端不进入 TIME_WAIT。

---

## 8. 工程实践：容量估算、连接池与观测

### 8.1 短连接 QPS 上限

| 场景 | 估算 | 说明 |
| --- | --- | --- |
| 单客户端 IP → 单后端 IP:端口 | 约 470 QPS | 28232 端口 / 60 秒 TIME_WAIT |
| 单客户端 IP → 4 个后端 IP | 约 1880 QPS | 四元组不同，可复用源端口 |
| 开启 `tcp_tw_reuse` | 理论上万级 | 受时间戳、复用延迟和内核锁限制 |
| 长连接 + 连接池 | 由并发和 RTT 决定 | 不再受 TIME_WAIT 端口数约束 |

注意：这里的 QPS 是「新建连接数/秒」，不是「请求数/秒」。长连接下请求 QPS 可以远高于此，受带宽、RTT、窗口和业务处理限制。

### 8.2 连接池参数

| 参数 | 作用 | 典型取值/原则 |
| --- | --- | --- |
| 最大连接数 | 限制并发 | 按 `并发 = QPS × 平均耗时` 估算，不要盲目调大 |
| 最小空闲 | 预热 | 低延迟场景保留少量热连接 |
| 空闲回收 | 释放长期不用的连接 | 小于 NAT/LB 空闲超时 |
| 最大生命周期 | 防止连接过老 | 小于对端 `wait_timeout`（MySQL 默认 8 小时） |
| 保活间隔 | 维持 NAT/LB 映射 | 30~60 秒，小于链路最小空闲超时 |
| 获取超时 | 防止线程无限等 | 几百毫秒到几秒，配合熔断 |
| 泄漏检测 | 发现借出未还 | HikariCP `leakDetectionThreshold` |

**Little's law**：并发连接数 ≈ QPS × 平均请求耗时。1000 QPS、20 ms 平均耗时，理论并发约 20；连接池设 50 已有余量。池过大不会提升吞吐，反而压垮数据库、增加上下文切换。

### 8.3 服务端 backlog 与容器

- 有效 backlog = `min(应用 backlog, somaxconn)`；应用调大但 `somaxconn` 没调，等于没调。
- `somaxconn` 是 per-netns 的；容器/Pod 有独立 netns，需单独确认。
- 全连接队列满时，新 SYN 和最终 ACK 两条路径都会丢弃报文，并同时增加 `ListenOverflows` 与 `ListenDrops`；前者是 accept queue 溢出专项指标，后者是所有监听丢弃的汇总。
- accept 循环要尽量简单：把业务处理丢给 worker，accept 线程只负责取连接；否则队列很快堆满。
- 多进程可用 `SO_REUSEPORT` 分散 accept 锁竞争。

### 8.4 观测指标与命令

| 指标 | 命令 | 说明 |
| --- | --- | --- |
| 全连接队列 | `ss -lnt` | `Recv-Q` 当前长度，`Send-Q` backlog |
| TIME_WAIT 数量 | `ss -tan state time-wait \| wc -l` | 结合本地/远端地址分组 |
| CLOSE_WAIT 数量 | `ss -tan state close-wait \| wc -l` | 持续增长即泄漏 |
| 监听溢出 | `nstat -az \| grep -E 'ListenOverflows\|ListenDrops'` | 累计值，看增量 |
| SYN 队列丢弃 | `nstat -az \| grep -E 'TCPReqQFullDrop\|TCPReqQFullDoCookies'` | 判断是否触发 cookie |
| 重传 | `nstat -az \| grep RetransSegs` | 结合 `ss -ti` 看单连接 RTT/重传 |
| 连接总数 | `ss -s`、`cat /proc/net/sockstat` | sockets、TCP、TIME_WAIT、orphan |
| 抓包 | `tcpdump -nn 'tcp port 443 and (tcp[tcpflags] & (tcp-syn\|tcp-fin\|tcp-rst) != 0)'` | 看握手/挥手/RST |

`nstat` 不带 `-a` 时输出的是「自上次运行以来的增量」，适合周期性采集；带 `-a` 是绝对值。`netstat -s` 也能看到同名字段（`TcpExtListenOverflows`、`TcpRetransSegs` 等），但输出是全量快照，压测时更适合用 `nstat` 反复取增量。计数器只增不减，要看速率与拐点。

### 8.5 调参顺序

1. **先测量**：`ListenOverflows`、`ListenDrops`、`RetransSegs`、TIME_WAIT/CLOSE_WAIT 数量、`ss -ti` 的 RTT。
2. **先修应用**：accept 循环、close 缺失、连接池泄漏、阻塞调用。
3. **再调队列**：应用 backlog 与 `somaxconn` 一起调，确认容器 netns 的值。
4. **最后调端口/复用**：客户端端口紧张才考虑 `tcp_tw_reuse`，并确认时间戳开启。
5. **不要碰**：`tcp_tw_recycle`（已移除）、盲目调小 `tcp_fin_timeout`、长期 `tcp_syncookies=2`。
6. **压测验证**：看 p99 延迟、错误率、重传率，而不是只看 QPS。

---

## 9. 高频追问集

### Q1：描述三次握手，并解释为什么不是两次或四次

**期望答案**：客户端发 SYN（seq=x）进入 SYN_SENT；服务端回 SYN+ACK（seq=y，ack=x+1）进入 SYN_RCVD；客户端回 ACK（ack=y+1）进入 ESTABLISHED，服务端收到后也进入 ESTABLISHED。两次不够，因为服务端发完 SYN+ACK 后不知道客户端是否收到，也无法确认自己的 ISN 被认可，旧 SYN 还可能建立半开连接；四次多余，因为 ACK 和 SYN 可以合并在一个报文里。三次是「双方都确认对方收发能力 + 排除旧连接」的最小值。

### Q2：三次握手可以携带数据吗

**期望答案**：第三个 ACK 可以带数据，客户端此时已 ESTABLISHED；第一个 SYN 在标准里不被可靠处理，通用栈通常忽略，TFO 通过 cookie 才让 SYN 带数据可用；SYN+ACK 一般不带数据。不要笼统回答「不能带」。

### Q3：ISN 为什么随机？固定从 0 开始会怎样

**期望答案**：ISN 由「时钟 + 带密钥的 PRF」生成，防止旧连接的延迟报文落入新连接窗口，也让 off-path 攻击者无法猜序号伪造 RST/注入。固定或可预测会导致连接串扰、盲复位、数据注入，SYN cookie 也会失效。Linux 用 siphash(四元组, 每 boot 密钥) + 64 ns 时钟实现。

### Q4：SYN flood 怎么防？SYN cookie 的代价是什么

**期望答案**：SYN flood 用伪造源 IP 占满半连接队列。防护包括 SYN cookie（队列满时无状态校验）、调大 backlog/somaxconn、缩短 SYN+ACK 重传、负载均衡 SYN proxy、入口限速/清洗。cookie 代价是不保存 request_sock，选项协商能力下降（无时间戳时丢窗口扩大/SACK，MSS 被压缩），TFO 不可用，属于兜底而不是常规手段。

### Q5：accept 队列满了会怎样？`tcp_abort_on_overflow` 要不要开

**期望答案**：全连接队列满时，新 SYN 直接被丢（ListenDrops）；已握手的最终 ACK 默认也被丢（ListenOverflows），客户端重试，队列腾出后仍可能建立。开 `tcp_abort_on_overflow=1` 会回 RST，客户端快速失败，但会杀掉本可恢复的连接。只有在应用确实 accept 不过来且希望快速失败时才开，根因通常是 accept 循环或业务阻塞。

### Q6：为什么四次挥手？什么时候只有三次

**期望答案**：TCP 全双工，A 的 FIN 只关闭 A→B 方向，B 可能还有数据要发，所以 B 的 ACK 和 FIN 不能合并，逻辑上是四次。如果 B 收到 FIN 时也没有数据要发并立即 close，ACK 可以搭在 FIN 上，线路上就是三个包。半关闭 `shutdown(SHUT_WR)` 是典型场景。

### Q7：TIME_WAIT 为什么等 2MSL？为什么是主动关闭方

**期望答案**：两个目的：最后 ACK 丢了可以重传；让旧连接的重复报文在网络中消亡，避免污染同四元组的新连接。主动关闭方发最后一个 ACK，只有它需要保留重传能力，所以由它等待。RFC 的 MSL 是 2 分钟，2MSL 是 4 分钟；Linux 实现固定 60 秒。

### Q8：TIME_WAIT 太多怎么办？`tcp_tw_reuse` 能用在服务端吗

**期望答案**：先判断是服务端还是客户端。服务端 TIME_WAIT 多通常正常，主要占内存；客户端多且连同一目标才可能导致端口耗尽。手段：连接池/长连接、`tcp_tw_reuse=1`（仅出站、需时间戳、默认只 loopback）、扩大端口范围、让服务端先关。`tcp_tw_reuse` 不能用于服务端 accepted 连接。不要用已移除的 `tcp_tw_recycle`，也不要靠调小 `tcp_fin_timeout`。

### Q9：服务端大量 CLOSE_WAIT 说明什么？怎么排查

**期望答案**：说明对端已发 FIN，本端内核回了 ACK，但应用没有 close。根因是连接泄漏、连接池借出未还、线程阻塞、读循环没处理 EOF、fd 泄漏。排查 `ss -tanp state close-wait` 找 pid、`lsof` 看 fd、`jstack` 看阻塞栈、检查池的 `leakDetectionThreshold` 和 `maxLifetime`。调内核参数无效，必须改应用。

### Q10：keepalive 默认 2 小时，为什么还要应用心跳

**期望答案**：keepalive 默认 7200 秒才开始探测，再加 9×75 秒才判定，约 2 小时 11 分；它默认不开启，只能发现协议栈不响应，发现不了进程卡死，也保不住 NAT/LB 几十秒到几分钟的空闲映射。应用心跳可以自定义间隔（通常 30~60 秒）、检测业务健康、维持中间设备映射。

### Q11：服务端大量 TIME_WAIT 是故障吗

**期望答案**：通常不是。服务端端口固定，TIME_WAIT 由客户端四元组区分，不阻塞新连接；每条约几百字节内存。真正的问题是客户端端口耗尽、`tcp_max_tw_buckets` 溢出告警，或 TIME_WAIT 伴随 RST/重传。先看 `ss -s` 和业务错误，不要看到数字大就改内核参数。

### Q12：如何估算短连接 QPS 上限

**期望答案**：默认端口范围 32768~60999 共 28232 个；单目的 IP:端口、TIME_WAIT 60 秒时，约 `28232/60 ≈ 470` 新建连接/秒。多个后端 IP 可成倍增加；开 `tcp_tw_reuse` 可提高但依赖时间戳；最有效的是连接池/长连接。还要结合 CPU、accept 队列和后端处理能力。

---

## 10. 参考资料

- RFC 9293, Transmission Control Protocol (STD 7), 2022-08：https://www.rfc-editor.org/rfc/rfc9293.html
- RFC 793, Transmission Control Protocol, 1981（历史版本）：https://www.rfc-editor.org/rfc/rfc793.html
- RFC 6528, Defending against Sequence Number Attacks：https://www.rfc-editor.org/rfc/rfc6528.html
- RFC 5961, Improving TCP's Robustness to Blind In-Window Attacks：https://www.rfc-editor.org/rfc/rfc5961.html
- RFC 7323, TCP Extensions for High Performance（窗口扩大、时间戳）：https://www.rfc-editor.org/rfc/rfc7323.html
- RFC 2018, TCP Selective Acknowledgment Options：https://www.rfc-editor.org/rfc/rfc2018.html
- RFC 7413, TCP Fast Open：https://www.rfc-editor.org/rfc/rfc7413.html
- RFC 6298, Computing TCP's Retransmission Timer：https://www.rfc-editor.org/rfc/rfc6298.html
- RFC 6191, Reducing the TIME-WAIT State Using TCP Timestamps：https://www.rfc-editor.org/rfc/rfc6191.html
- Linux 内核网络参数文档：https://docs.kernel.org/networking/ip-sysctl.html
- Linux 源码（v6.12）：
  - `net/ipv4/tcp_input.c`：`tcp_conn_request()`、`tcp_syn_flood_action()`、SYN 队列判断
  - `net/ipv4/tcp_minisocks.c`：`tcp_check_req()`、`tcp_timewait_state_process()`
  - `net/ipv4/tcp_timer.c`：SYN/FIN/TIME_WAIT 定时器
  - `net/ipv4/tcp_ipv4.c`：`tcp_twsk_unique()`、`tcp_set_hashinfo()`
  - `net/core/secure_seq.c`：ISN 生成
  - `include/net/tcp.h`：`TCP_TIMEWAIT_LEN`
  - `include/net/inet_connection_sock.h`：`inet_csk_reqsk_queue_is_full()`
- `man 7 tcp`、`man 8 ss`、`man 8 tcpdump`
- W. Richard Stevens, TCP/IP Illustrated, Volume 1

---

## 附：一页速记

- **四个承诺**：面向连接、可靠、有序字节流、全双工；代价分别是握手 RTT、只保证最终送达、无消息边界、关闭要两次。
- **握手三步**：SYN(x) → SYN+ACK(y, x+1) → ACK(y+1)；SYN 占 1 个序号，纯 ACK 不占。
- **为什么三次**：双方都确认对方收发能力 + 排除旧 SYN；两次无法确认客户端收到 SYN+ACK；四次可把 SYN 和 ACK 合并。
- **ISN**：时钟 + 带密钥 PRF，防旧报文串扰和盲注入；Linux 用 siphash + 64 ns 时钟。
- **SYN 重传**：`tcp_syn_retries=6`，约 131 秒放弃；`tcp_synack_retries=5`，约 63 秒。
- **两条队列**：SYN queue（SYN_RCVD）和 accept queue（ESTABLISHED 待 accept）；有效 backlog = min(应用 backlog, somaxconn)。
- **队列溢出**：SYN 队列满 → cookie 或丢 SYN；accept 队列满 → 默认丢 ACK，`tcp_abort_on_overflow=1` 才回 RST。
- **挥手四步**：FIN → ACK → FIN → ACK；无数据时 ACK+FIN 可合并成三个包。
- **TIME_WAIT**：主动关闭方等 2MSL；RFC 是 4 分钟，Linux 固定 60 秒；目的是重传最后 ACK + 让旧报文消亡。
- **TIME_WAIT 处置**：长连接/池化优先；`tcp_tw_reuse` 只管出站且需时间戳；`tcp_fin_timeout` 不影响 TIME_WAIT；`tcp_tw_recycle` 已移除。
- **CLOSE_WAIT**：应用没 close；调内核无用，查 `ss -tanp state close-wait`、jstack、连接池。
- **RST**：端口未监听、队列满且 abort、`SO_LINGER 0`、带未读数据 close、超时 abort、防火墙 reject。
- **keepalive**：7200 s + 9×75 s，约 2 小时 11 分；保 NAT/LB 映射要靠应用心跳，间隔小于链路最小空闲超时。
- **端口估算**：28232 个端口 / 60 秒 ≈ 470 新建连接/秒（单目的 IP:端口）。
- **一句话**：握手解决「序号同步」，挥手解决「两个方向分别关闭」，状态机解决「所有异常路径」，队列和定时器决定「高并发下的真实上限」。

# TCP 可靠传输与流量控制：序号、重传与滑动窗口

> 一句话概括：TCP 的「可靠」不是魔法，而是序号、确认、重传、校验和、去重排序这五件事的组合；「流量控制」只是其中一块——用接收窗口告诉发送方「我还能收多少」，它和判断网络能塞多少的拥塞控制是两套独立约束。

预计阅读时间：大约 60 分钟

所属主题：[计算机网络常见面试题总结](summary.md)

本文以 RFC 9293（TCP 现行标准，取代 RFC 793）、RFC 2018（SACK）、RFC 7323（窗口扩大与时间戳）、RFC 6298（RTO 计算）、RFC 5682（F-RTO）、RFC 8985（RACK）与 Linux 6.x 内核为基线，2026 年 11 月核对。内核默认值会随版本、发行版和内存规模变化，文中数值请以 `sysctl net.ipv4.tcp_rmem` 等实际输出为准。

---

## 0. 阅读路线

| 读者 | 建议章节 | 关注点 |
| --- | --- | --- |
| 初级 | 1、2.1~2.2、4.1~4.3、9 | 能说清「TCP 为什么可靠」「滑动窗口是什么」 |
| 中级 | 2.3~2.5、3、4.4~4.6、6 | 掌握 SACK、RTO 计算、零窗口、粘包解法 |
| 高级 | 3.4~3.6、4.5~4.6、7 | 理解 RACK/TLP/F-RTO、重传排查与长肥管道 |
| 选型/架构 | 4.6、5、7.5~7.6、8 | 缓冲区与 Nagle 的取舍、协议帧设计、压测定位 |

目录：

1. 可靠性从哪来：五个机制与它的边界
2. 序号与确认：字节流、累计 ACK 与 SACK
3. 超时重传：RTT 测量、RTO 与快速重传
4. 滑动窗口与流量控制
5. 流量控制与拥塞控制的分工
6. 粘包与拆包：字节流的消息边界
7. 边界与故障：重传、乱序与选项被丢
8. 工程实践：keep-alive、RPC 与压测
9. 高频追问集
10. 参考资料
11. 附：一页速记

---

## 1. 可靠性从哪来

### 1.1 结论：五件事，一个都不能少

TCP 把应用写入的字节当成一条连续的流，用下面五个机制把它变成「按序、不丢、不重复」的字节流：

| 机制 | 解决什么问题 | 关键手段 | 失效时会怎样 |
| --- | --- | --- | --- |
| 序号 | 标识每个字节的位置，检测丢失与乱序 | 32 位 Sequence Number，SYN/FIN 各占 1 个序号 | 无法判断空洞，无法重组 |
| 确认 | 告诉发送方「我已经收到哪里」 | 32 位 Acknowledgment Number（累计确认）+ SACK 选项 | 发送方只能靠超时猜 |
| 重传 | 把丢失的数据补上 | RTO 超时重传、快速重传、RACK/TLP | 数据永久丢失，连接最终报错 |
| 校验和 | 发现传输中的比特错误 | 16 位反码求和，覆盖伪首部 + 首部 + 数据 | 坏包被当成好包交付 |
| 去重与排序 | 处理重复段和乱序段 | 接收队列按序号插入，重复段丢弃并再次 ACK | 应用读到重复或乱序数据 |

这五件事里，**序号是地基**：没有序号，确认无法表达「收到哪里」，重传无法表达「补哪一段」，去重排序也无从谈起。

### 1.2 一次发送的完整链路

一次发送可以概括为：

```mermaid
flowchart LR
    A[应用写入字节流] --> B[分段并编号]
    B --> C[校验和与窗口检查]
    C --> D[网络传输]
    D --> E[接收端校验与排序]
    E --> F[累计 ACK 或 SACK]
    F --> G{是否判定丢失}
    G -->|是| B
    G -->|否| H[推进发送窗口]
```

这里的关键是「校验和与窗口检查」：可靠传输和流量控制不是两个独立模块，发送方每次决定「能不能发、能发多少」时，都要同时看序号空间、接收窗口和拥塞窗口。

### 1.3 「可靠」的边界

这是本节最容易被忽略、也最能体现深度的地方。TCP 的可靠有明确范围：

| TCP 保证 | TCP 不保证 |
| --- | --- |
| 连接存续期内，字节流按序、不丢、不重复地送到对端**内核接收缓冲区** | 应用层消息边界（粘包/拆包） |
| 数据被对端确认前会一直重传，直到超时放弃并报错 | 对端应用一定读到、一定处理成功 |
| 校验和能发现大多数传输错误 | 强完整性：16 位校验和可能漏检，也不防篡改 |
| 连接异常（RST、超时）会以错误形式通知应用 | 业务只执行一次：ACK 丢失导致的重传由内核去重，但连接断开后的业务重试可能重复提交 |
| 乱序、重复段会被内核整理 | 低延迟、高吞吐（那是拥塞控制和工程调优的事） |

两点必须讲透：**ACK 是内核发的，不是应用发的**——数据进入接收缓冲区内核就可以 ACK，此时应用可能还没 `read()`，进程若随后崩溃，发送方以为送达了，业务其实没处理；**TCP 去重只覆盖同一连接内的字节**——超时重传由接收端按序号去重，但连接被 RST、上游重新发起请求时，新连接里的相同业务请求不会被 TCP 识别，**业务幂等要靠应用层唯一键或去重表**。

所以面试里「TCP 如何保证可靠」的标准答法应该是：**序号 + 累计确认 + 超时/快速重传 + 校验和 + 接收端去重排序，保证的是字节流层面的可靠；消息边界和业务幂等是应用层责任。**

---

## 2. 序号与确认

### 2.1 字节流编号与初始序号

TCP 不给「报文」编号，而是给**每个字节**编号。握手阶段的序号交换与状态迁移见 [TCP 三次握手与状态机](tcp-handshake-and-state-machine.md)。假设应用写入 1000 字节，SYN 的初始序号是 1000：

```text
SYN        seq=1000                    （SYN 占 1 个序号，不携带数据）
数据段      seq=1001, len=1000          （覆盖字节 1001..2000）
下一段      seq=2001, len=1000          （覆盖字节 2001..3000）
对端 ACK    ack=3001                    （表示 3000 及之前全部收到，期待 3001）
```

几个容易答错的点：

- **初始序号（ISN）不是 0，也不是随手随机。** RFC 6528 要求 ISN 与四元组、时钟和一个密钥相关，防止旧连接的迟到报文被新连接误收；Linux 在 `secure_tcp_seq()` 里用带密钥的哈希生成。
- **SYN 和 FIN 各消耗一个序号**，这样它们的重传也能被确认机制覆盖；序号 32 位、约 4 GiB 后回绕，靠窗口约束避免相同序号的段同时在途，更老的重复段由时间戳的 PAWS 挡掉。
- **序号按字节而不是按段**，所以重传可以换一种切分方式，接收端仍能重组。这也是「TCP 没有消息边界」的根源之一。

### 2.2 累计确认及其效率问题

ACK 字段的含义是：**该序号之前的所有字节都已收到，期待这个序号开始的数据**。这叫累计确认。

| 事件 | 接收方发出的 ACK | 含义 |
| --- | --- | --- |
| 收到 1001..2000 | ack=2001 | 2000 及之前都到了 |
| 收到 3001..4000（2001..3000 丢失） | ack=2001 | 仍然只期待 2001，后面的数据先放进乱序队列 |
| 又收到 4001..5000 | ack=2001（重复 ACK） | 空洞还在，只能重复告诉发送方 |

问题很明显：**一个空洞会让后面所有已到达的数据都无法被确认**。发送方只知道「2001 开始没收到」，却不知道 3001..5000 其实已经在接收端。没有额外信息时，它只有两条路：

1. 等 RTO 超时，重传 2001 开始的所有数据（可能大量重复）；
2. 靠重复 ACK 触发快速重传，但仍然要猜哪些段该重传。

这就是 SACK 要解决的问题。

### 2.3 SACK：把「收到了哪些块」说清楚

RFC 2018 定义了 SACK（Selective Acknowledgment）选项：接收方在 ACK 里附带若干**已收到但不连续**的字节块。块格式如下：

| 字段 | 长度 | 说明 |
| --- | --- | --- |
| Kind = 5 | 1 B | SACK 选项类型 |
| Length | 1 B | `8 * n + 2`，n 为块数 |
| Left Edge 1 | 4 B | 第 1 个块的起始序号（包含） |
| Right Edge 1 | 4 B | 第 1 个块的结束序号（不包含） |
| Left Edge 2 | 4 B | 第 2 个块…… |
| Right Edge 2 | 4 B | …… |

每个块用「左边界 + 右边界」两个 32 位整数表示，**左边界包含、右边界不包含**；块与块之间不连续，块内部连续。选项总空间只有 40 字节，所以：

- 不带其他选项时：`(40 - 2) / 8 = 4` 个块；
- 带时间戳选项（Kind 8，10 字节，外加 2 字节 NOP 对齐）时：只剩 28 字节，`(28 - 2) / 8 = 3` 个块。

RFC 2018 原文也明确写了这一点：时间戳占 10 字节加 2 字节填充后，SACK 最多只能带 3 个块。所以「SACK 一次能报几个块」的正确答案是 **最多 4 个，常见 3 个**，不是无限。

接收方的行为：收到乱序段时插入乱序队列、合并相邻块，在 ACK 中带上 SACK；第一个 SACK 块**必须**是触发本次 ACK 的段所在的块（RFC 2018 规定，除非该段推进了累计 ACK），方便发送方快速定位；空洞填上后累计 ACK 前进，SACK 块相应收缩。

发送方维护「发送记分板」：哪些段已 ACK、哪些被 SACK、哪些疑似丢失，因此只需重传空洞，而不是空洞之后的全部数据。Linux 里对应 `tcp_sacktag_write_queue()`、`tp->sacked_out`、`tp->lost_out` 等状态。

**D-SACK（RFC 2883）** 是 SACK 的巧妙复用：接收方收到重复段时，把该重复块的左边界放在累计 ACK 之下作为第一个 SACK 块；发送方看到「SACK 块在 ACK 之下」，就知道自己做了**不必要的重传**。用途包括判断伪超时、检测路径包复制、估算乱序程度，以及配合 PLPMTUD 判断探测包是否被中间设备丢弃。

### 2.4 窗口字段在报文里的位置

TCP 首部固定 20 字节，选项最多 40 字节。和可靠传输、流量控制直接相关的字段：

| 偏移 | 字段 | 长度 | 作用 |
| --- | --- | --- | --- |
| 4~7 | 序号 Sequence Number | 4 B | 本报文第一个字节的编号 |
| 8~11 | 确认号 Acknowledgment Number | 4 B | 期待的下一个字节 |
| 13 | 标志位 | 1 B | CWR/ECE/URG/ACK/PSH/RST/SYN/FIN |
| 14~15 | 窗口 Window | 2 B | **接收窗口 rwnd，未缩放** |
| 16~17 | 校验和 | 2 B | 伪首部 + 首部 + 数据 |
| 20~59 | 选项 | 0~40 B | MSS、SACK、时间戳、窗口扩大 |

窗口字段只有 16 位，最大 65535 字节。它在 SYN 中**不缩放**，窗口扩大选项只携带移位数；真正生效的窗口 = 窗口字段 << 移位值。这一点在第 4.5 节展开。

### 2.5 抓包时怎么看序号

抓包工具默认显示**相对序号**，把每个方向的第一个数据字节显示为 1，方便人读：

```text
# Linux，tcpdump 默认相对序号；数值随连接变化
IP 10.0.0.5.54322 > 10.0.0.9.8080: Flags [P.], seq 1:12, ack 1,
  win 502, options [nop,nop,TS val 123456 ecr 654321], length 11
```

读法：`seq 1:12` 表示携带序号 1 到 11 的 11 个字节，与 `length 11` 对得上；`ack 1` 表示对端还没发数据。想看真实序号用 `tcpdump -S`；Wireshark 的「Relative sequence numbers」默认开启，可在 Preferences → Protocols → TCP 关闭。**判断重传**看同一方向相同 `seq` 范围是否再次出现（Wireshark 会标记 `Retransmission`/`Fast retransmission`/`Spurious retransmission`）；**判断重复 ACK**看连续多个报文 `ack` 相同且不带新数据；**判断零窗口**看 `win 0` 及随后的 1 字节探测。

一个常被忽略的坑：开启了校验和卸载（checksum offload）的网卡上，发送端抓到的包校验和经常显示 `incorrect`，因为校验和是网卡补的。看到「大量 bad checksum」先别慌，用 `ethtool -K eth0 tx off` 关掉卸载再抓，或者只在接收端抓。

---

## 3. 超时重传

### 3.1 RTT 测量：Karn 算法与时间戳

发送方需要估计「一个段发出去多久能收到 ACK」，这个时间就是 RTT。最朴素的采样是「发送时刻到 ACK 到达时刻」，但有一个致命歧义：

> 段超时重传后收到 ACK，这个 ACK 到底确认的是第一次发送还是重传？

**Karn 算法**的处理很干脆：重传过的段不采样；同时每重传一次就把 RTO 翻倍（指数退避），避免在拥塞时反复加码。

代价是：丢包多的路径上 RTT 样本变少，RTO 估计变迟钝。**时间戳选项（RFC 7323）** 解决了这个问题：每个段带 `TSval`（发送方时钟），接收方在 ACK 里回显 `TSecr`，发送方用「当前时刻 - TSecr」算出 RTT，即使段被重传过也能区分是哪个副本被确认。时间戳还顺带提供 PAWS（防止序号回绕后的旧包）和更精细的 RTT 采样。

Linux 默认开启时间戳（`net.ipv4.tcp_timestamps=1`），并为每个连接加随机偏移，避免泄露主机 uptime。

### 3.2 RTO 公式与手算示例

RFC 6298 的算法：

```text
第一个样本 R：
    SRTT   = R
    RTTVAR = R / 2
    RTO    = SRTT + max(G, K * RTTVAR)

后续样本 R'：
    RTTVAR = (1 - beta) * RTTVAR + beta * |SRTT - R'|
    SRTT   = (1 - alpha) * SRTT + alpha * R'
    RTO    = SRTT + max(G, K * RTTVAR)

其中 alpha = 1/8，beta = 1/4，K = 4，G 是时钟粒度
```

取 G = 1 ms，连续 5 个 RTT 样本 `100, 120, 110, 130, 90` ms，逐步计算（数值由 Node 20.11.1 脚本实算）：

| 样本 R' | SRTT | RTTVAR | 公式 RTO | RFC 6298 取值（下限 1 s） | Linux 取值（下限 200 ms） |
| --- | --- | --- | --- | --- | --- |
| 100 | 100.000 | 50.000 | 300.000 ms | 1000 ms | 300.0 ms |
| 120 | 102.500 | 42.500 | 272.500 ms | 1000 ms | 272.5 ms |
| 110 | 103.438 | 33.750 | 238.438 ms | 1000 ms | 238.4 ms |
| 130 | 106.758 | 31.953 | 234.570 ms | 1000 ms | 234.6 ms |
| 90 | 104.663 | 28.154 | 217.280 ms | 1000 ms | 217.3 ms |

这张表顺带解释了一个常见疑问：**RFC 6298 建议 RTO 不小于 1 秒，为什么 Linux 实际能到 200 ms？** Linux 6.x 实际生效的是 `net.ipv4.tcp_rto_min_us`（默认 200000 μs，即 200 ms；`TCP_RTO_MIN=HZ/5` 只是按 jiffies 折算的初始化兜底），为的是低延迟网络更快恢复；代价是 RTT 抖动大的路径更容易误判超时。要更保守可按路由设置 `rto_min`，其优先级高于 sysctl。

Linux 的关键常量与默认值（6.x）：

| 常量 | 值 | 含义 |
| --- | --- | --- |
| `TCP_TIMEOUT_INIT` | 1 s | 建立连接时的初始 RTO，符合 RFC 6298 |
| `TCP_RTO_MIN` | 200 ms（`HZ/5`） | 测量后的 RTO 下限，实际由 `tcp_rto_min_us` 生效 |
| `TCP_RTO_MAX` | 120 s | 指数退避上限 |
| `TCP_RETR2` | 15 | 已建立连接的最大重传次数 |
| `TCP_DELACK_MIN` | 40 ms（`HZ/25`） | 延迟 ACK 的最小等待 |
| `TCP_DELACK_MAX` | 200 ms（`HZ/5`） | 延迟 ACK 的最大等待 |

注意 `TCP_RTO_MAX = 120 s` 并不违反 RFC 6298：RFC 只要求上限「至少 60 秒」，Linux 选了 120 秒。

### 3.3 指数退避与连接放弃

每次 RTO 超时，RTO 翻倍，直到 120 秒封顶：

```text
200ms -> 400ms -> 800ms -> 1.6s -> 3.2s -> 6.4s -> 12.8s -> 25.6s -> 51.2s -> 102.4s -> 120s -> 120s ...
```

已建立连接由 `net.ipv4.tcp_retries2` 控制重传次数，默认 15。内核文档给出的理论超时是 **924.6 秒**（约 15 分 25 秒），实际在首个超过该值的 RTO 处放弃。

默认值常太长，工程上常用 `TCP_USER_TIMEOUT`（RFC 5482）按连接覆盖：

```c
int user_timeout = 10000; /* 10s，单位毫秒 */
setsockopt(fd, IPPROTO_TCP, TCP_USER_TIMEOUT, &user_timeout, sizeof(user_timeout));
```

Java 未直接暴露该选项，Netty 可用 `EpollChannelOption.TCP_USER_TIMEOUT`；更常见的是请求级超时 + 连接池剔除。

握手阶段：`tcp_syn_retries=6`，最后一次重传约 67 秒、最终放弃约 131 秒（`tcp_syn_linear_timeouts=4` 的线性退避只作用于主动 SYN）；`tcp_synack_retries=5`，最后一次约 31 秒、最终放弃约 63 秒。

### 3.4 快速重传：不等超时

只靠 RTO 太慢。如果接收方连续收到乱序段，它会重复发送同一个 ACK；发送方收到 **3 个重复 ACK**（dup ACK）就认为对应段丢失，立即重传，不必等 RTO。这就是 RFC 5681 的快速重传。

为什么是 3 而不是 1？因为网络会乱序：1~2 个 dup ACK 可能只是后发先至，过早重传会浪费带宽、加剧拥塞。3 是经验上在「乱序容忍」和「恢复速度」之间的折中。

一个必须讲清的细节：**3 个 dup ACK 需要至少 3 个后续段到达**。如果窗口里只剩 2 个段，丢一个只会产生 2 个 dup ACK，快速重传不会触发，仍然要等 RTO。这也是小窗口连接对丢包更敏感的原因之一。

有了 SACK 之后，发送方不再只数 dup ACK：它知道哪些块已到达、空洞在哪，可以只重传空洞；配合 RACK，还可以按「发送时间」而不是「dup ACK 个数」判断丢失。所以现代 Linux 上「3 个 dup ACK」更像一个兼容性兜底，而不是唯一触发条件。

### 3.5 RACK 与 TLP：Linux 的现代重传机制

**RACK（RFC 8985，Linux 4.4+）** 的核心思想是「按时间判丢」：每个段记录发送时间；如果某个段比一个**已经被 ACK、发送时间更晚的段**还早发出，却迟迟未确认，且等待超过「最小 RTT + 乱序窗口」，就判定丢失。乱序窗口默认 `min_rtt / 4`，可自适应；Linux 通过 `net.ipv4.tcp_recovery` 位图控制（bit 0 开启 RACK 且默认开启，bit 1 固定乱序窗口）。好处是不用凑够 3 个 dup ACK，尾包丢失也能快速发现，对乱序更鲁棒；Linux 文档明确说 RACK 会「subsume 并禁用 SACK 连接的 RFC 6675 恢复」。

**TLP（Tail Loss Probe）** 解决另一个盲区：**发送窗口末尾的段丢了，后面没有数据，也就没有 dup ACK**，只能等 RTO。TLP 在「没有新 ACK、也没有 dup ACK」时，于 PTO（约 2×SRTT 量级，并考虑延迟 ACK）后主动发 1~2 个探测包，触发对端的 ACK，从而把「尾丢包」转成快速恢复，避免昂贵的 RTO。Linux 由 `net.ipv4.tcp_early_retrans`（默认 3）开启，且依赖 RACK。

三者的分工可以这样记：

| 机制 | 触发条件 | 解决什么 | 代价 |
| --- | --- | --- | --- |
| 快速重传 | 3 个 dup ACK | 中间段丢失 | 需要足够后续段，乱序时可能误判 |
| RACK | 时间 + 发送顺序 | 中间段、重传段、尾段丢失 | 依赖时间戳/发送时间记录，乱序窗口调参 |
| TLP | 无 ACK 的尾段，PTO 到期 | 尾丢包 | 多发 1~2 个探测包 |
| RTO | 所有上述都失效 | 兜底 | 慢，且会触发拥塞窗口收缩 |

### 3.6 伪超时与 F-RTO

**伪超时（spurious RTO）** 指：RTO 到期重传了，但原数据其实早已到达，只是 ACK 在路上延迟了。后果是双重的——多传了一份数据，还把拥塞窗口打回起点，吞吐骤降。

**F-RTO（RFC 5682）** 是发送端自行识别伪超时的方法：RTO 后先重传 `SND.UNA`，再观察后续 ACK。如果 ACK 确认了「超时前发出、但从未重传过」的新数据，说明网络没有真的丢那么多，超时是伪的，此时撤销拥塞控制的状态回退（undo）并恢复窗口；如果 ACK 只确认了重传的那一段，说明丢失是真的，按正常恢复走。

Linux 实现的是 SACK 增强版 F-RTO（`tcp_input.c` 中的 `tp->frto` 分支），由 `net.ipv4.tcp_frto` 控制，默认开启；路径 MTU 探测期间会临时关闭，避免干扰。D-SACK 则提供了另一种事后判断：接收方明确告诉你「这段我早收到了」。

---

## 4. 滑动窗口与流量控制

### 4.1 发送窗口由三个约束共同决定

发送方能发多少，不是单一变量：

```text
可发送上限 = min(cwnd, rwnd)
还能新发多少 = min(cwnd, rwnd) - (SND.NXT - SND.UNA)
```

| 约束 | 来源 | 单位 | 谁在调整 |
| --- | --- | --- | --- |
| `rwnd` 接收窗口 | 接收方在 ACK 的 Window 字段通告 | 字节 | 接收方根据缓冲区剩余空间调整 |
| `cwnd` 拥塞窗口 | 发送方拥塞控制算法维护 | 字节（按 MSS 增长） | 丢包/ACK 驱动的 AIMD、CUBIC、BBR 等 |
| 应用可写数据 | 发送缓冲区里待发字节 | 字节 | 应用 `write()` 速度 |

所以「滑动窗口」严格说是**接收窗口驱动的流量控制**；面试里说「发送窗口 = min(拥塞窗口, 接收窗口)」才是完整答案。拥塞控制见 [TCP 拥塞控制](tcp-congestion-control.md)，本文只展开 rwnd 这一侧。

### 4.2 窗口如何滑动

发送端为每个连接维护三个指针：

```text
              SND.UNA            SND.NXT        SND.UNA + rwnd
                 |                  |                 |
                 v                  v                 v
   +-------------+------------------+-----------------+----------------+
   |   已确认     |   已发送未确认    |   可发送未发送   |  窗口外不可发送  |
   +-------------+------------------+-----------------+----------------+
```

- `SND.UNA`：最早一个未被确认的字节；
- `SND.NXT`：下一个要发送的字节；
- `SND.UNA + rwnd`：窗口右边界，不能越过。

窗口滑动的过程：

| 步骤 | 事件 | SND.UNA | SND.NXT | 可新发字节 | 说明 |
| --- | --- | --- | --- | --- | --- |
| 1 | 初始，rwnd = 4000 | 1001 | 1001 | 4000 | 窗口覆盖 1001..5000 |
| 2 | 发送 1000 字节 | 1001 | 2001 | 3000 | 在途 1000 字节 |
| 3 | 收到 ACK 2001，rwnd 仍 4000 | 2001 | 2001 | 4000 | 左边界右移，窗口整体滑动 |
| 4 | 接收方通告 rwnd = 2000 | 2001 | 2001 | 2000 | 右边界收缩到 4001 |
| 5 | 应用不读，rwnd = 0 | 2001 | 2001 | 0 | 进入零窗口，停止发送 |

两个边界规则：

1. **左边界只能由 ACK 推进**，且不能后退（累计 ACK 不会回退）；
2. **右边界可以随窗口通告伸缩**。RFC 7323 允许窗口收缩，但收缩容易让发送方误判，通常应避免，因为发送方可能已经按旧窗口发了数据。Linux 默认 `tcp_shrink_window=0`，即不主动收缩窗口，宁可暂时超出自动调优的内存上限。

### 4.3 零窗口与窗口探测

接收缓冲区满时，接收方通告 `win 0`。发送方必须停止发送新数据，但**不能干等**：如果接收方后来腾出空间，它会发一个窗口更新 ACK；这个 ACK 本身可能丢失。如果发送方什么都不做，双方就死锁了。

解决办法是**零窗口探测（zero window probe）**：发送方启动 persist 定时器，发送 1 字节探测（没有数据可发时发零长度探测）；接收方必须回应 ACK 并带上当前窗口；窗口仍为 0 就继续等，探测间隔指数退避；窗口打开后恢复发送。

Linux 的实现（`net/ipv4/tcp_timer.c` 的 `tcp_probe_timer()`）中，探测次数上限取 `tcp_retries2`，套接字被 orphan 时用 `tcp_orphan_retries()`；设置 `TCP_USER_TIMEOUT` 时按用户超时中止。代码注释明确引用 RFC 1122：只要接收方还回应探测，发送方就应保持连接——**所以「零窗口会一直探测下去」在默认配置下是对的**，这可能让一条应用已经卡死的连接挂很久。

工程上的信号：`ss -ti` 里 `Send-Q` 不降、`rwnd` 很小或为 0，通常是接收端应用读得慢，而不是网络丢包。

### 4.4 SWS、Nagle 与延迟 ACK

这是 TCP 里最经典的一组交互，也是「为什么偶尔多出 40 ms」的标准答案。

**糊涂窗口综合征（SWS）** 指双方都在小碎步地发：接收方每次只腾出几十字节就通告一个小窗口，发送方就发一个几十字节的小段。结果是首部开销占比极高、网络里塞满小包。对策是两条：

- 接收方：不要通告太小的窗口。常见规则是「窗口小于 min(MSS, 缓冲区一半) 时，通告 0，等空间够了再开」；
- 发送方：不要发太小的段。**Nagle 算法**规定：如果还有未确认的小段，就把后续小数据缓存起来，直到攒够一个 MSS 或收到 ACK 再发。

**延迟 ACK** 则是接收方的优化：不每个段都立刻回 ACK，而是等一小会儿，希望有反向数据可以捎带确认，或者一次确认多个段。约束是「至少每两个全尺寸段确认一次」，避免发送方误判。Linux 的延迟时间在 40 ms 到 200 ms 之间动态调整，`ss -ti` 里的 `ato` 字段就是当前的延迟 ACK 超时。

两者相遇就可能出现经典的 **40 ms 延迟**：

```mermaid
sequenceDiagram
    participant C as 客户端
    participant S as 服务端
    C->>S: write 1 发送 100 字节
    Note over C: Nagle 把 write 2 缓存住<br/>因为 write 1 还未被确认
    S-->>S: 只收到一个小段<br/>延迟 ACK 计时开始 通常 40ms
    S->>C: ACK 到达
    C->>S: write 2 立即发出
```

完整条件（缺一不可）：发送端开启 Nagle 且未设 `TCP_NODELAY`；应用把一次请求拆成**两次或多次小写入**（典型是 write-write-read）；第一次写入小于 MSS 且发出后未被确认；接收端开启延迟 ACK，且没有第二个段可以立即触发 ACK；延迟 ACK 定时器确实等到了 40 ms（Linux 的 `ato` 下限）。

所以不能绝对化说「Nagle + 延迟 ACK 一定 40 ms」：如果请求一次写完、如果对端每两个段就 ACK、如果设置了 `TCP_NODELAY` 或 `TCP_QUICKACK`，都不会出现。反过来，在跨机房 RTT 较大、或接收端 `ato` 已经涨到 200 ms 时，延迟可能更大。

修复手段：

| 手段 | 作用 | 代价 |
| --- | --- | --- |
| `TCP_NODELAY` | 关闭 Nagle，小包立即发 | 小包变多，首部开销上升 |
| 应用层合并写（`writev`、缓冲后一次写） | 从根上消除 write-write-read | 需要改代码，注意别引入更大延迟 |
| `TCP_CORK`（Linux） | 显式攒包，适合「响应头 + 响应体」 | 平台相关，攒太久增加延迟 |
| `TCP_QUICKACK`（Linux） | 让接收端立即 ACK | 一次性生效，需要反复设置，不可移植 |
| 调整 `ato` | 缩短延迟 ACK | 全局影响，通常不建议 |

### 4.5 窗口扩大选项

16 位窗口最大 65535 字节。在 RTT 100 ms 的链路上，这个上限把单连接吞吐压在：

```text
65535 字节 * 8 bit / 0.1 s ≈ 5.24 Mbps
```

这显然不够。RFC 7323 的窗口扩大选项（Window Scale，Kind 3，Length 3，1 字节移位值）把窗口字段左移最多 **14 位**：

```text
最大窗口 = 65535 << 14 ≈ 1 GiB（2^30）
```

为什么是 14 而不是 16？因为窗口字段本身 16 位，移位 16 会得到 32 位窗口，超出序号空间的一半，失去意义；14 位配合 16 位字段刚好到 2^30，是「足够大且不与序号回绕冲突」的折中。RFC 7323 明确规定移位值超过 14 时按 14 处理。

关键细节：窗口扩大选项**只能出现在 SYN 和 SYN-ACK 中**，双方各自通告移位值，两个方向独立生效；一方没发时另一方按移位 0 处理；中间设备（防火墙、老代理）剥掉该选项会让双方退回 65535，长肥管道吞吐断崖式下跌；移位值本身不消耗数据序号，只影响窗口字段的解释。

不同带宽时延积（BDP）需要多大窗口：

| 带宽 | RTT | BDP | 默认 128 KiB 能跑满吗 | 需要的窗口 |
| --- | --- | --- | --- | --- |
| 1 Gbps | 0.1 ms（同机架） | 12.5 KB | 能 | < 128 KiB |
| 1 Gbps | 10 ms（同城） | 1.25 MB | 不能，约 105 Mbps | ≥ 1.25 MB |
| 1 Gbps | 100 ms（跨洲） | 12.5 MB | 不能，约 10.5 Mbps | ≥ 12.5 MB |
| 10 Gbps | 100 ms | 125 MB | 不能，约 10.5 Mbps | ≥ 125 MB |

这就是「长肥管道（Long Fat Network）」问题：带宽和 RTT 都大时，窗口必须跟着 BDP 涨，否则单流吞吐被窗口卡死，和拥塞控制算法无关。

### 4.6 接收缓冲区与 tcp_rmem / tcp_wmem

窗口不是凭空来的，它由接收缓冲区剩余空间决定。Linux 用两个三元组描述 TCP 缓冲区：

| 参数 | 三个值 | 含义 |
| --- | --- | --- |
| `net.ipv4.tcp_rmem` | min / default / max | 接收缓冲区：最小值、初始值、自动调优上限 |
| `net.ipv4.tcp_wmem` | min / default / max | 发送缓冲区：最小值、初始值、自动调优上限 |

典型 x86_64 Linux 6.x 的取值：

```text
net.ipv4.tcp_rmem = 4096        131072  6291456
net.ipv4.tcp_wmem = 4096        16384   4194304
```

即接收 4 KiB / 128 KiB / 6 MiB，发送 4 KiB / 16 KiB / 4 MiB。注意内核文档对 max 的表述是「128 KiB 到 6 MiB，取决于内存规模」和「64 KiB 到 4 MiB，取决于内存规模」，所以不同机器不一定是 6291456 / 4194304，**以 `sysctl` 为准**。

几个反直觉的点：

1. **默认 128 KiB 缓冲区，初始窗口只有 65535。** 协议开销要占一部分，所以调大 `tcp_rmem` 默认值不等于窗口立刻变大。
2. **自动调优默认开启**（`tcp_moderate_rcvbuf=1`）：接收端按实测速率动态扩大缓冲区（`tcp_rcv_space_adjust()`），上限是 `tcp_rmem[2]`；发送端也有对应的扩展。
3. **`setsockopt(SO_RCVBUF)` 会关闭该连接的接收自动调优**，且内核会把设置值翻倍（留簿记开销）；`SO_SNDBUF` 同理。很多「设了 64 KiB 反而更慢」就是手动设置关掉了自动调优。
4. `SO_RCVBUFFORCE` 可以突破 `rmem_max`，但需要 `CAP_NET_ADMIN`。
5. `tcp_rmem[2]` 是**单连接**上限；全局还有 `tcp_mem` 按页控制所有 TCP 内存，内存压力大时窗口会被压缩。

实践建议：

- 跨地域长肥管道：优先让自动调优工作，把 `tcp_rmem[2]` / `tcp_wmem[2]` 调到能覆盖 BDP 的量级，而不是在应用里硬设 `SO_RCVBUF`；
- 延迟敏感的小请求：缓冲区不是越大越好，过大只会增加排队延迟（bufferbloat）；
- 排查时用 `ss -m` 看 `skmem`，用 `ss -ti` 看 `rwnd`、`sndbuf`、`rcvbuf` 与 `ato`。

---

## 5. 流量控制与拥塞控制的分工

两者都表现为「发送方少发一点」，但约束的对象完全不同：

| 维度 | 流量控制 | 拥塞控制 |
| --- | --- | --- |
| 保护谁 | 接收方的缓冲区 | 网络链路和中间设备 |
| 控制变量 | `rwnd`（接收窗口） | `cwnd`（拥塞窗口） |
| 信号来源 | 接收方在 ACK 中通告 | 丢包、RTT、ECN、带宽探测 |
| 调整者 | 接收端内核（受应用读取速度影响） | 发送端算法（Reno、CUBIC、BBR 等） |
| 失效表现 | 窗口为 0，发送方停发，应用读得慢 | 大量丢包、吞吐上不去、排队延迟高 |
| 典型误判 | 以为是网络问题，其实是消费端慢 | 以为是接收端慢，其实是链路拥塞 |

发送端同时受两者约束：接收方剩余缓冲决定通告的 `rwnd`，拥塞控制算法决定 `cwnd`，两者取小得到在途字节上限，反馈环再回到接收方。两条排查路径也由此而来：`rwnd` 先到 0，说明接收端应用消费不过来，查消费线程、GC、下游依赖；`cwnd` 很小但 `rwnd` 很大，说明网络在丢包或 RTT 在涨，查链路、队列、拥塞算法。

拥塞控制的细节（慢启动、AIMD、CUBIC、BBR、ECN）见 [TCP 拥塞控制](tcp-congestion-control.md)，本文不重复。

---

## 6. 粘包与拆包

### 6.1 本质：TCP 是字节流，不是消息流

「粘包」这个说法容易让人以为 TCP 有 bug，其实它是设计使然：TCP 只保证字节顺序，不保留应用 `write()` 的边界；发送端可能合并多次 `write()`（Nagle、autocorking、TSO/GSO）；接收端可能一次 `read()` 读到多个消息，也可能一个消息分多次读到；网络层还会按 MSS 分段。

所以**「粘包/拆包」是应用层缺少帧格式的问题，不是 TCP 的问题**。UDP 保留了数据报边界，所以没有粘包，但它有自己的问题（见 6.4）。

### 6.2 四种解法

| 方案 | 做法 | 优点 | 缺点 | 典型例子 |
| --- | --- | --- | --- | --- |
| 长度字段 | 帧头固定位置放 body 长度，先读长度再读 body | 二进制友好、解析快、可预分配 | 需要防超长帧、约定字节序 | Kafka、Dubbo、HTTP/2 帧 |
| 分隔符 | 用 `\n`、`\0` 等特殊字节分隔 | 简单、可读 | 内容需转义；二进制不安全 | Redis RESP、SMTP、JSONL |
| 定长 | 每个消息固定 N 字节 | 实现最简单 | 浪费空间，长度受限 | 某些传感器/金融协议 |
| 自描述协议 | 用协议自身的帧结构表达边界 | 标准化、可扩展 | 解析复杂 | HTTP/2、WebSocket、TLS 记录层 |

工程上最常用的是**长度字段**，因为它对二进制安全、解析成本低、容易做零拷贝。设计时要注意：长度字段是否包含帧头；字节序统一为大端；设置最大帧长防止恶意长度导致 OOM；版本号、类型、请求 ID 放在固定位置，便于协议演进和多路复用；用 CRC32C 等校验和覆盖帧头 + body，弥补 TCP 弱校验和。

### 6.3 可运行的编解码示例（Node 20.11.1）

下面两段代码分别演示长度字段和分隔符，重点在**半包处理**：TCP 可能把一帧拆成任意边界，解析器必须能缓存残片。

```js
import { Buffer } from 'node:buffer';

const encode = (obj) => {
  const body = Buffer.from(JSON.stringify(obj), 'utf8');
  const head = Buffer.alloc(4);
  head.writeUInt32BE(body.length, 0);            // 4 字节大端长度
  return Buffer.concat([head, body]);
};

class FrameDecoder {
  buf = Buffer.alloc(0);
  push(chunk) {
    this.buf = Buffer.concat([this.buf, chunk]);
    const out = [];
    while (this.buf.length >= 4) {
      const len = this.buf.readUInt32BE(0);
      if (len > 1 << 20) throw new Error('frame too large');
      if (this.buf.length < 4 + len) break;      // 半包，等下一次
      out.push(JSON.parse(this.buf.subarray(4, 4 + len).toString('utf8')));
      this.buf = this.buf.subarray(4 + len);
    }
    return out;
  }
}

const decodeLines = (() => {
  let rest = '';
  return (chunk) => {
    const parts = (rest + chunk).split('\n');
    rest = parts.pop();                          // 最后一段可能不完整
    return parts.filter(Boolean).map((s) => JSON.parse(s));
  };
})();

const msgs = [{ id: 1, op: 'SUB' }, { id: 2, op: 'PUB', topic: 't' }];
const wire = Buffer.concat(msgs.map(encode));
console.log('单条报文长度:', msgs.map((m) => encode(m).length));
console.log('合并后总字节:', wire.length);

const dec = new FrameDecoder();
const cuts = [3, 5, 4, 6, 7];                    // 模拟任意 TCP 拆包边界
let off = 0;
const got = [];
for (const c of cuts) { got.push(...dec.push(wire.subarray(off, off + c))); off += c; }
got.push(...dec.push(wire.subarray(off)));
console.log('长度字段法解出:', JSON.stringify(got));

const text = msgs.map((m) => JSON.stringify(m)).join('\n') + '\n';
console.log('行协议解出:', JSON.stringify([
  ...decodeLines(Buffer.from(text.slice(0, 9))),
  ...decodeLines(Buffer.from(text.slice(9))),
]));
```

实际运行输出（Node v20.11.1）：

```text
单条报文长度: [ 23, 35 ]
合并后总字节: 58
长度字段法解出: [{"id":1,"op":"SUB"},{"id":2,"op":"PUB","topic":"t"}]
行协议解出: [{"id":1,"op":"SUB"},{"id":2,"op":"PUB","topic":"t"}]
```

输出说明：两条 JSON 分别是 19 和 31 字节，加 4 字节长度头得到 23 和 35；按 3、5、4、6、7 字节切分后，解码器仍然还原出两条完整消息。分隔符方案在任意位置切开也能恢复，但前提是消息内不能出现未转义的 `\n`——JSON 字符串会把换行转义成 `\n` 两个字符，所以 JSONL 是安全的；如果是任意二进制，需要转义或改用长度字段。

生产环境不要手写：Netty 用 `LengthFieldBasedFrameDecoder(maxFrameLength, 0, 4, 0, 4)`，Go 用 `bufio.Scanner` + 自定义 split，Rust 用 `tokio_util::codec::LengthDelimitedCodec`。核心都是同一件事：**先确定边界，再交付给业务**。

### 6.4 UDP、WebSocket 与 HTTP/2 的边界

| 协议 | 是否有消息边界 | 说明 |
| --- | --- | --- |
| TCP | 无 | 字节流，需要应用层 framing |
| UDP | 有 | 一次 `sendto` 对应一次 `recvfrom`，保留数据报边界 |
| WebSocket | 有（帧级） | 帧头含 payload length，支持分片 |
| HTTP/2 | 有（帧级） | 9 字节帧头，24 位长度 + 类型 + 标志 + 流 ID |
| HTTP/1.1 | 有（消息级） | `Content-Length` 或 `Transfer-Encoding: chunked` |

UDP 没有粘包，但不等于省心：数据报最大 65507 字节（IPv4：65535 - 20 IP - 8 UDP），超过会分片，任一分片丢失整个数据报丢失；`recvfrom` 缓冲区太小会**截断**（可通过 `MSG_TRUNC` 检测），剩余部分不会重传；而且不保证顺序、不保证送达、可能重复。

WebSocket 帧头里为什么有长度字段？因为底层是 TCP 字节流，WebSocket 必须自己划界。帧头结构大致是：FIN/RSV/opcode（1 字节）、MASK + payload len（1 字节，7 位表示 0~125，126 表示后跟 16 位长度，127 表示后跟 64 位长度）、可选的 masking key。这样每一帧都能被精确定位，分片消息再用 FIN 标志重组。实时协议的完整取舍见 [WebSocket、SSE 与实时通信](websocket-sse-and-realtime.md)。

HTTP/2 更进一步：9 字节帧头（24 位 Length、8 位 Type、8 位 Flags、1 位保留 + 31 位 Stream Identifier），既划界又支持多路复用。所以「为什么 HTTP/2 不会有粘包问题」的答案是：**它自己定义了帧边界，把字节流重新变成了消息流**。HTTP/2 的多路复用与头部压缩见 [HTTP 演进与性能](http-evolution-and-performance.md)。

---

## 7. 边界与故障

### 7.1 丢包的代价：应用无感，但延迟有感

TCP 会重传，所以应用通常「无感」——数据最终还是到了。但代价体现在三处：**延迟尾部**，一次 RTO 至少 200 ms，往往 200/400/800 ms 阶梯上升，p99 明显劣化；**吞吐下降**，Reno/CUBIC 把丢包当拥塞信号，丢包后窗口减半甚至回到 1，经典 Reno 模型下单流吞吐近似 `1.22 * MSS / (RTT * sqrt(p))`，MSS 1460、RTT 100 ms、丢包率 1% 时约 `1.4 Mbps`，与 1 Gbps 容量相差近三个数量级；**带宽浪费**，重传消耗窗口和链路容量，误码型丢包时重传只会雪上加霜。

所以「TCP 可靠」不等于「丢包没关系」：实时业务丢包就是事故，吞吐业务要按比例扩容或换算法。

### 7.2 重传率高怎么查

先分层：是**真丢包**、**伪超时**、还是**接收端慢导致的零窗口**。系统化排查见《网络排查与调优》专题，这里只列常用命令：

| 目的 | 命令 | 看什么 |
| --- | --- | --- |
| 单连接细节 | `ss -ti 'dport = :8080'` | `rto`、`rtt`、`retrans`、`lost`、`sacked`、`cwnd`、`ato` |
| 全局重传统计 | `nstat -az \| grep -i tcp` | `TcpRetransSegs`、`TcpExtTCPTimeouts`、`TcpExtTCPLossProbes`、`TcpExtTCPFastRetrans` |
| 老工具 | `netstat -s \| grep -i retrans` | `segments retransmitted`、`retransmits` |
| 抓包 | `tcpdump -nn -tt -S -i eth0 'tcp port 8080'` | 重复 seq、dup ACK、零窗口 |
| 图形化 | Wireshark → Expert Information | Retransmission、Spurious Retransmission、Zero Window |
| 缓冲区 | `ss -m` | `skmem` 的分配与使用 |

`ss -ti` 的典型字段（Linux 6.x，数值随连接变化）：

```text
ESTAB 0 0 10.0.0.5:54322 10.0.0.9:8080
	 cubic wscale:7,7 rto:204 rtt:0.45/0.12 ato:40 mss:1448 pmtu:1500
	 cwnd:10 bytes_sent:8421 bytes_retrans:1448 retrans:0/1
	 dsack_dups:0 reord_seen:0 sndbuf:212992 rcvbuf:131072
```

读法：`rto:204` 是当前 RTO，`rtt:0.45/0.12` 是 SRTT/RTTVAR，`ato:40` 是延迟 ACK 超时；`retrans:0/1` 是当前重传统计/累计重传，`bytes_retrans:1448` 除以 `bytes_sent` 就是重传率；`lost`/`sacked` 是被判丢/已被 SACK 的段数，`reord_seen` 是乱序次数，`dsack_dups` 说明自己做了不必要的重传。

判断路径：

| 现象 | 可能原因 | 下一步 |
| --- | --- | --- |
| `retrans` 高、`reord_seen` 也高 | 路径乱序被误判为丢包 | 看是否有 ECMP/多路径，考虑 RACK 乱序窗口 |
| `retrans` 高、`TCPTimeouts` 高 | 真丢包或链路中断 | 查链路误码、队列、中间设备 |
| `rwnd` 长期为 0、`Send-Q` 不降 | 接收端应用读得慢 | 查消费线程、GC、下游 |
| `ato:40` 且 p99 卡在 40 ms | Nagle + 延迟 ACK | 见 4.4 |
| `cwnd` 很小、`rwnd` 很大 | 拥塞控制收缩 | 查丢包、RTT、ECN |

### 7.3 乱序与重复 ACK 的误判

3 个 dup ACK 的阈值假设「乱序不超过 2 个段」。ECMP 多路径、无线链路调度抖动、按包分发的负载均衡都可能让同一流的不同段走不同路径、RTT 差异变大，从而误判。后果是**不必要的快速重传**：浪费带宽，还可能被拥塞控制当成丢包而减窗。识别手段包括 D-SACK（接收方明确报告重复段）、`reord_seen` 计数、RACK 的乱序窗口（默认 `min_rtt/4`，可自适应），以及抓包看「重传段」与「原段」的到达间隔——只差几毫秒多半是乱序。

### 7.4 中间设备丢弃选项

TCP 选项是「可选的」，中间设备完全可以丢掉不认识的选项，但这会带来严重后果：

| 被丢的选项 | 后果 | 现象 |
| --- | --- | --- |
| 窗口扩大（WS） | 窗口退回 65535，长肥管道吞吐骤降 | SYN 有 WS，SYN-ACK 没有；`ss -i` 无 `wscale` |
| SACK | 只能累计确认，丢包恢复变慢 | 握手无 SACK permitted |
| 时间戳 | RTT 采样变粗，PAWS 失效 | 无 `TS val/ecr` |
| MSS | 可能按默认 536 发送，效率低 | SYN 无 MSS 选项 |

排查方法：在客户端和服务端同时抓 SYN/SYN-ACK，对比选项集合；用 `ss -i` 看协商结果（`wscale:7,7`、`sack`、`ts`）。另外，某些防火墙会做 MSS clamping（把 MSS 改小），这通常是好事，但会让「为什么只有 1300 多字节」的疑问有了解释。

还有一个隐蔽问题：**TCP 选项空间只有 40 字节**。同时开时间戳、SACK、MSS、窗口扩大后所剩无几，再叠加实验性选项就可能放不下，导致某些选项被省略。这也是 SACK 常常只能带 3 个块的原因之一。

### 7.5 长肥管道：窗口不够，算法再好也没用

第 4.5 节的 BDP 表已经说明：RTT 100 ms、1 Gbps 时，需要至少 12.5 MB 的在途数据才能跑满。如果接收窗口只有 128 KiB，单流吞吐被硬性限制在约 10.5 Mbps，此时换 CUBIC、BBR 都不会有质变。

解决路径：确认窗口扩大协商成功（`ss -i` 有 `wscale`）；让接收缓冲区自动调优到 BDP 量级（`tcp_rmem[2]`），应用不要手动 `SO_RCVBUF` 把自动调优关掉；单流仍不够时用多连接/多流并行（HTTP/2、QUIC 的多流也是这个思路）；同时确保中间设备不剥掉 WS/TS 选项。

### 7.6 Nagle 的适用边界

Nagle 不是「坏东西」，它解决的问题（小包泛滥）真实存在。是否关闭要看场景：

| 场景 | 建议 | 理由 |
| --- | --- | --- |
| RPC、gRPC、Dubbo | 关闭（`TCP_NODELAY`） | 请求-响应模式，延迟优先；小包数量可控 |
| 游戏、实时交互、SSH | 关闭 | 输入延迟直接可感知 |
| 大文件、批量传输 | 保持开启 | 写入本来就是 MSS 级，Nagle 不会延迟；关闭反而增加包数 |
| 代理/网关拼响应 | 用 `TCP_CORK` 或应用层缓冲 | 显式控制攒包时机，比 Nagle 可预测 |
| 大量小消息但可批量 | 应用层批量 + 关闭 Nagle | 减少系统调用和包数，同时避免 40 ms |

关闭 Nagle 的代价：每个小写都可能变成一个包，40 字节首部 + 20 字节 IP 首部的开销在 100 字节载荷上超过 30%。所以在高 PPS 场景要配合应用层批量，而不是无脑 `NODELAY`。

---

## 8. 工程实践

### 8.1 HTTP/1.1 的 keep-alive 与延迟 ACK

先区分两个「keep-alive」：**HTTP keep-alive** 是复用同一条 TCP 连接发多个请求，HTTP/1.1 默认开启；**TCP keepalive** 是内核在空闲连接上发探测包，默认 2 小时才开始，和 HTTP 无关。

HTTP/1.1 复用连接后，请求-响应仍然是串行的。如果服务端把响应头和响应体分两次写，且没有关闭 Nagle，就可能撞上 4.4 节的 40 ms 组合。主流服务器都处理了这一点：nginx 的 `tcp_nodelay` 默认 `on`，并在连接进入 keep-alive、SSL、WebSocket 时启用；Netty 在支持的平台默认开启 `TCP_NODELAY`。

实践建议：服务端确保响应一次写出或显式 `TCP_NODELAY`；不要在 keep-alive 连接上做「写一点、等一等、再写一点」；用 `curl -w '%{time_starttransfer}\n'` 观察 TTFB，如果 p99 稳定多出 40 ms，优先怀疑这组交互。

### 8.2 RPC 框架为什么默认关闭 Nagle

RPC 的典型模式是「小请求、小响应、低延迟」，而且请求往往由框架分多次写（帧头、元数据、body）。这正好命中 write-write-read 的最坏情况：第一个小段发出后未确认，Nagle 缓存后续段，对端延迟 ACK，每个请求多等 40 ms，QPS 越高越灾难。因此主流 RPC 框架都默认关闭 Nagle：Dubbo 的 Netty 传输层与 Netty 默认配置会设置 `TCP_NODELAY=true`，gRPC 所依赖的 Go/Netty 网络栈也默认开启。代价是小包变多，但 RPC 消息通常只有几百字节到几 KB，包数开销远小于 40 ms 的延迟。

### 8.3 消息队列/自定义协议的帧头设计

一个可扩展的帧头通常包含：

| 字段 | 长度 | 作用 |
| --- | --- | --- |
| Magic | 2 B | 快速识别协议，防止误连 |
| Version | 1 B | 协议演进 |
| Type | 1 B | 请求/响应/心跳/推送 |
| Flags | 2 B | 压缩、加密、序列化方式 |
| Header Length | 2 B | 便于跳过扩展头 |
| Body Length | 4 B | 帧边界，必须校验上限 |
| Correlation ID | 4 B | 请求响应关联、多路复用 |
| 扩展头 | 可变 | trace id、租户、超时等 |

设计要点：**长度字段放在固定偏移**，解析器才能先读长度再决定分配多少内存；**限制最大帧长**（如 16 MB），否则一个恶意长度就能打爆内存；**固定字节序**为网络序大端，文档写清长度是否包含帧头；**版本号 + 类型**保证新旧客户端互通；**CRC32C** 覆盖帧头 + body，弥补 TCP 校验和的不足。可参考成熟实现：Kafka 用 4 字节长度前缀 + 请求头，RocketMQ 用「总长度 + 头长度 + body 长度」，Netty 用 `LengthFieldBasedFrameDecoder`。

### 8.4 压测时区分「网络重传」与「服务端慢」

压测时 p99 抖动，先别急着扩容。用下面的信号做二分：

| 现象 | 更可能是 | 验证方法 |
| --- | --- | --- |
| p99 稳定多出 40 ms | Nagle + 延迟 ACK | `ss -ti` 看 `ato:40`；抓包看 ACK 间隔 |
| p99 呈 200/400/800 ms 阶梯 | RTO 重传 | `ss -ti` 的 `retrans`、`nstat` 的 `TCPTimeouts` |
| 客户端慢、服务端处理耗时正常 | 网络 RTT/丢包/排队 | 对比客户端耗时与服务端日志；`mtr`、抓包 RTT |
| 服务端处理耗时高、重传为 0 | 服务端自身 | 看 CPU、GC、下游依赖、锁 |
| 重传率不高但吞吐上不去 | 窗口/BDP 限制 | `ss -ti` 看 `cwnd`、`rwnd`、`wscale` |
| 连接建立慢、数据传输正常 | 握手/队列问题 | 看 SYN 重传、accept 队列 |

实操顺序：客户端记录 `time_connect`、`time_starttransfer`、`time_total`，先定位慢在连接、首字节还是传输；服务端记录业务处理耗时，和客户端耗时做差，差值就是网络 + 排队；两端同时 `ss -ti` 看 `retrans`、`rto`、`ato`、`rwnd`；必要时抓包用 Wireshark 的 TCP 分析确认重传/乱序/零窗口；最后才怀疑代码。

---

## 9. 高频追问集

**Q1：TCP 如何保证可靠传输？** 序号给字节流编号，接收端用累计 ACK（加 SACK）确认，发送端用 RTO 超时重传、快速重传、RACK/TLP 补发，校验和发现比特错误，接收端按序号去重排序。边界是：只保证字节流按序送达内核缓冲区，不保证消息边界和业务幂等。

**Q2：累计确认和 SACK 有什么区别？** 累计 ACK 只能表达「这个序号之前全收到」，一个空洞会让后面所有数据都无法确认；SACK 报告多个「已收到但不连续」的块，发送方只需重传空洞。SACK 选项最多 4 个块，带时间戳时通常 3 个。

**Q3：RTO 怎么计算？为什么 Linux 最小是 200 ms？** RFC 6298：首样本 `SRTT=R`、`RTTVAR=R/2`；后续 `RTTVAR=(1-1/4)RTTVAR+1/4|SRTT-R'|`、`SRTT=(1-1/8)SRTT+1/8R'`、`RTO=SRTT+4*RTTVAR`。RFC 要求下限 1 s，Linux 用 `TCP_RTO_MIN=200 ms` 换取数据中心内的快速恢复，代价是高抖动路径更容易伪超时。

**Q4：快速重传为什么是 3 个重复 ACK？RACK 和 TLP 呢？** 3 是乱序容忍与恢复速度的折中，1~2 个 dup ACK 可能只是乱序。快速重传需要足够的后续段才能凑够 3 个；尾包丢失没有后续段，所以需要 TLP 在 PTO 后发探测；RACK 按「发送时间 + 乱序窗口」判丢，不依赖 dup ACK 个数，能覆盖重传段和尾段。

**Q5：滑动窗口和拥塞窗口有什么区别？** rwnd 由接收方根据缓冲区剩余空间通告，保护接收方；cwnd 由发送方拥塞控制维护，保护网络。发送窗口 = min(cwnd, rwnd)。rwnd 为 0 说明应用读得慢，cwnd 小说明网络在丢包或 RTT 在涨。

**Q6：零窗口会怎样？** 发送方停止发送新数据，启动 persist 定时器发 1 字节探测；接收方必须回 ACK 并带上当前窗口；窗口仍为 0 就指数退避继续探测。默认只要对端还回应连接就保持，设置 `TCP_USER_TIMEOUT` 或套接字被 orphan 才会放弃。

**Q7：Nagle 和延迟 ACK 为什么会导致 40 ms？** Nagle 在有未确认小段时缓存后续小数据；延迟 ACK 收到单个小段后等 40 ms 再确认。write-write-read 模式下，第二个 write 被 Nagle 扣住，接收端又在等更多数据才 ACK，双方互等，直到延迟 ACK 定时器到期。一次写完、`TCP_NODELAY`、每两个段 ACK 等条件不满足就不会出现。

**Q8：粘包怎么解决？UDP 有粘包吗？** TCP 是字节流，没有消息边界，必须在应用层 framing：长度字段、分隔符、定长，或 HTTP/2/WebSocket 这类自描述帧。UDP 保留数据报边界，没有粘包，但有截断、乱序、丢包、重复。

**Q9：窗口扩大因子上限为什么是 14？** 窗口字段 16 位，移位 14 位后最大约 2^30 = 1 GiB，既足够覆盖长肥管道的 BDP，又不会与 32 位序号空间冲突。RFC 7323 规定超过 14 按 14 处理。

**Q10：重传率高怎么排查？** 先用 `ss -ti` 看单连接的 `retrans`、`rto`、`rtt`、`ato`、`rwnd`，再用 `nstat`/`netstat -s` 看全局 `TCPTimeouts`、`TCPLossProbes`、`TCPFastRetrans`，最后抓包确认是重传、乱序还是零窗口。区分「真丢包」「伪超时」「接收端慢」三类。

**Q11：TCP 可靠是否等于业务不会重复？** 不等于。TCP 只保证同一连接内字节不重复；ACK 丢失后的重传由内核去重，但连接断开、上游重试、消息队列重投都可能让业务收到重复请求。幂等要靠唯一键、去重表或事务。

**Q12：`tcp_rmem` 三个值是什么意思？为什么设了 `SO_RCVBUF` 反而慢？** 分别是接收缓冲区的最小值、初始值、自动调优上限。`setsockopt(SO_RCVBUF)` 会关闭该连接的接收自动调优，内核还会把设置值翻倍；如果设得比 BDP 小，窗口就被钉死，长肥管道吞吐反而下降。优先调 `tcp_rmem[2]`，让自动调优工作。

---

## 10. 参考资料

- RFC 9293 *TCP*（2022）https://www.rfc-editor.org/rfc/rfc9293.html；RFC 6298 *Computing TCP's Retransmission Timer* https://www.rfc-editor.org/rfc/rfc6298.html；RFC 2018 *SACK* https://www.rfc-editor.org/rfc/rfc2018.html；RFC 2883 *D-SACK* https://www.rfc-editor.org/rfc/rfc2883.html；RFC 7323 *TCP Extensions for High Performance* https://www.rfc-editor.org/rfc/rfc7323.html.
- RFC 5681 *TCP Congestion Control* https://www.rfc-editor.org/rfc/rfc5681.html；RFC 5682 *F-RTO* https://www.rfc-editor.org/rfc/rfc5682.html；RFC 6675 *SACK-based Loss Recovery* https://www.rfc-editor.org/rfc/rfc6675.html；RFC 8985 *RACK-TLP* https://www.rfc-editor.org/rfc/rfc8985.html.
- RFC 1122 *Requirements for Internet Hosts* https://www.rfc-editor.org/rfc/rfc1122.html；RFC 896 *Nagle 算法* https://www.rfc-editor.org/rfc/rfc896.html；RFC 6528 *Defending against Sequence Number Attacks* https://www.rfc-editor.org/rfc/rfc6528.html.
- Linux 内核文档 *IP Sysctl*（`tcp_rmem`、`tcp_wmem`、`tcp_retries2`、`tcp_recovery` 等）https://docs.kernel.org/networking/ip-sysctl.html.
- Linux 源码：`include/net/tcp.h`（RTO/DELACK 常量）、`net/ipv4/tcp_input.c`（RTT 估计、SACK、F-RTO）、`net/ipv4/tcp_output.c`（窗口与发送）、`net/ipv4/tcp_timer.c`（重传与零窗口探测）、`net/ipv4/tcp.c`（缓冲区与选项）.
- W. Richard Stevens, *TCP/IP Illustrated, Volume 1: The Protocols*（第 17~24 章）；`man 7 tcp`、`man 7 socket`、`man 8 tcpdump`、`man 8 ss`.

---

## 11. 附：一页速记

1. **可靠 = 序号 + 确认 + 重传 + 校验和 + 去重排序**；保证字节流，不保证消息边界和业务幂等。
2. **序号按字节编号**，SYN/FIN 各占 1 个；ACK 是「期待的下一个字节」。
3. **累计 ACK 怕空洞**，SACK 报告不连续块；选项最多 4 块，带时间戳通常 3 块；D-SACK 报告重复段。
4. **RTO = SRTT + 4×RTTVAR**，α=1/8、β=1/4；Linux 下限 200 ms、上限 120 s，初始 1 s。
5. **重传四件套**：3 dup ACK 快速重传、RACK 按时间判丢、TLP 探测尾包、RTO 兜底。
6. **发送窗口 = min(cwnd, rwnd)**：rwnd 管接收方缓冲，cwnd 管网络容量。
7. **零窗口不等于断开**：persist 定时器持续探测，`TCP_USER_TIMEOUT` 才能限时。
8. **Nagle + 延迟 ACK 的 40 ms** 需要 write-write-read 等条件同时成立，不是必然；RPC 关 Nagle，大块传输留 Nagle。
9. **窗口扩大最多移 14 位，约 1 GiB**；长肥管道要先看 BDP 和 `wscale`，再谈算法。
10. **`tcp_rmem`/`tcp_wmem` 是 min/default/max**；手动 `SO_RCVBUF` 会关闭自动调优，通常得不偿失。
11. **粘包是应用层缺帧格式**，不是 TCP 的 bug；长度字段是工程首选，UDP/WebSocket/HTTP2 各自有边界。
12. **排查顺序**：`ss -ti` 看单连接 → `nstat` 看全局 → 抓包看行为 → 再怀疑代码。

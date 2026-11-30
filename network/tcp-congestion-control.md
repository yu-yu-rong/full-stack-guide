# TCP 拥塞控制：从 Reno 到 BBR 的工程取舍

> 一句话概括：拥塞控制是发送端在「不知道网络还剩多少容量」的前提下，用 ACK、丢包、时延和 ECN 这些间接信号推断可用带宽，并决定「一次能往网络里放多少数据」的闭环控制；Reno/CUBIC 把丢包当作拥塞信号，BBR 则显式估计瓶颈带宽与传播时延——只有看清每种算法依赖的信号假设，才能判断什么时候该换、什么时候不该换。

预计阅读时间：大约 75 分钟

所属主题：[计算机网络常见面试题总结](summary.md)

相关专题：[TCP 连接管理](tcp-handshake-and-state-machine.md)、[TCP 可靠传输与流量控制](tcp-reliability-and-flow-control.md)

基线声明：本文以 RFC 5681（TCP 拥塞控制）、RFC 6582（NewReno）、RFC 6928（初始窗口 IW10）、RFC 8312 及其后继 RFC 9438（CUBIC）、RFC 9002（QUIC 恢复与拥塞控制）、RFC 9000（QUIC 传输）以及 Linux 6.x 以来的主线实现（`net/ipv4/tcp_cubic.c`、`net/ipv4/tcp_bbr.c`，2026 年 11 月已延续到 7.x 主线）为基线，同时参考 Jacobson 1988 的原始论文、BBR 的公开论文与 IETF CCWG 的 BBR 草案。事实核对截至 2026 年 11 月；具体默认值与可用算法随内核版本、发行版和容器运行时变化，部署前请以本机 `sysctl`、内核文档与厂商公告为准。

---

## 0. 阅读路线

| 读者 | 建议章节 | 关注点 |
| --- | --- | --- |
| 初级 | 1.1~1.2、2.1~2.4、5.1、9 的前 6 问 | 拥塞控制解决什么问题、四个经典阶段、BDP 怎么算 |
| 中级 | 2.5~2.7、3.1、4.1~4.4、5.3~5.4 | cwnd 如何演化、CUBIC 与 BBR 的机制、如何观测和做实验 |
| 高级 | 2.8、3.3、4.5~4.7、6、7 | 算法失效场景、ECN/AQM、QUIC 差异、公平性与混部 |
| 选型/架构 | 4.6、5.2、7.4~7.5、8 全部 | 版本与部署状态、按线路调优、灰度方法与不该换算法的理由 |

目录：

1. 拥塞控制解决什么问题
2. 经典四阶段：慢启动、拥塞避免、快重传、快恢复
3. 现代算法：CUBIC、延迟型算法与 ECN/AQM
4. BBR：把网络当成可测量的管道
5. 关键指标：BDP、bufferbloat 与观测方法
6. 拥塞控制与 HTTP/3：QUIC 的异同
7. 边界与取舍：算法什么时候会失效
8. 工程实践：选型、灰度与观测
9. 高频追问集
10. 参考资料
11. 附：一页速记

---

## 1. 拥塞控制解决什么问题

### 1.1 网络是共享资源，拥塞会自我放大

**结论**：拥塞控制的本质是**分布式资源分配**——每个发送端只知道自己收到了多少 ACK，看不到瓶颈链路的队列长度，却要共同决定「全网此刻能承载多少在途数据」。没有这层控制，网络会在接近饱和时进入吞吐不升反降的**拥塞崩溃（congestion collapse）**。

历史背景值得记住。1986 年 10 月，LBL 到 UC Berkeley 的一段链路吞吐从 32 kbps 跌到 40 bps，跌幅接近三个数量级。Jacobson 在 1988 年的 SIGCOMM 论文《Congestion Avoidance and Control》里分析了原因：早期 TCP 在丢包后反复重传，重传又制造更多流量，链路越堵、有效吞吐越低。这篇论文确立了慢启动与拥塞避免，后来 RFC 1122、RFC 2001、RFC 2581、RFC 5681 逐步把快重传、快恢复和 AIMD 体系化。

为什么网络层自己解决不了？IP 只提供尽力而为（best effort）：路由器队列满了就丢包，没有准入控制，也不记录「每条流应该发多快」。端到端拥塞控制是唯一能在大规模异构网络里工作的方案。路由器能做的是**队列管理**（AQM、调度、ECN 标记），它影响信号质量，但不替代发送端的闭环。

三种典型的「坏结局」：

| 现象 | 触发条件 | 表现 | 根因 |
| --- | --- | --- | --- |
| 队列溢出丢包 | 发送速率持续大于瓶颈容量 | 丢包、重传、RTO | 发送端没有及时降速 |
| bufferbloat | 缓冲区远大于 BDP，且算法靠丢包才降速 | 带宽不低但 RTT 很高、交互卡顿 | 排队时延被缓冲区藏起来 |
| 拥塞崩溃 | 大量流同步重传，有效吞吐崩塌 | 链路利用率高但 goodput 极低 | 重传放大负载，形成正反馈 |

### 1.2 cwnd 与 rwnd：两个窗口，一个下限

**结论**：`cwnd` 是发送端对**网络容量**的估计，`rwnd` 是接收端对**自身缓冲能力**的声明；实际在途上限取 `min(cwnd, rwnd, sndbuf)`。窗口字段、滑动与零窗口探测见[可靠传输篇 §4](tcp-reliability-and-flow-control.md#4-滑动窗口与流量控制)，两种控制的分工见[§5](tcp-reliability-and-flow-control.md#5-流量控制与拥塞控制的分工)。

写成公式：

```text
允许在途字节数 inflight <= min(cwnd, rwnd, sndbuf)
平均发送速率      ≈ min(cwnd, rwnd) / RTT
```

这两个式子有两个修正：

1. **只有 ACK 时钟不中断时才成立**。如果应用供数不足（application-limited），实际速率由应用决定；如果接收端 delayed ACK 严重，ACK 时钟会变稀。
2. **瞬时速率可能远超平均值**。慢启动初期、窗口打开后的一次性补发、以及 `cwnd` 突然增大，都会形成 burst。`min(cwnd, rwnd)/RTT` 描述的是长时间平均，不是任意时刻的发送速率。真正把平均速率变成平滑速率的机制是 **pacing**：

```text
pacing_rate  ≈ gain * estimated_bw
发送间隔       =  packet_size / pacing_rate
```

BBR 把 pacing 当成核心执行器；CUBIC/Reno 也可以配合 `fq` 做 pacing，但传统上更依赖 ACK 时钟自然拉平。

### 1.3 四类信号：所有算法都是在选信号

**结论**：拥塞控制算法之间的差异，本质上是「用哪个信号判断网络快满了」以及「接受这个信号的哪种失效模式」。

| 信号 | 典型来源 | 含义 | 隐含假设 | 典型失效 |
| --- | --- | --- | --- | --- |
| 丢包 | 重复 ACK、RTO、SACK 空洞 | 队列溢出，或链路误码 | 丢包≈拥塞 | 无线随机丢包、策略丢包被误判 |
| 时延 | RTT 相对 min RTT 的抬升 | 瓶颈队列在变长 | 排队时延可测且主要来自本流 | 缓冲被其他流占用、路由抖动 |
| ECN | 路由器 CE 标记、接收端 ECE | 队列接近阈值但尚未丢包 | 路径支持 ECN 且标记不被洗掉 | 中间设备 bleaching、协商失败 |
| 模型 | 交付速率 + 最小 RTT | 显式估计瓶颈带宽与传播时延 | 瓶颈稳定、测量窗口内可观测 | ACK 压缩、抖动、浅缓冲 |

Reno/CUBIC 选「丢包」，Vegas/Illinois 选「时延」，DCTCP/L4S 选「ECN」，BBR 选「模型」。选型时不要只问「哪个算法快」，而要问「这条路径上，哪个信号是可信的」。

---

## 2. 经典四阶段：慢启动、拥塞避免、快重传、快恢复

四个阶段解决的是四个不同问题：**从零开始怎么快速找到容量（慢启动）**、**接近容量后怎么温和探测（拥塞避免）**、**丢包后怎么不等超时（快重传）**、**恢复期间怎么不回到起点（快恢复）**。

### 2.1 慢启动：用指数增长快速找到 BDP

**结论**：连接开始时不知道路径能承载多少数据，慢启动让 `cwnd` 每个 RTT 翻倍，用对数轮次快速逼近 BDP；初始窗口由 RFC 6928 推荐为 10 个 MSS。

机制：

- 初始窗口 `IW = min(10 * SMSS, max(2 * SMSS, 14600))`，Linux 取 10 个 MSS；
- 每收到一个正常 ACK，`cwnd` 增加最多一个 MSS（Appropriate Byte Counting 会按已确认字节数放大）；
- 效果是每个 RTT `cwnd` 翻倍：1、2、4、8、16、32……；
- 当 `cwnd >= ssthresh` 时切换到拥塞避免；Linux 初始 `ssthresh` 是「无穷大」，所以第一次丢包前一直指数增长。

为什么是 10 个 MSS？RFC 6928 的测量结论是：10 个 MSS 能覆盖大多数 Web 响应的大小，减少「握手完成后还要等好几个 RTT 才能传完首屏」的情况。代价是首包 burst 变大，因此现代实现要配合 pacing 或 ABC。

慢启动的边界：

- **过冲（overshoot）**：指数增长到超过瓶颈容量才收到丢包信号，一次可能丢一批包；
- **HyStart**：用 RTT 抬升作为提前退出信号，在丢包前把 `ssthresh` 设成当前 `cwnd`。Linux 的 CUBIC 从 2009 年起使用经典 HyStart（ACK train + delay 双判据，`hystart_low_window=16`，延迟阈值 4~16 ms），但**不是** RFC 9406 的 HyStart++；
- RFC 9438 推荐 CUBIC 使用 HyStart++（增加 Conservative Slow Start 阶段，避免抖动导致过早退出），Windows 已默认启用多年；截至 2026 年 11 月，Linux 主线 `tcp_cubic.c` 仍是经典 HyStart，这一点常被文档混淆。

一句面试表达：**慢启动不是「慢」，而是「起点低、增长快」，用指数搜索未知的 BDP。**

### 2.2 拥塞避免：AIMD 为什么能收敛

**结论**：进入拥塞避免后，`cwnd` 每个 RTT 只增加约 1 个 MSS（加性增，Additive Increase），丢包时乘以 0.5（乘性减，Multiplicative Decrease）。这套 AIMD 规则让多条流在共享瓶颈上收敛到大致公平，而不是互相抢占。

RFC 5681 的每 ACK 更新式：

```text
cwnd += min(N, SMSS * SMSS / cwnd)
```

其中 `N` 是本 ACK 新确认的字节数。直观上，每个 RTT 增加约一个 MSS。

为什么必须是「加性增 + 乘性减」，而不是「乘性增 + 乘性减」？

| 策略 | 探测能力 | 公平性 | 稳定性 | 结果 |
| --- | --- | --- | --- | --- |
| AI + MD（AIMD） | 温和但持续 | 多条流收敛到公平点 | 锯齿稳定 | Reno 的选择 |
| MI + MD（MIMD） | 激进 | 先到者优势被放大 | 容易震荡 | 不公平 |
| AI + AI | 温和 | 收敛慢 | 不响应拥塞 | 会持续过载 |
| MI + MI | 极激进 | 极不公平 | 易崩溃 | 不可用 |

Jacobson 的论证可以概括为：加性增让每条流每 RTT 只多要一点，乘性减让超载的流立刻退让；在同步丢包的理想模型下，多条流的窗口会围绕公平份额震荡。现实中有 RTT 偏差、ACK 压缩、Bufferbloat，所以「收敛到公平」只是趋势，不是保证。

### 2.3 快重传：三个重复 ACK 的意义

**结论**：收到 3 个重复 ACK（dup ACK）时，发送端推断「这个包大概率丢了」，立即重传，而不等 RTO。它把恢复时间从「至少一个 RTO」降到「约一个 RTT」。

机制（RFC 5681）：

```text
收到第 3 个 dup ACK：
    ssthresh = max(FlightSize / 2, 2 * SMSS)
    重传第一个未确认的段
```

为什么是 3 个？1 个 dup ACK 可能只是乱序；2 个也可能是轻微乱序；3 个意味着至少 3 个后续包已经到达接收端，而目标包仍未到，丢包概率显著高于乱序。这个阈值是启发式，不是定理。

更精确的丢包检测（SACK、RACK、TLP）属于可靠传输机制，见[可靠传输篇 §2.3](tcp-reliability-and-flow-control.md#23-sack把收到了哪些块说清楚)、[§3.4~3.5](tcp-reliability-and-flow-control.md#34-快速重传不等超时)；它们只让丢包信号更快、更准，减窗仍由 CC 算法决定（Linux 默认开启 RACK，`net.ipv4.tcp_recovery=0x1`）。

### 2.4 快恢复：保住 ACK 时钟

**结论**：快重传只负责「重传那一个包」，快恢复负责「重传之后不要回到慢启动」。Reno 把 `cwnd` 减半后继续用 ACK 时钟发送；NewReno 进一步处理「一个窗口里丢了多个包」的情况。

Reno 快恢复：

```text
进入快恢复：
    ssthresh = max(FlightSize / 2, 2 * SMSS)
    cwnd     = ssthresh + 3 * SMSS      # 3 个 dup ACK 说明有 3 个包离开了网络
每收到一个 dup ACK：
    cwnd += SMSS                        # 允许继续发新数据，维持 ACK 时钟
收到新数据的 ACK：
    cwnd = ssthresh                     # 退出快恢复
```

NewReno（RFC 6582）的关键改进是**部分 ACK（partial ACK）**：如果重传的那个包被 ACK 了，但窗口里还有别的空洞，这个 ACK 只确认了一部分数据。Reno 会误以为恢复结束而退出，然后再次丢包、再次减半；NewReno 记录恢复开始时的最高序号 `recover`，在 `recover` 之前的所有数据都被确认前一直留在快恢复，每收到一个部分 ACK 就重传下一个空洞。

### 2.5 一条 cwnd 曲线的完整故事

把四个阶段放在一条时间线上：

```text
cwnd
  ^
  |         *  <- 达到 ssthresh
  |       *   *
  |     *       *   *   *
  |   *            *       *
  |  *                *       *   *
  | *                    *       *   *
  +---------------------------------------> t
    慢启动(指数)      拥塞避免(每 RTT +1 MSS，锯齿)
```

示意图不按比例，也没有画出 RTO 把 `cwnd` 直接打到 1 的垂直下落；完整事件见下表。

对应的事件表：

| 时刻 | 事件 | cwnd | ssthresh | 所处阶段 |
| --- | --- | --- | --- | --- |
| t0 | 连接建立 | 10 MSS | 无穷大 | 慢启动 |
| t1 | 首次丢包 | 砍到 1 MSS | 约为 flight/2 | 超时，重新慢启动 |
| t2 | cwnd 达到 ssthresh | 继续增长 | 不变 | 拥塞避免 |
| t3 | 3 个 dup ACK | 减半 + 3 MSS | 更新为 flight/2 | 快恢复 |
| t4 | 新数据被 ACK | 回到 ssthresh | 不变 | 拥塞避免 |
| t5 | 再次 3 个 dup ACK | 再次减半 | 更新 | 快恢复 |
| t6 | RTO 超时 | 1 MSS | flight/2 | 慢启动 |

这张表解释了一个常见误解：**「快恢复」不是「恢复得快」，而是「恢复期间不回到慢启动」**。真正决定恢复速度的是丢包检测有多快（dup ACK、SACK、RACK）以及 `cwnd` 减半后能否维持 ACK 时钟。

### 2.6 Tahoe、Reno、NewReno 的差异

| 维度 | Tahoe | Reno | NewReno |
| --- | --- | --- | --- |
| 3 dup ACK 后 | `ssthresh=flight/2`，`cwnd=1`，慢启动 | `ssthresh=flight/2`，`cwnd=ssthresh+3`，快恢复 | 同 Reno |
| 一个窗口多个丢包 | 每次丢包都重新慢启动 | 部分 ACK 会误退出，反复减半 | 用 `recover` 标记，逐个填补空洞 |
| 恢复期间的 ACK 时钟 | 丢失 | 保持 | 保持 |
| 实现复杂度 | 低 | 中 | 中高 |
| 今天的意义 | 教学基线 | 理解 AIMD 的基线 | RFC 9002 中 QUIC 的默认参考 |

### 2.7 超时与三重 ACK：两种信号，两种代价

| 维度 | 三重 ACK / RACK | RTO 超时 |
| --- | --- | --- |
| 触发条件 | 后续包已到达，目标包未到 | 超过 RTO 仍未确认 |
| 信号强度 | 较强，通常意味着单个/少量丢包 | 很弱，可能丢包也可能 ACK 全丢 |
| cwnd 反应 | 减半（或按算法比例） | 降到 1 MSS |
| ssthresh | `max(flight/2, 2*MSS)` | `max(flight/2, 2*MSS)` |
| 后续阶段 | 快恢复，保持 ACK 时钟 | 慢启动，重新指数增长 |
| 典型代价 | 约一个 RTT 的吞吐下降 | 至少一个 RTO（Linux 最小 200 ms），可能几秒 |
| 常见原因 | 尾丢包、单包丢失、轻微拥塞 | 窗口尾部全丢、ACK 路径故障、链路闪断 |

RTO 的代价被很多人低估：Linux 的 `TCP_RTO_MIN` 是 200 ms，且指数退避；一次 RTO 往往意味着几百毫秒到数秒的停顿。所以现代内核花很大力气用 RACK、TLP（Tail Loss Probe）把「尾丢包」从 RTO 里救出来。

### 2.8 边界：Reno 为什么在长肥管道上不够用

**结论**：Reno 的吞吐与丢包率的平方根成反比、与 RTT 成反比。在「高带宽 × 高时延」的长肥管道（Long Fat Pipe，LFP）上，即使丢包率很低，吞吐也会被压得很惨。

Mathis 等人的经典近似：

```text
throughput ≈ 1.22 * MSS / (RTT * sqrt(p))
```

其中 `p` 是稳态丢包率。代入 `MSS=1460`、`RTT=100 ms`：

| 丢包率 p | Reno 近似吞吐 | 说明 |
| --- | --- | --- |
| 0.01% | 约 14 Mbps | 看似可用，但链路可能是 1 Gbps |
| 0.1% | 约 4.5 Mbps | 跨境链路常见量级 |
| 1% | 约 1.4 Mbps | 无线或拥塞链路，几乎不可用 |

计算过程：`1460 / (0.1 * sqrt(0.01)) * 1.22 ≈ 1.42 Mbps`。这就是为什么「带宽升级到 1 Gbps，单流下载还是几 Mbps」——瓶颈不在带宽，而在 Reno 的增窗速度和丢包反应。

另一层问题是**填满窗口的时间**。1 Gbps、100 ms RTT 的 BDP 是 12.5 MB，约 8600 个 MSS。Reno 每 RTT 只加 1 个 MSS，从 10 个涨到 8600 个需要约 8600 个 RTT，也就是 14 分钟。CUBIC 的三次函数就是为解决这个问题而生。

---

## 3. 现代算法：CUBIC、延迟型算法与 ECN/AQM

### 3.1 CUBIC：用三次函数换掉线性增长

**结论**：CUBIC 不再「每个 RTT 加一个 MSS」，而是让 `cwnd` 按「距离上次拥塞点的时间」的三次函数增长：先凹后凸，在 `W_max` 附近形成平台，既快又稳。它是 Linux、Windows、Apple 栈的默认算法，也是 RFC 9438 的标准。

核心公式（RFC 9438）：

```text
W_cubic(t) = C * (t - K)^3 + W_max

K = cbrt((W_max - cwnd_epoch) / C)

C     = 0.4
beta  = 0.7
```

其中：

- `W_max`：上一次拥塞事件前的 `cwnd`，也就是「上次把网络填满的位置」；
- `cwnd_epoch`：本轮拥塞避免开始时的 `cwnd`，丢包后通常是 `0.7 * W_max`；
- `K`：从当前窗口增长回 `W_max` 所需的时间；
- `t`：本轮拥塞避免已经过去的时间（秒）。

三个区域：

| 区域 | 条件 | 行为 | 目的 |
| --- | --- | --- | --- |
| Reno-friendly | `W_cubic < W_est` | 按 Reno 的速率增长 | 小 BDP 下不欺负 Reno |
| 凹区（concave） | `cwnd < W_max` | 增长逐渐变慢，逼近 `W_max` | 快速回到上次的高利用率点，又不猛冲 |
| 凸区（convex） | `cwnd > W_max` | 增长逐渐变快 | 大胆探测新容量 |

`W_est` 是 Reno 等价窗口：

```text
W_est(t) = W_max * beta + 3 * (1 - beta) / (1 + beta) * (t / RTT)
```

CUBIC 取 `max(W_cubic(t), W_est(t))`，保证在 Reno 能跑好的网络里至少不输给 Reno。这个「Reno-friendly 区域」是 CUBIC 能大规模替换 Reno 的关键：它不是纯激进算法，而是在小 BDP 下主动退让。

**快速收敛（fast convergence）**：如果新拥塞事件发生时的 `cwnd` 小于 `W_max`，说明网络容量在下降，CUBIC 把 `W_max` 进一步压到 `cwnd * (1 + beta) / 2 = 0.85 * cwnd`，让老流更快让出带宽给新流。

Linux 实现细节（`net/ipv4/tcp_cubic.c`）：

- `beta = 717`，即 `717/1024 ≈ 0.7002`，用整数运算近似 0.7；
- `fast_convergence = 1`、`tcp_friendliness = 1` 默认开启；
- `bic_scale = 41`，对应 `C ≈ 0.4`；
- `cwnd` 在内核里以「段」计数，`ss` 显示的 `cwnd` 也是段数，乘以 MSS 才是字节；
- 慢启动仍是经典 HyStart，不是 HyStart++（见 2.1）。

CUBIC 的边界：

- **仍是丢包驱动**：无线随机丢包会被当成拥塞，导致不必要的减窗；
- **会填满深缓冲**：凹区在 `W_max` 附近停留时间长，如果缓冲区很大，排队时延会持续存在；
- **浅缓冲下过冲**：凸区增长快，浅缓冲交换机可能一次丢一批；
- **RTT 公平性只是改善，不是消除**：三次函数以时间为自变量，弱化了「RTT 越小增长越快」的偏差，但 ACK 时钟、慢启动、丢包恢复仍受 RTT 影响。

与 Reno 的对比：

| 维度 | Reno | CUBIC |
| --- | --- | --- |
| 增窗 | 每 RTT +1 MSS | 时间的三次函数 |
| 丢包反应 | 减半 | 乘 0.7 |
| 高 BDP 利用率 | 差 | 好 |
| 稳定性 | 锯齿明显 | `W_max` 附近平台，较稳 |
| 公平性 | RTT 偏差大 | 改善，但未消除 |
| 部署 | 基线 | Linux/Windows/Apple 默认 |

### 3.2 Vegas 与 Illinois：延迟信号的两次尝试

**结论**：Vegas 用「RTT 抬升」判断排队，试图在丢包前主动降速；Illinois 把时延和丢包结合起来，面向高 BDP。它们证明了时延信号可用，但也暴露了「延迟型算法在丢包型算法面前会让步」的部署困境。

Vegas 的核心：

```text
expected_rate = cwnd / base_rtt
actual_rate   = cwnd / current_rtt
diff          = (expected_rate - actual_rate) * base_rtt

diff < alpha  ->  cwnd += 1 MSS       # 网络还空
diff > beta   ->  cwnd -= 1 MSS       # 排队太多
alpha = 1, beta = 3（包）
```

Vegas 能把排队控制在很小的范围，LTE/卫星等场景表现不错；但它的公平性依赖「大家都用 Vegas」。如果瓶颈上同时有 CUBIC，Vegas 会先感知到排队并主动退让，CUBIC 则继续加窗，最终 Vegas 被挤到边缘。这就是**延迟型算法的囚徒困境**：理性退让在混部环境里变成吃亏。

Illinois 的做法是混合信号：用 `avg_rtt / base_rtt` 的比例决定乘性增窗的激进程度，丢包时按比例回退。它在高 BDP、有随机丢包的链路上比 Reno 稳，但实现复杂、参数敏感，最终没有成为主流默认。

| 算法 | 主信号 | 优点 | 失效场景 |
| --- | --- | --- | --- |
| Vegas | RTT 抬升 | 低排队、低丢包 | 与丢包型算法混部时被挤压 |
| Illinois | 时延 + 丢包 | 高 BDP 下较稳 | 参数难调、路径抖动敏感 |
| CUBIC | 丢包 | 部署广、RFC 标准 | 无线误判、深缓冲排队 |
| BBR | 带宽 + 最小 RTT | 高丢包/长肥管道优势 | 公平性、浅缓冲、ACK 压缩 |

### 3.3 ECN 与 AQM：在丢包之前给信号

**结论**：丢包是「已经晚了」的信号，而且一次丢包会触发重传。ECN 让路由器在队列接近阈值时**标记**而不是丢弃，接收端把标记回显给发送端，发送端像收到拥塞信号一样降速——不丢包，也能传递拥塞。

ECN 的基本流程（RFC 3168）：

1. 发送端在 IP 头设置 ECT(0) 或 ECT(1)；
2. 路由器队列超过阈值时，把 ECN 字段改成 CE（Congestion Experienced）；
3. 接收端收到 CE 包，在 TCP ACK 上设置 ECE；
4. 发送端看到 ECE，按丢包同等对待（通常减半），并在下一个 ACK 上设置 CWR 告知接收端「已处理」。

AQM（Active Queue Management）是路由器侧的配合：

| 方案 | 机制 | 特点 | 典型部署 |
| --- | --- | --- | --- |
| RED | 队列长度超过阈值后按概率早丢 | 经典，但参数难调、易同步 | 早期路由器 |
| CoDel | 控制「包在队列里的停留时间」，超过 target 就丢 | 对带宽变化不敏感、无需调参 | Linux `sch_codel` |
| fq_codel | 先按流公平排队，再对每条流跑 CoDel | 兼顾公平与低时延 | 多数发行版默认 qdisc |
| PIE | 用排队时延的导数控制丢弃概率 | 低开销、易硬件实现 | 部分设备 |
| DualPI2 / L4S | 双队列 + 浅阈值 ECN 标记 | 低时延，但需端到端支持 | L4S 试点 |

DCTCP 值得单独说：它不把 ECN 当成二值信号，而是让接收端回显「最近一个窗口里有多少比例的包被标记」，发送端按比例减窗。这样队列可以稳定在很低的占用，特别适合数据中心里「多打一」的 incast 场景。代价是要求交换机支持 ECN 并按 DCTCP 的方式标记，跨域部署困难。

L4S（RFC 9330~9332）进一步把 ECN 做成「可扩展拥塞控制」：浅阈值、连续标记、DualPI2 双队列，让 Prague 等算法把排队时延压到毫秒级。但 L4S 需要端到端升级，部分中间设备会把 ECN 字段清零（bleaching），所以它目前仍是「有条件部署」的技术。

ECN 的边界：

- 需要双方协商，Linux `tcp_ecn` 默认值是 2（被动接受，不主动请求），是否生效还看对端和路径；
- 中间设备可能 bleaching，导致发送端看不到 CE；
- 错误配置的 AQM 可能过早标记，造成不必要的降速；
- ECN 不是「免费提速」，它只是把「丢包信号」换成「标记信号」，拥塞控制仍然要做。

### 3.4 LEDBAT：主动让路的低优先级传输

**结论**：LEDBAT（RFC 6817）用「单向排队时延」作为信号，目标是把自身造成的排队控制在 100 ms 左右；一旦超过目标就降速，低于目标就加速。它适合后台下载、系统更新这类「可以慢，但不该影响别人」的流量。

机制：

```text
queue_delay ≈ current_owd - base_owd

if queue_delay < TARGET:      cwnd += 每 RTT 的增量
if queue_delay > TARGET:      cwnd -= 每 RTT 的减量
TARGET = 100 ms
```

RFC 6817 用的是单向时延（依赖时间戳），部分实现用 RTT 近似；无论哪种，核心都是「把排队时延维持在一个目标值附近」。

它的问题也很典型：

- **晚到者优势**：多条 LEDBAT 流共享瓶颈时，新流会把老流挤到目标时延附近，公平性不理想，LEDBAT++ 草案专门修这个问题；
- **依赖 min_rtt 准确**：路径变化、缓冲被其他流占用都会让估计失真；
- **只对「自己造成的排队」负责**：如果瓶颈已经被别的流填满，LEDBAT 无法区分，只能继续退让。

工程上，LEDBAT 更多出现在 P2P、后台同步和部分操作系统的低优先级传输里；它不是通用 Web 流量的默认选择。

---

## 4. BBR：把网络当成可测量的管道

### 4.1 为什么 BBR 要基于模型

**结论**：Reno/CUBIC 把「丢包」当成拥塞的唯一证据，但现代网络里这个假设经常不成立：浅缓冲设备会在很低的排队时延下丢包，无线链路会随机丢包，深缓冲设备则会把拥塞藏成排队时延而不丢包。BBR 换了个问题：**这条路径的瓶颈带宽是多少、往返传播时延是多少？**

BBR 的模型只有两个量：

```text
BtlBw  = 瓶颈带宽（bottleneck bandwidth）
RTprop = 往返传播时延（round-trip propagation time）
BDP    = BtlBw * RTprop
```

控制目标：

```text
pacing_rate = pacing_gain * BtlBw
cwnd        = cwnd_gain * BDP
```

它不再问「窗口该多大」，而是先算「管道有多粗、多长」，再让发送速率和在途数据量匹配这个管道。窗口从「控制变量」变成了「模型的结果」。

这也解释了 BBR 的两个反直觉特性：

- **丢包不直接导致降速**：随机丢包只影响重传，不触发乘性减；BBRv1 甚至没有基于丢包的速率回退；
- **排队时延低**：稳态下 pacing 接近 BtlBw，`cwnd` 只是上限，队列不会被填满。

### 4.2 两个估计量：BtlBw 与 RTprop

**结论**：BtlBw 用「窗口内最大交付速率」估计，RTprop 用「10 秒内最小 RTT」估计；两者不能同时测准，所以 BBR 用时间复用的方式轮流探测。

| 估计量 | 采样 | 滤波器 | 窗口 | 失效模式 |
| --- | --- | --- | --- | --- |
| BtlBw | 每个 ACK 的 delivery rate = 已交付字节 / 时间间隔 | 最大值滤波 | 约 10 个 packet-timed RTT（v1 为 `CYCLE_LEN + 2`） | ACK 压缩会虚高；应用限速会低估；丢包多时样本变少 |
| RTprop | 每个 RTT 样本 | 最小值滤波 | 10 秒 | 队列长期不空会高估；路由变化会突变 |

为什么不能同时测准？

- 要测**最大带宽**，必须在瓶颈队列里放一点数据，让链路满负荷；
- 要测**最小 RTT**，必须让瓶颈队列为空。

这两个条件互斥。BBR 的解法是**分时**：大部分时间在 ProbeBW 里轻度探测带宽，每 10 秒（v3 约 5 秒）进入一次 ProbeRTT，把队列排空重新测最小 RTT。

交付速率采样还有一个工程难点：ACK 可能被聚合（一个 ACK 确认很多包）、可能被延迟、可能被应用限速打断。Linux 用 `tcp_rate.c` 的 rate sample 机制，把「发送时间、确认时间、交付字节、是否 app-limited」打包，尽量还原真实交付速率。

### 4.3 四个阶段：Startup、Drain、ProbeBW、ProbeRTT

**结论**：BBR 用一个状态机在「快速找带宽」「排空启动队列」「稳态探测」「定期测最小 RTT」之间切换。

```mermaid
stateDiagram-v2
    [*] --> Startup
    Startup --> Drain: full_bw 连续 3 轮增长不足 25%
    Drain --> ProbeBW: inflight 降到 BDP 以内
    ProbeBW --> ProbeRTT: min_rtt 超过触发间隔未更新
    ProbeRTT --> ProbeBW: 已填满管道
    ProbeRTT --> Startup: 尚未填满
```

各阶段的参数（Linux 主线 `tcp_bbr.c`，BBRv1）：

| 阶段 | 目标 | pacing_gain | cwnd_gain | 退出条件 |
| --- | --- | --- | --- | --- |
| Startup | 指数式找带宽 | 2.885（`2/ln2`） | 2 | 连续 3 轮带宽增长不足 25% |
| Drain | 排空 Startup 建的队列 | 1/2.885 ≈ 0.346 | 2 | inflight ≤ BDP |
| ProbeBW | 稳态探测/共享带宽 | 1.25、0.75、1.0×6 循环 | 2 | 持续循环，或进入 ProbeRTT |
| ProbeRTT | 重测最小 RTT | 1.0 | 1 | 保持 200 ms 且至少一个 RTT |

几个容易被问到的数字：

- 2.885 是 `2/ln(2)`，含义是「每个 RTT 速率翻倍」所需的最小 pacing gain；
- Drain 的 0.346 是 2.885 的倒数，理论上一个 RTT 就能排空 Startup 建的队列；
- ProbeBW 的 1.25 用于「试探还有没有更多带宽」，0.75 用于「把刚才试探多建的队列排掉」，其余 6 个相位以 1.0 巡航；
- ProbeRTT 在 v1 中约每 10 秒触发一次（v3 实现约 5 秒），把 `cwnd` 压到 4 个包，持续 200 ms。

### 4.4 pacing 与 cwnd_gain：两个控制器，一个目标

**结论**：BBR 用 pacing 控制「发送速率」，用 cwnd 控制「在途上限」。稳态下 pacing 是主要执行器，cwnd 只是防止 ACK 聚合/延迟 ACK 让发送停顿的护栏。

```text
pacing_rate = (100 - 1) / 100 * pacing_gain * BtlBw
cwnd        = cwnd_gain * BDP + ack_aggregation
```

- 1% 的 pacing margin 是刻意留的：让平均速率略低于估计带宽，避免把队列越堆越深；
- `cwnd_gain = 2` 不意味着「允许排 1 个 BDP 的队列」。因为 pacing 已经把速率压在 BtlBw 附近，`cwnd` 通常用不满；它只在 ACK 聚合、延迟 ACK、突发补偿时提供余量；
- `ack_aggregation`（extra_acked）用于补偿 ACK 聚合造成的「看起来带宽更高」的假象，避免 cwnd 被错误放大。

pacing 的实现：

- 首选 `sch_fq`（Fair Queue）qdisc，它按流排队并按 `sk_pacing_rate` 调度发送；
- 没有 `fq` 时，内核可用 TSQ + 高精度定时器做内部 pacing，但精度和批量发送不如 `fq`；
- 因此 BBR 的经典部署建议是 `net.core.default_qdisc=fq` + `net.ipv4.tcp_congestion_control=bbr`，并且用 `tc qdisc` 确认实际生效的 qdisc。

### 4.5 BBR 在什么场景占优

**结论**：BBR 的优势来自「不把丢包当拥塞」，所以在**随机丢包**、**浅缓冲**、**长肥管道**上通常明显好于 CUBIC；但在**深缓冲 + 多流混部**的场景，优势会缩小甚至反转。

| 场景 | Reno | CUBIC | BBRv1 | 原因 |
| --- | --- | --- | --- | --- |
| 1 Gbps / 100 ms / 0.1% 随机丢包 | 差 | 中 | 好 | BBR 不因随机丢包减窗 |
| 浅缓冲（0.1×BDP） | 差 | 中 | 好 | BBR pacing 减少 burst，不靠填满缓冲 |
| 深缓冲（10×BDP） | 差 | 好 | 中 | CUBIC 能填满，BBR 的 cwnd 上限受 BDP 约束 |
| 无线接入（1% 误码） | 差 | 差 | 好 | 丢包≠拥塞 |
| 数据中心 incast | 差 | 差 | 不一定 | 需要 ECN/DCTCP，BBR 的 cwnd_gain 可能加剧丢包 |

一个关键 nuance：**BBRv1 的「抗丢包」不是无限的**。持续丢包会降低 delivery rate 样本，BtlBw 估计仍会下降；只是单次随机丢包不会触发乘性减。BBRv1 对丢包完全不敏感，反而会在与 CUBIC 混部时抢占带宽，这是它最大的争议点。

### 4.6 BBRv2 与 BBRv3：把丢包和 ECN 加回模型

**结论**：BBRv2 引入丢包/ECN 响应和 `inflight_hi`/`inflight_lo`，BBRv3 在此基础上修公平性 bug、重调参数；截至 2026 年 11 月，**Linux 主线仍是 BBRv1**，BBRv3 以 Google 的 `google/bbr` v3 分支和 IETF 草案形式存在，尚未合入主线。

BBRv2 的主要变化：

- 带宽模型不再无条件信任「最高交付速率」，丢包率高的轮次会被排除；
- 引入 `inflight_hi`（长期安全在途上限）和 `inflight_lo`（短期上限），在丢包或 ECN 标记时收缩；
- ProbeBW 拆成 UP、CRUISE、REFILL、DOWN 四个子阶段；
- 支持 ECN，按 CE 比例调整发送速率；
- Startup 也会因为丢包提前退出。

BBRv3 的变化（以 `draft-ietf-ccwg-bbr-07` 和 `google/bbr` v3 参考实现为准）：

| 参数 | BBRv1 | BBRv3 |
| --- | --- | --- |
| Startup pacing gain | 2.885 | 2.77（`4*ln2`） |
| Drain pacing gain | 0.346 | 0.5 |
| ProbeBW_DOWN | 0.75 | 0.90 |
| ProbeBW_CRUISE | 1.0 | 1.0 |
| ProbeBW_REFILL | 1.0 | 1.0 |
| ProbeBW_UP | 1.25 | 1.25 |
| ProbeBW_UP cwnd gain | 2 | 2.25 |
| ProbeRTT 行为 | `cwnd` 压到 4 个包 | `cwnd_gain` 0.5（约半个 BDP） |
| ProbeRTT 触发间隔 | 约 10 s | 约 5 s（参考实现） |
| 丢包阈值 | 无 | 每 RTT 2% |
| 乘性减因子 beta | 无 | 0.7 |
| Headroom | 无 | 0.15 |
| min_rtt 滤波窗口 | 10 s | 10 s |
| ProbeRTT 时长 | 200 ms | 200 ms |

v3 的 5 s 来自 `google/bbr` v3 实现（`bbr_probe_rtt_win_ms=5000`）；`draft-07` §5.3.4 仍按 `MinRTTFilterLen=10 s` 描述，间隔仍属实验。两版 `MinRTTFilterLen` 均 10s，`MinPipeCwnd` 仍 4*SMSS，ProbeRTT 仍 200 ms。

BBRv3 的核心修复是**公平性**：v1 在与 CUBIC 混部、浅缓冲、多个 BBR 流竞争时会出现带宽分配失衡；v3 用 2% 的每轮丢包阈值、`inflight_hi` 的 headroom（留 15% 给其他流）、更保守的 Drain 和 ProbeBW_DOWN，减少「把别人挤死」的行为。研究仍发现 BBRv3 在多个 BBR 流之间不是完全公平，但比 v1 明显改善。

部署状态：

- **Linux 主线**：`net/ipv4/tcp_bbr.c` 是 BBRv1（2016 年随 Linux 4.9 合入），后续只有修复，没有 v2/v3；
- **BBRv3**：Google 在 2023 年开源 v3，并在自家服务（google.com、YouTube 等）逐步部署；IETF CCWG 在 2024 年 10 月把 BBR 接纳为工作组项，当前文档是 `draft-ietf-ccwg-bbr-07`（2026 年 11 月，Experimental），明确写的是 BBRv3；
- **合入状态**：截至 2026 年 11 月，BBRv3 尚未进入 Linux 主线；要在 TCP 上用它，需要打 Google `google/bbr` v3 分支的补丁或使用集成了该补丁的内核。发行版默认值仍是 CUBIC，第三方内核可能默认 BBRv3，但非上游行为；
- **QUIC**：拥塞控制在用户态，QUIC 实现可以独立于内核集成 BBRv3，比 TCP 更容易试验新算法。

### 4.7 公平性争议与浅缓冲问题

BBR 的公平性问题不是「实现 bug」，而是模型本身带来的：

1. **与 loss-based 混部**：BBRv1 不因丢包降速，CUBIC 一丢包就减半；在浅缓冲瓶颈上，BBR 会把 CUBIC 挤到很低份额。建模研究（Ware 等，IMC 2019）给出的结论是：BBR 的份额主要由 `cwnd_gain * BDP` 决定，而不是由丢包率决定；缓冲越浅，BBR 越占优。
2. **BBR 之间**：RTT 大的流 BDP 大、`cwnd` 上限高，可能在共享队列里占更多；多个 BBR 流的 ProbeBW 相位如果同步，会出现周期性抢占。
3. **深缓冲反转**：缓冲区很深时，CUBIC 把队列填满，BBR 测到的 RTT 被抬高，`2*BDP` 的上限反而成为约束，CUBIC 可能拿到更大份额。
4. **浅缓冲丢包**：BBRv1 不响应丢包，浅缓冲下可能持续制造丢包，损害同链路其他流；BBRv3 的 2% 阈值和 headroom 就是为此加的。

工程判断：**公平性是部署比例、缓冲深度、RTT 分布共同决定的，不存在「换 BBR 就全局更快」**。在共享出口、多租户、CDN 回源等场景，必须做混部测试，而不是只看单流 iperf3。

---

## 5. 关键指标：BDP、bufferbloat 与观测方法

### 5.1 BDP：先把账算清楚

**结论**：BDP（Bandwidth-Delay Product）= 带宽 × RTT，表示「管道里能装多少数据」。它决定了 `cwnd` 需要多大才能填满链路，也决定了缓冲区应该是多大。

```text
BDP(bytes) = bandwidth(bps) / 8 * RTT(s)
```

| 场景 | 带宽 | RTT | BDP | 需要多少个 1460B 段 |
| --- | --- | --- | --- | --- |
| 同机房 | 10 Gbps | 0.1 ms | 125 KB | 约 86 |
| 城域网 | 1 Gbps | 5 ms | 625 KB | 约 428 |
| 国内跨省 | 1 Gbps | 30 ms | 3.75 MB | 约 2568 |
| 跨境 | 1 Gbps | 150 ms | 18.75 MB | 约 12842 |
| 5G 接入 | 1 Gbps | 20 ms | 2.5 MB | 约 1712 |
| 卫星 | 100 Mbps | 600 ms | 7.5 MB | 约 5137 |

两个直接推论：

- **窗口不够，带宽白给**：跨境 1 Gbps 链路，如果 `cwnd` 只有 1 MB，吞吐上限约 `1 MB / 0.15 s ≈ 53 Mbps`；
- **缓冲区不是越大越好**：缓冲区超过 BDP 后，多出来的部分只会变成排队时延。数据中心交换机的经验法则是「缓冲区 ≈ BDP/√N」（N 为并发流数），但这条规则依赖流量模型，不能机械套用。

### 5.2 bufferbloat：带宽够，延迟烂

**结论**：bufferbloat 是「缓冲区过大 + 丢包驱动算法」共同造成的长期排队。发送端只有丢包才降速，于是它会把缓冲区填满；带宽测试仍然很高，但每个包都要在队列里等很久。

一个家庭场景的账：

| 场景 | 带宽 | 缓冲 | 满队列排队时延 | 表现 |
| --- | --- | --- | --- | --- |
| 老式路由器 | 100 Mbps | 2 MB | 160 ms | 下载时视频会议卡顿 |
| 4G 基站 | 100 Mbps | 1 MB | 80 ms | 上传大文件时游戏延迟飙升 |
| 5G 毫米波 | 1 Gbps | 2 MB | 16 ms | 相对好，但突发仍明显 |
| 光纤入户 + fq_codel | 1 Gbps | 动态 | < 10 ms | 下载时延迟基本稳定 |

注意最后一个场景：**同样的带宽，换了 AQM 之后排队时延可以差一个数量级**。bufferbloat 的解法不是「加带宽」，而是：

- 路由器/网关启用 `fq_codel` 或 CAKE；
- 启用 ECN + AQM，让信号在丢包前到达；
- 在可控环境用 BBR 这类不靠填满缓冲的算法；
- 对上传方向做整形（shaping），因为很多家庭瓶颈在上行。

### 5.3 用 `ss -ti` 看拥塞状态

**结论**：`ss -ti` 是观察单条 TCP 连接拥塞状态最直接的工具。重点看 `cwnd`、`ssthresh`、`rtt`、`retrans`、`delivery_rate`、`pacing_rate`、`bbr:` 括号里的模型值。

示例：

```text
$ ss -tin dst 203.0.113.10
ESTAB 0 0 192.0.2.10:51234 203.0.113.10:443
     cubic wscale:7,7 rto:204 rtt:32.4/8.1 mss:1448
     cwnd:87 ssthresh:64 bytes_acked:1203456 bytes_retrans:8120
     segs_out:1024 retrans:3/120 lost:3 sacked:12
     send 312Mbps pacing_rate 640Mbps delivery_rate 298Mbps
     minrtt:30.1 snd_wnd:65535
```

字段含义：

| 字段 | 含义 | 读法 |
| --- | --- | --- |
| `cubic` / `bbr` / `reno` | 当前算法 | 确认 sysctl 是否真的生效 |
| `cwnd` | 拥塞窗口，单位是段（MSS） | 乘以 `mss` 得字节；对比 BDP 判断是否够用 |
| `ssthresh` | 慢启动阈值 | 已设置即显示 |
| `rtt:x/y` | 平滑 RTT / 平均偏差，毫秒 | 与 `minrtt` 比较，差距就是排队时延 |
| `retrans:a/b` | 当前重传统计 / 累计重传 | 累计值要结合 `segs_out` 算比例 |
| `lost` / `sacked` | 判定丢失 / SACK 确认的段数 | 判断是否有多包丢失 |
| `delivery_rate` | 实际交付速率 | 与 `pacing_rate` 对比，差距大说明有排队或丢包 |
| `pacing_rate` | 发送 pacing 速率 | BBR 下应接近 BtlBw |
| `minrtt` | 观测到的最小 RTT | BBR 的 RTprop 估计 |
| `send` | 当前发送速率 | 瞬时值，波动大 |
| `notsent` | 因窗口/缓冲限制未发送的字节 | 大于 0 说明发送端被卡住 |

BBR 连接还会多一段：

```text
bbr:(bw:37.5Mbps,mrtt:30.1,pacing_gain:1.25,cwnd_gain:2.00)
```

- `bw` 是 BtlBw 估计；
- `mrtt` 是 min RTT 估计；
- `pacing_gain` / `cwnd_gain` 是当前阶段的增益，能看出它处于 Startup、Drain 还是 ProbeBW。

判读思路：

1. `cwnd * mss` 是否明显小于 BDP？是，则窗口受限，吞吐上不去；
2. `rtt` 是否远大于 `minrtt`？是，则队列在堆积，可能是 bufferbloat 或别的流占满；
3. `retrans` 比例是否高？是，则丢包严重，先查链路/无线/中间设备；
4. `delivery_rate` 是否远低于 `pacing_rate`？是，则实际交付受阻（丢包、接收端限流、应用限速）。

### 5.4 用 `tc` / `netem` 做可控实验

**结论**：在 loopback 或 veth 上加 `netem`，可以人为制造时延、丢包、带宽限制，用来对比 CUBIC/BBR 的行为。关键是区分「链路损伤」和「拥塞丢包」，并保证实验可重复。

基础命令：

```bash
# 查看当前 qdisc
tc qdisc show dev eth0

# 加 100ms 时延、10ms 抖动、1% 随机丢包
sudo tc qdisc add dev eth0 root netem delay 100ms 10ms loss 1%

# 限制带宽 20Mbps，再用 netem 加时延（tbf 做令牌桶，netem 做损伤）
sudo tc qdisc add dev eth0 root handle 1: tbf rate 20mbit burst 32kbit latency 400ms
sudo tc qdisc add dev eth0 parent 1:1 handle 10: netem delay 50ms loss 0.1%

# 清理
sudo tc qdisc del dev eth0 root
```

更干净的实验环境是用 network namespace + veth，把 `netem` 加在 veth 的一端，避免影响宿主机：

```bash
sudo ip netns add ns1
sudo ip netns add ns2
sudo ip link add veth1 type veth peer name veth2
sudo ip link set veth1 netns ns1
sudo ip link set veth2 netns ns2
sudo ip netns exec ns1 ip link set lo up
sudo ip netns exec ns1 ip link set veth1 up
sudo ip netns exec ns2 ip link set lo up
sudo ip netns exec ns2 ip link set veth2 up
sudo ip netns exec ns1 ip addr add 10.0.0.1/24 dev veth1
sudo ip netns exec ns2 ip addr add 10.0.0.2/24 dev veth2
sudo ip netns exec ns1 tc qdisc add dev veth1 root netem delay 50ms loss 0.5%
```

然后在 ns2 起 `iperf3 -s`，ns1 起 `iperf3 -c 10.0.0.2 -t 60`，同时用 `ss -tin` 采样，或用 `sar -n DEV 1`、`nstat` 看重传。

注意：

- `netem` 默认作用在**出方向**；要模拟入方向损伤，需要 `ifb` 重定向；
- `netem loss` 是独立随机丢包，不是「队列满丢包」，它模拟的是无线误码，不是拥塞；
- 时延抖动用 `distribution normal` 更接近真实；固定时延会高估算法稳定性；
- 带宽限制用 `tbf` 或 `netem rate`，但 `tbf` 的 burst 设置会影响 burst 行为，进而影响对 BBR pacing 的观察；
- 单流 iperf3 只能看吞吐，公平性实验至少要 2~4 条流，并记录各自的 `cwnd`/`delivery_rate`。

---

## 6. 拥塞控制与 HTTP/3：QUIC 的异同

### 6.1 QUIC 把拥塞控制搬进了用户态

**结论**：QUIC 的拥塞控制在用户态实现，协议本身只规定「必须做拥塞控制」，默认参考算法是 NewReno（RFC 9002），但实现可以单方面换成 CUBIC、BBR 等。

RFC 9002 的关键规定：

- 默认算法「similar to TCP NewReno」，但发送端可以单方面选择其他算法，只要符合 RFC 8085 的拥塞控制指导；
- `cwnd` 以**字节**为单位，不是 MSS；
- 初始窗口为 `min(10 * max_datagram_size, max(2 * max_datagram_size, 14720))`，以 1200 字节的 datagram 计算就是 12000 字节；
- 最小拥塞窗口建议为 2 个 datagram；
- 建议使用 pacing，并且必须限制 burst（或使用 pacing），建议把 burst 控制在初始窗口以内；
- 丢包检测用 packet threshold（3）和 time threshold（9/8 RTT），超时用 PTO，而不是 TCP 的 RTO；
- 拥塞控制和 RTT 测量跨 packet number space 统一，丢包检测按 space 分开。

TCP 与 QUIC 的对比：

| 维度 | TCP | QUIC |
| --- | --- | --- |
| 实现位置 | 内核 | 用户态 |
| 窗口单位 | 段（Linux 内部）/ 字节（协议语义） | 字节 |
| ACK | 累积 ACK + SACK 选项 | ACK ranges，原生支持多区间 |
| 丢包检测 | dup ACK、SACK、RACK、RTO | packet threshold、time threshold、PTO |
| 算法切换 | `sysctl` / `setsockopt`，受内核支持限制 | 每个实现自己配置，升级不用换内核 |
| pacing | `fq` 或内核内部 pacing | 用户态定时器/批次发送 |
| 加密 | 可选（TLS over TCP） | 强制（TLS 1.3 集成） |
| 多流 | 无（HTTP/2 多路复用共享一条 TCP） | 原生多流，共享一个拥塞控制器 |

用户态实现的好处是**迭代快**：BBRv3、L4S、新的丢包检测都可以先在 QUIC 栈里上线，不用等内核。代价是**每包处理成本**更高、pacing 精度依赖用户态定时器、无法直接复用内核 qdisc 的队列管理。主流 QUIC 实现（quiche、mvfst、ngtcp2 等）通常同时提供 CUBIC 与 BBR，默认多为 CUBIC。

### 6.2 连接迁移：cwnd 会重置

**结论**：QUIC 允许连接在 IP/端口变化后继续（连接迁移），但新路径必须重新验证，并且**拥塞控制器和 RTT 估计器要重置到初始值**（RFC 9000 §9.4）。这意味着迁移后 `cwnd` 回到初始窗口，吞吐会短暂下降。

机制：

- 客户端换 Wi-Fi/蜂窝、NAT 重绑定、路径切换，都会触发迁移；
- 服务端用 path validation（PATH_CHALLENGE/PATH_RESPONSE）确认新地址可达；
- 确认后，旧路径的拥塞状态不能复用：新路径的 BDP、排队、丢包率都可能完全不同；
- RFC 9002 把拥塞控制器定义为「per path」，其他路径上的包不影响当前路径的控制器；
- RTT 估计器也重置，`smoothed_rtt` 用第一个新样本初始化。

工程影响：

- 迁移瞬间会出现一次「慢启动」，对长肥管道影响明显；
- 如果应用对延迟敏感，应尽量保持路径稳定，避免频繁迁移；
- 服务端不能假设迁移后的 `cwnd` 还是原来的大小；
- NAT 重绑定在移动网络里很常见，移动端 HTTP/3 的吞吐抖动有一部分来自这里。

### 6.3 0-RTT 不等于拥塞状态预热

**结论**：0-RTT 省的是握手 RTT，不是拥塞窗口。0-RTT 数据属于新连接的 Application Data packet number space，使用新连接的初始拥塞窗口，不继承旧连接的 `cwnd` 或 BtlBw。

要点：

- RFC 9002 没有为 0-RTT 定义独立的拥塞控制器；0-RTT 和 1-RTT 共享同一个 path-level 控制器；
- 新连接的初始窗口仍是 10 个 datagram（约 12 KB），所以 0-RTT 首屏突发受 IW 限制；
- 如果服务端接受 0-RTT 但还没完成地址验证，还会受到 3 倍反放大限制（anti-amplification），响应不能超过客户端发送量的 3 倍；
- 收到 Retry 时，客户端要重置拥塞控制和丢失恢复状态，包括定时器；
- 0-RTT 包如果在握手完成前丢失，端点可以选择忽略（因为对端可能还没有密钥），这也意味着不能把 0-RTT 的丢失当成可靠的拥塞信号。

所以「0-RTT 让首屏更快」是真的，但「0-RTT 让拥塞窗口热启动」是误解。

### 6.4 多流共享一个拥塞窗口

**结论**：QUIC 的多个 stream 共享同一个连接的拥塞控制器。一条流丢包导致 `cwnd` 下降，所有流一起受影响；stream 级别的流量控制只隔离「谁读得慢」，不隔离「网络拥塞」。

这带来两个结果：

- **好处**：多流并发不需要各自慢启动，小文件请求可以复用已经打开的窗口；
- **代价**：一条大流把 `cwnd` 打下去，延迟敏感的小流也被拖慢；丢包恢复期间，所有流都在等同一个 `cwnd` 恢复。

HTTP/3 的优先级（RFC 9218）可以在发送端调度「先发哪个 stream 的帧」，但它不改变拥塞窗口，也不改变丢包恢复的语义。所以「给关键请求更高优先级」只能缓解排队，不能绕过拥塞控制。

---

## 7. 边界与取舍：算法什么时候会失效

### 7.1 无线：丢包不等于拥塞

Wi-Fi、4G、5G 的链路层有重传，但残余误码、切换、信号衰落仍会造成丢包。CUBIC 看到丢包就减半，实际上瓶颈可能还很空；结果是有带宽却跑不满。

缓解手段：

- 链路层重传（RLC/ARQ）把大部分误码消化掉，但会增加时延；
- BBR 不把单次丢包当拥塞，在无线链路上通常更稳；
- ECN + AQM 让拥塞信号更早、更准确；
- 对 TCP 做 split（PEP）可以隔离无线段，但破坏了端到端语义，且与加密流量冲突；
- 5G 毫米波的 bufferbloat 也很明显，不能只看带宽。

### 7.2 数据中心：incast 与浅缓冲

数据中心的特点是「低 RTT、高带宽、浅缓冲、多打一」：

- 多台服务器同时向一台服务器发数据（incast），交换机缓冲区瞬间被填满，大量丢包；
- RTT 只有几十微秒，RTO 最小 200 ms，一次超时可能毁掉整个请求；
- CUBIC 的丢包减半在这种场景下反应太慢，BBR 的 `cwnd_gain=2` 也可能造成额外排队。

主流方案是 **DCTCP + ECN**：交换机在队列很浅时就标记，接收端回显标记比例，发送端按比例减窗，把队列稳定在很低的水位。RoCE 网络则用 DCQCN/PFC，但那是另一套生态。BBR 在数据中心不是主流，因为它的模型假设（稳定瓶颈、可测最小 RTT）在微秒级 RTT 和突发流量下不容易成立。

### 7.3 长肥管道：BDP 与丢包恢复

长肥管道（高带宽 × 高 RTT）的核心矛盾是「窗口要很大，但丢包恢复很慢」：

- BDP 可能是几十 MB，Reno 需要几十分钟才能填满；
- 一次丢包减半，恢复又需要很多 RTT；
- CUBIC 的三次函数缓解了这个问题，但在极高 BDP 下仍然慢；
- BBR 直接按 BtlBw pacing，不依赖窗口慢慢涨，优势明显；
- 但 BBR 的 ProbeRTT 约每 10 秒一次（v3 5 秒），在超长 RTT 链路上会占用更多时间；`min_rtt` 估计也更容易被路由变化影响。

跨境专线、卫星、洲际 CDN 回源都属于这类场景，通常会用 BBR 或调大初始窗口 + CUBIC，并配合前向纠错/多路径。

### 7.4 混部公平性：没有免费的激进

| 组合 | 典型结果 | 原因 |
| --- | --- | --- |
| CUBIC vs Reno | CUBIC 占优，尤其高 BDP | CUBIC 增窗快、减窗少 |
| BBRv1 vs CUBIC（浅缓冲） | BBR 占优，可能挤死 CUBIC | BBR 不因丢包降速 |
| BBRv1 vs CUBIC（深缓冲） | 取决于缓冲，CUBIC 可能反超 | CUBIC 填满队列，抬高 BBR 的 RTT |
| BBR vs BBR | 不完全公平 | RTT 偏差、ProbeBW 相位同步 |
| BBRv3 vs CUBIC | 比 v1 公平，但仍非完全 | 2% 丢包阈值 + headroom 改善 |
| LEDBAT vs CUBIC | LEDBAT 退让 | 延迟型算法主动降速 |
| DCTCP vs CUBIC | DCTCP 低排队，但需要 ECN | 没有 ECN 时 DCTCP 退化为接近 Reno 的行为 |

结论：**算法选择会改变共享瓶颈上的带宽分配**。在单流测试里 BBR 很快，不代表多流混部后整体更好；在 CDN 边缘、云出口、多租户网关这类共享场景，必须做混部实验。

### 7.5 什么时候不该换算法

换算法应该是最后一步，不是第一步。以下情况优先排查别的层：

- **可观测性不足**：没有 baseline，不知道换之前 cwnd/RTT/重传是什么样，换了也无法判断好坏；
- **中间设备行为未知**：ECN 被 bleaching、策略限速、NAT 超时、运营商 QoS，换算法可能无效甚至更差；
- **对端或接收端受限**：`rwnd` 很小、应用读得慢、TLS 握手慢，换 CC 不会提升端到端体验；
- **瓶颈不在拥塞控制**：DNS、TLS、TTFB、后端处理、图片体积往往比 CC 更影响用户感知；
- **短连接/小流量**：连接太短，慢启动还没结束就关了，CC 的影响远小于握手和 RTT；
- **合规与多租户约束**：共享出口上单方面换激进算法，可能违反公平使用约定；
- **内核/容器不支持**：模块没编、netns 不允许写 sysctl、QUIC 栈不支持目标算法。

一句话：**先确认「慢」是拥塞造成的，再谈换算法。**

---

## 8. 工程实践：选型、灰度与观测

### 8.1 查看、加载与切换

| 操作 | 命令 | 说明 |
| --- | --- | --- |
| 查看当前算法 | `sysctl net.ipv4.tcp_congestion_control` | 确认实际生效的值 |
| 查看已注册算法 | `sysctl net.ipv4.tcp_available_congestion_control` | 模块未加载时不会出现 |
| 查看允许非特权使用的算法 | `sysctl net.ipv4.tcp_allowed_congestion_control` | 默认包含 reno + 当前算法 |
| 加载 BBR 模块 | `modprobe tcp_bbr` | 编译为内置时无需加载 |
| 切换算法 | `sysctl -w net.ipv4.tcp_congestion_control=bbr` | 只影响新连接，需要模块已加载且在 allowed 列表 |
| 查看 qdisc | `tc qdisc show dev eth0` | BBR 建议 `fq` |
| 设置默认 qdisc | `sysctl -w net.core.default_qdisc=fq` | 只影响新创建的设备 |
| 单 socket 指定 | `setsockopt(fd, IPPROTO_TCP, TCP_CONGESTION, "cubic", 5)` | 需在 connect 前设置 |
| 按路由指定 | `ip route ... congctl bbr` | 较新 iproute2 支持，按目标网段选算法 |

几个容易踩的坑：

- **默认值**：Linux 内核 `DEFAULT_TCP_CONG` 默认是 `cubic`，主流发行版沿用；除非显式改过，别假设线上已是 BBR；
- **只影响新连接**：已经建立的 socket 不会因为 sysctl 改变而切换算法；
- **监听 socket 的算法会被被动连接继承**：想统一入口行为，要在 listener 上设置；
- **`tcp_available_congestion_control` 只显示已加载的模块**：看不到 `bbr` 不一定是不支持，可能只是没 `modprobe`；
- **`tcp_allowed_congestion_control` 是白名单**：非特权进程只能用列表内的算法；
- **qdisc 不匹配**：BBR 没有 pacing 时行为会退化，切换后要确认 `tc qdisc` 和 `ss -ti` 里的 `pacing_rate` 是否合理。

### 8.2 按线路选型

| 场景 | 建议 | 理由 |
| --- | --- | --- |
| 公网长肥管道、跨境回源 | BBR（v1 或 v3）优先，CUBIC 兜底 | 高 BDP、随机丢包下 BBR 优势明显 |
| 国内骨干、低丢包 | CUBIC 足够 | 部署广、公平性好、可预测 |
| 无线接入（Wi-Fi/4G/5G） | BBR 可改善，但要看上行 bufferbloat | 丢包≠拥塞；上行队列常被忽视 |
| 数据中心东西向 | DCTCP + ECN，不用 BBR | 浅缓冲、incast、微秒级 RTT |
| 多租户共享出口 | 谨慎用 BBR，优先 CUBIC + 公平队列 | 避免单租户挤占 |
| 卫星/超长 RTT | BBR 或 CUBIC + 大窗口 | Reno 填不满 BDP |
| 视频直播/实时通信 | 低延迟优先，配合 pacing/AQM | 吞吐不是唯一目标，排队时延更关键 |

这张表只是起点。真正决定选型的是「你的瓶颈在哪里、丢包是什么类型、对端用什么算法、共享链路上还有谁」。

### 8.3 灰度与 A/B

换算法是一次**网络行为变更**，要按变更管理来做：

1. **确定假设**：例如「跨境回源改 BBR 后，P95 下载耗时下降 20%，重传率不升」；
2. **选对照组**：按出口 IP、线路、租户或随机比例分组，确保两组流量特征相近；
3. **控制变量**：qdisc、缓冲区、TLS、后端都保持不变，只改 CC；
4. **观察足够长**：至少覆盖一个完整日周期，最好一周，避免把时段波动当成收益；
5. **看分布不只看均值**：P50/P95/P99、卡顿率、重传率、CPU、softirq；
6. **准备回滚**：一条 sysctl 能回滚，但已建立连接不会自动回退，必要时重启或等待连接自然更替；
7. **注意相互干扰**：共享瓶颈上的 A/B 不是独立实验，实验组会改变对照组的可用带宽。

### 8.4 观测指标

| 指标 | 计算/来源 | 工具 | 参考 |
| --- | --- | --- | --- |
| 重传率 | `RetransSegs / OutSegs` | `nstat -az`、`ss -s`、`netstat -s` | 有线 < 0.1%，无线 < 1% 量级 |
| RTT 分布 | `ss -ti` 采样、eBPF | `ss`、`bpftrace` | 关注 P95/P99，不只看均值 |
| 排队时延 | `rtt - minrtt` | `ss -ti` | 持续 > 50 ms 要查 bufferbloat |
| goodput | 应用层有效字节 / 时间 | 应用埋点、`iperf3` | 与线速对比，排除重传开销 |
| 交付速率 | `delivery_rate` | `ss -ti` | 明显低于 `pacing_rate` 说明受阻 |
| cwnd/BDP | `cwnd * mss / BDP` | `ss -ti` + 计算 | 长期 < 1 说明窗口受限 |
| 建连/TTFB | 应用埋点 | APM | CC 只影响传输段，别混淆 |
| CPU/softirq | `mpstat`、`/proc/softirqs` | `mpstat`、`perf` | pacing/加密会吃 CPU |

### 8.5 容器与命名空间

- `net.ipv4.tcp_congestion_control` **按 network namespace 生效**；容器有独立 netns 时看到的是该 netns 的值，不一定等于宿主机。新 netns 创建时继承 init netns 当时的算法，之后各自独立，容器内修改只影响该 netns 的新连接；进入容器后应单独确认；
- `tcp_bbr` 模块是**全局**的，必须在宿主机加载；容器内 `modprobe` 通常无效；
- Kubernetes 的 `securityContext.sysctls` 只允许 safe 列表，`net.ipv4.tcp_congestion_control` 默认不在其中，需要 kubelet 用 `--allowed-unsafe-sysctls` 放行（以集群版本为准）；
- Pod 内容器共享 netns 时，一个容器改 sysctl 会影响同 Pod 的其他容器；
- 修改 sysctl 只影响之后建立的连接；已经建立的连接保持原算法；
- QUIC 的拥塞控制不走 sysctl，要在 QUIC 库/进程配置里改，容器化部署时要确认配置真的下发了。

---

## 9. 高频追问集

**Q1：拥塞控制发生在哪一层？**

期望答案：端到端的传输层，TCP 和 QUIC 都在传输层做；IP 层只做尽力而为转发，路由器做的是队列管理（AQM）、调度和 ECN 标记，不维护每条流的拥塞窗口。说「网络层做拥塞控制」是混淆了「队列管理」和「端到端闭环」。

**Q2：丢包一定是拥塞吗？**

期望答案：不一定。无线误码、链路故障、策略丢弃、设备 ACL、ECN 配置错误都会丢包。但端到端发送端无法区分「拥塞丢包」和「随机丢包」，所以 loss-based 算法只能假设「丢包≈拥塞」，这是 CUBIC 在无线链路上误判的根源。BBR 试图用交付速率和最小 RTT 绕开这个假设，但也不是万能的。

**Q3：cwnd 和滑动窗口是什么关系？**

期望答案：滑动窗口是可靠传输的机制，发送窗口 = `min(cwnd, rwnd)`。`rwnd` 由接收端通告，防止压垮接收缓冲区；`cwnd` 由发送端维护，防止压垮网络。滑动窗口本身不决定「网络能承受多少」，它只是执行 `cwnd` 和 `rwnd` 的较小值。另外还有发送缓冲区 `sndbuf` 的上限。

**Q4：BBR 为什么抗丢包？**

期望答案：BBRv1 不把丢包当作降速信号，它用 delivery rate 的最大值估计 BtlBw，用 10 秒最小 RTT 估计 RTprop，然后按 `pacing_rate = gain * BtlBw` 发送。随机丢包只导致重传，不会触发乘性减窗；持续丢包会降低交付速率样本，但不会像 CUBIC 那样一次丢包就砍半。代价是它对丢包过于迟钝，混部时可能挤占 loss-based 流。

**Q5：为什么初始窗口是 10 个 MSS？**

期望答案：RFC 6928 基于大规模测量，认为 10 个 MSS 能覆盖大多数 Web 响应，减少握手后慢启动的轮次。更小的窗口会让短连接多等几个 RTT，更大的窗口会增加 burst 和丢包风险。10 个 MSS 是收益和风险的经验平衡，不是理论最优。

**Q6：快重传为什么是 3 个重复 ACK？**

期望答案：1~2 个 dup ACK 可能只是乱序，3 个意味着至少 3 个后续包已到达而目标包未到，丢包概率显著高于乱序。它是启发式阈值，不是协议保证；SACK 和 RACK 用更精确的信息替代了单纯计数，Linux 默认开启 RACK。

**Q7：超时和快重传的代价差多少？**

期望答案：快重传只把 `cwnd` 减半并进入快恢复，保持 ACK 时钟，恢复时间约一个 RTT；超时把 `cwnd` 降到 1 MSS、重新慢启动，且 Linux 最小 RTO 是 200 ms，指数退避后可能到数秒。一次 RTO 的代价可能是快重传的几十倍，所以尾丢包检测（TLP/RACK）很重要。

**Q8：CUBIC 的 W_max 和 K 是什么？**

期望答案：`W_max` 是上一次拥塞事件前的窗口，代表「上次把网络填满的位置」；`K` 是从当前窗口按三次函数增长回 `W_max` 所需的时间。`cwnd < W_max` 时处于凹区，增长逐渐变慢，避免猛冲；`cwnd > W_max` 时处于凸区，增长加速，探测新容量。丢包后 `cwnd` 变成 `0.7 * W_max`，`K` 由 `cbrt((W_max - cwnd_epoch)/C)` 算出。

**Q9：BBR 为什么需要 ProbeRTT？**

期望答案：BtlBw 的测量需要队列里有数据，队列会把 RTT 抬高；如果一直不排空，`min_rtt` 会被污染，BDP 估计越来越大，形成正反馈。ProbeRTT 在 v1 中约每 10 秒（v3 实现约 5 秒）把 `cwnd` 压到很小、持续 200 ms，让队列排空，重测真实传播时延；代价是约 1% 的带宽。

**Q10：BBRv3 进 Linux 内核了吗？**

期望答案：截至 2026 年 11 月没有。Linux 主线的 `tcp_bbr.c` 仍是 BBRv1（2016 年随 4.9 合入），BBRv3 在 Google 的 `google/bbr` v3 分支和 IETF `draft-ietf-ccwg-bbr-07` 里，生产部署主要在 Google 与部分 QUIC/CDN 栈。发行版默认算法仍是 CUBIC；要用 BBRv3 需要打补丁或使用集成它的内核。

**Q11：为什么 CDN 不全部换 BBR？**

期望答案：三个原因。第一，公平性：BBRv1 不响应丢包，和 CUBIC 混部时可能挤占别人；第二，场景差异：深缓冲、共享出口、多租户链路上 BBR 不一定更好；第三，可观测性和运维成本：换算法需要 baseline、灰度和回滚方案，收益不明确的线路不值得换。CDN 通常按线路、按客户、按协议版本分别调优，而不是全局一刀切。

**Q12：HTTP/3 的拥塞控制和 TCP 有什么不同？**

期望答案：QUIC 在用户态实现 CC，`cwnd` 以字节计，ACK 用 ranges，丢包检测用 packet/time threshold 和 PTO，默认参考 NewReno 但可换 CUBIC/BBR；连接迁移会重置 CC 和 RTT 估计；0-RTT 不继承旧连接的 cwnd；多流共享一个拥塞窗口。好处是算法迭代快、部署不依赖内核；代价是用户态开销和 pacing 精度。

---

## 10. 参考资料

- RFC 5681, *TCP Congestion Control*：https://www.rfc-editor.org/rfc/rfc5681.html
- RFC 6582, *The NewReno Modification to TCP's Fast Recovery Algorithm*：https://www.rfc-editor.org/rfc/rfc6582.html
- RFC 6928, *Increasing TCP's Initial Window*：https://www.rfc-editor.org/rfc/rfc6928.html
- RFC 8312, *CUBIC for Fast Long-Distance Networks*（已被 RFC 9438 取代）：https://www.rfc-editor.org/rfc/rfc8312.html
- RFC 9438, *CUBIC for Fast and Long-Distance Networks*：https://www.rfc-editor.org/rfc/rfc9438.html
- RFC 9406, *HyStart++: Modified Slow Start for TCP*：https://www.rfc-editor.org/rfc/rfc9406.html
- RFC 9000, *QUIC: A UDP-Based Multiplexed and Secure Transport*（§9.4 连接迁移）：https://www.rfc-editor.org/rfc/rfc9000.html
- RFC 9002, *QUIC Loss Detection and Congestion Control*：https://www.rfc-editor.org/rfc/rfc9002.html
- RFC 3168, *The Addition of Explicit Congestion Notification (ECN) to IP*：https://www.rfc-editor.org/rfc/rfc3168.html
- RFC 8289, *Controlled Delay Active Queue Management*：https://www.rfc-editor.org/rfc/rfc8289.html
- RFC 9330, *Low Latency, Low Loss, and Scalable Throughput (L4S) Internet Service: Architecture*：https://www.rfc-editor.org/rfc/rfc9330.html
- RFC 8257, *Data Center TCP (DCTCP)*：https://www.rfc-editor.org/rfc/rfc8257.html
- RFC 6817, *Low Extra Delay Background Transport (LEDBAT)*：https://www.rfc-editor.org/rfc/rfc6817.html
- RFC 9218, *Extensible Prioritization Scheme for HTTP*：https://www.rfc-editor.org/rfc/rfc9218.html
- RFC 8985, *The RACK-TLP Loss Detection Algorithm for TCP*：https://www.rfc-editor.org/rfc/rfc8985.html
- V. Jacobson, *Congestion Avoidance and Control*, SIGCOMM 1988：https://dl.acm.org/doi/10.1145/52324.52356
- N. Cardwell et al., *BBR: Congestion-Based Congestion Control*, ACM Queue, 2016：https://queue.acm.org/detail.cfm?id=3022184
- IETF CCWG, *BBR Congestion Control*（draft-ietf-ccwg-bbr）：https://datatracker.ietf.org/doc/draft-ietf-ccwg-bbr/
- Google BBR 参考实现：https://github.com/google/bbr
- Linux 源码 `net/ipv4/tcp_bbr.c`：https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/net/ipv4/tcp_bbr.c
- Linux 源码 `net/ipv4/tcp_cubic.c`：https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/net/ipv4/tcp_cubic.c
- Linux 内核文档 *IP Sysctl*：https://docs.kernel.org/networking/ip-sysctl.html

---

## 11. 附：一页速记

**三条主线**

1. **问题**：网络是共享资源，发送端看不到瓶颈，只能用 ACK/丢包/时延/ECN/模型推断容量；控制目标是「在途数据量」和「发送速率」。
2. **经典**：慢启动指数找 BDP → 拥塞避免 AIMD → 快重传省掉 RTO → 快恢复保住 ACK 时钟。Reno 在长肥管道上受 `1/(RTT*sqrt(p))` 限制。
3. **现代**：CUBIC 用时间三次函数换线性增长；BBR 用 BtlBw/RTprop 模型换丢包信号；QUIC 把 CC 搬进用户态。

**必记数字**

| 数字 | 含义 |
| --- | --- |
| 10 MSS | RFC 6928 初始窗口 |
| 3 dup ACK | 快重传阈值（启发式） |
| 0.5 | Reno 乘性减因子 |
| 0.7 | CUBIC 乘性减因子（Linux 用 717/1024） |
| 0.4 | CUBIC 的 C 常数 |
| 0.85 | CUBIC fast convergence 的 W_max 系数 |
| 2.885 / 0.346 | BBRv1 Startup / Drain pacing gain |
| 1.25 / 0.75 | BBRv1 ProbeBW 的 UP / DOWN |
| 2 | BBR cwnd_gain |
| 200 ms；10 s（v1）/ 5 s（v3 实现） | ProbeRTT 持续 / 触发间隔 |
| 2.77 / 0.5 | BBRv3 Startup / Drain pacing gain |
| 2% / 0.7 / 0.15 | BBRv3 丢包阈值 / beta / headroom |
| 9/8 RTT | QUIC time threshold |

**算法对比**

| 算法 | 信号 | 增窗 | 减窗 | 最适合 | 主要风险 |
| --- | --- | --- | --- | --- | --- |
| Reno | 丢包 | 每 RTT +1 MSS | 0.5 | 小 BDP、低丢包 | 长肥管道利用率低 |
| CUBIC | 丢包 | 时间三次函数 | 0.7 | 通用公网、高 BDP | 无线误判、深缓冲排队 |
| Vegas | 时延 | 按 diff 调整 | 按 diff 调整 | 低排队场景 | 混部被挤压 |
| BBRv1 | 模型 | pacing 跟随 BtlBw | 基本不因丢包减 | 随机丢包、长肥管道 | 公平性、浅缓冲 |
| BBRv3 | 模型 + 丢包/ECN | 同上 + inflight_hi | 2% 阈值、beta 0.7 | 生产公网 | 未入主线、仍非完全公平 |
| QUIC NewReno | 丢包 | 每 RTT +1 cwnd | 0.5 | QUIC 默认基线 | 同 Reno |

**命令速查**

```bash
sysctl net.ipv4.tcp_congestion_control
sysctl net.ipv4.tcp_available_congestion_control
sysctl -w net.ipv4.tcp_congestion_control=bbr
sysctl net.core.default_qdisc
tc qdisc show dev eth0
ss -tin dst 203.0.113.10
nstat -az TcpRetransSegs
```

**三句话记住这篇文档**

1. **拥塞控制 = 用间接信号估计网络容量，并决定在途数据量**；cwnd 猜网络，rwnd 报接收能力，实际发送取两者较小值。
2. **Reno/CUBIC 的时代假设是「丢包≈拥塞」**；CUBIC 用三次函数解决长肥管道的增窗速度，但没有解决无线误判和 bufferbloat。
3. **BBR 换成「带宽 × 时延」的模型**，在随机丢包和长肥管道上占优；代价是公平性和浅缓冲问题，BBRv3 在修但截至 2026 年 11 月仍未进 Linux 主线。

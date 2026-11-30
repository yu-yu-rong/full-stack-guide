# 时钟与顺序：从 Lamport 时钟到 TrueTime 与 HLC

> 一句话概括：分布式系统里没有全局时钟，「谁先发生」只能靠因果关系定义——Lamport 时钟把因果序压成一个标量，向量时钟把它展开成能识别并发的向量，TrueTime 用硬件把物理时钟误差压进毫秒级区间再「等过去」，HLC 则用「物理部分 + 逻辑计数器」在普通 NTP 机器上同时拿到因果序与近似物理时间；本文讲清这四代方案的机制、边界与工程代价。

预计阅读时间：大约 80 分钟

所属主题：[分布式系统常见面试题总结](summary.md)

本文以 Lamport《Time, Clocks, and the Ordering of Events in a Distributed System》（1978）、Spanner 论文（OSDI 2012）、HLC 论文（Kulkarni 等，2014）、CockroachDB / YugabyteDB 公开文档与 JDK 17+ 为基线。理论锚点用论文/官方文档（文末参考资料给出 URL 与章节锚点），代码锚点仅在可核实时使用；无法核验的口径会在文中明确说明。每个机制按「结论 → 机制 → 边界/代价 → 实践/追问」展开。

---

## 0. 阅读路线

| 读者 | 建议阅读 | 关注点 |
| --- | --- | --- |
| 初级（1 年内） | 1.1~1.5、2.1~2.2、3.1~3.3、7.1、8.1 | 时钟为什么会回拨、happens-before 是什么、Lamport 时钟怎么算、currentTimeMillis 与 nanoTime 别用错 |
| 中级（1~3 年） | 全部，重点 3.4~3.5、4、5.3~5.4、6.3~6.4、7.2~7.3 | 全序扩展、向量时钟与 Dynamo 冲突和解、commit wait 证明链、HLC 更新规则与数值推演、消息顺序工程 |
| 高级（3 年+） | 1.2~1.4、4.3~4.4、5.5~5.6、6.2、6.5~6.8、8.2~8.3、9 | 朴素 HLC 的无界漂移反例、ε 假设违反的后果、uncertainty restart、截断代价、回拨防御体系 |
| 选型/架构 | 5.5、6.7~6.8、7.4、8.2、9 | TrueTime vs HLC vs 向量时钟的取舍、「需要全局有序吗」、max offset 运维账 |

目录：

1. 为什么没有全局时钟
2. happens-before 与因果序
3. Lamport 逻辑时钟
4. 向量时钟
5. 物理时钟与 TrueTime（Spanner）
6. HLC（混合逻辑时钟）
7. 顺序性工程
8. 时钟回拨的工程影响清单
9. 高频追问集
10. 参考资料

---

## 1. 为什么没有全局时钟

### 1.1 石英晶振漂移：ppm 量级的「天生不准」

**结论**：每台机器的时钟靠石英晶振计时，晶振频率天生有偏差，两台机器即使同一时刻对时，之后也会以可观测的速度互相远离——「全局同一时刻」在物理上就不存在，只能靠同步协议不断逼近。

频率偏差用 **ppm（parts per million，百万分之一）** 度量。数值推演：

| 频率偏差 | 每天累积误差 | 说明 |
| --- | --- | --- |
| 1 ppm | 86400 s × 10⁻⁶ = **86.4 ms/天** | Lamport 1978 论文对「典型晶振时钟」的假设上界 κ ≤ 10⁻⁶（PC1 条件） |
| 10 ppm | 0.864 s/天 | 普通晶振常见量级（随温度变化） |
| 100 ppm | 8.64 s/天 | 劣质晶振或极端温度 |
| 200 µs/s（= 200 ppm） | 17.28 s/天 | Spanner TrueTime **保守应用**的最坏漂移率（论文 §3） |

两台机器各偏 ±20 ppm、方向相反时，相对漂移最坏 40 ppm ≈ **3.46 s/天**——不同步的话，一天之后两台机器的「现在」能差出 3 秒多。这就是为什么任何依赖跨机时间戳比较的系统都必须先回答「时钟误差上界是多少」。

**机制**：Lamport 论文把物理时钟的正确性拆成两个条件（原文 §Physical Clocks）：

- **PC1（走时速率）**：`|dCi(t)/dt − 1| < κ`，κ ≪ 1，典型晶振 κ ≤ 10⁻⁶；
- **PC2（互相同步）**：`|Ci(t) − Cj(t)| < ε`，任意两钟读数差小于 ε。

PC1 只保证「各自走得大致对」，PC2 才保证「彼此对得上」；两者都不天然成立，必须靠同步算法维持（论文给出了 ε = d(2κτ + ξ) 的同步定理，d 是通信图直径、τ 是消息间隔、ξ 是不可预测延迟上界）。

**边界/代价**：ppm 数字是量级估计，具体取决于晶振规格与温度；论文假设 κ ≤ 10⁻⁶ 是理想化口径，Spanner 按 200 µs/s 保守设防正说明真实硬件可能更差。**追问：为什么 TrueTime 不直接信晶振规格书？** 因为规格书给的是典型值不是保证值，TrueTime 把「最坏漂移」当成必须被监控和驱逐（evict）的运行时风险（见 5.2）。

### 1.2 NTP 校正：步进（step）vs 渐进（slew）

**结论**：NTP/chrony 校正时钟有两种动作——**slew（渐进）**微调走时频率让时钟慢慢追平，期间时间仍然单调向前；**step（步进）**直接把时钟拨到目标值，**可能向后跳**。时钟回拨的最常见来源就是 step。

**机制**：chrony 官方文档（chrony.conf(5)，4.6）原文：

> Normally chronyd will cause the system to gradually correct any time offset, by slowing down or speeding up the clock as required.

即默认 slew。只有偏移大到 slew 追不动时才值得 step，chrony 用 `makestep` 显式控制：

```text
makestep threshold limit
# 官方文档示例：
makestep 0.1 3
# 含义：偏移超过 0.1 秒就步进，但只允许在 chronyd 启动后的前 3 次时钟更新内步进；
# limit 为负数则取消次数限制。
```

文档同时给出一条重要的工程原则：

> On most systems it is desirable to step the system clock only on boot, before starting programs that rely on time advancing monotonically forwards.

**只在启动阶段、业务进程起来之前允许 step**——这正是「运行期禁止回拨」的运维落地方式。

数值推演：slew 靠调频追偏移，速度有限。假设调整率为 100 ppm，追平 1 秒偏移需要 1 s ÷ 10⁻⁴ = 10000 s ≈ **2.8 小时**。所以大偏移（开机时差几分钟）必须 step，小偏移（运行期几十毫秒）应该 slew——两者的分界就是 `makestep` 的 threshold。

**边界/代价**：slew 期间时钟读数与真实时间有持续偏差（频率被人为调快/调慢），对「时间戳必须精确等于真实时间」的场景（如 TrueTime 的 ε 预算）要计入；step 则直接破坏单调性。ntpd 同样有 step 阈值机制（偏移超过阈值直接步进），本文不引用其具体默认值（未逐字核验），以 chrony 文档口径为准。**实践**：数据库/发号器等对单调性敏感的节点，用 chrony 并把 `makestep` 限制在启动初期；监控 `chronyc tracking` 的 offset 与频率调整量。

### 1.3 闰秒：UTC 自己会「多出一秒」

**结论**：UTC 通过插入闰秒（23:59:60）对齐地球自转，而 POSIX 时间假设每天恒为 86400 秒、**无法表示 23:59:60**——闰秒时刻各系统的处理方式不一致，是历史上大规模故障的来源。

**机制与事实**：

- HLC 论文 §1.1 明确把闰秒与「POSIX 时间的非单调更新」列为物理时钟的两大 kink，并引用了 2012 年闰秒引发的故障潮（"leapocalypse"）；
- **leap smear（闰秒摊平）**：不插入跳变，而是把 1 秒摊到一个时间窗口里慢慢「多走」。Spanner 论文 §3 明确其时间纪元是「UNIX time with leap-second smearing」；CockroachDB 运维 FAQ 要求全集群使用**相同 smear 方式**的时间源（Google 与 Amazon 的时间源互相兼容，但与不做 smear 的默认 NTP pool 不兼容）；
- 2022 年第 27 届国际计量大会（CGPM）决议最迟到 2035 年停止插入闰秒（BIPM Resolution 4），但存量系统的 smear 口径差异仍会持续多年。

**边界/代价**：smear 期间「1 秒」的物理长度被拉长，不同 smear 实现（窗口长度、摊平曲线）互不兼容——**混用两种时间源等价于引入一个未知的时钟偏移**。这就是 CockroachDB FAQ 强调「要么全用 Google/Amazon 系，要么全不用」的原因。**追问：为什么混用 NTP pool 和 Google NTP 会出问题？** 一个在闰秒窗口内 smear、另一个不 smear（或 step），两边读数在窗口内最多差出接近 1 秒，远超 max offset 预算。

### 1.4 虚拟机时钟暂停

**结论**：VM 被宿主机暂停（热迁移、快照、超卖调度）期间，guest 时钟可能停走，恢复后一次性跳到正确时间——对 guest 里的程序来说，这是一次「时间空洞 + 前跳」。

**机制与真实案例**：CockroachDB 运维 FAQ 专门描述了 vMotion 场景：

> 使用 vMotion  suspend/迁移/恢复 VM 时，CockroachDB 可能短暂运行在「停滞的时钟」上，恢复后跳到正确时间；这个窗口内客户端可能读到 stale 数据并基于 stale 读写出数据。

官方给出两个对策：开启 `server.clock.forward_jump_check_enabled` 检测前跳告警；或用 `--clock-device` 指定 PTP 硬件时钟作为时间源（此时前跳是预期行为，不应再开前跳检查）。

**边界/代价**：单调时钟（CLOCK_MONOTONIC / `System.nanoTime`）在 VM 暂停期间是否计入，取决于虚拟化时钟源（kvm-clock、PTP 等）的实现，**不要假设暂停期间单调钟一定流逝**；跨机比较时间戳时，VM 暂停造成的偏移与晶振漂移是同一类问题。**实践**：云上数据库节点优先使用云厂商的硬件时间源（Amazon Time Sync / PTP、GCP 内部 NTP），并关闭宿主机与 guest 两套时间同步互相打架的配置（FAQ 明确：一台 VM 上不要跑两个时钟同步服务）。

### 1.5 Java：currentTimeMillis vs nanoTime

**结论**：`System.currentTimeMillis()` 是**墙钟**（可被 NTP/手动调时回拨），只用于「表示时刻」；`System.nanoTime()` 是**单调钟**（与墙钟无关、原点任意），只用于「测量本机时间间隔」，**不能跨 JVM/跨机比较**。

JDK 17 官方 javadoc 原文（java.lang.System）：

| 方法 | 关键原文 | 含义 |
| --- | --- | --- |
| `currentTimeMillis()` | "the difference, measured in milliseconds, between the current time and midnight, January 1, 1970 UTC"；"the granularity of the value depends on the underlying operating system and may be larger" | Unix 纪元毫秒；粒度依赖 OS，可能几十毫秒才跳一格 |
| `nanoTime()` | "can only be used to measure elapsed time and is not related to any other notion of system or wall-clock time"；"some fixed but arbitrary origin time (perhaps in the future, so values may be negative)"；"other virtual machine instances are likely to use a different origin" | 与墙钟无关；原点任意甚至可能为负；**不同 JVM 原点不同** |
| `nanoTime()` | "The values returned by this method become meaningful only when the difference between two such values, obtained within the same instance of a Java virtual machine, is computed" | 只有同一 JVM 内做差才有意义 |
| `nanoTime()` | "Differences in successive calls that span greater than approximately 292 years (2^63 nanoseconds) will not correctly compute elapsed time due to numerical overflow" | 292 年溢出；比较超时要用差值形式 |

**误用示例**：

```java
// ❌ 误用 1：用墙钟测耗时——NTP 回拨时 elapsed 为负，监控曲线出现「负耗时」
long start = System.currentTimeMillis();
doWork();
long cost = System.currentTimeMillis() - start;   // 可能 < 0

// ❌ 误用 2：跨机比较 nanoTime——两台机器的原点毫无关系，差值是随机数
long t1 = nodeA.nanoTime();   // 通过 RPC 传过来
long t2 = System.nanoTime();
boolean after = t2 > t1;      // 无意义

// ❌ 误用 3：拿 nanoTime 当业务时间戳/ID 成分——它不是「时刻」，重启后原点还会变
long id = System.nanoTime();
```

**正确写法**（javadoc 官方示例口径）：

```java
// ✅ 测耗时：单调钟 + 差值
long start = System.nanoTime();
doWork();
long elapsedNanos = System.nanoTime() - start;

// ✅ 超时判断：用差值比较，避免 start + timeout 溢出
if (System.nanoTime() - start >= timeoutNanos) { /* 超时 */ }

// ✅ 表示时刻（日志时间、业务创建时间）：墙钟，但要接受它可能回拨（见第 8 章防御）
long createdAt = System.currentTimeMillis();
```

**边界/代价**：`nanoTime` 提供纳秒**精度**但不保证纳秒**分辨率**（javadoc："provides nanosecond precision, but not necessarily nanosecond resolution"），分辨率至少不差于 `currentTimeMillis`；它不受 NTP 调时影响，但 VM 暂停的影响见 1.4。**追问：为什么 JDK 不把 nanoTime 也定义成纪元时间？** 因为单调性与「对齐 UTC」在物理上冲突（对齐就要允许回拨），JDK 把两个语义拆成两个 API，选择权交给调用方。

### 1.6 时钟回拨的真实来源小结

| 来源 | 方向 | 量级 | 典型场景 |
| --- | --- | --- | --- |
| NTP/chrony step | 可前可后 | 毫秒~秒级 | 运行期大偏移校正、手动 `date -s` |
| 闰秒处理不一致 | 可前可后 | ≤ 1 s | 混用 smear 与不 smear 的时间源 |
| VM 暂停/热迁移恢复 | 先前跳（暂停期间停走） | 秒~分钟级 | vMotion、快照恢复 |
| 晶振漂移累积 | 双向 | ppm × 时间 | 长期不同步的节点 |
| 硬件/驱动故障 | 任意 | 任意 | 坏晶振、TSC 不稳定（TrueTime 会驱逐此类机器） |

**这张表是第 8 章工程影响清单的「病因学」**：每一类工程事故都能对回这里的一个来源。

---

## 2. happens-before 与因果序

### 2.1 Lamport 的定义：不依赖物理时钟的「先发生」

**结论**：Lamport 1978 的核心洞察是——**「a 先于 b 发生」应该用「a 能否因果影响 b」来定义，而不是用物理时间**。这样得到的 happens-before（记作 →）是一个**偏序**：有些事件对根本不可比。

论文原文定义（§The Partial Ordering）：→ 是满足以下三条的**最小关系**：

1. **同进程程序序**：a、b 是同一进程的事件且 a 在 b 之前，则 a → b；
2. **消息传递**：a 是某消息的发送事件，b 是同一消息的接收事件，则 a → b；
3. **传递性**：a → b 且 b → c，则 a → c。

若 a ↛ b 且 b ↛ a，称 a 与 b **并发**（concurrent，记作 a ∥ b）。论文特别强调：→ 是**反自反偏序**（a ↛ a），且「a → b 意味着 a 可能因果影响 b；两个事件并发意味着谁也无法因果影响谁」。

```mermaid
sequenceDiagram
    participant P as 进程 P
    participant Q as 进程 Q
    participant R as 进程 R
    Note over P: p1
    P->>Q: m1（p2 发送 → q1 接收）
    Note over Q: q2
    Q->>R: m2（q3 发送 → r1 接收）
    Note over R: r2
    Note over P: p3（与 q2、r1、r2 并发）
```

图中：p1 → r2（沿 p1 → p2 → q1 → q2 → q3 → r1 → r2 传递）；但 p3 与 q2 之间没有任何「沿进程线向前 + 沿消息线」的路径，所以 p3 ∥ q2——**即使画图时把 q2 画得比 p3「早」，系统内部也无法知道这一点**。

### 2.2 并发事件不可比：「谁先发生」有时是伪问题

**结论**：对并发事件问「谁先发生」，在系统内部没有答案——任何回答都是任意的。论文原文举的例子：图上 q3 的物理时间早于 p3，但「进程 P 在 p4（收到消息）之前，至多只能知道 Q **打算**在 q3 做什么」。

**机制**：这不是测量精度问题，而是**信息论意义上的不可知**：没有消息（或任何因果链）把 q3 的信息带到 p3 所在进程，p3 就不可能「知道」q3。相对论 analogy 是论文自己点的：这与时空中「类空间隔的事件对没有绝对先后」同构。

**边界/代价**：工程上最常见的错误是拿两台机器的墙钟时间戳给并发事件排序，然后把这个排序当成「事实」——它只是「某个时钟读数下的任意全序」，时钟一漂移排序就翻车（第 8 章）。**实践**：先问「这两个事件有因果链吗」，再决定要不要排序、用什么排序。

### 2.3 因果序为什么是「能达成的最强序之一」

**结论**：在异步分布式系统里（不假设时钟同步、不假设消息延迟上界），**因果序是仅凭系统内部事件就能确定的最强顺序**；想再强（尊重真实时间先后），就必须引入外部信息——要么用户显式传递顺序，要么引入有误差上界的物理时钟。

**机制**：论文 §Anomalous Behavior 给了经典反例：用户在电脑 A 上发出请求 A，然后**打电话**让朋友在电脑 B 上发出请求 B。真实世界里 A 先于 B（A →_外部 B），但电话是系统外通道，系统内 A ∥ B，逻辑时钟完全可能给 B 更小的时间戳。论文给出两条出路：

1. **显式引入外部顺序信息**：把 A 的时间戳 TA 通过电话告诉朋友，B 请求时声明「必须晚于 TA」——把因果链补进系统；
2. **Strong Clock Condition**：构造满足「外部因果也保序」的物理时钟系统——这正是 TrueTime 走的路（第 5 章）。

**边界/代价**：因果序之上的一致性模型（线性一致、外部一致性/严格可串行化）都需要额外假设（真实时间约束、时钟误差上界），代价是延迟或硬件——完整谱系见 [CAP 与一致性模型](cap-and-consistency-models.md)。**追问：因果一致性为什么在跨地域系统里流行？** 因为它不需要全局协调就能保证「有因果依赖的操作不乱序」，而并发操作本来就允许任意顺序——用最小的协调代价换到了业务真正需要的顺序保证（COPS、Dynamo 的向量时钟都是这一思路）。

---

## 3. Lamport 逻辑时钟

### 3.1 Clock Condition 与三条规则

**结论**：Lamport 时钟是一个**纯计数器**，与物理时间无关；它保证「因果在前的事件，时间戳一定更小」（Clock Condition），代价是逆命题不成立。

论文的正确性条件（§Logical Clocks）：

> **Clock Condition**：对任意事件 a、b，若 a → b，则 C(a) < C(b)。

实现只需两条规则（原文 IR1/IR2，工程上常拆成三条表述）：

| 规则 | 原文 | 工程表述 |
| --- | --- | --- |
| IR1 | "Each process Pi increments Ci between any two successive events" | **本地事件（含发送）前，计数器 +1** |
| IR2(a) | "the message m contains a timestamp Tm = Ci(a)" | **发送消息时带上当前时间戳** |
| IR2(b) | "Upon receiving a message m, process Pj sets Cj greater than or equal to its present value and greater than Tm" | **接收时取 max(本地, Tm) + 1** |

```text
本地/发送事件 e：  C = C + 1；若是发送，消息携带 Tm = C
接收事件（消息 m）：C = max(C, Tm) + 1
```

**机制**：IR1 保证同进程事件严格递增（条件 C1），IR2 保证消息线「跨过至少一条刻度线」（条件 C2），两者合起来推出 Clock Condition。论文用「刻度线（tick line）」的几何图像解释：每条消息线必须穿过一条刻度线，因果链上的事件因此被刻度线严格分开。

### 3.2 数值推演

三进程 P1/P2/P3，初始计数器均为 0：

```mermaid
sequenceDiagram
    participant P1
    participant P2
    participant P3
    Note over P1: a1 本地 C1=1
    Note over P2: b1 本地 C2=1
    Note over P3: c1 本地 C3=1
    Note over P3: c2 本地 C3=2
    P1->>P2: m1（a2 发送 C1=2，Tm=2）
    Note over P2: b2 接收 C2=max(1,2)+1=3
    Note over P1: a3 本地 C1=3
    P2->>P3: m2（b3 发送 C2=4，Tm=4）
    Note over P3: c3 接收 C3=max(2,4)+1=5
    Note over P2: b4 本地 C2=5
    P3->>P1: m3（c4 发送 C3=6，Tm=6）
    Note over P1: a4 接收 C1=max(3,6)+1=7
```

| 事件 | 进程 | 时间戳 | 说明 |
| --- | --- | --- | --- |
| a1 / b1 / c1 | P1 / P2 / P3 | 1 / 1 / 1 | 三个并发事件拿到**相同**时间戳 |
| a2 → b2 | P1 → P2 | 2 < 3 | 发送→接收，max+1 生效 |
| b3 → c3 | P2 → P3 | 4 < 5 | 同上 |
| c4 → a4 | P3 → P1 | 6 < 7 | 同上 |
| a2 → a4 | P1 内传递 | 2 < 7 | 传递性：a2 → b2 → b3 → c3 → c4 → a4 |
| c2 ∥ a3 | P3 / P1 | 2 < 3 | **时间戳小，却没有因果关系**（见 3.3） |
| b4 ∥ c3 | P2 / P3 | 5 = 5 | 并发且同值，全序扩展靠进程 ID 打破平局 |

### 3.3 性质：单向蕴含，逆命题不成立

**结论**：`a → b ⇒ C(a) < C(b)` 成立；**`C(a) < C(b) ⇒ a → b` 不成立**。Lamport 时钟只能「证有因果」，不能「证无因果」，也不能识别并发。

**机制**：论文原文直接论证了逆命题为何不可能成立：若逆命题成立，则任意两个并发事件必须时间戳相同（否则小的一方就被判定为「因果在前」）；但图中 p2、p3 都与 q3 并发，若它们都与 q3 同值，又与 p2 → p3（同进程递增）矛盾。上表的 c2（C=2）与 a3（C=3）就是活例：2 < 3，但 c2 ∥ a3。

**边界/代价**：这意味着拿 Lamport 时间戳做「冲突检测」是错的——两个并发写可能拿到不同时间戳，被误判为有先后（LWW 丢更新）；也可能拿到相同时间戳，需要额外手段区分。要**双向**刻画因果（`a → b ⇔ V(a) < V(b)`），必须上向量时钟（第 4 章）。**追问：Lamport 时间戳相等能说明什么？** 只能说明两事件**不是**因果相关（因果相关必严格递增），即相等 ⇒ 并发；但并发不一定相等（c2 与 a3）。

### 3.4 全序扩展：进程 ID 打破平局

**结论**：在 Lamport 时钟之上加一条「时间戳相同时按进程 ID 排序」，就把偏序补成了**全序**（论文记作 ⇒），且保持「a → b ⇒ a ⇒ b」。

论文定义（§Ordering the Events Totally）：a 在 Pi、b 在 Pj，则 a ⇒ b 当且仅当：

1. Ci(a) < Cj(b)；或
2. Ci(a) = Cj(b) 且 Pi < Pj（进程间任意一个固定的全序）。

上表中 b1（P2, 1）与 c1（P3, 1）：同值，P2 < P3，故 b1 ⇒ c1。注意论文的两个重要提醒：

- **全序不唯一**：不同的合法时钟实现给出不同的 ⇒；「只有偏序是由事件系统唯一确定的」；
- **全序是手段不是目的**：论文用它解分布式互斥——每个进程维护请求队列，按 ⇒ 排序，当「自己的请求排最前 **且** 已收到所有其他进程时间戳更晚的消息」时获得资源。这本质上是**状态机复制**的雏形：所有进程按同一全序执行同一命令序列。

**边界/代价**：全序扩展没有增加任何因果信息，只是把并发事件**任意**排了个序；它依然不能消除 2.3 的「外部因果异常」（打电话例子）。共识协议（Raft/Paxos）提供的全序是另一条路：用多数派通信把顺序「定死」，代价是延迟与可用性，见 [共识与 Raft](consensus-and-raft.md)。**实践**：Lamport 全序适合「需要一个确定性的仲裁顺序」的场景（如分布式锁的公平排队），不适合「需要反映真实先后」的场景。

### 3.5 局限小结

| 局限 | 后果 | 出路 |
| --- | --- | --- |
| 单向蕴含 | 不能检测并发/冲突 | 向量时钟（第 4 章） |
| 与物理时间无关 | 无法按「真实时间」查询、做快照 | HLC / TrueTime（第 5、6 章） |
| 只捕获系统内因果 | 外部因果（打电话）漏掉 | 显式传递顺序信息，或 Strong Clock Condition |
| 计数器无界增长 | 长期运行数值膨胀（工程上 64 位足够） | 不是实际瓶颈 |

---

## 4. 向量时钟

### 4.1 结构与规则

**结论**：向量时钟（Vector Clock，Fidge/Mattern 1988，HLC 论文引用 [7][19]）给**每个进程一个分量**，用「逐分量取 max」合并知识，从而能**双向**刻画因果：`a → b ⇔ V(a) < V(b)`。

每个进程维护长度 N 的向量 V（N 为进程数），规则：

```text
本地/发送事件：V[自己] += 1；发送时消息携带整个 V
接收事件（消息 m 携带 Vm）：
    对每个分量 i：V[i] = max(V[i], Vm[i])   // 合并对方知道的所有知识
    V[自己] += 1
```

**机制**：V[i] = k 的含义是「本进程知道进程 i 已经发生了第 k 个事件」。合并取 max 就是「把对方的知识面并进自己的知识面」，因此向量保留了**每个进程各自的进度**，而不是像 Lamport 那样压成一个标量——信息没有丢，这是能识别并发的根源。

### 4.2 比较规则与数值推演

比较规则（逐分量）：

| 关系 | 判定 | 含义 |
| --- | --- | --- |
| V(a) ≤ V(b) 且至少一个分量严格 < | a → b | a 因果在前 |
| V(a) = V(b) | 同一事件（或等价知识状态） | — |
| 其余（互有大小） | a ∥ b | **并发，需要冲突处理** |

三进程 A/B/C，向量按 [A, B, C] 排列：

```mermaid
sequenceDiagram
    participant A
    participant B
    participant C
    Note over A: a1 本地 [1,0,0]
    Note over B: b1 本地 [0,1,0]
    A->>B: m1（a2 发送 [2,0,0]）
    Note over B: b2 接收 max([0,1,0],[2,0,0])+自己 → [2,2,0]
    Note over C: c1 本地 [0,0,1]
    B->>C: m2（b3 发送 [2,3,0]）
    Note over C: c2 接收 max([0,0,1],[2,3,0])+自己 → [2,3,2]
    Note over A: a3 本地 [3,0,0]
```

| 比较 | 向量 | 逐分量 | 结论 |
| --- | --- | --- | --- |
| a2 vs b2 | [2,0,0] vs [2,2,0] | ≤ 且 B 分量 0 < 2 | a2 → b2 ✓ |
| a1 vs b2 | [1,0,0] vs [2,2,0] | ≤ 且严格 | a1 → b2（传递）✓ |
| b1 vs a1 | [0,1,0] vs [1,0,0] | 互有大小 | **并发** |
| a3 vs c2 | [3,0,0] vs [2,3,2] | A 分量 3 > 2，B/C 分量 0 < 3/2 | **并发**（Lamport 标量在这里会给出 3 > 2 的假先后） |

### 4.3 Dynamo：用向量时钟检测冲突版本（siblings）

**结论**：Dynamo（SOSP 2007）把向量时钟用作**对象版本向量**：每个对象的每个版本挂一个 (node, counter) 列表；读时若多个版本的向量互不支配，就是冲突版本（siblings），返回给客户端做**语义和解**（semantic reconciliation）。

**机制**（论文 §4.4 原文口径）：

- `put(key, context, object)` 必须带上先前读到的 context（内含向量时钟），声明「我在更新哪个版本」；
- 若第一个时钟的所有分量 ≤ 第二个时钟的对应分量，则前者是后者的祖先，**可以遗忘**（syntactic reconciliation，系统自动完成）；
- 否则两个版本在并行分支上，**都保留**，读时一并返回，由客户端合并后写回（带合并后的 context），分支坍缩为一个新版本。

论文 Figure 3 的完整推演（Sx/Sy/Sz 是协调写入的节点）：

| 版本 | 向量时钟 | 说明 |
| --- | --- | --- |
| D1 | [(Sx,1)] | 客户端首次写入，Sx 协调 |
| D2 | [(Sx,2)] | 同一客户端更新，仍 Sx 协调；D2 支配 D1，D1 可被覆盖 |
| D3 | [(Sx,2),(Sy,1)] | 客户端基于 D2 更新，换 Sy 协调 |
| D4 | [(Sx,2),(Sz,1)] | **另一客户端**也基于 D2 更新，Sz 协调 → D3 与 D4 互不支配，**冲突** |
| 读 context | [(Sx,2),(Sy,1),(Sz,1)] | 客户端读到 D3、D4 两个 siblings，context 是两者时钟的并 |
| D5 | [(Sx,3),(Sy,1),(Sz,1)] | 客户端合并（如购物车取并集）后写回，Sx 协调，分支坍缩 |

**边界/代价**：购物车「加商品」永不丢失，但**已删除的商品可能复活**（论文明说）——因为合并语义是「取并集」，删除信息在并发分支里被对方的旧状态覆盖。这是「永远可写」换来的业务代价，必须由应用层和解逻辑兜底。Dynamo 也支持 LWW（last-write-wins）模式给会话类数据用——那本质是放弃冲突检测、信任物理时间戳，时钟漂移时丢更新（见 7.3）。一致性取舍的完整谱系见 [CAP 与一致性模型](cap-and-consistency-models.md)，Dynamo 的一致性哈希分区见 [一致性哈希与分片](consistent-hashing-and-sharding.md)。

### 4.4 代价：O(N) 空间与节点膨胀

**结论**：向量时钟的致命代价是**空间随「协调过写入的节点数」线性增长**，且节点频繁进出时向量不断膨胀。

**机制**：每个版本都要挂一个 (node, counter) 列表；正常情况写入由 preference list 头部 N 个节点协调，向量很小；但网络分区/多节点故障时，写入会落到列表之外的节点（sloppy quorum + hinted handoff），新节点不断加入向量。

**Dynamo 的截断策略**（论文 §4.4 原文）：

> 每个 (node, counter) 对附带一个时间戳，记录该节点最后一次更新此对象的时间；当向量中的对数达到阈值（**原文举例 say 10**），**移除最旧的一对**。

注意「10」是论文的举例口径（"say 10"），不是硬编码常数。截断的代价论文也直说了：

> 截断会导致和解低效——后代关系无法被准确推导。不过这个问题在生产中未曾浮现，因此未被深入研究。

**边界/代价**：截断后可能把「其实是祖先」的版本误判为冲突（假冲突），客户端多做一次合并；极端情况下丢失因果信息。这是「O(N) 空间不可接受」与「因果信息完整性」之间的工程折中。**追问：为什么 HLC 能省掉这个代价？** 因为 HLC 放弃了「识别并发」这个能力，只保留单向因果 + 物理近似，用 O(1) 空间换掉了逐节点知识（见 6.7 对照表）。

---

## 5. 物理时钟与 TrueTime（Spanner）

### 5.1 TrueTime API：返回区间，而不是点

**结论**：TrueTime 的核心创新不是「时钟更准」，而是**把不确定性显式暴露给上层**——`TT.now()` 返回一个**保证包含绝对时间**的区间 `[earliest, latest]`，上层算法可以围绕区间做正确性推理。

Spanner 论文 §3 的 API 表（原文 Table 1）：

| 方法 | 返回 | 语义 |
| --- | --- | --- |
| `TT.now()` | `TTinterval: [earliest, latest]` | 区间保证包含调用时刻的绝对时间：`tt.earliest ≤ t_abs(e_now) ≤ tt.latest` |
| `TT.after(t)` | bool | t **确定**已经过去 |
| `TT.before(t)` | bool | t **确定**还没到 |

定义瞬时误差界 ε 为区间宽度的一半。时间纪元是「带闰秒 smear 的 UNIX 时间」（见 1.3）。

**机制**：普通 `time()` 给你一个点，却不告诉你误差——你无法区分「准」和「看起来准」。TrueTime 把误差变成一等公民，于是「等不确定性过去」成为可实现的正确性手段（5.3）。

### 5.2 实现：GPS + 原子钟，ε 典型 1~7ms

**结论**：TrueTime 用**两种失效模式不相关**的时间源（GPS 与原子钟）+ 多 master 交叉校验，把 ε 压在毫秒级；ε 不是常数，而是随轮询周期锯齿变化。

论文 §3 的实现要点与数值（全部原文口径）：

| 组件/参数 | 事实 |
| --- | --- |
| time master | 每数据中心一组；**多数配 GPS 接收器**（专用天线、物理分散部署防干扰/欺骗），其余配原子钟（称 **Armageddon master**，成本与 GPS master 同量级） |
| 为什么要两种源 | GPS 失效模式：天线/接收器故障、无线电干扰、闰秒处理错误、欺骗、系统 outage；原子钟失效与 GPS 不相关，但长期会因频率误差漂移 |
| timeslave daemon | 每台机器一个，轮询**多个** master（近处 GPS + 远处 GPS + 若干 Armageddon），用 **Marzullo 算法变体**检测并拒绝「说谎者」 |
| 漂移设防 | 按**最坏情况**保守应用本地晶振漂移：当前应用漂移率 **200 µs/s**；频率偏移超界的机器被**驱逐** |
| 轮询间隔 | **30 秒** |
| ε 形态 | 锯齿函数：每次轮询后回落，随后按漂移率爬升；**约 1~7 ms** 之间变化，**平均 ε̄ = 4 ms** |
| 锯齿构成 | 30 s × 200 µs/s = 0~6 ms 本地漂移 + **1 ms** 与 master 的通信延迟 |
| 异常 | time master 不可用会引起数据中心级 ε 上涨；过载机器/网络引起局部 ε 尖峰 |

论文 §5.3 还给了一个有趣的可靠性数据：机器统计显示**坏 CPU 的概率是坏时钟的 6 倍**——时钟问题相对硬件问题极其罕见，这是 Google 敢把正确性押在 ε 假设上的经验依据。

**边界/代价**：ε 是**工程保证**而非数学定理——它依赖「晶振漂移不超 200 µs/s」「master 多数诚实」「通信延迟有界」等假设，任何一个被破坏（如 5.6）都会让上层正确性失效。论文 §7 展望：把 ε 压到 1 ms 以下「没有不可逾越的障碍」（缩短轮询间隔、更好的晶振、更快的网络）。

### 5.3 commit wait：用等待换外部一致性

**结论**：Spanner 的**外部一致性（external consistency）**——「若 T1 在真实时间上先提交、T2 后开始，则 T1 的提交时间戳 < T2 的」——靠两条规则实现：**Start**（时间戳取 `TT.now().latest`）+ **Commit Wait**（提交可见前等到 `TT.after(s)` 为真）。

先澄清术语（高频混淆点）：Spanner 论文原话是 "external consistency (or equivalently, linearizability)"；HLC 论文 §6.3 则称之为 "external consistency (a.k.a, strict serializability)"。准确的口径是：**Spanner 在跨对象事务语境下的外部一致性 ≈ 严格可串行化（可串行化 + 实时顺序）**——单对象线性一致只约束一个 key/寄存器，跨对象事务的对应物是严格可串行化；论文把 external consistency 直接写作 ≡ linearizability，是沿用 Herlihy & Wing 的术语。详见 [CAP 与一致性模型](cap-and-consistency-models.md)。

**机制**（论文 §4.1.2，两条规则原文口径）：

- **Start**：协调者 leader 为事务 Ti 选提交时间戳 si，**不小于** commit 请求到达后计算的 `TT.now().latest`；
- **Commit Wait**：协调者 leader 保证客户端在 `TT.after(si)` 为真之前**看不到** Ti 提交的任何数据。这保证 si < T1 的绝对提交时间。

正确性证明链（论文原文，四步传递）：

```text
s1 < t_abs(e1_commit)      （commit wait：时间戳小于绝对提交时刻）
t_abs(e1_commit) < t_abs(e2_start)   （前提：T1 先提交，T2 后开始）
t_abs(e2_start) ≤ t_abs(e2_server)   （因果：开始不晚于 commit 请求到达）
t_abs(e2_server) ≤ s2      （start 规则：s2 ≥ 到达后的 TT.now().latest）
⇒ s1 < s2                  （传递性）
```

```mermaid
sequenceDiagram
    participant C1 as 客户端 1
    participant L as Coordinator Leader
    participant TT as TrueTime
    participant C2 as 客户端 2
    C1->>L: commit 请求到达（e_server）
    L->>TT: TT.now()
    TT-->>L: [t−ε, t+ε]
    Note over L: Start：s1 = latest = t+ε
    Note over L: Paxos 写 commit 记录（与等待重叠）
    loop Commit Wait
        L->>TT: TT.after(s1)?
    end
    Note over L: 绝对时间 > s1 才放行<br/>期望等待 ≥ 2ε
    L-->>C1: 提交成功
    C2->>L: T2 开始（真实时间晚于 T1 提交）
    Note over L: s2 ≥ TT.now().latest > s1 ✓
```

**数值推演**（取平均 ε = 4 ms）：设 commit 请求到达时绝对时间为 100.000 s，`TT.now()` 返回 [99.996, 100.004]。Start 取 s1 = 100.004。Commit wait 要等到绝对时间 > 100.004，即约 100.008 才放行——**等待 ≈ 8 ms = 2ε**。此后 T2 在 100.010 开始，其 s2 ≥ 100.010 > s1，外部一致性成立。论文原文：「因为 s 基于 `TT.now().latest` 选取、又要等到它确定成为过去，**期望等待至少 2ε**；这个等待通常与 Paxos 通信重叠」。

### 5.4 性能代价：论文实测

论文 §5.1 微基准（Table 3，单副本、4KB 读写、内存命中）：

| 配置 | 写延迟 | 写吞吐 |
| --- | --- | --- |
| 1 副本，**关闭** commit wait（1D） | 9.4 ± 0.6 ms | 4.0 Kops/s |
| 1 副本，正常 commit wait | 14.4 ± 1.0 ms | 4.1 Kops/s |

即 commit wait 约贡献 **5 ms** 写延迟（与 2ε̄ = 8 ms 同量级，部分与 Paxos ~9 ms 重叠）；副本数增加时延迟基本不变（Paxos 并行）。**结论**：ε 每缩小 1 ms，每次提交省约 2 ms——这就是 Google 愿意为 GPS/原子钟买单的原因，也是「不确定性区间是性能旋钮」的由来。

### 5.5 为什么普通 NTP 做不到

**结论**：NTP 的误差**没有可证明的上界**——它可能几十毫秒，也可能因路由不对称、网络拥塞突然上百毫秒；把 commit wait 建立在「NTP 大概挺准」上，正确性就是概率性的。

数值对照（均为可核验口径）：

| 口径 | 数值 | 出处 |
| --- | --- | --- |
| TrueTime ε 上界 | 典型 1~7 ms | Spanner 论文 §3 |
| NTP 公网典型 | 几十毫秒；LAN 理想条件 ~1 ms；路由不对称/拥塞时 **100 ms+** | HLC 论文 §1.1 |
| NTP 工程估计 | **100~250 ms** | CockroachDB 博客《Living Without Atomic Clocks》 |

若按 NTP 的 250 ms 做 commit wait，每次提交要等 ~500 ms——吞吐直接崩掉。所以只有两条路：**要么把误差压小（TrueTime 硬件路线），要么不等待、改用读时重试（CockroachDB 路线，见 6.5）**。CockroachDB 博客原话：「wait out the uncertainty 这个想法本身不依赖原子钟——在任何系统里等过最大时钟偏移都能拿到线性一致；早期 CockroachDB 有个隐藏 `--linearizable` 开关就是这么干的，后来因测试不足移除了」。

### 5.6 边界：ε 假设违反时会怎样

- **time master 故障/维护**：论文 §5.3 实测，某数据中心 2 台 master 例行维护导致 ε 出现约 1 小时的上涨——ε 是动态的，监控必须覆盖；
- **坏晶振**：漂移超 200 µs/s 的机器被驱逐；若驱逐机制失效，commit wait 的等待不足以覆盖真实误差，外部一致性被破坏；
- **闰秒口径不一致**：见 1.3，等价于引入未知偏移；
- **本质**：Spanner 的正确性是**条件正确性**——「只要 ε 假设成立，外部一致性成立」。这与 Raft 的「只要多数派存活」是同一种工程哲学：把正确性押在一个可监控、可运维的假设上。

**追问：Spanner 为什么不用向量时钟？** 向量时钟给不了「尊重真实时间」的全局时间戳（无法做全局一致快照读、原子 schema 变更），且 O(N) 空间在全球规模不可接受；TrueTime 用硬件把物理时间变成可用的全局坐标。分布式事务侧的完整机制见 [分布式事务](distributed-transactions.md)。

---

## 6. HLC（混合逻辑时钟）

### 6.1 动机：四代方案各缺一块

HLC 论文（Kulkarni、Demirbas 等，2014；OPODIS 2014 / Buffalo 技术报告 2014-04）§1.1 的对比：

| 方案 | 优点 | 致命短板 |
| --- | --- | --- |
| Lamport 时钟（LC） | 因果保序、O(1) | 与物理时间无关，无法按真实时间查询；假设无系统外通道 |
| 向量时钟（VC） | 双向因果、识别并发 | **O(N) 空间**，节点数膨胀 |
| 物理时间（PT/NTP） | 接近真实时间、O(1) | 不确定性区间重叠时无法排序；闰秒/非单调更新 |
| TrueTime（TT） | 有界误差、外部一致性 | 需要专用硬件与定制同步协议（公有云租的机器做不到）；commit wait 限制写吞吐 |

**HLC 的目标**（论文 §3.1 问题陈述，四条）：

1. `e hb f ⇒ l.e < l.f`（单向因果，同 LC）；
2. 时间戳空间 **O(1) 个整数**；
3. 表示空间有界（不随运行无限增长）；
4. `|l.e − pt.e|` 有界（**接近物理时间**，可替代 PT 做快照读）。

### 6.2 朴素算法为什么不行：无界漂移反例

**结论**：把 Lamport 规则直接叠加物理时钟（「取 max 再 +1」）会让逻辑部分**无限远离**物理时间——必须把「物理推进」与「因果推进」拆成两个分量。

朴素算法（论文 Figure 3）：

```text
发送/本地事件：l.j = max(l.j + 1, pt.j)
接收事件：    l.j = max(l.j + 1, l.m + 1, pt.j)
```

它满足因果与 O(1)，但论文 Figure 4 给出反例：节点 1/2/3 之间形成消息循环，每绕一圈 l 就 +1，而物理时钟几乎没走——**l − pt 无界增长**。根因：l 同时承担「已知的最大物理时间」和「因果递增计数」两个职责，信息混在一起，**找不到一个安全的重置点**（重置 l 可能破坏因果保序）。

### 6.3 HLC 规则：⟨l, c⟩ 二元组

**结论**：HLC 时间戳是 **⟨l, c⟩ 二元组**（论文口径）：l 记录「已知的最大物理时间」，c 是「l 相同时的因果计数器」；节点另有一个**只读**的物理时钟 pt（HLC 是 NTP 之上的 superposition，只读不改）。有些资料把 (pt, l, c) 合称三元组，但 pt 不是时间戳的组成部分——时间戳本身只有两个整数。

论文 Figure 5 的完整规则（node j，初始 l = c = 0）：

```text
发送/本地事件：
    l' = l
    l  = max(l', pt.j)
    if l == l' : c = c + 1      // 物理没追上，因果递增
    else       : c = 0          // 物理推进了，计数器重置
    时间戳 = ⟨l, c⟩

接收事件（消息 m 携带 ⟨l.m, c.m⟩）：
    l' = l
    l  = max(l', l.m, pt.j)
    if l == l' == l.m : c = max(c, c.m) + 1   // 三方同值：合并因果计数
    elif l == l'      : c = c + 1             // 本地 l 最大
    elif l == l.m     : c = c.m + 1           // 消息 l 最大
    else              : c = 0                 // 物理时钟最大：重置
    时间戳 = ⟨l, c⟩
```

比较按**字典序**：⟨l1, c1⟩ < ⟨l2, c2⟩ 当且仅当 l1 < l2，或 l1 = l2 且 c1 < c2。

**数值推演**：节点 A 的 pt = 100 起步，节点 B 的 pt = 90 起步（B 慢 10 ms，在 ε 假设内）：

| 步骤 | 节点 | pt | 计算 | HLC |
| --- | --- | --- | --- | --- |
| e1 发送 m1 | A | 100 | l=max(0,100)=100 ≠ l'=0 → c=0 | ⟨100, 0⟩ |
| e2 接收 m1 | B | 90 | l=max(0,100,90)=100；l==l.m 但 ≠l' → c=c.m+1=1 | ⟨100, 1⟩ |
| e3 本地 | B | 90 | l=max(100,90)=100 == l' → c=2 | ⟨100, 2⟩ |
| e4 发送 m2 | B | 91 | l=100 == l' → c=3 | ⟨100, 3⟩ |
| e5 接收 m2 | A | 101 | l=max(100,100,101)=101；≠l' 且 ≠l.m → c=0 | ⟨101, 0⟩ |

观察三点：① 因果链上 ⟨100,0⟩ < ⟨100,1⟩ < ⟨100,2⟩ < ⟨100,3⟩ < ⟨101,0⟩ 严格递增；② B 的 l 被消息「抬」到 100，领先自己的 pt（90 出头），但领先幅度受 ε 约束；③ A 的物理时钟走到 101 后，c 归零——**计数器只在「物理时间没动」的窗口内累积**，这就是有界性的来源。

### 6.4 性质与证明口径

论文 §3.3 的定理链（全部原文口径）：

| 结论 | 内容 | 含义 |
| --- | --- | --- |
| Theorem 1 | `e hb f ⇒ (l.e, c.e) < (l.f, c.f)` | 单向因果保序（同 Lamport） |
| Theorem 2 | `l.f ≥ pt.f` | HLC 物理部分不小于本地物理时钟 |
| Theorem 3 | `l.f > pt.f ⇒ 存在 g：g hb f 且 pt.g = l.f` | l 领先物理的部分**一定来自某个因果祖先的真实物理时间**，不是凭空捏造 |
| Corollary 1 | `|l.f − pt.f| ≤ ε` | **有界漂移**：前提是时钟同步误差上界 ε 成立（NTP 误差上界假设） |
| Corollary 3 | `c.f ≤ N × (ε + 1)` | 计数器最坏上界（N 为节点数，ε 以时钟刻度计） |
| Corollary 4 | 若消息传输期间物理时钟至少前进 d，则 `c.f ≤ ε/d + 1` | 加上合理假设后 c 的上界与 N 无关 |

**注意**：有界漂移是**条件性质**——它依赖「任意两节点物理时钟差 ≤ ε」的同步假设，不是无条件定理。本文不使用「k-safety」一词描述该性质：该术语未出现在所核验的 HLC 论文中（它更常见于 Vertica 可用性语境），论文的实际表述就是 Corollary 1 的 ε 上界。

**64 位紧凑表示**（论文 §6.2）：l 取 pt 的高 **48 位**（微秒粒度，向上取整），c 占 **16 位**（上限 65536）——与 NTP 64 位时间戳格式向后兼容。实验（§5）：AWS 4/8/16 节点全互发压测，c 绝大多数为 0~4；WAN 四地域部署 c=0 占 95%，l−pt 最大仅 0.02 ms（消息延迟远大于 ε，收到消息时其 l 已是过去）。

**superposition 与自愈**（论文 §3.4、§4）：

- HLC **只读物理时钟、从不修改它**——不影响同机其他 NTP 应用，也避免「节点互相同步却整体偏离真实时间」；
- **自稳定**：l−pt 或 c 越界时，以物理时钟为准重置 l=pt、c=0，并**忽略越界消息**（防止坏时钟扩散），记录日志并告警；
- **掩蔽容忍**：l−pt 的容忍界 Δ 可设为 ε 的常数倍甚至秒级，掩蔽 99.9% 的 NTP 抖动；掉队节点（straggler）靠接收消息抬 l 继续跟进，其 c 暴涨只影响自己（实验中 straggler 的 c 到 97/514，其他节点不受影响）。

**追问：HLC 能识别并发吗？** 不能。`hlc.e = hlc.f ⇒ e ∥ f` 成立（相等必并发），但并发不一定相等——它和 Lamport 一样是单向的。要双向因果必须付出 O(N) 空间（VC），这是信息论意义上的取舍，不是实现缺陷。

### 6.5 CockroachDB：HLC + max offset + 读时重试

**结论**：CockroachDB 用 HLC 给事务打时间戳，用 **max offset（默认 500 ms）**界定不确定性窗口，**写不等、读重试**——与 Spanner「写时等待」互为镜像。

官方文档口径（Transaction Layer 文档 "Time and hybrid logical clocks" 一节、运维 FAQ、《Living Without Atomic Clocks》《Clock Management in CockroachDB》博客）：

| 机制 | 事实 |
| --- | --- |
| HLC 结构 | 物理分量（始终接近本地墙钟）+ 逻辑分量（区分同物理时间的事件）；HLC 时间 ≥ 墙钟时间 |
| 事务时间戳 | gateway 节点用本地 HLC 选事务时间戳；MVCC 版本与隔离保证都基于它 |
| 因果传递 | 节点间 RPC 携带发送方 HLC，接收方据此更新本地 HLC——「所有读写的 timestamp 小于本节点下一个 HLC」 |
| max offset | `--max-offset` 默认 **500 ms**；多区域 SQL 抽象场景官方建议降到 **250 ms** |
| 自杀保护 | 节点检测到与**至少一半**其他节点的时钟偏移超过 max offset 的 **80%**（默认即 400 ms）时，**自行关闭**（spontaneously shuts down） |
| 不确定性窗口 | 读事务的窗口 = [读时间戳, 读时间戳 + max offset]；读到窗口内的「未来值」→ **uncertainty restart**：把提交时间戳抬到该值之上重试；窗口上界不随重试改变，**每个节点最多触发一次** |
| 因果 token | causality token = 事务见过的最大时间戳，沿因果链传递给下一个事务，保证其提交时间戳不低于它 |
| 一致性声明 | 官方明确：Spanner 提供 linearizability（外部一致性），CockroachDB 只声明 **serializability**；偏移越界时可能破坏「有因果依赖的事务之间的单键线性一致」 |
| 监控 | `clock_offset_meannanos` / `clock_offset_stddevnanos`；官方建议逼近 80% 阈值即告警 |

**为什么写不等？** 博客原话：「Spanner always waits after writes, CockroachDB sometimes retries reads」。NTP 的 100~250 ms 偏移若用来 commit wait，每次提交等几百毫秒不可接受；改成读时遇到不确定值才重试，**大多数读一次就过**（博客举例：2 ms 的读变 4 ms），最坏也不超过不确定性窗口。代价是：读热点数据的事务可能多次重启，且**独立因果链之间**仍可能出现「因果反转」的观测（博客 Figure 1：N2 慢 100 ms，T1 提交 ts=150、因果后续的 T2 提交 ts=100）——这正是「只声明可串行化」的含义。

**max offset 假设违反的后果**（运维 FAQ 原文口径）：偏移越界 → 有因果依赖的事务间单键线性一致可能被破坏；因此节点在 80% 阈值就自杀，**宁可不可用也不提供错误的一致性**。这与 5.6 的 Spanner 哲学一致：正确性押在可监控的时钟假设上，假设破裂时 fail-fast。

### 6.6 YugabyteDB：同一思路的另一种实现

官方文档（Transactions Overview "Hybrid logical clocks"）与博客《A Matter of Time: Evolving Clock Sync for Distributed Databases》口径：

- HLC 为 (物理分量, 逻辑分量) 元组，**按元组比较，物理分量优先**；物理分量用节点 `CLOCK_REALTIME` 初始化，**只能向更高值更新**；物理分量推进时逻辑分量归零；
- 任何 RPC 交换 HLC，**低的一方更新到高值**——与 CockroachDB 相同的因果传递；
- 位宽分配与论文不同：**52 位物理（微秒精度）+ 12 位逻辑**（博客口径；论文建议 48+16）——说明紧凑表示是可调的工程参数；
- 最大偏移：博客给出 NTP 实测 100~250 ms，**500 ms 是安全默认值**；官方文档明示代价：并发冲突事务的冲突解决依赖最大时钟偏移，偏移越大冲突/延迟越高；
- 新 leader 追加 Raft 日志前先用最后一条已提交条目的时间戳更新自己的 HLC，保证**同一 tablet 内混合时间戳跨 leader 单调**——这是 HLC 与共识日志的配合点（见 [共识与 Raft](consensus-and-raft.md)）。

### 6.7 HLC vs 向量时钟 vs TrueTime 对照表

| 维度 | Lamport | 向量时钟 | TrueTime（Spanner） | HLC（CRDB/YB） |
| --- | --- | --- | --- | --- |
| 时间戳空间 | O(1) 标量 | **O(N) 向量** | O(1) 区间 | O(1) 二元组（可压 64 位） |
| 因果保序 | 单向 | **双向**（⇔） | 真实时间序（含外部因果） | 单向 |
| 识别并发 | ✗ | ✓ | ✗（不需要） | ✗ |
| 接近物理时间 | ✗ | ✗ | ✓（ε 内） | ✓（ε 内） |
| 外部一致性 | ✗ | ✗ | ✓（commit wait） | 不自动提供（见 6.8） |
| 硬件依赖 | 无 | 无 | **GPS + 原子钟** | 无（NTP 即可） |
| 提交延迟代价 | 无 | 无 | **≥ 2ε 等待** | 无等待；读可能重试 |
| 正确性假设 | 无（纯因果） | 无（纯因果） | ε 工程保证 | max offset 假设 |
| 典型系统 | 学术协议、全序仲裁 | Dynamo、COPS | Spanner、F1 | CockroachDB、YugabyteDB |

### 6.8 边界：HLC 不等于 TrueTime

- **HLC 不自动给外部一致性**：论文 §6.3 明说，HLC 无需 commit wait 即可保因果与一致快照，但要达到外部一致性需引入 **client-notification-wait**（事务结束后、通知客户端前等待）——把等待从「每次提交」挪到「通知」环节，写吞吐不受限。CockroachDB 实际选择的是「可串行化 + uncertainty restart」，没有走这条路；
- **快照读**：论文 §6.1 给出 HLC 的一致快照方法——在每个节点读 ⟨l=t, c=0⟩ 处的状态（用虚拟 dummy 事件保证该点存在），得到一致割，对应真实时间窗口 [t−ε, t]，**无需等待不确定性**；
- **ε 假设是共同的软肋**：TrueTime 与 HLC 都押注时钟误差上界，区别只在「硬件保证 vs NTP 运维保证」与「违反时的处置」（Spanner 驱逐坏机器 / CRDB 节点自杀）。**追问：公有云上为什么选 HLC 不选 TrueTime？** 租来的机器装不了 GPS/原子钟；HLC 把硬件依赖换成「NTP 同步 + max offset 监控」的运维依赖，这是云中立数据库的必然选择（CRDB 博客原话：对专用硬件的外部依赖是 showstopper）。

---

## 7. 顺序性工程

### 7.1 全局有序 / 分区有序 / 因果有序

**结论**：三种「有序」的强度与代价完全不同，**绝大多数业务只需要分区有序或因果有序**，全局有序是昂贵的特例。

| 维度 | 全局有序 | 分区有序 | 因果有序 |
| --- | --- | --- | --- |
| 定义 | 所有事件有一个全序 | 同一分区/队列内有序，跨分区无序 | 有因果依赖的事件保序，并发事件任意 |
| 实现 | 单分区/单队列；TSO 中心授时；共识全序；TrueTime | key 路由到固定分区（Kafka/RocketMQ） | 版本号/状态机；Lamport/HLC/向量时钟 |
| 并行度 | **最差**（单点串行或全局协调） | 分区间完全并行 | 无因果约束处完全并行 |
| 延迟代价 | 协调/等待/单点瓶颈 | 几乎无 | 几乎无（携带元数据即可） |
| 典型场景 | 全局审计日志、严格撮合 | 订单状态流转、CDC 按行同步 | 跨服务因果链、多副本冲突检测 |

### 7.2 消息顺序：Kafka 与 RocketMQ

**Kafka**：只保证**分区内有序**，跨分区无序；端到端顺序 = 同 key 同分区 + 幂等/重试保序 + 消费端分区内单线程。分区扩容会改变 hash 映射、破坏既有顺序语义。机制与配置细节见 [Kafka 生产者发送流程与分区策略](../kafka/producer-and-partitioning.md) 与 [Kafka 总结](../kafka/summary.md)，本文不复述。

**RocketMQ**（官方文档口径，4.x 与 5.x 两套表述）：

| 要点 | 4.x | 5.x |
| --- | --- | --- |
| 顺序单位 | ShardingKey → 同一队列（`MessageQueueSelector` 选队列） | **消息组（MessageGroup）**，主题类型必须为 FIFO |
| 生产顺序性 | **单一生产者 + 串行发送**；多线程并行发送则不同线程的消息无法定序 | 同左 |
| 消费顺序性 | 顺序消费监听器锁定队列逐条处理 | PushConsumer 按存储顺序逐条投递，业务须「接收→处理→应答」，异步处理会乱序；SimpleConsumer 批量拉取需业务自保顺序 |
| 故障与顺序 | broker 掉线时队列数变化 → 同 key 落不同队列 → 乱序；要**严格顺序优先于可用性**需建顺序 topic（`-o true`） | 有限重试：超过最大重试次数**跳过该消息**，避免阻塞后续——严格顺序场景必须设合理重试次数 |
| 全局顺序 | 队列数设为 1 | 同左（代价是吞吐） |

**边界**：两家的「顺序」都是**分区/队列级**的；「生产顺序 + 消费顺序」必须同时满足才是端到端 FIFO；重试、扩队列、多线程消费都是顺序破坏点。**追问：RocketMQ 顺序消息为什么重试不能无限？** 无限重试会让一条毒丸消息阻塞整个队列的后续消息；跳过则破坏顺序——这是顺序性与可用性的直接冲突，官方把选择权（重试次数）交给业务。

### 7.3 业务顺序：版本号与状态机

**结论**：消息层保序之外，业务层要用**版本号/状态机**兜底——因为重试、重放、跨集群迁移随时可能把乱序消息送到面前。

| 手段 | 机制 | 边界 |
| --- | --- | --- |
| 版本号 | 更新带单调版本，`UPDATE ... WHERE version < newVersion`（或 CAS）；旧版本消息直接丢弃 | 版本号必须来自**业务因果链**（如订单状态序号），不能用墙钟时间戳 |
| 状态机 | 只允许合法迁移（CREATED→PAID→SHIPPED）；非法迁移拒绝或忽略 | 并发分支需要业务定义合并规则 |
| LWW（last-write-wins） | 取物理时间戳最大者 | **时钟漂移时丢更新**：慢节点的新写被快节点的旧写覆盖；Dynamo 只把它用于会话类可容忍数据 |

去重与幂等的完整机制（唯一键、去重表、状态机校验）见 [幂等与去重](idempotency-and-dedup.md)；跨服务因果链的观测（span 排序受时钟偏移影响）见 [分布式链路追踪](distributed-tracing.md)。

### 7.4 选型：「需要全局有序吗」

```mermaid
flowchart TD
    A["需要保证顺序吗？"] -->|不需要| B["并发消费 + 幂等兜底"]
    A -->|需要| C["顺序的范围是什么？"]
    C -->|"同一业务实体内<br/>（订单/用户/行）"| D["分区有序：key 路由<br/>Kafka 分区 / RocketMQ 消息组"]
    C -->|"有因果依赖的事件链"| E["因果有序：版本号/状态机<br/>或 HLC / 向量时钟"]
    C -->|"所有事件的全局先后"| F["全局有序：单分区/单队列<br/>或 TSO / 共识 / TrueTime"]
    F --> G["先反问：真的需要吗？<br/>代价是并行度、延迟与单点"]
```

判断清单：

1. **顺序是业务事实还是实现细节？** 「订单先创建后支付」是因果事实，用状态机/版本号即可，不需要全局序；
2. **并发事件排序有意义吗？** 两个无关用户的操作谁先谁后，业务通常不关心——为它们付全局协调的钱是浪费；
3. **全局序的账单**：单分区牺牲并行；TSO（Percolator/TiDB 式中心授时，YugabyteDB 博客口径）牺牲跨地域延迟与单点可用性；共识全序牺牲吞吐；TrueTime 牺牲硬件与 2ε 等待；
4. **经验结论**：多数业务 = 分区有序（消息层）+ 版本号/状态机（业务层）+ 幂等（兜底），全局有序留给审计、撮合等少数场景。

---

## 8. 时钟回拨的工程影响清单

### 8.1 影响清单

**结论**：回拨（及前跳）的伤害面覆盖发号、锁、缓存、日志、安全、调度六大类；**每一类的根因都是「把墙钟当成了单调量」**。

| 场景 | 回拨（向后跳）后果 | 前跳（向前跳）后果 | 延伸阅读 |
| --- | --- | --- | --- |
| Snowflake 发号 | 时间戳位退回 → **重复 ID** 或拒绝发号 | 时间戳位透支未来，回落时同样重复 | [分布式 ID 生成](distributed-id-generation.md) |
| 分布式锁 | 客户端按墙钟算租约：以为没到期，**实际已过期仍操作** → 双持 | 服务端 TTL 提前到期 → **锁提前释放** → 双持 | [分布式锁](distributed-locks.md) |
| 缓存 TTL | 到期时间相对「现在」变远 → **迟迟不过期**，stale 数据 | 大批 key 同时提前过期 → **缓存雪崩** | — |
| 日志/监控 | 时间倒流，按时间排序/检索错乱，告警窗口计算错误 | 时间空洞，曲线断裂 | [分布式链路追踪](distributed-tracing.md) |
| 证书校验 | 已过期证书重新「有效」→ **安全风险** | 有效证书被判过期/未生效 → 握手失败 | — |
| 定时任务 | 基于墙钟的调度器（java.util.Timer、Quartz）**重复触发**或停滞 | 任务提前批量触发 | — |
| 限流窗口 | 墙钟窗口回退 → 计数重置 → **突发放行** | 窗口快进 → 误限流 | [限流与熔断](rate-limiting-and-circuit-breaking.md) |

两个 Java 细节：`ScheduledThreadPoolExecutor` 内部基于 `nanoTime`（单调），**不受墙钟回拨影响**（但 VM 暂停仍会延迟任务）；`java.util.Timer` 与 Quartz 基于墙钟，回拨时行为异常。TTL/租约类实现（如 Redis 的过期计算）基于墙钟，因此对服务端时钟跳变敏感——这也是 Redlock 争议中「时钟漂移假设」的来源之一。

### 8.2 防御体系

**结论**：防御要分层——**测间隔用单调钟、发号/租约做回拨检测、运维上禁止运行期 step、分布式时间戳用 HLC/TrueTime 思路**，没有银弹。

| 层 | 手段 | 要点 |
| --- | --- | --- |
| 代码 | 测耗时/超时一律 `nanoTime` 差值 | javadoc 官方口径，见 1.5 |
| 代码 | 发号器/租约包一层**回拨检测** | 发现 `now < last` 时：小幅回拨等待追平、大幅回拨拒绝服务/切换备用位（Snowflake 各家实现策略不同，见 ID 专题） |
| 运维 | chrony `makestep` 限制在启动初期 | 官方文档示例 `makestep 0.1 3`；运行期只 slew 不 step |
| 运维 | 全集群统一时间源与闰秒口径 | Google/Amazon 系互相兼容，不与默认 NTP pool 混用（CRDB FAQ） |
| 运维 | 一台机器只跑一个时钟同步服务；云上用硬件时间源 | Amazon Time Sync/PTP、GCP 内部 NTP；Azure 关 Hyper-V 时间同步 |
| 架构 | 跨机时间戳用 HLC/TrueTime，不用裸墙钟 | 因果链靠消息传递 HLC，不靠「大家的 NTP 都挺准」 |
| 监控 | 时钟偏移指标 + 前跳检测 | CRDB `clock_offset_meannanos`（80% 阈值告警）、`server.clock.forward_jump_check_enabled`；`chronyc tracking` |

### 8.3 Java 回拨检测示例

```java
/**
 * 单调化墙钟：牺牲「绝对准确」换「绝不回退」。
 * 适用于发号器时间戳位、本地租约计算等场景；
 * 大幅回拨时应告警并按业务策略处置（等待/拒绝/切换），而不是无限返回旧值。
 */
public final class MonotonicWallClock {
    private long last = System.currentTimeMillis();

    public synchronized long nowMillis() {
        long now = System.currentTimeMillis();
        if (now < last) {
            long rollback = last - now;
            // 记录回拨幅度并告警；此处选择「钳制到上次值」的保守策略
            RollbackMetrics.record(rollback);
            return last;
        }
        last = now;
        return now;
    }
}
```

**边界/代价**：钳制策略让时间戳「停走」，回拨幅度大时发号器会长时间停在同一毫秒（序列号耗尽即拒绝）；等待策略（自旋到追平）会阻塞业务线程；切换备用 workerId/时间位是 Snowflake 变体的思路。**没有免费午餐：回拨防御的本质是在「单调性、准确性、可用性」三者里做取舍**，选哪个取决于业务对重复 ID/停服的容忍度。

---

## 9. 高频追问集

**Q1：Spanner 怎么做到外部一致性？**
期望答案：TrueTime 返回保证包含绝对时间的区间 [earliest, latest]（ε 典型 1~7 ms，均值 4 ms）；提交时间戳取 `TT.now().latest`（Start 规则），提交可见前等到 `TT.after(s)` 为真（Commit Wait），保证时间戳小于绝对提交时刻；于是「T1 先提交、T2 后开始 ⇒ s1 < s2」由四步传递链推出。代价是期望 ≥ 2ε 的等待（与 Paxos 通信重叠），实测约 5 ms。本质是把正确性押在可监控的 ε 工程假设上。

**Q2：向量时钟为什么能检测冲突而 Lamport 不能？**
期望答案：Lamport 把多进程知识压成一个标量（max+1），信息丢失，只有单向蕴含 `a→b ⇒ C(a)<C(b)`，逆命题不成立，并发事件可能拿到不同时间戳被误判先后。向量时钟保留每进程一个分量，合并取 max 不丢知识，因此 `a→b ⇔ V(a)<V(b)` 双向成立，互不支配即并发（冲突）。代价是 O(N) 空间。

**Q3：HLC 凭什么比向量时钟省空间？**
期望答案：HLC 放弃了「识别并发/双向因果」，只保留单向因果 + 物理近似：l 只记「已知最大物理时间」（一个整数），c 只在 l 不变时递增且被 ε 窗口约束（Corollary 3/4），物理推进即归零——所以 O(1)、可压进 64 位（论文 48+16，YugabyteDB 52+12）。向量时钟要双向因果就必须记住每个节点的进度，O(N) 是信息量决定的，不是实现问题。

**Q4：时钟回拨怎么防？**
期望答案：分层——测间隔用 nanoTime 差值；发号器/租约做回拨检测（等待/钳制/拒绝/切换备用位）；运维用 chrony 并把 makestep 限制在启动初期（运行期只 slew）、统一时间源与闰秒 smear 口径、云上用硬件时间源；跨机时间戳用 HLC/TrueTime 而非裸墙钟；监控时钟偏移与前跳。核心认知：回拨来源是 NTP step、闰秒口径、VM 暂停、晶振漂移，防御要对着病因下药。

**Q5：两个事件时间戳小的一定先发生吗？**
期望答案：不一定。Lamport/HLC 时间戳只有单向蕴含，小不代表因果在前（并发事件可以拿到不同值）；裸物理时间戳受时钟漂移影响，慢节点的新事件时间戳可能更小。只有向量时钟的逐分量比较是双向的；TrueTime 在 commit wait 之后才让时间戳序尊重真实时间序。先问「有没有因果链」，再谈排序。

**Q6：为什么不用全局时间戳排序所有消息？**
期望答案：全局序的账单太贵——单分区牺牲并行；TSO 有单点与跨地域延迟；共识全序牺牲吞吐；TrueTime 要硬件 + 2ε 等待。而多数业务的顺序需求是「同一实体内」或「有因果依赖」的，分区有序 + 版本号/状态机 + 幂等就能覆盖，并发事件本来就不需要定序。先界定顺序的范围，再选最便宜的满足方式。

**Q7：max offset 假设被违反会怎样？**
期望答案：以 CockroachDB 为例，不确定性窗口 [ts, ts+max offset] 之外的「未来值」无法被读重试覆盖，有因果依赖的事务间单键线性一致可能被破坏；所以节点在与半数节点偏移达 max offset 的 80%（默认 400 ms）时就自行关闭——宁可不可用也不给错误一致性。运维上监控 clock_offset_meannanos、统一 NTP 源、防 VM 暂停前跳。Spanner 侧对应的是坏晶振驱逐与 ε 尖峰监控。

**Q8：HLC 能替代 TrueTime 吗？**
期望答案：能替代「因果时间戳 + 一致快照」的部分（且无需 commit wait，快照对应 [t−ε, t] 窗口），但**不自动提供外部一致性**——论文指出需要 client-notification-wait 之类的额外机制。CockroachDB 实际只声明可串行化，用读时 uncertainty restart 代替写时等待。选型本质：TrueTime 用硬件把 ε 压小并愿意等待；HLC 用 NTP + 运维假设把等待挪走，接受稍弱的一致性声明。

**Q9：nanoTime 为什么不能跨机比较？**
期望答案：javadoc 明确它「与墙钟无关、原点任意（可能为负）、不同 JVM 实例原点大概率不同、只有同一 JVM 内做差才有意义」。跨机差值是两个无关原点的随机数。跨机顺序要靠因果传递（HLC/向量时钟）或有界物理时钟（TrueTime），不能靠搬运单调钟读数。

**Q10：Dynamo 向量时钟截断的代价是什么？**
期望答案：每个 (node, counter) 对附带最后更新时间，对数达到阈值（论文举例 10）时移除最旧一对；代价是后代关系无法准确推导，可能把祖先误判为冲突（假冲突、多余合并），论文称生产中未浮现。这是 O(N) 空间压力下的工程折中——也解释了为什么后来的系统（CRDB/YB）转向 O(1) 的 HLC。

---

## 10. 参考资料

**论文（本文理论结论均已对照原文核验）**

- Lamport, *Time, Clocks, and the Ordering of Events in a Distributed System*, CACM 21(7), 1978：<https://lamport.azurewebsites.net/pubs/time-clocks.pdf>
  - 锚点：§The Partial Ordering（→ 三条定义、并发、反自反偏序）；§Logical Clocks（Clock Condition、IR1/IR2、逆命题不成立的论证）；§Ordering the Events Totally（⇒ 全序、互斥算法）；§Anomalous Behavior（打电话反例、Strong Clock Condition）；§Physical Clocks（PC1 κ ≤ 10⁻⁶、PC2、ε/(1−κ) ≤ μ、同步定理 ε = d(2κτ+ξ)）
- Corbett et al., *Spanner: Google's Globally-Distributed Database*, OSDI 2012：<https://static.googleusercontent.com/media/research.google.com/en//archive/spanner-osdi2012.pdf>
  - 锚点：§3 TrueTime（API Table 1、GPS/Armageddon、Marzullo、ε 锯齿 1~7 ms、均值 4 ms、30 s 轮询、200 µs/s）；§4.1.2（Start/Commit Wait 与证明链、外部一致性不变式）；§4.2.1（等待 ≥ 2ε、与 Paxos 重叠）；§5.1 Table 3（14.4 vs 9.4 ms）；§5.3（坏 CPU 6 倍于坏时钟、ε 尖峰）
- Kulkarni, Demirbas, Madeppa, Avva, Leone, *Logical Physical Clocks and Consistent Snapshots in Globally Distributed Databases*, OPODIS 2014 / Buffalo 技术报告 2014-04：<https://cse.buffalo.edu/tech-reports/2014-04.pdf>
  - 锚点：§1.1（LC/VC/PT/TT 对比、NTP 误差口径）；§3.2（朴素算法与无界漂移反例 Figure 4）；§3.3 Figure 5（HLC 规则）；Theorem 1~4、Corollary 1~4；§4（自稳定、掩蔽容忍）；§5（AWS/WAN 实验）；§6.1（一致快照）；§6.2（48+16 位紧凑表示）；§6.3（external consistency a.k.a. strict serializability、client-notification-wait）
- DeCandia et al., *Dynamo: Amazon's Highly Available Key-value Store*, SOSP 2007：<https://www.allthingsdistributed.com/files/amazon-dynamo-sosp2007.pdf>
  - 锚点：§4.4（向量时钟、D1~D5 例子 Figure 3、截断策略 "say 10"、syntactic/semantic reconciliation）；§6（LWW 用于会话数据）

**官方文档/博客**

- CockroachDB Transaction Layer（"Time and hybrid logical clocks"、timestamp cache、commit-wait）：<https://www.cockroachlabs.com/docs/v25.2/architecture/transaction-layer>
- CockroachDB Operational FAQs（时钟同步、500 ms/80% 自杀、闰秒口径、vMotion、监控指标）：<https://docs.cockroachlabs.com/docs/stable/operational-faqs>
- CockroachDB 博客 *Living Without Atomic Clocks*（uncertainty restart、causality token、serializability 声明、NTP 100~250 ms）：<https://www.cockroachlabs.com/blog/living-without-atomic-clocks/>
- CockroachDB 博客 *Clock Management in CockroachDB*（max offset 性能账、chrony 推荐、单调时间优先）：<https://www.cockroachlabs.com/blog/clock-management-cockroachdb/>
- YugabyteDB Docs *Fundamentals of Distributed Transactions*（HLC 元组、CLOCK_REALTIME、RPC 交换、Raft 配合）：<https://docs.yugabyte.com/stable/architecture/transactions/transactions-overview/>
- YugabyteDB 博客 *A Matter of Time: Evolving Clock Sync for Distributed Databases*（52+12 位、500 ms 默认、TSO 对比）：<https://www.yugabyte.com/blog/evolving-clock-sync-for-distributed-databases/>
- JDK 17 `java.lang.System` javadoc（currentTimeMillis/nanoTime 全部引文）：<https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/System.html>
- chrony 4.6 `chrony.conf` 文档（makestep、slew 默认行为、启动期 step 原则）：<https://chrony-project.org/doc/4.6/chrony.conf.html>
- RocketMQ 官方文档：5.x [顺序消息](https://rocketmq.apache.org/zh/docs/featureBehavior/03fifomessage/)（MessageGroup、FIFO 主题、生产/消费顺序性、有限重试）；4.x [顺序消息发送](https://rocketmq.apache.org/zh/docs/4.x/producer/03message2/)（MessageQueueSelector、顺序 topic `-o true`）
- BIPM 第 27 届 CGPM Resolution 4（2035 年前停止闰秒）：<https://www.bipm.org/en/cgpm-2022/resolution-4>

**兄弟专题**

- [CAP 与一致性模型](cap-and-consistency-models.md)：因果一致/线性一致/严格可串行化的谱系
- [共识与 Raft](consensus-and-raft.md)：共识全序与 HLC 的配合
- [分布式事务](distributed-transactions.md)：MVCC 时间戳与事务排序
- [分布式锁](distributed-locks.md)、[分布式 ID 生成](distributed-id-generation.md)、[幂等与去重](idempotency-and-dedup.md)：回拨影响与业务兜底
- [分布式链路追踪](distributed-tracing.md)、[限流与熔断](rate-limiting-and-circuit-breaking.md)、[一致性哈希与分片](consistent-hashing-and-sharding.md)
- [Kafka 总结](../kafka/summary.md)、[Kafka 生产者与分区策略](../kafka/producer-and-partitioning.md)：分区顺序的完整机制

> 核验说明：本文所有论文数值（ε 1~7 ms、2ε 等待、κ ≤ 10⁻⁶、截断阈值举例 10、HLC 定理与位宽等）均对照上述原文；CockroachDB/YugabyteDB 机制对照官方文档与博客。未逐字核验的口径已在文中标注（如 ntpd step 阈值不引用具体数值）；「k-safety」一词未见于所核验的 HLC 论文，本文以 Corollary 1 的 ε 上界表述替代。

---

## 附：一页速记

**物理时钟不可信**
1. 晶振漂移 ppm 级：1 ppm = 86.4 ms/天；Lamport 假设 κ ≤ 10⁻⁶，Spanner 按 200 µs/s 设防。
2. NTP step 会回拨、slew 单调但慢；chrony `makestep 0.1 3` 只在启动初期允许 step。
3. 闰秒：POSIX 表示不了 23:59:60；smear 口径必须全集群一致（Google/Amazon 系兼容，不与 NTP pool 混用）。
4. VM 暂停/热迁移 = 时间空洞 + 前跳；云上优先硬件时间源（PTP/Amazon Time Sync）。
5. Java：currentTimeMillis 是墙钟可回拨；nanoTime 单调但原点任意、**同 JVM 内做差才有意义**、292 年溢出。

**因果与逻辑时钟**
6. happens-before 三条：同进程程序序、发送→接收、传递性；并发 = 互不可达，「谁先」是伪问题。
7. 因果序是异步系统内能确定的最强序；尊重真实时间需要外部信息（用户传递或物理时钟）。
8. Lamport：本地 +1、发送带戳、接收 max+1；`a→b ⇒ C(a)<C(b)`，**逆命题不成立**；进程 ID 打破平局得全序。
9. 向量时钟：每进程一分量、合并取 max；≤ 且至少一个 < 为因果，互有大小为并发；`a→b ⇔ V(a)<V(b)`。
10. Dynamo：siblings 返回客户端语义和解（购物车并集、删除可能复活）；O(N) 空间，截断阈值举例 10、移最旧对、代价是假冲突。

**物理时钟路线**
11. TrueTime 返回区间 [earliest, latest]；GPS + Armageddon 原子钟、Marzullo 拒说谎者；ε 锯齿 1~7 ms、均值 4 ms。
12. 外部一致性 = Start（s ≥ TT.now().latest）+ Commit Wait（TT.after(s) 才可见）；等待 ≥ 2ε，实测 ~5 ms。
13. NTP 误差无上界保证（100~250 ms 量级），做不了 commit wait——要么硬件压 ε，要么读时重试。

**HLC**
14. 时间戳 ⟨l, c⟩：l = 已知最大物理时间，c = 同 l 内因果计数；物理推进 c 归零；只读 pt 不改 NTP。
15. 性质：单向因果、l ≥ pt、|l−pt| ≤ ε（依赖同步假设）、c 有界；64 位 = 48+16（YB 用 52+12）。
16. CockroachDB：max offset 默认 500 ms，与半数节点偏 80%（400 ms）即自杀；读遇不确定值 uncertainty restart；只声明可串行化。
17. HLC 不自动给外部一致性（需 client-notification-wait）；快照读 ⟨l=t, c=0⟩ 无需等待。

**工程**
18. 顺序三档：全局（单分区/TSO/共识/TrueTime，贵）、分区（key 路由）、因果（版本号/状态机）；多数业务后两者够用。
19. Kafka 分区内有序（见 kafka 专题）；RocketMQ 同 ShardingKey/消息组同队列，生产顺序 + 消费顺序缺一不可。
20. 回拨六大伤害：Snowflake 重复 ID、锁双持、TTL 异常、日志倒流、证书误判、定时任务重复；防御 = 单调钟 + 回拨检测 + slew 运维 + HLC 思路 + 监控。

**一句话**
> 分布式系统里「时间」不是读出来的，是**构造**出来的：要么用消息构造因果（Lamport/VC/HLC），要么用硬件构造有界物理时间（TrueTime）——选哪条路，取决于你愿意为顺序付硬件的钱、等待的钱，还是运维的钱。
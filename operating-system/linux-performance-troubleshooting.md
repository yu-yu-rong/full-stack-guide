# Linux 性能排查实战：USE 方法、工具链与典型案例

> 一句话概括：性能排查的难点不是「背命令」，而是**在十几分钟内把「用户报的现象」翻译成「某个资源的利用率 / 饱和度 / 错误」，再用最小代价的工具证实或推翻假设**；
> 本文以 USE 为骨架，把 CPU、内存、磁盘、网络四条资源线和八个线上案例串成一条能照着走的链路。

预计阅读时间：大约 95 分钟

所属主题：[操作系统常见面试题总结](summary.md)

版本基线：**Linux 6.x**（以 6.1 / 6.6 LTS 与 6.12 为参照）、**procps-ng 4.x**（`top` / `vmstat` / `free` / `slabtop`）、**sysstat 12.x**（`iostat` / `mpstat` / `sar` / `pidstat`）、**perf 6.x**、**bpftrace 0.20+ / BCC 0.30+**；容器以 **cgroup v2 + Kubernetes 1.29+** 为准。内核 4.x/5.x 的差异随文标注；命令输出均为**示意**，字段按对应 man page 与内核文档核对。

---
## 0. 阅读路线

| 读者 | 建议阅读 | 关注点 |
| --- | --- | --- |
| 初级（1 年内） | 1.1~1.5、2.1~2.2、3.1~3.3、4.1~4.2、5.1~5.2、第 7 章 | 每个指标在说什么，能照 60 秒清单跑一遍 |
| 中级（1~3 年） | 全部，重点 2.4~2.9、3.4~3.9、4.3~4.7、5.3~5.7、6 | 从现象定位到资源，再落到进程与调用栈 |
| 高级（3 年+） | 2.7~2.9、3.7~3.9、4.4~4.6、6.3~6.4、8、9 | off-CPU、eBPF、容器指标错位、观测开销与偏差 |
| SRE / 架构 | 1.2~1.3、1.6、6、8、9 | SLI/SLO、告警设计、容量规划、止损与复盘 |

目录：

1. 方法论：USE、RED 与 60 秒清单
2. CPU：load average、火焰图与 off-CPU
3. 内存：available、RSS/PSS、OOM 与泄漏
4. 磁盘 IO：iostat、`%util` 陷阱与 blktrace
5. 网络：连接状态、队列溢出与 DNS
6. 工具图谱与容器内替代方案
7. 八个典型案例
8. 边界与误区
9. 工程实践：可观测、SLO 与容量
10. 高频追问集
11. 参考资料
附：一页速记

---
## 1. 方法论：USE、RED 与 60 秒清单
### 1.1 先分清三类「慢」
**结论**：线上变慢只有三种来源——**资源不够用**、**软件自己卡住**（锁、GC、算法、序列化、连接池）、**外部依赖慢**（DB、下游 RPC、DNS）。先分类再选工具，比上来就 `top` 有效。

| 类型 | 典型现象 | 第一现场 | 方法 |
| --- | --- | --- | --- |
| 资源瓶颈 | CPU 打满、`await` 升高、带宽跑满 | 宿主机 / cgroup 指标 | USE |
| 软件瓶颈 | CPU 不高但 P99 高、线程都在等锁 | 进程内栈、锁、GC | off-CPU、线程 dump |
| 外部依赖 | 只有调某下游的接口慢 | 调用链 | RED + tracing |

**边界**：三类会互相伪装——下游慢会占满线程池，看起来像「本机 CPU 不高但请求堆积」；内存不足触发直接回收，表现成 IO 抖动。第一次分类只是假设，必须用指标验证。

### 1.2 USE：对每个资源问三个问题
**结论**：USE（Utilization / Saturation / Errors）由 Brendan Gregg 提出，价值不在公式，而在**检查表思维**：对 CPU、内存、磁盘、网络、锁、调度逐个问「多忙、排多长队、有没有报错」，避免只盯 CPU 漏掉真瓶颈。

资源级基础表见 [总线、IO 与性能度量](../computer-fundamentals/bus-io-and-performance-metrics.md) 6.1，这里只补 Linux 6.x 的工具锚点与容器视角：

| 资源 | Utilization | Saturation | Errors | 6.x 锚点 |
| --- | --- | --- | --- | --- |
| CPU | `mpstat` 的 `%usr+%sys` | `vmstat r`、`/proc/pressure/cpu`、`runqlat` | MCE、`machinecheck` | PSI（约 4.20 起）、`cpu.stat` |
| 内存 | `free` 的 used | `si/so`、PSI memory、`pgscan` | OOM、ECC | `memory.events`、`memory.pressure` |
| 磁盘 | `iostat %util` | `aqu-sz`、`await`、PSI io | IO error、SMART | `io.pressure`、`biolatency` |
| 网络 | `sar -n DEV` 带宽 | `ss -lnt` Recv-Q、重传、`softnet_stat` | `ethtool -S`、`nstat` drop | `nstat -az` 取代 `netstat -s` |
| 锁 | `perf` 的 futex 采样 | `/proc/lock_stat` | — | `offcputime` |
| 调度 | `vmstat cs` | `perf sched`、`runqlat` | — | PSI cpu + `sched_switch` |

**使用顺序**：列资源 → 逐个打 U/S/E → 只对「U 高或 S 高」的资源深挖 → 用 `perf`/`bpftrace`/`blktrace` 落到进程、栈或设备。**边界**：USE 是排除法，只说「哪个资源可疑」，不说「为什么」；容器里要按 **cgroup 视角**和**宿主机视角**各做一遍。

### 1.3 RED：面向服务的三个指标
**结论**：RED（Rate / Errors / Duration）由 Tom Wilkie 提出，是服务视角的 USE：每秒请求数、每秒错误数、耗时分布。USE 回答「资源有没有问题」，RED 回答「用户有没有受影响」。

| 指标 | 定义 | 来源 | 注意 |
| --- | --- | --- | --- |
| Rate | 每秒请求数 | 网关 / 埋点 / access log | 要与上游 QPS 对得上，否则是「请求没到」 |
| Errors | 每秒失败数（含超时、5xx、重试耗尽） | 应用埋点 | 只统计成功会让错误率失真 |
| Duration | p50/p95/p99/p999 | 直方图 | 不能对平均值再平均 |

**实践**：资源侧用 USE 找瓶颈，服务侧用 RED 判影响面，两者按**同一时间轴**对齐——「P99 从 10:03 涨，同时 `%steal` 从 0 涨到 8%」，比任何单点指标都有说服力。

### 1.4 60 秒排查清单
**结论**：Netflix 2015 年的「60,000 毫秒分析 Linux 性能」仍是最实用的第一轮扫描：十条命令覆盖负载、内核日志、CPU、进程、IO、内存、网络，**目的是快速排除，不是精确定位**。

| # | 命令 | 看什么 | 异常信号 |
| --- | --- | --- | --- |
| 1 | `uptime` | 1/5/15 分钟 load | 1 分钟远高于 15 分钟 → 正在恶化 |
| 2 | `dmesg -T \| tail -20` | 内核报错、OOM、网卡 down | OOM、orphan socket、IO error |
| 3 | `vmstat 1` | `r`、`free`、`si/so`、`us/sy/wa/st` | `r` 持续大于核数；`si/so` 非零 |
| 4 | `mpstat -P ALL 1` | 每核 `%usr/%sys/%iowait/%steal` | 单核 100%、`%steal` 高 |
| 5 | `pidstat 1` | 每进程 CPU | 某进程周期性飙高（对齐 GC/定时任务） |
| 6 | `iostat -xz 1` | `r/s`、`w/s`、`await`、`aqu-sz`、`%util` | `await` 远高于基线；`aqu-sz` 上升 |
| 7 | `free -m` | `available` 而非 `free` | `available` 低且 `si/so` 非零 |
| 8 | `sar -n DEV 1` | 每网卡 `rxkB/s`、`txkB/s`、`%ifutil` | 接近线速；单网卡打满 |
| 9 | `sar -n TCP,ETCP 1` | `active/s`、`passive/s`、`retrans/s` | 重传率 > 1%；新建连接暴涨 |
| 10 | `top` | 按 `1` 展开每核，交叉验证 | 与前面结论不一致时要解释 |

**边界**：容器里的 `uptime` 读到的是宿主机 load（除非挂 lxcfs）；`iostat` 的 `%util` 在 NVMe 上经常 100% 却远未饱和（4.2）。清单只用于缩小范围，结论必须由针对性工具坐实。

### 1.5 从现象到资源
**结论**：用户只会说「慢」「卡」「502」，排查者要把模糊现象映射到可观测的量。下表是实战使用频率最高的对照。

| 现象 | 先查 | 常见根因 |
| --- | --- | --- |
| 都慢、CPU 不高 | `vmstat r/b`、PSI、off-CPU | 锁、线程池耗尽、下游慢、GC |
| 都慢、CPU 100% | `perf top`、火焰图 | 死循环、正则回溯、序列化、加密 |
| 周期性抖动 | `pidstat`、cron、GC 日志 | 定时任务、日志切割、备份、compaction |
| 只有部分实例慢 | 对比 `%steal`、NUMA、邻居 | 宿主争用、坏盘、跨 NUMA |
| 内存持续上涨 | RSS 曲线、`smaps_rollup`、memcg | 泄漏、缓存无上限、堆外内存 |
| 写慢读正常 | `w_await`、`fsync` 延迟 | 日志盘、WAL、小随机写、RAID 重建 |
| 连接超时 | `ss -lnt` Recv-Q、`ListenOverflows` | accept 队列满、backlog 太小 |
| 偶发 DNS 超时 | `dig +stats`、`resolvectl statistics` | ndots 放大、上游慢、conntrack 满 |

**边界**：「CPU 100%」不等于「CPU 是瓶颈」——可能是自旋空转或 GC 抢 CPU；「CPU 不高」也不等于没问题，阻塞型故障的 CPU 恰恰是闲的。

### 1.6 先止损，再定位；先问变更
**结论**：第一优先级是恢复服务，第二才是根因。但止损不等于立刻重启——重启会销毁现场。正确顺序是**先花 30 秒取证，再止损**；同时把故障起点与发布、配置、扩缩容、流量、证书、DNS 对齐，绝大多数突变都能关联到一次变更。

| 阶段 | 动作 |
| --- | --- |
| 取证（< 1 分钟） | `date`、`uptime`、`vmstat 1 5`、`ss -s`、`dmesg -T \| tail`、`ps -eo pid,stat,%cpu,%mem,comm --sort=-%cpu \| head` |
| 止损 | 回滚、扩容、限流、摘流量、重启 |
| 定位 | 在备用实例 / 复现环境做 perf、bpftrace |
| 验证 | 灰度 + 指标对比，确认修复有效 |

- **应用发布**：新代码路径、序列化、线程池参数——对发布记录与镜像 tag。
- **配置/容量**：连接池、超时、GC 参数、冷启动与缓存未预热——对配置审计与副本数变化。
- **基础设施/外部依赖**：内核升级、网卡固件、换盘、下游发布、DNS 切换、证书过期——对变更单与依赖方通告。

**边界**：core dump、`jstack` 这类进程内取证要在重启前做；`perf record` 可以在线做但有开销（8.4）。**追问：没有变更也变慢？** 看累积效应——磁盘写满、连接缓慢泄漏、证书到期、数据量增长导致索引失效，这类问题没有「事件」，只有「趋势」。

### 1.7 CPU / 内存 / IO / 网络四象限
**结论**：把「利用率」和「饱和度」画成二维平面：**右上角（高利用 + 高排队）才是瓶颈候选**；左上（低利用 + 高排队）说明资源在「空转地等」；右下（高利用 + 低排队）说明并行度还没用满。

```mermaid
quadrantChart
    title 资源四象限：利用率 vs 饱和度（示意）
    x-axis 低利用率 --> 高利用率
    y-axis 低饱和度 --> 高饱和度
    quadrant-1 瓶颈候选：加负载实验
    quadrant-2 空转地等：查阻塞与串行化
    quadrant-3 健康区
    quadrant-4 忙但未饱和：看并行度
    CPU 计算密集: [0.92, 0.30]
    CPU 运行队列长: [0.80, 0.88]
    NVMe util 饱和: [0.98, 0.20]
    NVMe 队列堆积: [0.90, 0.85]
    内存接近上限: [0.85, 0.70]
    网络带宽打满: [0.95, 0.45]
    DNS 串行等待: [0.15, 0.75]
    锁竞争: [0.25, 0.90]
```

读法：**内存和锁是典型的左上角**——CPU 闲着但任务全在等（swap、futex）；**NVMe 是右下角**——`%util` 常年 100%，队列却很浅；**只有右上角 + 加负载实验证实吞吐不再增长，才是真瓶颈**（负载加 10%：吞吐涨、延迟不涨 = 没饱和；吞吐不涨、延迟涨 = 饱和）。

### 1.8 排查决策树
```mermaid
flowchart TD
    S["现象：P99 升高 / 告警"] --> Q1{"全部实例还是个别实例？"}
    Q1 -- "个别" --> H1["对比宿主机：steal、坏盘、NUMA、邻居"]
    Q1 -- "全部" --> Q2{"近 24h 有变更？"}
    Q2 -- "有" --> R1["回滚 / 关开关，先止损再验证"]
    Q2 -- "无" --> Q3{"RED：错误率涨还是耗时涨？"}
    Q3 -- "错误率" --> E1["依赖、连接池、fd、端口、DNS（第 5、7 章）"]
    Q3 -- "耗时" --> U["USE：CPU / 内存 / 磁盘 / 网络"]
    U --> C1{"CPU 饱和？r 高 / PSI 高"}
    C1 -- "是" --> C2["perf top → 火焰图：计算 / GC / 自旋 / 软中断"]
    C1 -- "否" --> M1{"内存压力？available 低 / si so 非零"}
    M1 -- "是" --> M2["smaps_rollup / memcg / OOM（第 3 章）"]
    M1 -- "否" --> I1{"磁盘 await / aqu-sz 高？"}
    I1 -- "是" --> I2["iostat → iotop → blktrace（第 4 章）"]
    I1 -- "否" --> N1{"网络重传 / 队列溢出？"}
    N1 -- "是" --> N2["ss / sar -n / tcpdump（第 5 章）"]
    N1 -- "否" --> O1["off-CPU：锁、下游、调度 + 调用链"]
```

**边界**：决策树是默认路径。真实故障常「两个资源同时高」（内存回收引发 IO，IO 又拖慢软中断），此时按**谁先动**排序：时间轴上先拐头的是因，后动的是果。

---
## 2. CPU：load average、火焰图与 off-CPU
### 2.1 load average 的真实含义
**结论**：Linux 的 load average 是 **`nr_running + nr_uninterruptible` 的指数衰减平均**，不是 CPU 使用率。它把**不可中断睡眠（D 状态，通常在等磁盘 IO 或内核锁）也算进去**，所以「load 很高但 CPU 很闲」是合法状态，含义是「大量任务卡在内核里」。

**机制**（`kernel/sched/loadavg.c` 文件头注释）：

```text
load = 指数衰减平均(nr_running + nr_uninterruptible)，每 LOAD_FREQ（5 秒）：
  nr_active = Σ_cpu (rq->nr_running + rq->nr_uninterruptible)
  avenrun[n] = avenrun[n] * exp_n + nr_active * (1 - exp_n)
```

三个推论：① 采样周期是 **5 秒**（`LOAD_FREQ = 5*HZ + 1`），突发 10 秒的尖峰在 load 上几乎看不出；② D 状态计入，NFS 卡住、坏盘、内核锁等待都会让 load 飙升而 CPU 空闲；③ `nr_uninterruptible` 为了避开跨核原子操作，采用「入睡时加、唤醒时减」的记账，只有**全局求和**才正确，不能从单 CPU runqueue 推断。

```bash
$ cat /proc/loadavg
0.52 1.31 2.08 3/1024 123456
# 1/5/15 分钟 load；3/1024 = 可运行 3 个 / 总线程 1024 个；最后是最近 PID
```

| 场景 | load 的含义 | 误判 |
| --- | --- | --- |
| 8 核、load 8、全 R | 刚好跑满，无排队 | 不算饱和 |
| 8 核、load 16、全 R | 每个任务平均等一个时间片 | 已饱和 |
| 8 核、load 40、大量 D | 多数任务卡在 IO/内核锁 | **不是 CPU 瓶颈** |
| 容器读 `/proc/loadavg` | 宿主机的 load | 不能当容器指标 |
| 1 核跑死循环 | load ≈ 1，CPU 100% | 利用率满但无排队 |

**边界/实践**：load 只做粗筛。判断 CPU 饱和看 `vmstat r`、PSI cpu `some`、`runqlat`。**追问：为什么 load 要包含 D 状态？** 对「系统是否跟得上」而言，卡在磁盘上的任务和排队等 CPU 的任务同样意味着工作没推进；这是「工作量」语义，不是「CPU 占用」语义。

### 2.2 us / sy / wa / st / ni：CPU 时间去哪了
**结论**：CPU 分解回答「时间花在哪种上下文」：用户态计算（us）、内核态（sy）、IO 等待（wa）、被虚拟化偷走（st）、nice 用户态（ni）、硬中断（hi）、软中断（si）。

```bash
$ mpstat -P ALL 1 1
17:30:02     CPU    %usr   %nice    %sys %iowait    %irq   %soft  %steal  %guest  %gnice   %idle
17:30:02     all    12.34    0.00    3.21    0.52    0.00    0.31    0.00    0.00    0.00   83.62
17:30:02       0    98.00    0.00    1.50    0.00    0.00    0.50    0.00    0.00    0.00    0.00
```

| 字段 | 含义 | 高了说明 | 下一步 |
| --- | --- | --- | --- |
| `%usr` | 用户态 | 应用在算 | 火焰图找热点 |
| `%sys` | 内核态 | syscall 多、锁、网络栈、页错误、fork | `perf` 内核栈、`strace -c` |
| `%wa` | 空闲且有未完成 IO | **不是 CPU 忙**，是 IO 慢 | 第 4 章 |
| `%st` | hypervisor 偷走 | 宿主超卖 / 邻居争用 | 找云厂商、看宿主 |
| `%ni` | nice 调整过的用户态 | 批处理、低优先级 | `ps -o ni` |
| `%hi`/`%si` | 硬/软中断 | 网卡、定时器、RCU、NAPI | `/proc/interrupts`、`/proc/softirqs` |

**两个易错点**：`%wa` 不是 CPU 使用率——`/proc/stat` 文档明确警告 iowait 不可靠，多核系统里等 IO 的任务不占任何 CPU，某些条件下 iowait 还会减少；`%sys` 高不一定是内核有问题，大量小系统调用、`sendfile`、页错误、`futex` 都会抬高它。

**追问：`%sy` 高、`%us` 低、QPS 也不高，典型是什么？** ① 小包网络（每包一次 syscall + 协议栈）；② 大量 `futex`（锁竞争）；③ 内存分配/释放导致的页错误与 `mmap` 抖动。用 `perf top` 看内核符号、`strace -c -p` 看 syscall 排名。

### 2.3 steal 与虚拟化
**结论**：`%st` 是 **vCPU 已 runnable、但 hypervisor 把物理 CPU 分给别人**的时间，高说明「在为别人的负载买单」。云主机 `%st` 持续 > 5% 就该考虑换规格或宿主。

**机制**：虚拟化层把物理核分给多个 vCPU；vCPU 想跑时物理核被占，就处于「可运行但未运行」状态。它与 `%wa` 的区别：`%wa` 是「没事做在等 IO」，`%st` 是「有事做但轮不到 CPU」。

**边界**：容器的 `%st` 通常来自宿主 `/proc/stat`，不是容器的；容器 CPU 争用要看 cgroup `cpu.stat` 的 `nr_throttled`，那是 quota 限流不是 steal。**追问：steal 和 throttling 的区别？** steal 是「物理 CPU 被别人拿走」，throttling 是「自己超了 cgroup quota 被内核限流」；前者找平台，后者调 `cpu.max`（7.6）。

### 2.4 上下文切换与中断
**结论**：`cs` 本身不是坏指标，要看构成：**自愿切换**（等锁、等 IO、sleep）高说明阻塞多；**非自愿切换**（时间片耗尽被抢占）高说明可运行任务太多、CPU 不够分。

```bash
$ vmstat 1
procs -----------memory---------- ---swap-- -----io---- -system-- ------cpu-----
 r  b   swpd   free   buff  cache   si   so    bi    bo   in   cs us sy id wa st
12  0      0 2150000  12000 4200000    0    0    12    80 5600 45000 35  8 57  0  0
```

| 指标 | 位置 | 高了指向 | 工具 |
| --- | --- | --- | --- |
| 自愿切换 `cswch/s` | `pidstat -w` | 等锁、等 IO、`futex` | `offcputime`、`sched_switch` |
| 非自愿切换 `nvcswch/s` | `pidstat -w` | 线程数 > 核数、CPU 争抢 | 降并发、加核、看 `r` |
| 硬中断 `in` / `%hi` | `vmstat`、`mpstat` | 网卡、磁盘、定时器 | `/proc/interrupts` |
| 软中断 `%si` | `mpstat` | 收发包（NET_RX）、RCU | `softnet_stat` 的 `time_squeeze` |

**边界**：`cs` 没有普适阈值——空闲机几百、繁忙代理几万都正常，**要和自己的基线比**；`vmstat` 的 `in` 含时钟中断，虚拟化下可能被合并。**实践**：软中断打满单核的典型特征是「`%si` 高、某几个核 100%」，先看 `/proc/softirqs` 的 `NET_RX` 是否集中，再考虑 RPS/RSS、多队列、`irqbalance`（见 [网络排查与调优](../network/network-troubleshooting-and-tuning.md)）。

### 2.5 CPU 饱和度：runqueue、PSI 与 throttling
**结论**：利用率回答「忙不忙」，**饱和度回答「排队多长」**。CPU 饱和有四个独立信号：**可运行队列**（`r`）、**PSI cpu some**、**调度延迟**（`runqlat`/`perf sched`）、容器里的 **CFS throttling**。

```bash
$ cat /proc/pressure/cpu
some avg10=12.34 avg60=8.21 avg300=3.10 total=123456789
full avg10=0.00 avg60=0.00 avg300=0.00 total=0
```

PSI（约 4.20 起）的 `some` 是「至少一个任务因该资源 stall 的时间占比」，`total` 是累计微秒。**CPU 的 `full` 在系统级没有定义**，内核文档明确说明自 5.13 起为向后兼容而报告、值恒为 0——看到全 0 不是 bug。

| 信号 | 采集 | 判读 |
| --- | --- | --- |
| `vmstat r` | 每秒快照 | 持续 > 核数 × 1.5 视为排队 |
| PSI cpu `some` | `/proc/pressure/cpu` | > 10% 明显等待；趋势比绝对值重要 |
| `runqlat` | BCC / bpftrace | 直方图右尾（> 10ms）变厚 = 调度延迟差 |
| `perf sched latency` | `perf sched record` | 单任务 `Maximum delay` 高 = 被饿 |
| `nr_throttled` | cgroup `cpu.stat` | 持续增长 = 被 quota 限流（7.6） |

**边界**：`r` 是瞬时值，可能错过高峰；PSI 的 10/60/300 秒窗口会平滑短尖峰，要看 `total` 增速；容器里 `r` 来自宿主机，**必须用 `cpu.pressure`**（cgroup v2 每个 cgroup 都有）。

### 2.6 perf top / record / report
**结论**：`perf` 是 Linux 自带的采样剖析器，**按固定频率中断 CPU、记录指令指针与调用栈**，统计「哪些函数/调用路径占了多少样本」。它是 CPU 侧定位的第一工具，开销通常 1%~5%。

```bash
perf top -g                                      # 实时看系统级热点
perf record -F 99 -g -p 12345 -- sleep 30        # 对进程采样 30 秒
perf report --stdio --no-children -g graph,0.5,caller
```

| 参数 | 作用 | 注意 |
| --- | --- | --- |
| `-F 99` | 每秒 99 次采样 | 避开 100Hz 定时器锁步，减少采样偏差 |
| `-g` | 记录调用栈 | 默认 frame pointer；发行版省略帧指针时用 `--call-graph dwarf,8192`（开销更大） |
| `-p PID` | 只采目标进程 | 容器里要能看到宿主 PID |

**权限与虚拟化**：`kernel.perf_event_paranoid` 控制普通用户采样（`-1` 最宽松，`2` 只允许用户态，部分发行版设到 `4`）；5.8+ 有更细的 `CAP_PERFMON`；云主机常无硬件 PMU，但默认 `cpu-clock` 软件事件仍可用。

**边界**：采样只能看到**正在 CPU 上运行**的代码，阻塞在锁/IO/sleep 的时间完全不在 on-CPU 火焰图里；短生命周期进程可能一次都没被采到。**追问：`Children` 与 `Self` 的区别？** `Self` 是该函数自身指令的样本，`Children` 含子调用；看「谁最耗时」用 Children，看「热点指令」用 Self。

### 2.7 火焰图：把调用栈摊平
**结论**：火焰图把成千上万个调用栈按相同前缀合并：**x 轴是样本占比（不是时间顺序），y 轴是栈深度，宽度 = 该栈出现的样本数**。一眼能看出哪个调用路径最宽。

```mermaid
flowchart BT
    ROOT["all / 100%<br/>（宽度 = 样本总数）"]
    ROOT --> APP["java / 62%"]
    ROOT --> KERN["kernel / 28%"]
    ROOT --> LIB["libc / 10%"]
    APP --> SVC["OrderService.handle / 40%"]
    APP --> GC["G1 Young GC / 22%"]
    SVC --> JSON["Jackson.serialize / 25%"]
    SVC --> SQL["JDBC.execute / 15%"]
    KERN --> SKB["tcp_sendmsg / 12%"]
    KERN --> SCHED["schedule / 9%"]
    LIB --> MALLOC["malloc / 6%"]
```

（百分比为示意；真实图中每个框的**宽度**与占比成正比，同层按字母序排列，不表示时间先后。）

```bash
perf record -F 99 -g -p 12345 -- sleep 30
perf script > out.perf
stackcollapse-perf.pl out.perf > out.folded
flamegraph.pl out.folded > cpu.svg
```

读图四条规则：① 找最宽的「平顶」——函数自身宽、下面没有更宽的子调用，就是热点；② 「窄而深」的分支通常是冷路径或错误处理，不值得优化；③ 颜色无语义（默认按模块随机着色）；④ **on-CPU 火焰图不包含阻塞时间**，宽的总和 ≈ CPU 时间，不是墙钟。

**版本差异**：新版 `perf` 自带 `perf script report flamegraph` 可生成 HTML（依赖 d3，部分发行版需额外配置）；经典 `flamegraph.pl` 方案更通用。Java 常用 async-profiler 的 `-e cpu`（见 [死锁与并发问题排查](../backend/java/concurrency/deadlock-and-troubleshooting.md) 4.6）。**追问：看到很宽的 `[unknown]`？** 缺符号，装 `-dbgsym`/`-debuginfo` 或用 `perf buildid-cache`；JIT 代码需要 perf map 或 async-profiler。

### 2.8 off-CPU 分析：时间花在「没运行」上
**结论**：请求慢但 CPU 不高，瓶颈在**不运行**的时间——等锁、等 IO、等调度、等下游。off-CPU 分析统计「任务从让出 CPU 到再次被调度」的时长与当时的栈，正好补上 on-CPU 火焰图的盲区。

| 工具 | 命令 | 说明 |
| --- | --- | --- |
| BCC `offcputime` | `offcputime -f 30 -p 12345` | 输出折叠栈，可直接喂 `flamegraph.pl` |
| bpftrace | `bpftrace -e '...'` 挂 `sched_switch` | 手写版，需先记录入睡时间 |
| `perf` | `perf record -e sched:sched_switch` | 可行但需自行拼时间，工程上更常用 BCC |
| async-profiler | `asprof -e wall -t -i 10ms -d 30 -f wall.html PID` | wall-clock 采样，Running/Sleeping/Blocked 一视同仁 |

**边界**：off-CPU 开销比 on-CPU 高（每次切换都要记录），高频切换下采样本身会扰动系统；`offcputime -f` 输出折叠栈便于画图，`-U`/`-K` 可只保留用户态/内核态栈，用户态栈还需要可展开的符号。**追问：wall 火焰图和 off-CPU 火焰图的区别？** wall 对所有线程按墙钟等间隔采样，**同时包含 on-CPU 与 off-CPU**，适合快速判断「时间花在哪」；off-CPU 只统计不在 CPU 上的区间，适合量化「等锁等了多久」。

### 2.9 perf sched：调度延迟
**结论**：`perf sched` 记录调度事件，回答「任务被唤醒后多久才真正跑上 CPU」。**调度延迟高**意味着 CPU 不够分或亲和性/优先级配置不当，是长尾延迟的常见来源。

```bash
perf sched record -- sleep 5
perf sched latency
```

```text
  Task                  |   Runtime ms  |  Switches  |  Average delay ms |  Maximum delay ms |
  java (12345)          |    4123.456   |    1820    |        0.412      |       38.210      |
  kworker/3:1 (88)      |      12.345   |      40    |        0.031      |        1.204      |
```

（列名随 perf 版本略有差异。）`Maximum delay` 是「从被唤醒到实际获得 CPU」的最大值；在线服务线程出现几十毫秒调度延迟，就足以拉高 P99。进一步用 `perf sched timehist` 看逐次调度时间线。

**边界**：`perf sched record` 记录**全系统**调度事件，开销随 CPU 数和切换频率上升，生产建议限定时长；容器内需要宿主 PID 命名空间与 perf 权限。**追问：调度延迟高但 CPU 利用率只有 50%，可能吗？** 可能——cpuset 限制、亲和性配错、实时线程抢占、大量线程同时被唤醒（惊群），都会造成「有空闲核但任务排不上」。

---
## 3. 内存：available、RSS/PSS、OOM 与泄漏
### 3.1 free 的 available 才是「还能用多少」
**结论**：`free` 列只是「完全没被用的内存」，Linux 会用空闲内存做页缓存，所以 `free` 很小是**正常且健康**的。真正该看的是 **`available`**（`MemAvailable`）：内核估算的「不触发 swap 的前提下还能给新应用用多少」。

```bash
$ free -h
               total        used        free      shared  buff/cache   available
Mem:            62Gi        18Gi       2.1Gi       312Mi        42Gi        43Gi
Swap:          8.0Gi       512Mi       7.5Gi
```

| 列 | 计算 | 含义 |
| --- | --- | --- |
| `used` | `total - free - buff/cache` | 已被应用/内核占用、不可轻易回收的部分 |
| `free` | `MemFree` | 完全空闲，通常很小 |
| `buff/cache` | `Buffers + Cached + SReclaimable` | 可回收的页缓存与 slab |
| `available` | `MemAvailable`（约 3.14 起） | **估算可用量**，扣除了水位线与不可回收部分 |

内核文档对 `MemAvailable` 的定义：由 `MemFree`、`SReclaimable`、文件 LRU 大小与各 zone 低水位计算，「考虑了系统需要保留一些页缓存才能良好运行，也考虑了并非所有可回收 slab 都真的能回收」。

**边界**：`available` 是估算，内存碎片化、大量 `mlock`、`SUnreclaim` 增长时会偏乐观；`used` 也不等于应用 RSS 之和。**追问：`free` 只剩 2GB 为什么不卡？** 因为 42GB 在 `buff/cache` 里，需要时内核会回收；判断压力看 `available` 与 `si/so`。

### 3.2 buff/cache、页缓存与 dirty
**结论**：页缓存让「读文件」接近内存速度、写先落缓存再异步回刷；代价是内存「看起来被占满」，以及**回刷时产生 IO 抖动**（VFS/inode/journal 细节见 [文件系统与页缓存](file-system-and-page-cache.md)）。

| 字段（`/proc/meminfo`） | 含义 | 排查意义 |
| --- | --- | --- |
| `Buffers` | 块设备裸块缓存 | 通常很小 |
| `Cached` | 文件页缓存 + tmpfs/shmem | 大是正常的 |
| `Dirty` | 已修改、等待回刷的页 | 持续很大 → 回刷跟不上写入 |
| `Writeback` | 正在回刷的页 | 大 → 磁盘慢或回刷限流 |
| `SReclaimable` | 可回收 slab（dentry/inode 等） | 可被内存压力回收 |
| `SUnreclaim` | 不可回收 slab | 持续增长要怀疑内核泄漏 |

**边界/代价**：`Dirty` 过大时，一次 `fsync` 或内存回收会触发大量回刷，表现为「周期性 IO 尖峰 + 写延迟抖动」；`vm.dirty_ratio` / `vm.dirty_background_ratio` 控制阈值，调低能平滑但可能降低写吞吐。

### 3.3 RSS / PSS / VSZ / USS
**结论**：`VSZ` 是虚拟地址空间（含未分配物理页的映射），`RSS` 是驻留物理内存（**共享页每个进程都算一遍**），`PSS` 把共享页按共享进程数均摊，`USS` 只算私有页。**多进程共享大量库时，只有 PSS 求和才接近真实占用**。

| 指标 | 来源 | 含义 | 陷阱 |
| --- | --- | --- | --- |
| VSZ / VmSize | `ps`、`/proc/PID/status` | 虚拟内存 | 含未触碰的 `mmap`、预留地址空间 |
| RSS / VmRSS | 同上 | 驻留物理页 | 共享库、共享内存重复计数 |
| PSS | `smaps_rollup` | 共享页按比例均摊 | 需遍历页表，稍慢 |
| USS | smaps 的 `Private_Clean + Private_Dirty` | 进程独占 | 单看会低估 |
| RssAnon/File/Shmem | `/proc/PID/status` | 匿名/文件/共享内存 | 泄漏通常是 RssAnon 增长 |

```bash
$ cat /proc/12345/smaps_rollup
Rss:             1048576 kB
Pss:              786432 kB
Pss_Anon:         524288 kB
Private_Dirty:    655360 kB
```

**边界**：RSS 之和经常远大于物理内存（共享页重复计数），不能用来算「内存够不够」；`smaps_rollup`（约 4.14 起）比逐个读 `smaps` 快，但仍会遍历页表，高频采集要谨慎。**追问：Java 进程 RSS 为什么比 `-Xmx` 大很多？** 堆外还有元空间、线程栈、JIT code cache、direct buffer、glibc arena、页表；`-Xmx4g` 的进程 RSS 6~8GB 很常见。

### 3.4 page fault：缺页是内存与 IO 的桥梁
**结论**：缺页分两类：**minor fault** 不需要 IO（页已在内存，只是没建立映射，如首次访问匿名页、COW），**major fault** 需要读磁盘。**major fault 多 = 内存不足或访问模式差**，会把磁盘延迟带进应用。

```bash
$ ps -o pid,min_flt,maj_flt,rss,cmd -p 12345
    PID  MINFLT  MAJFLT    RSS CMD
  12345  812345     234  1048576 java -Xmx4g ...
```

| 观测 | 命令 | 说明 |
| --- | --- | --- |
| 进程累计缺页 | `ps -o min_flt,maj_flt` | 累计值，看增速 |
| 系统缺页率 | `sar -B 1` 的 `fault/s`、`majflt/s` | `majflt/s` 持续 > 0 要警惕 |
| 缺页事件 | `perf stat -e page-faults,minor-faults,major-faults -p PID` | 精确定位时间段 |
| 内存回收 | `/proc/vmstat` 的 `pgscan_*`、`pgsteal_*` | 直接回收会阻塞分配 |

**边界**：minor fault 本身很便宜（微秒级），大量 minor fault 更可能是分配/释放模式差（频繁 `mmap`/`munmap`）；`perf` 的计数在容器里只覆盖该 cgroup 的进程。**追问：`fork` 后 minor fault 为什么暴涨？** 写时复制：父子共享只读页，任一方写入触发一次 minor fault 并复制一页；这是大内存进程 `fork` 的经典代价。

### 3.5 swap：慢，但不总是坏事
**结论**：swap 用延迟换容量。少量占用且 `si/so` 接近 0 是健康的；**持续的 `si/so` 才叫 thrashing**，此时系统把大量时间花在 IO 上，表现为「CPU 不高、所有请求都慢」。

| 指标 | 位置 | 判读 |
| --- | --- | --- |
| `si` / `so` | `vmstat`（KB/s） | 持续非零 = 正在换入换出 |
| `pswpin/s` / `pswpout/s` | `sar -W 1` | 同上，更细 |
| 每进程 swap | `smaps` 的 `Swap`、`smaps_rollup` | 找出「谁被换出去了」 |
| `vm.swappiness` | `sysctl` | 越高越倾向换出匿名页（默认 60，发行版可能不同） |

**边界**：`swpd` 非零不代表正在换页——已换出的页可能永远不再访问；SSD 上的 swap 比 HDD 快，但仍比内存慢几个数量级；Kubernetes **默认关闭 swap**（kubelet 需显式开启 NodeSwap），容器里看到 swap 多半是宿主机的。**追问：数据库为什么通常禁用 swap？** 延迟 SLA 是毫秒级，一次 major fault 换入不可预测；宁可 OOM 快速失败，也不要进入「所有查询慢十倍」的抖动。

### 3.6 OOM：谁被杀、为什么
**结论**：内存耗尽且回收失败时触发 OOM killer，按 `oom_score`（与 RSS、swap、页表占用正相关，再被 `oom_score_adj` 调整）选进程杀掉。**OOM 不是「内存突然没了」，而是「分配时回收不到足够内存」**。

```bash
$ dmesg -T | grep -iE 'out of memory|killed process'
[...] Out of memory: Killed process 4242 (java) total-vm:8388608kB, anon-rss:4194304kB, file-rss:0kB, shmem-rss:0kB, UID:1000 pgtables:9216kB oom_score_adj:0
```

| 字段 | 含义 |
| --- | --- |
| `total-vm` / `anon-rss` | 虚拟内存总量 / 匿名页驻留（堆、栈） |
| `file-rss` / `shmem-rss` | 文件页驻留 / 共享内存驻留 |
| `pgtables` | 页表占用（GB 级进程不可忽略） |
| `oom_score_adj` | 用户调整值（-1000~1000） |

排查顺序：`dmesg -T` / `journalctl -k` 找记录 → `/proc/PID/oom_score{,_adj}` 看选择 → cgroup `memory.events` 的 `oom`/`oom_kill` 与 `memory.max` → 区分真泄漏与瞬时峰值。

**边界**：OOM killer 杀的是**进程**，不是「最大的分配」；容器里 cgroup OOM 只杀该 cgroup 内的进程，K8s 表现为退出码 **137**（128 + SIGKILL）；`oom_score_adj=-1000` 可保护关键进程，但别用它掩盖泄漏。**追问：容器 OOM 了，节点 `free` 还有很多内存？** 容器的 `memory.max` 是 cgroup 限制，与节点总量无关。

### 3.7 内存泄漏：从增长曲线到分配栈
**结论**：泄漏的判据不是「内存高」，而是**「无流量增长、GC 已执行的前提下，驻留内存单调上升且不回落」**。定位三步：确认曲线 → 定位映射/对象类型 → 抓分配栈。

| 步骤 | 工具 | 看什么 |
| --- | --- | --- |
| ① 确认 | `smaps_rollup` 定时采样、`memory.current` | RssAnon 单调涨；GC 后不降 |
| ② 定位 | `pmap -x`、两次 `smaps` diff | 哪个 mapping / arena 在涨 |
| ③ 抓栈 | heaptrack、valgrind massif、jemalloc prof、memray | 哪个调用路径分配最多 |

```bash
heaptrack ./server && heaptrack_gui heaptrack.server.*.zst
valgrind --tool=massif --massif-out-file=massif.out ./server && ms_print massif.out
MALLOC_ARENA_MAX=2 ./server     # 限制 glibc arena 数，缓解多线程碎片
```

**glibc 的特殊性**：多线程程序每个线程可能创建独立 arena，释放的内存不一定归还 OS，表现为 RSS 高但「没有泄漏」；`malloc_trim(0)` 可主动归还，`MALLOC_ARENA_MAX` 限制 arena 数。**这不是泄漏，是分配器策略**，但会触发 OOM。

**容器/Java**：memcg 看 `memory.stat` 的 `anon`/`file`/`slab`/`pgscan`；JVM 堆内看 heap dump（`jcmd GC.heap_dump`），堆外看 NMT（`-XX:NativeMemoryTracking=summary` + `jcmd VM.native_memory`）。常见「假泄漏」：连接池/缓存无上限、`ThreadLocal` 未清理、热部署类加载器泄漏、Netty `ByteBuf` 未释放。

**边界**：heaptrack/valgrind 有 2~20 倍开销，只能用于复现环境；生产优先低开销采样（jemalloc prof、eBPF `memleak`）或**差分法**（两个时间点 smaps diff）。**追问：RSS 涨但 heap dump 不大，去哪了？** 堆外：direct buffer、JNI、元空间、线程栈、JIT code cache、glibc arena、页表；用 NMT 与 smaps 对照。

### 3.8 slab：内核对象缓存
**结论**：内核用 slab 缓存频繁创建/销毁的对象（dentry、inode、socket、file）。**`SReclaimable` 可回收，`SUnreclaim` 不可回收**；后者持续增长且不回落，才要怀疑内核泄漏。

```bash
$ slabtop -s c -o | head -8
 Active / Total Objects (% used)    : 1234567 / 1300000 (95.0%)
 Active / Total Size (% used)       : 4567.89K / 4800.00K (95.2%)
  OBJS ACTIVE  USE OBJ SIZE  SLABS OBJ/SLAB CACHE SIZE NAME
900000 880000  97%    0.19K  45000       20   7200000K dentry
```

| 缓存 | 触发场景 | 可回收 |
| --- | --- | --- |
| `dentry` / `inode` | 大量文件遍历、目录扫描 | 是（`SReclaimable`） |
| `kmalloc-*` | 内核通用分配 | 视对象而定 |
| `sock_inode_cache` / `TCP` | 大量连接 | 连接关闭后释放 |
| `task_struct` | 线程/进程多 | 进程退出后释放 |

**边界**：`echo 2 > /proc/sys/vm/drop_caches` 能清可回收缓存，但会造成后续 IO 尖峰（缓存全冷），只能用于测试；`SUnreclaim` 泄漏要用 `kmemleak`（需内核启动参数）或 bpftrace 跟踪 `kmem_cache_alloc`。

### 3.9 THP：透明大页的收益与代价
**结论**：THP 把 4KB 页合并成 2MB 页，**减少 TLB miss、提升大内存工作集性能**；代价是**分配延迟（compaction）、内存放大（2MB 粒度）与 `khugepaged` 后台抖动**。延迟敏感服务（Redis、数据库）常选 `madvise` 或关闭。

```bash
$ cat /sys/kernel/mm/transparent_hugepage/enabled
always [madvise] never
$ grep -i huge /proc/meminfo
AnonHugePages:     1048576 kB
Hugepagesize:       2048 kB
```

| 模式 | 行为 | 适用 |
| --- | --- | --- |
| `always` | 尽量用 THP | 大内存、吞吐型、对延迟不敏感 |
| `madvise` | 仅 `MADV_HUGEPAGE` 区域 | 大多数生产服务的折中 |
| `never` | 关闭 | 延迟敏感、内存紧张、易碎片化 |

**版本差异**：约 Linux 6.7 起引入 **mTHP（multi-size THP）**，支持 64KB/128KB/256KB 等中间尺寸（`/sys/kernel/mm/transparent_hugepage/hugepages-64kB/`），缓解「2MB 太大」；6.x 早期仍按 2MB 评估。分配失败/碎片看 `/proc/vmstat` 的 `thp_fault_alloc`、`thp_fault_fallback`、`compact_*`。

**边界**：`always` 下 `khugepaged` 周期性扫描合并，造成 CPU 与内存带宽抖动；THP 让 RSS 以 2MB 为单位膨胀；Redis 官方建议关闭 THP，因为 BGSAVE 的 `fork` + COW 粒度从 4KB 变成 2MB，写放大显著。**追问：怎么证明 THP 导致延迟抖动？** 看 `thp_fault_alloc` 与延迟尖峰是否同周期、`khugepaged` 的 CPU 时间、切 `madvise` 后对比 P99。

---
## 4. 磁盘 IO：iostat、`%util` 陷阱与 blktrace
### 4.1 iostat 的关键列
**结论**：`iostat -x` 的十几列里，先看 **`r/s`、`w/s`（IOPS）、`r_await`/`w_await`（延迟）、`aqu-sz`（队列深度）、`%util`（忙时间比例）**，以及 `rareq-sz`/`wareq-sz`（请求大小，判断随机还是顺序）。

```bash
$ iostat -x 1
Device        r/s     rkB/s  rrqm/s %rrqm r_await rareq-sz   w/s     wkB/s  wrqm/s %wrqm w_await wareq-sz  aqu-sz  %util
nvme0n1    1200.00  48000.00   0.00  0.00    0.18    40.00 800.00  32000.00   0.00  0.00    0.25    40.00    0.35   12.50
```

| 列 | 含义 | 怎么用 |
| --- | --- | --- |
| `r/s` / `w/s` | 每秒读/写完成次数 | 与业务 QPS、写放大对照 |
| `rkB/s` / `wkB/s` | 读/写吞吐（KiB/s） | 与设备带宽上限比 |
| `r_await` / `w_await` | 平均延迟（ms），**含排队** | 与设备基线比（NVMe ~0.1ms，SATA SSD ~0.2ms，HDD ~10ms） |
| `rareq-sz` / `wareq-sz` | 平均请求大小（KiB） | 小（4K~16K）= 随机；大（128K+）= 顺序 |
| `aqu-sz` | 平均队列长度 | 持续 > 设备并行度 = 排队 |
| `%util` | 「有 IO 在途」的时间占比 | **并行设备上的陷阱，见 4.2** |

**边界**：`await` 是平均值，会被大量快 IO 稀释；尾延迟看 `fio` 的 `clat p99` 或 `biolatency`。`aqu-sz` 在旧版 sysstat 里叫 `avgqu-sz`（新版 man page 原话「In previous versions, this field was known as avgqu-sz」），`areq-sz` 也曾叫 `avgrq-sz` 且单位从扇区改为 KiB，跨版本脚本要小心。

### 4.2 `%util` 的陷阱：100% 不等于饱和
**结论**：`%util` 是「设备有 IO 在途的时间比例」，数据来自 `/proc/diskstats` 的 `io_ticks`（按 jiffy 计）。**它在单队列串行设备上接近利用率，在多队列并行设备上完全失效**——NVMe 可以常年 100% 却只跑出 1% 的 IOPS。sysstat 的 man page 明确说明：「对于串行服务的设备，接近 100% 表示饱和；但对于 RAID 阵列和现代 SSD 这类并行服务的设备，这个数字不反映其性能上限。」

| 现象 | 真实含义 | 正确判断 |
| --- | --- | --- |
| HDD `%util=100%`、`aqu-sz` 高 | 单队列饱和 | 加盘、换 SSD、优化随机 IO |
| NVMe `%util=100%`、`aqu-sz` 0.3 | 只是「一直有 IO 在途」 | 看 `await`、IOPS 与设备上限 |
| `%util=100%`、`rkB/s` 很低 | 小随机 IO，IOPS 受限 | 看 `rareq-sz`，考虑预读/合并 |
| `%util` 低、`await` 高 | 请求少但每个都慢 | 设备故障、网络盘、GC |

**替代指标**：加负载实验（加 10% IO，吞吐还涨就是没饱和）、`await` 分位数、`biolatency` 直方图、设备侧 IOPS 上限（`nvme id-ctrl`、datasheet）。**追问：`%util` 还有用吗？** 有——对单队列 HDD/SATA SSD 是最快的饱和信号；对 NVMe 当「是否有 IO」的布尔量即可。

### 4.3 iotop 与 pidstat -d
**结论**：`iostat` 只说「设备忙」，不说「哪个进程」。`iotop` 按进程聚合读写速率，`pidstat -d` 给出每进程 IO 次数、字节与 `iodelay`。

```bash
iotop -oPa                 # 只看有 IO 的进程，累积模式，显示命令行
pidstat -d -p 12345 1      # kB_rd/s、kB_wr/s、iodelay
```

**边界**：`iotop` 依赖 `CONFIG_TASK_IO_ACCOUNTING`，需要 root；统计的是**进程发起的 IO**，不含内核回刷（`kworker`）与预读；容器里看到宿主 PID，要配合 `nsenter`/`kubectl debug`（6.4）。

### 4.4 blktrace / blkparse：块层视角
**结论**：`iostat` 是聚合值，`blktrace` 记录**每个 IO 在块层的完整生命周期**，能回答「延迟是在排队、在驱动、还是在设备」。事件字母：`Q` 入队、`G` 取 request、`I` 插入调度器、`D` 下发驱动、`C` 完成。

```bash
blktrace -d /dev/nvme0n1 -w 10 -o - | blkparse -i -
blktrace -d /dev/nvme0n1 -w 10 -o trace && blkparse -i trace -d trace.bin && btt -i trace.bin
```

`Q2C` 是「进队列到完成」的总延迟，`D2C` 是「下发到完成」的设备侧延迟；两者差值就是**排队时间**。`D2C` 接近 `await` 说明设备本身慢；`Q2C` 远大于 `D2C` 说明排队在块层/调度器。

**边界**：高 IOPS 下开销明显（每 IO 多条记录），生产限定时长；容器里需要访问宿主块设备与 debugfs；NVMe 多队列事件顺序跨 CPU，要按 request 关联而不是按时间戳简单排序。轻量替代：BCC 的 `biolatency`（直方图）、`biosnoop`（逐 IO）。

### 4.5 fio：可控复现
**结论**：怀疑「盘慢」时，用 `fio` 在同型号盘、同 IO 模式下复现，才能区分「设备问题」与「负载问题」。基准可信度取决于是否写清块大小、队列深度、并发数、direct IO、数据集大小与时长。

```bash
fio --name=randread-4k --filename=/dev/nvme0n1 --direct=1 \
    --rw=randread --bs=4k --iodepth=32 --numjobs=4 \
    --ioengine=libaio --runtime=60 --time_based --group_reporting
```

| 参数 | 必须写清的原因 |
| --- | --- |
| `--bs` | 4K 测 IOPS，1M 测带宽，混用结论无意义 |
| `--iodepth` × `--numjobs` | 总队列深度 = 两者乘积，决定能否压满设备 |
| `--direct=1` | 否则测的是页缓存 |
| `--size` / `--runtime` | 数据集小于缓存、时长太短都会高估 |
| `--time_based` | 固定时长，避免「跑完就停」 |

**边界**：`fio` 测的是**裸设备极限**，不是应用极限；应用还有 syscall、文件系统、页缓存、锁与业务逻辑。fio 漂亮但应用慢是常态（详见 [总线、IO 与性能度量](../computer-fundamentals/bus-io-and-performance-metrics.md) 4.6）。

### 4.6 D 状态进程：卡在内核里的任务
**结论**：`D`（uninterruptible sleep）**不响应信号、kill -9 也杀不掉**，通常在等磁盘 IO、NFS 或内核锁。大量 D 状态是「IO 卡死」最直接的证据，也是 load 虚高的来源（2.1）。

```bash
ps -eo pid,stat,wchan:32,comm | awk '$2 ~ /^D/'
cat /proc/12345/stack        # 内核栈，需 root + CONFIG_STACKTRACE
offcputime -f 30 -p 12345    # 含内核栈的 off-CPU
```

`wchan` 显示内核等待函数：`io_schedule` → 块层 IO；`jbd2_*` → ext4 日志提交；`rpc_*` → NFS。**边界**：D 进程只能等 IO 超时或设备恢复；NFS 失联可能需 `umount -f` 或重启；容器里的 D 进程会拖住 cgroup 回收与退出。**追问：load 高、CPU 闲、一堆 D，先看什么？** `iostat await` 与 `dmesg` 的 IO error，先分清「盘慢」还是「盘坏」——坏盘常伴随 `blk_update_request: I/O error` 与 SCSI 重置。

### 4.7 文件系统满与 inode 耗尽
**结论**：「磁盘满」有两种：**块满**（`df -h`）与 **inode 满**（`df -i`）。后者在大量小文件场景更常见，现象是「明明还有空间，却创建不了文件」，报 `No space left on device`。

```bash
$ df -h /data
/dev/nvme0n1p1  500G  500G     0 100% /data
$ df -i /data
/dev/nvme0n1p1 32768000 32768000 0 100% /data
```

| 现象 | 检查 | 处理 |
| --- | --- | --- |
| 块满 | `df -h`、`du -x --max-depth=1 /data` | 清日志、扩容、归档 |
| inode 满 | `df -i`、`find /data -xdev -type f \| wc -l` | 删小文件、合并、换 xfs（动态 inode） |
| 删了文件空间不释放 | `lsof +L1` | 进程仍持有已删除文件的 fd，重启或 `truncate` |
| 保留块 | `tune2fs -l` 的 `Reserved block count` | ext4 默认给 root 留 5%，可调小 |

**边界**：`du` 统计目录树，已被删除但仍被打开的文件不在其中（`lsof +L1` 才看得到）；容器 overlayfs 的「空间满」可能是下层镜像或上层可写层，用 `docker system df`/`crictl` 查。

---
## 5. 网络：连接状态、队列溢出与 DNS
协议细节（握手、拥塞控制、抓包表达式）见 [网络排查与调优](../network/network-troubleshooting-and-tuning.md)，本节只讲**操作系统资源视角**：连接状态、队列、重传、DNS 延迟。

### 5.1 ss：连接与队列
**结论**：`ss` 取代 `netstat`（net-tools 已停止维护），直接读内核 socket 表。排查看三类：**总量**（`-s`）、**监听队列**（`-lnt` 的 Recv-Q/Send-Q）、**TCP 内部状态**（`-ti` 的 rtt/retrans/cwnd）。

```bash
$ ss -s
TCP:   342 (estab 120, closed 180, orphaned 0, timewait 40)
$ ss -lnt
LISTEN  480     511     0.0.0.0:8080
```

**监听 socket 的语义与普通连接相反**：`Recv-Q` 是**已完成握手、等待 `accept()` 的连接数**，`Send-Q` 是 **backlog 上限**。`Recv-Q` 接近 `Send-Q` 说明 accept 队列快满（5.5）。

| 命令 | 用途 |
| --- | --- |
| `ss -tan state established \| wc -l` | 当前 ESTAB 数 |
| `ss -tan state time-wait \| wc -l` | TIME_WAIT 数 |
| `ss -tanp state close-wait` | CLOSE_WAIT 及进程 |
| `ss -ti` | rtt、cwnd、retrans、发送速率 |

**边界**：`ss` 只反映采样瞬间，抖动要 `watch -n1` 或采集到监控；容器里看到的是该 netns 的 socket；`ss -s` 在 socket 极多时不解析完整列表，可能与逐条统计略有出入。

### 5.2 sar -n：吞吐与连接速率
**结论**：`sar -n DEV` 看带宽，`-n EDEV` 看错误与丢包，`-n TCP,ETCP` 看连接建立速率与重传，`-n SOCK` 看 socket 总量。四条合起来才是网络的 USE。

```bash
$ sar -n DEV 1 1
17:30:01  eth0  12000.00  11000.00   7200.00   6800.00   0.00  0.00  0.00  58.20
$ sar -n TCP,ETCP 1 1
17:30:01  active/s passive/s  retrans/s
17:30:02     12.00     340.00      8.00
```

| 指标 | 含义 | 异常 |
| --- | --- | --- |
| `%ifutil` | 网卡利用率 | 接近 100% 且延迟上升 = 带宽瓶颈 |
| `active/s` / `passive/s` | 主动/被动新建连接 | 突增可能是重试风暴或攻击 |
| `retrans/s` | 每秒重传段 | 持续 > 0 且比例 > 1% 要查丢包 |
| `atmptf/s` / `estres/s` | 连接失败/重置 | 与 accept 队列、防火墙、后端崩溃相关 |

**边界**：`%ifutil` 是带宽视角，不反映包速率——小包打满 PPS 时带宽可能只有 30%；虚拟网卡（veth、bond）统计口径与物理网卡不同。

### 5.3 重传与丢包
**结论**：重传 = 网络在「补课」，直接抬高尾延迟。定位顺序：**先确认是本机丢、路径丢、还是对端丢**，再决定查网卡、交换机还是对端。

```bash
nstat -az | grep -E 'TcpRetransSegs|TcpExtTCPLostRetransmit|TcpExtListenOverflows'
ss -ti dst 10.0.0.8
ip -s link show eth0; ethtool -S eth0 | grep -iE 'drop|err|miss'
awk '{print $1, $2}' /proc/net/softnet_stat | head   # 第 2 列是 backlog 溢出丢包
```

| 计数 | 位置 | 含义 |
| --- | --- | --- |
| `TcpRetransSegs` | `nstat` | TCP 重传段总数 |
| `TcpExtTCPLostRetransmit` | `nstat` | 重传本身又丢了（严重拥塞） |
| `rx_dropped` / `tx_dropped` | `ip -s link` | 网卡/协议栈丢包 |
| `softnet_stat` 第 2 列 | `/proc/net/softnet_stat` | backlog 溢出丢包 |
| `time_squeeze` 第 3 列 | 同上 | 软中断预算用完，收包不及时 |

**边界**：少量重传（< 0.1%）正常；无线、跨地域、NAT 环境下重传率天然偏高；`tcpdump` 只能证明「包发没发、收没收到」，不能证明应用有没有处理。

### 5.4 TIME_WAIT 与 CLOSE_WAIT
**结论**：**TIME_WAIT 是主动关闭方的正常状态**（2×MSL，Linux 固定 60 秒），**CLOSE_WAIT 是被动关闭方「收到 FIN 但应用没调 `close()`」**——前者是协议要求，后者几乎总是应用 bug。

| 状态 | 谁进入 | 正常吗 | 堆积原因 | 处理 |
| --- | --- | --- | --- | --- |
| TIME_WAIT | 主动关闭方 | 正常 | 短连接多、主动关闭多 | 连接复用、`tcp_tw_reuse`（仅客户端出向）、扩大端口范围 |
| CLOSE_WAIT | 被动关闭方 | **不正常** | 应用没 `close()`：异常分支漏关、连接池不回收 | 修代码；`ss -tanp state close-wait` 找进程 |

**边界**：TIME_WAIT 占用四元组，不是 fd；服务端作为主动关闭方（HTTP/1.0）会积累大量 TIME_WAIT，但通常不是问题，除非端口耗尽。`net.ipv4.tcp_tw_recycle` 在 Linux 4.12 前后已被移除（NAT 下会误杀），**不要再配**；`tcp_tw_reuse=1` 只对主动发起连接方有效，且依赖时间戳。**追问：为什么必须是 2MSL？** 保证最后一个 ACK 丢失时，对方重传的 FIN 还能被识别并重发 ACK；同时让旧连接残余报文消亡，避免污染相同四元组的新连接。

### 5.5 accept 队列溢出
**结论**：完成三次握手的连接进入 accept 队列，等待应用 `accept()`。队列长度由 `min(backlog, net.core.somaxconn)` 决定；满时新连接被丢弃或忽略（取决于 `tcp_abort_on_overflow`），客户端表现为「握手成功但请求超时」或「连接被重置」。

```bash
$ nstat -az | grep -E 'ListenOverflows|ListenDrops'
TcpExtListenOverflows            320             0.0
TcpExtListenDrops                321             0.0
```

| 参数 | 默认（6.x） | 作用 |
| --- | --- | --- |
| `net.core.somaxconn` | 4096（5.4 起；此前 128） | accept 队列全局上限 |
| `net.ipv4.tcp_max_syn_backlog` | 以目标内核 `sysctl net.ipv4.tcp_max_syn_backlog` 为准 | SYN 半连接队列上限 |
| `net.ipv4.tcp_abort_on_overflow` | 0 | 0 = 忽略新连接（客户端重试）；1 = 发 RST（快速失败） |
| 应用 backlog | nginx 默认 511，Java `ServerSocket` 默认 50 | 实际取 `min(backlog, somaxconn)` |

**边界**：`ss -lnt` 的 `Send-Q` 是**配置上限**，不是当前长度；`Recv-Q` 才是当前排队数。调大 `somaxconn` 只是给上限，**应用 accept 太慢才是根因**（单线程 accept、accept 后同步处理、GC 停顿）。**追问：`ListenOverflows` 增长但业务没报错？** 客户端有重试或连接池预热，溢出被掩盖，但 P99 会抖动，因为重试本身增加延迟。

### 5.6 带宽 vs 延迟
**结论**：**带宽决定一次能搬多少，延迟决定一来一回多久**。高带宽不能弥补高延迟：TCP 吞吐受 `窗口 / RTT` 限制（BDP），跨地域链路上单连接吞吐可能远低于带宽。

```text
BDP（带宽时延积）= 带宽 × RTT
单连接理论吞吐 ≈ 拥塞窗口 / RTT
```

例：RTT 40ms、cwnd 64KB（未开窗口缩放）→ `64KB / 0.04s ≈ 1.6MB/s`，即使链路是 10Gbps。用 `ss -ti dst IP` 看 `rtt`、`cwnd`、`snd_wnd`、`retrans`。**边界**：`ping` 的 RTT 不等于 TCP 的（可能走不同队列/QoS）；带宽打满时延迟也会因排队上升，要一起看。

### 5.7 DNS：最容易被忽视的串行延迟
**结论**：DNS 解析在请求链路最前面，一次慢解析会让所有后续请求一起慢。常见根因：**search domain + `ndots` 放大查询次数**（Kubernetes 默认 `ndots:5`）、上游 DNS 慢、UDP 丢包、conntrack 表满。

```bash
$ dig +stats api.example.com
;; Query time: 23 msec
;; SERVER: 10.96.0.10#53(10.96.0.10)
$ resolvectl statistics    # Cache Hits / Misses、Total Transactions
```

| 现象 | 检查 | 根因 |
| --- | --- | --- |
| 首次慢、后续快 | `dig` Query time、连接池 | 无缓存 / TTL 太短 |
| 每次 3~5 次查询 | `tcpdump -nn port 53` | `ndots:5` + search 列表 |
| 周期性超时（5s/10s） | `/etc/resolv.conf` 的 `timeout`/`attempts` | 上游不可达，重试放大 |
| 大量 UDP 53 丢包 | `nstat` drop、`nf_conntrack_count` | conntrack 表满、安全组限速 |

**实践**：K8s 里把 `dnsConfig.options` 的 `ndots` 调到 2（或用 FQDN 带尾点），并部署 NodeLocal DNSCache；`resolv.conf` 用 `options timeout:2 attempts:2` 控制最坏等待。**追问：为什么 `getent hosts` 比 `dig` 慢？** `dig` 直接查 DNS，`getent` 走 NSS（`/etc/nsswitch.conf`），可能先查 `files`、`myhostname`、`mdns`；排查应用侧解析要用相同 NSS 路径。

---
## 6. 工具图谱与容器内替代方案
### 6.1 工具总表
**结论**：工具没有优劣，只有观测层次不同：**procfs/sysfs 是原始数据，采样工具是聚合视图，追踪工具是事件级真相**。先用低成本工具缩小范围，再用高成本工具确认。

| 工具 | 层次 | 典型用法 | 开销 | 容器内 |
| --- | --- | --- | --- | --- |
| `/proc`、`/sys` | 原始计数 | `/proc/meminfo`、`/proc/PID/status` | 极低 | 部分字段是宿主机的 |
| `top` / `htop` | 进程汇总 | `top -Hp PID`、`top -1` | 低 | 需镜像自带 |
| `vmstat` | 系统汇总 | `vmstat 1` | 低 | 需 procps |
| `pidstat`/`mpstat`/`iostat` | 分进程/分核/分设备 | `pidstat -d 1`、`mpstat -P ALL 1` | 低 | sysstat 包 |
| `sar` | 历史回看 | `sar -u -s 10:00:00` | 低（需采集） | 需宿主采集 |
| `ss` | socket | `ss -lnt`、`ss -ti` | 低 | iproute2 |
| `lsof` | 打开文件/连接 | `lsof -p PID`、`lsof +L1` | 中 | 需安装 |
| `strace`/`ltrace` | syscall/库调用 | `strace -c -p PID` | **高**（每次陷出） | 需 ptrace 权限 |
| `perf` | 采样剖析 | `perf top`、`perf record -F 99 -g` | 中（1%~5%） | 需 perf 权限与符号 |
| `ftrace` | 内核函数追踪 | `trace-cmd`、`/sys/kernel/tracing` | 中~高 | 需 debugfs 权限 |
| `bpftrace`/BCC | 内核/用户态事件 | `biolatency`、`offcputime`、`runqlat` | 低~中 | 需 CAP_BPF/CAP_PERFMON |
| `dmesg`/`journalctl` | 内核/系统日志 | `dmesg -T`、`journalctl -k` | 极低 | 多为宿主日志 |

### 6.2 直接读 procfs / sysfs
**结论**：容器里没工具时，`/proc` 和 `/sys` 就是最可靠的内置工具。记住关键文件，能覆盖 80% 的排查。

| 路径 | 内容 |
| --- | --- |
| `/proc/loadavg` | load + 可运行/总线程数 |
| `/proc/stat` | CPU 时间分解、中断、上下文切换 |
| `/proc/meminfo` | 内存明细（`MemAvailable`、`SReclaimable`） |
| `/proc/pressure/{cpu,memory,io}` | PSI（约 4.20 起） |
| `/proc/PID/status` | 状态、VmRSS、线程数、上下文切换 |
| `/proc/PID/smaps_rollup` | PSS、私有/共享内存汇总（约 4.14 起） |
| `/proc/PID/fd/` | 打开的文件描述符 |
| `/proc/PID/stack`、`wchan` | 内核栈 / 当前等待函数 |
| `/proc/diskstats` | 块设备 IO 计数（`iostat` 数据源） |
| `/proc/net/softnet_stat` | 软中断收包与丢包 |
| `/sys/fs/cgroup/...` | cgroup v2 的 CPU/内存/IO 限额与统计 |

```bash
awk '{print "load:", $1, $2, $3}' /proc/loadavg; grep -E '^(MemTotal|MemAvailable|SwapFree)' /proc/meminfo
```

### 6.3 perf / ftrace / bpftrace 怎么选
**结论**：**perf 适合「谁在耗 CPU」的采样统计**；**ftrace 适合「内核里发生了什么」的函数/事件追踪**；**bpftrace/BCC 适合「带条件的、可编程的事件统计」**。三者可叠加：perf 找热点 → bpftrace 量化分布 → ftrace 看内核路径。

| 需求 | 首选 | 例子 |
| --- | --- | --- |
| CPU 热点函数 | `perf record -F 99 -g` | 火焰图 |
| 调度延迟 | `perf sched` / `runqlat` | 唤醒到运行的延迟分布 |
| 块设备延迟分布 | `biolatency`（BCC） | p50/p99/p999 |
| 谁在阻塞、阻塞多久 | `offcputime` | 折叠栈 → 火焰图 |
| 内核函数调用次数/参数 | `bpftrace` kprobe | `kprobe:vfs_read { @[comm] = count(); }` |
| 系统调用耗时 | `perf trace` / `strace -c` | 按 syscall 聚合 |
| 函数调用图 | `ftrace function_graph` | 内核路径耗时 |

### 6.4 容器内工具缺失怎么办
**结论**：容器镜像追求最小，通常没有 `perf`、`sysstat`、`iotop`。四条路：**读 `/proc`**、**宿主 `nsenter`**、**注入临时容器**、**节点级 exporter**。原则是尽量不在业务容器里装包（污染镜像、放大攻击面、重启即丢）。

| 方式 | 命令 | 适用 |
| --- | --- | --- |
| 读 `/proc` | `cat /proc/PID/status`、`/sys/fs/cgroup/...` | 任何容器，零依赖 |
| `nsenter` | `nsenter -t <宿主PID> -m -u -i -n -p` | 有宿主机 root |
| `kubectl debug`（临时容器） | `kubectl debug -it pod/app --image=busybox:1.36 --target=app` | K8s 1.23+（1.25 稳定） |
| `kubectl debug node` | `kubectl debug node/node-1 -it --image=busybox` | 节点级排查，宿主挂到 `/host` |
| 静态二进制 | `docker cp` / `kubectl cp` busybox | 无包管理器 |
| 节点 exporter | node-exporter、cAdvisor、eBPF exporter | 长期观测 |

```bash
nsenter -t 4242 -m -u -i -n -p -- bash
kubectl debug -it order-7d9f8c6b5-x2k4p --image=nicolaka/netshoot --target=order
```

**边界**：`nsenter` 需要宿主 root 与 `CAP_SYS_ADMIN`；临时容器需要集群允许，部分安全策略禁止；`kubectl debug node` 会在节点上起 Pod，注意清理；容器里的 `/proc/meminfo`、`/proc/loadavg` 默认是宿主机的，**cgroup 文件才是容器的**；namespace 与 cgroup 机制见 [内核机制与容器隔离](kernel-syscall-interrupt-and-containers.md)。

---
## 7. 八个典型案例
### 7.1 CPU 100% 但 QPS 不高
**现象**：CPU 从 40% 涨到 95%，QPS 没变，P99 从 30ms 涨到 200ms。**排查**：`top` → `top -Hp` 找热线程 → `perf top -p PID -g` 看符号 → `perf record -F 99 -g` 出火焰图。热点在业务函数查死循环/正则回溯/大对象序列化；在 `GC Thread` 转 GC 日志；在 `futex`/`spin` 转锁分析。
**根因（示例）**：发布把 `ObjectMapper` 从复用改成每次 `new`，构造开销 + 反射缓存失效，CPU 全花在初始化。
**修复**：复用线程安全的 `ObjectMapper`；加基准防回归；发布前做 CPU profile 对比。
**边界**：`perf` 看到 `queued_spin_lock_slowpath` 说明瓶颈是锁不是计算，转 [死锁与并发问题排查](../backend/java/concurrency/deadlock-and-troubleshooting.md)。

### 7.2 内存持续上涨
**现象**：Java 服务 RSS 每周涨 1GB，最终 OOMKilled；堆 dump 只占 60%。**排查**：`smaps_rollup` 确认 RssAnon/RssFile → `pmap -x` + `smaps` diff 定位 mapping → 堆内 heap dump、堆外 NMT/direct buffer/线程数 → 容器 `memory.stat`、`memory.events`。
**根因（示例）**：Netty `ByteBuf` 在异常分支未 `release()`，direct memory 缓慢泄漏；堆 dump 看不到，NMT 的 `Internal` 段增长。
**修复**：`finally` 释放、开 `-Dio.netty.leakDetection.level=paranoid` 复现、加 direct buffer 监控。
**边界**：RSS 涨不一定是泄漏——页缓存、glibc arena、THP 都会让 RSS 高但可回收；判据是「无流量增长时是否单调、回收后是否回落」。

### 7.3 IO 等待高
**现象**：写入接口 P99 从 20ms 涨到 800ms，`w_await` 从 0.3ms 涨到 25ms，`%util` 100%。**排查**：`iostat -x 1` 看 `w/s`/`wareq-sz`/`aqu-sz` → `iotop -oPa`、`pidstat -d` 找进程 → `blktrace`/`biosnoop` 区分排队与设备慢 → `dmesg` 查 RAID 重建、盘错误。
**根因（示例）**：日志框架每条 `fsync`，且日志盘与数据盘共用一块 SATA SSD，写放大叠加。
**修复**：日志改异步/批量刷盘，日志盘独立，`fio` 验证设备上限，调 `vm.dirty_*` 平滑回刷。

### 7.4 大量 CLOSE_WAIT
**现象**：连接数告警，`ss -s` 显示 `closed` 数万，客户端报超时/重置。**排查**：`ss -tanp state close-wait` 找进程与 fd → `ls /proc/PID/fd | wc -l` 对比 `ulimit -n` → 查代码异常分支是否漏 `close()`、连接池是否回收 → 对照下游是否主动断开。
**根因（示例）**：自定义 HTTP 客户端在 `IOException` 分支直接 `throw`，没关 `InputStream`；下游每次超时留下一个 CLOSE_WAIT，几天后 fd 耗尽。
**修复**：`try-with-resources`/`finally` 关闭；连接池设最大空闲与回收；fd 使用率纳入监控。

### 7.5 容器 OOMKilled
**现象**：Pod 反复重启，`kubectl describe pod` 显示 `Reason: OOMKilled, Exit Code: 137`，节点内存充足。**排查**：确认 limit 与 exit code → `memory.max`/`memory.current`/`memory.events` → `memory.stat` 的 `anon`/`file`/`slab` → 对照 JVM 堆、堆外与页缓存。
**根因（示例）**：limit 2Gi、`-Xmx1536m`，但元空间、线程栈、direct buffer、JIT code、页缓存叠加，峰值超过 2Gi。
**修复**：`-Xmx` 设为 limit 的 60%~70%，设 `MaxMetaspaceSize`/`MaxDirectMemorySize`，或用 `-XX:MaxRAMPercentage`。

### 7.6 CPU throttling 导致长尾
**现象**：容器 CPU 使用率只有 40%，P99 周期飙到 500ms，`kubectl top` 看不出问题。**排查**：`cpu.stat` 的 `nr_throttled`/`throttled_usec` 持续增长 → `cpu.max` 如 `200000 100000` = 2 核/100ms 周期 → 对齐 throttle 与 P99 尖峰 → 看线程数是否在周期前段用光 quota。
**根因（示例）**：limit 2 核，应用 32 线程，CFS 在 100ms 周期前半段耗尽 quota，后半段全部 throttle；平均利用率低但瞬时并发被掐断。
**修复**：提高 limit 或降线程数；内核支持 `cpu.max.burst` 时可配置突发额度（`cpu.stat` 会多出 `nr_bursts`/`burst_usec`）；延迟敏感任务与批处理拆到不同容器。

### 7.7 fd 泄漏
**现象**：运行几天后报 `Too many open files`，新连接全失败。**排查**：`ls /proc/PID/fd | wc -l` 对比 `ulimit -n` → `lsof -p PID | awk '{print $5}' | sort | uniq -c | sort -rn` 看类型（socket/eventpoll/regular）→ `ss -tanp | grep PID` 看 CLOSE_WAIT/ESTAB → 查文件、socket、`Selector`、`WatchService` 是否在异常路径关闭。
**根因（示例）**：`Files.walk()` 返回的 `Stream` 未关闭，每次扫描泄漏一个目录 fd；或 HTTP 响应 body 未消费/关闭。
**修复**：`try-with-resources`；限制并监控 `ulimit -n`；fd 使用率告警兜底。

### 7.8 DNS 解析慢
**现象**：启动后前几分钟接口超时，或每隔几分钟一批 5s 超时。**排查**：`dig +stats` 看 Query time、`getent hosts` 对比 → `tcpdump -nn -i any port 53` 看查询次数与响应 → `/etc/resolv.conf` 的 `ndots`/`search`/`timeout`/`attempts` → `resolvectl statistics` 看缓存命中与丢包。
**根因（示例）**：K8s 默认 `ndots:5`，`api.example.com` 被依次拼成 5 个集群域名查询，全部 NXDOMAIN 后才查绝对域名；上游偶发丢包，重试 2 次 = 10s。
**修复**：`dnsConfig.options` 设 `ndots:2`；关键域名用 FQDN（带尾点）；部署 NodeLocal DNSCache；应用侧加 DNS 缓存。

---
## 8. 边界与误区
### 8.1 平均值掩盖尾延迟
**结论**：`await`、`%CPU`、响应时间都是平均值，**平均值好看不代表体验好**。1000 个请求 990 个 1ms、10 个 1s，平均 11ms，但 1% 的用户在等 1 秒；高 QPS 下每秒成千上万人遇到。**实践**：延迟看 p95/p99/p999 并保留直方图；`iostat await` 配合 `biolatency` 分布；应用侧用 HDR/Prometheus histogram，不要对平均值再平均。

### 8.2 利用率 100% 不等于瓶颈
**结论**：利用率是「忙的时间比例」，不是「能力用尽」。多队列 NVMe、多核 CPU、多通道内存都可以「一直忙但还有余力」——NVMe `%util=100%` 可能只用了 1% IOPS，单核 100% 可能只是单线程瓶颈，带宽 90% 可能 PPS 仍有余量，内存 used 90% 可能大部分是可回收页缓存。**瓶颈判据是「加负载后吞吐不再增长、延迟继续上升」**。

### 8.3 缓存影响基准
**结论**：任何基准不说明**数据集大小、是否绕过缓存、是否预热**，数字都不可信。页缓存让「读文件」变成「读内存」，SLC 缓存让 SSD 前几十秒跑出「缓外」数倍。**防坑**：`fio --direct=1`、数据集大于内存、`--runtime` 足够长、记录预热；应用压测区分冷/热缓存并说明命中率。

### 8.4 观测工具自身的开销与采样偏差
**结论**：观测会改变被观测系统。`strace` 每次 syscall 陷出，可能慢 10~100 倍；`perf` 1%~5%；`blktrace` 在高 IOPS 下可观；bpftrace 的 kprobe 挂超高频函数也有成本。同时采样器只看到「被采到的样本」：on-CPU 看不到阻塞，99Hz 可能错过短函数，省略帧指针时栈不完整。

| 工具 | 量级开销 | 建议 |
| --- | --- | --- |
| `strace -c` | 高（每次 syscall） | 短时、单进程、复现环境 |
| `perf record` | 1%~5% | 生产可短时使用 |
| bpftrace kprobe | 低~中 | 避开 `schedule` 等超高频点 |
| `blktrace` | 中~高 | 限定时长 |
| `tcpdump` | 中（大流量高） | 限包数/过滤表达式 |

**对策**：on-CPU + off-CPU 结合；`-F 99` 避开锁步；保留帧指针或用 DWARF；A/B 对比开关工具前后的吞吐与 P99，确认不是工具拖慢。

### 8.5 容器指标与宿主指标不一致
**结论**：容器里的 `/proc/meminfo`、`/proc/loadavg`、`/proc/cpuinfo` 默认是**宿主机的**（除非挂 lxcfs），而 cgroup 文件是**容器的**。两者混用会得出矛盾结论：CPU 限额看 `cpu.max`/`cpu.stat` 而非物理核数，内存看 `memory.max`/`memory.current` 而非 `MemTotal`，磁盘看 `io.stat` 而非 `iostat`，网络看 netns 而非宿主网卡。

**实践**：容器排查先看 cgroup v2 文件（`/sys/fs/cgroup/...`），再看宿主；K8s 用 cAdvisor/metrics-server 的容器指标，不要用 `kubectl exec` 里的 `free`。

---
## 9. 工程实践：可观测、SLO 与容量
### 9.1 可观测性三支柱
**结论**：**Metrics 告诉你「有没有问题」，Logs 告诉你「发生了什么」，Traces 告诉你「慢在哪一段」**。三者用同一 trace_id / 时间轴关联，才能从告警走到根因。

| 支柱 | 数据形态 | 成本 | 典型用途 |
| --- | --- | --- | --- |
| Metrics | 时序数字（计数器/直方图） | 低（聚合后） | 告警、趋势、容量 |
| Logs | 结构化事件 | 中~高 | 错误详情、审计、复现 |
| Traces | 调用链 span | 中（采样） | 定位慢调用、依赖分析 |

**分层**：资源层用 USE 指标（node-exporter、cAdvisor、eBPF exporter），服务层用 RED（应用埋点、网关），调用层用 tracing（OpenTelemetry）。三层的 `service`/`instance`/`pod` 标签要对齐，否则关联不起来。

### 9.2 SLI / SLO 与告警设计
**结论**：SLI 是实际测量值，SLO 是目标，SLA 是合同。告警应基于**用户可感知的症状**（SLO 消耗），而不是「CPU 高」这类原因指标——CPU 高但用户无感，不该半夜叫醒人。

| 概念 | 例子 |
| --- | --- |
| SLI | 可用性 = 成功/总请求；延迟 = P99 < 300ms 的比例 |
| SLO | 99.9% 可用性 / 30 天 |
| 错误预算 | `30 天 × 24h × 60min × 0.1% = 43.2 分钟` |

**多窗口燃烧率**（SRE Workbook）：1 小时燃烧率 > 14.4（2% 预算/小时）→ page；6 小时 > 6 → ticket。比阈值告警更能反映「预算是否在被快速烧掉」。**边界**：SLO 太严导致过度告警与扩容，太松失去意义；告警要分级并定期回顾误报/漏报。

### 9.3 压测方法与容量规划
**结论**：容量规划不是拍脑袋加机器，而是**找到吞吐-延迟曲线的拐点**，把生产水位设在拐点的 60%~80%。压测要开环、预热、记录错误率与尾延迟。

| 步骤 | 做法 |
| --- | --- |
| ① 定义目标 | QPS、P99、错误率、数据规模 |
| ② 单机压测 | 固定并发/固定速率，逐步加负载 |
| ③ 找拐点 | 吞吐不再线性增长、P99 非线性上升的点 |
| ④ 留水位 | 生产按拐点 60%~80% 规划，预留突发与故障转移 |
| ⑤ 验证 | 全链路压测、故障注入、扩容演练 |

**边界**：压测环境与生产的数据分布、缓存状态、网络拓扑不同，结果只能做量级参考；协调遗漏会让 P99 偏乐观，用开环或 HdrHistogram 校正。

### 9.4 变更、回滚与复盘
**结论**：性能事故的高发点是变更。**灰度 + 可观测 + 一键回滚**是三道防线；复盘的目的不是找责任人，而是找出系统性缺陷，输出可执行动作项。

| 实践 | 要点 |
| --- | --- |
| 灰度 | 1% → 10% → 50% → 100%，每步有指标门禁 |
| 特性开关 | 新逻辑可远程关闭，不必重新发布 |
| 回滚预案 | 镜像/配置快速回退，数据库变更向前兼容 |
| 复盘 | 时间线、影响面、根因与贡献因素、改进项（owner/deadline/验证） |

**追问：复盘一定要「5 Why」吗？** 不一定。5 Why 适合单因果链，复杂系统故障往往是多因素叠加，用「贡献因素清单 + 时间线」更合适；关键是可验证的改进项，不是仪式感。

---
## 10. 高频追问集
**Q1：线上不能装工具，怎么排查？** 优先读 `/proc` 与 `/sys/fs/cgroup`（零依赖）；宿主 `nsenter` 进容器命名空间；K8s 用 `kubectl debug` 临时容器或 `kubectl debug node`；长期方案是 node-exporter/cAdvisor/eBPF exporter。不要往业务镜像里 `apt install`。

**Q2：不能重启，怎么定位？** `perf record`、`bpftrace` 可 attach 到运行中进程；`gdb -p`、`jcmd`、Arthas 可在线取栈；`/proc/PID/stack` 看内核等待；`ss`、`lsof` 看资源。只有 core dump 需要提前配置或 `gcore`。

**Q3：怎么证明是内核问题而不是应用问题？** ① 同一负载在干净内核/另一台机器不复现；② `perf`/`ftrace` 显示时间花在内核路径（`io_schedule`、`futex`、`tcp_*`）；③ 内核计数器（`/proc/vmstat`、`nstat`）异常；④ 升降内核后消失，或用 `git bisect` 定位 commit。

**Q4：如何做无侵入观测？** eBPF（bpftrace/BCC）挂 kprobe/tracepoint，不改代码；`perf` 采样；`ftrace` 事件；`/proc` 计数；tracing 的 sidecar/agent。注意权限（CAP_BPF/CAP_PERFMON）与开销。

**Q5：load average 高但 CPU 空闲，怎么回事？** load 包含 D 状态。`ps -eo stat,wchan` 找 D 进程，`iostat await` 看磁盘，`dmesg` 看 IO error/NFS；也可能是内核锁或虚拟化 steal。

**Q6：`%util` 100% 但 IOPS 很低，是盘坏了吗？** 不一定。先看 `rareq-sz`——小随机 IO 会让设备「一直忙」但吞吐低；再看 `await` 与设备基线。NVMe 的 `%util` 本来就不代表饱和，用 `aqu-sz` + 加负载实验判断。

**Q7：内存够不够，看 free 还是 available？** 看 `available`（`MemAvailable`）。`free` 小是页缓存占用的正常现象；判断压力还要看 `si/so`、`pgscan`、`memory.events`。**泄漏与缓存的区别**：泄漏是无流量增长时 RSS 单调涨、GC 后不回落、`RssAnon` 涨；缓存是 `RssFile`/`Cached` 涨、压力下可回收。

**Q8：容器 OOMKilled 但堆没满，为什么？** RSS = 堆 + 元空间 + 线程栈 + direct buffer + JIT code + 页缓存 + 页表。`-Xmx` 只是堆上限；容器 limit 要覆盖全部 RSS，通常 `-Xmx` 设为 limit 的 60%~70%。

**Q9：TIME_WAIT 太多要不要调 `tcp_tw_recycle`？** 不要。该参数在 Linux 4.12 前后已移除，NAT 下会误杀连接。TIME_WAIT 是正常状态；真要缓解，用连接复用、`tcp_tw_reuse`（仅客户端出向）、扩大端口范围。

**Q10：CPU 使用率不高但 P99 高，先查什么？** 先查 off-CPU：锁（futex）、IO、下游、调度。`offcputime` 火焰图 + 分布式追踪；再看 cgroup throttling（`nr_throttled`）与 `runqlat`。

**Q11：性能优化先做哪一步？** 先用 USE/RED 找到**当前**瓶颈再优化；不要凭直觉换框架/加机器。优化后用同一基准验证，防止「优化了 A，瓶颈转移到 B」。

---
## 11. 参考资料
- 内核文档：`/proc`（`MemAvailable`、iowait 警告）、PSI（约 4.20 起，cpu `full` 自 5.13 恒为 0）、cgroup v2（`cpu.stat`/`memory.events`/`io.stat`）：<https://docs.kernel.org/filesystems/proc.html>、<https://docs.kernel.org/accounting/psi.html>、<https://docs.kernel.org/admin-guide/cgroup-v2.html>
- 内核源码 `kernel/sched/loadavg.c`（load = `nr_running + nr_uninterruptible`，5 秒采样，按 CPU 折叠）：<https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/kernel/sched/loadavg.c>
- `iostat(1)`（`%util` 对并行设备不代表饱和、`aqu-sz` 旧名 `avgqu-sz`）：<https://man7.org/linux/man-pages/man1/iostat.1.html>
- `vmstat(8)`、`ss(8)`、`free(1)`、`proc(5)`：<https://man7.org/linux/man-pages/man8/vmstat.8.html>、<https://man7.org/linux/man-pages/man8/ss.8.html>、<https://man7.org/linux/man-pages/man1/free.1.html>、<https://man7.org/linux/man-pages/man5/proc.5.html>
- `perf` 文档：<https://docs.kernel.org/tools/perf/perf-record.html>
- Brendan Gregg：*The USE Method* <https://www.brendangregg.com/usemethod.html>、*Flame Graphs* <https://www.brendangregg.com/flamegraphs.html>、*Systems Performance* 2nd ed. 2020、*Linux Performance* 工具图谱 <https://www.brendangregg.com/linuxperf.html>
- Netflix, *Linux Performance Analysis in 60,000 Milliseconds*, 2015：<https://netflixtechblog.com/linux-performance-analysis-in-60-000-milliseconds-accc10403c55>
- Tom Wilkie, *The RED Method*：<https://grafana.com/blog/2018/08/02/the-red-method-how-to-instrument-your-services/>
- Google SRE Book / Workbook（SLI/SLO、错误预算、燃烧率）：<https://sre.google/books/>
- bpftrace <https://bpftrace.org/>、BCC <https://github.com/iovisor/bcc>、FlameGraph <https://github.com/brendangregg/FlameGraph>、heaptrack <https://github.com/KDE/heaptrack>、fio <https://fio.readthedocs.io/>
- 兄弟专题：[总线、IO 与性能度量](../computer-fundamentals/bus-io-and-performance-metrics.md)、[网络排查与调优](../network/network-troubleshooting-and-tuning.md)、[死锁与并发问题排查](../backend/java/concurrency/deadlock-and-troubleshooting.md)

---
## 附：一页速记
**方法**：① 先分类（资源/软件/依赖），USE 对内、RED 对外；② 60 秒清单先排除；③ 先取证再止损；④ 变更时间轴是第一嫌疑；⑤ 四象限里右上（高利用+高排队）才是瓶颈。

**CPU**：load = `nr_running + nr_uninterruptible`，**D 状态计入**、5 秒采样、容器里是宿主值；`%wa` 不是 CPU 忙，`%st` 是虚拟化偷走，`%sy` 高查 syscall/锁/软中断；饱和看 `r`、PSI cpu `some`、`runqlat`、`nr_throttled`；`perf record -F 99 -g` → 火焰图；on-CPU 看不到阻塞，用 `offcputime`；`perf sched` 看调度延迟。

**内存**：看 `available` 不是 `free`；RSS 共享页重复计数，**PSS 才可加总**；major fault 才带 IO；`si/so` 持续非零 = thrashing；OOM 看 `dmesg`/`memory.events`，容器退出码 137；泄漏 = 无增长流量下 RSS 单调涨，`smaps_rollup` → `pmap` → heaptrack/NMT；`SUnreclaim` 涨查内核；THP 有延迟代价。

**磁盘**：看 `r/s`、`w/s`、`await`、`aqu-sz`、`rareq-sz`；**`%util` 100% ≠ 饱和**（NVMe/RAID），用 `aqu-sz` + 加负载实验；`iotop`/`pidstat -d` 找进程；`blktrace` 看 Q→D→C；`fio` 复现；D 状态看 `wchan`/`stack`；块满看 `df -h`、inode 满看 `df -i`、删了不释放看 `lsof +L1`。

**网络**：`ss -lnt` 的 Recv-Q = accept 队列、Send-Q = backlog；`nstat` 看 `ListenOverflows`；TIME_WAIT 正常（60s），CLOSE_WAIT 是应用没 close，`tcp_tw_recycle` 已移除；重传看 `nstat`/`sar -n ETCP`；带宽 ≠ 延迟（BDP）；DNS 查 `ndots`、上游与 conntrack。

**工程**：Metrics 看有没有问题、Logs 看发生了什么、Traces 看慢在哪；SLO 99.9% → 30 天预算 43.2 分钟；按燃烧率告警；压测找拐点、水位 60%~80%；灰度 + 门禁 + 回滚；复盘输出可执行项。

> 一句话：性能排查不是「猜哪个资源慢」，而是**用最小代价的观测，把现象收敛到唯一可验证的假设**；工具是手段，USE 的检查表思维与「先取证、后止损、再验证」的纪律才是核心。

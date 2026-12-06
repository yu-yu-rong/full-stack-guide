# 计算机基础常见面试题总结

> 一句话概括：计算机基础面试考的从来不是"背名词"，而是"你能否沿着一行代码的执行路径，说清楚它在 **CPU 流水线、缓存一致性、数据表示、链接装载与 IO 设备**上各发生了什么、哪里会变慢或出错、以及这些抽象泄漏时你如何定位"。

预计阅读时间：大约 90 分钟

本文按"一行代码从源码到 CPU 执行"的路径组织：系统总览与性能度量 → CPU 执行指令 → 存储层次与缓存 → 数据表示 → 编译链接与装载 → 总线与 IO → 容量估算 → 与操作系统的衔接 → 快问快答。多数题目给出**一句话结论 + 展开要点 + 追问方向**，机制细节交给五篇专题。

版本基线：**x86-64 与 ARMv8-A（AArch64）双基线**；浮点遵循 **IEEE 754-2019**；字符编码以 **Unicode 16.0（2024-09，154,998 字符；最新 18.0 为 2026-09）** 为内容基线；调用约定以 **System V AMD64 ABI** 与 **AAPCS64** 为准；目标文件为 **ELF**；系统软件为 **Linux 6.x + glibc 2.39+**。延迟、带宽、CPI 只承诺**量级**并标注年代/来源，不把单机测量包装成普适常数。

---

## 0. 怎么用这篇文档

### 0.1 答题四段式

| 层次 | 内容 | 作用 |
| --- | --- | --- |
| ① 结论 | 一句话给出判断 | 让面试官知道你有整体认知 |
| ② 机制 | 关键实现原理，2~4 个点 | 证明不是背的 |
| ③ 边界 | 什么时候不成立 / 代价是什么 | **区分中级和高级的分水岭** |
| ④ 实践 | 你在项目里怎么用、踩过什么坑 | 把知识变成经验 |

示例（`0.1 + 0.2 !== 0.3`）：

> **结论**：IEEE 754 binary64 下结果是 `0.30000000000000004`，不是语言 bug。
> **机制**：1+11+52 位（53 位有效）；0.1/0.2 无法用有限二进制精确表示，先各自舍入；精确和落在两个相邻 double 的中点，默认"平局取偶"选了较大的。
> **边界**：C/Java/Python/JS 只要用 binary64 结果都一样；float 误差更大，decimal/BigDecimal 按十进制规则。
> **实践**：金额用整数分或 BigDecimal；浮点比较用 ULP/相对误差；不要用 `toFixed` 当精确舍入。

### 0.2 面试官的四个考察层次

| 层次 | 典型问法 | 期望 |
| --- | --- | --- |
| 会不会用 | 结构体 padding、`volatile`、静态库 vs 动态库 | 知道概念与现象 |
| 懂不懂原理 | MESI 迁移、store buffer 与屏障、GOT/PLT | 讲清硬件/链接器因果 |
| 能不能扛事 | CPU 100%、P99 抖动、动态库找不到 | 有工具链与排查顺序 |
| 有没有判断力 | 该不该上 SIMD/大页/无锁，该不该为 5% 加复杂度 | 能说"不优化"的理由 |

### 0.3 阅读路线

| 读者 | 建议章节 |
| --- | --- |
| 初级（1 年内） | 1.1、1.2、1.5、2.1、3.1、4.1~4.4、5.1、9 |
| 中级（1~3 年） | 2、3 全部，4.4~4.8，5.2~5.6，6.1~6.3 |
| 高级（3 年+） | 3.3~3.5、3.8、5.4~5.7、6.4、7.2、8.1~8.6 |
| 选型/架构 | 1.4、2.5~2.8、3.7、6.3~6.5、7.2~7.5 |

### 0.4 本主题专题目录

| 专题 | 文件 | 一句话内容 |
| --- | --- | --- |
| CPU 架构与内存一致性：从指令流水线到 MESI 与内存屏障 | [cpu-architecture-and-memory-consistency.md](cpu-architecture-and-memory-consistency.md) | 流水线/乱序/预测、MESI/MOESI、store buffer、x86 TSO 与 ARM 弱模型、屏障 |
| 存储层次与 CPU 缓存：延迟数量级、缓存行与伪共享 | [storage-hierarchy-and-cache.md](storage-hierarchy-and-cache.md) | 金字塔、组相联、局部性、伪共享、缓存友好代码、perf 排查 |
| 数据表示与编码：补码、IEEE 754 浮点、字符编码与字节序 | [data-representation-and-encoding.md](data-representation-and-encoding.md) | 补码与溢出、IEEE 754、UTF-8/UTF-16、大小端、对齐与结构体 |
| 编译、链接与装载：从源码到进程地址空间 | [compile-link-load-and-runtime.md](compile-link-load-and-runtime.md) | 四阶段、ELF、静态/动态链接、PIC/GOT/PLT、栈帧与 ABI、ASLR |
| 总线、IO 与性能度量：DMA、SSD、CPI 与 Amdahl | [bus-io-and-performance-metrics.md](bus-io-and-performance-metrics.md) | PCIe/DMA/中断、HDD/SSD/NVMe、IOPS、CPI/IPC、Amdahl、基准测试 |
| 高频面试题速记（80% 场景版） | [interview-high-frequency.md](interview-high-frequency.md) | 只收约 80% 面试场景的高频题，面试前 15 分钟速览 |

> 五篇专题与本篇配套。

### 0.5 本文目录

1. 计算机系统总览与性能度量
2. CPU 如何执行指令
3. 存储层次与缓存
4. 数据在计算机中如何表示
5. 从源码到运行中的进程
6. 总线、IO 与外部设备
7. 工程场景与容量估算
8. 与操作系统的衔接
9. 快问快答 40 题
10. 面试答题模板与反问
11. 参考资料
12. 附：一页速记

---

## 1. 计算机系统总览与性能度量

### 1.1 冯·诺依曼体系与五大部件

**结论**：现代计算机仍是冯·诺依曼体系：**运算器、控制器、存储器、输入、输出**五大部件，核心是"**存储程序**"——指令和数据都以二进制放在同一存储器，CPU 按 PC 逐条取指执行。

```mermaid
flowchart LR
    IN["输入设备"] --> MEM["存储器<br/>指令 + 数据"]
    CPU["CPU<br/>控制器 + 运算器 + 寄存器"] <--> MEM
    MEM --> OUT["输出设备"]
    CPU --> OUT
```

| 部件 | 现代对应 | 备注 |
| --- | --- | --- |
| 运算器 | ALU / FPU / SIMD | 整数、浮点、向量 |
| 控制器 | 取指/译码/调度/退休 | PC、IR |
| 存储器 | 寄存器、L1~L3、DRAM、SSD | 存储层次 |
| 输入/输出 | 网卡、磁盘、键盘、显示器 | 经总线/IO |

**三个直接后果**：

1. **指令即数据**：JIT 可把机器码写进可执行内存；缓冲区溢出也可把数据写成指令——这是 NX/W^X 的根源。
2. **PC 是核心状态**：调用、返回、异常、中断本质都是改 PC。
3. **冯·诺依曼瓶颈**：CPU 与存储器通路有限，CPU 速度远快于 DRAM 延迟，形成"内存墙"；缓存、预取、乱序、SIMD 都在缓解它。

**边界**：L1 I-cache/D-cache 分离是 **Modified Harvard**，但 L2/L3/DRAM 统一；GPU SIMT、数据流加速器局部偏离"逐条取指"，主机侧仍是冯·诺依曼；多核/NUMA 下"一个存储器"变成多个节点（3.7）。

**追问：为什么 L1 分 I-cache 和 D-cache？** 取指与访存同周期争存储器端口，分开可并行；代价是两套缓存，自修改代码要同步 I-cache。

### 1.2 指令周期、时钟与 CPI

**结论**：一条指令通常经历 **IF 取指 → ID 译码 → EX 执行 → MEM 访存 → WB 写回**；性能基本公式：

```
CPU 时间 = 指令数 IC × CPI × 时钟周期 T = IC × CPI / 主频 f
```

| 阶段 | 做什么 | 关键部件 |
| --- | --- | --- |
| IF | PC 取指、PC 自增 | PC、I-cache、预测器 |
| ID | 译码、读寄存器 | 译码器、重命名 |
| EX | ALU、地址计算、分支 | ALU、AGU、FPU |
| MEM | load/store | LSU、TLB、store buffer |
| WB | 写回寄存器 | 退休逻辑 |

算例：`2×10^9` 条指令、CPI 1.5、3 GHz → `2e9 × 1.5 / 3e9 = 1.0 s`。

**MIPS/FLOPS** 只适合同 ISA/同负载，跨 ISA 指令粒度不同；FLOPS 还要看精度与峰值/实测。

**边界**：CPI 不是常数。命中好、并行好时可 <1（超标量）；频繁 miss/分支失败可到 5~10。"CPI=1"只是五级标量流水的理想值。

**追问：主频越高越快吗？** 不。`IC × CPI × T` 三者共同决定；Pentium 4 深流水冲高频但分支惩罚/功耗失控，被更宽更短的 Core 反超；Apple M 系列低频高 IPC。内存墙也让访存密集型程序不随主频线性变快。

### 1.3 IPC、超标量与负载类型

**结论**：`IPC = 1/CPI`。现代高性能核是超标量 + 乱序：每周期取指/译码 4~8 条、发射 6~10 个微操作、退休 4~8 条，整数负载实测 IPC 常 2~4；这是上限，不是保证。

典型 CPI：寄存器整数/可向量化 0.25~0.5（发射宽度/依赖链），分支密集 2~5（冲刷），指针追逐 5~20（load 延迟），流式访存 1~5（DRAM），频繁 syscall/锁 10+（内核态/缓存行乒乓）。

**边界**：IPC 是结果指标，换编译器/布局/CPU 都会变。先用 `perf stat` 看 IPC、cache-misses、branch-misses，再判断前端、后端还是内存受限。

### 1.4 Amdahl 定律与扩展性

**结论**：固定问题规模下，并行加速上限：

```
S(N) = 1 / ((1-p) + p/N)      // p 可并行比例，N 并行度
```

| p | 8 核 | 无限核 |
| --- | --- | --- |
| 0.50 | 1.78× | 2× |
| 0.90 | 4.71× | 10× |
| 0.95 | 5.93× | 20× |
| 0.99 | 7.48× | 100× |

**Gustafson**：问题规模随核数增长时 `S = (1-p) + pN`，大规模并行可近线性。**USL** 加入协调开销 `C(N)=N/(1+σ(N-1)+κN(N-1))`，κ>0 时曲线见顶后下降，解释缓存一致性/锁/跨 NUMA 的代价。

**边界**：Amdahl 假设串行部分不变、并行无开销；现实有负载不均、同步、带宽争抢、GC。超线性加速可能来自总缓存变大（工作集落入 L3），不是定律失效。

**追问：128 核能快 100 倍吗？** 先问串行比例与协调开销。理论 p=0.99 上限 100×，但跨 NUMA、锁、缓存行会把实际压到几十倍。工程上先消除串行瓶颈。

### 1.5 延迟数量级

| 操作 | 典型延迟 | 周期 @3GHz | 人类尺度（1 cycle=1s） |
| --- | --- | --- | --- |
| 寄存器 | <1 ns | <1 | <1 秒 |
| L1 命中 | ~1 ns | 3~5 | 3~5 秒 |
| L2 命中 | ~4 ns | 12~20 | 12~20 秒 |
| L3 命中 | 10~40 ns（视平台/跨 die） | 30~120 | 30 秒~2 分 |
| DRAM | 80~120 ns | 240~360 | 4~6 分 |
| NVMe 4K 随机读 | 20~100 µs | 6 万~30 万 | 0.7~3.5 天 |
| SATA SSD 4K 随机 | 50~150 µs | 15 万~45 万 | 1.7~5 天 |
| HDD 寻道+旋转 | 10~13 ms | 3000 万~3900 万 | 约 12~15 个月 |
| 同机房 RTT | 0.1~0.5 ms | 30 万~150 万 | 3.5~17 天 |
| 跨洲 RTT | 100~200 ms | 3 亿~6 亿 | 10~20 年 |

换算：`1 s=10^3 ms=10^6 µs=10^9 ns`；3 GHz 一周期约 0.333 ns；1 Gbps≈125 MB/s；10 Gbps≈1.25 GB/s。一次 NVMe 随机读比 L1 慢 4~5 个数量级。

**来源/年代**：Jeff Dean（2012）与 Colin Scott 交互版（2020 前后）；NVMe/PCIe 提升快，DRAM 延迟改善慢，HDD 停滞。L3 延迟视是否跨 die、inclusive/non-inclusive 在 10~40 ns 间波动。

**边界**：这是单次延迟，不是吞吐。顺序读 1 MB 由带宽决定；随机 4K 的 IOPS 由延迟和队列深度共同决定（6.5）。

### 1.6 基准测试陷阱

| 陷阱 | 表现 | 对策 |
| --- | --- | --- |
| 死代码消除 | 结果没人用，循环被删 | 写入 `volatile` 全局/`DoNotOptimize` |
| 常量折叠/内联 | 输入是常量，运行时没干活 | 输入来自文件/随机数 |
| 预热不足 | JIT 未编译、页缓存冷、未升频 | warmup 后统计稳态 |
| 频率/散热 | 短跑高频、长跑降频 | 固定 governor、记录频率 |
| 缓存/NUMA | 第二次数据已在 cache | 重置工作集、绑核绑内存 |
| 计时精度 | `time()` 测微秒；墙钟当 CPU 时间 | `CLOCK_MONOTONIC`、`perf stat` |
| 平均值 | 平均 1 ms，P99 100 ms | 报 P50/P95/P99 |
| 协调遗漏 | 慢时降低施压，长尾被低估 | 固定到达率、开放模型 |

**真实翻车**：经典"排序后分支预测更快"实验，`clang -O2` 把循环向量化后本机实测 0.048 s vs 0.050 s（几乎无差异）；`-O0` 才有 2.62× 差距——先看汇编，结论要绑定编译器/优化级别/CPU。

**边界**：微基准用于**比较实现**，不预测线上绝对值；生产有噪声邻居、cgroup 限额、GC、网络抖动。

**追问：怎么证明优化有效？** 同机同输入、固定频率/绑核、多次取中位数与 P99；`perf stat` 对比 cycles/instructions/cache-misses/branch-misses；最好 A/B 灰度看生产指标。

---

## 2. CPU 如何执行指令

### 2.1 五级流水线与三类冒险

**结论**：流水线把五阶段重叠，理想每周期完成一条（CPI=1）；但**结构、数据、控制**冒险会停顿或冲刷。

```mermaid
flowchart LR
    IF["IF 取指"] --> ID["ID 译码"] --> EX["EX 执行"] --> MEM["MEM 访存"] --> WB["WB 写回"]
    ID -.->|"数据冒险：转发/停顿"| EX
    EX -.->|"控制冒险：预测/冲刷"| IF
```

| 冒险 | 成因 | 解法 | 代价 |
| --- | --- | --- | --- |
| 结构 | 争同一硬件（取指 vs 访存） | 分离 I/D cache、加端口、停顿 | 面积/功耗 |
| 数据 RAW | 用前一条未写回的结果 | 转发/旁路；load-use 停 1 拍 | 转发延迟 |
| 数据 WAR/WAW | 寄存器复用假依赖 | 寄存器重命名 | 重命名表 |
| 控制 | 分支结果未定 | 预测、延迟槽、冲刷 | 预测失败惩罚 |

**边界**：深流水（Pentium 4 31 级）提高主频，但分支失败冲刷更贵、功耗更高；现代更倾向"适中深度 + 宽发射 + 大 ROB"。

**追问：转发为什么不能解决所有数据冒险？** `load` 后立刻使用，数据要到 MEM 末尾才拿到，来不及送到 EX 开头，只能停 1 拍（load-use hazard）。

### 2.2 分支预测

**结论**：取指时分支结果未知，必须预测；错了冲刷已取入的错误路径，代价约 **15~20 周期（最好情况），目标不在 i-cache 时可上百**。

| 预测器 | 原理 |
| --- | --- |
| 静态 | 向后 taken、向前 not taken；编译期 hint |
| 2-bit 饱和 | 连续两次错才翻转 |
| 相关/TAGE | 全局/局部历史 + 多表投票，现代主流 |
| BTB | 缓存分支目标地址 |
| RAS | 预测函数返回地址 |

经典实验：`if (data[i] >= 128) sum += data[i];` 随机数据不可预测，排序后长串同向；但编译器可能生成 `cmov`/SIMD，`-O2` 下测不出差异。

无分支写法：`y = (x ^ (x >> 31)) - (x >> 31);`（取绝对值），编译器也可生成 `cmov`。

**边界**：50/50 随机分支预测器无能为力，无分支通常更快；但 `cmov` 会拉入两条路径的依赖，若一条是昂贵访存可能更慢；分支预测也是 Spectre 入口（2.8）。

**追问：为什么排序后更快？** 分支方向呈"长串相同 + 一次切换"，预测器易学；随机数据每次都可能变。仅在分支未被编译器消除时成立。

### 2.3 乱序执行与 ROB

**结论**：前端按序取指/译码，后端在保留站等操作数就绪后乱序发射，结果写 **ROB**，最后**按序提交**；既隐藏长延迟，又保证语义与精确异常。

结构量级：前端 4~8 宽取指/译码；重命名数百物理寄存器；保留站数十~数百项；ROB 300~500+；Load/Store 队列数十~数百。

**为什么按序提交**：乱序中若某指令异常而前面未完成，状态会乱；ROB 让所有指令按程序顺序退休，异常只在退休时报告。

**边界**：ROB/队列满则前端停；依赖链长、工作集大时乱序救不了；内存依赖预测可能猜错要回滚；功耗/面积高，E 核更窄更顺序。

**追问：乱序会让结果乱吗？** 不会，依赖由重命名/保留站保证，控制由预测+冲刷保证，提交按序；单线程看到顺序语义，多线程还要看内存模型。

### 2.4 SIMD 与向量化

**结论**：SIMD 一条指令处理多个数据。x86：SSE 128 → AVX2 256 → AVX-512 512；ARM：NEON 128 固定、SVE/SVE2 128~2048 可变。

SSE/SSE2 128 位（4 float）、AVX2 256 位（8 float）、AVX-512 512 位（16 float，掩码/32 寄存器，部分消费核禁用）；ARM NEON 128 位，SVE/SVE2 128~2048 位可变。

```c
// AVX2 点积核心：8 个 float 一次 FMA
__m256 acc = _mm256_setzero_ps();
for (int i = 0; i + 8 <= n; i += 8)
    acc = _mm256_fmadd_ps(_mm256_loadu_ps(a+i), _mm256_loadu_ps(b+i), acc);
// 尾部标量处理
```

自动向量化：`gcc -O3 -march=native -fopt-info-vec-optimized`；`clang -Rpass=loop-vectorize`。

**边界**：内存带宽受限时 SIMD 几乎不提升；未对齐/尾部有开销；部分 Intel 512 位降频，12~14 代消费核 E 核不支持 AVX-512；AMD Zen 4 用 256 位双泵；intrinsic 绑定平台，需运行时派发。

**追问：为什么加 SIMD 反而慢？** 先看是否 memory-bound，再看降频、gather/scatter、尾部；确认编译器没有"向量化失败但保留运行时检查"。

### 2.5 大小核与异构调度

**结论**：P 核宽发射、高主频、常支持 SMT，负责延迟敏感；E 核更窄、低频、能效优先，负责后台/吞吐。调度器要知道核类型才能放对线程。

| 维度 | P-core | E-core |
| --- | --- | --- |
| 目标 | 单线程延迟/峰值 | 每瓦性能/吞吐 |
| 微架构 | 宽、深、窗口大 | 窄、浅、窗口小 |
| 频率/SMT | 高 / 通常支持 | 低 / 通常不支持 |

机制：Intel Alder Lake（2021-11）起 **Thread Director** 用硬件反馈给 OS；Linux 有 EAS/ITMT；Apple 用 QoS 类指导 P/E。

**边界**：线程迁移丢缓存热度；延迟敏感线程应绑 P 核；JVM GC/数据库 worker 若按逻辑核数设置，可能大量落在 E 核导致尾延迟；服务器也有纯 E 核产品（Sierra Forest），E 不等于弱。

**追问：为什么游戏/数据库要绑核？** 避免 P/E 迁移、避免与 SMT 兄弟争抢、保证缓存局部性；用灵活性换确定性，前提是负载稳定、核数足够。

### 2.6 x86 与 ARM 的差异

**结论**：差异不只是 CISC/RISC，而是指令编码、寄存器、内存模型、特权模型、生态的系统性差异；现代 x86 把变长指令译成微操作，现代 ARM 也很宽很深。

| 维度 | x86-64 | ARMv8-A |
| --- | --- | --- |
| 指令长度 | 变长 1~15 B | 固定 32 位 |
| 风格 | CISC 遗产、内存操作数 | Load-Store |
| 通用寄存器 | 16 | 31 + SP/PC |
| 条件 | EFLAGS + cmov/setcc | NZCV + 条件分支/选择 |
| 内存模型 | TSO（较强） | 弱模型 |
| 原子 | `lock` + `cmpxchg` | `LDXR/STXR`、LSE |
| 参数 | rdi/rsi/rdx/rcx/r8/r9 | x0~x7 |

**误区**：x86 内部拆微操作，执行核心与 RISC 类似；ARM 省电更多来自 SoC 集成/工艺/设计目标；ARM 可跑 x86 软件（Rosetta 2 AOT+JIT，模拟 TSO，有开销）。

**工程影响**：同一段无锁代码在 x86"跑一万次都对"，迁 ARM 可能偶发失败，因为 TSO 不允许 LoadLoad/LoadStore/StoreStore 重排，ARM 允许。**可移植无锁必须用 acquire/release**（3.4）。

**追问：Apple Silicon 为什么能效好？** 宽深乱序 + 大缓存 + 统一内存 + 先进工艺 + SoC 集成 + 软硬协同；ISA 只是一环。

### 2.7 RISC-V 与开放指令集

**结论**：RISC-V 是开放、模块化 ISA：RV32I/RV64I + 扩展（M/A/F/D/C/V）+ 特权架构（M/S/U），无需授权费，适合嵌入式、AI 加速器、定制 SoC。RV64GC 是 Linux 常见基线；**RVA23**（2024-10 ratified）把 V 向量与 Hypervisor 列为强制，是 Android RISC-V ABI 基线。

**边界**：扩展组合多导致碎片化，profile 用来统一；高性能核与软件生态仍在追赶；"取代 x86/ARM"要谨慎，嵌入式/加速器先落地。

**追问：RISC-V V 与 ARM SVE 像吗？** 都是可变长度向量；RISC-V 用 `vsetvli` 动态设长度、支持长度无关编程，SVE 用谓词寄存器，目标都是二进制跨代兼容。

### 2.8 推测执行与侧信道

**结论**：乱序+推测会在"架构上不该执行"的路径留下微架构副作用（缓存/预测器状态），攻击者用缓存计时把它变成 covert channel。2018 年 **Spectre**（v1 边界绕过、v2 分支目标注入）与 **Meltdown**（乱序读内核映射）是代表。完整机制、变体与缓解演进见 [CPU 架构专题 3.6 推测执行的边界](cpu-architecture-and-memory-consistency.md#36-推测执行的边界spectre-与-meltdown)。

| 漏洞 | 机制 |
| --- | --- |
| Spectre v1 | 训练预测器，让越界 load 推测执行，把秘密带入缓存 |
| Spectre v2 | 污染 BTB，让受害者间接跳转跳到 gadget |
| Meltdown | 乱序越过页表权限检查，读内核内存（主要 Intel/部分 ARM） |
| BHI | 分支历史注入，绕过 eIBRS（2022） |

缓解：KPTI（用户页表不映射内核，syscall 变慢）、retpoline（间接跳转改 return thunk）、IBRS/IBPB/STIBP/SSBD、`array_index_nospec`/`lfence`、微码+OS 更新。

**边界**：侧信道是微架构状态泄漏，无法靠一条指令修复；KPTI 对 syscall 密集负载可能 5%~30% 退化；云多租户/浏览器高风险，普通业务优先"不执行不可信代码 + 打补丁"。

**追问：为什么同一漏洞在 ARM 上不成立？** 缓存层次、推测深度、页表隔离、BTB 共享不同；不要用"某架构没事"做安全结论。

---

## 3. 存储层次与缓存

### 3.1 存储层次与局部性

**结论**：存储层次用"容量换速度"，越靠近 CPU 越快、越小、越贵；程序性能取决于能否把访问集中在高层。支撑它的是**时间局部性**（刚访问的还会访问）与**空间局部性**（相邻地址一起访问）。

```mermaid
flowchart TB
    R["寄存器 ~0.3 ns / KB"] --> L1["L1 ~1 ns / 32~128 KB"]
    L1 --> L2["L2 ~4 ns / 0.5~2 MB"]
    L2 --> L3["L3 10~40 ns / 8~96 MB"]
    L3 --> D["DRAM 80~120 ns / GB~TB"]
    D --> S["NVMe 20~100 µs / TB"]
    S --> H["HDD 10~13 ms / TB"]
```

**实测**：4096×4096 `int` 矩阵（64 MB）按行 vs 按列求和，本机 Apple M3 + clang 21 `-O2` 约 **0.012 s vs 0.25 s，约 20 倍**（随编译器和循环写法 10~20 倍）——行优先连续命中缓存行，列优先步长 16 KB 几乎每次新行。

**边界**：链表/树/哈希随机访问没有空间局部性，指针追逐每次等 DRAM；流式大文件没有时间局部性，缓存帮不上；工作集刚超过 LLC 会"缓存抖动"，命中率断崖。

**追问：为什么不用一级超大缓存？** 大缓存慢（距离、比较器、功耗），分级让多数访问命中小而快的 L1，少数逐级回退；L3 还承担多核共享/一致性目录。

### 3.2 缓存行、组相联与地址划分

**结论**：缓存以**缓存行**搬运。x86 主流 **64 B**，Apple Silicon **128 B**（本机 `sysctl hw.cachelinesize` 返回 128），ARM Cortex-A 常见 64 B。一次 miss 拉整行，所以"用一个字节"和"用整行"成本相同。

32 KB、8 路、64 B 行：组数 `32KB/(8×64B)=64` → index 6 位，offset 6 位，tag 为剩余高位。

| 参数 | 影响 |
| --- | --- |
| 行大小 | 越大越利用空间局部性，但浪费带宽/增加冲突 |
| 相联度 | 越高冲突缺失越少，比较器/功耗越大 |
| 替换 | LRU/伪 LRU/随机 |
| 写策略 | write-back 省总线，一致性更复杂 |

**冲突缺失**：直接映射中两个地址 index 相同就互相踢出，即使别处有空位；步长为 2 的幂（如 4096 B）的数组最典型。组相联让每组有多个位置。

**边界**：VIPT 用虚拟地址索引、物理地址 tag，避免翻译后再查，但需处理别名；Intel L3 历史 inclusive，Skylake-X 起 non-inclusive，AMD 常用 victim cache；128 B 行提升顺序带宽，也让伪共享浪费翻倍。

**追问：为什么步长 4096 特别慢？** 4096 = 64 行 × 64 B，易落在同一组反复冲突，同时每步跨页、TLB 压力大；分块或改布局可解。

### 3.3 缓存一致性 MESI

**结论**：多核私有 L1/L2 可能有多份副本，**MESI** 用四态维护单行一致：**M 脏且独占、E 干净且独占、S 干净共享、I 无效**。写前必须拿独占权，让其他副本失效。

```mermaid
stateDiagram-v2
    [*] --> I
    I --> E: PrRd / 无其他副本
    I --> S: PrRd / 有其他副本
    I --> M: PrWr / BusRdX
    E --> M: PrWr / 无总线事务
    E --> S: BusRd
    E --> I: BusRdX
    S --> M: PrWr / BusUpgr
    S --> I: BusRdX
    M --> S: BusRd / 写回
    M --> I: BusRdX / 写回
```

| 状态 | 含义 | 其他核可读 | 写回 |
| --- | --- | --- | --- |
| M | 脏、仅本核有 | 否，需先写回/转移 | 被替换时 |
| E | 干净、仅本核有 | 否，需先降级 | 不需要 |
| S | 干净、多核共享 | 是 | 不需要 |
| I | 无效 | — | — |

典型迁移（C0/C1 同看 x）：C0 读→E；C1 读→双方 S；C0 写→M、C1 I（BusUpgr）；C1 再读→双方 S（C0 写回）。

**实现**：总线嗅探适合少核；目录适合多核/多 socket；**MESIF** 加 F 指定唯一转发者；**MOESI** 加 O（脏且共享，owner 可直接供数据）。

**边界（关键）**：① MESI 只保证单行最终一致，不保证顺序——store buffer/invalidate queue 让"写何时可见"与程序顺序脱钩（3.4）；② 不覆盖 DMA，设备读写可能看到过期缓存；③ 伪共享是性能问题不是正确性问题（3.5）。

**追问：E 状态有什么用？** 只有本核有且干净时，写可直接静默升级到 M，无需 BusUpgr/Invalidate，省一次总线事务。

### 3.4 内存屏障、内存模型与 volatile

**结论**：**MESI 解决"最终看到同一个值"，内存模型解决"以什么顺序看到"**。x86 是 **TSO**：只允许 Store→Load 重排；ARMv8 是弱模型，四种重排都可能（依赖除外）。跨平台同步必须用 acquire/release 或显式屏障。

| 重排 | x86 TSO | ARMv8 | 屏障 |
| --- | --- | --- | --- |
| Load→Load | 禁止 | 允许 | acquire |
| Load→Store | 禁止 | 允许 | acquire |
| Store→Store | 禁止 | 允许 | release |
| Store→Load | **允许** | 允许 | seq_cst/full fence |

| 平台 | 指令 |
| --- | --- |
| x86 | `LFENCE`/`SFENCE`/`MFENCE`；`lock` 前缀也是全屏障 |
| ARMv8 | `DMB`/`DSB`/`ISB`；`LDAR/STLR` 提供 acquire/release |
| 编译器 | `atomic_signal_fence`、`asm volatile("" ::: "memory")` |
| C11/C++11 | `memory_order_acquire/release/acq_rel/seq_cst` |

```c
int data; atomic_int ready = 0;
// 生产者
data = 42;
atomic_store_explicit(&ready, 1, memory_order_release);
// 消费者
while (!atomic_load_explicit(&ready, memory_order_acquire)) {}
assert(data == 42);   // release/acquire 保证可见
```

普通 `int ready` + `volatile` 在 x86 可能"碰巧对"，ARM 可能读到 ready=1 但 data 仍旧。

| 维度 | C/C++ `volatile` | Java `volatile` |
| --- | --- | --- |
| 作用 | 防编译器优化、设备/信号可见 | 可见性 + 禁止特定重排 |
| 原子性 | 不保证 | 不保证复合操作 |
| 跨线程 | **不能**当同步 | 可做一写多读标志 |
| 硬件屏障 | 不生成 | JVM 插屏障（x86 常用 lock/mfence） |

**边界**：x86 TSO 让无锁 bug"测不出来"最危险；`volatile` 不是锁；自旋要配 `pause`/`yield`；`mfence` 阻塞 store，频繁用显著降吞吐。

**追问：有 MESI 为什么还读到旧值？** 写还在 store buffer 没进缓存，或失效消息还在 invalidate queue；MESI 只保证最终一致，不保证立即/按序可见。

### 3.5 伪共享（False Sharing）

**结论**：两个线程各写**不同变量**，但变量在同一缓存行，MESI 把整行反复失效-同步，性能像共享锁——没有数据竞争，却有缓存行乒乓。

**本机实测**（M3，128 B 行，2 线程各 5000 万次自增，`-O2`）：

| 布局 | 第一轮 | 第二轮 |
| --- | --- | --- |
| `struct Shared { volatile long a,b; }`（16 B） | 0.080 s | 0.072 s |
| `struct Padded { volatile long a; char pad[120]; volatile long b; }`（136 B） | 0.036 s | 0.045 s |

约 2× 差距。解决：`alignas(64/128)`、`@Contended`（JDK，默认填充 128 B，用户类需 `-XX:-RestrictContended`）、线程本地累加、分片/批量、SoA 重排。

**边界**：行大小因架构而异（x86 64、Apple 128），按 64 填充在 Apple 可能仍共享；堆对象可能相邻；过度填充让工作集变大、命中率下降，**确认瓶颈再做**。

**追问：怎么证明是伪共享？** 无锁但多核扩展差；`perf c2c` 看到 HITM；`cache-misses`/`LLC-load-misses` 高；加 padding 显著变快。Java 用 JOL 看字段是否同行。

### 3.6 缓存友好编程

**结论**：优化大头常是"让数据在缓存里、访问可预测"，而不是少几条指令。

| 手段 | 作用 | 边界 |
| --- | --- | --- |
| 连续布局/SoA | 提高缓存利用率、易向量化 | 多字段同时用不如 AoS |
| 分块/循环阻塞 | 提高时间局部性 | 块大小要匹配缓存 |
| 预取 | 提前拉数据 | 太早被替换，太晚没用 |
| 减少指针追逐 | 数组/索引替代链表 | 频繁插删不适合 |
| 无分支 | 减少 mispredict | 随机数据下 cmov 也可能慢 |

**Roofline**：`可达性能 = min(峰值算力, 算术强度 × 带宽)`，`AI = FLOPs/Bytes`。分块矩阵乘法就是提高 AI、减少 DRAM 流量。

**边界**：可读性优先；只有 profile 证明热点在此才重构数据布局。

**追问：矩阵乘法为什么分块？** 朴素三重循环对 B 列访问缓存行利用率低；分块把子矩阵装入 L1/L2，块内复用，显著减少 DRAM 流量。

### 3.7 NUMA 与多核扩展

**结论**：多 socket/Chiplet 中每个 CPU 有本地内存，远端延迟约 1.3~2×、带宽共享。用 first-touch、绑核、绑内存保证局部性，如 `numactl --cpunodebind=0 --membind=0 ./app`；带宽型可用 `--interleave=all`。

**边界**：云 vNUMA 可能不可见/与物理拓扑不符；容器 CPU 限额让绑核失效；单 socket 桌面无远端，但 Chiplet 内部仍有跨 die 延迟。

### 3.8 缓存问题排查

先 `perf stat -e cycles,instructions,cache-misses,LLC-load-misses,branch-misses` 判断前端/后端/内存；疑似伪共享用 `perf c2c`，地址分布用 `perf mem`，Java 布局用 JOL，拓扑用 `lstopo`/`numactl -H`。

**边界**：VM/容器常不暴露 PMU；`perf c2c` 主要 x86；`perf` 需 `perf_event_paranoid` 权限，生产优先 eBPF/APM。

**追问：cache-misses 高一定是缓存问题？** 不一定，可能工作集大（正常）、伪共享（异常）、预取失效；结合 LLC miss、MPKI、带宽、访问模式判断。

---

## 4. 数据在计算机中如何表示

### 4.1 位、字节、字与进制

bit 是最小单位，8 bit=1 byte，nibble=4 bit；word 架构相关（x86 传统 16 位、ARMv8 64 位）；KiB/KB=1024/1000 字节，内存用二进制、磁盘/网络用十进制。

**边界**：`sizeof(long)` 在 LP64（Linux/macOS）是 8，Windows LLP64 是 4；`int` 标准只保证 ≥16 位。跨平台序列化用 `uint32_t` 等固定宽度。

### 4.2 补码与整数表示

**结论**：现代计算机用**二进制补码**：最高位权重 `-2^(n-1)`，其余为正。n 位范围 **[-2^(n-1), 2^(n-1)-1]**，负数多一个。

```
值 = -b_{n-1}×2^(n-1) + Σ_{i=0}^{n-2} b_i×2^i
```

| 位模式 | 无符号 | 补码 |
| --- | --- | --- |
| 0000~0111 | 0~7 | 0~7 |
| 1000 | 8 | **-8** |
| 1001~1111 | 9~15 | -7~-1 |

**-128**：8 位 `1000_0000 = 0x80`。本机实测 `int8 -128` 位模式 0x80，`INT32_MIN` 0x80000000。

**为什么补码**：① 零唯一（原码/反码有 ±0）；② `a-b = a + (~b+1)`，只要加法器；③ 符号位可参与运算，溢出按模 2^n 回绕。

**边界**：`abs(INT_MIN)` 在 C 是 UB，Java 返回负数；`-INT_MIN`、`INT_MIN/-1` 溢出；"取反加一"对 INT_MIN 仍得自身；右移区分算术/逻辑。

**追问：-128 的补码为什么是 0x80？** 对 `+128` 的 8 位模式 `1000_0000` 取反加一仍是 `1000_0000`；但 +128 在 8 位有符号不存在，更准确是补码的模运算定义让 0x80 表示 -128。

### 4.3 整数溢出与未定义行为

**结论**：无符号溢出按模 2^n 回绕（有定义）；C/C++ **有符号溢出是 UB**，编译器可假设不发生，删除检查、改变控制流，甚至引入漏洞。Java/Go 回绕，Rust debug panic/release wrap。

语言差异：C/C++ 有符号 UB（`-fwrapv` 回绕、`-ftrapv` 陷阱），无符号模 2^n；Java/Go 回绕（Java `addExact` 抛异常）；Rust debug panic、release wrap。

常见 UB：`x+1`（INT_MAX）、`INT_MIN/-1`、`1<<31`、`1<<32`、指针越界算术。

UBSan 实测：

```
runtime error: signed integer overflow: 2147483647 + 1 cannot be represented in type 'int'
```

**安全影响**：`malloc(n * sizeof(T))` 乘法溢出 → 小缓冲区 → 越界写。用 `__builtin_mul_overflow`、`calloc(n,size)`、`reallocarray`。

**边界**：`-fwrapv` 是换语义不是修 UB；无符号回绕也出逻辑 bug（`size_t` 下溢成巨大值）；整数提升让 `-1 < 0u` 可能为假。

**追问：为什么编译器能删掉 `x+1<x`？** 标准规定有符号溢出 UB，编译器假设不溢出，则 `x+1<x` 恒假，分支被删。不是算错，是程序员违约。

### 4.4 IEEE 754 浮点

**结论**：浮点 = 符号 + 指数 + 尾数。binary64 是 1+11+52，隐含前导 1，共 **53 位有效**；多数十进制小数无法用有限二进制精确表示，存储时就要舍入。

| 格式 | 总位 | 符号 | 指数 | 尾数 | 偏置 | 有效位 | 最大有限值 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| binary16 | 16 | 1 | 5 | 10 | 15 | 11 | 65504 |
| binary32 | 32 | 1 | 8 | 23 | 127 | 24 | 3.4e38 |
| binary64 | 64 | 1 | 11 | 52 | 1023 | 53 | 1.8e308 |
| binary128 | 128 | 1 | 15 | 112 | 16383 | 113 | ~1.19e4932 |

规格化值 `(-1)^s × 1.f × 2^(e-bias)`；指数全 0 为次正规 `0.f×2^(1-bias)`；全 1 且尾数 0 为 ±∞，尾数非 0 为 NaN。

**0.1+0.2 推导**：

| 量 | 精确十进制 |
| --- | --- |
| 精确和 | 0.3000000000000000166533453693773481063544750213623046875 |
| 0.3 double | 0.299999999999999988897769753748434595763683319091796875 |
| 0.3 上邻 | 0.3000000000000000444089209850062616169452667236328125 |

精确和恰在 0.3 与上邻的中点（间距 2^-54），默认 **roundTiesToEven** 选尾数为偶的上邻 → `0.30000000000000004`。

**精度**：53 位 ≈ 15~17 位十进制，24 位 ≈ 7 位；精确整数上限 **2^53 = 9007199254740992**；ULP 随指数增大。

**实践**：金额用整数分/BigDecimal；比较用相对误差/ULP；累加用 Kahan/成对求和；数据库用 DECIMAL；`-ffast-math` 假设无 NaN/Inf、允许重排，慎用。

**边界**：提高位数只减小误差不消除；BigDecimal 也要指定 scale/舍入模式。

**追问：为什么 Python/Java/JS 结果一样？** 都遵循 IEEE 754 binary64，默认舍入模式，结果由标准唯一确定。

### 4.5 NaN、±0、无穷

| 表达式 | 结果 |
| --- | --- |
| `1.0/0.0` | `+Inf` |
| `0.0/0.0` | `NaN` |
| `Inf-Inf` | `NaN` |
| `NaN == NaN` | `false` |
| `-0.0 == 0.0` | `true`，但 `1/-0.0=-Inf` |

**坑**：`Double.compare` 与 totalOrder 一致（`-0.0 < +0.0`，NaN 最大）；`==` 去重会丢 NaN；JSON 不支持 NaN/Inf，`JSON.stringify(NaN)` 得 `null`。

**追问：为什么 NaN != NaN？** NaN 表示"不是数"，IEEE 754 规定无序，任何比较（除 `!=`）为 false；用 `isnan`，要全序用 totalOrder。

### 4.6 字符编码

**结论**：字符集是"字符→码点"，编码是"码点→字节"。ASCII 128 个；Unicode 码点 0~0x10FFFF；UTF-8 变长 1~4 字节、ASCII 兼容；UTF-16 用 16 位码元（BMP 1 个、增补 2 个代理）。

| 编码 | 覆盖 | 字节 | 特点 |
| --- | --- | --- | --- |
| ASCII | 0~127 | 1 | 7 位，1963 |
| GB2312/GBK/GB18030 | 中文 | 1/2/4 | GB18030 覆盖 Unicode |
| UTF-8 | Unicode | 1~4 | ASCII 兼容、自同步、Web 主流 |
| UTF-16 | Unicode | 2/4 | Java/Windows 内部，有 BOM/端序 |

Unicode：17 个平面，代理区 `U+D800~U+DFFF` 保留；**码点 ≠ 字符**，用户感知的"字"可能是组合字符/emoji ZWJ 序列（grapheme cluster）；NFC/NFD 会改变码点序列。

| 码点范围 | UTF-8 |
| --- | --- |
| U+0000~007F | `0xxxxxxx` |
| U+0080~07FF | `110xxxxx 10xxxxxx` |
| U+0800~FFFF | `1110xxxx 10xxxxxx 10xxxxxx` |
| U+10000~10FFFF | `11110xxx 10xxxxxx 10xxxxxx 10xxxxxx` |

实测：`'😀'` U+1F600 → UTF-8 `F0 9F 98 80`（4 字节），UTF-16 代理对 `D83D DE00`；Python `len(bytes)=4, len(str)=1`。

**乱码根因**：① 解码字符集错（UTF-8 按 GBK 解）；② 二次编码（UTF-8 字节按 Latin-1 解再编码）；③ 按字节截断多字节字符；④ BOM/端序不一致。编码规则推导、代理对与各语言字符串模型见 [数据表示专题 4.4 UTF-8](data-representation-and-encoding.md#44-utf-8)。

**边界/安全**：UTF-8 自同步但不定长，"第 n 个字符"不能 O(1)；非法序列（超长、代理区、>0x10FFFF）必须拒绝，否则解码器/校验器解释不一致可绕过过滤；同形异码、规范化差异可钓鱼；MySQL `utf8` 历史是 utf8mb3（3 字节），存不了 emoji，用 **utf8mb4**。

**追问：Java `String.length()` 是字符数吗？** 不是，是 UTF-16 码元数；emoji 占 2，`codePointCount` 才是码点数，grapheme 还要 BreakIterator。JS 的 `'😀'.length` 也是 2。

### 4.7 大小端与字节序

**结论**：大端把最高有效字节放低地址，小端把最低有效字节放低地址。x86、ARMv8 默认、RISC-V 都是小端；网络协议大端；Java `ByteBuffer` 默认大端。

| 场景 | 字节序 |
| --- | --- |
| x86-64 / ARMv8 / RISC-V | 小端 |
| TCP/IP、端口、IP | 大端 |
| Java ByteBuffer 默认 | 大端（可 `order(LITTLE_ENDIAN)`） |
| Protobuf fixed32/64 | 小端 |
| UTF-16 文本 | 由 BOM/端序定 |

检测（避免严格别名 UB）：

```c
uint32_t x = 0x01020304; unsigned char b[4];
memcpy(b, &x, 4);   // b[0]==0x04 → little
```

本机输出 `04 03 02 01 -> little`。

**坑**：网络用 `htonl/ntohl`；PNG 大端、BMP 小端、ELF 头有 `EI_DATA`；Kafka 协议多是大端；位域布局由编译器/ABI 定，不可移植。

**边界**：字节序 ≠ 位序；以太网物理层先传 LSB，但协议文档按字节画图，别混。

**追问：怎么判断大小端？** 取多字节整数看首字节；用 `memcpy` 到 `unsigned char[]` 或 `std::bit_cast`，不要依赖 union 类型双关。

### 4.8 内存对齐与结构体布局

**结论**：成员偏移必须是其对齐数的倍数；结构体对齐数 = 最大成员对齐；总大小补齐到对齐数倍数。调整顺序可减少 padding。

本机实测（LP64）：

```c
struct A { char c; int i; char d; };   // 12
struct B { char c; char d; int i; };   // 8
struct C { char c; long l; char d; };  // 24
```

| 结构体 | 布局 | 大小 |
| --- | --- | --- |
| A | c(0) pad(1-3) i(4-7) d(8) pad(9-11) | 12 |
| B | c(0) d(1) pad(2-3) i(4-7) | 8 |
| C | c(0) pad(1-7) l(8-15) d(16) pad(17-23) | 24 |

> 注：本表 `struct C`（24 B）与[数据表示专题 §6.2](data-representation-and-encoding.md#62-padding-计算) 的 `struct C`（`double d; char c;`，16 B）只是同名示例，布局不同。

**控制**：`__attribute__((packed))`/`#pragma pack(1)` 取消 padding（可能未对齐）；`alignas(64)` 指定对齐；`malloc` 只保证 `max_align_t`，要 64 B 用 `aligned_alloc`/`posix_memalign`。

**未对齐代价**：x86 普通访问允许，跨行两次访问，`movdqa` 会 fault；ARMv8 普通内存允许，Device/强序可能 fault，`LDXR/STXR` 要求自然对齐；RISC-V 可能 trap 模拟。

**边界**：packed 结构适合网络协议但要手动序列化；对齐 64/128 防伪共享但浪费；ABI 要求栈 16 B 对齐。

**追问：为什么 A 是 12 不是 9？** `int` 4 字节对齐，c 后补 3；d 在 8；结构体对齐 4，9 补到 12。

---

## 5. 从源码到运行中的进程

### 5.1 编译的四个阶段

**结论**：`.c` → **预处理 → 编译 → 汇编 → 链接**；每阶段产物不同，才能区分"编译错误、链接错误、运行错误"。

```mermaid
flowchart LR
    A["hello.c"] -->|"cpp"| B["hello.i"]
    B -->|"cc1"| C["hello.s"]
    C -->|"as"| D["hello.o<br/>ELF 可重定位"]
    D -->|"ld"| E["hello<br/>ELF 可执行/PIE"]
    E -->|"execve + ld.so"| F["进程地址空间"]
```

`gcc -E` 预处理出 `.i`（头文件/宏错），`-S` 编译出 `.s`（语法/类型错），`-c` 汇编出 `.o`（汇编语法错），链接成可执行（符号未定义/重复）。

观察：`nm`（符号，U 未定义/T 代码段）、`objdump -d`、`readelf -h/-S/-l`、`size`。

**边界**：编译单元独立，`static` 不导出；LTO 把优化推到链接期；编译错误是语法/类型，链接错误是符号/ABI。

**追问：`.o` 为什么不能直接运行？** 地址仍相对（从 0 开始），外部符号未解析，入口不是完整进程入口；链接器要合并、重定位、解析符号。

### 5.2 ELF：section 与 segment

**结论**：**section 给链接器看**（代码、数据、符号、重定位），**segment 给装载器看**（哪些字节映射到哪个虚拟地址、什么权限）。

| section | 内容 | 占文件 |
| --- | --- | --- |
| `.text` | 机器码 | 是 |
| `.rodata` | 只读常量/字符串 | 是 |
| `.data` | 已初始化全局/静态 | 是 |
| `.bss` | 未初始化/零初始化 | **否**（SHT_NOBITS） |
| `.got/.got.plt` | 全局偏移表 | 是 |
| `.plt` | 过程链接表 | 是 |
| `.dynamic` | 动态链接信息 | 是 |
| `.dynsym/.rela.*` | 动态符号/重定位 | 是 |
| `.init_array/.fini_array` | 构造/析构指针 | 是 |

| segment | 作用 |
| --- | --- |
| `PT_LOAD` | 需映射的代码/数据 |
| `PT_INTERP` | 动态链接器路径 |
| `PT_DYNAMIC` | 动态链接元数据 |
| `PT_GNU_STACK` | 栈是否可执行（NX） |
| `PT_GNU_RELRO` | 重定位后只读（GOT） |
| `PT_TLS` | 线程局部存储模板 |

ELF 头关键字段：`e_ident`（魔数/位数/端序）、`e_type`（REL/EXEC/DYN）、`e_machine`、`e_entry`、`e_phoff/e_phnum`、`e_shoff/e_shnum`。

**`.bss` 为什么省空间**：文件只记录"从哪开始、多大"，装载时映射零页（COW）。`size` 的 bss 列就是它。

**边界**：section header 运行时不必需，`strip` 可删 `.symtab`/调试；动态链接所需的 `.dynsym/.rela.*` 不能删；一个 segment 可含多个 section，权限按段设置。

**追问：`.bss` 和 `.data` 区别？** `.data` 存非零初值，必须在文件保存；`.bss` 存零/未初始化，只记大小，装载映射零页，不占文件体积。

### 5.3 静态链接 vs 动态链接

**结论**：静态链接把库代码复制进可执行，运行时无外部依赖；动态链接运行时加载共享库，多进程共享代码页。

静态：体积大、无外部依赖、代码每进程独立、启动快、升级需重链、安全更新要重编，适合容器/CLI/嵌入式。动态：体积小、代码段可共享、替换 `.so` 即可升级（需 ABI 兼容），但有加载/重定位成本，适合桌面/服务器/插件。

**静态坑**：glibc 静态链接下 `getaddrinfo`/NSS、`dlopen` 受限，常配 musl；LGPL 静态链接有合规要求；不享受系统安全补丁。

**动态坑**：glibc 版本依赖（`GLIBC_2.38 not found`）；rpath/runpath/`LD_LIBRARY_PATH` 顺序；同进程两个 libssl 符号冲突；大量重定位拖慢启动。

**追问：容器为什么常推荐静态/多阶段构建？** scratch/distroless 没有 glibc/loader，静态二进制可直接跑；镜像小、攻击面小、启动快；代价是失去系统库统一更新。

### 5.4 动态链接：PIC、GOT 与 PLT

**结论**：共享库被映射到不同虚拟地址，代码必须**位置无关（PIC）**：通过 **GOT** 间接取地址；函数调用通过 **PLT** 跳板，首次调用由动态链接器解析（懒绑定）。

```mermaid
sequenceDiagram
    participant App as 调用方
    participant PLT as .plt
    participant GOT as .got.plt
    participant LD as ld.so
    App->>PLT: call printf@plt
    PLT->>GOT: jmp *GOT[printf]
    alt 首次调用
        GOT-->>PLT: 指向 resolver
        PLT->>LD: _dl_runtime_resolve
        LD->>GOT: 回填真实地址
    else 已绑定
        GOT-->>App: 直接跳转
    end
```

| 结构 | 位置 | 作用 |
| --- | --- | --- |
| GOT | 数据段 | 存全局变量/函数实际地址 |
| `.got.plt` | 数据段 | PLT 函数地址，支持懒绑定 |
| PLT | 代码段 | `jmp *GOT[n]`，未绑定跳 resolver |
| `.rela.plt` | 只读 | 记录待绑定符号/GOT 偏移 |

PIC 关键：全局变量 `foo@GOTPCREL(%rip)`，函数走 PLT；RIP 相对让代码段与加载地址无关。`-fPIC` 适合共享库，`-fpic` 更紧凑但有 GOT 大小限制。

| 机制 | 行为 | 取舍 |
| --- | --- | --- |
| 懒绑定（默认） | 首次调用才解析 | 启动快，首次调用慢，GOT 可写 |
| `LD_BIND_NOW`/`-z now` | 启动全绑定 | 启动慢，可配 Full RELRO |
| Partial RELRO | `.got.plt` 可写 | 兼容懒绑定 |
| Full RELRO | 重定位后 GOT 只读 | 防覆写，需 BIND_NOW |
| `-fno-plt` | 直接 GOT 间接调用 | 少一跳，失去懒绑定 |

**符号介入**：默认全局符号可被先加载的同名符号覆盖，这是 `LD_PRELOAD` 劫持 `malloc` 的原理；`-Bsymbolic` 让库内绑定自身，但可能破坏预期覆盖。

排查：`readelf -d | grep NEEDED`、`readelf -r`、`LD_DEBUG=libs`、`objdump -d -j .plt`；`ldd` 对不可信二进制不安全。

**边界**：懒绑定首次调用有延迟，可启动预热；GOT 可写是攻击面，Full RELRO+PIE+NX 是常见加固；`LD_PRELOAD` 对 setuid 程序被忽略。

**追问：为什么代码段能共享、数据段不能？** 代码只读，多进程映射同一物理页；数据有各自全局变量/堆，必须私有（COW）。PIC 让代码段不含绝对地址，才能真正共享。

### 5.5 装载与进程启动

**结论**：`execve` 后内核读 ELF 头、按 `PT_LOAD` 映射段、映射 `PT_INTERP` 的 ld.so、设置栈（argv/envp/auxv）、跳到入口；ld.so 自举、加载依赖、重定位，再 `_start → __libc_start_main → main`。

关键步骤：格式检查 → ASLR 选基址 → 映射段（`.bss` 零页）→ 映射解释器（`ld-linux-x86-64.so.2`/`ld-linux-aarch64.so.1`）→ 设置栈 → 跳入口 → ld.so 加载依赖/重定位 → libc 初始化 → `main`。

**vDSO**：内核把只读代码映射到用户空间（`[vdso]`），`clock_gettime` 等不必陷入内核，降低 syscall 开销。

**边界**：静态二进制无 `PT_INTERP`，直接到 `_start`；脚本由 shebang 启动解释器；`execve` 成功不返回；容器可能缺 `ld.so.cache`。

**追问：为什么 `ldd` 不安全？** 老版本会运行目标程序（`LD_TRACE_LOADED_OBJECTS`），恶意二进制可借机执行；安全做法 `readelf -d` 看 `NEEDED`。

### 5.6 函数调用、栈帧与调用约定

**结论**：调用要按 **ABI** 放参数、保存返回地址、保存 callee-saved 寄存器、保持栈对齐。**System V AMD64** 与 **AAPCS64** 最常考。

| 项 | SysV AMD64 | AAPCS64 |
| --- | --- | --- |
| 整数参数 | rdi,rsi,rdx,rcx,r8,r9 | x0~x7 |
| 浮点参数 | xmm0~7 | v0~7 |
| 返回 | rax（rdx 第二） | x0（x1 第二） |
| callee-saved | rbx,rbp,r12~r15,rsp | x19~x28,x29(FP),x30(LR),SP |
| 栈对齐 | call 前 16 B；入口 rsp%16=8 | 始终 16 B |
| 其他 | 红区 128 B；变参 al=向量寄存器数 | x8 间接返回；x18 Darwin 保留 |

本机汇编（clang 21，`-O1`）：

```c
struct Pair { long a; int b; };
long add(long a, long b) { return a + b; }
int sum_pair(struct Pair *p) { return (int)p->a + p->b; }
```

```asm
# x86-64
add:      leaq (%rdi,%rsi), %rax ; retq
sum_pair: movl 8(%rdi), %eax ; addl (%rdi), %eax ; retq

# AArch64
add:      add x0, x1, x0 ; ret
sum_pair: ldr w8, [x0] ; ldr w9, [x0,#8] ; add w0, w9, w8 ; ret
```

栈帧（向下增长）：调用者帧 → 第 7+ 参数 → 返回地址 → 保存的 rbp → 局部变量/canary → rsp；rsp 以下 128 B 红区（叶子函数）。

**边界**：>16 B 结构体按内存传递，可能用隐藏指针；变参要保存 xmm；信号处理可能破坏红区；`-fomit-frame-pointer` 后栈回溯靠 `.eh_frame`。

**追问：为什么参数不都放栈上？** 寄存器快一个数量级、不占栈带宽；前 6/8 个用寄存器是性能与兼容折中，太多才溢出到栈。

### 5.7 栈溢出与栈保护

**结论**：栈向下增长，局部数组越界会覆盖返回地址/旧 rbp/canary，劫持控制流。现代多层防护：canary、NX、ASLR/PIE、RELRO、CET 影子栈、FORTIFY，但没有一层万能。

| 防护 | 机制 | 局限 |
| --- | --- | --- |
| canary | 返回地址前随机值，返回前校验 | 信息泄漏可读；不防堆 |
| NX/W^X | 栈/堆不可执行 | ROP/JOP 复用代码 |
| ASLR/PIE | 随机化基址 | 信息泄漏可推；熵有限 |
| RELRO | GOT 只读 | 需 Full RELRO+BIND_NOW |
| CET 影子栈 | 硬件保存返回地址 | 需 CPU/OS/编译器 |
| FORTIFY | 检查 memcpy 等 | 只覆盖部分函数 |

编译：`-fstack-protector-strong`、`-fstack-clash-protection`、`-D_FORTIFY_SOURCE=3 -O2`、`-fcf-protection=full`、`-pie -fPIE -Wl,-z,relro,-z,now`。

**边界**：canary 只防连续覆盖返回地址；ROP 不需要执行栈；32 位 ASLR 熵不足；递归过深/大 VLA 也会 SIGSEGV（`ulimit -s` 默认 8 MB）。

**追问：栈溢出和堆溢出区别？** 栈覆盖返回地址/局部变量，控制流直接；堆破坏元数据/相邻对象，利用链更复杂；ASLR/NX 部分重叠，canary 只针对栈。

### 5.8 进程地址空间布局

**结论**：Linux x86-64 低地址用户态（代码、数据、堆、mmap、栈），高地址内核态；各区域独立权限，ASLR 随机基址，NULL 页不映射。

```mermaid
flowchart TB
    K["内核空间（高地址）"] --> ST["栈 ↓"]
    ST --> VD["vDSO/vvar"]
    VD --> MM["mmap：共享库/文件/匿名 ↓"]
    MM --> HP["堆 ↑（brk）"]
    HP --> B["BSS"]
    B --> DA["Data"]
    DA --> RO["rodata"]
    RO --> TX["Text（r-x）"]
    TX --> N["NULL 页（不映射）"]
```

| 区域 | 内容 | 权限 |
| --- | --- | --- |
| Text | 代码、PLT | r-x |
| rodata | 常量、跳转表 | r-- |
| Data/BSS | 全局/静态 | rw- |
| Heap | malloc 小对象 | rw-，向高 |
| mmap | 共享库、大块 malloc、文件 | r-x/rw-，向低 |
| Stack | 局部变量、返回地址、argv/envp | rw-，向低 |
| vDSO | 快速 syscall 代码/数据 | r-x/r-- |
| Kernel | 内核代码/数据 | 用户不可访问 |

`/proc/self/maps` 可见各段基址；4 级页表用户态 128 TiB（48 位 VA），5 级 64 PiB（57 位），32 位经典 3G/1G。

**边界**：ASLR 只随机基址；非 PIE text 固定 `0x400000` 更易 ROP；分配器改变布局；KPTI 后用户页表不映射内核。

**追问：为什么 NULL 页不映射？** 让空指针解引用立即 SIGSEGV，快速失败。

---

## 6. 总线、IO 与外部设备

### 6.1 总线与 PCIe

**结论**：总线含地址/数据/控制信号。现代 PC 用 **PCIe** 点对点串行互连：Root Complex 连 CPU/内存，Switch 扩展，Endpoint 是网卡/SSD/GPU；每条 lane 独立收发。

| 代际 | 速率 | 编码 | 每 lane 单向 | x16 单向 |
| --- | --- | --- | --- | --- |
| PCIe 3.0 | 8 GT/s | 128b/130b | ~0.99 GB/s | ~15.75 GB/s |
| PCIe 4.0 | 16 GT/s | 128b/130b | ~1.97 GB/s | ~31.5 GB/s |
| PCIe 5.0 | 32 GT/s | 128b/130b | ~3.94 GB/s | ~63 GB/s |
| PCIe 6.0 | 64 GT/s | PAM-4+FEC，FLIT | 8.0 GB/s（线速）/ 7.375 GB/s（FLIT 后） | 128 GB/s（标称）/ ~118 GB/s（FLIT 后 TLP） |

算例：PCIe 5.0 x4 单向约 `4×3.94≈15.75 GB/s`，双向翻倍；这是编码后理论值，TLP/流控会打折。

PCIe 6.0 x16 标称单向 **128 GB/s**（64 GT/s×16/8），FLIT 后 TLP 约 **118 GB/s**（236/256），应用有效载荷约 **110 GB/s** 量级，双向 **256 GB/s**；单 lane 线速 8.0 GB/s、FLIT 后 7.375 GB/s。

关键：TLP（事务层包+credit 流控）、BAR（设备地址窗口）、MSI/MSI-X（消息中断）、IOMMU（DMA 地址翻译/隔离）、SR-IOV（虚拟化直通）、AER/ACS（错误报告/访问控制）。完整的 lane/编码/FLIT 算账见 [总线专题 1.4~1.5](bus-io-and-performance-metrics.md#14-lane编码与带宽计算)。

**边界**：标称带宽是理想单向；lane 可分叉但需主板/CPU 支持；延长线有信号完整性损失；PCIe 6.0 PAM-4 需 FEC，延迟略增。

**追问：PCIe 5.0 x4 NVMe 能跑满 15 GB/s？** 理论上限约 15.75 GB/s，实际受主控/NAND/散热/文件系统/队列影响，消费盘常见 7~14 GB/s。

### 6.2 轮询、中断与 DMA

**结论**：CPU 与设备交换数据有三种方式：**轮询**、**中断驱动**、**DMA**；而 CPU 访问设备寄存器另有 **PIO（端口 IO）** 与 **MMIO（内存映射 IO）** 之分。小数据/低延迟用轮询，事件通知用中断，大块传输用 DMA。

轮询由 CPU 反复查状态、延迟最低但占 CPU 且吞吐低，适合嵌入式/短命令；中断每事件参与一次，适合键盘/串口；DMA 每缓冲区一次，吞吐高，适合网卡/SSD/GPU。

DMA 流程：驱动分配缓冲区 → 写设备寄存器（地址/长度/方向）→ 设备 bus master 读写内存 → 完成中断 → 驱动回收。一致性：coherent DMA（x86 常见）vs streaming DMA（ARM 需 map/sync）；bounce buffer 处理地址限制；IOMMU 隔离。

中断：IRQ/APIC、MSI/MSI-X、亲和性、上半部/下半部（softirq/workqueue）、NAPI（高吞吐轮询）、中断合并。

**边界**：高 PPS 每包中断会打爆 CPU，用 NAPI/busy-poll/XDP；中断集中单核要配 affinity/RPS；DMA 也有地址翻译/一致性开销；虚拟化经 IOMMU/vIOMMU。

**追问：为什么高吞吐网络用轮询？** 中断有切换/缓存污染成本，百万 PPS 会中断风暴；NAPI 批量收包把"每包一次中断"变"每批一次处理"，吞吐高，空闲浪费 CPU。

### 6.3 存储设备：HDD、SATA SSD、NVMe

**结论**：HDD 受机械寻道/旋转限制，随机 IOPS 极低；SATA SSD 受 AHCI 队列深度 32 限制；NVMe 走 PCIe，多队列深队列，随机 IOPS/延迟高一个量级。

| 维度 | HDD 7200 | SATA SSD | NVMe（PCIe 4.0 x4） |
| --- | --- | --- | --- |
| 4K 随机延迟 | 10~13 ms | 50~150 µs | 20~100 µs |
| 4K 随机 IOPS | 75~100 | 5 万~10 万 | 50 万~100 万+ |
| 顺序带宽 | 150~250 MB/s | ~550 MB/s | 3~7 GB/s |
| 队列深度 | 1~32 | 32 | 64K 队列 × 64K 命令 |

> 注：表中延迟为 QD1 的单次完成时间；IOPS 为对应设备常见队列深度的量级（SSD/NVMe 取 QD32，HDD 的 75~100 已接近其 QD1 上限、加深队列提升有限），二者不能直接用 `IOPS = 1 / 延迟` 换算。

HDD：7200 RPM 一圈 8.33 ms，平均旋转 4.17 ms，寻道 8~9 ms，随机 4K 合计约 10~13 ms、75~100 IOPS（5~10 ms/150 IOPS 属 10k/15k 盘或经典量级）；随机写差，SMR 更差。

SSD：FTL 逻辑块→物理页；页 4~16 KB，块 256 页~数 MB；不能原地覆盖，异地更新；GC 搬有效页/擦块；写放大 WA=NAND 写/主机写；TRIM 标记无效；OP 预留；SLC Cache 短时加速，耗尽掉速；企业盘 PLP 掉电保护。

NVMe：每 CPU 核一对提交/完成队列，doorbell，PRP/SGL，轮询队列，ZNS/多流。

**边界**：顺序 vs 随机决定选型（redo log 顺序、数据文件随机）；SLC cache cliff；GC 抖动造成 P99 尖刺；`fsync` 几十~几百 µs，组提交关键；平均延迟骗人，看 P99。

**追问：为什么 SSD 有写放大？** 闪存不能原地覆写，更新写新页、旧页无效；GC 搬有效页、擦整块，产生额外写；随机小写/频繁更新/OP 不足会放大 WA。

### 6.4 内存互连：DDR5、统一内存与 Chiplet

**结论**：DRAM 带宽 = `MT/s × 位宽 / 8`。DDR5 把 64 位通道拆成两个 32 位子通道，BL16 正好传 64 B（一条 x86 行）；Apple Silicon 用统一内存让 CPU/GPU 共享 LPDDR；Chiplet 把大芯片拆小 die 用先进封装互连。

| DDR5 特性 | 说明 |
| --- | --- |
| 子通道 | 2×32 位；BL16：32 bit×16=64 B |
| 带宽 | 4800 MT/s×64/8=38.4 GB/s（单通道），双通道 76.8 |
| 其他 | PMIC 上 DIMM、on-die ECC、1.1 V |

**Apple 统一内存**：M1 68.25 GB/s、M1 Pro 200、M1 Max 400、M1 Ultra 800 GB/s。优势：CPU/GPU/Neural 共享地址空间、无需拷贝、延迟低；代价：带宽共享、容量不可升级（on-package）。

**Chiplet**：AMD CCD+IOD、Intel tile、Apple UltraFusion、UCIe；提高良率/复用 IP，代价是跨 die 延迟/一致性/封装成本。**CXL** 基于 PCIe 做内存扩展/池化。

**边界**：统一内存不是无限快，GPU 满载时 CPU 访存排队；DDR5 on-die ECC 不等于服务器 ECC RDIMM；Chiplet 的 NUMA 效应要调度器/应用感知。

**追问：Apple 内存为什么不能升级？** 统一内存封装在 SoC 同一基板（on-package），物理距离短才能高带宽低功耗；代价是出厂固定容量。

### 6.5 IO 性能度量

**结论**：**IOPS** 看每秒操作数，**吞吐**看字节数，**延迟**看单次完成，**队列深度**看并发；四者由 Little 定律联系：`QD ≈ IOPS × 延迟`。

算例：4K 随机 10 万 IOPS → `100k×4KB≈390 MB/s`；顺序 1 GB/s、128 KB 块 → `≈8,000 IOPS`；延迟 100 µs、QD 32 → 理论 `32/100µs=320k IOPS`。

```bash
fio --name=randread --ioengine=libaio --direct=1 --rw=randread \
    --bs=4k --iodepth=32 --numjobs=4 --size=1G --runtime=30 --time_based
```

**边界**：均值掩盖长尾，报 P50/P95/P99/P999；协调遗漏会低估长尾；QD 超最优后延迟升吞吐不增；文件系统/RAID/云盘突发额度会让短测失真。

**追问：IOPS 高就一定快？** 不，单次延迟高交互仍慢；吞吐高但随机多，事务受 fsync 限制。按访问模式+SLO 选指标。

---

## 7. 工程场景与容量估算

### 7.1 一次"变慢"的排查路径

**结论**：先按 **USE**（Utilization/Saturation/Errors）从资源到应用分层，别一上来猜代码。

| 层 | 症状 | 先看 | 工具 |
| --- | --- | --- | --- |
| CPU | us/sy 高、负载高 | 使用率、运行队列、切换 | `top`、`pidstat`、`perf top` |
| 内存 | swap、OOM、缺页 | 可用、缓存、page fault | `free`、`vmstat`、`/proc/meminfo` |
| 磁盘 | iowait 高、延迟尖刺 | IOPS、吞吐、QD、P99 | `iostat -x`、`fio`、`blktrace` |
| 网络 | 重传、丢包、RTT 抖 | 带宽、重传、连接 | `ss`、`sar -n`、`tcpdump` |
| 锁 | CPU 不高但吞吐低 | 锁竞争、阻塞 | `perf lock`、JFR、`jstack` |
| 应用 | P99 抖、GC | 慢调用、GC、池 | APM、JFR、火焰图 |

叙事：订单 P99 50→500 ms，CPU 仅 30%；`iostat -x` 见 `%util≈100`、`await` 升；火焰图显示 `fsync` 高；确认每单同步写审计日志。改异步批量+组提交，核心事务只保业务表，对账兜底；P99 回 60 ms。权衡：接受审计日志秒级延迟。

**边界**：容器 `top` 是宿主 CPU，cgroup 限额会"没跑满却变慢"；云盘有 IOPS/带宽配额，突发耗尽断崖。

### 7.2 Napkin math 与容量估算

**换算**：1 Gbps≈125 MB/s；10 Gbps≈1.25 GB/s；1 天≈10^5 s；100 万 QPS×1 KB=1 GB/s；4K 10 万 IOPS≈390 MB/s。

算例：20,000 QPS、响应 2 KB、峰值 3×、单机 8 核 5,000 QPS：

```
平均带宽 = 20,000×2KB = 40 MB/s；峰值 120 MB/s≈1 Gbps
机器数 = 20,000/5,000 = 4，考虑 3× 峰值与 N+1 ≈ 13 台
```

**Little 定律**：`L=λW`；10,000 QPS、50 ms → 平均在途 500，线程/连接池要能容纳。

**边界**：峰值可能是均值 3~10×；重试/超时放大流量；fan-out 乘倍数；Amdahl 提醒共享 DB/锁/带宽会先成瓶颈。

### 7.3 选型：CPU-bound、IO-bound 与延迟敏感

CPU-bound（CPU 高/IPC 低）优先降复杂度、SIMD、并行、AOT，不要盲目加机器；存储 IO（iowait 高/QD 满）用 NVMe、批量、异步、缓存，不要只调大线程池；网络 IO 用批量、零拷贝、多队列，不要单连接堆流量；延迟敏感（P99 高/GC 锁抖）绑核、分片、对象池、预热，不要大堆+全量 GC；吞吐型用批处理、流水线、压缩，不要逐条同步 IO。

硬件：延迟敏感在线服务优先 P 核/绑核，后台批处理放 E 核；数值/编解码值得 SIMD，指针追逐收益有限；数据库 WAL 用 NVMe，冷数据用 HDD；TLB 压力大试大页；多 socket 绑 NUMA。

**不该优化**：热点不在你这里（Amdahl）、维护成本高于收益、收益小于噪声、没有可复现基准。

### 7.4 代码层面的性能实践

| 手段 | 收益 | 代价 |
| --- | --- | --- |
| 算法/结构降复杂度 | 数量级 | 需要理解问题 |
| 批量/合并 IO | 减少 syscall/往返 | 增加延迟 |
| 缓存/预计算 | 减少重复计算 | 一致性、内存 |
| 连续布局/SoA | 提高命中、易向量化 | 可读性 |
| 对象池/少分配 | 降 GC/allocator 压力 | 生命周期管理 |
| 无锁/分片 | 降竞争 | ABA、内存序、难调试 |
| SIMD | 数据级并行 | 平台相关、尾部 |

**边界**：不要为 5% 微基准引入无锁；没有 profile 不改布局；可维护性是长期性能。

### 7.5 虚拟化与云环境

| 现象 | 原因 | 应对 |
| --- | --- | --- |
| CPU steal 高 | 宿主超卖/邻居 | 独享型、看 steal、降 vCPU |
| 频率不稳 | 宿主节能/散热 | 固定性能模式、测稳态 |
| 云盘突发后掉速 | 突发额度/共享后端 | 看配额、预配 IOPS |
| 网络 RTT 抖 | 多租户/虚拟交换 | 同可用区、SR-IOV |
| PMU 不可见 | 虚拟化不暴露 | 软件事件/eBPF/厂商监控 |

**边界**：容器 `cpu.max` 是配额不是预留，突发会被 throttle；压测要在目标规格/可用区/长时间稳态做，并记录 steal/配额/尾延迟。

---

## 8. 与操作系统的衔接

> 虚拟内存管理、调度器、文件系统、驱动模型的完整细节见 [操作系统总结](../operating-system/summary.md)，本文只保留与硬件衔接的结论。

### 8.1 虚拟内存与页表

**结论**：VA 经 MMU 查页表翻译成 PA，x86-64 4 级页表把 48 位 VA 切成 **9/9/9/9/12**（PML4→PDPT→PD→PT→偏移，每级 512 项）；页表项本身也走 cache，所以地址翻译不是"额外的一次内存访问"，而是复用同一套存储层次。

**边界**：页表按需分配但会随触碰增长；PTE 位、minor/major/invalid 缺页三分与 overcommit/OOM 见 [操作系统总结 4.2](../operating-system/summary.md#42-地址空间与多级页表) 与 [4.4](../operating-system/summary.md#44-缺页处理流程必考)。

### 8.2 TLB 与地址翻译开销

**结论**：TLB 是"翻译结果的缓存"，命中约 1 周期；miss 走 page walk（最多 4 次内存访问），命中 L1~L3 时几十周期，全 miss 才几百周期——这是 TLB 与大页、cache 局部性绑在一起的根因。

**边界**：TLB 条目有限（L1 dTLB 64~128 项、L2 STLB 1024~2048 项），大工作集要靠 2 MB/1 GB 大页、PCID/ASID；容量表与 shootdown 成本见 [操作系统总结 4.3](../operating-system/summary.md#43-tlb-与地址翻译开销)。

### 8.3 页缓存与文件 IO

**结论**：`read`/`write` 默认走页缓存（读命中拷贝到用户，写先写缓存再异步回写）；`O_DIRECT` 绕过页缓存直接 DMA，`mmap` 把文件页映射进用户地址空间、靠缺页按需装入。

**边界**：`write` 成功≠落盘，持久化要 `fsync`；三条路径的对齐/预读/SIGBUS 细节见 [操作系统总结 5.5](../operating-system/summary.md#55-bufferedo_direct-与-mmap)，回写与 journal 见 [5.4](../operating-system/summary.md#54-持久性journalfsync-与-writeback必考)。

### 8.4 系统调用与用户态/内核态

**结论**：syscall 是受控入口：x86-64 `syscall`（号在 rax，参数 rdi/rsi/rdx/r10/r8/r9），AArch64 `svc #0`（号在 x8，参数 x0~x5）。空调用约 **50~150 ns**，KPTI/Spectre 缓解后实际为几百 ns ~ 1 µs。

机制：`syscall/svc` 做模式切换/保存寄存器/查表；`vDSO` 在用户态执行只读内核代码（接近函数调用）；`KPTI` 切页表防 Meltdown；`io_uring` 共享环批量异步；`sendmmsg` 批量收发。

**边界**：`strace` 放大开销，别长期开；批量增加延迟，按目标权衡；seccomp 增加检查；容器共享内核，攻击面大于 VM。

**追问：为什么 syscall 比函数调用慢？** 要切特权级/内核栈、保存用户寄存器、参数校验、权限检查、返回恢复；KPTI 还要切页表。

### 8.5 进程、线程与上下文切换

**结论**：进程是资源分配单位（独立地址空间/文件表），线程是调度单位（共享地址空间/文件表）；切换保存/恢复寄存器与栈，进程还要换页表，直接成本线程约 **1~3 µs**、进程约 **2~10 µs**，更大的是缓存/TLB 污染。

**边界**：线程不是越多越好，CPU-bound 超过核数只增加切换与缓存污染，拐点靠压测；EEVDF 调度与线程数估算见 [操作系统总结 2.5](../operating-system/summary.md#25-上下文切换成本与测量) 与 [2.6](../operating-system/summary.md#26-调度器从-cfs-到-eevdf必考)。

### 8.6 eBPF 观测

**结论**：eBPF 把受限程序 attach 到 kprobe/uprobe/tracepoint/perf event/XDP/cgroup 等内核 hook，verifier 保证安全、JIT 成本地码，不改内核不重启即可采集调用栈、延迟与网络包。

**边界**：需要内核版本/BTF 与 CAP_BPF/CAP_PERFMON，高频 probe 有开销，生产用采样/聚合，且它只用于观测不承载业务；hook 类型与工具链见 [操作系统总结 7.3](../operating-system/summary.md#73-内核可编程模块ftrace-与-ebpf) 和 [内核机制与容器隔离专题](../operating-system/kernel-syscall-interrupt-and-containers.md)。

### 8.7 本文与操作系统主题的分工

| 问题 | 本文 | OS 主题 |
| --- | --- | --- |
| 地址翻译 | 页表/TLB 与 cache 的关系 | 内存管理、缺页处理、分配器、swap/OOM |
| 一致性 | MESI/屏障/伪共享 | 调度、同步、RCU |
| ELF/装载 | 格式、链接、ASLR | 进程创建、execve、信号 |
| 总线设备 | PCIe/DMA/中断机制 | 驱动模型、中断子系统 |
| 存储 | HDD/SSD/NVMe、IOPS | VFS、文件系统、IO 调度 |
| 观测 | perf 基础、eBPF 指路 | 内核追踪、eBPF 类型与工具、cgroup、命名空间 |

---

## 9. 快问快答 40 题

| # | 问题 | 一句话答案 |
| --- | --- | --- |
| 1 | 冯·诺依曼核心思想 | 存储程序：指令和数据同存，按地址取指执行 |
| 2 | 五大部件 | 运算器、控制器、存储器、输入、输出 |
| 3 | 指令周期五阶段 | 取指、译码、执行、访存、写回 |
| 4 | 流水线三类冒险 | 结构、数据（RAW/WAR/WAW）、控制 |
| 5 | 数据冒险怎么解 | 转发/旁路 + 停顿；load-use 停 1 拍 |
| 6 | 分支预测失败代价 | 冲刷流水线，约 15~20 周期（最好情况），目标不在 i-cache 时可上百 |
| 7 | 乱序执行会改变结果吗 | 不会，按序提交，精确异常 |
| 8 | CPI 与 IPC | IPC=1/CPI；CPI 随负载变 |
| 9 | Amdahl 定律 | `S=1/((1-p)+p/N)`，串行部分封顶 |
| 10 | 存储层次为什么有效 | 时间/空间局部性，越小越快越贵 |
| 11 | L1/L2/L3/DRAM 延迟 | 约 1/4/10~40/80~120 ns |
| 12 | 缓存行多大 | x86 64 B；Apple 128 B；ARM 常见 64 B |
| 13 | MESI 四态 | Modified、Exclusive、Shared、Invalid |
| 14 | 有 MESI 为何还要屏障 | store buffer/invalidate queue 让可见性与顺序脱钩 |
| 15 | x86 内存模型 | TSO：只允许 Store→Load 重排 |
| 16 | ARM 内存模型 | 弱模型，需 acquire/release 或 DMB |
| 17 | 屏障四种 | LoadLoad、StoreStore、LoadStore、StoreLoad |
| 18 | volatile 能保证线程安全吗 | 不能；Java 只可见性/有序性，C 只防编译器优化 |
| 19 | 伪共享是什么 | 不同变量同一缓存行，多核写导致 MESI 乒乓 |
| 20 | 怎么解伪共享 | 填充/alignas/@Contended、线程本地、批合并 |
| 21 | -128 的补码 | 8 位 1000_0000=0x80；范围 -128~127 |
| 22 | 为什么用补码 | 零唯一、加减统一、符号位可运算 |
| 23 | 有符号溢出在 C 中 | UB，可被编译器优化掉 |
| 24 | 0.1+0.2 为什么≠0.3 | 二进制无法精确表示，舍入到偶数得 0.30000000000000004 |
| 25 | float 与 double | 24 vs 53 位有效；约 7 vs 15~17 位十进制 |
| 26 | UTF-8 最多几字节 | 4；Unicode 最大码点 0x10FFFF |
| 27 | UTF-8 与 UTF-16 | 变长 1~4、ASCII 兼容 vs 2/4 字节代理对 |
| 28 | 大小端 | x86/ARM 默认小端；网络大端 |
| 29 | 怎么判断大小端 | 取多字节整数首字节；memcpy 到 char 数组 |
| 30 | 结构体为什么 padding | 成员对齐；A=12、B=8 |
| 31 | 静态 vs 动态链接 | 自包含/体积大/难更新 vs 共享/依赖/重定位 |
| 32 | PIC/GOT/PLT | 位置无关；GOT 存地址；PLT 跳板+懒绑定 |
| 33 | 栈帧有什么 | 参数、返回地址、旧 rbp、局部变量、canary |
| 34 | SysV 参数寄存器 | rdi/rsi/rdx/rcx/r8/r9；返回 rax |
| 35 | 栈溢出防护 | canary、NX、ASLR/PIE、RELRO、CET、FORTIFY |
| 36 | 进程地址空间 | text/data/bss/heap/mmap/stack/vDSO/内核 |
| 37 | DMA 与中断区别 | DMA 设备搬块，完成时中断；中断是事件通知 |
| 38 | PCIe 5.0 x16 带宽 | 约 63 GB/s 单向（理论编码后） |
| 39 | SSD 为什么写放大 | 异地更新 + GC 搬页 + 擦块 |
| 40 | IOPS/吞吐/延迟 | `QD≈IOPS×延迟`；4K 看 IOPS，顺序看带宽 |

---

## 10. 面试答题模板与反问

### 10.1 万能结构：现象 → 定位 → 机制 → 方案 → 验证 → 权衡

> **现象**：订单 P99 50→500 ms，CPU 30%。**定位**：`iostat -x` 磁盘 util 100%、await 升；火焰图 `fsync` 高；每单同步写审计日志。**机制**：`write` 只写页缓存，`fsync` 等持久化，串行放大延迟。**方案**：审计日志异步批量+组提交，核心事务只保业务表，对账兜底。**验证**：压测 P99 60 ms，灰度一周无不一致。**权衡**：接受审计日志秒级延迟/极端丢失，换核心链路稳定。

### 10.2 三个高频题骨架

- **0.1+0.2**：结论（binary64 表示误差）→ 机制（1+11+52、舍入到偶数、精确和在中点）→ 边界（所有 IEEE 754 语言一样；float 更糟；decimal 不同）→ 实践（金额整数分/BigDecimal，ULP 比较）。
- **伪共享**：结论（同行多核写，MESI 乒乓）→ 机制（64/128 B 行、invalidate、写独占）→ 证据（无锁扩展差、`perf c2c` HITM、padding 变快）→ 方案（alignas/@Contended/线程本地/分片）→ 边界（填充浪费、分配器相邻、行大小）。
- **动态库找不到**：结论（loader 路径/ABI/依赖）→ 机制（`DT_NEEDED`、`ld.so.cache`、rpath/runpath、`LD_LIBRARY_PATH`）→ 排查（`readelf -d`、`LD_DEBUG=libs`、ldd 安全替代）→ 方案（`$ORIGIN`、容器自带库、统一基础镜像）→ 边界（glibc 版本、符号冲突、setuid）。

### 10.3 不会答时

不要编："这块我没在生产深度实践过，我的理解是……（讲机制），如果是我会先用 `perf`/最小 demo 验证。" 或拉回相邻领域："这和伪共享/缓存行问题类似，本质是多核共享状态的一致性成本。" 面试官更怕"张口就来"，不怕"知道边界"。

### 10.4 反问

- 服务主要跑 x86 还是 ARM？有跨架构性能基线吗？
- 线上性能靠 APM、perf 还是 eBPF？容器里 PMU 可见吗？
- 遇到过伪共享、NUMA、THP 抖动吗？怎么定位的？
- 容量规划按压测/监控还是拍脑袋？峰值系数怎么定？
- 关注编译/链接加固（PIE、RELRO、静态链接）吗？

---

## 11. 参考资料

**体系结构/CPU/内存**

- Intel SDM：<https://www.intel.com/content/www/us/en/developer/articles/technical/intel-sdm.html>；AMD64 APM：<https://www.amd.com/en/developer/resources/technical-documentation/amd64-architecture-programmers-manual.html>；Arm ARM：<https://developer.arm.com/documentation/ddi0487/latest/>
- Arm ABI：<https://github.com/ARM-software/abi-aa>；System V AMD64 ABI：<https://gitlab.com/x86-psABIs/x86-64-ABI>
- Drepper 内存论文：<https://www.akkadia.org/drepper/cpumemory.pdf>；Agner Fog：<https://www.agner.org/optimize/>；RISC-V/RVA23：<https://riscv.org/technical/specifications/>

**数据/编码**

- IEEE 754-2019：<https://standards.ieee.org/standard/754-2019.html>；Unicode 16.0（内容基线）：<https://www.unicode.org/versions/Unicode16.0.0/>；Unicode 18.0（最新）：<https://www.unicode.org/versions/Unicode18.0.0/>；RFC 3629：<https://www.rfc-editor.org/rfc/rfc3629>；UAX #15：<https://www.unicode.org/reports/tr15/>

**编译/链接/装载**

- ELF gABI：<https://refspecs.linuxfoundation.org/elf/gabi4+/contents.html>；man7：<https://man7.org/linux/man-pages/>；GNU ld：<https://sourceware.org/binutils/docs/ld/>；glibc：<https://sourceware.org/glibc/manual/>；CSAPP/*Linkers and Loaders*

**OS/IO/性能**

- Linux：<https://docs.kernel.org/>；perf：<https://perf.wiki.kernel.org/>；Brendan Gregg：<https://www.brendangregg.com/>；io_uring：<https://kernel.dk/io_uring.pdf>
- PCI-SIG：<https://pcisig.com/>；NVMe：<https://nvmexpress.org/specifications/>；JEDEC DDR5：<https://www.jedec.org/standards-documents/docs/jesd79-5>；Apple：<https://developer.apple.com/documentation/apple-silicon>
- Jeff Dean《Latency Numbers》（2012）；Colin Scott：<https://colin-scott.github.io/personal_website/research/interactive_latency.html>；JMH：<https://openjdk.org/projects/code-tools/jmh/>；Google Benchmark：<https://github.com/google/benchmark>

> 说明：关键结论已对照官方标准/文档核实（ABI、ELF、IEEE 754、UTF-8、PCIe、DDR5、Apple M1 带宽）。实测 **Apple M3 / macOS / Apple clang 21**，量级。与 [Java 并发总结](../backend/java/concurrency/summary.md) 的 MESI/`@Contended` 口径、[JavaScript 类型转换](../frontend/javascript/types-and-coercion.md) 的 IEEE 754 推导口径一致；Linux 6.x/glibc 2.39+ 为写作基线。

---

## 12. 附：一页速记

**性能**
1. `时间 = IC × CPI / f`；`IPC=1/CPI`；CPI 随负载变。
2. Amdahl `S=1/((1-p)+p/N)`，串行封顶；加核前先找串行。
3. 延迟：L1 1 ns、L2 4 ns、L3 10~40 ns、DRAM 80~120 ns、NVMe 几十 µs、HDD 10~13 ms。

**CPU**
4. 五级流水 IF/ID/EX/MEM/WB；结构/数据/控制冒险；转发+停顿。
5. 分支失败 15~20 周期（最好情况），目标不在 i-cache 时可上百；乱序按序提交；超标量 4~8 宽；SIMD 128/256/512。
6. x86 TSO 强、ARM 弱；无锁用 acquire/release。

**缓存**
7. 行大小 x86 64 B、Apple 128 B；miss 拉整行。
8. MESI：M/E/S/I；写前拿独占；MESI≠顺序一致。
9. store buffer/invalidate queue→屏障；x86 mfence/lock，ARM dmb。
10. 伪共享：同行多核写；padding/@Contended/线程本地。
11. 行优先 vs 列优先可差约 20×（随写法 10~20×）；分块提高计算/访存比。

**数据**
12. 补码 `-128=0x80`；范围不对称；`abs(INT_MIN)` 溢出。
13. C 有符号溢出 UB；Java/Go 回绕；Rust debug panic/release wrap。
14. binary64=1+11+52；0.1+0.2=0.30000000000000004。
15. 金额整数分/BigDecimal；浮点比较 ULP/相对误差。
16. UTF-8 1~4 字节；UTF-16 代理对；乱码先查解码字符集。
17. 小端 x86/ARM；网络大端；padding 按最大对齐补。

**链接装载**
18. 预处理→编译→汇编→链接；`.o` 可重定位；ELF section/segment。
19. `.bss` 不占文件；静态自包含；动态共享但依赖 loader。
20. PIC 用 GOT，PLT 跳板；懒绑定；Full RELRO 只读 GOT。
21. execve→映射 PT_LOAD→ld.so→`_start`→`__libc_start_main`→main。
22. SysV 参数 rdi/rsi/rdx/rcx/r8/r9；AAPCS64 x0~x7；栈 16 B 对齐。
23. 栈保护 canary/NX/ASLR/RELRO/CET，没有万能层。

**IO/OS**
24. PCIe 5.0 x16≈63 GB/s 单向；6.0 x16 标称 128 GB/s 单向（FLIT 后 TLP ~118 GB/s），双向 256 GB/s。
25. 轮询/中断/DMA；寄存器访问分 PIO/MMIO；高 PPS 用 NAPI；IOMMU 隔离 DMA。
26. HDD 随机差在寻道/旋转；SSD 写放大来自异地更新+GC；NVMe 多队列。
27. `QD≈IOPS×延迟`；看 P99。
28. 4 级页表 9/9/9/9/12；TLB miss 走 page walk；大页降压力。
29. 页缓存让第二次读快；fsync 才持久化；O_DIRECT 绕过。
30. syscall 空调用 50~150 ns（KPTI 后几百 ns~1 µs）；vDSO/io_uring 减少陷入；线程切换 1~3 µs、进程 2~10 µs。
31. eBPF：kprobe/uprobe/tracepoint/XDP，verifier+JIT，生产采样聚合。

**一句话**
> 计算机基础的所有面试题，最终都指向同一个判断：**你知不知道自己写的每一行代码，正在用哪一层抽象换取开发效率，而这个抽象在什么时候会以性能、正确性或安全的形式泄漏出来。**

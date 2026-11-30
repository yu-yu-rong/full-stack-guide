# CPU 架构与内存一致性：从指令流水线到 MESI 与内存屏障

> 一句话概括：CPU 的快，来自「流水线 + 乱序 + 推测执行 + 多级缓存」这四件事；而并发的难，也正来自这四件事——为了让它们生效，硬件**必须**允许指令与内存访问重排，缓存一致性协议又只管「单个地址最终一致」而不管「多个地址谁先谁后」；
> 本文从冯·诺依曼结构一路讲到 MESI 状态机、x86 的 TSO 与 ARM 的弱内存序，把「一条指令怎么跑完」和「两个核为什么看不到彼此的写」串成同一条因果链。

预计阅读时间：大约 85 分钟

所属主题：[计算机基础常见面试题总结](summary.md)

**版本基线**：x86-64 以 **Intel SDM**（Order Number 253665 / 253668）与 **AMD APM Vol 2** 为准；ARMv8-A 以 **ARM ARM（DDI 0487）** 为准；Linux 以 **6.x** 为准。引用 SDM 时有个坑要先说清楚：**Vol 3A 近两年连续重排过章节号**——内存序章节 2025-10 rev 089 为 §10.2，2024 版为 §9.2，更早版本为 §8.2；缓存控制 2025-10 rev 089 为第 13 章，2024 过渡版第 12 章，旧版第 11 章。本文一律「章节名 + 带 revision 的编号」双写，**按章节名检索比按编号可靠**。

本文**不**讲 Java 内存模型（happens-before、`volatile` 在 JMM 中的语义、DCL、final 语义），那部分见 [Java 内存模型与 volatile](../backend/java/concurrency/jmm-and-volatile.md)。两篇的分工是「规范」与「硬件」：本文只讲真实的 CPU 与真实的内存系统，规范的动机留给那篇推导。

---

## 0. 阅读路线

| 读者 | 建议阅读 | 关注点 |
| --- | --- | --- |
| 初级（1 年内） | 1、2.1、2.2、3.1、3.2、4.1 | CPU 由哪些部件组成、一条指令怎么走完、什么是流水线冒险 |
| 中级（1~3 年） | 2、3、4、7.3~7.4 | 超标量与乱序、分支预测、SIMD / SMT、用 `perf` 看瓶颈 |
| 高级（3 年+） | 3.3~3.6、5、6 | ROB 与寄存器重命名、MESI 状态转换、TSO 与弱序、屏障与 C11 映射 |
| 资深 / 架构选型 | 4.4~4.5、6.9、7、8 | NUMA 与大小核、可移植性陷阱、什么场景才值得关心微架构 |

目录：

1. 体系结构与数据通路：CPU 里到底有什么
2. 指令周期与指令集：CISC、RISC 与微操作
3. 流水线：从五级到乱序执行
4. 并行：ILP、SIMD、SMT 与多核
5. 缓存一致性：MESI 与它的邻居
6. 内存序：TSO、弱序与屏障
7. 性能与代价：IPC、主频墙与 perf
8. 工程判断：什么时候该关心微架构
9. 高频追问集
10. 参考资料
11. 附：一页速记

---

## 1. 体系结构与数据通路：CPU 里到底有什么

### 1.1 冯·诺依曼：把「程序」也当成数据

**结论**：冯·诺依曼体系的核心不是「五个部件」，而是**存储程序（stored-program）**——指令和数据放在同一个可读写的存储器里，用同一套地址空间、同一条通路搬运。这一条决定了此后七十年所有性能问题的形状。

**机制**：1945 年的 EDVAC 报告确立了这套结构。教科书把它拆成五大部件：**运算器、控制器、存储器、输入设备、输出设备**。CPU 芯片内部则对应「运算器 + 控制器 + 寄存器堆」。

**边界/代价**：指令和数据共享存储器与总线，就带来**冯·诺依曼瓶颈**——取指和取数会争抢同一份带宽。可用带宽约等于「字宽 × 频率」，而 CPU 的执行速度早就远高于这个数。

**实践/追问**：现代 CPU 为此做了三件事：L1 指令缓存与数据缓存分离（1.2）、把已解码指令缓存起来不再重复取指（2.4 的 uop cache）、以及硬件预取。面试问「冯·诺依曼瓶颈是什么、怎么缓解」，答到「取指与取数争带宽 + 分离缓存/uop cache/预取」就到位了。

### 1.2 哈佛架构与「修正的哈佛」

**结论**：纯哈佛架构让指令与数据有独立的地址空间与总线，可以同拍取指、取数；但**现代通用 CPU 既不是纯冯·诺依曼，也不是纯哈佛**，而是「修正的哈佛」——L1 层分离，L2 及以上统一。

| 维度 | 冯·诺依曼 | 哈佛 | 修正的哈佛（x86-64 / ARMv8-A） |
| --- | --- | --- | --- |
| 指令与数据地址空间 | 统一 | 分离 | 统一（同一虚拟地址空间，靠权限位区分） |
| 取指与取数能否并行 | 不能（争总线） | 能 | 能（L1I / L1D 双端口独立） |
| 指令能否被当数据改写 | 天然可以 | 通常不行 | 可以，但要刷新流水线（见 6.4 的 ISB） |
| 典型场景 | 通用计算机 | DSP、单片机、部分嵌入式 | 所有现代高性能通用 CPU |

**边界/代价**：「修正」二字是有代价的：既然指令也能被当数据写（JIT、动态链接、自修改代码），硬件就必须处理**指令与数据缓存不同步**的问题——写完代码段后要显式同步指令流。x86 靠「序列化指令 + 跳转」隐式处理，ARM 必须显式执行 `ISB`，否则可能执行到旧的指令副本。这是 JIT 引擎在 ARM 上必须写对的细节。

### 1.3 数据通路：一条 `add` 指令走过的路

```mermaid
flowchart LR
    subgraph CPU["CPU 芯片（一个核）"]
        direction LR
        CU["控制器 CU<br/>PC / IR / 译码 / 时序"]
        REG["寄存器堆"]
        ALU["ALU"]
        MMU["MMU / TLB<br/>虚拟地址 → 物理地址"]
        L1I["L1 指令缓存"]
        L1D["L1 数据缓存"]
        L2["L2（本核私有）"]
    end
    MEM["主存 DRAM"]
    IO["I/O 设备"]

    CU -- "① 取指：PC 送地址" --> L1I
    L1I -- "② 指令进 IR" --> CU
    CU -- "③ 控制信号" --> ALU
    REG -- "读操作数" --> ALU
    ALU -- "④ 结果写回" --> REG
    ALU -. "⑤ load / store 地址经 MMU" .-> L1D
    L1D -. "load 数据返回" .-> ALU
    L1I --> L2
    L1D --> L2
    L2 --> MEM
    MEM <--> IO
```

**机制**：一条寄存器加法只需要 ①取指 → ②译码（IR 里拿到操作码和寄存器号）→ ③读寄存器堆 → ④ALU 运算 → ⑤写回。访存类指令多一条支路：地址经 MMU/TLB 翻译后访问 L1D。**控制器不发数据、只发控制信号**；数据在「寄存器堆—ALU—缓存」之间流动，这条路径就叫**数据通路（datapath）**。

### 1.4 CPU 内部组成速查

| 部件 | 作用 | 面试常问的点 |
| --- | --- | --- |
| ALU（算术逻辑单元） | 加减、位运算、比较 | 有几个？现代核有 4~6 个整数 ALU 端口，加法延迟 1 cycle |
| CU（控制器） | 取指、译码、发控制信号、处理中断异常 | 硬布线 vs 微程序；x86 复杂指令走微码（microcode） |
| 寄存器堆（register file） | 最快的存储，1 cycle 内可读写 | **架构寄存器只有 16 个（x86-64）**，靠重命名扩到几百个物理寄存器（3.3） |
| PC（程序计数器） | 下一条要取的指令地址 | 分支如何改 PC：预测 + 校验 + 失败回滚 |
| IR（指令寄存器） | 存放当前译码的指令 | — |
| 标志寄存器（flags） | 条件码 ZF/CF/SF/OF | x86 的隐式 flags 依赖是重命名的负担，也是宏融合的抓手 |
| MMU / TLB | 地址翻译与权限检查 | 缺页、大页（2 MB / 1 GB）、TLB 命中率对性能的影响常被低估 |
| LSU（访存单元） | 访存地址生成与执行 | **store buffer 就在这一层**（5.6），是内存序问题的物理来源 |

### 1.5 一次访存要多久：所有优化的数量级依据

| 层级 | 命中延迟（cycle） | 折算时间 | 典型容量（单核视角） |
| --- | --- | --- | --- |
| 寄存器 | 0~1 | < 0.3 ns | 数百个物理寄存器 |
| L1D | 4~5 | ~1.3 ns | 32~48 KB |
| L2 | 12~20 | ~4~7 ns | 0.5~2 MB |
| L3 / LLC | 30~70 | ~10~25 ns | 8~100+ MB（多核共享） |
| 本地 DRAM | 200~350 | ~80~100 ns | GB 级 |
| 远程 NUMA 节点 | 约本地 1.3~2 倍（平台相关，最高约 2.2×） | ~100~220 ns | — |
| NVMe SSD | ~10⁵ | ~50~100 µs | TB 级 |

**一句话**：**一次 DRAM 访问的时间，够执行几千条指令**。这就是为什么「缓存友好」比「少几条指令」重要得多，也是乱序执行、预取、SIMD 存在的全部理由。（本表的缓存与 DRAM 数值为 x86 典型值；Apple M 系列、ARM 服务器核的 L1/L2/LLC 容量与延迟差异很大，见 [存储层次与 CPU 缓存](storage-hierarchy-and-cache.md) 3.1。缓存的组织方式、替换与写策略、TLB 与缓存友好编程见同篇。）

**追问：既然 L1 只要 4 cycle，为什么一次链表遍历还是这么慢？**
期望答案：链表节点在堆上分散，每次 `next` 都要等一次潜在 L2/DRAM 访问，且**下一次地址依赖上一次的结果**——这是「指针追逐（pointer chasing）」纯串行依赖链，乱序执行无从重叠，IPC 会掉到 0.5 以下。数组遍历则天然可并行预取。

---

## 2. 指令周期与指令集：CISC、RISC 与微操作

### 2.1 指令周期的五个阶段

**结论**：教科书（MIPS 口径）把一条指令分成 **IF 取指 → ID 译码 → EX 执行 → MEM 访存 → WB 写回** 五段。真实 CPU 会把它切成 10~20 级以上，因为**每一级做的事情越少，频率就能做得越高**。

| 阶段 | 做什么 | 用到的部件 |
| --- | --- | --- |
| IF（Instruction Fetch） | PC 送地址，从 L1I 取指令，PC 自增 | PC、L1I、分支预测器（决定下一个 PC） |
| ID（Instruction Decode） | 译码、读寄存器堆、生成控制信号 | 译码器、寄存器堆 |
| EX（Execute） | ALU 运算 / 地址计算 / 分支条件判断 | ALU、AGU |
| MEM（Memory） | load / store 访问 L1D | LSU、TLB |
| WB（Write Back） | 结果写回寄存器堆 | 寄存器堆 |

**边界/代价**：级数越深，频率越高，但**分支预测失败要丢弃的指令越多**，清空代价越大（3.5）。这就是「深度流水线」这条路在 Pentium 4（31 级）走到尽头的原因。

### 2.2 CISC vs RISC：x86-64 与 ARMv8-A 对照

**结论**：CISC 与 RISC 的差别**不在「指令条数多少」**，而在三个可验证的工程属性：**编码是否定长、访存是否只允许 load/store 做、指令是否适合等长流水**。

| 维度 | x86-64（CISC 血统） | ARMv8-A / A64（RISC 血统） |
| --- | --- | --- |
| 指令长度 | **1~15 字节变长** | **定长 32 位** |
| 通用寄存器 | 16 个（RAX~R15） | 31 个 64 位（X0~X30）+ XZR/SP |
| 操作数模型 | 2 操作数，dst 兼作 src，隐式更新 flags | 3 操作数，flags 由 CMP/TST 等显式产生 |
| 访存 | 大多数指令可以直接带内存操作数 | **只有 LDR/STR 家族访存**（load-store 架构） |
| 寻址方式 | 极丰富：基址 + 变址×比例 + 位移、RIP 相对 | 有限：基址 + 立即数偏移、寄存器偏移、前/后变址 |
| 条件执行 | 靠 `jcc` 跳转 | 有 PSTATE.NZCV 条件标志与 `B.cond`/`CSEL`，但不像 AArch32 那样普遍支持逐指令条件执行 |
| 解码难度 | 高：要先定长、再译码，需预解码器 | 低：字段位置固定，可并行译码 |
| 代码密度 | 高（i-cache 友好） | 较低（但 A64 比 A32 已大幅改善） |

**边界/代价**：代码密度这一项常被忽略——**同样的热点循环，x86 的机器码往往比 AArch64 小 10~25%**，在 i-cache 紧张的负载（解释器、巨大的 switch）上，x86 的 i-cache 命中率反而更好，部分抵消了「变长指令难解码」的劣势。

### 2.3 指令编码与寻址方式

**机制（x86）**：一条指令由「可选前缀（legacy prefix / REX / VEX / EVEX）+ 操作码 + ModRM + SIB + 位移 + 立即数」拼成，长度从 1 到 15 字节。「变长」意味着**必须先解码出长度，才能知道下一条指令从哪开始**——这是 x86 前端复杂度的根源。

**机制（A64）**：32 位编码里，高 5~11 位是操作码域，其余按固定位置切分为 Rd/Rn/Rm/imm，**不需要长度解码**，因此可以一次取 16 字节、并行译出 4 条。

| 寻址方式 | x86 示例 | A64 示例 |
| --- | --- | --- |
| 立即数 | `mov eax, 42` | `mov w0, #42` |
| 寄存器直接 | `mov eax, ebx` | `mov w0, w1` |
| 基址 + 位移 | `mov eax, [rbx+8]` | `ldr w0, [x1, #8]` |
| 基址 + 变址×比例 | `mov eax, [rbx+rcx*4]` | `ldr w0, [x1, x2, lsl #2]` |
| PC 相对 | `lea rax, [rip+0x1234]` | `adr x0, label` |
| 前/后变址（写回基址） | 无直接等价（需两条） | `ldr w0, [x1, #8]!` |

### 2.4 x86 前端：把 CISC 解码成微操作

**结论**：**x86 对外是 CISC，对内是 RISC。** 前端把一条 x86 指令拆成 1~4 个（个别指令几十个）**微操作（micro-op，简称 μop）**，后端只认 μop。所以「x86 是 CISC 所以后端笨重」这个说法，在解码之后就不成立。

**机制**，按流水顺序：

1. **长度解码**：先扫出指令边界（这就是为什么 x86 取指带宽按「字节」算：Golden Cove 32 字节/cycle）。
2. **译码**：Skylake 是「1 个复杂译码器 + 3 个简单译码器」的 4 宽结构；Golden Cove 改成 **6 宽译码**（AnandTech 2021 报道其取消了独立复杂译码器）。
3. **融合**：**宏融合（macro-fusion）**把 `cmp/test + jcc` 合成一个 μop；**微融合（micro-fusion）**把 `load + ALU` 合成一个 μop，减少后端压力。
4. **μop cache（Intel 称 DSB，Decoded Stream Buffer）**：缓存**已解码**的 μop 流，命中时整个绕过译码器，直接送进 μop 队列。这是 x86 能扛住变长指令的关键——热点代码只在第一次付出解码代价。

| 微架构 | 译码宽度 | μop cache | μop 队列 | 重命名/分配 | 提交宽度 | ROB |
| --- | --- | --- | --- | --- | --- | --- |
| Skylake（2015） | 4 宽 | 1536 | 128 | 4 宽 | 4 宽 | 224 |
| Sunny Cove（2019） | 4 宽 | 2304 | 140 | 5 宽 | 5 宽 | 352 |
| Golden Cove（2021） | **约 6 宽** | **约 4096** | 约 144 | 约 6 宽 | 约 8 宽 | **约 512** |
| Lion Cove（2024） | 8 宽 | 约 5.25K | 192 | 8 宽 | 12 宽 | 576 |
| AMD Zen 4（2022） | 4 宽 | 约 6.75K（+68%） | — | 6 宽 | — | 320 |

（数据来自厂商公布与 AnandTech、Chips and Cheese 等第三方逆向分析，不同资料对个别项口径略有差异。）

**边界/代价**：μop cache 命中率决定前端会不会成为瓶颈。代码体积膨胀（过度内联、模板爆炸、巨大的 `switch` 跳转表）会打穿 μop cache，退回慢速译码路径——这正是 Top-down 方法里 `Frontend_Bandwidth` 那一类瓶颈（7.4）。

**追问：ARM 定长指令是不是一定比 x86 解码快？**
期望答案：单看解码，定长确实更简单（Apple M 系列做到 8 宽译码）。但 x86 用 μop cache 把「解码」从稳态路径上摘掉了，实际差距远小于理论差距；真正拉开差距的是寄存器数量（31 vs 16，虽然重命名能缓解）和编码密度带来的 i-cache 差异。

---

## 3. 流水线：从五级到乱序执行

### 3.1 经典五级流水与理想 IPC

**结论**：五级流水在稳态下**每周期完成一条指令**，理想 IPC = 1；把它加宽到 4 路发射，理论 IPC = 4。真实程序受依赖链、分支、缓存限制，整数负载的 IPC 常在 1~3 之间。

```
cycle:    1    2    3    4    5    6    7    8
I1:      IF   ID   EX   MEM   WB
I2:           IF   ID   EX    MEM   WB
I3:                IF   ID    EX    MEM   WB
I4:                     IF    ID    EX    MEM   WB
```

上表把「流水线」这件事讲完了：**每个部件每拍都在干活**，吞吐 = 1 条/周期，但**单条指令的延迟**仍是 5 拍。**吞吐与延迟是两件事**——这是后面理解乱序、SMT、NUMA 的通用视角。

### 3.2 三类冒险、转发与停顿

**结论**：流水线要连续流动，必须处理三类冒险。其中**数据冒险**是面试重点，而「转发」能解决大部分但不能解决全部。

| 冒险类型 | 起因 | 典型例子 | 解决手段 |
| --- | --- | --- | --- |
| 结构冒险（structural） | 两个阶段争同一硬件 | 单端口存储器同时被 IF 与 MEM 访问 | 分离 I/D 缓存、复制端口、加流水级 |
| 数据冒险（data） | 后一条指令要用前一条的结果 | `add r1,r2,r3` 后紧跟 `sub r4,r1,r5` | **转发（forwarding/bypass）**、停顿插泡、寄存器重命名 |
| 控制冒险（control） | 不知道下一条该取哪 | 条件分支、间接跳转、返回 | 分支预测、延迟槽、提前解析 |

**转发（forwarding）**：ALU 结果不必等写回寄存器堆，直接从 EX/MEM 流水寄存器的输出「短路」到下一指令的 ALU 输入。EX→EX、MEM→EX 两条旁路覆盖了绝大多数情况。

**边界/代价：load-use 冒险**。`load` 的数据要到 MEM 段末尾才拿到，紧接着用它的指令**至少空一拍**。这就是为什么「指针追逐」比「算术链」更慢、也更难被编译器调度——硬件补不了这个洞。

**延迟槽（delay slot）**：MIPS I 与 SPARC 在分支指令后放一个「无论跳不跳都会执行」的槽位，把这个气泡交给编译器填。代价是 ISA 永久背上一个反直觉规则，且填不满时就是纯浪费。**x86 与 AArch64 都没有延迟槽**——AArch64 在 2011 年设计时明确选择了「不做架构可见的流水线细节」。

### 3.3 超标量、乱序执行、寄存器重命名与 ROB

**结论**：现代高性能核的骨架是「**顺序取指/译码/重命名 → 乱序发射执行 → 顺序提交**」。乱序的合法边界只有一条：**单线程可观测语义不变**（as-if-serial）。保证这一点的装置就是 **ROB（重排序缓冲）**。

```mermaid
flowchart TB
    subgraph FE["前端（顺序）"]
        F1["取指 Fetch<br/>BTB 给出预测目标"] --> F2["译码 Decode<br/>x86 → μop"]
    end
    subgraph BE["后端（乱序）"]
        B1["重命名 Rename<br/>架构寄存器 → 物理寄存器<br/>ROB 分配表项"] --> B2["发射队列 / 调度器<br/>操作数就绪即发射"]
        B2 --> B3["执行 Execute<br/>ALU / AGU / FP / LSU"]
    end
    subgraph RT["提交（顺序）"]
        R1["按程序顺序 retire<br/>释放物理寄存器、抛异常"]
    end
    F2 --> B1
    B3 --> R1
    B2 -. "分支预测错误 / 内存序冲突" .-> F1
```

按机制拆开看：

1. **超标量（superscalar）**：每周期取、发射、执行多条。宽度受限于译码宽度、发射端口数和 ROB 大小。
2. **寄存器重命名（register renaming）**：x86 只有 16 个架构寄存器，如果按名字分配，`mov rax,[a]; mov rax,[b]` 这种**写后写（WAW）**和**读后写（WAR）**会制造大量**假依赖**。重命名把架构寄存器动态映射到几百个物理寄存器（Golden Cove：280 项整数 + 332 项向量），假依赖当场消失，**只剩真依赖（RAW）**。这是乱序执行能有效的前提。
3. **ROB**：指令按程序顺序进入 ROB，乱序执行，**按程序顺序提交**。它同时解决三件事：精确异常（异常只在该指令成为最老指令时才报）、推测执行的回滚点（分支预测错了就从 ROB 里丢掉年轻指令）、物理寄存器的回收（提交后才释放）。
4. **调度器（reservation station / issue queue）**：指令在这里等操作数，齐了就走。这是 Tomasulo 算法（1967，IBM System/360 Model 91）的直系后代。
5. **内存消歧（memory disambiguation）**：load 可以越过前面地址未知的 store 提前执行，靠地址预测赌「不冲突」；赌错就触发 **machine clear**（Top-down 里的 `Machine_Clears`），代价接近一次分支预测失败。

**边界/代价**：ROB 越大，能「在飞」的指令越多，越能吞下长延迟（DRAM 未命中、除法、分支解析）。但 ROB 的调度器是全相联查找（CAM），**面积和功耗随项数超线性增长**——所以 ROB 从 224（Skylake）涨到 512（Golden Cove）用了六年。另一个直接后果：**ROB 塞满时，前端必须停**，此时任何一次缓存未命中都会直接变成 IPC 下跌。

**追问：重命名能消除所有假依赖吗？**
期望答案：能消除 WAW/WAR，但**不能消除真依赖（RAW）**，也不能消除内存别名造成的依赖（编译器无法确定两个指针是否指向同一地址，只能保守处理或靠运行时消歧）。另外 `flags` 这种隐式状态也需要单独的重命名（Golden Cove 用 248 项 flags 寄存器文件）。

### 3.4 分支预测：从 2-bit 计数器到 TAGE

**结论**：分支预测是前端最重要的部件。它的准确率决定流水线能否持续供料——**每 100 条指令里有 1 次预测错误，在 IPC≈1 的标量负载下约损失 15~20% 的性能；宽发射核上损失更大**。

| 层次 | 机制 | 解决的问题 | 出处 |
| --- | --- | --- | --- |
| 静态 | 总是 taken；或 BTFN（Backward Taken, Forward Not-taken，利用循环启发式） | 无历史信息时的兜底 | 教科书 |
| 1-bit / 2-bit 饱和计数 | 每个分支一个计数器，2-bit 带迟滞更稳 | 单个分支的偏向性 | Smith, ISCA 1981 |
| 两级自适应 | 分支历史寄存器（BHR）+ 模式历史表（PHT） | 利用历史相关性（如 `if (a==0) if (b==0)`） | Yeh & Patt, MICRO 1991 |
| gshare | 全局历史 XOR PC 去索引 PHT | 减少不同分支间的别名冲突 | McFarling, 1993 |
| BTB + RAS | 分支地址 → 目标地址缓存；返回地址栈预测 `ret` | 「跳到哪」，不必等译码算出目标 | — |
| TAGE | 几何级数长度的多张历史表 + 部分标记，**最长匹配优先** | 长短历史兼顾、抗别名 | Seznec & Michaud, JILP 2006 |
| 现代商用 | 「TAGE-like」+ 感知机 / ITTAGE 的混合体 | 间接跳转、深层历史 | Intel/AMD 均不公开细节 |

**关键点**：BTB 与方向预测是**两件事**——方向预测回答「跳不跳」，BTB 回答「跳到哪」。间接跳转（虚函数调用、`switch`、解释器的 dispatch 循环）方向可能好预测，但**目标**难预测，所以需要 ITTAGE 这类专门预测目标的部件。

**边界/代价**：Golden Cove 的方向预测器用 **194 个 taken 分支的全局历史**（HandWiki 引 Intel 资料），BTB 分三级 128 / 6K / 12K 项；Zen 4 的 L1 BTB 1536 项、L2 BTB 约 7K 项。这些结构都是**推测执行攻击的落点**（3.6）。

### 3.5 预测失败的代价

**结论**：一次预测失败 = 丢弃前端已取入的所有指令 + 从正确目标重新取指。代价 ≈「流水线深度 + 重新填满的时间」。

| 情形 | 典型代价 | 说明 |
| --- | --- | --- |
| 分支预测错误（最好情况，全部命中 L1） | **15~20 cycle** | Golden Cove 最好情况 **17 cycle**（AnandTech：6 宽译码多了一级，从 16 涨到 17） |
| 预测错误 + 目标未命中 i-cache | 30~100+ cycle | 目标代码不在缓存里，还要等 L2/LLC |
| 间接跳转错误 | 同分支，且更难预测 | 虚函数密集代码在 profiler 里常表现为 `branch-misses` 高 |
| machine clear（内存序冲突） | 接近分支预测失败 | Top-down 的 `Bad_Speculation.Machine_Clears` |

**实践**：把热点路径上的不可预测分支改成**无分支**写法（查表、`cmov`、位运算），或用 `__builtin_expect` / PGO 让编译器把冷路径挪走。注意「消除分支」不总是更快——`cmov` 会强制两个操作数都求值，若其中一侧是昂贵计算，反而更慢。

### 3.6 推测执行的边界：Spectre 与 Meltdown

**结论**：推测执行允许「可能不该执行」的指令先跑，架构状态由 ROB 回滚，**但微架构状态（缓存内容、BTB、分支历史）不会回滚**。这个不对称就是侧信道。

| 攻击 | CVE | 利用的机制 | 典型缓解 |
| --- | --- | --- | --- |
| Spectre v1（边界检查绕过） | 2017-5753 | 推测执行越过数组边界检查，用越界读到的值做地址去触达缓存，靠访问时间反推 | `array_index_nospec()`、`lfence`、编译器插桩 |
| Spectre v2（分支目标注入） | 2017-5715 | 攻击者训练受害者进程的 BTB，让受害者的间接跳转落到 gadget | retpoline、IBRS/IBPB、eIBRS |
| Meltdown | 2017-5754 | 乱序执行在权限检查报错之前就把数据前递给依赖指令，fault 到提交时才报 | KPTI（用户态页表不映射内核） |

**边界/代价**：这三类攻击**不破坏功能正确性**，破坏的是**机密性**（跨权限/跨进程读出本不该读的内存）。缓解不是免费的：KPTI 让每次系统调用都要切换页表并冲刷 TLB，在 syscall 密集负载上有可观开销；retpoline 把间接调用改成「返回指令 + 陷阱」的序列，间接调用密集的代码会变慢。

**追问：Meltdown 是「推测执行」问题吗？**
期望答案：严格说 Meltdown 利用的是**乱序执行 + 延迟的权限检查**：那条 load 在架构上一定会 fault，但它的数据在 fault 被报告前已经被乱序执行取回并前递给了依赖指令。Spectre v2 才是纯分支预测/推测问题。两者常被混称「推测执行漏洞」，讲清楚区别是加分项。

### 3.7 一条指令的一生

把 3.1~3.5 串起来：**取指（BTB 猜目标）→ 译码（x86 拆 μop）→ 重命名（假依赖消失）→ 进 ROB 与发射队列 → 操作数齐了乱序执行 → 按程序顺序提交**。任何一环出问题，表现为三种「槽浪费」：前端供不上（frontend bound）、后端等数据（backend bound）、执行了又丢掉（bad speculation）。这三类加上「有效提交」，就是 7.4 的 Top-down 四分类。

---

## 4. 并行：ILP、SIMD、SMT 与多核

### 4.1 指令级并行与 Amdahl

**结论**：单核性能 ≈ **IPC × 频率**；多核收益受 Amdahl 定律约束。指令级并行（ILP）有硬天花板：真依赖链长度、ROB 窗口大小、发射宽度、可并行的访存数。

Amdahl：加速比上限 `S(n) = 1 / (s + (1-s)/n)`，其中 `s` 是不可并行部分占比。

| 可并行比例 | 8 核 | 32 核 | 128 核 | 渐近上限 |
| --- | --- | --- | --- | --- |
| 90% | 4.7× | 7.8× | 9.3× | 10× |
| 95% | 5.9× | 12.5× | 17.4× | 20× |
| 99% | 7.5× | 24.4× | 56× | 100× |

**边界**：Amdahl 是「固定问题规模」的口径；如果问题规模随核数增长（弱扩展），看的是 Gustafson 定律。工程上更常见的是「并行度不够 + 同步开销 + 负载不均」三者叠加，而不是理论公式本身。

### 4.2 SIMD：数据级并行

**结论**：SIMD 用一条指令处理多个数据，是「不增加频率也能提升吞吐」的主要手段——尤其在 AI 推理、数据库扫描、图像处理上。

| 扩展 | 位宽 | 寄存器 | 特点 |
| --- | --- | --- | --- |
| SSE / SSE2 | 128 | 16 × XMM | x86-64 的基线（SSE2 是 ABI 要求） |
| AVX / AVX2 | 256 | 16 × YMM | 浮点/整数 256 位；FMA 融合乘加 |
| AVX-512 | 512 | **32 × ZMM** + 8 个掩码寄存器 k0~k7 | 掩码让「分支」向量化；但功耗/频率代价大 |
| NEON（ASIMD） | 128 | 32 × V | ARM 的基础 SIMD，AArch64 必备 |
| SVE / SVE2 | **128~2048 可伸缩** | 32 × Z + 谓词寄存器 | 同一份二进制适配不同向量长度 |

**边界/代价**：

- **AVX-512 的频率代价**：Skylake-X 上按指令组合与向量宽度分级降频（license-based），重载 AVX-512 可降 15~20%；Ice Lake 起显著改善；**AMD Zen 4 用「双泵 256 位」实现 AVX-512，不降频但吞吐减半**；**Alder Lake 的 P 核直接熔断了 AVX-512**（为与 E 核保持一致，后期步进物理熔断）。
- **SVE 的价值在服务器**：ARM 服务器核的向量宽度各不相同（128/256 ），SVE 让同一份 `.so` 跑在不同宽度的核上而不必重编译——代价是「向量长度未知」，循环要写成 strip-mining 形式。
- 自动向量化的前提是编译器能证明无别名：加 `restrict`、保证连续访问、避免在循环里做函数调用。

### 4.3 SMT（超线程）

**结论**：一个物理核暴露两个逻辑核，**复制架构状态（寄存器、PC、部分 ROB 分区），共享执行单元与缓存**。收益来自「填满单线程填不满的发射槽」——对**访存密集、分支密集**的负载收益 15~30%，对纯计算密集负载可能是负收益（争抢执行端口）。

**边界/代价**：

- **安全**：同一物理核的两个超线程共享执行单元与缓存，构成侧信道（PortSmash、MDS 系列）。部分多租户/合规场景默认关闭 SMT 或提供关闭选项，也有按「独占物理核」售卖的实例；主流实例是否开启需按厂商文档确认。
- **确定性**：延迟敏感场景关 SMT，减少同核干扰。
- **拓扑暴露**：虚拟机里的 `lscpu` 可能把 SMT 拓扑暴露错误，导致调度器做出错误决策。

### 4.4 SMP 与 NUMA

**结论**：小规模多核是 UMA（所有核到内存延迟相同）；核数一多，内存控制器分片，就变成 NUMA——**访问本地内存快，访问别的节点的内存慢约 1.3~2 倍（平台相关，最高约 2.2×）**。

| 模型 | 内存访问延迟 | 典型规模 | 编程影响 |
| --- | --- | --- | --- |
| UMA / SMP | 一致 | 单路、少核 | 基本无感 |
| NUMA | 本地 vs 远程差约 1.3~2×（最高约 2.2×） | 多路服务器、Chiplet | 线程与内存要「同节点」 |

**实践（Linux）**：

```bash
numactl --hardware                 # 看节点、每节点 CPU 与内存
numastat -p $(pgrep mysqld)        # 看进程的本地/远程内存命中
numactl --cpunodebind=0 --membind=0 ./server   # 绑核 + 绑内存
```

**机制**：Linux 默认 **first-touch** 策略——内存页在**第一次被写**的那个 CPU 所在节点上分配。所以「主线程初始化大数组、再交给别的线程处理」会让一半访问变成远程访问。NUMA balancing（AutoNUMA）会周期性扫描并迁移热页，但迁移本身有成本，且对延迟敏感负载是噪声。

### 4.5 大小核（P-core / E-core）与调度

**结论**：P 核追求单线程延迟与峰值性能，E 核追求每瓦吞吐与面积效率。混合架构把「调度」从「挑一个空闲核」变成了「挑一个**合适的**核」。

**机制**：

- ARM 的 big.LITTLE（2011）→ DynamIQ：同簇内共享 L2，跨簇通过互连。
- Intel Alder Lake（2021）：Golden Cove（P）+ Gracemont（E）。**Intel Thread Director** 用每个核的硬件反馈（HFI，通过 MSR/内存表）告诉 OS「这个线程适合哪类核」；Linux 侧通过 **ITMT / Intel hybrid CPU 调度**（HFI/Thread Director 反馈）消费，而 **EAS（Energy Aware Scheduling）是 ARM 的能效调度**。
- ARM 服务器侧用 EAS 做能效感知放置（big.LITTLE / DynamIQ）。

**边界/代价**：跨核迁移会带来**缓存冷启动**；把延迟敏感线程放在 P 核并 `taskset` 固定，比「让调度器自由发挥」稳定得多。反过来，后台批处理放 E 核反而能提高整体吞吐——**同构假设下写的线程池参数，在混合架构上往往不再最优**。

---

## 5. 缓存一致性：MESI 与它的邻居

### 5.1 为什么需要一致性协议

**结论**：每个核都有私有 L1/L2，同一地址会在多个核里各有一份副本。必须有一个协议保证两件事：**① 对同一地址的写，最终对所有核可见；② 任何时刻，同一地址最多只有一个核处于「可随意写」的状态**。

注意这两个保证**只管单个地址**。多个地址之间的顺序，协议不管——这是第 6 节的全部内容。

### 5.2 MESI 的四个状态与不变式

| 状态 | 本核副本 | 是否唯一持有 | 内存中的值是否最新 | 能否直接读 | 能否直接写 |
| --- | --- | --- | --- | --- | --- |
| **M**（Modified） | 有效、**脏** | 是 | 否（内存已过期） | 是 | 是（本地写） |
| **E**（Exclusive） | 有效、干净 | 是 | 是 | 是 | 是（**静默升级**为 M，无总线事务） |
| **S**（Shared） | 有效、干净 | 否（可能多份） | 是 | 是 | 否（先发升级事务） |
| **I**（Invalid） | 无效 | — | — | 否（miss） | 否（miss） |

**不变式**：M 与 E 都是「唯一持有者」；S 可以有任意多份；**任何时刻同一地址最多一个 M**。E 状态的存在意义就是**省掉一次总线事务**——独占读之后第一次写不用广播，直接变 M。

### 5.3 状态转换

```mermaid
stateDiagram-v2
    [*] --> I
    I --> E: PrRd 本地 miss 且无他核副本
    I --> S: PrRd 本地 miss 但他核有副本
    I --> M: PrWr 本地 miss 发 BusRdX
    E --> M: PrWr 本地命中 静默升级
    E --> S: 他核 BusRd 本核提供数据
    M --> S: 他核 BusRd 写回并降级
    M --> I: 他核 BusRdX 写回并失效
    S --> M: PrWr 发 BusUpgr 等全部失效确认
    S --> I: 他核 BusRdX
    M --> M: PrWr 本地命中
```

**转换表（按事件）**：

| 事件 | 当前状态 | 动作 | 总线事务 |
| --- | --- | --- | --- |
| 本地读 | I | 向互连请求；若无他核副本则进 E，否则进 S | BusRd |
| 本地读 | S / E / M | 直接命中 | 无 |
| 本地写 | I | 请求独占所有权 | **BusRdX（RFO）** |
| 本地写 | E | 静默升级 | **无** |
| 本地写 | S | 广播「我要独占」，等他核 ack | BusUpgr |
| 本地写 | M | 直接写 | 无 |
| 他核 BusRd 命中本核 M | M | **写回**数据，降级 S | Flush |
| 他核 BusRdX 命中本核 M/E/S | M/E/S | 写回（若是 M）并置 I | Flush / FlushOpt |
| 逐出脏行 | M | 写回内存 | Writeback |

**一个完整时序**（核 A、B 交替访问 X）：

| 步骤 | 核 A | 核 B | 结果 |
| --- | --- | --- | --- |
| 1 | 读 X | — | A: E |
| 2 | — | 读 X | A: S，B: S（数据由 A 或内存提供） |
| 3 | 写 X | — | A 发 BusUpgr → A: M，B: I |
| 4 | — | 读 X | B 发 BusRd → A 写回并降 S，B: S |

第 3 步是关键：**从 S 写必须广播**，因为可能有别的核也持有副本；第 4 步是「M 被别人读」必须**写回**。这两处就是「缓存行在核间来回搬」的成本来源。

### 5.4 总线嗅探 vs 目录协议

| 维度 | 总线嗅探（snooping） | 目录（directory） |
| --- | --- | --- |
| 状态记录在哪 | 每个 cache 自己判断 | 集中/分布的目录记录「谁持有这一行」 |
| 通信方式 | 广播给所有核 | 只通知相关核（点对点） |
| 可扩展性 | O(N) 广播，核一多就饱和 | O(N) 存储，带宽友好 |
| 延迟 | 小规模下最低（广播即达） | 需查目录，多一跳 |
| 典型实现 | 早期 FSB 时代的 SMP | 大规模 CC-NUMA、现代多 die 封装 |

**机制（现代实现）**：真实的服务器 CPU 是**混合式**——末级缓存（LLC）里放一个 **snoop filter / 目录**，记录每一行可能被哪些核持有。这样核间请求先在 LLC 过滤一次，不必真的广播到所有核。Intel 在环形/网格互连上用 snoop filter，AMD 在 Infinity Fabric 上用 probe filter（其 L3 切片本身充当目录）。

### 5.5 MESIF、MOESI 与包含性

| 变体 | 相比 MESI 多什么 | 谁在用 | 解决的问题 |
| --- | --- | --- | --- |
| **MESIF** | **F（Forward）**：S 态的多个副本中只有一份负责应答共享请求 | Intel 的 LLC | 避免多个 S 副本同时回数据造成互连拥塞 |
| **MOESI** | **O（Owned）**：脏数据可以被共享，不必先写回内存 | AMD | 减少「M 被别人读」时的写回流量 |

**包含性（inclusion）**：LLC 是**包含式**时，L1/L2 里的行一定也在 LLC 里，LLC 就能直接当目录用（省一份 tag 存储）；代价是**踢掉 LLC 的一行会连带踢掉下级副本**（back-invalidation），且 LLC 有效容量被下级「占用」。Intel 客户端 LLC 长期是包含式，但 **Skylake-X 及后续服务器 LLC 为 non-inclusive**；AMD Zen 的 L3 是**非包含的受害者缓存，第三方常归类为 NINE**。这是两家在「目录开销 vs 有效容量」上的不同取舍，详见 [存储层次与 CPU 缓存](storage-hierarchy-and-cache.md) 3.5。

### 5.6 store buffer 与 invalidate queue：一致性 ≠ 顺序

**结论**：MESI 保证的是「**单个地址**的写最终一致」，但硬件为了不让核干等，在缓存前加了两个异步队列，导致**写对其他核可见的时刻**与程序顺序脱钩。**这就是「有缓存一致性协议，为什么还会出现可见性问题」的标准答案。**

| 结构 | 作用 | 引入的问题 | 对应的重排 |
| --- | --- | --- | --- |
| **store buffer** | 写先落本核缓冲，立即返回，异步刷入缓存 | 别的核**晚于程序顺序**看到这次写；本核后续**不同地址**的 load 可在 store 全局可见前完成（StoreLoad），同地址 load 则通过 store-to-load forwarding 读到本核缓冲中的值 | **StoreLoad** |
| **invalidate queue** | 收到失效消息先入队并立即 ack，稍后才真正失效本地副本 | 本核可能**继续读到已失效的旧值** | **LoadLoad / LoadStore** |

```mermaid
sequenceDiagram
    participant C0 as 核 0
    participant SB0 as 核 0 store buffer
    participant BUS as 一致性互连
    participant C1 as 核 1
    C0->>SB0: ① X = 1（写入缓冲，指令立即完成）
    C0->>C0: ② r1 = Y（直接读，不等 ① 可见）
    C1->>BUS: ③ Y = 1
    C1->>C1: ④ r2 = X 读到 0（核 0 的写还在缓冲里）
    Note over C0,C1: 结果 r1 == 0 且 r2 == 0，程序顺序被打乱
```

**边界/代价**：store buffer 的深度只有几十项、存活时间只有几纳秒，所以这个窗口**极窄**——这也是「并发 bug 本地复现不出来」的物理原因之一。但它确实存在，而且可复现（6.7）。

### 5.7 伪共享一句话

**结论**：两个线程写**同一缓存行内**的不同变量，在 MESI 层面表现为该行在两个核之间反复失效转移（cache line ping-pong）——**不是正确性问题，是性能问题**，但能慢一个数量级。

```c
struct { long a; long b; } counters;                           /* 同一行：伪共享 */
struct { long a; char pad[64 - sizeof(long)]; long b; } split;  /* 分属两行 */
```

修复用 `alignas(64)` / 填充（JDK 的 `@Contended`、`LongAdder` 的 Cell 数组），定位用 `perf c2c record` + `perf c2c report`（依赖 Intel HITM 事件）。缓存行几何、替换策略、写策略与完整的缓存友好编程见 [存储层次与 CPU 缓存](storage-hierarchy-and-cache.md)。

---

## 6. 内存序：TSO、弱序与屏障

### 6.1 四种重排

内存一致性模型讨论的无非是这四种「两个访存之间的顺序能不能换」：

| 重排 | 含义 | x86-64（TSO） | ARMv8-A |
| --- | --- | --- | --- |
| **LoadLoad** | 后面的 load 越过前面的 load | 禁止 | 允许 |
| **LoadStore** | 后面的 store 越过前面的 load | 禁止 | 允许 |
| **StoreStore** | 后面的 store 越过前面的 store | 禁止 | 允许 |
| **StoreLoad** | 后面的 load 越过前面的 store | **允许** | 允许 |

**记忆法**：x86 只有一个口子——**StoreLoad**（store buffer 造成）；ARM 四个口子全开。

### 6.2 x86 的 TSO

**结论**：x86 的存储模型是 **TSO（Total Store Order）**。它的抽象是「每个核有一个 FIFO 的 store buffer，写按程序顺序离开缓冲」；在这个抽象下，**唯一允许的重排是 StoreLoad**。

Intel SDM 的条款（Vol 3A **Memory Ordering** 章节：2025-10 rev 089 为 §10.2；2024 版为 §9.2；更早版本为 §8.2，条款编号对应 §10.2.3.x / §9.2.3.x / §8.2.2.x）：

| 条款 | 原文要点 | 对应结论 |
| --- | --- | --- |
| Neither Loads Nor Stores Are Reordered with Like Operations | 同类操作之间保序 | LoadLoad、StoreStore 禁止 |
| **Stores Are Not Reordered With Earlier Loads** | 写不会跑到更早的读前面 | LoadStore 禁止 |
| **Loads May Be Reordered with Earlier Stores to Different Locations** | 读可以越过更早的、**不同地址**的写 | **StoreLoad 允许** |
| Intra-Processor Forwarding Is Allowed | 本核的 load 可以看到自己 store buffer 里尚未全局可见的写 | 解释「本核视角顺序、别核视角乱序」 |
| Stores Are Seen in a Consistent Order by Other Processors | 所有核看到写的顺序一致 | 排除 StoreStore 层面的可见性反转 |

**边界/代价**：**x86 并不是纯 TSO**，有几处明确放宽——非临时存储（`MOVNTI` / `MOVNTDQ`）、字符串操作（`REP MOVS`）、`CLFLUSH` / `CLFLUSHOPT`、以及 WC（write-combining）内存类型。所以「x86 上一定不会重排」是错的；正确说法是「**普通可缓存内存上只允许 StoreLoad**」。

**实践**：这也是为什么 x86 上 `volatile` 读几乎免费（普通 `mov` 就够）；Java `volatile` 写在 x86 上需要 StoreLoad 屏障（`lock` 前缀指令或 `mfence`）——硬件已经把另外三种序白送了。注意 **C/C++ 的 `volatile` 只防编译器优化，不生成硬件屏障**（见 6.9）。

### 6.3 ARM / POWER 的弱内存序

**结论**：ARMv8-A 允许四种重排**都可能发生**；它只承诺两件事：**① 同一地址的访问有单一顺序（coherence）；② 有数据依赖的访问保序（dependency ordering）**。

**边界**：ARMv8 属于 **other-multi-copy atomic**——**一个写一旦被写核之外的某个核看到，就同时对所有其他核可见；只有写核自己可以更早看到自己的写**（store buffer）。POWER 更弱，连这一点都不保证（不同核可能在不同时刻看到同一个写）。所以「同样是弱序，ARM 和 POWER 的坑深浅不同」——把 POWER 上的经验直接套到 ARM 上会过度保守，反之则不够。

### 6.4 屏障指令对照

| 语义 | x86-64 | ARMv8-A |
| --- | --- | --- |
| LoadLoad | **隐式**（TSO 保序） | `DMB LD`；或直接用 `LDAR` |
| LoadStore | **隐式** | `DMB`（默认全类型） |
| StoreStore | **隐式** | `DMB ST`；或直接用 `STLR` |
| **StoreLoad（全屏障）** | `MFENCE`，或任意 `LOCK` 前缀指令 | `DMB ISH`（inner shareable 全类型） |
| 只排序 store | `SFENCE`（含非临时写） | `DMB ST` |
| 只排序 load | `LFENCE` | `DMB LD` |
| 等待屏障**真正完成**（不只是排序） | `MFENCE` 隐含 | `DSB`（Data Synchronization Barrier） |
| 同步**指令流**（改代码/系统寄存器后） | 序列化指令（如 `CPUID`、远跳转） | **`ISB`** |
| acquire load | 普通 `mov`（TSO 下免费） | **`LDAR`**（load-acquire） |
| release store | 普通 `mov`（TSO 下免费） | **`STLR`**（store-release） |

**关键点一**：x86 只有 **StoreLoad** 需要真实指令，其余三种屏障在 x86 上是编译器层面的 no-op。所以「x86 上写屏障代码」几乎总是等价于「写一条 `mfence` 或 `lock` 指令」。

**关键点二**：ARM 的 acquire/release 是**指令内建语义**（`LDAR` / `STLR` 自带单向屏障），比「普通访存 + 一条独立 `DMB`」更省——一条指令同时完成访存与排序。这是 ARMv8 相对 ARMv7 的重要改进。

**关键点三**：`DSB` 与 `DMB` 的区别常被混淆——`DMB` 只保证「**排序**」（后面的访存不会在屏障前完成），`DSB` 还要**等前面所有访存真正完成**（到达一致性点）。改页表、改 DMA 描述符、改自修改代码时，必须用 `DSB` + `ISB`，`DMB` 不够。

**关于 `LFENCE`**：它在 Intel 上除了排序 load，还被用作**推测执行栅栏**（因此成为 Spectre v1 的一类缓解手段），但这个「副作用」在不同厂商间实现不一致，AMD 早期的 `LFENCE` 语义更弱。**可移植代码不应依赖 `LFENCE` 的推测屏障语义**，该用 `array_index_nospec()` 这类具名原语。

**x86 上 StoreLoad 到底多贵**：uops.info 实测 `MFENCE` 吞吐约 **33 cycle（Skylake）→ 36（Ice Lake）→ 38（Alder Lake-P）**，Gracemont 小核则是 15。这就是 HotSpot 在 x86 上用 `lock addl $0,0(%rsp)` 而不是 `mfence` 的原因——同为 StoreLoad 屏障，`lock` 前缀指令在某些代上更便宜（源码注释原话："always use locked addl since mfence is sometimes expensive"，见 [Java 内存模型与 volatile](../backend/java/concurrency/jmm-and-volatile.md) 5.3）。

### 6.5 原子指令：`LOCK` 前缀与 LL/SC

| 维度 | x86（`LOCK` 前缀 + RMW） | ARM（LL/SC 与 LSE） |
| --- | --- | --- |
| 基本形态 | `lock add` / `lock cmpxchg` / `lock xadd`；`XCHG` 隐含 lock | `LDXR`/`STXR` 循环（LL/SC）；ARMv8.1+ 的 `LDADD`/`SWP`/`CAS`（LSE） |
| 语义 | **原子 + 全屏障**（等价于 `mfence` 的效果） | LL/SC 只保证原子；排序要配 `DMB`，或用 `LDAXR`/`STLXR` |
| 失败模式 | 无「伪失败」，但缓存行竞争时延迟暴涨 | **可能伪失败**（spurious fail），必须在循环里重试 |
| ABA 问题 | **存在**（CAS 的固有问题） | LL/SC **天然免疫**（监视的是「这次访问是否被打断」，不是值） |
| 代价来源 | 独占缓存行（获取独占所有权），行在核间转移 | 监视器/独占标记；跨核争抢时同样要转移缓存行 |

**实践**：x86 上一次**未竞争**的 `lock cmpxchg` 大约在 20 cycle 量级；但**竞争**时，每次失败都要等缓存行从别的核搬过来，延迟会从几十 cycle 涨到数百 ns。这就是「高并发计数器为什么要用 `LongAdder` 而不是 `AtomicLong`」的硬件原因——分散热点，减少缓存行争抢。

### 6.6 C11/C++11 `memory_order` 到硬件的映射

| C11 / C++11 | x86-64 典型实现 | AArch64 典型实现 |
| --- | --- | --- |
| `relaxed` load / store | `mov` | `ldr` / `str` |
| `acquire` load | `mov`（TSO 免费） | `ldar`；或 `ldr` + `dmb ishld` |
| `release` store | `mov`（TSO 免费） | `stlr`；或 `dmb ish` + `str` |
| `acq_rel` RMW | `lock xadd` / `lock cmpxchg` | `ldaxr`/`stlxr` 循环，或 LSE 的 `ldaddal` / `casal` |
| `seq_cst` load | `mov` | `ldar` |
| `seq_cst` store | `xchg`，或 `mov` + `mfence` | **`stlr` + `dmb ish`** |
| `seq_cst` RMW | `lock ...` | `ldaxr`/`stlxr`，或 LSE 的 `...al` 变体 |
| `consume` | 被当作 `acquire` 处理 | 同左 |

**结论**：**同一份 `seq_cst` 代码在 x86 和 ARM 上生成的指令数不同**——x86 的 store 要多一条 `xchg`/`mfence`，ARM 的 store 要多一条 `dmb ish`。这就是「宽松一点的内存序在 ARM 上收益更大」的原因：`release`/`acquire` 在 ARM 上是单指令，而 `seq_cst` 要额外付一条屏障。

**边界**：`memory_order_consume` 在各编译器里基本都被提升为 `acquire`（依赖追踪对编译器太难），C++20 已明确不推荐使用。**不要指望 `consume` 带来额外性能**。

### 6.7 可复现实验：store buffer litmus test

**结论**：下面这段程序在 **x86-64 上也会**观察到 `r1 == 0 && r2 == 0`——这违反直觉，但正是 TSO 允许 StoreLoad 重排的直接证据。

```c
/* store-buffer.c — 复现 StoreLoad 重排
 * gcc -O2 -pthread store-buffer.c -o store-buffer
 */
#include <pthread.h>
#include <stdatomic.h>
#include <stdio.h>

#define ROUNDS 200000

static _Atomic int x, y;      /* 故意用 relaxed：只看硬件重排，不看同步 */
static int r1, r2;
static pthread_barrier_t bar; /* 3 方：两个 worker + main */

static void *worker(void *arg) {
    long id = (long)arg;
    for (int i = 0; i < ROUNDS; i++) {
        pthread_barrier_wait(&bar);                 /* 等 main 清零完毕 */
        if (id == 0) {
            atomic_store_explicit(&x, 1, memory_order_relaxed);  /* ① */
            r1 = atomic_load_explicit(&y, memory_order_relaxed); /* ② 可越过 ① */
        } else {
            atomic_store_explicit(&y, 1, memory_order_relaxed);  /* ③ */
            r2 = atomic_load_explicit(&x, memory_order_relaxed); /* ④ 可越过 ③ */
        }
        pthread_barrier_wait(&bar);                 /* 本轮结束 */
    }
    return NULL;
}

int main(void) {
    pthread_t t[2];
    pthread_barrier_init(&bar, NULL, 3);
    pthread_create(&t[0], NULL, worker, (void *)0);
    pthread_create(&t[1], NULL, worker, (void *)1);

    long both_zero = 0;
    for (int i = 0; i < ROUNDS; i++) {
        x = 0; y = 0; r1 = -1; r2 = -1;
        pthread_barrier_wait(&bar);                 /* 放开两个 worker */
        pthread_barrier_wait(&bar);                 /* 等它们做完 */
        if (r1 == 0 && r2 == 0) both_zero++;
    }
    pthread_join(t[0], NULL); pthread_join(t[1], NULL);

    printf("r1==0 && r2==0 出现 %ld 次 / %d 轮\n", both_zero, ROUNDS);
    return both_zero > 0 ? 0 : 1;                   /* 0 = 成功复现重排 */
}
```

**预期**：在 x86-64 上输出类似 `出现 3 次 / 200000 轮`，退出码 0。**比例极低**（万分之一到百万分之一量级），因为 store buffer 只有几十项、窗口只有几个 cycle；跑一次没看到不代表不会发生，加大轮数或换 ARM 会显著提高概率。

**加上屏障后**（以下为在 `store-buffer.c` 基础上只改核 0 那一处的片段）：

```c
        atomic_store_explicit(&x, 1, memory_order_relaxed);
        atomic_thread_fence(memory_order_seq_cst);   /* ← 只加这一行 */
        r1 = atomic_load_explicit(&y, memory_order_relaxed);
```

结果恒为 **0 次**。生成的汇编：

```bash
gcc -O2 -S -masm=intel fence.c -o - | grep -A4 -E '^\s+mov\s+DWORD PTR x'
```

```asm
        mov     DWORD PTR x[rip], 1
        mfence                       ; ← 屏障就落在这里：排空 store buffer
        mov     eax, DWORD PTR y[rip]
```

同样的 release/acquire 写法（`release.c`：在 `store-buffer.c` 基础上把核 0 的两条 relaxed 访问换成 release store / acquire load）在 AArch64 上则是「一条指令搞定」：

```bash
aarch64-linux-gnu-gcc -O2 -S release.c -o - | grep -E 'stlr|ldar'
```

```asm
        stlr    w0, [x1]            ; release store：写完才放开后续
        ldar    w1, [x2]            ; acquire load：读到才放开后续
```

**这就是「x86 上一个 `mfence`、ARM 上一条 `stlr`」的具体样子。**

### 6.8 为什么 `release` / `acquire` 就够：无锁队列的想法

**结论**：无锁结构的核心不是「不用锁」，而是**用最小的序换正确性**。一个单生产者单消费者队列，只需要两处同步：

```c
/* 生产者 */
buf[tail] = item;                                  /* ① 先写数据 */
atomic_store_explicit(&tail, tail + 1, memory_order_release);  /* ② 再发布下标 */

/* 消费者 */
while (atomic_load_explicit(&tail, memory_order_acquire) == head) ;  /* ③ */
item = buf[head];                                  /* ④ 此时①一定已完成且可见 */
```

`release` 保证 ① 不会沉到 ② 之后，`acquire` 保证 ④ 不会浮到 ③ 之前。**配对成立时，① 与 ④ 之间就有了 happens-before**，不需要 `seq_cst` 那样的全局全序，成本更低。

**边界**：多生产者 / 多消费者、需要 ABA 防护、需要「多个变量一起原子更新」的场景，`acquire`/`release` 就不够了，要么上 CAS 循环，要么老实加锁。**内存序的选择要与不变式匹配，而不是「越强越安全」**——这点在 Java 侧对应 `VarHandle` 的四种访问模式（见 [Java 内存模型与 volatile](../backend/java/concurrency/jmm-and-volatile.md) 第 9 节）。

### 6.9 弱序平台上的经典 bug 清单

| 写法 | 为什么错 | 正确做法 |
| --- | --- | --- |
| 双检锁不加 `volatile` / 不加 release 语义 | 构造器写可能沉到引用赋值之后 | 用 release store 发布引用 |
| 自旋锁只用 `atomic_flag` 的 `test_and_set`，不加 acquire | 临界区内的读写会浮到加锁之前 | `test_and_set(acquire)` / `clear(release)` |
| 「先初始化结构体，再置 `ready = 1`」缺 release | `ready` 可能先于初始化可见 | `ready` 用 release store |
| 用 x86 上的 TSO 经验写「无锁」代码 | ARM 上 LoadLoad/StoreStore 也能重排 | 在 ARM 上跑一遍真实硬件 |
| 用 `volatile` 当同步原语（C/C++） | `volatile` 只防止编译器优化掉访问，**不产生任何屏障** | `atomic_*` + 显式 `memory_order` |
| 依赖「控制依赖」保序（`if (p) x = *q;`） | CPU 可以预测分支提前读 `*q` | 需要真实**地址依赖**，或显式 `acquire` 屏障 |
| 以为 `barrier()`（编译器屏障）就够了 | 它只挡编译器，挡不住 CPU | 编译器屏障 + 硬件屏障（`atomic_thread_fence`） |

最后一条值得展开：Linux 内核文档 `Documentation/memory-barriers.txt` 对**控制依赖**有明确警告——`q = READ_ONCE(a); if (q) p = READ_ONCE(b);` 这种写法**不构成** load-load 的顺序保证，因为 CPU 可以「短路预测」，必须换成地址依赖或加读屏障。这段文档由 Paul McKenney、Will Deacon 等人维护，是理解弱序语义最好的免费材料。

---

## 7. 性能与代价：IPC、主频墙与 perf

### 7.1 三堵墙

**结论**：单核性能的提升在 2005 年前后撞上三堵墙，这直接催生了多核、异构与专用加速器。

| 墙 | 内容 | 后果 |
| --- | --- | --- |
| **主频墙** | Dennard scaling（1974）失效：晶体管变小，电压不能等比下降 | 频率停在 4~5 GHz 量级，靠 Turbo 短时冲高 |
| **功耗墙** | 动态功耗 `P ≈ α·C·V²·f`，频率与电压同时提高会让功耗平方级上升 | 不能全核满频，必须「按需点亮」 |
| **暗硅（dark silicon）** | 芯片面积上无法同时全速点亮的部分 | 异构（P/E 核）、专用单元（NPU/DSA/矩阵单元）、近阈值计算 |

**实践**：这三堵墙解释了为什么「买更快的 CPU」不再是选项，而「用更多核 / 用 SIMD / 用专用加速器」成了主流——也解释了为什么**软件要开始关心微架构**：硬件不再免费送性能了。

### 7.2 IPC 与 CPI

**结论**：`IPC = 完成指令数 / 周期数`，`CPI = 1 / IPC`（稳态）。**IPC 是结果，不是原因**——它告诉你流水线效率，不告诉你为什么。

| 代码形态 | 典型 IPC | 原因 |
| --- | --- | --- |
| 纯算术紧循环（无分支、全在寄存器） | 3~5 | 多端口并行、依赖链短 |
| 数组遍历 + 简单运算（L1 命中） | 2~3 | 访存与计算可重叠 |
| 链表 / 树遍历（指针追逐） | 0.3~0.8 | 串行依赖 + cache miss，无 ILP 可用 |
| 分支密集的解释器 dispatch | 1~2 | 间接跳转预测失败 |
| 大量 DRAM 随机访问 | < 0.5 | 每次 miss 都在等内存 |

### 7.3 缓存未命中的流水线影响

**结论**：缓存未命中**不一定**是瓶颈——乱序执行可以用其他指令把延迟藏起来（MLP，Memory-Level Parallelism）。真正致命的是「**miss 造成的停顿无法被掩盖**」。

**机制**：

- 一个核能同时在飞的 miss 数受 **MSHR（miss status holding register）/ fill buffer** 数量限制（Golden Cove 的 fill buffer 16 项）。
- 用排队论（Little 定律）看：`并行度 = 带宽 × 延迟`。想让 100 ns 的延迟不拖慢吞吐，就必须同时有足够多的独立 miss 在飞。
- **ROB 是总闸门**：miss 越多、ROB 越满，前端越早停。所以「miss rate 5%」在小 ROB 上是灾难，在大 ROB 上可能完全被掩盖。

**实践**：优化缓存的目标不是「降低 miss rate」，而是「降低**未被掩盖的** miss」。手段：数据布局（SoA vs AoS）、分块（tiling）、预取（`__builtin_prefetch` / 硬件预取器）、减少指针追逐；系统的缓存友好手法见 [存储层次与 CPU 缓存](storage-hierarchy-and-cache.md)。

### 7.4 用 `perf` 观察

**结论**：先分类、再下钻——这是 Intel 的 **Top-down Microarchitecture Analysis（TMA）** 方法（Intel Optimization Reference Manual 附录 B；工具是 `perf stat -M TopdownL1` 或 `toplev.py`）。它把每个流水线槽归入四类互斥且完备的桶：

| 桶 | 含义 | 典型原因 |
| --- | --- | --- |
| **Retiring** | 有效提交 | 正常 |
| **Bad Speculation** | 执行了又丢掉 | 分支预测失败、machine clear |
| **Frontend Bound** | 后端有能力，前端供不上 | i-cache miss、μop cache miss、译码带宽不足 |
| **Backend Bound** | 前端供上了，后端等资源 | 内存延迟/带宽、执行端口争用、依赖链太长 |

```bash
# ① 基础事件与 IPC
perf stat -e cycles,instructions,branches,branch-misses,cache-references,cache-misses ./app

# ② Top-down 一级分类（Intel Ice Lake 及更新核，需 perf 支持命名 metric）
perf stat -M TopdownL1 ./app

# ③ 前端/后端停顿（老核也有）
perf stat -e stalled-cycles-frontend,stalled-cycles-backend ./app

# ④ 采样定位到源码行
perf record -g -e cycles:pp ./app && perf report

# ⑤ 伪共享 / 缓存行争用
perf c2c record ./app && perf c2c report

# ⑥ 更细的 Top-down 下钻（pmu-tools）
toplev.py -l2 -- ./app
```

**一段典型输出的解读**：

```text
$ perf stat -M TopdownL1 ./app
       3,120,551,204      cycles
         980,332,118      instructions              #  0.31  insn per cycle
...
     tma_frontend_bound     12.4%   of  slots
     tma_bad_speculation     3.1%   of  slots
     tma_backend_bound      71.8%   of  slots
     tma_retiring           12.7%   of  slots
```

| 观察 | 推断 | 下一步 |
| --- | --- | --- |
| IPC 0.31 + backend bound 71.8% | 在等内存 | `perf mem record` 看是哪一级缓存、哪个数据结构 |
| `branch-misses / branches > 5%` | 分支预测是主要浪费 | 看 `perf annotate` 里的热点分支，考虑无分支化 / PGO |
| frontend bound 高 + i-cache miss 高 | 代码体积问题 | 减少内联、冷热分离、PGO 布局 |
| `Machine_Clears` 高 | 内存序冲突 / 4K aliasing | 检查伪共享与不对齐访问 |

**边界**：`perf stat -M TopdownL1` 依赖 Intel 的命名 metric，在较老的核或部分虚拟机上不可用；此时退回 `stalled-cycles-*` 或 `toplev.py`。**计数器本身也有开销**（多路复用、采样偏差），测出来的数不是「真值」，只用于横向比较。

### 7.5 微基准的陷阱

| 陷阱 | 表现 | 规避 |
| --- | --- | --- |
| 编译器把循环优化掉 | 测出「0 秒」 | 结果写 `volatile` 变量或加 `asm volatile("" ::: "memory")` |
| 频率抖动（Turbo / 降频） | 同样代码两次跑差 20% | 固定频率、多次取最小值、记录 `/proc/cpuinfo` 的 MHz |
| 线程迁移到别的核 | cache 冷启动、NUMA 远程 | `taskset -c N`、`numactl` |
| 缓存预热不充分 | 第一次跑特别慢 | 先跑 warmup 轮次 |
| 跨平台直接比较 | x86 的 TSO 让某些代码「看起来更快」 | 只在同平台内比较绝对值，跨平台只比趋势 |

---

## 8. 工程判断：什么时候该关心微架构

### 8.1 该关心的场景

| 场景 | 关心什么 | 典型手段 |
| --- | --- | --- |
| 低延迟交易 / 高频撮合 | 尾延迟（p99.9），而非平均值 | 绑核 + 隔离核（`isolcpus`、`nohz_full`）、大页、预分配、避免锁与 `mfence`、NUMA 本地化、关闭 SMT |
| 数据库 / 存储引擎 | cache miss、分支、原子竞争 | B+ 树节点按缓存行对齐、预取、SIMD 扫描、减少 `lock` 热点、`perf c2c` 查伪共享 |
| GC / 语言运行时 | 写屏障与读屏障的内存序 | 卡表（card table）的 store 要用 release、并发标记的 `acquire`/`release`、ZGC 的 load barrier |
| HPC / 推理 | SIMD 宽度、FMA、内存带宽 | `-march=native`、循环分块、检查是否降频、STREAM 测带宽 |
| 高吞吐队列 / 日志 | 无锁结构的正确性与伪共享 | `release`/`acquire`、缓存行填充、批量提交 |

### 8.2 什么时候不必

**结论**：**先测量，再优化**。下面这些情况下，微架构层面的努力几乎不可能被观测到：

- **瓶颈在 I/O**：一次网络 RTT 是几十微秒，一次磁盘 IO 是几十微秒到毫秒——比 cache miss 的 100 ns 大 2~4 个数量级。
- **瓶颈在算法或数据结构**：O(n²) 改成 O(n log n) 的收益远大于任何微架构调优。
- **瓶颈在 JIT / 解释器 / GC**：语言运行时的开销通常盖过指令级差异。
- **代码只跑一次**：启动路径上的微优化毫无意义。

### 8.3 可移植性与内存序陷阱

**三道防线**：

1. **优先用具名同步原语**：mutex、channel、`atomic` 的默认（`seq_cst`）语义。**不要手写无锁结构**，除非有压测与形式化验证。
2. **必须手写时，用 C11/C++11 的 `acquire`/`release`，并写清楚不变式**：哪个变量保护哪些数据、配对关系是什么。裸 `volatile` + 编译器屏障是 90% 的弱序 bug 来源。
3. **在真实 ARM 硬件上验证**：QEMU 的 TSO 模拟会**掩盖**重排问题；要用真实 ARM 机器，或用 `litmus7` / `herd7`（LKMM 工具链）做形式化检查。

### 8.4 决策表

| 你的问题 | 该看哪里 | 不该做什么 |
| --- | --- | --- |
| 「这段代码为什么慢」 | 7.4 的 Top-down → 下钻 | 一上来就改算法或加缓存 |
| 「多线程结果不对，但 x86 上好的」 | 6.9 清单 + 在 ARM 上复现 | 加 `printf` / `sleep` 掩盖 |
| 「要不要上无锁」 | 6.8：先算清楚不变式 | 为「看起来高级」而写 |
| 「要不要 SIMD」 | 4.2：先看是否计算密集、能否向量化 | 对分支密集的代码硬向量化 |
| 「要不要绑核」 | 4.4/4.5：延迟敏感 + NUMA 才值得 | 在单路小机器上瞎绑 |
| 「要不要关心大小核」 | 4.5：混合架构上必须关心 | 假设所有核同构 |

---

## 9. 高频追问集

1. **冯·诺依曼瓶颈是什么？现代 CPU 怎么缓解？**
   期望：指令与数据共享存储器和总线，取指与取数争带宽。缓解：L1I/L1D 分离（修正哈佛）、μop cache（已解码指令不再重复取）、硬件预取、多级缓存。

2. **CISC 和 RISC 的本质区别是什么？x86 为什么没被 RISC 淘汰？**
   期望：本质是「编码是否定长 + 访存是否只由 load/store 做 + 是否适合等长流水」，不是指令条数。x86 靠「前端解码成 μop + μop cache + 宏融合」把 CISC 的复杂度挡在解码阶段，后端其实跑的是 RISC 式的 μop；再加上代码密度带来的 i-cache 优势。

3. **什么是流水线的三类冒险？转发能解决全部数据冒险吗？**
   期望：结构、数据（RAW/WAR/WAW）、控制。转发解决大多数 RAW，但 **load-use 冒险**至少要空一拍（数据在 MEM 末才出来）；WAR/WAW 靠寄存器重命名消除，不是靠转发。

4. **寄存器重命名解决什么问题？为什么 x86 特别需要它？**
   期望：消除 WAW/WAR 假依赖，让乱序执行只受真依赖（RAW）约束。x86 只有 16 个架构寄存器，编译器复用寄存器的频率极高，假依赖密集，所以重命名对 x86 的收益尤其大。

5. **ROB 是干什么的？为什么必须「顺序提交」？**
   期望：乱序执行、顺序提交。顺序提交保证精确异常（异常只在指令成为最老指令时才报）、提供推测执行的回滚点、决定物理寄存器何时可回收。没有 ROB 就没有「看起来像顺序执行」的假象。

6. **分支预测器怎么工作？TAGE 比两级自适应强在哪？**
   期望：方向预测（2-bit 计数器 → 历史相关 → TAGE）+ 目标预测（BTB / ITTAGE）。TAGE 用几何级数长度的多张历史表 + 部分标记 + 最长匹配优先，能同时利用短历史（稳定模式）和长历史（长周期模式），且抗别名冲突。

7. **分支预测失败要付多少代价？**
   期望：最好情况 15~20 cycle（Golden Cove 17），要丢弃前端已取的指令并从正确目标重填；若目标不在 i-cache，可能上百 cycle。间接跳转（虚函数、switch）比条件分支更难预测。

8. **Spectre 和 Meltdown 的区别？**
   期望：Spectre 利用**推测执行**（v1 边界检查绕过、v2 分支目标注入），Meltdown 利用**乱序执行 + 延迟的权限检查**（fault 到提交才报）。共同点是「微架构状态不回滚」，破坏机密性而非功能正确性。

9. **MESI 四个状态分别是什么？E 状态存在的意义？**
   期望：M 脏且独占、E 干净且独占、S 干净可共享、I 无效。E 的意义是**省掉第一次写的总线事务**——独占读之后直接静默升级为 M，不用广播。

10. **为什么有了缓存一致性协议，还会有可见性问题？**
    期望：一致性协议只保证「单个地址最终一致」，不保证「多个地址的写顺序」。store buffer 让写延迟可见（StoreLoad 重排），invalidate queue 让失效延迟生效（LoadLoad/LoadStore 重排）。屏障就是用来排空这两个队列的。

11. **x86 的 TSO 允许哪种重排？为什么？**
    期望：只允许 StoreLoad。因为 store buffer 让「写」在本核先完成、对其他核后可见，后续的 load 不必等它。其余三种（LoadLoad/LoadStore/StoreStore）硬件天然保序。注意 x86 不是纯 TSO，非临时存储、字符串操作、CLFLUSH、WC 内存有额外放宽。

12. **`mfence`、`lfence`、`sfence` 各管什么？x86 上为什么只有 StoreLoad 贵？**
    期望：`mfence` 全屏障、`lfence` 排序 load、`sfence` 排序 store（含非临时写）。x86 只有 StoreLoad 需要真实指令，因为它是 TSO 唯一放开的口子；`mfence` 在 Skylake 上实测约 33 cycle（uops.info），要排空 store buffer，所以贵。

13. **ARM 上 `DMB` 和 `DSB` 有什么区别？**
    期望：`DMB` 只保证**排序**（后面的访存不会在它之前完成），`DSB` 还要**等前面所有访存真正完成**（到达一致性点）。改页表、改 DMA 描述符、自修改代码后要用 `DSB` + `ISB`。

14. **`LOCK CMPXCHG` 和 `LDXR/STXR` 有什么区别？**
    期望：x86 用「锁总线/锁缓存行 + 原子 RMW」，无伪失败但有 ABA；ARM 用 LL/SC（独占监视），可能伪失败要在循环里重试，但天然免疫 ABA。ARMv8.1 的 LSE 又补了单指令原子 RMW（`LDADD`/`CAS`/`SWP`），避免 LL/SC 循环。

15. **`memory_order_seq_cst` 在 x86 和 ARM 上分别生成什么？**
    期望：x86 上 store 要 `xchg` 或 `mov + mfence`，load 是普通 `mov`；ARM 上 store 是 `stlr + dmb ish`，load 是 `ldar`。`release`/`acquire` 在 ARM 上是单指令（`stlr`/`ldar`），所以弱序平台用弱内存序收益更大。

16. **怎么判断一个程序是前端瓶颈还是后端瓶颈？**
    期望：`perf stat -M TopdownL1` 看四类占比。Backend bound 高 → 内存或执行端口；Frontend bound 高 → i-cache/μop cache/译码带宽；Bad Speculation 高 → 分支预测或 machine clear。再逐级下钻（`toplev.py -l2`）。

17. **什么是伪共享？怎么发现和修复？**
    期望：多个线程写同一缓存行内的不同变量，导致缓存行在核间反复失效转移。发现用 `perf c2c`；修复用 `alignas(64)`、填充、把热点变量分散到不同缓存行（`LongAdder` 的 Cell 数组）。

18. **什么场景下不该做微架构优化？**
    期望：瓶颈在 I/O（微秒/毫秒级）、算法复杂度、JIT/GC 开销、或代码只跑一次。**先 profile 再优化**，否则是在猜。

---

## 10. 参考资料

**官方手册**

- Intel 64 and IA-32 Architectures Software Developer's Manual：https://www.intel.com/sdm —— Vol 1 第 2、3 章（基本执行环境）；Vol 3A **Memory Ordering** 章节（2025-10 rev 089 为 §10.2；2024 版为 §9.2；更早版本为 §8.2，条款为 §10.2.3.x / §9.2.3.x / §8.2.2.x，含各版 §*.2.3 的 litmus 示例）；Vol 3A **Memory Cache Control**（2025-10 rev 089 为第 13 章；2024 过渡版第 12 章；旧版第 11 章）
- Intel 64 and IA-32 Architectures Optimization Reference Manual（248966）：附录 B「Top-down Microarchitecture Analysis Method」
- AMD64 Architecture Programmer's Manual Volume 2: System Programming：https://www.amd.com/en/developer/resources/technical-documentation/amd64-architecture-programmers-manual-volumes-1-5.html —— 第 7 章「Multiple-Processor Management」的内存序部分
- Arm Architecture Reference Manual for A-profile（DDI 0487）：https://developer.arm.com/documentation/ddi0487/latest/
  - **B2「The AArch64 Application Level Memory Model」**（barrier 指令、`LDAR`/`STLR` 语义、C11/C++11 到 AArch64 的映射表）
- Armv8-A memory model 导引：https://developer.arm.com/documentation/100941/latest/

**Linux 内核**

- `Documentation/memory-barriers.txt`（渲染入口 `Documentation/core-api/wrappers/memory-barriers.rst`，https://docs.kernel.org/core-api/wrappers/memory-barriers.html）—— 七种屏障、控制依赖与地址依赖的区别、`READ_ONCE` 的必要性；本文核验时该页标注 7.4.0-rc5，屏障语义在 6.x/7.x 间无变化
- `tools/memory-model/`（LKMM）—— 用 `herd7` / `litmus7` 形式化验证 litmus test
- `arch/x86/include/asm/barrier.h` —— `mb()`→`mfence`、`rmb()`→`lfence`、`wmb()`→`sfence`；`__smp_mb()` 用 `lock; addl $0,-4(%rsp)`；`smp_rmb()`/`smp_wmb()` 退化为编译器屏障
- `arch/arm64/include/asm/barrier.h` —— `mb()`→`dsb(sy)`、`smp_mb()`→`dmb(ish)`、`smp_rmb()`→`dmb(ishld)`
- `include/asm-generic/barrier.h` —— `smp_store_release()` / `smp_load_acquire()` 的通用定义
- `include/linux/nospec.h` —— `array_index_nospec()`，Spectre v1 的标准缓解原语
- `arch/x86/kernel/cpu/bugs.c` —— `spectre_v2_select_mitigation()` 等缓解方案选择逻辑
- `arch/x86/mm/pti.c` —— KPTI（页表隔离）的建立与切换

**论文与工具**

- J. E. Smith, *A Study of Branch Prediction Strategies*, ISCA 1981 —— 2-bit 饱和计数器
- T.-Y. Yeh & Y. N. Patt, *Two-Level Adaptive Training Branch Prediction*, MICRO 1991
- S. McFarling, *Combining Branch Predictors*, WRL TN-36, 1993 —— gshare
- A. Seznec & P. Michaud, *A Case for (Partially) TAgged GEometric History Length Branch Prediction*, JILP Vol. 8, 2006 —— TAGE
- R. Tomasulo, *An Efficient Algorithm for Exploiting Multiple Arithmetic Units*, IBM J. R&D, 1967
- G. M. Amdahl, *Validity of the Single Processor Approach to Achieving Large Scale Computing Capabilities*, AFIPS 1967
- H. Esmaeilzadeh et al., *Dark Silicon and the End of Multicore Scaling*, ISCA 2011
- Spectre：https://spectreattack.com/spectre.pdf ；Meltdown：https://meltdownattack.com/meltdown.pdf
- uops.info（指令级实测延迟/吞吐/端口）：https://uops.info/
- Agner Fog 指令表与微架构手册：https://www.agner.org/optimize/
- `perf` 文档：https://perf.wiki.kernel.org/ ；pmu-tools（`toplev.py`）：https://github.com/andikleen/pmu-tools

**说明**：微架构参数（ROB 大小、译码宽度、BTB 项数等）来自厂商公布与 AnandTech、Chips and Cheese 等第三方分析，不同来源口径可能略有差异；Intel/AMD 对分支预测器内部结构不公开，「TAGE-like」是第三方根据实测行为给出的描述。

---

## 11. 附：一页速记

- **冯·诺依曼 = 存储程序**，瓶颈是取指与取数争带宽；现代 CPU 是「修正哈佛」：L1 分离、L2 以上统一。
- **一条指令五段**：IF → ID → EX → MEM → WB；真实核切 10~20 级，越深频率越高但预测失败越贵。
- **CISC/RISC 看三点**：定长编码、load-store 访存、等长流水；x86 前端把 CISC 拆成 μop，后端跑 RISC 式微操作，μop cache 让热点代码绕开译码。
- **三类冒险**：结构（复制资源）、数据（转发 + 重命名 + 停顿）、控制（预测）。**load-use 至少要空一拍**，延迟槽是 MIPS/SPARC 的历史包袱。
- **乱序执行四件套**：寄存器重命名（消假依赖）、ROB（顺序提交 + 精确异常 + 回滚）、调度器（Tomasulo）、内存消歧（load 抢跑，赌错就 machine clear）。
- **分支预测**：2-bit → 两级自适应 → gshare → TAGE；BTB 管目标、方向预测管跳不跳；Golden Cove 失败代价 17 cycle。
- **Spectre vs Meltdown**：前者靠推测执行，后者靠「乱序执行 + 延迟报错」；破坏机密性不破坏正确性；缓解是 KPTI / retpoline / `array_index_nospec`。
- **MESI**：M 脏独占、E 干净独占、S 干净共享、I 无效；E 的价值是「第一次写免总线事务」。Intel 加 F（MESIF），AMD 加 O（MOESI）。
- **一致性 ≠ 顺序**：MESI 只管单地址最终一致；store buffer 造成 **StoreLoad** 重排，invalidate queue 造成 **LoadLoad/LoadStore** 重排。
- **x86 TSO**：只允许 StoreLoad；LoadLoad/LoadStore/StoreStore 天然保序，所以屏障在 x86 上只有 `mfence`/`lock` 是真实指令（Skylake 实测约 33 cycle）。
- **ARM 弱序**：四种重排全开；`LDAR`/`STLR` 内建 acquire/release，`DMB` 只排序、`DSB` 等完成、`ISB` 同步指令流。
- **原子指令**：x86 `LOCK` 前缀 = 原子 + 全屏障；ARM LL/SC 会伪失败但免疫 ABA，ARMv8.1 LSE 补了单指令原子 RMW。
- **C11 映射**：`seq_cst` store 在 x86 是 `xchg`/`mov+mfence`，在 ARM 是 `stlr+dmb ish`；弱一档的 `release`/`acquire` 在 ARM 上是单指令，收益更大。
- **三堵墙**：主频墙、功耗墙、暗硅 → 多核 + 异构 + 专用加速器。
- **Top-down 四分类**：Retiring / Bad Speculation / Frontend Bound / Backend Bound；`perf stat -M TopdownL1` 先分类，再下钻。
- **工程判断**：先 profile；I/O 密集、算法瓶颈、只跑一次的场景不必碰微架构；手写无锁必须用 `acquire`/`release` 并在真实 ARM 上验证（QEMU 会掩盖问题）。

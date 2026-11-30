# 存储层次与 CPU 缓存：延迟数量级、缓存行与伪共享

> 一句话概括：CPU 访问一次寄存器约 0.3 ns、L1 约 1 ns、DRAM 约 100 ns、NVMe 随机读约 80 µs——四到五个数量级的鸿沟靠「层次 + 缓存行 + 局部性」填平；
> 本文把延迟数字、组相联映射、写回/写分配、TLB、伪共享串成一条从地址位到多核一致性的因果链，并给出可复现的实测与排查命令。

预计阅读时间：大约 75 分钟

所属主题：[计算机基础常见面试题总结](summary.md)

**版本基线**：架构口径以 **x86-64**（Intel SDM Vol.3A 第 13 章 “Memory Cache Control”，旧版为第 11 章、2024–2025 过渡版曾为第 12 章；AMD64 APM Vol.2）与 **ARMv8-A/ARMv9-A**（Arm ARM DDI 0487，`CTR_EL0`、`DC CVAC/CIVAC`）为准；系统口径以 **Linux 6.x/7.x** 为准（`Documentation/admin-guide/mm/transhuge.rst`、`hugetlbpage.rst`）；内存标准按 JEDEC DDR4（JESD79-4）/DDR5（JESD79-5）命名。文中所有容量、延迟、带宽**都是典型值/量级**，不是某一型号的规格书；实测数据来自本机 **Apple M3 / macOS 26.3**（arm64，8 核，16 GB，`hw.cachelinesize=128`、`hw.pagesize=16384`、P 核 L1D 128 KB、L2 16 MB），用 `clang -O2` 编译，只用于展示数量级——x86 服务器上绝对值不同，结论方向一致。本机没有 `perf`，第 5.7 节的 perf 命令与「预期指标」是 Linux 上的核对方法。

---

## 0. 阅读路线

| 读者 | 建议阅读 | 关注点 |
| --- | --- | --- |
| 初级 / 刚接触体系结构 | 1.1~1.3、3.1~3.2、4.1、9 的 Q1/Q2 | 延迟阶梯、缓存行长什么样、为什么数组比链表快 |
| 中级 / 日常写业务代码 | 全部，重点 3.3~3.6、4.2~4.5、5.1~5.5、8 | 写回与写分配、伪共享怎么修、循环分块怎么写 |
| 高级 / 准备面试 | 1.2、3.2、3.6、4.2、6.1、7.1、9 | 位划分推导、VIPT 约束、TLB reach、roofline |
| 资深 / 做性能与容量规划 | 2、6.2、7.2~7.4、8.4~8.5 | DRAM/NAND 特性、大页代价、NUMA 与容器限流 |

目录：

1. 存储层次全景：延迟、带宽、成本与局部性
2. 存储器技术：SRAM、DRAM、NAND 与持久内存
3. CPU 缓存组织：组相联、替换、写策略与 TLB
4. 缓存行与伪共享
5. 缓存友好编程
6. TLB 与大页
7. 性能模型：roofline、带宽与内存墙
8. 边界与误区
9. 高频追问集
10. 参考资料
11. 一页速记

---

## 1. 存储层次全景：延迟、带宽、成本与局部性

### 1.1 一张表看清「为什么需要缓存」

**结论**：存储介质的容量、延迟、带宽、成本四者不可兼得。快的太小太贵，大的太慢；层次结构就是用「小而快的在最前面、大而慢的在后面」把平均访问时间拉到接近最前面那一层，前提是**局部性成立**。

| 层级 | 典型容量 | 命中延迟 | 带宽（每核 / 整机） | 相对成本（每 GB，量级） | 谁管理 |
| --- | --- | --- | --- | --- | --- |
| 寄存器 | < 1 KB | 0.2~0.3 ns（1 cycle） | 由指令吞吐决定 | 极高 | 编译器 |
| L1 I/D | 32~128 KB | 4~5 cycle，约 1~1.5 ns | 32~128 B/cycle | 极高（SRAM） | 硬件 |
| L2（私有） | 0.25~2 MB | 11~20 cycle，约 4~7 ns | 32~64 B/cycle | 高 | 硬件 |
| L3 / SLC（共享） | 8~256 MB | 30~60 cycle，约 10~25 ns | 几十 GB/s 每核 | 中 | 硬件 |
| DRAM | 64 GB~1 TB | 70~120 ns（200~400 cycle） | 单核 10~40 GB/s，整机 50~400 GB/s | 1× | 硬件 + OS |
| 持久内存（历史） | 128~512 GB | 300~400 ns | 每模组 7~10 GB/s | 2~4× | OS（DAX） |
| NVMe SSD | 1~30 TB | 4K 随机 20~100 µs | 3~14 GB/s 顺序 | 0.1× | OS + FTL |
| SATA SSD | 0.5~8 TB | 4K 随机 100~200 µs | ~550 MB/s | 0.1× | OS + FTL |
| HDD | 1~20 TB | 寻道 4~10 ms | 150~250 MB/s 顺序 | 0.03× | OS + 磁盘控制器 |
| 网络（同机房） | — | RTT 0.05~0.5 ms | 10~100 Gbps | — | 协议栈 |
| 网络（跨洲） | — | RTT 100~250 ms | — | — | 光速 + 路由 |

**表注**：本表的容量区间含 Apple Silicon 等 SoC/ARM 大缓存平台（本机 P 核 L1D 128 KB、L2 16 MB），x86 的典型值见 [CPU 架构与内存一致性](cpu-architecture-and-memory-consistency.md)。

几个必须说清的点：

- **延迟是「命中」延迟**。未命中时真实代价是「本层查找 + 下一层延迟」，L1 miss 到 DRAM 是 100 ns 量级，不是 1 ns + 100 ns 的简单相加，还要加上 miss handling、MSHR 排队、预取干扰。
- **带宽和延迟是两件事**。顺序流能靠预取和宽总线跑满带宽，随机访问只考验延迟和并行度（MLP）。同一块 DRAM，顺序读可以到几十 GB/s，随机 4K 读可能只有几百 MB/s。
- **成本列是相对值**，以 DRAM 每 GB 价格为 1；SSD/HDD 的绝对价格波动极大，这里只表达「差一个数量级以上」。
- 表中容量是 2020s 中期的消费级/主流服务器区间；Apple M3 这类 SoC 的 L1/L2 明显更大（本机 P 核 L1D 128 KB、L2 16 MB），但延迟量级相同。

```mermaid
flowchart TB
    subgraph CPU["CPU 封装内（纳秒级）"]
        R["寄存器 ~1 KB · 0.3 ns"]
        L1["L1 I/D · 32–128 KB · ~1 ns"]
        L2["L2 私有 · 0.25–2 MB · 4–7 ns"]
        L3["L3 / SLC 共享 · 8–256 MB · 10–25 ns"]
        R --> L1 --> L2 --> L3
    end
    D["DRAM · 64 GB–1 TB · 70–120 ns"]
    P["持久内存（历史）· 128–512 GB · ~350 ns"]
    S["NVMe SSD · 1–30 TB · 20–100 µs"]
    H["HDD · 1–20 TB · 5–10 ms"]
    NET["网络 · 同机房 0.05–0.5 ms · 跨洲 100–250 ms"]
    L3 --> D
    D -.-> P
    D --> S --> H
    L3 -.-> NET
```

### 1.2 latency numbers every programmer should know：给量级，不给假精度

**结论**：这组数字最早来自 Jeff Dean 2009 年的演讲，2012 年由 Colin Scott 做成可交互版本并被广泛转载。**它从来不是测量报告**，而是「数量级直觉」；2020s 的正确用法是记住量级和变化方向，而不是背小数点。

| 操作 | 2009/2012 经典值 | 2020s 典型值 | 变化的原因 |
| --- | --- | --- | --- |
| L1 cache 引用 | 0.5 ns | ~1 ns（4~5 cycle） | 频率停在 3~5 GHz，周期数几乎没变 |
| 分支预测失败 | 5 ns | 5~15 ns | 流水线更深、乱序窗口更大 |
| L2 cache 引用 | 7 ns | 3~7 ns | 容量变大但周期数略降 |
| Mutex 加解锁（无竞争） | 25 ns | 20~40 ns | 原子指令 + 内存屏障 |
| 主存引用 | 100 ns | 70~120 ns | DDR4→DDR5 提升有限，延迟被协议与刷新吃掉 |
| 1 Gbps 网络发 1 KB | 10 µs | 10 µs（1GbE）/ 1 µs（10GbE） | 链路速率 |
| SSD 4K 随机读 | 150 µs | 20~100 µs（NVMe） | 协议栈、队列深度、NAND 并行 |
| 1 MB 顺序读内存 | 250 µs（≈4 GB/s） | 10~30 µs（40~100 GB/s） | 内存带宽提升一个数量级 |
| 同机房 RTT | 0.5 ms | 0.2~0.5 ms | 交换机与协议栈优化 |
| 1 MB 顺序读 SSD | 1 ms | 70~300 µs | NVMe 带宽 |
| 磁盘寻道 | 10 ms | 4~10 ms | 机械结构没变 |
| CA→荷兰→CA | 150 ms | 130~200 ms | 光速是硬下限，无法优化 |

**把 1 个 CPU 周期换算成 1 秒**（按 3 GHz），这组数字会立刻变得可感：

| 操作 | 真实延迟 | 人情感知（1 cycle = 1 s） |
| --- | --- | --- |
| L1 命中 | 4 cycle | 4 秒 |
| L2 命中 | 14 cycle | 14 秒 |
| L3 命中 | 40 cycle | 40 秒 |
| DRAM | 100 ns ≈ 300 cycle | 5 分钟 |
| NVMe 4K 随机读 | 80 µs ≈ 24 万 cycle | 2.8 天 |
| 同机房 RTT | 0.5 ms ≈ 150 万 cycle | 17 天 |
| HDD 寻道 | 8 ms ≈ 2400 万 cycle | 9 个月 |
| 跨洲 RTT | 150 ms ≈ 4.5 亿 cycle | 14 年 |

这张表解释了很多工程决策：为什么数据库要把热页留在 buffer pool（避免「5 分钟」）、为什么 RPC 要批量化（把多次「17 天」合并）、为什么日志要顺序写（把「9 个月」换成顺序带宽）。

**边界/代价**：这些数字随微架构、频率、负载、NUMA 位置变化 2~3 倍；「2020s 校准」也不存在唯一权威版本，不同作者给出的 SSD、网络数字差异很大。面试时正确说法是「L1 个位数纳秒、DRAM 百纳秒、SSD 几十微秒、跨洲百毫秒」，而不是「DDR5 是 87.3 ns」。

### 1.3 局部性原理：缓存能成立的全部前提

**结论**：缓存命中率不是算法保证的，而是程序访问模式「恰好」满足两条局部性：

- **时间局部性**：刚访问过的数据很可能再次访问（循环变量、热配置、栈上变量）。
- **空间局部性**：访问了地址 x，很可能访问 x+1、x+2（数组遍历、顺序扫描、指令流）。

**机制**：缓存以「行」为单位装载（x86 典型 64 B），所以只要用到一个字节，整行 64 B 都被搬进 L1；预取器进一步按 stride 提前取后续行。一次 DRAM 访问的固定成本（几十纳秒）被 64 B 甚至 128 B 的有效载荷摊薄，这是顺序访问快的根本原因。

**边界/代价**：

- 局部性不成立时，缓存不但不帮忙，还会**污染**：把有用数据挤出去，浪费带宽。典型反例是「大数组按列遍历」「哈希表随机探测」「指针追逐」。
- 局部性是**工作集**概念：working set ≤ 某层容量才有高命中率。4 MB 的 L3 上跑 64 MB 的随机访问，命中率接近 0。
- 顺序访问也不是无条件快，见 8.2（流式访问、DRAM 行冲突、非临时存储）。

**实践/追问**：拿到一个慢接口，先问「它的工作集多大、访问是顺序还是随机、每字节摊到几次 cache miss」，再谈优化。用 `perf stat` 看 `cache-misses` 占比、`LLC-load-misses` 的 MPKI（每千条指令 miss 数）是最快的入口。

---

## 2. 存储器技术：SRAM、DRAM、NAND 与持久内存

### 2.1 SRAM vs DRAM：为什么 L1 不用 DRAM

**结论**：SRAM 用 6 个晶体管存 1 bit，不需要刷新、访问快，但面积大、贵，只适合做缓存和寄存器堆；DRAM 用 1 个晶体管 + 1 个电容存 1 bit，密度高、便宜，但读出是破坏性的、必须刷新、访问要经过「行激活」。

| 维度 | SRAM | DRAM |
| --- | --- | --- |
| 单元结构 | 6T（4T 也可，少见） | 1T1C（一个晶体管 + 一个电容） |
| 读出 | 非破坏性，差分放大 | **破坏性**：读出后必须回写（restore） |
| 刷新 | 不需要 | 需要，典型每 64 ms 把所有行刷一遍 |
| 访问粒度 | 行（cache line） | 行激活（row activate）+ 列选（CAS），整行进 row buffer |
| 延迟 | 亚纳秒~几纳秒 | 行命中 ~15 ns，行未命中 ~40~50 ns（tRCD + tCAS + tRP） |
| 密度 | 低（~100 F²/bit 量级） | 高（~6~10 F²/bit 量级） |
| 成本 | 极高 | 中 |
| 用途 | 寄存器、L1/L2/L3、TLB | 主存、显存、部分 NIC 缓冲 |

**机制（DRAM 一次访问发生了什么）**：

1. 内存控制器把物理地址拆成 `channel / rank / bank group / bank / row / column`。
2. 若目标 row 不在该 bank 的 **row buffer** 中，先 `ACTIVATE` 把整行（1~2 KB）读进 row buffer，等待 `tRCD`（约 13~18 ns）。
3. 再从 row buffer 选列，等待 `tCAS/CL`（DDR5-5600 CL46 ≈ 16 ns）。
4. 若是写，还要等 `tWR` 回写；换行前要 `PRECHARGE`，等待 `tRP`。

所以「随机访问」慢的本质是**行未命中（row miss）**：每次都要 ACTIVATE + PRECHARGE。连续访问同一行则只付一次行激活成本，后续列访问很快——这就是 DRAM 版的「空间局部性」。

### 2.2 SDRAM → DDR4 → DDR5：带宽怎么算

**结论**：SDRAM 相对早期异步 DRAM 的关键变化是「与系统时钟同步、按 burst 连续传输」；此后的 DDR 在时钟上下沿都传数据（Double Data Rate），命名（DDR5-5600）指的是**传输速率 MT/s**，不是时钟频率。带宽 = 速率 × 每通道位宽 / 8。DDR5 把每个 DIMM 拆成两个 32-bit 子通道，所以「一条内存」在控制器眼里是两条通道。

| 特性 | DDR4 | DDR5 |
| --- | --- | --- |
| 数据速率（主流） | 2133~3200 MT/s | 4800~6400+ MT/s |
| 通道结构 | 每通道 64-bit | 每 DIMM 两个 32-bit 子通道 |
| Burst length | BL8（突发 8 拍） | BL16 |
| Bank group | 4 组（x8 器件） | 8 组 |
| 片上 ECC | 无 | 有（on-die ECC） |
| 单条 64-bit 带宽 @ 主流速率 | 3200 × 8 B ≈ 25.6 GB/s | 5600 × 8 B ≈ 44.8 GB/s |

**带宽计算示例（可直接背公式）**：

```
双通道 DDR5-5600 = 5600 MT/s × 8 B/通道 × 2 通道 = 89.6 GB/s
双通道 DDR4-3200 = 3200 MT/s × 8 B/通道 × 2 通道 = 51.2 GB/s
八通道 DDR5-5600 服务器 = 5600 × 8 × 8 = 358.4 GB/s（理论峰值）
```

**边界/代价**：以上是理论峰值。真实 STREAM 类负载通常只能到 60~80%，因为刷新、行冲突、读写切换、NUMA 分区都会吃掉带宽。本机（Apple M3，单线程，3 个 128 MB 数组做 `a[i]=b[i]+2c[i]`）实测 **38~41 GB/s**，约为厂商标称 100 GB/s 的 40%——单核很难打满整机内存带宽，这是常态而不是异常。

### 2.3 NAND flash：页、块与 FTL

**结论**：NAND 的读单位是**页**（4~16 KB），写单位也是页，但**擦除单位是块**（典型 128~512 页，几 MB）。「不能原地覆盖、只能整块擦」是 SSD 一切复杂度的源头：FTL 做地址映射、垃圾回收（GC）和磨损均衡。

| 类型 | bit/cell | P/E 次数（量级） | 读延迟（量级） | 典型用途 |
| --- | --- | --- | --- | --- |
| SLC | 1 | ~100k | ~25 µs | 缓存、企业级写密集 |
| MLC | 2 | ~3k | ~40 µs | 早期企业级（已边缘化） |
| TLC | 3 | ~1k | ~50~60 µs | 消费级主流 |
| QLC | 4 | ~100~300 | ~80~100 µs | 读多写少、大容量 |

**机制**：

- **读**：按页读，页内随机和顺序一个价；跨页随机读才体现延迟。
- **写**：按页编程（program），但目标页必须处于「已擦除」状态；改一个 4 KB 逻辑块，通常要写一个新页，再更新映射表——这就是**写放大（WA）**。
- **GC**：块内有效页搬走、整块擦除；空闲块不足时触发，造成延迟毛刺。
- **FTL**：维护 LBA→PBA 映射（页级或块级），负责坏块管理、磨损均衡、掉电保护。SSD 的「4K 随机写」远比「4K 随机读」贵，就是因为写要分配新页 + 可能触发 GC。

**边界/代价**：SSD 的随机读延迟是**设备级**的（含队列、控制器、NAND 并行），不是 NAND 芯片的裸延迟；队列深度（QD）越高，IOPS 越高但单次延迟越大。数据库的 redo log 顺序写、buffer pool 随机读，正好分别踩在 SSD 的两个甜点上。

### 2.4 持久内存 / 3D XPoint：一段有用的失败史

**结论**：3D XPoint（Intel 品牌名 Optane）想填补 DRAM 与 NAND 之间的空档：字节寻址、非易失、读延迟约 300~400 ns（比 DRAM 慢 3~4 倍，比 NAND 快两个数量级）。产品 2019 年以 Optane DC Persistent Memory 形式出货，2022 年 Intel 宣布停止 Optane 业务。

**为什么值得知道**：

- 它证明了「内存语义 + 持久化」在硬件上可行，催生了 `clwb`/`clflushopt`、`pmem` 驱动、DAX 文件系统、`libpmem` 这一整套软件栈。
- 它的失败也很典型：容量/价格打不过 DDR5 + 大容量 NAND，性能又不足以替代 DRAM，生态（编程模型、持久化语义）过于复杂。今天的接棒者是 **CXL**（内存扩展/池化），但 CXL 的延迟又回到了「远端 NUMA」量级（约 150~400 ns，平台/代际相关，约为本地 DRAM 的 1.5~2 倍）。
- 面试若被问「持久内存和 SSD 的区别」，答：**字节可寻址 + 可执行 load/store + 持久性**，不需要块 I/O 和文件系统；代价是写持久化需要 `clwb` + `sfence` 保证顺序。

---

## 3. CPU 缓存组织：组相联、替换、写策略与 TLB

### 3.1 多级缓存：私有与共享

| 处理器（典型代） | L1 I | L1 D | L2 | L3 / 末级 |
| --- | --- | --- | --- | --- |
| Intel Skylake 客户端 | 32 KB / 8 路 | 32 KB / 8 路 | 256 KB / 4 路，私有 | 2 MB/核，16 路，全核共享 |
| AMD Zen 4 | 32 KB / 8 路 | 32 KB / 8 路 | 1 MB / 8 路，私有 | 32 MB/CCD，16 路，8 核共享 |
| Arm Neoverse N1 | 64 KB / 4 路 | 64 KB / 4 路，4 cycle | 1 MB / 8 路，11 cycle | 集群 L3 最大 2 MB，28~33 cycle |
| Apple M3（本机实测） | 192 KB | 128 KB（P 核）/ 64 KB（E 核） | 16 MB（P 集群）/ 4 MB（E 集群） | 未公开，SLC 共享 |

（Neoverse N1 的 L1D 4 cycle、L2 11 cycle、集群 L3 28~33 cycle 来自 Arm 官方 Neoverse N1 平台白皮书；其余为各厂商公开的典型值，具体型号以 `CPUID` / `lscpu -C` / sysfs 为准。）

**结论**：L1/L2 私有保证单核低延迟，L3 共享负责核间复用与「最后一道过滤器」。共享层越大，命中率越高，但延迟也越高，而且会被其他核的流式访问污染（noisy neighbor）。

### 3.2 组相联映射：tag / index / offset 怎么切

**结论**：一个物理地址被切成三段——`offset` 选行内字节，`index` 选组（set），`tag` 存起来用于比对。**组数 = 容量 / (行大小 × 路数)**，所以「32 KB、8 路、64 B 行」= 64 组 = 6 位 index。

以 48 位虚拟地址、64 B 行、8 路、32 KB 为例：

| 字段 | 位数 | 位置 | 作用 |
| --- | --- | --- | --- |
| offset | 6 | addr[5:0] | 行内 64 字节 |
| index | 6 | addr[11:6] | 64 组中选一组 |
| tag | 36 | addr[47:12] | 与该组 8 个 tag 并行比较 |

```c
// layout.c：拆一个 48 位 VA（32 KiB、8 路、64 B 行 → 64 组）
#include <stdio.h>
int main(void) {
    unsigned long va = 0x00007f3a2c4d5e6fUL;
    unsigned off_bits = 6, idx_bits = 6;
    printf("offset = 0x%02lx\n", va & ((1UL << off_bits) - 1));
    printf("index  = 0x%02lx\n", (va >> off_bits) & ((1UL << idx_bits) - 1));
    printf("tag    = 0x%09lx (%lu 位)\n", va >> (off_bits + idx_bits), 48UL - off_bits - idx_bits);
    return 0;
}
// 实测输出：offset = 0x2f   index = 0x39   tag = 0x7f3a2c4d5 (36 位)
```

**三种映射的取舍**：

| 映射方式 | 查找方式 | 冲突 miss | 硬件成本 | 典型用途 |
| --- | --- | --- | --- | --- |
| 直接映射 | 每组 1 路，只比 1 个 tag | 高（两个热地址映射到同组就互相踢） | 最低 | 早期缓存、部分 TLB |
| 全相联 | 所有行并行比较（CAM） | 无 | 最高（面积、功耗、延迟） | 小容量 TLB、微小程序 cache |
| 组相联（N 路） | 组内 N 个 tag 并行比较 | 中（N 越大越少） | 中 | 现代 L1/L2/L3（4~16 路） |

**为什么 L1 常是 32 KB / 8 路 / 4 KB 页**：这是 **VIPT**（虚拟索引、物理标签）约束下的经典解。L1 为了在地址翻译完成前就开始查 cache，用虚拟地址的 index 位；但不同虚拟地址可能映射到同一物理页（别名/synonym），所以要求 **index 位必须完全落在页内偏移里**。4 KB 页 = 12 位 offset，32 KB/8 路 = 6 位 index，6 + 6 = 12，刚好不越界；如果是 64 KB/8 路（7 位 index），index 就跨出了页边界，需要页着色或改成 PIPT。这就是「L1 容量不是想加就加」的硬约束。

**边界/代价**：

- 组相联只缓解冲突，不消除：一个程序反复访问映射到同一组的 9 个热地址，8 路照样冲突。
- tag 比较是并行的，但路数越多，命中延迟、面积、功耗越高；L2/L3 可以用更多路，因为它们的延迟预算更宽。
- 现代 x86 的 L1 是 VIPT + 物理 tag，L2/L3 一般是 PIPT；具体实现属于微架构，不要当作架构保证。

### 3.3 替换策略：LRU 只是教科书答案

**结论**：真实硬件几乎不用精确 LRU（8 路就要维护 8! 种顺序，成本太高），而是用 **PLRU（伪 LRU，树状 1 bit/节点）**、**随机**、**RRIP/自适应** 等近似策略。对程序员而言，只需要知道两件事：循环扫描会击败 LRU，随机/近似策略有时反而更抗扫描。

| 策略 | 维护成本 | 近似程度 | 特点 |
| --- | --- | --- | --- |
| 精确 LRU | 每路时间戳或栈，O(ways) | 精确 | 实现贵，几乎只用于小相联度 |
| Tree-PLRU | 每组 ways-1 bit | 近似 | Intel L1/L2 常用；命中时翻转路径上的 bit |
| 随机 | 无状态 | 无 | 实现最简，平均 miss 率略差但抗扫描 |
| RRIP / 自适应 | 每行 2 bit 左右 | 介于两者 | 兼顾扫描抵抗与命中率，现代 LLC 常见 |

**边界/代价**：任何「按最近使用」的策略都有一个共同弱点——**顺序扫描一个大数组会把缓存全部冲掉**（经典的 LRU 最差情况）。所以流式处理大文件/大表时，要么用 non-temporal 指令绕过缓存，要么分块，让工作集回到 cache 容量内。反过来，随机替换策略在扫描场景下可能保住一部分热数据，但对真正的时间局部性不友好——没有免费午餐。

### 3.4 写策略：写回 + 写分配是默认答案

**结论**：现代 CPU 的普通可缓存内存（WB 类型）默认是 **write-back（写回）+ write-allocate（写分配）**：写命中只改 cache，标 dirty，驱逐时才写回内存；写未命中先把整行读进来（RFO，Read-For-Ownership），再改。二者组合让「连续写」只付一次内存读 + 一次内存写。

| 组合 | 写命中 | 写未命中 | 优点 | 缺点 / 适用 |
| --- | --- | --- | --- | --- |
| 写回 + 写分配 | 只改 cache | 先读行（RFO）再改 | 减少内存流量，适合重复写 | 写不连续时多一次读；默认策略 |
| 写回 + 非写分配 | 只改 cache | 直接写内存（不读行） | 避免 RFO | 只写部分字节时会产生读-改-写，少见 |
| 写直达 + 写分配 | 同时写 cache 和内存 | 先读行再写 | 一致性简单 | 内存流量大；多用于设备/特殊映射 |
| 写直达 + 非写分配 | 只写内存 | 只写内存 | 实现最简 | 性能差；用于 uncached 映射 |

**机制（一次 store 的完整路径）**：

1. store 先进入 **store buffer**（不是直接进 cache），乱序执行可以继续。
2. 地址翻译（TLB）→ 查 L1。命中且状态可写 → 直接改，行变 dirty（M 态）。
3. 未命中 → 发 RFO 把整行读到 L1（若其他核有副本，还要作废它们）。
4. 行被驱逐时，若 dirty，写回下一级/内存。

这也解释了两个常被问的现象：**「写一个字节为什么要读 64 字节」**（写分配 + RFO）；**「两个线程写相邻变量为什么慢」**（同一行的所有权在核间来回转移，见第 4 节）。

**边界/代价**：

- RFO 让「只写不读」的大块初始化很吃亏：写 1 GB 数组会先读 1 GB。**Non-temporal store**（`movntdq`/`vmovntps`/`_mm256_stream_ps`）可以绕过 RFO、直接写 WC 缓冲，但要求写满整行、且之后不马上读，否则更慢。
- 写回意味着「内存里的值可能是旧的」，一致性由缓存一致性协议保证，不靠写直达。
- 页表、设备 MMIO 的 memory type 不同（UC/WC/WT），不要用普通 WB 的直觉去推断。

### 3.5 包含性与非包含性 LLC：容量账本与一致性成本

| 类型 | 定义 | 优点 | 代价 | 典型说法 |
| --- | --- | --- | --- | --- |
| Inclusive | LLC 包含所有核 L1/L2 的行 | 核间探测简单（查 LLC 即可）、可实现 back-invalidation | 浪费容量（L2 的行在 LLC 再存一份） | 早期 Intel 多核常见 |
| Exclusive | LLC 只存从 L2 驱逐的行（victim cache） | 有效容量 = L2 + LLC，命中率更高 | 探测需要目录/监听过滤 | 严格意义的独占 LLC 少见，多见于小型 victim cache |
| NINE（非包含非独占） | 不保证包含，也不保证独占 | 兼顾容量与探测成本 | 需要 snoop filter / 目录 | 现代服务器 LLC 常见；AMD Zen 的 L3 是非包含的受害者缓存，第三方常归为 NINE（也可视为 exclusive victim cache） |

**边界/代价**：包含性是**微架构选择，不是架构保证**，不同代、不同型号都可能变（Zen 的分类口径见 [CPU 架构与内存一致性](cpu-architecture-and-memory-consistency.md) 5.5 节「MESIF、MOESI 与包含性」）。写代码时不要依赖「L3 一定包含 L2」；做性能建模时把 LLC 当成「共享的、容量有限的最后一级过滤器」即可。包含性真正影响的是**多核共享数据的驱逐行为**：inclusive LLC 驱逐一行会顺带作废核内副本（back-invalidation），这既简化一致性，也可能让「刚放进 L1 的热数据」被 LLC 的流式流量挤掉。

### 3.6 多级缓存与 TLB：地址翻译也是一层缓存

**结论**：TLB 是页表的缓存，和 data cache 一样分层：L1 dTLB（几十项）→ L2 STLB（上千项）→ 页表遍历（4 级/5 级）。**TLB 命中决定「地址翻译要不要访问内存」，TLB miss 的代价可能比 data cache miss 还大**，因为一次 miss 要串行走 4 级页表。

| 层级（x86 典型） | 项数（4 KB 页） | 覆盖范围 | 2 MB 大页项数 | 覆盖范围 |
| --- | --- | --- | --- | --- |
| L1 dTLB | 64 | 64 × 4 KB = 256 KB | 32 | 32 × 2 MB = 64 MB |
| L2 STLB | 1536 | 1536 × 4 KB = 6 MB | 1536 | 1536 × 2 MB = 3 GB |
| 页表遍历 | 4 级（PML4→PDPT→PD→PT） | — | 3 级（到大页为止） | — |

（以上是 Skylake 一代的公开典型值，具体以 `CPUID` 和厂商优化手册为准；AMD Zen 的 STLB 通常更大。指令取指另有一条 L1 iTLB，项数与 dTLB 相近，二者通常共享 STLB。）

```mermaid
flowchart TD
    VA["虚拟地址 VA（48 位）"] --> SPLIT["VPN[47:12] + offset[11:0]"]
    SPLIT --> L1T{"L1 dTLB 命中？"}
    L1T -- 是 --> PA["物理地址 PA"]
    L1T -- 否 --> STLB{"L2 STLB 命中？"}
    STLB -- 是 --> PA
    STLB -- 否 --> WALK["页表遍历：PML4 → PDPT → PD → PT"]
    WALK --> PWC["页表项通常已在 cache / page-walk cache"]
    PWC --> FILL["填充 STLB / L1 dTLB"]
    FILL --> PA
    PA --> L1{"L1 数据 cache 命中？"}
    L1 -- 是 --> DONE["返回数据"]
    L1 -- 否 --> L2{"L2 命中？"}
    L2 -- 是 --> DONE
    L2 -- 否 --> L3{"L3 命中？"}
    L3 -- 是 --> DONE
    L3 -- 否 --> DRAM["DRAM"]
```

**机制细节**：

- x86-64 四级页表：48 位 VA 拆成 4 × 9 位页表索引 + 12 位页内偏移；五级页表（Ice Lake 起，LA57）扩展到 57 位 VA，物理地址最多 52 位。
- 每次页表遍历最多 4 次内存访问，但这 4 个页表项大概率已在 cache 里（页表也是数据），所以「TLB miss + 页表项热」可能只要 20~50 cycle；如果页表项也在内存，就是几百 cycle。
- ARMv8-A 支持 4 KB/16 KB/64 KB 三种 granule，4 级页表，48 位 VA（FEAT_LVA 可到 52 位）；Apple Silicon 用 16 KB 页，这也是本机 `hw.pagesize=16384` 的来源。

**边界/代价**：TLB 是「按项」而不是「按字节」缓存，所以**大页是扩大 TLB 覆盖范围最直接的手段**（见第 6 节）；但大页会带来内存浪费和分配延迟。TLB 还会被「上下文切换」污染（ASID/PCID 可以缓解），进程多、页表大的服务要关注 `dTLB-load-misses`。

---

## 4. 缓存行与伪共享

### 4.1 缓存行：64 B 是常识，不是定律

**结论**：x86 的缓存行是 64 B（`CPUID.01H:EBX[15:8]` 给出 CLFLUSH 行大小，以 8 字节为单位，典型值 8 → 64 B；`CPUID.04H` 给出更完整的 cache 参数）。ARM 则通过 `CTR_EL0` 的 `DminLine`/`IminLine` 报告最小行大小（以字为单位），**可能是 64 B，也可能是 128 B**——本机 Apple M3 的 `hw.cachelinesize` 就是 128。

**相关的三个粒度**：

| 粒度 | 典型值 | 含义 |
| --- | --- | --- |
| cache line | 64 B（x86）/ 64~128 B（ARM） | 一致性协议与 tag 的单位 |
| sector | 32 B（Intel L2/L3） | 行内更小的填充/传输单位，未命中可只取一个 sector |
| adjacent-line prefetch | 128 B（成对取行） | 硬件预取把相邻两行一起拉进来，等效放大争用粒度 |

**边界/代价**：写代码时按 64 B 对齐/填充在 x86 上成立，在 Apple Silicon 上可能仍然伪共享（两个变量相隔 64 B 但同在 128 B 行内）。跨平台库（如 Java 的 `@Contended`、Go 的 padding、DPDK 的 `__rte_cache_aligned`）要么用运行时探测，要么直接按 128 B 填充。`perf c2c` 的 `--double-cl` 选项就是为 adjacent-line prefetch 准备的：它按「双缓存行」聚合，避免把硬件预取造成的共享误判成两个独立行。

### 4.2 伪共享：变量不同，行相同

**结论**：伪共享（false sharing）是**多个核写同一缓存行里的不同变量**。变量在逻辑上无关，但一致性协议以行为单位，每次写都要把整行的所有权抢过来、作废其他核的副本，于是两个核在总线上「打乒乓球」。它不影响正确性，只吞性能。

```mermaid
sequenceDiagram
    participant C0 as Core 0
    participant L as 缓存行 X（含 a、b）
    participant C1 as Core 1
    Note over C0,C1: t0：该行在 C0、C1 中均为 S（共享）
    C0->>L: 写 a（升级为 M，需作废其他副本）
    L-->>C1: Invalidate
    Note over C1: b 的数据没变，但整行变成 I
    C1->>L: 写 b → 重新取行（RFO）
    L-->>C0: Invalidate
    Note over C0,C1: 两个核交替抢同一行，每次写都触发一次一致性事务
```

**可运行示例**（两个线程各自 `++` 一个计数器，分别放在同一行与相隔一行）：

```c
// falseshare.c（节选）：ITERS = 200,000,000
struct adjacent { volatile long a; volatile long b; };              /* 同一行 */
struct padded   { volatile long a; char pad[120]; volatile long b; }; /* 128 B 隔开 */

static void *bump_a(void *p) { struct adjacent *s = p; for (long i = 0; i < ITERS; i++) s->a++; return NULL; }
static void *bump_b(void *p) { struct adjacent *s = p; for (long i = 0; i < ITERS; i++) s->b++; return NULL; }
/* padded 版本同理，只是结构体类型不同 */
```

本机实测（Apple M3，128 B 行，未绑定核心）：

| 布局 | 总耗时 | 每次自增 | 说明 |
| --- | --- | --- | --- |
| 相邻（同一行） | 245 ms | 0.61 ns | 每次写都要抢行 |
| 128 B 填充 | 102 ms | 0.26 ns | 两个核各写各的行 |
| 比值 | **2.40×** | — | 本例只有 2 个核、循环本身也有开销，所以不是 10× |

**为什么不是几十倍**：现代核有 store buffer、写合并、以及更聪明的监听过滤；争用只在「行所有权转移」时发生，不是每次自增都走总线。x86 上同样代码常见 3~10×，迭代次数、核数、SMT 是否同核都会改变比值。**结论是方向性的：伪共享真实存在，但倍数高度依赖负载，必须实测。**

**边界/代价**：

- 只有**写**才触发伪共享；两个核只读同一行是 S 态，不产生一致性流量（但会有共享行竞争、bank 冲突）。
- 伪共享的代价不只是延迟，还有**带宽**：每次所有权转移都要传整行（64/128 B），在跨 NUMA、跨 socket 时更贵。
- 原子操作（`lock add`、`atomic_fetch_add`）本身就要独占行，如果多个原子变量在同一行，问题比普通写更严重。

### 4.3 修伪共享：padding、`@Contended` 与语言设施

| 手段 | 写法 | 代价 / 边界 |
| --- | --- | --- |
| C/C++ 手工填充 | `struct { alignas(64) std::atomic<long> a; char pad[64]; ... };` | 需要知道行大小；填充过多浪费内存、增加 TLB 压力 |
| C11 `_Alignas` | `_Alignas(64) long counter;` | 只保证起始对齐，不保证不与他人同行 |
| Java `@Contended` | `@jdk.internal.vm.annotation.Contended` | 默认前后各填充 128 B（本机 JDK 23 `-XX:ContendedPaddingWidth=128`）；用户类需 `--add-exports java.base/jdk.internal.vm.annotation=ALL-UNNAMED -XX:-RestrictContended` |
| Go | `type Padded struct { v uint64; _ [56]byte }` | 惯用法是补到 64 B；Apple 上不够，需 128 B |
| Linux 内核 | `____cacheline_aligned_in_smp`、`struct ... __cacheline_aligned` | 编译期按 `L1_CACHE_BYTES` 对齐；SMP 关闭时可退化为无填充 |
| 按核分片 | 每个线程/CPU 一个计数器，最后汇总 | 比 padding 更彻底，代价是汇总逻辑与内存 |

**边界/代价**：

- 填充是「用空间换一致性流量」。每核一个 64 B 计数器，8 核就是 512 B；如果有 10 万个这样的结构，就是 6.4 MB 的纯填充，会挤占 cache 和 TLB。
- `@Contended` 不是零成本：它让对象变大、布局改变，滥用会让 GC 和 cache 都变差；JDK 内部也只给 `Thread`、`ConcurrentHashMap` 的 counter cells 等少数热点用。
- 如果两个字段**总是一起读**，拆到两行反而增加 miss（一次访问变两次）。填充的前提是「写多、且各核只写自己的那份」。

### 4.4 二维数组按行 vs 按列：约 20 倍差异从哪来

**结论**：C 的二维数组是行优先连续存储。按行遍历是顺序访问，硬件预取 + 整行利用；按列遍历是跨行跳跃，每次只用一个元素却要搬一整行，还会打爆 TLB。本机实测约 20 倍（0.012 s vs 0.25 s）；常见区间 5~30 倍，换编译器/循环写法可能在 10~20 倍之间浮动，取决于矩阵大小、页大小和预取器。

```c
// matwalk.c：N = 4096，int 矩阵，64 MiB
for (int r = 0; r < N; r++) for (int c = 0; c < N; c++) sum += m[r*N + c];  /* 行优先 */
for (int c = 0; c < N; c++) for (int r = 0; r < N; r++) sum += m[r*N + c];  /* 列优先 */
```

本机实测（Apple M3，128 B 行，16 KB 页）：

| 遍历方式 | 耗时 | 相对行优先 |
| --- | --- | --- |
| 行优先 | 0.012 s | 1.00× |
| 列优先（朴素） | 0.25 s | **约 20×** |
| 列优先 + 64×64 分块 | 0.019 s | 约 1.6× |

**机制账本**：

- 行优先：64 MiB / 128 B = 52 万行，每行用满 32 个 int，DRAM 流量 ≈ 64 MiB。
- 列优先：每取一个 int 就要搬一行 128 B，流量 ≈ 16.7M × 128 B ≈ 2 GiB，放大约 32 倍；再叠加 TLB：步长 16 KB 正好等于本机页大小，**每访问一个元素就换一页**，dTLB 几乎必然 miss。
- 分块后，64×64 的子块 = 16 KB，能放进 L1/L2，块内仍是顺序访问，所以回到接近行优先的水平。

**边界/代价**：矩阵小到能整块放进 L2 时，行列差异会缩小（甚至消失）；编译器可能对列优先做循环交换/向量化，不同写法与 `-O2/-O3` 下倍数会在 10~20 倍间浮动，改变结论。**面试里不要把「20 倍」当成常数，要说「取决于工作集是否超过 cache、步长是否跨页、预取器是否识别」**。

### 4.5 SoA vs AoS：布局决定一次 miss 能拿到多少有用字节

| 布局 | 结构 | 遍历「只要 x」时 | 遍历「要全部字段」时 | 适合 |
| --- | --- | --- | --- | --- |
| AoS（Array of Structs） | `struct P { float x, y, z; int id; } ps[N];` | 每次 miss 只用到 4/16 B | 一次 miss 拿全，局部性好 | 实体系统、需要整体处理 |
| SoA（Struct of Arrays） | `float xs[N], ys[N], zs[N]; int ids[N];` | 顺序流，带宽全用在 x 上 | 4 条流，TLB/cache 压力大 | 向量化、列式分析、GPU |

```c
/* AoS：一次 cache line 里混着用不到和用得到的字段 */
struct Particle { float x, y, z; float vx, vy, vz; int id; };   /* 28 B，跨行 */
/* SoA：只遍历 x 时，每条 cache line 的 16 个 float 全部有用 */
float xs[N], ys[N], zs[N];
```

**结论**：列式数据库、分析型引擎、SIMD 内核偏爱 SoA；游戏引擎、对象图、ORM 实体偏爱 AoS。**没有绝对优劣，取决于「一次访问要消费哪些字段」**。混合方案是「热字段抽出来放 SoA，冷字段留在 AoS」。

---

## 5. 缓存友好编程

### 5.1 循环分块：把工作集塞回 cache

**结论**：分块（blocking/tiling）把一个大循环拆成「能放进某一级 cache 的小块」，让块内数据在被驱逐前被充分复用。矩阵乘是标准例子：朴素三重循环的 B 矩阵按列访问，分块后三个块都能驻留 L2。

```c
/* C[i][j] += A[i][k] * B[k][j]，按 B×B 分块 */
for (int i0 = 0; i0 < n; i0 += B)
  for (int k0 = 0; k0 < n; k0 += B)
    for (int j0 = 0; j0 < n; j0 += B)
      for (int i = i0; i < i0 + B; i++)
        for (int k = k0; k < k0 + B; k++) {
            float a = A[i*n + k];
            for (int j = j0; j < j0 + B; j++)
                C[i*n + j] += a * B[k*n + j];
        }
```

**块大小怎么选**：三个 B×B 块同时驻留 → 工作集 ≈ 3·B²·4 B。B=64 时约 48 KB（L2 量级），B=32 时约 12 KB（L1 量级）。再大就会溢出到 L3；再小则循环开销和边界判断占比上升。

**边界/代价**：分块假设「行/列长度是 B 的倍数」，否则要处理边界；分块改变访问顺序，可能破坏其他优化（如流式写）；对已经能整块放进 cache 的小矩阵，分块只有开销没有收益。

### 5.2 预取：硬件已经做了 90%，软件补剩下的 10%

| 类型 | 机制 | 适用 | 风险 |
| --- | --- | --- | --- |
| 硬件 stride 预取 | 识别固定步长的流，提前取后续行 | 数组遍历、顺序扫描 | 步长不规则/指针追逐时失效 |
| 硬件 adjacent-line | 取一行时顺带取相邻行 | 顺序流 | 等效放大争用粒度（见 4.1） |
| 软件预取 | `__builtin_prefetch(p, rw, locality)` / ARM `PRFM` | 指针追逐、间接索引、链表 | 预取太早浪费带宽，太晚无效 |

```c
for (int i = 0; i < n; i++) {
    __builtin_prefetch(&a[i + 16], 0, 3);   /* 提前 16 个元素读入 L1 */
    sum += a[i];
}
```

**边界/代价**：线性遍历加软件预取通常是**负优化**（硬件已经做了，软件只是多一条指令）；真正需要软件预取的是「下一跳地址依赖当前数据」的间接访问（B+ 树、哈希桶、链表），因为硬件无法预测。预取的距离要按「内存延迟 / 每次迭代周期数」估算，一般 8~32 个元素。

### 5.3 分支与数据布局：mispredict 也是「缓存问题」的一种

**结论**：分支预测失败要清空流水线，代价 5~15 ns（约 15~20 cycle），和一次 L3 命中同量级。对不可预测的分支（数据相关、随机分布），**无分支写法或先排序再处理**往往比「预测更准」更现实。

```c
/* 经典例子：过滤大于 128 的元素。先排序后，分支几乎总是同一方向 */
int sum = 0;
for (int i = 0; i < n; i++) if (a[i] >= 128) sum += a[i];      /* 分支版 */
for (int i = 0; i < n; i++) sum += (a[i] >= 128) ? a[i] : 0;   /* 无分支版，可能生成 cmov */
```

**数据布局**同样影响分支：把「热字段 + 分支条件」放在一起，让一次 cache line 拿到判断所需的所有数据；冷字段（调试信息、审计字段）拆到旁路结构，避免污染。这是「结构体拆分（hot/cold splitting）」的动机。

### 5.4 别名与 `restrict`：编译器不敢向量化的常见原因

**结论**：C 的指针可能别名（`a[i]` 和 `b[i]` 指向同一块内存），编译器不能假设「写 a 不影响 b」，于是不敢重排/向量化。`restrict` 是程序员给出的「不别名」承诺，换来更激进的优化。

```c
void triad(float * restrict a, const float * restrict b, const float * restrict c, size_t n) {
    for (size_t i = 0; i < n; i++) a[i] = b[i] + 2.0f * c[i];
}
```

**边界/代价**：`restrict` 是**承诺**，违反它是未定义行为（不是「优化失效」）；跨函数传递时约束容易丢。现代编译器也会生成运行时别名检查（runtime alias check），在检查通过时走向量化路径——本机 `clang -O2` 对不带 `restrict` 的 triad 仍生成了 4 路向量化，带宽 37.6 GB/s；加 `restrict` 后 41.3 GB/s，差距约 10%，不是数量级。

### 5.5 流式访问：non-temporal store 什么时候值得

**结论**：非临时（non-temporal, NT）存储绕过 cache，直接写入 write-combining 缓冲并尽快落到内存，**避免 RFO、避免污染 cache**。适合「只写一次、短期不读、数据量远大于 cache」的场景（大数组初始化、流式日志、拷贝）。

```c
#include <immintrin.h>
void fill(float *p, size_t n, float v) {
    __m256 y = _mm256_set1_ps(v);
    for (size_t i = 0; i + 8 <= n; i += 8)
        _mm256_stream_ps(p + i, y);   /* vmovntps：写 WC 缓冲，不走 cache */
    _mm_sfence();                     /* 保证之前的 NT 写对后续可见 */
}
```

**边界/代价**：

- 必须**写满整行**才有意义；写半个行会触发 read-modify-write，比普通写更慢。
- NT 写之后立刻读同一块，会强制从内存读回，性能崩坏。
- 需要 `sfence`（x86）/ `DSB`（ARM）保证顺序；在多线程下，NT 写与其他线程的可见性要额外同步。
- 对齐要求高（通常 16/32/64 B），不对齐会退化为普通写。

### 5.6 内存对齐：别让一次访问跨两行

**结论**：一个 8 字节变量如果起始地址是 60（64 B 行内偏移），一次访问就要跨两行，可能触发两次 cache 访问；同一 4 KB 页内仍只有一次 TLB 翻译，只有跨页访问才可能两次 TLB 检查。编译器会为栈/全局变量对齐，但手写的缓冲区、`malloc` 返回的指针、网络包缓冲区经常不对齐。

| 场景 | 风险 | 做法 |
| --- | --- | --- |
| SIMD 加载/存储 | 未对齐导致性能下降或 fault（老指令） | `alignas(32/64)`、`_mm_malloc`、`posix_memalign` |
| 手写环形缓冲区 | 索引回绕后指针对不齐 | 容量取 2 的幂，按行对齐分配 |
| 网络/文件缓冲 | 包头导致 payload 不对齐 | 预留头部、拷贝到对齐缓冲 |
| 结构体布局 | 字段跨行、false sharing | 热字段前置、按行填充 |

### 5.7 分析工具：先测量，再优化

```bash
# 1) 总体指标：IPC、cache miss、TLB miss
perf stat -e cycles,instructions,cache-references,cache-misses,\
L1-dcache-load-misses,LLC-load-misses,dTLB-load-misses,page-faults ./app

# 2) 伪共享 / 行争用（需要 root 或 perf_event_paranoid 调整）
perf c2c record -g ./app
perf c2c report --stdio          # 看 HITM 最高的 cacheline
perf c2c report --stdio -d peer  # ARM64 默认 peer 模式

# 3) 模拟 cache 行为（不需要硬件计数器）
valgrind --tool=cachegrind --cache-sim=yes ./app

# 4) 缓存几何
lscpu -C
for d in /sys/devices/system/cpu/cpu0/cache/index*; do
  echo "$d: $(cat $d/level) $(cat $d/type) $(cat $d/size) $(cat $d/ways_of_associativity)-way $(cat $d/coherency_line_size)B"
done
```

**预期指标怎么读**（数量级判断，不是阈值）：

| 指标 | 健康范围 | 异常信号 |
| --- | --- | --- |
| IPC | 通用代码 1.0~2.5，向量化内核 2~4 | < 0.5 说明严重 stall（内存/分支/锁） |
| L1d load miss 率 | < 5% | > 10% 说明工作集/访问模式有问题 |
| LLC load miss（MPKI） | < 10 | > 30 说明已经打到 DRAM |
| dTLB load miss 率 | < 1% | > 5% 考虑大页或改善局部性 |
| `perf c2c` HITM | 接近 0 | 某行 HITM 占比高 = 伪共享/真共享热点 |

**边界/代价**：`perf` 在虚拟机、容器、macOS 上可能不可用；硬件计数器本身有 skid 和多路复用误差；`cachegrind` 是模拟器，绝对周期不准，但相对热点很可靠。**先看趋势，再下结论。**

---

## 6. TLB 与大页

### 6.1 TLB 覆盖范围：算一笔账

**结论**：TLB 项数 × 页大小 = 能覆盖的地址范围（TLB reach）。4 KB 页下，1536 项的 STLB 只能覆盖 6 MB；换成 2 MB 大页，同样 1536 项覆盖 3 GB——**这就是大页最直接的收益**。

| 配置 | 项数 | 页大小 | reach |
| --- | --- | --- | --- |
| L1 dTLB | 64 | 4 KB | 256 KB |
| L2 STLB | 1536 | 4 KB | 6 MB |
| L2 STLB | 1536 | 2 MB | 3 GB |
| STLB（1 GB 页专用项） | ~16（Skylake） | 1 GB | ~16 GB（实际受大页池限制） |

（1536 项 STLB 是 4 KB/2 MB 页共享的；1 GB 页走独立的小 TLB，项数很少（Skylake 约 16 项），所以 1 GB 页的 reach 约 16 GB，而不是把 1536 项乘上去。）

**机制**：数据库 buffer pool、JVM 堆、Redis 的大 value 区，工作集动辄几 GB~几十 GB。4 KB 页下，每次跨页访问都可能 TLB miss，而一次 miss 要串行走 4 级页表；大页把遍历深度降到 3 级（2 MB）或 2 级（1 GB），页表项也少了几百倍。

### 6.2 大页：2 MB / 1 GB、THP 与 HugeTLB

| 方式 | 分配时机 | 优点 | 代价 |
| --- | --- | --- | --- |
| HugeTLB（hugetlbfs） | 启动时预留（`vm.nr_hugepages`），或运行时从预留池分配 | 保证有、不会被拆分、可 1 GB | 预留占内存、需要重启/调参、碎片时分配失败 |
| THP（transparent huge page） | 缺页时自动合并，或 `khugepaged` 后台合并 | 无需改代码、对匿名内存透明 | 内存浪费、分配停顿、`khugepaged` 抖动 |
| mTHP（multi-size THP） | 按 2 的幂次页数（如 64 KB/128 KB）分配 | 减少缺页、延迟毛刺比 2 MB 小 | 需要内核 6.7+，行为随版本演进 |

THP 的三种全局模式（`/sys/kernel/mm/transparent_hugepage/enabled`）：`always`（尽力而为）、`madvise`（只在 `MADV_HUGEPAGE` 区域）、`never`。`defrag` 控制是否同步 compaction：`always` 会在分配失败时**阻塞并整理内存**，这是延迟毛刺的常见来源。

**代价（必须能说出来）**：

- **内存浪费**：`mmap` 了 2 MB 但只碰 1 字节，也可能分配 2 MB 物理页；RSS 虚高，容器内存限额下容易 OOM。
- **延迟抖动**：缺页时要清零 2 MB（比 4 KB 慢 512 倍）；`defrag=always` 时还要同步 compaction；`khugepaged` 后台扫描会抢 CPU。
- **碎片**：系统运行久了，连续 2 MB 物理页难找，分配失败率上升（`/proc/vmstat` 的 `thp_fault_fallback`、`compact_fail`）。
- **fork/COW**：大页让 fork 的页表复制和 COW 粒度变大，Redis 这类 fork 密集型进程对 THP 尤其敏感。

**监控命令**：

```bash
cat /sys/kernel/mm/transparent_hugepage/enabled     # 例如 always [madvise] never
cat /sys/kernel/mm/transparent_hugepage/defrag
grep -E 'AnonHugePages|HugePages' /proc/meminfo
grep -E 'thp_(fault_alloc|fault_fallback|split_page|collapse_alloc)' /proc/vmstat
```

### 6.3 工程实践：JVM、Redis、MySQL 怎么用大页

| 系统 | 做法 | 说明 |
| --- | --- | --- |
| JVM | `-XX:+UseLargePages`（Linux 上配合 `-XX:+UseTransparentHugePages` 或 hugetlbfs） | 堆大时显著减少 TLB miss；本机 JDK 23 默认 `UseLargePages=false`（`-XX:+PrintFlagsFinal` 可查） |
| Redis | **建议关闭 THP** | fork + COW 场景下 THP 会放大延迟毛刺；`redis.conf` 有明确注释 |
| MySQL/InnoDB | buffer pool 使用大页（`--large-pages`） | 几十 GB 的 buffer pool，大页收益明显 |
| 通用服务 | 优先 `madvise` + 对热区 `MADV_HUGEPAGE` | 避免全局 `always` 的内存浪费 |

**边界/代价**：大页不是「越大越好」。1 GB 页适合静态大堆（数据库 buffer pool），不适合会频繁分配/释放的通用堆；THP 的 `always` 在延迟敏感服务上经常是负优化；容器里 THP 的行为还受宿主机内核参数影响。

> 虚拟内存、页表、缺页中断、`mmap` 的完整机制见 [虚拟内存与分页](../operating-system/virtual-memory-and-paging.md)，本文只讲与缓存/TLB 相关的部分。

---

## 7. 性能模型：roofline、带宽与内存墙

### 7.1 roofline：先判断「算力受限」还是「带宽受限」

**结论**：roofline 模型用两个上界夹住性能：

```
性能 ≤ min(峰值算力 π, 算术强度 I × 峰值带宽 β)
拐点 I* = π / β
```

算术强度 `I` = 每字节内存流量能做多少次浮点运算（FLOP/Byte）。`I < I*` 是内存受限，优化方向是**减少流量、提高复用**（分块、压缩、融合）；`I > I*` 是计算受限，优化方向是**向量化、提高 ILP**。

```mermaid
flowchart LR
    A["算术强度 I（FLOP/Byte）"] --> B{"I 与拐点 I* = π / β 比较"}
    B -- "I < I*" --> C["内存受限<br/>性能 ≈ I × β<br/>优化：分块、压缩、复用"]
    B -- "I > I*" --> D["计算受限<br/>性能 ≈ π<br/>优化：向量化、ILP、更宽的 SIMD"]
```

**算例**：一台服务器峰值 500 GFLOP/s、内存带宽 100 GB/s，则 `I* = 5 FLOP/Byte`。矩阵乘（O(n³) 计算、O(n²) 数据）强度随 n 增长，容易超过 5；而 `a[i]=b[i]+c[i]` 的强度约 0.17 FLOP/Byte（2 FLOP / 12 B），牢牢在内存受限区，再怎么优化指令也没用，只能减少数据搬运或提高带宽利用率。

### 7.2 内存墙：算力涨得比带宽快

**结论**：过去几十年 CPU 峰值算力按年增长远快于 DRAM 延迟改善（延迟每年只降几个百分点），导致「每 FLOP 可用的带宽」持续下降。这就是 memory wall：**算力不再是瓶颈，喂饱算力才是**。

| 年代 | 典型 CPU | 内存 | 观察 |
| --- | --- | --- | --- |
| 1990s | 单核，几十 MHz | FPM/EDO DRAM | 差距开始拉大 |
| 2000s | 多核起步，3 GHz | DDR/DDR2 | 缓存层次成为标配 |
| 2010s | 16~32 核 | DDR4 | NUMA 普及，带宽成为共享资源 |
| 2020s | 64~128 核 + 加速器 | DDR5 / HBM | HBM 用 3D 堆叠换带宽，CXL 扩展容量 |

**边界/代价**：roofline 是**上界**，不建模延迟、并行度、指令组合；实际性能还要看 MLP（memory-level parallelism）、预取效率、NUMA 位置。它最适合用来判断「这个内核还值不值得优化」。

### 7.3 带宽计算与实测

| 介质 / 链路 | 理论带宽 | 说明 |
| --- | --- | --- |
| DDR5-5600 双通道 | 89.6 GB/s | 5600 MT/s × 8 B × 2 |
| DDR5-5600 八通道 | 358.4 GB/s | 服务器典型 |
| PCIe 5.0 x4 | 15.75 GB/s | NVMe SSD 上限（编码后略低） |
| 100 GbE | 12.5 GB/s | 线速，不含协议开销 |
| 25 GbE | 3.125 GB/s | 常见机架内互联 |

**实测（本机 M3，单线程 triad，三个 128 MB 数组）**：38~41 GB/s。这个数字说明两件事：① 内存带宽是**整机共享**资源，单核很难打满；② 多核扩展时，每核分到的带宽会下降，NUMA 远端节点更明显。

### 7.4 与数据库、Redis、GC 的关系（只谈缓存视角）

- **数据库**：InnoDB 的页是 16 KB（4 个 4 KB 页 / 256 个 64 B 行），B+ 树一个节点就是一页，一次 I/O 读整页，树高压到 3~4 层；buffer pool 命中就是「避免 80 µs 的 SSD 随机读」。索引设计本质是「让热路径的工作集变小、访问变顺序」。
- **Redis**：单线程执行命令，没有伪共享问题，但哈希表扩容、`sds` 字符串、`dictEntry` 的随机分布会造成大量 cache miss；小对象用 listpack（连续内存）而不是 skiplist，正是缓存局部性的考虑，见 [跳表与有序集合](../redis/skiplist-and-sorted-set.md)。
- **GC**：对象头、指针压缩、TLAB 分配都在追求「分配连续、扫描顺序」；G1 的 card table、ZGC 的染色指针则要在「写屏障开销」和「并发标记」之间权衡。卡表更新是多线程写相邻字节的典型场景，JDK 用 `@Contended` 填充避免伪共享。
- **Java 集合**：`ArrayList` 的连续数组 vs `LinkedList` 的节点追逐，在 100 万级数据上随机访问差三个数量级，**首先是 O(1) vs O(n) 的算法复杂度差异，缓存局部性/预取是次要因素**；同为 O(n) 的遍历时，缓存带来的差异约 2~5 倍。见 [ArrayList 与 LinkedList](../backend/java/collections/arraylist-and-linkedlist.md)。

---

## 8. 边界与误区

### 8.1 缓存不是越大越好

| 现象 | 原因 |
| --- | --- |
| L2 从 256 KB 加到 1 MB，命中率涨了，但单次命中延迟也涨了 | 大容量 SRAM 的译码/布线延迟更高，访问时间约随面积平方根增长 |
| LLC 很大但程序还是慢 | 工作集超过 LLC、访问随机、或 LLC 被其他核/流式流量污染 |
| 加大缓存后功耗/面积超标 | SRAM 静态功耗与漏电随容量线性上升 |

**结论**：缓存设计是「延迟 × 命中率 × 面积 × 功耗」的四维折中；对程序员来说，**提高局部性比指望更大的缓存更可靠**。

### 8.2 顺序访问不一定快

- **流式访问超过内存带宽**：顺序读 100 GB 文件，瓶颈在 DRAM/SSD 带宽，不在 cache；此时「顺序」只保证预取有效，不保证更快。
- **NT store 后立刻读**：绕过 cache 的写，读回时要走内存，比普通写回慢。
- **DRAM 行冲突**：步长为 2 的幂（4 KB、2 MB）的跨行访问会集中打到少数 bank，行缓冲反复失效；有时「加一点偏移」反而更快。
- **顺序写触发 RFO**：普通写要先读行；只有写满整行的 NT store 才能避免。
- **顺序访问跨 NUMA**：本地顺序 vs 远端顺序，延迟差 1.3~2 倍（最高约 2.2×）。

### 8.3 测量噪声与预热

| 噪声源 | 影响 | 对策 |
| --- | --- | --- |
| Turbo/频率缩放 | 前几毫秒频率高，后面降频 | 预热、固定频率、报告区间而非单点 |
| SMT 兄弟线程 | 共享 L1/L2，互相抢带宽 | 绑核、关闭 SMT 对比 |
| THP / 大页状态 | 首次运行可能触发 khugepaged | 固定 `/sys/.../enabled`，记录状态 |
| 容器 CPU 限流 | quota 用尽被 throttle，表现为「随机变慢」 | 看 `cpu.stat` 的 `nr_throttled` |
| 跨核迁移 | L1/L2 冷掉，NUMA 变远 | `taskset`/`cpuset` 绑核 |

### 8.4 NUMA：远端内存是「慢一档的 DRAM」

**结论**：多 socket / 多 CCD 系统里，CPU 访问本地内存控制器挂的 DRAM 快，访问远端要经过互联（UPI/Infinity Fabric），延迟约 1.3~2 倍（最高约 2.2×），带宽减半。默认的 first-touch 策略把页分配给「第一次写它的核」，所以**初始化线程决定页的归属**。

| 场景 | 本地 | 远端 |
| --- | --- | --- |
| 延迟 | ~80~100 ns | ~110~220 ns（约 1.3~2×，最高约 2.2×） |
| 带宽 | 满 | 受互联限制，约一半 |
| 排查 | `numactl -H`、`numastat -m`、`/sys/devices/system/node/node*/numastat` | 同左 |

**实践**：数据库/Redis 用 `numactl --cpunodebind --membind` 绑核绑内存；初始化大数组时用多线程并行 first-touch，避免所有页落在 0 号节点；跨节点共享数据用 `--interleave` 分摊带宽。

### 8.5 容器 CPU 限流对缓存的影响

- `cpu.max`（cgroup v2）按周期配额限流：100 ms 周期内用超 quota 就被 throttle 到下一个周期，表现为**周期性延迟毛刺**，而不是「CPU 变慢」。
- 容器**不隔离 cache**：同一物理核上的其他容器会争抢 L1/L2/L3 和内存带宽（noisy neighbor）。Intel CAT/RDT、ARM MPAM 可以做 LLC 分区，但需要平台支持且默认不开。
- `cpuset` 绑核能减少迁移，但不能消除同核争用；`cpu.weight` 只影响竞争时的分配比例，不限制上限。
- 观察：`cat /sys/fs/cgroup/cpu.stat` 的 `nr_throttled`、`throttled_usec`；`perf stat` 在容器里可能因 `perf_event_paranoid` 不可用。

### 8.6 其他常见误区

| 误区 | 事实 |
| --- | --- |
| 「缓存行一定是 64 B」 | x86 典型 64 B；ARM 可 64/128 B（本机 128 B）；用 `CTR_EL0`/sysfs/`sysconf` 探测 |
| 「`volatile` 能避免伪共享」 | 不能；`volatile` 只约束编译器/可见性，不改变行布局 |
| 「按 64 B 填充就万事大吉」 | Apple Silicon 128 B 行下仍可能共享；跨平台按最大行大小填充或用运行时探测 |
| 「伪共享只发生在多线程」 | 单线程无伪共享，但多进程共享内存、DMA 与 CPU 共享缓冲同样会争用行 |
| 「大页一定更快」 | 小工作集/频繁 fork/内存紧张时，大页可能更慢（浪费 + 抖动） |

---

## 9. 高频追问集

**Q1：为什么数组比链表快？**

三个层面：① **空间局部性**：数组连续，一次 miss 搬 64/128 B，能用满；链表每个节点一次 miss，且节点分散。② **预取**：硬件能识别数组的顺序流，链表是指针追逐，预取器无法预测。③ **开销**：链表每元素多 2 个指针（24~40 B），TLB 压力大，GC 扫描也慢。复杂度上数组随机访问 O(1)、链表 O(n)，但即使同为 O(n) 的遍历，数组也常快 2~5 倍；随机访问则差几个数量级（本仓库实测 1000 倍，见 [ArrayList 与 LinkedList](../backend/java/collections/arraylist-and-linkedlist.md)）。

**Q2：二维数组按行和按列遍历为什么差这么多？**

行优先语言（C/C++/Go）里，按行是顺序访问，按列是步长 = 行宽的跳跃。每次跳跃只用一个元素却搬一整行（放大 32 倍流量），步长跨页时每元素一次 TLB miss。本机 4096² int 实测约 20 倍（0.012 s vs 0.25 s），分块后回到约 1.6 倍。矩阵小到能放进 L2 时差距会缩小；编译器也可能做循环交换。

**Q3：线上怎么发现伪共享？**

`perf c2c record -g ./app` + `perf c2c report --stdio`，按 HITM（Hit Modified）排序：某条 cacheline 的 HITM 占比高、且对应多个核/多个变量偏移，基本就是伪共享。ARM64 默认用 peer 模式（SPE 采样），`-d peer` 看 peer snoop。注意：① HITM 是 load 侧指标，store 只统计 L1 命中/未命中；② 相邻行预取会让「两行」表现得像一行，用 `--double-cl`；③ 没有 `perf` 时，用「两个线程各写一个计数器」的微基准复现，再对照代码布局。

**Q4：TLB miss 怎么排查？**

先 `perf stat -e dTLB-loads,dTLB-load-misses,page-faults` 看 miss 率；再看工作集与页大小：`/proc/meminfo` 的 `AnonHugePages`、`/proc/vmstat` 的 `thp_fault_fallback`/`thp_split_page`；`numastat` 看是否远端。若 miss 率高且工作集 >> 6 MB，优先考虑大页（THP `madvise` 或 hugetlbfs）或改善局部性（分块、SoA、减少指针追逐）。用 `perf record -e dTLB-load-misses -g` 抓调用栈，定位到具体循环。

**Q5：怎么查机器上的缓存几何？**

Linux：`lscpu -C`，或 `/sys/devices/system/cpu/cpu0/cache/index*/{level,type,size,ways_of_associativity,coherency_line_size,number_of_sets}`，或 `getconf LEVEL1_DCACHE_LINESIZE`（glibc）。macOS：`sysctl hw.cachelinesize hw.l1dcachesize hw.l2cachesize hw.pagesize`。编程时用 `sysconf(_SC_LEVEL1_DCACHE_LINESIZE)` 或 C++17 `std::hardware_destructive_interference_size`（注意 ABI 警告）。

**Q6：为什么 L1 常见 32 KB / 8 路？**

VIPT 约束：L1 用虚拟地址的 index 位并行查找，要求 index 位落在页内偏移内，避免别名。4 KB 页 = 12 位 offset；32 KB/8 路 = 64 组 = 6 位 index；6 + 6 = 12，刚好。若做成 64 KB/8 路（7 位 index），index 越过页边界，需要页着色或 PIPT，代价更高。

**Q7：store 什么时候对其他核可见？**

store 先进 store buffer，再进 cache，最后由一致性协议传播。x86 是 TSO，store-store 天然有序，但 StoreLoad（store 后紧跟 load）需要 `mfence`/`lock`；ARM 是弱内存模型，需要 `DMB`/`DSB`。Java 的 `volatile` 在 x86 上编译为 `lock` 前缀指令，在 ARM 上编译为 `stlr`/`ldar`。细节见 [JMM 与 volatile](../backend/java/concurrency/jmm-and-volatile.md)。

**Q8：MESI 是什么？和伪共享什么关系？**

MESI 是四状态缓存一致性协议：Modified（独占且脏）、Exclusive（独占且干净）、Shared（多核共享且干净）、Invalid（无效）。写命中 Shared 行要先作废其他副本（升级为 M），写未命中要 RFO。伪共享就是「两个核写同一行的不同变量」，每次写都触发 I→M 的所有权转移，协议正确但性能差。

**Q9：大页为什么有时反而更慢？**

① 内存浪费导致 RSS 上涨、容器 OOM；② 缺页清零 2 MB 比 4 KB 慢 512 倍；③ `defrag=always` 同步 compaction 造成停顿；④ `khugepaged` 后台扫描抢 CPU；⑤ fork/COW 粒度变大，Redis 这类进程延迟毛刺明显；⑥ 1 GB 页分配失败率高时，反而退化成小页 + 额外管理开销。

**Q10：Redis 单线程，为什么还关心缓存？**

单线程避免了伪共享和锁竞争，但逃不掉 cache miss：哈希表探测是随机访问，`dictEntry`/`sds` 分散在堆上，大 key 扫描会冲掉 L3。Redis 用小对象 listpack（连续内存）、渐进式 rehash、以及「尽量少分配」的设计来换局部性。

---

## 10. 参考资料

**架构手册**

- Intel, *Intel 64 and IA-32 Architectures Software Developer's Manual, Volume 3A: System Programming Guide*, Chapter 13 “Memory Cache Control”（早期版本编号为第 11 章；2024–2025 过渡版曾为第 12 章）：https://www.intel.com/content/www/us/en/developer/articles/technical/intel-sdm.html
- Intel SDM Vol.2A，`CPUID` 指令说明：Leaf `04H`（Deterministic Cache Parameters）、Leaf `01H` EBX[15:8]（CLFLUSH line size）。
- Arm, *Arm Architecture Reference Manual for A-profile architecture*（ARM DDI 0487）：`CTR_EL0`（Cache Type Register，`DminLine`/`IminLine`/`CWG`）、`DC CVAC/CIVAC/IVAC`、Part B 的 AArch64 VMSA。https://developer.arm.com/documentation/ddi0487/latest/
- Arm, *Neoverse N1 Platform* 白皮书（L1D 4 cycle、L2 11 cycle、集群 L3 28~33 cycle）：https://www.arm.com/-/media/global/solutions/infrastructure/arm-neoverse-n1-platform.pdf

**Linux 内核与文档**

- `Documentation/admin-guide/mm/transhuge.rst`（THP 全局/进程控制、mTHP、khugepaged、统计计数器）：https://docs.kernel.org/admin-guide/mm/transhuge.html
- `Documentation/admin-guide/mm/hugetlbpage.rst`（HugeTLB 预留池、1 GB 页）。
- `Documentation/admin-guide/cgroup-v2.rst`（`cpu.max`、`cpu.stat` 的 `nr_throttled`）。
- `arch/x86/mm/`（页表、`pgtable_64_types.h` 的层级常量）、`mm/khugepaged.c`、`mm/huge_memory.c`。
- `perf-c2c(1)`：HITM/peer 模式、`--double-cl`：https://man7.org/linux/man-pages/man1/perf-c2c.1.html
- `perf-stat(1)`、`madvise(2)`（`MADV_HUGEPAGE`/`MADV_COLLAPSE`）。

**经典材料**

- Jeff Dean, *Software Engineering Advice from Building Large-Scale Distributed Systems*（2009），latency numbers 的源头。
- Colin Scott, *Latency Numbers Every Programmer Should Know By Year*：https://colin-scott.github.io/personal_website/research/interactive_latency.html
- Ulrich Drepper, *What Every Programmer Should Know About Memory*（2007）：cache、TLB、NUMA 的长文经典。
- Agner Fog, *The Microarchitecture of Intel, AMD and VIA CPUs*：各代 cache/TLB 参数与延迟的实测汇编。
- JEDEC JESD79-4（DDR4）、JESD79-5（DDR5）：速率、burst、bank group 的规范来源。

**本仓库交叉阅读**

- [虚拟内存与分页](../operating-system/virtual-memory-and-paging.md)：页表、缺页、`mmap`、大页的系统侧机制。
- [JMM 与 volatile](../backend/java/concurrency/jmm-and-volatile.md)：store buffer、内存屏障、`volatile` 的语义。
- [ArrayList 与 LinkedList](../backend/java/collections/arraylist-and-linkedlist.md)：数组/链表的缓存局部性实测。
- [跳表与有序集合](../redis/skiplist-and-sorted-set.md)：listpack 与 skiplist 的局部性权衡。
- [JavaScript 内存管理与垃圾回收](../frontend/javascript/memory-management-and-gc.md)：对象布局与 GC 的工程视角。

---

## 11. 一页速记

**一条因果链**：地址 → TLB 翻译 → cache 组相联查找 → 未命中逐级下探 → 一致性协议维护多核副本。

| 主题 | 必须记住的结论 |
| --- | --- |
| 延迟量级 | 寄存器 0.3 ns、L1 1 ns、L2 5 ns、L3 15 ns、DRAM 100 ns、NVMe 80 µs、HDD 8 ms、跨洲 150 ms |
| 缓存行 | x86 64 B，ARM 可 128 B；一致性、伪共享、预取都以行为单位 |
| 组相联 | 组数 = 容量/(行×路)；32 KB/8 路/64 B = 64 组 = 6 位 index + 6 位 offset + 36 位 tag |
| 写策略 | 默认写回 + 写分配；写未命中先 RFO；NT store 可绕过 |
| TLB | 4 KB 页 STLB 覆盖约 6 MB；2 MB 页覆盖约 3 GB；大页是扩大 reach 的最直接手段 |
| 伪共享 | 多核写同一行的不同变量；padding/`@Contended`/按核分片；用 `perf c2c` 的 HITM 定位 |
| 遍历 | 行优先 vs 列优先可差 20 倍；分块能救回大部分 |
| 模型 | roofline：`min(π, I×β)`；拐点 `I* = π/β`；先判断带宽受限还是算力受限 |
| 排查顺序 | 先 `perf stat` 看 IPC/miss，再 `perf c2c` 看行争用，最后 `cachegrind` 做模拟 |

**三句话**：

1. **缓存的本质是「用层次和块摊薄延迟」**，前提是局部性；局部性不成立时，缓存只会污染。
2. **所有多核性能问题先怀疑「行」**：伪共享、RFO、一致性 ping-pong，都是 64/128 B 粒度的所有权转移。
3. **优化顺序永远是「测量 → 定位工作集 → 改布局/分块 → 再测量」**，不要凭「缓存越大越好」「顺序一定快」的直觉动手。

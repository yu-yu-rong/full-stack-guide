# 虚拟内存与分页：页表、缺页、置换与 OOM

> 一句话概括：虚拟内存用「每进程一张页表」把物理内存包装成可隔离、可按需、可超配的资源；代价是每次访存都可能多一次翻译、每次首次触碰都要进内核缺页、内存紧张时还要靠回收与 OOM 决定「牺牲谁」。
> 本文沿「地址翻译 → 缺页 → 地址空间与分配 → 回收 → swap/overcommit/OOM → 排查」这条链，把 Linux 6.12 的实现锚点、可复现实验与工程取舍串起来。

预计阅读时间：大约 100 分钟

所属主题：[操作系统常见面试题总结](summary.md)

**版本基线**：内核以 **Linux 6.12 LTS** 为准（`mm/` 主线口径，涉及 6.x 演进的标注版本差异）；页表以 **x86-64 四级页表**为主，**五级页表（LA57）**与 **ARMv8-A 四级页表（4 KB granule）**对照；用户态以 **glibc 2.39+** 为准。延迟与比例都是量级估计，示例输出标注为「示意」，实际值随 THP、MGLRU、swap、cgroup 配置而变。

---

## 0. 阅读路线

| 读者 | 建议阅读 | 关注点 |
| --- | --- | --- |
| 初级 / 刚学操作系统 | 1.1~1.2、2.1~2.2、3.1、4.1 | 虚拟地址是什么、页表长什么样、缺页为什么会发生 |
| 中级 / 日常开发与运维 | 全部，重点 2.3~2.6、3.2~3.5、4.2~4.5、6.1~6.3、9 | `mmap`/`malloc` 的真实成本、RSS 怎么涨、内存告警怎么查 |
| 高级 / 准备面试 | 2.5、2.7、3.3、4.4~4.5、5.3、6.2、7.4~7.5 | PTE 标志与 COW、多级页表省内存的推导、OOM 打分公式 |
| 资深 / 容量与稳定性 | 6.3~6.5、7.2~7.3、7.6、8、10 | 水位与回收延迟、overcommit 取舍、容器 OOM 治理 |

目录：

1. 为什么需要虚拟内存
2. 地址翻译：从页号到物理页
3. 缺页异常：三类 fault 与内核处理
4. 进程地址空间、`mmap` 与 COW
5. 物理页分配：伙伴系统、slab 与碎片
6. 页面回收：LRU、水位与 PSI
7. swap、overcommit 与 OOM
8. 边界与代价
9. 排查手册
10. 工程判断
11. 高频追问集
12. 参考资料
附：一页速记

---

## 1. 为什么需要虚拟内存

### 1.1 四个诉求：隔离、抽象、按需、超配

**结论**：虚拟内存不是「把内存变大」一件事，而是同时解决：**隔离**（进程不能随手读写他人内存）、**抽象**（程序不关心物理位置）、**按需**（申请不等于占用）、**超配**（申请总和可超过物理内存 + swap，靠回收与 OOM 兜底）。

| 诉求 | 没有虚拟内存 | 虚拟内存怎么解决 | 代价 |
| --- | --- | --- | --- |
| 隔离 | 野指针可毁掉整个系统 | 页表带 U/S 权限位，越权直接 fault | 每次访存多一次翻译 |
| 抽象 | 链接地址必须是物理地址 | 每进程独立 VA，链接地址固定、物理页任意 | 页表内存、TLB |
| 按需 | `malloc(1 GB)` 立刻要 1 GB | 只建 VMA，首次触碰才缺页分配 | 缺页延迟、抖动 |
| 超配 | 申请总和受物理内存硬限制 | overcommit + 回收 + OOM killer | 可能被杀进程 |
| 共享 | 库代码每进程一份 | 同一物理页映射进多个页表（只读代码、COW） | 一致性、COW 放大 |

**机制/边界**：这四条都把成本从「申请时」挪到了「访问时」或「内存紧张时」。工程上要判断的是这笔成本落在热路径还是冷路径——落在热路径就要预分配、池化，落在冷路径则可以接受。

### 1.2 物理地址 vs 虚拟地址：MMU 与页表基址寄存器

**结论**：`load/store` 发出的是**虚拟地址（VA）**，由 **MMU** 按页表翻译成**物理地址（PA）**；页表根地址放在特权寄存器：x86-64 是 **CR3**（低 12 位带 PCID），ARMv8-A 是 **TTBR0_EL1**（用户态）/ **TTBR1_EL1**（内核态），高位带 ASID。

```mermaid
flowchart LR
    CPU["CPU 执行 load/store<br/>发出虚拟地址 VA"] --> MMU["MMU<br/>查 TLB / 走页表"]
    MMU -->|"命中或遍历完成"| PA["物理地址 PA"]
    PA --> MEM["内存控制器 / DRAM"]
    CR3["CR3（x86）<br/>TTBR0_EL1（ARM）<br/>页表根物理地址"] -.->|"提供遍历起点"| MMU
    MMU -->|"PTE 权限不足"| PF["缺页异常<br/>陷入内核"]
```

| 地址 | 谁产生 | 特点 |
| --- | --- | --- |
| 虚拟地址 VA | 编译器/链接器/`mmap` | 每进程独立，可稀疏、可超大 |
| 物理地址 PA | 内核分配物理页时确定 | 全局唯一，受 RAM 容量限制 |
| 总线/设备地址 | DMA/MMIO | 可能经 IOMMU 再翻译一次 |

**机制/边界**：一次访存是「VA → TLB（命中则 PA）→ cache → DRAM」；TLB 未命中走 page walk，页表项无效或权限不符触发缺页。页表本身也占内存、也走 cache：只映射几十 MB 的进程页表约 16~32 KB，几十 GB 的 buffer pool 页表可达几十~上百 MB，此时 **TLB reach** 比页表内存更早成为瓶颈，见 [存储层次与 CPU 缓存](../computer-fundamentals/storage-hierarchy-and-cache.md) 3.6、6.1。

### 1.3 代价账本

| 成本 | 触发时机 | 量级 | 缓解 |
| --- | --- | --- | --- |
| TLB 查找 | 每次访存 | 命中 ~1 cycle；未命中几十~几百 cycle | 大页、局部性、PCID/ASID |
| page walk | TLB miss | 4~5 次页表访问（多数命中 cache） | 大页（少走一级）、页表项热 |
| 缺页（minor） | 首次触碰/COW | 1~3 µs | 预分配、`MAP_POPULATE`、对象池 |
| 缺页（major） | 需要读磁盘/swap | 几十 µs~几 ms | 预读、page cache、避免 swap 抖动 |
| 页表内存 | 映射建立时 | 4 KB 页约 0.2% 映射量 | 大页、稀疏映射 |
| TLB shootdown | `munmap`/`mprotect`/回收改 PTE | 每目标核一次 IPI，µs 级 | 批量 `mmu_gather`、减少映射变更 |

**一句话**：虚拟内存把「内存分配」拆成「地址空间预留（便宜）→ 页表建立（中等）→ 物理页分配（贵）→ 回收/换出（更贵且不可预测）」四段，每段都可观测，这就是第 9 章的立足点。

---

## 2. 地址翻译：从页号到物理页

### 2.1 页号与偏移

**结论**：VA 切成「**虚拟页号 VPN + 页内偏移 offset**」，offset 位数由页大小决定，不参与翻译，直接拼到物理页帧号（PFN）后面。

| 页大小 | offset 位数 | 一个 PTE 覆盖 | 典型用途 |
| --- | --- | --- | --- |
| 4 KB | 12 | 4 KB | 默认页 |
| 2 MB（PMD） | 21 | 512 个 4 KB 页 | THP、HugeTLB、大堆 |
| 1 GB（PUD） | 30 | 512 个 2 MB 页 | 数据库 buffer pool、大页池 |

**边界**：页大小由硬件与内核共同决定：x86-64 支持 4 KB/2 MB/1 GB；ARMv8 有 4 KB/16 KB/64 KB 三种 granule，大页尺寸随 granule 变（16 KB granule 下是 32 MB，64 KB granule 下是 512 MB），跨平台代码不能假设「大页一定是 2 MB」。

### 2.2 单级页表为什么不可行

**结论**：48 位 VA、4 KB 页意味着 **2^36 个虚拟页**；单级页表每项 8 字节，每个进程要 **512 GiB**。多级页表的本质是**只给用到的地址区间分配页表页**，把全量数组变成稀疏树。

| 方案 | 每进程页表规模 | 说明 |
| --- | --- | --- |
| 单级（2^36 项） | 512 GiB | 不可行 |
| 四级（9/9/9/9） | 未映射 0；映射 1 个 4 KB 页约 16 KB | 每级 512 项 = 4 KB，正好一页 |
| 四级 + 2 MB 大页 | 映射 1 GB 只要 12 KB 页表 | 省掉 512 张 PT |

**机制/边界**：某级表项 present=0，整棵子树就不存在，不需要分配——页表开销与「实际映射的地址范围」成正比，而不是与「虚拟地址空间大小」成正比。代价是 TLB miss 要串行读 4 级（五级是 5 级），「多级省内存」和「多级慢」是同一枚硬币的两面。用 `/proc/self/status` 的 `VmPTE` 可直接观察：映射 1 GB 的 4 KB 页约 2 MB 页表，换成 2 MB 页约 12 KB。

### 2.3 x86-64 四级页表：9/9/9/9/12

**结论**：48 位 VA 切成 **4 × 9 位索引 + 12 位偏移**，依次查 **PML4 → PDPT → PD → PT**；每张表 512 项 × 8 字节 = 4 KB，正好一页，CR3 指向 PML4。

```mermaid
flowchart TB
    CR3["CR3（含 PCID）<br/>PML4 物理基址"] --> PML4["PML4<br/>VA[47:39]"]
    PML4 --> PDPT["PDPT<br/>VA[38:30]"]
    PDPT --> PD["PD<br/>VA[29:21]"]
    PD --> PT["PT<br/>VA[20:12]"]
    PT --> PAGE["4 KB 物理页<br/>offset[11:0]"]
    PDPT -.->|"PDPTE.PS=1<br/>1 GB 页，offset[29:0]"| PAGE1G["1 GB 物理页"]
    PD -.->|"PDE.PS=1<br/>2 MB 页，offset[20:0]"| PAGE2M["2 MB 物理页"]
```

| 级别 | 表名 | 索引位 | 一项指向 | 大页捷径 |
| --- | --- | --- | --- | --- |
| 1 | PML4（PGD） | VA[47:39] | PDPT | 不支持 |
| 2 | PDPT（PUD） | VA[38:30] | PD | PS=1 → 1 GB 页 |
| 3 | PD（PMD） | VA[29:21] | PT | PS=1 → 2 MB 页 |
| 4 | PT（PTE） | VA[20:12] | 4 KB 页 | — |

**机制/边界**：规范地址要求第 63:48 位是第 47 位的符号扩展，否则 #GP；用户态可用 `0x0`~`0x7fff_ffff_ffff`（**128 TiB**），内核在 `0xffff_8000_...` 以上——这是「用户指针高位置 1 就是内核地址」这一安全假设的来源。`p4d` 在四级页表下折叠进 `pgd`，只有五级才多一层；缺页时硬件把出错地址放进 **CR2**，错误码（P/W/U/RSVD/I/D）说明是缺页还是权限不符、读还是写、用户态还是内核态。

### 2.4 五级页表（LA57）与 ARMv8 对照

**结论**：五级页表在 PML4 之上加 **PML5**，VA 扩到 **57 位**，用户态可用 **64 PiB**，代价是 walk 多一级；ARMv8-A 是「TTBR0/TTBR1 双根 + 可配置级数」，4 KB granule 的经典配置是 4 级 / 48 位。

| 维度 | x86-64 四级 | x86-64 五级（LA57） | ARMv8-A（4 KB granule） |
| --- | --- | --- | --- |
| VA 位宽 / 用户态上限 | 48 / 128 TiB | 57 / 64 PiB | 48（FEAT_LVA 可到 52）/ 128 TiB |
| 页表级数 | 4（p4d 折叠） | 5 | 4 |
| 根寄存器 | CR3 | CR3（指向 PML5） | TTBR0_EL1 / TTBR1_EL1 |
| 进程标识 | PCID（CR3[11:0]） | PCID | ASID（TTBR 高位） |
| 大页 | 2 MB / 1 GB | 2 MB / 1 GB | 2 MB / 1 GB（4 KB granule） |

**机制/边界**：Linux 用 `pgtable-nop4d.h` 这类「折叠头文件」把不同级数统一成 `pgd/p4d/pud/pmd/pte` 五层抽象，配置几级就有几层是真实指针，其余被编译期内联成空操作，所以 `mm` 核心代码不需要为级数写两套。五级页表对稀疏的大地址空间（JVM 堆、数据库、超大 mmap）有意义，对普通进程反而多一级 walk；57 位 VA 还会压缩「指针高位当 tag」的用法。

### 2.5 页表项标志位

**结论**：PTE 同时编码**权限**（读写/用户/可执行）、**状态**（accessed/dirty）、**缓存属性**与**软件位**；缺页处理、COW、回收、NUMA 平衡全靠这些位。

| 位（x86-64） | 名称 | 含义 | 谁改 |
| --- | --- | --- | --- |
| 0 | P（Present） | 页存在且可翻译 | 内核建 PTE |
| 1 | RW | 1=可写，0=只读 | 内核；**COW 靠它** |
| 2 | US | 1=用户态可访问 | 内核 |
| 3 / 4 | PWT / PCD | 写穿透 / 禁用缓存 | 内核（MMIO） |
| 5 | A（Accessed） | 被访问过 | **硬件置位**，回收扫描时读 |
| 6 | D（Dirty） | 被写过 | **硬件置位**，回写判断用 |
| 7 | PS / PAT | 大页标志（PD/PUD 层）或 PAT | 内核 |
| 8 | G（Global） | 切换 CR3 不失效 | 内核 |
| 63 | NX | 不可执行 | 内核（W^X） |

Linux 还复用低位/高位做**软件位**：`_PAGE_PROTNONE`（`mprotect(PROT_NONE)`，present=0 但不是真缺页）、`_PAGE_SPECIAL`（零页、device 映射）、`_PAGE_SOFT_DIRTY`（软脏页跟踪）、`_PAGE_UFFD_WP`（userfaultfd 写保护）；硬件不解释这些位，只在 `pte_*()` 辅助函数里使用。

`fork` 时 `copy_page_range()` 对可写私有页调 `pte_wrprotect()`，把 PTE 改成 present + 只读；写缺页的处理骨架是：

```c
/* handle_pte_fault()：PTE 已 present 时的处理骨架（6.12，节选） */
if (vmf->flags & FAULT_FLAG_WRITE) {
    if (!pte_write(entry))
        return do_wp_page(vmf);        /* fork 留下的只读页：走 COW */
    entry = pte_mkdirty(entry);        /* 本来就可写：只补 dirty */
}
entry = pte_mkyoung(entry);            /* 任何访问都补 accessed */
```

**边界**：`RW=0` 不等于「页不存在」。若把 COW 页标成不存在，缺页就无法区分「按需分配」和「COW」，也保留不了原内容——COW 必须用 **present + 只读** 表达，这是理解 `do_wp_page` 的前提。

### 2.6 大页：2 MB / 1 GB

**结论**：大页用「高层页表项直接映射一大块」换取：**页表项少**（1 GB 用 2 MB 页只要 512 个 PDE）、**TLB 覆盖大**（同样项数覆盖 512 倍）、**walk 浅**（2 MB 少一级，1 GB 少两级）；代价是内部碎片、分配失败与延迟抖动。

| 方式 | 分配时机 | 优点 | 代价 |
| --- | --- | --- | --- |
| HugeTLB（hugetlbfs） | 预留 `vm.nr_hugepages`，或从池分配 | 保证有、不会拆分、可 1 GB | 预留占内存、碎片时失败、需改代码 |
| THP | 缺页时自动合并，或 `khugepaged` 后台合并 | 透明、无需改代码 | 内存放大、清零/compaction 停顿、fork 敏感 |
| mTHP（6.7+） | 按 2 的幂次页数（16/32/64/…KB） | 缺页次数降 4~256 倍，停顿小于 2 MB 页 | 默认多为 `never`，需按尺寸开启 |

**机制/边界**：2 MB 页对应 **PMD 层 PS=1**，PTE 层不存在；1 GB 页对应 **PUD 层 PS=1**，PD/PT 都不存在。THP 由 `mm/huge_memory.c` 在缺页时尝试 `alloc_pages(HPAGE_PMD_ORDER)`，失败回退小页（`thp_fault_fallback`）；`khugepaged` 后台把已映射的 4 KB 页合并。THP 的坑很大，细节见 [存储层次与 CPU 缓存](../computer-fundamentals/storage-hierarchy-and-cache.md) 6.2：`mmap` 2 MB 只碰 1 字节也可能占 2 MB（RSS 虚高、容器 OOM）、缺页清零 2 MB 比 4 KB 慢 512 倍、`defrag=always` 同步 compaction、fork COW 粒度变大——**「大页一定更快」是错的**。

### 2.7 TLB 与 page walk

**结论**：TLB 缓存「虚拟页 → 物理页」的翻译，分 L1 dTLB/iTLB 与 L2 STLB；命中约 1 cycle，未命中走 page walk，最坏 4~5 次内存访问。**TLB 按「项」缓存，所以大页是扩大覆盖范围最直接的手段。**

| 场景 | 代价（量级） | 说明 |
| --- | --- | --- |
| TLB 命中 / STLB 命中 | ~1 cycle / 6~12 cycle | 一级/二级 TLB |
| page walk，页表项在 cache | 20~50 cycle | 常见情况 |
| page walk，页表项在 DRAM | 几百 cycle | 大工作集、随机访问 |
| TLB shootdown | 每核 µs 级 | 跨核 IPI，核多时线性放大 |

**机制/边界**：PCID/ASID 让进程切换不必全刷 TLB；`munmap`/`mprotect`/回收改 PTE 时，内核用 `mmu_gather` 累积范围，最后 `tlb_finish_mmu()` 一次性发 IPI（x86 `flush_tlb_mm_range()`）。**shootdown 是同步等待**：发起核要等所有目标核确认失效，目标核可能在关中断/自旋，延迟不可控——高频 `mprotect`/`munmap`（JIT、GC 卡表保护、内存池归还）会因此出现尾延迟，方向是减少映射变更、批量处理。虚拟化下 guest VA → guest PA → host PA（EPT/NPT）可能触发两次 walk，云上缺页更贵。

### 2.8 观察页表与大页

```bash
grep -E 'PageTables|AnonHugePages|HugePages' /proc/meminfo
grep -E 'VmPTE|VmRSS|VmSize' /proc/self/status
grep -E 'AnonHugePages|THPeligible|VmFlags' /proc/self/smaps_rollup
cat /sys/kernel/mm/transparent_hugepage/enabled
grep -E 'thp_fault_alloc|thp_fault_fallback|thp_split_page' /proc/vmstat
```

映射 1 GB 时：4 KB 页的 `VmPTE` 约 2 MB、`AnonHugePages` 为 0；2 MB THP 的 `VmPTE` 约 12 KB、`AnonHugePages` 约 1 GB。同一工作集下，1536 项 STLB 用 4 KB 页只覆盖约 6 MB，用 2 MB 页覆盖约 3 GB（推导见 [存储层次与 CPU 缓存](../computer-fundamentals/storage-hierarchy-and-cache.md) 6.1）。

---

## 3. 缺页异常：三类 fault 与内核处理

### 3.1 minor / major / invalid

**结论**：中文都叫「缺页」，内核眼里是三件事：**minor**（页在内存，只缺页表项）、**major**（页不在内存，要读磁盘/swap）、**invalid**（地址非法/权限不符，通常 `SIGSEGV`）；性能影响差三个数量级，排查必须分开看。

| 类型 | 触发例子 | 需要 I/O | 结果 | 计数 |
| --- | --- | --- | --- | --- |
| minor | 首次写匿名页、fork 后写 COW 页、读已在 page cache 的文件页 | 否（多数） | 分配/复用物理页，建 PTE | `pgfault - pgmajfault`、`ru_minflt` |
| major | 读文件不在 page cache、匿名页被换出后访问 | 是 | 读入后建 PTE | `pgmajfault`、`ru_majflt` |
| invalid | 空指针、越界、写只读段 | 否 | `SIGSEGV`/`SIGBUS` | 不计入 fault 统计 |

**机制/边界**：区分点是「**物理页是否已经在内存里**」，不是「有没有分配新页」——COW 后写一页是 minor（物理页已存在，只是复制），swap cache 命中也是 minor，只有真要发起块 I/O 才是 major。`pgfault` 是全部缺页，`pgmajfault` 只是需要 I/O 的部分；`/proc/pid/stat` 的 `min_flt`/`maj_flt` 是进程累计（子进程另有 `cmin_flt`/`cmaj_flt`），容器里读 `/proc/vmstat` 是宿主全局值，不能直接归因到本容器。

### 3.2 从硬件到内核

**结论**：缺页是**同步异常**，不是中断：x86 上硬件压错误码、把出错地址写入 CR2，进入 `exc_page_fault()`；内核判断用户态/内核态、地址是否在合法 VMA 内，再交给 `handle_mm_fault()` 补页表。

```mermaid
flowchart TD
    A["CPU 访存失败<br/>CR2 = 出错地址，压入 error code"] --> B["exc_page_fault<br/>handle_page_fault"]
    B --> C{"内核态访问？"}
    C -- 是 --> K["vmalloc fault / 内核 bug<br/>可能 oops"]
    C -- 否 --> D["do_user_addr_fault<br/>mmap_lock 或 per-VMA lock"]
    D --> E{"找到 VMA？"}
    E -- 否 --> S{"是栈增长？"}
    S -- 是 --> G1["expand_downwards<br/>扩栈 VMA"]
    S -- 否 --> SEG["SIGSEGV"]
    E -- 是 --> F["handle_mm_fault"]
    G1 --> F
    F --> H["__handle_mm_fault<br/>补齐 p4d/pud/pmd"]
    H --> I["handle_pte_fault<br/>按 PTE 状态分派"]
    I --> J["补页 / 换入 / COW / 建 PTE"]
    J --> L["返回 VM_FAULT_*，回到用户态重试"]
```

| 阶段 | 函数（6.12） | 做什么 |
| --- | --- | --- |
| 入口 | `arch/x86/mm/fault.c#exc_page_fault` | 保存错误码，调用 `handle_page_fault` |
| 用户态分派 | `arch/x86/mm/fault.c#do_user_addr_fault` | 取 `mmap_lock`（或 `lock_mm_and_find_vma()` 重试），查 VMA |
| 主入口 | `mm/memory.c#handle_mm_fault` | 处理 `FAULT_FLAG_*`，调用 `__handle_mm_fault` |
| 建中间层 | `mm/memory.c#__handle_mm_fault` | `p4d_alloc`/`pud_alloc`/`pmd_alloc` 按需分配页表页 |
| PTE 分派 | `mm/memory.c#handle_pte_fault` | 按 `pte_none`/swap entry/只读分派 |
| 匿名页 / 文件页 | `mm/memory.c#do_anonymous_page` / `#do_fault` | 分配零页；`do_read_fault`/`do_cow_fault`/`do_shared_fault` |
| 换入 / COW | `mm/memory.c#do_swap_page` / `#do_wp_page` | 从 swap 读回；独占复用，否则 `wp_page_copy` 复制 |

**边界**：`handle_mm_fault()` 返回 `VM_FAULT_RETRY` 表示「锁被释放、需要重试」，不是错误；缺页路径可能睡眠（分配、读盘），不能在原子上下文发生。

### 3.3 `handle_pte_fault` 的四个分支

**结论**：PTE 状态决定走哪条路：**不存在** → 匿名 `do_anonymous_page` 或文件 `do_fault`；**swap 项** → `do_swap_page`；**present 但只读且这次写** → `do_wp_page`；**present 但 PROT_NONE** → NUMA balancing 或 `SIGSEGV`。

| PTE 状态 | 条件 | 处理函数 | 关键动作 |
| --- | --- | --- | --- |
| none | 匿名 VMA 首次读写 | `do_anonymous_page` | 分配零页（`__GFP_ZERO`），`folio_add_new_anon_rmap`，加 inactive LRU |
| none | 文件 VMA 读 / 私有写 / 共享写 | `do_read_fault` / `do_cow_fault` / `do_shared_fault` | 查 page cache；复制到匿名页；调 `page_mkwrite` |
| swap entry | 匿名页在 swap | `do_swap_page` | 查 swap cache，必要时读盘 |
| present 只读 | 写 fault | `do_wp_page` | `mapcount==1` 复用，否则复制 |
| present PROT_NONE | 任意访问 | NUMA hint / `SIGSEGV` | `do_numa_page` 迁移或报错 |

**机制/边界**：**`MAP_SHARED | MAP_ANONYMOUS` 不是 `do_anonymous_page`**——背后是 tmpfs/shmem，走 `do_fault` → `shmem_fault`，所以计入 `Shmem`，也能 `msync`/`memfd` 共享。只读 fault 可映射全局零页，多进程共享，一写就 COW；`do_wp_page` 在 `folio_mapcount() == 1` 且无 KSM/swap cache 共享时直接 `wp_page_reuse()`，省一次复制。`do_fault_around()` 默认一次建 16 个相邻文件页的 PTE（64 KB），减少顺序读缺页，但可能读入用不到的页。

### 3.4 按需分页与栈自动增长

**结论**：`malloc`/`mmap` 只建 VMA，**不分配物理页**，首次读写才缺页分配；栈是特例，内核允许在 `[stack]` 下方**自动向下扩展**，但受 `RLIMIT_STACK`（默认 8 MB）和 guard gap（默认 256 页 = 1 MB）两道闸。

**机制/边界**：匿名 `mmap` → `mmap_region()` 建 VMA；`brk` → `do_brk_flags()` 扩堆；栈缺页时 `do_user_addr_fault()` 发现地址紧邻栈 VMA，调 `expand_stack()` → `mm/mmap.c#expand_downwards()`：检查 guard gap、`acct_stack_growth()` 检查 `RLIMIT_STACK`、`may_expand_vm()`，然后下移 `vma->vm_start`；超过限制 → `SIGSEGV`（`si_code=SEGV_MAPERR`）。栈增长是**懒**的，`ulimit -s` 改的是上限不是预分配；线程栈创建时预留虚拟地址（pthread 默认 8 MB，受 `RLIMIT_STACK` 约束，可用 `pthread_attr_setstacksize()` 调整；JVM `-Xss` 默认 1 MB，物理按需），所以「1000 线程 ≈ 8 GB 虚拟地址（JVM 约 1 GB）」但 RSS 可能小得多，见 [线程基础与生命周期](../backend/java/concurrency/thread-basics-and-lifecycle.md)。

### 3.5 文件映射缺页

**结论**：文件映射缺页先查 **page cache**：命中是 minor（只建 PTE），未命中才预读读盘，是 major。

| 手段 | 时机 | 效果 | 代价 |
| --- | --- | --- | --- |
| 默认按需 | 首次访问 | 成本分散，启动快 | 首次访问慢、抖动 |
| `MAP_POPULATE` | `mmap` 时 | 预建 PTE、预读 | `mmap` 变慢，可能读无用页 |
| `MADV_WILLNEED` | 访问前 | 异步预读进 page cache | 只读文件有效，不建 PTE |
| `MADV_DONTNEED` / `MADV_FREE` | 用完 | 丢 PTE/页或标记可回收 | 匿名页数据丢失；语义弱 |

**边界**：`mmap` 文件后若被 `truncate`，访问超出新 EOF 的页收 **`SIGBUS`**（不是 `SIGSEGV`）；`MAP_SHARED` 写不等于持久化，`msync` 才保证落盘。

### 3.6 测量缺页

**结论**：三个维度——进程累计（`getrusage()` 的 `ru_minflt`/`ru_majflt`、`/proc/pid/stat` 第 10/12 字段）、系统累计（`/proc/vmstat` 的 `pgfault`/`pgmajfault`）、事件采样（`perf stat -e page-faults,minor-faults,major-faults`）。

```c
// fault_demo.c：mmap 256 MiB，逐页触碰，观察 minor/major fault 与 RSS
#define _GNU_SOURCE
#include <stdio.h>
#include <string.h>
#include <sys/mman.h>
#include <sys/resource.h>
#include <unistd.h>

static void report(const char *tag) {
    struct rusage ru;
    getrusage(RUSAGE_SELF, &ru);
    FILE *f = fopen("/proc/self/status", "r");
    char line[256]; long rss = -1;
    while (f && fgets(line, sizeof line, f))
        if (!strncmp(line, "VmRSS:", 6)) { sscanf(line + 6, "%ld", &rss); break; }
    if (f) fclose(f);
    printf("%-10s minflt=%-7ld majflt=%-4ld VmRSS=%ld kB\n",
           tag, ru.ru_minflt, ru.ru_majflt, rss);
}

int main(void) {
    size_t len = 256UL << 20;                 /* 256 MiB */
    char *p = mmap(NULL, len, PROT_READ | PROT_WRITE,
                   MAP_PRIVATE | MAP_ANONYMOUS, -1, 0);
    if (p == MAP_FAILED) { perror("mmap"); return 1; }
    report("mmap 后");
    for (size_t i = 0; i < len; i += 4096) p[i] = 1;   /* 每页碰一个字节 */
    report("触碰后");
    printf("p[0]=%d\n", p[0]);
    munmap(p, len);
    return 0;
}
```

```bash
gcc -O0 fault_demo.c -o fault_demo && ./fault_demo
perf stat -e page-faults,minor-faults,major-faults ./fault_demo
```

**示例输出（示意）**：`mmap 后 minflt=12 majflt=0 VmRSS=1680 kB`；`触碰后 minflt=65548 majflt=0 VmRSS=263856 kB`。触碰 256 MiB / 4 KB = 65536 页后，minor fault 增加约 6.5 万、RSS 增加约 256 MiB、major fault 为 0；把 THP 设为 `always` 再跑，`minflt` 降到约 512，RSS 不变，`AnonHugePages` 接近 256 MB——**缺页次数变了，内存用量没变**。

**边界**：`perf stat` 的 `page-faults` 是软件事件，精度受采样影响；容器里 `perf` 可能因 `perf_event_paranoid` 不可用。

---

## 4. 进程地址空间、`mmap` 与 COW

### 4.1 布局

**结论**：x86-64 用户态从低到高是 text/rodata/data/bss、堆（`brk` 向上）、mmap 区（向下，含共享库、大块 `malloc`、文件映射）、栈（向下）、vDSO/vvar，最上面是内核空间；每个区域是独立 VMA，权限不同。

| 区域 | 内容 | 权限 | 典型大小 |
| --- | --- | --- | --- |
| text / rodata | 代码、PLT；常量、字符串、跳转表 | `r-xp`；`r--p` | 几百 KB~几十 MB |
| data / bss | 已初始化全局/静态；零初始化 | `rw-p` | KB~MB |
| heap | `malloc` 小对象 | `rw-p` | 按需增长 |
| mmap | 共享库、大块 `malloc`、文件 | `r-xp`/`rw-p`/`rw-s` | 可达 TB 级 |
| stack | 局部变量、返回地址 | `rw-p` | 默认 8 MB 上限 |
| vDSO / vvar | 快速系统调用代码；只读数据 | `r-xp` / `r--p` | 几页 |

段/符号/装载细节见 [编译、链接与装载](../computer-fundamentals/compile-link-load-and-runtime.md) 5.4；`/proc/self/maps` 可直接看到这些区间，`[heap]` 紧邻数据段末尾、`[stack]` 在高地址、`[vdso]` 是一小段可执行代码。

### 4.2 VMA：地址空间的区间树

**结论**：内核用 `vm_area_struct`（VMA）描述一段连续、权限相同的虚拟地址区间，一个进程的地址空间就是一组 VMA；6.1 起 VMA 索引从红黑树换成 **maple tree**，缓存局部性更好，也为 per-VMA lock 打基础。

| 字段 | 含义 | 与本文的关系 |
| --- | --- | --- |
| `vm_start`/`vm_end` | 区间边界 | 缺页时判断地址是否在 VMA 内 |
| `vm_flags` | `VM_READ/WRITE/EXEC/SHARED/MAYSHARE/GROWSDOWN/IO/...` | 决定 `do_fault` 走私有还是共享、栈是否可增长 |
| `vm_file` / `vm_pgoff` | 文件映射的 `struct file` 与文件内偏移 | 文件缺页、`msync`、`SIGBUS` |
| `vm_ops` | `fault`/`page_mkwrite`/`close` 回调 | shmem、设备、文件系统的定制缺页 |

**机制/边界**：`mmap` → `mm/mmap.c#do_mmap()` → `mmap_region()` 找空洞、合并相邻 VMA、建 `vm_area_struct`、插入 maple tree；`munmap` → `do_munmap()` → `unmap_region()` 拆 PTE、`tlb_finish_mmu()` 刷 TLB；`mprotect` 会拆/合并 VMA 并改 PTE 权限。VMA 数量受 `vm.max_map_count` 限制（默认 65530），大量小 `mmap`（JIT、分配器、内存数据库 segment）会撞上限报 `ENOMEM`，表现为「内存够却 mmap 失败」。

### 4.3 `brk` vs `mmap` 与 glibc `malloc`

**结论**：`brk` 只扩/缩堆顶，适合小对象、连续增长；`mmap` 建独立 VMA，适合大块、可独立归还；glibc `malloc` 默认以 **128 KB** 为界，小于阈值走 arena，大于阈值直接 `mmap`，`free` 时 `munmap` 立即归还。

| 维度 | `brk` | `mmap` |
| --- | --- | --- |
| 粒度 / 归还 | 连续堆顶，只能整体伸缩；`free` 后不一定还 OS | 独立 VMA，可单独 `munmap` |
| 开销 / 适用 | 一次 syscall 扩堆；大量小对象 | syscall + VMA + 缺页；大缓冲区、文件映射、线程栈 |

| 层 | 作用 | 关键参数 |
| --- | --- | --- |
| arena | 每线程尽量绑定一个，减少锁竞争；主 arena 用 `brk`，其余用 `mmap` 堆 | `M_ARENA_MAX`（默认 8 × 核数） |
| tcache | 每线程无锁缓存 | 64 bin，每 bin 默认 7 个 chunk |
| fastbin | 小块空闲链表 | `global_max_fast` 默认 128 B |
| small/large/unsorted | 按尺寸分 bin，支持合并 | — |
| mmap 阈值 | 超过直接 `mmap` | `M_MMAP_THRESHOLD` 默认 128 KB，动态上限 32 MB |

**机制/边界**：`free` 小对象通常只进 tcache/fastbin，**不归还 OS**，RSS 不降；只有 `malloc_trim()`、大块 `munmap` 或 `MADV_DONTNEED` 才还页——所以「free 了 RSS 不降」多数不是泄漏，是分配器缓存。tcache 让分配极快，也让堆内存滞留；`M_MMAP_THRESHOLD` 动态抬高会让更多内存留在堆里，看真实占用用 `mallinfo2()` 或 `smaps` 的 `Heap`/`Private_Dirty`，不要只看 `free`。

### 4.4 匿名 vs 文件、共享 vs 私有

**结论**：`mmap` 的两个正交维度决定「背后是什么」和「改动是否可见」：**匿名**背后是零页/swap，**文件**背后是 page cache；**`MAP_SHARED`** 的改动对其他映射者可见并回写文件，**`MAP_PRIVATE`** 的改动触发 COW，只对当前进程可见。

| 组合 | 背后对象 | 写时行为 | 典型用途 |
| --- | --- | --- | --- |
| `MAP_PRIVATE` + `MAP_ANONYMOUS` | 匿名页（零页起步） | 分配新页，不共享 | `malloc` 大块、线程栈 |
| `MAP_SHARED` + `MAP_ANONYMOUS` | tmpfs/shmem | 直接写共享页 | 进程间共享内存、`memfd` |
| `MAP_PRIVATE` + 文件 | page cache + COW | 首次写复制到匿名页 | 加载可执行文件、只读映射 |
| `MAP_SHARED` + 文件 | page cache | 直接改 page cache，`msync` 回写 | 数据库 mmap、共享库数据段 |

下面把「私有匿名 + fork COW」跑一遍（子进程全量写会复制全部页，只写一页则只复制一页）：

```c
// cow_demo.c：64 MiB 匿名内存，fork 后子进程全量写，观察 Private_Dirty
#define _GNU_SOURCE
#include <stdio.h>
#include <string.h>
#include <sys/mman.h>
#include <sys/wait.h>
#include <unistd.h>

static long field_kb(const char *key) {
    FILE *f = fopen("/proc/self/smaps_rollup", "r");
    char line[256]; long v = -1;
    while (f && fgets(line, sizeof line, f))
        if (!strncmp(line, key, strlen(key))) { sscanf(line + strlen(key), "%ld", &v); break; }
    if (f) fclose(f);
    return v;
}

int main(void) {
    size_t len = 64UL << 20;
    char *p = mmap(NULL, len, PROT_READ | PROT_WRITE,
                   MAP_PRIVATE | MAP_ANONYMOUS, -1, 0);
    if (p == MAP_FAILED) { perror("mmap"); return 1; }
    memset(p, 1, len);                        /* 全量触碰，建立 64 MiB 物理页 */
    printf("父 before fork: Private_Dirty=%ld kB Rss=%ld kB\n",
           field_kb("Private_Dirty:"), field_kb("Rss:"));
    pid_t pid = fork();
    if (pid == 0) {
        memset(p, 2, len);                    /* 子进程全量写 → 每页一次 COW */
        printf("子 after  write: Private_Dirty=%ld kB Rss=%ld kB\n",
               field_kb("Private_Dirty:"), field_kb("Rss:"));
        _exit(0);
    }
    waitpid(pid, NULL, 0);
    printf("父 after  wait : Private_Dirty=%ld kB Rss=%ld kB\n",
           field_kb("Private_Dirty:"), field_kb("Rss:"));
    return 0;
}
```

**示例输出（示意）**：fork 前父进程、子进程写后、父进程 wait 后三个时刻的 `Private_Dirty` 都是 64 MiB（`65536 kB`，`Rss` 同为 `65536 kB`）——`fork` 不复制物理页，父子共享 64 MiB；子进程全量写后父子各有 64 MiB 私有脏页，系统物理占用翻倍到 128 MiB；子进程只写 1 页则只多 4 KB。换成 `Pss` 看，fork 后每个进程的 PSS 减半（共享页均摊），这就是 PSS 比 RSS 更接近真实占用的原因。

### 4.5 `fork` 与 COW

**结论**：`fork` 复制的是**页表**（`copy_page_range()`），PTE 全部去掉写权限，父子共享物理页；任何一方写都触发 COW 缺页——**fork 成本与映射大小成正比（页表复制），COW 成本与「写了多少页」成正比**。机制细节见 [进程、线程与 CPU 调度](process-thread-and-scheduling.md) §3.4。

**机制/边界**：`kernel/fork.c#dup_mmap()` 遍历父 VMA，`copy_page_range()` 复制 PTE 并 `pte_wrprotect()`，父子 rmap 指向同一 folio；写 → `do_wp_page()`，`mapcount==1` 则 `wp_page_reuse()`，否则 `wp_page_copy()` 分配新页、复制、改 PTE、旧页 `mapcount--`，归零才释放。页表复制量级：1 GB 映射 ≈ 262144 个 PTE × 8 B ≈ 2 MB 页表，20 GB 的 Redis ≈ 42 MB 页表，fork 阻塞几十 ms（`latest_fork_usec`）。三个坑：**RSS 会骗人**（fork 后父子 RSS 都含共享页，两个 64 MB 进程 RSS 之和 128 MB，物理可能只有 64 MB，看 PSS）；**COW 不免费**（写多读少的 fork 如 Redis BGSAVE、Python 多进程会因复制导致内存翻倍甚至 OOM，THP 把粒度放大到 2 MB，Redis 因此建议关 THP）；**`vfork`/`posix_spawn`** 不复制页表，只适合「立刻 exec」。

---

## 5. 物理页分配：伙伴系统、slab 与碎片

### 5.1 伙伴系统

**结论**：物理页由**伙伴系统**管理：空闲页按 2^order 分组成链表，分配时从足够大的阶取块、不断二分；释放时与「伙伴」合并——它是所有物理页分配的底座，也是「大页/大块分配失败」的根源。

| 概念 | 含义 |
| --- | --- |
| order（阶） | 块大小 = 2^order 个页；order 0 = 4 KB |
| `MAX_PAGE_ORDER` | 最大阶，x86-64 为 10（4 MB）；`CONFIG_ARCH_FORCE_MAX_ORDER` 未设置时默认 10（其值即最大阶；旧名 `CONFIG_FORCE_MAX_ZONEORDER` 取值为最大阶 + 1） |
| 迁移类型 | `UNMOVABLE`/`MOVABLE`/`RECLAIMABLE`/`CMA`/`ISOLATE`，按可移动性分列表 |
| pageblock | 2^(`MAX_PAGE_ORDER-1`) 页 = 2 MB，迁移类型的最小单位 |

**机制/边界**：`mm/page_alloc.c` 的 `__alloc_pages_noprof()`（6.10 起主函数带 `_noprof` 后缀，外层 `alloc_pages()` 宏做 profiling 包装）依次尝试：快速路径 `rmqueue()` → 唤醒 `kswapd` → 直接回收 → compaction → 重试，最后才 OOM；`/proc/buddyinfo` 按 zone 打印各阶空闲块数。它只保证「2^order 个**连续**物理页」，碎片化后高阶分配失败——数据库/THP 需要 2 MB 连续页，长期运行的机器往往 `order-9` 为空，即「内存够但大页分配失败」。

### 5.2 slab/SLUB

**结论**：内核对象（`task_struct`、`dentry`、`inode`、skb）远小于一页，用 **slab 分配器**按类型缓存；Linux 默认 **SLUB**，每个 `kmem_cache` 管理若干 slab 页，按 CPU 维护 freelist，分配/释放接近无锁。

| 维度 | SLUB（默认） | 说明 |
| --- | --- | --- |
| 缓存 | 每对象类型一个 `kmem_cache`，另有 `kmalloc-8`~`kmalloc-8k` | `/proc/slabinfo` |
| 并发 | per-CPU freelist，减少锁 | `slab_nomerge`、`slub_cpu_partial` |
| 碎片 / 可回收性 | 对象按尺寸类对齐（`kmalloc-96` 分配 65 B 浪费 31 B）；`dentry`/`inode` 可回收（`SReclaimable`），其余不可（`SUnreclaim`） | `drop_caches`、`slabtop` |

**机制/边界**：`kmem_cache_alloc()` 从当前 CPU freelist 取对象，空时从 partial slab 取，再空则向伙伴系统要新页；`/proc/meminfo` 的 `Slab` = `SReclaimable + SUnreclaim`，`SUnreclaim` 持续上涨且某对象在 `slabtop` 中排前列，通常是内核对象泄漏（dentry、socket、`kmalloc`）。内部碎片是设计代价，`slabinfo` 的 `objperslab` 能看浪费比例。

### 5.3 外部碎片、迁移类型与 compaction

**结论**：**内部碎片**是「分配单元大于请求」（slab 对齐、2 MB 大页）；**外部碎片**是「总空闲够、但没有足够大的连续块」。伙伴系统用**迁移类型**把可移动页（匿名页、page cache）与不可移动页（内核对象、页表、DMA）分到不同 pageblock，避免交错；compaction 则**搬家**——把低地址已占用页迁到高地址空闲页，腾出连续块。

| 触发 | 路径 | 特点 |
| --- | --- | --- |
| 异步 | `kcompactd` 周期性扫描 | 不影响分配延迟，但占 CPU |
| 同步 | `__alloc_pages_slowpath()` 中 `try_to_compact_pages()` | 分配线程阻塞，延迟尖刺 |
| 主动 / THP | `echo 1 > /proc/sys/vm/compact_memory`、`MADV_COLLAPSE`（6.1+） | 手动整理 / 应用指定区域立即合并 |

**机制/边界**：`/proc/pagetypeinfo` 直接显示各阶各迁移类型的空闲页，`/proc/buddyinfo` 显示各阶总数，`/sys/kernel/debug/extfrag/extfrag_index` 给出「某阶分配失败概率」的估计（需 debugfs）。迁移类型只能降低交错、不能消除：内核对象、页表、DMA 天然不可移动，长期运行后 pageblock 仍会被污染；compaction 的收益是连续页，代价是 CPU + 延迟（迁移要改 PTE、刷 TLB），关键计数为 `compact_stall`/`compact_fail`/`compact_success`/`thp_fault_fallback`。`compact_unevictable_allowed=0` 时 mlock 页不可迁移，THP 成功率下降；`sysctl_compaction_proactiveness`（6.1+，默认 20）调高会用更多 CPU 换更高大页成功率。

### 5.4 NUMA：node、zone 与 zonelist

**结论**：多 socket 机器上，每个 CPU 有本地内存节点（node），node 内再分 zone（`DMA`/`DMA32`/`NORMAL`/`MOVABLE`）；分配默认「本地优先」，不足才按 **zonelist** 回退到远端，**首次触碰决定页落在哪个 node**。

| 概念 | 含义 | 观察 |
| --- | --- | --- |
| node | 一个内存控制器 + 本地 CPU 组 | `numactl -H`、`/sys/devices/system/node/` |
| zone / zonelist | node 内的地址范围；回退顺序：本地各 zone → 远端各 zone | `/proc/zoneinfo` |
| first-touch | 第一次写该页的 CPU 决定 node | 初始化线程绑核很重要 |
| NUMA balancing | 周期性扫描、把热页迁到访问它的 node | `/proc/vmstat` 的 `numa_*` |

**机制/边界**：`alloc_pages()` 带 `GFP_THISNODE` 只在本 node 分配，否则走 zonelist；水位是**每 zone** 独立计算的，所以「整机 free 很多但某 zone 低于 min」也会触发回收。NUMA balancing 默认开启（`kernel.numa_balancing=1`）：扫描周期在 `numa_balancing_scan_period_min_ms`（默认 1 s）与 `numa_balancing_scan_period_max_ms`（默认 60 s）之间按任务规模自适应，每轮扫描 `numa_balancing_scan_size_mb`（默认 256 MB）范围内的页，把 PTE 短暂标成 PROT_NONE；随后访问触发 hint fault，内核据此判断页是否在本地、要不要迁移。观测看 `/proc/vmstat`：`numa_pte_updates` 是扫描改写的 PTE 数（256 MB / 4 KB ≈ 6.5 万/轮）、`numa_hint_faults` 是真正被访问到的页数（`numa_hint_faults_local` 表示页已在本地）、`numa_pages_migrated` 是实际迁移的页数，通常远小于前两者。云上 vNUMA 可能不可见或与物理拓扑不符；容器 `cpuset` 限制后内存分配也受 `mems` 约束；远端延迟约本地 1.3~2 倍、带宽减半，详见 [存储层次与 CPU 缓存](../computer-fundamentals/storage-hierarchy-and-cache.md) 8.4。

### 5.5 THP 与 HugeTLB

**结论**：THP 是「自动的大页」：缺页时尝试 2 MB，失败回退 4 KB，`khugepaged` 后台合并；HugeTLB 是「预留的大页池」：启动时划走，不会被拆分、不会 swap，分配确定性高但灵活性差。**两者解决的是 TLB 覆盖与页表开销，不是「内存不够」。**

| 维度 | THP | HugeTLB |
| --- | --- | --- |
| 分配 / 失败 | 自动，缺页/后台合并；失败回退 4 KB | 预留池 `vm.nr_hugepages`；失败 `ENOMEM` |
| swap | 可换出（可能拆分） | 不可 swap |
| 碎片影响 / 适用 | 受 compaction 影响；通用匿名内存 | 启动时就要有连续页；数据库 buffer pool、DPDK、JVM 大堆 |

**机制/边界**：THP 全局开关 `/sys/kernel/mm/transparent_hugepage/enabled`（`always`/`madvise`/`never`）、`defrag`（`always`/`defer`/`defer+madvise`/`madvise`/`never`）；mTHP（6.7+）按尺寸开关 `/sys/kernel/mm/transparent_hugepage/hugepages-64kB/enabled`（`always`/`madvise`/`never`/`inherit`），**默认 PMD 尺寸是 `inherit`，其他尺寸是 `never`**。THP 收益在「大工作集 + 随机访问 + TLB 受限」，代价在「小对象浪费、清零停顿、compaction 抖动、fork COW 放大」——Redis 关 THP、JVM 谨慎开、数据库用 HugeTLB，都是按这个权衡做的选择。

---

## 6. 页面回收：LRU、水位与 PSI

### 6.1 五条 LRU 链表：Clock（二次机会）

**结论**：可回收页放在 **5 条 LRU 链表**：`inactive_anon`、`active_anon`、`inactive_file`、`active_file`、`unevictable`；新页进 inactive，再次访问（accessed 位）晋升 active，回收从 inactive 尾部开始，active 太长时把「最近没访问」的降回 inactive。

```mermaid
flowchart LR
    subgraph FILE["文件页：可直接丢弃，脏页需回写"]
        FI["inactive_file"] -->|"第二次访问"| FA["active_file"]
        FA -->|"扫描时 accessed=0"| FI
        FI -->|"干净页直接释放<br/>脏页回写后释放"| FREE["空闲页"]
    end
    subgraph ANON["匿名页：必须有 swap 才能回收"]
        AI["inactive_anon"] -->|"第二次访问"| AA["active_anon"]
        AA -->|"扫描时 accessed=0"| AI
        AI -->|"分配 swap slot<br/>写出后释放"| FREE
    end
    KSW["kswapd / direct reclaim"] -.->|"从 inactive 尾部扫描"| FI
    KSW -.-> AI
    UL["unevictable<br/>（mlock / ramfs）"] -.->|"不参与回收"| FREE
```

| 链表 | 内容 | 回收顺序 | 备注 |
| --- | --- | --- | --- |
| `inactive_file` / `active_file` | 文件页，未被/已被二次访问 | 优先 / 需先降级 | 干净页零成本丢弃；active 需先降级 |
| `inactive_anon` / `active_anon` | 匿名页，未被/已被二次访问 | 有 swap 时 / 需先降级 | 需写 swap；active 需先降级 |
| `unevictable` | `mlock`、ramfs、`VM_LOCKED` | 不回收 | `Mlocked` 计数 |

**机制/边界**：`folio_add_lru()` 把新页加 inactive，`folio_mark_accessed()` 在第二次访问时晋升 active，`shrink_active_list()` 扫描 active、`folio_check_references()` 读 PTE accessed 位，未被引用的降回 inactive——这套「active/inactive + accessed 位」本质是**二次机会**，不是精确 LRU。`unevictable` 页会锁住内存：`mlock` 过多、`ramfs` 文件都会让可回收内存变少，最终 OOM。

### 6.2 Clock（二次机会）与工作集

**结论**：精确 LRU 需要每次访问都移动链表节点，成本太高，内核用 **accessed 位 + active/inactive 两级**近似；它能抵抗「一次性扫描」——顺序读大文件时页只被访问一次，留在 inactive 很快被回收，不会挤掉热页；但**周期性扫描**（工作集刚好大于内存）仍会抖动。

| 机制 | 作用 | 代价 |
| --- | --- | --- |
| accessed 位 | 硬件置位，扫描时判断「最近是否访问」 | 需遍历 PTE，TLB 开销 |
| active/inactive | 两级近似 LRU，减少链表操作 | 粒度粗，可能误判 |
| refault 检测 / refault distance | 页被回收后很快又被读回，估计工作集是否不足 | `workingset_refault_*`；只对文件页较准 |
| MGLRU | 多代 + 页表批量扫描 + Bloom filter | 6.1+，配置/发行版相关 |

**机制/边界**：6.1 合并的 **Multi-Gen LRU** 把 LRU 改成「多代」：新页进最年轻代，回收时逐代老化，通过**页表遍历批量清除 accessed 位**、用 **Bloom filter** 跳过明显冷的页，减少 rmap 遍历；运行时开关 `/sys/kernel/mm/lru_gen/enabled`（位掩码，`0x0007` 全开），`min_ttl_ms` 可防工作集被过早回收（设太大可能 OOM）。是否默认开启取决于 `CONFIG_LRU_GEN_ENABLED` 与发行版，用前 `cat /sys/kernel/mm/lru_gen/enabled` 确认；MGLRU 不是「没有抖动」，对 `mlock`、特殊映射的行为与传统 LRU 不同，排查前先确认用的是哪套，否则 `pgscan/pgsteal` 口径对不上。

### 6.3 水位：kswapd 与直接回收

**结论**：每个 zone 有三个水位 **min/low/high**：空闲页降到 **low** → 唤醒 `kswapd` 异步回收；降到 **min** → 分配线程**直接回收**（同步阻塞）；回到 **high** → `kswapd` 睡眠。直接回收是延迟毛刺的主要来源，`allocstall_*` 计数就是它。

```mermaid
flowchart TD
    A["空闲页 > high"] -->|"正常分配"| OK["分配成功"]
    A -->|"降到 low"| B["唤醒 kswapd<br/>异步回收至 high"]
    B --> C{"回收跟得上？"}
    C -- 是 --> OK
    C -- 否 --> D["空闲页降到 min"]
    D --> E["分配线程直接回收<br/>同步、可能阻塞"]
    E --> F{"回收出足够页？"}
    F -- 是 --> OK
    F -- 否 --> G["compaction / 重试"]
    G --> H{"仍失败？"}
    H -- 是 --> OOM["OOM killer"]
```

**机制/边界**：水位由 `min_free_kbytes` 与 `watermark_scale_factor`（默认 10，即间距约 0.1% 内存）推导，`watermark_boost_factor` 在碎片化时临时抬高水位；`kswapd` 是**每 node 一个**内核线程，`balance_pgdat()` 循环回收直到 high 或重试次数用尽。`min_free_kbytes` 太低会在高负载下死锁，太高会「一上来就 OOM」；`watermark_scale_factor` 调大让 `kswapd` 更早介入、减少直接回收，但增加后台扫描 CPU——容器里这些是宿主全局参数。

### 6.4 回收什么：file vs anon 与 swappiness

**结论**：文件页回收**不需要 swap**（干净页直接丢，脏页回写）；匿名页回收**必须**有 swap 或 zswap/zram。`vm.swappiness`（0~200，默认 60）控制「相对倾向于回收匿名页还是文件页」：越高越愿意 swap，越低越倾向丢 page cache。

| 页类型 | 回收步骤 | 失败原因 |
| --- | --- | --- |
| 干净 / 脏文件页 | 从 page cache 摘除；`pageout()` 回写后释放 | 被 `mlock`、正在写回、`dirty_ratio` 限流 |
| 匿名页（有 swap） | 分配 swap slot → `try_to_unmap` → 写 swap | swap 满、swap 慢 |
| 匿名页（无 swap）/ shmem | **不可回收**（shmem 有 swap 时可换出） | 只能 OOM |

**机制/边界**：`mm/vmscan.c#shrink_folio_list()` 是核心：`try_to_unmap()` 拆 PTE（需要 rmap 找到所有映射），文件页走 `pageout()`，匿名页走 `add_to_swap()` + `swap_writepage()`；`get_scan_count()` 按 swappiness、最近扫描成功率、inactive 比例决定 anon/file 配额。脏页回写受 `dirty_ratio`（默认 20%）/`dirty_background_ratio`（默认 10%）限制，写回拥塞时进程被 `balance_dirty_pages()` 限流——**表现为「内存压力变成写延迟」**。`swappiness=0` 不等于禁用 swap：5.8 起语义是「free + file 页低于 high 水位前不主动换出」，极端情况仍会 swap 以避免 OOM；无 swap 的容器里匿名页不可回收，`memory.max` 一到就 OOM。

### 6.5 PSI：比 free 更早看到「卡顿」

**结论**：**PSI（Pressure Stall Information）** 统计「因内存/CPU/IO 等待而 stall 的时间比例」，比「free 还剩多少」更接近用户体验：`some` 表示「至少一个任务在等内存」，`full` 表示「所有非 idle 任务都在等」；cgroup v2 的 `memory.pressure` 是同一指标。

```text
$ cat /proc/pressure/memory
some avg10=0.42 avg60=0.18 avg300=0.05 total=12345678
full avg10=0.10 avg60=0.03 avg300=0.01 total=2345678
```

| 指标 | 含义 | 用法 |
| --- | --- | --- |
| `some` / `full` | 有任务 stall / 所有非 idle 任务都 stall 的时间占比 | >5% 明显受影响；>1% 通常回收/换入跟不上 |
| `avg10/60/300` / `total` | 指数平均 / 累计微秒 | 看趋势，不看单点；算区间增量 |

**机制/边界**：PSI 在调度器的「任务等待」路径埋点（`psi_memstall_enter/leave`），按 cgroup 聚合，`systemd-oomd`、Kubernetes eviction 都可以基于 PSI 而不是 free 百分比。它需要 `CONFIG_PSI`（主流发行版默认开）；`full` 在只有单个任务时与 `some` 接近，容器里 `memory.pressure` 只反映本 cgroup。

---

## 7. swap、overcommit 与 OOM

### 7.1 swap

**结论**：swap 把「暂时不用的匿名页」写到磁盘/zram，腾出物理页给热数据；它扩大了可用内存，但**换入是同步 I/O**（一次 swap-in 几十 µs~几 ms），抖动远大于缺页。

| 形态 | 机制 | 优点 | 代价 |
| --- | --- | --- | --- |
| swap 分区/文件 | 块设备上的 swap slot | 简单、容量大 | I/O 延迟、磨损 |
| zram / zswap | 压缩内存块设备 / 换出前先压缩放内存 | 无磁盘 I/O 或减少磁盘写 | CPU 压缩/解压、占内存 |
| swapfile | 文件形式 | 灵活扩缩 | 碎片、部分文件系统限制 |

**机制/边界**：换出时 `add_to_swap()` 分配 swap slot，`try_to_unmap()` 拆 PTE，PTE 变成 **swap entry**（编码 slot + offset）；换入时 `do_swap_page()` 查 **swap cache**，未命中则 `swap_read_folio()` 读回，可能触发 swap readahead；`/proc/vmstat` 的 `pswpin`/`pswpout` 是页数，`/proc/swaps` 看使用量。swap 不是免费内存：换入换出放大 I/O，SSD 上 4 KB 随机写有写放大，`swappiness` 调高可能让热页被换出反而更慢；容器 `memory.swap.max=0` 可禁用 swap（更早 OOM 但延迟可控）。

### 7.2 overcommit：三种策略与 CommitLimit

**结论**：`vm.overcommit_memory` 决定申请虚拟内存时内核是否认真核算：**0 = 启发式**（默认，拒绝明显超额）、**1 = 总是允许**（直到真的用完，靠 OOM）、**2 = 严格记账**（`Committed_AS` 不能超过 `CommitLimit`，否则申请直接失败）。

| 模式 | 值 | 行为 | 适用 |
| --- | --- | --- | --- |
| 启发式 | 0 | 按 `totalram + swap` 估算，拒绝明显不可能 | 通用默认 |
| 总是允许 | 1 | 不检查，申请成功，触碰时 OOM | Redis（官方建议）、超配环境 |
| 严格记账 | 2 | `Committed_AS + 请求 > CommitLimit` → `ENOMEM` | 要求「申请即保证」 |

```text
CommitLimit = (物理内存 - 预留大页) × overcommit_ratio / 100 + swap
Committed_AS = 所有进程已申请（不一定已触碰）的地址空间之和
```

**机制/边界**：`mm/util.c#__vm_enough_memory()`（旧版本在 `mm/mmap.c`）按模式判断；模式 2 下 `mmap`/`brk` 累计 `Committed_AS`，超过 `CommitLimit` 返回 `ENOMEM`，模式 0 只用 `totalram + swap` 做上界粗判：请求页数超过 `totalram_pages() + total_swap_pages` 即 `ENOMEM`，不再统计 free/可回收页。模式 2 会让 **`fork` 失败**：Redis BGSAVE 需要 fork，严格记账下子进程的地址空间预留可能被拒绝，所以 Redis 官方建议 `vm.overcommit_memory=1`；模式 1 把风险推到「触碰时 OOM」，容器里表现为「申请成功、写入被杀」——两种都不是「安全」的，只是失败时机不同。

### 7.3 OOM：从分配失败到杀进程

**结论**：OOM 发生在「直接回收 + compaction 都救不了」时：`out_of_memory()` 选进程，`SIGKILL` 整个线程组，`oom_reaper` 异步收割地址空间；memcg 超 `memory.max` 走同一套逻辑，但范围限于该 cgroup。

```mermaid
flowchart TD
    A["分配失败：直接回收无进展<br/>或 memcg 超 memory.max"] --> B["out_of_memory()"]
    B --> C{"panic_on_oom？"}
    C -- "1 或 2" --> P["panic"]
    C -- 0 --> D["constrained_alloc<br/>cpuset / mempolicy / memcg 约束"]
    D --> E["select_bad_process<br/>遍历任务，oom_badness 打分"]
    E --> F["dump_header<br/>打印内存状态与任务表"]
    F --> G["oom_kill_process<br/>SIGKILL 整个线程组"]
    G --> H["mark_oom_victim<br/>queue_oom_reaper"]
    H --> I["oom_reaper 异步收割<br/>尽快释放地址空间"]
```

| 步骤 | 函数（6.12） | 说明 |
| --- | --- | --- |
| 入口 | `mm/oom_kill.c#out_of_memory` | 检查 `oom_killer_disabled`、`constrained_alloc`、panic 策略 |
| 打分 / 选择 | `mm/oom_kill.c#oom_badness`、`#select_bad_process` | rss + swap + 页表；跳过 `-1000`、内核线程 |
| 打印 / 杀死 / 收割 | `#dump_header`、`#oom_kill_process`、`#oom_reaper` | 任务表；SIGKILL 线程组；异步 `reap_task_mm()` |
| memcg 入口 | `mm/memcontrol.c#mem_cgroup_out_of_memory` | 由 `try_charge()` 失败触发 |

**边界**：OOM killer 杀的是「打分最高」的进程，不一定是「真凶」；`oom_score_adj=-1000` 可让关键进程免疫，但如果所有进程都免疫，内核会 panic 或杀触发者；`oom_kill_allocating_task=1` 可跳过全表扫描、直接杀触发者。

### 7.4 `oom_badness`：分数怎么算

**结论**：6.12 的 `oom_badness()` 以「进程占用的可回收内存比例」为基线：`points = rss + swapents + 页表页数`，再把 `oom_score_adj` 按 `totalpages / 1000` 缩放后加上去；`oom_score_adj == -1000` 直接返回 `LONG_MIN`，等于「永不杀」。

```c
/* mm/oom_kill.c#oom_badness()（6.12，节选） */
adj = (long)p->signal->oom_score_adj;
if (adj == OOM_SCORE_ADJ_MIN ||          /* -1000：免疫 */
    test_bit(MMF_OOM_SKIP, &p->mm->flags) ||
    in_vfork(p)) {
    task_unlock(p);
    return LONG_MIN;
}

/* 基线：rss + swap + 页表，按页计 */
points = get_mm_rss(p->mm) + get_mm_counter(p->mm, MM_SWAPENTS) +
         mm_pgtables_bytes(p->mm) / PAGE_SIZE;
task_unlock(p);

/* 归一化到 oom_score_adj 的单位后相加 */
adj *= totalpages / 1000;
points += adj;

return points;
```

| 量 | 含义 | 影响 |
| --- | --- | --- |
| `rss` / `swapents` / `pgtables/PAGE_SIZE` | 常驻页 / 换出页 / 页表页 | 越大越容易被杀；换出多也算「占用」；大地址空间服务加分 |
| `oom_score_adj` | -1000~1000 | 加法偏置：+500 约等于「允许别人多用 50%」 |

**机制/边界**：`/proc/pid/oom_score` 把原始分值按 `× 1000 / totalpages` 归一到 0~1000 展示（`fs/proc/base.c#oom_score_show`），与 `oom_score_adj` 不是一个量纲。分数不含 page cache（除非映射进 RSS），所以「读文件把缓存吃满」的进程不会因此被杀；反过来 `mmap` 大文件的进程 RSS 高，容易被误杀。

### 7.5 memcg OOM：容器内存限制

**结论**：cgroup v2 的 `memory.max` 是容器内存硬上限，计入 **anon + page cache + 内核内存（slab、页表、socket）**；超过时先在 cgroup 内回收，回收不动就触发 **memcg OOM**，只杀本 cgroup 的进程；`memory.high` 是软上限（限流不杀），`memory.low`/`memory.min` 是保护。

| 文件 | 含义 | 行为 |
| --- | --- | --- |
| `memory.max` / `memory.high` | 硬上限 / 软上限 | 超限 → 回收 → OOM；超限 → 限流 + 回收，不 OOM |
| `memory.low` / `memory.min` | 最佳努力 / 硬保护 | 回收时尽量不碰 |
| `memory.swap.max` / `memory.oom.group` | swap 上限 / OOM 杀整组 | 0 = 禁用 swap；1 = 整组杀 |
| `memory.events` / `memory.stat` | 事件计数 / 明细 | `low/high/max/oom/oom_kill/oom_group_kill`；`anon/file/slab/...`、`pgfault/pgmajfault` |

**机制/边界**：分配页时 `try_charge()` 记到所属 memcg；超 `memory.max` → `mem_cgroup_out_of_memory()` → `out_of_memory()`（`oc->memcg` 非空）；`memory.high` 超限走 `mem_cgroup_handle_over_high()`，先回收再让任务睡眠限流（`reclaim_throttle`），所以表现为「变慢」而不是「被杀」。**page cache 计入容器内存**，所以「容器内存满了但 JVM 堆没满」很常见：文件读写、日志、镜像层都占 `file`；`memory.stat` 的 `file` 与 `anon` 比例是第一步判断，`memory.events` 的 `oom_kill` 增长说明真的被杀过。

### 7.6 读一条 OOM 日志

```text
[12345.678901] java invoked oom-killer: gfp_mask=0x140cca, order=0, oom_score_adj=0
[12345.678904] Mem-Info:
[12345.678904] active_anon:1048576 inactive_anon:262144 active_file:131072 inactive_file:65536
               slab_reclaimable:32768 slab_unreclaimable:16384 pagetables:9216 free:8192
[12345.678906] oom-kill:constraint=CONSTRAINT_MEMCG,nodemask=(null),cpuset=/,
               mems_allowed=0,oom_memcg=/kubepods/burstable/pod-abc,
               task_memcg=/kubepods/burstable/pod-abc,task=java,pid=4242,uid=1000
[12345.678907] Memory cgroup out of memory: Killed process 4242 (java)
               total-vm:8388608kB, anon-rss:4194304kB, file-rss:0kB,
               shmem-rss:0kB, UID:1000 pgtables:9216kB oom_score_adj:0
[12345.678908] oom_reaper: reaped process 4242 (java), now anon-rss:0kB, file-rss:0kB
```

| 行 | 读什么 | 判断 |
| --- | --- | --- |
| `invoked oom-killer` | 谁触发的分配、`order`、`gfp_mask` | `order` 大 = 高阶分配失败 |
| `Mem-Info` | anon/file/slab/free 比例 | anon 高 = 真用内存；file 高 = page cache 可回收 |
| `oom-kill:constraint=` | `CONSTRAINT_MEMCG` vs `CONSTRAINT_NONE` | MEMCG = 容器限额；NONE = 全局 |
| `oom_memcg` / `task_memcg` | 限额 cgroup 与进程所属 cgroup | 两者不同 = 「替别人背锅」 |
| `Killed process ... anon-rss` / `pgtables` | 进程真实占用 / 页表占用 | 与 `total-vm` 对比看虚拟/实际差距 |

**边界**：字段随版本略有差异（`pgtables` 较新）；`constraint=` 还可能取 `CONSTRAINT_CPUSET`、`CONSTRAINT_MEMORY_POLICY`；看到 `Killed process` 不一定代表泄漏，可能只是限额太小或 page cache 太多。

---

## 8. 边界与代价

| 边界 | 机制 | 代价/表现 | 应对 |
| --- | --- | --- | --- |
| `mmap` 不是零成本 | syscall + VMA + 页表 + 缺页 + shootdown | 每次几 µs~几十 µs；高频小块映射拖垮吞吐 | 池化/复用、批量映射 |
| 缺页抖动 | 每页一次 minor fault（1~3 µs） | 1 GB 约 26 万次，累计 0.3~0.8 s；多线程争 `mmap_lock` | 预分配、`MAP_POPULATE`、per-VMA lock |
| THP 尾延迟 / 放大 | 清零 2 MB、同步 compaction、`khugepaged`；只碰 1 字节也占 2 MB | 单次缺页几百 µs、停顿 ms 级；RSS 虚高、容器 OOM | `madvise` + 热区 `MADV_HUGEPAGE`；关闭或按尺寸开 mTHP |
| swap on SSD | 换入随机 4 KB 读、换出写放大 | 20~200 µs/页，抖动时几十 ms | 延迟敏感服务禁用或只用 zram |
| overcommit | 申请成功、触碰 OOM（模式 1）；或 fork 失败（模式 2） | 「无故被杀」或「启动失败」 | 限额 + PSI 监控 + 早失败 |
| COW 放大 | fork 后写触发复制，最坏翻倍 | Redis BGSAVE、Python 多进程 | 预留内存、控制写入、关 THP |
| LRU 误判 | 一次性扫描/工作集略大于内存 | 热页被回收、refault 抖动 | MGLRU、`min_ttl_ms`、`mlock` 热页 |
| page cache 计入 cgroup | `memory.max` 含 file/slab | 「堆没满却 OOM」 | 看 `memory.stat` 的 file/anon |

**结论**：这些边界没有「全部消除」的方案，只有「把成本放到可观测、可接受的位置」；判断标准不是「有没有代价」，而是「代价是否落在 SLO 之外」。

---

## 9. 排查手册

### 9.1 口径：VSZ、RSS、PSS、USS、Swap

| 指标 | 含义 | 包含共享页 | 用途 |
| --- | --- | --- | --- |
| VSZ（`VmSize`） | 虚拟地址空间大小 | 是（按映射算） | 看「预留了多少」，不代表物理占用 |
| RSS（`VmRSS`） | 常驻物理页 | **是**（共享页全算） | 看「碰了多少」，多进程会重复计 |
| PSS / USS | 共享页按映射数均摊 / 私有页 | 均摊 / 否 | 「真实分摊占用」/「进程独占多少」 |
| Swap | 换出的匿名页 | — | 看「被挤到 swap 多少」 |

**一句话**：**RSS 高不一定是泄漏，VSZ 高几乎不代表占用，PSS/USS 才接近真相**；`/proc/pid/smaps_rollup` 一次读出汇总，比逐段 `smaps` 快得多。

### 9.2 `smaps` 片段怎么读

```text
7f2c40000000-7f2c50000000 rw-p 00000000 00:00 0
Size:             262144 kB
KernelPageSize:        4 kB
Rss:              262144 kB
Pss:              262144 kB
Shared_Clean:          0 kB
Private_Dirty:    262144 kB
Referenced:       200000 kB
Anonymous:        262144 kB
AnonHugePages:         0 kB
Swap:                  0 kB
Locked:                0 kB
THPeligible:           1
VmFlags: rd wr mr mw ac sd
```

| 字段 | 读法 |
| --- | --- |
| `Rss` vs `Pss` | 两者相等 → 完全私有；Pss 明显小于 Rss → 与其他进程共享（如 fork 之后） |
| `Private_Dirty` / `Anonymous` | 私有脏页（通常是堆/匿名写入）/ 匿名页总量 |
| `AnonHugePages` / `Swap` / `THPeligible` | THP 映射部分 / 已换出部分 / 该 VMA 是否允许 THP |
| `VmFlags` | `rd/wr` 权限、`gd` 可向下增长（栈）、`ht` 大页、`ac` accountable、`sd` 软脏页 |

**边界**：`smaps` 读取有开销且不是原子快照；`smaps_rollup` 是汇总值，缺少每段细节；`Pss` 的均摊在映射数统计不精确时是近似值（大页、THP 尤其明显）。

### 9.3 命令速查

| 目标 | 命令 | 关键字段 |
| --- | --- | --- |
| 总体内存 | `free -h` | `available` 才是「还能用」 |
| 明细 | `cat /proc/meminfo` | `MemAvailable`、`AnonPages`、`Cached`、`Slab`、`PageTables`、`CommitLimit` |
| 进程内存 | `ps -o pid,rss,vsz,cmd`、`pmap -x PID` | RSS/VSZ/Dirty |
| 精确分摊 | `cat /proc/PID/smaps_rollup` | `Rss/Pss/Private_Dirty/Swap` |
| 缺页 / 回收 | `grep pgfault /proc/vmstat`、`grep pgmajfault /proc/vmstat`、`grep pgscan /proc/vmstat` | 缺页增速；direct vs kswapd |
| 压力 / 交换 | `cat /proc/pressure/memory`；`cat /proc/swaps`、`vmstat 1` 的 `si/so` | `some/full avg10`；换入换出速率 |
| 碎片 / 大页 | `cat /proc/buddyinfo`、`/proc/pagetypeinfo`；`grep AnonHugePages /proc/meminfo`、`grep HugePages /proc/meminfo` | 高阶空闲块；THP 状态 |
| 容器 / OOM | `/sys/fs/cgroup/memory.{current,max,stat,events,pressure}`；`dmesg -T`（看 oom / Killed process） | `oom_kill`、`file` vs `anon`、`constraint` |

### 9.4 内存泄漏定位

| 手段 | 适用 | 命令/要点 |
| --- | --- | --- |
| `smaps` 差分 | 先判断「哪类内存在涨」 | 间隔采样 `smaps_rollup`，看 `Private_Dirty`/`Anonymous`/`Heap` |
| Valgrind memcheck / massif | C/C++ 明确泄漏 / 堆增长趋势 | `valgrind --leak-check=full --show-leak-kinds=definite ./app`；`--tool=massif` + `ms_print` |
| heaptrack / eBPF `memleak` | C/C++ 分配热点 / 生产环境 | `heaptrack ./app` + `heaptrack_gui`；`memleak-bpfcc -p PID` |
| glibc / JVM | 小型程序 / 堆与非堆 | `mallinfo2()`、`MALLOC_TRACE` + `mtrace`；`jcmd PID VM.native_memory summary`、`jmap -histo:live` |

**排查顺序**：① 确认是不是泄漏（RSS 持续上涨且不回落，`Private_Dirty` 单调增）；② 分类（`Anonymous` 涨 → 堆/匿名 mmap；`Mapped`/`file` 涨 → page cache/文件映射；`Slab` 涨 → 内核对象）；③ 定位（用户态堆用 heaptrack/valgrind/eBPF，page cache 用 `mincore`/`fincore`，内核用 `slabtop`）；④ 验证（修复后同样负载下 RSS 曲线平稳，差分不再增长）。

**边界**：page cache 不是泄漏（可回收）；分配器缓存（tcache/fastbin）不是泄漏；`MADV_FREE` 的 `LazyFree` 可能让 RSS 看起来高但实际可回收——**不要用「RSS 不降」直接判定泄漏**。

### 9.5 一张决策图

```mermaid
flowchart TD
    A["内存问题"] --> B{"进程被杀 / OOM？"}
    B -- 是 --> C["dmesg 看 oom-kill 行<br/>constraint=MEMCG 还是 NONE"]
    C --> C1["MEMCG：查 memory.max/stat/events<br/>区分 anon 与 file"]
    C --> C2["NONE：查全局 MemAvailable/PSI<br/>找 RSS 最大的进程"]
    B -- 否 --> D{"RSS 持续上涨？"}
    D -- 是 --> E["smaps_rollup 差分<br/>heaptrack / valgrind / eBPF"]
    D -- 否 --> F{"延迟毛刺 / PSI 高？"}
    F -- 是 --> G["pgscan_direct、allocstall<br/>THP、swap、compaction"]
    F -- 否 --> H["查 page cache / dirty writeback<br/>IO 与文件系统"]
```

---

## 10. 工程判断

### 10.1 JVM 堆与容器内存

**结论**：JVM 的 RSS = 堆 + Metaspace + 代码缓存 + 直接缓冲 + 线程栈 + GC 结构 + 本地库，通常比 `-Xmx` 大 200~500 MB；容器 `memory.max` 必须按 **RSS 上限**设，而不是按堆大小设——JDK 10+ 能感知 cgroup 限额，但 `MaxRAMPercentage` 默认只取 25%。

| 组成 | 参数 | 注意 |
| --- | --- | --- |
| 堆 | `-Xmx`、`-XX:MaxRAMPercentage` | 容器里默认 25% 限额，常需调高到 70~75% |
| Metaspace / 直接内存 | `-XX:MaxMetaspaceSize`、`-XX:MaxDirectMemorySize` | Metaspace 默认无上限；直接内存默认约等于最大堆 |
| 线程栈 / 代码缓存 | `-Xss`（默认 1 MB）、`-XX:ReservedCodeCacheSize` | 线程数 × 1 MB 虚拟地址，物理按需 |

**机制/边界**：容器内 JVM 通过 `UseContainerSupport`（JDK 10+）读 cgroup 限额，`-XX:+PrintFlagsFinal | grep MaxHeapSize` 可核对；`OOMKilled`（退出码 137）是内核杀的，不是 JVM 的 `OutOfMemoryError`，两者排查路径完全不同。page cache 计入容器内存，所以文件读写多的容器即使堆很小也可能被 OOM；`memory.high` 可以让容器「变慢但不死」；线程栈按需提交，但 `-Xss` × 线程数占虚拟地址，`ulimit -u`/`vm.max_map_count` 也会限制线程数，见 [线程基础与生命周期](../backend/java/concurrency/thread-basics-and-lifecycle.md) 与 [死锁与并发问题排查](../backend/java/concurrency/deadlock-and-troubleshooting.md)。

### 10.2 Redis 的 fork COW 与内存放大

**结论**：Redis 的 RDB/AOF 重写/全量同步都要 `fork`，父子共享页、写时复制；写入越频繁，COW 复制的页越多，内存可能接近翻倍，THP 会把 COW 粒度放大到 2 MB，进一步恶化延迟。

| 风险 | 机制 | 缓解 |
| --- | --- | --- |
| fork 阻塞 / COW 放大 | 复制页表（20 GB 实例约 42 MB）；写入触发复制，最坏翻倍 | 控制单实例内存、错峰持久化、预留 50% 余量 |
| THP 抖动 / overcommit 失败 | 2 MB COW、`khugepaged`；严格记账下 fork `ENOMEM` | 关闭 THP；`vm.overcommit_memory=1` |
| swap 抖动 | 冷页换出、换入慢 | 禁用 swap 或 zram |

细节见 [Redis 性能与排查](../redis/performance-and-troubleshooting.md) 第 5 章（`INFO memory`、`latest_fork_usec`、THP/overcommit/swap 的排查）。

### 10.3 数据库 buffer pool 与大页

**结论**：数据库 buffer pool（如 InnoDB 的 16 KB 页）动辄几十~几百 GB，4 KB 页下 TLB 覆盖只有几 MB，page walk 成为随机读的固定开销；2 MB 大页把 TLB 覆盖提高 512 倍，是 buffer pool 的标准优化，代价是预留大页、碎片时分配失败、fork/备份敏感。

| 手段 | 收益 | 代价 |
| --- | --- | --- |
| HugeTLB（`--large-pages`） | TLB 覆盖大、页表小、确定性 | 启动预留、不可 swap、碎片失败 |
| THP `madvise` / `numactl --interleave` | 无需预留 / 多 socket 带宽均衡 | 合并/拆分抖动；远端延迟 |
| `innodb_buffer_pool_instances` | 减少锁竞争 | 实例过多浪费 |

**边界**：大页不是越大越好：1 GB 页适合静态大池，不适合频繁分配；buffer pool 之外的连接/排序内存仍用 4 KB 页；云上大页可能被宿主禁用，部署前 `grep HugePages /proc/meminfo` 确认。

### 10.4 一张选型表

| 场景 | 建议 | 理由 |
| --- | --- | --- |
| 延迟敏感的在线服务 | THP `madvise`、少 swap、`memory.high` 兜底 | 避免全局 `always` 的停顿与放大 |
| 大堆 JVM | `MaxRAMPercentage` 70~75%、NMT 观测、容器限额按 RSS | 堆外内存常被忽略 |
| Redis | 关 THP、`overcommit_memory=1`、留 50% 余量 | fork COW 放大 |
| 数据库 | HugeTLB、NUMA 绑定、buffer pool 预热 | TLB 与随机访问 |
| 批处理 / 多租户容器 | 允许 swap/zram、PSI 监控；`memory.max` + `high` + `oom.group` | 用延迟换内存利用率；隔离与可预测失败 |

---

## 11. 高频追问集

**Q1：为什么需要虚拟内存？** 隔离（页表权限位）、抽象（每进程独立地址空间）、按需（首次触碰才分配）、超配（申请总和可超过物理内存）；附带共享（只读代码页、COW）和文件映射。代价是翻译、页表内存、缺页和回收。

**Q2：多级页表为什么省内存？** 单级要覆盖 48 位地址空间，需 2^36 项 × 8 B = 512 GiB；多级只给实际用到的区间分配页表页，未映射的子树根本不存在。代价是 TLB miss 要多级遍历。

**Q3：一次地址翻译要访问几次内存？TLB miss 和缺页有什么区别？** TLB 命中 0 次；未命中最多 4 次（四级）或 5 次（五级），实际多数页表项在 cache 里，常见 20~50 cycle。TLB miss 是「翻译结果没缓存」，页表项可能有效，只需 page walk；缺页是「页表项无效/权限不符」，必须进内核。

**Q4：minor、major、invalid 三类缺页？** minor：物理页已在内存，只缺 PTE（按需分配、COW、swap cache 命中）；major：需要读磁盘/swap；invalid：地址非法或权限不符，通常 `SIGSEGV`/`SIGBUS`。

**Q5：缺页处理的完整流程？** `exc_page_fault` → `do_user_addr_fault` 查 VMA → `handle_mm_fault` → `__handle_mm_fault` 补中间页表 → `handle_pte_fault` 分派到 `do_anonymous_page`/`do_fault`/`do_swap_page`/`do_wp_page` → 建 PTE、加 LRU → 返回用户态重试。

**Q6：fork 之后写内存为什么慢？** fork 复制页表、PTE 去掉写权限，父子共享物理页；写触发 COW 缺页，独占则复用，否则复制一页。写多少页就复制多少页，最坏内存翻倍；THP 把复制粒度放大到 2 MB。

**Q7：`brk` 和 `mmap` 怎么选？** 小对象、连续增长用 `brk`；大块、需独立归还用 `mmap`。glibc `malloc` 以 128 KB 为界，超过直接 `mmap`、`free` 时 `munmap`；小于阈值走 arena，`free` 后不一定还 OS。

**Q8：RSS 高就是内存泄漏吗？** 不一定。RSS 包含共享页、page cache 映射、分配器缓存；fork 后父子 RSS 都算共享页。判断泄漏看 `Private_Dirty`/`Anonymous` 是否单调增长、`smaps` 差分、释放后是否回落；PSS/USS 更接近真实占用。

**Q9：kswapd 和直接回收有什么区别？** `kswapd` 是每 node 的后台线程，空闲页降到 low 时唤醒、异步回收至 high；直接回收是分配线程在空闲页降到 min 时同步回收，造成延迟毛刺（`allocstall_*`）。前者影响吞吐，后者影响尾延迟。

**Q10：THP 为什么有时更慢？** 缺页清零 2 MB、`defrag=always` 同步 compaction、`khugepaged` 抢 CPU、fork COW 放大、只碰 1 字节也占 2 MB。收益是 TLB 覆盖和页表开销，适合大工作集随机访问；延迟敏感场景用 `madvise` 或关闭。

**Q11：overcommit=2 有什么坑？** 严格记账下 `Committed_AS` 不能超过 `CommitLimit`，`fork`/`mmap` 可能直接 `ENOMEM`；Redis BGSAVE、JVM 启动都可能失败。它把「OOM 风险」换成「申请失败」，适合要求「申请即保证」的场景，不适合 fork 密集服务。

**Q12：OOM killer 怎么选进程？** `oom_badness()` 按 `rss + swap + 页表页数` 打分，加上按 `totalpages/1000` 缩放的 `oom_score_adj`；`-1000` 免疫。分数最高者被杀，杀整个线程组；memcg OOM 只在本 cgroup 内选。

**Q13：容器 OOM 但 JVM 堆没满，为什么？** 容器内存 = 堆 + Metaspace + 直接内存 + 线程栈 + 代码缓存 + **page cache** + 内核内存。page cache 计入 `memory.max`，文件读写多就会挤占；`memory.stat` 的 `file` vs `anon` 是第一步判断，也可能是非堆内存。

**Q14：怎么定位内存泄漏？** 先 `smaps_rollup` 差分确认哪类内存在涨；用户态堆用 heaptrack/valgrind/eBPF `memleak`；page cache 用 `fincore`/`mincore`；内核用 `slabtop`。注意 page cache 和分配器缓存不是泄漏。

**Q15：mTHP 是什么？swap 在 SSD 上能用吗？** mTHP 是多尺寸 THP（6.7+）：按 2 的幂次页数（16/32/64/…KB）分配，仍是 PTE 映射，缺页次数降 4~256 倍、停顿小于 2 MB 页；按尺寸开关在 `/sys/kernel/mm/transparent_hugepage/hugepages-<size>kB/enabled`，默认只有 PMD 尺寸 `inherit`。swap 在 SSD 上能用，但换入是随机 4 KB 读（几十~几百 µs）、换出有写放大，工作集大于内存时会 thrashing；延迟敏感服务建议禁用或只用 zram。

---

## 12. 参考资料

**内核文档**

- `Documentation/admin-guide/mm/concepts.rst`（虚拟内存、回收、compaction、OOM 概念）：<https://docs.kernel.org/admin-guide/mm/concepts.html>
- `Documentation/admin-guide/mm/transhuge.rst`（THP/mTHP、`enabled`/`defrag`、khugepaged、按尺寸 sysfs）：<https://docs.kernel.org/admin-guide/mm/transhuge.html>
- `Documentation/admin-guide/mm/multigen_lru.rst`（MGLRU 开关、`min_ttl_ms`）：<https://docs.kernel.org/admin-guide/mm/multigen_lru.html>；`hugetlbpage.rst`（HugeTLB 预留池）
- `Documentation/admin-guide/sysctl/vm.rst`（`overcommit_memory`、`swappiness`、`min_free_kbytes`、`watermark_scale_factor`、`max_map_count`）：<https://docs.kernel.org/admin-guide/sysctl/vm.html>
- `Documentation/admin-guide/cgroup-v2.rst`（memory 控制器）；`Documentation/filesystems/proc.rst`（`smaps`、`Pss`、`min_flt`/`maj_flt`、`CommitLimit`/`Committed_AS`）：<https://docs.kernel.org/filesystems/proc.html>

**源码锚点（Linux 6.12）**

- `mm/memory.c`：`handle_mm_fault`、`__handle_mm_fault`、`handle_pte_fault`、`do_anonymous_page`、`do_fault`、`do_swap_page`、`do_wp_page`、`copy_page_range`
- `mm/mmap.c`：`do_mmap`、`mmap_region`、`do_munmap`、`do_brk_flags`、`expand_downwards`
- `mm/vmscan.c`：`shrink_folio_list`、`shrink_active_list`、`shrink_inactive_list`、`get_scan_count`、`balance_pgdat`、`kswapd`、`try_to_free_pages`
- `mm/oom_kill.c`：`out_of_memory`、`oom_badness`、`select_bad_process`、`oom_kill_process`、`dump_header`、`oom_reaper`；`mm/memcontrol.c`：`try_charge`、`mem_cgroup_out_of_memory`
- `mm/page_alloc.c`：`__alloc_pages_noprof`（6.10 起）、`rmqueue`、`__alloc_pages_direct_reclaim`；`mm/huge_memory.c`：`do_huge_pmd_anonymous_page`、`khugepaged`；`mm/compaction.c`：`compact_zone`；`mm/slub.c`：`kmem_cache_alloc`（6.10 起内部 `_noprof`）
- `fs/proc/base.c`：`oom_score_show`；`arch/x86/mm/fault.c`：`exc_page_fault`、`do_user_addr_fault`；`arch/x86/include/asm/pgtable_types.h`、`pgtable_64_types.h`：PTE 位与页表级数

**man7 与其他**

- `mmap(2)`、`madvise(2)`、`mprotect(2)`、`mlock(2)`、`proc(5)`、`proc_pid_smaps(5)`、`proc_pid_oom_score_adj(5)`、`proc_pid_oom_score(5)`、`mallopt(3)`、`cgroups(7)`
- Mel Gorman, *Understanding the Linux Virtual Memory Manager*（2004）；CSAPP 第 9 章「虚拟内存」；Brendan Gregg, *Systems Performance*（内存章节）
- LWN：MGLRU、mTHP、PSI、memory cgroup 系列：<https://lwn.net/>
- 本仓库：[存储层次与 CPU 缓存](../computer-fundamentals/storage-hierarchy-and-cache.md)、[编译、链接与装载](../computer-fundamentals/compile-link-load-and-runtime.md)、[Redis 性能与排查](../redis/performance-and-troubleshooting.md)、[线程基础与生命周期](../backend/java/concurrency/thread-basics-and-lifecycle.md)

---

## 附：一页速记

**一条因果链**：VA → TLB（命中则 PA）→ page walk（4/5 级）→ PTE 无效/只读 → 缺页 → 内核补页/COW/换入 → 建 PTE → 重试；内存不足 → 回收（LRU/水位）→ swap → OOM。

| 主题 | 必须记住的结论 |
| --- | --- |
| 为什么需要 | 隔离、抽象、按需、超配；代价是翻译/缺页/页表/回收 |
| 地址切分 | 4 KB 页 = 9/9/9/9/12；2 MB 页省掉 PT；1 GB 页省掉 PD/PT |
| 页表规模 | 单级 512 GiB 不可行；1 GB 映射约 2 MB 页表，2 MB 页约 12 KB |
| PTE 关键位 | P/RW/US/A/D/NX/G；COW = present + 只读 |
| 大页 | 2 MB/1 GB；THP 自动、HugeTLB 预留；TLB 覆盖 ×512 |
| 缺页三类 | minor（无 I/O）、major（读盘/swap）、invalid（SIGSEGV/SIGBUS） |
| 缺页路径 | `exc_page_fault` → `do_user_addr_fault` → `handle_mm_fault` → `handle_pte_fault` → `do_*_page` |
| fork/COW | 复制页表不复制页；写时复制；RSS 共享重复计，PSS 均摊 |
| malloc | arena + tcache + fastbin；128 KB 以上走 mmap；free 不必然还 OS |
| 回收 | 5 条 LRU；inactive→active；kswapd（low）/direct（min）；PSI 看 stall |
| swap | 匿名页回收的前提；换入几十 µs~ms；swappiness 0~200 |
| overcommit | 0 启发式、1 总是、2 严格；2 会让 fork 失败 |
| OOM | `rss + swap + pgtables` 打分 + `oom_score_adj`；memcg 只杀本组 |
| 容器 | `memory.max` 含 page cache/slab；`high` 限流、`max` OOM |
| 排查 | RSS≠泄漏；PSS/USS 才准；`smaps_rollup` 差分 → heaptrack/eBPF |

**三句话**：

1. **虚拟内存是「用页表把物理内存抽象成每进程独立的地址空间」**，隔离、按需、超配都建立在这张稀疏树上，代价是翻译与缺页。
2. **缺页不是错误，是分配机制**：minor 补页表、major 读磁盘、invalid 才是 bug；COW 用「present + 只读」把复制推迟到写。
3. **内存不够时，内核按「回收 → swap → OOM」逐级降级**；工程上要做的是让降级发生在可观测、可预期的位置（水位、PSI、cgroup 限额），而不是等 OOM 日志。

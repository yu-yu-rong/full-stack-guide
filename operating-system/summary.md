# 操作系统常见面试题总结

> 一句话概括：操作系统面试考的从来不是"背概念"，而是"你能不能把**一次系统调用、一次缺页、一次上下文切换**拆成内核里真实发生的步骤，说清楚它为什么这样设计、代价落在哪、出问题时用什么工具定位"。

预计阅读时间：大约 95 分钟

本文按"一个请求从用户态进入内核、再回到用户态"的路径组织：操作系统总览 → 进程与调度 → 同步与死锁 → 内存 → 文件系统与 IO → 高性能 IO → 内核机制与容器 → 工程排查。每题给出**一句话结论 + 展开要点 + 追问方向**，机制细节交给七篇专题；每节都尽量落到"边界与代价"，因为那才是初级和高级的分水岭。

版本基线：**Linux 6.x，以 6.12 LTS 为基线**（EEVDF 自 6.6 起、sched_ext 与 PREEMPT_RT 自 6.12 起）；用户态接口以 **POSIX.1-2024（Issue 8）** 与 **glibc 2.39+** 为准；源码锚点写成 `文件路径#函数名`，不标行号（行号随版本漂移）；上下文切换、缺页、系统调用等时间数字尽量给出**量级与适用条件**（lmbench、内核文档等来源），不把某台机器的测量包装成普适常数。

---

## 0. 怎么用这篇文档

### 0.1 答题四段式

面试官问"进程切换为什么比线程切换贵"，只答"进程有独立地址空间"只能拿一半分。用四段式：

| 层次 | 内容 | 作用 |
| --- | --- | --- |
| ① 结论 | 一句话给出判断 | 让面试官知道你有整体认知 |
| ② 机制 | 关键实现原理，2~4 个点 | 证明不是背的 |
| ③ 边界 | 什么时候不成立 / 代价是什么 | **区分中级和高级的分水岭** |
| ④ 实践 | 你在项目里怎么用、踩过什么坑 | 把知识变成经验 |

示例：

> **结论**：进程切换要换地址空间，线程切换不用，所以前者更贵；但真正的大头往往不是寄存器保存，而是 **TLB 与缓存被污染**。
> **机制**：`__schedule` → `context_switch` 保存/恢复 callee-saved 寄存器与栈指针；进程切换还要 `switch_mm` 换页表（PCID 可减少 TLB 冲刷），线程共享 `mm_struct` 直接跳过。
> **边界**：同进程线程切换约 1~3 µs，进程切换常见 2~10 µs（lmbench 量级，随 CPU/KPTI/配置变化）；如果切换后立刻访问大工作集，间接损失远超直接成本。
> **实践**：高并发服务用线程池/协程减少切换；延迟敏感线程绑核；用 `pidstat -w`、`perf sched` 看自愿/非自愿切换，而不是凭感觉调线程数。

### 0.2 面试官的四个考察层次

| 层次 | 典型问法 | 期望 |
| --- | --- | --- |
| 会不会用 | `fork` 和 `exec` 区别、`epoll` 怎么用 | 知道接口语义和常见现象 |
| 懂不懂原理 | 缺页时内核做了什么、CFS 怎么算 vruntime | 能讲清数据结构与因果链 |
| 能不能扛事 | 负载高但 CPU 空闲、容器里 P99 抖动 | 有工具链、有排查顺序 |
| 有没有判断力 | 该不该上 io_uring / 大页 / 无锁 | 能说出"不该用"的理由和代价 |

### 0.3 阅读路线

| 读者 | 建议章节 |
| --- | --- |
| 初级（1 年内） | 1.1~1.3、2.1~2.4、3.1、3.4~3.5、4.1~4.2、5.1~5.3、9 快问快答 |
| 中级（1~3 年） | 2.5~2.9、3.2~3.3、4.3~4.7、5.4~5.6、6.1~6.4、7.1~7.2 |
| 高级（3 年+） | 2.6~2.7、3.6、4.8~4.9、5.6、6.5、7.3~7.7、8 全部 |
| 选型/架构 | 2.8、4.9、5.4、6.5、7.5~7.6，重点看每节"边界"段落 |

### 0.4 本主题专题目录

| 专题 | 文件 | 一句话内容 |
| --- | --- | --- |
| 进程、线程与 CPU 调度：从 task_struct 到 EEVDF | [process-thread-and-scheduling.md](process-thread-and-scheduling.md) | task_struct、clone、状态机、fork/COW、上下文切换、CFS/EEVDF、RT 与优先级反转 |
| 同步原语与死锁：从 futex 到 lockdep | [synchronization-and-deadlock.md](synchronization-and-deadlock.md) | 原子指令、spinlock/mutex/RCU、futex 快慢路径、死锁四条件、lockdep 与排查 |
| 虚拟内存与分页：页表、缺页、置换与 OOM | [virtual-memory-and-paging.md](virtual-memory-and-paging.md) | 多级页表、TLB、缺页处理、LRU/Clock/MGLRU、malloc、overcommit 与 OOM |
| 文件系统与页缓存：VFS、inode、journal 与 fsync | [file-system-and-page-cache.md](file-system-and-page-cache.md) | VFS 四对象、inode/硬软链接、日志与持久性、page cache、overlayfs |
| IO 模型与零拷贝：从 select 到 epoll 与 io_uring | [io-models-and-zero-copy.md](io-models-and-zero-copy.md) | 五种 IO 模型、epoll 内部、LT/ET、sendfile/splice、io_uring |
| 内核机制与容器隔离：系统调用、中断、namespace 与 cgroup | [kernel-syscall-interrupt-and-containers.md](kernel-syscall-interrupt-and-containers.md) | syscall 入口、中断下半部、eBPF、8 种 namespace、cgroup v2、容器边界 |
| Linux 性能排查实战：USE 方法、工具链与典型案例 | [linux-performance-troubleshooting.md](linux-performance-troubleshooting.md) | USE、CPU/内存/IO/网络工具链、容器陷阱、真实案例复盘 |
| 高频面试题速记（80% 场景版） | [interview-high-frequency.md](interview-high-frequency.md) | 只收约 80% 面试场景的高频题，面试前 15 分钟速览 |

### 0.5 本文目录

1. 操作系统总览与内核结构
2. 进程、线程与 CPU 调度
3. 同步、互斥与死锁
4. 内存管理
5. 文件系统与 IO
6. 高性能 IO 与网络
7. 内核机制与容器
8. 工程场景与排查
9. 快问快答 40 题
10. 答题模板与反问
11. 参考资料
12. 附：一页速记

---

## 1. 操作系统总览与内核结构

### 1.1 操作系统到底负责什么

**结论**：操作系统是**把硬件虚拟化成一组可编程抽象**的软件层，四件事：**抽象**（进程、文件、虚拟内存、设备）、**复用**（CPU 分时、内存分页、磁盘分区）、**隔离与保护**（地址空间、特权级、权限检查）、**统一接口**（系统调用）。

| 职责 | 抽象物 | 没有它会怎样 |
| --- | --- | --- |
| CPU 管理 | 进程/线程、调度器 | 程序独占 CPU，无法并发 |
| 内存管理 | 虚拟地址空间、页表 | 程序直接操作物理内存，互相踩踏 |
| 存储管理 | 文件、目录、fd | 每个程序自己解析磁盘块布局 |
| 设备管理 | 设备文件、驱动、中断 | 每个程序自己写网卡寄存器 |
| 保护 | 用户态/内核态、权限位 | 任意程序可改内核数据 |

一句话追问："操作系统是资源管理器还是抽象提供者？" 答案是**两者同时**：抽象让编程变简单，管理让多任务能安全共存；面试里能同时说出这两面，比只背"管理软硬件资源"更完整。

### 1.2 宏内核、微内核与混合内核

**结论**：**宏内核**把调度、内存、文件系统、驱动都放进内核地址空间，性能好但故障域大；**微内核**只保留 IPC、调度、基本内存管理，其余作为用户态服务，隔离好但 IPC 开销大；**混合内核**折中。

| 架构 | 代表 | 优点 | 代价 |
| --- | --- | --- | --- |
| 宏内核 | Linux、FreeBSD | 模块间直接函数调用，性能高；生态成熟 | 一个驱动 bug 可拖垮全系统；内核体积大 |
| 微内核 | seL4、QNX、Fuchsia（Zircon） | 服务隔离、可形式化验证（seL4） | 跨地址空间 IPC 频繁，性能调优难 |
| 混合 | Windows NT、macOS XNU（Mach + BSD） | 兼顾性能与模块化 | 架构复杂，理解成本高 |

Linux 的折中是**可加载模块 + 内核内可编程**：驱动可以 `.ko` 动态加载，但仍运行在内核态；eBPF 和 sched_ext 让部分策略在不改内核源码的前提下可编程，但**没有改变"共享内核地址空间"这个事实**。

**追问：微内核为什么没成为主流？** 不是理念不好，而是 IPC 次数一多，上下文切换和消息拷贝会把性能吃掉；L4/seL4 用同步 IPC、寄存器传参、地址空间传递把开销压到微秒级，但通用 OS 的兼容性与驱动生态仍是门槛。

### 1.3 用户态、内核态与特权级

**结论**：CPU 提供**特权级**，把"能执行特权指令"的代码限制在内核。x86 有 ring 0~3（Linux 只用 ring 0/3），ARMv8 有 EL0~EL3，RISC-V 有 U/S/M。应用在用户态，只能通过**系统调用、异常、中断**这三个受控入口进入内核。

```mermaid
flowchart LR
    subgraph U["用户态（ring 3 / EL0）"]
        A["应用进程"]
        L["libc / vDSO"]
    end
    subgraph K["内核态（ring 0 / EL1）"]
        S["系统调用分发"]
        M["内存管理 mm"]
        P["调度 sched"]
        F["文件系统 VFS"]
        D["驱动 / 网络栈"]
    end
    A -->|"syscall / svc #0"| S
    L -.->|"vDSO：不陷入内核"| A
    S --> M
    S --> P
    S --> F
    S --> D
    D -->|"中断 / 异常"| S
```

关键点：

- 陷入内核要**切换栈**（用户栈 → 内核栈）、保存用户寄存器、做参数校验与权限检查，返回时再恢复；这就是系统调用比普通函数调用贵的原因。
- `vDSO` 把 `clock_gettime`、`gettimeofday`、`getcpu` 等只读数据映射到用户态，调用它**不发生特权级切换**，开销接近普通函数调用。
- **KPTI**（4.15 起为缓解 Meltdown）让用户态页表不映射内核，syscall 入口要切页表，系统调用密集负载可能退化 5%~30%。

**追问：为什么不能把内核函数直接暴露给应用？** 应用可传任意指针和长度，内核必须校验；若无特权级，一个越界写就能改页表。特权级是最小可信基的硬件保障。

### 1.4 内核子系统与分层

`arch/` 负责启动、异常向量、页表格式与上下文切换汇编；核心子系统是 `sched`/`mm`/`fs`/`net`；驱动把硬件注册进子系统；`SYSCALL_DEFINE*` 是用户态唯一稳定入口。依赖大体单向（`mm` 不依赖 `fs`），但 page cache 回收要回调文件系统，局部是环状的。

### 1.5 什么时候不该深挖内核

- 瓶颈在 SQL、序列化、锁粒度时，调内核参数通常是**安慰剂**；托管服务根本不给你改内核。
- 云厂商内核经过裁剪，网上抄的 sysctl 可能不存在或语义不同；`uname -r` 也看不出 `CONFIG_*` 是否开启。
- **判断标准**：先用 USE 方法确认 CPU/内存/IO/网络确实是瓶颈，再决定调参、换硬件还是改架构。

---

## 2. 进程、线程与 CPU 调度

### 2.1 进程、线程与协程（必考）

**结论**：进程是**资源分配单位**（独立地址空间、文件表、信号处理、凭证），线程是**调度单位**（共享地址空间和文件表，独享栈和寄存器），协程是**用户态调度的执行流**（切换不经过内核）。

| 维度 | 进程 | 线程 | 协程 |
| --- | --- | --- | --- |
| 地址空间 | 独立 | 共享 | 共享（同线程内） |
| 切换成本 | 高（换页表、TLB） | 中（换栈、寄存器） | 低（用户态保存少量寄存器） |
| 隔离性 | 强 | 弱（一个线程崩溃拖垮进程） | 弱 |
| 通信 | IPC（管道/共享内存/socket） | 共享内存 + 同步 | 共享变量 + 调度器 |
| 创建成本 | 高（复制页表、fd 表） | 中（分配栈，默认 8 MB 虚拟） | 低（KB 级栈，可增长） |
| 典型代表 | 独立服务进程 | pthread、Java Thread | goroutine、Java 虚拟线程、Python asyncio |

Linux **内核不区分进程和线程**：两者都是 `task_struct`，区别只在 `clone()` 时共享哪些资源——`CLONE_VM` 共享地址空间、`CLONE_FILES` 共享 fd 表、`CLONE_SIGHAND` 共享信号处理。所谓"线程"就是共享了这些的 task；`gettid()` 返回线程 ID，`getpid()` 返回线程组 ID（TGID）。

**追问：为什么协程切换比线程快？** 线程切换要进内核、保存/恢复完整上下文、可能换页表并污染 TLB；协程切换只是用户态保存 PC/SP 和少量寄存器，调度器（Go runtime、JVM 虚拟线程）自己决定下一个跑谁。代价是**阻塞系统调用会卡住整个载体线程**，需要运行时把它卸载到其他线程（Go 的 netpoller、JVM 的 ForkJoinPool）。

### 2.2 task_struct 与进程状态机

**结论**：`task_struct` 是内核里的"进程控制块"（PCB），几 KB 量级（随配置变化），装着调度实体、内存描述符、打开文件、信号、凭证、命名空间、cgroup 等一切与执行流相关的状态。

| 字段 | 指向 | 作用 |
| --- | --- | --- |
| `state` | 枚举 | 运行/可中断睡眠/不可中断睡眠/停止/僵尸 |
| `mm` / `active_mm` | `mm_struct` | 用户地址空间；内核线程 `mm=NULL` |
| `files` | `files_struct` | fd 表 |
| `sighand` / `signal` | 信号处理与待处理队列 | 信号语义 |
| `cred` | `cred` | UID/GID、capabilities |
| `nsproxy` | 命名空间集合 | 容器隔离 |
| `cgroups` | cgroup 子系统状态 | 资源控制 |
| `se` / `rt` / `dl` | 调度实体 | 各调度类的运行统计 |
| `comm` / `pid` / `tgid` | 名称与 ID | 诊断与 /proc |

```mermaid
stateDiagram-v2
    [*] --> TASK_RUNNING: fork 创建
    TASK_RUNNING --> TASK_INTERRUPTIBLE: 等待事件（可被信号唤醒）
    TASK_RUNNING --> TASK_UNINTERRUPTIBLE: 等待 IO/锁（不可被信号唤醒）
    TASK_INTERRUPTIBLE --> TASK_RUNNING: 事件到达 / 信号
    TASK_UNINTERRUPTIBLE --> TASK_RUNNING: IO 完成
    TASK_RUNNING --> TASK_STOPPED: SIGSTOP
    TASK_STOPPED --> TASK_RUNNING: SIGCONT
    TASK_RUNNING --> EXIT_ZOMBIE: exit()
    EXIT_ZOMBIE --> [*]: 父进程 wait()
```

**易错点**：

- `R` 是"可运行"（在 runqueue 或正在跑），不等于"正在 CPU 上"；
- `D`（不可中断睡眠）常见于磁盘 IO、NFS、某些内核锁，**`kill -9` 也杀不掉**，是"负载高但 CPU 空"的常见原因；
- 僵尸 `Z` 已经释放内存和 fd，只留 `task_struct` 等父进程读取退出码；
- 状态不是互斥的位图，而是 `state` 加 `TASK_*` 标志组合（如 `TASK_INTERRUPTIBLE | TASK_WAKEKILL`）。

**追问：为什么 D 状态杀不掉？** 信号唤醒只对 `TASK_INTERRUPTIBLE` 生效；`TASK_UNINTERRUPTIBLE` 要等它等待的条件（通常是块设备 IO）完成。内核提供 `TASK_KILLABLE` 作为折中：可被致命信号唤醒，但仍不可被普通信号打断。

### 2.3 fork/exec 与写时复制（必考）

**结论**：`fork` 复制出一个新进程，但**不复制物理页**，而是把父子页表项都标成只读、页引用计数加一；任一方写入触发写保护缺页，内核才复制那一页——这就是 **COW（copy-on-write）**。`exec` 则用新程序替换当前进程的地址空间。

```c
pid_t pid = fork();
if (pid == 0) {
    /* 子进程：与父进程共享只读页；第一次写触发 COW 复制 */
    execl("/bin/ls", "ls", "-l", NULL);
    _exit(127);          /* exec 失败才走到这里 */
}
waitpid(pid, NULL, 0);   /* 父进程回收，避免僵尸 */
```

内核路径：`kernel/fork.c#kernel_clone` → `copy_process` 复制 `task_struct`、`files`、`fs`、`sighand`；`copy_mm` 复制页表并调用 `copy_page_range` 把 PTE 设为只读；写缺页走 `mm/memory.c#do_wp_page` → `wp_page_copy`。

| 调用 | 行为 | 适用 |
| --- | --- | --- |
| `fork` | 复制地址空间（COW）、fd 表、信号处理 | 通用创建进程 |
| `vfork` | 子进程共享父地址空间，父进程阻塞到子 exec/exit | 历史优化，**不要在新代码用** |
| `clone` | 按 flags 选择共享哪些资源 | 线程实现、容器 |
| `posix_spawn` | glibc 用 `clone(CLONE_VM\|CLONE_VFORK)` 实现 | 只想"起个程序"时的推荐接口 |

**COW 的边界**：

1. **不是免费**：fork 后大量写会逐页复制，内存可能瞬间翻倍；
2. **fork 后 exec 前只能调 async-signal-safe 函数**：多线程 fork 只复制调用线程，其他线程可能正持有 malloc 锁，子进程再 `malloc` 会死锁；
3. **大内存进程仍要复制页表**：几百 GB 的进程 fork 一次，页表复制就是毫秒级开销，`posix_spawn` 更合适；
4. COW 页是只读的，`/proc/PID/smaps` 里 `Shared_Clean` 先高后低，写入后变 `Private_Dirty`。

**追问：fork 之后父进程改变量，子进程会看到吗？** 不会。COW 保证写时复制；这也是"fork 返回值在父子进程不同"能成立的原因。

### 2.4 僵尸、孤儿与进程回收

**结论**：子进程 `exit` 后不会立刻消失，要等父进程 `wait`/`waitpid` 读取退出状态，这期间是**僵尸**；父进程先死，子进程被 reparent 给 `init`（或最近的 subreaper），成为**孤儿**，由新父进程回收。

| 现象 | 成因 | 处理 |
| --- | --- | --- |
| 僵尸堆积 | 父进程不 wait，或 wait 逻辑有 bug | 修父进程；临时 `kill` 父进程让 init 接管 |
| 孤儿 | 父进程退出 | 内核自动 reparent，通常无需处理 |
| 容器内 PID 1 不回收 | 容器 init 不是完整 init，默认不 reap 孤儿 | 用 `tini`、`dumb-init` 或应用自己 wait |
| 无法 kill 的 D 进程 | 卡在不可中断 IO | 查 `cat /proc/PID/stack`、`dmesg`，修 IO/驱动 |

```bash
ps -eo stat,ppid,pid,comm | awk '$1 ~ /^Z/'
cat /proc/1234/status | grep -E 'State|PPid|Threads'
```

**追问：僵尸进程占多少资源？** 只剩 `task_struct` 和少量统计信息（KB 级），不占内存页和 fd，但会占 PID；大量僵尸会耗尽 `pid_max`（默认 32768），导致新进程创建失败。孤儿本身不是问题，**没人回收的孤儿才是**。

### 2.5 上下文切换：成本与测量

**结论**：上下文切换分**自愿**（等 IO/锁主动让出）和**非自愿**（时间片用完被抢占）。直接成本是保存/恢复寄存器、栈指针、FPU/SIMD 状态；进程切换还要换页表、可能冲刷 TLB；间接成本是缓存和 TLB 被污染，往往比直接成本更大。

| 成本项 | 线程切换 | 进程切换 |
| --- | --- | --- |
| 寄存器/栈 | 保存 callee-saved + SP/PC | 同左 |
| 页表 | 不换（共享 mm） | `switch_mm` 换 CR3，PCID 可减少冲刷 |
| TLB | 基本不失效 | 可能大面积失效（除非 PCID/ASID） |
| 缓存 | 可能污染 | 可能污染 + 地址空间切换 |
| 量级 | 约 1~3 µs（lmbench） | 约 2~10 µs（lmbench） |

表中为 lmbench 基准量级，实际随 CPU、KPTI 与内核配置变化。

测量方式：

```bash
vmstat 1                 # cs 列：每秒上下文切换次数
pidstat -w -p 1234 1     # cswch/s（自愿）与 nvcswch/s（非自愿）
perf sched latency       # 每个任务的调度延迟分布
cat /proc/1234/status | grep ctxt   # voluntary/nonvoluntary_ctxt_switches
```

**边界**：`vmstat` 的 `cs` 包含中断和软中断引起的切换，不能全算到进程头上；容器里看到的是宿主全局值，不是 cgroup 的值；切换次数高不一定是问题，**切换导致的缓存失效和调度延迟**才是。

**追问：为什么线程多了反而慢？** CPU-bound 时，可运行线程数超过核数，调度器只能频繁抢占，每次切换都污染缓存；再加上锁竞争、栈内存、NUMA 远端访问，吞吐会随线程数先升后降。经验拐点通常在"核数的 1~2 倍"，要用压测找，不要拍脑袋。

### 2.6 调度器：从 CFS 到 EEVDF（必考）

**结论**：Linux 公平调度经历了 **O(n) → O(1) → CFS（2.6.23）→ EEVDF（6.6）**。CFS 用**虚拟运行时间 vruntime** 衡量谁"欠"CPU，总是选 vruntime 最小的；EEVDF 在此之上引入 **lag（应得与实际之差）** 和**虚拟截止时间**，在保证公平的同时改善延迟敏感任务的响应。

| 概念 | CFS | EEVDF |
| --- | --- | --- |
| 公平度量 | vruntime 最小者优先 | lag ≥ 0 才有资格，再选虚拟截止时间最早者 |
| 时间片 | `sched_latency` 6 ms 按权重切分，下限 0.75 ms（CFS 时代，≤6.5） | `base_slice` 默认 750 µs，按 CPU 数放大；`sched_setattr()` 可调 100 µs~100 ms |
| 睡眠任务 | 醒来 vruntime 落后，容易插队 | lag 衰减，防止靠短睡重置欠账 |

调度类优先级：`stop` → `deadline` → `rt` → `fair`（CFS/EEVDF）→ `ext` → `idle`（`ext` 即 `SCHED_EXT=7`，未加载 BPF 调度器时按 fair 处理）；`pick_next_task` 从高往低找。

```mermaid
flowchart TB
    S["stop_sched_class<br/>迁移/热插拔"] --> D["dl_sched_class<br/>SCHED_DEADLINE（EDF+CBS）"]
    D --> R["rt_sched_class<br/>SCHED_FIFO / SCHED_RR"]
    R --> F["fair_sched_class<br/>SCHED_NORMAL / BATCH（CFS→EEVDF）"]
    F --> E["ext_sched_class<br/>SCHED_EXT（未加载 BPF 时按 fair）"]
    E --> I["idle_sched_class<br/>SCHED_IDLE"]
```

关键源码：`kernel/sched/core.c#__schedule`（选下一个任务并切换）、`kernel/sched/fair.c#pick_eevdf`（EEVDF 选择逻辑）、`kernel/sched/fair.c#update_curr`（更新 vruntime）。

**nice 与权重**：nice 每降 1，权重约乘 1.25；nice 0 权重 1024，nice 1 约 820，nice -1 约 1277。`cpu.weight`（cgroup v2，1~10000，默认 100）最终也映射到这套权重体系。

**新趋势**：6.12 的 **sched_ext** 允许用 BPF 实现整个调度类（DSQ 分发队列 + `sched_ext_ops`），可动态启停、出错自动回退公平类；代价是 ABI 不稳定，cgroup/nice 语义要调度器自己实现。

**追问：EEVDF 解决了 CFS 的什么问题？** CFS 只看 vruntime，睡久的任务醒来会获得巨大补偿，可能长期抢占；EEVDF 用 lag 判断"是否拿够"，再用虚拟截止时间挑最早的，公平与延迟更可控。

**追问：`nice` 能保证实时性吗？** 不能。nice 只影响公平类内部权重，遇到 RT 仍被抢占；硬实时要用 `SCHED_FIFO/RR` 或 `SCHED_DEADLINE`，并接受配置错误会饿死系统的风险。

### 2.7 实时调度、优先级反转与 PI

**结论**：实时调度类分 `SCHED_FIFO`（同优先级先到先跑，直到阻塞或让出）、`SCHED_RR`（同优先级轮转时间片）、`SCHED_DEADLINE`（EDF + CBS，按运行时间预算和截止期约束）。优先级反转是"高优先级任务被低优先级任务间接阻塞"，解法是**优先级继承（PI）** 或优先级天花板。

| 机制 | 行为 | 代价 |
| --- | --- | --- |
| `SCHED_FIFO` / `RR` | 高优先级先跑；RR 同优先级轮转 | 写错会饿死同核其他任务 |
| `SCHED_DEADLINE` | EDF + CBS，按预算/截止期约束 | 参数配错直接失败 |
| RT throttling | 默认每 1 s 只给 RT 950 ms | 防止 RT 打满 CPU 导致无响应 |
| PI mutex / PI futex | 持锁者临时继承高优先级 | 只缩短阻塞，不消除死锁 |

经典案例：1997 年 Mars Pathfinder 因优先级反转反复重启——低优先级任务持锁被中优先级抢占，高优先级任务等锁超时触发看门狗。修复是启用优先级继承。

**边界**：PI 只保证持锁者尽快跑完释放锁；持锁者自己死锁或做长 IO，PI 也救不了。RT 线程不应做阻塞 IO；`SCHED_DEADLINE` 带宽不能超过 CPU 容量，否则 admission control 会拒绝。

**追问：优先级反转和死锁的区别？** 反转是**有界阻塞**（持锁者最终会释放），死锁是**循环等待**（没人释放）。PI 把无界等待变成有界，但前提是锁最终会释放。

### 2.8 线程数怎么定（工程题）

**结论**：CPU-bound 线程数 ≈ 核数（或核数 + 1，用于掩盖偶发缺页）；IO-bound 用 **Little 定律**估算：`并发数 = 吞吐 × 平均等待时间`，即 `N ≈ 核数 × (1 + 等待时间/计算时间)`。容器里要按 `cpu.max` 的配额算，不是宿主核数。

| 场景 | 估算 | 注意 |
| --- | --- | --- |
| CPU 密集 | 核数 ~ 核数+1 | 超了只增加切换和缓存污染 |
| IO 密集 | 核数 × (1 + W/C) | W/C 是等待/计算比，需压测校准 |
| 混合 | 拆分线程池，隔离快慢任务 | 避免慢任务占满池 |
| 协程/虚拟线程 | 不按连接数池化 | 载体线程数 ≈ 核数，阻塞调用要能卸载 |
| 容器 | 按 `cpu.max` 折算 | JVM 10+ `UseContainerSupport`、Go 1.25 起自动识别 cgroup |

```bash
cat /sys/fs/cgroup/cpu.max          # 例如 200000 100000 = 2 核
nproc                               # 宿主核数，容器里可能是假象
```

**追问：线程池越大吞吐越高吗？** 不。CPU-bound 超过核数只会增加切换；IO-bound 受下游容量、连接池、内存限制，线程多只会把压力转嫁给下游。用 Little 定律算"在途请求数"，再用压测验证 P99。Java 线程池的参数与拒绝策略见 [线程池原理与工程实践](../backend/java/concurrency/thread-pool.md)。

### 2.9 IPC 全景

**结论**：进程间通信的本质是"内核做中转"或"共享一块内存 + 同步"。管道/消息队列/socket 是内核中转（有拷贝），共享内存是零拷贝但必须自己做同步。

| 方式 | 方向 | 拷贝 | 跨主机 | 典型用途 |
| --- | --- | --- | --- | --- |
| 匿名管道 `pipe` | 半双工 | 2 次 | 否 | shell 管道、父子进程 |
| 命名管道 `FIFO` | 半双工 | 2 次 | 否 | 无亲缘关系进程 |
| 消息队列 | 双向 | 2 次 | 否 | 结构化小消息 |
| 共享内存 `shm` | 双向 | 0 次 | 否 | 大数据块、数据库缓冲池 |
| 信号量 | 同步 | — | 否 | 配合共享内存 |
| UNIX socket | 双向 | 2 次 | 否 | 本机 RPC、Docker daemon |
| TCP socket | 双向 | 多次 | 是 | 跨机通信 |
| `eventfd`/`signalfd`/`timerfd` | 事件 | 少 | 否 | 把事件转成 fd 交给 epoll |

**共享内存的坑**：`shm_open` + `mmap` 后没有内置同步，读写要用信号量/互斥锁；进程崩溃可能留下"锁被持有"的状态，需要 `PTHREAD_PROCESS_SHARED` + robust mutex；`/dev/shm` 默认大小是内存的一半，容器里常被限制。

### 2.10 信号

**结论**：信号是**异步事件通知**，不是数据通道。标准信号（1~31）**不排队**，同一信号连续到来可能只记一次；实时信号（`SIGRTMIN`~`SIGRTMAX`）排队且带值。`SIGKILL` 和 `SIGSTOP` 不可捕获、不可忽略。

| 要点 | 说明 |
| --- | --- |
| `signal` vs `sigaction` | 后者语义明确、可设 `SA_RESTART`/`SA_SIGINFO`，新代码一律用 `sigaction` |
| 处理函数限制 | 只能调 async-signal-safe 函数（不能 `printf`、`malloc`） |
| 慢系统调用 | 被信号打断返回 `EINTR`；`SA_RESTART` 让部分调用自动重启 |
| 信号屏蔽 | `sigprocmask`/`pthread_sigmask` 按线程屏蔽 |
| 多线程投递 | 进程级信号可能被任意一个未屏蔽线程处理 |
| 转 IO | `signalfd` 把信号变成 fd，配合 epoll 统一事件循环 |
| 容器 PID 1 | 默认不注册处理函数的信号会被忽略，`docker stop` 的 SIGTERM 可能不生效 |

**追问：为什么推荐 self-pipe/signalfd？** 信号处理函数里能做的事太少，把信号写进管道/eventfd，由主循环像处理普通 IO 一样处理，逻辑可测试、可复用，也避免了重入问题。

---

## 3. 同步、互斥与死锁

### 3.1 竞态、临界区与原子指令

**结论**：竞态是"结果依赖不可控的调度顺序"，临界区是"访问共享状态的那段代码"。单核靠关抢占，多核必须靠**原子指令 + 内存屏障**；锁只是在这两者之上封装的协议。

| 层次 | 手段 | 说明 |
| --- | --- | --- |
| 硬件 | `lock cmpxchg`（x86）、`LDXR/STXR` 或 LSE 原子（ARM） | 读-改-写不可分割 |
| 编译器 | `atomic_int`、`memory_order_*` | 防止编译器重排 |
| 内核 | spinlock、mutex、RCU、seqlock | 带语义的同步原语 |
| 用户态 | pthread mutex、futex、信号量 | 封装系统调用 |

内存序与 MESI 的细节见 [CPU 架构与内存一致性](../computer-fundamentals/cpu-architecture-and-memory-consistency.md)：**原子性不等于顺序性**，`relaxed` 原子操作仍可能被重排，跨线程发布数据要用 release/acquire。

### 3.2 内核同步原语选型

**结论**：选原语先问三个问题：**能不能睡**（中断上下文不能）、**读多还是写多**、**临界区多长**。

| 原语 | 可睡眠 | 适用 | 代价/边界 |
| --- | --- | --- | --- |
| `spinlock` | 否 | 极短临界区、中断上下文 | 自旋耗 CPU；持锁期间禁止抢占；不能嵌套同类锁 |
| `mutex` | 是 | 可能阻塞的临界区 | 有 owner、可 PI；中断上下文禁用 |
| `rwlock_t` | 否（读写都自旋） | 极短的读多写少临界区 | 读写持锁期间都不能睡眠；写者可能饥饿；缓存行乒乓 |
| `rw_semaphore` | 是（读写都可睡眠） | 读多写少、临界区可能阻塞 | 写者延迟；唤醒开销高于 spinlock |
| `seqlock` | 否 | 读多写少、读侧不能阻塞 | 读者可能重试；写侧要独占 |
| RCU | 读侧不睡 | 读极多写极少 | 内存延迟释放；宽限期管理 |
| `completion` | 是 | 等待某事件完成 | 一次性/可重用 |
| `waitqueue` | 是 | 自定义等待条件 | 需配合锁与唤醒检查 |

**经验法则**：临界区只有几条指令用 spinlock；可能等 IO 用 mutex；读远多于写且能容忍旧值用 RCU；读写都频繁且要一致性强，老老实实 mutex。

### 3.3 futex：用户态锁的内核慢路径

**结论**：`futex`（fast userspace mutex）让**无竞争时完全在用户态完成**加解锁，只有竞争时才进内核排队睡眠。glibc 的 `pthread_mutex`、Java 的 `ReentrantLock`（通过 pthread）都建立在它之上。

```mermaid
sequenceDiagram
    participant T1 as 线程 A（持锁）
    participant U as 用户态原子变量
    participant K as 内核 futex 队列
    participant T2 as 线程 B（等锁）
    T2->>U: CAS 0→1 失败
    T2->>K: FUTEX_WAIT(addr, 0)
    K-->>T2: 挂起，加入哈希桶等待队列
    T1->>U: 解锁 CAS 1→0
    T1->>K: FUTEX_WAKE(addr, 1)
    K-->>T2: 唤醒，重新 CAS
```

关键点：

- `FUTEX_WAIT` 会**原子地**检查值是否仍等于预期，再决定睡眠，避免"检查后、睡眠前"丢唤醒；
- 内核用哈希表按地址分桶（`kernel/futex/core.c`），不占用户可见资源；
- **PI futex**（`FUTEX_LOCK_PI`）实现优先级继承，配合 `rtmutex`；
- **robust futex** 处理"持锁线程崩溃"：内核遍历 robust list 帮它释放用户态锁标记；
- 源码入口：`kernel/futex/core.c#do_futex`、`futex_wait`、`futex_wake`。

**边界**：futex 只解决"睡眠/唤醒"，**不保证公平**，也不防止惊群；`FUTEX_WAKE` 唤醒多个等待者时，只有一个能拿到锁，其余继续睡，这就是"惊群"的来源，需要用户态排队或 `FUTEX_WAKE_OP` 优化。

**追问：为什么不用系统调用实现 mutex？** 每次加解锁都进内核，开销几百 ns~µs；无竞争场景占绝大多数，futex 让这条路径变成一条用户态原子指令，只有真竞争才付内核代价。

### 3.4 用户态同步原语

| 原语 | 语义 | 常见坑 |
| --- | --- | --- |
| mutex | 互斥，owner 才能解锁 | 递归锁要显式配置；忘记解锁用 RAII |
| 条件变量 | 等某条件成立 | **必须 while 循环**，防虚假唤醒和丢唤醒 |
| 信号量 | 计数资源 | 初值写错；`sem_wait` 可被信号打断 |
| 读写锁 | 多读单写 | 写者饥饿；读锁升级会死锁 |
| 屏障 | 等齐 N 个线程 | 线程数不匹配会永久阻塞 |
| 自旋锁（用户态） | 短临界区忙等 | 单核无意义；要配 `pause`/`yield` |

条件变量的正确写法：

```c
pthread_mutex_lock(&m);
while (!ready)                  /* 必须 while，不能 if */
    pthread_cond_wait(&cv, &m); /* 原子释放锁并睡眠，醒来重新持锁 */
/* 消费 ready 保护的数据 */
pthread_mutex_unlock(&m);
```

**追问：为什么 `pthread_cond_wait` 要传 mutex？** 它要在"释放锁"和"进入睡眠"之间保持原子，否则生产者可能在你释放锁后、睡眠前修改条件并 signal，导致丢唤醒。

### 3.5 死锁：四条件、预防、避免、检测（必考）

**结论**：死锁需要同时满足**互斥、持有并等待、不可剥夺、循环等待**四个条件；破坏任意一个即可预防。工程上最常用的是**全局锁顺序**（破坏循环等待）和 **trylock + 回退**（破坏持有并等待）。

| 策略 | 做法 | 代价 |
| --- | --- | --- |
| 预防：破坏互斥 | 无锁结构、只读数据 | 不是所有场景可行 |
| 预防：破坏持有并等待 | 一次性申请所有锁 | 降低并发、可能浪费 |
| 预防：破坏不可剥夺 | `trylock` 失败释放已持有的锁 | 重试、活锁风险 |
| 预防：破坏循环等待 | 全局锁序号，按序加锁 | 需要团队约定与评审 |
| 避免：银行家算法 | 分配前判断是否进入不安全状态 | 需预知最大需求，实际很少用 |
| 检测：资源分配图 | 找环 | 运行时开销；恢复难 |
| 检测：lockdep | 静态+运行时构建锁依赖图 | 仅内核/开发期，有开销 |

```mermaid
flowchart LR
    A["线程 1 持有锁 A"] -->|"请求锁 B"| B["锁 B 被线程 2 持有"]
    B -->|"请求锁 A"| A
    A -.->|"循环等待 → 死锁"| B
```

**边界**：银行家算法在通用 OS 里几乎不用，因为进程的最大资源需求无法准确预知；数据库的行锁死锁用**等待图检测 + 回滚代价最小的事务**；内核用 lockdep 在开发期抓"可能的循环依赖"，生产环境通常关闭。

**追问：死锁和活锁、饥饿的区别？** 死锁是所有人都不动；活锁是都在动但没人前进（如两个线程反复 trylock 失败重试）；饥饿是某个线程长期拿不到资源（如读写锁写者饥饿）。三者排查手段不同：死锁看等待环，活锁看重试日志，饥饿看调度/锁公平性。

### 3.6 排查：lockdep、hung task 与锁竞争

```bash
cat /proc/lockdep_stats                 # 锁依赖统计（需 CONFIG_LOCKDEP）
echo w > /proc/sysrq-trigger            # 打印 D 状态任务栈
cat /proc/1234/stack                    # 内核栈
perf lock record ./app && perf lock report   # 用户态锁竞争
bpftrace -e 'kprobe:mutex_lock { @[comm] = count(); }'
```

- **lockdep**：给每类锁建依赖图，发现 A→B 与 B→A 就报 "possible circular locking dependency"；它抓的是**潜在**死锁，不是已发生。
- **hung task**：`khungtaskd` 定期检查 D 状态超过 `hung_task_timeout_secs`（默认 120 s）的任务并打印栈，是"系统卡住"的第一现场。
- **锁竞争**：`perf lock` 看 wait time 和 contention；`offcputime` 看线程阻塞在哪个栈；Java 用 JFR `jdk.JavaMonitorEnter`。

---

## 4. 内存管理

### 4.1 虚拟内存解决什么

**结论**：虚拟内存给每个进程一个**独立、连续、从 0 开始**的地址空间，带来五件事：隔离、重定位、按需加载、共享（库/COW）、超额分配（overcommit）。代价是地址翻译、页表内存和缺页处理。

| 收益 | 机制 | 代价 |
| --- | --- | --- |
| 隔离 | 每个进程独立页表，用户态不能访问内核页 | 页表切换、TLB 冲刷 |
| 重定位 | 链接地址与物理地址解耦，PIE/ASLR 可行 | 地址翻译开销 |
| 按需加载 | 缺页时才分配/读入 | 缺页延迟、major fault 抖动 |
| 共享 | 共享库代码页、fork COW、`mmap` 文件 | 一致性、COW 复制成本 |
| 超额分配 | 虚拟地址不等于物理页 | OOM 风险 |

**追问：虚拟内存让程序能用到超过物理内存的空间吗？** 能"看到"更大地址空间，但**同时驻留**的物理页仍受内存+swap 限制；overcommit 只是允许"承诺"超过物理内存，真正触碰时可能触发 OOM。

### 4.2 地址空间与多级页表

**结论**：x86-64 经典 4 级页表把 48 位虚拟地址切成 **9/9/9/9/12**：PML4 → PDPT → PD → PT → 页内偏移；每级 512 项、每项 8 字节，一页正好装一张表。5 级页表扩展到 57 位（`LA57`），用户态地址空间从 128 TiB 到 64 PiB。

```mermaid
flowchart LR
    VA["虚拟地址 48 位<br/>9 | 9 | 9 | 9 | 12"] --> P["PML4<br/>CR3 指向"]
    P --> Q["PDPT"]
    Q --> R["PD"]
    R --> S["PT"]
    S --> PA["物理页帧 + 12 位偏移"]
```

PTE 关键位：`Present`（是否在内存）、`RW`（可写）、`User`（用户态可访问）、`Accessed`（供 LRU 参考）、`Dirty`（脏页需回写）、`NX`（不可执行）、`Global`（切换不冲刷）。

**页表内存**：每映射 1 GiB 连续内存，4 KiB 页需要 262144 个 PTE，约 2 MiB 页表；映射 512 GiB 就要约 1 GiB 页表。所以大内存进程的页表本身很可观，`/proc/PID/status` 的 `VmPTE` 能看到。

**边界**：页表是**按需分配**的，不是启动就占满；`mmap` 一个大文件不会立刻分配所有页表；但一旦逐页触碰，页表和物理页都会涨，这是"内存看似被吃光"的常见原因。

### 4.3 TLB 与地址翻译开销

**结论**：TLB 缓存"虚拟页 → 物理页"的翻译结果，命中约 1 个周期；miss 要走 **page walk**（最多 4 次内存访问，通常部分命中缓存），几十到几百周期。TLB 容量决定了大工作集的性能上限；TLB 项数、组相联与 page walk 的硬件细节见 [存储层次与 CPU 缓存](../computer-fundamentals/storage-hierarchy-and-cache.md)。

| 层级 | 典型条目 | 4 KiB 覆盖 | 2 MiB 覆盖 |
| --- | --- | --- | --- |
| L1 dTLB | 64~128 | 256~512 KiB | 128~256 MiB |
| L2 STLB | 1024~2048 | 4~8 MiB | 2~4 GiB |

降低 TLB 压力：

- **大页**：2 MiB/1 GiB，一条 TLB 项覆盖更多内存；数据库缓冲池、JVM 大堆常用；
- **PCID/ASID**：进程切换时不冲刷全部 TLB，只换标签；
- **局部性**：热数据集中，减少跨页跳转；
- **TLB shootdown**：修改页表后要用 IPI 通知其他核失效，跨核频繁改映射很贵（`mprotect`、`munmap` 大区域）。

**追问：为什么数据库喜欢大页？** 缓冲池几十~几百 GB，4 KiB 页时 TLB 只能覆盖几 MB，几乎每次访存都 page walk；2 MiB 页把覆盖提高 512 倍，page walk 大幅减少。代价是内存碎片、分配延迟和"大页内小对象浪费"。

### 4.4 缺页处理流程（必考）

**结论**：CPU 访问的 PTE 无效或权限不足时触发 `#PF`，内核 `exc_page_fault`（x86，`arch/x86/mm/fault.c`，旧名 `do_page_fault`）→ `handle_mm_fault` → `handle_pte_fault` 按情况分派：匿名页首次写、文件页读、swap 换入、COW 写保护、非法访问。

```mermaid
flowchart TD
    A["CPU 访问虚拟地址"] --> B{"PTE Present?"}
    B -- 否 --> C{"地址属于合法 VMA?"}
    C -- 否 --> X["SIGSEGV"]
    C -- 是 --> D{"匿名页 / 文件页 / swap?"}
    D -- 匿名 --> E["do_anonymous_page<br/>分配零页并清零"]
    D -- 文件 --> F["filemap_fault<br/>读 page cache，必要时读磁盘"]
    D -- swap --> G["do_swap_page<br/>从 swap 换入"]
    B -- 是但只读 --> H{"写操作?"}
    H -- 是 --> I["do_wp_page<br/>COW 复制"]
    H -- 否 --> J["权限错误 → SIGSEGV"]
```

| 类型 | 触发 | 成本 | 计数 |
| --- | --- | --- | --- |
| minor fault | 页在内存，只缺映射（COW、按需零页、page cache 命中） | 约 1~3 µs（lmbench 量级） | `minor` |
| major fault | 页不在内存，要读磁盘/swap | 几十 µs~ms | `majflt` |
| invalid | 地址不合法或权限不足 | 进程收信号 | — |

```bash
/usr/bin/time -v ./app          # 看 Minor/Major page faults
pidstat -r -p 1234 1            # minflt/s、majflt/s
cat /proc/vmstat | grep -E 'pgfault|pgmajfault'
```

**边界**：minor fault 也不是免费，高频小缺页（如首次触碰大块内存）会吃掉可观 CPU；`MAP_POPULATE` 可以预缺页，但会拉长启动时间；`madvise(MADV_HUGEPAGE)` 只是建议，内核可能因碎片拒绝。

### 4.5 页面置换与回收

**结论**：物理内存不够时，内核回收**干净的文件页**（直接丢弃，下次再读）和**匿名页**（写 swap），选择依据是近似 LRU。经典实现是 **active/inactive 双链表 + Clock（二次机会）**；6.1 起引入 **MGLRU**，用多代 LRU 降低大内存下的扫描开销。

| 算法 | 思路 | 问题 |
| --- | --- | --- |
| FIFO | 最早进入的先淘汰 | 会淘汰热页 |
| LRU | 最久未用的先淘汰 | 需要精确时间戳，开销大 |
| Clock/二次机会 | 环形扫描，Accessed=1 给第二次机会 | 近似 LRU，实现简单 |
| 双链表 active/inactive | 新页进 inactive，被访问提升到 active | 内核默认框架 |
| MGLRU | 按"代"分层，优先淘汰老代 | 6.1+，大内存更省 CPU |
| workingset | 记录 refault 距离，防止抖动 | 需要额外统计 |

**thrashing（抖动）**：工作集大于可用内存，页面刚换出又被换入，CPU 大量耗在 IO 上。信号：`vmstat` 的 `si/so` 持续非零、`pgmajfault` 高、`workingset_refault` 高、系统"卡但 CPU 不高"。

```bash
vmstat 1                                  # si/so：swap in/out
cat /proc/vmstat | grep -E 'workingset|pgscan|pgsteal'
cat /proc/pressure/memory                 # some/full 的 avg10/60/300
```

**边界**：Linux 会尽量用满内存做 page cache，`free` 的 `free` 很小是**正常**的，看 `available`；`drop_caches` 只应在测试用，生产会清掉热缓存导致性能骤降；容器内存限制下，page cache 也计入 `memory.current`，但压力下可回收。

### 4.6 malloc：brk、mmap 与分配器

**结论**：`malloc` 是**用户态分配器**，不是系统调用。glibc 对小块用 `brk` 扩展堆、对大块用 `mmap` 单独映射（默认阈值 128 KiB，动态调整）；`free` 通常只还给分配器，**不一定还给 OS**。

| 方式 | 适用 | 特点 |
| --- | --- | --- |
| `brk/sbrk` | 小块、连续堆 | 只能从堆顶伸缩，易碎片 |
| `mmap(MAP_ANONYMOUS)` | 大块（≥ 阈值） | 独立映射，`free` 可 `munmap` |
| arena | 多线程 | 每线程一个 arena，默认上限 8×核数，减少锁竞争 |
| tcache | 小对象 | glibc 2.26+，每线程缓存，极快 |
| tcmalloc/jemalloc/mimalloc | 替代分配器 | 分 size class、per-CPU 缓存，降低碎片与锁竞争 |

```bash
MALLOC_ARENA_MAX=2 ./app        # 限制 arena 数，容器里防内存膨胀
malloc_trim(0);                 # 主动把空闲堆还给 OS
cat /proc/PID/smaps | grep -A5 heap
```

**边界**：`free` 不归还 OS 不等于泄漏，分配器留着复用；判断泄漏看 **RSS 长期单调增长**且业务对象数不增长；大量小对象 + 多线程会让 arena 各自膨胀，容器里表现为"内存只涨不降"；`mmap` 阈值以下的大块仍走堆，可能碎片化。

**追问：为什么 `free` 之后 RSS 不降？** 分配器把内存留在 arena/tcache 里备用，避免下次 `malloc` 再向内核要；只有 `malloc_trim`、`munmap` 或进程退出才归还。这是"用内存换速度"的典型取舍。

### 4.7 page cache 与回写

**结论**：文件的读写默认经过 **page cache**：读命中直接拷贝，写先写缓存并标脏，由内核异步回写。page cache 让"第二次读"变快，也让 `write` 成功**不等于落盘**。

| 参数 | 默认 | 作用 |
| --- | --- | --- |
| `vm.dirty_background_ratio` | 10% | 后台回写线程启动阈值 |
| `vm.dirty_ratio` | 20% | 进程同步回写阻塞阈值 |
| `vm.dirty_expire_centisecs` | 3000（30 s） | 脏页最长停留 |
| `vm.dirty_writeback_centisecs` | 500（5 s） | 回写线程唤醒间隔 |
| `read_ahead_kb` | 128 | 预读窗口 |

```bash
grep -E 'Dirty|Writeback|Cached|MemAvailable' /proc/meminfo
vmstat 1                       # bi/bo，cache 列
iostat -x 1                    # 回写造成的写 IO
```

**边界**：page cache 属于**文件**而非进程，容器里统计归属很麻烦；`O_DIRECT` 绕过 cache 但仍有块层队列；`mmap` 写文件后 `msync` 才保证落盘；`fsync` 会同时刷数据和元数据，比 `fdatasync` 贵。

### 4.8 overcommit、OOM killer 与 memory cgroup（必考）

**结论**：Linux 默认允许"承诺"超过物理内存（overcommit），真正分配发生在缺页时；内存实在不够，**OOM killer** 按 `oom_badness` 打分杀进程。容器里则由 **memory cgroup** 先限制，超 `memory.max` 触发 cgroup OOM。

| 机制 | 行为 | 关键文件/参数 |
| --- | --- | --- |
| overcommit=0/1/2 | 启发式（默认）/总是允许/不超过 CommitLimit | `/proc/sys/vm/overcommit_memory` |
| 全局 OOM | 按分数杀进程 | `/proc/PID/oom_score`、`oom_score_adj` |
| cgroup OOM | 组内超限杀进程 | `memory.max`、`memory.events` |
| 软限流 | 超 `memory.high` 限流+回收，不杀 | `memory.high` |
| 组杀 | `memory.oom.group=1` 整组杀 | 避免半死状态 |

`oom_badness` 按 **RSS + swap + 页表** 计分，再加上按 `totalpages/1000` 缩放的 `oom_score_adj`（-1000~1000）。所以"最占内存的进程"最容易被杀，但不绝对——`oom_score_adj=-1000` 直接豁免（返回 `LONG_MIN`，如 sshd、监控 agent）。

```bash
dmesg -T | grep -i -E 'oom|killed process'
cat /sys/fs/cgroup/foo/memory.events     # oom / oom_kill 计数
echo 1G > /sys/fs/cgroup/foo/memory.reclaim
```

**边界**：`overcommit_memory=2` 会让 `fork`/`mmap` 更容易失败，Redis、JVM 等按虚拟内存预留的进程可能起不来；OOM killer 是**最后手段**，不是内存管理策略；容器里 page cache 计入 limit，但可回收，不能只看 `memory.current` 判断泄漏。

**追问：为什么容器里 OOM 了但宿主还有内存？** 因为限制在 cgroup 层，容器到达 `memory.max` 就触发组内 OOM，与宿主总内存无关；反过来，宿主 OOM 也可能先杀容器里的大进程。

### 4.9 大页、KSM、zswap 与内存压缩

| 技术 | 作用 | 代价 |
| --- | --- | --- |
| THP（2 MiB） | 自动合并大页，减少 TLB miss | 内存浪费、compaction 抖动、延迟尖刺 |
| mTHP（6.7） | 16K/32K/64K 等多尺寸 | 收益小于 2 MiB，但浪费也小 |
| hugetlbfs | 预留 1 GiB/2 MiB 大页 | 需预先分配，不能灵活回收 |
| KSM | 合并内容相同的匿名页 | CPU 开销，侧信道风险 |
| zswap | swap 前先压缩，存在 RAM | 压缩 CPU 开销，需调 pool |
| zram | 用 RAM 当块设备 | 占内存，压缩比取决于数据 |

```bash
cat /sys/kernel/mm/transparent_hugepage/enabled
grep -E 'AnonHugePages|HugePages' /proc/meminfo
cat /sys/kernel/mm/transparent_hugepage/hugepages-64kB/enabled
```

**边界**：THP 的 `khugepaged` 和内存 compaction 会周期性占 CPU，表现为"无故尖刺"；数据库通常用 `madvise` 或 hugetlbfs 而不是 `always`；KSM 在云多租户里有跨租户侧信道争议；zswap 的压缩率低时反而增加延迟。

---

## 5. 文件系统与 IO

### 5.1 VFS 四对象

**结论**：Linux 用 **VFS** 抽象所有文件系统，四个核心对象：`super_block`（一个挂载的文件系统）、`inode`（一个文件的元数据）、`dentry`（目录项，路径的一部分）、`file`（一次打开的文件描述，含偏移和 flags）。

```mermaid
flowchart LR
    P["进程 fd 表"] --> F["struct file<br/>偏移 / flags / f_op"]
    F --> D["struct dentry<br/>名字 → inode"]
    D --> I["struct inode<br/>权限 / 大小 / 块指针"]
    I --> S["struct super_block<br/>文件系统实例"]
    S --> B["块设备 / 网络 / 内存后端"]
```

- `file` 是"打开实例"，`fork` 后父子共享同一个 `file`（共享偏移），`open` 两次得到两个 `file`（各自偏移）；
- `dentry` 有缓存（dcache），路径解析先查缓存，未命中才读目录；
- `inode` 有唯一编号，硬链接就是多个 dentry 指向同一 inode；
- `super_block` 对应一次 `mount`，同一个文件系统可挂载多次。

### 5.2 inode、硬链接与软链接（必考）

**结论**：inode 存文件**元数据 + 数据块位置**，不存文件名；文件名在目录项里。**硬链接**是多个目录项指向同一 inode（`nlink` 加一），**软链接**是独立 inode，内容是被链接路径。

| 维度 | 硬链接 | 软链接 |
| --- | --- | --- |
| inode | 与目标相同 | 独立 inode |
| 跨文件系统 | 不可以 | 可以 |
| 链接目录 | 通常不允许 | 可以 |
| 目标删除 | 数据仍在，直到 `nlink=0` 且无打开 fd | 悬空链接（dangling） |
| 创建 | `ln target link` | `ln -s target link` |
| 大小 | 不额外占空间 | 占一个 inode + 路径长度 |

```bash
stat file                 # 看 Inode、Links
df -i                     # inode 使用率；满了新建文件会失败
lsof +L1                  # 找"已删除但仍被打开"的文件
```

**边界**：ext4 默认 inode 数在 `mkfs` 时固定，海量小文件可能**磁盘没满但 inode 耗尽**；`nlink=0` 的文件只要还有进程打开就仍占空间，`du` 看不到、`lsof +L1` 能看到；软链接的权限位无意义（Linux 用目标权限）。

### 5.3 fd 与打开文件表

**结论**：fd 是**进程 fd 表的下标**，指向系统级 `struct file`；`file` 再指向 dentry/inode。fd 是进程资源，`file` 可以被多个 fd/进程共享。

| 操作 | 效果 |
| --- | --- |
| `open` | 新建 `file`，返回最小可用 fd |
| `dup/dup2` | 复制 fd，指向同一 `file`（共享偏移） |
| `fork` | 子进程复制 fd 表，共享 `file` |
| `close` | 删 fd 表项，`file` 引用计数减一 |
| `O_CLOEXEC` | `exec` 时自动关闭，防泄漏到子程序 |

```bash
ulimit -n                        # 进程 fd 软限制，常见 1024
cat /proc/sys/fs/file-max        # 系统级上限
lsof -p 1234 | wc -l
ls -l /proc/1234/fd | tail
```

**边界**：fd 泄漏的典型症状是"运行几天后 accept 失败、报 `Too many open files`"；容器里 `nofile` 受 runtime 和 systemd 双重限制；`select` 的 `FD_SETSIZE` 是编译期常量（通常 1024），和 `ulimit -n` 不是一回事。

### 5.4 持久性：journal、fsync 与 writeback（必考）

**结论**：`write` 只把数据写进 page cache 就返回；**`fsync`** 才保证数据和元数据落到持久介质，**`fdatasync`** 只保证数据 + 检索所需的最小元数据（可跳过 mtime 等）。文件系统的 **journal** 保证崩溃后元数据一致，但不等于数据不丢。

| 调用 | 刷什么 | 成本 |
| --- | --- | --- |
| `write` | page cache | 极低，可能丢 |
| `fdatasync` | 数据 + 必要元数据 | 中 |
| `fsync` | 数据 + 全部元数据 | 高 |
| `syncfs` | 整个文件系统 | 很高 |
| `O_SYNC` | 每次 write 都同步 | 最高，慎用 |

ext4 三种日志模式：

| 模式 | 日志内容 | 数据一致性 | 性能 |
| --- | --- | --- | --- |
| `journal` | 元数据 + 数据 | 最强 | 最慢（数据写两次） |
| `ordered`（默认） | 只记元数据，但数据先于元数据提交 | 不会出现"元数据指向旧数据" | 折中 |
| `writeback` | 只记元数据 | 崩溃后可能读到旧数据 | 最快 |

**边界**：`fsync` 在 NVMe 上约几十~几百 µs，HDD 上毫秒级；每次请求都 `fsync` 会让吞吐被 IOPS 锁死，数据库用**组提交（group commit）** 摊薄；`fsync` 成功也不代表 RAID 卡缓存已落盘（需 BBU/写透）；容器里 `fsync` 到宿主磁盘，延迟受邻居影响。

**追问：为什么数据库既要 WAL 又要 fsync？** WAL 保证"先写日志再改数据页"的顺序，崩溃后能重放；`fsync` 保证日志真的落盘。只写 WAL 不 `fsync`，掉电仍可能丢最近事务。

### 5.5 buffered、O_DIRECT 与 mmap

| 方式 | 路径 | 优点 | 缺点 |
| --- | --- | --- | --- |
| Buffered | 用户 ↔ page cache ↔ 磁盘 | 简单、命中快、预读 | 双拷贝、回写不可控 |
| `O_DIRECT` | 用户 ↔ 块层（DMA） | 绕过 cache、延迟可控 | 地址/大小/偏移要对齐，失去预读 |
| `mmap` | 用户直接访问 page cache | 零拷贝、随机访问方便 | 缺页、`SIGBUS`、回写不可控 |

`O_DIRECT` 的对齐要求通常是**逻辑块大小**（512 B 或 4 KiB），未对齐会 `EINVAL`；`mmap` 的文件被 `truncate` 后访问越界页会 `SIGBUS`，不是 `SIGSEGV`。

**边界**：`O_DIRECT` 不等于"更快"，小随机 IO 可能更慢；`mmap` 适合读多写少的大文件，写多时缺页和回写抖动明显；数据库的 doublewrite、WAL 通常自己管理缓存，才用 `O_DIRECT`。

### 5.6 块层与 IO 调度

**结论**：块层把文件系统的 `bio` 合并、排序后发给设备。**blk-mq** 为多核/多队列设备设计：每 CPU 一个软件队列，映射到硬件队列；NVMe 常有几十个队列、每队列深达 64K。调度器可选 `none`、`mq-deadline`、`kyber`、`bfq`；块层与 PCIe/DMA、IOPS 度量的衔接见 [总线、IO 与性能度量](../computer-fundamentals/bus-io-and-performance-metrics.md)。

| 调度器 | 思路 | 适用 |
| --- | --- | --- |
| `none` | 不排序，直接下发 | NVMe 等低延迟多队列设备（常见默认） |
| `mq-deadline` | 保证读/写截止时间 | 通用块设备 |
| `kyber` | 按延迟目标限流 | 快速设备 |
| `bfq` | 按权重公平分配带宽 | 桌面/交互、慢设备 |

```bash
cat /sys/block/nvme0n1/queue/scheduler
iostat -x 1                 # r_await/w_await/aqu-sz/%util
```

**边界**：`%util` 是"设备忙时间比例"，多队列设备即使 100% 也不代表饱和；`await` 包含排队时间，队列深时升高是正常的；`none` 不是"没有调度"，只是不做排序合并。

---

## 6. 高性能 IO 与网络

### 6.1 五种 IO 模型

**结论**：按"等待数据"和"拷贝数据"两个阶段是否阻塞，分成阻塞、非阻塞、IO 多路复用、信号驱动、异步五类。前四种都是**同步 IO**（数据拷贝阶段仍阻塞），只有 POSIX AIO/io_uring 才是真正异步。

```mermaid
flowchart TB
    A["应用发起 read"] --> B{"数据就绪?"}
    B -- 否，阻塞 --> C["阻塞 IO：睡到就绪"]
    B -- 否，轮询 --> D["非阻塞 IO：返回 EAGAIN，反复试"]
    B -- 否，注册监听 --> E["多路复用：select/poll/epoll 等就绪"]
    B -- 否，注册信号 --> F["信号驱动：SIGIO 通知"]
    B -- 否，提交请求 --> G["异步 IO：内核完成后通知"]
    C --> H["内核拷贝到用户缓冲区"]
    D --> H
    E --> H
    F --> H
    G --> I["内核直接完成，用户收完成事件"]
```

| 模型 | 等待阶段 | 拷贝阶段 | 典型接口 |
| --- | --- | --- | --- |
| 阻塞 | 阻塞 | 阻塞 | `read` 默认 |
| 非阻塞 | 轮询 | 阻塞 | `O_NONBLOCK` |
| 多路复用 | 阻塞在 `select/epoll` | 阻塞 | `select/poll/epoll` |
| 信号驱动 | 异步通知 | 阻塞 | `SIGIO` + `F_SETSIG` |
| 异步 | 不阻塞 | 不阻塞 | `io_uring`、POSIX AIO |

### 6.2 select、poll、epoll（必考）

| 维度 | select | poll | epoll |
| --- | --- | --- | --- |
| fd 上限 | `FD_SETSIZE`（通常 1024） | 无硬上限 | 无硬上限（受 `ulimit -n` 与系统级 `fs.epoll.max_user_watches` 限制） |
| 数据结构 | 位图，每次传入/传出 | 数组 | 内核红黑树 + 就绪链表 |
| 每次调用 | O(n) 遍历 + 拷贝 | O(n) 遍历 | 只返回就绪 fd，O(1) 取事件 |
| 增删监听的成本 | 每次重设 | 每次重设 | `epoll_ctl` O(log n) |
| 触发模式 | 水平触发 | 水平触发 | LT / ET |
| 跨线程 | fd_set 需自己同步 | 同左 | 一个 epoll 可多线程共享 |
| `fork` 后 | 子进程继承 | 继承 | 继承但事件归属需注意 |

### 6.3 epoll 内部与 LT/ET

**结论**：`epoll` 在内核维护一个 `eventpoll`：**红黑树**存所有被监听的 fd，**就绪链表**存已就绪的 fd；网卡收到数据时回调 `ep_poll_callback` 把 fd 挂到就绪链表，`epoll_wait` 只需取链表，所以"fd 越多越慢"的问题被消除。

```mermaid
flowchart LR
    A["epoll_create<br/>创建 eventpoll"] --> B["epoll_ctl(ADD)<br/>fd 插入红黑树"]
    B --> C["网卡/管道就绪<br/>ep_poll_callback"]
    C --> D["fd 挂入 rdllist 就绪链表"]
    D --> E["epoll_wait<br/>取就绪链表，O(1)"]
    E --> F["水平触发：没处理完下次还报"]
    E --> G["边缘触发：只报一次，必须读到 EAGAIN"]
```

| 模式 | 行为 | 要求 |
| --- | --- | --- |
| LT（默认） | fd 仍可读/写就持续通知 | 可以只读一部分 |
| ET | 状态变化时只通知一次 | fd 必须非阻塞，循环读到 `EAGAIN` |
| `EPOLLONESHOT` | 触发一次后自动失活，需重新 `epoll_ctl` | 多线程下保证一个 fd 只被一个线程处理 |
| `EPOLLEXCLUSIVE` | 多个 epoll 监听同一 fd 时只唤醒一个 | 缓解 accept 惊群 |

**追问：epoll 为什么快？** 三个原因：① 监听集合常驻内核，不用每次把全部 fd 传进来；② 就绪事件由回调驱动，`epoll_wait` 只处理就绪者，复杂度与"活跃 fd 数"相关而非"总 fd 数"；③ 内核与用户共享 mmap 就绪队列（早期实现），减少拷贝。

**边界**：fd 很少（几十个）且都很活跃时，epoll 不一定比 poll 快；ET 漏读会导致连接"假死"；`epoll_ctl` 频繁增删（短连接）开销可观；`epoll_wait` 返回后到处理完之间，事件可能已过期，要处理 `EAGAIN`。

### 6.4 零拷贝（必考）

**结论**："零拷贝"指**减少 CPU 参与的数据拷贝次数**，不是真的完全不拷贝。传统 `read + write` 要 4 次拷贝、4 次上下文切换；`sendfile` 把"内核缓冲区 → 用户缓冲区 → socket 缓冲区"省掉，CPU 拷贝从 2 次降到 0~1 次。

| 方式 | 数据拷贝 | 上下文切换 | 适用 |
| --- | --- | --- | --- |
| `read` + `write` | 4 次（2 DMA + 2 CPU） | 4 次 | 通用，需处理数据 |
| `mmap` + `write` | 3 次（2 DMA + 1 CPU） | 4 次 | 用户需读写文件内容 |
| `sendfile` | 1 次 CPU + 2 次 DMA；SG-DMA 时 0 CPU + 2 DMA | 2 次 | 文件 → socket，不修改内容 |
| `splice` | CPU 0 次 + DMA 2 次（经管道中转，不落用户态） | 4 次（两次 syscall） | 任意两个 fd 之间 |
| `MSG_ZEROCOPY` | 用户页直接 DMA 发送 | 2 次 | 大块发送，需处理完成通知 |

```c
/* sendfile：文件内容直接送到 socket，用户态不碰数据 */
ssize_t n = sendfile(sockfd, filefd, &offset, count);
```

**边界**：`sendfile` 不能修改数据（TLS、压缩、协议头要另想办法）；小文件收益有限；目标通常是 socket（2.6.33 起也可以是普通文件）；文件被截断时可能短读；Kafka 用 `sendfile` 的前提是"消息原样发送、不经过应用层改写"，见 [Kafka 零拷贝](../kafka/high-performance-and-zero-copy.md)。

**追问：零拷贝为什么还要 2 次 DMA？** 磁盘 → page cache 一次 DMA，page cache → 网卡一次 DMA；CPU 不再搬运，但数据物理上仍要经过内存。支持 SG-DMA 的网卡可以直接从 page cache  gather 发送，CPU 拷贝为 0。

### 6.5 io_uring（热门）

**结论**：`io_uring`（5.1 起）用**共享内存的提交队列（SQ）和完成队列（CQ）** 把"提交请求"和"收割结果"变成用户态读写环形缓冲区，批量提交、可选内核轮询（SQPOLL），大幅减少系统调用次数。

| 能力 | 说明 |
| --- | --- |
| SQ/CQ 环 | 用户态生产 SQE、消费 CQE，`io_uring_enter` 批量提交 |
| SQPOLL | 内核线程轮询 SQ，提交零 syscall（5.11~5.12 非 root 需 `CAP_SYS_NICE`，5.13+ 普通用户可用，仍受 memlock 等限制） |
| 注册缓冲区/文件 | `IORING_REGISTER_BUFFERS/FILES`，避免每次固定内存和 fd |
| provided buffers | 内核从用户预备的缓冲池取 buffer，适合收包 |
| multishot | 一次提交多次完成（accept 5.19、recv 6.0） |
| 链式/零拷贝 | `IOSQE_IO_LINK` 顺序执行；`IORING_OP_SEND_ZC`（6.0） |

```c
/* liburing 简化骨架：提交一个 read，收割完成事件 */
struct io_uring ring;
io_uring_queue_init(256, &ring, 0);
struct io_uring_sqe *sqe = io_uring_get_sqe(&ring);
io_uring_prep_read(sqe, fd, buf, len, 0);
io_uring_submit(&ring);
struct io_uring_cqe *cqe;
io_uring_wait_cqe(&ring, &cqe);
/* 处理 cqe->res，然后 io_uring_cqe_seen */
```

**边界**：内核版本要求高（新特性各有起始版本）；`seccomp` 默认可能拦截 `io_uring_setup`；`kernel.io_uring_disabled` 可整体禁用（0 允许/1 仅特权或组/2 全部禁止），部分发行版因安全面收紧了默认；调试工具和语言绑定不如 epoll 成熟；SQPOLL 占一个核。

**追问：io_uring 会取代 epoll 吗？** 短期不会。epoll 生态成熟、语义简单，适合"事件驱动 + 非阻塞 fd"；io_uring 适合高 IOPS、低延迟、批量提交的场景（存储、代理）。两者也能配合：用 io_uring 做文件 IO，用 epoll 做网络。

---

## 7. 内核机制与容器

### 7.1 系统调用机制

**结论**：系统调用是用户态进入内核的**唯一稳定入口**。x86-64 用 `syscall` 指令：系统调用号放 `rax`，参数按 `rdi/rsi/rdx/r10/r8/r9`，返回值在 `rax`，`rcx`/`r11` 被破坏；AArch64 用 `svc #0`，号在 `x8`，参数 `x0~x5`。

```c
/* 用户态看是函数调用，实际由 libc 生成 syscall 指令 */
ssize_t n = write(fd, buf, len);
```

| 环节 | 动作 |
| --- | --- |
| 入口 | 切内核栈、保存用户寄存器、按号查 `sys_call_table` |
| 校验 | 指针/长度/权限检查（`copy_from_user`） |
| 执行 | 调用具体实现 `SYSCALL_DEFINE*` |
| 返回 | 恢复寄存器、处理信号、`sysret`/`eret` |

空调用约 **50~150 ns**；叠加 KPTI、seccomp、Spectre 缓解后常见几百 ns~1 µs（lmbench 量级，随 CPU 与配置变化）；`clock_gettime` 这类通过 vDSO 的调用只有几十 ns。优化手段：批量（`sendmmsg`、`readv`）、vDSO、io_uring、减少不必要的 `stat`/`open`。

**追问：为什么 `strace` 会拖慢程序？** 它用 `ptrace` 让每次系统调用都陷入调试器，上下文切换和信号 stops 成倍增加，I/O 密集程序可能慢一个数量级；生产排查优先 eBPF/perf。

### 7.2 中断与下半部

**结论**：硬件中断要"快进快出"：上半部（hardirq）关中断执行最关键操作，耗时逻辑推到下半部。下半部有 **softirq**（可并发、不可睡眠）、**tasklet**（同类型串行，逐步被淘汰）、**workqueue**（进程上下文、可睡眠）、**threaded IRQ**（中断线程化）。

| 机制 | 上下文 | 可睡眠 | 适用 |
| --- | --- | --- | --- |
| hardirq | 中断上下文 | 否 | 应答设备、抓包、唤醒下半部 |
| softirq | 软中断上下文 | 否 | 网络收包、块层完成、RCU |
| tasklet | 软中断上下文 | 否 | 老驱动，逐渐退出 |
| workqueue | 进程上下文 | 是 | 需要睡眠的后续处理 |
| threaded IRQ | 内核线程 | 是 | 大部分设备的中断处理 |

```bash
cat /proc/interrupts        # 每 CPU 中断计数，看是否集中
cat /proc/softirqs          # NET_RX/TIMER/RCU 等分布
mpstat -I SUM -P ALL 1      # 中断/软中断占比
```

**边界**：中断集中在 CPU0 会导致单核打满，用 `irqbalance`/`smp_affinity` 分散；高 PPS 下 NAPI 轮询比"每包一中断"更划算；softirq 长时间占用会造成调度延迟（`ksoftirqd` 高 CPU）。

### 7.3 内核可编程：模块、ftrace 与 eBPF

| 手段 | 能做什么 | 代价 |
| --- | --- | --- |
| 内核模块 | 加驱动/改行为 | 崩溃风险、签名/taint、需重编 |
| ftrace | 函数跟踪、延迟分析 | 开销随探针数增长 |
| perf | PMU 采样、tracepoint | 需权限，容器常不可见 |
| eBPF | 可编程挂到 kprobe/uprobe/tracepoint/XDP/cgroup | verifier 限制、内核版本依赖 |
| sched_ext | 用 BPF 写调度器（6.12+） | ABI 不稳定，出错回退公平类 |

eBPF 的价值在于**不改内核、不重启、低开销**地观测和拦截；verifier 保证不会死循环/越界，JIT 编译成本地码。常用工具：`bpftrace`、`bcc`、`libbpf` + CO-RE。

```bash
bpftrace -e 'tracepoint:syscalls:sys_enter_openat { @[comm] = count(); }'
bpftrace -e 'kprobe:vfs_read { @[comm, pid] = count(); }'
```

**边界**：eBPF 需要 `CAP_BPF`/`CAP_PERFMON`（或 root），容器默认不给；高频 kprobe 有开销，生产用采样/聚合；内核结构体布局变化要靠 BTF/CO-RE 适配；eBPF 是观测工具，不应承载业务逻辑。另外，**Rust for Linux** 自 6.1 起进入主线（先基础设施、后驱动），目标是内存安全，但内核主体仍是 C，短期不会重写。

### 7.4 namespace：容器的隔离底座

**结论**：namespace 让一组进程看到**独立的全局资源视图**。Linux 有 8 种：mount、UTS、IPC、PID、network、user、cgroup、time。

| namespace | 隔离内容 | 起始版本 | 典型用途 |
| --- | --- | --- | --- |
| mount | 挂载点 | 2.4.19 | 容器根文件系统 |
| UTS | hostname/domainname | 2.6.19 | 容器主机名 |
| IPC | System V IPC/POSIX 消息队列 | 2.6.19 | 隔离共享内存 |
| PID | 进程 ID 空间 | 2.6.24 | 容器内 PID 从 1 开始 |
| network | 网卡、路由、端口 | 2.6.24 | 容器独立网络栈 |
| user | UID/GID、capabilities | 3.8 | rootless 容器 |
| cgroup | cgroup 视图 | 4.6 | 隐藏宿主 cgroup |
| time | 系统时间/单调时钟偏移 | 5.6 | 迁移/快照一致性 |

```bash
unshare --pid --fork --mount-proc bash    # 新建 PID+mount ns
nsenter -t 1234 -n ss -lntp               # 进入容器网络 ns
ls -l /proc/1234/ns/
```

**user namespace 的安全边界**：容器内 root 映射到宿主非特权 UID，容器内"root"不能直接改宿主文件；但 userns 扩大了内核攻击面，历史上多次提权 CVE，部分发行版（Ubuntu 23.10+）用 AppArmor 限制非特权 userns。

### 7.5 cgroup v1 vs v2 与 PSI

**结论**：cgroup 限制/统计一组进程的资源。**v2 是统一层级**：一个进程一条路径，控制器按需启用；v1 每种资源一棵树，组合困难。现代发行版默认 v2，容器运行时也以 v2 为主。

| 维度 | v1 | v2 |
| --- | --- | --- |
| 层级 | 每控制器一棵树 | 单一 unified 树 |
| CPU 限额 | `cpu.cfs_quota_us/period_us` | `cpu.max`（默认 `max 100000`） |
| CPU 权重 | `cpu.shares` | `cpu.weight`（1~10000，默认 100） |
| 内存 | `memory.limit_in_bytes` | `memory.max`/`memory.high` |
| IO | `blkio.throttle.*` | `io.max`（rbps/wbps/riops/wiops） |
| 进程数 | `pids.max` | `pids.max`（同） |
| 压力 | 无统一接口 | `cpu.pressure`/`memory.pressure`/`io.pressure` |

```bash
cat /sys/fs/cgroup/foo/cpu.max          # 50000 100000 → 0.5 核
cat /sys/fs/cgroup/foo/cpu.stat         # nr_periods / nr_throttled / throttled_usec
cat /sys/fs/cgroup/foo/memory.current
cat /sys/fs/cgroup/foo/memory.events    # oom / oom_kill
cat /proc/pressure/io                   # some/full avg10/60/300
```

**PSI** 比 load average 更能区分"忙"和"等"：`some` 表示至少一个任务在等，`full` 表示所有任务都在等（CPU 无 full）；`avg10/60/300` 是衰减平均。容器编排常用 PSI 做驱逐和弹性。

### 7.6 容器 vs 虚拟机（必考）

**结论**：容器是**共享宿主内核的进程隔离**（namespace + cgroup + capabilities + seccomp + LSM + rootfs），虚拟机是**硬件虚拟化出的独立内核**。容器轻、启动快、密度高，但隔离弱、内核共享；VM 隔离强、可跑不同内核，但启动慢、开销大。

| 维度 | 容器 | 虚拟机 |
| --- | --- | --- |
| 隔离层 | namespace/cgroup/seccomp | Hypervisor + 虚拟硬件 |
| 内核 | 共享宿主 | 各自独立 |
| 启动 | 毫秒~秒 | 秒~分钟 |
| 密度 | 高 | 中 |
| 安全边界 | 较弱（内核漏洞可逃逸） | 较强 |
| 迁移 | 镜像可移植，状态难迁 | 可整机迁移 |
| 典型 | Docker/containerd + runc | KVM/VMware/Xen |

安全容器方案：

| 方案 | 思路 | 代价 |
| --- | --- | --- |
| Kata Containers | 每个 Pod 一个轻量 VM，内含 agent | 启动/内存开销高于 runc |
| Firecracker | 极简 microVM，官方称 ~125 ms 启动、VMM 开销 <5 MiB | 设备模型有限 |
| gVisor | 用户态内核拦截 syscall | 兼容性/性能有损 |

容器的根文件系统通常由 **overlayfs** 联合挂载：镜像层只读、可写层 copy-up，删容器即丢可写层，所以数据要用 volume 持久化。

**追问：容器里的 root 是宿主 root 吗？** 默认不是同一个"能力集"：容器 root 受 capabilities、seccomp、LSM 限制，且常配 user namespace 映射到非特权 UID；但 `--privileged` 或挂载宿主敏感路径会大幅削弱边界，内核漏洞仍可能逃逸。

### 7.7 容器 CPU throttling（热门）

**结论**：`cpu.max` 是**配额**不是预留：每个 period（默认 100 ms）内最多用 quota 微秒，用完就被 throttle 到下一个 period。表现为 P99 尖刺、GC/编译线程被限、`cpu.stat` 的 `nr_throttled`/`throttled_usec` 上升。

```bash
cat /sys/fs/cgroup/cpu.max
cat /sys/fs/cgroup/cpu.stat
# nr_periods 1000
# nr_throttled 120
# throttled_usec 2400000
```

**边界与解法**：

- 配额太小 + 多线程突发（JVM GC、Go GC、编译）→ 一个 period 内瞬间用完；
- 调大 quota 或改用 `cpu.weight`（软权重）而不是硬限；
- 用 `cpuset` 绑核，避免跨 NUMA；
- JVM 用 `-XX:ActiveProcessorCount` 对齐配额，Go 1.25 起自动识别 cgroup；
- 监控 `throttled_usec` 占比，而不是只看 CPU 使用率。

**追问：为什么容器里 CPU 用不满但延迟高？** 可能是被 throttle（quota 用完）、被 steal（宿主超卖）、或 D 状态等 IO；三者分别看 `cpu.stat`、`steal` 列、`/proc/PID/stack`。

---

## 8. 工程场景与排查

### 8.1 USE 方法与工具链

**结论**：排查先按 **USE**（Utilization、Saturation、Errors）逐资源过一遍：CPU、内存、磁盘、网络。不要一上来猜代码。

| 资源 | Utilization | Saturation | Errors | 工具 |
| --- | --- | --- | --- | --- |
| CPU | `us+sy`、`mpstat` | runqueue、`runqlat` | `dmesg` MCE | `top`、`mpstat`、`perf` |
| 内存 | `MemAvailable`、`memory.current` | `si/so`、`memory.pressure` | OOM、`memory.events` | `free`、`vmstat`、`smem` |
| 磁盘 | `%util`、`iostat` | `aqu-sz`、`await` | `dmesg` IO error | `iostat`、`biolatency` |
| 网络 | 带宽、`sar -n DEV` | 重传、`ss -ti` | drops、`ethtool -S` | `ss`、`sar`、`tcpdump` |

### 8.2 CPU 与负载

**结论**：`load average` 统计的是**可运行（R）+ 不可中断睡眠（D）** 的任务数，不是 CPU 使用率。load 高但 CPU 空闲，通常是 D 状态卡在 IO/锁；`us` 高是用户态计算，`sy` 高是系统调用/内核，`wa` 高是等 IO，`st` 高是被虚拟化偷走。

```bash
uptime; mpstat -P ALL 1; pidstat -u -w -p 1234 1
perf top -g
perf record -F 99 -g -p 1234 -- sleep 30
```

**追问：load average 多少算高？** 相对核数看：8 核 load 8 表示跑满，load 16 表示有明显排队；但 D 状态会让 load 虚高，要结合 `vmstat` 的 `r/b` 和 `pidstat` 判断。

### 8.3 内存

| 症状 | 先看 | 可能原因 |
| --- | --- | --- |
| 可用内存低但系统正常 | `MemAvailable`、`Cached` | page cache 占满，正常 |
| 频繁 swap | `si/so`、`pgmajfault` | 工作集超内存、swappiness 不当 |
| OOM | `dmesg`、`memory.events` | 泄漏、堆外内存、limit 太小 |
| RSS 持续涨 | `smaps_rollup`、`pmap` | 泄漏、arena 膨胀、缓存无界 |
| 内核内存高 | `slabtop`、`/proc/meminfo` | dentry/inode 缓存、驱动泄漏 |

### 8.4 IO

**结论**：`iowait` 是"CPU 空闲且有未完成 IO"的时间比例，**不等于 IO 慢**；IO 慢要看 `await`、`aqu-sz`、设备延迟分布，区分文件系统、块层、设备。

```bash
iostat -x 1
biolatency-bpfcc 10          # 块 IO 延迟直方图
biosnoop-bpfcc               # 每个 IO 的进程/设备/延迟
filetop-bpfcc                # 按文件统计读写
```

**边界**：云盘有 IOPS/带宽配额，短时突发后断崖；`%util` 对多队列设备失真；`fsync` 延迟要看应用栈，不只看设备。

### 8.5 容器环境陷阱

| 现象 | 原因 | 应对 |
| --- | --- | --- |
| CPU 用不满但延迟高 | cgroup throttling | 看 `cpu.stat`，调 quota/weight |
| `nproc` 是宿主核数 | 容器没做 CPU 感知 | JVM/Go 用 cgroup 感知参数 |
| `free`/`top` 是宿主数据 | `/proc` 未隔离 | 读 cgroup 文件、`systemd-cgtop` |
| page cache 算进 limit | cgroup 内存统计包含 file | 区分 anon/file，必要时 `memory.reclaim` |
| PMU 不可见 | 虚拟化/权限 | 用软件事件、eBPF、厂商监控 |
| steal 高 | 宿主超卖 | 独享型实例、看 `st` |

---

## 9. 快问快答 40 题

| # | 问题 | 一句话答案 |
| --- | --- | --- |
| 1 | 操作系统四大职责 | 抽象、复用、隔离保护、统一接口 |
| 2 | 宏内核 vs 微内核 | 全部在内核态 vs 只留最小核心，服务在用户态 |
| 3 | 用户态如何进内核 | 系统调用、异常、中断三个受控入口 |
| 4 | 进程和线程的本质区别 | 资源分配单位 vs 调度单位；Linux 都是 task_struct |
| 5 | 协程为什么轻 | 用户态调度，不陷入内核，栈小 |
| 6 | PCB 里有什么 | 状态、mm、files、信号、凭证、调度实体 |
| 7 | D 状态为什么杀不掉 | 不可中断睡眠，等 IO/锁，信号唤不醒 |
| 8 | 僵尸进程怎么办 | 父进程 wait；或让 init/subreaper 接管 |
| 9 | fork 的 COW 是什么 | 共享只读页，写时复制 |
| 10 | fork 后能调 malloc 吗 | 不能（多线程下可能死锁），只能 async-signal-safe |
| 11 | 上下文切换成本 | 线程 1~3 µs，进程 2~10 µs（lmbench 量级），外加缓存/TLB 污染 |
| 12 | CFS 的核心 | vruntime 最小者优先，按 nice 权重分配 |
| 13 | EEVDF 改了什么 | lag 资格 + 虚拟截止时间，6.6 起替代 CFS |
| 14 | 实时调度有哪些 | SCHED_FIFO/RR/DEADLINE，配 RT throttling |
| 15 | 优先级反转怎么解 | 优先级继承/天花板，Mars Pathfinder 案例 |
| 16 | 线程数怎么定 | CPU 密集≈核数；IO 密集用 Little 定律 |
| 17 | 进程间通信方式 | pipe/FIFO/消息队列/共享内存/socket/eventfd |
| 18 | 标准信号会排队吗 | 不会；实时信号才排队 |
| 19 | 自旋锁和互斥锁区别 | 忙等不可睡 vs 睡眠可调度 |
| 20 | futex 为什么快 | 无竞争纯用户态，竞争才进内核睡眠 |
| 21 | 条件变量为什么用 while | 防虚假唤醒和丢唤醒 |
| 22 | 死锁四个条件 | 互斥、持有并等待、不可剥夺、循环等待 |
| 23 | 银行家算法做什么 | 分配前判断是否进入不安全状态 |
| 24 | lockdep 抓什么 | 锁依赖图中的潜在循环，不是已发生死锁 |
| 25 | 虚拟内存解决什么 | 隔离、重定位、按需、共享、overcommit |
| 26 | 四级页表怎么切地址 | 9/9/9/9/12，每级 512 项 |
| 27 | TLB 是什么 | 页表项缓存，miss 走 page walk |
| 28 | minor vs major fault | 页在内存缺映射 vs 要读磁盘/swap |
| 29 | LRU 在 Linux 怎么近似 | active/inactive + Clock，6.1 起 MGLRU |
| 30 | malloc 用 brk 还是 mmap | 小块 brk，大块 mmap，阈值约 128 KiB |
| 31 | write 成功就落盘了吗 | 没有，要 fsync/fdatasync |
| 32 | 硬链接和软链接 | 同 inode vs 独立 inode 存路径 |
| 33 | fd 是什么 | 进程 fd 表下标，指向 struct file |
| 34 | 五种 IO 模型 | 阻塞、非阻塞、多路复用、信号驱动、异步 |
| 35 | epoll 为什么快 | 红黑树常驻 + 就绪链表 + 回调，O(1) 取事件 |
| 36 | LT 和 ET | 持续通知 vs 只通知一次，ET 要读到 EAGAIN |
| 37 | 零拷贝省了什么 | CPU 拷贝和上下文切换，DMA 仍在 |
| 38 | io_uring 的核心 | SQ/CQ 共享环，批量提交，可选 SQPOLL |
| 39 | 容器和虚拟机区别 | 共享内核的隔离进程 vs 独立内核的虚拟硬件 |
| 40 | 容器 CPU 为什么抖 | cpu.max 配额被 throttle，看 cpu.stat |

---

## 10. 答题模板与反问

### 10.1 万能结构：现象 → 定位 → 机制 → 方案 → 验证 → 权衡

> **现象**：P99 50→500 ms，CPU 仅 40%。**定位**：`vmstat` 的 `b` 列高、`si/so` 非零，`pidstat` 见 D 状态，`biolatency` 周期性尖刺。**机制**：容器内存 limit 太小，page cache 反复回收、匿名页换出又换入。**方案**：调大 `memory.max`、压缩缓存对象、关键路径预读。**验证**：P99 回 60 ms，`pgmajfault` 降 90%。**权衡**：内存成本换延迟稳定。

### 10.2 三个高频题骨架

- **进程 vs 线程**：结论（资源单位 vs 调度单位）→ 机制（task_struct + clone flags、独立/共享 mm）→ 边界（切换成本、隔离、通信）→ 实践（线程池/协程选型）。
- **epoll 为什么快**：结论（就绪链表 + 回调，复杂度跟活跃 fd 走）→ 机制（红黑树、`ep_poll_callback`、LT/ET）→ 边界（少量活跃 fd 不一定更快、ET 漏读、短连接 ctl 开销）→ 实践（Netty/nginx 的用法）。
- **OOM 排查**：结论（先分 anon/file，再看 cgroup/全局）→ 机制（`oom_badness`、`memory.max`、page cache 可回收）→ 排查（`smaps_rollup`、`memory.events`、`dmesg`）→ 方案（限流、上限、泄漏修复）→ 权衡（内存成本 vs 稳定性）。

### 10.3 反问

- 线上主要用 cgroup v1 还是 v2？容器有 CPU throttle 监控吗？
- 内核版本跟进策略是什么？EEVDF/sched_ext 有评估吗？
- 性能问题主要靠 APM、perf 还是 eBPF？容器里 PMU 可见吗？
- 有没有遇到过 OOM、page cache 抖动、D 状态卡死？怎么定位的？
- 延迟敏感服务会绑核/关 THP 吗？容量规划按什么口径？

---

## 11. 参考资料

**内核官方文档**

- Linux 内核文档：<https://docs.kernel.org/>（scheduler、mm、cgroup-v2、io_uring、psi 各章）
- 调度器：<https://docs.kernel.org/scheduler/sched-eevdf.html>、<https://docs.kernel.org/scheduler/sched-ext.html>
- cgroup v2：<https://docs.kernel.org/admin-guide/cgroup-v2.html>；PSI：<https://docs.kernel.org/accounting/psi.html>
- 透明大页：<https://docs.kernel.org/admin-guide/mm/transhuge.html>
- 内核源码交叉引用：<https://elixir.bootlin.com/linux/v6.12/source>

**手册与标准**

- man7：<https://man7.org/linux/man-pages/>（`fork(2)`、`clone(2)`、`futex(2)`、`epoll(7)`、`sendfile(2)`、`io_uring(7)`、`cgroups(7)`、`namespaces(7)`）
- POSIX.1-2024：<https://pubs.opengroup.org/onlinepubs/9799919799/>
- glibc 手册：<https://sourceware.org/glibc/manual/>

**文章与工具**

- LWN：<https://lwn.net/>（EEVDF、MGLRU、io_uring、sched_ext 的深度报道）
- Brendan Gregg：<https://www.brendangregg.com/>（USE 方法、火焰图、BPF 工具）
- perf wiki：<https://perf.wiki.kernel.org/>
- io_uring 设计：<https://kernel.dk/io_uring.pdf>
- 延迟数量级：Jeff Dean《Latency Numbers Every Programmer Should Know》（2012）

> 说明：版本归属已对照 docs.kernel.org 与 man7 核实（EEVDF 6.6、sched_ext 6.12、io_uring 5.1、mTHP 6.7、MGLRU 6.1）；性能数字为量级，随硬件/内核配置变化。与 [计算机基础总结](../computer-fundamentals/summary.md) 的页表/TLB/内存序口径、[Java 并发总结](../backend/java/concurrency/summary.md) 的线程与锁口径保持一致。

---

## 附：一页速记

**总览**
1. OS = 抽象 + 复用 + 隔离 + 接口；宏内核性能好，微内核隔离好。
2. 用户态进内核只有 syscall/异常/中断；vDSO 不陷内核，KPTI 让 syscall 变慢。
3. 版本：EEVDF 6.6、MGLRU 6.1、mTHP 6.7、sched_ext/PREEMPT_RT 6.12、io_uring 5.1。

**进程与调度**
4. 进程=资源单位，线程=调度单位，协程=用户态调度；Linux 都是 task_struct。
5. fork 是 COW；exec 换地址空间；fork 后只能 async-signal-safe。
6. 僵尸等 wait，孤儿给 init；容器 PID 1 要 reap。
7. 切换：线程 1~3 µs，进程 2~10 µs（lmbench 量级），缓存/TLB 污染更贵。
8. CFS 看 vruntime；EEVDF 看 lag + 虚拟截止时间；RT 有 FIFO/RR/DEADLINE。
9. 优先级反转用 PI；线程数 CPU 密集≈核数，IO 密集用 Little 定律。

**同步与死锁**
10. 死锁四条件：互斥、持有等待、不可剥夺、循环等待；工程上按序加锁。
11. futex：无竞争用户态，竞争才 FUTEX_WAIT/WAKE；PI futex 治反转。
12. 条件变量必须 while；spinlock 不可睡，mutex 可睡，RCU 读不加锁。
13. lockdep 抓潜在循环依赖；hung task 抓 D 状态超时。

**内存**
14. 页表 9/9/9/9/12；1 GiB 映射约 2 MiB 页表；TLB miss 走 page walk。
15. 缺页：匿名零页、文件 page cache、swap 换入、COW 复制；minor 1~3 µs，major 几十 µs~ms。
16. 回收：active/inactive + Clock；6.1 起 MGLRU；抖动看 si/so。
17. malloc：小块 brk、大块 mmap（约 128 KiB），free 不一定还 OS。
18. write≠落盘，fsync 才持久；page cache 让第二次读快。
19. overcommit 默认开；OOM 按 oom_badness 杀；容器看 memory.max/events。
20. THP 省 TLB 但会抖；mTHP 折中；KSM/zswap 各有代价。

**文件与 IO**
21. VFS 四对象：super_block/inode/dentry/file；硬链接同 inode，软链接存路径。
22. fd → file → dentry → inode；fork 共享 file 偏移。
23. ext4 默认 data=ordered；fsync 刷数据+元数据，fdatasync 少刷。
24. buffered/O_DIRECT/mmap 三条路径；blk-mq 多队列，NVMe 常用 none。
25. 容器 overlayfs 写时复制，copy-up 整文件。

**高性能 IO**
26. 五种 IO：阻塞、非阻塞、多路复用、信号驱动、异步。
27. select 1024 上限 O(n)；epoll 红黑树+就绪链表，O(1) 取事件。
28. LT 持续通知，ET 只通知一次且要读到 EAGAIN。
29. 零拷贝省 CPU 拷贝和上下文切换，DMA 仍在；sendfile 适合文件→socket。
30. io_uring：SQ/CQ 环、批量、SQPOLL、注册 buffer/file。

**内核与容器**
31. syscall 空调用 50~150 ns，KPTI/缓解后几百 ns~1 µs；中断上半部快进快出，下半部 softirq/workqueue。
32. 8 种 namespace；cgroup v2 统一层级，cpu.max/memory.max/io.max/PSI。
33. 容器共享内核，VM 独立内核；Kata/Firecracker/gVisor 换更强隔离。
34. 容器 throttle 看 cpu.stat；steal 看 st；page cache 计入 memory。

**排查**
35. USE：利用率、饱和度、错误；load average 含 D 状态。
36. iowait≠IO 慢；%util 对多队列失真；工具 vmstat/iostat/perf/bpftrace。

**一句话**
> 操作系统的所有面试题，最终都指向同一个判断：**你知不知道用户态的一次调用，在内核里换来了哪些抽象、付出了哪些拷贝与切换，以及当这些抽象失效时，你能否用证据而不是猜测定位它。**

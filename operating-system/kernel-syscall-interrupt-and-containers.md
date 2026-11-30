# 内核机制与容器隔离：系统调用、中断、namespace 与 cgroup

> 一句话概括：容器不是「轻量虚拟机」，而是内核提供的三组开关——**namespace 决定「看得见什么」、cgroup 决定「能用多少」、rootfs 决定「文件系统长什么样」**；
> 这三组开关都架在同一套内核机制上：特权级切换、系统调用、中断与内核同步。把这条链路走通，才能说清楚容器的隔离边界在哪、什么时候必须换成虚拟机。

预计阅读时间：大约 105 分钟

所属主题：[操作系统常见面试题总结](summary.md)

**版本基线**：Linux **6.12 LTS**（2024 年底发布，Debian 13、RHEL 10 采用，也是首个合入 **PREEMPT_RT** 的主线版本）；容器侧以 **Cgroup v2**、**OCI Runtime Spec 1.2**、**runc 1.2+**、**containerd 2.x** 为基线；架构以 x86-64 为主、arm64 对照。

两个必须先说清的版本差异：

- **系统调用分发方式变了**。6.8 及以前（含 5.x）是 `sys_call_table[nr](regs)` 直接按号索引；6.9 起主线改走 `x64_sys_call()` 的 `switch`（commit `1e3ad78334a6`，2024-04；6.12 沿用，6.1.x/6.8.x 等稳定分支有回移），6.12 里 `sys_call_table[]` 只保留给 ftrace 的 syscall tracer 查地址（`arch/x86/entry/syscall_64.c` 的文件内注释明确写了这一点）。网上大量「hook sys_call_table」的材料描述的是旧实现。
- **vDSO 多了 `getrandom`**。6.11 起 x86-64 的 vDSO 导出 `__vdso_getrandom`，和 `clock_gettime` 一样可以完全不进内核（`arch/x86/entry/vdso/vdso.lds.S`，6.12 中该符号已无条件导出）。

---

## 0. 阅读路线

| 读者 | 建议阅读 | 关注点 |
| --- | --- | --- |
| 初级（1 年内） | 2、3.1~3.4、6.1~6.3、10 | 两种态为什么分、一次系统调用怎么走、容器隔离了什么 |
| 中级（1~3 年） | 3、4、6、9 | vDSO 与 seccomp、中断上下半部、namespace + cgroup、limits 的后果 |
| 高级（3 年+） | 3.5~3.7、5、7、8 | syscall 开销构成、中断上下文约束、逃逸面、eBPF 验证模型 |
| 资深 / 架构选型 | 7.4、8.3、9、10 | 容器 vs 虚拟机、多租户强隔离、可观测性与排查路径 |

目录：

1. 内核架构：宏内核、模块与地址空间
2. 用户态与内核态：特权级、隔离与切换
3. 系统调用：从 `syscall` 指令到 vDSO
4. 中断与异常：上半部、下半部与中断风暴
5. 内核同步速览：为什么中断上下文不能睡眠
6. 容器本质：namespace、cgroup 与 rootfs
7. 隔离的边界：容器不是安全边界
8. 观测与扩展：eBPF、perf 与 ftrace
9. 工程判断：什么时候容器，什么时候虚拟机
10. 排查手册：从「看不到进程」到 OOMKilled
11. 高频追问集
12. 参考资料
13. 附：一页速记

---

## 1. 内核架构：宏内核、模块与地址空间

### 1.1 三种内核形态

**结论**：宏内核把调度、内存、文件系统、驱动、网络协议栈全放进同一个内核地址空间，靠函数调用协作；微内核只把最必要机制留在内核，其余做成用户态服务、靠 IPC 通信；混合内核取中间态。**Linux 是宏内核，Windows NT 与 XNU 是混合内核，seL4/QNX 是微内核。**

| 维度 | 宏内核（Linux） | 微内核（seL4、QNX） | 混合（NT、XNU） |
| --- | --- | --- | --- |
| 服务位置 | 全在内核态 | 多数在用户态 | 部分在内核态 |
| 通信成本 | 函数调用（ns 级） | IPC + 上下文切换（µs 级） | 混合 |
| 故障隔离 | 驱动崩了可能整机崩 | 服务可重启，内核不死 | 部分隔离 |
| 性能 | 高 | 早期偏低，L4 优化后改善 | 较高 |
| 典型场景 | 通用服务器 | 实时嵌入式、汽车 | 桌面/服务器 |

**边界/代价**：宏内核快在「没有跨态切换」，代价是**任何内核模块的 bug 都是内核 bug**——这正是容器共享内核时风险被放大的根源（第 7 节）。**LKM 不是微内核**：模块仍跑在 ring 0、共享同一地址空间，只解决「内核体积与裁剪」，不解决「故障隔离」。

### 1.2 Linux 模块（LKM）

模块是 `.ko`（ELF 可重定位对象），由 `finit_module(2)` 加载，内核完成符号解析、重定位后调用 `module_init()`；卸载走 `delete_module(2)`，前提是引用计数为 0（`lsmod`、`modinfo ext4`、`modprobe nf_conntrack` 是日常工具）。

三个工程细节：**vermagic 必须匹配**（内核版本、SMP/PREEMPT、编译器 ABI，不匹配拒绝加载，这是 DKMS 存在的理由）；**taint 污染标记**（加载非 GPL 模块或内核出错后 `/proc/sys/kernel/tainted` 置位，很多发行版据此拒绝支持）；**模块签名**（`CONFIG_MODULE_SIG_FORCE` 下只加载有签名且公钥在内核 keyring 里的模块）。

### 1.3 内核地址空间与直接映射

**结论**：64 位 Linux 把虚拟地址空间对半分（4 级页表时用户/内核各 128 TiB），内核那一半在所有进程页表里映射同一份内核代码与数据——**这就是系统调用不需要切 CR3 的物理基础**（KPTI 例外，见 2.4）。

| 区域 | 典型范围（KASLR 会随机化） | 作用 |
| --- | --- | --- |
| 用户空间 | `0x0000_0000_0000_0000` – `0x0000_7fff_ffff_ffff` | 进程代码、堆、栈、mmap |
| non-canonical hole | 中间巨大空洞 | 48 位有效地址之外的非法区间 |
| 直接映射（physmap） | `0xffff_8880_0000_0000` 起 | 物理内存线性映射，`virt = phys + page_offset_base` |
| vmalloc / vmemmap | `0xffff_c900_0000_0000` 起 | 离散物理页拼成连续虚拟地址；`struct page` 数组 |
| 内核 text/data | `0xffff_ffff_8000_0000` 起 | 内核镜像、全局变量 |

**机制**：直接映射让内核「加一个偏移」就能访问任意物理页，不用 `kmap`；vmalloc 则先分配离散页再改页表，代价是 TLB 压力更大。`struct page` 用 vmemmap 组织成数组，`virt_to_page()` 就是一次减法加索引。

**边界/代价**：直接映射的页是**大页、可执行**的，一旦出现任意写漏洞，攻击者可以直接改内核代码——所以要有 `CONFIG_STRICT_KERNEL_RWX` 把 text 设为只读、data 设为 NX。32 位时代的 `HIGHMEM` 就是为了绕开「直接映射区只有 896 MB」的历史包袱。

### 1.4 内核配置与版本

```bash
uname -r
cat /boot/config-$(uname -r) | grep -E 'CONFIG_(PREEMPT|CGROUPS|SECCOMP|BPF)'
zcat /proc/config.gz | head            # 需要 CONFIG_IKCONFIG_PROC
```

**看配置比看版本更重要**：`CONFIG_PREEMPT_NONE/VOLUNTARY/FULL`、`CONFIG_HZ`、`CONFIG_CGROUPS`、`CONFIG_SECCOMP_FILTER`、`CONFIG_BPF_SYSCALL` 决定了这台机器上哪些机制可用。发行版内核还会打大量 patch，所以「6.12 的行为」要以发行版 changelog 为准。LTS 只保证修 bug，不保证新特性回移。

### 1.5 Rust for Linux 现状（简述）

Rust 在 6.1 进入主线（基础设施 + 最小示例），到 6.12 仍以**抽象层与示例**为主（`rust/kernel/`、`samples/rust/`），**没有核心子系统被 Rust 重写**。它保证「safe 子集内无 UB」，但与 C 的互操作边界仍是 `unsafe`，抽象层要跟着内核 API 演进。面试答「让新驱动更安全，但生态与抽象仍在早期」即可，不要夸大。

---

## 2. 用户态与内核态：特权级、隔离与切换

### 2.1 为什么必须有两种态

**结论**：如果应用能直接执行「改页表、关中断、写设备寄存器」，任何一个 bug 都能让整机崩溃或读走别人的内存。**特权级把危险指令集中到一小段经过审计的代码里，其余代码只能在受限环境里跑。**

三条支撑缺一不可：**特权级**（CPU 硬件区分能执行哪些指令）、**地址空间隔离**（用户页表里没有内核映射，或只有极小入口）、**受控入口**（只能通过 `syscall`/中断/异常这些硬件规定的入口进内核，入口处统一检查）。

### 2.2 x86 ring 0–3 与 ARM EL0–EL3

| 架构 | 级别 | 典型用途 | 切换方式 |
| --- | --- | --- | --- |
| x86-64 | Ring 0 | 内核 | `syscall`/`sysenter`、中断、异常 |
| | Ring 3 | 用户程序 | `sysret`/`sysexit`、`iret` |
| arm64 | EL0 | 用户程序 | `svc` |
| | EL1 | 内核 | `eret` |
| | EL2 | Hypervisor（KVM） | `eret` / `hvc` |
| | EL3 | Secure Monitor（TrustZone） | `smc` |

**机制（x86-64）**：`syscall` 从 Ring 3 进 Ring 0 时，硬件把返回地址存 `RCX`、`RFLAGS` 存 `R11`，从 `MSR_LSTAR` 取入口、按 `MSR_STAR` 设置 `CS/SS`，并用 `MSR_SFMASK` 清掉内核不想要的标志位（IF、TF、DF）。**它不切换栈**——内核栈要由入口代码自己从 TSS/percpu 换，这是 `entry_SYSCALL_64` 开头几行最紧张的原因。**机制（arm64）**：`svc #0` 触发同步异常，硬件写 `SPSR_EL1`/`ELR_EL1`，跳到 `VBAR_EL1` 的异常向量，返回用 `eret`。

```mermaid
flowchart LR
    subgraph U["用户态 Ring 3 / EL0"]
        A["应用调用 libc 包装<br/>read(fd, buf, n)"]
    end
    subgraph K["内核态 Ring 0 / EL1"]
        B["entry_SYSCALL_64<br/>换栈、保存 pt_regs"]
        C["do_syscall_64<br/>arch/x86/entry/common.c"]
        D["x64_sys_call → __x64_sys_read<br/>参数校验 + 真正执行"]
    end
    A -- "syscall 指令<br/>RCX=RIP, R11=RFLAGS, RAX=nr" --> B
    B --> C --> D
    D -- "sysretq（或 iretq 兜底）" --> A
    D -. "返回值写 regs->ax，负数即 -errno" .-> A
```

### 2.3 特权指令与「敏感指令」

不是所有「危险」操作都一定要特权级。x86 虚拟化之所以复杂，是因为有些指令**不 trap**（读时间戳、读 ID），VMM 只能靠别的办法处理。这类叫**敏感指令**，与「特权指令」不是同一个集合：特权指令（`hlt`、`lgdt`、`mov cr3`、`wrmsr`、`cli/sti`）在用户态触发 #GP；敏感但非特权的 `rdtsc`、部分 `cpuid` 正常执行、不 trap；`in`/`out` 看 IOPL。`iopl(3)`/`ioperm(2)` 可以让用户态拿到 I/O 端口权限，但都需要 `CAP_SYS_RAWIO`，是容器里必须重点盯的高危能力。

### 2.4 地址空间隔离与 KPTI（Meltdown）

**结论**：传统 Linux 在用户态页表里**也映射内核**（只标记 supervisor-only），这样进内核不用换页表，系统调用最快。Meltdown 证明「标记」挡不住乱序执行：CPU 在权限检查报错前就把数据前递出去，攻击者用缓存侧信道把内核内存读出来。**KPTI 的修法是：用户页表只留极小的 entry trampoline，真正进内核时切到完整页表。**

**机制**：`arch/x86/mm/pti.c` 建立两套页表——用户页表只映射用户空间 + 入口蹦床，内核页表映射全部。`syscall` 先落在蹦床上（该代码在用户页表里可见），在蹦床里完成 CR3 切换，再跳进真正的内核入口。

**边界/代价**：每次系统调用与中断都要**切 CR3 + 冲刷 TLB**（PCID 可缓解但不免费）；syscall 密集负载性能损失可达 5%~30%，早期实现更差。`pti=off` 能关，但多租户/云环境里等于放弃一道防线。

**追问：KPTI 和 Spectre 缓解是一回事吗？** 不是。KPTI 针对 Meltdown（利用「内核映射存在但无权访问」）；Spectre v1/v2 要靠 `array_index_nospec()`、retpoline/eIBRS。细节见 [CPU 架构与内存一致性](../computer-fundamentals/cpu-architecture-and-memory-consistency.md) 3.6。

### 2.5 切换成本：三种「进内核」

| 路径 | 触发方式 | 典型开销 |
| --- | --- | --- |
| 系统调用 | 主动 `syscall` | 空调用 50~150 ns；开 KPTI 与缓解 300 ns~1 µs |
| 中断 | 设备异步 | 1~5 µs（含上半部），可预测性低 |
| 异常 | 缺页、除零 | 1~10 µs 起（含 I/O 更久） |

**一句话**：系统调用是「主动进内核」，中断是「被动进内核」，异常是「被迫进内核」。三者共用同一套入口设施（`irqentry_*`、`syscall_*`），但「能不能睡眠」「能不能被抢占」的规则完全不同。

---

## 3. 系统调用：从 `syscall` 指令到 vDSO

### 3.1 一次系统调用的完整路径

以 `read(2)` 为例，6.12 的实际调用链：

1. **用户态**：glibc 把 `SYS_read`（`__NR_read = 0`）放进 `RAX`，参数放进 `RDI/RSI/RDX`，执行 `syscall`。
2. **入口**：`entry_SYSCALL_64`（`arch/x86/entry/entry_64.S`）——`swapgs` 换 per-CPU 基址、保存寄存器到 `pt_regs`、切到内核栈，然后 `call do_syscall_64(regs, regs->orig_ax)`。
3. **进入侧工作**：`do_syscall_64`（`arch/x86/entry/common.c`）先 `add_random_kstack_offset()`，再 `nr = syscall_enter_from_user_mode(regs, nr)`。后者是 `include/linux/entry-common.h` 里的 `static __always_inline`，负责 `enter_from_user_mode()`、开中断、以及 seccomp/ptrace/audit。
4. **分发**：`do_syscall_x64()` 把 `nr` 转成无符号数做上界检查（负数变超大值直接越界），再用 `array_index_nospec()` 做 Spectre v1 消毒，然后调 `x64_sys_call(regs, unr)`。
5. **表项**：`x64_sys_call()` 在 `arch/x86/entry/syscall_64.c` 里是一个由 `syscalls_64.h` 生成的 `switch`，命中后调用 `__x64_sys_read(regs)`。
6. **类型转换**：`__x64_sys_*` 由 `SYSCALL_DEFINE*` 宏（`include/linux/syscalls.h` + `arch/x86/include/asm/syscall_wrapper.h`）生成，把 `pt_regs` 里的寄存器按 ABI 取出来，转成 `SYSCALL_DEFINE3(read, unsigned int, fd, char __user *, buf, size_t, count)` 的参数。
7. **返回**：结果写回 `regs->ax`；`syscall_exit_to_user_mode()`（`kernel/entry/common.c`）处理 pending signal、`TIF_NEED_RESCHED`、单步等；最后 `do_syscall_64` 检查寄存器是否满足 `sysret` 要求（`RCX == RIP`、`R11 == RFLAGS`、CS/SS 匹配、RIP canonical 且小于 `TASK_SIZE_MAX`、无 RF/TF），不满足走 `iretq` 慢路径。

```c
/* arch/x86/entry/common.c（6.12，节选） */
__visible noinstr bool do_syscall_64(struct pt_regs *regs, int nr)
{
	add_random_kstack_offset();
	nr = syscall_enter_from_user_mode(regs, nr);

	instrumentation_begin();
	if (!do_syscall_x64(regs, nr) && !do_syscall_x32(regs, nr) && nr != -1) {
		/* Invalid system call, but still a system call. */
		regs->ax = __x64_sys_ni_syscall(regs);   /* -ENOSYS */
	}
	instrumentation_end();
	syscall_exit_to_user_mode(regs);
	...
}
```

三个面试点：**`array_index_nospec`** 防推测执行越界取表项；**`nr != -1`** 是因为入口工作可能把号改成 -1（ptrace/seccomp 要求跳过），不能误报 `ENOSYS`；**SYSRET 前置检查**是因为 SYSRET 在非 canonical 地址上会在 Ring 0 触发 #GP（CVE-2012-0217 一类），宁可多几条判断也不冒险。

### 3.2 参数传递与返回值

| 项 | x86-64 | arm64 |
| --- | --- | --- |
| 系统调用号 | `RAX` | `X8` |
| 第 1~6 个参数 | `RDI, RSI, RDX, R10, R8, R9` | `X0`–`X5` |
| 返回值 | `RAX` | `X0` |
| 返回地址 / 标志 | `RCX` / `R11`（`syscall` 硬件保存） | `ELR_EL1` / `SPSR_EL1` |

**为什么第 4 个参数是 `R10`？** `syscall` 指令用 `RCX` 保存返回地址，SysV 的第四个参数寄存器只好让位给 `R10`——这是「ABI 被硬件指令绑架」的经典例子。系统调用最多 6 个寄存器参数，更多参数（如 `clone3` 的 `struct clone_args`）由用户态放在栈/堆上、传指针进来。**返回值约定**：内核 C 函数返回 `long`，负数表示 `-errno`；glibc 包装看到负值就取反、写 `errno`、返回 -1。**指针参数是用户地址**：必须用 `copy_from_user()`/`copy_to_user()`，绝不能直接解引用，否则用户传一个内核地址就能读写内核内存。

### 3.3 系统调用号、表与 ABI

编号是 ABI，定义在 `arch/x86/entry/syscalls/syscall_64.tbl`，一旦发布只能追加：`__NR_read=0`、`__NR_write=1`、`__NR_openat=257`、`__NR_clone=56`、`__NR_execve=59`、`__NR_exit_group=231`、`__NR_seccomp=317`、`__NR_bpf=321`、`__NR_io_uring_setup=425`、`__NR_clone3=435`。

**x32 ABI**：x86-64 内核同时支持「32 位指针」的 x32，系统调用号带 `__X32_SYSCALL_BIT`（`0x40000000`）。seccomp 黑名单如果只按 `nr` 过滤而忽略这个位，就可能被绕过——man7 `seccomp(2)` 明确警告过。

**表已不用于分发**（6.9 起主线；6.1.x/6.8.x 等稳定分支已回移）：`sys_call_table[]` 只给 `kernel/trace/trace_syscalls.c` 查地址；`switch` 便于编译器生成跳转表、也便于 CFI 检查。代价是新增系统调用必须改 `.tbl` 并重新生成头文件，不能再依赖 hook 表这种（本来就不可靠的）做法。

### 3.4 glibc 包装与 `syscall(2)`

应用几乎不直接写 `syscall` 指令，而是调 glibc 包装；包装层做三件事：放参数、发指令、翻译 errno。没有包装的系统调用用 `syscall(2)` 手动调：

```c
#include <sys/syscall.h>
#include <unistd.h>
long tid = syscall(SYS_gettid);
```

**边界**：`syscall(2)` 参数是 `long`，指针/64 位整数在 32 位上可能被截断；新系统调用常「先有内核、后有 glibc 包装」，这段时间只能用 `syscall()`；`printf`→`write`、`malloc`→`brk`/`mmap` 这类是「多个 syscall + 用户态逻辑」，`strace` 看到的是最终系统调用。

### 3.5 vDSO：不进内核的「系统调用」

**结论**：`clock_gettime()`、`gettimeofday()`、`time()`、`getcpu()`、`clock_getres()`（以及 6.11+ 的 `getrandom()`）**不需要真正进内核**。内核在进程启动时把一小段代码（vDSO，`linux-vdso.so.1`）映射进用户地址空间，这段代码直接读内核维护的共享数据页（`vdso_data`，含 `pvclock` 版本号、TSC 参数、墙钟偏移），在用户态算出时间。**开销从几百 ns 的 syscall 降到十几 ns 的几次内存读。**

```bash
# 这个循环调 20 万次 monotonic，strace 里一条 clock_gettime 都不会出现
strace -e trace=clock_gettime python3 - <<'EOF'
import time
for _ in range(200000):
    time.monotonic()
EOF
# 输出为空——因为走了 vDSO
```

**机制**：内核通过 `arch_setup_additional_pages()` 建立映射；数据页用 seqlock 保护（读版本号、读数据、再读版本号，变了重试），所以不进内核也能拿到一致时间。clocksource 不稳定或需要精确校准时，vDSO 会退回真正的系统调用。

**边界**：只覆盖极少数调用；精度受 clocksource 影响；容器里的 time namespace 会改 `vdso_data` 偏移，但**只影响 `CLOCK_MONOTONIC`/`CLOCK_BOOTTIME`，不影响 `CLOCK_REALTIME`**；`getrandom` 的 vDSO 版本 6.11 才有。

### 3.6 seccomp：系统调用层的防火墙

**结论**：seccomp 让进程**自己给自己戴上手铐**——装一个 BPF 过滤器，内核在每次系统调用分发的最前面跑一遍，按返回值决定放行、返回 errno、杀进程，还是交给用户态 supervisor。容器默认用它砍掉一大半危险系统调用。

**机制**：

- 两种模式：`SECCOMP_MODE_STRICT`（只允许 `read/write/_exit/sigreturn`，几乎没人用）和 `SECCOMP_MODE_FILTER`（BPF）。
- 过滤器看到的是 `struct seccomp_data { int nr; __u32 arch; __u64 instruction_pointer; __u64 args[6]; }`，**只能看参数值，不能解引用指针**——所以「检查路径字符串」做不到。
- 返回值高 16 位是动作、低 16 位是数据。优先级：`KILL_PROCESS` > `KILL_THREAD` > `TRAP` > `ERRNO` > `USER_NOTIF` > `TRACE` > `LOG` > `ALLOW`。多个过滤器**全部执行**（新装的先跑），取优先级最高的动作。
- 安装条件：调用线程要么有 `CAP_SYS_ADMIN`（在其 user namespace 内），要么已设 `no_new_privs`。后者防止「先装恶意过滤器、再 exec 一个 setuid 程序」提权。
- `SECCOMP_FILTER_FLAG_TSYNC` 把过滤器同步到同进程所有线程；有线程同步不了就整体失败，返回那个线程的 tid。

**边界**：黑名单永远不完备（新系统调用、`io_uring`、`clone3`、`openat2` 都可能是绕过点）；每个 syscall 多一次 BPF 执行（几十 ns）；`USER_NOTIF` 会把 syscall 变成 RPC，supervisor 挂了就返回 `ENOSYS`；seccomp 只管「能不能调」，管不了「调了能访问哪些文件」——后者靠 LSM。生产上更推荐**白名单**，配合 `SECCOMP_RET_ERRNO` 或 `SECCOMP_RET_LOG` 便于定位。

### 3.7 开销构成与优化手段

一次系统调用的成本分四段：**指令本身（`syscall`/`sysret`）+ 保存/恢复寄存器 + 内核侧检查（seccomp、ptrace、audit、KPTI 切页表）+ 真正干活**。前两段是固定税，后两段才是业务成本。

| 优化手段 | 做法 | 适用场景 | 代价 |
| --- | --- | --- | --- |
| 批处理 | `readv/writev`、`sendmmsg/recvmmsg`、`epoll` | 高并发小 I/O | 编程复杂度 |
| 大缓冲 / 内存映射 | 一次读写更多字节；`mmap` 替代 `read` | 顺序 I/O、大文件 | 内存、缺页、一致性 |
| vDSO | 时间/CPU 号不进内核 | 高频取时间 | 覆盖面极小 |
| `io_uring` | 共享环形队列提交/完成，可批可异步 | 高 IOPS、低延迟 | 5.1+、模型新、攻击面大 |

**`io_uring` 为什么快**：传统 `read` 每次都要「用户态→内核态→用户态」；`io_uring` 把提交队列（SQ）和完成队列（CQ）放在用户态与内核共享的 mmap 内存里，应用把请求写进 SQ、`io_uring_enter` 一次提交一批，内核完成后写 CQ，应用直接读——**系统调用次数从 O(请求数) 降到 O(批次数)**。边界：攻击面大（多个 CVE），很多容器 seccomp profile 直接禁用它。

### 3.8 常见系统调用清单

| 类别 | 代表调用 | 说明 |
| --- | --- | --- |
| 进程 | `fork`、`clone`、`clone3`、`execve`、`exit_group`、`wait4` | `clone` 同时决定「共享什么」，是线程与容器的共同基础 |
| 文件 | `openat`、`openat2`、`read`、`write`、`statx`、`renameat2` | `openat` 相对 `open` 更安全（避免 cwd 竞态） |
| 内存 | `brk`、`mmap`、`munmap`、`mprotect`、`mremap` | 加载器、共享库、大块 malloc 的基础 |
| 同步 | `futex`、`epoll_create1`、`epoll_wait`、`eventfd2` | 线程库的锁/条件变量底层是 futex |
| 网络 | `socket`、`bind`、`listen`、`accept4`、`connect`、`sendto` | 高性能场景配 `epoll`/`io_uring` |
| 命名空间 | `unshare`、`setns`、`clone`/`clone3` | 容器运行时的核心 |
| 权限 | `setuid`、`capset`、`prctl` | `prctl` 是各种进程属性开关的总入口 |

### 3.9 可复现：用 `strace` 看一次 `cat`

```bash
$ strace -T cat /etc/hostname
execve("/usr/bin/cat", ["cat", "/etc/hostname"], 0x7ffd3c1e2a10 /* 52 vars */) = 0 <0.000412>
brk(NULL)                               = 0x55d3c0e2a000 <0.000007>
mmap(NULL, 8192, PROT_READ|PROT_WRITE, MAP_PRIVATE|MAP_ANONYMOUS, -1, 0) = 0x7f2a1c3d4000 <0.000009>
openat(AT_FDCWD, "/etc/ld.so.cache", O_RDONLY|O_CLOEXEC) = 3 <0.000011>
newfstatat(3, "", {st_mode=S_IFREG|0644, st_size=31024, ...}, AT_EMPTY_PATH) = 0 <0.000006>
openat(AT_FDCWD, "/lib/x86_64-linux-gnu/libc.so.6", O_RDONLY|O_CLOEXEC) = 3 <0.000013>
read(3, "\177ELF\2\1\1\3\0\0\0\0\0\0\0\0\3\0>\0\1\0\0\0\0\0\0\0\0\0\0\0"..., 832) = 832 <0.000006>
openat(AT_FDCWD, "/etc/hostname", O_RDONLY) = 3 <0.000009>
read(3, "myhost\n", 131072)              = 7 <0.000005>
write(1, "myhost\n", 7)                  = 7 <0.000004>
exit_group(0)                           = ?
+++ exited with 0 +++
```

`-T` 显示每个调用耗时。注意：**进程启动阶段被动态链接器塞满了 `openat`/`mmap`/`read`**，真正读文件只有最后三行。用 `-c` 汇总：

```bash
$ strace -c -f cat /etc/hostname >/dev/null
% time     seconds  usecs/call     calls    errors syscall
------ ----------- ----------- --------- --------- ----------------
 40.03    0.000301           9        32           mmap
 28.06    0.000211           7        29           openat
 18.62    0.000140          10        14           read
 13.29    0.000100           5        20           newfstatat
------ ----------- ----------- --------- --------- ----------------
100.00    0.000752           8        95           syscall
```

（数值为示意。）读法：先看 `calls` 谁多，再看 `usecs/call` 谁高。启动慢通常是 `openat` 多；运行慢通常是某几个调用 `usecs/call` 高（磁盘 I/O、锁竞争）。

---

## 4. 中断与异常：上半部、下半部与中断风暴

### 4.1 异常、中断与系统调用

| 维度 | 异常 | 中断 | 系统调用 |
| --- | --- | --- | --- |
| 来源 | CPU 执行指令时同步产生 | 外部设备异步产生 | 用户态主动触发 |
| 典型例子 | 缺页、除零、`int3`、`#GP` | 网卡收包、定时器 | `read`、`write`、`clone` |
| 上下文 | 属于当前进程 | 与当前进程无关 | 属于当前进程 |
| 能否睡眠 | 缺页可以（等 I/O） | 不能 | 能 |

### 4.2 IDT 与入口

**机制**：x86 用 **IDT** 把 0~255 个向量映射到处理函数。0~31 是 CPU 异常，32~255 是外部中断（APIC/IOAPIC/MSI 分配）。启动时 `idt_setup_from_table()`（`arch/x86/kernel/idt.c`）填好 `idt_table`，每个表项指向 `arch/x86/entry/entry_64.S` 的汇编 stub；stub 保存现场后调用 C 函数，C 函数由 `DEFINE_IDTENTRY_IRQ()`（`arch/x86/include/asm/idtentry.h`）生成。

调用链：`irqentry_enter()`（`kernel/entry/common.c`）→ `generic_handle_irq()` → `desc->handle_irq()`（如 `handle_edge_irq`/`handle_fasteoi_irq`）→ `handle_irq_event()`（`kernel/irq/handle.c`）→ `__handle_irq_event_percpu()` 遍历 `desc->action` → `action->handler()`。

中断处理跑在**中断上下文**，用独立 IRQ 栈（x86 自 4.14 内核起），**不能睡眠、不能拿 mutex、不能访问用户内存**（没有用户上下文，`copy_to_user` 会失败）。它只该做三件事：ack 设备、取数据、唤醒下半部。

### 4.3 上半部与下半部

**结论**：中断处理必须**短**——关中断期间其他中断被延迟，时间长了我丢包、丢时钟、丢输入。所以 Linux 把中断拆成两半：**上半部在关中断/中断上下文里跑，只做最紧急的事；下半部推迟到中断重新打开后跑，做耗时的事。**

```mermaid
flowchart TB
    DEV["网卡收包<br/>DMA 写入 ring buffer"] --> IRQ["触发 MSI 中断"]
    IRQ --> TH["上半部 hardirq<br/>ack 设备 + napi_schedule()<br/>中断上下文，不可睡眠"]
    TH -->|"raise_softirq(NET_RX_SOFTIRQ)"| PEND["软中断挂起标记<br/>per-CPU pending 位图"]
    PEND --> Q{"中断返回时<br/>能立即处理吗？"}
    Q -- "否（关中断/已达预算）" --> KSD["唤醒 ksoftirqd/N<br/>内核线程，进程上下文"]
    Q -- "是" --> SI["__do_softirq<br/>最多 10 轮 / 2 ms"]
    SI --> POLL["net_rx_action → napi_poll<br/>按 budget 收包，NAPI 轮询"]
    KSD --> SI
    POLL --> DONE["协议栈处理 → 唤醒 socket"]
    SI -. "超时/超预算" .-> KSD
```

**关键约束**：`__do_softirq()`（`kernel/softirq.c`）有两个硬上限——`MAX_SOFTIRQ_RESTART = 10` 轮、`MAX_SOFTIRQ_TIME = 2 ms`。超过就把剩余工作交给 `ksoftirqd`，避免软中断饿死用户进程。**这就是「软中断打满 CPU」时看到 `ksoftirqd` 占 100% 的原因。**

### 4.4 softirq / tasklet / workqueue / threaded IRQ

| 机制 | 上下文 | 能否睡眠 | 并行性 | 适用场景 |
| --- | --- | --- | --- | --- |
| softirq | 软中断上下文（中断返回路径或 ksoftirqd） | 否 | 同一 softirq 可在多 CPU 并行 | 网络收发、块设备、定时器、RCU |
| tasklet | `TASKLET_SOFTIRQ`/`HI_SOFTIRQ` | 否 | **同一 tasklet 串行** | 老驱动、简单延迟工作（新代码不推荐） |
| workqueue | 进程上下文（worker 线程） | **能** | 可配 per-CPU 或 unbound | 需睡眠、需 mutex、耗时工作 |
| threaded IRQ | 进程上下文（每 IRQ 一个线程） | **能** | 按 IRQ 串行 | 中断处理本身需要睡眠 |

**机制细节**：softirq 是**静态的**，编译期定义 10 个（`HI`、`TIMER`、`NET_TX`、`NET_RX`、`BLOCK`、`IRQ_POLL`、`TASKLET`、`SCHED`、`HRTIMER`、`RCU`），不能动态新增，`raise_softirq()` 只是置位，真正执行在 `__do_softirq()`。tasklet 建立在 softirq 上，`tasklet_schedule()` 挂到 per-CPU 链表，`tasklet_action_common()` 遍历执行。workqueue 的 `process_one_work()`（`kernel/workqueue.c`）在 worker 线程里跑，`WQ_UNBOUND` 用全局池、`WQ_MEM_RECLAIM` 保证回收路径也有 worker。threaded IRQ 用 `request_threaded_irq(irq, handler, thread_fn, ...)`，上半部返回 `IRQ_WAKE_THREAD` 就把 `thread_fn` 交给内核线程。

**PREEMPT_RT（6.12 合入主线）**：在 RT 配置下，**几乎所有 softirq 和中断都线程化**，spinlock 变成可睡眠的 rtmutex，`local_irq_disable()` 不再真的关中断，而是用线程优先级保证实时性。所以「中断上下文不能睡眠」在 RT 上要打折扣——但**普通内核规则不变**，答题要说清前提。边界：workqueue 有调度延迟（几 µs~几十 µs），不适合硬实时；tasklet 在 RT 上被弃用。

### 4.5 中断亲和性、NAPI 与 NO_HZ

**中断亲和性**：每个 IRQ 有 `smp_affinity`（CPU 位图）或 `smp_affinity_list`：

```bash
cat /proc/irq/45/smp_affinity_list
echo 2-3 | sudo tee /proc/irq/45/smp_affinity_list   # 只允许 CPU2/CPU3
systemctl status irqbalance                          # 自动均衡守护进程
```

全绑一个核会把这个核打满，全散开又破坏「同一流同一核」的缓存局部性。高性能场景常用 RPS/RFS 或「多队列网卡 + 每队列绑核」；`irqbalance` 在容器/虚拟化环境里常帮倒忙，生产上常禁用。

**NAPI**：高速网卡「一包一中断」会压垮 CPU。NAPI 的做法是：第一个包用中断通知，之后关中断、改轮询，一次 `napi_poll` 按预算收一批，收完再开中断。上半部调 `napi_schedule()` raise `NET_RX_SOFTIRQ`；`net_rx_action()`（`net/core/dev.c`）在预算内逐个调 `napi_poll()`，预算由 `netdev_budget`（默认 300 个包）和 `netdev_budget_usecs`（默认 2000 µs）控制，单个 NAPI 的 weight 默认 64。低负载时轮询浪费 CPU，所以有中断抑制/coalescing 折中。

**NO_HZ**：传统内核每 CPU 每秒收 `HZ` 次时钟中断（常见 250/1000）。空闲 CPU 不需要这些中断，于是有了 NO_HZ：`CONFIG_NO_HZ_IDLE` 在空闲时停 tick，`CONFIG_NO_HZ_FULL` 在只有一个任务时也停（需 `nohz_full=` 指定 CPU）。`tick_nohz_handler()`（`kernel/time/tick-sched.c`）在无 tick 时用 hrtimer 按需唤醒。代价是时间统计精度下降、每核定时器编程有开销；`nohz_full` 配错会时钟漂移或 RCU stall，低延迟场景（交易、DPDK）常配「隔离核 + nohz_full + rcu_nocbs」。

### 4.6 中断风暴排查

**结论**：典型症状是 **`%si`（软中断）或 `%hi`（硬中断）持续很高、`ksoftirqd` 占满 CPU、业务延迟飙升**，但 CPU 看起来「很忙却没干活」。

```bash
watch -n1 'grep -E "eth0|nvme|timer" /proc/interrupts'   # 看每秒增量
cat /proc/softirqs                                      # 看软中断分布
perf top -e irq:softirq_entry                           # 哪个软中断在烧 CPU
perf stat -e irq:softirq_entry,irq:softirq_exit -a sleep 5
```

```text
           CPU0       CPU1       CPU2       CPU3
  0:         27          0          0          0   IO-APIC   2-edge      timer
 24:   12034567          0          0          0   PCI-MSI 524288-edge      eth0-rx-0
 25:          0   11980123          0          0   PCI-MSI 524289-edge      eth0-tx-0
```

**读法**：两个队列全压在 CPU0/CPU1，CPU2/CPU3 空闲 → 亲和性没配好或多队列没生效；`eth0-rx-0` 涨得极快但吞吐不高 → 中断抑制没开（`ethtool -c eth0` 看 `rx-usecs`）或遭遇小包攻击；`timer` 异常高 → 检查是否关了 NO_HZ、是否有高频 `timerfd`/`setitimer`。`/proc/softirqs` 重点看 `NET_RX`、`TIMER`、`RCU`、`SCHED`；**`NET_RX` 高而吞吐低**，通常是「收上来又被协议栈丢掉」（防火墙规则、校验和、socket 缓冲区满），要看 `netstat -s` 的 `receive buffer errors`。

---

## 5. 内核同步速览：为什么中断上下文不能睡眠

### 5.1 常用原语

**结论**：用户态的 `pthread_mutex` 依赖「线程可被挂起、由调度器换出」，而内核大量代码运行在不可睡眠的上下文（中断、软中断、持有 spinlock 的临界区），所以必须有一套「不依赖调度」的同步原语。

| 原语 | 行为 | 可睡眠 | 中断上下文可用 | 典型场景 |
| --- | --- | --- | --- | --- |
| `spinlock_t` | 自旋等待，持有期间禁抢占（`_irqsave` 还关本 CPU 中断） | 否 | 是（用 `_irqsave`） | 极短临界区、中断与进程共享数据 |
| `mutex` | 睡眠等待，有 owner、乐观自旋 | 是 | **否** | 进程上下文长临界区 |
| `rw_semaphore` | 读写锁，读者可并发 | 是 | 否 | 读多写少、可能长持有 |
| RCU | 读者零开销，写者等宽限期 | 写者可睡眠 | 读者可以 | 链表、路由表、配置（读极多写极少） |
| 原子操作 | `atomic_t`、`refcount_t`、`test_and_set` | 否 | 是 | 计数器、引用计数、标志位 |
| per-CPU | 每 CPU 一份，免锁 | 否 | 是 | 统计、缓存、`this_cpu_inc()` |

**RCU 一句话**：读者在 `rcu_read_lock()`/`rcu_read_unlock()` 之间访问数据，**不加锁、不写共享内存**；写者先发布新版本，再等一个**宽限期**（所有已存在的读者都退出临界区），最后释放旧版本。宽限期靠「每个 CPU 都经过一次静止状态」判定。所以读侧几乎零成本，写侧延迟高——**读多写少才划算**。

### 5.2 为什么中断上下文不能睡眠

**结论**：睡眠的本质是「把当前任务挂起、让调度器换另一个任务上来」。中断上下文里**没有「当前任务」可供挂起**——被中断的进程还在那儿，中断栈只是借用了它的内核栈；调度器若在中断返回路径上切换任务，会破坏「中断返回必须回到原任务」的假设。加上中断处理通常持有 spinlock 或处于关中断状态，睡眠会导致**死锁**（等一个永远等不到的事件）。

四条具体原因：**没有 task 结构可调度**（`schedule()` 需要 `current` 处于可运行/可睡眠状态并保存上下文，中断帧不是 task）；**持有 spinlock 时睡眠 = 死锁**（另一个 CPU 在等这把锁，持锁者睡死了谁也推进不了）；**关中断期间睡眠 = 系统失去响应**（本 CPU 收不到中断，定时器、IPI 全停）；**中断栈很小**（x86 IRQ stack 只有几页，睡眠/递归直接爆栈）。

内核用 `might_sleep()`/`in_interrupt()`/`preempt_count()` 检查，开 `CONFIG_DEBUG_ATOMIC_SLEEP` 后「在原子上下文睡眠」会报 `BUG: sleeping function called from invalid context`。**三个边界**：缺页异常可以睡眠（有 task 上下文）；PREEMPT_RT 下规则变了（spinlock 变 rtmutex、中断线程化）；`GFP_ATOMIC` 不睡眠、`GFP_KERNEL` 可睡眠，在中断里用 `GFP_KERNEL` 是典型 bug。

**实践**：中断里只做「ack + 取数据 + `schedule_work()`/`napi_schedule()`」；要锁就用 `spin_lock_irqsave()`；要睡眠就推到 workqueue 或 threaded IRQ。内存序层面（`smp_mb()`、`smp_load_acquire()`、`smp_store_release()`）与 C11 的 acquire/release 语义一致，细节见 [CPU 架构与内存一致性](../computer-fundamentals/cpu-architecture-and-memory-consistency.md) 第 6 节；自旋锁实现、RCU 宽限期与死锁检测见 [内核同步与死锁](synchronization-and-deadlock.md)。

---

## 6. 容器本质：namespace、cgroup 与 rootfs

### 6.1 一句话：容器是「三个替换」

**结论**：容器进程和普通进程**没有本质区别**——它就是一个普通 Linux 进程，只是：被放进新的 **namespace**，所以「看不到」宿主的其他进程、网卡、挂载点；被放进 **cgroup**，所以「用不了」超过配额的 CPU/内存/I/O；被 `pivot_root` 换了 **rootfs**，所以「看到」的是镜像里的文件系统。

没有 hypervisor、没有 guest kernel、没有硬件虚拟化。**容器的隔离强度 = 内核提供的隔离机制的强度**，这就是第 7 节的全部起点。

### 6.2 namespace 逐项

Linux 6.12 共 8 种：

| namespace | clone 标志 | `/proc/PID/ns/` | 隔离什么 | 不隔离什么 / 坑 |
| --- | --- | --- | --- | --- |
| Mount | `CLONE_NEWNS` | `mnt` | 挂载点、挂载传播 | 不隔离块设备；共享子树会把挂载事件漏出去 |
| PID | `CLONE_NEWPID` | `pid` | PID 编号空间、`/proc` 进程视图 | 不隔离内核线程；PID 1 有特殊语义 |
| Network | `CLONE_NEWNET` | `net` | 网卡、路由、iptables、socket 端口空间 | 不隔离物理网卡；新 ns 的 lo 默认 down |
| IPC | `CLONE_NEWIPC` | `ipc` | SysV IPC、POSIX 消息队列 | 不隔离 pipe/socket（跟 fd 走） |
| UTS | `CLONE_NEWUTS` | `uts` | hostname、domainname | 只影响 `uname()`，不影响 DNS |
| User | `CLONE_NEWUSER` | `user` | uid/gid 映射、capabilities 作用域 | 映射写错会「看似 root 实则无权」 |
| Cgroup | `CLONE_NEWCGROUP` | `cgroup` | `/proc/self/cgroup` 的根视图 | **不改变资源归属**，只改「看到哪一层」 |
| Time | `CLONE_NEWTIME` | `time` | `CLOCK_MONOTONIC`/`BOOTTIME` 偏移 | **不影响 `CLOCK_REALTIME`**；只对之后创建的子进程生效 |

**机制**：所有 namespace 引用打包在 `struct nsproxy`（`include/linux/nsproxy.h`），`task_struct->nsproxy` 指向它。`copy_namespaces()`（`kernel/nsproxy.c`）在 `clone()` 时按标志创建新的 nsproxy/namespace；`setns()` 改的是调用者的 nsproxy（PID namespace 例外：只影响之后 fork 的子进程）。

**隔离的是「视图」，不是「资源」**：namespace 让进程看不到别的东西，但**不限制它用多少**。CPU、内存、I/O 的配额是 cgroup；文件权限是 uid/gid + LSM；系统调用是 seccomp。**这四件事一起配，才是完整的容器隔离。**

### 6.3 PID namespace 的三个坑

**结论**：PID namespace 里进程看到的第一号进程是 PID 1，但它在宿主上有一个完全不同的 PID；这个「双 PID」带来三个必须知道的语义。

1. **PID 1 是孤儿回收者**：ns 内任何进程的父进程退出后，孤儿会被 reparent 到 PID 1，由它 `wait()` 回收。不 `wait()` 就堆僵尸。
2. **PID 1 对信号「免疫」**：内核规定，PID namespace 的 init 对**没有安装处理函数的信号**默认忽略（包括 `SIGTERM`、`SIGINT`）。所以 `docker stop` 发 `SIGTERM` 给一个没写信号处理的 PID 1，它会「装作没听见」，10 秒后被 `SIGKILL`——这就是「容器停止总是等 10 秒」的原因。
3. **从父 namespace 发信号有额外限制**：父 ns 给子 ns 的 PID 1 发信号，只有该 init 安装了对应 handler 才会投递（`SIGKILL`/`SIGSTOP` 除外）。

**实践**：应用要么自己处理 `SIGTERM` 并 `wait()` 子进程，要么用 `tini`/`dumb-init` 做 PID 1（`docker run --init`），要么在 Kubernetes 里配 `shareProcessNamespace` + 正确的 `preStop`。

### 6.4 mount namespace 与挂载传播

**机制**：每个 mount namespace 有自己的一棵挂载树（`struct mnt_namespace`，`fs/namespace.c`）。`clone(CLONE_NEWNS)` 时 `copy_mnt_ns()` 复制当前挂载树，此后 `mount()`/`umount()` 只影响本 ns。

| 传播类型 | 行为 | 用途 |
| --- | --- | --- |
| `MS_SHARED` | 挂载/卸载事件双向传播给同组 peer | 默认（systemd 把 `/` 设为 shared） |
| `MS_SLAVE` | 只接收不发送 | 容器 rootfs：宿主新挂载能进来，容器挂载不污染宿主 |
| `MS_PRIVATE` | 完全不传播 | 完全隔离 |
| `MS_UNBINDABLE` | 不可被 bind mount | 防止被复制 |

**`pivot_root` 与 `chroot` 的区别**：`chroot` 只改进程「看到的根」，没有真正换根——进程持有旧根 fd 或能 `chdir("..")` 就逃得出去；`pivot_root(new_root, put_old)` 把**整个 mount namespace 的根**换成 `new_root`，旧根挂到 `put_old` 再卸载，逃逸面小得多。

runc 的实现（`libcontainer/rootfs_linux.go`）：`pivotRoot()` 先 `Fchdir(root)`，再 `PivotRoot(".", ".")`，然后 `Fchdir(oldroot)`、把旧根设为 `MS_SLAVE|MS_REC`、`umount2(".", MNT_DETACH)`，最后 `Chdir("/")`。配了 `NoPivotRoot` 就走 `msMoveRoot()`：`mount(rootfs, "/", MS_MOVE)` + `chroot()`。**没有新 mount namespace 时只能退回 `chroot()`**——这也是「容器必须有自己的 mount ns」的原因之一。

### 6.5 network、user 与 rootless

**network namespace**：每个 net ns 有独立的网卡列表、路由表、ARP 表、iptables/nftables、socket 端口空间、`/proc/net` 视图。新建时只有一张 `lo`，而且是 down 的。容器组网的本质是「把宿主上一对 veth 的一端 move 进容器 ns，配 IP、起路由、写 NAT」：`ip link add veth0 type veth peer name veth1`、`ip link set veth1 netns demo`，再在 ns 内 `ip addr add 10.0.0.2/24 dev veth1`、`ip link set veth1 up`、`ip link set lo up`、`ip route add default via 10.0.0.1`。

**边界**：net ns 隔离「协议栈实例」，不隔离「带宽」——带宽要靠 `tc`（HTB/TBF）或 eBPF。`--net=host` 就是不加 net ns，端口冲突、iptables 互相影响都会回来。

**user namespace**：让进程在 ns 内拥有另一套 uid/gid，通过 `/proc/PID/uid_map`、`gid_map` 映射到宿主真实 uid。写映射的规则很严：**非特权进程只能把自己当前的 uid 映射成 ns 内的一个 uid，且只能写一次**（映射多个 uid 需要 `newuidmap` setuid helper，或先有 `CAP_SETUID`）。

```bash
unshare --user --map-root-user --pid --fork --mount-proc bash
cat /proc/self/uid_map      # 0  1000  1  （ns 内 0 → 宿主 1000）
```

**rootless 容器** = user ns + 用户态网络（slirp4netns/pasta）+ fuse-overlayfs：不用 root 就能跑容器，代价是网络性能低、部分文件系统/设备不可用、`ping` 需要额外配置（`net.ipv4.ping_group_range`）。**边界**：userns 内的 root 只在该 userns 作用域内有效；userns 是内核攻击面（大量提权 CVE 出在映射、挂载、`CAP_SYS_ADMIN` 检查上），很多发行版因此限制非特权 userns（`kernel.unprivileged_userns_clone=0`）；嵌套受 `max_user_namespaces` 限制。

### 6.6 cgroup namespace 与 time namespace

**cgroup namespace** 只改变 `/proc/self/cgroup` 和 `/proc/self/mountinfo` 里 cgroup 路径的「根」，容器里看到 `/`，宿主真实路径被隐藏。**它不改变资源归属**——资源仍由真实层级决定。作用是让容器里的 systemd、监控 agent 看不到宿主的 cgroup 树。

**time namespace**（5.6+，`CLONE_NEWTIME`）：只偏移 `CLOCK_MONOTONIC` 和 `CLOCK_BOOTTIME`，**不偏移 `CLOCK_REALTIME`**；`unshare(CLONE_NEWTIME)` 只影响之后 fork 的子进程；偏移通过 `/proc/PID/timens_offsets` 设置（`monotonic <sec> <nsec>`、`boottime <sec> <nsec>`）；主要用途是 CRIU checkpoint/restore——恢复的进程要「感觉时间没过去」，否则定时器和超时逻辑全乱。

**坑**：容器里改时区（`TZ`、`/etc/localtime`）和 time namespace 是两件事。**时区是用户态库的事**（glibc 读 `TZ`/`/etc/localtime`），time namespace 是内核时钟的事。镜像没装 tzdata、JVM 缓存时区、`/etc/localtime` 是只读挂载——这三件事经常一起导致「容器时间差 8 小时」。

### 6.7 cgroup v2：模型

**结论**：cgroup v1 是「每个控制器一棵树」，进程可同时属于多棵树，导致「同一进程在不同控制器下位置不同」的混乱；**cgroup v2 是单一层级（unified hierarchy）**——所有控制器挂在同一棵树上，一个进程在树里只有一个位置。

| 维度 | cgroup v1 | cgroup v2 |
| --- | --- | --- |
| 层级 | 每控制器一棵（cpu、memory、blkio…） | 单一树 |
| 进程列表 | `tasks`、`cgroup.procs` | `cgroup.threads`、`cgroup.procs` |
| CPU 限额 | `cpu.cfs_quota_us`/`cpu.cfs_period_us` | `cpu.max`（"quota period" 一行） |
| 内存限额 | `memory.limit_in_bytes` | `memory.max`/`memory.high`/`memory.low` |
| 控制器开关 | 挂载即启用 | `cgroup.controllers` + `cgroup.subtree_control` 显式启用 |
| 内部进程 | 允许 | **非根 cgroup 自身有进程时，不能在 `cgroup.subtree_control` 启用 domain 控制器** |

**机制（启用控制器）**：

```bash
cat /sys/fs/cgroup/cgroup.controllers          # cpu io memory pids
echo "+cpu +memory" > /sys/fs/cgroup/cgroup.subtree_control
mkdir /sys/fs/cgroup/demo
cat /sys/fs/cgroup/demo/cgroup.controllers     # 现在能看到 cpu memory
```

**"no internal process" 规则**是 v2 最反直觉的地方：**非根 cgroup 只有在自身不含任何进程时，才能在自己的 `cgroup.subtree_control` 里启用 domain 控制器（cpu、memory 等）**（根 cgroup 例外）——不是「有控制器的 cgroup 不能放进程」。判断看两处：`cgroup.subtree_control` 是否列了该控制器，以及该 cgroup 自身的 `cgroup.procs` 是否为空；已有进程时写 `+cpu` 返回 `EBUSY`。这么设计的理由是：控制器要在启用它的那一层把资源分给子 cgroup，若同层还有进程，子 cgroup 就得和父层的「内部进程」竞争——所以按 v2 文档的说法，**进程最终只落在叶子 cgroup**。叶子没有子 cgroup，它的 `cpu.max`/`memory.max` 等接口文件由父级 `subtree_control` 启用，自身同时有进程和这些文件完全正常。systemd 因此把每个 service 放到独立叶子 cgroup，中间层只做分类。正确做法是先建子 cgroup、把进程迁下去，再在父级启用控制器。

### 6.8 CPU 控制器：`cpu.max` 与 throttling

```bash
echo "50000 100000" > /sys/fs/cgroup/demo/cpu.max   # 每 100 ms 最多跑 50 ms，即 0.5 CPU
echo 200 > /sys/fs/cgroup/demo/cpu.weight           # 相对权重，默认 100，范围 1~10000
cat /sys/fs/cgroup/demo/cpu.stat
```

| 字段 | 含义 |
| --- | --- |
| `usage_usec` / `user_usec` / `system_usec` | 该 cgroup 及后代的总/用户/内核 CPU 时间 |
| `nr_periods` | 经过的调度周期数 |
| `nr_throttled` | 被限流的周期数 |
| `throttled_usec` | 被限流的总时长 |
| `nr_bursts` / `burst_usec` | 使用 burst 额度的次数与时长（5.14+） |

**CFS bandwidth 的工作方式**：每个 period（默认 100 ms）给 cgroup 一个 runtime 配额，用完就**整个 cgroup 被 throttle 到下一个 period**。经典现象：**平均 CPU 只有 20%，却频繁被 throttle**——多个线程在 period 开头同时唤醒，瞬间把配额打光，剩下 80 ms 全部停摆。

**边界**：`cpu.max` 限制的是**带宽**，不是**核数**；`nproc`、JVM 的 `availableProcessors()` 看到的是宿主核数（JDK 10+ 的 `UseContainerSupport` 会读 `cpu.max` 修正）。period 越小越平滑但调度开销越大；period 越大突发容忍度高但延迟抖动大。`cpu.weight` 只在竞争时起作用，`cpu.max` 是硬上限；`cpu.max.burst`（5.14+）允许攒额度，缓解周期性突发，但不是万能药。

### 6.9 memory 控制器：`memory.max`、`memory.high` 与 OOM

```bash
echo 100M > /sys/fs/cgroup/demo/memory.max      # 硬限制，超了触发 cgroup OOM
echo 80M  > /sys/fs/cgroup/demo/memory.high     # 软限制，超了节流+回收，不杀进程
echo 0    > /sys/fs/cgroup/demo/memory.swap.max # 禁用 swap
cat /sys/fs/cgroup/demo/memory.events
cat /sys/fs/cgroup/demo/memory.stat | head
cat /sys/fs/cgroup/demo/memory.pressure
```

`memory.events` 的字段（v2 文档）：`low`、`high`、`max`、`oom`、`oom_kill`、`oom_group_kill`、`sock_throttled`。**`oom_kill` 才是「真的杀了进程」，`max` 只表示「触到硬限制的次数」。**

| 文件 | 语义 | 超限后果 |
| --- | --- | --- |
| `memory.min` | 硬保护，不可回收 | 内核优先保住 |
| `memory.high` | 节流线（`memory.low` 是软保护，有压力才回收） | 进程被限速、强制回收，**不杀** |
| `memory.max` | 硬上限 | 回收不掉就 **cgroup OOM kill** |

**边界**：**page cache 也算在 cgroup 内存里**，读大文件会把 `memory.current` 顶到上限，但内核会先回收 page cache，不一定 OOM——看 `memory.stat` 的 `file` 与 `anon` 才能判断「真内存」。OOM killer 在 cgroup 内选人，看 `oom_score`（受 `oom_score_adj` 影响）；`memory.oom.group=1` 让整个 cgroup 一起死，适合「一个 Pod 内 sidecar 不该独活」。`memory.high` 会导致「CPU 被同步回收打满」，应用感觉「变慢但没死」，容易误判为 CPU 问题。

### 6.10 io、pids 与其他控制器

`io.max` 按 `$MAJ:$MIN` 写 `rbps`/`wbps`/`riops`/`wiops`，`max` 表示取消限制；`pids.max` 限制 cgroup 内 task 数（线程也算），是防 fork bomb 的标准手段；`cgroup.freeze`（5.2+）暂停整组，`cgroup.kill`（5.14+）整体击杀。**`cgroup.kill` 比「遍历 `cgroup.procs` 逐个 kill」可靠**，因为它处理了「kill 过程中又 fork 出新进程」的竞态。

### 6.11 rootfs 与 overlayfs

**结论**：镜像分层不是「把文件复制来复制去」，而是 **overlayfs 的 lowerdir 列表**——只读镜像层叠在下面，可写容器层在上面，读写时「下层文件第一次被写就复制到上层（copy-up）」。

```bash
mount -t overlay overlay \
  -o lowerdir=/var/lib/containerd/.../layer3:/.../layer2:/.../layer1,\
     upperdir=/var/lib/containerd/.../layer4,\
     workdir=/var/lib/containerd/.../work \
  /var/lib/containerd/.../merged
```

| 目录 | 角色 | 读写 |
| --- | --- | --- |
| `lowerdir` | 镜像层（可多个，冒号分隔） | 只读 |
| `upperdir` | 容器可写层 | 读写 |
| `merged` | 合并视图，作为容器 rootfs（`workdir` 是内核内部工作目录） | 写落到 upper |

**细节**：**copy-up**——第一次写 lower 文件时整个文件被复制到 upper，所以「改大文件一行」代价是「复制整个文件」；**whiteout**——删除 lower 文件时在 upper 创建 0/0 字符设备表示「已删」；**opaque 目录**——上层目录标记后完全遮蔽下层同名目录；**镜像层共享**——多容器用同一镜像时 lower 层共享、upper 各自独立，这是「秒级启动、省磁盘」的根本原因。**边界**：overlayfs 的 inode 号、`st_dev`、硬链接语义与普通文件系统不完全一致，对 `mmap` 写、`O_DIRECT`、某些 `ioctl` 支持有限；数据库类负载在 overlay 上性能差，通常要挂 volume。

### 6.12 运行时调用链

```mermaid
flowchart TB
    subgraph HOST["宿主机内核（共享）"]
        K["Linux 6.12<br/>namespace / cgroup / overlayfs / seccomp / LSM"]
    end
    subgraph RT["容器运行时"]
        KUBELET["kubelet"] -->|"CRI gRPC"| CD["containerd"]
        CD -->|"exec"| SHIM["containerd-shim-runc-v2<br/>每容器一个，持有 stdio / 退出状态"]
        SHIM -->|"OCI bundle"| RUNC["runc create / start<br/>config.json + rootfs"]
    end
    subgraph PROC["容器进程"]
        INIT["容器 init（PID 1）"]
        APP["应用进程"]
    end
    RUNC -->|"clone(CLONE_NEW*)<br/>pivot_root / setuid / seccomp / cgroup"| INIT
    INIT --> APP
    APP -.->|"系统调用"| K
    INIT -.->|"系统调用"| K
    RUNC -.->|"系统调用"| K
```

**OCI 规范**定义 bundle：`config.json`（进程参数、env、namespaces、cgroup、capabilities、seccomp、rootfs 路径）+ `rootfs/`。生命周期是 `create` → `start` → `delete`。

runc 的实际动作（简化）：**re-exec 自己**（`runc init` 作为子进程，通过 netlink 收到 `bootstrapData`：clone flags、uid/gid 映射、time offsets）；**clone** 时带上 `CLONE_NEWNS|CLONE_NEWPID|CLONE_NEWNET|...`（注意 **PID namespace 只对子进程生效**，所以要先 clone 出 init、init 再 fork 出真正容器进程）；**配置** rootfs 挂载与 `pivot_root`、hostname、`setuid/setgid`、`capset` 丢 caps、装 seccomp、写 cgroup；**execve** 入口命令；**shim 接管** stdio 与退出状态，这样 containerd 重启不影响容器。

**`clone3` 的改进**：5.7 起支持 `CLONE_INTO_CGROUP`，新进程可以**直接出生在目标 cgroup**，避免「先 fork 再写 `cgroup.procs`」的竞态；runc 默认仍以 `clone(2)` 为主，crun 等新运行时会利用 `clone3`。

### 6.13 可复现：手工造一个「容器」

```bash
sudo unshare --user --map-root-user --pid --fork --mount-proc \
             --mount --uts --ipc --net --cgroup bash
hostname demo-container; ip link          # UTS ns；只有 lo 且 down
ip link set lo up; echo $$; ps -ef        # 你是 PID 1，只看到 bash/ps
cat /proc/self/cgroup                     # cgroup 路径被「重根」

mkdir -p /tmp/{lower,upper,work,merged}; echo hello > /tmp/lower/a.txt
mount -t overlay overlay -o lowerdir=/tmp/lower,upperdir=/tmp/upper,workdir=/tmp/work /tmp/merged
cat /tmp/merged/a.txt; echo world > /tmp/merged/b.txt   # 写落到 upper
```

从宿主另一个终端观察：

```bash
ps -eo pid,cmd | grep 'unshare --user'      # 容器仍是宿主的普通进程
sudo nsenter -t <PID> -a -- ps -ef          # 进入它的全部 namespace
sudo ls -l /proc/<PID>/ns/                  # 相同 inode = 同一个 ns
```

**这一步能亲手验证**：namespace 只是「换视图」，`unshare` 出来的 bash 仍然是宿主上的普通进程；容器里的 `ps` 看不到宿主进程，只是因为 PID namespace 换了。

---

## 7. 隔离的边界：容器不是安全边界

### 7.1 共享内核意味着什么

**结论**：两个容器之间没有硬件隔离，它们跑在**同一个内核**上。任何一个容器能触发的内核漏洞，都可能影响整台机器上的所有容器和宿主。**所以容器是资源隔离与打包手段，不是对抗恶意代码的安全边界。**

| 层 | 容器（runc） | 虚拟机 |
| --- | --- | --- |
| 硬件 | 共享 | 虚拟化（VT-x/AMD-V） |
| 内核 | **共享** | 各自独立 guest kernel |
| 故障域 | 整机 | 单 VM |
| 内核漏洞影响 | **所有容器** | 单 VM（除非逃逸 hypervisor） |

### 7.2 攻击面清单

| 攻击面 | 风险 | 缓解 |
| --- | --- | --- |
| **内核漏洞** | 提权/逃逸（Dirty COW、Dirty Pipe） | 及时打补丁；强隔离用 VM/gVisor |
| **特权容器**（`--privileged`） | 几乎等于宿主 root：全部 caps、全部设备、可写 `/proc/sys` | 禁止；用最小 caps |
| **`CAP_SYS_ADMIN`** | 「新 root」：mount、namespace、`/proc/sys`、eBPF | 默认丢弃，按需授予 |
| **挂载宿主目录**（`-v /:/host`） | 直接读写宿主文件 | 只挂必要路径、只读、`nosuid,noexec` |
| **挂 `docker.sock`** | 容器内控制 Docker → 起特权容器 → 逃逸 | 禁止；用受限 API 代理 |
| **cgroup v1 `release_agent`** | 写 release_agent 让宿主执行命令 | 用 cgroup v2；限制写权限 |
| **`/proc/sys` 可写** | 改 `core_pattern`、`kptr_restrict` | 只读挂载 `/proc/sys` |
| **user namespace** | 内核提权 CVE 高发区 | 限制非特权 userns；打补丁 |

### 7.3 capabilities、LSM 与 seccomp

**capabilities 把 root 拆成碎片**：传统 Unix 的 root 是「全有或全无」，capabilities 把特权拆成几十项，容器可以「只要 `NET_BIND_SERVICE`，不要 `SYS_ADMIN`」。五个集合：Permitted（最多可拥有）、Effective（当前生效）、Inheritable（execve 可继承）、Bounding（永不能获得的上界）、Ambient（非特权 execve 后仍保留）。用 `capsh --print`、`grep Cap /proc/self/status` 查看，`docker run --cap-drop=ALL --cap-add=NET_BIND_SERVICE` 按需授予。

Docker 默认保留约 14 项：`CHOWN`、`DAC_OVERRIDE`、`FOWNER`、`FSETID`、`KILL`、`SETGID`、`SETUID`、`SETPCAP`、`NET_BIND_SERVICE`、`NET_RAW`、`SYS_CHROOT`、`MKNOD`、`AUDIT_WRITE`、`SETFCAP`。**`CAP_SYS_ADMIN` 不在其中**——它是「容器逃逸第一嫌疑人」，能 mount、改 namespace、写 `/proc/sys`、加载 eBPF。

**LSM 管「能访问哪个具体对象」**，与 capabilities 互补：AppArmor 是路径-based（`docker-default` profile，Ubuntu/Debian 默认），SELinux 是标签-based（`container_t`，RHEL 系默认）。`cat /proc/self/attr/current` 看当前上下文。**边界**：`docker-default` 是「允许大部分、禁止少数」的宽松策略，不是强沙箱；要真正起作用需要自定义策略。

**seccomp 管「能不能调这个 syscall」**（3.6），三者叠加才是完整防线。

### 7.4 逃逸面与容器 vs 虚拟机

**逃逸分类**：内核漏洞（Dirty COW、Dirty Pipe、overlayfs 提权）；配置错误（`--privileged`、挂 `docker.sock`/`/`、`hostPID`+`hostPath`）；能力滥用（`CAP_SYS_ADMIN`+mount、`CAP_SYS_MODULE` 加载模块）；运行时漏洞（runc fd 泄漏 CVE-2024-21626）；供应链（恶意镜像）。**一句话：「容器逃逸」很少是「攻破 namespace」，多半是「你给了他一个不该给的能力/挂载/特权」。**

| 方案 | 隔离边界 | 内核 | 启动 | 密度 | 兼容性 | 典型场景 |
| --- | --- | --- | --- | --- | --- | --- |
| **runc** | namespace + cgroup + LSM | 共享宿主内核 | 毫秒级 | 最高 | 完整 | 可信业务、内部服务、CI |
| **Kata** | 轻量 VM（KVM）+ guest kernel + agent | 每 Pod 一个 guest 内核 | 数百毫秒 | 中 | 完整（真内核） | 多租户、强隔离 |
| **Firecracker** | microVM（KVM） | 每 microVM 一个内核 | 官方 ~125 ms、<5 MiB 开销 | 高 | 完整 | Serverless |
| **gVisor** | 用户态内核（Sentry）拦截 syscall | 宿主内核只跑 Sentry | 数十~数百毫秒 | 中高 | **部分**（syscall 需实现） | GKE Sandbox、不可信代码 |

**边界**：Kata 的代价是「每 Pod 一个内核」——内存、启动延迟、设备透传复杂度都上来了；Firecracker 是为高密度短生命周期设计的 microVM，裁剪到只剩 virtio-net/block、串口、最小设备模型，不是通用 VM；gVisor 用 Go 实现用户态内核，宿主内核暴露面小，但**兼容性**是代价——不是所有 syscall/ioctl 都实现，性能敏感调用可能变慢或不支持。

**选型口诀**：**跑自己的代码 → runc；跑别人的代码 → gVisor/Kata；跑不可信的多租户代码 → 虚拟机级隔离 + 最小权限。**

---

## 8. 观测与扩展：eBPF、perf 与 ftrace

### 8.1 eBPF 是什么

**结论**：eBPF 是「把用户写的、经过验证的字节码安全地注入内核事件点执行」的机制。它让观测从「改内核/装模块」变成「加载一个程序」，是过去十年 Linux 可观测性最大的变化。

**机制**：用户态用 clang 把 C 编译成 eBPF 字节码，通过 `bpf(2)` 的 `BPF_PROG_LOAD` 提交；内核 **verifier**（`kernel/bpf/verifier.c` 的 `bpf_check()`）做静态检查——不能越界访问、不能无限循环（5.3 起支持有界循环）、栈不超过 512 字节、只能调允许的 helper；通过后 JIT 编译成机器码（`CONFIG_BPF_JIT`），挂到事件点；程序通过 **map** 与用户态交换数据。

| 类型 | 挂载点 | 典型用途 |
| --- | --- | --- |
| `kprobe`/`kretprobe` | 任意内核函数入口/返回 | 调试、追踪内部函数 |
| `tracepoint` | 内核静态 tracepoint | 稳定 ABI 的观测（syscall、sched、net） |
| `fentry`/`fexit` | 函数入口/出口（BTF） | 比 kprobe 更快更安全 |
| `XDP` | 网卡驱动收包最早点 | DDoS 清洗、负载均衡（Cilium） |
| `cgroup/*` | cgroup 钩子（skb、sock、sysctl） | 按容器做策略 |
| `LSM` | LSM 钩子 | 自定义安全策略（Tetragon） |

**verifier 保证**内存安全、终止性、类型安全；**不保证**逻辑正确（可以写一个合法但拖慢系统的程序）、不防侧信道（eBPF 能读内核内存，Spectre 类攻击仍可能）、verifier 自身也是内核代码，verifier 漏洞就是内核漏洞。

**map 常见类型**：`HASH`（通用）、`ARRAY`（索引固定）、`PERCPU_HASH`/`PERCPU_ARRAY`（免锁统计）、`RINGBUF`（5.8+，多生产者单消费者、有序）、`PERF_EVENT_ARRAY`、`PROG_ARRAY`（tail call）、`LRU_HASH`。**CO-RE**（Compile Once – Run Everywhere）用 BTF 描述内核类型，程序里用 `BPF_CORE_READ()` 读字段，加载时由 libbpf 按目标内核 BTF 重定位——同一份二进制可跑在不同内核版本，BTF 在 `/sys/kernel/btf/vmlinux`。

### 8.2 bpftrace 示例

```bash
# 按进程统计 openat 次数（^C 后输出 @[node]: 812 / @[sshd]: 31）
sudo bpftrace -e 'tracepoint:syscalls:sys_enter_openat { @[comm] = count(); }'

# 找出超过 1 ms 的系统调用
sudo bpftrace -e '
tracepoint:raw_syscalls:sys_enter { @start[tid] = nsecs; }
tracepoint:raw_syscalls:sys_exit /@start[tid]/ {
    $d = nsecs - @start[tid];
    if ($d > 1000000) { printf("tid=%d %s %d us\n", tid, comm, $d / 1000); }
    delete(@start[tid]);
}'
```

**边界**：bpftrace 依赖 BTF 与 tracepoint/kprobe 的稳定性；kprobe 挂在内核函数上，函数改名/内联就失效；生产要限制程序数量与复杂度（verifier 在大程序上耗时明显）。

### 8.3 eBPF 的安全边界

**结论**：eBPF **不是**「让不可信代码安全运行」的沙箱。verifier 保证「内存安全 + 终止性」，但 eBPF 程序运行在内核态、拥有内核权限，一旦 verifier 有 bug，就是内核提权。

| 风险 | 说明 | 控制 |
| --- | --- | --- |
| verifier 漏洞 | 历史多个 CVE（越界读写、类型混淆） | 升级内核；限制谁能加载 |
| 权限过大 | 能读内核内存、改网络行为 | `CAP_BPF` + `CAP_PERFMON`（5.8 拆分），不用 `CAP_SYS_ADMIN` 一把梭 |
| 拒绝服务 | 程序太慢、map 太大 | verifier 限制 + cgroup 资源限制 |
| 信息泄露 | 读内核指针/敏感数据 | `kptr_restrict`、`dmesg_restrict` |

### 8.4 perf、ftrace 与容器里的观测坑

```bash
perf stat -e cycles,instructions,cache-misses,syscalls:sys_enter_read ./app
perf record -g -F 99 -p <pid> -- sleep 10 && perf report
perf trace -s -p <pid> -- sleep 5        # 系统调用汇总，开销远低于 strace

cd /sys/kernel/tracing                   # ftrace：函数级追踪
echo function_graph > current_tracer; echo 'vfs_read' > set_graph_function
echo 1 > tracing_on; sleep 1; echo 0 > tracing_on; cat trace | head -50
```

| 工具 | 开销 | 适合 | 不适合 |
| --- | --- | --- | --- |
| `strace` | 高（ptrace，每次 syscall 停两次） | 单进程调试、少量 syscall | 生产、高并发 |
| `perf trace` | 低（tracepoint） | 生产 syscall 统计 | 精确单步 |
| `ftrace` / `bpftrace` | 低 | 内核函数链、自定义聚合 | 用户态、复杂状态机 |

**容器里的坑**：eBPF 需要 `CAP_BPF`/`CAP_PERFMON`（或 `CAP_SYS_ADMIN`），很多容器默认没有，`--privileged` 又太危险——常见做法是「观测 agent 以 hostPID + 特权跑在节点上」；容器镜像里没有 `/sys/kernel/btf/vmlinux`，要挂载或打包 BTF；`/sys/kernel/debug`、`/sys/kernel/tracing` 默认没挂载；容器里的 `/proc` 是 PID ns 视图，要观测宿主得 `nsenter` 或用 `hostPID`。

---

## 9. 工程判断：什么时候容器，什么时候虚拟机

### 9.1 决策表

| 你的场景 | 建议 | 理由 |
| --- | --- | --- |
| 内部微服务、CI/CD、无状态服务 | **runc 容器** | 启动快、密度高、生态成熟 |
| 多租户 SaaS，跑客户代码 | **VM / Kata / gVisor** | 共享内核不能作为安全边界 |
| Serverless、短生命周期函数 | **Firecracker 类 microVM** | 启动快 + 强隔离 |
| 需要特定内核版本/内核模块 | **VM** | 容器共享宿主内核 |
| 数据库等有状态服务 | **容器 + 持久卷，或 VM** | overlay 性能、I/O 隔离 |

**多租户的纵深防御**（必须用容器跑不可信代码时）：运行时换 gVisor/Kata；`cap-drop=ALL`、只读 rootfs、`no_new_privs`、非 root uid；seccomp 白名单；AppArmor/SELinux；网络默认拒绝；`cpu.max`/`memory.max`/`pids.max`/`io.max` 防 DoS；不可信负载单独节点池；及时补丁。

### 9.2 CPU limits 与 throttling

**结论**：`cpu.max` 是**硬配额**，不是「保证」。设置不当会让「CPU 用量很低但延迟很高」。

**机制回顾**：每 100 ms 一个 period，配额用完就 throttle 到下一个 period。多线程应用在 period 开头一起唤醒 → 瞬间打满配额 → 剩余时间全部停摆 → p99 出现规律性尖峰。

**判断**：`cpu.stat` 里 `nr_throttled / nr_periods` 比例高 = 经常限流；`throttled_usec / usage_usec` 高 = 限流时间占比大。**处理**：先确认是否真的需要 limit（Kubernetes 的 `requests` 影响调度、`limits` 影响运行时，很多团队只设 requests）；必须设时 quota 留突发余量，或用 `cpu.max.burst`。**不要用 CPU limit 做「隔离」**——它不隔离缓存、不隔离内存带宽，只隔离时间片。

### 9.3 内存 limit、OOM 与 PID 1

**内存**：`memory.max` 超限触发 cgroup OOM kill，退出码 **137**（128 + SIGKILL 9）。但 137 不等于「一定 OOM」——也可能是 `docker stop` 超时后的 SIGKILL、或节点驱逐。

```bash
kubectl describe pod <pod> | grep -A3 'Last State'   # Reason: OOMKilled
cat /sys/fs/cgroup/.../memory.events                 # oom / oom_kill
dmesg | grep -i 'oom-kill\|Memory cgroup out of memory'
cat /sys/fs/cgroup/.../memory.stat | grep -E '^(anon|file|slab) '
```

**工程要点**：page cache 算在 cgroup 里但可回收，`memory.current` 接近 `memory.max` 不一定马上 OOM；Java 堆之外还有 Metaspace、线程栈、DirectByteBuffer、JIT 代码缓存，`-XX:MaxRAMPercentage=75` 比「等于 limit」安全；sidecar 共享 Pod 的内存 limit；`memory.high` 可以做「软刹车」，先节流逼应用释放，而不是直接杀。

**PID 1 的两项责任**：回收孤儿、处理/转发信号。

| 问题 | 原因 | 解决 |
| --- | --- | --- |
| 僵尸进程 | PID 1 不 `wait()` 孤儿 | `tini`/`dumb-init`，或应用自己 `wait()` |
| `SIGTERM` 被忽略 | PID 1 对无 handler 的信号默认忽略 | 注册 handler；`--init` |
| 子进程收不到信号 | shell 形式启动（`sh -c`） | 用 exec 形式（`CMD ["app"]`） |
| 优雅退出超时 | 默认 10 s 后 SIGKILL | 调 `terminationGracePeriodSeconds`、`preStop` 排空 |

### 9.4 时区/时钟与常见误区

**时区坑**：容器时间差 8 小时，通常是镜像无 tzdata / `TZ` 未设 / `/etc/localtime` 缺失——挂载宿主 `/etc/localtime` 或设 `TZ=Asia/Shanghai`；JVM 启动时缓存时区，要加 `-Duser.timezone=Asia/Shanghai`；`CLOCK_MONOTONIC` 会受 time namespace 偏移，业务别依赖绝对值；NTP 回拨会影响 `CLOCK_REALTIME`，超时计算用 `CLOCK_MONOTONIC`。

| 误区 | 事实 |
| --- | --- |
| 「容器是轻量虚拟机」 | 容器是进程 + namespace + cgroup，没有虚拟化层 |
| 「容器更安全，因为隔离」 | 隔离强度取决于内核；共享内核不是安全边界 |
| 「`--privileged` 只是多点权限」 | 几乎等于宿主 root |
| 「CPU limit 保证性能」 | 只保证上限，不保证下限；还会 throttle |
| 「内存没超 limit 就不会 OOM」 | 瞬时峰值、page cache、内核内存都可能触发 |

---

## 10. 排查手册：从「看不到进程」到 OOMKilled

### 10.1 容器里看不到宿主进程

**结论**：这是 PID namespace 的正常行为。容器里的 `/proc` 只挂载了本 namespace 的 PID 视图：容器内 `ps -ef` 只有容器进程，`/proc` 下的数字目录数量与容器内进程数一致；宿主上 `nsenter -t 1 -p -- ps -ef` 可进宿主 PID ns，`docker run --pid=host` 共享宿主视图（危险）。

### 10.2 `/proc` 与 namespace 的关系

| 路径 | 含义 |
| --- | --- |
| `/proc/<pid>/ns/*` | 该进程所属的各 namespace（符号链接，如 `pid:[4026531836]`） |
| `/proc/<pid>/root` | 该进程的根目录（可「穿过」容器 rootfs） |
| `/proc/<pid>/cgroup` | cgroup 路径（v2 形如 `0::/demo`） |
| `/proc/<pid>/status` | `CapEff`、`NSpid`（各层 PID）、`Seccomp` 模式 |

**判断两个进程是否同一 namespace**：比较 `/proc/<pid>/ns/<type>` 的 inode，相同即同一个：

```bash
sudo ls -l /proc/1234/ns/ /proc/5678/ns/
# pid:[4026531836] 相同 → 同一个 PID namespace
```

### 10.3 nsenter 进入

```bash
PID=$(docker inspect -f '{{.State.Pid}}' web)
sudo nsenter -t $PID -a -- bash            # 全部 namespace
sudo nsenter -t $PID -m -n -- ip addr      # 只进 mount + net
sudo nsenter -t $PID -p --fork -- ps -ef   # 只进 PID ns（要 --fork）
sudo nsenter -t $PID -C -- cat /proc/self/cgroup   # 只进 cgroup ns
```

**边界**：`nsenter` 需要 `CAP_SYS_ADMIN`（在目标 user ns 里有权限）；rootless 容器宿主 root 也未必进得去；进 PID ns 时 shell 本身不会变成 PID 1，只有 `fork` 出来的子进程才在新 ns 里。

### 10.4 cgroup 指标与 PSI

```bash
cat /proc/<pid>/cgroup                                  # 0::/system.slice/docker-<id>.scope
cat /sys/fs/cgroup/<path>/cpu.stat                      # nr_throttled / throttled_usec
cat /sys/fs/cgroup/<path>/memory.current
cat /sys/fs/cgroup/<path>/memory.events                 # oom / oom_kill
cat /sys/fs/cgroup/<path>/memory.stat | grep -E '^(anon|file|slab) '
cat /sys/fs/cgroup/<path>/cpu.pressure                  # 也可看 memory/io pressure
```

**PSI（pressure stall information）** 判断「资源是否真的不够」：

```bash
cat /proc/pressure/cpu
# some avg10=12.34 avg60=8.21 avg300=4.56 total=12345678
cat /proc/pressure/memory
cat /proc/pressure/io
```

`some` 表示「至少有一个任务在等」，`full` 表示「所有任务都在等」。**`avg10` 高但 CPU 利用率不高**，说明瓶颈在别处（I/O、锁、内存回收）。

### 10.5 dmesg 被限制

```bash
dmesg
# dmesg: read kernel buffer failed: Operation not permitted
```

**原因**：`kernel.dmesg_restrict=1`（很多发行版默认），只有 `CAP_SYSLOG` 能读，容器默认没有。**处理**：宿主上 `sudo dmesg`、`journalctl -k`，或用节点级日志采集；容器里加 `CAP_SYSLOG` 不推荐。同理 `/proc/kallsyms` 受 `kptr_restrict` 限制，`/proc/sys` 在容器里通常只读，`perf_event_open` 受 `perf_event_paranoid` 限制。

### 10.6 排查决策表

| 症状 | 先看 | 可能原因 |
| --- | --- | --- |
| 容器启动即退出 | `docker logs`、退出码 | 入口命令错、依赖缺失、权限不足 |
| 退出码 137 | `memory.events`、`describe pod` | OOMKilled、SIGKILL、驱逐 |
| 延迟周期性尖峰 | `cpu.stat` 的 `nr_throttled` | CPU throttling |
| CPU 不高但很慢 | `/proc/pressure/io`、`memory.stat` | I/O 等待、内存回收、锁竞争 |
| 看不到其他进程 | `/proc/<pid>/ns/pid` | PID namespace（正常） |
| `dmesg` 无权限 | `kernel.dmesg_restrict` | 缺 `CAP_SYSLOG` |
| 网络不通 | `ip addr`、`ip route`、`iptables` | lo down、veth 未配、NAT 规则 |

---

## 11. 高频追问集

1. **宏内核 vs 微内核？** 区别在服务运行的特权级与通信方式；宏内核函数调用快、生态好，代价是故障不隔离；LKM 只解决裁剪，不是隔离。
2. **为什么分两种态？切换时 CPU 做了什么？** 把危险指令集中到受审计代码 + 地址空间隔离。x86 `syscall` 保存 RIP→RCX、RFLAGS→R11，从 MSR 取入口与 CS/SS，**不换栈**；arm64 用 `svc` 写 `ELR_EL1`/`SPSR_EL1`。
3. **系统调用完整路径？6.12 与 5.x 的差别？** `syscall` → `entry_SYSCALL_64` → `do_syscall_64` → `syscall_enter_from_user_mode` → `do_syscall_x64` → `x64_sys_call` 的 switch → `__x64_sys_*` → `SYSCALL_DEFINE*`；6.9 起不再用 `sys_call_table[]` 分发（6.12 沿用）。
4. **参数怎么传？为什么第 4 个是 r10？** `RDI/RSI/RDX/R10/R8/R9`，因为 `syscall` 用 `RCX` 存返回地址；超过 6 个传结构体指针。返回值负数即 `-errno`。
5. **vDSO 是什么？** 内核映射到用户态的代码 + 共享数据页，`clock_gettime`/`gettimeofday`/`time`/`getcpu`/`clock_getres`（6.11+ `getrandom`）不进内核，几十 ns；数据页用 seqlock 保护。
6. **系统调用开销构成与优化？** 指令 + 保存恢复 + 内核检查（seccomp/ptrace/KPTI）+ 实际工作；优化用批处理、大缓冲、`mmap`、vDSO、`io_uring`、减少线程切换。
7. **seccomp 能做什么、不能做什么？** 按 syscall 号与参数值过滤，动作 allow/errno/kill/trap/user_notif；不能解引用指针、不能看字符串；黑名单不完备；文件访问控制归 LSM。
8. **上下半部为什么分开？** 上半部在关中断上下文，必须短；耗时工作推迟到下半部（softirq/tasklet/workqueue/threaded IRQ），避免丢中断、增延迟。
9. **softirq、tasklet、workqueue 怎么选？** softirq 用于高频无睡眠需求；tasklet 是 softirq 的串行封装，新代码不推荐；workqueue 可睡眠；threaded IRQ 适合处理本身要睡眠。
10. **为什么中断上下文不能睡眠？** 没有可调度的 task；持 spinlock 睡会死锁；关中断睡会让系统失联；中断栈小。缺页异常例外；PREEMPT_RT 规则不同。
11. **RCU 为什么读侧零开销？代价？** 读者不加锁、不写共享数据；写者等宽限期（所有 CPU 过静止状态）再释放旧版本；代价是写延迟高、内存暂时翻倍。
12. **namespace 有几种？** 8 种：mnt、pid、net、ipc、uts、user、cgroup、time；只隔离视图不隔离资源；PID 1 有特殊语义，time ns 不影响 REALTIME。
13. **容器启动时内核做了什么？** clone(CLONE_NEW*) → mount rootfs → pivot_root → setuid/capset/seccomp → 写 cgroup → execve；PID ns 要配合 fork。
14. **pivot_root 与 chroot 的区别？** chroot 只改「看到的根」，持旧 fd 或 `chdir("..")` 可逃逸；pivot_root 换整个 mount ns 的根并卸载旧根。
15. **cgroup v2 与 v1 的核心区别？** 单一层级、控制器显式启用、no internal process、`cpu.max`/`memory.max` 统一接口、PSI；v1 每控制器一棵树。
16. **CPU limit 为什么「用量低但延迟高」？** 突发的多线程在 period 开头打光配额，剩下时间整个 cgroup 被 throttle；看 `nr_throttled`/`throttled_usec`。
17. **内存超限会怎样？** 先回收 page cache，回收不掉触发 cgroup OOM kill，退出码 137；看 `memory.events.oom_kill`，但 137 不一定是 OOM。
18. **容器是安全边界吗？** 不是。共享内核，内核漏洞影响所有容器；逃逸多来自特权/挂载/能力配置错误。
19. **gVisor 与 Kata 的隔离思路？** Kata 是每 Pod 一个真内核的轻量 VM，兼容好、开销大；gVisor 用用户态内核拦截 syscall，暴露面小、兼容性与性能有代价。
20. **eBPF 为什么安全？边界在哪？** verifier 静态检查内存安全、终止性、类型；但 verifier 自身可能有漏洞，eBPF 有内核权限，不是「不可信代码沙箱」。
21. **容器里看不到宿主进程？** PID namespace 的正常行为；`nsenter -t <pid> -p` 或 `--pid=host`；比较 `/proc/<pid>/ns/pid` 的 inode。
22. **dmesg 为什么没权限？** `kernel.dmesg_restrict=1`，需要 `CAP_SYSLOG`；用宿主 `dmesg`/`journalctl -k` 或节点级采集。

---

## 12. 参考资料

**手册与规范**

- `man 7 namespaces`、`man 7 cgroups`、`man 2 seccomp`、`man 2 syscall`、`man 7 vdso`、`man 2 clone`、`man 2 unshare`、`man 1 nsenter`、`man 2 pivot_root`
- 内核文档 `Documentation/admin-guide/cgroup-v2.rst`（https://docs.kernel.org/admin-guide/cgroup-v2.html）——控制器文件、`cpu.stat`/`memory.events` 字段、`io.max` 格式的权威出处
- `Documentation/core-api/entry.rst` —— 系统调用/中断入口框架；`Documentation/locking/` —— spinlock、mutex、RCU
- OCI Runtime Spec：https://github.com/opencontainers/runtime-spec ；OCI Image Spec：https://github.com/opencontainers/image-spec

**源码锚点（Linux 6.12）**

- `arch/x86/entry/entry_64.S#entry_SYSCALL_64`、`arch/x86/entry/common.c#do_syscall_64`、`#do_syscall_x64` —— 入口、分发、`array_index_nospec`、SYSRET 前置检查
- `arch/x86/entry/syscall_64.c#x64_sys_call` —— 6.9 起 switch 分发；文件内注释说明 `sys_call_table[]` 已不用于分发；编号 ABI 见 `syscalls/syscall_64.tbl`
- `include/linux/entry-common.h#syscall_enter_from_user_mode`、`kernel/entry/common.c#syscall_exit_to_user_mode`、`#irqentry_enter`、`#irqentry_exit` —— 进入/退出侧与中断入口状态机
- `arch/x86/kernel/idt.c#idt_setup_from_table`、`kernel/irq/handle.c#__handle_irq_event_percpu`、`kernel/irq/manage.c#request_threaded_irq` —— IDT、action 链、线程化
- `kernel/softirq.c#__do_softirq`、`#raise_softirq_irqoff`、`#tasklet_action_common` —— 软中断预算（10 轮 / 2 ms）
- `kernel/workqueue.c#process_one_work`、`net/core/dev.c#net_rx_action`、`#napi_poll`、`kernel/time/tick-sched.c#tick_nohz_handler` —— worker、NAPI、NO_HZ
- `kernel/fork.c#kernel_clone`、`#copy_process`、`#ksys_unshare`、`kernel/nsproxy.c#copy_namespaces`、`fs/namespace.c#copy_mnt_ns`、`#ksys_mount` —— clone/unshare 与 mount ns
- `kernel/cgroup/cgroup.c`、`kernel/cgroup/cgroup-v1.c`、`kernel/sched/core.c#cpu_max_write`、`mm/memcontrol.c#memory_max_write`、`#memory_events_show` —— cgroup 与 CPU/内存控制器
- `kernel/seccomp.c#__secure_computing`、`#seccomp_run_filters`、`arch/x86/mm/pti.c` —— seccomp 与 KPTI
- `arch/x86/entry/vdso/vclock_gettime.c#__vdso_clock_gettime`、`vdso.lds.S`、`kernel/bpf/verifier.c#bpf_check`、`kernel/bpf/syscall.c#__sys_bpf` —— vDSO 与 eBPF

**运行时与生态**

- runc 源码：`libcontainer/rootfs_linux.go`（`pivotRoot`、`msMoveRoot`、`prepareRootfs`）、`libcontainer/container_linux.go`（`bootstrapData`、`newInitProcess`）
- containerd 文档：https://github.com/containerd/containerd/tree/main/docs
- Kata：https://katacontainers.io/ ；Firecracker：https://firecracker-microvm.github.io/ ；gVisor：https://gvisor.dev/
- eBPF 文档：https://docs.ebpf.io/ ；bpftrace：https://bpftrace.org/
- CVE：Dirty COW（CVE-2016-5195）、Dirty Pipe（CVE-2022-0847）、runc fd 泄漏（CVE-2024-21626）
- 说明：容器生态迭代很快，接口以 2024–2025 年稳定版本为准；内核行为以 6.12 为基线，5.x 与 6.x 的差异在正文单独标注；性能数字为量级参考，随硬件、内核配置与缓解措施变化。

---

## 13. 附：一页速记

- **宏内核**：所有服务在一个地址空间，函数调用快、故障不隔离；LKM 只解决裁剪，不是隔离。
- **特权级**：x86 ring 0/3、arm64 EL0/EL1（+EL2 虚拟化、EL3 安全）；`syscall`/`svc` 是合法入口；KPTI 在用户页表只留蹦床，代价是切 CR3、冲 TLB。
- **系统调用路径**：`syscall` → `entry_SYSCALL_64` → `do_syscall_64` → `syscall_enter_from_user_mode` → `do_syscall_x64` → `x64_sys_call`（switch）→ `__x64_sys_*` → `SYSCALL_DEFINE*`；参数 `RDI/RSI/RDX/R10/R8/R9`（第 4 个是 `R10`，因 `RCX` 被 `syscall` 占用）。
- **6.9 起变化**：`sys_call_table[]` 不再用于分发，只给 ftrace；分发走 `switch`（6.12 沿用）。
- **vDSO**：`clock_gettime`/`gettimeofday`/`time`/`getcpu`/`clock_getres`（+6.11 `getrandom`）不进内核，十几 ns。
- **seccomp**：BPF 过滤 syscall 号与参数值，动作 KILL > TRAP > ERRNO > USER_NOTIF > TRACE > LOG > ALLOW；指针内容看不到，黑名单不完备。
- **中断**：上半部短、下半部推迟；softirq 静态 10 个、预算 10 轮/2 ms，超了交给 `ksoftirqd`；workqueue 可睡眠；threaded IRQ 每 IRQ 一线程。
- **不能睡眠**：中断上下文没有 task 可调度、持 spinlock 睡会死锁、关中断睡会失联、栈小；PREEMPT_RT 例外。
- **namespace 8 种**：mnt/pid/net/ipc/uts/user/cgroup/time；**只隔离视图，不隔离资源**。
- **PID 1 两个坑**：不 `wait()` 堆僵尸；无 handler 的信号默认忽略（`docker stop` 等 10 s）。
- **cgroup v2**：单一层级、`cgroup.controllers` + `subtree_control` 启用、非根 cgroup 自身有进程时不能在其 `subtree_control` 启用 domain 控制器（no internal process），进程落在叶子。
- **CPU**：`cpu.max "quota period"` 是硬配额，period 开头打光就 throttle 到下一 period；看 `nr_throttled`/`throttled_usec`。
- **内存**：`memory.high` 节流不杀，`memory.max` 回收不掉就 cgroup OOM；`memory.events.oom_kill` 才是真杀；退出码 137 ≠ 一定 OOM。
- **rootfs 与运行时链**：overlayfs 的 lowerdir（镜像层，只读）+ upperdir（容器层，可写）+ workdir；copy-up、whiteout；kubelet → containerd → shim → runc → clone(CLONE_NEW*) → pivot_root → execve。
- **容器不是安全边界**：共享内核；逃逸多来自 `--privileged`、`CAP_SYS_ADMIN`、挂 `docker.sock`/宿主目录、内核 CVE。
- **强隔离**：Kata（轻量 VM + 真内核）、Firecracker（microVM，~125 ms 启动）、gVisor（用户态内核，兼容性有代价）。
- **eBPF**：verifier 保证内存安全与终止性，但不保证逻辑正确、不防侧信道、自身可能有漏洞；需要 `CAP_BPF`/`CAP_PERFMON`。
- **排查**：看不到进程 = PID ns；`nsenter -t <pid> -a` 进入；cgroup 指标看 `cpu.stat`/`memory.events`/PSI；`dmesg` 受 `dmesg_restrict` 限制。

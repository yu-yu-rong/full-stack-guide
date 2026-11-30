# 进程、线程与 CPU 调度：从 task_struct 到 EEVDF

> 一句话概括：Linux 里「进程」和「线程」只是同一张 `task_struct` 在不同共享标志下的两种组合，内核真正调度的是 task；
> 而 CPU 调度从 O(1) 的优先级数组、CFS 的虚拟运行时间，演进到 EEVDF 的「lag + 虚拟截止时间」，本质上一直在回答同一个问题——**谁该运行、运行多久、下一个是谁**。

预计阅读时间：大约 90 分钟

所属主题：[操作系统常见面试题总结](summary.md)

版本基线：**Linux 6.12 LTS**（2024-11 发布）。EEVDF 自 6.6 起成为 fair 调度类的默认算法；sched_ext 自 6.12 起进入主线。源码锚点统一用 `文件#函数` 形式，行为差异在相关小节标注版本。本文写**内核视角**；Java 语言层的线程状态、中断与线程池语义见 [线程基础与生命周期](../backend/java/concurrency/thread-basics-and-lifecycle.md)、[线程池](../backend/java/concurrency/thread-pool.md)，本文只在模型对照处交叉链接。

---

## 0. 阅读路线

| 读者 | 建议阅读 | 关注点 |
| --- | --- | --- |
| 初级（1 年内） | 1、2.1、3.1~3.3、4.1~4.2、5.5 | 进程/线程区别、fork 做了什么、任务状态、nice 是什么 |
| 中级（1~3 年） | 2、3 全部，4 全部，5.1~5.3、5.8~5.9 | COW、僵尸/孤儿、上下文切换成本、CFS 与 EEVDF 的差别 |
| 高级（3 年+） | 3.4、4.4~4.6、5.2~5.7、6、8 | 源码路径、lag/VD 公式、RT 风险、优先级反转、线程数推导 |
| 选型/架构 | 1.3、5.7~5.9、7.1~7.5、8 全部、9 | 调度类选择、sched_ext、cgroup 限额、容器与实时性判断 |

目录：

1. 程序、进程、线程与协程
2. 进程描述：task_struct、thread_info 与内核栈
3. 创建与终止：fork、COW、execve 与回收
4. 状态与上下文切换
5. 调度演进：O(1) → CFS → EEVDF
6. 优先级反转与解决
7. 进程间通信
8. 工程判断：线程数、切换、容器与实时性
9. 排查手册与案例
10. 高频追问集
11. 参考资料
附：一页速记

---

## 1. 程序、进程、线程与协程

### 1.1 四个概念，一条边界
**结论**：程序是磁盘上的静态文件；进程是程序的一次执行实例，持有独立地址空间与资源；线程是进程内的执行流，共享地址空间但独享栈和寄存器；协程/纤程是用户态调度的执行单元，切换不经过内核。

| 概念 | 资源归属 | 调度者 | 切换成本 | 典型代表 |
| --- | --- | --- | --- | --- |
| 程序 | 无（ELF 文件） | 不调度 | — | `/bin/ls` |
| 进程 | 独立 mm、files、fs、signal、nsproxy | 内核 | 高（页表/TLB/缓存） | 一个 JVM 实例 |
| 内核线程 | 无用户 mm，共享内核地址空间 | 内核 | 中 | `kworker`、`ksoftirqd` |
| 用户线程 | 共享进程 mm/files，独享栈/TLS | 内核（1:1） | 中低 | pthread |
| 协程/纤程 | 用户态栈，通常共享线程 | 用户态运行时 | 极低（几十 ns~百 ns） | goroutine、Java 虚拟线程 |

**边界**：「线程切换比进程便宜」只在**同一地址空间内**成立；跨进程切换要换页表，TLB 与缓存污染更重。协程的「轻」也不是免费的：它把调度责任转移给运行时，一旦底层线程被阻塞，挂在其上的所有协程都会停摆（除非运行时能把阻塞点改成非阻塞）。

### 1.2 Linux 的统一抽象：一切皆 task
**结论**：Linux 内核不区分「进程」和「线程」，统一用 `task_struct` 表示一个**可调度实体**；所谓进程，是共享同一 `tgid`（thread group id）的一组 task，加上共享的 `mm`、`files`、`sighand` 等资源。

- `pid` 是每个 task 的唯一号，`tgid` 是线程组号（主线程 `pid == tgid`）；`getpid()` 返回 `tgid`，`gettid()` 返回 `pid`，`/proc/<pid>/task/` 才列出线程。
- 「创建线程」在内核看来就是 `clone()` 时多传几个 `CLONE_*` 标志（3.2 的表）。

**边界**：这套统一抽象让线程实现极简，但也带来语义混淆：`kill(pid)` 作用于整个线程组，`tgkill` 才能精确发给某个线程；信号处理、`wait`、`/proc` 的很多接口都按「进程」而不是「task」设计。

### 1.3 线程模型：1:1、N:1 与 M:N
**结论**：用户线程与内核调度实体的映射有三种模型。现代通用系统走 1:1；海量并发运行时走 M:N，用少量内核线程承载大量用户态执行单元。

| 模型 | 映射 | 优点 | 代价 | 代表 |
| --- | --- | --- | --- | --- |
| 1:1 | 每个用户线程一个内核 task | 阻塞系统调用简单、可多核并行 | 线程贵（栈 + 内核对象 + 切换） | NPTL/pthread、Java 平台线程 |
| N:1 | 多用户线程复用一个内核线程 | 切换极快、无需内核参与 | 一个阻塞全阻塞、无法多核 | 早期 green threads |
| M:N | M 个用户执行单元跑在 N 个内核线程上 | 兼顾数量与并行 | 运行时复杂、pinning/阻塞点处理难 | goroutine、Java 虚拟线程、Erlang process |

**机制（NPTL 1:1）**：glibc 的 NPTL 用 `clone()` 创建线程，传入 `CLONE_VM | CLONE_FS | CLONE_FILES | CLONE_SIGHAND | CLONE_THREAD | CLONE_SYSVSEM | CLONE_SETTLS | CLONE_PARENT_SETTID | CLONE_CHILD_CLEARTID`，再用 futex 做用户态同步。每个线程有独立的 `task_struct`、内核栈、用户栈和 TLS，但共享 `mm` 与文件表。

**机制（M:N）**：Go 运行时把 goroutine 放在 P（逻辑处理器）的本地队列，由 M（内核线程）通过 work-stealing 取走执行；Java 虚拟线程（JEP 444，JDK 21 正式）把虚拟线程挂载到 ForkJoinPool 的载体线程上，遇到可卸载的阻塞点（`park`、socket、`BlockingQueue` 等）就 unmount，而不是占住内核线程。两者的共同点是：**阻塞点必须能被运行时接管**，否则一个阻塞会拖住整个载体线程（虚拟线程里叫 pinning）。

**边界**：M:N 不是「更快的线程」，而是「更便宜的等待」。CPU 密集型任务用虚拟线程不会变快，反而多一层调度；它也不该池化。详见 [虚拟线程](../backend/java/concurrency/virtual-threads.md)。

**追问：为什么 Java 平台线程是 1:1，而虚拟线程要 M:N？** 平台线程把「Java 线程」直接绑定到内核 task，语义最简单、JNI/阻塞 IO 天然可用，但每个线程约 1MB 栈且切换要走内核；虚拟线程把「线程」降级为用户态对象，只在真正执行时占用载体线程，才能支撑百万级阻塞任务。

---

## 2. 进程描述：task_struct、thread_info 与内核栈

### 2.1 task_struct 的关键字段
**结论**：`task_struct` 是内核的「进程控制块」，几百个字段可以按五类记忆：**状态与调度、地址空间、文件与命名空间、凭证与信号、亲缘关系**。

| 类别 | 字段（6.12） | 作用 |
| --- | --- | --- |
| 状态/调度 | `__state`、`flags`、`on_cpu`、`sched_class`、`prio/static_prio/normal_prio/rt_priority`、`policy`、`se/rt/dl/scx` | 是否可运行、用哪个调度类、优先级与调度实体 |
| 亲和性 | `cpus_ptr`、`cpus_mask`、`nr_cpus_allowed`、`max_allowed_capacity` | 允许在哪些 CPU 上跑、异构核容量 |
| 地址空间 | `mm`、`active_mm` | 用户地址空间；内核线程 `mm == NULL`，借用 `active_mm` |
| 文件/命名空间 | `fs`、`files`、`nsproxy` | cwd/root、打开文件表、mount/pid/net 等命名空间 |
| 信号/凭证 | `signal`、`sighand`、`cred`、`real_cred`、`comm` | 线程组共享的信号状态、处理函数表、权限 |
| 亲缘 | `pid`、`tgid`、`parent`、`real_parent`、`children`、`sibling`、`group_leader` | 进程树、线程组、SIGCHLD 接收者 |
| 同步 | `pi_waiters`、`pi_top_task`、`pi_blocked_on`、`pi_state_list` | RT-mutex/futex 优先级继承链（第 6 节） |
| 架构状态 | `thread` | 寄存器、FPU 状态等（`switch_to` 保存/恢复） |

几个容易答错的点：

- 状态字段在源码里叫 `__state`，不是 `state`；`TASK_RUNNING` 的值是 **0**，所以「判断是否可运行」常用 `p->__state == TASK_RUNNING`，而「是否在睡眠」看非零。
- `parent` 是**接收 SIGCHLD、被 `wait4` 报告**的父进程；`real_parent` 是生物学父进程，ptrace 或 subreaper 场景下两者会分离。

### 2.2 thread_info 与内核栈
**结论**：每个 task 有一块内核栈，x86_64 默认 **16KB**（4 页，`THREAD_SIZE_ORDER = 2`）；开启 `CONFIG_VMAP_STACK` 后内核栈被虚拟映射并带 guard page，溢出会触发 fault 而不是静默踩坏相邻内存。`thread_info` 在 x86_64 上通过 `CONFIG_THREAD_INFO_IN_TASK` 内嵌在 `task_struct` 的第一个字段，保存 `flags`、`cpu` 等少量信息；`current` 通过 per-CPU 的 `current_task` 取得，不再靠栈地址掩码。

**边界**：内核栈很小，深递归、大局部数组、深层调用链都可能溢出；`CONFIG_VMAP_STACK` 把「静默破坏」变成「可观测的 oops」，但不会让栈变大。内核线程同样有 `task_struct` 和内核栈，只是没有用户 `mm`。

**实践**：`cat /proc/<pid>/stack` 可看内核栈（需权限）；`echo t > /proc/sysrq-trigger` 会打印所有任务的内核栈；`/proc/<pid>/wchan` 给出睡眠点符号。

### 2.3 进程树与 init
**结论**：内核启动时先有 `init_task`（PID 0，swapper/idle），它创建 `kernel_init`（随后成为用户态 PID 1）和 `kthreadd`（PID 2，所有内核线程之父）。用户进程通过 `children`/`sibling` 链表挂成树；父进程退出后，孤儿被重新挂到最近的 subreaper 或 PID 1 下。

进程树可以记成：`init_task`(PID 0) → `kernel_init`(PID 1) 与 `kthreadd`(PID 2)；PID 1 拉起 systemd/容器 entrypoint，业务进程再挂线程组。

**机制**：`copy_process` 把新 task 挂到 `current->children`，并设置 `parent/real_parent`；`exit_notify` 调用 `forget_original_parent`，按「同线程组存活线程 → subreaper 祖先 → PID 命名空间的 child_reaper」顺序重挂孤儿。

**边界**：PID 1 的特殊性来自「它不能被普通信号杀死、它负责回收孤儿」；容器里如果 PID 1 是业务程序且不 `wait`，孤儿会堆积成僵尸。PID 命名空间让每个容器有自己的 PID 1，宿主机看到的是另一套编号。

**观察**：`pstree -alp $$` 看进程树，`ls /proc/$$/task` 看线程组，`grep -E '^(State|Threads|voluntary|nonvoluntary)' /proc/$$/status` 看状态与切换计数，`cat /proc/$$/wchan` 看睡眠点。

---

## 3. 创建与终止：fork、COW、execve 与回收

### 3.1 fork、vfork、clone：同一套内核路径
**结论**：三者最终都走 `kernel_clone()` → `copy_process()`；差别只在传入的 `clone_flags` 与 `exit_signal`。`fork()` 是 `clone(SIGCHLD, 0)`，`vfork()` 是 `clone(CLONE_VM | CLONE_VFORK | SIGCHLD)`，线程是带 `CLONE_THREAD` 等标志的 `clone()`。

| 维度 | fork | vfork | clone（线程） |
| --- | --- | --- | --- |
| 地址空间 | 复制（COW） | **共享**父进程 mm | 共享（`CLONE_VM`） |
| 父进程是否阻塞 | 否 | **是**，直到子 exec/exit | 否 |
| 子进程能否改内存 | 能（COW 私有副本） | **不能**，会破坏父进程 | 能（本来就是共享） |
| 典型用途 | 通用创建 | `posix_spawn` 的历史优化 | pthread_create |
| 风险 | 页表复制成本 | 子进程只能调 `execve/_exit` | 共享资源需自行同步 |

内核入口（6.12）：`kernel/fork.c#SYSCALL_DEFINE0(fork)` 只设 `.exit_signal = SIGCHLD` 后调 `kernel_clone()`；`#SYSCALL_DEFINE0(vfork)` 再加 `.flags = CLONE_VFORK | CLONE_VM`。`vfork` 的父进程在 `wait_for_vfork_done()` 上等待，子进程 `execve()` 或 `_exit()` 时 `complete_vfork_done()` 唤醒它。它省掉页表复制，但语义极窄：子进程在 exec 前修改任何共享状态都会直接影响父进程。

### 3.2 clone 标志就是「共享矩阵」
**结论**：`clone_flags` 的每一位决定「复制还是共享」某一类资源；`copy_process` 按固定顺序逐项处理，任一失败都会回滚已创建的部分。

| 标志 | 共享的资源 | 不传时的行为 |
| --- | --- | --- |
| `CLONE_VM` | 地址空间（`mm`） | `dup_mm()` 复制页表，页设为 COW |
| `CLONE_FS` | cwd/root/umask（`fs_struct`） | `copy_fs_struct()` |
| `CLONE_FILES` | 打开文件描述符表 | `copy_files()` 复制 fd 表 |
| `CLONE_SIGHAND` | 信号处理函数表 | `copy_sighand()` |
| `CLONE_THREAD` | 同一线程组（同 tgid） | 新进程、新 tgid |
| `CLONE_SYSVSEM` | System V 信号量的 undo 列表 | 独立 undo |
| `CLONE_SETTLS` / `PARENT_SETTID` / `CHILD_CLEARTID` | TLS、写回子 tid、退出时清零并 futex 唤醒 | 继承/不写/不唤醒 |
| `CLONE_VFORK` | 父进程阻塞到子 exec/exit | 不阻塞 |
| `CLONE_NEW*` | 新建命名空间（pid/mnt/net/uts/ipc/user/cgroup） | 共享 |

`CLONE_THREAD` 隐含要求 `CLONE_SIGHAND`；`CLONE_SIGHAND` 隐含要求 `CLONE_VM`。这些约束在 `copy_process` 的参数检查里强制执行。

### 3.3 fork 的内核路径
**结论**：`copy_process` 做四件事：复制 task 结构与内核栈、复制/共享资源、设置调度实体、分配 PID；返回后 `kernel_clone()` 调用 `wake_up_new_task()` 把新 task 放入运行队列。返回值在父进程里是子 PID，在子进程里是 0；「fork 返回两次」是这两条执行流的自然结果。

```c
// kernel/fork.c#copy_process → #kernel_clone（6.12，示意，省略错误处理与细节）
p = dup_task_struct(current, node);       // 复制 task_struct + 分配内核栈
copy_creds(p, clone_flags);               // 凭证（CLONE_THREAD 共享 cred）
sched_fork(clone_flags, p);               // 初始化调度实体/优先级
copy_files(clone_flags, p, ...);          // fd 表：共享或复制
copy_fs(clone_flags, p);                  // cwd/root
copy_sighand(clone_flags, p);             // 信号处理表
copy_signal(clone_flags, p);              // 线程组信号状态
copy_mm(clone_flags, p);                  // CLONE_VM 共享，否则 dup_mm
copy_namespaces(clone_flags, p);          // 命名空间
copy_io(clone_flags, p);                  // io_context
copy_thread(p, args);                     // 用户寄存器与内核栈上下文
pid = alloc_pid(p->nsproxy->pid_ns_for_children);
wake_up_new_task(p);                      // 由 kernel_clone() 在 copy_process 返回后调用
```

`copy_mm` 的分支是理解进程/线程的关键：

```c
// kernel/fork.c#copy_mm
if (clone_flags & CLONE_VM) {
    mmget(oldmm);
    mm = oldmm;              // 线程：直接共享
} else {
    mm = dup_mm(tsk, current->mm);   // 进程：复制页表并建立 COW
}
```

### 3.4 COW：fork 之后到底复制了什么
**结论**：地址空间侧细节见 [虚拟内存与分页](virtual-memory-and-paging.md) §4.5；`fork` 不复制物理页，只复制**页表**，并把父子双方的 PTE 都改成只读、增加页引用计数；任何一方写入时触发缺页，内核才复制该页（copy-on-write）。所以 fork 的成本与**虚拟内存大小/页表规模**成正比，而不是与常驻内存成正比。

```mermaid
flowchart LR
    P["父进程 VA"] --> PT1["父页表 PTE<br/>只读，指向物理页"]
    C["子进程 VA"] --> PT2["子页表 PTE<br/>只读，指向同一物理页"]
    PT1 --> F["物理页 frame<br/>refcount = 2"]
    PT2 --> F
    W["任一方写入"] --> PF["写保护缺页 #PF"]
    PF --> CP["do_wp_page：分配新页<br/>复制内容"]
    CP --> PT1
    CP --> NEW["新物理页<br/>refcount = 1"]
```

**机制**：`dup_mmap()` 遍历父进程 VMA，调用 `copy_page_range()` 复制页表项；对可写私有映射，`copy_present_pte()` 清除 `PTE_W` 并 `page_dup_rmap()`。写入时 `do_wp_page()` 判断 `page_count == 1` 则直接复用（例如父进程已退出），否则分配新页并复制。`MADV_DONTFORK` 可让某些 VMA 不出现在子进程；`MADV_WIPEONFORK` 让子进程看到零页。

**边界与代价**：

- 页表复制是 O(VMA 数 + 页表页数)，大进程 fork 仍然慢；`fork` 后立刻 `execve` 的场景（shell 启动命令）会被 `posix_spawn`/`vfork` 优化。
- COW 只保护「私有可写」映射；共享映射（`MAP_SHARED`）本来就不复制。
- 多线程进程 fork 只复制调用线程，但子进程继承全部锁状态；其他线程持有的锁在子进程里可能永远不释放，所以 `fork` 后只能调 async-signal-safe 函数，通常应立刻 `execve`。
- 内存超售下，COW 复制可能触发 OOM；`fork` 成功不代表后续写入不会失败。

**可复现示例**：

```c
// cow_demo.c: gcc -O0 cow_demo.c -o cow_demo && ./cow_demo
#include <stdio.h>
#include <stdlib.h>
#include <unistd.h>
#include <sys/wait.h>
int global_var = 100;
int main(void) {
    int stack_var = 200, *heap_var = malloc(sizeof(int));
    *heap_var = 300;
    pid_t pid = fork();
    if (pid == 0) {
        global_var = 101; stack_var = 201; *heap_var = 301;
        printf("child : %d %d %d\n", global_var, stack_var, *heap_var);
        _exit(0);
    }
    waitpid(pid, NULL, 0);
    printf("parent: %d %d %d\n", global_var, stack_var, *heap_var);
    return 0;
}
```

预期：子进程打印 101/201/301，父进程仍是 100/200/300。把 `global_var` 换成大数组并在 fork 前后观察 `/proc/<pid>/smaps` 的 `Shared_Clean`/`Private_Dirty`，可以看到「先共享、写后分裂」。

### 3.5 execve：替换，而不是新建
**结论**：`execve` 用新程序替换当前进程的**用户地址空间、代码、数据、栈和信号处理**，但保留 PID、父子关系、凭证、未设 `FD_CLOEXEC` 的文件描述符、进程组/会话、cwd、umask、nice 值等。成功时不返回，失败时返回 `-1` 并保留原进程。

| 项目 | exec 后 |
| --- | --- |
| PID/TGID、父进程、进程组、会话 | 保留 |
| 地址空间、堆栈、代码 | **替换** |
| 打开的文件描述符 | 保留（`FD_CLOEXEC` 的关闭） |
| 信号处理函数 | 捕获的复位为默认；忽略的保持忽略 |
| 信号屏蔽字、待处理信号 | 保留（POSIX 规定） |
| 凭证、cwd、umask、nice、rlimit | 保留 |
| 内存映射、共享内存 | **全部拆除** |
| 定时器、备选信号栈 | 清除 |

**机制**：`do_execveat_common()` 读入文件并填 `linux_binprm` → `bprm_execve()` → `exec_binprm()` → `search_binary_handler()` 找到 `load_elf_binary`（或脚本/binfmt_misc）→ `begin_new_exec()` 拆旧 mm、重置信号、关闭 CLOEXEC fd → 映射新 ELF、设置栈（argv/envp/auxv）→ `start_thread()` 设置用户 PC/SP，返回用户态执行入口。

**边界**：`execve` 失败时可能已经修改了部分状态（例如已关闭 CLOEXEC fd、已拆除 mm），所以「失败可回退」只在有限意义上成立；脚本的 shebang 会递归 exec 解释器；`ETXTBSY`、权限、解释器缺失是常见失败原因。装载细节见 [编译、链接与装载](../computer-fundamentals/compile-link-load-and-runtime.md)。

### 3.6 退出、wait 与状态编码
**结论**：`exit()` 最终走 `do_exit()`：释放 mm、files、fs、命名空间，把退出码写入 `exit_code`，置 `EXIT_ZOMBIE`，然后 `schedule()` 让出 CPU，永不返回。父进程通过 `wait4()` 回收，内核把「退出码 + 终止信号 + core dump 标志」编码进 `status`。

```c
// kernel/exit.c#do_exit（结构示意）
exit_mm(); exit_files(); exit_fs(); exit_task_namespaces();
exit_notify(tsk, group_dead);   // 通知父进程、重挂孤儿、置 ZOMBIE
tsk->__state = TASK_DEAD; schedule();   // 不再返回
```

`wait4` 的 `status` 编码：bit 0~6 是终止信号（0 表示正常退出），bit 7 是 core dump 标志，bit 8~15 是退出码；对应 `WIFSIGNALED/WTERMSIG`、`WCOREDUMP`、`WIFEXITED/WEXITSTATUS`。`waitpid` 常用选项：`WNOHANG`（非阻塞）、`WUNTRACED`（报告停止）、`WCONTINUED`、`__WALL`（等待所有 clone 子任务）、`__WNOTHREAD`（不等待同线程组的其他线程的子进程）。

### 3.7 僵尸、孤儿、subreaper 与 SIGCHLD
**结论**：子进程退出后，若父进程还没 `wait`，它进入 `EXIT_ZOMBIE`——地址空间、文件等已释放，但 `task_struct`、PID、退出状态仍保留，等待父进程读取。父进程先退出而子进程仍活着，子进程成为孤儿，被重挂到最近的 subreaper 或 PID 命名空间的 init。

**机制**：

- `exit_notify()` 调用 `do_notify_parent()` 向父进程发送 `exit_signal`（clone 时指定，通常 `SIGCHLD`）；若父进程显式把 `SIGCHLD` 设为 `SIG_IGN` 或设置 `SA_NOCLDWAIT`，内核直接 auto-reap，不产生僵尸。
- 父进程 `wait4()` → `wait_consider_task()` → `wait_task_zombie()` 读取状态、`release_task()` 释放僵尸。
- 孤儿重挂顺序：同线程组存活线程 → 祖先中第一个 `PR_SET_CHILD_SUBREAPER` 的进程（`find_new_reaper()` 沿 `real_parent` 向上找 `signal->is_child_subreaper`）→ PID 命名空间的 `child_reaper`（通常是 PID 1）。subreaper 由 `prctl(PR_SET_CHILD_SUBREAPER, 1)` 设置，systemd、容器运行时用它接管「孙子进程」。

**边界与代价**：

- 僵尸几乎不占内存，但占 PID 和内核对象，大量僵尸会耗尽 `pid_max`；容器里 PID 1 若是业务程序且不回收，孤儿/僵尸会持续累积——这是「容器里必须有 init（tini/dumb-init）或程序自己 wait」的根本原因。
- `SIGCHLD` 是标准信号，可能合并；用信号处理函数回收时必须循环 `waitpid(-1, ..., WNOHANG)`，且处理函数里只能调 async-signal-safe 函数。更稳的做法是 `signalfd` 或 self-pipe 把信号转成 fd 事件。

**可复现示例（僵尸 + 回收）**：

```c
// zombie_demo.c: gcc zombie_demo.c -o zombie_demo && ./zombie_demo
#include <stdio.h>
#include <unistd.h>
#include <sys/wait.h>
int main(void) {
    pid_t pid = fork();
    if (pid == 0) _exit(42);          // 子进程立刻退出
    sleep(30);                         // 父进程不 wait：子进程成为僵尸
    int status; waitpid(pid, &status, 0);
    printf("reaped: exited=%d code=%d\n", WIFEXITED(status), WEXITSTATUS(status));
    return 0;
}
```

运行期间另开终端：`ps -o pid,ppid,stat,comm -p <child>` 会看到 `Z`；`cat /proc/<child>/status` 仍可读，但 `ls /proc/<child>/fd` 为空。把 `sleep(30)` 换成 `signal(SIGCHLD, SIG_IGN)`，子进程退出即被 auto-reap，不再出现僵尸。

**追问：僵尸进程能被 `kill -9` 杀掉吗？** 不能。它已经不再运行，`SIGKILL` 只对活着的 task 有意义；唯一出路是父进程 `wait`，或让父进程退出使僵尸被 init/subreaper 收养并回收。

---

## 4. 状态与上下文切换

### 4.1 任务状态：源码里的位掩码
**结论**：`task_struct.__state` 不是枚举，而是位掩码；`TASK_RUNNING` 为 0，其余状态通过位组合表达「可被什么唤醒」。`ps` 的 `STAT` 字母是这些位和若干标志的投影。

| 状态 | 值/组合 | 含义 | 可被谁唤醒 |
| --- | --- | --- | --- |
| `TASK_RUNNING` | `0x0` | 正在跑或就在运行队列里 | — |
| `TASK_INTERRUPTIBLE` | `0x1` | 可中断睡眠 | 信号、`wake_up` |
| `TASK_UNINTERRUPTIBLE` | `0x2` | 不可中断睡眠（D） | 只能 `wake_up` |
| `TASK_KILLABLE` | `0x2 + 0x100` | 不可中断但可被致命信号唤醒 | `SIGKILL` 等 |
| `TASK_IDLE` | `0x2 + 0x400` | 不可中断且不计入负载 | `wake_up` |
| `TASK_STOPPED` | `0x4 + 0x100` | 被 `SIGSTOP` 等停止 | `SIGCONT` |
| `TASK_TRACED` | `0x8` | 被 ptrace 跟踪 | 调试器 |
| `EXIT_ZOMBIE` / `EXIT_DEAD` | `0x20` / `0x10`（`exit_state`） | 已退出等待回收 / 正在被释放 | 父进程 `wait` / — |

**边界**：`TASK_UNINTERRUPTIBLE` 不响应信号，是为了保护不可被打断的内核路径（如块设备 IO 提交）；代价是进程可能长时间 `D` 且 `kill -9` 无效。`TASK_KILLABLE` 是对这个问题的折中：仍不可被普通信号打断，但致命信号可以唤醒它走清理路径。

### 4.2 状态机

```mermaid
stateDiagram-v2
    [*] --> RUNNING: fork/clone 创建
    RUNNING --> RUNNING: 时间片用完/被抢占（仍在 runqueue）
    RUNNING --> INTERRUPTIBLE: 等待事件（sleep/wait/read）
    RUNNING --> UNINTERRUPTIBLE: 等待 IO/内核资源
    RUNNING --> KILLABLE: 等待可被致命信号打断的资源
    RUNNING --> STOPPED: SIGSTOP/SIGTSTP
    RUNNING --> TRACED: ptrace attach
    RUNNING --> ZOMBIE: exit() 且父进程未 wait
    INTERRUPTIBLE --> RUNNING: 事件到达/信号
    UNINTERRUPTIBLE --> RUNNING: 事件到达
    KILLABLE --> RUNNING: 事件到达/致命信号
    STOPPED --> RUNNING: SIGCONT
    TRACED --> RUNNING: 调试器放行
    ZOMBIE --> [*]: 父进程 wait/reap
```

`ps` 的常见 `STAT`：`R` 运行/可运行、`S` 可中断睡眠、`D` 不可中断睡眠、`T` 停止、`t` 被跟踪、`Z` 僵尸、`I` idle 内核线程；后缀 `<` 高优先级、`N` 低优先级、`s` 会话首进程、`l` 多线程、`+` 前台进程组。

### 4.3 `__schedule`：一次切换的主干
**结论**：调度发生在内核的 `__schedule()`：读取 `prev->__state`，若主动睡眠则把 prev 从运行队列摘除；调用 `pick_next_task()` 选 next；若不同则更新 `rq->curr`、`nr_switches`，进入 `context_switch()`。

```c
// kernel/sched/core.c#__schedule（6.12，节选；block_task 内部为 dequeue_task(DEQUEUE_SLEEP|flags) + on_rq 清理，此处只保留出队主干）
prev_state = READ_ONCE(prev->__state);
if (sched_mode != SM_IDLE && !preempt && prev_state) {
    if (signal_pending_state(prev_state, prev))
        WRITE_ONCE(prev->__state, TASK_RUNNING);
    else { dequeue_task(rq, prev, DEQUEUE_SLEEP | DEQUEUE_NOCLOCK); block = true; }
    switch_count = &prev->nvcsw;
}
next = pick_next_task(rq, prev, &rf);
if (likely(prev != next)) {
    rq->nr_switches++; RCU_INIT_POINTER(rq->curr, next);
    rq = context_switch(rq, prev, next, &rf);
}
```

`pick_next_task()` 按调度类优先级依次询问：stop → deadline → RT → fair → ext → idle（`sched_init()` 里的 `sched_class_above` 断言固化了这个顺序）。

### 4.4 `context_switch`：地址空间、寄存器和栈
**结论**：切换分三段：切地址空间（`switch_mm_irqs_off`，可能刷 TLB）、切寄存器与内核栈（`switch_to`）、切换后清理（`finish_task_switch`）。同进程线程共享 `mm`，可跳过页表切换；内核线程没有 `mm`，借用前一个 task 的 `active_mm`（lazy TLB）。

```c
// kernel/sched/core.c#context_switch（6.12，节选）
if (!next->mm) {                       // 切到内核线程
    enter_lazy_tlb(prev->active_mm, next);
    next->active_mm = prev->active_mm;
    if (prev->mm) mmgrab_lazy_tlb(prev->active_mm);
    else prev->active_mm = NULL;
} else {                               // 切到用户 task
    membarrier_switch_mm(rq, prev->active_mm, next->mm);
    switch_mm_irqs_off(prev->active_mm, next->mm, next);
}
prepare_lock_switch(rq, next, rf);
switch_to(prev, next, prev);           // 架构相关：保存/恢复寄存器与栈
return finish_task_switch(prev);
```

**TLB 与 PCID**：x86 切换 `CR3` 会换页表；没有 PCID 时相当于全量 TLB flush，代价高。现代 CPU 用 PCID 给 TLB 项打地址空间标签，切换时不必全刷；内核在 `switch_mm_irqs_off()` 里决定是否 `load_new_mm_cr3()`、是否设置 `TIF_NEED_FLUSH`。ARM 对应 ASID。跨进程切换的 TLB 成本远高于同进程线程切换，这是「进程切换比线程切换贵」的硬件根源。

**FPU/SIMD**：x86 的 FPU 状态默认懒切换（`TIF_NEED_FPU_LOAD`），只有真正用到时才恢复，避免每次切换都搬几百字节的 XSAVE 区域。

### 4.5 切换成本与测量
**结论**：一次上下文切换的直接成本，线程约 **1~3µs**、进程约 **2~10µs**（lmbench 量级，随 CPU、KPTI 开关与内核配置变化），包含寄存器保存/恢复、调度器逻辑、栈切换；间接成本是缓存与 TLB 污染，可能再放大数倍；跨核迁移还要加上缓存冷启动。没有「超过多少就异常」的绝对阈值，要和基线、核数、负载类型一起看。

| 观测点 | 命令 | 看什么 |
| --- | --- | --- |
| 系统总切换率 | `vmstat 1` 的 `cs` 列 | 每秒上下文切换次数；和基线比 |
| 每进程切换 | `pidstat -w -p <pid> 1` | `cswch/s`（自愿）、`nvcswch/s`（非自愿） |
| 线程级 | `pidstat -w -t -p <pid> 1` | 哪个线程在频繁切换 |
| 进程累计 | `/proc/<pid>/status` | `voluntary_ctxt_switches`、`nonvoluntary_ctxt_switches` |
| 调度延迟 | `perf sched latency` | 每个 task 的等待延迟、最大延迟 |
| 切换事件 | `perf sched record -a sleep 5 && perf sched report` | 谁切到谁、切换原因 |
| 调度统计 | `cat /proc/schedstat` | 每 CPU 的 `sched_count`、`ttwu_count`、`ttwu_local` |
| 内核追踪 | `trace-cmd record -e sched_switch -e sched_wakeup` | 精确时间线 |

示例：

```bash
vmstat 1 5                  # r 运行队列、b 不可中断睡眠、cs 切换/秒、in 中断/秒
pidstat -w -p $$ 1 5        # 进程自愿/非自愿切换
sudo perf sched record -- sleep 5
sudo perf sched latency --sort max   # 调度延迟 Top
head -3 /proc/schedstat     # 第一行是版本号
```

`/proc/schedstat` 的每 CPU 行大致是 `cpu<N> <yld_count> <sched_count> <sched_goidle> <ttwu_count> <ttwu_local> ...`；`sched_count` 增长快说明该 CPU 切换频繁，`ttwu_local` 占比低说明唤醒经常跨核。

### 4.6 自愿切换 vs 非自愿切换
**结论**：**自愿切换**（voluntary）是 task 主动睡眠让出 CPU（等 IO、锁、条件变量），计入 `nvcsw`；**非自愿切换**（involuntary）是时间片用完或被更高优先级抢占，计入 `nivcsw`。

| 现象 | 含义 | 典型原因 |
| --- | --- | --- |
| 自愿切换高、CPU 低 | 任务在等 | IO、锁竞争、条件等待、下游慢 |
| 非自愿切换高、运行队列长 | CPU 不够分 | 线程数超过核数、CPU 限额、优先级倒置 |
| 两者都高、吞吐低 | 过度并发 | 锁争用、惊群、频繁短睡眠 |
| 自愿切换低、CPU 100% | 纯计算 | 正常（CPU-bound） |

**边界**：`vmstat` 的 `cs` 包含所有 task 的切换，单看总量会误导；容器里还要排除宿主其他租户的干扰。`perf sched latency` 的「delay」是 task 从可运行到真正上 CPU 的等待，不是切换本身的耗时。

**追问：上下文切换到底贵在哪？** 直接成本是保存/恢复寄存器、切换内核栈、调度器选下一个；间接成本是 L1/L2 缓存和 TLB 失效，新 task 的代码/数据要重新预热。跨核切换还会丢失原核的缓存局部性，NUMA 下可能访问远端内存。

---

## 5. 调度演进：O(1) → CFS → EEVDF

### 5.1 三代调度器

O(1)（2.6 早期）用每 CPU 140 个优先级队列 + active/expired 位图，按最高优先级和时间片选 task，交互式启发式（sleep_avg）导致公平性差、行为难预测。CFS（2.6.23）改用 `vruntime` 红黑树，取虚拟时间最小者，但无延迟表达、靠启发式维持公平。EEVDF（6.6 起默认）用增强红黑树按 deadline 排序、子树维护 `min_vruntime`，在合格实体中选虚拟截止时间最早者。三代都在 fair 类里服务 `SCHED_NORMAL/SCHED_BATCH/SCHED_IDLE`；EEVDF 不是新调度类，而是 fair 类内部算法替换（源码仍是 `kernel/sched/fair.c`，队列仍叫 `cfs_rq`）。

### 5.2 CFS：用虚拟时间衡量公平
**结论**：CFS 给每个 task 记 `vruntime`，按权重缩放实际运行时间；每次选 `vruntime` 最小的 task，并让 `vruntime` 随实际执行推进。权重来自 nice，nice 0 的权重是 1024，每差一级约 1.25 倍。

**机制**：

- `vruntime += delta_exec * NICE_0_LOAD / weight`（`calc_delta_fair`）；权重越大，同样实际运行时间推进的虚拟时间越少，于是更容易被再次选中。
- 红黑树按 `vruntime` 排序，`cfs_rq->min_vruntime` 单调递增，作为「虚拟时间基线」；新唤醒 task 的 `vruntime` 会被钳到 `min_vruntime` 附近，避免睡眠很久的 task 获得无限信用。
- CFS 时代的时间片由 `sched_latency`（默认 6ms）和 `min_granularity`（0.75ms）共同决定；唤醒抢占由 `wakeup_granularity` 控制，新唤醒 task 的 `vruntime` 必须比当前 task 小足够多才抢占。这些 sysctl 随 EEVDF 落地（6.6/6.7）即被 `base_slice` 取代；6.12 只剩 `base_slice`/`tunable_scaling`（5.3 详述）。

**边界**：CFS 的「睡眠补偿」是一把双刃剑：短睡眠的 task 反复唤醒可以积累虚拟时间优势，造成带宽分配偏离；而长睡眠 task 在被唤醒时又可能因为 `min_vruntime` 钳制而吃亏。更根本的是，**nice 只能买带宽，买不到延迟**——一个 task 想要更短的响应时间，CFS 没有参数能表达。

### 5.3 EEVDF：lag、合格性与虚拟截止时间
**结论**：EEVDF 用两个量描述一个 task：**lag**（应得但未得的 CPU 时间）和**虚拟截止时间**（VD）。只有 `lag >= 0` 的 task 才「合格」；在所有合格 task 中，选 VD 最早的那个。公平性由 lag 保证，延迟由 slice 决定——两者解耦。

**核心公式**（源码注释口径）：

```
lag_i   = S - s_i = w_i * (V - v_i)          // 应得 - 实得
eligible ⇔ lag_i >= 0 ⇔ v_i <= V             // V 是加权平均 vruntime
VD_i    = ve_i + r_i / w_i                   // 合格时间 + slice/权重
deadline = vruntime + calc_delta_fair(slice, se)
```

其中 `V = avg_vruntime(cfs_rq)`，`v_i` 是 task 的 `vruntime`，`w_i` 是权重，`r_i` 是请求的 slice。代码里还维护一个「虚拟 lag」`vlag = V - v_i`，省掉权重因子，便于放置和衰减。

**选择过程**（`kernel/sched/fair.c#pick_eevdf`）：

1. 若运行队列只有一个实体，直接返回；
2. 当前 task 若不合格，排除；
3. 若 `RUN_TO_PARITY` 且当前 task 的 `vlag == deadline`（`set_next_entity()` 在选中时把 deadline 暂存进 vlag），说明它还没跑完本轮 slice，继续运行；
4. 否则在按 deadline 排序的红黑树里找「最早的合格实体」：树的每个节点维护子树最小 `vruntime`，可以整棵子树剪枝，复杂度 O(log n)。

**slice 与 base_slice**：6.12 的 fair 类中，调度粒度相关的 sysctl 只剩 `sysctl_sched_base_slice`，归一化默认值是 750µs（`normalized_sysctl_sched_base_slice = 750000`），实际默认值按 `750µs × (1 + ilog2(min(ncpus, 8)))` 放大（`get_update_sysctl_factor()`，`tunable_scaling=log`），8 核及以上约 **3ms**；所以在多核机器上 `cat /proc/sys/kernel/sched_base_slice` 看到的通常不是 750000。用户可通过 `sched_setattr()` 的 `sched_runtime` 指定自定义 slice，内核钳在 **100µs ~ 100ms**（`kernel/sched/syscalls.c#__setscheduler_params`）。slice 越短，VD 越早，越容易抢先运行；同样 nice 的两个 task 获得相同带宽，但短 slice 的那个会以更多、更小的片获得 CPU——这就是 EEVDF 表达「延迟敏感」的方式。

**lag 衰减与延迟出队**：睡眠 task 如果立刻按原 lag 重新入队，可以靠「睡一会儿」重置负 lag、反复占便宜。6.12 用 `se->sched_delayed` 标记「延迟出队」：task 睡眠后暂时留在运行队列，lag 随虚拟时间衰减，长时间睡眠后 lag 归零；真正需要腾出位置时才 `dequeue_entities(..., DEQUEUE_DELAYED)`。这是 EEVDF 文档所说的「decaying mechanism based on virtual run time」。

**放置策略**（`place_entity`）：唤醒/入队时，以 `avg_vruntime()` 为基准，按 `vlag` 反推 `vruntime = V - lag`，并对 lag 做 `±calc_delta_fair(max(2*slice, TICK_NSEC))` 的钳制（`entity_lag`），防止加权平均因增删实体而漂移过大。新 task 首次入队还会把 slice 减半（`PLACE_DEADLINE_INITIAL`），让它「半个片」融入竞争。

### 5.4 为什么替换 CFS，公平性发生了什么变化
**结论**：替换 CFS 的动机不是「CFS 不公平到不能用」，而是 **CFS 缺少延迟语义、且靠一堆启发式维持公平**；EEVDF 用 lag/VD 把「带宽公平」和「延迟要求」拆成两个正交维度，减少特判，行为更可预测。

| 维度 | CFS | EEVDF |
| --- | --- | --- |
| 公平性度量 | `vruntime` 最小 | `lag >= 0` 合格，再比 VD |
| 延迟表达 | 无（nice 只影响带宽） | slice 可调（`sched_setattr`），短 slice 早 VD |
| 睡眠补偿 | `min_vruntime` 钳制 + 唤醒放置启发式 | lag 衰减 + 延迟出队，规则统一 |
| 唤醒抢占 | `wakeup_granularity` 阈值 | 候选是否成为 `pick_eevdf` 最优 + 短 slice 覆盖 |
| 选择复杂度 | O(log n) 取最左 | O(log n) 增强树剪枝 |
| 主要残留问题 | 带宽偏差、交互式启发式 | lag 衰减参数、延迟与吞吐的调参 |

**公平性变化**：EEVDF 下，**负 lag 的 task 在有其他合格 task 时不会运行**，这比 CFS「谁 vruntime 小谁上」更严格地保证「欠谁的先还」；但 EEVDF 仍然是 work-conserving 的——没有其他可运行 task 时，负 lag 的 task 照样跑，不会故意空转。它也不是实时调度器：不提供截止时间保证，只是把「谁更该跑」定义得更清楚。

**边界**：EEVDF 的 lag 是「相对公平」，不是「绝对配额」；cgroup 的 `cpu.max` 仍然是硬配额 + throttling，二者叠加时，被 throttle 的 group 里的 task 可能长时间得不到 CPU，lag 再正也没用。

### 5.5 调度类、优先级与 nice
**结论**：Linux 的调度类是分层的，高优先级类先挑 task；同一 fair 类内用 nice 决定权重。实时类（RT/DL）优先于普通类，但受带宽限制，避免饿死系统。

| 调度类 | 策略 | 优先级范围 | 特点 |
| --- | --- | --- | --- |
| stop | 内部 | 最高 | CPU 热插拔、迁移、停机；不暴露给用户 |
| deadline | `SCHED_DEADLINE` | 0（`sched_priority` 必须 0） | EDF + CBS，按 runtime/deadline/period 准入 |
| rt | `SCHED_FIFO`、`SCHED_RR` | 1~99 | 固定优先级，FIFO 跑到阻塞，RR 带时间片 |
| fair | `SCHED_NORMAL`、`SCHED_BATCH`、`SCHED_IDLE` | nice -20~19 → prio 100~139 | CFS/EEVDF，按权重分带宽 |
| ext | `SCHED_EXT` | 同 fair | sched_ext BPF 调度器；未加载时按 fair 处理 |
| idle | 内部 | 最低 | 每 CPU 的 idle task |

```mermaid
flowchart TB
    RQ["每 CPU 一个 rq"] --> S1["stop"]
    RQ --> S2["deadline"]
    RQ --> S3["rt"]
    RQ --> S4["fair（EEVDF）"]
    RQ --> S5["ext"]
    RQ --> S6["idle"]
    S4 --> T["cfs_rq.tasks_timeline<br/>按 deadline 排序的红黑树<br/>子树维护 min_vruntime"]
    T --> P["pick_eevdf：<br/>合格实体中选最早 VD"]
```

**nice 与权重**：nice 0 = 权重 1024；nice 每 +1，权重约 ÷1.25；nice -20 权重 88761，nice 19 权重 15。CPU 份额近似按权重比例分配：两个 nice 0 的 task 各 50%，nice 0 与 nice 1 约为 1024:820 ≈ 55.5%:44.5%。

```bash
nice -n 10 ./batch_job; renice -n 5 -p <pid>
chrt -f 50 ./rt_task            # SCHED_FIFO
chrt -r 20 ./rr_task            # SCHED_RR
chrt -d --sched-runtime 1000000 --sched-deadline 5000000 --sched-period 10000000 0 ./dl_task
```

**边界**：nice 只影响 fair 类内部的相对份额，对 RT/DL 无效；普通用户只能降低自己的 nice（提高优先级需要 `CAP_SYS_NICE`）；`SCHED_BATCH` 是 fair 类里偏向吞吐的策略（不愿被唤醒抢占），`SCHED_IDLE` 是「只有在 CPU 空闲时才跑」的最低优先级。

### 5.6 实时调度：SCHED_FIFO / RR / DEADLINE 与风险
**结论**：RT 策略提供固定优先级抢占，适合**有界最坏执行时间**的控制路径；代价是可能饿死普通任务、放大优先级反转、让系统失去可预测性。生产环境默认开启 RT throttling，把 RT 任务的总占用限制在 95%。

| 策略 | 语义 | 时间片 | 风险 |
| --- | --- | --- | --- |
| `SCHED_FIFO` | 同优先级先到先跑，直到阻塞/主动让出/被更高优先级抢占 | 无 | 死循环会永久占核（若无 throttling） |
| `SCHED_RR` | 同优先级轮转 | 默认 100ms（`sched_rr_timeslice_ms`） | 仍有优先级反转/饥饿 |
| `SCHED_DEADLINE` | EDF + CBS，按 runtime/deadline/period 准入 | 由参数决定 | 参数配错会被拒绝；不适合无界任务 |

**RT throttling**：`/proc/sys/kernel/sched_rt_runtime_us` 默认 950000，`sched_rt_period_us` 默认 1000000，即每个 1s 周期内 RT 任务最多跑 950ms，剩余 50ms 留给普通任务。关闭它（设为 -1）会让失控的 RT 任务锁死系统；容器/云环境通常不允许普通用户改。

**PREEMPT_RT**：6.12 主线合入了长期在外的 PREEMPT_RT 补丁集，提供完全可抢占内核、线程化中断、sleeping spinlock 等能力，把最坏延迟从毫秒级压到几十微秒级；但它换的是**确定性**，不是吞吐，普通 Web 服务不需要。

**边界**：RT 不是「更快」，而是「更确定」。如果任务的最坏执行时间不可界定（GC、页缺失、锁等待、网络），RT 只会把不确定性转移给别人。优先级反转见第 6 节。

### 5.7 sched_ext：可插拔的 BPF 调度器
**结论**：sched_ext 是 6.12 引入的调度类，允许用 BPF 程序实现完整调度策略，运行时动态加载/卸载；BPF 调度器出错、卡住或按 `SysRq-S` 时，内核自动回退到 CFS，保证系统不会变砖。

**机制**：

- 配置 `CONFIG_SCHED_CLASS_EXT=y`（依赖 BPF、BTF 等），策略编号 `SCHED_EXT = 7`。
- BPF 调度器通过 `sched_ext_ops` 实现 `select_cpu`、`enqueue`、`dispatch`、`running`、`stopping` 等回调；task 在唤醒时不绑定 CPU，由 BPF 决定放到哪个 DSQ（dispatch queue）。
- `SCX_OPS_SWITCH_PARTIAL` 未设置时，加载后接管所有 `SCHED_NORMAL/BATCH/IDLE/EXT`；设置后只接管显式标记 `SCHED_EXT` 的 task。
- 未加载 BPF 调度器时，`SCHED_EXT` task 按 `SCHED_NORMAL` 由 CFS 调度；工具在 `tools/sched_ext`，示例有 `scx_simple`、`scx_lavd`、`scx_rusty`。

**边界**：sched_ext 把调度策略从内核移到 BPF，灵活性的代价是**验证与可观测性**：BPF 程序必须通过 verifier，复杂策略的调试成本高；它仍受内核 watchdog 约束，不能实现「永久不调度某个 task」这类破坏活性的策略。适合有明确 workload 特征、需要实验新策略的团队，不适合「先上了再说」。Rust for Linux 自 6.1 进入主线，但它改变的是内核实现语言，不改变调度类模型与调度语义。

### 5.8 SMP 负载均衡与 CPU 亲和性
**结论**：每个 CPU 有独立的运行队列（`rq`），调度器先在本地队列选 task；本地没活时通过负载均衡从别的 CPU 迁移 task。负载均衡由 `sched_domain` 层次（SMT → MC → NUMA）驱动，周期性 softirq、newidle、唤醒选核三条路径共同工作。

**机制**：

- **唤醒选核**：`select_task_rq_fair()` 优先选唤醒者所在 CPU 或共享缓存的 CPU（`wake_affine`），避免迁移丢缓存。
- **周期性/newidle 均衡**：`run_rebalance_domains()` 在 softirq 里按 domain 扫描并迁移 task；CPU 进入 idle 前再找一次活，减少空转。
- **NUMA balancing**：自动把 task 迁到访问其内存的节点，或把页迁到 task 所在节点。
- **亲和性**：`sched_setaffinity()` 设置 `cpus_ptr/cpus_mask`；`taskset` 是命令行封装；cpuset cgroup 提供更强的 CPU 集合隔离。

```bash
taskset -c 0-3 ./server          # 绑定到 CPU 0~3
taskset -cp <pid>                # 查看亲和性
numactl --cpunodebind=0 --membind=0 ./server
```

**边界**：绑核提高确定性，但降低灵活性；绑得太死会让某些核过载、另一些空闲。容器里 `cpuset.cpus` 与 `cpu.max` 是两套机制：前者限定「能在哪些核跑」，后者限定「总共能用多少 CPU 时间」。NUMA 绑核不绑内存，仍可能远端访问。

### 5.9 cgroup CPU 带宽：`cpu.max` 与 throttling
**结论**：cgroup v2 用 `cpu.max` 表达「每周期最多用多少 CPU 时间」，格式 `$MAX $PERIOD`（微秒），默认 `max 100000`；写入 `50000 100000` 表示 0.5 个 CPU。配额用尽后，该 cgroup 的 task 被 **throttle**，直到下一个周期才能继续。

```bash
cat /sys/fs/cgroup/myapp/cpu.max          # 例如 50000 100000
cat /sys/fs/cgroup/myapp/cpu.stat
# usage_usec / user_usec / system_usec
# nr_periods / nr_throttled / throttled_usec
cat /sys/fs/cgroup/myapp/cpu.weight       # 相对权重 1~10000
```

**机制**：CFS bandwidth 为每个 cgroup 维护 `runtime_remaining` 和周期定时器；`account_cfs_rq_runtime()` 扣减配额，归零时 `throttle_cfs_rq()` 把整个 cfs_rq 移出运行队列，并设置 `throttled`；新周期开始 `unthrottle_cfs_rq()`。`cpu.stat` 的 `nr_throttled`/`throttled_usec` 是判断「有没有被限流」的直接证据。

**边界**：throttling 按周期结算，**平均使用率低于配额也可能被 throttle**——只要某个 100ms 周期内突发用完配额，剩余时间就被冻结。这会造成 P99 毛刺，而 `top` 看到的平均 CPU 可能只有 50%。`cpu.max.burst` 允许短时透支，但不是无限缓冲。RT 带宽由 `cpu.rt.max` 单独控制。

**追问：容器里 `top` 显示 400% CPU，是用了 4 核吗？** 不一定。容器默认共享宿主 PID/CPU 视图，`top` 可能显示宿主全部 CPU；要看 cgroup 的 `cpu.stat usage_usec` 和 `cpu.max`。即使配额是 2 核，进程也可能在多个核上并行，只是总时间受限。

---

## 6. 优先级反转与解决

### 6.1 场景：高优先级被低优先级堵住
**结论**：优先级反转发生在「高优先级 task 等待低优先级 task 持有的锁，而低优先级 task 又被中优先级 task 抢占」时——结果是高优先级 task 的实际等待时间由中优先级 task 决定，优先级语义被倒置。

```mermaid
sequenceDiagram
    participant L as 低优先级 L（持锁）
    participant M as 中优先级 M（CPU 密集）
    participant H as 高优先级 H（等锁）
    L->>L: 获取锁，进入临界区
    H->>H: 抢占 L，尝试拿锁 → 阻塞
    L->>L: 被唤醒后本应继续，但被 M 抢占
    M->>M: 长时间运行（不碰锁）
    Note over H,L: H 等 L，L 等 CPU，CPU 被 M 占着
```

### 6.2 两种解法：继承与天花板

| 方案 | 规则 | 优点 | 代价 |
| --- | --- | --- | --- |
| 优先级继承（PI） | 锁持有者临时继承等待者中的最高优先级 | 不要求预先知道优先级；按需提升 | 需要跟踪等待链；多锁嵌套复杂；实现成本高 |
| 优先级天花板（PC） | 持有锁的 task 立即提升到该锁的「天花板优先级」 | 实现简单、可静态分析 | 需要预先分配天花板；可能过度提升 |

**机制（继承）**：当 H 阻塞在 L 持有的锁上，内核把 L 的优先级提升到 H 的级别；L 释放锁后恢复原优先级。若 L 又阻塞在更底层的锁上，提升沿等待链传播（chain walk），形成传递性继承。

### 6.3 Linux 的实现：rt_mutex 与 futex PI
**结论**：内核态的 PI 由 `rt_mutex` 提供，用户态由 futex 的 PI 变体提供；两者共享同一套「等待者树 + 优先级继承链」机制。

- `task_struct` 的 `pi_waiters` 是一棵按优先级排序的红黑树，记录「阻塞在我持有的 rt_mutex 上的 task」；`pi_top_task` 是其中最高优先级的等待者；`pi_blocked_on` 指向我当前阻塞的 rt_mutex。
- `task_struct` 的 `pi_state_list`（`CONFIG_FUTEX`）挂该 task 参与的 futex PI 状态；用户态 `pthread_mutexattr_setprotocol(PTHREAD_PRIO_INHERIT)` 创建的 mutex，在竞争时走 `FUTEX_LOCK_PI`，内核用 `futex_pi_state` 维护 owner/waiter 关系。
- 调整优先级的核心函数是 `kernel/locking/rtmutex.c#rt_mutex_adjust_prio_chain`：沿「阻塞者 → 锁持有者 → 再阻塞」的链条逐级提升/恢复，直到链尾或检测到死锁。

```c
pthread_mutexattr_t attr;
pthread_mutexattr_init(&attr);
pthread_mutexattr_setprotocol(&attr, PTHREAD_PRIO_INHERIT);
pthread_mutex_init(&lock, &attr);
```

**边界**：Linux 主线的 PI futex 主要实现**继承**，不是完整的优先级天花板协议；`SCHED_DEADLINE` 任务不参与普通 PI（有独立的准入/带宽机制）。普通 `synchronized`/非 PI mutex 没有继承，Java 里 `ReentrantLock(true)` 的公平性也不等于优先级继承——它只保证 FIFO 排队，不解决「低优先级持锁被中优先级抢占」。Java 层的锁语义见 [AQS 与锁](../backend/java/concurrency/aqs-and-locks.md)。

### 6.4 经典实例与工程启示
**Mars Pathfinder（1997）**：火星车在 VxWorks 上频繁重启，根因是「低优先级气象任务持锁 → 中优先级通信任务抢占 → 高优先级总线管理任务等锁超时」。当时 VxWorks 默认关闭优先级继承，启用后问题消失。这个案例说明：**优先级反转不是理论问题，而是会以「看门狗复位」的形式出现在生产里的真实故障**。

**工程启示**：多优先级共享的锁应使用 PI/天花板协议；临界区尽量短，避免持锁做 IO/分配/阻塞；监控高优先级 task 的等待时间比看 CPU 利用率更容易发现反转；用户态自研锁不会自动获得 PI，需要自己保证临界区有界。

---

## 7. 进程间通信

### 7.1 全景：拷贝次数与适用场景
**结论**：IPC 的核心差异是「数据要经过几次内核拷贝」「是否自带同步」「是否跨机器」。共享内存最快但需自己同步；pipe/socket 简单但有拷贝；eventfd/signalfd 适合做通知而不是传数据。

| 机制 | 数据拷贝 | 同步/通知 | 跨进程 | 典型场景 |
| --- | --- | --- | --- | --- |
| pipe / FIFO | 2 次（用户→内核缓冲→用户） | 阻塞读写、`poll/epoll` | 有亲缘 / 任意（FIFO） | shell 管道、父子进程流式传输 |
| 消息队列（SysV/POSIX mq） | 2 次 | 消息边界、优先级 | 是 | 结构化小消息、解耦 |
| 共享内存（shm/mmap/memfd） | 0 次（映射后直接访问） | **无**，需信号量/futex | 是 | 大块数据、数据库缓冲池、匿名共享 |
| 信号量 | 无数据 | P/V 原子操作 | 是 | 计数/互斥 |
| 信号 | 固定 `siginfo` | 异步通知 | 是 | 事件通知、终止 |
| socket（Unix/TCP） | 2 次左右（内核 socket 缓冲） | 阻塞/`poll`/`epoll` | 是（TCP 跨机） | 通用双向通信、RPC |
| eventfd | 0 次载荷（64 位计数器） | `read/write`、`poll` | 是（fd 传递） | 事件通知、唤醒 epoll |
| signalfd | 0 次载荷（读 `signalfd_siginfo`） | `poll` | 是（fd 传递） | 把信号接入事件循环 |
| memfd + mmap | 0 次 | 需同步 | 是（fd 传递） | 匿名共享内存、零拷贝 |

**边界**：「拷贝次数」是量级口径；实际还有协议栈、页表、TLB、加密校验等开销。共享内存零拷贝但**不提供任何同步**，多写者必须自己保证原子性与可见性（参见 [CPU 架构与内存一致性](../computer-fundamentals/cpu-architecture-and-memory-consistency.md)）。

### 7.2 pipe、FIFO 与 eventfd
**结论**：pipe 是内核里的一块环形缓冲区，读端/写端各一个 fd；FIFO 是有名字的 pipe，可用于无亲缘进程；eventfd 是一个 64 位计数器，专门做「通知」而不传数据。

**机制**：

- pipe 默认容量 16 页（x86_64 上 64KB），可用 `fcntl(F_SETPIPE_SZ)` 调整（受 `/proc/sys/fs/pipe-max-size` 限制）；写满/读空阻塞，`O_NONBLOCK` 下返回 `EAGAIN`。`pipe2(O_CLOEXEC | O_NONBLOCK)` 可原子设置标志，`splice()` 可在 pipe 和文件/socket 之间移动数据。
- FIFO 用 `mkfifo()` 创建，open 的读写端会阻塞直到对方打开（除非 `O_NONBLOCK`）。
- eventfd 的 `read` 返回 8 字节计数器并清零（或减 1，`EFD_SEMAPHORE`），`write` 累加；它可以直接放进 `epoll`，比 pipe 少一个 fd、少缓冲区。

**边界**：pipe 是字节流，没有消息边界；多写者小于 `PIPE_BUF`（4096）的写是原子的，超过则不保证。eventfd 计数器会饱和（`ULLONG_MAX - 1`），不能当可靠消息队列。

### 7.3 共享内存与同步
**结论**：`shmget/shmat`（SysV）或 `shm_open + mmap`（POSIX）把同一组物理页映射到多个进程的地址空间，读写不需要内核拷贝；代价是同步完全由用户负责。

典型用法：`shm_open()` + `ftruncate()` + `mmap(MAP_SHARED)` 得到共享区域；同步用 `pthread_mutexattr_setpshared(PTHREAD_PROCESS_SHARED)` 初始化进程共享 mutex，或直接用 futex/信号量。

**边界**：共享内存的生命周期独立于进程（POSIX 需要 `shm_unlink`，SysV 需要 `shmctl(IPC_RMID)`），容易泄漏；`fork` 后子进程继承映射；跨命名空间共享需要挂载/传递 fd。进程崩溃时若持有进程共享 mutex，其他进程会永久阻塞（`PTHREAD_MUTEX_ROBUST` 可缓解）。

### 7.4 信号：可靠与不可靠、处理时机与可重入
**结论**：信号是内核向 task 投递的异步通知。标准信号（1~31）不可靠：同类信号可能合并，不排队；实时信号（SIGRTMIN~SIGRTMAX，内核编号 32~64，glibc 会占用前几个）可靠：排队、带 `sigqueue` 附加值。信号在**返回用户态之前**或**可中断睡眠被唤醒时**处理；处理函数运行在用户栈（或 `sigaltstack`），必须 async-signal-safe。

**机制**：

- 发送/挂起：`kill`（线程组）、`tgkill`（指定线程）、`raise`、`pthread_kill`、`sigqueue`；每线程 `task->pending` + 线程组共享 `signal->shared_pending`，标准信号在位图里只置一位，实时信号进队列。
- 投递：`get_signal()` 在 `exit_to_user_mode` 前检查 `TIF_SIGPENDING`，选一个未阻塞的信号，设置用户栈帧，把返回地址指向处理函数；处理函数返回时走 `rt_sigreturn` 恢复上下文。
- 阻塞：`sigprocmask`/`pthread_sigmask` 修改阻塞掩码；`SIGKILL`/`SIGSTOP` 不能被阻塞、捕获或忽略。
- `SA_RESTART`：被信号打断的系统调用是否自动重启；没有它时 `read` 等返回 `EINTR`，应用必须处理。
- `signalfd`：把信号变成 fd，`read` 得到 `struct signalfd_siginfo`，适合把信号接入 `epoll` 事件循环，避免在信号处理函数里做复杂逻辑。

**边界**：

- 信号处理函数里只能调 async-signal-safe 函数（`write`、`_exit`、`sig_atomic_t` 赋值等）；`printf`、`malloc`、`pthread_mutex_lock` 都可能死锁。
- 标准信号会合并：连续两次 `SIGCHLD` 可能只处理一次，所以回收子进程必须循环 `waitpid`。
- 多线程进程中，信号可能被投递给任意未阻塞它的线程，精确控制需 `pthread_sigmask` + `sigwait`/`signalfd`；`SIGSEGV`/`SIGBUS` 由硬件异常产生，处理函数返回会重新执行故障指令，通常只能 `_exit` 或 `siglongjmp`（后者极危险）。

### 7.5 socket 与 Unix domain socket
**结论**：socket 是通用双向通信抽象；Unix domain socket（AF_UNIX）走内核内存拷贝，不经过网络协议栈，适合本机进程间高性能 RPC/传递 fd；TCP socket 跨机，额外有协议栈、拥塞控制、重传。

**机制**：`socketpair(AF_UNIX, SOCK_STREAM|SOCK_SEQPACKET, 0, sv)` 创建一对相连的 fd；`sendmsg` 配合 `SCM_RIGHTS` 可以传递文件描述符（内核复制 fd 表项）；`SO_PASSCRED` 可携带凭证。TCP 的发送/接收缓冲区、Nagle、`TCP_NODELAY`、`SO_REUSEPORT` 等属于网络栈范畴。

**边界**：Unix socket 的 `SOCK_STREAM` 仍是字节流，`SOCK_SEQPACKET` 保留消息边界；传递 fd 时接收方得到的是「指向同一打开文件描述」的新 fd，共享文件偏移。socket 的拷贝次数比共享内存多，但比 pipe 灵活（双向、可跨机、可传 fd）。

**选型一句话**：流式用 pipe/FIFO，大块共享用 shm/mmap，结构化消息用 mq，跨机用 TCP，本机高性能 RPC 用 Unix socket，通知优先 eventfd、信号接入事件循环用 signalfd。

---

## 8. 工程判断：线程数、切换、容器与实时性

### 8.1 线程数怎么定
**结论**：CPU 密集型以核数为锚（N 或 N+1）；IO 密集型用 `N × (1 + W/C)` 起步；更通用的估算是 Little 定律：**并发数 = 吞吐 × 延迟**。所有公式都只是起点，最终靠压测和线上指标收敛。

| 场景 | 公式 | 说明 |
| --- | --- | --- |
| CPU 密集 | `N + 1` | N 为可用核数；+1 掩盖偶发页缺失/中断 |
| IO 密集 | `N × (1 + W/C)` | W 为等待时间，C 为计算时间；等待占比越高，线程越多 |
| 通用并发 | `L = λ × W` | L 在途请求数，λ QPS，W 平均延迟 |
| 连接池 | `QPS × P99 延迟` | 按长尾而不是均值估算，留余量 |

算例：服务 5000 QPS、平均延迟 20ms、P99 100ms。按均值 `L = 5000 × 0.02 = 100`，按 P99 是 500；线程/连接池至少要能容纳 500 级别的在途请求，否则长尾会排队放大。

**边界**：公式假设任务独立、无锁竞争、下游无限；真实系统受 DB 连接池、下游限流、内存、GC 限制。线程数超过核数只对「会阻塞」的任务有意义；纯 CPU 任务超配只会增加切换。虚拟线程适合海量阻塞，但下游连接池仍是硬约束。

### 8.2 上下文切换多少算异常
**结论**：没有绝对阈值。判断方法是「和基线比 + 看结构」：非自愿切换占比高、运行队列长度持续大于核数，说明 CPU 争抢；自愿切换高但 CPU 低，说明在等 IO/锁。

| 信号 | 可能原因 | 下一步 |
| --- | --- | --- |
| `cs` 比基线高一个数量级 | 线程/连接数暴涨、锁竞争、短睡眠轮询 | `pidstat -w -t` 找线程 |
| 非自愿切换占比 > 50% | CPU 不足/限额 | 看 `cpu.stat`、`vmstat r`、cgroup 配额 |
| 自愿切换高 + `us` 低 | IO/锁/下游等待 | `perf sched latency`、off-CPU 分析 |
| 单核 `cs` 几万/秒且吞吐下降 | 过度并发/惊群 | 降并发、批处理、避免 thundering herd |

**成本量级**：一次切换线程约 1~3µs、进程约 2~10µs（lmbench 量级，随 CPU/KPTI/内核配置变化）；如果每秒切换 10 万次，光切换就吃掉 0.1~1 核。缓存/TLB 污染可能让实际损失更大。

### 8.3 容器里看到的 CPU 与宿主差异
**结论**：容器默认共享宿主内核和 CPU 视图，`top`/`nproc` 可能显示宿主全部 CPU；真正限制容器的是 cgroup 的 `cpu.max`（配额）和 `cpuset.cpus`（亲和）。平均使用率低于配额也可能被 throttle。

| 现象 | 原因 | 应对 |
| --- | --- | --- |
| `top`/`nproc` 显示宿主 64 核，但只能跑 2 核的量 | 未做 cgroup 感知 | 看 `cpu.max`、`cpu.stat`；JVM 用 `ActiveProcessorCount` 或容器感知 |
| CPU 使用率 50% 但 P99 毛刺 | 周期内突发被 throttle | 看 `nr_throttled`/`throttled_usec`，调大 quota 或削峰 |
| 绑核后仍慢 | cpuset 与宿主 NUMA 不匹配 | 同时绑内存节点，检查 `numactl -H` |

**实践**：Java 容器里用 `-XX:ActiveProcessorCount` 或依赖 JVM 的 cgroup 感知；Go 1.25 起默认按 cgroup CPU 限额设置 `GOMAXPROCS`，更早版本需 `automaxprocs`；Node/Python 的线程池/进程池也要按 quota 配置。

### 8.4 实时性要求下该不该用 RT
**结论**：只有满足「最坏执行时间有界 + 任务可隔离 + 能接受资源预留」三个条件，才考虑 RT；否则优先用 nice/latency slice、SCHED_DEADLINE 或用户态实时框架。

| 场景 | 建议 |
| --- | --- |
| 工业控制、音视频、交易撮合 | RT/DEADLINE + 隔离核 + `cyclictest` 验证 |
| Web 请求、GC 型服务，或无法界定最坏执行时间 | 不要用 RT；用 nice、线程池、延迟预算、可观测性和削峰 |
| 周期性任务、截止时间明确 | `SCHED_DEADLINE` 比 FIFO 更合适 |

**风险**：RT 任务死循环会饿死系统（除非 throttling）；RT 任务持锁会放大优先级反转；RT 任务的页缺失、GC、动态分配都会破坏确定性。`PREEMPT_RT` 能降低内核延迟，但不能修复应用层的无界停顿。

---

## 9. 排查手册与案例

### 9.1 工具矩阵

| 问题 | 第一手命令 | 深入 |
| --- | --- | --- |
| 谁在跑/谁在等 | `ps -eo pid,ppid,stat,wchan:32,comm`、`top -H` | `/proc/<pid>/stack`、`perf top` |
| 运行队列/切换/调度统计 | `vmstat 1`（`r`/`b`/`cs`/`in`）、`head /proc/schedstat` | `perf sched latency`、`perf sched timehist` |
| 每线程切换 | `pidstat -w -t -p <pid> 1` | `/proc/<pid>/task/<tid>/sched` |
| 调度延迟 | `perf sched record` + `perf sched latency` | `perf sched timehist` |
| CPU 限额 | `cat /sys/fs/cgroup/.../cpu.max`、`cpu.stat` | `cpu.pressure`、`cpu.max.burst` |
| 内核调度事件 | `trace-cmd record -e sched_switch -e sched_wakeup` | ftrace `events/sched/*` |
| 阻塞原因 | `/proc/<pid>/wchan`、`/proc/<pid>/stack` | `echo w > /proc/sysrq-trigger`、`hung_task` 日志 |

### 9.2 案例一：大量 D 状态
**现象**：`ps` 里出现一批 `D` 状态进程，`kill -9` 无效，负载高但 CPU 不高。

**定位**：

```bash
ps -eo pid,ppid,stat,wchan:32,comm | awk '$3 ~ /D/'
cat /proc/<pid>/stack 2>/dev/null | head -5
dmesg | grep -i 'hung_task\|blocked for more than'
```

**机制**：`D` 是不可中断睡眠，通常卡在块设备 IO、NFS/网络文件系统、驱动或内核锁上；`TASK_UNINTERRUPTIBLE` 不响应信号，所以 `kill -9` 只能等 IO 完成或超时。`hung_task` 在 120s（`/proc/sys/kernel/hung_task_timeout_secs`）后打印内核栈。

**处置**：找底层 IO/存储/网络问题，而不是杀进程；必要时重启存储客户端、摘除故障盘、调整挂载参数（`soft`、`timeo`）；应用层加超时和熔断，避免无限等待。

### 9.3 案例二：`cs` 飙高、吞吐下降
**现象**：`vmstat 1` 的 `cs` 从 2 万涨到 20 万，`us` 不高，QPS 下降。

**定位**：

```bash
pidstat -w -t 1 5 | sort -k4 -nr | head
perf sched latency --sort max
```

**常见根因**：

- 锁竞争：大量线程在 futex 上睡眠/唤醒（`perf lock`、`offcputime` 可见）；
- 短轮询/超时：应用用 `sleep(1ms)` 轮询，线程数一多就切换爆炸；
- 惊群：`accept`/`epoll` 多线程同时被唤醒；
- 线程数远超核数：每个请求一个线程，CPU 限额又低。

**处置**：降并发、批处理、改用事件驱动、减少锁粒度、用 `epoll` 边缘触发 + 单线程 accept、给轮询加退避。验证：`cs` 回落、P99 下降、`nr_throttled` 不增长。

### 9.4 案例三：CPU throttling 导致 P99 毛刺
**现象**：容器平均 CPU 50%，但 P99 周期性抖动；宿主 `top` 看容器不忙。

**定位**：

```bash
cat /sys/fs/cgroup/<path>/cpu.max
cat /sys/fs/cgroup/<path>/cpu.stat   # nr_throttled 持续增长、throttled_usec 与毛刺对齐
```

**机制**：`cpu.max` 按 100ms 周期结算；某个周期内突发用完 quota，剩余时间整个 cgroup 被 throttle，线程全部停住，直到下个周期。平均 50% 完全可能伴随严重 throttle。

**处置**：提高 quota、降低突发（批处理/限流/预热）、调整周期（`cpu.max` 的 period 可调），或把延迟敏感服务放到独立 cgroup；用 `cpu.max.burst` 吸收短时突发，但不要用它掩盖持续超配。

### 9.5 ftrace 最小示例

```bash
cd /sys/kernel/tracing
echo 0 > tracing_on; echo > trace
echo 1 > events/sched/sched_switch/enable
echo 1 > events/sched/sched_wakeup/enable
echo 1 > tracing_on; sleep 1; echo 0 > tracing_on
grep -E 'sched_switch|sched_wakeup' trace | head
```

输出里可以看 `prev_comm/prev_pid/prev_state ==> next_comm/next_pid`，以及唤醒的 `target_cpu`；配合 `perf sched` 可以把「谁等多久、被谁唤醒、在哪个 CPU」串起来。

---

## 10. 高频追问集
**Q1：进程和线程的本质区别是什么？Linux 为什么说「没有线程」？**
期望答案：进程是资源分配单位（独立 mm/files/信号/命名空间），线程是调度单位（共享 mm/files，独享栈/寄存器/TLS）。Linux 内核统一用 `task_struct` 表示可调度实体，线程只是 `clone()` 时带 `CLONE_VM|CLONE_FILES|CLONE_SIGHAND|CLONE_THREAD` 的 task；「进程」是共享同一 `tgid` 的线程组加上共享资源。区别不在内核数据结构，而在共享标志。

**Q2：fork 为什么快？COW 到底复制了什么？**
期望答案：fork 只复制页表，不复制物理页；父子 PTE 都设为只读、页引用计数 +1，写入时触发写保护缺页，内核才复制该页。成本与虚拟内存/页表规模成正比，与 RSS 不完全成正比。`vfork` 连页表都不复制，直接共享 mm，父进程阻塞到子进程 exec/exit。

**Q3：fork 之后子进程能调用 printf 吗？多线程程序 fork 有什么坑？**
期望答案：单线程程序可以，但 fork 后子进程只应调 async-signal-safe 函数直到 exec。多线程程序 fork 只复制调用线程，其他线程持有的锁在子进程里可能永远不释放（`malloc` 锁、stdio 锁都可能），所以子进程里 `printf`/`malloc` 可能死锁；正确做法是 fork 后立刻 `execve`，或用 `posix_spawn`。

**Q4：僵尸进程和孤儿进程的区别？怎么回收？**
期望答案：僵尸是已退出但父进程未 `wait` 的进程，保留 `task_struct`/PID/退出状态；孤儿是父进程先退出、自己还活着的进程，被重挂到 subreaper 或 PID 1。僵尸只能由父进程 `wait`（或父进程退出后由 init/subreaper 回收）；孤儿由新父进程负责。容器里 PID 1 不回收就会堆僵尸，需要 tini/dumb-init 或程序自己循环 `waitpid`。

**Q5：`SIGCHLD` 设成 `SIG_IGN` 和默认行为有什么不同？**
期望答案：默认 `SIGCHLD` 动作是忽略，但仍会产生僵尸；显式 `SIG_IGN` 或 `SA_NOCLDWAIT` 会让内核在子进程退出时直接 auto-reap，不产生僵尸。回收时即使使用处理函数，也要循环 `waitpid(-1, ..., WNOHANG)`，因为标准信号会合并。

**Q6：`TASK_INTERRUPTIBLE` 和 `TASK_UNINTERRUPTIBLE` 的区别？为什么 D 状态杀不掉？**
期望答案：前者可被信号唤醒，后者只能被 `wake_up` 唤醒。D 状态用于保护不可中断的内核路径（块 IO、驱动、文件系统），不响应 `SIGKILL`，所以 `kill -9` 无效；只能等 IO 完成/超时，或修复底层存储/网络。`TASK_KILLABLE` 是折中：不可被普通信号打断，但致命信号可以唤醒。

**Q7：CFS 的 vruntime 是什么？为什么需要 min_vruntime？**
期望答案：`vruntime` 是按权重缩放后的虚拟运行时间，`vruntime += delta * 1024 / weight`；权重越大推进越慢，越容易被选中。`min_vruntime` 是运行队列的虚拟时间基线，单调递增，用来钳制新唤醒/迁移 task 的 `vruntime`，防止长期睡眠的 task 积累过多信用、也防止刚创建的 task 获得不公平优势。

**Q8：EEVDF 的 lag、eligible、virtual deadline 分别是什么？**
期望答案：`lag = 应得 - 实得`（代码里 `vlag = V - vruntime`）；`lag >= 0` 表示合格（eligible），欠它 CPU；`VD = 合格时间 + slice/权重`，代码里 `deadline = vruntime + calc_delta_fair(slice, se)`。调度器只在合格 task 中选 VD 最早的；短 slice 会让 VD 更早，从而优先运行，但同样 nice 的 task 长期带宽仍然相等。

**Q9：EEVDF 为什么替换 CFS？公平性变好了吗？**
期望答案：CFS 没有延迟表达（nice 只买带宽），且靠唤醒抢占、睡眠补偿等启发式维持公平，行为难预测。EEVDF 用 lag 定义公平、用 slice 定义延迟，两者解耦；负 lag 的 task 在有合格 task 时不会运行，公平性更严格。但它仍是 work-conserving 的非实时调度器，不提供截止时间保证，lag 衰减参数仍需调优。

**Q10：nice 值怎么影响 CPU 份额？nice 0 和 nice 1 差多少？**
期望答案：fair 类按权重比例分配，nice 0 权重 1024，nice 1 权重 820，约 55.5% : 44.5%（1024:820 ≈ 1.25:1）。每差一级约 1.25 倍；nice -20 权重 88761，nice 19 权重 15。nice 只影响 fair 类，对 RT/DL 无效。

**Q11：SCHED_FIFO 有什么风险？RT throttling 是什么？**
期望答案：FIFO 同优先级一直跑到阻塞/让出，死循环会占满 CPU；高优先级 RT 任务可能饿死普通任务。RT throttling 默认每 1s 周期只允许 RT 跑 950ms（`sched_rt_runtime_us=950000`），剩 50ms 给普通任务；关掉它会让失控 RT 锁死系统。RT 适合有界最坏执行时间的控制路径，不是「更快」。

**Q12：优先级反转是什么？Linux 怎么解决？**
期望答案：高优先级 H 等低优先级 L 持有的锁，L 又被中优先级 M 抢占，导致 H 的等待由 M 决定。解法是优先级继承（L 临时继承 H 的优先级）或优先级天花板。Linux 内核用 `rt_mutex`，用户态用 PI futex（`PTHREAD_PRIO_INHERIT`），通过 `pi_waiters`/`pi_blocked_on`/`rt_mutex_adjust_prio_chain` 沿等待链传播；普通 mutex/synchronized 没有 PI。

**Q13：pipe、共享内存、socket 各适合什么？拷贝几次？**
期望答案：pipe 2 次拷贝、字节流、适合父子进程流式传输；共享内存 0 次拷贝、无同步、适合大块数据，需自己加信号量/锁；socket 2 次左右、双向、可跨机、可传 fd，适合通用 IPC/RPC；eventfd 只传计数器、适合通知；signalfd 把信号接入 epoll。

**Q14：容器里 CPU 使用率不高但服务变慢，可能是什么？**
期望答案：先看 `cpu.stat` 的 `nr_throttled`/`throttled_usec` 和 `cpu.max`。cgroup 按 100ms 周期结算，平均 50% 也可能在某周期用完 quota 被 throttle，造成 P99 毛刺；`top` 还可能显示宿主 CPU 而非容器配额。其次看 cpuset 绑核、NUMA、邻居干扰（steal）。

---

## 11. 参考资料
**内核文档**

- EEVDF Scheduler：<https://docs.kernel.org/scheduler/sched-eevdf.html>
- CFS Scheduler：<https://docs.kernel.org/scheduler/sched-design-CFS.html>
- sched_ext：<https://docs.kernel.org/scheduler/sched-ext.html>
- Scheduler Statistics（`/proc/schedstat`）：<https://docs.kernel.org/scheduler/sched-stats.html>
- cgroup v2 CPU：<https://docs.kernel.org/admin-guide/cgroup-v2.html>

**LWN 与设计文章**

- Jonathan Corbet, *An EEVDF CPU scheduler for Linux*, LWN 2023：<https://lwn.net/Articles/925371/>
- *EEVDF and its problems*（后续讨论）：<https://lwn.net/Articles/969062/>
- Peter Zijlstra 的 EEVDF 提案与 LKML 讨论（见 EEVDF 文档 REFERENCES）

**man7**（入口：<https://man7.org/linux/man-pages/>）

- 进程：`clone(2)`、`fork(2)`、`vfork(2)`、`execve(2)`、`wait(2)`、`exit(2)`、`prctl(2)`（`PR_SET_CHILD_SUBREAPER`）
- 信号与 IPC：`signal(7)`、`signalfd(2)`、`sigaction(2)`、`pipe(2)`、`eventfd(2)`、`shm_open(3)`、`socketpair(2)`
- 调度与配额：`sched(7)`、`sched_setattr(2)`、`sched_setaffinity(2)`、`nice(2)`、`cgroups(7)`

**源码锚点（Linux v6.12）**

- `kernel/fork.c#copy_process`、`#copy_mm`、`#dup_task_struct`、`#kernel_clone`、`#SYSCALL_DEFINE0(fork)`、`#wait_for_vfork_done`
- `kernel/exit.c#do_exit`、`#exit_notify`、`#forget_original_parent`、`#find_new_reaper`、`#release_task`
- `kernel/sched/core.c#__schedule`、`#context_switch`、`#finish_task_switch`、`#sched_init`
- `kernel/sched/fair.c#pick_eevdf`、`#entity_eligible`、`#entity_lag`、`#place_entity`、`#update_deadline`、`#update_curr`、`#check_preempt_wakeup_fair`、`#set_next_entity`
- `kernel/sched/syscalls.c#__setscheduler_params`（custom slice 钳制）
- `kernel/locking/rtmutex.c#rt_mutex_adjust_prio_chain`
- `include/linux/sched.h`（`struct task_struct`、`struct sched_entity`、状态位）
- `include/linux/sched/prio.h`（nice/prio 常量）
- `Documentation/scheduler/sched-eevdf.rst`、`Documentation/scheduler/sched-ext.rst`

在线源码浏览：<https://elixir.bootlin.com/linux/v6.12/source/kernel/fork.c>

**兄弟专题**

- 计算机基础：[存储层次与 CPU 缓存](../computer-fundamentals/storage-hierarchy-and-cache.md)、[CPU 架构与内存一致性](../computer-fundamentals/cpu-architecture-and-memory-consistency.md)、[编译、链接与装载](../computer-fundamentals/compile-link-load-and-runtime.md)、[总线、IO 与性能度量](../computer-fundamentals/bus-io-and-performance-metrics.md)
- Java 并发：[线程基础与生命周期](../backend/java/concurrency/thread-basics-and-lifecycle.md)、[线程池原理与工程实践](../backend/java/concurrency/thread-pool.md)、[虚拟线程与结构化并发](../backend/java/concurrency/virtual-threads.md)

---

## 附：一页速记
**概念**

1. 程序是文件，进程是资源容器，线程是调度流；Linux 统一用 `task_struct`，线程 = 带 `CLONE_THREAD` 等标志的 task。
2. 1:1（NPTL）、N:1（green threads）、M:N（goroutine、虚拟线程）；M:N 省的是等待，不是计算。
3. `thread_info` 在 x86_64 内嵌于 `task_struct` 首部；内核栈默认 16KB，`VMAP_STACK` 带 guard page。

**创建与终止**

4. `fork` 复制页表 + COW；`vfork` 共享 mm 且父进程阻塞；`clone` 用标志决定共享哪些资源。
5. `copy_process`：dup task/stack → creds → sched_fork → files/fs/sighand/signal/mm/ns/io → copy_thread → alloc_pid → wake_up_new_task。
6. `execve` 替换地址空间和信号处理，保留 PID、fd、凭证、cwd、nice。
7. 退出走 `do_exit` → `EXIT_ZOMBIE`；父进程 `wait` 才 `release_task`；孤儿重挂 subreaper → PID 1。
8. 僵尸杀不掉，只能 `wait`；显式 `SIG_IGN`/`SA_NOCLDWAIT` 可 auto-reap；容器 PID 1 必须回收。

**状态与切换**

9. `TASK_RUNNING=0`；`INTERRUPTIBLE` 可被信号唤醒，`UNINTERRUPTIBLE` 只能 `wake_up`，`KILLABLE` 可被致命信号唤醒。
10. 切换三段：`switch_mm_irqs_off`（换页表/TLB）→ `switch_to`（寄存器/栈）→ `finish_task_switch`（清理）。
11. 自愿切换 = 主动睡眠；非自愿 = 被抢占。`/proc/<pid>/status` 的 `voluntary/nonvoluntary_ctxt_switches` 可直接看。
12. 一次切换线程约 1~3µs、进程约 2~10µs（lmbench 量级），另有缓存/TLB 污染；进程切换更贵，主要贵在页表与 TLB。

**调度**

13. O(1) 用 140 级优先级数组；CFS 用 `vruntime` + 红黑树 + `min_vruntime`；EEVDF 用 lag + 虚拟截止时间，`lag = 应得 - 实得`，`lag >= 0` 才合格，合格者中选 VD 最早，`deadline = vruntime + calc_delta_fair(slice, se)`。
14. 6.12 的 fair 类只有 `base_slice`（默认 750µs，按 CPU 数放大），`sched_setattr` 可自定义 100µs~100ms 的 slice；调度类顺序 stop > deadline > rt > fair > ext > idle；nice -20~19 → prio 100~139。
15. nice 0 权重 1024，nice 1 权重 820；nice 只影响 fair 类。
16. FIFO/RR 有饿死风险，默认 RT throttling 95%；DEADLINE 用 EDF+CBS，需准入；sched_ext 用 BPF 写调度器，6.12 起可用。
17. cgroup `cpu.max` 是配额 + throttling，平均不超也可能被限流；`cpu.weight` 是相对份额。

**IPC**

18. pipe 2 次拷贝；共享内存 0 次但无同步；socket 2 次左右、可跨机/传 fd；eventfd 只做通知；signalfd 把信号接入 epoll。
19. 标准信号会合并、实时信号排队；处理函数只能调 async-signal-safe 函数；`SA_RESTART` 决定 syscall 是否重启。

**工程**

20. 线程数：CPU 密集 N+1，IO 密集 `N×(1+W/C)`，通用 `L=λW`；按 P99 留余量。切换异常看结构和基线：非自愿高 + 队列长 = CPU 争抢；自愿高 + CPU 低 = 等 IO/锁。容器看 `cpu.stat` 的 `nr_throttled`/`throttled_usec`，不要只看 `top`；RT 只在最坏执行时间有界、可隔离时用，否则用 nice/DEADLINE/削峰。

**一句话**

> 进程与线程的差别是「共享哪些资源」，调度的差别是「欠谁的、先还谁、还多久」——从 `task_struct` 的共享标志到 EEVDF 的 lag 与虚拟截止时间，内核一直在用最小的状态回答这三个问题。

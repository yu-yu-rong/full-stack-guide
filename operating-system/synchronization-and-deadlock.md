# 同步原语与死锁：从 futex 到 lockdep

> 一句话概括：用户态一次 `pthread_mutex_lock`，快路径只是用户空间里一次 CAS，慢路径才掉进内核的 futex 哈希桶睡眠；内核里的 spinlock、mutex、rwsem、RCU 则是四种不同的「等不到时怎么办」。
> 本文沿「硬件原语 → 用户态原语 → 内核原语 → 经典问题 → 死锁与活性故障 → 排查」这条链路，把同步的机制、代价和边界一次讲透。

预计阅读时间：大约 75 分钟

所属主题：[操作系统常见面试题总结](summary.md)

**版本基线**：Linux **6.12**（LTS，6.x 内的行为差异随文注明）、glibc **2.39+**、**POSIX.1-2024**（Issue 8）、**C11/C++20** 内存模型。源码锚点统一写成 `路径#符号`，不写行号；futex 语义对照 man7 的 `futex(2)` / `FUTEX_WAIT(2const)` 与 `pthread_mutex(7)`。

内存序的硬件基础（MESI、TSO、屏障指令、C11 `memory_order` 到汇编的映射）见 [CPU 架构与内存一致性](../computer-fundamentals/cpu-architecture-and-memory-consistency.md)，本文只在「同步原语为什么长这样」处引用结论，不复述。

---

## 0. 阅读路线

| 读者 | 建议阅读 | 关注点 |
| --- | --- | --- |
| 初级（1 年内） | 1、3.1~3.3、4.1~4.3、5.1、6.1、速记 | 竞态与临界区、mutex 四种类型、futex 快慢路径、条件变量为什么用 while、死锁四条件 |
| 中级（1~3 年） | 2、3、4、5、6，重点 3.4、4.6、4.7、6.4 | 自旋锁家族、futex 内核语义、读写锁与 RCU、银行家算法 |
| 高级（3 年+） | 2.5~2.7、3.5~3.7、7、8、9.3 | qspinlock、PI futex 与 robust mutex、优先级反转、无锁边界、lockdep 报告 |
| 资深 / 排障与选型 | 3.7、6.7、8、9、10 | 内核原语选型、成本账、CPU 高/D 状态案例、本地锁与分布式锁边界 |

目录：

1. 并发的地基：竞态、临界区与三要素
2. 硬件原语与自旋锁
3. 互斥锁：pthread_mutex 与 futex
4. 信号量、条件变量、管程与 RCU
5. 经典同步问题：正确解与错误解
6. 死锁：条件、资源图与四种策略
7. 活锁、饥饿、优先级反转与锁护航
8. 成本账：用户态、内核态与无锁的边界
9. 排查：jstack、lockdep 与 perf lock
10. 工程判断：什么时候不该用锁
11. 高频追问集
12. 参考资料

---

## 1. 并发的地基：竞态、临界区与三要素

### 1.1 竞态与临界区

**结论**：竞态（race condition）是「结果依赖多个执行流的相对时序」；临界区（critical section）是「访问共享可变状态、必须以互斥方式执行的那段代码」。同步原语的目的，是让临界区同时满足三条性质：

| 性质 | 含义 | 违反后的表现 |
| --- | --- | --- |
| 互斥（mutual exclusion） | 同一时刻至多一个执行流在临界区内 | 计数丢失、链表断裂、状态机错乱 |
| 前进（progress） | 没有线程在临界区内时，想进入的线程必须能进入 | 空转、退化成串行 |
| 有界等待（bounded waiting） | 一个线程的等待次数有上界 | 饥饿：某个线程永远轮不上 |

**机制**：`count++` 在机器层面是 `load → add → store` 三步，两个线程交错就丢更新；即使编译成单条 `inc`，多核也要先拿到缓存行独占权（RFO）。临界区保护的不是地址，而是**不变量**——例如环形缓冲区里 `count == (tail - head + CAP) % CAP`。

**边界**：不可变数据、线程私有数据、只读数据、消息传递转移所有权的数据，都不需要互斥；给只读数据加锁是纯浪费。反过来，把逻辑相关的两个字段分开加锁，可能各自原子、合起来不变量仍被破坏。评审先问：这把锁保护哪个不变量？所有修改路径都拿锁了吗？

### 1.2 原子性、可见性、有序性

| 要素 | 解决的问题 | 硬件来源 | 失效后果 | 原语手段 |
| --- | --- | --- | --- | --- |
| 原子性 | 复合操作不可被打断 | RMW 指令、缓存行独占 | 丢更新、半初始化对象被看到 | CAS、LL/SC、锁 |
| 可见性 | 一个核的写何时对另一个核可见 | 缓存一致性 + store buffer | 读到旧值、标志先于数据可见 | acquire/release、屏障 |
| 有序性 | 编译器与 CPU 能否重排访存 | 内存模型（TSO/弱序） | 初始化代码沉到发布之后 | 编译器屏障 + 硬件屏障 |

三者是同一件事的三个侧面。锁一次性给全：`lock` 是 acquire（挡住后面的读写上浮），`unlock` 是 release（挡住前面的读写下沉），临界区内的普通读写因此获得原子性、可见性与有序性。

**边界**：C/C++ 的 `volatile` 只阻止编译器优化掉访问，**不提供原子性，也不产生硬件屏障**；Java 的 `volatile` 是 JMM 的另一套更强语义，两者不能类比。弱序平台的经典错误清单见 [CPU 架构与内存一致性](../computer-fundamentals/cpu-architecture-and-memory-consistency.md) 6.9。

### 1.3 数据竞争的定义（C11）

C11 §5.1.2.4p25 的定义值得逐字读：

> The execution of a program contains a data race if it contains two conflicting actions in different threads, at least one of which is not atomic, and neither happens before the other. Any such data race results in undefined behavior.

拆成可检查的条件：两个访存动作针对**同一内存位置**、位于**不同线程**、至少一个是写（conflicting）、彼此**没有 happens-before**、且**至少一个非原子**。五条同时成立才是 C11 数据竞争，结果是未定义行为。

**边界**：data race ≠ race condition。前者是语言层面的 UB，ThreadSanitizer、KCSAN 能检测；后者是逻辑层面的时序依赖，工具只能覆盖一部分。「没有数据竞争」也不等于「逻辑正确」——一串原子操作仍可能违反高层不变式（先扣库存再扣余额，中间被观察到）。

### 1.4 同步原语的谱系

| 原语 | 等不到时做什么 | 是否睡眠 | 所有权 | 典型实现 | 适用 |
| --- | --- | --- | --- | --- | --- |
| 原子操作 | 不等待，重试或放弃 | 否 | 无 | CAS / LL-SC | 单变量计数、标志、无锁结构 |
| 自旋锁 | 原地忙等 | 否 | 无 | TAS / TTAS / 票号 / MCS / qspinlock | 极短临界区、中断上下文 |
| 互斥锁 | 先自旋再睡眠 | 是 | 有 | futex、内核 mutex | 一般临界区 |
| 信号量 | 计数为负则睡眠 | 是 | 无（任何线程可 post） | futex / 内核 semaphore | 资源池、事件计数 |
| 条件变量 | 释放锁后睡眠，醒来重查谓词 | 是 | 配合 mutex | futex | 等待条件成立 |
| 读写锁 | 读共享、写独占 | 是 | 写者有 | rwlock / rwsem | 读多写少、临界区不短 |
| RCU | 读者从不等 | 读侧不阻塞 | 无 | 宽限期 + 指针替换 | 读极多写极少 |

一句话：**原语的差别，本质是「等不到时做什么」**——自旋、睡眠、还是根本不等。

---

## 2. 硬件原语与自旋锁

### 2.1 四个原子原语

| 原语 | 语义 | x86-64 | AArch64 | ABA | 伪失败 | 典型用途 |
| --- | --- | --- | --- | --- | --- | --- |
| TAS | 写 1 并返回旧值 | `lock bts` / `xchg` | `LDXR/STXR`、`SWPAL` | 不涉及 | 有（LL/SC） | 最简单的自旋锁 |
| CAS | 等于期望则换新值，返回旧值 | `lock cmpxchg` | `CASAL`、`LDAXR/STLXR` | **存在** | 有（LL/SC） | 无锁栈、引用计数、锁字 |
| fetch-add | 加一并返回旧值 | `lock xadd` | `LDADDAL` | 不涉及 | 有（LL/SC） | 票号、计数器、序列号 |
| LL/SC | 加载并监视，条件存储 | 用 `lock cmpxchg` 模拟 | `LDXR` + `STXR` | **免疫** | **常见，必须重试** | 无锁结构、原子读改写 |

**机制**：x86 的 `LOCK` 前缀让读-改-写独占缓存行（或锁总线），同时充当全屏障；ARM 的 LL/SC 用独占监视器，`LDXR` 建立监视，`STXR` 仅当监视未被破坏才成功。ARMv8.1 的 LSE 又补了单指令 `CAS`/`SWP`/`LDADD`，避免 LL/SC 循环。屏障层面，x86 用 `mfence`/`LOCK` 前缀，ARM 用 `DMB ISH`，编译器层面用 `barrier()`；四种重排与 C11 映射见链接文档。

**代价**：未竞争的 `lock cmpxchg` 约 20 cycle；竞争时缓存行在核间迁移，延迟涨到数百 ns。x86 的 CAS 有 ABA 问题，LL/SC 因为监视「这次访问有没有被打断」而天然免疫——这是无锁栈在 ARM 上更容易写对的原因。

### 2.2 用原子原语表达锁：acquire/release

```c
/* spinlock.c — 最小自旋锁，C11；gcc -O2 -pthread spinlock.c */
#include <stdatomic.h>
#include <stdbool.h>

typedef struct { atomic_bool locked; } spinlock_t;

static inline void spin_lock(spinlock_t *l)
{
    while (atomic_exchange_explicit(&l->locked, true, memory_order_acquire))
        __asm__ __volatile__("" ::: "memory");   /* 真实实现用 PAUSE / YIELD */
}

static inline void spin_unlock(spinlock_t *l)
{
    atomic_store_explicit(&l->locked, false, memory_order_release);
}
```

`acquire` 保证临界区读写不上浮到加锁之前，`release` 保证它们不下沉到解锁之后；配对成功时，前一个持有者与后一个持有者的临界区之间建立 happens-before。把 `acquire/release` 换成 `relaxed`，在 x86 上「大概率还能跑」，在 ARM 上就会随机读到旧值。

### 2.3 从 TAS 到 TTAS

**结论**：纯 TAS 自旋每次失败都执行一次写（`xchg`），所有等待者反复写同一条缓存行，形成写风暴；TTAS 先做普通读，只有看到锁空闲才尝试 TAS，把写流量压缩到锁释放时的那一次。

```text
while (load(lock) == LOCKED) cpu_relax();   /* 只读自旋，共享缓存行 */
while (TAS(lock) == LOCKED)   cpu_relax();  /* 抢的那一下才写 */
```

**边界**：TTAS 仍不公平，锁释放瞬间所有等待者同时 TAS，只有一个成功；「读-然后-写」之间也有窗口。它的价值是用极低成本消掉大部分无效写，是所有工程自旋锁的第一层优化。

### 2.4 票号锁（ticket lock）

```text
lock:   my = fetch_add(&next_ticket, 1);
        while (load(&now_serving) != my) cpu_relax();
unlock: fetch_add(&now_serving, 1);
```

**优点**：严格 FIFO，天然无饥饿；一个 fetch-add 加一个读，代码极短。**缺点**：所有等待者自旋读**同一个** `now_serving`，释放时这一行要广播给 N 个核，缓存行流量 O(N)；核多、跨 NUMA 时延迟急剧上升。Linux x86 在 2.6~4.1 用票号自旋锁，4.2 起换 qspinlock，票号实现随后从通用代码移除（4.x 后期）。

### 2.5 MCS 队列锁

**结论**：MCS（Mellor-Crummey & Scott, 1991）让每个等待者在**自己的节点**上自旋，前驱释放时直接写后继的节点；每条缓存行只被两个核访问，流量 O(1)，且天然 FIFO。

```c
/* 结构示意，省略内存序细节 */
void mcs_lock(mcs_lock *l, mcs_node *me) {
    me->next = NULL; me->locked = true;
    mcs_node *prev = xchg(&l->tail, me);
    if (prev) { prev->next = me;
                while (load(&me->locked)) cpu_relax(); }
}
void mcs_unlock(mcs_lock *l, mcs_node *me) {
    if (!me->next && cas(&l->tail, me, NULL)) return;
    while (!load(&me->next)) ;          /* 等后继挂上 */
    store(&me->next->locked, false);
}
```

**代价**：每个等待线程要自带节点（空间），锁对象里要有 `tail` 指针，解锁路径要处理「释放时后继还没挂上」的窗口。所以内核没有直接把 MCS 当 `spinlock_t` 用，而是把它的思想压缩进 qspinlock。

### 2.6 qspinlock：把 MCS 压进 32 位

**结论**：qspinlock 的目标是「对象仍只有 4 字节，但排队行为像 MCS」。32 位字编码 locked、pending、tail 三部分，tail 再拆成节点下标与 CPU 号：

```text
 31                18 17   16 15         8  7        0
┌────────────────────┬───────┬─────────────┬───────────┐
│    tail: cpu+1     │  idx  │   pending   │  locked   │
│     bits 31:18     │ 17:16 │  bits 15:8  │ bits 7:0  │
└────────────────────┴───────┴─────────────┴───────────┘
```

| 路径 | 触发条件 | 动作 | 成本 |
| --- | --- | --- | --- |
| 快路径 | 无人持有 | 一次 CAS 0→locked | 一条原子指令 |
| pending 路径 | 有人持有、无排队 | 置 pending 位，自旋等 locked 清零，成为唯一「待交接者」 | 少量自旋，避免多人抢 |
| 慢路径 | 已有排队 | 把 per-CPU MCS 节点挂到 tail，在本地节点自旋 | 一次慢路径 + 本地自旋 |

每个 CPU 预分配若干 MCS 节点（默认 4 个，供中断/软中断/任务等上下文嵌套），tail 编码「CPU 号 + 节点下标」：低 2 bit 是节点下标，高位存 `cpu + 1`，因此 tail 为 0 表示队列为空；pending 占 bits 15:8，实际只用 bit 8（`CONFIG_NR_CPUS ≥ 16K` 时 pending 收窄为 1 bit，tail 相应前移）。解锁时清 locked；有 pending 者直接移交；否则按 tail 找队首，写它的节点。绝大多数自旋发生在**本地节点的缓存行**上，只有交接瞬间才迁移一次缓存行。

**边界**：慢路径复杂，正确性依赖 per-CPU 节点与内存序；虚拟化下若持有锁的 vCPU 被宿主机调度走，整队会空转，所以有 PV qspinlock 在 vCPU 被抢占时让出。锚点：`include/asm-generic/qspinlock_types.h#qspinlock`、`kernel/locking/qspinlock.c#queued_spin_lock_slowpath`、`kernel/locking/mcs_spinlock.h#mcs_spin_lock`。

### 2.7 自旋的适用条件与代价

| 条件 | 原因 |
| --- | --- |
| 临界区极短（几十~几百 ns） | 自旋要低于「睡眠 + 唤醒」的两次上下文切换 |
| 不可睡眠的上下文（中断、软中断、原子上下文） | 调度器不允许睡眠，只能自旋 |
| 持有者确实在另一个 CPU 上运行 | 持有者被抢占时，自旋可能等一整个时间片 |
| 竞争度低、核数不爆炸 | 竞争越高，缓存行迁移越贵 |
| 单核系统 | 自旋锁退化为「关抢占」，否则永远等不到 |

**代价**：浪费的 CPU 时间 ≈ `等待时长 × 自旋线程数`。内核在 `spin_lock` 路径放 `might_sleep()`、持有自旋锁时禁止睡眠，就是为了避免「持有者睡眠、其他 CPU 烧着等一个不在运行的线程」。

---

## 3. 互斥锁：pthread_mutex 与 futex

### 3.1 pthread_mutex 的四种类型

| 类型 | 同线程重复加锁 | 非持有者解锁 | 解锁未锁的 mutex | 典型用途 |
| --- | --- | --- | --- | --- |
| `PTHREAD_MUTEX_NORMAL`（默认） | 死锁（UB） | UB | UB | 性能优先的普通临界区 |
| `PTHREAD_MUTEX_ERRORCHECK` | 返回 `EDEADLK` | 返回 `EPERM` | 返回错误 | 调试、发现误用 |
| `PTHREAD_MUTEX_RECURSIVE` | 成功，计数 +1 | 返回 `EPERM` | 返回错误 | 递归调用、回调重入 |
| `PTHREAD_MUTEX_ADAPTIVE_NP` | 同 NORMAL | 同 NORMAL | 同 NORMAL | 短临界区、高并发（glibc 扩展） |

POSIX.1-2024 只标准化前三种加 `PTHREAD_MUTEX_DEFAULT`；`ADAPTIVE_NP` 是 glibc 扩展，语义是「先在用户态自旋有限次（百次量级），再转入 futex 睡眠」。glibc 默认类型是 NORMAL。ERRORCHECK/RECURSIVE 每次加解锁多记 owner、多做比较，通常比 NORMAL 慢约一倍——它们是调试工具，不是生产配置。

### 3.2 为什么需要 futex：把慢路径赶出内核

**结论**：绝大多数加锁是**无竞争**的。如果每次 `lock/unlock` 都做系统调用，成本会从 ~20 ns 涨到 ~1 µs。futex（Fast Userspace muTEX，Linux 2.6）的核心思想是：**锁状态放在用户态一个 32 位字里，无竞争时完全不进内核；只有需要睡眠或唤醒时才调用 `futex()`**。

三个角色：**futex word**（用户态 4 字节，必须用原子指令访问，内核只按 32 位值比较）、**哈希桶**（内核全局表，每桶一条 `futex_q` 链和一个自旋锁，只在有等待者时有意义）、**`futex_q`**（等待节点，通常在等待线程栈上，进程私有）。

**边界**：futex 不是「锁」，只是「比较 + 排队 + 睡眠/唤醒」的机制；值怎么编码、何时唤醒、唤醒后做什么，全由用户态库决定。所以 futex 用错的方式千奇百怪，内核无从校验。

### 3.3 锁字编码与快慢路径

glibc 的 mutex 用三态锁字：

| 值 | 含义 |
| --- | --- |
| 0 | 未锁 |
| 1 | 已锁，没有已知等待者 |
| 2 | 已锁，可能有等待者（glibc 用 2 作为 contended 标记，与 PI futex 的 `FUTEX_WAITERS` 位不是同一编码） |

```text
lock:
  if (CAS(lock, 0, 1)) return;              /* 快路径：一次 CAS */
  if (lock != 2) lock = 2;                  /* 标记「有人等」 */
  while (lock != 0) { futex_wait(lock, 2); lock = 2; }

unlock:
  if (exchange(lock, 0) == 2)               /* 只有曾标记过等待者才唤醒 */
      futex_wake(lock, 1);
```

关键点：**解锁不总是系统调用**。如果从没有人标记过 2，`exchange` 返回 1，直接回用户态；只有「曾经有人等」时才 `FUTEX_WAKE`。这是「无竞争零系统调用、有竞争才付内核成本」的实现细节（锚点：`nptl/pthread_mutex_lock.c#__pthread_mutex_lock`、`sysdeps/nptl/lowlevellock.h#__lll_lock_wait`）。

```mermaid
stateDiagram-v2
    [*] --> Unlocked
    Unlocked --> Held: CAS 0→1 成功（快路径）
    Unlocked --> Spinning: CAS 失败（已被占用）
    Spinning --> Held: 自旋期间锁释放，CAS 成功
    Spinning --> Marked: 超过自旋预算，锁字置 2
    Marked --> Sleeping: futex_wait(lock, 2) 入哈希桶并 schedule
    Sleeping --> Woken: FUTEX_WAKE
    Sleeping --> TimedOut: 超时 ETIMEDOUT
    Sleeping --> Interrupted: 信号 EINTR
    Woken --> Spinning: 返回用户态重试 CAS
    TimedOut --> Spinning
    Interrupted --> Spinning
    Held --> Unlocked: exchange(lock, 0)，旧值为 2 时 FUTEX_WAKE
```

```mermaid
flowchart TD
    A["pthread_mutex_lock"] --> B{"CAS(lock, 0→1) 成功?"}
    B -- 是 --> C["持有锁，全程用户态"]
    B -- 否 --> D["adaptive：有限次自旋重试"]
    D --> E{"仍失败?"}
    E -- 否 --> C
    E -- 是 --> F["锁字置 2（FUTEX_WAITERS）"]
    F --> G["futex_wait(lock, 2)"]
    G --> H["内核 futex_wait_setup<br/>futex_hash 定位桶 → 加桶锁<br/>复核 *uaddr == 2 → 入队 futex_q"]
    H --> I["futex_wait_queue<br/>TASK_INTERRUPTIBLE → 释放桶锁 → schedule"]
    I --> J["FUTEX_WAKE / 超时 / 信号"]
    J --> K["返回用户态，重新 CAS"]
    K --> B
    C --> L["unlock：exchange(lock, 0)"]
    L --> M{"旧值 == 2?"}
    M -- 是 --> N["futex_wake(lock, 1)"]
    M -- 否 --> O["直接返回，零系统调用"]
```

### 3.4 FUTEX_WAIT/WAKE 的内核语义

**结论**：`FUTEX_WAIT(uaddr, val)` 是「原子地比较并睡眠」：只有 `*uaddr == val` 时才入队睡眠，否则立刻返回 `EAGAIN`。这个比较的唯一目的，是**防止丢失唤醒**——如果用户在「检查条件」与「睡眠」之间锁被释放并唤醒，值已变，等待直接失败，用户态重试即可。

内核路径（Linux 6.12，`kernel/futex/waitwake.c`）：`futex_wait()` 设置超时定时器并进入重试循环；`futex_wait_setup()` 由 `get_futex_key()` 取 key、`futex_hash()` 定位哈希桶、拿桶锁、复核 `*uaddr`；`futex_wait_queue()` 把 `futex_q` 挂进桶链，`set_current_state(TASK_INTERRUPTIBLE | TASK_FREEZABLE)`，释放桶锁，`schedule()`。被 `futex_wake()` 摘链唤醒返回 0；超时 `ETIMEDOUT`；有信号 `ERESTARTSYS`（可重启系统调用，glibc 内部会重试）。

**边界/代价**：

- **等待可中断**：6.12 的 `futex_wait_queue()` 明确设置 `TASK_INTERRUPTIBLE | TASK_FREEZABLE`，信号会打断；glibc 对 `EINTR` 重试，应用层通常无感。
- **允许虚假唤醒**：man page 要求把返回 0 也视为「可能虚假」，必须用锁字重新判断——这是条件变量 `while` 的底层原因之一。
- **哈希冲突**：不同地址可能落到同一个桶，桶锁会把无关 futex 串在一起；桶数在启动时按 `roundup_pow_of_two(256 × 可能 CPU 数)` 确定（`CONFIG_BASE_SMALL` 下为 16），由 `alloc_large_system_hash("futex", …)` 分配，没有运行期调整开关。
- **超时语义**：`FUTEX_WAIT` 的超时是**相对时间**；绝对时间要用 `FUTEX_WAIT_BITSET`（man page 的 CAVEATS 专门写了这个坑）。`FUTEX_PRIVATE_FLAG` 则告诉内核「只在同进程线程间用」，省掉跨进程 key 计算。

**版本**：Linux 6.7 起新增 futex2 系统调用（`futex_wait`/`futex_wake`/`futex_requeue`），支持 8~64 位 futex 字与 64 位超时，主要给 Wine/Proton 这类变长 futex 场景用；老的 `FUTEX_WAIT` 语义不变。

### 3.5 PI futex 与优先级继承

**结论**：普通 futex 不解决优先级反转；PI futex 把持有者编码进 futex 字（TID），由内核 `rt_mutex` 维护等待者优先级链，持有者被低优先级任务持有时临时继承最高等待者的优先级。

| 值 | 含义 |
| --- | --- |
| 0 | 未持有 |
| `TID` | 持有者线程 ID |
| `TID` + `FUTEX_WAITERS` | 持有且有人等待 |
| `FUTEX_OWNER_DIED` + `TID` | 原持有者死亡，内核已移交 |

系统调用：`FUTEX_LOCK_PI`、`FUTEX_UNLOCK_PI`、`FUTEX_TRYLOCK_PI`，以及条件变量配合 PI 的组合 `FUTEX_WAIT_REQUEUE_PI` + `FUTEX_CMP_REQUEUE_PI`（唤醒数必须为 1，源 futex 与目标 PI futex 必须不同）。内核为每个 PI futex 关联 `rt_mutex`，`rt_mutex_adjust_prio_chain()` 沿「等待者 → 持有者 → 持有者又在等谁」传递优先级。用户态用 `pthread_mutexattr_setprotocol(&attr, PTHREAD_PRIO_INHERIT)` 启用。

**边界**：PI 每次 lock/unlock 都可能进内核，比普通 futex 重；它只解决「持有者被中优先级任务抢占」的有界反转，不解决「持有者睡眠在 IO 上」的无界反转——那需要优先级天花板或在设计上避免锁内慢操作。

### 3.6 健壮互斥量（robust mutex）

**结论**：持有线程崩溃时普通 mutex 永远锁死；robust mutex 让内核在线程退出时把锁移交给下一个等待者，并告知「前持有者已死」。

机制：`pthread_mutexattr_setrobust(&attr, PTHREAD_MUTEX_ROBUST)` 初始化，glibc 通过 `set_robust_list()` 把该线程持有的 robust futex 链注册给内核；线程退出时 `exit_robust_list()`（`kernel/futex/core.c`）遍历链表，置 `FUTEX_OWNER_DIED`，唤醒一个等待者；等待者的 `pthread_mutex_lock()` 返回 `EOWNERDEAD`，必须修复共享数据后调用 `pthread_mutex_consistent()`，否则后续加锁返回 `ENOTRECOVERABLE`。

**边界**：它只覆盖「线程死亡」，且 `EOWNERDEAD` 之后的一致性修复是业务责任——库不会替你把半更新的链表修好。robust mutex 比普通 mutex 慢，只在共享内存跨进程、进程可能崩溃的场景值得用。

### 3.7 内核里怎么选：spinlock / mutex / rwsem / RCU

| 原语 | 能否睡眠 | 适用场景 | 典型例子 | 主要代价 |
| --- | --- | --- | --- | --- |
| `spinlock_t` | 否 | 极短临界区、中断/软中断 | 调度器 `rq->lock` | 关抢占；争用时自旋烧 CPU |
| `struct mutex` | 是 | 可睡眠互斥，临界区可能调用睡眠函数 | 文件系统、驱动 probe | 竞争时上下文切换；不能用于中断 |
| `struct rw_semaphore` | 是 | 读多写少、临界区可睡眠 | `mmap_lock` | 写者延迟；读者也要原子改计数 |
| RCU | 读侧不阻塞 | 读极多写极少、指针整体替换 | 路由表、dentry | 旧版本延迟释放；写者等宽限期 |

**选择顺序**：能 RCU 就 RCU（读多写少）→ 能单原子变量就原子 → 需要睡眠用 mutex → 读多写少且可睡眠用 rwsem → 极短且原子上下文用 spinlock。

**内核 mutex 的乐观自旋**：`mutex_lock()` 快路径是一次 CAS（owner 0→current）；失败进入 `__mutex_lock_common()`，如果 owner 正在运行，先在 `osq` 上自旋，期待持有者马上释放，避免「刚睡下就被唤醒」的两次切换；条件不满足才挂 `wait_list` 睡眠。6.12 非 RT 实现仍是 `owner + wait_lock + wait_list + osq`；`CONFIG_PREEMPT_RT` 下 mutex 直接由 `rtmutex` 实现（支持 PI，去掉乐观自旋）。锚点：`kernel/locking/mutex.c#__mutex_lock_common`、`#mutex_optimistic_spin`、`kernel/locking/rtmutex.c#rt_mutex_adjust_prio_chain`。

**边界**：`mutex` 不能在中断/软中断/原子上下文使用（`might_sleep()` 会报）；`spinlock` 临界区不能睡眠；`rwsem` 在读者极多时写者延迟上升；RCU 读侧不能显式睡眠（要睡眠用 SRCU）。

---

## 4. 信号量、条件变量、管程与 RCU

### 4.1 信号量

**结论**：信号量是「计数器 + 等待队列」：`wait`（P）把计数减一，减到负就睡眠；`post`（V）加一并唤醒一个等待者。计数型表达「资源池」，二值表达「互斥」。

| 操作 | 语义 | 注意 |
| --- | --- | --- |
| `sem_wait` | 计数减 1，小于 0 则阻塞 | 是取消点；被信号打断返回 `EINTR` |
| `sem_post` | 计数加 1，必要时唤醒 | **async-signal-safe**，可在信号处理函数里调用 |

**与 mutex 的区别**：mutex 应由持有者解锁，信号量任何线程都能 `post`，所以能表达「生产者通知消费者」；mutex 可配 PI，信号量通常不支持；mutex 可递归，信号量是计数，没有「同一线程重入」概念。**错误用法**：把信号量当 mutex 却在另一个线程 post；`wait/post` 不配对导致计数漂移；把信号量当条件变量（它只能表达计数，不能表达任意谓词）。

### 4.2 条件变量：为什么必须 while

**结论**：条件变量解决「等待某个谓词成立」，必须和 mutex 配合，等待必须写成：

```c
pthread_mutex_lock(&mtx);
while (!predicate())                  /* 必须是 while，不能是 if */
    pthread_cond_wait(&cv, &mtx);
/* 此时 predicate() 为真，且仍持有锁 */
pthread_mutex_unlock(&mtx);
```

| 原因 | 说明 |
| --- | --- |
| 虚假唤醒 | POSIX 明确允许 `pthread_cond_wait` 无理由返回 |
| 信号被别的等待者消费 | `signal` 只唤醒一个，它抢到锁后可能发现条件已被别人改变 |
| 广播唤醒多人 | `broadcast` 唤醒全部，只有一个能继续 |

POSIX 条件变量是 **Mesa 语义**：`signal` 只是提示，不把锁移交给被唤醒者；被唤醒者要重新竞争 mutex、重新检查谓词。Java 的 `wait/notify` 也是 Mesa 语义，所以同样必须 `while`。`pthread_cond_wait` 原子地「释放 mutex + 进入 cv 等待队列」，返回前重新获取 mutex；自己写「unlock; sleep; lock」一定有丢失唤醒的窗口。

**边界**：`signal` 允许不持锁调用，但通常建议持锁，避免「检查谓词 → 决定 signal」与「等待者入队」之间的竞态；代价是可能多一次唤醒。`pthread_cond_timedwait` 默认 `CLOCK_REALTIME`（可用 `pthread_condattr_setclock` 改 MONOTONIC），系统时间调整会影响超时。

### 4.3 惊群与虚假唤醒

**惊群（thundering herd）**：一次事件唤醒 N 个等待者，N-1 个抢不到资源又睡回去。典型场景：`pthread_cond_broadcast` 唤醒所有消费者但队列里只有一个任务；多个进程/线程阻塞在同一 `accept()`（Linux 用互斥 accept、`SO_REUSEPORT`、`EPOLLEXCLUSIVE` 缓解）；`FUTEX_WAKE` 一次唤醒过多等待者。

**代价**：N 次上下文切换 + N 次锁竞争，高并发下能把吞吐打崩。**缓解**：每个条件一个队列、精确 `signal` 一个、`eventfd`、`EPOLLEXCLUSIVE`、一次唤醒者批量取走多个任务。

**虚假唤醒**：不是 bug，是契约。POSIX 允许，futex 文档也要求把返回 0 当作可能虚假；处理方式只有一个——`while` 重查谓词。

### 4.4 管程（monitor）

**结论**：管程 =「一个隐式互斥锁 + 若干条件变量 + 共享状态」的封装，把加锁、检查、等待、解锁收进编译器或运行时。Java 的 `synchronized` + `wait/notify` 是管程的一种实现（Mesa 语义）。

| 管程要素 | Java 对应 | POSIX 对应 |
| --- | --- | --- |
| 入口互斥 | `monitor enter` | `pthread_mutex_lock` |
| 条件等待 | `wait()` | `pthread_cond_wait` |
| 通知 | `notify()` / `notifyAll()` | `signal` / `broadcast` |
| 条件谓词 | 业务布尔表达式 | 同左 |

**边界**：管程只保证「同一时刻一个线程在管程内」，不保证「通知叫对人」。`notify` 可能唤醒同类等待者，所以要么用多个条件队列，要么 `notifyAll` + `while`。Java 侧细节见 [AQS 与 Lock 家族](../backend/java/concurrency/aqs-and-locks.md) 第 5 节。

### 4.5 屏障（barrier）

**结论**：屏障让 N 个线程互相等待，全部到达后一起继续；与「条件变量等一个事件」不同，屏障是**可复用**的集合点。实现要点是计数 + 代数（generation/sense）翻转，避免上一轮的迟到唤醒误放下一轮；`pthread_barrier_wait` 返回 `PTHREAD_BARRIER_SERIAL_THREAD` 给其中一个线程做汇总等串行段。

**边界**：屏障要求参与者数量固定；线程池动态伸缩时容易死等；一个线程取消或异常退出会让其余线程永久阻塞。C++20 的 `std::barrier` 支持完成函数，`std::latch` 是一次性计数。

### 4.6 读写锁与写者饥饿

**结论**：读写锁把互斥放宽为「读读共享、读写互斥、写写互斥」，适合读远多于写、且读临界区不比锁开销短太多的场景。

| 版本 | 规则 | 后果 |
| --- | --- | --- |
| 第一读者写者（读者优先） | 只要已有读者，新读者直接进 | 写者可能永久饥饿 |
| 第二读者写者（写者优先） | 写者排队后，新读者必须等 | 读者被延迟，但写者少，通常可接受 |
| FIFO / 公平 | 按到达顺序 | 吞吐最低，延迟可预测 |

glibc 的 `pthread_rwlock` 默认偏向读者（`PTHREAD_RWLOCK_PREFER_READER_NP`），写者可能饿死；可设 `PTHREAD_RWLOCK_PREFER_WRITER_NONRECURSIVE_NP`。内核 `rwsem` 用计数位表示读者数、写者等待和 handoff 标记，写者排队后 `rwsem_down_read_slowpath()` 会检查等待标志，阻止新读者无限插队。

**代价**：读锁也要原子地修改同一个计数（`atomic_long_add_return`），所有读者打同一条缓存行；读极短时，这个原子操作比临界区本身还贵，此时 RCU 或 seqlock/乐观读更合适。

### 4.7 RCU：读多写少的极致

**结论**：RCU（Read-Copy-Update）让读者**零同步开销**地读：写者复制-修改-原子替换指针，等所有「已经开始的读者」退出后再释放旧版本。核心概念是**宽限期（grace period）**——`synchronize_rcu()` 返回时，所有在它开始前就已进入读侧的读者都已退出。

机制：读侧 `rcu_read_lock()` / `rcu_read_unlock()` 在 preemptible RCU 上只是一个嵌套计数加编译器屏障（读者可被抢占），在非抢占 RCU 上则关/开抢占；它都不是自旋锁，读者之间不互斥，也不阻塞写者。写侧 `rcu_assign_pointer(p, new)`（release）发布新指针，读者用 `rcu_dereference(p)` 读取，旧对象用 `call_rcu()` 或 `kfree_rcu` 延迟释放；每个 CPU 报告一次 quiescent state（上下文切换、返回用户态、idle），所有 CPU 都过了一次 QS，宽限期结束，旧对象才可回收。

**适用**：读极多、写极少、读侧不能阻塞、数据结构可整对象替换——路由表、dentry、配置快照、fd 表。**不适用**：写频繁（旧版本堆积、内存膨胀）、读侧需要睡眠（用 SRCU）、需要多字段强一致更新。

**代价**：内存延迟释放，写者可能被慢读者拖住；`synchronize_rcu()` 可能睡眠，不能在原子上下文调用。锚点：`include/linux/rcupdate.h#rcu_read_lock`、`#rcu_assign_pointer`、`kernel/rcu/tree.c#synchronize_rcu`、`#call_rcu`。

---

## 5. 经典同步问题：正确解与错误解

### 5.1 生产者-消费者（有界缓冲区）

**正确解**（可直接运行）：

```c
/* bounded_buffer.c
 * gcc -O2 -pthread bounded_buffer.c -o bounded_buffer && ./bounded_buffer
 */
#include <pthread.h>
#include <stdio.h>

#define CAP 4
#define NP  2
#define NC  2
#define PER 5

static int buf[CAP];
static int head, tail, count;
static pthread_mutex_t mtx = PTHREAD_MUTEX_INITIALIZER;
static pthread_cond_t not_full  = PTHREAD_COND_INITIALIZER;
static pthread_cond_t not_empty = PTHREAD_COND_INITIALIZER;
static int taken[NC];

static void put(int v)
{
    pthread_mutex_lock(&mtx);
    while (count == CAP)                 /* ① 必须 while：醒来后条件可能又变了 */
        pthread_cond_wait(&not_full, &mtx);
    buf[tail] = v;
    tail = (tail + 1) % CAP;
    count++;
    pthread_cond_signal(&not_empty);     /* ② 精确唤醒一个消费者 */
    pthread_mutex_unlock(&mtx);
}

static int take(void)
{
    pthread_mutex_lock(&mtx);
    while (count == 0)
        pthread_cond_wait(&not_empty, &mtx);
    int v = buf[head];
    head = (head + 1) % CAP;
    count--;
    pthread_cond_signal(&not_full);      /* ③ 精确唤醒一个生产者 */
    pthread_mutex_unlock(&mtx);
    return v;
}

static void *producer(void *arg)
{
    int id = (int)(long)arg;
    for (int i = 0; i < PER; i++)
        put(id * 100 + i);
    return NULL;
}

static void *consumer(void *arg)
{
    int id = (int)(long)arg;
    for (int i = 0; i < PER; i++) {
        printf("consumer %d <- %d\n", id, take());
        taken[id]++;
    }
    return NULL;
}

int main(void)
{
    pthread_t p[NP], c[NC];
    for (int i = 0; i < NP; i++)
        pthread_create(&p[i], NULL, producer, (void *)(long)i);
    for (int i = 0; i < NC; i++)
        pthread_create(&c[i], NULL, consumer, (void *)(long)i);
    for (int i = 0; i < NP; i++) pthread_join(p[i], NULL);
    for (int i = 0; i < NC; i++) pthread_join(c[i], NULL);
    printf("consumed %d items\n", taken[0] + taken[1]);
    return 0;
}
```

**输出**（顺序不确定，总量确定；以下为一次真实运行的形态）：

```text
consumer 0 <- 0
consumer 1 <- 100
...
consumer 1 <- 101
consumed 10 items
```

| 错误写法 | 后果 |
| --- | --- |
| `if (count == CAP) wait` | 虚假唤醒或被抢先后，越过容量边界写 |
| 生产者消费者共用一个条件变量 | `signal` 可能叫醒同类，真正该醒的继续睡，极端时死等 |
| 先 `unlock` 再 `signal` | signal 时无人等待，唤醒丢失，消费者永久睡眠 |

### 5.2 读者-写者

读者优先的最简实现（**会饿死写者**）：

```c
/* 读入口 */ lock(&m); if (++rcount == 1) lock(&w); unlock(&m);
/* 读出口 */ lock(&m); if (--rcount == 0) unlock(&w); unlock(&m);
```

只要读者源源不断，`rcount` 永远大于 0，写者永远拿不到 `w`。**正确方向**：写者优先（读者入口/出口各多一把 `gate`，写者到达先拿 gate，新读者被挡）；FIFO 读写锁（`pthread_rwlock` 写者优先、内核 rwsem 的 handoff）；读极多写极少直接上 RCU。

### 5.3 哲学家就餐

**错误解**：五个人同时「先拿左叉、再拿右叉」，每人持有一把等另一把，形成环——经典死锁。另一个错误解是拿不到右叉就放下左叉、固定间隔重试，从死锁变成活锁。

**正确解**：① 资源排序（奇数号先左后右，偶数号先右后左，破坏循环等待）；② 限流（计数信号量限制最多 4 人同时拿叉）；③ 状态数组 + 管程（只有左右都不在吃时才拿叉，释放时检查邻居能否进食）。

### 5.4 理发师

```c
sem_t customers, barber, mutex;   /* 顾客数 / 理发师就绪 / 保护 waiting */
int waiting = 0;
void *customer(void *arg) {
    sem_wait(&mutex);
    if (waiting >= CHAIRS) { sem_post(&mutex); return NULL; }  /* 没椅子，离开 */
    waiting++; sem_post(&mutex);
    sem_post(&customers);          /* 叫醒理发师 */
    sem_wait(&barber);             /* 等理发师就绪 */
    /* 理发 */
    return NULL;
}
void *barber_thread(void *arg) {
    for (;;) {
        sem_wait(&customers);      /* 有顾客才动 */
        sem_wait(&mutex); waiting--; sem_post(&mutex);
        sem_post(&barber);         /* 告诉顾客可以坐下 */
        /* 理发 */
    }
}
```

**常见错误**：不保护 `waiting` 就检查椅子数（多个顾客同时看到空位，超员）；顾客先 `sem_post(&customers)` 再检查椅子（理发师被无效唤醒）；理发师先 `sem_post(&barber)` 再 `sem_wait(&customers)`（顺序反了会丢失握手）。

---

## 6. 死锁：条件、资源图与四种策略

### 6.1 四个必要条件

| 条件 | 含义 | 内核里的体现 | 破坏手段 |
| --- | --- | --- | --- |
| 互斥 | 资源同一时刻只能被一个执行流占有 | spinlock / mutex 的排他性 | 无锁化、RCU、消息传递 |
| 持有并等待 | 持有一个资源的同时请求另一个 | 嵌套加锁：持 A 等 B | 一次性申请全部、trylock 全拿或全放 |
| 不可剥夺 | 已获得的资源不能被强行夺走 | 锁只能由持有者释放 | 超时放弃、事务回滚 |
| 循环等待 | 存在进程→资源的环形等待链 | T1 持 A 等 B，T2 持 B 等 A | 全局锁序、锁分层 |

**边界**：四条件是**必要**条件，不是充分条件。单实例资源（每类只有一个）时，「等待图有环」与「死锁」等价；多实例资源时，有环只说明「可能死锁」，还要看能否找到安全序列。

### 6.2 资源分配图

```mermaid
graph LR
    P1(("进程 P1")) -->|"持有"| R1["资源 R1<br/>1 个实例"]
    P1 -.->|"请求"| R2["资源 R2<br/>1 个实例"]
    P2(("进程 P2")) -->|"持有"| R2
    P2 -.->|"请求"| R1
```

方框是资源类型（点数表示实例数），圆圈是进程；实线 `P → R` 表示请求，`R → P` 表示已分配。上图 P1 持有 R1 等 R2，P2 持有 R2 等 R1，形成环，单实例下必然死锁。多实例时要把图化简：找到一个「请求数 ≤ 当前空闲实例数」的进程，假定它拿到并最终释放，删掉它的边；能删光所有边则不死锁，删不光则可能死锁。

### 6.3 预防：破坏四个条件

| 条件 | 手段 | 代价 | 现实例子 |
| --- | --- | --- | --- |
| 互斥 | 无锁结构、RCU、消息传递 | 放弃排他语义，复杂度上升 | 路由表用 RCU 替换 |
| 持有并等待 | 一次性申请全部；`trylock` 全拿或全放 | 降低并发；可能饥饿 | 数据库事务先锁全部行 |
| 不可剥夺 | 超时放弃、回滚 | 需要可回滚状态 | `pthread_mutex_timedlock`、InnoDB 回滚 |
| 循环等待 | 全局锁序、锁分层 | 纪律成本；跨模块难统一 | 内核 lockdep + 锁序文档 |

### 6.4 避免：银行家算法

**结论**：安全状态 = 存在一个进程执行序列，使每个进程都能拿到「剩余需求 ≤ 当前可用 + 前序进程释放」的资源。银行家算法在每次分配前**试分配**，再用安全性算法检查是否仍安全；不安全就拒绝，让进程等待。

数据结构：`Available[m]` 当前空闲；`Max[n][m]` 每个进程的最大需求（必须预先知道）；`Allocation[n][m]` 已分配；`Need = Max - Allocation`。

**计算示例**（Silberschatz 经典例子）：5 个进程、3 类资源 A/B/C，`Available = (3, 3, 2)`。

| 进程 | Allocation | Max | Need |
| --- | --- | --- | --- |
| P0 | 0 1 0 | 7 5 3 | 7 4 3 |
| P1 | 2 0 0 | 3 2 2 | 1 2 2 |
| P2 | 3 0 2 | 9 0 2 | 6 0 0 |
| P3 | 2 1 1 | 2 2 2 | 0 1 1 |
| P4 | 0 0 2 | 4 3 3 | 4 3 1 |

安全性检查（`Work` 从 `Available` 开始）：

| 步骤 | 进程 | Need | Work（分配前） | Need ≤ Work? | Work（释放后） |
| --- | --- | --- | --- | --- | --- |
| 1 | P1 | 1 2 2 | 3 3 2 | 是 | 5 3 2 |
| 2 | P3 | 0 1 1 | 5 3 2 | 是 | 7 4 3 |
| 3 | P4 | 4 3 1 | 7 4 3 | 是 | 7 4 5 |
| 4 | P0 | 7 4 3 | 7 4 5 | 是 | 7 5 5 |
| 5 | P2 | 6 0 0 | 7 5 5 | 是 | 10 5 7 |

存在安全序列 `P1 → P3 → P4 → P0 → P2`，所以当前状态安全。再看请求：P1 请求 `(1, 0, 2)`，先检查 `Request ≤ Need` 与 `Request ≤ Available`，都满足；试分配后 `Available = (2, 3, 0)`，`Allocation(P1) = (3, 0, 2)`，`Need(P1) = (0, 2, 0)`；重跑安全性算法仍能找到 `P1 → P3 → P4 → P0 → P2`，因此可以分配。

**代价/边界**：必须预先知道每个进程的最大需求，通用 OS 和业务系统几乎拿不到；每次分配 O(m·n²)，开销可观；它只保证「不进入不安全状态」，不安全不等于死锁，因此过于保守。现实中只出现在教学、部分实时调度器和资源受限的嵌入式系统，Linux/Windows 不用。

### 6.5 检测与恢复

**检测**：维护等待图（wait-for graph），周期性找环；单实例资源每次 O(V+E)，多实例资源用类似银行家的化简。**恢复**：终止环上的进程（全部或逐个，选择代价最小者）、抢占资源并回滚到安全点、回滚事务。

**数据库**：InnoDB 在行锁等待图上做环检测，发现环后回滚「undo 量最小」的事务，把信息写进 `SHOW ENGINE INNODB STATUS`。这是「检测 + 恢复」最成功的工程实践，因为事务天然可回滚。**内核**：lockdep 是开发期检测器，发现潜在锁序环就打印 splat，并拒绝建立这条依赖；它不恢复，也不阻止关闭 lockdep 后的运行时死锁。

### 6.6 鸵鸟策略

**结论**：通用 OS 不试图预防或避免所有死锁——代价太高（需要全局资源需求信息，还要拖慢每次分配）。Linux/Windows 的实际策略是：内核靠**锁序纪律 + lockdep 开发期检测**，用户态靠重启。这不是偷懒，而是成本收益：死锁概率低、检测成本高、重启可接受。真正把死锁当 P0 的系统（数据库、实时控制）才值得上检测 + 恢复。

### 6.7 工程手段清单

| 手段 | 破坏的条件 | 适用 | 代价 |
| --- | --- | --- | --- |
| 全局锁序（按地址/ID/层级排序） | 循环等待 | 多把锁、可统一编号 | 纪律成本，跨团队难 |
| 锁分层（lockdep subclass） | 循环等待（消除误报） | 同一把锁在不同路径扮演不同角色 | 需要精确标注 |
| `trylock`/超时 + 随机退避 | 不可剥夺 / 循环等待 | 锁对象不可控、无法排序 | 重试开销，可能活锁 |
| 减少锁粒度（分段、per-CPU） | 互斥范围 | 大表、大计数器 | 跨段操作需额外同步 |
| 无锁化（CAS、消息传递） | 互斥 | 单变量、单指针 | 生命周期与 ABA 复杂 |
| 锁内不做 IO / 不调未知代码 | 持有并等待时间 | 所有临界区 | 需要重构调用链 |

**锁分层**值得展开：同一把锁在「普通路径」和「回调路径」上可能是不同逻辑层级，lockdep 会把它们当成同一个类而报假环。`mutex_lock_nested(lock, subclass)` / `lock_set_subclass()` 就是告诉 lockdep「这是同一把锁的不同层级」。用错会掩盖真死锁，用对能消掉大量噪声。

---

## 7. 活锁、饥饿、优先级反转与锁护航

### 7.1 活锁

两个线程 `trylock` 失败后以固定间隔重试，会形成完全对称的节奏：同时拿第一把、同时拿第二把失败、同时释放、同时重来。状态一直在变，但没有进展。**解法**：随机退避（指数退避，以太网 CSMA/CD 的经典做法）、按 ID/优先级让一方先走、排队（MCS/票号）让顺序确定。**判据**：CPU 在烧、日志在滚、业务指标不动，先怀疑活锁。

### 7.2 饥饿

- **非公平锁**：新来者可以插队，理论上老等待者可能永远抢不到；实际插队窗口很小，概率低。
- **读者优先 rwlock**：写者饥饿，这是设计使然，不是 bug。
- **调度器**：低优先级线程被高优先级持续抢占；RT 调度下低优先级任务可能完全得不到 CPU。

**解法**：公平锁/FIFO、写者优先、优先级老化（aging）、cgroup CPU 配额、限制高优先级任务的吞吐。

### 7.3 优先级反转与 Mars Pathfinder

**结论**：高优先级任务 H 等低优先级任务 L 持有的锁，而中优先级任务 M 抢占了 L，导致 H 被 M 无限期延迟——这就是**无界优先级反转**。

| 时刻 | 事件 | 结果 |
| --- | --- | --- |
| t0 | L 拿到锁，进入临界区 | L 运行 |
| t1 | H 就绪，请求同一把锁 | H 阻塞；普通锁不继承优先级 |
| t2 | M 就绪（优先级高于 L、低于 H） | M 抢占 L，L 无法运行 |
| t3 | L 拿不到 CPU，锁不释放 | H 被 M 间接阻塞，时间无上界 |

**Mars Pathfinder（1997）**：VxWorks 上的信息总线任务。低优先级的气象任务持有互斥量，高优先级的总线管理任务等它，中优先级的通信任务抢占气象任务，导致看门狗复位、着陆器反复重启。修复方式是把该互斥量改成**优先级继承**（`pthread_mutexattr_setprotocol(PTHREAD_PRIO_INHERIT)`），问题消失。网上流传的「分号 bug」是另一个独立故事，不是这次故障的根因。

| 机制 | 何时提升 | 优点 | 缺点 |
| --- | --- | --- | --- |
| 优先级继承（PI） | 有人等待时，把持有者提升到等待者最高优先级 | 按需提升，不过度 | 只在竞争路径生效；持有者睡眠在 IO 上仍会反转 |
| 优先级天花板 | 一持有锁就提升到该锁的天花板 | 可证明无反转，解锁 O(1) | 需要静态知道最大优先级，可能过度提升 |

### 7.4 锁护航（lock convoy）与锁粗化

**锁护航**：公平锁下，锁被唤醒后从一个线程「传递」给下一个，但每个线程拿到锁后可能立刻被调度器抢占；其他线程继续睡，CPU 大量时间花在上下文切换而不是工作上。虚拟化/CPU 超卖环境尤其明显。表现：CPU 利用率不高、上下文切换很高、吞吐很低。**缓解**：非公平锁、自适应自旋（`PTHREAD_MUTEX_ADAPTIVE_NP`、内核 mutex 的乐观自旋）、批量处理、缩小临界区。

**锁粗化**：把循环内多次 `lock/unlock` 合并成一次持有。减少原子操作和上下文切换，但延长持有时间、增加他人等待；JIT 也会自动做锁消除/锁粗化。方向与「缩小临界区」相反，按竞争形态选：低竞争 + 高频短临界区 → 粗化；高竞争 → 细化。

---

## 8. 成本账：用户态、内核态与无锁的边界

### 8.1 一次加锁的成本分解

| 场景 | 典型开销 | 说明 |
| --- | --- | --- |
| 无竞争 `pthread_mutex_lock` | 15~25 ns | 一次 CAS + acquire/release |
| 无竞争自旋锁 | 10~20 ns | 一条 `lock cmpxchg` 或 `xchg` |
| 竞争但自旋成功 | 50~500 ns | 缓存行在核间迁移 |
| futex 睡眠 + 唤醒 | 1~5 µs | 两次系统调用 + 两次调度 |
| 内核 mutex 无竞争 | 20~50 ns | owner CAS |
| 内核 mutex 竞争睡眠 | 1~10 µs | 慢路径 + 调度 |
| 跨 NUMA 节点竞争 | 再加 100~300 ns/次 | 远程缓存行 |
| 分布式锁（Redis） | 0.1~1 ms | 网络 RTT + 服务端处理 |

数量级，随 CPU、内核版本、负载变化；实测用 `perf bench futex`、`perf lock`。

### 8.2 用户态 vs 内核态同步

- **用户态**：CAS/自旋，无特权切换，纳秒级；但不能睡眠，无法感知调度，持有者被抢占时自旋会空烧。
- **内核态**：futex 只在慢路径进入；一次系统调用几百 ns（Spectre 缓解后更贵），加上调度约 µs。
- **设计原则**：**快路径留在用户态，慢路径交给内核**。futex、adaptive mutex、qspinlock（快路径一条指令）都是这个哲学的不同形态。

### 8.3 无锁编程的边界

| 硬问题 | 本质 | 解法 | 代价 |
| --- | --- | --- | --- |
| ABA | CAS 看到 A→B→A，误以为没变 | 带版本号的 tagged pointer、LL/SC、地址不复用 | 指针位宽、平台可移植性 |
| 内存回收 | 读者可能还在访问已释放节点 | hazard pointer、epoch/EBR、RCU、引用计数 | 额外内存、延迟释放、复杂度 |
| 进度保证 | lock-free 只保证系统整体有进展，不保证单线程 | backoff、combining、队列化、wait-free 设计 | 吞吐/延迟权衡 |

**边界**：无锁适合「单变量/单指针替换、读多写少、可接受重试」；不适合「多字段不变式、需要阻塞等待、复杂生命周期」。99% 的业务代码应该用锁；无锁是给库和内核作者准备的。**「无锁」也不等于「更快」**：高竞争下 CAS 循环可能比 mutex 更慢，因为冲突时所有线程都在重试。

---

## 9. 排查：jstack、lockdep 与 perf lock

### 9.1 工具矩阵

| 层面 | 问题 | 工具 | 看什么 |
| --- | --- | --- | --- |
| 用户态进程 | 死锁、卡死 | `jstack`、`pstack`、`gdb`、`eu-stack` | 线程栈、锁地址、持有者 |
| 用户态进程 | 锁竞争 | `perf lock`、`offcputime`、`-e lock` | 等待时长、热点锁 |
| 内核 | 锁序死锁 | lockdep | splat、依赖链、最小环 |
| 内核 | 竞争 | `/proc/lock_stat`、`perf lock contention` | contentions、waittime |
| 内核 | D 状态 | `ps wchan`、`/proc/PID/stack`、sysrq | 阻塞点 |

### 9.2 用户态：jstack / pstack / gdb

- **Java**：`jstack -l <pid>`，找 `waiting to lock` / `parking to wait for`，按对象地址交叉配对；字段解读见 [死锁与并发问题排查](../backend/java/concurrency/deadlock-and-troubleshooting.md) 4.2。
- **C/C++**：`pstack <pid>`（gdb 脚本）、`gdb -p <pid> -batch -ex 'thread apply all bt'`、`eu-stack -p <pid>`。
- **关键手法**：间隔 5~10 秒抓 2~3 次，看栈是否停在同一帧；`pthread_mutex_lock` 的栈里通常能看到 `__lll_lock_wait` → `futex` → `syscall`。
- **锁竞争**：`perf lock contention -p <pid>`（需较新 perf 与内核 `lock:contention_begin` tracepoint；`-b` 走 BPF 采集）直接给出「哪把锁、竞争多少次、平均等多久」；`perf lock record` + `perf lock report` 用 `lock:lock_acquire`/`lock_release` tracepoint，开销较大，适合短窗口。

### 9.3 内核：lockdep 报告解读

lockdep（`CONFIG_PROVE_LOCKING`）在每次加锁时维护「锁类 → 锁类」的依赖图，发现环就打印 splat：

```text
======================================================
WARNING: possible circular locking dependency detected
6.12.0 #1 Not tainted
------------------------------------------------------
kworker/2:1/123 is trying to acquire lock:
 (&sb->s_type->i_mutex_key#12){+.+.}-{3:3}, at: ...
but task is already holding lock:
 (&mm->mmap_lock){++++}-{3:3}, at: ...
which lock already depends on the new lock.
the existing dependency chain (in reverse order) is:
-> #1 (&mm->mmap_lock){++++}-{3:3}: ...
-> #0 (&sb->s_type->i_mutex_key#12){+.+.}-{3:3}: ...
 Possible unsafe locking scenario:
       CPU0                    CPU1
  lock(&sb->s_type->i_mutex_key#12);
                               lock(&mm->mmap_lock);
                               lock(&sb->s_type->i_mutex_key#12);
  lock(&mm->mmap_lock);
 *** DEADLOCK ***
```

| 段落 | 含义 |
| --- | --- |
| `is trying to acquire lock` | 当前这次加锁请求 |
| `but task is already holding lock` | 当前已持有、构成环的另一端 |
| `existing dependency chain` | 历史路径里已经建立的反向依赖 |
| `Possible unsafe locking scenario` | 最小复现环，CPU0/CPU1 两列是两条路径 |
| `*** DEADLOCK ***` | 结论：这个锁序组合会死锁 |

**边界**：lockdep 只检查「锁类之间的顺序」，不检查同一把锁的多个实例；同一把锁在不同路径扮演不同角色时会误报，用 `mutex_lock_nested()` / `lock_set_subclass()` 标注层级。lockdep 有可观开销，通常只在开发/测试内核开启；它检测**潜在**死锁，不代表当前一定死锁。锁名后的 `#12` 是 `lockdep_set_class` 给的类编号；`/proc/lockdep`、`/proc/lockdep_stats` 可看类与统计。锚点：`kernel/locking/lockdep.c#__lock_acquire`、`#print_circular_bug`。

### 9.4 perf lock 与 /proc/lock_stat

```bash
echo 1 > /proc/sys/kernel/lock_stat    # 需要 CONFIG_LOCK_STAT
perf lock contention -b             # BPF 采集，输出竞争热点
perf lock contention -s contended      # 按竞争次数排序
cat /proc/lock_stat | head -20         # 原始计数表
echo 0 > /proc/lock_stat               # 清空统计
```

| 列 | 含义 |
| --- | --- |
| `contentions` | 尝试获取但失败（需要等待）的次数 |
| `con-bounces` | 等待者互相争抢导致的缓存行弹跳 |
| `waittime-*` | 等待时长（ns） |
| `acquisitions` | 成功获取次数 |
| `holdtime-*` | 持有时长 |

**读法**：`waittime-total` 高说明这把锁吃掉大量时间；`con-bounces` 高说明等待者多、缓存行在弹跳；`holdtime-max` 异常大说明临界区里有慢操作（IO、内存分配、printk）。

### 9.5 案例一：CPU 高但吞吐低

**症状**：`us`/`sy` 高，`vmstat 1` 的 `cs` 数万，CPU 接近 100%，QPS 不涨，P99 上升。排查链：① `perf top` 看 `native_queued_spin_lock_slowpath`、`_raw_spin_lock`、`mutex_lock` 是否排前；② `perf lock contention -b` 看哪把锁 `contentions` 高、`waittime` 长；③ 用户态 `perf lock contention -p <pid>` 或 `offcputime`，`strace -c -p <pid>` 看 `futex` 调用占比；④ `pidstat -w -p <pid> 1` 区分自愿切换（等锁）与非自愿切换（CPU 争抢）；⑤ `perf c2c` 排除伪共享。

**常见根因**：自旋锁临界区里有慢操作、`mmap_lock` 读写竞争、futex 哈希冲突、锁护航、伪共享。**区分**：自旋烧 CPU，futex 睡眠不烧 CPU 但延迟高——「CPU 高」通常指向自旋或活锁，「CPU 不高但卡」指向睡眠/死锁。

### 9.6 案例二：D 状态卡死

D（uninterruptible sleep）表示进程在内核里等一个不可中断的事件：磁盘 IO、NFS、某些内核锁、内存回收。D 状态进程**收不到 SIGKILL**——信号要等它回到用户态才处理，所以 `kill -9` 无效。

```bash
ps -eo pid,ppid,stat,wchan:32,comm | awk '$3 ~ /^D/'
cat /proc/<pid>/wchan            # 阻塞的内核符号
cat /proc/<pid>/stack            # 需要 root + CONFIG_STACKTRACE
echo w > /proc/sysrq-trigger     # 所有 D 状态任务栈打到 dmesg
echo l > /proc/sysrq-trigger     # 所有 CPU backtrace（NMI）
```

| `wchan` | 含义 | 下一步 |
| --- | --- | --- |
| `io_schedule` | 等块设备/NFS IO | 看 `iostat`、NFS 服务端、磁盘健康 |
| `mutex_lock` / `rwsem_down_write_slowpath` | 等内核锁 | `lock_stat`/lockdep 找持有者 |
| `shrink_inactive_list` / `__alloc_pages` | 内存回收/分配 | 看内存压力、OOM 风险 |

`khungtaskd` 每 `hung_task_timeout_secs`（默认 120 秒）检查一次 D 状态任务，超过阈值打印 `blocked for more than N seconds` 和栈；这是发现「慢性 D 状态」的主要手段。**边界**：D 状态本身不是 bug，长时间 D 才是；容器里 `/proc/PID/stack` 可能因权限不可读。

---

## 10. 工程判断：什么时候不该用锁

### 10.1 不该用锁的信号

| 场景 | 替代方案 | 理由 |
| --- | --- | --- |
| 数据不可变 | 无锁 | 没有共享可变状态 |
| 线程私有 | thread-local | 物理上无共享 |
| 单写多读、指针替换 | RCU | 读侧零开销 |
| 单变量计数 | 原子 / `LongAdder` / per-CPU | 锁的粒度太粗 |
| 跨进程/跨机 | 分布式锁、队列、DB 事务 | 本地锁作用域不够 |
| 高竞争长临界区 | 分片、消息传递、异步化 | 锁只会放大排队 |

### 10.2 本地锁与分布式锁的边界

| 维度 | 本地锁 | 分布式锁 |
| --- | --- | --- |
| 作用域 | 单进程或共享内存的多进程 | 跨机器、跨副本 |
| 失效 | 进程退出即释放（robust 可检测） | 需要 lease/TTL + fencing |
| 成本 | ns~µs | ms 级（网络 RTT） |
| 正确性 | 内核保证互斥 | 时钟、网络分区下无法单独保证 |
| 典型场景 | 线程/协程共享状态 | 库存扣减、定时任务、跨实例临界资源 |

本地锁解决「同一地址空间内的并发」，分布式锁解决「多个副本之间的互斥」；后者必须配合 fencing token 或资源端幂等，细节见 [分布式锁](../distributed-systems/distributed-locks.md)。

---

## 11. 高频追问集

1. **竞态和数据竞争是一回事吗？** 不是。竞态是逻辑层面的时序依赖；数据竞争是 C11 定义的「两个冲突访问、无 happens-before、至少一个非原子」，属于 UB（1.3）。
2. **原子性、可见性、有序性分别靠什么保证？** 原子性靠 RMW/锁；可见性靠缓存一致性 + acquire/release；有序性靠编译器屏障 + 硬件屏障（1.2）。
3. **`volatile` 能当同步用吗？** C/C++ 不能：不提供原子性，也不产生硬件屏障；Java 的 `volatile` 是 JMM 的另一套语义（1.2）。
4. **CAS 的 ABA 问题是什么？LL/SC 为什么免疫？** CAS 只看值，A→B→A 察觉不到；LL/SC 监视「这次访问有没有被打断」，不是值（2.1）。
5. **TTAS 比 TAS 好在哪？** 先读后写，把失败的写流量降到接近零；但锁释放瞬间仍会全员抢（2.3）。
6. **票号锁的问题是什么？** 所有等待者读同一个 `now_serving`，释放时缓存行广播 O(N)，核多时退化（2.4）。
7. **MCS/qspinlock 为什么扩展性好？** 每个等待者在本地节点自旋，缓存行只在前驱-后继之间传递，O(1) 流量（2.5/2.6）。
8. **futex 为什么快？快路径几次系统调用？** 锁字在用户态，无竞争时零系统调用；只有需要睡眠/唤醒才进内核（3.2/3.3）。
9. **`FUTEX_WAIT` 的 `val` 参数干什么？** 原子比较：值不匹配直接 `EAGAIN`，防止「检查后、睡眠前」的唤醒丢失（3.4）。
10. **futex 哈希冲突有什么后果？** 无关 futex 共享桶锁，产生伪竞争；桶数在启动时按 CPU 数确定为 2 的幂，运行期不可调（3.4）。
11. **PI futex 的锁字怎么编码？** 0 未持有；TID 持有；`TID|FUTEX_WAITERS` 有竞争；`FUTEX_OWNER_DIED|TID` 原持有者死亡（3.5）。
12. **robust mutex 返回 `EOWNERDEAD` 后要做什么？** 修复共享数据，再 `pthread_mutex_consistent()`；不修复则后续 `ENOTRECOVERABLE`（3.6）。
13. **条件变量为什么必须 `while`？** 虚假唤醒、signal 被抢、broadcast 多人醒——醒来不代表谓词成立（4.2）。
14. **signal 之后被唤醒者立即执行吗？** 不会。Mesa 语义下 signal 只是提示，被唤醒者要重新抢锁、重新检查（4.2）。
15. **惊群是什么？怎么缓解？** 一次事件唤醒 N 个等待者；用精确唤醒、`EPOLLEXCLUSIVE`、批量出队缓解（4.3）。
16. **读写锁写者饥饿怎么解？** 写者优先门闸、FIFO 读写锁、内核 rwsem 的 handoff，或直接用 RCU（4.6）。
17. **RCU 的宽限期怎么保证安全？读侧能睡眠吗？** 所有 CPU 过一次 quiescent state 后才释放旧对象；preemptible RCU 读侧不能显式睡眠，要睡眠用 SRCU（4.7）。
18. **死锁四条件？哪个最容易破坏？** 互斥、持有并等待、不可剥夺、循环等待；循环等待（全局锁序）成本最低（6.1/6.3）。
19. **银行家算法为什么工程里不用？** 需要预先知道最大需求，每次分配 O(m·n²)，且过于保守；只在教学/部分 RTOS（6.4）。
20. **活锁和死锁的区别？** 死锁都不动、CPU 闲；活锁都在动、CPU 高，但无进展；解法是随机退避（7.1）。
21. **优先级反转怎么发生？PI 和 ceiling 的区别？** 中优先级抢占持锁的低优先级任务；PI 按等待者提升，ceiling 一持锁就提升到静态上限（7.3）。
22. **lockdep 报 possible circular locking 怎么读？** 看「当前请求 / 已持有 / 反向依赖链 / 最小复现环」四段；`mutex_lock_nested` 处理同类多实例误报（9.3）。
23. **CPU 高但吞吐低，怎么区分自旋锁竞争和 GC/死循环？** `perf top` 看热点符号，`perf lock contention` 看锁，`jstack` 看业务栈；自旋锁热点在 `queued_spin_lock_slowpath`（9.5）。
24. **D 状态为什么 `kill -9` 杀不掉？** 信号要等进程回到用户态才处理；D 状态在内核里不响应信号，只能等事件完成或重启（9.6）。
25. **什么时候不该用锁？本地锁和分布式锁的边界？** 不可变/私有/RCU/原子/消息传递；本地锁只管单地址空间，跨副本必须分布式锁 + fencing（10）。

---

## 12. 参考资料

**内核源码（Linux 6.12）**

- `kernel/futex/waitwake.c`：`futex_wait`、`futex_wait_setup`、`futex_wait_queue`、`futex_wake`；`kernel/futex/futex.h`：`struct futex_q`、`futex_hash`；`kernel/futex/core.c`：`exit_robust_list`、`futex_cleanup`；`kernel/futex/pi.c`：`futex_lock_pi`、`futex_unlock_pi`
- `kernel/locking/mutex.c`：`__mutex_lock_common`、`mutex_optimistic_spin`；`kernel/locking/rtmutex.c`：`rt_mutex_adjust_prio_chain`
- `kernel/locking/qspinlock.c`：`queued_spin_lock_slowpath`；`kernel/locking/mcs_spinlock.h`：`mcs_spin_lock`；`include/asm-generic/qspinlock_types.h`；`kernel/locking/rwsem.c`：`rwsem_down_read_slowpath`、`rwsem_down_write_slowpath`；`include/linux/spinlock_types.h`
- `kernel/locking/lockdep.c`：`__lock_acquire`、`print_circular_bug`；`kernel/locking/lockdep_proc.c`：`lock_stat_show`
- `kernel/rcu/tree.c`：`synchronize_rcu`、`call_rcu`；`include/linux/rcupdate.h`：`rcu_read_lock`、`rcu_assign_pointer`；`kernel/hung_task.c`：`watchdog`
- 文档：`Documentation/locking/lockdep-design.rst`、`mutex-design.rst`、`rt-mutex-design.rst`、`Documentation/RCU/`

**手册与标准**

- man7：`futex(2)`、`FUTEX_WAIT(2const)`、`FUTEX_WAKE(2const)`、`pthread_mutex_init(3)`、`pthread_mutexattr_setprotocol(3)`、`pthread_mutexattr_setrobust(3)`、`pthread_cond_wait(3)`、`sem_overview(7)`、`rwlock(7)`
- POSIX.1-2024（IEEE Std 1003.1-2024）；C11 §5.1.2.4、§7.17；C++20 `std::atomic::wait/notify`、`std::latch/barrier/semaphore`

**论文与工程文献**

- H. Franke, R. Russell, M. Kirkwood, *Fuss, Futexes and Furwocks: Fast Userlevel Locking in Linux*, OLS 2002
- U. Drepper, *Futexes Are Tricky*；J. M. Mellor-Crummey, M. L. Scott, *Algorithms for Scalable Synchronization on Shared-Memory Multiprocessors*, ACM TOCS 1991
- E. W. Dijkstra, *Cooperating Sequential Processes*, 1965；L. Lamport, *A Fast Mutual Exclusion Algorithm*, ACM TOCS 1987
- G. Reeves, *What Really Happened on Mars?*, 1998；P. E. McKenney 等 RCU 系列论文

---

## 附：一页速记

- **临界区三性质**：互斥、前进、有界等待；保护的是不变量，不是地址。
- **三要素**：原子性（RMW/锁）、可见性（一致性 + acquire/release）、有序性（屏障）。
- **数据竞争**：不同线程、冲突访问、无 happens-before、至少一个非原子 → UB；≠ 逻辑竞态。
- **硬件原语**：TAS/CAS/fetch-add/LL-SC；x86 `lock` 前缀 = 原子 + 全屏障；ARM LL/SC 会伪失败但免疫 ABA。
- **自旋锁演进**：TAS → TTAS（先读后写）→ 票号（FIFO 但 O(N) 广播）→ MCS（本地自旋）→ qspinlock（32 位编码 + per-CPU 节点）。
- **自旋前提**：临界区极短、不可睡眠上下文、持有者确实在跑；单核退化为关抢占。
- **pthread_mutex**：NORMAL 默认最快；ERRORCHECK 查误用；RECURSIVE 计数；ADAPTIVE_NP 先自旋（glibc 扩展）。
- **futex**：锁字 0/1/2；快路径一次 CAS、零系统调用；慢路径 `FUTEX_WAIT` 原子比较后入哈希桶；`FUTEX_WAKE` 只在曾标记等待者时调用。
- **PI futex**：锁字编码 TID + `FUTEX_WAITERS`；内核 rtmutex 传递优先级；解决有界反转，不解决持有者睡眠。
- **robust mutex**：`EOWNERDEAD` → 修复 → `pthread_mutex_consistent`；否则 `ENOTRECOVERABLE`。
- **内核选型**：RCU（读多写少）→ 原子 → mutex（可睡眠）→ rwsem（读多写少可睡眠）→ spinlock（极短/原子上下文）。
- **条件变量**：必须 `while`；Mesa 语义，signal 只提示不移交锁；`broadcast` 防惊群要靠精确唤醒。
- **读写锁**：读者优先饿死写者；写者优先/FIFO/rwsem handoff 解决；读极短用 RCU。
- **RCU**：读侧零同步，写侧复制-替换-等宽限期；读侧不能睡眠（SRCU 例外），写多不适用。
- **死锁**：四条件缺一不可、破一即可；单实例环 ⇔ 死锁；银行家算法需要 Max 先验，工程罕用。
- **工程手段**：全局锁序、锁分层、trylock + 随机退避、超时、减小粒度、无锁化、锁内不做 IO。
- **活性故障**：活锁（都在动、CPU 高）→ 随机退避；饥饿（轮不上）→ 公平/老化；优先级反转 → PI/ceiling；锁护航 → 非公平 + 自适应自旋。
- **排查**：用户态 jstack/pstack/perf lock；内核 lockdep（看四段）+ `/proc/lock_stat` + `perf lock contention`；D 状态看 `wchan`/`/proc/PID/stack`，`kill -9` 无效。
- **成本与判断**：无竞争 mutex ~20 ns；futex 睡眠唤醒 ~µs；分布式锁 ~ms。不可变/私有/RCU/原子/消息传递可以不用锁；本地锁管单地址空间，跨副本用分布式锁 + fencing。

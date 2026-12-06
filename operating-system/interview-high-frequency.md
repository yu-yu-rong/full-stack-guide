# 操作系统高频面试题速记（80% 面试场景）

> 一句话定位：按主流社招后端（含全栈）真实提问频率排序，只覆盖约 80% 面试场景的高频题，面试前 15 分钟速览用；完整深挖版见 [summary.md](summary.md)。

预计阅读时间：大约 15 分钟

## 高频考点速查表

| 考点 | 一句话答案（可直接背） | 常见追问方向 |
| --- | --- | --- |
| Q1 · 进程、线程与协程怎么区分？ | 资源分配单位、调度单位、用户态执行流 | 切换成本、共享资源、阻塞调用 |
| Q2 · 进程状态与 D/Z 状态怎么讲？ | R/S/D/T/Z 五态，D 杀不掉、Z 等父进程 wait | D 状态定位、僵尸回收、容器 PID 1 |
| Q3 · Linux 调度器怎么选下一个任务？ | 调度类优先级从高到低，公平类按权重 | nice、EEVDF、实时类、优先级反转 |
| Q4 · 上下文切换成本与线程数怎么估？ | 线程微秒级、进程更贵，缓存污染是大头 | 自愿切换、Little 定律、容器核数 |
| Q5 · 用户态、内核态与系统调用？ | 三个受控入口，syscall 要换栈并校验参数 | vDSO、KPTI、strace 开销 |
| Q6 · fork 的写时复制是什么？ | 共享只读页，写入才复制那一页 | COW 边界、fork 后 malloc、posix_spawn |
| Q7 · 虚拟内存与多级页表解决什么？ | 独立地址空间，四级页表 9/9/9/9/12 | 页表内存、五级页表、overcommit |
| Q8 · TLB 与缺页处理流程？ | TLB 缓存翻译，缺页按页类型分派 | minor/major、page walk、大页 |
| Q9 · malloc 与 free 后 RSS 不降？ | 小块 brk、大块 mmap，free 不一定还 OS | arena、tcache、泄漏判定 |
| Q10 · overcommit 与 OOM 杀谁？ | 先承诺后分配，内存不够按分数杀 | memory.max、oom_score_adj、page cache |
| Q11 · 进程间通信怎么选？ | 内核中转要拷贝，共享内存零拷贝要同步 | 管道、UNIX socket、eventfd |
| Q12 · 死锁的四个条件与解法？ | 互斥、持有等待、不可剥夺、循环等待 | 锁顺序、trylock、lockdep |
| Q13 · fd 是什么？fd 泄漏怎么排查？ | 进程 fd 表下标，指向 struct file | ulimit、FD_SETSIZE、lsof |
| Q14 · inode、硬链接与软链接？ | inode 存元数据，硬链接同 inode、软链接存路径 | nlink、跨分区、inode 耗尽 |
| Q15 · page cache 与 fsync 的关系？ | write 只进缓存，fsync 才保证落盘 | 脏页回写、ordered、组提交 |
| Q16 · 五种 IO 模型怎么分？ | 前四种同步，只有异步 IO 两阶段都不阻塞 | 多路复用、io_uring、EAGAIN |
| Q17 · select、poll、epoll 与 LT/ET？ | 红黑树加就绪链表，复杂度跟活跃 fd 走 | FD_SETSIZE、ET 漏读、ONESHOT |
| Q18 · 零拷贝到底省了什么？ | 省 CPU 拷贝和切换，DMA 仍然存在 | sendfile、mmap、SG-DMA |
| Q19 · namespace 与 cgroup 怎么隔离容器？ | namespace 管看得见，cgroup 管用多少 | 八种 namespace、cpu.max、throttle |
| Q20 · load/CPU/内存/IO 怎么排查？ | 先 USE 逐资源过，load 含 D 状态 | iowait、MemAvailable、容器陷阱 |

## 高频问答

### 第一组：进程、线程与调度

#### Q1. 进程、线程、协程的区别是什么？

**一句话结论**：进程是资源分配单位（独立地址空间、fd 表），线程是调度单位（共享地址空间、独享栈和寄存器），协程是用户态调度的执行流，切换不经过内核。

**展开要点**：

- Linux 不区分进程和线程，都是 task_struct，差别在 clone 时共享哪些资源
- 线程切换约 1~3 µs；进程要换页表，约 2~10 µs（lmbench 量级）
- 协程只保存 PC/SP 和少量寄存器，KB 级栈，创建成本远低于线程
- 代价是协程里阻塞系统调用会卡住载体线程，要靠运行时把它卸载走
- 选型：CPU 密集用线程池，高并发 IO 用协程或虚拟线程

**常见追问**：

- 追问：协程能替代线程吗？→ 不能，协程跑在载体线程上，真正并行仍靠多线程。
- 追问：一个线程崩溃为什么拖垮进程？→ 线程共享地址空间，段错误会让整个进程收信号。
- 追问：线程栈默认多大？→ 默认 8 MB 虚拟内存。

#### Q2. 进程有哪些状态？D 状态和僵尸进程怎么处理？

**一句话结论**：常见状态是 R 可运行、S 可中断睡眠、D 不可中断睡眠、T 停止、Z 僵尸；D 卡在 IO 上杀不掉，Z 要等父进程 wait 才消失。

**展开要点**：

- R 只表示在 runqueue 或正在跑，不等于此刻占着 CPU
- D 常见于磁盘 IO、NFS，kill -9 也无效，是 load 高但 CPU 空的常见原因
- 僵尸只剩 task_struct，不占内存页和 fd，但占 PID；大量僵尸会耗尽 pid_max（默认 32768）
- 孤儿被 reparent 给 init 或 subreaper；容器 PID 1 默认不回收，要用 tini 或应用自己 wait
- 容器 PID 1 不注册处理函数时，docker stop 的 SIGTERM 可能被忽略

**常见追问**：

- 追问：怎么定位 D 状态？→ 看 /proc/PID/stack、dmesg，配合 hung task 超时（默认 120 s）报警。
- 追问：僵尸怎么清？→ 让父进程 wait，或杀掉父进程交给 init；直接 kill 僵尸本身无效。
- 追问：TASK_KILLABLE 是什么？→ 可被致命信号唤醒的不可中断睡眠，是 D 状态与可杀之间的折中。

#### Q3. Linux 调度器怎么选下一个任务？nice 和实时优先级怎么算？

**一句话结论**：调度类按 stop、deadline、rt、fair、idle 从高到低选；普通进程走公平调度，nice 每降 1 权重约乘 1.25，nice 0 权重 1024。

**展开要点**：

- CFS 选 vruntime 最小者；6.6 起 EEVDF 用 lag 资格加虚拟截止时间
- 实时类有 SCHED_FIFO、SCHED_RR、SCHED_DEADLINE；RT throttling 默认每 1 s 只给 950 ms
- nice 只影响公平类内部权重，保证不了实时性，遇到 RT 仍被抢占
- 优先级反转用优先级继承（PI）解决，Mars Pathfinder 是经典案例
- 容器 cpu.weight（1~10000，默认 100）最终映射到同一套权重

**常见追问**：

- 追问：EEVDF 解决了 CFS 什么问题？→ 睡久的任务靠 vruntime 补偿插队，lag 让“是否拿够”更可控。
- 追问：调高线程优先级能当实时用吗？→ 不能，普通线程仍在 fair 类，会被 RT 抢占。
- 追问：实时线程要注意什么？→ 不能做阻塞 IO，配置写错会饿死同核其他任务。

#### Q4. 上下文切换的成本有多大？线程数怎么定？

**一句话结论**：切换分自愿和非自愿，直接成本是保存恢复寄存器与栈，进程还要换页表；真正贵的是 TLB 和缓存被污染。

**展开要点**：

- 线程切换约 1~3 µs，进程约 2~10 µs（lmbench 量级）
- 进程切换 switch_mm 换 CR3，PCID 可减少 TLB 冲刷
- vmstat 的 cs 含中断引起的切换，容器里看到的是宿主全局值
- CPU 密集线程数约等于核数；IO 密集用 Little 定律 N≈核数×(1+W/C)
- 容器按 cpu.max 折算核数，nproc 可能是宿主核数

**常见追问**：

- 追问：线程越多吞吐越高吗？→ 不会，超过核数只增加切换、锁竞争和缓存污染，拐点约核数 1~2 倍。
- 追问：怎么证明切换多？→ pidstat -w 看自愿/非自愿切换，perf sched latency 看调度延迟。
- 追问：切换次数高一定是问题吗？→ 不一定，要看切换造成的缓存失效和调度延迟，而不是只看 cs。

### 第二组：系统调用与内存基础

#### Q5. 用户态和内核态怎么隔离？一次系统调用发生了什么？

**一句话结论**：CPU 特权级把特权指令关在内核，应用只能通过系统调用、异常、中断进入内核；syscall 要换栈、保存寄存器、校验参数再返回。

**展开要点**：

- x86-64 用 syscall 指令，调用号在 rax，参数走 rdi/rsi/rdx/r10/r8/r9
- 空 syscall 约 50~150 ns；叠加 KPTI、seccomp 后常见几百 ns~1 µs
- vDSO 把 clock_gettime 等映射到用户态，不陷内核，只有几十 ns
- KPTI 让 syscall 入口切页表，密集负载可能退化 5%~30%
- 优化手段：批量调用、vDSO、io_uring，少做无谓的 stat/open

**常见追问**：

- 追问：strace 为什么拖慢程序？→ ptrace 让每次调用都停给调试器，IO 密集程序可能慢一个数量级。
- 追问：为什么不能直接暴露内核函数？→ 指针和长度不可信，必须 copy_from_user 校验，特权级是最后防线。
- 追问：AArch64 怎么进内核？→ 用 svc #0，调用号在 x8，参数在 x0~x5。

#### Q6. fork 的写时复制（COW）是怎么实现的？

**一句话结论**：fork 不复制物理页，只把父子页表项标只读、引用计数加一；任一方写入触发写保护缺页，内核才复制那一页。

**展开要点**：

- 内核路径 kernel_clone→copy_process，copy_mm 复制页表并调 copy_page_range
- fork 后大量写会逐页复制，内存可能瞬间翻倍
- 多线程 fork 只复制调用线程，子进程只能调 async-signal-safe 函数
- 大内存进程 fork 时复制页表就是毫秒级，起程序优先用 posix_spawn
- COW 页在 smaps 里先表现为 Shared_Clean，写入后变 Private_Dirty

**常见追问**：

- 追问：fork 后子进程能 malloc 吗？→ 单线程可以；多线程 fork 后不行，可能撞上其他线程持有的 malloc 锁。
- 追问：vfork 能用吗？→ 子进程共享父地址空间且父进程阻塞，新代码不要用。
- 追问：posix_spawn 为什么更适合起程序？→ 大内存进程 fork 复制页表太贵，它用 clone 加 vfork 语义绕开。

#### Q7. 虚拟内存和多级页表解决了什么问题？

**一句话结论**：虚拟内存给每个进程独立、连续、从 0 开始的地址空间，换来隔离、重定位、按需加载、共享和 overcommit；代价是地址翻译和页表内存。

**展开要点**：

- x86-64 四级页表把 48 位地址切成 9/9/9/9/12，每级 512 项、每项 8 字节
- 五级页表扩到 57 位，用户态地址空间从 128 TiB 到 64 PiB
- 每映射 1 GiB 用 4 KiB 页约需 2 MiB 页表，大内存进程的 VmPTE 很可观
- 页表按需分配，mmap 大文件不会立刻占满所有页表
- 虚拟地址大不等于物理内存够，同时驻留仍受内存加 swap 限制

**常见追问**：

- 追问：虚拟内存能当物理内存用吗？→ 只能“看到”更大空间，真正触碰时可能缺页失败或触发 OOM。
- 追问：为什么要多级页表？→ 稀疏映射只分配用到的分支，省页表内存。
- 追问：PTE 的 Dirty 位干什么？→ 标记脏页，回写时决定这一页是否需要写回磁盘。

#### Q8. TLB 是什么？缺页时内核做了什么？

**一句话结论**：TLB 缓存虚拟页到物理页的翻译，命中约 1 个周期，miss 走 page walk；PTE 无效时触发缺页，内核按匿名页、文件页、swap、COW 分派。

**展开要点**：

- minor fault 是页在内存只缺映射，约 1~3 µs；major fault 要读盘或 swap，几十 µs~ms
- 缺页路径：exc_page_fault→handle_mm_fault→handle_pte_fault
- 降 TLB 压力：大页、PCID/ASID、提高访问局部性
- 改页表要 TLB shootdown 发 IPI，跨核 munmap/mprotect 大区域很贵
- MAP_POPULATE 可预缺页但拉长启动，MADV_HUGEPAGE 只是建议

**常见追问**：

- 追问：数据库为什么喜欢大页？→ 2 MiB 页一条 TLB 项覆盖提高 512 倍，减少 page walk；代价是碎片和浪费。
- 追问：minor fault 可以忽略吗？→ 不能，首次触碰大块内存的高频小缺页同样吃 CPU。
- 追问：TLB 一般多大？→ L1 dTLB 约 64~128 项，L2 STLB 约 1024~2048 项，覆盖不了大工作集。

### 第三组：内存分配与 OOM

#### Q9. malloc 什么时候向内核要内存？free 后 RSS 为什么不降？

**一句话结论**：malloc 是用户态分配器不是系统调用，glibc 小块用 brk、大块用 mmap（阈值约 128 KiB）；free 通常只还给分配器，不一定还给 OS。

**展开要点**：

- arena 默认上限 8×核数，多线程各自膨胀，容器里表现为内存只涨不降
- tcache 让小块分配极快，代价是空闲内存留在进程内
- 判断泄漏看 RSS 长期单调增长且业务对象数不增长，而不是看 free 的值
- malloc_trim(0) 可主动归还，MALLOC_ARENA_MAX=2 可抑制容器内膨胀
- tcmalloc/jemalloc 用 size class 加 per-CPU 缓存降低锁竞争和碎片

**常见追问**：

- 追问：free 之后内存去哪了？→ 留在 arena/tcache 备用，用内存换下次分配的速度。
- 追问：怎么区分泄漏和缓存？→ 看 smaps_rollup 的 anon 是否持续涨，再用堆采样对比对象数。
- 追问：所有大块都走 mmap 吗？→ 阈值约 128 KiB 且会动态调整，阈值以下仍从堆里切。

#### Q10. overcommit 和 OOM killer 怎么工作？容器 OOM 和宿主什么关系？

**一句话结论**：Linux 默认允许超额承诺，真正分配发生在缺页；内存不够时 OOM killer 按 oom_badness 打分杀进程，容器里先由 memory.max 触发 cgroup OOM。

**展开要点**：

- oom_badness 按 RSS、swap、页表计分，oom_score_adj=-1000 可豁免
- memory.high 是限流加回收不杀进程，memory.max 才触发 OOM
- 容器 page cache 计入 memory.current，但压力下可回收，不能只看它判泄漏
- overcommit_memory=2 会让 fork/mmap 更容易失败，Redis、JVM 可能起不来
- 容器 OOM 与宿主剩余内存无关，超的是 cgroup 限额

**常见追问**：

- 追问：为什么容器 OOM 了宿主还有内存？→ 限制在 cgroup 层，到 memory.max 就组内 OOM。
- 追问：OOM 先杀谁？→ 分数最高的，通常是最占内存的进程，可用 adj 调低或豁免。
- 追问：oom_score_adj 怎么用？→ 关键进程设 -1000 豁免，普通进程正值更容易被杀。

### 第四组：通信、同步与死锁

#### Q11. 进程间通信有哪些方式？各自代价是什么？

**一句话结论**：IPC 本质是“内核做中转”或“共享内存加同步”；管道和 socket 要拷贝，共享内存零拷贝但同步必须自己做。

**展开要点**：

- 匿名管道半双工、2 次拷贝，只能用于父子或亲缘进程
- UNIX socket 双向、2 次拷贝，本机 RPC 和 Docker daemon 常用
- 共享内存 0 次拷贝，要配信号量或互斥锁；进程崩溃要 robust mutex
- eventfd/signalfd/timerfd 把事件转成 fd，统一交给 epoll 处理
- /dev/shm 默认是内存的一半，容器里常被额外限制

**常见追问**：

- 追问：共享内存为什么快？→ 不经过内核缓冲区拷贝，多个进程映射同一批物理页。
- 追问：跨机通信用什么？→ TCP socket；本机优先 UNIX socket，少走协议栈。
- 追问：消息队列和 socket 怎么选？→ 消息队列适合本机结构化小消息；socket 双向且可跨机。

#### Q12. 死锁的四个条件是什么？工程上怎么防？

**一句话结论**：死锁要同时满足互斥、持有并等待、不可剥夺、循环等待；破坏任意一个即可预防，工程上最常用全局锁顺序和 trylock 回退。

**展开要点**：

- 按固定顺序加锁破坏循环等待，需要团队约定和代码评审
- trylock 失败就释放已持有的锁再重试，注意活锁风险
- 银行家算法要预知最大资源需求，通用 OS 几乎不用
- 数据库用等待图检测死锁，回滚代价最小的事务
- lockdep 抓潜在循环依赖，hung task 抓 D 状态超时（默认 120 s）

**常见追问**：

- 追问：死锁、活锁、饥饿怎么区分？→ 都不动 / 都在动但没前进 / 有人长期拿不到资源。
- 追问：线上怎么预防死锁？→ 统一锁顺序、缩小临界区、加超时，压测时重点看锁竞争。
- 追问：已经死锁了怎么查？→ 用户态看线程栈和等待环，内核用 lockdep 报告或 hung task 栈。

### 第五组：文件系统与 fd

#### Q13. fd 是什么？fd 泄漏怎么排查？

**一句话结论**：fd 是进程 fd 表的下标，指向系统级 struct file，file 再指向 dentry 和 inode；fork 复制 fd 表但共享同一个 file。

**展开要点**：

- open 返回最小可用 fd；dup/dup2 复制 fd，指向同一 file 并共享偏移
- fork 后父子共享 file 偏移；open 两次得到两个独立 file，各自偏移
- close 只删 fd 表项，file 引用计数减一，归零才真正释放
- O_CLOEXEC 让 fd 在 exec 时自动关闭，防止泄漏给子程序
- 泄漏典型症状：运行几天后 accept 失败，报 Too many open files

**常见追问**：

- 追问：ulimit -n 和 FD_SETSIZE 是一回事吗？→ 不是，前者是进程 fd 上限，后者是 select 位图编译期常量（通常 1024）。
- 追问：删了文件空间没释放？→ 还有进程打开着，nlink=0 但 fd 未关，用 lsof +L1 找。
- 追问：怎么防 fd 泄漏？→ O_CLOEXEC、连接池设上限、监控进程 fd 数并做告警。

#### Q14. inode 是什么？硬链接和软链接有什么区别？

**一句话结论**：inode 存文件元数据和数据块位置，不存文件名；硬链接是多个目录项指向同一 inode，软链接是独立 inode，内容是目标路径。

**展开要点**：

- 硬链接让 nlink 加一，删除只减 nlink，归零且无打开 fd 才释放数据
- 硬链接不能跨文件系统、通常不能链目录；软链接两者都可以
- 软链接的权限位无意义，Linux 按目标文件权限判断
- ext4 的 inode 数在 mkfs 时固定，海量小文件可能磁盘没满但 inode 耗尽
- df -i 看 inode 使用率，stat 看 Inode 与 Links 字段

**常见追问**：

- 追问：文件删了 du 看不到但空间没释放？→ 被进程打开着，lsof +L1 能找到。
- 追问：软链接删了目标会怎样？→ 变成悬空链接，访问会失败。
- 追问：为什么硬链接不能跨分区？→ inode 编号只在单个文件系统内唯一。

### 第六组：IO 模型与高性能 IO

#### Q15. page cache 是什么？write 成功就落盘了吗？

**一句话结论**：读写默认走 page cache，write 只写进缓存就返回；fsync 才保证数据和元数据落盘，fdatasync 只刷数据加必要元数据。

**展开要点**：

- 脏页异步回写：dirty_background_ratio 10%、dirty_ratio 20%、最长停留 30 s
- ext4 默认 data=ordered：只记元数据日志，但数据先于元数据提交
- journal 保证元数据一致，不等于数据不丢
- fsync 在 NVMe 上几十~几百 µs，HDD 毫秒级；每个请求都刷会被 IOPS 锁死
- 数据库靠 WAL 加组提交摊薄 fsync，RAID 卡缓存要 BBU 或写透

**常见追问**：

- 追问：write 返回成功就安全了吗？→ 没有，掉电可能丢，落盘要 fsync 或 fdatasync。
- 追问：既然有 WAL 为什么还要 fsync？→ WAL 保证先日志后数据页的顺序，日志本身不落盘照样丢。
- 追问：mmap 写文件什么时候落盘？→ msync 才保证，靠系统回写则时间不可控。

#### Q16. 五种 IO 模型怎么区分？

**一句话结论**：按等待数据和拷贝数据两个阶段是否阻塞分成五类；前四种（阻塞、非阻塞、多路复用、信号驱动）拷贝阶段都阻塞，只有异步 IO 两阶段都不阻塞。

**展开要点**：

- 阻塞 IO 睡到数据就绪；非阻塞返回 EAGAIN，应用反复试
- 多路复用阻塞在 select/epoll 上，等就绪后再自己 read
- 信号驱动靠 SIGIO 通知，真正读的时候仍然阻塞
- io_uring、POSIX AIO 才是异步，内核完成后通知用户
- 高并发网络主流是“非阻塞 fd 加 epoll”，不是异步 IO

**常见追问**：

- 追问：多路复用算异步吗？→ 不算，它只解决“等”，数据拷贝阶段仍然同步。
- 追问：什么时候上异步 IO？→ 高 IOPS、批量提交的存储或代理场景，且能接受版本与生态成本。
- 追问：阻塞和非阻塞的本质区别？→ 等待阶段是否让出 CPU，拷贝阶段两者都阻塞。

#### Q17. select、poll、epoll 有什么区别？LT 和 ET 怎么选？

**一句话结论**：epoll 内核用红黑树存监听 fd、就绪链表存已就绪 fd，回调把 fd 挂链表，epoll_wait 只取就绪者，复杂度跟活跃 fd 数走。

**展开要点**：

- select 有 FD_SETSIZE 限制（通常 1024），每次调用 O(n) 遍历并拷贝
- epoll_ctl 增删 O(log n)，监听集合常驻内核，不用每次重传
- LT 默认持续通知，可以只读一部分；ET 只通知一次，必须非阻塞并读到 EAGAIN
- EPOLLONESHOT 让一个 fd 同时只被一个线程处理
- fd 很少且都很活跃时 epoll 未必更快；短连接频繁 ctl 开销可观

**常见追问**：

- 追问：ET 漏读会怎样？→ 不再收到通知，连接假死；必须循环读到 EAGAIN。
- 追问：epoll 一定比 select 快吗？→ 海量连接且活跃稀疏时是；几十个全活跃 fd 时优势不明显。
- 追问：为什么 ET 必须配非阻塞 fd？→ 边沿只报一次，不循环读到 EAGAIN 就可能永久阻塞。

#### Q18. 零拷贝省了什么？sendfile 为什么快？

**一句话结论**：零拷贝是减少 CPU 参与的数据拷贝，不是完全不拷；read 加 write 要 4 次拷贝、4 次切换，sendfile 把经过用户缓冲区那段省掉。

**展开要点**：

- read 加 write：2 次 DMA 加 2 次 CPU 拷贝，4 次上下文切换
- mmap 加 write：3 次拷贝（2 次 DMA 加 1 次 CPU），仍是 4 次切换
- sendfile：1 次 CPU 加 2 次 DMA、2 次切换；SG-DMA 时 CPU 拷贝为 0
- splice 经管道中转不落用户态；MSG_ZEROCOPY 适合大块发送
- sendfile 不能改数据，TLS、压缩、改协议头要另想办法

**常见追问**：

- 追问：零拷贝为什么还有 DMA？→ 数据物理上仍要从磁盘到内存再到网卡，只是 CPU 不搬运。
- 追问：Kafka 为什么能用 sendfile？→ 消息原样发送、不经过应用层改写，才满足前提。
- 追问：mmap 算零拷贝吗？→ 省掉一次 CPU 拷贝，但仍有缺页和 4 次切换，不是严格零拷贝。

### 第七组：容器与性能排查

#### Q19. 容器靠什么隔离？namespace 和 cgroup 分别管什么？

**一句话结论**：容器等于 namespace 隔离视图、cgroup 限制资源、capabilities/seccomp/LSM 收权限加 rootfs；它共享宿主内核，不是轻量虚拟机。

**展开要点**：

- 8 种 namespace：mount、UTS、IPC、PID、network、user、cgroup、time
- cgroup v2 是统一层级，cpu.max 限配额、memory.max 限内存、io.max 限 IO
- cpu.max 是配额不是预留，默认 period 100 ms，用完被 throttle 到下一周期
- 容器 root 受 capabilities 和 user namespace 限制，--privileged 会大幅削弱边界
- 容器启动毫秒~秒、VM 秒~分钟；隔离要求高时用安全容器或轻量 VM

**常见追问**：

- 追问：容器里 CPU 用不满但延迟高？→ 可能被 throttle、被 steal 或 D 状态等 IO，分别看 cpu.stat、st、stack。
- 追问：容器 root 是宿主 root 吗？→ 默认不是，受能力集和 userns 映射限制；特权容器才接近宿主 root。
- 追问：cgroup v1 和 v2 怎么选？→ v1 每控制器一棵树，v2 统一层级，现代发行版和运行时默认 v2。

#### Q20. load 高、CPU 高、内存涨、IO 慢，分别怎么排？

**一句话结论**：先按 USE（利用率、饱和度、错误）逐资源过一遍再看代码；load average 统计的是可运行加不可中断睡眠的任务数，不是 CPU 使用率。

**展开要点**：

- load 高但 CPU 空，先查 D 状态：/proc/PID/stack、vmstat 的 b 列
- us 高是用户态计算，sy 高是系统调用或内核，wa 高是等 IO，st 高是被虚拟化偷走
- 内存先看 MemAvailable 和 memory.current，再看 si/so、memory.events
- IO 慢看 await、aqu-sz、biolatency，iowait 高不等于 IO 慢
- 容器陷阱：nproc 是宿主核数、free 是宿主数据、PMU 常不可见

**常见追问**：

- 追问：load 多少算高？→ 相对核数看，8 核 load 8 是跑满、16 有明显排队，但要排除 D 状态虚高。
- 追问：CPU 飙高怎么定位？→ top -H 找线程，perf top/record 看热点栈，再对照发布与流量变更。
- 追问：PSI 比 load 好在哪？→ 能区分“忙”和“等”，some/full 加 avg10/60/300 更适合做驱逐。

## 经典对比与选型

### 进程 vs 线程

| 维度 | 进程 | 线程 | 怎么选 |
| --- | --- | --- | --- |
| 地址空间 | 独立，隔离强 | 共享，通信快 | 要故障隔离或跑多版本依赖用进程 |
| 切换成本 | 约 2~10 µs，要换页表 | 约 1~3 µs，不换页表 | 高频切换场景优先线程或协程 |
| 通信方式 | IPC，通常要序列化 | 共享内存加锁 | 数据交换频繁用线程，跨服务用进程 |
| 容错 | 一个崩溃不拖累别人 | 一个线程崩全进程死 | 多租户、插件化用独立进程 |
| 创建成本 | 复制页表、fd 表 | 分配栈，默认 8 MB 虚拟 | 大量短任务用线程池或协程 |
| 内存占用 | 独立页表与堆，开销大 | 共享地址空间，只有独立栈 | 内存紧张优先线程，隔离优先进程 |

### select vs epoll

| 维度 | select | epoll | 怎么选 |
| --- | --- | --- | --- |
| fd 上限 | FD_SETSIZE，通常 1024 | 受 ulimit -n 等限制 | 连接数可能过千直接选 epoll |
| 每次调用 | O(n) 遍历并拷贝 | 只取就绪链表 | 长连接、海量 fd 用 epoll |
| 监听集合 | 每次调用重新设置 | 常驻内核，epoll_ctl 增删 | 监听集合稳定时 epoll 优势最大 |
| 触发模式 | 只有水平触发 | 支持 LT 和 ET | 想减少唤醒用 ET，但必须读到 EAGAIN |
| 跨线程 | fd_set 要自己同步 | 一个 epoll 可多线程共享 | 多 reactor 配 EPOLLONESHOT |
| 内核结构 | 位图每次拷入拷出 | 红黑树加就绪链表常驻 | 频繁增删监听时重点看 ctl 开销 |

### LT vs ET

| 维度 | LT | ET | 怎么选 |
| --- | --- | --- | --- |
| 通知行为 | 只要就绪就持续通知 | 状态变化只通知一次 | 逻辑简单、怕漏读就选 LT |
| 读法要求 | 可以只读一部分 | 必须循环读到 EAGAIN | 用 ET 必须配非阻塞 fd |
| 漏读后果 | 下次还会提醒 | 不再通知，连接假死 | 团队不熟 ET 就不要上 |
| 唤醒次数 | 多，可能重复处理 | 少，开销更低 | 追极限吞吐且能测透再用 ET |
| 适用场景 | 常规业务、短连接 | 高吞吐代理、能保证读干净 | 多数业务 LT 足够，ET 留给框架内核 |

## 场景题速答

### CPU 飙高

- 先 top -H 找最热线程，再用 perf top 或 perf record 看热点栈
- 区分 us/sy/wa/st：us 高查计算与 GC，sy 高查 syscall 与锁，st 高查宿主超卖
- 容器里对照 cpu.stat 的 nr_throttled，排除 quota 打满
- 结合发布和流量变更定位，不要一上来调内核参数
- 定位到热点后再决定扩容、优化算法或限流，改完用同一压测回归

### 内存泄漏 / RSS 持续上涨

- 先看 MemAvailable 与 memory.current，排除 page cache 和正常缓存
- smaps_rollup 看 anon 是否单调涨，pmap 和堆采样对比对象数
- 容器看 memory.events 的 oom_kill，确认是限额太小还是真泄漏
- 修泄漏或加边界，临时扩容只能拖延
- 修复后观察一个完整发布周期的 RSS 曲线，确认不再单调上涨

### IO 瓶颈

- iostat -x 看 await、aqu-sz、%util，先分清是排队还是设备慢
- biolatency 看延迟分布，biosnoop 看是哪个进程发的 IO
- iowait 高只说明 CPU 空闲等 IO，不等于 IO 慢
- 云盘注意 IOPS 和带宽配额；fsync 多要看应用栈与组提交
- 优化方向是减少 fsync、合并小 IO、加缓存或换更高 IOPS 的盘

### 容器被限流

- 读 cpu.max 和 cpu.stat，算 throttled_usec 占比
- 短时多线程突发（GC、编译）最容易在一个 period 内用完 quota
- 调大 quota 或改用 cpu.weight，必要时 cpuset 绑核
- JVM 用 ActiveProcessorCount 对齐配额，Go 1.25 起自动识别 cgroup
- 限流严重时先保 P99，再评估扩配额还是削峰，别只看平均 CPU

## 易错点

- **load average 高就是 CPU 忙** → 正确口径：它统计 R 加 D 任务数，D 状态卡 IO 也会推高，要结合 us/sy 和 vmstat 的 b 列。
- **write 返回成功就落盘了** → 正确口径：只写进 page cache，持久化要 fsync 或 fdatasync。
- **free 很小就是内存不足** → 正确口径：Linux 用空闲内存做 page cache，要看 MemAvailable。
- **iowait 高说明磁盘慢** → 正确口径：只说明 CPU 空闲且有未完成 IO，要看 await、aqu-sz 和延迟分布。
- **容器里 nproc 就是可用核数** → 正确口径：通常是宿主核数，配额看 cpu.max 和 cpu.stat。

## 文末速记

1. 进程是资源单位，线程是调度单位，协程是用户态执行流；Linux 都是 task_struct。
2. 线程切换约 1~3 µs，进程约 2~10 µs；真正贵的是 TLB 和缓存污染。
3. 进内核只有 syscall、异常、中断；vDSO 不陷内核，KPTI 让 syscall 变慢。
4. fork 是 COW，exec 换地址空间；多线程 fork 后只能调 async-signal-safe。
5. 页表 9/9/9/9/12；TLB miss 走 page walk；minor 约 1~3 µs，major 几十 µs~ms。
6. malloc 小块 brk、大块 mmap（约 128 KiB）；free 不一定还给 OS。
7. 死锁四条件，工程上按序加锁加 trylock；lockdep 抓潜在环。
8. write 不等于落盘，fsync 才持久；ext4 默认 ordered。
9. 五种 IO 前四种都是同步；epoll 靠红黑树加就绪链表，ET 要读到 EAGAIN。
10. 零拷贝省 CPU 拷贝和切换，DMA 仍在；容器等于 namespace 加 cgroup，排查先 USE。

> 本文是 80% 场景速记版，完整深挖版见 [操作系统常见面试题总结](summary.md)。

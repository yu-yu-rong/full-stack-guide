# IO 模型与零拷贝：从 select 到 epoll 与 io_uring

> 一句话概括：一次 I/O 只有两个阶段——「等数据就绪」和「把数据从内核搬到用户态」，五种 I/O 模型的差异全在怎么等，零拷贝的差异全在怎么少搬；
> epoll 解决「一万个连接只有几十个有事」的等待问题，零拷贝解决「数据只是路过用户态」的搬运问题，io_uring 则把两者一起变成提交/完成队列。

预计阅读时间：大约 85 分钟

所属主题：[操作系统常见面试题总结](summary.md)

版本基线：内核以 **Linux 6.12 LTS** 为准，源码锚点采用 `文件路径#函数` 形式并对照 v6.12 逐一核实；接口语义以 **man7（epoll(7)、epoll_ctl(2)、sendfile(2)、io_uring(7)）** 与 docs.kernel.org 为准；POSIX 口径以 **POSIX.1-2024（IEEE Std 1003.1-2024）** 为准。io_uring 能力按 **6.x** 标注引入版本，5.x 差异单独注明。数字只承诺量级或给出官方口径，未实测处明确写出。

---

## 0. 阅读路线

| 读者 | 建议阅读 | 关注点 |
| --- | --- | --- |
| 初级 / 1 年内 | 1.1 ~ 1.4、3.1 ~ 3.5、第 9 章、Q1/Q4 | 五种模型卡在哪、select/poll/epoll 的差别、什么场景用哪种 |
| 中级 / 日常开发 | 全部，重点 2.3、4.1 ~ 4.4、第 5 章、6.1 ~ 6.4 | 一次 read 的路径、LT/ET 写法、框架对应关系、零拷贝计数 |
| 高级 / 准备面试 | 2.2、4.2 ~ 4.4、第 5 章、6.5、7.2 ~ 7.6、第 10 章 | 等待队列与唤醒、fd 生命周期、ET 铁律、io_uring 环协议、排查案例 |
| 资深 / 做选型 | 第 7 章、第 9 章、6.5、7.6、10.1 | epoll 与 io_uring 的定位差异、C10K/C10M、异步的代价、可观测性 |

目录：

1. 五个 I/O 模型：两个维度与五张时序图
2. 等待的本质：进程状态、等待队列与一次 read 的路径
3. select、poll、epoll：从全量扫描到回调驱动
4. epoll 的工程细节：LT/ET、ONESHOT、EXCLUSIVE、惊群与 fd 生命周期
5. Reactor 与 Proactor：四种线程模型与工业实现
6. 零拷贝：四次拷贝是怎么变成零次 CPU 拷贝的
7. io_uring：把系统调用变成环形队列
8. 与网络栈的衔接：socket 缓冲、NAPI、backlog 与 TIME_WAIT
9. 边界与选型：C10K/C10M 与「异步不等于更快」
10. 排查：工具、指标与三个真实故障形态
11. 高频追问集
12. 参考资料
- 附：一页速记

---

## 1. 五个 I/O 模型：两个维度与五张时序图

### 1.1 结论

POSIX 把一次同步 I/O 拆成两个阶段：① 等待数据就绪（数据到达内核缓冲区），② 把数据拷到用户缓冲区。**五种模型的区别只在第一阶段**——阻塞、非阻塞、多路复用、信号驱动都仍要在第二阶段同步拷贝，所以**全是「同步 I/O」**；只有 POSIX AIO / io_uring 把第二阶段也交给内核，才是真正的「异步 I/O」。面试里「epoll 是异步的吗」，答案就落在这里。

### 1.2 两个维度，四种组合

| 维度 | 问题 | 判据 |
| --- | --- | --- |
| 阻塞 / 非阻塞 | 调用发起后线程会不会被挂起？ | `read` 无数据时睡眠（`TASK_INTERRUPTIBLE`）还是立刻返回 `EAGAIN` |
| 同步 / 异步 | 函数返回时 I/O 是否已完成？ | POSIX：同步要求操作完成才返回；异步提交即返回，完成另行通知 |

| 组合 | 典型形态 | 说明 |
| --- | --- | --- |
| 阻塞 + 同步 | 默认 `read`/`recv` | 最常见，也最常被误解为低效 |
| 非阻塞 + 同步 | `O_NONBLOCK` + 轮询 | 不睡眠，但空转烧 CPU |
| 非阻塞 + 同步（多路复用） | `epoll_wait` 等到就绪再 `read` | 「等」被批量化，拷贝仍同步 |
| 阻塞 + 异步 | `io_uring_wait_cqe`、`aio_suspend` | 异步接口也可以用阻塞方式等**完成事件** |
| 非阻塞 + 异步 | 提交后继续干活，稍后收割 CQE | 真异步的标准形态 |

注意后两行：**异步接口不等于非阻塞调用**。「异步」描述 I/O 语义（谁负责完成），「阻塞」描述这次调用的行为（线程是否让出）。

### 1.3 五种模型的时序

**① 阻塞**：两阶段都挂起。

```mermaid
sequenceDiagram
    participant A as 应用
    participant K as 内核
    A->>K: read(fd, buf, n)
    Note over A: 数据未到 → 睡眠让出 CPU
    K-->>A: 数据到达、DMA 入内核缓冲后，拷入 buf 并返回
```

**② 非阻塞**：第一阶段变轮询，第二阶段仍同步。

```mermaid
sequenceDiagram
    participant A as 应用
    participant K as 内核
    loop 直到成功（忙等）
        A->>K: read（O_NONBLOCK）
        K-->>A: -1 / EAGAIN，立即返回
    end
    A->>K: read(fd, buf, n)
    K-->>A: 拷贝到 buf，返回 n
```

**③ 多路复用**：一次等一批，就绪后逐个读写。

```mermaid
sequenceDiagram
    participant A as 应用
    participant K as 内核（epoll）
    A->>K: epoll_wait(epfd, events, n, -1)
    Note over A: 睡眠，等待任一 fd 就绪
    K-->>A: 返回就绪列表（收包路径已挂好 rdllist）
    A->>K: read(fd, buf, n)
    K-->>A: 拷贝到 buf（这一步仍可能阻塞）
```

**④ 信号驱动**：内核用 `SIGIO` 通知，读写仍由应用发起。

```mermaid
sequenceDiagram
    participant A as 应用
    participant K as 内核
    A->>K: fcntl(fd, O_ASYNC) + F_SETOWN
    Note over A: 继续做别的事
    K-->>A: SIGIO（数据已到内核缓冲）
    A->>K: read(fd, buf, n)
    K-->>A: 拷贝到 buf
```

**⑤ 异步**：提交即返回，内核直接写用户缓冲区，完成后通知。

```mermaid
sequenceDiagram
    participant A as 应用
    participant K as 内核
    A->>K: io_uring_submit（或 aio_read）
    K-->>A: 立即返回（操作已入队）
    Note over A: 继续做别的事
    K-->>A: 数据已拷入用户缓冲，完成事件（CQE / SIGEV）
```

### 1.4 对比表

| 模型 | 第一阶段 | 第二阶段 | 线程挂起 | 同步/异步 | 接口 |
| --- | --- | --- | --- | --- | --- |
| 阻塞 | 睡在 `read` | 应用线程拷贝 | 两阶段都挂 | 同步 | `read`/`recv` |
| 非阻塞 | 轮询 `EAGAIN` | 同步 | 否（忙等烧 CPU） | 同步 | `O_NONBLOCK` |
| 多路复用 | 睡在 `epoll_wait` | 同步 | 只在等待阶段 | 同步 | `select`/`poll`/`epoll` |
| 信号驱动 | 等 `SIGIO` | 同步 | 否 | 同步 | `O_ASYNC` + `SIGIO` |
| 异步 | 不等待 | 内核完成 | 否 | **异步** | AIO、`io_uring` |

三个易错边界：**信号会丢**（标准信号不排队，处理函数必须循环读到 `EAGAIN`，并同时设 `O_ASYNC|O_NONBLOCK`）；**多路复用不是异步**（返回只代表可读，`read` 仍可能阻塞，所以 ET 必须配非阻塞）；**POSIX AIO 在 Linux 上不是内核异步**（glibc 用线程池模拟，`io_submit` 只对 `O_DIRECT` 稳定）。

### 1.5 「异步」在四种语境下的不同含义

| 语境 | 「异步」指什么 | 底层真相 | 边界 |
| --- | --- | --- | --- |
| Node.js | 回调/Promise 不阻塞事件循环 | 网络走 libuv 的 epoll；`fs`、`dns.lookup` 走线程池（线程内仍是阻塞调用） | 线程池默认 4 线程，是文件 I/O 并发上限 |
| Java NIO（Selector） | 非阻塞 + 就绪事件 | JDK 的 `EPollSelectorImpl` 注册 LT，应用自己 `read` | 仍同步；要自己处理粘包与写缓冲 |
| Java NIO2（`AsynchronousSocketChannel`） | 完成回调 | Linux 上通常由线程池模拟 | 线程数即并发上限 |
| Linux AIO（`io_submit`） | 提交即返回 | 只有 `O_DIRECT` 稳定异步，buffered 可能阻塞 | 不支持网络，生态弱 |
| `io_uring` | 提交即返回，完成进 CQ | 内核真异步，buffered 读可交给 io-wq | 版本、安全策略、调试更复杂 |

一句话记忆：**Node 是「事件循环 + 线程池」，Java NIO 是「非阻塞 + 轮询」，内核 AIO 是「只对 O_DIRECT 成立」，io_uring 才是「内核替你做完整件事」**。libuv 细节见 [事件循环：浏览器与 Node 的异步调度](../frontend/javascript/event-loop.md)。

### 1.6 边界与实践

| 选择 | 收益 | 代价 |
| --- | --- | --- |
| 阻塞 I/O | 代码最短，错误处理直观，库全兼容 | 每连接一线程；栈 MB 级，连接一多内存与切换爆炸 |
| 非阻塞轮询 | 无睡眠、无调度 | 空转烧 CPU，延迟与占用直接冲突 |
| 多路复用 | 一线程管大量连接，等待零成本 | 编程模型变状态机；就绪不等于数据够用 |
| 异步 I/O | 提交与完成解耦，可批量流水线 | 完成顺序不定、错误延后、内存生命周期自管 |

**追问：为什么「非阻塞」还要配「多路复用」？** 纯非阻塞只能轮询，N 个连接扫 N 次；多路复用把「哪个 fd 就绪」下沉到内核，应用只在有事件时被唤醒。两者互补，不是替代。

---

## 2. 等待的本质：进程状态、等待队列与一次 read 的路径

### 2.1 结论

所谓「阻塞」，就是进程把自己挂到某个**等待队列**上、置为 `TASK_INTERRUPTIBLE`、调用 `schedule()` 让出 CPU；事件到来时由中断/软中断/另一个线程调用 `wake_up`，把它放回运行队列。I/O 模型的花样，本质是在决定「谁挂到哪个队列、谁来唤醒、一次唤醒几个」。

### 2.2 进程状态与等待队列

| 状态 | 含义 | 与 I/O 的关系 |
| --- | --- | --- |
| `R` | 正在跑或在运行队列 | 可运行，不代表占着 CPU |
| `S`（可中断睡眠） | `TASK_INTERRUPTIBLE` | 等 socket 数据、等 `epoll_wait`；可被信号唤醒 |
| `D`（不可中断睡眠） | `TASK_UNINTERRUPTIBLE` | 等磁盘/内核锁；**`SIGKILL` 也杀不掉**，计入 load average |
| `T` / `Z` | 停止 / 僵尸 | 调试器、父进程未 `wait` |

等待队列的核心结构（`include/linux/wait.h`）：

```c
struct wait_queue_head { spinlock_t lock; struct list_head head; };
struct wait_queue_entry {
    unsigned int flags;            /* WQ_FLAG_EXCLUSIVE 等 */
    wait_queue_func_t func;        /* 唤醒时调用，默认 default_wake_function */
    void *private; struct list_head entry;
};
```

可中断等待的模板：`prepare_to_wait(sk_sleep(sk), &wait, TASK_INTERRUPTIBLE)` → 条件不满足则 `schedule()` → `finish_wait()`。唤醒侧：

```text
wake_up → __wake_up_common → entry->func（default_wake_function）
        → try_to_wake_up → ttwu_do_activate → enqueue_task(rq)
        → 目标在别的 CPU：resched_curr + IPI
```

三个要点：**唤醒上下文**——网络收包在软中断里唤醒，所以 `ep_poll_callback` 不能睡眠；**独占唤醒**——`WQ_FLAG_EXCLUSIVE` 让 `__wake_up_common` 唤醒一个就停，epoll 的 `ep_poll` 就用它；**唤醒不免费**——跨 CPU 要发 IPI，被唤醒任务大概率跑在冷缓存上。

### 2.3 一次 read 的内核路径

**文件读（buffered）**：

```text
read → ksys_read → vfs_read                      fs/read_write.c#vfs_read
  → file->f_op->read_iter → new_sync_read
    → ext4_file_read_iter → generic_file_read_iter
      → filemap_read                             mm/filemap.c#filemap_read
         ├─ 页缓存命中 → copy_folio_to_iter（唯一一次 CPU 拷贝）
         └─ 未命中 → filemap_get_pages → read_pages → a_ops->readahead
            → iomap/mpage → submit_bio → blk-mq → 驱动 → DMA
            → 完成中断 → bio_endio → folio_end_read → 唤醒等待者
```

`vfs_read` 在 6.12 很薄（节选，已核对源码）：

```c
ssize_t vfs_read(struct file *file, char __user *buf, size_t count, loff_t *pos)
{
	ssize_t ret;
	if (!(file->f_mode & FMODE_READ))      return -EBADF;
	if (!(file->f_mode & FMODE_CAN_READ))  return -EINVAL;
	if (unlikely(!access_ok(buf, count)))  return -EFAULT;
	if ((ret = rw_verify_area(READ, file, pos, count))) return ret;
	if (count > MAX_RW_COUNT) count = MAX_RW_COUNT;   /* 0x7ffff000 */
	if (file->f_op->read)      ret = file->f_op->read(file, buf, count, pos);
	else if (file->f_op->read_iter) ret = new_sync_read(file, buf, count, pos);
	else                       ret = -EINVAL;
	...
}
```

两个细节：`MAX_RW_COUNT` 是 `0x7ffff000`（约 2GB−4KB），单次读写有上限；`/proc/<pid>/io` 的 `rchar`/`syscr` 就在这里累加。

**网络读（TCP）**与收包侧：

```text
recv → sock_recvmsg → inet_recvmsg → tcp_recvmsg      net/ipv4/tcp.c#tcp_recvmsg
  ├─ sk_receive_queue 有数据 → skb_copy_datagram_iter（CPU 拷贝）
  └─ 无数据 → sk_wait_data → prepare_to_wait → schedule()

网卡 DMA → RX 环 → 硬中断 → napi_schedule → NET_RX_SOFTIRQ
  → net_rx_action → napi_poll（budget/weight）→ GRO
  → ip_rcv → tcp_v4_rcv → tcp_data_queue → sk_data_ready
  → sock_def_readable → wake_up_interruptible_sync_poll
  → ep_poll_callback → 挂 ep->rdllist 并唤醒 ep->wq
```

这解释了为什么 epoll 不轮询：**就绪状态是收包路径顺手标记的**，`epoll_wait` 只是去取一个已经填好的链表。

### 2.4 上下文切换账本

| 场景 | 特权级切换 | 任务切换 | 说明 |
| --- | --- | --- | --- |
| 页缓存命中，`read` 直接返回 | 2 | 0 | 只有 syscall 进出 |
| 阻塞 `read`，数据未就绪 | 4 | 2 | 睡下让出 + 被唤醒切回 |
| `epoll_wait` 等到 1 个事件再 `read` | 4 ~ 6 | 2 | 等待被「一次等多个 fd」摊薄 |
| `epoll_wait` 立即返回（LT 且一直可读） | 2 / 次 | 0 | 典型的 epoll 空转（10.3） |
| 一次提交 64 个 io_uring 读 | 2 / 批 | 0 ~ 2 | SQPOLL 下提交侧为 0 |
| `strace` 跟踪任意 syscall | +2 | +2 | `ptrace` 停住/放行，延迟严重失真 |

量级参考（与 [总线、IO 与性能度量](../computer-fundamentals/bus-io-and-performance-metrics.md) 一致）：syscall 几百 ns ~ 1µs（受 KPTI 影响），线程切换约 1 ~ 10µs，还要加缓存/TLB 污染。10 万 QPS 下「每请求多一次系统调用」就是实打实的 CPU 百分比。

### 2.5 边界与追问

- **`D` 状态不可中断**：磁盘挂死、NFS 失联时 `kill -9` 无效，只能等超时；排查看 `wchan`、`/proc/<pid>/stack`、`dmesg`。
- **`%iowait` 不是「磁盘慢」**：它是「CPU 空闲且有未完成 I/O」，判断磁盘要看 `iostat -x` 的 `await`/`aqu-sq`；中断合并、GRO、批量收割则是拿延迟换吞吐。
- **追问：为什么网络唤醒在软中断、磁盘完成在硬中断？** 网卡硬中断只负责 `napi_schedule` + 触发软中断，收包与协议处理在 `NET_RX_SOFTIRQ` 批量做，避免中断风暴；磁盘完成中断通常直接 `bio_endio` 唤醒。共同点：唤醒者都在中断上下文，不能睡眠。

---

## 3. select、poll、epoll：从全量扫描到回调驱动

### 3.1 结论

select 的问题不是「慢」，而是三个结构性缺陷：fd 集合是**定长位图**（`FD_SETSIZE`=1024）、每次调用**全量拷贝**、内核**全量扫描**。poll 用数组去掉 1024 限制，拷贝与扫描仍在。epoll 把「注册」与「等待」拆开：`epoll_ctl` 注册一次（红黑树），就绪时回调挂链表，`epoll_wait` 只取链表——**成本与总连接数无关，只与活跃数有关**。

### 3.2 select 与 poll

```c
fd_set rfds; FD_ZERO(&rfds); FD_SET(fd, &rfds);
int n = select(fd + 1, &rfds, NULL, NULL, &tv);   /* 返回后就绪位写回，每轮要重设 */

struct pollfd fds[2] = {{ .fd = sockfd, .events = POLLIN },
                        { .fd = pipefd, .events = POLLIN }};
int n = poll(fds, 2, 1000);                        /* revents 与 events 分离 */
```

| 维度 | select | poll |
| --- | --- | --- |
| 数据结构 | `fd_set` 定长位图，`FD_SETSIZE`=1024 位 | `pollfd` 数组 |
| fd 上限 | 编号必须 < 1024（POSIX 允许返回 `EINVAL`） | `RLIMIT_NOFILE` |
| 每次调用 | 3 个位图拷进内核、原地写回 | 整个数组拷进内核 |
| 内核扫描 | `fs/select.c#do_select` 逐个 `vfs_poll`，O(n) | `fs/select.c#do_poll` → `do_pollfd`，O(n) |

select 的价值在**可移植**与**能等普通 fd**（epoll 不能等普通文件，见 4.4）；fd 少时仍然够用。

### 3.3 epoll：三个系统调用与两个数据结构

内核结构（`fs/eventpoll.c`，v6.12 已核对字段）：`rdllist`（就绪链表）、`rbr`（红黑树，所有被监听 fd）、`ovflist`（向用户态拷贝期间的溢出链）、`wq`（`epoll_wait` 的睡眠点）、`lock`（保护前两者）。

```mermaid
flowchart LR
    subgraph U["用户态"]
        C["epoll_ctl(ADD/MOD/DEL)"]
        W["epoll_wait()"]
    end
    subgraph K["struct eventpoll"]
        RB["rbr：红黑树<br/>节点 epitem"]
        RL["rdllist：就绪链表"]
        WQ["wq：等待队列"]
    end
    C -->|"插入/删除 O(log n)"| RB
    RB -->|"ep_insert → ep_item_poll"| CB["ep_ptable_queue_proc<br/>注册 ep_poll_callback"]
    CB -->|"数据到达时被调用"| RL
    RL -->|"非空则唤醒"| WQ
    RL -->|"ep_send_events 拷出"| W
```

**一次事件的完整生命周期**：

1. `epoll_ctl(ADD)` → `do_epoll_ctl` → `ep_insert`：分配 `epitem` 插入红黑树；`ep_item_poll(epi, &pt, 1)` 间接调用目标文件的 `poll`，把 `ep_ptable_queue_proc` 注册到其等待队列——**从此该 fd 的唤醒回调就是 `ep_poll_callback`**。
2. 数据到达 → `wake_up` → `ep_poll_callback`：若 `epitem` 不在 `rdllist`，`list_add_tail` 并 `wake_up(&ep->wq)`。
3. `epoll_wait` → `do_epoll_wait` → `ep_poll`：`rdllist` 非空直接 `ep_send_events`；否则在 `ep->wq` 独占睡眠，醒来再取。
4. `ep_send_events` 对每个就绪项 `ep_item_poll` 复查：**LT 仍就绪则重挂，ET 不重挂**。

关键：**关注信息只在 `epoll_ctl` 时拷贝一次**，`epoll_wait` 只把就绪事件拷出去——这就是「没有 O(n) 拷贝」的准确含义。

### 3.4 可运行示例：epoll 服务器骨架（ET）

```c
// epoll_server.c —— ET 回显服务器骨架，业务处理留空
// gcc -O2 -Wall -Wextra -o epoll_server epoll_server.c && ./epoll_server 8080
#define _GNU_SOURCE
#include <arpa/inet.h>
#include <errno.h>
#include <fcntl.h>
#include <netinet/in.h>
#include <stdint.h>
#include <stdio.h>
#include <stdlib.h>
#include <sys/epoll.h>
#include <sys/socket.h>
#include <unistd.h>

#define MAX_EVENTS 1024

static void close_conn(int epfd, int fd)
{
    epoll_ctl(epfd, EPOLL_CTL_DEL, fd, NULL);   /* 显式 DEL，不依赖 __fput */
    close(fd);
}

static void on_readable(int epfd, int fd)
{
    char buf[8192];
    for (;;) {                                  /* ET 铁律：读到 EAGAIN */
        ssize_t n = read(fd, buf, sizeof buf);
        if (n > 0) continue;                    /* 业务处理放这里 */
        if (n == 0) { close_conn(epfd, fd); return; }         /* 对端关闭 */
        if (errno == EINTR) continue;
        if (errno == EAGAIN || errno == EWOULDBLOCK) return;  /* 读空了 */
        close_conn(epfd, fd); return;
    }
}

static void on_accept(int epfd, int lfd)
{
    for (;;) {                                  /* 监听 fd 也是 ET，accept 要循环 */
        int cfd = accept4(lfd, NULL, NULL, SOCK_NONBLOCK | SOCK_CLOEXEC);
        if (cfd < 0) {
            if (errno == EAGAIN || errno == EWOULDBLOCK || errno == EINTR) return;
            perror("accept4"); return;
        }
        struct epoll_event ev;
        ev.events = EPOLLIN | EPOLLET | EPOLLRDHUP;
        ev.data.fd = cfd;
        if (epoll_ctl(epfd, EPOLL_CTL_ADD, cfd, &ev) < 0) { perror("epoll_ctl"); close(cfd); }
    }
}

int main(int argc, char **argv)
{
    int port = argc > 1 ? atoi(argv[1]) : 8080;
    int one = 1;

    int lfd = socket(AF_INET, SOCK_STREAM | SOCK_NONBLOCK, 0);
    if (lfd < 0) { perror("socket"); return 1; }
    setsockopt(lfd, SOL_SOCKET, SO_REUSEADDR, &one, sizeof one);
    setsockopt(lfd, SOL_SOCKET, SO_REUSEPORT, &one, sizeof one);  /* 多进程 listen 时分流 */

    struct sockaddr_in addr = {0};
    addr.sin_family = AF_INET;
    addr.sin_addr.s_addr = htonl(INADDR_ANY);
    addr.sin_port = htons((uint16_t)port);
    if (bind(lfd, (struct sockaddr *)&addr, sizeof addr) < 0) { perror("bind"); return 1; }
    if (listen(lfd, 512) < 0) { perror("listen"); return 1; }

    int epfd = epoll_create1(EPOLL_CLOEXEC);
    if (epfd < 0) { perror("epoll_create1"); return 1; }
    struct epoll_event ev;
    ev.events = EPOLLIN | EPOLLET;
    ev.data.fd = lfd;
    if (epoll_ctl(epfd, EPOLL_CTL_ADD, lfd, &ev) < 0) { perror("epoll_ctl"); return 1; }

    struct epoll_event events[MAX_EVENTS];
    for (;;) {
        int n = epoll_wait(epfd, events, MAX_EVENTS, -1);
        if (n < 0) { if (errno == EINTR) continue; perror("epoll_wait"); break; }
        for (int i = 0; i < n; i++) {
            int fd = events[i].data.fd;
            uint32_t what = events[i].events;
            if (fd == lfd) on_accept(epfd, lfd);
            else if (what & (EPOLLERR | EPOLLHUP | EPOLLRDHUP)) close_conn(epfd, fd);
            else if (what & EPOLLIN) on_readable(epfd, fd);
        }
    }
    close(epfd); close(lfd);
    return 0;
}
```

三个可观察点：`SO_REUSEPORT` 让多个 worker 各自 listen 而不用抢锁；`EPOLLERR|EPOLLHUP|EPOLLRDHUP` 先于 `EPOLLIN` 处理；读写都用 `EAGAIN` 作为「本轮结束」信号。缺任何一条，症状都是「连接偶尔卡住、`Recv-Q` 有数据但应用不动」，且没有报错。

### 3.5 三者对比与边界

| 维度 | select | poll | epoll |
| --- | --- | --- | --- |
| 内核结构 | 无（每次传位图） | 无（每次传数组） | 红黑树 + 就绪链表 |
| fd 上限 | 1024（`FD_SETSIZE`） | `RLIMIT_NOFILE` | `RLIMIT_NOFILE`（另受 `fs.epoll.max_user_watches`） |
| 每次拷贝 | 3 个位图全量 | 整个数组 | 仅就绪事件 |
| 就绪检测 | O(n) 扫描 | O(n) 扫描 | O(ready) 取链表 |
| 注册/注销 | 每次重传 | 每次重传 | O(log n) |
| 触发模式 | LT | LT | LT / ET |
| 事件数据 | fd 编号 | `revents` | `data`（fd 或指针，64 位） |
| 可移植性 | POSIX 全平台 | POSIX 全平台 | Linux（BSD 用 kqueue） |

「O(1)」要加限定：**注册/删除 O(log n)，获取就绪 O(ready)，都与总 fd 数无关**；但返回后仍要逐个处理事件，总工作量不可能低于活跃数。代价侧：每个被监听 fd 一个 `epitem` + 红黑树节点 + 等待队列项（十万连接几十 MB 级）；`epoll_ctl` 本身是系统调用，连接频繁建立/销毁时不可忽略；全部 fd 都活跃时与 poll 同阶，还多了回调开销；`fork` 后子进程继承 epfd，父子指向同一个 `eventpoll` 实例、**共享**兴趣列表，两边同时 `epoll_wait` 会抢同一批事件。

**追问：Redis 为什么用 LT？** 单线程、每轮处理完所有就绪 fd，LT 的重复通知不构成负担，反而省掉 ET 的状态机与「读到 EAGAIN」的强制要求。Nginx 用 ET 是为了更高连接数下减少 `epoll_wait` 的重复返回。

---

## 4. epoll 的工程细节：LT/ET、ONESHOT、EXCLUSIVE、惊群与 fd 生命周期

### 4.1 LT 与 ET

| 维度 | LT（默认） | ET（`EPOLLET`） |
| --- | --- | --- |
| 触发条件 | 只要就绪，每次 `epoll_wait` 都报告 | 只在「未就绪 → 就绪」时报告一次 |
| 没读完 | 下次继续返回 | 不再返回，直到新数据到达 |
| fd 要求 | 可阻塞 | **必须 `O_NONBLOCK`** |
| 读法 | 读一次也行 | **必须循环读到 `EAGAIN`** |
| 编程难度 | 低 | 高（读状态机、写队列） |
| 典型 | Redis、JDK NIO Selector | Nginx |

man7 epoll(7) 两句原话值得背："An application that employs the EPOLLET flag should use nonblocking file descriptors to avoid having a blocking read or write starve a task that is handling multiple file descriptors."；"You must consider it ready until the next (nonblocking) read/write yields EAGAIN." man page 自带的反例：pipe 读端 ET，对端写 2KB，`epoll_wait` 返回，只读 1KB；第二次 `epoll_wait` **永久挂住**——「可读」边沿已被消费，剩余 1KB 不会产生新边沿。**ET 一定比 LT 快吗？** 不一定：ET 减少的是 `epoll_wait` 的重复返回，代价是应用自维护状态、循环读写、写缓冲；连接少、每轮能处理完时 LT 更简单也足够快，选 ET 的前提是「连接数很大 + 每轮无法保证处理完」。

### 4.2 EPOLLONESHOT 与 EPOLLEXCLUSIVE

**`EPOLLONESHOT`**（2.6.2）让 fd 报告一次后被禁用，必须 `EPOLL_CTL_MOD` 重新 arm；用于多线程共享一个 epoll 时，保证同一连接同一时刻只有一个线程在处理（否则会出现「线程 A 读到一半、线程 B 把剩下读完」的错乱）。代价是每次处理多一次 `epoll_ctl`。

**两种惊群**：多个进程/线程各自 `epoll_wait` 同一个监听 socket（连接到达全部唤醒，只有一个 accept 成功）；同一 fd 注册到多个 epoll 实例（默认全部收到事件，man7 原文：「The default in this scenario ... is for all epoll file descriptors to receive an event」）。

| 方案 | 机制 | 边界 |
| --- | --- | --- |
| `EPOLLEXCLUSIVE`（内核 4.5+） | 多实例监听同一 fd 时只唤醒一个（或一部分） | 只能用于 `EPOLL_CTL_ADD`；与 `EPOLL_CTL_MOD` 组合报 `EINVAL`；不能监听另一个 epoll fd |
| `SO_REUSEPORT`（3.9+） | 内核按四元组散列到多个 listen socket | 各进程各自 `listen`；扩缩容时分布会变 |
| 单 accepter 分发 | 一个线程 accept 后 `SCM_RIGHTS` 传 fd | 多一次进程间传递 |

允许与 `EPOLLEXCLUSIVE` 组合的只有 `EPOLLIN`、`EPOLLOUT`、`EPOLLWAKEUP`、`EPOLLET`（`EPOLLHUP`/`EPOLLERR` 总是报告），其他值报 `EINVAL`。

### 4.3 fd 生命周期：泄漏、DEL、dup 与 fork

**关闭 fd 会自动摘除，但有前提**：`close` 只减少 `struct file` 引用计数，只有**最后一个**引用释放（`__fput`）时 `eventpoll_release_file()` 才把文件从所有 epoll 实例摘掉。所以 `dup`/`fork` 出来的 fd 还活着时，注册就还在，事件照样触发——这是「fd 泄漏导致 epoll 空转」的常见原因。

忘记 DEL 的后果：fd 已 `close` 但文件被别处引用时，`epitem` 不释放，`epoll_wait` 仍可能返回它；此时 `read` 得到 `EBADF`，若代码只看 `events` 不看返回值，就会陷入「返回 → 读失败 → 再返回」的循环。`fork` 之后子进程继承 epfd，父子指向同一个 `eventpoll` 实例、**共享**兴趣列表：两边同时 `epoll_wait` 会竞争，ET 下事件只唤醒其中一个；fd 也只有在所有引用都关闭后才会从兴趣列表移除（或显式 `EPOLL_CTL_DEL`）。

```bash
ls -l /proc/<pid>/fd | grep eventpoll   # 找 epfd
cat /proc/<pid>/fdinfo/<epfd>           # 每个被监听 fd 一行 tfd:
ls /proc/<pid>/fd | wc -l               # fd 总数趋势
```

### 4.4 为什么 epoll 不能监听普通文件

机制层面：`do_epoll_ctl` 里有 `if (!file_can_poll(fd_file(tf)))`（v6.12 已核对），而 `file_can_poll()` 就是判断 `file->f_op->poll` 是否为空；普通文件（ext4/xfs）没有 `.poll`，所以 `epoll_ctl(ADD)` 直接返回 **`EPERM`**。语义层面：普通文件永远「就绪」——读文件不会阻塞在「等数据」上（页缓存未命中是缺页/块层等待，不是可读性事件），即使支持也只会得到一个永远可读、没有边沿的 fd。正确做法是 io_uring、`io_submit`+`O_DIRECT` 或线程池；`inotify` 等的是「文件变化」，不是「可读」。

---

## 5. Reactor 与 Proactor：四种线程模型与工业实现

**结论**：Reactor 是「就绪通知 + 应用自己读写」，Proactor 是「完成通知 + 内核替你做读写」。epoll 属于 Reactor，io_uring 属于 Proactor。

| 维度 | Reactor | Proactor |
| --- | --- | --- |
| 通知 | fd 可读/可写（readiness） | 操作已完成（completion） |
| 谁执行 I/O | 应用 `read`/`write` | 内核执行，应用只提交 |
| 接口 | `select`/`poll`/`epoll` | IOCP、io_uring、POSIX AIO |
| 编程模型 | 事件循环 + 状态机 | 提交队列 + 完成回调 |
| 错误时机 | 读写时立刻知道 | 完成时才知道 |

| 变体 | 线程模型 | 代表 | 优点 | 代价 |
| --- | --- | --- | --- | --- |
| 单 Reactor 单线程 | 一线程包办 accept/读写/业务 | Redis、Nginx worker | 无锁、调试简单 | 业务阻塞全站阻塞；用不上多核 |
| 单 Reactor 多线程 | Reactor 管 IO，业务丢线程池 | Tomcat NIO（Acceptor + Poller + Executor） | 业务不阻塞 IO | 共享状态要同步；线程池是新手瓶颈 |
| 主从 Reactor | mainReactor accept，subReactor 读写 | Netty（boss/worker） | accept 与 IO 分离，可扩展 | 连接迁移与生命周期复杂 |
| 多 Reactor 多线程 | 每线程独立 epoll + 分片 | Seastar、自研网关 | 无共享、缓存局部性好 | 分片不均、跨核通信、重平衡 |

两个容易说错的点：**Nginx 是「多进程 + 每进程单线程 Reactor」**，不是主从 Reactor——master 只负责 fork/reload/信号，worker 各自 `epoll_wait` 并 accept（`accept_mutex` 或 `SO_REUSEPORT`）；**Tomcat NIO 是「单 Reactor 多线程 + 独立 Acceptor」**——一个 Acceptor 线程 accept，一个 Poller 线程跑 Selector，读到数据交给 Executor。

| 协程方案 | 挂起什么 | 底层 | 说明 |
| --- | --- | --- | --- |
| Go goroutine | 用户态协程 | netpoller（epoll/kqueue）+ `gopark/goready` | 阻塞式写法，M:N 调度 |
| Java 虚拟线程 | 虚拟线程 | 载体线程 + `Poller`/epoll | socket 读阻塞时归还载体线程；同步阻塞（JDBC、`synchronized`）仍会 pin |

它们没改变内核语义：**epoll 仍是就绪通知**，只是「等待 → 挂起 → 事件到达 → 恢复」被运行时封装。细节见 [虚拟线程与结构化并发](../backend/java/concurrency/virtual-threads.md)。

**追问：Netty 属于哪种 Reactor？** 主从 Reactor 多线程：boss group 的 `NioEventLoop` 只处理 `OP_ACCEPT`，把 `SocketChannel` 注册到 worker group 的某个 `NioEventLoop`；每个 EventLoop 一个线程 + 一个 Selector，串行处理该线程上所有 channel 的 IO 与任务，避免并发写同一连接。**Redis 单线程为什么快？** 请求短、内存操作、无锁、无切换，瓶颈在网络与内存带宽；6.0+ 的 IO 线程只分担读写与协议解析，命令执行仍单线程（见 [Redis 事件循环与 IO 线程](../redis/event-loop-and-io-threads.md)）。

---

## 6. 零拷贝：四次拷贝是怎么变成零次 CPU 拷贝的

### 6.1 结论：三条路径与拷贝账本

传统 `read + write` 把文件发给网络要 **4 次拷贝**（2 DMA + 2 CPU）和 **4 次特权级切换**；其中两次 CPU 拷贝纯属浪费——数据只是路过用户态。`sendfile` 让数据不出内核，CPU 拷贝降到 1 次（网卡支持 scatter-gather 时 0 次）、切换降到 2 次。**「零拷贝」的准确含义是零次 CPU 参与的数据拷贝**，DMA 拷贝与系统调用仍在。计数口径要说清：把一次系统调用进出算 1 次上下文切换时，read+write 是 2 次；按用户/内核特权级切换逐次计数则是 4 次，两种说法都对。

```mermaid
flowchart LR
    subgraph P1["read + write：4 拷贝 / 4 切换"]
        direction LR
        D1["磁盘"] -->|DMA| C1["页缓存"] -->|"CPU"| U1["用户缓冲"] -->|"CPU"| S1["socket 缓冲"] -->|DMA| N1["网卡"]
    end
    subgraph P2["mmap + write：3 拷贝 / 4 切换"]
        direction LR
        D2["磁盘"] -->|DMA| C2["页缓存（已映射）"] -->|"CPU"| S2["socket 缓冲"] -->|DMA| N2["网卡"]
    end
    subgraph P3["sendfile + SG：0 CPU 拷贝 / 2 切换"]
        direction LR
        D3["磁盘"] -->|DMA| C3["页缓存"] -.->|"只传描述符"| S3["socket 缓冲"]
        C3 -->|"DMA gather"| N3["网卡"]
    end
```

| 路径 | CPU 拷贝 | DMA 拷贝 | 切换 | 系统调用 | 适用 |
| --- | --- | --- | --- | --- | --- |
| read + write | 2 | 2 | 4 | 2 | 需要在用户态处理 |
| mmap + write | 1 | 2 | 4（`mmap` 可一次建立） | 2 | 要原地改、随机访问 |
| sendfile | 1 | 2 | 2 | 1 | 文件 → socket 原样转发 |
| sendfile + SG | 0 | 2 | 2 | 1 | 同上，网卡支持 gather |
| splice | 0 | 2 | 4 | 2 | 经 pipe 转发任意两个 fd |

### 6.2 mmap + write 与 sendfile

`mmap` 把文件页映射进用户地址空间，`write` 直接从映射区拷到 socket：3 次拷贝、4 次切换；优点是用户态可直接改页缓存、随机访问方便；代价是缺页中断、TLB 压力、文件被 `truncate` 后访问触发 `SIGBUS`、大文件 unmap 成本高。Kafka 只用 mmap 映射索引、数据走 sendfile，原因见 [Kafka 为什么快：高性能原理与零拷贝](../kafka/high-performance-and-zero-copy.md) 4.4 节。

`sendfile(sockfd, filefd, &off, count)` 的内核路径（v6.12 已核对）：

```text
sendfile → SYSCALL_DEFINE4(sendfile)            fs/read_write.c
  → do_sendfile                                 fs/read_write.c#do_sendfile
     ├─ 校验 in: FMODE_READ；out: FMODE_WRITE
     ├─ out 不是 pipe → do_splice_direct        fs/splice.c#do_splice_direct
     │    → do_splice → out->f_op->splice_write
     │       → socket 侧 iter_file_splice_write
     │          → 页缓存页直接挂进 skb 的 frags
     └─ out 是 pipe（5.12+）→ splice_file_to_pipe
```

精确边界（均来自 man7 sendfile(2)）：**单次最多 `0x7ffff000` 字节**；**`in_fd` 必须是支持 mmap 类操作的文件，不能是 socket**（所以不能 socket→socket）；`out_fd` 在 **2.6.33 之后可以是任意文件**；**5.12 起 out 是 pipe 时退化为 splice**；调用方必须保证传输区间在接收端消费完前不被修改。**DMA scatter-gather**：网卡支持 SG 时，内核不必把页缓存拷进连续 socket 缓冲，只需把「页地址 + 偏移 + 长度」描述符追加到 skb，由网卡 DMA 引擎直接 gather——这是「0 CPU 拷贝」的物理基础；代价是数据需按页对齐，一块数据可能跨多个不连续页。

### 6.3 splice、MSG_ZEROCOPY 与注册缓冲

`splice(fd_in, NULL, fd_out, NULL, len, flags)` 要求**至少一端是 pipe**，在 pipe 缓冲区传递页引用（`pipe_buffer`）而非副本：0 次 CPU 拷贝、2 次系统调用、4 次切换；每个 pipe 默认 16 页（64KB），可用 `fcntl(F_SETPIPE_SZ)` 调大，上限 `/proc/sys/fs/pipe-max-size`（默认 1MB）。`tee` 复制 pipe 内容不消费，`vmsplice` 把用户页映射进 pipe。

**MSG_ZEROCOPY**（4.14+，TCP/UDP）：

```c
setsockopt(fd, SOL_SOCKET, SO_ZEROCOPY, &one, sizeof(one));
send(fd, buf, len, MSG_ZEROCOPY);        /* 内核直接 DMA 用户缓冲区 */
recvmsg(fd, &msg, MSG_ERRQUEUE);         /* ee_origin == SO_EE_ORIGIN_ZEROCOPY 回收完成/失败 */
```

省掉「用户缓冲 → socket 缓冲」这一次 CPU 拷贝，代价是内核要 **pin 住用户页**直到发送完成（内存不可回收、受锁定内存限制），小包收益为负（官方建议约 10KB 以上），且 `send` 成功不代表发送成功，错误要异步回收；只优化发送侧，接收侧仍拷贝。

**io_uring 注册缓冲/文件**：`io_uring_register_buffers()` 一次 pin 住缓冲区，`read_fixed`/`write_fixed` 不再 `get_user_pages`；`io_uring_register_files()` 一次 `fget`，之后用固定文件索引。这不是零拷贝本身，但把每 I/O 固定开销压到接近零——批量场景收益比零拷贝更直接。

### 6.4 适用条件与代价

| 条件 | 说明 |
| --- | --- |
| 不需要在用户态看/改数据 | 加密、压缩、改协议头、内容审计一旦发生，数据必须进用户态，零拷贝失效 |
| 数据在页缓存或磁盘 | 冷读仍要 DMA，省的是 CPU 拷贝；数据本就在用户态时只能 MSG_ZEROCOPY |
| 目标 fd 支持对应操作 | sendfile 的 `in_fd` 不是 socket；splice 一端是 pipe；`out_fd` 要有 `splice_write` |
| 数据块足够大 | 小包时系统调用、描述符、完成通知的固定开销占比高，可能更慢；错误也只能在完成时才知道 |

| 代价 | 说明 |
| --- | --- |
| 页 pinning | MSG_ZEROCOPY/注册缓冲锁定用户页，受 `RLIMIT_MEMLOCK`、cgroup 内存限制约束 |
| 数据竞争 | 数据被 DMA 直接读走，发送完成前改写缓冲会发出「撕裂」数据 |
| 错误处理 | `EAGAIN`、短写、错误队列都比普通 `write` 复杂 |
| 可观测性 | 数据不经过用户态，uprobe/应用日志看不到内容 |
| TLS 失效 | 用户态 TLS 必须加密；内核 kTLS（4.13+，`TCP_ULP="tls"`）可让 sendfile 复活 |

### 6.5 可运行示例：sendfile 与 mmap 对比

```c
// zc_copy.c —— 默认 sendfile，-m 走 mmap + write
// gcc -O2 -Wall -Wextra -o zc_copy zc_copy.c
#define _GNU_SOURCE
#include <fcntl.h>
#include <stdio.h>
#include <string.h>
#include <sys/mman.h>
#include <sys/sendfile.h>
#include <sys/stat.h>
#include <time.h>
#include <unistd.h>

static double now_ms(void)
{
    struct timespec ts;
    clock_gettime(CLOCK_MONOTONIC, &ts);
    return ts.tv_sec * 1000.0 + ts.tv_nsec / 1e6;
}

int main(int argc, char **argv)
{
    if (argc < 2) { fprintf(stderr, "usage: %s <file> [-m]\n", argv[0]); return 1; }
    int use_mmap = argc > 2 && strcmp(argv[2], "-m") == 0;
    int in = open(argv[1], O_RDONLY);
    if (in < 0) { perror("open"); return 1; }
    struct stat st;
    if (fstat(in, &st) < 0) { perror("fstat"); return 1; }

    double t0 = now_ms();
    if (!use_mmap) {
        off_t off = 0, left = st.st_size;
        while (left > 0) {                       /* 单次上限 0x7ffff000 */
            ssize_t n = sendfile(STDOUT_FILENO, in, &off, (size_t)left);
            if (n <= 0) { if (n < 0) perror("sendfile"); break; }
            left -= n;
        }
    } else {
        char *p = mmap(NULL, (size_t)st.st_size, PROT_READ, MAP_PRIVATE, in, 0);
        if (p == MAP_FAILED) { perror("mmap"); return 1; }
        for (off_t done = 0; done < st.st_size; ) {
            ssize_t n = write(STDOUT_FILENO, p + done, (size_t)(st.st_size - done));
            if (n <= 0) { perror("write"); break; }
            done += n;
        }
        munmap(p, (size_t)st.st_size);
    }
    fprintf(stderr, "%s: %.2f ms, %lld bytes\n", use_mmap ? "mmap+write" : "sendfile",
            now_ms() - t0, (long long)st.st_size);
    close(in);
    return 0;
}
```

```bash
dd if=/dev/urandom of=/tmp/big.bin bs=1M count=512
./zc_copy /tmp/big.bin    > /dev/null
./zc_copy /tmp/big.bin -m > /dev/null
```

文件已在页缓存时两者差距不大（都是 1 次 CPU 拷贝）；sendfile 的优势是不建立映射、不占用户地址空间、冷读缺页更少，差异在 socket 输出 + 高并发时更明显。别把单次毫秒数当普适结论。

**追问：sendfile 和 mmap+write 都是 3 次拷贝，为什么 Web 服务器更爱 sendfile？** sendfile 不建立用户态映射，省掉缺页与 TLB 开销，也不会因文件被截断触发 `SIGBUS`；mmap 的优势是「要改数据」或「随机访问」，纯转发用不上。

---

## 7. io_uring：把系统调用变成环形队列

### 7.1 结论：环结构

io_uring 用一对**用户态与内核共享的环形队列**（SQ 提交、CQ 完成）替代「每次 I/O 一次系统调用」：应用把请求写进 SQ，内核异步执行后把结果写进 CQ。它同时具备 epoll 没有的三个能力：**能对普通文件异步 I/O**、**一次系统调用提交/收割一批**、**注册文件/缓冲区消除每次操作的固定开销**。

```mermaid
flowchart LR
    subgraph U["用户态（mmap 共享内存）"]
        SQ["SQ head/tail：应用推进 tail"]
        SQE["SQE 数组（IORING_OFF_SQES）"]
        CQ["CQ head/tail：应用读 tail、推进 head"]
        CQE["CQE 数组（IORING_OFF_CQ_RING）"]
    end
    subgraph K["内核"]
        SUB["io_submit_sqes 消费 SQE"]
        WORK["异步执行：块层 / 协议栈 / io-wq"]
        FIN["填 CQE，推进 CQ tail"]
    end
    SQ --> SUB
    SQE --> SUB
    SUB --> WORK --> FIN --> CQE
    CQ -->|"io_uring_enter / io_cqring_wait"| FIN
```

`io_uring_setup(entries, &params)` 返回 fd，随后 `mmap` 出 SQ 环、CQ 环、SQE 数组（5.4 起 SQ/CQ 可一次 mmap，`IORING_FEAT_SINGLE_MMAP`）。应用填 SQE、递增 `tail`（release 语义），内核从 `head` 消费；内核填 CQE、递增 `tail`，应用从 `head` 消费；索引用 `tail & ring_mask`，屏障用 `io_uring_smp_store_release`/`load_acquire`；每个 SQE 有 `user_data`，完成时原样带回。

**默认一个 SQE 对应一个 CQE**（man7 io_uring(7)："The kernel places exactly one matching CQE in the CQ for every SQE you submit"），例外是多 shot（`IORING_CQE_F_MORE`）与 `IOSQE_CQE_SKIP_SUCCESS`。

### 7.2 提交、收割与 SQPOLL

```text
应用：填 SQE → tail++ → io_uring_enter(fd, to_submit, min_complete, IORING_ENTER_GETEVENTS)
内核：io_submit_sqes 消费 → 执行（或交 io-wq）→ 填 CQE → 唤醒
应用：读 CQ tail → 处理 CQE → head++ → io_uring_cqe_seen()
```

`io_uring_enter` 一次可同时提交 `to_submit` 个、等待 `min_complete` 个完成，把「每请求 2 次系统调用」压成「每批 2 次」。**SQPOLL**（`IORING_SETUP_SQPOLL`）让内核起专用线程轮询 SQ，应用写完 tail 即可，**提交侧 0 次系统调用**：5.11 之前要求先注册文件，否则 `EBADF`；5.11 起不再强制，非 root 需 `CAP_SYS_NICE`；5.13 起普通用户可用；线程空闲后会睡，需 `IORING_ENTER_SQ_WAKEUP` 唤醒。代价是常驻内核线程吃一个核。

### 7.3 注册机制与链式操作

| 机制 | 解决的问题 | 接口 |
| --- | --- | --- |
| 注册文件 | 每次 `fget`/`fput` 查表与原子引用计数 | `io_uring_register_files()` + `IOSQE_FIXED_FILE` |
| 注册缓冲区 | 每次读写 `get_user_pages` / pin 页 | `io_uring_register_buffers()` + `read_fixed` |
| 提供缓冲环 | 一次注册一组 buffer，由内核挑（收包） | `IORING_REGISTER_PBUF_RING`（5.19+）+ `IOSQE_BUFFER_SELECT`；多 shot 完成用 `IORING_CQE_F_MORE` |

**链式操作**：`IOSQE_IO_LINK` 把 SQE 串成链，前一个成功才执行下一个，任一失败则后续取消（`res = -ECANCELED`）。典型用法 `openat → read → write → close` 一条链，一次 enter 完成复制。链是「顺序」不是「原子」，中间失败会留下已完成的部分。

### 7.4 liburing 示例

```c
// io_uring_cat.c —— 用 io_uring 读文件写到 stdout
// gcc -O2 -Wall -Wextra -o io_uring_cat io_uring_cat.c -luring
#include <fcntl.h>
#include <liburing.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <unistd.h>

#define BUF_SIZE (1 << 20)

int main(int argc, char **argv)
{
    if (argc != 2) { fprintf(stderr, "usage: %s <file>\n", argv[0]); return 1; }
    int fd = open(argv[1], O_RDONLY);
    char *buf = malloc(BUF_SIZE);
    struct io_uring ring;
    int ret = io_uring_queue_init(8, &ring, 0);
    if (fd < 0 || !buf || ret < 0) { fprintf(stderr, "init failed\n"); return 1; }

    off_t off = 0;
    for (;;) {
        struct io_uring_sqe *sqe = io_uring_get_sqe(&ring);
        io_uring_prep_read(sqe, fd, buf, BUF_SIZE, off);
        sqe->user_data = (unsigned long)off;
        if ((ret = io_uring_submit(&ring)) < 0) { fprintf(stderr, "submit: %s\n", strerror(-ret)); break; }

        struct io_uring_cqe *cqe;
        if ((ret = io_uring_wait_cqe(&ring, &cqe)) < 0) { fprintf(stderr, "wait: %s\n", strerror(-ret)); break; }
        if (cqe->res < 0) { fprintf(stderr, "read: %s\n", strerror(-cqe->res)); io_uring_cqe_seen(&ring, cqe); break; }
        if (cqe->res == 0) { io_uring_cqe_seen(&ring, cqe); break; }   /* EOF */
        if (write(STDOUT_FILENO, buf, (size_t)cqe->res) != cqe->res) { perror("write"); io_uring_cqe_seen(&ring, cqe); break; }
        off += cqe->res;
        io_uring_cqe_seen(&ring, cqe);
    }
    io_uring_queue_exit(&ring);
    free(buf); close(fd);
    return 0;
}
```

这是「一提交、一等」，并未体现批量优势。真实高性能程序会一次取多个 SQE、一次 `submit`、循环 `peek_batch_cqe` 收割，并配合注册缓冲、多 shot `recv`、`IOSQE_IO_LINK`。

### 7.5 与 epoll 的定位差异

| 维度 | epoll | io_uring |
| --- | --- | --- |
| 通知语义 | 就绪（可读/可写） | 完成（结果在 CQE） |
| 谁执行 I/O | 应用 `read`/`write` | 内核执行 SQE |
| 系统调用 | 每次 `epoll_wait` + 每次读写 | 批量 `enter`；SQPOLL 下提交 0 次 |
| 普通文件 | 不支持（`EPERM`） | 支持，buffered 也可（io-wq） |
| 注册机制 | 只有 fd | fd + 缓冲区 + 缓冲区环 |
| 成熟度 | 20 余年，语义稳定 | 5.1 引入，6.x 才较完整 |

一句话：**epoll 优化「等」，io_uring 优化「做」**。网络场景两者可并存（io_uring 也有 `IORING_OP_POLL_ADD`、多 shot accept），但生态与调试成熟度仍是 epoll 占优。

### 7.6 版本演进与边界

| 版本 | 能力 |
| --- | --- |
| 5.1 | io_uring 引入：setup/enter/register + 基础读写 |
| 5.4 | `IORING_FEAT_SINGLE_MMAP`：SQ/CQ 一次 mmap |
| 5.11 | SQPOLL 不再强制注册文件；非 root 需 `CAP_SYS_NICE` |
| 5.13 | SQPOLL 普通用户可用 |
| 5.19 | 多 shot accept、`IORING_OP_URING_CMD`、pbuf ring、SQE128/CQE32 |
| 6.0 | `IORING_SETUP_SINGLE_ISSUER`、多 shot recv（`IORING_RECV_MULTISHOT`）、`IORING_OP_SEND_ZC` |
| 6.1 | `IORING_SETUP_DEFER_TASKRUN` |
| 6.5 | `IORING_SETUP_NO_MMAP`、`REGISTERED_FD_ONLY` |
| 6.6 | `IORING_SETUP_NO_SQARRAY`、`kernel.io_uring_disabled` |

- **版本碎片化**：5.10/5.15 LTS 能力缺失、回移植不一致；查 `IORING_FEAT_*`，别猜版本。
- **安全策略**：容器 seccomp 常禁 `io_uring_setup`；6.6 起有 `kernel.io_uring_disabled`，部分发行版/托管环境默认关闭；`strace` 只看到 `io_uring_enter`，要看具体操作需 `bpftrace` 的 `io_uring:*` tracepoint。
- **完成顺序与内存生命周期**：按提交顺序「尝试」，完成顺序不保证，依赖顺序必须 `IOSQE_IO_LINK` 或应用层编号；SQE 指针在提交后到完成前必须有效（SQPOLL 下直到完成），提前释放会写坏内存。
- **单次收益有限**：每操作仍有几百 ns 环操作与完成开销，小 IO 高并发未必胜过 epoll + 线程池。

**追问：io_uring 能取代 epoll 吗？** 能力上可以，工程上不会一刀切：epoll 语义简单、调试成熟、所有内核都支持；io_uring 优势在批量与文件 I/O，网络小包未必更快。两者会长期共存。

---

## 8. 与网络栈的衔接：socket 缓冲、NAPI、backlog 与 TIME_WAIT

**结论**：epoll 的「就绪」不是凭空产生的，它是收包路径的最后一环；而「连不上/丢连接」往往不在 epoll，而在 accept 队列、SYN 队列、socket 缓冲、TIME_WAIT 这四处。

| 缓冲 | 位置 | 调参 | 说明 |
| --- | --- | --- | --- |
| 接收 `sk_rcvbuf` | 内核 | `net.ipv4.tcp_rmem`、`SO_RCVBUF` | 太小导致窗口缩小、吞吐上不去 |
| 发送 `sk_sndbuf` | 内核 | `net.ipv4.tcp_wmem`、`SO_SNDBUF` | 决定能压多少未确认数据 |
| 应用缓冲 | 用户态 | 自己管 | 与内核缓冲构成双缓冲，数据要拷两次 |

```mermaid
flowchart LR
    NIC["网卡 RX 环"] -->|"DMA"| MEM["sk_buff"]
    NIC -->|"硬中断"| IRQ["napi_schedule"]
    IRQ -->|"NET_RX_SOFTIRQ"| SOFT["net_rx_action → napi_poll<br/>budget/weight"]
    SOFT --> GRO["GRO 合并"]
    GRO --> TCP["ip_rcv → tcp_v4_rcv → tcp_data_queue"]
    TCP --> RD["sk_data_ready → sock_def_readable"]
    RD --> EP["ep_poll_callback → rdllist + 唤醒"]
```

硬中断只做 `napi_schedule`，收包在软中断批量做；`netdev_budget`（默认 300 包）、设备 `weight`（默认 64）限制一轮处理量，防止饿死其他软中断；GRO 合并同流小包；RPS/RSS 把流散列到多核。

**两级队列**：SYN 队列存半连接（上限 `tcp_max_syn_backlog`），accept 队列存已完成握手、等应用 `accept` 的连接（上限取 `listen(fd, backlog)` 与 `net.core.somaxconn` 的较小值）。溢出时内核默认丢掉握手完成的 ACK（客户端重传），`tcp_abort_on_overflow=1` 时回 RST。`ss -lnt` 对监听 socket 的 `Recv-Q` 是**当前 accept 队列长度**、`Send-Q` 是 **backlog 上限**。内核 5.4 起 `somaxconn` 默认从 128 提高到 4096，但应用仍要传够 backlog。

**TIME_WAIT**：主动关闭方进入，持续 2×MSL（Linux 为 60 秒），保证最后一个 ACK 可重传、旧报文消亡。短连接多会堆积占端口；`tcp_tw_reuse=1` 只对主动发起连接且开时间戳有效，`tcp_tw_recycle` 在 4.12 已移除（NAT 下会误杀）。服务端应优先长连接/连接池。状态机见 [TCP 握手与状态机](../network/tcp-handshake-and-state-machine.md)，工具与参数见 [网络排查与调优](../network/network-troubleshooting-and-tuning.md)。

**追问：`ss -lnt` 的 `Recv-Q` 很大说明什么？** accept 队列积压，应用 `accept` 跟不上建连；常见原因是 accept 线程被业务阻塞，或 ET 下 accept 没循环到 `EAGAIN`。

---

## 9. 边界与选型：C10K/C10M 与「异步不等于更快」

| 场景 | 推荐 | 理由 |
| --- | --- | --- |
| 大量长连接、低活跃（IM、推送、网关） | epoll（LT/ET）+ 线程池/协程 | 每连接内存小，事件驱动摊薄等待 |
| 高 IOPS 存储、数据库、消息队列 | io_uring + 注册缓冲/文件 | 批量提交、buffered 异步、固定开销低 |
| 低并发、依赖同步 API（JDBC、文件库） | 线程池阻塞 I/O 或虚拟线程 | 代码简单、错误处理直观、生态兼容 |
| 静态文件/大文件分发 | sendfile（+ kTLS） | 零 CPU 拷贝，数据不进用户态 |
| 代理/转发 | epoll + splice/sendfile | 应用不碰数据，背压由 socket 缓冲承担 |

**C10K**（Dan Kegel，1999）：单机 1 万并发。核心结论是「不要一连接一线程」，用事件驱动 + 非阻塞 I/O + 应用层缓冲。**C10M**（Robert Graham，2013）：单机千万连接/千万 PPS，内核协议栈本身成为瓶颈，需要 DPDK 内核旁路、用户态 TCP/IP、批量收包、NUMA 绑核、RSS/RPS，甚至多机分散。分水岭不是「epoll 快不快」，而是**每连接内存、每包 CPU 周期、中断分布**：10 万连接用 epoll 很轻松，1000 万连接光 `struct sock` + 缓冲 + 应用状态就是几十 GB。

| 误区 | 事实 |
| --- | --- |
| 异步 = 高吞吐 | 省的是等待占用的线程，吞吐还取决于 CPU、内存带宽、下游 |
| 异步 = 低延迟 | 批量提交/收割、GRO、中断合并都会增加单请求延迟 |
| 非阻塞 = 不耗 CPU | 轮询式非阻塞纯烧 CPU，事件驱动才省 |
| 零拷贝 = 一定更快 | 小数据块开销占比高，可能更慢；TLS 下直接失效；低并发同步依赖多时，线程池的总拥有成本往往更低 |

判断顺序：**先量瓶颈**（CPU、内存带宽、磁盘 IOPS、网络 PPS、锁竞争），再决定换模型、加批处理还是加机器。I/O 模型只解决「等」的效率，解决不了「算」和「带宽」。

---

## 10. 排查：工具、指标与三个真实故障形态

### 10.1 工具表

| 目的 | 命令 | 看什么 |
| --- | --- | --- |
| 连接汇总 | `ss -s` | 总连接、estab、timewait、orphan |
| 监听队列 | `ss -lnt` | `Recv-Q`（当前 accept 队列）/`Send-Q`（backlog） |
| 单连接 | `ss -tinp` | `rtt`、`cwnd`、`retrans`、`unacked`、`rcv_space` |
| socket 内存 | `ss -m`、`/proc/net/sockstat` | `skmem`、`TCP: inuse/tw/alloc/mem` |
| 系统调用 | `strace -c -f -p PID`、`perf trace -s -p PID` | 次数/耗时（strace 会放大开销） |
| epoll 注册了谁 | `cat /proc/PID/fdinfo/<epfd>` | `tfd:` 列表 |
| fd 泄漏 | `ls /proc/PID/fd \| wc -l`、`lsof -p PID` | 数量趋势与指向 |
| 内核栈 | `cat /proc/PID/stack`、`perf record -g` | 卡在哪个内核函数 |

```bash
# read 延迟分布（生产可用，开销远小于 strace）
bpftrace -e '
tracepoint:syscalls:sys_enter_read { @start[tid] = nsecs; }
tracepoint:syscalls:sys_exit_read /@start[tid]/ {
    @us = hist((nsecs - @start[tid]) / 1000); delete(@start[tid]);
}'
# epoll_wait 每次返回的事件数：一眼看出空转还是忙
bpftrace -e 'tracepoint:syscalls:sys_exit_epoll_wait /args->ret >= 0/ { @n = hist(args->ret); }'
```

### 10.2 案例一：大量 CLOSE_WAIT

**现象**：`ss -s` 的 `closed` 持续上涨，`ss -tan state close-wait | wc -l` 几千，fd 最终耗尽。**机制**：对端发 FIN，内核回 ACK 并进入 `CLOSE_WAIT`，等**应用调用 `close()`** 才进入 `LAST_ACK`。所以 CLOSE_WAIT 堆积 = 应用没关连接，**不是内核参数问题**（调 `tcp_fin_timeout`、`tcp_max_orphans` 都无效）。

| 根因 | 表现 |
| --- | --- |
| 读循环没处理 `read() == 0` | 对端关闭后仍阻塞/空转，永不 `close` |
| 连接池借出未归还 | 池满后新请求排队，旧连接一直 CLOSE_WAIT |
| 业务线程卡死 | 连接对象被持有，`close` 永不执行；异常路径漏关同属此类 |

**定位**：`ss -tanp state close-wait` 找 pid，`lsof -p` 看远端，结合 `jstack`/`gdb` 看栈。**修复**：EOF 时关闭（RAII/try-with-resources/defer）、空闲超时、池化连接加借还审计。

### 10.3 案例二：epoll 空转（CPU 100%）

**现象**：CPU 打满，`strace -c` 显示 `epoll_wait` 次数极高且每次立即返回，QPS 却不高。

| 原因 | 说明 |
| --- | --- |
| LT 下注册了 `EPOLLOUT` 但从不写 | socket 一直可写，每轮都返回 |
| LT 下 fd 一直可读但应用不读 | 数据积压，水平触发持续报告 |
| `EPOLLERR`/`EPOLLHUP` 未处理 | 错误事件被反复返回 |
| ET 下漏读导致反复 `EPOLL_CTL_MOD` | 每次 MOD 重新 arm，制造新事件 |
| 监听 fd 用 ET 但 accept 没循环 | 不空转，但队列里的连接不被 accept |

**定位**：`perf top -p PID` 看 `ep_poll`/`ep_send_events` 占比；bpftrace 看 `epoll_wait` 返回事件数；代码搜 `EPOLLOUT` 注册点。**修复**：只在写不出去时注册 `EPOLLOUT`，写完立即摘掉；错误/挂断优先处理并关闭；ET 按 3.4 的三条循环（读、写、accept）写。

### 10.4 案例三：ET 丢事件

**现象**：连接偶发卡住，`ss -tin` 显示 `Recv-Q > 0`，但应用无日志、CPU 也不高。**机制**：ET 只在「未就绪 → 就绪」报一次；应用只 `read` 了一次（或读固定长度就停），剩余数据留在内核缓冲，没有新数据就没有新边沿，于是永不唤醒。**定位**：对比 `Recv-Q` 与应用「最后处理到的字节数」；bpftrace 统计该 fd 的 `read` 返回值，长期停在固定值即可确认。**修复**：读到 `EAGAIN`、fd 非阻塞、accept 循环、写侧维护用户态发送队列与 `EPOLLOUT`。

---

## 11. 高频追问集

**Q1：五种 I/O 模型哪些是同步的？** 前四种（阻塞、非阻塞、多路复用、信号驱动）都是同步——都要应用自己把数据从内核拷到用户态；只有 AIO/io_uring 是异步。判据是 POSIX：函数返回时 I/O 是否已完成。

**Q2：阻塞/非阻塞与同步/异步的区别？** 前者描述「调用是否让出线程」，后者描述「I/O 是否在返回前完成」。可组合：`io_uring_wait_cqe` 是「阻塞的异步调用」，`O_NONBLOCK` 轮询是「非阻塞的同步调用」。

**Q3：一次阻塞 read 发生了几次上下文切换？** 数据就绪：2 次特权级切换、0 次任务切换；未就绪：4 次特权级切换、2 次任务切换（睡下、被唤醒）。说「上下文切换」要区分这两类，否则会和系统调用开销混为一谈。

**Q4：select 为什么有 1024 限制？** `fd_set` 是定长位图，glibc 的 `FD_SETSIZE` 是 1024 位，fd 编号超过 1023 放不进去。poll 用数组解决，但仍有全量拷贝与 O(n) 扫描。

**Q5：epoll 为什么快？「O(1)」准确吗？** 快在三点：注册一次（不每次拷贝全量集合）、回调驱动（就绪挂链表，不扫描）、只返回就绪项。准确说法是注册/删除 O(log n)、获取就绪 O(ready)，与总 fd 数无关；不是「任何操作 O(1)」。

**Q6：LT 和 ET 怎么选？** 连接数不大、每轮能处理完选 LT（简单、不易错）；连接数很大、要减少重复返回选 ET，但必须非阻塞 + 循环读到 EAGAIN + 处理写缓冲。Redis 用 LT、Nginx 用 ET 是两个方向的代表。

**Q7：ET 为什么必须非阻塞 + 读到 EAGAIN？** ET 只报一次边沿；阻塞读会把整个事件循环卡在这个 fd 上；只读一部分则剩余数据不再触发边沿，连接静默挂死。man7 的原话：「在下一次非阻塞读写返回 EAGAIN 之前，都必须认为它还是就绪的」。

**Q8：epoll 能监听普通文件吗？** 不能。`do_epoll_ctl` 检查 `file_can_poll()`，普通文件没有 `.poll`，返回 `EPERM`；语义上文件永远就绪，也没有边沿。文件异步 I/O 用 io_uring 或线程池。

**Q9：EPOLLONESHOT 和 EPOLLEXCLUSIVE 各解决什么？** ONESHOT 让 fd 报告一次后 disarm，防多线程同时处理同一连接，处理完 `EPOLL_CTL_MOD` 重装；EXCLUSIVE 让多个 epoll 实例监听同一 fd 时只唤醒一个，解决 accept 惊群，只能用于 `EPOLL_CTL_ADD`。

**Q10：Reactor 和 Proactor 的区别？Netty 是哪种？** Reactor 是就绪通知、应用自己读写；Proactor 是完成通知、内核执行 I/O。Netty 是主从 Reactor 多线程（boss/worker），底层是 epoll 就绪事件；io_uring/IOCP 才是 Proactor。

**Q11：零拷贝有哪几种？各自省了什么？** `mmap+write` 省一次 CPU 拷贝（3 次拷贝）；`sendfile` 省两次用户态往返（3 拷贝、1 CPU、2 切换）；`sendfile`+DMA gather 把 CPU 拷贝降到 0；`splice` 经 pipe 传页引用，0 CPU 拷贝但 2 次系统调用；`MSG_ZEROCOPY` 省发送侧拷贝但 pin 页；io_uring 注册缓冲省的是 pin/查表开销。

**Q12：sendfile 什么时候失效？** 需要用户态处理数据时（TLS、压缩、改协议头）失效；`in_fd` 是 socket 时不能用；5.12 起 out 是 pipe 退化为 splice；单次最多 `0x7ffff000`；传输区间在消费完前被修改会读到脏数据。kTLS 可让 TLS 场景重新用 sendfile。

**Q13：io_uring 比 epoll 强在哪？为什么没全面替代？** 强在完成语义、批量提交/收割、普通文件异步、注册文件/缓冲、SQPOLL 零系统调用。没替代是因为内核版本碎片化、容器 seccomp/`io_uring_disabled` 限制、调试困难、网络小包收益有限、epoll 生态成熟。

**Q14：异步一定更快吗？** 不一定。省的是等待占用的线程，吞吐还受 CPU、内存带宽、下游限制；批处理增加延迟；小数据块下系统调用/零拷贝开销占比更高。先 profile 再换模型。

---

## 12. 参考资料

**手册与规范**

- man7：`epoll(7)`、`epoll_ctl(2)`、`epoll_wait(2)`、`select(2)`、`poll(2)`、`sendfile(2)`、`splice(2)`、`io_uring(7)`、`io_uring_setup(2)`、`io_uring_enter(2)`、`io_uring_register(2)`、`socket(7)`、`tcp(7)`。LT/ET 语义、`EPOLLEXCLUSIVE`（内核 4.5）、`EPOLLONESHOT`（2.6.2）、sendfile 上限 `0x7ffff000` 与「`in_fd` 不能是 socket」、5.12 pipe 降级 splice、io_uring 环协议与 `IORING_SETUP_*` 版本，均引自这些页面。
- POSIX.1-2024（IEEE Std 1003.1-2024）：同步/异步 I/O 定义、`select`/`poll`/`aio_*` 语义；docs.kernel.org 的 `Documentation/networking/napi.rst`（NAPI/budget）与 `msg_zerocopy.rst`（MSG_ZEROCOPY 约束与错误队列）。
- Jens Axboe，*Efficient IO with io_uring*：<https://kernel.dk/io_uring.pdf>。

**源码锚点（Linux v6.12，本次逐一核对）**

| 锚点 | 说明 |
| --- | --- |
| `fs/read_write.c#vfs_read` | 读入口：`FMODE_*` 检查、`MAX_RW_COUNT` 截断、`read`/`read_iter` 分派 |
| `fs/read_write.c#ksys_read` | `read` 系统调用的内核实现 |
| `fs/read_write.c#do_sendfile` | sendfile 主逻辑；非 pipe 输出走 `do_splice_direct`，pipe 输出走 `splice_file_to_pipe`。**常被误引为 `fs/splice.c#do_sendfile`，6.12 实际在 `fs/read_write.c`** |
| `fs/splice.c#do_splice_direct` | sendfile 的底层搬运，最终调用 `out->f_op->splice_write` |
| `fs/eventpoll.c#do_epoll_ctl` | 含 `if (!file_can_poll(fd_file(tf)))`（普通文件返回 `EPERM` 的根因） |
| `fs/eventpoll.c#ep_insert` | 分配 epitem、插入红黑树、`ep_item_poll` 注册回调 |
| `fs/eventpoll.c#ep_poll_callback` | 就绪回调：挂 `rdllist` 并唤醒 `ep->wq` |
| `fs/eventpoll.c#do_epoll_wait` / `#ep_poll` / `#ep_send_events` | `epoll_wait` 系统调用的入口与等待/拷贝逻辑；LT 复查后重挂、ET 不重挂 |
| `mm/filemap.c#filemap_read` | buffered 读的页缓存路径 |
| `net/ipv4/tcp.c#tcp_recvmsg` | socket 读；无数据时 `sk_wait_data` 睡眠 |
| `io_uring/io_uring.c#io_uring_setup` / `#io_submit_sqes` / `#io_cqring_wait` | 建环、提交、等待完成 |
| `io_uring/sqpoll.c#io_sq_thread` | SQPOLL 内核线程 |
| `io_uring/rsrc.c`、`io_uring/kbuf.c` | 注册文件/缓冲区、pbuf ring |
| `io_uring/net.c`、`io_uring/poll.c` | 网络与 poll 类操作 |

**其他**：Dan Kegel《The C10K problem》<http://www.kegel.com/c10k.html>；Robert Graham《The C10M problem》<http://c10m.robertgraham.com/p/blog-page.html>；兄弟专题 [Kafka 为什么快：高性能原理与零拷贝](../kafka/high-performance-and-zero-copy.md)、[事件循环：浏览器与 Node 的异步调度](../frontend/javascript/event-loop.md)、[Redis 事件循环与 IO 线程](../redis/event-loop-and-io-threads.md)、[网络排查与调优](../network/network-troubleshooting-and-tuning.md)、[TCP 握手与状态机](../network/tcp-handshake-and-state-machine.md)、[总线、IO 与性能度量](../computer-fundamentals/bus-io-and-performance-metrics.md)。

**未验证项声明**：`strace` 使延迟失真的倍数与各类压测数字只作定性描述，未在本机实测；部分发行版对 io_uring 的默认禁用策略随版本变化，部署前以目标内核与容器运行时为准；`IORING_RECV_MULTISHOT`、`IORING_OP_SEND_ZC` 等 6.x 网络能力的引入小版本据内核变更记录标注，未在本机逐版本实测。

---

## 附：一页速记

1. **两个阶段**：等数据就绪、把数据拷到用户态。五种模型只改第一阶段；只有 AIO/io_uring 连第二阶段也交给内核。
2. **同步/异步**看「返回时是否完成」；**阻塞/非阻塞**看「调用是否让出线程」。四者可组合，`io_uring_wait_cqe` 是阻塞的异步调用。
3. **等待的本质**：挂 `wait_queue` → `TASK_INTERRUPTIBLE` → `schedule()`；`wake_up` → `try_to_wake_up` → 放回运行队列。网络唤醒在软中断里，不能睡眠。
4. **一次阻塞 read**：就绪时 2 次特权级切换；未就绪时 4 次切换 + 2 次任务切换；`strace` 额外加 2+2。
5. **select 三宗罪**：位图 1024、每次全量拷贝、O(n) 扫描；poll 去掉 1024，没去掉拷贝与扫描。
6. **epoll**：红黑树管注册（O(log n)）、就绪链表管获取（O(ready)）、回调负责挂链；`epoll_wait` 只拷就绪事件。
7. **LT/ET**：LT 重复报、简单；ET 只报边沿，必须非阻塞 + 循环读到 `EAGAIN` + accept 也循环。
8. **ONESHOT** 防多线程抢同一连接；**EXCLUSIVE**（内核 4.5）防多实例惊群，只能 ADD；`SO_REUSEPORT` 是另一条路。
9. **普通文件不能进 epoll**：`file_can_poll()` 失败返回 `EPERM`，语义上文件永远就绪。
10. **Reactor** = 就绪通知 + 应用读写；**Proactor** = 完成通知 + 内核执行。Netty 主从 Reactor，Nginx 多进程单线程 Reactor，Redis 单 Reactor，Tomcat 单 Reactor 多线程。
11. **零拷贝计数**：read+write 4 拷贝（2 DMA+2 CPU）/4 切换；mmap+write 3 拷贝；sendfile 3 拷贝（1 CPU）/2 切换；DMA gather 0 CPU 拷贝；splice 0 CPU 拷贝但 2 次系统调用。
12. **sendfile**：`in_fd` 不能是 socket、单次 ≤ `0x7ffff000`、out 可为任意文件（2.6.33+）、5.12 起 pipe 输出退化为 splice、用户态 TLS 下失效（kTLS 可救）。
13. **io_uring**：SQ/CQ 共享环、SQE→CQE、`io_uring_enter` 批量提交/等待、SQPOLL 免 enter、注册文件/缓冲降固定开销、`IOSQE_IO_LINK` 串链；5.1 引入，6.x 才完整。
14. **选型**：高并发低活跃用 epoll，高 IOPS/文件异步用 io_uring，低并发同步依赖用线程池/虚拟线程；零拷贝只在「不需要用户态处理」时成立。
15. **排查口诀**：CLOSE_WAIT 找应用没 close，epoll 空转找 EPOLLOUT/一直可读，ET 丢事件找没读到 EAGAIN，accept 积压看 `ss -lnt` 的 Recv-Q。

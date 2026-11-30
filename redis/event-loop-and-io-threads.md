# 事件循环与线程模型：单线程为什么快、6.0 多线程 IO 与 8.0 新模型

> 一句话概括：Redis 的「快」建立在一条极短的事件循环之上——单线程 ae 主循环把「读 socket、执行命令、写回结果」串成一圈；理解这一圈怎么转，才能解释 6.0 的多线程 IO 到底加速了哪一段、8.0 又把哪一段下沉了出去，以及为什么命令执行至今必须留在单线程里。

预计阅读时间：大约 75 分钟

所属主题：[Redis 常见面试题总结](summary.md)

版本基线：本文以 Redis 7.4 源码为基线，源码锚点用 `文件名#函数名`（如 ae.c#aeMain、server.c#call）；6.0 多线程 IO 与 8.0 新 IO 线程模型单独注明版本。8.0 的表述以官方 Release Notes 与 8.0 源码（`src/iothread.c`）核对过，无法核实的地方明确标注「未验证」。函数行为随版本变化的均显式说明。

---

## 0. 阅读路线

| 读者 | 建议阅读 | 关注点 |
| --- | --- | --- |
| 初级 / 刚接触 Redis | 第 1、2 章浅层结论、第 7 章 | 能回答「Redis 是单线程吗」「为什么快」 |
| 中级 / 日常开发 | 全部，重点 1.3 ~ 1.5、第 2、4 章 | 事件循环怎么转、一条命令的完整路径、io-threads 怎么配 |
| 高级 / 准备面试 | 1.5、2.3、4.2 ~ 4.6、第 5、6 章 | beforeSleep 职责清单、IO 线程读写路径差异、bio 入队时机 |
| 资深 / 做技术选型 | 第 5、8、9 章、第 10 章 | 8.0 新模型机制、缓冲区 OOM 案例、吞吐估算与上 Cluster 的时机 |

目录：

1. Reactor 模型与 ae 事件循环
2. 一条命令的完整生命周期
3. RESP 协议：从 telnet 到 RESP3
4. 6.0 多线程 IO（threaded I/O）
5. 8.0 新 IO 线程模型
6. bio 后台线程：被隐藏的三条工作线
7. 「伪单线程」的准确口径
8. 客户端缓冲区：querybuf 与输出缓冲
9. 性能边界与选型
10. 版本演进表
11. 高频追问集
12. 参考资料

---

## 1. Reactor 模型与 ae 事件循环

### 1.1 为什么是事件驱动：两条路线的分岔

一个网络服务要同时处理上万连接，有两条经典路线：

| 路线 | 做法 | 问题 |
| --- | --- | --- |
| 一连接一线程（thread-per-connection） | 每个客户端分配一个线程阻塞读写 | 线程内存开销（默认栈 8MB 量级）× 连接数；上下文切换随活跃连接数暴涨；共享状态全部要加锁 |
| 事件驱动（Reactor） | 单线程 + IO 多路复用，epoll 把「就绪的连接」批量交给应用程序 | 编程模型变成回调，逻辑被切碎 |

**结论**：Redis 的负载特征是「连接很多、绝大多数空闲、每个请求极短」——这正是 Reactor 的主场。一万个连接里每毫秒只有几十个有数据可读，epoll_wait 一次返回一批就绪 fd，单线程处理绰绰有余；瓶颈落在内存带宽和网络，而不是「线程不够」。

**追问：epoll 为什么比 select 快？**
select 每次调用要把整个 fd 集合从用户态拷进内核、再逐个扫描，复杂度 O(N)；epoll 在内核维护红黑树和就绪链表，注册一次、返回一批就绪 fd，复杂度 O(活跃数)。连接上万但活跃几十的场景，差距是数量级的。

### 1.2 ae：把多路复用包装成统一抽象

Redis 自己写了一个极简事件库 `ae`，把 Linux epoll、BSD/macOS kqueue、Solaris evport、跨平台 select 四种多路复用 API 包成同一套接口。ae.c 文件头就是编译期选择逻辑（按性能从高到低）：

```c
/* Include the best multiplexing layer supported by this system.
 * The following should be ordered by performances, descending. */
#ifdef HAVE_EVPORT
#include "ae_evport.c"
#else
    #ifdef HAVE_EPOLL
    #include "ae_epoll.c"
    #else
        #ifdef HAVE_KQUEUE
        #include "ae_kqueue.c"
        #else
        #include "ae_select.c"
        #endif
    #endif
#endif
```

| 后端 | 文件 | 平台 | 说明 |
| --- | --- | --- | --- |
| evport | ae_evport.c | Solaris/illumos | 事件端口，与 epoll 同级 |
| epoll | ae_epoll.c（核心入口 `aeApiPoll`） | Linux | 生产环境绝对主流 |
| kqueue | ae_kqueue.c | BSD/macOS | mac 本机调试走这个 |
| select | ae_select.c | 兜底 | 只有几百 fd，仅用于不支持前者的环境 |

`aeEventLoop` 结构里有三样东西：每个 fd 的事件表（`events`，分读回调 `rfileProc` 和写回调 `wfileProc`）、本轮就绪数组（`fired`）、以及一个时间事件链表（`timeEventHead`）。`aeSetBeforeSleepProc` / `aeSetAfterSleepProc`（ae.c）允许宿主程序在「每次睡眠前」和「每次醒来后」挂钩子——这两个钩子正是后面所有故事的关键。

### 1.3 主循环：aeMain 与 aeProcessEvents

整个 Redis 服务端的一生，就是跑在 ae.c#aeMain 这个循环里：

```c
void aeMain(aeEventLoop *eventLoop) {
    eventLoop->stop = 0;
    while (!eventLoop->stop) {
        aeProcessEvents(eventLoop, AE_ALL_EVENTS|
                                   AE_CALL_BEFORE_SLEEP|
                                   AE_CALL_AFTER_SLEEP);
    }
}
```

`aeProcessEvents`（ae.c）一轮做五件事，顺序固定：

```mermaid
flowchart TD
    A["aeMain: while(!stop)"] --> B["① beforeSleep 回调<br/>AOF 刷盘 / 阻塞客户端解除 / 批量写回回复<br/>（读路径 IO 线程也在这里分发）"]
    B --> C["② 计算超时<br/>usUntilEarliestTimer 扫时间事件链表<br/>得到 epoll_wait 的最大等待时长"]
    C --> D["③ aeApiPoll 睡眠等待<br/>epoll/kqueue/select 返回就绪 fd 列表"]
    D --> E["④ afterSleep 回调<br/>module GIL / 时延统计"]
    E --> F["⑤ 逐个处理文件事件<br/>默认先读后写；AE_BARRIER 时反转"]
    F --> G["⑥ processTimeEvents<br/>到期的时间事件（常态下只有 serverCron）"]
    G --> A
```

文件事件的处理有一个重要细节——**同一 fd 先读后写，除非设置了 AE_BARRIER**（ae.c#aeProcessEvents）：

```c
            /* Normally we execute the readable event first, and the writable
             * event later. This is useful as sometimes we may be able
             * to serve the reply of a query immediately after processing the
             * query.
             *
             * However if AE_BARRIER is set in the mask, our application is
             * asking us to do the reverse: never fire the writable event
             * after the readable. In such a case, we invert the calls.
             * This is useful when, for instance, we want to do things
             * in the beforeSleep() hook, like fsyncing a file to disk,
             * before replying to a client. */
            int invert = fe->mask & AE_BARRIER;
```

AE_BARRIER（ae.h 中定义）只在一种配置下使用：`appendfsync always` 时，networking.c#installClientWriteHandler 会带 barrier 注册写事件，保证「这轮读进来的命令，其 AOF 一定先落盘、再回复客户端」——这是 Redis 给 always 策略「最多丢 1 条」承诺的底层支撑。

**时间事件**放在每轮最后处理（ae.c#processTimeEvents）：遍历链表，把 `when <= now` 的事件回调执行掉，回调的返回值就是下次触发的间隔。**常态下 Redis 只有一个时间事件**——serverCron（server.c#initServer 里 `aeCreateTimeEvent(server.el, 1, serverCron, NULL, NULL)` 注册，初始 1ms 后触发，之后由返回值决定节奏）。唯一的例外：内存淘汰久久无法收敛时，evict.c#startEvictionTimeProc 会临时追加一个 evictionTimeProc 时间事件，用「短周期自旋」的方式继续淘汰。

### 1.4 文件事件与时间事件速查

| 维度 | 文件事件 | 时间事件 |
| --- | --- | --- |
| 触发源 | socket/pipe 就绪（AE_READABLE / AE_WRITABLE） | 墙上时钟到期 |
| 典型回调 | readQueryFromClient、sendReplyToClient、acceptTcpHandler | serverCron（常态唯一） |
| 处理位置 | aeApiPoll 之后立即逐个执行 | 每轮 aeProcessEvents 的末尾 |
| 数量级 | 与连接数相关 | 个位数 |

注意一个实现细节：`usUntilEarliestTimer`（ae.c）计算最近的时间事件还有多久到期，用的是对**无序链表的 O(N) 扫描**——源码注释自己承认可以优化成 skiplist，但「目前 Redis 不需要」：常态只有一个时间事件，O(N) 就是 O(1)。

### 1.5 serverCron：全 Redis 唯一的周期任务

serverCron（server.c#serverCron）是 Redis 的「心跳」，默认每 100ms 执行一次（`hz` 默认 10），返回值 `1000/server.hz` 作为下次触发间隔。它做的事情按分频执行：

| 频率 | 任务 | 说明 |
| --- | --- | --- |
| 每次 | 动态调整 hz（dynamic-hz 默认 yes） | 客户端数 / hz > 200 时 hz 翻倍，封顶 500（server.h：`CONFIG_MIN_HZ 1`、`CONFIG_MAX_HZ 500`、`MAX_CLIENTS_PER_CLOCK_TICK 200`） |
| 每次 | clientsCron | 客户端超时断连、querybuf/reply 缓冲收缩、输出缓冲限额检查 |
| 每次 | databasesCron | 过期 key 慢速删除（activeExpireCycle SLOW）、主动碎片整理、哈希表渐进式 rehash 与缩容 |
| 每次 | 自动 bgsave / AOF 重写触发 | 按 `save` 规则和 `auto-aof-rewrite-percentage` 判断，fork 子进程 |
| 100ms | 瞬时指标采样、clusterCron、复制故障转移加速 | INFO 里的 instantaneous_* 就来自这里 |
| 1s | replicationCron、重连检查、MIGRATE 缓存清理 | |

databasesCron（server.c#databasesCron）的过期删除部分：

```c
void databasesCron(void) {
    /* Expire keys by random sampling. Not required for slaves
     * as master will synthesize DELs for us. */
    if (server.active_expire_enabled) {
        if (iAmMaster()) {
            activeExpireCycle(ACTIVE_EXPIRE_CYCLE_SLOW);
        } else {
            expireSlaveKeys();
        }
    }
    /* Defrag keys gradually. */
    activeDefragCycle();
    /* Perform hash tables rehashing if needed, ... (无子进程时做渐进 rehash) */
```

expire.c#activeExpireCycle 的采样参数是常量：每轮每库抽查 `ACTIVE_EXPIRE_CYCLE_KEYS_PER_LOOP = 20` 个带 TTL 的 key，CPU 占比上限 `ACTIVE_EXPIRE_CYCLE_SLOW_TIME_PERC = 25%`。同时 beforeSleep 里还有一个 `activeExpireCycle(ACTIVE_EXPIRE_CYCLE_FAST)` 快速通道——所以「过期删除发生在 serverCron」这个说法不完整，**慢速周期在 serverCron（100ms），快速周期在每轮事件循环的 beforeSleep**。

**边界与代价**：
- 时间事件的精度是 `1/hz` 秒级。hz=10 时，一个 key 过期后最多「躺」100ms 才被定期删除抽到（前提是被抽中，抽样是随机的）；对延迟敏感的扫描类逻辑要考虑到这点。
- serverCron 里任何一项变慢（大量客户端导致 clientsCron 变慢、过期积压导致 activeExpireCycle 打满时间预算）都会挤占主线程——它是「隐形慢命令」，slowlog 里看不到它。
- dynamic-hz 在客户端暴涨时自动提高 cron 频率，代价是 cron 本身占用更多 CPU——连接数异常膨胀时 CPU 毛刺的来源之一。

### 1.6 beforeSleep / afterSleep：每轮循环的「收尾」

beforeSleep（server.c#beforeSleep）是理解 Redis 行为的钥匙——**很多「异步」动作其实都发生在这里，紧贴着 epoll 睡眠之前**。按 7.4 源码的实际顺序：

| 顺序 | 调用 | 干什么 |
| --- | --- | --- |
| 1 | handleClientsWithPendingReadsUsingThreads | io-threads-do-reads 开启时，把待读客户端分发给 IO 线程（第 4 章） |
| 2 | connTypeProcessPendingData | TLS 握手/收尾数据 |
| 3 | clusterBeforeSleep | Cluster 状态检查 |
| 4 | blockedBeforeSleep | 解除 BLPOP/BRPOP/WAIT 等阻塞的客户端 |
| 5 | activeExpireCycle(ACTIVE_EXPIRE_CYCLE_FAST) | 过期 key 快速删除 |
| 6 | trackingBroadcastInvalidationMessages | 客户端缓存（RESP3）失效广播 |
| 7 | flushAppendOnlyFile(0) | 把 AOF 缓冲写入文件（everysec 的 fsync 交给 bio） |
| 8 | handleClientsWithPendingWritesUsingThreads | **批量写回所有有回复的客户端**（第 4 章） |
| 9 | freeClientsInAsyncFreeQueue | 真正释放「标记待关闭」的客户端 |
| 10 | incrementalTrimReplicationBacklog | 渐进收缩复制积压缓冲 |
| 11 | evictClients | 客户端内存超限驱逐（maxmemory-clients） |

afterSleep（server.c#afterSleep）轻得多：模块 GIL 的获取（模块线程休眠期间不能碰数据）、事件循环耗时统计。真正「重」的收尾全在 beforeSleep。

**边界与代价**：beforeSleep 里 flushAppendOnlyFile 一次性写大 AOF 缓冲、handleClientsWithPendingWrites 一次性写大量回复，都是主线程同步做的；Redis 用 latency 事件 `aof-write-pending-fsync` / `aof-write-active-child` / `aof-write-alone` 区分了这几种写盘毛刺（aof.c#flushAppendOnlyFile）。如果监控上看到「slowlog 干净但 P99 抖动」，先看这几个 latency 样本。

---

## 2. 一条命令的完整生命周期

把第 1 章的循环展开到一条 `GET key` 的粒度，就是面试里「Redis 处理一条命令的过程」的标准答案。全程主线程：

```mermaid
sequenceDiagram
    participant C as 客户端
    participant E as ae 事件循环（主线程）
    participant X as 命令执行（主线程）
    participant B as beforeSleep（主线程）

    Note over E: ① aeApiPoll 返回：该 fd 可读
    E->>X: readQueryFromClient（networking.c）<br/>connRead 读入 querybuf（基准 16KB）
    X->>X: processInputBuffer：判断 reqtype<br/>'*' 开头 → processMultibulkBuffer<br/>否则 → processInlineBuffer
    X->>X: processCommand（server.c）<br/>lookupCommand 查命令表 + 各种前置检查
    X->>X: call（server.c#call）<br/>c->cmd->proc(c) 真正执行
    X->>X: addReply（networking.c）<br/>回复写进客户端输出缓冲<br/>prepareClientToWrite 把客户端挂进待写队列
    Note over X: 注意：此刻并不写 socket
    E->>B: 本轮事件处理完，进入 beforeSleep
    B->>C: handleClientsWithPendingWrites<br/>writeToClient 批量写回所有待写客户端
    Note over B,C: 一次没写完 → installClientWriteHandler<br/>挂 AE_WRITABLE，下一轮继续
```

### 2.1 「读-执行-写」三段的边界

| 阶段 | 入口函数 | 做什么 | 是否可能延后 |
| --- | --- | --- | --- |
| 读 | networking.c#readQueryFromClient | socket → querybuf；顺手做 querybuf 上限检查 | io-threads-do-reads 开启时可延后到 beforeSleep 分发（第 4 章） |
| 执行 | server.c#processCommand → server.c#call | 协议解析完成后的 argv 交给命令表；call 里真正跑 `c->cmd->proc` | 永不延后、永不并行——这是整个模型的锚点 |
| 写 | networking.c#addReply 只入队；真正写在 beforeSleep | 输出缓冲 → socket | 必然延后到本轮 beforeSleep；写不完再挂写事件 |

**关键结论：`addReply` 不等于「发送」。** 回复先进客户端的输出缓冲（client 结构里的静态 buf + sds 链表），由 prepareClientToWrite（networking.c）把客户端标记 `CLIENT_PENDING_WRITE` 并挂进全局待写队列；真正 write(2) 发生在本轮 beforeSleep 的 handleClientsWithPendingWrites（networking.c）里。这个设计把「N 个客户端的回复」合并成一次集中写回，摊薄了系统调用与 TLS 加密的开销。

### 2.2 call() 里面做了什么

server.c#call 是命令执行的收口点，值得记住它除执行外还要干的活：

```c
    /* Call the command. */
    dirty = server.dirty;
    ...
    c->cmd->proc(c);
    exitExecutionUnit();
    ...
    /* （此处依次记录 latency / commandstats / slowlog，slowlog 链路展开见下） */

    /* Send the command to clients in MONITOR mode if applicable. */
    if (update_command_stats && !reprocessing_command &&
        !(c->cmd->flags & (CMD_SKIP_MONITOR|CMD_ADMIN))) {
        ...
        replicationFeedMonitors(c,server.monitors,c->db->id,argv,argc);
    }
```

- 执行：`c->cmd->proc(c)`，前后用单调时钟测耗时（数据结构操作全在这里，数据结构与编码细节见 [数据结构与编码全景](data-structures-and-encodings.md)）；
- 统计：命令耗时进 slowlog、latency 采样、commandstats。slowlog 的入口链路值得看清（7.4 源码）：

  ```c
      /* Log the command into the Slow log if needed.
       * If the client is blocked we will handle slowlog when it is unblocked. */
      if (update_command_stats && !(c->flags & CLIENT_BLOCKED))
          slowlogPushCurrentCommand(c, real_cmd, c->duration);
  ```

  `slowlogPushCurrentCommand` 是 server.c 里的包装层（server.c#slowlogPushCurrentCommand），先做 `CMD_SKIP_SLOWLOG` 门控，再转手给真正写日志的 slowlog.c#slowlogPushEntryIfNeeded：

  ```c
  /* Log the last command a client executed into the slowlog. */
  void slowlogPushCurrentCommand(client *c, struct redisCommand *cmd, ustime_t duration) {
      /* Some commands may contain sensitive data that should not be available in the slowlog. */
      if (cmd->flags & CMD_SKIP_SLOWLOG)
          return;

      /* If command argument vector was rewritten, use the original
       * arguments. */
      robj **argv = c->original_argv ? c->original_argv : c->argv;
      int argc = c->original_argv ? c->original_argc : c->argc;
      slowlogPushEntryIfNeeded(c,argv,argc,duration);
  }
  ```

  `CMD_SKIP_SLOWLOG`（server.h）标记的命令不进 slowlog——7.4 的 src/commands.def 中 `exec` 命令的 flags 即含 `CMD_SKIP_SLOWLOG`，所以 EXEC 的 slowlog 只记 EXEC 本身、不重复记事务内的子命令；
- 观察：MONITOR 客户端喂命令流；
- 副作用收口：写命令的复制传播与 AOF 追加由 call 之后的传播路径统一完成——所以「主线程执行命令」这一段天然涵盖「同步给从库和 AOF 缓冲」的 CPU 部分（磁盘 IO 部分交给 beforeSleep 和 bio）。

**追问：slowlog 记录的是哪一段？**
只记录 call() 内的执行耗时，不含读 socket、排队等待和写回。所以「slowlog 干净但客户端就是慢」是常态——要看 beforeSleep 的 latency 样本和客户端 RTT。

**追问：为什么不在读完的瞬间就写回？**
对单个小回复确实可行，但批量写回有三个收益：① 每客户端多次小回复合并成一次 write；② 所有客户端的写集中处理，主线程事件分发逻辑更简单；③ `appendfsync always` 可以借助 AE_BARRIER 保证 fsync 先于写回。代价是回复延迟从「执行完立刻」变成「执行完 + 本轮剩余事件处理完」——事件循环一长（比如前面排了一个慢命令），写回跟着顺延，这就是「单线程排队延迟」的来源。

---

## 3. RESP 协议：从 telnet 到 RESP3

RESP（REdis Serialization Protocol）是客户端与服务端之间的协议，也是「读」这一段解析成本的主体。

### 3.1 RESP2：五种类型

| 类型 | 标记 | 例子 | 对应命令返回 |
| --- | --- | --- | --- |
| 简单字符串 | `+` | `+OK\r\n` | SET 成功 |
| 错误 | `-` | `-ERR unknown command 'x'\r\n` | 任何出错 |
| 整数 | `:` | `:1000\r\n` | INCR、LLEN |
| 批量字符串 | `$` | `$6\r\nfoobar\r\n`、空值 `$-1\r\n` | GET |
| 数组 | `*` | `*2\r\n$3\r\nfoo\r\n$3\r\nbar\r\n`、空值 `*-1\r\n` | LRANGE、MULTI 结果 |

请求端只需要数组这一种类型：`*<参数个数>\r\n` 后跟逐个 `$<长度>\r\n<数据>\r\n`。解析是纯字节扫描，无转义、无嵌套引号——这是「协议简单」的实际含义。

### 3.2 inline 命令与 telnet 调试

networking.c#processInputBuffer 决定请求类型只有一个 if：

```c
        /* Determine request type when unknown. */
        if (!c->reqtype) {
            if (c->querybuf[c->qb_pos] == '*') {
                c->reqtype = PROTO_REQ_MULTIBULK;
            } else {
                c->reqtype = PROTO_REQ_INLINE;
            }
        }
```

首字节不是 `*` 就按**行内协议**处理（networking.c#processInlineBuffer）：空格分隔、回车结尾，跟你在 telnet 里敲的完全一样：

```text
$ telnet 127.0.0.1 6379
PING
+PONG
SET foo bar
+OK
GET foo
$3
bar
```

限制要清楚：inline 是给「人 + telnet」用的调试路径，**二进制不安全**——参数里不能有空格和 CRLF，单行上限 `PROTO_INLINE_MAX_SIZE = 64KB`（server.h）。传二进制 payload 必须走 RESP 数组格式（redis-cli `-3`、`--raw` 等工具会自动封装）。

### 3.3 RESP3（6.0）：类型保真与 out-of-band

RESP3 在五种基本类型外新增了这些类型（标记均为单字节）：

| 类型 | 标记 | 例子 | 解决什么 |
| --- | --- | --- | --- |
| Null | `_` | `_\r\n` | 取代 `$-1` / `*-1` 的二义性 |
| 布尔 | `#` | `#t\r\n` | SET NX 返回值不再伪装成整数 |
| Double | `,` | `,3.141\r\n` | ZSCORE 不再返回批量字符串 |
| 大数 | `(` | 超出 64 位整数的十进制数 | — |
| 批量错误 | `!` | `!<长度>\r\n<信息>\r\n` | 带细节的错误 |
| 字面字符串 | `=` | 带编码前缀（如 `txt:`） | 语义明确的文本 |
| Map | `%` | 键值对交替 | HGETALL 不再用「奇偶位数组」模拟 |
| 属性 | `\|` | 附加元数据的 map | 键空间元信息 |
| Set | `~` | 无序去重集合 | SMEMBERS 语义保真 |
| Push | `>` | 带外推送 | **客户端缓存失效通知**（out-of-band，不占用请求-响应序列） |

切换协议用 `HELLO` 命令（6.0 引入）：连接默认 RESP2，客户端发 `HELLO 3` 升到 RESP3，版本不支持时服务端回 `-NOPROTO sorry, this protocol version is not supported.`，客户端可降级重试；老版本 Redis 遇到 HELLO 会回 unknown command，客户端据此继续用 RESP2。成功后返回一个 map，内含 `server`、`version`、`proto` 等字段。

**为什么需要 RESP3？** 一半是「类型保真」（map/bool/double 不再用数组和字符串凑），另一半是 **Push 类型**：6.0 的 client-side caching（客户端缓存）需要服务端在「别的客户端改了这个 key」时主动通知订阅者，这种带外消息必须与请求-响应序列解耦——RESP2 里做不到不污染响应流。这是 6.0「协议升级」真正的架构动机。

### 3.4 协议解析的成本与输入缓冲上限

- 解析优化的一个细节：大参数请求（单参数 ≥ `PROTO_MBULK_BIG_ARG = 32KB`）时，readQueryFromClient 会按 bulklen **精确分配** querybuf 并让 SDS 字符串直接落在参数位置上，避免「读进来 → 再拷贝一次生成对象」的双重开销（networking.c#readQueryFromClient 的 big_arg 分支）。
- 单个参数上限 `proto-max-bulk-len` 默认 512MB；整个输入缓冲上限 `client-query-buffer-limit` 默认 1GB（7.x 可配置），**未认证的连接硬编码最多 1MB**（防止无认证连接白吃内存）。超限直接断连并计入 `client_query_buffer_limit_disconnections`（INFO stats）。缓冲区风险的完整展开见第 8 章。

---

## 4. 6.0 多线程 IO（threaded I/O）

### 4.1 设计前提：为什么命令执行必须单线程

6.0 之前，Redis 从读 socket 到写回全部在主线程。数据结构操作微秒级，但**系统调用和内核协议栈不是**：高吞吐下 write(2)/read(2)/TLS 加解密能吃掉一半以上的 CPU。6.0 的 threaded I/O 把「网络 IO」这一段并行化，但命令执行纹丝不动——原因值得背下来：

| 如果命令执行也多线程 | 后果 |
| --- | --- |
| INCR/LPUSH 等读-改-写命令需要加锁 | 单命令耗时反而上升；锁粒度设计极难 |
| 事务、Lua、阻塞命令的原子性全部重写 | MULTI/EXEC 的「不被打断」语义消失 |
| 上下文切换与 cache 一致性流量 | 对微秒级操作，切换成本可能超过收益 |
| 瓶颈判断 | 绝大多数场景瓶颈在内存带宽与网络，不在数据结构 CPU——并行化的边际收益小 |

所以 6.0 的口径是：**IO 多线程，执行单线程**。要横向扩 CPU，官方给的路径是 Cluster 分片（见 [Cluster 分片](cluster-and-sharding.md)），不是线程数。

### 4.2 模型总览

```mermaid
flowchart TB
    subgraph 主线程
        EL["ae 事件循环 + 命令执行<br/>（读写分发、解析执行、统计）"]
    end
    subgraph IO线程["IO 线程 × (io-threads - 1)，默认 0 个"]
        T1["io_thd_1"]
        T2["io_thd_2"]
        T3["io_thd_3"]
    end
    EL -->|"写路径：把待写客户端轮询分发"| T1
    EL --> T2
    EL --> T3
    T1 -->|"writeToClient 写 socket"| SOCK["客户端 socket"]
    T2 --> SOCK
    T3 --> SOCK
    SOCK -->|"读路径（io-threads-do-reads=yes）：<br/>IO 线程读 socket + 解析首条命令"| T1
    T1 -->|"fan-in：主线程接管<br/>lookupCommand + 执行"| EL
```

实现核心是 networking.c 里的 **fan-out → fan-in** 范式（源码注释原文）：主线程把客户端分到 N 个列表，给每个 IO 线程设置一个原子计数器（`setIOPendingCount`），IO 线程自旋等待计数非零后处理自己的列表，主线程自旋等待所有计数归零再继续。**没有队列、没有 condition variable，全靠自旋 + 原子变量**——为的是微秒级往返延迟。

### 4.3 写路径（默认就是这条）

`addReply` 把客户端挂进 `clients_pending_write` 队列后，beforeSleep 调 handleClientsWithPendingWritesUsingThreads（networking.c）：

```c
int handleClientsWithPendingWritesUsingThreads(void) {
    int processed = listLength(server.clients_pending_write);
    if (processed == 0) return 0;

    /* If I/O threads are disabled or we have few clients to serve, don't
     * use I/O threads, but the boring synchronous code. */
    if (server.io_threads_num == 1 || stopThreadedIOIfNeeded()) {
        return handleClientsWithPendingWrites();
    }
    ...
    /* Distribute the clients across N different lists. */
    ...
    int target_id = item_id % server.io_threads_num;
    listAddNodeTail(io_threads_list[target_id],c);
    ...
    /* Also use the main thread to process a slice of clients. */
    ...
    /* Wait for all the other threads to end their work. */
    while(1) {
        unsigned long pending = 0;
        for (int j = 1; j < server.io_threads_num; j++)
            pending += getIOPendingCount(j);
        if (pending == 0) break;
    }
```

要点：

1. **动态启停**：pending 客户端数 < `io_threads_num * 2` 时（stopThreadedIOIfNeeded，networking.c），直接退回单线程同步写，连线程都挂起（`stopThreadedIO` 用 mutex 锁住线程让它休眠）；工作量够了再 `startThreadedIO`。serverCron 每个周期也会调用一次 stopThreadedIOIfNeeded。
2. **主线程也干活**：分发时主线程领走列表 0 里的一份（包括**所有从库客户端**——从库共享全局复制缓冲，为线程安全必须主线程写）。
3. **fan-in 等待是自旋**：线程少任务少时，这段等待是纯浪费——这就是「小 value 场景反而可能变慢」的直接原因。
4. 写不完的客户端 fan-in 后统一 installClientWriteHandler（networking.c），挂 AE_WRITABLE 事件，下一轮由 sendReplyToClient 续写。

IO 线程的主体循环（networking.c#IOThreadMain）简单到可以全文记住：

```c
        while((ln = listNext(&li))) {
            client *c = listNodeValue(ln);
            if (io_threads_op == IO_THREADS_OP_WRITE) {
                writeToClient(c,0);
            } else if (io_threads_op == IO_THREADS_OP_READ) {
                readQueryFromClient(c->conn);
            } else {
                serverPanic("io_threads_op value is unknown");
            }
        }
```

### 4.4 读路径（io-threads-do-reads=yes 才启用）

读路径更微妙，也是误传最多的地方。事件循环里 fd 可读时，readQueryFromClient 第一行是：

```c
void readQueryFromClient(connection *conn) {
    client *c = connGetPrivateData(conn);
    ...
    /* Check if we want to read from the client later when exiting from
     * the event loop. This is the case if threaded I/O is enabled. */
    if (postponeClientRead(c)) return;
```

postponeClientRead（networking.c）只在「io_threads_active && io_threads_do_reads 且非主从/阻塞客户端」时把客户端挂进待读队列并返回。真正的读取发生在 beforeSleep 开头的 handleClientsWithPendingReadsUsingThreads：IO 线程把 socket 数据读进 querybuf，**并解析出第一条完整命令**（官方注释："...accumulate the reads in the buffers, and also parse the first command available rendering it in the client structures"）；但**不查命令表、不执行**——回到主线程后由 processPendingCommandAndInputBuffer → lookupCommand → call 完成。

**澄清常见误传：「6.0 的 IO 线程完全不做协议解析」不准确**。官方语义是「读 + 首条命令的参数解析下沉到 IO 线程，命令查找与执行永远在主线程」；且解析只做第一条，同一个 querybuf 里的后续命令仍由主线程在执行间隙继续解析。7.4 的 redis.conf 注释也是这个口径："it is also possible to enable threading of reads and protocol parsing using the following configuration directive"。

### 4.5 配置与默认值

| 配置 | 默认值 | 说明 |
| --- | --- | --- |
| `io-threads` | **1**（即关闭） | 不可运行时修改（IMMUTABLE，CONFIG SET 无效）；上限 `IO_THREADS_MAX_NUM = 128`（networking.c） |
| `io-threads-do-reads` | **no** | 同样不可运行时修改；7.4 官方注释原话 "Usually threading reads doesn't help much." |

官方调参建议（redis.conf 原文口径）：至少 4 核的机器才值得开，留一个空闲核；4 核用 2~3 个 IO 线程，8 核用 6 个；超过 8 线程帮助不大；**只有当 Redis 确实吃掉了很高比例的 CPU 时才值得开**。另两个注意事项也来自 redis.conf：① 与 TLS 不兼容（7.4）；② 用 redis-benchmark 验证收益时，benchmark 自己也要 `--threads` 匹配，否则看不到提升。

### 4.6 适用条件、反例与观察

| 场景 | 是否建议开 | 原因 |
| --- | --- | --- |
| 大 value（几十 KB+）+ 高带宽网卡 + 多核 | 建议 | write(2)/TLS 占比高，并行化直接摊薄；官方口径下可接近翻倍（"easily speedup two times"，redis.conf） |
| 小 value、低延迟敏感 | 不建议 | fan-out/fan-in 的自旋等待、核间 cache 一致性开销可能让 P99 反升 |
| CPU 本来就没吃满 | 没意义 | 官方注释原话："otherwise there is no point in using this feature" |
| 主从大量同步流量 | 注意 | 从库客户端永远主线程写（共享复制缓冲），io-threads 帮不到复制流量 |

观察指标：INFO stats 的 `io_threaded_reads_processed` / `io_threaded_writes_processed`（IO 线程实际处理的次数，为 0 说明从未触发），INFO server 的 `io_threads_active`（线程当前是否在活动状态）。开了但两个计数不涨，说明负载没到阈值，可以关回去。

---

## 5. 8.0 新 IO 线程模型

### 5.1 官方口径

Redis 8.0.0 GitHub Release Notes「Major changes compared to 7.4.2」中的原文：

> A new I/O threading implementation which enables throughput increase on multi-core environments (set with `io-threads` configuration parameter)

（同页列出的另一条大改动是「An improved replication mechanism which is more performant and robust」。8.0.0 的官方 release 页没有给出该新模型的更细机制描述；下文机制全部对照 8.0 源码 `src/iothread.c` 核验，量化收益官方未给统一数字——**未验证**。）

### 5.2 机制：连接钉绑 + 每个 IO 线程独立事件循环

8.0 把 threaded I/O 从 networking.c 拆到了独立文件 src/iothread.c，模型换了代：不再是「每轮 beforeSleep 临时分发一批客户端」，而是**连接建立时就钉死到某个 IO 线程**：

1. **每个 IO 线程跑自己的 ae 事件循环**（iothread.c#IOThreadMain 里直接 `aeMain(t->el)`），拥有独立的 fd 集合与 beforeSleep 钩子；主线程用 `IOTHREAD_MAIN_THREAD_ID = 0` 约定为「0 号 IO 线程」。
2. **连接分配**：新连接或迁移时由 assignClientToIOThread（iothread.c）挑当前客户端数最少的 IO 线程，把连接的事件循环从主线程 rebind 过去（`connRebindEventLoop(c->conn, t->el)`）。
3. **读 + 解析 + 查表在 IO 线程**：读事件在 IO 线程的事件循环里触发 → readQueryFromClient → processInputBuffer 在 IO 线程完成解析，甚至包括命令查找：

   ```c
            /* If we are in the context of an I/O thread, we can't really
             * execute the command here. All we can do is to flag the client
             * as one that needs to process the command. */
            if (c->running_tid != IOTHREAD_MAIN_THREAD_ID) {
                c->io_flags |= CLIENT_IO_PENDING_COMMAND;
                c->iolookedcmd = lookupCommand(c->argv, c->argc);
                enqueuePendingClientsToMainThread(c, 0);
                break;
            }
   ```

   （networking.c#processInputBuffer，8.0 版本。）解析出完整命令后，客户端被放进「移交主线程」队列，经 event notifier 唤醒主线程。
4. **执行仍在主线程**：主线程的 handleClientsFromIOThread → processClientsFromIOThread（iothread.c）逐个执行积压命令（`processPendingCommandAndInputBuffer`），源码注释明确："**IO threads never free client** since this operation access much server data"——客户端生命周期管理也收口在主线程。
5. **写回交回 IO 线程**：主线程执行完、回复入缓冲后，beforeSleep 调 sendPendingClientsToIOThreads（iothread.c）把客户端送回它自己的 IO 线程，由 handleClientsFromMainThread 里 `writeToClient` 写 socket；写不完同样挂写事件。
6. **协调靠 pause/resume 握手**：主线程要安全访问 IO 线程的客户端数据时（关闭客户端、改配额、调整事件循环大小），先 `pauseIOThread`——主线程置原子状态并忙等，IO 线程在自己的 beforeSleep 检查到后自行挂起；用完 `resumeIOThread`（iothread.c#pauseIOThreadsRange 及其注释）。嵌套暂停用计数器支持。

| 客户端类型 | 仍必须主线程处理（isClientMustHandledByMainThread） |
| --- | --- |
| 主库连接（master）、从库（replica）、pubsub、monitor、blocked/unblocked、tracking、Lua 调试 | 这些类型主线程会直接写回复或直接操作连接，放 IO 线程会有数据竞争 |

### 5.3 默认值与配置变化

| 配置 | 7.4 | 8.0 |
| --- | --- | --- |
| `io-threads` | 默认 1（关闭），不可运行时改，上限 128 | **不变**（8.0 config.c 的配置表仍为默认 1、IMMUTABLE、上限 128） |
| `io-threads-do-reads` | 默认 no，控制读路径是否启用线程 | **废弃**：出现在 config.c#loadServerConfigFromString 的 deprecatedConfig 表中；读 + 协议解析随 `io-threads > 1` 自动启用。8.0 redis.conf 注释原文："When I/O threads are enabled, we not only use threads for writes ... **but also use threads for reads and protocol parsing.**" |
| 可观测性 | INFO stats 两个汇总计数 | 新增 **INFO threads** section：`io_thread_N:clients=,reads=,writes=` 每线程一行（已对照 8.0 server.c#genRedisInfoString，输出格式串 `"# Threads\r\n"` 与 `"io_thread_%d:clients=%d,reads=%lld,writes=%lld\r\n"`） |

### 5.4 与 6.x 模型对比

| 维度 | 6.x / 7.4 threaded I/O | 8.0 新模型 |
| --- | --- | --- |
| 组织方式 | 每轮 beforeSleep 临时把一批客户端分给线程，fan-out/fan-in | 连接钉绑到固定 IO 线程，各自独立事件循环 |
| 触发条件 | pending ≥ io_threads_num×2 才启用，空闲自动停 | io-threads>1 即常驻（io_threads_active=1） |
| IO 线程做的活 | 写 socket；（读开启时）读 socket + 解析首条命令 | 读 socket + 解析 + **lookupCommand** + 写 socket |
| 协调成本 | 自旋等待计数器 | event notifier 通知 + pause/resume 原子握手 |
| 主线程角色 | 分发 + 执行 + 残余写 | 执行 + 客户端生命周期收口 + 特权客户端 |

**边界**：无论哪一代模型，「执行」都串行——8.0 的加速空间全部来自 IO 段（读、解析、查表、写回）与执行的**流水线重叠**；主线程执行的耗时上限不变。pause/resume 与两次线程间通知引入了新的固定开销，客户端数少、命令短的负载上未必占优——这也解释了为什么默认值仍然是 1。另外注意：6.x 与 8.0 的线程模型差异意味着 io-threads 的收益测试结果**不能跨版本直接比较**（未验证具体量化差异，以自测为准）。

---

## 6. bio 后台线程：被隐藏的三条工作线

### 6.1 结构：每类任务一个专用线程

bio（Background I/O，src/bio.c）解决的是另一类问题：**可能阻塞很久的系统调用不能出现在主线程**。7.4 的 bio.h 定义了任务类型与 worker 的映射：

```c
/* Background job opcodes */
typedef enum bio_job_type_t {
    BIO_CLOSE_FILE = 0,     /* Deferred close(2) syscall. */
    BIO_AOF_FSYNC,          /* Deferred AOF fsync. */
    BIO_LAZY_FREE,          /* Deferred objects freeing. */
    BIO_CLOSE_AOF,
    BIO_COMP_RQ_CLOSE_FILE,  /* Job completion request, ... */
    BIO_COMP_RQ_AOF_FSYNC,
    BIO_COMP_RQ_LAZY_FREE,
    BIO_NUM_OPS
} bio_job_type_t;
```

| worker 线程（线程名，可用 `ps -T` 看到） | 处理的任务 | 版本归属 |
| --- | --- | --- |
| bio_close_file | BIO_CLOSE_FILE（+ 完成请求） | Redis 2.6 引入 bio 时就有（2.6 的 bio.h 已含 close/fsync 两类任务） |
| bio_aof | BIO_AOF_FSYNC、BIO_CLOSE_AOF | 2.6 引入 fsync 任务；BIO_CLOSE_AOF 为 7.2 新增（对照两版 bio.h：7.0 只有 close/fsync/lazy-free 三类，7.2 已含 `BIO_CLOSE_AOF /* Deferred close for AOF files. */`） |
| bio_lazy_free | BIO_LAZY_FREE | **4.0 随 lazy free 引入**（3.2 的 bio.h 只有 2 类任务，4.0 变 3 类） |

另有两类「完成请求」（BIO_COMP_RQ_*，7.2 的 bio.h 尚无、7.4 的 bio.h 已有）：后台线程做完任务后把回调塞回 completion 队列，通过管道唤醒主线程执行回调——用于 FLUSHALL ASYNC 这类「一个命令提交多个后台任务、完成后要通知主线程」的场景（bio.c 文件头注释）。

每个 worker 一条 FIFO 队列 + 一个条件变量（bio.c#bioProcessBackgroundJobs），互不阻塞——这是设计的关键：close 一个卡在坏 NFS 上的文件可能挂起数十秒，如果三类任务共用一个队列，慢 fsync 会把大 key 的内存释放一起拖死。

### 6.2 什么时候入队

| 任务 | 触发场景 | 入口 |
| --- | --- | --- |
| BIO_AOF_FSYNC | `appendfsync everysec` 下，AOF 缓冲写完文件后 | aof.c#flushAppendOnlyFile → bioCreateFsyncJob（aof.c:906） |
| BIO_CLOSE_AOF | AOF 重写完成、旧 AOF fd 关闭 | aof.c → bioCreateCloseAofJob |
| BIO_CLOSE_FILE | RDB 保存完成后关 rdb_fd（rdb.c）；主从全量同步的临时 RDB fd、复制流 fd 关闭（replication.c） | bioCreateCloseJob |
| BIO_LAZY_FREE | UNLINK / FLUSHALL ASYNC / `lazyfree-lazy-*` 系列开启时的对应路径 / 异步过期删除 | lazyfree.c（freeObjAsync、lazyfreeFreeDatabase 等）→ bioCreateLazyFreeJob |

惰性删除相关的配置开关（config.c，**全部默认 no**）：

| 配置 | 作用 |
| --- | --- |
| `lazyfree-lazy-user-del` | DEL 语义变成 UNLINK |
| `lazyfree-lazy-user-flush` | FLUSHALL/FLUSHDB 默认变 ASYNC |
| `lazyfree-lazy-expire` | 过期 key 删除走异步 |
| `lazyfree-lazy-eviction` | 内存淘汰释放走异步 |
| `lazyfree-lazy-server-del` | 命令内部隐式覆盖/删除（如 SET 覆盖旧值）走异步 |

UNLINK 的处理入口是 db.c#unlinkCommand（FLUSHALL ASYNC 走 db.c#emptyDbGeneric 的 EMPTYDB_ASYNC 分支）；真正「值很大才值得异步」的判断在 lazyfree.c 里（例如小字符串直接同步释放，省一次线程交互）。

### 6.3 bio 的统计与排查

- **`aof_delayed_fsync`**（INFO persistence）：everysec 策略下，如果上一轮 fsync 还没完成且已等待超过 2 秒，flushAppendOnlyFile 放弃等待、直接写缓冲，并把该计数 +1，同时打 NOTICE 日志 "Asynchronous AOF fsync is taking too long (disk is busy?)"（aof.c）。**该计数持续增长 = 磁盘 IO 跟不上写入速率**，典型表现是周期性延迟毛刺。
- latency 事件：`aof-write-pending-fsync`（fsync 未完成时写 AOF）、`aof-write-active-child`（子进程在跑时写 AOF）——`LATENCY HISTORY` 可直接查。
- bioPendingJobsOfType（bio.c）可查每类任务的积压数量；「UNLINK 返回成功但 `INFO memory` 的 used_memory 不降」通常就是 lazy free 队列积压、释放速度跟不上删除速度——异步只是**转移**阻塞，不是消除代价。

---

## 7. 「伪单线程」的准确口径

「Redis 是单线程的」在面试里需要精确化。一张表列全 7.4 的真实线程构成：

| 线程 / 进程 | 数量 | 职责 | 碰不碰键空间数据 |
| --- | --- | --- | --- |
| 主线程 | 1 | ae 事件循环、协议解析（6.x 默认）、命令查找与**执行**、AOF 缓冲写盘、过期删除、内存淘汰、复制与集群协议 | **唯一**会修改键空间的执行体 |
| IO 线程 | io-threads-1（默认 0） | socket 读写 + 解析下沉（6.x 可选 / 8.0 默认含解析与查表） | 不执行命令，不修改键空间 |
| bio 线程 | 3（close / fsync / lazy free） | 关 fd、AOF 落盘、异步内存释放 | 释放的对象均已从键空间摘除 |
| RDB 子进程 | fork 出 0 或 1 个 | BGSAVE 写全量快照 | 只读内存（COW 快照），不写键空间 |
| AOF 重写子进程 | fork 出 0 或 1 个 | 按当前内存状态生成新 AOF | 同上 |
| 模块 fork 子进程 | 可选 | 模块自定义 | 模块约定 |
| jemalloc 后台线程 | 1（`jemalloc-bg-thread` 默认 yes，config.c） | 异步归还 jemalloc 脏页给 OS | 与 Redis 数据无关 |

所以准确的说法是：**命令执行单线程；IO（可选）+ 后台任务 + 持久化子进程多线程/进程**。由此推出两个工程结论：

1. **仍会阻塞主线程的操作清单**（io-threads 和 bio 都救不了）：`KEYS *`、大集合的 `HGETALL`/`SMEMBERS`、慢 Lua 脚本（`busy-reply-threshold` 默认 5s 之前完全阻塞）、fork（页表复制）、大缓冲的 AOF 写盘、同步删除大 key（未开 lazy free 时）。治理手段见 [性能排障与大 key 治理](performance-and-troubleshooting.md)。
2. **横向扩展不能靠加线程**：单实例 CPU 打满后的出路是 Cluster 分片或读写分离，不是把 io-threads 调大（第 9 章展开）。

---

## 8. 客户端缓冲区：querybuf 与输出缓冲

线程模型决定了每个客户端要挂两块「服务端替你攒数据」的缓冲：输入 querybuf 和输出缓冲。它们是「单线程很快」的两个主要例外成本——**客户端异常时，Redis 会替客户端背内存**。

### 8.1 输入缓冲 querybuf

| 机制 | 说明 |
| --- | --- |
| 初始与基准读取 | 每次读事件按 `PROTO_IOBUF_LEN = 16KB`（server.h）为基准读取 |
| 增长 | sds 空间不足时扩容；大参数（≥32KB）按 bulklen 精确分配，避免多拷贝 |
| 上限 | `client-query-buffer-limit` 默认 **1GB**（config.c；7.x 可配）；未认证连接硬编码 1MB；超限断连并计 `client_query_buffer_limit_disconnections` |
| 收缩 | serverCron → clientsCron → clientsCronResizeQueryBuffer（server.c#clientsCronResizeQueryBuffer）周期性回收闲置大缓冲；**正在猛灌 pipeline 的客户端不会被收缩** |

**风险**：querybuf 没有按客户端的「低水位」实时回收——客户端一次 pipeline 灌入几百万条命令、或客户端发得快而服务端执行得慢（比如排在一个慢命令后面）时，单客户端 querybuf 可以涨到 GB 级。几十个这样的客户端就能把实例 OOM。观察用 `INFO clients` 的 `client_recent_max_input_buffer`，逐客户端看 `CLIENT LIST` 的 `qbuf` 字段。

### 8.2 输出缓冲与 client-output-buffer-limit

回复先写入客户端结构内的静态缓冲（`PROTO_REPLY_CHUNK_BYTES = 16KB`）+ sds 链表（server.h）。静态部分天然有界，链表部分靠**类别的限额**保护：

```conf
client-output-buffer-limit normal 0 0 0
client-output-buffer-limit replica 256mb 64mb 60
client-output-buffer-limit pubsub 32mb 8mb 60
```

语法是 `<class> <硬限> <软限> <软限秒数>`（redis.conf）：

| 类别 | 默认值 | 语义 |
| --- | --- | --- |
| normal | 0 0 0 | **不限制**——普通客户端的大结果集/大 pipeline 是合法负载，Redis 选择不设防 |
| replica | 硬 256MB，软 64MB / 60s | 主从同步期间主节点要给从库积压写流，必须有界防 OOM |
| pubsub | 硬 32MB，软 8MB / 60s | 订阅者消费不动时消息持续堆积 |

- **硬限**：瞬时超过即断连；**软限**：持续超过 soft limit 达 soft seconds 秒才断。两者满足其一即触发。
- **检查时机是 serverCron 的 clientsCron**（server.c 里 `closeClientOnOutputBufferLimitReached`），不是每条命令后——所以毫秒级突刺可能瞬时超限很多但未被立刻发现，软限参数也别设得太激进。
- 超限断连计数在 INFO stats 的 `client_output_buffer_limit_disconnections`；`CLIENT LIST` 的 `omem` 字段是该客户端当前输出缓冲占用。

### 8.3 三类典型事故与排查

| 事故 | 机理 | 处理 |
| --- | --- | --- |
| 大 pipeline 打爆内存 | 客户端一次灌百万级命令，querybuf 单客户端涨到 GB 级 | pipeline 分批（如每批 1000 条）+ 控制在慢命令空档外发送；监控 `client_recent_max_input_buffer` |
| pubsub 慢消费者连环断连 | 订阅者卡死 → pubsub obuf 超 32MB 被踢 → 重连后历史不补 | 消费侧加速；重负载消息改用 Stream（有消费者组与积压语义）或专业 MQ |
| 主从同步风暴 | 全量同步 RDB 传输期间 replica obuf 超 256MB → 从库被踢 → 重新全量同步 → 循环 | 调大 `repl-backlog-size` 让断线走增量、错峰重连、评估带宽（相关机制见 [Cluster 分片](cluster-and-sharding.md) 的复制部分与主从文档） |

排查命令速查：

```bash
redis-cli info clients                  # client_recent_max_input_buffer / client_recent_max_output_buffer
redis-cli client list                   # 逐客户端看 qbuf / obuf / omem / multi 字段
redis-cli config get client-query-buffer-limit client-output-buffer-limit
redis-cli info stats | grep -E 'query_buffer|output_buffer'       # 超限断连计数
```

---

## 9. 性能边界与选型

### 9.1 单实例吞吐上限的估算方法

单线程模型下，吞吐上限可以按「一条命令占用主线程多久」估算：

```
理论 QPS 上限 ≈ 1 / 主线程处理单命令平均耗时
主线程耗时 = read(2) + 解析 + 执行 + 写回排队（含 beforeSleep 批量写）
```

- 小 value 简单命令：执行本身亚微秒，read/write 系统调用与协议解析占大头 → 单核数万 QPS 量级；
- pipeline 把 N 条命令合并到一次读解析与一次写回，摊掉 N-1 次往返 → 数十倍提升，但**每条命令的执行排队时间不变**（延迟敏感场景要控制批次大小）；
- 大 value 场景（几十 KB 以上）：内存拷贝 + 网络带宽成为瓶颈，这是 io-threads 与「压缩/拆分 value」共同的适用域。

具体数字强依赖硬件，官方没有跨硬件的统一口径；测自己环境时务必按 redis.conf 的提醒让 redis-benchmark 用 `--threads` 与服务端 io-threads 匹配。判别瓶颈归属的实用信号：单核 CPU 长期 100%（`top -H` 看主线程）→ 执行/解析瓶颈；CPU 不高但 P99 抖 → 排队（慢命令、AOF 写盘、过期积压）；网卡打满 → 大 value/复制流量。

### 9.2 io-threads 什么时候开

| 条件 | 决策 |
| --- | --- |
| CPU 单核已打满 + 大 value + 多核空闲 + 7.4 及以前 | 开，2~3 起步，配合 benchmark `--threads` 验证 |
| 8.0+ 且同上 | 开，且读路径自动包含（无需 io-threads-do-reads） |
| 小 value、P99 敏感 | 不开；先确认瓶颈真在 IO（看 io_threaded_* 计数是否为 0） |
| CPU 本来空闲 | 不开（官方注释：no point） |
| 目标是扩容/容量 | 别指望 io-threads，去上 Cluster |

### 9.3 CPU 绑核与 NUMA

Redis 提供四个绑核配置（config.c：`server-cpulist`、`bio-cpulist`、`aof-rewrite-cpulist`、`bgsave-cpulist`，下划线别名 `server_cpulist` 等；语法如 `0-7:2` 表示 0/2/4/6，`1,3` 逗号列举）：

```conf
# Set redis server/io threads to cpu affinity 0,2,4,6:
# server-cpulist 0-7:2
#
# Set bio threads to cpu affinity 1,3:
# bio-cpulist 1,3
#
# Set aof rewrite child process to cpu affinity 8,9,10,11:
# aof-rewrite-cpulist 8-11
#
# Set bgsave child process to cpu affinity 1,10,11
# bgsave-cpulist 1,10-11
```

（redis.conf 原文；server-cpulist 同时作用于主线程与 IO 线程——`server-cpulist` 的注释原文即 "Set redis server/io threads"。）

版本归属核验结论：**这组配置并非 7.0 新增**——6.0 的 config.c 已包含全部四个（常见「7.0 才引入」的说法不成立）。绑定生效点：IO 线程在 IOThreadMain 里调 `redisSetCpuAffinity(server.server_cpulist)`（6.x networking.c 与 8.0 iothread.c 均如此），bio 线程用 `server.bio_cpulist`（bio.c#bioProcessBackgroundJobs），fork 出的持久化子进程对应各自 cpulist。

两个实战要点：

- **NUMA**：跨 socket 访问内存的延迟约翻倍。把主线程与 IO 线程绑在**内存所在 NUMA 节点**的核上（`numactl --hardware` 查拓扑），收益比单纯「多绑几个核」大；
- **隔离子进程**：RDB/AOF 子进程是内存带宽大户（COW 大量拷页），用 bgsave-cpulist / aof-rewrite-cpulist 把它们隔离到另一组核，可显著减少主线程的内存带宽争抢毛刺。

### 9.4 什么时候该上 Cluster，而不是继续调 io-threads

```mermaid
flowchart TD
    A["单实例达到瓶颈"] --> B{"什么瓶颈？"}
    B -->|单核 CPU 100%| C{"value 大小？"}
    C -->|大 value / 高带宽| D["先试 io-threads + 绑核<br/>再评估压缩 / 拆分 value"]
    C -->|小 value| E["先查慢命令与大 key<br/>（多数是可治理的软件问题）"]
    B -->|"CPU 正常但内存不够"| F["直接上 Cluster 分片"]
    B -->|"多 key 分布式负载 / 高可用分片需求"| F
    D --> G{"调完仍不够？"}
    E --> G
    G -->|是| F
    F --> H["Cluster：容量与 CPU 双扩展<br/>代价：多 key 同槽限制、运维复杂度"]
```

经验阈值：单实例内存超过 10~16GB（fork 与全量同步代价陡增）、或 io-threads + 大 value 优化后单核仍打满，就该规划分片了。Cluster 的槽位、MOVED/ASK、多 key 同槽限制等见 [Cluster 分片](cluster-and-sharding.md)；慢命令与大 key 的治理见 [性能排障与大 key 治理](performance-and-troubleshooting.md)。

---

## 10. 版本演进表

| 版本 | 线程模型变化 | 备注 |
| --- | --- | --- |
| ≤ 5.x | 命令 + IO 全在主线程；bio 后台线程（2.6 起 2 类：close/fsync） | 4.0 加入第 3 类 lazy free |
| 6.0 | threaded I/O：`io-threads`（默认 1）/ `io-threads-do-reads`（默认 no）；IO 线程做 socket 读写 + 首条命令解析，执行仍单线程 | 同期引入 RESP3 / HELLO；cpulist 绑核配置已存在（6.0 config.c 已含，非 7.0 新增） |
| 7.0 | 线程模型本身无大改 | 7.2 bio 增加 BIO_CLOSE_AOF；7.4 增加完成请求（BIO_COMP_RQ_*，后台任务经 pipe 回调主线程） |
| 8.0 | **新 IO 线程模型**（src/iothread.c）：连接钉绑、每个 IO 线程独立事件循环、读 + 解析 + lookupCommand + 写回全部下沉，执行与客户端生命周期仍归主线程；`io-threads-do-reads` 废弃；新增 INFO threads | 默认仍关闭（io-threads=1）；官方 release notes："A new I/O threading implementation which enables throughput increase on multi-core environments" |

---

## 11. 高频追问集

**Q1：Redis 到底是单线程还是多线程？**
命令执行单线程（唯一修改键空间的执行体）；6.0 起网络 IO 可多线程（默认关）；bio 3 条后台线程；持久化靠 fork 子进程。答「单线程」必须带边界，否则露馅。

**Q2：为什么不把命令执行也做成多线程？**
原子性（INCR、事务、Lua）要靠锁重新设计，锁的代价可能吃掉全部收益；且瓶颈通常在网络与内存带宽，不在数据结构 CPU。要扩 CPU 用 Cluster，这是官方给的路径。

**Q3：io-threads=4，为什么 QPS 没涨？**
三个可能：① pending 客户端数没到 `io_threads_num*2` 阈值，线程根本没启用（看 io_threaded_* 计数）；② 瓶颈不在 IO（CPU 没打满官方明确不建议开）；③ benchmark 单线程压测。逐项排除，小 value 低延迟场景本来就可能负收益。

**Q4：6.0 的 IO 线程做协议解析吗？**
做——读路径启用时 IO 线程读 socket 并解析出第一条完整命令（官方注释明确写有 "parse the first command available"），但命令查找与执行在主线程。说「完全不做解析」是常见误传。8.0 更进一步：解析 + lookupCommand 都在 IO 线程。

**Q5：8.0 的新 IO 线程模型和 6.0 差在哪？**
6.x 是「每轮 beforeSleep 临时分发、fan-out/fan-in、阈值启停」；8.0 是「连接钉绑 + 每个 IO 线程独立事件循环 + 常驻」，IO 线程多做了 lookupCommand，协调从自旋计数改为事件通知 + pause/resume 握手，`io-threads-do-reads` 废弃。执行仍串行。

**Q6：hz=10 时，一个 key 过期后最多多久被删？**
定期删除是 serverCron（100ms）里的抽样（每库 20 个），抽不中就继续躺着；所以「最多 100ms」不成立——未被访问且未抽中的过期 key 可以滞留任意久，这是惰性 + 抽样策略的固有边界。内存敏感场景要靠 maxmemory 淘汰兜底。

**Q7：beforeSleep 和 afterSleep 区别？**
beforeSleep 在 epoll 睡眠**前**：批量写回回复、AOF 写盘、解除阻塞客户端、快速过期删除、客户端驱逐——重活全在这。afterSleep 在醒来后：模块 GIL 获取与循环耗时统计，很轻。

**Q8：AE_BARRIER 是干什么的？**
同一 fd 默认「先读后写」；加 AE_BARRIER 后反转，保证写事件不在读事件同轮之前触发。唯一用途：`appendfsync always` 时保证命令的 AOF 先落盘再回复客户端，支撑「最多丢 1 条」的承诺。

**Q9：aof_delayed_fsync 持续增长说明什么？**
everysec 下后台 fsync 超过 2 秒没完成，主线程放弃等待直接写 AOF。含义：磁盘 IO 跟不上。伴随 latency 事件 `aof-write-pending-fsync`，表现为周期性延迟毛刺；先查磁盘（混部、劣化 SSD），再考虑降写入或换盘。

**Q10：pipeline 为什么能把 QPS 提升几十倍，单条延迟却不变？**
pipeline 摊掉的是每条命令的网络往返与系统调用次数（N 条命令 1 次读 + 1 次写回），但执行仍在同一条单线程队列里排队——批量灌入的命令之间互相排队，单条端到端延迟不降反可能升。吞吐与延迟是两个指标。

**Q11：UNLINK 返回了，内存为什么没马上降？**
UNLINK 只把对象从键空间摘除，真正的释放是 lazy free 任务进 bio 队列异步执行。释放速度跟不上删除速度时出现积压——`INFO memory` 的 used_memory 滞后回落。开启 `lazyfree-lazy-*` 系列同理。

**Q12：telnet 能直接调 Redis，靠什么机制？**
inline 命令：首字节不是 `*` 的输入按行解析（空格分隔、CRLF 结尾，单行上限 64KB）。仅限人肉调试，二进制不安全；程序一律用 RESP 数组格式。

---

## 12. 参考资料

- Redis 7.4 源码：src/ae.c（事件循环）、src/ae_epoll.c 等四个多路复用后端、src/server.c（serverCron / call / beforeSleep / INFO）、src/networking.c（6.x threaded I/O 与协议解析）、src/bio.c、src/lazyfree.c、src/evict.c、src/expire.c、src/config.c（默认值）、redis.conf（官方调参注释）
- Redis 8.0 源码：src/iothread.c（新 IO 线程实现）、src/networking.c（processInputBuffer 的 IO 线程分支）、src/server.c（beforeSleep 与 INFO threads）、src/config.c（io-threads-do-reads 废弃表）
- Redis 8.0.0 Release Notes：<https://github.com/redis/redis/releases/tag/8.0.0>（新 IO 线程模型的官方一句话表述）
- RESP 协议规范（RESP2 / RESP3 全类型）：<https://redis.io/docs/latest/develop/reference/protocol-spec/>
- Redis 官方文档：<https://redis.io/docs/latest/>（HELLO、CLIENT LIST、INFO 各字段）
- 同主题文档：[Redis 常见面试题总结](summary.md)、[数据结构与编码全景](data-structures-and-encodings.md)、[性能排障与大 key 治理](performance-and-troubleshooting.md)、[Cluster 分片](cluster-and-sharding.md)

---

## 附：一页速记

**事件循环**
1. aeMain = 死循环 aeProcessEvents：beforeSleep → 算超时 → aeApiPoll → afterSleep → 处理文件事件（先读后写，AE_BARRIER 反转）→ 时间事件。
2. 常态只有一个时间事件 serverCron（hz 默认 10，dynamic-hz 封顶 500）；beforeSleep 里还有 activeExpireCycle(FAST)。
3. serverCron 管四件事：clientsCron、databasesCron（过期/碎片/rehash）、自动持久化触发、复制与集群 cron。

**一条命令**
4. 读（readQueryFromClient）→ 执行（lookupCommand + call，`c->cmd->proc`）→ 写（addReply 只入队，beforeSleep 批量 writeToClient）。
5. addReply ≠ 发送；写回在 beforeSleep，写不完挂 AE_WRITABLE。slowlog 只算 call 那一段。

**协议**
6. RESP2 五类型 `+ - : $ *`；RESP3 加 `_ # , ( ! = % | ~ >`，动机是类型保真 + Push 带外推送（客户端缓存失效）。
7. 首字节非 `*` 走 inline（telnet 调试用，64KB 上限、二进制不安全）；HELLO 3 切 RESP3。

**线程模型**
8. 6.0：IO 线程默认关（io-threads=1、do-reads=no）；pending < io_threads_num×2 自动回退单线程；IO 线程写 socket（+读路径解析首条命令），执行永远主线程。
9. 8.0：连接钉绑 IO 线程，线程自带事件循环，读+解析+lookupCommand+写回全下沉；执行与客户端释放仍主线程；io-threads-do-reads 废弃；默认仍关。
10. bio 三线程：close / aof fsync / lazy free，各走各的队列；`aof_delayed_fsync` 增长 = 磁盘跟不上。
11. 伪单线程 = 主线程（唯一改键空间）+ IO 线程（默认 0）+ bio×3 + RDB/AOF 子进程 + jemalloc 后台线程。

**缓冲区与选型**
12. querybuf 上限 1GB（未认证 1MB），normal 输出缓冲默认不限——大 pipeline + 慢消费者是 OOM 主因；replica 256MB/64MB/60s、pubsub 32MB/8MB/60s。
13. io-threads 适合「大 value + 高带宽 + CPU 打满」；官方建议 4 核 2~3 线程、8 核 6 线程、≥4 核才考虑；小 value 低延迟可能负收益。
14. 绑核四件套 server/bio/aof-rewrite/bgsave-cpulist 6.0 已有（非 7.0 新增）；NUMA 上绑到内存所在节点。
15. 单实例的天花板是「主线程每秒能消化多少条命令」——CPU/内存/带宽三选一认领瓶颈，容量到了就上 Cluster，别跟线程数较劲。

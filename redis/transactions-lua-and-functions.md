# 事务、Lua 与 Functions：原子性的三种形态

> 一句话概括：Redis 用三种形态提供"原子性"——MULTI/EXEC 把一批命令排队成不可分割的执行体、Lua 脚本把"读-判断-写"逻辑搬进单线程独占的执行体、Functions 把脚本升级为可持久化管理的库资产；但三种形态都**不提供回滚**，它们的"原子"指"串行执行、外部看不到中间态"，而不是"全对或全错"。

预计阅读时间：大约 75 分钟

所属主题：[Redis 常见面试题总结](summary.md)

本文以 Redis 7.4 为基线（`multi.c`、`functions.c`、`config.c`、`redis.conf` 取自 redis/redis 7.4 分支，本仓库写作时已逐段核验；`scripting.c` 的内部实现以官方文档口径为准，未能逐行核验之处均已标注）。版本特性单独注明：WATCH/CAS 自 2.2、EVAL 与脚本自 2.6、入队错误整体放弃自 2.6.5、效果复制自 3.2 引入并在 5.0 成为默认、Functions 与"逐字复制移除"自 7.0。源码锚点写作 文件#函数。

---

## 0. 阅读路线

| 读者 | 建议阅读 | 关注点 |
| --- | --- | --- |
| 初级 / 刚接触 Redis | 第 1、2、9 章 | 会用 MULTI/EXEC，分清两种错误，知道脚本为什么原子 |
| 中级 / 日常开发 | 全文，重点 3、4、5、10 | WATCH 的精确失效条件、脚本错误语义、高频场景写法 |
| 高级 / 准备面试 | 2.2 ~ 2.4、3.2、6、8 + 高频追问集 | 源码级机制、复制模式演进、超时治理、为什么不回滚 |
| 选型 / 做架构决策 | 第 1、7.4、9.3、11 章 | 三种形态决策表、Functions 迁移路径、Cluster 限制 |

目录：

1. 全景：三种形态与一个共同前提
2. MULTI/EXEC：最朴素的原子形态
3. WATCH：给事务加上乐观锁（CAS）
4. MULTI 内的隔离语义：攒批 ≠ 隔离
5. Lua 脚本：把判断逻辑搬进原子执行体
6. 脚本的复制模式：从整体复制到效果复制
7. Functions：把脚本变成可管理的资产（7.0+）
8. 脚本超时治理：busy-reply-threshold 与 SCRIPT KILL
9. Pipeline：不是原子性，是吞吐工具
10. 实践：高频场景与脚本规范
11. 选型判断：什么时候用哪种形态
12. 高频追问集
13. 参考资料
14. 附：一页速记

---

## 1. 全景：三种形态与一个共同前提

**结论**：三种形态解决同一个问题——"多个操作之间不被其他客户端插队"——但能力边界完全不同。

| 维度 | MULTI/EXEC | Lua 脚本（EVAL/EVALSHA） | Functions（FCALL） |
| --- | --- | --- | --- |
| 引入版本 | 早期（WATCH 自 2.2） | 2.6 | 7.0 |
| 原子性来源 | EXEC 的单窗口串行执行 | 脚本独占主线程执行 | 同 Lua |
| 条件逻辑（if/循环） | ❌ 只能整批提交 | ✅ | ✅ |
| 回滚 | ❌ | ❌ | ❌ |
| 错误处理 | 入队错误整体放弃；运行时错误逐条呈现 | `redis.call` 出错中止脚本，之前效果保留；`redis.pcall` 可捕获 | 同 Lua |
| 服务端状态 | 无 | 匿名缓存（按 SHA1） | 命名库，随 RDB/AOF 持久化 |
| 可版本管理 | — | 差（脚本散落在调用方） | 好（库文件 + 发布流程） |
| 静态 flags（no-writes 等） | — | 7.0 起支持 shebang 声明 | ✅ 库级声明 |
| 典型用途 | 配合 WATCH 做 CAS、批量原子提交 | 锁释放、库存扣减、限流 | 同 Lua + 可管理的脚本资产 |

三种形态共享同一个前提：**命令执行始终单线程**（网络 IO 在 6.0 后可多线程，见 [事件循环与线程模型](event-loop-and-io-threads.md)）。原子性是单线程的赠品——执行体内不需要任何锁；代价是"慢执行体独占服务"，这是第 8 章超时治理存在的原因。

还要校准一组术语。Redis 语境里"原子性"既不是 ACID 的 A，也不含 I：

| 术语 | 数据库语境 | Redis 语境 |
| --- | --- | --- |
| 原子性 | 全部成功或全部失效（可回滚） | **串行执行、外部观察不到中间态**；出错不回滚 |
| 隔离性 | 多级隔离级别（脏读/幻读…） | 只有"EXEC/脚本执行窗口内不被插入"这一条 |
| 持久性 | commit 即持久 | 取决于持久化配置，异步复制下主宕机可能丢 |

```mermaid
flowchart LR
    A["客户端命令流"] --> B["事件循环逐条处理"]
    B --> C["MULTI 后命令只入队<br/>EXEC 时集中执行"]
    B --> D["EVAL / FCALL<br/>整段脚本独占主线程"]
    B --> E["普通命令逐条执行"]
    C --> F["EXEC 执行窗口内<br/>其他客户端不会被服务"]
    D --> G["脚本运行期间<br/>所有服务器活动被阻塞"]
```

---

## 2. MULTI/EXEC：最朴素的原子形态

### 2.1 结论

1. MULTI 之后命令**只入队不执行**，EXEC 触发集中执行；执行窗口内其他客户端请求不会被服务。
2. **入队错误**（命令不存在、语法错、参数个数错）→ EXEC 返回 `-EXECABORT`，**全部不执行**（2.6.5 起）。
3. **运行时错误**（如 WRONGTYPE）→ **该条失败、其余生效**，不回滚。
4. WATCH（下一章）给事务加上条件执行能力。

### 2.2 机制：multi.c 的入队与执行

事务状态挂在客户端上：`multiState`（定义在 server.h）含 `commands`（multiCmd 数组）、`count`、`cmd_flags`、`cmd_inv_flags`、`argv_len_sums`、`alloc_count`。每条入队命令是一个 `multiCmd{cmd, argc, argv, argv_len}`，FIFO 排列，EXEC 时按序执行。

入队（multi.c#queueMultiCommand），7.4 源码要点：

```c
void queueMultiCommand(client *c, uint64_t cmd_flags) {
    /* No sense to waste memory if the transaction is already aborted.
     * this is useful in case client sends these in a pipeline, or doesn't
     * bother to read previous responses and didn't notice the multi was already
     * aborted. */
    if (c->flags & (CLIENT_DIRTY_CAS|CLIENT_DIRTY_EXEC))
        return;
    if (c->mstate.count == 0) {
        /* If a client is using multi/exec, assuming it is used to execute at least
         * two commands. Hence, creating by default size of 2. */
        c->mstate.commands = zmalloc(sizeof(multiCmd)*2);
        c->mstate.alloc_count = 2;
    }
    ...
}
```

三个细节值得记住：

- **事务已"脏"就不再入队**：一旦某个客户端标志了 `CLIENT_DIRTY_CAS`（WATCH 的键被改）或 `CLIENT_DIRTY_EXEC`（入队出错），后续命令直接丢弃——反正 EXEC 注定失败，省内存。
- **数组从 2 开始、倍增扩容**：注释明说"假设 multi/exec 至少执行两条命令"。
- MULTI 不允许嵌套（multi.c#multiCommand：`"MULTI calls can not be nested"`），WATCH 也不允许放进 MULTI（multi.c#watchCommand：`"WATCH inside MULTI is not allowed"`）。

执行（multi.c#execCommand）：

```mermaid
flowchart TD
    A["收到 EXEC"] --> B{"处于 MULTI 状态？"}
    B -->|否| B1["-ERR EXEC without MULTI"]
    B -->|是| C["isWatchedKeyExpired：<br/>监听的键已过期则标记 CLIENT_DIRTY_CAS"]
    C --> D{"CLIENT_DIRTY_CAS / CLIENT_DIRTY_EXEC？"}
    D -->|"CLIENT_DIRTY_EXEC<br/>（入队阶段出过错）"| E["回 -EXECABORT<br/>全部不执行"]
    D -->|"CLIENT_DIRTY_CAS<br/>（WATCH 的键被改/过期）"| F["回 nil 数组<br/>全部不执行"]
    D -->|干净| G["unwatchAllKeys：<br/>先取消监听再执行，省 CPU"]
    G --> H["逐条恢复 argv 调 call()<br/>每条重新做 ACL 校验"]
    H --> I["以数组形式按序返回全部回复"]
```

源码里的关键引文（multi.c#execCommand）：

```c
/* Check if we need to abort the EXEC because:
 * 1) Some WATCHed key was touched.
 * 2) There was a previous error while queueing commands.
 * A failed EXEC in the first case returns a multi bulk nil object
 * (technically it is not an error but a special behavior), while
 * in the second an EXECABORT error is returned. */
```

注意两种失败的**返回形态不同**：入队错误回的是错误对象（multi.c#execCommandAbort 拼出 `"-EXECABORT Transaction discarded because of: %s"`），CAS 失败回的是 **nil 数组**——源码注释特意强调 "technically it is not an error but a special behavior"。客户端库对此的处理也不一样：Jedis 的 `exec()` 在 CAS 失败时返回 `null`，需要业务判断。

执行循环里还有两条容易被忽视的校验：

- **ACL 在执行时重查**：源码注释 "ACL permissions are also checked at the time of execution in case they were changed after the commands were queued."——入队到 EXEC 之间 ACL 规则被改，EXEC 里那条命令会以 `-NOPERM` 失败（其余命令照常执行）。
- **禁止阻塞命令**：EXEC 期间客户端被标记 `CLIENT_DENY_BLOCKING`，事务里放 `BLPOP` 会报错。

空事务（MULTI 后直接 EXEC）是合法的，返回一个空数组。

### 2.3 两种错误的精确行为

**入队错误 → EXECABORT，全部不执行**：

```text
127.0.0.1:6379> MULTI
OK
127.0.0.1:6379(TX)> SET k1 v1
QUEUED
127.0.0.1:6379(TX)> NOSUCHCMD x
(error) ERR unknown command 'NOSUCHCMD', with args beginning with: 'x'
127.0.0.1:6379(TX)> EXEC
(error) EXECABORT Transaction discarded because of: ERR unknown command 'NOSUCHCMD' ...
127.0.0.1:6379> GET k1
(nil)                                  # 一条都没执行
```

**运行时错误 → 该条失败、其余生效**：

```text
127.0.0.1:6379> SET k1 v1
OK
127.0.0.1:6379> MULTI
OK
127.0.0.1:6379(TX)> SET k2 v2
QUEUED
127.0.0.1:6379(TX)> LPUSH k1 x         # k1 是 string，类型不匹配
QUEUED
127.0.0.1:6379(TX)> EXEC
1) OK
2) (error) WRONGTYPE Operation against a key holding the wrong kind of value
127.0.0.1:6379> GET k2
"v2"                                   # 其余命令生效了
```

两条错误的分界线是**错误能否在入队阶段发现**：命令表里找不到、参数个数不对，入队时就报错；类型不匹配、算术溢出这类要等真正执行才知道。官方文档对这段历史的口径：

> However starting with Redis 2.6.5, the server will remember that there was an error during the accumulation of commands, and will refuse to execute the transaction returning also an error during EXEC, and discarding the transaction automatically. Before Redis 2.6.5 the behavior was to execute the transaction with just the subset of commands queued successfully in case the client called EXEC regardless of previous errors.

（2.6.5 之前：入队失败的命令被跳过，其余照常执行——很多老资料描述的正是这个旧行为，注意区分。）

### 2.4 为什么不支持回滚：官方设计口径

这是面试最高频的深挖点，必须引用官方 transactions 文档原文：

> **Why Redis does not support roll backs?**
>
> If you have a relational databases background, the fact that Redis commands can fail during a transaction, but still Redis will execute the rest of the transaction instead of rolling back, may look odd to you. However there are good opinions for this behavior:
>
> - Redis commands can only fail if called with a wrong syntax (and the problem is not detectable during the command queueing), or against keys holding the wrong data type: this means that in practical terms a failing command is the result of a programming errors, and a kind of error that is very likely to be detected during development, and not in production.
> - Redis is internally simplified and faster because it does not need the ability to roll back.
>
> However it should be noted that in general the roll back does not save you from programming errors. For instance if a query increments a key by 2 instead of 1, or increments the wrong key, there is no way for a rollback mechanism to help. Given that no one can save the programmer from his or her errors, and that the kind of errors required for a Redis command to fail are unlikely to enter in production, we selected the simpler and faster approach of not supporting roll backs on errors.

拆成三句话理解：

| 论点 | 含义 | 工程评价 |
| --- | --- | --- |
| 命令失败只有两种原因 | 语法错（入队可查）或类型错——都是**编程错误**，开发期就该暴露 | 基本成立；生产中 WRONGTYPE 大多来自 schema 演进疏漏 |
| 不做回滚 → 内部更简单更快 | 不需要 undo log、不需要"部分执行的清理"逻辑 | 对内存 KV 数据库是真实的成本节约 |
| 回滚救不了逻辑错误 | `INCR` 多加了 1、加错了 key，回滚机制无从感知 | 是官方论点里最硬的一条：回滚只救"命令级错误"，救不了"语义级错误" |

**边界**（官方论点的适用范围）：这套论证对"命令失败"成立，但挡不住另一种半完成状态——事务里的写**都成功了**，只是业务语义上不该一起发生（比如把 `INCR stock` 和 `SADD users` 拼错了 key）。Redis 不回滚，只能靠业务补偿，或者**把校验前置到 Lua 里**（第 5 章），让错误发生在第一条写之前。

### 2.5 边界与代价

官方 transactions 文档给出的两个保证，精确引用：

> All the commands in a transaction are serialized and executed sequentially. It can never happen that a request issued by another client is served in the middle of the execution of a Redis transaction. This guarantees that the commands are executed as a single isolated operation.
>
> Either all of the commands or none are processed, so a Redis transaction is also atomic. The EXEC command triggers the execution of all the commands in the transaction, so if a client loses the connection to the server in the context of a transaction before calling the EXEC command none of the operations are performed, instead if the EXEC command is called, all the operations are performed. When using the append-only file Redis makes sure to use a single write(2) syscall to write the transaction on disk. However if the Redis server crashes or is killed by the system administrator in some hard way it is possible that a partial number of operations are registered. Redis will detect this condition at restart, and will exit with an error.

逐条对应的边界：

- **隔离保证只覆盖 EXEC 的执行窗口**。MULTI 到 EXEC 之间是普通排队，其他客户端可随意写——详见第 4 章。
- **"全部或没有"指连接断开的场景**：EXEC 没发出 → 全不执行；EXEC 发出了 → 全部执行（执行过程中的运行时错误仍然部分生效，见 2.3）。
- **AOF 单次 write(2)**：事务在 AOF 中是一个不可拆分的块，崩溃可能留下残缺事务。官方文档「检测到残缺事务将退出报错」是旧版口径——7.4 默认 `aof-load-truncated yes`，恢复时 aof.c#loadSingleAppendOnlyFile 会把不完整的 MULTI/EXEC **回退到事务起点**（日志 `Revert incomplete MULTI/EXEC transaction in AOF file`）并正常启动；仅当 `aof-load-truncated no` 时才拒绝启动（此时可用 `redis-check-aof` 截断修复）。详见 [持久化详解](persistence-rdb-and-aof.md) 恢复流程。
- **slowlog 观测口径**：7.4 中 EXEC 自身带 `skip-slowlog` 标志，不会产生 slowlog 条目；事务内命令经 `call(c,CMD_CALL_FULL)` 执行（multi.c#execCommand），会**逐条**参与 slowlog 统计——排查长事务时，slowlog 定位到的是内部具体慢命令，而不是 EXEC。

### 2.6 实践与追问

**实践**：

- 适用：一批互不依赖的写必须"同时生效"（配对状态、双写计数器）；或作为 WATCH 的提交体（第 3 章）。
- 不适用：需要条件逻辑（→ Lua）；需要基于事务内读结果的判断（读到的可能是 EXEC 时刻的值，第 4 章）。
- 提交后要自己解析 RESP 数组：`exec()` 的返回列表里混着 OK 和 error，不能只看整体成败。

**追问：事务里能放 BLPOP 吗？**
不能。EXEC 执行期间客户端被标记 `CLIENT_DENY_BLOCKING`（multi.c#execCommand），阻塞命令直接报错——事务执行体独占主线程，阻塞等于拒绝服务。

**追问：事务和脚本功能重叠，官方会移除事务吗？**
官方 transactions 文档有一节专门回应：脚本（2.6）晚于事务出现，重叠不可避免，但事务可以不依赖脚本实现免竞态提交，短期内不会移除。

---

## 3. WATCH：给事务加上乐观锁（CAS）

### 3.1 结论

**WATCH 是客户端侧的乐观锁**：服务端不保存任何值快照、不做任何比较，只维护"哪个客户端在盯着哪些键"的索引；EXEC 前任何对这些键的修改，都会把对应客户端标记为 `CLIENT_DIRTY_CAS`，EXEC 时统一裁决——要么全部执行，要么返回 nil 数组让客户端重试。CAS 语义自 2.2 引入（官方口径："in the form of optimistic locking in a way very similar to a check-and-set (CAS) operation"）。

### 3.2 机制：watched_keys 字典与 dirty 标记

数据结构（multi.c 7.4）：

```c
/* The watchedKey struct is included in two lists: the client->watched_keys list,
 * and db->watched_keys dict (each value in that dict is a list of watchedKey structs).
 * This is done to avoid the need for listSearchKey and dictFind when we remove from the list. */
typedef struct watchedKey {
    listNode node;
    robj *key;
    redisDb *db;
    client *client;
    unsigned expired:1; /* Flag that we're watching an already expired key. */
} watchedKey;
```

索引是**双向**的：

- `db->watched_keys`：key → 监听它的 watchedKey 链表（**按库隔离**，跨 SELECT 的 WATCH 互不影响）；
- `client->watched_keys`：客户端自己监听的 watchedKey 列表，用于断开/清理时反查。

**监听**（multi.c#watchForKey）：同客户端同库重复 WATCH 同一个键会被去重；键不存在也能 WATCH（字典里直接建条目），并对"WATCH 时刻就已过期"的键打 `expired` 标记（7.0 起，用于过期键的正确性处理）。**WATCH 不能写在 MULTI 里**，且客户端已经 dirty 时 WATCH 直接返回 OK 空转——两条限制都出自 multi.c#watchCommand（"No point in watching if the client is already dirty."）。

**弄脏**（multi.c#touchWatchedKey）：任何对键的修改（写命令路径上触发，FLUSHDB/FLUSHALL/SWAPDB 走 multi.c#touchAllWatchedKeysInDb）都会：

```c
    /* Mark all the clients watching this key as CLIENT_DIRTY_CAS */
    ...
    c->flags |= CLIENT_DIRTY_CAS;
    /* As the client is marked as dirty, there is no point in getting here
     * again in case that key (or others) are modified again ... */
    unwatchAllKeys(c);
```

注意两点：**包括发起写命令的客户端自己**（事务外写了自己 WATCH 的键，自己的 EXEC 也会失败）；标脏后立即 unwatch，后续修改不再触发遍历。

**裁决**（multi.c#execCommand）：

- EXEC 前先查 `isWatchedKeyExpired`——监听的键在 WATCH 之后**过期**了，同样算脏（源码注释："EXEC with expired watched key is disallowed"）；
- 脏了 → 返回 nil 数组（RESP2 的 null multi-bulk / RESP3 的 null）+ `discardTransaction` 清理；没脏 → `unwatchAllKeys` 后逐条执行（源码注释 "Unwatch ASAP otherwise we'll waste CPU cycles"）。

**自动取消**：EXEC 或 DISCARD 之后全部取消（官方文档口径）；连接断开时，该连接上所有 WATCH 自动取消（freeClient 清理路径 + 官方文档口径）。所以正常使用**不需要手动 UNWATCH**，它是给"WATCH 了但放弃提交"的场景准备的，顺带清除 dirty 标记。

### 3.3 实践：库存扣减的 CAS 重试循环

```mermaid
flowchart TD
    A["WATCH stock"] --> B["GET stock"]
    B --> C{"stock >= delta？"}
    C -->|否| D["UNWATCH<br/>返回扣减失败"]
    C -->|是| E["MULTI → SET stock new → EXEC"]
    E --> F{"exec 返回 nil？"}
    F -->|否| G["扣减成功"]
    F -->|是| H["CAS 失败：被并发修改"]
    H --> I["退避一小段"]
    I -->|"重试次数未耗尽"| A
    I -->|耗尽| J["放弃或降级"]
```

Java（Jedis 风格）示例：

```java
public boolean deductStock(Jedis jedis, String key, int delta) {
    for (int retry = 0; retry < 3; retry++) {
        jedis.watch(key);
        String raw = jedis.get(key);
        int stock = raw == null ? 0 : Integer.parseInt(raw);
        if (stock < delta) {
            jedis.unwatch();
            return false;                       // 库存不足，不是 CAS 失败
        }
        Transaction tx = jedis.multi();
        tx.set(key, String.valueOf(stock - delta));
        List<Object> res = tx.exec();           // 期间键被修改 → null
        if (res != null) return true;           // 提交成功
        LockSupport.parkNanos(200_000);         // 失败退避后重试
    }
    return false;
}
```

官方 transactions 文档给出的 CAS 示例就是同型结构：WATCH → 读值 → MULTI/SET/EXEC → 失败重试。

### 3.4 边界与追问

| 边界 | 说明 | 应对 |
| --- | --- | --- |
| 不比较值，只看"碰没碰" | A→B→A 的 ABA 变化同样判失败——**保守但正确** | 需要"值没变就提交"语义时，WATCH 一个版本号字段一起提交 |
| 粒度是整个 key | 键上任何字段/成员变化都算碰 | 用更细的版本计数器作为 WATCH 对象 |
| 自伤 | 事务外写了自己 WATCH 的键，自己也会被标脏 | 失败分支记得 `discardTransaction` 已清理标志，可直接重新 WATCH |
| 惊群 | 热点键被几百个客户端 WATCH，一次写全部标脏 → 全部重试 | 高争用场景换 Lua（第 10.2 有对比表） |
| 无写路径开销时零成本 | multi.c#touchWatchedKey 开头 `if (dictSize(db->watched_keys) == 0) return;` | 没人 WATCH 时写命令几乎无额外代价 |

**追问：EXEC 失败（nil）后需要 UNWATCH 吗？**
不需要。`discardTransaction` 会清掉 `CLIENT_DIRTY_CAS/CLIENT_DIRTY_EXEC/MULTI` 并取消所有监听，客户端直接开始新一轮 WATCH 即可。

**追问：WATCH 解决了 MULTI 的什么缺陷？**
MULTI 只保证"一批命令原子执行"，保证不了"执行前的数据没被人动过"。WATCH 把"提交"变成条件提交，等价于数据库的乐观锁。

---

## 4. MULTI 内的隔离语义：攒批 ≠ 隔离

### 4.1 结论

**MULTI 到 EXEC 之间只是攒批，其他客户端的命令可以随意插入执行**；事务里读命令拿到的是 **EXEC 执行时刻**的数据，不是 MULTI 时刻的。唯一的隔离保证在 EXEC 的执行窗口内（官方引文见 2.5）。

### 4.2 机制与时序示例

入队阶段只是把 `argv` 存进 `mstate.commands`（2.2 源码），不执行任何逻辑。读命令同样如此——EXEC 时才真正去读内存：

```mermaid
sequenceDiagram
    participant A as 客户端 A
    participant R as Redis
    participant B as 客户端 B
    A->>R: MULTI
    A->>R: GET stock（只入队，未执行）
    B->>R: SET stock 0（立即执行）
    A->>R: EXEC
    R-->>A: GET 的结果 = 0（B 写入后的值）
```

可复现会话：

```text
# 客户端 A                          # 客户端 B
127.0.0.1:6379> SET stock 100
OK
127.0.0.1:6379> MULTI
OK
127.0.0.1:6379(TX)> GET stock
QUEUED
                                    127.0.0.1:6379> SET stock 0
                                    OK
127.0.0.1:6379(TX)> EXEC
1) "0"        ← 读到的是 EXEC 时刻的值，不是 MULTI 时刻的 100
```

### 4.3 与 WATCH 的配合、ABA 场景

由此推出一个关键推论：**"读-判断-写"放进纯 MULTI 是错的**——读到的值可能是 EXEC 时刻的任意值，判断必然失真：

```text
# 错误模式：库存判断与扣减都在 MULTI 里，但没有 WATCH
MULTI
GET stock                 # 读到的可能是 EXEC 时刻被并发改过的值
# 客户端没法在入队阶段做判断（命令只会原样入队）
```

正确姿势二选一：

1. **WATCH + MULTI**：判断放在事务**外**（WATCH 之后、MULTI 之前），EXEC 前数据被改则整体作废重试（第 3 章）；
2. **Lua**：判断放在脚本**内**，执行体独占主线程，天然免竞态（第 5 章）。

**ABA 与 WATCH**：WATCH 不保存值快照，任何修改都算"碰"。所以 A→B→A 的变化会被当作冲突处理——对乐观锁来说这是保守正确（宁可多重试，不可放过冲突）。反过来，如果业务需要"只要值等于我读到的那个就提交"，WATCH 表达不了，要用版本号字段一起 WATCH，或者用 Lua 在脚本内做值比较。

### 4.4 实践与追问

- **经典错误**：读在 MULTI 之前、写在事务里，以为整段原子——其实"读"根本不在保护范围内，竞态窗口在 READ 和 EXEC 之间。
- **事务与 pipeline 混用**：官方文档明确 2.6.5 之后这个组合变得简单——`MULTI ... EXEC` 整段一次性发送、稍后一次性读取全部回复；入队错误会让 EXEC 以 EXECABORT 收尾，客户端读到最后一条即可判断整批作废。
- **追问：EXEC 执行窗口内能被打断吗？** 不能。窗口内所有其他客户端请求不会被服务（官方保证），所以窗口长度本身就是全局停顿长度——不要把慢命令（`SORT`、大集合 `SMEMBERS`）塞进事务。

---

## 5. Lua 脚本：把判断逻辑搬进原子执行体

### 5.1 结论

**脚本是跑在服务端的短函数**：原子性来自"执行期间所有服务器活动被阻塞"，逻辑能力来自 Lua。但它**不是事务**——`redis.call` 出错时脚本中止，**之前已执行的写已生效且不会被撤销**；`redis.pcall` 把错误交回脚本处理，可以优雅降级。

### 5.2 机制

**执行路径**：EVAL → scripting.c#evalGenericCommand——按 SHA1 查脚本缓存（没有则编译并缓存），随后执行，返回值经 RESP 转换回给客户端。脚本缓存独立于数据，`SCRIPT LOAD` 可预加载、`EVALSHA` 用摘要调用（缓存未命中回 `-NOSCRIPT`）、`SCRIPT EXISTS` 探测、`SCRIPT FLUSH` 清空。

**解释器生命周期**：5.0 起，每次 EVAL 使用一个**新创建的 Lua 解释器**、脚本结束后销毁，因此全局变量不跨脚本存活、脚本之间没有共享状态（此内部实现本次未能逐行核验 scripting.c 原文，为官方文档与公开资料的既有口径，待核验）。对使用者的实际意义只有一条：**别指望全局变量，所有状态从 KEYS/ARGV 进、从 return 出**。

**原子性的准确表述**。官方 eval-intro 文档原文：

> Redis 保证脚本的原子执行。在执行脚本期间，所有服务器活动在其整个运行时都会被阻塞。这些语义意味着脚本的所有效果要么尚未发生，要么已经发生。

这句话要拆开读，否则容易推出错误结论：

| 视角 | 语义 | 是否成立 |
| --- | --- | --- |
| 外部观察者 | 执行窗口内无并发、无中间可见状态；脚本要么没跑、要么跑完 | ✅ 这是"原子"的全部含义 |
| 内部执行流 | `redis.call` 出错 → 脚本中止 → **之前已执行的写保留生效**（没有 undo） | ✅ 保留；所以"所有效果要么尚未发生要么已经发生"描述的是脚本**正常完成**的时刻 |
| 事务语义 | 回滚、隔离级别 | ❌ 不存在 |

**`redis.call` vs `redis.pcall`**（官方文档口径）：

> 两者几乎完全相同……两者的区别在于如何处理运行时错误：从调用 `redis.call()` 函数引发的错误直接返回给执行该脚本的客户端。相反，调用 `redis.pcall()` 函数时遇到的错误会返回到脚本的执行上下文，以便进行可能的处理。

实践原则：**预期内的失败用 pcall 捕获并返回错误码，预期外的错误让它抛出去**（中止脚本本身就是止损——别把半途状态继续写下去）。

**maxmemory 边界**（官方文档口径）：脚本执行中遇到第一个需要额外内存的写命令会直接中止脚本（除非用 pcall 捕获）；例外是第一个写不占新内存（如 `DEL`、`LREM`）时，脚本所有命令都会被允许执行完以保证原子性。

**全局变量**：脚本规则上禁用——EVAL 每次新解释器，全局变量写完就丢，徒增内存；Functions 用持久解释器，设置全局变量会被直接禁止（官方 Functions 文档口径，未逐行核验）。需要跨调用的状态请放 Redis 数据结构里。

### 5.3 随机命令的限制：历史的严谨，今天的自由

效果复制（第 6 章）普及之前，脚本必须是**纯函数**：相同输入数据集必须产生相同的写命令序列。官方文档对"随机命令"的规则：

> 如果脚本在调用了 `RANDOMKEY`、`SRANDMEMBER`、`TIME` 等 Redis 随机命令之后又调用了可以修改数据集的 Redis 命令，Redis 将以错误阻塞脚本。这意味着不修改数据集的只读脚本可以调用这些命令。请注意，随机命令不一定意味着使用随机数的命令：任何非确定性命令都被视为随机命令（这方面最好的例子是 `TIME` 命令）。

antirez 在 3.2 效果复制的发布文章里解释了动机：*When replicating scripts we need that each script is a pure function. Scripts executed with the same initial dataset, must produce always the same result… Redis detects this dangerous condition and stops the script as soon as the first write command is going to be called.*

配套的确定性改造还包括：

- `math.random`/`math.randomseed` 被重写：每次脚本执行使用相同种子，且输出保证跨 32/64 位、大小端架构一致；
- 4.x 会把返回顺序不定的命令（如 `SMEMBERS`）在交给 Lua 前**排序**，5.0 起效果复制成为默认后不再需要排序——升级时注意依赖该排序行为的旧脚本（AWS 兼容性表也列出了这一差异）；
- 经典绕法：把"随机性"作为 ARGV 从客户端传入（如种子），脚本本身保持确定。

**7.0 之后，逐字复制被移除、效果复制是唯一模式，上述限制整体消失**——脚本里可以自由使用 `TIME`/`SRANDMEMBER`。但"脚本效果确定性"仍值得保留为编写习惯：让重试、对账、排障更可预期。

### 5.4 边界与代价

| 边界 | 说明 | 应对 |
| --- | --- | --- |
| 长脚本阻塞一切 | 脚本运行期间所有服务器活动被阻塞，等于一次全局停顿（见 [事件循环与线程模型](event-loop-and-io-threads.md)） | 目标 <1ms；超时兜底见第 8 章 |
| 脚本缓存只增不减 | 按 SHA1 缓存全部执行过的脚本，内容常驻内存；动态拼接参数生成海量"新脚本"是反模式 | 参数一律走 ARGV；必要时 `SCRIPT FLUSH` |
| Cluster 必须显式声明 KEYS | 官方文档：**"脚本访问的所有键名都必须显式地作为输入键参数提供。脚本只能访问作为输入参数提供的键名所对应的键。脚本绝不能访问通过程序生成名称或根据数据库中存储的数据结构内容生成的键"** | 见 [Cluster 分片](cluster-and-sharding.md)；hash tag 保证同槽 |
| shebang 与跨槽 | 7.0 起脚本可带 `#!lua` 元数据行；官方口径："没有 `#!` 的脚本可以运行访问属于不同集群哈希槽的键的命令，而有 `#!` 的脚本会继承默认标志，因此不能" | 声明 flags（`no-writes`、`allow-stale` 等）后按 flag 语义限制 |
| nil 转换坑 | `redis.call('GET', k)` 对不存在的键返回的是 Lua 的 **false 而非 nil**（RESP nil → Lua false 的转换规则，官方 Lua API 文档口径），`== nil` 判断永远不成立 | 统一用 `tonumber(redis.call('GET', k) or '0')` 归一化 |

### 5.5 实践与追问

- **KEYS/ARGV 约定**：KEYS 只放键名，业务参数全走 ARGV——Cluster 路由、审计、脚本复用都依赖这条约定。
- **返回值设计**：返回机器可读的数值/表，错误用约定码（如 `-1` 库存不足、`-2` 重复请求），别返回大段文本。
- **追问：脚本原子，还需要 WATCH 吗？**
  脚本把"读-判断-写"压缩进一个执行体，不需要 CAS 重试；但脚本执行期间**全服务停顿**，WATCH 方案不阻塞其他客户端、失败代价只是重试。低争用 + 逻辑简单 → WATCH；高争用热点 + 复杂判定 → Lua（对比表见 10.2）。
- **追问：脚本中途出错，怎么保证不脏库？**
  保证不了"零效果"，只能缩小出错窗口：把所有校验放在第一条写命令之前，出错就 return；预期错误用 pcall 捕获返回错误码。

---

## 6. 脚本的复制模式：从整体复制到效果复制

### 6.1 结论与演进时间线

| 版本 | 复制行为 | 关键变化 |
| --- | --- | --- |
| < 3.2 | 仅**逐字复制**（脚本整体作为脚本命令传播，副本/AOF 重放脚本） | 要求脚本纯函数；随机命令 + 写 → 阻止 |
| 3.2 | 引入**效果复制**（opt-in） | `lua-replicate-commands` 配置 + `redis.replicate_commands()` Lua API + `redis.set_repl()` |
| 5.0 | **效果复制成为默认模式** | 随机命令限制基本消失；`replicate_commands()` 仍可调用（AWS 兼容性表佐证："Scripts are replicated by effects instead of re-executing the script on the replica"） |
| 7.0 | **逐字复制整体移除，效果复制是唯一模式** | `replicate_commands()` 弃用但调用恒成功；`lua-replicate-commands` 进入废弃清单（config.c#deprecated_configs，7.4 源码实测：`{"lua-replicate-commands", 2, 2}`）；`SCRIPT LOAD`/`SCRIPT FLUSH` 不再向副本传播（AWS 兼容性表） |

> 注意一个流传较广的误传：`redis.replicate_commands()` 的引入版本是 **3.2**，不是 5.0；5.0 变化的是"默认值"，7.0 变化的是"唯一性"。（官方 eval-intro 文档原文："Verbatim script replication was the only mode supported until Redis 3.2, in which effects replication was added… In Redis 5.0, effects replication became the default mode. As of Redis 7.0, verbatim replication is no longer supported."）

### 6.2 两种模式的机制与取舍

| 维度 | 逐字复制（< 7.0） | 效果复制（3.2 opt-in → 5.0 默认 → 7.0 唯一） |
| --- | --- | --- |
| 传播内容 | 脚本本身（EVALSHA/EVAL） | 脚本执行期间实际修改数据集的写命令，**执行完毕后包装成一个 MULTI/EXEC 事务**发给副本与 AOF（官方文档口径） |
| 对脚本的要求 | 纯函数：相同输入 → 相同写序列；随机命令 + 写被阻止 | 无确定性要求，`TIME`/`SRANDMEMBER` 可自由使用；Lua PRNG 每次调用重新播种 |
| 副本侧开销 | 重放脚本（CPU 重复计算） | 只执行少量命令 |
| 流量特征 | 大量写的小脚本 → **省带宽**（antirez 的 100 万次 LPUSH 反例）；大计算小效果 → 副本白算 | 反之：效果大 → 复制流量/AOF 增大（AWS 明确提示 "may increase the amount of data replicated"） |
| 一致性 | 依赖脚本可重放性 | "根据定义是确定性的，因此不需要特殊考虑"（官方口径） |

**对主从一致性与内存的实际影响**：

- **副本不再需要脚本缓存**。7.0 之前 `EVALSHA` 打到副本可能回 `-NOSCRIPT`、主从切换后脚本缓存丢失是经典坑；效果复制下副本执行的只是命令，这个坑不复存在。副作用是 7.0 起 `SCRIPT LOAD` 不再传播——主上预加载的脚本，副本没有，但因为副本根本不执行脚本，这不构成一致性问题。
- **AOF/复制流量从"脚本大小"变成"效果大小"**。一个循环写 10 万次的脚本，AOF 里现在是 10 万条命令——大 key 批处理类脚本要重新评估 AOF 体积与重放时间；反过来统计聚合类脚本（读 100 万写 1 次）流量骤减。
- **副本 CPU 下降**，脚本重计算的成本只发生在主节点。

### 6.3 set_repl：选择性复制效果（3.2+，仅脚本可用）

官方 Lua API 文档口径：`redis.set_repl()` 控制后续写命令的复制去向，可取 `REPL_ALL`（默认，AOF + 副本）/ `REPL_AOF` / `REPL_REPLICA` / `REPL_NONE`。典型用途是"中间值只留在主节点"：

```lua
redis.call('SUNIONSTORE', 'tmp:inter', KEYS[1], KEYS[2])  -- 中间结果
redis.set_repl(redis.REPL_NONE)
redis.call('SUNIONSTORE', 'tmp:work', 'tmp:inter', KEYS[3])  -- 只在主上存在
redis.set_repl(redis.REPL_ALL)
redis.call('DEL', 'tmp:work')
return redis.call('SCARD', 'tmp:inter')
```

注意两点：这是高级特性，误用会破坏"主/副本/AOF 逻辑内容一致"的契约；**Functions 中不可用**（官方文档明确标注 "Available in functions: no"）。

### 6.4 实践

- 升级 7.x 的脚本存量检查清单：① 删掉不再需要的 `redis.replicate_commands()`（现在恒返回 true）；② 重新评估"靠整体复制省带宽"的脚本的复制/AOF 流量；③ 检查依赖 `SMEMBERS` 等命令 4.x 排序行为的比较逻辑；④ `SCRIPT LOAD` 的预加载逻辑只对主节点有意义。
- 编写新脚本时默认按效果复制的世界设计：不要为"副本重放"做任何特殊处理，但保持业务效果确定。

---

## 7. Functions：把脚本变成可管理的资产（7.0+）

### 7.1 结论

Functions = **命名库 + 静态 flags + 服务端持久化的脚本资产**。它解决 EVAL 的三大工程问题：脚本散落在调用方不可管理、不可版本化、缓存随重启/切换不可预期。

### 7.2 library 概念与命令族

库是元数据 + 函数集合（functions.c#functionsLibCtx）：

```c
struct functionsLibCtx {
    dict *libraries;     /* Library name -> Library object */
    dict *functions;     /* Function name -> Function object */
    size_t cache_memory; /* Overhead memory used by all the functions */
    dict *engines_stats; /* Per engine statistics */
};
```

- **命名空间**：库有名字（`[a-zA-Z0-9_]`，functions.c#functionsVerifyName），函数名全局唯一（重名报 `"Function %s already exists"`）；shebang 首行声明引擎与库名：`#!lua name=mylib`（省略 engine 时默认 lua）。
- **引擎抽象**：引擎在启动时注册（functions.c#functionsInit → `luaEngineInitEngine()`），当前内置 Lua 5.1；每个引擎持有自己的"脚本客户端"（标记 `CLIENT_SCRIPT`、`CLIENT_DENY_BLOCKING`），FCALL 执行走 functions.c#scriptPrepareForRun + `engine->call`。
- **加载即 CPU 活**：FUNCTION LOAD 的编译有 500ms 预算（`#define LOAD_TIMEOUT_MS 500`；复制流上 `mustObeyClient` 的客户端不设限）——防止巨型库阻塞主线程。

命令族速查：

| 命令 | 职责 | 要点 |
| --- | --- | --- |
| `FUNCTION LOAD [REPLACE] <code>` | 加载库 | REPLACES 幂等发布；成功回库名；是写命令（见 7.3） |
| `FCALL f key... arg...` / `FCALL_RO` | 调用 | FCALL_RO 以只读模式执行（写命令运行期被拒），常配合 `no-writes` flag |
| `FUNCTION LIST [LIBRARYNAME pattern] [WITHCODE]` | 列库 | 巡检/对账 |
| `FUNCTION DELETE <lib>` | 删库 | 库级粒度，不能只删单个函数 |
| `FUNCTION FLUSH [ASYNC|SYNC]` | 清空 | 默认跟随 `lazyfree-lazy-user-flush` |
| `FUNCTION STATS` | 观测 | 返回 running_script（名称/命令/时长 ms）与各引擎库/函数计数 |
| `FUNCTION DUMP` / `RESTORE [FLUSH\|APPEND\|REPLACE]` | 导出/导入 | DUMP 产物是 RDB 编码 + crc64（functions.c#functionDumpCommand 调 `rdbSaveFunctions`）；RESTORE 默认 APPEND，拒绝 pre-GA 格式 |
| `FUNCTION KILL` | 杀运行中的函数 | 同 SCRIPT KILL 条件，见第 8 章 |

**flags**：在注册函数时声明，FCALL 时由 functions.c#fcallGetCommandFlags → `scriptFlagsToCmdFlags` 动态翻译成命令级 flag——所以 ACL 判定、副本服务、 stale 读等语义都按 flag 走。已核验的 flag 名（官方 eval-intro 示例原文 `#!lua flags=no-writes,allow-stale`）：`no-writes`、`allow-stale`；另有 `no-cluster`、`allow-cross-slot-keys`（官方 Functions 文档口径）。EVAL 脚本 7.0 起同样支持 shebang 声明 flags。

### 7.3 持久化与复制

- **FUNCTION LOAD 本身是写命令**：functions.c 在 LOAD/DELETE/RESTORE/FLUSH 后 `server.dirty++`，源码注释 "Indicate that the command changed the data so it will be replicated and counted as a data change (for persistence configuration)"——即 LOAD 命令本身进 AOF、按命令流传给副本。
- **RDB 携带函数库**：`rdbSaveFunctions` 把每个库的"库名/引擎名/代码"作为 aux 信息写进 RDB；重启加载时由 rdb.c 的 aux 字段路径恢复（rdb.c 路径未逐行核验）。AOF 里则靠重放 FUNCTION LOAD 命令恢复。
- **对照 EVAL 缓存**：脚本缓存不持久化、7.0 起不再传副本——重启后主节点自己也要重新 LOAD/预加载才能 EVALSHA。这是 Functions 与 EVAL 在可靠性上最实质的差别。

| 维度 | EVAL 脚本缓存 | Functions |
| --- | --- | --- |
| 持久化 | ❌ 重启即空 | ✅ 随 RDB aux / AOF 命令恢复 |
| 复制 | 7.0 起不传播 | ✅ FUNCTION LOAD 作为写命令传播 |
| 命名/版本管理 | 无（按 SHA1） | 库名 + 函数名，可 Git 管理 |
| flags | 7.0 起可 shebang 声明 | ✅ 库级静态声明 |
| 粒度 | 单脚本 | 库（LOAD REPLACE 整体发布） |
| 调用 | EVAL / EVALSHA | FCALL / FCALL_RO |

### 7.4 迁移脚本资产的做法

把散落的 EVAL 收敛成资产的标准路径：

1. **库文件化**：所有脚本按业务域收敛为 `.lua` 库文件（shebang + `redis.register_function`），进 Git 走评审；
2. **发布**：部署流水线执行 `FUNCTION LOAD REPLACE <lib>`——同一库名整体替换，幂等；
3. **调用改造**：`EVALSHA <sha>` → `FCALL lib.func numkeys key... arg...`；
4. **实例间迁移/扩容**：旧实例 `FUNCTION DUMP` → 新实例 `FUNCTION RESTORE`（默认 APPEND，全量替换用 REPLACE）；
5. **兼容期**：FCALL 与 EVAL 可以并存，按调用方灰度切换。

注意事项：FUNCTION DELETE 是库级操作，想改单个函数要整库 REPLACE；FUNCTION FLUSH 会清掉全部库，重放 AOF/RDB 才能恢复，生产上慎用（ASYNC 缓解阻塞）。

### 7.5 实践与追问

- **什么时候不需要 Functions**：一次性 ad-hoc 运维脚本、驱动尚未升级到 7.x——EVAL 就够；一旦脚本要长期维护、多实例部署、被多个服务共享，Functions 的管理收益立刻体现。
- **排查运行中的函数**：`FUNCTION STATS` 的 `running_script` 给出名称、来源命令与已运行毫秒数——比翻日志快。
- **追问：Functions 会取代 EVAL 吗？** 不会移除（官方口径同事务的处境类似），但官方推荐新资产用 Functions 管理；EVAL 保持"即写即跑"的灵活性。

---

## 8. 脚本超时治理：busy-reply-threshold 与 SCRIPT KILL

### 8.1 结论

脚本/函数执行超过 `busy-reply-threshold`（默认 5000ms；旧名 `lua-time-limit`，7.0 起改名、旧名保留为别名）后，Redis 开始对大多数命令回 **BUSY** 错误，只放行极少数命令；**只有还没执行过写命令的脚本才能被 KILL**，已经写了的只能等它自然结束或 `SHUTDOWN NOSAVE`。

redis.conf（7.4）原文口径：

> If the maximum execution time is reached Redis will start to reply to most commands with a BUSY error. In this state Redis will only allow a handful of commands to be executed. For instance, SCRIPT KILL, FUNCTION KILL, SHUTDOWN NOSAVE and possibly some module specific 'allow-busy' commands. SCRIPT KILL and FUNCTION KILL will only be able to stop a script that did not yet call any write commands, so SHUTDOWN NOSAVE may be the only way to stop the server in the case a write command was already issued by the script when the user doesn't want to wait for the natural termination of the script. The default is 5 seconds. It is possible to set it to 0 or a negative value to disable this mechanism… Note that in the past this config had a different name, which is now an alias, so both of these do the same: `lua-time-limit 5000` / `busy-reply-threshold 5000`.

为什么 KILL 有这个限制？官方 eval-intro 文档解释：

> `SCRIPT KILL` 命令只能用于执行期间未修改数据集的脚本（因为停止只读脚本不会违反脚本引擎的原子性保证）。

反过来，脚本已写入数据后强杀，等于把"部分效果"固化——违反原子性契约，所以服务端拒绝，只剩 SHUTDOWN NOSAVE（放弃未持久化数据重启）这一条路。

### 8.2 现场处理流程

```mermaid
flowchart TD
    A["BUSY 错误激增"] --> B["FUNCTION STATS / 日志<br/>确认运行中的脚本与时长"]
    B --> C{"脚本是否已执行写命令？"}
    C -->|无写| D["SCRIPT KILL / FUNCTION KILL<br/>脚本中止，无副作用"]
    C -->|已写| E{"能否等待自然结束？"}
    E -->|能| F["等待结束<br/>调用方按错误重试/补偿"]
    E -->|不能<br/>明显死循环| G["SHUTDOWN NOSAVE<br/>丢弃未持久化数据重启"]
    D --> H["复盘：脚本来源、循环边界、KEYS 规模"]
```

实操提示：确认"是否已写"没有直接命令，靠 `FUNCTION STATS` 的运行时长 + 脚本代码人工判断；拿不准时先等几秒（正常业务脚本多半会自然结束），确认死循环再动手。

### 8.3 实践与追问

- **阈值不建议调大**：5s 意味着全局停顿 5s，多数线上系统等不了；它应该是**兜底**，正常脚本目标 <1ms。
- **监控**：BUSY 错误率、`FUNCTION STATS` 采样、慢查询（slowlog）三处对账。
- **追问：KILL 之后，脚本里已执行的写怎么办？** KILL 成功的前提就是"无写"，所以不存在这个状态；已写的场景 KILL 必然失败，等待自然结束后由调用方按返回错误做补偿。
- **追问：BUSY 期间主从复制会断吗？** 复制链路是主节点主动推流，不受 BUSY 影响；但主节点阻塞期间的新写命令会积压，恢复后集中发出——从库延迟会在脚本结束后瞬间抬高。

---

## 9. Pipeline：不是原子性，是吞吐工具

### 9.1 结论与机制

**Pipeline 是纯客户端行为**：把一批命令一次写出、不等单条响应、按发送顺序收齐回复。服务端仍逐条执行，**两条命令之间可能插入其他客户端的命令**——pipeline 没有任何原子性。收益全部来自 RTT 摊薄：

| 模式 | 100 条命令总耗时估算（RTT=1ms，单条执行 0.05ms） |
| --- | --- |
| 逐条串行 | 100 × (1 + 0.05) ≈ **105 ms** |
| Pipeline | 1 × 1 + 100 × 0.05 ≈ **6 ms** |

RTT 越大摊薄越夸张：跨机房 RTT=20ms 时，串行 100 条 ≈ 2.1s，pipeline ≈ 21ms。吞吐上限从 `1 / (RTT + exec)` 变成约 `1 / exec`，瓶颈转移到服务端执行与网络带宽。

pipeline 与事务的官方组合口径见 4.4：`MULTI ... EXEC` 整段一次发送、一次读取。

### 9.2 边界与风险

| 风险 | 机制 | 应对 |
| --- | --- | --- |
| 服务端输出缓冲膨胀 | 一批的回复要全部缓冲到客户端输出缓冲区；普通客户端的 `client-output-buffer-limit` 默认**不设限** | 单批控制在 500~1000 条；读一批再发下一批 |
| 服务端输入积压 | 客户端不读响应期间，连接的输入/输出队列持续占用内存 | 同上；监控 `client list` 的 `qbuf/oll` |
| 误当原子性用 | 命令间可插队，GET-判断-SET 在 pipeline 里照样有竞态 | 需要原子就 MULTI/Lua，见 9.3 对比表 |
| Cluster 路由 | pipeline 中的命令相互独立、逐条按槽路由，客户端需**按目标节点分组发送**；各客户端实现差异较大 | key 设计聚槽（hash tag），见 [Cluster 分片](cluster-and-sharding.md)；跨节点批量的收益按"最慢节点"取 |
| MOVED/ASK 放大 | pipeline 中一条命令重定向，整批链路要处理重试 | 客户端先建立槽位表再批量；重定向少的场景收益最大 |

### 9.3 三方对比表

| 维度 | Pipeline | MULTI/EXEC（+WATCH） | Lua 脚本 / Functions |
| --- | --- | --- | --- |
| 目的 | 吞吐（摊 RTT） | 原子批 + 条件提交（CAS） | 原子复合逻辑 |
| 原子性 | ❌ 命令间可插队 | ✅ EXEC 执行窗口 | ✅ 执行体独占 |
| 条件逻辑 | ❌ | ❌（WATCH 的判断在事务外） | ✅ |
| 错误处理 | 逐条返回 | 入队错误整体 EXECABORT；运行时错误逐条 | call 中止脚本 / pcall 捕获 |
| 回滚 | ❌ | ❌ | ❌ |
| 失败重试成本 | 低（重发批） | CAS 重试循环，热点下有惊群 | 无重试（脚本内已串行）；超时重试需幂等 |
| 服务端资源风险 | 输出缓冲膨胀 | mstate 积压（客户端不 EXEC） | 长脚本全局停顿 |
| Cluster | 逐条路由、按节点分组 | 全部键同槽 | 全部键同槽 + 显式 KEYS |
| 阻塞其他客户端 | 否 | EXEC 窗口内 | 执行全程 |
| 典型用途 | 批量读写、导入导出 | 配套 WATCH 的读改写 | 锁、库存、限流 |

### 9.4 实践与追问

- **什么时候纯 pipeline**：无原子性诉求的批量读写（缓存预热、批量过期、导入导出）——最轻量，别用 MULTI 冒充。
- **追问：pipeline 里的命令一定连续执行吗？** 不一定。服务端单线程逐条处理，处理你这个 pipeline 的命令间隙，其他客户端的命令可以插入；要"批内不被插入"必须包 MULTI/EXEC 或脚本。
- **追问：pipeline 和 Lua 谁更省 RTT？** 都是 1 次 RTT；但 Lua 把逻辑搬进服务端，还能省下"中间结果的网络往返"（pipeline 拿到中间结果后要自己算再发下一条）。

---

## 10. 实践：高频场景与脚本规范

### 10.1 分布式锁释放

交叉阅读：[分布式锁：Redis、ZooKeeper 与 etcd 的实现与选型](../distributed-systems/distributed-locks.md)（加锁、续期、Redlock 争议在那篇展开，这里只给脚本形态的最小示例）。

```lua
-- KEYS[1]=锁 key，ARGV[1]=持有者唯一标识（uuid）
if redis.call('GET', KEYS[1]) == ARGV[1] then
    return redis.call('DEL', KEYS[1])
end
return 0
```

为什么释放必须用脚本：`GET` 与 `DEL` 之间隔着一个网络往返，锁可能恰好过期被别人持有——不校验就 DEL 会误删别人的锁；脚本把校验与删除压进一个执行体，窗口消失。

### 10.2 库存扣减：WATCH 版 vs Lua 版

```lua
-- KEYS[1]=库存键（Cluster 下配合 hash tag，如 {seckill:1001}:stock）
-- ARGV[1]=扣减数量，ARGV[2]=请求标识（幂等去重用，可接去重集合）
local stock = tonumber(redis.call('GET', KEYS[1]) or '0')
if stock < tonumber(ARGV[1]) then
    return -1                                    -- 库存不足
end
redis.call('DECRBY', KEYS[1], ARGV[1])
return stock - tonumber(ARGV[1])                 -- 剩余库存
```

两种原子形态的实测差异：

| 维度 | WATCH + MULTI（3.3 示例） | Lua（本节） |
| --- | --- | --- |
| 重试 | 并发修改即重试，热点下重试率高 | 零重试，一次执行内串行完成 |
| 热点表现 | 惊群：一次写标脏所有 WATCH 者，全部退避重试 | 稳定：每个请求独立执行，无互相干扰 |
| RTT | 至少 2~3 次往返（WATCH/EXEC/失败重试） | 1 次 |
| 全局停顿 | EXEC 窗口内阻塞 | 脚本全程阻塞（脚本极短则等价） |
| 适用 | 低争用、判断简单、想复用客户端 API | 高争用、判断复杂（幂等集合、多键联动） |

秒杀完整链路（预热 → Lua 扣减 → MQ 异步下单 → 超时回补）见 [Redis 常见面试题总结](summary.md) 10.7。

### 10.3 限流：滑动窗口最小脚本

完整限流方案族（固定窗口/滑动窗口/令牌桶）见 [场景设计](scenario-design-cookbook.md)，这里给可运行的滑动窗口骨架，演示"时间从 ARGV 传入"的规范写法：

```lua
-- KEYS[1]=限流键；ARGV[1]=窗口毫秒；ARGV[2]=窗口内上限
-- ARGV[3]=当前毫秒时间戳（客户端传入，脚本内不用 TIME）
-- ARGV[4]=请求唯一串（防成员碰撞）
local cutoff = tonumber(ARGV[3]) - tonumber(ARGV[1])
redis.call('ZREMRANGEBYSCORE', KEYS[1], '-inf', cutoff)
local n = redis.call('ZCARD', KEYS[1])
if n >= tonumber(ARGV[2]) then return 0 end
redis.call('ZADD', KEYS[1], ARGV[3], ARGV[3] .. '-' .. ARGV[4])
redis.call('PEXPIRE', KEYS[1], ARGV[1])          -- 兜底内存，窗口后自清理
return tonumber(ARGV[2]) - n                      -- 剩余额度
```

要点：时间由客户端传入而不是调 `TIME`，让脚本保持效果确定（也兼容旧版本逐字复制的限制）；`ZREMRANGEBYSCORE` + `PEXPIRE` 双保险控内存；返回剩余额度方便调用方做 NRU 头。

### 10.4 脚本编写规范清单

| # | 规范 | 反例/代价 |
| --- | --- | --- |
| 1 | 短小：目标 <1ms，禁止脚本内循环大集合 | 全局停顿；BUSY；只能 SHUTDOWN NOSAVE |
| 2 | KEYS 显式传入，绝不拼 key 进脚本体 | Cluster 无法路由；脚本缓存膨胀 |
| 3 | 无随机写：随机/时间由 ARGV 传入 | 效果不确定；旧版本下直接被阻止 |
| 4 | 幂等：超时重试、重复提交不产生二次效果 | 网络抖动下双扣库存 |
| 5 | 禁用全局变量，`math.random` 不用于业务数据 | 状态丢失（EVAL）或直接报错（Functions） |
| 6 | 错误策略明确：预期错误 pcall 捕获返回错误码；非预期让它抛 | 静默吞错把半途状态写完整 |
| 7 | 校验全部前置到第一条写命令之前 | 脚本中止后之前的写已生效、无法撤销 |
| 8 | nil 归一化：`tonumber(redis.call(...) or '0')` | `== nil` 永远不成立（RESP nil → Lua false） |
| 9 | 返回机器可读数值/表，错误用约定码 | 调用方解析文本，脆 |
| 10 | Cluster 下全键同槽（hash tag）+ 按 flag 声明（`no-writes` 等） | 跨槽报错；副本上误写 |

---

## 11. 选型判断：什么时候用哪种形态

### 11.1 决策表

| 你的需求 | 推荐 | 理由 |
| --- | --- | --- |
| 一批写命令同时生效，无逻辑 | **MULTI/EXEC** | 最简单；EXEC 窗口原子 |
| 读-判断-写，要防竞态、防超卖 | **Lua / Functions** | 原子 + 条件逻辑，零重试 |
| 只为减少 RTT，无原子诉求 | **Pipeline** | 最轻量，服务端零额外机制 |
| CAS 但不想阻塞其他客户端 | **WATCH + MULTI** | 脚本阻塞全服务，WATCH 只让重试者付出代价 |
| 低争用、偶发冲突可接受 | WATCH + MULTI | 重试率低，无脚本维护成本 |
| 高争用热点、复杂判定 | Lua / Functions | 无惊群；逻辑内聚 |
| 脚本要长期维护、多实例部署 | **Functions** | 命名、持久化、版本管理、flags |
| 一次性 ad-hoc 操作 | EVAL | 即写即跑 |
| 强一致账务（要回滚、要隔离级别） | **都不要，用数据库事务** | Redis 无回滚、无隔离级别、异步复制可丢尾 |

### 11.2 反模式清单

- 在 MULTI 里做"读-判断-写"（读拿到的是 EXEC 时刻的值，且无法在入队阶段判断）；
- 用 pipeline 期望原子性（命令间可插队）；
- 把业务参数拼进脚本体（脚本缓存膨胀 + NOSCRIPT 风暴）；
- 长脚本循环处理大集合（BUSY → SHUTDOWN NOSAVE 的死亡螺旋）;
- Cluster 上不带 KEYS 的脚本、跨槽写；
- 依赖脚本"回滚"（不存在）或把 WATCH 的 ABA 宽容当特性。

---

## 12. 高频追问集

**Q1：Redis 事务支持回滚吗？为什么？**
不支持。官方理由：能失败的命令只有语法错和类型错两类，都是开发期应暴露的编程错误；回滚救不了语义错误（INCR 加错了数）；不做回滚让内部更简单更快。引用原文见 2.4。

**Q2：EXEC 返回 nil 和 EXECABORT 有什么区别？**
nil = WATCH 的键被修改（CAS 失败），"technically not an error but a special behavior"（multi.c#execCommand 注释）；EXECABORT = 入队阶段有命令报错，整批作废。前者重试，后者查代码。

**Q3：事务里的读命令读到的是什么时刻的数据？**
EXEC 执行时刻的。MULTI 到 EXEC 之间其他客户端可以随便写（4.2 时序示例）。

**Q4：Lua 脚本中途出错，之前的写会撤销吗？**
不会。脚本无回滚；原子性指"执行窗口内无中间可见态"，不是"全对或全错"。所以校验要前置到第一条写之前（5.2）。

**Q5：EVALSHA 报 NOSCRIPT 怎么处理？**
标准做法：捕获 NOSCRIPT 后用 EVAL 原文执行一次（Redis 会自动缓存），后续继续 EVALSHA。主从切换/重启后脚本缓存为空，这就是 NOSCRIPT 风暴的来源；用 Functions 则随 RDB/AOF 恢复，天然规避。

**Q6：脚本比事务好在哪？什么时候事务反而更合适？**
脚本有条件逻辑、错误可控、单次 RTT；事务胜在不阻塞语义之外的场景——WATCH 的重试代价只由冲突者承担，且事务里可以放任意非阻塞命令组合、无需维护脚本资产。

**Q7：Cluster 下脚本为什么必须显式传 KEYS？**
两个原因：路由——客户端/代理要靠 KEYS 判断命令发往哪个节点；语义——官方规定脚本只能访问显式传入的键名（5.4 引文），预声明让集群能校验跨槽访问并在故障转移后正确重路由。

**Q8：pipeline 能和 MULTI 混用吗？**
能且推荐：2.6.5 后 `MULTI ... EXEC` 整段一次发送、一次读取；入队错误以 EXECABORT 收尾，读到最后一条即可判断整批作废（官方口径）。

**Q9：脚本超时了，现场怎么处理？**
BUSY 期间先看 `FUNCTION STATS` 定位脚本与时长；未执行过写 → SCRIPT KILL / FUNCTION KILL 无副作用中止；已写 → 等自然结束或 SHUTDOWN NOSAVE（8.2 流程图）。

**Q10：Functions 解决了 EVAL 的什么痛点？什么时候不用换？**
命名库 + 随 RDB/AOF 持久化 + 作为写命令复制 + 静态 flags + 可版本管理（7.3 对比表）。一次性 ad-hoc 脚本、驱动未升级 7.x 时不必换。

---

## 13. 参考资料

- Redis 官方文档 Transactions（redis.io）：两个保证、"Why Redis does not support roll backs?"、WATCH/CAS、2.6.5 行为变更、脚本与事务关系——本文回滚设计口径的原文出处。
- Redis 官方文档 EVAL（eval-intro）与 Lua API（redis.io；中文镜像 redis.ac.cn）：脚本原子性口径、call/pcall、随机命令规则、KEYS 声明、shebang flags、复制模式演进（3.2/5.0/7.0）。
- Redis 官方文档 Functions（redis.io）：库概念、flags、FCALL_RO、持久化口径。
- Redis 7.4 源码（redis/redis 7.4 分支，本仓库写作时逐段核验）：
  - `multi.c`：queueMultiCommand、execCommand、execCommandAbort、watchForKey、touchWatchedKey、touchAllWatchedKeysInDb、unwatchAllKeys、watchCommand、discardTransaction；
  - `functions.c`：functionLoadCommand、fcallCommandGeneric、fcallGetCommandFlags、functionDumpCommand（rdbSaveFunctions）、functionsLibCtx、LOAD_TIMEOUT_MS、functionKillCommand；
  - `config.c`：deprecated_configs 中 `lua-replicate-commands`（7.0 移除逐字复制的佐证）；
  - `redis.conf`（7.4）：busy-reply-threshold 段原文（别名 lua-time-limit、默认 5s、BUSY 行为、KILL 条件）；
  - `scripting.c`（evalGenericCommand、luaRedisGenericCommand、scriptKill）：**本次未能拉取原文逐行核验（raw 地址持续 404），相关行为（解释器生命周期、随机命令检测、KILL 条件）均以官方文档口径为准**；`rdb.c` 的 Functions aux 恢复路径同样未逐行核验。
- antirez, *Recent improvements to Redis Lua scripting*（2015-11）：3.2 效果复制的设计动机、"纯函数"要求与随机命令拦截机制。
- AWS ElastiCache《Major engine version behavior and compatibility differences》：Redis 5.0（脚本默认按效果复制）与 7.0（SCRIPT LOAD/FLUSH 不再传播）行为变化佐证。
- 交叉阅读：[Redis 常见面试题总结](summary.md) 第 8 章、第 10 章；[分布式锁](../distributed-systems/distributed-locks.md)；[场景设计](scenario-design-cookbook.md)；[Cluster 分片](cluster-and-sharding.md)；[事件循环与线程模型](event-loop-and-io-threads.md)。

---

## 14. 附：一页速记

1. **三种形态**：MULTI/EXEC = 原子批（无逻辑）；Lua = 原子 + 条件逻辑；Functions = Lua + 可管理资产。三者都不回滚。
2. **两种错误**：入队错误（EXECABORT，全不执行，2.6.5+）；运行时错误（该条失败其余生效）。分界线是"错误能否在入队阶段发现"。
3. **为什么不回滚**（官方三论点）：失败命令都是编程错误；无回滚更简单更快；回滚救不了逻辑错误。
4. **WATCH 三条**：不比较值只看"碰没碰"（含自己写、含键过期）；EXEC/DISCARD 后全部取消；EXEC 失败回 nil 不是错误。
5. **隔离语义**：MULTI 只是攒批，读命令拿到 EXEC 时刻的数据；唯一隔离窗口是 EXEC/脚本的执行期间。
6. **脚本原子性**：外部视角"效果要么全没发生要么全发生"，内部视角 call 出错即中止、之前写已生效；校验前置是唯一止损。
7. **复制演进**：3.2 引入效果复制（replicate_commands）→ 5.0 默认 → 7.0 唯一（逐字复制移除，SCRIPT LOAD 不再传副本）。随机命令限制随 7.0 消失。
8. **超时治理**：busy-reply-threshold（旧名 lua-time-limit，默认 5s）→ BUSY → 无写可 KILL，已写只能 SHUTDOWN NOSAVE。
9. **Functions**：命名库 + 静态 flags + 随 RDB/AOF 持久化 + LOAD 本身是写命令；DUMP/RESTORE 迁移实例。
10. **Pipeline**：只省 RTT 不保原子；命令间可插队；大批量要分片防输出缓冲膨胀；Cluster 按节点分组。
11. **一句话选型**：要条件逻辑用 Lua/Functions，要条件提交用 WATCH，只要吞吐用 Pipeline，要回滚离开 Redis。

> 收束：这一章的所有细节都在回答同一个问题——**Redis 的"原子性"是单线程的赠品，不是事务的承诺；读懂三种形态各自"承诺了什么、没承诺什么"，才算真的会用它们。**

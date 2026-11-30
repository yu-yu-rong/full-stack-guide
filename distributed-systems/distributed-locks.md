# 分布式锁：Redis、ZooKeeper 与 etcd 的实现与选型

> 一句话概括：分布式锁的本质是「跨进程互斥 + 持有者失效后自动释放」；Redis 用过期时间换性能、ZooKeeper/etcd 用共识换可证明的互斥，但**任何基于过期时间的锁都无法单靠自身保证正确性**——正确性场景必须靠 fencing token 或资源端约束兜底。

预计阅读时间：大约 80 分钟

所属主题：[分布式系统常见面试题总结](summary.md)

本文以 Redis 7.x、Redisson 3.x（当前稳定线，源码锚点按 `redisson-3.35.0` tag 核实）、ZooKeeper 3.8/3.9 + Curator 5.x（`apache/curator` master）、etcd 3.5/3.6（`client/v3/concurrency`，main 分支）为基线。源码锚点用 `类名#方法名`（Java）或 `包.函数名`（Go）标注，版本差异单独说明。Redis 锁的最小实现与常见错误清单已在 [Redis 总结 §7](../redis/summary.md) 做过总结级覆盖，本文不复述，把篇幅留给失效场景、Redlock 争议、Redisson 深水区、ZK/etcd 机制、跨方案对比与 fencing。

---

## 0. 阅读路线

| 读者 | 建议阅读 | 关注点 |
| --- | --- | --- |
| 初级（结论/示例） | 1、2.1~2.3、7.1、10 | 分布式锁解决什么、四个要求、三方案一句话差异、会答「为什么需要分布式锁」 |
| 中级（机制/源码） | 全部，重点 4、5、6 | Redisson hash 重入与看门狗、ZK 临时顺序节点与 Curator 路径、etcd lease/revision/Txn |
| 高级（边界/排查） | 2.2、3、4.4、5.5、8、9 | 主从丢锁时序、Redlock 时钟/GC 攻击、续期失败行为、session 误释放、fencing、踩坑清单 |
| 选型/架构（权衡） | 1.3、3.5、7、8.4、9.2 | 效率锁 vs 正确性锁、AP/CP 代价、fencing 落地成本、什么时候不该用分布式锁 |

目录：

1. 分布式锁解决什么
2. Redis 锁：最小实现回顾与失效场景
3. Redlock：完整算法与安全性争议
4. Redisson 深水区
5. ZooKeeper 锁
6. etcd 锁
7. 三方案对比与选型
8. fencing token
9. 排查与踩坑清单
10. 高频追问集
11. 参考资料

---

## 1. 分布式锁解决什么

### 1.1 从本地锁到跨进程互斥

**结论**：`synchronized` / `ReentrantLock` 只能约束**同一个 JVM 内**的线程；一旦临界区被多个进程/多台机器共享，本地锁就失效了，必须把「谁持有锁」这个状态放到所有参与者都能访问的**外部存储**里。

| 维度 | 本地锁（synchronized / ReentrantLock） | 分布式锁 |
| --- | --- | --- |
| 作用域 | 单 JVM 内的线程 | 跨进程、跨机器 |
| 状态存放 | 对象头 Mark Word / AQS `state` | 外部存储（Redis key、ZK znode、etcd key） |
| 互斥依据 | CAS + 内存可见性（JMM） | 外部存储的原子操作（`SET NX` / create / Txn CAS） |
| 持有者崩溃 | JVM 退出，锁随进程消失 | **进程没了锁还在**，必须靠 TTL / session / lease 自动释放 |
| 可重入 | 线程标识 + 计数（AQS） | 需额外设计（Redisson hash 计数 / Curator 客户端 map / etcd session 复用） |
| 公平性 | `ReentrantLock(true)` 可选 | 默认大多非公平；ZK/etcd 天然 FIFO，Redis 需 fairLock |
| 失败模式 | 死锁、活锁（进程内可排查） | 网络分区、时钟跳变、GC 暂停、主从切换（**进程外不可控**） |

本地锁的机制与边界见 [Java 并发总结](../backend/java/concurrency/summary.md)。分布式锁多出来的那一整列「失败模式」，正是本文后半部分的主线。

### 1.2 四个要求

一把可用的分布式锁必须同时满足四条，缺一条就会在某个故障场景下出事：

| 要求 | 含义 | Redis 怎么满足 | ZK 怎么满足 | etcd 怎么满足 |
| --- | --- | --- | --- | --- |
| **互斥** | 任意时刻只有一个持有者 | `SET NX` 原子占位 | 临时顺序节点最小序号 | Txn `CreateRevision==0` CAS |
| **无死锁** | 持有者崩溃后锁能释放 | key TTL 过期 | session 超时删临时节点 | lease 过期删绑定 key |
| **容错** | 锁服务本身高可用 | 主从/哨兵/Cluster（AP） | ZAB 多数派（CP） | Raft 多数派（CP） |
| **所有权** | 只能释放自己的锁 | value 唯一标识 + Lua 校验 | 节点归属 session | key 归属 lease |

**边界**：这四条里，「互斥」和「无死锁」在过期时间模型下是**互相拉扯**的——TTL 短了无死锁但互斥容易被打破（业务没做完锁先过期），TTL 长了互斥稳但崩溃后长期不释放。第 2.3 节展开这个两难，第 8 节说明为什么它无法在锁内部根治。

### 1.3 效率锁 vs 正确性锁：一个决定选型的问题

**结论**：选锁之前先问 Kleppmann 的那个诊断问题——**「如果这把锁失效了，会发生什么？」**

> "To distinguish these cases, you can ask what would happen if the lock failed." —— Martin Kleppmann, *How to do distributed locking*

| 类型 | 锁失效的后果 | 例子 | 该用什么 |
| --- | --- | --- | --- |
| **效率锁**（optimization） | 多花一点成本、轻微不便 | 防重复计算、防重复发邮件、缓存击穿互斥重建 | 单实例 Redis 锁 + 看门狗 + 业务幂等，**不值得上 Redlock/CP** |
| **正确性锁**（correctness） | 数据损坏、永久不一致、资损 | 扣款、扣库存、写同一份文件 | CP 锁（ZK/etcd）**或** fencing token + 资源端校验 |

Kleppmann 的原话：效率场景下「it is unnecessary to incur the cost and complexity of Redlock, running 5 Redis servers and checking for a majority」；正确性场景下「it is a serious bug if two different nodes concurrently believe that they are holding the same lock」。

**一条常被混淆的边界**：锁只保证**同一时刻只有一个执行者**，并不保证「只执行一次」——锁释放后的重试、超时补偿仍会重复执行；幂等要由唯一键/去重表兜底，见 [幂等与去重](idempotency-and-dedup.md) §7。

**这个区分是全文的伏笔**：第 3 节的 Redlock 争议、第 8 节的 fencing token，都是在回答「正确性锁到底怎么才算安全」。面试里能主动说出「我这把锁是效率锁还是正确性锁」，比背十种实现更加分。

### 1.4 三条技术路线一览

| 路线 | 互斥原语 | 自动释放 | 一致性 | 一句话 |
| --- | --- | --- | --- | --- |
| Redis | `SET key val NX PX` | key TTL（+ 看门狗续期） | AP | 最快，但主从切换/时钟/GC 都能打破互斥 |
| ZooKeeper | 临时顺序节点 + 监听前驱 | session 超时删节点 | CP | 写走 ZAB 多数派，慢但互斥可证明 |
| etcd | lease + revision + Txn CAS | lease 过期删 key | CP | 写走 Raft 多数派，revision 天然可做 fencing |

下面三章分别深挖，第 7 章横向对比。

---

## 2. Redis 锁：最小实现回顾与失效场景

### 2.1 最小实现：一句话回顾

正确的最小实现是 `SET lock:order:123 <uuid> NX PX 30000` 加锁、Lua「校验 value 再 DEL」释放，完整代码与错误清单见 [Redis 总结 §7.1~7.2](../redis/summary.md)，此处不复述。两个版本/细节补充：

- **随机 value 的强度**：官方建议 20 字节 `/dev/urandom`；「微秒时间戳 + 客户端 ID」更便宜但「not as safe, probably sufficient for most environments」。
- **Redis 8.4 新增 `DELEX key IFEQ value`**：把「校验持有者再删」收敛成单命令，7.x 仍需 Lua。本文基线 7.x，示例用 Lua。

```lua
-- 7.x 释放锁：原子地「value 匹配才删」
if redis.call("get", KEYS[1]) == ARGV[1] then
    return redis.call("del", KEYS[1])
else
    return 0
end
```

### 2.2 失效场景一：主从异步复制 + 故障切换丢锁

**结论**：Redis 主从复制是**异步**的，主节点写入成功即返回客户端、不等从节点确认。主节点在「锁已写入但未同步」的窗口宕机，从节点升主后锁就丢了——这是 AP 架构的固有代价，不是 bug。

官方文档给出的时序（原文标注 **SAFETY VIOLATION!**）：

```mermaid
sequenceDiagram
    participant A as 客户端 A
    participant M as 主节点
    participant S as 从节点
    participant B as 客户端 B
    A->>M: SET lock:order uuid-A NX PX 30000
    M-->>A: OK（A 认为自己持锁）
    Note over M,S: 复制是异步的，锁尚未传到 S
    M-xS: 主节点宕机，写入丢失
    S->>S: 哨兵/Cluster 将 S 提升为新主
    B->>S: SET lock:order uuid-B NX PX 30000
    S-->>B: OK（B 也认为自己持锁）
    Note over A,B: A 与 B 同时「持锁」，互斥被打破
```

**机制与缓解**：

- `WAIT numreplicas timeout` 可以让主节点阻塞等待指定数量从节点确认，但它**只确认「有 N 个从节点收到了」，不保证故障切换时升主的那个从节点已同步**，也不改变复制的异步本质。
- `min-replicas-to-write` / `min-replicas-max-lag` 能在从节点全挂/延迟过大时拒绝写入，降低脑裂窗口，代价是可用性。
- Redisson 3.35.0 使用 `checkLockSyncedSlaves`（默认 `true`）与 `slavesSyncTimeout`（默认 `1000ms`），加锁/续期脚本统一走 `evalWriteSyncedAsync` / `handleNoSync`，思路是写后做从节点同步确认，**缓解而非消除**主从切换丢锁。

**边界/代价**：只要锁服务是 AP 的，就存在「锁丢失但客户端不知道」的窗口。正确性场景不能指望 Redis 锁自身，要么 fencing（第 8 节），要么换 CP 锁（第 5/6 节）。AP/CP 的取舍见 [CAP 与一致性模型](cap-and-consistency-models.md)。

**追问：那 Redis Cluster 是不是就安全了？** 不是。Cluster 每个分片内部仍是主从异步复制，分片级故障切换同样丢锁；Redlock 正是为了绕开这一点才要求 N 个**完全独立、无复制**的 master（第 3 节）。

### 2.3 失效场景二：过期时间的两难

**结论**：固定 TTL 必然在两个失败模式之间二选一，无法同时避免。

| TTL 设置 | 失败模式 | 后果 |
| --- | --- | --- |
| 太短（< 业务耗时） | 业务没做完，锁先过期 | 第二个客户端进入临界区，**互斥被打破** |
| 太长（≫ 业务耗时） | 持有者崩溃后锁长期不释放 | 其他客户端长时间拿不到锁，**可用性受损** |

看门狗（第 4 节）解决的是「业务耗时不可预知」——只要进程活着就续期，进程死了就停续期让锁自然过期。但它**解决不了「进程活着但线程暂停」**：GC 暂停期间看门狗线程也可能一起暂停，或者业务线程暂停醒来后锁已过期（第 8 节）。

**实践**：先量业务 P99 耗时再定 TTL；耗时不可预知就用看门狗（不指定 `leaseTime`）；正确性场景无论 TTL 怎么设都要 fencing。

---

## 3. Redlock：完整算法与安全性争议

### 3.1 完整算法步骤

**结论**：Redlock 用 N 个**完全独立、无复制**的 Redis master 的多数派来替代单主，试图在 AP 存储上构造一个「多数派确认才算持锁」的锁。官方示例 N=5。

官方文档的五步（逐条核实）：

1. 客户端记录当前时间（毫秒）。
2. 用**相同的 key 和随机 value** 向 N 个实例加锁，每个实例的网络超时远小于锁 TTL（如 TTL 10s → 超时 5~50ms），尽量用多路复用**并行**发送。
3. 计算加锁总耗时 = 当前时间 − 步骤 1 时间。**当且仅当**在多数派（≥ N/2+1，即 ≥3）上加锁成功、且总耗时 < 锁有效期，才认为加锁成功。
4. 锁的实际有效期 = 初始 TTL − 步骤 3 的耗时。
5. 失败（未达多数派或有效期为负）则向**所有**实例解锁——包括那些「以为没锁上」的实例。

安全边界公式（原文）：

```
MIN_VALIDITY = TTL - (T2 - T1) - CLOCK_DRIFT
```

即「第一个过期的 key 至少还能活这么久」，客户端必须在这个时间内完成工作。失败重试要加**随机延迟**去同步化，避免多个客户端互相抢占导致「谁也拿不到」的 split brain。

**释放与续期**：释放可以向所有实例发（无论是否认为锁上了）；续期是向所有实例发「value 匹配才 PEXPIRE」的 Lua，多数派在有效期内续期成功才算续上，且**续期次数要设上限**，否则违反 liveness。

### 3.2 安全/liveness 性质与持久化代价

官方声明的三条性质：

| 性质 | 内容 |
| --- | --- |
| Safety | 互斥：任意时刻只有一个客户端持锁 |
| Liveness A | 无死锁：持有者崩溃/被分区后，最终总能拿到锁 |
| Liveness B | 容错：多数派 Redis 节点存活就能加锁/解锁 |

**持久化与重启的坑**（这是 Redlock 最容易被忽略的部分）：

- 默认 AOF `fsync everysec`，崩溃重启可能丢最后 1 秒的锁 key → 重启后该实例「空了」，别的客户端能再锁上，凑够新的多数派 → 互斥被打破。
- 要彻底安全需 `fsync=always`，性能大幅下降。
- 折中：**延迟重启**（delayed restart）——崩溃后让实例不可用「至少比最大 TTL 多一点」的时间，等所有活跃锁自然过期后再加入。代价是可用性：多数派同时崩溃 → 全局不可用一个 TTL。
- 网络分区期间也要付「TTL 时长」的可用性 penalty，持续分区则持续不可用。

### 3.3 Kleppmann 的批评：两个攻击时序

**结论**：Kleppmann 认为 Redlock「neither fish nor fowl」——对效率锁太重，对正确性锁不够安全。核心批评有三条。

**① 没有 fencing token 生成能力**。Redlock 的随机 value 不单调，无法做 fencing；单节点 `INCR` 计数器会在该节点故障时丢单调性，多节点计数器会互不同步。

**② 依赖时钟**。Redis 用 `gettimeofday`（非单调时钟）判断 key 过期，NTP 跳变/管理员手动调时间都会让锁提前或延后过期。时钟跳变攻击时序：

| 时刻 | 客户端 1 | 客户端 2 | 节点状态 |
| --- | --- | --- | --- |
| t1 | 锁上 A、B、C（D、E 不可达） | — | A/B/C 持锁 1 |
| t2 | — | — | **C 的时钟向前跳**，C 上的锁提前过期 |
| t3 | — | 锁上 C、D、E（A、B 不可达） | C/D/E 持锁 2 |
| t4 | 仍认为自己持锁（A/B/C） | 仍认为自己持锁（C/D/E） | **两个多数派同时成立** |

**③ 依赖进程暂停有界**。GC/STW 攻击时序：客户端 1 向 A~E 发加锁请求后发生长 GC，期间所有锁过期，客户端 2 在全部 5 个节点加锁成功；客户端 1 醒来读到缓冲区里的 5 个 OK，也认为自己持锁。

Kleppmann 指出 Redlock 的安全性隐含一个**同步系统模型**假设：

> "bounded network delay … bounded process pauses … bounded clock error"

而真实数据中心只是**部分同步**（partially synchronous）——「most of the time」满足假设，但正确性要求「always」。「It is unlikely that Redlock would survive a Jepsen test.」

**注意**：Kleppmann 原文只举了 ZooKeeper 的 `zxid` / znode version 做 fencing，**没有提到 etcd**；本文把 etcd revision 作为同类机制的推广（第 8 节）。

### 3.4 antirez 的反驳：要点与让步

**结论**：antirez 不认为 Redlock 只是「效率锁」，他的反驳围绕「相对时间」和「资源端能力」展开，并承认了单调时钟这一点。准确理解双方立场，比背「Kleppmann 赢了」更有价值。

| 争点 | antirez 的回应 |
| --- | --- |
| 时钟同步 | Redlock 不需要绝对时钟同步，只需各进程**以相近速率计量相对时间**（「count 5 seconds with a maximum of 10% error」），即半同步模型 |
| GC/网络延迟 | 步骤 1 和步骤 3 两次取时间、加锁后**再检查**剩余有效期，声称对步骤 1~3 之间的无界延迟免疫 |
| 时钟跳变 | 用 NTP **slew**（渐进调整）而非 step（跳变）、禁止管理员手动调时间即可规避 |
| 单调时钟 | **承认**「Martin is right that Redis and Redlock implementations should switch to the monotonic time API」 |
| fencing | 随机 token + 资源端 **Check-and-Set**（把资源状态设为 token，写回时校验 token 未变）可达类似目的，且不需要资源端是线性一致的 |
| 强锁的必要性 | 强互斥锁恰恰用在**资源端无法校验**的场景（移动物理对象、调用外部 API、非事务更新）；「if you have such a system … you probably don't need a distributed lock at all, or … just a weak lock」 |

**关键澄清**：[Redis 总结 §7.4](../redis/summary.md) 把 antirez 立场概括为「Redlock 适用于效率场景」，这是不准确的概括，该处与 [summary.md](summary.md) §4.3 已按原文更正。原文里 antirez 恰恰认为**强锁用在资源端没有别的保护时**；他承认的是「若资源端能做 fencing，就不需要强锁」。两种表述的差别，正是面试深挖点。

### 3.5 工程结论

Redis 官方文档在争议后加了 **Disclaimer about consistency**，两条都值得原文记住：

> "1. You should implement fencing tokens. … 2. Redis is not using monotonic clock for TTL expiration mechanism. That means that a wall-clock shift may result in a lock being acquired by more than one process."

据此给出选型口径：

- **效率锁**：单实例 Redis 锁 + 看门狗 + 业务幂等，明确文档化「锁是近似的、偶尔会失效」。不必上 5 节点 Redlock。
- **正确性锁**：要么 CP 锁（ZK/etcd）+ fencing，要么 Redis 锁 + fencing + 资源端校验。**Redlock 本身不提供 fencing，不能单独承担正确性**。
- 时钟回拨/跳变的系统性讨论见 [时钟与顺序](clocks-and-ordering.md)。

---

## 4. Redisson 深水区

### 4.1 可重入的 hash 结构

**结论**：Redisson 的 `RLock` 不是 string 而是 **hash**：field = `<Redisson实例id>:<threadId>`，value = 重入次数。加锁/重入/释放全部用 Lua 原子完成。

`RedissonLock#tryLockInnerAsync` 的 Lua（3.35.0 逐字核实）：

```lua
if ((redis.call('exists', KEYS[1]) == 0) or (redis.call('hexists', KEYS[1], ARGV[2]) == 1)) then
    redis.call('hincrby', KEYS[1], ARGV[2], 1);
    redis.call('pexpire', KEYS[1], ARGV[1]);
    return nil;
end;
return redis.call('pttl', KEYS[1]);
```

- `KEYS[1]` = 锁名，`ARGV[1]` = TTL 毫秒，`ARGV[2]` = `getLockName(threadId)` = `id + ":" + threadId`（`RedissonBaseLock#getLockName`，`id` 来自 `getServiceManager().getId()`，是 Redisson 实例的 UUID）。
- 「key 不存在」**或**「field 已是自己」→ `hincrby +1`（首次创建 field 值为 1，重入递增）+ `pexpire` 刷新 TTL + 返回 `nil`（表示拿到锁）。
- 否则返回 `pttl`（剩余毫秒），调用方据此等待。

可运行观察：

```bash
redis-cli HGETALL lock:order:123
# 1) "<uuid>:<threadId>"
# 2) "1"            ← 重入一次变 2
redis-cli PTTL lock:order:123
```

**边界**：重入是**线程级**的（field 含 threadId），同一线程可重入，**跨线程不可重入**；不同 Redisson 实例（不同 UUID）即使同 threadId 也是不同 field。这与 `ReentrantLock` 的线程语义一致，但状态在 Redis 里。

### 4.2 看门狗续期机制

**结论**：看门狗（Watch Dog）只在**未指定 `leaseTime`** 时启动，默认 TTL 30s、每 10s 续期一次；指定了 `leaseTime` 就绝不续期。

`Config#lockWatchdogTimeout`（3.35.0 逐字核实）：

```java
private long lockWatchdogTimeout = 30 * 1000;
```

javadoc 原文：「This parameter is only used if lock has been acquired without leaseTimeout parameter definition. … This prevents against infinity locked locks due to Redisson client crush … Default is 30000 milliseconds」。

**启动分支**（`RedissonLock#tryAcquireAsync`）：判断条件是 `leaseTime > 0`（不是 `!= -1`；`lock()` 内部传 `-1`）：

```java
if (ttlRemaining == null) {            // 加锁成功
    if (leaseTime > 0) {
        internalLockLeaseTime = unit.toMillis(leaseTime);   // 显式租期，不续期
    } else {
        scheduleExpirationRenewal(threadId);                // 未指定租期，启动看门狗
    }
}
```

**续期调度**（`RedissonBaseLock#scheduleExpirationRenewal` / `#renewExpiration`）：

- `EXPIRATION_RENEWAL_MAP`（`ConcurrentMap<String, ExpirationEntry>`）按 `entryName = id + ":" + name` 聚合，同一把锁的多个线程共享一个 `ExpirationEntry`（内含 `threadIds` map 和一个 `Timeout`）。
- `renewExpiration()` 用 Netty 时间轮注册一个 `TimerTask`，延迟 **`internalLockLeaseTime / 3`**（默认 30s/3 = 10s）。
- 任务取 `getFirstThreadId()`，执行续期 Lua（`#renewExpirationAsync`）：

```lua
if (redis.call('hexists', KEYS[1], ARGV[2]) == 1) then
    redis.call('pexpire', KEYS[1], ARGV[1]);
    return 1;
end;
return 0;
```

- `whenComplete` 三分支：`res == true` → 重新调度自己（循环续期）；`res == false`（锁已不属于自己）→ `cancelExpirationRenewal(null, null)`；**异常** → 见 4.4。

```mermaid
sequenceDiagram
    participant T as 业务线程
    participant W as 看门狗时间轮
    participant R as Redis
    T->>R: 加锁成功（TTL 30s，未指定 leaseTime）
    T->>W: scheduleExpirationRenewal
    loop 每 10s（TTL/3）
        W->>R: hexists 校验 + pexpire 30s
        R-->>W: 1（仍持有）
        W->>W: 重新调度下一次
    end
    T->>R: unlock（hincrby -1 / del）
    T->>W: cancelExpirationRenewal（取消时间轮任务）
    Note over W,R: 进程崩溃 → 时间轮停止 → 锁 ≤30s 自然过期
```

### 4.3 unlock 的 Lua 与 pub/sub 唤醒

**结论**：释放锁要校验所有权、处理重入计数、并**通知等待者**；Redisson 用 Lua + pub/sub + 信号量完成，等待者不是自旋。

`RedissonLock#unlockInnerAsync` 的 Lua（3.35.0 逐字核实，含幂等重放保护）：

```lua
local val = redis.call('get', KEYS[3]);          -- KEYS[3] = unlock latch（幂等重放）
if val ~= false then return tonumber(val); end;
if (redis.call('hexists', KEYS[1], ARGV[3]) == 0) then
    return nil;                                   -- 不是自己的锁 → 调用方抛 IllegalMonitorStateException
end;
local counter = redis.call('hincrby', KEYS[1], ARGV[3], -1);
if (counter > 0) then
    redis.call('pexpire', KEYS[1], ARGV[2]);      -- 还有重入层，刷新 TTL
    redis.call('set', KEYS[3], 0, 'px', ARGV[5]);
    return 0;
else
    redis.call('del', KEYS[1]);                   -- 完全释放
    redis.call(ARGV[4], KEYS[2], ARGV[1]);        -- publish UNLOCK_MESSAGE 到频道
    redis.call('set', KEYS[3], 1, 'px', ARGV[5]);
    return 1;
end;
```

- `KEYS[2]` = `getChannelName()` = `redisson_lock__channel:{锁名}`；`ARGV[1]` = `LockPubSub.UNLOCK_MESSAGE`。
- `hexists == 0` 返回 `nil`，上层 `unlockAsync0` 据此抛 `IllegalMonitorStateException("attempt to unlock lock, not locked by current thread …")`——**误删他人锁在 Redisson 里会直接报错**，而不是静默删掉。
- `KEYS[3]` 是 3.x 后期加入的 unlock latch，用于网络重试时幂等重放结果。

**等待者唤醒**（`RedissonLock#lock` 内部循环）：

```java
while (true) {
    ttl = tryAcquire(-1, leaseTime, unit, threadId);
    if (ttl == null) break;                       // 拿到锁
    if (ttl >= 0) {
        entry.getLatch().tryAcquire(ttl, TimeUnit.MILLISECONDS);  // 信号量等待
    } else {
        entry.getLatch().acquire();               // ttl<0 无限等
    }
}
```

`entry.getLatch()` 是 `RedissonLockEntry` 里的信号量，由 `LockPubSub` 收到 `UNLOCK_MESSAGE` 时释放；`tryAcquire(ttl)` 还带 TTL 兜底——即使 pub/sub 消息丢了，等待者最多 ttl 后也会醒来重试。**不是忙等自旋**，这是 Redisson 比「sleep + 重试」优雅的地方。

### 4.4 看门狗的边界（高级深挖）

**结论**：看门狗不是万能的，它有四个必须知道的边界。

| 边界 | 行为 | 后果 |
| --- | --- | --- |
| **线程死循环但进程存活** | `hexists` 仍为 1，看门狗一直续期 | 锁**永不自动释放**，其他客户端饿死；看门狗判断的是「锁是否仍被持有」，不是「业务是否在推进」 |
| **续期异常**（网络抖动/Redis 不可达） | `whenComplete` 的 `e != null` 分支：`log.error("Can't update lock {} expiration")` + `EXPIRATION_RENEWAL_MAP.remove(getEntryName())`，**不再调度** | 续期停止，锁在 ≤30s 内自然过期；**不主动 unlock、不通知业务线程**，业务仍以为自己持锁 → 需要 fencing/幂等 |
| **续期返回 0**（锁已丢失） | `cancelExpirationRenewal(null, null)` | 取消时间轮任务、清 map；业务线程同样无感知 |
| **显式指定 leaseTime** | 不启动看门狗 | 业务超过 leaseTime 锁就过期，互斥被打破 |

**重点**：续期失败时 Redisson **只记日志 + 停止续期**，不会回调业务、不会主动释放锁。这意味着「看门狗续期失败」和「GC 暂停」一样，都会落入「客户端以为持锁、实际锁已过期」的陷阱——第 8 节的 fencing 对 Redisson 同样必要。

**版本差异（重要）**：本文锚点按 `redisson-3.35.0` 核实。Redisson **master 开发线已把续期重构**到 `org.redisson.renewal.LockRenewalScheduler`（`renewLock` / `cancelLockRenewal` / `isLockRenewed`），底层用 `LockTask` / `ReadLockTask` / `FastMultilockTask` / `FairLockWaiterTask` 做**批量续期**（新增 `lockWatchdogBatchSize` 配置），`RedissonBaseLock#scheduleExpirationRenewal` 退化为委托 `renewalScheduler.renewLock(...)`。读新版源码时不要再找 `renewExpiration()`，它已不在 `RedissonBaseLock` 里。批量续期正是为了缓解「大量锁各起一个时间轮任务」的续期风暴（第 9 节）。

### 4.5 fairLock / MultiLock / RedLock 一句话

| 类型 | 机制 | 锚点 |
| --- | --- | --- |
| `RedissonFairLock` | 用 list `redisson_lock_queue:{name}` 排队 + zset `redisson_lock_timeout:{name}` 记超时，Lua 清理过期等待者、只允许队首加锁，保证 FIFO；默认 `threadWaitTime = 5min` | `RedissonFairLock#tryLockInnerAsync` |
| `RedissonMultiLock` | 把多把锁当一组，**全部**加锁成功才算持有 | `RedissonMultiLock` |
| `RedissonRedLock` | 继承 MultiLock，多数派（`size/2+1`）成功即可；**3.35.0 已标 `@Deprecated`** | `RedissonRedLock#failedLocksLimit` |

`RedissonRedLock` 的废弃与第 3 节的争议结论一致：官方不再推荐用多实例多数派充当正确性锁。

---

## 5. ZooKeeper 锁

### 5.1 临时顺序节点 + 监听前驱

**结论**：ZK 锁的标准配方是「在锁目录下创建**临时顺序节点**，序号最小者持锁，其余监听**前一个**节点」。互斥由 ZAB 多数派保证，自动释放由 session 超时删临时节点保证。

官方 Recipes 的步骤（逐字核实）：

1. `create()` 路径 `_locknode_/guid-lock-`，带 **sequence + ephemeral** 标志。guid 用于 create 响应丢失时找回节点。
2. 对锁目录 `getChildren()`，**不设 watch**（原文强调「this is important to avoid the herd effect」）。
3. 若自己的节点序号最小 → 持锁，退出协议。
4. 否则对**序号次小**（即自己的前驱）节点调 `exists()` 并设 watch。
5. `exists()` 返回 null（前驱已删）→ 回到步骤 2；否则等前驱的删除通知 → 回到步骤 2。

释放：删除自己创建的节点。

```mermaid
flowchart TD
    A["create /locks/guid-lock- (EPHEMERAL_SEQUENTIAL)"] --> B["getChildren /locks（不设 watch）"]
    B --> C{"自己序号最小？"}
    C -- 是 --> D["持锁，执行业务"]
    C -- 否 --> E["exists(前驱节点, watch=true)"]
    E --> F{"前驱已删除？"}
    F -- 是 --> B
    F -- 否 --> G["等待前驱删除通知"]
    G --> B
    D --> H["delete 自己的节点 → 释放"]
```

Curator 的节点名形如 `_c_<UUID>-lock-0000000001`：`_c_<UUID>-` 是 `withProtection()` 加的保护前缀（guid），`lock-` 是 `InterProcessMutex.LOCK_NAME`，末尾是 ZK 分配的顺序号。`StandardLockInternalsDriver#createsTheLock` 逐字核实：

```java
ourPath = client.create()
        .creatingParentContainersIfNeeded()
        .withProtection()
        .withMode(CreateMode.EPHEMERAL_SEQUENTIAL)
        .forPath(path);
```

**guid 的作用**：create 可能在服务端成功、但响应返回前服务端崩溃，客户端不知道节点是否创建。重连后凭 guid 在 `getChildren` 里找回，避免留下孤儿节点（官方「Important Note About Error Handling」）。

### 5.2 为什么监听前驱而非父节点：羊群效应

**结论**：如果所有等待者都 watch 父目录，锁一释放，**全部**等待者被唤醒、同时 `getChildren` 抢锁，只有一个成功，其余白白浪费一轮 RPC——这就是羊群效应（herd effect）。监听前驱把「一对多广播」变成「一对一链条」。

官方原文：

> "The removal of a node will only cause one client to wake up since each node is watched by exactly one client. In this way, you avoid the herd effect."

`StandardLockInternalsDriver#getsTheLock` 逐字核实，前驱选择就一行：

```java
int ourIndex = children.indexOf(sequenceNodeName);
boolean getsTheLock = ourIndex < maxLeases;          // maxLeases=1 → 只有序号最小者持锁
String pathToWatch = getsTheLock ? null : children.get(ourIndex - maxLeases);
```

**边界**：羊群效应避免了，但**竞争仍是串行**的——N 个等待者形成一条链，锁释放一次只前进一个。高竞争下吞吐受限于「每次释放唤醒一个」的节奏，这是公平换吞吐的代价。

### 5.3 Curator 源码路径

**结论**：Curator `InterProcessMutex` 的可重入是**客户端本地**的 per-thread 计数，服务端只认节点；等待用 `Object.wait/notify`（不是 CountDownLatch），监听前驱用 `getData`（不是 `exists`）。这两个细节常被误传，以下按 master 源码逐字核实。

| 步骤 | 锚点 | 关键行为 |
| --- | --- | --- |
| 可重入判断 | `InterProcessMutex#internalLock` | `threadData`（`ConcurrentMap<Thread, LockData>`）命中 → `lockCount.incrementAndGet()` 直接返回；未命中 → `internals.attemptLock(...)` |
| 创建节点 + 重试 | `LockInternals#attemptLock` | `driver.createsTheLock(...)` → `internalLockLoop(...)`；`NoNodeException`（session 过期等）按 `RetryPolicy` 重试 |
| 排序 + 判定 | `LockInternals#internalLockLoop` | `getSortedChildren()`（`getChildren` **无 watch** + 按 `fixForSorting` 排序）→ `driver.getsTheLock(...)` |
| 监听前驱 + 等待 | `LockInternals#internalLockLoop` | `client.getData().usingWatcher(watcher).forPath(previousSequencePath)`，然后 `synchronized(this){ wait(millisToWait) }` |
| 唤醒 | `LockInternals.watcher` | `client.postSafeNotify(LockInternals.this)` → `notifyAll` |
| 释放 | `InterProcessMutex#release` | `lockCount.decrementAndGet()`；非持有者抛 `IllegalMonitorStateException`；归零 → `internals.releaseLock` → `client.delete().guaranteed().forPath(...)`，`NoNode` 忽略 |

两个值得记住的源码注释：

- 用 `getData` 而非 `exists`：「use getData() instead of exists() to avoid leaving unneeded watchers which is a type of resource leak」。
- 循环守卫：`while ((client.getState() == CuratorFrameworkState.STARTED) && !haveTheLock)`，客户端关闭即退出。

**边界**：`threadData` 是 JVM 内的 map，所以 Curator 的重入**只在同一进程同一线程**有效，跨进程不重入（与 Redisson 的 hash 计数不同）。`release()` 对非持有者抛异常，和 Redisson 的 `IllegalMonitorStateException` 异曲同工。

### 5.4 session 超时与锁自动释放：CP 的优势与陷阱

**结论**：ZK 的自动释放靠 **session**，不靠客户端自觉。session 超时由**集群**判定，超时后集群删除该 session 的所有临时节点并通知 watcher——这是 CP 锁「持有者崩溃可释放」的根基。

官方 Programmer's Guide 要点（逐字核实）：

- session 超时协商范围：**2×tickTime ~ 20×tickTime**。
- 「Session expiration is managed by the ZooKeeper cluster itself, not by the client.」
- 超时后「the cluster will delete any/all ephemeral nodes owned by that session and immediately notify any/all connected clients」。
- **断连 ≠ 过期**：在超时内重连 → 恢复 connected；超时后重连 → expired。客户端在断连期间**收不到过期通知**，直到重连才知道。
- 临时节点「exists as long as the session … is active」，不能有子节点，`ephemeralOwner` 记录 session id。
- watch 是**一次性触发**、有序、异步；重连后重新注册；对「尚未创建的节点」的 existence watch 可能在断连期间错过创建+删除。3.6.0 起新增持久递归 watch。

**CP 优势**：写请求由 Leader 广播提案、**多数派 ACK 后才 commit**（ZAB，详见 [共识与 Raft](consensus-and-raft.md) 与官方 ZooKeeper Internals 文档）。所以「加锁成功」意味着多数派已持久化，主从切换不会像 Redis 那样丢锁。一致性保证：顺序一致、原子性、单一系统映像、可靠性（monotonicity）、时效性（tens of seconds）。

**陷阱**：ZK **不保证跨客户端同时一致视图**——读可能读到旧数据，需要强一致读时先调 `sync()`。更重要的是：**session 超时误释放**与 Redis 的 TTL 过期是同一类问题（第 5.5 节）。

### 5.5 ZK 锁的代价与失效模式

| 代价/失效 | 说明 | 应对 |
| --- | --- | --- |
| **性能低于 Redis** | 一次加锁 = create + getChildren + getData(watch) + delete，每个写走 ZAB 多数派 + 事务日志 fsync；吞吐量级通常数千~数万 ops/s，远低于 Redis 单实例 10万+（量级参考，取决于硬件/网络/节点数） | 低竞争、正确性优先场景用 ZK；高并发效率锁用 Redis |
| **session 超时误释放** | 客户端 GC 暂停 > session timeout → 集群判过期、删节点、锁释放；客户端醒来仍以为持锁 | **与 Redis TTL 过期同构**，正确性场景仍需 fencing（第 8 节）；监听 `ConnectionStateListener` 的 LOST/SUSPENDED |
| **超时调参两难** | timeout 短 → 崩溃后释放快，但 GC/网络抖动更易误过期；timeout 长 → 误过期少，但崩溃后锁占用久 | 按业务 GC 特征和网络质量权衡，通常 10~40s |
| **连接丢失重试孤儿节点** | create 成功但响应丢失 → 凭 guid 找回（5.1） | Curator `withProtection` 已处理 |
| **竞争串行** | 监听前驱避免羊群，但 N 个等待者链式前进 | 高竞争下考虑分段锁或换方案 |

**实践**：用 Curator 时务必注册 `ConnectionStateListener`，收到 `SUSPENDED`/`LOST` 就**当作锁已丢失**、停止临界区写入或走 fencing，不要假设「重连后锁还在」。

---

## 6. etcd 锁

### 6.1 三个原语：lease、revision、Txn

**结论**：etcd 锁 = **lease**（自动释放）+ **revision**（全局单调序号，定序 + fencing）+ **Txn CAS**（原子占位）。三者都是 etcd 的原生能力，`concurrency.Mutex` 只是把它们拼起来。

官方 learning/api 要点（逐字核实）：

- **revision**：「a 64-bit cluster-wide counter … incremented each time the key space is modified … serves as a global logical clock, sequentially ordering all updates」。MVCC 保留历史 revision（通常数小时），watcher 可从上次观察的 revision 续读。
- **Txn 与 revision**：「the store's revision is incremented only once for the transaction and all events generated by the transaction will have the same revision」；同一事务内禁止多次修改同一 key。
- **key 元数据**：`CreateRevision`（最后一次创建的 revision）、`ModRevision`（最后一次修改）、`Version`（per-key，删除归零）。原文：「The etcd client's distributed shared locks use the creation revision to wait for lock ownership」。
- **lease**：TTL 秒级，「A lease expires if the etcd cluster does not receive a keepAlive within a given TTL period」；每个 key 至多绑一个 lease，「When a lease expires or is revoked, all keys attached to that lease will be deleted」；KeepAlive 是双向流。

**revision 为什么单调**：所有成员按**同一份 Raft 日志顺序 apply**，每个修改事务使主 revision +1，写入 backend B+tree。因此 revision 在集群内全序、持久化、不受单节点时钟影响——这正是它比 Redis `INCR` 更适合做 fencing 的原因（第 8 节）。Raft 机制见 [共识与 Raft](consensus-and-raft.md)。

### 6.2 concurrency.Mutex 源码

**结论**：`Mutex.Lock` 用 Txn 原子地「不存在才创建带 lease 的 key」，拿到自己的 `CreateRevision`，然后等待所有更小 revision 的 key 被删除。以下按 main 分支 `client/v3/concurrency/mutex.go` 逐字核实。

key 构造与 Txn（`Mutex#tryAcquire`）：

```go
m.myKey = fmt.Sprintf("%s%x", m.pfx, s.Lease())     // 前缀 + leaseID 的十六进制
cmp := v3.Compare(v3.CreateRevision(m.myKey), "=", 0)
put := v3.OpPut(m.myKey, "", v3.WithLease(s.Lease()))
get := v3.OpGet(m.myKey)
getOwner := v3.OpGet(m.pfx, v3.WithFirstCreate()...)
resp, err := client.Txn(ctx).If(cmp).Then(put, getOwner).Else(get, getOwner).Commit()
m.myRev = resp.Header.Revision
if !resp.Succeeded {                                 // key 已存在（同 session 复用）
    m.myRev = resp.Responses[0].GetResponseRange().Kvs[0].CreateRevision
}
```

- `CreateRevision == 0` 即「key 不存在」，这是 etcd 的 CAS 占位等价于 Redis `SET NX`。
- `Then` 分支同时 `Get(pfx, WithFirstCreate())` 取当前最小 revision 的持有者，**无竞争时一次 RPC 就完成**。
- `myRev` 取 Txn 顶层 `Header.Revision`（官方强调不要读内层 response 的 header）。

等待与确认（`Mutex#Lock`）：

```go
ownerKey := resp.Responses[1].GetResponseRange().Kvs
if len(ownerKey) == 0 || ownerKey[0].CreateRevision == m.myRev {
    m.hdr = resp.Header                              // 自己就是最小 revision，持锁
    return nil
}
werr := waitDeletes(ctx, client, m.pfx, m.myRev-1)   // 等所有更小 revision 删除
if werr != nil { m.Unlock(client.Ctx()); return werr }
gresp, werr := client.Get(ctx, m.myKey)              // 再确认 session 未过期
if len(gresp.Kvs) == 0 { return ErrSessionExpired }
m.hdr = gresp.Header
```

```mermaid
flowchart TD
    A["Txn: If CreateRevision(myKey)==0 Then Put(WithLease)+GetOwner Else Get+GetOwner"] --> B{"自己是最小 CreateRevision？"}
    B -- 是 --> C["持锁（hdr = resp.Header）"]
    B -- 否 --> D["waitDeletes(pfx, myRev-1)：watch 前驱 key 删除"]
    D --> E{"等待成功？"}
    E -- 否 --> F["Unlock 清理，返回错误"]
    E -- 是 --> G["Get(myKey) 确认 session 未过期"]
    G --> H{"key 还在？"}
    H -- 否 --> I["ErrSessionExpired"]
    H -- 是 --> C
    C --> J["Unlock：Delete(myKey)"]
```

`Unlock` 就是 `Delete(myKey)`（带前置校验，重复释放返回 `ErrLockReleased`）。

### 6.3 waitDeletes：watch 前驱 revision 实现公平等待

**结论**：etcd 的公平等待与 ZK 监听前驱同构——只 watch「比自己小的最大 revision」那一个 key，避免 watch 整个前缀的羊群。

`key.go#waitDeletes` / `#waitDelete` 逐字核实：

```go
func waitDeletes(ctx context.Context, client *v3.Client, pfx string, maxCreateRev int64) error {
    getOpts := append(v3.WithLastCreate(), v3.WithMaxCreateRev(maxCreateRev))
    for {
        resp, err := client.Get(ctx, pfx, getOpts...)
        if len(resp.Kvs) == 0 { return nil }         // 没有更小的 key 了 → 轮到自己
        lastKey := string(resp.Kvs[0].Key)
        if err = waitDelete(ctx, client, lastKey, resp.Header.Revision); err != nil { return err }
    }
}
```

`WithLastCreate() + WithMaxCreateRev(myRev-1)` 取出「创建 revision ≤ myRev-1 的最大者」= **直接前驱**；`waitDelete` 用 `Watch(key, WithRev(rev))` 只盯这一个 key 的 `DELETE` 事件，删了就回到循环取下一个前驱。注释原文：「efficiently waits until all keys matching the prefix and no greater than the create revision are deleted」。

**公平性**：revision 全局单调 → 等待者按创建顺序 FIFO 前进，天然公平，无需像 Redisson fairLock 那样额外维护队列。

### 6.4 Session 与 KeepAlive

**结论**：`concurrency.Session` 封装 lease 的 Grant + KeepAlive，`Done()` 通道在 lease 失效时关闭，是业务感知「锁已丢失」的信号。

`session.go` 逐字核实：

- `defaultSessionTTL = 60`（秒），`WithTTL(ttl)` 可改（≤0 用默认）。
- `NewSession`：`client.Grant(ctx, ttl)` 拿 leaseID → `client.KeepAlive(ctx, id)` 建双向流 → 起 goroutine `for range keepAlive {}` 消费续约响应，**流关闭时 `close(donec)` + `cancel()`**。
- `Done()` 注释：「closes when the lease is orphaned, expires, or is otherwise no longer being refreshed」。
- `Close()` → `Orphan()`（停续约）+ `Revoke`（主动撤销，立即删绑定 key）。

**实践**：业务必须 `select { case <-session.Done(): ... }` 监听，一旦关闭就**当作锁已丢失**，停止写入或走 fencing——与 ZK 的 `ConnectionStateListener` 同理。lease 过期删 key 是集群行为，客户端 GC 暂停同样会触发误释放（第 8 节）。

### 6.5 可重入性与 IsOwner：两个易错点

**可重入是 session 级复用，没有计数**：同一 `Session` 再次 `Lock`，Txn 走 `Else` 分支复用已存在的 key，`myRev` 取原 `CreateRevision`，`Lock` 判定自己是最小 revision 直接返回持锁。但 **`Unlock` 无条件 `Delete(myKey)`，一次就释放**——没有 Redisson 那样的重入计数。所以「Lock 两次、Unlock 一次」会把锁整个放掉，第二次「持锁」随之失效。跨进程更不重入（key 含 leaseID，不同 session 不同 key）。

**`IsOwner()` 是内建 fencing 钩子**：

```go
func (m *Mutex) IsOwner() v3.Cmp {
    return v3.Compare(v3.CreateRevision(m.myKey), "=", m.myRev)
}
```

它**不发 RPC**，返回一个比较条件，供你嵌进 Txn：

```go
// 只有仍持锁时才写资源（资源存在 etcd 时的 fencing）
txn := client.Txn(ctx).If(mutex.IsOwner()).Then(v3.OpPut("resource", "value"))
resp, err := txn.Commit()
if !resp.Succeeded { /* 锁已丢失，拒绝写入 */ }
```

这是 etcd 锁相对 Redis/ZK 的一个便利：**资源若也存在 etcd，fencing 可以用原生 Txn 直接表达**。资源在外部存储时仍需第 8 节的通用方案。

### 6.6 与 ZooKeeper 对照

| 维度 | ZooKeeper | etcd |
| --- | --- | --- |
| 定序原语 | `zxid`（64 位，Leader epoch + 事务计数，单调递增）/ 顺序节点序号 | `revision`（64 位全局逻辑时钟，每修改事务 +1） |
| 会话/租约 | session（超时 2~20×tickTime，集群判定） | lease（TTL 秒级，KeepAlive 续约，集群判定） |
| 临时状态 | ephemeral node（session 结束即删） | key 绑定 lease（lease 过期/撤销即删） |
| 公平等待 | 监听前驱顺序节点 | watch 前驱 revision 的 key |
| 共识协议 | ZAB | Raft |
| fencing 钩子 | zxid / znode version（需自行传给资源端） | `IsOwner()` Cmp + Txn（资源在 etcd 时原生支持） |
| 客户端 | Curator（Java） | clientv3/concurrency（Go） |

两者机制高度同构，差异主要在协议、语言生态和 fencing 便利性。

---

## 7. 三方案对比与选型

### 7.1 对比总表

| 维度 | Redis（Redisson） | ZooKeeper（Curator） | etcd（concurrency） |
| --- | --- | --- | --- |
| 一致性模型 | AP | CP | CP |
| 共识 | 无（主从异步） | ZAB 多数派 | Raft 多数派 |
| 性能量级 | 最高（单实例 10万+ ops/s 量级） | 中（数千~数万，写走多数派+fsync） | 中（数千~数万，写走多数派+fsync） |
| 互斥原语 | `SET NX` / hash Lua | 临时顺序节点最小序号 | Txn `CreateRevision==0` |
| 锁释放 | TTL + 看门狗续期 | session 超时删节点 | lease 过期删 key |
| 崩溃后释放延迟 | ≤ TTL（默认 30s） | ≤ session timeout | ≤ lease TTL（默认 60s） |
| 公平性 | 默认非公平；fairLock 可选 FIFO | 天然 FIFO（顺序节点） | 天然 FIFO（revision） |
| 可重入 | hash 计数（线程级，服务端） | 客户端 threadData 计数（进程内） | session 复用 key，**无计数** |
| 所有权校验 | value（`id:threadId`）+ Lua | 节点归属 session | key 归属 lease |
| 主从切换丢锁 | **会**（异步复制） | 不会（多数派 commit） | 不会（多数派 commit） |
| 时钟敏感 | TTL 依赖非单调时钟 | session 由集群判定，不依赖客户端时钟 | lease 由集群判定，不依赖客户端时钟 |
| GC 暂停误释放 | 会（TTL 过期/续期失败） | 会（session 过期） | 会（lease 过期） |
| 运维复杂度 | 低（多数团队已有 Redis） | 中高（独立 ZK 集群） | 中高（独立 etcd 集群） |
| 典型适用 | 效率锁、高并发、已有 Redis | 正确性锁、Java 生态、需公平 | 正确性锁、Go/K8s 生态、需 fencing |

（性能为量级参考，实际取决于硬件、网络、节点数与竞争程度。）

### 7.2 选型决策

```mermaid
flowchart TD
    A["需要跨进程互斥"] --> B{"锁失效会损坏数据/资损？"}
    B -- 否（效率锁） --> C{"已有 Redis？"}
    C -- 是 --> D["Redisson 单实例锁 + 看门狗 + 业务幂等"]
    C -- 否 --> E["就近选已有存储；不必专门上 CP"]
    B -- 是（正确性锁） --> F{"资源端能做 fencing/唯一约束/乐观锁？"}
    F -- 能 --> G["优先资源端约束；锁可降级为效率锁"]
    F -- 不能 --> H{"技术栈/已有设施？"}
    H -- Java/已有 ZK --> I["Curator InterProcessMutex + fencing"]
    H -- Go/K8s/已有 etcd --> J["concurrency.Mutex + IsOwner/fencing"]
    H -- 只有 Redis --> K["Redis 锁 + 独立单调 token + 资源端校验"]
    G --> L["见 idempotency-and-dedup / distributed-transactions"]
```

### 7.3 三个常见误区

- **「CP 锁就绝对安全」**：错。ZK/etcd 只保证「锁服务内部」的互斥与不丢锁，**客户端 GC 暂停导致的过期后写入**它们同样防不住（第 8 节）。CP 解决的是「锁丢失」，fencing 解决的是「过期后仍写」。
- **「Redis 锁不能用」**：错。效率锁场景 Redis 锁 + 幂等完全够用，且性能最好；不能用的是「拿 Redis 锁单独承担正确性」。
- **「Redlock 是 Redis 锁的升级版」**：错。Redlock 解决的是主从丢锁，但引入时钟依赖、且不提供 fencing；Redisson 已废弃 `RedissonRedLock`。正确性升级方向是 CP 锁或 fencing，不是 Redlock。

---

## 8. fencing token

### 8.1 为什么任何基于过期时间的锁都无法单靠自身保证正确性

**结论**：只要锁靠「过期时间」自动释放，就存在「客户端暂停 → 锁过期 → 别人拿锁 → 客户端醒来仍写」的窗口。**这与锁服务是 Redis 还是 ZK/etcd 无关**，是过期时间模型的固有缺陷。

Kleppmann 的经典时序（token 33/34 例子）：

```mermaid
sequenceDiagram
    participant C1 as 客户端 1
    participant L as 锁服务
    participant S as 存储
    participant C2 as 客户端 2
    C1->>L: 加锁，获得 token 33
    Note over C1: GC / STW / 网络暂停（超过 TTL）
    L->>L: 锁过期
    C2->>L: 加锁，获得 token 34
    C2->>S: 写（token 34）
    S-->>C2: OK
    Note over C1: 暂停结束，仍以为持锁
    C1->>S: 写（token 33）
    alt 无 fencing
        S-->>C1: OK → 旧写覆盖新写，数据损坏
    else 有 fencing
        S-->>C1: 拒绝（33 < 已见过的 34）
    end
```

**关键**：在写之前检查「锁是否过期」**没用**。Kleppmann 原文：

> "GC can pause a running thread at *any point*, including the point that is maximally inconvenient for you (between the last check and the write operation)."

网络延迟同理（他举了 GitHub  packets 延迟约 90 秒的事故）：写请求发出时锁还在，到达存储时锁已过期。**你无法对时间做任何假设**，所以「加锁 → 读 → 改 → 写 → 解锁」这段代码无论配什么锁服务都是不安全的。

### 8.2 机制：单调递增 token + 资源端主动校验

**结论**：fencing token 是一个**每次加锁严格单调递增**的数，随**每个写请求**发给资源端；资源端记住已处理的最大 token，**拒绝任何 token 回退的写**。

> "Note this requires the storage server to take an active role in checking tokens, and rejecting any writes on which the token has gone backwards." —— Kleppmann

两个必要条件缺一不可：

1. **锁服务生成严格单调递增的 token**（随机 value 不行，Redis 单节点 `INCR` 在故障切换后可能回退也不行）。
2. **资源端主动校验并拒绝旧 token**（被动记录不够，必须拒绝）。

资源端校验的通用形态（条件写 / CAS）：

```sql
-- 关系库：token 存在资源行上，只接受更大的 token
UPDATE resource SET data = ?, fence_token = ?
WHERE id = ? AND fence_token < ?;
-- 影响行数 0 → 说明已有更大 token 写过，本次是过期写，拒绝
```

```go
// 资源在 etcd：用 IsOwner() 或 ModRevision 比较做 Txn（见 6.5）
client.Txn(ctx).If(v3.Compare(v3.ModRevision("resource"), "<", newRev)).Then(...)
```

### 8.3 三方案各自如何提供 token

| 锁服务 | token 来源 | 单调性保证 | 注意 |
| --- | --- | --- | --- |
| Redis | 独立 key `INCR`（与锁 key 分开） | **弱**：该 key 所在节点故障切换可能丢计数 → 回退 | Redlock 随机 value **不单调**，不能直接当 fencing；需额外单调源 |
| ZooKeeper | `zxid` / znode `version` / `cversion` | 强：zxid 随 Leader epoch + 事务计数单调递增，多数派 commit | Kleppmann 原文举的就是 zxid/znode version |
| etcd | `CreateRevision` / `ModRevision` / `Header.Revision` | 强：全局逻辑时钟，每修改事务 +1，Raft 全序 | `IsOwner()` + Txn 可原生表达（6.5） |

**澄清**：Kleppmann 原文只提 ZooKeeper，未提 etcd；etcd revision 是同类机制的推广。Redis 要做 fencing 必须引入**独立的单调源**（如数据库自增、号段），不能指望锁 key 本身——这也是 [分布式 ID 生成](distributed-id-generation.md) 里单调号段的用武之地。

### 8.4 工程落地代价

**结论**：fencing 不是「加个字段」那么简单，它把正确性责任从锁服务转移到了**资源端**，代价真实存在。

| 代价 | 说明 |
| --- | --- |
| 资源端必须支持条件写 | DB 加 version/token 列 + 条件 UPDATE；对象存储需 CAS；**外部 API/物理设备往往无法改造** |
| token 必须随每个写请求传递 | 漏一个写路径就留一个洞；重试/补偿路径也要带 token |
| 与幂等/重试交互 | 过期写被拒绝后，业务要能区分「锁丢失」与「正常失败」，避免误重试（见 [幂等与去重](idempotency-and-dedup.md)） |
| 单调源的可用性 | token 源本身要高可用且单调，否则 fencing 失效 |

**antirez 的反驳点正在这里**：如果资源端能做 fencing/线性一致校验，「you probably don't need a distributed lock at all, or … just a weak lock」；而强锁恰恰用在**资源端无法校验**的场景（移动物理对象、调用不可改造的外部 API）。所以工程上：

- 资源端可改造 → **优先资源端约束**（唯一索引/乐观锁/CAS），锁降级为效率锁甚至去掉。
- 资源端不可改造 → 只能用强锁 + 业务容忍偶发双写，或把操作改造成可幂等/可补偿（见 [分布式事务](distributed-transactions.md)）。

### 8.5 追问：fencing vs 乐观锁 vs 分布式事务

- **fencing**：锁服务发单调 token，资源端拒旧 token；解决「过期后仍写」。
- **乐观锁**：资源自带 version，写时 `WHERE version=?`；不依赖锁，解决「并发覆盖」。两者可叠加。
- **分布式事务**：跨多资源原子性（2PC/TCC/Saga），解决「多步要么全成要么全败」；与锁/fencing 正交。详见 [分布式事务](distributed-transactions.md)。

---

## 9. 排查与踩坑清单

### 9.1 故障清单

| 症状 | 根因 | 排查 | 修复 |
| --- | --- | --- | --- |
| 锁未释放，其他客户端饿死 | 业务异常未 `finally unlock`；或线程死循环但进程存活（看门狗一直续期） | Redis `PTTL`/`HGETALL` 看持有者；jstack 看线程是否卡死 | `try/finally` + `isHeldByCurrentThread()` 再 unlock；死循环加超时/中断 |
| 死锁 | 多锁获取顺序不一致（A→B vs B→A） | 梳理各服务加锁顺序 | 全局固定顺序；`tryLock` 带超时；`MultiLock` 统一获取 |
| 续期风暴 | 大量锁各起一个时间轮任务，续期 Lua 打热 key | 监控 Redis QPS/时间轮任务数 | 升级批量续期版本（master `LockRenewalScheduler`）；减少锁数量 |
| 锁粒度太粗 | 全局锁串行化无关业务 | 看锁 key 是否含实体 ID | 按实体分锁 `lock:order:{id}`；必要时分段 |
| 误删他人锁 | value 未校验 / `GET`+`DEL` 非原子 | 复现并发释放 | Lua 校验 / `DELEX IFEQ`（2.1）；Redisson 自动抛 `IllegalMonitorStateException` |
| 主从切换丢锁 | 异步复制 + failover | `INFO replication`、哨兵/Cluster failover 事件、切换后锁 key 是否存在 | `checkLockSyncedSlaves`；正确性场景换 CP 或 fencing；业务幂等兜底 |
| ZK 锁「凭空消失」 | session 超时误释放（GC/网络） | Curator `ConnectionStateListener` LOST/SUSPENDED；ZK server 日志 session expiry | 当作锁丢失处理；调 session timeout；fencing |
| etcd 锁「凭空消失」 | lease 过期（KeepAlive 断流） | `session.Done()` 是否关闭；etcd lease 日志 | 监听 `Done()`；调 lease TTL；fencing |
| 并发进入临界区 | TTL < 业务 P99 | 量业务耗时分布 | 看门狗（不指定 leaseTime）或加大 TTL；正确性场景 fencing |
| 锁 key 热点 | 单 key 高 QPS 打满单分片 | `--hotkeys`、监控 | 按实体拆 key；本地锁 + DB 约束替代 |

### 9.2 什么时候不该用分布式锁

**结论**：很多「需要分布式锁」的场景，其实有更便宜、更正确的替代。先问「能不能不用锁」。

| 场景 | 替代方案 | 为什么更好 | 参考 |
| --- | --- | --- | --- |
| 防重复插入 | DB **唯一约束** + 捕获冲突 | 数据库天然互斥，无需外部锁 | [幂等与去重](idempotency-and-dedup.md) |
| 并发更新同一行 | **乐观锁** version 列 | 无锁、无过期问题 | [分布式事务](distributed-transactions.md) |
| 串行化处理 | **队列**单消费者 / 按 key 分区 | 把互斥变成顺序，天然无竞争 | — |
| 防重复提交/消费 | **幂等设计**（token/去重表） | 允许并发，结果幂等 | [幂等与去重](idempotency-and-dedup.md) |
| 缓存击穿互斥重建 | 本地锁 + single-flight + DB 约束 | 跨进程重复重建可容忍（效率锁） | [Redis 总结 §6.2](../redis/summary.md) |
| 跨资源原子性 | **分布式事务**（2PC/TCC/Saga） | 锁解决不了多资源原子性 | [分布式事务](distributed-transactions.md) |
| 限制并发数（非互斥） | **限流/信号量** | 目标是容量控制不是互斥 | [限流与熔断](rate-limiting-and-circuit-breaking.md) |

**判断口径**：如果「偶尔两个进程同时做」只是多花成本（效率），用幂等/唯一约束比锁更稳；如果「同时做」会损坏数据（正确性），先想资源端约束，再想 CP 锁 + fencing，最后才是 Redis 锁。

### 9.3 监控清单

- Redis：锁 key 的 `PTTL` 分布、`HGETALL` 持有者、failover 事件、续期失败日志（`Can't update lock … expiration`）。
- ZK：session 过期事件、`ConnectionStateListener` 状态、临时节点数量、写延迟（ZAB commit）。
- etcd：`session.Done()` 关闭事件、lease 续约失败、Raft apply 延迟、revision 增速。
- 通用：加锁等待时间 P99、持锁时长 P99、锁竞争次数、fencing 拒绝次数。

---

## 10. 高频追问集

**Q1：Redis 锁为什么不能保证绝对正确？**
期望答案：三个独立原因——① 主从异步复制 + failover 丢锁（AP 固有）；② TTL 依赖非单调时钟，跳变可致提前过期；③ 客户端 GC/网络暂停后锁已过期仍写（过期时间模型固有，与锁服务无关）。前两个是 Redis 特有，第三个 ZK/etcd 也有。正确性需 fencing 或资源端约束。

**Q2：Redlock 到底能不能用？**
期望答案：分场景。效率锁不值得上（单实例 + 幂等更便宜）；正确性锁不能单独用（无 fencing、依赖时钟/暂停有界）。Kleppmann 批「neither fish nor fowl」，antirez 反驳相对时间 + 资源端 Check-and-Set 并承认应改单调时钟。Redisson 已废弃 `RedissonRedLock`。官方 disclaimer 明确「should implement fencing tokens」。

**Q3：看门狗什么时候不启动？**
期望答案：指定了 `leaseTime`（`leaseTime > 0`）就不启动；只有未指定（`lock()` 传 -1）才启动。默认 30s TTL、每 10s（TTL/3）续期。续期异常时只记日志 + 停止续期，不主动 unlock、不通知业务。线程死循环但进程存活会一直续期。

**Q4：ZK 锁为什么比 Redis 锁可靠但更慢？**
期望答案：可靠——写走 ZAB 多数派 commit 才返回，主从切换不丢锁；session 由集群判定，不依赖客户端时钟。慢——每个写要多数派 ACK + 事务日志 fsync，一次加锁多次 RPC，吞吐量级低于 Redis 单内存操作。但「可靠」仅指锁服务内部，客户端 GC 暂停误释放仍需 fencing。

**Q5：fencing token 怎么落地？**
期望答案：锁服务发严格单调递增 token（ZK zxid / etcd revision / 独立单调源），随每个写请求传给资源端，资源端记最大 token 并拒绝回退写（条件 UPDATE / CAS / Txn）。代价：资源端必须可改造、token 不能漏传、与幂等重试交互。资源端不可改造时 fencing 落不了地，这正是 antirez 强调强锁价值的场景。

**Q6：etcd 锁的 revision 为什么单调？**
期望答案：revision 是 64 位全局逻辑时钟，每个修改事务 +1；所有成员按同一份 Raft 日志顺序 apply，写入 backend B+tree。因此集群内全序、持久化、不受单节点时钟影响。`CreateRevision` 定序等待者，`ModRevision`/`IsOwner()` 可做 fencing。

**Q7：ZK 锁为什么监听前驱而不是父节点？**
期望答案：避免羊群效应。watch 父节点 → 锁释放唤醒全部等待者、只有一个成功，其余浪费 RPC；watch 前驱 → 每个节点只被一个客户端 watch，释放一次只唤醒一个，链式前进。代价是竞争串行。

**Q8：Redisson 可重入怎么实现？跨线程能重入吗？**
期望答案：hash 结构，field = `实例UUID:threadId`，value = 重入次数，Lua `hincrby` 原子递增/递减。线程级重入，跨线程不可（field 含 threadId）；不同 Redisson 实例即使同 threadId 也是不同 field。

**Q9：etcd 锁可重入吗？**
期望答案：同一 Session 再 Lock 会复用 key（Txn Else 分支），看似重入，但**无计数**，Unlock 一次即 Delete key 整个释放。跨进程不重入（key 含 leaseID）。与 Redisson 的计数重入、Curator 的客户端 map 重入都不同。

**Q10：session timeout / lease TTL 怎么调？**
期望答案：两难——短则崩溃后释放快但 GC/网络抖动易误过期，长则误过期少但崩溃后占用久。按业务 GC 特征、网络质量、可容忍的锁占用时长权衡。ZK 范围 2~20×tickTime，etcd 默认 60s。无论怎么调，正确性场景都要 fencing，因为调参消除不了「暂停后仍写」。

---

## 11. 参考资料

**官方文档**

- Redis 分布式锁模式页（含 Redlock 算法、Disclaimer、异步复制失效时序）：<https://redis.io/docs/latest/develop/clients/patterns/distributed-locks/>
- ZooKeeper Recipes（Locks 配方、羊群效应、guid 恢复）：<https://zookeeper.apache.org/doc/r3.9.3/recipes.html>
- ZooKeeper Programmer's Guide（session、临时节点、watch、一致性保证）：<https://zookeeper.apache.org/doc/r3.9.3/zookeeperProgrammers.html>
- ZooKeeper Internals（ZAB）：<https://zookeeper.apache.org/doc/current/zookeeperInternals.html>
- etcd learning/api（revision、MVCC、Txn、lease）：<https://etcd.io/docs/v3.5/learning/api/>
- etcd concurrency 包：<https://pkg.go.dev/go.etcd.io/etcd/client/v3/concurrency>
- Redisson 文档（Locks and synchronizers）：<https://redisson.pro/docs/data-and-services/locks-and-synchronizers>

**争议原文**

- Martin Kleppmann, *How to do distributed locking*（2016-02-08）：<https://martin.kleppmann.com/2016/02/08/how-to-do-distributed-locking.html>
- antirez, *Is Redlock safe?*：<https://antirez.com/news/101>

**源码锚点（按本文基线核实）**

- Redisson `redisson-3.35.0`：`Config#lockWatchdogTimeout`（默认 30000ms）、`RedissonLock#tryAcquireAsync` / `#tryLockInnerAsync` / `#unlockInnerAsync` / `#lock`、`RedissonBaseLock#getLockName` / `#scheduleExpirationRenewal` / `#renewExpiration` / `#renewExpirationAsync` / `#cancelExpirationRenewal`、`RedissonFairLock#tryLockInnerAsync`、`RedissonRedLock`（`@Deprecated`）。master 开发线续期已重构至 `org.redisson.renewal.LockRenewalScheduler` / `LockTask`。
- Curator `apache/curator` master：`InterProcessMutex#internalLock` / `#release`、`LockInternals#attemptLock` / `#internalLockLoop` / `#deleteOurPath`、`StandardLockInternalsDriver#createsTheLock` / `#getsTheLock` / `#fixForSorting`。
- etcd main `client/v3/concurrency`：`mutex.go`（`NewMutex` / `tryAcquire` / `Lock` / `Unlock` / `IsOwner`）、`key.go`（`waitDeletes` / `waitDelete`）、`session.go`（`NewSession` / `Done` / `Close` / `Orphan`，`defaultSessionTTL=60`）。

**交叉链接**

- [Redis 总结 §7](../redis/summary.md)（最小实现与错误清单）、[Java 并发总结](../backend/java/concurrency/summary.md)（本地锁）
- [CAP 与一致性模型](cap-and-consistency-models.md)、[共识与 Raft](consensus-and-raft.md)、[时钟与顺序](clocks-and-ordering.md)
- [幂等与去重](idempotency-and-dedup.md)、[分布式事务](distributed-transactions.md)、[分布式 ID 生成](distributed-id-generation.md)、[限流与熔断](rate-limiting-and-circuit-breaking.md)

---

## 附：一页速记

1. **四个要求**：互斥、无死锁（崩溃可释放）、容错（锁服务 HA）、所有权（只释放自己的）。
2. **先分效率锁还是正确性锁**：锁失效只是多花成本 → Redis + 幂等；会损坏数据 → CP 锁或 fencing。
3. **Redis 三大失效**：主从异步复制 failover 丢锁、TTL 依赖非单调时钟、GC 暂停后过期仍写。前两个 Redis 特有，第三个所有过期锁都有。
4. **Redlock**：N 个独立 master 多数派，`MIN_VALIDITY=TTL-(T2-T1)-CLOCK_DRIFT`，延迟重启/fsync=always 保持久化安全；无 fencing、依赖时钟，正确性不能单独用，Redisson 已废弃。
5. **Redisson**：hash 重入（`UUID:threadId` → 计数）；看门狗仅未指定 leaseTime 时启动，30s TTL / 10s 续期；续期失败只停续期不通知业务；unlock Lua + pub/sub 信号量唤醒，非自旋。
6. **ZK**：临时顺序节点 + 监听前驱（防羊群）；session 超时集群删节点；写走 ZAB 多数派，不丢锁但慢；Curator 重入是客户端 map，等待用 `Object.wait`、监听用 `getData`。
7. **etcd**：lease + revision + Txn CAS；`waitDeletes` watch 前驱 revision 公平等待；revision 全局单调（Raft 全序）；`IsOwner()` + Txn 原生 fencing；session 复用 key 但无重入计数。
8. **fencing**：严格单调 token + 资源端主动拒旧写；ZK zxid / etcd revision 天然单调，Redis 需独立单调源；资源端不可改造时落不了地。
9. **CP ≠ 绝对安全**：CP 解决「锁丢失」，fencing 解决「过期后仍写」，两者正交。
10. **能不用锁就不用**：唯一约束、乐观锁、队列串行化、幂等设计往往比分布式锁更便宜更正确。

**一句话**
> 分布式锁的选型不是「哪个更强」，而是「你愿意为哪种失败付代价」：Redis 付互斥的概率性，ZK/etcd 付性能，而正确性最终都要落到资源端的 fencing 或约束上。
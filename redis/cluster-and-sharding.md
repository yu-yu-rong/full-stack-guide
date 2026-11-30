# Cluster 集群与数据分片：16384 槽、gossip、MOVED/ASK 与扩缩容

> 一句话概括：Redis Cluster 用「固定的 16384 个槽」把数据切分与节点拓扑解耦——key 永远属于某个槽，槽可以被搬来搬去；
> 于是扩容变成「搬槽」，路由变成「查槽」，故障转移变成「把失败主节点的槽交给它的从节点」。理解了槽，Cluster 的一切机制都是槽的状态机。

预计阅读时间：大约 60 分钟

所属主题：[Redis 常见面试题总结](summary.md)

本文以 Redis 7.4 为基线；源码锚点用 文件名#函数名，如 cluster.h#keyHashSlot。注意 Redis 7.2 起源码做了拆分：cluster.c 只保留与具体实现无关的共享层（路由判定、MIGRATE、ASKING 等），gossip 与故障转移等"legacy 实现"在 cluster_legacy.c。

---

## 0. 阅读路线

| 读者 | 建议阅读 | 关注点 |
| --- | --- | --- |
| 初级 / 刚接触 Cluster | 第 1、2 章、5.1~5.3 | 槽是什么、key 怎么映射、MOVED/ASK 的直观区别 |
| 中级 / 日常开发 | 全部，重点第 5、6、8 章 | 客户端路由、迁移期间的读写路径、多 key 限制怎么绕 |
| 高级 / 准备面试 | 第 2.3、4、7 章、高频追问集 | 为什么是 16384、gossip 细节、选举延迟公式与投票条件 |
| 资深 / 做技术选型 | 第 1、6、9、10 章 | Cluster vs 哨兵 + 客户端分片 vs proxy、什么时候不该上 Cluster |

目录：

1. 为什么需要分片：单机的两堵墙与三种解法
2. 槽模型：16384 个槽与 CRC16
3. 节点与拓扑：cluster bus、握手与最小规模
4. gossip 协议：集群如何交换状态
5. 请求路由：smart client、MOVED 与 ASK
6. 槽迁移全流程：扩缩容如何发生
7. 故障转移：PFAIL、FAIL 与从节点选举
8. Cluster 的限制与工程规避
9. 架构选型：Cluster、哨兵 + 客户端分片与 proxy 方案
10. 运维要点与新版参数
11. 高频追问集
12. 参考资料
附：一页速记

---

## 1. 为什么需要分片：单机的两堵墙与三种解法

### 1.1 结论

**主从复制和哨兵只解决"高可用"，不解决"容量"**：无论挂多少从节点，写入仍然落在唯一的主节点上，受两堵硬墙限制——

| 墙 | 表现 | 典型阈值 |
| --- | --- | --- |
| 内存上限 | 单机内存装不下全量数据 | 单实例建议 ≤ 10~16GB（fork/全量同步代价随内存上涨） |
| 写吞吐上限 | 单线程命令执行，吞吐 ≈ `1/单命令耗时` | 单实例写 QPS 数万量级即接近瓶颈 |

主从扩展的是**读**，Cluster 扩展的是**写与容量**：把数据切成 N 份放到 N 个主节点，每个主节点只承担 1/N 的内存、写流量与故障爆炸半径。

### 1.2 三种分片路线总览

| 路线 | 谁来决定 key 在哪个节点 | 代表 | 特点 |
| --- | --- | --- | --- |
| 客户端分片 | 业务客户端自己算哈希 | 一致性哈希 + 哨兵/普通主从 | 服务端无感知，但扩缩容全靠客户端逻辑，一致性哈希有虚拟节点与数据迁移问题 |
| 服务端 proxy | 中间代理层路由 | Twemproxy、Codis、云厂商 proxy | 客户端简单（当单机用），多一层运维与延迟 |
| 服务端无 proxy | 服务端返回重定向 / 客户端内置路由 | **Redis Cluster（smart client）** | 官方原生、去中心化，但客户端必须懂集群协议 |

- 一致性哈希的原理、虚拟节点与扩容时的数据迁移代价，见 [一致性哈希与数据分片](../distributed-systems/consistent-hashing-and-sharding.md)，本文不重复展开。
- Redis Cluster 的选择是**预分片（pre-sharding）**：固定 16384 个槽，key 先映射到槽，槽再映射到节点。扩缩容只改变「槽 → 节点」的映射，「key → 槽」的映射永远不变。
- 交叉视角：Cluster 内部的复制、哨兵的角色分工见 [主从复制与哨兵](replication-and-sentinel.md)；单机吞吐的根因（单线程事件循环）见 [事件循环与线程模型](event-loop-and-io-threads.md)。

**追问：为什么不直接对节点数取模？**
`hash(key) % N` 在 N 变化时几乎所有 key 都要重新映射（扩容即全量搬家）。Cluster 的固定槽就是为了让 N 变化时只有「被搬走的槽」受影响。这是一致性哈希与哈希槽共同的动机，区别在于一致性哈希把「节点」放进哈希环，Cluster 把「槽」放进映射表。

---

## 2. 槽模型：16384 个槽与 CRC16

### 2.1 结论

**key → 槽：`HASH_SLOT = CRC16(key) mod 16384`；槽 → 节点：由集群共识维护、可动态迁移。** 槽是 Cluster 里唯一的"数据归属单位"，key 永远属于某个槽，节点永远以"我负责哪些槽"声明自己。

### 2.2 映射规则与 hash tag

CRC16 采用 XMODEM 变体（多项式 1021），只取 16 位输出中的 14 位（`& 0x3FFF`），等价于 mod 16384。源码中是一个纯函数（cluster.h#keyHashSlot）：

```c
/* We have 16384 hash slots. The hash slot of a given key is obtained
 * as the least significant 14 bits of the crc16 of the key.
 *
 * However, if the key contains the {...} pattern, only the part between
 * { and } is hashed. ... */
static inline unsigned int keyHashSlot(char *key, int keylen) {
    int s, e;
    for (s = 0; s < keylen; s++)
        if (key[s] == '{') break;
    /* No '{' ? Hash the whole key. This is the base case. */
    if (likely(s == keylen)) return crc16(key,keylen) & 0x3FFF;
    for (e = s+1; e < keylen; e++)
        if (key[e] == '}') break;
    /* No '}' or nothing between {} ? Hash the whole key. */
    if (e == keylen || e == s+1) return crc16(key,keylen) & 0x3FFF;
    return crc16(key+s+1,e-s-1) & 0x3FFF;
}
```

提取规则用一张表说清（都是官方文档中的示例）：

| key | 参与哈希的部分 | 结果槽 |
| --- | --- | --- |
| `user1000.profile` | 整个 key | 按 CRC16 计算 |
| `{user1000}.profile` | `user1000` | 与 `{user1000}.following` **同槽** |
| `foo{}{bar}` | 整个 key（`{}` 之间为空，规则回退） | — |
| `foo{{bar}}zap` | `{bar`（第一个 `{` 与其后第一个 `}` 之间的内容） | — |
| `foo{bar}{zap}` | `bar`（只认第一对） | — |

三条铁律：

1. 只有**第一对** `{...}` 生效，且必须非空，否则退化为对整个 key 哈希；
2. hash tag 把多个 key 钉进同一个槽，这是 Cluster 下多 key 命令、事务、Lua 的唯一解法；
3. hash tag 也是**双刃剑**：同槽 = 同节点，滥用会把热点用户全部压到同一个分片（见 8.2）。

### 2.3 为什么是 16384？—— antirez 原文口径

这是 Cluster 面试的必考题。答案出自 antirez 在 GitHub issue（[redis/redis#2576](https://github.com/redis/redis/issues/2576)）中的原话，要点有三：

1. **心跳包携带节点自己的槽配置位图**：gossip 心跳里每个节点都要带上"我负责哪些槽"的原始位图。16384 个槽 = 16384 bit = 2KB；若用 65536 个槽则是 8KB——"prohibitive（不可接受）"。
2. **集群规模的设计上限是 1000 个主节点**：由于其他设计权衡，Redis Cluster 不太可能扩展到超过 1000 个主节点。16384 / 1000 ≈ 每个主节点 16 个槽，够分了；65536 个槽对 ≤1000 节点的集群没有收益。
3. **小集群的位图反而难压缩**：槽位图按理可以压缩，但节点数 N 小的时候，位图里 slots/N 比例的位都是 1，压缩率很差，所以"直接传原始位图"的方案必须让位图本身足够小。

antirez 原文（保留原始拼写）：

> 1. Normal heartbeat packets carry the full configuration of a node, that can be replaced in an idempotent way with the old in order to update an old config. This means they contain the slots configuration for a node, in raw form, that uses 2k of space with16k slots, but would use a prohibitive 8k of space using 65k slots.
> 2. At the same time it is unlikely that Redis Cluster would scale to more than 1000 mater nodes because of other design tradeoffs.
>
> So 16k was in the right range to ensure enough slots per master with a max of 1000 maters, but a small enough number to propagate the slot configuration as a raw bitmap easily. Note that in small clusters the bitmap would be hard to compress because when N is small the bitmap would have slots/N bits set that is a large percentage of bits set.

官方 Cluster 规范（Redis Cluster Specification）同样写明：16384 个槽把主节点数上限固定在 16384，"建议的最大规模是约 1000 个节点"。

**边界与代价**：16384 个槽意味着单集群最多 16384 个主节点（实际上远达不到），且每个槽是独立的迁移/归属单元——槽粒度够细，但粒度再细（如 65536）只会放大心跳与元数据成本，不会让均衡更均匀（CRC16 对 key 的分布才是决定因素）。

**实践**：面试时先给结论"2KB 位图 + 1000 节点设计上限 + 小集群位图难压缩"，再补一句"槽的数量决定的是元数据成本，不是 key 的均匀度"——后者能明显拉开档次。

---

## 3. 节点与拓扑：cluster bus、握手与最小规模

### 3.1 结论

**Cluster 是去中心化的 P2P 网络：每个节点与其他所有节点各维持一对 TCP 连接（一条入、一条出），跑在 cluster bus 上，靠 gossip 同步状态。** 没有 master of masters，没有中心配置存储——配置就是每个节点内存里那份"节点表 + 槽位图"。

### 3.2 cluster bus 与端口

| 端口 | 默认值 | 用途 | 可配置项 |
| --- | --- | --- | --- |
| 客户端端口 | 6379 | 处理客户端命令 | `port` |
| 集群总线端口 | 客户端端口 + 10000 | 节点间 gossip、故障检测、迁移协调 | `cluster-port`（7.0 起，0 表示默认 +10000）、`cluster-announce-bus-port` |

- 总线上跑的是二进制消息（clusterMsg 结构），PING/PONG/MEET/FAIL/FAILOVER_AUTH_REQUEST 等都走它；
- 每个节点对集群内其他每个节点维持**一条出站 + 一条入站**连接；连接空闲超时后按 `cluster-node-timeout` 相关策略保活（cluster_legacy.c 的 accept handler 里以 `cluster_node_timeout/1000*2` 秒设置 TCP keepalive）；
- NAT/容器环境下真实端口与对外端口不一致时，用 `cluster-announce-ip / -port / -bus-port` 显式广播（7.4 还支持 `cluster-announce-hostname`、`cluster-preferred-endpoint-type`，让客户端用 hostname 而非 IP 返回 MOVED 地址）。

### 3.3 握手：从 MEET 到互相认识

新节点加入集群的第一步是 `CLUSTER MEET ip port`：

```mermaid
sequenceDiagram
    participant A as 节点 A（已有集群）
    participant N as 新节点 N
    A->>N: 通过 bus 发送 MEET 消息
    N->>A: 回 PONG（N 把 A 记入节点表）
    A->>A: 收到 PONG，把 N 记入节点表
    Note over A,N: 此后 gossip 会让集群里其他节点<br/>也"认识"N：节点间共享彼此的节点表
```

- MEET 只需要发给集群内**任意一个**节点；因为 gossip 消息携带节点表片段，新节点信息会像传染病一样扩散到全集群；
- 新节点初始无槽（state 是"空"），必须等 reshard 分配槽之后才开始服务。

### 3.4 两个核心数据结构

Cluster 的全部状态就在这两个结构里（定义在 cluster_legacy.c，字段做了节选）：

**clusterNode —— 一个节点的画像**：

| 字段 | 作用 |
| --- | --- |
| `name` | 40 位十六进制随机 ID（节点的永久身份，重启不变） |
| `ip / port / cport` | 地址、客户端端口、总线端口 |
| `flags` | MASTER / SLAVE / PFAIL / FAIL / MEET / HANDSHAKE … |
| `slots[CLUSTER_SLOTS/8]` | **2048 字节位图**：该节点负责的槽（16384/8=2048，即 2.2 节心跳位图的内存形态） |
| `numslots` | 负责的槽数量 |
| `slaveof` | 若是从节点，指向其主节点 |
| `ping_sent / pong_received` | 最近一次 PING 发出 / PONG 收到时间（故障检测的时间戳基础） |
| `fail_reports` | **收到的"该节点已死"报告列表**（PFAIL → FAIL 的证据链） |
| `configEpoch` | 配置纪元：冲突时纪元大者胜（见第 7 章） |

**clusterState —— 本节点眼中的整个集群**：

| 字段 | 作用 |
| --- | --- |
| `nodes` | 字典：node name → clusterNode，即节点表 |
| `slots[16384]` | 槽表：每个槽指向负责它的 clusterNode |
| `migrating_slots_to / importing_slots_from` | 迁移中的槽：目标 / 来源（第 6 章的主角） |
| `currentEpoch` | 当前纪元（故障转移选举用它单调递增） |
| `size` | **持有至少一个槽的主节点数量**（cluster_legacy.c#clusterUpdateState 维护），是投票多数派的分母 |
| `state` | CLUSTER_OK / CLUSTER_FAIL（集群整体是否可用） |

### 3.5 为什么最小规模是 3 主 3 从

**结论：3 主 3 从是能同时满足「故障转移投票多数派」与「每个主节点有从节点可晋升」的最小配置。**

机制链条：

- 判定一个主节点 FAIL 需要**超过半数主节点**报告（`needed_quorum = size/2 + 1`，cluster_legacy.c#markNodeAsFailingIfNeeded）；
- 从节点当选新主也需要**超过半数主节点**投票；
- 2 主场景：1 个挂掉后，`size` 仍按"持有槽的主节点"计算，半数以上 = 2 票，但活着的只剩 1 个主节点——**既判不出 FAIL，也选不出新主**，集群永久卡死在部分失败状态；
- 3 主场景：挂 1 个，剩 2 个主节点 > 3/2，投票可行。

**边界**：3 主 3 从只能容忍「同时挂 1 个主节点」。挂 2 个主节点（无论有无从节点存活）都会让剩余主节点凑不够多数派——这是 gossip 投票模型的固有属性，不是运维失误。Cluster 官方规范对可用性的承诺正是："只要多数主节点可达、且每个失联主节点至少有一个可达从节点，分区后集群就能存活"。

---

## 4. gossip 协议：集群如何交换状态

### 4.1 结论

**Cluster 不靠中心节点分发配置，而靠每秒的 gossip 心跳让配置"传染"到全集群；一次心跳携带约 1/10 随机节点的信息，信息传遍 N 个节点需要 O(log N) 轮。** 代价是没有强一致的配置视图：短暂的时间窗口里，不同节点对"谁负责哪个槽"的认知可能不同，冲突靠 configEpoch 裁决（7.4 节）。

### 4.2 消息类型与结构

| 消息 | 方向 | 作用 |
| --- | --- | --- |
| MEET | 手动触发 | 把新节点拉进集群（3.3） |
| PING | 周期性 | 心跳：自带发送者的节点信息 + 槽位图 + gossip 段 |
| PONG | 应答 | 与 PONG 同构的回应，同时刷新 `pong_received` |
| FAIL | 主节点广播 | 某节点 PFAIL 升级为 FAIL 后，尽快通知全网（不等 gossip 慢慢扩散） |
| FAILOVER_AUTH_REQUEST / ACK | 从节点 ↔ 主节点 | 发起选举 / 投票（第 7 章） |
| PUBLISH / UPDATE 等 | 其他 | 消息广播、过时配置纠正 |

PING/PONG/MEET 三者**报文格式完全相同**（只是 type 字段不同），头部固定部分之后是两段可变内容：

1. **发送者自身状态**：节点 ID、flags、configEpoch、以及 2KB 的槽位图（"我负责这些槽"）；
2. **gossip 段**：若干条 `clusterMsgDataGossip` 记录，每条包含一个其他节点的 ID、flags、ping_sent/pong_received 时间戳、地址端口——相当于"我认识的某个节点最近怎么样"。

### 4.3 gossip 段装多少个节点：源码口径

cluster_legacy.c#clusterSendPing：

```c
     * Since we have non-voting slaves that lower the probability of an entry
     * to feature our node, we set the number of entries per packet as
     * 10% of the total nodes we have. */
    wanted = floor(dictSize(server.cluster->nodes)/10);
    if (wanted < 3) wanted = 3;
    if (wanted > freshnodes) wanted = freshnodes;

    /* Include all the nodes in PFAIL state, so that failure reports are
     * faster to propagate to go from PFAIL to FAIL state. */
    int pfail_wanted = server.cluster->stats_pfail_nodes;
```

三条规则：

| 规则 | 值 | 意图 |
| --- | --- | --- |
| 基础 gossip 数量 | `节点总数 / 10` | 一次心跳随机聊 10% 的节点 |
| 下限 | **3** | 小集群也要保证信息扩散速度 |
| PFAIL 节点 | **全量携带**（额外附加） | 加速 PFAIL → FAIL 的取证 |

### 4.4 传播速度与心跳节奏

- clusterCron 每 100ms 运行一次；对每个超过 `cluster-node-timeout / 2` 没收到 PONG 的节点主动补发 PING；
- 一次 gossip 让消息覆盖全集群的时间是 **O(log N)**：每轮每个节点把信息传给约 10% 的随机节点，类似流行病模型，N = 1000 时通常几轮心跳（秒级）就能收敛；
- **cluster-node-timeout（默认 15000ms）是全集群的"时间刻度"**，同时控制三件事：

| 用途 | 源码位置 | 说明 |
| --- | --- | --- |
| 失联判定（PFAIL） | clusterCron 超时分支 | 超过 node-timeout 没有收到 PONG → 打 PFAIL 标记 |
| 失败报告有效期 | clusterNodeCleanupFailureReports | 报告保留 `node_timeout × 倍数` 的时间后清理 |
| FAIL 撤销窗口 | clearNodeFailureIfNeeded | 槽主恢复可达后，若超过 `node_timeout × 倍数` 才恢复，仍撤销 FAIL |

**边界与代价**：node-timeout 调小 → 故障检测快、故障转移快，但网络抖动更容易误判（引发无谓的主从切换）；调大 → 更稳，但故障期间该分片不可用时间变长。这是 Cluster 少数几个需要按网络质量调优的核心参数。

### 4.5 查看集群状态的命令

```bash
CLUSTER INFO                # 集群健康度：state、slots_assigned/ok/pfail/fail、known_nodes
CLUSTER NODES               # 全量节点表（ID、地址、flags、master、ping/pong、槽区间）——人读
CLUSTER SHARDS              # 7.0 新命令：按"分片（主+从）"视角返回槽分布，JSON-ish 数组
CLUSTER SLOTS               # 旧命令，官方已标记 deprecated，功能被 CLUSTER SHARDS 取代
CLUSTER COUNTKEYSINSLOT 123 # 单槽内 key 数（迁移前后核对用）
CLUSTER GETKEYSINSLOT 123 10# 取槽内 10 个 key（reshard 的核心命令）
```

smart client 拉取拓扑用的正是 `CLUSTER SHARDS`（新）或 `CLUSTER SLOTS`（旧），见第 5 章。

---

## 5. 请求路由：smart client、MOVED 与 ASK

### 5.1 结论

**Cluster 不做请求转发：节点发现 key 不归自己管，只返回"去哪找"的重定向，重新连接是客户端的事。** 生产环境的正确姿势是用 smart client——本地缓存槽表、直连目标节点，把重定向压缩到"槽表过期"这一种场景里。

### 5.2 smart client 的工作方式

```mermaid
flowchart TD
    A["启动/定期刷新"] -->|"CLUSTER SHARDS (或旧版 SLOTS)"| B["构建本地槽表<br/>slot → 节点"]
    B --> C{"读写 key"}
    C -->|"CRC16(key) & 0x3FFF"| D["查本地槽表"]
    D --> E["直连目标节点发命令"]
    E -->|"正常响应"| F["完成"]
    E -->|"-MOVED"| G["更新本地槽表，重试"]
    E -->|"-ASK"| H["单次 ASKING + 重试，不更新表"]
```

| 阶段 | 行为 |
| --- | --- |
| 初始化 | 拉一次 `CLUSTER SHARDS`/`SLOTS`，得到 16384 个槽的归属表 |
| 请求前 | 本地计算槽号（CRC16 + hash tag 规则与 2.2 完全一致），查表直连 |
| 收到 MOVED | **永久性变化**：更新本地槽表后重试，后续请求不再重定向 |
| 收到 ASK | **迁移中的临时状态**：只对本次请求 ASKING + 重发，不更新槽表 |
| 拓扑刷新 | 多数客户端在收到 MOVED 时顺手刷新，或按周期重拉槽表（Lettuce 的 topology refresh、Jedis 的 JedisCluster 均如此） |

不支持的客户端只能走"盲发 + 等重定向"，每跳多一个 RTT；所以**客户端必须支持集群协议**是引入 Cluster 的硬前提（见 8.6）。

### 5.3 MOVED vs ASK：一字之差，语义完全不同

**MOVED —— 槽已永久转移，请记住新地址。**

```mermaid
sequenceDiagram
    participant C as 智能客户端（槽表: 1001→A）
    participant A as 节点 A
    participant B as 节点 B（槽 1001 新主人）
    C->>A: GET order:123（算出槽 1001，发给旧表中的 A）
    A-->>C: -MOVED 1001 10.0.0.2:6381
    C->>C: 更新本地槽表：slot 1001 → B
    C->>B: GET order:123
    B-->>C: "v100"
    Note over C,B: 之后所有槽 1001 的请求都直连 B，<br/>不再有重定向
```

**ASK —— 槽正在迁移，这一次请去新节点问，但别改你的表。**

```mermaid
sequenceDiagram
    participant C as 智能客户端（槽表: 1001→A）
    participant A as 节点 A（MIGRATING → B）
    participant B as 节点 B（IMPORTING ← A）
    C->>A: GET order:123（key 已搬走或不存在于 A）
    A-->>C: -ASK 1001 10.0.0.2:6381
    C->>C: 不更新本地槽表
    C->>B: ASKING
    B-->>C: +OK
    C->>B: GET order:123
    B-->>C: "v100"
    Note over C,A: 下一个请求仍然发给 A——<br/>迁移没结束，槽的"官方归属"仍是 A
```

一张对比表收尾：

| 维度 | MOVED | ASK |
| --- | --- | --- |
| 槽的状态 | 已完成转移（SETSLOT NODE 收尾后） | 迁移进行中（MIGRATING/IMPORTING） |
| 客户端动作 | 更新本地槽表，重试 | 本次 `ASKING` + 重发原命令，**不更新表** |
| 后续请求 | 直连新节点 | 仍按旧表发往原节点 |
| 谁产生 | 任何节点（槽不归它管） | 仅迁移中的槽主（key 不在本地的部分） |

### 5.4 ASKING 到底做了什么

ASKING 是个近乎空操作的命令，唯一作用是给当前连接打一个一次性标记（cluster.c#askingCommand）：

```c
/* The ASKING command is required after a -ASK redirection.
 * The client should issue ASKING before to actually send the command to
 * the target instance. ... */
void askingCommand(client *c) {
    if (server.cluster_enabled == 0) { ... }
    c->flags |= CLIENT_ASKING;   /* one-shot 标记 */
    addReply(c,shared.ok);
}
```

为什么需要它？目标节点对 IMPORTING 槽的默认态度是拒绝的——槽的官方归属还是源节点，来路不明的写入会造成数据混乱。`CLIENT_ASKING` 标记就是"通行证"：路由函数getNodeByQuery 看到 `c->flags & CLIENT_ASKING` 才允许处理这个导入中的槽（cluster.c#getNodeByQuery）：

```c
    if (importing_slot &&
        (c->flags & CLIENT_ASKING || cmd_flags & CMD_ASKING))
    {
        if (multiple_keys && missing_keys) {
            if (error_code) *error_code = CLUSTER_REDIR_UNSTABLE;   /* -TRYAGAIN */
            return NULL;
        }
        /* 单 key：本地执行 */
    }
```

标记是一次性的（one-shot），只对紧接着的下一条命令生效——防止客户端拿着旧通行证长期往导入节点乱写。

**追问：为什么 ASK 场景不直接更新槽表？**
因为迁移中的槽随时可能回退、且源节点才是 gossip 里的官方槽主。若客户端此刻把表改成 B，一旦 reshard 中止，客户端会持续打向一个"非官方"节点，反而产生更多 MOVED。ASK 的设计哲学是：**迁移完成的最终事实由 gossip 与 SETSLOT NODE 广播，客户端槽表只认"已定局"的状态。**

---

## 6. 槽迁移全流程：扩缩容如何发生

### 6.1 结论

**迁移的单位是槽，手段是逐个 key 的 MIGRATE，协调靠三个状态的接力：IMPORTING → MIGRATING → SETSLOT NODE。** 迁移过程中集群不停写：源节点仍是槽的官方主人，已搬走的 key 通过 ASK 临时路由到目标节点。

### 6.2 标准流程（redis-cli --cluster reshard 做的事）

```mermaid
flowchart TD
    S1["① 目标节点 B：<br/>CLUSTER SETSLOT slot IMPORTING A"] --> S2["② 源节点 A：<br/>CLUSTER SETSLOT slot MIGRATING B"]
    S2 --> S3["③ 循环：源节点<br/>CLUSTER GETKEYSINSLOT slot N"]
    S3 --> S4["④ 源节点对每批 key 执行<br/>MIGRATE host port ... KEYS k1 k2 ..."]
    S4 -->|"槽内还有 key"| S3
    S4 -->|"槽已搬空"| S5["⑤ 目标节点 B：<br/>CLUSTER SETSLOT slot NODE B"]
    S5 --> S6["⑥ 依次通知所有主节点执行<br/>CLUSTER SETSLOT slot NODE B<br/>（gossip 广播，槽正式易主）"]
```

| 步骤 | 命令 | 状态变化 |
| --- | --- | --- |
| ① 目标声明进口 | `CLUSTER SETSLOT <slot> IMPORTING <src-id>` | B 的 importing_slots_from 记录 A |
| ② 源声明出口 | `CLUSTER SETSLOT <slot> MIGRATING <dst-id>` | A 的 migrating_slots_to 记录 B；此后 A 上不存在的 key 统一返回 -ASK |
| ③④ 搬 key | `CLUSTER GETKEYSINSLOT <slot> <n>` + `MIGRATE` | key 逐批物理移动 |
| ⑤⑥ 收尾 | `CLUSTER SETSLOT <slot> NODE <dst-id>`（先目标、再全网） | 槽位图易主，configEpoch 提升，gossip 同步新配置，客户端槽表在下次刷新后生效 |

### 6.3 MIGRATE：单个 key 的原子搬运

MIGRATE 在源节点把 key 序列化成 RDB 格式（复用 DUMP 逻辑），通过同步 socket 发给目标节点执行 RESTORE，成功后删除源端 key（cluster.c#migrateCommand）：

```bash
MIGRATE 10.0.0.2 6381 order:123 "" 5000        # 单 key：host port key dst-db timeout
MIGRATE 10.0.0.2 6381 "" 0 5000 KEYS k1 k2 k3  # 3.0.6+ 批量：一次往返搬多个 key
```

关键性质：

| 性质 | 说明 | 代价 |
| --- | --- | --- |
| 原子 | "源 DEL + 目标 RESTORE"在一次同步交互中完成，期间两端各阻塞 | 任意时刻 key 只在一端存在，不会丢也不会双份 |
| 阻塞 | MIGRATE 在**源节点主线程**同步等待目标响应（timeout 毫秒上限） | 大 key、慢网络会卡源节点——reshard 要低峰执行的根本原因 |
| TTL/元数据保留 | RESTORE 携带 TTL、LRU/LFU 元数据；集群内自动改用 RESTORE-ASKING（cluster.c 内部组装命令时写入 `"RESTORE-ASKING"`，让目标节点放行导入槽） | — |
| IO 放大 | 每个 key 都要"序列化 + 网络传输 + 反序列化"，大集合类 key 的成本被完整放大一次 | 大 key 治理（`--bigkeys`）应在 reshard 之前完成 |

`redis-cli --cluster reshard` 内部就是把 ③④ 用 pipeline（默认每批若干 key）封装成自动化循环，并提供 `--cluster-from / --cluster-to / --cluster-slots / --cluster-yes` 参数做非交互式执行。

### 6.4 迁移期间的读写路径（面试深挖点）

以单 key `GET k`（槽 s 正在从 A 迁往 B）为例，路由判定全部发生在源节点 A 的 getNodeByQuery（cluster.c）：

| 请求到达 | key 状态 | 返回 |
| --- | --- | --- |
| A | key 还在 A | 正常执行（A 仍是官方槽主） |
| A | key 已搬走（或 A 上不存在） | `-ASK s B` → 客户端 ASKING 后在 B 执行 |
| B | 带 ASKING 标记 | 正常执行（IMPORTING + 通行证放行） |
| B | 不带 ASKING | 视作"槽不归你"的越权请求，不会执行 |
| A | **多 key 命令**且部分 key 在 A、部分已搬走 | `-TRYAGAIN`（既不能本地执行也不能简单重定向，客户端稍后重试） |
| 任意节点 | 命令的多个 key 落在不同槽（与迁移无关） | `-CROSSSLOT` |

**边界与代价**：

- 迁移期间该槽的读写在功能上无损（ASK 兜住），但多了一跳 RTT，且 TRYAGAIN 会放大重试延迟——大批量 pipeline 在 reshard 期间的失败率会明显上升；
- 已搬走的 key 在源端删除、在目标端落地，中间状态"半槽在 A 半槽在 B"完全合法，持久化、复制都按各节点本地数据各自进行。

**实践**：

- reshard 用 `redis-cli --cluster check` 先体检（槽覆盖、主从配置、节点可达性），低峰执行，单次迁移的槽分批推进；
- 迁移前把大 key 拆掉；`CLUSTER GETKEYSINSLOT` + `COUNTKEYSINSLOT` 可估算每个槽的搬运量，先搬小槽验证链路；
- 迁移期间监控 ASKING 的调用次数（见 10.1），结束后客户端槽表靠 MOVED/刷新机制自然收敛。

---

## 7. 故障转移：PFAIL、FAIL 与从节点选举

### 7.1 结论

**Cluster 的故障转移是"gossip 取证 + 多数派投票"两段式：先由多个主节点独立发现失联（PFAIL），凑够半数升级为 FAIL；然后失败主节点的从节点按"数据新旧"错峰发起选举，拿到多数主节点授权后晋升。** 整个过程不需要任何外部组件，哨兵的角色被内化到了节点自身。

### 7.2 第一步：PFAIL → FAIL

```mermaid
flowchart TD
    A["节点持续对每个 peer 维护<br/>ping_sent / pong_received"] -->|"超过 cluster-node-timeout<br/>没有收到 PONG"| B["打 PFAIL 标记<br/>（主观失联，仅本节点视角）"]
    B --> C["gossip 携带 PFAIL 节点信息<br/>（4.3 节：PFAIL 节点全量附带）"]
    C --> D["各主节点在 fail_reports 里累积证据"]
    D -->|"报告数 +1 ≥ size/2 + 1"| E["升级为 FAIL<br/>并广播 FAIL 消息加速全网感知"]
    D -->|"凑不够多数"| F["保持 PFAIL，等待更多报告或超时自愈"]
```

源码要点（cluster_legacy.c）：

- **PFAIL 判定**：clusterCron 中超过 `cluster-node-timeout` 未收到 PONG 的节点被置 `CLUSTER_NODE_PFAIL`——"possibly failing"，主观下线；
- **FAIL 升级**：markNodeAsFailingIfNeeded 中 `needed_quorum = (server.cluster->size / 2) + 1`，报告者必须本身是主节点（从节点的报告不计入），`size` 是持有槽的主节点数；
- **升级即广播**：判定 FAIL 的主节点立刻发送 FAIL 消息，不等待 gossip 自然扩散——这是 4.3 节"PFAIL 节点全量携带"的另一面；
- **FAIL 可撤销**：槽主恢复可达后，若距 fail_time 未超过 `node_timeout` 的倍数窗口，clearNodeFailureIfNeeded 会摘除 FAIL 标记。

### 7.3 第二步：从节点选举

失败主节点的每个从节点都有资格竞选，但**故意错峰**——延迟公式写死在源码注释里（cluster_legacy.c，failover_auth_time 的计算处）：

```c
        server.cluster->failover_auth_time = mstime() +
            500 + /* Fixed delay of 500 milliseconds, let FAIL msg propagate. */
            random() % 500; /* Random delay between 0 and 500 milliseconds. */
        ...
        /* We add another delay that is proportional to the slave rank.
         * Specifically 1 second * rank. This way slaves that have a probably
         * less updated replication offset, are penalized. */
        server.cluster->failover_auth_time +=
            server.cluster->failover_auth_rank * 1000;
```

即：

```
选举延迟 = 500ms（等 FAIL 消息传播） + random(0~500ms) + rank × 1000ms
```

- **rank 按复制 offset 排序**：offset 最新（数据最全）的从节点 rank = 0，第一个发起选举；rank 越大越晚发起（cluster_legacy.c#clusterGetSlaveRank，注释明确"rank 0 是复制 offset 最大的从节点；相同 offset 可能同 rank"）；
- 选举过程中 rank 变化会动态追加延迟（"Replica rank updated to #N, added X milliseconds of delay"）；
- **手动 failover（`CLUSTER FAILOVER`）跳过全部延迟**——运维主从切换不受此公式约束。

**投票要求**（Redis Cluster 规范口径，面试需记住三条）：

| 要求 | 说明 |
| --- | --- |
| 多数派 | 收到超过半数持有槽的主节点的 `FAILOVER_AUTH_ACK` 才能当选（与 FAIL 判定同一分母） |
| 每个 epoch 一票 | 主节点在某个 currentEpoch 下只会投一次票，防止一轮选举出现两个赢家 |
| 身份与槽位合法 | 请求者必须是"该 FAIL 主节点的从节点"，且它声明要接管的槽在投票者看来确实属于其失败的主节点 |

**当选后发生了什么**：

1. 从节点把 `currentEpoch + 1` 作为自己的选举 epoch 广播授权请求；
2. 拿到多数票后晋升：把自己变成主节点，**继承失败主节点的槽表**，configEpoch 设为选举 epoch（全网最大）；
3. 通过心跳把"新槽表 + 新 configEpoch"扩散出去；其他节点按"configEpoch 大者胜"更新槽视图——**这就是槽位声明的最终裁决机制**：任何两份冲突的槽配置，纪元高、纪元相同则节点 ID 字典序大者生效。

### 7.4 与哨兵故障转移的异同

| 维度 | Cluster 内置故障转移 | 哨兵（Sentinel） |
| --- | --- | --- |
| 组件位置 | 逻辑内置于数据节点（cluster bus 承载） | 独立进程，与数据节点分离 |
| 主观下线 | PFAIL（gossip 视角） | SDOWN（单哨兵 ping 超时） |
| 客观下线 | 半数以上**主节点**报告 → FAIL | quorum 个哨兵同意 → ODOWN |
| 领导者/发起者 | 失败主节点的从节点直接竞选 | 哨兵先选 leader，再由 leader 指定新主 |
| 新主选择 | rank（复制 offset）驱动，天然选数据最全的 | replica-priority → offset 最大 → runid 最小 |
| 配置通知 | gossip 自动扩散，smart client 靠 MOVED/刷新收敛 | 需要客户端订阅哨兵获取 +switch-master |
| 数据分片 | 有（槽模型） | 无（单主全量数据） |

一句话：**哨兵是"外挂的裁判"，Cluster 是"球员兼任裁判"**——少部署一套组件，代价是故障检测与投票必须依赖集群自身的 gossip 健康。

---

## 8. Cluster 的限制与工程规避

### 8.1 结论

**Cluster 用"数据按槽切分"换来了水平扩展，代价是多 key 语义被切碎：一切涉及多个 key 的操作，都被限制在同一个槽内。** 下表是完整限制清单与规避方式：

| 限制 | 表现 | 规避 |
| --- | --- | --- |
| 多 key 命令必须同槽 | `MGET`/`MSET`/`SINTER`/`SUNION` 跨槽报 `-CROSSSLOT` | hash tag；或客户端拆成多次请求 |
| 事务 / Lua 必须同槽 | `MULTI`、`EVAL` 的 key 跨槽被拒绝；Lua 中 `redis.call` 访问的 key 必须都在传入 KEYS 的槽内 | hash tag 打包业务单元；复杂跨槽逻辑下沉到应用层；详见 [事务、Lua 与 Functions](transactions-lua-and-functions.md) |
| 只有 db0 | `SELECT` 不可用 | key 前缀区分命名空间/环境 |
| 跨槽 SCAN 不存在 | `SCAN` 只扫当前节点本分片数据 | 遍历所有主节点分别 SCAN 后合并；8.0 起对 `SCAN MATCH {tag}*` 有槽定向优化（7.4 没有，需自行按 tag 直连对应节点） |
| 复制仍是异步的 | 主节点写成功即返回，从节点落后；故障转移可能丢"已确认"的写入（分片级） | 关键写用 `WAIT`（牺牲延迟）；业务侧对账兜底；见 [主从复制与哨兵](replication-and-sentinel.md) |
| 客户端必须懂集群协议 | 普通 client 会死循环在 MOVED 上 | Lettuce / Jedis 集群模式 / Redisson；自研客户端要实现槽表 + MOVED/ASK 状态机 |
| 发布订阅广播成本 | 普通 Pub/Sub 消息在 Cluster 里全网广播（每个节点都收到） | 7.0+ 用 Sharded Pub/Sub（`SSUBSCRIBE`），消息只路由到 channel 所在槽的分片 |

### 8.2 hash tag 的数据倾斜代价

hash tag 解决多 key 操作的同时引入了新的不均匀：

- **槽级倾斜**：`{user1000}` 的所有数据永远在同一个槽、同一个节点——一个超活跃用户可能把单个分片打成热点（热 key 问题的分片放大版）；
- **迁移成本集中**：一个热门 tag 所在的槽可能包含海量 key，reshard 到它时会长时间卡顿；
- **伪共享陷阱**：把不相关的 key 强行塞进同一个 tag（如全站用 `{app}`），等于退化回单机——所有 key 同槽，Cluster 白建。

**实践口径**：hash tag 的粒度应该是"业务上天然需要原子操作的最小单元"（一个用户、一个订单），而不是"图省事的全局前缀"。热点 tag 的进一步拆解（本地缓存、key 副本分片）见 [主从复制与哨兵](replication-and-sentinel.md) 与 summary 的热 key 章节。

---

## 9. 架构选型：Cluster、哨兵 + 客户端分片与 proxy 方案

### 9.1 三条路线对比

| 维度 | Redis Cluster | 哨兵 + 客户端分片 | proxy 方案（Twemproxy / Codis / 云 proxy） |
| --- | --- | --- | --- |
| 分片方式 | 16384 固定槽，服务端维护 | 客户端一致性哈希/哈希取模 | proxy 维护路由表（Codis 预分片 1024 槽） |
| 路由位置 | smart client 直连 | 客户端直连 | 所有请求过代理 |
| 扩缩容 | 槽迁移，在线完成，客户端无感（槽表刷新后） | 一致性哈希缓解但要自实现迁移；取模则近乎全量重分布 | Codis 支持在线迁移；Twemproxy 不支持（需停机改配置） |
| 多 key 操作 | 同槽限制（服务端强制） | 无此限制（分片规则自己说了算，但跨节点一致性自己负责） | 部分方案聚合实现 MGET（如 Codis），语义由 proxy 决定 |
| 故障转移 | 内置（gossip + 选举） | 哨兵负责 | 各异：Codis 配哨兵；云厂商 proxy 内置 |
| 额外组件 | 无 | 哨兵进程组 | proxy 集群 +（通常）ZooKeeper/etcd 存元数据 |
| 延迟 | 一跳 | 一跳 | 两跳（+ proxy 开销，通常 0.5~1ms 量级） |
| 客户端要求 | 必须支持集群协议 | 要实现分片与节点发现 | 任意普通客户端 |
| 运维复杂度 | 中（槽、gossip、参数） | 中（哨兵 + 分片逻辑分散在客户端） | 高（proxy 本身是有状态服务） |
| 适用场景 | 官方原生、规模持续增长、接受同槽限制 | 老版本 Redis（<3.0）、需要自定义分片规则 | 存量普通客户端迁移成本低、需要平滑多语言接入 |

### 9.2 什么时候不该上 Cluster

上 Cluster 是在**购买水平扩展能力，同时支付语义限制**。以下情况是明确的"不值"：

| 信号 | 为什么不该上 |
| --- | --- |
| 全量数据峰值 < 单实例可用内存的 70% | 单机 + 哨兵完全够用，Cluster 只带来运维复杂度和同槽限制 |
| 多 key / 跨 key 原子操作密集 | hash tag 改造侵入业务，改造收益 < 迁移成本 |
| 大量 Lua/事务依赖跨 key 逻辑 | 同槽约束会逼着重写核心逻辑 |
| 团队没有集群客户端与运维经验 | MOVED/ASK、槽表刷新、reshard 卡顿都是新的故障面 |

**经验法则**：先让单实例健康（≤10~16GB、`maxmemory` 达标、主从 + 哨兵），当"数据量逼近单机内存"或"写吞吐打满单实例"成为持续事实时再迁移 Cluster——迁移本身是可规划的（新建集群 + 双写切换，或逐槽 reshard），不急于在第一天就为想象中的规模付架构税。

---

## 10. 运维要点与新版参数

### 10.1 reshard 期间的监控

| 观测点 | 命令/指标 | 异常信号 |
| --- | --- | --- |
| ASK 流量 | `INFO commandstats` 中 `cmdstat_asking` 的调用数 | 快速增长 = 大量 key 已搬走、客户端还在打旧节点；属迁移期正常现象，迁移结束后应回落 |
| 槽内残余 | `CLUSTER COUNTKEYSINSLOT <slot>` | 长时间不下降说明有大 key 或 MIGRATE 超时，检查慢日志 |
| TRYAGAIN | 客户端错误率 | pipeline 批量请求失败率上升是预期行为，必要时降低批量大小 |
| 集群健康 | `CLUSTER INFO` 的 `cluster_state` | 迁移全程应保持 ok；一旦出现 fail 立即暂停 reshard |
| 节点级抖动 | 源节点慢日志、CPU | MIGRATE 阻塞主线程的体现；控制单批 key 数与 `MIGRATE` timeout |

### 10.2 槽位不均衡排查

```bash
redis-cli --cluster check 127.0.0.1:7000    # 输出每个节点的槽数与 key 数分布
```

不均衡的常见根因：hash tag 过度集中（8.2）、手动 reshard 只从单一来源迁槽（应选 `all` 让各主均摊）、历史上增删节点未重平衡。`redis-cli --cluster rebalance` 可按槽自动均摊（key 级数据量仍受 tag 影响）。

### 10.3 关键参数（Redis 7.4 配置文件核验）

| 参数 | 默认值 | 作用与权衡 |
| --- | --- | --- |
| `cluster-node-timeout` | 15000 | 故障检测刻度（4.4）；网络抖动多的环境适当调大 |
| `cluster-require-full-coverage` | yes | **部分槽失联时是否拒绝整个集群的写**：yes 更保守（任何槽挂都全局 CLUSTERDOWN），no 允许健康分片继续服务。纯缓存场景常设 no（局部不可用优于全局拒绝写），有持久化诉求的场景保持 yes（避免应用写到"缺槽"的半残集群而不自知） |
| `cluster-allow-reads-when-down` | no | 集群整体 fail 状态下是否允许读（配合 no-coverage 使用，读多写少的场景可开） |
| `cluster-allow-replica-migration` | yes | 是否允许"孤儿主节点"从富余分片自动借调从节点；关闭则分片间从节点数量固定 |
| `cluster-migration-barrier` | 1 | 借调的屏障：主节点至少保留 N 个从节点才允许借出 |
| `cluster-replica-validity-factor` | 10 | 从节点数据年龄超过 `node-timeout × factor` 则放弃选举（避免用太旧的副本晋升）；0 表示不检查 |
| `cluster-replica-no-failover` | no | 禁止该从节点自动晋升（灰度/维护期临时止血用） |
| `cluster-link-sendbuf-limit` | 0 | 集群/复制链路发送缓冲上限，超限断开连接，防止慢节点拖垮总线内存 |
| `cluster-port` | 0（= 数据端口 +10000） | 7.0 起可显式指定总线端口，容器/NAT 环境配合 announce 系列（`cluster-announce-ip`、`cluster-announce-port`、`cluster-announce-bus-port`）使用 |

> 参数引入版本未逐一核验（`cluster-allow-replica-migration` 等在 7.4 的 redis.conf 中确认存在；`cluster-port`、announce hostname 系列为 7.x 新增）。以所用版本的 `redis.conf` 注释为准。

### 10.4 扩缩容操作清单

| 操作 | 步骤 |
| --- | --- |
| 扩容 | 新节点 `cluster-enabled yes` 启动 → `redis-cli --cluster add-node`（内部 MEET）→ `--cluster reshard` 迁入槽 |
| 缩容 | `--cluster reshard` 把该节点槽迁空 → `--cluster del-node`（内部 CLUSTER FORGET）→ 下线 |
| 主从再平衡 | 检查每个主节点从节点数 ≥ `cluster-migration-barrier`；不足时手动 `REPLICAOF` 补齐 |

---

## 11. 高频追问集

**Q1：为什么是 16384 个槽而不是 65536？**
antirez 的回答（issue #2576）：心跳要带节点自己的槽位图，16384 槽 = 2KB，65536 槽 = 8KB，心跳里塞 8KB 不可接受；同时集群设计上限约 1000 主节点，16384 个槽足够每主 16 个；小集群里位图置位比例高、压不动，所以必须让原始位图本身小。

**Q2：MOVED 和 ASK 的本质区别？**
MOVED = 槽已永久易主，客户端应更新本地槽表；ASK = 槽迁移中、这个 key 不在这台节点上，本次 ASKING 后去新节点，但不更新表。前者是"地址变更通知"，后者是"单次引路"。

**Q3：ASKING 命令做了什么，为什么需要？**
只做一件事：给连接打一次性 `CLIENT_ASKING` 标记。目标节点对 IMPORTING 槽默认拒绝服务（官方槽主还是源节点），ASKING 是过境通行证，防止迁移期间被无关写入污染。

**Q4：故障转移为什么延迟 500ms + random(0~500ms) + rank×1000ms？**
500ms 让 FAIL 消息先传播；随机段打散多个从节点同时发起选举；rank×1000s 让复制 offset 最新的从节点（rank 0）最先发起，数据最全者最可能当选——源码注释原话是"less updated replication offset, are penalized"。

**Q5：Cluster 怎么保证两个节点不抢同一个槽？**
三道防线：选举要求多数主节点投票（一 epoch 一票）；晋升后 configEpoch 取选举 epoch，全网最大；槽配置冲突时按"configEpoch 大者胜、同纪元节点 ID 字典序大者胜"裁决。

**Q6：Cluster 下为什么 MGET 可能报错？怎么办？**
MGET 的多个 key 若落在不同槽，返回 `-CROSSSLOT`。解法：hash tag（`{user1000}:profile` / `{user1000}:orders`）或客户端拆分。注意 hash tag 会造成数据倾斜，粒度应止于"业务原子单元"。

**Q7：Cluster 是强一致的吗？**
不是。gossip 让槽视图收敛是异步的，复制也是异步的——主节点故障转移后可能丢最近几毫秒的写入；网络分区下旧主若被隔离在少数派一侧，其写入会在恢复后被丢弃（与新主配置冲突时按 configEpoch 裁决）。Cluster 的承诺是最终一致的槽配置 + 尽力保住写入（官方规范明确 "Relaxed write guarantees"）。

**Q8：cluster-require-full-coverage 该开还是关？**
看数据性质：当持久存储用 → 保持 yes（宁可全局拒绝写也不让应用面对缺槽集群）；纯缓存 → 设 no（局部槽不可用时其他分片继续服务），配合客户端降级。

**Q9：reshard 为什么要低峰执行？**
MIGRATE 在源节点主线程同步执行"序列化 + 网络 + 目标 RESTORE"，大 key 会直接卡主线程；且迁移期间同槽请求多一跳 ASK。低峰 + 小批量 + 大 key 预治理是标准姿势。

**Q10：Cluster 和一致性哈希是什么关系？**
都是"固定桶 + 桶随节点走"的思想：一致性哈希用哈希环 + 虚拟节点，Cluster 用 16384 个固定槽。槽方案的槽表由服务端共识维护、客户端可全量拉取，路由语义（MOVED/ASK）更明确；对比细节见 [一致性哈希与数据分片](../distributed-systems/consistent-hashing-and-sharding.md)。

**Q11：能不能只建 3 主不建从？**
技术能跑，故障必死：主节点挂掉后没有从节点可晋升，该分片的槽永久失联；若开了 `cluster-require-full-coverage`，整个集群进入 CLUSTERDOWN。没有从节点的 Cluster 不具备可用性承诺。

**Q12：gossip 消息里携带多少个其他节点的信息？**
`floor(节点数/10)` 个随机节点，下限 3；处于 PFAIL 状态的节点全量携带以加速 FAIL 取证（cluster_legacy.c#clusterSendPing）。

---

## 12. 参考资料

- antirez, [Why Redis cluster is designed to use 16384 slots?（redis/redis#2576）](https://github.com/redis/redis/issues/2576) —— 16384 三条理由的原始出处（引文见 2.3）。
- Redis 官方文档：[Redis Cluster Specification](https://redis.io/docs/latest/operate/oss_and_stack/reference/cluster-spec/) —— 槽模型、CRC16 参数、可用性承诺、投票与 configEpoch 裁决口径。
- Redis 7.4 源码：
  - cluster.h#keyHashSlot（hash tag 提取规则与 `& 0x3FFF`）
  - cluster.c#getNodeByQuery / clusterRedirectClient / askingCommand / migrateCommand（路由判定、ASKING、MIGRATE 与 RESTORE-ASKING）
  - cluster_legacy.c#clusterSendPing（gossip 数量 = 节点数/10、下限 3、PFAIL 全带）
  - cluster_legacy.c#markNodeAsFailingIfNeeded（`needed_quorum = size/2 + 1`）
  - cluster_legacy.c#clusterGetSlaveRank 与选举延迟代码（`500 + random()%500 + rank*1000`）
  - cluster_legacy.c#clusterUpdateState（`size` = 持有槽的主节点数）
- Redis 7.4 `redis.conf`：cluster-* 参数清单（cluster-node-timeout、cluster-require-full-coverage、cluster-allow-replica-migration、cluster-port 等）。
- Redis 官方教程：[Scaling with Redis Cluster](https://redis.io/docs/latest/operate/oss_and_stack/management/scaling/) —— `--cluster reshard` 的交互流程与示例。
- 关联专题：[主从复制与哨兵](replication-and-sentinel.md)、[一致性哈希与数据分片](../distributed-systems/consistent-hashing-and-sharding.md)、[事务、Lua 与 Functions](transactions-lua-and-functions.md)、[事件循环与线程模型](event-loop-and-io-threads.md)。

---

## 附：一页速记

**槽模型**
1. `HASH_SLOT = CRC16(key) mod 16384`（实现是 `& 0x3FFF`）；hash tag 只认第一对非空 `{...}`，空或缺失则哈希整个 key。
2. 16384 的理由：心跳槽位图 2KB（65536 是 8KB）+ 设计上限约 1000 主节点 + 小集群位图难压缩（antirez 原话口径）。

**拓扑与 gossip**
3. cluster bus = 数据端口 + 10000（`cluster-port` 可改）；每对节点一进一出两条连接；新节点靠 MEET 加入，信息靠 gossip 传染。
4. 心跳 gossip 数量 = 节点数/10（下限 3），PFAIL 节点全带；信息传遍全集群 O(log N)。
5. `size` = 持有槽的主节点数；一切多数派的分母。最小 3 主 3 从：2 主挂 1，谁也凑不出多数派。

**路由**
6. smart client：启动拉 `CLUSTER SHARDS`（旧 `SLOTS` 已 deprecated）建槽表，本地算槽直连。
7. MOVED = 永久易主，更新槽表；ASK = 迁移中，本次 ASKING + 重发，不更新表。
8. ASKING = 一次性通行证（`CLIENT_ASKING`），让 IMPORTING 节点放行；多 key 命令在迁移半途返回 TRYAGAIN。

**迁移**
9. 流程：目标 IMPORTING → 源 MIGRATING → GETKEYSINSLOT + MIGRATE（原子：源 DEL + 目标 RESTORE，同步阻塞）→ SETSLOT NODE 全网收尾。
10. MIGRATE 的代价是源节点主线程阻塞 + 单 key IO 放大 → reshard 低峰、小批量、大 key 预治理。

**故障转移**
11. PFAIL（超 node-timeout 未收到 PONG）→ 半数以上主节点报告 → FAIL → 广播。
12. 选举延迟 = 500ms + random(0~500ms) + rank×1000ms，rank 按复制 offset 排序；一 epoch 一票，多数主节点授权；configEpoch 大者声明槽。

**限制与选型**
13. 多 key/事务/Lua 必须同槽（CROSSSLOT），hash tag 是解药也是倾斜源；只有 db0；SCAN 只扫本分片（8.0 才有 tag 定向优化）。
14. 复制仍异步，故障转移可能丢分片级写入；客户端必须支持集群协议。
15. 数据峰值 < 单机内存 70% 或多 key 操作密集 → 别上 Cluster，哨兵 + 单主更香；必须上时选官方 Cluster、Lettuce/Jedis 集群模式。

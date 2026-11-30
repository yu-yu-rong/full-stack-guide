# 一致性哈希与数据分片：分布、路由与扩容

> 一句话概括：数据分片要同时回答三个问题——数据放哪（分布）、请求找谁（路由）、机器变了怎么办（扩容）；
> 朴素哈希取模在扩容时几乎全量迁移，一致性哈希用「环 + 虚拟节点」把迁移量压到 1/N，Redis Cluster 用「16384 个哈希槽 + 显式目录」换来了可控迁移，数据库分片则把赌注押在分片键的选择上——本文讲清每条路线的机制、边界与代价。

预计阅读时间：大约 65 分钟

所属主题：[分布式系统常见面试题总结](summary.md)

本文以 Karger 一致性哈希论文（1997）、Redis 7.x Cluster、ShardingSphere 5.x、MySQL 8.0 为基线。源码锚点用 `类名#方法名`（C 代码用 `文件#函数名`）标注，版本差异单独说明；论文性质与 Redis 槽数理由已对照原文核实，出处见第 10 节。总结文档给结论，本文给机制与证据：每个机制按「结论 → 机制 → 边界/代价 → 实践/追问」展开。

---

## 0. 阅读路线

| 读者 | 建议阅读 | 关注点 |
| --- | --- | --- |
| 初级（1 年内） | 1、2、3.1~3.3、4.1、4.5、5.1~5.2 | 为什么要分片、取模为什么不行、哈希环长什么样、槽与 hash tag、分片键怎么选 |
| 中级（1~3 年） | 全部，重点 3.4~3.5、4.6、5.3、6.2、7 | 虚拟节点与标准差、Java 实现、MOVED/ASK、ShardingSphere 算法、双写迁移、分片后难题 |
| 高级（3 年+） | 2.2、3.2、3.6、4.2~4.4、6.5、7.4~7.5、8 | 迁移量精确推导、Karger 四性质、16384 的官方理由、槽表传播、翻倍扩容、二次查询法、基因法 |
| 选型/架构 | 1.2、3.6、4.3、5.4、6.1、6.5、7、8 | 环 vs 目录的取舍、分片策略对照、停写 vs 平滑、迁移量账本、热点治理 |

目录：

1. 数据分布问题：为什么要拆
2. 朴素哈希取模：为什么不可接受
3. 一致性哈希：环、虚拟节点与最小迁移
4. Redis Cluster 哈希槽：目录式分片的工程答案
5. 数据库分片策略与分片键
6. 扩容与数据迁移
7. 分片后的难题
8. 热点与倾斜
9. 高频面试追问集
10. 参考资料

---

## 1. 数据分布问题：为什么要拆

### 1.1 单机天花板

**结论**：分片（sharding）不是性能优化的「可选项」，而是单机容量与吞吐触顶后的「必选项」。垂直升级（更大的机器）有物理上限且性价比递减，水平拆分把数据与请求摊到多台机器上，代价是分布式系统的全部复杂性。

| 维度 | 单机的典型上限（量级估算，随硬件与负载浮动） | 触顶后的表现 |
| --- | --- | --- |
| 存储容量 | MySQL 单表几千万行后 B+ 树层高增加、DDL 与备份变慢；单盘容量有限 | 查询变慢、运维窗口拉长 |
| 写入吞吐 | 单实例磁盘 IOPS / redo 刷盘能力有限 | 写延迟上升、主从延迟拉大 |
| 连接与 CPU | MySQL 数千连接、Redis 单核命令执行约 10 万 QPS 量级 | 连接打满、单核 100% |
| 内存 | Redis 单实例内存受机器与持久化 fork 开销约束 | 淘汰加剧、fork 卡顿 |
| 故障域 | 一台机器挂 = 全部数据不可用 | 爆炸半径无法收敛 |

这些数字是经验量级而非硬阈值——重点是「总有一个维度先到顶」，而且不同维度触顶的解法不同：读多写少可以先加从库（复制），容量与写入触顶才必须分片。复制与分片的区别见 1.3。

### 1.2 水平拆分的三个目标

**结论**：一个好的数据分布方案要同时满足三个目标，但它们互相牵制，任何方案都是三者的折中：

| 目标 | 含义 | 违反的后果 |
| --- | --- | --- |
| 负载均衡 | 数据量与请求量在节点间大致均匀 | 个别节点先触顶，扩容收益被热点吃掉 |
| 最小迁移 | 节点增删时只移动必要的数据 | 扩容变成全量搬迁，窗口长、风险高、缓存全失效 |
| 路由简单 | 给定 key 能快速、确定地找到节点 | 每次请求多一跳目录查询，或客户端逻辑复杂易错 |

后文的所有方案都可以放进这个坐标系里打分：朴素取模路由最简单但迁移量最大；一致性哈希迁移小但路由要查环、范围查询不友好；Redis 的槽目录路由要维护一张表，但迁移粒度完全可控。**面试时先摆出这三个目标再评价方案，比直接背结论高一个层次。**

### 1.3 术语：sharding、partitioning、replication

| 术语 | 中文惯称 | 边界 | 典型例子 |
| --- | --- | --- | --- |
| sharding | 分片 / 分库分表 | **跨实例**拆数据，每个分片是独立进程/机器，有自己的故障域 | ShardingSphere 分库分表、Redis Cluster、Cassandra |
| partitioning | 分区 | 常指**实例内部**把一张表/一个数据集拆成多块，共享同一进程与资源 | MySQL 8.0 `PARTITION BY`、Kafka topic 的 partition |
| replication | 复制 | 同一份数据放多个副本，解决可用性与读扩展，**不解决容量** | MySQL 主从、Redis 主从 |

两点澄清：

- 术语并非严格统一。Kafka 的 partition 实际是跨 broker 的分布式分片，MongoDB 把 sharding 建立在 range 分区上——**判断标准看「是否跨故障域」，而不是单词本身**。本文统一用「分片」指跨实例拆分。
- MySQL 8.0 的 `PARTITION BY RANGE/HASH/KEY/LIST` 是单实例内的分区：对应用透明、能分区裁剪，但容量与写入仍受单机限制，**它不是分库分表的替代品**。面试把两者混为一谈是高频扣分点。

---

## 2. 朴素哈希取模：为什么不可接受

### 2.1 机制与优点

```text
node_index = hash(key) % N        # N 为节点数
```

路由 `O(1)`、无需任何元数据、数据在理想哈希下均匀——三个目标里它把「路由简单」和「负载均衡」做到了极致。节点数固定时，它完全够用（见 2.3）。

### 2.2 扩容时的迁移量：精确算一笔账

**结论**：`N → N+1` 时，**迁移比例是 `N/(N+1)`**，N 越大越接近 100%。有的资料误写成「迁移 (N-1)/N」——它不是 `N/(N+1)` 的近似，而是收缩方向 `N → N-1` 的精确值（见下表注）；`N → N+1` 的精确值可用中国剩余定理推出，`3 → 4` 即 75%：

key 不迁移的条件是 `k % N == k % (N+1)`。设公共余数为 r（`0 ≤ r < N`），则 `k ≡ r (mod N)` 且 `k ≡ r (mod N+1)`。因为 `gcd(N, N+1) = 1`，由中国剩余定理等价于 `k ≡ r (mod N(N+1))`。r 有 N 个取值，所以：

```text
P(不迁移) = N / (N(N+1)) = 1/(N+1)
P(迁移)   = N/(N+1)
```

| 扩容 | 不迁移比例 | 迁移比例 | 误写的 (N-1)/N |
| --- | --- | --- | --- |
| 3 → 4 | 25% | **75%** | 66.7% |
| 10 → 11 | 9.1% | **90.9%** | 90% |
| 100 → 101 | 1% | **99%** | 99% |

（精确推导基于 key 在大整数空间均匀分布的假设；真实哈希输出空间有限时是极好的近似。）

注：`(N-1)/N` 不是 `N → N+1` 的近似，而是**收缩方向**的精确值——按同样推导，`N → N-1`（撤掉一个节点）时迁移比例恰为 `(N-1)/N`（`3 → 2` 即 66.7%），两个方向的数字很容易被抄混。

**为什么不可接受**，分两种场景看：

- **缓存场景**：扩容瞬间几乎所有 key 的归属都变了，命中率断崖式跌到接近 0，全量请求穿透到数据库——扩容本身引发雪崩。这正是「缓存集群不能简单取模」的根因。
- **存储场景**：99% 的数据要跨机搬迁，迁移窗口以天计，期间新旧路由并存、一致性难保证，扩容从「运维动作」变成「高危项目」。

### 2.3 边界：取模什么时候反而合理

- **节点数永远不变**：无状态服务的实例路由、固定分区的并行计算，取模最简单最快。
- **预分片（pre-sharding）**：先取模到一个**固定的大逻辑分片数**（如 1024），逻辑分片再映射到物理节点。扩容只改「逻辑分片 → 物理节点」的映射表，key 的哈希归属永不变——这其实就是 Redis 槽与 Codis 的思路（见 4、6.5）。**取模的问题从来不是取模本身，而是把「物理节点数」直接当成模数。**

**追问：一致性哈希比取模好在哪？** 不是「更均匀」——理想哈希下两者都均匀；好在**节点数变化时的稳定性**：取模的映射函数随 N 整体改变，一致性哈希的映射只局部改变。这是下一节的主题。

---

## 3. 一致性哈希：环、虚拟节点与最小迁移

### 3.1 哈希环：节点与 key 映射到同一空间

**结论**：一致性哈希（Karger et al., 1997）把哈希值空间组织成一个**环**：节点和 key 用同一个哈希函数映射到环上，key 归属于**沿顺时针方向遇到的第一个节点**（successor）。

```mermaid
flowchart LR
    A["node-A @100"] --> B["node-B @300"] --> C["node-C @700"] -->|"回绕"| A
    K1["key-1 @150"] -.->|"顺时针第一个节点"| B
    K2["key-2 @420"] -.-> C
    K3["key-3 @900"] -.->|"身后无节点，回绕"| A
```

机制拆解：

1. 选一个输出空间很大的哈希函数（如 MD5 取 64 位），把 `[0, 2^64)` 首尾相接看成环；
2. 每个节点计算 `hash(node_id)` 落到环上一点；每个 key 计算 `hash(key)` 落到环上一点；
3. 路由 = 从 key 的位置顺时针找第一个节点；走到空间尽头就回绕到起点（实现上就是 `TreeMap.tailMap` 为空时取 `firstKey`，见 3.5）。

节点把环切成若干段弧，**每段弧上的所有 key 归这段弧终点处的节点**。数据归属完全由「环上几何位置」决定，不需要任何中心目录——这是它与 Redis 槽方案的本质区别（见 4.3）。

### 3.2 Karger 1997 的四条性质

论文 §4.1 定义了评价一致性哈希族的四条性质（已对照原文核实）。面试不必背形式化定义，但要能用白话讲清每条在防什么：

| 性质 | 白话定义 | 防的是什么 |
| --- | --- | --- |
| 平衡性（Balance） | 给定节点视图，key 以高概率大致均匀落到各节点（每节点约 `O(1/|V|)`） | 数据倾斜，个别节点被压垮 |
| 单调性（Monotonicity） | 新增节点后，key 只会「从旧节点搬到新节点」，**不会从一个旧节点搬到另一个旧节点** | 扩容引发无关数据搬迁——取模正是违反了这条 |
| 分散性（Spread） | 不同客户端看到的节点视图不一致时（网络分区、上下线时间差），同一个 key 被映射到的**不同位置总数**要小 | 视图不一致导致同一份数据被写到多处、缓存重复与不一致 |
| 负载（Load） | 视图不一致时，任一节点被所有视图**合计**分配到的 key 总数要小 | 分散性的对偶：单个节点不会被多个视图的映射叠加压垮 |

两点深入：

- **单调性是「一致性」这个名字的来源**：节点集合变化时映射保持最大程度的稳定。朴素取模在 N 变化时几乎全部 key 换归属，单调性彻底不成立。
- **分散性与负载是为「视图不一致」设计的**。1997 年的场景是广域网 Web 缓存：各缓存服务器对「谁活着」的看法天然不同。论文证明其构造能以高概率把 spread 和 load 控制在 `O(t·log C)` 量级（t 为视图差异参数，C 为节点总数）。这提示我们：**一致性哈希不要求全局一致的成员视图也能工作**，这是它相对中心目录方案的可用性优势；成员视图如何收敛属于 Gossip/共识的范畴，见 [共识与 Raft](consensus-and-raft.md)。

### 3.3 节点增删：只动环上相邻区间

**结论**：增加一个节点，只接管「它自己到它顺时针前一个节点」之间那段弧上的 key；删除一个节点，只把它那段弧的 key 交还给顺时针后继。**其余 key 的归属一概不变。**

```text
环上：... ── node-A ──── (弧段 X) ──── node-B ── ...

在弧段 X 中间插入 node-D：
... ── node-A ── (X1) ── node-D ── (X2) ── node-B ── ...
只有 X2 上的 key 从 node-B 改归 node-D，X1 仍归 node-B。
```

迁移量的期望：新节点的落点随机，它接管的弧长期望是环的 `1/(N+1)`（N 为原节点数），即**期望迁移 `1/(N+1)` 的数据**——对比取模的 `N/(N+1)`，这是数量级的差距。删除节点同理，只有被删节点的数据需要搬家（搬到后继），迁移量期望 `1/N`。

**边界**：`1/(N+1)` 是期望值，不是保证。节点少时落点随机性会让实际接管区间忽大忽小——这正是虚拟节点要解决的问题。

### 3.4 虚拟节点：用数量换均匀

**问题**：物理节点直接上环，节点数少时分布严重不均。3 个节点的落点是 3 个随机点，完全可能出现某节点独占 60% 环长的情况；而且节点越少，增删一个节点引起的负载波动越剧烈。

**机制**：每个物理节点不再只映射 1 个点，而是映射 k 个**虚拟节点**（vnode，如 `hash("node-A#0") ... hash("node-A#159")`），每个虚拟节点独立落环、独立接管弧段，路由结果再映射回物理节点。k 足够大时，每个物理节点接管的是「散布全环的许多小弧段」，大数定律把倾斜抹平。

**虚拟节点数与标准差的关系**（近似推导）：把环上相邻点之间的弧长近似看作独立指数分布（均值 `1/(N·k)`），一个物理节点的份额是 k 段弧长之和，其标准差约为 `√k/(N·k) = 1/(N·√k)`，**相对标准差 ≈ `1/√k`**：

| 每物理节点虚拟节点数 k | 负载相对标准差（近似） |
| --- | --- |
| 1（无虚拟节点） | ~100% |
| 10 | ~32% |
| 100 | ~10% |
| 160（libketama 经验值） | ~8% |
| 200 | ~7% |

（弧长独立性是近似假设，精确界见 Karger 论文；工程上记住「**倾斜按 1/√k 收敛**」即可。）经验值 **100~200 个虚拟节点/物理节点**：再往上均匀度收益递减，而环上点数、内存与路由查找成本线性上涨。memcached 客户端 libketama 取 160 点/节点，是流传最广的参考实现。

**节点异构怎么办**：按机器 capacity 加权虚拟节点数——8C16G 的节点配 200 个 vnode，4C8G 的配 100 个，份额期望即 2:1。这是「加权一致性哈希」的标准做法。

**一个容易忽略的边界**：**给已有节点动态增减虚拟节点（调权重）会破坏单调性**——新插入的 vnode 点会从「别的旧节点」手里抢走弧段，数据在旧节点之间迁移。单调性只对「物理节点整体增删、vnode 映射固定」成立。所以权重调整要当成一次小型 resharding 对待，而不是免费操作。

### 3.5 可运行 Java 实现：TreeMap + tailMap + 回绕

**结论**：一致性哈希的路由核心只有三行——`tailMap(h)` 找顺时针候选，空则 `firstKey()` 回绕。下面是一份完整可运行的最小实现（JDK 8+ 标准库，无第三方依赖；**未编译运行，输出为理论预期值**）：

```java
import java.nio.charset.StandardCharsets;
import java.security.MessageDigest;
import java.security.NoSuchAlgorithmException;
import java.util.SortedMap;
import java.util.TreeMap;

/**
 * 最小一致性哈希环：TreeMap 维护「环上坐标 -> 物理节点」。
 * 虚拟节点解决倾斜；tailMap + firstKey 实现顺时针查找与回绕。
 */
public class ConsistentHashRing {

    private final TreeMap<Long, String> ring = new TreeMap<>();
    private final int baseVnodes;

    public ConsistentHashRing(int baseVnodes) {
        this.baseVnodes = baseVnodes;
    }

    public void addNode(String node) {
        addNode(node, 1);
    }

    /** weight：异构加权，虚拟节点数 = baseVnodes * weight */
    public void addNode(String node, int weight) {
        for (int i = 0; i < baseVnodes * weight; i++) {
            ring.put(hash(node + "#VN" + i), node);
        }
    }

    public void removeNode(String node) {
        removeNode(node, 1);
    }

    public void removeNode(String node, int weight) {
        for (int i = 0; i < baseVnodes * weight; i++) {
            ring.remove(hash(node + "#VN" + i));
        }
    }

    /** 路由：顺时针找第一个节点，越过空间尽头则回绕 */
    public String route(String key) {
        if (ring.isEmpty()) {
            return null;
        }
        long h = hash(key);
        SortedMap<Long, String> tail = ring.tailMap(h);      // 坐标 >= h 的所有点
        long target = tail.isEmpty() ? ring.firstKey() : tail.firstKey();
        return ring.get(target);
    }

    /** MD5 取前 8 字节并抹掉符号位：环空间 [0, 2^63)，保证坐标非负 */
    private static long hash(String key) {
        try {
            MessageDigest md = MessageDigest.getInstance("MD5");
            byte[] d = md.digest(key.getBytes(StandardCharsets.UTF_8));
            long h = 0;
            for (int i = 0; i < 8; i++) {
                h = (h << 8) | (d[i] & 0xFFL);
            }
            return h & Long.MAX_VALUE;
        } catch (NoSuchAlgorithmException e) {
            throw new IllegalStateException("MD5 not available", e);
        }
    }

    public static void main(String[] args) {
        ConsistentHashRing ring = new ConsistentHashRing(160);
        ring.addNode("node-A");
        ring.addNode("node-B");
        ring.addNode("node-C");

        int total = 100_000;
        String[] before = new String[total];
        for (int i = 0; i < total; i++) {
            before[i] = ring.route("key-" + i);
        }

        ring.addNode("node-D");                 // 3 节点 -> 4 节点
        int moved = 0;
        for (int i = 0; i < total; i++) {
            if (!before[i].equals(ring.route("key-" + i))) {
                moved++;
            }
        }
        // 预期输出：约 25%（期望 1/(N+1) = 1/4），且只迁向 node-D
        System.out.printf("moved: %.2f%%%n", moved * 100.0 / total);
    }
}
```

实现要点与追问方向：

| 要点 | 说明 |
| --- | --- |
| 为什么用 `TreeMap` | 环 = 有序映射，`tailMap`/`firstKey` 都是 `O(log M)`（M = 环上总点数 = N×k），红黑树实现 |
| 回绕的语义 | `tailMap(h)` 为空说明 key 落在「最后一个点之后」，顺时针回绕到第一个点——环的闭合就这一行 |
| 哈希函数选择 | 要均匀且跨进程稳定：MD5/MurmurHash 可以，`String.hashCode()` 也能用但分布质量一般；**不要用带随机种子的哈希**（进程间路由不一致） |
| 线程安全 | `TreeMap` 非线程安全。读多写少用 `ConcurrentSkipListMap` 替换（接口兼容 `tailMap`），或写时复制整环——节点变更是低频操作 |
| 坐标碰撞 | 两个 vnode 哈希到同一点时 `put` 覆盖，概率约 `M²/2^64`，工程上可忽略 |

### 3.6 边界与代价：一致性哈希不是万能药

| 边界 | 说明 | 缓解 |
| --- | --- | --- |
| 范围查询不友好 | key 被哈希打散，`[a, b]` 区间查询要扫全环/全节点 | 范围需求强的场景改用 range 分片（见 5.1） |
| 热 key 依旧热 | 哈希只解决**数据分布**，不解决**访问倾斜**：一个爆款 key 仍打爆一个节点 | 热 key 拆分/本地缓存，见第 8 节 |
| 内存与查找成本 | 环上 N×k 个点，路由 `O(log(N·k))`；k=160、N=1000 时 16 万点 | 客户端缓存环；超大规模考虑 Maglev 式查找表（见下） |
| 调权重破坏单调性 | 动态增减 vnode 引起旧节点间迁移（3.4） | 权重变更走受控 resharding |
| 迁移不可定向 | 「把某些 key 搬到某节点」无法直接表达，只能靠节点增删间接影响 | 需要定向迁移时选目录式（Redis 槽） |

**选型延伸**：一致性哈希之外还有两条路线——Rendezvous hashing（最高随机权重，节点增删同样最小迁移，实现更简但路由 `O(N)`）与 Google Maglev 的查找表方案（预生成固定大小查找表，路由 `O(1)`，节点变化时扰动小，适合超大规模负载均衡）。它们与环式方案各有适用域，本文不展开，知道「一致性哈希 ≠ 唯一的最小迁移方案」即可。

---

## 4. Redis Cluster 哈希槽：目录式分片的工程答案

Redis Cluster 没有用一致性哈希，而是用「**固定 16384 个哈希槽 + 槽→节点的显式映射表**」。Cluster 的高可用、故障转移等总结级内容见 [Redis 总结 §5.3](../redis/summary.md)，本节只深挖分片与路由机制。

### 4.1 槽与 CRC16：key 怎么落到槽上

**结论**：`HASH_SLOT = CRC16(key) mod 16384`。CRC16 采用 **XMODEM 变体**（多项式 `0x1021`，初始值 0，`"123456789"` 的校验值 `0x31C3`），16 位输出只取低 14 位——这就是 16384 = 2^14 的由来（官方 Cluster 规范原文核实）。

源码锚点（**版本差异注意**）：

- Redis 7.0：`cluster.c#keyHashSlot`；
- Redis 7.4：`keyHashSlot` 移到 `src/cluster.h` 成为 `static inline` 函数；CRC16 实现在 `src/crc16.c#crc16`。

7.4 的实现（`src/cluster.h`，含 hash tag 逻辑）：

```c
/* We have 16384 hash slots. The hash slot of a given key is obtained
 * as the least significant 14 bits of the crc16 of the key. ... */
static inline unsigned int keyHashSlot(char *key, int keylen) {
    int s, e; /* start-end indexes of { and } */
    for (s = 0; s < keylen; s++)
        if (key[s] == '{') break;
    /* No '{' ? Hash the whole key. This is the base case. */
    if (likely(s == keylen)) return crc16(key,keylen) & 0x3FFF;
    for (e = s+1; e < keylen; e++)
        if (key[e] == '}') break;
    /* No '}' or nothing between {} ? Hash the whole key. */
    if (e == keylen || e == s+1) return crc16(key,keylen) & 0x3FFF;
    return crc16(key+s+1,e-s-1) & 0x3FFF;   /* 只哈希 { } 中间的内容 */
}
```

`0x3FFF` 就是 16383，`& 0x3FFF` 等价于 `% 16384`。官方测试认为 CRC16 在各类 key 上分布足够均匀——**槽内均匀性靠 CRC16，槽间均匀性靠运维把槽平分给节点**，这是两层不同的均匀。

### 4.2 为什么是 16384 而不是 65536

这是 antirez 在 GitHub issue [redis#2576](https://github.com/redis/redis/issues/2576) 里的官方回答（已核实原文），三条理由：

| 理由 | 原文要点 | 数字 |
| --- | --- | --- |
| 心跳包体积 | 心跳包携带节点完整的槽配置，以**原始位图**（raw bitmap）形式传播 | 16384 槽 = 16384/8 = **2KB**；65536 槽 = **8KB**，antirez 称之为 "prohibitive" |
| 集群规模上限 | 出于其他设计权衡，Redis Cluster 不太可能超过 **1000 个主节点** | 16384/1000 ≈ 16 槽/节点，粒度已足够细 |
| 压缩帮不上忙 | 小集群里每个节点持有 slots/N 比例的槽，位图中置位比例高，**难以压缩** | 所以位图按原样传输，别指望压缩省带宽 |

两个澄清（面试加分点）：

- **「槽位图压缩传输」是以讹传讹**。antirez 的原意恰恰相反：小集群位图置位率高、压缩收益差，所以干脆按原始位图传。源码里心跳结构就是定长数组：`cluster_legacy.h` 中 `unsigned char slots[CLUSTER_SLOTS/8]`（2048 字节），没有任何压缩逻辑。
- 16384 是**理论上限**（每节点至少 1 槽），官方建议规模是 **~1000 节点**（Cluster 规范："suggested max size of nodes is on the order of ~1000 nodes"）。槽太少（如 1024）会让大集群每节点槽数过少，迁移与热点治理的粒度不够用——issue 后续讨论也补充了这一点。

### 4.3 为什么不用一致性哈希

**结论**：固定槽 + 显式目录，把「数据归属」从**隐式的环上几何**变成**显式的可编辑映射表**，运维可控性是决定性收益。（以下是基于规范与源码的设计权衡分析；antirez 的直接表述针对的是槽数量，见 4.2。）

| 维度 | 一致性哈希（隐式环） | 哈希槽（显式目录） |
| --- | --- | --- |
| 迁移粒度 | 节点增删决定的弧段，不可指定 | **以槽为单位任意搬**：`CLUSTER SETSLOT` 指哪搬哪 |
| 热点治理 | 热 key 在哪个节点由哈希决定，只能间接调权重 | 把热槽单独迁到空闲节点即可 |
| 归属仲裁 | 依赖各节点环视图一致 | `configEpoch` 单调递增，**last failover wins**，归属冲突有全序裁决 |
| 元数据传播 | 环上 N×k 个点 | 每节点 2KB 位图，心跳顺带传播（4.4） |
| 客户端路由 | 本地算环，O(log N·k) | 本地缓存槽表，O(1) 查表；过期靠 MOVED 纠正 |

一句话：**一致性哈希优化的是「自动、去中心」，哈希槽优化的是「可控、可运维」**。Redis Cluster 选择后者，因为缓存集群的扩缩容、热点治理是高频运维动作，而成员视图收敛可以交给 gossip。

### 4.4 槽→节点映射表怎么传播

机制（Cluster 规范核实）：

1. **心跳携带位图**：每个 PING/PONG 包附带发送者（或其主节点）服务的槽位图，2KB；另附 gossip 段随机捎带若干其他节点的状态。
2. **UPDATE 消息**：接收方发现发送者的槽配置过期（`configEpoch` 更小）时，主动回发新配置强制其更新。
3. **归属裁决两条规则**：槽未分配时，谁声明就归谁；槽已分配时，**`configEpoch` 更大的声明覆盖旧的**——故障转移与 resharding 完成后都靠递增 epoch 让新归属收敛到全集群（"last failover wins"）。

gossip 协议本身的机制与收敛性见 [共识与 Raft](consensus-and-raft.md) 的 Gossip 一节；Cluster 的故障转移流程见 [Redis 总结 §5.3](../redis/summary.md)，此处不重复。

**边界**：槽表是**最终一致**的。客户端本地缓存的槽表可能过期，靠 `MOVED` 重定向纠正（4.6）；极端情况下（多数主节点不可达）集群进入 `cluster-state fail`，拒绝写入——这是可用性换一致性的显式开关（`cluster-require-full-coverage`）。

### 4.5 hash tag：强制同槽

**结论**：多 key 操作（`MGET`、事务、Lua）要求所有 key 同槽。hash tag 让不同 key 强制落同槽：**key 中存在 `{...}` 时，只哈希第一个 `{` 与其后第一个 `}` 之间的非空子串**。

规范给出的精确规则与例子（已核实）：

| key | 实际参与哈希的内容 | 说明 |
| --- | --- | --- |
| `{user1000}.following` / `{user1000}.followers` | `user1000` | 两者同槽，可 `SINTER` |
| `foo{}{bar}` | 整个 key | 第一对 `{}` 中间为空，规则不生效 |
| `foo{{bar}}zap` | `{bar` | 取第一个 `{` 到其后第一个 `}` 之间 |
| `foo{bar}{zap}` | `bar` | 在第一对有效 `{}` 处停止 |

**边界与代价**：hash tag 是「把鸡蛋放回一个篮子」——同 tag 的 key 全部压在一个槽/一个节点上，tag 选得粗（如按租户）会制造数据与访问双重倾斜；且**槽迁移时 tag 内所有 key 一起搬**，大 tag 会拖慢迁移。原则：tag 粒度对齐「必须原子操作的最小 key 集合」，不要更大。

### 4.6 槽迁移：MIGRATING / IMPORTING 与 MOVED / ASK

**结论**：槽迁移期间，一个 key 在任意时刻**只存在于源节点或目标节点之一**（规范原文），靠两个槽状态 + 两种重定向保证路由正确：

迁移命令序列（把槽 8 从 A 搬到 B）：

```bash
# 1. 目标节点标记导入中，源节点标记导出中
redis-cli -p 6380 CLUSTER SETSLOT 8 IMPORTING <A-node-id>
redis-cli -p 6379 CLUSTER SETSLOT 8 MIGRATING <B-node-id>
# 2. 逐批取 key 并原子搬迁（MIGRATE 是同步的：搬完才删源端）
redis-cli -p 6379 CLUSTER GETKEYSINSLOT 8 100
redis-cli -p 6379 MIGRATE 127.0.0.1 6380 "" 0 5000 KEYS key1 key2 ...
# 3. 搬完后向双方（及全集群）宣告新归属
redis-cli CLUSTER SETSLOT 8 NODE <B-node-id>
```

两个槽状态的行为（规范原文核实）：

- 源节点槽处于 **MIGRATING**：key 还在本地就正常服务；key 已搬走则回 `-ASK` 重定向到目标节点。
- 目标节点槽处于 **IMPORTING**：只接受**先发过 `ASKING`** 的请求；否则按正常归属回 `-MOVED`（此时槽表里 owner 还是 A）。`ASKING` 给连接设置一个一次性标志。

**MOVED vs ASK**（高频考点，语义必须分清）：

| 维度 | MOVED | ASK |
| --- | --- | --- |
| 含义 | 槽**已永久**归属别的节点 | 槽**正在迁移**，这个 key 已搬走 |
| 客户端动作 | **更新本地槽表**，以后都发新节点 | **只这一次**去目标节点，且先发送 `ASKING` |
| 后续请求 | 发新节点 | **仍发旧节点**（槽里还有没搬走的 key） |
| 触发时机 | 槽表过期、迁移完成、故障转移后 | 迁移进行中访问已搬走的 key |

```mermaid
sequenceDiagram
    participant C as 客户端
    participant A as 源节点 A（槽 MIGRATING）
    participant B as 目标节点 B（槽 IMPORTING）
    C->>A: GET key（槽 8）
    alt key 还在 A
        A-->>C: 正常返回值
    else key 已迁到 B
        A-->>C: -ASK 8 B:port
        C->>B: ASKING
        C->>B: GET key
        B-->>C: 返回值（ASKING 一次性标志放行 IMPORTING 槽）
        Note over C: 不更新本地槽表，后续请求仍发 A
    end
```

源码锚点：`cluster.c#getNodeByQuery` 计算重定向类型，`cluster.c#clusterRedirectClient` 发送错误。一个规范之外的细节：**多 key 命令遇到「部分 key 已搬走、部分还在」时返回 `TRYAGAIN`**（源码 `CLUSTER_REDIR_UNSTABLE`），让客户端稍后重试——因为此时无法用一次 ASK 表达两个去向。

**实践**：日常用 `redis-cli --cluster reshard` 编排上述流程；客户端用 Lettuce/Jedis 集群模式自动处理 MOVED/ASK 与拓扑刷新。大 key 会阻塞 `MIGRATE`（同步序列化传输），迁移前先治理大 key，见 [Redis 总结 §6.5](../redis/summary.md)。

---

## 5. 数据库分片策略与分片键

### 5.1 四种策略对照

**结论**：数据库分片没有环式方案的主流地位——**范围与哈希两类「可直接计算」的策略占绝对主导**，因为数据库要范围查询、要可控扩容、要按业务维度聚合。

| 策略 | 路由方式 | 均匀性 | 范围查询 | 扩容 | 热点风险 | 代表 |
| --- | --- | --- | --- | --- | --- | --- |
| 范围（range） | 按分片键区间映射，如 id 1~1000 万 → 片 1 | 取决于数据分布 | **友好**，区间裁剪 | 友好：分裂区间即可 | **高**：新数据集中写最新区间（时间/自增 id 尤甚） | HBase region、TiKV region、MySQL 按时间分表 |
| 哈希（hash） | `hash(key) % N` 或一致性哈希 | 均匀 | **不友好**：区间打散到所有片 | 取模差（第 2 节）；预分片/一致性哈希可缓解 | 低（存储层面），热 key 除外 | Cassandra（Murmur3 分区器）、ShardingSphere HASH_MOD |
| 列表/目录（list/directory） | 显式映射表：枚举值或 key→分片记录 | 完全可控 | 取决于目录组织 | 改目录即可，最灵活 | 可控（热点可单独指派） | 按地域/租户枚举分片、Redis 槽（目录式泛化） |
| 复合（composite） | 先范围后哈希（或反之）两级路由 | 兼顾 | 部分友好（范围维度可裁剪） | 两级各自处理 | 中 | 按月份范围 + 月内 user_id 哈希 |

**范围分片的热点与自救**：自增 id/时间做分片键时，写入永远打在最后一个分片。HBase/TiKV 的解法是**自动分裂 + 负载均衡**（region 大了就裂、热了就搬），把「范围」建立在可动态调整的目录上——本质是「范围 + 目录」的混合。业务侧的解法是复合策略或换分片键（5.2）。

### 5.2 分片键选择：四原则

**结论**：分片键是分片系统的「第一设计决策」，改分片键等于重新分片（第 6 节的全套流程）。四条原则按优先级：

| 原则 | 含义 | 反例 |
| --- | --- | --- |
| 高频查询维度 | 绝大多数查询能带上分片键，直接路由单片 | 订单表按 order_id 分片，但 C 端全是「查某用户的订单」→ 每次广播全片 |
| 避免热点 | 键值分布与访问分布都均匀 | 按 merchant_id 分片，头部商家占 80% 流量 |
| 事务边界内 | 同一事务涉及的行尽量同片（同分片键） | 订单与订单明细用不同分片键 → 每个下单都是跨片事务 |
| 不可变 | 分片键值一旦写入不再变化 | 用「状态」做分片键，状态流转 = 跨片搬数据 |

经典案例：电商订单表用 **user_id** 做分片键——C 端查询天然带 user_id（原则 1），用户间分布均匀（原则 2），订单与明细同 user_id 同片（原则 3），user_id 不变（原则 4）。代价是「按 order_id 查单」变成非分片键查询，用基因法解决（7.5）——**分片键选择本质是「让哪个查询维度免费」的取舍**。

### 5.3 ShardingSphere 5.x 的分片算法体系

**结论**：ShardingSphere 把分片算法做成 SPI：顶层 `ShardingAlgorithm`，标准场景实现 `StandardShardingAlgorithm`（精确路由 + 范围路由两个重载），另有复合键与 Hint 两个变体。以下接口形态已对照 5.5.0 源码核实：

```java
// org.apache.shardingsphere.sharding.spi.ShardingAlgorithm（SPI 顶层）
public interface ShardingAlgorithm extends ShardingSphereAlgorithm { ... }

// org.apache.shardingsphere.sharding.api.sharding.standard.StandardShardingAlgorithm
public interface StandardShardingAlgorithm<T extends Comparable<?>> extends ShardingAlgorithm {
    // 精确值路由：=、IN 条件，返回单个目标表/库
    String doSharding(Collection<String> availableTargetNames, PreciseShardingValue<T> shardingValue);
    // 范围值路由：BETWEEN、>、< 条件，返回目标集合（哈希算法通常只能返回全部）
    Collection<String> doSharding(Collection<String> availableTargetNames, RangeShardingValue<T> shardingValue);
}
```

| 接口 | 适用场景 | 分片值形态 |
| --- | --- | --- |
| `StandardShardingAlgorithm` | 单分片键（绝大多数场景） | `PreciseShardingValue` / `RangeShardingValue` |
| `ComplexKeysShardingAlgorithm` | 多分片键组合路由 | `ComplexKeysShardingValue`（多列值集合） |
| `HintShardingAlgorithm` | SQL 里没有分片键，由调用方强制指定 | `HintShardingValue`（HintManager 注入） |

内置算法（`features/sharding/core` 下，类名已核实）：

| 类型 | 实现类 | 行为要点 |
| --- | --- | --- |
| `HASH_MOD` | `HashModShardingAlgorithm#doSharding` | `Math.abs((long) value.hashCode()) % shardingCount`；范围查询返回全部目标 |
| `MOD` | `ModShardingAlgorithm#doSharding` | 对分片值本身（BigInteger）取模；范围查询可裁剪 |
| `VOLUME_RANGE` / `BOUNDARY_RANGE` | `VolumeBasedRangeShardingAlgorithm` / `BoundaryBasedRangeShardingAlgorithm` | 按容量/自定义边界做范围分片 |
| `AUTO_INTERVAL` / `INTERVAL` | `AutoIntervalShardingAlgorithm` / `IntervalShardingAlgorithm` | 时间区间分片 |
| `INLINE` / `COMPLEX_INLINE` / `HINT_INLINE` | `InlineShardingAlgorithm` 等 | Groovy 内联表达式 |
| `CLASS_BASED` | `ClassBasedShardingAlgorithm` | 包装用户自定义类，`strategy` + `algorithmClassName` 两个属性 |

**版本归属（高频混淆点）**：4.x 时代自定义算法实现的是独立的 `PreciseShardingAlgorithm` / `RangeShardingAlgorithm` 接口；**5.0 起两者合并为 `StandardShardingAlgorithm` 的两个 `doSharding` 重载**（已核实 5.0.0 / 5.1.2 / 5.2.1 / 5.5.0 源码树中均无独立接口，只保留 `PreciseShardingValue` / `RangeShardingValue` 值对象）。网上大量旧教程仍写旧接口名，照抄会编译失败。

自定义算法示例（配合 `CLASS_BASED` 注册；**未编译运行**）：

```java
import org.apache.shardingsphere.sharding.api.sharding.standard.PreciseShardingValue;
import org.apache.shardingsphere.sharding.api.sharding.standard.RangeShardingValue;
import org.apache.shardingsphere.sharding.api.sharding.standard.StandardShardingAlgorithm;

import java.util.Collection;
import java.util.Properties;

/** user_id 取模分表：t_order_0 .. t_order_3 */
public final class UserModShardingAlgorithm implements StandardShardingAlgorithm<Long> {

    private int shardingCount;

    @Override
    public void init(Properties props) {
        shardingCount = Integer.parseInt(props.getProperty("sharding-count", "4"));
    }

    @Override
    public String doSharding(Collection<String> availableTargetNames, PreciseShardingValue<Long> shardingValue) {
        long suffix = Math.abs(shardingValue.getValue() % shardingCount);
        String target = shardingValue.getLogicTableName() + "_" + suffix;
        return availableTargetNames.contains(target) ? target : null;
    }

    @Override
    public Collection<String> doSharding(Collection<String> availableTargetNames, RangeShardingValue<Long> shardingValue) {
        return availableTargetNames;   // 哈希分片无法裁剪范围，只能全片广播
    }
}
```

```yaml
# ShardingSphere-JDBC 5.x 配置片段
rules:
- !SHARDING
  tables:
    t_order:
      actualDataNodes: ds_${0..1}.t_order_${0..3}
      tableStrategy:
        standard:
          shardingColumn: user_id
          shardingAlgorithmName: user-mod
  shardingAlgorithms:
    user-mod:
      type: CLASS_BASED
      props:
        strategy: STANDARD
        algorithmClassName: com.example.sharding.UserModShardingAlgorithm
        sharding-count: 4
```

### 5.4 选型：什么时候用哪种

- **读多写少、范围查询为主**（日志、账单、时序）：范围分片 + 自动分裂，或时间范围 + 业务键哈希的复合策略。
- **点查为主、键分布均匀**（用户维度数据）：哈希分片 + 预分片（逻辑片数固定，物理映射可调，见 6.5）。
- **多租户、地域合规**：列表/目录分片，租户→分片显式指派，热点租户可独占分片。
- **追问：数据库为什么少用一致性哈希？** 数据库的范围查询、按业务维度聚合、定向扩容需求都指向「可计算/可编辑」的分布；环式方案的隐式映射在这些需求面前全是短板。一致性哈希的主场是**缓存与 KV 路由**（memcached、Dynamo 系），不是关系型分片。

---

## 6. 扩容与数据迁移

### 6.1 停写迁移 vs 平滑迁移

| 维度 | 停写迁移 | 平滑迁移（双写/同步） |
| --- | --- | --- |
| 流程 | 停写 → 全量搬 → 校验 → 切路由 → 恢复写 | 存量同步 + 增量追平 + 校验 + 灰度切读 + 停旧写 |
| 可用性 | 停写窗口（分钟~小时级） | 不停机 |
| 一致性保证 | 简单：静态数据随便校验 | 复杂：增量期间新旧并存，需对账与回滚预案 |
| 适用 | 内部系统、低峰期、数据量小 | 核心在线业务、7×24 系统 |

**结论**：能停写就停写——简单是最大的可靠性。不能停写才上双写方案，且必须把「校验」和「回滚」当成方案的一等公民，而不是事后补救。

### 6.2 双写方案：五步流程

```mermaid
flowchart TD
    S1["1 存量同步<br/>全量导出导入，记录 binlog 位点"] --> S2["2 增量追平<br/>基于 binlog（Canal 等）回放，或业务双写"]
    S2 --> S3["3 一致性校验<br/>全量比对 / 抽样 / checksum"]
    S3 -->|"有差异：修复后重校"| S2
    S3 -->|"校验通过且增量延迟≈0"| S4["4 灰度切读<br/>1% → 10% → 50% → 100%，双读比对"]
    S4 -->|"异常"| R["回滚：读切回旧库<br/>旧库一直在写，零数据损失"]
    S4 -->|"稳定观察"| S5["5 停旧写<br/>写入口全部切新库，旧库转只读"]
    S5 --> S6["观察窗口（天级）后下线旧库"]
```

每步的关键与坑：

| 步骤 | 关键动作 | 典型的坑 |
| --- | --- | --- |
| 存量同步 | 一致性快照导出（如 mysqldump --single-transaction），记录导出时刻的 binlog 位点 | 不记位点 → 增量不知道从哪追，出现空洞或重复 |
| 增量追平 | **优先 binlog 同步**（Canal/Debezium 订阅旧库 binlog 回放到新库），业务无侵入；业务双写是备选 | 业务双写「旧成功新失败」产生不一致：必须幂等重试 + 对账兜底，见 [幂等与去重](idempotency-and-dedup.md)；双写还要处理并发覆盖顺序 |
| 一致性校验 | 见 6.3 | 只抽样不追延迟：增量还在 lag 就切读，读到旧数据 |
| 灰度切读 | 按流量比例切，双读比对差异并告警 | 一步 100%：新库性能问题直接全量故障 |
| 停旧写 | 写入口开关切换，旧库只读保留 | 切完立刻删旧库：失去回滚能力（6.4） |

**为什么优先 binlog 而不是业务双写**：binlog 是旧库的「事实日志」，天然有序、不丢（配合位点管理），业务代码零改动；业务双写要在每个写路径埋点，漏一处就是永久不一致，且两次写无法原子——这正是分布式事务问题的变体（见 [分布式事务](distributed-transactions.md)）。

### 6.3 一致性校验：三种粒度

| 方式 | 做法 | 成本 | 适用 |
| --- | --- | --- | --- |
| 全量逐行比对 | 按主键分段拉取新旧数据逐行 diff | 最高，但结论最强 | 核心资金类数据、切换前终验 |
| checksum 聚合 | 分段计算 `CRC32/MD5(GROUP_CONCAT(...))` 或逐行哈希再聚合，只比摘要 | 中，网络传输小 | 大表常规校验（pt-table-checksum 的思路） |
| 抽样比对 | 随机抽 N 行 + 边界行（最大/最小主键、最近写入） | 最低 | 灰度期间持续巡检 |

注意两点：checksum 要注意**行序与 NULL/浮点表示**带来的伪差异；校验必须在**增量延迟收敛到接近 0** 时做，否则比的是两个不同时刻的快照。切换后仍要保留一段时间的旁路对账（异步比对 + 告警），因为「校验通过」不等于「永远一致」。

### 6.4 回滚预案

**结论**：回滚能力来自「旧库一直活着且一直在被写」。灰度切读阶段回滚 = 把读切回去，零成本；**停旧写之后回滚成本陡增**——新库已产生旧库没有的数据，必须反向同步（新→旧）才能切回。

实践清单：

- 停旧写前确认反向同步链路可用（或明确接受「停旧写后不再回滚，只向前修复」）；
- 旧库保留只读 + 完整备份至少一个观察窗口（天级）；
- 每个切换开关都要有「一键回切」的演练记录，没演练过的预案等于没有。

### 6.5 成倍扩容与迁移量账本

**翻倍分裂**：哈希取模分片从 N 片扩到 **2N** 片时，`k % 2N` 的结果只可能是 `k % N` 或 `k % N + N`——**每个旧分片恰好裂成两半，一半留原地、一半搬去对应的新分片**。迁移量 50%，且只在「成对」分片间发生，可以 N 对并行搬。这是取模分片最经济的扩容姿势（2→4→8），代价是只能翻倍、不能按需加 1 台。

| 方案 | 扩容方式 | 迁移量 | 迁移可控性 | 路由成本 |
| --- | --- | --- | --- | --- |
| 朴素取模 | N → N+1 | ~N/(N+1)，近乎全量 | 无 | O(1) |
| 取模 + 翻倍 | N → 2N | 50%，成对并行 | 中 | O(1) |
| 预分片/槽目录 | 逻辑片数固定，改映射 | 只搬被重指派的逻辑片，**任意比例** | **高**（指哪搬哪） | O(1) 查表 |
| 一致性哈希 | 加 1 节点 | 期望 1/(N+1) | 低（不可定向） | O(log N·k) |

**结论**：迁移量小 ≠ 方案好。一致性哈希迁移量最小但不可定向；槽/预分片迁移量按需可控，是工程上最常被选中的折中——**Redis 槽、Codis、数据库预分片本质是同一个思想：把「key→逻辑片」固定下来，只让「逻辑片→物理节点」可变。**

---

## 7. 分片后的难题

分片把单机问题变成分布式问题。本节每个难题给「方案 + 代价」，不展开的链接到兄弟专题。

### 7.1 跨分片 join

| 方案 | 机制 | 代价 |
| --- | --- | --- |
| 广播表 | 小字典表（配置、地区码）在**每个分片放全量副本**，join 变片内 join | 写放大（每片都要写）、副本一致性维护；只适合小且少变的表 |
| 绑定表 | 分片规则相同的表（订单/订单明细都按 user_id 分片）声明绑定关系，join 只在对应分片间做，避免笛卡尔积式路由 | 要求两表分片键与算法一致；ShardingSphere 原生支持 bindingTable 概念 |
| 应用层组装 | 先查 A 表拿 id 集合，再按分片键路由查 B 表，内存拼装 | 多次往返；注意批量 IN 查询防 N+1；join 语义（外连接、过滤）要自己实现 |

### 7.2 跨分片事务

同一事务写多个分片时，本地事务不再覆盖。方案谱系：XA/2PC（强一致、同步阻塞）、TCC（业务侵入、性能好）、Saga（长事务补偿）、本地消息表/事务消息（最终一致、最常用）。完整机制与选型见 [分布式事务](distributed-transactions.md)。**分片设计阶段的对策比事后补救便宜得多：让事务边界落在分片内（5.2 原则 3）。**

### 7.3 全局 ID

分片后各片自增 id 互相冲突，需要全局唯一 ID：号段模式、雪花算法、UUID 等，机制与坑（时钟回拨、workerId 分配）见 [分布式 ID 生成](distributed-id-generation.md)。与本文的交点是**基因法**（7.5）：全局 ID 不只要唯一，还要「自带路由信息」。

### 7.4 跨分片分页

`ORDER BY create_time LIMIT 10000, 10` 在分片后是经典难题：

| 方案 | 机制 | 代价 |
| --- | --- | --- |
| 全局归并 | 每片查 `LIMIT 0, offset+size`（**必须 offset+size**，否则漏数据），内存归并排序后截取 | 内存与网络放大 S×(offset+size)；深分页直接打爆中间件 |
| 二次查询法 | ① 每片查 `LIMIT offset/S, size`；② 取所有结果的全局最小值 min；③ 每片二次查询 `BETWEEN min AND 各自首轮最大值`，补齐 min 之前的缺口；④ 算出 min 的精确全局偏移，归并后定位目标页 | 两轮查询；数据倾斜时 offset/S 的假设偏差大，实现复杂，工程上少见 |
| 禁止深分页 / 游标 | 产品上限制翻页深度；技术上用 `WHERE create_time < 上页末尾值 LIMIT size`（search-after 式游标） | 只能连续翻页，不能跳页——**用产品约束换技术简单，多数场景的最优解** |

### 7.5 非分片键查询：基因法、异构索引、ES 宽表

订单按 user_id 分片后，「按 order_id 查单」「按商家查订单」怎么办？

**① 基因法（把分片键编进 ID）**：生成 order_id 时嵌入 user_id 的「分片基因」，让 order_id 自己能算出分片：

```text
gene      = user_id % 1024                 # 10 位基因，对应 1024 个逻辑分片
order_id  = 全局发号器基准值 * 1024 + gene   # 基因占据低 10 位
路由      = order_id % 1024                # 与 user_id % 1024 同片
```

- 收益：按 order_id 的点查**免费路由**，无需任何映射表；
- 代价：ID 位数预算被基因占用（与雪花算法结合时要重新规划位段，见 [分布式 ID 生成](distributed-id-generation.md)）；**逻辑分片数被基因宽度锁死**（10 位基因 = 最多 1024 逻辑片，物理节点可少不可多）；基因只决定路由不保证唯一，唯一性仍由发号器保证。

**② 异构索引表**：用另一个查询维度做分片键，再存一份数据（或只存映射）。两种形态：

- 轻量映射表：`order_id → user_id`，按 order_id 分片；查单先查映射再路由，两跳但存储省；
- 全量冗余表：订单数据按 merchant_id 再分一份，商家查询直接单片；存储翻倍，同步走 binlog（Canal）或双写，**最终一致**，要接受秒级延迟与对账成本。

**③ ES 宽表**：binlog 同步到 Elasticsearch，多维复杂查询（运营后台、搜索）全走 ES。代价：同步链路运维、秒级延迟、ES 与 DB 的一致性对账；**不适合替代点查主链路**。

| 方案 | 查询能力 | 一致性 | 存储成本 | 适用 |
| --- | --- | --- | --- | --- |
| 基因法 | 仅「ID 类」点查 | 强（无副本） | 零 | 订单号查单这类高频点查 |
| 异构索引表 | 另一个固定维度的点查/范围 | 最终一致 | 映射表小 / 冗余表翻倍 | 商家维度、买家卖家双维度 |
| ES 宽表 | 任意多维组合 | 最终一致 | 一份宽表 + 同步链路 | 后台检索、运营分析 |

### 7.6 其余难题速览

| 难题 | 方案 | 代价 |
| --- | --- | --- |
| 跨分片聚合（count/sum/avg） | 各片下推计算 + 中间件归并；avg 要拆成 sum/count 再合并 | 各片返回中间结果，大结果集内存压力 |
| 全局唯一约束 | 唯一键必须含分片键，或独立全局唯一索引服务 | 不含分片键的唯一性只能靠外部组件 |
| 跨分片 DDL | 逐片滚动执行 + 版本兼容窗口 | 期间新旧 schema 并存，代码要双向兼容 |
| 排序字段非分片键 | 同 7.4，归并或游标 | 深分页放大 |

---

## 8. 热点与倾斜

### 8.1 先分清两种倾斜

**结论**：**存储倾斜**（某片数据特别多）与**访问倾斜**（某 key/某片请求特别多）是两类问题，哈希类方案只解决前者。一致性哈希把数据摊匀了，但一个爆款商品 key 的百万 QPS 仍然全部打在它所在的那一个节点上——**分片救不了热 key**。

| 倾斜类型 | 成因 | 对策方向 |
| --- | --- | --- |
| 存储倾斜 | 分片键分布不均、虚拟节点不足、范围分片尾部集中 | 换分片键、加 vnode、目录式重指派（4.3、5.1） |
| 访问倾斜（热 key） | 业务天然头部效应 | key 拆分、本地缓存、限流降级（8.2~8.3） |
| 访问倾斜（热片） | 分片键选得粗（大租户、头部商家） | 热点单独指派分片（目录式优势）、二次拆分 |

### 8.2 热 key 拆分

机制：把 `hotkey` 复制成 `hotkey#0 .. hotkey#N-1`（N 个后缀散列到不同节点），读时随机选一个副本；写时全量更新所有副本，或副本只存可聚合的增量（计数器场景各副本分别 incr，读时 sum 聚合）。

代价：**副本间一致性窗口**——全量更新 N 个副本非原子，读到旧副本是常态，业务必须容忍；聚合读放大 N 倍查询。发现与治理手段（`--hotkeys`、monitor 采样、客户端埋点）见 [Redis 总结 §6.5](../redis/summary.md)，此处不重复。

### 8.3 本地缓存兜底

热 key 的终极解法往往是**不让请求到达 Redis**：JVM 内 Caffeine 缓存热 key，短 TTL（秒级）+ 容量上限，扛住绝大部分流量。代价是多实例间的不一致窗口（各自 TTL 到期时间不同）——对「爆款商品详情」这类读多写少、容忍秒级陈旧的数据完全可接受。配合限流降级保护兜底路径，见 [限流与熔断](rate-limiting-and-circuit-breaking.md)。

### 8.4 分片键选错了怎么补救

按代价从小到大：

1. **查询侧绕行**：基因法、异构索引、ES 宽表（7.5）——不动存量分布，先让查询能用；
2. **热点隔离**：目录式分片把热租户/热商家单独指派到独立分片；哈希分片可对热键加后缀做局部二次拆分；
3. **重新分片**：换分片键 = 全量重分布，走第 6 节双写迁移全套流程，当成一个项目立项，而不是一个运维动作。

---

## 9. 高频面试追问集

**Q1：一致性哈希为什么用虚拟节点？**
期望答案：物理节点直接上环时落点随机，节点少则弧长悬殊（可能 60%/30%/10%）。每个物理节点映射 k 个虚拟节点后，份额是散布全环的 k 段小弧之和，相对标准差按 1/√k 收敛（k=100 约 10%，k=160 约 8%）。经验值 100~200/物理节点；异构机器按权重配 vnode 数。加分点：动态调 vnode 数会引起旧节点间迁移，破坏单调性。

**Q2：Redis Cluster 为什么是 16384 个槽而不是 65536？**
期望答案：antirez 在 issue #2576 的三条理由——心跳包携带原始槽位图，16384 槽 2KB、65536 槽 8KB 不可接受；集群设计规模上限约 1000 主节点，16384 槽粒度足够；小集群位图置位率高、压缩无效，所以按原样传。加分点：16384=2^14，CRC16 取低 14 位；「压缩传输」是误传，原文是压缩帮不上忙。

**Q3：Redis Cluster 为什么不用一致性哈希？**
期望答案：固定槽 + 显式映射表让迁移以槽为单位任意定向（热点治理、按容量调配），归属冲突用 configEpoch 全序裁决（last failover wins），2KB 位图随 gossip 心跳传播即可收敛。一致性哈希的隐式环映射无法表达「把这些 key 搬到那台机器」，运维可控性差。本质是「自动去中心」与「可控可运维」的取舍。

**Q4：分片键怎么选？**
期望答案：四原则——覆盖高频查询维度（多数查询单片路由）、分布与访问均匀避免热点、同一事务的行尽量同片、键值不可变。订单表选 user_id 而非 order_id 的原因要能讲出：C 端查询维度、订单明细同片事务；代价（按单号查）用基因法补。改分片键等于重新分片。

**Q5：扩容怎么不停机？**
期望答案：五步——存量同步（记 binlog 位点）→ 增量追平（优先 binlog 回放而非业务双写）→ 一致性校验（checksum/抽样/全量，延迟收敛后做）→ 灰度切读（双读比对，可回滚）→ 停旧写（旧库只读保留观察窗口）。回滚能力来自旧库持续被写；停旧写后回滚需反向同步。能停写就停写，简单即可靠。

**Q6：非分片键查询怎么办？**
期望答案：三条路——基因法（分片基因编进 ID，点查免费路由，代价是 ID 位预算与逻辑片数锁死）；异构索引表（映射表或按另一维度冗余全量，binlog 同步，最终一致）；ES 宽表（多维复杂查询，秒级延迟）。按查询形态选：ID 点查用基因，固定第二维度用异构表，任意组合用 ES。

**Q7：基因法是什么？**
期望答案：生成订单 ID 时把 user_id 的分片基因嵌进低位，如 `order_id = 发号基准 * 1024 + user_id % 1024`，于是 `order_id % 1024` 与 `user_id % 1024` 同片，按单号查单无需映射表。基因只负责路由不负责唯一；基因宽度决定逻辑分片上限；与雪花结合要重新规划位段。

**Q8：MOVED 和 ASK 的区别？**
期望答案：MOVED = 槽已永久易主，客户端更新本地槽表、后续都发新节点；ASK = 槽迁移中、该 key 已搬走，客户端只这一次先去目标节点且必须先发 ASKING，不更新槽表、后续仍发源节点。加分点：多 key 命令部分迁移时返回 TRYAGAIN；IMPORTING 侧没有 ASKING 标志会回 MOVED。

**Q9：一致性哈希扩容迁移多少？取模呢？**
期望答案：一致性哈希加 1 节点期望迁移 1/(N+1)，只影响环上相邻弧段；取模 N→N+1 精确迁移 N/(N+1)（不迁移概率 1/(N+1)，中国剩余定理可推），有的资料误写成 (N-1)/N——那其实是 N→N-1 的精确值。翻倍扩容 N→2N 迁移 50% 且成对并行；预分片/槽方案迁移量任意可控。

---

## 10. 参考资料

- Karger et al., *Consistent Hashing and Random Trees: Distributed Caching Protocols for Relieving Hot Spots on the World Wide Web*, STOC 1997 —— 四性质定义见 §4.1：<https://dl.acm.org/doi/10.1145/258533.258660>（开放副本：<https://people.eecs.berkeley.edu/~sylvia/cs268-2013/papers/consistenthashing.pdf>）
- Redis Cluster 规范（槽算法、CRC16 XMODEM、hash tag、MOVED/ASK、槽表传播）：<https://redis.io/docs/latest/operate/oss_and_stack/reference/cluster-spec/>
- antirez 关于 16384 槽的官方回答，issue #2576：<https://github.com/redis/redis/issues/2576>
- ShardingSphere 官方文档 · 数据分片：<https://shardingsphere.apache.org/document/current/cn/dev-manual/sharding/>
- DeCandia et al., *Dynamo: Amazon's Highly Available Key-value Store*, SOSP 2007 —— 一致性哈希 + 虚拟节点的工业经典：<https://www.allthingsdistributed.com/files/amazon-dynamo-sosp2007.pdf>
- libketama（160 点/节点经验值的参考实现）：<https://github.com/RJ/libketama>
- 本文源码锚点（Redis 7.4，除注明外）：`cluster.h#keyHashSlot`（7.0 在 `cluster.c#keyHashSlot`）、`crc16.c#crc16`、`cluster.c#getNodeByQuery` / `#clusterRedirectClient`、`cluster_legacy.h` 心跳结构 `slots[CLUSTER_SLOTS/8]`、`cluster.h` `CLUSTER_SLOTS`
- 本文源码锚点（ShardingSphere 5.5.0）：`ShardingAlgorithm`（spi）、`StandardShardingAlgorithm#doSharding`（两个重载）、`HashModShardingAlgorithm#doSharding`、`ModShardingAlgorithm#doSharding`、`ClassBasedShardingAlgorithm`
- 兄弟专题：[共识与 Raft](consensus-and-raft.md)（Gossip）、[分布式事务](distributed-transactions.md)、[分布式 ID 生成](distributed-id-generation.md)、[幂等与去重](idempotency-and-dedup.md)、[限流与熔断](rate-limiting-and-circuit-breaking.md)；[Redis 总结 §5.3 Cluster](../redis/summary.md)、[Redis 总结 §6.5 热 key](../redis/summary.md)

---

## 附：一页速记

**分布与路由**
1. 分片三目标：负载均衡、最小迁移、路由简单——任何方案都是三者折中。
2. sharding 跨实例，partitioning 常指实例内（MySQL 分区不是分库分表），replication 不解决容量。
3. 取模 N→N+1 精确迁移 N/(N+1)；误写的 (N-1)/N 其实是 N→N-1 的精确值；缓存场景 = 扩容引发雪崩。
4. 一致性哈希：节点与 key 同空间映射，顺时针找后继，回绕 = tailMap 空取 firstKey。
5. Karger 四性质：平衡、单调（只搬向新节点）、分散、负载（后两条针对视图不一致）。
6. 虚拟节点治倾斜：相对标准差 ≈ 1/√k，经验 100~200/节点（ketama 160）；异构按权重配；调 vnode 破坏单调性。
7. 一致性哈希边界：范围查询不友好、热 key 依旧热、迁移不可定向。

**Redis 槽**
8. CRC16(XMODEM) & 0x3FFF = 16384 槽；7.4 锚点 cluster.h#keyHashSlot（7.0 在 cluster.c）。
9. 16384 理由（antirez #2576）：心跳位图 2KB vs 8KB、~1000 主节点上限、小集群位图难压缩故原样传。
10. 槽 = 显式目录：指哪搬哪、configEpoch 裁决归属；不用环是为了运维可控。
11. hash tag 只哈希第一对非空 {} 内容；tag 越粗倾斜越重。
12. MOVED 永久易主（更新槽表）；ASK 迁移中单次跳转（先 ASKING，不更新槽表）；多 key 部分迁移 TRYAGAIN。

**数据库分片与迁移**
13. 四策略：范围（查询友好、尾部热点）、哈希（均匀、范围难）、目录（可控）、复合（折中）。
14. 分片键四原则：高频查询维度、避免热点、事务边界内、不可变；改键 = 重新分片。
15. ShardingSphere 5.x：StandardShardingAlgorithm 两个 doSharding 重载（4.x 的 Precise/Range 独立接口已合并）。
16. 不停机五步：存量同步记位点 → binlog 增量追平 → 校验 → 灰度切读 → 停旧写；回滚靠旧库活着。
17. 翻倍扩容迁移 50% 成对并行；预分片/槽 = key→逻辑片固定，逻辑片→物理片可变。

**分片后难题**
18. join：广播表（小字典）、绑定表（同规则）、应用层组装；事务/ID 见兄弟专题。
19. 分页：归并要 offset+size、二次查询法两轮、最优解是游标 + 禁深分页。
20. 非分片键：基因法（ID 低位嵌基因）、异构索引表（binlog 同步）、ES 宽表（最终一致）。
21. 哈希只解决存储倾斜，不解决访问倾斜；热 key = 拆分 + 本地缓存 + 限流降级。

**一句话**
> 分片方案的高下不在「哈希多均匀」，而在「节点变化时谁搬家、搬多少、能不能指着搬」——把这三个问题答清楚，取模、环、槽、目录就都只是同一道题的不同解。

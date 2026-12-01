# 分库分表与分布式演进：分片策略、中间件与原生分布式数据库

> 一句话概括：分库分表不是「行数到了就拆」的教条，而是「单机某项资源先触顶」之后的最后一步演进——它用**跨片查询、跨片事务、扩容迁移**这三笔分布式复杂度，换取容量与写吞吐的水平扩展；本文讲清什么时候拆、按什么拆、拆完的坑怎么填、中间件内核怎么跑，以及 TiDB/OceanBase 这类原生分布式数据库为什么能「透明扩容」、代价又是什么。

预计阅读时间：大约 75 分钟

所属主题：[MySQL 常见面试题总结](summary.md)

版本基线：本文以 **MySQL 8.0（InnoDB）+ ShardingSphere 5.x** 为讨论基线，ShardingSphere 源码锚点已对照 **5.5.0 tag** 逐一核验；TiDB/OceanBase 部分**以官方架构文档为准**（TiDB v8.5 stable 文档、OceanBase V4.3.5 文档），二者不是 MySQL 源码，文中单独注明。源码锚点格式为「项目/文件#类名或函数名」，ShardingSphere 路径中 `…` 代表 `src/main/java/org/apache/shardingsphere` 前缀。

---

## 0. 阅读路线

| 读者 | 建议章节 | 关注点 |
| --- | --- | --- |
| 初级（1 年内） | 1.1~1.3、2、3.1、9 | 什么时候拆、垂直/水平是什么、分片键四原则，能答「为什么要分库分表」 |
| 中级（1~3 年） | 3 全部、4 全部、5.1~5.3、6.1~6.2 | 基因法、跨片分页/join/事务的具体方案与 SQL，双写迁移流程，中间件五阶段内核 |
| 高级（3 年+） | 4.4 MySQL XA 与 binlog、5.4、6.2~6.3 源码走读、7 全部 | 路由/改写/执行/归并的源码证据、XA 复制语义、原生分布式的共识与存储机制 |
| 选型 / 架构 | 1.3、5、6.5、7.4~7.5、8 | 复杂度成本账本、扩容方案对比、JDBC vs Proxy、NewSQL vs 中间件的判断依据 |

目录：

1. 什么时候分片：单表瓶颈判断与演进路径
2. 垂直拆分与水平拆分
3. 分片键选择与路由算法
4. 跨片问题：查询、分页、聚合、join、事务与 ID
5. 扩容与数据迁移
6. 中间件：ShardingSphere-JDBC vs Proxy vs MyCat
7. 原生分布式数据库：TiDB 与 OceanBase
8. 组合架构与选型判断
9. 高频追问集
10. 参考资料
附：一页速记

通用分片理论（一致性哈希环、虚拟节点、迁移量推导）见 [一致性哈希与数据分片](../distributed-systems/consistent-hashing-and-sharding.md)，本文不重复推导，聚焦 **MySQL 工程落地、中间件内核与原生分布式数据库**。

---

## 1. 什么时候分片：单表瓶颈判断与演进路径

### 1.1 结论：分片是演进的最后一站，不是第一选择

**结论**：判断「要不要分片」的依据是**哪项资源先触顶**（内存命中率、写吞吐、连接数、维护窗口），而不是行数本身。「单表 2000 万行」只是特定假设下三层 B+ 树容量的数量级估算，不是任何硬限制——推导与边界见 [InnoDB 存储结构 §5](innodb-storage-structure.md)，本文不复述。

**机制**：单表变大后，真正劣化的是三条链路：

| 瓶颈 | 机制 | 观测指标 | 分片前的对策 |
| --- | --- | --- | --- |
| 读：Buffer Pool 命中率 | 热数据总量超过 `innodb_buffer_pool_size`，点查从「内存命中」退化为「随机磁盘 IO」；B+ 树长高只是多一次页访问，根/中间层常驻内存时影响很小 | `Innodb_buffer_pool_reads / Innodb_buffer_pool_read_requests` 比值上升、慢查询增多 | 扩内存、优化索引减少回表、归档冷数据 |
| 写：单机写容量 | redo/binlog 的 fsync 吞吐、行锁/间隙锁争用、自增主键尾部页热点、主从复制延迟放大 | TPS 触顶、`Innodb_row_lock_waits`、复制 lag | 批量合并写、异步化、读写分离（只解决读） |
| 运维：表级操作窗口 | DDL（即使 Online DDL 也要 rebuild/copy）、备份恢复时长、`OPTIMIZE TABLE` 重建都随表体积线性变长 | DDL/备份耗时、磁盘占用 | 分区表、归档、gh-ost 类工具（见 [DDL 与 Online Schema Change](ddl-and-online-schema-change.md)） |

**边界/代价**：三条链路里，**只有「写容量」和「单机资源总量」是分片真正解决的**；命中率问题先试扩内存与归档，运维问题先试分区与工具。读多写少的系统，读写分离 + 缓存往往能把分片推迟好几年。

**实践**：上线前给每张核心表建「容量档案」：行数、平均行长、热数据占比、月增速、最大查询维度。分片决策 = 档案外推 1~3 年后哪项资源触顶 + 触顶时有没有更便宜的对策。

**追问：单表 2000 万行一定要分表吗？**
期望答案：不一定。2000 万是「16KB 页 + BIGINT 主键 + 约 1KB 行」下三层树的估算，行短可以装更多；四层树点查也只多一次页访问。真正的判断是 Buffer Pool 命中率、写吞吐与维护窗口。阿里手册「500 万行/2GB 才推荐分库分表」是考虑三年增长的工程建议，与物理估算不是一个口径。

### 1.2 演进路径：每一步都比上一步贵

```mermaid
flowchart TD
    A["SQL 与索引优化<br/>（explain、覆盖索引、分页改写）"] --> B["硬件 Scale-up<br/>（扩 Buffer Pool、换 NVMe）"]
    B --> C["读写分离<br/>（主写从读，解决读容量）"]
    C --> D["缓存<br/>（Redis 抗热点读，注意一致性）"]
    D --> E["垂直拆分<br/>（按业务分库 / 大字段拆表 / 归档）"]
    E --> F["水平拆分<br/>（分库分表 + 中间件）"]
    F --> G["原生分布式数据库<br/>（TiDB / OceanBase，另一条路线）"]
    C -.->|"读扩展的天花板：写仍在单机"| F
    D -.->|"缓存抗读不抗写"| F
```

**机制**：这条路径的本质是**按「单位复杂度的收益」排序**——索引优化零架构成本；读写分离只引入复制延迟一个问题；缓存引入一致性问题；垂直拆分引入跨库调用；水平拆分一次性引入第 4 节的全部跨片问题。每往后一步，收益递减、复杂度递增。

**边界/代价**：路径不是必须走完的台阶。写瓶颈提前到来（如日志型系统）可以跳过缓存直接分片；团队没有分布式运维能力时，原生分布式数据库可能比「MySQL + 中间件」更省事（第 7 节）。

### 1.3 过早分片的复杂度成本（面试分水岭）

能主动说出「不该分」的理由，比背方案更加分：

| 成本 | 具体表现 |
| --- | --- |
| 查询复杂度 | 非分片键查询广播全片；跨片分页内存放大；join/聚合受限（第 4 节） |
| 事务复杂度 | 本地事务变分布式事务，XA 阻塞或最终一致 + 对账（4.4） |
| 扩容复杂度 | 每次扩容都是一次数据迁移工程（第 5 节），而单机扩内存只要重启 |
| SQL 能力折损 | 中间件对子查询、部分函数、DDL 的支持有限（6.4），原生 MySQL 的很多能力「悄悄消失」 |
| 运维 ×N | N 个分片 × 主从 × 备份 × 监控 × DDL 滚动；故障定位要跨片聚合 |
| 研发心智 | 每条 SQL 都要问「带分片键了吗」；测试要覆盖路由正确性；全局 ID、唯一约束都要重新设计 |

**一句话立场**：分片是用「永久的分布式复杂度」换「容量与写吞吐」，**只有收益明确大于成本时才做**。多数中小系统，优化 + 读写分离 + 缓存 + 归档就够了。

---

## 2. 垂直拆分与水平拆分

### 2.1 垂直分库：按业务拆

**结论**：垂直分库按业务域把表分到不同数据库实例（用户库、订单库、商品库、支付库），是微服务化的数据层投影。

**机制与收益**：

- 业务隔离：各库独立演进、独立扩容、故障域隔离；
- 资源分摊：连接数、IO、CPU 分散到多台机器——**这是「分库」相对「只分表」的核心收益**；
- 与微服务边界对齐：一个服务一个库，跨服务走 RPC 而非 join。

**边界/代价**：

| 代价 | 说明 |
| --- | --- |
| 跨库 join 消失 | 原来一条 SQL 的关联变成应用层组装或冗余字段 |
| 跨库事务 | 下单扣库存横跨订单库/库存库 → 分布式事务（4.4） |
| 公共数据冗余 | 用户昵称等字段在多库冗余，一致性靠同步 |
| 全局 ID | 各库自增互相冲突，需要发号器（4.5） |

### 2.2 垂直分表：按字段拆（大字段 / 冷热分离）

**结论**：把大字段（TEXT/BLOB/JSON 详情）或低频访问字段拆到扩展表，主表只留高频小字段——**这是不动架构就能改善 B+ 树效率的手段**。

**机制**：行越短 → 每个 16KB 叶子页装的行越多 → 同样数据量树更矮、Buffer Pool 能缓存更多行、范围扫描 IO 更少；含大字段的行还会触发溢出页（行内只留 20B 指针），机制见 [InnoDB 存储结构 §4](innodb-storage-structure.md)。

```sql
-- 拆分前：商品表带着详情大字段，列表页扫描被大字段拖累
CREATE TABLE product (
  id BIGINT PRIMARY KEY, name VARCHAR(128), price DECIMAL(10,2),
  stock INT, description TEXT, images JSON
);

-- 拆分后：主表短小精悍，详情按需查
CREATE TABLE product (
  id BIGINT PRIMARY KEY, name VARCHAR(128), price DECIMAL(10,2), stock INT
);
CREATE TABLE product_detail (
  product_id BIGINT PRIMARY KEY, description TEXT, images JSON
);
```

**边界/代价**：查详情多一次主键点查（或 join）；1:1 的两表若总是一起访问，拆开反而多一次 IO——**拆的依据是访问模式，不是字段类型**。冷热分离同理：把「最近 3 个月」与「历史」分开，热表小而快，冷表可归档（8.2）。

**追问：垂直分表能替代水平分表吗？**
期望答案：不能。它改善的是「每页行数 / 缓存效率」，行数本身没变；当写吞吐或总容量触顶时仍需水平拆分。但它是水平拆分前值得先做的便宜优化。

### 2.3 水平拆分：按行拆（分库分表）

**结论**：水平拆分把同一张表的行按分片键散到多个库/表。**分库解决「单机资源」问题，分表解决「单表结构」问题**，两者收益不同：

| 形态 | 解决什么 | 不解决什么 |
| --- | --- | --- |
| 只分表（同库多表） | 单表 B+ 树规模、表级锁争用、DDL/备份窗口 | 单机 IO/CPU/连接数/写吞吐——所有表还在一台机器上 |
| 只分库（每库一表） | 单机资源、写容量、连接数 | 单库内表仍可能长到难以维护 |
| 分库 + 分表 | 两者都解决 | 引入全部跨片复杂度 |

**机制**：逻辑表 `t_order` 映射为 `ds_${0..1}.t_order_${0..3}` 共 8 张物理表；应用只写逻辑表，路由由中间件（第 6 节）或应用内分片逻辑完成。

**实践**：常见起步规格是「2 库 × 4 表」或「4 库 × 8 表」，**逻辑分片数一次定够（配合预分片/基因法，见 3.2、5.1），物理机器可以少配**——逻辑片到物理节点的映射后期可调，逻辑片数本身改不动。

---

## 3. 分片键选择与路由算法

### 3.1 分片键四原则与订单表案例

**结论**：分片键是分片系统的「第一设计决策」，**改分片键 = 重新分片**。四原则按优先级（理论展开见 [一致性哈希与数据分片 §5.2](../distributed-systems/consistent-hashing-and-sharding.md)）：

| 原则 | 含义 | 订单表视角 |
| --- | --- | --- |
| 高频查询维度 | 绝大多数查询能带上分片键，单片路由 | C 端「我的订单」按 user_id 查 → user_id 做分片键 |
| 分布均匀 | 键值与访问都均匀，避免热片 | user_id 均匀；merchant_id 头部商家占 80% 流量 → 热片 |
| 事务边界内 | 同一事务的行尽量同片 | 订单与明细都按 user_id 分片 → 下单是片内事务 |
| 不可变 | 分片键值写入后不再变化 | user_id 不变；「订单状态」会流转 → 不能做分片键 |

**user_id vs order_id 的取舍**：

| 分片键 | 免费的路由 | 变贵的查询 | 补救 |
| --- | --- | --- | --- |
| user_id | 买家查订单列表（最高频） | 按 order_id 查单、商家维度查询 | 基因法（3.2）+ 异构索引表（4.1） |
| order_id | 按单号查单 | 买家查订单列表 → 每次广播 | 异构索引表（user_id 维度再存一份） |
| merchant_id | 商家后台 | C 端查询广播 + 头部商家热片 | 一般不选 |

**一句话**：分片键选择的本质是「**让哪个查询维度免费**」——选最高频、最均匀、最不可变的那个，其余维度用冗余手段补。

### 3.2 基因法：把分片键嵌进 order_id

**结论**：订单按 user_id 分片后，「按 order_id 查单」本来要广播全片；**基因法在生成 order_id 时嵌入 user_id 的分片基因，让 order_id 自己能算出分片**，点查免费路由，零额外存储。

**机制**（以 1024 个逻辑分片为例）：

```text
gene     = user_id % 1024                  # 10 位基因
order_id = 发号器基准值 * 1024 + gene       # 基因占据低 10 位
路由     = order_id % 1024                 # 与 user_id % 1024 必然同片
```

```sql
-- 下单：user_id = 1001，gene = 1001 % 1024 = 1001
-- 发号器给出基准值 88001，order_id = 88001 * 1024 + 1001 = 90113025
INSERT INTO t_order (order_id, user_id, ...) VALUES (90113025, 1001, ...);
-- 路由：90113025 % 1024 = 1001 → 与 user_id=1001 同片

-- 查单：只带 order_id 也能单片路由
SELECT * FROM t_order WHERE order_id = 90113025;
-- 中间件用 order_id % 1024 路由，无需广播
```

与 Snowflake 结合时，把「序列号段」的低位替换为基因位（位段预算重新规划，见 [分布式 ID 生成](../distributed-systems/distributed-id-generation.md)）。

**边界/代价**：

- **逻辑分片数被基因宽度锁死**：10 位基因 = 最多 1024 个逻辑片。物理节点可以少（多个逻辑片映射到一个节点），但逻辑片数终生不能超；
- **扩容要兼容取模**：物理扩容走「翻倍」（2→4→8），`% 2^k` 的低位基因天然兼容（5.1）；
- 基因只决定路由，**唯一性仍由发号器保证**；
- 只解决「ID 类点查」，商家维度等其它查询仍需异构索引。

**追问：基因法为什么要求分片数是 2 的幂？**
期望答案：基因是 order_id 的低位，`order_id % 2^k` 恰好取出低 k 位基因；翻倍扩容时新旧路由都落在基因决定的逻辑片上，迁移只发生在逻辑片→物理节点的映射层。若分片数不是 2 的幂，取模结果与低位基因对不上，基因法失效。

### 3.3 路由算法：MySQL 工程视角

| 算法 | 路由 | 均匀性 | 范围查询 | 扩容 | 热点 | MySQL 典型场景 |
| --- | --- | --- | --- | --- | --- | --- |
| range（区间） | 键区间 → 片 | 取决于分布 | 友好，区间裁剪 | 分裂区间即可 | **高**：自增 id/时间尾部集中写 | 按时间分表归档、按 id 段分库 |
| hash / mod | `hash(key) % N` | 均匀 | 不友好，全片广播 | N→N+1 近乎全量迁移；翻倍 50% | 低（热 key 除外） | 用户维度数据主流选择 |
| 一致性哈希 | 环上顺时针找节点 | 虚拟节点调匀 | 不友好 | 期望迁移 1/(N+1)，但不可定向 | 低 | **数据库少用**（范围查询/定向扩容需求不匹配），主场是缓存与 KV，见 [专文](../distributed-systems/consistent-hashing-and-sharding.md) |
| 时间区间 | 按月/日映射 | 随业务波动 | 时间范围友好 | 新周期建新表，零迁移 | 写永远在最新表 | 日志、流水、账单 + 归档 |
| 映射表（目录） | 显式 key→片 记录 | 完全可控 | 取决于目录 | 改目录，指哪搬哪 | 可控（热点租户独占片） | 多租户、地域合规；代价是多一跳查询 + 映射表自身要高可用 |

**ShardingSphere 5.x 内置算法对照**（类名已对照 5.5.0 源码与官方 dev manual 核验；SPI 接口形态与自定义示例见 [一致性哈希与数据分片 §5.3](../distributed-systems/consistent-hashing-and-sharding.md)）：

| 类型 | 实现类（`features/sharding/core/…/sharding/algorithm/sharding/`） | 要点 |
| --- | --- | --- |
| `MOD` | `mod/ModShardingAlgorithm` | 对分片值本身取模（BigInteger），范围查询可裁剪 |
| `HASH_MOD` | `mod/HashModShardingAlgorithm` | 先 hashCode 再取模，范围查询返回全部目标 |
| `VOLUME_RANGE` / `BOUNDARY_RANGE` | `range/VolumeBasedRangeShardingAlgorithm` / `range/BoundaryBasedRangeShardingAlgorithm` | 按容量/自定义边界范围分片 |
| `AUTO_INTERVAL` / `INTERVAL` | `datetime/AutoIntervalShardingAlgorithm` / `datetime/IntervalShardingAlgorithm` | 时间区间分片（归档友好） |
| `INLINE` / `COMPLEX_INLINE` / `HINT_INLINE` | `inline/InlineShardingAlgorithm` 等 | Groovy 内联表达式 |
| `CLASS_BASED` | `classbased/ClassBasedShardingAlgorithm` | 包装自定义 `StandardShardingAlgorithm` 实现 |

### 3.4 配置与路由示例（ShardingSphere-JDBC 5.x）

```yaml
# 2 库 × 4 表：库按 user_id 哈希，表按 user_id 取模
rules:
- !SHARDING
  tables:
    t_order:
      actualDataNodes: ds_${0..1}.t_order_${0..3}
      databaseStrategy:
        standard:
          shardingColumn: user_id
          shardingAlgorithmName: db-hash-mod
      tableStrategy:
        standard:
          shardingColumn: user_id
          shardingAlgorithmName: t-order-mod
  shardingAlgorithms:
    db-hash-mod:
      type: HASH_MOD
      props:
        sharding-count: 2
    t-order-mod:
      type: MOD
      props:
        sharding-count: 4
```

路由结果（`user_id = 1001`：`1001 % 2 = 1`、`1001 % 4 = 1`）：

```sql
-- 逻辑 SQL（应用只写这一条）
SELECT * FROM t_order WHERE user_id = 1001 AND status = 'PAID';
-- 实际 SQL（单片路由，1 条）
SELECT * FROM ds_1.t_order_1 WHERE user_id = 1001 AND status = 'PAID';

-- 不带分片键 → 广播 8 条物理 SQL（2 库 × 4 表）
SELECT * FROM t_order WHERE order_id = 90113025;   -- 未用基因法时
```

**机制（源码证据）**：路由是「先库后表」两步——`ShardingSphere/features/sharding/core/…/sharding/route/engine/type/standard/ShardingStandardRoutingEngine.java#route0` 先 `routeDataSources` 再对每个命中的库 `routeTables`；**分片值为空时直接返回全部数据源/全部表**（`#routeDataSources`、`#routeTables` 中的 `isEmpty()` 分支），这就是广播路由的实现。Hint 强制路由、WHERE 条件路由、混合路由三种模式由 `#getDataNodes` 分派。

**边界/代价**：哈希分片下 `BETWEEN`/`>`/`<` 范围条件无法裁剪（`HashModShardingAlgorithm` 的范围重载返回全部目标）——**范围查询多的业务别用纯哈希**。分片键值一旦写入不可变，否则等于跨片搬数据。

**追问：为什么示例里库用 HASH_MOD、表用 MOD？**
期望答案：两者都能均匀散列，差别在取模对象（hashCode vs 值本身）与范围裁剪能力；同一分片键下库表算法可以不同，只要各自均匀。真实项目更常见的是库表都用同一算法或 INLINE 表达式，关键是**库表路由都基于同一分片键**，保证同用户数据同片。

---

## 4. 跨片问题：查询、分页、聚合、join、事务与 ID

分片把单机问题变成分布式问题。本节每个问题给「机制 + 方案 + 代价」，通用理论链接到兄弟专题，这里聚焦 **MySQL 侧与中间件侧的实现**。

### 4.1 非分片键查询：广播、基因法、异构索引、ES

**结论**：不带分片键的查询只有三条路——**广播全片（简单但贵）、让键自带路由（基因法）、再存一份按查询维度分片的数据（异构索引/ES）**。

**机制**：广播路由的源码事实见 3.4（分片值为空 → 全部数据源 × 全部表）。广播的代价是 S 倍连接与结果归并，高频接口不可接受。

| 方案 | 机制 | 一致性 | 成本 | 适用 |
| --- | --- | --- | --- | --- |
| 基因法（3.2） | order_id 低位嵌 user_id 基因 | 强（无副本） | 零存储，ID 位预算 | 按单号查单这类高频点查 |
| 轻量映射表 | `order_id → user_id` 按 order_id 分片，两跳查询 | 强/最终一致 | 小表 + 一跳 | 点查维度少 |
| 异构索引表 | 订单按 merchant_id 再分一份，binlog（Canal）同步 | **最终一致**（秒级延迟） | 存储翻倍 + 同步链路 + 对账 | 商家维度、买卖双维度 |
| ES 宽表 | binlog 同步到 Elasticsearch，多维检索全走 ES | 最终一致 | 同步链路运维 + 对账 | 运营后台、搜索；**不替代点查主链路** |

方案细节与取舍矩阵见 [一致性哈希与数据分片 §7.5](../distributed-systems/consistent-hashing-and-sharding.md)。MySQL 侧的同步基础设施是 binlog + Canal/Debezium，订阅与位点管理见 [复制与高可用](replication-and-high-availability.md)。

**追问：异构索引表为什么只能最终一致？**
期望答案：主表与索引表分属不同分片（甚至不同集群），写入无法用本地事务覆盖；binlog 同步天然异步，有秒级延迟。要接受「刚下的单商家后台稍后才可见」，并用对账兜底——这正是分布式事务问题的变体。

### 4.2 跨片分页：改写放大与游标法

**结论**：`ORDER BY create_time LIMIT 10000, 10` 分片后是经典难题——**正确性要求每片查 `LIMIT 0, offset+size` 再归并，深分页的内存/网络放大是 S×(offset+size)**。

**机制**：全局第 10001~10010 名可能全部来自同一个分片，所以每个分片都必须交出「前 10010 名」参与归并，谁也不能少。中间件在改写阶段把 `LIMIT 10000, 10` 改写为各片的 `LIMIT 0, 10010`，执行后流式归并排序取目标页（改写与归并的内核入口见 6.2；`LIMIT 0, offset+size` 是中间件通行行为口径）。

```text
8 个分片，LIMIT 10000, 10：
每片返回 10010 行 → 中间件收到 8 × 10010 = 80080 行 → 归并后取 10 行
深分页到 LIMIT 1000000, 10 → 800 万行进中间件内存，直接打爆
```

| 方案 | 机制 | 代价 |
| --- | --- | --- |
| 全局归并 | 各片 `LIMIT 0, offset+size` + 归并 | S×(offset+size) 放大，深分页不可用 |
| 二次查询法 | 各片 `LIMIT offset/S, size` → 取全局 min → 二次范围查询补齐 → 精确定位 | 两轮查询、实现复杂、倾斜时假设偏差大，工程少见（推导见 [兄弟专题 §7.4](../distributed-systems/consistent-hashing-and-sharding.md)） |
| **游标法（推荐）** | `WHERE (create_time, id) < (上页末尾值) ORDER BY create_time DESC, id DESC LIMIT size` | 只能连续翻页不能跳页——用产品约束换技术简单 |

```sql
-- 游标法：每片只返回 size 行，放大降为 S × size，与页深无关
SELECT * FROM t_order
WHERE user_id = 1001
  AND (create_time, id) < ('2026-11-01 10:00:00', 90113025)
ORDER BY create_time DESC, id DESC
LIMIT 10;
```

**边界/代价**：游标法要求排序键有唯一性兜底（`create_time` 会重复，补 `id` 做复合游标）；不带分片键的游标查询仍广播，但每片只回 size 行，代价可控。**多数 C 端「下拉加载更多」场景，游标法是唯一正确答案**。

### 4.3 跨片聚合与 join：下推 + 归并，广播表与绑定表

**结论**：聚合靠「各片下推计算 + 中间件归并」，join 靠「广播表 / 绑定表 / 应用层组装」三选一——**能让 join 落在片内，就不要让它跨片**。

**机制（聚合）**：

- `COUNT/SUM/MAX/MIN`：各片下推，归并阶段再求和/取极值；
- `AVG`：**不能各片 AVG 再平均**（权重不同），改写阶段拆成 `SUM + COUNT` 下推，归并后相除；
- `ORDER BY / GROUP BY`：归并的前提是**各片结果已有序**，中间件用流式归并（多路归并排序）而非全量加载排序；改写阶段会补齐各片缺失的排序列。

**机制（join）**：

| 方案 | 机制 | 代价 | ShardingSphere 对应 |
| --- | --- | --- | --- |
| 广播表（全局表） | 小字典表每片放全量副本，join 变片内 join | 写放大（每片都写）、只适合小且少变 | `!BROADCAST` 规则声明 |
| 绑定表（ER 分片） | 分片规则一致的表（订单/明细都按 user_id）声明绑定，join 只在对应分片间做 | 要求两表分片键与算法一致 | `bindingTables` 配置 |
| 应用层组装 | 先查 A 拿 id 集合，再按分片键批量查 B，内存拼装 | 多次往返、防 N+1、外连接语义自己实现 | 不依赖中间件 |

**绑定表的源码证据**：`ShardingSphere/features/sharding/core/…/sharding/rule/ShardingRule.java#findBindingTableRule`、`#isAllBindingTables`、`#getLogicAndActualTablesFromBindingTable` 维护绑定关系；路由时 `ShardingStandardRoutingEngine#getShardingValuesFromShardingConditions` 会接受「属于同一绑定组的其它表」的分片条件——**明细表可以借用订单表 WHERE 里的 user_id 路由**，从而避免笛卡尔积式全组合路由：

```text
t_order 与 t_order_item 都按 user_id 分 4 表（同库）：
未声明绑定：join 路由 4 × 4 = 16 个表组合/库（笛卡尔积）
声明绑定后：t_order_0 ⋈ t_order_item_0 … t_order_3 ⋈ t_order_item_3，4 个组合/库
```

**边界/代价**：跨片 join（两表分片键不同）中间件支持有限，大表跨片 join 是性能黑洞——**设计上用冗余字段、广播表或应用层组装消灭它**。聚合归并的内存压力随结果集基数增长，`GROUP BY` 高基数列（如按 order_id 分组）同样危险。

**追问：AVG 为什么不能各片求平均再平均？**
期望答案：各片行数不同，简单平均丢了权重。正确做法是各片返回 SUM 与 COUNT，归并后 `SUM总和 / COUNT总和`。这也是中间件改写阶段存在的意义之一。

### 4.4 跨片事务：XA / Seata / 消息最终一致性

**结论**：同一事务写多个分片时本地事务失效。方案谱系（2PC/TCC/Saga/消息机制的完整展开见 [分布式事务](../distributed-systems/distributed-transactions.md)）：

| 方案 | 一致性 | 代价 | 适用 |
| --- | --- | --- | --- |
| XA / 2PC | 强一致 | 同步阻塞、prepared 状态持锁、协调者单点 | 传统金融、多库单应用、低并发 |
| Seata AT | 最终一致（全局锁） | 自动 undo log、侵入低 | 常规微服务 |
| TCC | 最终一致 | Try/Confirm/Cancel 三接口，侵入高 | 资金类高并发 |
| 本地消息表 / 事务消息 | 最终一致 | 对账补偿 | **互联网主流** |

ShardingSphere 的事务类型口径：LOCAL（默认，仅片内）/ XA / BASE；JDBC 侧 XA 可集成 Atomikos、Narayana，BASE 可集成 Seata（官方 User Manual「Special API → Transaction」章节）。

**MySQL 侧的 XA 深水区（官方手册核验，这是 MySQL 专题独有的深度）**：

1. **MySQL 8.0 的 XA 事务分两段写 binlog**：`XA PREPARE` 时写入事务内容（`XA_prepare_log_event`，第一个 GTID），`XA COMMIT/ROLLBACK` 时再写一条（第二个 GTID）。出处：MySQL 8.0 Reference Manual「Restrictions on XA Transactions」、WL#6860。
2. **5.7.7 之前 XA 与复制完全不兼容**：PREPARED 状态的事务在干净关机或客户端断连时会被回滚，崩溃后未写 binlog 的 PREPARED 事务无法正确复制——**老版本「XA + 主从切换丢事务」的根源**。8.0 把 PREPARE 落 binlog 后，prepared 事务可以随复制传到从库。
3. **8.0.30 进一步修复崩溃一致性**：此前在 `XA PREPARE/COMMIT/ROLLBACK` 语句执行中途宕机，binlog 与存储引擎可能不一致；8.0.30 起 XA PREPARE 实现为两阶段操作，保证状态一致且持久后才对外可见。
4. **XA 不支持复制过滤**（`ER_XA_REPLICATION_FILTERS`）；**XA 对 STATEMENT 格式复制不安全**（并行 XA 在从库可能反序 prepare 导致死锁），必须用 ROW 格式。
5. prepared 事务持续持锁，协调者失联会留下 in-doubt 事务，用 `XA RECOVER` 排查、人工 commit/rollback——**这是 XA 方案必须配套的运维预案**。

**边界/代价**：XA 的同步阻塞与持锁时长随分片数放大；跨片 2PC 的延迟 = 最慢分片的延迟。**分片设计阶段的对策比事后补救便宜得多：让事务边界落在分片内**（3.1 原则 3），跨片部分用消息最终一致 + 对账。

**追问：为什么互联网业务少用 XA？**
期望答案：XA 是同步阻塞协议，prepare 后到 commit 前一直持锁，吞吐与延迟都差；协调者故障留下 in-doubt 事务要人工介入；MySQL 侧还有复制格式/过滤等限制。高并发场景宁可接受最终一致 + 对账，也不为强一致付出阻塞代价。

### 4.5 全局唯一 ID

**结论**：分片后各片自增 id 互相冲突，必须引入全局发号器；且 ID 不只要唯一，最好「自带路由信息」（基因法）与「趋势递增」（InnoDB 聚簇索引友好）。

号段、Snowflake、UUIDv7 的机制与坑（时钟回拨、workerId 分配、重启丢段）见 [分布式 ID 生成](../distributed-systems/distributed-id-generation.md)。ShardingSphere 内置 `keyGenerateStrategy`（SNOWFLAKE / UUID）可在 INSERT 未显式给主键时自动填充；生产上更常见的是独立发号服务 + 基因法组合（3.2）。

**边界**：Snowflake 的 workerId 在容器化环境要解决分配与复用；基因法占用 ID 低位后，发号器的位段预算要重新规划——两件事必须在设计期一起定。

### 4.6 其余跨片难题速览

| 难题 | 方案 | 代价 |
| --- | --- | --- |
| 全局唯一约束（如手机号） | 唯一键必须含分片键，或独立全局唯一索引服务/映射表 | 不含分片键的唯一性只能靠外部组件 |
| 跨片 DDL | 逐片滚动执行 + 新旧 schema 兼容窗口 | 期间代码要双向兼容；中间件 DDL 支持有限 |
| 跨片 `COUNT(*)` 全表统计 | 各片下推 + 归并，或离线统计 | 实时全表聚合昂贵，报表走异构/数仓 |
| 分布式主键与自增 | 发号器替代 `AUTO_INCREMENT` | 各片自增仅片内唯一 |

---

## 5. 扩容与数据迁移

### 5.1 扩容方式与迁移量账本

**结论**：扩容方案的核心指标是**迁移量与可控性**，不是「能不能扩」。

| 方案 | 扩容方式 | 迁移量 | 可控性 |
| --- | --- | --- | --- |
| 朴素 hash mod | N → N+1 | ~N/(N+1)，近乎全量（4→5 要搬 80%） | 无 |
| hash mod + 翻倍 | N → 2N | **50%**，每个旧片裂两半、成对并行搬 | 中（只能翻倍） |
| 预分片 / 槽目录 | 逻辑片数固定，改「逻辑片→物理节点」映射 | 只搬被重指派的逻辑片，任意比例 | **高**（指哪搬哪） |
| 一致性哈希 | 加 1 节点 | 期望 1/(N+1) | 低（不可定向） |
| range 分裂 | 区间一分为二 | 只搬半个区间 | 高，但尾部热点仍在 |

翻倍迁移量 50% 的推导（`k % 2N ∈ {k % N, k % N + N}`）见 [一致性哈希与数据分片 §6.5](../distributed-systems/consistent-hashing-and-sharding.md)。**工程结论：基因法/预分片把「key→逻辑片」固定，只让「逻辑片→物理节点」可变，是 MySQL 分片最经济的扩容姿势**——与 Redis 槽、Codis 同一思想。

**range/时间分片的扩容**是另一条路：按时间分表天然「新周期建新表」，零迁移；按 id 区间分库则做区间分裂（把 `[1000万, 2000万)` 裂成两半），只搬半个区间，但新写入永远打在最后一个区间的热点问题不解决。

### 5.2 双写迁移：五步流程

**结论**：不能停机的核心业务用「新旧双写 → 历史迁移 → 校验 → 切换 → 停旧」；**能停写就停写——简单是最大的可靠性**。

```mermaid
flowchart TD
    S1["1 新旧双写<br/>写入口同时写旧分片与新分片<br/>（新写失败：幂等重试 + 告警，不阻塞主流程）"] --> S2["2 历史迁移<br/>全量导出导入（mysqldump --single-transaction）<br/>记录 binlog 位点 / GTID"]
    S2 --> S3["3 一致性校验<br/>全量比对 / checksum / 抽样<br/>+ 增量延迟收敛到 ≈ 0"]
    S3 -->|"有差异：修复后重校"| S2
    S3 -->|"校验通过"| S4["4 灰度切换<br/>读流量 1% → 10% → 50% → 100% 切新<br/>双读比对，异常一键回切"]
    S4 -->|"稳定观察"| S5["5 停旧写<br/>写入口全切新分片，旧库转只读<br/>保留观察窗口后下线"]
    S4 -->|"异常"| R["回滚：读写切回旧库<br/>（双写期间旧库一直有全量数据）"]
```

每步的关键与坑：

| 步骤 | 关键动作 | 典型的坑 |
| --- | --- | --- |
| 新旧双写 | 以旧库为主、新库异步补写；新写失败幂等重试 + 对账 | 双写「旧成功新失败」产生不一致；并发覆盖顺序（旧值盖新值） |
| 历史迁移 | 一致性快照导出 + **记录位点/GTID**，增量从位点追 | 不记位点 → 增量空洞或重复 |
| 校验 | 分段 checksum（pt-table-checksum 思路）+ 边界行抽查 | 增量还在 lag 就校验，比的是两个时刻的快照 |
| 灰度切换 | 按流量比例切读，双读比对告警 | 一步 100%：新库性能问题直接全量故障 |
| 停旧写 | 旧库只读保留天级观察窗口 | 切完立刻删旧库：失去回滚能力 |

**更推荐的变体：binlog 同步替代业务双写**。用 Canal/Debezium 订阅旧库 binlog 回放到新分片，业务代码零改动、天然有序不丢；业务双写要在每个写路径埋点，漏一处就是永久不一致。流程骨架相同（存量 + 增量 + 校验 + 灰度 + 停旧），只是「双写」换成「同步链路」。校验粒度与回滚预案的完整展开见 [一致性哈希与数据分片 §6](../distributed-systems/consistent-hashing-and-sharding.md)。

**边界/代价**：**停旧写之后回滚成本陡增**——新库已产生旧库没有的数据，必须反向同步（新→旧）才能切回。所以「停旧写」前要么确认反向链路可用，要么明确接受「只向前修复」。

### 5.3 停机迁移 vs 平滑迁移

| 维度 | 停机迁移 | 平滑迁移 |
| --- | --- | --- |
| 流程 | 停写 → 全量搬 → 校验 → 切路由 → 恢复写 | 存量 + 增量追平 + 校验 + 灰度 + 停旧 |
| 可用性 | 停写窗口（分钟~小时） | 不停机 |
| 一致性 | 静态数据随便校验，简单 | 增量期间新旧并存，需对账与回滚预案 |
| 适用 | 内部系统、低峰期、数据量小 | 核心在线业务、7×24 |

### 5.4 中间件自带的迁移能力

ShardingSphere-Proxy 提供数据迁移能力（官方 User Manual「ShardingSphere-Proxy → Data Migration」章节），配合 DistSQL 管理迁移任务，可省去自研同步链路；**具体 DistSQL 语法与能力边界以官方 Data Migration 文档为准（本文未逐条核验）**。自研方案的优势是校验与灰度策略完全可控，核心资金类数据建议自研或至少自研校验层。

**追问：hash mod 分片为什么推荐「翻倍扩容」而不是加一台？**
期望答案：N→N+1 时几乎所有 key 的取模结果都变，迁移量 ~N/(N+1)；N→2N 时每个旧片恰好裂成两半，一半留原地一半搬走，迁移量 50% 且可 N 对并行。配合预分片/基因法，翻倍扩容只动「逻辑片→物理节点」映射，业务路由公式不变。

---

## 6. 中间件：ShardingSphere-JDBC vs Proxy vs MyCat

### 6.1 两种形态：客户端增强 vs 服务端代理

**结论**：ShardingSphere-JDBC 是**客户端 jar**（Java only、直连数据库、无额外网络 hop）；ShardingSphere-Proxy 是**独立代理进程**（语言无关、多一跳、需要自身高可用）。官方定位原文（docs/document/content/overview）：

- JDBC："a lightweight Java framework that provides additional services at Java's JDBC layer"，"the client connecting directly to the database … requires no extra deployment and dependence"，兼容 JPA/Hibernate/MyBatis/Spring JDBC Template 与任意 JDBC 连接池；
- Proxy："a transparent database proxy … encapsulates database binary protocol to support heterogeneous languages"，"Currently, MySQL and PostgreSQL protocols are provided"，可当 MySQL/PostgreSQL 直接用，对 DBA 友好。

| 维度 | ShardingSphere-JDBC | ShardingSphere-Proxy | MyCat |
| --- | --- | --- | --- |
| 形态 | jar，嵌入应用进程 | 独立进程，伪装数据库服务端 | 独立进程，服务端代理 |
| 语言 | **Java only** | 任意语言（MySQL/PostgreSQL 协议客户端） | 任意语言（MySQL 协议） |
| 网络路径 | 应用 → 数据库，**无额外 hop** | 应用 → Proxy → 数据库，多一跳 | 同 Proxy |
| 后端数据库 | 任意 JDBC 数据库（MySQL/PostgreSQL/Oracle/SQLServer…） | MySQL/PostgreSQL 协议系（含 MariaDB/openGauss） | MySQL 系 |
| 高可用 | 随应用实例天然多份，无中心单点 | Proxy 自身要多实例 + LB | 同 Proxy |
| 性能 | 无代理开销，OLTP 友好 | 多一跳 + 代理自身资源 | 同 Proxy |
| 运维 | 升级要发版应用 | 独立升级，DBA 可直连管理 | 同 Proxy |
| 现状 | Apache 顶级项目，活跃 | 同左 | 早期流行（Cobar 演进而来），社区活跃度已下降（**此句为社区常识，未对照 MyCat 官方核验**） |

**混合部署**：官方支持 JDBC + Proxy 共用同一注册中心配置——Java OLTP 走 JDBC 拿性能，异构语言/OLAP/运维走 Proxy 拿便利（overview「By combining ShardingSphere-JDBC and ShardingSphere-Proxy, and using the same registry …」）。

**追问：Proxy 的「单点」怎么解决？**
期望答案：Proxy 无状态（状态在注册中心与后端数据库），多实例 + LVS/HAProxy/K8s Service 即可水平扩展；它不是数据单点而是入口单点，与 JDBC「单点随应用消失」是架构差异不是缺陷。

### 6.2 内核五阶段：解析 → 路由 → 改写 → 执行 → 归并

**结论**：一条逻辑 SQL 在 ShardingSphere 内核里走五阶段，每阶段都有可核验的源码入口（以下类名/方法均对照 5.5.0 tag 核验）：

```mermaid
flowchart LR
    A["逻辑 SQL<br/>SELECT * FROM t_order<br/>WHERE user_id = 1001"] --> B["1 解析 Parse<br/>SQL → AST → SQLStatementContext<br/>（方言 SPI：MySQLParserFacade）"]
    B --> C["2 路由 Route<br/>ShardingStandardRoutingEngine#route<br/>分片条件 → RouteContext（RouteUnit 集合）"]
    C --> D["3 改写 Rewrite<br/>SQLRewriteEntry#rewrite<br/>逻辑表名→真实表名、分页/聚合改写"]
    D --> E["4 执行 Execute<br/>ExecutorEngine#execute<br/>按数据源分组并行执行物理 SQL"]
    E --> F["5 归并 Merge<br/>MergeEngine#merge<br/>排序/分组/聚合/分页归并 → MergedResult"]
```

| 阶段 | 源码锚点（ShardingSphere 5.5.0） | 做什么 |
| --- | --- | --- |
| 解析 | `parser/sql/spi/…/sql/parser/spi/DialectSQLParserFacade`（SPI）+ `MySQLParserFacade`（MySQL 方言实现，见官方 dev manual sql-parser） | ANTLR 解析 SQL 为 AST，访问者提取表、条件、分页、聚合等上下文 |
| 路由 | `features/sharding/core/…/sharding/route/engine/type/standard/ShardingStandardRoutingEngine.java#route`、`#route0` | 先库后表两步路由；无分片值 → 广播；Hint/条件/混合三模式 |
| 改写 | `infra/rewrite/…/infra/rewrite/SQLRewriteEntry.java#rewrite` | 按路由结果选 `RouteSQLRewriteEngine`（有路由单元）或 `GenericSQLRewriteEngine`（无）；各规则通过 `SQLRewriteContextDecorator` SPI 注入改写逻辑，最后 `generateSQLTokens` 生成改写 token |
| 执行 | `infra/executor/…/infra/executor/kernel/ExecutorEngine.java#execute`、`#parallelExecute` | 物理 SQL 按数据源分组（ExecutionGroup），**第一组在调用线程同步执行，其余组提交线程池异步执行**，最后统一收结果 |
| 归并 | `infra/merge/…/infra/merge/MergeEngine.java#merge` | 取第一个命中的 `ResultMergerEngine` 做归并，再链式叠加各规则的 `ResultDecoratorEngine`；都不命中则 `TransparentMergedResult` 透传 |

**两个值得记住的实现细节（源码事实）**：

1. **执行不是「全部扔线程池」**：`ExecutorEngine#parallelExecute` 让第一个执行组占用当前线程同步跑，其余异步——省一个线程切换，也保证调用线程不空等。
2. **归并是「一个 merger + 多个 decorator」**：`MergeEngine#merge` 只取第一个 `ResultMergerEngine`（分片归并），分页/加密等后续处理以装饰器链叠加——这解释了为什么分片、读写分离、加密规则可以组合生效。

### 6.3 执行模型：连接放大与两种取舍

**机制**：一条逻辑 SQL 路由出 S 条物理 SQL，就要 S 个数据库连接（同一数据源上的多条物理 SQL 可以复用连接，取决于配置）。`max-connections-size-per-query`（官方配置项）限制单条逻辑 SQL 在每个数据源上占用的最大连接数，由此产生两种取舍：

| 模式 | 连接占用 | 结果处理 | 代价 |
| --- | --- | --- | --- |
| 连接充裕（内存受限取舍） | 每条物理 SQL 一个连接 | 流式逐行归并，内存省 | 连接数放大 S 倍，连接池压力大 |
| 连接受限（内存换连接） | 每数据源少量连接，物理 SQL 串行 | 结果集全量载入内存再归并 | 大结果集内存压力 |

**边界/代价**：广播查询（S = 全部分片）是连接池杀手——**连接池大小要按「逻辑并发 × 单查询最大物理 SQL 数」评估**，而不是按逻辑并发。这也是「非分片键查询必须治理」的另一个理由。

### 6.4 SQL 支持边界

**结论**：中间件不是完整数据库，**SQL 能力是 MySQL 的子集**。官方为 JDBC 维护了专门的「Unsupported Items」清单（User Manual → ShardingSphere-JDBC → Unsupported Items），子查询、部分函数与表达式、跨片语义的支持随版本变化。

**实践**：上线前用**真实 SQL 集**（含 ORM 生成的 SQL）对中间件做回归，而不是只测手写 demo；MyBatis 动态 SQL、JPA 生成的别名/子查询是重灾区。遇到不支持的语法，优先改写 SQL 而不是换中间件。

### 6.5 选型判断

| 场景 | 选择 |
| --- | --- |
| Java 技术栈、OLTP 为主、追求低延迟 | ShardingSphere-JDBC |
| 多语言（Go/Python/PHP）、DBA 要直连管理 | ShardingSphere-Proxy |
| Java OLTP + 异构报表/运维并存 | 混合部署（同一注册中心） |
| 遗留 MyCat 系统 | 维持或迁移到 ShardingSphere；新项目不建议再选 MyCat |

---

## 7. 原生分布式数据库：TiDB 与 OceanBase

> 本节架构与版本归属均对照官方文档核实：TiDB 以 docs.pingcap.com v8.5 stable 为准，OceanBase 以官方文档中心 V4.3.5 为准。**二者不是 MySQL 源码**，锚点为官方架构文档而非代码文件。

### 7.1 TiDB：计算存储分离 + Raft + RocksDB

**结论**：TiDB 把「SQL 计算」与「数据存储」拆成独立组件，数据按 Range 切成 Region 用 Raft 多副本存储——**扩容 = 加节点 + 自动调度，业务无感**，这是它与「MySQL + 中间件」静态分片的本质区别。

| 组件 | 职责（官方 tidb-architecture 口径） |
| --- | --- |
| TiDB server | **无状态 SQL 层**：MySQL 协议接入、解析优化、生成分布式执行计划；不存数据，水平扩展，前面挂 LB（TiProxy/HAProxy/LVS 等） |
| PD（Placement Driver） | 集群「大脑」：元数据、数据分布调度、**为分布式事务分配事务 ID（TSO 授时）**；建议奇数节点 ≥3 |
| TiKV | 分布式事务 KV 存储：数据按 Key 区间切成 **Region**（`[StartKey, EndKey)` 左闭右开），默认 **3 副本** Raft 组，底层 **RocksDB** |
| TiFlash | 列存扩展，HTAP 分析引擎（7.2） |

**机制（官方 tidb-storage 文档核验）**：

- **Range 分片 + 自动分裂/调度**：TiKV 选 Range 而非 Hash 分布数据；PD 负责把 Region 尽量摊匀到各节点，并记录「Key 在哪个 Region、Region 在哪个节点」。Region 默认大小上限 **256 MiB**（v8.5 文档口径，可配置；不同版本默认值有差异，以部署版本文档为准）。Region 过大自动分裂、过热/不均自动迁移——**对照第 5 节：中间件分片要业务自己做迁移工程，TiKV 把这件事内建了**。
- **Raft 多数派**：每次数据变更记为 Raft log，复制到多数派即算写入成功；Leader 处理读写，Follower 复制；少数节点故障自动补副本、自动切主，应用无感。
- **RocksDB 单机引擎**：TiKV 不直接写盘，每个节点用 RocksDB 做持久化 KV；MVCC 通过给 Key 追加版本号（`Key_Version`）实现。
- **分布式事务**：采用 Google Percolator 模型（官方原文「Transaction of TiKV adopts the model used by BigTable: Percolator」），TiKV 层默认 Snapshot Isolation；**隔离级别语义与 MySQL InnoDB 的 RR（间隙锁）不同**，迁移前对照官方 transaction-overview 文档评估。

**MySQL 兼容的边界**：官方宣称「Fully compatible with the MySQL protocol, common features and syntax … in many cases you do not need to change a single line of code」——注意限定词「many cases」。自增列语义、部分 DDL/函数、外键等存在差异（官方有 MySQL 兼容性差异清单），**「协议兼容」不等于「行为全同」，迁移必须做兼容性评估与回归**。

**追问：TiDB 为什么能透明扩容，MySQL 分片不能？**
期望答案：TiDB 的分片单元 Region 是「Range + 目录」的混合——PD 持有 Key→Region→节点 的元数据，分裂/迁移由调度器自动完成，路由对应用透明；MySQL 中间件的路由公式（hash mod）写死在配置里，改公式就要业务侧做双写迁移。本质是「动态目录」与「静态公式」的区别。

### 7.2 TiFlash：Raft Learner 撑起的 HTAP

**结论**：TiFlash 是 TiKV 的**列存副本**，以 **Raft Learner** 角色异步复制数据——**不阻塞 TiKV 写入、不参与多数派投票**，分析负载与事务负载物理隔离（官方 tiflash-overview 核验）。

**机制**：

- 数据不能直接写 TiFlash，必须先写 TiKV 再复制（"it connects to the TiDB cluster as a Learner role"）；
- Learner 异步追日志，TiFlash 宕机或网络延迟**不影响 TiKV 正常写入**；只要 TiKV 数据不丢，TiFlash 副本随时可重建；
- **读一致性不靠「等复制完」**：每次读向 Region Leader 校验 Raft index 复制进度，配合 MVCC 达到 Snapshot Isolation——异步复制 + 读时校验，兼得低延迟与强一致读；
- 副本按表创建（默认不复制任何表），TiFlash Region 随 TiKV Leader 同步分裂/合并；
- 优化器按查询自动选行存（TiKV）/列存（TiFlash）或混用，支持 MPP 并行分析。

**边界/代价**：TiFlash 是额外节点与存储成本；列存副本有复制延迟窗口（读时校验保证一致性，但分析吞吐受复制进度影响）；官方建议 TiFlash 与 TiKV 分节点部署做负载隔离。

### 7.3 OceanBase：shared-nothing + Paxos + LSM-Tree

**结论**：OceanBase 是**完全对等的 shared-nothing 架构**——每个节点（observer 单进程）都有自己的 SQL 引擎、事务引擎、存储引擎，没有「计算节点/存储节点」的角色分离；副本间用 **Paxos** 保证一致，存储用 **LSM-Tree**（官方 V4.3.5 整体架构文档核验）。

**机制**：

- **集群组织**：Region（地域）→ Zone（可用区，可对应机房）→ OBServer 节点；同一租户的数据在一个 Zone 内只有一个副本，跨 Zone 多副本，副本间 Paxos 同步。总控服务 RootService 负责资源调度、数据分布与 Schema 管理（官方企业版「整体架构」文档口径）。
- **V4.x 存储与复制单元**：表/分区对应 **Tablet**（分片）；复制层以**日志流（LS, Log Stream）**为单位——多个 Tablet 共享一个日志流，Redo 日志持久化在日志流中，日志流多副本跨 Zone 分布，用**改进的 Paxos** 多数派确认；Leader 有租约（Lease），**DML 与强一致读只在 Leader 上进行**。
- **接入层 ODP（OBProxy）**：独立进程、兼容 MySQL 协议，自动发现租户与数据分布，**把每条 SQL 尽量直接转发到数据所在节点**——减少跨节点转发，这是它相对通用代理的关键优化。
- **SQL 层三种计划**：本地（只访问本机数据）/ 远程（访问一台他机）/ 分布式（多机子计划并行）；配合 Plan Cache 与并行执行。
- **LSM-Tree 存储**：DML 先写内存 MemTable → 转储 L0 Mini SSTable → 合并 L1 Minor SSTable → **每日低峰期 Major Compaction** 合成基线 Major SSTable；SSTable 由 2MB 定长宏块组成，宏块内微块按列编码压缩。读 = 基线 + 增量合并，行缓存/块缓存加速单行查询。
- **多租户**：每个租户相当于独立数据库实例，可选 **MySQL 或 Oracle 兼容模式**，CPU/内存/IO 按资源单元（UNIT）隔离；sys 系统租户存集群元数据。
- **HTAP**：官方口径是「一套分布式计算引擎同时跑 OLTP 与 OLAP」，与 TiDB「行存 + 列存双引擎」路线不同。

**边界/代价**：每日 Major Compaction 需要低峰窗口与 IO 预算；多租户/Zone/ Locality 概念体系学习成本高；官方宣称城市级容灾 RPO=0、RTO<30 秒（企业版概述页口径，实际取决于部署形态）。学术侧参考：VLDB 2022 论文《OceanBase: A 707 Million tpmC Distributed Relational Database System》。

### 7.4 三条路线对比

| 维度 | MySQL + ShardingSphere | TiDB | OceanBase |
| --- | --- | --- | --- |
| 分片方式 | 静态公式/配置，业务定义分片键 | Range Region，自动分裂迁移 | 分区/Tablet + 日志流，自动均衡 |
| 扩容 | 业务侧迁移工程（第 5 节） | 加节点，PD 自动调度，透明 | 加节点，在线平滑扩缩容，透明 |
| 分布式事务 | XA/Seata/消息，业务选型 | 内建 Percolator 模型 | 内建，Paxos 日志 + 分布式事务引擎 |
| 高可用 | 主从 + 哨兵/MHA/Orchestrator（见 [复制与高可用](replication-and-high-availability.md)） | Raft 多数派自动切主 | Paxos 多数派自动切主 |
| SQL 能力 | 完整 MySQL - 中间件限制 | MySQL 协议兼容，行为有差异 | MySQL/Oracle 双兼容模式 |
| HTAP | 无（外挂 ES/数仓） | TiFlash 列存 + MPP | 一套引擎混合负载（官方口径） |
| 运维复杂度 | N 套 MySQL + 中间件，团队熟悉 | 新组件栈（PD/TiKV/TiFlash），需新技能 | 新体系（Zone/租户/合并），需新技能 |
| 生态成熟度 | **最成熟**，工具链/人才/案例最多 | 成熟度次之，互联网案例多 | 金融级案例多，国产生态 |
| 成本 | 复用现有 MySQL 资产，渐进投入 | 起步节点数多（PD×3 + TiKV×3），小数据量不划算 | 类似，小集群有轻量化形态 |

### 7.5 什么时候选哪个

- **选 MySQL + 中间件**：已有 MySQL 资产与团队技能；数据量可预估、分片键清晰；想渐进演进、控制成本；OLTP 为主、分析外挂数仓。
- **选 TiDB**：分片键难选/查询维度多变（不想被分片键绑架）；要透明扩容与内建分布式事务；有实时分析需求（TiFlash）；接受新运维栈。
- **选 OceanBase**：金融级强一致与多租户资源隔离诉求；Oracle 迁移/国产化场景；超大规模集群与城市级容灾。
- **都不选**：数据量与增速根本到不了单机天花板——回到第 1 节，先优化。

**追问：TiDB 能完全替代 MySQL 分片吗？**
期望答案：不能无条件替代。协议兼容但行为有差异（自增、隔离级别语义、部分 DDL），迁移要评估回归；小数据量下 TiDB 的起步节点成本高于单机 MySQL；已有 MySQL 分片体系运转良好时，迁移收益未必覆盖成本。选型看「分片键是否清晰、增速是否可预估、团队能否运维新栈」，不是看谁更先进。

---

## 8. 组合架构与选型判断

### 8.1 分片 + 读写分离 + 缓存 + 归档

**结论**：生产架构几乎从不是「只分片」，而是**分层组合**——每一层解决一类问题，层与层之间的一致性边界要显式设计。

```mermaid
flowchart TD
    APP["应用"] --> CACHE["Redis 缓存<br/>抗热点读（一致性见专文）"]
    CACHE -->|"未命中"| MW["ShardingSphere<br/>分片 + 读写分离规则"]
    MW -->|"写 / 强一致读"| M1["分片 1 主"]
    MW -->|"写 / 强一致读"| M2["分片 2 主"]
    MW -->|"普通读"| S1["分片 1 从"]
    MW -->|"普通读"| S2["分片 2 从"]
    M1 -->|"binlog"| REPL["主从复制"]
    REPL --> S1
    M1 -->|"Canal 订阅"| ES["ES 宽表 / 异构索引<br/>多维查询"]
    M1 -->|"按时间归档"| ARC["归档库 / 对象存储<br/>冷数据"]
```

| 层 | 解决什么 | 一致性边界 | 深入阅读 |
| --- | --- | --- | --- |
| 缓存 | 热点读、抗穿透 | 缓存与 DB 最终一致，Cache Aside + 延迟双删等 | [缓存模式与一致性](../redis/cache-patterns-and-consistency.md) |
| 读写分离 | 读容量 | 主从延迟 → 写后读走主库（强制路由） | [复制与高可用](replication-and-high-availability.md) |
| 分片 | 写容量、总容量 | 跨片事务/查询（第 4 节） | 本文 |
| 异构索引/ES | 非分片键多维查询 | binlog 同步秒级延迟 + 对账 | 4.1 |
| 归档 | 热数据瘦身 | 归档数据不参与在线事务 | 8.2 |

**边界/代价**：每加一层就多一个一致性边界与故障域。**「写后读」必须显式处理**（读写分离延迟 + 缓存延迟叠加），典型做法是写后短时间内强制读主 + 更新缓存。

### 8.2 冷热分离与归档

**机制**：按时间把数据分层——热表（近 3 个月）留在在线分片，温数据进归档库（同构 MySQL 或廉价存储），冷数据进对象存储/数仓。在线查询路由按时间条件裁剪：近期查询只打热表，历史查询显式走归档入口。

**实践**：时间分表（`INTERVAL` 算法）天然适配归档——整表 detach + 搬运，比逐行 DELETE 便宜几个数量级（逐行删还会留下碎片与 undo 压力）。归档后在线表变小，Buffer Pool 命中率回升——**归档是「不分片也能续命」的关键手段**（1.1）。

### 8.3 NewSQL vs 中间件：选型决策

```mermaid
flowchart TD
    Q1{"单机优化/读写分离/缓存/归档<br/>还能撑 1~3 年吗？"} -->|"能"| STAY["继续单机演进，不分片"]
    Q1 -->|"不能"| Q2{"分片键清晰、查询维度稳定、<br/>团队熟悉 MySQL？"}
    Q2 -->|"是"| Q3{"已有 MySQL 资产与运维体系？"}
    Q3 -->|"是"| MID["MySQL + ShardingSphere<br/>（渐进、可控、生态成熟）"]
    Q3 -->|"否，新项目"| Q4{"要透明扩容 / 内建分布式事务 /<br/>实时分析？"}
    Q2 -->|"否：维度多变、键难选"| Q4
    Q4 -->|"是"| NEWSQL["TiDB / OceanBase<br/>（接受新运维栈与起步成本）"]
    Q4 -->|"否"| MID
```

**一句话判断**：**分片键清晰 + MySQL 资产重 → 中间件；分片键难选 + 要透明弹性 + 新项目 → NewSQL**。两者不是替代关系而是权衡关系——中间件把复杂度交给业务（分片键、迁移、跨片治理），NewSQL 把复杂度内建到数据库（共识、调度、分布式事务），代价是运维新栈与起步成本。

---

## 9. 高频追问集

**Q1：什么时候该分库分表？**
期望答案：先给判断框架——看哪项资源触顶（Buffer Pool 命中率、写吞吐、连接数、DDL/备份窗口），不是看行数；2000 万是三层 B+ 树的估算不是硬限制。再给演进路径：优化 → 读写分离 → 缓存 → 垂直拆分 → 水平拆分，分片是最后一步。最后主动说过早分片的复杂度成本。

**Q2：分片键怎么选？**
期望答案：四原则——高频查询维度、分布均匀、事务边界内、不可变。订单表选 user_id（C 端查询免费、同用户订单明细同片），代价是按单号查单变贵，用基因法补；商家维度用异构索引表。本质是「让哪个查询维度免费」的取舍。

**Q3：基因法是什么？有什么限制？**
期望答案：生成 order_id 时把 user_id 的分片基因（如 % 1024）嵌入低位，order_id 取模即得与 user_id 相同的分片，点查免广播、零存储。限制：逻辑分片数被基因位宽锁死、扩容走翻倍兼容取模、唯一性仍靠发号器、只解决 ID 类点查。

**Q4：跨片分页怎么办？**
期望答案：正确性要求各片查 LIMIT 0, offset+size 再归并（全局目标页可能全来自一片），放大 S×(offset+size)，深分页打爆内存。工程解：游标法（WHERE 排序键 < 上页末尾 LIMIT size），放大降为 S×size 与页深无关，代价是不能跳页；二次查询法理论可行但复杂少见。

**Q5：跨片 join / 聚合怎么办？**
期望答案：join 三选一——广播表（小字典表每片全量）、绑定表（同分片键表声明绑定，避免笛卡尔积路由，ShardingRule#findBindingTableRule）、应用层组装。聚合下推 + 归并，AVG 必须拆 SUM/COUNT 再合并，ORDER BY/GROUP BY 靠各片有序 + 流式归并。

**Q6：跨片事务怎么办？**
期望答案：先说设计对策——让事务边界落在分片内。跨片方案：XA（强一致、同步阻塞、MySQL 8.0 才把 XA PREPARE 落 binlog 解决复制问题）、Seata AT/TCC、消息最终一致 + 对账（互联网主流）。能说出 MySQL XA 的复制限制（ROW 格式、不支持复制过滤、in-doubt 事务 XA RECOVER）是加分项。

**Q7：hash mod 分片怎么扩容？**
期望答案：N→N+1 迁移 ~N/(N+1) 近乎全量；翻倍 N→2N 每片裂两半、迁移 50% 可并行；最优是预分片/基因法固定「key→逻辑片」，只改「逻辑片→物理节点」映射。不停机迁移五步：双写（或 binlog 同步）→ 历史迁移 → 校验 → 灰度切换 → 停旧，回滚能力来自旧库一直在写。

**Q8：ShardingSphere-JDBC 和 Proxy 怎么选？**
期望答案：JDBC 是客户端 jar，Java only、直连无额外 hop、随应用多活，适合 Java OLTP；Proxy 是独立代理，MySQL/PostgreSQL 协议、语言无关、多一跳、自身要多实例 + LB，适合异构语言与 DBA 运维。可混合部署共用注册中心。内核都是解析→路由→改写→执行→归并五阶段。

**Q9：中间件内核五阶段分别做什么？**
期望答案：解析（方言 SPI 出 SQLStatementContext）、路由（ShardingStandardRoutingEngine 先库后表，无分片值广播）、改写（SQLRewriteEntry 换真实表名 + 分页/聚合改写）、执行（ExecutorEngine 按数据源分组，第一组同步其余异步）、归并（MergeEngine 一个 merger + 装饰器链）。能报出类名与「第一组同步执行」这类细节证明读过源码。

**Q10：TiDB 和 MySQL 分片怎么选？**
期望答案：TiDB 计算存储分离，Region Range 分片 + Raft 多副本 + PD 调度，扩容透明、事务内建、TiFlash HTAP；代价是新运维栈、起步节点成本、MySQL 行为差异。MySQL 分片生态最熟、成本渐进，但分片键绑架查询、扩容要迁移工程。分片键清晰 + 资产重选中间件，键难选 + 要弹性选 NewSQL。

**Q11：TiFlash 为什么不影响在线写入？**
期望答案：它以 Raft Learner 角色异步复制 TiKV 数据，不参与多数派投票，宕机/延迟不阻塞 TiKV 写；读时向 Leader 校验 Raft index 进度 + MVCC 保证一致性读。这是「异步复制 + 读时校验」换负载隔离的设计。

**Q12：OceanBase 和 TiDB 架构上最大的区别？**
期望答案：TiDB 计算存储分离（TiDB 无状态 SQL 层 + TiKV 存储 + PD 调度），OceanBase 完全对等 shared-nothing（每个 observer 都有 SQL/事务/存储引擎）；复制分别用 Raft 与改进 Paxos（V4.x 以日志流为单位）；存储分别是 RocksDB（LSM）与自研 LSM-Tree（每日 Major Compaction）；HTAP 分别是列存双引擎与一套引擎混合负载。

---

## 10. 参考资料

**官方文档（架构与版本归属核验出处）**

- ShardingSphere Overview（JDBC/Proxy 定位、混合部署、Database Plus）：<https://shardingsphere.apache.org/document/current/en/overview/>
- ShardingSphere-JDBC User Manual（含 Unsupported Items、Special API → Transaction: Atomikos/Narayana/Seata）：<https://shardingsphere.apache.org/document/current/en/user-manual/shardingsphere-jdbc/>
- ShardingSphere-Proxy Data Migration：<https://shardingsphere.apache.org/document/current/en/user-manual/shardingsphere-proxy/>
- ShardingSphere Dev Manual（sharding 算法类名、sql-parser 方言 SPI）：<https://shardingsphere.apache.org/document/current/en/dev-manual/>
- MySQL 8.0 XA 限制（两段 binlog、8.0.30 修复、复制过滤/格式限制）：<https://dev.mysql.com/doc/refman/8.0/en/xa-restrictions.html>；WL#6860：<https://dev.mysql.com/worklog/task/?id=6860>
- TiDB 架构：<https://docs.pingcap.com/tidb/stable/tidb-architecture/>；存储（Raft/RocksDB/Region/Percolator）：<https://docs.pingcap.com/tidb/stable/tidb-storage/>；TiFlash（Learner）：<https://docs.pingcap.com/tidb/stable/tiflash-overview/>
- OceanBase 整体架构（V4.3.5：ODP/日志流 Paxos/Tablet/多租户/三种计划）：<https://www.oceanbase.com/docs/common-oceanbase-database-cn-1000000002012987>；企业版整体架构（RootService/Zone）：<https://www.oceanbase.com/docs/enterprise-oceanbase-database-cn-10000000000367344>
- OceanBase VLDB 2022 论文（LSM-Tree、707M tpmC）：<https://upenn.ferric.systems/dbscholar/vldb_papers/2022/p3385-xu.pdf>

**源码锚点（apache/shardingsphere tag 5.5.0，`…` = `src/main/java/org/apache/shardingsphere`，已逐一核验）**

- `features/sharding/core/…/sharding/rule/ShardingRule.java#getShardingTable / #findBindingTableRule / #isAllBindingTables`（5.x 表规则类为 `ShardingTable`，旧资料的 `TableRule` 是旧版口径）
- `features/sharding/core/…/sharding/route/engine/type/standard/ShardingStandardRoutingEngine.java#route / #route0 / #routeDataSources / #routeTables`（先库后表、空值广播、绑定表条件传播）
- `features/sharding/core/…/sharding/algorithm/sharding/mod/HashModShardingAlgorithm`、`mod/ModShardingAlgorithm`、`datetime/IntervalShardingAlgorithm` 等（内置算法）
- `infra/rewrite/…/infra/rewrite/SQLRewriteEntry.java#rewrite`（Generic/RouteSQLRewriteEngine 分派、SQLRewriteContextDecorator SPI）
- `infra/executor/…/infra/executor/kernel/ExecutorEngine.java#execute / #parallelExecute`（第一组同步、其余异步）
- `infra/merge/…/infra/merge/MergeEngine.java#merge`（首个 ResultMergerEngine + 装饰器链 + TransparentMergedResult 兜底）
- `parser/sql/spi/…/sql/parser/spi/DialectSQLParserFacade`（解析方言 SPI，MySQL 实现 `MySQLParserFacade`，见 dev manual）

**核验说明（未验证项明示）**

- MyCat 仅述定位与社区现状，未对照其官方文档核验细节；
- 分页改写 `LIMIT 0, offset+size`、AVG 拆 SUM/COUNT 为中间件通行行为口径，改写入口类已核验，具体 token 生成类未逐一核验；
- TiKV Region 默认大小取 v8.5 文档「256 MiB 上限、可配置」口径，历史版本默认值不同，未逐版本核验；
- ShardingSphere-Proxy 数据迁移的 DistSQL 语法未逐条核验，以官方 Data Migration 文档为准；
- TiDB 与 MySQL 的行为差异（自增、隔离级别语义等）以官方兼容性/事务文档为评估依据，本文不逐条展开。

**库内交叉阅读**

- [InnoDB 存储结构](innodb-storage-structure.md)（2000 万估算、溢出页）
- [复制与高可用](replication-and-high-availability.md)（读写分离、binlog 订阅基础）
- [一致性哈希与数据分片](../distributed-systems/consistent-hashing-and-sharding.md)（通用分片理论、迁移量推导）
- [分布式事务](../distributed-systems/distributed-transactions.md)、[分布式 ID 生成](../distributed-systems/distributed-id-generation.md)
- [缓存模式与一致性](../redis/cache-patterns-and-consistency.md)

---

## 附：一页速记

1. **何时分片**：看资源触顶（命中率/写吞吐/连接数/维护窗口），不看行数；2000 万是三层树估算非硬限制；分片是演进最后一站。
2. **演进路径**：优化 → scale-up → 读写分离 → 缓存 → 垂直拆分 → 水平拆分；每步复杂度递增，能不分就不分。
3. **垂直 vs 水平**：垂直分库按业务（隔离/资源分摊），垂直分表按字段（短行 = 高缓存效率）；水平分库解单机资源，分表解单表结构。
4. **分片键四原则**：高频查询维度、均匀、事务边界内、不可变；订单选 user_id，本质是「让哪个维度免费」。
5. **基因法**：order_id 低位嵌 user_id % 2^k，点查免广播；逻辑片数被位宽锁死，扩容走翻倍。
6. **算法**：range 易扩容但尾部热点；hash 均匀但扩容迁移；时间分表归档友好；映射表可控但多一跳；数据库少用一致性哈希。
7. **广播路由源码**：ShardingStandardRoutingEngine 分片值为空 → 全部库 × 全部表。
8. **跨片分页**：各片 LIMIT 0, offset+size 归并，放大 S×(offset+size)；游标法降为 S×size，不能跳页。
9. **聚合 join**：AVG 拆 SUM/COUNT；广播表/绑定表/应用层组装；绑定表避免笛卡尔积路由（ShardingRule#findBindingTableRule）。
10. **跨片事务**：设计先让事务落片内；XA 强一致但阻塞，MySQL 8.0 才把 XA PREPARE 落 binlog（两段、两个 GTID），8.0.30 修崩溃一致性；互联网主流消息最终一致 + 对账。
11. **扩容账本**：N→N+1 搬 ~N/(N+1)；翻倍搬 50%；预分片/槽映射指哪搬哪。双写五步：双写 → 历史迁移 → 校验 → 灰度切换 → 停旧；binlog 同步优于业务双写；停旧写后回滚要反向同步。
12. **中间件形态**：JDBC = jar、Java only、无额外 hop；Proxy = 独立进程、MySQL/PG 协议、语言无关、多一跳；可混合部署共用注册中心。
13. **内核五阶段**：解析 → 路由（ShardingStandardRoutingEngine）→ 改写（SQLRewriteEntry）→ 执行（ExecutorEngine，第一组同步其余异步）→ 归并（MergeEngine，merger + 装饰器链）。
14. **TiDB**：计算存储分离；TiKV = Range Region + Raft 多数派 + RocksDB + Percolator；PD 调度 + TSO；扩容透明；TiFlash = Raft Learner 列存，异步复制不阻塞写、读时校验一致性。
15. **OceanBase**：对等 shared-nothing，observer 全引擎；V4.x Tablet + 日志流改进 Paxos；ODP 就近路由；LSM-Tree 每日 Major Compaction；多租户 MySQL/Oracle 双模式。
16. **选型一句话**：分片键清晰 + MySQL 资产重 → 中间件；键难选 + 要透明弹性 + 新项目 → NewSQL；到不了天花板 → 都不选。

**一句话**
> 分库分表的所有面试题，最终都指向同一个判断：**你知不知道自己正在用「跨片复杂度 + 迁移工程」换「容量与写吞吐」，并且说得清这笔交换在什么条件下不划算、有没有更便宜的替代。**

# 场景设计实战：排行榜、限流、延时队列、秒杀、签到与附近的人

> 一句话概括：这九个场景是 Redis 面试与实战的最高频考点，它们的共同套路是「用一种数据结构表达业务模型 + 用 Lua 把多步操作焊成原子 + 提前想好规模化时的那条边界」——本文逐个场景给出可直接运行的实现，并讲清每种实现什么时候不成立。

预计阅读时间：大约 70 分钟

所属主题：[Redis 常见面试题总结](summary.md)

本文以 Redis 7.4 为版本基线，命令示例按该版本语法；文中标注的版本归属均对照 redis.io 官方命令文档核实（2026-11 核验）。每个场景按「基础用法 → 结构与复杂度 → 规模化边界与故障 → 方案选型对比」四层推进，先给结论，再拆机制，最后落在工程取舍。

---

## 0. 阅读路线

| 读者 | 建议阅读 | 你将获得 |
| --- | --- | --- |
| 初级 / 刚接触 Redis | 第 1 章、各场景的「基础用法」小节 | 每个场景用哪个结构、哪几条命令 |
| 中级 / 日常开发 | 全文，重点第 2~6 章的 Lua 实现 | 能写出原子、幂等的正确版本 |
| 高级 / 准备面试 | 每章的「边界 / 代价」小节 + 第 11 章 | 深分页、分桶、精度、投递保证这些追问 |
| 资深 / 做技术选型 | 各章的「选型对比」表 + 第 10 章 | 什么时候不该用 Redis、和网关/MQ/DB 怎么分工 |

目录：

1. 场景总览：需求 → 结构 → 关键命令 → 规模化的坑
2. 排行榜：zset、同分并列与亿级分片
3. 限流：固定窗口、滑动窗口、令牌桶、漏桶
4. 延时队列：zset 轮询、过期事件的陷阱与 Stream 对比
5. 秒杀：原子扣减、库存分桶与 DB 兜底
6. 签到：bitmap 的位运算与内存账本
7. UV 统计：HyperLogLog 的原理与误差边界
8. 附近的人：geohash 编码与 GEOSEARCH
9. 分布式 ID：INCR 步长分段与连续性泄露
10. Feed 流与反模式清单
11. 高频追问集
12. 参考资料
13. 附：一页速记

---

## 1. 场景总览：需求 → 结构 → 关键命令 → 规模化的坑

| 需求 | 推荐结构 | 关键命令 | 规模化时的坑 | 详见 |
| --- | --- | --- | --- | --- |
| 排行榜 | zset | `ZINCRBY` / `ZREVRANGE` / `ZREVRANK` | 亿级成员的大 key、同分并列、深分页 `O(offset)` | 2 |
| 接口 / 用户限流 | string / zset / hash | `INCR` / `ZADD` / `TIME` + Lua | 两步非原子、内存随请求量线性增长、Cluster 同槽 | 3 |
| 延时任务 | zset（投递配 Stream） | `ZADD` / `ZRANGEBYSCORE` / `ZREM` | 轮询精度、"取到即删"的丢失窗口 | 4 |
| 秒杀 | string + set + MQ | `DECRBY` / `SISMEMBER` / Lua | 单 key 热点、分桶后的幂等与碎片 | 5 |
| 签到 | bitmap | `SETBIT` / `BITCOUNT` / `BITFIELD` | key 数量爆炸、uid 稀疏时的浪费 | 6 |
| UV 统计 | hyperloglog | `PFADD` / `PFCOUNT` / `PFMERGE` | 0.81% 标准误差、不可删除不可改 | 7 |
| 附近的人 | geo（底层 zset） | `GEOADD` / `GEOSEARCH` / `GEODIST` | 边界格遗漏、单 key 全量规模 | 8 |
| 分布式 ID | string | `INCR` / `INCRBY` | 可用性依赖、连续性泄露业务量 | 9 |
| Feed 流 | list / zset / stream | `LPUSH` / `ZADD` / `XADD` | 推模式大 V 写放大、拉模式读放大 | 10 |

先给一条贯穿全文的判断标准：**Redis 在这些场景里的角色是"高速拦截与调度层"，不是"唯一事实源"**。排行榜有 DB 落底，秒杀有 DB 对账，延时任务有 DB 记录——把这条原则记牢，所有规模化问题都有退路。

---

## 2. 排行榜：zset、同分并列与亿级分片

### 2.1 基础用法：一句话 + 内部结构

**结论**：排行榜就是 zset 的原生场景——`ZINCRBY` 加分、`ZREVRANGE` 取 TopN、`ZREVRANK` 查个人名次，全部命令级原子，无需自己加锁。

```bash
ZADD board 95 alice              # 上榜（首次）
ZINCRBY board 10 alice           # 加分
ZREVRANGE board 0 9 WITHSCORES   # Top 10（按分数从高到低）
ZREVRANK board alice             # 个人名次（0-based）
ZSCORE board alice               # 查分数
```

zset 为什么能同时做到"按分数排序"和"按成员 O(1) 查分"，跳表如何用 `span` 支撑 `O(log N)` 排名与深分页定位，属于另一个专题的深度，本文不重复展开：见[跳表与有序集合](skiplist-and-sorted-set.md)。

### 2.2 同分怎么排：三种 tie-break 方案

**结论**：默认行为是"同分按 member 字典序"，想表达"同分先到者靠前"必须额外设计，常用三种方案，按实现成本递增排列。

zset 内部按 `(score, member)` 复合排序，分数相同则按 member 的二进制字典序升序。这意味着同分名次是**确定的**（不会抖动），但语义通常不是业务想要的——"alice 先达到 95 分"和"字典序在前的 bob 先达到 95 分"没有任何关系。

| 方案 | 做法 | 优点 | 代价与边界 |
| --- | --- | --- | --- |
| ① 接受字典序 | 什么都不做 | 零成本 | 无法表达"先到先得"，member 可读性影响并列观感 |
| ② score 拼时间戳 | `score = points × K + (K₂ − ts)`，一个 zset 搞定 | 读路径不变 | **受 double 53-bit 整数精度约束**，分数范围与时间精度互相挤压 |
| ③ 两个 zset 复合 | 主榜存积分，辅榜存"达到该分的时间"，展示时并列段按辅榜升序 | 分数范围不受限 | 写入要维护两个 key（用 Lua 焊原子），读路径多一次查询 |

**方案②的精度账本**（这是最容易被追问的边界）：zset 的 score 是 IEEE 754 double，整数只能精确表示到 2^53 ≈ 9 × 10^15。毫秒时间戳占 41 bit，留给"分数"的只有 12 bit ≈ 4095——分数超过 4095 就会精度丢失。把时间戳降为秒级（32 bit）后，分数可用 21 bit ≈ 200 万。所以方案②的适用前提是：**分数上限 × 时间精度 < 2^53**，设计时先做这道算术题。

方案③的写入端 Lua（分数只增不减的榜单）：

```lua
-- KEYS[1] = 主榜；KEYS[2] = 辅榜（score = 本次加分的毫秒时间戳）
-- ARGV[1] = member；ARGV[2] = 本次加分；ARGV[3] = 当前毫秒时间戳
local new = redis.call('ZINCRBY', KEYS[1], ARGV[2], ARGV[1])
redis.call('ZADD', KEYS[2], ARGV[3], ARGV[1])
return new
```

展示时：`ZREVRANGE` 主榜取回一段，其中分数并列的成员，按辅榜 `ZSCORE` 升序（时间早的在前）重排。注意辅榜语义是"最后一次加分时间"，分数可减的榜单需要改成"记录达到每个分值的时间"（hash 存历史），复杂度上升，此时建议方案②或直接落 DB 排序。

### 2.3 亿级成员：分片榜单与深分页

**结论**：单 zset 超过千万成员就是大 key，亿级必须拆；拆完之后"全局精确排名"会变贵，这是分片的核心代价。

**内存账本**：按[跳表专题](skiplist-and-sorted-set.md)的估算口径，zset 每成员约 85 B 结构开销 + member 字符串本身。1 亿成员、member 8 字节 ≈ **10 GB 量级**——单实例放不下（fork、全量同步、槽迁移都会被这一个 key 拖垮，见[性能排障与大 key 治理](performance-and-troubleshooting.md)），Cluster 单槽 16384 也只允许一个节点持有它。所以拆分不是优化项，是必选项。

两种拆法对比：

| 拆法 | 结构 | Top-K 全局榜 | 个人全局排名 | 适用 |
| --- | --- | --- | --- | --- |
| 按分数区间拆榜 | `board:band:0` / `board:band:1`… 每段一个 zset | 顺序扫描各段，前段满即截止，天然高效 | 段内排名 + 前面所有段的 `ZCARD` 求和，**精确且便宜** | 分数分布已知且稳定 |
| 按用户槽位拆子榜 | `board:{hash(uid) % N}` 每槽一个全量子榜 | 每子榜 `ZREVRANGE 0 K-1` 后客户端归并，K 小则便宜 | 子榜内排名只有局部意义，**全局精确排名昂贵** | 分数分布不可预知 |

按分数区间拆榜的隐含成本：成员分数跨区间时要"搬家"（旧段 `ZREM` + 新段 `ZADD`），区间边界附近写放大；区间内部仍可能集中百万成员，需要二级拆分。按槽位拆子榜没有搬家问题，但"你是全国第几名"只能靠近似——用全局分数直方图（定期统计各分数段的 `ZCOUNT`）估算排名，或把精确排名让给 DB 的计数查询。

**深分页**：先纠正一个常见误区——**按排名切片并不慢**：`ZRANGE board 999990 999999 REV` 借助跳表 `span` 用 `O(log N)` 直接跳到第 999990 名，再走 10 步收尾，总代价 `O(log N + M)`，与页深无关（机制见[跳表与有序集合](skiplist-and-sorted-set.md)）。真正慢的是另外两种写法：

1. **取全量再截断**（`ZRANGE board 0 -1` 后在应用层截断）：输出本身 `O(N)`，亿级成员会同时打满网络带宽与主线程；
2. **按分数分页带大 offset**（反例写法：`ZRANGE board +inf -inf BYSCORE REV LIMIT 999990 10`，想要第 999991~1000000 名）：`LIMIT` 的 offset 段没有 `span` 可借，要从遍历起点（全榜最高分）沿链表逐个数过 999990 个成员，复杂度 `O(log N + offset + M)`。

此外，按排名分页在"榜单持续变化"下还会**页间漂移**：翻页间隙其他成员加分，第二页可能重复或漏掉成员。业务要求稳定遍历时改用**游标式分页**（记录上一页末尾成员的 score）：

```bash
# score 游标翻页：REV 下第一参数是 max（遍历起点 = 游标分数 88），offset=1 跳过游标成员自己
ZRANGE board 88 -inf BYSCORE REV LIMIT 1 10
# 同分较多的榜单改用互斥下界 (88：直接跳过所有 score=88 的成员，从更低分数继续
ZRANGE board (88 -inf BYSCORE REV LIMIT 0 10
```

游标的边界：inclusive 写法（offset=1）在同分成员多于 1 个时仍会重读，互斥下界写法则会跳过与游标同分的成员——两种取舍都要把 member 编入游标（配合 2.2 的 tie-break 方案）才能完全消除歧义，这一点和应用层通用分页的坑一致。

### 2.4 实时榜与历史榜分离

**结论**：写密集的"进行中榜单"放 zset，读密集的"已结算榜单"落 DB 或快照 key，两套结构各自优化，不要用一个 zset 从年初写到年尾。

- **实时榜**：接受高频 `ZINCRBY`，TTL 与周期对齐，展示层容忍秒级延迟（可加本地缓存顶住读流量，见[缓存三大问题与双写一致性](cache-patterns-and-consistency.md)）；
- **历史榜**：周期结束时由定时任务把实时榜 `ZRANGESTORE` 成快照（或直接落库），历史查询只读快照，不再承受写竞争。

### 2.5 榜单定时重置：两种做法

**结论**：要么"换 key + 旧 key 设 TTL 自然消亡"，要么"主榜持续累计 + `ZRANGESTORE` 定期快照"，两种做法分别对应"周榜/月榜"和"累计榜 + 历史轨迹"两种业务形态。

做法一：周期写进 key 名，轮换时归档旧榜（`ZRANGESTORE` 于 6.2.0 引入，此处用到 `RENAME` + `EXPIRE`，用 Lua 焊原子）：

```lua
-- 月初轮换：旧榜改名归档并设过期，新周期从空榜开始
-- KEYS[1] = 当月榜（如 board:202611）；ARGV[1] = 归档 key；ARGV[2] = 归档 TTL（秒）
if redis.call('EXISTS', KEYS[1]) == 1 then
    redis.call('RENAME', KEYS[1], ARGV[1])
    redis.call('EXPIRE', ARGV[1], tonumber(ARGV[2]))
end
return redis.call('EXISTS', KEYS[1])
```

边界：`RENAME` 在目标已存在时会**覆盖**它——归档 key 必须带周期后缀（如 `board:202611:archive`）避免撞名。

做法二：主榜不清空、每天快照 TopN：

```bash
ZRANGESTORE board:top100:20261129 board 0 99 REV   # 快照当日 Top100（6.2.0+）
```

`ZRANGESTORE` 语法为 `ZRANGESTORE dst src min max [BYSCORE | BYLEX] [REV] [LIMIT offset count]`。官方文档未写明 dst 已存在时的覆盖行为，实践中固定"每次快照写一个新 key"（带日期后缀）规避歧义。月底需要清榜时用 `UNLINK`（异步删除，避免阻塞，见[性能排障与大 key 治理](performance-and-troubleshooting.md)）。

### 2.6 边界与追问

- **为什么不用 Redis 排序 + DB 存明细的混合架构？** 明细（每笔加分记录）落 DB，zset 只是聚合视图；zset 数据丢失可由 DB 重算重建。这回答了"Redis 挂了排行榜怎么办"。
- **`ZRANGEBYLEX` 能做排行榜吗？** 只在所有成员同分时语义才确定，适合"字典序范围查询"而非数值榜，别混用。
- **榜单读多写少还是写多读少？** 写多读少（大促冲榜）重点是写路径分片；读多写少（展示页）重点是本地缓存 + 快照。

---

## 3. 限流：固定窗口、滑动窗口、令牌桶、漏桶

### 3.1 固定窗口：`INCR + EXPIRE` 的原子性问题

**结论**：固定窗口最简单，但"先 INCR 再 EXPIRE"两步不原子——中间宕机或连接断开，key 就成了**永不过期的死计数器**，之后所有请求永远被拒。必须用 Lua 焊成原子。

```lua
-- KEYS[1] = 限流 key；ARGV[1] = 窗口内最大次数；ARGV[2] = 窗口长度（毫秒）
local current = redis.call('INCR', KEYS[1])
if current == 1 or redis.call('PTTL', KEYS[1]) == -1 then
    redis.call('PEXPIRE', KEYS[1], tonumber(ARGV[2]))
end
if current > tonumber(ARGV[1]) then
    return 0
end
return 1
```

`PTTL == -1` 的兜底是给"历史上已经产生过无 TTL 残留 key"的实例用的——一条 `DEL` 掉残留 key 也能解决，但 Lua 兜底让代码对脏数据免疫。

第二个问题与原子性无关，是算法本身的：**临界突刺**。两个相邻窗口的边界两侧，各打满一次配额，2 秒内实际放行 2 倍阈值：

```text
阈值：100 次 / 分钟
窗口 A：10:00:00 ~ 10:00:59          窗口 B：10:01:00 ~ 10:01:59

10:00:58  ████████ 放行 100（A 窗口计数打满）
10:00:59  （剩余配额 0）
10:01:00  ████████ 放行 100（B 窗口计数清零重新开始）
          └────────── 2 秒内放行 200 = 2 × 阈值 ──────────┘
```

对突发敏感的业务（支付、短信），这个 2 倍突刺不可接受，进入滑动窗口。

### 3.2 滑动窗口：zset 完整实现

**结论**：把"每一次请求"作为 zset 的 member（score = 时间戳），用 `ZREMRANGEBYSCORE` 滚动清除窗口外记录、`ZCARD` 判断上限，就能得到任意精度的滑动窗口；代价是**内存随请求量线性增长**。

```lua
-- KEYS[1] = 限流 key（zset）
-- ARGV[1] = 窗口长度（毫秒）；ARGV[2] = 窗口内最大次数
-- ARGV[3] = 当前毫秒时间戳；ARGV[4] = 本次请求唯一 ID（防 member 互相覆盖）
local now = tonumber(ARGV[3])
redis.call('ZREMRANGEBYSCORE', KEYS[1], '-inf', now - tonumber(ARGV[1]))
if redis.call('ZCARD', KEYS[1]) >= tonumber(ARGV[2]) then
    return 0
end
redis.call('ZADD', KEYS[1], now, ARGV[4])
redis.call('PEXPIRE', KEYS[1], tonumber(ARGV[1]))
return 1
```

三个实现细节：

- `ARGV[4]` 不能省：同一毫秒内两个请求若用相同的 member，`ZADD` 会互相覆盖，窗口计数虚低。生产上可用请求 UUID，或 `时间戳-序号` 拼接；
- `PEXPIRE` 管的是"这批请求全滚出窗口后 key 能自动回收"，TTL 与窗口对齐即可；
- 时间戳由客户端传入有**多机时钟漂移**风险：应用服务器之间偏差几秒，滑动窗口判断就会互相污染。把 `ARGV[3]` 换成脚本内 `redis.call('TIME')` 取 Redis 服务端时间更稳（Redis 5.0 起脚本按效果复制，允许调用 `TIME` 这类非确定性命令）。

**内存账本**（该方案被诟病的点）：每个被放行的请求在窗口期内占一个 zset 成员（约 50~80 B）。单个 key 1 万 QPS、60 秒窗口 ≈ 60 万成员 ≈ **30~50 MB**——而且限流 key 通常按用户/接口组合爆炸式增长。缓解路径：高 QPS 的入口限流换固定窗口或令牌桶（状态只有两个数），滑动窗口只用于低 QPS、高精度的场景（风控、敏感操作）。

### 3.3 令牌桶：毫秒精度 Lua

**结论**：令牌桶以固定速率向桶里补充令牌、桶容量封顶，请求到来扣一个令牌；它同时表达了"平均速率"（补充速率）和"允许的突发"（桶容量），是最常用的入口限流算法。

```lua
-- KEYS[1] = 限流桶 key（hash：tokens = 剩余令牌，ts = 上次补充的毫秒时间戳）
-- ARGV[1] = 桶容量 capacity；ARGV[2] = 补充速率 rate（令牌/秒）
local cap, rate = tonumber(ARGV[1]), tonumber(ARGV[2])
local t = redis.call('TIME')
local now = tonumber(t[1]) * 1000 + math.floor(tonumber(t[2]) / 1000)  -- 毫秒时间戳
local state = redis.call('HMGET', KEYS[1], 'tokens', 'ts')
local tokens, ts = tonumber(state[1]), tonumber(state[2])
if tokens == nil then
    tokens, ts = cap, now            -- 首次访问：桶是满的
end
tokens = math.min(cap, tokens + (now - ts) * rate / 1000)   -- 按流逝时间补令牌，封顶桶容量
local allowed = 0
if tokens >= 1 then
    tokens = tokens - 1
    allowed = 1
end
redis.call('HSET', KEYS[1], 'tokens', tokens, 'ts', now)
redis.call('PEXPIRE', KEYS[1], math.ceil(cap / rate * 2 * 1000))  -- 桶从空补满耗时的 2 倍，兜底回收
return allowed
```

设计要点：

- **惰性补充**：不需要定时任务，每次请求到来时按 `(now - ts) × rate` 一次性补齐——状态只有两个数字，内存 `O(1)`，这是它与滑动窗口的本质区别；
- **毫秒精度**：`TIME` 返回"秒 + 当秒微秒"二元组，拼成毫秒级时间戳；秒级精度下低速限流（如 1 次/10 秒）会出现"整秒突刺"；
- **桶容量 = 突发上限**：`capacity` 给多大，就允许瞬时压进多少请求；`rate` 才是长期平均速率。两个参数独立调优，这是令牌桶相对滑动窗口的表达力优势；
- 令牌余量是分数（双精度），跨脚本调用往返无损，不必取整。

### 3.4 漏桶：定速消费模型

**结论**：漏桶与令牌桶互补——令牌桶约束"流入的平均速率 + 突发上限"，漏桶约束"流出恒定"：水（请求）以任意速率进入，桶满则拒绝，桶底以恒定速率漏出。

```lua
-- KEYS[1] = 漏桶 key（hash：water = 当前水位，ts = 上次漏出时间）
-- ARGV[1] = 桶容量；ARGV[2] = 漏出速率（单位/秒）；ARGV[3] = 本次进水量（一般 1）
local cap, rate, delta = tonumber(ARGV[1]), tonumber(ARGV[2]), tonumber(ARGV[3])
local t = redis.call('TIME')
local now = tonumber(t[1]) * 1000 + math.floor(tonumber(t[2]) / 1000)
local state = redis.call('HMGET', KEYS[1], 'water', 'ts')
local water, ts = tonumber(state[1]), tonumber(state[2])
if water == nil then
    water, ts = 0, now
end
water = math.max(0, water - (now - ts) * rate / 1000)   -- 先按时间差漏出
local allowed = 0
if water + delta <= cap then
    water = water + delta
    allowed = 1
end
redis.call('HSET', KEYS[1], 'water', water, 'ts', now)
redis.call('PEXPIRE', KEYS[1], math.ceil(cap / rate * 2 * 1000))
return allowed
```

注意这个实现只解决"**准入**"：拒绝超量的水，放行的水仍以网络的速度到达下游。真正的"定速消费"（放行的请求按恒定节奏打向下游）要么靠消费端自己定速，要么把请求放进 zset/Stream 队列由固定速率的 worker 逐个取出——后者已经进入第 4 章延时队列的领域。

### 3.5 四种算法对比与选型

| 维度 | 固定窗口 | 滑动窗口（zset） | 令牌桶 | 漏桶 |
| --- | --- | --- | --- | --- |
| 精度 | 窗口边界突刺（最差 2×） | 精确到请求级 | 毫秒级惰性补充 | 毫秒级惰性漏出 |
| 每请求内存 | `O(1)`（一个计数器） | `O(窗口内请求数)`，线性增长 | `O(1)`（两个数字） | `O(1)`（两个数字） |
| 突发容忍 | 无（按窗口硬切） | 无（窗口内硬上限） | 容忍 ≤ 桶容量的突发 | 不容忍（超量直接拒） |
| 实现复杂度 | 最低 | 中（member 去重、清理） | 中（Lua 约 15 行） | 中 |
| 适用 | 粗粒度兜底（全站入口） | 低 QPS 高精度（风控） | 入口限流主流选择 | 需要恒定流出的对接方 |

选型口诀：**入口用令牌桶，兜底用固定窗口，敏感操作用滑动窗口，下游只接受恒速就用漏桶**。更完整的限流体系视角（单机限流、熔断、降级的配合）见[限流、熔断与降级：分布式系统的过载保护](../distributed-systems/rate-limiting-and-circuit-breaking.md)。

### 3.6 多维度组合限流与网关分工

**结论**：真实限流几乎都是多维叠加（全局接口级 + 用户级 + IP 级），每一维是一个独立 key；Cluster 下多 key Lua 必须同槽，组合维度要么拆成多次独立调用在客户端做 AND，要么牺牲分布性把它们放进同一个 hash tag。

```lua
-- 用户级 + 接口级组合限流（独立实例 / 单槽前提下可用）
-- KEYS[1] = 用户维度 key；KEYS[2] = 接口维度 key
-- ARGV[1] = 用户窗口毫秒；ARGV[2] = 用户上限；ARGV[3] = 接口窗口毫秒；ARGV[4] = 接口上限
local function fixed_window(key, window_ms, limit)
    local current = redis.call('INCR', key)
    if current == 1 then
        redis.call('PEXPIRE', key, window_ms)
    end
    return current <= limit
end
local ok_user = fixed_window(KEYS[1], tonumber(ARGV[1]), tonumber(ARGV[2]))
local ok_api  = fixed_window(KEYS[2], tonumber(ARGV[3]), tonumber(ARGV[4]))
if ok_user and ok_api then return 1 end
return 0
```

两点边界要主动说清：

- **各维计数器独立原子，组合不需要跨维原子**：限流是"每维独立判超"，客户端对两个 EVAL 结果做 AND 与脚本内 AND 语义等价——所以在 Cluster 下拆成两次调用不是妥协，是等价实现。唯一要接受的政策是：**被拒绝的请求也会累加它通过那一维的计数器**（防止失败重试风暴，反而是优点）；
- **同槽方案的代价**：把 `{rl}:{api}` 设为 hash tag，该接口所有用户的限流 key 全部落到同一槽——限流本身是为了抗热点，结果限流 key 成了热点，得不偿失。

**与网关层限流的分工**：网关（Nginx、APISIX、Envoy）用令牌桶做**粗粒度入口限流**——按路由、按租户、按 IP，扛住洪峰；Redis 限流做**业务细粒度**——按用户 ID、按操作类型、按额度，逻辑随业务走。两者不重复配置同一个维度；Redis 限流器自身故障时的策略要提前定：fail-open（放行，靠网关兜底）还是 fail-closed（拒绝，保护下游），交易类业务通常 fail-closed。

---

## 4. 延时队列：zset 轮询、过期事件的陷阱与 Stream 对比

### 4.1 zset 方案完整实现

**结论**：延时队列 = zset 以"到期时间戳"为 score；生产端 `ZADD`，消费端用 Lua 原子地"取出 + 删除"，保证多消费者不重复取件。它是一个**时间调度器**，不是一个可靠的 MQ。

生产端：

```bash
# 下单后 30 分钟未支付自动取消：score = 到期毫秒时间戳，member = 任务 ID
ZADD delay:queue 1796083200000 "order:1001:cancel"
```

消费端（轮询，Lua 保证"查得到的一定归我"）：

```lua
-- KEYS[1] = 延时队列 zset（score = 到期毫秒时间戳，member = 任务 ID）
-- ARGV[1] = 当前毫秒时间戳；ARGV[2] = 单次最多取几条
local tasks = redis.call('ZRANGEBYSCORE', KEYS[1], '-inf', ARGV[1], 'LIMIT', 0, tonumber(ARGV[2]))
if #tasks > 0 then
    redis.call('ZREM', KEYS[1], unpack(tasks))    -- 与查询同脚本：原子"取 + 删"
end
return tasks
```

多消费者并发轮询同一个 key，若无原子性，两个消费者会 `ZRANGEBYSCORE` 到同一批任务各处理一次。Lua 内"查询 + 删除"不可分割，天然分配制。`unpack` 注意 Lua 栈上限（约 8000），单批控制在百级即可。

失败回补与重试：

```bash
# 任务处理失败：带退避的新到期时间回补（加计数防无限重试）
ZADD delay:queue <now + 60000> "order:1001:cancel"
```

**丢失窗口**（这个方案最重要的边界）：`ZREM` 在"取出"时就发生，如果消费者在"取到之后、处理完之前"宕机，任务永久丢失。可靠的补救是**两阶段移交**——取出即移入"处理中" zset，处理成功才真正删除，由定时任务回补超时未完成者：

```lua
-- 两阶段：取出 = 从「待执行」原子移入「处理中」（score = 取出时间）
-- KEYS[1] = 待执行 zset；KEYS[2] = 处理中 zset
-- ARGV[1] = 当前毫秒时间戳；ARGV[2] = 单次最多取几条
local tasks = redis.call('ZRANGEBYSCORE', KEYS[1], '-inf', ARGV[1], 'LIMIT', 0, tonumber(ARGV[2]))
for _, id in ipairs(tasks) do
    redis.call('ZREM', KEYS[1], id)
    redis.call('ZADD', KEYS[2], ARGV[1], id)
end
return tasks
```

```mermaid
sequenceDiagram
    participant P as 生产者
    participant R as Redis（zset）
    participant C as 消费者
    participant K as 兜底回收任务
    P->>R: ZADD 待执行（score=到期时间）
    loop 每 100ms 轮询
        C->>R: Lua：ZRANGEBYSCORE + 移入「处理中」
        R-->>C: 返回到期任务
        C->>C: 执行业务（取消订单）
        alt 成功
            C->>R: ZREM 处理中
        else 失败 / 超时
            K->>R: 扫描「处理中」超时条目 → 回补「待执行」
        end
    end
```

### 4.2 为什么不能用 keyspace notification 的过期事件做延时队列

**结论**：`keyspace notification` 的 `expired` 事件看起来像"免费的延时队列回调"，实际上三个缺陷让它不能承担任何可靠性职责：**触发时机不可控、投递无保证、无 ack 无重试**。这是必须讲透的一条，也是高频追问。

先补用法背景：该功能默认关闭，需配置 `notify-keyspace-events Ex`（`E` = keyevent 频道前缀，`x` = 过期事件），客户端 `SUBSCRIBE __keyevent@0__:expired` 接收。

| 缺陷 | 机制根源 | 对延时队列意味着什么 |
| --- | --- | --- |
| ① 触发时机 = 删除时机，不是到期时机 | 过期删除是**惰性**（访问时才删）+ **定期**（每 100ms 随机抽样，见 summary 第 4 章）的组合，key 到期后可能存活很久 | 任务"到点就执行"不成立：冷 key 可能延迟数秒甚至更久才触发事件，且事件会随定期删除成串涌现 |
| ② 投递无保证 | 事件经 Pub/Sub 分发，fire-and-forget：订阅方不在线、断线重连间隙、服务重启，事件直接丢失 | 关键任务会静默丢失，没有补偿路径 |
| ③ 无 ack、无重投、无堆积 | Pub/Sub 没有 PEL、没有消费组、不持久化 | 处理失败既不能确认也不能重来，语义连"至少一次"都达不到 |

一句话收束：**过期事件是"尽力而为的清理信号"，可以做缓存联动清理提示；延时队列需要的"到点触发 + 至少一次投递 + 失败重试"，它一条都不满足。** 要可靠投递看下一节。

### 4.3 Stream 方案与两者对比

**结论**：zset 管"什么时候"，Stream 管"可靠送到谁手里"——两者是互补关系，不是替代关系；Stream 自己并不具备"按时间触发"的能力。

Stream 的角色是投递层：消费组、PEL、`XACK`、`XAUTOCLAIM` 提供 ack 与重投闭环（详见[Stream 与消息传递](stream-and-messaging.md)）。但"30 分钟后取消订单"这个时间维度 Stream 表达不了——消息一旦 `XADD` 就立即可消费，延迟投递需要额外的时间调度器（通常仍是 zset 轮询，到点后 `XADD` 进 Stream）。而 zset 方案缺的恰是投递可靠性：没有 ack、没有重投、取出即删。

| 维度 | zset 轮询 | Stream 消费组 |
| --- | --- | --- |
| 触发精度 | 取决于轮询间隔（100ms 级） | 毫秒级唤醒，但"延迟"语义仍需外部调度 |
| 投递可靠性 | 取到即删，宕机有丢失窗口；两阶段可补 | PEL + XACK + XAUTOCLAIM，至少一次 |
| 有序性 | 全局按到期时间 | 单 stream 内按消息 ID |
| 消费模型 | 自己写轮询 + 分配制 | 消费组、多消费者竞争、积压可观测 |
| 运维成本 | 低（一个 zset） | 中（组管理、PEL 监控、裁剪策略） |

### 4.4 精度与可靠性权衡表

| 业务形态 | 推荐 | 理由 |
| --- | --- | --- |
| 秒级精度、可容忍极小丢失（通知提醒） | 纯 zset 轮询 | 最简单，轮询间隔决定精度 |
| 分钟级延时 + 必须执行（订单超时关闭） | zset 调度 + Stream/MQ 投递 + DB 事实源 | 时间与可靠性各归其位，DB 可重建调度视图 |
| 高吞吐削峰、复杂重试/死信 | 直接上专业 MQ（延迟消息特性） | Redis 不该扛持久化堆积，见[Kafka 常见面试题总结](../kafka/summary.md) |
| 只想"过期后顺带清理" | keyspace notification | 尽力而为的信号，别赋予可靠性职责 |

---

## 5. 秒杀：原子扣减、库存分桶与 DB 兜底

### 5.1 全链路架构

**结论**：秒杀系统的正确分工是——Redis 负责把"超过库存的流量"在毫秒级拦下来，MQ 把"抢到资格的请求"异步转入下单，DB 是库存与订单的唯一事实源，对账闭环兜住一切不一致。

```mermaid
flowchart TD
    A["流量入口<br/>网关限流 + 验证码/答题削峰"] --> B["Redis 预热库存"]
    B --> C{"Lua 原子扣减<br/>幂等检查 + 扣库存 + 记录购买者"}
    C -->|"返回 -1/-2 库存不足或已购"| D["直接返回售罄/已购"]
    C -->|"扣减成功"| E["发 MQ（订单创建消息）"]
    E --> F["订单服务消费：<br/>创建订单 + DB 扣减真实库存"]
    F --> G{"15 分钟内支付？"}
    G -->|"超时未付"| H["关单 + 回补 Redis 与 DB 库存"]
    G -->|"支付成功"| I["交易完成"]
    J["对账任务：Redis 库存 vs DB 库存 vs 已购集合"] -.->|"发现偏差时修复"| B
```

链路上每一环都有明确的失效语义：Redis 扣减成功但 MQ 发送失败 → 消费者拿不到消息 → 用户抢到资格却没订单 → 靠"已购集合"对账任务发现并补单或回补库存；MQ 发送成功但消费失败 → MQ 重试机制兜底（消息可靠性见[Kafka 常见面试题总结](../kafka/summary.md)）。

### 5.2 扣减 Lua 完整版

**结论**：扣减的正确单位不是"一条命令"，而是"幂等检查 + 扣库存 + 记录购买者"三件事焊在一个 Lua 里；任何一个单独原子都挡不住并发下的组合错误。

```lua
-- KEYS[1] = 库存 key；KEYS[2] = 已购用户 set
-- Cluster 下两者必须同槽：如 {seckill:1001}:stock 与 {seckill:1001}:users
-- ARGV[1] = 用户 ID；ARGV[2] = 购买数量
if redis.call('SISMEMBER', KEYS[2], ARGV[1]) == 1 then
    return -2                                    -- 已购过：幂等返回
end
local stock = tonumber(redis.call('GET', KEYS[1]))
if stock == nil or stock < tonumber(ARGV[2]) then
    return -1                                    -- 库存不足
end
redis.call('DECRBY', KEYS[1], ARGV[2])
redis.call('SADD', KEYS[2], ARGV[1])
return stock - tonumber(ARGV[2])                 -- 返回剩余库存
```

为什么三件事必须同脚本：拆开的话，"检查库存 → 扣减"之间其他请求可能插队导致超卖；"扣减 → 记录"之间宕机会出现"库存扣了但用户不在已购集合"的孤儿状态。单线程执行脚本期间无并发插入，这三步的原子性由 Redis 的执行模型直接保证（代价：脚本必须短小，见 summary 第 8 章）。

hash tag 的用途是把两个 key 固定到同一槽，让 Lua 能在 Cluster 上运行；反过来，这意味着**单场秒杀的所有 key 挤在一个槽上**，热点问题无法用 Cluster 水平化——这正是引入分桶的原因。

### 5.3 单 key 热点瓶颈与库存分桶

**结论**：单 key 扣减的吞吐上限 = 单节点单 key 的命令处理上限（数万 QPS 量级），更高的并发必须把库存拆成 N 个桶随机扣；分桶带来两个新边界——幂等失效与"总量够但单桶不够"。

```bash
# 预热：1000 件拆成 10 桶，每桶独立成 key（不设 hash tag，让各桶 key 自然散到不同槽/节点）
SET seckill:1001:stock:1 100
SET seckill:1001:stock:2 100
# ... :3 ~ :10
```

```lua
-- 单桶扣减：只碰一个 key，可落任意槽，天然水平扩展
-- KEYS[1] = 单桶库存 key（如 seckill:1001:stock:3，不带 hash tag）；ARGV[1] = 购买数量
local stock = tonumber(redis.call('GET', KEYS[1]))
if stock == nil or stock < tonumber(ARGV[1]) then return -1 end
redis.call('DECRBY', KEYS[1], ARGV[1])
return stock - tonumber(ARGV[1])
```

客户端策略：随机选桶 → 失败（`-1`）换桶重试（限 2~3 次）→ 仍失败按售罄降级。每桶独立 Lua，吞吐随桶数线性扩展。

分桶的两个边界（面试深挖点）：

1. **幂等失效**：5.2 的 `SISMEMBER` 幂等建立在"全局限购集合"上；分桶后各桶没有共享的已购集合（跨桶集合无法同槽原子操作），用户理论上能在不同桶各抢到一次。工程解法是**分层幂等**：请求先过用户维度的幂等锁（`SET buy:{uid} <token> NX PX <活动时长>`，落在用户自己的槽），Redis 分桶只管库存；最终幂等由 DB 订单表的 `user_id` 唯一索引保证——这是"Redis 拦截、DB 兜底"原则的又一次体现；
2. **总库存够但单桶不够**：购买数量 > 1 时，某桶余量 1 件而总量还剩几十件，请求会被这个桶拒绝——分桶把"总量"打碎成了"碎片余量"。缓解：限购 1 件（数量退化为 1，只剩"这桶空了换下一桶"）；或购买数量 ≤ 桶粒度且客户端多桶探测；或维护近似总余量的路由层（定期 `MGET` 各桶汇总，指导请求优先路由到余量充足的桶——注意这是近似值，最终仍以单桶原子扣减为准）。此外对账时总库存 = 各桶 `MGET` 求和，尾桶残留要计入。

### 5.4 Redis 只做拦截、DB 兜底对账的原则

**结论**：Redis 库存是"放行许可证"，不是账本；真正的账本在 DB，两者靠对账任务闭环。

- 为什么不直接 DB 乐观锁扛：秒杀峰值是库存数的百倍千倍，DB 行锁排队会把数据库拖垮，Redis 的角色就是把 ineligible 流量在内存里消化掉；
- 为什么不能只信 Redis：异步复制下主库宕机可能丢最近几秒的扣减（超卖风险），而 Redis 持久化也是尽力而为（见 summary 第 3 章）；
- 对账三件套：Redis 库存总和 vs DB 已扣库存、已购集合 vs DB 订单表、订单表 vs 支付流水。任何缺口都有明确的修复动作（补单 / 回补库存 / 核销）；
- 超卖的最后防线：DB 层 `UPDATE stock SET n = n - 1 WHERE id = ? AND n > 0` 的影响行数检查——即使 Redis 层全部失效，这一条也保证不超卖。

---

## 6. 签到：bitmap 的位运算与内存账本

### 6.1 基础用法：每用户每月一个 key

**结论**：签到是 bitmap 的教科书场景——每个用户每月一个 key，第 `d` 天对应 `offset = d - 1`，一天 1 bit，31 天 4 字节。

```bash
# 用户 1001 在 2026-11-24 签到
SETBIT sign:1001:202611 23 1
BITCOUNT sign:1001:202611             # 本月签到总天数
BITFIELD sign:1001:202611 GET u1 23   # 24 号当天是否签到（0/1）
BITFIELD sign:1001:202611 GET u24 0   # 一次取出 1~24 号，返回一个整数（低位是最近一天）
```

命令语法说明：`BITFIELD key [GET encoding offset | SET ... | INCRBY ...] [OVERFLOW WRAP|SAT|FAIL] ...`，编码形如 `u24`（24 位无符号）/`i8`（8 位有符号），无符号最大 63 位；`GET` 越界按 0 处理，key 不存在也返回 0——所以"本月没签过到"的查询天然安全。（`BITFIELD` 于 3.2.0 引入，语法如上已对照官方文档核实。）

### 6.2 连续签到天数计算

**结论**：连续签到 = 取"本月 1 号到今天"的位段为整数，数**末尾连续 1 的个数**（今天没签则先去掉今天）；一次 `BITFIELD` + 几次位运算，`O(1)` 次网络往返。

原理：`BITFIELD GET u{d} 0` 把第 1~d 天读成一个整数，**bitmap 的 bit 0 是该整数的最高位，第 d 天（今天）是最低位**。"从今天往前数的连续签到"就是这个整数的 trailing ones。示例：用户签了 1~5 号与 22~24 号，今天 24 号，`GET u24 0` 返回二进制 `11111 000000000000000 111` = 16252935，末尾 3 个 1 → 连续签到 3 天。

服务端 Lua 版：

```lua
-- KEYS[1] = 签到 key（如 sign:1001:202611）
-- ARGV[1] = 今天是本月第几天（1~31）
local d = tonumber(ARGV[1])
local x = redis.call('BITFIELD', KEYS[1], 'GET', 'u' .. d, 0)[1]
if x % 2 == 0 then
    x = math.floor(x / 2)          -- 今天还没签：按「截至昨天」统计
end
local streak = 0
while x > 0 and x % 2 == 1 do
    streak = streak + 1
    x = math.floor(x / 2)
end
return streak
```

**跨月边界**：这个算法最多数到 1 号。业务要求"10 月 31 日 + 11 月 1 日算连续"时，客户端把上月最后一天的 bit 也拿来参与计算（读上月 key 末位或直接在 Lua 里多读一个 key，注意 Cluster 下跨月 key 通常不同槽，建议客户端拼接）。这是签到题最常见的隐藏追问。

### 6.3 月度合并：BITOP OR

**结论**：`BITOP` 可以把多张位图按位合并，典型用途是"本月每天都有人签到的天数"这类运营统计。

```bash
BITOP OR sign:active:202611 sign:1001:202611 sign:1002:202611 sign:1003:202611
BITCOUNT sign:active:202611    # 本月至少有一人签到的天数
```

`BITOP` 是 `O(N)` 的阻塞命令，N 是位图字节数——在单线程模型下对大位图要谨慎（百万用户 × 每天一个 key 的方案下 N 可达数 MB，会造成毫秒~十毫秒级卡顿）。同理，`BITCOUNT` 对整 key 也是全量遍历。大位图的阻塞行为详见[性能排障与大 key 治理](performance-and-troubleshooting.md)。

### 6.4 两种 key 设计的内存账本

**结论**：「每用户每月一个 key」和「每天一个 key（offset = uid）」在不同用户规模下相差两个数量级，选择取决于**用户量、uid 稠密度、查询形态**三个变量。

| 维度 | 每用户每月一个 key | 每天一个 key（offset = uid） |
| --- | --- | --- |
| key 数量（1 亿用户 × 1 年） | 1 亿 × 12 ≈ **12 亿 key/年** | **365 key/年** |
| 估算内存（1 亿用户） | 每 key 约 80~100 B 结构开销（值只有 4 B，开销全在 key 元数据）→ **约 100 GB/年** | uid 稠密（0~1 亿连续）：12.5 MB/天 → **约 4.5 GB/年** |
| 单用户查询 | `BITCOUNT`/`BITFIELD` 一次命中 | 要按天遍历 30 个 key |
| 全局统计（今天多少人签到） | 不支持（要遍历 1 亿 key） | `BITCOUNT` 一次命中 |
| 适用 | 用户量 ≤ 千万、以"查个人"为主 | uid 有界稠密、以"查全局"为主 |

关键结论：**用户量过千万，"每用户每月一个 key"的 key 元数据开销就会反噬**——12 亿 key 的 SCAN、过期删除、Cluster 元数据压力远超位图本身（key 数量问题见[性能排障与大 key 治理](performance-and-troubleshooting.md)）。此时要么切到"每天一个 key"，要么把签到明细降级到 DB、Redis 只存最近一个月。

### 6.5 用户 ID 稀疏时的替代方案

**结论**：「每天一个 key」方案的前提是 uid 有界且稠密；uid 稀疏时 bitmap 会按**最大 uid** 分配内存，必须改用 set 或 HLL。

失效案例：uid 已经发到 10 亿，但日活只有 100 万。某个 uid = 9.9 亿的用户签一次到，`SETBIT sign:20261124 999999999 1` 会让这一个 key **瞬间分配约 125 MB**（bit 9.9 亿 ÷ 8），而 99.9% 的空间是 0——单个 key 直接构成大 key 事故。

| 方案 | 内存 | 能力 | 适用 |
| --- | --- | --- | --- |
| bitmap（每天一个 key） | 由 max uid 决定，稀疏时爆炸 | 位运算、全局 `BITCOUNT` | uid 有界稠密 |
| set（每天一个 key） | 每成员约 50~70 B，日活 100 万 ≈ 60 MB | 精确明细、可 `SISMEMBER` 查个人、可 `SCARD` 查全局 | 稀疏 uid + 需要明细 |
| HLL（每天一个 key） | 定长 12 KB，无视活跃量 | 只要计数，0.81% 误差 | 稀疏 uid + 只要数字 |

---

## 7. UV 统计：HyperLogLog 的原理与误差边界

### 7.1 HLL 原理：伯努利试验、分桶与调和平均

**结论**：HLL 用"看哈希值开头有几个 0"估计去重数量——**12 KB 定长内存、任意数据量、标准误差 0.81%**；它只回答"大约多少个不同元素"，不存储任何元素本身。

机制三步拆解：

1. **伯努利直觉**：连续抛硬币直到出现正面，出现位置越靠后，说明抛的次数越多。把每个 UV 经哈希变成 64 位比特串，观察"最高位 1 出现的位置 ρ"：如果某个元素 ρ = 10，仅由它就可估计基数约为 2^10 = 1024。单一元素方差太大，不能只看一个；
2. **分桶**：用比特串的前 14 bit 把元素均匀分到 **16384 个桶**，每个桶用 **6 bit** 记录该桶见过的最大 ρ（剩余 50 bit 足够表达 ρ ≤ 50）。16384 × 6 bit = 12288 字节，外加 16 字节头（含缓存的基数估计值）——这就是"12 KB"的出处；
3. **调和平均**：最终估计 = α·m² / Σ(2^-Rⱼ)，即对 16384 个桶的 2^R 取**调和平均**再乘修正系数。用调和平均而非算术平均，是为了压制"个别桶偶然观察到特别大的 ρ"造成的离群放大。标准误差 = 1.04/√16384 ≈ **0.81%**。

```mermaid
flowchart LR
    A["UV 元素<br/>（如 user:1001）"] --> B["64 位哈希"]
    B --> C{"前 14 bit"}
    C -->|"选择桶号 0~16383"| D["16384 个桶<br/>每桶 6 bit 存最大 ρ"]
    B --> E{"后 50 bit"}
    E -->|"最高位 1 的位置"| D
    D --> F["调和平均 + 修正系数<br/>→ 基数估计（误差 0.81%）"]
```

**内存形态**（官方文档口径）：稠密表示是 12288 字节的字符串，存 16384 个 6-bit 计数器；同时存在**稀疏表示**——对"大部分桶还是 0"的小基数场景用游程编码（RLE）省内存，当稀疏编码体积接近稠密编码（12 KB）时自动切换为稠密。具体切换阈值官方命令文档未给出数字，细节在 `hyperloglog.c` 注释中（本文不引具体值）。另外 `PFCOUNT` 读的是头部的缓存基数，元素更新后缓存失效、下次读取重算。

### 7.2 命令与用法

```bash
PFADD uv:page:home:20261124 u:1001 u:1002 u:1003   # 添加观测（key 不存在自动创建）
PFCOUNT uv:page:home:20261124                       # 当日 UV（约值，误差 0.81%）
PFCOUNT uv:page:home:20261123 uv:page:home:20261124 # 多 key = 并集估计（每次实时合并，较慢）
PFMERGE uv:page:home:202611 uv:page:home:20261123 uv:page:home:20261124  # 合并出月累计 UV
```

要点：`PFADD` 后 `PFCOUNT` 是近似值；`PFMERGE` 把多个 HLL 合成一个，估算的是并集基数——"日 UV 合成周/月 UV"是它最实用的姿势。HLL **不可逆**：无法删除某个元素、无法枚举成员，这让它的 12 KB 成为不可压缩的下限。

### 7.3 set / bitmap / HLL 三方对比

| 维度 | set | bitmap | HLL |
| --- | --- | --- | --- |
| 精度 | 精确 | 精确 | 标准误差 0.81%（单次可能更大） |
| 百万 UV 内存 | ≈ 60 MB（每成员 50~70 B） | 取决于 uid 上限（稠密 12.5 MB，稀疏爆炸） | **12 KB 恒定** |
| 前提条件 | 无 | uid 有界且稠密 | 无 |
| 能力 | 计数 + 成员明细 + 交并差 | 计数 + 位运算（AND/OR 合并日活） | 只能计数与并集（`PFMERGE`） |
| 可否删改元素 | 可（`SREM`） | 可（`SETBIT 0`） | **不可** |
| 适用 | 需要名单与精确值 | 有界 ID + 位级统计 | 海量去重计数 |

### 7.4 什么时候误差不可接受

**结论**：0.81% 是**标准误差**不是硬上限——单次估计可能偏离更多，且误差随基数波动。以下场景不应使用 HLL：计费与结算（广告曝光计费、分成核算）、监管或审计口径的精确数字、需要精确比较细微差异（"今年 UV 是否比去年高 0.5%"落在误差带内，结论不可信）、需要去重名单本身。反之，大盘趋势监控、推荐去重池、缓存击穿防护的"是否存在"判断，0.81% 完全可接受。需要精确 + 大基数时，退回 set 分片或 clickhouse 类 OLAP。

---

## 8. 附近的人：geohash 编码与 GEOSEARCH

### 8.1 geohash 编码原理

**结论**：geohash 把经度和纬度各做 26 轮二分得到各 26 bit，**逐位交错**成一个 52-bit 整数，直接作为 zset 的 score 存储——geo 不是独立结构，就是一个 zset（官方文档口径：latitude/longitude bits interleaved to form a unique 52-bit integer，double score 可无损表示 52-bit 整数）。

编码过程示意（各取前 3 轮，坐标取天安门 116.39, 39.90）：

```text
经度 [-180, 180] 二分：               纬度 [-90, 90] 二分：
  ≥    0  → 1   右半 [0, 180]           ≥    0  → 1   右半 [0, 90]
  ≥   90  → 1   右半 [90, 180]          <   45  → 0   右半 [0, 45]
  <  135  → 0   左半 [90, 135]          ≥ 22.5  → 1   右半 [22.5, 45]
  经度前 3 位：110                       纬度前 3 位：101

交错（经度占偶数位）：1 1 1 0 0 1 → 前 5 位 11100 = base32 的 'w'
（天安门完整 26 轮编码的 5 字符前缀即 wx4g0，与本示意一致）
```

两个关键性质：

- **前缀相近 = 地理相近**：共同前缀越长，两点越近（同一格子内）；
- **但反过来不成立**：相邻两点可能恰好跨越格子边界，前缀完全不同（见 8.3）。geohash 的 base32 字符串（每 5 bit 一字符）只是给人看的表达，Redis 内部只存 52-bit 整数 score，`GEOSEARCH` 查询时由 score 反解坐标再算距离。

52-bit 精度的量化误差：经度方向 360°/2^26 ≈ 5.4 × 10⁻⁶ 度（赤道约 0.6 m），纬度方向约 0.3 m——对"附近的人"场景足够。

### 8.2 命令：GEOADD / GEOSEARCH / GEODIST

```bash
# 写入：GEOADD key longitude latitude member（经度在前！）
GEOADD people:beijing 116.397128 39.90923 "user:1001" 116.405285 39.904989 "user:1002"

# 附近的人：GEOSEARCH（6.2.0 引入，官方明确用于取代 GEORADIUS / GEORADIUSBYMEMBER）
GEOSEARCH people:beijing FROMLONLAT 116.397128 39.90923 BYRADIUS 3 KM ASC COUNT 10 WITHDIST
GEOSEARCH people:beijing FROMMEMBER "user:1001" BYRADIUS 3 KM ASC WITHCOORD WITHDIST

# 矩形范围：BYBOX 宽 高（经纬度平面的轴对齐矩形）
GEOSEARCH people:beijing FROMLONLAT 116.39 39.90 BYBOX 2 2 KM ASC COUNT 20

# 两点距离（球面 Haversine 距离，默认米）
GEODIST people:beijing "user:1001" "user:1002" m

# 调试辅助
GEOHASH people:beijing "user:1001"    # 返回 base32 字符串
GEOPOS people:beijing "user:1001"     # 反解经纬度
```

版本与语法要点：`GEOSEARCH` 支持 `FROMMEMBER | FROMLONLAT` 二选一、`BYRADIUS | BYBOX` 二选一、`ASC | DESC`、`COUNT n [ANY]`（加 `ANY` 提前截断，更快但结果不保证最近）、`WITHDIST/WITHCOORD/WITHHASH`；复杂度 `O(N + log M)`（N 为包围盒内元素数，M 为形状内元素数）。删除成员没有 `GEODEL`，用 `ZREM`——因为底层就是 zset。旧代码里的 `GEORADIUS` 虽仍可用但已被官方标记废弃，新代码统一 `GEOSEARCH`。

### 8.3 边界问题：跨格遗漏与距离失真

**结论**：`GEOSEARCH` 服务端已经处理了格子边界——源码 `geohash_helper.c` 的 `geohashGetAreasByRadiusWGS84` 会生成中心格 + 8 邻格共 9 个覆盖区域，逐个按 score 范围查询后再按形状过滤掉界外元素（官方文档未明说 9 格行为，依据源码实现）；真正的边界坑在于**绕开 GEOSEARCH、自己按 geohash 前缀建索引**的做法。

| 边界问题 | 机制 | 对策 |
| --- | --- | --- |
| 相邻点 hash 前缀不同 | 两点紧邻但分属两个格子（尤其是格子分界线穿过的闹市区） | 用 `GEOSEARCH`（服务端自动查 9 格）；自建前缀索引必须同时查询 3×3 = 9 个邻格 |
| "前缀相同 ⇒ 距离近"的误用 | 前缀相同只保证同格，格内对角线可能数公里 | 把 geohash 当粗过滤，精确距离用 `GEODIST` 复核 |
| 纬度越高格子越"瘦" | 经度格宽 ∝ cos(纬度)，高纬地区经度方向格子变窄，距离换算失真 | 距离判断一律以 `GEODIST` 球面距离为准，不要用格数估算 |
| 52-bit score 的量化误差 | 编码截断到 52 bit，坐标有亚米级偏移 | 对本场景无影响；做地图围栏等精确场景需评估 |

### 8.4 规模边界与分桶

**结论**：单 zset 撑城市级（千万成员 ≈ 1 GB 量级）在容量上可行，但作为单 key 它同时是大 key 与热点 key；规模化走"按城市分 key"或"按 geohash 前缀分桶"两级。

- **按城市分 key**（`people:{cityId}:geo`）：把规模切到城市粒度，绝大多数业务到这一层就够；跨城市搜索（同城边界）用 `BYBOX` 覆盖交界或前端按城市路由；
- **按 geohash 前缀分桶**（`geo:{prefix5}`，5 字符格约 4.9 km × 4.9 km）：每个桶是百人~千人级的小 zset，查询时计算目标点所在格 + 8 邻格共 9 个 key 并发查——**9 格是必须的**，这是 8.3 边界问题的直接代价；桶内人数不均（市中心挤爆、郊区空桶）需要热点格二次拆分；
- 单 key 撑全量的可行性账本：1000 万成员 × 约 100 B ≈ 1 GB，`GEOSEARCH` 借助 score 范围（跳表定位）复杂度可控，但这个 key 的槽迁移、持久化 fork、`MEMORY USAGE` 排查全都会痛，见[性能排障与大 key 治理](performance-and-troubleshooting.md)。生产上不建议。

---

## 9. 分布式 ID：INCR 步长分段与连续性泄露

### 9.1 INCR / INCRBY 步长分段

**结论**：Redis 自增 ID 的正确用法不是每次 `INCR`，而是**号段模式**——每次 `INCRBY` 领一段到应用内存里分发，Redis 只在段耗尽时被打一次；集群下通过"不同节点不同起始值 + 步长"避免冲突，或干脆统一走号段服务。

```bash
# 号段服务领段：一次领 10000 个，应用内存用完再领
INCRBY id:seq:order 10000     # 返回值即本段终点，如 30000 → 本机可用 20001~30000
```

双机起始值方案（直观但脆弱）：节点 A 从 0 开始、步长 10000（0, 10000, 20000…），节点 B 从 5000 开始、步长 10000（5000, 15000…）——依赖手工预分配，扩容与重启后重新分配都要人工协调，生产上一般收敛为"号段服务统一领段"，冲突问题自然消失。

方案边界：ID 依赖 Redis 可用性（Redis 挂 = 无法发号，要有本地段缓冲过渡）；Redis 异步复制下主从切换可能回退号段（已领出的段要保证"只增不发"，应用侧跳号重领）；号段越大，Redis 故障时"浪费"的 ID 越多，但访问 Redis 的频率越低——段大小是可用性与代价的旋钮。

### 9.2 连续性泄露与混淆

**结论**：自增 ID 是**连续**的，订单号差值直接泄露业务量（今天 10001 到 11000，对手立刻算出你今天 1000 单）。对外的 ID 必须混淆。

常用手法：日期前缀 + 业务前缀（`20261130-XXXXX`，日期泄露但相对无害）+ 尾部加混淆段（对序列号做可逆混淆，如乘奇数取模、异或位重排，或干脆哈希映射表）；更彻底的是"内外分离"——内部主键照常自增（省索引），对外暴露的订单号是独立生成的不可推测串（需要映射表）。是否可猜测属于分布式 ID 的核心维度之一，Snowflake / 号段 / UUID 的完整取舍见[分布式 ID：Snowflake、号段与 UUID 的取舍](../distributed-systems/distributed-id-generation.md)。

---

## 10. Feed 流与反模式清单

### 10.1 推模式 vs 拉模式：大 V 问题

**结论**：Feed 流的本质是"写放大"与"读放大"的交换——推模式把成本付在发帖时，拉模式把成本付在刷新时；大 V 是打破平衡的那个变量。

| 维度 | 推模式（写扩散） | 拉模式（读聚合） |
| --- | --- | --- |
| 做法 | 发帖时把帖子 ID `LPUSH` 进每个粉丝的 timeline list | 刷新时读关注列表，聚合各人 timeline（或全局 zset 按 score=时间归并） |
| 写成本 | `O(粉丝数)`：千万粉大 V 一次发帖 = 千万次写 | `O(1)`：只写自己的发件箱 |
| 读成本 | `O(1)`：直接读自己的 timeline | `O(关注数)`：读时聚合、归并排序、深分页重算 |
| 冷账号 | 大量无人读的 timeline 白写 | 零成本 |
| 大 V | 写风暴（发帖瞬间千万级 fan-out） | 读风暴（粉丝刷新瞬间全量聚合） |
| 典型解 | 粉丝按活跃度分批异步推（MQ 削峰）；超大 V 转"拉"或"推活跃 + 拉长尾" | 归并结果做短 TTL 缓存；分页用游标避免重复归并 |

生产主流是**推拉结合**：普通用户的帖子全量推，大 V 的帖子只推给"在线活跃粉丝"，其余人刷新时实时拉取合并。timeline 的载体除了 list（`LPUSH` + `LTRIM` 定长裁剪），也常用 zset（score = 时间戳，天然支持按时间去重合并）；要投递可靠性与消费组，换 Stream（见[Stream 与消息传递](stream-and-messaging.md)）。Fan-out 的削峰载体是 MQ（见[Kafka 常见面试题总结](../kafka/summary.md)）。

### 10.2 反模式清单

**结论**：这些写法在教程里常见、在生产里全部翻过车，逐条给出正确替代。

| 反模式 | 为什么错 | 正确做法 |
| --- | --- | --- |
| `KEYS *` | 全量遍历阻塞单线程，线上禁用 | `SCAN` 游标分批 |
| `SCAN` 全表 + 客户端过滤当查询 | 本质是全表扫描，数据量越大越慢 | 换结构（索引设计）或换存储（ES/OLAP） |
| 把 Redis 当唯一存储 | 持久化尽力而为，宕机丢秒级数据 | DB 为事实源，Redis 存可重建视图 |
| 过期事件当延时队列 | 删除时机不可控 + 投递无保证 + 无 ack（见 4.2） | zset 调度 + Stream/MQ 投递 |
| `INCR` 与 `EXPIRE` 分两条命令 | 非原子，宕机产生永不过期的计数器 | Lua 焊原子（见 3.1） |
| `HGETALL` / `SMEMBERS` / 大 `ZRANGE 0 -1` | 全量返回，大 key 时打满带宽、阻塞主线程 | `HSCAN` / 分批 / 按需字段 |
| 单 zset 承载无上限数据 | 大 key：删除、迁移、fork 全部受累 | 分片（见 2.3） |
| 大 Lua 循环操作大 key | 脚本期间独占主线程 | 拆小批量，重活移出 Redis |
| list 当可靠队列 | 无 ack 无重投，`BRPOP` 取出即丢 | Stream 或 MQ（见 4.3） |
| Cluster 下多 key Lua 不同槽 | `CROSSSLOT` 报错 | hash tag 同槽，或拆成多次调用（见 3.6） |
| 限流/库存状态无 TTL | 计数器残留，长期后误限流 | 所有状态 key 与业务周期对齐设过期 |

---

## 11. 高频追问集

**Q1：排行榜同分怎么处理？**
默认同分按 member 字典序；要"先到先得"用 score 拼时间戳（注意 2^53 精度账本）或主辅双 zset（见 2.2）。

**Q2：亿级用户排行榜放 Redis 吗？**
单 zset 不行（10 GB 量大 key），按分数区间或按用户槽位拆分；拆完全局精确排名变贵，用直方图估算或 DB 计数（见 2.3）。

**Q3：`ZRANGE` 深分页慢吗？**
分两种：按排名切片不慢——`span` 让定位保持 `O(log N)`，总代价 `O(log N + M)` 与页深无关；慢的是"取全量再截断"和 BYSCORE + 大 offset（`O(log N + offset + M)`），后者用 score 游标翻页（见 2.3）。

**Q4：固定窗口和滑动窗口怎么选？**
窗口边界突刺不可接受就上滑动窗口，但滑动窗口内存 `O(窗口内请求数)`，高 QPS 入口换令牌桶（见 3.5）。

**Q5：令牌桶的两个参数分别控制什么？**
`rate` 控长期平均速率，桶容量控制瞬时突发上限；两个独立调优（见 3.3）。

**Q6：Redis 限流器挂了怎么办？**
提前定 fail-open（网关兜底放行）还是 fail-closed（保护下游）；交易类通常 fail-closed（见 3.6）。

**Q7：过期事件为什么不能做延时队列？**
触发时机 = 删除时机（惰性 + 定期抽样有延迟）、Pub/Sub fire-and-forget 丢消息不重投、无 ack——三条全不满足可靠性要求（见 4.2）。

**Q8：秒杀为什么不在数据库上直接乐观锁？**
DB 行锁排队扛不住百倍于库存的峰值；Redis 拦截超额流量，DB 保留"最后防线"的条件更新 + 对账（见 5.4）。

**Q9：库存分桶后怎么判断售罄？**
桶全试完仍失败即视为售罄（近似）；精确判断靠对账汇总各桶。分桶的碎片问题是购买数量 > 1 时的"总量够单桶不够"（见 5.3）。

**Q10：连续签到跨月怎么算？**
单 key 位段最多数到 1 号；跨月把上月末位拼进来参与 trailing ones 计算（见 6.2）。

**Q11：UV 的 0.81% 误差是什么概念？**
标准误差：16384 个桶的调和平均估计，单次偏差可能更大；计费、审计等精确口径不能用 HLL（见 7.4）。

**Q12：附近的人为什么不用 MySQL 直接算距离？**
`WHERE` 全表 + 逐行 Haversine 是 `O(N)` 全表扫描；geo 用 52-bit 编码把"附近"变成 zset 的 score 范围查询，`O(N + log M)`（见 8.1）。

**Q13：`GEOSEARCH` 会漏掉相邻格的点吗？**
不会——服务端检查覆盖形状的 1+8 个区域；会漏的是自己按 geohash 前缀分桶却只查本格的写法，必须查 9 格（见 8.3）。

**Q14：分布式 ID 用 Redis 还是 Snowflake？**
强依赖 Redis 可用性、连续性泄露业务量；对 ID 有趋势递增 + 去中心化要求时选 Snowflake 系（见 9 与 ../distributed-systems/ 专题）。

**Q15：Feed 流大 V 怎么办？**
推拉结合：活跃粉丝推、长尾粉丝拉；fan-out 用 MQ 削峰（见 10.1）。

---

## 12. 参考资料

- Redis 官方文档（本文版本归属与语法的核验来源，2026-11）：`GEOSEARCH`（6.2.0，取代 GEORADIUS）、`ZRANGESTORE`（6.2.0）、`BITFIELD`（3.2.0）、`GEOADD`（52-bit geohash 整数进 zset score、无 GEODEL）、`PFCOUNT`（0.81% 标准误差、12 KB 稠密、稀疏/稠密双表示）、`TIME`（秒 + 微秒二元组）、keyspace notifications、EVAL：<https://redis.io/docs/latest/>
- Philippe Flajolet、Éric Fusy、Olivier Gandouet、Frédéric Meunier, *HyperLogLog: the analysis of a near-optimal cardinality estimation algorithm*, 2007 —— HLL 分桶与调和平均估计的原始论文
- Gustavo Niemeyer, *Geohash*（geohash.org，2008）—— geohash 编码与 base32 的出处
- Redis 源码 `src/hyperloglog.c`（稀疏/稠密编码与切换阈值注释）、`src/geo.c`（geohash 编解码）、`src/geohash_helper.c`（`geohashGetAreasByRadiusWGS84` 生成 1+8 覆盖区域）、`src/t_zset.c`
- 核验说明：命令语法与版本归属均对照上述官方命令页核实；12 段 Lua 示例经语法解析校验（本地无 Redis 实例，**未做运行时执行验证**）；`ZRANGESTORE` 目标 key 已存在时的覆盖行为官方文档未写明（本文以"每次快照写新 key"规避）；HLL 稀疏→稠密切换的具体阈值官方命令文档未给出（细节在 `hyperloglog.c`）
- 本仓库交叉文档：[跳表与有序集合](skiplist-and-sorted-set.md)、[Stream 与消息传递](stream-and-messaging.md)、[缓存三大问题与双写一致性](cache-patterns-and-consistency.md)、[性能排障与大 key 治理](performance-and-troubleshooting.md)、[限流、熔断与降级](../distributed-systems/rate-limiting-and-circuit-breaking.md)、[分布式 ID：Snowflake、号段与 UUID 的取舍](../distributed-systems/distributed-id-generation.md)

---

## 附：一页速记

**排行榜**
1. zset 三板斧：`ZINCRBY` 加分、`ZREVRANGE` 取榜、`ZREVRANK` 查名次；同分默认字典序。
2. tie-break：拼时间戳先算 53-bit 精度账；否则主辅双 zset。
3. 亿级必拆：分数区间拆（全局排名便宜）或槽位拆（全局排名昂贵）；按排名切片本身 `O(log N + M)`，慢的是取全量与 BYSCORE 大 offset。
4. 重置两法：换 key + 旧 key `EXPIRE`，或 `ZRANGESTORE` 快照（6.2+）。

**限流**
5. `INCR` + `EXPIRE` 必须进 Lua；固定窗口有 2 倍临界突刺。
6. 滑动窗口 = zset 账本，内存随请求量线性涨；高 QPS 换令牌桶（状态 O(1)、毫秒精度、桶容量 = 突发上限）。
7. 漏桶约束"流出恒定"，Redis 只管准入；多维度限流各维独立原子，Cluster 下拆调用等价且不引热点。

**延时队列**
8. zset = 时间调度器（Lua 原子取 + 删；两阶段移交防丢）；Stream = 投递层（ack + 重投）。
9. 过期事件三缺：触发时机不可控、投递无保证、无 ack——只能做清理信号。

**秒杀**
10. 全链路：预热 → Lua（幂等 + 扣减 + 记录）→ MQ 异步下单 → 超时回补 → 对账兜底。
11. 单 key 热点靠分桶；分桶代价 = 分层幂等 + "总量够单桶不够"的碎片。
12. Redis 是放行许可证，DB 是账本，对账闭环是底线。

**签到与 UV**
13. 签到：每月一 key（offset = 天 − 1）；连续签到 = 位段 trailing ones；亿级用户切"每天一个 key"防 key 爆炸，uid 稀疏用 set/HLL。
14. UV：HLL = 分桶（16384 × 6 bit）+ 调和平均，12 KB、0.81% 误差、不可删改；计费口径禁用。

**附近的人与 ID**
15. geo = zset（52-bit 交错编码做 score）；`GEOSEARCH`（6.2+）服务端自动查 9 格；自建前缀分桶必须自己查 9 格。
16. 自增 ID 走号段模式；连续性泄露业务量，对外 ID 必须混淆。

**一句话**
> 场景设计的功力不在"会选结构"，而在"知道每个实现从多大数据量、多少 QPS、哪类故障开始不成立"——本文每章的边界小节，就是这些不成立的时刻。

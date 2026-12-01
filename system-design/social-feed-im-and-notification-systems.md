# 社交、IM 与通知系统设计：Feed 扇出、消息可靠投递与触达

> 一句话概括：社交 Feed、IM 与通知中心看似三个系统，骨架却是同一个「写一次、扇出多份、按收件箱读」的模型；真正的设计难度不在功能，而在**扇出放大、会话内有序、跨第三方通道的可靠触达**这三条成本曲线上的取舍。

预计阅读时间：大约 70 分钟

所属主题：[系统设计常见面试题总结](summary.md)

版本基线（2026 年 11 月）：MySQL 8.4 LTS、Redis 8.x（ZSET 命令与复杂度以 redis.io 当前文档为准）、Kafka 4.x（分区内有序与消费组语义）、WebSocket（RFC 6455）、APNs 与 FCM HTTP v1。文中公司案例只引用公开论文、官方博客与公开演讲，不推断任何公司的内部实现。消息可靠性、幂等、顺序与长连接协议的底层细节分别交给 [Kafka 总结](../kafka/summary.md)、[幂等与去重](../distributed-systems/idempotency-and-dedup.md)、[时钟与顺序](../distributed-systems/clocks-and-ordering.md)、[WebSocket、SSE 与实时通信](../network/websocket-sse-and-realtime.md)，本文只讲「系统怎么组合、数据怎么建、失败怎么兜」。

---

## 0. 阅读路线

| 读者 | 建议阅读 | 关注点 |
| --- | --- | --- |
| 初级（先建立骨架） | 1、2.1、3.1、3.5、4.1、5.1 | 三类系统各自解决什么、最小数据模型长什么样 |
| 中级（能落地） | 2~5 全部 | 扇出流水线、seq 与 ACK、通知路由与频控 |
| 高级（能扛事） | 3.3~3.6、4.2~4.6、5.2~5.4、6.3 | 写放大计算、部分失败补偿、连接风暴、通知轰炸 |
| 架构/选型 | 1.2、3.2、4.5、5.3、6.2 | 推拉边界、群规模分界、渠道成本、容量瓶颈 |

目录：

1. 三个系统，一个骨架
2. 社交图谱：关系怎么存、怎么查、怎么变
3. Feed：推、拉、混合与扇出工程
4. IM：连接、序号、投递与多端
5. 通知中心：事件、模板、渠道与触达
6. 横切：风控、容量与失败路径
7. 高频追问集
8. 参考资料
9. 附：一页速记

---

## 1. 三个系统，一个骨架

### 1.1 共同的「写—扇出—收件箱—读」模型

**结论**：Feed、IM、通知都可以抽象成四段：**写模型（事实）→ 扇出/路由（谁该看到）→ 收件箱（每个接收者的待读视图）→ 触达（拉取或推送 + 回执）**。三者的差异只在扇出粒度、收件箱形态和触达通道，不在基本骨架。

```mermaid
flowchart LR
    A["写模型<br/>帖子 / 消息 / 通知事件"] --> B["扇出与路由<br/>关注关系 / 会话成员 / 用户偏好"]
    B --> C["收件箱<br/>Feed ZSET / 会话 seq / 通知任务表"]
    C --> D["读路径<br/>刷新拉取 / 长连接推送 / APNs·FCM·短信"]
    D --> E["回执<br/>已读游标 / 送达 ACK / 送达与点击"]
    E -.->|"补偿、重试、对账"| B
```

| 维度 | Feed | IM | 通知 |
| --- | --- | --- | --- |
| 分发单位 | 帖子 → 粉丝 | 消息 → 会话成员 | 事件 → 用户 × 渠道 |
| 收件箱 | 每用户一个 ZSET（帖子 ID） | 每会话 seq + 每用户游标 | 每用户通知表 + 渠道任务 |
| 核心成本 | 写放大（粉丝数） | 连接数与群扇出（成员数） | 第三方配额与用户打扰 |
| 一致性 | 秒级最终一致 | 会话内有序 + 至少一次 | 至少一次 + 去重 |
| 失败代价 | 少看几条 | 丢消息、乱序、重复 | 漏通知、轰炸、退订 |
| 关键指标 | 扇出延迟、刷新 P99 | 端到端延迟、送达率 | 触达率、失败率、退订率 |

### 1.2 三条成本曲线

**结论**：每个设计动作都是把成本从一条曲线挪到另一条：**推模式把成本挪到写放大，拉模式挪到读放大，通知则被第三方通道的配额和用户体验双重约束**。

| 模型 | 成本落在哪 | 成本随什么增长 | 何时划算 |
| --- | --- | --- | --- |
| Feed 推（写扩散） | 发帖时的 inbox 写 | 粉丝数 | 粉丝少、读多写少、要求低延迟 |
| Feed 拉（读扩散） | 刷新时的聚合与排序 | 关注数 | 大 V、冷用户、写极频繁 |
| IM 在线推 | 连接、路由与网关卡扇出 | 在线人数、群成员数 | 在线且会话活跃 |
| IM 离线拉 | 存储与上线补拉 | 离线时长、消息量 | 离线/弱网/多端 |
| 通知 Push | 第三方通道调用 | 通知条数 | 时效性要求高 |
| 通知 SMS | 通道成本与配额 | 高优先级事件数 | 不送达有直接资损/安全风险 |

### 1.3 先定 SLO，再谈架构

- **Feed**：发帖到粉丝可见 P99 < 5 秒（Twitter 公开演讲给的目标是 5 秒内），刷新 P99 < 200ms。
- **IM**：在线端到端 P99 < 500ms；服务端持久化后才算「发送成功」；会话内严格有序。
- **通知**：事务性通知 P99 < 3 秒；营销通知可以分钟级甚至摘要级。

SLO 决定了哪些路径可以异步、哪些必须同步、哪些可以降级。面试里先问清「发出去多久必须看到、丢了能不能补、重复能不能忍」，比直接画架构图更加分；提问清单见 [面试方法论与需求澄清](interview-framework-and-requirement-clarification.md)。

---

## 2. 社交图谱：关系怎么存、怎么查、怎么变

### 2.1 关系存储：两张邻接表，两个分片键

**结论**：关注是**有向边**，但查询有两个方向——「我关注了谁」和「谁关注了我」。最稳的做法是**存两份邻接表，各自按查询维度分片**：`following` 按 `user_id`，`followers` 按 `followee_id`。这是用一次双写换两个方向都是单分片查询。

**机制**：

```sql
CREATE TABLE following (
  user_id     BIGINT NOT NULL,
  followee_id BIGINT NOT NULL,
  created_at  BIGINT NOT NULL,
  status      TINYINT NOT NULL DEFAULT 0,  -- 0 正常，1 隐藏/拉黑
  PRIMARY KEY (user_id, followee_id),
  KEY idx_user_time (user_id, created_at, followee_id)
) PARTITION BY HASH(user_id) PARTITIONS 256;

CREATE TABLE followers (
  followee_id BIGINT NOT NULL,
  follower_id BIGINT NOT NULL,
  created_at  BIGINT NOT NULL,
  status      TINYINT NOT NULL DEFAULT 0,
  PRIMARY KEY (followee_id, follower_id),
  KEY idx_followee_time (followee_id, created_at, follower_id)
) PARTITION BY HASH(followee_id) PARTITIONS 256;
```

- **双向关系（好友）**：可以一条边加 `status`（pending/accepted/blocked），也可以两条有向边。两条边查询统一，但「接受好友」要原子写两条，两个用户可能在不同分片——要么走本地消息表 + 补偿，要么接受短暂的单向状态。
- **计数**：`followers_count` 单独存计数表或 Redis，不能在大 V 上做 `COUNT(*)`（几千万行）。
- **粉丝列表分页**：不用 `OFFSET`，用 `(created_at, follower_id)` 复合游标：

```sql
SELECT follower_id, created_at
FROM followers
WHERE followee_id = ?
  AND (created_at, follower_id) < (?, ?)
ORDER BY created_at DESC, follower_id DESC
LIMIT 20;
```

**边界/代价**：

| 问题 | 说明 | 应对 |
| --- | --- | --- |
| 双写不原子 | 先写 following、后写 followers 之间失败 → 单向边 | outbox + 补偿任务对账；或两表同分片（牺牲粉丝查询路由） |
| 大 V 粉丝热点 | 新增粉丝集中在同一 `followee_id` 分片 | 计数分桶、粉丝表按 followee_id 再哈希、写入削峰 |
| 深分页 | `OFFSET` 越大越慢，且插入会漂移 | 复合游标 + 覆盖索引 |
| 读己之写 | 关注后立刻刷新看不到新内容 | 读路径合并「刚关注的作者」，或短时间回主 |

**实践/追问**：「关注和取关要不要分布式事务？」通常不要——关系是最终一致，配一个对账任务比 2PC 便宜。「粉丝列表怎么翻到第一千万个？」复合游标，不要 offset；产品上也很少需要。

分片键的通用取舍（高频查询维度、分布均匀、不可变）见 [数据建模与存储选型](data-modeling-and-storage-selection.md)。

### 2.2 TAO：把图查询收敛成固定几种

**结论**：Facebook 的 TAO 用 **object + association** 两类实体和**固定查询集**服务社交图。它的关键不是「图数据库」，而是**把访问模式固化后，让绝大多数读被缓存挡住**。论文摘要给出的公开规模是：数千台机器、数 PB 数据、每秒十亿级读和百万级写。

**机制**：

- **object**：`(id, type, data)`，带类型的节点。
- **association**：`(id1, atype, id2, time, data)`，带类型的有向边；每条边同时维护**正向和反向**两种关联类型（如 `follow` / `followed_by`），所以「我关注谁」和「谁关注我」都是一次局部范围查询。
- **固定查询**：`assoc_range(id1, atype, pos, limit)` 取某个对象某类关联的一段；`assoc_count(id1, atype)` 取数量；`assoc_get` 取指定边。没有任意多跳遍历。
- **缓存分层**：本地缓存 → 分布式缓存 → 分片 MySQL；读多写少，写走主库并失效缓存。

**边界/代价**：

- 只支持固定查询，复杂多跳、聚合、推荐要在应用层拼或走离线图计算；它不是通用图数据库。
- 跨分片关联仍需应用层 join；缓存失效是最终一致，读到旧边是常态。
- 大 V 的关联列表本身就是热点，TAO 一样要靠分页、缓存和限流，不能一次取全。

**实践/追问**：「为什么不用 Neo4j？」——访问模式固定、规模与成本、需要可预测的延迟；「TAO 一致性？」——写主库、读缓存/从库，整体最终一致，读己之写靠回主或会话粘滞（这是工程通例，不是论文里的逐字承诺）。

### 2.3 关系变更的级联

**结论**：关系是 Feed 的输入，任何关系变更都要回答三个问题：**历史内容怎么处理、未来内容怎么投递、读路径要不要再校验一次**。

**机制**：

| 变更 | 未来投递 | 历史内容 | 读路径 |
| --- | --- | --- | --- |
| 关注 | 加入扇出集合；可选回填最近 N 条 | 回填 N 条，避免空 timeline | 合并新作者 |
| 取关 | 移出扇出集合 | 异步从 inbox 删除（按作者范围删/重建），或读时过滤 | 校验关系 |
| 拉黑 | 双向停止投递 | 从双方 feed 移除 | 强制校验（最可靠） |
| 注销 | 停止全部投递 | 异步清理边、inbox、消息引用 | 过滤 tombstone |

**边界/代价**：取关后已推送内容是否可见是产品问题；技术上「读时校验」最可靠，但每次读多一次关系查询（可本地缓存）；「异步清理」实现简单但有窗口。大 V 的取关清理成本极高，通常选择读时过滤 + 定期重建。

**实践/追问**：关注时回填多少条？按产品定，常见 20~50 条；回填必须限流，否则「批量关注」会变成「批量扇出」。

---

## 3. Feed：推、拉、混合与扇出工程

### 3.1 三种模型

**结论**：推（写扩散）把成本放在发帖时，读极快；拉（读扩散）把成本放在刷新时，写极便宜；生产几乎都用**推拉混合**：普通作者推给粉丝，大 V 只写发件箱、读时合并，冷用户按需重建。

**机制**：

```mermaid
flowchart LR
    A1["作者发帖"] --> B1["扇出服务"]
    B1 --> C1["粉丝 A 的 inbox"]
    B1 --> C2["粉丝 B 的 inbox"]
    C1 --> D1["粉丝 A 刷新：一次 ZSET 读"]
    C2 --> D2["粉丝 B 刷新：一次 ZSET 读"]
    A2["大 V 发帖"] --> B2["只写作者发件箱"]
    B2 --> D3["粉丝刷新：合并 inbox + 大 V 发件箱"]
```

| 模型 | 写成本 | 读成本 | 优势 | 主要问题 |
| --- | --- | --- | --- | --- |
| 推（写扩散） | O(粉丝数) | O(log N + M) 读 inbox（M=20，近似 O(1)） | 读延迟最低、实现直接 | 大 V 写风暴、冷用户白写 |
| 拉（读扩散） | O(1) 写发件箱 | O(K(log N + M)) 聚合（K=关注数） | 写便宜、无写放大 | 刷新慢、深分页重算 |
| 混合 | 普通作者 O(粉丝)，大 V O(1) | O(log N + M) + O(V(log N + M))（V=大 V 数） | 兼顾延迟与成本 | 合并、去重、一致性更复杂 |

混合模式的读路径（只拉大 V 和作者自己的发件箱，不遍历全部关注）：

```python
def home_feed(uid, cursor):                    # cursor = (score, post_id)，首页传 ("+inf", "+inf")
    inbox = zrevrangebyscore(f"feed:inbox:{uid}", cursor[0], "-inf", start=0, num=100)
    bigv  = merge([
        zrevrangebyscore(f"feed:outbox:{aid}", cursor[0], "-inf", start=0, num=20)
        for aid in followed_bigv(uid)          # 只取超过阈值的大 V
    ])
    own   = zrevrangebyscore(f"feed:outbox:{uid}", cursor[0], "-inf", start=0, num=20)
    items = dedupe_by_post_id(inbox + bigv + own)
    items.sort(key=lambda x: (x.score, x.post_id), reverse=True)   # 同分用 ID 定序
    return items[:20], (items[19].score, items[19].post_id) if len(items) >= 20 else None
```

以上按 redis-py 的签名 `zrevrangebyscore(name, max, min, start=0, num=100)`，没有 `limit` 参数；首页 `max` 用字符串 `"+inf"`，不要传浮点 `inf`。

**边界/代价**：推模式的存储成本是「活跃用户数 × inbox 长度」；拉模式的读放大是「关注数 × 每次刷新」。混合模式不是免费的——它把复杂度转移到了读路径的合并、去重和「扇出失败兜底」。

**实践/追问**：「新用户关注了 2000 人怎么办？」——限制关注上限、读时合并、给聚合结果做短 TTL 缓存；「取关后怎么清理？」——读时校验 + 异步清理，不追求实时。

### 3.2 选择依据：四个数

**结论**：用四个数决定推还是拉：**粉丝数分布（均值、P99、最大值）、读写比、扇出延迟目标、存储预算**。均值决定平均成本，P99 和最大值决定架构上限。

- **扇出写 QPS ≈ 发帖 QPS × 平均粉丝数**；如果峰值扇出写远大于读 QPS，推模式不经济。
- **分布是长尾**：均值 200、P99 5 万、最大 1 亿，一条规则覆盖不了，必须分层。
- **读写比**：Twitter 公开演讲给出的量级是约 30 万次 timeline 读/秒、6000 次写/秒（约 50:1），读路径值得预计算。
- **延迟**：推模式发帖后秒级可见；拉模式首次刷新要聚合，P99 受关注数影响。

| 场景 | 建议 | 理由 |
| --- | --- | --- |
| 粉丝均值 < 1000、读多写少 | 纯推 + 截断 | 写放大可控，读最简单 |
| 存在千万粉大 V | 混合：大 V 只写发件箱 | 单条千万次写不可接受 |
| 大量僵尸/冷用户 | 只给活跃用户建 inbox | 避免为不登录的人付费 |
| 强实时、不能等扇出 | 推 + 读时合并自己的发帖 | 作者自己必须先看到 |

**边界/代价**：阈值不是拍脑袋，要按「单条扇出耗时 × 粉丝数」和「读路径合并成本」算；阈值定太低会让读路径聚合太多作者，定太高会让写路径爆掉。

**实践/追问**：「怎么定大 V 阈值？」——按 P99 扇出耗时（如 5 秒）反推可接受的粉丝数，再留 2~3 倍余量；「阈值会变吗？」——会，随活跃粉丝比例和硬件成本调整，做成配置。

### 3.3 扇出放大：一条帖子乘粉丝数

**结论**：扇出放大就是 `写次数 = 粉丝数`。大 V 的一条帖子可以把一个机房的写 QPS 打满，所以必须**先算，再设计**。

**机制**：

**算例**（假设，用于数量级判断）：

- 1 亿 DAU，10% 日发帖 → 1000 万帖/日 ≈ 116 帖/s；峰值 5× ≈ 580 帖/s。
- 平均 200 粉 → 平均 2.3 万次 inbox 写/s，峰值约 11.6 万次/s；日扇出约 20 亿次。
- P99 5 万粉 → 单条帖子 5 万次写；1000 万粉大 V → 单条 1000 万次写。
- 按每批 pipeline 1000 次写、单批 1ms 估算：一个 worker 约 100 万次/s；1000 万次需要约 10 个 worker 并行 1 秒，实际受网络与 Redis 分片限制，通常是秒级到分钟级。

| 作者类型 | 粉丝数 | 单条写次数 | 同步扇出可行？ | 策略 |
| --- | --- | --- | --- | --- |
| 普通用户 | 200 | 200 | 可以 | 直接推，异步化即可 |
| 中 V | 5 万 | 5 万 | 勉强 | 异步批处理，限速 |
| 大 V | 1000 万 | 1000 万 | 不可以 | 只写发件箱，读时合并；最多推在线活跃粉丝 |

**边界/代价**：粉丝数不是唯一变量，粉丝活跃度和在线率同样重要。推给从不登录的用户是纯浪费；只推在线用户又会让离线用户错过——所以「推给活跃 + 读时合并」是常见折中。

**实践/追问**：「一条大 V 帖子要推多久？」——公开演讲里的目标是 5 秒内，但大 V 场景经常达不到；产品上要接受「大 V 内容延迟可见」，或者读时合并保证即时可见。

### 3.4 扇出队列：异步、可重试、可恢复

**结论**：扇出不是事务，而是一条**至少一次执行的异步流水线**。正确性靠「发件箱 + 进度检查点 + 幂等写入 + 读时兜底」，不靠分布式事务。

**机制**：

```mermaid
sequenceDiagram
    participant API as 发帖 API
    participant DB as 帖子库
    participant RL as Relay/CDC
    participant MQ as 扇出队列
    participant W as 扇出 worker
    participant G as 社交图谱
    participant R as Redis inbox
    participant U as 读者
    API->>DB: 同一事务：insert post + insert outbox
    DB-->>API: OK
    API-->>U: 发帖成功（作者立即可见）
    DB->>RL: outbox 变更
    RL->>MQ: fanout 事件（key=authorId）
    MQ->>W: 消费
    W->>G: 分页取粉丝（1000/批）
    W->>R: pipeline ZADD + ZREMRANGEBYRANK
    W->>W: 保存 (postId, follower 分片) 进度
    Note over W,R: 部分成功是允许的，最终一致
    W-->>MQ: 完成 / 失败重试
    U->>R: 刷新读 inbox
```

伪代码：

```python
for post in consume("feed.fanout"):           # 按 authorId 分区，保证同作者顺序
    if post.author_follower_count > PULL_THRESHOLD:
        zadd(f"feed:outbox:{post.author_id}", {post.post_id: post.score})
        push_to_online_active(post)            # 可选：只推在线活跃粉丝
        continue

    cursor = load_progress(post.post_id)      # 上次处理到的 follower 分片
    for batch in iter_followers(post.author_id, start=cursor, size=1000):
        pipe = redis.pipeline()
        for f in batch:
            key = f"feed:inbox:{f.follower_id}"
            pipe.zadd(key, {post.post_id: post.score})       # 重复执行幂等
            pipe.zremrangebyrank(key, 0, -801)               # 只保留最近 800 条
        pipe.execute()
        save_progress(post.post_id, batch.last_id)           # 检查点
    mark_done(post.post_id)
```

**公开案例**：微信朋友圈的公开分享描述过同一模式——发布先写一份，相册表存作者自己的索引，再由批处理把发布索引插入每个好友的时间线；读的时候只读自己的时间线。它把重写放在发布侧，换来读侧一次查询（该分享引用的 2015 年 7 月数据是：朋友圈每天发表量（包括赞和评论）超过 10 亿、浏览量超过 100 亿，不是单指帖子数）。

**边界/代价**：

| 风险 | 机制 | 结果 |
| --- | --- | --- |
| 重复消费 | ZADD 同 member 只更新 score | 幂等，安全 |
| 中途崩溃 | 按 follower 分片保存进度 | 从断点续跑，不从头 |
| 部分粉丝失败 | 重试 + 死信 + 对账 | 个别用户暂时少看，最终补齐 |
| 队列积压 | 优先级：活跃用户先推；冷用户降级为拉 | 保核心体验 |
| 读时缺口 | 混合模式合并大 V 发件箱/最近关注 | 天然兜底 |

**实践/追问**：「能不能在发帖事务里同步扇出？」不能——事务会被网络放大拖长，失败也无法回滚已经写进 inbox 的数据。「扇出失败要不要回滚帖子？」不要，帖子是事实，inbox 是可重建视图。

### 3.5 存储：inbox ZSET、发件箱与游标

**结论**：inbox 用 ZSET：`score = 排序分`，`member = feedId`。ZSET 同时提供**按分排序、按 member 去重、按 rank 截断**三件事，正好对应 Feed 的三个需求。

**机制**：

| 操作 | 命令 | 复杂度 | 说明 |
| --- | --- | --- | --- |
| 写入 | `ZADD inbox:{uid} score feedId` | 每个元素 O(log N) | 重复写同 member 只更新 score，天然幂等 |
| 取首页 | `ZREVRANGE inbox:{uid} 0 19 WITHSCORES` | O(log N + M) | M 为返回条数 |
| 游标翻页 | `ZREVRANGEBYSCORE inbox:{uid} max min LIMIT 0 20` | O(log N + M) | 大 offset 会退化，所以用 score 游标 |
| 截断 | `ZREMRANGEBYRANK inbox:{uid} 0 -(N+1)` | O(log N + M) | 只保留最近 N 条 |
| 总数 | `ZCARD inbox:{uid}` | O(1) | 容量判断 |
| 单条分数 | `ZSCORE inbox:{uid} feedId` | O(1) | 判断是否存在 |
| 未读 | `ZCOUNT inbox:{uid} (1719999999999 +inf` | O(log N) | 用已读水位算未读 |

表中 M 是返回条数（首页固定 20），复杂度口径仍是 O(log N + M)，工程上可近似 O(1)；不要因为「只取 20 条」就把复杂度写成 O(1)。

```python
# redis-py：start/num 对应 LIMIT offset count；首页 max 用字符串 "+inf"
page = r.zrevrangebyscore(f"feed:inbox:{uid}", "+inf", "-inf",
                          start=0, num=20, withscores=True)
```

**score 设计**：

- 纯毫秒时间戳：同毫秒多条会同分，ZSET 按 member 字典序补序；翻页游标必须带上 member，否则会漏。
- 唯一有序分：`score = ts_ms * 1024 + seq(0..1023)`。2^53 的整数精度下可表示到约 2248 年；如果乘 4096，约 2039 年就会超出精确整数范围——这是个容易被忽略的边界。
- 相关性排序：不要把模型分固化进 inbox（模型更新要全量重写），inbox 存时间/粗排分，精排只在读时对候选集做。

**游标分页**：

```bash
# 第一页
ZREVRANGEBYSCORE feed:inbox:42 +inf -inf LIMIT 0 20 WITHSCORES

# 下一页：max 用上一页最后一条的 score，前缀 "(" 表示开区间
ZREVRANGEBYSCORE feed:inbox:42 (1719999999999 -inf LIMIT 0 20 WITHSCORES
```

如果 score 不唯一，开区间会一次性跳过所有同分元素。两种解法：① 把 score 编码成唯一值（时间戳 + 序列）；② 游标用 `(score, member)`，查询用闭区间 `score`，再在客户端丢弃「与游标同分且排序不优于游标 member」的元素。

**持久化与冷热**：

- Redis 只是**服务视图**，真相在帖子表和关系表；inbox 丢了可以重建：`rebuild(uid) = 合并关注对象的发件箱，取最近 N 条`。
- 只给活跃用户建 inbox；冷用户登录时重建。Twitter 公开演讲里把「30 天内登录过」作为活跃用户，home timeline 最多 800 条（按条数定容，不按天数），掉出内存后走 reconstruction。
- **副本口径**：inbox 是可重建的读优化视图，按 2 副本规划；帖子、关系、消息等真相数据默认 3 副本。
- **发件箱** `feed:outbox:{authorId}` 供个人页和大 V 拉取；MySQL 帖子表负责持久化、删除和编辑。
- 多机房按用户归属建 inbox；跨机房关注走异步复制或读时合并，不要全球一个 Redis。多活拓扑与故障切换见 [高可用与多活](high-availability-and-multi-region-architecture.md)。

**边界/代价**：inbox 是「读优化视图」，删除/编辑帖子不必从所有 inbox 里删（成本极高），读时过滤 tombstone 或异步清理；代价是短暂看到已删除内容，需要产品接受。

**实践/追问**：「为什么不用 List？」List 能 LPUSH/LTRIM，但按时间范围翻页、去重、按分数删除都要自己维护；ZSET 的 `score` 游标和 `member` 去重是 Feed 的原生需求。「为什么不用 DB 分页？」DB 的 `OFFSET` 深分页和写放大都更贵，Redis 只存 ID，正文回表/缓存。

### 3.6 排序与重排

**结论**：Feed 是「候选集 + 排序层」，不是一条 SQL。时间序简单稳定；相关性排序要分粗排/精排，并且必须解决**插入式更新导致的分页漂移**。

**机制**：

- **时间序**：`score = 发布时间`，可解释、稳定，适合「关注流」。
- **相关性**：候选（inbox + 大 V 拉取 + 推荐/广告）→ 粗排（轻量特征，几百条）→ 精排（模型，几十条）→ 重排（去重、多样性、打散、广告插入）。
- **分页稳定性**：offset 分页在新帖插入顶部时会重复/漏；用游标，或第一次请求生成**排序快照 token**，后续按同一快照翻页（TTL 几分钟）。
- **已读/未读**：不要读一条就从 ZSET 删一条（写放大且无法回看）；用 `lastReadScore` 水位 + `ZCOUNT` 算未读，红点异步聚合。
- **去重**：同一作者连续帖、同话题、转发；按 `(authorId, 时间窗)` 或 simhash 在重排层去重。

**边界/代价**：精排有延迟预算（P99 100ms 内），候选集不能无限大；模型更新要灰度；把排序分持久化会带来「模型一改全量重写」的灾难。插入式更新与「第 2 页」的语义天然冲突，只能选「接受漂移」或「固定快照」。

**实践/追问**：「刷新后内容顺序变了怎么办？」正常，Feed 不是数据库结果集；需要稳定分页时用快照 token。「已读的帖子还留在 inbox 吗？」留，用游标标记已读，避免删除带来的写放大和回看问题。

### 3.7 计数与聚合

**结论**：计数是「高频写 + 最终一致」的典型：Redis 原子自增挡流量，异步落库做真相，唯一键防重复。

- **点赞/评论数**：`HINCRBY post:stat:{postId} like 1`；用户维度去重 `SADD post:liked:{postId} {uid}`（或 DB 唯一键）；定时/阈值触发落库；崩溃丢几秒计数可接受，靠 DB 重算修复。
- **未读数**：单聊/小群可以 `HINCRBY unread:{uid} {convId} 1`；大群不要给每个成员写，改用 `conv.last_seq - user.last_read_seq` 读时计算。
- **热门榜**：`ZINCRBY hot:feed:{bucket} 1 {postId}`；时间衰减（Reddit/HN 公式）或定时重算；分桶避免单 key 热点。命令与分片细节见 [Redis 场景设计 §2](../redis/scenario-design-cookbook.md)。
- **计数不是账单**：Redis 丢了可重算；点赞去重集合在大 V 帖上可能上千万 member，要分片或布隆过滤器 + DB 唯一键兜底。

**边界/代价**：`INCR` 与 `EXPIRE` 分两条命令不原子，可能产生永不过期的计数器；用 Lua 或 `SET ... EX` 收敛。计数与内容的一致性也是最终一致，产品要接受「点赞数短暂不准」。

**实践/追问**：「点赞怎么防刷？」用户 + 设备 + IP 频控 + 唯一键；「Redis 挂了计数怎么办？」DB 聚合 + 重算 + 降级显示。

---

## 4. IM：连接、序号、投递与多端

### 4.1 分层：接入、路由、逻辑、存储

**结论**：IM 的「连接有状态」和「服务无状态」并不矛盾：**连接状态留在接入层（可重建），业务状态放在逻辑层和存储层**；路由层维护「用户 → 网关」的映射，让消息能找到连接。

**机制**：

```mermaid
flowchart TB
    C["客户端 A / B"] --> G1["接入层<br/>WebSocket 网关 1"]
    C --> G2["接入层<br/>WebSocket 网关 2"]
    G1 --> R["路由层<br/>uid → gatewayId（Redis/etcd，带 TTL）"]
    G2 --> R
    G1 --> L["逻辑层<br/>消息服务 / 会话服务 / 序号服务"]
    G2 --> L
    L --> S["存储层<br/>消息表 / 会话表 / 用户游标 / 离线收件箱"]
    L --> P["推送层<br/>APNs / FCM"]
    P --> C
```

- **接入层**：TLS 终止、鉴权、心跳、连接管理、背压、编解码；不执行业务逻辑。握手、帧、心跳细节见 [WebSocket 专题 §4~5](../network/websocket-sse-and-realtime.md)。
- **路由层**：`route:{uid} -> {gatewayId, connId, ts}`，网关注册/心跳续 TTL；用户重连换网关时覆盖路由。
- **逻辑层**：消息校验、会话成员校验、seq 分配、持久化、在线推送/离线存储、多端同步。
- **存储层**：消息按 `conv_id` 分片，用户游标按 `user_id` 分片（两个访问路径，两张表）。

**边界/代价**：网关是有状态的长连接进程，单机连接数受内存、fd、内核参数限制；滚动发布要「先摘路由、再断开、客户端抖动重连」，否则会引发重连风暴。连接状态放 Redis 不现实（每个心跳一次写），Redis 只存路由。

**实践/追问**：「网关挂了连接怎么办？」客户端重连到任意网关，路由表 TTL 过期后重建；期间消息走离线路径。「为什么不 sticky？」客户端本来就连任意网关，路由表已经解耦了连接位置。

### 4.2 消息投递：在线推、离线拉、至少一次

**结论**：IM 的可靠投递 = **持久化后 ACK + 在线推 + 离线拉 + 客户端去重 + 会话内 seq**。链路只承诺「至少一次」，业务上的「不重」由 msgId/seq 幂等实现。

**机制**：

```mermaid
sequenceDiagram
    participant A as 发送端 A
    participant G1 as 网关 1
    participant M as 消息服务
    participant DB as 消息存储
    participant RT as 路由表
    participant G2 as 网关 2
    participant B as 接收端 B
    A->>G1: send(clientMsgId, convId, body)
    G1->>M: 鉴权后转发
    M->>DB: 事务：分配 seq、插入消息（唯一键 convId+seq、convId+sender+clientMsgId）
    DB-->>M: OK(msgId, seq)
    M-->>A: server ACK(msgId, seq)
    Note over A,M: 到这一步才算“发送成功”
    M->>RT: 查 B 的路由
    alt B 在线
        RT-->>M: gateway2
        M->>G2: push(msgId, seq, body)
        G2->>B: deliver
        B-->>G2: client ACK(seq)
        G2-->>M: delivery ACK
    else B 离线
        M->>DB: 记录离线游标 / 收件箱
        M->>M: 触发 APNs/FCM 通知
    end
```

| ACK | 谁发 | 含义 | 丢了会怎样 |
| --- | --- | --- | --- |
| server ACK | 服务端 → 发送端 | 已持久化、已分配 seq | 发送端重试，服务端按 clientMsgId 去重 |
| client ACK | 接收端 → 服务端 | 设备已收到 | 服务端重推；重连按 seq 补拉 |
| read receipt | 接收端 → 服务端 | 用户已读 | 只影响未读状态，不影响消息 |

- **去重**：发送端重试用 `UNIQUE(conv_id, sender_id, client_msg_id)`；接收端重复按 `msgId`/`seq` 丢弃。
- **有序**：同会话单写者/单分区，seq 单调；客户端按 seq 排序，发现空洞先拉缺失再展示。
- **离线**：可以只存消息 + 用户 `last_delivered_seq`，上线按 seq 拉；需要独立删除、多端差异化时再写每人收件箱。
- **至少一次**：超时无法区分「没到」和「到了但 ACK 丢了」，只能重试；不要声称 exactly-once。

**公开案例**：微信后台的公开分享把消息模型描述为「存储转发」——消息先临时存储，再通知接收者，客户端主动到服务器收取；并用一套 Snapshot（账户、联系人、消息三个版本号）做统一同步，客户端带上次快照来拉差异。这印证了「持久化 + 拉取补偿」是 IM 的底座，推送只是加速。

**边界/代价**：DB 提交成功但响应丢失时，客户端重试会撞唯一键，服务端要返回已有 msgId（幂等响应），不能报错。服务端 ACK 之后进程崩溃，消息已持久化，客户端重连能拉到。

**实践/追问**：「消息丢了怎么发现？」发送端有 server ACK 但接收端长期无 delivery ACK；对账 + 端到端探测。「seq 空洞怎么办？」拉缺失区间，超时则全量同步。

### 4.3 消息序号：会话内单调，跨会话无序

**结论**：IM 只需要**会话内全序**。`seq` 是会话内单调递增整数，用来排序、去重、断点续传和算未读；全局单序号是写热点，也没有业务意义。

**机制**：

| 方案 | 机制 | 优点 | 代价 |
| --- | --- | --- | --- |
| 会话行 `last_seq + N` | 一个事务内 `UPDATE conversation SET last_seq = last_seq + N`，返回后分配 N 个 seq | 无空洞、严格单调 | 同会话串行，热点群受限 |
| Redis `INCR` | `INCR conv:seq:{id}` | 快 | Redis 丢数据可能回退/重复，需 DB 唯一键兜底 |
| 号段批量 | 一次取 1000 个 seq 缓存在逻辑层 | 降 DB 压力 | 进程崩溃产生空洞 |
| Snowflake 当 seq | 时间戳 + 机器位 | 全局唯一 | 不保证会话内连续，时钟回拨有风险 |

**推荐**：`msgId` 用 Snowflake/号段（全局唯一、趋势递增），`seq` 用「会话行 + 批量 N 个 + 同事务提交」，主键/唯一约束 `(conv_id, seq)` 做最后防线。同一会话路由到同一逻辑分片（按 `convId` hash），天然串行；跨会话并行。

**边界/代价**：批量分配如果先取号后提交，进程崩溃会留下空洞；客户端用「连续区间」判断丢消息时会误判。解法是**号段与事务绑定**（提交成功才分配可见 seq），或者接受空洞并用「拉取区间 + 重试后确认」而不是严格 `seq+1` 判断。

**实践/追问**：「seq 能当消息 ID 吗？」会话内可以，全局不行；msgId 要跨会话唯一，供客户端引用和幂等。「群消息 seq 热点怎么办？」单群限流、批量提交、按 convId 分片；万人群本身就该读扩散。

### 4.4 多端同步：一个用户，多个设备游标

**结论**：不要给每个设备建一份收件箱（写放大 × 设备数）。消息只存一份，**每个设备维护自己的 `lastSyncSeq` 和 `lastReadSeq`**，服务端按游标补拉。

**机制**：

- **登录同步**：设备上报每会话 `lastSyncSeq`，服务端返回 `seq > lastSyncSeq` 的消息（限制条数）；超出窗口返回最近 N 条 + 会话快照。
- **已读同步**：任一端已读 → 上报 `lastReadSeq` → 服务端取 max → 通过控制消息推给同用户其他在线设备；离线设备下次同步拉取。
- **未读**：服务端用 `conv.last_seq - user.last_read_seq`，不依赖客户端本地计数。
- **撤回/编辑**：控制消息（`recall(msgId)`、`edit(msgId, version, body)`）与普通消息共用 seq 通道，保证顺序；客户端按 `(msgId, version)` 幂等应用；离线超过 tombstone 保留期则全量同步会话状态。
- **多端去重**：同一 msgId 只渲染一次；自己发送的消息在其他端显示为已发送。

**边界/代价**：设备数增长会让已读广播变成 O(设备数)；限制同时在线设备数，离线设备只做下次同步，不做实时推送。

**实践/追问**：「已读回执要可靠吗？」不重要，最终一致即可。「撤回后离线用户还能看到吗？」看保留策略，超期只能显示「消息已撤回」占位。

### 4.5 群聊：小群写扩散，大群读扩散

**结论**：群聊只有两种存储模型：**写扩散**（每条消息给每个成员写一份索引）和**读扩散**（消息存一份，成员按 seq 拉）。分界线是群规模与消息频率，不是先进或落后。

**机制**：

| 维度 | 写扩散（小群） | 读扩散（大群） |
| --- | --- | --- |
| 存储 | 消息实体 1 份 + 每人索引 1 份 | 消息实体 1 份 |
| 写成本 | O(成员数) | O(1) |
| 读成本 | 读自己收件箱 O(log N+M) | 按 seq 拉 O(log N+M) + 成员校验 |
| 删除/撤回 | 每人索引都要改 | 改一份 |
| 未读 | 每人计数 | `last_seq - last_read_seq` |
| 典型 | 数百人以内 | 千人/万人群、频道 |

- **小群写扩散**的好处是与单聊共用「收件箱 + 同步协议」，实现简单；坏处是成员多时写放大。
- **大群读扩散**：消息按 `convId` 分片存储；在线成员通过「群 ID → 网关」的 pub/sub 广播，网关只推给本地在线成员；离线成员上线按 seq 拉。
- **成员变更**：入群记录 `joinSeq`，默认只看入群后的消息（或回填最近 N 条）；退群记录 `leaveSeq`；成员列表用版本号 + 快照，避免每条消息都查全量成员。
- **@提醒**：写入时解析 mention 列表，单独存 mention 索引；@我 的消息优先推送 + 未读红点；@所有人 要限权 + 频控。
- **限流**：每群发送 QPS、每人发送频率、慢速模式；大群广播按网关卡分批，避免一次性打爆。
- **万人群取舍**：读扩散 + 在线广播 + 成员分片；历史按 seq 分页；成员关系缓存；不在消息路径上遍历全量成员。

**边界/代价**：读扩散下每条消息都要校验成员 → 缓存成员关系 + 版本号，成员变更时失效；写扩散下成员十万 → 不可行。群人数上限是产品约束，设计要围绕这个约束做取舍，而不是假设无限扩张。

**实践/追问**：「微信群为什么可以写扩散？」公开资料里的群人数长期有上限（数百人量级），写放大有界，且能复用单聊同步链路——这是规模假设，不是普适结论。「大群怎么保证消息不丢？」消息先持久化，在线推失败走离线拉，客户端按 seq 补。

### 4.6 Presence：心跳 + TTL + 订阅

**结论**：在线状态是一个**带 TTL 的缓存事实**，不是强一致状态；它的价值是「大概率正确」，误判可以由消息投递的在线/离线分支自愈。

**机制**：

- **心跳**：客户端每 30s ping；网关刷新 `SET presence:{uid} {gatewayId} EX 90`；TTL 取心跳的 2~3 倍，容忍丢一两次。
- **状态存储**：Redis string/hash，按 uid 分片；只存「在线 + 网关」，不存历史。
- **订阅**：打开通讯录/会话时批量 `MGET`（拉）；只对「正在看会话」的客户端订阅状态变化（推）；变化批量、去抖（1~5s 合并）后推送，不给所有好友广播每次上下线。
- **风暴治理**：心跳不直接打 Redis（网关本地聚合，按秒批量刷新）；状态变化去抖；订阅按「关注关系 + 在线」过滤；跨机房只同步「本机房有订阅者」的用户。
- **规模**：按 6.2 的 2000 万峰值在线算，每 30s 一次心跳 ≈ 67 万次/s；每次都写 Redis 也会打爆。网关内存维护 + 定期批量续 TTL（如每 60s），或只对活跃会话维护。

**边界/代价**：移动端网络切换、后台被杀 → 假在线；TTL 到期 → 假离线；都只能最终一致。**不要用 Presence 做计费、风控或强一致判断**。

**实践/追问**：「好友上线要立刻通知吗？」除非产品强需求，否则用拉 + 会话内推；「Presence 能保证准确吗？」不能，也不值得为它付强一致的代价。

### 4.7 消息存储：三张表 + 两个分片键

**结论**：消息系统的最小模型是 **conversation（会话）/ message（消息）/ user_conv_state（用户游标）**。消息按 `conv_id` 分片（同会话连续读），游标按 `user_id` 分片（登录时一次拉全），两个访问路径必须分别建表。

**机制**：

```sql
CREATE TABLE conversation (
  conv_id      BIGINT PRIMARY KEY,
  type         TINYINT NOT NULL,          -- 1 单聊，2 群聊
  last_seq     BIGINT NOT NULL DEFAULT 0,
  last_msg_id  BIGINT,
  member_count INT NOT NULL DEFAULT 0,
  updated_at   BIGINT NOT NULL
) PARTITION BY HASH(conv_id) PARTITIONS 1024;

CREATE TABLE message (
  msg_id        BIGINT NOT NULL,           -- Snowflake/号段，全局唯一
  conv_id       BIGINT NOT NULL,
  seq           BIGINT NOT NULL,           -- 会话内单调
  sender_id     BIGINT NOT NULL,
  client_msg_id VARCHAR(64) NOT NULL,
  type          TINYINT NOT NULL,
  body          MEDIUMBLOB,                -- 大对象存对象存储，这里存引用
  created_at    BIGINT NOT NULL,
  status        TINYINT NOT NULL,          -- 正常/撤回
  PRIMARY KEY (conv_id, seq),              -- 会话内按 seq 连续读
  UNIQUE KEY uk_msg (msg_id, conv_id),     -- 全局唯一；含分片键才能用于分区表
  UNIQUE KEY uk_conv_sender_client (conv_id, sender_id, client_msg_id),
  KEY idx_conv_created (conv_id, created_at)
) PARTITION BY HASH(conv_id) PARTITIONS 1024;

CREATE TABLE user_conv_state (
  user_id            BIGINT NOT NULL,
  conv_id            BIGINT NOT NULL,
  last_delivered_seq BIGINT NOT NULL DEFAULT 0,
  last_read_seq      BIGINT NOT NULL DEFAULT 0,
  updated_at         BIGINT NOT NULL,
  PRIMARY KEY (user_id, conv_id)
) PARTITION BY HASH(user_id) PARTITIONS 1024;
```

- `PRIMARY KEY (conv_id, seq)` 保证会话内唯一有序；`UNIQUE(conv_id, sender_id, client_msg_id)` 保证发送幂等，且**唯一键包含分片键**，分库分表下可用；`UNIQUE(msg_id, conv_id)` 让全局消息 ID 也能定位。
- `user_conv_state` 按 `user_id` 分片，登录时一次取所有会话游标；消息表按 `conv_id` 分片，进会话时 `WHERE conv_id=? AND seq>?` 范围扫描。
- **消息 ID**：Snowflake/号段，全局唯一、趋势递增；不要用 UUIDv4 当聚簇主键。详见 [分布式 ID](../distributed-systems/distributed-id-generation.md)。
- **大消息体**：图片/视频/文件存对象存储，消息表存 URL + 元数据，避免行过大。
- **冷热与副本**：最近 30 天热库（SSD，默认 3 副本），更早按 `(conv_id, seq)` 范围归档到冷存储（可降副本或纠删码）；历史查询走归档，不扫热表。
- **合规**：保留期限、法务冻结、按用户/消息删除、审计；逻辑删除 + 异步物理删除。
- **跨分片写**：消息插入在 conv 分片，用户游标在 user 分片，两者不在一个事务里；游标是「已送达/已读」的提示，允许异步 upsert，登录时以消息表的 seq 为准做校正，不能把游标当唯一真相。

**边界/代价**：跨会话搜索（「搜消息」）不在消息表做，走搜索集群（见 [搜索与 LBS](search-lbs-and-content-systems.md)）；全局计数不要 `COUNT(*)`；分片后跨会话事务不存在，也不需要。

**实践/追问**：「为什么不用 Redis 存全部消息？」成本和持久化都不合适；Redis 只做最近消息缓存/在线队列。「消息表怎么分页？」按 seq 游标，不按时间 offset。

---

## 5. 通知中心：事件、模板、渠道与触达

### 5.1 抽象：事件 → 模板 → 渠道 → 回执

**结论**：通知系统是**事件驱动的多渠道路由器**：业务只发「事件」，通知服务负责「发给谁、走哪个渠道、什么时候发、发几次、是否打扰」，并把结果回执给业务。

**机制**：

```mermaid
flowchart LR
    A["业务事件<br/>order.paid / comment.reply / security.login"] --> B["接入与校验<br/>eventId、幂等键、优先级"]
    B --> C["规则与偏好<br/>去重 / 频控 / 免打扰 / 渠道选择"]
    C --> D["模板渲染<br/>locale、变量、版本"]
    D --> E["渠道路由<br/>Push / SMS / Email / 站内信 / IM 机器人"]
    E --> F["第三方通道<br/>APNs / FCM / 短信网关 / SMTP"]
    F --> G["回执<br/>accepted / delivered / opened / failed"]
    G --> H["重试 / 降级 / 死信 / 分析"]
    H -.-> C
```

- **事件契约**：`eventId`（幂等）、`type`、`recipient`、`payload`、`occurredAt`、`priority`、`dedupeKey`。
- **模板**：`templateId + version + locale（多语言）+ channel`；变量 schema 校验；服务端渲染，客户端不拼文案；缺变量就拒绝发送，而不是发半成品；模板版本化，改文案不影响已排队的任务。
- **渠道对照**：

| 渠道 | 触达 | 成本 | 延迟 | 可靠性 | 适用 |
| --- | --- | --- | --- | --- | --- |
| 站内信 | 打开 App 才看到 | 低 | 即时 | 高（自有） | 所有事件 |
| Push | 系统通知栏 | 极低 | 秒级 | 尽力而为 | 时效性 |
| SMS | 最强 | 高 | 秒级~分钟 | 较高 | OTP/安全/高价值 |
| Email | 中 | 低 | 分钟 | 中 | 账单/营销 |
| IM 机器人 | 取决于 IM | 低 | 秒级 | 中 | 内部告警/协作 |

**边界/代价**：渠道越多，一致性越难；「发送成功」不等于「用户看到」；回执有延迟和缺失。业务直接调 APNs 会导致每个业务重复造轮子、互相打扰、无法统一审计。

**实践/追问**：「为什么要有通知中心？」统一去重、频控、模板、降级、审计；业务只关心事件语义。「事务性和营销怎么分？」两条链路、两套配额、两套合规策略。

### 5.2 去重、频控与优先级

**结论**：通知的第一原则是**少打扰**：去重解决「同一事件重复发」，频控解决「同类事件发太多」，优先级解决「重要通知被营销挤掉」。

**机制**：

- **去重**：`SET notif:dedupe:{dedupeKey} 1 NX EX 86400`；dedupeKey 来自业务（eventId 或 `userId + type + businessId`），不能用随机数；重复事件直接丢弃。
- **频控**：多维计数（全局/事件类型/发送方/渠道），Redis `INCR` + `EXPIRE` 或 Lua 一次检查多个窗口；超限丢弃、合并或降级到站内信。

```lua
-- KEYS：计数 key 列表；ARGV：各自上限；返回 1 放行，0 拒绝
for i = 1, #KEYS do
  local n = tonumber(redis.call('GET', KEYS[i]) or '0')
  if n >= tonumber(ARGV[i]) then return 0 end
end
for i = 1, #KEYS do
  redis.call('INCR', KEYS[i])
  if redis.call('TTL', KEYS[i]) < 0 then
    redis.call('EXPIRE', KEYS[i], 86400)
  end
end
return 1
```

- **优先级**：事务性（OTP、安全、支付结果）> 关系型（评论/私信）> 营销。高优先级独立队列/线程池，避免被营销积压；低优先级合并成摘要（digest）。
- **延迟任务**：「注册 24 小时未下单」用 ZSET `score=dueAt`，轮询 `ZRANGEBYSCORE ... LIMIT` + Lua 原子领取；或用外部调度器 + Kafka 分级延迟 topic（Kafka 本身不原生支持任意延迟）。细节见 [Redis 场景设计 §4](../redis/scenario-design-cookbook.md)。
- **免打扰**：用户时区、静默时段、勿扰模式；事务性可豁免（合规要求），营销必须遵守。

**边界/代价**：频控太严会漏重要通知，太松会让用户关闭通知权限——后者是不可逆损失。按事件分级，不要一刀切。

**实践/追问**：「频控计数 Redis 挂了怎么办？」本地兜底限流 + 只发事务性。「用户关了 Push 怎么办？」站内信必达，邮件/短信按合规与用户同意决定。

### 5.3 可靠触达：重试、降级与第三方边界

**结论**：Push 是**尽力而为**，不是可靠通道；可靠触达靠「持久化任务 + 重试 + 回执 + 降级」，并且要接受「有些用户就是触达不到」。

**机制**：

- **任务持久化**：通知任务先落库（pending），再投递；worker 领取、发送、更新状态；进程崩溃可恢复。
- **重试**：指数退避 + 抖动；按渠道设最大次数（Push 3~5 次，SMS 2~3 次）；区分可重试（5xx/超时/限流）与不可重试（token 失效/参数错误）；失败进死信 + 告警。
- **APNs/FCM**：
  - token 失效（APNs 410 / FCM UNREGISTERED）→ 删除 token，标记设备失效。
  - `apns-collapse-id` / FCM collapse key → 同一主题的新通知替换旧的，避免通知栏堆积。
  - `apns-priority` 10（立即）/ 5（省电）；`apns-expiration` 0 表示不存储、过期即丢。
  - 传输成功只代表 APNs/FCM 接收，不保证设备展示；真正的「送达」要靠客户端回执/埋点。
- **降级**：Push 失败/未回执 → 站内信（可持久化、可回看）→ 只有高优先级事件才转 SMS；SMS 成本高，必须限流 + 预算 + 只对 OTP/安全/支付。
- **第三方限流**：按 app/通道的 QPS 配额做令牌桶；429 要遵守 `Retry-After`；批量发送打散，避免整点洪峰。
- **合规**：营销与事务性分开；营销要 opt-in、退订链接、静默时段；事务性（OTP、安全告警、账单）通常可豁免营销退订，但仍要遵守当地法规；保留发送记录用于审计。

**边界/代价**：「Push 失败转短信」不是默认策略——成本可能放大 10~100 倍，短信通道也会限流；只在「不送达会造成直接资损/安全风险」时使用，并设预算上限。

**实践/追问**：「怎么衡量触达率？」发送成功率、provider accepted、设备回执率、打开率分层看；「通知轰炸怎么止血？」全局开关 + 单用户限流 + 去重 + 摘要，先止血再修根因。

### 5.4 防轰炸设计：四层防线

**结论**：通知事故的根因通常不是单条逻辑，而是**循环、重试、批量任务叠加**；防线是「入口限流 + 用户级配额 + 内容折叠 + 全局熔断」四层。

**机制**：

| 层 | 机制 | 作用 |
| --- | --- | --- |
| 入口 | 每业务每秒发送上限、异常检测 | 防止 bug 循环 |
| 用户 | 每用户每天/每小时上限、免打扰 | 防止单用户被打扰 |
| 内容 | collapse/thread 合并、摘要 | 减少通知条数 |
| 全局 | kill switch、按渠道熔断 | 事故时一键止血 |

**监控**：发送量突增、单用户发送量 P99、失败率、退订率、通知权限关闭率；异常自动降级到「只发事务性」。

**边界/代价**：熔断会漏发营销通知，但比用户卸载好；止血开关要能按业务/渠道/地区粒度关闭，不要只有一个总开关。

**实践/追问**：「怎么演练？」用故障注入把单用户发送量放大 100 倍，验证配额、去重和 kill switch 是否按预期生效；「谁有权关？」值班与业务 owner 双人确认，避免误伤事务性通知。

---

## 6. 横切：风控、容量与失败路径

### 6.1 反垃圾与风控（简版）

**结论**：社交/IM/通知的风控重点是**频率、内容、身份**三件事，且要在写路径前置，不能等发出去再删。

- **频率**：发帖/评论/关注/私信/通知的滑动窗口限流；新账号更严。
- **内容**：文本关键词/模型、图片哈希/OCR、链接信誉；命中 → 拦截/审核队列/降权。
- **身份**：设备指纹、IP/ASN、账号年龄、行为序列；批量注册/养号识别。
- **通知侧**：营销模板审核、变量注入（防钓鱼链接）、发送方白名单。

越权、注入、租户隔离见 [多租户与安全](multi-tenancy-security-and-cost.md)；限流算法与过载保护见 [高并发设计](high-concurrency-design-patterns.md)。

### 6.2 容量估算：1 亿 DAU

**结论**：先假设，再算数量级；所有数字都是用来发现瓶颈的，不是精确预测。

| 系统 | 假设 | 均值 | 峰值（5×） | 结论 |
| --- | --- | --- | --- | --- |
| Feed 发帖 | 10% DAU/日发帖 | 116 帖/s | 580 帖/s | 写入不大，扇出才是大头 |
| Feed 扇出 | 平均 200 粉 | 2.3 万次/s | 11.6 万次/s | 按粉丝分片并行 + 检查点 |
| Feed 读 | 每人 20 次刷新/日 | 2.3 万次/s | 11.6 万次/s | Redis 单次 ZSET 读，可缓存 |
| Feed 存储 | 20% 活跃用户建 inbox，800 条 × 100B ≈ 80KB/人（含 Redis 开销） | — | — | 2000 万活跃 ≈ 1.6TB，×2 副本 ≈ 3.2TB；全量 1 亿 ≈ 8TB，×2 副本 ≈ 16TB |
| IM 连接 | 峰值在线 20% DAU | 2000 万连接 | — | 单网关 100 万连接 → 20 台 + 2× 余量 = 40 台 |
| IM 消息 | 50 条/人/日 | 5.8 万/s | 29 万/s | 按 convId 分片，单会话串行 |
| IM 存储 | 300B/条（含元数据），热存 30 天 | 1.5TB/日 | — | 30 天约 45TB，压缩 3× ≈ 15TB；三副本 ≈ 45TB |
| 通知 | 5 条/人/日 | 5.8k/s | 3 万/s | 第三方配额是瓶颈；Redis 去重/频控约 10 万 ops/s |
| SMS | 1% 通知走短信 | 58 条/s | — | 按单价和预算设硬上限 |

> 大型 IM 网关的公开量级在百万连接/台：WhatsApp 官方博客在 2012 年公开过单台 FreeBSD 服务器 200 万+ TCP 连接（见参考资料）；但生产上通常主动降低密度，避免单机故障引发百万级重连，所以按 100 万/台估算并留 2× 余量。
>
> 口径：inbox 按条数（800 条）定容，不按天数；100B/条已含 Redis 开销。Feed inbox 是可重建的读优化数据，按 2 副本规划（上表已乘 2）；帖子、关系、IM 消息等真相数据默认 3 副本（上表 IM 已按 3 副本计）。

完整的估算方法与性能基线见 [容量估算与性能基线](capacity-estimation-and-performance-baseline.md)。

### 6.3 失败路径清单

**结论**：每个机制都要回答「失败时用户看到什么、系统怎么自愈、值班怎么发现」。下表是上线前必须逐项演练的清单。

| 失败 | 典型原因 | 检测 | 兜底 |
| --- | --- | --- | --- |
| 消息丢失 | DB 未提交就 ACK、Redis 丢数据、离线队列丢 | 发送 vs 送达对账、seq 空洞、端到端探测 | 从消息表重推、客户端补拉、重建 inbox |
| 消息重复 | 重试、ACK 丢失、重复消费 | 唯一键冲突率、客户端去重计数 | 业务幂等键 + 客户端按 msgId 去重 |
| 消息乱序 | 多写者、并发扇出、重试 | seq 逆序/空洞监控 | 单会话串行 + 客户端重排缓冲 |
| 消息延迟 | 扇出积压、推送积压、第三方慢 | 队列 lag、端到端 P99 | 优先级队列、降级为拉、扩容 |
| 扇出失败 | 部分粉丝没收到、worker 崩溃 | 进度 vs 粉丝数、读时缺失率 | 检查点续跑、读时合并、重建 timeline |
| 连接风暴 | 网关重启、网络抖动、DNS 切流 | 握手 QPS、SYN backlog、重连率 | 抖动退避、连接限流、优雅下线、多网关分散 |
| 通知轰炸 | bug 循环、重试风暴、批量任务 | 单用户发送量、总量突增、退订率 | kill switch、用户级限流、去重、摘要 |

**实践/追问**：「先修哪一个？」先止血（限流/熔断/开关），再定位根因；「怎么证明修好了？」用对账指标和端到端探测，不是看单条日志。

### 6.4 可观测性

- **Feed**：发帖→可见延迟 P50/P99、扇出队列 lag、inbox 命中率、重建次数、空 timeline 率。
- **IM**：连接数、握手成功率、心跳延迟、send→delivery ACK 的端到端延迟、seq 空洞率、重推率、离线拉取量。
- **通知**：各渠道发送/成功/失败/回执、单用户发送量 P99、退订率、通知权限关闭率、模板渲染失败率。
- **通用**：`eventId`/`msgId`/`postId` 贯穿全链路 trace；对账任务；告警阈值。

---

## 7. 高频追问集

**Q1：Feed 推模式和拉模式怎么选？**
看四个数：粉丝数分布、读写比、扇出延迟目标、存储预算。粉丝少、读多写少、要求低延迟 → 推；大 V、冷用户、写极频繁 → 拉；生产几乎都是混合：普通作者推，大 V 只写发件箱、读时合并，冷用户按需重建。

**Q2：大 V 发一条帖子，写放大怎么算？**
`写次数 = 粉丝数`。1000 万粉就是 1000 万次 inbox 写；按每批 1000 条 pipeline、单批 1ms 估算，单 worker 约 100 万次/s，仍需多个 worker 并行。结论：大 V 不能同步扇出，只写发件箱 + 读时合并，最多推在线活跃粉丝。

**Q3：扇出一半失败了怎么办？**
扇出是至少一次的异步流水线：发件箱 + 队列 + 按 follower 分片保存进度 + 幂等 ZADD。失败重试从检查点续跑；部分粉丝长期缺失靠对账和读时兜底（混合模式合并大 V 发件箱/最近关注）补齐。不要回滚帖子，帖子是事实。

**Q4：Feed 的 inbox 为什么用 ZSET，不用 List？**
ZSET 同时满足按分排序（score）、按 member 去重、按 rank 截断、按 score 范围翻页；List 只能头尾插入和按 index 取，深分页和去重要自己维护。游标用 `(score, member)` 或唯一 score 编码，避免 `OFFSET` 漂移。

**Q5：IM 怎么做到不丢、不重、不乱？**
不丢：持久化后 server ACK，在线推 + 离线拉，客户端按 seq 补；不重：发送端 `clientMsgId` 唯一键、接收端 msgId 去重；不乱：同会话单写者/单分片 + 会话内 seq，客户端重排缓冲。链路是「至少一次 + 幂等」，不是 exactly-once。

**Q6：会话 seq 怎么生成？热点怎么办？**
推荐会话行批量分配：一个事务里 `last_seq += N`，提交后分配 N 个 seq，`(conv_id, seq)` 的主键/唯一约束兜底；同会话串行是语义要求。大群热点用批量提交 + 单群限流，或改用读扩散；不要用全局单序号。

**Q7：多端同步和已读怎么设计？**
消息只存一份；每个设备维护 `lastSyncSeq` 和 `lastReadSeq`；登录按游标补拉，超出窗口给最近 N 条 + 快照；已读取 max 后通过控制消息推给同用户其他在线设备；撤回/编辑也走 seq 通道，按 `(msgId, version)` 幂等应用。

**Q8：万人群怎么设计？**
读扩散：消息存一份，按 convId 分片；在线成员通过「群 ID → 网关」pub/sub 广播，网关只推本地在线者；离线按 seq 拉；成员关系缓存 + 版本号；@ 单独索引；发送限流、慢速模式；历史按 seq 分页。写扩散在万人规模不可行。

**Q9：Presence 为什么天然最终一致？怎么治风暴？**
它只是带 TTL 的缓存事实：心跳丢一次、TTL 到期、网络切换都会误判；误判由在线推/离线拉的分支自愈。风暴治理：网关本地聚合心跳、批量续 TTL、状态变化去抖、只对「正在看会话」的客户端推送、按关注关系过滤。

**Q10：通知怎么防轰炸、怎么做降级？**
四层：入口按业务限流、用户级日/时配额、内容 collapse/摘要、全局 kill switch。降级顺序：Push → 站内信 → 仅高优先级转 SMS；SMS 要预算和限流。先止血再修根因，监控单用户发送量 P99 和退订率。

**Q11：1 亿 DAU 的瓶颈分别在哪？**
Feed 在扇出写（粉丝数放大）和 inbox 内存；IM 在连接数（网关数量、重连风暴）和消息存储（按天增长）；通知在第三方通道配额和用户打扰。三者扩容手段不同：Feed 分片 + 冷热分层，IM 加网关 + 分片存储，通知加队列 + 配额 + 降级。

---

## 8. 参考资料

**论文与公开分享**

- Bronson et al., *TAO: Facebook's Distributed Data Store for the Social Graph*, USENIX ATC 2013（object/association 模型、固定查询集；摘要给出数千台机器、数 PB、每秒十亿级读与百万级写）：<https://www.usenix.org/conference/atc13/technical-sessions/presentation/bronson>
- Raffi Krikorian, *Timelines at Scale*, QCon 2013（Twitter 的推拉混合、30 万读/秒 vs 6000 写/秒、home timeline 800 条、5 秒扇出目标）：<https://www.infoq.com/presentations/Twitter-Timeline-Scalability/>
- High Scalability 对上述演讲的详细纪要（含 20K 粉丝 = 20K 次插入、活跃用户 30 天、reconstruction）：<https://highscalability.com/the-architecture-twitter-uses-to-deal-with-150m-active-users/>
- WhatsApp 官方博客, *1 million is so 2011*（2012-01-06，单台 FreeBSD + Erlang 服务器 200 万+ TCP 连接，含机器配置）：<https://blog.whatsapp.com/1-million-is-so-2011>
- 微信团队公开分享整理, *从 0 到 1：微信后台系统的演进之路*（三层架构、存储转发消息模型、Snapshot 同步协议）：<https://cloud.tencent.cn/developer/article/2232218>
- InfoQ, *微信朋友圈技术之道：三个人的后台团队与每日十亿的发布量*（2015-12-30，发布/相册/评论/时间线四张表、写扩散流程；截至 2015 年 7 月，日发表量（包括赞和评论）10 亿+、浏览 100 亿+）：<https://www.infoq.cn/article/three-people-background-team-and-billions-daily-release>

**官方文档**

- Redis ZSET 命令：`ZADD`（O(log N)/元素、score 为 64 位 double、2^53 精确整数、同分按字典序）<https://redis.io/docs/latest/commands/zadd/>；`ZRANGE`（O(log N+M)、REV/BYSCORE/LIMIT）<https://redis.io/docs/latest/commands/zrange/>；`ZREVRANGEBYSCORE` <https://redis.io/docs/latest/commands/zrevrangebyscore/>；`ZREMRANGEBYRANK` <https://redis.io/docs/latest/commands/zremrangebyrank/>；`ZCOUNT` <https://redis.io/docs/latest/commands/zcount/>
- Redis 有序集合数据类型总览：<https://redis.io/docs/latest/develop/data-types/sorted-sets/>
- APNs 发送请求与请求头（`apns-priority`、`apns-expiration`、`apns-collapse-id`）：<https://developer.apple.com/documentation/usernotifications/sending-notification-requests-to-apns>
- Firebase Cloud Messaging 文档（消息优先级、TTL、collapse key、投递语义）：<https://firebase.google.com/docs/cloud-messaging>
- Kafka 文档（分区内有序、消费组、至少一次）：<https://kafka.apache.org/documentation/>
- RFC 6455（WebSocket 协议）：<https://www.rfc-editor.org/rfc/rfc6455>

> 核验说明：TAO 的规模数字取自论文摘要；Twitter 的数字取自公开演讲及其纪要；WhatsApp 的连接数取自官方博客；微信的三层架构、存储转发与朋友圈写扩散取自上述公开分享。本文没有引用任何未公开的内部实现，公司案例只作为公开佐证，不作为唯一论据——架构结论都落在可复现的计算和公开机制上。

**站内专题**

- 同主题：[系统设计总结](summary.md)、[面试方法论与需求澄清](interview-framework-and-requirement-clarification.md)、[容量估算与性能基线](capacity-estimation-and-performance-baseline.md)、[高可用与多活](high-availability-and-multi-region-architecture.md)、[数据建模与存储选型](data-modeling-and-storage-selection.md)、[高并发设计](high-concurrency-design-patterns.md)、[搜索与 LBS](search-lbs-and-content-systems.md)、[多租户与安全](multi-tenancy-security-and-cost.md)
- 跨主题：[Redis 总结](../redis/summary.md)、[Redis 场景设计](../redis/scenario-design-cookbook.md)、[Kafka 总结](../kafka/summary.md)、[Kafka 消费者与重平衡](../kafka/consumer-and-rebalance.md)、[Kafka 可靠性工程](../kafka/reliability-and-backlog.md)、[WebSocket、SSE 与实时通信](../network/websocket-sse-and-realtime.md)、[幂等与去重](../distributed-systems/idempotency-and-dedup.md)、[时钟与顺序](../distributed-systems/clocks-and-ordering.md)、[分布式 ID](../distributed-systems/distributed-id-generation.md)

---

## 附：一页速记

1. **一个骨架**：写模型 → 扇出/路由 → 收件箱 → 触达 → 回执；Feed、IM、通知只是扇出粒度和通道不同。
2. **关系存储**：following 按 `user_id` 分片、followers 按 `followee_id` 分片，双写换两个方向单分片查询；大 V 粉丝列表用 `(created_at, id)` 复合游标，禁用 offset。
3. **TAO**：object + association + 固定查询（assoc_range/assoc_count）+ 多层缓存；不是通用图数据库。
4. **Feed 三模型**：推 = 写放大换读极快（ZSET O(log N+M)，M=20 时近似 O(1)）；拉 = 读放大换写 O(1)；混合 = 普通推、大 V 拉、冷用户重建。
5. **扇出放大**：写次数 = 粉丝数；1000 万粉一条 = 1000 万次写；必须异步、分批、只推活跃、读时合并。
6. **扇出不是事务**：发件箱 + 队列 + 进度检查点 + 幂等 ZADD + 读时兜底；部分成功可接受，最终一致。
7. **inbox**：ZSET `score=排序分, member=feedId`；`ZADD` O(log N)/元素、`ZREVRANGEBYSCORE` O(log N+M)、`ZREMRANGEBYRANK` 截断；游标用 `(score, member)`，不要 offset。
8. **Feed 排序**：候选集 + 粗排 + 精排 + 重排；插入新帖会让 offset 漂移，用游标或排序快照。
9. **IM 分层**：接入（长连接）/ 路由（uid→gateway）/ 逻辑（seq、会话）/ 存储（消息按 convId、游标按 uid）；连接可重建，业务状态不在网关。
10. **IM 投递**：持久化后 ACK + 在线推 + 离线拉 + clientMsgId/msgId 去重 + 会话内 seq；至少一次 + 幂等，不是 exactly-once。
11. **IM 存储**：conversation / message / user_conv_state 三张表；主键 `(conv_id, seq)` + `UNIQUE(conv_id, sender_id, client_msg_id)`；消息按 convId 分片，游标按 userId 分片。
12. **群聊**：小群写扩散（复用单聊同步），大群读扩散（消息一份 + seq 拉 + 网关卡广播）；万人群别遍历成员。
13. **Presence**：心跳 + Redis TTL + 拉/订阅；网关本地聚合、去抖、只推在看会话的人；天然最终一致。
14. **通知**：事件 → 模板 → 渠道 → 回执；去重 dedupeKey、频控多维计数、优先级分队列、延迟任务 ZSET。
15. **触达**：Push 尽力而为；APNs/FCM 的 collapse/priority/expiration 要用；Push 失败先站内信，SMS 只给高价值事件；营销与事务性分链路。
16. **失败清单**：丢失、重复、乱序、延迟、扇出失败、连接风暴、通知轰炸——每项都要有检测指标和兜底动作。
17. **容量**：Feed 瓶颈在扇出写与 inbox 内存；IM 在连接数与消息存储；通知在第三方配额与用户打扰。

**一句话**
> 这三类系统的架构选择，本质上是在回答同一个问题：**你愿意把成本付在写的时候、读的时候，还是打扰用户的时候**；而可靠性从来不靠「不失败」，靠的是失败之后还能补回来。

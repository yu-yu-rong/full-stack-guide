# 过期删除与内存淘汰：惰性/定期删除、八种淘汰策略、近似 LRU 与 LFU

> 一句话概括：Redis 用「惰性删除 + 定期抽样」回答"过期的 key 什么时候真正消失"，用「内存超限后的近似 LRU/LFU 淘汰」回答"内存不够时牺牲谁"——这两套机制都不精确、都有代价，理解它们的边界比背命令重要得多。

预计阅读时间：大约 75 分钟

所属主题：[Redis 常见面试题总结](summary.md)

本文以 **Redis 7.4** 源码为基线：惰性删除入口为 `db.c#expireIfNeeded`，定期删除入口为 **`expire.c#activeExpireCycle`**（7.4 起从 `db.c` 迁入 `expire.c`），内存淘汰入口为 **`evict.c#performEvictions`**（7.0 起取代旧名 `freeMemoryIfNeeded`）；4.0 引入的 LFU 与 lazyfree、7.4 引入的 hash 字段级过期（HFE）会单独注明版本。源码锚点格式为 `文件名#函数名`，均已对照 redis/redis 7.4 分支核验。

---

## 0. 阅读路线

| 读者 | 建议阅读 | 关注点 |
| --- | --- | --- |
| 初级 / 会用 Redis | 第 1.1~1.3、2、3.1、5.2 节 | TTL 怎么存、过期 key 怎么删、八种策略长什么样 |
| 中级 / 日常开发 | 第 1.4、3.2~3.5、4、5.3~5.5、6、10 章 | 定期删除参数、从库行为边界、淘汰执行流程、常见误区 |
| 高级 / 准备面试 | 第 3.5、6、7、11 章全部 | 近似 LRU 的候选池、LFU 公式与数值、源码级追问 |
| 资深 / 做技术选型 | 第 5、8、9 章全部 | 策略选型、activedefrag、过期风暴与淘汰抖动的排查 |

目录：

1. 过期数据怎么存：expires 字典与 7.4 字段级过期
2. 惰性删除：expireIfNeeded
3. 定期删除：activeExpireCycle
4. 从节点与过期的关系
5. 内存淘汰：maxmemory 与八种策略
6. 近似 LRU：候选池与 24bit 时钟
7. LFU：对数计数与衰减
8. 主动碎片整理 activedefrag
9. 排查与实践：过期风暴、淘汰抖动与监控
10. 常见误区清单
11. 高频追问集
12. 参考资料

---

## 1. 过期数据怎么存：expires 字典与 7.4 字段级过期

### 1.1 结论

**过期的 key 和普通 key 存在同一个主字典 `db->keys` 里，"什么时候过期"单独存在另一个字典 `db->expires` 里**：value 是毫秒精度的**绝对到期时间戳**。没有定时器、没有回调队列，过期信息只是一条可以随时比较的数字。

### 1.2 机制：redisDb 的三个关键字段

`server.h#redisDb`（7.4）：

```c
typedef struct redisDb {
    kvstore *keys;      /* The keyspace for this DB */
    kvstore *expires;   /* Timeout of keys with a timeout set */
    ebuckets hexpires;  /* Hash expiration DS. Single TTL per hash (of next min field to expire) */
    ...
    long long avg_ttl;            /* Average TTL, just for stats */
    unsigned long expires_cursor; /* Cursor of the active expire cycle. */
    ...
} redisDb;
```

三个字段分别对应本文的三个主角：

| 字段 | 存什么 | 谁在用 |
| --- | --- | --- |
| `db->keys` | 全部 key → value | 读写路径、淘汰时的 allkeys 采样 |
| `db->expires` | 带 TTL 的 key → 毫秒绝对到期时间戳 | 惰性/定期过期、volatile-* 淘汰采样 |
| `db->hexpires` | 带字段 TTL 的 hash 对象（按"下一个最早过期字段"索引） | 7.4 字段级过期的主动过期（见 1.4） |

`db->expires` 的写入与读取逻辑在 `db.c#setExpire` / `db.c#getExpire` / `db.c#removeExpire`，两个细节值得记住：

```c
void setExpire(client *c, redisDb *db, robj *key, long long when) {
    ...
    kde = kvstoreDictFind(db->keys, slot, key->ptr);
    serverAssertWithInfo(NULL,key,kde != NULL);
    de = kvstoreDictAddRaw(db->expires, slot, dictGetKey(kde), &existing);
    if (existing) {
        dictSetSignedIntegerVal(existing, when);
    } else {
        dictSetSignedIntegerVal(de, when);
    }
    ...
}
```

- **key 的 sds 在两个字典间共享**：`db->expires` 复用主字典里的 `dictGetKey(kde)`，不复制字符串。删除过期 key 时先摘 value 再摘 expires 条目，注释明确说明 "Deleting an entry from the expires dict will not free the sds of the key, because it is shared with the main dictionary"（`db.c#dbGenericDelete`）。
- **`when` 是毫秒绝对时间戳**，且允许为负——负数在 `db.c#keyIsExpired` 里被当作"无过期"（`if (when < 0) return 0;`）。`getExpire` 查不到时返回 `-1`，这也是 `TTL` 返回 `-1` 的语义来源。

### 1.3 EXPIRE 命令族：一条换算链

四个设置 TTL 的命令最终都汇入 `expire.c#expireGenericCommand`，差别只是**基准时间**和**单位**：

| 命令 | 相对/绝对 | 单位 | basetime | 换算 |
| --- | --- | --- | --- | --- |
| `EXPIRE key seconds` | 相对 | 秒 | `mstime()` | `when = 秒 × 1000 + now` |
| `PEXPIRE key ms` | 相对 | 毫秒 | `mstime()` | `when = ms + now` |
| `EXPIREAT key ts` | 绝对 | 秒 | `0` | `when = ts × 1000` |
| `PEXPIREAT key ts` | 绝对 | 毫秒 | `0` | `when = ts` |

```c
void expireGenericCommand(client *c, long long basetime, int unit) {
    ...
    if (unit == UNIT_SECONDS) {
        if (when > LLONG_MAX / 1000 || when < LLONG_MIN / 1000) { /* 溢出检查 */ }
        when *= 1000;
    }
    ...
    when += basetime;
    if (lookupKeyWrite(c->db,key) == NULL) { addReply(c,shared.czero); return; }
    ... /* NX/XX/GT/LT 选项检查 current_expire */
    if (checkAlreadyExpired(when)) {
        /* 时间戳已过：主库上直接删 key，并改写为 DEL/UNLINK 传播 */
        ...
    } else {
        setExpire(c,c->db,key,when);
        addReply(c,shared.cone);
        /* Propagate as PEXPIREAT ...（传播时改写为绝对时间形式） */
    }
}
```

四个要点：

1. **EXPIRE 是覆盖式语义**：再次 `EXPIRE key 60` 会把到期时刻重置为"现在 + 60 秒"，不是累加。想表达"仅当没有 TTL 时才设置"，用 7.0 加入的选项：`NX`（仅无 TTL）、`XX`（仅有 TTL）、`GT`（仅新时刻更大）、`LT`（仅新时刻更小）。选项冲突组合（NX+XX、GT+LT 等）直接报错（`expire.c#parseExtendedExpireArgumentsOrReply`）。
2. **GT/LT 对"无 TTL"的处理**：源码把 `current_expire == -1` 视为无限 TTL——所以 `GT` 对永久 key 必然失败，`LT` 对永久 key 必然成功（注释原文 "we consider it as infinite TTL"）。
3. **设置已过期的时间戳 = 立即删除**：`expire.c#expireGenericCommand` 经谓词 `expire.c#checkAlreadyExpired`（`when <= commandTimeSnapshot()`，且非加载态、本机非从库）判定成立后，由调用方执行 `dbGenericDelete` 并把命令改写成 `DEL`/`UNLINK` 回给客户端与复制流。注意从库上**不会**走这个删除分支（注释说明要等主库显式 DEL，见第 4 章）。
4. **传播形态是绝对时间**：相对命令（EXPIRE/PEXPIRE）在复制与 AOF 传播时改写为 `PEXPIREAT` 绝对时间戳，避免从库执行时机差异带来偏差。

查询与清除命令（`expire.c#ttlGenericCommand` / `expire.c#persistCommand`）：

| 命令 | 返回值语义 |
| --- | --- |
| `TTL` / `PTTL` | `-2` key 不存在；`-1` 存在但无 TTL；否则剩余秒/毫秒 |
| `EXPIRETIME` / `PEXPIRETIME`（7.0+） | `-1`/`-2` 同上；否则绝对到期时间戳 |
| `PERSIST` | `1` 移除 TTL 成功；`0` key 不存在或本来无 TTL |

`ttlGenericCommand` 里有一行容易被忽略的钳位：`if (ttl < 0) ttl = 0;`。它的可达范围比想象中小：只作用于**剩余 TTL 这一段计算**——`-2`/`-1` 两个负数返回值在更早的分支就已返回；而且从库上逻辑过期但未删的 key，会在 `lookupKey` 阶段被 `expireIfNeeded` 判为 `KEY_EXPIRED`、lookup 视为不存在，`TTL` 直接走"key 不存在"分支返回 **`-2`**，根本到不了钳位行。钳位真正生效的典型场景是 `DEBUG SET-ACTIVE-EXPIRE 0`（全局暂停过期判断，`server.lazy_expire_disabled`）后访问已过期的 key，以及时钟快照间的微小抖动（见第 4 章）。

### 1.4 边界与代价：7.4 的 hash 字段级过期（HFE）

**结论**：7.4.0 起每个 hash **字段**可以单独设置 TTL，字段到期后被删除、hash 本体保留。它在存储上复用了 hash 自身结构，而不是再建一套"字段级 expires 字典"。

命令族（均为 7.4.0 起，复杂度 O(N)，N 为指定字段数）：

| 命令 | 作用 | 返回值 |
| --- | --- | --- |
| `HEXPIRE / HPEXPIRE / HEXPIREAT / HPEXPIREAT` | 设置字段 TTL：相对秒/毫秒（前两者）或绝对秒/毫秒时间戳（后两者），支持 `NX\|XX\|GT\|LT` | 四个设置命令共用同一**逐字段整数数组**：`-2` 字段或 key 不存在；`0` NX/XX/GT/LT 条件不满足；`1` 设置/更新成功；`2` TTL 为 0 或时间在过去（字段被删） |
| `HTTL / HPTTL` | 查询字段剩余 TTL | 剩余 TTL（秒/毫秒）；`-2` 字段或 key 不存在；`-1` 字段无 TTL |
| `HPERSIST` | 清除字段 TTL | `1` 清除成功；`-1` 字段无 TTL；`-2` 字段或 key 不存在 |
| `HGETEX / HGETDEL` | 读取并可顺带设置/清除 TTL（HGETDEL 为读取并删除字段） | 返回读取到的 value 或 nil，不使用逐字段整数数组 |

语法（`FIELDS` 是必选关键字，`numfields` 显式声明字段数，便于 Cluster 按槽路由）：

```
HEXPIRE key seconds [NX | XX | GT | LT] FIELDS numfields field [field ...]
```

**字段 TTL 存在哪**（对照 `t_hash.c`，这是面试里最能体现"读过源码"的部分）：

| hash 编码 | 字段 TTL 存储方式 |
| --- | --- |
| `listpack`（小 hash） | 第一次调用 HFE 命令时转为 **`OBJ_ENCODING_LISTPACK_EX`**：listpack 里从"field-value 交替"变成 **field-value-ttl 三元组**，且**按 TTL 升序排列**，无 TTL 的字段排在末尾、ttl 存 `0`（`HASH_LP_NO_TTL`，只占 2 字节）。外层包一个 `listpackEx` 结构，携带全局索引所需的元数据 |
| `hashtable`（大 hash） | 字段 key 从 sds 换成 **hfield（mstr：自带元数据的不可变字符串）**，TTL 直接内嵌在 hfield 的 `ExpireMeta` 里；同时给 dict 头部附加一块 **`dictExpireMetadata`**（引用 keyspace 里的 key、一个 hash 私有 ebuckets、hash 级 ExpireMeta），首次对 HT 编码 hash 设 TTL 时才分配（`t_hash.c#hashTypeSetExInit`） |

两级索引关系：

- **hash 内部**：hashtable 编码用私有 ebuckets 组织"哪些字段快过期"；listpackex 靠"按 TTL 排序"这一性质，第一个三元组的 ttl 就是全 hash 最小到期时间（`t_hash.c#listpackExGetMinExpire`）。
- **DB 级**：`db->hexpires`（ebuckets）以"hash 对象 → 它的最小字段到期时间"登记每个带字段 TTL 的 hash，供主动过期快速定位（`server.h#redisDb`、`db.c#hashTypeAddToExpires`）。删除/重命名/COPY 这类搬移 hash 对象的操作都必须先从 `db->hexpires` 摘除再重新登记（`db.c#hashTypeRemoveFromExpires` 调用点）。

也就是说：**字段 TTL 不存在 dictEntry 扩展里，而是"内嵌进字段字符串本体 + hash 对象附加元数据 + DB 级 ebuckets 索引"三件套**。这样设计的原因是：字段过期只需要"删除 hash 里的一个 entry"，不需要像 key 过期那样动整个 keyspace。

其他语义要点：

- 字段 TTL 的清除规则与 key 级一致：**HDEL/HSET 这类删除或覆盖字段内容的命令会清掉该字段的 TTL**，而 HINCRBY 这类"原位修改"保留 TTL（官方 HEXPIRE 文档原文明确此规则）。
- `HEXPIRE`/`HPEXPIRE` 传 0、`HEXPIREAT` 传过去时间 = 直接删除字段（返回 `2`）。
- 每个带 TTL 字段的内存开销：listpackex 下无 TTL 字段至少多 2 字节；hashtable 下 hfield 变长（元数据内嵌）加 dict 元数据块。绝对过期时间上限为 `EB_EXPIRE_TIME_MAX >> 2`（`HFE_MAX_ABS_TIME_MSEC`，高位留作未来索引位）。
- 主动过期与 key 级过期**交错进行**：`expire.c#activeExpireCycle` 每处理一个 DB 前先调 `activeExpireHashFieldCycle`，基准速率 `HFE_DB_BASE_ACTIVE_EXPIRE_FIELDS_PER_SEC = 10000` 字段/秒按 hz 分摊，持续清不完时自动放大单轮额度（最多 ×32）。字段过期计入 `stat_expired_subkeys`（INFO 中 `expired_subkeys`）。

**代价**：HFE 让 hash 的字段访问路径多一次到期判断；listpackex 按 TTL 排序意味着每次改 TTL 都要维持顺序。对"一个大 hash 承载百万过期子对象"的场景，主动过期的 CPU 消耗会成为主要成本——7.4 也因此给了自适应放大与 `active-expire-effort` 联动。

**实践/追问**：面试被问"7.4 有什么新特性"，答 `HEXPIRE` 只是及格；能说出"listpackex 三元组按 TTL 排序、hashtable 下 TTL 内嵌在 hfield、db 级用 ebuckets 索引最小到期时间"，才算真正看过实现。

---

## 2. 惰性删除：expireIfNeeded

### 2.1 结论

**所有读写路径都要经过 `db.c#expireIfNeeded` 这道门**：key 已逻辑过期时，主库当场删除并返回"不存在"，从库默认只报告"已过期"而不删。惰性删除保证了**永远不会读到过期数据**，但不保证过期 key 会被及时回收。

### 2.2 机制

调用点是 `db.c#lookupKey`——GET/SET/HGET/LPUSH 一切命令定位 key 都走它，所以读写路径都会触发检查：

```c
robj *lookupKey(redisDb *db, robj *key, int flags) {
    ...
    int is_ro_replica = server.masterhost && server.repl_slave_ro;
    int expire_flags = 0;
    if (flags & LOOKUP_WRITE && !is_ro_replica)
        expire_flags |= EXPIRE_FORCE_DELETE_EXPIRED;
    if (flags & LOOKUP_NOEXPIRE)
        expire_flags |= EXPIRE_AVOID_DELETE_EXPIRED;
    if (expireIfNeeded(db, key, expire_flags) != KEY_VALID) {
        /* The key is no longer valid. */
        ...
    }
    ...
}
```

`expireIfNeeded` 的返回值是一个三态枚举（`db.c`），比很多人印象里的"布尔值"精确得多：

```c
typedef enum {
    KEY_VALID,    /* 未过期（或 key 不存在） */
    KEY_EXPIRED,  /* 逻辑过期但本次没删（从库、或被显式要求跳过） */
    KEY_DELETED   /* 逻辑过期且本次已删除 */
} keyStatus;
```

主库上的删除动作由 `db.c#deleteExpiredKeyAndPropagate` 完成，一次做四件事：

```c
void deleteExpiredKeyAndPropagate(redisDb *db, robj *keyobj) {
    ...
    dbGenericDelete(db,keyobj,server.lazyfree_lazy_expire,DB_FLAG_KEY_EXPIRED);
    ...
    notifyKeyspaceEvent(NOTIFY_EXPIRED,"expired",keyobj,db->id);
    signalModifiedKey(NULL, db, keyobj);
    propagateDeletion(db,keyobj,server.lazyfree_lazy_expire);
    server.stat_expiredkeys++;
}
```

1. 按 `lazyfree-lazy-expire` 配置选择同步删或异步删；
2. 发出 `expired` keyspace 通知；
3. **向 AOF 和从库传播 `DEL`（或 `UNLINK`）**（`db.c#propagateDeletion` 里 `PROPAGATE_AOF|PROPAGATE_REPL`）；
4. `expired_keys` 计数加一。

### 2.3 删除是同步还是异步

| 配置 | 默认 | 行为 |
| --- | --- | --- |
| `lazyfree-lazy-expire` | `no` | 主线程同步释放 value（`DEL` 语义）；设为 `yes` 后释放交给 bio 线程，传播的命令也从 `DEL` 变成 `UNLINK`（4.0+ 能力） |

注意粒度：`lazyfree-lazy-expire yes` 时，**摘除字典条目（O(1)）仍在主线程**，只有 value 对象本身的释放（可能涉及上百万元素的递归 free）被推到后台。大 value 场景收益明显；代价是 `lazyfree_pending_objects` 堆积时内存回收变"慢半拍"。

### 2.4 边界与代价

- **从不删数据，只删被访问到的数据**：写死在冷角落里的过期 key，惰性路径永远碰不到它——这是定期删除存在的理由（第 3 章）。
- **检查本身有成本**：每次 key 访问都要查一次 `db->expires` 字典。绝大多数 key 没有 TTL，`getExpire` 一次失败的字典查找就返回；这是"带 TTL 的 key"占比越高，读写路径开销越明显的原因。
- **有全局开关**：`server.lazy_expire_disabled`（`DEBUG SET-ACTIVE-EXPIRE 0`）可在故障演练/迁移时整体暂停过期判断——过期判断被暂停后 key 仍被视为有效、剩余时间可能算出负值，这正是 `ttlGenericCommand` 里 `if (ttl < 0) ttl = 0;` 钳位真正生效的典型场景；`PAUSE_ACTION_EXPIRE`（如 Cluster 故障转移期间）也会让 `expireIfNeeded` 只报告不删除。
- **`OBJECT IDLETIME` 等检查路径用 `LOOKUP_NOTOUCH|LOOKUP_NONOTIFY`**，不刷新访问信息也不触发删除之外的副作用（`object.c#objectCommand`）。

---

## 3. 定期删除：activeExpireCycle

### 3.1 结论

**主库上，`serverCron` 以 `server.hz`（默认 10，即约 100ms 一次）的频率跑"慢周期"，事件循环每轮结束前再在 `beforeSleep` 里跑一次有门槛的"快周期"**，两者共用同一个函数 `expire.c#activeExpireCycle`：从 `db->expires` 随机抽样、删掉其中已过期的 key，用"过期比例高就多干、低就少干"的自适应节奏，把漏删的 key 慢慢清掉。

### 3.2 机制：触发点与两套参数

```c
/* server.c#serverCron */
if (server.active_expire_enabled) {
    if (iAmMaster()) {
        activeExpireCycle(ACTIVE_EXPIRE_CYCLE_SLOW);
    } else {
        expireSlaveKeys();
    }
}
/* server.c#beforeSleep */
if (server.active_expire_enabled && iAmMaster())
    activeExpireCycle(ACTIVE_EXPIRE_CYCLE_FAST);
```

两个事实先立住：**定期删除只在主库跑**（从库走 `expireSlaveKeys()`，见第 4 章）；快周期不是无条件跑的——只有上一轮慢周期因时间上限退出（`timelimit_exit`），或估算的陈旧 key 比例高于阈值时才启动，且两次快周期间隔不小于 2×单轮时长。

四个基准常量（`expire.c`）与 `active-expire-effort`（默认 1，范围 1~10，`config.c`）的换算：

```c
#define ACTIVE_EXPIRE_CYCLE_KEYS_PER_LOOP 20  /* Keys for each DB loop. */
#define ACTIVE_EXPIRE_CYCLE_FAST_DURATION 1000 /* Microseconds. */
#define ACTIVE_EXPIRE_CYCLE_SLOW_TIME_PERC 25 /* Max % of CPU to use. */
#define ACTIVE_EXPIRE_CYCLE_ACCEPTABLE_STALE 10 /* % of stale keys ... */
```

| 参数 | 基准值 | effort 影响（effort = active-expire-effort − 1，取 0~9） |
| --- | --- | --- |
| 每轮每 DB 抽样上限 | 20 个 | `20 + 20/4×effort`（effort=10 时 65 个） |
| 快周期单轮时长 | 1000µs | `1000 + 1000/4×effort` |
| 慢周期 CPU 时间占比 | 25% | `25% + 2×effort`（effort=10 时 43%） |
| "继续重复"的过期比例阈值 | 10% | `10% − effort`（effort=10 时 1%） |

慢周期的时间上限由 CPU 占比换算而来：`timelimit = slow_time_perc × 1e6 / server.hz / 100` 微秒。`hz=10`、默认 effort 时，单次最多 25ms，每秒最多跑 10 次，正好封顶 25% CPU。

### 3.3 一轮循环在做什么

```mermaid
flowchart TD
    A["serverCron / beforeSleep 触发"] --> B{"iAmMaster?"}
    B -- 否 --> Z["expireSlaveKeys：等主库 DEL"]
    B -- 是 --> C["取本轮要检查的 DB（最多 16 个）<br/>上次撞时限则扫全部"]
    C --> D["先做 hash 字段主动过期<br/>activeExpireHashFieldCycle"]
    D --> E{"db->expires 有带 TTL 的 key?"}
    E -- 否 --> C
    E -- 是 --> F["kvstoreScan 随机续扫 expires 字典<br/>每轮上限 keys_per_loop 个 key<br/>扫描桶数上限 = 抽样数 × 20"]
    F --> G["expireScanCallback：<br/>now > 到期时间戳 则删除并传播 DEL/UNLINK"]
    G --> H{"expired/sampled > 阈值(10%-effort)?"}
    H -- 是，且未撞时限 --> F
    H -- 否或撞时限 --> I["记录 avg_ttl / stale_perc<br/>下一轮从下一个 DB 继续"]
```

实现细节里有几处"和网上说法不一样"的地方，逐条列出（均有 7.4 源码支撑）：

1. **抽样不是"随机抽 20 个 key"那么简单**：`kvstoreScan` 沿着上次的 `db->expires_cursor` **顺序续扫字典的桶**（`expire.c#expireScanCallback`），遇到空桶很快跳过；桶扫描数上限是抽样数的 20 倍（`max_buckets = num*20`），因为空桶是连续的 NULL 数组，扫起来极快。如果某槽位字典填充率低于 1%，直接跳过该槽等 rehash（`isExpiryDictValidForSamplingCb`）。
2. **"过期比例 >25% 才继续"是流传最广的误读**。25% 是**CPU 时间上限**（`SLOW_TIME_PERC`）；决定"这一轮删完还删不删"的阈值是 `config_cycle_acceptable_stale`，基准 **10%**、随 effort 递减：

   ```c
   repeat = db_done ? 0 : (data.sampled == 0 ||
              (data.expired * 100 / data.sampled) > config_cycle_acceptable_stale);
   ```

3. **时间检查每 16 轮迭代做一次**（`(iteration & 0xf) == 0`），撞上限就置 `timelimit_exit` 并累加 `expired_time_cap_reached_count`——这个计数器是"定期删除干不过来"的直接信号（见第 9 章）。
4. **附带统计**：`db->avg_ttl`（INFO keyspace 里的 `avg_ttl`）是抽样中未过期 key 的平均 TTL，用 2%/98% 的滑动平均；全局 `expired_stale_perc`（估算"逻辑过期但未删"的比例）用 5%/95% 平滑，快周期是否启动就看它。

### 3.4 为什么过期 key 会"漏删"

| 漏删原因 | 说明 |
| --- | --- |
| 抽样天然有盲区 | 每轮只碰 20~65 个 key（每个 DB），百万级 expires 字典不可能全覆盖 |
| CPU 预算封顶 | 慢周期最多吃 25%（默认）CPU，撞时限立刻收手，把余量留给命令处理 |
| 从库完全不跑 | 从库的回收完全依赖主库 DEL 传播，主从断连期间从库只进不出 |
| 加载/暂停窗口 | `server.loading` 期间 `keyIsExpired` 恒假；`PAUSE_ACTION_EXPIRE` 期间不删 |

后果就是那句经典结论：**"内存没满，但 key 明明过期了还占着内存"是常态而非 bug**——定期删除只是把漏网比例压低（`expired_stale_perc`），不是清零。极端场景（百万 key 同一秒到期）靠快周期 + effort 兜底，也可能出现秒级到分钟级的回收延迟。

**实践/追问**：被问"怎么让过期删得更勤"，答案不是"调 hz"，而是：① `active-expire-effort` 调大（代价是 CPU 上限从 25% 涨到 43%、每轮抽样变多）；② 业务上把批量写入的 TTL 加随机抖动，别让到期时刻扎堆；③ 盯 `expired_time_cap_reached_count` 和 `expired_stale_perc` 判断够不够用。

---

## 4. 从节点与过期的关系

### 4.1 结论

**从库默认从不主动删除过期 key**：读到过期 key 返回 nil（保证不吐脏数据），但物理删除要等主库把 `DEL`/`UNLINK` 传播过来。这是"主从数据一致"与"从库内存可能短暂高于主库"两个现象的共同根源。

### 4.2 机制

`db.c#expireIfNeeded` 的从库分支：

```c
    if (server.masterhost != NULL) {
        if (server.current_client && (server.current_client->flags & CLIENT_MASTER))
            return KEY_VALID;
        if (!(flags & EXPIRE_FORCE_DELETE_EXPIRED)) return KEY_EXPIRED;
    }
```

三个分支对应三种角色场景：

| 场景 | 行为 |
| --- | --- |
| **正在回放主库命令**（CLIENT_MASTER） | 永远视为有效（`KEY_VALID`）。主库发来的 DEL/EXPIRE 命令必须原样执行，不能被从库自己的时钟判断"截胡" |
| **只读从库被客户端读到过期 key** | 返回 `KEY_EXPIRED`：不删，但 `lookupKey` 返回 NULL——**客户端拿到 nil，读不到过期数据** |
| **可写从库执行写命令**（`LOOKUP_WRITE` 且非只读） | `EXPIRE_FORCE_DELETE_EXPIRED` 生效，当场删除并传播，保证写命令语义与主库一致 |

主库这边的传播路径已见第 2 章：`deleteExpiredKeyAndPropagate` → `propagateDeletion` → `DEL`（或 `UNLINK`）进 AOF + 复制流。从库侧还有个兜底：`serverCron` 里对从库调用 `expire.c#expireSlaveKeys`，对"从主库学到的带 TTL 的 key"做有限度的跟踪清理，覆盖主库 DEL 丢失/延迟的窗口（该跟踪有容量上限，不是全量）。

### 4.3 边界：读写分离到底会不会读到旧值

- **过期键本身读不到**：只读从库对逻辑过期 key 一律返回 nil（上面第二分支），"从库返回过期数据"是误传。
- **真正的旧值来自复制延迟**：key 未过期、但主库内容已更新而从库还没同步——这是复制问题，不是过期机制问题，两者要分开诊断。
- **TTL 的真实读数**：从库上逻辑过期但未删的 key，`TTL` 返回的是 **`-2`**——`expire.c#ttlGenericCommand` 先经 `db.c#lookupKey` 检查，`expireIfNeeded` 的从库分支（无 `EXPIRE_FORCE_DELETE_EXPIRED`）返回 `KEY_EXPIRED`，lookup 视为不存在，直接进入"key 不存在"分支。若在线上从库看到大量 `TTL=0` 的 key，应关联 `DEBUG SET-ACTIVE-EXPIRE 0`（过期判断被全局暂停后剩余时间钳 0）或时钟快照抖动，而不是"已逻辑过期、等主库 DEL"。
- **从库内存高于主库是正常的**：逻辑过期的 key 在从库上一直占着内存，直到 DEL 到达；加上 `expireSlaveKeys` 的跟踪结构，监控从库内存曲线时别把这个差值当成泄漏。

---

## 5. 内存淘汰：maxmemory 与八种策略

### 5.1 结论

**`maxmemory` 限制的不是物理内存（RSS），而是 `used_memory` 口径的分配器用量**（还要减去复制缓冲超额部分和 AOF 缓冲）；超限后由 `evict.c#performEvictions` 按 `maxmemory-policy` 淘汰，八种策略 = 2 个候选范围（allkeys / volatile）× 3 种算法（LRU / LFU / random）+ volatile-ttl + noeviction。

### 5.2 maxmemory 的计算口径

```c
/* evict.c#getMaxmemoryState */
mem_reported = zmalloc_used_memory();
...
/* Remove the size of slaves output buffers and AOF buffer from the
 * count of used memory. */
mem_used = mem_reported;
size_t overhead = freeMemoryGetNotCountedMemory();
mem_used = (mem_used > overhead) ? mem_used-overhead : 0;
...
mem_tofree = mem_used - server.maxmemory;
```

`evict.c#freeMemoryGetNotCountedMemory` 的注释把口径说得很清楚：**所有从库共享的复制缓冲区中，超出 `repl-backlog-size` 的部分**（避免从库拖慢触发"淘汰循环"共振）**加上 AOF 写缓冲 `aof_buf`**，不计入 maxmemory 判断。三个口径的关系：

| 指标 | 口径 | 用途 |
| --- | --- | --- |
| `used_memory` | zmalloc 分配的"逻辑用量"（含 jemalloc 尺寸类取整） | maxmemory 判断的基础 |
| `used_memory_rss` | 操作系统视角的实际驻留 | 与 used_memory 的差 ≈ 碎片（第 8 章） |
| `maxmemory` | 配置阈值，默认 `0` = 不限制 | 与 used_memory（扣缓冲后）比较 |

### 5.3 八种策略完整表

`server.h` 用位标志实现策略（`MAXMEMORY_FLAG_LRU/LFU/ALLKEYS`），配置默认值为 `noeviction`（`config.c#createEnumConfig("maxmemory-policy", ..., MAXMEMORY_NO_EVICTION, ...)`）：

| 策略 | 候选范围 | 淘汰算法 | 采样字典 | 典型用途 |
| --- | --- | --- | --- | --- |
| `noeviction`（默认） | — | 不淘汰 | — | 数据不可丢（存储型用法） |
| `allkeys-lru` | 全部 key | 最久未访问 | `db->keys` | 纯缓存，最常用 |
| `allkeys-lfu`（4.0+） | 全部 key | 访问频率最低 | `db->keys` | 热点分明、怕扫描污染 |
| `allkeys-random` | 全部 key | 随机 | `db->keys` | 无明显冷热、极致低开销 |
| `volatile-lru` | 带 TTL 的 key | 最久未访问 | `db->expires` | 缓存与持久数据混存 |
| `volatile-lfu`（4.0+） | 带 TTL 的 key | 访问频率最低 | `db->expires` | 同上 + 热点保护 |
| `volatile-random` | 带 TTL 的 key | 随机 | `db->expires` | 同上 + 无冷热 |
| `volatile-ttl` | 带 TTL 的 key | 剩余 TTL 最短优先 | `db->expires` | "快到期的先走"的业务约定 |

### 5.4 noeviction 的行为：谁报错、谁放行

超限且策略为 `noeviction`（或无可淘汰 key）时，`performEvictions` 返回 `EVICT_FAIL`，随后**只有会新增内存占用的命令被拒绝**——按命令的 `denyoom` 标记判断（`commands.def` 中每个命令都有此标记，可用 `COMMAND INFO` 查看；例如 `HEXPIRE` 的元数据就是 `write, denyoom, fast`）。错误文案是初始化时造好的共享对象：

```c
shared.oomerr = createObject(OBJ_STRING,sdsnew(
    "-OOM command not allowed when used memory > 'maxmemory'.\r\n"));
```

| 命令类别 | 超限时的表现 |
| --- | --- |
| 读命令（GET/TTL/EXISTS/HGET…） | 正常执行 |
| 不新增内存的命令（DEL/UNLINK/PERSIST/SET XX 等原位更新） | 正常执行 |
| 会新增内存的写命令（SET/LPUSH/SADD/ZADD/INCR/HEXPIRE…，denyoom 类） | 返回 OOM 错误 |

**volatile-\* 的特有陷阱**：候选范围是 `db->expires`，如果库里的 key 全都没设 TTL（或全部已过期删光），**没有任何可淘汰对象**，`EVICT_FAIL` 一样出现、denyoom 写命令一样报 OOM——"我配了 volatile-lru 为什么还 OOM"的线上问题，九成是这个原因。配套事实：从库默认忽略 maxmemory（`isSafeToPerformEvictions` 里 `server.masterhost && server.repl_slave_ignore_maxmemory` 直接跳过，配置 `replica-ignore-maxmemory` 默认 yes），内存水位控制是主库的职责。

### 5.5 performEvictions 的执行流程

```mermaid
flowchart TD
    A["命令执行前 processCommand 触发"] --> B{"isSafeToPerformEvictions?<br/>脚本超时中/加载中/从库忽略/evict 暂停"}
    B -- 否 --> X["本轮跳过（假 OK）"]
    B -- 是 --> C["getMaxmemoryState：<br/>used_memory − 复制超额缓冲 − AOF 缓冲"]
    C -- 未超限 --> OK["EVICT_OK"]
    C -- 超限 --> D{"策略 = noeviction?"}
    D -- 是 --> FAIL["EVICT_FAIL：denyoom 命令报 OOM"]
    D -- 否 --> E["循环：填充 16 槽候选池<br/>allkeys 采样 keys / volatile 采样 expires"]
    E --> F["从池尾选 idle 最大者删除<br/>key 已消失(ghost)则跳过选下一个"]
    F --> G{"内存回到限内?"}
    G -- 是 --> OK
    G -- 否 --> H{"超单轮时间预算?"}
    H -- 否 --> E
    H -- 是 --> I["EVICT_RUNNING：<br/>挂事件定时器 startEvictionTimeProc 继续淘汰"]
```

几个容易被追问的执行细节：

- **时间预算由 `maxmemory-eviction-tenacity`（默认 10，范围 0~100）控制**（`evict.c#evictionTimeLimitUs`）：0~10 时为 `50µs × tenacity`（默认即 500µs）；11~99 时按 15% 几何增长（tenacity=99 约 2 分钟）；100 表示不限时、宁可将延迟打满也要腾内存。
- **淘汰与 lazyfree 的配合**：`dbGenericDelete(..., server.lazyfree_lazy_eviction, ...)` 按配置决定同步/异步释放（默认同步）；单轮时间内释放没跑完时，循环会**等待 bio 的 lazy free 队列消化**再判断是否还需继续（`evict.c#performEvictions` 内的 `bioPendingJobsOfType(BIO_LAZY_FREE)` 等待逻辑），避免"淘汰了一堆但内存没降"的空转。
- **淘汰也要传播**：被淘汰的 key 同样通过 `propagateDeletion` 以 `DEL`/`UNLINK` 进复制流（`lazyfree_lazy_eviction` 决定形态），`evicted_keys` 计数加一，并发 `evicted` keyspace 通知。
- 淘汰发生在命令执行前，所以**一次写命令可能先触发 N 个 key 的淘汰再执行自身**——延迟抖动的直接来源（第 9 章）。

---

## 6. 近似 LRU：候选池与 24bit 时钟

### 6.1 结论

**Redis 不维护全局 LRU 链表**——每个 key 挂进双向链表至少多两个指针（16B+/key）且每次访问都要移动节点，代价太大。替代方案是：每个对象复用 `redisObject` 头部现成的 24bit 存"最后访问时间"（秒级时钟，约 194 天回绕），淘汰时**随机采样 + 16 槽候选池**，从池里挑最久未访问的删。

### 6.2 机制：lru 字段与时钟

```c
/* server.h#redisObject */
#define LRU_BITS 24
#define LRU_CLOCK_MAX ((1<<LRU_BITS)-1)   /* 16777215 */
#define LRU_CLOCK_RESOLUTION 1000         /* ms */
struct redisObject {
    unsigned type:4;
    unsigned encoding:4;
    unsigned lru:LRU_BITS; /* LRU time (relative to global lru_clock) or
                            * LFU data (least significant 8 bits frequency
                            * and most significant 16 bits access time). */
    int refcount;
    void *ptr;
};
```

- LRU 模式下 `lru` 存的是**全局秒级时钟**（`LRU_CLOCK_RESOLUTION` 1000ms）的相对值；`16777215` 秒 ≈ **194 天**回绕一次，`evict.c#estimateObjectIdleTime` 里专门处理了回绕（`lruclock + (LRU_CLOCK_MAX - o->lru)`）。
- 对象创建时按策略初始化（`object.c#initObjectLRUOrLFU`）：LRU 模式 `o->lru = LRU_CLOCK()`；命中访问时刷新（`db.c#lookupKey`）。
- 一个冷知识：**开了 maxmemory 且策略带 LRU/LFU 时，共享整数池会被禁用**（`MAXMEMORY_FLAG_NO_SHARED_INTEGERS`，`object.c#tryObjectEncodingEx` 的注释），因为共享对象的 `lru` 字段没法私有——0~9999 的小整数缓存会失效。

### 6.3 机制：16 槽候选池

```c
/* evict.c */
#define EVPOOL_SIZE 16
#define EVPOOL_CACHED_SDS_SIZE 255
struct evictionPoolEntry {
    unsigned long long idle;  /* Object idle time (inverse frequency for LFU) */
    sds key;                  /* Key name. */
    sds cached;               /* Cached SDS object for key name. */
    int dbid;
    int slot;
};
```

`evict.c#evictionPoolPopulate` 每次淘汰尝试时，从随机选中的槽位字典里抽 `maxmemory-samples` 个 key（allkeys 采样 `db->keys`，volatile 采样 `db->expires`），把每个候选换算成一个统一的 `idle` 分数后**按分数升序插入池**：

```c
if (server.maxmemory_policy & MAXMEMORY_FLAG_LRU) {
    idle = estimateObjectIdleTime(o);
} else if (server.maxmemory_policy & MAXMEMORY_FLAG_LFU) {
    /* LFU: 255 - 频率，频率越低分数越大（越该淘汰） */
    idle = 255-LFUDecrAndReturn(o);
} else if (server.maxmemory_policy == MAXMEMORY_VOLATILE_TTL) {
    idle = ULLONG_MAX - (long)dictGetVal(de);  /* TTL 越小分数越大 */
}
```

池的三条规则：有空位直接插；满了但新候选比池里最差的还差就丢弃；否则挤掉最差者。`key` 字段复用 255 字节的 `cached` 缓冲，避免为短 key 反复分配。真正挑选时（`evict.c#performEvictions`）**从池尾（分数最大）向池头扫描**，遇到"key 已经不存在"的 ghost 候选就跳过换下一个。`allkeys-random`/`volatile-random` 不走池，直接随机取一个 key。

```mermaid
flowchart LR
    S["随机槽位抽样<br/>maxmemory-samples 个"] --> P{"比池中最差的更好?"}
    P -- 否 --> D["丢弃"]
    P -- 是/有空位 --> E["按 idle 升序插入候选池(16 槽)"]
    E --> T["下一轮淘汰从池尾取最大 idle<br/>ghost 跳过"]
    T --> K["dbGenericDelete + 传播 + evicted_keys++"]
```

### 6.4 精度与代价：maxmemory-samples

| 采样数 | 行为 | 官方口径（redis.conf） |
| --- | --- | --- |
| 3（默认以下） | 更快、更不准 | "3 is faster but not very accurate" |
| 5（默认） | 够用的近似 | "The default of 5 produces good enough results" |
| 10 | 非常接近真 LRU | "10 Approximates very closely true LRU but costs more CPU" |
| 64（上限） | 最准、CPU 最贵 | "The maximum value that can be set is 64" |

要诚实地说清"近似"的两层含义：① **候选池不是全局排序**，每次淘汰只比较采样过的 key，可能淘汰的不是全库 idle 最大的；② **采样数是每次淘汰的上限**，库越小（`当前 DB key 数 < samples×10` 时提前退出循环）实际采到的越少。官方博客（antirez *Random notes on improving Redis LRU-like eviction*）给了实测：抽样 5 时就能明显好于随机淘汰，抽样 10 的曲线几乎贴住理想 LRU。

**边界**：LRU 天然怕"一次性扫描"——离线任务把全库 key 摸一遍，所有 key 的时钟都被刷新成"刚刚访问"，真热点反而排到了淘汰队列前排。这正是 LFU 存在的理由（第 7 章）。另外 `OBJECT IDLETIME` 读的是这个字段但不刷新它（`LOOKUP_NOTOUCH`），LFU 模式下调用会直接报错。

---

## 7. LFU：对数计数与衰减（4.0+）

### 7.1 结论

**LFU 复用同一个 24bit `lru` 字段：高 16bit 是最后访问的分钟数（ldt），低 8bit 是对数概率计数器（logc，上限 255）**。计数不是每次访问 +1，而是按概率递增；久不访问按分钟衰减。组合起来，Redis 用 3 字节/对象换到了"抗扫描污染"的频率画像。

```c
/* evict.c */
/*     16 bits       8 bits
 * +------------------+--------+
 * + Last access time | LOG_C  |
 * +------------------+--------+ */

uint8_t LFULogIncr(uint8_t counter) {
    if (counter == 255) return 255;
    double r = (double)rand()/RAND_MAX;
    double baseval = counter - LFU_INIT_VAL;
    if (baseval < 0) baseval = 0;
    double p = 1.0/(baseval*server.lfu_log_factor+1);
    if (r < p) counter++;
    return counter;
}
```

### 7.2 对数递增：lfu-log-factor 与数值示例

递增概率 `p = 1/((logc − LFU_INIT_VAL) × lfu-log-factor + 1)`。`lfu-log-factor` 默认 10（`config.c`），把默认参数代入，可以算出一张"访问多少次才涨 1"的直观表：

| 当前 logc | 递增概率 p | 平均需要访问次数 |
| --- | --- | --- |
| 5（新 key 初值） | 1/1 = 100% | 每次 +1（起步快） |
| 10 | 1/51 ≈ 1.96% | ≈ 51 次 |
| 50 | 1/451 ≈ 0.22% | ≈ 451 次 |
| 100 | 1/951 ≈ 0.11% | ≈ 951 次 |
| 200 | 1/1951 ≈ 0.05% | ≈ 1951 次 |
| 250 | 1/2451 ≈ 0.04% | ≈ 2451 次；到 255 后封顶不再涨 |

两个推论：`lfu-log-factor` 越大，高频 key 的"天花板"效果越强（0 表示退化为每次 +1 的线性计数）；logc 到 255 后只能靠衰减腾出空间，所以极热 key 的区分度有限——LFU 区分的是"热/不热"，不是精确的热度排名。

### 7.3 衰减：lfu-decay-time

```c
unsigned long LFUDecrAndReturn(robj *o) {
    unsigned long ldt = o->lru >> 8;
    unsigned long counter = o->lru & 255;
    unsigned long num_periods = server.lfu_decay_time
        ? LFUTimeElapsed(ldt) / server.lfu_decay_time : 0;
    if (num_periods)
        counter = (num_periods > counter) ? 0 : counter - num_periods;
    return counter;
}
```

- `lfu-decay-time` 默认 1，**单位是分钟**（`config.c`）：key 每空闲 1 分钟，计数器等效减 1；设 0 表示永不衰减。
- **衰减不在后台跑，而是在访问/淘汰需要读计数时结算**（`LFUDecrAndReturn` 纯计算，不改对象；`OBJECT FREQ` 返回的就是衰减后的值）。一个 logc=100 的 key 空闲 3 分钟后被访问，等效值是 97。
- ldt 是分钟级时钟（`unixtime/60 & 65535`），约 **45.5 天**回绕一次，同样有回绕补偿。

### 7.4 新 key 的起步值：LFU_INIT_VAL=5

```c
/* server.h#LFU_INIT_VAL */
#define LFU_INIT_VAL 5
```

新建对象的 logc 从 **5** 起步而不是 0（`object.c#initObjectLRUOrLFU`：`o->lru = (LFUGetTimeInMinutes() << 8) | LFU_INIT_VAL;`）。原因在 `LFULogIncr` 的公式里：`baseval = counter − 5` 把初值减掉，既保证新 key 不会被当作"访问过 5 次"虚高，也**避免新 key 以 logc=0 成为全场最低分、刚写入就被淘汰**——批量灌数据时这点尤其重要。

### 7.5 为什么 LFU 抗缓存污染

对比一次"全库扫描"的后果：

| 场景 | LRU | LFU |
| --- | --- | --- |
| 扫描把冷 key 全部摸一遍 | 冷 key 时钟全部刷新，与真热点并列"最新"，下一轮淘汰**真热点先死** | 冷 key 的 logc 最多从 5 涨几个点；热点 key 已在 100+，扫描无法撼动 |
| 突发批量读历史数据 | 同上，污染立竿见影 | 计数被稀释有限，扫完衰减几分钟后恢复 |

这就是 4.0 引入 LFU 的动机：**LRU 建模"最近"，LFU 建模"经常"**。代价也有：LFU 对"昨天很热、今天转冷"的 key 反应慢（要靠衰减慢慢降），新热点爬到高计数需要一段访问积累；运行期从 LRU 切到 LFU（或反向）时，历史对象的字段语义不同，需要时间自适应——`OBJECT FREQ` 的报错文案里官方明确提示了这一点。

---

## 8. 主动碎片整理 activedefrag

### 8.1 结论

碎片是分配器层面的病：**jemalloc 按尺寸类（size class）分配**，频繁"申请—释放—再申请不同大小"会让 used_memory 与实际驻留内存（RSS）之间出现只增不减的空洞。`activedefrag yes` 让 Redis 在后台**把还活着的对象搬家到新位置**，逐步归还碎片页，代价是 CPU。

### 8.2 碎片从哪来

| 来源 | 典型场景 |
| --- | --- |
| jemalloc 尺寸类取整 | 申请 100B 实际占 112B（进位到 112B 的 size class），used_memory 也按可用大小记账 |
| SDS 频繁 realloc 扩缩 | value 长度反复变化（如计数器序列化、大字符串 append） |
| 集合类型增删混合 | hash/zset 边增边删，entry 在 listpack/字典桶里留下空洞 |
| 批量过期/淘汰后再写入 | 释放出的空位与新对象尺寸不匹配 |
| fork 写时复制被误判 | 不是碎片，但同样推高 RSS（诊断时要区分） |

### 8.3 口径与参数

`mem_fragmentation_ratio = used_memory_rss / used_memory`（INFO memory）：

| 数值区间 | 解读 |
| --- | --- |
| < 1 | **部分内存被换出到 swap，性能断崖，立刻处理**（不是碎片问题） |
| 1.0 ~ 1.5 | 正常区间 |
| > 1.5 | 碎片偏高，考虑 activedefrag；注意**小实例（几十 MB 级）天然比值偏高**，需结合绝对开销看 |

相关配置（默认值均核对自 7.4 `config.c`/`redis.conf`）：

| 配置 | 默认 | 说明 |
| --- | --- | --- |
| `activedefrag` | `no` | 总开关；**必须以 jemalloc 编译**（libc/musl 分配器下不可用），运行中可用 `CONFIG SET activedefrag yes` 启停 |
| `active-defrag-ignore-bytes` | `100mb` | 碎片总开销低于此值不启动 |
| `active-defrag-threshold-lower` | `10` | 碎片率超过 used_memory 的 10% 才动手 |
| `active-defrag-threshold-upper` | `100` | 碎片率达到 100% 时用满 CPU 预算 |
| `active-defrag-cycle-min` / `max` | `1%` / `25%` | 碎片率在上下阈值之间时，CPU 占用从 min 线性升到 max |
| `active-defrag-max-scan-fields` | `1000` | 单个集合超过此元素数改为"慢慢整理"（进 `defrag_later` 队列，`server.h#redisDb`） |

> 命名注意：总开关就叫 **`activedefrag`**，不存在 `active-defrag-enabled` 这个配置——这是常见的口误。

### 8.4 支持范围与限制

碎片整理的本质是对每类结构做"逐指针搬家"（`activeDefragAlloc` 迁移存活分配并更新所有引用），所以支持范围取决于 `defrag.c` 为每种编码写的专门逻辑。7.4 的覆盖情况（`defrag.c` 逐项核验）：

| 对象/结构 | 7.4 支持 |
| --- | --- |
| string（raw/embstr 的 robj 与 sds） | ✅ |
| list（quicklist 节点与节点内 listpack） | ✅；超大 list 走 `defrag_later` 渐进队列 |
| hash（hashtable + hfield、listpack、**listpackEx**） | ✅；带字段 TTL 的对象在搬家时同步维护 `db->hexpires` 索引（`ebDefragItem`） |
| zset（skiplist + dict、listpack） | ✅ |
| set（hashtable、intset、listpack） | ✅ |
| stream（rax 主树、消费组、PEL） | ✅ |
| expires/keys 字典本身、模块数据（需模块配合 defrag API） | ✅ / 需协作 |

历史脉络：listpack 作为单块连续分配，7.0 起 `defrag.c` 已能整体搬移（7.0 源码中已有 `OBJ_ENCODING_LISTPACK` 分支）；7.4 补上了 HFE 场景的引用维护。真正的硬限制是三条：**必须 jemalloc**、**CPU 有预算上限**（不会"整理到卡死"）、**整理期间 RSS 可能先升后降**（搬家瞬间新旧并存）。另外 `MEMORY PURGE`（归还空闲页给系统）和"重启加载 RDB"（天然紧凑重排）是低成本替代方案——碎片不严重时先试这两个。

---

## 9. 排查与实践：过期风暴、淘汰抖动与监控

### 9.1 过期风暴：大量 key 同一时刻到期

**症状**：CPU 出现周期性毛刺、`expired_keys` 瞬时陡增、伴随 `expire-cycle` 延迟样本上升。

**机理**：批量灌入的 key 若 TTL 相同（如"全量缓存 30 分钟"），到期后惰性删除会在访问路径上连环触发同步释放，`activeExpireCycle` 又因过期比例持续 >10% 反复循环，两路叠加挤占单线程。

| 手段 | 说明 |
| --- | --- |
| TTL 随机抖动 | `EX = base + random(0, 300)`，把到期时刻摊开（治本） |
| `lazyfree-lazy-expire yes` | 大 value 场景把释放挪出主线程（治标，回收变异步） |
| `active-expire-effort` 调大 | 主动过期更卖力，但 CPU 上限 25%→43%，CPU 已紧的实例慎用 |
| 监控确认 | `expired_time_cap_reached_count` 持续增长 = 主动过期时间预算被撞穿；`expired_stale_perc` 高 = 漏删堆积 |

### 9.2 淘汰导致的延迟抖动

**症状**：`evicted_keys` 持续增长、写命令 P99 毛刺、偶发 OOM 报错。

**机理**：每次触线写命令都要先淘汰若干 key；默认 `lazyfree-lazy-eviction no` 时**大 key 的同步释放在主线程里发生**，一次淘汰大 zset 可能卡住数十毫秒。

| 手段 | 说明 |
| --- | --- |
| 容量规划 | `maxmemory` 告警线设在触线前（如 80%），扩容优于挣扎 |
| `lazyfree-lazy-eviction yes` + `maxmemory-eviction-tenacity` | 异步释放 + 控制单轮淘汰时间预算（默认 10 → 500µs） |
| 大 key 治理 | 单 key 不要承载无上限数据，见[性能排障与大 key 治理](performance-and-troubleshooting.md) |
| 策略审视 | noeviction 误配 / volatile-* 全库无 TTL key 是"莫名 OOM"的两大来源 |

### 9.3 监控指标表

| 指标（INFO） | 含义 | 告警建议 |
| --- | --- | --- |
| `expired_keys` | 累计惰性+定期删除的 key 数 | 关注**增速**突变（过期风暴信号） |
| `expired_subkeys`（7.4+） | 字段级过期删除的字段数 | 大量 HFE 业务的实例重点看 |
| `evicted_keys` | 累计淘汰数 | 非缓存实例任何增长都该告警 |
| `expired_stale_perc` | 估算的"逻辑过期未删"占比 | 持续 >10% 说明过期删除跟不上 |
| `expired_time_cap_reached_count` | 定期删除撞 CPU 时间上限的次数 | 增速异常即告警 |
| keyspace 的 `avg_ttl` | 各 DB 抽样平均 TTL | 观察业务 TTL 分布漂移 |
| `mem_fragmentation_ratio` | RSS / used_memory | 见 8.3 区间；<1 处理 swap |
| `active_defrag_hits/misses` | 碎片整理搬移命中/错过 | 开了 activedefrag 才有意义 |
| `lazyfree_pending_objects` | 等待后台释放的对象数 | 堆积大说明异步释放跟不上 |
| `maxmemory` 使用水位 | used_memory / maxmemory | 建议告警线 80% |

### 9.4 策略选型决策树

```mermaid
flowchart TD
    A["该实例的数据能容忍被删吗?"] -- 不能 --> B["noeviction<br/>+ maxmemory 水位告警 + 容量规划"]
    A -- 能 --> C{"全部 key 都是缓存?"}
    C -- 是 --> D{"访问有明显冷热/怕扫描污染?"}
    D -- 是 --> E["allkeys-lfu"]
    D -- 否 --> F["allkeys-lru（最常见）"]
    C -- 否，混存持久数据 --> G["只用 volatile-*"]
    G --> H{"需要保底吗?"}
    H -- 需要 --> I["volatile-lru/lfu<br/>+ 持久 key 的内存单独评估<br/>（无可淘汰 key 时照样 OOM）"]
    H -- 业务约定'快到期的先走' --> J["volatile-ttl"]
    E & F --> K["监控 evicted_keys<br/>必要时 maxmemory-samples 3~10 调精度"]
```

选型时的三条底层判断：① **淘汰是"必然丢数据"**，什么策略都一样，差别只是丢谁；② **volatile-* 依赖"带 TTL 的 key 占比足够高"**，否则退化成 noeviction；③ 策略可以 `CONFIG SET` 在线切换，但 LRU/LFU 字段语义不同，切换后精度需要几分钟到几天自适应。

---

## 10. 常见误区清单

| # | 误区 | 真相 | 依据 |
| --- | --- | --- | --- |
| 1 | "EXPIRE 只在 key 没有 TTL 时生效" | 默认**覆盖式重置**到期时刻；`NX` 选项才是"无 TTL 才设"，`GT/LT` 比较的是绝对到期时刻 | `expire.c#expireGenericCommand` |
| 2 | "`EXPIRE key 60` 连续两次 = 120 秒" | 第二次从当前时刻重新计算 now+60，是重置不是累加 | 同上 |
| 3 | "只有 SET 会清 TTL，其他写命令都保留" | 精确规则：**走 `setKey` 且不带 KEEPTTL 的整体覆盖写清 TTL**（SET/SETNX/SETEX/PSETEX/GETSET 等）；`SET key val KEEPTTL` 保留；**INCR/APPEND/SETRANGE/HSET/LPUSH 等原位修改保留** | `db.c#setKey`（`removeExpire` 仅在非 `SETKEY_KEEPTTL` 时调用）、`t_string.c#incrDecrCommand/appendCommand`（原位修改，不触 expires） |
| 4 | "RENAME 后 TTL 丢失" | 源 key 的 TTL 随 rename 带到新 key（覆盖已存在的目标 key 时按目标 key 语义处理，官方文档口径） | RENAME 官方文档 |
| 5 | "PERSIST 会把 key 删掉" | 只移除 TTL，key 保留；返回 `1` 成功 / `0` key 不存在或本来无 TTL | `expire.c#persistCommand` |
| 6 | "TTL 是精确倒计时" | 存储的是毫秒绝对时间戳，`TTL` 秒级展示按 `(ttl+500)/1000` 取整；剩余 TTL 部分永不为负（内部钳 0），但 `-2`/`-1` 本身就是负数返回值，且从库上逻辑过期 key 返回 `-2`（lookup 阶段被当作不存在） | `expire.c#ttlGenericCommand`、`db.c#lookupKey` |
| 7 | "改系统时间没关系，Redis 自己计时" | 过期判断用墙钟 `commandTimeSnapshot()`（毫秒）：时钟向前跳会立刻"批量过期"，向后跳让已到期 key 复活；LRU 时钟同样基于墙钟秒。大幅跳变（手动改时间/虚机回滚快照）是真实事故源，小幅 NTP 校准影响有限 | `db.c#keyIsExpired` |
| 8 | "定期删除是'过期比例 >25% 就继续'" | 25% 是**CPU 时间上限**；继续循环的阈值是过期比例 >**10%**（随 active-expire-effort 递减） | `expire.c#activeExpireCycle` |
| 9 | "从库会自己删过期 key" | 默认不删，等主库传播 DEL/UNLINK；只读从库读过期 key 返回 nil 但内存里还留着 | `db.c#expireIfNeeded` |
| 10 | "noeviction 时所有命令都报错" | 只有会新增内存的命令（denyoom 标记）报 OOM；读命令、DEL/UNLINK 等正常执行 | `server.c` shared.oomerr、commands.def |
| 11 | "配了 volatile-lru 就一定有 key 可淘汰" | 候选范围是 expires 字典，全库无 TTL key 时无可淘汰对象，写命令照样 OOM | `evict.c#performEvictions` |
| 12 | "maxmemory 限制的是物理内存" | 限制的是 used_memory 口径（还要减复制缓冲超额与 AOF 缓冲）；与 RSS 之间隔着碎片 | `evict.c#getMaxmemoryState` |
| 13 | "LFU 的计数就是访问次数" | 对数概率计数（上限 255）+ 分钟级衰减；`lfu-log-factor`/`lfu-decay-time` 控制形态 | `evict.c#LFULogIncr/LFUDecrAndReturn` |
| 14 | "新 key 的 LFU 计数从 0 开始" | 从 `LFU_INIT_VAL=5` 起步，防止刚写入就被淘汰 | `server.h`、`object.c#initObjectLRUOrLFU` |
| 15 | "碎片整理的开关叫 active-defrag-enabled" | 就叫 **`activedefrag`**；且必须 jemalloc 编译 | `redis.conf`、`defrag.c` |

---

## 11. 高频追问集

**Q1：为什么 Redis 不给每个过期 key 设一个定时器？**
百万 key 就是百万定时器，内存（每 timer 几十字节）和 CPU（调度开销）都不可接受；而且绝大多数 key 根本不会被再次访问。"到期时间只是 expires 字典里的一个数字，谁来比较它由访问和抽样触发"是唯一的架构合理解。

**Q2：惰性删除和定期删除各自保证了什么？**
惰性保证**正确性**（永远读不到过期数据），定期保证**回收性**（冷 key 最终会被清掉、内存不泄漏）。两者缺一：只有惰性会内存泄漏，只有定期会有读脏数据的窗口。

**Q3：active-expire-effort 调到 10 有什么副作用？**
每轮抽样 20→65 个、快周期单轮 1ms→3.25ms、CPU 上限 25%→43%、继续阈值 10%→1%。过期回收显著变快，但单线程的 CPU 让渡给过期删除的份额大幅上升——CPU 已饱和的实例会直接表现为命令延迟上涨。

**Q4：从库读到过期 key 会怎样？TTL 返回负数吗？**
读到的是 nil（不删但也不吐数据）；`TTL` 返回 **`-2`**——从库的 `expireIfNeeded` 返回 `KEY_EXPIRED` 后，lookup 把这个 key 当作不存在，`ttlGenericCommand` 直接走"key 不存在"分支，到不了剩余时间的钳位行（`if (ttl < 0) ttl = 0` 只在 key 仍被判定有效时可达）。若从库出现大量 `TTL=0`，先查是不是 `DEBUG SET-ACTIVE-EXPIRE 0` 暂停了过期判断。真正的"读到旧值"来自复制延迟，与过期机制无关。

**Q5：noeviction 下 DEL 会被拒绝吗？**
不会。OOM 拒绝按命令的 denyoom 标记，DEL/UNLINK/PERSIST/GET 这类不新增内存的命令照常执行——这也是 noeviction 实例还能自救（删数据腾空间）的原因。

**Q6：maxmemory-samples 调到 64 会怎样？**
每次淘汰最多采 64 个 key、候选池维护开销上升，精度逼近真 LRU/LFU，但淘汰本身发生在命令路径上，CPU 代价直接加到 P99 上。绝大多数场景 5~10 已足够。

**Q7：LFU 计数到 255 满了怎么办？**
封顶不再增长。极热 key 之间失去区分度，只能靠 `lfu-decay-time` 衰减后重新拉开；调大 `lfu-log-factor` 可以让爬顶更难，但代价是计数整体下移、对"中等热度"更不敏感。

**Q8：activedefrag 为什么必须 jemalloc？**
整理依赖分配器回答"这块内存属于哪个 arena/尺寸类、搬走后归还给谁"，这些能力是 jemalloc 的扩展 API 提供的；glibc malloc 没有对应接口，`activeDefragAlloc` 无法工作。这也是云上自编译镜像常见的"activedefrag 设了没反应"的原因。

**Q9：过期/淘汰删除会传播什么到 AOF 和从库？**
统一的 `DEL`（`lazyfree-lazy-expire/eviction yes` 时为 `UNLINK`），由 `db.c#propagateDeletion` 同时写 AOF 和复制流；而 EXPIRE 设置动作本身以 PEXPIREAT 绝对时间传播。RDB 则存绝对到期时间戳，加载时已过期的 key 直接丢弃。持久化细节见[持久化详解](persistence-rdb-and-aof.md)。

**Q10：一个大 zset 被淘汰时会发生什么？**
`dbGenericDelete` 摘字典条目是 O(1)，但默认配置下 value 释放（百万元素）在主线程同步完成，可能卡住几十毫秒；`lazyfree-lazy-eviction yes` 后释放进 bio，传播给从库的也是 UNLINK。这就是"淘汰延迟抖动与大 key 强相关"的机制解释。

---

## 12. 参考资料

- Redis 7.4 源码：`src/db.c`（`expireIfNeeded`、`lookupKey`、`setExpire`、`deleteExpiredKeyAndPropagate`）、`src/expire.c`（`activeExpireCycle`、`expireGenericCommand`、`ttlGenericCommand`）、`src/evict.c`（`performEvictions`、`evictionPoolPopulate`、`LFULogIncr`、`LFUDecrAndReturn`、`getMaxmemoryState`）、`src/server.h`（`redisObject`、`redisDb`、`LFU_INIT_VAL`、`MAXMEMORY_*`）、`src/object.c`（`initObjectLRUOrLFU`、`objectCommand`）、`src/t_hash.c`（hash 字段过期实现）、`src/defrag.c`
- Redis 官方文档：[TTL](https://redis.io/docs/latest/commands/ttl/)、[EXPIRE](https://redis.io/docs/latest/commands/expire/)、[HEXPIRE](https://redis.io/docs/latest/commands/hexpire/) 命令页；`redis.conf` 中 `maxmemory-samples`、`activedefrag` 各参数的官方注释
- antirez, *Random notes on improving Redis LRU-like eviction*（近似 LRU 与采样数的原始说明）
- 本仓库关联文档：[数据结构与编码全景](data-structures-and-encodings.md)（`redisObject` 与 `lru` 字段）、[性能排障与大 key 治理](performance-and-troubleshooting.md)、[持久化详解](persistence-rdb-and-aof.md)

---

## 附：一页速记

**过期存储**
1. key 与 TTL 分家：`db->keys` 存数据，`db->expires` 存毫秒绝对到期时间戳，key 的 sds 共享；7.4 起字段级 TTL 内嵌在 hash 自身结构 + `db->hexpires` 索引。
2. EXPIRE 是覆盖式重置；NX/XX/GT/LT 管条件；传播时统一改写成 PEXPIREAT。

**删除**
3. 惰性删除保正确（读不到过期数据），定期删除保回收（冷 key 也会被清）；删除 = 当场删 + 传播 DEL/UNLINK + expired_keys++。
4. 定期删除：主库专属，慢周期随 serverCron（hz），快周期随 beforeSleep；每轮 20 个（effort 加成），过期比例 >10% 继续，CPU 封顶 25%；">25% 继续"是误传。
5. 从库不删、读到过期返回 nil、过期 key 的 TTL 返回 `-2`；从库内存偏高是正常现象。

**淘汰**
6. maxmemory 量的是 used_memory（减复制超额缓冲与 AOF 缓冲）；noeviction 只拒 denyoom 写命令；volatile-* 在无可淘汰 key 时同样 OOM。
7. 八种策略 = allkeys/volatile × LRU/LFU/random + volatile-ttl + noeviction；LRU/LFU 共用 16 槽候选池，从池尾挑、ghost 跳过。
8. LRU：24bit 秒级时钟（约 194 天回绕），samples 默认 5、10 接近真 LRU；LRU/LFU 开启时共享整数池失效。
9. LFU：16bit 分钟 + 8bit 对数计数（初始 5、封顶 255，`p=1/((c-5)×10+1)`），每空闲 1 分钟衰减 1；LFU 抗扫描污染，LRU 怕全库扫描。

**碎片与实践**
10. 碎片比 = RSS/used_memory：<1 是 swap、>1.5 考虑 `activedefrag`（jemalloc 限定，总开关不叫 active-defrag-enabled）。
11. 毛刺三板斧：批量 TTL 加抖动、大 key 删除走 lazyfree、`evicted_keys`/`expired_time_cap_reached_count` 建告警。

**一句话**
> 过期和淘汰是 Redis 仅有的两条"数据消失"通道：前者由访问与抽样触发、后者由内存压力触发——运维要盯的不是"删没删"，而是**删除通道是否跟得上数据的产生速度**。

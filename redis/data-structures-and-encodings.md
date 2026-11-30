# 数据结构与编码全景：redisObject、SDS、dict、listpack、quicklist 与对象系统

> 一句话概括：Redis 对外的 9 种数据类型只是「标签」，真正决定内存占用和性能上限的是 `redisObject` 里的 `encoding`——同一份数据可能以 int、embstr、raw、listpack、intset、quicklist、skiplist、hashtable 等十余种编码存在；读懂「类型 → 编码 → 转换阈值 → 单向转换」这条链，就读懂了 Redis 的内存账本、一大半性能毛刺的根源，以及几乎所有底层面试题。

预计阅读时间：大约 85 分钟

所属主题：[Redis 常见面试题总结](summary.md)

本文以 Redis 7.4 为基线（涉及 6.x/8.0 的特性单独注明版本归属）；Redis 是 C 实现，源码锚点统一写成 `文件名#函数名`，如 server.h#redisObject、sds.c#sdsMakeRoomFor。文中阈值与默认值均对照过 GitHub redis/redis 7.4 分支的 redis.conf 与官方文档（redis.io/docs/latest），无法核验的点会明确标注「未验证」。

---

## 0. 阅读路线

| 读者 | 建议阅读 | 关注点 |
| --- | --- | --- |
| 初级 / 会用 Redis | 第 1 章、7.1 总表 | 知道「一个 key 有编码这回事」，会用 `OBJECT ENCODING` / `MEMORY USAGE` 观察 |
| 中级 / 日常开发 | 第 2、4、5 章，7.2 | SDS 五种头的内存模型、listpack 为什么干掉 ziplist、quicklist 怎么切节点 |
| 高级 / 准备面试 | 第 3、6 章、7.3~7.4、第 11 章 | 渐进式 rehash 的双表语义、intset 升级算式、单向转换与「内存不降」排查 |
| 资深 / 做技术选型 | 第 9、10 章 | 7.4 字段级过期的存储代价、hash vs string 存对象的实测方法、阈值调优的代价 |

目录：

1. 对象系统：redisObject 与「类型 / 编码」分离
2. SDS：Redis 字符串的五种头
3. dict 与渐进式 rehash
4. listpack 与 ziplist：连锁更新的消除
5. quicklist：双向链表 + listpack 节点
6. intset：整数集合与编码升级
7. 编码转换阈值总表与单向性
8. bitmap / HLL / geo / stream 的底层真相
9. 版本前沿：7.4 hash 字段级过期与 8.0 vector sets
10. 实践：内存实测、编码观察与大对象治理
11. 高频追问集
12. 参考资料

---

## 1. 对象系统：redisObject 与「类型 / 编码」分离

### 1.1 一个 key 在 Redis 内部到底长什么样

**结论**：Redis 里的每个 value 都是一个 `redisObject`（别名 `robj`），它只存 16 字节左右的元信息 + 一个指针；真正的数据由 `ptr` 指向，用哪种结构编码由 `encoding` 决定。**type 和 encoding 是两个维度**：type 是用户视角的「逻辑类型」（string/list/hash/set/zset/stream…），encoding 是实现视角的「物理编码」。

两层分离带来一个关键工程能力：**同一种 type 可以在多种 encoding 之间切换，而对用户完全透明**。小对象用紧凑编码省内存，大对象换索引结构保复杂度——这就是 Redis「一个命令、多套实现」的对象系统。

一个反直觉的细节：**顶层 keyspace 的 key 不是 robj，是裸 sds**。数据库字典 `dict` 的 key 直接存字符串，只有 value 才包一层 redisObject。所以「共享对象」只会发生在 value 侧，key 永远是独立分配的 sds（这也解释了为什么海量短 key 也要认真计算 key 长度——每个 key 都是一次真实的分配）。

### 1.2 五字段走读：server.h#redisObject

```c
struct redisObject {
    unsigned type:4;        /* 逻辑类型 */
    unsigned encoding:4;    /* 底层编码 */
    unsigned lru:LRU_BITS;  /* LRU 时间（相对 lru_clock）或 LFU 数据
                               （低 8 位频率 + 高 16 位分钟级访问时间） */
    int refcount;
    void *ptr;
};
```

配套常量（server.h）：

```c
#define LRU_BITS 24
#define OBJ_SHARED_REFCOUNT INT_MAX   /* 全局共享对象，永不销毁 */
#define OBJ_STATIC_REFCOUNT (INT_MAX-1) /* 栈上分配的对象 */
#define OBJ_SHARED_INTEGERS 10000
```

| 字段 | 大小 | 作用 |
| --- | --- | --- |
| `type` | 4 bit | 逻辑类型：string / list / set / zset / hash / stream（8.0 起另有 vectorset） |
| `encoding` | 4 bit | 物理编码，见 1.3 的编码矩阵 |
| `lru` | 24 bit | 一字段两用：LRU 策略下存「上次访问的相对时钟」（约 194 天回绕）；LFU 策略下拆成「16 bit 分钟级访问时间 + 8 bit 对数频率」 |
| `refcount` | 4 B（int） | 引用计数。`OBJ_SHARED_REFCOUNT(INT_MAX)` 表示全局共享对象，`decrRefCount` 对它直接空操作 |
| `ptr` | 8 B | 指向真实数据；**int 编码时例外——直接把 long 值塞进指针槽**（object.c#tryObjectEncoding 中 `o->ptr = (void*) value`） |

`sizeof(robj)` = 4（type/encoding/lru 位域共 32 bit）+ 4（refcount）+ 8（ptr）= **16 字节**。这个 16 字节在 2.5 节算 embstr 阈值时要用到，先记住。

### 1.3 编码矩阵：type 与 encoding 的组合

7.4 的全部编码常量（server.h，注释原文照录废弃标记）：

| 常量 | `OBJECT ENCODING` 显示 | 用于 |
| --- | --- | --- |
| `OBJ_ENCODING_RAW` | raw | 大 string（两次分配） |
| `OBJ_ENCODING_INT` | int | 整数 string |
| `OBJ_ENCODING_HT` | hashtable | dict 编码（hash/set/geo 的底层） |
| `OBJ_ENCODING_ZIPMAP` | — | 已废弃（旧 hash） |
| `OBJ_ENCODING_LINKEDLIST` | — | 已废弃（旧 list） |
| `OBJ_ENCODING_ZIPLIST` | — | **7.0 起不再使用**（注释原文 "No longer used: old list/hash/zset encoding"） |
| `OBJ_ENCODING_INTSET` | intset | 全整数 set |
| `OBJ_ENCODING_SKIPLIST` | skiplist | zset（dict + skiplist 组合，深挖见[跳表与有序集合](skiplist-and-sorted-set.md)） |
| `OBJ_ENCODING_EMBSTR` | embstr | 短 string（单次分配） |
| `OBJ_ENCODING_QUICKLIST` | quicklist | list |
| `OBJ_ENCODING_STREAM` | stream | stream（rax + listpack） |
| `OBJ_ENCODING_LISTPACK` | listpack | 小 hash / 小 set / 小 zset / quicklist 节点 |
| `OBJ_ENCODING_LISTPACK_EX` | listpackex | 7.4 新增：带字段过期元数据的 listpack（见第 9 章） |

按 type 汇总：

| type | 可能的 encoding |
| --- | --- |
| string（含 bitmap、HLL） | int / embstr / raw |
| list | quicklist（节点内是 listpack 或 LZF 压缩块） |
| hash | listpack →（7.4 设过 TTL 时）listpackex → hashtable |
| set | intset / listpack（7.2+）/ hashtable |
| zset（含 geo） | listpack / skiplist |
| stream | stream（rax + listpack） |
| vectorset（8.0+） | vector set 专用结构（HNSW 图） |

### 1.4 观察命令

```bash
redis-cli set k hello
redis-cli object encoding k       # embstr
redis-cli object refcount k       # 1
redis-cli object idletime k       # 空闲秒数（读 lru 时钟）
redis-cli object freq k           # LFU 策略下的频率
redis-cli memory usage k          # 估算该 key 总占用字节（含 key 的 sds 与 dictEntry）
```

object.c#objectCommand 只分发 `refcount | encoding | idletime | freq` 四个子命令；`MEMORY USAGE` 是独立命令，走 object.c#objectComputeSize（见 10.3）。注意两点：

- `OBJECT IDLETIME/FREQ` 对**共享对象**读到的 lru 是整池共享的，结果没有独立意义——这正是 1.5 中「开 maxmemory + LRU/LFU 时不共享整数」的根源；
- `OBJECT ENCODING` 对 HLL key 会返回 `raw`，因为 HLL 底层就是一个大 string 对象（见 8.2）。

### 1.5 共享对象系统：0~9999 的整数池

**结论**：Redis 启动时预创建 `shared.integers[0..9999]` 这 1 万个整数对象（OBJ_SHARED_INTEGERS = 10000，server.c#createSharedObjects 填充）。凡是能解析成 long 且值落在 [0, 10000) 的 string value，都会直接指向共享对象——100 万个 `INCR` 出来的计数 key，value 部分只占一份内存。

触发条件在 object.c#tryObjectEncoding（7.4 源码节选，判断条件原文）：

```c
    len = sdslen(s);
    if (len <= 20 && string2l(s,len,&value)) {
        /* This object is encodable as a long. Try to use a shared object.
         * Note that we avoid using shared integers when maxmemory is used
         * because every object needs to have a private LRU field for the LRU
         * algorithm to work well. */
        if ((server.maxmemory == 0 ||
            !(server.maxmemory_policy & MAXMEMORY_FLAG_NO_SHARED_INTEGERS)) &&
            value >= 0 &&
            value < OBJ_SHARED_INTEGERS)
        {
            decrRefCount(o);
            return shared.integers[value];
        }
        ...
```

四个条件缺一不可：

| 条件 | 为什么 |
| --- | --- |
| `len <= 20` 且 `string2l` 解析成功 | int64 最长 20 个字符（含符号），保证能无损转 long |
| `0 <= value < 10000` | 池子只有 1 万个预建对象 |
| `maxmemory == 0` 或策略不带 `MAXMEMORY_FLAG_NO_SHARED_INTEGERS` | 见下文 |
| 只作用于 value | keyspace 的 key 是裸 sds，不经过 robj（见 1.1） |

**与 maxmemory 的精确关系（常被答错）**：不是「开了 maxmemory 就不共享」，而是看淘汰策略。`MAXMEMORY_FLAG_NO_SHARED_INTEGERS` 标记只在 LRU/LFU 系列策略（allkeys-lru、volatile-lru、allkeys-lfu、volatile-lfu）上生效——因为 LRU/LFU 依赖每个对象**私有的 lru 字段**记录访问时间/频率，而共享对象整池共用一个 lru，无法独立刷新。所以：

- `maxmemory 0`（不设上限）→ 共享；
- `maxmemory` + `allkeys-random` / `volatile-ttl` / `noeviction` 等非 LRU/LFU 策略 → **仍然共享**；
- `maxmemory` + LRU/LFU 策略 → 不共享，每个整数 value 独立编码（16 B robj + int 值）。

**边界与代价**：

- 共享对象 `refcount == OBJ_SHARED_REFCOUNT`，永不销毁、永不重新编码（tryObjectEncoding 对 `refcount > 1` 的对象直接返回）；
- `OBJECT IDLETIME` 对共享对象没有意义（整池同一个 lru）；
- 共享只省「值相同的小整数」。value 一旦被 `GETRANGE` 之类命令解共享（dbUnshareStringValue，t_string.c），就变成独立对象，不会自动共享回去。

### 1.6 refcount 的两个特殊值

| 值 | 含义 |
| --- | --- |
| `OBJ_SHARED_REFCOUNT (INT_MAX)` | 全局共享对象（shared.integers、shared.ok 等），永不释放 |
| `OBJ_STATIC_REFCOUNT (INT_MAX-1)` | 栈上分配的对象，引用计数不参与堆释放 |

普通对象 refcount 从 1 开始，`incrRefCount`/`decrRefCount` 成对使用；归零即释放。面试里能说出「refcount 不只是计数，还有两个哨兵值区分共享和栈对象」就超过多数候选人了。

---

## 2. SDS：Redis 字符串的五种头

### 2.1 为什么不用 C 字符串

一句话：C 的 `char*` 把「长度」编码在结尾的 `\0` 里，代价是 O(N) 求长、二进制不安全、拼接易溢出。SDS 用「len + alloc 双字段」把长度变成显式数据：

| 能力 | C 字符串 | SDS |
| --- | --- | --- |
| 求长度 | O(N) 遍历 | `len` 字段 O(1) |
| 二进制安全 | `\0` 截断 | 按 `len` 定界，可存图片/序列化数据 |
| 拼接安全 | `strcat` 可能越界 | 先看 `alloc - len`，不够就 `sdsMakeRoomFor` |
| 内存策略 | 无容量概念 | 预分配（2.3）+ 惰性释放（2.4） |

### 2.2 五种头部：按长度选最小的够用

sds.h 里定义了五种头部结构（7.4 源码，`__attribute__((__packed__))` 取消对齐填充）：

```c
struct __attribute__ ((__packed__)) sdshdr5 {
    unsigned char flags; /* 3 lsb of type, and 5 msb of string length */
    char buf[];
};
struct __attribute__ ((__packed__)) sdshdr8 {
    uint8_t len;   /* used */
    uint8_t alloc; /* excluding the header and null terminator */
    unsigned char flags; /* 3 lsb of type, 5 unused bits */
    char buf[];
};
/* sdshdr16/32/64 同构：len、alloc 分别是 uint16_t/uint32_t/uint64_t */
```

要点：

| 头部 | 头部字节数 | len 上限 | 说明 |
| --- | --- | --- | --- |
| sdshdr5 | **1** | 31 | len 直接塞进 flags 的高 5 位；没有 alloc 字段，**不支持扩容** |
| sdshdr8 | 3 | 255 | embstr 用它（见 2.5） |
| sdshdr16 | 5 | 65535 | |
| sdshdr32 | 9 | 2^32-1 | |
| sdshdr64 | 17 | 2^64-1 | |

创建时按初始长度选最小够用的头部（sds.h#sdsReqType）；`flags` 低 3 位存类型号（SDS_TYPE_5~SDS_TYPE_64），所以拿到 `char*` 后读 `s[-1]` 就知道头部种类，不必传额外参数。

一个容易被忽略的细节：**sdshdr5 在扩容路径里被主动排除**。sds.c#_sdsMakeRoomFor 里有注释："Don't use type 5: the user is appending to the string and type 5 is not able to remember empty space"——一旦发生扩容，type5 一律升级为 type8。所以 sdshdr5 只出现在「创建后不再变长」的短字符串上（比如 embstr 内部的短值、各种内部缓冲）。

### 2.3 空间预分配：sds.c#sdsMakeRoomFor

**结论**：追加式扩容不做「刚好够用」，而是 `len < 1MB` 翻倍、`len >= 1MB` 加 1MB（SDS_MAX_PREALLOC = 1024*1024），用一次多分的空间摊薄反复 realloc 的次数。

sds.c 的真实实现（7.4）把「贪婪版」和「精确版」拆成两个入口：

```c
sds sdsMakeRoomFor(sds s, size_t addlen) {          /* 贪婪版：预分配 */
    return _sdsMakeRoomFor(s, addlen, 1);
}
sds sdsMakeRoomForNonGreedy(sds s, size_t addlen) { /* 精确版：只加刚好的量 */
    return _sdsMakeRoomFor(s, addlen, 0);
}
```

核心逻辑（sds.c#_sdsMakeRoomFor，节选）：

```c
    if (avail >= addlen) return s;          /* 空闲够用，直接返回 */
    ...
    if (greedy == 1) {
        if (newlen < SDS_MAX_PREALLOC)
            newlen *= 2;                    /* < 1MB：翻倍 */
        else
            newlen += SDS_MAX_PREALLOC;     /* >= 1MB：加 1MB */
    }
    type = sdsReqType(newlen);
    if (type == SDS_TYPE_5) type = SDS_TYPE_8;  /* type5 不参与扩容 */
    ...
    if (oldtype==type) {
        newsh = s_realloc_usable(...);      /* 头部不变：原地 realloc */
    } else {
        /* 头部尺寸变了，必须 malloc + 拷贝 + free */
        newsh = s_malloc_usable(...);
        memcpy((char*)newsh+hdrlen, s, len+1);
        s_free(sh);
    }
```

**机制展开**：

- 预分配发生在「发现不够用」时，一次拿到「够 + 余量」，后续小追加命中 `avail >= addlen` 的快速路径，零成本；
- 翻倍策略保证追加 N 次字符串的 realloc 次数是 O(log N)；
- 头部类型升级（如 sdshdr8 → sdshdr16）时不能 realloc（新头部更大，原地扩会踩数据），必须 malloc + memcpy + free——一次更大的分配代价。

**边界/代价**：

- 预分配的代价是**空闲内存**：一个反复 append 到 900KB 的字符串可能持有近 900KB 的空闲空间，直到被 `sdsRemoveFreeSpace` 回收或对象释放；
- `>= 1MB` 后每次只加 1MB，是为了避免「翻倍 100MB 就是 200MB」式的内存抖动——大字符串的增长曲线从指数变线性；
- Redis 在确定「不会再长」的场景（如 APPEND 结束、LOADING 恢复）会主动调 `sdsResize` 收缩。

### 2.4 惰性释放：sdstrim 只改 len，不还内存

sds.c#sdstrim 的完整实现：

```c
sds sdstrim(sds s, const char *cset) {
    ...
    len = (ep-sp)+1;
    if (s != sp) memmove(s, sp, len);
    s[len] = '\0';
    sdssetlen(s,len);     /* 只更新 len，不动 alloc、不 realloc */
    return s;
}
```

**结论**：缩短字符串（TRIM、截断）只减小 `len`，`alloc` 与底层分配保持不变——这就是「惰性释放」。后续追加可以复用空闲空间，避免「缩短又变长」场景下的反复分配。

真正的回收靠显式收缩：sds.c#sdsRemoveFreeSpace（7.4 中委托给 sds.c#sdsResize）把分配收紧到 `len`。Redis 在合适时机（如客户端协议缓冲复用、`trimStringObjectIfNeeded`，object.c）主动调用它。

**实践/追问**：为什么不做「每次缩短立刻 realloc」？——realloc 有自身成本，且jemalloc 尺寸类内的小收缩根本不会真正归还内存；惰性策略把「缩了又长」的常见模式变成零成本。

### 2.5 embstr vs raw：44 字节的精确算式

**结论**：长度 ≤ 44 的字符串用 embstr——robj 和 sds 头 + 内容**一次 malloc**；超过 44 用 raw——robj 和 sds **两次 malloc**。44 不是拍脑袋，是把三者恰好塞进 jemalloc 64 字节尺寸类的最大值。

object.c 中的定义与注释原文：

```c
/* The current limit of 44 is chosen so that the biggest string object
 * we allocate as EMBSTR will still fit into the 64 byte arena of jemalloc. */
#define OBJ_ENCODING_EMBSTR_SIZE_LIMIT 44
```

精确算式（object.c#createEmbeddedStringObject：`zmalloc(sizeof(robj)+sizeof(struct sdshdr8)+len+1)`）：

```text
robj             16 B   （4 位域 + 4 refcount + 8 ptr）
sdshdr8 头        3 B   （len 1 + alloc 1 + flags 1）
字符串内容  ≤    44 B
结尾 '\0'         1 B
──────────────────────
合计        ≤  64 B   →  恰好落在 jemalloc 的 64 字节尺寸类，无内部分配浪费
```

embstr 内存布局（robj 和 sds 相邻，一次分配）：

```text
┌────────────────────────── 一次 zmalloc(64B 尺寸类) ──────────────────────────┐
│ robj(16B): type|encoding|lru|refcount│ptr ──→│ sdshdr8(3B) │ 内容 ≤44B │ \0 │
└──────────────────────────────────────────────────────────────────────────────┘
```

**embstr 为什么「只读」**：createEmbeddedStringObject 里 `sh->alloc = len`——没有预留任何空闲空间，且 sds 指针紧贴 robj（`(char*)sh + 1`），这个「相邻」假设是 embstr 的根基。任何扩容（realloc）都会让 sds 搬家，破坏相邻性。所以 Redis 规定：**embstr 不支持原地修改**，APPEND / SETRANGE / APPEND 类命令在写入前必须先把它转换成 raw 重新分配（t_string.c 路径，embstr → raw 一次性的单向转换）。

**对比**：

| | embstr | raw |
| --- | --- | --- |
| 分配次数 | 1 | 2 |
| 修改 | 不支持，修改即转 raw | 支持，可原地扩容 |
| 适合 | 短且基本只读的值（缓存 JSON、token） | 长值或频繁追加的值 |
| 内存 | 64B 尺寸类内，零浪费 | robj 16B + sds（尺寸类对齐） |

**实践**：缓存里的短 JSON、session token 用 ≤44 字节可以白拿 embstr 的分配优势；反过来，一个经常被 APPEND 的计数/日志 key 会在第一次修改时经历 embstr→raw 的复制——这是微小但真实的写放大，值大时不值得纠结，值小时能省一次分配。

### 2.6 int 编码：len ≤ 20 的另一条分支

tryObjectEncoding 的第一条路径：`len <= 20 && string2l(s,len,&value)` 成功 → 转成 int 编码，`o->ptr = (void*) value`，sds 直接释放。20 这个数字来自 int64 的十进制最长表示（-9223372036854775808，含符号恰好 20 个字符）。之后按 1.5 的条件决定是否指向共享整数池。

三条 string 编码分支的决策顺序（object.c#tryObjectEncoding）：

```text
能转 long？ ──是──→ int（0~9999 且条件满足 → 指向共享池）
    │否
    ├─ len ≤ 44 → embstr
    └─ len > 44 → raw（必要时 sdsRemoveFreeSpace 收紧空闲空间）
```

---

## 3. dict 与渐进式 rehash

### 3.1 结构：一对哈希表

dict.h#dict（7.4 源码）：

```c
struct dict {
    dictType *type;
    dictEntry **ht_table[2];     /* 两张哈希表 */
    unsigned long ht_used[2];    /* 每张表的元素数 */
    long rehashidx;              /* rehashing not in progress if rehashidx == -1 */
    unsigned pauserehash : 15;   /* 迭代期间暂停 rehash */
    ...
    signed char ht_size_exp[2];  /* 桶数 = 1<<exp，尺寸恒为 2 的幂 */
    int16_t pauseAutoResize;
    void *metadata[];
};
```

dictEntry（dict.c）：`{ void *key; union { void *val; uint64_t u64; int64_t s64; double d; } v; struct dictEntry *next; }`——key、value、链表 next 三指针，24 字节。

**为什么是两张表**：`ht_table[0]` 是主表，`ht_table[1]` 只在 rehash 进行中存在。渐进式 rehash 就是把 ht0 的桶一点点搬到 ht1，搬完用 ht1 顶替 ht0（dict.c#dictCheckRehashingCompleted：释放旧表、指针交换、`rehashidx = -1`）。

### 3.2 为什么必须渐进

**结论**：Redis 的命令执行是单线程的。如果 rehash 一次性搬完，一个百万 key 的字典就要连续搬移百万条链表节点，主线程阻塞几百毫秒起步——对每秒几万 QPS 的实例等于全局停摆。渐进式 rehash 把「一次性 O(N)」摊成「每次操作 O(1) 的增量迁移」。

触发扩缩容的判断（dict.c#dictExpandIfNeeded / dictShrinkIfNeeded，7.4 默认行为）：

| 动作 | 条件（dict_can_resize == ENABLE 时） | 新尺寸 |
| --- | --- | --- |
| 初始化 | 表为空 | DICT_HT_INITIAL_SIZE = 4 桶 |
| 扩容 | `used >= size`（1:1） | 扩到 `used+1` 的下一个 2 的幂（约翻倍） |
| 缩容 | `used * 8 <= size`（填充率低于 1:8，HASHTABLE_MIN_FILL = 8） | 缩到 `used` 对应的 2 的幂，但不小于 4 桶 |

### 3.3 dict_can_resize 三态与 bgsave：缩容限制

dict.c 定义了三个全局状态：

```c
static dictResizeEnable dict_can_resize = DICT_RESIZE_ENABLE;
static unsigned int dict_force_resize_ratio = 4;
```

- **ENABLE**：正常，1:1 扩、1:8 缩；
- **AVOID**：存在子进程（bgsave / AOF 重写）时，server.c#updateDictResizePolicy 把全局切到 AVOID——因为 fork 后父进程继续写，被改的页要写时复制（COW），此时再「翻倍扩容/收缩搬移」会把大量页弄脏，直接放大子进程的内存占用；
- **FORBID**：完全禁止（极端场景使用）。

AVOID 不是「完全不 resize」，而是抬高门槛（dictRehash 与 dictExpandIfNeeded 中的判断，注释原文）：

```text
扩容：used >= dict_force_resize_ratio * size  即 4 倍才强制扩
缩容：used <= size / (8 * 4)                  即填充率低于 1/32 才强制缩
```

**面试表达**：「bgsave 期间 rehash 不是被禁止，而是被『劝退』——只有数据量翻 4 倍（或缩到 1/32）这种不做会出事的 resize 才被放行。」

### 3.4 每次迁移一个桶：被动迁移与主动迁移

**结论**：迁移的计量单位是**桶**，不是 key——一条链上的所有 entry 一起搬。这也是对「每次 rehash 一个键」这个流传甚广的说法的纠正。

两条迁移通道：

| 通道 | 入口 | 每次量 |
| --- | --- | --- |
| 被动 | dict.c#_dictRehashStep（`dictRehash(d,1)`），挂在 dictFind / dictAdd / dictDelete / dictGetSomeKeys / dictGetRandomKey 等常规操作前 | 1 个桶 |
| 主动 | server 周期任务（server.c#databasesCron → kvstore.c#kvstoreIncrementallyRehash，7.x 起字典经 kvstore 包装）调 dict.c#dictRehashMicroseconds，以毫秒级时间预算循环 `dictRehash(d,100)` | 时间预算内尽量多 |

dictRehash 的两个防抖设计（dict.c，7.4）：

1. `empty_visits = n*10`：最多连续访问 10n 个**空桶**就提前返回。rehash 后期 ht0 里大部分桶已迁空，没有这个上限，一步「找下一个非空桶」可能扫过几千个空位；
2. 时间预算版 `dictRehashMicroseconds`：`while(dictRehash(d,100))` 直到超过给定微秒数——主动迁移按「时间」切，而不是按「桶数」切，保证预算可控。

另外 7.4 还有个缓存友好的优化：dictFind/dictAdd 时如果**目标桶本身**在 ht0 且未迁移，会直接迁移这一个桶（`_dictBucketRehash`），而不是按 rehashidx 顺序搬——这次操作马上要用它，先搬它收益最大。

### 3.5 rehash 期间的读写：两张表怎么处理

```mermaid
flowchart TD
    A["dictFind(key)"] --> B{"rehashidx == -1？"}
    B -->|是| C["只查 ht_table[0]"]
    B -->|否| D["按需迁移：目标桶在 ht0 且未迁走<br/>则迁移该桶；否则 _dictRehashStep 迁 1 个桶"]
    D --> E["查 ht_table[0]（只查 rehashidx 之后的桶）"]
    E --> F["查 ht_table[1]"]
    F --> G["返回结果"]
    H["dictAdd / dictInsertAtPosition"] -.->|"rehash 中固定插入 ht_table[1]<br/>新数据不再进旧表"| F
```

三条不变式（dict.c 源码口径）：

1. **读 = 双表查询**：先 ht0、后 ht1；`rehashidx` 之前的 ht0 桶已保证迁空，直接跳过（dictFind 中的 `if (table == 0 && (long)idx < d->rehashidx) continue;`）；
2. **写 = 只进新表**：`dictFindPositionForInsert` 返回的桶在 rehash 进行中永远是 ht1 的（源码注释："the bucket is always returned in the context of the second (new) hash table"）——保证 ht0 只减不增，rehash 必然收敛；
3. **rehashidx 语义**：`-1` 表示不在 rehash；否则表示「ht0 中下一个待迁移的桶号」，0..rehashidx-1 的桶已全部为空。

**边界/代价**：rehash 期间每次读写都多一次表查询 + 迁移开销，SCAN 也要跨双表（保证见 3.6）；好处是任何单次操作的额外开销被钉在常数级。

### 3.6 SCAN 与 rehash 并存

`SCAN` 的游标基于「桶下标的高位优先遍历」（反向二进制迭代）。表翻倍/减半时，已扫过的桶在新尺寸下仍落在已访问区间，不会漏扫——**保证不漏、可能重复**（dict.c#dictScan）。rehash 期间双表并存时，同一 key 可能被扫到两次，应用层要能容忍重复。这套设计与「渐进式 rehash 不停服」是配套的：正因为 rehash 不阻塞，SCAN 必须能在表结构动态变化时保持语义。

---

## 4. listpack 与 ziplist：连锁更新的消除

### 4.1 ziplist 的问题：prevlen 是别人的变量

ziplist 是一块连续内存：`<zlbytes 4B><zltail 4B><zllen 2B><entry>...<zlend 0xFF>`，头 10 字节（ziplist.c#ZIPLIST_HEADER_SIZE）。每个 entry 的布局：

```text
┌──────────┬───────────────┬─────────┐
│ prevlen  │ encoding+data │  ...    │
│ 1 或 5B  │               │         │
└──────────┴───────────────┴─────────┘
```

`prevlen` 记录**前一个 entry 的总长度**，用于反向遍历。它是变长的（ziplist.c#ZIP_BIG_PREVLEN = 254）：

- 前驱长度 ≤ 253 → prevlen 占 **1 字节**；
- 前驱长度 ≥ 254 → prevlen 占 **5 字节**（0xFE + 4 字节实际值）。

### 4.2 连锁更新：253 → 254 的雪崩

**结论**：只要某个 entry 的长度跨过 253/254 边界，**后继** entry 的 prevlen 就要从 1 字节变 5 字节，它自己因此变长，又可能让再下一个的 prevlen 变长……最坏 O(N²)。

ziplist.c#__ziplistCascadeUpdate 的注释原文说明了这个效应：

> "When an entry is inserted, we need to set the prevlen field of the next entry to equal the length of the inserted entry. It can occur that this length cannot be encoded in 1 byte and the next entry needs to be grow a bit larger to hold the 5-byte encoded prevlen. ... This effect may cascade throughout the ziplist when there are consecutive entries with a size close to ZIP_BIG_PREVLEN."

```text
插入/修改使 E2 长度从 253 → 254：
  E1.prevlen(1B) → 存不下 254 → E1 的 prevlen 需要 5B → E1 自身变长 4B
  → 前一个 entry 的 prevlen 又可能跨边界 → …连锁

收缩方向故意不连锁（注释原文：deliberately ignored，避免 flapping 抖动）——
prevlen 变短不回收，只是白占 4 字节。
```

触发概率不高（需要连续多个长度贴近 253 的 entry），但一旦发生就是纯 CPU 放大，且发生在写路径上。

### 4.3 listpack：记录「自己的长度」

listpack（antirez 的独立设计，见参考资料）是 7.0 起的全面替代：`<total 4B><num 2B><entry>...<0xFF>`，头仅 6 字节（listpack.c#LP_HDR_SIZE 注释原文 "32 bit total len + 16 bit number of elements"）。每个 entry：

```text
┌────────────────────┬────────────┬──────────────┐
│ encoding + content │  backlen   │              │
│  （正向读）         │ 本 entry 总长，变长 1~5B，反序存放 │
└────────────────────┴────────────┴──────────────┘
```

关键差异：entry 记录的是**自己的长度**（backlen），不再依赖前驱。反向遍历时从尾部往回读 backlen 就能跳到上一个 entry（listpack.c#lpPrev）：

```c
    p--;                                  /* 定位最后一个 entry 的 backlen 尾字节 */
    uint64_t prevlen = lpDecodeBacklen(p);
    prevlen += lpEncodeBacklen(NULL,prevlen);
    p -= prevlen-1;                       /* 跳到上一个 entry 的起始字节 */
```

**连锁更新被彻底消除**：插入/修改一个 entry 只影响它自己，与邻居无关；长度变化不会再传播。

### 4.4 对比与版本归属

| | ziplist | listpack |
| --- | --- | --- |
| 反向遍历依据 | 前驱的 prevlen（别人的变量） | 自身的 backlen（自己的变量） |
| 连锁更新 | 存在，最坏 O(N²) | **不存在** |
| 头部 | 10 B（zlbytes/zltail/zllen） | 6 B（total/num） |
| 状态 | 7.0 起停用（OBJ_ENCODING_ZIPLIST 注释 "No longer used"） | hash/set/zset/list 的默认紧凑编码 |

时间线：3.2 引入 quicklist（ziplist 节点的双向链表）→ **7.0 quicklist 节点内部与 hash/set/zset 的小编码全部换成 listpack** → 7.2 set 也支持 listpack → 7.4 为字段级 TTL 引入 listpackex 变体。旧 RDB 中的 ziplist 数据在加载时会转换为新编码。

### 4.5 边界/代价

- listpack 是线性结构：查找 O(N)、中间插入 O(N)（memmove），只适合小对象。N 的上限由阈值控制（第 7 章），N 小时线性扫描反而比指针结构更快（缓存友好、无指针解引用）；
- backlen 平均 1~2 字节，与 ziplist 的 prevlen 开销同量级——**消灭连锁更新没有付出额外内存**，这是它取代 ziplist 而不是「修补 ziplist」的原因。

---

## 5. quicklist：双向链表 + listpack 节点

### 5.1 为什么要双层结构

**结论**：纯链表（每个元素一个节点）每元素付一对 prev/next 指针 + 一次独立分配，内存碎片严重；纯 listpack 大了以后插入/删除是 O(N) memmove。quicklist = **双向链表串起一批 listpack 节点**：节点内连续内存（listpack 的省内存 + 局部性），节点间指针跳转（链表的 O(1) 头尾操作）。list 的 `OBJECT ENCODING` 永远显示 `quicklist`，节点的 fill/压缩策略由配置决定。

quicklist.h / quicklist.c 的核心字段（7.4）：

```c
quicklistCreate():
    quicklist->fill = -2;      /* 节点切分策略，默认 8KB */
    quicklist->compress = 0;   /* 压缩深度，默认关闭 */

quicklistNode:
    node->sz;                  /* 节点内 listpack 的字节数 */
    node->count;               /* 节点内元素数 */
    node->encoding;            /* QUICKLIST_NODE_ENCODING_RAW 或 _LZF */
    node->container;           /* QUICKLIST_NODE_CONTAINER_PACKED(listpack)
                                  或 _PLAIN(单个超大元素独占) */
    node->recompress;          /* 刚被解压使用、待重新压缩的标记 */
```

```text
quicklist:
  head ⇄ [node A: listpack 8KB] ⇄ [node B: LZF] ⇄ [node C: listpack 5KB] ⇄ tail
  ql->len = 节点数    ql->count = 元素总数
```

### 5.2 节点切分：list-max-listpack-size

**结论**：负数按「每个节点最大字节数」切，正数按「每个节点元素个数」切。7.4 默认 `-2`（8KB）。

quicklist.c 的映射表（源码原文）：

```c
static const size_t optimization_level[] = {4096, 8192, 16384, 32768, 65536};
```

| fill | 节点上限 | redis.conf 注释口径 |
| --- | --- | --- |
| -1 | 4 KB | good |
| **-2（默认）** | **8 KB** | **good** |
| -3 | 16 KB | probably not recommended |
| -4 | 32 KB | not recommended |
| -5 | 64 KB | not recommended for normal workloads |
| 正数 N | N 个元素 | 上限受 quicklist.h#FILL_MAX 约束 |

redis.conf 注释直接给出性能口径："The highest performing option is usually -2 (8 Kb size) or -1 (4 Kb size)"。另外 quicklist.c#SIZE_SAFETY_LIMIT = 8192 给多元素节点兜底：按元素数切分时单个节点也不会超过 8KB 太远。

**机制**：LPUSH/RPUSH 时往头/尾节点的 listpack 里塞；塞满（超过 fill）就新建节点。超大的单个元素（如 1MB 的字符串）进 PLAIN 节点独占——不与别人拼 listpack，避免「大元素撑爆整个节点」。

**边界/代价**：节点越小（-1/-2），链上节点越多、指针开销占比越高；节点越大（-5），节点内插入的 memmove 代价越高。8KB 是「一次 memmove 的 CPU 代价可忽略」和「指针开销占比 < 1%」的平衡点。

### 5.3 压缩：list-compress-depth 与 LZF

**结论**：`list-compress-depth N` 表示**两端各保留 N 个节点不压缩**，中间节点用 LZF 无损压缩。默认 0（不压缩）。头尾永远不压——push/pop 是 list 最高频的操作，必须零解压成本。

quicklist.c#__quicklistCompress 的规则（源码口径）：

- `compress = 1`：`[head] node [compressed...] node [tail]`——只压两端节点以外的部分；
- `compress = 2`：`[head][next] compressed... [prev][tail]`；
- 整条 list 的节点数不足 `compress * 2` 时什么都不压；
- LZF 只在划算时才启用：节点 ≥ `MIN_COMPRESS_BYTES`（48 字节），且压缩后至少省 `MIN_COMPRESS_IMPROVE`（8 字节）。

访问被压缩节点时先解压（quicklist.c#quicklistDecompressNodeForUse），节点打上 `recompress` 标记，用完重新压回。

**实践/权衡**：

- 典型场景：长 list 做时间线/日志，头部热、尾部冷、中间几乎不访问——`list-compress-depth 1` 可以省一半以上内存；
- 代价：中间节点一旦被随机访问（LRANGE 大范围），解压是真实的 CPU 开销；读写热点集中在头尾时几乎零损失；
- LZF 是**无损**压缩（与 ziplist 时代的方案一致），业务侧不需要担心数据正确性，只需要担心访问模式的匹配度。

---

## 6. intset：整数集合与编码升级

### 6.1 结构：紧凑的有序整数数组

intset 是「小整数 set」的专用编码：一块连续内存里的**有序、去重整数数组**（intset.h）：

```c
typedef struct intset {
    uint32_t encoding;   /* INTSET_ENC_INT16 / INT32 / INT64 */
    uint32_t length;     /* 元素个数 */
    int8_t contents[];   /* 柔性数组，按 encoding 解释 */
} intset;
```

intset.c 里的编码常量直接用字节宽度定义（源码注释："these encodings are ordered"）：

```c
#define INTSET_ENC_INT16 (sizeof(int16_t))   /* 2 */
#define INTSET_ENC_INT32 (sizeof(int32_t))   /* 4 */
#define INTSET_ENC_INT64 (sizeof(int64_t))   /* 8 */
```

查找用二分（intset.c#intsetSearch，`O(log N)`，带「比最大值大/比最小值小」的快速短路）；插入是 `realloc + memmove` 后移尾部（`O(N)`）。set 元素 ≤ 512（`set-max-intset-entries`，redis.conf 默认）且全是整数时用它。

### 6.2 intsetUpgradeAndAdd：倒序重写 + 头尾插入

**结论**：新元素超出当前编码范围（int16 存不下 → 升 int32 → 再升 int64）时，整个数组按新宽度重写。intset.c#intsetUpgradeAndAdd 的两个精妙点：

```c
static intset *intsetUpgradeAndAdd(intset *is, int64_t value) {
    uint8_t curenc = intrev32ifbe(is->encoding);
    uint8_t newenc = _intsetValueEncoding(value);
    int length = intrev32ifbe(is->length);
    int prepend = value < 0 ? 1 : 0;

    is->encoding = intrev32ifbe(newenc);
    is = intsetResize(is,intrev32ifbe(is->length)+1);

    /* Upgrade back-to-front so we don't overwrite values. */
    while(length--)
        _intsetSet(is,length+prepend,_intsetGetEncoded(is,length,curenc));

    /* Set the value at the beginning or the end. */
    if (prepend)
        _intsetSet(is,0,value);
    else
        _intsetSet(is,intrev32ifbe(is->length),value);
    ...
}
```

1. **为什么倒序搬**：宽度变大，如果从前往后搬，第 0 个元素的新位置（占用 4/8 字节）会踩到第 1 个元素还没读出的旧数据；倒序（从最后一个元素开始往新位置搬）保证任何时刻「已写入区域」都在「未读取区域」之后，无覆盖；
2. **为什么头尾插**：只有「放不进当前编码」才会触发升级——新值必然比现有所有元素都大（非负）或都小（负数）。`prepend = value < 0`：负数放 index 0，非负放最后。这个判断让升级路径**完全不需要二分查找**，省一次 O(log N)。

### 6.3 只升不降

intset.c 中没有任何把 encoding 调小的逻辑——`intsetRemove` 只缩数组长度，即使删光了大数、整个集合其实用 int16 就够了，encoding 仍保持 int32/int64。这是第 7 章「编码单向转换」的一个具体实例。

### 6.4 为什么大 set 转 hashtable 而不是维持 intset

**结论**：intset 的定位是「小集合专用编码」，三个原因决定了它不扩大适用范围：

| 原因 | 展开 |
| --- | --- |
| 表达力 | SADD 混入任何非整数（哪怕一个 "abc"）就必须离开 intset——它只存整数 |
| 写复杂度 | 插入是 O(N) memmove（有序数组中间插入），高频随机插入的大集合会退化成每次写都搬半条数组 |
| 集合运算语义 | SPOP/SRANDMEMBER/SINTER/SUNION 在哈希表上是 O(1)/线性扫描，在有序数组上要么退化为扫描要么要额外结构 |

所以策略是：`set-max-intset-entries`（默认 512）封顶，超过或混入非整数即转 hashtable（t_set.c 的插入路径判断）。intset 的价值在小集合的**极致紧凑**：512 个 int16 只有 1KB + 8B 头，而 512 个 hashtable entry 光 dictEntry 就要 12KB。

---

## 7. 编码转换阈值总表与单向性

### 7.1 阈值总表（Redis 7.4 默认值）

以下默认值均已对照 7.4 的 redis.conf：

| 类型 | 紧凑编码 | 升档条件（默认值） | 升档后 |
| --- | --- | --- | --- |
| string | int | 解析为 long 成功（≤20 位）后不满足共享条件 | embstr/raw |
| string | embstr | 长度 > 44，**或任何修改类操作**（APPEND/SETRANGE…） | raw |
| hash | listpack | 字段数 > `hash-max-listpack-entries`（**512**）或任一 value 长度 > `hash-max-listpack-value`（64） | hashtable |
| hash | listpackex（7.4） | 对任意字段设过 TTL 时从 listpack 转入；字段数超限后仍转 hashtable | hashtable |
| set | intset | 元素数 > `set-max-intset-entries`（512）或混入非整数元素 | hashtable |
| set | listpack（7.2+） | 元素数 > `set-max-listpack-entries`（128）或任一元素 > `set-max-listpack-value`（64） | hashtable |
| zset | listpack | 元素数 > `zset-max-listpack-entries`（128）或任一 member > `zset-max-listpack-value`（64） | skiplist |
| list | quicklist 节点内 listpack | 节点超过 `list-max-listpack-size -2`（8KB） | 分裂出新节点，整体编码仍是 quicklist |
| HLL | 稀疏编码 | 寄存器值 > 32 或总长超 `hll-sparse-max-bytes`（默认 3000） | 稠密（12KB 定长） |

> ⚠️ 注意区分：hash 的 entries 阈值默认是 **512**，zset/set 才是 128。不少旧资料（含部分笔记）把 hash 写成 128，以 redis.conf 为准。这四个阈值都可在不重启的情况下 `CONFIG SET` 调整。

### 7.2 编码选择决策图

```mermaid
flowchart TD
    W["写入命令"] --> S{"type"}
    S -->|string| I{"能解析为 long？"}
    I -->|是| S1["int（0~9999 且条件满足 → 共享池）"]
    I -->|否| E{"长度 ≤ 44？"}
    E -->|是| E1["embstr（robj+sds 一次分配）"]
    E -->|否| E2["raw（可扩容）"]
    S -->|"hash / set / zset"| D{"小对象？<br/>元素数 ≤ entries 阈值 且 单元素 ≤ value 阈值"}
    D -->|是| LP["listpack<br/>（set 全整数时优先 intset）"]
    D -->|否| BIG["hashtable / skiplist<br/>（zset 双结构见跳表专题）"]
    S -->|list| Q["quicklist：按 list-max-listpack-size<br/>切分 listpack 节点"]
```

### 7.3 单向性：为什么转换不可逆

**结论**：编码转换只在**写入路径**上判断（每次插入做 O(1) 的阈值检查，超限才触发 convert），**删除路径从不回退**——HDEL 到只剩 5 个字段也不会变回 listpack。两个设计动机：

1. **防抖动**：如果双向转换，一个在阈值附近反复增删字段的 hash 会不停触发「紧凑 → hashtable → 紧凑」的全量重编码，每次都是 O(N) 的内存搬移——抖动本身就是拒绝服务的漏洞；
2. **转换不可无损逆推**：hashtable 里的 key/value 已经是独立分配的 sds，合并回 listpack 需要一次全量重建，这个成本不该由删除操作隐式承担。

可复现实验：

```bash
# 造一个 600 字段的 hash（超过 hash-max-listpack-entries 512）
redis-cli del h:big
redis-cli eval "for i=1,600 do redis.call('HSET','h:big','f'..i,'v'..i) end return 1" 0
redis-cli object encoding h:big        # hashtable

# 删到只剩 5 个字段
redis-cli eval "for i=1,595 do redis.call('HDEL','h:big','f'..i) end return 1" 0
redis-cli object encoding h:big        # 仍是 hashtable —— 不会回退

# 想回退 compact 编码只有一条路：重建 key
redis-cli del h:big
redis-cli hset h:big f1 v1 f2 v2
redis-cli object encoding h:big        # listpack（按当前数据重新选编码）
```

**实践**：「删除后重建」是唯一合法的回退方式。因为编码是**对象生成时**按当前数据与当前阈值决定的——这也意味着改小阈值后，存量对象不会自动收缩，要等 RDB/AOF 重载或 key 重建才生效。

### 7.4 「压缩后内存不降」的排查思路

现象：删了大量元素/缩短了大量 value，`used_memory` 不降。按顺序排查三层原因：

| 层 | 原因 | 验证 / 处理 |
| --- | --- | --- |
| 编码层 | 编码单向：hashtable/skiplist 不回 listpack（7.3）；intset 只升不降（6.3） | `OBJECT ENCODING` 看当前编码；需要紧凑编码就重建 key |
| SDS 层 | 缩短只改 len（惰性释放），alloc 不回收（2.4） | `MEMORY USAGE` 对比 `STRLEN`；可重建或等主动收缩 |
| 分配器层 | jemalloc 尺寸类对齐：申请 100B 实占 112B；碎片率 > 1.5 时 activedefrag 可整理 | `INFO memory` 看 `mem_fragmentation_ratio`；大对象释放后 RSS 不回落是正常现象 |

彻底的解法永远是**重建**：`DUMP + DEL + RESTORE` 或双 key 迁移，让对象按当前数据重新分配。相关运维细节见[性能排障与大 key 治理](performance-and-troubleshooting.md)。

---

## 8. bitmap / HLL / geo / stream 的底层真相

四种「扩展类型」没有独立的编码体系，全部是复用基础结构的语法糖——面试里说出「它们的底层是什么」比背命令更能证明理解。

### 8.1 bitmap = string 的位视图

- **一句话真相**：bitmap 就是 string，`SETBIT` 只是把 offset/8 映射到 sds 的 `buf` 里置位。最大 offset 2^32-1，对应 string 上限 512MB（4G bit）。
- 复用第 2 章的一切：小 bitmap 也是 embstr，`BITCOUNT` 是 O(N) 线性数位。
- 场景与账本见 [场景设计](scenario-design-cookbook.md)；1 亿用户 1 天 ≈ 12MB（每用户 1 bit）。

### 8.2 HLL = 12KB 的 string

- **一句话真相**：HLL 是一个 string 对象（`OBJECT ENCODING` 显示 raw），稠密编码 = 16 字节头 + 16384 个 6bit 寄存器（12288 字节），共 12304 字节。
- 参数出处（hyperloglog.c）：`HLL_P 14`（→ 2^14 = 16384 寄存器）、`HLL_BITS 6`、`HLL_DENSE_SIZE = HLL_HDR_SIZE + (16384*6+7)/8`。
- 标准误差 1.04/√16384 ≈ **0.81%**（pfselftestCommand 中的公式，官方文档同口径）。
- **稀疏编码**：小基数时寄存器全是 0 或少量相同值，用 ZERO/XZERO/VAL 三种操作码游程压缩，可能只占几十字节；寄存器值 > 32（稀疏操作码表达不了）或总长超 `hll-sparse-max-bytes`（默认 3000）时一次性转稠密（hyperloglog.c#hllSparseToDense）。源码注释口径：稠密 12288 字节，稀疏在基数 ~2000-3000 以内有大赢。
- 为什么固定 12KB：基数估计的精度只取决于寄存器数量 m（P=14），与实际存了多少元素无关——**HLL 的内存是常数**，这是它能做亿级 UV 统计的根本。

### 8.3 geo = zset + geohash

- **一句话真相**：`GEOADD` 把经纬度用 geohash 交错编码成一个 52 位整数，直接当 zset 的 score 存（t_geo.c#geoAddCommand 内部走 zsetAdd）。
- 52 位的设计依据：double 的尾数可以精确表示 52 位整数，所以 score 无精度损失；member 存地点 ID。
- `GEOSEARCH` 的实现思路：先把搜索圆的外接正方形切成 9 个 geohash 邻块，用 zset 的 score 范围查询（geohash.c / geohash_helper.c）取候选，再逐个精确计算距离过滤。
- 所以 geo 的深分页、删除、内存特性完全继承 zset——geohash 邻块查询只是「把 2D 距离问题降维成 score 范围问题」的技巧。

### 8.4 stream = rax + listpack

- **一句话真相**：stream.h#stream 里是两棵基数树：`rax *rax` 按「消息 ID」索引消息（rax 叶子节点内用 listpack 批量存一批条目），`rax *cgroups` 存消费组；每个消费组的 PEL（pending 列表）也是一棵 rax。
- rax 压缩了 ID 的公共前缀（`17xxxx-0`、`17xxxx-1`…），所以连续 ID 的 stream 内存远小于「每条消息一个独立 key」。
- 消息队列语义（消费组/ack/claim）是命令层的实现，存储层只有这两棵树——理解这一点就明白为什么 XREADGROUP 能高效地按 ID 范围取消息。

---

## 9. 版本前沿：7.4 hash 字段级过期与 8.0 vector sets

### 9.1 HEXPIRE 系列：hash 的字段级 TTL（Redis 7.4）

**结论**：7.4 让 TTL 从「key 级」下沉到「hash 字段级」。`HEXPIRE / HPEXPIRE / HEXPIREAT / HPEXPIREAT`（相对/绝对 × 秒/毫秒）给字段设 TTL，`HTTL/HPTTL` 查询，`HPERSIST` 清除；到期字段自动从 hash 中删除。

语法与条件（官方文档口径，since 7.4.0）：

```bash
HSET session:u42 token abc123 ip 10.0.0.1
HEXPIRE session:u42 300 FIELDS 1 token      # token 5 分钟后过期，ip 不受影响
HTTL session:u42 FIELDS 2 token ip          # → [297, -1]（-1 表示无 TTL）
HPERSIST session:u42 FIELDS 1 token         # 清除 TTL
```

- 可选条件 `NX / XX / GT / LT`（无 TTL 的字段视作无限 TTL 参与 GT/LT 比较）；
- 返回值是**逐字段数组**，每个位置四种取值：`-2` 字段（或 key）不存在、`0` 条件不满足、`1` 设置成功、`2` TTL 为 0/时间在过去——即该字段**被直接删除**；
- TTL 的清除与覆盖语义和 key 级一致：`HSET` 覆盖字段值会清掉该字段的 TTL，`HDEL` 删字段自然连带 TTL。

**底层存储（t_hash.c，7.4 源码口径）**：字段 TTL 没有引入「第二个字典」，而是对两种现有编码分别做了最小侵入的扩展：

```mermaid
flowchart TD
    H["HEXPIRE key ttl FIELDS n f1..fn"] --> Q{"hash 当前编码"}
    Q -->|listpack| L["转 listpackex（OBJ_ENCODING_LISTPACK_EX）<br/>每个 field-value 对后面追加一个 TTL 槽<br/>变成 field-value-ttl 三元组"]
    Q -->|hashtable| D["dictType 换成 mstrHashDictTypeWithHFE<br/>字段 key 升级为携带 ExpireMeta 的 hfield<br/>hash 私有一个 ebuckets 分桶记录到期时间"]
    L --> G["该 hash 的 key 注册进 db 级全局 hexpires<br/>主动过期周期按『下一个最早到期字段』扫描"]
    D --> G
```

三个值得知道的细节：

1. **listpackex 的三元组布局**：字段一旦设过 TTL，整个 hash 转为 listpackex；**无 TTL 的字段存一个 2 字节的零值槽**排在末尾，有 TTL 的字段按到期时间**升序**排列——这样「找下一个到期字段」和「清理过期字段」都是从头顺序读，无需全扫（t_hash.c 注释原文口径：无 TTL 字段的常驻开销是每字段 2 字节）；
2. **hashtable 路径的字段即元数据**：字段 key 从普通字符串升级为 mstr/hfield，头部直接嵌入 `ExpireMeta`（字段名内存地址为奇数的技巧用于区分有无元数据）；每个 hash 私有 ebuckets，全局 db->hexpires 只登记「各 hash 的最早到期时间」，让主动过期不用遍历所有 hash（t_hash.c 设计注释）；
3. **过期驱动是双通道**：db 级 ebuckets 的主动周期回收（hashTypeDbActiveExpire）+ 命令路径上的按需检查。哪些命令在访问时顺带删除过期字段属于实现细节（如 HRANDFIELD 的 hashTypeExpireIfNeeded），未逐条核验，但官方口径保证「到期字段会被自动删除」。

**边界/代价**：

- listpack→listpackex 是一次性的编码转换；hashtable 路径上每个带 TTL 的字段多一块元数据内存；
- 主动过期周期要扫全局 hexpires，海量「都设了 TTL 的 hash」会增加 CPU 占用——与 key 级定期删除同样的取舍；
- 版本注意：7.4 之前的 Redis 对 HSET 覆盖字段后 TTL 的语义完全不同（没有字段级 TTL），混合版本主从/客户端要留意。

### 9.2 vector sets（Redis 8.0）

**结论**：8.0 引入的新数据类型，形态类似 zset，但「分数」换成了向量：每个 member 关联一个 embedding，`VSIM` 按向量相似度（而非 score 排序）返回最近邻。`TYPE` 返回 `vectorset`。

| 命令 | 作用 | since |
| --- | --- | --- |
| `VADD` | 添加/更新元素及其向量 | 8.0.0 |
| `VSIM` | 按相似度检索（支持 `ELE`/`WITHSCORES`/`COUNT`/`FILTER`） | 8.0.0 |
| `VEMB` | 取元素的（量化近似）向量 | 8.0.0 |
| `VCARD` / `VDIM` / `VREM` | 数量 / 维度 / 删除 | 8.0.0 |
| `VSETATTR` / `VGETATTR` | 元素挂 JSON 属性（配合 `VSIM ... FILTER '.year > 1950'`） | 8.0.0 |
| `VINFO` / `VLINKS` | 结构信息 / HNSW 图中各层的邻居 | 8.0.0 |

索引是 HNSW 图（`VLINKS` 即返回图中各层邻居）；`VEMB` 返回的是量化后的近似值——用空间换检索速度的经典 ANN 权衡。定位是「给推荐/语义检索场景提供一个不用外挂 FAISS 的轻量选项」；7.4 及更早版本没有该类型。详细用法见官方文档（参考资料）。

---

## 10. 实践：内存实测、编码观察与大对象治理

### 10.1 hash 存对象 vs string 存 JSON：怎么测、怎么判

**结论先行**：字段少且短（≤ 512 字段、值 ≤ 64B）时 hash 的 listpack 编码显著省内存；字段多或值大转成 hashtable 后，hash 的每字段开销（dictEntry + 独立 sds）与 string 方案每 key 的开销同量级，**「hash 省内存」只在 listpack 编码内成立**。选型的另一半依据是访问模式（部分更新 vs 整体读写）。

**实测方法（可运行，先清空测试实例）**：

```bash
# 方案 A：1000 个用户对象，每个存成一条 JSON string
for i in $(seq 1 1000); do
  redis-cli set "user:json:$i" \
    "{\"name\":\"user-$i\",\"age\":28,\"city\":\"shanghai\",\"level\":3}" > /dev/null
done
redis-cli info memory | grep used_memory:

# 方案 B：1000 个用户对象，每个存成一个 4 字段 hash（4 ≤ 512，走 listpack）
for i in $(seq 1 1000); do
  redis-cli hset "user:hash:$i" name "user-$i" age 28 city shanghai level 3 > /dev/null
done
redis-cli info memory | grep used_memory:

# 单 key 精确对比
redis-cli memory usage user:json:1
redis-cli memory usage user:hash:1
```

**内存账本（粗略估算，量级参考；实际请以你的 value 长度和 jemalloc 尺寸类实测为准）**：

| 组成 | string 方案（每 key） | hash 方案（每 key，listpack） |
| --- | --- | --- |
| key 的 sds | ~24B | ~24B |
| db dictEntry + 桶均摊 | ~24B + 8B | ~24B + 8B |
| value 侧 | robj 16B + sds（约 80B，JSON ~66B） | robj 16B + listpack ~64B（8 个 entry） |
| **合计/对象** | **~150B** | **~130B** |

差距看起来不大，但把 1000 个对象**合进一个 hash**（4000 字段 > 512）就会转 hashtable：每字段 dictEntry 24B + 字段名/值各一个 sds + 桶均摊 ≈ 64B/字段，4000 字段 ≈ 256KB——**反而比 1000 个 string key 更贵**。这就是「hash 更省」的适用边界。

**访问模式的另一半权衡**：

| 场景 | 推荐 | 理由 |
| --- | --- | --- |
| 只读缓存，整体读写 | string + JSON | 一次 GET，无需解析字段；TTL 管理简单 |
| 频繁改单字段 / 需要 `HINCRBY` | hash | 部分更新不用读改写整个 JSON；计数原子 |
| 字段数会增长到几百以上 | 拆分或 string | hash 转 hashtable 后内存劣势（见上） |
| 需要对象内字段的差异化 TTL（7.4+） | hash + HEXPIRE | key 级 TTL 做不到字段级 |

场景化的完整对照见[场景设计](scenario-design-cookbook.md)。

### 10.2 删元素后编码为什么不回退：一张实验讲清单

见 7.3 的实验。给团队的规约化结论：

- `OBJECT ENCODING` 显示 hashtable/skiplist 后，减元素**永远不会**回 listpack——这是防抖动的有意设计；
- 想收回内存：重建 key（DEL 后按当前数据重新写入），或依赖 RDB/AOF 重载时按当前数据重新选编码；
- 运维上可以在低峰期用 SCAN 遍历 + `OBJECT ENCODING` 找出「元素少但编码重」的 key 批量重建。

### 10.3 MEMORY USAGE：原理与误差

object.c#objectComputeSize 按 encoding 分派计算，聚合类型（hash/set/zset/list）**默认只采样 5 个元素**（`OBJ_COMPUTE_SIZE_DEF_SAMPLES 5`）估算平均元素大小，再乘以总数——所以它返回的是**近似值**（官方文档口径 "just an approximation"）。要全量精确统计：

```bash
redis-cli memory usage big:hash             # 采样估算，快
redis-cli memory usage big:hash SAMPLES 0   # 逐元素全量统计，慢但准
```

返回值包含：value 本体 + key 的 sds + 一个 dictEntry（源码口径 `usage += sdsZmallocSize(dictGetKey(de)) + dictEntryMemUsage()`）。用它做大 key 巡检比「按元素数」靠谱得多——同样 5000 个元素，listpack 和 hashtable 的内存可能差一个数量级。

### 10.4 大 hash 拆分

hash 转成 hashtable 后每字段 ≈ 64B 起步，百万字段的 hash 就是几百 MB 单 key，还带来 HGETALL 阻塞、DEL 卡顿、迁移卡槽一连串问题。标准拆法：

```text
原：user:10086:cart  （百万字段）
拆：cart:{hash(field) % 100}:10086   → cart:{...}:10086:0 .. 99

写：先算 bucket，HSET cart:{..}:10086:{b} field value
读：知道 field → 直接算 bucket 精确读
全量：对 100 个 key 逐个 HSCAN（游标续传，不阻塞）
```

- 按字段哈希拆：读写都能 O(1) 定位桶，适合「按 field 存取」的购物车/配置类；
- 按业务维度拆（按天/按租户）：适合「整体过期」的时间序列类，顺带把 TTL 也拆到 key 级；
- 配套动作：`UNLINK` 替代 `DEL`、`HSCAN` 替代 `HGETALL`、大 key 监控（[性能排障与大 key 治理](performance-and-troubleshooting.md)）。

### 10.5 什么时候该调阈值

| 调整 | 收益 | 代价 |
| --- | --- | --- |
| 调大 `hash-max-listpack-entries/value` | 更多的 hash 停在 listpack，省内存 | listpack 是 O(N) 线性结构：N 变大后 HGET/HSET 变慢，且单次转换的 memmove 更重 |
| 调小 | 更早进入 hashtable，写更稳 | 小对象白白付出指针开销 |
| `list-max-listpack-size` 从 -2 调到 -1 | 节点更小，随机访问 memmove 更便宜 | 节点数翻倍，指针与碎片开销上升 |
| `list-compress-depth` 0 → 1 | 长时间线/日志省一半内存 | 中段随机访问的解压 CPU |

原则：**先测量（10.1 的方法 + MEMORY USAGE），后调整，每次只动一个参数并观察 latency 和 used_memory 两个指标**。阈值是「数据形状」的函数，别人的最优值不一定适合你的负载。

---

## 11. 高频追问集

**Q1：redisObject 五个字段各是什么？robj 本身多大？**

type 4bit（逻辑类型）、encoding 4bit（物理编码）、lru 24bit（LRU 时钟或 LFU 数据）、refcount（int，含共享/栈对象两个哨兵值）、ptr（int 编码时直接存 long 值）。位域 4B + refcount 4B + ptr 8B = **16 字节**。追问点：lru 一字段两用是 LFU 复用 LRU 空间的技巧。

**Q2：0~9999 的整数为什么会被共享？什么时候不共享？**

启动时预建 `shared.integers[0..9999]`，能解析为 long 且值在池内的 string value 直接指向共享对象，省掉每份 16B robj + sds。不共享的条件要答准：**maxmemory 开启且淘汰策略是 LRU/LFU 系列时**不共享——因为 LRU/LFU 需要每个对象私有的 lru 字段记录访问时间/频率，共享对象整池共用一个 lru。其他策略（random/ttl/noeviction）开了 maxmemory 也照样共享。

**Q3：embstr 的 44 是怎么算出来的？为什么 embstr 只读？**

robj 16B + sdshdr8 3B + 内容 44B + '\0' 1B = 64B，恰好是 jemalloc 的 64 字节尺寸类，一次分配零浪费。只读的原因：embstr 的 sds 指针紧贴 robj 且 alloc == len（无扩容空间），任何扩容都会破坏相邻假设，所以修改类命令（APPEND/SETRANGE）会先把它转成 raw 再改。

**Q4：SDS 的预分配和惰性释放规则？**

扩容时 `len < 1MB` 翻倍、`>= 1MB` 加 1MB（sds.c#_sdsMakeRoomFor，SDS_MAX_PREALLOC），摊薄 realloc 次数到 O(log N)；缩短（sdstrim）只改 len 不还内存（惰性），显式回收走 sdsRemoveFreeSpace/sdsResize。代价是扩容后可能持有大量空闲空间，大字符串场景要留意。

**Q5：渐进式 rehash 期间读和写分别怎么处理？**

读：先查 ht0（跳过 rehashidx 之前的桶，它们保证已迁空），再查 ht1；写：固定插入 ht1，新数据不再进旧表，保证 ht0 只减不增、rehash 必然收敛。rehashidx 既是进度指针也是双表语义的分界线。

**Q6：rehash 每次迁移一个 key 还是一个桶？empty_visits 是什么？**

一个**桶**——桶里整条冲突链一起搬，这是对「每次搬一个键」的常见纠正。empty_visits = n*10：dictRehash 最多连续访问 10n 个空桶就提前返回，防止 rehash 尾期在大量空桶上空转。主动迁移按毫秒级时间预算切（dictRehashMicroseconds），被动迁移挂在每次 dict 操作前。

**Q7：bgsave 期间哈希表还会扩缩容吗？**

会被「劝退」而不是禁止：dict_can_resize 切到 AVOID，扩容要 used ≥ 4×size、缩容要填充率低于 1/32 才放行。原因：fork 后的写时复制会被 rehash 的全量搬移放大，bgsave 子进程内存暴涨。能说出 4 和 1/32 这两个强制阈值是加分项。

**Q8：ziplist 的连锁更新怎么触发？listpack 怎么根治？**

ziplist 每个 entry 存「前驱长度」prevlen，1 字节只够表达 ≤253；前驱从 253 变 254 时后继的 prevlen 要变 5 字节，后继自己变长又可能让再下一个变长——最坏 O(N²)（ziplist.c#__ziplistCascadeUpdate）。listpack 让每个 entry 记录**自己的长度**（尾部 backlen，反序存放），反向遍历不再依赖前驱，连锁更新从结构上不存在。

**Q9：list-max-listpack-size -2 是什么含义？为什么默认 8KB？**

每个 quicklist 节点（内部一个 listpack）最大 8KB；-1~-5 对应 4/8/16/32/64KB（quicklist.c#optimization_level 数组），正数表示按元素个数切分。8KB 是平衡点：节点内 memmove 的 CPU 代价可忽略，指针开销占比又足够低（redis.conf 注释推荐 -1/-2）。

**Q10：intset 升级为什么倒序搬数据？为什么只升不降？**

int16→int32 时每个元素变宽，正序搬会用新数据覆盖还没读出的旧数据，倒序保证「已写区域永远在未读区域后面」；新值必然比全体现有元素都大（或负数时都小），所以直接放头/尾（prepend = value<0），连二分都省了。不降级：intsetRemove 只缩数组，删掉大数也不把 int32 改回 int16——编码转换统一单向，避免抖动。

**Q11：删了元素编码会回退吗？想回退怎么办？**

不会。转换只在写路径判断、删除路径从不回退，防的是「阈值附近反复增删」导致的 O(N) 重编码抖动。想回紧凑编码只有重建 key（DEL 后重写），或等 RDB/AOF 重载时按当前数据重新选编码。这也是「删了数据内存不降」三大原因的第一层（其余两层：SDS 惰性释放、jemalloc 尺寸类/碎片）。

**Q12：HLL 为什么固定 12KB？稀疏编码什么时候转稠密？**

精度由寄存器数 m 决定：P=14 → 16384 个 6bit 寄存器 = 12288B（加 16B 头），与实际基数无关，所以内存是常数、误差恒定 1.04/√16384 ≈ 0.81%。小基数时用 ZERO/XZERO/VAL 游程压缩的稀疏编码；寄存器值超 32（操作码表达不了）或总长超 `hll-sparse-max-bytes`（默认 3000）时转稠密。

**Q13：HEXPIRE 的返回值怎么读？HSET 覆盖字段后 TTL 会怎样？**

HEXPIRE 返回逐字段数组：-2 字段/key 不存在、0 NX/XX/GT/LT 条件不满足、1 设置成功、2 TTL 为 0 或时间在过去（字段被直接删除）。HSET 覆盖字段值会清掉该字段的 TTL（与 key 级 SET 覆盖过期的语义对齐），HPERSIST 显式清除。存储上：listpack 转 listpackex（field-value-ttl 三元组、按 TTL 升序），hashtable 换 dictType 并给字段嵌入 ExpireMeta + 私有 ebuckets（7.4，t_hash.c）。

---

## 12. 参考资料

官方文档：

- OBJECT ENCODING / OBJECT：<https://redis.io/docs/latest/commands/object-encoding/>
- MEMORY USAGE：<https://redis.io/docs/latest/commands/memory-usage/>
- HEXPIRE（语法、NX/XX/GT/LT、返回值、TTL 语义）：<https://redis.io/docs/latest/commands/hexpire/>
- SCAN（迭代保证与 rehash 并存语义）：<https://redis.io/docs/latest/commands/scan/>
- Vector Sets：<https://redis.io/docs/latest/develop/data-types/vector-sets/>
- Redis 7.4 redis.conf（全部阈值默认值）：<https://github.com/redis/redis/blob/7.4/redis.conf>

源码锚点（GitHub redis/redis 7.4 分支）：

- `server.h`：redisObject、LRU_BITS、OBJ_SHARED_INTEGERS、OBJ_SHARED_REFCOUNT、OBJ_ENCODING_* 常量
- `object.c`：tryObjectEncoding（共享整数条件）、createEmbeddedStringObject（44 算式）、trimStringObjectIfNeeded、objectComputeSize（MEMORY USAGE 采样）
- `sds.h`：sdshdr5/8/16/32/64、SDS_MAX_PREALLOC；`sds.c`：_sdsMakeRoomFor、sdstrim、sdsResize
- `dict.h`：dict 双表结构、HASHTABLE_MIN_FILL、DICT_HT_INITIAL_SIZE；`dict.c`：dictRehash、_dictRehashStep、_dictBucketRehash、dictExpandIfNeeded、dictShrinkIfNeeded、dict_can_resize/dict_force_resize_ratio
- `ziplist.c`：ZIP_BIG_PREVLEN、__ziplistCascadeUpdate；`listpack.c`：LP_HDR_SIZE、lpPrev；listpack 规范：<https://github.com/antirez/listpack>
- `quicklist.h` / `quicklist.c`：optimization_level（fill -1~-5 映射）、__quicklistCompress（压缩深度与 LZF）、SIZE_SAFETY_LIMIT
- `intset.c`：intsetUpgradeAndAdd（倒序重写 + 头尾插入）、intsetSearch
- `hyperloglog.c`：HLL_P/HLL_BITS/HLL_DENSE_SIZE、hllSparseToDense
- `t_hash.c`：HFE 设计注释（listpackex 三元组、mstrHashDictTypeWithHFE、ebuckets）；`ebuckets.c`：分桶过期通用结构
- `t_geo.c` / `geohash.c`：geo = zset + 52bit geohash；`stream.h`：stream = 双 rax（消息树 + 消费组树）

其他：

- 《Redis 设计与实现》黄健宏——SDS、dict、ziplist 章节仍是最佳入门，但注意其版本停在 3.x，listpack/quicklist 细节以本文与源码为准。

---

## 附：一页速记

**对象系统**
1. value 是 16 字节的 robj（type/encoding/lru/refcount/ptr），key 是裸 sds；type 与 encoding 双维分离，编码对用户透明。
2. int 编码：能转 long 就转；0~9999 指向共享池——但 maxmemory + LRU/LFU 时不共享（lru 字段要私有）。
3. embstr ≤ 44B：16+3+44+1 = 64，恰好一个 jemalloc 尺寸类；只读，改一次就转 raw。

**SDS**
4. 五种头按长度选型（1/3/5/9/17 字节），type5 不参与扩容。
5. 预分配：< 1MB 翻倍、≥ 1MB +1MB；缩短只改 len（惰性），回收靠 sdsResize。

**dict**
6. 双表 + rehashidx；读双查（跳过已迁桶）、写只进 ht1；迁移单位是桶不是 key。
7. 扩容 1:1、缩容 1:8；bgsave 期间 AVOID——4 倍才强制扩、1/32 才强制缩；empty_visits 防空转；SCAN 靠反向二进制迭代保证不漏。

**紧凑编码**
8. ziplist 连锁更新（prevlen 253/254 边界，最坏 O(N²)）→ listpack 记自身 backlen，彻底根治；7.0 起全面替代。
9. quicklist = 双向链表 + listpack 节点；-1~-5 = 4~64KB（默认 -2）；compress-depth 两端保留、中间 LZF 无损压缩。
10. intset 三档编码只升不降；升级倒序搬 + 头尾插；混入非整数或超 512 个即转 hashtable。

**阈值与单向性**
11. hash 512/64、set 128/64（intset 512）、zset 128/64、embstr 44、HLL 稀疏 3000——以 redis.conf 为准，别背旧口径。
12. 编码转换只在写路径、只升不降；想回退只能重建 key；「删了不降内存」三层排查：编码单向 → SDS 惰性 → 分配器尺寸类。

**扩展类型**
13. bitmap = string 位视图；HLL = 12KB 定长 string（稀疏→稠密，0.81%）；geo = zset + 52bit geohash；stream = rax（消息 ID 树 + 消费组树）+ listpack。

**版本前沿**
14. 7.4 HEXPIRE：listpackex 三元组（TTL 升序）或 hfield+ExpireMeta+ebuckets；HSET 覆盖字段会清 TTL；返回值 -2/0/1/2 逐字段。
15. 8.0 vector sets：VADD/VSIM + HNSW 图 + 量化近似，zset 的「向量版」。

**一句话**
> Redis 的内存优化全在编码二字：小对象进紧凑编码（SDS 小头 / listpack / intset），大对象换索引结构（hashtable / skiplist / quicklist），转换由阈值驱动、方向永远向上——所以内存治理的终极手段永远是「按当前数据重建」。

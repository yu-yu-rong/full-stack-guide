# Map 家族：Hashtable/Properties/EnumMap、Map 默认方法、SortedMap/NavigableMap 与 Map 选型

> 一句话概括：Map 家族的分化来自三条轴——「键怎么定位」（哈希 / 比较器 / ordinal 下标 / 引用相等）、「序是什么」（无序 / 插入序 / 排序 / 声明序）、「并发怎么保证」（无 / 整表锁 / 桶级锁 / 不可变）；
> 本文以 JDK 21 源码为基线，讲清 Map 默认方法的精确语义、Hashtable/Properties/EnumMap 三个「非 HashMap」实现的机制与坑、SortedMap/NavigableMap 的接口语义，最后落到一张选型总表与决策树。

预计阅读时间：大约 120 分钟

所属主题：[Java 集合常见面试题总结](summary.md)

**版本基线**：以 **JDK 21（LTS）** 源码为主基线；**JDK 8 是分水岭**——Map 的 11 个默认方法在 JDK 8 引入，JDK 7 及以前没有这些方法，JDK 7/8 差异单独注明；JDK 9+ 特性（`Map.of`/`ofEntries`/`entry`、`copyOf`、`newHashMap`、SequencedMap 等）在对应小节注明引入版本；JDK 25 为当前最新 LTS（2025-09）。本机源码：JDK 21 Corretto 21.0.6 `lib/src.zip`（`java.base/java/util/…`）、JDK 8u202 `src.zip`（`java/util/…`），另用 Corretto 11.0.24 源码做版本比对。源码锚点用 `类名#方法名` 标注。文中「实测」均在 `/tmp/cxb-collections/map-family/` 用对应 JDK 编译运行通过：JDK 21 用 `corretto-21.0.6/bin/java Demo.java` 单文件模式（反射读 `java.util` 私有字段时加 `--add-opens java.base/java.util=ALL-UNNAMED`），JDK 8 用 `jdk1.8.0_202/bin/javac + java`。HashMap 的 putVal/resize/树化与 computeIfAbsent 实现细节见 [HashMap 源码深度](hashmap-source-deep-dive.md)，ConcurrentHashMap/ConcurrentSkipListMap 源码一律见 [并发容器与阻塞队列](../concurrency/concurrent-collections.md)，本篇不重复展开。

---

## 0. 阅读路线

| 读者 | 建议阅读 | 关注点 |
| --- | --- | --- |
| 初级（1 年内） | 1.1~1.2、2.1~2.5、3.1~3.2、4.7、8.1、9.1 | 方法清单、默认方法怎么用、entrySet 是视图、Hashtable vs HashMap、遍历写法、null 总表 |
| 中级（1~3 年） | 全部，重点 2.3、2.8、4.2~4.4、5.2~5.4、6.2~6.4、7.2~7.3、8.2~8.3 | computeIfAbsent 的 null 语义与版本差异、映射函数禁令、Hashtable 扩容与锁、Properties 编码坑、EnumMap 哨兵、导航 API、遍历顺序与性能 |
| 高级（3 年+） | 2.3（JDK 8 vs 21 实现对照）、2.8、4.5~4.6、5.5、6.5~6.6、7.5、8.2、10 | JDK 8 丢键实测、Recursive update 检测机制、Enumeration vs 迭代器、Properties 内部 CHM 重构、EnumMap 序列化、SequencedMap 落地、HashIterator 源码、选型决策 |
| 选型/架构 | 1.4、4.7、7.4、9、10、11 | 接口实现矩阵、遗留类替代策略、声明类型选择、null 契约、选型总表与决策树、高频追问 |

目录：

1. Map 接口方法清单：按版本分组的速查表
2. JDK 8 默认方法：语义、null 与禁区
3. Map.Entry 与三个视图
4. Hashtable：遗留的线程安全 Map
5. Properties：披着 Hashtable 外壳的 String 配置表
6. EnumMap：枚举键的数组 Map
7. SortedMap 与 NavigableMap：有序接口层
8. Map 遍历：五种写法、顺序与性能
9. null 语义总表
10. Map 选型总表与决策树
11. 高频追问集
12. 参考资料

---

## 1. Map 接口方法清单：按版本分组的速查表

### 1.1 JDK 1.2 基础方法

`Map<K,V>` 接口 `@since 1.2`（JDK 21 `Map.java` 第 161~163 行），不继承 `Collection`——键值对与单元素是两种抽象，`Map` 通过 `keySet()/values()/entrySet()` 三个视图接入 Collection 体系（为什么不继承 Collection 见 [总结 1.4](summary.md)）。基础方法 14 个：

| 方法 | 语义 | 备注 |
| --- | --- | --- |
| `int size()` | 映射数 | 并发实现可能是近似值（CHM 的 `sumCount`） |
| `boolean isEmpty()` | 是否为空 | |
| `boolean containsKey(Object key)` | 键是否存在 | 参数是 `Object` 不是 `K`，允许传任意类型探测 |
| `boolean containsValue(Object value)` | 值是否存在 | 通常 O(n) |
| `V get(Object key)` | 取值 | 返回 null 有二义性：键不存在 / 值为 null |
| `V put(K key, V value)` | 放入，返回旧值 | 旧值为 null 也可能表示「原来映射到 null」 |
| `V remove(Object key)` | 删除，返回旧值 | |
| `void putAll(Map<? extends K, ? extends V> m)` | 批量放入 | 逐个 put 的语义 |
| `void clear()` | 清空 | |
| `Set<K> keySet()` | 键视图 |  backed by map，删键写回 |
| `Collection<V> values()` | 值视图 | 删值写回（删第一个匹配） |
| `Set<Map.Entry<K,V>> entrySet()` | 键值对视图 | `entry.setValue` 写回，见第 3 章 |
| `boolean equals(Object o)` | 按 entrySet 相等 | 跨实现成立，见 3.4 |
| `int hashCode()` | entry hashCode 之和 | 见 3.4 |

### 1.2 JDK 8 默认方法（11 个，必考）

JDK 8 给 `Map` 加了 11 个 `default` 方法（JDK 21 `Map.java` 第 667 行注释 `// Defaultable methods` 起，每个都标 `@since 1.8`）。**JDK 7 没有这些方法**，当年要么手写 check-then-act，要么用 `ConcurrentMap`（JDK 5 起就有 `putIfAbsent/remove(k,v)/replace` 四个原子方法，JDK 8 把它们「下放」到 Map 并补齐 compute/merge 系）。

| 方法 | 一句话语义 | 返回 | 详见 |
| --- | --- | --- | --- |
| `getOrDefault(k, d)` | 取不到给默认值，**不写入** | 值或 d | 2.1 |
| `forEach(BiConsumer)` | 遍历 | void | 2.6 |
| `replaceAll(BiFunction)` | 批量重算值 | void | 2.6 |
| `putIfAbsent(k, v)` | 不存在**或值为 null** 才放 | 旧值或 null | 2.2 |
| `remove(k, v)` | 值匹配才删 | boolean | 2.7 |
| `replace(k, v)` | 存在才替换 | 旧值或 null | 2.7 |
| `replace(k, old, new)` | 旧值匹配才替换 | boolean | 2.7 |
| `computeIfAbsent(k, fn)` | 不存在或为 null 才算并放 | 当前值或 null | 2.3 |
| `computeIfPresent(k, fn)` | 存在且非 null 才重算 | 新值或 null | 2.4 |
| `compute(k, fn)` | 总是调 fn（旧值可为 null） | 新值或 null | 2.4 |
| `merge(k, v, fn)` | 不存在放 v，存在合并 | 新值或 null | 2.5 |

### 1.3 JDK 9/10 静态工厂与 Entry 工具

| API | 引入 | 语义 | 源码锚点（JDK 21） |
| --- | --- | --- | --- |
| `Map.of()` ~ `Map.of(k1,v1,…,k10,v10)` | 9 | 0~10 对不可变 Map，共 11 个重载 | `Map#of`（Map.java:1347 起） |
| `Map.ofEntries(Entry…)` | 9 | 任意条数不可变 Map，配合 `Map.entry` | `Map#ofEntries`（1663） |
| `Map.entry(k, v)` | 9 | 不可变 Entry，**拒绝 null**，不可序列化，value-based | `Map#entry`（1719）→ `KeyValueHolder` |
| `Map.copyOf(map)` | 10 | 不可变快照；已是不可变 Map 则直接返回原对象 | `Map#copyOf`（1742） |
| `Map.Entry.comparingByKey()` / `comparingByValue()`（含 Comparator 重载） | 8 | Entry 比较器，Top-N 排序标配 | `Map.Entry#comparingByKey`（544）等 |
| `Map.Entry.copyOf(entry)` | 17 | Entry 的不可变快照；已是 `KeyValueHolder` 则返回原对象 | `Map.Entry#copyOf`（626） |

不可变 Map 的五条契约（JDK 21 `Map.java` 第 115~145 行 "Unmodifiable Maps" 一节原文归纳）：写操作抛 `UnsupportedOperationException`；拒绝 null 键值（NPE）；创建时拒绝重复键（`IllegalArgumentException`）；**迭代顺序未指定且可能变化**；value-based（不要拿它做同步锁、不要假设身份）。实现细节（`ImmutableCollections.Map1/MapN`、`SALT32L` 随机化）归 [不可变集合与工具类坑](immutable-collections-and-pitfalls.md)，本篇只列 API 与顺序语义（8.3 有实测）。

### 1.4 JDK 21 SequencedMap 与接口实现矩阵

JDK 21 的 **JEP 431（Sequenced Collections）** 新增 `SequencedMap<K,V> extends Map<K,V>`（`SequencedMap.java` 第 125 行，`@since 21`），共 10 个方法：

| 方法 | 默认实现（JDK 21 SequencedMap.java） | 语义 |
| --- | --- | --- |
| `reversed()` | 抽象方法，实现类必须提供 | 逆序**视图**，写穿 |
| `firstEntry()` / `lastEntry()` | 取 entrySet（或 reversed 视图）迭代器首元素，**拷贝**为 `jdk.internal.util.NullableKeyValueHolder`（151~171 行） | 空返回 null；拷贝不可变，`setValue` 抛 UOE |
| `pollFirstEntry()` / `pollLastEntry()` | 同上 + `iterator.remove()`（187~221 行） | 取出并删除，空返回 null |
| `putFirst(k, v)` / `putLast(k, v)` | **默认抛 `UnsupportedOperationException`**（238~259 行） | 显式定位插入，可选操作 |
| `sequencedKeySet()` / `sequencedValues()` / `sequencedEntrySet()` | 包装 keySet/values/entrySet 的 Sequenced 视图（275~351 行） | add/addAll 抛 UOE |

同时 `SortedMap` 改为 `extends SequencedMap`（JDK 21 `SortedMap.java` 第 113 行），并新增 `default putFirst/putLast`（直接抛 UOE，296~313 行，`@since 21`）与 `default reversed()`（返回 `ReverseOrderSortedMapView`，331 行）；`NavigableMap#reversed()` 默认返回 `descendingMap()`（445 行）。**实测类型矩阵**（`NavDemo`，JDK 21.0.6）：

| 实现 | SortedMap | NavigableMap | SequencedMap |
| --- | --- | --- | --- |
| TreeMap | ✅ | ✅ | ✅（经 SortedMap） |
| ConcurrentSkipListMap | ✅ | ✅ | ✅（经 SortedMap） |
| LinkedHashMap | ❌ | ❌ | ✅（直接实现） |
| HashMap / EnumMap / Hashtable / ConcurrentHashMap | ❌ | ❌ | ❌ |

两个易错点：**EnumMap 虽然有声明序，但不实现 SequencedMap**（实测 `instanceof` 为 false）；`TreeMap#putFirst/putLast` 显式覆写为抛 UOE（比较序不支持显式定位，见 [TreeMap 与排序体系 5](treemap-and-comparison.md)），而 `LinkedHashMap` 覆写了 `putFirst/putLast`（`putMode` 标志位复用 put）、但**没有**覆写 `firstEntry/lastEntry/pollFirstEntry/pollLastEntry`（走接口默认实现，返回不可变拷贝）——两篇兄弟专题各有源码走读，本篇不重复。

```mermaid
flowchart TD
    M["Map&lt;K,V&gt; (1.2)"] --> SM["SortedMap (1.2)<br/>JDK 21 起 extends SequencedMap"]
    M --> SQ["SequencedMap (21, JEP 431)"]
    SM --> NM["NavigableMap (1.6)"]
    SM -. "JDK 21 继承" .-> SQ
    NM --> TM["TreeMap"]
    NM --> CSLM["ConcurrentSkipListMap"]
    SQ --> LHM["LinkedHashMap（直接实现）"]
    M --> HM["HashMap / Hashtable / EnumMap /<br/>ConcurrentHashMap / Map.of …"]
```

---

## 2. JDK 8 默认方法：语义、null 与禁区

### 2.1 getOrDefault：只读，不写入

**结论**：`getOrDefault` 是纯读操作，不会把默认值写进 map；且**键存在但值为 null 时返回 null，而不是默认值**。

**机制**（JDK 21 `Map#getOrDefault`，Map.java:689~694）：

```java
default V getOrDefault(Object key, V defaultValue) {
    V v;
    return (((v = get(key)) != null) || containsKey(key))
        ? v
        : defaultValue;
}
```

`containsKey` 兜底正是为了区分「键不存在」与「值为 null」：后者返回映射的 null。实测（`DefaultsDemo`，JDK 21.0.6）：空 map 上 `getOrDefault("a", 0)` 返回 0，之后 `size()==0`、`containsKey("a")==false`。

**边界/代价**：默认实现是 `get` + 可能的 `containsKey` 两次查找，**不保证原子性**（Javadoc `@implSpec` 明确）；并发场景要原子读默认值，用 CHM 的覆写版或 `computeIfAbsent`。想要「取不到就写入默认值」的语义，那是 `putIfAbsent`/`computeIfAbsent`，不是 getOrDefault。

**实践/追问**：`map.getOrDefault(k, 0) + 1` 再 put 回去是经典计数写法，但并发下丢更新——计数用 `merge(k, 1, Integer::sum)`（2.5），高并发计数用 `LongAdder`（见 [并发容器](../concurrency/concurrent-collections.md)）。

### 2.2 putIfAbsent：旧值为 null 也会覆盖

**结论**：`putIfAbsent` 的「absent」判定是 **`get(key) == null`**，不是 `containsKey`——键存在但映射到 null 时，照样覆盖。

**机制**：接口默认实现（`Map#putIfAbsent`，837~844 行）就是 `v = get(key); if (v == null) v = put(key, value); return v;`。HashMap 覆写为 `putVal(hash(key), key, value, true, true)`（`HashMap#putIfAbsent`，1151~1153 行），第三个参数 `onlyIfAbsent=true`；而 `putVal` 里的判定是（HashMap.java:661）：

```java
if (!onlyIfAbsent || oldValue == null)
    e.value = value;
```

即 `onlyIfAbsent` 只保护「非 null 的旧值」，旧值为 null 时仍写入。putVal 完整走读见 [HashMap 源码深度](hashmap-source-deep-dive.md)。实测（`DefaultsDemo`）：

```text
m.put("k", null);
putIfAbsent(k,1) 返回 null   → get(k)=1   （null 旧值被覆盖）
putIfAbsent(k,2) 返回 1      → get(k)=1   （非 null 旧值受保护）
```

**边界/代价**：返回 null 同样有二义性（原来没有 / 原来映射到 null）。默认实现非原子；CHM 的覆写版在桶锁/CAS 内原子执行，且 CHM 禁 null，不存在这个歧义。Hashtable 也覆写为 synchronized 版，但 null value 直接 NPE（4.6）。

**实践/追问**：「putIfAbsent 和 computeIfAbsent 怎么选？」——值是现成的用 putIfAbsent；值要现算（可能昂贵）用 computeIfAbsent，后者只在 absent 时才调函数。

### 2.3 computeIfAbsent：absent 或 null 才计算（必考，含版本澄清）

**结论**：键不存在**或映射为 null** 时调用映射函数；函数返回 null 则**不建映射**、方法返回 null；函数抛异常则原样重抛、不建映射。这套 null 语义 **JDK 8 与 JDK 21 的 Javadoc 完全一致**——网上流传的「JDK 9 改了 computeIfAbsent 的 null 语义」在本机源码中**得不到证实**；真正变的是 HashMap 的**实现**（见下）。

**机制**：JDK 8 `Map.java` 第 893~895 行与 JDK 21 第 987~989 行措辞相同：

> If the specified key is not already associated with a value (or is mapped to `null`), attempts to compute its value using the given mapping function and enters it into this map unless `null`.

接口默认实现（JDK 21 `Map#computeIfAbsent`，1060~1073 行）：`get(key)==null` → `mappingFunction.apply(key)` → 非 null 才 `put`。实测（`DefaultsDemo`，JDK 21）：absent 调函数、present 不调、mapped-to-null 调（函数共调用 2 次）、fn 返回 null 后 `containsKey` 为 false。JDK 8 实测（`Jdk8Demo` A 节）：mapped-to-null 同样重算，行为一致。

**版本差异（实现层，已核实）**：

| 维度 | JDK 8（jdk1.8.0_202 源码 + 实测） | JDK 9+（JDK 11/21 源码证实） |
| --- | --- | --- |
| 映射函数中改 map | **无 modCount 检查**，不抛 CME（`Jdk8Demo` B 节实测：函数里 put 别的 key 成功） | `HashMap#computeIfAbsent` 在 apply 前记 `int mc = modCount`，apply 后 `if (mc != modCount) throw new ConcurrentModificationException()`（JDK 21 HashMap.java:1227~1229；JDK 11 同） |
| 函数触发 resize | **新键会丢**：JDK 8 实现把新节点直接挂到函数执行前捕获的 `tab[i]`（j8 HashMap.java:1138），resize 后旧表被弃。`Jdk8Demo` C 节实测 3 次：`returns 7 | size=21 | containsKey(target)=false` | modCount 检查直接拦截（resize 也改 modCount），抛 CME |
| Javadoc | 无「检测修改」的表述 | `@implSpec` 新增：非并发实现应 best-effort 抛 CME，并发实现应 best-effort 抛 ISE（JDK 21 Map.java:1023~1032） |

「JDK 9 起加入检查」的归属依据：JDK 8 源码无检查、JDK 11 源码有检查，且 SE 9 的 Hashtable javadoc 已出现 "This method will, on a best-effort basis, throw a ConcurrentModificationException if the mapping function modified this map during computation" 的表述（本机未备 JDK 9/10 源码，精确到 9 的归属以此交叉印证）。

**边界/代价**：映射函数应短小、无副作用、**不得修改本 map**（2.8 展开）；函数返回 null 不建映射，所以「计算失败」与「键不存在」无法区分，需要缓存空结果时用哨兵对象或 `Optional` 作值。HashMap 的实现细节（为什么 JDK 8 会丢键、JDK 21 如何复用 putVal 路径）见 [HashMap 源码深度](hashmap-source-deep-dive.md)。

**实践/追问**：三大标准场景——缓存计算结果 `cache.computeIfAbsent(k, this::load)`；多值 Map `map.computeIfAbsent(k, x -> new ArrayList<>()).add(v)`（Javadoc 原例）；分组计数见 2.9。追问「为什么 CHM 的 computeIfAbsent 能当原子缓存用而 HashMap 不能」：CHM 整个方法在桶锁内原子执行、函数至多调一次（per key），HashMap 无并发保证。

### 2.4 computeIfPresent / compute：返回 null 则删除

**结论**：`computeIfPresent` 只在「键存在且值非 null」时调函数；`compute` 无条件调函数（旧值不存在时传 null）。两者的函数返回 null 都**删除该键**（compute 在键本不存在时什么都不做）。

**机制**（JDK 21 `Map#computeIfPresent` 1137~1153、`Map#compute` 1223~1244）：computeIfPresent 是 `get != null → apply → 非 null put / null remove`；compute 是 `oldValue = get → apply(key, oldValue) → newValue 非 null put；newValue null 且 (oldValue != null || containsKey) 则 remove`。注意 compute 的删除条件带 `containsKey` 兜底——键存在但值为 null 时，函数返回 null 也会把这个 null 映射删掉。

实测（`DefaultsDemo` 4 节，JDK 21）：

```text
absent key, fn not called -> null        （computeIfPresent 不调函数）
a*=10 -> 10；a -> null -> null；after {}  （返回 null 删除）
compute new (old=null) -> 5              （compute 对不存在的键也调函数）
compute -> null -> null；after {}
```

**边界/代价**：函数抛异常时映射保持不变（Javadoc 明确）；「返回 null 删除」是 compute 系与 merge 共有的语义，也是 `Collectors.toMap` 底层用 merge 导致 null value NPE 的根源（见 [总结 10.7](summary.md)）。

**实践/追问**：「条件删除」用 `computeIfPresent(k, (k,v) -> v > 0 ? v : null)` 比 get+remove 更紧凑；并发下用 CHM 的覆写版保证原子。

### 2.5 merge：计数标准写法

**结论**：`merge(k, v, fn)`——键不存在**或值为 null** 时直接放入 v（**不调 fn**）；否则调 `fn(oldValue, v)`；结果为 null 则删除该键。**v 与 fn 都不允许为 null**（`Objects.requireNonNull`，Map.java:1323~1324）。

**机制**（JDK 21 `Map#merge`，1321~1334）：

```java
V oldValue = get(key);
V newValue = (oldValue == null) ? value : remappingFunction.apply(oldValue, value);
if (newValue == null) remove(key); else put(key, newValue);
return newValue;
```

实测（`DefaultsDemo` 5 节）：`cnt.merge("a", 1, Integer::sum)` 两次得 `{a=2}`；对值为 null 的键 merge，**fn 不被调用**（demo 里 fn 直接 throw 也没炸），直接放入 7；`merge("a", 1, (o,n) -> null)` 删除 a；`merge("d", null, …)` 抛 NPE。

**边界/代价**：merge 的 value 参数禁 null，所以 `Map<K, Integer>` 里「null 值」与 merge 天然互斥——这正是 `Collectors.toMap` 遇到 null value 抛 NPE 的原因（底层 `map.merge`）。默认实现非原子；CHM 覆写版原子。

**实践/追问**：词频/计数标准写法 `map.merge(word, 1, Integer::sum)`；拼接 `map.merge(k, msg, String::concat)`（Javadoc 原例）。追问「merge 和 compute 的区别」：merge 的 fn 只接收两个值 `(old, new)`、且 absent 时不调 fn；compute 的 fn 接收 `(key, old)`、absent 时也调。计数用 merge 更短，需要 key 参与计算或 absent 也要算时用 compute。

### 2.6 forEach / replaceAll：modCount 检查

**结论**：接口默认版遍历 entrySet 并调 `entry.setValue`；HashMap 覆写版直接扫 table，带 modCount 检查，遍历中结构性修改抛 CME。

**机制**：默认 `forEach`（Map.java:721~735）把 entry 的 `getKey/getValue` 抛出的 ISE 转成 CME；默认 `replaceAll`（771~794）同理，且注释明确「函数抛的 ISE 不算 CME」。HashMap 的覆写版（`HashMap#forEach`/`#replaceAll`）在循环前记 `int mc = modCount`，每轮比对——**JDK 8 就有这个检查**（`Jdk8Demo` D 节实测：replaceAll/forEach 里 put 抛 CME），与 computeIfAbsent 的「JDK 9 才加检查」不同，不要混为一谈。实测（`DefaultsDemo` 9 节）：`f.forEach((k,v) -> f.put("c",3))` 抛 CME。

**边界/代价**：`replaceAll` 只改值不改键，不算结构性修改——函数里只调 `entry.setValue` 是安全的；但函数里 put 新键就是结构修改。CHM 的 forEach 是弱一致遍历，不抛 CME（见 [并发容器](../concurrency/concurrent-collections.md)）。

### 2.7 remove(k,v) / replace：条件语义，告别 check-then-act

**结论**：`remove(k, v)` 与 `replace(k, old, new)` 返回 boolean，「值匹配才操作」；`replace(k, v)` 返回旧值，「键存在才替换」。它们把「先检查后执行」的两步合成一个方法——在并发实现上是原子的，在非并发实现上至少消除了代码层面的竞态窗口。

**机制**（JDK 21 `Map#remove` 880~888、`Map#replace` 930~938/978~984）：条件版用 `Objects.equals(curValue, value)` 比对，且 `curValue == null && !containsKey(key)` 时返回 false——**null 值也能被条件删除/替换**（只要键确实存在）。实测（`DefaultsDemo` 6 节）：

```text
remove(k, "wrong") -> false；remove(k, "v1") -> true
put(k, null) 后 remove(k, null) -> true     （containsKey 兜底）
replace(k, "wrong", "new") -> false；replace(k, "v", "new") -> true
replace("nope", "x") -> null                （键不存在，不写入）
```

**边界/代价**：默认实现仍是 get+put/remove 两步，**不保证原子**（Javadoc `@implSpec` 原话）；要原子必须用 CHM/ConcurrentMap 的覆写版。`replace(k,v)` 与 `put` 的区别只在「键不存在时不写入」，存在时行为相同。

**实践/追问**：分布式锁释放「值是我的 requestId 才删」就是 `remove(k, v)` 语义（Redis 侧用 Lua 保证原子）；状态机 CAS 更新用 `replace(k, oldState, newState)`。

### 2.8 映射函数中修改 map：禁令与两种异常

**结论**：compute/merge 系的映射函数**不得修改本 map**。JDK 9+ 的 HashMap 检测到结构修改抛 `ConcurrentModificationException`；ConcurrentHashMap 检测到「会导致计算永不完成」的递归更新抛 `IllegalStateException("Recursive update")`；**JDK 8 两者都检测不到**——HashMap 静默出错（甚至丢键），CHM 同键递归直接死循环。

**机制与实测**：

- HashMap（JDK 21）：`int mc = modCount; V v = mappingFunction.apply(key); if (mc != modCount) throw new ConcurrentModificationException();`（HashMap.java:1227~1229）。实测（`DefaultsDemo` 7 节）：函数里 `h.put("b",2)` → CME；**只读**（`h.get`）不算结构修改，正常通过。
- ConcurrentHashMap（JDK 21 `ConcurrentHashMap#computeIfAbsent`，1691~1778）：空桶先 CAS 放入 `ReservationNode` 占位再执行函数；函数期间若递归回到同一桶，撞上占位节点 → `throw new IllegalStateException("Recursive update")`（1762~1763 行）；链表路径则在函数返回后检查 `pred.next != null`（1741~1742 行，函数期间别的线程/递归挂了新节点）。实测（`DefaultsDemo` 8 节）：同键递归 → ISE: Recursive update；**改别的 key 允许**（`{a=1, b=2}` 正常）。
- JDK 8 CHM：源码里**没有** "Recursive update" 字符串（全文件 grep 无匹配），ReservationNode 已存在但无检测分支。同键递归时内层调用拿到占位节点，`fh == RESERVED(-3)` 既不进链表分支也不进树分支，`binCount=0` 回到 for 循环开头——**死循环**。实测（`Jdk8Demo chm`，JDK 8u202，12 秒 alarm 包裹）：进程被 SIGALRM 杀死（exit 142），E 节无任何输出。此即 [JDK-8062841](https://bugs.openjdk.org/browse/JDK-8062841)（ConcurrentHashMap.computeIfAbsent stuck in an endless loop，Fix Version 9，经 bugs.openjdk.org 检索核实），随 JDK 9 的 jsr166 批量集成修复；JDK 11/21 源码均有检测。

**边界/代价**：CHM 的 ISE 只挡「可检测的」递归——不同桶的嵌套 computeIfAbsent 可能成功也可能在扩容路径上撞 ISE，行为依赖表状态，不要依赖它；Javadoc 的契约是「must not attempt to update any other mappings of this map」，比实现检测的范围更宽。函数里做 IO、拿别的锁同样危险：CHM 计算期间持桶锁，其他线程更新同桶会阻塞。

**实践/追问**：需要「计算中再查缓存」的递归场景（如斐波那契记忆化），改用显式递归 + 普通 HashMap（单线程）或先算后放；不要在 CHM 的映射函数里递归调用本 map。完整并发语义见 [并发容器与阻塞队列](../concurrency/concurrent-collections.md) 与 [集合的线程安全选型](thread-safe-collections-selection.md)。

### 2.9 三场景选择表：getOrDefault vs computeIfAbsent vs merge

| 场景 | 推荐写法 | 为什么 |
| --- | --- | --- |
| 读默认值（不写） | `map.getOrDefault(k, d)` | 纯读；注意 null 值返回 null 不是 d |
| 计数 / 累加 | `map.merge(k, 1, Integer::sum)` | absent 直接放 1，present 合并；一行无分支 |
| 分组 / 多值 Map | `map.computeIfAbsent(k, x -> new ArrayList<>()).add(v)` | 容器只在 absent 时创建一次，返回值直接链式 add |
| 缓存昂贵计算 | `map.computeIfAbsent(k, this::load)` | 只在 absent 时调函数；present 零开销 |
| 放入现成的值 | `map.putIfAbsent(k, v)` | 值已就绪，不需要函数；语义最直白 |
| 条件更新 / 删除 | `map.computeIfPresent(k, (k,v) -> …)` | 存在才动；返回 null 即删除 |

```mermaid
flowchart TD
    S["要对 map[k] 做操作"] --> Q1{"只是读？"}
    Q1 -- 是 --> GD["getOrDefault(k, d)<br/>不写入"]
    Q1 -- 否 --> Q2{"值现成 or 现算？"}
    Q2 -- 现成 --> Q3{"absent 才放？"}
    Q3 -- 是 --> PIA["putIfAbsent(k, v)"]
    Q3 -- 否 --> Q4{"要合并旧值？"}
    Q4 -- 是 --> MG["merge(k, v, fn)"]
    Q4 -- 否 --> PT["put(k, v)"]
    Q2 -- 现算 --> Q5{"present 时也要重算？"}
    Q5 -- 否 --> CIA["computeIfAbsent(k, fn)"]
    Q5 -- 是 --> Q6{"absent 时也算？"}
    Q6 -- 是 --> CP["compute(k, fn)"]
    Q6 -- 否 --> CIP["computeIfPresent(k, fn)"]
```

---

## 3. Map.Entry 与三个视图

### 3.1 Map.Entry 接口

`Map.Entry<K,V>`（`Map.java` 第 449 行，`@since 1.2`）是键值对的抽象：`getKey()`、`getValue()`、`setValue(V)`（可选操作，返回旧值）。JDK 8 加了四个静态比较器（`comparingByKey()/comparingByValue()` 及接收 Comparator 的重载，544~598 行），JDK 17 加了 `Map.Entry.copyOf`（626 行）。实测 Top-N（`EntryViewDemo` 5 节，JDK 21）：

```java
List<Map.Entry<String, Integer>> top = scores.entrySet().stream()
    .sorted(Map.Entry.<String, Integer>comparingByValue().reversed()
            .thenComparing(Map.Entry.comparingByKey()))
    .limit(3).toList();
// top3 = [carol=95, alice=90, bob=85]   （值降序，同值按键升序）
```

### 3.2 entrySet 是视图：setValue 写回，删除写回

**结论**：`entrySet()/keySet()/values()` 都是 **backed view**，不是拷贝——视图上的结构性修改写回原 map，`entry.setValue` 直接改原 map 的值。

**机制**：HashMap 的 entrySet 迭代器返回的就是 table 里的 `Node` 本身（`HashMap.HashIterator#nextNode`，1601~1611 行，直接返回已有节点，不新建对象），`Node.setValue` 改的就是存储字段。实测（`EntryViewDemo` 1~2 节，JDK 21）：

```text
entry class = java.util.HashMap$Node
for-each 中 e.setValue(100) → map 变为 {a=100, b=2}   （没调 put）
keySet().remove("a")      → {d=4, c=3, b=2}
values().remove(2)        → {d=4, c=3}      （删第一个匹配值的映射）
entrySet().removeIf(…)    → {d=4}
keySet().retainAll([d])   → {d=4}
keySet().clear()          → {}
```

**边界/代价**：视图迭代器支持 `remove`（写回），但**不支持 add**（keySet/values 的 add 抛 UOE，entrySet 同样）；`values().remove(v)` 只删一个匹配映射，值重复时别指望全删。迭代器 remove 之后再读那个 entry 的 getKey/getValue，Javadoc 说行为未定义——HashMap 的 Node 不检查，实测仍能读到旧值（`EntryViewDemo` 6 节），但**不要依赖**。fail-fast 的完整结局清单见 [迭代器与 fail-fast](iterator-fail-fast-and-spliterator.md)。

**实践/追问**：「遍历中改值」用 `entry.setValue` 或 `replaceAll` 是安全的（不算结构修改）；「遍历中删键」用迭代器 remove 或 `entrySet().removeIf`，不要在 for-each 里 `map.remove`。

### 3.3 三种「独立 Entry」：SimpleEntry / SimpleImmutableEntry / Map.entry

| 维度 | `AbstractMap.SimpleEntry` | `AbstractMap.SimpleImmutableEntry` | `Map.entry`（JDK 9） |
| --- | --- | --- | --- |
| 可变性 | 可变（setValue 改自身） | 不可变（setValue 抛 UOE） | 不可变（setValue 抛 UOE） |
| 写回 map | **不写回**（独立对象，与任何 map 无关） | 不写回 | 不写回 |
| null | 允许 | 允许 | **拒绝**（NPE） |
| 序列化 | 可序列化 | 可序列化 | **不可序列化**（Javadoc 明确） |
| 实现类 | `AbstractMap$SimpleEntry` | `AbstractMap$SimpleImmutableEntry` | `java.util.KeyValueHolder` |
| 典型用途 | 临时键值对、需要可序列化的 Entry | 快照、`Map.Entry.copyOf` 的语义参照 | `Map.ofEntries(entry(k,v), …)` |

实测（`EntryViewDemo` 3 节）：`SimpleEntry.setValue(2)` 后原 map 仍 `{k=1}`；`Map.entry("k", null)` 抛 NPE；`Map.Entry.copyOf(Map.entry(...))` 返回**同一实例**（已是 KeyValueHolder）；对 HashMap 的活节点 `Map.Entry.copyOf(nodeEntry)` 得到 KeyValueHolder 快照，`equals` 原节点为 true。

**追问**：「entrySet 里的 entry 能存起来以后用吗？」——HashMap 的 Node 是活引用，map 删除该键后 entry 状态未定义；要保存就 `Map.Entry.copyOf`（JDK 17）或 new SimpleImmutableEntry。TreeMap 的 `firstEntry()` 返回的本就是 `SimpleImmutableEntry` 快照（7.2）。

### 3.4 Map#equals / hashCode 契约

**结论**：两个 Map 相等当且仅当 entrySet 相等（**与实现类、迭代顺序无关**）；Map 的 hashCode 是全部 entry hashCode 的**和**；entry 的 hashCode 是 `key.hashCode() ^ value.hashCode()`（null 按 0）。

**机制**（JDK 21 `AbstractMap#equals` 479~、`AbstractMap#hashCode` 525~530）：

```java
public int hashCode() {
    int h = 0;
    for (Entry<K, V> entry : entrySet())
        h += entry.hashCode();
    return h;
}
```

equals 对 null 值用 `m.get(key)==null && m.containsKey(key)` 消歧（493 行）。`SimpleEntry#hashCode`（717~720）与 `SimpleImmutableEntry#hashCode`（867~870）都是 `(key==null?0:key.hashCode()) ^ (value==null?0:value.hashCode())`。实测（`EntryViewDemo` 4 节）：`HashMap.equals(TreeMap)` 为 true、`TreeMap.equals(Map.of)` 为 true；三者 hashCode 都是 192，等于逐 entry hashCode 求和；`Map.entry("a",1).hashCode()==96=="a".hashCode()^1`。

**边界/代价**：求和意味着**顺序无关**，也意味着碰撞概率比 List 的 31 进制多项式哈希高；自引用 map（值里含自己）的 equals/hashCode/toString 可能栈溢出（Map.java:108~113 Javadoc 明确多数实现不处理）。EnumMap 对同类比较走数组特判（6.4），但对外仍遵守本契约。

---

## 4. Hashtable：遗留的线程安全 Map

### 4.1 继承体系与结构

**结论**：`Hashtable<K,V> extends Dictionary<K,V> implements Map<K,V>, Cloneable, Serializable`（JDK 21 Hashtable.java:135~137，`@since 1.0`），是 JDK 1.0 的原始哈希表，1.2 才 retrofit 进集合框架。底层是 `Entry<?,?>[] table` + **单链表**，无红黑树化。

```java
// Hashtable.java（JDK 21）字段与 Entry
private transient Entry<?,?>[] table;   // 桶数组
private transient int count;            // 元素数（不叫 size）
private int threshold;                  // (int)(capacity * loadFactor)
private float loadFactor;
private transient int modCount = 0;

private static class Entry<K,V> implements Map.Entry<K,V> {  // 1367 行
    final int hash; final K key; V value; Entry<K,V> next;   // 单链表，无 TreeNode
}
```

`Dictionary` 是抽象类（`@since 1.0`），Javadoc 原话（Dictionary.java:39）：**"NOTE: This class is obsolete. New implementations should implement the Map interface, rather than extending this class."** Hashtable 是它唯一还在用的子类。

### 4.2 put/get：原始 hash + 取模，null 直接 NPE

**结论**：Hashtable 的 hash **不做扰动**，直接 `key.hashCode() & 0x7FFFFFFF` 再**对容量取模**；null value 在 put 入口显式 NPE，null key 在 `key.hashCode()` 处隐式 NPE。

**机制**（JDK 21 `Hashtable#put` 473~495、`#get` 379~389）：

```java
public synchronized V put(K key, V value) {
    if (value == null) throw new NullPointerException();   // 值 null：显式检查
    Entry<?,?> tab[] = table;
    int hash = key.hashCode();                             // 键 null：这里隐式 NPE
    int index = (hash & 0x7FFFFFFF) % tab.length;          // 抹符号位 + 取模
    for (Entry<K,V> entry = (Entry<K,V>)tab[index]; entry != null; entry = entry.next)
        if ((entry.hash == hash) && entry.key.equals(key)) { … 替换 … }
    addEntry(hash, key, value, index);
    return null;
}
```

`& 0x7FFFFFFF` 把负 hash 变非负（保证取模结果落在桶范围内），对比 HashMap 的 `h ^ (h >>> 16)` 扰动 + `(n-1) & hash`（`HashMap#hash`，336~339 行）：Hashtable 没有高低位混合， hashCode 高位信息完全浪费；取模（%）比位与（&）慢，且容量不是 2 的幂也只能取模。实测（`HashtableDemo` 2 节）：`put(k,null)`、`put(null,1)`、`get(null)`、`contains(null)`、`remove(null)` 全部 NPE。

**边界/代价**：禁 null 是「实现选择」而非并发必然——Hashtable 用 NPE 表达「不支持」，CHM 禁 null 则是为了消除并发下 get 返回 null 的二义性（9.3）。

### 4.3 容量与 rehash：11 起步，2n+1 扩容

**结论**：默认容量 **11**、负载因子 **0.75**、`threshold = (int)(capacity * loadFactor)`；扩容为 **2n+1**；`count >= threshold` 时触发（先扩容再插入）。

**机制**（JDK 21 `Hashtable#<init>` 216~218、`#addEntry` 437~454、`#rehash` 407~435）：

```java
public Hashtable() { this(11, 0.75f); }
// 构造器：threshold = (int)Math.min(initialCapacity * loadFactor, MAX_ARRAY_SIZE + 1)
// addEntry：if (count >= threshold) { rehash(); 重新定位 }
protected void rehash() {
    int newCapacity = (oldCapacity << 1) + 1;      // 2n+1：11→23→47→95…
    …
    modCount++;
    threshold = (int)Math.min(newCapacity * loadFactor, MAX_ARRAY_SIZE + 1);
    // 迁移：头插法 e.next = newMap[index]; newMap[index] = e;（桶内链表顺序会反转）
}
```

实测（`HashtableDemo` 1 节，反射读 table/threshold）：

```text
new Hashtable(): capacity=11, threshold=8
put 9 个（count>=8）: capacity=23, threshold=17
put 20 个: capacity=47, threshold=35
```

**边界/代价**：`Hashtable(Map)` 构造器容量是 `Math.max(2*t.size(), 11)`（229~232 行），与 HashMap 的 `tableSizeFor` 向上取 2 的幂不同；`Hashtable(int, float)` 允许容量 0（内部改 1），负容量/非正负载因子抛 IAE。rehash 是 `protected`，历史上允许子类覆写（遗留扩展点，新代码不要碰）。2n+1 保持奇数容量，配合取模能让分布略均匀，但本质仍是「非 2 的幂 + 取模」的老路线。

### 4.4 方法级 synchronized：粒度与边界

**结论**：Hashtable 的公开操作方法几乎全部 `synchronized`（锁 this，整表一把锁）；**视图方法不同步**；复合操作不原子；迭代期间别的线程修改仍会 CME。

**机制**：实测（`HashtableDemo` 3 节）：声明方法中 26/41 带 synchronized 修饰符；public 但**不**带 synchronized 的只有 `keySet/values/entrySet/containsValue` 四个——前三个返回缓存的视图对象（视图内的操作方法自己同步），`containsValue` 委托给 synchronized 的 `contains`（337~339 行）。

**边界/代价**：`get` 再 `put` 的 check-then-act 不原子（两个 synchronized 方法之间锁已释放）；`size()` 精确但每次都要拿锁；迭代不是单个方法，`for (var e : ht.entrySet())` 期间其他线程 put 会抛 CME——「线程安全」不等于「遍历安全」。与 CHM 的锁粒度、性能对比归 [集合的线程安全选型](thread-safe-collections-selection.md)，本篇只给结论：整表锁在读写并发下吞吐远低于 CHM 的桶级锁，JDK 21 虚拟线程下 synchronized 还可能 pin 载体线程（见 [总结 11.6](summary.md)）。

### 4.5 keys()/elements()：Enumeration 与 fail-fast 迭代器并存

**结论**：`keys()/elements()` 返回 **Enumeration**（JDK 1.0 遗留 API，**不是** fail-fast）；`keySet()/values()/entrySet()` 的迭代器是 fail-fast。遗留的 `contains(Object value)` 与 `containsValue` 功能相同。

**机制**：`keys()` → `getEnumeration(KEYS)`（273~275 行）；视图迭代器 → `getIterator(type)` → `new Enumerator<>(type, true)`（627~633 行，带 expectedModCount）。`contains(Object value)`（309~323 行）全表扫描值，null 显式 NPE；`containsValue` 直接 `return contains(value)`。实测（`HashtableDemo` 4~5 节）：

```text
keys() is Enumeration: true
contains("1") = true, containsValue("1") = true
迭代器 next 后 put → ConcurrentModificationException
Enumeration 创建后 put → 不抛异常，继续枚举（结果未定义，实测拿到 badc）
```

**实践/追问**：新代码一律用视图迭代器或 forEach；Enumeration 只在对接遗留 API（如 `Properties.propertyNames()`）时出现。面试答「Hashtable 的迭代器是 fail-fast 还是 fail-safe」要分清两套 API：Iterator fail-fast，Enumeration 不保证。

### 4.6 JDK 8 默认方法：覆写为 synchronized，null 仍拒绝

**结论**：Hashtable 把 11 个默认方法全部覆写为 synchronized 版（878~1153 行），语义与接口一致，但 null 限制不变。

实测（`HashtableDemo` 6 节）：`putIfAbsent/merge/computeIfAbsent/getOrDefault/forEach/replaceAll` 的覆写方法均带 synchronized；`putIfAbsent("b", null)` 抛 NPE；`computeIfAbsent("b", k -> null)` 正常返回 null 且不建映射（函数返回 null 不算「放入 null 值」）。

**边界/代价**：synchronized 覆写让单方法原子，但映射函数在锁内执行——函数里再调本 Hashtable 的方法会重入（synchronized 可重入），不会像 CHM 那样抛 ISE，但可能破坏函数假设；函数耗时则整表阻塞。

### 4.7 Hashtable vs HashMap 对比表（必考）

| 维度 | Hashtable | HashMap |
| --- | --- | --- |
| 引入 | 1.0（1.2 实现 Map） | 1.2 |
| 继承 | `Dictionary`（obsolete） | `AbstractMap` |
| 线程安全 | 方法级 synchronized（整表锁） | 无 |
| null key / value | 都不允许（NPE） | 允许 1 个 null key、多个 null value |
| 默认容量 | 11（构造即分配） | 16（首次 put 懒分配） |
| 扩容 | 2n+1 | 2n |
| hash | `hashCode() & 0x7FFFFFFF` 再 % 容量，无扰动 | `h ^ (h>>>16)` 扰动 + `(n-1) & hash` |
| 冲突结构 | 单链表，**无树化** | 链表 + 红黑树（8/6/64） |
| 迭代器 | 视图 Iterator fail-fast；keys/elements 是 Enumeration | fail-fast |
| 遗留 API | `contains(value)`、`keys()`、`elements()` | 无 |
| 性能 | 读写都拿整表锁，并发吞吐低 | 单线程最快路线之一 |
| 推荐 | 遗留兼容；新代码用 HashMap 或 CHM | 单线程首选 |

**Javadoc 推荐原文**（JDK 8u202 Hashtable.java:113~118，JDK 21 同）：

> If a thread-safe implementation is not needed, it is recommended to use **HashMap** in place of Hashtable. If a thread-safe highly-concurrent implementation is desired, then it is recommended to use **ConcurrentHashMap** in place of Hashtable.

**「Hashtable 被 @Deprecated 了吗？」——没有。** JDK 21 源码全文件无 `@Deprecated` 注解（grep 证实），Javadoc 只是「recommended to use … in place of」。它和 `Vector`/`Stack` 一样属于「事实弃用」（discouraged）而非「注解弃用」；`Dictionary` 才是被 Javadoc 明说 obsolete 的那个。面试把「不推荐」说成「@Deprecated」是常见扣分点。

---

## 5. Properties：披着 Hashtable 外壳的 String 配置表

### 5.1 类型真相：extends Hashtable<Object,Object>

**结论**：`Properties extends Hashtable<Object,Object>`（JDK 21 Properties.java:144）——**不是** `<String,String>`。设计上它是 String→String 表，但继承让 `put(任意对象, 任意对象)` 编译运行都通过；类型安全靠 `setProperty/getProperty` 这对「窄门」维持。

**机制**（JDK 21 `Properties#getProperty` 1146~1151、`#setProperty` 229~231）：

```java
public String getProperty(String key) {
    Object oval = map.get(key);
    String sval = (oval instanceof String) ? (String)oval : null;   // 只认 String 值
    Properties defaults;
    return ((sval == null) && ((defaults = this.defaults) != null))
        ? defaults.getProperty(key) : sval;                          // 沿 defaults 递归
}
public synchronized Object setProperty(String key, String value) {
    return put(key, value);        // 返回 Object（Hashtable.put 的旧值），不是 String
}
```

实测（`PropertiesDemo` 1 节，JDK 21）：`getGenericSuperclass()` 输出 `java.util.Hashtable<java.lang.Object, java.lang.Object>`；`p.put("bad", 2)` 成功，`getProperty("bad")` 返回 **null**（instanceof String 不成立），`get("bad")` 返回 2。

### 5.2 Javadoc 警告与「被污染」的实测后果

**Javadoc 原文**（JDK 21 Properties.java:68~78）：

> Because Properties inherits from Hashtable, the **put** and **putAll** methods can be applied to a Properties object. Their use is **strongly discouraged** as they allow the caller to insert entries whose keys or values are not Strings. The **setProperty** method should be used instead. If the **store** or **save** method is called on a "compromised" Properties object that contains a non-String key or value, the call will fail. Similarly, the call to the **propertyNames** or **list** method will fail if it is called on a "compromised" Properties object that contains a non-String key.

实测各 API 对「非 String」的容忍度（`PropertiesDemo` 1 节）：

| API | 非 String **值** | 非 String **键** |
| --- | --- | --- |
| `getProperty(k)` | 返回 null（静默） | 取不到（键不匹配） |
| `stringPropertyNames()` | **过滤掉**（只收键值都是 String 的） | 过滤掉 |
| `propertyNames()` | 正常（只强转键） | **ClassCastException** |
| `store(...)` | **ClassCastException** | ClassCastException |
| `list(...)` | **ClassCastException** | ClassCastException |

**实践/追问**：永远用 `setProperty/getProperty`；把 Properties 当 `Map<String,String>` 用会有 unchecked 警告且不安全。需要类型安全的现代配置，用 `Map.of` 快照或 Spring 的 `Environment`/`@ConfigurationProperties`（松散绑定 + 类型转换 + 校验，见 [Spring 总结](../spring/summary.md)）。

### 5.3 defaults 链：默认配置 + 覆盖

**结论**：`protected volatile Properties defaults`（159 行）构成递归查找链；**只有 getProperty 沿链找**，`containsKey/size/get` 都只看本表。

实测（`PropertiesDemo` 2 节）：defaults 有 host=localhost、port=8080；app 覆盖 port=9090：

```text
app.getProperty("host") = localhost（来自 defaults），但 app.containsKey("host") = false
app.getProperty("port") = 9090（本表），defaults.getProperty("port") = 8080（不受影响）
app.getProperty("none", "fallback") = fallback
app.size() = 1（只算本表）；app.stringPropertyNames() = [port, host]（含 defaults 的键）
```

**边界/代价**：`stringPropertyNames()`（1209~1213 行，`@since 1.6`）返回**不可修改、非 backed** 的快照（`Collections.unmodifiableSet`），含 defaults 中未被覆盖的键；`propertyNames()` 也含 defaults。defaults 链可以多层嵌套，getProperty 递归到底；链太深会栈溢出（理论上），实践中两三层足够。

### 5.4 load/store：编码是最大的坑

**结论**：`load(InputStream)/store(OutputStream)` 固定 **ISO-8859-1**；`load(Reader)/store(Writer)`（`@since 1.6`）走字符流、编码由调用方决定；非 Latin-1 字符用 `\uXXXX` 转义；`loadFromXML/storeToXML` 默认 **UTF-8**。

实测（`PropertiesDemo` 3~5 节，JDK 21）：

```text
UTF-8 字节 "name=张三" 用 load(InputStream) → å¼ ä¸（mojibake，\u00e5\u00bc\u00a0\u00e4\u00b8\u0089）
同一字节用 load(new InputStreamReader(…, UTF-8)) → 张三
load(InputStream) 读 "name=\u5f20\u4e09" → 张三（转义与编码无关）
store(OutputStream)：name=\u5F20\u4E09、path=C\:\\Users\\x、multi=line1\nline2
storeToXML：<?xml version="1.0" encoding="UTF-8"?> + DOCTYPE properties.dtd，中文原样
```

机制要点：`load(InputStream)`（407 行）内部按 ISO-8859-1 逐字节读再处理 `\uXXXX`；`store(OutputStream)`（905 行）经 `saveConvert` 把非 Latin-1 字符转 `\uXXXX`、对 `=:#\` 与换行加反斜杠；注释行带时间戳（实测 `#Mon Nov 30 …`），所以 store 输出**不是幂等的**（做配置快照 diff 时要注意）。`storeToXML(OutputStream, String, Charset)` 重载 `@since 10`（1125~1127 行）。

**实践/追问**：中文 properties 文件两条正路——① 文件存 UTF-8，用 `load(Reader)`（`new InputStreamReader(in, UTF_8)`）；② 文件存 ISO-8859-1 + `\uXXXX`（native2ascii 老路线）。直接 `load(InputStream)` 读 UTF-8 文件必乱码。Spring Boot 的 `application.properties` 默认按 ISO-8859-1 读（沿用 Properties 契约），中文建议放 `application.yml`（UTF-8）或显式转义。

### 5.5 JDK 11/21 的内部重构：数据搬进 ConcurrentHashMap

**结论**：JDK 8 的 Properties 数据直接存在继承的 Hashtable 字段里；**JDK 11/21 已改为内部 `ConcurrentHashMap<Object,Object> map` 字段**，继承的 Hashtable 字段由包私有构造器 `Hashtable(Void)` 跳过初始化（本机 JDK 11 与 21 源码证实；JDK 8 源码无 map 字段。精确引入版本未核实，不晚于 JDK 11）。

**机制**（JDK 21 Properties.java:161~167、Hashtable.java:234~240）：

```java
// Properties：字段注释原文
// Properties does not store values in its inherited Hashtable, but instead
// in an internal ConcurrentHashMap. Synchronization is omitted from
// simple read operations. Writes and bulk operations remain synchronized.
private transient volatile ConcurrentHashMap<Object, Object> map;

// Hashtable：包私有构造器，Properties 专用
Hashtable(Void dummy) {}   // 不初始化 table/threshold/loadFactor
```

实测（`PropertiesDemo` 7 节，反射）：`p.map` 类型 `java.util.concurrent.ConcurrentHashMap`；继承的 `Hashtable.table` 为 **null**；`entrySet()` 是 `Collections$SynchronizedSet` 包 CHM 的 entrySet。类 Javadoc（81~86 行）明确：视图迭代器 **may not fail-fast**，保证按创建时状态遍历一次，可能反映后续修改——即弱一致。

**边界/代价**：读操作（getProperty 等）不再拿整表锁，并发读吞吐提升；写与批量操作仍 synchronized。`@apiNote`（136~137 行）：Properties **不继承负载因子的概念**——内部 CHM 自己管理扩容。这也是「Properties 是线程安全的」（类 Javadoc 132~133 行）在 JDK 11+ 的实现基础。

### 5.6 System.getProperties() 与常见坑清单

`System.getProperties()` 返回的就是 `Properties`（实测类名 `java.util.Properties`）；`System.getenv()` 返回的是 `Collections$UnmodifiableMap`，**不是** Properties。常见坑：

| 坑 | 现象 | 正解 |
| --- | --- | --- |
| `put(k, 非String)` | getProperty 静默返回 null；store 时 CCE | setProperty |
| `load(InputStream)` 读 UTF-8 | 中文 mojibake | load(Reader) 或 \uXXXX |
| 把 defaults 当本表 | containsKey/size 不含 defaults | 用 getProperty/stringPropertyNames |
| store 输出做 diff | 时间戳注释每次不同 | 忽略注释行或自定义写出 |
| 泛型警告 | `Map<String,String> m = props` unchecked | 不要强转；用 stringPropertyNames 重建 |

---

## 6. EnumMap：枚举键的数组 Map

### 6.1 结构：三个字段，下标即 ordinal

**结论**：EnumMap 用「枚举全集数组 + 值数组」实现，`get` 就是 `vals[key.ordinal()]`——无哈希计算、无 Node 对象、无冲突、**永不扩容**。

```java
// EnumMap.java（JDK 21）81~106 行
public class EnumMap<K extends Enum<K>, V> extends AbstractMap<K, V>
    implements java.io.Serializable, Cloneable {        // 注意：不实现 SequencedMap
    private final Class<K> keyType;        // 枚举类型（@serial，序列化携带）
    private transient K[] keyUniverse;     // 枚举全部常量，SharedSecrets 拿共享数组
    private transient Object[] vals;       // vals[i] = universe[i] 的值；null=空槽；NULL=映射到 null
    private transient int size = 0;
}
```

实测（`EnumMapDemo` 1 节，反射）：7 个常量的枚举，`keyUniverse.length == vals.length == 7`；put WED/MON 后 `vals[0]=start, vals[2]=mid, vals[1]=null`；放满 7 个后数组长度仍是 7。`keyUniverse` 经 `getKeyUniverse`（748~751 行）→ `SharedSecrets.getJavaLangAccess().getEnumConstantsShared(keyType)` 取得，**所有同类型 EnumMap 共享同一个数组**，不克隆。

### 6.2 put/get/remove：O(1) 下标操作与 null 哨兵

**结论**：put/get/remove 都是 ordinal 下标直读直写；**允许 null 值**（用 `NULL` 哨兵占位），**不允许 null 键**（put 时 NPE）；get/containsKey 对 null 键与异型键**不抛异常**，返回 null/false。

**机制**（JDK 21 `EnumMap#put` 266~275、`#get` 245~248、`#isValidKey` 313~320、NULL 哨兵 111~128）：

```java
private static final Object NULL = new Object() {
    public int hashCode() { return 0; }                 // 与「null 值 entry hashCode」契约对齐
    public String toString() { return "java.util.EnumMap.NULL"; }
};
private Object maskNull(Object value) { return value == null ? NULL : value; }

public V put(K key, V value) {
    typeCheck(key);                       // key.getClass()：null → NPE；异型 → CCE
    int index = key.ordinal();
    Object oldValue = vals[index];
    vals[index] = maskNull(value);
    if (oldValue == null) size++;
    return unmaskNull(oldValue);
}
public V get(Object key) {
    return isValidKey(key) ? unmaskNull(vals[((Enum<?>)key).ordinal()]) : null;
}
private boolean isValidKey(Object key) {
    if (key == null) return false;
    Class<?> keyClass = key.getClass();
    return keyClass == keyType || keyClass.getSuperclass() == keyType;  // 兼容枚举子类
}
```

实测（`EnumMapDemo` 3 节）：`put(MON, null)` 后 containsKey=true、get=null、size=1，槽里存的是 `EnumMap$1` 哨兵（toString=java.util.EnumMap.NULL，hashCode=0）；`put(null, x)` NPE；`get(null)` 返回 null（不抛）；`containsKey("字符串")` false；raw 类型 put 别的枚举 → CCE "class Color != class Day"。

**边界/代价**：`typeCheck`（738~742 行）只查「运行时类 == keyType 或其父类 == keyType」，所以**枚举常量带类体（匿名子类）也能 put**；但不同枚举类型即使 ordinal 相同也绝不混用。内存是「枚举个数」而非「元素个数」——1000 个常量的枚举只放 1 个值，也要开 1000 长的数组（6.6 有账）。

### 6.3 构造器：类型检查的三种结局

| 构造器 | 行为 | 异常（实测） |
| --- | --- | --- |
| `EnumMap(Class<K>)` | `getKeyUniverse` 取共享数组 | 传**非枚举 Class**（如 String.class）：`getEnumConstantsShared` 返回 null → `new Object[keyUniverse.length]` 处 **NPE**（不是 IAE！） |
| `EnumMap(EnumMap)` | 共享 keyUniverse、克隆 vals、复制 size | — |
| `EnumMap(Map)` | 是 EnumMap → 同上；否则**必须非空**，从首个 key 的 `getDeclaringClass()` 推断 keyType | 空普通 Map → **IllegalArgumentException("Specified map is empty")** |

实测（`EnumMapDemo` 4 节）：`new EnumMap(String.class)` → NPE "Cannot read the array length because this.keyUniverse is null"；`new EnumMap(new HashMap<>())` → IAE；`new EnumMap(HashMap{MON,TUE})` → `{MON=m, TUE=t}`（按 ordinal 重排）。

**追问**：「为什么空 Map 构造要抛异常？」——没有 key 就无法推断 keyType，数组开不出来；这是「类型信息必须显式或可推断」的设计取舍。

### 6.4 迭代、equals 与 hashCode

**迭代**：`EnumMapIterator#hasNext`（514~525 行）`while (index < vals.length && vals[index] == null) index++`——**按 ordinal 升序跳过空槽**，与 put 顺序无关。实测：put 顺序 FRI,MON,WED → keySet `[MON, WED, FRI]`。迭代器 remove 直接置空槽（527~535 行），无 modCount——EnumMap 的迭代器**不是 fail-fast**（结构修改只有 size 变化，数组长度恒定；遍历中 put 新槽可能看到也可能看不到，不抛 CME）。

**equals 特判**（650~694 行）：对方也是 EnumMap → 比 size、keyType，再逐槽比 vals（`hisValue != ourValue && (hisValue == null || !hisValue.equals(ourValue))`）；否则走 Map 契约（null 值用 containsKey 消歧）。实测：`EnumMap.equals(HashMap)` 双向 true，跨实现契约成立。

**hashCode**（700~714 行）：逐槽 `keyUniverse[i].hashCode() ^ vals[i].hashCode()` 求和；NULL 哨兵 hashCode 为 0，恰好等于「值为 null 的 entry」的契约值——哨兵设计连 hashCode 契约都对齐了。

### 6.5 序列化：writeObject/readObject，不是 SerializationProxy

**结论**：EnumMap 用**自定义 `writeObject/readObject`**（766~810 行），**没有** `writeReplace`/SerializationProxy（实测 `getDeclaredMethods` 无 writeReplace）。这一点与 `ImmutableCollections`、`EnumSet` 的代理模式不同，不要记混。

**机制**：writeObject 先 `defaultWriteObject`（写出 `@serial` 的 keyType），再写 size，再按 ordinal 顺序交替写 key/value（跳过空槽，`unmaskNull` 还原 null 值）；readObject 重建 keyUniverse/vals 后逐个 put。实测（`EnumMapDemo` 6 节）：`{MON=null, SUN=rest}` 序列化往返后 containsKey(MON)=true、get(MON)=null，null 值映射完整保留。

**边界/代价**：序列化携带 keyType（Class 对象），跨 ClassLoader 反序列化要求枚举类可见；`clone()`（723~733 行）是浅拷贝：`super.clone()` + `vals.clone()`，值对象不克隆。

### 6.6 性能与内存账、包装与互链

**性能实测**（`EnumMapDemo` 8 节，JDK 21，1000 万次 get，**示意非 JMH**）：JIT 预热后 round 2：EnumMap **20.4 ms** vs HashMap **35.6 ms**。EnumMap 省掉 hash 计算、桶定位、equals 比对，只剩一次数组下标；HashMap 的 `Enum#hashCode` 在 JDK 21 已是懒缓存字段（JDK 8~20 是 `super.hashCode()`，即身份哈希），差距比老版本小，但数组直读仍更快。

**内存实测**（9 节，256 个枚举常量全填入、1000 个 Map 的粗略 retained 差值）：EnumMap **~0.6 KB/个** vs HashMap **~10.1 KB/个**。EnumMap 只有对象头 + 3 个引用 + int + 一个 256 长 Object[]（共享 keyUniverse 不计）；HashMap 要 table 数组 + 256 个 Node（每个 32 字节级）。**反过来**：枚举常量极多而实际映射极少时，EnumMap 的 vals 数组按全集开，可能比 HashMap 更费——选型看「填充率」。

**包装与类型丢失**：`Collections.unmodifiableMap(enumMap)` 返回 `Collections$UnmodifiableMap`（`Collections#unmodifiableMap` 1628~1634 行，只对已是 UnmodifiableMap 的返回原对象），**instanceof EnumMap 变 false**，迭代顺序保留（实测 `[MON, SUN]`），写抛 UOE。需要「不可变且保留 EnumMap 语义」时用 `Map.copyOf`（但会变成 ImmutableCollections.MapN，同样丢类型）或自己封装。EnumMap **不实现 SequencedMap**（实测），尽管它有声明序——JEP 431 没把它纳入。

**互链**：键是枚举、值是「存在性」时用 `EnumSet`（位图，一个 long 装 64 个常量），见 [Set 家族与去重](set-family-and-dedup.md)；EnumMap 与 EnumSet 是「枚举键值对」与「枚举集合」的数组/位图双子星。

---

## 7. SortedMap 与 NavigableMap：有序接口层

### 7.1 SortedMap（JDK 1.2）：范围视图与首尾键

**结论**：SortedMap 在 Map 之上加「全序」契约：迭代按比较顺序，范围视图左闭右开，首尾键 O(log n)（TreeMap）或 O(1) 摊还（CSLM 头部）。

| 方法 | 语义 | 空表行为 |
| --- | --- | --- |
| `Comparator<? super K> comparator()` | 返回比较器；自然排序返回 null | — |
| `SortedMap<K,V> subMap(from, to)` | **[from, to)** 视图 | — |
| `SortedMap<K,V> headMap(to)` | **(-∞, to)** 视图 | — |
| `SortedMap<K,V> tailMap(from)` | **[from, +∞)** 视图 | — |
| `K firstKey()` / `K lastKey()` | 最小/最大键 | **NoSuchElementException** |
| `keySet()/values()/entrySet()` | 有序视图 | — |

实测（`NavDemo` 1 节）：`{1,3,5,7,9}` 上 `subMap(3,7)={3=c,5=e}`、`headMap(5)={1=a,3=c}`、`tailMap(7)={7=g,9=i}`；空表 `firstKey()` 抛 NSEE。

### 7.2 NavigableMap（JDK 6）：导航、poll、降序与显式开闭

**结论**：NavigableMap 补齐「最近匹配」导航与「取出并删除」，是 SortedMap 的严格超集；需要导航能力时**声明 NavigableMap 而不是 SortedMap**。

| 方法组 | 方法 | 语义（实测 probe 表见下） |
| --- | --- | --- |
| 最近匹配 | `lowerEntry/lowerKey`（严格小于）、`floorEntry/floorKey`（≤）、`ceilingEntry/ceilingKey`（≥）、`higherEntry/higherKey`（严格大于） | 无匹配返回 null |
| 首尾快照 | `firstEntry()/lastEntry()` | 空返回 **null**（对比 firstKey 抛 NSEE）；TreeMap 返回 `SimpleImmutableEntry` 快照，setValue 抛 UOE |
| 取出并删 | `pollFirstEntry()/pollLastEntry()` | 空返回 null |
| 降序 | `descendingMap()`、`descendingKeySet()`、`navigableKeySet()` | 视图 |
| 显式开闭 | `subMap(from, fi, to, ti)`、`headMap(to, incl)`、`tailMap(from, incl)` | 布尔参数控制端点包含 |

实测（`NavDemo` 2 节，键 {1,3,5,7,9}）：

```text
probe  5: lower=3  floor=5  ceiling=5  higher=7
probe  6: lower=5  floor=5  ceiling=7  higher=7
probe  0: lower=null floor=null ceiling=1 higher=1
probe 10: lower=9  floor=9  ceiling=null higher=null
subMap(3,false,7,true) = {5=e, 7=g}
pollFirstEntry=1=a, pollLastEntry=9=i → 剩 {3,5,7}
empty.pollFirstEntry() = null；empty.firstEntry() = null；empty.firstKey() → NSEE
firstEntry class = SimpleImmutableEntry，setValue → UnsupportedOperationException
```

**边界/代价**：「Navigable 系 poll*/firstEntry 返回 null，Sorted 系 firstKey/lastKey 抛 NSEE」是高频对照（[TreeMap 专题 5](treemap-and-comparison.md) 有完整表）。lower/floor/ceiling/higher 四个词记住「严格/非严格 × 下/上」即可，不必死背。

### 7.3 范围视图是 backed view：写穿与越界

**结论**：subMap/headMap/tailMap 返回的是原 map 的**受限视图**，视图上的修改写回全表；往视图里放范围外的键抛 `IllegalArgumentException("key out of range")`。

实测（`NavDemo` 3 节）：`sub=subMap(3,7)` 上 `sub.put(4,"d")`、`sub.remove(3)`，全表同步变化；`nm.put(6,"f")` 后 sub 自动包含 6；`sub.put(8,"h")` → IAE(key out of range)；`sub.get(8)` 正常返回 null（读不限制）。TreeMap 视图的实现（AscendSubMap/DescendingSubMap 与 fence 机制）见 [TreeMap 与排序体系](treemap-and-comparison.md)。

### 7.4 实现类与声明类型

JDK 标准库里 NavigableMap 只有两个实现：**TreeMap**（红黑树，单线程）与 **ConcurrentSkipListMap**（跳表，并发无锁，O(log n)）。源码分别见 [TreeMap 与排序体系](treemap-and-comparison.md) 与 [并发容器与阻塞队列](../concurrency/concurrent-collections.md)，本篇只给接口层结论。实测（`NavDemo` 5 节）：同一个 CSLM 实例，声明为 SortedMap 只能调 subMap/firstKey 等；声明为 NavigableMap 才能调 ceilingKey/descendingMap——**接口声明决定可用 API，按需声明 NavigableMap**。

### 7.5 JDK 21：SortedMap 接入 SequencedMap

JDK 21 起 `SortedMap extends SequencedMap`（1.4 已述）。对 TreeMap：`reversed()` 走 `NavigableMap#reversed()` 默认实现 → `descendingMap()`（实测 `m.reversed() == m.descendingMap()` 为 true，见兄弟专题）；`putFirst/putLast` 抛 UOE；`firstEntry/lastEntry/poll*` 是既有 NavigableMap 方法（返回快照/活操作）。对 LinkedHashMap：直接实现 SequencedMap，`putFirst/putLast` 可用、`firstEntry` 等走默认实现返回不可变拷贝——两篇兄弟专题各有专章，此处只强调**接口语义**：SequencedMap 的「序」是 encounter order（插入序或比较序），`putFirst/putLast` 是「显式定位」可选操作，比较序的实现天然不支持。

---

## 8. Map 遍历：五种写法、顺序与性能

### 8.1 五种写法

```java
Map<String, Integer> m = …;
// ① entrySet for-each（需要键和值时的首选）
for (Map.Entry<String, Integer> e : m.entrySet()) { use(e.getKey(), e.getValue()); }
// ② forEach(BiConsumer)（JDK 8，lambda 简洁）
m.forEach((k, v) -> use(k, v));
// ③ keySet + get（只要键时合理；要值则多一次查找）
for (String k : m.keySet()) { use(k, m.get(k)); }
// ④ values（只要值）
for (Integer v : m.values()) { use(v); }
// ⑤ Stream（需要过滤/映射/聚合/并行）
int sum = m.entrySet().stream().mapToInt(Map.Entry::getValue).sum();
```

### 8.2 为什么 entrySet 更优：HashIterator 直接返回已有 Node

**结论**：对 HashMap，entrySet 迭代**不分配新对象**（迭代器返回 table 里现成的 Node），keySet+get 每个键都要**重新哈希定位**一次——多一倍查找。

**机制**（JDK 21 `HashMap.HashIterator#nextNode`，1601~1611 行）：

```java
final Node<K,V> nextNode() {
    Node<K,V>[] t;
    Node<K,V> e = next;
    if (modCount != expectedModCount) throw new ConcurrentModificationException();
    if (e == null) throw new NoSuchElementException();
    if ((next = (current = e).next) == null && (t = table) != null)
        do {} while (index < t.length && (next = t[index++]) == null);  // 扫到下一个非空桶
    return e;                       // 直接返回存储节点，零分配
}
```

keySet 迭代器同样返回 Node 的 key，但随后 `m.get(k)` 要走 `hash(k) → 定位桶 → 链表/树比对` 完整一遍。forEach 的 HashMap 覆写版直接扫 table 调 `action.accept(e.key, e.value)`，连迭代器对象都省了。TreeMap 的 entrySet 迭代走中序后继，keySet+get 则是两次 O(log n) 树查找，差距同理。

**边界/代价**：「entrySet 一定比 keySet 快」只在**同时要键和值**时成立；只要键时 keySet 迭代与 entrySet 迭代等价（都零分配），别为了「政治正确」多取一个值。Stream 有流水线与装箱开销，小 map 上未必比 for-each 快（8.4 实测）。

### 8.3 顺序性：五种实现五种序

| 实现 | 迭代顺序 | 依据 |
| --- | --- | --- |
| HashMap | **table 桶序**（哈希决定，与插入无关） | 迭代器从桶 0 扫到桶 n-1 |
| LinkedHashMap | 插入序（或访问序） | before/after 双向链表，见 [LinkedHashMap 与 LRU](linkedhashmap-and-lru.md) |
| TreeMap | 比较器升序（中序） | 红黑树中序遍历 |
| EnumMap | **ordinal 声明序** | 数组下标递增（6.4） |
| Map.of / copyOf | **未指定，跨 JVM 运行随机** | `ImmutableCollections.SALT32L` 每 JVM 随机（59/84 行），`REVERSE` 由 SALT 奇偶决定 |

实测（`IterDemo` 2 节 + `OfOrder` 三次独立运行，JDK 21）：

```text
HashMap      : [banana, date, apple, cherry]
LinkedHashMap: [banana, apple, cherry, date]
TreeMap      : [apple, banana, cherry, date]
EnumMap      : [VENUS, EARTH, MARS]（声明序 MERCURY,VENUS,EARTH,MARS 中存在的三个）
Map.of  run1 : [banana, date, cherry, apple]
Map.of  run2 : [banana, date, cherry, apple]   （同一 JVM 内稳定）
Map.of  run3 : [apple, cherry, date, banana]   （换 JVM 就变）
```

**实践/追问**：需要稳定顺序就 LinkedHashMap/TreeMap；`Map.of` 的顺序**连「同一 JDK 版本内稳定」都不保证**（SALT 随机化是故意的，防止用户依赖顺序），序列化/缓存键/测试断言都不要依赖它。HashMap 的桶序在扩容后也会变（20 键实测 `[k0..k5, k11, k6, k10, k7, k13, …]`）。

### 8.4 计时示意（非 JMH）

`IterDemo` 3 节：100 万条 `HashMap<Integer,Integer>`（`HashMap.newHashMap(N)` 预分配，JDK 19），五种遍历各 5 轮求和，JDK 21.0.6，本机单次运行（**示意，非 JMH，受 JIT/GC/调度影响**）：

| 轮次 | for-each entrySet | forEach | keySet+get | values | stream |
| --- | --- | --- | --- | --- | --- |
| round 0（冷） | 24.4 ms | 10.4 ms | 15.3 ms | 17.5 ms | 8.5 ms |
| round 3（热） | 2.3 ms | 2.0 ms | 6.0 ms | 2.4 ms | 3.2 ms |
| round 4（热） | 2.3 ms | 1.8 ms | 6.6 ms | 2.7 ms | 3.2 ms |

热身后的稳定结论：**entrySet ≈ forEach ≈ values（2~3 ms）< stream（~3 ms）< keySet+get（~6 ms，约 2~3 倍）**。keySet+get 的额外查找成本与 8.2 的源码分析一致；冷启动轮次排名混乱，正是「不要用单次计时下性能结论」的活教材。要严谨数据请上 JMH。

---

## 9. null 语义总表

### 9.1 总表（实测 NullDemo，JDK 21.0.6）

| 实现 | put(null, v) | put(k, null) | get(null) | containsKey(null) | null key 机制 |
| --- | --- | --- | --- | --- | --- |
| HashMap | ✅ | ✅ | ✅ | ✅ | `hash(null)=0` → 0 号桶（HashMap.java:338） |
| LinkedHashMap | ✅ | ✅ | ✅ | ✅ | 继承 HashMap |
| WeakHashMap | ✅ | ✅ | ✅ | ✅ | `NULL_KEY` 哨兵（WeakHashMap.java:271） |
| IdentityHashMap | ✅ | ✅ | ✅ | ✅ | `NULL_KEY` 哨兵（IdentityHashMap.java:201） |
| EnumMap | **NPE** | ✅（NULL 哨兵） | 返回 null（不抛） | false（不抛） | put 走 typeCheck → key.getClass() NPE；get 走 isValidKey |
| Hashtable | **NPE** | **NPE** | **NPE** | **NPE** | 显式/隐式检查（4.2） |
| Properties | **NPE** | **NPE** | **NPE** | **NPE** | JDK 21 内部 CHM 拒绝 |
| ConcurrentHashMap | **NPE** | **NPE** | **NPE** | **NPE** | 入口 requireNonNull |
| ConcurrentSkipListMap | **NPE** | **NPE** | **NPE** | **NPE** | 比较器无法处理 null |
| TreeMap（自然排序） | **NPE** | ✅ | **NPE** | **NPE** | compare(key,key) 强转 Comparable 失败 |
| TreeMap（nullsFirst） | ✅ | ✅ | ✅ | ✅ | 比较器显式支持 null |
| Map.of / copyOf | **NPE**（工厂参数即拒绝） | **NPE** | — | — | 不可变契约 |

WeakHashMap/IdentityHashMap 的哨兵与引用语义细节归 [哈希契约与键设计](hash-contract-and-special-maps.md)。

### 9.2 TreeMap：自然排序 NPE，nullsFirst 放行

**机制**：TreeMap 空树第一个 put 走 `addEntryToEmptyMap`，先调 `compare(key, key)` 做「type (and possibly null) check」（源码注释原话）——自然排序下 `((Comparable) null).compareTo(...)` 抛 NPE；有 Comparator 时 null 交给比较器决定。`Comparator.nullsFirst(...)` 包装后 null 排最前。实测（`NullDemo`）：

```text
new TreeMap(nullsFirst(naturalOrder())): {null=0, a=1, b=2}
get(null)=0, containsKey(null)=true, firstKey()=null, lowerKey("a")=null, remove(null)=0
```

完整走读（含 getEntry 的 requireNonNull、JDK 8 写法差异）见 [TreeMap 与排序体系 2~3](treemap-and-comparison.md)。

### 9.3 并发容器为什么禁 null：二义性无法原子消歧

单线程 HashMap 里 `get(k)==null` 可以用 `containsKey(k)` 消歧；并发下 get 与 containsKey 之间 map 可能被改，**两步消歧不原子**，「键不存在」与「值为 null」永远分不清——Doug Lea 因此直接禁止（CHM 作者注释口径，见 [并发容器](../concurrency/concurrent-collections.md)）。Hashtable 禁 null 是更早的实现选择（NPE 表达不支持），与并发二义性无关但结果一致。**实践**：并发 Map 需要「空值」语义时用哨兵对象或 `Optional` 作值；`computeIfAbsent` 返回 null 在 CHM 里只表示「没算出来/没放」，无歧义。

---

## 10. Map 选型总表与决策树

### 10.1 选型总表（资深层）

| 实现 | 序 | null key/value | 线程安全 | get/put 复杂度 | 内存特点 | 典型场景 | 主要的坑 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| HashMap | 无序（桶序） | 允许/允许 | 否 | O(1) 摊还，最坏 O(log n)（树化） | Node + table | 单线程通用首选 | 并发丢数据；可变 key；初始容量 |
| LinkedHashMap | 插入序/访问序 | 允许/允许 | 否 | O(1) | 多 before/after 两引用 | LRU、保序输出 | accessOrder 下 get 改序 → 遍历 CME |
| TreeMap | 比较序 | 自然排序禁/nullsFirst 可；值允许 | 否 | O(log n) | Entry 三引用+颜色 | 范围查询、排行榜、floor/ceiling | compareTo 与 equals 不一致；视图越界 IAE |
| EnumMap | ordinal 声明序 | 禁/允许（哨兵） | 否 | O(1) 数组直读 | 按枚举全集开数组 | 枚举键配置/状态表 | 填充率低时浪费；包装丢类型 |
| IdentityHashMap | 无序 | 允许/允许 | 否 | O(1) | 线性探测，无 Node | 按引用去重、序列化图、ThreadLocal 类场景 | 用 == 不用 equals；String 字面量陷阱 |
| WeakHashMap | 无序 | 允许/允许 | 否 | O(1) | 弱引用 key + ReferenceQueue | 规范化映射、缓存元数据 | key 被 GC 后条目消失；值强引用 key 会泄漏 |
| Hashtable | 无序 | 禁/禁 | 整表 synchronized | O(1) 摊还 | 单链表无树化 | 遗留 API 兼容 | 整表锁；复合操作不原子；不推荐新用 |
| Properties | 无序 | 禁/禁 | 是（JDK 11+ 读无锁） | O(1) | 内部 CHM | .properties 配置、System 属性 | put 非 String；load 编码；defaults 只走 getProperty |
| ConcurrentHashMap | 无序 | 禁/禁 | CAS+桶头锁 | O(1) 摊还 | Node + CounterCell | 并发通用首选 | size 弱一致；映射函数禁递归；禁 null |
| ConcurrentSkipListMap | 比较序 | 禁/禁 | 无锁跳表 | O(log n) | 多层索引节点 | 并发有序/范围查询 | 内存高于 TreeMap；size 弱一致 |
| Map.of / copyOf | 随机（SALT） | 禁/禁 | 不可变即安全 | O(1)（MapN 探测） | 紧凑数组 | 常量表、配置快照、返回不可变视图 | 顺序不可依赖；拒 null；重复键 IAE |
| HashMap.newHashMap(n)（JDK 19） | 同 HashMap | 同 HashMap | 否 | 同 HashMap | 预分配 ceil(n/0.75) 容量 | 已知规模的批量构建 | 只是容量工厂，不是新实现 |

IdentityHashMap/WeakHashMap 源码见 [哈希契约与键设计](hash-contract-and-special-maps.md)；CHM/CSLM 源码见 [并发容器与阻塞队列](../concurrency/concurrent-collections.md)；不可变实现见 [不可变集合与工具类坑](immutable-collections-and-pitfalls.md)。`newHashMap` 的容量公式是 `(int) Math.ceil(numMappings / 0.75)`（`HashMap#calculateHashMapCapacity`，2563~2565 行，`@since 19`），构造器再 `tableSizeFor` 向上取 2 的幂——`newHashMap(12)` 得容量 16、阈值 12，放 12 个不扩容；负数抛 IAE。

### 10.2 决策树

```mermaid
flowchart TD
    A["需要一个 Map"] --> B{"键是枚举？"}
    B -- 是 --> B1{"填充率高？"}
    B1 -- 是 --> EM["EnumMap"]
    B1 -- 否 --> HM0["HashMap（避免全集数组浪费）"]
    B -- 否 --> C{"多线程共享？"}
    C -- 是 --> C1{"需要排序/范围？"}
    C1 -- 是 --> CSLM["ConcurrentSkipListMap"]
    C1 -- 否 --> C2{"启动后不变？"}
    C2 -- 是 --> IMM["Map.of / Map.copyOf"]
    C2 -- 否 --> CHM["ConcurrentHashMap"]
    C -- 否 --> D{"需要排序/导航？"}
    D -- 是 --> TM["TreeMap（声明 NavigableMap）"]
    D -- 否 --> E{"需要插入序/访问序/LRU？"}
    E -- 是 --> LHM["LinkedHashMap"]
    E -- 否 --> F{"按引用相等？key 可被 GC？"}
    F -- 引用 --> IHM["IdentityHashMap"]
    F -- 弱键 --> WHM["WeakHashMap"]
    F -- 否 --> G{"读 .properties 配置？"}
    G -- 是 --> PR["Properties（setProperty/getProperty）"]
    G -- 否 --> HM["HashMap（已知规模用 newHashMap(n)）"]
```

### 10.3 什么时候不该用 Map

- **高并发计数**：`Map<K, LongAdder>` + `computeIfAbsent(k, x -> new LongAdder()).increment()` 优于 `Map<K, Long>` 的 merge 自旋（CHM javadoc 原例）；纯计数甚至不需要 Map，见 [CAS 与原子类](../concurrency/cas-and-atomic-classes.md)。
- **原始类型键的海量映射**：`Map<Integer, V>` 每个键装箱一个 Integer；考虑 fastutil 的 `Int2ObjectOpenHashMap`（原始类型开放寻址，省装箱与 Node）——第三方库，一句话点到为止。
- **键值对永远只有几条且固定**：record + switch 或枚举方法可能比 Map 更直白；Map 是「动态键集合」的工具，键集合编译期已知时未必需要它。
- **需要持久化/跨进程共享**：Map 是进程内结构，分布式场景用 Redis/数据库，别把本地 Map 当共享存储。

---

## 11. 高频追问集

**Q1：HashMap 和 Hashtable 的区别？**
期望答案：线程安全（无 vs 方法级 synchronized 整表锁）、null（允许 1 个 null key/多 null value vs 都 NPE）、继承（AbstractMap vs Dictionary）、容量与扩容（16 懒加载/2n vs 11/2n+1）、hash（扰动+位与 vs 原始 hashCode&0x7FFFFFFF 取模）、结构（链表+红黑树 vs 纯单链表）、遗留 API（无 vs contains/keys/elements）。Hashtable 没有被 @Deprecated，只是 Javadoc 推荐用 HashMap/CHM 替代。

**Q2：Properties 为什么不推荐 put？**
期望答案：Properties extends Hashtable<Object,Object>，put 能塞非 String 键值；getProperty 只认 String 值（instanceof 判断），非 String 值静默返回 null；store/list/propertyNames 遇到非 String 会 CCE。Javadoc 原话 strongly discouraged，应该用 setProperty/getProperty。

**Q3：EnumMap 为什么快？**
期望答案：vals 数组按 ordinal 下标直读，无哈希计算、无冲突、无 Node 分配、永不扩容；内存是枚举全集数组（共享 keyUniverse）而非每元素一个节点。代价：按全集开数组，填充率低时浪费；null 值用 NULL 哨兵；不实现 SequencedMap。

**Q4：Map 遍历哪种快、为什么？**
期望答案：同时要键值时 entrySet for-each / forEach 最优——HashMap 的 HashIterator 直接返回 table 里现成的 Node，零分配；keySet+get 每个键重新哈希定位，实测热身后约 2~3 倍耗时。只要值用 values，只要键用 keySet。Stream 有流水线开销，小 map 未必快；计时要 JMH，单次示意不作数。

**Q5：getOrDefault 和 computeIfAbsent 的区别？**
期望答案：getOrDefault 纯读不写入，键存在但值为 null 时返回 null 不是默认值；computeIfAbsent 在 absent 或 null 时调函数并写入（函数返回 null 则不写），present 时零开销。前者读默认值，后者惰性初始化/缓存。

**Q6：merge 怎么用？value 能为 null 吗？**
期望答案：`map.merge(k, 1, Integer::sum)` 计数；absent 或旧值 null 时直接放 value（不调 fn），否则 fn(old, value)，结果 null 删除键。value 与 fn 都禁 null（requireNonNull）——这也是 Collectors.toMap 遇 null value NPE 的根源。

**Q7：entrySet 是拷贝吗？setValue 写回吗？**
期望答案：是 backed view 不是拷贝；HashMap 的 entry 就是存储 Node，setValue 直接写回；keySet/values/entrySet 的 remove/clear/retainAll 都写回。Map.Entry.copyOf（JDK 17）/SimpleImmutableEntry 才是快照；TreeMap.firstEntry 返回的本就是快照。

**Q8：Map.of 的遍历顺序？**
期望答案：未指定且跨 JVM 随机——ImmutableCollections 用每 JVM 随机的 SALT32L 决定探测起点与 REVERSE。同一 JVM 内稳定，换进程就变。要顺序用 LinkedHashMap/TreeMap，不要依赖 Map.of 顺序做断言或缓存键。

**Q9：TreeMap 允许 null key 吗？**
期望答案：自然排序不允许——空树第一个 put 在 compare(key,key) 处 NPE；用 Comparator.nullsFirst/nullsLast 包装后允许，null 排最前/最后。null value 始终允许。对比 HashMap 允许 1 个 null key（hash=0 落 0 号桶）。

**Q10：SortedMap 和 NavigableMap 的区别？**
期望答案：SortedMap（1.2）给全序+左闭右开范围视图+firstKey/lastKey（空抛 NSEE）；NavigableMap（1.6）加 lower/floor/ceiling/higher 最近匹配、pollFirst/pollLast（空返回 null）、descendingMap、显式开闭重载。实现只有 TreeMap 与 ConcurrentSkipListMap；需要导航就声明 NavigableMap。JDK 21 起 SortedMap extends SequencedMap。

**Q11：ConcurrentHashMap 和 Hashtable 的区别？**
期望答案：锁粒度（CAS+桶头 synchronized vs 整表锁）、读是否加锁（CHM 读无锁 vs Hashtable get 也 synchronized）、null（都禁，但 CHM 是为消除并发二义性）、迭代器（弱一致不抛 CME vs fail-fast）、size（近似 vs 精确）、复合操作（CHM 原子方法 vs Hashtable 不原子）。源码与性能对比见 [并发容器](../concurrency/concurrent-collections.md) 与 [线程安全选型](thread-safe-collections-selection.md)。

**Q12：computeIfAbsent 的映射函数里能改 map 吗？**
期望答案：不能。JDK 9+ HashMap 检测 modCount 变化抛 CME；CHM 检测递归更新抛 IllegalStateException("Recursive update")（ReservationNode 占位检测）；JDK 8 两者都检测不到——HashMap 可能丢键（函数触发 resize 时新节点挂进旧表），CHM 同键递归死循环（JDK-8062841，JDK 9 修复）。函数应短小、无副作用、不改本 map。

**Q13：computeIfAbsent 的 null 语义 JDK 9 变过吗？**
期望答案：Javadoc 语义没变——JDK 8 与 21 都是「absent 或映射为 null 才计算，函数返回 null 不建映射」。变的是实现：JDK 9 起 HashMap 加 modCount 检查（JDK 8 无检查且 resize 会丢键），CHM 加递归检测。把「实现加固」说成「null 语义变更」是以讹传讹。

**Q14：Hashtable 的 keys() 和 keySet().iterator() 一样吗？**
期望答案：不一样。keys()/elements() 返回 JDK 1.0 的 Enumeration，不 fail-fast，修改后结果未定义；keySet/values/entrySet 的 Iterator 是 fail-fast（expectedModCount），修改后 next 抛 CME。新代码用视图迭代器；contains(value) 与 containsValue 功能相同，前者是遗留命名。

---

## 12. 参考资料

- Oracle JDK 21 API · Map：<https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/Map.html>
- Oracle JDK 21 API · SequencedMap：<https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/SequencedMap.html>
- Oracle JDK 21 API · Hashtable：<https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/Hashtable.html>
- Oracle JDK 21 API · Properties：<https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/Properties.html>
- Oracle JDK 21 API · EnumMap：<https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/EnumMap.html>
- Oracle JDK 21 API · NavigableMap：<https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/NavigableMap.html>
- JEP 431: Sequenced Collections：<https://openjdk.org/jeps/431>
- JDK-8062841（ConcurrentHashMap.computeIfAbsent stuck in an endless loop，Fix Version 9）：<https://bugs.openjdk.org/browse/JDK-8062841>（经 WebSearch 检索核实；本机直接访问 bugs.openjdk.org 可能 403）
- SE 9 Hashtable javadoc（best-effort CME 表述，佐证 JDK 9 归属）：<https://docs.oracle.com/javase/9/docs/api/java/util/Hashtable.html>
- 本文源码锚点（JDK 21 Corretto 21.0.6 `lib/src.zip`，java.base/java/util/）：`Map#getOrDefault`/`#forEach`/`#replaceAll`/`#putIfAbsent`/`#remove`/`#replace`/`#computeIfAbsent`/`#computeIfPresent`/`#compute`/`#merge`/`#of`/`#ofEntries`/`#entry`/`#copyOf`、`Map.Entry#comparingByKey`/`#copyOf`、`SequencedMap#firstEntry`/`#pollFirstEntry`/`#putFirst`/`#sequencedKeySet`、`SortedMap#putFirst`/`#reversed`、`NavigableMap#reversed`、`HashMap#hash`/`#putIfAbsent`/`#computeIfAbsent`/`#newHashMap`/`#calculateHashMapCapacity`/`HashIterator#nextNode`、`Hashtable#put`/`#get`/`#rehash`/`#addEntry`/`#contains`/`#keys`/`#getIterator`、`Dictionary`（obsolete 注）、`Properties#getProperty`/`#setProperty`/`#stringPropertyNames`/`#load`/`#store`/`#storeToXML`、`EnumMap#put`/`#get`/`#isValidKey`/`#typeCheck`/`#getKeyUniverse`/`#equals`/`#hashCode`/`#writeObject`/`#readObject`、`AbstractMap#equals`/`#hashCode`/`SimpleEntry#hashCode`、`Collections#unmodifiableMap`、`ConcurrentHashMap#computeIfAbsent`、`WeakHashMap`/`IdentityHashMap` 的 NULL_KEY、`ImmutableCollections` 的 SALT32L/REVERSE
- JDK 8u202 `src.zip`（java/util/）对照锚点：`Map#computeIfAbsent`（893~964 行）、`HashMap#computeIfAbsent`（1095~1140 行，无 modCount 检查）、`Hashtable` 类 Javadoc（113~118 行推荐原文）、`ConcurrentHashMap#computeIfAbsent`（1643~1722 行，无 Recursive update 检测）、`Properties`（无内部 map 字段）；Corretto 11.0.24 源码用于 JDK 9+ 归属比对
- 兄弟专题：[HashMap 源码深度](hashmap-source-deep-dive.md)、[哈希契约与键设计](hash-contract-and-special-maps.md)、[LinkedHashMap 与 LRU](linkedhashmap-and-lru.md)、[TreeMap 与排序体系](treemap-and-comparison.md)、[不可变集合与工具类坑](immutable-collections-and-pitfalls.md)、[迭代器与 fail-fast](iterator-fail-fast-and-spliterator.md)、[Set 家族与去重](set-family-and-dedup.md)、[集合的线程安全选型](thread-safe-collections-selection.md)、[并发容器与阻塞队列](../concurrency/concurrent-collections.md)、[Spring 总结](../spring/summary.md)

---

## 附：一页速记

**接口与版本**
1. Map 1.2 基础 14 方法；JDK 8 加 11 个默认方法；JDK 9 of/ofEntries/entry、10 copyOf、17 Entry.copyOf、19 newHashMap、21 SequencedMap（JEP 431）。
2. SequencedMap 10 方法：reversed 视图；first/last/poll* 默认返回 NullableKeyValueHolder 不可变拷贝；putFirst/putLast 默认 UOE。SortedMap 21 起 extends SequencedMap；TreeMap putFirst 抛 UOE，LinkedHashMap 可用。

**默认方法语义**
3. getOrDefault 只读；键存在值为 null 返回 null 不是默认值。putIfAbsent 的 absent = get==null，null 旧值也覆盖。
4. computeIfAbsent：absent 或 null 才算；fn 返回 null 不建映射。JDK 8/21 Javadoc 语义一致；JDK 9+ HashMap 加 modCount 检查（JDK 8 函数触发 resize 会丢键）。
5. computeIfPresent/compute/merge：fn 返回 null 删除键；merge 的 value 禁 null，absent 直接放 value 不调 fn；计数 `merge(k,1,Integer::sum)`。
6. remove(k,v)/replace(k,old,new) 条件语义返回 boolean；默认实现不原子，并发用 CHM 覆写版。
7. 映射函数禁改本 map：HashMap JDK 9+ 抛 CME；CHM 抛 ISE("Recursive update")（ReservationNode 检测）；JDK 8 CHM 同键递归死循环（JDK-8062841，9 修复）。

**Entry 与视图**
8. entrySet/keySet/values 是 backed view：setValue/remove/clear/retainAll 写回；HashMap entry 就是 Node，迭代零分配。
9. SimpleEntry 可变不写回；SimpleImmutableEntry/Map.entry 不可变；Map.entry 拒 null、不可序列化；快照用 Entry.copyOf。
10. Map equals 看 entrySet（跨实现、顺序无关）；hashCode = Σ entry.hashCode；entry.hashCode = key^value（null 按 0）。

**三个特殊实现**
11. Hashtable：Dictionary 子类、整表 synchronized、11/0.75/2n+1、hash 无扰动取模、单链表无树化、禁 null、Enumeration 不 fail-fast 而 Iterator fail-fast；**没有 @Deprecated**，Javadoc 推荐 HashMap/CHM。
12. Properties：extends Hashtable<Object,Object>；getProperty 只认 String 值；put 非 String → store/list CCE；defaults 只走 getProperty；load(InputStream) ISO-8859-1、load(Reader) 自定编码、XML 默认 UTF-8；JDK 11/21 内部 CHM、读无锁、迭代弱一致。
13. EnumMap：keyType+keyUniverse+vals 三字段，ordinal 下标 O(1) 永不扩容；null 值用 NULL 哨兵（hashCode 0）；null 键 put NPE、get 返回 null；迭代按 ordinal 跳空槽、不 fail-fast；序列化 writeObject/readObject（无 SerializationProxy）；不实现 SequencedMap；unmodifiableMap 包装丢类型。

**有序与遍历**
14. SortedMap（1.2）：subMap/headMap/tailMap 左闭右开 backed view，越界 put 抛 IAE；firstKey 空抛 NSEE。NavigableMap（1.6）：lower/floor/ceiling/higher、poll*（空返回 null）、descending、显式开闭；实现只有 TreeMap/CSLM。
15. 遍历：要键值用 entrySet/forEach（零分配），keySet+get 多一次哈希定位（实测 2~3 倍）；顺序：HashMap 桶序、LinkedHashMap 链表、TreeMap 中序、EnumMap ordinal、Map.of SALT 随机。

**null 与选型**
16. 允许 null key：HashMap/LinkedHashMap（0 号桶）、WeakHashMap/IdentityHashMap（NULL_KEY 哨兵）、TreeMap+nullsFirst；禁：Hashtable/Properties/CHM/CSLM/EnumMap/Map.of。并发禁 null 是为消除 get 二义性。
17. 选型：单线程 HashMap，保序/LRU LinkedHashMap，排序导航 TreeMap，枚举键 EnumMap，并发 CHM，并发有序 CSLM，常量 Map.of，配置 Properties，引用相等 IdentityHashMap，弱键 WeakHashMap；已知规模 newHashMap(n)（JDK 19）。
18. 不该用 Map：高并发计数用 LongAdder，原始类型海量键考虑 fastutil，跨进程共享用 Redis/DB。

**一句话**
> Map 的每个实现都是「键定位方式 × 序 × 并发策略」的一个组合——先想清楚这三件事，再选类；默认方法的每个 null 与返回值约定，都是面试的雷区也是工程的护栏。

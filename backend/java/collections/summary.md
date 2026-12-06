# Java 集合常见面试题总结

> 一句话概括：Java 集合面试考的不是「背 API」，而是「你能不能为 **数组 / 链表 / 哈希 / 红黑树** 四种底层结构说清楚它们**如何决定每个容器的复杂度、边界与代价，并在真实场景里选对、用对、避开坑**」。

预计阅读时间：大约 105 分钟

本文按面试真实提问顺序组织：基础认知 → List 与 ArrayList → HashMap → equals/hashCode 与 key 设计 → LinkedHashMap 与 LRU → TreeMap 与排序 → Set 家族 → Queue/Deque → 迭代器与 fail-fast → Map 家族与工具类 → 线程安全集合选型 → 新版本特性 → 工程踩坑与场景设计 → 版本演进 → 快问快答。每题都给出**一句话结论 + 展开要点 + 追问方向**，方便临场组织语言。

**版本基线**：以 JDK 21（LTS）为主要基线，JDK 8 为分水岭，JDK 9+ 新特性注明引入版本；**JDK 25 为当前最新 LTS**（2025-09 发布，LTS 节奏 17 → 21 → 25）。凡涉及默认容量、扩容倍数、阈值与版本归属的结论，均已对照本机 JDK 21 源码（OpenJDK `java.base/java/util/`，关键处另与 JDK 8 源码交叉核对）与 Oracle JDK 21 API 文档核实，源码锚点见第 16 节。

---

## 0. 怎么用这篇文档

### 0.1 答题四段式

面试官问"HashMap 为什么线程不安全"，答"因为它没加锁"只能拿到 30 分。用四段式：

| 层次 | 内容 | 作用 |
| --- | --- | --- |
| ① 结论 | 一句话给出判断 | 让面试官知道你有整体认知 |
| ② 机制 | 关键实现原理，2~4 个点 | 证明不是背的 |
| ③ 边界 | 什么时候不成立 / 代价是什么 | **区分中级和高级的分水岭** |
| ④ 实践 | 你在项目里怎么用、踩过什么坑 | 把知识变成经验 |

例：

> HashMap 没有任何同步，并发写一定出问题。**JDK 7 扩容用头插法，并发 resize 可能让链表成环，后续 get 死循环 CPU 100%；JDK 8 改尾插并在扩容时按 hash 拆成 lo/hi 两条链，不再成环，但并发 put 仍会覆盖丢数据、size 丢失更新、迭代抛 ConcurrentModificationException**。**所以它只适用于单线程或已外部同步的场景**；并发场景按需求换 ConcurrentHashMap（读写都多）、CopyOnWriteArrayList（读多写极少）或不可变集合（启动后不变）。我们线上曾有一个本地缓存用 HashMap 在多线程下被写坏、偶现 get 卡死，排查后统一换成 ConcurrentHashMap，并在代码评审把"成员变量用 HashMap/ArrayList 且可能被多线程访问"列为检查项。

### 0.2 面试官的四个考察层次

| 层次 | 典型问法 | 期望 |
| --- | --- | --- |
| 会不会用 | ArrayList 和 LinkedList 怎么选、List 怎么去重 | 知道常用容器与 API |
| 懂不懂原理 | HashMap 扩容流程、树化阈值怎么来的 | 能讲清数组/链表/哈希/红黑树四种结构如何决定复杂度 |
| 能不能扛事 | 遍历时删除偶现 CME 怎么查、CopyOnWrite 写频繁 GC 怎么排 | 有排查思路（异常栈 / 堆转储 / JFR）和预案 |
| 有没有判断力 | 这个场景该用 HashMap 还是 TreeMap、该不该上 CopyOnWrite | 能说"不该用"的理由与替代方案 |

### 0.3 阅读路线

| 读者 | 建议章节 |
| --- | --- |
| 初级（1 年内） | 1.1~1.5、2.1~2.2、3.1~3.3、7.1、8.1~8.2、14 快问快答 |
| 中级（1~3 年） | 2、3、4、5、6 全部，9 迭代器，10 Map 家族，13 工程踩坑 |
| 高级（3 年+） | 3.5~3.6 扩容与树化、5 LRU、9.3~9.5、11 线程安全选型、12 新特性、13.2 场景设计 |
| 选型/架构 | 1.8 版本演进、7.1 底层一览、7.6、8.5、11.5 选型决策表、12、13.2，重点看每节的"边界"段落 |

### 0.4 本主题文档与目录

本主题按「一份总结 + 若干专题」组织，深入细节见下表（新增专题后请同步补充，并在专题文档开头加回本文的链接）：

| 文档 | 内容 |
| --- | --- |
| [集合框架全景](collection-framework-overview.md) | 接口层次与实现地图、复杂度与扩容总表、选型决策、JDK 21 Sequenced Collections、版本演进 |
| [List 深入](arraylist-and-linkedlist.md) | ArrayList 懒加载与 1.5 倍扩容源码、LinkedList 节点与二分遍历、Vector/Stack 退出历史、List 选型 |
| [HashMap 源码深度](hashmap-source-deep-dive.md) | hash 扰动推导、putVal/resize 走读、lo/hi 链迁移、树化 8/6/64 与泊松分布、computeIfAbsent 坑 |
| [哈希契约与键设计](hash-contract-and-special-maps.md) | equals/hashCode 契约与反例、可变 key、碰撞攻击与 JDK 应对、IdentityHashMap、WeakHashMap |
| [LinkedHashMap 与 LRU](linkedhashmap-and-lru.md) | before/after 双向链表、三个钩子调用点、accessOrder、removeEldestEntry 手写 LRU、SequencedMap |
| [TreeMap 与排序体系](treemap-and-comparison.md) | 红黑树性质与旋转、put/fixAfterInsertion、NavigableMap 范围视图、Comparable/Comparator、TimSort 契约 |
| [不可变集合与工具类坑](immutable-collections-and-pitfalls.md) | Arrays.asList/unmodifiable/List.of 三层语义、copyOf、ImmutableCollections、subList、toArray、Stream.toList 对比 |
| [Queue 与 Deque 家族](queue-deque-and-priority-queue.md) | Queue/Deque API 表、ArrayDeque 循环数组源码（JDK 8 vs 21）、PriorityQueue 二叉堆、Stack 替代 |
| [迭代器与 fail-fast](iterator-fail-fast-and-spliterator.md) | modCount 源码、遍历中修改的所有结局、removeIf 路径、fail-safe 弱一致、遍历性能、Spliterator |
| [Set 家族与去重](set-family-and-dedup.md) | HashSet/LinkedHashSet/TreeSet 底层源码、EnumSet 位图、BitSet 与布隆过滤器、去重与集合运算、并发 Set |
| [Map 家族与导航](map-family-and-navigation.md) | Map 默认方法语义、Hashtable/Properties/EnumMap 源码、SortedMap/NavigableMap、Map 遍历性能与选型 |
| [集合的线程安全选型](thread-safe-collections-selection.md) | synchronized 包装、Hashtable/Vector、ConcurrentHashMap 设计层与复合操作、CopyOnWrite 代价、选型决策与排查 |
| [interview-high-frequency.md](interview-high-frequency.md) | 高频面试题速记（80% 场景版）：只收约 80% 面试场景的高频题，面试前 15 分钟速览 |

本文目录：

1. 基础认知
2. List 与 ArrayList
3. HashMap（必考重镇）
4. equals/hashCode 与 key 设计
5. LinkedHashMap 与 LRU
6. TreeMap 与排序
7. Set 家族
8. Queue/Deque
9. 迭代器与 fail-fast
10. Map 家族与工具类
11. 线程安全集合选型
12. 新版本特性（热门）
13. 工程踩坑与场景设计
14. 快问快答 40 题
15. 面试答题模板与反问
16. 参考资料

---

## 1. 基础认知

### 1.1 集合体系两大根系

**结论**：Java 集合框架有两条独立的继承树——**Collection（存放单个元素：List / Set / Queue / Deque）**和 **Map（存放键值对）**；它们没有共同的容器父接口，Map 甚至不是 `Iterable`。

```mermaid
flowchart TD
    Iterable["Iterable<br/>（for-each 与迭代器的根）"] --> Collection["Collection"]
    Collection --> List["List<br/>ArrayList · LinkedList · Vector · CopyOnWriteArrayList"]
    Collection --> Set["Set<br/>HashSet · LinkedHashSet · TreeSet · EnumSet"]
    Collection --> Queue["Queue"]
    Queue --> Deque["Deque<br/>ArrayDeque · LinkedList"]
    Queue --> PQ["PriorityQueue"]
    Map["Map（独立根系，不继承 Collection）"] --> HM["HashMap · LinkedHashMap · TreeMap · Hashtable · EnumMap · ConcurrentHashMap"]
```

### 1.2 List / Set / Map / Queue 区别

| 维度 | List | Set | Queue / Deque | Map |
| --- | --- | --- | --- | --- |
| 元素形态 | 单元素，可重复 | 单元素，不可重复 | 单元素，按出队规则处理 | 键值对，key 不可重复 |
| 顺序 | 插入序 / 索引序 | HashSet 无序；LinkedHashSet 插入序；TreeSet 排序序 | FIFO / LIFO / 优先级 | HashMap 无序；LinkedHashMap 插入或访问序；TreeMap 排序序 |
| 典型复杂度 | ArrayList get O(1)、LinkedList 两端 O(1) | 哈希 add/contains 均摊 O(1)；树 O(log n) | ArrayDeque 两端 O(1)；PriorityQueue offer/poll O(log n) | 哈希 get/put 均摊 O(1)；树 O(log n) |
| null | ArrayList/LinkedList 允许 | HashSet/LinkedHashSet 允许一个；TreeSet 不允许；Set.of 拒绝 | ArrayDeque / PriorityQueue 不允许 | HashMap 允许一个 null key；Hashtable/TreeMap/CHM 不允许 |
| 适用 | 有序、按下标访问 | 去重、成员判断 | 缓冲、生产者-消费者、栈 | 索引、查找表 |

### 1.3 Collection vs Collections

**结论**：`Collection` 是**接口**（List/Set/Queue 的父接口），`Collections` 是**工具类**（全是静态方法：排序、查找、包装、不可变视图、空集合）。

| Collections 常用方法 | 作用 | 坑 |
| --- | --- | --- |
| `sort` / `binarySearch` | 排序 / 二分查找 | binarySearch 前必须已排序；非 RandomAccess 的 List 会退化为迭代器二分 |
| `synchronizedList/Map/Set` | 同步包装器 | 迭代仍需手动 synchronized；复合操作不原子 |
| `unmodifiableList/Map/Set` | 只读视图 | 底层变了视图跟着变；本身不保证线程安全 |
| `emptyList` / `singletonList` / `nCopies` | 共享的不可变集合 | 不可修改 |
| `reverse` / `shuffle` / `swap` / `rotate` | 原地操作 | 修改原集合 |
| `disjoint` / `frequency` / `max` / `min` | 统计工具 | — |

### 1.4 Map 为什么不继承 Collection

**结论**：Map 是**键值对映射**，不是"元素的集合"，核心操作是 `put/get/remove(key)`，与 Collection 的 `add/contains` 不在同一抽象层；它通过 `keySet` / `values` / `entrySet` **三个视图**去适配 Collection 体系，这是"组合优于继承"的体现。

- `keySet()` 返回 `Set<K>`，`values()` 返回 `Collection<V>`（值可重复，所以不是 Set），`entrySet()` 返回 `Set<Map.Entry<K,V>>`；
- 三个视图都是**视图**：对视图的修改写穿到 Map，Map 变了视图也跟着变；
- Map 唯一的"父亲"是 `Object`，它不实现 `Iterable`，所以不能 for-each，只能 for-each 其视图。

### 1.5 RandomAccess 标记接口

**结论**：`RandomAccess` 是**无方法的标记接口**（JDK 1.4），实现者承诺 `get(i)` 是常数时间（ArrayList、CopyOnWriteArrayList、Vector、`Arrays$ArrayList`）；算法据此选择遍历策略。

- `Collections.binarySearch` 先 `instanceof RandomAccess`，是则按下标二分，否则用迭代器二分；
- for-index 遍历 ArrayList 是 O(n)，遍历 LinkedList 是 O(n²)——LinkedList 没有 RandomAccess，必须用 for-each（迭代器）才是 O(n)。

### 1.6 JDK 21 Sequenced Collections

**结论**：JDK 21（JEP 431）新增 `SequencedCollection / SequencedSet / SequencedMap` 三个接口，给"有确定相遇顺序（encounter order）"的容器统一了 `getFirst / getLast / addFirst / addLast / removeFirst / removeLast / reversed()`；空集合调 `getFirst()` 抛 `NoSuchElementException`，取代了此前各容器五花八门的"取首尾"写法。

- `List` 和 `Deque` 直接继承 `SequencedCollection`，`SortedSet` 继承 `SequencedSet`，`LinkedHashSet` 实现 `SequencedSet`，`SortedMap` 继承 `SequencedMap`，`LinkedHashMap` 实现 `SequencedMap`；
- **HashSet 没有相遇顺序，不是 SequencedCollection**；TreeSet 通过 SortedSet 继承了 SequencedSet，但 `addFirst/addLast` 抛 `UnsupportedOperationException`（位置由比较结果决定，不允许显式定位）；
- `reversed()` 是**视图**不是拷贝，对它的修改会反映到原集合；`SequencedMap` 另有 `firstEntry / lastEntry / pollFirstEntry / pollLastEntry / putFirst / putLast` 和 `sequencedKeySet / sequencedValues / sequencedEntrySet`；
- 升级注意：自定义集合类同时实现 List 和 Deque，会因 `reversed()` 协变返回类型冲突而编译失败。

### 1.7 集合框架里的设计模式

| 模式 | 体现 | 一句话机制 |
| --- | --- | --- |
| 静态工厂 | `List.of` / `Set.of` / `Map.of`（JDK 9+） | 实现类 `ImmutableCollections.List12/ListN` 包私有，对外只承诺接口 + 不可变语义 |
| 装饰器 | `Collections.unmodifiableList` / `synchronizedList` | 同接口持有被装饰者：只读视图写操作抛 `UnsupportedOperationException` / 每个方法加 mutex |
| 适配器 | `Arrays.asList` | 把数组视图适配成 `List` 接口（固定大小，`set` 写穿） |
| 迭代器 | `Iterable` / `Iterator`；`ArrayList$Itr`；`CopyOnWriteArrayList` 的 `COWIterator` | 统一遍历协议；fail-fast 靠 modCount；快照迭代器弱一致不抛 CME |
| 模板方法 | `AbstractList` | 只留抽象 `get(int)`，`iterator / subList / equals` 骨架基于它实现 |
| 策略 | `Comparator` | 比较算法注入 `List.sort` / `TreeMap` / `TreeSet` / `PriorityQueue` |

源码证据与更多实例见 [JDK 标准库中的设计模式巡礼](../../../design-patterns/patterns-in-jdk.md)。

**追问：`Collections.unmodifiableList` 和 `List.of` 都"不可变"，区别？**
前者是**只读视图**，底层集合变了它也跟着变，且不保证线程安全；后者是**真正不可变**的独立数据，拒绝 null、修改抛异常，天然线程安全。见 10.5。

### 1.8 版本演进

| 版本 | 关键特性 | 面试价值 |
| --- | --- | --- |
| 1.0（1996） | `Vector` / `Stack` / `Hashtable` / `BitSet` / `Enumeration` | 遗留同步容器的来历，为什么说它们"设计早于集合框架" |
| 1.2（1998） | **集合框架诞生**：`Collection / List / Set / Map / Iterator / Comparable / Comparator`，ArrayList / LinkedList / HashMap / TreeMap / HashSet / WeakHashMap，`Arrays.asList`、`Collections` | 一切现代容器的分水岭 |
| 1.4（2002） | `LinkedHashMap`、`IdentityHashMap`、`RandomAccess` | LinkedHashMap 是手写 LRU 的基石 |
| 5（2004） | 泛型、for-each（`Iterable`）、`Queue`、`PriorityQueue`、`EnumSet / EnumMap`、j.u.c 并发容器（ConcurrentHashMap / CopyOnWriteArrayList） | 集合进入"泛型 + 并发"时代 |
| 6（2006） | `Deque` / `ArrayDeque` / `NavigableMap` / `NavigableSet`、`Arrays.copyOf` | Stack 有了官方替代品 |
| **8（2014）** | **HashMap 树化重写**、`Map` 默认方法（`getOrDefault / computeIfAbsent / merge / forEach`）、`removeIf`、Stream、`Comparator.comparing`、ConcurrentHashMap 重写 | 必考分水岭，见第 3、11 节 |
| 9（2017） | `List.of` / `Set.of` / `Map.of` / `Map.entry` / `Map.ofEntries` | 不可变集合一步到位 |
| 10（2018） | `List.copyOf` / `Set.copyOf` / `Map.copyOf` | "已有集合转不可变" |
| 11（2018，LTS） | `Collection.toArray(IntFunction)` | `toArray(String[]::new)` 取代 `toArray(new String[0])` |
| 16（2021） | `Stream.toList()`、`record` 转正 | 收集不可变列表；record 天然是好的 key |
| 19（2022） | `HashMap.newHashMap` / `LinkedHashMap.newLinkedHashMap` / `HashSet.newHashSet` / `WeakHashMap.newWeakHashMap` | 预分配容量不用手算 |
| **21（2023，LTS）** | Sequenced Collections（JEP 431） | 当前基线，见 1.6 与 12.6；25（2025，LTS）为最新 LTS，集合 API 延续 21 |

---

## 2. List 与 ArrayList

### 2.1 ArrayList 结构与扩容

**结论**：ArrayList 是**动态数组**——`transient Object[] elementData`，默认容量 10 但**懒加载**（无参构造时指向共享的空数组 `DEFAULTCAPACITY_EMPTY_ELEMENTDATA`，第一次 `add` 才分配），扩容为**1.5 倍**（`oldCapacity + (oldCapacity >> 1)`），用 `Arrays.copyOf` 整体搬迁。

- JDK 21 的 `grow` 调 `ArraysSupport.newLength(oldCapacity, minCapacity - oldCapacity, oldCapacity >> 1)`，第三个参数就是"期望增长量"即 1.5 倍；若 elementData 还是默认空数组，则直接 `Math.max(10, minCapacity)`；
- `size` 是元素个数，`elementData.length` 是容量；`trimToSize()` 可回收多余空间；
- 扩容是 O(n) 全量拷贝，但均摊后 `add` 是 O(1)；已知规模用 `new ArrayList<>(expectedSize)` 避免多次扩容。

**追问：ArrayList 怎么序列化？**
`elementData` 是 `transient`，类里自定义 `writeObject / readObject`：先 `defaultWriteObject` 写 size 等字段，再把 `size` 当容量写入、逐个写前 `size` 个元素；反序列化按 size 分配数组。好处是**不会把空余容量的 null 写进流**，序列化体积只与元素数有关。写前后还各比一次 `modCount`，防止序列化期间被并发修改。

### 2.2 ArrayList vs LinkedList

**结论**：绝大多数场景选 ArrayList——"随机访问 O(1)、尾部追加均摊 O(1)、内存紧凑、缓存友好"覆盖了 95% 的需求；LinkedList 只在**两端频繁增删且不需要随机访问**时才有优势，而那个场景 ArrayDeque 更好。

| 维度 | ArrayList | LinkedList |
| --- | --- | --- |
| 底层 | 动态数组 | 双向链表（`Node{item, next, prev}`） |
| `get(i)` | O(1) | O(n)：`node(index)` 按 `index < (size >> 1)` 决定从头或从尾遍历 |
| 尾部 `add` | 均摊 O(1)（偶尔扩容） | O(1) |
| 中间 `add / remove` | O(n) 搬移（`System.arraycopy`） | 定位 O(n) + 改指针 O(1) |
| 内存 | 连续，每元素 1 个引用 | 每元素 1 个 Node 对象（对象头 + 3 个引用） |
| 缓存局部性 | 好（顺序预取） | 差（节点散落堆中） |
| 实现的接口 | `List, RandomAccess` | `List, Deque`（可当队列 / 栈） |

**误区破除**："LinkedList 插入快"只在**已经持有位置的 `ListIterator`** 时成立；`list.add(i, e)` 仍要先 O(n) 定位，常数比 ArrayList 的 `System.arraycopy` 还大。实际项目里 LinkedList 的中间插入几乎从不比 ArrayList 快。

**追问：LinkedList 什么时候才用？**
需要在遍历中用 `ListIterator` 频繁插入/删除且元素量很大、无法预估容量时；或确实需要"List + Deque"双重身份时。否则用 ArrayList 或 ArrayDeque。

### 2.3 Vector / Stack 为什么弃用

**结论**：`Vector` 是 JDK 1.0 的**同步动态数组**（方法逐个 `synchronized`，默认容量 10，`capacityIncrement` 为 0 时扩容为 2 倍），`Stack` 继承 Vector，暴露了 `get(i)` 等破坏 LIFO 语义的方法——两者被 `ArrayList` + `ArrayDeque` 取代，Javadoc 也明确建议用 `Deque` 做栈。

- 性能：每个方法一把锁，迭代仍需外部同步，与 `Collections.synchronizedList(new ArrayList<>())` 等价但设计更老；
- 语义：Stack 继承 Vector 是"继承滥用"的经典反例（Effective Java 第 18 条"组合优于继承"、第 20 条"优先接口"）；保留只为兼容老代码，`Enumeration` 同理被 `Iterator` 取代。

### 2.4 CopyOnWriteArrayList 一句话

**结论**：读无锁、写时复制整个数组（持独占锁）的线程安全 List，迭代器是快照不抛 CME；适合**读多写极少**（监听器列表、白名单、配置快照），写频繁会带来 O(n) 复制和 GC 压力。详见 11.4 与 [并发容器与阻塞队列](../concurrency/concurrent-collections.md)。

### 2.5 subList 是视图

**结论**：`list.subList(from, to)` 返回原列表的**视图**（`ArrayList$SubList` 持有 `root` 引用与 offset），不是拷贝——对视图的修改**写穿**到原列表，原列表的**结构性修改**会让视图抛 `ConcurrentModificationException`。

- 典型坑：把 subList 当独立列表返回、序列化、跨线程持有（分页场景最常见）；
- 正确做法：需要独立副本时 `new ArrayList<>(list.subList(from, to))`。

**追问：subList 是拷贝吗？**
不是，是视图；`SubList.subList` 会继续共享同一个 root。只有 `new ArrayList<>(subList)` 才是拷贝。

---

## 3. HashMap（必考重镇）

### 3.1 JDK 7 vs JDK 8 结构

| 维度 | JDK 7 | JDK 8+（含 21） |
| --- | --- | --- |
| 结构 | `Entry[] table` + 链表 | `Node[] table` + 链表 + **红黑树**（`TreeNode`） |
| 插入方式 | **头插法**（扩容后链表反转） | **尾插法**（保序） |
| 扩容迁移 | 重新 `indexFor(hash, newCap)`，整链搬迁 | 按 `e.hash & oldCap` 拆 lo/hi 两条链，**不重新计算 hash** |
| 哈希扰动 | `h ^= (h >>> 20) ^ (h >>> 12)`，再 `h ^ (h >>> 7) ^ (h >>> 4)` | `h ^ (h >>> 16)` |
| 树化 | 无 | 链表长 ≥ 8 且表长 ≥ 64 → 红黑树；扩容时树节点 ≤ 6 退化 |
| 构造 | 7 初版构造时分配 `table`（7u6 起改 `EMPTY_TABLE` + `inflateTable` 懒加载） | 构造只算阈值（`tableSizeFor`），**首次 put 才分配** |
| 并发问题 | 扩容成环死循环 | 不再成环，但覆盖丢数据、size 不准 |

### 3.2 put 流程

**结论**：`put(k, v)` → `putVal(hash(k), k, v, false, true)`：算 hash → 表空则 resize → `(n - 1) & hash` 定位桶 → 桶空直接放 → 是树节点走红黑树 → 否则沿链表找 key → 找到覆盖、找不到尾插 → 新增后 `++size > threshold` 则 resize。

1. `hash(key)`：`(h = key.hashCode()) ^ (h >>> 16)`，null key 固定为 0；
2. `table` 为空或长度为 0 → `resize()` 首次建表（懒加载）；
3. `i = (n - 1) & hash` 定位桶，桶空则直接 `newNode` 放入；
4. 桶非空：头节点是 `TreeNode` 走 `putTreeVal`；否则沿链表找 `e.hash == hash && (k == key || key.equals(k))`，找到就覆盖旧值（`afterNodeAccess`），找不到尾插 `newNode`，链长 ≥ 8 时 `treeifyBin`；
5. 新增节点后 `++modCount`，`++size > threshold` 则 `resize()`，最后回调 `afterNodeInsertion`（LinkedHashMap 用）；
6. 覆盖路径不改变 size，直接返回旧值；新增路径返回 null。

putVal 源码逐行走读见 [HashMap 源码深度](hashmap-source-deep-dive.md)。

### 3.3 hash 为什么要 h ^ (h >>> 16)

**结论**：把高 16 位异或到低 16 位，让**高位也参与桶定位**——定位只用 `(n - 1) & hash`，表长 ≤ 65536 时高 16 位完全被掩掉，若一批 key 低位相同高位不同，就会全部落到同一个桶。

- 异或比取模便宜，一次移位一次异或几乎免费；
- 这也是 `(n - 1) & hash` 能等价于 `hash % n`（n 为 2 的幂）的前提：让 hash 的低位尽量均匀。

### 3.4 容量为什么是 2 的幂

**结论**：`tableSizeFor` 把任意初始容量向上取整到 2 的幂，使 `hash % n` 可以用 `(n - 1) & hash` 代替（位运算比取模快），同时扩容时能用 `e.hash & oldCap` 把链表一分为二。

- `tableSizeFor(cap)` 用 5 次无符号右移 + 或运算把最高位以下全部填 1，再加 1 即得 2 的幂；`MAXIMUM_CAPACITY = 1 << 30`；
- 边界：构造参数是**容量**不是"能放多少元素"，见 3.11。

### 3.5 扩容：lo/hi 链与"不用重新计算 hash"

**结论**：扩容为 2 倍后，每个节点的新位置只取决于 `e.hash & oldCap`：为 0 留在原下标 `j`（lo 链），不为 0 落到 `j + oldCap`（hi 链），因此**不需要重新计算 hash，也不需要重新取模**，还顺带保持了链表相对顺序。

- 原理：`newCap = 2 * oldCap`，掩码多了一位，正好是 `oldCap` 那一位；
- JDK 7 重新 `indexFor` + 头插导致链表反转，是成环的根源；JDK 8 的 lo/hi 拆分不反转，天然避免成环；
- 多线程下 JDK 8 仍可能两边同时 resize 互相覆盖，所以"不成环"≠"线程安全"。

**追问：为什么 JDK 7 会成环而 JDK 8 不会？**
JDK 7 的 `transfer` 头插会反转链表，两个线程基于旧的 `next` 关系交替迁移时可能互相指向；JDK 8 尾插 + 按 `e.hash & oldCap` 拆链，节点相对顺序不变，不存在"旧 next 指向已迁移节点"的窗口。时序图见 [并发容器与阻塞队列](../concurrency/concurrent-collections.md)。

### 3.6 树化 8 / 退化 6 / 表长 64

**结论**：链表长度达到 **8** 且表长 ≥ **64** 才树化（表太小时优先扩容）；扩容时树节点 ≤ **6** 退化回链表；阈值来自**泊松分布**——负载因子 0.75 下一个桶出现 8 个节点的概率约 `0.00000006`（千万分之一），所以正常情况下几乎不会树化，树化是**对抗哈希碰撞攻击的兜底**。

- 8 与 6 之间留出滞后带，避免在阈值附近反复增删导致频繁树化/退化；
- `TreeNode` 约为普通 Node 两倍大，所以只在"值得"时才用树；
- 复杂度：链表查找 O(n) → 红黑树 O(log n)。

**追问：为什么不把树化阈值定得更小，比如 4？**
`TreeNode` 约为普通 Node 两倍大，而正常分布下桶内节点数很少超过 2~3（泊松分布），树化是碰撞攻击或糟糕 hashCode 的兜底而不是常态；阈值太小会让树的开销在正常场景里也被白白付出。

### 3.7 loadFactor 为什么 0.75

**结论**：0.75 是**空间与时间的折中**——太高（如 1.0）碰撞多、查找退化；太低（如 0.5）浪费一半空间、扩容频繁。源码注释明确：0.75 下桶内节点数近似服从参数 0.5 的泊松分布，8 个节点的概率约千万分之一。

### 3.8 null key

**结论**：HashMap 允许**一个** null key（`hash(null) = 0`，固定落在 `tab[0]`）和多个 null value；`containsKey(null)` 可区分"key 不存在"和"key 对应 null"。Hashtable、ConcurrentHashMap 不允许 null key/value，TreeMap 默认排序下 null key 会 NPE。

### 3.9 线程不安全与解决

**结论**：HashMap 没有同步；并发 put 有三类事故——JDK 7 扩容成环（get 死循环 CPU 100%）、两版共有的数据覆盖与 size 不准、迭代抛 CME。解决路径按并发模型选：`Collections.synchronizedMap`（单个 mutex 包装每个方法，迭代仍需手动同步）、`Hashtable`（遗留，方法级 synchronized）、**ConcurrentHashMap**（主流，CAS + 桶头锁）——三者的对比见 10.1 与 11.3。

源码级走读见 [HashMap 源码深度](hashmap-source-deep-dive.md)、[并发容器与阻塞队列](../concurrency/concurrent-collections.md) 与 [集合的线程安全选型](thread-safe-collections-selection.md)。

### 3.10 遍历：entrySet vs keySet + get

**结论**：遍历键值对用 `entrySet()`（或 `map.forEach((k, v) -> ...)`，JDK 21 实现就是遍历 table 的每个节点）：一次遍历直接拿到 Entry；`keySet()` + `get(key)` 是**两次查找**，大 Map 上明显更慢。只要 value 就用 `values()`，不要写 `for (K k : map.keySet()) { V v = map.get(k); }`。

### 3.11 初始容量与 newHashMap（JDK 19）

**结论**：HashMap 构造参数是**容量**而不是"能放多少元素"；要存 n 个元素且不扩容，容量应取 `n / 0.75 + 1` 再向上取整到 2 的幂。JDK 19 提供 `HashMap.newHashMap(numMappings)` 帮你算（内部 `calculateHashMapCapacity` 按 `ceil(numMappings / 0.75)` 计算，构造时再向上取 2 的幂）；`HashSet.newHashSet`、`LinkedHashMap.newLinkedHashMap`、`WeakHashMap.newWeakHashMap` 同理。

```java
int expected = 30_000;
Map<String, Integer> m1 = new HashMap<>((int) (expected / 0.75f) + 1);  // 手算：40001 → 容量 65536
Map<String, Integer> m2 = HashMap.newHashMap(expected);                  // JDK 19+：按元素个数预分配
Set<String> s = HashSet.newHashSet(1_000);                               // JDK 19+
```

**追问：`HashMap.newHashMap(1000)` 和 `new HashMap<>(1000)` 的区别？**
前者按**元素数**算：`ceil(1000 / 0.75)` = 1334 → 容量 2048，放 1000 条不扩容；后者把 1000 直接当**容量**：`tableSizeFor(1000)` = 1024，阈值 768，放 1000 条会扩容一次。语义差异在"按元素数"还是"按容量"，别混用。

### 3.12 computeIfAbsent 的坑

**结论**：`computeIfAbsent` 把"查不到就算、算完就放"合并成一次操作，是缓存与多值 Map 的标准写法；但**映射函数里不能改这个 map**（HashMap 尽力检测并抛 `ConcurrentModificationException`，ConcurrentHashMap 检测到递归更新抛 `IllegalStateException: Recursive update`），且**映射函数返回 null 时不建立映射、方法返回 null**。

```java
Map<String, List<String>> multi = new HashMap<>();
multi.computeIfAbsent(key, k -> new ArrayList<>()).add(v);   // 标准用法：多值 Map
String v = map.computeIfAbsent(k, this::load);                // load 返回 null → v == null，不要直接 .length()
```

- ConcurrentHashMap 中映射函数**执行期间锁住该桶**，其他线程对该桶的更新被阻塞——Javadoc 原话是 "computation should be short and simple"，长耗时 IO 别放进去；
- 在映射函数里递归 `computeIfAbsent` 同一个 key 会抛 `Recursive update`；HashMap 里 key 已存在但值为 null 时也会调用映射函数（它把"值为 null"也当作 absent）。

---

## 4. equals/hashCode 与 key 设计

### 4.1 契约

**结论**：`equals` 满足自反、对称、传递、一致、非空；`hashCode` 的硬约束只有一条——**equals 相等的对象必须有相同的 hashCode**，反之不要求（hash 相等可以不 equals）。

| 违反 | 后果 |
| --- | --- |
| equals 相等但 hashCode 不同 | 两个"相等"的 key 落到不同桶，`get` 找不到，Set 去重失效 |
| hashCode 不稳定（基于可变字段） | put 后 key 的 hash 变了，`get` 走到旧桶找不到，条目无法删除造成泄漏 |
| equals 不对称（如与 String 互比） | 集合行为不可预测 |
| compareTo 与 equals 不一致 | TreeMap/TreeSet 把"不相等"的对象当成重复（见 6.4） |

### 4.2 为什么重写 equals 必须重写 hashCode

**结论**：`Object` 默认 `hashCode` 基于对象身份；若只重写 equals，两个逻辑相等的对象 hash 不同，HashMap 先用 hash 定桶、再在桶内用 equals 比较——**桶都找错，equals 根本不会被调用**。

```java
class Point { int x, y; /* 只重写了 equals，没重写 hashCode */ }
Map<Point, String> m = new HashMap<>();
m.put(new Point(1, 2), "a");
m.get(new Point(1, 2));   // null：两次 new 的身份 hash 不同
```

### 4.3 可变 key 的坑

**结论**：把**可变对象**当 key 并在 put 后修改参与 hash 的字段，相当于把东西放进按旧地址编目的柜子却改了门牌——`get` 找不到、`remove` 删不掉、GC 也回收不了（Map 仍持有它）。

- 典型：用 `StringBuilder`、`ArrayList`、带 setter 的 DTO 当 key；
- 解法：key 用不可变类型（String、Integer、record、`List.copyOf(...)`）；或只把不可变字段纳入 hash/equals。

### 4.4 为什么 String / Integer / record 适合当 key

**结论**：三者都**不可变、hashCode 稳定且便宜**，分布均匀、equals 开销低：String 把 hash 缓存在 `hash` 字段、首次计算后复用；Integer 的 hashCode 就是 value；record 由编译器按全部组件生成 equals/hashCode（组件含数组时 equals 退化为 `==`，需自定义）。

### 4.5 哈希碰撞攻击与 JDK 应对

**结论**：攻击者构造大量 **hash 相同**的 String key（String 的 `31 * hash + c` 算法可逆推），把 HashMap 退化成 O(n) 链表，让一次请求耗尽 CPU——HashDoS。JDK 的两次应对：**JDK 7u6 引入替代哈希**（只针对 String key，默认关闭，需 `-Djdk.map.althashing.threshold`），**JDK 8 用树化兜底**（最坏 O(log n)），并放弃了 7u6 的替代哈希方案。

- 根因：String 的 hash 算法公开且不随机，攻击者可以离线构造碰撞；工程上要对用户可控的 key 限长限数、限制单请求的 Map 规模，别指望容器"扛住"。

详细推导见 [哈希契约与键设计](hash-contract-and-special-maps.md)。

### 4.6 IdentityHashMap / WeakHashMap 一句话

| 实现 | 语义 | 用途 |
| --- | --- | --- |
| IdentityHashMap | key 用 `==` 比较和 `System.identityHashCode` | 对象图遍历时的"已访问"集合、序列化标记，不受 equals 重写影响 |
| WeakHashMap | key 被 `WeakReference` 持有，GC 后条目自动消失 | 缓存元数据（如 Class → 反射结果）；value 若强引用 key 会让弱引用失效，需把 value 也包成 WeakReference |

---

## 5. LinkedHashMap 与 LRU

### 5.1 结构

**结论**：LinkedHashMap = **HashMap 的桶 + 一条贯穿所有节点的双向链表**（`Entry` 额外持有 `before / after`），默认按插入顺序串联；它通过重写 HashMap 的三个钩子 `afterNodeAccess / afterNodeInsertion / afterNodeRemoval` 维护链表，桶结构完全复用。

```mermaid
flowchart LR
    H["head"] <-->|"after / before"| A["Entry A<br/>tab[0]"]
    A <--> B["Entry B<br/>tab[3]"]
    B <--> C["Entry C<br/>tab[3]（与 B 同桶）"]
    C <--> T["tail"]
```

链表顺序与桶位置无关：A → B → C 是访问/插入顺序，B 和 C 恰好同桶只是哈希的巧合。

### 5.2 accessOrder

**结论**：构造参数 `accessOrder = true` 时，`get` 和覆盖式 `put` 都会把节点**移到链表尾部**，于是链表顺序 = 访问新旧顺序：头部是最久未访问、尾部是最近访问——这就是 LRU 的全部基础。

- `afterNodeAccess` 在 accessOrder 模式下会 `++modCount`，所以 `get` 也是**结构性修改**；
- 默认 `accessOrder = false` 为插入序，`LinkedHashSet` 就是这种；
- JDK 21 起 LinkedHashMap 实现 `SequencedMap`，多了 `putFirst / putLast / firstEntry / lastEntry / reversed()`。

### 5.3 手写 LRU（必考）

```java
import java.util.LinkedHashMap;
import java.util.Map;

public class LruCache<K, V> extends LinkedHashMap<K, V> {
    private final int capacity;

    public LruCache(int capacity) {
        super(16, 0.75f, true);          // accessOrder = true：get/put 都把节点移到尾部
        this.capacity = capacity;
    }

    @Override
    protected boolean removeEldestEntry(Map.Entry<K, V> eldest) {
        return size() > capacity;       // 返回 true 时 LinkedHashMap 删除头节点（最久未访问）
    }
}
```

- `removeEldestEntry` 在 `put / putAll` 插入新节点后由 `afterNodeInsertion` 回调，默认返回 false（不淘汰）；
- 线程安全：`Collections.synchronizedMap(new LruCache<>(...))`，或者直接换 Caffeine / Guava Cache；
- 需要 O(1) 访问 + 并发 + 过期 + 容量权重时，别手写，用成熟缓存库。

### 5.4 遍历中 get 抛 CME

**结论**：accessOrder 模式下，`get` 命中会移动节点并 `++modCount`；此时在 for-each 里 `get` 一个已存在的 key，下一次 `next()` 就抛 `ConcurrentModificationException`——**单线程也能触发**，是 LinkedHashMap 最经典的坑。

### 5.5 LRU vs LFU vs FIFO

| 策略 | 淘汰依据 | 实现 | 问题 |
| --- | --- | --- | --- |
| FIFO | 最早进入 | `accessOrder = false` 的 LinkedHashMap | 不考虑访问热度，热点数据可能被误删 |
| LRU | 最久未访问 | `accessOrder = true` + `removeEldestEntry` | 偶发批量扫描会冲掉热点（"缓存污染"） |
| LFU | 访问频率最低 | 计数器 + 频率桶 / 最小堆 | 新 key 难积累频率；旧热点频率难衰减（需老化机制） |

LRU 变体（Redis 近似 LRU、LRU-K、ARC 等）与手写对比见 [LinkedHashMap 与 LRU](linkedhashmap-and-lru.md)。

---

## 6. TreeMap 与排序

### 6.1 红黑树

**结论**：TreeMap 底层是**红黑树**——一种自平衡二叉搜索树，用节点颜色约束（根黑、红节点的子节点必黑、任一节点到叶子所有路径黑节点数相同）保证**最长路径 ≤ 2 × 最短路径**，查找 / 插入 / 删除稳定 O(log n)。

| 维度 | 红黑树 | AVL |
| --- | --- | --- |
| 平衡严格度 | 弱平衡（高度差最多约 2 倍） | 强平衡（左右高度差 ≤ 1） |
| 插入 / 删除 | 旋转少，变色优先，O(1) 均摊 | 旋转多 |
| 查找 | O(log n)，常数略大 | O(log n)，更快 |
| 适用 | 增删频繁（TreeMap、HashMap 树化桶） | 读多写少 |

**追问：HashMap 树化为什么选红黑树而不是 AVL？**
HashMap 的桶里插入删除远多于查找，红黑树"变色优先、旋转少"的弱平衡维护成本更低；AVL 更严格的平衡换来更快的查找，但在写多的场景反而更慢。

### 6.2 put 与旋转

**结论**：`put` 从根开始按比较结果下沉，相等则覆盖，否则挂新节点（**红色**）并 `fixAfterInsertion`：父黑则结束；父红则看叔叔——叔红则"父叔变黑、祖父变红、指针上移"；叔黑则按 LL / LR / RL / RR 四种情形**先旋转到外侧**再变色，最后根染黑。

```mermaid
flowchart TD
    A["插入新节点 x（红）"] --> B{"x 的父节点是黑色？"}
    B -- 是 --> Z["结束，根染黑"]
    B -- 否 --> C{"叔叔节点是红色？"}
    C -- 是 --> D["父、叔变黑，祖父变红<br/>x = 祖父，继续向上"]
    C -- 否 --> E{"x 与父、祖父是否同侧？<br/>（LR / RL 异侧）"}
    E -- 异侧 --> F["先对父旋转，转为 LL / RR"]
    E -- 同侧 --> G["父变黑、祖父变红<br/>对祖父旋转"]
    D --> B
    F --> G
    G --> Z
```

### 6.3 Comparable vs Comparator

| 维度 | Comparable | Comparator |
| --- | --- | --- |
| 位置 | `java.lang.Comparable<T>`，`int compareTo(T o)` | `java.util.Comparator<T>`，`int compare(T o1, T o2)` |
| 语义 | 自然排序，与类耦合（类实现接口） | 外部比较器，与类解耦 |
| 数量 | 一个类只有一种自然序 | 可有任意多个（按名字、按年龄、多字段 `thenComparing`） |
| 用法 | `new TreeMap<>()` 需 key 实现 Comparable | `new TreeMap<>(cmp)`、`list.sort(cmp)`、`new PriorityQueue<>(n, cmp)` |
| 工具 | — | `Comparator.comparing(...).thenComparing(...).reversed()`、`naturalOrder()`、`nullsFirst()` |

**追问：key 既没实现 Comparable 又没传 Comparator 会怎样？**
`put` **第一个元素**时就会 `compare(key, key)` 做类型/null 检查，非 Comparable 立即抛 `ClassCastException`（空树也不例外，错误不会延迟暴露）。「第二个元素才抛」是 **JDK 8 PriorityQueue** 的行为（`offer` 的 `i == 0` 特判跳过比较，JDK 11+ 第一次就抛），别记混到 TreeMap 上。

### 6.4 compareTo 与 equals 的一致性

**结论**：`TreeMap / TreeSet / PriorityQueue` **只看比较结果，不调用 equals**；若 `compareTo` 返回 0 但 `equals` 为 false（"与 equals 不一致"），有序容器会把它们当重复——**存不进去**。`BigDecimal` 是 Javadoc 点名的反例：`new BigDecimal("1.0")` 与 `new BigDecimal("1.00")` `equals` 为 false（精度不同），`compareTo` 为 0。

```java
Set<BigDecimal> ts = new TreeSet<>();
ts.add(new BigDecimal("1.0"));
ts.add(new BigDecimal("1.00"));     // TreeSet size == 1；换成 HashSet 则 size == 2
```

Effective Java 第 14 条（实现 Comparable 时保持与 equals 一致）、第 10~11 条（equals/hashCode 契约）说的就是这件事。

### 6.5 范围视图与导航

**结论**：`TreeMap` 实现 `NavigableMap`（JDK 6）：`subMap(k1, b1, k2, b2)` / `headMap` / `tailMap` 是**视图**（可指定开闭区间），`floorKey / ceilingKey / lowerKey / higherKey` 做导航，`firstEntry / lastEntry / pollFirstEntry / pollLastEntry` 取端点，`descendingMap()` 反转。

| 方法 | 含义 |
| --- | --- |
| `floorKey(k)` | ≤ k 的最大 key |
| `ceilingKey(k)` | ≥ k 的最小 key |
| `lowerKey(k)` / `higherKey(k)` | 严格 < / 严格 > |
| `subMap(from, fromInclusive, to, toInclusive)` | 区间视图 |
| `headMap(to, inclusive)` / `tailMap(from, inclusive)` | 前缀 / 后缀视图 |

典型题：定时任务按到期时间取最近一批、排行榜按分数区间取人、区间合并（`floorEntry` 找左邻）。详见 [TreeMap 与排序体系](treemap-and-comparison.md)。

### 6.6 TimSort「Comparison method violates its general contract」

**结论**：`List.sort` / `Arrays.sort`（对象数组）用 TimSort；当 Comparator **不满足传递性或自反性**（比较时用了会变的字段、`a - b` 整型溢出、`Double.NaN`），TimSort 会检测到逆序并抛 `IllegalArgumentException: Comparison method violates its general contract!`——这是 JDK 7 起的**保护性检测**，根因永远在比较器，不在排序算法。

- `a - b` 溢出：改用 `Integer.compare(a, b)`；用 `Double.compare`，不要 `d1 - d2`（NaN 与精度）；
- 比较字段必须在排序期间不可变，否则排序中途顺序自相矛盾。

### 6.7 TreeSet 底层与去重依据

**结论**：TreeSet = `TreeMap<E, Object>` + 共享哑值 `PRESENT`，`add(e)` 就是 `m.put(e, PRESENT)`；**去重依据是 `compare / compareTo == 0`**（不是 equals）。所以 TreeSet 不允许 null（默认排序下 NPE），`contains` 复杂度 O(log n)。

---

## 7. Set 家族

### 7.1 底层实现一览

| 实现 | 底层 | 顺序 | 复杂度 | 备注 |
| --- | --- | --- | --- | --- |
| HashSet | `HashMap<E,Object>` + 哑值 `PRESENT` | 无序 | add / contains 均摊 O(1) | 允许一个 null；迭代顺序可能随扩容改变 |
| LinkedHashSet | `LinkedHashMap` | 插入序 | 同上 | JDK 21 实现 `SequencedSet`，可 `addFirst / addLast` 重定位已有元素 |
| TreeSet | `TreeMap` | 排序序 | O(log n) | 去重看 compareTo；不允许 null |
| EnumSet | 位向量（`RegularEnumSet` 一个 `long`，超过 64 个枚举用 `JumboEnumSet` 的 `long[]`） | 枚举声明序 | O(1) | 不允许 null；`EnumSet.of / noneOf / allOf` |
| `Set.of` / `Set.copyOf` | `ImmutableCollections.SetN`（线性探查） | **随机且每次 JVM 启动可能不同** | O(1) 均摊 | 拒绝 null；`Set.of` 重复抛 IAE，`Set.copyOf` 先经 `HashSet` **静默去重**（不抛） |

### 7.2 EnumSet 为什么快

**结论**：枚举实例个数固定、ordinal 连续，一个 `long` 就是 64 位位图：`add` 是 `elements |= (1L << e.ordinal())`，`contains` 是位移 + 与运算，`retainAll` 是按位与——比 HashSet 快一个数量级且零对象分配。Effective Java 第 36 条"用 EnumSet 代替位字段"、第 37 条"用 EnumMap 代替 ordinal 索引"。

**追问：EnumSet 遇到 null 会怎样？**
`add(null)` 抛 `NullPointerException`（null 没有 ordinal，类型检查先 NPE）；`contains(null)` 返回 false。

### 7.3 Set.of 的顺序为什么"随机"

**结论**：`Set.of` / `Map.of` 的实现用 JVM 启动时生成的 **SALT** 随机化迭代顺序，**故意不固定**（Javadoc："The iteration order of set elements is unspecified and is subject to change"），目的是防止程序依赖顺序。机制有版本差异：JDK 16+ 的 `SALT32L` 决定迭代器**起始下标与方向**（存放位置确定）；JDK 10/11 的 `int SALT` 则扰动**存放位置**。需要顺序就用 `List.of` 或 `LinkedHashSet`。

### 7.4 List 去重保序

```java
List<String> dup = List.of("a", "b", "a", "c", "b");
List<String> distinct = new ArrayList<>(new LinkedHashSet<>(dup));                 // [a, b, c]
List<String> viaStream = dup.stream().distinct().collect(Collectors.toList());     // 内部也是 LinkedHashSet
```

**追问：按属性去重怎么做？**
`Collectors.toMap` 配 `LinkedHashMap::new` 保序取第一个；或者用 `TreeSet` 带比较器（会排序）：

```java
List<User> uniq = new ArrayList<>(users.stream()
        .collect(Collectors.toMap(User::getId, u -> u, (a, b) -> a, LinkedHashMap::new))
        .values());
```

### 7.5 removeAll 的 O(n·m) 坑

**结论**：`list.removeAll(otherList)` 对 `otherList` 逐个调用 `contains`，若 `otherList` 是 List 则每次 O(m)，整体 O(n·m)；先把 `otherList` 转成 `HashSet` 再 remove，可降到 O(n + m)。

```java
list.removeAll(new HashSet<>(otherList));   // 而不是 list.removeAll(otherList)
```

### 7.6 BitSet 与布隆过滤器

**结论**：`BitSet` 是 `long[]` 位图，`set(i) / get(i)` 都是位运算，适合稠密非负整数的去重 / 排序 / 筛法，内存 = 最大索引 / 8 字节；布隆过滤器用 k 个哈希函数 + 位图做"可能存在"判断，**可能误判、不会漏判**，用于缓存穿透防护（Guava `BloomFilter`），标准版不支持删除。

更多去重与集合运算写法见 [Set 家族与去重](set-family-and-dedup.md)。

---

## 8. Queue/Deque

### 8.1 两组 API

| 操作 | 抛异常 | 返回特殊值（null / false） |
| --- | --- | --- |
| 插入 | `add(e)` / `addFirst` / `addLast` | `offer(e)` / `offerFirst` / `offerLast` |
| 移除 | `remove()` / `removeFirst` / `removeLast` | `poll()` / `pollFirst` / `pollLast` |
| 检查 | `element()` / `getFirst` / `getLast` | `peek()` / `peekFirst` / `peekLast` |

**追问：应该用哪一组？**
业务代码优先 `offer / poll / peek`——空队列返回 null 而不是抛异常，便于用 null 做"无任务"分支；只有"队列空就是 bug"的场景才用 `remove / element` 让它尽早失败。

### 8.2 Deque 当栈 / 队列

| 用途 | 方法 | 等价于 |
| --- | --- | --- |
| 栈（LIFO） | `push(e)` / `pop()` / `peek()` | `addFirst` / `removeFirst` / `peekFirst` |
| 队列（FIFO） | `offer(e)` / `poll()` / `peek()` | `addLast` / `removeFirst` / `peekFirst` |

### 8.3 ArrayDeque vs LinkedList

**结论**：两端操作都是 O(1)，但 ArrayDeque 用**循环数组**，无节点对象分配、缓存友好，Javadoc 明确说"作栈比 Stack 快、作队列比 LinkedList 快"；LinkedList 的优势只剩"可当 List 按下标遍历"和"容量无需预估"。

| 维度 | ArrayDeque（JDK 21） | LinkedList |
| --- | --- | --- |
| 结构 | 循环数组 `elements[]` + `head / tail`；默认可容纳 16 个元素（数组长度 17，留一空位区分空 / 满）；容量 < 64 时约翻倍（精确 2n+2）、之后增长 50% | 双向链表 |
| 两端操作 | O(1)，无节点分配 | O(1)，每元素一个 Node |
| null | 不允许 | 允许 |
| 随机访问 | 不支持 | 支持（O(n)） |
| 内存 | 连续紧凑 | 节点对象 + 对象头 |

JDK 8 的 ArrayDeque 默认数组长度 16 且按 2 的幂分配，与 JDK 21 的实现不同，源码对比见 [Queue 与 Deque 家族](queue-deque-and-priority-queue.md)。

### 8.4 Stack 为什么不用

见 2.3：继承 Vector、暴露随机访问、方法级 synchronized；用 `ArrayDeque`（单线程）或 `ConcurrentLinkedDeque` / `BlockingQueue`（并发）。

### 8.5 PriorityQueue 堆

**结论**：PriorityQueue 是**二叉小顶堆**（`Object[] queue`，默认容量 11），`offer / poll` O(log n)，`peek` O(1)，**无界**（自动扩容），**迭代无序**（Javadoc 明确 iterator 不保证顺序），不允许 null，默认自然序或传入 Comparator。

- TopK：维护大小为 K 的大顶堆（比较器反转）扫一遍，O(n log k)；
- 需要"按优先级出队 + 阻塞"用 `PriorityBlockingQueue`；需要"到期才出队"用 `DelayQueue`（见并发主题）。

**追问：PriorityQueue 怎么求 TopK？**
求最大的 K 个就维护一个大小为 K 的**小顶堆**：先放 K 个，之后每个元素与堆顶比较，比堆顶大就 `poll()` 再 `offer()`，扫完堆里就是 TopK，复杂度 O(n log k)，远优于全排序 O(n log n)。

### 8.6 阻塞队列一句话

`ArrayBlockingQueue`（有界、一把锁）、`LinkedBlockingQueue`（默认无界、两把锁）、`SynchronousQueue`（直接交接）等在生产者-消费者场景替代 wait/notify，细节见 [并发容器与阻塞队列](../concurrency/concurrent-collections.md)。

---

## 9. 迭代器与 fail-fast

### 9.1 Iterable / Iterator / ListIterator

| 接口 | 方法 | 说明 |
| --- | --- | --- |
| Iterable | `iterator()`、`forEach(Consumer)`、`spliterator()` | for-each 的编译目标；Collection 继承它 |
| Iterator | `hasNext()`、`next()`、`remove()`、`forEachRemaining` | 单向遍历；`remove` 删除上次 `next` 返回的元素，且每次 next 后只能调一次 |
| ListIterator | 继承 Iterator + `hasPrevious / previous / nextIndex / previousIndex / set / add` | 双向、可定位、可增删改 |

### 9.2 modCount 机制

**结论**：`AbstractList.modCount` 记录**结构性修改**次数（增删、排序等）；迭代器创建时拷贝 `expectedModCount = modCount`，每次 `next()` 先 `checkForComodification()`——不相等就抛 `ConcurrentModificationException`。它是**尽力而为的错误检测**，不是同步机制，Javadoc 明确"不能依赖它保证正确性，只能用它发现 bug"。

**追问：modCount 是 volatile 吗？并发修改一定会被检测到吗？**
不是，`modCount` 是普通 `int`，跨线程没有可见性保证；并发修改可能检测不到、也可能抛 CME，两种结局都不正确——所以并发场景必须换并发容器，而不是"反正有 fail-fast"。

### 9.3 foreach 中 remove 的三种结局

```java
List<String> list = new ArrayList<>(List.of("a", "b", "c", "d"));
for (String s : list) {
    if (s.equals("b")) list.remove(s);    // ?
}
```

| 情形 | 结果 | 原因（`ArrayList$Itr`） |
| --- | --- | --- |
| 删除的不是倒数第二个元素 | 抛 `ConcurrentModificationException` | `hasNext()` 为 true → `next()` 检查 `modCount != expectedModCount` |
| 删除的是**倒数第二个**元素 | **不抛，但漏掉最后一个元素** | 删后 `cursor == size`，`hasNext()` 返回 false，循环直接结束 |
| 用 for-index 遍历时 remove | 不抛，但**索引错位跳过元素** | 删除后后续元素前移一位，而 `i++` 照加 |

**追问：为什么删倒数第二个不抛？**
`hasNext()` 只比较 `cursor != size`，不检查 modCount；只有 `next()` 才检查。所以"没抛异常"不代表没问题——它只是把 CME 换成了"静默漏元素"。

### 9.4 正确姿势

| 场景 | 写法 | 说明 |
| --- | --- | --- |
| 单线程按条件删除 | `list.removeIf(predicate)` | 内部遍历一次并压缩，无 CME |
| 迭代中删除 | `iterator.remove()` | 迭代器自己维护 `expectedModCount` |
| 并发遍历 + 删除 | `CopyOnWriteArrayList`（快照迭代器） | 迭代不受修改影响、不抛 CME；但 `iterator.remove()` 不支持 |
| 并发 Map | `ConcurrentHashMap` 弱一致迭代 | 不抛 CME，可能看到也可能看不到并发修改 |
| 需要按下标删多个 | 倒序 for 循环 | 避免前移错位 |

### 9.5 fail-fast vs fail-safe

| 维度 | fail-fast（ArrayList / HashMap / …） | fail-safe（COW 快照 / CHM 弱一致） |
| --- | --- | --- |
| 行为 | 遍历中检测到结构修改抛 CME | 不抛，基于快照或弱一致 |
| 代价 | 只能"发现"问题，不能"解决"问题 | 读到的数据可能已过期；迭代器不能 remove |
| 术语 | Javadoc 正式术语 | "fail-safe"是社区叫法，Javadoc 用 "snapshot" / "weakly consistent" |

### 9.6 四种遍历方式性能

| 方式 | ArrayList | LinkedList |
| --- | --- | --- |
| for-index `get(i)` | 最快（JIT 消除边界检查） | **O(n²)**，灾难 |
| for-each / Iterator | 与 for-index 相当 | O(n) |
| Stream `forEach` | 略慢于 for-each（lambda + Spliterator 开销），可并行 | O(n) |
| `listIterator` | 多了双向能力，开销可忽略 | O(n) |

**结论**：RandomAccess 实现用 for-index 或 for-each；非 RandomAccess 一律 for-each。基准测试用 JMH，别用 `System.nanoTime()` 手测。

### 9.7 Spliterator 与 Stream 一句话

`Spliterator`（JDK 8）是"可分割迭代器"，`trySplit()` 把数据源切成块供并行流处理，`characteristics()`（`ORDERED`、`SIZED`、`IMMUTABLE`…）决定优化策略；`ArrayListSpliterator` 可按下标均匀对半切，`LinkedList` 的 `LLSpliterator` 只能按批次（`BATCH_UNIT = 1024` 起算术递增）把节点拷进 `Object[]` 再交给 `ArraySpliterator`，无法按下标对半分——这就是"并行流对 ArrayList 友好、对 LinkedList 不友好"的原因。详见 [迭代器与 fail-fast](iterator-fail-fast-and-spliterator.md)。

---

## 10. Map 家族与工具类

### 10.1 Hashtable vs HashMap vs ConcurrentHashMap

| 维度 | Hashtable | HashMap | ConcurrentHashMap |
| --- | --- | --- | --- |
| 引入 | 1.0 | 1.2 | 1.5（8 重写） |
| 线程安全 | 方法级 synchronized | 否 | CAS + 桶头 synchronized |
| null | key / value 都不允许（NPE） | 允许 1 个 null key、多个 null value | 都不允许 |
| 默认容量 | 11，负载因子 0.75 | 16（懒加载），0.75 | 16（懒加载），0.75 |
| 迭代器 | fail-fast | fail-fast | 弱一致 |
| 继承 | `Dictionary` | `AbstractMap` | `AbstractMap` + `ConcurrentMap` |
| 定位 | 遗留，用 CHM 或 synchronizedMap 替代 | 单线程首选 | 并发首选 |

### 10.2 Properties 坑

**结论**：`Properties extends Hashtable<Object,Object>`，设计上是"String → String"表，但继承让它能 `put(任意对象)`；Javadoc 明确说 `put / putAll` **强烈不推荐**，含非 String 的 `store / save / propertyNames` 会失败。

- 用 `setProperty / getProperty`（`getProperty(k, default)` 提供默认值，`defaults` 链支持"默认配置 + 覆盖"）；`stringPropertyNames()` 只返回 String key；更现代的替代是 `Map.of` 配置快照或类型安全的配置库。详见 [Map 家族与导航](map-family-and-navigation.md)。

### 10.3 EnumMap 为什么快

**结论**：`EnumMap` 用两个数组：`keyUniverse`（枚举全部值）和 `vals`（下标 = `ordinal()`），`get` 就是 `vals[key.ordinal()]`，O(1) 且无哈希计算；内存是枚举个数而非元素个数。不允许 null key（value 可以，内部用哨兵对象占位）。

### 10.4 Map 默认方法（JDK 8）

| 方法 | 语义 | 返回 |
| --- | --- | --- |
| `getOrDefault(k, d)` | 无 key 或值为 null 时返回 d | 值或默认值 |
| `putIfAbsent(k, v)` | 不存在或值为 null 才放 | 旧值或 null |
| `computeIfAbsent(k, fn)` | 不存在才算并放 | 当前值；fn 返回 null 则返回 null |
| `computeIfPresent(k, fn)` | 存在才重算 | 新值或 null |
| `compute(k, fn)` | 总是调用 fn | 新值或 null |
| `merge(k, v, fn)` | 不存在放 v，存在用 `fn(old, v)` 合并 | 新值或 null |
| `forEach` / `replaceAll` | 遍历 / 批量替换 | — |

`merge` 是词频统计的标准写法：`map.merge(word, 1, Integer::sum)`。

### 10.5 不可变集合的三个层次

| 层次 | API | 可变性 | null | 实现类 | 版本 |
| --- | --- | --- | --- | --- | --- |
| 固定大小视图 | `Arrays.asList(...)` | `set` 可写穿到数组；`add / remove` 抛 `UnsupportedOperationException` | 允许 | `Arrays$ArrayList` | 1.2 |
| 只读视图 | `Collections.unmodifiableList / Map / Set` | 写抛异常；**底层变了视图也变** | 随底层 | `Collections$UnmodifiableList` | 1.2 |
| 真正不可变 | `List.of` / `Set.of` / `Map.of`、`List.copyOf` / `Set.copyOf` / `Map.copyOf`、`Stream.toList()` | 写抛异常；内容永不改变；线程安全 | **拒绝 null**（`Stream.toList()` 例外：**允许 null**） | `ImmutableCollections.List12 / ListN / SetN / MapN` | 9 / 10 / 16 |

**追问：`List.copyOf(coll)` 对已经是不可变的集合会怎样？**
直接返回原对象（`instanceof ImmutableCollections.AbstractImmutableList` 检查），不拷贝；否则拷贝一份并拒绝 null 元素。`Map.copyOf` / `Set.copyOf` 同理。

### 10.6 Collectors.toList vs Stream.toList

| 维度 | `collect(Collectors.toList())` | `stream.toList()`（JDK 16） |
| --- | --- | --- |
| 返回类型 | `ArrayList`（规范未承诺，但实现是） | 不可变 List（规范承诺 unmodifiable，实现为 `ImmutableCollections.ListN`） |
| 可修改 | 可 add / set | add / set / 置 null 抛 `UnsupportedOperationException` |
| null | 允许 | **允许**（走 `SharedSecrets` 的 `listFromTrustedArrayNullsAllowed`，构造 `allowNulls=true` 的 `ListN`） |
| 版本 | 8 | 16 |

`Collectors.toUnmodifiableList()`（**JDK 10** 引入，`@since 10`，JDK 9 没有这三个方法）与 `Stream.toList()` **不等价**：两者都不可变，但前者**拒绝 null**、后者**允许 null**。要拒绝 null 的不可变 List 用 `toUnmodifiableList`，要允许 null 的用 `Stream.toList`。

### 10.7 集合转换坑

| 坑 | 现象 | 正确做法 |
| --- | --- | --- |
| `Collectors.toMap` 重复 key | `IllegalStateException: Duplicate key` | 传 merge 函数 `(a, b) -> a` |
| `Collectors.toMap` value 为 null | NPE（底层 `HashMap.merge` 不接受 null value） | 保证 value 非 null，或手动 `forEach` 构建 |
| `Arrays.asList` 不可 add | `UnsupportedOperationException` | `new ArrayList<>(Arrays.asList(...))` |
| `Set.of` / `Map.of` 重复元素 | `IllegalArgumentException` | 先去重（`List.of` 允许重复） |
| `subList` 被原列表修改 | CME | 拷贝 `new ArrayList<>(sub)` |
| `toArray()` 返回 `Object[]` | 强转 `String[]` 抛 `ClassCastException` | `toArray(String[]::new)`（JDK 11）或 `toArray(new String[0])` |
| `Arrays.asList(int[])` | 得到 `List<int[]>`（单个元素） | `Arrays.stream(arr).boxed().collect(toList())` |

更多细节见 [不可变集合与工具类坑](immutable-collections-and-pitfalls.md)。

---

## 11. 线程安全集合选型

### 11.1 线程安全分类

| 类别 | 代表 | 线程安全来源 | 注意 |
| --- | --- | --- | --- |
| 不可变 | `List.of` / `Map.of` / `copyOf` / `Stream.toList()` | 不可变即安全 | 拒绝 null（`Stream.toList()` 例外，允许 null）；需要"更新"就整体替换引用 |
| 只读视图 | `unmodifiable*` / `subList` / `Arrays.asList` | **不安全** | 只是不让改，底层变了它也变 |
| 同步包装 | `synchronizedList / Map / Set`、`Vector`、`Hashtable`、`Stack` | 单个方法 synchronized | 迭代需手动同步；复合操作不原子；虚拟线程下可能 pinning |
| 并发容器 | `ConcurrentHashMap`、`CopyOnWriteArrayList / Set`、`ConcurrentLinkedQueue / Deque`、`ConcurrentSkipListMap / Set`、`BlockingQueue` 家族 | CAS + 细粒度锁 / 写时复制 / 无锁 / 锁 + 条件变量 | 各有弱一致语义，复合操作要用原子方法 |

### 11.2 synchronizedMap 迭代手动同步

**结论**：`Collections.synchronizedMap` 返回 `SynchronizedMap`，每个方法都 `synchronized(mutex)`，**但迭代不是单个方法**——Javadoc 要求"遍历其集合视图时必须手动 synchronized"，否则抛 CME 或行为未定义。

```java
Map<String, Integer> m = Collections.synchronizedMap(new HashMap<>());
synchronized (m) {                       // 必须在同一个 mutex 上
    for (var e : m.entrySet()) { ... }
}
```

同理，`get` 再 `put` 的"检查后执行"也不是原子的，即使每个方法都同步。

### 11.3 ConcurrentHashMap 结论层

| 维度 | JDK 7 | JDK 8+ |
| --- | --- | --- |
| 结构 | `Segment[]` + `HashEntry[]` | `Node[]` + 链表 + 红黑树 |
| 锁粒度 | 分段锁（Segment 继承 ReentrantLock），默认 16 段 | **CAS 放空桶 + synchronized 锁桶头节点** |
| 并发度 | 段数 | 桶数 |
| 扩容 | 段内扩容 | 多线程**协助扩容**（`ForwardingNode` + `helpTransfer`） |
| size | 无锁统计两次比 modCount，不一致则锁全段 | `baseCount + CounterCell[]`（LongAdder 思路） |

**三个必考结论**：

- **禁 null**：并发下 `get` 返回 null 有二义性（key 不存在 / 值为 null），单线程 HashMap 可用 `containsKey` 消歧，并发下 get 与 containsKey 之间可能被改，无法原子消歧——Doug Lea 直接禁止；
- **size 弱一致**：`sumCount()` 期间可能有并发增删，返回的是**近似值**；需要精确计数的场景本就不该用并发容器；
- **复合操作原子**：`putIfAbsent / computeIfAbsent / compute / merge` 在桶锁内原子执行，但映射函数应短小、不得改 map（否则 `IllegalStateException: Recursive update`）。

与 [Java 并发编程常见面试题总结](../concurrency/summary.md) 第 8 节、[并发容器与阻塞队列](../concurrency/concurrent-collections.md) 的源码走读口径一致；本主题的设计层展开见 [集合的线程安全选型](thread-safe-collections-selection.md)。

### 11.4 CopyOnWriteArrayList 原理与代价

**结论**：写操作持独占锁（JDK 11+ 为内置 monitor `Object lock`，JDK 8 为 `ReentrantLock`）**复制整个数组**再替换 `volatile` 数组引用；读不加锁；迭代器持有创建时的数组快照，**不抛 CME、但不支持 `remove`**，读是弱一致的。

- 代价：每次写 O(n) 拷贝 + 内存瞬时翻倍；写频繁 → GC 压力大、吞吐低；
- 适用：监听器列表、白名单、配置快照等"读极多、写极少"且容量不大的场景；
- `CopyOnWriteArraySet` 底层是它，`add` 要 O(n) 扫描去重，只适合小集合。

**追问：CopyOnWriteArrayList 的迭代器为什么不支持 remove？**
迭代器拿到的是创建时的数组快照，与当前数组已经分离，`remove` 无法写穿到最新数组，所以直接抛 `UnsupportedOperationException`；要删就用 `list.removeIf` 或重新遍历。

### 11.5 选型决策表

| 需求 | 选型 | 理由 |
| --- | --- | --- |
| 单线程、读写都多 | ArrayList / HashMap | 最简单最快 |
| 多线程共享 Map，读写都多 | ConcurrentHashMap | 桶级锁 + 原子复合方法 |
| 多线程共享 List，读多写极少 | CopyOnWriteArrayList | 读无锁、快照迭代 |
| 多线程共享 List，读写都多 | 先问是否真需要 List；用 `ConcurrentLinkedQueue` / `BlockingQueue` 或外部加锁 | COW 写代价 |
| 有序并发 Map / Set | ConcurrentSkipListMap / Set | 跳表 + 无锁，O(log n) |
| 配置 / 常量，启动后不变 | `Map.of` / `List.of` / `copyOf` | 不可变即线程安全，零锁开销 |
| 阻塞的生产者-消费者 | BlockingQueue 家族 | put / take 自带背压 |
| 遗留接口必须传 Vector / Hashtable | 内部用 ArrayList / HashMap，边界处适配 | 不要让遗留类型扩散 |

### 11.6 虚拟线程下的注意点

**结论**：JDK 21 虚拟线程在 `synchronized` 块内阻塞会 **pin 住载体线程**（JDK 24 的 JEP 491 解决了这一限制）；因此 `Hashtable` / `Vector` / `synchronizedMap` 这类靠 `synchronized` 的容器在 JDK 21 虚拟线程下可能拖垮吞吐——并发容器优先 ConcurrentHashMap。细节见 [虚拟线程与结构化并发](../concurrency/virtual-threads.md)。

---

## 12. 新版本特性（热门）

### 12.1 JDK 9：List.of / Set.of / Map.of / Map.entry

**结论**：JDK 9 补齐了"一行创建不可变集合"的缺口：`List.of` / `Set.of` / `Map.of`（最多 10 对的重载 + 可变参数）拒绝 null、修改抛 `UnsupportedOperationException`；`Map.entry(k, v)` 用来配 `Map.ofEntries` 构建超过 10 对的不可变 Map。

```java
List<String> l = List.of("a", "b");
Set<Integer> s = Set.of(1, 2, 3);                 // 重复元素抛 IllegalArgumentException
Map<String, Integer> m = Map.of("a", 1, "b", 2);
Map<String, Integer> big = Map.ofEntries(Map.entry("a", 1), Map.entry("b", 2));
```

### 12.2 JDK 10：copyOf

**结论**：`List.copyOf` / `Set.copyOf` / `Map.copyOf` 把已有集合**拷贝**成不可变集合（已是不可变实现则直接返回原对象）；元素含 null 抛 NPE。它是"防御性拷贝"的标准写法，取代 `Collections.unmodifiableList(new ArrayList<>(list))`。

### 12.3 JDK 11：toArray(IntFunction)

**结论**：`Collection.toArray(IntFunction<T[]> generator)` 让集合转数组不用再写 `toArray(new String[0])`——`toArray(String[]::new)` 更简洁，且避免"传 0 长度数组"的困惑；Javadoc 建议用 `String[]::new`，`toArray()` 仍返回 `Object[]`。

### 12.4 JDK 16：Stream.toList 与 record 作 key

**结论**：`Stream.toList()`（JDK 16）把流收集成**不可变 List**，是 `collect(Collectors.toList())` 的不可变版；同版本 `record` 转正——编译器自动按全部组件生成 equals / hashCode / toString，是不可变 key 的最佳载体（组件含数组时要自定义）。

### 12.5 JDK 19：newHashMap 等

**结论**：`HashMap.newHashMap(numMappings)`、`LinkedHashMap.newLinkedHashMap`、`WeakHashMap.newWeakHashMap`、`HashSet.newHashSet`、`LinkedHashSet.newLinkedHashSet` 按**预期元素数**而不是容量来预分配，避免"知道要放多少还要手算容量"。

### 12.6 JDK 21：Sequenced Collections

**结论**：见 1.6——`SequencedCollection / SequencedSet / SequencedMap` 三个接口统一"有确定相遇顺序"容器的首尾操作与反向视图；`getFirst()` 空时抛 `NoSuchElementException`，`reversed()` 是视图；List / Deque / SortedSet / SortedMap / LinkedHashSet / LinkedHashMap 都已回填进继承树。

```java
List<String> l = new ArrayList<>(List.of("a", "b", "c"));
l.addFirst("head"); l.addLast("tail");       // ArrayList 也可以
String last = l.reversed().getFirst();       // 反向视图的头部就是原列表尾部
```

---

## 13. 工程踩坑与场景设计

### 13.1 踩坑清单

| # | 坑 | 现象 | 修复 |
| --- | --- | --- | --- |
| 1 | foreach 中 `list.remove` | 偶现 CME，或静默漏元素 | `removeIf` / `iterator.remove` / 倒序 for |
| 2 | `subList` 被修改 / 序列化 / 跨线程持有 | CME 或数据错乱 | `new ArrayList<>(subList)` 拷贝 |
| 3 | `Arrays.asList` 结果 `add` | `UnsupportedOperationException` | `new ArrayList<>(Arrays.asList(...))` |
| 4 | `List.of` / `Set.of` 含 null 或重复 | NPE / `IllegalArgumentException` | 先过滤 null、去重；需要 null 用 `ArrayList` |
| 5 | 依赖 `Set.of` / `HashMap` 迭代顺序 | 顺序随 JVM 启动 / 扩容变化，线上偶现 | 用 `List.of` / `LinkedHashMap` |
| 6 | 可变对象当 key | get 不到、删不掉、泄漏 | key 不可变（String / record / `List.copyOf`） |
| 7 | HashMap 容量误估 | 多次扩容、`threshold` 之前就开始抖动 | `newHashMap(n)` 或手算 `n / 0.75 + 1` |
| 8 | LinkedList 下标遍历 | O(n²)，CPU 飙高 | for-each 或换 ArrayList |
| 9 | `keySet` + `get` 遍历 | 两次查找，大 Map 变慢 | `entrySet` / `forEach` |
| 10 | `removeAll(list)` | O(n·m) | 先转 `HashSet` |
| 11 | TreeSet 比较器与 equals 不一致 | 元素"被吞"、`contains` 结果反直觉 | 比较器与 equals 保持一致 |
| 12 | CHM `computeIfAbsent` 里做长耗时 / 递归 | 锁桶阻塞、`Recursive update` | 映射函数短小；递归改普通 get/put |
| 13 | CopyOnWrite 写频繁 | 频繁复制、Young GC 飙升 | 换 CHM / 不可变快照整体替换 |
| 14 | `Properties.put` 非 String 值 | `store` / `propertyNames` 失败 | `setProperty` / `stringPropertyNames` |
| 15 | 装箱与 GC | `HashMap<Integer, Integer>` 大量临时 `Integer`、`Long` 缓存溢出后每值一个对象 | 用原始类型集合库（fastutil / Eclipse Collections）或数组 |
| 16 | `Collectors.toMap` 重复 key / null value | `IllegalStateException` / NPE | 传 merge 函数；保证 value 非 null |

### 13.2 场景设计

| 需求 | 方案 | 注意点 |
| --- | --- | --- |
| List 去重保序 | `LinkedHashSet` / `stream().distinct()` | 按属性去重用 `toMap(..., LinkedHashMap::new)` |
| TopK | 求**最大** K 个用大小为 K 的**小顶堆**；求**最小** K 个用**大顶堆** | O(n log k)；K 远小于 n 时优于全排序 |
| LRU 缓存 | `LinkedHashMap(accessOrder=true)` + `removeEldestEntry` | 单线程；并发用 Caffeine |
| 词频统计 | `map.merge(word, 1, Integer::sum)` | 并发用 CHM 的 `merge`，原子 |
| 两数之和 | HashMap 存"值 → 下标"，一次遍历 | 经典题，体现"用空间换时间" |
| 海量整数存在性判断 | `BitSet` | 内存 = 最大值 / 8；非负整数 |
| 缓存穿透防护 | 布隆过滤器（Guava） | 误判率与容量要预估；不支持删除 |
| 监听器列表 | `CopyOnWriteArrayList` | 读多写极少；写频繁会 GC |
| 配置快照 | `Map.of` / `Map.copyOf` + `volatile` 引用整体替换 | 更新即替换引用，无锁读 |
| 大量枚举键 | `EnumMap` / `EnumSet` | 数组下标访问，O(1) 零哈希 |

---

## 14. 快问快答 40 题

| # | 问题 | 一句话答案 |
| --- | --- | --- |
| 1 | Collection 和 Collections 区别 | 接口（List/Set/Queue 的父接口）vs 静态工具类 |
| 2 | Map 为什么不继承 Collection | 键值对映射不是元素集合，通过 keySet/values/entrySet 三个视图适配 |
| 3 | RandomAccess 是什么 | 无方法的标记接口，承诺 get(i) O(1)，算法据此选遍历策略 |
| 4 | JDK 21 Sequenced Collections 是什么 | SequencedCollection/Set/Map 统一 getFirst/getLast/addFirst/addLast/reversed；HashSet 不是，TreeSet 的 addFirst 抛 UnsupportedOperationException |
| 5 | ArrayList 默认容量与扩容 | 懒加载 10，1.5 倍，Arrays.copyOf 搬迁 |
| 6 | ArrayList 怎么序列化 | elementData transient，writeObject 只写 size + 前 size 个元素 |
| 7 | ArrayList vs LinkedList | 绝大多数选 ArrayList；LinkedList 只在两端频繁增删且需 List + Deque 时 |
| 8 | Stack 为什么弃用 | 继承 Vector、方法级 synchronized、暴露随机访问；用 ArrayDeque |
| 9 | subList 是拷贝吗 | 视图，写穿；原列表结构修改抛 CME；要拷贝就 new ArrayList<>(sub) |
| 10 | HashMap JDK 7 vs 8 | 头插/尾插、数组+链表 vs +红黑树、扩容重算 vs lo/hi 拆分、构造即分配（7 初版；7u6 起改懒加载）vs 懒加载 |
| 11 | hash 为什么要 h ^ (h >>> 16) | 让高位参与桶定位，分布更均匀 |
| 12 | 容量为什么 2 的幂 | (n-1)&hash 代替取模，扩容按 e.hash & oldCap 拆链 |
| 13 | 扩容要重新计算 hash 吗 | 不用，按 e.hash & oldCap 分 lo/hi 链 |
| 14 | 树化阈值 8/6/64 与 loadFactor 0.75 的由来 | 泊松分布千万分之一 + 滞后带防抖 + 表 < 64 优先扩容；0.75 是空间时间折中 |
| 15 | Hashtable vs HashMap vs ConcurrentHashMap | 方法级 synchronized 禁 null vs 无同步允许 null vs CAS + 桶头锁禁 null |
| 16 | HashMap 允许 null key 吗 | 允许一个（hash 0 落 tab[0]）；Hashtable/TreeMap/CHM 不允许 |
| 17 | HashMap 线程不安全表现 | JDK 7 扩容成环死循环；JDK 8 覆盖丢数据、size 不准、CME |
| 18 | 遍历 HashMap 用什么 | entrySet 或 forEach；keySet + get 是两次查找 |
| 19 | 存 1 万条怎么初始化 HashMap | 容量 = ceil(n / 0.75) 取 2 的幂；JDK 19 用 HashMap.newHashMap(n) |
| 20 | computeIfAbsent 有什么坑 | 映射函数不能改 map（CME / Recursive update）、返回 null 不建映射、CHM 中持桶锁要短小 |
| 21 | 为什么重写 equals 必须重写 hashCode | 先 hash 定桶再桶内 equals，hash 不同桶找不到 |
| 22 | 可变 key 有什么问题 | put 后改字段 → get 找不到、删不掉、泄漏 |
| 23 | 哈希碰撞攻击是什么，JDK 怎么应对 | 构造同 hash key 退化 O(n)；7u6 替代哈希（默认关）、8 树化 O(log n) |
| 24 | LinkedHashMap 怎么实现 LRU | accessOrder = true + removeEldestEntry |
| 25 | accessOrder 下 get 为什么抛 CME | get 移动节点并 ++modCount，遍历中 get 触发 fail-fast |
| 26 | 红黑树 vs AVL | 弱平衡旋转少写快 vs 强平衡读快；TreeMap 用红黑树 |
| 27 | Comparable vs Comparator | 自然序内聚于类 vs 外部策略可多套 |
| 28 | BigDecimal 为什么不适合做 TreeSet 元素 | compareTo 为 0 但 equals 为 false，与 equals 不一致 → 当重复 |
| 29 | HashSet 底层 | HashMap + PRESENT 哑值 |
| 30 | List 去重保序 | LinkedHashSet / stream().distinct() |
| 31 | removeAll 为什么要小心 | 对参数集合逐个 contains，List 参数 O(n·m)；先转 Set |
| 32 | ArrayDeque 为什么比 LinkedList 好 | 循环数组无节点分配、缓存友好；两端 O(1) |
| 33 | PriorityQueue 迭代有序吗 | 无序（Javadoc 明确）；要有序需逐个 poll；无界；不允许 null |
| 34 | foreach 中 remove 会怎样 | 大多抛 CME；删倒数第二个不抛但漏元素；for-index 不抛但错位 |
| 35 | 迭代时删除的正确姿势 | removeIf / iterator.remove / 倒序 for / COW 或 CHM |
| 36 | fail-fast vs fail-safe | modCount 抛 CME vs 快照/弱一致不抛但可能过期；"fail-safe"非官方术语 |
| 37 | Arrays.asList / unmodifiable / List.of 区别 | 固定大小视图 / 只读视图 / 真正不可变且拒绝 null |
| 38 | Collectors.toList vs Stream.toList | ArrayList 可变允许 null vs 不可变但**允许 null**（JDK 16）；要拒绝 null 用 toUnmodifiableList（JDK 10） |
| 39 | ConcurrentHashMap 为什么禁 null、size 准吗 | 二义性禁 null；baseCount + CounterCell 弱一致近似值 |
| 40 | CopyOnWriteArrayList 适用场景与代价 | 读多写极少；写复制 O(n)、内存翻倍、快照迭代不抛 CME 不支持 remove |

---

## 15. 面试答题模板与反问

### 15.1 万能结构：背景 → 方案 → 权衡 → 结果

问"你排查过什么集合相关的线上问题"（示例一：遍历删除偶现异常）：

> **背景**：规则引擎在每条请求里清理过期规则，用的是 `for (Rule r : rules) { if (expired) rules.remove(r); }`。测试环境一直正常，上线后偶现 `ConcurrentModificationException`，概率不到 1%。
> **排查**：异常栈指向 `ArrayList$Itr.next`，不是并发问题，而是单线程 fail-fast——只有当被删元素**不是倒数第二个**时才抛，所以大多数请求"看起来正常"。
> **方案**：改成 `rules.removeIf(Rule::expired)`；评审清单加入"禁止在 for-each 中修改集合"，IDE 开启对应 inspection。
> **权衡**：规则数量很小，不需要 CopyOnWriteArrayList；换成 `removeIf` 零成本且语义更清晰。
> **结果**：异常归零；同类代码全仓扫描修了 7 处。

### 15.2 不会答时怎么办

不要编。可以说：

- "这个实现细节我没看过，我的理解是……（讲结构层面的推理），如果是我会先写个最小 demo 验证。"
- 把问题拉回熟悉的相邻领域："这个和我们排查 fail-fast 的思路类似，本质都是 modCount 的边界问题……"

面试官更怕"张口就来"，不怕"知道边界"。

### 15.3 可以反问的问题

- 你们的业务里有没有大 Map / 大 List 的场景？容量和 GC 是怎么治理的？
- 团队有没有"禁止 for-each 修改集合""禁止可变 key"之类的规范？靠评审还是靠静态检查？
- 升到 JDK 17/21 了吗？`List.of`、Sequenced Collections 这些有没有在代码里真正用起来？

这些问题能让面试官感觉你真的维护过工程，而不是只刷过题。

---

## 16. 参考资料

- Oracle Java 21 API 文档 · Collections 教程：<https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/doc-files/coll-index.html>（索引）、<https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/doc-files/coll-overview.html>（概览）、<https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/doc-files/coll-implementations.html>（实现选型）
- Oracle Java 21 教程 · Creating Sequenced Collections, Sets, and Maps：<https://docs.oracle.com/en/java/javase/21/core/creating-sequenced-collections-sets-and-maps.html>
- JEP 431: Sequenced Collections（Stuart Marks，Release 21）：<https://openjdk.org/jeps/431>
- OpenJDK jdk21u 源码：<https://github.com/openjdk/jdk21u>（`src/java.base/share/classes/java/util/`）
- JDK 7u6 替代哈希：<https://docs.oracle.com/javase/8/docs/technotes/guides/collections/changes7.html>（"Improved Hash Function"）
- 《Effective Java》第 3 版（Joshua Bloch）：第 10 条 equals 契约、第 11 条 hashCode、第 14 条 Comparable 与 equals 一致、第 18 条组合优于继承（Stack 继承 Vector 的反例）、第 28 条优先 List 而非数组、第 36 条 EnumSet 代替位字段、第 37 条 EnumMap 代替 ordinal 索引、第 47 条返回类型优先 Collection、第 54 条返回空集合而非 null、第 61 条优先基本类型（装箱）
- 本文源码锚点（JDK 21）：`ArrayList#grow / #writeObject / ArrayList$Itr#hasNext / #next`、`LinkedList#node(int)`、`HashMap#hash / #putVal / #resize / #treeifyBin / #computeIfAbsent / #newHashMap`、`LinkedHashMap#afterNodeAccess / #afterNodeInsertion / #removeEldestEntry`、`TreeMap#put / #fixAfterInsertion / #rotateLeft / #rotateRight`、`TreeSet#addFirst`、`HashSet#PRESENT`、`EnumSet$RegularEnumSet#elements`、`ArrayDeque#grow / #addFirst`、`PriorityQueue#siftUpComparable`、`AbstractList#modCount`、`Collections#synchronizedMap`、`ConcurrentHashMap#putVal / #computeIfAbsent / #sumCount`、`CopyOnWriteArrayList#lock / #iterator`、`ImmutableCollections#SALT32L`、`SequencedCollection#getFirst / #reversed`、`TimSort`（"Comparison method violates its general contract"）
- 兄弟主题：[Java 并发编程常见面试题总结](../concurrency/summary.md)（第 8 节并发容器）、[并发容器与阻塞队列](../concurrency/concurrent-collections.md)、[JDK 标准库中的设计模式巡礼](../../../design-patterns/patterns-in-jdk.md)

---

## 附：一页速记

**体系**
1. 两条根系：Collection（List/Set/Queue/Deque）与 Map，Map 不继承 Collection，靠 keySet/values/entrySet 三个视图适配。
2. RandomAccess 是标记接口，决定 for-index 还是迭代器；JDK 21 Sequenced Collections 统一了首尾操作与 reversed() 视图，HashSet 不在其中。

**List**
3. ArrayList 懒加载 10、1.5 倍扩容、Arrays.copyOf；序列化只写 size 个元素。
4. ArrayList vs LinkedList：绝大多数选 ArrayList；"LinkedList 插入快"只在持有 ListIterator 时成立。
5. Vector/Stack 方法级 synchronized 且继承滥用，用 ArrayList + ArrayDeque；subList 是视图不是拷贝。

**HashMap**
6. JDK 8 = 数组 + 链表 + 红黑树，尾插；hash 高 16 位异或到低位；容量 2 的幂用 (n-1)&hash。
7. 扩容按 e.hash & oldCap 拆 lo/hi 链，不重算 hash、不成环；树化 8 / 退化 6 / 表长 64，泊松分布千万分之一。
8. 允许一个 null key；并发 7 成环 8 丢数据；遍历用 entrySet；预分配用 newHashMap(n)；computeIfAbsent 里别改 map。

**哈希契约**
9. equals 相等必须 hashCode 相等；只重写 equals 等于 key 找不回来；可变 key 是泄漏之源。
10. String/Integer/record 不可变、hash 稳定，是天然好 key；HashDoS 的应对：7u6 替代哈希（默认关）→ 8 树化。

**LinkedHashMap · TreeMap**
11. LinkedHashMap = HashMap + 双向链表；accessOrder=true 时 get 也算结构修改（modCount++），LRU 用 removeEldestEntry。
12. TreeMap 红黑树 O(log n)；只认 compare 不认 equals，BigDecimal 与 equals 不一致；TimSort 报契约错误根因在比较器。

**Set · Queue**
13. HashSet = HashMap + PRESENT；LinkedHashSet 插入序；TreeSet 排序序；EnumSet 位图 O(1)；Set.of 顺序故意随机。
14. Deque 两套 API（抛异常 / 特殊值）；ArrayDeque 循环数组优于 LinkedList；PriorityQueue 堆、迭代无序、无界。

**迭代器**
15. modCount 检测结构性修改；foreach 中 remove：大多抛 CME，删倒数第二个不抛但漏元素。
16. 正确姿势：removeIf / iterator.remove / 倒序 for / COW 快照 / CHM 弱一致；"fail-safe"不是官方术语。

**不可变与工具**
17. Arrays.asList 固定大小视图 / unmodifiable 只读视图 / List.of·copyOf 真正不可变且拒绝 null；Stream.toList 不可变但**允许 null**，toUnmodifiableList（JDK 10）才拒绝 null。
18. toMap 重复 key 传 merge、value 别为 null；toArray(String[]::new)；Properties 用 setProperty。

**线程安全**
19. synchronizedMap 迭代要手动 synchronized；CHM 7 分段锁 8 CAS + 桶头 synchronized，禁 null（二义性）、size 弱一致、复合操作用原子方法。
20. CopyOnWrite 写复制 O(n)、快照迭代不抛 CME 不支持 remove，只用于读多写极少；虚拟线程下 synchronized 容器在 JDK 21 会 pinning（24 已解）。

**新特性**
21. 9 List.of / Set.of / Map.of / Map.entry；10 copyOf（已不可变则不拷贝）；11 toArray(IntFunction)。
22. 16 Stream.toList（不可变）+ record 作 key；19 newHashMap 按元素数预分配；21 Sequenced Collections 统一首尾操作与 reversed 视图。

**一句话**
> Java 集合的所有面试题，最终都指向同一个判断：**你知不知道自己正在用"数组 / 链表 / 哈希 / 红黑树"四种结构的某一种换取某种复杂度优势，并且清楚这个选择在哪里退化、代价由谁承担、什么场景该换容器。**

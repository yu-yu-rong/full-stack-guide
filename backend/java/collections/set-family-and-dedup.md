# Set 家族与去重：HashSet/LinkedHashSet/TreeSet 底层、EnumSet、BitSet、并发 Set

> 一句话概括：所有 Set 的「去重」都只是手段——HashSet 把元素当 HashMap 的 key、TreeSet 当 TreeMap 的 key、EnumSet 当 long 里的一个 bit，
> 判断「相同」的依据分别是 `equals/hashCode`、`compareTo/compare` 和 `ordinal`；选错依据就会出现「假重复」或「被吞掉的元素」。
> 本文讲清每种 Set 的底层机制、顺序从哪来、代价是什么，以及 List 去重与集合运算里的经典性能坑。

预计阅读时间：大约 120 分钟

所属主题：[Java 集合常见面试题总结](summary.md)

**版本基线**：以 **JDK 21（LTS）** 源码为主基线（本机 Corretto 21.0.6 的 `src.zip`，示例均在 JDK 21.0.6 上编译运行通过）；JDK 8 是集合实现的分水岭（`HashMap` 树化、`newKeySet`、`BitSet#stream` 等），JDK 8 与 JDK 21 行为不同的地方单独注明；JDK 9+ 特性注明引入版本（本篇涉及 JDK 9 `Set.of`、JDK 10 `Set.copyOf`、JDK 19 `HashSet.newHashSet`/`HashMap.newHashMap`、JDK 21 Sequenced Collections）。JDK 25 为当前最新 LTS（2025-09 发布）。源码锚点用 `类名#方法名` 标注；凡与常见「网传说法」不一致之处，均以本机源码为准并写明核对结果。HashMap 的 put/resize 细节归 [HashMap 源码深度](hashmap-source-deep-dive.md)，`equals/hashCode` 契约归 [哈希契约与键设计](hash-contract-and-special-maps.md)，本文只讲 Set 如何复用它们。

---

## 0. 阅读路线

| 读者 | 建议阅读 | 关注点 |
| --- | --- | --- |
| 初级（1 年内） | 1、2.1~2.2、3.1、4.1~4.3、5.1~5.2、6、9.1、9.3、10 | Set 怎么用、三种「顺序」、HashSet 底层是什么、List 去重保序、选型表 |
| 中级（1~3 年） | 全部，重点 2.3~2.5、3.2~3.3、4.4、5.3~5.4、7.1~7.4、9.2、9.4 | 构造器预分配、LinkedHashSet 的 JDK 21 方法、EnumSet 位运算、removeAll 性能悬崖 |
| 高级（3 年+） | 2.6、4.5、5.5~5.6、7.4、8.3~8.5、9.4、11 | 内存账、序列化代理、迭代语义、布隆过滤器、排查清单 |
| 选型/架构 | 1.2、7.6、8.3~8.4、9.2、10、11 | 并发 Set 选型、稠密 ID 用 BitSet 还是 HashSet、按属性去重方案 |

目录：

1. Set 接口：去重语义与「顺序」的三种含义
2. HashSet：披着 Set 外衣的 HashMap（必考源码）
3. LinkedHashSet：保插入序的 HashSet
4. TreeSet：TreeMap 的 keySet + NavigableSet
5. EnumSet：一个 long 装下整个枚举（重点源码）
6. Set.of 与 Set.copyOf（JDK 9/10）
7. 并发 Set：四种选择与各自的迭代语义
8. BitSet：不是 Set 的位图
9. 去重与集合运算（必考）
10. 选型表
11. 边界与排查清单
12. 高频追问集
13. 参考资料

---

## 1. Set 接口：去重语义与「顺序」的三种含义

### 1.1 Set = Collection + 去重契约

**结论**：`Set<E>` 接口本身**没有新增任何方法**（JDK 21 源码 `public interface Set<E> extends Collection<E>`，只增加了 `of`/`copyOf` 静态工厂），它只是在 `Collection` 之上加了一条契约：**不包含重复元素**，最多一个 `null`。「重复」的定义由 Javadoc 写死为 `equals`：`add` 返回 `false` 就是「已存在」，这也是 Set 唯一的「去重反馈」。

| API | 语义 | 来源 |
| --- | --- | --- |
| `boolean add(E e)` | 已存在则不变、返回 `false`——唯一的「去重反馈」 | `Collection`，Set 收紧契约 |
| `boolean addAll(c)` / `removeAll(c)` / `retainAll(c)` / `containsAll(c)` | 并 / 差 / 交 / 子集（`removeAll` 见 9.4 性能坑） | `Collection`，`AbstractSet` 覆写 `removeAll` |
| `Set.of(...)` / `Set.copyOf(...)` | 不可变集合 | JDK 9 / JDK 10 |

**边界**：`contains(Object o)` / `remove(Object o)` 的参数是 `Object` 而不是 `E`——这意味着 `Set<String>.contains(42)` 编译通过、只是返回 `false`；同时也意味着「传进去一个类型不对的对象」不会被编译器拦下。另一个常被忽略的点：**`Set` 的 `equals` 与顺序无关**（两个 `Set` 元素相同即相等，`HashSet` 与 `TreeSet` 也可以相等），`hashCode` 是所有元素 `hashCode` 之和。

### 1.2 「顺序」的三种含义：插入序、排序、哈希序

**结论**：面试里「Set 有序吗」这个问题必须先反问「哪种 Set、哪种序」。JDK 21 的接口层次把这件事形式化了：

| 顺序类型 | 含义 | 谁保证 | 对应接口/实现 |
| --- | --- | --- | --- |
| 插入序（encounter order） | 元素按插入先后排列 | 双向链表 | `SequencedSet`（JDK 21）/ `LinkedHashSet` |
| 排序（sorted） | 按 `Comparable`/`Comparator` 升序 | 红黑树 / 跳表 | `SortedSet` → `NavigableSet`：`TreeSet`、`ConcurrentSkipListSet` |
| 哈希序 | 按 `hash & (n-1)` 落桶，随容量变化 | 无保证 | `HashSet`、`newKeySet`、`Set.of` |

接口层次（JDK 21，源码已核对）：

```mermaid
classDiagram
    class Collection~E~
    class Set~E~
    class SequencedCollection~E~ {
        +addFirst(E)
        +addLast(E)
        +getFirst() E
        +getLast() E
        +reversed() SequencedCollection
    }
    class SequencedSet~E~ {
        +reversed() SequencedSet
    }
    class SortedSet~E~ {
        +comparator()
        +first() E
        +last() E
        +subSet() SortedSet
    }
    class NavigableSet~E~ {
        +lower(E) E
        +floor(E) E
        +ceiling(E) E
        +higher(E) E
        +pollFirst() E
        +descendingSet() NavigableSet
    }
    Collection~E~ <|-- Set~E~
    Collection~E~ <|-- SequencedCollection~E~
    Set~E~ <|-- SequencedSet~E~
    SequencedCollection~E~ <|-- SequencedSet~E~
    SequencedSet~E~ <|-- SortedSet~E~
    SortedSet~E~ <|-- NavigableSet~E~
    Set~E~ <|-- HashSet
    SequencedSet~E~ <|-- LinkedHashSet
    NavigableSet~E~ <|-- TreeSet
    NavigableSet~E~ <|-- ConcurrentSkipListSet
    Set~E~ <|-- EnumSet
    Set~E~ <|-- CopyOnWriteArraySet
```

**核对结果（与网传说法不同，高频扣分点）**：

- `SequencedSet<E> extends SequencedCollection<E>, Set<E>`（`@since 21`）；
- **`SortedSet<E> extends Set<E>, SequencedSet<E>`**——JDK 21 把 `SortedSet` 也接到了 `SequencedSet` 上。因此 **`TreeSet` 与 `ConcurrentSkipListSet` 都是 `SequencedSet`**：`getFirst()`/`getLast()`/`reversed()` 可用（`getFirst` 即最小元素），只是 `addFirst`/`addLast` 抛 `UnsupportedOperationException`（`TreeSet#addFirst` 源码注释：顺序由比较方法决定，不支持显式定位）；
- **只有 `HashSet` 不实现 `SequencedSet`**；`EnumSet`、`Set.of`、`CopyOnWriteArraySet`、`newKeySet` 也都不实现（可运行示例见 3.3，JDK 21.0.6 实测输出）。

`SequencedCollection` 的默认实现解释了为什么 `TreeSet` 不写代码也能 `getFirst`：`getFirst()` 默认就是 `this.iterator().next()`，`getLast()` 是 `this.reversed().iterator().next()`，`addFirst`/`addLast` 默认抛 `UnsupportedOperationException`。

### 1.3 最小示例

```java
// 可运行，JDK 21.0.6
Set<String> hash = new HashSet<>(List.of("b", "a", "b"));
Set<String> linked = new LinkedHashSet<>(List.of("b", "a", "b"));
Set<String> tree = new TreeSet<>(List.of("b", "a", "b"));
System.out.println(hash.add("c") + " " + hash.add("c"));   // true false：去重反馈
System.out.println(hash.equals(linked));                   // true：Set 相等与顺序无关
System.out.println(hash instanceof SequencedSet<?>);       // false
System.out.println(tree instanceof SequencedSet<?>);       // true（经 SortedSet 继承）
```

---

## 2. HashSet：披着 Set 外衣的 HashMap（必考源码）

### 2.1 结构：一个 HashMap + 一个共享的哑元对象

**结论**：`HashSet` 自己不存任何元素，全部元素是内部 `HashMap` 的 **key**，value 永远是同一个 `static final Object PRESENT`。

```java
// JDK 21 java/util/HashSet.java（已核对；JDK 8/11 两个字段都是 private）
transient HashMap<E,Object> map;                 // JDK 21：包私有，便于同包的 LinkedHashSet 访问
static final Object PRESENT = new Object();      // 所有 entry 共享的哑元 value，不随元素增长
```

```mermaid
flowchart LR
    S["HashSet&lt;E&gt;"] -->|"map"| M["HashMap&lt;E,Object&gt;"]
    M --> T["Node[] table"]
    T --> N1["Node(key=e1, value=PRESENT)"]
    T --> N2["Node(key=e2, value=PRESENT)"]
    N2 --> N3["Node(key=e3, value=PRESENT)<br/>next 链"]
    P["PRESENT（全局一个）"] -.-> N1 & N2 & N3
```

**为什么复用 HashMap 而不自己写哈希表**：哈希表的全部难点（扰动、扩容、树化、冲突处理）都在 `HashMap` 里实现并经过多年打磨，Set 只需要「key 的集合」这一半语义；一个共享 `PRESENT` 比为每个元素分配独立 value 省内存，也比用 `Boolean.TRUE` 更干净（避免与元素本身是 Boolean 时产生混淆）。

### 2.2 六个核心方法的源码

| 方法 | JDK 21 源码 | 要点 |
| --- | --- | --- |
| `add(E e)` | `return map.put(e, PRESENT)==null;` | `put` 返回旧值，`null` 表示 key 不存在 → 返回 `true` |
| `contains(Object o)` | `return map.containsKey(o);` | 只查 key，不碰 value |
| `remove(Object o)` | `return map.remove(o)==PRESENT;` | 比较引用 `==`：PRESENT 是单例 |
| `size()` / `isEmpty()` / `clear()` | `map.size()` / `map.isEmpty()` / `map.clear()` | 纯委托 |
| `iterator()` | `return map.keySet().iterator();` | 迭代的是 keySet 视图，顺序 = 桶顺序 |
| `spliterator()` | `new HashMap.KeySpliterator<>(map, 0, -1, 0, 0)` | `@since 1.8`，报告 `SIZED \| DISTINCT`，late-binding + fail-fast |
| `toArray()` | `map.keysToArray(new Object[map.size()])` | 直接拷 key，不经迭代器 |

`spliterator` 报告 `DISTINCT` 而不报告 `ORDERED`/`SORTED`，所以 `HashSet.stream()` 的 `forEach` 顺序「不保证」是接口层面的明确声明，不是 bug。

### 2.3 五个构造器与预分配公式（JDK 8 与 JDK 19+ 不同）

| 构造器 | JDK 8 / 11 | JDK 21 |
| --- | --- | --- |
| `HashSet()` | `new HashMap<>()`（容量 16，负载因子 0.75） | 同左 |
| `HashSet(int initialCapacity)` | `new HashMap<>(initialCapacity)` | 同左 |
| `HashSet(int, float loadFactor)` | `new HashMap<>(initialCapacity, loadFactor)` | 同左 |
| `HashSet(Collection<? extends E> c)` | `new HashMap<>(Math.max((int) (c.size()/.75f) + 1, 16))` | `HashMap.newHashMap(Math.max(c.size(), 12))` |
| `HashSet(int, float, boolean dummy)` | `new LinkedHashMap<>(initialCapacity, loadFactor)` | 同左（**包私有，只给 `LinkedHashSet` 用**） |

**机制**：`HashMap.newHashMap(n)`（`@since 19`）= `new HashMap<>(calculateHashMapCapacity(n))`，而 `calculateHashMapCapacity(n)` = `(int) Math.ceil(n / 0.75)`。两者目标一致：**让 `c.size()` 个元素放进去不触发扩容**——JDK 8 的 `size/.75f + 1` 与 JDK 19+ 的 `ceil(size/0.75)` 都是先按负载因子反推容量，再由 `HashMap` 构造器的 `tableSizeFor` 向上取 2 的幂。JDK 19 额外把下限从 16 改成 `max(size, 12)`，再经 `ceil(12/0.75)=16` 得到同样的 16。

**实践**：JDK 19+ 预分配请直接用 `HashSet.newHashSet(int)`（`@since 19`，负数抛 `IllegalArgumentException`），它就是上述公式的静态工厂；JDK 8/11 手写 `(int) (expected / 0.75f) + 1`。

### 2.4 迭代顺序由哈希与表长决定（可运行示例）

**结论**：`HashSet` 的迭代顺序 = 元素在桶数组的物理布局 = `(hash & (n-1), 链表位置)`。因此它**与插入顺序无关、与元素值的大小无关**，而且**同一个集合换一个初始容量，顺序就会变**。

```java
// 可运行，JDK 21.0.6 与 JDK 8（1.8.0_202）输出一致
// 1) 小整数的「有序」假象：Integer.hashCode == value，表长 16 时 0~8 正好落在下标 0~8
Set<Integer> small = new HashSet<>(Arrays.asList(5, 3, 8, 1, 0, 4, 7, 2, 6));
System.out.println(small);                 // [0, 1, 2, 3, 4, 5, 6, 7, 8]  看起来像排序，纯属巧合

// 2) 元素值 >= 表长时，「同一组元素、不同容量、不同顺序」
Set<Integer> t16 = new HashSet<>(16); t16.addAll(Arrays.asList(0, 16, 32, 1, 17));  // 5 个元素 < 阈值 12，表长保持 16
Set<Integer> t64 = new HashSet<>(64); t64.addAll(Arrays.asList(0, 16, 32, 1, 17));
System.out.println(t16);                   // [0, 16, 32, 1, 17]   下标 = v & 15 → 0,0,0,1,1
System.out.println(t64);                   // [0, 1, 16, 17, 32]   下标 = v & 63 → 0,1,16,17,32

// 3) 字符串：既不是插入序也不是字典序；容量不同，顺序又不同
Set<String> s1 = new HashSet<>(), s2 = new HashSet<>(64);
for (String w : new String[]{"banana", "apple", "cherry", "date", "fig", "grape"}) { s1.add(w); s2.add(w); }
System.out.println(s1 + " | " + s2);       // [banana, date, apple, cherry, fig, grape] | [date, cherry, fig, apple, banana, grape]
System.out.println(s1.equals(s2));         // true：Set 相等与顺序无关
```

**边界/代价**：

- 不要把 `HashSet` 的输出顺序写进断言、快照测试或接口契约；`HashSet.toString()` 变化是升级 JDK 或改初始容量后的「正常现象」。
- 小整数 `HashSet` 看起来升序，是 `Integer.hashCode == value` 且元素 < 表长时的巧合；一旦元素 ≥ 表长或触发扩容，顺序就乱。**用它来「排序」是最经典的误用**。
- 迭代代价与**容量**成正比：Javadoc 明确「迭代时间 ∝ 元素数 + 桶容量」，所以初始容量设得过大（或负载因子过低）会拖慢迭代，不只是浪费内存。

### 2.5 内存账（估算，压缩指针 64 位）

**结论**：`HashSet` 每个元素的边际成本 ≈ 一个 `HashMap.Node`；`LinkedHashSet` 再加两个引用；`TreeSet` 的节点更大。以下按字段布局估算（对象头 12 字节 + 字段 + 8 字节对齐），**非精确测量**：

| 实现 | 节点类与字段（源码） | 每元素估算 | 100 万元素（不含元素对象本身、不计树化） |
| --- | --- | --- | --- |
| `HashSet` | `HashMap.Node`：`int hash`、`K key`、`V value`、`Node next` → 12+4×4=28 → 对齐 32 B | 32 B | ≈ 32 MB + 表（2^21 桶 × 4 B ≈ 8 MB）≈ **40 MB** |
| `LinkedHashSet` | `LinkedHashMap.Entry extends Node` 加 `before, after` → 36 → 对齐 40 B | 40 B | ≈ 40 MB + 表 8 MB ≈ **48 MB** |
| `TreeSet` | `TreeMap.Entry`：`key, value, left, right, parent, boolean color` → 33 → 对齐 40 B | 40 B | ≈ **40 MB**（无桶表） |
| `EnumSet`（≤64 个常量） | 整个集合就一个 `long elements` | **≈ 0**（全集合 32 B） | 不适用 |
| `BitSet` | `long[] words` | **1 bit** | 稠密 ID 100 万个 ≈ **125 KB** |

若元素是 `Integer`（>127 不走缓存，每个 16 B），`HashSet<Integer>` 存 100 万个还要再加 16 MB——这就是 8.3 里「稠密整数 ID 别用 `HashSet<Integer>`」的来源。

### 2.6 边界与代价

| 边界 | 说明 |
| --- | --- |
| 依赖 `hashCode`/`equals` | 两者不一致会产生「假重复」（`contains` 找不到已 `add` 的元素）；详见 [哈希契约与键设计](hash-contract-and-special-maps.md) |
| 可变对象作元素 | 加入后修改了参与 `hashCode` 的字段 → 元素「丢失」，`remove` 也删不掉 |
| 允许一个 `null` | `HashMap` 对 `null` key 固定放 0 号桶，`HashSet.add(null)` 合法且只会存一个 |
| 非线程安全 | 并发 `put` 在 JDK 7 会成环死循环、JDK 8 改为覆盖/丢数据但仍不安全；并发方案见第 7 节 |
| fail-fast 迭代器 | `modCount` 机制，迭代中结构性修改抛 `ConcurrentModificationException`，细节见 [迭代器与 fail-fast](iterator-fail-fast-and-spliterator.md) |
| 序列化 | 自定义 `writeObject` 写容量、负载因子、size、元素；`readObject` 按 `instanceof LinkedHashSet` 决定重建 `LinkedHashMap` 还是 `HashMap`，并把负载因子 `Math.clamp` 到 0.25~4.0 |

**追问：`HashSet` 为什么用 `Object PRESENT` 而不是 `null`？** `add` 依赖 `map.put(e, PRESENT) == null` 判断「之前不存在」，`remove` 依赖 `map.remove(o) == PRESENT`；value 若是 `null`，`put` 的返回值就无法区分「新增」与「覆盖了 null」。`ConcurrentHashMap.newKeySet()` 同理用 `Boolean.TRUE`，且 CHM 本身禁止 null。

---

## 3. LinkedHashSet：保插入序的 HashSet

### 3.1 委托 LinkedHashMap（accessOrder=false）

**结论**：`LinkedHashSet extends HashSet`，唯一区别是构造器通过 `HashSet(int, float, boolean dummy)` 这个包私有构造器把 `map` 换成 `LinkedHashMap`，所以 `add/contains/remove/iterator` 全部沿用 `HashSet` 的代码，零重写。

```java
// JDK 21 LinkedHashSet（已核对）
public class LinkedHashSet<E> extends HashSet<E> implements SequencedSet<E>, Cloneable, java.io.Serializable {
    public LinkedHashSet(int initialCapacity, float loadFactor) { super(initialCapacity, loadFactor, true); }
    public LinkedHashSet(int initialCapacity)                    { super(initialCapacity, .75f, true); }
    public LinkedHashSet()                                       { super(16, .75f, true); }
    public LinkedHashSet(Collection<? extends E> c) {            // JDK 8：super(Math.max(2*c.size(), 11), .75f, true)
        super(HashMap.calculateHashMapCapacity(Math.max(c.size(), 12)), .75f, true);
        addAll(c);
    }
}
// HashSet(int, float, boolean dummy) → map = new LinkedHashMap<>(initialCapacity, loadFactor);
// LinkedHashMap(int, float) 内部：super(initialCapacity, loadFactor); accessOrder = false;
```

`accessOrder = false` 意味着**访问不改变顺序**，只有插入决定顺序；「重新 `add` 已有元素不会把它挪到队尾」（Javadoc 原文：encounter order is not affected if an element is re-inserted）。需要「访问即移动」的 LRU 语义要显式 `new LinkedHashMap<>(16, .75f, true)`，见 [LinkedHashMap 与 LRU](linkedhashmap-and-lru.md)。

### 3.2 代价：Entry 多两个引用

`LinkedHashMap.Entry extends HashMap.Node` 多了 `Entry<K,V> before, after` 两个字段，每元素多 8 字节（估算），并且每次插入多维护一次双向链表（`linkNodeLast`）。换来的是**迭代只走链表，时间 ∝ 元素数而与容量无关**（Javadoc 明确：`HashSet` 迭代 ∝ 容量，`LinkedHashSet` 迭代 ∝ size）——所以当表很稀疏时，`LinkedHashSet` 的迭代反而比 `HashSet` 快。它的 `spliterator()` 是 `Spliterators.spliterator(this, DISTINCT | ORDERED)`，额外报告 `ORDERED`。

### 3.3 JDK 21：SequencedSet 方法的真实实现（可运行示例）

| 方法 | JDK 21 `LinkedHashSet` 源码 | 语义 |
| --- | --- | --- |
| `addFirst(e)` | `map().putFirst(e, PRESENT)` | 已存在则**搬到队首**（`putFirst` 会重链接） |
| `addLast(e)` | `map().putLast(e, PRESENT)` | 已存在则搬到队尾 |
| `getFirst()` / `getLast()` | `map().sequencedKeySet().getFirst()/getLast()` | 空 → `NoSuchElementException` |
| `removeFirst()` / `removeLast()` | `map().sequencedKeySet().removeFirst()/removeLast()` | 空 → `NoSuchElementException` |
| `reversed()` | 返回 `reversed()` 方法内的**具名局部类** `ReverseLinkedHashSetView extends AbstractSet<E> implements SequencedSet<E>` | **视图**：内部把 first/last 互换转发给原集合，`reversed().reversed() == this` |

```java
// 可运行，JDK 21.0.6
LinkedHashSet<String> lhs = new LinkedHashSet<>(List.of("a", "b", "c"));
lhs.addFirst("z");  lhs.addLast("a");        // a 已存在 → 被挪到队尾
System.out.println(lhs);                     // [z, b, c, a]
System.out.println(lhs.reversed());          // [a, c, b, z]
System.out.println(lhs.removeLast() + " -> " + lhs);   // a -> [z, b, c]

// 谁实现了 SequencedSet？（实测）
new HashSet<>() instanceof SequencedSet<?>                          // false
new TreeSet<>() instanceof SequencedSet<?>                          // true（经 SortedSet）
(Object) EnumSet.allOf(Thread.State.class) instanceof SequencedSet<?>  // false
Set.of(1) instanceof SequencedSet<?>                                // false
```

**追问：为什么上面 `EnumSet` 那行要先转 `Object`？** JDK 21 的 `EnumSet` 是 `sealed` 类（`permits JumboEnumSet, RegularEnumSet`），而两个子类都没有实现 `SequencedSet`，javac 能在编译期证明 `EnumSet x instanceof SequencedSet` 永远为假，于是直接报「不兼容的类型」——这是 sealed 类对 `instanceof` 的类型收紧效应，比运行期返回 `false` 更早。

### 3.4 边界

- 仍然是「哈希表 + 链表」：`hashCode` 契约的坑一个不少（2.6 全部适用）。
- `addFirst/addLast` 对已存在元素是「移动」而不是「忽略」，与 `add` 的「忽略」不同——JDK 21 新增的语义差异，混用时要小心。
- `reversed()` 是视图不是拷贝，改视图会写穿到原集合；`reversed().add(e)` 等价于原集合 `add(e)`。
- 去重保序首选：`new LinkedHashSet<>(list)`，简洁且保留「首次出现位置」。

---

## 4. TreeSet：TreeMap 的 keySet + NavigableSet

### 4.1 结构与三个核心方法

**结论**：与 `HashSet` 同一思路，元素是 `NavigableMap<E,Object>`（实际为 `TreeMap`）的 key，value 是 `PRESENT`；所有比较走 `compareTo`/`compare`，基础操作 O(log n)。

```java
// JDK 21 TreeSet（已核对）
public class TreeSet<E> extends AbstractSet<E> implements NavigableSet<E>, Cloneable, java.io.Serializable {
    private transient NavigableMap<E,Object> m;            // 字段类型是 NavigableMap，不绑死 TreeMap
    private static final Object PRESENT = new Object();
    public boolean add(E e)      { return m.put(e, PRESENT)==null; }
    public boolean contains(Object o) { return m.containsKey(o); }
    public boolean remove(Object o)   { return m.remove(o)==PRESENT; }
    public Iterator<E> iterator()     { return m.navigableKeySet().iterator(); }  // 升序
    public NavigableSet<E> descendingSet() { return new TreeSet<>(m.descendingMap()); }
    public Spliterator<E> spliterator()    { return TreeMap.keySpliteratorFor(m); } // SIZED|DISTINCT|SORTED|ORDERED
}
```

注意字段类型是 `NavigableMap` 而非 `TreeMap`：`descendingSet()`/`subSet()` 等返回的 `TreeSet` 包装的是 TreeMap 的**视图 map**（`DescendingSubMap`、`AscendingSubMap`），`spliterator` 再通过 `TreeMap.keySpliteratorFor` 分派回原树。

### 4.2 去重依据是 compareTo==0，不是 equals

**结论**（Javadoc 原文）：「a TreeSet instance performs all element comparisons using its compareTo (or compare) method, so two elements that are deemed equal by this method are, from the standpoint of the set, equal.」——顺序与 `equals` 不一致时，TreeSet 的行为仍然「良定义」，只是不再遵守 `Set` 的一般契约。

```java
// 可运行，JDK 21.0.6
TreeSet<BigDecimal> nums = new TreeSet<>();
nums.add(new BigDecimal("1.0")); nums.add(new BigDecimal("1.00"));
System.out.println(nums.size());   // 1：1.0.compareTo(1.00) == 0 → 被当作重复
System.out.println(new HashSet<>(List.of(new BigDecimal("1.0"), new BigDecimal("1.00"))).size());  // 2：equals 为 false
```

这正是 9.2「按属性去重」能用 `TreeSet + Comparator` 的原理，也是「TreeSet 里两个 `equals` 不相等的对象被吞掉一个」这个 bug 的根源。`compareTo` 契约、TimSort 对比较器的要求见 [TreeMap 红黑树与排序体系](treemap-and-comparison.md)。

### 4.3 NavigableSet API 速查（可运行，JDK 21.0.6）

以 `ts = [1, 2, 3, 4, 5]` 为例：

| 方法 | 含义 | 实测 |
| --- | --- | --- |
| `first()` / `last()` | 最小 / 最大（空 → `NoSuchElementException`） | `1` / `5` |
| `lower(3)` / `floor(3)` / `ceiling(3)` / `higher(3)` | 严格小于 / ≤ / ≥ / 严格大于 | `2` / `3` / `3` / `4` |
| `floor(0)` / `higher(5)` | 越界返回 `null`，不抛异常 | `null` / `null` |
| `pollFirst()` / `pollLast()` | 取出并删除最小 / 最大 | `1` / `5` → `[2, 3, 4]` |
| `subSet(2, 4)` | `[2, 4)`：左闭右开 | `[2, 3]` |
| `subSet(2, true, 4, true)` | JDK 1.6 的 inclusive 重载 | `[2, 3, 4]` |
| `headSet(4)` / `tailSet(2)` | `< 4` / `≥ 2` | `[2, 3]` / `[2, 3, 4]` |
| `descendingSet()` / `descendingIterator()` | 降序视图 / 降序迭代器 | `[4, 3, 2]` |
| `addFirst(e)` / `addLast(e)` | **抛 `UnsupportedOperationException`**（JDK 21） | UOE |

**视图是活的**：`ts.subSet(2, true, 4, true).remove(3)` 会从原集合删掉 3（实测 `ts=[2, 4]`）。试图把元素插入视图范围之外会抛 `IllegalArgumentException`——范围视图不是拷贝。

### 4.4 `TreeSet(SortedSet)` 的线性建树

**结论**：`new TreeSet<>(sortedSet)` 在「目标为空、来源是 `SortedSet`、比较器相同」时走 **O(n)** 建树，否则逐个 `add` 是 O(n log n)。

```java
// JDK 21 TreeSet#addAll（已核对）
if (m.size()==0 && c.size() > 0 && c instanceof SortedSet && m instanceof TreeMap<E, Object> map) {
    SortedSet<? extends E> set = (SortedSet<? extends E>) c;
    if (Objects.equals(set.comparator(), map.comparator())) {
        map.addAllForTreeSet(set, PRESENT);       // → TreeMap#buildFromSorted：从中位数递归建平衡树
        return true;
    }
}
return super.addAll(c);
```

两个细节：

- `TreeSet(SortedSet s)` 是 `this(s.comparator()); addAll(s);`——**沿用来源的比较器**；`TreeSet(Collection c)` 是 `this(); addAll(c);`——**改用自然序**。实参静态类型决定重载：`new TreeSet<>(另一个TreeSet)` 选中前者，想强制自然序要先转成 `Collection`（实测：`TreeSet(SortedSet reverse)` 保留 `ReverseComparator`，`TreeSet((Collection) 同一对象)` 变成自然序）。
- 来源若已有序，逐个 `add` 不会退化成链表（红黑树自平衡），O(n) 建树只是省掉 log 因子和旋转成本。

### 4.5 边界

| 边界 | 说明 |
| --- | --- |
| 自然序下 `add(null)` → NPE | `Comparable` 比较前 `key.compareTo` 直接空指针；实测 `new TreeSet<>().add(null)` 抛 NPE。给了允许 null 的比较器（如 `Comparator.nullsFirst(...)`）就能放 |
| 不可比较元素 → `ClassCastException` | 实测：`TreeSet<Object>` 先 `add("a")` 再 `add(1)` 抛 CCE |
| `contains`/`remove` 也用比较 | 传入不可比较类型同样 CCE，而不是返回 `false` |
| O(log n) 但常数大 | 每次操作都要走树；只为了「去重」而不需要排序/范围查询时，`HashSet` 更快更省 |
| 迭代有序 | `spliterator` 报告 `SORTED`，`stream()` 遇到 `sorted()` 会被短路；`forEach` 升序 |

---

## 5. EnumSet：一个 long 装下整个枚举（重点源码）

### 5.1 sealed 抽象类 + 两个实现

**结论**：`EnumSet` 不是「哈希表」，而是**位向量**：枚举常量的 `ordinal()` 就是 bit 下标。常量数 ≤ 64 时整个集合就是一个 `long`（`RegularEnumSet`），超过 64 个才升级为 `long[]`（`JumboEnumSet`）。

```java
// JDK 21 EnumSet（已核对；JDK 8/11 为 public abstract class，尚无 sealed）
public abstract sealed class EnumSet<E extends Enum<E>> extends AbstractSet<E>
        implements Cloneable, java.io.Serializable permits JumboEnumSet, RegularEnumSet {
    final transient Class<E> elementType;     // 元素类型
    final transient Enum<?>[] universe;       // 该枚举的全部常量（缓存，共享，不 clone）
    public static <E extends Enum<E>> EnumSet<E> noneOf(Class<E> elementType) {
        Enum<?>[] universe = getUniverse(elementType);
        if (universe == null) throw new ClassCastException(elementType + " not an enum");
        if (universe.length <= 64) return new RegularEnumSet<>(elementType, universe);
        else                       return new JumboEnumSet<>(elementType, universe);
    }
}
final class RegularEnumSet<E extends Enum<E>> extends EnumSet<E> { private long elements = 0L; ... }
final class JumboEnumSet<E extends Enum<E>> extends EnumSet<E>   { private long elements[]; private int size = 0; ... }
```

`getUniverse` 通过 `SharedSecrets.getJavaLangAccess().getEnumConstantsShared(elementType)` 拿到 JVM 反射维护的常量数组（不 clone，性能考虑），所以 `noneOf` 的时间与常量数无关。`JumboEnumSet` 的数组长度是 `(universe.length + 63) >>> 6`，并用一个冗余字段 `size` 避免每次 `size()` 都 `bitCount` 一遍。

### 5.2 工厂方法一览（可运行，JDK 21.0.6）

| 工厂 | 作用 | 实测 / 备注 |
| --- | --- | --- |
| `noneOf(Class)` | 空集，但类型已定 | 后续 `add` 会做类型检查 |
| `allOf(Class)` | 全集 | `noneOf` + `addAll()`：`elements = -1L >>> -universe.length` |
| `of(e)`…`of(e1..e5)`、`of(first, rest...)` | 1~5 个固定重载 + 可变参数 | 固定重载避免数组分配，Javadoc 说 varargs 版「likely to run slower」 |
| `range(from, to)` | 声明顺序区间，闭区间 | `from.compareTo(to) > 0` 抛 `IllegalArgumentException`；`RegularEnumSet#addRange`：`(-1L >>> (from - to - 1)) << from` |
| `complementOf(EnumSet)` | 补集 | `copyOf` + `complement()`；Regular：`elements = ~elements; elements &= -1L >>> -universe.length` |
| `copyOf(EnumSet)` | 同类型拷贝 | 直接 `s.clone()`（实测不是同一实例） |
| `copyOf(Collection)` | 从任意集合推断类型 | **非 `EnumSet` 且为空 → `IllegalArgumentException("Collection is empty")`**（Javadoc：must contain at least one element in order to determine the new enum set's element type） |

```java
// 可运行，JDK 21.0.6
enum Small { A, B, C, D }
EnumSet<Small> some = EnumSet.of(Small.C, Small.A);           // 乱序传入
System.out.println(some + " " + some.getClass().getSimpleName());  // [A, C] RegularEnumSet：输出按声明序
System.out.println(EnumSet.complementOf(some));               // [B, D]
System.out.println(EnumSet.range(Small.A, Small.C));          // [A, B, C]
System.out.println(EnumSet.copyOf(List.of(Small.B, Small.B, Small.D)));  // [B, D]
EnumSet.copyOf(List.<Small>of());                             // IllegalArgumentException: Collection is empty
some.add(null);                                               // NullPointerException
some.contains(null);  some.remove(null);                      // false  false（这两个不抛）
```

### 5.3 位运算源码：add / contains / remove / 批量运算

```java
// JDK 21 RegularEnumSet（已核对）
public boolean add(E e) {
    typeCheck(e);                                   // eClass != elementType && eClass.getSuperclass() != elementType → CCE
    long oldElements = elements;
    elements |= (1L << ((Enum<?>)e).ordinal());     // 置位
    return elements != oldElements;                 // 已经是 1 → 返回 false
}
public boolean remove(Object e) {
    if (e == null) return false;
    Class<?> eClass = e.getClass();
    if (eClass != elementType && eClass.getSuperclass() != elementType) return false;   // 类型不对 → false，不抛
    long oldElements = elements;
    elements &= ~(1L << ((Enum<?>)e).ordinal());    // 清位
    return elements != oldElements;
}
public boolean contains(Object e)   { ...; return (elements & (1L << ((Enum<?>)e).ordinal())) != 0; }
public int size()                    { return Long.bitCount(elements); }
public boolean containsAll(Collection<?> c) { if (!(c instanceof RegularEnumSet<?> es)) return super.containsAll(c);
                                              if (es.elementType != elementType) return es.isEmpty();
                                              return (es.elements & ~elements) == 0; }     // 一条指令
public boolean addAll(Collection<? extends E> c)    { ...; elements |= es.elements; ... }   // 或
public boolean removeAll(Collection<?> c)           { ...; elements &= ~es.elements; ... }  // 与非
public boolean retainAll(Collection<?> c)           { ...; elements &= es.elements; ... }    // 与
public boolean equals(Object o)                     { ...; return es.elements == elements; } // 一个 long 比较
```

`JumboEnumSet` 只多一步定位：`eWordNum = eOrdinal >>> 6`，然后 `elements[eWordNum] |= (1L << eOrdinal)`（移位量自动取低 6 位，等价于 `eOrdinal & 63`）。

**为什么 EnumSet 是最快的 Set**：没有哈希计算、没有桶、没有节点分配、没有 `equals` 调用——「相同」直接由 `ordinal` 定义，不可能出现 `hashCode` 契约问题；批量运算在同类型之间是单条 CPU 指令（Javadoc：Even bulk operations execute in constant time if their argument is also an enum set）。

### 5.4 迭代器：按 ordinal 扫位

```java
// JDK 21 RegularEnumSet.EnumSetIterator（已核对）
EnumSetIterator() { unseen = elements; }            // 构造时拷贝一份位图：快照
public boolean hasNext() { return unseen != 0; }
public E next() {
    if (unseen == 0) throw new NoSuchElementException();
    lastReturned = unseen & -unseen;                 // 取最低位的 1
    unseen -= lastReturned;                          // 清掉它
    return (E) universe[Long.numberOfTrailingZeros(lastReturned)];   // 低位序号 = ordinal
}
public void remove() { if (lastReturned == 0) throw new IllegalStateException(); elements &= ~lastReturned; lastReturned = 0; }
```

要点：

- **顺序 = 声明顺序**（ordinal 升序），与插入顺序无关（`of(C, A)` 输出 `[A, C]`）；
- **永不抛 CME**：Regular 的迭代器注释自称「snapshot iterator」——构造时拷贝 `elements`，之后迭代期间集合怎么改都看不到（实测迭代中 `add(D)`，迭代结果仍是 `[A, C]`）；Jumbo 的注释自称「weakly consistent」，因为 `hasNext` 会懒加载下一字 `elements[++unseenIndex]`，可能看到后续字的修改；
- `unseen & -unseen` + `numberOfTrailingZeros` 是位图扫描的标准写法，比逐 bit 判断快 64 倍。

### 5.5 序列化：SerializationProxy 让实现类成为细节

```java
// JDK 21 EnumSet（已核对）
Object writeReplace() { return new SerializationProxy<>(this); }     // 序列化的是代理：elementType + Enum<?>[] elements
private void readObject(java.io.ObjectInputStream s) throws InvalidObjectException { throw new InvalidObjectException("Proxy required"); }
// SerializationProxy#readResolve：
EnumSet<E> result = EnumSet.noneOf(elementType);   // 反序列化时重新按常量数选择 Regular/Jumbo
for (Enum<?> e : elements) result.add((E)e);
return result;
```

源码注释说明了动机：让「具体是哪个实现类」成为实现细节——枚举将来加到 65 个常量，旧流反序列化不会因为类名不匹配而失败。**代价**：序列化体积与元素数成正比而不是位图长度；反射 `readObject` 会被 `InvalidObjectException` 挡住（防伪造流）。`EnumSet` 的序列化与 `EnumMap` 的对应关系见 [Map 家族](map-family-and-navigation.md)。

### 5.6 边界与代价

| 边界 | 说明 |
| --- | --- |
| 只能放枚举 | 元素类型在创建时固定；`typeCheck` 不通过抛 CCE；`noneOf(非枚举类)` 抛 CCE |
| `add(null)` → NPE；`contains(null)`/`remove(null)` → false | Javadoc 原文：Attempts to test for the presence of a null element or to remove one will, however, function properly |
| `copyOf(Collection)` 空集合 → IAE | 因为无法从空集合推断元素类型；修法：`noneOf(X.class)` 再 `addAll` |
| 不同枚举类型混合 | `addAll` 非空异类型 → CCE；`retainAll` 异类型 → 直接清空 |
| 非线程安全 | 位运算是读-改-写，并发 `add` 会丢更新；要同步用 `Collections.synchronizedSet(EnumSet.noneOf(...))` |
| 不实现 `SequencedSet` | sealed 使编译期即可判定；但它天然按 ordinal 有序，`first()/last()` 语义可用 `iterator().next()` 替代 |
| 枚举常量顺序变化 | 序列化流里存的是常量**对象**（由枚举名反序列化），不是 ordinal，因此调整声明顺序不会破坏已序列化数据；但 `range`/`complement` 的语义随声明顺序变化 |

**追问：枚举超过 64 个常量后 `RegularEnumSet` 会变成 `JumboEnumSet` 吗？** 不会——实现类在 `noneOf` 时一次性选定，`universe` 是编译期固定的；同一个枚举类型的 `EnumSet` 永远是同一个实现类。

---

## 6. Set.of 与 Set.copyOf（JDK 9/10）

一句话：`Set.of`（JDK 9）/`Set.copyOf`（JDK 10）返回 `ImmutableCollections.Set12`（1~2 个元素）或 `SetN`（开放寻址、`EXPAND_FACTOR = 2`、线性探测）——**拒绝 null、不可修改、迭代顺序由 JVM 启动时的随机 `SALT32L` 决定且每次运行可能不同**（`SetNIterator` 的起点是 `(int) ((SALT32L * elements.length) >>> 32)`，`REVERSE = (SALT32L & 1) == 0` 还会随机反向）。**重复元素的处理两者不同**：`Set.of("a","a")` 直接抛 `IllegalArgumentException("duplicate element: a")`；`Set.copyOf(coll)` 先 `new HashSet<>(coll)` **静默去重**（保留首个）再 `Set.of(...)`，所以源含重复也不抛（JDK 21 `Set#copyOf` 源码：`Set.of(new HashSet<>(coll).toArray())`）。`Set.copyOf` 不保序；对已是不可变 Set 的入参直接返回同一实例。`ImmutableCollections` 的实现细节、`List.of`/`copyOf`/`toUnmodifiableSet` 的坑统一见 [不可变集合与工具类坑](immutable-collections-and-pitfalls.md)。

```java
// 可运行，JDK 21.0.6（顺序每次运行可能不同）
Set.of("banana", "apple", "cherry", "date")          // SetN，输出 [banana, date, cherry, apple]
Set.of("apple", "banana")                            // Set12，输出 [banana, apple]（本次 REVERSE=true）
Set.copyOf(new LinkedHashSet<>(List.of("banana", "apple", "cherry", "date")))  // SetN，同 Set.of 的顺序：不保序
Set.of("a", "a")                                     // IllegalArgumentException: duplicate element: a
Set.of("a", null)                                    // NullPointerException
Set.copyOf(s) == s                                   // true：不可变 Set 不再拷贝
```

---

## 7. 并发 Set：四种选择与各自的迭代语义

### 7.1 `ConcurrentHashMap.newKeySet()`（JDK 8）

**结论**：JDK 8 起最推荐的通用并发 Set。它返回 `ConcurrentHashMap.KeySetView<K,Boolean>`，底层就是一个 `ConcurrentHashMap<E,Boolean>`，value 统一是 `Boolean.TRUE`；CAS/桶锁/扩容细节见 [并发容器与阻塞队列](../concurrency/concurrent-collections.md)，这里只看 Set 语义。

```java
// JDK 21 ConcurrentHashMap（已核对，JDK 8 同形）
public static <K> KeySetView<K,Boolean> newKeySet() { return new KeySetView<>(new ConcurrentHashMap<K,Boolean>(), Boolean.TRUE); }
public static <K> KeySetView<K,Boolean> newKeySet(int initialCapacity) { ... }      // 只有两个重载
// KeySetView#add
public boolean add(K e) { V v; if ((v = value) == null) throw new UnsupportedOperationException(); return map.putVal(e, v, true) == null; }
```

| 语义 | 说明 |
| --- | --- |
| 无序 | 桶顺序，与 `HashSet` 同性质 |
| **不允许 null** | 实测 `add(null)` 抛 NPE（CHM 禁 null） |
| `add` 原子 | `putVal(..., onlyIfAbsent=true)` 返回 `null` 才算新增，并发下不会重复 |
| 迭代器弱一致 | 不抛 CME，可能也可能不看到迭代期间的修改；不保证 read-your-writes |
| `size()` 近似 | 并发修改时是估计值 |
| `spliterator` | 报告 `DISTINCT \| CONCURRENT`，适合并行流 |

### 7.2 `Collections.newSetFromMap`（JDK 6）

`newSetFromMap(Map<E,Boolean> map)` 是 JDK 6 的通用桥接（`@since 1.6`）：把任意 `Map<E,Boolean>` 的 keySet 包装成 `Set<E>`，**map 必须为空**否则 `IllegalArgumentException`。JDK 8 之前用它 + `ConcurrentHashMap` 得到并发 Set；运行时类型是 `Collections.SetFromMap`。它比 `newKeySet` 灵活（可配 `ConcurrentSkipListMap` 得到有序并发 Set），但 JDK 8+ 纯 CHM 场景直接 `newKeySet` 即可。

### 7.3 `ConcurrentSkipListSet`：有序并发 Set

`ConcurrentSkipListSet`（`@since 1.6`）`implements NavigableSet`，底层 `ConcurrentNavigableMap<E,Object> m`，`add` → `m.putIfAbsent(e, Boolean.TRUE) == null`，`remove` → `m.remove(o, Boolean.TRUE)`。无锁跳表，O(log n)，**弱一致迭代**，**null 永远抛 NPE**（`ConcurrentSkipListMap#doPut` 第一行 `if (key == null) throw new NullPointerException()`，与比较器是否允许 null 无关）。它经 `SortedSet` 也是 `SequencedSet`。跳表机制见 [Redis 跳表与有序集合](../../../redis/skiplist-and-sorted-set.md) 的对照讲解。

### 7.4 `CopyOnWriteArraySet`：版本核对结论（与网传不同）

**结论**：本机 **JDK 8（1.8.0_202）、JDK 11（11.0.24）、JDK 21（21.0.6）、JDK 23 的 `CopyOnWriteArraySet` 源码完全一致**（JDK 11 与 21 只差一行 Javadoc 示例）：`private final CopyOnWriteArrayList<E> al;`，`add` → `al.addIfAbsent(e)`，`addAll` → `al.addAllAbsent(c) > 0`，`iterator` → `al.iterator()`。**「JDK 11 起改为 `ConcurrentHashMap<E,Object>` + `Boolean.TRUE`」的说法与本机四个版本的源码不符**；「`ConcurrentHashMap` + `Boolean.TRUE`」是 `newKeySet()` 的 `KeySetView`（7.1）与 `ConcurrentSkipListSet`（7.3）的实现。JDK 11 在这条线上的真正变化是 **`CopyOnWriteArrayList` 的写锁从 `ReentrantLock` 改为 `synchronized(lock)`**（见并发专题 4.2）。

```java
// JDK 21 CopyOnWriteArraySet（已核对；JDK 8 同形）
public class CopyOnWriteArraySet<E> extends AbstractSet<E> implements java.io.Serializable {
    private final CopyOnWriteArrayList<E> al;
    public boolean add(E e)        { return al.addIfAbsent(e); }        // 先无锁快照查 indexOf，没有才持锁复制数组
    public boolean addAll(Collection<? extends E> c) { return al.addAllAbsent(c) > 0; }
    public Iterator<E> iterator()  { return al.iterator(); }            // 创建时快照，iterator.remove 抛 UOE
    public Spliterator<E> spliterator() { return Spliterators.spliterator(al.getArray(), IMMUTABLE | DISTINCT); }
}
```

| 语义 | 说明 |
| --- | --- |
| **插入序** | 元素在数组里的顺序 = 首次加入顺序 |
| `add` O(n) | 先线性 `indexOf` 判重，再复制整个数组（持锁）；Javadoc 明说只适合小集合 |
| `equals` 是 O(n²) | 源码注释：「Uses O(n^2) algorithm that is only appropriate for small sets」 |
| 迭代 = 快照 | 创建迭代器那一刻的数组，之后的修改**完全不可见**，不抛 CME |
| 允许 null | 委托给 `CopyOnWriteArrayList`，其允许 null |
| 写代价 | 每次写复制数组，瞬时内存 ×2 |

### 7.5 `Collections.synchronizedSet(HashSet)`

`synchronizedSet` 返回 `Collections.SynchronizedSet`，**每个方法 `synchronized (mutex)`**，但 Javadoc 要求：迭代必须手动在 `synchronized (s)` 块内进行（"Must be in the synchronized block"），否则「non-deterministic behavior」。同类还有 `synchronizedSortedSet`、`synchronizedNavigableSet`（JDK 8）。它是粗粒度互斥，读读也互斥，吞吐远低于 CHM；线程安全的完整对比见 [集合的线程安全](thread-safe-collections-selection.md)。

### 7.6 迭代语义对比（可运行，JDK 21.0.6）与选型

```java
Set<String> cow = new CopyOnWriteArraySet<>();  cow.add("a");
Set<String> chm = ConcurrentHashMap.newKeySet(); chm.add("a");
Iterator<String> ci = cow.iterator(), hi = chm.iterator();
cow.add("b"); chm.add("b");                       // 迭代器创建后再加元素
// 遍历结果：COW 看到 [a]（快照：看不到 b）；newKeySet 看到 [a, b]（弱一致：看到了 b，不抛 CME）
ci.remove();                                      // UnsupportedOperationException
```

| 维度 | `ConcurrentHashMap.newKeySet()` | `ConcurrentSkipListSet` | `CopyOnWriteArraySet` | `synchronizedSet(HashSet)` |
| --- | --- | --- | --- | --- |
| 有序性 | 无 | 升序（`NavigableSet`） | 插入序 | 无 |
| 复杂度 | O(1) 均摊 | O(log n) | 读 O(n)，写 O(n) + 复制 | O(1)，全局互斥 |
| null | 否 | 否 | 是 | 是（随 HashSet） |
| 迭代语义 | 弱一致，不抛 CME | 弱一致，不抛 CME | **快照**，不抛 CME | fail-fast，必须持锁迭代 |
| `size()` | 估计值 | 估计值 | 精确 | 精确（持锁） |
| 适用 | 读多写多、大集合 | 需要范围/最值查询 | 读极多写极少、小集合（监听器） | 几乎不用；兼容旧 API |

**选型一句话**：默认 `newKeySet()`；要有序就 `ConcurrentSkipListSet`；只有「几乎不写、迭代期间绝对不能看到半成品」且集合很小时才考虑 `CopyOnWriteArraySet`。

---

## 8. BitSet：不是 Set 的位图

### 8.1 结构：`long[]` + `wordsInUse`

**结论**：`BitSet`（`@since 1.0`）是「可变长的位向量」，用 `long[] words` 存位，**不实现 `Set<Integer>`、不是 `Collection`、无泛型、非线程安全**。位 i 存在 `words[i >> 6]` 的第 `i & 63` 位。

```java
// JDK 21 BitSet（已核对）
public class BitSet implements Cloneable, java.io.Serializable {
    private static final int ADDRESS_BITS_PER_WORD = 6;      // 1 word = 64 bit
    private static final int BITS_PER_WORD = 1 << ADDRESS_BITS_PER_WORD;
    private static final int BIT_INDEX_MASK = BITS_PER_WORD - 1;
    private long[] words;                                     // 位图本体
    private transient int wordsInUse = 0;                     // 逻辑长度：最高非零 word + 1
    private transient boolean sizeIsSticky = false;           // 用户指定过 nbits 时尽量不缩容
    private static int wordIndex(int bitIndex) { return bitIndex >> ADDRESS_BITS_PER_WORD; }
    public void set(int bitIndex) {                           // @since 1.0
        if (bitIndex < 0) throw new IndexOutOfBoundsException("bitIndex < 0: " + bitIndex);
        int wordIndex = wordIndex(bitIndex);
        expandTo(wordIndex);                                  // 必要时扩容 words 数组
        words[wordIndex] |= (1L << bitIndex);                 // 移位量自动取低 6 位
        checkInvariants();
    }
    public int nextSetBit(int fromIndex) {                    // @since 1.4
        if (fromIndex < 0) throw new IndexOutOfBoundsException(...);
        int u = wordIndex(fromIndex);
        if (u >= wordsInUse) return -1;                       // 越界 → -1
        long word = words[u] & (WORD_MASK << fromIndex);
        while (true) {
            if (word != 0) return (u * BITS_PER_WORD) + Long.numberOfTrailingZeros(word);
            if (++u == wordsInUse) return -1;
            word = words[u];
        }
    }
}
```

`new BitSet()` 默认分配 1 个 word（`size()` = 64），`expandTo` 按 2 倍扩容；`clear`/`set(idx, false)` 后通过 `recalculateWordsInUse` 收缩 `wordsInUse`（`words.length` 不缩，`size()` 不变）。

### 8.2 API 速查（可运行，JDK 21.0.6）

| 方法 | Since | 含义 | 实测（`bs.set(3); bs.set(7); bs.set(100)`） |
| --- | --- | --- | --- |
| `set(int)` / `set(int, boolean)` / `set(from, to[, value])` | 1.0 / 1.4 / 1.4 | 置位 | `set(5, 8)` 置 `[5, 8)` |
| `clear(int)` / `clear(from, to)` / `clear()` | 1.0 / 1.4 / 1.4 | 清位 | — |
| `flip(int)` / `flip(from, to)` | 1.4 | 取反 | — |
| `get(int)` / `get(from, to)` | 1.0 / 1.4 | 读位 / 返回子 `BitSet` | `get(1000)` 越界返回 `false`，不扩容 |
| `nextSetBit(int)` / `nextClearBit(int)` / `previousSetBit(int)` | 1.4 / 1.4 / 1.7 | 扫描 | `nextSetBit(101)` = **-1** |
| `cardinality()` | 1.4 | 1 的个数 = 「元素数」 | 3 |
| `length()` | 1.2 | 最高置位 + 1 = 「逻辑长度」 | 101 |
| `size()` | 1.0 | `words.length * 64` = 「容量」 | 128 |
| `isEmpty()` | 1.4 | `wordsInUse == 0` | — |
| `and` / `or` / `xor` / `andNot` / `intersects` | 1.0 / 1.0 / 1.0 / 1.2 / 1.4 | 位运算（前四个原地修改） | `a=[1,2,3] b=[2,3,4]`：and `[2,3]`，or `[1..4]`，xor `[1,4]`，andNot `[1]`，intersects `true` |
| `toLongArray()` / `valueOf(long[]\|LongBuffer\|byte[]\|ByteBuffer)` | 1.2 / 1.7 | 与 `long[]`/`byte[]` 互转 | `valueOf({0b1010})` → `[1, 3]` |
| `stream()` | 1.8 | `IntStream` of set bits | `[1, 2, 3]` |

**三个「长度」要分清**：`size()` 是容量（不随 `clear` 缩小）、`length()` 是最高位 + 1、`cardinality()` 才是集合语义下的元素个数。遍历的惯用写法：`for (int i = bs.nextSetBit(0); i >= 0; i = bs.nextSetBit(i + 1))`，`-1` 是终止条件——忘记 `i + 1` 会死循环。

### 8.3 稀疏 vs 稠密：`BitSet` 与 `HashSet<Integer>` 的数量级对比

| 场景 | `HashSet<Integer>`（估算） | `BitSet`（精确） | 结论 |
| --- | --- | --- | --- |
| 100 万个稠密 ID（0 ~ 1M） | Node 32 B × 1M + `Integer` 16 B × 1M + 表 8 MB ≈ **56 MB** | 1M bit = 125 KB（+ 对象头） | BitSet 省 **约 450 倍** |
| 100 万个 ID 分布在 0 ~ 10 亿（稀疏） | 同上 ≈ 56 MB（与取值范围无关） | 10^9 bit = **125 MB** | HashSet 更省，BitSet 反而浪费 |
| 1000 万个稠密 ID | ≈ 560 MB | 1.25 MB | BitSet |
| 权限位/状态标志（≤ 64 个） | 不适用 | 一个 long | `EnumSet` 或 `BitSet` |

**边界**：BitSet 的内存由**最大下标**决定而不是元素个数——`bs.set(2_000_000_000)` 一个调用就会试图分配 250 MB。稀疏数据请用 `HashSet`、`LongOpenHashSet` 之类的专门库，或分片。

### 8.4 手写布隆过滤器（可运行，JDK 21.0.6）

**结论**：布隆过滤器 = 「一个 BitSet + k 个哈希函数」：加入时置 k 位，查询时 k 位全为 1 才返回「可能存在」，任一为 0 则「一定不存在」。它只能告诉你「一定不存在」或「可能存在」（有假阳性、无假阴性），不能删除。Redis 侧的布隆过滤器与缓存穿透场景见 [Redis 总结 §6.1](../../../redis/summary.md)，本文给公式与单机实现。

参数公式：位数 `m = -n·ln(p) / (ln 2)²`，哈希个数 `k = (m/n)·ln 2`；n = 100 000、p = 1% → m ≈ 958 506 bit ≈ 117 KB，k = 7；理论假阳性率上界 `(1 - e^(-kn/m))^k`。多个哈希函数用 Kirsch-Mitzenmacher 技巧：`g_i = h1 + i·h2`（h2 取奇数），只需一次真正的哈希。

```java
import java.util.BitSet;
import java.util.function.IntConsumer;

public class BloomFilterDemo {
    private final BitSet bits;
    private final int m;      // 位数
    private final int k;      // 哈希函数个数

    public BloomFilterDemo(int expectedN, double p) {
        long mm = Math.round(-expectedN * Math.log(p) / (Math.log(2) * Math.log(2)));
        if (mm > Integer.MAX_VALUE - 8) throw new IllegalArgumentException("too large");
        this.m = (int) mm;
        this.k = Math.max(1, (int) Math.round((double) m / expectedN * Math.log(2)));
        this.bits = new BitSet(Math.min(m, 1 << 20));
    }

    /** 两次哈希（h1、h2）线性组合出 k 个位置：g_i = h1 + i·h2。 */
    private void indices(long key, IntConsumer sink) {
        long h1 = splitmix64(key);
        long h2 = (h1 >>> 32) | 1L;                 // 奇数，避免 h2=0 时所有位置重合
        for (int i = 0; i < k; i++)
            sink.accept((int) Long.remainderUnsigned(h1 + i * h2, m));
    }

    public void add(long key)            { indices(key, bits::set); }
    public boolean mightContain(long key) {
        boolean[] ok = {true};
        indices(key, idx -> { if (!bits.get(idx)) ok[0] = false; });
        return ok[0];
    }
    public int bits() { return m; }
    public int hashes() { return k; }

    static long splitmix64(long x) {
        x += 0x9E3779B97F4A7C15L;
        x = (x ^ (x >>> 30)) * 0xBF58476D1CE4E5B9L;
        x = (x ^ (x >>> 27)) * 0x94D049BB133111EBL;
        return x ^ (x >>> 31);
    }

    public static void main(String[] args) {
        int n = 100_000;
        BloomFilterDemo bf = new BloomFilterDemo(n, 0.01);
        System.out.printf("m=%d bits (%.1f KB), k=%d%n", bf.bits(), bf.bits() / 8.0 / 1024, bf.hashes());
        for (long i = 0; i < n; i++) bf.add(i);
        int fn = 0;
        for (long i = 0; i < n; i++) if (!bf.mightContain(i)) fn++;          // 必须为 0
        int fp = 0;
        for (long i = n; i < n + n; i++) if (bf.mightContain(i)) fp++;       // 假阳性
        System.out.printf("false negatives=%d, false positive rate=%.3f%% (target 1%%)%n", fn, 100.0 * fp / n);
        System.out.println("theoretical p = " + Math.pow(1 - Math.exp(-bf.hashes() * (double) n / bf.bits()), bf.hashes()));
    }
}
```

实测输出：`m=958506 bits (117.0 KB), k=7`，`false negatives=0, false positive rate=0.931%`，`theoretical p = 0.0100`。

**边界**：`mightContain` 的 `IntConsumer` 版本没有短路（会算完 k 个位置），生产实现应在第一个 0 处停止；不能删除（一个位可能被多个元素共享）；误判率随实际元素数超过 n 而恶化，容量规划要留余量。

### 8.5 版本变化与边界

| 版本 | 变化（已对照 JDK 8 / 11 / 21 / 23 源码） |
| --- | --- |
| JDK 8 → 11/21 | `stream()` 的 `BitSetIterator` 改为可切分的 `BitSetSpliterator`（并行流能真正拆分）；`toString()` 对超大 `numBits` 做容量溢出保护；`instanceof` 模式匹配 |
| JDK 11 → 21 | 仅 Javadoc 与 `@java.io.Serial` 注解，无行为变化 |
| JDK 21 → 23 | `equals` 改用 `ArraysSupport.mismatch` 比较字数组（仍是逻辑比较），`hashCode` 加 `@Override` |

| 边界 | 说明 |
| --- | --- |
| 不是 `Set<Integer>` | 不能传给需要 `Set`/`Collection` 的 API；没有 `containsAll`/`retainAll` 这类集合语义（对应的是 `intersects`/`and`） |
| 下标非负 | 负数 → `IndexOutOfBoundsException`；`Integer.MAX_VALUE` 是上限 |
| 非线程安全 | 位运算是读-改-写；并发用 `LongAdder`-style 的分片或加锁 |
| 内存由最大下标决定 | 见 8.3 |
| `get(越界)` 返回 false | 不抛异常也不扩容，容易掩盖「下标算错」的 bug |

---

## 9. 去重与集合运算（必考）

### 9.1 List 去重保序的四种方式（可运行，JDK 21.0.6）

```java
List<String> list = List.of("b", "a", "c", "a", "b", "d");
new LinkedHashSet<>(list)                                            // [b, a, c, d]
list.stream().distinct().collect(Collectors.toList())                // [b, a, c, d]
list.stream().collect(Collectors.toCollection(LinkedHashSet::new))   // {b, a, c, d}
Set<String> manual = new LinkedHashSet<>();                          // 手写：与第一种等价，只是显式
for (String s : list) if (!manual.contains(s)) manual.add(s);        // [b, a, c, d]
```

| 方式 | 机制 | 适用 |
| --- | --- | --- |
| `new LinkedHashSet<>(list)` | 一次拷贝，O(n) | 首选；需要 `List` 再 `new ArrayList<>(set)` |
| `stream().distinct()` | `ReferencePipeline#distinct` → `DistinctOps.makeRef`；内部用 **`LinkedHashSet`** 去重（并行分支也是 `LinkedHashSet::new, LinkedHashSet::add, LinkedHashSet::addAll` 的 reduce），保插入序 | 流水线中间去重；有状态操作，并行流会在各分区合并 |
| `toCollection(LinkedHashSet::new)` | 收集器 | 流末端要 `Set` 且保序 |
| 手写 `contains` 循环 | 同第一种 | 需要在去重同时做额外逻辑（计数、过滤） |

`Stream#distinct` 的「保序」来自 `LinkedHashSet` 的插入序 + 流的 `ORDERED` 特性；并行流下仍按 encounter order 合并，所以结果顺序稳定。不保序：`new HashSet<>(list)`、`Collectors.toSet()`（实现是 `HashSet`）。

### 9.2 按对象属性去重（可运行，JDK 21.0.6）

```java
record Person(int id, String name) {}
List<Person> people = List.of(new Person(1, "A"), new Person(2, "B"), new Person(1, "A2"), new Person(3, "C"), new Person(4, "A"));

// A) TreeSet + 只比较 id 的 Comparator：按 compareTo==0 去重（4.2），输出按 id 排序，保留先加入者
TreeSet<Person> byId = new TreeSet<>(Comparator.comparingInt(Person::id));
byId.addAll(people);                                   // [1/A, 2/B, 3/C, 4/A]

// B) toMap：id 为键，(a, b) -> a 保留先出现者，LinkedHashMap 保插入序，取 values
List<Person> keepFirst = new ArrayList<>(people.stream().collect(Collectors.toMap(
        Person::id, p -> p, (a, b) -> a, LinkedHashMap::new)).values());   // 同上，且保持 people 的顺序

// C) 任意键（可多属性）：filter + Set.add 的「首次出现」语义
Set<String> seen = new HashSet<>();
List<Person> byName = people.stream().filter(p -> seen.add(p.name())).collect(Collectors.toList());  // 去掉 4/A
```

| 方案 | 输出顺序 | 保留谁 | 边界 |
| --- | --- | --- | --- |
| `TreeSet + Comparator.comparing(...)` | 按该属性排序 | 先加入者（后加入 `compareTo==0` 被拒） | 多属性要用 `thenComparing` 但**不能**「只比较部分属性又想保留全部」——`TreeSet` 只留一个 |
| `toMap(key, p -> p, (a, b) -> a, LinkedHashMap::new)` | 插入序 | merge 函数决定 | 最灵活，也最常写错 key 函数导致 `IllegalStateException`（忘了 merge） |
| `filter + seen.add(key)` | 插入序 | 首次出现 | 需要一个外部 `Set`，不并行安全 |

### 9.3 并、交、差、对称差

```java
Set<Integer> a = new HashSet<>(List.of(1, 2, 3, 4)), b = new HashSet<>(List.of(3, 4, 5, 6));
Set<Integer> union = new HashSet<>(a); union.addAll(b);        // [1, 2, 3, 4, 5, 6]
Set<Integer> inter = new HashSet<>(a); inter.retainAll(b);     // [3, 4]
Set<Integer> diff  = new HashSet<>(a); diff.removeAll(b);      // [1, 2]
Set<Integer> sym   = new HashSet<>(a); sym.addAll(b);
Set<Integer> t = new HashSet<>(a); t.retainAll(b); sym.removeAll(t);   // 对称差 = 并 - 交：[1, 2, 5, 6]
Collections.disjoint(a, b);        // false（有交集），@since 1.5
Collections.frequency(list, "a");  // 2，@since 1.5
// 不可变集合没有原地运算：Set.of(1,2,3) 与 Set.of(3,4) 的并集
Stream.concat(Set.of(1, 2, 3).stream(), Set.of(3, 4).stream()).collect(Collectors.toSet());   // [1, 2, 3, 4]
```

**注意「原地修改」**：`addAll/retainAll/removeAll` 都改的是调用方，上面每次都先 `new HashSet<>(a)` 拷贝一份再算；直接 `a.retainAll(b)` 会把 `a` 改成交集，调用方持有的引用随之变化。Guava 的 `Sets.union(a, b)` 返回视图、不改原集合，需要时可用一句话替代。`Collections.disjoint(c1, c2)` 的启发式（源码已核对）：`c1` 是 `Set` 就用 `c1` 做 `contains`、遍历 `c2`；两者都不是 `Set` 才遍历较小的那个——所以参数顺序有讲究，把 `Set` 放第一位。

### 9.4 `removeAll` 的性能悬崖（必考，可运行，JDK 21.0.6）

**结论**：`List.removeAll(bigList)` 是 O(n·m)——`AbstractCollection#removeAll` 对 `this` 的每个元素调一次 `c.contains(...)`，而 `List.contains` 是线性扫描。先把参数转成 `HashSet`，`contains` 变 O(1)，整体降到 O(n)。`AbstractSet#removeAll` 则自带一个小优化：按 size 决定遍历哪边。

```java
// JDK 21 AbstractCollection#removeAll（List 继承它）
public boolean removeAll(Collection<?> c) {
    Objects.requireNonNull(c);
    boolean modified = false;
    Iterator<?> it = iterator();
    while (it.hasNext()) {
        if (c.contains(it.next())) { it.remove(); modified = true; }   // c 是 List 时 → O(m)
    }
    return modified;
}
// JDK 21 AbstractSet#removeAll：谁小遍历谁
public boolean removeAll(Collection<?> c) {
    Objects.requireNonNull(c);
    boolean modified = false;
    if (size() > c.size()) {
        for (Object e : c) modified |= remove(e);            // this 更大 → 对 c 的每个元素调 this.remove（O(1)）
    } else {
        for (Iterator<?> i = iterator(); i.hasNext(); ) {
            if (c.contains(i.next())) { i.remove(); modified = true; }   // 否则遍历 this，调 c.contains
        }
    }
    return modified;
}
```

实测（`victim` 10 万个 `Integer`，`removeList` 5 万个，JDK 21.0.6）：

| 调用 | 耗时 | 为什么 |
| --- | --- | --- |
| `ArrayList.removeAll(ArrayList)` | **1993 ms** | `AbstractCollection#removeAll`：10 万次 `List.contains`，每次 O(m) |
| `ArrayList.removeAll(new HashSet<>(...))` | **4.2 ms** | `contains` O(1) |
| `HashSet(10万).removeAll(ArrayList(5万))` | **2.7 ms** | `AbstractSet#removeAll` 的 size 启发式：this 更大 → 遍历 c 调 `HashSet.remove`，不调 `List.contains` |
| `HashSet(4).removeAll(ArrayList(5万))` | 0.06 ms | this 更小 → 遍历 this（4 次）调 `List.contains` |

**实践**：接口如果接收 `Collection<?>`，参数是 `List` 还是 `Set` 决定 `contains` 的代价；写库时对大参数先 `c.size() > 某阈值 && !(c instanceof Set)` 就包一层 `new HashSet<>(c)`/`new LinkedHashSet<>(c)`（包装本身 O(m)）。注意 `AbstractSet#removeAll` 的启发式**只对 `Set` 调用方生效**，`ArrayList` 没有它。

### 9.5 不可变集合与集合运算的缺口

`Set.of`/`Set.copyOf` 没有并/交/差方法，原地 API 又会抛 `UnsupportedOperationException`，惯用替代是 `Stream.concat(...).collect(toSet())`（并）、`a.stream().filter(b::contains).collect(toSet())`（交）、`a.stream().filter(Predicate.not(b::contains)).collect(toSet())`（差）；Guava `Sets.union/intersection/difference` 返回视图更直接。更多不可变集合的坑见 [不可变集合与工具类坑](immutable-collections-and-pitfalls.md)。

---

## 10. 选型表

| 实现 | 顺序 | add/contains/remove | 内存（估算） | null | 线程安全 | 典型场景 |
| --- | --- | --- | --- | --- | --- | --- |
| `HashSet` | 无（哈希序） | O(1) | 32 B/元素 + 表 | 允许 1 个 | 否 | 通用去重、`HashMap` keySet |
| `LinkedHashSet` | 插入序 | O(1) | 40 B/元素 + 表 | 允许 1 个 | 否 | 去重保序、LRU 骨架（改 accessOrder） |
| `TreeSet` | 升序（`NavigableSet`） | O(log n) | 40 B/元素 | 自然序否；比较器可 | 否 | 范围/最值查询、有序去重 |
| `EnumSet` | 声明序 | O(1)（位运算） | 整个集合 ≈ 32 B（≤64 常量） | 否 | 否 | 枚举标志位、权限集合 |
| `Set.of` / `Set.copyOf` | 无（随机 SALT） | O(1) | 开放寻址，紧凑 | 否 | 不可变即安全 | 常量集、防御性拷贝 |
| `BitSet` | 下标升序 | O(1) | 1 bit/元素（按最大下标） | 不适用 | 否 | 稠密整数 ID、权限位、布隆过滤器 |
| `ConcurrentHashMap.newKeySet()` | 无 | O(1) | 类似 CHM | 否 | 是 | 通用并发去重 |
| `ConcurrentSkipListSet` | 升序 | O(log n) | 跳表节点 | 否 | 是 | 并发 + 有序/范围 |
| `CopyOnWriteArraySet` | 插入序 | 读 O(n)，写 O(n) | 数组 + 复制 | 允许 | 是 | 读极多写极少的小集合（监听器） |
| `synchronizedSet(HashSet)` | 无 | O(1)（互斥） | 同 HashSet + 锁 | 允许 | 是（粗粒度） | 遗留 API 兼容 |

**资深层：什么时候不该用 Set**

- 只需要「判存在」且键是稠密小整数（用户 ID、商品 ID 在 0 ~ N）→ `BitSet` 比 `HashSet<Integer>` 省两个数量级内存；但 ID 稀疏或跨度大时 BitSet 反而更费（8.3）。
- 需要按多个字段去重且字段可变 → 不要用 `HashSet`/`TreeSet` 存可变对象，用 9.2 的 `toMap`/`filter` 得到不可变 key 后再去重。
- 数据量超过单机内存 → 布隆过滤器（允许误判）或 Redis Set（见 [Redis 总结](../../../redis/summary.md) 的「set 做大规模去重」）。
- 读多写极少但集合会增长到很大 → `CopyOnWriteArraySet` 的 O(n) 写与 ×2 内存会拖垮 GC，换 `newKeySet`。

---

## 11. 边界与排查清单

| 现象 | 根因 | 排查 / 修法 |
| --- | --- | --- |
| 「`HashSet` 顺序乱了」 | 本来就无序，由 `hash & (n-1)` 与表长决定（2.4） | 需要顺序用 `LinkedHashSet`/`TreeSet`；检查是否有测试/契约依赖了 `HashSet` 顺序 |
| `add` 后 `contains` 为 false / 出现「假重复」 | `equals`/`hashCode` 不一致，或加入后修改了参与 hash 的字段 | 见 [哈希契约与键设计](hash-contract-and-special-maps.md)；`hashCode` 只依赖不可变字段 |
| `TreeSet` 抛 `ClassCastException` | 元素不可比较或互相不可比较（4.5） | 统一类型；或提供 `Comparator` |
| `TreeSet` 吞掉了一个元素 | `compareTo` 返回 0 但 `equals` 为 false（4.2） | 比较器与 `equals` 一致；或改用 `HashSet` |
| `TreeSet.add(null)` NPE | 自然序下 `compareTo` 空指针 | `Comparator.nullsFirst(...)` 或先过滤 null |
| `EnumSet.copyOf(list)` 抛 `IllegalArgumentException("Collection is empty")` | 空集合无法推断元素类型（5.2） | `EnumSet.noneOf(X.class)` + `addAll` |
| `EnumSet.addAll` 抛 `ClassCastException` | 混入其他枚举类型（`typeCheck`） | 泛型边界 `<E extends Enum<E>>` 只约束单类型，运行时才检查 |
| `BitSet` 遍历死循环 / 数组越界 | `nextSetBit(i)` 忘了 `+1`；或把越界返回的 -1 当下标用 | `for (i = bs.nextSetBit(0); i >= 0; i = bs.nextSetBit(i + 1))` |
| `BitSet` 内存暴涨 | `set(巨大下标)` 按最大下标分配（8.3） | 稀疏数据换 `HashSet`；对下标做范围校验 |
| `removeAll`/`retainAll` 慢几个数量级 | 参数是 `List`，`AbstractCollection#removeAll` 逐元素 `List.contains`（9.4） | 先 `new HashSet<>(c)`；或调用方用 `Set` |
| `Set.of`/`copyOf` 抛 `IllegalArgumentException` | 重复元素 | 先去重再 `copyOf`（`copyOf` 自身容忍重复，`of` 不容忍） |
| 并发下 `HashSet` 丢数据 / 死循环（JDK 7） | 非线程安全（2.6） | 第 7 节选并发 Set |
| `synchronizedSet` 迭代偶发 CME | 迭代未持锁（7.5） | `synchronized (set) { iterate }`；或换 CHM |

---

## 12. 高频追问集

**Q1：HashSet 底层是什么？为什么用 HashMap？**
期望答案：`HashMap<E,Object> map` + `static final Object PRESENT`，元素是 key、value 是共享哑元；`add` = `map.put(e, PRESENT)==null`。复用 HashMap 是为了不重复实现哈希/扩容/树化，一个共享 PRESENT 让每元素只有 Node 的开销。JDK 21 中 `map` 是包私有字段（JDK 8/11 为 private），便于 `LinkedHashSet` 复用。

**Q2：HashSet 怎么保证不重复？**
期望答案：靠 `HashMap.put` 的 key 语义——先 `(n-1) & hash` 定位桶，再比较 `hash` 与 `equals`（或 `==`），相同则覆盖并返回旧值；`put` 返回 `null` 才算新增。前提是 `hashCode`/`equals` 契约正确，否则会出现假重复（链接哈希契约专题）。

**Q3：HashSet 有序吗？迭代顺序由什么决定？**
期望答案：无序。顺序 = 桶下标 `(n-1) & hash` + 链表位置，与插入顺序无关、随容量变化；小整数「看起来有序」是 `Integer.hashCode == value` 且元素 < 表长的巧合。需要顺序用 `LinkedHashSet`（插入序）或 `TreeSet`（排序）。

**Q4：LinkedHashSet 和 HashSet 的区别？代价是什么？**
期望答案：`LinkedHashSet extends HashSet`，构造器通过包私有 `HashSet(int,float,boolean)` 把 map 换成 `LinkedHashMap`（`accessOrder=false`），所有方法沿用；多一个贯穿所有 entry 的双向链表，每元素多 `before/after` 两个引用（估算 +8 B）、插入多一次链表维护，换来插入序与「迭代 ∝ size 而非容量」。JDK 21 实现 `SequencedSet`：`addFirst/addLast` 走 `LinkedHashMap#putFirst/putLast`，`reversed()` 是交换首尾的视图。

**Q5：TreeSet 的去重依据是什么？**
期望答案：`compareTo`/`compare` 返回 0 即视为相同，不是 `equals`（Javadoc 原文）。`BigDecimal("1.0")` 与 `"1.00"` 在 TreeSet 里只留一个，在 HashSet 里是两个。顺序与 equals 不一致时 TreeSet 仍「良定义」但不遵守 Set 契约——这也是「按属性去重用 TreeSet + Comparator」的原理。

**Q6：TreeSet 是 SequencedSet 吗？addFirst 会怎样？**
期望答案：是——JDK 21 的 `SortedSet extends Set, SequencedSet`，`TreeSet implements NavigableSet` 因此间接实现；`getFirst/getLast/reversed` 来自 `SequencedCollection` 默认实现（迭代器取首/取反向首）；但 `addFirst/addLast` 抛 `UnsupportedOperationException`，因为顺序由比较决定。只有 `HashSet` 不实现 `SequencedSet`。

**Q7：EnumSet 为什么快？底层怎么存？**
期望答案：位向量。`ordinal()` 就是 bit 下标：≤64 个常量时整个集合是一个 `long elements`（`RegularEnumSet`），`add` 是 `elements |= 1L << ordinal`，`contains` 是 `(elements & 1L << ordinal) != 0`，`size` 是 `Long.bitCount`；同类型批量运算是单条 `&`/`|`/`& ~`；迭代按 ordinal 扫最低位 1（`unseen & -unseen` + `numberOfTrailingZeros`）。没有哈希、没有节点分配、没有 `equals` 调用。超过 64 个常量用 `JumboEnumSet`（`long[]`）。

**Q8：EnumSet.copyOf 传入空 List 为什么抛异常？**
期望答案：`copyOf(Collection)` 对非 `EnumSet` 的参数要从第一个元素推断元素类型（`EnumSet.of(first)` 用 `first.getDeclaringClass()`），空集合无法推断，于是抛 `IllegalArgumentException("Collection is empty")`（Javadoc 明确要求 at least one element）。修法：`EnumSet.noneOf(X.class)` 再 `addAll`。

**Q9：Set.of 和 Set.copyOf 的区别？顺序是怎样的？**
期望答案：`Set.of`（JDK 9）直接给定元素，重复抛 `IllegalArgumentException`；`Set.copyOf`（JDK 10）从任意 `Collection` 拷贝，先经 `HashSet` **静默去重（保留首个）**、重复不抛，入参已是不可变 Set 时返回同一实例。两者都不保序：1~2 个元素是 `Set12`，更多是 `SetN`（开放寻址），迭代起点与方向由 JVM 启动时的随机 `SALT32L` 决定，每次运行可能不同；都拒绝 null、不可修改。细节见不可变集合专题。

**Q10：怎么让 List 去重且保序？distinct 是怎么实现的？**
期望答案：`new LinkedHashSet<>(list)`（再包 `ArrayList`）；`stream().distinct()` 内部就是 `LinkedHashSet`（`DistinctOps` 用它做有状态去重与并行 reduce），保插入序；`toCollection(LinkedHashSet::new)`。不保序才用 `HashSet`/`toSet()`。

**Q11：按对象属性去重怎么做？**
期望答案：`TreeSet + Comparator.comparing(Person::getId)`（利用 `compareTo==0` 去重，输出按 id 排序、留先加入者）；或 `Collectors.toMap(Person::id, p -> p, (a, b) -> a, LinkedHashMap::new).values()`（保插入序、merge 决定留谁）；或 `filter(p -> seen.add(key))`。注意 TreeSet 只留一个元素，不能「按部分属性比较又保留全部」。

**Q12：CopyOnWriteArraySet 的底层是什么？JDK 11 改了吗？**
期望答案：四个本机版本（8/11/21/23）源码一致——包装 `CopyOnWriteArrayList`，`add` 走 `addIfAbsent`（先无锁快照查重，再持锁复制数组），迭代器是创建时快照、不抛 CME、不支持 remove；`equals` 是 O(n²)，只适合小集合。「JDK 11 改为 ConcurrentHashMap + Boolean.TRUE」的说法不成立，那是 `newKeySet()` 的 `KeySetView`；JDK 11 真正变的是 `CopyOnWriteArrayList` 的锁（ReentrantLock → synchronized）。

**Q13：removeAll 为什么要先转 Set？AbstractSet#removeAll 做了什么优化？**
期望答案：`List.removeAll(list)` 继承 `AbstractCollection#removeAll`，对每个元素调 `c.contains`，List 的 `contains` 是 O(m)，总 O(n·m)（实测 10 万 × 5 万 ≈ 2 秒，转 HashSet 后 4 ms）。`AbstractSet#removeAll` 按 size 启发式：`size() > c.size()` 时遍历 c 调 `this.remove`（O(1)），否则遍历 this 调 `c.contains`——所以 `HashSet.removeAll(ArrayList)` 反而快，但这个优化只对 Set 调用方生效。

**Q14：BitSet 是什么？和 HashSet<Integer> 比有什么优势？**
期望答案：`long[] words` 位向量，位 i 在 `words[i >> 6]` 的第 `i & 63` 位，`set/get/clear/flip/nextSetBit/cardinality`，`and/or/xor/andNot/intersects` 做集合运算，`stream()`（JDK 8）出 `IntStream`。优势：稠密小整数下每个元素 1 bit（100 万个 ≈ 125 KB vs HashSet 估算 ≈ 56 MB），位运算是 CPU 指令。劣势：不实现 `Set<Integer>`、内存由最大下标决定（稀疏数据反而更费）、非线程安全。区分 `size()`（容量）、`length()`（最高位 + 1）、`cardinality()`（元素数）。

---

## 13. 参考资料

- Oracle JDK 21 API · HashSet：<https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/HashSet.html>
- Oracle JDK 21 API · LinkedHashSet：<https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/LinkedHashSet.html>
- Oracle JDK 21 API · TreeSet：<https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/TreeSet.html>
- Oracle JDK 21 API · NavigableSet：<https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/NavigableSet.html>
- Oracle JDK 21 API · SequencedSet：<https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/SequencedSet.html>
- Oracle JDK 21 API · EnumSet：<https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/EnumSet.html>
- Oracle JDK 21 API · BitSet：<https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/BitSet.html>
- Oracle JDK 21 API · Set（of/copyOf）：<https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/Set.html>
- Oracle JDK 21 API · ConcurrentHashMap：<https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/ConcurrentHashMap.html>
- Oracle JDK 21 API · CopyOnWriteArraySet：<https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/CopyOnWriteArraySet.html>
- Oracle JDK 21 API · ConcurrentSkipListSet：<https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/ConcurrentSkipListSet.html>
- JEP 431：Sequenced Collections（JDK 21）：<https://openjdk.org/jeps/431>
- OpenJDK jdk21u 源码（`java.base/java/util/`）：<https://github.com/openjdk/jdk21u/tree/master/src/java.base/share/classes/java/util>
- 本文源码锚点（均对照本机 JDK 21.0.6 `src.zip`；JDK 8/11/23 对照处已注明）：`HashSet#add` / `#contains` / `#remove` / `#iterator` / `#spliterator` / `#toArray` / 构造器 `HashSet(Collection)`（JDK 8 vs 21）/ `HashSet(int,float,boolean)` / `HashSet#newHashSet`（@since 19）/ `#readObject`；`HashMap#calculateHashMapCapacity` / `#newHashMap`（@since 19）/ `HashMap.Node`；`LinkedHashSet` 构造器 / `#addFirst` / `#addLast` / `#getFirst` / `#getLast` / `#removeFirst` / `#removeLast` / `#reversed`（`ReverseLinkedHashSetView`）/ `#spliterator`；`LinkedHashMap.Entry`（`before, after`）/ `LinkedHashMap(int,float)`（`accessOrder=false`）/ `#putFirst` / `#putLast` / `#sequencedKeySet`；`TreeSet#add` / `#contains` / `#remove` / `#iterator` / `#descendingSet` / `#addAll`（线性建树分支）/ `#subSet` / `#headSet` / `#tailSet` / `#addFirst`（UOE）/ `#spliterator`；`TreeMap#addAllForTreeSet` / `#buildFromSorted` / `#keySpliteratorFor` / `TreeMap.Entry`；`EnumSet#noneOf` / `#allOf` / `#copyOf(Collection)` / `#range` / `#typeCheck` / `#writeReplace` / `EnumSet.SerializationProxy#readResolve` / `#readObject`；`RegularEnumSet#add` / `#remove` / `#contains` / `#size` / `#containsAll` / `#addAll` / `#removeAll` / `#retainAll` / `#equals` / `#iterator`（`EnumSetIterator`）/ `#addAll()` / `#complement` / `#addRange`；`JumboEnumSet#add` / `#contains` / `#iterator`；`SequencedSet` / `SequencedCollection`（默认方法）/ `SortedSet`（extends SequencedSet）/ `NavigableSet`；`ImmutableCollections.SetN`（`#probe`、`SetNIterator`）/ `Set12` / `SALT32L` / `REVERSE` / `EXPAND_FACTOR`；`Set#of`（@since 9）/ `Set#copyOf`（@since 10）；`ConcurrentHashMap#newKeySet` / `KeySetView#add` / `KeySetView#addAll`；`Collections#newSetFromMap`（@since 1.6）/ `#synchronizedSet` / `#synchronizedNavigableSet`（@since 1.8）/ `#disjoint` / `#frequency`（@since 1.5）；`ConcurrentSkipListSet#add` / `#remove`；`ConcurrentSkipListMap#doPut`（null 检查）；`CopyOnWriteArraySet#add` / `#addAll` / `#iterator` / `#spliterator` / `#equals`（JDK 8/11/21/23 对照）；`CopyOnWriteArrayList#addIfAbsent` / `#addAllAbsent`；`BitSet` 常量 `ADDRESS_BITS_PER_WORD` / `BITS_PER_WORD`、字段 `words` / `wordsInUse`、`#wordIndex` / `#set` / `#nextSetBit` / `#length` / `#size` / `#isEmpty` / `#intersects` / `#cardinality` / `#stream`（@since 1.8）；`AbstractSet#removeAll`（size 启发式）/ `AbstractCollection#removeAll` / `#retainAll`；`ReferencePipeline#distinct` / `DistinctOps.makeRef`
- 兄弟专题：[集合框架全景](collection-framework-overview.md)（Sequenced Collections 总览）、[HashMap 源码深度](hashmap-source-deep-dive.md)（put/resize/树化）、[哈希契约与键设计](hash-contract-and-special-maps.md)（equals/hashCode 假重复）、[LinkedHashMap 与 LRU](linkedhashmap-and-lru.md)（accessOrder）、[TreeMap 红黑树与排序体系](treemap-and-comparison.md)（compareTo 契约）、[Map 家族](map-family-and-navigation.md)（EnumMap）、[不可变集合与工具类坑](immutable-collections-and-pitfalls.md)（Set.of 实现）、[集合的线程安全](thread-safe-collections-selection.md)、[迭代器与 fail-fast](iterator-fail-fast-and-spliterator.md)、[并发容器与阻塞队列](../concurrency/concurrent-collections.md)（CHM/COW 源码）、[Redis 常见面试题总结](../../../redis/summary.md)（布隆过滤器与 bitmap 场景）

---

## 附：一页速记

**三种「顺序」与接口层次**
1. 插入序 = `LinkedHashSet`；排序 = `TreeSet`/`ConcurrentSkipListSet`；哈希序 = `HashSet`/`newKeySet`/`Set.of`。
2. JDK 21：`SequencedSet` ← `SortedSet` ← `NavigableSet`；`TreeSet`/`ConcurrentSkipListSet` 是 `SequencedSet`（`addFirst` 抛 UOE），`HashSet` 不是；`EnumSet` 因 sealed 在编译期就不是。

**HashSet / LinkedHashSet / TreeSet**
3. HashSet = `HashMap` key + 共享 `PRESENT`；`add` → `put(e, PRESENT)==null`；`remove` → `remove(o)==PRESENT`；迭代 = `keySet().iterator()`，顺序 = 桶顺序，随容量变。
4. `HashSet(Collection)` 预分配：JDK 8/11 `max(size/.75f+1, 16)`；JDK 19+ `HashMap.newHashMap(max(size,12))`（`ceil(size/0.75)`）；`newHashSet(int)` @since 19。
5. LinkedHashSet 只换了 map（`LinkedHashMap`，`accessOrder=false`），多 `before/after`；迭代 ∝ size。`addFirst/addLast` 走 `putFirst/putLast`（已存在则移动），`reversed()` 是视图。
6. TreeSet = `NavigableMap` key + `PRESENT`，O(log n)；去重依据 `compareTo==0`（BigDecimal 1.0/1.00 只留一个）；自然序 `add(null)` NPE；`TreeSet(SortedSet)` 保留 comparator 且可 O(n) 建树，`TreeSet(Collection)` 用自然序。

**EnumSet / Set.of / BitSet**
7. EnumSet 位向量：≤64 常量一个 `long`（Regular），否则 `long[]`（Jumbo）；`add` = `|= 1L << ordinal`，`size` = `bitCount`，批量运算单指令；迭代按 ordinal、快照不抛 CME；`add(null)` NPE，`copyOf(空集合)` IAE；序列化走 `SerializationProxy`。
8. `Set.of`(9)/`Set.copyOf`(10)：`Set12`/`SetN` 开放寻址，顺序由随机 `SALT32L` 决定；拒 null、`of` 拒重复。
9. BitSet：`long[]`，位 i 在 `words[i>>6]` 的 `i&63`；`size()` 容量、`length()` 最高位 + 1、`cardinality()` 元素数；`nextSetBit` 越界 -1；不是 `Set<Integer>`；稠密 ID 省 400+ 倍内存，稀疏反而更费；布隆 = BitSet + k 个哈希，`m=-n·ln p/(ln2)²`，`k=m/n·ln2`。

**并发 Set**
10. `newKeySet()`(8) = CHM 的 `KeySetView`，值 `Boolean.TRUE`，无序、禁 null、弱一致迭代；`newSetFromMap`(6) 是通用桥接；`ConcurrentSkipListSet` 有序 O(log n)、禁 null。
11. `CopyOnWriteArraySet` 在 JDK 8/11/21/23 **都是**包装 `CopyOnWriteArrayList`（`addIfAbsent`），插入序、快照迭代、O(n) 写、O(n²) equals——「JDK 11 改为 CHM」是误传；JDK 11 变的是 COWList 的锁。
12. `synchronizedSet` 迭代必须手动持锁；默认并发去重用 `newKeySet()`。

**去重与集合运算**
13. 保序去重：`new LinkedHashSet<>(list)`；`distinct()` 内部就是 `LinkedHashSet`；按属性：`TreeSet + comparing(id)` 或 `toMap(id, p->p, (a,b)->a, LinkedHashMap::new)`。
14. `List.removeAll(list)` O(n·m)：先 `new HashSet<>(c)`（实测 2 s → 4 ms）；`AbstractSet#removeAll` 按 size 决定遍历哪边，只对 Set 调用方生效。

**一句话**
> Set 的「去重」是谁在判「相同」：`HashSet` 看 `equals/hashCode`，`TreeSet` 看 `compareTo`，`EnumSet` 看 `ordinal`——搞错判据，要么假重复，要么被吞元素。

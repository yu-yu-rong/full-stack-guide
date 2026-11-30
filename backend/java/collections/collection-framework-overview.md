# Java 集合框架全景：接口层次、实现地图、复杂度与选型

> 一句话概括：Java 集合框架是「`Collection` 与 `Map` 两大根系 + 一组骨架类 + 若干实现」搭起来的体系——
> 接口回答"是什么"（有序？去重？键值？），实现回答"怎么存"（数组？链表？哈希？红黑树？堆？），
> 选型就是在这两个维度之间按「访问模式、有序性、并发、内存」做权衡；本文把整张地图铺开，讲清每个接口的位置、每个实现的代价，以及 JDK 21 Sequenced Collections 到底改变了什么。

预计阅读时间：大约 145 分钟

所属主题：[Java 集合常见面试题总结](summary.md)

**版本基线**：以 **JDK 21（LTS）** 源码为主基线（本机 Corretto 21.0.6 `src.zip`，路径 `java.base/java/util/…`）；**JDK 8 是集合实现的分水岭**（HashMap 树化、Stream / Spliterator、接口 default method），JDK 7 / 8 的行为差异单独注明；JDK 9+ 特性注明引入版本；**JDK 25 为当前最新 LTS**（2025-09 发布）。源码锚点用 `类名#方法名` 标注，常量与增长公式均在 JDK 21 源码中核对，示例代码在 JDK 21.0.6 上编译运行通过并注明输出。文中"估算"与"实测"严格区分：实测均注明环境与方法。

---

## 0. 阅读路线

| 读者 | 建议阅读 | 关注点 |
| --- | --- | --- |
| 初级（1 年内） | 1、2、3、4.1、5.1、9.1 | 接口层次怎么记、哪个实现干什么、复杂度与容量速查、转换速查 |
| 中级（1~3 年） | 1.3~1.5、5.2~5.4、8.1~8.5、9.2、10.2 | Map 为何不继承 Collection、预分配的真实含义、Sequenced Collections 源码、视图 vs 拷贝、RandomAccess 分派 |
| 高级（3 年+） | 6.4~6.5、7、8.6、10.3、12 | 装箱内存账、版本归属、reversed() 的实现差异与失效场景、包装器局限、框架不解决的事 |
| 选型/架构 | 6.1~6.3、6.4、12.1~12.2、13 | 决策树、什么时候不该用某个实现、什么时候换成数组 / BitSet / 原始类型库 |

目录：

1. 两大根系与接口层次
2. 实现地图总表
3. 接口 API 分组速查
4. 复杂度总表
5. 容量与扩容总表
6. 选型决策：从需求到实现
7. 版本演进时间线
8. JDK 21 Sequenced Collections 详解
9. 集合转换速查
10. Collections 工具类全景与 RandomAccess 分派
11. 集合框架里的设计模式
12. 边界与代价：集合框架不解决的事
13. 高频追问集
14. 参考资料

---

## 1. 两大根系与接口层次

### 1.1 Collection 根系：以 JDK 21 源码声明为准

**结论**：`java.util` 的集合类型分为**两棵互不继承的树**——`Collection` 根系（元素容器：List / Set / Queue / Deque）和 `Map` 根系（键值映射）。`Collection` 本身又只是 `Iterable` 的子接口，这是"增强 for"能遍历任何集合的唯一原因。JDK 21 在 `Collection` 与 `List` / `Deque` 之间**插入了一层** `SequencedCollection`，但没有改动 `Set` 与 `Queue` 的直接父接口。

下图每条边都对应 JDK 21 源码里的一条 `extends` 声明（括号内为 `@since`）：

```mermaid
classDiagram
    direction TB
    class Iterable~T~ { <<interface>> }
    class Collection~E~ { <<interface>> }
    class SequencedCollection~E~ { <<interface>> }
    class List~E~ { <<interface>> }
    class Set~E~ { <<interface>> }
    class SequencedSet~E~ { <<interface>> }
    class SortedSet~E~ { <<interface>> }
    class NavigableSet~E~ { <<interface>> }
    class Queue~E~ { <<interface>> }
    class Deque~E~ { <<interface>> }
    class BlockingQueue~E~ { <<interface>> }
    class BlockingDeque~E~ { <<interface>> }

    Iterable~T~ <|-- Collection~E~ : 1.2
    Collection~E~ <|-- SequencedCollection~E~ : 21
    Collection~E~ <|-- Set~E~ : 1.2
    Collection~E~ <|-- Queue~E~ : 1.5
    SequencedCollection~E~ <|-- List~E~ : 21 改为直接父接口
    SequencedCollection~E~ <|-- SequencedSet~E~ : 21
    Set~E~ <|-- SequencedSet~E~ : 21
    SequencedCollection~E~ <|-- Deque~E~ : 21
    Queue~E~ <|-- Deque~E~ : 1.6
    SequencedSet~E~ <|-- SortedSet~E~ : 21
    SortedSet~E~ <|-- NavigableSet~E~ : 1.6
    Queue~E~ <|-- BlockingQueue~E~ : 1.5
    BlockingQueue~E~ <|-- BlockingDeque~E~ : 1.6
    Deque~E~ <|-- BlockingDeque~E~ : 1.6
```

三条容易被记错的细节，以源码为准：

| 问题 | 答案（JDK 21 源码） | 依据 |
| --- | --- | --- |
| `Set` 直接继承 `SequencedCollection` 吗？ | **不**。`public interface Set<E> extends Collection<E>`，它保持无序承诺 | `Set.java` 第 115 行 |
| `Deque` 直接实现 `SequencedCollection` 吗？ | **是**。`public interface Deque<E> extends Queue<E>, SequencedCollection<E>`——Deque 早在 1.6 就有 `addFirst/addLast/getFirst/getLast/removeFirst/removeLast`，JDK 21 只是把这组方法"上提"成了公共父接口 | `Deque.java` 第 204 行 |
| `TreeSet` 是 Sequenced 吗？ | **是**。`TreeSet implements NavigableSet`，而 `SortedSet<E> extends Set<E>, SequencedSet<E>`——排序顺序就是一种 encounter order | `SortedSet.java` 第 108 行、`TreeSet.java` 第 96 行 |

**机制**：JEP 431 做的是"retrofit"（改造既有层次），而不是新造类型——它把 `List` 和 `Deque` 的直接父接口改成 `SequencedCollection`，让 `SortedSet` 继承 `SequencedSet`、`SortedMap` 继承 `SequencedMap`，再让 `LinkedHashSet` 额外实现 `SequencedSet`、`LinkedHashMap` 额外实现 `SequencedMap`。`HashSet`、`HashMap`、`PriorityQueue` 被明确排除：它们的迭代顺序（哈希桶位置 / 堆数组）不是对用户有意义的 encounter order。

**边界**：这张图是"类型层"，不是"实现层"。`ArrayList` 不是 `Collection` 的"儿子"而是"孙子"——它继承 `AbstractList`，`AbstractList` 继承 `AbstractCollection`，后者才 `implements Collection`。骨架类的角色见 1.5。

### 1.2 Map 体系：独立的一棵树

```mermaid
classDiagram
    direction TB
    class Map~K,V~ { <<interface>> }
    class SequencedMap~K,V~ { <<interface>> }
    class SortedMap~K,V~ { <<interface>> }
    class NavigableMap~K,V~ { <<interface>> }
    class ConcurrentMap~K,V~ { <<interface>> }
    class ConcurrentNavigableMap~K,V~ { <<interface>> }
    class AbstractMap~K,V~ { <<abstract>> }
    class Dictionary~K,V~ { <<abstract>> }

    Map~K,V~ <|-- SequencedMap~K,V~ : 21
    SequencedMap~K,V~ <|-- SortedMap~K,V~ : 21
    SortedMap~K,V~ <|-- NavigableMap~K,V~ : 1.6
    Map~K,V~ <|-- ConcurrentMap~K,V~ : 1.5
    ConcurrentMap~K,V~ <|-- ConcurrentNavigableMap~K,V~ : 1.6
    NavigableMap~K,V~ <|-- ConcurrentNavigableMap~K,V~ : 1.6
    Map~K,V~ <|.. AbstractMap~K,V~ : 1.2
    Dictionary~K,V~ <|-- Hashtable~K,V~ : 1.0
    Hashtable~K,V~ <|-- Properties
    AbstractMap~K,V~ <|-- HashMap~K,V~
    HashMap~K,V~ <|-- LinkedHashMap~K,V~
    AbstractMap~K,V~ <|-- TreeMap~K,V~
    AbstractMap~K,V~ <|-- EnumMap~K,V~
    AbstractMap~K,V~ <|-- IdentityHashMap~K,V~
    AbstractMap~K,V~ <|-- WeakHashMap~K,V~
    AbstractMap~K,V~ <|-- ConcurrentHashMap~K,V~
    AbstractMap~K,V~ <|-- ConcurrentSkipListMap~K,V~
    SequencedMap~K,V~ <|.. LinkedHashMap~K,V~ : 21
    NavigableMap~K,V~ <|.. TreeMap~K,V~
    ConcurrentMap~K,V~ <|.. ConcurrentHashMap~K,V~
    ConcurrentNavigableMap~K,V~ <|.. ConcurrentSkipListMap~K,V~
```

注意 `Hashtable` 的特殊性：它是 1.0 的遗留类，**继承 `Dictionary` 而不是 `AbstractMap`**，只是在 1.2 时被"追加"实现了 `Map` 接口（源码：`public class Hashtable<K,V> extends Dictionary<K,V> implements Map<K,V>, Cloneable, java.io.Serializable`）。`Properties` 又继承 `Hashtable<Object,Object>`，这就是为什么 `Properties.getProperty(String)` 只接受字符串键，而 `put` 却能塞进任意对象——遗留层次留下的坑。

### 1.3 必答：为什么 Map 不继承 Collection

**结论**：`Map` 不是"元素的集合"，而是"映射的集合"；把它硬塞进 `Collection` 体系，要么破坏 `Collection` 的方法语义，要么强迫用户回答一个不成立的问题（"Map 的 `add(E)` 是加 key 还是加 value？"）。

**机制**：三个层面的证据。

1. **元素模型不同**。`Collection<E>` 的每个方法都围绕"单个元素 `E`"定义：`add(E)`、`contains(Object)`、`remove(Object)`、`iterator()` 返回 `Iterator<E>`。`Map<K,V>` 的操作单位是"键值对"，而键和值又各自是独立的一组：`keySet()`、`values()`、`entrySet()` 三个**视图**分别对应三种元素模型。JDK 选择让这三种模型各自成为 `Collection`（`Set<K>`、`Collection<V>`、`Set<Map.Entry<K,V>>`），而不是让 `Map` 本身成为 `Collection`——组合优于继承的经典案例。
2. **`equals`/`hashCode` 契约不同**。`Collection.equals` 定义为"逐元素相等"（List 有序、Set 无序），`Map.equals` 定义为"键值映射相等"。`Map.Entry` 另有自己的 `equals`/`hashCode`（基于 key 与 value）。若 `Map implements Collection<Map.Entry<K,V>>`，`Map` 就得同时满足两套 `equals` 语义。
3. **`Iterable` 的代价**。`Collection` 继承 `Iterable`，一旦 `Map` 是 `Collection`，`for (Object o : map)` 这种写法就会合法，但迭代出的是 `Map.Entry` 还是 key？JDK 1.2 的设计者（Joshua Bloch，JSR 166 之前）宁可让 `Map` 没有 `stream()`，也不接受这种歧义。

**边界与代价**：这个决定带来两个实际不便——`Map` 不能直接用增强 for，也没有 `stream()`；要流式处理必须先取 `entrySet().stream()`（JDK 8）。反过来，`Map` 的三个视图是**实时**的（见 9.2 实测），`keySet().remove(k)` 会删掉映射，`entrySet().iterator().next().setValue(v)` 会改值——视图的"写透"语义与 `Collection` 完全一致，所以 `Map` 的元素其实"借用"了 `Collection` 的全部能力。

**追问：那 `Map.Entry` 为什么也不是 `Collection`？** 它只是一个二元组（`getKey`/`getValue`/`setValue`），没有大小、不可迭代；JDK 用 `AbstractMap.SimpleEntry`（可变）与 `SimpleImmutableEntry`（不可变）两个实现，`TreeMap#firstEntry` 返回的就是后者的导出副本。

### 1.4 RandomAccess、Comparable / Comparator：两个"旁路"接口

| 接口 | 性质 | 谁实现 | 用途与分派 |
| --- | --- | --- | --- |
| `RandomAccess`（1.4） | **标记接口**（无方法） | `ArrayList`、`Vector`、`CopyOnWriteArrayList`、`ImmutableCollections.ListN`（`List.of` 的返回类型）、`ReverseOrderListView.Rand`（`ArrayList.reversed()` 的返回类型，实测 `instanceof RandomAccess` 为 true） | `Collections` 的 `binarySearch` / `reverse` / `shuffle` / `rotate` / `fill` / `copy` / `replaceAll` / `indexOfSubList` / `lastIndexOfSubList` 据此在"下标版"与"迭代器版"算法间分派（10.2 逐一核对）；`LinkedList` 不实现它 |
| `Comparable<T>`（1.2） | 元素自身"可比较"，`compareTo` 一个方法 | `String`、`Integer`、枚举、`Duration` 等自然排序类型 | `TreeMap`/`TreeSet`/`PriorityQueue` 无 Comparator 时的默认顺序；`Collections.sort(list)` 单参数版本；`Arrays.sort` |
| `Comparator<T>`（1.2） | 外部比较器，`compare` + 1.8 起 `reversed`/`thenComparing`/`naturalOrder` 等默认与静态方法 | 任何 lambda `(a, b) -> ...` | 同上，优先于 `Comparable`；`Collections.sort(list, cmp)`、`list.sort(cmp)`；`HashMap` 树化时若键实现 `Comparable`，可用它减少比较开销（`comparableClassFor`，细节见 [HashMap 源码深度](hashmap-source-deep-dive.md)） |

`RandomAccess` 是"性能契约"而非"功能契约"：不实现它也能 `get(i)`，只是暗示 `get(i)` 不是 O(1)。`LinkedList.get(i)` 是 O(n)（内部折半，`node(int)` 从较近的一端走起），所以它不标。策略模式的视角见 [JDK 标准库中的设计模式巡礼](../../../design-patterns/patterns-in-jdk.md) §11.1。

### 1.5 抽象骨架类：模板方法的地基

**结论**：六个 `AbstractXxx` 骨架类把"接口方法之间的互相实现"收敛到一处，让具体实现只需提供最少的原语。它们是集合框架里模板方法模式（设计模式专题 §10.1 以 `AbstractList` 为例）的核心。

| 骨架类 | @since | 子类必须提供 | 骨架替你实现了什么（节选，JDK 21 源码） |
| --- | --- | --- | --- |
| `AbstractCollection<E>` | 1.2 | `iterator()`、`size()` | `contains` → 遍历 iterator；`remove(Object)` → iterator.remove；`toString` → `[a, b]` 拼接；`addAll` → 逐个 `add`；`isEmpty` → `size() == 0` |
| `AbstractList<E>` | 1.2 | `get(int)`、`size()`（可变列表另需 `set/add/remove`） | `indexOf`/`lastIndexOf` → 逐下标 `equals`；`equals`/`hashCode` → 按 List 契约逐元素；`iterator`/`listIterator` 的默认实现（含 fail-fast 的 `modCount` 检查）；`subList` → `SubList` 视图 |
| `AbstractSequentialList<E>` | 1.2 | `listIterator(int)`、`size()` | 把所有基于下标的操作改为"通过 `ListIterator` 走到那个位置"——`LinkedList` 继承它 |
| `AbstractSet<E>` | 1.2 | 与 `AbstractCollection` 相同 | `equals`/`hashCode` → 按 Set 契约（与 `AbstractList` 的区别仅此两处） |
| `AbstractQueue<E>` | 1.5 | `offer`、`peek`、`poll`、`size`、`iterator` | `add` → `offer` 失败抛 `IllegalStateException`；`remove` → `poll` 为 null 抛 `NoSuchElementException`；`element` → `peek` 为 null 抛 NSEE；`clear` → 循环 `poll` |
| `AbstractMap<K,V>` | 1.2 | `entrySet()` | `get`/`put`/`remove`/`containsKey`/`containsValue`/`equals`/`hashCode`/`toString` 全部经 `entrySet()` 转发 |

**边界**：骨架类的默认实现以正确性为先、性能为后——`AbstractCollection#contains` 是 O(n) 遍历，`HashMap` 继承 `AbstractMap` 但几乎覆写了全部方法。自己写集合时从骨架类起步最省事，但必须核对每个继承下来的方法是否符合你的数据结构的复杂度预期。`ArrayList` 的 `modCount` 与 fail-fast 细节见 [迭代器与 fail-fast](iterator-fail-fast-and-spliterator.md)。

---

## 2. 实现地图总表

### 2.1 List / Set / Queue / Deque 实现

"允许 null"一列指**元素**是否可为 null；"线程安全"指**单个实例的方法调用**是否自带同步（不等于复合操作安全，见 12.1）。

| 接口 | 实现类 | 底层结构（JDK 21） | 有序性 | 允许 null | 线程安全 | 一句话用途 |
| --- | --- | --- | --- | --- | --- | --- |
| List | `ArrayList` | `Object[] elementData`，懒分配，1.5 倍扩容 | 插入序，`RandomAccess` | 是 | 否 | 默认选择：读多写尾部、按下标访问 |
| List / Deque | `LinkedList` | 双向链表，`Node{item, next, prev}` | 插入序 | 是 | 否 | 需要在两端频繁增删、或需要 `ListIterator` 做插入删除；**不做随机访问**（详见 [List 深入](arraylist-and-linkedlist.md)） |
| List | `Vector` | `Object[] elementData`，方法级 `synchronized` | 插入序，`RandomAccess` | 是 | **是**（但复合操作仍不安全） | 遗留；新代码用 `ArrayList` + 外部同步或 `CopyOnWriteArrayList` |
| List（LIFO） | `Stack` | 继承 `Vector` | 插入序 | 是 | 同 `Vector` | 遗留；官方 Javadoc 推荐 `Deque`/`ArrayDeque` 替代（`Deque.java` 第 142 行） |
| Set | `HashSet` | 组合一个 `HashMap<E, Object>`，value 固定为 `PRESENT` | **无序** | 是 | 否 | 默认去重集合 |
| Set | `LinkedHashSet` | 继承 `HashSet`，内部 `HashMap` 换成 `LinkedHashMap`（构造时 `super(16, .75f, true)`，第三个布尔参数只是区分重载的哑参数，**不是** `accessOrder`） | 插入序（`addFirst/addLast` 可重定位） | 是 | 否 | 去重 + 保序 |
| Set | `TreeSet` | 组合 `NavigableMap<E, Object>`（`TreeMap`） | 按 `Comparable`/`Comparator` 排序 | **否**（无比较器时元素必须 `Comparable`，null 会 NPE） | 否 | 有序集合、范围查询（`headSet/tailSet/subSet`） |
| Set | `EnumSet` | 位向量（`RegularEnumSet` 单个 `long`；`JumboEnumSet` `long[]`），`sealed` 类只允许这两个子类 | 枚举声明序 | **否** | 否 | 枚举集合，O(1) 位运算，内存极省（详见 [Set 家族](set-family-and-dedup.md)） |
| Set | `CopyOnWriteArraySet` | 组合 `CopyOnWriteArrayList`，`add` 前线性查重 | 插入序，但**不是** `SequencedSet`（只 `extends AbstractSet`） | 是 | 是 | 读极多写极少的去重集合；不是 Sequenced |
| Set | `ConcurrentSkipListSet` | 组合 `ConcurrentSkipListMap` | 排序 | 否 | 是 | 并发有序 Set |
| Deque | `ArrayDeque` | 循环数组 `Object[] elements`，`head`/`tail` 两个下标 | 插入序 | **否**（`addFirst/addLast` 对 null 抛 NPE） | 否 | **队列 / 栈的首选**（`ArrayDeque.java` Javadoc："likely to be faster than Stack when used as a stack, and faster than LinkedList when used as a queue"；`Deque.java` Javadoc："should be used in preference to the legacy Stack class"） |
| Deque | `LinkedList` | 见上 | 插入序 | 是 | 否 | 需要同时是 `List` 和 `Deque` 时 |
| Deque | `ConcurrentLinkedDeque` | 无锁双向链表 | 插入序 | 否 | 是 | 高并发双端队列（无阻塞语义） |
| Queue | `PriorityQueue` | 二叉堆 `Object[] queue` | **仅堆顶最小**，其余无序 | **否** | 否 | Top-K、任务调度、Dijkstra；详见 [Queue 与 Deque 家族](queue-deque-and-priority-queue.md) |
| Queue | `ConcurrentLinkedQueue` | Michael-Scott 无锁单链表 | FIFO | 否 | 是 | 高并发无阻塞 FIFO |
| BlockingQueue | `ArrayBlockingQueue` / `LinkedBlockingQueue` / `PriorityBlockingQueue` / `LinkedTransferQueue` / `SynchronousQueue` | 环形数组 / 单链表 / 堆 / … | FIFO / 堆序 | 否 | 是 | 生产者-消费者阻塞语义（源码见 [并发容器与阻塞队列](../concurrency/concurrent-collections.md)） |

### 2.2 Map 实现

| 实现类 | 底层结构（JDK 21） | 有序性 | 允许 null 键 / 值 | 线程安全 | 一句话用途 |
| --- | --- | --- | --- | --- | --- |
| `HashMap` | `Node[] table`，拉链法，桶 ≥ 8 且表长 ≥ 64 时树化为红黑树 | 无序 | **是 / 是**（各一个 null 键，放在 0 桶） | 否 | 默认键值表（源码走读见 [HashMap 源码深度](hashmap-source-deep-dive.md)） |
| `LinkedHashMap` | `HashMap` + 双向链表（`before`/`after`），可选 `accessOrder` | 插入序或访问序 | 是 / 是 | 否 | 保序 Map、LRU 骨架（见 [LinkedHashMap 与 LRU](linkedhashmap-and-lru.md)） |
| `TreeMap` | 红黑树 `Entry{key, value, left, right, parent, color}` | 按键排序 | 否 / 是 | 否 | 范围查询、`floorKey`/`ceilingKey`、有序遍历（见 [TreeMap 与排序体系](treemap-and-comparison.md)） |
| `EnumMap` | 两个定长数组：`K[] keyUniverse` + `Object[] vals`，下标即枚举 ordinal | 枚举声明序 | 键否 / 值是 | 否 | 枚举键的 Map，O(1) 数组下标，比 `HashMap` 快且省 |
| `IdentityHashMap` | 开放寻址（线性探测）`Object[] table`，key 与 value 交错存放，用 `==` 比较键 | 无序 | 是 / 是 | 否 | 身份语义键、对象图遍历去重（见 [哈希契约与特殊 Map](hash-contract-and-special-maps.md)） |
| `WeakHashMap` | `HashMap` 结构，但 key 被弱引用持有 | 无序 | 是 / 是 | 否 | 以对象生命周期为键的缓存 / 元数据 |
| `Hashtable` | `Entry[] table` 拉链法，方法级 `synchronized` | 无序 | **否 / 否**（NPE） | **是**（方法级） | 遗留；替代品 `ConcurrentHashMap` |
| `Properties` | 继承 `Hashtable<Object,Object>`，`String` 键值约定 | 哈希序 | 否 / 否 | 是 | 配置文件（`.properties`）加载，`getProperty` 默认值 |
| `ConcurrentHashMap` | JDK 8 起 `Node[] table` + 桶头 `synchronized` + CAS + 红黑树 | 无序 | **否 / 否** | 是 | 并发默认选择（源码见 [并发容器](../concurrency/concurrent-collections.md)，选型见 [集合的线程安全](thread-safe-collections-selection.md)） |
| `ConcurrentSkipListMap` | 跳表 | 按键排序 | 否 / 否 | 是 | 并发有序 Map、范围视图 |

### 2.3 并发实现：只记位置，不复述源码

本主题对并发容器只到"设计层 + 一句话"：

- `ConcurrentHashMap`：CAS + 桶头锁，JDK 7 `Segment` 分段锁已被 8 重写；`size()` 是弱一致估计；禁止 null 键值。源码级 `putVal/transfer/addCount` 见 [并发容器与阻塞队列](../concurrency/concurrent-collections.md)，JDK 7 vs 8 的结论层对比与选型见 [集合的线程安全](thread-safe-collections-selection.md)。
- `CopyOnWriteArrayList`：写时复制，读零锁、迭代器快照；`CopyOnWriteArraySet` 基于它做线性查重，`add` 是 O(n)。
- `ConcurrentLinkedQueue` / `ConcurrentLinkedDeque`：无锁链表，`size()` O(n)。
- `ConcurrentSkipListMap` / `ConcurrentSkipListSet`：跳表，O(log n) 并发有序。
- `BlockingQueue` 家族：锁 + 条件变量实现阻塞语义，是生产者-消费者的标准答案。

---

## 3. 接口 API 分组速查

### 3.1 Collection

| 分组 | 方法 | 引入版本 | 要点 |
| --- | --- | --- | --- |
| 基本 CRUD | `add(E)` / `remove(Object)` / `clear()` / `size()` / `isEmpty()` / `contains(Object)` | 1.2 | 均为**可选操作**（可能抛 `UnsupportedOperationException`，如不可变集合） |
| 批量 | `addAll` / `removeAll` / `retainAll` / `containsAll` | 1.2 | `removeAll(c)` 是"删掉 c 里有的"，`retainAll(c)` 是"只留 c 里有的"；`AbstractCollection#removeAll` 默认逐个 `iterator.remove()`，O(n·m) |
| 数组 | `Object[] toArray()` / `<T> T[] toArray(T[] a)` | 1.2 | 传 `new T[0]` 是惯例；Javadoc 原文 `toArray(new Object[0])` 与 `toArray()` "identical in function"（`ArrayList#toArray` 注释） |
| 数组 | `default <T> T[] toArray(IntFunction<T[]> generator)` | **11** | `coll.toArray(String[]::new)`，避免"传 0 长度数组"的惯用法；默认实现调用 `toArray(generator.apply(0))` |
| 函数式 | `default void forEach(Consumer)` | 1.8（`Iterable` 中定义） | 实际声明在 `Iterable`，按 encounter order 遍历 |
| 函数式 | `default boolean removeIf(Predicate)` | 1.8 | `ArrayList` 覆写为批量移位版（一次压缩，而不是逐个 remove） |
| 流 | `default Stream<E> stream()` / `parallelStream()` | 1.8 | 默认实现 `StreamSupport.stream(spliterator(), false/true)` |
| 分割 | `default Spliterator<E> spliterator()` | 1.8 | 默认 `Spliterators.spliterator(this, 0)`；`ArrayList`/`HashSet` 等覆写以提供 `SIZED/SUBSIZED/ORDERED/DISTINCT` 特征（见 [迭代器与 Spliterator](iterator-fail-fast-and-spliterator.md)） |

### 3.2 List

| 分组 | 方法 | 引入版本 | 要点 |
| --- | --- | --- | --- |
| 位置访问 | `get(int)` / `set(int, E)` / `add(int, E)` / `remove(int)` | 1.2 | `ArrayList` 的 `get/set` O(1)，`add(int)/remove(int)` O(n)；`LinkedList` 全部 O(n) |
| 搜索 | `indexOf(Object)` / `lastIndexOf(Object)` | 1.2 | O(n)，依赖 `equals` |
| 范围视图 | `subList(int, int)` | 1.2 | **视图**：写透；源列表结构性修改后再访问抛 `ConcurrentModificationException`（9.2 实测） |
| 迭代器 | `listIterator()` / `listIterator(int)` | 1.2 | 支持 `set/add/remove` 与双向遍历 |
| 批量替换 | `default void replaceAll(UnaryOperator<E>)` | 1.8 | `ArrayList` 覆写为下标版 |
| 排序 | `default void sort(Comparator<? super E>)` | 1.8 | 默认 `Arrays.sort(toArray(), c)` 后 `ListIterator.set` 回写；`ArrayList` 覆写为 `Arrays.sort(elementData, 0, size, c)`（TimSort） |
| 静态工厂 | `List.of(...)` | **9** | 不可变、禁 null、迭代顺序随机化（8.6） |
| 静态拷贝 | `List.copyOf(Collection)` | **10** | 已是不可变集合则原样返回（实测 `==` 为 true） |
| 首尾操作 | `addFirst/addLast/removeFirst/removeLast/getFirst/getLast` | **21** | `List` 给出基于下标的默认实现（8.4）；`ArrayList` 进一步覆写 |
| 反转视图 | `default List<E> reversed()` | **21** | 返回 `List`（协变覆写），实时视图（8.5） |

### 3.3 Set / SortedSet / NavigableSet / SequencedSet

| 接口 | 核心方法 | 版本 | 要点 |
| --- | --- | --- | --- |
| `Set` | `add` / `remove` / `contains` / `of` / `copyOf` | 1.2 / 9 / 10 | 与 `Collection` 相同，只重申 `equals`/`hashCode` 契约（元素无关顺序） |
| `SequencedSet` | `reversed()` 返回 `SequencedSet` | 21 | 唯一新增；其余首尾方法来自 `SequencedCollection` |
| `SortedSet` | `first()` / `last()` / `headSet(to)` / `tailSet(from)` / `subSet(from, to)` / `comparator()` | 1.2 | 范围视图是**半开区间** `[from, to)`，且是实时视图 |
| `NavigableSet` | `lower/higher/floor/ceiling` / `pollFirst/pollLast` / `descendingSet()` / `descendingIterator()` / `NavigableSet` 版范围视图 | 1.6 | `floor(e)` = ≤ e 的最大元素，`lower(e)` = < e；21 起 `reversed()` 默认返回 `descendingSet()` |

Set 家族的底层与去重细节见 [Set 家族与去重](set-family-and-dedup.md)。

### 3.4 Queue / Deque

`Queue` 是"尾进头出"的 FIFO 抽象，每个操作有**两套方法**：抛异常版（`add/remove/element`）与返回特殊值版（`offer/poll/peek`）；`Deque` 把这套方法扩展到两端（12 个方法），并提供 `push/pop` 栈语义。方法对照表、`ArrayDeque` 循环数组与 `PriorityQueue` 二叉堆源码见 [Queue 与 Deque 家族](queue-deque-and-priority-queue.md)。

### 3.5 Map

`Map` 的 API 分四组：基本 CRUD（`put/get/remove/containsKey/containsValue/size`）、批量（`putAll/clear`）、三个视图（`keySet/values/entrySet`）、JDK 8 默认方法（`getOrDefault/putIfAbsent/compute/computeIfAbsent/computeIfPresent/merge/forEach/replaceAll`）、JDK 9 静态工厂（`of/entry`）与 10 的 `copyOf`。`SortedMap` / `NavigableMap` 的导航方法、`Hashtable`/`Properties`/`EnumMap` 的细节与 Map 选型见 [Map 家族](map-family-and-navigation.md)。

---

## 4. 复杂度总表

### 4.1 List / Set / Queue / Deque

大 O 为**平均**情形；"最坏"一列仅在与平均有本质差异时填写。原因一列是"一句话机制"，源码级推导在对应专题。

| 实现 | 按索引访问 | contains / get | add（末尾 / 任意位置） | remove（首 / 尾 / 任意位置） | 迭代 | 内存特征 |
| --- | --- | --- | --- | --- | --- | --- |
| `ArrayList` | O(1) | O(n) | 均摊 O(1) / O(n)（搬移） | O(n) / O(1) / O(n)（`fastRemove` 搬移） | O(n)，缓存友好 | 连续数组，尾部最多 50% 空位（1.5 倍扩容） |
| `LinkedList` | O(n)（`node(int)` 折半） | O(n) | O(1) / O(n)（定位） | O(1) / O(1) / O(n) | O(n)，但每步一次指针跳转 + 对象头开销 | 每元素一个 `Node`（24 B，6.4 节估算） |
| `Vector` | O(1) | O(n) | 同 `ArrayList`，每次方法多一把锁 | 同上 | O(n) | 同 `ArrayList`，默认 2 倍扩容 |
| `ArrayDeque` | 无下标 API | O(n) | `addFirst/addLast` O(1) | `removeFirst/removeLast` O(1) | O(n) | 循环数组，JDK 21 默认 17 格 |
| `PriorityQueue` | 无（`peek` 看堆顶） | `peek` O(1)；`contains` O(n) | `offer` O(log n)（上滤） | `poll` O(log n)（下滤）；`remove(Object)` O(n) | O(n)，**无序**（不是堆序遍历） | 数组，默认 11，无 `Node` 开销 |
| `HashSet` | — | 均摊 O(1) | 均摊 O(1) | 均摊 O(1) | O(容量 + n)，受扩容影响 | 每 `Integer` 元素约 56 B（6.4 节） |
| `LinkedHashSet` | — | 均摊 O(1) | 均摊 O(1) | 均摊 O(1) | O(n)，不受容量影响 | `HashSet` + 双向链表（每元素 +8 B） |
| `TreeSet` | — | O(log n) | O(log n) | O(log n) | O(n)，有序 | 每元素一个 `Entry`（40 B） |
| `EnumSet` | — | O(1)（位测试） | O(1) | O(1) | O(n)（按枚举声明序） | 一个 `long` 或 `long[]` |
| `CopyOnWriteArrayList` | O(1) | O(n) | O(n)（整表复制） | O(n)（整表复制） | O(n)，快照迭代器 | 读快、写贵；迭代期间旧数组存活 |
| `ConcurrentLinkedQueue` | — | O(n) | `offer` O(1) | `poll` O(1)；`size()` O(n) | O(n)，弱一致 | 每元素一个 `Node` |

### 4.2 Map

| 实现 | `get` / `containsKey` | `put` | `remove` | 迭代 / 范围查询 | 内存特征 |
| --- | --- | --- | --- | --- | --- |
| `HashMap` | 均摊 O(1)；树化后单桶最坏 O(log n) | 均摊 O(1) | 均摊 O(1) | O(容量 + n)，无序 | 每映射约 72 B（`Node` 32 + 两个 `Integer` 32 + 桶 8.4） |
| `LinkedHashMap` | 同上 | 同上 | 同上 | O(n)，按插入序 / 访问序 | 每映射约 80 B（`Entry` 多 `before/after`） |
| `TreeMap` | O(log n) | O(log n) | O(log n) | O(n)，有序；`subMap/headMap/tailMap` O(log n + k) | 每映射约 72 B（`Entry` 40 B，无桶数组） |
| `EnumMap` | O(1)（数组下标） | O(1) | O(1) | O(n) | 两个长度 = 枚举数的数组 |
| `IdentityHashMap` | 均摊 O(1)，开放寻址无树化，最坏 O(n) | 均摊 O(1) | 均摊 O(1) | O(容量) | 线性探测表（容量 = 2 的幂），无 `Node`，键值交错存 |
| `WeakHashMap` | 同 `HashMap` | 同上 | 同上 | O(容量 + n) | 同 `HashMap` + `WeakReference` |
| `Hashtable` | 均摊 O(1) | 均摊 O(1) | 均摊 O(1) | O(容量) | 同 JDK 7 风格的 `Entry` 链表，无树化 |
| `ConcurrentHashMap` | 均摊 O(1) | 均摊 O(1) | 均摊 O(1) | O(容量 + n)，弱一致 | 同 `HashMap` + 计数单元 |
| `ConcurrentSkipListMap` | O(log n) | O(log n) | O(log n) | O(n)，有序 | 跳表节点 + 若干索引层指针（无锁期望 O(log n)） |

### 4.3 复杂度表背后的三个陷阱

1. **"均摊 O(1)"不是"每次 O(1)"**。`ArrayList.add` 在第 11、17、26…次会触发 `Arrays.copyOf`，单次 O(n)；JDK 21 的 `grow` 通过 `ArraysSupport.newLength` 计算 1.5 倍，并在超过 `SOFT_MAX_ARRAY_LENGTH` 时改走 `hugeLength`。对延迟敏感的路径要么预分配（5.2），要么接受偶发尖刺。
2. **哈希表的 O(1) 依赖 `hashCode` 的质量与稳定性**。键的 `hashCode` 变化（可变键）会让它"丢失"——`contains` 查的是新哈希所在的桶；劣质 `hashCode`（全部相同）让 `HashMap` 退化成链表或红黑树（树化需要表长 ≥ `MIN_TREEIFY_CAPACITY = 64`，否则只扩容）。见 [哈希契约与键设计](hash-contract-and-special-maps.md)。
3. **`TreeMap.get` 是 O(log n)，`HashMap.get` 是均摊 O(1)，但 `ConcurrentSkipListMap` 的 O(log n) 带的是无锁期望**。并发场景下"复杂度更差"的实现可能吞吐更高，因为锁竞争才是主导项——这也是 6.1 决策树里"并发"分支优先于"有序"分支的原因。

---

## 5. 容量与扩容总表

### 5.1 总表（JDK 21 源码核对）

| 实现 | 默认初始容量 | 扩容策略（源码锚点） | 负载因子 / 阈值 | 构造参数的含义 |
| --- | --- | --- | --- | --- |
| `ArrayList` | **懒分配**：`DEFAULTCAPACITY_EMPTY_ELEMENTDATA = {}`，首次 `add` 后 10（`DEFAULT_CAPACITY`） | `oldCapacity + max(minGrowth, oldCapacity >> 1)` → **1.5 倍**（`ArrayList#grow` → `ArraysSupport.newLength`） | 无 | `new ArrayList<>(n)`：n 就是容量（实测 n=23 → `elementData.length == 23`） |
| `Vector` | 10（`Vector()` 调 `this(10)`） | `capacityIncrement > 0` 时加 `capacityIncrement`，否则 **2 倍**（`Vector#grow`：`ArraysSupport.newLength(old, min, capacityIncrement > 0 ? capacityIncrement : oldCapacity)`） | 无 | `new Vector<>(cap, incr)` |
| `ArrayDeque` | `new Object[16 + 1]` = **17 格**（JDK 21；JDK 8 为 16），刚好装 16 个元素不扩容 | `jump = oldCapacity < 64 ? oldCapacity + 2 : oldCapacity >> 1`，即**小于 64 时约 2 倍（+2），之后 1.5 倍**（`ArrayDeque#grow`） | 无；JDK 21 允许数组瞬时填满：`addFirst/addLast` 写入后若 `head == tail` 立即 `grow(1)`（源码注释 "Exceptionally, here tail == head needs to be disambiguated"）；JDK 8 则规定数组永不满 | `new ArrayDeque<>(n)`：分配 **n + 1** 格（JDK 8 则取 ≥ n 的最小 2 的幂，最小 8） |
| `PriorityQueue` | 11（`DEFAULT_INITIAL_CAPACITY`） | `ArraysSupport.newLength(old, min, old < 64 ? old + 2 : old >> 1)`，与 `ArrayDeque` 同款 | 无 | `new PriorityQueue<>(n)`：容量 n |
| `HashMap` / `HashSet` | 16（`DEFAULT_INITIAL_CAPACITY = 1 << 4`），**懒分配**：首次 `put` 时 `resize()` | `newCap = oldCap << 1`，`newThr = oldThr << 1` → **2 倍**（`HashMap#resize`） | 0.75（`DEFAULT_LOAD_FACTOR`）；阈值 `capacity × 0.75` | `new HashMap<>(n)`：n 是**容量**，经 `tableSizeFor` 取 ≥ n 的最小 2 的幂（实测 n=7 → 表长 8、阈值 6） |
| `LinkedHashMap` / `LinkedHashSet` | 同 `HashMap`；`LinkedHashSet()` 调 `super(16, .75f, true)` | 同上 | 同上 | 同上 |
| `Hashtable` | 11（`this(11, 0.75f)`） | `(oldCapacity << 1) + 1` → **2n + 1**（`Hashtable#rehash`） | 0.75；`threshold = (int) min(cap × lf, MAX_ARRAY_SIZE + 1)`，`count >= threshold` 时 rehash（实测第 9 次 put 触发 11 → 23） | `new Hashtable<>(n)`：n 就是表长，**不取 2 的幂** |
| `ConcurrentHashMap` | 16（`DEFAULT_CAPACITY`），懒分配 | `transfer` 时 `new Node[n << 1]`；`sizeCtl = (n << 1) - (n >>> 1)`（0.75 倍新容量） | 0.75；初始化前 `sizeCtl` 存"待分配表长"，初始化后存阈值 = 12（实测），扩容期间为负数 | `new ConcurrentHashMap<>(n)`：参数按**元素数**解释，`size = (long)(1.0 + n / loadFactor)` 再 `tableSizeFor`（三参构造器源码） |
| `BitSet` | `new long[1]`（64 位） | `Math.max(2 × words.length, wordsRequired)`（`BitSet#ensureCapacity`） | 无 | `new BitSet(nbits)`：分配 `⌈nbits / 64⌉` 个 word（实测 1000 → `size() == 1024`） |
| `TreeMap` / `TreeSet` / `LinkedList` | 无容量概念 | 无扩容（逐节点分配） | 无 | 构造参数只能是比较器或源集合 |

### 5.2 预分配：`n` 是 capacity 还是元素数？

**结论**：`new ArrayList<>(n)` 与 `new ArrayDeque<>(n)` 的 n 是"能装多少"，而 **`new HashMap<>(n)` 的 n 是桶数，不是能装多少**——后者在 0.75 负载因子下装到 `0.75n` 就会扩容。

**机制**：`HashMap(int initialCapacity, float loadFactor)` 只做 `this.threshold = tableSizeFor(initialCapacity)`，首次 `resize()` 时 `newCap = oldThr`、`newThr = newCap × 0.75`。所以要装 `expected` 个元素不扩容，经验公式是 `(int) (expected / 0.75f) + 1`；JDK 19 起可以直接用 `HashMap.newHashMap(expected)`，它的 `calculateHashMapCapacity` 就是 `ceil(numMappings / 0.75)`（实测 `newHashMap(100)` → 表长 256、阈值 192：`ceil(133.3) = 134` 被 `tableSizeFor` 取到 256）。同款工厂：`HashSet.newHashSet`、`LinkedHashMap.newLinkedHashMap`、`LinkedHashSet.newLinkedHashSet`、`WeakHashMap.newWeakHashMap`（均 `@since 19`）。

```java
// JDK 21.0.6 实测（反射读取 table.length / threshold）
new HashMap<>()                // table 尚未分配，threshold = 0
  .put(1, 1);                  // table.length = 16, threshold = 12
new HashMap<>(7).put(1, 1);    // table.length = 8,  threshold = 6   ← 7 被取整为 8
HashMap.newHashMap(100)        // table.length = 256, threshold = 192 ← 按"元素数"反推
```

**边界**：预分配只省"扩容搬运"的 CPU 与 GC 压力，**不省最终内存**——实测 1M 映射的 `HashMap` 无论是否预分配都是 70.1 MiB，因为最终表长都是 2^21（1M > 2^20 × 0.75）。预分配反而可能浪费：`new ArrayList<>(1000)` 只放 3 个元素，就白白占着 1000 个引用槽（4 KB），这时 `trimToSize()` 才有意义。

### 5.3 JDK 8 → 21：ArrayDeque 的策略变了

任务书里常见的"ArrayDeque 默认 16、2 倍扩容"**只对 JDK 8 成立**。两版源码与实测（反射读 `elements.length`，JDK 1.8.0_202 与 21.0.6）：

| 操作 | JDK 8（`calculateSize` + `doubleCapacity`） | JDK 12+ / 21（`grow(int)`，默认 `16 + 1` 槽） |
| --- | --- | --- |
| `new ArrayDeque<>()` | 16（数组永不满，实际装 15 个） | 17（`16 + 1`；装满 16 个后第 17 次添加触发扩容，实测 → 36） |
| `new ArrayDeque<>(1)` | 8（`MIN_INITIAL_CAPACITY = 8`） | 2（`numElements + 1`） |
| `new ArrayDeque<>(9)` | 16（≥ 9 的最小 2 的幂） | 10 |
| 放 17 个元素后 | 32（`n << 1`） | 36（17 + 17 + 2） |
| `new ArrayDeque<>(64)` 放 65 个 | 128 | 97（65 → 65 + 32，因 65 ≥ 64 走 1.5 倍分支） |

**版本归属（已核实，与 [Queue 与 Deque 家族](queue-deque-and-priority-queue.md) §3.3 一致）**：ArrayDeque 的**重写**（不再要求 2 的幂、改用 `grow`）自 **JDK 9**（`JDK-8170484`，随 jsr166 CVS 2016-12 集成）；**默认构造 16 → 17 槽**自 **JDK 12**（`JDK-8206123`，JBS Fix Version 12 已核实）。本机 JDK 11.0.24 已是 `grow` 新版但**默认仍 16 槽**（装 15 个即扩，第 16 个触发 16 → 34），JDK 21 才是 `16 + 1`。面试口径："JDK 8 是 2 的幂 + 翻倍；JDK 9 起重写为 grow（小数组 ≈2n+2、≥64 后 1.5 倍）；JDK 12 起默认 17 格"。

### 5.4 `ensureCapacity` / `trimToSize`：什么时候用

| 方法 | 作用 | 适用 | 代价 |
| --- | --- | --- | --- |
| `ArrayList#ensureCapacity(int minCapacity)` | 一次性把容量提到 ≥ minCapacity（实测 `ensureCapacity(100)` → 100） | 已知最终大小的批量装载前 | 若估计过大，后续 `trimToSize` 才能回收 |
| `ArrayList#trimToSize()` | 把 `elementData` 截到 `size`（实测截到 1） | 长期驻留、装载后不再增长的列表 | `Arrays.copyOf` 一次 O(n)；之后任何 `add` 都会重新扩容（从 size 开始 1.5 倍，可能低于 10） |
| `HashMap` | 没有对应方法；只能一开始就算对，或 `new HashMap<>(old)` 复制一份 | — | 复制本身 O(n) |
| `ArrayDeque` | 无公开预分配方法（JDK 8 私有 `doubleCapacity`、JDK 9+ 私有 `grow`，从未有过 `ensureCapacity`）；只能构造时指定 `numElements` | — | — |

---

## 6. 选型决策：从需求到实现

### 6.1 决策树

```mermaid
flowchart TD
    S(["开始：要存什么？"]) --> KV{"需要键值映射？"}
    KV -->|"是"| MO{"需要什么顺序？"}
    MO -->|"不关心"| MC{"多线程读写？"}
    MC -->|"否"| HM["HashMap<br/>（EnumMap 若键是枚举）"]
    MC -->|"是"| CHM["ConcurrentHashMap<br/>→ thread-safe-collections-selection.md"]
    MO -->|"插入序 / 访问序"| LHM["LinkedHashMap"]
    MO -->|"按键排序 / 范围查询"| MT{"多线程？"}
    MT -->|"否"| TM["TreeMap"]
    MT -->|"是"| CSLM["ConcurrentSkipListMap"]
    KV -->|"否"| DUP{"需要去重？"}
    DUP -->|"是"| SO{"需要顺序？"}
    SO -->|"不关心"| SC{"多线程？"}
    SC -->|"否"| HS["HashSet"]
    SC -->|"是"| COWS["CopyOnWriteArraySet（读多写少）<br/>ConcurrentSkipListSet（有序）"]
    SO -->|"插入序"| LHS["LinkedHashSet"]
    SO -->|"排序"| TS["TreeSet"]
    SO -->|"枚举"| ES["EnumSet"]
    DUP -->|"否"| ORD{"需要什么顺序？"}
    ORD -->|"插入序 + 随机访问"| Q1{"多线程？"}
    Q1 -->|"否"| AL["ArrayList"]
    Q1 -->|"是"| COW["CopyOnWriteArrayList（读多写少）"]
    ORD -->|"FIFO / LIFO / 两端操作"| AD["ArrayDeque<br/>→ queue-deque-and-priority-queue.md"]
    ORD -->|"优先级"| PQ["PriorityQueue"]
    ORD -->|"频繁中间插入删除 + ListIterator"| LL["LinkedList（慎用，见 6.3）"]
    S --> PR{"数据是原始类型且量极大？"}
    PR -->|"是"| ARR["int[] / BitSet / fastutil 等原始类型库（12.2）"]
    PR -->|"否"| KV
```

### 6.2 场景选型表

| 场景 | 首选 | 备选 | 不该用 | 理由 |
| --- | --- | --- | --- | --- |
| 通用列表、DTO 集合、批量读 | `ArrayList` | — | `Vector`（锁开销）、`LinkedList`（内存 + 缓存） | 连续内存，`get` O(1)，尾插均摊 O(1) |
| 去重且不关心顺序 | `HashSet` | — | `List.contains` 去重（O(n²)） | 均摊 O(1) |
| 去重且保插入序 | `LinkedHashSet` | `new ArrayList<>(set)` 转 List | — | 哈希查重 + 链表保序 |
| 排序、范围查询、Top-K 之外的全序 | `TreeSet` / `TreeMap` | 排序后的 `ArrayList` + `binarySearch`（静态数据更快） | — | O(log n) 动态维护；静态数据排序数组更省 |
| Top-K（K 远小于 N） | `PriorityQueue`（小顶堆，容量 K） | `TreeSet`（需去重时） | 全量排序 | O(N log K) |
| 栈 | `ArrayDeque`（`push/pop`） | — | `java.util.Stack`（遗留、`synchronized`、继承 `Vector` 暴露无关方法） | 官方 Javadoc 明确推荐 |
| 队列 / 双端队列 | `ArrayDeque` | `LinkedList`（需同时是 List） | `ArrayList` 做队头删除（O(n) 搬移） | 循环数组两端 O(1) |
| 枚举集合 / 枚举索引 | `EnumSet` / `EnumMap` | — | `HashSet<Enum>` | 位运算 / 数组下标，O(1) 且无哈希开销 |
| 键是对象身份而非 `equals` | `IdentityHashMap` | — | `HashMap`（`equals` 相等的对象会被合并） | `==` 比较，开放寻址 |
| 键随对象生命周期自动消失 | `WeakHashMap` | Caffeine 等缓存库 | `HashMap`（内存泄漏） | 弱引用 key，GC 后条目可被清理 |
| 配置文件 | `Properties` | `Map<String, String>` + 解析库 | — | `load/store` 与 `.properties` 格式绑定 |
| 多线程共享 Map | `ConcurrentHashMap` | `Collections.synchronizedMap`（低并发、需迭代时手动锁） | `HashMap`（丢数据、死循环）、`Hashtable` | 锁粒度到桶 |
| 读极多写极少的列表 / 集合 | `CopyOnWriteArrayList` / `CopyOnWriteArraySet` | 不可变快照 `List.copyOf` | `synchronizedList`（读也加锁） | 读零锁，写复制 |
| 方法返回值 / 常量 | `List.of` / `Map.of` / `List.copyOf` | — | 可变集合外泄 | 不可变、防篡改、省内存 |
| 百万级 int 去重 / 存在性 | `BitSet`（值域稠密） | `int[]` + 排序 | `HashSet<Integer>`（每元素 56 B） | 位向量，每元素 < 1 bit |

### 6.3 什么时候不该用某个实现

| 实现 | 不该用的场景 | 为什么 |
| --- | --- | --- |
| `LinkedList` | 按下标随机访问；"以为中间插入快"就选它 | `get(i)` O(n)；中间插入要先 O(n) 定位，再 O(1) 插入——总数仍是 O(n)，与 `ArrayList` 的 `add(i, e)` 同阶，而 `ArrayList` 搬移是 `System.arraycopy`（内存连续、向量化），常数更小。只有"已有 `ListIterator` 停在插入点"或"两端频繁增删"时 `LinkedList` 才有优势 |
| `Vector` / `Stack` / `Hashtable` | 任何新代码 | 方法级 `synchronized` 让单线程场景白白付出锁开销，多线程复合操作又不安全；官方已给出替代品 |
| `TreeMap` / `TreeSet` | 只需要去重或 O(1) 查找、不需要顺序 | O(log n) 的查找比哈希慢一个量级，每节点 40 B 开销且不连续 |
| `PriorityQueue` | 需要遍历全部元素"按优先级有序" | 迭代是无序的（堆数组顺序），只有堆顶保证最小；需要有序遍历用 `TreeSet` |
| `HashSet` / `HashMap` | 键是可变对象且入集合后还会改 `hashCode` 字段 | 元素"丢失"，`contains` 返回 false，内存泄漏（见 [哈希契约](hash-contract-and-special-maps.md)） |
| `CopyOnWriteArrayList` | 写频繁、列表很大 | 每次 `add/set/remove` 复制整个数组 O(n)，GC 压力随写频率线性增长 |
| `Collections.unmodifiableXxx` | 想"冻结"一个还会被别处修改的集合 | 它只是**只读视图**，底层数据变了它也跟着变（9.2 实测）；要快照用 `List.copyOf` |
| 任何集合框架 | 百万级原始类型数值计算 | 装箱 + 每元素 16~80 B 开销 + 指针追逐，比 `int[]` 慢且大一个数量级（6.4） |

### 6.4 资深层：装箱与内存——估算依据与实测

**结论**：`HashSet<Integer>` 每个元素约 **56 B**、`HashMap<Integer, Integer>` 每个映射约 **72 B**，是 `int[]`（4 B/元素）的 14~18 倍；`BitSet` 每元素不到 1 bit。

**估算依据**（JDK 21，`UseCompressedOops = true`、`ObjectAlignmentInBytes = 8`，本机 `java -XX:+PrintFlagsFinal` 核对；对象头 12 B，对象按 8 B 对齐）：

| 对象 | 字段布局 | 大小 |
| --- | --- | --- |
| `Integer` | 头 12 + `int value` 4 | **16 B** |
| 引用（压缩指针） | — | **4 B** |
| `HashMap.Node` | 头 12 + `hash` 4 + `key` 4 + `value` 4 + `next` 4 = 28 → 对齐 | **32 B** |
| `LinkedHashMap.Entry` | `Node` 32 + `before` 4 + `after` 4 = 40 | **40 B** |
| `TreeMap.Entry` | 头 12 + `key/value/left/right/parent` 20 + `color` 1 = 33 → 对齐 | **40 B** |
| `LinkedList.Node` | 头 12 + `item/next/prev` 12 = 24 | **24 B** |

于是 `HashMap<Integer, Integer>` 装入 100 万条：`Node` 32 + 两个 `Integer` 32 + 桶数组 `2^21 × 4 B / 2^20 = 8 B` ≈ **72 B / 映射**。

**实测**（方法：`-Xms1g -Xmx1g`，`System.gc()` 后 `totalMemory() - freeMemory()` 差值，两次运行结果一致；精度约 ±0.3 MiB，只看数量级；环境 Corretto 21.0.6）：

| 结构（100 万个 `Integer` 或映射） | 估算 | 实测占用 | 实测 B/元素 |
| --- | --- | --- | --- |
| `int[1_000_000]` | 4 B | 3.5 MiB | 3.7 |
| `Integer[1_000_000]`（引用数组） | 4 B | 4.0 MiB | 4.2 |
| `ArrayList<>(1M)` 装满 `Integer` | 4 + 16 = 20 | 19.3 MiB | 20.2 |
| `HashMap.newHashMap(1M)` 装满 | 32 + 32 + 8 = 72 | 70.1 MiB | 73.5 |
| `new HashMap<>()` 装满（不预分配） | 72 | 70.1 MiB | 73.5 |
| `LinkedHashMap` 装满 | 40 + 32 + 8 = 80 | 77.7 MiB | 81.5 |
| `TreeMap` 装满 | 40 + 32 = 72 | 68.7 MiB | 72.1 |
| `LinkedList` 装满 | 24 + 16 = 40 | 38.2 MiB | 40.1 |
| `HashSet` 装满 | 32 + 16 + 8 = 56 | 54.9 MiB | 57.5 |
| `BitSet(1M)` | 1/8 B | 0.1 MiB | 0.1 |

估算与实测的误差在 2% 以内，说明"字段布局 + 对齐 + 压缩指针"这套算法足够做容量规划。**边界**：这是"装满后的稳态占用"，不含扩容过程中的瞬时峰值（旧表 + 新表同时存活，`HashMap` 扩容瞬间约 1.5 倍），也不含 G1 region 粒度带来的取整。

### 6.5 微基准注意事项

- **不要用 `System.nanoTime()` 包一次循环就下结论**。JIT 需要预热（C1 → C2、内联、逃逸分析），前几千次调用不代表稳态；`ArrayList.add` 的扩容尖刺会被均摊掩盖。
- **用 JMH**（OpenJDK 官方微基准框架）做对照：`@Benchmark` + `@Fork(1)` + `@Warmup(iterations = 5)` + `@Measurement(iterations = 5)` + `Blackhole` 消费结果防止死码消除。
- **对比要有意义**：`ArrayList` vs `LinkedList` 的"中间插入"基准，必须把"定位到中间"的开销算进去（用 `listIterator(index)` 而不是 `get(index)`），否则就是在比较两个不同的算法。
- **并发基准要区分吞吐与尾延迟**：`ConcurrentHashMap` 的 `size()` 是弱一致、`LongAdder` vs `AtomicLong` 的对比在低竞争下反转，这类讨论见 [CAS 与原子类](../concurrency/cas-and-atomic-classes.md)。
- **读源码看数据结构，比跑一个粗糙基准更可靠**：6.4 的字节账就是直接从字段布局推出来的，实测只用于校验。

---

## 7. 版本演进时间线

每行一个版本，`@since` 取自 JDK 21 源码中的 Javadoc 标签；JEP 编号已对照 openjdk.org 页面核实。

| 版本 | 集合相关变化 | 依据 |
| --- | --- | --- |
| **1.0（1996）** | 遗留容器：`Vector`、`Stack`、`Hashtable`、`Dictionary`、`BitSet`、`Enumeration`；没有统一接口 | 类级 `@since 1.0` |
| **1.2（1998）** | **Collections Framework** 诞生：`Collection/List/Set/Map/Iterator/ListIterator`、`Arrays`、`Collections`、`ArrayList/LinkedList/HashMap/TreeMap/HashSet/TreeSet/WeakHashMap`、六个 `AbstractXxx` 骨架类；`Hashtable`/`Vector` 被改造为实现 `Map`/`List` | 类级 `@since 1.2` |
| **1.4（2002）** | `RandomAccess` 标记接口；`LinkedHashMap` / `LinkedHashSet`；`IdentityHashMap`；`Collections.list(Enumeration)`；`Collections.rotate` | `@since 1.4` |
| **5（2004）** | 泛型；增强 for（`Iterable`，`@since 1.5`）；`Queue` / `PriorityQueue` / `EnumSet` / `EnumMap`；`java.util.concurrent` 并发包（`ConcurrentHashMap`、`CopyOnWriteArrayList`、`ConcurrentLinkedQueue`、`BlockingQueue`、`ConcurrentMap`） | `@since 1.5` |
| **6（2006）** | `Deque` / `ArrayDeque`（`Stack` 的替代品）；`NavigableMap` / `NavigableSet`；`ConcurrentSkipListMap`、`ConcurrentNavigableMap`、`BlockingDeque`、`LinkedBlockingDeque`；`Collections.newSetFromMap` / `asLifoQueue` | `@since 1.6` |
| **7（2011）** | 钻石操作符 `new ArrayList<>()`（JSR 334 泛型推断增强）；`Objects` 工具类（`@since 1.7`） | `@since 1.7` |
| **8（2014）** | **分水岭**：lambda、`Stream` / `Spliterator`；接口 `default` method；`Collection.removeIf/forEach/stream/parallelStream/spliterator`；`List.replaceAll/sort`；`Map` 十一个默认方法；**HashMap 树化**（JEP 180）；`ConcurrentHashMap` 重写（去掉 `Segment`） | `@since 1.8`；JEP 180 |
| **9（2017）** | `List.of` / `Set.of` / `Map.of` / `Map.entry`（不可变集合，迭代顺序随机化）；`Enumeration.asIterator`；模块化后 `java.util` 进入 `java.base` | `Map.of` `@since 9` |
| **10（2018）** | `List.copyOf` / `Set.copyOf` / `Map.copyOf`；**引入** `Collectors.toUnmodifiableList/Set/Map`（从引入起就是真不可变 + 拒绝 null，finisher 即 `List.of(list.toArray())`；JDK 9 没有这三个方法） | `@since 10`（Oracle JDK 10 Javadoc「Since: 10」、JDK 9 Javadoc 方法表无此三方法、`jdk10u` 源码核对） |
| **11（2018，LTS）** | `Collection.toArray(IntFunction)`；`Predicate.not` | `@since 11` |
| **12（2019）** | `Collectors.teeing` | `@since 12` |
| **16（2021）** | `Stream.toList()`（返回不可变 `List`，实现类 `ImmutableCollections$ListN`，实测）；`record`（间接影响：record 的 `equals/hashCode` 适合做 Map 键） | `@since 16` |
| **19（2022）** | `HashMap.newHashMap(n)` / `HashSet.newHashSet(n)` / `LinkedHashMap.newLinkedHashMap(n)` / `LinkedHashSet.newLinkedHashSet(n)` / `WeakHashMap.newWeakHashMap(n)`——按**元素数**预分配 | `@since 19` |
| **21（2023，LTS）** | **Sequenced Collections**（JEP 431）：`SequencedCollection` / `SequencedSet` / `SequencedMap`；`Collections.unmodifiableSequencedCollection/Set/Map` | `@since 21`；JEP 431 |
| **25（2025，最新 LTS）** | 集合核心接口相对 21 无规范变化（JSR 400 规范差异页对 `SequencedCollection` 标注 "No differences"）；本文所有 JDK 21 结论适用于 25 | JSR 400 Annex 2 |

---

## 8. JDK 21 Sequenced Collections 详解

### 8.1 动机：统一"首尾操作"的命名

JDK 21 之前，"取第一个元素"在不同类型上写法完全不同：`List` 是 `get(0)`，`Deque` 是 `getFirst()`，`SortedSet` 是 `first()`，`LinkedHashSet` **根本没有取末尾元素的方法**，`LinkedHashMap` 想取首条映射只能 `entrySet().iterator().next()`。倒序遍历同样割裂：`List` 有 `listIterator(size)` 倒着走，`Deque` 有 `descendingIterator()`，`LinkedHashSet` 只能先拷贝到 `List` 再反转。

**结论**：JEP 431（Owner：Stuart Marks，Release 21）定义了"有明确 encounter order、支持两端操作、可反转"的集合类型，并用 retrofit 的方式把它插进既有层次，**不删除任何旧方法**，纯增量。

**机制**：Stuart Marks 在 2025 年 4 月的 Inside Java 文章《Sequenced Collections - Deep Dive with the Expert》里强调的设计取舍是：不复用 `List`（太具体，要求下标访问）、不复用 `Deque`（混入了队列语义），而是新建一个**最小**接口 `SequencedCollection`，让 `List` 与 `Deque` 都成为它的子类型；Map 侧因 `keySet()` 无法做协变覆写（会破坏源码兼容），改为新增 `sequencedKeySet()` 等方法——与 JDK 6 引入 `navigableKeySet()` 而不改 `keySet()` 的做法一脉相承（JEP 431 原文）。

### 8.2 三个接口的完整方法表

**SequencedCollection<E>**（`extends Collection<E>`，7 个方法，全部 `@since 21`）：

| 方法 | 默认实现（`SequencedCollection.java`，JDK 21） | 空集合时 | 不可变实现 |
| --- | --- | --- | --- |
| `SequencedCollection<E> reversed()` | **抽象**，无默认 | — | 返回不可变的反转视图（8.5） |
| `default void addFirst(E e)` | 抛 `UnsupportedOperationException` | — | 抛 UOE |
| `default void addLast(E e)` | 同上 | — | 抛 UOE |
| `default E getFirst()` | `this.iterator().next()` | `NoSuchElementException` | 正常返回首元素 |
| `default E getLast()` | `this.reversed().iterator().next()` | `NoSuchElementException` | 正常返回末元素 |
| `default E removeFirst()` | `var it = iterator(); E e = it.next(); it.remove(); return e;` | `NoSuchElementException`；迭代器不支持 remove 时 UOE | 抛 UOE |
| `default E removeLast()` | 同上，但用 `reversed().iterator()` | 同上 | 抛 UOE |

**SequencedSet<E>**（`extends SequencedCollection<E>, Set<E>`）：只新增一个协变覆写 `SequencedSet<E> reversed()`（抽象），其余 6 个方法继承自 `SequencedCollection`。`equals`/`hashCode` 沿用 `Set` 契约（与顺序无关），所以 `LinkedHashSet` 与它的 `reversed()` 视图 `equals` 为 true。

**SequencedMap<K,V>**（`extends Map<K,V>`，10 个方法：`reversed` + 9 个 default，全部 `@since 21`）：

| 方法 | 默认实现（`SequencedMap.java`） | 空时 | 备注 |
| --- | --- | --- | --- |
| `SequencedMap<K,V> reversed()` | 抽象 | — | — |
| `default Map.Entry<K,V> firstEntry()` | `entrySet().iterator()` 取第一个，包成 `NullableKeyValueHolder` **副本** | 返回 `null`（不抛异常） | 对返回的 Entry 调 `setValue` **不写回** Map |
| `default Map.Entry<K,V> lastEntry()` | `reversed().entrySet().iterator()` 同上 | `null` | 同上 |
| `default Map.Entry<K,V> pollFirstEntry()` | 取首条副本后 `it.remove()` | `null` | — |
| `default Map.Entry<K,V> pollLastEntry()` | 经 `reversed()` 同上 | `null` | — |
| `default V putFirst(K, V)` | 抛 `UnsupportedOperationException` | — | `LinkedHashMap` 覆写为"插入/移动到链表头" |
| `default V putLast(K, V)` | 抛 `UnsupportedOperationException` | — | 同上，链表尾 |
| `default SequencedSet<K> sequencedKeySet()` | 包装 `keySet()`：`getFirst/getLast` 委托 `firstEntry/lastEntry`，`removeFirst/removeLast` 委托 `pollFirstEntry/pollLastEntry`，`add*` 抛 UOE | — | 不改 `keySet()` 的返回类型，是为了源码兼容 |
| `default SequencedCollection<V> sequencedValues()` | 包装 `values()`，同理 | — | — |
| `default SequencedSet<Map.Entry<K,V>> sequencedEntrySet()` | 包装 `entrySet()`，同理 | — | — |

### 8.3 继承关系与"谁是 Sequenced"（类型层实测 + 源码声明）

`SequencedDemo.java`（JDK 21.0.6，8.7 节完整代码）第 6 段用 `instanceof` 判定了 10 个常用实现（下表标"实测"），其余行由 2.1 / 2.2 的 `extends` / `implements` 声明直接推出，并与 Oracle JDK 25 Javadoc 中 `SequencedCollection` 的 "All Known Implementing Classes" 列表一致：

| 实现 | `instanceof SequencedCollection` | `instanceof SequencedMap` | 为什么 |
| --- | --- | --- | --- |
| `ArrayList`（实测）/ `LinkedList`（实测）/ `Vector` / `Stack` / `CopyOnWriteArrayList` | **是** | — | `List extends SequencedCollection`，所有 List 实现都随之 Sequenced |
| `ArrayDeque`（实测）/ `ConcurrentLinkedDeque` / `LinkedBlockingDeque` | **是** | — | `Deque extends Queue, SequencedCollection` |
| `LinkedHashSet`（实测） | **是**（`SequencedSet`） | — | 显式 `implements SequencedSet<E>` |
| `TreeSet`（实测）/ `ConcurrentSkipListSet` | **是**（`SequencedSet`） | — | `NavigableSet → SortedSet → SequencedSet` |
| `HashSet`（实测） | 否 | — | 只 `implements Set` |
| `EnumSet` | 否 | — | `extends AbstractSet`，未实现 `SequencedSet`（尽管它有声明序） |
| `CopyOnWriteArraySet` | 否 | — | 只 `extends AbstractSet` |
| `PriorityQueue`（实测） | 否 | — | 只 `extends AbstractQueue`，堆序不是 encounter order |
| `LinkedHashMap`（实测）/ `TreeMap`（实测）/ `ConcurrentSkipListMap` | — | **是** | `LinkedHashMap implements SequencedMap`；`TreeMap → NavigableMap → SortedMap → SequencedMap` |
| `HashMap`（实测）/ `IdentityHashMap` / `WeakHashMap` / `EnumMap` / `Hashtable` / `ConcurrentHashMap` | — | 否 | 只 `implements Map` / `ConcurrentMap` |

### 8.4 默认实现的行为：`List` 与 `ArrayList` 覆写了什么

`List` 对 7 个方法全部给出基于下标的默认实现（`List.java` 第 795~905 行），把异常类型统一成 `NoSuchElementException`：

```java
// List.java（JDK 21，节选）
default void addFirst(E e)   { this.add(0, e); }
default void addLast(E e)    { this.add(e); }
default E getFirst() { if (this.isEmpty()) throw new NoSuchElementException(); else return this.get(0); }
default E getLast()  { if (this.isEmpty()) throw new NoSuchElementException(); else return this.get(this.size() - 1); }
default E removeFirst() { if (this.isEmpty()) throw new NoSuchElementException(); else return this.remove(0); }
default E removeLast()  { if (this.isEmpty()) throw new NoSuchElementException(); else return this.remove(this.size() - 1); }
default List<E> reversed() { return ReverseOrderListView.of(this, true); }  // we must assume it's modifiable
```

`ArrayList` 再覆写其中 6 个（`ArrayList.java` 第 437~590 行）：`getFirst/getLast` 直接读 `elementData[0]` / `elementData[size-1]`，`removeLast` 用 `fastRemove(es, last)`（**不搬移**，O(1)），`removeFirst` 用 `fastRemove(es, 0)`（搬移全部，O(n)），`addFirst` 仍是 `add(0, element)`（搬移，O(n)），`addLast` 是 `add(element)`（均摊 O(1)）。

| 操作 | `ArrayList` 复杂度 | 说明 |
| --- | --- | --- |
| `getFirst` / `getLast` | O(1) | 直接下标 |
| `addLast` / `removeLast` | 均摊 O(1) / O(1) | 尾部无搬移 |
| `addFirst` / `removeFirst` | O(n) | 需要搬移全部元素（`System.arraycopy`）——**想要 O(1) 的首部操作，用 `ArrayDeque`** |

实测异常类型的差异（`SequencedDemo` 第 2 段）：

```text
getFirst -> java.util.NoSuchElementException
get(0)   -> java.lang.IndexOutOfBoundsException: Index 0 out of bounds for length 0
```

同一个空 `ArrayList`，`getFirst()` 抛 `NoSuchElementException`（`SequencedCollection` 契约：元素不存在），`get(0)` 抛 `IndexOutOfBoundsException`（`List` 契约：下标越界）。写通用代码时若想统一异常类型，用 `getFirst`；想区分"集合为空"和"下标非法"，用 `get`。

### 8.5 `reversed()`：六个实现，全是实时视图

**结论**：JDK 21 中**没有任何实现的 `reversed()` 返回拷贝**——全部是反向的实时视图，修改写透，源的变化对视图可见。`x.reversed().reversed() == x` 对 List/ArrayDeque/LinkedHashSet/LinkedHashMap/TreeMap 成立，**TreeSet 例外**：`descendingSet()` 每次 `return new TreeSet<>(m.descendingMap())`，双重反转得到的是另一个新包装对象（底层同一棵树、`equals` 相等，但 `==` 为 false）。

| 实现 | `reversed()` 的实现 | 源码锚点（JDK 21） | 视图类型 | 可修改性 |
| --- | --- | --- | --- | --- |
| `ArrayList` | 继承 `List` 默认：`ReverseOrderListView.of(this, true)`；因 `ArrayList` 是 `RandomAccess`，返回子类 `ReverseOrderListView.Rand`（实测 `rev instanceof RandomAccess == true`） | `List#reversed`、`ReverseOrderListView#of` | `ReverseOrderListView.Rand` | 可修改，写透 |
| `List.of(...)`（`ImmutableCollections.ListN`） | 继承 `AbstractImmutableList#reversed`：`ReverseOrderListView.of(this, false)`，`modifiable = false` | `ImmutableCollections$AbstractImmutableList#reversed`（第 335 行） | `ReverseOrderListView` | **不可修改**（实测 `addFirst` 抛 UOE） |
| `ArrayDeque` | 继承 `Deque` 默认：`ReverseOrderDequeView.of(this)` | `Deque#reversed`、`ReverseOrderDequeView#of` | `ReverseOrderDequeView` | 可修改，写透 |
| `LinkedHashSet` | 本地类 `ReverseLinkedHashSetView extends AbstractSet implements SequencedSet`，每个方法转发到**相反端**（`addFirst` → `addLast`、`getFirst` → `getLast`…），`reversed()` 返回 `LinkedHashSet.this` | `LinkedHashSet#reversed`（第 306 行） | 本地匿名类 | 可修改，写透 |
| `LinkedHashMap` | `ReversedLinkedHashMapView extends AbstractMap implements SequencedMap`，`firstEntry` ↔ `base.lastEntry`、`putFirst` ↔ `base.putLast`，`reversed()` 返回 `base` | `LinkedHashMap#reversed`（第 1093 行） | `ReversedLinkedHashMapView` | 可修改，写透 |
| `TreeMap` / `TreeSet` | 继承 `NavigableMap` / `NavigableSet` 默认：`return this.descendingMap()` / `this.descendingSet()`；`TreeMap#descendingMap` 返回 JDK 6 就有的 `DescendingSubMap` 实时视图，`TreeSet#descendingSet` 则 `new TreeSet<>(m.descendingMap())`——一个新的 `TreeSet`，底层仍是同一棵树 | `NavigableMap#reversed`、`NavigableSet#reversed`、`TreeMap#descendingMap`、`TreeSet#descendingSet` | `DescendingSubMap` / `TreeSet` | 可修改（受范围限制） |

`ReverseOrderListView#of` 的三行分支说明了"幂等"与"按需选 RandomAccess 子类"两个设计：

```java
// ReverseOrderListView.java（JDK 21）
public static <T> List<T> of(List<T> list, boolean modifiable) {
    if (list instanceof ReverseOrderListView<T> rolv) {
        return rolv.base;                              // 反转的反转 == 原对象
    } else if (list instanceof RandomAccess) {
        return new ReverseOrderListView.Rand<>(list, modifiable);   // 保住 RandomAccess 标记
    } else {
        return new ReverseOrderListView<>(list, modifiable);
    }
}
```

**边界与代价**：

- 视图是"活的"——把 `list.reversed()` 交给别处后原列表再变，视图读到的也变。需要冻结顺序就显式拷贝：`new ArrayList<>(list.reversed())`。
- 视图上 `addFirst` 是**原集合的尾部**：实测 `base=[1,2,3]`，`base.reversed().addFirst(99)` 后 `base == [1, 2, 3, 99]`。
- `TreeMap.reversed()` 是 `descendingMap()`，它的 `putFirst/addFirst` 永远抛 `UnsupportedOperationException`——排序集合的位置由比较器决定，不允许手动放置（`TreeMap#putFirst` 第 320 行、`TreeSet#addFirst` 第 475 行直接 `throw new UnsupportedOperationException()`，实测）。
- `LinkedHashSet.addFirst(e)` 对**已存在**的元素是"移动到首位"而非"不改变"（JEP 431 原文："If the element is already present in the set then it is moved to the appropriate position"），这修复了 `LinkedHashSet` 长期无法重定位元素的缺陷；但 `HashSet` 没有这个方法，想要"把已存在的元素挪到最前"必须换 `LinkedHashSet`。

### 8.6 三个边界：不可变、顺序 ≠ 排序、源码兼容

**不可变集合**：`List.of` 的 `reversed()` 视图同样不可变（实测 `imm.reversed().addFirst(0)` 抛 UOE）；`Collections.unmodifiableSequencedCollection/Set/Map`（`@since 21`）在包装时**保住** `SequencedCollection` 类型——而老的 `Collections.unmodifiableCollection` 返回的是 `Collection`，会丢失 encounter order 类型，这正是 JEP 431 列出的动机之一。

**顺序 ≠ 排序**：`SequencedCollection` 承诺的是 encounter order（元素之间"谁先谁后"的稳定关系），不承诺"按大小排"。`LinkedHashSet` 的顺序是插入序，`TreeSet` 的顺序是比较序——两者都是 Sequenced，但 `TreeSet` 不允许 `addFirst`。反过来，`HashSet` 既无 encounter order 也无排序。面试里"SequencedCollection 是不是 SortedSet 的父接口"的答案是：**不是**，`SortedSet extends SequencedSet`，排序是"更强的顺序承诺"，Sequenced 是"更弱的顺序承诺"。

**源码兼容性**：JEP 431 承认它是**源码不兼容**的改动——新增父接口会改变某些泛型推断的结果（典型是 `var` 与方法参数的类型推断）。例如 `var x = someList.reversed()` 在 21 之前根本不存在，但 `Collections.unmodifiableList(list)` 之类返回类型在推断链上可能因为参数类型多了一个父接口而变化。社区邮件列表（core-libs-dev，2023-05，Remi Forax 发起的讨论）记录了这一风险，Stuart Marks 回应会在 release note 中说明。实操建议：升级到 21 后若编译报泛型类型不匹配，显式写出类型参数即可。

### 8.7 可运行示例：同一套 API 操作四种实现

```java
// SequencedDemo.java —— JDK 21.0.6 编译运行通过（java SequencedDemo.java）
import java.util.*;
import java.util.SequencedCollection;
import java.util.SequencedMap;

public class SequencedDemo {
    public static void main(String[] args) {
        // 1. 同一套 API 操作 List / Deque / SequencedSet / SequencedMap
        List<Integer> list = new ArrayList<>(List.of(2, 3, 4));
        Deque<Integer> deque = new ArrayDeque<>(List.of(2, 3, 4));
        LinkedHashSet<Integer> linkedSet = new LinkedHashSet<>(List.of(2, 3, 4));
        for (SequencedCollection<Integer> c : List.<SequencedCollection<Integer>>of(list, deque, linkedSet)) {
            c.addFirst(1);
            c.addLast(5);
            System.out.println(c.getClass().getSimpleName() + " -> " + c
                    + " first=" + c.getFirst() + " last=" + c.getLast()
                    + " reversed=" + c.reversed());
        }
        SequencedMap<String, Integer> lhm = new LinkedHashMap<>(Map.of("b", 2, "c", 3));
        lhm.putFirst("a", 1);
        lhm.putLast("d", 4);
        System.out.println("LinkedHashMap -> " + lhm + " firstEntry=" + lhm.firstEntry()
                + " lastEntry=" + lhm.lastEntry() + " reversed=" + lhm.reversed());
        System.out.println("pollFirstEntry=" + lhm.pollFirstEntry() + " pollLastEntry=" + lhm.pollLastEntry()
                + " after poll=" + lhm);

        // 2. 空集合的异常类型差异
        List<Integer> empty = new ArrayList<>();
        try { empty.getFirst(); } catch (Exception e) { System.out.println("getFirst -> " + e); }
        try { empty.get(0); }     catch (Exception e) { System.out.println("get(0)   -> " + e); }

        // 3. reversed() 是实时视图
        List<Integer> base = new ArrayList<>(List.of(1, 2, 3));
        List<Integer> rev = base.reversed();
        System.out.println("reversed().reversed() == base ? " + (rev.reversed() == base));
        System.out.println("rev is RandomAccess ? " + (rev instanceof RandomAccess));
        rev.addFirst(99);                        // 视图首 = 原集合尾
        System.out.println("after rev.addFirst(99): base=" + base + " rev=" + rev);
        base.addLast(100);                       // 原集合写入对视图可见
        System.out.println("after base.addLast(100): rev=" + rev);

        // 4. 不可变集合与排序集合的 UnsupportedOperationException
        List<Integer> imm = List.of(1, 2, 3);
        try { imm.reversed().addFirst(0); } catch (Exception e) { System.out.println("imm.reversed().addFirst -> " + e); }
        TreeMap<String, Integer> tm = new TreeMap<>(Map.of("b", 2, "a", 1, "c", 3));
        try { tm.putFirst("z", 26); } catch (Exception e) { System.out.println("tm.putFirst -> " + e); }
        TreeSet<Integer> ts = new TreeSet<>(Set.of(3, 1, 2));
        try { ts.addFirst(0); }   catch (Exception e) { System.out.println("ts.addFirst -> " + e); }
        System.out.println("ts.reversed().getFirst() = " + ts.reversed().getFirst());
    }
}
```

实际输出：

```text
ArrayList -> [1, 2, 3, 4, 5] first=1 last=5 reversed=[5, 4, 3, 2, 1]
ArrayDeque -> [1, 2, 3, 4, 5] first=1 last=5 reversed=[5, 4, 3, 2, 1]
LinkedHashSet -> [1, 2, 3, 4, 5] first=1 last=5 reversed=[5, 4, 3, 2, 1]
LinkedHashMap -> {a=1, c=3, b=2, d=4} firstEntry=a=1 lastEntry=d=4 reversed={d=4, b=2, c=3, a=1}
pollFirstEntry=a=1 pollLastEntry=d=4 after poll={c=3, b=2}
getFirst -> java.util.NoSuchElementException
get(0)   -> java.lang.IndexOutOfBoundsException: Index 0 out of bounds for length 0
reversed().reversed() == base ? true
rev is RandomAccess ? true
after rev.addFirst(99): base=[1, 2, 3, 99] rev=[99, 3, 2, 1]
after base.addLast(100): rev=[100, 99, 3, 2, 1]
imm.reversed().addFirst -> java.lang.UnsupportedOperationException
tm.putFirst -> java.lang.UnsupportedOperationException
ts.addFirst -> java.lang.UnsupportedOperationException
ts.reversed().getFirst() = 3
```

一个值得注意的细节：`new LinkedHashMap<>(Map.of("b", 2, "c", 3))` 的初始顺序是 `c=3, b=2`（而非 `"b", "c"`）——`Map.of` 的迭代顺序在每次 JVM 启动时随机化，依赖它是 bug。

---

## 9. 集合转换速查

### 9.1 转换表

"视图 / 拷贝"决定后续修改是否互相影响；"可变"决定能否 `add/set`。深入分析与坑见 [不可变集合与工具类坑](immutable-collections-and-pitfalls.md)。

| 从 → 到 | 写法 | 视图 / 拷贝 | 允许 null | 可变 | 版本 / 备注 |
| --- | --- | --- | --- | --- | --- |
| 数组 → List | `Arrays.asList(a)` | **视图**：`set` 写透数组，数组元素是 null 也行 | 是 | **不可结构修改**（`add/remove` 抛 UOE） | 1.2；适配器模式（设计模式专题 §6.1） |
| 数组 → List | `List.of(a)` / `List.of(a1, a2)` | 拷贝 | **否**（NPE） | 否 | 9 |
| 数组 → List | `new ArrayList<>(Arrays.asList(a))` | 拷贝 | 是 | 是 | 1.2 |
| List → 数组 | `list.toArray(new T[0])` | 拷贝 | 跟随元素 | — | 1.2；`new T[0]` 是惯用写法，与 `toArray()` "identical in function" |
| List → 数组 | `list.toArray(T[]::new)` | 拷贝 | 跟随元素 | — | **11**（`toArray(IntFunction)`） |
| `int[]` ↔ `List<Integer>` | `Arrays.stream(arr).boxed().toList()` / `list.stream().mapToInt(Integer::intValue).toArray()` | 拷贝 + 装箱 / 拆箱 | 否（`IntStream` 无 null） | — | 8；集合框架没有原始类型集合 |
| List → Set | `new HashSet<>(list)` / `new LinkedHashSet<>(list)` / `new TreeSet<>(list)` | 拷贝 | 是 / 是 / 否 | 是 | 1.2 |
| Set → List | `new ArrayList<>(set)` / `List.copyOf(set)` | 拷贝 | 是 / 否 | 是 / 否 | 10 |
| Map → List | `new ArrayList<>(map.entrySet())` | 浅拷贝（`Entry` 仍是底层节点的视图或副本） | 是 | 是（List 可变；Entry 能否 `setValue` 取决于实现） | 1.2 |
| Map → List | `List.copyOf(map.values())` | 拷贝 | **否**（有 null 值则 NPE） | 否 | 10 |
| List → Map | `Collectors.toMap(k, v)` | 拷贝 | 值不能为 null（`toMap` 对 null 值抛 NPE） | 是（默认 `HashMap`） | 8；**重复键抛 `IllegalStateException`** |
| List → Map | `Collectors.toMap(k, v, mergeFn, LinkedHashMap::new)` | 拷贝 | 值不能为 null | 是 | 8；解决重复键 |
| List → Map | `Collectors.groupingBy(classifier)` / `partitioningBy(predicate)` | 拷贝 | 值不能为 null | 是 | 8 |
| Enumeration → List | `Collections.list(enumeration)` | 拷贝（返回 `ArrayList`） | 是 | 是 | 1.4 |
| Enumeration → Iterator | `enumeration.asIterator()` | **视图**（惰性） | 是 | — | 9 |
| Iterable → Stream | `StreamSupport.stream(iterable.spliterator(), false)` | 视图（惰性） | 是 | — | 8；`Iterable` 没有 `stream()`，只有 `Collection` 才有 |
| Iterator → Stream | `StreamSupport.stream(Spliterators.spliteratorUnknownSize(it, 0), false)` | 视图 | 是 | — | 8 |
| Collection → Stream | `coll.stream()` | 视图 | 是 | — | 8 |
| Stream → List | `.toList()` | 拷贝 | 是 | **否**（`ImmutableCollections$ListN`） | **16** |
| Stream → List | `.collect(Collectors.toList())` | 拷贝 | 是 | 是（`ArrayList`） | 8 |
| Map → Properties | `properties.putAll(map)` | 浅拷贝 | 否 | 是 | 1.2 |

### 9.2 视图 vs 拷贝：可运行示例

```java
// ViewOrCopy.java —— JDK 21.0.6 运行通过（节选，输出见下方）
String[] arr = {"a", "b", "c"};
List<String> asList = Arrays.asList(arr);
asList.set(0, "A");                       // 写透到数组
System.out.println(arr[0]);               // A
// asList.add("d");                       // UnsupportedOperationException
List<String> src = new ArrayList<>(List.of("a", "b"));
List<String> ro = Collections.unmodifiableList(src);
src.add("c");
System.out.println(ro);                   // [a, b, c] —— 只读视图，内容跟着源变
List<Integer> big = new ArrayList<>(List.of(0, 1, 2, 3, 4, 5));
List<Integer> sub = big.subList(1, 4);
sub.set(0, 10);                           // 写透：big = [0, 10, 2, 3, 4, 5]
big.add(99);                              // 源结构性修改
// sub.get(0);                            // ConcurrentModificationException
List<Integer> safe = List.copyOf(big).subList(1, 4);   // 先拷贝再 subList，脱离源
```

实际输出（完整版 `ViewOrCopy.java`）：

```text
--- 1. Arrays.asList：定长视图，set 写透，结构修改不支持 ---
after asList.set(0,"A"): arr[0]=A
asList.add("d")       -> java.lang.UnsupportedOperationException
asList.remove(0)        -> java.lang.UnsupportedOperationException
--- 2. List.of / copyOf：真不可变，连 set 都不行；禁 null ---
List.of.set(0,"A")      -> java.lang.UnsupportedOperationException
List.of(null)             -> java.lang.NullPointerException
List.copyOf(alreadyImmutable) same instance? true
--- 3. Collections.unmodifiableList：只读视图，源可变则内容跟着变 ---
after src.add("c"): unmodifiable=[a, b, c]（视图，内容跟着变）
--- 4. subList：视图，结构修改源后访问抛 ConcurrentModificationException ---
after sub.set(0,10): big=[0, 10, 2, 3, 4, 5]
sub.get(0) after big.add(99) -> java.util.ConcurrentModificationException
--- 5. Stream.toList()（JDK 16）：不可变 List；collect(toList())：可变 ArrayList ---
Stream.toList().add(4)      -> java.lang.UnsupportedOperationException
collect(toList()).add(4)    -> OK
Stream.toList() impl class = java.util.ImmutableCollections$ListN
--- 6. Map 视图：keySet/values/entrySet 写透 ---
after keySet().remove + entry.setValue: {b=20}
m.values().add(3)            -> java.lang.UnsupportedOperationException
```

---

## 10. Collections 工具类全景与 RandomAccess 分派

### 10.1 方法分组表

| 分组 | 方法 | 版本 | 要点 |
| --- | --- | --- | --- |
| 排序 | `sort(list)` / `sort(list, cmp)` | 1.2 | 转发 `list.sort`；底层 TimSort（对象数组的稳定归并排序，契约见 [TreeMap 与排序体系](treemap-and-comparison.md)） |
| 查找 | `binarySearch(list, key[, cmp])` / `max` / `min` / `indexOfSubList` / `lastIndexOfSubList` / `frequency` / `disjoint` | 1.2 / 1.4 / 1.5 | `binarySearch` 要求列表已按同一比较器排序；返回负数时 `-(insertionPoint) - 1` |
| 替换 | `reverse` / `shuffle` / `rotate` / `swap` / `fill` / `copy` / `replaceAll` | 1.2 / 1.4 / 1.5 | 全部**原地**修改；`copy` 要求 `dest.size() >= src.size()`，否则 `IndexOutOfBoundsException` |
| 同步包装 | `synchronizedCollection/List/Set/Map/SortedMap/SortedSet` | 1.2 | 返回 `SynchronizedXxx` 视图，每个方法一把mutex；**迭代仍需手动 `synchronized (c) { ... }`**（装饰器模式，设计模式专题 §5.2） |
| 只读包装 | `unmodifiableCollection/List/Set/Map/SortedMap/SortedSet`（1.2）/ `unmodifiableSequencedCollection/Set/Map`（21） | 1.2 / 21 | 视图；后者保住 `SequencedXxx` 类型 |
| 类型检查包装 | `checkedCollection/List/Set/Map/...` | 1.5 | 为"裸类型 / 泛型擦除"场景提供运行时类型检查，把 `ClassCastException` 的抛出点提前到插入时 |
| 空与单元素 | `emptyList/Set/Map` / `singleton` / `singletonList` / `singletonMap` / `EMPTY_LIST` 等常量 | 1.2 | 不可变、共享实例；`nCopies(n, o)` 返回 n 个引用指向同一对象的不可变列表 |
| 其他 | `nCopies` / `disjoint` / `frequency` / `newSetFromMap(map)` / `asLifoQueue(deque)` / `list(enumeration)` / `reverseOrder()` / `addAll` | 1.2~1.6 | `newSetFromMap` 要求传入**空**的 `Map<E, Boolean>`（否则 `IllegalArgumentException`）；`asLifoQueue` 把 `Deque` 包成 LIFO 栈视图（反转 add/poll 语义但不反转迭代序） |

### 10.2 RandomAccess 分派：逐一核对 JDK 21 源码

**结论**：`Collections` 中**9 个算法**会根据 `instanceof RandomAccess` 与一个小阈值常量在"下标版"与"迭代器版"之间分派。`swap`、`max`、`min`、`sort` 不分派。

| 方法 | 判定（JDK 21 源码） | 阈值常量 | 下标版 | 迭代器版 |
| --- | --- | --- | --- | --- |
| `binarySearch(list, key)` 与 `(list, key, cmp)` | `list instanceof RandomAccess \|\| list.size() < BINARYSEARCH_THRESHOLD` | **5000** | `indexedBinarySearch` | `iteratorBinarySearch` |
| `reverse(list)` | `size < REVERSE_THRESHOLD \|\| list instanceof RandomAccess` | **18** | 两端 `swap` 循环 | `toArray` 后倒序 `set` 回写（`ListIterator`） |
| `shuffle(list, rnd)` | `size < SHUFFLE_THRESHOLD \|\| list instanceof RandomAccess` | **5** | Fisher-Yates，`swap(list, i-1, rnd.nextInt(i))` | 拷到数组、洗数组、`ListIterator.set` 回写 |
| `rotate(list, distance)` | `list instanceof RandomAccess \|\| list.size() < ROTATE_THRESHOLD` | **100** | `rotate1`（下标版） | `rotate2`（`ListIterator` 版） |
| `fill(list, obj)` | `size < FILL_THRESHOLD \|\| list instanceof RandomAccess` | **25** | `set` 循环 | `ListIterator.set` |
| `copy(dest, src)` | `srcSize < COPY_THRESHOLD \|\| (src instanceof RandomAccess && dest instanceof RandomAccess)` | **10** | `dest.set(i, src.get(i))` | 两个 `ListIterator` |
| `replaceAll(list, oldVal, newVal)` | `size < REPLACEALL_THRESHOLD \|\| list instanceof RandomAccess` | **11** | `set` 循环 | `ListIterator.set` |
| `indexOfSubList(source, target)` | `source instanceof RandomAccess && target instanceof RandomAccess`（或 size < 阈值） | **35** | 下标版 | `Iterator` 版 |
| `lastIndexOfSubList` | `source instanceof RandomAccess`（或 size < 阈值） | **35** | 下标版 | `ListIterator` 版 |

```java
// Collections.java（JDK 21，节选）
private static final int BINARYSEARCH_THRESHOLD   = 5000;
private static final int REVERSE_THRESHOLD        =   18;
private static final int SHUFFLE_THRESHOLD        =    5;
private static final int FILL_THRESHOLD           =   25;
private static final int ROTATE_THRESHOLD         =  100;
private static final int COPY_THRESHOLD           =   10;
private static final int REPLACEALL_THRESHOLD     =   11;
private static final int INDEXOFSUBLIST_THRESHOLD =   35;

public static <T> int binarySearch(List<? extends Comparable<? super T>> list, T key) {
    if (list instanceof RandomAccess || list.size()<BINARYSEARCH_THRESHOLD)
        return Collections.indexedBinarySearch(list, key);
    else
        return Collections.iteratorBinarySearch(list, key);
}
```

**机制解读**：阈值的存在是权衡——对很短的链表（如 18 个元素以内的 `reverse`），`toArray` + 回写的两次 O(n) 反而不如直接走 `get(i)`（O(n) 定位 × n/2 次 = O(n²) 但 n 很小）。超过阈值后，`LinkedList` 必须走迭代器版，否则 `reverse(new LinkedList<>(10 万个元素))` 会退化成 O(n²)。`binarySearch` 的阈值高达 5000，是因为 `iteratorBinarySearch` 对链表做"跳过 mid 个元素"仍是 O(n)，总复杂度 O(n)（不是 O(log n)），只有列表很长时才比 `get(mid)` 的 O(n log n) 更划算。

**包装器也分派**：`Collections#unmodifiableList` 在原列表是 `RandomAccess` 时返回 `UnmodifiableRandomAccessList` 子类，否则返回 `UnmodifiableList`——否则"包装一个 ArrayList"会让它丢失随机访问能力，后续算法全部走慢路径。`synchronizedList` / `checkedList` 同理（`Collections.java` 第 1477、1575、2676、2682、2779、3739 行的 `instanceof RandomAccess` 三元分支）。

### 10.3 包装器的局限

| 包装器 | 看起来给你 | 实际没给你 |
| --- | --- | --- |
| `synchronizedList` | "线程安全的 List" | **复合操作不安全**：`if (!list.isEmpty()) list.remove(0)` 两步之间可能被别的线程抢先；迭代期间必须对返回对象手动加锁，否则 `ConcurrentModificationException`。替代品 `CopyOnWriteArrayList`（快照迭代）见 [集合的线程安全](thread-safe-collections-selection.md) |
| `unmodifiableList` | "不可变" | 只是**只读视图**：源变了它也变，源若被别处修改则"不可变"是假的；真不可变用 `List.copyOf` |
| `checkedList` | "类型安全" | 只在插入时检查，读出来仍是擦除后的 `Object`，CAST 由调用方负责；泛型代码中几乎不需要 |
| `newSetFromMap` | "用 Map 造 Set" | 要求 Map 为空且后续**不得再直接操作**该 Map（否则 Set 状态不一致）；常用写法 `Collections.newSetFromMap(new ConcurrentHashMap<>())` 得到并发 Set |

---

## 11. 集合框架里的设计模式

集合框架是 JDK 里设计模式密度最高的区域之一，本节只给"模式 → 位置"的索引，每个模式的机制讲解见 [JDK 标准库中的设计模式巡礼](../../../design-patterns/patterns-in-jdk.md)：

| 模式 | 在集合框架中的位置 | 专题章节 |
| --- | --- | --- |
| 模板方法 | 六个 `AbstractXxx` 骨架类：`AbstractList#indexOf` 基于 `get(int)` 与 `size()`；`AbstractMap#get` 基于 `entrySet()` | §10.1 |
| 迭代器 | `Iterable`/`Iterator` 协议，增强 for 的编译期脱糖；`modCount` fail-fast | §8（机制深挖见本主题 [迭代器与 fail-fast](iterator-fail-fast-and-spliterator.md)） |
| 装饰器 | `Collections.synchronizedXxx` / `unmodifiableXxx` / `checkedXxx` 包装器；`ReverseOrderListView` / `ReverseOrderDequeView`（JDK 21 的反转视图就是装饰器） | §5.2 |
| 适配器 | `Arrays.asList`（数组 → List）、`Collections.list`（Enumeration → List）、`Collections.newSetFromMap`（Map → Set）、`asLifoQueue`（Deque → 栈） | §6.1 |
| 静态工厂 | `List.of` / `Map.of` / `copyOf` / `HashMap.newHashMap`：实现类不公开，返回类型是接口 | §3.2 |
| 策略 | `Comparator`：同一 `TreeMap` 换比较器即换排序策略；`RandomAccess` 标记驱动的算法选择 | §11.1 |
| 组合优于继承 | `HashSet` 组合 `HashMap`、`TreeSet` 组合 `TreeMap`、`SetFromMap` 组合任意 Map——`Set` 从不继承 `Map` | §13（组合） |
| 享元 | `Integer.valueOf` 缓存（`IntegerCache`）直接决定 `HashMap<Integer, …>` 的 key 是否共享对象 | §4 |

---

## 12. 边界与代价：集合框架不解决的事

### 12.1 四个"不解决"

| 问题 | 集合框架的态度 | 你该怎么办 |
| --- | --- | --- |
| **原始类型** | 完全不支持：`List<int>` 不合法，`ArrayList<Integer>` 每个元素装箱 16 B + 引用 4 B | 百万级以下接受装箱；以上用 `int[]`/`long[]`、`BitSet`，或 fastutil / Eclipse Collections / HPPC 等原始类型集合库（见 12.2） |
| **并发** | 除 `java.util.concurrent` 包外，所有实现都不线程安全；`Vector`/`Hashtable` 的方法级同步对复合操作无效 | 并发用 `ConcurrentHashMap` / `CopyOnWriteArrayList` / `BlockingQueue`；或不可变集合 + 引用替换（`volatile List<T>`）；选型见 [集合的线程安全](thread-safe-collections-selection.md) |
| **持久化 / 序列化** | 多数实现 `implements Serializable`，但用的是**自定义 `writeObject` 只写逻辑内容**（`HashMap` 写 capacity/size/键值对、不写桶与链表；`ArrayList` 只写 size 与元素），并非序列化内部结构；即便如此 Java 原生序列化整体仍不如 DTO + JSON/Protobuf 可控 | 用 DTO + JSON / Protobuf，不要依赖 Java 原生序列化的跨版本稳定性 |
| **分布式** | 集合是进程内数据结构；跨进程共享需要 RPC 或内存网格 | Redis / Memcached 做外部存储；本地缓存用 Caffeine（它也不是 `java.util` 集合） |

**边界**：还有一个常被忽视的"不解决"——**大集合的 GC 压力**。一个 1 GB 的 `ArrayList<byte[]>` 在 G1 下是 humongous object 分配，每次扩容触发整表复制；`HashMap` 扩容瞬间新旧两表并存，峰值 1.5 倍。能用 `int[]` + 手动管理就不要用 `ArrayList<Integer>`，能预估大小就预分配（5.2），能分片就不要单个巨型集合。

### 12.2 什么时候换成数组 / EnumMap / BitSet / 原始类型库

| 场景 | 换成 | 收益 | 代价 |
| --- | --- | --- | --- |
| 百万级 `int`/`long` 的存在性判断，值域稠密（如 ID 在 0~10⁷） | `BitSet` | 内存从 56 B/元素降到 1 bit/元素（实测 1M 位 = 0.1 MiB vs `HashSet<Integer>` 54.9 MiB） | 只能存非负整数；稀疏值域用 `BloomFilter` |
| 数值计算（求和、均值、矩阵） | `int[]` / `double[]` 或 `IntStream` | 消除装箱与指针追逐，缓存友好，可向量化 | 失去 `List` 的 API 与泛型 |
| 键是枚举 | `EnumMap` / `EnumSet` | O(1) 数组下标 / 位运算，无哈希计算，内存固定为枚举数 | 键只能是同一枚举类型，不能动态扩展 |
| 键是 `int` / `long`，需要 Map 语义 | fastutil `Int2ObjectOpenHashMap`、Eclipse Collections `IntObjectHashMap`、HPPC | 无装箱，开放寻址，吞吐 2~5 倍（厂商基准，未在本文实测） | 引入第三方依赖；API 与 `java.util` 不兼容 |
| 高性能去重 + 保序 | `LinkedHashSet` → 仍慢时用原始类型库的 `LongLinkedOpenHashSet` | 去掉装箱 | 同上 |

### 12.3 排查思路：集合相关问题怎么查

| 症状 | 第一怀疑 | 证据 / 工具 |
| --- | --- | --- |
| 堆占用远超数据量估算 | `HashMap`/`HashSet` 装箱 + 节点开销（6.4 的 72 B/映射），或预分配过大 | `jmap -histo <pid>` 看 `HashMap$Node`、`Integer` 实例数；JOL 看对象布局 |
| CPU 飙高且 `get`/`contains` 变慢 | 哈希碰撞（劣质 `hashCode`）、或 `LinkedList` 被当随机访问用 | `jstack` 多次采样看热点栈；`HashMap` 桶长度可用调试器或 Arthas 观察 |
| 偶发长尾延迟 | `ArrayList`/`HashMap` 扩容尖刺、`CopyOnWriteArrayList` 写复制 | GC 日志看扩容时的分配峰值；预分配（5.2）或换 `ConcurrentHashMap` |
| `ConcurrentModificationException` | 迭代中结构性修改集合（含 `subList` 源修改、`ArrayList` 的 `forEach` 中 `remove`） | 栈里的 `ArrayList$Itr.checkForComodification`；解法见 [迭代器与 fail-fast](iterator-fail-fast-and-spliterator.md) |
| `UnsupportedOperationException` | `Arrays.asList` / `List.of` / `unmodifiableXxx` / `keySet().add` | 看返回类型：是视图、不可变实现，还是 `SequencedMap` 默认抛 UOE 的 `putFirst` |
| `ClassCastException`（`TreeSet`/`TreeMap`） | 混入不可比较类型，或 `Comparable` 实现抛出 | 异常消息通常是 "cannot be cast to java.lang.Comparable"；为 `TreeMap` 提供 `Comparator` |
| 内存泄漏（缓慢增长） | `HashMap` 用可变键；`WeakHashMap` 的 value 强引用 key；`ThreadLocal` 持有大集合 | 堆转储（`jmap -dump` + MAT）看 GC Roots 路径 |

---

## 13. 高频追问集

**Q1：说说 Java 集合体系。**
期望答案：两大根系——`Collection`（`List`/`Set`/`Queue` → `Deque`）与 `Map`（`SortedMap` → `NavigableMap`、`ConcurrentMap`），互不继承；JDK 21 在 `Collection` 下插入 `SequencedCollection`，`List`/`Deque` 直接继承它，`SortedSet`/`LinkedHashSet` 实现 `SequencedSet`，`SortedMap`/`LinkedHashMap` 实现 `SequencedMap`；六个 `AbstractXxx` 骨架类用模板方法承载通用实现；并发容器在 `java.util.concurrent`。

**Q2：Collection 和 Collections 的区别？**
期望答案：`Collection` 是接口（集合根系顶层），`Collections`是工具类（`sort/binarySearch/sync/unmodifiable/empty/singleton/newSetFromMap`），全部静态方法，不可实例化。顺带能答出 `Collections` 的 9 个算法按 `RandomAccess` 分派（10.2）是加分项。

**Q3：List / Set / Map / Queue 的区别？**
期望答案：`List` 有序可重复可按下标；`Set` 去重无序（`LinkedHashSet` 保插入序、`TreeSet` 排序）；`Queue` FIFO 两端操作，两套方法（抛异常版 / 返回特殊值版），`Deque` 扩展到两端并替代 `Stack`；`Map` 键值映射，不是 `Collection`，通过 `keySet/values/entrySet` 三个视图借用集合能力。

**Q4：为什么 Map 不继承 Collection？**
期望答案：元素模型不同——`Collection` 的方法是"单个元素"，`Map` 的操作单位是映射且键、值、条目三种视图各自才是 `Collection`；`equals/hashCode` 契约不同；若继承则 `for-each` 出来的类型有歧义。代价是 `Map` 没有 `stream()`，要 `entrySet().stream()`（1.3）。

**Q5：ArrayList / LinkedList / Vector 的区别？**
期望答案：`ArrayList` 连续数组、1.5 倍扩容、`get` O(1)、尾部均摊 O(1)；`LinkedList` 双向链表、两端 O(1)、`get` O(n)、每元素 24 B 节点开销，只在两端频繁增删或有 `ListIterator` 时才选；`Vector` 是方法级 `synchronized` 的 `ArrayList`，遗留，新代码不用。源码级扩容与 `fastRemove` 见 [List 深入](arraylist-and-linkedlist.md)。

**Q6：HashMap 和 Hashtable 的区别？**
期望答案：`Hashtable` 1.0 遗留、方法级同步、禁 null 键值、默认容量 11 且扩容 2n+1、不取 2 的幂、无树化；`HashMap` 1.2、不同步、允许一个 null 键与任意 null 值、默认 16 且扩容 2 倍、JDK 8 起桶内树化。并发替代品是 `ConcurrentHashMap` 而非 `Hashtable`。源码见 [HashMap 源码深度](hashmap-source-deep-dive.md)，结论层对比见 [集合的线程安全](thread-safe-collections-selection.md)。

**Q7：哪些集合线程安全？**
期望答案：遗留的 `Vector`/`Stack`/`Hashtable`/`Properties`（方法级同步，复合操作不安全）；`Collections.synchronizedXxx` 包装器（迭代需手动加锁）；`java.util.concurrent` 的 `ConcurrentHashMap`、`CopyOnWriteArrayList/Set`、`ConcurrentLinkedQueue/Deque`、`ConcurrentSkipListMap/Set`、`BlockingQueue` 家族；以及所有不可变集合（`List.of` 等）天然线程安全。其余（`ArrayList`、`LinkedList`、`HashMap`、`TreeMap`、`ArrayDeque`、`PriorityQueue`…）都不安全。选型见 [集合的线程安全](thread-safe-collections-selection.md)。

**Q8：集合框架用了哪些设计模式？**
期望答案：模板方法（`AbstractXxx`）、迭代器（`Iterable/Iterator`）、装饰器（`Collections` 包装器、`ReverseOrderListView`）、适配器（`Arrays.asList`、`newSetFromMap`、`asLifoQueue`）、静态工厂（`List.of`、`HashMap.newHashMap`）、策略（`Comparator`、`RandomAccess` 分派）、组合优于继承（`HashSet` 组合 `HashMap`）。每个模式的讲解见 [JDK 标准库中的设计模式巡礼](../../../design-patterns/patterns-in-jdk.md)。

**Q9：JDK 21 的 Sequenced Collections 是什么？**
期望答案：JEP 431，`SequencedCollection`/`SequencedSet`/`SequencedMap` 三个接口，统一 `addFirst/addLast/removeFirst/removeLast/getFirst/getLast` 与 `reversed()` 视图；retrofit 到既有层次（`List`/`Deque` 直接继承，`SortedSet`/`SortedMap`/`LinkedHashSet`/`LinkedHashMap` 实现之）；`HashSet`/`HashMap`/`PriorityQueue` 不是 Sequenced；`reversed()` 是实时视图不是拷贝；`TreeMap.putFirst`/`TreeSet.addFirst` 抛 UOE；不删除旧方法但有源码兼容风险（第 8 节）。

**Q10：RandomAccess 的作用？**
期望答案：无方法的标记接口，表示 `get(i)` 为 O(1)；`ArrayList`/`Vector`/`CopyOnWriteArrayList` 实现它；`Collections` 的 `binarySearch/reverse/shuffle/rotate/fill/copy/replaceAll/indexOfSubList/lastIndexOfSubList` 据此与阈值常量在"下标版"与"迭代器版"间分派；包装器也据此返回保留标记的子类（10.2）。

**Q11：如何根据场景选集合？**
期望答案：按决策树（6.1）——键值？→ 否则去重？→ 否则顺序（随机访问 / FIFO-LIFO / 优先级）？每步再问并发与不可变；特殊键（枚举 → `EnumMap/EnumSet`，身份 → `IdentityHashMap`，弱引用 → `WeakHashMap`）；百万级原始类型换数组 / `BitSet` / 原始类型库。能说出"什么时候不该用 `LinkedList`"比背 API 更能体现判断力。

**Q12：集合怎么估算初始容量？**
期望答案：`ArrayList(n)` 的 n 就是容量；`HashMap(n)` 的 n 是桶数，装 n 个元素不扩容要传 `(int)(n / 0.75f) + 1`，或 JDK 19 起 `HashMap.newHashMap(n)` 直接按元素数；`ArrayDeque(n)` 分配 n+1 格；`Hashtable(n)` 表长就是 n、扩容 2n+1；`ConcurrentHashMap` 用 `sizeCtl` 记录阈值。预分配只省扩容搬运，不省最终内存，过大反而浪费（5.2）。

---

## 14. 参考资料

- JDK 21 API 文档 · `java.util` 包概览：<https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/package-summary.html>
- JDK 25 API 文档 · `SequencedSet`（含 All Superinterfaces / Implementing Classes）：<https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/SequencedSet.html>
- JEP 431：Sequenced Collections（Stuart Marks，Release 21）：<https://openjdk.org/jeps/431>
- JEP 180：Handle Frequent HashMap Collisions with Balanced Trees（JDK 8）：<https://openjdk.org/jeps/180>
- JSR 400 Annex 2：`SequencedCollection` 规范差异页（标注 "No differences"）：<https://cr.openjdk.org/~iris/se/25/latestSpec/apidiffs/java.base/java/util/SequencedCollection.html>
- Inside Java · Core Libraries 标签页（含 Stuart Marks《Sequenced Collections - Deep Dive with the Expert》2025-04-12）：<https://inside.java/tag/core-libraries/>（dev.java 上的 Sequenced Collections 介绍页在撰写时返回 404，未引用）
- core-libs-dev 邮件列表 · "The introduction of Sequenced collections is not a source compatible change"（2023-05）：<https://mail.openjdk.org/archives/list/core-libs-dev@openjdk.org/message/5AKPPMPFKYAL2XM5EMPAQLIWZCSX3MQR/>
- Oracle JDK 21 Core Libraries 开发者指南（Java Collections Framework 章节）：<https://docs.oracle.com/javase/25/core/java-core-libraries-developer-guide.pdf>
- 本文源码锚点（JDK 21.0.6 `src.zip`，`java.base/java/util/` 除非另注）：`Collection` / `List` / `Set` / `Queue` / `Deque` / `SequencedCollection` / `SequencedSet` / `SequencedMap` / `SortedSet` / `SortedMap` / `NavigableSet` / `NavigableMap` 的 `extends` 声明；`SequencedCollection#getFirst` / `#getLast` / `#removeFirst` / `#removeLast` / `#addFirst` / `#addLast`；`List#getFirst` / `#reversed`；`ArrayList#grow` / `#getFirst` / `#removeLast` / `#ensureCapacity` / `#trimToSize`；`Vector#grow`；`ArrayDeque#grow`（JDK 8：`#calculateSize` / `#doubleCapacity`）；`PriorityQueue#grow`；`HashMap#resize` / `#tableSizeFor` / `#calculateHashMapCapacity` / `#newHashMap`；`Hashtable#rehash`；`concurrent/ConcurrentHashMap#transfer`（`sizeCtl`）；`BitSet#ensureCapacity`；`ReverseOrderListView#of`；`ReverseOrderDequeView#of`；`LinkedHashSet#reversed`；`LinkedHashMap#reversed` / `#putFirst`；`NavigableMap#reversed`；`TreeMap#putFirst`；`TreeSet#addFirst` / `#descendingSet`；`ImmutableCollections$AbstractImmutableList#reversed`；`Collections#binarySearch` / `#reverse` / `#shuffle` / `#rotate` / `#fill` / `#copy` / `#replaceAll` / `#indexOfSubList` / `#lastIndexOfSubList` / `#unmodifiableList`；`jdk/internal/util/ArraysSupport#newLength`
- 本文示例（JDK 21.0.6 编译运行通过，JDK 1.8.0_202 对照运行）：`SequencedDemo.java`（8.7）、`CapacityProbe.java`（5.1~5.2，反射读内部数组长度，需 `--add-opens java.base/java.util=ALL-UNNAMED`）、`ArrayDequeCapacity.java`（5.3，JDK 8 与 21 各跑一次）、`ViewOrCopy.java`（9.2）、`ConvertDemo.java`（9.1）、`HeapProbe.java`（6.4，`-Xms1g -Xmx1g` 堆差值法）
- 兄弟专题：[List 深入：ArrayList 与 LinkedList](arraylist-and-linkedlist.md)、[HashMap 源码深度](hashmap-source-deep-dive.md)、[哈希契约与键设计](hash-contract-and-special-maps.md)、[LinkedHashMap 与 LRU](linkedhashmap-and-lru.md)、[TreeMap 与排序体系](treemap-and-comparison.md)、[不可变集合与工具类坑](immutable-collections-and-pitfalls.md)、[Queue 与 Deque 家族](queue-deque-and-priority-queue.md)、[迭代器与 fail-fast](iterator-fail-fast-and-spliterator.md)、[Set 家族与去重](set-family-and-dedup.md)、[Map 家族](map-family-and-navigation.md)、[集合的线程安全](thread-safe-collections-selection.md)；相邻主题：[并发容器与阻塞队列](../concurrency/concurrent-collections.md)、[JDK 标准库中的设计模式巡礼](../../../design-patterns/patterns-in-jdk.md)

---

## 附：一页速记

**层次**
1. 两大根系：`Iterable → Collection → List/Set/Queue`，`Queue → Deque`；`Map` 独立，不是 `Collection`（元素模型 / equals 契约 / 迭代歧义三个原因）。
2. JDK 21 插入 `SequencedCollection`：`List` 与 `Deque` **直接继承**它；`Set` **不**继承；`SortedSet → SequencedSet` 所以 `TreeSet` 是 Sequenced；`LinkedHashSet`/`LinkedHashMap` 显式实现；`HashSet`/`HashMap`/`PriorityQueue`/`EnumSet`/`CopyOnWriteArraySet` 不是。
3. `RandomAccess` 是性能契约标记；六个 `AbstractXxx` 骨架类是模板方法的地基；`Hashtable` 继承 `Dictionary` 而非 `AbstractMap`。

**容量（JDK 21）**
4. `ArrayList` 懒分配 10、1.5 倍；`Vector` 10、2 倍或 `capacityIncrement`；`ArrayDeque` 17 格、<64 时 +2 翻倍、≥64 时 1.5 倍（JDK 8 是 2 的幂翻倍）；`PriorityQueue` 11、同 `ArrayDeque`；`HashMap` 16、2 倍、0.75；`Hashtable` 11、2n+1；`CHM` 16、2 倍、`sizeCtl`；`BitSet` 64 位 word。
5. `new HashMap<>(n)` 的 n 是桶数，不是元素数；元素数用 `(int)(n/0.75f)+1` 或 JDK 19 的 `HashMap.newHashMap(n)`；预分配只省搬运不省内存。

**选型与代价**
6. 默认 `ArrayList` / `HashMap` / `HashSet` / `ArrayDeque`；去重保序 `LinkedHashSet`；排序 `TreeMap`；栈用 `ArrayDeque` 不用 `Stack`；枚举用 `EnumMap/EnumSet`；并发用 `ConcurrentHashMap` / `CopyOnWrite*`；返回值用 `List.of`。
7. 不该用：`LinkedList` 做随机访问、`Vector/Stack/Hashtable` 任何新代码、`TreeMap` 不需要顺序时、`PriorityQueue` 做有序遍历、`CopyOnWrite*` 写多、`unmodifiableXxx` 当快照。
8. 装箱账：`Integer` 16 B、`HashMap.Node` 32 B、`TreeMap.Entry` 40 B、`LinkedList.Node` 24 B；`HashMap<Integer,Integer>` ≈ 72 B/映射，实测 73.5；`BitSet` 1 bit/元素。

**Sequenced Collections**
9. 7 + 1 + 10 个方法；`List#getFirst` 空集合抛 `NoSuchElementException` 而 `get(0)` 抛 `IndexOutOfBoundsException`；`ArrayList.addFirst/removeFirst` O(n)。
10. `reversed()` 六个实现全是**实时视图**：`ArrayList` 走 `ReverseOrderListView`（保 `RandomAccess`），`List.of` 不可修改，`ArrayDeque` 走 `ReverseOrderDequeView`，`LinkedHashSet/LinkedHashMap` 本地反转视图，`TreeMap/TreeSet` 走 `descendingMap/Set`；`x.reversed().reversed() == x`（TreeSet 例外：返回新包装对象，`equals` 相等但 `==` 不成立）。
11. `TreeMap.putFirst` / `TreeSet.addFirst` 抛 UOE；`LinkedHashSet.addFirst` 对已存在元素是"移动到首位"；顺序 ≠ 排序。

**工具与转换**
12. `Collections` 九个算法按 `RandomAccess` + 阈值（5000/18/5/100/25/10/11/35/35）分派；包装器保留 `RandomAccess` 标记。
13. `Arrays.asList` 定长视图、`List.of` 不可变、`unmodifiableXxx` 只读视图、`subList` 视图、`Stream.toList()` 不可变、`collect(toList())` 可变；`Collectors.toMap` 重复键抛 `IllegalStateException`。
14. 版本线：1.2 框架 → 1.4 `RandomAccess`/`LinkedHashMap` → 5 泛型/`Queue`/j.u.c → 6 `Deque`/`Navigable*` → 8 Stream/树化 → 9 `of` → 10 `copyOf` → 11 `toArray(IntFunction)` → 16 `Stream.toList` → 19 `newHashMap(n)` → 21 Sequenced → 25 最新 LTS。

**一句话**
> 接口回答"是什么"，实现回答"怎么存"，选型就是在"访问模式、顺序、并发、内存"四个维度上回答"我要付哪一种代价"——没有免费的集合，只有你愿意承担的代价。

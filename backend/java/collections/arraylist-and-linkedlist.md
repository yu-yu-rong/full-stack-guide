# List 深入：ArrayList 扩容与源码、LinkedList 链表实现、Vector/Stack 与选型

> 一句话概括：ArrayList 的全部秘密是「一个 `Object[]` + 懒加载的 10 + 1.5 倍扩容 + `System.arraycopy`」，
> LinkedList 的全部秘密是「双向链表 + `node(int)` 二分方向遍历」，而「LinkedList 插入删除快」只在**拿到节点引用或操作两端**时成立——
> 本文用 JDK 21 源码逐行核对扩容算术、`removeIf` 位图、`subList` 视图、JDK 21 `SequencedCollection` 默认方法与 Vector/Stack 的历史包袱，并给出可运行的对比与排查示例。

预计阅读时间：大约 140 分钟

所属主题：[Java 集合常见面试题总结](summary.md)

**版本基线**：以 **JDK 21（LTS）** 源码为主基线（本机 Corretto 21.0.6 的 `src.zip`，路径 `java.base/java/util/…`）；**JDK 8 是集合实现的分水岭**（`replaceAll`/`sort`/`spliterator`/Stream 均在 8 落地），JDK 7/8 行为差异单独注明；JDK 9+ 特性注明引入版本（`List.of` 9、`List.copyOf` 10、`SequencedCollection` 21）；**JDK 25 为当前最新 LTS**（2025-09 发布）。所有源码锚点写成 `类名#方法名`，并标注核对版本；本文涉及 JDK 8 → 21 的差异均已对照本机 JDK 8（1.8.0_202）、11（Corretto 11.0.24）、23（OpenJDK 23.0.2）源码或 OpenJDK GitHub 仓库核实，无法核实的点在文中明确标注。示例代码全部在 JDK 21.0.6 下用 `java Xxx.java` 单文件运行通过（反射读 `elementData` 的示例需要 `--add-opens java.base/java.util=ALL-UNNAMED`）。

---

## 0. 阅读路线

| 读者 | 建议阅读 | 关注点 |
| --- | --- | --- |
| 初级（1 年内） | 1.1、2.1~2.3、3.1~3.3、6.1~6.2、7.1、9 | 默认容量 10、1.5 倍扩容、`get` 为什么 O(1)、LinkedList 怎么找节点、选型表 |
| 中级（1~3 年） | 全部，重点 3.4~3.7、5、6.3~6.6、8.1、10.2 | `arraycopy` 代价、序列化为什么自定义、`removeIf` 位图、`subList` 视图联动、Deque 映射表 |
| 高级（3 年+） | 1.3、5.1、5.4、7.2~7.4、8.2~8.3、10 全部 | `SequencedCollection` 覆写与代价、重入谓词边界、JDK 8 vs 21 的 SubList、性能误区、并发误用的四种结局 |
| 选型/架构 | 1.3、7.5、8、9、10.3、10.5 | 默认 ArrayList 的理由、Vector/Stack 为什么退出、九种 List 实现的选型、扩容峰值内存 |

目录：

1. List 接口回顾：四类操作与版本演进
2. ArrayList 的结构与字段：两个空数组与懒加载
3. 扩容机制（必考）：`grow` 的算术与代价
4. fail-fast 概览：`ArrayList$Itr` 的三个字段
5. ArrayList 的批量操作：removeIf / sort / replaceAll / subList
6. LinkedList：双向链表的源码与真实复杂度
7. ArrayList vs LinkedList（必考、破除误区）
8. Vector 与 Stack：同步的代价与继承的错误
9. List 家族选型表
10. 边界与排查
11. 高频追问集
12. 参考资料

---

## 1. List 接口回顾：四类操作与版本演进

### 1.1 四类操作（Javadoc 原文）

**结论**：`List` 在 `Collection` 之上只多做四件事——按下标定位、带方向的迭代、按元素搜索、区间操作。所有 `List` 实现的差异，本质上都是「这四类操作各自怎么实现」的差异。

| 类别（`List` Javadoc，JDK 21） | 代表方法 | ArrayList | LinkedList |
| --- | --- | --- | --- |
| Positional access（按下标访问） | `get/set/add(int,E)/remove(int)/addAll(int,Collection)` | `elementData[index]`，O(1)；`add/remove` 需搬移 O(n) | `node(index)` 先定位 O(n) |
| ListIterator（带方向的迭代） | `listIterator(int)`/`ListIterator#previous/set/add` | `ListItr extends Itr`，游标是下标 | `ListItr`，游标是节点引用 `next` |
| Search（按元素搜索） | `indexOf/lastIndexOf/contains` | `indexOfRange` 线性扫数组 | 从 `first`/`last` 线性走链 |
| Range view（区间操作） | `subList`，惯用法 `subList(from, to).clear()` | 视图 `ArrayList$SubList`（见 5.4） | 未覆写，继承 `AbstractList$SubList` 视图，每步转发 `root.get(i)` O(n)（见 5.4） |

接口层次、实现地图与 `SequencedCollection` 的接口设计本身归 [集合框架全景](collection-framework-overview.md)，本文不重复。

### 1.2 JDK 8 → 21：加到 List 接口上的东西

| 版本 | 新增能力 | 锚点 / 说明 |
| --- | --- | --- |
| JDK 8 | `replaceAll(UnaryOperator)`、`sort(Comparator)`、`spliterator()` 三个 **default 方法**；Stream API | `List#replaceAll` / `List#sort` 均 `@since 1.8`，默认实现基于 `ListIterator`（见 5.2、5.3） |
| JDK 9 | `List.of(...)` 静态工厂（不可变，`ImmutableCollections.List12/ListN`） | `@since 9`；三层语义（`of`/`copyOf`/`unmodifiable`）归 [不可变集合与工具类坑](immutable-collections-and-pitfalls.md) |
| JDK 10 | `List.copyOf(Collection)` | `@since 10`；Javadoc：若入参已是不可变 List，一般**不**创建拷贝 |
| JDK 21 | `List extends SequencedCollection<E>`（JEP 431）：`getFirst/getLast/addFirst/addLast/removeFirst/removeLast/reversed` 在 `List` 上获得 **default 实现** | 全部 `@since 21`（见 1.3） |

### 1.3 JDK 21 SequencedCollection 在 List / ArrayList / LinkedList 上的默认语义与代价

**结论**：`SequencedCollection` 接口层的 default 方法只有「迭代器取一个」或「抛 `UnsupportedOperationException`」两种兜底；真正有用的是 **`List` 接口对这七个方法的二次 default**（全部基于已有的下标方法），`ArrayList` 又覆写了其中六个，`LinkedList` 则把七个全部覆写成自身早已存在的 O(1) 方法。**代价没有任何魔法**：`ArrayList.addFirst` 仍然是 O(n) 搬移，接口只是给了统一的调用名。

| 方法 | `List` 的 default（JDK 21，`@since 21`） | `ArrayList` 是否覆写 | `LinkedList` | 代价 |
| --- | --- | --- | --- | --- |
| `getFirst()` | `isEmpty() ? throw NoSuchElementException : get(0)` | 覆写：`size == 0` 抛 NSEE，否则 `elementData(0)` | 自身方法（`first.item`） | 均 O(1) |
| `getLast()` | `isEmpty() ? throw : get(size() - 1)` | 覆写：`elementData(size - 1)` | 自身方法（`last.item`） | 均 O(1) |
| `addFirst(e)` | `add(0, e)` | 覆写：仍调 `add(0, element)` | 自身 `linkFirst` | **ArrayList O(n)**，LinkedList O(1) |
| `addLast(e)` | `add(e)` | 覆写：仍调 `add(element)` | 自身 `linkLast` | 均摊 O(1) |
| `removeFirst()` | `isEmpty() ? throw : remove(0)` | 覆写：`fastRemove(es, 0)` | 自身 `unlinkFirst` | **ArrayList O(n)**，LinkedList O(1) |
| `removeLast()` | `isEmpty() ? throw : remove(size() - 1)` | 覆写：`fastRemove(es, last)` | 自身 `unlinkLast` | 均 O(1) |
| `reversed()` | `ReverseOrderListView.of(this, true)` | **不覆写**：返回 `ReverseOrderListView.Rand`（实现 `RandomAccess`） | 覆写：返回 `ReverseOrderLinkedListView`（静态类型仍是 `LinkedList`） | 视图本身 O(1)；`Rand#get(i)` 换算为 `base.get(size-1-i)`，迭代器委托 `base.listIterator(size)` 走 `previous()` |

```java
// JDK 21 java.base/java/util/List.java（节选）：List 对 SequencedCollection 的二次 default
default void addFirst(E e) { this.add(0, e); }                       // L795
default E getFirst() { if (this.isEmpty()) throw new NoSuchElementException(); else return this.get(0); }  // L823
default E removeLast() { if (this.isEmpty()) throw new NoSuchElementException(); else return this.remove(this.size() - 1); }  // L879
default List<E> reversed() { return ReverseOrderListView.of(this, true); }  // L903
// JDK 21 ArrayList.java：覆写只是去掉多余的 isEmpty/get 转发，算术不变
public void addFirst(E element) { add(0, element); }                 // L528 —— 与 default 等价，O(n)
public E removeLast() { int last = size - 1; if (last < 0) throw new NoSuchElementException();
                        E oldValue = (E) elementData[last]; fastRemove(elementData, last); return oldValue; }   // L583（局部变量已内联）
```

**边界/代价**：

- `ArrayList#reversed()` 返回的是**视图**不是拷贝，而且 `reversed().reversed() == 原 list`（`ReverseOrderListView.of` 发现入参已是反向视图时直接返回 `base`）。反向视图的 `addFirst` 映射到原表的 `add(size, e)`（尾插，均摊 O(1)），`addLast` 才是真正的头插 O(n)——需要频繁「往头部插」又想用 ArrayList 时，**`list.reversed().addFirst(e)` 是 JDK 21 给出的零拷贝写法**。
- `getFirst/removeFirst` 在空集合上抛 `NoSuchElementException`，而 `Queue#peek/poll` 返回 `null`——同一份 LinkedList 数据，`getFirst()` 与 `peek()` 对空表的行为不同，别混用。

```java
// 可运行（JDK 21.0.6）：SeqDemo.java 节选与输出
List<Integer> base = new ArrayList<>(List.of(1, 2, 3, 4));
List<Integer> rev = base.reversed();          // [4, 3, 2, 1]，视图
rev.addFirst(0);                              // 视图 addFirst == 原表 addLast → base=[1, 2, 3, 4, 0]
base.reversed().reversed() == base;           // true
rev instanceof RandomAccess;                  // true（Rand 子类）
List<Integer> viaReverse = new ArrayList<Integer>().reversed();
for (int i = 0; i < 5; i++) viaReverse.addFirst(i);   // 每次都是尾插 → viaReverse=[4, 3, 2, 1, 0]
viaReverse.addLast(99);                       // 这一下才是真正的头插
```

**追问：JDK 23 改了什么？** 对照本机 OpenJDK 23.0.2 源码，`ArrayList`/`Vector`/`Stack` 的**实现零变化**，只有 `ArrayList` 类注释把「常数时间操作」列表补上了 `getFirst`、`getLast`、`removeLast`、`reversed`（并写明 `add`、`addLast` 均摊常数）；`LinkedList` 仅多了一个 `@SuppressWarnings("this-escape")`。

---

## 2. ArrayList 的结构与字段：两个空数组与懒加载

### 2.1 三个字段

```java
// JDK 21 java.base/java/util/ArrayList.java
private static final int DEFAULT_CAPACITY = 10;                                   // L118
private static final Object[] EMPTY_ELEMENTDATA = {};                             // L123
private static final Object[] DEFAULTCAPACITY_EMPTY_ELEMENTDATA = {};             // L130
transient Object[] elementData;   // non-private to simplify nested class access   // L138
private int size;                                                                 // L145
```

`modCount` 不在 ArrayList 里，它继承自 `AbstractList`（`protected transient int modCount = 0;`）。`ArrayList` 实现了 `RandomAccess`（L110），`LinkedList` 没有——`Collections.binarySearch` 等工具方法会据此选择下标二分还是迭代器二分。

```mermaid
classDiagram
    class AbstractList~E~ {
        <<abstract>>
        #int modCount
    }
    class List~E~
    class RandomAccess
    class ArrayList~E~ {
        -Object[] elementData
        -int size
        +boolean add(E)
        +void add(int, E)
        +E remove(int)
        +E get(int)
        -Object[] grow(int)
        +void trimToSize()
        +void ensureCapacity(int)
    }
    class ArrayList_SubList~E~ {
        -ArrayList~E~ root
        -SubList~E~ parent
    }
    class ArrayList_Itr {
        +int cursor
        +int lastRet
        +int expectedModCount
    }
    AbstractList~E~ <|-- ArrayList~E~
    List~E~ <|.. AbstractList~E~
    RandomAccess <|.. ArrayList~E~
    ArrayList~E~ +-- ArrayList_SubList~E~ : subList()
    ArrayList~E~ +-- ArrayList_Itr : iterator()
```

### 2.2 两个空数组：`new ArrayList<>()` 与 `new ArrayList<>(0)` 的区别

**结论**：两者 `size` 都是 0、`elementData.length` 都是 0，区别只在**数组对象的身份**——`grow` 用 `elementData == DEFAULTCAPACITY_EMPTY_ELEMENTDATA` 这个引用相等判断来决定「首次 add 时要不要至少给 10」。

| 构造器 | 初始 `elementData` | 首次 `add` 后容量 | 扩容序列（实测，JDK 21.0.6） |
| --- | --- | --- | --- |
| `new ArrayList<>()` | `DEFAULTCAPACITY_EMPTY_ELEMENTDATA` | **10** | 10 → 15 → 22 → 33 → 49 → 73 |
| `new ArrayList<>(0)` | `EMPTY_ELEMENTDATA` | 1 | 1 → 2 → 3 → 4 → 6 → 9 → 13 → 19 → 28 |
| `new ArrayList<>(10)` | `new Object[10]` | 不扩 | 10 → 15 → 22 … |
| `new ArrayList<>(c)`（`c` 是 ArrayList） | **直接复用** `c.toArray()` 返回的数组 | 取决于 `c.size()` | 容量 == `c.size()`（`toArray` 本身就是 `copyOf(elementData, size)`） |
| `new ArrayList<>(c)`（其他 Collection） | `Arrays.copyOf(c.toArray(), size, Object[].class)` | 取决于 `c.size()` | 容量 == `c.size()`；`c` 为空则 `EMPTY_ELEMENTDATA` |

```java
// JDK 21 ArrayList.java：三个构造器
public ArrayList() { this.elementData = DEFAULTCAPACITY_EMPTY_ELEMENTDATA; }                 // L168
public ArrayList(int initialCapacity) {                                                      // L154
    if (initialCapacity > 0) this.elementData = new Object[initialCapacity];
    else if (initialCapacity == 0) this.elementData = EMPTY_ELEMENTDATA;
    else throw new IllegalArgumentException("Illegal Capacity: " + initialCapacity);
}
public ArrayList(Collection<? extends E> c) {                                                // L180
    Object[] a = c.toArray();
    if ((size = a.length) != 0) {
        if (c.getClass() == ArrayList.class) elementData = a;            // 不拷贝，直接接管
        else elementData = Arrays.copyOf(a, size, Object[].class);
    } else elementData = EMPTY_ELEMENTDATA;
}
// grow() 里用「身份」做判断（完整源码见 3.1）：
// if (oldCapacity > 0 || elementData != DEFAULTCAPACITY_EMPTY_ELEMENTDATA) { ... 1.5 倍 ... }
// else return elementData = new Object[Math.max(DEFAULT_CAPACITY, minCapacity)];   // 懒加载的 10 在这里
```

**边界/代价**：

- `new ArrayList<>(hugeList)` 不会继承源 list 的空闲容量——一个容量 15、size 12 的 ArrayList 复制出来容量是 12，不是 15（实测见下方 GrowthDemo 第 1 段）。好处是紧凑，代价是继续 add 立刻触发一次扩容。
- `new ArrayList<>(0)` 不是「优化」：它只是省掉了一次 10 的分配，换来前 5 次 add 每次都扩容（1→2→3→4→6）。只适合「确定几乎不放元素」的场景。
- 负数容量抛 `IllegalArgumentException`，不是 `IndexOutOfBoundsException`。

```java
// 可运行（JDK 21.0.6，需 --add-opens java.base/java.util=ALL-UNNAMED）：GrowthDemo.java 节选与输出
static int cap(ArrayList<?> list) throws Exception {           // 反射读私有数组长度
    Field f = ArrayList.class.getDeclaredField("elementData"); f.setAccessible(true);
    return ((Object[]) f.get(list)).length;
}
// 输出：
// new ArrayList<>()                            size=0 capacity=0
// new ArrayList<>(0)                           size=0 capacity=0
// new ArrayList<>(10)                          size=0 capacity=10
// new ArrayList<>(List.of(1,2,3))              size=3 capacity=3     （ImmutableCollections.ListN，走 copyOf 分支）
// new ArrayList<>(另一个 ArrayList，size=12)   size=12 capacity=12    （源表容量 15，复制后只有 12）
```

### 2.3 懒加载：首次 add 才分配

**机制**：`add(E)` → 私有 `add(e, elementData, size)` → `if (s == elementData.length) elementData = grow()` → `grow(size + 1)`。对默认构造的空表，`oldCapacity == 0 && elementData == DEFAULTCAPACITY_EMPTY_ELEMENTDATA`，走 `new Object[max(10, 1)]`。这就是「默认容量 10」的全部含义：**它是首次 add 时的下限，不是构造时的分配**。

```java
// JDK 21 ArrayList.java
private void add(E e, Object[] elementData, int s) {          // L481
    // This helper method split out from add(E) to keep method bytecode size under 35
    // (the -XX:MaxInlineSize default value), which helps when add(E) is called in a C1-compiled loop.
    if (s == elementData.length) elementData = grow();
    elementData[s] = e;
    size = s + 1;
}
public boolean add(E e) { modCount++; add(e, elementData, size); return true; }   // L494
```

源码注释直接写明了拆出这个私有方法的理由：让 `add(E)` 的字节码小于 35 字节（`-XX:MaxInlineSize` 默认值），便于 C1 编译循环时内联——这是「JIT 内联阈值反过来影响源码结构」的少见例子。

---

## 3. 扩容机制（必考）：`grow` 的算术与代价

### 3.1 `add(E)` 的调用链：JDK 8 vs JDK 21

```mermaid
flowchart TD
    A["add(e)"] --> B["modCount++"]
    B --> C["add(e, elementData, size)"]
    C --> D{"s == elementData.length ?"}
    D -- 否 --> E["elementData[s] = e; size = s+1"]
    D -- 是 --> F["grow() = grow(size + 1)"]
    F --> G{"oldCapacity > 0 或 不是 DEFAULTCAPACITY_EMPTY ?"}
    G -- 否：默认空表首次 add --> H["new Object[max(10, minCapacity)]"]
    G -- 是 --> I["ArraysSupport.newLength(old, min-old, old >> 1)"]
    I --> J["Arrays.copyOf(elementData, newCapacity)"]
    H --> E
    J --> E
```

| 步骤 | JDK 8（1.8.0_202） | JDK 21（21.0.6） |
| --- | --- | --- |
| 入口 | `add(e)` → `ensureCapacityInternal(size + 1)` → `ensureExplicitCapacity(calculateCapacity(elementData, minCapacity))` → `grow(minCapacity)` | `add(e)` → `modCount++` → 私有 `add(e, elementData, size)` → `grow()` = `grow(size + 1)` |
| 10 的下限 | `calculateCapacity`：`elementData == DEFAULTCAPACITY_EMPTY_ELEMENTDATA` 则 `max(10, minCapacity)` | `grow` 内的 `else` 分支：`new Object[max(10, minCapacity)]` |
| 增长公式 | `grow` 内联：`newCapacity = oldCapacity + (oldCapacity >> 1)`；小于 `minCapacity` 则取 `minCapacity`；大于 `MAX_ARRAY_SIZE` 则 `hugeCapacity` | `ArraysSupport.newLength(oldCapacity, minCapacity - oldCapacity, oldCapacity >> 1)` |
| 上限 | `MAX_ARRAY_SIZE = Integer.MAX_VALUE - 8`（ArrayList 自有常量） | `ArraysSupport.SOFT_MAX_ARRAY_LENGTH = Integer.MAX_VALUE - 8`；`hugeLength` 溢出抛 `OutOfMemoryError` |
| 行为 | — | **完全一致**（见 3.3 的 JDK 8/21 对照实测） |

版本归属（已对照 OpenJDK GitHub 各版本源码）：JDK 9/10 把 `grow` 拆成独立的 `newCapacity(int)` + `hugeCapacity`（JDK 10u 源码）；**JDK 13 起改用 `ArraysSupport.newLength`**（JDK 12u 仍是 `newCapacity`，13u 已切换），JDK 17u/21/23 沿用。这是**实现重构而非行为变化**：`newLength` 的算术与 JDK 8 逐项等价。

```java
// JDK 21 jdk/internal/util/ArraysSupport.java
public static final int SOFT_MAX_ARRAY_LENGTH = Integer.MAX_VALUE - 8;                       // L692
public static int newLength(int oldLength, int minGrowth, int prefGrowth) {                   // L735
    int prefLength = oldLength + Math.max(minGrowth, prefGrowth); // might overflow
    if (0 < prefLength && prefLength <= SOFT_MAX_ARRAY_LENGTH) return prefLength;
    else return hugeLength(oldLength, minGrowth);                 // 冷路径单独放，利于内联
}
private static int hugeLength(int oldLength, int minGrowth) {                                 // L749
    int minLength = oldLength + minGrowth;
    if (minLength < 0) throw new OutOfMemoryError("Required array length " + ... + " is too large");   // int 溢出
    return (minLength <= SOFT_MAX_ARRAY_LENGTH) ? SOFT_MAX_ARRAY_LENGTH : minLength;
}
```

把 JDK 21 的调用代入：`minGrowth = minCapacity - oldCapacity`，`prefGrowth = oldCapacity >> 1`，于是 `prefLength = old + max(min - old, old >> 1)`。

- 常规单次 add：`min - old == 1`，`old >> 1 >= 1`（只要 `old >= 2`），所以取 **`old + (old >> 1)` = 1.5 倍向下取整**；
- `addAll` 一次塞进很多：`min - old > old >> 1` 时取 **`min`**（按需精确，不乘 1.5）；
- 超过 `Integer.MAX_VALUE - 8`：退回软上限，除非最小需求本身就超过它。

### 3.2 为什么是 1.5 倍、为什么向下取整

**结论**：1.5 倍是「摊还常数时间」与「空间浪费」之间的折中；向下取整来自 `>> 1` 对奇数的截断，所以序列不是严格的 10→15→22.5，而是 10→15→22→33。

- **摊还分析**：每次 grow 把 `old >> 1` 个空槽「预付」给未来的 add；几何增长保证 n 次 add 的总搬移次数是 O(n)，均摊 O(1)。倍率太小（如 1.1）搬移太频繁，太大（如 2）空闲内存浪费多——Vector 选了 2，ArrayList 选了 1.5。
- **为什么是 `>> 1` 而不是 `/2`**：对非负整数二者等价，移位只是习惯写法；关键在 `int` 截断——`15 >> 1 = 7`，`15 + 7 = 22`。
- **为什么不检查溢出**：`newLength` 用 `prefLength < 0` 判溢出（`old + growth` 超过 `Integer.MAX_VALUE` 会翻负），比 JDK 8 的 `newCapacity - minCapacity < 0` 判法更直白。

### 3.3 完整序列与实测对照

```java
// 可运行：GrowthDemo.java 第 2、3 段（JDK 21.0.6）；Growth8.java 在 JDK 1.8.0_202 下跑出完全相同的结果
// 默认构造器，add 70 次，记录 elementData.length 变化：
容量序列: 0 -> 10 -> 15 -> 22 -> 33 -> 49 -> 73
// new ArrayList<>(0)，add 20 次：
容量序列: 0 -> 1 -> 2 -> 3 -> 4 -> 6 -> 9 -> 13 -> 19 -> 28
```

| 次数 | oldCapacity | `old >> 1` | newCapacity | 空闲槽 |
| --- | --- | --- | --- | --- |
| 第 11 / 16 / 23 / 34 / 50 次 add | 10 / 15 / 22 / 33 / 49 | 5 / 7 / 11 / 16 / 24 | 15 / 22 / 33 / 49 / 73 | 4 / 6 / 10 / 15 / 23 |

`(0)` 版本的序列也值得记：1 → 2（`max(1, 0)`）→ 3 → 4 → 6 → 9 → 13 → 19 → 28，前几次每次 add 都在扩容。

### 3.4 `add(int, e)` / `remove(int)` 的 `System.arraycopy` 代价

```java
// JDK 21 ArrayList.java
public void add(int index, E element) {                                 // L509
    rangeCheckForAdd(index); modCount++;
    final int s; Object[] elementData;
    if ((s = size) == (elementData = this.elementData).length) elementData = grow();
    System.arraycopy(elementData, index, elementData, index + 1, s - index);   // 搬移 s - index 个
    elementData[index] = element; size = s + 1;
}
private void fastRemove(Object[] es, int i) {                           // L719
    modCount++;
    final int newSize;
    if ((newSize = size - 1) > i) System.arraycopy(es, i + 1, es, i, newSize - i);   // 搬移 size - 1 - i 个
    es[size = newSize] = null;                                          // 清槽，帮 GC
}
public E remove(int index) { Objects.checkIndex(index, size); ... fastRemove(es, index); ... }   // L550
```

| 操作 | 搬移元素数 | 何时触发扩容 | 复杂度 |
| --- | --- | --- | --- |
| `add(e)` 尾插 | 0 | `size == elementData.length` | 均摊 O(1) |
| `add(0, e)` 头插 | `size` | 同上 | O(n) |
| `add(i, e)` 中间插 | `size - i` | 同上 | O(n) |
| `remove(i)` | `size - 1 - i` | 不缩容 | O(n) |
| `removeLast()` | 0 | — | O(1) |
| `clear()` | 不搬移，逐槽置 `null`，**容量不变** | — | O(n) |

`System.arraycopy` 是 JVM 内在方法（intrinsic），复制引用的速度接近 `memcpy`，所以常数极小——但这不改变 O(n) 的量级：用 `addFirst` 从空表构建 3 万元素的表，累计搬移约 3 万 × 平均 1.5 万 ≈ 4.5×10⁸ 次引用复制，实测 40 ms 量级（见 7.4 的 `timeHeadInsert`）；而 LinkedList 做同样的事是 0.08 ms。

**`addAll` 按需精确扩容**（实测，JDK 21.0.6）：容量 10、size 10 的表 `addAll(20 个元素)` → `grow(s + numNew)` = `grow(30)` → `newLength(10, 20, 5)` = 30，**不是 15**；随后 `removeIf` 删掉 20 个，容量仍是 30；`trimToSize()` 后回到 10；`ensureCapacity(100)` 直接分配 100。源码锚点 `ArrayList#addAll`（L751）：`if (numNew > elementData.length - size) elementData = grow(s + numNew);` 之后一次 `System.arraycopy(a, 0, elementData, s, numNew)`。

### 3.5 `ensureCapacity` / `trimToSize`

```java
// JDK 21 ArrayList.java
public void ensureCapacity(int minCapacity) {                            // L215
    if (minCapacity > elementData.length
        && !(elementData == DEFAULTCAPACITY_EMPTY_ELEMENTDATA && minCapacity <= DEFAULT_CAPACITY)) {
        modCount++; grow(minCapacity);
    }
}
public void trimToSize() {                                               // L199
    modCount++;
    if (size < elementData.length) elementData = (size == 0) ? EMPTY_ELEMENTDATA : Arrays.copyOf(elementData, size);
}
```

| 方法 | 做什么 | 注意 |
| --- | --- | --- |
| `ensureCapacity(n)` | 保证容量 ≥ n；`n ≤ 10` 时对默认空表**什么都不做** | 只在真正 `grow` 时 `modCount++`；容量已够则不进分支、不加 modCount |
| `trimToSize()` | 容量裁到 `size`；空表回到 `EMPTY_ELEMENTDATA`（丢掉默认 10 的懒加载身份） | **无条件 `modCount++`**，即使没有裁剪；持有旧迭代器会 CME |

**实践**：已知要放 N 个元素（比如从数据库分页拉全量），`new ArrayList<>(N)` 或先 `ensureCapacity(N)` 再循环 add，可省掉 ⌈log₁.₅(N/10)⌉−1 次数组复制。只在「一个大列表一次构建、长期驻留」时值得 `trimToSize()`；高频增删的表裁完立刻又扩，白白多一次复制。

### 3.6 序列化：为什么 `elementData` 是 `transient`

**结论**：`elementData` 声明为 `transient`，由 `writeObject/readObject` 自定义写入——**只写 `size` 和前 `size` 个元素，不写尾部空槽**；反序列化时按 `size` 精确分配数组（容量 == size）。

```java
// JDK 21 ArrayList.java（节选）
private void writeObject(java.io.ObjectOutputStream s) throws java.io.IOException {   // L937
    int expectedModCount = modCount;
    s.defaultWriteObject();          // 写 size 等非 transient 字段
    s.writeInt(size);                // "Write out size as capacity for behavioral compatibility with clone()"
    for (int i = 0; i < size; i++) s.writeObject(elementData[i]);          // 只写前 size 个，不写尾部空槽
    if (modCount != expectedModCount) throw new ConcurrentModificationException();  // 序列化期间被改 → CME
}
private void readObject(java.io.ObjectInputStream s) throws java.io.IOException, ClassNotFoundException {   // L965
    s.defaultReadObject();
    s.readInt(); // ignored —— 读掉写入的 capacity，历史兼容
    if (size > 0) {
        SharedSecrets.getJavaObjectInputStreamAccess().checkArray(s, Object[].class, size);   // 反序列化过滤钩子
        Object[] elements = new Object[size];                 // "like clone(), allocate array based upon size not capacity"
        for (int i = 0; i < size; i++) elements[i] = s.readObject();
        elementData = elements;
    } else if (size == 0) elementData = EMPTY_ELEMENTDATA;
    else throw new java.io.InvalidObjectException("Invalid size: " + size);   // 负数 size：拒绝
}
```

| 设计点 | 收益 | 代价 |
| --- | --- | --- |
| 不序列化 `elementData` | 一个容量 15、size 3 的表只写 3 个元素，而不是 12 个 `null` | 自定义 (read/write)Object 维护成本；跨版本兼容依赖「先写 size 再写元素」的格式 |
| 反序列化按 `size` 分配 | 还原后容量恰好、无空槽 | 继续 add 立刻扩容 |
| 写入前后比对 `modCount` | 序列化过程中被并发修改能被发现 | 只是 best-effort（见第 4 节） |
| `checkArray` | 接入 JDK 9+ 的 ObjectInputFilter（JEP 290 的反序列化过滤） | 恶意流声明超大 `size` 会被过滤器拒绝——这是集合类统一参与的反序列化防御 |

### 3.7 `clone` / `equals` / `hashCode`

```java
// JDK 21 ArrayList.java（节选）
public Object clone() {                                                 // L342
    ArrayList<?> v = (ArrayList<?>) super.clone();                      // 浅拷贝：元素引用共享
    v.elementData = Arrays.copyOf(elementData, size);                   // 数组独立，长度 == size（不是 capacity）
    v.modCount = 0;
    return v;
}
public boolean equals(Object o) {                                       // L598：与任何 List 比较，不限 ArrayList
    if (o == this) return true;
    if (!(o instanceof List)) return false;
    final int expectedModCount = modCount;
    boolean equal = (o.getClass() == ArrayList.class) ? equalsArrayList((ArrayList<?>) o) : equalsRange((List<?>) o, 0, size);
    checkForComodification(expectedModCount);                           // 比较过程中被改 → CME
    return equal;
}
int hashCodeRange(int from, int to) {                                   // L669：List 契约的 31 进制公式
    ... hashCode = 31 * hashCode + (e == null ? 0 : e.hashCode()); ...
}
```

- `clone()` 是**浅拷贝**：两个 list 的数组独立，但元素对象共享；副本容量 == size，`modCount` 归零。
- `equals` 对 `ArrayList` 走 `equalsArrayList` 快路径（直接比两个数组），对其他 `List` 走迭代器逐个比；两者都遵守 `List#equals` 契约，所以 `new ArrayList<>(List.of(1,2)).equals(new LinkedList<>(List.of(1,2)))` 为 `true`。
- `hashCode` 就是 `List` 契约里的 `31` 进制累加公式，`null` 元素记 0——与 `Arrays.hashCode` / `String#hashCode` 同构。

---

## 4. fail-fast 概览：`ArrayList$Itr` 的三个字段

**结论**：`ArrayList` 的迭代器是「下标游标 + 期望 modCount」的轻量对象；fail-fast 的本质是**每次 `next()` 前比对 `modCount != expectedModCount`**，它是 best-effort 的 bug 探测器，不是并发安全机制。

```java
// JDK 21 ArrayList.java
private class Itr implements Iterator<E> {                              // L1035 —— "An optimized version of AbstractList.Itr"
    int cursor;       // index of next element to return
    int lastRet = -1; // index of last element returned; -1 if no such
    int expectedModCount = modCount;                                     // 创建迭代器那一刻的快照
    public boolean hasNext() { return cursor != size; }                  // L1043
    public E next() {                                                    // L1048
        checkForComodification();
        int i = cursor;
        if (i >= size) throw new NoSuchElementException();
        Object[] elementData = ArrayList.this.elementData;
        if (i >= elementData.length) throw new ConcurrentModificationException();   // 并发缩容的兜底
        cursor = i + 1;
        return (E) elementData[lastRet = i];
    }
    public void remove() {                                               // L1060
        if (lastRet < 0) throw new IllegalStateException();              // 连续两次 remove / add 后 remove → ISE
        checkForComodification();
        ArrayList.this.remove(lastRet); cursor = lastRet; lastRet = -1; expectedModCount = modCount;   // 自己改完主动同步快照
    }
    final void checkForComodification() { if (modCount != expectedModCount) throw new ConcurrentModificationException(); }   // L1093
}
private class ListItr extends Itr implements ListIterator<E> { ... }     // L1102：加 previous/set/add
```

| 字段 | 含义 | 哪里改 |
| --- | --- | --- |
| `cursor` | 下一个要返回的下标 | `next()` +1；`remove()` 后回退到 `lastRet` |
| `lastRet` | 上一次返回的下标，`-1` 表示「尚未返回或刚 remove/add 过」 | `next()` 设为 i；`remove()`/`add()` 后置 −1（因此连续两次 `remove()` 抛 `IllegalStateException`） |
| `expectedModCount` | 迭代器创建时（或上次自己修改后）的 `modCount` | 只有 `remove()`/`add()` 后同步为当前 `modCount` |

`hasNext()` 只比较 `cursor != size`，**不检查 modCount**——这就是「删倒数第二个元素不抛 CME」反例的根源（删完后 `cursor == 新 size`，循环直接退出，根本没走到 `next()`）。遍历中修改的所有结局、`ListIterator` 的完整语义、`Spliterator` 与 Stream 的 late-binding 归 [迭代器与 fail-fast](iterator-fail-fast-and-spliterator.md)；设计模式视角（迭代器协议、fail-safe 对照）见 [JDK 标准库中的设计模式巡礼](../../../design-patterns/patterns-in-jdk.md) §8。本文只强调 ArrayList 视角的一个推论：**`forEach` 也走 modCount 检查**（`ArrayList#forEach` L1590：循环条件 `modCount == expectedModCount && i < size`，结束后再比对一次），所以 `list.forEach(x -> list.remove(x))` 必抛 CME，而 `removeIf` 是为遍历中删除设计的正道（见 5.1）。

---

## 5. ArrayList 的批量操作：removeIf / sort / replaceAll / subList

### 5.1 `removeIf`：两趟扫描 + `long[]` 位图

**结论**：`ArrayList#removeIf` 是 O(n) 的两趟算法——第一趟只跑谓词、把「要删」的下标标进位图，第二趟一次性前移存活元素。位图在 **JDK 21 是内联的 `long[]`**（`nBits/setBit/isClear` 三个私有静态方法，源码注释 "A tiny bit set implementation"），**JDK 8 用的是 `java.util.BitSet`**（JDK 10u 已切成 `long[]`，JDK 9 未核实）。

```java
// JDK 21 ArrayList.java
private static long[] nBits(int n) { return new long[((n - 1) >> 6) + 1]; }     // L1728：每 long 存 64 个标记
private static void setBit(long[] bits, int i) { bits[i >> 6] |= 1L << i; }      // L1731
private static boolean isClear(long[] bits, int i) { return (bits[i >> 6] & (1L << i)) == 0; }   // L1734

boolean removeIf(Predicate<? super E> filter, int i, final int end) {             // L1750
    Objects.requireNonNull(filter);
    int expectedModCount = modCount;
    final Object[] es = elementData;
    for (; i < end && !filter.test(elementAt(es, i)); i++) ;      // 第一趟：先跳过开头连续存活段
    if (i < end) {
        final int beg = i;
        final long[] deathRow = nBits(end - beg);
        deathRow[0] = 1L;   // set bit 0 —— 第一个命中的已在上面找到
        for (i = beg + 1; i < end; i++) if (filter.test(elementAt(es, i))) setBit(deathRow, i - beg);
        if (modCount != expectedModCount) throw new ConcurrentModificationException();   // 谓词内写集合 → CME
        modCount++;
        int w = beg;
        for (i = beg; i < end; i++) if (isClear(deathRow, i - beg)) es[w++] = es[i];   // 第二趟：前移存活元素
        shiftTailOverGap(es, w, end);                                       // 尾部置 null，size 更新
        return true;
    } else {
        if (modCount != expectedModCount) throw new ConcurrentModificationException();
        return false;                                                       // 没有命中：不增加 modCount
    }
}
```

| 设计点 | 为什么这样做 | 边界 |
| --- | --- | --- |
| 两趟而非边删边移 | 谓词可以重入「读」集合（`size()`/`get()`）而不会读到被自己搬移到一半的数组 | 谓词内**写**集合 → 第一趟结束比对 `modCount` 抛 CME，但谓词已产生的副作用**不会回滚**（实测见下） |
| `deathRow` 位图 | n 个 boolean 只需 n/8 字节，比 `BitSet` 对象更轻、无额外间接层 | 位图只在 `[beg, end)` 范围，所以 `SubList#removeIf` 可以传 `offset` 复用同一实现 |
| 开头存活段优化 | 常见「大部分保留、少量删除」场景不用分配位图 | 删除集中在开头时无收益 |
| `modCount++` 只在 `i < end` 分支 | 没有元素被删时不算结构修改 | 与之对照，`replaceAll`/`sort` 即使内容不变也 `modCount++` |

```java
// 可运行（JDK 21.0.6）：RemoveIfDemo.java 节选与输出
List<Integer> a = new ArrayList<>(List.of(1, 2, 3, 4, 5, 6));
a.removeIf(x -> { int ignored = a.size(); return x % 2 == 0; });   // 谓词内读 size：OK → [1, 3, 5]
List<Integer> b = new ArrayList<>(List.of(1, 2, 3, 4, 5, 6));
try { b.removeIf(x -> { if (x == 3) b.add(99); return x > 10; }); }  // 谓词内写
catch (ConcurrentModificationException e) { /* CME */ }
// b=[1, 2, 3, 4, 5, 6, 99] —— 99 已经进去了，CME 不回滚副作用
List<Integer> b2 = new ArrayList<>(List.of(1, 2, 3, 4, 5, 6));
try { b2.removeIf(x -> { if (x != null && x == 1) b2.remove(5); return x == null || x % 2 == 0; }); }
catch (ConcurrentModificationException e) { /* CME；尾槽已被置 null，谓词必须防 NPE */ }
// b2=[1, 2, 3, 4, 5] —— 6 真的被删了
List<Integer> c = new ArrayList<>(List.of(1, 2, 3)); Iterator<Integer> it = c.iterator();
c.removeIf(x -> false);            // 没有命中：不增加 modCount
it.next();                         // 1 —— 旧迭代器仍可用，无 CME
```

### 5.2 `sort`：`ArrayList` 覆写 vs `List#sort` 默认实现

**结论**：`List#sort` 的默认实现是「`toArray` → `Arrays.sort` → `ListIterator.set` 逐个写回」，为的是避免在链表上原地排序退化成 O(n² log n)；**`ArrayList` 覆写了 `sort`**，直接对 `elementData` 的 `[0, size)` 调 `Arrays.sort`，省掉一次 O(n) 拷贝和 n 次 `set`。`LinkedList` **没有覆写** `sort`，走的就是默认实现。

```java
// JDK 21 List.java：默认实现（@since 1.8）
default void sort(Comparator<? super E> c) {                             // L507
    Object[] a = this.toArray();
    Arrays.sort(a, (Comparator) c);
    ListIterator<E> i = this.listIterator();
    for (Object e : a) { i.next(); i.set((E) e); }
}
// JDK 21 ArrayList.java：覆写
public void sort(Comparator<? super E> c) {                              // L1802
    final int expectedModCount = modCount;
    Arrays.sort((E[]) elementData, 0, size, c);                          // 不出数组；注意只排 [0, size)
    if (modCount != expectedModCount) throw new ConcurrentModificationException();
    modCount++;                                                           // 排序算结构修改（顺序变了）
}
```

| 维度 | `List#sort` 默认（LinkedList 等使用） | `ArrayList#sort` |
| --- | --- | --- |
| 排序对象 | 拷贝出来的 `Object[]` | 原地 `elementData[0..size)` |
| 写回 | `ListIterator#set` n 次 | 无 |
| 比较器异常时 | 数组已拷贝，原表不变（`i.set` 尚未开始） | `Arrays.sort` 可能已部分交换——**比较器抛异常会留下半排序状态** |
| `modCount` | 由 `ListIterator#set` 路径决定（`set` 不增 modCount） | 显式 `modCount++` |

`Arrays.sort` 对对象数组走 TimSort（稳定、自适应），其契约与违反契约时的 `IllegalArgumentException`（"Comparison method violates its general contract!"）归 [TreeMap 红黑树与排序体系](treemap-and-comparison.md)。`SubList#sort` 没有覆写，走默认实现——所以 `list.subList(a, b).sort(cmp)` 可以做区间排序（实测 `toSort.subList(2, 6).sort(...)` 只排了那一段）。

### 5.3 `replaceAll`

```java
// JDK 21 ArrayList.java
public void replaceAll(UnaryOperator<E> operator) {                      // L1784
    replaceAllRange(operator, 0, size);
    modCount++;   // 源码注释引用 JDK-8203662：讨论是否移除这里的自增
}
private void replaceAllRange(UnaryOperator<E> operator, int i, int end) {   // L1790
    ... for (; modCount == expectedModCount && i < end; i++) es[i] = operator.apply(elementAt(es, i));
    if (modCount != expectedModCount) throw new ConcurrentModificationException();
}
```

`List#replaceAll` 默认实现（`ListIterator` + `set`）与 ArrayList 的数组版行为一致；差别仍是 ArrayList 省了迭代器开销。注意 `replaceAll` 虽然不改 `size`，但源码里显式 `modCount++`（源码注释引用了 `JDK-8203662`，讨论是否移除）——**持有旧迭代器时调用 `replaceAll`，哪怕算子是恒等函数 `x -> x`，旧迭代器也会 CME**（实测见 RemoveIfDemo 第 3 段）。

### 5.4 `subList`：`root`/`parent` 视图与 modCount 联动

**结论**：`subList` 返回的是**视图**（`ArrayList$SubList`），不是拷贝：它持有 `root`（最外层 ArrayList）、`parent`（上一级 SubList，可为 `null`）、`offset`、自己的 `size` 和 `modCount`。任何操作前都比对 `root.modCount != modCount`；通过视图做结构修改后，沿 `parent` 链一路更新 `size` 与 `modCount`。

```mermaid
flowchart LR
    R["root: ArrayList<br/>elementData=[0,100,2,3,999,4,5]<br/>modCount"]
    S["sub = root.subList(1,5)<br/>parent=null offset=1 size=5（inner.add 后）"]
    I["inner = sub.subList(1,3)<br/>parent=sub offset=2 size=3"]
    I -. "root.add(offset+index)" .-> R
    I -. "updateSizeAndModCount(+1)<br/>沿 parent 链：inner → sub" .-> S
    S -. "checkForComodification():<br/>root.modCount != this.modCount" .-> R
```

```java
// JDK 21 ArrayList.java
private static class SubList<E> extends AbstractList<E> implements RandomAccess {   // L1194
    private final ArrayList<E> root;  private final SubList<E> parent;  private final int offset;  private int size;
    public SubList(ArrayList<E> root, int fromIndex, int toIndex) {     // 直接从 root 切
        this.root = root; this.parent = null; this.offset = fromIndex; this.size = toIndex - fromIndex; this.modCount = root.modCount; }
    private SubList(SubList<E> parent, int fromIndex, int toIndex) {    // 从另一个 SubList 再切：共享 root，offset 累加
        this.root = parent.root; this.parent = parent; this.offset = parent.offset + fromIndex; this.size = toIndex - fromIndex; this.modCount = parent.modCount; }
    public E get(int index) { Objects.checkIndex(index, size); checkForComodification(); return root.elementData(offset + index); }   // 直接读 root 的数组
    public void add(int index, E element) { rangeCheckForAdd(index); checkForComodification(); root.add(offset + index, element); updateSizeAndModCount(1); }
    private void checkForComodification() { if (root.modCount != modCount) throw new ConcurrentModificationException(); }   // L1495
    private void updateSizeAndModCount(int sizeChange) {                 // L1500：沿 parent 链向上同步
        SubList<E> slist = this;
        do { slist.size += sizeChange; slist.modCount = root.modCount; slist = slist.parent; } while (slist != null);
    }
}
```

| 操作 | 结果（JDK 21.0.6 实测，SubListDemo） |
| --- | --- |
| `sub.set(0, 100)` | `root` 同步变化：视图写的就是 `root.elementData[offset + i]` |
| `inner.add(999)`（子 subList 插入） | `root` 变为 `[0,100,2,3,999,4,5]`；`sub.size` 4→5、`inner.size` 2→3，两者的 `modCount` 都同步到 `root.modCount` |
| `root.add(-1)` 后 `sub2.get(0)` / `sub2.size()` | **都抛 `ConcurrentModificationException`**：`root.modCount` 已变而 `sub2.modCount` 没变；注意**修改 root 本身不抛异常，异常发生在访问视图时** |
| `root.set(0, x)` 后 `sub3` | 仍可用：`set` 不是结构修改，`modCount` 不变 |
| `root.subList(0, 2).clear()` | 区间删除惯用法：等价于 `root.removeRange(0, 2)` |

**JDK 8 对比**：JDK 8 的 `ArrayList$SubList` 是**非静态内部类**，字段是 `parent`（上一级，类型 `AbstractList`）、`parentOffset`、`offset`、`size`；`checkForComodification` 比的是 `ArrayList.this.modCount`（内部类直接拿到最外层对象，所以同样是比 root）；再切子 subList 时 `new SubList(this, offset, from, to)` 把 `offset` 累加、`parent` 指向上一级；通过视图做结构修改时调用 `parent.add(parentOffset + index, e)` 并 `this.modCount = parent.modCount; this.size++`——「沿链同步」是靠逐级委托**隐式**完成的。JDK 11 起改为静态嵌套类 + 显式 `root`/`parent` + `updateSizeAndModCount` 沿链**显式**同步（本机 JDK 11 源码已与 21 相同）：语义等价，但 `get/set` 直接读 `root.elementData`，少一层委托。

**边界**：`LinkedList` 没有覆写 `subList`，继承的 `AbstractList#subList`（JDK 21）**同样是视图**（`AbstractList$SubList`，也是 `root/parent/offset/size/modCount` 结构，`root.add()` 后访问同样 CME，实测 `java.util.AbstractList$SubList`）；区别只在每个操作都转发 `root.get/add/remove(offset + index)`，在链表上每次都是 O(n)。所以「subList 是视图」对 ArrayList 与 LinkedList 都成立，对 `Arrays.asList(...)` 返回的 `Arrays$ArrayList` 则是**数组的视图**（`set` 写回数组、`add` 抛 UOE），它和 `List.of`/`unmodifiable` 的三层语义归 [不可变集合与工具类坑](immutable-collections-and-pitfalls.md)。

```java
// 可运行（JDK 21.0.6）：SubListDemo.java 节选与输出
List<Integer> root = new ArrayList<>(List.of(0, 1, 2, 3, 4, 5));
List<Integer> sub = root.subList(1, 5); sub.set(0, 100);                  // root=[0, 100, 2, 3, 4, 5]
List<Integer> inner = sub.subList(1, 3); inner.add(999);                  // root=[0,100,2,3,999,4,5]  sub=[100,2,3,999,4]
List<Integer> sub2 = root.subList(0, 3); root.add(-1);                    // 绕过视图改 root
sub2.get(0); sub2.size();                                                 // 都抛 ConcurrentModificationException
List<Integer> toSort = new ArrayList<>(List.of(5, 3, 9, 1, 7, 2, 8));
toSort.subList(2, 6).sort(Comparator.naturalOrder());                     // [5, 3, 1, 2, 7, 9, 8]：只排了 [9,1,7,2]
```

---

## 6. LinkedList：双向链表的源码与真实复杂度

### 6.1 结构：`Node{item, next, prev}` + `first/last/size`

```java
// JDK 21 java.base/java/util/LinkedList.java
public class LinkedList<E> extends AbstractSequentialList<E> implements List<E>, Deque<E>, Cloneable, java.io.Serializable {   // L90
    transient int size = 0;          // L94
    transient Node<E> first;         // L99
    transient Node<E> last;          // L104
    private static class Node<E> {   // L981
        E item; Node<E> next; Node<E> prev;
        Node(Node<E> prev, E element, Node<E> next) { this.item = element; this.next = next; this.prev = prev; }
    }
}
```

```mermaid
classDiagram
    class LinkedList~E~ {
        -int size
        -Node~E~ first
        -Node~E~ last
        +Node~E~ node(int)
        -void linkFirst(E)
        -void linkLast(E)
        -void linkBefore(E, Node)
        -E unlinkFirst(Node)
        -E unlinkLast(Node)
        -E unlink(Node)
    }
    class Node~E~ {
        +E item
        +Node~E~ next
        +Node~E~ prev
    }
    class AbstractSequentialList~E~
    class Deque~E~
    LinkedList~E~ --> Node~E~ : first
    LinkedList~E~ --> Node~E~ : last
    Node~E~ --> Node~E~ : prev
    Node~E~ --> Node~E~ : next
    AbstractSequentialList~E~ <|-- LinkedList~E~
    Deque~E~ <|.. LinkedList~E~
```

`LinkedList` 继承 `AbstractSequentialList`（只能通过迭代器访问元素的 `AbstractList` 变体），同时实现 `List` 与 `Deque`——「List + Deque 双重身份」是它区别于 `ArrayList` 的真正卖点（见 7.5）。它**不实现 `RandomAccess`**。

### 6.2 `node(int)`：二分方向遍历

**结论**：按下标定位一个节点，LinkedList 从**离目标近的一端**开始走——`index < size >> 1` 从 `first` 正向走，否则从 `last` 反向走；最好情况 O(1)（两端），最坏 O(n/2)，平均 O(n)。

```java
// JDK 21 LinkedList.java
Node<E> node(int index) {                                              // L577
    // assert isElementIndex(index);
    if (index < (size >> 1)) {
        Node<E> x = first;
        for (int i = 0; i < index; i++) x = x.next;
        return x;
    } else {
        Node<E> x = last;
        for (int i = size - 1; i > index; i--) x = x.prev;
        return x;
    }
}
```

「二分」只是把遍历范围减半，不会变成 O(log n)：链表没有随机访问，`get(size/2)` 仍要走 `size/2` 步。对 100 万元素的表，`get(500_000)` 要做 50 万次指针解引用——每次都可能是缓存未命中。

### 6.3 `linkFirst` / `linkLast` / `linkBefore` / `unlink`

```java
// JDK 21 LinkedList.java
private void linkFirst(E e) {                                          // L136
    final Node<E> f = first;
    final Node<E> newNode = new Node<>(null, e, f);
    first = newNode;
    if (f == null) last = newNode; else f.prev = newNode;              // 空表：同时修 last
    size++; modCount++;
}
void linkLast(E e) {                                                   // L151：与 linkFirst 完全对称（l = last; new Node<>(l, e, null); l == null ? first = newNode : l.next = newNode）
    final Node<E> l = last; final Node<E> newNode = new Node<>(l, e, null); last = newNode;
    if (l == null) first = newNode; else l.next = newNode;
    size++; modCount++;
}
void linkBefore(E e, Node<E> succ) {                                   // L166：插在非空节点 succ 之前
    final Node<E> pred = succ.prev;
    final Node<E> newNode = new Node<>(pred, e, succ);
    succ.prev = newNode;
    if (pred == null) first = newNode; else pred.next = newNode;
    size++; modCount++;
}
E unlink(Node<E> x) {                                                  // L220：摘掉任意节点，O(1)
    final E element = x.item; final Node<E> next = x.next; final Node<E> prev = x.prev;
    if (prev == null) first = next; else { prev.next = next; x.prev = null; }
    if (next == null) last = prev; else { next.prev = prev; x.next = null; }
    x.item = null;                                                     // help GC
    size--; modCount++;
    return element;
}
private E unlinkFirst(Node<E> f) { ... f.item = null; f.next = null; // help GC ... }   // L182
private E unlinkLast(Node<E> l)  { ... l.item = null; l.prev = null; ... }               // L201
```

```mermaid
sequenceDiagram
    participant L as LinkedList
    participant N as newNode
    participant P as pred
    participant S as succ
    L->>N: new Node(pred, e, succ)
    L->>S: succ.prev = newNode
    alt pred == null
        L->>L: first = newNode
    else pred != null
        L->>P: pred.next = newNode
    end
    L->>L: size++, modCount++
```

四个 `unlink` 变体都把被摘节点的 `item`/`next`/`prev` 置 `null`（注释 "help GC"）：链表被长期持有但节点已删时，不让无关节点通过 `prev/next` 互相引用而延迟回收。

### 6.4 作为 List：`add/get/set/remove` 的真实复杂度

```java
// JDK 21 LinkedList.java
public boolean add(E e) { linkLast(e); return true; }                  // L348：尾插 O(1)
public void add(int index, E element) {                                // L517
    checkPositionIndex(index);
    if (index == size) linkLast(element);                              // 尾插特殊处理，不调 node()
    else linkBefore(element, node(index));                             // 先 O(n) 定位，再 O(1) 链接
}
public E get(int index) { checkElementIndex(index); return node(index).item; }          // L486：O(n)
public E set(int index, E element) { ... Node<E> x = node(index); ... }                   // L500：O(n)
public E remove(int index) { checkElementIndex(index); return unlink(node(index)); }      // L535：定位 O(n) + unlink O(1)
public boolean remove(Object o) { /* 从 first 线性找，o.equals(x.item) 命中则 unlink */ }  // L366：O(n)
```

| 操作 | 定位成本 | 链接/摘除成本 | 总复杂度 | 与 ArrayList 对比 |
| --- | --- | --- | --- | --- |
| `add(e)` | 0（直接 `last`） | O(1) | O(1) | ArrayList 均摊 O(1)，但有复制峰值 |
| `add(0, e)` / `addFirst` | 0 | O(1) | O(1) | ArrayList O(n) |
| `add(i, e)` | `node(i)` O(n) | O(1) | **O(n)** | ArrayList O(n)（搬移） |
| `get(i)` / `set(i)` | O(n) | — | **O(n)** | ArrayList O(1) |
| `remove(i)` | O(n) | O(1) | **O(n)** | ArrayList O(n) |
| `remove(Object)` | O(n) 找 | O(1) | O(n) | ArrayList O(n) 找 + O(n) 搬 |

**结论**：「LinkedList 插入删除 O(1)」只对**链接/摘除本身**成立；一旦涉及按值或按下标定位，总成本仍是 O(n)。唯一的例外是已经持有节点引用——对外表现为「持有 `ListIterator`」（见 6.6）。

### 6.5 作为 Deque：`peek/poll/offer/push/pop` 的映射表

```java
// JDK 21 LinkedList.java
public E peek()       { final Node<E> f = first; return (f == null) ? null : f.item; }   // L661
public E poll()       { final Node<E> f = first; return (f == null) ? null : unlinkFirst(f); }   // L683
public boolean offer(E e) { return add(e); }                                            // L706
public void push(E e) { addFirst(e); }                                                  // L796
public E pop()        { return removeFirst(); }                                         // L811
public boolean removeFirstOccurrence(Object o) { return remove(o); }                    // L824
public boolean removeLastOccurrence(Object o) { /* 从 last 反向找 */ }                   // L837
```

| `Deque`/`Queue` 方法 | 空表行为 | LinkedList 实际调用 | 版本 |
| --- | --- | --- | --- |
| `peekFirst()` / `peek()` | 返回 `null` | `first.item` | 1.6 / 1.5 |
| `pollFirst()` / `poll()` | 返回 `null` | `unlinkFirst(first)` | 1.6 / 1.5 |
| `getFirst()` / `element()` | 抛 `NoSuchElementException` | `first.item` | 1.2 / 1.5 |
| `removeFirst()` / `remove()` | 抛 `NoSuchElementException` | `unlinkFirst(first)` | 1.2 / 1.5 |
| `offerFirst(e)` / `push(e)` / `addFirst(e)` | — | `linkFirst` | 1.6 / 1.6 / 1.2 |
| `offerLast(e)` / `offer(e)` / `add(e)` / `addLast(e)` | — | `linkLast` | 1.6 / 1.5 / 1.2 / 1.2 |
| `peekLast()` / `pollLast()` | 返回 `null` | `last.item` / `unlinkLast(last)` | 1.6 |
| `getLast()` / `removeLast()` | 抛 `NoSuchElementException` | `last.item` / `unlinkLast(last)` | 1.2 |
| `pop()` | 抛 `NoSuchElementException` | `removeFirst()` | 1.6 |

注意 `push/pop` 操作的是**头部**（`addFirst`/`removeFirst`），JDK 1.6 为实现 `Deque` 而加；而 `Stack` 的 `push/pop` 操作的是 `Vector` 的**尾部**（`addElement`/`removeElementAt(size-1)`）——两者都叫 push/pop，方向相反但语义一致（都从同一端进出）。`ArrayDeque` 与 `PriorityQueue` 的深入归 [Queue 与 Deque 家族](queue-deque-and-priority-queue.md)。

### 6.6 `ListIterator` 与 `descendingIterator`：已知位置 O(1) 插入

```java
// JDK 21 LinkedList.java
private class ListItr implements ListIterator<E> {                     // L882
    private Node<E> lastReturned; private Node<E> next; private int nextIndex; private int expectedModCount = modCount;
    ListItr(int index) { next = (index == size) ? null : node(index); nextIndex = index; }   // 构造时定位一次 O(n)
    public void add(E e) {                                             // L953：在 next 之前插入，O(1)
        checkForComodification(); lastReturned = null;
        if (next == null) linkLast(e); else linkBefore(e, next);
        nextIndex++; expectedModCount++;
    }
    public void remove() { ... unlink(lastReturned); ... expectedModCount++; }   // L931：O(1)
}
public Iterator<E> descendingIterator() { return new DescendingIterator(); }   // L996
private class DescendingIterator implements Iterator<E> {               // L1003："Adapter to provide descending iterators via ListItr.previous"
    private final ListItr itr = new ListItr(size());
    public boolean hasNext() { return itr.hasPrevious(); }
    public E next() { return itr.previous(); }
    public void remove() { itr.remove(); }
}
```

**机制**：`ListItr` 的游标是**节点引用 `next`**，不是下标——所以 `add/remove/set` 都是 O(1)，不经过 `node(int)`。这是 LinkedList 唯一能在「中间」做到 O(1) 插入删除的途径。`listIterator(i)` 本身要 `node(i)` 定位一次 O(n)，之后连续操作都是 O(1)。`ArrayList#ListItr` 的 `add` 则是 `ArrayList.this.add(i, e)` → O(n) 搬移（实测 2000 次中部插入：ArrayList 24 ms vs LinkedList 0.25 ms，见 7.4）。

`descendingIterator` 是适配器：把 `ListItr(size())` 的 `previous()` 包装成 `next()`，JDK 21 的 `descendingIterator()` 在 `reversed()` 视图上则直接由 `ReverseOrderLinkedListView` 转发。

### 6.7 序列化：先写 `size` 再逐个写元素

```java
// JDK 21 LinkedList.java
private void writeObject(java.io.ObjectOutputStream s) throws java.io.IOException {   // L1134
    s.defaultWriteObject();
    s.writeInt(size);                                                 // 先写 size（readObject 需要它来循环）
    for (Node<E> x = first; x != null; x = x.next) s.writeObject(x.item);   // 逐个写 item，不写节点结构
}
private void readObject(java.io.ObjectInputStream s) throws java.io.IOException, ClassNotFoundException {   // L1153
    s.defaultReadObject();
    int size = s.readInt();
    for (int i = 0; i < size; i++) linkLast((E) s.readObject());      // 逐个尾插重建链表
}
```

`first/last/size` 都是 `transient`，流里只有元素序列——与 ArrayList 一样，**序列化格式只含逻辑内容，不含实现结构**。差别是 `readObject` 要做 n 次 `linkLast`（O(n)），ArrayList 则是一次 `new Object[size]` + n 次赋值。

### 6.8 内存估算：每个节点约 24 / 40 字节（理论估算，未用 JOL 实测）

| 项 | 压缩指针（`-XX:+UseCompressedOops`，堆 < 32 GB 默认开） | 非压缩指针 |
| --- | --- | --- |
| 对象头（mark word + class pointer） | 8 + 4 = 12 字节 | 8 + 8 = 16 字节 |
| `item` / `next` / `prev` 三个引用 | 3 × 4 = 12 字节 | 3 × 8 = 24 字节 |
| 对齐到 8 字节 | 24 字节（已对齐） | 40 字节（已对齐） |
| **每个元素的额外开销** | **≈ 24 字节** | **≈ 40 字节** |

对照 ArrayList：`Object[]` 头 12 + 长度 4 = 16 字节，之后每个槽 4 字节（压缩指针），加上 1.5 倍扩容带来的空闲，**每元素约 4~6 字节**。所以同样 100 万个引用，ArrayList 的数组约 4~6 MB，LinkedList 的节点约 24 MB（再加 `LinkedList` 对象本身的 3 个字段）——**约 4~6 倍**，这还不算 100 万个独立对象对 GC 的压力（见 7.3）。以上为基于 HotSpot 对象布局的理论计算，**未用 JOL（Java Object Layout）实测**，不同 JVM/GC 与 `-XX:ObjectAlignmentInBytes` 设置会有差异。

---

## 7. ArrayList vs LinkedList（必考、破除误区）

### 7.1 复杂度对比表

| 操作 | ArrayList | LinkedList | 备注 |
| --- | --- | --- | --- |
| `get(i)` / `set(i)` | **O(1)** | O(n)（二分方向，平均 n/4 步） | ArrayList 实现 `RandomAccess` |
| `add(e)` 尾插 | 均摊 O(1) | **O(1)** | ArrayList 扩容那一次 O(n) |
| `add(0, e)` / `removeFirst` | O(n) | **O(1)** | 唯一 LinkedList 稳赢的「按下标」操作 |
| `add(i, e)` / `remove(i)` | O(n)（搬移） | O(n)（定位） | 量级相同；常数 ArrayList 更小（`arraycopy` vs 指针跳转） |
| `remove(Object)` | O(n) | O(n) | 都要先找 |
| `contains` / `indexOf` | O(n) | O(n) | — |
| 迭代器 `add/remove` | O(n)/次 | **O(1)/次** | 持有迭代器时 LinkedList 的真正优势 |
| 内存 / 元素 | 约 4~6 字节（压缩指针） | 约 24 字节（压缩指针） | 理论估算，见 6.8 |
| 缓存局部性 | 连续数组，预取友好 | 节点分散分配，指针追逐 | 实测遍历差距被低估，见 7.4 |

### 7.2 「LinkedList 插入删除快」的成立条件

**结论**：这句话只在「**已经拿到节点引用**」或「**操作两端**」时成立。按索引的 `add(i, e)` / `remove(i)` 要先 `node(i)`，定位成本 O(n) 把 O(1) 的链接抵消掉；按值的 `remove(Object)` 更是两次 O(n)。面试里把这句话原样说出来，等于把 LinkedList 的唯一卖点说没了。

| 说法 | 成立条件 | 什么时候不成立 |
| --- | --- | --- |
| 「LinkedList 插入 O(1)」 | `addFirst/addLast`、或持有 `ListIterator` 时的 `add` | `add(i, e)`：先 `node(i)` O(n) |
| 「LinkedList 删除 O(1)」 | `removeFirst/removeLast`、或 `ListIterator#remove` | `remove(i)` / `remove(Object)`：定位 O(n) |
| 「ArrayList 插入慢」 | 只在中间/头部插时成立 | 尾插均摊 O(1)，且常数比 LinkedList 小（无节点分配） |
| 「LinkedList 省 CPU，ArrayList 省内存」 | 两端操作密集时前半句成立 | 通用场景下 ArrayList 两样都省 |

### 7.3 CPU 缓存局部性与 GC 压力

- **局部性**：`ArrayList` 的引用在一段连续内存里，CPU 缓存行（通常 64 字节）一次装载 16 个引用，硬件预取器线性预测；`LinkedList` 每访问一个元素要解引用一个 `Node`，节点在堆里的地址取决于分配历史——年轻代里连续分配的节点尚可，经过几轮 GC 晋升到老年代后碎片化，遍历变成随机的缓存未命中序列。
- **分配与 GC**：LinkedList 每次 `add` 分配一个 24 字节对象，100 万次 add 就是 100 万个短命对象，增加 young GC 的扫描负担与晋升压力；ArrayList 100 万次 add 只分配约 30 个数组（10 → 15 → … → 1215490，每次 1.5 倍）。
- **`ArrayList` 的代价**：扩容瞬间需要同时持有新旧两个数组（见 10.3）；中间插删要搬移；`System.arraycopy` 对引用数组还要处理写屏障（G1 等分代 GC 下卡表/记忆集更新），但仍是内存带宽级别的常数。

### 7.4 可运行对比（示意基准，非 JMH）

```java
// PerfDemo.java（JDK 21.0.6 下 java -Xmx2g PerfDemo.java）：固定种子 42，预热 2 轮，取 5 轮中位数
int[] idx = new int[GET_N];                     // GET_BASE = 100_000, GET_N = 10_000
Random rnd = new Random(42);
for (int i = 0; i < GET_N; i++) idx[i] = rnd.nextInt(GET_BASE);
Supplier<List<Integer>>[] mks = new Supplier[]{ArrayList::new, LinkedList::new};
for (int round = 0; round < WARMUP + MEASURE; round++) {        // 2 + 5
    for (int impl = 0; impl < 2; impl++) {
        List<Integer> big = build(mks[impl], 1_000_000);          // 尾插 + 遍历
        r[1] = timeIterate(big);                                  // for-each 求和
        r[2] = timeRandomGet(build(mks[impl], GET_BASE), idx);    // l.get(idx[k]) 累加
        r[5] = timeMidInsert(mks[impl], 200_000, 2_000);          // listIterator(100_000) 后 it.add 2000 次
        r[3] = timeHeadInsert(mks[impl], 30_000);                 // addFirst 30000 次
        r[4] = timeDrainFirst(mks[impl], 30_000);                 // while (!isEmpty()) removeFirst()
        ...
    }
}
```

| 操作（中位数，ms） | ArrayList | LinkedList | 结论（按数量级） |
| --- | --- | --- | --- |
| 尾插 `add(e)` × 100 万 | 5.82 | 9.12 | ArrayList 略快（无节点分配） |
| 遍历求和 for-each × 100 万 | 2.93 | 3.38 | 本例相近——节点是连续分配的，局部性惩罚被低估 |
| 随机 `get(i)` × 1 万（表长 10 万） | **0.46** | **493.28** | **三个数量级**，LinkedList 每次 get 平均跳 2.5 万个节点 |
| 头插 `addFirst(e)` × 3 万 | 40.26 | **0.08** | LinkedList 快约 500 倍 |
| 头部清空 `removeFirst()` × 3 万 | 39.40 | **0.07** | 同上 |
| `ListIterator` 中部插入 × 2000（表长 20 万） | 24.16 | **0.25** | 约 100 倍，ArrayList 每次插要搬移约 10 万元素 |

**怎么读这张表**：

1. 这是**示意**而非 JMH 基准：单文件运行、无 JIT 预热控制、无 Blackhole（用静态 `sink` 防死代码消除）、本机 Apple Silicon / Corretto 21.0.6。数值会随机器漂移，**只按数量级解读**。
2. 遍历差距只有 1.1 倍，是因为节点刚分配、在年轻代里基本连续；真实业务中链表经过多轮 GC 后碎片化，差距会拉大。反过来也说明：**在「只遍历」的微基准里，LinkedList 没有想象中那么慢**——它真正慢的是随机访问。
3. 随机访问的 1000 倍差距是结构性的（O(1) vs O(n/2)），不会因为机器变快而消失。
4. 头插/头删的 500 倍差距同样是结构性的（O(n) 搬移 vs O(1)）——这就是「大量两端操作时考虑 LinkedList 或 `ArrayDeque`」的量化依据。

### 7.5 选型结论

| 场景 | 选择 | 理由 |
| --- | --- | --- |
| 默认 / 不确定 | **`ArrayList`** | 随机访问 O(1)、内存最省、缓存友好、尾插均摊 O(1)；JDK 自己的 `List` 默认实现 |
| 需要大量两端操作（队列/栈/双端队列） | `ArrayDeque`（首选）/ `LinkedList`（需要 List 接口时） | `ArrayDeque` 循环数组两端 O(1) 且无节点分配，见 [Queue 与 Deque 家族](queue-deque-and-priority-queue.md) |
| 需要在迭代中频繁插入/删除、且遍历顺序确定 | `LinkedList` + `ListIterator#add/remove` | 唯一 O(1) 中间插删的 List；但要确认定位成本已通过顺序遍历摊掉 |
| 读多写极少的并发场景 | `CopyOnWriteArrayList` | 见 8.4 |
| 固定数据、防修改 | `List.of` / `List.copyOf` | 见 [不可变集合与工具类坑](immutable-collections-and-pitfalls.md) |

**什么时候不该用 ArrayList**：头插/头删占比高的队列型用法（用 `ArrayDeque`）；元素量级巨大且中间插删极频繁（考虑 `TreeList` 类结构或改用 `Map`）；需要在遍历中 O(1) 删除大量元素且无法用 `removeIf` 一次表达。**什么时候不该用 LinkedList**：任何需要 `get(i)` 的场合；内存敏感（4~6 倍开销）；以及「只是听说链表插入快」——这不是理由。

---

## 8. Vector 与 Stack：同步的代价与继承的错误

### 8.1 Vector：方法级 `synchronized`、`capacityIncrement`、2 倍扩容、`Enumeration`

**结论**：`Vector` 是 JDK 1.0 的「线程安全 ArrayList」雏形——**每个公开方法都加 `synchronized`**（锁住 `this`），扩容默认翻倍（或按 `capacityIncrement`），并保留了 JDK 1.0 的 `Enumeration` 遍历接口。JDK 1.2 集合框架改造后它实现 `List`，但 Javadoc 直言「不需要线程安全时推荐用 ArrayList」。

```java
// JDK 21 java.base/java/util/Vector.java（类注释，L80~82）
// Unlike the new collection implementations, Vector is synchronized. If a thread-safe
// implementation is not needed, it is recommended to use ArrayList in place of Vector.

protected int capacityIncrement;                                       // L125：<= 0 表示"翻倍"
public Vector() { this(10); }                                          // L167
public Vector(int initialCapacity) { this(initialCapacity, 0); }       // L158
private Object[] grow(int minCapacity) {                               // L256
    int oldCapacity = elementData.length;
    int newCapacity = ArraysSupport.newLength(oldCapacity, minCapacity - oldCapacity,
            capacityIncrement > 0 ? capacityIncrement : oldCapacity /* preferred growth */);
    return elementData = Arrays.copyOf(elementData, newCapacity);
}
public synchronized void addElement(E obj) { modCount++; add(obj, elementData, elementCount); }   // L615
public synchronized Iterator<E> iterator() { return new Itr(); }      // L1228
public Enumeration<E> elements() { ... }                               // L330
```

| 维度 | ArrayList | Vector |
| --- | --- | --- |
| 线程安全 | 否 | 方法级 `synchronized`（单个方法原子，**复合操作不原子**） |
| 默认容量 | 10（懒加载） | 10（构造即分配 `new Object[10]`） |
| 扩容 | 1.5 倍（`old >> 1`） | `capacityIncrement > 0` ? 加 `capacityIncrement` : **翻倍**（`old`） |
| 增长可配置 | 否 | 是（`Vector(int initialCapacity, int capacityIncrement)`） |
| 遍历接口 | `Iterator` | `Iterator` + JDK 1.0 的 `Enumeration`（`elements()`） |
| 元素计数字段 | `size` | `elementCount`（JDK 1.0 命名） |
| 推荐度 | 默认 | 仅遗留代码 |

```java
// 可运行（JDK 21.0.6，需 --add-opens）：VectorDemo.java 输出
new Vector<>()          初始 10，增量 0  : 10 -> 20 -> 40 -> 80        // 翻倍
new Vector<>(10, 5)     初始 10，增量 5  : 10 -> 15 -> 20 -> 25        // 按增量
new Vector<>(10, 20)    初始 10，增量 20 : 10 -> 30 -> 50              // 增量大于旧容量时按增量
new Vector<>(10, 0)     初始 10，增量 0  : 10 -> 20 -> 40 -> 80        // 0 等同默认翻倍
```

**边界/代价**：

- **方法级同步 ≠ 复合操作安全**：`if (!v.isEmpty()) v.remove(0)` 两步之间另一线程可能已经 `remove(0)`；`iterator()` 方法本身是 `synchronized`（取迭代器的瞬间持锁），但**返回的迭代器对象不加锁**，Javadoc 只承诺它 fail-fast——多线程遍历仍要手动 `synchronized (vector)`。JDK 文档中「遍历必须手动同步」的原话出现在 `Collections.synchronizedList` 的 Javadoc（"It is imperative that the user manually synchronize on the returned list when traversing it via Iterator, Spliterator or Stream"），对 Vector 同样适用。
- **`capacityIncrement` 很小是性能陷阱**：`new Vector<>(10, 1)` 每次 add 都扩容一次（`newLength(10, 1, 1)` = 11），O(n²) 复制。
- **锁粒度**：所有方法竞争同一把 `this` 锁，读写互斥；相比之下 `CopyOnWriteArrayList` 读无锁、`Collections.synchronizedList` 至少能让你用外部对象当锁。并发容器的完整选型归 [集合的线程安全](thread-safe-collections-selection.md)，`CopyOnWriteArrayList` 等的源码走读见 [并发容器与阻塞队列](../concurrency/concurrent-collections.md)。

### 8.2 `Stack extends Vector`：继承的错误

**结论**：`Stack`（JDK 1.0）只比 `Vector` 多了 `push/pop/peek/empty/search` 五个方法，却通过继承**把 Vector 的全部公开方法暴露给了栈的使用者**——LIFO 封装形同虚设。JDK 自己的 Javadoc 就建议用 `Deque`/`ArrayDeque` 替代。

```java
// JDK 21 java.base/java/util/Stack.java（类注释，L26~50）
// The Stack class represents a last-in-first-out (LIFO) stack of objects. It extends class Vector
// with five operations that allow a vector to be treated as a stack. ...
// A more complete and consistent set of LIFO stack operations is provided by the Deque interface
// and its implementations, which should be used in preference to this class. For example:
//     Deque<Integer> stack = new ArrayDeque<Integer>();

public class Stack<E> extends Vector<E> {
    public E push(E item) { addElement(item); return item; }            // L67：注意 push 本身不是 synchronized，靠 addElement 同步
    public synchronized E pop() { ... }                                 // L81
    public synchronized E peek() { ... }                                // L99
    public boolean empty() { return size() == 0; }                      // L113
    public synchronized int search(Object o) { ... }                    // L131：返回距栈顶的距离（1-based）
}
```

| 问题 | 表现 | 后果 |
| --- | --- | --- |
| 方法级同步开销 | 每次 `push/pop/peek` 都抢 `this` 锁 | 单线程使用也付锁代价（JDK 21 的 synchronized 已有锁升级优化，但仍是额外工作） |
| 破坏 LIFO 封装 | `stack.add(0, x)`、`stack.remove(0)`、`stack.get(0)`、`stack.addAll(...)` 都能编译通过 | 使用者可以从底部插删、随机访问，「栈」只是口头约定 |
| 类而非接口 | 方法签名写死 `Stack`，无法替换为 `ArrayDeque` 等实现 | 不满足「面向接口编程」；`Deque` 接口自 JDK 1.6 才有，Stack 早了十年 |
| 命名与方向混乱 | `Stack#push` 操作 Vector **尾部**；`Deque#push` 操作**头部**（`addFirst`） | 两者语义一致（同端进出），但迁移时若混用 `add/addFirst` 容易搞反 |
| 继承 `Vector` 的扩容策略 | 翻倍而非 1.5 倍 | 内存峰值更大 |

```java
// 可运行（JDK 21.0.6）：VectorDemo.java 节选与输出
Stack<Integer> stack = new Stack<>();
stack.push(1); stack.push(2); stack.push(3);                 // [1, 2, 3]，栈顶是 3
stack.peek();                                               // 3
stack.pop();                                                // 3
stack instanceof Vector                                     // true
stack.add(0, 99); stack.remove(0); int bottom = stack.get(0); // 全部合法：从底部插、删、看
stack.addAll(List.of(7, 8));                                // stack=[1, 2, 7, 8]
stack.search(8);                                            // 1（距栈顶 1）
Deque<Integer> deque = new ArrayDeque<>();
deque.push(1); deque.push(2); deque.push(3);                // [3, 2, 1]
// deque.get(0)  ← 编译失败：Deque 没有随机访问，这正是它比 Stack 更「像栈」的地方
```

### 8.3 为什么 `Stack` 没有 `@Deprecated`

**结论（含推断成分）**：JDK 从未给 `Stack` 加 `@Deprecated`（本机 JDK 21 源码 `public class Stack<E> extends Vector<E>` 上方没有任何弃用注解），Javadoc 只给出「优先用 `Deque`」的建议。业界通行的解释是**兼容性**：`Stack` 自 JDK 1.0 就存在，被大量遗留代码与第三方库按类名引用，标 `@Deprecated(forRemoval=true)` 会带来迁移压力，而 JDK 对 `java.util` 老类的策略一直是「文档引导而非强制弃用」。**这是社区共识的解释，JDK 官方没有书面说明**，面试时说成「兼容性考量、官方只做文档引导」即可，不要编造具体 JEP。

### 8.4 `CopyOnWriteArrayList`：一句话

读无锁、写复制整个数组、迭代器持有快照——适合「读极多写极少」的监听器列表/白名单场景；源码走读与 `Collections.synchronizedList`/`ConcurrentHashMap` 的并发选型见 [并发容器与阻塞队列](../concurrency/concurrent-collections.md) 与 [集合的线程安全](thread-safe-collections-selection.md)。

---

## 9. List 家族选型表

| 实现 | 底层 | 随机访问 | 扩容 | 线程安全 | 可变性 | 适用场景 |
| --- | --- | --- | --- | --- | --- | --- |
| `ArrayList` | `Object[]` | O(1) | 1.5 倍，懒加载 10 | 否 | 可变 | **默认选择** |
| `LinkedList` | 双向链表 | O(n) | 无（按节点分配） | 否 | 可变 | 两端操作密集 / 需要 `List` + `Deque` 双重身份 / 迭代中 O(1) 插删 |
| `Vector` | `Object[]` | O(1) | 翻倍或 `capacityIncrement` | 方法级 `synchronized` | 可变 | 遗留代码；新代码不用 |
| `Stack` | 继承 `Vector` | O(1) | 同 Vector | 同 Vector | 可变 | 遗留代码；新代码用 `Deque`/`ArrayDeque` |
| `CopyOnWriteArrayList` | `volatile Object[]` 快照 | O(1) | 写时复制 | 是（写加锁，读无锁） | 可变（但迭代器只读） | 读极多写极少 |
| `List.of(...)` / `List.copyOf` | 不可变内部类（`List12`/`ListN`） | O(1) | 不可扩 | 是（不可变） | **不可变**（`add/set` 抛 UOE） | 常量、配置、防修改 |
| `Arrays.asList(...)` | 数组视图 | O(1) | **固定大小**（`add` 抛 UOE，`set` 写回数组） | 否 | 定长可改 | 数组 ↔ List 桥接 |
| `Collections.synchronizedList` | 装饰器（`SynchronizedList`） | 随底层 | 随底层 | 方法级（锁 `mutex`），**遍历须手动同步** | 随底层 | 低竞争并发、需要 List 接口 |
| `Collections.unmodifiableList` | 装饰器 | 随底层 | 随底层 | 是（只读视图，随底层变化） | **只读视图** | 防御性拷贝后的只读暴露 |

`Arrays.asList` / `List.of` / `unmodifiable` 的三层语义与 `subList`/`Stream.toList` 的坑统一归 [不可变集合与工具类坑](immutable-collections-and-pitfalls.md)；`Collections` 包装器作为装饰器模式的实现见 [JDK 标准库中的设计模式巡礼](../../../design-patterns/patterns-in-jdk.md) §5.2，`Arrays.asList` 作为适配器见同文 §6.1。

---

## 10. 边界与排查

### 10.1 并发修改的四种结局（不止 CME）

**结论**：多线程无同步地使用 `ArrayList`，可能得到四种结局——`ConcurrentModificationException`（走迭代器时被 modCount 逮到）、`ArrayIndexOutOfBoundsException`（数组被另一线程缩短后用旧 `size` 写入）、`IndexOutOfBoundsException`（按下标 `get` 时 `size` 已变小）、**静默丢数据**（两个线程同时 `add` 写入同一下标）。最后一种最危险：不抛异常，size 变小。

```java
// 可运行（JDK 21.0.6，java -Xmx1g RaceDemo.java）：实跑输出
// 1. add 与 trimToSize 竞争
//    add(E) → if (s == elementData.length) grow(); elementData[s] = e;
//    若另一线程在两句之间 trimToSize() 把数组缩到 length == s，再用旧 s 写入就越界
第 1 次尝试，异常类型: java.lang.ArrayIndexOutOfBoundsException - Index 516 out of bounds for length 503

// 2. 两个线程各 add 10 万次（异常被吞）
第 1 轮：期望 200000，实际 size=143151（丢了 56849 个）
第 2 轮：期望 200000，实际 size=131515（丢了 68485 个）
第 3 轮：期望 200000，实际 size=179330（丢了 20670 个）

// 3. 先捕获 size 再按下标 get，另一线程同时 remove
异常类型: java.lang.IndexOutOfBoundsException - Index 83402 out of bounds for length 83402
```

| 异常 | 触发路径 | 排查提示 |
| --- | --- | --- |
| `ConcurrentModificationException` | `Itr#next`/`forEach`/`SubList` 的 modCount 比对 | 看栈里是否有 `Itr`、`ArrayList#forEach`、`SubList#checkForComodification`；单线程也可能是 `subList` 持有期间改了原表（10.2） |
| `ArrayIndexOutOfBoundsException` | `add` 与 `trimToSize`/`clear` 竞争 | 栈顶在 `ArrayList#add` 的 `elementData[s] = e` → 几乎必是多线程 |
| `IndexOutOfBoundsException` | `Objects.checkIndex`，`get`/`remove` 下标 ≥ 当前 `size` | 若循环条件用的是旧 `size`，先查是否有其他线程在删 |
| 静默丢数据 / size 偏小 | 两个 `add` 同时通过 `s == length` 检查后写同一下标 | 无异常，只能靠断言/对账发现；审计所有静态或单例持有的 `ArrayList` |

**修复**：`Collections.synchronizedList` + 遍历时 `synchronized (list)`，或按场景换 `CopyOnWriteArrayList`（读多写少）/ 外部锁；完整对照归 [集合的线程安全](thread-safe-collections-selection.md)。

### 10.2 `subList` 被原 list 结构修改后的 CME

**症状**：拿到 `subList` 后，原表 `add/remove/clear/trimToSize/replaceAll/sort`，再访问视图 → `ConcurrentModificationException`；若原表只 `set`，视图仍可用。**排查**：搜代码里 `subList(` 的返回值是否被存成字段/局部变量跨方法传递——视图的生命周期超过原表的下一次结构修改就会炸。**修复**：需要独立副本时 `new ArrayList<>(list.subList(a, b))`；需要区间删除时 `subList(a, b).clear()` 立刻用完。

### 10.3 大 ArrayList 扩容峰值内存

**机制**：`grow` 执行 `Arrays.copyOf(elementData, newCapacity)` 的瞬间，新旧数组同时存活。扩容前容量 `c`、扩容后 1.5`c`，峰值 = 2.5`c` 个引用槽（压缩指针下 10 字节/元素）。对 1000 万个引用（40 MB 数组），峰值约 100 MB，再加 GC 来不及回收旧数组时的碎片。`addAll` 一次性扩到精确大小则峰值 = (1 + 1)×原 + 新增。

| 预防 | 做法 |
| --- | --- |
| 已知终态大小 | `new ArrayList<>(expectedSize)` 或 `ensureCapacity(expectedSize)`，一次到位 |
| 分页/流式加载 | 估算总量后预留，或改用不用数组的结构（如分批处理） |
| 构建后长期驻留 | `trimToSize()` 释放 1.5 倍带来的空闲（注意它无条件 `modCount++`） |
| 超大集合 | `SOFT_MAX_ARRAY_LENGTH = Integer.MAX_VALUE - 8` 是上限，但实际先撞堆内存——`OutOfMemoryError: Required array length ... is too large` 来自 `ArraysSupport#hugeLength` |

### 10.4 `toArray` 的类型陷阱（简述）

`toArray()` 返回 `Object[]`，向下转型会 `ClassCastException`；`toArray(T[] a)` 当 `a.length < size` 时用 `a` 的运行时类型新建数组，当 `a.length > size` 时把尾部第一个槽置 `null`（Javadoc 明确此行为，可用于判断长度，前提是 list 不含 `null`）；泛型擦除下 `toArray(new Integer[0])` 与 `toArray((Integer[]) new Object[n])` 的差别、`Stream#toArray` 的坑统一见 [不可变集合与工具类坑](immutable-collections-and-pitfalls.md)。

```java
// JDK 21 ArrayList.java
public <T> T[] toArray(T[] a) {                                        // L397
    if (a.length < size) return (T[]) Arrays.copyOf(elementData, size, a.getClass());
    System.arraycopy(elementData, 0, a, 0, size);
    if (a.length > size) a[size] = null;                               // 尾部置 null
    return a;
}
```

### 10.5 `trimToSize` 的使用时机与序列化大集合

- **用 `trimToSize`**：一次性构建后只读、长期驻留（缓存、字典表）；`clear()` 之后不会自动缩容（`clear` 只置 `null`，容量不变），一个大 list `clear` 后仍占着峰值容量——需要时手动 `trimToSize` 或直接换新对象。
- **别用 `trimToSize`**：高频增删的表（裁完立刻扩，多一次复制）；持有迭代器时（`modCount++`）。
- **序列化大集合**：`writeObject` 只写 `size` 个元素（见 3.6），不会把空闲容量写进流；但序列化期间集合被改会 CME（写入前后比对 `modCount`），且元素必须都可序列化。反序列化后容量 == size，继续大量 add 前可 `ensureCapacity`。`readObject` 的 `checkArray` 让 JDK 9+ 的 `ObjectInputFilter` 能按元素数限制（JEP 290），这是集合类统一参与的反序列化防御。

---

## 11. 高频追问集

**Q1：ArrayList 的默认容量是多少？什么时候分配？**
期望答案：`DEFAULT_CAPACITY = 10`，但**构造时不分配**——`new ArrayList<>()` 把 `elementData` 指向共享的 `DEFAULTCAPACITY_EMPTY_ELEMENTDATA`（长度 0），首次 `add` 时 `grow` 走 `new Object[max(10, minCapacity)]`。`new ArrayList<>(0)` 指向另一个共享空数组 `EMPTY_ELEMENTDATA`，首次 add 只分配 1，之后 1→2→3→4→6。

**Q2：ArrayList 怎么扩容？为什么是 1.5 倍？10 → 15 → 22 → 33 对吗？**
期望答案：`grow` 调 `ArraysSupport.newLength(old, min - old, old >> 1)`（JDK 8 是内联的 `old + (old >> 1)`，行为相同），即 `old + max(min - old, old >> 1)`：常规 add 取 1.5 倍向下取整（10→15→22→33→49→73），`addAll` 一次放很多时按需精确（`min`），超过 `Integer.MAX_VALUE - 8` 退回软上限。1.5 倍是摊还 O(1) 与空间浪费的折中，`>> 1` 对奇数截断所以不是严格的 1.5 倍。

**Q3：ArrayList 怎么序列化的？为什么 `elementData` 是 `transient`？**
期望答案：自定义 `writeObject`：`defaultWriteObject` 后写 `int size`，再写前 `size` 个元素，最后比对 `modCount`；`readObject` 读 size 后 `new Object[size]` 精确分配。`transient` 是为了不把尾部空闲槽（最多 1.5 倍）写进流；副本容量 == size，继续 add 会立刻扩容。

**Q4：`removeIf` 是怎么实现的？O(n) 还是 O(n²)？**
期望答案：O(n) 两趟：第一趟只跑谓词、把要删的下标标进位图（JDK 21 是 `long[]` + `nBits/setBit/isClear`，JDK 8 是 `java.util.BitSet`），第二趟一次前移。谓词可以重入读集合，写集合则第一趟结束抛 CME 但不回滚副作用；没有命中任何元素时不增加 `modCount`。

**Q5：`subList` 是拷贝吗？**
期望答案：不是，`ArrayList$SubList` 是视图：持 `root`/`parent`/`offset`/`size`/`modCount`，读写直达 `root.elementData`；通过视图结构修改会沿 `parent` 链同步 `size` 与 `modCount`；绕过视图改原表后视图的任何操作都 CME（`set` 除外）。需要副本就 `new ArrayList<>(sub)`。`LinkedList` 继承的 `AbstractList$SubList` 也是视图，只是每步 O(n)。

**Q6：fail-fast 的 `modCount` 是什么？为什么删倒数第二个元素不抛 CME？**
期望答案：`AbstractList#modCount` 是结构修改计数，`ArrayList$Itr` 创建时快照为 `expectedModCount`，`next()` 前比对；`hasNext()` 只比较 `cursor != size` 不查 modCount，删倒数第二个后 `cursor == 新 size`，循环直接退出，没走到 `next()`。深入见 [迭代器与 fail-fast](iterator-fail-fast-and-spliterator.md)。

**Q7：ArrayList 和 LinkedList 的区别？怎么选？**
期望答案：数组 vs 双向链表；`get/set` O(1) vs O(n)；尾插均摊 O(1) vs O(1)；两端插删 O(n) vs O(1)；中间插删都是 O(n)（搬移 vs 定位）；内存约 4~6 字节 vs 约 24 字节/元素；缓存友好 vs 指针追逐。默认 ArrayList；LinkedList 只在 List + Deque 双重身份、或迭代器中频繁 O(1) 插删时考虑。「LinkedList 插入删除快」只在拿到节点引用或操作两端时成立。

**Q8：ArrayList 线程安全吗？怎么变安全？**
期望答案：不安全。并发误用有四种结局：CME、AIOOBE（`add` 与 `trimToSize` 竞争）、IOOBE（按下标 `get` 时 size 变小）、静默丢数据。方案：`Collections.synchronizedList`（方法级同步，遍历须 `synchronized (list)`）、`CopyOnWriteArrayList`（读多写极少）、外部锁，或无状态设计。对照表见 [集合的线程安全](thread-safe-collections-selection.md)。

**Q9：Vector 和 ArrayList 的区别？Stack 为什么弃用？**
期望答案：Vector 方法级 `synchronized`、构造即分配 10、默认翻倍（或 `capacityIncrement`）、有 `elements()`；ArrayList 无同步、懒加载 10、1.5 倍。`Stack extends Vector`：暴露 Vector 全部方法破坏 LIFO、类而非接口不可替换、方法级锁开销；Javadoc 推荐 `Deque`/`ArrayDeque`。Stack 没有被 `@Deprecated`（兼容性考量，官方无书面说明）。

**Q10：`Arrays.asList` 和 `new ArrayList<>` 有什么区别？**
期望答案：`Arrays.asList` 是数组的**定长视图**（`set` 写回数组，`add/remove` 抛 `UnsupportedOperationException`），`new ArrayList<>(...)` 是独立拷贝、可增删。`Arrays.asList(int[])` 的基本类型陷阱、与 `List.of` 的区别见 [不可变集合与工具类坑](immutable-collections-and-pitfalls.md)。

**Q11：`ArrayList` 的 `forEach` 和 for 循环哪个快？**
期望答案：下标 for 最快（无迭代器对象、无 modCount 检查）；`forEach` 与 for-each 都走 `modCount` 检查，`forEach(Consumer)` 在 JIT 内联后与 for-each 接近，但 lambda 未内联时有调用开销；`forEach` 中修改集合必抛 CME（循环条件含 `modCount == expectedModCount`）。数据与 `Spliterator`/Stream 的差异见 [迭代器与 fail-fast](iterator-fail-fast-and-spliterator.md)。

**Q12：JDK 21 的 `SequencedCollection` 给 ArrayList 带来了什么？`addFirst` 变 O(1) 了吗？**
期望答案：七个 default 方法（`getFirst/getLast/addFirst/addLast/removeFirst/removeLast/reversed`），`List` 接口基于下标方法给了二次 default，`ArrayList` 覆写了六个（去掉多余的转发），`reversed()` 未覆写、返回 `ReverseOrderListView.Rand` 视图（实现 `RandomAccess`，`reversed().reversed()` 回到原引用）。`addFirst/removeFirst` 仍是 O(n)；想在 ArrayList 上「往头部插」又不想搬移，用 `list.reversed().addFirst(e)`（映射到原表尾插）。

---

## 12. 参考资料

- Oracle JDK 21 API · `ArrayList`：<https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/ArrayList.html>
- Oracle JDK 21 API · `LinkedList`：<https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/LinkedList.html>
- Oracle JDK 21 API · `List`：<https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/List.html>
- Oracle JDK 21 API · `Vector` / `Stack`：<https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/Vector.html>、<https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/Stack.html>
- Oracle JDK 21 API · `SequencedCollection`：<https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/SequencedCollection.html>
- JEP 431（Sequenced Collections，JDK 21）：<https://openjdk.org/jeps/431>
- JEP 290（Filter Incoming Serialization Data，JDK 9，引入 `ObjectInputFilter`）：<https://openjdk.org/jeps/290>
- OpenJDK 源码（版本归属核对）：jdk10u / jdk12u / jdk13u / jdk17u 的 `src/java.base/share/classes/java/util/ArrayList.java`：<https://github.com/openjdk/jdk>
- 本文源码锚点（JDK 21，除注明外均为 `java.base/java/util/`）：`ArrayList#ArrayList()` / `#ArrayList(int)` / `#ArrayList(Collection)`、`ArrayList#grow(int)`、`ArrayList#add(E, Object[], int)` / `#add(E)` / `#add(int, E)`、`ArrayList#fastRemove` / `#remove(int)` / `#clear`、`ArrayList#ensureCapacity` / `#trimToSize`、`ArrayList#addAll`、`ArrayList#writeObject` / `#readObject`、`ArrayList#clone` / `#equals` / `#hashCodeRange` / `#toArray(T[])`、`ArrayList$Itr` / `$ListItr`、`ArrayList$SubList`（`#checkForComodification` / `#updateSizeAndModCount`）、`ArrayList#removeIf(Predicate,int,int)` / `#nBits` / `#setBit` / `#isClear`、`ArrayList#replaceAllRange` / `#sort`、`ArrayList#forEach`、`ArrayList#getFirst` / `#getLast` / `#addFirst` / `#addLast` / `#removeFirst` / `#removeLast`；`ArraysSupport#newLength` / `#hugeLength` / `SOFT_MAX_ARRAY_LENGTH`（`jdk.internal.util`）；`List#replaceAll` / `#sort` / `#addFirst` / `#getFirst` / `#removeLast` / `#reversed` / `#copyOf`；`SequencedCollection`（default 实现）；`ReverseOrderListView#of` / `#add(int, E)` / `#get(int)` / `DescendingIterator` / `DescendingListIterator`；`LinkedList#node(int)` / `#linkFirst` / `#linkLast` / `#linkBefore` / `#unlink` / `#unlinkFirst` / `#unlinkLast` / `#add(int, E)` / `#remove(int)` / `#peek` / `#poll` / `#offer` / `#push` / `#pop` / `#removeFirstOccurrence` / `#removeLastOccurrence` / `$ListItr` / `#descendingIterator` / `#reversed` / `#writeObject` / `#readObject`；`Vector#grow(int)` / `#iterator` / `#elements` / `#addElement`；`Stack#push` / `#pop` / `#peek` / `#search`；`Collections#synchronizedList`（Javadoc）；`Arrays#asList`（Javadoc）
- JDK 8 对照锚点：`ArrayList#grow(int)` / `#hugeCapacity` / `MAX_ARRAY_SIZE` / `#ensureCapacityInternal` / `#calculateCapacity` / `#removeIf`（`BitSet`）/ `$SubList extends AbstractList`（非静态内部类，字段 parent/parentOffset）
- 兄弟专题：[集合框架全景](collection-framework-overview.md)（接口层次、`SequencedCollection` 设计）、[迭代器与 fail-fast](iterator-fail-fast-and-spliterator.md)（遍历中修改的全部结局）、[不可变集合与工具类坑](immutable-collections-and-pitfalls.md)（`List.of`/`Arrays.asList`/`subList` 三层语义）、[Queue 与 Deque 家族](queue-deque-and-priority-queue.md)（`ArrayDeque`/`PriorityQueue`/`Stack` 退出史）、[集合的线程安全](thread-safe-collections-selection.md)（`synchronizedList`/`CopyOnWriteArrayList`/`ConcurrentHashMap` 选型）、[TreeMap 红黑树与排序体系](treemap-and-comparison.md)（TimSort 契约）、[JDK 标准库中的设计模式巡礼](../../../design-patterns/patterns-in-jdk.md) §5.2/§6.1/§8/§10.1、[并发容器与阻塞队列](../concurrency/concurrent-collections.md)

---

## 附：一页速记

**ArrayList 结构与扩容**
1. `Object[] elementData`（transient）+ `size` + 继承的 `modCount`；两个共享空数组：`DEFAULTCAPACITY_EMPTY_ELEMENTDATA`（默认构造，首次 add 给 10）vs `EMPTY_ELEMENTDATA`（`(0)` 构造，首次 add 给 1）。
2. 懒加载：`add(E)` → `modCount++` → 私有 `add(e, elementData, size)` → `s == length ? grow()`；私有重载是为了让 `add(E)` 字节码 < 35 便于 C1 内联。
3. 扩容：`ArraysSupport.newLength(old, min-old, old>>1)`（JDK 13 起替代内联 `newCapacity`，行为与 JDK 8 相同）= `old + max(min-old, old>>1)`；10→15→22→33→49→73；`addAll` 按需精确；上限 `Integer.MAX_VALUE - 8`。
4. `add(int,e)` 搬 `size-i` 个、`remove(i)` 搬 `size-1-i` 个、`clear` 只置 null 不缩容；`ensureCapacity` 一次到位，`trimToSize` 无条件 `modCount++`。
5. 序列化只写 `size` + 元素，不写空槽；反序列化容量 == size；`clone` 浅拷贝且容量 == size。

**迭代与批量操作**
6. `Itr` 三字段 `cursor/lastRet/expectedModCount`；`hasNext()` 不查 modCount → 删倒数第二个不抛 CME；`forEach` 走 modCount 检查。
7. `removeIf` 两趟 + `long[]` 位图（JDK 8 是 `BitSet`），谓词可重入读、不可写；无命中不加 modCount。`sort` 覆写为原地 `Arrays.sort(elementData,0,size,c)`（LinkedList 走默认 `toArray`→sort→`set`）；`replaceAll` 恒 `modCount++`。
8. `subList` 是视图：`root/parent/offset/size/modCount`，改 root 后访问视图 CME（`set` 除外）；`LinkedList` 继承的 `AbstractList$SubList` 同样是视图，只是每步 O(n)。

**LinkedList**
9. `Node{item,next,prev}` + `first/last/size`；`node(i)`：`i < size>>1` 从头否则从尾，平均 O(n)；`unlink` 置 null 帮 GC。
10. 真实复杂度：尾插/两端 O(1)；`add(i,e)/remove(i)/get/set/remove(Object)` 全是 O(n)；只有 `ListIterator#add/remove` 是 O(1)（游标是节点引用）。
11. `push = addFirst`、`pop = removeFirst`、`peek/poll` 空表返回 null、`getFirst/removeFirst` 空表抛 NSEE；序列化先写 size 再逐个写，`readObject` 逐个 `linkLast`。
12. 内存：节点约 24 字节（压缩指针）/ 40 字节（非压缩），理论估算；ArrayList 每元素约 4~6 字节 → 4~6 倍。

**选型与边界**
13. 默认 ArrayList；LinkedList 只在 List+Deque 双重身份或迭代器中 O(1) 插删时考虑；实测随机 get 差 1000 倍、头插差 500 倍、遍历相近（示意基准）。
14. `SequencedCollection`（JDK 21，JEP 431）：List 给了七个 default，ArrayList 覆写六个但 `addFirst/removeFirst` 仍 O(n)；`reversed()` 是视图，`reversed().reversed() == 原`，反向视图 `addFirst` = 原表尾插。
15. Vector：方法级 synchronized、构造即分配 10、翻倍或 `capacityIncrement`、`iterator()` 方法同步但迭代器不加锁；Stack 继承 Vector 暴露全部方法、未被 `@Deprecated`（兼容性，官方无书面说明），用 `Deque`/`ArrayDeque`。
16. 并发误用四种结局：CME / AIOOBE（add 与 trimToSize 竞争）/ IOOBE（下标 get）/ 静默丢数据；扩容峰值 2.5 倍旧容量，已知终态就 `ensureCapacity`。

**一句话**
> ArrayList 赢在「一段连续内存」——扩容、复制、序列化、缓存友好全都源于此；LinkedList 只在你**已经握着节点**（两端或迭代器）时才快，其他时候它只是一个更贵的 ArrayList。

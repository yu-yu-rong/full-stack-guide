# 不可变集合与工具类坑：List.of/copyOf/unmodifiable/Arrays.asList/subList/Stream.toList

> 一句话概括：Java 里的「不可变」有三个层次——固定大小但可写的 `Arrays.asList`、底层变了跟着变的只读视图 `Collections.unmodifiable*`、内容与结构都永不改变的真不可变 `List.of`/`copyOf`/`Stream.toList`；
> 本文用 JDK 21 源码逐层拆穿它们的实现差异、null 语义、迭代顺序随机化、subList 视图联动与 toArray 惯用法，并给出每个坑的可运行反例与选型依据。

预计阅读时间：大约 120 分钟

所属主题：[Java 集合常见面试题总结](summary.md)

**版本基线**：本文以 **JDK 21（LTS）** 源码为主基线（本机 corretto-21.0.6 `src.zip`，`java.base/java/util/…`），源码锚点用 `类名#方法名` 标注。**JDK 8 是分水岭**：`List.of`/`Set.of`/`Map.of`（9）、`copyOf` 与 `Collectors.toUnmodifiable*`（10）、`toArray(IntFunction)`（11）、`Stream.toList`（16）、Sequenced Collections（21，JEP 431）逐项注明引入版本；JDK 7/8 差异单独说明。JDK 9/10 本机无源码，已用 OpenJDK `jdk10u`/`jdk16u`/`jdk17u` raw 文件与 Oracle 官方 Javadoc 核对，核对不到的明确标注「未逐版核实」。JDK 25 为当前最新 LTS（2025-09），本文未涉及 21 之后的新增 API（仅注明 JDK 23 的一处覆写差异）。所有标注「可运行」的示例均在 `/tmp/cxb-collections/immutable/` 用对应 JDK 编译运行通过（JDK 21.0.6 单文件 `java Demo.java`；JDK 8u202 `javac`+`java`），输出经运行 `Demo1ThreeLevels`/`Demo2Stream`/`Demo3SubList`/`Demo4ToArray`/`Demo8Legacy`/`DemoOrder` 等示例核实，关键输出已内联引用在正文。

---

## 0. 阅读路线

| 读者 | 建议阅读 | 关注点 |
| --- | --- | --- |
| 初级（1 年内） | 1、2.1~2.3、3.1~3.2、6.1、8.1~8.2、12 | 三层「不可变」到底差在哪、`Arrays.asList` 为什么不能 add、`List.of` 拒绝 null、`toArray` 怎么写、选型表 |
| 中级（1~3 年） | 全部，重点 3.3~3.7、4、5、6.2~6.4、7、9 | SALT 迭代顺序随机化、copyOf 幂等与保序、unmodifiable 装饰器与组合顺序、三种 List 收集器、subList 的 CME 与序列化 |
| 高级（3 年+） | 3.3、3.7、5.1~5.2、6.2~6.3、7.1~7.5、8.3、10、11 | ImmutableCollections 开放寻址与序列化代理、SharedSecrets 信任数组、SubList root/parent 跨版本结构、toArray 零长度惯用法的 JVM 依据、final 安全发布 |
| 选型/架构 | 1.2、4.2、5.3、6.1、7.5、12、13 | 快照 vs 视图 vs 常量的取舍、保序去重、防御性拷贝暴露风险、收集器选型、工程检查清单 |

目录：

1. 「不可变」的三个层次（核心框架）
2. Arrays.asList 深入：数组视图适配器
3. List.of / Set.of / Map.of 家族（JDK 9）
4. copyOf 家族（JDK 10）：幂等快照
5. Collections.unmodifiable*：只读装饰器
6. Stream 与 Collectors 的三种 List（必考）
7. subList 视图的坑
8. toArray：三种情况与零长度惯用法
9. synchronized* / checked* / empty / singleton / nCopies
10. 不可变集合与线程安全
11. JDK 21 SequencedCollection 在不可变集合上的语义
12. 选型表与工程检查清单
13. 高频面试追问集
14. 参考资料

---

## 1. 「不可变」的三个层次（核心框架）

### 1.1 一个实验看清三层

**结论**：同样叫「不可变」，`Arrays.asList`、`Collections.unmodifiableList`、`List.of` 是三种完全不同的东西——前者是**固定大小的数组视图**（`set` 可写穿），中间是**只读装饰器**（底层变了它跟着变），后者才是**真不可变**（内容与结构都永不改变）。把它们混为一谈，是集合工具类绝大多数线上事故的根源。

```java
// 可运行（JDK 21.0.6，Demo1ThreeLevels 节选）
String[] arr = {"a", "b", "c"};

List<String> fixed = Arrays.asList(arr);          // 层次一：固定大小视图
fixed.set(0, "A");                                // OK：写穿回数组
System.out.println(arr[0]);                       // A —— 原数组跟着变
// fixed.add("d");                                // UnsupportedOperationException

List<String> backing = new ArrayList<>(List.of("x", "y"));
List<String> view = Collections.unmodifiableList(backing);  // 层次二：只读视图
// view.set(0, "z");                              // UnsupportedOperationException
backing.add("z");
System.out.println(view);                         // [x, y, z] —— 底层变了视图也变

List<String> imm = List.of("x", "y");             // 层次三：真不可变
// imm.set(0, "z");                               // UnsupportedOperationException
// imm.add("z");                                  // UnsupportedOperationException
```

三段代码对应三种「写保护强度」：`Arrays.asList` 只禁止**改变长度**（add/remove），不禁止**替换元素**（set）；`unmodifiable*` 禁止一切**通过该引用**的写，但挡不住别人改底层；`List.of` 从根本上**没有底层可变状态**，任何引用都改不了它。

### 1.2 三层对比总表

| 维度 | 层次一：`Arrays.asList` | 层次二：`Collections.unmodifiable*` | 层次三：`List.of`/`copyOf`/`Stream.toList` |
| --- | --- | --- | --- |
| 实现类 | `Arrays$ArrayList`（私有静态内部类） | `Collections$UnmodifiableList`/`UnmodifiableMap` 等 | `ImmutableCollections$List12`/`ListN`/`SetN`/`MapN` |
| 是否拷贝 | **否**，直接持有传入数组引用 | **否**，持有底层集合引用 | `of` 拷贝入参；`copyOf` 对不可变入参**返回原实例** |
| `set` 替换元素 | **可以**，写穿回数组 | 抛 UOE | 抛 UOE |
| `add`/`remove` | 抛 UOE | 抛 UOE | 抛 UOE |
| 底层变化是否可见 | 数组改了立刻可见 | **底层集合改了立刻可见** | 无底层，永不可见 |
| null 元素 | 允许（数组本身为 null 才 NPE） | 随底层 | **拒绝**（NPE）；`Stream.toList` 例外，允许 null |
| 线程安全 | 否 | **否**（只是不让改，不是同步） | 是（前提：元素自身不可变，见第 10 章） |
| 序列化 | 可（`Serializable`） | 底层可序列化则可 | 可（统一 `CollSer` 代理）；`subList`/`reversed` 视图不可 |
| 引入版本 | 1.2 | 1.2 | 9（`of`）/ 10（`copyOf`）/ 16（`Stream.toList`） |
| 典型异常 | `UnsupportedOperationException`（add）、`ArrayStoreException`（协变写） | `UnsupportedOperationException` | `UnsupportedOperationException`、`NullPointerException`、`IllegalArgumentException`（重复） |
| 适用场景 | 数组↔集合桥接、临时定长列表 | 对外暴露内部集合的只读窗口 | 常量、配置快照、流结果、防御性拷贝 |

> UOE = `UnsupportedOperationException`，下同。

### 1.3 选型决策图

```mermaid
flowchart TD
    A["需要一个 List/Set/Map"] --> B{"创建后还要改吗？"}
    B -->|"要增删改"| C["new ArrayList / HashMap / LinkedHashSet"]
    B -->|"不改"| D{"数据来源？"}
    D -->|"已知常量字面量"| E["List.of / Set.of / Map.of"]
    D -->|"已有集合，要快照"| F["List.copyOf / Set.copyOf / Map.copyOf"]
    D -->|"流式计算结果"| G{"允许 null 吗？"}
    G -->|"允许"| H["Stream.toList()（JDK 16）"]
    G -->|"拒绝 null"| I["Collectors.toUnmodifiableList()（JDK 10）"]
    D -->|"内部集合对外只读暴露<br/>但内部仍会变"| J["Collections.unmodifiable*（视图）"]
    D -->|"数组桥接、定长可 set"| K["Arrays.asList"]
    F --> L{"要保留迭代顺序吗？"}
    L -->|"Set 要保序"| M["unmodifiableSet(new LinkedHashSet<>(...))"]
    L -->|"否"| F
```

**边界/代价**：这张图里最容易踩的两个分支——一是把 `unmodifiable*` 当快照（它不是，底层一变就穿帮）；二是用 `Set.copyOf` 保序（它不保序，见 4.2）。**实践**：团队规范直接约定「对外返回的集合要么是真不可变（`copyOf`/`of`），要么明确文档化为活视图」，不要返回一个调用方以为是快照、实际是视图的东西。

### 1.4 「unmodifiable ≠ immutable ≠ thread-safe」

三个概念两两不等价，这是面试高频辨析：

| 概念 | 含义 | 反例 |
| --- | --- | --- |
| unmodifiable（不可修改） | **通过该引用**不能调 mutator | `unmodifiableList(arrayList)`：底层 `arrayList` 仍可被别处改 |
| immutable（不可变） | 对象**自身状态**构造后永不改变 | `List.of`：没有任何引用能改它 |
| thread-safe（线程安全） | 多线程并发访问无需外部同步 | `unmodifiableMap(new HashMap<>())` **不**线程安全；`List.of` 线程安全 |

**追问：为什么 unmodifiable 不线程安全？** 因为它只是装饰器，读操作直接透传底层（read-through），底层 `HashMap` 并发扩容时照样可能死循环/数据丢失（JDK 7）或读到不一致状态。它挡的是「写」，不是「并发」。线程安全语义详见 [集合的线程安全选型](thread-safe-collections-selection.md) 与第 10 章。

---

## 2. Arrays.asList 深入：数组视图适配器

### 2.1 返回的不是 java.util.ArrayList

**结论**：`Arrays.asList(...)` 返回的是 `java.util.Arrays` 的**私有静态内部类** `Arrays$ArrayList`，与 `java.util.ArrayList` 同名但完全是两个类。它直接持有传入数组的引用（不拷贝），是一个**固定大小、可 set 写穿**的数组视图。

```java
// JDK 21 Arrays.java（L4222）
public static <T> List<T> asList(T... a) {
    return new ArrayList<>(a);              // 这个 ArrayList 是 Arrays 的内部类
}

private static class ArrayList<E> extends AbstractList<E>
    implements RandomAccess, java.io.Serializable {
    private final E[] a;                    // 直接持有原数组引用 —— 视图，不拷贝
    ArrayList(E[] array) { a = Objects.requireNonNull(array); }
    public E set(int index, E element) {
        E oldValue = a[index];
        a[index] = element;                 // 写穿回数组
        return oldValue;
    }
    public void sort(Comparator<? super E> c) { Arrays.sort(a, c); }   // 也写穿
    public void replaceAll(UnaryOperator<E> op) { /* 逐个 a[i]=op.apply(a[i]) */ }
}
```

`add`/`remove` 没有覆写，继承 `AbstractList` 的实现——直接抛 `UnsupportedOperationException`。这就是「固定大小」的由来：能替换槽位里的元素，不能增减槽位。

**机制**：varargs `T... a` 在调用方传入数组时**直接复用该数组**（不新建），所以 `asList(arr)` 与 `arr` 共享同一块内存。`set`/`sort`/`replaceAll` 都写穿。这是适配器模式「接口变了、底层不变」的典型——模式角度的讲解见 [JDK 标准库中的设计模式巡礼](../../../design-patterns/patterns-in-jdk.md) §6.1，本文不复述，只补两个它没展开的机制细节。

**边界/代价**：`Arrays$ArrayList` 的迭代器是 `ArrayItr`，**没有 modCount 检查**——它不是 fail-fast 的（因为结构根本不可变，无需检测）。但 `set` 也不递增 modCount，所以遍历中 `set` 不会 CME。这一点与 `java.util.ArrayList` 截然不同。

### 2.2 基本类型数组陷阱

**结论**：`Arrays.asList(int[])` 得到的是 `List<int[]>`（**单个元素**，元素就是那个数组），不是 `List<Integer>`。因为 varargs `T...` 把整个 `int[]` 当成一个 `T`（`T=int[]`），而不是把每个 int 装箱成元素。

```java
// 可运行（JDK 21.0.6，Demo1ThreeLevels / Demo4ToArray）
int[] nums = {1, 2, 3};
List<int[]> wrong = Arrays.asList(nums);
System.out.println(wrong.size());                 // 1
System.out.println(wrong.get(0).getClass());      // class [I

// 正确：先 boxed 再收集
List<Integer> right = Arrays.stream(nums).boxed().toList();   // [1, 2, 3]
Integer[] alsoRight = Arrays.stream(nums).boxed().toArray(Integer[]::new);
```

**边界**：`Integer[]`（包装类型数组）才会被 varargs 展开成多个元素。`Arrays.asList(new Integer[]{1,2,3})` 得到 `List<Integer>` size 3。**追问：为什么 `Arrays.asList(ints).toArray(new Integer[0])` 抛 ArrayStoreException？** 因为 `wrong` 里唯一的元素是 `int[]`，往 `Integer[]` 里塞 `int[]` 类型不匹配（JDK 21 实测消息：`arraycopy: type mismatch: can not copy [I[] into java.lang.Integer[]`）。

### 2.3 null 语义与协变写

| 调用 | 结果（JDK 21.0.6 实测） | 原因 |
| --- | --- | --- |
| `Arrays.asList((String[]) null)` | `NullPointerException` | 构造器 `Objects.requireNonNull(array)` |
| `Arrays.asList("a", null)` | OK，size 2 | 元素 null 允许，数组里有 null 槽位 |
| `Arrays.asList("a", null).set(0, null)` | OK | 视图允许 null 元素 |
| `Integer[] ints={1,2,3}; List<Number> l=Arrays.asList(ints); l.set(0,1.5)` | `ArrayStoreException` | 数组协变：`Integer[]` 实际只能存 Integer，运行时写 Double 被 JVM 拦截 |

**机制**：数组是**协变**的（`Integer[]` 是 `Number[]` 的子类型），所以 `Arrays.asList(ints)` 能赋给 `List<Number>`；但数组运行时仍记得自己的组件类型是 `Integer`，`set` 一个 `Double` 触发 `ArrayStoreException`。泛型 `List<Number>` 本身不协变，这个坑是「数组协变 + 视图写穿」叠加出来的。`List.of` 没有这个问题——它内部用 `Object[]` 存储且不可写。

### 2.4 与 new ArrayList<>(...) 和 List.copyOf 的区别

```java
// 可运行（JDK 21.0.6，Demo1ThreeLevels）
List<String> view = Arrays.asList("a", "b");        // 视图：定长、可 set、写穿
List<String> copy = new ArrayList<>(view);          // 真拷贝：可增删改，独立内存
copy.add("c");                                       // OK
List<String> imm = List.copyOf(view);               // 不可变快照（JDK 10）
```

| 写法 | 内存 | 可变性 | 与源关系 |
| --- | --- | --- | --- |
| `Arrays.asList(arr)` | 共享 arr | 定长，set 写穿 | 视图 |
| `new ArrayList<>(Arrays.asList(arr))` | 新数组 | 完全可变 | 独立拷贝 |
| `List.copyOf(Arrays.asList(arr))` | 新数组（或复用不可变源） | 不可变 | 快照，拒绝 null |

**实践**：要把数组变成可增删的 List，用 `new ArrayList<>(Arrays.asList(arr))`；要变成不可变常量，用 `List.of(arr)` 或 `List.copyOf`。不要写 `ArrayList<String> l = (ArrayList<String>) Arrays.asList(...)`——那是另一个类，强转直接 `ClassCastException`。

---

## 3. List.of / Set.of / Map.of 家族（JDK 9）

### 3.1 实现类地图与版本演进

**结论**：`List.of`/`Set.of`/`Map.of`（JDK 9，JEP 269）返回 `java.util` 包内**包私有**的 `ImmutableCollections` 实现类，对外只承诺接口 + 不可变语义。实现类不公开的设计收益见 [设计模式巡礼](../../../design-patterns/patterns-in-jdk.md) §3.2，本文聚焦其内部结构与跨版本演进。

```mermaid
classDiagram
    class AbstractImmutableCollection~E~ {
        +add() UOE
        +remove() UOE
        +clear() UOE
        +removeIf() UOE
    }
    class AbstractImmutableList~E~ {
        +set() UOE
        +sort() UOE
        +subList() SubList
        +reversed() ReverseOrderListView
    }
    class List12~E~ {
        -E e0
        -Object e1
    }
    class ListN~E~ {
        -E[] elements
        -boolean allowNulls
    }
    class SetN~E~ {
        -E[] elements
        -int size
    }
    class MapN~K_V~ {
        -Object[] table
        -int size
    }
    AbstractImmutableCollection <|-- AbstractImmutableList
    AbstractImmutableCollection <|-- AbstractImmutableSet
    AbstractImmutableList <|-- List12
    AbstractImmutableList <|-- ListN
    AbstractImmutableList <|-- SubList
    AbstractImmutableSet <|-- Set12
    AbstractImmutableSet <|-- SetN
    AbstractImmutableMap <|-- Map1
    AbstractImmutableMap <|-- MapN
```

JDK 21 实现类与字段（`ImmutableCollections.java` 核对）：

| 工厂 | 元素数 | 实现类 | 关键字段 |
| --- | --- | --- | --- |
| `List.of()` | 0 | `ListN`（共享 `EMPTY_LIST`） | `elements=Object[0]`, `allowNulls=false` |
| `List.of(e0)` / `of(e0,e1)` | 1~2 | `List12` | `e0`, `e1`（单元素时 `e1=EMPTY` 哨兵） |
| `List.of(e0..eN)` | ≥3 | `ListN` | `E[] elements`, `boolean allowNulls` |
| `Set.of()` | 0 | `SetN`（`EMPTY_SET`） | — |
| `Set.of(e0)` / `of(e0,e1)` | 1~2 | `Set12` | `e0`, `e1` |
| `Set.of(...)` | ≥3 | `SetN` | `E[] elements`（长 2n）, `int size` |
| `Map.of()` | 0 | `MapN`（`EMPTY_MAP`） | — |
| `Map.of(k,v)` | 1 | `Map1` | `k0`, `v0` |
| `Map.of(...)` | ≥2 | `MapN` | `Object[] table`（键值对）, `int size` |

**版本演进**（逐版核对，这是高频考点）：

| 版本 | 变化 | 证据 |
| --- | --- | --- |
| JDK 9 | 引入 `List.of`/`Set.of`/`Map.of`/`Map.entry`/`ofEntries`，随机化迭代顺序 | `@since 9`；JDK-8139233「add initial compact immutable collection implementations」；Oracle JDK 9 文档 |
| JDK 10 | 实现类为 `List0/List1/List2/ListN`、`Set0/1/2/N`、`Map0/1/N`；统一序列化代理 `CollSer`；盐为 `int SALT` | `jdk10u` raw 源码核对 |
| JDK 11 | `List1/List2` 合并为 `List12`，`Set1/Set2` 合并为 `Set12`，去掉 `List0/Set0/Map0`（空集合用共享 `EMPTY_*`）；仍 `int SALT` | 本机 `src11` 核对 |
| JDK 16 | 盐改为 `long SALT32L` + `boolean REVERSE`；`ListN` 增 `allowNulls` 字段与 `listFromTrustedArrayNullsAllowed`（支撑 `Stream.toList`） | `jdk16u` raw 核对（11 无、16 有） |
| JDK 21 | `SALT32L` 初始化接入 CDS（`CDS.getRandomSeedForDumping`）；Sequenced Collections 回填 | 本机 `src21` 核对 |
| JDK 23 | `AbstractImmutableList` 显式覆写 `removeFirst`/`removeLast` 抛 UOE（21 走 `remove(0)` 间接抛） | `src21` vs `src23` diff |

> JDK 12~15 的中间态未逐版核实；`SALT32L` 的确切引入版本落在 12~16 区间（11 仍是 `int SALT`，16 已是 `SALT32L`）。JDK 9 内部实现类名未逐版核实（`jdk9u` raw 返回 404），但公开 API 契约由 `@since 9` 与 Oracle 文档确认。

### 3.2 拒绝 null 与重复检测

**结论**：`List.of`/`Set.of`/`Map.of` 在**构造时**就用 `Objects.requireNonNull` 拒绝 null 元素/键/值；`Set.of`/`Map.of` 还检测重复，抛 `IllegalArgumentException`。`List.of` **允许重复元素**（它是 List，不去重）。

```java
// 可运行（JDK 21.0.6，Demo1ThreeLevels）
// List.of("a", null);                  // NullPointerException
// Set.of("a", "a");                    // IllegalArgumentException: duplicate element: a
// Map.of("a", 1, "a", 2);              // IllegalArgumentException: duplicate key: a
// Map.entry("k", null);                // NullPointerException
List<Integer> dup = List.of(1, 1, 2);   // OK：List 允许重复，size 3
```

源码（`ImmutableCollections`）：

```java
// SetN 构造器：probe 命中已有元素即抛重复
int idx = probe(e);                     // 隐式 null 检查
if (idx >= 0) throw new IllegalArgumentException("duplicate element: " + e);
else elements[-(idx + 1)] = e;

// MapN 构造器：键值都 requireNonNull，probe 命中即抛重复键
K k = Objects.requireNonNull((K) input[i]);
V v = Objects.requireNonNull((V) input[i+1]);
int idx = probe(k);
if (idx >= 0) throw new IllegalArgumentException("duplicate key: " + k);
```

**边界/代价**：null 检查不止在构造——`List.of(...).indexOf(null)`、`Set.of(...).contains(null)`、`Map.of(...).get(null)`/`containsKey(null)` **都抛 NPE**（实测）。因为 `List12.indexOf` 首行 `Objects.requireNonNull(o)`，`SetN.contains`/`MapN.containsKey` 同样。这与 `HashMap.get(null)` 返回 null 的行为相反，迁移时极易踩。**追问：为什么连查询都拒绝 null？** 不可变集合契约里根本不存在 null，查询 null 被视为编程错误而非「查无此元素」，直接 fail-fast。

### 3.3 SetN/MapN 开放寻址与 SALT 迭代顺序随机化

**结论**：`Set.of`/`Map.of`（≥3 元素）的迭代顺序**每次 JVM 启动都可能不同**，这是**故意设计**，目的是让「依赖迭代顺序」的 bug 尽早暴露。不要依赖其顺序，需要确定顺序用 `LinkedHashSet`/`LinkedHashMap` 或 `List`。

**机制（JDK 21）**：`SetN` 用**开放寻址 + 线性探测**哈希表，表长 `EXPAND_FACTOR(2) * n`：

```java
// ImmutableCollections.SetN#probe（JDK 21）
private int probe(Object pe) {
    int idx = Math.floorMod(pe.hashCode(), elements.length);   // 起始槽位
    while (true) {
        E ee = elements[idx];
        if (ee == null) return -idx - 1;        // 空槽：返回插入位（负数编码）
        else if (pe.equals(ee)) return idx;     // 命中：返回槽位
        else if (++idx == elements.length) idx = 0;   // 线性探测，环形
    }
}
```

注意 JDK 21 的 `probe` **不再用盐扰动哈希**——元素存放位置由 `hashCode` 确定性地决定。随机化发生在**迭代器**：

```java
// SetNIterator 构造器：起始下标由 SALT32L 随机决定
idx = (int) ((SALT32L * elements.length) >>> 32);   // 落在 [0, len-1]
// next() 里按 REVERSE 决定前进方向（++idx 或 --idx），跳过 null 槽
```

盐的初始化（`ImmutableCollections` 静态块，JDK 21）：

```java
long color = 0x243F_6A88_85A3_08D3L;        // π 的一个切片
long seed = CDS.getRandomSeedForDumping();  // -Xshare:dump 时由 VM 给确定种子
if (seed == 0) seed = System.nanoTime();    // 正常运行：纳秒时间
SALT32L = (int) ((color * seed) >> 16) & 0xFFFF_FFFFL;   // 取乘积中段 32 位
REVERSE = (SALT32L & 1) == 0;               // 最低位决定迭代方向
```

`SALT32L` 每 JVM 启动算一次、终生不变，所以**同一进程内**多次 `Set.of(1,2,3)` 顺序一致，**跨进程**则不同。`MapN` 同理（`table` 存键值对，`MapNIterator` 起始 `idx = (int)((SALT32L * (table.length>>1))>>>32)<<1`，步长 2）。

```mermaid
flowchart LR
    H["hashCode"] --> P["probe: floorMod(hash, len)<br/>线性探测找空槽"]
    P --> T["elements 表<br/>存放位置确定性"]
    S["SALT32L（每 JVM 一次）"] --> I["迭代器起始下标随机"]
    R["REVERSE（SALT 最低位）"] --> D["迭代方向随机"]
    T --> I
    I --> O["迭代顺序：跨 JVM 不同"]
    D --> O
```

**跨版本差异**（核对 `jdk10u`/`src11`/`jdk16u`）：JDK 10/11 用 `int SALT = (int)((nt>>>32)^nt)`，且 `probe` 里是 `Math.floorMod(pe.hashCode() ^ SALT, len)`——**存放位置本身**就被盐随机化；JDK 16+ 改为存放确定、仅迭代起点/方向随机。两种方案都达到「跨 JVM 顺序不同」的效果，但机制不同。**任务清单提到的 `SALT32R` 在已核对的 10/11/16/17/21/23 版本中均不存在**，只有 `int SALT`（10/11）或 `SALT32L`+`REVERSE`（16+）。

```text
# 可运行（JDK 21.0.6，DemoOrder 连跑三次）
Set.of(1..8) = [8, 7, 6, 5, 4, 3, 2, 1] | Set.of(1,2) = [1, 2]
Set.of(1..8) = [1, 2, 3, 4, 5, 6, 7, 8] | Set.of(1,2) = [2, 1]
Set.of(1..8) = [4, 5, 6, 7, 8, 1, 2, 3] | Set.of(1,2) = [2, 1]
```

**边界/代价**：① `Set12`（1~2 元素）顺序也受 `REVERSE` 影响，同样跨 JVM 不稳定；② `SetN.toArray()` 内部走迭代器，所以**数组顺序也随机**（实测 `Set.of(1..6).toArray()=[5,6,1,2,3,4]`）；③ 随机化只针对 `of` 工厂创建的不可变集合，`HashSet`/`HashMap` 的迭代顺序不受影响（它们由哈希表结构决定，同一 JDK 内确定）。**实践**：Elasticsearch 曾因代码隐式依赖 `Map.of` 迭代顺序而难以复现 bug（core-libs-dev 2023 讨论）；需要可复现顺序时，显式排序或用 `LinkedHashMap`，不要指望 `of`。

### 3.4 mutator 全抛 UOE

`AbstractImmutableCollection`/`AbstractImmutableList`/`AbstractImmutableMap` 把**所有** mutator 覆写为 `throw uoe()`（`ImmutableCollections#uoe` 返回 `new UnsupportedOperationException()`）：

| 层 | 抛 UOE 的方法 |
| --- | --- |
| Collection 层 | `add`/`addAll`/`clear`/`remove`/`removeAll`/`removeIf`/`retainAll` |
| List 层 | `add(int)`/`addAll(int)`/`remove(int)`/`set`/`sort`/`replaceAll` |
| Map 层 | `put`/`putAll`/`putIfAbsent`/`remove`/`replace`/`replaceAll`/`compute*`/`merge` |
| 迭代器 | `ListItr.remove`/`set`/`add` 全 UOE |

实测（JDK 21.0.6，Demo1ThreeLevels）：`List.of(3,1,2)` 上 `add`/`set`/`sort`/`removeIf`/`replaceAll`/`clear` 全部抛 UOE。

**追问：`List.of` 能不能 sort？** 不能，`sort` 抛 UOE。要排序先拷贝：`List.of(3,1,2).stream().sorted().toList()`，或 `new ArrayList<>(List.of(3,1,2))` 再 sort。`Collections.emptyList().sort(null)` 反而是**空操作不抛**（见 9.3），两者别混。

### 3.5 List.of() 与 Collections.emptyList()

| 维度 | `List.of()` | `Collections.emptyList()` |
| --- | --- | --- |
| 实现类 | `ImmutableCollections$ListN`（`EMPTY_LIST`） | `Collections$EmptyList` |
| 单例 | 是（`List.of()==List.of()` true） | 是（`emptyList()==emptyList()` true） |
| 两者 `==` | **false**（不同类） | — |
| 两者 `equals` | true（都空） | — |
| `clear()` | **抛 UOE** | **空操作，不抛**（实测） |
| `sort(null)` | 抛 UOE | 空操作，不抛 |
| null 元素 | 拒绝 | 允许（`singletonList(null)` 同理） |
| 序列化 | `CollSer` 代理 | `readResolve` 还原单例 |

**边界**：`emptyList()` 的 `clear`/`sort`/`replaceAll`/`removeIf` 是「无害空操作」（因为本来就空，改了也没意义），而 `List.of()` 严格抛 UOE。这是「严格不可变」与「空集合优化」的语义差，JDK 21 源码 `EmptyList#clear(){}` 直接空方法体。

### 3.6 Map.of 重载上限与 Map.entry

`Map.of` 提供 **11 个重载**：`of()` + `of(k1,v1)` … `of(k1..k10,v1..v10)`（最多 **10 对**）。超过 10 对用 `Map.ofEntries(Map.entry(k,v), ...)`：

```java
// 可运行（JDK 21.0.6，Demo1ThreeLevels）
Map<Integer,Integer> big = Map.ofEntries(Map.entry(1,1), /* … */ Map.entry(11,11));
// class=ImmutableCollections$MapN, size=11
// Map.ofEntries(Map.entry(1,1), Map.entry(1,2));  // IllegalArgumentException: duplicate key: 1
```

`Map.entry(k,v)`（JDK 9）返回 `KeyValueHolder`——**不可变** Entry，`setValue` 抛 UOE，**拒绝 null**，且**不可序列化**（实测 `NotSerializableException: java.util.KeyValueHolder`）。对比：

| Entry 实现 | 可变性 | null | 序列化 | `setValue` |
| --- | --- | --- | --- | --- |
| `Map.entry(k,v)` → `KeyValueHolder` | 不可变 | 拒绝 | **不可** | UOE |
| `AbstractMap.SimpleEntry` | **可变** | 允许 | 可 | OK，返回旧值 |
| `AbstractMap.SimpleImmutableEntry` | 不可变 | 允许 | 可 | UOE |

**实践**：`Map.ofEntries` 的入参 Entry 会被**拷贝键值**进 `MapN`，所以传 `SimpleEntry` 也行，但传 `Map.entry` 更契合不可变语义。需要可序列化 Entry 用 `SimpleImmutableEntry`。

### 3.7 序列化：统一 CollSer 代理

**结论**：不可变集合不直接序列化自身字段，而是 `writeReplace` 替换成统一的 `java.util.CollSer` 代理，把**实现类名从序列化形式里彻底隐藏**——反序列化时按 tag 重建，未来换实现不破坏兼容。

```java
// ImmutableCollections.ListN（JDK 21）
private Object writeReplace() {
    return new CollSer(allowNulls ? CollSer.IMM_LIST_NULLS : CollSer.IMM_LIST, elements);
}
private void readObject(ObjectInputStream in) throws InvalidObjectException {
    throw new InvalidObjectException("not serial proxy");   // 禁止绕过代理直接反序列化
}
```

`CollSer`（`serialVersionUID=6309168927139932177L`）用 tag 区分类型：`IMM_LIST=1`、`IMM_SET=2`、`IMM_MAP=3`、`IMM_LIST_NULLS=4`（允许 null 的 List，即 `Stream.toList` 产物）。`readResolve` 按 tag 调对应工厂重建。`SetN`/`MapN` 的 `writeReplace` 会先把开放寻址表里的 null 槽**压缩**成紧凑数组再交给 `CollSer`。

```java
// 可运行（JDK 21.0.6，Demo1ThreeLevels）：序列化流里出现的类
// List.of(1,2,3)        → [java.util.CollSer, java.lang.Integer]
// Stream.toList()       → [java.util.CollSer, java.lang.Integer]
// unmodifiableList(AL)  → [Collections$UnmodifiableList, java.util.ArrayList, Integer]
// Arrays.asList         → [java.util.Arrays$ArrayList, Integer]
// round-trip Stream.of(1,null).toList() → [1, null]，仍是 ListN，indexOf(null)=1
```

**版本**：JDK 10/11/21 源码均确认用统一 `CollSer`（`jdk10u` raw、`src11`、`src21`）；JDK 9 初版序列化实现未逐版核实。**边界**：`List.of(...).subList(...)`（`ImmutableCollections$SubList`）与 `reversed()`（`ReverseOrderListView`）**不可序列化**（实测 `NotSerializableException`）——要序列化先 `List.copyOf`。

---

## 4. copyOf 家族（JDK 10）：幂等快照

### 4.1 幂等性：已是不可变直接返回 this

**结论**：`List.copyOf`/`Set.copyOf`/`Map.copyOf`（JDK 10）对**已经是不可变实现**的入参直接返回原实例（不拷贝），否则拷贝一份并拒绝 null。这是「防御性拷贝」的标准写法，取代 `Collections.unmodifiableList(new ArrayList<>(list))`。

```java
// JDK 21 ImmutableCollections#listCopy
static <E> List<E> listCopy(Collection<? extends E> coll) {
    if (coll instanceof List12 || (coll instanceof ListN<?> c && !c.allowNulls)) {
        return (List<E>) coll;                  // 已不可变且拒绝 null：返回原实例
    } else if (coll.isEmpty()) {
        return List.of();
    } else {
        return (List<E>) List.of(coll.toArray());   // 拷贝 + 拒绝 null
    }
}
```

```java
// 可运行（JDK 21.0.6，Demo1ThreeLevels）
List<Integer> src = List.of(1, 2);
List.copyOf(src) == src;                         // true
List.copyOf(new ArrayList<>(src)) == src;        // false（拷贝了）
List.copyOf(Stream.of(1,2).toList()) == …;       // false！见下
Set<Integer> s = Set.of(1,2); Set.copyOf(s) == s;          // true（返回入参原实例）
Map<Integer,Integer> m = Map.of(1,1); Map.copyOf(m) == m;  // true
// 注意：带元素的 Set.of/Map.of 每次调用都新建实例，不能写成 Set.copyOf(Set.of(1,2))==Set.of(1,2)（那是 false）
```

**关键边界**：`List.copyOf` 的快速路径要求 `ListN.allowNulls==false`。`Stream.toList()` 产物是 `allowNulls==true` 的 `ListN`，所以 **`List.copyOf(stream.toList())` 不会返回原实例**，而是重新拷贝并拒绝 null（实测 false）。若流里有 null，`List.copyOf` 直接 NPE。这是「`Stream.toList` 允许 null、`copyOf` 拒绝 null」语义差的直接体现。

| 入参 | `List.copyOf` 行为 |
| --- | --- |
| `List.of(...)` / `List12` / `ListN(allowNulls=false)` | 返回原实例 |
| `Stream.toList()`（`ListN allowNulls=true`） | **拷贝**，含 null 则 NPE |
| `ArrayList`/`Arrays.asList`/`unmodifiableList` 视图 | 拷贝，含 null 则 NPE |
| 空集合 | 返回 `List.of()`（`EMPTY_LIST`） |

`Set.copyOf` 判 `instanceof AbstractImmutableSet`、`Map.copyOf` 判 `instanceof AbstractImmutableMap`，命中即返回原实例。

### 4.2 Set.copyOf 不保序

**结论**：`Set.copyOf` **不保留**源集合的迭代顺序——它把元素塞进 `SetN` 的开放寻址表，按探测槽位存放，迭代顺序由 SALT 随机化（3.3）。要保序去重，用 `Collections.unmodifiableSet(new LinkedHashSet<>(...))`。

```java
// JDK 21 Set#copyOf
static <E> Set<E> copyOf(Collection<? extends E> coll) {
    if (coll instanceof ImmutableCollections.AbstractImmutableSet) return (Set<E>) coll;
    else if (coll.isEmpty()) return Set.of();
    else return (Set<E>) Set.of(new HashSet<>(coll).toArray());   // 先 HashSet 去重，再 Set.of
}
```

```java
// 可运行（JDK 21.0.6，Demo1ThreeLevels）
Set<String> linked = new LinkedHashSet<>(List.of("aa","bb","cc","dd","ee","ff","gg","hh"));
// linked 迭代:        [aa, bb, cc, dd, ee, ff, gg, hh]（插入序）
// Set.copyOf(linked): [cc, dd, ee, ff, gg, hh, aa, bb]（随机，且每次 JVM 不同）
// unmodifiableSet(new LinkedHashSet<>(linked)): [aa, bb, cc, dd, ee, ff, gg, hh]（保序）
```

**机制**：`Set.copyOf` 先 `new HashSet<>(coll)` 去重（所以源含重复元素也 OK，实测 `Set.copyOf(Arrays.asList("a","a","b"))` 成功），再 `Set.of(...)` 进 `SetN`。两步都不保序。**追问：`Set.copyOf(List)` 会去重吗？** 会，经 `HashSet`；但 `List.copyOf(List)` 不去重（List 允许重复）。

### 4.3 Map.copyOf 与 Map.of 的顺序语义

`Map.copyOf` 走 `Map.ofEntries(map.entrySet().toArray(new Entry[0]))`，最终进 `MapN`——迭代顺序同样 SALT 随机化，**不保留** `LinkedHashMap` 的插入序。`Map.of` 本身也是 `MapN`（≥2 对），顺序随机。两者在「不保序」上一致，区别只在入口：`of` 接字面量键值对，`copyOf` 接已有 Map 并做幂等快照。

```java
// 可运行（JDK 21.0.6，Demo1ThreeLevels）
// LinkedHashMap 迭代:  [one, two, three, four, five, six]
// Map.copyOf 迭代:     [three, two, four, five, one, six]（随机）
```

**实践**：需要「不可变 + 保序」的 Map，JDK 21 没有直接工厂，用 `Collections.unmodifiableMap(new LinkedHashMap<>(src))`（视图，但底层是你独占的拷贝，等效快照）；或接受 `Map.copyOf` 的随机序。保序 LRU 场景见 [LinkedHashMap 与 LRU](linkedhashmap-and-lru.md)。

### 4.4 防御性拷贝惯用法

```java
// 推荐（JDK 10+）：构造时快照，外部改源不影响内部
public final class Config {
    private final List<String> hosts;
    public Config(List<String> hosts) { this.hosts = List.copyOf(hosts); }  // 拒绝 null、幂等
    public List<String> hosts() { return hosts; }   // 真不可变，可直接返回
}
// 旧写法（JDK 8）：Collections.unmodifiableList(new ArrayList<>(hosts)) —— 两步、且仍是视图语义
```

**边界**：`copyOf` 是**浅拷贝**——元素引用被复制，元素对象自身若可变，内部状态仍可被外部改（见第 10 章）。要深不可变，元素也得是不可变类型（String、record、包装类）。

---

## 5. Collections.unmodifiable*：只读装饰器

### 5.1 装饰器实现

**结论**：`Collections.unmodifiableList/Set/Map` 返回**只读视图装饰器**：读操作透传底层（read-through），写操作抛 UOE，迭代器的 `remove` 也抛 UOE。它**不拷贝**底层，底层变了视图立刻可见。模式角度见 [设计模式巡礼](../../../design-patterns/patterns-in-jdk.md) §5.2，本文补实现细节。

```java
// JDK 21 Collections$UnmodifiableCollection（L1052）
final Collection<? extends E> c;                 // 持有底层引用
public int size() { return c.size(); }           // 读透传
public Iterator<E> iterator() {
    return new Iterator<>() {
        private final Iterator<? extends E> i = c.iterator();
        public boolean hasNext() { return i.hasNext(); }
        public E next() { return i.next(); }
        public void remove() { throw new UnsupportedOperationException(); }   // 迭代器也禁写
    };
}
public boolean add(E e) { throw new UnsupportedOperationException(); }
```

`UnmodifiableList` 额外把 `set`/`add(int)`/`remove(int)`/`sort`/`replaceAll`/`listIterator` 的写全封死；`subList` 返回 `new UnmodifiableList<>(list.subList(...))`——**包的是底层的 subList 视图**，所以底层结构修改后，这个只读 subList 照样 CME（见 7.7）。`UnmodifiableMap` 的 `keySet`/`entrySet`/`values` 是懒加载的只读视图，`entry.setValue` 也抛 UOE（实测）。

### 5.2 快速路径：只认自己的包装类

**结论**：JDK 21 的 `unmodifiableList`/`unmodifiableMap` 有「已包装则返回原实例」的快速路径，但**只认 `Collections` 自己的包装类**，**不认 `List.of` 等不可变集合**。所以 `unmodifiableList(List.of(...))` 仍会新建一层包装。

```java
// JDK 21 Collections#unmodifiableList（L1472）
public static <T> List<T> unmodifiableList(List<? extends T> list) {
    if (list.getClass() == UnmodifiableList.class
            || list.getClass() == UnmodifiableRandomAccessList.class) {
        return (List<T>) list;                   // 已是自己的包装：返回原实例
    }
    return (list instanceof RandomAccess ?
            new UnmodifiableRandomAccessList<>(list) : new UnmodifiableList<>(list));
}
// unmodifiableMap 同理，只判 m.getClass()==UnmodifiableMap.class
// 源码注释：Not checking for subclasses because of heap pollution and information leakage.
```

```java
// 可运行（JDK 21.0.6，Demo1ThreeLevels）
unmodifiableList(List.of("x","y")) == List.of("x","y");        // false！仍包了一层
unmodifiableList(unmodifiableList(l)) == unmodifiableList(l);  // true（自己的包装类）
unmodifiableMap(Map.of("a","b")) == Map.of("a","b");           // false
```

**版本归属**（核对）：JDK 8/11 **无**此快速路径（`src8`/`src11` 直接 `new`）；JDK 17/21 **有**（`jdk17u` raw、`src21`）。确切引入版本未逐版核实，落在 12~17 区间。**纠正一个常见误解**：快速路径不是「对不可变入参返回原实例」，而是「避免对自己的包装类重复包装」；`List.of` 入参照样被包。`@implNote This method may return its argument if the argument is already unmodifiable` 里的「unmodifiable」指的是 `Collections` 自己的包装类。

**边界/代价**：用 `getClass()==` 精确匹配而非 `instanceof`，是为了**防止子类冒充**（heap pollution / 信息泄漏）——若用 `instanceof`，恶意子类可伪装成 `UnmodifiableList` 绕过包装。这是安全考量，不是性能疏忽。

### 5.3 与 synchronizedList 的组合顺序

**结论**：`unmodifiable` 与 `synchronized` 都是装饰器，组合顺序决定「锁在哪一层、写保护在哪一层」，但**两者都不能让底层变线程安全或真不可变**。

```java
// 可运行（JDK 21.0.6，Demo1ThreeLevels）
List<String> mutable = new ArrayList<>(List.of("a"));
List<String> syncThenRo = Collections.unmodifiableList(Collections.synchronizedList(mutable));
List<String> roThenSync = Collections.synchronizedList(Collections.unmodifiableList(mutable));
// syncThenRo class = Collections$UnmodifiableRandomAccessList（外层只读）
// roThenSync class = Collections$SynchronizedRandomAccessList（外层同步）
// 两者 add 都抛 UOE（只读层在内或在外都挡写）
mutable.add("b");
// 两者都看得见 [a, b]（底层透传）
```

| 组合 | 外层 | 写保护 | 同步 | 迭代安全吗 |
| --- | --- | --- | --- | --- |
| `unmodifiable(synchronized(l))` | 只读 | 有 | 内层方法级 | **否**：只读层迭代器透传，仍需手动同步底层 |
| `synchronized(unmodifiable(l))` | 同步 | 内层 | 外层方法级 | **否**：同步层迭代器仍透传，需手动 `synchronized` |

**机制**：`SynchronizedCollection#iterator()` 直接 `return c.iterator()`，源码注释 `// Must be manually synched by user!`——同步包装**不**把迭代器包进锁。所以无论怎么组合，迭代都要手动同步（见 9.1）。**实践**：要「线程安全 + 只读」，正确做法是 `List.copyOf`（真不可变即线程安全），而不是叠两个装饰器。并发语义详见 [集合的线程安全选型](thread-safe-collections-selection.md)。

### 5.4 collectingAndThen 的只读收集

```java
// 可运行（JDK 21.0.6，Demo2Stream）
List<String> l = stream.collect(Collectors.collectingAndThen(
        Collectors.toList(), Collections::unmodifiableList));
// class = Collections$UnmodifiableRandomAccessList（视图，不是 ImmutableCollections）
```

这是 JDK 8 时代「收集成只读 List」的惯用法，但产物是**装饰器视图**（底层 ArrayList 仍被引用，只是外部拿不到），不是真不可变。JDK 10+ 直接用 `Collectors.toUnmodifiableList()`（真不可变、拒绝 null），JDK 16+ 用 `Stream.toList()`（真不可变、允许 null）。三者区别见第 6 章。

---

## 6. Stream 与 Collectors 的三种 List（必考）

### 6.1 对比总表

| 维度 | `Collectors.toList()` | `Stream.toList()`（JDK 16） | `Collectors.toUnmodifiableList()`（JDK 10） |
| --- | --- | --- | --- |
| 返回类型 | `ArrayList`（Javadoc 不保证，实现是） | `ImmutableCollections$ListN`（`allowNulls=true`） | `List12`/`ListN`（`allowNulls=false`） |
| 可变性 | **可变**（add/set OK） | 不可变（UOE） | 不可变（UOE） |
| null 元素 | **允许** | **允许** | **拒绝**（NPE） |
| 相遇顺序 | 保留 | 保留 | 保留 |
| 空流产物 | 新 `ArrayList` | `EMPTY_LIST_NULLS`（`≠List.of()`） | `List.of()`（`==List.of()` true） |
| 实现锚点 | `Collectors#toList` | `ReferencePipeline#toList` | `Collectors#toUnmodifiableList` |
| 引入版本 | 8 | 16 | **10**（非 9） |

> **重要纠正**：`Collectors.toUnmodifiableList/Set/Map` 是 **JDK 10** 引入（`@since 10`，Oracle JDK 10 Javadoc「Since: 10」，JDK 9 Javadoc 方法表里**没有**这三个方法），且**从引入起就是真不可变 + 拒绝 null**（`jdk10u` 源码 finisher 即 `List.of(list.toArray())`）。「JDK 9 引入、委托 unmodifiable 视图、允许 null，JDK 10 才改真不可变」的说法**不成立**。本主题 [summary](summary.md) 10.6 已按此口径标注为 JDK 10。

### 6.2 Stream.toList 源码：SharedSecrets 信任数组

**结论**：`Stream.toList()`（JDK 16）返回**不可变但允许 null** 的 List。接口默认实现是只读视图，但 `ReferencePipeline` 覆写为走 `SharedSecrets` 的「信任数组」路径，直接构造 `ImmutableCollections.ListN`。

```java
// JDK 21 Stream#toList 接口默认（@implSpec，L1197）
default List<T> toList() {
    return (List<T>) Collections.unmodifiableList(new ArrayList<>(Arrays.asList(this.toArray())));
}
// JDK 21 ReferencePipeline#toList 覆写（L626）—— 实际走这条
public List<P_OUT> toList() {
    return SharedSecrets.getJavaUtilCollectionAccess()
                        .listFromTrustedArrayNullsAllowed(this.toArray());
}
// ImmutableCollections#listFromTrustedArrayNullsAllowed
static <E> List<E> listFromTrustedArrayNullsAllowed(Object... input) {
    assert input.getClass() == Object[].class;
    if (input.length == 0) return (List<E>) EMPTY_LIST_NULLS;
    else return new ListN<>((E[]) input, true);   // allowNulls=true，复用数组不拷贝
}
```

**机制**：`this.toArray()` 产生的数组是流内部新建的、调用方拿不到引用（「信任数组」），所以可以**直接复用**为 `ListN` 的存储，省一次防御性拷贝。`allowNulls=true` 让 `indexOf`/`lastIndexOf` 不拒绝 null 查询，序列化走 `IMM_LIST_NULLS` tag。`SharedSecrets` 是 JDK 内部跨包访问私有方法的机制（`java.util` 与 `java.util.stream` 之间）。

```java
// 可运行（JDK 21.0.6，Demo2Stream）
Stream.of("b","a").toList();                 // [b, a]，class ListN
Stream.of(null,"a").toList();                // [null, a] —— 允许 null！
// Stream.of("a").toList().add("c");         // UnsupportedOperationException
Stream.empty().toList() == List.of();        // false（EMPTY_LIST_NULLS vs EMPTY_LIST）
Stream.empty().toList().equals(List.of());   // true
```

**边界**：`Stream.toList` 的不可变是**规范承诺**（Javadoc「The returned List is unmodifiable」），而 `Collectors.toList` 的可变性**不做保证**（Javadoc「no guarantees on the type, mutability, serializability」）——今天返回 ArrayList，明天可能换，所以**不要依赖 `Collectors.toList()` 的可变性**，要可变就显式 `toCollection(ArrayList::new)`。

### 6.3 Collectors.toUnmodifiableList 的版本与实现

```java
// JDK 11 Collectors#toUnmodifiableList（@since 10）
list -> (List<T>) List.of(list.toArray())          // finisher：真不可变、拒绝 null
// JDK 21 改为 SharedSecrets + 信任校验
list -> {
    if (list.getClass() == ArrayList.class) {      // 确保是可信 ArrayList
        return SharedSecrets.getJavaUtilCollectionAccess().listFromTrustedArray(list.toArray());
    } else { throw new IllegalArgumentException(); }
}
```

`listFromTrustedArray`（`allowNulls=false`）对每个元素 `requireNonNull`，所以 null 元素 NPE。空流 → `EMPTY_LIST`（`==List.of()` true，实测）。`toUnmodifiableSet` finisher 是 `Set.of(set.toArray())`，`toUnmodifiableMap` 是 `collectingAndThen(toMap(...), map -> Map.ofEntries(map.entrySet().toArray(new Entry[0])))`。

```java
// 可运行（JDK 21.0.6，Demo2Stream）
Stream.of(null,"a").collect(toUnmodifiableList());   // NullPointerException
Stream.of("b","a").collect(toUnmodifiableList());    // [b, a]，class List12
Stream.empty().collect(toUnmodifiableList()) == List.of();   // true
```

**追问：`Stream.toList` 和 `toUnmodifiableList` 等价吗？** **不等价**——前者允许 null，后者拒绝（summary 10.6 已明确两者不等价）。要允许 null 的不可变 List 用 `Stream.toList`；要拒绝 null 的用 `toUnmodifiableList`。

### 6.4 Collectors.toMap：重复键、null、顺序

**结论**：`toMap` 默认用 `HashMap`（**不保序**），重复键抛 `IllegalStateException`，null value 抛 NPE（null key 允许）。要保序传 `LinkedHashMap::new`，要处理重复传 merge 函数。

```java
// JDK 21 Collectors#uniqKeysMapAccumulator
K k = keyMapper.apply(element);
V v = Objects.requireNonNull(valueMapper.apply(element));   // null value → NPE
V u = map.putIfAbsent(k, v);
if (u != null) throw duplicateKeyException(k, u, v);
// duplicateKeyException: "Duplicate key %s (attempted merging values %s and %s)"
```

```java
// 可运行（JDK 21.0.6，Demo2Stream）
// 重复键：IllegalStateException: Duplicate key Ann (attempted merging values SH and BJ)
// null value：NullPointerException；null key：OK（HashMap 允许）
Stream.of("a","b","a").collect(toMap(s->s, s->1, Integer::sum));   // {a=2, b=1}
// 默认 HashMap keySet: [Ann, Bob, Dee, Cid]（不保序）
// LinkedHashMap::new keySet: [Ann, Bob, Cid, Dee]（保序）
```

**跨版本差异**（核对 `src8` vs `src21`）：JDK 8 的 `toMap` 累加器走 `map.merge(k,v,mergeFunction)`，重复键消息是 `throwingMerger` 的 `"Duplicate key %s"`（**%s 是第一个 value**，实测 JDK 8 输出 `Duplicate key 1`）；JDK 9+ 改为 `putIfAbsent` + 显式 `requireNonNull`，消息变成 `"Duplicate key %s (attempted merging values %s and %s)"`（**%s 是 key**）。null value 的 NPE 在 JDK 8 来自 `HashMap.merge` 不接受 null value，JDK 9+ 来自显式 `requireNonNull`——现象相同，机制不同。

| 需求 | 写法 |
| --- | --- |
| 处理重复键 | `toMap(k, v, (a,b)->a)` 或 `Integer::sum` |
| 保序 | `toMap(k, v, merge, LinkedHashMap::new)` |
| 并发 | `toConcurrentMap(...)`（返回 `ConcurrentHashMap`） |
| value 可能 null | 不用 `toMap`，改 `forEach` 手动建 Map 或 `HashMap::new` + `collect` 自定义 |

### 6.5 其他收集器返回类型与可变性

| 收集器 | 返回类型 | 可变性 | 顺序 | 版本 |
| --- | --- | --- | --- | --- |
| `toList()` | `ArrayList` | 可变 | 相遇序 | 8 |
| `toSet()` | `HashSet` | 可变 | **无序**（`CH_UNORDERED_ID`） | 8 |
| `toCollection(sup)` | 由 supplier 定 | 由 supplier 定 | 由 supplier 定 | 8 |
| `toMap(...)` | `HashMap` | 可变 | 不保序 | 8 |
| `toConcurrentMap(...)` | `ConcurrentHashMap` | 可变 | 不保序 | 8 |
| `groupingBy(f)` | `HashMap<K,ArrayList>` | 可变 | key 不保序 | 8 |
| `groupingBy(f, LinkedHashMap::new, down)` | `LinkedHashMap` | 可变 | key 保序 | 8 |
| `toUnmodifiableList/Set/Map` | `ImmutableCollections` | 不可变 | List 保序 / Set 随机 | **10** |
| `teeing(c1,c2,merger)` | 由 merger 定 | — | — | **12** |

`teeing`（JDK 12）把流同时喂给两个收集器再合并结果，一句话：`teeing(maxBy(...), minBy(...), (max,min)->max-min)` 算极差（实测 `teeing` 输出 30）。`groupingBy` 默认 downstream 是 `toList()`（可变 ArrayList），要不可变分组用 `groupingBy(f, toUnmodifiableList())`。

---

## 7. subList 视图的坑

### 7.1 ArrayList.SubList 结构：JDK 8 vs 11+

**结论**：`ArrayList#subList` 返回**视图** `ArrayList$SubList`，不是拷贝。JDK 21 是静态嵌套类，持 `root`（最外层 ArrayList）/`parent`（上一级 SubList）/`offset`/`size`/`modCount`；任何操作前比对 `root.modCount != modCount`，不等即 CME。结构细节与 modCount 联动已在 [List 深入](arraylist-and-linkedlist.md) §5.4 逐行走读，本文不复述，只聚焦「坑」与跨版本差异。

| 维度 | JDK 8 | JDK 11+（含 21） |
| --- | --- | --- |
| 类形态 | **非静态内部类** `private class SubList` | 静态嵌套类 `private static class SubList` |
| 字段 | `parent`/`parentOffset`/`offset`/`size` | `root`/`parent`/`offset`/`size` |
| modCount 比对 | `ArrayList.this.modCount`（内部类隐式持最外层） | `root.modCount`（显式 root 引用） |
| 结构修改同步 | 逐级委托 `parent.add(...)` 隐式沿链 | `updateSizeAndModCount` 显式沿 parent 链 |
| `get` | 经委托读最外层数组 | 直接 `root.elementData[offset+index]` |
| Serializable | **否** | **否** |

### 7.2 原 list 结构性修改 → 视图操作 CME

**结论**：拿到 subList 后，若**绕过视图**直接改原 list 的结构（add/remove/clear），之后对旧 subList 的**任何**操作（get/size/迭代/甚至拷贝构造）都抛 `ConcurrentModificationException`。注意：**修改原 list 本身不抛异常，异常发生在访问视图时**。

```java
// 可运行（JDK 21.0.6，Demo3SubList）
List<Integer> list = new ArrayList<>(List.of(0,1,2,3,4,5));
List<Integer> sub = list.subList(1,4);     // [1,2,3]
list.add(6);                                // 绕过视图改原 list（这一步不抛）
// sub.get(0);                              // ConcurrentModificationException
// sub.size();                              // ConcurrentModificationException
// for (int i : sub) {}                     // ConcurrentModificationException
// new ArrayList<>(sub);                    // ConcurrentModificationException（拷贝构造也迭代视图！）
List<Integer> fresh = list.subList(0,3);    // 重新获取即可恢复
```

```mermaid
sequenceDiagram
    participant U as 调用方
    participant R as root ArrayList
    participant S as sub 视图
    U->>S: subList(1,4)
    S->>R: 记录 modCount = root.modCount
    U->>R: list.add(6)（绕过视图）
    R->>R: modCount++（sub 的 modCount 没变）
    U->>S: sub.get(0)
    S->>R: checkForComodification()
    R-->>S: root.modCount != sub.modCount
    S-->>U: 抛 ConcurrentModificationException
```

**边界**：`root.set(i,x)` **不**递增 modCount（非结构修改），所以 set 后旧 subList 仍可用。`subList.clear()` 是区间删除惯用法，等价 `root.removeRange(from,to)`，通过视图做所以同步 modCount，不 CME。

### 7.3 视图写透与嵌套 subList

通过视图做的修改**写透**回 root，并沿 parent 链同步 size/modCount：

```java
// 可运行（JDK 21.0.6，Demo3SubList）
sub.set(0,100);          // root 变 [0,100,2,3,4,5]
sub.add(77);             // root 变 [0,100,2,3,77,4,5]，sub.size 3→4
List<Integer> subSub = sub2.subList(1,3);
subSub.add(99);          // 嵌套视图写透：sub2 与 root 都变，沿链同步
```

### 7.4 序列化：SubList 不可序列化

**结论**：`ArrayList$SubList` **不实现 Serializable**（JDK 8 与 21 皆然），直接序列化抛 `NotSerializableException`。`Collections.unmodifiableList(l).subList(...)` 也不行——它内部包的还是 `ArrayList$SubList`。

```java
// 可运行（JDK 21.0.6 Demo3SubList / JDK 8u202 Demo8Legacy）
// serialize list.subList(1,3)                    → NotSerializableException: java.util.ArrayList$SubList
// serialize unmodifiableList(l).subList(1,3)     → NotSerializableException: java.util.ArrayList$SubList
// serialize List.copyOf(l.subList(1,3))          → OK（CollSer 代理）
// serialize unmodifiableList(l)（整个，非 subList）→ OK
```

**实践**：要序列化区间，先 `List.copyOf(subList)` 或 `new ArrayList<>(subList)`（在 root 未变时）转成可序列化的独立 List。`ImmutableCollections$SubList`（`List.of(...).subList`）同样不可序列化（实测）。

### 7.5 暴露风险与拷贝时机

**结论**：把 `subList` 当返回值暴露给外部是危险的——它绑定原 list 的生命周期与 modCount，外部拿到后原 list 一改就 CME，且外部通过视图的写会**反向污染**原 list。正确做法是返回**拷贝**。

```java
// 反例：暴露视图
public List<Item> page(int from, int to) {
    return all.subList(from, to);     // 调用方拿到视图：all 一改就 CME，调用方写会污染 all
}
// 正例：返回快照（注意拷贝必须在 all 被结构修改之前完成）
public List<Item> page(int from, int to) {
    return new ArrayList<>(all.subList(from, to));   // 或 List.copyOf(...)（JDK 10，不可变）
}
```

**关键边界**：`new ArrayList<>(sub)` 的拷贝构造**会迭代视图**，所以若 root 已经结构修改过，拷贝这一步本身就 CME（7.2 实测）。拷贝必须在 root 变化**之前**做，或重新 `subList` 取新视图再拷贝。

### 7.6 List.of 的 subList：不可变视图

`List.of(...).subList(...)` 返回 `ImmutableCollections$SubList`（`AbstractImmutableList#subList` → `SubList.fromList`），持 `root`/`offset`/`size`，`get` 转发 `root.get(offset+index)`，mutator 全 UOE（继承）。它**不可序列化**，但**不会 CME**（root 本身不可变，modCount 恒定）。嵌套 subList 用 `fromSubList` **扁平化**（直接指向 `parent.root`，offset 累加），不像 ArrayList 那样保留 parent 链。

```java
// 可运行（JDK 21.0.6，Demo1ThreeLevels）
List.of("a","b","c").subList(0,2);     // class ImmutableCollections$SubList = [a,b]
// .add("z") / .set(0,"z")             // UnsupportedOperationException
List.copyOf(immutableSubList);          // 拷贝成 List12，可序列化
```

### 7.7 unmodifiableList.subList 与 LinkedList.subList

- `Collections.unmodifiableList(l).subList(a,b)` = `new UnmodifiableList<>(l.subList(a,b))`：只读，但**底层 subList 视图的 CME 照样透传**（实测 root add 后 `unmodifiableSubList.get(0)` 抛 CME）。只读 ≠ 免疫 CME。
- `LinkedList#subList` 继承 `AbstractList#subList`，是 `AbstractList$SubList` 视图，每步转发 `root.get(i)`（链表上 O(n)），root 结构修改后同样 CME（实测）。详见 [List 深入](arraylist-and-linkedlist.md) §5.4。
- `Arrays.asList(...).subList` 是 `AbstractList$RandomAccessSubList`：`set` 写穿回数组、`add` 抛 UOE（实测）。
- `Vector#subList` 也是 `AbstractList$SubList` 视图，root 改后 CME（实测）。

**统一结论**：「subList 是视图不是拷贝」对 ArrayList、LinkedList、Vector、Arrays.asList、List.of、unmodifiableList **全部成立**；差别只在底层结构与是否可写。要独立快照，永远显式拷贝。

---

## 8. toArray：三种情况与零长度惯用法

### 8.1 Collection#toArray() 与 toArray(T[]) 三种情况

**结论**：无参 `toArray()` 永远返回 `Object[]`（强转 `String[]` 抛 CCE）；`toArray(T[] a)` 按 `a` 的长度分三种情况，且**总是返回 safe 数组**（集合不持有其引用，调用方可自由改）。

| `a.length` 与 `size` | 行为 | 返回 |
| --- | --- | --- |
| `a.length < size` | `Arrays.copyOf` 新建一个 `a` 运行时类型的数组 | **新数组** |
| `a.length == size` | 填充 `a` | **a 本身** |
| `a.length > size` | 填充 `a`，并置 `a[size]=null` 作终止符 | **a 本身** |

Javadoc 原文（`Collection#toArray(T[])`，JDK 8 与 21 一致）：

> If this collection fits in the specified array with room to spare (i.e., the array has more elements than this collection), the element in the array immediately following the end of the collection is set to `null`. (This is useful in determining the length of this collection *only* if the caller knows that this collection does not contain any `null` elements.)

```java
// 可运行（JDK 21.0.6，Demo4ToArray）
List<String> list = List.of("a","b","c");
// (String[]) list.toArray();                 // ClassCastException: [Ljava.lang.Object; → [Ljava.lang.String;
list.toArray(new String[0]);                  // 新 String[3]，same? false
list.toArray(new String[3]);                  // 填充，same? true
String[] big = new String[5]; big[4]="X";
list.toArray(big);                            // [a, b, c, null, X]，same? true（a[3]=null 终止符，a[4] 保留）
```

`ArrayList#toArray(T[])`（JDK 21 L397）正是这三段的实现：`a.length<size` → `Arrays.copyOf(elementData,size,a.getClass())`；否则 `System.arraycopy` + `if(a.length>size) a[size]=null`。

### 8.2 零长度惯用法 toArray(new T[0])

**结论**：现代 JVM 上 **`toArray(new T[0])` 是推荐写法**，不慢于甚至快于 `toArray(new T[size])`。Effective Java 第 3 版第 54 条「Return empty collections or arrays, not nulls」讨论了这一惯用法；Aleksey Shipilëv 2016 基准（Arrays of Wisdom of the Ancients）给出 JVM 层依据。

**机制**（Shipilëv 实测结论，JDK 9b99，ArrayList size 100：`toArray()` 40.9ns、`new T[0]` 81.0ns、`new T[size]` 93.2ns）：

| 因素 | `new T[0]` | `new T[size]` |
| --- | --- | --- |
| 反射建数组 | `Array.newArray` 是 HotSpot intrinsic，**不慢** | 同 |
| 零初始化 | 内部新建数组可被 JVM **消除零初始化**（已知会被填满） | 外部数组先 `memset` 清零再被覆盖，**白写一遍** |
| size 预测 | 无需预读 size，**天然正确** | 需 `coll.size()`，若并发 resize 则**长度算错** |
| arraycopy | `checkcast_arraycopy_uninit` | `checkcast_arraycopy`（带类型检查） |

**边界/代价**：① 只要 `Object[]` 时，无参 `toArray()` 最快（向量化 `disjoint_arraycopy`），但类型是 `Object[]`；② 该基准是 2016 年数据，作者自述「性能建议有保质期」，但零长度惯用法在契约正确性上**永远安全**（不依赖 size 预测）；③ 缓存 `static final T[] EMPTY` 收益微小且语义有差（空集合每次返回同一数组），不建议自动替换。**实践**：默认 `toArray(new T[0])` 或 JDK 11 的 `toArray(T[]::new)`；不要为了「省一次分配」写 `new T[size]`，那反而可能更慢且并发下不安全。

### 8.3 toArray(IntFunction)（JDK 11）

**结论**：`Collection#toArray(IntFunction<T[]> generator)`（JDK 11）让 `toArray(String[]::new)` 成为可能。其**默认实现**是 `toArray(generator.apply(0))`——给 generator 传 **0**，等价于零长度惯用法。**`ArrayList` 没有覆写它**（JDK 11/21 均核对，无覆写）。

```java
// JDK 21 Collection#toArray(IntFunction)（L417，@since 11）
default <T> T[] toArray(IntFunction<T[]> generator) {
    return toArray(generator.apply(0));      // 传 0 → new String[0] → 走 8.1 的「太短」分支
}
```

```java
// 可运行（JDK 21.0.6，Demo4ToArray）
list.toArray(String[]::new);                 // String[3]
list.toArray(n -> new String[n*10]);         // 长度仍是 3！因为默认传 n=0，n*10=0，再按 size 新建
```

**追问：为什么 `toArray(n->new String[n*10])` 长度不是 30？** 因为默认实现给 generator 传的是 **0** 而非 size，`n*10=0`，随后 `toArray(new String[0])` 按实际 size 新建长度 3 的数组。这证明 ArrayList 走的是接口默认实现，没有「把 size 传给 generator」的覆写。

### 8.4 基本类型数组与 toArray 的拷贝语义

- `int[]` 不能直接 `toArray(Integer[])`：`List<Integer>` 的 `toArray()` 返回 `Object[]`，强转 `int[]`/`Integer[]` 都 CCE（实测）。正确：`Arrays.stream(nums).boxed().toArray(Integer[]::new)`。
- `toArray()` **总是拷贝**：改返回数组不影响集合（实测 `imm.toArray()[0]="z"` 后 `List.of` 不变）。`Arrays.asList(...).toArray()` 也返回 `Arrays.copyOf` 的新 `Object[]`，**不是**底层数组（实测两次 `toArray()` 不同引用）。
- `SetN.toArray()` 走迭代器，所以数组顺序也 SALT 随机化（3.3）。

---

## 9. synchronized* / checked* / empty / singleton / nCopies

### 9.1 synchronized* 迭代必须手动同步

**结论**：`Collections.synchronizedList/Map/Set` 每个方法 `synchronized(mutex)`，但**迭代不是单个方法**——迭代器直接透传底层，Javadoc 明确要求遍历集合视图时手动同步。并发语义（复合操作不原子、虚拟线程 pinning）归 [集合的线程安全选型](thread-safe-collections-selection.md)，本文只给实现锚点与最小说明。

```java
// JDK 21 Collections$SynchronizedCollection
public Iterator<E> iterator() { return c.iterator(); }   // Must be manually synched by user!
public Spliterator<E> spliterator() { return c.spliterator(); }   // 同样不包锁
public void forEach(Consumer<E> c) { synchronized(mutex){ this.c.forEach(c); } }   // 这个包了
```

Javadoc 原文（`Collections#synchronizedList`）：

> It is imperative that the user manually synchronize on the returned list when traversing it via Iterator, Spliterator or Stream:
> ```java
> synchronized (list) {
>     Iterator i = list.iterator(); // Must be in synchronized block
>     while (i.hasNext()) foo(i.next());
> }
> ```
> Failure to follow this advice may result in non-deterministic behavior.

**边界**：锁对象必须是**返回的包装对象**（不是底层 list）；`get` 再 `put` 的 check-then-act 即使每方法同步也不原子。要免手动同步，用 `CopyOnWriteArrayList` 或并发容器。

### 9.2 checked* 动态类型检查

`Collections.checkedList(list, String.class)` 返回 `CheckedCollection`，每次写入做运行时类型检查，类型不符抛 `ClassCastException`（实测消息：`Attempt to insert class java.lang.Integer element into collection with element type class java.lang.String`）。用途：定位**堆污染**（heap pollution）——当 raw type 或 unchecked 转换把错误类型塞进泛型集合时，checked 包装让错误在**写入点**立刻暴露，而非读取时莫名 CCE。它是调试工具，不是生产常态。

### 9.3 emptyList / singletonList / nCopies

| 工厂 | 实现类 | null | 可变性 | 序列化 | 特殊点 |
| --- | --- | --- | --- | --- | --- |
| `emptyList()` | `EmptyList` | 允许 | `clear`/`sort`/`replaceAll` **空操作不抛**；`add` UOE | `readResolve` 还原单例 | `==` 单例 true |
| `singletonList(o)` | `SingletonList` | **允许**（`singletonList(null)` OK） | `removeIf`/`replaceAll` UOE；`sort` 空操作 | 可 | size 恒 1 |
| `nCopies(n,o)` | `CopiesList` | 允许 | `set` UOE（继承 AbstractList） | 可 | `n<0` 抛 `IllegalArgumentException`；只存一份 element |

```java
// 可运行（JDK 21.0.6，Demo1ThreeLevels）
Collections.emptyList().clear();             // OK（空操作，不抛！）
Collections.emptyList().add("x");            // UnsupportedOperationException
Collections.emptyList() == Collections.emptyList();   // true
Collections.singletonList(null).size();      // 1
Collections.nCopies(3,"m").set(0,"n");       // UnsupportedOperationException
```

**边界**：`emptyList()` 的「无害空操作」与 `List.of()` 的「严格 UOE」是两种哲学（3.5）。`nCopies` 内存只存一个元素引用，`get(i)` 恒返回它，适合「N 个相同默认值」的占位列表。它们都**不是** `ImmutableCollections`，但都不可变（mutator 抛 UOE 或空操作），且允许 null——与 `List.of` 拒绝 null 形成对比。

---

## 10. 不可变集合与线程安全

**结论**：`List.of`/`Map.of`/`copyOf` 产物可安全多线程共享——前提是**元素自身也不可变**。`Collections.unmodifiableMap(new HashMap<>())` **不**线程安全。

**机制**：`ImmutableCollections` 的字段全是 `final`（且标 `@Stable`），构造完成后状态永不改变。JMM 的 **final 字段语义**保证：只要构造期间没有 `this` 逸出，任何线程拿到该引用都能看到完整初始化的 final 字段，无需额外同步（安全发布）。详见 [Java 内存模型与 volatile](../concurrency/jmm-and-volatile.md)。

| 集合 | 线程安全？ | 原因 |
| --- | --- | --- |
| `List.of("a","b")` | **是** | 结构不可变 + 元素 String 不可变 |
| `List.copyOf(immutableList)` | 是 | 同上 |
| `List.of(new StringBuilder("a"))` | **否** | 结构不可变，但元素 StringBuilder 可变，并发 append 仍出事 |
| `unmodifiableMap(new HashMap<>())` | **否** | 底层 HashMap 可变，读透传，并发扩容/读不一致 |
| `unmodifiableList(new ArrayList<>())` | 否 | 同上 |

**边界/代价**：① 「不可变集合」≠「不可变元素的集合」——浅不可变只保证**结构**（增删改槽位）不变，元素对象内部状态另说；② 安全发布依赖「构造期 this 不逸出」，若在构造器里把 `this` 注册到监听器，final 语义不保证其他线程看到完整状态；③ 不可变集合「更新」只能**整体替换引用**（`volatile` 或 `AtomicReference` 持有），不能原地改。**实践**：配置快照用 `Map.copyOf` + `volatile Map` 引用，读无锁、写整体换，是读多写极少场景的最优解（对比 CopyOnWrite 见 [线程安全选型](thread-safe-collections-selection.md)）。

---

## 11. JDK 21 SequencedCollection 在不可变集合上的语义

**结论**：JDK 21（JEP 431）给「有确定相遇顺序」的容器统一了首尾操作与反向视图。`List.of` 支持 `getFirst`/`getLast`/`reversed`，但 `addFirst`/`removeFirst` 抛 UOE；`Set.of`/`Map.of` **不**参与 Sequenced 体系。接口总览归 [集合框架全景](collection-framework-overview.md)，本文只讲不可变集合上的语义。

| 操作 | `List.of(...)` | 实现锚点 |
| --- | --- | --- |
| `getFirst()`/`getLast()` | OK（空时 `NoSuchElementException`） | `List#getFirst` 默认：`isEmpty()?throw:get(0)` |
| `reversed()` | **视图**，非拷贝 | `AbstractImmutableList#reversed` → `ReverseOrderListView.of(this,false)` |
| `reversed().reversed()` | **== 原 list** | `ReverseOrderListView.of` 解包双重反向 |
| `addFirst`/`addLast` | UOE | 转发 `add(0,..)`/`add(size,..)` → uoe |
| `removeFirst`/`removeLast` | UOE | JDK 21 `List#removeFirst` → `remove(0)` → uoe；JDK 23 显式覆写 |
| `subList` | 不可变视图 | `ImmutableCollections$SubList` |

```java
// 可运行（JDK 21.0.6，Demo1ThreeLevels；instanceof 判定为 JDK 21.0.6 实测）
List<String> base = List.of("a","b","c");
base.getFirst(); base.getLast();             // a / c
List<String> rev = base.reversed();          // [c,b,a]，class ReverseOrderListView$Rand
rev.reversed() == base;                      // true（视图解包，不是新建）
// rev.add("z") / rev.set(0,"z");            // UnsupportedOperationException
// serialize(rev);                           // NotSerializableException: ReverseOrderListView$Rand
Set.of(1) instanceof SequencedCollection;    // false
Map.of(1,1) instanceof SequencedMap;         // false
List.of(1) instanceof SequencedCollection;   // true
```

**机制**：`reversed()` 定义在 `AbstractImmutableList`（**不是** `ListN`），返回 `java.util.ReverseOrderListView`——一个包私有的**反向视图**，持 `base` 引用 + `modifiable` 标志。`List.of` 传 `modifiable=false`，所以视图的 mutator 经 `checkModifiable()` 抛 UOE。因为 `AbstractImmutableList` 实现 `RandomAccess`，`of()` 选 `ReverseOrderListView$Rand` 子类。`of()` 对已是 `ReverseOrderListView` 的入参直接返回其 `base`，所以双重反向还原原对象。

**边界/代价**：① `reversed()` 是**视图**，原 list 不可变所以视图也稳定，但**不可序列化**；② `List` 接口的 `reversed()` 默认传 `modifiable=true`（「必须假设可变」），所以 `unmodifiableList(l).reversed()` 的写保护实际由底层 unmodifiable 层兜底（实测 add 仍 UOE）；③ `Set.of`/`Map.of` 没有 `getFirst`/`reversed`——`Set` 接口本身不继承 `SequencedCollection`，只有 `SortedSet`/`LinkedHashSet` 等才进 Sequenced 体系（见 [Set 家族](set-family-and-dedup.md)）。**追问：`List.of(...).reversed()` 是拷贝吗？** 不是，是 `ReverseOrderListView` 视图，`get(i)` 转发 `base.get(size-1-i)`，零拷贝。

---

## 12. 选型表与工程检查清单

### 12.1 选型表

| 需求 | 选型 | 理由 |
| --- | --- | --- |
| 可变列表，读写都多 | `new ArrayList<>()` | 最简单最快 |
| 只读暴露，但内部仍会变 | `Collections.unmodifiable*`（活视图） | 挡外部写，内部照常改；调用方需知道是视图 |
| 固定常量 | `List.of`/`Set.of`/`Map.of` | 真不可变、拒绝 null、线程安全、省内存 |
| 取已有集合的快照 | `List.copyOf`/`Set.copyOf`/`Map.copyOf` | 幂等、防御性拷贝、拒绝 null |
| 流结果不再修改、允许 null | `Stream.toList()`（JDK 16） | 不可变、信任数组零拷贝 |
| 流结果不再修改、拒绝 null | `Collectors.toUnmodifiableList()`（JDK 10） | 不可变、null fail-fast |
| 流结果还要改 | `Collectors.toCollection(ArrayList::new)` | 显式可变，不依赖 toList 的实现 |
| 保序去重 + 只读 | `unmodifiableSet(new LinkedHashSet<>(...))` | Set.copyOf 不保序 |
| 保序 Map + 只读快照 | `unmodifiableMap(new LinkedHashMap<>(...))` | Map.copyOf 不保序 |
| 数组↔集合桥接、定长可 set | `Arrays.asList` | 视图写穿，注意协变与基本类型陷阱 |
| 区间操作 | `subList(from,to).clear()` | 视图区间删除；要返回区间先拷贝 |
| 多线程共享配置 | `Map.copyOf` + `volatile` 引用 | 不可变即安全，写整体换 |

### 12.2 工程检查清单

1. **对外返回集合**：要么真不可变（`copyOf`/`of`），要么文档化为活视图；不要返回 `subList`/`unmodifiable(内部可变集合)` 让调用方误以为是快照。
2. **null 语义**：`List.of`/`copyOf`/`toUnmodifiableList` 拒绝 null（连查询都 NPE）；`Stream.toList`/`Arrays.asList`/`unmodifiable` 允许。迁移 `HashMap.get(null)` 到 `Map.of.get(null)` 会从「返回 null」变「抛 NPE」。
3. **迭代顺序**：`Set.of`/`Map.of`/`Set.copyOf`/`Map.copyOf` 顺序跨 JVM 随机，不要依赖；要确定序用 `LinkedHashSet`/`LinkedHashMap`/`List` 或显式排序。
4. **subList**：是视图，原 list 结构改后旧视图全 CME（含拷贝构造）；返回区间先 `new ArrayList<>(sub)` 或 `List.copyOf`，且拷贝要在 root 变化前。
5. **toArray**：默认 `toArray(new T[0])` 或 `toArray(T[]::new)`；无参返回 `Object[]` 不能强转；基本类型数组先 `boxed()`。
6. **toMap**：重复键传 merge，保序传 `LinkedHashMap::new`，null value 会 NPE。
7. **线程安全**：不可变集合安全的前提是元素也不可变；`unmodifiable` 视图不线程安全；并发场景选并发容器或真不可变 + volatile 引用。
8. **版本**：`of`=9、`copyOf`/`toUnmodifiable*`=10、`toArray(IntFunction)`=11、`Stream.toList`=16、Sequenced=21；低版本项目用 `unmodifiableList(new ArrayList<>(...))` 等替代。

---

## 13. 高频面试追问集

**Q1：`Arrays.asList`、`List.of`、`new ArrayList<>(...)` 三者区别？**
期望答案：`Arrays.asList` 是 `Arrays$ArrayList` 数组视图，定长、`set` 写穿、允许 null、不拷贝；`List.of` 是 `ImmutableCollections` 真不可变，拒绝 null、mutator 全 UOE、线程安全；`new ArrayList<>(coll)` 是完全可变的独立拷贝。三者内存关系、可变性、null 语义都不同。

**Q2：`List.of` 允许 null 吗？查询 null 呢？**
期望答案：不允许，构造时 `Objects.requireNonNull` 抛 NPE；而且 `indexOf(null)`/`contains(null)`/`get(null)` 等查询也抛 NPE（契约里不存在 null）。对比 `Stream.toList` 允许 null、`Arrays.asList` 允许 null 元素。

**Q3：`unmodifiableList` 是不可变吗？线程安全吗？**
期望答案：都不是。它是只读装饰器视图，底层变了它跟着变（read-through），所以不是真不可变；读操作不加锁，底层并发修改仍出事，所以不线程安全。真不可变 + 线程安全用 `List.of`/`copyOf`（元素也需不可变）。

**Q4：`Stream.toList` 与 `Collectors.toList` 区别？**
期望答案：`Collectors.toList`（8）返回可变 ArrayList、允许 null、Javadoc 不保证类型；`Stream.toList`（16）返回不可变 `ImmutableCollections$ListN`、**允许 null**、mutator UOE。要拒绝 null 的不可变用 `Collectors.toUnmodifiableList`（10）。

**Q5：`Collectors.toUnmodifiableList` 哪个版本引入？和 `Stream.toList` 等价吗？**
期望答案：**JDK 10**（`@since 10`，JDK 9 没有），从引入起真不可变 + 拒绝 null。与 `Stream.toList` **不等价**：前者拒绝 null，后者允许 null。

**Q6：`copyOf` 会拷贝吗？保序吗？**
期望答案：对已是不可变实现的入参**返回原实例**（幂等），否则拷贝并拒绝 null。`List.copyOf` 保序；`Set.copyOf`/`Map.copyOf` **不保序**（进 SetN/MapN 开放寻址，SALT 随机迭代）。`List.copyOf(Stream.toList())` 因 `allowNulls=true` 不返回原实例而是拷贝。

**Q7：`Set.of` 迭代顺序稳定吗？为什么？**
期望答案：同一 JVM 内稳定，跨 JVM 启动随机。JDK 21 用 `SALT32L`（π 切片 × nanoTime 取中段）决定迭代器起始下标、`REVERSE` 决定方向；JDK 10/11 用 `int SALT` XOR 扰动 probe 位置。故意随机化以暴露依赖顺序的 bug。要确定序用 LinkedHashSet。

**Q8：subList 后修改原 list 会怎样？**
期望答案：原 list 结构性修改（add/remove）递增 modCount，旧 subList 的 get/size/迭代/拷贝构造全抛 CME（修改原 list 那一步不抛，访问视图才抛）。`set` 非结构修改不触发。重新 `subList` 取新视图可恢复。subList 是视图不是拷贝，且不可序列化。

**Q9：`toArray` 零长度惯用法为什么推荐？**
期望答案：`toArray(new T[0])` 现代 JVM 上不慢于 `new T[size]`——反射建数组是 intrinsic、内部数组可消除零初始化、无需预读 size（并发安全）。Effective Java 第 54 条与 Shipilëv 2016 基准支持。JDK 11 的 `toArray(T[]::new)` 默认给 generator 传 0，等价零长度。

**Q10：`Collectors.toMap` 重复键怎么办？null value 呢？**
期望答案：重复键默认抛 `IllegalStateException: Duplicate key ...`，传 merge 函数 `(a,b)->a` 或 `Integer::sum` 处理；null value 抛 NPE（JDK 9+ 显式 requireNonNull，JDK 8 经 HashMap.merge）；null key 允许（HashMap）。默认不保序，保序传 `LinkedHashMap::new`。

**Q11：`List.of` 能不能 sort？`emptyList().clear()` 呢？**
期望答案：`List.of.sort` 抛 UOE，要排序先拷贝或 `stream().sorted().toList()`。`Collections.emptyList().clear()` 是空操作**不抛**（EmptyList 优化），与 `List.of().clear()` 抛 UOE 不同。

**Q12：不可变集合一定线程安全吗？**
期望答案：结构不可变 + final 字段安全发布，所以**结构**线程安全；但若元素自身可变（如 StringBuilder），并发改元素内部状态仍出事。浅不可变 ≠ 深不可变。`unmodifiableMap(new HashMap<>())` 则完全不线程安全。

**Q13：`List.of(...).reversed()` 是拷贝还是视图？`Set.of` 有 reversed 吗？**
期望答案：是 `ReverseOrderListView` 视图（零拷贝，`get(i)` 转发 `base.get(size-1-i)`），`reversed().reversed()==原list`，不可序列化。`Set.of`/`Map.of` 不实现 SequencedCollection/SequencedMap，没有 reversed/getFirst；只有 List、Deque、SortedSet、LinkedHashSet 等进 Sequenced 体系。

**Q14：`unmodifiableList(List.of(...))` 会返回原实例吗？**
期望答案：不会。JDK 21 的快速路径只认 `Collections` 自己的 `UnmodifiableList`/`UnmodifiableRandomAccessList` 类（`getClass()==` 精确匹配，防子类冒充），不认 `ImmutableCollections`。所以仍包一层。`unmodifiableList(unmodifiableList(l))` 才返回原实例。JDK 8/11 连这个快速路径都没有。

---

## 14. 参考资料

**官方文档与 JEP**

- Oracle JDK 9 核心文档 · Creating Immutable Lists, Sets, and Maps：<https://docs.oracle.com/javase/9/core/creating-immutable-lists-sets-and-maps.htm>（随机迭代顺序、immutable vs unmodifiable、空间效率）
- JDK 21 `List` Javadoc（`of`/`copyOf`/unmodifiable 契约）：<https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/List.html>
- JDK 21 `Collections` Javadoc（unmodifiable/synchronized/checked/empty）：<https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/Collections.html>
- JDK 21 `Collection#toArray` Javadoc：<https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/Collection.html>
- JDK 21 `Stream#toList` Javadoc：<https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/stream/Stream.html>
- JDK 21 `Collectors` Javadoc：<https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/stream/Collectors.html>
- Oracle JDK 10 `Collectors` Javadoc（`toUnmodifiable*` Since: 10）：<https://docs.oracle.com/javase/10/docs/api/java/util/stream/Collectors.html>
- JEP 431: Sequenced Collections：<https://openjdk.org/jeps/431>
- JDK-8139233: add initial compact immutable collection implementations：<https://bugs.openjdk.org/browse/JDK-8139233>
- core-libs-dev 2023 · The non-deterministic iteration order of Immutable Collections：<https://mail.openjdk.org/pipermail/core-libs-dev/2023-March/102867.html>
- Aleksey Shipilëv · Arrays of Wisdom of the Ancients（toArray 零长度基准）：<https://shipilev.net/blog/2016/arrays-wisdom-ancients/>
- Effective Java 第 3 版 · Item 54「Return empty collections or arrays, not nulls」（toArray 惯用法）、Item 79「Avoid excessive synchronization」

**本文源码锚点**（JDK 21 为主，跨版本已注明）

- `Arrays#asList`、`Arrays$ArrayList#set`/`#sort`/`#replaceAll`、`Arrays$ArrayItr`
- `ImmutableCollections`：`SALT32L`/`REVERSE` 静态块、`#uoe`、`#listCopy`/`#listFromArray`/`#listFromTrustedArray`/`#listFromTrustedArrayNullsAllowed`、`AbstractImmutableCollection`/`AbstractImmutableList`/`AbstractImmutableMap`、`List12`/`ListN`（`allowNulls`）、`Set12`/`SetN#probe`/`SetNIterator`、`Map1`/`MapN#probe`/`MapNIterator`、`SubList#fromList`/`#fromSubList`、`ListItr#remove`、`CollSer`（tag/readResolve）、`AbstractImmutableList#reversed`/`#subList`
- `Collections#unmodifiableList`/`#unmodifiableMap`（快速路径）、`UnmodifiableCollection#iterator`、`UnmodifiableList#subList`、`UnmodifiableMap`、`SynchronizedCollection#iterator`、`CheckedCollection`、`EmptyList#clear`/`#readResolve`、`SingletonList`、`CopiesList`
- `List#copyOf`/`#of`/`#getFirst`/`#removeFirst`/`#reversed`、`Set#copyOf`、`Map#copyOf`/`#entry`/`#ofEntries`、`KeyValueHolder`
- `ArrayList#subList`、`ArrayList$SubList`（root/parent，JDK 8 非静态内部类）、`ArrayList#toArray()`/`#toArray(T[])`
- `Collection#toArray(T[])`/`#toArray(IntFunction)`（@since 11）
- `Stream#toList`（默认）、`ReferencePipeline#toList`（SharedSecrets）、`Collectors#toList`/`#toUnmodifiableList`/`#toUnmodifiableSet`/`#toUnmodifiableMap`/`#uniqKeysMapAccumulator`/`#duplicateKeyException`/`#toSet`/`#toCollection`/`#groupingBy`/`#teeing`
- `ReverseOrderListView#of`/`#checkModifiable`、`SequencedCollection#getFirst`/`#removeFirst`

**兄弟专题**（同目录）

- [Java 集合常见面试题总结](summary.md)（本主题入口，第 10/12 章结论层）
- [集合框架全景](collection-framework-overview.md)（Sequenced Collections 接口总览）
- [List 深入](arraylist-and-linkedlist.md)（ArrayList 扩容、subList root/parent 逐行、LinkedList）
- [Set 家族与去重](set-family-and-dedup.md)（HashSet/LinkedHashSet/TreeSet、保序去重）
- [LinkedHashMap 与 LRU](linkedhashmap-and-lru.md)（保序 Map、accessOrder）
- [迭代器与 fail-fast](iterator-fail-fast-and-spliterator.md)（modCount、CME 全结局）
- [集合的线程安全选型](thread-safe-collections-selection.md)（synchronized 包装并发语义、并发容器）
- [Java 内存模型与 volatile](../concurrency/jmm-and-volatile.md)（final 字段安全发布）
- [JDK 标准库中的设计模式巡礼](../../../design-patterns/patterns-in-jdk.md)（§3.2 静态工厂、§5.2 装饰器、§6.1 适配器）

---

## 附：一页速记

**三层不可变**
1. `Arrays.asList`＝数组视图：定长、`set` 写穿、允许 null、不拷贝、`Arrays$ArrayList`（非 java.util.ArrayList）。
2. `unmodifiable*`＝只读装饰器：读透传、写 UOE、底层变了跟着变、**不线程安全**、不是真不可变。
3. `List.of`/`copyOf`/`Stream.toList`＝真不可变：结构内容永不变、线程安全（元素也需不可变）。

**null 与顺序**
4. `of`/`copyOf`/`toUnmodifiableList` 拒绝 null（连查询都 NPE）；`Stream.toList`/`Arrays.asList`/`unmodifiable`/`singletonList` 允许 null。
5. `Set.of`/`Map.of`/`Set.copyOf`/`Map.copyOf` 迭代顺序跨 JVM 随机（SALT32L+REVERSE）；保序用 LinkedHashSet/LinkedHashMap。
6. `Set.of`/`Map.of` 重复抛 IllegalArgumentException；`List.of` 允许重复。

**版本归属（必背）**
7. `of`=9、`copyOf`+`Collectors.toUnmodifiable*`=**10**、`toArray(IntFunction)`=11、`Stream.toList`=16、Sequenced=21（JEP 431）。
8. `toUnmodifiable*` 从 JDK 10 起就真不可变+拒绝 null（「9 引入委托视图」是误传）。

**收集器三 List**
9. `Collectors.toList`＝可变 ArrayList（不保证）；`Stream.toList`＝不可变**允许 null**；`toUnmodifiableList`＝不可变**拒绝 null**。
10. `toMap` 重复键 IllegalStateException（传 merge）、null value NPE、默认 HashMap 不保序（传 LinkedHashMap::new）。

**subList 与 toArray**
11. subList 是视图：root 结构改后旧视图 get/size/迭代/拷贝全 CME；不可序列化；返回区间先拷贝（且在 root 变化前）。
12. `toArray()` 返回 Object[]；`toArray(new T[0])` 推荐（零初始化消除+intrinsic+并发安全）；`toArray(T[]::new)` 默认传 0；ArrayList 不覆写 IntFunction 版。

**工具类与线程安全**
13. `emptyList().clear()` 空操作不抛，`List.of().clear()` 抛 UOE；`synchronized*` 迭代必须手动同步；`checked*` 抓堆污染。
14. 不可变集合安全发布靠 final 字段；`unmodifiableMap(new HashMap<>())` 不线程安全；浅不可变≠元素不可变。
15. `List.of.reversed()` 是 ReverseOrderListView 视图（非拷贝、不可序列化、双重反向还原）；`Set.of`/`Map.of` 无 Sequenced 语义。
16. `unmodifiableList` 快速路径只认自己的包装类（JDK 17/21 有，8/11 无），不认 `List.of`。

**一句话**
> 「不可变」是个光谱：数组视图能 set、只读视图随底层变、真不可变才永不改——分清你手里的引用落在哪一格，就知道它能不能共享、会不会穿帮、该不该拷贝。
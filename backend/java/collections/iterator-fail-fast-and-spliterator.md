# 迭代器与 fail-fast：modCount、遍历中修改、ListIterator、Spliterator 与 Stream

> 一句话概括：`Iterator` 是把「游标状态」从集合里拆出来的一次性对象，`modCount` 是集合给迭代器的「版本号」；
> fail-fast 只是**尽力而为的 bug 探测器**而不是正确性保证——本文用源码讲清它什么时候抛、什么时候静默出错、怎样在遍历中安全地修改，
> 以及 JDK 8 为并行而生的 `Spliterator` 如何决定一条 `parallelStream` 的快慢。

预计阅读时间：大约 130 分钟

所属主题：[Java 集合常见面试题总结](summary.md)

**版本基线**：以 JDK 21（LTS）源码为主基线，源码锚点用 `类名#方法名` 标注，均对照本机 `corretto-21.0.6` 的 `src.zip` 核对；JDK 8 是集合实现的分水岭（`Spliterator`/`Stream`/`forEach`/`removeIf` 都在 JDK 8 引入），JDK 7/8 的行为差异单独注明（如 `ArrayDeque` 迭代器的检查方式、`ArrayList#ensureCapacity` 递增 `modCount` 的条件）；JDK 9+ 特性注明引入版本（如 `Enumeration#asIterator`）；JDK 25 为当前最新 LTS（2025-09 发布）。文中所有标注「可运行」的示例均在 JDK 21.0.6 下编译运行通过，输出为实测结果。

---

## 0. 阅读路线

| 读者 | 建议阅读 | 关注点 |
| --- | --- | --- |
| 初级（1 年内） | 1.1~1.2、2.1、3.1~3.3、4.1、6.1、9 | for-each 的本质、遍历时删除的正确写法、哪种遍历快 |
| 中级（1~3 年） | 全部，重点 2.2~2.4、3.4、4.3、5、7.1~7.3 | `Itr` 源码走读、`removeIf` 实现链、fail-fast vs 弱一致、Spliterator 特征位 |
| 高级（3 年+） | 2.4、3.5、7.4~7.6、8 | best-effort 的边界、并发下 CME 为何「偶现」、拆分质量对并行流的影响、排查思路 |
| 选型/架构 | 4.4、5.3、6.4、7.6、8.4 | 边遍历边改的七种方案怎么选、什么时候不该用迭代器/并行流 |

目录：

1. 三个接口：Iterable、Iterator、ListIterator
2. modCount：fail-fast 的全部机制
3. 遍历中修改的所有结局
4. 正确姿势对比与选型
5. fail-fast vs fail-safe（弱一致）
6. 五种遍历方式对比：性能与语义
7. Spliterator：为并行而生的遍历器（JDK 8）
8. 边界与排查
9. 高频追问集
10. 参考资料
附：一页速记

---

## 1. 三个接口：Iterable、Iterator、ListIterator

### 1.1 职责分离：可迭代对象 vs 一次性游标

**结论**：`Iterable` 的意思是「我能提供一个迭代器」，`Iterator` 的意思是「我是一个一次性的游标」。两者的关系是工厂与产品：每次调用 `iterator()` 都得到一个**全新的、带独立游标状态的对象**，所以同一个集合可以同时被多个迭代器各自遍历、互不干扰。

| 接口 | 方法（JDK 21） | 一句话职责 |
| --- | --- | --- |
| `Iterable<T>` | `iterator()`、`forEach(Consumer)`（JDK 8 默认方法）、`spliterator()`（JDK 8 默认方法） | 可被 for-each、可被拆分成 Spliterator |
| `Iterator<T>` | `hasNext()`、`next()`、`remove()`（默认抛 `UnsupportedOperationException`）、`forEachRemaining(Consumer)`（JDK 8 默认方法，等价于 `while (hasNext()) action.accept(next())`） | 一次性游标，只能前进 |
| `ListIterator<T>` | 在 `Iterator` 之上增加 `hasPrevious()`、`previous()`、`nextIndex()`、`previousIndex()`、`set(E)`、`add(E)` | 双向游标 + 修改能力，仅 `List` 提供 |

```java
// 可运行（JDK 21.0.6）：两个游标各自前进
List<String> list = new ArrayList<>(List.of("a", "b"));
Iterator<String> a = list.iterator(), b = list.iterator();
System.out.println(a.next() + " " + b.next());   // a a —— 两个游标各自停在开头
```

**边界**：`Iterator` 用完即弃，不能「倒回去」；`hasNext()` 调用多少次都不改变游标，但 `next()` 连续调两次就跳过了一个元素，`next()` 在末尾调用抛 `NoSuchElementException` 而不是返回 `null`——这是它与 `Enumeration` 时代 `hasMoreElements/nextElement` 约定的共同点，也是为什么业务代码里不该用「`next()` 返回 null 当作结束」。

### 1.2 for-each 的脱糖：字节码证据

**结论**：对 `Iterable` 的增强 for 循环，编译器把它脱糖为「`iterator()` + `while (hasNext())` 循环」；对**数组**则退化为「保存 `length` 到局部变量 + 下标循环」，完全不走迭代器。这不是语法糖层面的猜测，`javap -c` 可以直接看到。

```java
// Desugar.java（可运行，JDK 21.0.6）
List<String> list = new ArrayList<>(List.of("a", "b"));
for (String s : list) { System.out.println(s); }
String[] arr = {"x", "y"};
for (String s : arr)  { System.out.println(s); }
```

`javap -c Desugar` 的 `main` 方法字节码（节选，注释为笔者所加）：

```text
 15: aload_1
 16: invokeinterface #22,  1   // InterfaceMethod java/util/List.iterator:()Ljava/util/Iterator;
 21: astore_2                  // Iterator it = list.iterator();
 22: aload_2                   // ┐ 循环入口
 23: invokeinterface #26,  1   // │ InterfaceMethod java/util/Iterator.hasNext:()Z
 28: ifeq          51          // │ if (!it.hasNext()) break;
 31: aload_2                   // │
 32: invokeinterface #32,  1   // │ InterfaceMethod java/util/Iterator.next:()Ljava/lang/Object;
 37: checkcast     #36         // │ class java/lang/String
 40: astore_3                  // │ String s = it.next();
 41: getstatic     #38         // │ Field java/lang/System.out
 44: aload_3                   // │
 45: invokevirtual #44         // │ PrintStream.println
 48: goto          22          // ┘ 回到循环入口
 51: iconst_2                  // ┐ 数组版本：构建 String[]{"x","y"}，存入局部变量 2
 52: anewarray     #36         // │   （中间若干条 aastore 填充数组）
 66: aload_2                   // │ String[] arr3 = arr;
 68: aload_3                   // │
 69: arraylength               // │ int len = arr3.length;（只读一次）
 70: istore        4           // │
 72: iconst_0                  // │
 73: istore        5           // │ int i = 0;
 75: iload         5           // ┐ 循环入口
 77: iload         4           // │ if (i >= len) break;
 79: if_icmpge     102         // │
 82: aload_3                   // │
 83: iload         5           // │
 85: aaload                    // │ String s = arr3[i];
 86: astore        6           // │
 88: getstatic     #38         // │ Field java/lang/System.out
 91: aload         6           // │
 93: invokevirtual #44         // │ PrintStream.println
 96: iinc          5,  1       // │ i++;
 99: goto          75          // ┘
102: return
```

**边界与代价**（从字节码读出来的三个事实）：

1. 循环变量 `s` 在编译期就是 `String`，字节码里有 `checkcast`——对泛型集合是正常的擦除补偿；如果把原始类型 `List` 传进 for-each，运行时会因为 `checkcast` 抛 `ClassCastException`。
2. 循环体里给 `s` 重新赋值**可以编译**，但毫无意义：每轮 `astore_3` 都会覆盖它，而且改的只是局部变量副本，集合本身不受影响。
3. 数组版本把 `arr.length` 读了一次存进局部变量 4，因此**数组遍历没有「并发修改」的概念**——数组长度本来不可变，这也是数组 for-each 没有任何 fail-fast 检查的原因。

### 1.3 ListIterator：双向遍历与 set/add

**结论**：`ListIterator` 的游标位于两个元素「之间」：`nextIndex()` 返回右侧元素下标，`previousIndex()` 返回左侧元素下标。`set` 替换的是**最近一次 `next()`/`previous()` 返回的元素**；`add` 把元素插在游标位置并**把 `lastRet` 置为 -1**，于是 `add` 之后 `hasPrevious()` 为 `true`、`previous()` 返回的正是刚插入的元素、而 `next()` 不受影响（仍返回原本游标右侧的元素）。

```java
// ListItrDemo.java（可运行，JDK 21.0.6）—— 输出见注释
List<String> list = new ArrayList<>(List.of("a", "b", "c"));
ListIterator<String> it = list.listIterator();

it.next();                        // 返回 a，cursor=1，lastRet=0
it.set("A");                      // 替换 lastRet 位置：a → A
// set 后         list=[A, b, c] nextIndex=1

it.add("X");                      // 在 cursor=1 处插入，cursor→2，lastRet=-1
// add 后         list=[A, X, b, c]
//   hasPrevious=true previousIndex=1 nextIndex=2
//   previous()=X，next()=X        ← 两个方向都回到 X

it.remove();                      // 删除 lastRet（即 X）
// remove 后      list=[A, b, c]（X 被移除）

it.add("Y");
it.set("Z");                      // IllegalStateException：add 之后 lastRet = -1
it.remove();                      // IllegalStateException
```

**机制**（`ArrayList$ListItr`，JDK 21，节选；`previous` 与 `next` 对称，不再贴出）：

```java
private class ListItr extends Itr implements ListIterator<E> {
    public boolean hasPrevious() { return cursor != 0; }
    public int nextIndex()       { return cursor; }
    public int previousIndex()   { return cursor - 1; }

    public void set(E e) {
        if (lastRet < 0) throw new IllegalStateException();
        checkForComodification();
        try { ArrayList.this.set(lastRet, e); }
        catch (IndexOutOfBoundsException ex) { throw new ConcurrentModificationException(); }
    }

    public void add(E e) {
        checkForComodification();
        try {
            int i = cursor;
            ArrayList.this.add(i, e);
            cursor = i + 1;
            lastRet = -1;
            expectedModCount = modCount;
        } catch (IndexOutOfBoundsException ex) { throw new ConcurrentModificationException(); }
    }
}
```

**边界**：`ListIterator` 只能由 `List#listIterator` 取得，`Set`/`Queue` 没有；`ArrayList$ListItr#set` 调用 `ArrayList.this.set` 后**没有**重置 `expectedModCount`，因为 `set` 不递增 `modCount`（见 2.1）；而骨架实现 `AbstractList$ListItr#set` 会写 `expectedModCount = modCount`——对不递增 `modCount` 的 `set` 来说这行是空操作，两处行为一致。

### 1.4 Enumeration 与 Iterator：两代遍历协议

**结论**：`Enumeration`（JDK 1.0）是迭代器的「史前版本」，至今只活在 `Vector#elements()`、`Hashtable#keys()/elements()`、`JarFile#entries()` 等老 API 里。它**没有 `remove`、不检查并发修改**；JDK 9 给它加了默认方法 `asIterator()` 适配成 `Iterator`。

| 维度 | `Enumeration` | `Iterator` |
| --- | --- | --- |
| 方法 | `hasMoreElements()` / `nextElement()` | `hasNext()` / `next()` / `remove()` / `forEachRemaining()` |
| 删除 | 不支持 | 可选支持（`remove()` 默认抛 UOE） |
| fail-fast | **不检查**（`Vector#elements()` 的 `nextElement()` 只做越界判断） | ArrayList/HashMap 等检查 `modCount` |
| 转 Iterator | `asIterator()`（JDK 9）：`hasNext→hasMoreElements`、`next→nextElement`、`remove→UOE` | — |

**一个容易答错的细节**：`Hashtable` 的 `Enumerator` **同时实现了 `Enumeration` 和 `Iterator`**——走 `next()` 会先比对 `expectedModCount`，走 `nextElement()` 不比对；而 JDK 9 的 `asIterator()` 默认实现转发的是 `nextElement()`，所以 `ht.keys().asIterator()` **也不是 fail-fast**（可运行示例，JDK 21.0.6）：

```text
⑥ Enumeration.nextElement: 第一个=b，删 b 后再取=a（不检查、不抛）
⑦ keys().asIterator().next() 删 b 后再取=a（asIterator 转发 nextElement，不检查）
   (Iterator) keys() 直接当 Iterator 用 → ConcurrentModificationException
```

### 1.5 用 lambda 实现 Iterable 的坑

**结论**：`Iterable` 是单抽象方法接口，`() -> list.iterator()` 就能把它变成 lambda；**前提是每次调用 `iterator()` 都返回新游标**。若把一个已有的 `Iterator` 对象当 `Iterable` 返回，第二遍遍历就是空的。

```java
// IterablePitfalls.java（可运行，JDK 21.0.6）—— 输出见注释
Iterator<String> it = list.iterator();
Iterable<String> once = () -> it;              // ❌ 每次 iterator() 返回同一个游标
once.forEach(pass1::add);  once.forEach(pass2::add);
// ① 同一个游标: 第一遍=[a, b] 第二遍=[]

Iterable<String> fresh = () -> list.iterator(); // ✅ 每次都向集合要新游标
fresh.forEach(p1::add);    fresh.forEach(p2::add);
// ② 每次新游标: 第一遍=[a, b] 第二遍=[a, b]
```

**边界**：`Iterator` 本身**不实现** `Iterable`，所以不能直接放进 for-each；想在 for-each 里复用一个迭代器，只能像上面那样包一层，而且要清楚「只能遍历一次」。

---

## 2. modCount：fail-fast 的全部机制

### 2.1 一张表看清：谁在递增 modCount

**结论**：`modCount` 是 `AbstractList` 里一个 `protected transient int` 字段，Javadoc 把「结构性修改」定义为**改变 size，或者以某种方式扰动列表、使进行中的迭代可能给出错误结果的操作**。按这个定义，`ArrayList` 里 `add/remove/clear/trimToSize/removeIf/removeAll/retainAll/replaceAll/sort` **都**递增 `modCount`（`ensureCapacity` 仅真扩容时递增）；只有 `set/get/indexOf/contains` 这类不改结构的操作不递增。

```java
// AbstractList（JDK 21，第 630 行）
protected transient int modCount = 0;
```

| `ArrayList` 操作（JDK 21 源码逐个核对） | 是否递增 `modCount` | 说明 |
| --- | --- | --- |
| `add(E)` / `add(int, E)` / `addAll(...)` 两个重载 | 递增 | `ArrayList.java:495/511/753/785` |
| `remove(int)` / `remove(Object)` → `fastRemove` | 递增 | 第 720 行 `fastRemove` 内 `modCount++` |
| `clear()` | 递增 | 第 732 行 |
| `trimToSize()` | 递增 | 第 200 行，**即使没有缩容也递增** |
| `ensureCapacity(int)` | 条件递增 | 第 216~219 行：仅当 `minCapacity > elementData.length`（且不是「默认空数组且 `minCapacity <= DEFAULT_CAPACITY`」的特例）时递增，即**只有真正触发 `grow` 的那次才计数**；JDK 8 的 `ensureCapacity` 只要 `minCapacity > minExpand` 就经 `ensureExplicitCapacity` 递增，**不扩容也计数** |
| `removeIf(Predicate)` | 递增一次 | 第 1769 行，无论删了多少元素只 `modCount++` 一次 |
| `removeAll` / `retainAll` → `batchRemove` | 递增 `end - w` | 第 920 行 `modCount += end - w`，**删了几个就加几**（与逐个 `remove` 的计数保持一致） |
| `replaceAll(UnaryOperator)` | 递增 | 第 1787 行（源码旁有一行 `TODO(8203662)` 讨论是否移除） |
| `sort(Comparator)` | **递增** | 第 1807 行——排序会重排元素，进行中的迭代会读到错乱结果，按定义属于结构性修改 |
| `set(int, E)` / `get` / `indexOf` / `contains` / `iterator()` | 不递增 | `set` 只替换元素内容，不改变结构与顺序 |

> 高频误区：「`sort` 不算结构性修改」。按 `AbstractList#modCount` 的 Javadoc 定义与 `ArrayList.java:1807` 的源码，**`sort` 与 `replaceAll` 都会让此前创建的迭代器在下一次 `next()` 时抛 CME**；只有 `set` 不会（见 3.4 的可运行示例 ⑥~⑧）。

其它集合的 `modCount` 来源并不相同，面试要能分清：

| 集合 | `modCount` 来源 | 迭代器检查方式 |
| --- | --- | --- |
| `ArrayList` / `Vector` / 其它基于 `AbstractList` 的 List | 继承 `AbstractList#modCount`（`Vector` 亦然，它的 `Itr` 同样用 `expectedModCount` 快照） | 迭代器持有 `expectedModCount` 快照 |
| `LinkedList` | 同样继承自 `AbstractList`（经 `AbstractSequentialList`），`ListItr` 内 `expectedModCount = modCount` | `next()`/`previous()`/`remove()` 前检查 |
| `HashMap` | 自己声明 `transient int modCount`（第 410 行），`putVal`/`removeNode`/`clear`/`replaceAll` 等递增 | `HashIterator#nextNode` 开头检查 |
| `PriorityQueue` | 自己声明 `transient int modCount`（第 121 行），`offer`/`poll`/`clear`/`removeAt` 递增 | `Itr#next` 开头检查 |
| `ArrayDeque` | **没有 `modCount`**：JDK 21 的 `DeqIterator` 用 `remaining` 计数 + `nonNullElementAt`（读到 `null` 槽位即 CME）；JDK 8 用 `fence = tail` 快照并在 `next()` 里比对 `tail != fence` | JDK 11/21 的 `next()` 比对更弱，`forEachRemaining` 末尾比对 `tail` |
| `CopyOnWriteArrayList` / `ConcurrentHashMap` | 无 `modCount` | 弱一致，不检查（见第 5 节） |

### 2.2 ArrayList.Itr 源码走读（cursor / lastRet / expectedModCount）

**结论**：`Itr` 用三个 `int` 维护状态：`cursor`（下一个要返回的下标）、`lastRet`（上一次返回的下标，`-1` 表示没有）、`expectedModCount`（创建迭代器那一刻的 `modCount` 快照）。`next()` **先校验再取元素**；`remove()` 删 `lastRet`、把 `cursor` 退回 `lastRet`、**重置 `expectedModCount = modCount`**——这一行就是「迭代器删除是合法的」的全部原因。

```java
// ArrayList$Itr（JDK 21，第 1035~1097 行，节选）
private class Itr implements Iterator<E> {
    int cursor;       // index of next element to return
    int lastRet = -1; // index of last element returned; -1 if no such
    int expectedModCount = modCount;          // 创建时的版本号快照

    public boolean hasNext() {
        return cursor != size;                // 只比较游标与 size，不检查 modCount
    }

    public E next() {
        checkForComodification();             // ① 先校验版本号
        int i = cursor;
        if (i >= size)
            throw new NoSuchElementException();
        Object[] elementData = ArrayList.this.elementData;
        if (i >= elementData.length)          // ② 数组被并发改短/换掉也当 CME
            throw new ConcurrentModificationException();
        cursor = i + 1;
        return (E) elementData[lastRet = i];  // ③ 推进游标，记录 lastRet
    }

    public void remove() {
        if (lastRet < 0)
            throw new IllegalStateException(); // next() 之前 / 连续两次 remove
        checkForComodification();
        try {
            ArrayList.this.remove(lastRet);
            cursor = lastRet;                  // 游标退回到被删位置
            lastRet = -1;                      // 连续 remove 会被上面的 ISE 拦住
            expectedModCount = modCount;       // ★ 自己改完主动同步版本号
        } catch (IndexOutOfBoundsException ex) {
            throw new ConcurrentModificationException();
        }
    }

    public void forEachRemaining(Consumer<? super E> action) {
        Objects.requireNonNull(action);
        final int size = ArrayList.this.size;
        int i = cursor;
        if (i < size) {
            final Object[] es = elementData;
            if (i >= es.length) throw new ConcurrentModificationException();
            for (; i < size && modCount == expectedModCount; i++)   // 循环条件里顺带检查
                action.accept(elementAt(es, i));
            // update once at end to reduce heap write traffic
            cursor = i;
            lastRet = i - 1;
            checkForComodification();          // 跑完再抛（见 3.4）
        }
    }

    final void checkForComodification() {
        if (modCount != expectedModCount)
            throw new ConcurrentModificationException();
    }
}
```

```mermaid
stateDiagram-v2
    direction LR
    [*] --> Created : new Itr()，expectedModCount = modCount
    Created --> HasElement : hasNext() 为 true（cursor != size）
    Created --> Done : hasNext() 为 false
    HasElement --> Checked : next() → checkForComodification()
    Checked --> CME : modCount != expectedModCount
    Checked --> Returned : cursor++，lastRet = i
    Returned --> HasElement : hasNext()
    Returned --> Removed : remove()：删 lastRet，cursor = lastRet，expectedModCount = modCount
    Removed --> HasElement : hasNext()
    Returned --> IllegalState : remove() 时 lastRet 已是 -1（连续删）
    Done --> [*]
    CME --> [*]
```

**边界与代价**：

- `hasNext()` **不检查** `modCount`——这是「删倒数第二个元素不抛 CME」的根源（3.1）。
- `next()` 里的 `if (i >= elementData.length) throw CME` 是对并发 `add` 导致数组被换掉/缩掉的兜底；但两个线程同时 `add` 时，**写线程**先在 `add(E, Object[], int)` 的 `elementData[s] = e` 处撞上 `ArrayIndexOutOfBoundsException` 的概率更高（见 3.5 实测）。
- `elementAt(es, i)` 是 JDK 21 抽出来的静态小方法（`static <E> E elementAt(Object[] es, int index)`，第 415 行）。同一思路也用在 `add(E, Object[], int)` 上——源码注释写明拆分是为了「让方法字节码小于 35 字节（`-XX:MaxInlineSize` 默认值），有利于 C1 编译的循环里内联 `add`」。`forEach`/`forEachRemaining` 走 `elementAt` 而不是手写下标，目的就是让 JIT 把取元素内联进循环。

### 2.3 HashMap.HashIterator：另一种「预取」结构

**结论**：`HashMap` 的迭代器把「下一个节点」**提前预取**到 `next` 字段，所以 `hasNext()` 是 `next != null`，`nextNode()` 先比对版本号再返回预取节点并继续预取下一个；`remove()` 删的是 `current`（上一次返回的节点），删完重置 `expectedModCount`。

```java
// HashMap$HashIterator（JDK 21，第 1581~1624 行，节选）
abstract class HashIterator {
    Node<K,V> next;        // next entry to return
    Node<K,V> current;     // current entry
    int expectedModCount;  // for fast-fail
    int index;             // current slot

    HashIterator() {
        expectedModCount = modCount;
        ...                                   // 构造时就把第一个非空桶的节点预取到 next
    }

    public final boolean hasNext() { return next != null; }   // 不检查 modCount

    final Node<K,V> nextNode() {
        Node<K,V>[] t;
        Node<K,V> e = next;
        if (modCount != expectedModCount)                     // 先校验
            throw new ConcurrentModificationException();
        if (e == null)
            throw new NoSuchElementException();
        if ((next = (current = e).next) == null && (t = table) != null) {
            do {} while (index < t.length && (next = t[index++]) == null);   // 继续预取
        }
        return e;
    }

    public final void remove() {
        Node<K,V> p = current;
        if (p == null)
            throw new IllegalStateException();
        if (modCount != expectedModCount)
            throw new ConcurrentModificationException();
        current = null;
        removeNode(p.hash, p.key, null, false, false);       // O(1)：按 hash 找到再删
        expectedModCount = modCount;
    }
}
// KeyIterator / ValueIterator / EntryIterator 都继承 HashIterator，只是 next() 取的字段不同
```

**边界**：因为 `hasNext()` 依赖预取的 `next`，`HashMap` 的「静默漏检」条件与 `ArrayList` 不同——**删掉最后一个 entry 时不抛**（此时 `next` 已为 `null`，循环直接结束，见 3.3 示例 ②），而 `ArrayList` 是「删倒数第二个不抛」。两者共同点：逃过检查的都是「不再调用 `next()`」的路径。

`PriorityQueue$Itr` 还多一个 `forgetMeNot` 队列：堆删除时被 `siftUp` 挪到**未访问区**的元素会被记下来，正常遍历结束后再补访问，保证「每个元素恰好访问一次」；代价是迭代顺序既不是堆序也不是插入序，`remove()` 也因此要分 `lastRet`/`lastRetElt` 两条路径。

### 2.4 fail-fast 的官方定位：best-effort 的 bug 探测器

**结论**：`ArrayList` 类 Javadoc（`<p id="fail-fast">` 段，第 75~93 行）原文明确：fail-fast 行为**无法保证**，迭代器只是「尽力而为」地抛 CME，**程序不应依赖这个异常来保证正确性，它只应用于发现 bug**。

> Note that the fail-fast behavior of an iterator cannot be guaranteed as it is, generally speaking, impossible to make any hard guarantees in the presence of unsynchronized concurrent modification. Fail-fast iterators throw `ConcurrentModificationException` on a best-effort basis. Therefore, it would be wrong to write a program that depended on this exception for its correctness: *the fail-fast behavior of iterators should be used only to detect bugs.*

```mermaid
flowchart LR
    A["迭代器创建<br/>expectedModCount = modCount"] --> B{"hasNext()"}
    B -->|"cursor == size / next == null"| Z["循环正常结束<br/>不检查、不抛"]
    B -->|"还有元素"| C{"next()<br/>modCount == expectedModCount ?"}
    C -->|"否"| X["ConcurrentModificationException"]
    C -->|"是"| D["返回元素<br/>执行循环体"]
    D -->|"循环体里绕过迭代器改结构"| A2["modCount++"] --> B
    D -->|"iterator.remove() / ListIterator.add()"| A3["重置 expectedModCount"] --> B
```

**边界与代价**：

- 「不抛」≠「没错」：图中最上面的分支（`hasNext()` 为 false）根本不会走到检查，这是 3.1 全部「静默错误」的来源。
- 「抛了」≠「并发」：单线程里在 for-each 内调 `list.remove` 也抛 CME，异常名字里的 `Concurrent` 只是历史命名，排查时不要被误导成「一定是多线程」。
- `modCount` 是普通 `int`，非 `volatile`：并发场景下没有可见性保证，所以 3.5 的实测里会有相当比例「什么都没抛」的运行。

---

## 3. 遍历中修改的所有结局

### 3.1 for-each 中 list.remove：抛 CME，还是静默跳过

**结论**：for-each 中直接调 `list.remove(...)` 只有两种结局——要么下一轮 `next()` 抛 CME，要么 `hasNext()` 恰好返回 false 让循环「正常」结束。**决定因素只有 `cursor` 与删除后 `size` 的关系**：`cursor == 新 size` 就不抛，此时最后一个元素被跳过；它取决于**游标位置**，与删的是哪个元素无关。

```java
// RemoveOutcomes.java（可运行，JDK 21.0.6）—— 输出见右侧
List<String> list = new ArrayList<>(List.of("a", "b", "c"));
for (String s : list) {
    if (s.equals("b")) list.remove(s);      // 删的是倒数第二个
}
```

| 场景（源列表 → 操作） | 访问到的元素 | 结局 | 删除后 |
| --- | --- | --- | --- |
| ① `[a,b,c]`，访问 a 时删 a | `[a]` | 抛 CME | `[b,c]` |
| ② `[a,b,c]`，访问 b 时删 b（倒数第二个） | `[a,b]` | **正常结束，c 被跳过** | `[a,c]` |
| ③ `[a,b,c]`，访问 c 时删 c（最后一个） | `[a,b,c]` | 抛 CME | `[a,b]` |
| ④ `[a,b,c]`，访问 b 时删下标 0（a） | `[a,b]` | **正常结束，c 被跳过** | `[b,c]` |
| ⑤ `[a,b,c,d]`，访问 b 时删 b（正中间） | `[a,b]` | 抛 CME | `[a,c,d]` |

```mermaid
flowchart TD
    subgraph S1["② 删倒数第二个：cursor 追上了 size"]
        A1["next() 返回 a<br/>cursor=1, size=3"] --> A2["next() 返回 b<br/>cursor=2, size=3"]
        A2 --> A3["list.remove(b)<br/>size=2, modCount++"]
        A3 --> A4["hasNext(): cursor(2) != size(2) → false"]
        A4 --> A5["循环结束：c 从未被访问，也没有抛异常"]
    end
    subgraph S2["③ 删最后一个：还会再调 next()"]
        B1["next() 返回 a → b → c<br/>cursor=3, size=3"] --> B2["list.remove(c)<br/>size=2, modCount++"]
        B2 --> B3["hasNext(): cursor(3) != size(2) → true"]
        B3 --> B4["next(): checkForComodification()<br/>modCount(1) != expectedModCount(0) → CME"]
    end
```

**边界**：`list.remove(s)` 调的是 `remove(Object)`，删的是**第一个 `equals` 的元素**——列表里有重复元素时，它可能删掉游标**之前**的某个重复项，使游标「相对右移」一位，结局仍然由 `cursor == size` 决定，但被跳过的元素就不是「最后一个」了。另外，`List<Integer>` 上写 `list.remove(1)` 调的是 `remove(int index)`——删下标不是删值（见 3.2 示例 ④）。

### 3.2 for 下标循环删除：漏元素与三种补救

**结论**：正向下标循环里 `remove(i)` 后 `i++`，紧跟被删元素的下一个元素左移到下标 `i`，被 `i++` 跳过——**不抛任何异常，结果却是错的**；补救有三种：删除后 `i--`、倒序遍历、或者干脆不用下标循环（用 `removeIf`）。

```java
// IndexLoop.java（可运行，JDK 21.0.6）—— 输出见注释
// ① 正向 i++
List<Integer> l1 = new ArrayList<>(List.of(1, 2, 2, 3, 4));
for (int i = 0; i < l1.size(); i++) if (l1.get(i) % 2 == 0) l1.remove(i);
// 剩余=[1, 2, 3]   （期望 [1, 3]，漏删一个 2）

// ② 删除后 i--：可行
for (int i = 0; i < l2.size(); i++) {
    if (l2.get(i) % 2 == 0) l2.remove(i--);
}
// 剩余=[1, 3]

// ③ 倒序：删除不影响前面尚未访问的下标
for (int i = l3.size() - 1; i >= 0; i--) if (l3.get(i) % 2 == 0) l3.remove(i);
// 剩余=[1, 3]

// ④ 重载陷阱
List<Integer> l4 = new ArrayList<>(List.of(1, 2, 3));
l4.remove(1);                    // remove(int index)：删掉下标 1 的元素 2 → [1, 3]
l4.remove(Integer.valueOf(3));   // 想按值删要显式装箱 → [1]
```

**边界**：`i--` 补救的坑在于**循环体里若有 `continue`，`continue` 之前必须先 `i--`**，否则照样漏；倒序循环对 `ArrayList` 的 `remove(i)` 仍是 O(n) 的 `arraycopy`（删 k 个元素总代价 O(n·k)），只适合「删得少」的场景，批量删除应该用 `removeIf`（O(n)）。`LinkedList` 上任何下标循环都是 O(n²)（见 6.1），倒序也不例外。

### 3.3 Map 遍历中删除

**结论**：`HashMap` 的 `keySet()/values()/entrySet()` 是**视图**而非拷贝，for-each 中调 `map.remove(k)` 是绕过迭代器的结构性修改 → 下一轮 `nextNode()` 抛 CME；正确姿势是 `Iterator#remove` 或视图上的 `removeIf`。删除「最后一个 entry」时因为 `hasNext()` 已为 false 而不抛——又一次「没被逮到」。

```java
// MapRemove.java（可运行，JDK 21.0.6）—— 输出见注释
// ① for-each 中 map.remove(k) → ConcurrentModificationException

// ② 单 entry：删当前 entry 后 hasNext() 已为 false，不会再进 nextNode() 校验
Map<String, Integer> one = new HashMap<>(Map.of("only", 1));
for (String k : one.keySet()) one.remove(k);
// 未抛异常，size=0（这次没被逮到）

// ③ 迭代器删除
for (Iterator<String> it = m3.keySet().iterator(); it.hasNext(); ) {
    if (it.next().equals("b")) it.remove();
}
// {a=1, c=3}

// ④ entrySet 迭代器：需要 value 时避免二次查表
for (Iterator<Map.Entry<String, Integer>> it = m4.entrySet().iterator(); it.hasNext(); ) {
    if (it.next().getValue() % 2 == 0) it.remove();
}
// {a=1, c=3}

// ⑤ removeIf：三个视图都支持
m5.keySet().removeIf(k -> k.equals("a"));         // {b=2, c=3}
m6.entrySet().removeIf(e -> e.getValue() == 2);   // {a=1, c=3}
m7.values().removeIf(v -> v == 3);                // {a=1, b=2}

// ⑥ forEach 中 map.remove(k) → ConcurrentModificationException（动作执行完才检查）
```

**机制**：`HashMap` 没有覆写 `removeIf`，`keySet().removeIf(p)` 走的是 `Collection#removeIf` 的默认实现（JDK 21 `Collection.java:578`）——`iterator()` + `filter.test(each.next())` + `each.remove()`，底层仍是 `HashIterator#remove` → `removeNode(hash, key, null, false, false)`，每次删除 O(1) 哈希定位，整体 O(n)。`HashMap#forEach(BiConsumer)` 则是先记 `mc = modCount`，遍历完 `table` 再比对（第 1426~1432 行），所以 forEach 中修改同样是「跑完再抛」。

**边界**：`ConcurrentHashMap` 的三个视图同样支持 `Iterator#remove`、`remove`、`removeAll`、`retainAll`、`clear`，且迭代器弱一致不抛 CME（见 5.3）；`Collections.unmodifiableMap` 的视图迭代器 `remove()` 抛 `UnsupportedOperationException`。

### 3.4 检查时机：next() 先检查、forEach 后检查、sort 也算

**结论**：同样是 fail-fast，**`Iterator#next()` 先检查后返回**（修改后的下一轮立刻抛，后面的元素一个都不处理）；**`Iterable#forEach`、`Itr#forEachRemaining`、`HashMap#forEach` 在循环条件里发现版本号变化就停止，但异常在循环结束后才抛**，而且触发修改的那个动作本身已经完整执行。这决定了「抛异常之前副作用发生了多少」。

```java
// ForEachPostCheck.java（可运行，JDK 21.0.6）—— 输出见注释
// ① Iterator 循环：处理了 [a] 后抛 ConcurrentModificationException
// ② forEach：      处理了 [a] 后抛 ConcurrentModificationException
// ③ forEachRemaining：处理了 [a] 后抛 ConcurrentModificationException
// ④ forEach 末尾修改：处理了 [a, b] 后抛 ConcurrentModificationException（动作全部完成仍会抛）
// ⑥ set 后 next()      → 30（正常）
// ⑦ sort 后 next()     → ConcurrentModificationException（sort 递增 modCount）
// ⑧ replaceAll 后 next() → ConcurrentModificationException
```

```java
// ArrayList#forEach（JDK 21，第 1590~1599 行）
public void forEach(Consumer<? super E> action) {
    Objects.requireNonNull(action);
    final int expectedModCount = modCount;
    final Object[] es = elementData;
    final int size = this.size;
    for (int i = 0; modCount == expectedModCount && i < size; i++)   // 条件里检查：发现变化就停
        action.accept(elementAt(es, i));
    if (modCount != expectedModCount)
        throw new ConcurrentModificationException();                    // 结尾再抛
}
```

**边界**：`forEach` 里「处理到一半停了但没告诉你停在哪」——调用方拿到 CME 时，必须假设**部分元素已产生副作用**；对「每条元素都要发一条消息」这类不幂等的操作，用 forEach 边遍历边改集合比用 `Iterator` 循环更危险，因为你无法从异常里知道停在哪。另一方面 `forEach` 的 `expectedModCount` 在**方法开头**取快照，与 `Itr` 在**迭代器创建时**取快照的时机不同，对同一趟遍历没有区别，但对「先创建迭代器、再调 `forEach`、再继续用迭代器」这种交错使用有区别。

### 3.5 并发修改：CME 只是可能抛

**结论**：多线程下一个线程遍历、另一个线程 `add`，结局有三种——抛 CME、抛 `ArrayIndexOutOfBoundsException`（通常在写线程）、**什么都不抛且结果不对**。三者比例取决于调度与 JIT，**不能依赖 CME 来发现并发 bug**；反过来，线上一旦看到 ArrayList 相关的 CME，应先假设存在并发写。

```java
// ConcurrentCme.java（可运行，JDK 21.0.6）：一个线程 for-each 1000 个元素，另一个线程同时 add 1000 个，重复 20 轮
// 第一次运行：读线程 CME=18  AIOOBE=0  未抛异常=2   写线程 AIOOBE=0
// 第二次运行：读线程 CME=13  AIOOBE=0  未抛异常=7   写线程 AIOOBE=0
```

**机制**：读线程抛 CME 的路径有两条——`Itr#next` 的 `checkForComodification`，以及 `i >= elementData.length` 的兜底；写线程抛 AIOOBE 的路径是 `add(E, Object[], int)` 里 `elementData[s] = e` 在另一个线程 `grow()` 换数组后越界。实测读线程 AIOOBE 为 0，是因为 JDK 21 的 `next()` 已把这种越界转成 CME；「未抛异常」的轮次则是因为 `modCount` 非 `volatile`、读线程可能一直看到旧值，或者写线程的 `add` 发生在读线程 `hasNext()` 判定之后。`ArrayList` 并发 `add` 的完整症状表在 [集合的线程安全](thread-safe-collections-selection.md)，本节只强调：**遍历方视角下的 CME 是结果，不是原因**。

---

## 4. 正确姿势对比与选型

### 4.1 七种写法一张表

| 写法 | 机制（源码锚点） | 边遍历边改 | 并发安全 | 复杂度 / 代价 | 适用 |
| --- | --- | --- | --- | --- | --- |
| `Iterator#remove()` | `ArrayList$Itr#remove`：删 `lastRet`，`cursor = lastRet`，`expectedModCount = modCount` | 删除 | 否（仅单线程） | ArrayList 每次 `arraycopy` O(n)，删 k 个 O(n·k) | 单线程、按条件零散删 |
| `ListIterator#set/add` | `ArrayList$ListItr#add`：插入后同步 `expectedModCount`；`set` 不递增 modCount、无需同步 | 修改 / 插入 | 否 | `add` 同 `add(int)` O(n) | 遍历中替换或插入（如边遍历边补元素） |
| `removeIf(Predicate)` | ArrayList 覆写：两趟扫描 + 位图压缩 O(n)；HashMap 走 `Collection#removeIf` 默认实现（迭代器逐删） | 批量删除 | 否 | ArrayList O(n)；HashMap O(n) | **批量条件删除首选** |
| 倒序下标循环 | 不涉及迭代器 | 删除 | 否 | ArrayList O(n·k)；LinkedList O(n²) | 按**下标**删、删得少 |
| `Stream filter + collect` | 读旧集合、写新集合 | 产生新集合 | 读端安全（源不被改） | 多一份内存 O(n) | 「筛选出的子集」本身就是目标 |
| `CopyOnWriteArrayList` 快照迭代 | `COWIterator` 持 `final Object[] snapshot` | 迭代器不支持改；集合可改 | 是 | 写复制整个数组 O(n)，读旧快照 | 读多写极少、遍历时允许别的线程写 |
| `ConcurrentHashMap` 弱一致迭代 | `Traverser` 不检查修改 | `Iterator#remove` 可用 | 是 | 不保证看到最新修改 | 并发 Map 遍历中删除 |

### 4.2 Iterator#remove 为什么安全

**结论**：迭代器删除后**主动把 `expectedModCount` 同步成新的 `modCount`**，版本号重新对齐，下一次 `next()` 的校验自然通过。这也是它与「循环体里调 `list.remove`」唯一但决定性的差别：`ArrayList.this.remove(lastRet)` 让 `modCount` 从 0 变 1，紧接着 `expectedModCount = modCount` 让游标也记下 1；而循环体里直接 `list.remove` 只改了前者。

**边界**：`remove()` 之前必须成功调用过 `next()`/`previous()`，且两次 `remove()` 之间必须有一次 `next()`/`previous()`，否则 `IllegalStateException`；`Collections.unmodifiableList(...)`、`List.of(...)`、`Arrays.asList(...)` 的迭代器 `remove()` 抛 `UnsupportedOperationException`（分别见 `Collections$UnmodifiableCollection#iterator` 第 1079 行与 [不可变集合与工具类坑](immutable-collections-and-pitfalls.md)）；`CopyOnWriteArrayList` 的迭代器连 `set/add` 也抛 UOE（见 5.2）。

### 4.3 removeIf 的实现链：ArrayList 位图 vs HashMap 迭代器

**结论**：`removeIf`（JDK 8）在 `ArrayList` 上是**两趟扫描 + 位图压缩**：第一趟对每个元素跑 `filter` 并把要删的位置记进位图，确认 `modCount` 未变后 `modCount++` **一次**，第二趟把幸存元素前移；在 `HashMap` 上没有专门实现，走 `Collection#removeIf` 的默认链（迭代器逐个删）。

```java
// ArrayList#removeIf（JDK 21，第 1750~1781 行，节选）
boolean removeIf(Predicate<? super E> filter, int i, final int end) {
    Objects.requireNonNull(filter);
    int expectedModCount = modCount;
    final Object[] es = elementData;
    // Optimize for initial run of survivors
    for (; i < end && !filter.test(elementAt(es, i)); i++)
        ;
    // Tolerate predicates that reentrantly access the collection for
    // read (but writers still get CME), so traverse once to find
    // elements to delete, a second pass to physically expunge.
    if (i < end) {
        final int beg = i;
        final long[] deathRow = nBits(end - beg);        // 自己的 long[] 位图
        deathRow[0] = 1L;   // set bit 0
        for (i = beg + 1; i < end; i++)
            if (filter.test(elementAt(es, i)))
                setBit(deathRow, i - beg);
        if (modCount != expectedModCount)
            throw new ConcurrentModificationException();
        modCount++;
        int w = beg;
        for (i = beg; i < end; i++)
            if (isClear(deathRow, i - beg))
                es[w++] = es[i];                          // 第二趟：前移幸存元素
        shiftTailOverGap(es, w, end);
        return true;
    } else {                                              // 没有任何元素命中：只校验版本号
        if (modCount != expectedModCount)
            throw new ConcurrentModificationException();
        return false;
    }
}
```

```java
// Collection#removeIf 默认实现（JDK 21，第 578 行）—— HashMap/LinkedList 等走这条链
default boolean removeIf(Predicate<? super E> filter) {
    Objects.requireNonNull(filter);
    boolean removed = false;
    final Iterator<E> each = iterator();
    while (each.hasNext()) {
        if (filter.test(each.next())) {
            each.remove();
            removed = true;
        }
    }
    return removed;
}
```

| 维度 | `ArrayList#removeIf` | `Collection#removeIf` 默认实现（HashMap 等） |
| --- | --- | --- |
| 扫描趟数 | 两趟（判定 + 压缩），前缀连续幸存段还有「快速跳过」优化 | 一趟，边判定边删 |
| 位图 | JDK 21 用私有 `long[]`（`nBits/setBit/isClear`），JDK 8 用 `java.util.BitSet` | 无 |
| `modCount` | 删 N 个元素只递增 **1** 次 | 每删一个递增一次（迭代器逐次同步） |
| 单元素代价 | O(1) 摊销（整体一次 `arraycopy`） | HashMap O(1) 哈希定位；LinkedList O(1)（游标已在节点上） |
| 谓词里读集合 | 允许（「reentrantly access for read」） | 允许 |
| 谓词里写集合 | 抛 CME | 抛 CME |

**边界**：两条路径都保证谓词对每个元素**恰好调用一次**。差别在「谓词抛异常时集合处于什么状态」：ArrayList 路径先对所有元素跑完谓词、再动数组，所以谓词抛异常时集合**原封未动**；`Collection#removeIf` 默认路径边判定边删，谓词在第 k 个元素上抛异常时前 k-1 个已匹配元素**已经被删掉**。此外 `removeIf` **不会**缩短 `elementData` 的容量（与 `remove` 一致），需要回收内存另调 `trimToSize()`。

### 4.4 选型决策

```mermaid
flowchart TD
    Q1{"遍历中要修改集合吗？"} -->|"否"| R1["下标 for / for-each / forEach<br/>按 6.4 选遍历方式"]
    Q1 -->|"是"| Q2{"有并发写吗？"}
    Q2 -->|"有"| Q3{"写多还是读多？"}
    Q3 -->|"读多写极少"| R2["CopyOnWriteArrayList<br/>快照迭代，迭代器不可改"]
    Q3 -->|"读写都多 / 是 Map"| R3["ConcurrentHashMap<br/>弱一致迭代 + Iterator#remove"]
    Q2 -->|"无"| Q4{"修改类型"}
    Q4 -->|"按条件批量删"| R4["removeIf（首选）"]
    Q4 -->|"替换 / 插入"| R5["ListIterator#set / add"]
    Q4 -->|"零散删除且需当前元素"| R6["Iterator#remove"]
    Q4 -->|"删除条件依赖下标"| R7["倒序下标循环"]
    Q4 -->|"需要保留旧集合"| R8["Stream filter + collect 到新集合"]
```

**实践**：团队规范建议直接禁掉「for-each / forEach 循环体内对同一集合调用 `add/remove/clear/sort`」的写法（可用 Sonar/IDE 检查项），并把 `removeIf` 作为批量删除的默认答案——它既不会漏删，也不会因为 `i--` 的位置写错而埋雷。

---

## 5. fail-fast vs fail-safe（弱一致）

### 5.1 术语澄清

**结论**：面试常说的「fail-safe」在 JDK 文档里并不存在，官方用语是 **weakly consistent（弱一致）**。它**不是「安全」**，而是「不抛异常、但可能读到旧值与新值的混合」——用「不会炸」换来了「结果不保证最新」。两者都是对「遍历中集合被修改」这一问题的回答，只是取舍不同。

| 维度 | fail-fast（ArrayList/HashMap…） | weakly consistent（ConcurrentHashMap/ConcurrentLinkedQueue…） | snapshot（CopyOnWriteArrayList） |
| --- | --- | --- | --- |
| 检测修改 | 比对 `modCount` | 不检测 | 不检测（持有不可变数组） |
| 修改后 | 抛 CME（尽力而为） | 不抛；可能看到、也可能看不到修改 | 不抛；**只看到创建迭代器那一刻的数据** |
| 元素保证 | 无（并发下可能重复/丢失/越界） | 创建后一直存在的元素**恰好返回一次** | 快照内元素恰好一次 |
| 迭代器可改 | `remove/set/add` 支持 | CHM 支持 `remove`（删的是真实 map） | `remove/set/add` 全部 UOE |
| 内存/性能代价 | 无额外 | 遍历与写并发，`size` 弱一致 | 写复制整数组 O(n) |

### 5.2 CopyOnWriteArrayList.COWIterator 快照

**结论**：`COWIterator` 持有一个 `final Object[] snapshot`——`iterator()` 调用那一刻的数组引用；此后对列表的任何写操作都是「复制新数组再替换引用」，旧数组对迭代器而言是不可变的，因此遍历绝对不抛 CME，也绝对看不到新写入；代价是迭代器上的 `remove/set/add` 全部抛 `UnsupportedOperationException`。

```java
// CopyOnWriteArrayList（JDK 21，第 1107~1227 行，节选）
public Iterator<E> iterator() {
    return new COWIterator<E>(getArray(), 0);     // 当前数组引用即快照
}

static final class COWIterator<E> implements ListIterator<E> {
    private final Object[] snapshot;              // Snapshot of the array
    private int cursor;
    public boolean hasNext() { return cursor < snapshot.length; }   // 看快照长度，不看实时 size
    public E next() {
        if (! hasNext()) throw new NoSuchElementException();
        return (E) snapshot[cursor++];
    }
    public void remove() { throw new UnsupportedOperationException(); }  // 第 1207 行
    public void set(E e)  { throw new UnsupportedOperationException(); }
    public void add(E e)  { throw new UnsupportedOperationException(); }
}
```

**边界**：`forEachRemaining` 先把 `cursor` 置到末尾再遍历快照，所以中途抛异常后迭代器处于「已耗尽」状态。`COWIterator` 的「弱一致」与 CHM 不同：它**保证**不看到新元素（快照语义），CHM 则**可能**看到新元素。`COWArrayList#forEach` 也直接对 `getArray()` 的快照做 for-each（第 887~893 行），`spliterator()` 返回 `Spliterators.spliterator(getArray(), IMMUTABLE | ORDERED)`（第 1156 行）——一个不可变数组的 `ArraySpliterator`，拆分质量与 ArrayList 一样好。COW 的写复制代价、内存翻倍与选型见 [并发容器与阻塞队列](../concurrency/concurrent-collections.md) 与 [集合的线程安全](thread-safe-collections-selection.md)。

### 5.3 ConcurrentHashMap / ConcurrentLinkedQueue 弱一致

**结论**：`ConcurrentHashMap` 类 Javadoc 原文：迭代器、Spliterator 与 Enumeration 返回的元素反映「创建迭代器那一刻或之后某个时刻」的哈希表状态，**不抛 CME**，且「迭代器设计为同一时刻只被一个线程使用」；`java.util.concurrent` 包文档把弱一致定义为三条保证。

> Iterators, Spliterators and Enumerations return elements reflecting the state of the hash table at some point at or since the creation of the iterator/enumeration. They do **not** throw `ConcurrentModificationException`. However, iterators are designed to be used by only one thread at a time.
> —— `ConcurrentHashMap` 类 Javadoc，JDK 21

> - they may proceed concurrently with other operations
> - they will never throw `ConcurrentModificationException`
> - they are guaranteed to traverse elements as they existed upon construction exactly once, and may (but are not guaranteed to) reflect any modifications subsequent to construction.
> —— `java.util.concurrent/package-info.java`，`<p id="Weakly">` 段

`ConcurrentLinkedQueue` 的类 Javadoc 措辞几乎相同，并明确「自迭代器创建起就在队列中的元素会恰好返回一次」。`ConcurrentHashMap#keySet()` 视图的 Spliterator 报告 `CONCURRENT | DISTINCT | NONNULL`，`remove()` 可用并真实删除映射（视图 Javadoc 列出支持 `Iterator.remove`、`Set.remove`、`removeAll`、`retainAll`、`clear`，不支持 `add/addAll`）。`Traverser` 如何在没有 `modCount` 的情况下遍历扩容中的表、`size()` 为何弱一致，归 [并发容器与阻塞队列](../concurrency/concurrent-collections.md)，本文只引用结论。

**边界**：弱一致迭代下「遍历中删除」的正确姿势仍然是 `Iterator#remove`（CHM 的 `BaseIterator#remove` 调 `replaceNode(p.key, null, null)`，`KeyIterator`/`EntryIterator`/`ValueIterator` 都继承它），但**不要再指望异常提醒你**——如果业务逻辑假设「遍历到的就是全部」，并发写会让它悄悄漏掉刚插入的键。

---

## 6. 五种遍历方式对比：性能与语义

### 6.1 性能：ArrayList / LinkedList / HashMap

**结论**：对 `ArrayList`，下标 for、for-each、`Iterator` while、`forEach`、`stream().forEach` 五种方式**在同一数量级**（JIT 内联后差别在个位数百分比到两倍之间），不值得为此纠结；`LinkedList` 上**下标循环是 O(n²) 灾难**；`HashMap` 遍历用 `entrySet` 或 `forEach(BiConsumer)`，`keySet + get` 多一次哈希查找。

本机粗测（Apple Silicon 8 核，JDK 21.0.6，`System.nanoTime` 取 5 次最优，**非 JMH**，仅看数量级）：

| 集合 / 写法 | 耗时（N = 100 万） | 说明 |
| --- | --- | --- |
| ArrayList：下标 `for` + `get(i)` | 0.89 ms | 连续内存，缓存友好 |
| ArrayList：for-each | 0.93 ms | 脱糖为 `Itr`（1.2 字节码） |
| ArrayList：`Iterator` while | 0.69 ms | 与 for-each 同一条路径，差异在测量噪声内 |
| ArrayList：`forEach(Consumer)` | 0.74 ms | `ArrayList#forEach` 内部无 `Itr` 对象、无 `cursor/lastRet` 写入 |
| ArrayList：`stream().forEach` | 1.05 ms | 多一层 `ReferencePipeline` 与 `Sink` |
| ArrayList：`stream().mapToLong().sum()` | 2.84 ms | 流管道 + 每个 `Integer` 拆箱的开销 |
| **LinkedList（10 万个）：下标 `for` + `get(i)`** | **4479 ms** | 每次 `get(i)` 从头/尾走 `i` 步，O(n²) |
| LinkedList（10 万个）：for-each | 0.28 ms | `ListItr` 节点指针推进 O(n) |
| HashMap：`entrySet` for-each | 3.16 ms | 遍历 `table` 数组 O(capacity + size) |
| HashMap：`keySet` for-each + `get(k)` | 4.52 ms | 每个 key 再做一次 hash 定位 |
| HashMap：`forEach(BiConsumer)` | 3.00 ms | 与 entrySet 同量级，内部直接走 `table` |

**机制**：`HashMap` 的 `HashIterator` 持有 `Node<K,V> next` 引用，`nextNode()` 直接沿 `Node.next` 推进并扫描 `table` 槽位，**不为每个 entry 分配新对象**（返回的是表里现成的 `Node`）；遍历代价是 O(capacity + size) 而非 O(size)，所以一个容量 1024 只装 3 个元素的 HashMap 遍历并不比装满时便宜多少。`ArrayList` 五种方式的微小差异来自：`forEach` 把 `expectedModCount`/`elementData`/`size` 取到局部变量并在循环条件里检查 `modCount`，没有 `cursor`/`lastRet` 的堆写入（`Itr` 是内部类实例，字段写入是堆写）；流则多了 `ReferencePipeline.Head` → `Sink` 的调用层。

### 6.2 语义差异：break/return、异常、捕获、this、并行

| 维度 | 下标 for | for-each | `Iterator` while | `forEach(Consumer)` | `Stream` |
| --- | --- | --- | --- | --- | --- |
| 提前退出 `break` | 可以 | 可以 | 可以 | **不能**（lambda 内 `return` 只结束当前元素） | `takeWhile/dropWhile/limit`（JDK 9+ `takeWhile`）或改用 `anyMatch/findFirst` 短路 |
| `continue` | 可以 | 可以 | 可以 | 用 `if` 包住或 `return` | `filter` |
| 从外层方法 `return` | 可以 | 可以 | 可以 | **不能**（lambda 的 `return` 不是方法返回；需用 `return` 前置判断或改回循环） | 可以（`anyMatch` 等返回后在外层 `return`） |
| 抛受检异常 | 可以 | 可以 | 可以 | **不能**（`Consumer.accept` 不声明 `throws`，需包装或 sneaky-throw） | 不能（同左） |
| 捕获局部变量 | 可改 | 可改 | 可改 | **必须 effectively final** | 同左 |
| 循环变量类型 | `int` | 元素类型 | 元素类型 | 元素类型 | 元素类型 |
| lambda 里的 `this` | — | — | — | 指向**外围实例**（不是 lambda 自己） | 同左 |
| 下标 | 有 | 无（需自己计数） | 无（`ListIterator#nextIndex` 有） | 无 | 无（需 `IntStream.range` 配对） |
| 修改集合 | 下标删要小心 | 只能通过外部引用改（CME 风险） | `remove/set/add` 安全 | **不能**改（CME 风险） | 读源不改源；`peek` 中改源同样 CME |
| 并行 | 手写 | 否 | 否 | 否 | `parallelStream()` |
| 惰性 | 否 | 否 | 否 | 否 | 中间操作惰性 |

```java
// forEach 的三个常见误解（可运行片段）
List<String> l = new ArrayList<>(List.of("a", "b", "c"));
// ① 想「找到 b 就停」：下面的 return 只结束处理 b 这一轮，c 仍会被处理
l.forEach(s -> { if (s.equals("b")) return; System.out.println(s); });   // 输出 a c
// ② 想「找到 b 就返回方法」：编译错误 —— lambda 内不能从外层方法 return
// boolean find() { l.forEach(s -> { if (s.equals("b")) return true; }); }  // ✗
// 正确：用 Stream 短路
boolean found = l.stream().anyMatch("b"::equals);                        // true，找到即停
// ③ 受检异常：Consumer 不声明 throws
// l.forEach(s -> { throw new IOException(); });                           // ✗ 编译错误
```

**边界**：`forEach` 的真正价值是「表达意图 + 不可变风格」，不是性能；在需要下标、需要提前退出、需要抛受检异常、需要修改集合的场景里，普通 for 循环更直白。`this` 指向的区别只在 lambda 写在实例方法里且内部类/匿名类对比时才显现——匿名 `Consumer` 的 `this` 是匿名类实例，lambda 的 `this` 是外围实例。

### 6.3 JIT 对 Consumer 调用点的内联

**结论**：`forEach`/`Stream` 的性能上限取决于 **调用点是否「单态」（monomorphic）**——`Consumer.accept` 是接口调用（字节码 `invokeinterface`），JIT 若能推断此处只会有一个实现类，就会内联并把开销压到与手写循环同一数量级；若同一调用点在热路径上被传入多种 `Consumer` 实现（多态 / 超多态），就要走虚方法表甚至无法内联，开销明显上升。这就是「同一个 `forEach` 调用，不同业务里性能差异很大」的根源。

| 调用点形态 | JIT 决策 | 对性能的影响 |
| --- | --- | --- |
| 单态：始终一个 `Consumer` 实现类 | 内联，后续还能做逃逸分析去掉 lambda 对象分配 | 与手写循环同一数量级 |
| 双态：两个实现类交替 | 通常仍内联，生成类型分支 | 轻微开销 |
| 多态 / 超多态（MegaMorphic） | 不内联，走 vtable/itable 查表 | 明显开销；热路径上要避免 |

**边界**：JDK 源码自己也在为内联铺路——`ArrayList#add(E, Object[], int)` 的注释写明拆出这个私有 helper 是为了「让方法字节码小于 35 字节（`-XX:MaxInlineSize` 默认值），有利于 C1 编译循环里内联 `add`」；`forEach` 用静态 `elementAt(es, i)` 而不是直接下标，同样是给内联器减小方法体。应用层面不要为此过早优化，但排查「`forEach` 比 for 慢一倍」的性能问题时，先看调用点是否被多种 `Consumer` 共用（例如把业务逻辑抽成通用工具方法、各处传不同 lambda）。

### 6.4 选型表

| 需求 | 推荐 | 原因 |
| --- | --- | --- |
| 遍历 `ArrayList` / 数组，无特殊需求 | for-each 或下标 for | 可读性最好，性能最优档 |
| 需要下标 | 下标 for（ArrayList）/ `ListIterator#nextIndex`（LinkedList） | 避免 `LinkedList#get(i)` |
| 遍历 `LinkedList` / `Deque` | for-each（底层 `ListItr`） | O(n) 指针推进 |
| 遍历 `HashMap` | `entrySet` for-each 或 `forEach(BiConsumer)` | O(capacity+size)，无额外查找 |
| 遍历中删除 | `removeIf` / `Iterator#remove` | 见第 4 节 |
| 筛选、转换、聚合、分组 | Stream | 表达力；数据量大且 CPU 密集时才考虑 `parallel` |
| 需要 break / 受检异常 / 改集合 | 普通 for / `Iterator` while | lambda 做不到 |

---

## 7. Spliterator：为并行而生的遍历器（JDK 8）

### 7.1 接口方法表

**结论**：`Spliterator`（splitable iterator，JDK 8 随 Stream API 一同引入，`@since 1.8`，没有独立 JEP）与 `Iterator` 的本质区别是**可拆分**：`trySplit()` 把「剩余元素」切成两半并交出一半，递归拆分就能把遍历工作分给多个线程；此外它能报告「大小估计」与「特征位」，让流框架决定「继续拆还是直接遍历」。

| 方法 | 作用 | 备注 |
| --- | --- | --- |
| `boolean tryAdvance(Consumer<? super T> action)` | 若还有元素：执行 `action` 并返回 `true`；否则 `false` | 单个元素推进，串行流底层就是它 |
| `default void forEachRemaining(Consumer)` | 对剩余元素逐个执行 | 默认实现 `do { } while (tryAdvance(action));`，**实现类都应覆写**以批量化 |
| `Spliterator<T> trySplit()` | 把一部分元素拆出去返回；不可拆返回 `null` | 若 `ORDERED`，返回的必须是严格前缀 |
| `long estimateSize()` | 剩余元素估计 | `Long.MAX_VALUE` 表示未知/无限 |
| `default long getExactSizeIfKnown()` | `SIZED` 时返回 `estimateSize()`，否则 `-1` | 默认实现 |
| `int characteristics()` | 特征位掩码 | 见 7.2 |
| `default boolean hasCharacteristics(int c)` | 是否含全部指定位 | 默认实现 |
| `default Comparator<? super T> getComparator()` | `SORTED` 时返回比较器；自然排序返回 `null` | 非 `SORTED` 抛 `IllegalStateException` |

`Spliterator.OfInt/OfLong/OfDouble`（经 `OfPrimitive`）是原始类型特化，避免装箱——`IntStream.range` 的拆分质量（`RangeIntSpliterator`，按范围对半分、SIZED|SUBSIZED|ORDERED|IMMUTABLE|NONNULL|SORTED|DISTINCT）是所有 Spliterator 里最好的，这也是 7.6 实测里 `LongStream.range` 并行效率最高的原因。

### 7.2 characteristics 常量表

| 常量（值） | 含义 | 对流框架的意义 | 典型报告者 |
| --- | --- | --- | --- |
| `ORDERED`（`0x00000010`） | 元素有确定相遇顺序，遍历必须按序 | 并行流 `forEach` 仍按相遇顺序组合结果；`limit` 需要保序 | `List`、数组、`LinkedHashMap` |
| `DISTINCT`（`0x00000001`） | 元素按 `equals` 互异 | 可省掉 `distinct()` 的工作 | `Set`、`HashMap` 的 keySet |
| `SORTED`（`0x00000004`） | 按某比较器有序 | `sorted()` 可被跳过 | `TreeSet`、`TreeMap` 的视图；`PriorityQueue` **不报告**（堆只有堆顶有序，其 Spliterator 只报告 `SIZED \| SUBSIZED \| NONNULL`） |
| `SIZED`（`0x00000040`） | `estimateSize()` 精确 | 决定是否值得继续拆分、预分配 `collect` 容量 | `ArrayList`、数组、`List.of` |
| `NONNULL`（`0x00000100`） | 元素保证非 null | 可省去 null 检查 | `ArrayDeque`、`ConcurrentHashMap`、`ArrayBlockingQueue` |
| `IMMUTABLE`（`0x00000400`） | 源不可变，无需检查干扰 | 可以放心跨线程拆分 | `Stream.iterate`、COW 的 `spliterator()`、`Spliterators.spliterator(array, IMMUTABLE)`（注意 `List.of` **不报告** IMMUTABLE，实测只有 ORDERED\|SIZED\|SUBSIZED） |
| `CONCURRENT`（`0x00001000`） | 源可并发修改且不抛 CME | 不做 fail-fast 检查 | `ConcurrentHashMap`、`ConcurrentLinkedQueue` |
| `SUBSIZED`（`0x00004000`） | `trySplit()` 的子 Spliterator 也是 `SIZED` | 并行拆分的粒度可以预算 | `ArrayList`、数组、`ArrayDeque` |

本机实测（`SpliteratorDemo.java`，JDK 21.0.6）：

```text
ArrayList   : ORDERED|SIZED|SUBSIZED size=10
LinkedList  : ORDERED|SIZED|SUBSIZED size=10
HashMap keys: DISTINCT|SIZED size=3
Arrays.asList: ORDERED|SIZED|SUBSIZED
List.of     : ORDERED|SIZED|SUBSIZED          （实现类 AbstractList$RandomAccessSpliterator）
Stream.iterate: ORDERED|IMMUTABLE exact=-1    （SIZED 缺失 → getExactSizeIfKnown 返回 -1）
spliteratorUnknownSize: （无特征位） size=9223372036854775807
emptySpliterator: SIZED|SUBSIZED
```

### 7.3 ArrayListSpliterator：late-binding 与对半拆分

**结论**：`ArrayList#spliterator()` 返回 `new ArrayListSpliterator(0, -1, 0)`——`fence = -1`、`expectedModCount = 0` 都是**未初始化**的占位，直到第一次 `tryAdvance/forEachRemaining/trySplit/estimateSize` 才通过 `getFence()` 把 `fence = size`、`expectedModCount = modCount` 补齐。这就是 Javadoc 说的 **late-binding**：创建后、绑定前的修改会被看到；绑定后再改则尽力抛 CME。

> A *late-binding* Spliterator binds to the source of elements at the point of first traversal, first split, or first query for estimated size, rather than at the time the Spliterator is created. ... After binding a Spliterator should, on a best-effort basis, throw `ConcurrentModificationException` if structural interference is detected. Spliterators that do this are called *fail-fast*.
> —— `Spliterator` 类 Javadoc，`<a id="binding">` 段

```java
// ArrayList$ArrayListSpliterator（JDK 21，第 1620~1724 行，节选）
final class ArrayListSpliterator implements Spliterator<E> {
    private int index;             // current index, modified on advance/split
    private int fence;             // -1 until used; then one past last index
    private int expectedModCount;  // initialized when fence set

    ArrayListSpliterator(int origin, int fence, int expectedModCount) { ... }

    private int getFence() { // initialize fence to size on first use
        int hi;
        if ((hi = fence) < 0) {
            expectedModCount = modCount;    // ★ 绑定时刻才记版本号
            hi = fence = size;
        }
        return hi;
    }

    public ArrayListSpliterator trySplit() {
        int hi = getFence(), lo = index, mid = (lo + hi) >>> 1;
        return (lo >= mid) ? null :         // divide range in half unless too small
            new ArrayListSpliterator(lo, index = mid, expectedModCount);   // 左半交出去，自己保留右半
    }

    public boolean tryAdvance(Consumer<? super E> action) {
        if (action == null) throw new NullPointerException();
        int hi = getFence(), i = index;
        if (i < hi) {
            index = i + 1;
            @SuppressWarnings("unchecked") E e = (E)elementData[i];
            action.accept(e);
            if (modCount != expectedModCount)     // 动作执行后检查
                throw new ConcurrentModificationException();
            return true;
        }
        return false;
    }

    public void forEachRemaining(Consumer<? super E> action) {
        ... // 内层循环无检查；结束后 if (modCount == mc) return; 否则抛 CME
    }

    public long estimateSize() { return getFence() - index; }
    public int characteristics() {
        return Spliterator.ORDERED | Spliterator.SIZED | Spliterator.SUBSIZED;
    }
}
```

```mermaid
flowchart TD
    S0["new ArrayListSpliterator(0, -1, 0)<br/>fence=-1，未绑定"] -->|"第一次 trySplit()"| S1["getFence(): fence=size=8<br/>expectedModCount=modCount"]
    S1 --> S2["mid=(0+8)>>>1=4"]
    S2 --> L["左半 [0,4) 交给新线程"]
    S2 --> R["右半 [4,8) 自己保留"]
    L -->|"再 trySplit()"| L2["mid=2 → [0,2) / [2,4)"]
    R -->|"再 trySplit()"| R2["mid=6 → [4,6) / [6,8)"]
    L2 --> L3["元素太少（lo>=mid）→ 返回 null，停止拆分"]
```

**边界**：源码注释（第 1622~1650 行）坦言这套设计是「在性能与检测之间折中」：`forEachRemaining` 只在末尾检查一次，`tryAdvance` 在动作之后检查，`estimateSize` 第一次调用也会触发绑定——所以「创建了 spliterator 还没遍历就改集合」不一定抛，要看绑定时机。`SubList` 的 `ArrayListSpliterator` 把 `fence` 换成 `offset + size`，并用 `root.elementData` 直读，拆分时返回的是 `root.new ArrayListSpliterator(...)`。

### 7.4 LinkedList / HashMap 的拆分策略

**结论**：`LinkedList#spliterator()` 返回私有的 `LLSpliterator`（源码注释："A customized variant of Spliterators.IteratorSpliterator"），它**不能按下标对半分**，只能从头节点开始把一批元素**拷进 `Object[]`**再返回一个 `ArraySpliterator`；批次大小从 `BATCH_UNIT = 1 << 10`（1024）起算术递增，上限 `MAX_BATCH = 1 << 25`。`HashMap` 的 `HashMapSpliterator` 按**桶下标**对半分，拆分粒度是「桶的区间」，代价是每次 `trySplit` 只是整数运算。

```java
// LinkedList$LLSpliterator（JDK 21，第 1188~1238 行，节选）
static final class LLSpliterator<E> implements Spliterator<E> {
    static final int BATCH_UNIT = 1 << 10;  // batch array size increment
    static final int MAX_BATCH = 1 << 25;  // max batch array size;
    public Spliterator<E> trySplit() {
        Node<E> p;
        int s = getEst();
        if (s > 1 && (p = current) != null) {
            int n = batch + BATCH_UNIT;
            if (n > s) n = s;
            if (n > MAX_BATCH) n = MAX_BATCH;
            Object[] a = new Object[n];
            int j = 0;
            do { a[j++] = p.item; } while ((p = p.next) != null && j < n);   // ★ 拷一批进数组
            current = p;
            batch = j;
            est = s - j;
            return Spliterators.spliterator(a, 0, j, Spliterator.ORDERED);    // 返回 ArraySpliterator
        }
        return null;
    }
}

// HashMap$HashMapSpliterator / KeySpliterator（JDK 21，第 1662~1693 行，节选）
final int getFence() { // initialize fence and size on first use
    int hi;
    if ((hi = fence) < 0) {
        HashMap<K,V> m = map;
        est = m.size;
        expectedModCount = m.modCount;
        Node<K,V>[] tab = m.table;
        hi = fence = (tab == null) ? 0 : tab.length;     // 桶数组的长度
    }
    return hi;
}
public KeySpliterator<K,V> trySplit() {
    int hi = getFence(), lo = index, mid = (lo + hi) >>> 1;
    return (lo >= mid || current != null) ? null :       // 已进入某条链的中途就不能再拆
        new KeySpliterator<>(map, lo, index = mid, est >>>= 1, expectedModCount);
}
```

| 维度 | `ArrayListSpliterator` | `LLSpliterator` | `HashMapSpliterator` | `IteratorSpliterator` / `AbstractSpliterator` |
| --- | --- | --- | --- | --- | --- |
| 拆分方式 | 下标对半，O(1) | 从头拷一批（起始 1024）到数组，O(batch) | 桶下标对半，O(1) | 从迭代器拷一批到数组，O(batch) |
| 第一次拆分拿走 | 一半 | `min(1024, size)` | 一半桶 | `min(1024, size)` |
| 小于 1024 个元素时 | 可继续对半分到单元素 | 一次拆完全部 → 等效串行 | 可按桶分 | 一次拆完全部 → 等效串行 |
| 特征位 | ORDERED / SIZED / SUBSIZED | ORDERED / SIZED / SUBSIZED | DISTINCT / SIZED（keys） | 由调用方指定；`spliteratorUnknownSize` 不报告 SIZED |
| 适合并行流 | 是 | 数据量大且元素处理重时才划算 | 是（桶够多时） | 否（"limited parallelism"） |

`Spliterators.IteratorSpliterator#trySplit` 的源码注释把这类「按批拆分」的局限写得很清楚：

> Split into arrays of arithmetically increasing batch sizes. This will only improve parallel performance if per-element Consumer actions are more costly than transferring them into an array. ... We generate O(sqrt(#elements)) splits, allowing O(sqrt(#cores)) potential speedup.

### 7.5 Spliterators 工厂与 Iterable → Stream

| 工厂方法 | 返回 | 特征位 | 用途 |
| --- | --- | --- | --- |
| `Spliterators.spliterator(T[] array, int additionalCharacteristics)` | `ArraySpliterator` | 调用方给的 \| `SIZED` \| `SUBSIZED` | 任意数组 |
| `Spliterators.spliterator(Iterator, long size, int characteristics)` | `IteratorSpliterator` | 给的 \|\（非 `CONCURRENT` 时）`SIZED`\|`SUBSIZED` | 已知大小的迭代器 |
| `Spliterators.spliteratorUnknownSize(Iterator, int characteristics)` | `IteratorSpliterator` | 给的 & `~(SIZED\|SUBSIZED)`，`est = Long.MAX_VALUE` | 未知大小；`Iterable#spliterator` 默认实现用它 |
| `Spliterators.emptySpliterator()` | `EmptySpliterator` | `SIZED \| SUBSIZED` | 空源 |
| `Spliterators.spliterator(Collection<? extends T> c, int characteristics)` | `IteratorSpliterator`（持有 collection，首次拆分/遍历时才调 `c.iterator()` 与 `c.size()`） | 给的（非 `CONCURRENT` 时加 `SIZED \| SUBSIZED`） | `Collection#spliterator` 默认实现 `Spliterators.spliterator(this, 0)` 走这里 |

**从 Iterable 到 Stream 的三条默认链路**（JDK 21）：

```java
// Iterable#spliterator（默认）：无大小、无特征位，@implNote 直言 "poor splitting capabilities"
default Spliterator<T> spliterator() {
    return Spliterators.spliteratorUnknownSize(iterator(), 0);
}
// Collection#spliterator（默认）
default Spliterator<E> spliterator() {
    return Spliterators.spliterator(this, 0);
}
// Collection#stream / parallelStream（默认）
default Stream<E> stream()         { return StreamSupport.stream(spliterator(), false); }
default Stream<E> parallelStream() { return StreamSupport.stream(spliterator(), true); }
```

`ArrayList`/`LinkedList`/`HashMap`/`ArrayDeque`/`PriorityQueue` 都覆写了 `spliterator()`，所以集合的 `stream()` 拿到的是各自的专用实现；只有**自定义 `Iterable`**（或把 `Iterator` 包成 `Iterable`）才会落到 `spliteratorUnknownSize` 这条差路径。把任意 `Iterable` 变成 `Stream`：

```java
// SpliteratorDemo.java（可运行，JDK 21.0.6）
Iterable<Integer> iterable = () -> al.iterator();
List<Integer> viaStream = StreamSupport.stream(iterable.spliterator(), false)
        .filter(x -> x % 2 == 0).collect(Collectors.toList());
// [0, 2, 4, 6, 8]
```

**边界**：`StreamSupport.stream(spliterator, parallel)` 是公开 API，但 Javadoc 建议「优先用 `collection.stream()`」；只有手写 `Iterable`（如分页游标、文件行读取器）才需要它。`Iterable#forEach` 的默认实现是 `for (T t : this) action.accept(t)`，所以对自定义 `Iterable`，`forEach` 走迭代器，`stream()` 走 `spliteratorUnknownSize` → 最终也是迭代器，两者性能等价。

### 7.6 拆分质量如何影响 parallelStream

**结论**：`parallelStream` 的加速比上限由 Spliterator 的**拆分质量**决定：`ArrayList` 对半分，O(log n) 次拆分就能喂满所有核；`LinkedList` 与 `Stream.iterate` 这类「按批拆」的源，每次拆分都要先**串行**处理一批元素（拷贝或计算）才能交出去，小数据量下并行开销占主导，**并行反而更慢**；`Stream.iterate` 还多一层「元素依赖前一个元素」的串行约束。

本机粗测（Apple Silicon 8 核，JDK 21.0.6，预热 10 轮后取 7 次中位数，**非 JMH**，仅看数量级）：

| 源 / 负载 | N | 串行 | 并行 | 现象 |
| --- | --- | --- | --- | --- |
| `ArrayList`，轻负载 `mapToLong(sum)` | 200 万 | 1.45 ms | 0.73 ms | 对半拆，约 2× |
| `LinkedList`，轻负载 | 200 万 | 8.51 ms | 6.82 ms | 链表遍历本身慢 + 拆分要拷贝，几乎没收益 |
| `Stream.iterate + limit`，轻负载 | 200 万 | 26.6 ms | 25.0 ms | 元素间依赖，拆分前先串行算一批 |
| `ArrayList`，轻负载 | 2 万 | 1.16 ms | 2.04 ms | **并行更慢**：任务划分开销 > 收益 |
| `LinkedList`，轻负载 | 2 万 | 1.22 ms | 1.97 ms | 同上 |
| `Stream.iterate + limit`，轻负载 | 2 万 | 1.00 ms | 4.20 ms | 同上，且 `limit` 保序代价高 |
| `ArrayList`，重负载（每元素 50 次乘加） | 200 万 | 72.2 ms | 16.7 ms | 约 4.3×，接近核数的一半 |
| `LinkedList`，重负载 | 200 万 | 68.6 ms | 18.1 ms | 重负载摊薄了拆分开销，与 ArrayList 相当 |
| `Stream.iterate + limit`，重负载 | 200 万 | 78.5 ms | 33.0 ms | 约 2.4×，受串行依赖限制 |

```mermaid
flowchart LR
    A["parallelStream 终端操作"] --> B["AbstractTask 递归拆分"]
    B --> C{"spliterator.trySplit()"}
    C -->|"ArrayList / 数组：对半 O(1)"| D["log₂(n) 层即可喂满所有核"]
    C -->|"LinkedList / IteratorSpliterator：拷一批 1024"| E["先串行处理 1024 个才能交出第一批<br/>n < 1024 时根本拆不开"]
    C -->|"Stream.iterate：AbstractSpliterator + est=MAX"| F["同上，且下一批依赖上一批末值"]
    D --> G["加速比 ≈ 核数（CPU 密集、N 足够大）"]
    E --> H["小 N 时并行更慢；大 N 且负载重才划算"]
    F --> I["通常不值得并行"]
```

**边界**：上表说明「`parallelStream` 在 `LinkedList` 上慢」只在小数据量或轻负载下成立，重负载时拆分的 O(n) 拷贝被摊薄、差距消失——面试时把这句话说完整，比背结论值钱。`parallelStream` 共用 `commonPool`、阻塞 IO 拖垮全局、自定义池的技巧与它是「实现细节而非规范保证」等坑，见 [Fork/Join 与 CompletableFuture 异步编排](../concurrency/forkjoin-and-completable-future.md) 4.2 节，本文不复述。

---

## 8. 边界与排查

### 8.1 读 CME 栈：三类典型栈帧

**结论**：CME 的栈顶几帧能直接告诉你「谁在遍历、哪条路径检查到的」。先看栈顶业务帧之下第一个 `java.util` 帧，再决定去查「遍历中修改」还是「并发写」。

| 栈帧形态（自上而下） | 含义 | 排查方向 |
| --- | --- | --- |
| `java.util.ArrayList$Itr.checkForComodification` ← `ArrayList$Itr.next` ← **你的方法** | for-each / `Iterator` 循环中修改，`next()` 前置检查命中 | 找循环体里对同一集合的 `add/remove/clear/sort/replaceAll` |
| `java.util.ArrayList.forEach` ← **你的方法**（栈顶直接是业务 lambda 之下的 `forEach`） | `forEach` 的**后置**检查命中：动作已经执行了若干个 | 同上，但要注意**副作用已部分发生**（消息已发、计数已加） |
| `java.util.HashMap.forEach` / `HashMap$KeySet.forEach` ← **你的方法** | `Map#forEach` 末尾检查命中 | lambda 里调了 `map.remove/put`（含 `compute*`/`merge`） |
| `java.util.HashMap$HashIterator.nextNode` ← `HashMap$KeyIterator.next` | `keySet/entrySet/values` for-each 中修改 | 同 3.3 |
| `java.util.ArrayList$ArrayListSpliterator.forEachRemaining/tryAdvance` ← `java.util.stream...` | 流遍历源集合时源被改（常见于 `peek` 里改源、或异步线程写） | 流的**源**在终端操作执行期间被修改 |
| `java.util.ArrayList$SubList.checkForComodification` | 通过 `subList` 视图访问时，**底层 list** 被改 | 找 `subList` 持有期间对原 list 的修改 |

### 8.2 「偶现 CME」排查清单

**结论**：单线程代码里「稳定复现」的 CME 靠读代码；「偶现」的 CME 几乎只有两类原因——**并发写**，或者**隐藏在「读操作」背后的结构性修改**。后者最容易被忽略，因为代码表面上「只是在遍历里读了一下」。

| 隐藏的修改路径 | 为什么会递增 `modCount` | 证据（JDK 21） |
| --- | --- | --- |
| `LinkedHashMap` 开了 `accessOrder=true`，遍历中对**同一个 map** 调 `get(key)` | `get` 命中后把节点挪到尾部，`afterNodeAccess` 里 `++modCount` | `LinkedHashMap.java:336~357` |
| `subList` 视图遍历中修改原 list（或反过来） | `SubList` 持有 `root` 与自己的 `modCount` 快照，`checkForComodification` 比对 `root.modCount != modCount` | `ArrayList.java:1494~1498` |
| `removeIf` 的谓词里又对该集合调了「读但会修改」的方法（如上面两种） | 第二趟压缩前比对 `modCount != expectedModCount` 抛 CME | `ArrayList.java:1767~1768` |
| `stream.peek(x -> list.remove(x))` / `forEach` 里改源 | 终端操作执行期间源被改，`ArrayListSpliterator` 绑定后检测到 | `ArrayList.java:1686~1687` |
| `Collections.synchronizedList(list)` 之后直接 `for (String s : list)` | `SynchronizedCollection#iterator()` / `SynchronizedList#listIterator` 直接返回底层 list 的迭代器，**不加锁**，源码注释写明 "Must be manually synched by user" | `Collections.java:2320 / 2742~2746` |
| 定时任务 / 消费者线程 / `@Async` 回调往同一个 list 写 | 真正的并发写 | 3.5 的实测 |

排查步骤建议：

1. 从栈里确认是 `next()` 前置检查还是 `forEach` 后置检查，评估副作用范围（8.1）。
2. 在集合创建处加断点或日志，列出所有持有该集合引用的地方（IDEA「Find Usages」含字段传递）。
3. 检查是否有 `subList`、`accessOrder` 的 `LinkedHashMap`、`synchronizedList` 这三类「看起来没改」的路径。
4. 仍无法解释 → 给 `modCount` 加观察断点（IDEA 字段断点）或在所有写入口加日志，验证是否多线程。
5. 修复时按 4.4 选型，**不要**用 `try/catch (ConcurrentModificationException)` 吞掉——它既掩盖了并发写，也不能保证每次都抛。

### 8.3 性能排查：LinkedList 下标遍历的火焰图特征

**结论**：`LinkedList` 下标循环的 O(n²) 在 CPU 火焰图上的特征是**宽而平的 `LinkedList.node` / `LinkedList.get` 栈占据大半采样**，且调用方是业务循环里一个不起眼的 `list.get(i)`；JFR 的 CPU 采样里会看到 `java.util.LinkedList#node` 的样本数与 `size` 成正比增长。

| 症状 | 典型证据 | 修法 |
| --- | --- | --- |
| 接口耗时随数据量**平方级**增长 | 火焰图 `LinkedList.node(int)` 占比 > 50% | 改 for-each / `Iterator`，或换 `ArrayList` |
| `stream()` 在 `LinkedList` 上并行无收益甚至更慢 | 7.6 的实测模式 | 先换 `ArrayList` 再并行，或不并行 |
| 大集合 `forEach` 比预期慢 | JIT 未内联 `Consumer.accept`（调用点多态） | 把 lambda 抽成单一实现类 / 改回 for 循环 |
| `HashMap` 遍历随容量而非 size 变慢 | 构造时 `initialCapacity` 过大且删多 add 少 | `new HashMap<>(oldMap)` 重建以缩容；或改用 `forEach(BiConsumer)` 走 `table` |

### 8.4 什么时候不该用迭代器

- **需要下标或需要修改结构**：用 for 下标 / `ListIterator`，别在 for-each 里绕路。
- **需要 break / return / 受检异常**：普通循环，lambda 做不到（6.2）。
- **极热路径 + 元素极少**：`Iterator` 对象分配与 `invokeinterface` 调用在小集合上占比不小（`List.of` 的 `Itr` 仍是对象），手写下标循环最直接。
- **并发遍历**：fail-fast 迭代器不是并发工具，换 `ConcurrentHashMap`/`CopyOnWriteArrayList`（第 5 节），而不是加锁包 for-each。
- **需要「遍历时看到最新」且不抛异常**：这本身就是矛盾的需求——要么接受快照（COW）、要么接受弱一致（CHM）、要么加锁；没有既强一致又不阻塞的迭代器。

---

## 9. 高频追问集

**Q1：Iterator 和 Iterable 的区别？**
期望答案：`Iterable` 是「能提供迭代器」的对象（`iterator()/forEach/spliterator`），`Iterator` 是一次性游标（`hasNext/next/remove/forEachRemaining`）；每次 `iterator()` 返回新游标，可多个并存；for-each 只接受 `Iterable` 或数组，`Iterator` 本身不能直接 for-each，需要 `() -> it` 包一层且只能遍历一次。

**Q2：Iterator 和 ListIterator 的区别？**
期望答案：`ListIterator` 只由 `List#listIterator` 提供，支持双向（`hasPrevious/previous`）、下标查询（`nextIndex/previousIndex`）与修改（`set/add`）；游标在两元素之间，`add` 后 `lastRet=-1`，`hasPrevious` 为 true、`previous` 返回新元素、`next` 不受影响；`set` 替换最近返回的元素，`add/set` 后 `remove/set` 会抛 `IllegalStateException`。

**Q3：fail-fast 的原理？modCount 是什么？**
期望答案：`AbstractList#modCount`（`protected transient int`）是结构性修改计数；迭代器创建时存快照 `expectedModCount`，`next/remove` 前比对不等就抛 CME；迭代器自己的 `remove/add` 完成后同步 `expectedModCount = modCount`，所以合法。`sort/replaceAll/trimToSize/ensureCapacity` 也递增，`set` 不递增。它是 best-effort 的 bug 探测器，Javadoc 明确「should be used only to detect bugs」。

**Q4：for-each 里 remove 会怎样？为什么删倒数第二个不抛？**
期望答案：`hasNext()` 只比较 `cursor != size`，不检查 `modCount`；删倒数第二个时 `cursor` 恰好等于删除后的 `size`，循环直接结束，最后一个元素被跳过且不抛；其他位置删除会让下一轮 `next()` 的前置检查命中抛 CME。本质是「决定因素是游标位置，不是删了哪个元素」。

**Q5：遍历时删除的正确姿势？**
期望答案：批量条件删除用 `removeIf`（ArrayList 两趟 + 位图 O(n)，HashMap 走 `Collection#removeIf` 迭代器逐删）；零散删除用 `Iterator#remove`；替换/插入用 `ListIterator#set/add`；按下标删用倒序循环；需要保留旧集合用 `Stream filter + collect`；并发用 `CopyOnWriteArrayList` 快照或 `ConcurrentHashMap` 弱一致迭代。

**Q6：fail-fast 和 fail-safe 的区别？**
期望答案：JDK 没有 "fail-safe" 这个官方术语，对应概念是 **weakly consistent**：不抛 CME，但可能看到旧值/新值混合，保证「创建后一直存在的元素恰好返回一次」。`CopyOnWriteArrayList` 更进一步是**快照**——完全看不到新写入，迭代器 `remove/set/add` 全部 UOE；`ConcurrentHashMap` 迭代器支持 `remove` 且真实删除。fail-fast 是尽力而为的错误检测，不是正确性保证。

**Q7：HashMap 遍历中删除怎么做？**
期望答案：`keySet()/entrySet()/values()` 是视图，for-each 里 `map.remove(k)` 会 CME（删最后一个 entry 时因 `hasNext()` 已为 false 而不抛）；正确姿势是 `Iterator#remove`（`HashIterator#remove` 调 `removeNode` 后同步 `expectedModCount`）或视图上的 `removeIf`（默认实现 = 迭代器逐删）；`forEach(BiConsumer)` 里删除同样 CME（末尾检查）。

**Q8：ArrayList 四种遍历哪个快？LinkedList 为什么不能用下标循环？**
期望答案：ArrayList 的下标 for / for-each / Iterator / forEach 在同一数量级（本机 100 万元素 0.7~1.1 ms），`stream` 多一层管道略慢；不值得为此纠结。LinkedList 的 `get(i)` 从头或尾走 `i` 步，下标循环是 O(n²)——10 万元素本机实测 4.5 s vs for-each 0.28 ms。

**Q9：forEach 能不能 break？**
期望答案：不能；lambda 内 `return` 只结束当前元素，`break/continue` 不可用，也不能从外层方法 `return`，不能抛受检异常，捕获的局部变量必须 effectively final。需要短路用 `Stream` 的 `anyMatch/noneMatch/findFirst/takeWhile`（`takeWhile` JDK 9+），需要 break/受检异常/改集合就回到普通循环。

**Q10：forEach 和 Iterator 循环抛 CME 的时机有什么不同？**
期望答案：`Iterator#next()` 先检查后返回，修改后的下一轮立刻抛，后面的元素不处理；`forEach`/`forEachRemaining` 在循环条件里发现版本号变化就停止、异常在末尾抛，触发修改的那个动作已完整执行——拿到 CME 时必须假设部分元素已产生副作用。

**Q11：Spliterator 是什么？和 Stream 什么关系？**
期望答案：JDK 8 引入的可拆分遍历器（`tryAdvance/forEachRemaining/trySplit/estimateSize/characteristics`），是 Stream 的数据源抽象：`Collection#stream` 默认 = `StreamSupport.stream(spliterator(), false)`；`trySplit` 把剩余元素切一半交给另一线程，特征位（`ORDERED/SIZED/SUBSIZED/IMMUTABLE/CONCURRENT...`）告诉流框架能否/如何拆分。`ArrayListSpliterator` 对半分且 late-binding；`LinkedList`/`IteratorSpliterator` 按批拷贝拆分（起始 1024），并行质量差。

**Q12：parallelStream 在 LinkedList 上为什么慢？**
期望答案：`LLSpliterator#trySplit` 只能从头节点把一批（起始 1024）元素拷进数组再交出去，拆分本身 O(batch) 且必须先串行；小于 1024 个元素时一次拆完等效串行，小数据量 + 轻负载时并行开销占主导、反而更慢；数据量大且每元素处理重时拆分开销被摊薄，差距消失。`Stream.iterate` 同理且多了元素间依赖。

**Q13：`sort` 之后再 `next()` 为什么抛 CME？`set` 为什么不抛？**
期望答案：`AbstractList#modCount` Javadoc 把「结构性修改」定义为改变 size 或「扰动列表使进行中的迭代可能出错」，排序重排元素属后者，所以 `ArrayList#sort` 与 `replaceAll` 都 `modCount++`（JDK 21 第 1807/1787 行，JDK 8 亦然）；`set` 只替换元素内容、不改顺序与大小，不递增。

**Q14：`ArrayDeque` 有 modCount 吗？它的迭代器怎么 fail-fast？**
期望答案：没有。JDK 8 的 `DeqIterator` 记 `fence = tail`，`next()` 比对 `tail != fence`；JDK 11/21 改为 `remaining` 计数 + `nonNullElementAt`（读到 null 槽位即 CME），`next()` 不再比对 tail，检查更弱，`forEachRemaining` 末尾比对 `tail`。`PriorityQueue` 则自己声明 `modCount`，`removeAt` 递增。

---

## 10. 参考资料

- Oracle JDK 21 API · `Iterator`：<https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/Iterator.html>
- Oracle JDK 21 API · `ListIterator`：<https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/ListIterator.html>
- Oracle JDK 21 API · `Spliterator`（含 binding / characteristics 定义）：<https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/Spliterator.html>
- Oracle JDK 21 API · `ArrayList`（fail-fast 段）：<https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/ArrayList.html>
- Oracle JDK 21 API · `ConcurrentHashMap`（弱一致段）：<https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/ConcurrentHashMap.html>
- Oracle JDK 21 API · `Enumeration#asIterator`（@since 9）：<https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/Enumeration.html#asIterator()>
- `java.util.concurrent` 包文档 · Memory Consistency Properties 与 Weakly consistent：<https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/package-summary.html>
- 本文源码锚点（JDK 21，`corretto-21.0.6` 的 `src.zip`）：`AbstractList#modCount`、`AbstractList$Itr`、`AbstractList$ListItr`、`ArrayList$Itr`（`next/remove/forEachRemaining/checkForComodification`）、`ArrayList$ListItr`（`previous/set/add`）、`ArrayList#forEach`、`ArrayList#removeIf`、`ArrayList#sort`、`ArrayList#replaceAll`、`ArrayList#set`、`ArrayList#ensureCapacity`、`ArrayList#trimToSize`、`ArrayList#batchRemove`、`ArrayList$ArrayListSpliterator`（`getFence/trySplit/tryAdvance/forEachRemaining`）、`ArrayList$SubList#checkForComodification`、`ArrayList#elementAt`、`HashMap#modCount`、`HashMap$HashIterator`（`nextNode/remove`）、`HashMap#forEach`、`HashMap$KeySet#forEach`、`HashMap$HashMapSpliterator#getFence`、`HashMap$KeySpliterator#trySplit`、`Collection#removeIf`、`Collection#spliterator`、`Collection#stream`、`Iterable#forEach`、`Iterable#spliterator`、`Iterator#remove`、`Iterator#forEachRemaining`、`Enumeration#asIterator`、`Spliterator#forEachRemaining`、`Spliterator#getExactSizeIfKnown`、`Spliterators$IteratorSpliterator#trySplit`、`Spliterators$AbstractSpliterator#trySplit`、`Spliterators$ArraySpliterator#trySplit`、`Spliterators#spliteratorUnknownSize`、`LinkedList#spliterator`、`LinkedList$LLSpliterator#trySplit`、`ArrayDeque$DeqIterator`、`ArrayDeque#nonNullElementAt`、`PriorityQueue$Itr`、`PriorityQueue#removeAt`、`LinkedHashMap#afterNodeAccess`、`Vector#elements`、`Hashtable$Enumerator`（`next/nextElement/remove`）、`Collections$UnmodifiableCollection#iterator`、`Collections$SynchronizedList#listIterator`、`CopyOnWriteArrayList#iterator`、`CopyOnWriteArrayList$COWIterator`、`CopyOnWriteArrayList#forEach`、`CopyOnWriteArrayList#spliterator`、`ConcurrentHashMap` 类 Javadoc、`ConcurrentLinkedQueue` 类 Javadoc、`Stream#iterate`、`java.util.concurrent/package-info.java`
- JDK 8 对照（`jdk1.8.0_202` 的 `src.zip`）：`ArrayList#ensureCapacity/ensureExplicitCapacity`、`ArrayList#removeIf`（`BitSet` 版）、`ArrayList#sort`、`ArrayList$Itr`、`ArrayDeque$DeqIterator`（`fence = tail` 版）、`Spliterators$AbstractSpliterator#trySplit`
- 兄弟专题：[集合框架全景](collection-framework-overview.md)、[List 深入：ArrayList 与 LinkedList](arraylist-and-linkedlist.md)、[HashMap 源码深度](hashmap-source-deep-dive.md)、[LinkedHashMap 与 LRU](linkedhashmap-and-lru.md)、[不可变集合与工具类坑](immutable-collections-and-pitfalls.md)、[Queue 与 Deque 家族](queue-deque-and-priority-queue.md)、[集合的线程安全](thread-safe-collections-selection.md)、[并发容器与阻塞队列](../concurrency/concurrent-collections.md)、[Fork/Join 与 CompletableFuture](../concurrency/forkjoin-and-completable-future.md)、[JDK 标准库中的设计模式巡礼 §8](../../../design-patterns/patterns-in-jdk.md)

---

## 附：一页速记

**三个接口**
1. `Iterable` = 能提供迭代器；`Iterator` = 一次性游标；每次 `iterator()` 都是新游标，`Iterator` 本身不可 for-each。
2. for-each 对 `Iterable` 脱糖为 `iterator()+while`（`javap -c` 可见 `invokeinterface Iterator.hasNext/next`），对数组退化为「读一次 `length` + 下标循环」。
3. `ListIterator` 游标在两元素之间；`add` 后 `lastRet=-1` → `hasPrevious` true、`previous` 返回新元素、`next` 不受影响；`add` 后直接 `set/remove` 抛 ISE。
4. `Enumeration` 无 `remove`、不检查修改；`asIterator()`（JDK 9）转发 `nextElement()`，仍不 fail-fast；`Hashtable$Enumerator` 直接当 `Iterator` 用才检查。

**modCount 与 fail-fast**
5. `AbstractList#modCount`（`protected transient int`）= 结构性修改计数；ArrayList 的 `add/remove/clear/trimToSize/removeIf/replaceAll/sort` 递增，`set` 不递增；`ensureCapacity` 仅真扩容时递增（JDK 8 不扩容也计数）。
6. `Itr`：`cursor/lastRet/expectedModCount`；`next()` 先检查后返回；`remove()` 删 `lastRet`、`cursor=lastRet`、同步 `expectedModCount`；`hasNext()` 只看 `cursor != size`，不检查。
7. `HashMap$HashIterator` 预取 `next`，`hasNext()` = `next != null`，`nextNode()` 先检查；`remove()` 删 `current` 并同步版本号。
8. fail-fast 是 best-effort 的 bug 探测器（Javadoc 原文），`modCount` 非 `volatile`，并发下 CME 只是「可能抛」。

**遍历中修改**
9. for-each 里 `remove`：`cursor == 新 size` 就不抛并跳过最后一个（删倒数第二个），否则下一轮 `next()` 抛 CME；取决于游标位置，与删哪个无关。
10. 下标循环删除：`i++` 跳过左移的下一个元素；补救 `i--`（注意 `continue`）、倒序、`removeIf`；`List<Integer>.remove(1)` 删的是下标。
11. Map：for-each 里 `map.remove` 抛 CME（删最后一个 entry 不抛）；正确姿势 `Iterator#remove` / 视图 `removeIf`（默认实现 = 迭代器逐删）/ `ConcurrentHashMap`。
12. `forEach/forEachRemaining` 后置检查：动作已执行、循环停止后才抛；`next()` 前置检查：立刻抛。
13. `removeIf`：ArrayList 两趟 + 位图 O(n)、`modCount` 只加 1；HashMap 走 `Collection#removeIf` 迭代器逐删。

**fail-safe 与遍历方式**
14. 官方术语 weakly consistent：不抛 CME、可能新旧混合、创建后一直存在的元素恰好一次；`COWIterator` 是快照，`remove/set/add` 全 UOE；CHM 迭代器 `remove` 真删。
15. ArrayList 五种遍历同一数量级；LinkedList 下标循环 O(n²)（10 万元素 4.5 s）；HashMap 用 `entrySet`/`forEach(BiConsumer)`，`keySet+get` 多一次哈希。
16. `forEach` 不能 break/continue/外层 return/受检异常，捕获变量 effectively final；JIT 对 `Consumer.accept` 单态内联、多态走查表。

**Spliterator**
17. JDK 8 引入，可拆分（`trySplit`）+ 大小估计 + 特征位（`ORDERED/DISTINCT/SORTED/SIZED/NONNULL/IMMUTABLE/CONCURRENT/SUBSIZED`）；`Collection#stream` = `StreamSupport.stream(spliterator(), false)`。
18. `ArrayListSpliterator` late-binding（`getFence` 第一次用时才记 `expectedModCount`）、对半分、ORDERED|SIZED|SUBSIZED。
19. `LLSpliterator`/`IteratorSpliterator`/`AbstractSpliterator` 按批拆分（起始 1024，`O(sqrt(n))` 次拆分、`O(sqrt(cores))` 加速上限）；小数据/轻负载下并行更慢，重负载时摊薄。
20. `Stream.iterate` 用 `AbstractSpliterator(est=MAX)`：ORDERED|IMMUTABLE，元素间依赖，通常不值得并行。

**一句话**
> 迭代器把游标从集合里拆出来，`modCount` 只是集合给游标的「版本号」；版本号对不上时它**尽量**喊一声，对不上却没喊的时候——你更需要知道它为什么沉默。

# Queue 与 Deque 家族：ArrayDeque 循环数组、PriorityQueue 二叉堆、Stack 退出历史

> 一句话概括：Queue/Deque 的全部 API 只是「插入/移除/查看 × 抛异常/返回特殊值」两种失败策略的排列组合；真正要考的是三个实现的机制——ArrayDeque 靠「循环数组 + head/tail + 永远留一个空槽」做到两端 O(1)（JDK 9 重写后不再要求 2 的幂），PriorityQueue 靠 `Object[]` 上的二叉最小堆做到 O(log n) 取最小，Stack 则因为继承 Vector 而「未被弃用却被 Javadoc 劝退」——本文对照 JDK 8 与 JDK 21 两份源码讲清这三者的机制、边界与选型。

预计阅读时间：大约 100 分钟

所属主题：[Java 集合常见面试题总结](summary.md)

**版本基线**：以 JDK 21（LTS）源码为主基线（本机 corretto-21.0.6 的 `src.zip`，内部路径 `java.base/java/util/…`）；JDK 8 是集合实现的分水岭，凡与 JDK 8（本机 jdk1.8.0_202）行为不同处单独注明；JDK 9+ 特性注明引入版本；JDK 25 为当前最新 LTS（2025-09 发布）。文中源码锚点写成 `类名#方法名`；文中示例均已在 JDK 21.0.6 上编译运行通过，JDK 8 兼容的部分（除 `Deque#reversed()` 外）也在 JDK 1.8.0_202 上跑过并附输出；无法在本机核实的版本归属会明确标注「未核实」。

---

## 0. 阅读路线

| 读者 | 建议阅读 | 关注点 |
| --- | --- | --- |
| 初级（1 年内） | 1.1、2.1~2.2、3.1、4、5.1、8 | 两组 API 怎么选、Deque 当栈怎么写、ArrayDeque 怎么用、为什么不用 Stack、选型表 |
| 中级（1~3 年） | 1.2、2.3、3.2~3.5、3.7、6.1~6.5、6.7 | 循环数组与位掩码、JDK 8→21 的实现差异、二叉堆 sift、扩容策略、null 禁令的来源 |
| 高级（3 年+） | 3.6、3.8、5.2~5.3、6.5~6.6、9 | 迭代器 fence/remaining 语义、并发下的扩容、removeAt 双向修复、forgetMeNot、排查清单 |
| 选型/架构 | 4、6.8、7、8、9 | ArrayDeque vs LinkedList、PriorityQueue vs 排序 vs TreeMap、并发队列边界、什么时候不该用 |

目录：

1. Queue 接口：两组语义与「默认方法」的误解
2. Deque 接口：十二个方法、栈等价与 JDK 21 SequencedCollection
3. ArrayDeque 源码：循环数组 + head/tail（JDK 8 vs JDK 21）
4. ArrayDeque vs LinkedList：做队列/栈怎么选
5. Stack 退出历史：为什么 Javadoc 让你别用它
6. PriorityQueue 源码：Object[] 上的二叉堆
7. 并发队列一句话地图
8. 选型总表
9. 边界与排查清单
10. 高频追问集
11. 参考资料
附：一页速记

---

## 1. Queue 接口：两组语义与「默认方法」的误解

### 1.1 两组 API（必背表）

**结论**：`Queue<E>`（`@since 1.5`，Doug Lea）在 `Collection` 之上只加了 6 个方法，每种操作两个版本，区别只在**失败时怎么办**：

| 操作 | 抛异常 | 返回特殊值 | 失败条件 | 什么时候用 |
| --- | --- | --- | --- | --- |
| 插入 | `add(e)` → 满抛 `IllegalStateException` | `offer(e)` → 满返回 `false` | 容量受限且已满 | 有界队列优先 `offer`，失败是正常分支 |
| 移除 | `remove()` → 空抛 `NoSuchElementException` | `poll()` → 空返回 `null` | 队列为空 | 循环消费用 `poll` 判 null |
| 查看 | `element()` → 空抛 `NoSuchElementException` | `peek()` → 空返回 `null` | 队列为空 | 同上 |

JDK 21 `Queue.java` 类注释原文：

> Each of these methods exists in two forms: one throws an exception if the operation fails, the other returns a special value (either {@code null} or {@code false}, depending on the operation). The latter form of the insert operation is designed specifically for use with capacity-restricted {@code Queue} implementations; in most implementations, insert operations cannot fail.

两个推论：

- 对 `ArrayDeque`、`PriorityQueue` 这类**无界**实现，`add`/`offer` 永远成功（只会在 `null` 上抛 NPE），两者只在有界实现（`ArrayBlockingQueue` 等）上才分叉；
- `null` 被用作 `poll`/`peek` 的「空」哨兵，所以 Queue Javadoc 明说「Queue implementations generally do not allow insertion of null elements… Even in the implementations that permit it, null should not be inserted into a Queue」——`LinkedList` 是被点名的例外。

与阻塞队列的口径对齐：`BlockingQueue` 在此之上再加「阻塞（`put`/`take`）」与「超时（`offer(e, time, unit)`/`poll(time, unit)`）」两组，共四组 API，详见 [并发容器与阻塞队列 §5.1](../concurrency/concurrent-collections.md)。本文只讲前两组。

**可运行示例**（`QueueApiAndStackDemo.java`，JDK 21.0.6 与 JDK 1.8.0_202 输出一致）：

```java
BlockingQueue<String> bq = new ArrayBlockingQueue<>(1);
bq.offer("a");
System.out.println(bq.offer("b"));                       // false
try { bq.add("b"); }
catch (IllegalStateException e) { System.out.println(e.getMessage()); }   // Queue full

Queue<String> q = new ArrayDeque<>();
System.out.println(q.poll() + " " + q.peek());           // null null
q.remove();      // java.util.NoSuchElementException
q.element();     // java.util.NoSuchElementException
```

注意 `"Queue full"` 这段文案不是 `ArrayBlockingQueue` 写的，而是来自下面要讲的 `AbstractQueue#add`。

### 1.2 add/remove/element 的「默认实现」到底在哪

一个常见说法是「Queue 接口用 default 方法实现了 add/remove/element」。**核对 JDK 8 与 JDK 21 两份 `Queue.java`：接口里这 6 个方法全是抽象声明，没有任何 `default`**。骨架实现在抽象类 `AbstractQueue`（`@since 1.5`），两版源码完全一致：

```java
// java.util.AbstractQueue（JDK 21 与 JDK 8 相同）
public abstract class AbstractQueue<E> extends AbstractCollection<E> implements Queue<E> {
    public boolean add(E e) {
        if (offer(e))
            return true;
        else
            throw new IllegalStateException("Queue full");
    }
    public E remove() {
        E x = poll();
        if (x != null)
            return x;
        else
            throw new NoSuchElementException();
    }
    public E element() {
        E x = peek();
        if (x != null)
            return x;
        else
            throw new NoSuchElementException();
    }
}
```

三点边界：

| 要点 | 说明 |
| --- | --- |
| 只适合禁 null 的实现 | 类注释原文：「The implementations in this class are appropriate when the base implementation does <em>not</em> allow {@code null} elements」——`remove`/`element` 靠 `x != null` 判空，若队列允许 null 元素就会把合法的 null 当成「空」而误抛异常 |
| 不是所有 Queue 都走它 | `PriorityQueue`（`extends AbstractQueue<E>`）与 `ArrayBlockingQueue`（`extends AbstractQueue<E>`，`add` 就是 `return super.add(e);`）继承它；**`ArrayDeque` 不继承 `AbstractQueue`**（`extends AbstractCollection<E> implements Deque<E>, Cloneable, Serializable`），而是把 Queue 方法直接映射到 Deque 方法：`add → addLast`、`offer → offerLast`、`remove → removeFirst`、`poll → pollFirst`、`element → getFirst`、`peek → peekFirst`（`ArrayDeque#add` 等 6 个一行方法） |
| `AbstractQueue#addAll` 是逐个 `add` | 有界队列中途满会抛 `IllegalStateException` 且只加了一部分（Javadoc 原文「may result in only some of the elements having been successfully added」）；`c == this` 抛 `IllegalArgumentException`；`AbstractQueue#clear` 则是循环 `poll` 直到 null |

**追问：那 ArrayBlockingQueue 的 add 为什么文案是 "Queue full"？** 因为 `ArrayBlockingQueue#add` 只写了 `return super.add(e);` 并覆写 Javadoc，异常文本来自 `AbstractQueue#add`。

---

## 2. Deque 接口：十二个方法、栈等价与 JDK 21 SequencedCollection

### 2.1 十二个方法表

**结论**：`Deque<E>`（`@since 1.6`，"double ended queue"，读作 "deck"）= 两端 × 三种操作 × 两种失败策略 = 12 个方法，再加继承自 Queue 的 6 个与栈的 3 个：

| 操作 | First 抛异常 | First 特殊值 | Last 抛异常 | Last 特殊值 |
| --- | --- | --- | --- | --- |
| 插入 | `addFirst(e)` | `offerFirst(e)` | `addLast(e)` | `offerLast(e)` |
| 移除 | `removeFirst()` | `pollFirst()` | `removeLast()` | `pollLast()` |
| 查看 | `getFirst()` | `peekFirst()` | `getLast()` | `peekLast()` |

Queue 方法 ↔ Deque 等价（JDK 21 `Deque.java` 类注释表；FIFO = 尾进头出）：

| Queue 方法 | 等价 Deque 方法 |
| --- | --- |
| `add(e)` / `offer(e)` | `addLast(e)` / `offerLast(e)` |
| `remove()` / `poll()` | `removeFirst()` / `pollFirst()` |
| `element()` / `peek()` | `getFirst()` / `peekFirst()` |

Stack 方法 ↔ Deque 等价（LIFO = 头进头出）：

| Stack 方法 | JDK 21 Javadoc 等价 | JDK 8 Javadoc 等价 | 备注 |
| --- | --- | --- | --- |
| `push(e)` | `addFirst(e)` | `addFirst(e)` | 两版一致 |
| `pop()` | `removeFirst()` | `removeFirst()` | 两版一致；空栈抛 `NoSuchElementException`（`Stack#pop` 抛的是 `EmptyStackException`） |
| `peek()` | `getFirst()` | `peekFirst()` | **Javadoc 改过**：JDK 21 按「抛异常」语义对齐——`Stack#peek` 空栈抛 `EmptyStackException`，与 `getFirst()` 同类；`Deque#peek` 本身则返回 null |

Javadoc 原文还强调两点：「Note that the peek method works equally well when a deque is used as a queue or a stack; in either case, elements are drawn from the beginning of the deque.」以及「Unlike the List interface, this interface does not provide support for indexed access to elements.」

### 2.2 当队列用哪组、当栈用哪组

| 用法 | 入 | 出 | 看 | 不要混用 |
| --- | --- | --- | --- | --- |
| 当队列（FIFO） | `offer(e)`（= `offerLast`） | `poll()`（= `pollFirst`） | `peek()` | 别用 `push`/`pop`，语义会变成 LIFO |
| 当栈（LIFO） | `push(e)`（= `addFirst`） | `pop()`（= `removeFirst`） | `peek()`（栈非空时） | 栈空时 `pop` 抛异常，防御用 `poll()` |

```java
// QueueApiAndStackDemo.java 片段（JDK 21.0.6 运行）
Deque<Integer> fifo = new ArrayDeque<>();
fifo.offer(1); fifo.offer(2); fifo.offer(3);
while (!fifo.isEmpty()) System.out.print(fifo.poll() + " ");   // 1 2 3

Deque<Integer> lifo = new ArrayDeque<>();
lifo.push(1); lifo.push(2); lifo.push(3);
while (!lifo.isEmpty()) System.out.print(lifo.pop() + " ");    // 3 2 1

Deque<Integer> stk = new ArrayDeque<>();
stk.push(10);                       // == addFirst(10)
stk.addFirst(20);                   // == push(20)
System.out.println(stk.peek());     // 20 == getFirst()
System.out.println(stk.getLast());  // 10
System.out.println(stk.pop());      // 20 == removeFirst()
```

### 2.3 extends 声明与 reversed()：视图，不是拷贝

```java
// JDK 21 java.util.Deque
public interface Deque<E> extends Queue<E>, SequencedCollection<E> { ... }
// JDK 8 java.util.Deque
public interface Deque<E> extends Queue<E> { ... }
```

JDK 21 让 `Deque` 同时实现 `SequencedCollection`（JEP 431，JDK 21；接口总览见 [集合框架全景](collection-framework-overview.md)）。两个细节：

1. `Deque` 把 `addFirst/addLast/removeFirst/removeLast/getFirst/getLast` **重新声明为抽象方法**（它们从 1.6 起就在 Deque 里），所以不会落到 `SequencedCollection` 那些默认抛 `UnsupportedOperationException` 的 `default` 实现上；`ArrayDeque` 对这 6 个方法都有自己的 O(1) 实现（§3.5）。`SequencedCollection` 的接口级默认（`getFirst = iterator().next()`、`getLast = reversed().iterator().next()`、`removeFirst/removeLast` 走迭代器 `next()` + `remove()`、`addFirst/addLast` 直接抛 `UnsupportedOperationException`）只对没有自己实现的类兜底。
2. `Deque#reversed()` 是接口 default：`return ReverseOrderDequeView.of(this);`——返回**反向视图**，`ArrayDeque` 没有覆写。`@implSpec` 原文：「The reversed() method of the view returns a reference to this Deque… calling getFirst on the view results in a call to getLast on this Deque.」

```java
// QueueApiAndStackDemo.java 片段（JDK 21.0.6 运行）
Deque<Integer> base = new ArrayDeque<>();
base.addLast(1); base.addLast(2); base.addLast(3);
Deque<Integer> rev = base.reversed();            // 视图
System.out.println(rev);                          // [3, 2, 1]
rev.addLast(99);                                  // 反向视图的 addLast == base.addFirst
System.out.println(base);                         // [99, 1, 2, 3]
System.out.println(rev);                          // [3, 2, 1, 99]
System.out.println(rev.getFirst());               // 3  (== base.getLast())
System.out.println(rev.reversed() == base);       // true
```

---

## 3. ArrayDeque 源码：循环数组 + head/tail（JDK 8 vs JDK 21）

### 3.1 结论与结构

**结论**：`ArrayDeque<E>`（`@since 1.6`，Josh Bloch & Doug Lea）= 一个 `Object[] elements` + 两个 int 游标 `head`/`tail`，**逻辑首尾可以物理回绕**；数组**永远至少留一个空槽**（`elements[tail]` 恒为 null），这样 `head == tail` 就能唯一解释为「空」而不是「满」。两端插入/移除只动游标，均摊 O(1)；按值查找/删除要线性扫描，O(n)。

```mermaid
flowchart LR
    subgraph phys["elements（示意长度 7；JDK 21 默认 17）"]
        direction LR
        s0["[0]"] --- s1["[1]"] --- s2["[2]"] --- s3["[3]"] --- s4["[4]"] --- s5["[5]"] --- s6["[6]"]
    end
    head["head：pollFirst 取这里"] -.-> s5
    tail["tail：下一个 addLast 写这里（恒为 null）"] -.-> s3
    s5 -. "逻辑第 1 个" .-> s6
    s6 -. "回绕" .-> s0
    s0 -. "逻辑第 3 个" .-> s1
    s1 -. "逻辑第 4 个" .-> s2
```

上图中元素逻辑顺序是 `[5] → [6] → [0] → [1] → [2]`（共 5 个），`tail` 指向的 `[3]` 是空槽，`[4]` 也是空槽；`size()` = 从 head 到 tail 的环形距离 = (3 − 5 + 7) % 7 = 5。

类注释（JDK 21）三句关键原文：

> Array deques have no capacity restrictions; they grow as necessary to support usage. They are not thread-safe… **Null elements are prohibited.** This class is likely to be faster than {@link Stack} when used as a stack, and faster than {@link LinkedList} when used as a queue.
>
> Most {@code ArrayDeque} operations run in amortized constant time. Exceptions include {@link #remove(Object) remove}, {@link #removeFirstOccurrence removeFirstOccurrence}, {@link #removeLastOccurrence removeLastOccurrence}, {@link #contains contains}, {@link #iterator iterator.remove()}, and the bulk operations, all of which run in linear time.

### 3.2 JDK 8 实现：2 的幂 + 位掩码 + doubleCapacity

JDK 8（1.8.0_202）的核心不变量写在 `elements` 字段注释里：「The capacity of the deque is the length of this array, which is always a power of two. The array is never allowed to become full, except transiently within an addX method where it is resized (see doubleCapacity) immediately upon becoming full, thus avoiding head and tail wrapping around to equal each other.」

| 机制 | JDK 8 源码（`java.util.ArrayDeque`） | 说明 |
| --- | --- | --- |
| 最小容量 | `private static final int MIN_INITIAL_CAPACITY = 8;` 注释「Must be a power of 2.」 | |
| 容量计算 | `calculateSize(numElements)`：小于 8 取 8；否则把 numElements 按位或扩散（`\|=`、`>>>= 1/2/4/8/16`）成 2^k − 1 再 `++`，得到**严格大于** numElements 的最小 2 的幂（注释「Tests "<=" because arrays aren't kept full」） | `new ArrayDeque(16)` → 32；`new ArrayDeque(8)` → 16；`new ArrayDeque(1)` → 8 |
| 构造即分配 | `ArrayDeque()` → `elements = new Object[16]`；`ArrayDeque(int n)` → `allocateElements(n)` → `new Object[calculateSize(n)]` | **没有懒加载**（与 `ArrayList` 的懒分配不同），但只分配 16 槽，装 15 个就扩 |
| 环形移动 | `addFirst`：`elements[head = (head - 1) & (elements.length - 1)] = e;` `addLast`：`if ((tail = (tail + 1) & (elements.length - 1)) == head) doubleCapacity();` | 用 `& (len - 1)` 代替取模，前提是 len 为 2 的幂 |
| size | `(tail - head) & (elements.length - 1)` | 同上 |
| 扩容 | `doubleCapacity()`（仅 `head == tail` 即满时调用） | 见下 |

```java
// java.util.ArrayDeque#doubleCapacity（JDK 8）
private void doubleCapacity() {
    assert head == tail;
    int p = head;
    int n = elements.length;
    int r = n - p;                 // head 右侧（含 head）的元素数
    int newCapacity = n << 1;      // 翻倍
    if (newCapacity < 0)
        throw new IllegalStateException("Sorry, deque too big");
    Object[] a = new Object[newCapacity];
    System.arraycopy(elements, p, a, 0, r);      // 第一段：[head, n) 搬到新数组开头
    System.arraycopy(elements, 0, a, r, p);      // 第二段：[0, head) 接在后面
    elements = a;
    head = 0;                      // 复位：head 归零
    tail = n;                      // tail = 旧长度 = 元素个数
}
```

要点：扩容时**两段复制**把回绕的逻辑序列「拉直」，`head` 重置为 0、`tail` 指向 `n`（旧容量，正好是当前元素个数），新数组有一半是空的。`ArrayDeque(Collection c)` 是 `allocateElements(c.size()); addAll(c);`。

### 3.3 JDK 21 实现：空槽策略 + inc/dec + grow(needed)

**JDK 9 起 ArrayDeque 被整体重写**：随 jsr166 CVS 2016-12 的批量集成（`JDK-8170484`，Doug Lea）进入 jdk9u 主干（对照 GitHub 上 `openjdk/jdk9u` 同一文件：2016-09 的提交仍是 2 的幂版，2016-12 的提交已是 `grow` 版，两者都在 JDK 9 GA 之前）；本机 JDK 11.0.24 / 21.0.6 / 23.0.2 源码均为新版。JDK 12 又把默认构造从 16 槽改为 17 槽（`JDK-8206123`，"ArrayDeque created with default constructor can only hold 15 elements"，2018-07 合入 openjdk/jdk 主干；本机 JDK 11.0.24 仍是 16 槽、JDK 21 为 `16 + 1`；JBS Fix Version 12 已核实）。

| 机制 | JDK 21 源码 | 与 JDK 8 的差异 |
| --- | --- | --- |
| 容量约束 | **不再要求 2 的幂**；`elements` 注释：「The array always has at least one null slot (at tail).」；`head` 注释：「or an arbitrary number 0 <= head < elements.length equal to tail if the deque is empty」 | 用「留空槽」代替「2 的幂 + 瞬时满」来区分空/满 |
| 默认构造 | `ArrayDeque()` → `elements = new Object[16 + 1];` | JDK 8 是 16 槽（装 15 个就扩） |
| 指定容量 | `ArrayDeque(int numElements)` → `new Object[(numElements < 1) ? 1 : (numElements == Integer.MAX_VALUE) ? Integer.MAX_VALUE : numElements + 1]` | JDK 8 向上取 2 的幂；JDK 21 **精确 n + 1** |
| `ArrayDeque(Collection)` | `this(c.size()); copyElements(c);` | JDK 8 是 `allocateElements(c.size()); addAll(c)` |
| 环形移动 | `static final int inc(int i, int modulus) { if (++i >= modulus) i = 0; return i; }`、`dec` 同理、`sub(i, j, modulus)` 求环形距离 | 比较替代位掩码，任意长度都能用 |
| addFirst | `es[head = dec(head, es.length)] = e; if (head == tail) grow(1);` | 结构相同 |
| addLast | `es[tail] = e; if (head == (tail = inc(tail, es.length))) grow(1);` | 结构相同 |
| addAll | 先算 `needed = size() + c.size() + 1 - elements.length`，`> 0` 则**一次性** `grow(needed)`，再 `copyElements(c)`（就是 `c.forEach(this::addLast)`） | JDK 8 逐个 add 可能多次翻倍 |
| size | `sub(tail, head, elements.length)` | 同 JDK 8 |

```java
// java.util.ArrayDeque#grow（JDK 21）
private void grow(int needed) {
    // overflow-conscious code
    final int oldCapacity = elements.length;
    int newCapacity;
    // Double capacity if small; else grow by 50%
    int jump = (oldCapacity < 64) ? (oldCapacity + 2) : (oldCapacity >> 1);
    if (jump < needed
        || (newCapacity = (oldCapacity + jump)) - MAX_ARRAY_SIZE > 0)
        newCapacity = newCapacity(needed, jump);
    final Object[] es = elements = Arrays.copyOf(elements, newCapacity);
    // Exceptionally, here tail == head needs to be disambiguated
    if (tail < head || (tail == head && es[head] != null)) {
        // wrap around; slide first leg forward to end of array
        int newSpace = newCapacity - oldCapacity;
        System.arraycopy(es, head,
                         es, head + newSpace,
                         oldCapacity - head);
        for (int i = head, to = (head += newSpace); i < to; i++)
            es[i] = null;
    }
}
```

**扩容搬运的三点变化**：

1. 增长策略：`< 64` 时加 `n + 2`（约翻倍），否则加 `n >> 1`（1.5 倍）；`needed` 更大（`addAll` 预扩）或溢出时走 `newCapacity(needed, jump)`，溢出抛 `IllegalStateException("Sorry, deque too big")`，上限 `MAX_ARRAY_SIZE = Integer.MAX_VALUE - 8`。
2. `Arrays.copyOf` 原地保留 `[0, oldCapacity)`，**head 不复位**；只有发生回绕（`tail < head`，或 `tail == head && es[head] != null` 即「满」）时，才把 head 那一段 `[head, oldCapacity)` 整体平移到新数组末尾（`head += newSpace`），`tail` 不动。
3. 因此 JDK 21 的 `head` 在整个生命周期里可以是任意值（demo 里 `addFirst` 后 head 直接环绕到数组尾部），而 JDK 8 每次扩容都归零。

### 3.4 可运行验证：JDK 8 与 JDK 21 的容量/扩容对照

`ArrayDequeInternalsDemo.java`（反射读 `elements.length`，JDK 21 需 `--add-opens java.base/java.util=ALL-UNNAMED`）在两个版本上的输出：

| 场景 | JDK 1.8.0_202 | JDK 21.0.6 |
| --- | --- | --- |
| `new ArrayDeque()` 数组长度 | 16 | 17 |
| `new ArrayDeque(16)` | 32（向上取 2 的幂） | 17 |
| `new ArrayDeque(1)` / `new ArrayDeque(0)` | 8 / 8 | 2 / 1 |
| 默认构造后连续 `addLast` 的扩容轨迹 | 16→32→64→128→256→512（纯翻倍，第 16/32/64…个元素触发） | 17→36→74→111→166→249→373（第 17/36/74…个元素触发；增量 +19、+38、+37、+55、+83、+124） |
| `new ArrayDeque(16)` 后连续 addLast | 32→64→128 | 17→36→74 |

```text
JDK 21.0.6
  start length = 17
  addLast 第 17 个元素触发扩容: 17 -> 36 (增加 19)      // 17 < 64 → 17 + (17 + 2)
  addLast 第 36 个元素触发扩容: 36 -> 74 (增加 38)      // 36 < 64 → 36 + (36 + 2)
  addLast 第 74 个元素触发扩容: 74 -> 111 (增加 37)     // 74 ≥ 64 → 74 + (74 >> 1)
  addLast 第 166 个元素触发扩容: 166 -> 249 (增加 83)
JDK 1.8.0_202
  start length = 16
  addLast 第 16 个元素触发扩容: 16 -> 32 (增加 16)
  addLast 第 32 个元素触发扩容: 32 -> 64 (增加 32)
```

**边界**：JDK 21 默认构造装 16 个元素不扩容、第 17 个才扩，JDK 8 是装 15 个不扩容；`new ArrayDeque(n)` 在 JDK 8 会占用最多约 2n 个槽，JDK 21 只占 n + 1。两版的容量都**只增不减**——`clear()` 只把槽置 null（JDK 21 `circularClear(elements, head, tail); head = tail = 0;`），不会回收数组。

### 3.5 两端 O(1) 与线性操作

| 方法 | 实现（JDK 21） | 复杂度 |
| --- | --- | --- |
| `addFirst` / `addLast` | 写 `es[dec(head)]` / `es[tail]`，满则 `grow(1)` | 均摊 O(1) |
| `pollFirst` | `e = es[head]; if (e != null) { es[head] = null; head = inc(head); }` | O(1) |
| `pollLast` | `t = dec(tail); e = es[t]; if (e != null) es[tail = t] = null;` | O(1) |
| `peekFirst` / `peekLast` | 直接读 `es[head]` / `es[dec(tail)]` | O(1) |
| `removeFirst` / `getFirst` | 包装 `pollFirst`，null 则抛 `NoSuchElementException` | O(1) |
| `contains(o)` / `removeFirstOccurrence(o)` | 从 head 走到 tail 线性扫描，`o.equals(es[i])`；`o == null` 直接 false | O(n) |
| `removeLastOccurrence(o)` | 从 tail 反向扫到 head | O(n) |
| `delete(i)`（被上面三个调用） | 比较 `front = sub(i, head)` 与 `back = sub(tail, i) - 1`，**哪边短搬哪边**：前段整体后移一格（`head++`）或后段整体前移一格（`tail--`），用 `System.arraycopy` | O(n) |

JDK 8 的 `delete` 多一句 `if (front >= ((t - h) & mask)) throw new ConcurrentModificationException();` 用来抓迭代过程中的越界删除；JDK 21 删掉了这句（源码里 `delete` 已无 `ConcurrentModificationException`），改由调用方/迭代器的 null 检查兜底。

### 3.6 迭代器：fence/remaining 语义与 fail-fast 的两版差异

**结论**：两版 `ArrayDeque` **都没有 `modCount` 字段**，fail-fast 靠「创建时记下的终点 + 槽位 null 检查」实现，是尽力而为（Javadoc：「Fail-fast iterators throw ConcurrentModificationException on a best-effort basis… should be used only to detect bugs」）。两版的「终点」定义不同，导致**外部 addLast 后的行为不同**：

| | JDK 8 `DeqIterator` | JDK 21 `DeqIterator` |
| --- | --- | --- |
| 终点 | `private int fence = tail;`（创建时记下 tail 的**下标**） | `int remaining = size();`（创建时记下**剩余个数**） |
| `hasNext` | `cursor != fence` | `remaining > 0` |
| `next` 的 CME 条件 | `if (tail != fence \|\| result == null) throw new ConcurrentModificationException();` | `nonNullElementAt(es, cursor)`：槽为 null 才抛 CME |
| 创建后外部 `addLast` | **抛 CME**（tail 变了） | **不抛**，新元素不可见（remaining 固定） |
| 创建后外部 `pollFirst` / `pollLast` | 抛 CME | 抛 CME（读到被清空的槽） |
| `DescendingIterator` | 独立类，`cursor = tail; fence = head;`，检查 `head != fence \|\| result == null` | 继承 `DeqIterator`，`cursor = dec(tail)`，`next` 反向走，`postDelete` 条件取反 |
| `forEachRemaining` | 槽 null 抛 CME | 先校验 `es[cursor] == null \|\| sub(tail, cursor, es.length) != r` 抛 CME，遍历后再比对 `end != tail` |

```text
ArrayDequeInternalsDemo.java（同一份源码，两个 JDK 运行）
[7] 迭代器创建后在外部 addLast
  JDK 21.0.6   遍历结果: 1 2  (新增的 3 不可见)
  JDK 8        遍历时抛出 ConcurrentModificationException
[8] 迭代器创建后在外部 pollFirst
  两版均      遍历时抛出 ConcurrentModificationException
[10] for-each 中 addLast
  JDK 21.0.6   遍历结果: 1 2   遍历后 deque = [1, 2, 11, 12]
  JDK 8        遍历时抛出 ConcurrentModificationException   遍历后 deque = [1, 2, 11]
```

**边界**：JDK 21 下「边遍历边 `addLast`」不会报错也不会死循环（remaining 固定），但这是**未定义行为**而非特性——`forEach`/`removeIf` 等批量方法同样只做 null 检查与 `end != tail` 事后比对。规则：遍历中修改用 `Iterator#remove`（它调 `delete(lastRet)` 后用 `postDelete` 修正 cursor），否则先拷贝再改。基于 `modCount` 的标准 fail-fast 机制见 [迭代器与 fail-fast](iterator-fail-fast-and-spliterator.md)。

`DeqSpliterator`（`@since 1.8`）是 late-binding + fail-fast：`fence = -1` 直到首次使用才取 `tail`，报告 `SIZED | SUBSIZED | ORDERED | NONNULL`，`trySplit` 按环形距离对半分。

### 3.7 序列化：writeObject 写 size，不写数组

```java
// java.util.ArrayDeque#writeObject（JDK 21，JDK 8 逻辑相同）
s.defaultWriteObject();
s.writeInt(size());                          // @serialData: size，然后按 first-to-last 写元素
for (int i = head, end = tail, to = (i <= end) ? end : es.length;
     ; i = 0, to = end) {
    for (; i < to; i++)
        s.writeObject(es[i]);
    if (to == end) break;
}
```

`readObject`（JDK 21）：读 size → `checkArray(s, Object[].class, size + 1)`（反序列化过滤器校验，`JDK-8181048` 引入、8u151 回移）→ `elements = new Object[size + 1]; tail = size;` 顺序读回。JDK 8（8u151+，本机 8u202）的 `readObject` **同样已含** `SharedSecrets.getJavaOISAccess().checkArray(s, Object[].class, capacity)`，只是校验长度用 `calculateSize(size)`（2 的幂）而非 `size + 1`，随后 `allocateElements` 再 `head = 0; tail = size`。两版都**不序列化数组长度与 head 偏移**，所以反序列化后的对象是「拉直」的，且 JDK 8 的 ArrayDeque 序列化流可以被 JDK 21 读（格式只有 size + 元素）。`clone()` 复制整个数组（`Arrays.copyOf(elements, elements.length)`），保留 head/tail。

### 3.8 边界与代价

| 边界 | 表现 | 应对 |
| --- | --- | --- |
| 禁 null | `addFirst/addLast/push/offer` 遇 null 直接 `throw new NullPointerException();`；`contains(null)`/`remove(null)` 返回 false | 需要「空位」用哨兵对象或 `Optional` |
| 空队列抛异常 | `remove/removeFirst/removeLast/pop/getFirst/getLast/element` 空 → `NoSuchElementException` | 防御性代码用 `poll*`/`peek*` |
| 扩容期间非线程安全 | `grow` 分「`Arrays.copyOf` 换数组」与「平移 head 段」两步，`head/tail` 非 volatile；并发写会丢元素、重复元素，甚至把 `head == tail` 的空/满歧义走错，抛 `"Sorry, deque too big"` 或 `ArrayIndexOutOfBoundsException` | 外部同步，或改用 `ConcurrentLinkedDeque` / `LinkedBlockingDeque`（§7） |
| 内存只增不减 | 峰值容量保留；JDK 21 小容量约 2 倍、大容量约 1.5 倍冗余 + 1 槽；JDK 8 严格 2 的幂 | 峰值后可 `new ArrayDeque<>(d)` 重建 |
| 不实现 List | 无 `get(int)`、无 `ListIterator` | 需要索引访问用 `ArrayList`/`LinkedList` |

---

## 4. ArrayDeque vs LinkedList：做队列/栈怎么选

**结论**：两端操作两者都是 O(1)，**默认选 `ArrayDeque`**；只有在需要 `List` 接口、需要存 null、或需要 `ListIterator` 时才用 `LinkedList`。

| 维度 | ArrayDeque | LinkedList |
| --- | --- | --- |
| 存储 | 连续 `Object[]`，预留 1 空槽，均摊扩容 | 每个 `Node`（`item`/`next`/`prev` + 对象头），逐个分配 |
| 两端操作 | O(1)，数组下标 + 游标 | O(1)，改头/尾节点的引用 |
| 缓存局部性 | 好（顺序内存；源码注释专门解释了为 VM 写「单一热循环体」的回绕遍历） | 差（指针追逐，节点散落堆上） |
| GC | 一个大数组，无额外对象 | n 个 Node，增加分配与标记压力 |
| null | 禁止 | 允许（`LinkedList#addFirst → linkFirst` 无 null 检查） |
| 接口 | `Deque` + `Collection` | `List` + `Deque`（`get(i)`/`ListIterator` 都是 O(n)） |
| 内存冗余 | 最多约 2x 容量（扩容后） | 精确按元素数，但每元素常数大 |
| 官方口径 | Javadoc：「likely to be faster than Stack when used as a stack, and faster than LinkedList when used as a queue」 | Queue Javadoc 点名它是「允许 null」的例外 |

**代价是什么**：ArrayDeque 的「快」来自连续内存与零节点分配，代价是扩容时整段复制、峰值内存冗余、不能存 null；LinkedList 的「灵活」来自每个节点独立，代价是每元素一个对象与每次操作的指针跳转。两者单次操作的绝对差距通常很小，多数业务不是瓶颈，但默认选 ArrayDeque 没有坏处；本文不跑微基准（可靠对比需要 JMH 预热与黑盒过滤）。LinkedList 的节点结构与 `List` 侧细节见 [List 深入](arraylist-and-linkedlist.md)。

---

## 5. Stack 退出历史：为什么 Javadoc 让你别用它

### 5.1 Stack 的三个设计问题

`java.util.Stack<E>`（`@since 1.0`，JDK 1.0 的产物）`extends Vector<E>`。类注释原文（JDK 8 与 JDK 21 文本相同）：

> A more complete and consistent set of LIFO stack operations is provided by the {@link Deque} interface and its implementations, which should be used in preference to this class. For example:
> `Deque<Integer> stack = new ArrayDeque<Integer>();`

| 问题 | 机制 | 后果 |
| --- | --- | --- |
| 继承了 Vector 的全部公开方法 | `insertElementAt`、`get(int)`、`remove(int)`、`set`、`add(int, E)`、`listIterator` 都可用 | 任何代码都能从栈底插入/读取，LIFO 不变性只靠约定 |
| 方法级 `synchronized` | `push` → `Vector#addElement`（synchronized）；`pop`/`peek`/`search` 都是 `synchronized` | 单线程也走 monitor；JDK 15 起 HotSpot 默认禁用偏向锁（JEP 374）、JDK 18 移除，无竞争的 `synchronized` 不再是「零成本」（见 [synchronized 与锁升级](../concurrency/synchronized-and-lock-escalation.md)） |
| 是类不是接口 | API 里出现 `Stack` 类型就绑死实现 | 无法换成 ArrayDeque、并发实现或 mock |

```java
// QueueApiAndStackDemo.java 片段（JDK 21.0.6 运行）
Stack<Integer> stack = new Stack<>();
stack.push(1); stack.push(2); stack.push(3);
stack.insertElementAt(99, 0);                        // Vector 的方法：插到栈底
System.out.println(stack);                           // [99, 1, 2, 3]
System.out.println(stack.get(0));                    // 99  直接看栈底
System.out.println(stack.pop());                     // 3   栈顶仍是 3
System.out.println(stack instanceof java.util.List); // true
new Stack<Integer>().peek();                         // EmptyStackException
```

### 5.2 为什么没有 @Deprecated

本机 JDK 21 源码里 `Stack.java` 与 `Vector.java` 都**没有** `@Deprecated`（grep 计数为 0）。官方没有公开解释过原因（**未核实到任何官方声明**）；通行理解是：`@Deprecated` 保留给「有正确性/安全风险、应当尽快迁移」的 API，而 Stack/Vector 只是「设计不佳」，行为完全正确且被海量存量代码依赖，标记后会让无数项目冒出无法消除的警告，所以用 Javadoc 的 "should be used in preference to this class" 作为软性弃用信号。面试答「没被弃用，但 Javadoc 推荐 Deque（Deque 自 1.6 引入）」即可。

### 5.3 迁移：Deque 与 Collections.asLifoQueue

| Stack 写法 | 迁移到 Deque | 备注 |
| --- | --- | --- |
| `Stack<T> s = new Stack<>()` | `Deque<T> s = new ArrayDeque<>()` | 方法名 `push`/`pop`/`peek` 完全一样 |
| `s.empty()` | `s.isEmpty()` | |
| `s.search(o)`（1-based 距栈顶） | 无直接等价：用 `descendingIterator()` 手写扫描，或维护一个 `Map<T, Integer>` | 栈通常不该 `search` |
| `s.get(i)` / `insertElementAt` | 删除这类调用 | 这些正是要摆脱的破坏 LIFO 的入口 |
| 需要 `Queue` 类型但要求 LIFO | `Queue<T> q = Collections.asLifoQueue(deque)` | `@since 1.6` 的视图 |

`Collections#asLifoQueue` Javadoc 原文：「Returns a view of a Deque as a Last-in-first-out (Lifo) Queue. Method add is mapped to push, remove is mapped to pop and so on. This view can be useful when you would like to use a method requiring a Queue but you need Lifo ordering.」实现是内部类 `Collections.AsLIFOQueue extends AbstractQueue`：`add → addFirst`、`offer → offerFirst`、`poll → pollFirst`、`remove → removeFirst`、`peek → peekFirst`、`element → getFirst`，`iterator()` 直接转发 `q.iterator()`。

```java
// QueueApiAndStackDemo.java 片段（JDK 21.0.6 运行）
Deque<String> backing = new ArrayDeque<>();
Queue<String> lifoView = Collections.asLifoQueue(backing);
lifoView.add("a"); lifoView.add("b"); lifoView.add("c");   // add == addFirst
System.out.println(backing);                             // [c, b, a]
System.out.println(lifoView.poll() + " " + lifoView.poll());   // c b
System.out.println(lifoView);                            // [a]  迭代序是 deque 的 first→last，不是插入序
backing.addFirst("z");
System.out.println(lifoView.peek());                     // z   视图，双向可见
```

`@apiNote` 还提醒：「This method provides a view that inverts the sense of certain operations, but it doesn't reverse the encounter order. To obtain a reverse-ordered view, use the Deque.reversed method.」——即 `asLifoQueue` 改的是「add/remove 从哪端进出」，`Deque#reversed()` 改的是「first/last 的方向」（§2.3）。

---

## 6. PriorityQueue 源码：Object[] 上的二叉堆

### 6.1 结论与结构

**结论**：`PriorityQueue<E>`（`@since 1.5`，`extends AbstractQueue<E>`）是一个**可增长的 `Object[]` 上的二叉最小堆**，按 `comparator`（可为 null）或元素自然序排序；`offer`/`poll` O(log n)，`peek`/`size` O(1)，`remove(Object)`/`contains` O(n)；**无界**、**禁 null**、**线程不安全**、**不是 SequencedCollection**（demo：`new PriorityQueue<Integer>() instanceof SequencedCollection` 为 false）。

```java
// java.util.PriorityQueue 字段（JDK 21 与 JDK 8 相同）
private static final int DEFAULT_INITIAL_CAPACITY = 11;
transient Object[] queue;   // 注释：the two children of queue[n] are queue[2*n+1] and queue[2*(n+1)]
int size;
private final Comparator<? super E> comparator;   // null 表示自然序
transient int modCount;
```

| 关系 | 公式 |
| --- | --- |
| 索引 k 的父节点 | `(k - 1) >>> 1` |
| 索引 k 的左/右子节点 | `2k + 1` / `2k + 2`（源码用 `(k << 1) + 1` 与 `child + 1`） |
| 最后一个非叶节点 | `(size >>> 1) - 1`（`heapify` 的起点） |
| 堆顶（最小） | `queue[0]` |

```mermaid
flowchart TB
    n0["queue[0] = 1"] --> n1["queue[1] = 2"]
    n0 --> n2["queue[2] = 4"]
    n1 --> n3["queue[3] = 5"]
    n1 --> n4["queue[4] = 3"]
    arr["数组序 toString() = [1, 2, 4, 5, 3]　← 依次 offer 5, 1, 4, 2, 3 后的真实布局"]
```

上图就是 demo 里 `toString()` 打出的 `[1, 2, 4, 5, 3]`：只保证父 ≤ 子，**不保证数组整体有序**。

### 6.2 offer → siftUp

```java
// java.util.PriorityQueue#offer（JDK 21）
public boolean offer(E e) {
    if (e == null)
        throw new NullPointerException();
    modCount++;
    int i = size;
    if (i >= queue.length)
        grow(i + 1);
    siftUp(i, e);
    size = i + 1;
    return true;
}

private void siftUp(int k, E x) {
    if (comparator != null)
        siftUpUsingComparator(k, x, queue, comparator);
    else
        siftUpComparable(k, x, queue);
}
private static <T> void siftUpComparable(int k, T x, Object[] es) {
    Comparable<? super T> key = (Comparable<? super T>) x;   // 第一行就强转
    while (k > 0) {
        int parent = (k - 1) >>> 1;
        Object e = es[parent];
        if (key.compareTo((T) e) >= 0) break;   // 不比父小：停
        es[k] = e;                               // 父下沉
        k = parent;
    }
    es[k] = key;
}
```

要点：

- 新元素放在末尾（下标 `size`），**沿父链向上「挖洞」**，不是 swap——每层只写一次 `es[k] = e`，最后一次 `es[k] = key` 落位；
- 两版 `siftUp`（Comparable / Comparator）代码完全平行，源码注释说明「To simplify and speed up coercions and comparisons, the Comparable and Comparator versions are separated into different methods that are otherwise identical」——避免热循环里反复判断 comparator 与强转；
- `add` 就是 `return offer(e)`（PriorityQueue 覆写了 `AbstractQueue#add`），所以 `add` 在无界的 PriorityQueue 上永远不会抛 `IllegalStateException`。

### 6.3 poll → 把末尾元素 siftDown

```java
// java.util.PriorityQueue#poll（JDK 21）
public E poll() {
    final Object[] es;
    final E result;
    if ((result = (E) ((es = queue)[0])) != null) {
        modCount++;
        final int n;
        final E x = (E) es[(n = --size)];   // 取末尾元素
        es[n] = null;                        // 清槽
        if (n > 0) {
            final Comparator<? super E> cmp;
            if ((cmp = comparator) == null) siftDownComparable(0, x, es, n);
            else siftDownUsingComparator(0, x, es, n, cmp);
        }
    }
    return result;
}
```

`siftDownComparable(k, x, es, n)`：`half = n >>> 1`（只走到非叶），每层选**较小的孩子**（`if (right < n && c.compareTo(es[right]) > 0) c = es[child = right];`），若 `x` 不大于它就停，否则孩子上移、`k = child`；最后 `es[k] = key`。空队列 `poll()` 返回 null，`remove()` 走 `AbstractQueue#remove` 抛 `NoSuchElementException`。

```mermaid
sequenceDiagram
    participant C as 调用方
    participant PQ as PriorityQueue
    participant ES as queue[]
    C->>PQ: offer(0)（此时 size=5，数组序 [1, 2, 4, 5, 3]）
    PQ->>ES: i = 5，先不写 queue[5]
    Note over PQ: siftUp(5, 0)：parent = (5-1)>>>1 = 2
    PQ->>ES: 0 < queue[2]=4 → es[5]=4，k=2
    Note over PQ: parent = (2-1)>>>1 = 0
    PQ->>ES: 0 < queue[0]=1 → es[2]=1，k=0
    PQ->>ES: k=0 退出循环 → es[0]=0
    PQ-->>C: true（size=6，数组序 [0, 2, 1, 5, 3, 4]）
```

### 6.4 grow：小容量翻倍 + 2，大容量 1.5 倍

```java
// java.util.PriorityQueue#grow（JDK 21）
private void grow(int minCapacity) {
    int oldCapacity = queue.length;
    // Double size if small; else grow by 50%
    int newCapacity = ArraysSupport.newLength(oldCapacity,
            minCapacity - oldCapacity, /* minimum growth */
            oldCapacity < 64 ? oldCapacity + 2 : oldCapacity >> 1
                                       /* preferred growth */);
    queue = Arrays.copyOf(queue, newCapacity);
}
```

`ArraysSupport.newLength(old, minGrowth, prefGrowth)` = `old + max(minGrowth, prefGrowth)`，超过 `SOFT_MAX_ARRAY_LENGTH`（`Integer.MAX_VALUE - 8`）走 `hugeLength`，溢出抛 `OutOfMemoryError("Required array length …")`。JDK 8（1.8.0_202）没有 `ArraysSupport`，公式内联：`oldCapacity + ((oldCapacity < 64) ? (oldCapacity + 2) : (oldCapacity >> 1))`——策略相同。两版实测轨迹一致（`PriorityQueueInternalsDemo.java`，反射读 `queue.length`，JDK 21.0.6 与 JDK 1.8.0_202 输出相同）：

```text
start length = 11
offer 第 12 个元素触发扩容: 11 -> 24 (增加 13)      // 11 < 64 → 11 + (11 + 2)
offer 第 25 个元素触发扩容: 24 -> 50 (增加 26)      // 24 < 64 → 24 + (24 + 2)
offer 第 51 个元素触发扩容: 50 -> 102 (增加 52)     // 50 < 64 → 50 + (50 + 2)
offer 第 103 个元素触发扩容: 102 -> 153 (增加 51)   // 102 ≥ 64 → 102 + (102 >> 1)
offer 第 154 个元素触发扩容: 153 -> 229 (增加 76)
offer 第 230 个元素触发扩容: 229 -> 343 (增加 114)
```

**边界**：阈值 64 很小，所以 `PriorityQueue` 几乎从第四次扩容起就是 1.5 倍；默认 11 是 `@since 1.5` 的历史遗留。注意源码注释「This restriction of at least one is not actually needed, but continues for 1.5 compatibility」位于 `PriorityQueue(int, Comparator)` 构造器的 `initialCapacity < 1` 检查处，解释的是**容量下限 ≥1** 而非默认值 11；`PriorityQueue(Comparator)` 构造器 `@since 1.8`。

### 6.5 removeAt：先 siftDown 再 siftUp；heapify O(n)

`remove(Object)` = `indexOf(o)`（0..size-1 线性扫描，`o.equals`）+ `removeAt(i)`；`contains` = `indexOf(o) >= 0`。删中间元素后堆的修复要**双向**判断：

```java
// java.util.PriorityQueue#removeAt（JDK 21）
E removeAt(int i) {
    final Object[] es = queue;
    modCount++;
    int s = --size;
    if (s == i) es[i] = null;                 // 删的就是最后一个
    else {
        E moved = (E) es[s];                  // 末尾元素拿来填坑
        es[s] = null;
        siftDown(i, moved);                   // 先试着往下沉
        if (es[i] == moved) {                 // 没动：说明它可能比父小
            siftUp(i, moved);
            if (es[i] != moved) return moved; // 真的上移了：告诉迭代器"有元素跑到了前面"
        }
    }
    return null;
}
```

- 为什么必须双向：填坑的 `moved` 来自数组末尾，它与被删位置的父亲/孩子都**没有大小关系保证**——比孩子小且不小于父亲才停得下来；若 `siftDown` 一次都没移动（`es[i] == moved`），它可能比父亲小，需要 `siftUp`。
- 返回值 `moved` 专门给 `Itr#remove` 用：若元素从后面「跑到」了迭代器已经走过的前半段，就放进 `forgetMeNot` 队列（类型正是 `ArrayDeque<E>`），正常遍历结束后再吐出来，保证不漏。

```java
// java.util.PriorityQueue#heapify（JDK 21）
private void heapify() {
    final Object[] es = queue;
    int n = size, i = (n >>> 1) - 1;          // 最后一个非叶节点
    final Comparator<? super E> cmp;
    if ((cmp = comparator) == null)
        for (; i >= 0; i--)
            siftDownComparable(i, (E) es[i], es, n);
    else
        for (; i >= 0; i--)
            siftDownUsingComparator(i, (E) es[i], es, n, cmp);
}
```

源码注释：「This classic algorithm due to Floyd (1964) is known to be O(size).」`new PriorityQueue<>(Collection)`：参数是 `SortedSet` → 复用其 `comparator()` 且**不 heapify**（已有序）；是 `PriorityQueue` → 直接 `toArray()` 复制数组（已是堆）；否则 `initFromCollection` → 拷数组 + `heapify()`。demo 对比 `new PriorityQueue<>(list)` 与逐个 `offer` 的数组序不同（`[3, 5, 4, 7, 9, 6, 8]` vs `[3, 5, 4, 9, 7, 8, 6]`），但都是合法堆、poll 序列相同。`readObject` 也是读完后 `heapify()`；`writeObject` 写 `Math.max(2, size + 1)` 的数组长度「for compatibility with 1.5 version」。

### 6.6 迭代器：数组序、modCount fail-fast、forgetMeNot

与 `ArrayDeque` 不同，`PriorityQueue` **有 `modCount`**，`Itr` 用 `expectedModCount` 做标准 fail-fast；遍历顺序是 `queue[0..size)` 的**数组序**（Javadoc：「The iterator does not return the elements in any particular order」）。`Spliterator` 不报告 `ORDERED`，只报告 `SIZED | SUBSIZED | NONNULL`。

```text
PriorityQueueInternalsDemo.java（JDK 21.0.6，JDK 8 输出相同）
[1] 入队顺序 5 1 4 2 3
  toString()      = [1, 2, 4, 5, 3]   <- 底层数组序，不是全局有序
  iterator 遍历   = 1 2 4 5 3         <- 无序
  poll 到空       = 1 2 3 4 5         <- 唯一可靠的有序输出
```

Javadoc 给的替代方案原文：「If you need ordered traversal, consider using {@code Arrays.sort(pq.toArray())}.」

### 6.7 边界与代价

| 边界 | 表现 | 应对 |
| --- | --- | --- |
| 无界 | 只有「内部容量」没有上限，持续 offer 不消费 → OOM；Javadoc 明说「A priority queue is unbounded」 | 上层限流；`PriorityBlockingQueue` 同样无界，仍需自行控制 |
| 禁 null | `offer(null)` → `NullPointerException` | 同 ArrayDeque |
| 不可比较元素 | 无 comparator 时 `siftUpComparable` 第一行 `(Comparable) x` 强转 → `ClassCastException`。**版本差异**：JDK 8 的 `offer` 有 `if (i == 0) queue[0] = e; else siftUp(i, e);` 特判，第一个不可比较元素被静默接受、第二个才抛；JDK 11/21/23 源码已无特判，**第一次 offer 就抛**（demo 实测） | 显式传 `Comparator` |
| 相等元素顺序不稳定 | Javadoc：「If multiple elements are tied for least value, the head is one of those elements -- ties are broken arbitrarily」；demo 入队 `bb aa dd cc`（按长度比较）poll 出 `bb cc dd aa` | 需要 FIFO 打破平局：`Comparator.thenComparingLong(序号)` |
| 修改已入队元素 | 堆不会重排；demo：入队 `A(5) B(1)` 后把 A 改成 0，`peek()` 仍返回 `B(1)` | 改 key 后 `remove(obj)` 再 `offer(obj)`（demo 验证 peek 变为 `A(0)`）；或把 key 做成不可变、删除时重建条目 |
| 迭代无序 | `for (String s : pq)` 不是按优先级 | 有序输出 poll 到空，或 `Arrays.sort(pq.toArray())`；只要前 k 个用 `poll` k 次 |
| `remove(Object)` O(n) | 需要频繁任意删除时退化为 O(n) | 用 `TreeSet`/`TreeMap`（O(log n) 删除、有序遍历、范围查询） |
| 线程不安全 | Javadoc：「Note that this implementation is not synchronized」 | `PriorityBlockingQueue`（§7） |
| Comparator 契约 | 不一致的 comparator 会破坏堆不变量，表现为「错序」而非异常 | 见 [TreeMap 与排序体系](treemap-and-comparison.md) |

### 6.8 PriorityQueue vs 排序 vs TreeMap vs PriorityBlockingQueue

| 维度 | PriorityQueue | `Arrays.sort` | TreeMap / TreeSet | PriorityBlockingQueue |
| --- | --- | --- | --- | --- |
| 语义 | 动态集合，随时取最小 | 一次性全排序 | 有序映射/集合，范围查询 | 线程安全的 PQ |
| 入队/插入 | O(log n) | — | O(log n) | O(log n)，无界故 put 不阻塞 |
| 取最小 | O(1) peek，O(log n) poll | O(1) 取 a[0]（排完后） | O(log n) `firstEntry()` | O(log n)，空则 take 阻塞 |
| 任意删除 | O(n) | — | O(log n) | O(n) |
| 遍历有序 | 否 | 是 | 是 | 否 |
| 内存 | 数组，n + 冗余 | 原地，无额外 | 每 entry 一个节点 | 数组 + 1 把锁 |
| 适用 | 任务调度、Top-K、Dijkstra、合并 k 路有序流 | 只需一次全序 | 需要范围/floor/ceiling/有序遍历 | 多线程生产消费 |

**堆排序与 PriorityQueue 的关系**：两者共享同一套堆不变量与 sift 逻辑；堆排序 = `heapify` O(n) + n 次 `siftDown` O(log n) = O(n log n)、原地、无额外空间、一次性；`PriorityQueue` 则是可变的持久结构，支持动态插入/删除，为了「留空位扩容 + modCount + 迭代器」多付常数与内存。面试答「PQ 不是为了排序设计的；要全序用 sort，要动态取最小用 PQ」。Top-K（n 个里取最小 k 个）用容量 k 的大顶堆：O(n log k)，比全排序 O(n log n) 省。并发版与 `DelayQueue` 见 [并发容器与阻塞队列](../concurrency/concurrent-collections.md)。

---

## 7. 并发队列一句话地图

单线程 Queue/Deque 一律不是线程安全的；需要并发时按下表选型，机制（CAS/锁/条件变量）全部在 [并发容器与阻塞队列](../concurrency/concurrent-collections.md) 讲，本文只给入口：

| 实现（`@since`） | 一句话 |
| --- | --- |
| `ConcurrentLinkedQueue`（1.5） | CAS 无锁、无界、非阻塞 FIFO；`size()` 遍历 O(n) |
| `ConcurrentLinkedDeque`（1.7） | CAS 无锁双端队列 |
| `ArrayBlockingQueue`（1.5） | 有界循环数组，一把 `ReentrantLock` + `notFull`/`notEmpty` |
| `LinkedBlockingQueue`（1.5） | 两把锁（put/take）读写分离，默认容量 `Integer.MAX_VALUE` |
| `LinkedBlockingDeque`（1.6） | 双端阻塞队列 |
| `SynchronousQueue`（1.5） | 零容量，put 必须等到 take（`Executors.newCachedThreadPool` 用它） |
| `PriorityBlockingQueue`（1.5） | 二叉堆 + 一把锁，无界，`take` 阻塞到非空 |
| `DelayQueue`（1.5） | 二叉堆 + 到期时间，`take` 阻塞到到期 |
| `LinkedTransferQueue`（1.7） | 无锁 + `transfer()` 阻塞到被消费 |

---

## 8. 选型总表

| 维度 | ArrayDeque | LinkedList | Stack | PriorityQueue | ConcurrentLinkedQueue | BlockingQueue 家族 |
| --- | --- | --- | --- | --- | --- | --- |
| 两端操作 | ✅ O(1) | ✅ O(1) | ❌ 仅栈顶 | ❌ 仅堆顶 O(log n) | ❌ 仅 FIFO 两端 | Array/LinkedBlockingDeque ✅ |
| 优先级 | ❌ | ❌ | ❌ | ✅ 二叉堆 | ❌ | PriorityBlockingQueue ✅ |
| 容量 | 无界自动扩容 | 无界 | 无界（Vector 默认翻倍） | 无界自动扩容 | 无界 | 可有界（ArrayBlockingQueue 必须有界） |
| 线程安全 | ❌ | ❌ | ⚠️ 方法级 synchronized | ❌ | ✅ | ✅ |
| 阻塞 | ❌ | ❌ | ❌ | ❌ | ❌ | ✅ put/take |
| null | ❌ | ✅ | ✅ | ❌ | ❌ | ❌ |
| 内存 | 连续数组，n + 冗余 | 每元素一个 Node | 连续数组（Vector） | 连续数组，n + 冗余 | 每元素一个 Node | 视实现 |
| 索引访问 | ❌ | ✅ O(n) | ✅ O(1) | ❌ | ❌ | ❌ |
| 默认推荐场景 | 栈 / 单线程 FIFO | 需要同时是 List | **不要用** | 任务调度 / Top-K | 高并发无锁 FIFO | 生产者-消费者 |

---

## 9. 边界与排查清单

| 现象 | 根因 | 排查/修复 |
| --- | --- | --- |
| `NoSuchElementException` 栈顶是 `ArrayDeque#removeFirst` | 空队列上调用了 `remove/pop/getFirst/element` | 换 `pollFirst/peekFirst`，或先 `isEmpty()` |
| `NullPointerException` 栈顶是 `ArrayDeque#addFirst/addLast` | 存了 null（ArrayDeque 禁 null） | 用哨兵对象 / `Optional` / 改 LinkedList |
| `IllegalStateException: Queue full` | 有界队列（如 `ArrayBlockingQueue`）满了还 `add` | 文案来自 `AbstractQueue#add`；改 `offer` 或 `put` |
| `IllegalStateException: Sorry, deque too big` / `ArrayIndexOutOfBoundsException`（ArrayDeque） | 多线程无同步访问，`head/tail` 与 `elements` 的更新被撕裂，甚至 `grow` 中途被读到旧数组 | 加锁，或改 `ConcurrentLinkedDeque`/`LinkedBlockingDeque`；jstack 确认是否多线程写同一实例 |
| 边遍历边 `addLast`：JDK 8 抛 CME、JDK 9+ 不抛但新元素对迭代器不可见（元素仍在队列里） | 迭代器终点在创建时固定（§3.6） | 用 `Iterator#remove`；新增元素先收集到临时集合，遍历后再 `addAll` |
| `ClassCastException` 来自 `PriorityQueue#siftUpComparable` | 元素未实现 `Comparable` 且没传 `Comparator`；JDK 8 第一次 offer 不抛、第二次才抛，JDK 11+ 第一次就抛 | 构造时传 `Comparator.comparing(...)` |
| 优先级队列 poll 出的顺序「不对」 | 三种可能：① 用 `for-each` 看的顺序（数组序，本来无序）；② 入队后改了元素的 key（堆不重排）；③ comparator 不一致 | ① 用 `Arrays.sort(pq.toArray())` 验证；② 改 key 后 `remove` + `offer`；③ 检查 comparator 传递性与一致性 |
| `OutOfMemoryError` 且堆里有一个巨大 `Object[]` | PriorityQueue / ArrayDeque 无界，生产快于消费 | 看堆转储里 `PriorityQueue.queue` / `ArrayDeque.elements` 的长度；上层限流或改有界阻塞队列 |
| 任务队列吞吐上不去、CPU 不高 | `Stack`/`Vector` 的 synchronized 争用，或 `LinkedList` 节点分配带来的 GC | 换 `ArrayDeque`；并发场景换 j.u.c 实现 |
| ArrayDeque 占用远大于元素数 | 峰值后容量不回收；JDK 8 严格 2 的幂 | 峰值后 `new ArrayDeque<>(d)` 重建；预估容量传构造参数 |

---

## 10. 高频追问集

**Q1：Queue 的 add/offer、remove/poll、element/peek 区别？**
期望答案：同一操作两种失败策略。满/空时 `add` 抛 `IllegalStateException("Queue full")`、`offer` 返回 false；`remove`/`element` 抛 `NoSuchElementException`、`poll`/`peek` 返回 null。无界实现上 add/offer 永不失败。补充：Queue 接口没有 default 实现，骨架在 `AbstractQueue#add/remove/element`（靠 `offer` 的返回值与 `poll/peek` 的 null 判定，只适合禁 null 的实现）；ArrayDeque 不走 AbstractQueue，直接映射到 `addLast/removeFirst/getFirst`。

**Q2：Deque 当栈怎么用？**
期望答案：`Deque<T> s = new ArrayDeque<>();` 用 `push`（= `addFirst`）、`pop`（= `removeFirst`）、`peek`；栈空时 `pop` 抛 `NoSuchElementException`，防御用 `poll()`。不要用 `java.util.Stack`。

**Q3：为什么不用 Stack？**
期望答案：JDK 1.0 遗留，`extends Vector`：① 暴露 `insertElementAt/get/remove(int)` 等方法，能从栈底操作，LIFO 只靠约定；② 方法级 `synchronized`，单线程也付 monitor 代价（JDK 15 起无偏向锁）；③ 是具体类不是接口，无法替换实现。Javadoc 原文 "should be used in preference to this class" 推荐 `Deque<Integer> stack = new ArrayDeque<Integer>()`；没有 `@Deprecated`（官方未说明原因，通行理解是避免海量存量代码冒警告）。

**Q4：ArrayDeque 和 LinkedList 做队列哪个快？**
期望答案：通常 ArrayDeque，Javadoc 原文 "likely to be faster than LinkedList when used as a queue"。机制：连续数组 + 下标游标 vs 每元素一个 Node（三引用 + 对象头）、指针追逐、缓存不友好、GC 压力。代价：ArrayDeque 扩容要整段复制、峰值内存有冗余、禁 null；LinkedList 还实现 List、允许 null。

**Q5：ArrayDeque 为什么不允许 null？**
期望答案：`poll/peek` 用 null 表示「空」，`elements[head] == null` 就是空队列的判定（`pollFirst`、`getFirst` 都靠它），允许 null 会让「存了一个 null」与「空」无法区分；所以 `addFirst/addLast` 首行 `if (e == null) throw new NullPointerException();`，Javadoc "Null elements are prohibited"。Queue 接口注释也劝阻所有队列存 null，LinkedList 是被点名的例外。

**Q6：ArrayDeque 扩容怎么搬元素？**
期望答案：分版本。JDK 8：容量强制 2 的幂，`inc/dec` 用 `& (len-1)`，满（`head == tail`）时 `doubleCapacity` 翻倍，把 `[head, n)` 与 `[0, head)` 两段复制到新数组开头，`head=0, tail=n`。JDK 9+：不再要求 2 的幂，`inc/dec` 用比较回绕，数组恒留一个空槽区分空/满；`grow(needed)` 中 `<64` 加 `n+2`、否则加 `n>>1`，`Arrays.copyOf` 保留原位，只有回绕时把 `[head, oldLen)` 平移到新数组末尾（`head += newSpace`，tail 不动）；`addAll` 一次性预扩。JDK 12 起默认构造是 17 槽。

**Q7：PriorityQueue 底层是什么？**
期望答案：`Object[] queue` 上的二叉最小堆，父 `(k-1)>>>1`、子 `2k+1/2k+2`，堆顶 `queue[0]`；`DEFAULT_INITIAL_CAPACITY = 11`；`comparator` 为 null 用自然序；有 `modCount`；无界、禁 null、线程不安全、不是 SequencedCollection。

**Q8：PriorityQueue 的 offer/poll 复杂度？**
期望答案：offer = 末尾 `siftUp`，poll = 末尾元素放到堆顶 `siftDown`，都 O(log n)（扩容均摊）；peek/element/size O(1)；`remove(Object)`/`contains` 要先线性 `indexOf`，O(n)；`new PriorityQueue(Collection)` 的 `heapify` 是 O(n)。

**Q9：PriorityQueue 迭代有序吗？怎么有序输出？**
期望答案：无序，`Itr` 按 `queue[0..size)` 数组序走（`toString` 同理），`Spliterator` 不报告 ORDERED。要有序：`poll` 到空（O(n log n)），或 `Arrays.sort(pq.toArray())`；只要前 k 个就 `poll` k 次。

**Q10：怎么改已入队元素的优先级？**
期望答案：不能原地改——堆不会感知，`peek` 可能继续返回旧的最小值（demo：把 A 从 5 改成 0 后 peek 仍是 B）。正确做法是 `remove(obj)` 后改 key 再 `offer(obj)`（O(n) + O(log n)），或把 key 设计成不可变、用 `remove(Object)` 删旧条目再插入新条目；频繁改优先级考虑 `TreeSet` + 显式 comparator，或用「延迟删除」标记（堆里留旧条目，poll 到时校验版本号）。

**Q11：PriorityQueue 和堆排序的区别？**
期望答案：同一套堆不变量与 sift 逻辑。堆排序是对一个固定数组做 `heapify` + n 次 `siftDown`，原地 O(n log n)、无额外空间、一次性；PriorityQueue 是持久的可变数据结构，支持动态插入/删除/取最小，为此付出数组冗余、扩容复制、modCount、迭代器等成本。PQ 不是排序工具：要全序用 sort，要动态取最小用 PQ，Top-K 用容量 k 的堆。

**Q12：阻塞队列怎么选？**
期望答案：有界/无界、单锁/双锁、是否需要阻塞交接、是否需要优先级——ArrayBlockingQueue（有界、一把锁）、LinkedBlockingQueue（两把锁、默认近无界）、SynchronousQueue（零容量直接交接）、PriorityBlockingQueue（优先级）、DelayQueue（延迟）、LinkedTransferQueue（无锁 + transfer）。机制与生产者-消费者写法见 [并发容器与阻塞队列](../concurrency/concurrent-collections.md) §5。

**Q13：ArrayDeque 的迭代器创建后再往队列加元素，新元素看得到吗？会抛 CME 吗？**
期望答案：看不到——JDK 8 的 `fence = tail`、JDK 21 的 `remaining = size()` 都在创建时固定终点。是否抛 CME 两版不同：JDK 8 加尾后 `tail != fence` 抛；JDK 21 的 `next()` 只检查槽是否为 null，加尾不抛、静默忽略，头部/尾部被移除导致读到空槽才抛。两版都没有 modCount，fail-fast 是尽力而为，不能依赖。

---

## 11. 参考资料

- Java 21 API · Queue：<https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/Queue.html>
- Java 21 API · Deque：<https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/Deque.html>
- Java 21 API · ArrayDeque：<https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/ArrayDeque.html>
- Java 21 API · PriorityQueue：<https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/PriorityQueue.html>
- Java 21 API · Stack：<https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/Stack.html>
- Java 21 API · SequencedCollection：<https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/SequencedCollection.html>
- JEP 431（Sequenced Collections，JDK 21）：<https://openjdk.org/jeps/431>
- JEP 374（偏向锁废弃并默认禁用，JDK 15）：<https://openjdk.org/jeps/374>
- OpenJDK 源码（GitHub）：`openjdk/jdk` 与 `openjdk/jdk9u` 的 `src/java.base/share/classes/java/util/ArrayDeque.java` 提交历史——重写随 jsr166 CVS 2016-12 集成（`JDK-8170484`）；默认构造 17 槽（`JDK-8206123`，Fix Version 12）；反序列化数组长度校验（`JDK-8181048`，8u151 回移）
- 本文源码锚点（ArrayDeque，JDK 21）：字段 `elements/head/tail/MAX_ARRAY_SIZE`、`#inc` / `#dec` / `#sub`、`#elementAt` / `#nonNullElementAt`、`#grow` / `#newCapacity`、构造器 ×3、`#addFirst` / `#addLast` / `#addAll` / `#copyElements`、`#offerFirst` / `#offerLast`、`#removeFirst` / `#removeLast` / `#pollFirst` / `#pollLast`、`#getFirst` / `#getLast` / `#peekFirst` / `#peekLast`、`#removeFirstOccurrence` / `#removeLastOccurrence`、`#add` / `#offer` / `#remove()` / `#poll()` / `#element()` / `#peek()`、`#push` / `#pop`、`#delete`、`#size` / `#isEmpty` / `#iterator` / `#descendingIterator`、`DeqIterator` / `DescendingIterator`、`#spliterator` / `DeqSpliterator`、`#forEach` / `#removeIf` / `#bulkRemove` / `#bulkRemoveModified`、`#contains` / `#remove(Object)` / `#clear` / `#circularClear`、`#toArray`、`#clone`、`#writeObject` / `#readObject`
- 本文源码锚点（ArrayDeque，JDK 8）：`MIN_INITIAL_CAPACITY`、`#calculateSize` / `#allocateElements` / `#doubleCapacity` / `#copyElements(T[])`、`#addFirst` / `#addLast` / `#pollFirst` / `#pollLast`、`#removeFirstOccurrence` / `#removeLastOccurrence`、`#delete`、`#size`、`DeqIterator`（`fence = tail`）/ `DescendingIterator`、`#clear`、`#writeObject` / `#readObject`
- 本文源码锚点（Queue/Deque/SequencedCollection）：`Queue`（接口声明与类注释）、`AbstractQueue#add` / `#remove` / `#element` / `#clear` / `#addAll`、`Deque`（`extends Queue<E>, SequencedCollection<E>`、`#reversed`）、`SequencedCollection#getFirst` / `#getLast` / `#removeFirst` / `#removeLast` / `#addFirst` / `#addLast`、`ReverseOrderDequeView#of`
- 本文源码锚点（PriorityQueue）：`DEFAULT_INITIAL_CAPACITY`、字段 `queue/size/comparator/modCount`、构造器 ×7、`#ensureNonEmpty` / `#initFromPriorityQueue` / `#initElementsFromCollection` / `#initFromCollection`、`#grow`、`#add` / `#offer` / `#peek` / `#poll`、`#indexOf` / `#remove(Object)` / `#removeEq` / `#contains` / `#removeAt`、`#siftUp` / `#siftUpComparable` / `#siftUpUsingComparator`、`#siftDown` / `#siftDownComparable` / `#siftDownUsingComparator`、`#heapify`、`#comparator`、`#iterator` / `Itr`（`forgetMeNot`、`expectedModCount`）、`#spliterator` / `PriorityQueueSpliterator`、`#writeObject` / `#readObject`；`jdk.internal.util.ArraysSupport#newLength` / `#hugeLength`；JDK 8 `#offer` 的 `i == 0` 特判
- 本文源码锚点（Stack/Vector/Collections）：`Stack`（`extends Vector<E>`、`#push` / `#pop` / `#peek` / `#empty` / `#search`）、`Vector#addElement` / `#removeElementAt` / `#elementAt` / `#get(int)`、`Collections#asLifoQueue` 与 `Collections.AsLIFOQueue`
- 兄弟专题：[集合框架全景](collection-framework-overview.md)（SequencedCollection 总览）、[List 深入](arraylist-and-linkedlist.md)（LinkedList 节点、Vector/Stack 类设计）、[迭代器与 fail-fast](iterator-fail-fast-and-spliterator.md)（modCount 机制）、[TreeMap 与排序体系](treemap-and-comparison.md)（Comparator 契约）、[并发容器与阻塞队列](../concurrency/concurrent-collections.md)（BlockingQueue 四组 API 与并发队列）、[synchronized 与锁升级](../concurrency/synchronized-and-lock-escalation.md)（偏向锁废弃）

---

## 附：一页速记

**Queue / Deque 接口**
1. Queue 6 方法 = 3 操作 × 2 策略：add/remove/element 抛异常，offer/poll/peek 返回 false/null；满/空才分叉，无界实现上 add ≡ offer。
2. Queue 接口无 default；骨架在 `AbstractQueue#add`（offer 失败抛 `"Queue full"`）/`#remove`/`#element`（null 则 NSEE），只适合禁 null 的实现；ArrayDeque 不走它。
3. Deque 12 方法 = First/Last × 抛异常/特殊值；当队列 offer/poll/peek（= Last 进 First 出），当栈 push/pop/peek（= addFirst/removeFirst/getFirst）。
4. JDK 21：`Deque extends Queue, SequencedCollection`；`Deque#reversed()` 是视图（`ReverseOrderDequeView`），`reversed().reversed() == this`。

**ArrayDeque**
5. `Object[] elements` + `head/tail` 循环数组，两端 O(1)，contains/remove(Object) O(n)，禁 null（null 是空哨兵），非线程安全。
6. JDK 8：2 的幂 + `& (len-1)`，`MIN_INITIAL_CAPACITY=8`，默认 16 槽，满时 `doubleCapacity` 两段复制、head=0、tail=n；`new ArrayDeque(16)` → 32 槽。
7. JDK 9+ 重写（`JDK-8170484`）：不再 2 的幂，恒留 1 空槽，`inc/dec` 比较；`grow`：`<64` 加 `n+2`、否则 `n>>1`，copyOf 后只平移 head 段、tail 不动；JDK 12 起默认 `16 + 1` 槽（`JDK-8206123`）；轨迹 17→36→74→111→166。
8. 迭代器无 modCount：JDK 8 `fence = tail`（加尾抛 CME），JDK 21 `remaining = size()`（加尾不抛、新元素不可见）；都尽力而为。
9. 序列化只写 size + 元素（不写容量/head）；`clear()` 不缩容。

**ArrayDeque vs LinkedList vs Stack**
10. 默认 ArrayDeque（Javadoc：likely faster than LinkedList as queue / Stack as stack）；LinkedList 只在需要 List/null/ListIterator 时用。
11. Stack：`extends Vector`，暴露 Vector 全部方法破坏 LIFO，方法级 synchronized，类非接口；Javadoc 推荐 Deque；未 `@Deprecated`；迁移 `Deque<T> s = new ArrayDeque<>()`，需要 Queue 类型用 `Collections.asLifoQueue`（add→addFirst 视图）。

**PriorityQueue**
12. `Object[]` 二叉最小堆：父 `(k-1)>>>1`、子 `2k+1/2k+2`，`DEFAULT_INITIAL_CAPACITY=11`，comparator 可空，有 modCount。
13. offer = 末尾 siftUp（挖洞，非 swap）；poll = 末尾元素放堆顶 siftDown（选较小孩子）；O(log n)；peek O(1)；remove(Object)/contains O(n)（indexOf + removeAt 双向 sift）；heapify O(n)（Floyd 1964）。
14. grow：`<64` 加 `n+2`，否则 `n>>1`（`ArraysSupport.newLength`）；轨迹 11→24→50→102→153。
15. 无界（OOM）、禁 null、不可比较 → CCE（JDK 8 第二次 offer 才抛，JDK 11+ 第一次就抛）、相等元素顺序任意、改 key 不重排、迭代数组序无序（有序用 poll 到空或 `Arrays.sort(toArray())`）、线程不安全 → PriorityBlockingQueue、不是 SequencedCollection。

**一句话**
> Queue/Deque 的 API 只是「失败策略」的排列组合；性能与坑全在实现里——ArrayDeque 的空槽、PriorityQueue 的 sift、Stack 的 Vector 血统，各答一句「为什么」就够了。

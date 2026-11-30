# 集合的线程安全：synchronized 包装、Hashtable、ConcurrentHashMap 与 CopyOnWrite 选型（集合视角）

> 一句话概括：集合的线程安全不是「给集合加把锁」一件事，而是五种策略的取舍——不可变、只读视图、同步包装、并发容器、应用层写时复制；
> 它们分别在「谁被串行化」「迭代是否安全」「复合操作是否原子」「代价由谁承担」四个问题上给出不同答案，任何一维选错都会以 CME、丢数据或 CPU 100% 的形式在生产暴露。
> 本文从「为什么默认集合不安全」出发，讲清 `Collections.synchronized*`、`Vector`/`Hashtable`、`ConcurrentHashMap`、`CopyOnWriteArrayList` 的设计层机制与边界，并给出分类表、决策树与排查清单。

预计阅读时间：大约 125 分钟

所属主题：[Java 集合常见面试题总结](summary.md)

**版本基线**：以 **JDK 21（LTS）** 源码为主基线（本机 Corretto 21.0.6 `src.zip`，路径 `java.base/java/util/…`）；**JDK 8 是集合实现的分水岭**（ConcurrentHashMap 在 JDK 8 重写为「CAS + 桶头 synchronized」），JDK 7 / 8 的行为差异单独注明；JDK 9+ 特性注明引入版本——本篇涉及 **JDK 11 `CopyOnWriteArrayList` 写锁从 `ReentrantLock` 改为 `synchronized`**（已对照 JDK 8 / 11 / 21 三版源码）与 **JDK 24 JEP 491**（synchronized 不再 pin 虚拟线程）；**JDK 25 为当前最新 LTS**（2025-09 发布）。源码锚点用 `类名#方法名` 标注；ConcurrentHashMap 的 `putVal/transfer/addCount` 逐行走读、HashMap 并发事故的完整分析、BlockingQueue 家族与 ConcurrentLinkedQueue / SkipListMap 的源码级内容**源码级深度见 [并发容器与阻塞队列](../concurrency/concurrent-collections.md)**，本文只讲集合视角的设计层与选型，不重复源码走读。示例代码在 JDK 21.0.6（JDK 8 行为单独标注 1.8.0_202）上编译运行通过并注明输出；无法核实的内容已明确标注。

---

## 0. 阅读路线

| 读者 | 建议阅读 | 关注点 |
| --- | --- | --- |
| 初级（1 年内） | 1.1~1.3、2.1~2.2、3.1、4.1、4.4、5.1、6、7.1、10 | 默认集合为什么不安全、synchronizedList 怎么用、Hashtable / CHM / COW 一句话区别 |
| 中级（1~3 年） | 2.3~2.5、3.2、4.5~4.7、5.2~5.4、7.2、8.4 | 复合操作竞态、禁 null、computeIfAbsent 三个坑、COW 代价模型、拼装操作清单 |
| 高级（3 年+） | 2.4、3.3、4.2~4.3、4.8、5.2、7.3、9 | 放弃分段锁与选 synchronized 的理由、虚拟线程 pinning、COW 抛 CME 的边界、排查表 |
| 选型/架构 | 1.1、2.5、5.4、6、8 全部、9.3 | 五种策略分类表、决策树、场景选型、代码评审清单 |

目录：

1. 为什么默认集合不是线程安全的
2. 同步包装 Collections.synchronized*：单锁装饰器
3. Vector 与 Hashtable：JDK 1.0 的集合视角
4. ConcurrentHashMap 设计层（必考）
5. CopyOnWriteArrayList 设计层
6. 其他并发容器：一句话地图
7. 不可变集合与线程安全
8. 线程安全策略分类表与选型决策树（资深层）
9. 排查与工程实践
10. 高频追问集
11. 参考资料
12. 附：一页速记

---

## 1. 为什么默认集合不是线程安全的

### 1.1 设计取舍：性能、fail-fast 与历史遗留

**结论**：`ArrayList` / `HashMap` 不加锁不是疏忽而是选择。JDK 21 `ArrayList` 类 Javadoc 原文：「**Note that this implementation is not synchronized.** If multiple threads access an ArrayList instance concurrently, and at least one of the threads modifies the list structurally, it *must* be synchronized externally.」框架把「要不要同步」交给使用方，理由有三：

| 取舍 | 说明 | 证据 |
| --- | --- | --- |
| 大多数集合是线程封闭的 | 局部变量、单线程所有者的集合占绝大多数；默认加锁让这些场景白白付出 CAS、内存屏障、对象头膨胀的代价 | `ArrayList#add` 的私有重载只有三步：扩容判断、`elementData[s] = e`、`size = s + 1`，没有任何同步（1.3） |
| fail-fast 把并发 bug 提前暴露 | 迭代器用 `modCount` 检测结构修改，抛 `ConcurrentModificationException`（CME）——Javadoc 明说这是 best-effort 的**bug 检测**，不是正确性保障 | `ArrayList` Javadoc：「throw ConcurrentModificationException on a best-effort basis」；`modCount` 机制见 [迭代器与 fail-fast](iterator-fail-fast-and-spliterator.md) |
| Vector / Hashtable 是 JDK 1.0 遗留 | 两者早于集合框架（JDK 1.2），方法级 `synchronized` 是当时唯一顺手的选择；框架设计时没有把同步设为默认，而是另给 `Collections.synchronized*` 包装器 | JDK 21 `Hashtable` Javadoc：「Unlike the new collection implementations, Hashtable is synchronized」 |

**追问：为什么不把集合做成「默认安全、可选不安全」？** 因为「安全」不是一个开关：方法级同步只保证单操作原子，复合操作照样出事（2.3），迭代还要外部加锁（2.2）——默认 `synchronized` 会给出「线程安全」的错觉却挡不住真正的竞态，同时让绝大多数单线程场景变慢。真正的并发场景应该用为并发重新设计的容器（第 4~6 章），而不是给串行容器加锁。

### 1.2 非线程安全的三类后果

| 后果 | 表现 | 典型现场 |
| --- | --- | --- |
| 数据丢失 / 覆盖 | 两个线程都基于旧状态写，后写覆盖先写；自增丢失 | ArrayList 并发 `add` 后 `size()` 远小于预期；HashMap 并发 `put` 覆盖、`++size` 丢失（并发专题 §1） |
| 状态损坏 | 内部不变量被破坏：`size` 与数组实际内容不一致、扩容期间读到中间态 | `ArrayIndexOutOfBoundsException`（AIOOBE）；JDK 7 HashMap 扩容成环导致 `get` 死循环、CPU 100% |
| 异常 | fail-fast 迭代器抛 CME；索引越界抛 AIOOBE | 一个线程遍历、另一个线程 `add`；高并发 `add` 时偶现 AIOOBE |

三类后果的关系：**异常是最好的结果**（至少被看见了），**静默丢失最危险**——数据没了、日志没报错、对账时才发现。

### 1.3 可运行示例：ArrayList 并发 add 丢元素 + AIOOBE

**机制**：JDK 21 `ArrayList#add(E)` 委托私有重载 `add(e, elementData, size)`：

```java
// ArrayList#add(E)（JDK 21）
public boolean add(E e) {
    modCount++;
    add(e, elementData, size);        // elementData 与 size 是两次独立读取，不是一对原子快照
    return true;
}
// ArrayList 私有 add(E, Object[], int)
if (s == elementData.length)
    elementData = grow();
elementData[s] = e;                   // ① 写数组
size = s + 1;                         // ② 写 size：普通 int 自增，丢失更新
```

①②之间无原子性：线程 A、B 都读到 `size == s`，各写一次 `elementData[s]`（后者覆盖前者），再各自写 `size = s + 1`——**两次 add 只留下一个元素、size 只加 1**。AIOOBE 的来源更隐蔽：调用方先读 `elementData`（旧数组，长度 L）、再读 `size`（别的线程已扩容并 add 后变成 L + 1），于是 `elementData[L]` 写进旧数组越界。

```java
import java.util.ArrayList;
import java.util.Collections;
import java.util.List;
import java.util.Map;
import java.util.concurrent.ConcurrentHashMap;
import java.util.concurrent.CountDownLatch;

/** 8 个线程同时往 ArrayList / synchronizedList 做 add，统计丢失与异常 */
public class ArrayListRaceDemo {
    static final int THREADS = 8, PER_THREAD = 20_000;

    public static void main(String[] args) throws InterruptedException {
        run("new ArrayList<>()", new ArrayList<>());
        run("Collections.synchronizedList(new ArrayList<>())",
            Collections.synchronizedList(new ArrayList<>()));
    }

    static void run(String name, List<Integer> list) throws InterruptedException {
        CountDownLatch start = new CountDownLatch(1), done = new CountDownLatch(THREADS);
        Map<String, Integer> errors = new ConcurrentHashMap<>();
        for (int t = 0; t < THREADS; t++) {
            final int id = t;
            new Thread(() -> {
                try {
                    start.await();                                 // 同时开写
                    for (int i = 0; i < PER_THREAD; i++) list.add(id * PER_THREAD + i);
                } catch (Throwable e) {
                    errors.merge(e.getClass().getSimpleName(), 1, Integer::sum);
                } finally { done.countDown(); }
            }).start();
        }
        start.countDown();
        done.await();
        System.out.printf("%-48s 期望 %6d，实际 %6d，丢失 %6d，异常 %s%n",
                name, THREADS * PER_THREAD, list.size(), THREADS * PER_THREAD - list.size(), errors);
    }
}
```

运行环境 JDK 21.0.6，连续 4 次输出（数值每次不同，结论稳定）：

```text
new ArrayList<>()                                期望 160000，实际  55610，丢失 104390，异常 {ArrayIndexOutOfBoundsException=2}
new ArrayList<>()                                期望 160000，实际  63830，丢失  96170，异常 {ArrayIndexOutOfBoundsException=2}
new ArrayList<>()                                期望 160000，实际  50803，丢失 109197，异常 {ArrayIndexOutOfBoundsException=2}
Collections.synchronizedList(new ArrayList<>())  期望 160000，实际 160000，丢失      0，异常 {}
```

换成 `Collections.synchronizedList` 后精确 160000——每次 `add` 在 `mutex` 上互斥，①②成为临界区。但别急着下「synchronizedList 就安全了」的结论：2.2 与 2.3 会看到它只保证**单次方法调用**。

### 1.4 HashMap 的并发事故：一句话 + 链接

HashMap 无同步的后果比 ArrayList 更重：JDK 7 扩容头插可成环导致 `get` 死循环（CPU 100%），JDK 8 改尾插后不再成环但并发 put 仍覆盖丢数据、`++size` 仍丢失更新；可运行示例与 `transfer` / `putVal` 源码走读见 [并发容器与阻塞队列](../concurrency/concurrent-collections.md) §1，本文不重复。

---

## 2. 同步包装 Collections.synchronized*：单锁装饰器

### 2.1 装饰器实现：mutex 字段 + 方法级 synchronized

**结论**：`Collections.synchronizedList / synchronizedMap / synchronizedSet / synchronizedCollection` 返回的是**装饰器**——持有底层集合 `c`（Map 为 `m`）与一个互斥对象 `mutex`，每个方法用 `synchronized (mutex)` 包住对底层的单次调用。**不复制、不改底层数据结构**，是一层薄壳（装饰器模式在 JDK 中的位置见 [JDK 标准库中的设计模式巡礼](../../../design-patterns/patterns-in-jdk.md) §5.2）。

```java
// Collections.SynchronizedCollection（JDK 21，节选）
static class SynchronizedCollection<E> implements Collection<E>, Serializable {
    final Collection<E> c;      // Backing Collection
    final Object mutex;         // Object on which to synchronize

    SynchronizedCollection(Collection<E> c) {
        this.c = Objects.requireNonNull(c);
        mutex = this;           // 默认锁对象就是包装器自身
    }
    public boolean add(E e) {
        synchronized (mutex) {return c.add(e);}
    }
    public Iterator<E> iterator() {
        return c.iterator();    // Must be manually synched by user!
    }
    public Stream<E> stream()           { return c.stream(); }        // Must be manually synched by user!
    public Spliterator<E> spliterator() { return c.spliterator(); }   // Must be manually synched by user!
    @Override public void forEach(Consumer<? super E> consumer) {
        synchronized (mutex) {c.forEach(consumer);}
    }
    @Override public boolean removeIf(Predicate<? super E> filter) {
        synchronized (mutex) {return c.removeIf(filter);}
    }
}
```

三个包装类的层次与共享锁（JDK 21）：

```mermaid
classDiagram
    class SynchronizedCollection~E~ {
        +final Collection~E~ c
        +final Object mutex
        +add(E) boolean
        +iterator() Iterator~E~
    }
    class SynchronizedList~E~ {
        +final List~E~ list
        +get(int) E
        +listIterator() ListIterator~E~
        +sort(Comparator) void
    }
    class SynchronizedRandomAccessList~E~
    class SynchronizedMap~K,V~ {
        +final Map~K,V~ m
        +final Object mutex
        +put(K,V) V
        +computeIfAbsent(K,Function) V
    }
    SynchronizedCollection <|-- SynchronizedList
    SynchronizedList <|-- SynchronizedRandomAccessList
    note for SynchronizedMap "mutex = this（构造器赋值）<br/>keySet / entrySet / values 返回共享同一 mutex 的 SynchronizedSet / SynchronizedCollection"
```

要点：① `synchronizedList(list)` 按底层是否 `RandomAccess` 决定返回 `SynchronizedRandomAccessList` 还是 `SynchronizedList`，只影响 `Collections.binarySearch` 等工具的分派，不影响同步语义；② `SynchronizedMap#keySet / entrySet / values` 返回的视图是**共享同一个 `mutex`** 的 `SynchronizedSet` / `SynchronizedCollection`（源码 `new SynchronizedSet<>(m.keySet(), mutex)`），对视图的单次操作也被同一把锁保护；③ `SynchronizedList#subList` 同理返回共享 `mutex` 的 `SynchronizedList`。

### 2.2 迭代必须手动 synchronized：Javadoc 原文与示例

**结论**：`iterator()`、`listIterator()`、`spliterator()`、`stream()`、`parallelStream()` **都不加锁**——源码注释直写 `Must be manually synched by user!`。原因：迭代是「多次调用 `hasNext / next`」的长过程，包装器无法在 `iterator()` 返回后继续持锁，除非把锁泄露给调用方——Javadoc 正是这么要求的。

JDK 21 `Collections#synchronizedList` Javadoc 原文：

> It is imperative that the user manually synchronize on the returned list when traversing it via Iterator, Spliterator or Stream:
> ```java
> List list = Collections.synchronizedList(new ArrayList());
> synchronized (list) {
>     Iterator i = list.iterator(); // Must be in the synchronized block
>     while (i.hasNext())
>         foo(i.next());
> }
> ```
> Failure to follow this advice may result in non-deterministic behavior.

两个细节常被忽略：**`iterator()` 这一行本身也要在块内**（创建迭代器时要读 `modCount`）；`synchronizedMap` 的 Javadoc 特意写着「Synchronizing on m, not s!」——`keySet()` 可以在块外调用，但迭代 `keySet` 时锁的是 **map 对象**，不是 `keySet` 视图。

```java
import java.util.*;
import java.util.concurrent.CountDownLatch;
import java.util.concurrent.atomic.AtomicInteger;

/** synchronizedList：迭代不手动加锁 → CME；手动加锁 → 不抛；contains+add 复合操作 → 重复 */
public class SyncWrapperDemo {
    static long sink;

    public static void main(String[] args) throws InterruptedException {
        System.out.println("不手动同步迭代，CME 次数 = " + iterate(false));
        System.out.println("synchronized(list) 内迭代，CME 次数 = " + iterate(true));
        System.out.println("contains+add 复合操作后重复元素个数 = " + checkThenAct());
    }

    // 一个线程不断 add/remove，主线程反复遍历：不加锁遍历大概率抛 CME
    static int iterate(boolean manualSync) throws InterruptedException {
        List<Integer> list = Collections.synchronizedList(new ArrayList<>());
        for (int i = 0; i < 10_000; i++) list.add(i);
        CountDownLatch stop = new CountDownLatch(1);
        Thread writer = new Thread(() -> {
            while (stop.getCount() > 0) { list.add(0); list.remove(list.size() - 1); }
        });
        writer.start();
        int cme = 0;
        for (int round = 0; round < 2_000; round++) {
            try {
                if (manualSync) {
                    synchronized (list) {                 // Javadoc 要求：迭代必须在 synchronized (list) 内
                        for (Iterator<Integer> it = list.iterator(); it.hasNext(); ) sink += it.next();
                    }
                } else {
                    for (Iterator<Integer> it = list.iterator(); it.hasNext(); ) sink += it.next();
                }
            } catch (ConcurrentModificationException e) {
                cme++;
            }
        }
        stop.countDown();
        writer.join();
        return cme;
    }

    // 每个方法各自原子，拼起来不原子：两个线程都看到 !contains，于是各 add 一次
    static int checkThenAct() throws InterruptedException {
        List<Integer> list = Collections.synchronizedList(new ArrayList<>());
        int threads = 4, rounds = 2_000, keys = 500;
        CountDownLatch start = new CountDownLatch(1), done = new CountDownLatch(threads);
        for (int t = 0; t < threads; t++) {
            new Thread(() -> {
                try {
                    start.await();
                    for (int i = 0; i < rounds; i++) {
                        int k = i % keys;
                        if (!list.contains(k)) list.add(k);    // 反例：check-then-act
                    }
                } catch (InterruptedException e) { Thread.currentThread().interrupt(); }
                finally { done.countDown(); }
            }).start();
        }
        start.countDown();
        done.await();
        return list.size() - new HashSet<>(list).size();
    }
}
```

JDK 21.0.6 实测：

```text
不手动同步迭代，CME 次数 = 2000
synchronized(list) 内迭代，CME 次数 = 0
contains+add 复合操作后重复元素个数 = 39
```

2000 轮不加锁遍历**全部**抛 CME：写线程持续 `add / remove`，`ArrayList.Itr#next` 的 `checkForComodification` 一比对 `modCount` 就炸。这就是「包装器只保护单次调用」的字面含义。

**边界**：手动加锁后迭代安全，但**整个遍历期间持有 `mutex`**——底层是 `ArrayList` 时遍历快、持锁短；若是慢消费（每条记录做 IO）或底层是 `LinkedList` / 大 `HashMap`，所有读写线程全部排队。这是同步包装吞吐差的首要原因（2.4）。

### 2.3 复合操作仍不原子：check-then-act

**结论**：`synchronized*` 包装器保证的是**每个方法**在 `mutex` 上原子；「先检查再操作」「读改写」这类由两次调用拼出来的复合操作，两次调用之间锁已释放，别的线程可以插队。

```java
List<Integer> list = Collections.synchronizedList(new ArrayList<>());
Map<String, Integer> smap = Collections.synchronizedMap(new HashMap<>());
if (!list.contains(k)) list.add(k);                  // ❌ contains 与 add 各自原子，中间可被插入
Integer old = smap.get(k); smap.put(k, old + 1);     // ❌ 读改写丢失更新
if (!list.isEmpty()) list.remove(list.size() - 1);   // ❌ 看到非空后对方已删空 → IndexOutOfBoundsException

// ✅ 把复合操作放进同一个临界区（锁对象必须是包装器，见 2.5）
synchronized (list) {
    if (!list.contains(k)) list.add(k);
}
// ✅ 或改用容器自带的原子复合方法（4.6）
smap.merge(k, 1, Integer::sum);
```

JDK 21.0.6 实测「`isEmpty` 判空后 `remove(size - 1)`」竞态（2 个线程各 200 轮从 2000 个元素开始排空）：

```text
不加外层锁：IndexOutOfBoundsException 次数 = 186
synchronized(list) 包住两步：异常次数 = 0
```

186 次越界全部来自「线程 A 看到 `size == 1` 非空 → 线程 B 删掉最后一个 → A 执行 `remove(0)`」。完整代码：

```java
import java.util.*;
import java.util.concurrent.CountDownLatch;
import java.util.concurrent.atomic.AtomicInteger;

/** synchronizedList 上「isEmpty → remove(size-1)」复合操作的竞态 */
public class CompoundOpsDemo {
    public static void main(String[] args) throws InterruptedException {
        System.out.println("不加外层锁：IndexOutOfBoundsException 次数 = " + drain(false));
        System.out.println("synchronized(list) 包住两步：异常次数 = " + drain(true));
    }

    static int drain(boolean outerLock) throws InterruptedException {
        List<Integer> list = Collections.synchronizedList(new ArrayList<>());
        AtomicInteger errors = new AtomicInteger();
        for (int round = 0; round < 200; round++) {
            for (int i = 0; i < 2_000; i++) list.add(i);
            CountDownLatch start = new CountDownLatch(1), done = new CountDownLatch(2);
            for (int t = 0; t < 2; t++) {
                new Thread(() -> {
                    try {
                        start.await();
                        while (true) {
                            if (outerLock) {
                                synchronized (list) {                  // 两步在一个临界区内
                                    if (list.isEmpty()) break;
                                    list.remove(list.size() - 1);
                                }
                            } else {
                                if (list.isEmpty()) break;             // ① 看到非空
                                list.remove(list.size() - 1);          // ② 到这里可能已被对方删空
                            }
                        }
                    } catch (IndexOutOfBoundsException e) {
                        errors.incrementAndGet();
                    } catch (InterruptedException e) {
                        Thread.currentThread().interrupt();
                    } finally { done.countDown(); }
                }).start();
            }
            start.countDown();
            done.await();
        }
        return errors.get();
    }
}
```

一个容易答错的细节：**包装器覆写了 JDK 8 引入的 `Map` / `Collection` 默认方法**——JDK 21 `SynchronizedMap` 对 `putIfAbsent`、`remove(k, v)`、`replace`、`computeIfAbsent`、`computeIfPresent`、`compute`、`merge`、`getOrDefault`、`forEach`、`replaceAll` 全部 `synchronized (mutex)` 包住底层调用（JDK 8 同样覆写）；`SynchronizedCollection` / `SynchronizedList` 也覆写了 `forEach`、`removeIf`、`replaceAll`、`sort`。所以在 `synchronizedMap` 上 `computeIfAbsent` 是原子的——但 `containsKey + put` 这种拼装的写法永远不原子。4.6 给出三种植器下同一方法的原子性对照。

### 2.4 性能特征与代价

| 维度 | 表现 | 根因 |
| --- | --- | --- |
| 锁的形态 | **单把 mutex**，读、写、迭代全部互斥 | 所有方法 `synchronized (mutex)`；`get` / `contains` / `size` 也要抢锁（与 CHM 无锁 `get` 的根本差异） |
| 读多写少 | 吞吐随线程数**不升反降** | 读线程本可并行，却排队进同一临界区；竞争激烈时 monitor 膨胀为重量级锁，线程 park / unpark 切换 |
| 迭代 | 持锁时间长，期间所有读写阻塞 | 2.2 的手动 `synchronized (list)` 覆盖整个遍历 |
| 线程状态 | 竞争线程 `BLOCKED (on object monitor)`，栈上 `- locked <0x…> (a java.util.Collections$SynchronizedMap)` | monitor 阻塞在 JVM 层表现为 BLOCKED（与 `ReentrantLock` 排队的 WAITING 不同，见 [线程基础与生命周期](../concurrency/thread-basics-and-lifecycle.md)） |
| 无竞争开销 | JDK 15 起偏向锁默认禁用（JEP 374，JDK 18 移除），无竞争 `synchronized` 仍是轻量级锁的 CAS + 内存屏障 | 锁升级细节见 [synchronized 与锁升级](../concurrency/synchronized-and-lock-escalation.md) |

**代价的核心**：`synchronizedMap` 的锁粒度与 Hashtable 完全相同（全表一把），它相对 Hashtable 的优势只是「可以包装任意 Map、不要求独立类」；相对 CHM 没有任何并发优势。工程上它只适合**低竞争、集合小、读写都稀疏**的场景（例如配置项数量很少且访问不频繁），以及「需要 `Collections` 的 API 一致性、又不想引入 j.u.c」的过渡写法。

### 2.5 与 unmodifiable 的组合顺序

**结论**：`Collections.unmodifiableList(Collections.synchronizedList(list))` 是常见发布写法（对外只读、内部可写），但有两个边界必须知道：

1. **锁对象是 `synchronized*` 包装器**（`mutex = this`）；`unmodifiable` 视图本身没有任何同步（JDK 21 `UnmodifiableMap` 源码中 `synchronized` 出现 0 次，`UnmodifiableCollection#iterator` 直接 `return c.iterator()`）。写线程与迭代线程必须 `synchronized (syncList)`，**`synchronized (readOnlyView)` 锁的是另一个对象，完全无效**。
2. 若底层集合在构造后再也不改，`unmodifiable` 视图就「事实上不可变」，此时 `synchronized*` 层是多余的——直接 `List.copyOf(list)` 更干净（真不可变的实现见 [不可变集合与工具类坑](immutable-collections-and-pitfalls.md)）。

```java
import java.util.*;
import java.util.concurrent.CountDownLatch;

/** unmodifiable(synchronizedList(list))：迭代时的锁对象必须是 synchronized 包装器（mutex == this） */
public class ComposeOrderDemo {
    static long sink;

    public static void main(String[] args) throws InterruptedException {
        List<Integer> sync = Collections.synchronizedList(new ArrayList<>());
        List<Integer> ro = Collections.unmodifiableList(sync);        // 对外发布的只读视图
        for (int i = 0; i < 5_000; i++) sync.add(i);

        CountDownLatch stop = new CountDownLatch(1);
        Thread owner = new Thread(() -> {                              // 持有者：按规范在 sync 上加锁后修改
            while (stop.getCount() > 0) {
                synchronized (sync) { sync.add(0); sync.remove(sync.size() - 1); }
            }
        });
        owner.start();
        int wrong = iterate(ro, ro), right = iterate(ro, sync);
        stop.countDown();
        owner.join();
        System.out.println("synchronized (ro) 迭代 → CME " + wrong + " 次；synchronized (sync) 迭代 → CME " + right + " 次");
    }

    static int iterate(List<Integer> view, Object lock) {
        int cme = 0;
        for (int round = 0; round < 1_000; round++) {
            try {
                synchronized (lock) {
                    for (Iterator<Integer> it = view.iterator(); it.hasNext(); ) sink += it.next();
                }
            } catch (ConcurrentModificationException e) { cme++; }
        }
        return cme;
    }
}
```

JDK 21.0.6 实测：

```text
synchronized (ro) 迭代 → CME 1000 次；synchronized (sync) 迭代 → CME 0 次
```

**实践**：「持有者偶尔写、大量读者读」的列表，与其用「unmodifiable + synchronizedList + 记住锁谁」，不如直接 `CopyOnWriteArrayList`（第 5 章）：读者无锁、迭代不抛异常，代价是写时复制。

---

## 3. Vector 与 Hashtable：JDK 1.0 的集合视角

### 3.1 方法级 synchronized 只覆盖单次调用

**结论**：`Vector` 与 `Hashtable` 把**几乎每个公开实例方法**都写成 `public synchronized`（锁 `this`）——JDK 21 `Hashtable` 中 `get`、`put`、`size`、`containsKey`、`putIfAbsent`、`computeIfAbsent`、`compute`、`merge` 等全部 `synchronized`；`Vector` 的 `add`、`get`、`size`、`forEach`、`replaceAll`、`sort` 同理。它们与 2.x 的 `synchronized*` 包装器在**并发语义上等价**：单次调用原子、复合操作不原子、迭代需要外部锁。

一个常被忽略的细节：`Vector#iterator()` 的签名是 `public synchronized Iterator<E> iterator()`——`synchronized` **只保护「创建迭代器」这一瞬间**，之后 `hasNext / next` 不持锁，`Itr` 仍是 fail-fast（`checkForComodification`）。而 `Vector#elements()`、`Hashtable#keys() / elements()` 返回的 `Enumeration` **不是 fail-fast**——JDK 21 `Hashtable` Javadoc 原文：

> The Enumerations returned by Hashtable's keys and elements methods are not fail-fast; if the Hashtable is structurally modified at any time after the enumeration is created then the results of enumerating are undefined.

```java
import java.util.*;

/** Vector / Hashtable 的同步方法只覆盖「单次调用」：迭代器 fail-fast，Enumeration 不是（单线程即可复现） */
public class LegacySyncDemo {
    public static void main(String[] args) {
        Vector<String> v = new Vector<>(List.of("a"));
        Iterator<String> it = v.iterator();          // synchronized 只保护"创建迭代器"这一下
        v.add("b");                                  // 结构修改：之后 it.next() 抛 CME
        try {
            it.next();
        } catch (RuntimeException e) {
            System.out.println("Vector 迭代中修改 → it.next() 抛 " + e.getClass().getSimpleName());
        }
        Enumeration<String> en = v.elements();       // Enumeration 不是 fail-fast
        v.add("c");
        System.out.println("Vector 迭代中修改 → elements() 仍返回 " + en.nextElement() + "，不抛异常（结果未定义）");

        Hashtable<String, String> ht = new Hashtable<>();
        ht.put("k", "v");
        Iterator<String> keys = ht.keySet().iterator();
        ht.put("k2", "v2");
        try {
            keys.next();
        } catch (RuntimeException e) {
            System.out.println("Hashtable 迭代中修改 → keySet().iterator() 抛 " + e.getClass().getSimpleName());
        }
        Enumeration<String> htKeys = ht.keys();
        ht.put("k3", "v3");
        System.out.println("Hashtable 迭代中修改 → keys() 仍返回 " + htKeys.nextElement() + "，不抛异常（结果未定义）");
    }
}
```

JDK 21.0.6 实测（单线程即可复现，无需并发）：

```text
Vector 迭代中修改 → it.next() 抛 ConcurrentModificationException
Vector 迭代中修改 → elements() 仍返回 a，不抛异常（结果未定义）
Hashtable 迭代中修改 → keySet().iterator() 抛 ConcurrentModificationException
Hashtable 迭代中修改 → keys() 仍返回 k，不抛异常（结果未定义）
```

**工程含义**：老代码里 `for (Enumeration<?> e = vector.elements(); e.hasMoreElements();)` 在并发修改下**不会报错**，只会悄悄漏元素或读到脏值——比 CME 更难排查。迁移时把 `Enumeration` 换成迭代器或 `forEach`，至少让 bug 显形。

### 3.2 Hashtable 与 ConcurrentHashMap：只看并发维度

`Hashtable` vs `HashMap` 的完整对比（null、扩容、继承体系、`Properties`）归 [Map 家族](map-family-and-navigation.md)；本节只回答「作为并发容器，Hashtable 差在哪」：

| 维度 | Hashtable | Collections.synchronizedMap | ConcurrentHashMap（JDK 8+） |
| --- | --- | --- | --- |
| 锁形态 | 方法 `synchronized(this)`，全表一把 | `synchronized(mutex)`，全表一把 | 空桶 CAS；非空桶 `synchronized` 锁**桶头节点** |
| 并发读 | 读也抢锁 | 读也抢锁 | `get` 全程无锁（volatile 读） |
| 并发写 | 任意时刻 1 个 | 任意时刻 1 个 | 不同桶并行；同桶串行 |
| 迭代 | 迭代器 fail-fast，须外部 `synchronized(ht)`；`Enumeration` 不 fail-fast | fail-fast，须外部 `synchronized(sm)` | 弱一致迭代器，无需外部锁、不抛 CME |
| 复合方法 | `computeIfAbsent / merge` 等已覆写为 `synchronized`（原子） | 同左（原子） | 桶锁内原子（4.6） |
| size | 持锁精确 | 持锁精确 | 弱一致估计（4.4） |
| null | 键值都禁 | 取决于底层 Map | 键值都禁（4.5） |
| 扩容 | 持锁全表 `rehash` | 取决于底层 | 多线程协助扩容（源码见并发专题 §3.7） |
| 状态 | 未 `@Deprecated`，Javadoc 推荐 HashMap / ConcurrentHashMap | 未 `@Deprecated` | 推荐默认 |

JDK 21 `Hashtable` 类 Javadoc 原文：「If a thread-safe implementation is not needed, it is recommended to use HashMap in place of Hashtable. If a thread-safe highly-concurrent implementation is desired, then it is recommended to use ConcurrentHashMap in place of Hashtable.」——**官方把「线程安全」和「高并发」分开说**：Hashtable 是前者，不是后者。

### 3.3 「慢」的真实原因

不是「`synchronized` 关键字慢」（JDK 21 的 `synchronized` 无竞争时开销极低），而是**串行化范围**：

1. **读写全部串行**：10 个线程只读也要排 10 次队；CHM 的读完全并行。
2. **迭代要外部锁，锁住全表**：`synchronized (ht) { for (...) }` 期间所有写阻塞——读多写少的缓存场景，一次全表扫描就把写线程冻住。
3. **锁竞争退化**：线程一多，monitor 膨胀为重量级锁，抢锁失败的线程 park → 内核调度唤醒，一次冲突的代价是微秒级，而临界区本身只有几十纳秒。

---

## 4. ConcurrentHashMap 设计层（必考）

> 本节回答「怎么设计的、为什么这样设计、边界在哪」；`putVal / initTable / transfer / addCount` 的逐行走读、`sizeCtl` 多语义、树化三阈值等源码级内容见 [并发容器与阻塞队列](../concurrency/concurrent-collections.md) §2~3，本文不复述。

### 4.1 JDK 7 Segment vs JDK 8 桶锁

**结论**：JDK 7 的 CHM 是「分段锁」——`Segment[]` 数组，每个 `Segment` **继承 `ReentrantLock`**，锁粒度是段（默认 `DEFAULT_CONCURRENCY_LEVEL = 16`）；JDK 8 重写为与 HashMap 同构的 `Node[]` + 链表 + 红黑树，锁粒度细化到**单个桶的头节点**，空桶写入纯 CAS。

```mermaid
flowchart LR
    subgraph JDK7 ["JDK 7：Segment 分段锁"]
        S0["Segment 0<br/>extends ReentrantLock"] --> T0["HashEntry[]"]
        S1["Segment 1<br/>extends ReentrantLock"] --> T1["HashEntry[]"]
        S15["Segment 15<br/>extends ReentrantLock"] --> T15["HashEntry[]"]
    end
    K["key.hashCode()"] -->|"高位选段<br/>(h >>> segmentShift) & segmentMask"| S1
    S1 -->|"段内低位选桶<br/>(tab.length - 1) & h"| T1
```

```mermaid
flowchart TD
    P["put(key, value)"] --> H["hash = spread(key.hashCode())"] --> I["i = (n - 1) & hash 定位桶"]
    I --> N3["tab[i] == null<br/>casTabAt 放首节点：无锁"]
    I --> N4["tab[i].hash == MOVED (-1)<br/>ForwardingNode：helpTransfer 协助扩容"]
    I --> N1["tab[i] 链表<br/>synchronized (桶头 f)，二次校验 tabAt(tab, i) == f"]
    I --> N2["tab[i] 为 TreeBin (-2)<br/>synchronized (f) 后 putTreeVal"]
    N1 --> Q["addCount：计数 + 检查扩容"]
    N2 --> Q
    N3 --> Q
    N4 --> I
```

| 维度 | JDK 7 | JDK 8+ |
| --- | --- | --- |
| 结构 | `Segment[]` + `HashEntry[]`，两级定位 | `Node[]` + 链表 + 红黑树（`TreeBin`），一级定位 |
| 锁对象 | `Segment`（`extends ReentrantLock`） | 桶头 `Node`（`synchronized (f)`），进锁后二次校验 `tabAt(tab, i) == f` |
| 并发度 | 段数，默认 16，**创建后不可变** | 理论上限 = 桶数 |
| 空桶写入 | 也要拿段锁 | `casTabAt` 一条 CAS，无锁 |
| 读 | 无锁（`HashEntry.value / next` volatile） | 无锁（`Node.val / next` volatile + `tabAt`） |
| 扩容 | 段内独立 | 全表多线程协助：`ForwardingNode` 占位 + `helpTransfer` |
| 计数 | 各段 `count`，`size` 乐观两次再锁全段 | `baseCount` + `CounterCell[]`（LongAdder 思路） |
| 树化 | 无 | 链表 ≥ 8 且表长 ≥ 64 |
| `concurrencyLevel` | 决定段数 | **只是初始容量的提示**：JDK 21 构造器 `if (initialCapacity < concurrencyLevel) initialCapacity = concurrencyLevel;`，不再决定锁粒度 |

### 4.2 追问一：JDK 8 为什么放弃分段锁

期望答案三层：

1. **锁粒度**：段锁让同一段内不同桶的写互斥；桶头锁让「不同桶并行」成为结构保证，空桶更是无锁 CAS。段数在构造后固定，热点 key 集中在少数段时并发度上不去。
2. **内存与结构**：少一层 `Segment` 对象（每个 `Segment` 是一个 `ReentrantLock`，带 AQS `state` 与队列字段）与一级数组；定位从两次变一次。
3. **扩容与计数**：段内扩容只能单线程；JDK 8 的 `transfer` 让后来写入的线程「先帮忙搬家再写」（`helpTransfer`），扩容不再是一个线程的独角戏；计数从「锁全段统计」改为分散 CAS。

### 4.3 追问二：为什么用 synchronized 而不是 ReentrantLock

期望答案（结合 [AQS 与 Lock 家族](../concurrency/aqs-and-locks.md)、[synchronized 与锁升级](../concurrency/synchronized-and-lock-escalation.md)）：

- **锁粒度已经细到桶头，竞争极低**——此时锁的成本主要看「无竞争 / 低竞争路径」：`synchronized` 由 JVM 实现，无竞争时只是一次 CAS 改对象头 + 内存屏障；`ReentrantLock` 要走 AQS 的 `state` CAS、可能分配 `Node` 入队，而且每个桶都要常备一个 `ReentrantLock` 对象（内存开销随桶数线性增长）。用 `synchronized (f)` 直接锁**已存在的桶头节点**，零额外对象。
- **JVM 能持续优化 synchronized**：锁消除、锁粗化、内联后的标量替换等是 JVM 层能力，JDK 升级即受益；`ReentrantLock` 是 Java 库代码，优化空间在库内。注意「偏向锁让 synchronized 几乎零成本」这条**已过时**——偏向锁 JDK 15（JEP 374）起默认禁用、JDK 18 移除；今天的理由是轻量级锁 + JVM 级优化 + 零对象开销，不要再答「因为偏向锁」。
- **不需要 ReentrantLock 的高级特性**：桶锁临界区极短、不需要中断、没有 `Condition`、不要求公平、可重入也无意义（同一次 put 不会重入）。
- **JDK 11 的 `CopyOnWriteArrayList` 从 `ReentrantLock` 改回 `synchronized`**（5.1）是同一取向的佐证——源码注释直说「mild preference for builtin monitors over ReentrantLock when either will do」。

### 4.4 size() 弱一致与 mappingCount()

**结论**：CHM 的 `size()` 是**无锁统计的近似值**。JDK 21 `mappingCount` Javadoc 原文：「The value returned is an estimate; the actual count may differ if there are concurrent insertions or removals.」

| 方法 | 返回 | 语义（JDK 21 源码） |
| --- | --- | --- |
| `size()` | `int` | `sumCount()` 截断到 `[0, Integer.MAX_VALUE]` |
| `mappingCount()` | `long` | `sumCount()` 原值，负数归 0（源码注释 `// ignore transient negative values`）；Javadoc 推荐用它，映射数可能超过 int |
| `isEmpty()` | `boolean` | `sumCount() <= 0`，同样弱一致 |

机制一句话：`sumCount()` = `baseCount` + 遍历 `CounterCell[]` 求和，不加锁、不暂停写入（`addCount / fullAddCount` 源码见并发专题 §3.8）。**边界**：`if (map.size() == 0) {...}` 不是可靠的「空判断」——统计期间别的线程可能刚 put 成功；但 `size()` 也不会返回离谱的值，用于监控、日志、容量评估足够。

### 4.5 key / value 为什么不能 null

**结论**：不是实现限制，而是**并发下 null 有二义性且无法消除**——`get(k)` 返回 null 分不清「键不存在」还是「值就是 null」；单线程 HashMap 可用 `containsKey` 复查，并发下两次调用之间 map 可能已变，复查不可靠。Doug Lea 的原话与哨兵对象替代方案见 [并发容器与阻塞队列](../concurrency/concurrent-collections.md) §3.9；源码层面 JDK 21 `ConcurrentHashMap#putVal` 首行 `if (key == null || value == null) throw new NullPointerException();`。

### 4.6 原子复合操作表：HashMap / synchronizedMap / Hashtable / CHM

**结论**：同一个方法名，在不同容器里的原子性不同——这是面试与评审最容易混淆的点。

| 操作 | HashMap | `Collections.synchronizedMap` | Hashtable | ConcurrentHashMap |
| --- | --- | --- | --- | --- |
| `containsKey(k)` + `put(k, v)` | ❌ 无同步 | ❌ 两次调用之间锁已释放 | ❌ 同左 | ❌ 同左 → 用 `putIfAbsent` |
| `putIfAbsent(k, v)` | ❌ 覆写为 `putVal(…, true)` 但无同步 | ✅ 覆写为 `synchronized (mutex)` | ✅ `public synchronized` | ✅ 桶锁内原子 |
| `remove(k, v)` / `replace(k, v)` / `replace(k, old, new)` | ❌ | ✅ 覆写 | ✅ `synchronized` | ✅ 桶锁内原子 |
| `get(k)` + 修改 + `put(k, v')` | ❌ 丢失更新 | ❌ | ❌ | ❌ → `merge` / `compute` / `computeIfPresent` |
| `computeIfAbsent` / `computeIfPresent` / `compute` / `merge` | ❌ 覆写但无同步 | ✅ 覆写为 `synchronized (mutex)` | ✅ `public synchronized` | ✅ 桶锁内原子；函数里不得再操作本 map（4.7） |
| `forEach` | ❌ | ✅ 覆写，整体持锁 | ✅ `synchronized` | 弱一致遍历、不抛 CME，但遍历期间可见并发修改 |
| `replaceAll` | ❌ | ✅ 覆写，整体持锁 | ✅ `synchronized` | 逐条 `replaceNode` CAS 重试，**整体不原子** |

### 4.7 computeIfAbsent 的三个坑（可运行）

**结论**：`computeIfAbsent` 是 check-then-act 的官方解法，但 Javadoc 契约有三条硬约束——"The entire method invocation is performed atomically ... Some attempted update operations on this map by other threads may be blocked while computation is in progress, so the computation should be short and simple." 与 "The mapping function must not modify this map during computation." 违反它们分别对应三个坑。

**机制**（JDK 21 源码 `ConcurrentHashMap#computeIfAbsent`）：桶空时先 `new ReservationNode()`（`hash = RESERVED = -3`），在 `synchronized (r)` 内 CAS 把占位节点放进桶，**在 `synchronized (r)` 内执行 `mappingFunction.apply(key)`**，`finally` 里 `setTabAt` 用真实节点替换占位（函数返回 null 则放 null，即不建立映射）；桶非空时 `synchronized (f)` 锁桶头、遍历链表，未命中则在**持锁状态**下执行函数并尾插。

| 坑 | 现象 | 根因 | 版本 |
| --- | --- | --- | --- |
| ① 映射函数里修改**同一个 map** | `IllegalStateException: Recursive update` | 同桶：桶头已是 `ReservationNode`（`f instanceof ReservationNode`）或函数执行期间链表被追加（`pred.next != null`）→ JDK 9+ 检测后抛出；**JDK 8 没有该检测，`binCount` 保持 0 导致外层 for 死循环（livelock，CPU 100%）** | 抛异常：JDK 9+（JDK-8062841 / JDK-8074374，见并发专题 §3.10） |
| ② 映射函数**耗时长** | 同桶其他写线程阻塞，异桶不受影响 | 函数在 `synchronized (r)` / `synchronized (f)` 内执行，持锁期间同桶 put / remove 全等 | 全版本 |
| ③ 映射函数**返回 null** | 不建立映射：`get` 仍为 null、`containsKey` false、`size` 不变 | `if ((val = mappingFunction.apply(key)) != null) node = new Node<>(...)`，null 则 `setTabAt(tab, i, null)` 清掉占位 | 全版本 |

```java
import java.util.concurrent.ConcurrentHashMap;
import java.util.concurrent.CountDownLatch;
import java.util.concurrent.TimeUnit;

/** computeIfAbsent 的三个坑：递归更新 / 返回 null 不写入 / 映射函数持桶锁阻塞同桶写 */
public class ComputeIfAbsentPitfallsDemo {
    public static void main(String[] args) throws InterruptedException {
        pitfall1_recursiveUpdate();
        pitfall2_nullResult();
        pitfall3_longMappingFunction();
    }

    // 坑 1：映射函数里再操作同一个 map（默认容量 16 下 16 与 32 同落桶 0）
    static void pitfall1_recursiveUpdate() {
        ConcurrentHashMap<Integer, Integer> map = new ConcurrentHashMap<>();
        try {
            map.computeIfAbsent(16, k -> { map.computeIfAbsent(32, k2 -> 32); return 16; });
            System.out.println("坑 1：没有抛异常（意外）");
        } catch (IllegalStateException e) {
            System.out.println("坑 1：IllegalStateException: " + e.getMessage());
        }
    }

    // 坑 2：映射函数返回 null → 不建立映射，get 回来还是 null，containsKey 为 false
    static void pitfall2_nullResult() {
        ConcurrentHashMap<String, String> map = new ConcurrentHashMap<>();
        String v = map.computeIfAbsent("k", k -> null);
        System.out.println("坑 2：返回值 " + v + "，containsKey=" + map.containsKey("k") + "，size=" + map.size());
    }

    // 坑 3：映射函数耗时长 → 同桶的其他写被阻塞，不同桶不受影响
    static void pitfall3_longMappingFunction() throws InterruptedException {
        ConcurrentHashMap<Integer, String> map = new ConcurrentHashMap<>();    // 表长 16
        CountDownLatch insideFunction = new CountDownLatch(1);
        Thread slow = new Thread(() -> map.computeIfAbsent(1, k -> {
            insideFunction.countDown();
            sleep(1500);                                   // 模拟函数里的慢操作（远程调用）
            return "slow";
        }));
        slow.start();
        insideFunction.await();                           // 确认慢函数已在桶锁内执行
        long t0 = System.nanoTime();
        map.put(17, "x");                                  // 17 & 15 == 1：与 key 1 同桶
        long sameBin = System.nanoTime() - t0;
        t0 = System.nanoTime();
        map.put(2, "y");                                   // 不同桶
        long otherBin = System.nanoTime() - t0;
        slow.join(5_000);
        System.out.printf("坑 3：同桶 put 耗时 %,d ms，异桶 put 耗时 %,d µs%n",
                TimeUnit.NANOSECONDS.toMillis(sameBin), TimeUnit.NANOSECONDS.toMicros(otherBin));
    }

    static void sleep(long ms) {
        try { Thread.sleep(ms); } catch (InterruptedException e) { Thread.currentThread().interrupt(); }
    }
}
```

JDK 21.0.6 实测：

```text
坑 1：IllegalStateException: Recursive update
坑 2：返回值 null，containsKey=false，size=0
坑 3：同桶 put 耗时 1,508 ms，异桶 put 耗时 7 µs
```

坑 1 的版本差异单独用同一程序验证（看门狗 3 秒后退出并报告，避免 JDK 8 下进程挂死）：

```java
import java.util.concurrent.ConcurrentHashMap;

public class RecursiveUpdate {
    public static void main(String[] args) {
        Thread watchdog = new Thread(() -> {
            try { Thread.sleep(3000); } catch (InterruptedException e) { return; }
            System.out.println("3 秒仍未返回：JDK " + System.getProperty("java.version")
                    + " 下 computeIfAbsent 递归更新 → 死循环（livelock）");
            System.exit(0);
        });
        watchdog.setDaemon(true);
        watchdog.start();
        ConcurrentHashMap<Integer, Integer> map = new ConcurrentHashMap<>();
        try {
            map.computeIfAbsent(16, k -> { map.computeIfAbsent(32, k2 -> 32); return 16; });
            System.out.println("JDK " + System.getProperty("java.version") + "：正常返回 size=" + map.size());
        } catch (IllegalStateException e) {
            System.out.println("JDK " + System.getProperty("java.version") + "：IllegalStateException: " + e.getMessage());
        }
    }
}
```

```text
JDK 1.8.0_202 下：3 秒仍未返回：JDK 1.8.0_202 下 computeIfAbsent 递归更新 → 死循环（livelock）
                 （time 实测 3.01s user / 3.28s total，约 94% CPU）
JDK 11.0.24 下：IllegalStateException: Recursive update
JDK 21.0.6 下：IllegalStateException: Recursive update
```

**版本注**：JDK 8 的 `computeIfAbsent` 即使 key 已存在也要先拿桶锁；JDK 9+ 加了「首节点命中直接返回」的无锁快速路径（JDK 21 源码注释 `// check first node without acquiring lock`），缓存命中率高时 JDK 9+ 明显更便宜（对应 [JDK-8161372](https://bugs.openjdk.org/browse/JDK-8161372)，affects 8/9，fixed 9）。

**实践**：① 映射函数是**纯函数**——不碰本 map、不做 IO、不做远程调用；② 需要「算得慢」的值：先在锁外算好，再 `putIfAbsent`（或异步加载）；③ 多值 map / 计数器的标准写法 `map.computeIfAbsent(k, x -> new ArrayList<>()).add(v)`、`freqs.computeIfAbsent(k, x -> new LongAdder()).increment()`——`add / increment` 发生在方法**返回后**，不在桶锁内。

### 4.8 虚拟线程下的桶锁：JDK 21 pinning 与 JDK 24 JEP 491

**结论**：JDK 21 虚拟线程在 **synchronized 块内阻塞会 pin 住载体线程**（JEP 444 已知限制），而 CHM 的 `computeIfAbsent / compute / merge` 的映射函数正是在 `synchronized` 内执行——**虚拟线程下「映射函数里不要阻塞」从建议升级为硬约束**；`put / get` 的桶锁临界区极短（不阻塞），正常无感。JDK 24 JEP 491 修复后 synchronized 不再 pin，这条约束消失。

```java
import java.util.concurrent.ConcurrentHashMap;

/** JDK 21：虚拟线程在 CHM 的 computeIfAbsent 映射函数里阻塞 → 持 monitor 时无法 unmount → pin 住载体线程。
 *  运行：java -Djdk.tracePinnedThreads=full VThreadPinDemo.java （JDK 24+ 该属性已移除，且不再 pin） */
public class VThreadPinDemo {
    public static void main(String[] args) throws Exception {
        ConcurrentHashMap<Integer, String> map = new ConcurrentHashMap<>();
        long t0 = System.nanoTime();
        Thread.startVirtualThread(() -> map.computeIfAbsent(1, k -> {
            try { Thread.sleep(1000); } catch (InterruptedException e) { }   // 模拟映射函数里的阻塞 IO
            return "v";
        })).join();
        System.out.printf("耗时 %d ms，结果 %s%n", (System.nanoTime() - t0) / 1_000_000, map.get(1));
    }
}
```

JDK 21.0.6 实测（`java -Djdk.tracePinnedThreads=full VThreadPinDemo.java`，节选）：

```text
VirtualThread[#25]/runnable@ForkJoinPool-1-worker-1 reason:MONITOR
    java.base/java.lang.Thread.sleep(Thread.java:507)
    VThreadPinDemo.lambda$main$0(VThreadPinDemo.java:10)
    java.base/java.util.concurrent.ConcurrentHashMap.computeIfAbsent(ConcurrentHashMap.java:1708) <== monitors:1
耗时 1010 ms，结果 v
```

`<== monitors:1` 指出阻塞点持有一个 monitor，`reason:MONITOR` 即 pinning 原因。机制（monitor 归属记在 carrier 而非虚拟线程）、JEP 491 的修复方式与仍会 pin 的场景（native 帧、类初始化）见 [虚拟线程与结构化并发](../concurrency/virtual-threads.md) §3。同专题 §9.6 还有一点与本篇相关：`BlockingQueue` 家族基于 `ReentrantLock` / `Condition`（park 可 unmount），虚拟线程下比 `synchronized` 系更友好。

---

## 5. CopyOnWriteArrayList 设计层

### 5.1 机制：volatile array + 写锁，读无锁

**结论**：COW 把「读写互斥」换成「**读写分离**」——写线程持锁复制整个数组、修改、用 `volatile` 写一次性替换引用；读线程（`get`、`size`、迭代、`stream`）不加锁，读到的永远是某个**完整**的数组，不存在中间态。

```java
// CopyOnWriteArrayList（JDK 21，节选）
private transient volatile Object[] array;               // volatile 引用：替换即发布
final transient Object lock = new Object();              // JDK 11+：内置 monitor
// JDK 8：final transient ReentrantLock lock = new ReentrantLock();

public boolean add(E e) {
    synchronized (lock) {
        Object[] es = getArray();
        int len = es.length;
        es = Arrays.copyOf(es, len + 1);                 // 复制整个数组
        es[len] = e;
        setArray(es);                                    // volatile 写替换引用
        return true;
    }
}
```

**版本归属（已对照三版源码）**：JDK 8（1.8.0_202）写锁是 `ReentrantLock`；JDK 11（corretto-11.0.24）与 JDK 21（21.0.6）均为 `final transient Object lock` + `synchronized (lock)`，字段注释原文：「The lock protecting all mutators. (We have a mild preference for builtin monitors over ReentrantLock when either will do.)」——与 CHM 选 synchronized 同一取向（4.3）。写锁语义不变（互斥写写），读依旧无锁；引入该变更的具体 bug 编号未核实，本文不引用。

```mermaid
sequenceDiagram
    participant W1 as 写线程 1
    participant W2 as 写线程 2
    participant R as 读线程（迭代器）
    participant A as array（volatile）
    R->>A: getArray() → 快照 S0
    W1->>W1: synchronized(lock) 复制 S0→S1，追加元素
    W1->>A: setArray(S1)
    W2->>W2: 等 lock；拿到后基于 S1 复制→S2
    W2->>A: setArray(S2)
    R->>R: 继续遍历 S0：看不到 S1 / S2，不抛 CME
```

### 5.2 set 不复制同引用、批量方法的实现与 CME 边界

| 方法 | JDK 21 实现（均在 `synchronized (lock)` 内） | 要点 |
| --- | --- | --- |
| `set(i, e)` | `if (oldValue != element) { es = es.clone(); es[index] = element; } setArray(es);` | **引用相同（`!=`，不是 `equals`）就不复制**，但仍 `setArray` 一次——注释「Ensure volatile write semantics even when oldvalue == element」；JDK 8 / 11 同逻辑 |
| `removeIf(filter)` | `bulkRemove`：先用「初始存活段」跳过前缀，再用 `long[]` 位图（`deathRow`）标记待删下标，一次 `Arrays.copyOf` 完成 | **过滤器重入修改本列表 → `ConcurrentModificationException`**（`if (es != getArray()) throw new ConcurrentModificationException();`）；JDK 8 版本是「临时数组收集存活元素 + `Arrays.copyOf`」，**没有**该检测 |
| `replaceAll(op)` | `replaceAllRange`：`clone()` 整个数组后在副本上逐个 `operator.apply`，再 `setArray` | 函数只作用一次、在副本上；抛异常则不替换 |
| `sort(c)` | `sortRange`：`clone()` 后 `Arrays.sort`，再 `setArray` | 同上 |
| `iterator()` / `listIterator()` | `COWIterator` 持 `private final Object[] snapshot`（创建时的数组） | `remove / set / add` 一律 `UnsupportedOperationException`（Javadoc：「Not supported. Always throws UnsupportedOperationException.」） |

```java
import java.util.*;
import java.util.concurrent.CopyOnWriteArrayList;

/** CopyOnWriteArrayList：快照迭代不抛 CME、迭代器不支持 remove、removeIf 的过滤器重入修改会抛 CME */
public class CowDemo {
    public static void main(String[] args) {
        List<String> listeners = new CopyOnWriteArrayList<>(List.of("a", "b"));
        List<String> seen = new ArrayList<>();
        for (String s : listeners) {                 // 迭代器持有创建时的数组快照
            seen.add(s);
            listeners.add("c");                      // 触发复制并替换 array，快照不受影响
        }
        System.out.println("快照迭代看到 " + seen + "，实际列表 " + listeners + "，不抛 CME");

        CopyOnWriteArrayList<String> list = new CopyOnWriteArrayList<>(List.of("a"));
        Iterator<String> it = list.iterator();
        it.next();
        try {
            it.remove();
        } catch (UnsupportedOperationException e) {
            System.out.println("迭代器 remove → " + e.getClass().getSimpleName());
        }

        try {
            list.removeIf(s -> { list.add("b"); return false; });   // 过滤器里修改了本列表
            System.out.println("removeIf 重入修改：没有抛异常（意外）");
        } catch (RuntimeException e) {
            System.out.println("removeIf 重入修改 → " + e.getClass().getSimpleName());
        }
    }
}
```

JDK 21.0.6 实测：

```text
快照迭代看到 [a, b]，实际列表 [a, b, c, c]，不抛 CME
迭代器 remove → UnsupportedOperationException
removeIf 重入修改 → ConcurrentModificationException
```

**迭代器为什么抛 UOE 而不是 CME**：CME 的语义是「迭代期间集合被结构性修改」——COW 的迭代器遍历的是私有快照，**外部修改对快照不构成修改**，没有 `modCount` 可比对（它根本不读 `array` 字段），所以没有 CME 可报；而迭代器自身也删不到「当前」数组，所以设计为「不支持」：抛 `UnsupportedOperationException`。例外只有两处：`removeIf` 的过滤器重入修改本列表（JDK 9+），以及 `subList` 返回的 `COWSubList` 会做 `checkForComodification`（底层数组被换掉抛 CME），与主迭代器语义不同。

### 5.3 代价模型

| 代价 | 量级 | 说明 |
| --- | --- | --- |
| 每次写 O(n) | `add` 复制 n 个引用；连续追加 n 个元素累计复制 n(n-1)/2 个引用 | 20,000 次 `add` ≈ 2×10⁸ 次引用复制；本机 JDK 21.0.6 实测 `ArrayList` 1,222 µs vs COW 86 ms（约 70 倍，仅作数量级参考，机器与 JIT 状态不同数字会变） |
| 瞬时双倍内存 | 新旧数组并存，直到旧数组无引用被 GC | 数组越大，越容易进入老年代 / G1 大对象（humongous）区域，触发混合回收 |
| 读到的可能是旧快照 | 迭代器在创建时定格；`get` 读到的是调用瞬间的数组 | **不保证 read-your-writes**：线程 A `add` 返回后，线程 B 的长迭代看不到 |
| 写锁仍要竞争 | 所有写串行 | 写频繁时写线程互相排队，还叠加复制成本 |
| 内存分配压力 | 每次写分配一个新数组 | 高频写 = 高频年轻代 GC |

写代价实测代码（接在 5.2 的 `CowDemo` 末尾追加即可）：

```java
static void writeCost() {
    int n = 20_000;
    List<Integer> al = new ArrayList<>();
    long t0 = System.nanoTime();
    for (int i = 0; i < n; i++) al.add(i);
    long tArrayList = System.nanoTime() - t0;

    List<Integer> cow = new CopyOnWriteArrayList<>();
    t0 = System.nanoTime();
    for (int i = 0; i < n; i++) cow.add(i);       // 每次 add 复制整个数组
    long tCow = System.nanoTime() - t0;
    System.out.printf("追加 %,d 个元素：ArrayList %,d µs，CopyOnWriteArrayList %,d ms（约 %,d 倍）%n",
            n, tArrayList / 1_000, tCow / 1_000_000, tCow / Math.max(tArrayList, 1));
}
```

```text
追加 20,000 个元素：ArrayList 1,222 µs，CopyOnWriteArrayList 86 ms（约 70 倍）
```

### 5.4 适用 / 不适用

| 适用 ✅ | 不适用 ❌ |
| --- | --- |
| 监听器 / 回调列表：注册在启动期、运行期几乎不变，事件分发时遍历 | 高频写：日志缓冲、消息队列（用 `BlockingQueue`） |
| 配置、白名单、路由表：分钟级刷新、微秒级读取 | 大集合：十万级以上元素每次写复制数 MB |
| 读多写极少且集合小（几十到几千个元素） | 需要 read-your-writes / 线性一致性：注册后立即触发 |
| 希望迭代绝不抛 CME、宁可读旧 | 需要 `ListIterator` 做增删改 |

**应用层 copy-on-write** 是同一思想的泛化：`volatile Map<K,V> current`，更新时「复制 → 修改 → 替换引用」，读取完全无锁——适合「整表替换」语义的配置缓存；COW 容器是它的列表版标准封装。

### 5.5 CopyOnWriteArraySet：一句话

`CopyOnWriteArraySet` 在 JDK 8 / 11 / 21 / 23 **都是**包装 `CopyOnWriteArrayList`（`add` → `addIfAbsent`，先无锁快照判重再持锁复制，O(n) 写），「JDK 11 改为 ConcurrentHashMap 底层」是误传——版本核对与四种并发 Set 的选型见 [Set 家族与去重](set-family-and-dedup.md) §7.4。

---

## 6. 其他并发容器：一句话地图

| 容器 | 一句话 | 详见 |
| --- | --- | --- |
| `ConcurrentHashMap.newKeySet()` | 基于 CHM 的并发 Set，`add / contains` O(1)，弱一致迭代；并发 Set 的默认选择 | [Set 家族与去重](set-family-and-dedup.md) §7.1 |
| `ConcurrentLinkedQueue` / `Deque` | Michael-Scott 无锁队列，全程 CAS 不阻塞，`size()` O(n) 弱一致，判空用 `isEmpty()` | [并发容器与阻塞队列](../concurrency/concurrent-collections.md) §7 |
| `ConcurrentSkipListMap` / `Set` | 跳表 + CAS，并发**有序** Map / Set，导航与范围视图 O(log n) | 同上 §8 |
| `BlockingQueue` 家族（`ArrayBlockingQueue` / `LinkedBlockingQueue` / `SynchronousQueue` / `PriorityBlockingQueue` / `DelayQueue` / `LinkedBlockingDeque`） | 锁 + 条件变量实现「满则等、空则等」的生产者-消费者语义，`put / take` 阻塞；**工程上应显式有界**（`LinkedBlockingQueue`/`PriorityBlockingQueue` 默认无界，是 OOM 隐患） | 同上 §5~6 |
| `LinkedTransferQueue` | 无界无锁链表，`transfer(e)` 阻塞到元素被消费者取走（确认送达） | 同上 §5.8 |
| `ConcurrentHashMap<K, LongAdder>` | 按 key 计数的标准结构：map 负责定位计数器，累加交给 `LongAdder` 的分散 CAS | 同上 §9.4；[CAS 与原子类](../concurrency/cas-and-atomic-classes.md) |

---

## 7. 不可变集合与线程安全

### 7.1 不可变集合：可安全发布、无需同步

**结论**：`List.of` / `Map.of` / `Set.of` / `List.copyOf` 等（JDK 9+）创建的集合**没有任何 mutator**（`add / set / remove` 抛 `UnsupportedOperationException`），内部状态在构造后不变，多个线程共享**不需要任何同步**——「不可变」是线程安全的最便宜形式。实现细节（`ImmutableCollections` 的内部数组、`copyOf` 的「已是不可变则原样返回」、禁 null）见 [不可变集合与工具类坑](immutable-collections-and-pitfalls.md)；安全发布的 JMM 依据（`final` 字段语义）见 [Java 内存模型与 volatile](../concurrency/jmm-and-volatile.md)。

```java
List<String> routes = List.of("/a", "/b");     // 构造后不变：多线程直接读
```

### 7.2 unmodifiable 视图不是线程安全

**结论**：`Collections.unmodifiableMap(m)` 是**只读视图**——Javadoc 原文：「Query operations on the returned map "read through" to the specified map, and attempts to modify the returned map, whether direct or via its collection views, result in an UnsupportedOperationException.」它**不加锁**（JDK 21 `UnmodifiableMap` 源码中 `synchronized` 出现 0 次），底层被修改它跟着变；底层在多线程下被修改时，迭代视图照样 CME。

```java
import java.util.*;
import java.util.concurrent.CountDownLatch;

/** unmodifiableMap 只是只读视图：跟随底层变化、底层被并发修改时迭代视图会抛 CME；List.of 才是真不可变 */
public class UnmodifiableViewDemo {
    public static void main(String[] args) throws InterruptedException {
        Map<String, Integer> backing = new HashMap<>();
        Map<String, Integer> view = Collections.unmodifiableMap(backing);
        backing.put("a", 1);
        System.out.println("底层 put 后视图看到 " + view);              // 视图"读穿"到底层

        // 写线程持续修改底层 HashMap，读线程迭代视图：视图本身不加任何锁
        CountDownLatch stop = new CountDownLatch(1);
        Thread writer = new Thread(() -> {
            int i = 0;
            while (stop.getCount() > 0) {
                backing.put("k" + (i % 2000), i);
                backing.remove("k" + (i % 2000 + 1000) % 2000);
                i++;
            }
        });
        writer.start();
        int cme = 0;
        for (int round = 0; round < 5_000; round++) {
            try {
                for (Map.Entry<String, Integer> e : view.entrySet()) { if (e.getValue() < 0) return; }
            } catch (ConcurrentModificationException e) { cme++; }
        }
        stop.countDown();
        writer.join();
        System.out.println("并发修改底层时迭代 unmodifiable 视图，CME 次数 = " + cme);

        List<String> immutable = List.of("a", "b");                 // 真不可变：无 mutator、可安全发布
        try {
            immutable.add("c");
        } catch (UnsupportedOperationException e) {
            System.out.println("List.of 调 add → " + e.getClass().getSimpleName());
        }
    }
}
```

JDK 21.0.6 实测：

```text
底层 put 后视图看到 {a=1}
并发修改底层时迭代 unmodifiable 视图，CME 次数 = 4999
List.of 调 add → UnsupportedOperationException
```

5000 轮迭代抛了 4999 次 CME——「unmodifiable」挡住的是「通过视图写」，不是「底层并发写」。

### 7.3 不可变 ≠ 只读视图：三句话分清

| | `List.of(...)` / `List.copyOf(mutable)` | `Collections.unmodifiableList(mutable)` |
| --- | --- | --- |
| 状态 | 构造后**永不**变（`copyOf` 会拷贝一份） | 实时**视图**，底层变它就变 |
| 线程安全 | 是（无需同步） | 否（底层被并发修改时迭代会 CME） |
| 典型误用 | 把 `copyOf` 当「去重 / 排序」 | 把 `unmodifiable` 当「线程安全」或「不可变」 |

`subList`、`Arrays.asList`、`Stream.toList()` 等更多「视图 vs 拷贝」的坑见 [不可变集合与工具类坑](immutable-collections-and-pitfalls.md)。

---

## 8. 线程安全策略分类表与选型决策树（资深层）

### 8.1 五种策略的分类表

| 策略 | 代表 | 谁被串行化 | 迭代 | 复合操作 | 代价 | 适用 |
| --- | --- | --- | --- | --- | --- | --- |
| 不可变 | `List.of`、`Map.of`、`List.copyOf` | 无（状态不变） | 安全 | 天然（无修改） | 修改 = 新建 | 配置常量、枚举集合、固定查找表 |
| 只读视图 | `Collections.unmodifiable*` | 无（不保证安全） | 不安全（底层变则 CME） | — | 零 | 配合外部同步，或底层不再变时使用 |
| 同步包装 | `Collections.synchronized*`、`Vector`、`Hashtable` | **全部读写**（一把锁） | 需外部 `synchronized(wrapper)` | 单方法原子；拼装不原子 | 读也排队、迭代长持锁、线程 BLOCKED | 低竞争、小集合、过渡 |
| 并发容器 | `ConcurrentHashMap`、`CopyOnWriteArrayList`、`ConcurrentLinkedQueue`、`ConcurrentSkipListMap`、`BlockingQueue` | 仅同桶 / 仅写写 / 仅同位置 | 弱一致或快照，不抛 CME | 原子复合方法（4.6） | 弱一致读、内存换并发 | 高并发读写、读多写极少、队列 |
| 应用层 copy-on-write | `volatile` 引用 + 整表替换 | 仅写写 | 快照 | 需 CAS / 锁保证替换原子 | 每次更新复制整表 | 小配置表的原子刷新 |

### 8.2 选型决策树

```mermaid
flowchart TD
    Q0{"集合在多线程间共享且有写?"} -- 否 --> A0["普通 ArrayList / HashMap<br/>（线程封闭或安全发布后只读）"]
    Q0 -- 是 --> Q1{"构造后还会变?"} -- 否 --> A1["List.of / Map.of / copyOf<br/>不可变：零同步成本"]
    Q1 -- 是 --> Q2{"写频率?"} -- "极低（监听器 / 配置 / 白名单）" --> A2["CopyOnWriteArrayList<br/>或 volatile + 整表替换"]
    Q2 -- "常规 / 高频" --> Q3{"需要哪种语义?"}
    Q3 -- "KV 键值" --> Q4{"需要有序 / 范围查询?"}
    Q4 -- 否 --> A3["ConcurrentHashMap<br/>（Set 用 newKeySet）"]
    Q4 -- 是 --> A4["ConcurrentSkipListMap / Set"]
    Q3 -- "队列 / 生产者-消费者" --> Q5{"需要阻塞 / 背压?"}
    Q5 -- 是 --> A5["ArrayBlockingQueue（有界）<br/>/ LinkedBlockingQueue"]
    Q5 -- 否 --> A6["ConcurrentLinkedQueue / Deque"]
    Q3 -- "列表且需随机写" --> A7["低竞争：synchronizedList + 外部锁迭代<br/>或重新设计为 Map / Queue"]
    Q3 -- "计数" --> A8["LongAdder（单计数器）<br/>CHM&lt;K, LongAdder&gt;（按键计数）"]
```

**决策树的三个「反直觉」**：① 「共享」不等于「需要并发容器」——线程封闭 + 安全发布（构造后不再改）是最快的；② 并发 **List** 没有通用好答案：`CopyOnWriteArrayList` 只适合写极少，`synchronizedList` 读写全串行——需要「高频随机写的并发 List」时，先问自己是不是该用 `Map` 或 `Queue`；③ 计数别用 `CHM.merge`，用 `LongAdder`（并发专题 §9.4）。

### 8.3 场景选型表

| 场景 | 首选 | 理由 / 备注 |
| --- | --- | --- |
| 单线程、局部变量 | `ArrayList` / `HashMap` | 不要为假想的并发付费 |
| 启动期构建、运行期只读 | `List.copyOf` / `Map.copyOf`（不可变） | 发布后无需同步；避免 `unmodifiable(可变)` 的半吊子 |
| 监听器列表、白名单、路由表（分钟级刷新） | `CopyOnWriteArrayList` / `volatile Map` 整表替换 | 读无锁、迭代不抛 CME；写极少、集合小 |
| 高并发本地缓存、注册表、Session 表 | `ConcurrentHashMap`（预估容量；`computeIfAbsent` 的函数短小） | 桶级锁 + 无锁读；容量预估避免扩容毛刺 |
| 按 key 计数 / 限流统计 | `ConcurrentHashMap<K, LongAdder>` | 累加分散 CAS；别用 `merge` 做高频计数 |
| 并发有序、范围查询、排行榜 | `ConcurrentSkipListMap` / `Set` | O(log n) 并发有序；内存比 TreeMap 高 |
| 生产者-消费者、任务缓冲 | `ArrayBlockingQueue`（有界）/ `LinkedBlockingQueue`（显式容量） | 内置阻塞 / 唤醒；无界默认是 OOM 隐患 |
| 极小 Map（几十项、访问稀疏）、依赖 `Collections` API 的老代码过渡 | `ConcurrentHashMap` 仍是首选；`synchronizedMap` 仅作过渡 | 全表锁在读多场景必输 |
| 本地缓存（过期、容量、命中率统计） | Caffeine 等缓存库（基于 CHM + 淘汰策略） | JDK 集合不提供过期与淘汰；别手写 |

### 8.4 「单操作原子 ≠ 复合操作原子」清单与原子替代

| 反例（拼装） | 竞态 | 正解 |
| --- | --- | --- |
| `if (!map.containsKey(k)) map.put(k, v)` | 两线程都看到不存在，各 put 一次（后者覆盖） | `putIfAbsent(k, v)` |
| `Integer old = map.get(k); map.put(k, old + 1)` | 读改写丢失更新 | `merge(k, 1, Integer::sum)`；高频用 `LongAdder` |
| `List<V> l = map.get(k); if (l == null) { l = new ArrayList<>(); map.put(k, l); } l.add(v)` | 两线程各建一个 list，一方元素丢失 | `computeIfAbsent(k, x -> new ArrayList<>()).add(v)`（返回后 add，不在锁内） |
| `if (map.size() == 0) ...` | size 弱一致，判断期间可能已变 | 不要基于 `size` 做决策；「为空则放入」用 `putIfAbsent` / `computeIfAbsent` |
| `for (x : list) if (pred(x)) list.remove(x)` | CME（fail-fast 容器） | `removeIf(pred)`；并发容器用迭代器 `remove`（CHM / CLQ 支持）或 COW 的 `removeIf`（过滤器别改列表） |
| `if (!list.isEmpty()) list.remove(list.size() - 1)` / `list.getLast(); list.removeLast()`（JDK 21） | 看到非空后被对方删空 → `IndexOutOfBoundsException` / `NoSuchElementException` | `synchronized (list) { ... }` 两步同一临界区；或改用 `BlockingQueue.poll()`（单操作原子出队） |
| `map.get(k)` 后基于值做长时间计算再 `put` | 中间值被别人改了 | `compute` / `computeIfPresent`（函数短小）或版本号 + `replace(k, old, new)` CAS 重试 |

---

## 9. 排查与工程实践

### 9.1 症状 → 根因表

| 症状 | 可能根因 | 定位手段 |
| --- | --- | --- |
| 偶现 `ConcurrentModificationException`，栈在迭代器 `next` | 一个线程遍历、另一个线程 `add / remove`（裸集合、`synchronizedList` 未加锁迭代、`unmodifiable` 视图） | 看异常栈顶的集合类型：`ArrayList$Itr` / `HashMap$Node` → 裸集合或不加锁的视图；检查调用处是否 `synchronized (list)` |
| 偶现 `ArrayIndexOutOfBoundsException`，栈在 `ArrayList.add` / `get` | 并发 `add`（1.3）；或 `get(size() - 1)` 的复合操作 | 用 1.3 示例的压测方式复现；修复换并发容器或外部锁 |
| `size()` 比预期小、元素「消失」 | 并发写丢失更新（ArrayList / HashMap） | 对账发现 → 加计数压测复现（1.3 / 并发专题 §1.4） |
| CPU 100%，线程栈停在 `HashMap.transfer` / `getEntry`（JDK 7） | 并发扩容成环死循环 | `jstack` 看到多个线程 RUNNABLE 在 `HashMap.getEntry`；升级 JDK 8+ 仍不安全，换 CHM |
| 线程大量 `BLOCKED (on object monitor)`，`- locked <0x…> (a java.util.Hashtable)` / `(a java.util.Collections$SynchronizedMap)` | 全表锁竞争，常伴随「迭代持锁 + 慢消费」 | `jstack` 多次采样看谁持锁（`locked` 行）；JFR 的 `JavaMonitorEnter` 事件看竞争时长；换 CHM / COW |
| 吞吐随线程数下降、延迟毛刺 | 读也被串行化（Hashtable / synchronizedMap） | 压测对比 CHM；JFR 看 GC 是否因 COW 复制或扩容频繁 |
| CPU 100%，单个线程 RUNNABLE 在 `ConcurrentHashMap.computeIfAbsent`（JDK 8） | 映射函数递归更新同 map → livelock | 升级 JDK 9+ 变为抛 `IllegalStateException`；修正映射函数 |
| 虚拟线程应用 carrier 被占满、吞吐崩塌（JDK 21） | `computeIfAbsent` 等的函数里阻塞 → pinning | `-Djdk.tracePinnedThreads=full` / JFR `jdk.VirtualThreadPinned`；JDK 24+ 不再 pin |
| GC 频繁、老年代占用大、大对象分配 | COW 大集合高频写 | JFR 看分配栈在 `Arrays.copyOf` ← `CopyOnWriteArrayList.add`；换 CHM / 队列 |

### 9.2 工具一句话

`jstack`（看 BLOCKED 与 `locked` 行、RUNNABLE 在哪，等价 `jcmd <pid> Thread.print`）→ JFR（`JavaMonitorEnter`、`jdk.VirtualThreadPinned`、分配采样）→ Arthas（`thread -b` 找阻塞源、`dashboard` 看热点方法）；完整流程见 [死锁与并发问题排查](../concurrency/deadlock-and-troubleshooting.md)。集合侧的共同技巧：**栈顶出现 `ArrayList$Itr.next` / `HashMap$Node.next` 而你认为自己用的是「线程安全集合」时，先确认那是不是 `unmodifiable` 视图或 `synchronized*` 包装器的不加锁迭代器。**

### 9.3 代码评审清单

| # | 检查项 | 不通过的现象 |
| --- | --- | --- |
| 1 | 这个集合**怎么被共享**的？`static` / 单例字段 / `volatile` / 构造器发布？ | `static Map = new HashMap<>()` 被多线程写 |
| 2 | 构造后**会不会变**？不会变 → `List.copyOf` / `Map.copyOf`；会变 → 并发容器 | 用 `unmodifiable(可变集合)` 冒充不可变 |
| 3 | **迭代**是否在 `synchronized (wrapper)` 内（仅对 `synchronized*` / `Vector` / `Hashtable`）？锁对象是不是包装器本身？ | `for (x : synchronizedList)` 裸遍历；`synchronized (keySet)` |
| 4 | 有没有**拼装的复合操作**（`containsKey + put`、`get + put`、`size` 判断、`isEmpty + remove`）？ | 两次调用之间没有锁，也没用 `putIfAbsent` / `merge` / `computeIfAbsent` |
| 5 | `computeIfAbsent` 的映射函数是否**纯函数、短小、不碰本 map、不做 IO**？ | 函数里调数据库；函数里 `map.put` |
| 6 | `CopyOnWriteArrayList` 的**写频率**与**集合大小**？ | 循环里 `add`；万级元素的 COW |
| 7 | 并发容器是否**预估容量**？队列是否**显式有界**？ | `new ConcurrentHashMap<>()` 频繁扩容；`new LinkedBlockingQueue<>()` 默认 `Integer.MAX_VALUE` |
| 8 | 虚拟线程下（JDK 21~23）是否在 `synchronized` 内（含 CHM 的 compute 系列）**阻塞**？ | `computeIfAbsent(k, x -> httpClient.call(x))` |
| 9 | 需要精确 `size` / 线性一致读的地方是否用错了并发容器？ | 用 `chm.size() == 0` 做业务判断 |

---

## 10. 高频追问集

**Q1：ArrayList / HashMap 线程安全吗？怎么让它们安全？**
期望答案：都不安全（Javadoc 原文 "not synchronized"）——ArrayList 并发 `add` 丢元素、偶现 AIOOBE；HashMap 并发 put 覆盖、`++size` 丢失，JDK 7 还可能扩容成环死循环。变安全的三条路：① 不共享（线程封闭）或构造后只读（`List.copyOf`）；② `Collections.synchronizedList / synchronizedMap`（单锁、迭代要手动加锁、复合操作要自己同步，只适合低竞争）；③ 换并发容器（CHM / COW）。首选 ①③。

**Q2：Hashtable、synchronizedMap、ConcurrentHashMap 的区别？**
期望答案：前两者都是全表一把锁：读也排队、迭代要外部锁且 fail-fast、复合操作拼装不原子；区别只是 Hashtable 是独立类、锁 `this`，synchronizedMap 是装饰器、锁 `mutex`、可包装任意 Map。CHM 是为并发重新设计：空桶 CAS、非空桶锁桶头、`get` 无锁、弱一致迭代不抛 CME、`computeIfAbsent / merge` 桶锁内原子、多线程协助扩容；代价是 `size` 弱一致、禁 null。

**Q3：ConcurrentHashMap JDK 7 和 8 的区别？**
期望答案：7 = `Segment[]` 分段（`Segment extends ReentrantLock`，默认 16 段、并发度固定、两次定位、段内扩容、size 乐观重试后锁全段）；8 = `Node[]` + 链表 / 红黑树（空桶 CAS、桶头 `synchronized`、一级定位、多线程协助扩容、`baseCount + CounterCell` 计数、树化 8 / 64）。`concurrencyLevel` 在 8 只影响初始容量。

**Q4：JDK 8 为什么放弃分段锁？为什么用 synchronized 不用 ReentrantLock？**
期望答案：锁粒度细到桶头（同段不同桶不再互斥）、空桶纯 CAS、少一层对象与一次定位、扩容与计数都可并行。选 synchronized：竞争极低时 JVM 内置锁更便宜且零额外对象（不用每桶常备 ReentrantLock），JVM 可持续优化（锁消除 / 粗化），且不需要 ReentrantLock 的中断 / 公平 / Condition；注意别答「因为偏向锁」——偏向锁 JDK 15 起已默认禁用。

**Q5：ConcurrentHashMap 的 key / value 为什么不能为 null？**
期望答案：并发下 `get` 返回 null 有二义性（不存在 vs 值为 null），单线程可用 `containsKey` 复查，并发下两调用之间 map 可能已变、无法原子消歧，所以直接禁止（Doug Lea）；源码 `putVal` 首行判 null 抛 NPE；需要表示「无值」用哨兵对象。

**Q6：ConcurrentHashMap 的 size() 准确吗？**
期望答案：弱一致估计——`baseCount + CounterCell[]` 无锁求和，统计期间不暂停写入；`mappingCount()` 返回 long 且是推荐 API；`isEmpty()` 同样弱一致。精确计数外挂 `LongAdder` / `AtomicLong`，别基于 `size()` 做业务判断。

**Q7：computeIfAbsent 有什么坑？**
期望答案：① 映射函数里再操作同一个 map：同桶递归 → JDK 9+ 抛 `IllegalStateException("Recursive update")`，JDK 8 死循环（livelock）；② 函数在桶锁内执行，耗时长会阻塞同桶写线程（异桶不受影响）；③ 函数返回 null 不建立映射。实践：函数短小、纯函数、不做 IO；慢计算先算好再 `putIfAbsent`。

**Q8：CopyOnWriteArrayList 的原理与适用场景？**
期望答案：`volatile Object[] array` + 写锁（JDK 8 `ReentrantLock`，JDK 11+ `synchronized(lock)`），写时复制整个数组再 `volatile` 替换引用；读无锁；迭代器持创建时快照，不抛 CME、看不到后续修改、`remove / set / add` 抛 UOE。适用读多写极少的小集合（监听器、配置、白名单）；不适用高频写、大集合、要 read-your-writes。代价：每次写 O(n) 复制、瞬时双倍内存、GC 压力。

**Q9：CopyOnWriteArrayList 的迭代器为什么抛 UnsupportedOperationException 而不是 CME？**
期望答案：迭代器遍历的是私有快照，外部修改对快照不构成「并发修改」，没有 `modCount` 可比对，所以没有 CME 可报；它也删不到「当前」数组，所以干脆不支持 `remove / set / add`。唯一的 CME 来自 `removeIf` 的过滤器重入修改本列表（JDK 9+）与 `subList` 视图。

**Q10：Collections.synchronizedList 迭代为什么要手动 synchronized？不加会怎样？**
期望答案：`iterator()` / `spliterator()` / `stream()` 不加锁（源码注释 "Must be manually synched by user!"），包装器无法在返回迭代器后继续持锁；不加锁则底层 fail-fast 迭代器在结构修改后抛 CME（Javadoc："Failure to follow this advice may result in non-deterministic behavior"）。正确写法 `synchronized (list) { for (Iterator i = list.iterator(); ...) }`，且锁对象必须是返回的包装器。

**Q11：不可变集合是线程安全的吗？unmodifiable 呢？**
期望答案：`List.of` / `Map.of` / `copyOf` 是不可变集合——无 mutator、状态不变，多线程共享无需同步，是线程安全的。`Collections.unmodifiable*` 是只读**视图**：不加锁、跟随底层变化，底层被并发修改时迭代会 CME，不是线程安全；它只是禁止通过视图写。

**Q12：虚拟线程下用 ConcurrentHashMap 有什么注意点？**
期望答案：JDK 21~23：CHM 的桶锁是 `synchronized`，`put / get` 临界区极短无感，但 `computeIfAbsent / compute / merge` 的映射函数在锁内执行，函数里阻塞（IO、`sleep`）会 pin 住载体线程，高并发下 carrier 耗尽；用 `-Djdk.tracePinnedThreads=full` 可看到 `reason:MONITOR`。JDK 24 JEP 491 后 synchronized 不再 pin，该约束消失，但「锁内不做 IO」仍是通用纪律。

**Q13：Hashtable 和 Vector 被弃用了吗？还能用吗？**
期望答案：都没有 `@Deprecated`（JDK 21 源码），但 Javadoc 明确推荐：不需要线程安全用 `ArrayList` / `HashMap`，需要高并发用 `ConcurrentHashMap`。它们的问题不是「慢」一个字，而是读写全部串行、迭代要外部锁、`Enumeration` 不是 fail-fast（并发修改下静默出错）。新代码没有理由用；老代码迁移优先把迭代改成 CHM / COW 的弱一致遍历。

**Q14：「线程安全的集合」是不是就不用担心并发问题了？**
期望答案：不是。「线程安全」只到单操作原子；复合操作（`containsKey + put`、`get + 改 + put`、`size` 判断、`isEmpty + remove`）、迭代（同步包装要外部锁）、弱一致读（CHM `size`、COW 快照）仍是坑。评审时问三个问题：怎么共享、是否迭代、有没有拼装操作。

---

## 11. 参考资料

官方文档（Oracle JDK 21 API）：

- [Collections](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/Collections.html)（`synchronizedList / synchronizedMap` 的手动同步 Javadoc、`unmodifiable*` 视图语义）
- [ConcurrentHashMap](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/ConcurrentHashMap.html)（`computeIfAbsent` 契约、`mappingCount` 估计语义）
- [CopyOnWriteArrayList](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/CopyOnWriteArrayList.html)（快照迭代器语义）
- [Hashtable](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/Hashtable.html) / [Vector](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/Vector.html)（推荐替代品、fail-fast 与 Enumeration 说明）
- [ArrayList](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/ArrayList.html)（"not synchronized" 与 fail-fast 说明）
- [JEP 491: Synchronize Virtual Threads without Pinning（JDK 24）](https://openjdk.org/jeps/491)、[JEP 374: Deprecate and Disable Biased Locking（JDK 15）](https://openjdk.org/jeps/374)
- [JDK-8062841](https://bugs.openjdk.org/browse/JDK-8062841)：computeIfAbsent 递归更新（JDK 8 死循环，JDK 9 起抛 IllegalStateException，Fix Version 9）；[JDK-8074374](https://bugs.openjdk.org/browse/JDK-8074374) 是同一问题的重复报告（Resolution: Duplicate，无 Fix Version，不作为修复依据）；[JDK-8161372](https://bugs.openjdk.org/browse/JDK-8161372)：computeIfAbsent 对已存在 key 的无锁快速路径（fixed 9）

本文源码锚点（均在本机 JDK 21.0.6 `src.zip` 核对；JDK 8 / 11 对照处已注明）：

- `Collections.SynchronizedCollection`（`mutex = this`、`add`、`iterator / spliterator / stream` 不加锁、`forEach / removeIf` 覆写）、`Collections.SynchronizedList`（`listIterator`、`subList`、`replaceAll / sort`）、`Collections.SynchronizedMap`（`keySet / entrySet / values` 共享 mutex、`putIfAbsent / computeIfAbsent / merge` 等覆写）、`Collections.UnmodifiableMap`（无 synchronized）
- `ArrayList#add(E)` 与私有 `add(E, Object[], int)`；`ArrayList` / `HashMap` 类 Javadoc "not synchronized"
- `Hashtable`：类 Javadoc 推荐替代、`public synchronized` 方法、`keys() / elements()` 非 fail-fast 说明、`Enumerator#next`
- `Vector#iterator`（synchronized 仅覆盖创建）、`Vector.Itr#checkForComodification`、`Vector#elements`
- `ConcurrentHashMap#computeIfAbsent`（`ReservationNode`、`synchronized (r)`、`Recursive update`、首节点无锁快速路径）、`#putVal` 首行 NPE、`#size`、`#mappingCount`、`#replaceAll`（逐条 `replaceNode`）、构造器 `concurrencyLevel` 处理；JDK 8 同方法对照（无快速路径、无递归检测）
- `CopyOnWriteArrayList`：`lock` 字段（JDK 8 `ReentrantLock` / JDK 11+ `Object`）、`#add`、`#set`、`#removeIf` / `#bulkRemove`、`#replaceAll` / `#replaceAllRange`、`#sort`、`COWIterator`
- `CopyOnWriteArraySet`（JDK 11 / 21 均为 `CopyOnWriteArrayList al`）

兄弟专题：[并发容器与阻塞队列](../concurrency/concurrent-collections.md)（CHM / COW 源码走读、BlockingQueue、CLQ、SkipList）、[AQS 与 Lock 家族](../concurrency/aqs-and-locks.md)、[synchronized 与锁升级](../concurrency/synchronized-and-lock-escalation.md)、[Java 内存模型与 volatile](../concurrency/jmm-and-volatile.md)、[虚拟线程与结构化并发](../concurrency/virtual-threads.md)、[死锁与并发问题排查](../concurrency/deadlock-and-troubleshooting.md)、[CAS 与原子类](../concurrency/cas-and-atomic-classes.md)、[线程基础与生命周期](../concurrency/thread-basics-and-lifecycle.md)、[JDK 标准库中的设计模式巡礼](../../../design-patterns/patterns-in-jdk.md)

同主题：[集合框架全景](collection-framework-overview.md)、[Map 家族](map-family-and-navigation.md)、[Set 家族与去重](set-family-and-dedup.md)、[不可变集合与工具类坑](immutable-collections-and-pitfalls.md)、[迭代器与 fail-fast](iterator-fail-fast-and-spliterator.md)、[List 深入](arraylist-and-linkedlist.md)

---

## 12. 附：一页速记

**为什么不安全**
1. 默认集合不加锁是选择：线程封闭占多数、fail-fast 暴露 bug、Vector / Hashtable 是 1.0 遗留。三类后果：丢失 / 覆盖、状态损坏（AIOOBE、成环）、异常（CME）。
2. `ArrayList#add` = 扩容判断 + `elementData[s] = e` + `size = s + 1`，三步不原子：8 线程 16 万次 add 实测只剩 5~6 万、偶现 AIOOBE。

**同步包装与老容器**
3. `synchronized*` = 装饰器 + `mutex`（默认 `this`）+ 方法级 `synchronized`；`iterator / spliterator / stream` **不加锁**，迭代必须 `synchronized (list)` 且锁的是包装器；复合操作拼装不原子（`containsKey + put`、`isEmpty + remove`）；`computeIfAbsent / merge` 等默认方法被覆写为原子。
4. `unmodifiable(synchronizedList(list))`：锁对象是 sync 包装器，`synchronized (view)` 无效；构造后不变直接 `copyOf`。
5. Vector / Hashtable：方法 `synchronized(this)`，与 synchronizedMap 并发语义等价；`iterator()` 的 synchronized 只管创建、`Enumeration` 不是 fail-fast；未 `@Deprecated` 但 Javadoc 推荐 HashMap / CHM。慢在读写全串行 + 迭代持全表锁。

**ConcurrentHashMap**
6. 7 = Segment 分段（extends ReentrantLock、16 段、并发度固定）；8 = Node[] + 空桶 CAS + 桶头 synchronized + 红黑树 + 协助扩容 + CounterCell。`concurrencyLevel` 在 8 只是容量提示。
7. 放弃分段锁：粒度到桶、少一层对象、扩容 / 计数可并行。选 synchronized：低竞争更便宜、零额外对象、JVM 可优化、不需要 Lock 高级特性（别答偏向锁）。
8. `size()` 弱一致估计，`mappingCount()` 推荐；禁 null：并发下二义性无法消歧。
9. `computeIfAbsent` 三坑：递归更新（JDK 8 死循环 / 9+ ISE）、函数持桶锁阻塞同桶（异桶不受影响）、返回 null 不写入。函数纯且短。
10. 虚拟线程 JDK 21~23：compute 系列函数里阻塞会 pin carrier（`reason:MONITOR`）；JDK 24 JEP 491 后不再。

**CopyOnWriteArrayList**
11. `volatile array` + 写锁（8 ReentrantLock → 11+ synchronized）；写复制整数组、volatile 替换；读无锁；迭代器快照不抛 CME、不支持 remove（UOE）；`set` 同引用不复制；`removeIf` 过滤器重入 → CME。
12. 代价：写 O(n)、双倍内存、GC 压力、不保证 read-your-writes；只适合读多写极少的小集合。COWSet 四个版本都包装 COWList。

**选型与铁律**
13. 五种策略：不可变（零成本）/ 只读视图（不安全）/ 同步包装（全串行）/ 并发容器（CHM、COW、队列）/ 应用层整表替换。决策树先问：共享且有写？构造后变不变？写频率？要什么语义？
14. 「线程安全」≠ 没有并发问题：单操作原子 ≠ 复合操作原子，评审三问：怎么共享、是否迭代、有没有拼装。

**一句话**
> 选线程安全集合的本质，是选「让谁串行化、让谁读旧值」：不可变让谁都安全，同步包装让所有人都排队，CHM 只让同桶排队，COW 只让写者排队但让读者接受旧快照——说清这四句话，选型与追问都能答。

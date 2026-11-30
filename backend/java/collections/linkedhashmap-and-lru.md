# LinkedHashMap 与 LRU：双向链表、accessOrder、removeEldestEntry 手写

> 一句话概括：LinkedHashMap = HashMap 的哈希表 + 一条穿起所有节点的双向链表。HashMap 在 `putVal`/`removeNode` 等处预留了三个空钩子（`afterNodeAccess`/`afterNodeInsertion`/`afterNodeRemoval`），由 LinkedHashMap 填空来维护链表：`accessOrder=true` 让「访问」变成「移到尾部」，`removeEldestEntry` 在每次插入后决定是否淘汰头节点——两行代码就是一个 O(1) 的 LRU。本文讲清这套钩子机制的调用点、顺序的精确语义（哪些操作算访问、遍历时 `get` 为什么抛 CME）、JDK 21 SequencedMap 的实现方式，以及它的代价与选型边界。

预计阅读时间：大约 90 分钟

所属主题：[Java 集合常见面试题总结](summary.md)

**版本基线**：以 JDK 21（LTS）源码为主基线（本机 Corretto 21.0.6，`java.base/java/util/LinkedHashMap.java` 与 `HashMap.java`）。JDK 8 是集合实现的分水岭：JDK 7 → 8 把 `header` 哨兵循环链表改成 `head/tail` 两字段 + 三个钩子，JDK 8/11/21 的钩子调用点完全一致，行为差异单独注明。JDK 9+ 特性注明引入版本（`LinkedHashMap.newLinkedHashMap(int)` 为 JDK 19；`SequencedMap` 为 JDK 21 的 JEP 431）。JDK 25 为当前最新 LTS（2025-09 发布）。源码锚点用 `类名#方法名` 标注；所有标注「可运行」的示例均已在 JDK 21.0.6 编译运行通过，不涉及 SequencedMap 的示例另在 JDK 8u202 验证输出一致。

---

## 0. 阅读路线

| 读者 | 建议阅读 | 关注点 |
| --- | --- | --- |
| 初级（1 年内） | 1、2.1~2.3、4.1、5.1、5.5 | 插入序/访问序是什么、怎么用、两行代码写 LRU、白板手写 |
| 中级（1~3 年） | 2.4~2.6、3 全部、4.2~4.4、5.2、6 | 三个钩子在 HashMap 里的调用点、CME 的精确触发条件、迭代器实现 |
| 高级（3 年+） | 4.3、5.3~5.4、7、8 | forEach 截断、淘汰的四个边界、putMode 与 reversed 视图、内存实测、扩容不重建链表 |
| 选型/架构 | 5.4~5.6、8.1、9 | 并发 LRU 方案、LRU 缺陷与 LFU、每条目代价、什么时候不该用 |

目录：

1. 从一个「顺序会变」的 Map 说起
2. 结构：一张哈希表 + 一条双向链表
3. 三个钩子：HashMap 预留、LinkedHashMap 填空
4. 迭代顺序的精确语义：哪些操作算「访问」
5. 手写 LRU 缓存
6. 迭代器与视图
7. JDK 21 SequencedMap 在 LinkedHashMap 上的实现
8. 性能与代价
9. 选型：什么时候用、什么时候不该用
10. 高频追问集
11. 参考资料

---

## 1. 从一个「顺序会变」的 Map 说起

### 1.1 最小示例：插入序 vs 访问序

```java
// 插入序（默认 accessOrder=false）：get、重新 put 都不改变顺序
Map<String, Integer> ins = new LinkedHashMap<>();
ins.put("A", 1); ins.put("B", 2); ins.put("C", 3);
ins.put("A", 10);                       // 重新 put 已有 key：只更新值
ins.get("C");                           // get：只返回值
System.out.println(ins.keySet());       // [A, B, C]

// 访问序（accessOrder=true）：get、put 已有 key 都把节点移到尾部
Map<String, Integer> acc = new LinkedHashMap<>(16, 0.75f, true);
acc.put("A", 1); acc.put("B", 2); acc.put("C", 3);
acc.get("A");                           // A 成为「最近使用」
System.out.println(acc.keySet());       // [B, C, A]
```

两个结论（JDK 21.0.6 与 8u202 输出一致）：

| 模式 | `get` 已有 key | `put` 已有 key | `put` 新 key | 迭代顺序含义 |
| --- | --- | --- | --- | --- |
| 插入序（默认） | 不变 | 不变（只换值） | 挂到尾部 | 「插入的先后」= FIFO |
| 访问序 | 移到尾部 | 移到尾部（算一次访问） | 挂到尾部 | 「最近使用的在最后」= LRU 序 |

**边界**：`accessOrder` 是 `final` 字段，只能通过三参构造器 `LinkedHashMap(int initialCapacity, float loadFactor, boolean accessOrder)` 设定，构造后不可切换；`LinkedHashMap(Map m)` 拷贝构造器固定 `accessOrder = false`，所以**没有办法一步构造出「带初始内容的访问序 Map」**，只能 new 空 Map 再 `putAll`。

### 1.2 它解决什么问题

| 场景 | 写法 | 说明 |
| --- | --- | --- |
| 保序拷贝 | `new LinkedHashMap<>(m)` | 输入 Map 的迭代顺序被原样保留，返回给调用方时顺序可预期（Javadoc 原文："Clients generally appreciate having things returned in the same order they were presented"） |
| 本地 LRU 缓存 | `accessOrder=true` + 覆写 `removeEldestEntry` | 见第 5 节，两行代码 |
| FIFO 队列语义 | 插入序 + 覆写 `removeEldestEntry` | 淘汰最早插入的，与访问无关（见 5.3） |
| 有序去重 | `LinkedHashSet` | 复用同一个实现（见 2.4） |

**实践**：把 HashMap 无脑换成 LinkedHashMap 是常见的「顺手有序」反模式——它不排序，只保证「插入/访问的先后」，而且每条目多 8 字节（见 8.1）。需要按键排序请用 `TreeMap`（见 [TreeMap 红黑树与排序体系](treemap-and-comparison.md)）。

---

## 2. 结构：一张哈希表 + 一条双向链表

### 2.1 Entry 多出 before/after，head/tail 取代哨兵

**结论**：LinkedHashMap 不维护第二张表，而是让每个节点同时挂在两条链上：桶内的 `next` 单链（继承自 `HashMap.Node`，负责 O(1) 查找）和全局的 `before/after` 双向链（负责迭代顺序）。

```java
// JDK 21 LinkedHashMap.java：比 HashMap.Node 多两个引用
static class Entry<K,V> extends HashMap.Node<K,V> {
    Entry<K,V> before, after;
    Entry(int hash, K key, V value, Node<K,V> next) {
        super(hash, key, value, next);
    }
}

/** The head (eldest) of the doubly linked list. */
transient LinkedHashMap.Entry<K,V> head;

/** The tail (youngest) of the doubly linked list. */
transient LinkedHashMap.Entry<K,V> tail;

final boolean accessOrder;     // @serial：随对象一起序列化
```

`HashMap.Node` 的四个字段是 `final int hash; final K key; V value; Node<K,V> next;`，所以一个 `LinkedHashMap.Entry` 比 `HashMap.Node` **恰好多两个引用**。`head` 是最老（eldest）节点，`tail` 是最新（youngest）节点；链表**没有哨兵**，为空时 `head == tail == null`。

### 2.2 五个构造器与一个静态工厂

| 构造器 | 初始容量 / 负载因子 | accessOrder | 备注 |
| --- | --- | --- | --- |
| `LinkedHashMap()` | 16 / 0.75 | `false` | 最常用 |
| `LinkedHashMap(int initialCapacity)` | 指定 / 0.75 | `false` | |
| `LinkedHashMap(int initialCapacity, float loadFactor)` | 指定 / 指定 | `false` | LinkedHashSet 走这条 |
| `LinkedHashMap(int, float, boolean accessOrder)` | 指定 / 指定 | 指定 | **唯一能开访问序的入口** |
| `LinkedHashMap(Map<? extends K, ? extends V> m)` | 按 `m.size()` 预估 / 0.75 | `false` | 调 `putMapEntries(m, false)`，顺序 = `m` 的迭代顺序；`evict=false` 意味着构造期间不触发淘汰（见 5.3） |
| `static newLinkedHashMap(int numMappings)`（JDK 19，`@since 19`） | `HashMap.calculateHashMapCapacity(n)` / 0.75 | `false` | 按预期条目数算容量，避免扩容 |

### 2.3 结构图

```mermaid
flowchart TB
    subgraph buckets["按 table 桶看：next 单链，决定 O(1) 查找"]
        direction LR
        b0["table[i]"] --> A["Entry A<br/>hash key value next"]
        b2["table[j]"] --> C["Entry C"] -->|next| B["Entry B"]
    end
    subgraph order["按双向链表看：before/after，决定迭代顺序（插入序 A→B→C）"]
        direction LR
        head(["head"]) --> A2["Entry A"] -->|after| B2["Entry B"] -->|after| C2["Entry C"] --> tail(["tail"])
        C2 -->|before| B2 -->|before| A2
    end
    A -. 同一对象 .- A2
    B -. 同一对象 .- B2
    C -. 同一对象 .- C2
```

**机制**：新节点由 `LinkedHashMap#newNode` 创建，先 `new Entry(hash, key, value, next)` 再 `linkNodeAtEnd(p)` 挂到链表尾部（JDK 21 起 `putMode == PUT_FIRST` 时挂到头部，见第 7 节）。删除节点时 `afterNodeRemoval` 做「摘链」：`b.after = a; a.before = b`，并处理 `head/tail` 边界。两条链互不干扰：桶链在扩容时被拆分重挂，双向链原封不动（见 8.3）。

### 2.4 LinkedHashSet 如何复用

**结论**：`LinkedHashSet` 自己不存任何元素，它就是一个 `HashSet`，只是把底层 `HashMap` 换成了 `accessOrder=false` 的 `LinkedHashMap`；元素是 key，value 是共享的哑对象 `PRESENT`（`HashSet#add` 即 `map.put(e, PRESENT) == null`）。

```java
// HashSet.java（JDK 21）：包私有构造器，Javadoc 原文 "only used by LinkedHashSet"
HashSet(int initialCapacity, float loadFactor, boolean dummy) {
    map = new LinkedHashMap<>(initialCapacity, loadFactor);   // 两参构造器 → accessOrder=false
}

// LinkedHashSet.java（JDK 21）：四个构造器全部委托给上面的 dummy 构造器
public LinkedHashSet(int initialCapacity, float loadFactor) { super(initialCapacity, loadFactor, true); }
public LinkedHashSet(int initialCapacity) { super(initialCapacity, .75f, true); }
public LinkedHashSet() { super(16, .75f, true); }
public LinkedHashSet(Collection<? extends E> c) {
    super(HashMap.calculateHashMapCapacity(Math.max(c.size(), 12)), .75f, true);
    addAll(c);
}
```

**边界**：`dummy` 参数只为区分签名，没有任何语义；由于 `LinkedHashSet` 的构造器都走两参 `LinkedHashMap` 构造器，**不存在「访问序的 Set」**——要「按访问顺序淘汰的 Set」只能用 `LinkedHashMap<K, Boolean>` 自己包一层。Set 家族的 API 与去重细节见 [Set 家族与去重](set-family-and-dedup.md)。

### 2.5 TreeNode 也继承 LinkedHashMap.Entry：树化不丢链表

```java
// HashMap.java（JDK 21）
static final class TreeNode<K,V> extends LinkedHashMap.Entry<K,V> {
    TreeNode<K,V> parent;  // red-black tree links
    TreeNode<K,V> left;
    TreeNode<K,V> right;
    TreeNode<K,V> prev;    // needed to unlink next upon deletion
    boolean red;
```

这是「`LinkedHashMap.Entry` 这个名字放在 HashMap 的子类里却服务于 HashMap」的原因：JDK 8 引入树化后，红黑树节点必须同时携带 `before/after` 才能留在双向链表里，所以让 `TreeNode` 直接继承 `LinkedHashMap.Entry`。桶链表 → 树的转换走 `HashMap#treeifyBin` → `replacementTreeNode(e, null)`，LinkedHashMap 覆写为 `new TreeNode(...)` + `transferLinks(q, t)`（把旧节点的 `before/after` 原样搬到新 TreeNode 上）；树 → 链表的回退走 `replacementNode`，同样 `transferLinks`。因此**树化/退化不改变迭代顺序**。JDK 21 `LinkedHashMap.java` 类 Javadoc 的 Implementation note 坦言："LinkedHashMap.Entry is now treated as intermediary node class that can also be converted to tree form. The name of this class ... is confusing ... but cannot be changed"（为兼容依赖该符号的旧代码）。树化阈值与红黑树细节见 [HashMap 源码深度](hashmap-source-deep-dive.md)。

### 2.6 版本演进

| 版本 | 链表维护方式 | 回调 / 扩展点 |
| --- | --- | --- |
| JDK 7 | `header` 哨兵节点的**循环**双向链表 | 覆写 `addEntry`/`createEntry`/`recordAccess`/`recordRemoval`（依据 JDK 8 源码 Implementation note 的描述；JDK 7 源码未在本机核验） |
| **JDK 8（分水岭）** | `head/tail` 两字段，无哨兵 | HashMap 预留 `afterNodeAccess/afterNodeInsertion/afterNodeRemoval` 三个空方法，LinkedHashMap 覆写；`TreeNode` 改为继承 `LinkedHashMap.Entry` |
| JDK 11 | 同 JDK 8 | `LinkedHashIterator#remove` 改为直接用节点上存的 `p.hash` 而非重算 `hash(key)`（对 hashCode 稳定的 key 行为等价） |
| JDK 19 | 同上 | 新增静态工厂 `newLinkedHashMap(int)` |
| **JDK 21** | 同上 | 实现 `SequencedMap`：新增 `putMode` 字段（`PUT_NORM/PUT_FIRST/PUT_LAST`）支撑 `putFirst/putLast`，`reversed()` 返回视图（JEP 431）；JDK 23 与 21 相比仅多一个 `@SuppressWarnings("this-escape")` |

---

## 3. 三个钩子：HashMap 预留、LinkedHashMap 填空

### 3.1 HashMap 中的调用点总表

**结论**：三个钩子在 `HashMap` 里是空的（`void afterNodeAccess(Node<K,V> p) { }`），注释写明 "designed to be overridden by LinkedHashMap, but not by any other subclass"。JDK 21.0.6 的 `HashMap.java` 共 13 处调用，JDK 8u202 完全一致：

| 钩子 | 调用点（`HashMap.java` JDK 21.0.6 行号） | 触发条件 |
| --- | --- | --- |
| `afterNodeAccess(e)` | `putVal` L663 | key **已存在**（`e != null`），不看 `onlyIfAbsent` |
| | `replace(K, V)` L1166 / `replace(K, old, new)` L1178 | key 存在（后者还要求值匹配） |
| | `computeIfAbsent` L1223 / L1234 | 命中且值非 null / 命中但值为 null 且函数返回非 null |
| | `computeIfPresent` L1273 | 函数返回非 null |
| | `compute` L1329 | key 存在且函数返回非 null |
| | `merge` L1400 | key 存在且结果非 null |
| `afterNodeInsertion(evict)` | `putVal` L670 / `computeIfAbsent` L1246 / `compute` L1344 / `merge` L1415 | **新节点**插入后 |
| `afterNodeRemoval(node)` | `removeNode` L853 | 节点被摘出桶之后 |

三个**不调用**钩子的地方同样重要：`HashMap#get`/`getOrDefault` 不调 `afterNodeAccess`（由 LinkedHashMap 覆写，见 3.6）；`clear()` 不逐节点调 `afterNodeRemoval`；`resize()` 不调任何钩子。

### 3.2 putVal 中的两处

```java
// HashMap#putVal（JDK 21，节选；注释为本文所加）
if (p == null)
    tab[i] = newNode(hash, key, value, null);        // ① 新 key：LinkedHashMap 覆写 newNode → new Entry + linkNodeAtEnd
else {
    ...                                               // 桶内查找 / 树查找，命中则 e = 命中节点
    if (e != null) { // existing mapping for key
        V oldValue = e.value;
        if (!onlyIfAbsent || oldValue == null)
            e.value = value;
        afterNodeAccess(e);                           // ② 命中：访问序下移到尾部
        return oldValue;
    }
}
++modCount;
if (++size > threshold)
    resize();                                         // ③ 扩容：只重连 next，不碰 before/after
afterNodeInsertion(evict);                            // ④ 插入后：evict=true 时才可能淘汰头节点
```

三个要点：① `newNode` 只在**新 key** 时调用，所以「重新 put 已有 key」不会改变插入位置；② `afterNodeAccess` 对已有 key 的 `put`/`putIfAbsent` 都会触发，`putIfAbsent` 命中也算访问（4.1 已实测）；③ `evict` 由调用方决定——`put`/`putAll`/`compute`/`merge` 传 `true`，拷贝构造器的 `putMapEntries(m, false)` 与 `clone()` 传 `false`。

### 3.3 afterNodeAccess：移到尾部（或头部）

```java
// LinkedHashMap#afterNodeAccess（JDK 21；源码注释 "Called after update, but not after insertion"）
void afterNodeAccess(Node<K,V> e) {
    LinkedHashMap.Entry<K,V> last;
    LinkedHashMap.Entry<K,V> first;
    if ((putMode == PUT_LAST || (putMode == PUT_NORM && accessOrder)) && (last = tail) != e) {
        // move node to last
        LinkedHashMap.Entry<K,V> p = (LinkedHashMap.Entry<K,V>)e, b = p.before, a = p.after;
        p.after = null;
        if (b == null) head = a; else b.after = a;
        if (a != null) a.before = b; else last = b;
        if (last == null) head = p;
        else { p.before = last; last.after = p; }
        tail = p;
        ++modCount;
    } else if (putMode == PUT_FIRST && (first = head) != e) {
        // move node to first
        LinkedHashMap.Entry<K,V> p =
            (LinkedHashMap.Entry<K,V>)e, b = p.before, a = p.after;
        p.before = null;
        if (a == null) tail = b; else a.before = b;
        if (b != null) b.after = a; else first = a;
        if (first == null) tail = p;
        else { p.after = first; first.before = p; }
        head = p;
        ++modCount;
    }
}
```

逐条读：条件 `(putMode == PUT_LAST || (putMode == PUT_NORM && accessOrder)) && (last = tail) != e` 决定了三件事——插入序模式下普通 `put` 到这里直接跳过（`putMode == PUT_NORM && accessOrder == false`）；节点已经是 `tail` 时也跳过；只有真的移动了才 `++modCount`。JDK 8 的版本没有 `putMode`，条件就是 `accessOrder && (last = tail) != e`，行为在非 `putFirst/putLast` 路径上与 JDK 21 相同。**`(last = tail) != e` 这个短路是 4.3 边界的根源**：访问尾节点既不移动也不改 `modCount`。

### 3.4 afterNodeInsertion 与 removeEldestEntry

```java
// LinkedHashMap#afterNodeInsertion（JDK 21；源码注释 "possibly remove eldest"）
void afterNodeInsertion(boolean evict) {
    LinkedHashMap.Entry<K,V> first;
    if (evict && (first = head) != null && removeEldestEntry(first)) {
        K key = first.key;
        removeNode(hash(key), key, null, false, true);   // 走 HashMap#removeNode → afterNodeRemoval 摘链
    }
}

// 默认实现：永不淘汰
protected boolean removeEldestEntry(Map.Entry<K,V> eldest) {
    return false;
}
```

Javadoc 中的示例原文（JDK 21）：

```java
 *     private static final int MAX_ENTRIES = 100;
 *
 *     protected boolean removeEldestEntry(Map.Entry eldest) {
 *        return size() &gt; MAX_ENTRIES;
 *     }
```

**边界**：每次插入**最多淘汰一个**节点（`removeNode` 只调一次）；淘汰发生在 `++size` 与可能的 `resize()` **之后**；`evict=false` 时（拷贝构造、`clone`、反序列化）完全不淘汰。Javadoc 还规定：该方法通常不应直接修改 Map，若修改了必须返回 `false`，"The effects of returning true after modifying the map from within this method are unspecified"。

### 3.5 afterNodeRemoval、clear、reinitialize

```java
// LinkedHashMap#afterNodeRemoval（JDK 21）；唯一调用方是 HashMap#removeNode
void afterNodeRemoval(Node<K,V> e) { // unlink
    LinkedHashMap.Entry<K,V> p = (LinkedHashMap.Entry<K,V>)e, b = p.before, a = p.after;
    p.before = p.after = null;
    if (b == null) head = a; else b.after = a;
    if (a == null) tail = b; else a.before = b;
}

// LinkedHashMap#clear：不逐节点回调，直接丢掉整条链
public void clear() {
    super.clear();          // HashMap#clear：modCount++，table 各槽置 null
    head = tail = null;
}

// LinkedHashMap#reinitialize：clone() 与 readObject() 调用
void reinitialize() {
    super.reinitialize();
    head = tail = null;
}
```

`removeNode` 在摘桶链（或 `TreeNode#removeTreeNode`）之后统一调 `afterNodeRemoval(node)`，所以无论节点在链表桶还是树桶，双向链都能正确摘除。`clear()` 的代价是 O(capacity) 而非 O(size)，因为要把 `table` 每个槽置 null。

### 3.6 LinkedHashMap 自己覆写的 get / getOrDefault / containsValue

```java
// LinkedHashMap#get（JDK 21）：HashMap#get 不调钩子，所以这里必须覆写
public V get(Object key) {
    Node<K,V> e;
    if ((e = getNode(key)) == null) return null;
    if (accessOrder) afterNodeAccess(e);      // 只有访问序模式才移
    return e.value;
}

// LinkedHashMap#containsValue：沿双向链表走（O(size)），不扫 table
public boolean containsValue(Object value) {
    for (LinkedHashMap.Entry<K,V> e = head; e != null; e = e.after) {
        V v = e.value;
        if (v == value || (value != null && value.equals(v))) return true;
    }
    return false;
}
```

`getOrDefault` 与 `get` 对称。`containsKey` **没有覆写**，仍是 `HashMap#containsKey` 的 `getNode(key) != null`，因此不算访问。

---

## 4. 迭代顺序的精确语义：哪些操作算「访问」

### 4.1 操作 × 顺序影响对照表

| 操作 | 算访问（访问序下移到尾部）？ | 依据（JDK 21 源码 / Javadoc） |
| --- | --- | --- |
| `get` / `getOrDefault`（key 存在） | 是 | `LinkedHashMap#get` / `#getOrDefault` 覆写 |
| `put` / `putIfAbsent`（key 已存在） | 是 | `putVal` 的 `e != null` 分支调 `afterNodeAccess`，不看 `onlyIfAbsent` |
| `put`（新 key） | 不算访问，算插入：挂到尾部并触发 `afterNodeInsertion` | `putVal` 的 `newNode` 分支 |
| `compute` / `computeIfAbsent` / `computeIfPresent` / `merge`（key 已存在） | 是 | 3.1 表中的 5 处 `afterNodeAccess` |
| `replace(K, V)` / `replace(K, old, new)` | 仅当值真的被替换 | 两个 `replace` 都在匹配成功后才调钩子 |
| `putAll` | 对源 Map 的每个映射各产生一次访问或插入 | `putMapEntries(m, true)` → 逐个 `putVal` |
| `containsKey` / `containsValue` / `size` / `isEmpty` | 否 | `containsKey = getNode != null`，无钩子 |
| `keySet` / `values` / `entrySet` 的迭代、`contains`、`forEach` | 否 | 视图不调钩子 |
| `firstEntry` / `lastEntry` / `putFirst` / `putLast` / `pollFirstEntry` / `pollLastEntry` | 否 | Javadoc："Explicit-positioning methods such as putFirst or lastEntry ... perform the positioning operation and do not generate entry accesses" |
| `entrySet()` 迭代中 `entry.setValue(v)` | 否 | 直接写 `e.value`，不改 `modCount` |

Javadoc 用一句加斜体的话收尾："<i>No other methods generate entry accesses.</i>"。插入序模式下这些「访问」仍然会调钩子，但 `afterNodeAccess` 的条件不成立，所以**无任何可见效果**。

### 4.2 访问序下遍历时 get 抛 ConcurrentModificationException

**结论**：访问序模式下 `get` 是结构性修改（Javadoc 原文："In access-ordered linked hash maps, merely querying the map with get is a structural modification"），遍历中调用 `get` 会在**下一次** `iterator.next()` 抛 CME。

```java
// 可运行（JDK 21.0.6 / 8u202 输出一致）
Map<String, Integer> acc = new LinkedHashMap<>(16, 0.75f, true);
acc.put("A", 1); acc.put("B", 2); acc.put("C", 3);
acc.containsKey("A");   // 不算访问
System.out.println(acc.keySet());   // [A, B, C]
acc.get("A");           // 算访问
System.out.println(acc.keySet());   // [B, C, A]
try {
    for (String k : acc.keySet()) {
        acc.get(k);     // 第一次 get 把节点移到尾部 → ++modCount → 下一次 next() 抛 CME
    }
} catch (ConcurrentModificationException e) {
    System.out.println("CME: " + e);   // java.util.ConcurrentModificationException
}
```

**机制**：`get` → `afterNodeAccess` → 真的移动了 → `++modCount`；`LinkedHashIterator#nextNode` 第一行就是 `if (modCount != expectedModCount) throw new ConcurrentModificationException()`。异常栈顶是 `LinkedHashMap$LinkedHashIterator.nextNode`。

### 4.3 两个反直觉边界

**边界一：访问尾节点不会 CME。** `afterNodeAccess` 里 `(last = tail) != e` 短路，节点已是 `tail` 时不移动、不 `++modCount`：

```java
// 可运行（JDK 21.0.6）
Map<String, Integer> edge = new LinkedHashMap<>(16, 0.75f, true);
edge.put("A", 1); edge.put("B", 2); edge.put("C", 3);
Iterator<String> it = edge.keySet().iterator();
edge.get("C");                        // C 已是尾节点：无移动、无 modCount 变化
System.out.println(it.next());        // A，不抛 CME
edge.get("A");                        // A 不是尾节点：移动 + ++modCount
try {
    it.next();
} catch (ConcurrentModificationException e) {
    System.out.println("CME after get(non-tail)");
}
```

**边界二：`forEach` 不是逐元素 fail-fast，遍历可能被「截断」或「乱序」。** `LinkedHashMap#forEach` 沿 `head → after` 走，`modCount` 只在**循环结束后**比对；而 `get` 会实时改写当前节点的 `after` 指针：

```java
// 可运行（JDK 21.0.6 / 8u202 输出一致）
Map<String, Integer> fe = new LinkedHashMap<>(16, 0.75f, true);
fe.put("A", 1); fe.put("B", 2); fe.put("C", 3);
List<String> visited = new ArrayList<>();
try {
    fe.forEach((k, v) -> { visited.add(k); if (k.equals("A")) fe.get("A"); });
} catch (ConcurrentModificationException e) {
    // get 当前节点 A → A 移到尾部，A.after 变 null → 循环终止 → visited=[A]，然后才抛 CME
    // 若改成 fe.get("B")：B 移到尾部，链表变 A→C→B，visited=[A, C, B]（全部访问但顺序变了），最后抛 CME
    System.out.println(visited);
}
```

这意味着**不能依赖 CME 来保证 `forEach` 的正确性**——Javadoc 也强调 fail-fast 只用于发现 bug。排查思路：线上出现「缓存里明明有、遍历时漏处理」的诡异现象，先查是不是访问序 Map 在遍历中做了 `get`。

### 4.4 正确写法

| 需求 | 写法 | 说明 |
| --- | --- | --- |
| 遍历并读值 | `for (Map.Entry<K,V> e : map.entrySet())` 取 `e.getValue()` | 不调 `get`，不触发移动 |
| 遍历中删除 | `Iterator#remove` | 唯一合法的结构性修改，内部 `expectedModCount = modCount` |
| 遍历中必须 `get` | `for (var e : new ArrayList<>(map.entrySet()))` | 对副本迭代，对原 Map 随意访问 |
| 访问序下做只读统计 | `map.forEach((k, v) -> ...)` 但回调里**不要**碰 Map | 或先 `new HashMap<>(map)` 转成无副作用副本 |

fail-fast 的通用机制（`modCount`、`HashMap.HashIterator` 的差异）见 [迭代器与 fail-fast](iterator-fail-fast-and-spliterator.md)。

---

## 5. 手写 LRU 缓存

### 5.1 removeEldestEntry 版：完整可运行示例

```java
import java.util.*;

class LinkedHashLruCache<K, V> extends LinkedHashMap<K, V> {
    private static final int MAX_ENTRIES = 3;

    LinkedHashLruCache() {
        // 容量 / 负载因子向上取整 +1：让阈值 ≥ 容量，整个生命周期不触发表扩容
        super((int) Math.ceil(MAX_ENTRIES / 0.75f) + 1, 0.75f, true);
    }

    @Override
    protected boolean removeEldestEntry(Map.Entry<K, V> eldest) {
        return size() > MAX_ENTRIES;          // 唯一的策略点：超过容量就淘汰最久未使用的
    }
}

public class LruCacheDemo {
    public static void main(String[] args) {
        LinkedHashLruCache<String, Integer> cache = new LinkedHashLruCache<>();
        cache.put("A", 1); cache.put("B", 2); cache.put("C", 3);   // 链表 A → B → C
        cache.get("A");                                             // B → C → A
        cache.put("D", 4);                                          // 超容量，淘汰 B：C → A → D
        System.out.println(cache.get("B"));                         // null（未命中）
        cache.put("E", 5);                                          // 淘汰 C：A → D → E
        System.out.println(cache.keySet());                         // [A, D, E]
    }
}
```

运行环境 JDK 21.0.6（8u202 输出一致）。带逐行追踪的版本输出如下（`order=` 为每次操作后的 `keySet()`）：

```text
put(A,1) order=[A]                         get(A)   -> 1    order=[B, C, A]
put(B,2) order=[A, B]                      put(D,4) -> null order=[C, A, D]
put(C,3) order=[A, B, C]                   get(B)   -> null order=[C, A, D]
                                           put(E,5) -> null order=[A, D, E]
final keys: [A, D, E]
```

**机制回顾**：`put` 新 key → `newNode` 挂尾 → `afterNodeInsertion(true)` → `removeEldestEntry(head)` 返回 `true` → `removeNode(head)` → `afterNodeRemoval` 摘链。`get` 命中 → `afterNodeAccess` 移尾。于是 `head` 永远是最久未使用的，`tail` 永远是最近使用的。

### 5.2 为什么是 O(1)

| 操作 | 步骤 | 复杂度 |
| --- | --- | --- |
| `get(key)` | 哈希定位桶 → 桶内/树内查找 → 摘链（≤4 次指针写）→ 挂尾（≤4 次指针写） | O(1) |
| `put(key, value)` 已存在 | 定位 + 换值 + 移尾 | O(1) |
| `put(key, value)` 新 key | 定位 + 新节点 + 挂尾 + `removeEldestEntry(head)` → `removeNode(head)`：head 的 hash 可直接算，摘链 O(1) | O(1) 摊还（偶发 `resize`） |

对比朴素实现：`ArrayList` 存 key 顺序 + 每次访问 `remove + add` 是 O(n)；`Collections.synchronizedMap(new HashMap<>())` 加时间戳、淘汰时全扫也是 O(n)。LinkedHashMap 把「顺序」从数据扫描变成了指针维护，没有一次 O(n) 操作。

### 5.3 四个边界（均已实测）

| 边界 | 表现 | 原因 |
| --- | --- | --- |
| 容量 0（`return size() > 0`） | 刚插入的节点被立刻淘汰，`size` 恒为 0 | Javadoc："if the map contains a single entry, the eldest entry is also the newest" |
| 拷贝构造器 / `clone` / 反序列化 | 构造期间**不淘汰**：子类 `super(bigMap)` 后 `size` 可以远超上限；之后每次 `put` 只淘汰一个，超限状态不会自愈 | `putMapEntries(m, false)` 与 `clone()` 传 `evict=false`；`afterNodeInsertion` 每次只调一次 `removeNode`。实测：`CtorLru(10 条)` 上限 3 → `size=10`，再 `put` 一条仍为 10 |
| 插入序 + `removeEldestEntry` | 退化成 FIFO：`get` 救不了节点。实测上限 3：put A,B,C → get(A) → put(D) 淘汰的是 A，剩 `[B, C, D]` | 插入序下 `get` 不移动节点 |
| 淘汰发生在 `resize()` 之后 | 固定容量 N 的缓存若用默认容量 16，N > 12 时会先扩容再淘汰，白付一次搬表 | `putVal` 顺序：`++size` → `resize()` → `afterNodeInsertion`。对策：初始容量 ≥ ⌈N / 0.75⌉ + 1 |

另外两个工程注意：`get` 返回 `null` 无法区分「未命中」与「值为 null」——缓存里不要放 null 值，或用 `containsKey`（不算访问）兜底；`removeEldestEntry` 的 `eldest` 参数是**活节点**，不要在子类里长期持有它。

### 5.4 线程安全：synchronizedMap 的局限

LinkedHashMap 本身不同步，而且访问序下**连 `get` 都是写操作**（移动节点 + `modCount++`）。`Collections.synchronizedMap` 的包装（`Collections.SynchronizedMap#get` 是 `synchronized (mutex) { return m.get(key); }`）意味着：

| 问题 | 说明 |
| --- | --- |
| 读也串行化 | 每次命中都要抢互斥锁，缓存最核心的「并发读」优势没了 |
| 迭代要手动同步 | `synchronizedMap` Javadoc："It is imperative that the user manually synchronize on the returned map when iterating over any of its collection views"——忘记加锁就是 CME 或更糟 |
| 复合操作不原子 | `if (!map.containsKey(k)) map.put(k, load(k))` 这类 check-then-act 仍需外部加锁 |
| `putMode` 是普通 `transient int` | JDK 21 的 `putFirst/putLast` 在并发下会互相覆盖该标志 |

**结论**：单线程或极低竞争的小缓存用 `LinkedHashMap` LRU；并发场景用 **Caffeine**（`Caffeine.newBuilder().maximumSize(n)`，W-TinyLFU 淘汰策略）或 **Guava `CacheBuilder.maximumSize(n)`**（分段锁）；`ConcurrentHashMap` 本身没有淘汰语义，不要自己拿它拼 LRU。并发容器的选型与 `synchronizedMap`/`ConcurrentHashMap`/`CopyOnWrite` 的对比见 [集合的线程安全](thread-safe-collections-selection.md)与 [并发容器与阻塞队列](../concurrency/concurrent-collections.md)。

### 5.5 LeetCode 146 白板版：HashMap + 双向链表

面试常要求「不用 LinkedHashMap 手写 LRU」。下面是完整可运行版本（JDK 21.0.6），与 5.1 的对应关系全部写在注释里：

```java
import java.util.*;

class LRUCache {
    private static final class Node {
        int key, value;
        Node prev, next;                    // ↔ LinkedHashMap.Entry 的 before / after
        Node(int k, int v) { key = k; value = v; }
    }

    private final int capacity;
    private final Map<Integer, Node> map = new HashMap<>();   // 只负责 O(1) 定位，不维护顺序
    private final Node head = new Node(0, 0);                 // 哨兵：head.next 是最久未使用
    private final Node tail = new Node(0, 0);                 // 哨兵：tail.prev 是最近使用

    LRUCache(int capacity) {
        this.capacity = capacity;
        head.next = tail;
        tail.prev = head;
    }

    public int get(int key) {
        Node n = map.get(key);
        if (n == null) return -1;
        moveToTail(n);                      // ↔ afterNodeAccess：命中即移到尾部
        return n.value;
    }

    public void put(int key, int value) {
        Node n = map.get(key);
        if (n != null) {                    // ↔ putVal 的 e != null 分支
            n.value = value;
            moveToTail(n);                  // ↔ afterNodeAccess
            return;
        }
        if (map.size() == capacity) {       // ↔ afterNodeInsertion → removeEldestEntry(head.next)
            Node eldest = removeNode(head.next);
            map.remove(eldest.key);
        }
        Node fresh = new Node(key, value);  // ↔ newNode + linkNodeAtEnd
        map.put(key, fresh);
        addToTail(fresh);
    }

    private void addToTail(Node n) {        // ↔ linkNodeAtEnd
        n.prev = tail.prev; n.next = tail;
        tail.prev.next = n; tail.prev = n;
    }
    private Node removeNode(Node n) {       // ↔ afterNodeRemoval（unlink）
        n.prev.next = n.next; n.next.prev = n.prev;
        n.prev = n.next = null;
        return n;
    }
    private void moveToTail(Node n) {       // ↔ afterNodeAccess 的「摘下再挂到尾部」
        if (n.next == tail) return;         // ↔ (last = tail) != e 的短路
        removeNode(n); addToTail(n);
    }
}

public class LeetCode146LRUCache {
    public static void main(String[] args) {
        LRUCache c = new LRUCache(3);
        c.put(1, 1); c.put(2, 2); c.put(3, 3);        // 1 2 3
        c.get(1);                                     // 2 3 1
        c.put(4, 4);                                  // 淘汰 2 → 3 1 4
        System.out.println(c.get(2));                 // -1
        c.put(5, 5);                                  // 淘汰 3 → 1 4 5
    }
}
```

| 手写部件 | LinkedHashMap 对应物 |
| --- | --- |
| `Map<Integer, Node>` | 继承自 HashMap 的 `table` 桶数组 |
| `Node.prev / next` | `LinkedHashMap.Entry.before / after` |
| 哨兵 `head / tail`（带空节点） | `head / tail` 字段（无哨兵，null 表示空） |
| `addToTail` | `linkNodeAtEnd` |
| `removeNode` | `afterNodeRemoval` |
| `moveToTail` + 尾节点短路 | `afterNodeAccess` + `(last = tail) != e` |
| `put` 里 `size == capacity` 先淘汰 | `afterNodeInsertion(true)` → `removeEldestEntry` |

白板提示：先淘汰再插入（手写版）与先插入再淘汰（LinkedHashMap 版）顺序不同但结果等价；哨兵写法省掉「空链表 / 删头 / 删尾」三类边界判断，是最不容易写错的版本。

### 5.6 LRU 的缺陷与 LRU / LFU / FIFO 对比

**LRU 的致命问题是缓存污染**：一次偶发的批量扫描（离线任务遍历所有 key、一次大查询扫全表）会把整条链表冲一遍，真正的热点全部被淘汰。LFU 看「频率」而不是「时间」，一次访问不会改变高频 key 的排名，抗污染更强，代价是需要计数器与衰减机制。

| 策略 | 淘汰谁 | 隐含假设 | 典型问题 | 代表实现 |
| --- | --- | --- | --- | --- |
| LRU | 最久未访问 | 最近访问过的将来还会访问（时间局部性） | 偶发批量扫描冲掉热点 | `LinkedHashMap(accessOrder=true)`（精确）；Redis `allkeys-lru`（**近似**：24 bit 时钟 + 采样 `maxmemory-samples`，默认 5） |
| LFU | 访问频率最低 | 过去高频的将来也高频（频率局部性） | 早期高频的旧数据长期不淘汰，需要衰减 | Redis `allkeys-lfu`（近似：16 bit 衰减时间 + 8 bit 对数计数器，Redis 4.0 引入）；Caffeine W-TinyLFU |
| FIFO | 最早插入 | 无 | 完全不看访问，命中率最低 | 插入序 `LinkedHashMap` + `removeEldestEntry` |
| 近似 LRU | 采样 N 个中最久未用 | 同 LRU | 采样偏差，样本越多越准也越贵 | Redis `maxmemory-samples` |

Redis 没有实现标准 LRU 链表的理由正是本文 8.1 算的那笔账——每条目多两个引用，对海量 key 不可接受；它用 24 bit 的 `lru` 字段 + 随机采样做近似，LFU 再把这 24 bit 拆成衰减时间与计数器。口径与数值（194 天回绕、`lfu-decay-time` 单位为分钟等）以 [Redis 常见面试题总结 §4](../../../redis/summary.md) 为准，本文不复述。

---

## 6. 迭代器与视图

### 6.1 LinkedHashIterator：沿链表走，与容量无关

```java
// LinkedHashMap#LinkedHashIterator（JDK 21，节选）
abstract class LinkedHashIterator {
    LinkedHashMap.Entry<K,V> next;
    LinkedHashMap.Entry<K,V> current;
    int expectedModCount;
    boolean reversed;

    LinkedHashIterator(boolean reversed) {
        this.reversed = reversed;
        next = reversed ? tail : head;         // 从链表端点出发
        expectedModCount = modCount;
    }

    public final boolean hasNext() { return next != null; }     // 不检查 modCount

    final LinkedHashMap.Entry<K,V> nextNode() {
        LinkedHashMap.Entry<K,V> e = next;
        if (modCount != expectedModCount)       // fail-fast 在这里
            throw new ConcurrentModificationException();
        if (e == null) throw new NoSuchElementException();
        current = e;
        next = reversed ? e.before : e.after;   // 沿双向链前进
        return e;
    }

    public final void remove() {
        Node<K,V> p = current;
        if (p == null) throw new IllegalStateException();
        if (modCount != expectedModCount) throw new ConcurrentModificationException();
        current = null;
        removeNode(p.hash, p.key, null, false, false);   // → afterNodeRemoval 摘链
        expectedModCount = modCount;
    }
}
```

与 `HashMap.HashIterator` 的关键差异：HashMap 的迭代器按 `table` 下标扫描，复杂度 O(capacity)，大量空桶也要走一遍，所以 HashMap 的迭代顺序会随扩容变化；LinkedHashMap 的迭代器沿 `head/after`（或 `tail/before`）走，复杂度 **O(size)**，与容量无关。`hasNext()` 不检查 `modCount`，CME 只可能从 `next()` 抛出。

### 6.2 keySet / values / entrySet 的 Linked 实现

| 视图 | 实现类（JDK 21） | 关键点 |
| --- | --- | --- |
| `keySet()` → `sequencedKeySet()` | `LinkedKeySet` | 首次调用创建 `new LinkedKeySet(false)` 并缓存到继承自 HashMap 的 `keySet` 字段；`remove(key)` 直接 `removeNode(hash(key), key, null, false, true)` |
| `values()` → `sequencedValues()` | `LinkedValues` | 缓存到 `values` 字段；`contains` 委托 `containsValue`（沿链表） |
| `entrySet()` → `sequencedEntrySet()` | `LinkedEntrySet` | 缓存到 `entrySet` 字段；`remove(o)` 是「按 key + value 条件删除」`removeNode(hash, key, value, true, true)` |

三个视图的 `forEach` 都直接沿链表走（`head → after` 或反转时 `tail → before`），`modCount` 在循环后比对——与 4.3 的 Map 级 `forEach` 一样不是逐元素 fail-fast。`Spliterator` 由 `Spliterators.spliterator(this, SIZED | ORDERED [| DISTINCT])` 从迭代器创建，因此是 late-binding + fail-fast，并报告 `ORDERED`；Javadoc 提醒它的并行性能远差于 HashMap（链表无法有效分割）。`Spliterator` 的分割策略见 [迭代器与 fail-fast](iterator-fail-fast-and-spliterator.md)。

**`entrySet()` 返回的是活节点**：`LinkedEntryIterator#next` 直接返回链表上的 `Entry`，`entry.setValue(v)` 会写穿到 Map（不算访问、不改 `modCount`）；这与 JDK 21 `firstEntry()` 返回不可变拷贝形成对比（见 7.2）。

### 6.3 Map 级 forEach / replaceAll

`LinkedHashMap#forEach` 与 `#replaceAll` 都覆写为沿链表遍历（HashMap 版本扫 table），`modCount` 只在结束后比对。`replaceAll` 直接 `e.value = function.apply(e.key, e.value)`，不触发任何钩子，也不算访问。

---

## 7. JDK 21 SequencedMap 在 LinkedHashMap 上的实现

JDK 21 的 JEP 431 让 `LinkedHashMap` 额外实现 `SequencedMap`，新增 `reversed()`、`sequencedKeySet/Values/EntrySet()`、`putFirst/putLast`，并把 `firstEntry/lastEntry/pollFirstEntry/pollLastEntry` 从 `NavigableMap` 提升到 `SequencedMap`。接口总览见 [集合框架全景](collection-framework-overview.md)，本节只讲 LinkedHashMap 的实现细节。

### 7.1 putFirst / putLast：一个 putMode 标志位

```java
// LinkedHashMap（JDK 21）
static final int PUT_NORM = 0;
static final int PUT_FIRST = 1;
static final int PUT_LAST = 2;
transient int putMode = PUT_NORM;

public V putFirst(K k, V v) {
    try { putMode = PUT_FIRST; return this.put(k, v); }
    finally { putMode = PUT_NORM; }          // 无论成败都复位
}
public V putLast(K k, V v) {
    try { putMode = PUT_LAST; return this.put(k, v); }
    finally { putMode = PUT_NORM; }
}

// 新节点挂载位置由 putMode 决定（示意，完整源码见 JDK 21 LinkedHashMap#linkNodeAtEnd）
private void linkNodeAtEnd(LinkedHashMap.Entry<K,V> p) {
    if (putMode == PUT_FIRST) { /* 挂到 head */ }
    else { /* 挂到 tail */ }
}
```

**机制**：`putFirst` 不另写一套插入逻辑，而是设标志后复用 `put`——新 key 走 `newNode → linkNodeAtEnd` 时看 `putMode` 决定挂头还是挂尾；已有 key 走 `afterNodeAccess` 的 `PUT_FIRST` / `PUT_LAST` 分支移到头/尾。实测（JDK 21.0.6）：

```text
initial:            A,B,C
putFirst(D):        D,A,B,C          新 key 插到头部
putLast(E):         D,A,B,C,E        新 key 插到尾部
putLast(A=10):      D,B,C,E,A        已有 key：值更新 + 移到尾部
putFirst(C=30):     C,D,B,E,A        已有 key：移到头部
```

`putFirst/putLast` 是**显式定位操作，不算访问**（Javadoc 明确），也不会被 `accessOrder` 改变——但它只决定「此刻」的位置，之后的 `get` 仍按访问序移尾（见 7.4）。

### 7.2 firstEntry / lastEntry / pollFirstEntry / pollLastEntry：走接口默认实现

**结论**：JDK 21 的 `LinkedHashMap` **没有**覆写这四个方法，它们继承 `SequencedMap` 的默认实现——本质是「拿迭代器取第一个元素」，并把元素**拷贝**成不可变的 `NullableKeyValueHolder`：

```java
// SequencedMap（JDK 21）默认实现
default Map.Entry<K,V> firstEntry() {
    var it = entrySet().iterator();                          // LinkedEntryIterator，从 head 出发
    return it.hasNext() ? new NullableKeyValueHolder<>(it.next()) : null;
}
default Map.Entry<K,V> lastEntry() {
    var it = reversed().entrySet().iterator();               // ReversedLinkedHashMapView → 从 tail 出发
    return it.hasNext() ? new NullableKeyValueHolder<>(it.next()) : null;
}
default Map.Entry<K,V> pollFirstEntry() {
    var it = entrySet().iterator();
    if (it.hasNext()) {
        var entry = new NullableKeyValueHolder<>(it.next());
        it.remove();                                         // LinkedHashIterator#remove → removeNode → O(1)
        return entry;
    }
    return null;
}
```

| 要点 | 说明 |
| --- | --- |
| 返回不可变拷贝 | `jdk.internal.util.NullableKeyValueHolder` 是 final 类，`setValue` 抛 `UnsupportedOperationException`（实测）。与 `entrySet()` 返回活节点不同：`firstEntry().setValue(x)` 抛异常，`entrySet().iterator().next().setValue(x)` 写穿 |
| O(1) | 迭代器构造只读 `head`/`tail`，`remove` 走 `removeNode`，无扫描 |
| 不算访问 | 通过 `iterator.remove` 删除，不经过 `afterNodeAccess` |
| `pollLastEntry` 在访问序下 = 淘汰最近使用的 | `tail` 是 MRU，LRU 语义下应 `pollFirstEntry` 或交给 `removeEldestEntry` |

### 7.3 reversed()：视图而非拷贝

```java
// LinkedHashMap#reversed（JDK 21）：每次调用都 new 一个视图，不缓存
public SequencedMap<K, V> reversed() {
    return new ReversedLinkedHashMapView<>(this);
}
```

`ReversedLinkedHashMapView` 持有 `base` 并全部委托：`firstEntry()` → `base.lastEntry()`，`putFirst` → `base.putLast`，`keySet()` → `base.sequencedKeySet().reversed()`（即 `new LinkedKeySet(true)`，从 `tail` 沿 `before` 迭代），`reversed()` → `base`。实测 `map.reversed().reversed() == map` 为 `true`，对视图的 `put` 立刻反映到原 Map：

```text
reversed():                   E,B,D
reversed().reversed() == m :  true
rev.putFirst(Z):             D,B,E,Z  | rev: Z,E,B,D     ← 视图的 putFirst = 原图的 putLast
rev.put(Y):                  D,B,E,Z,Y | rev: Y,Z,E,B,D  ← 普通 put 走原图 put：挂尾
```

### 7.4 对 accessOrder 的影响

```text
putFirst(A):          A,B,C        ← 此刻 A 在头部
get(A):               B,C,A        ← 一次 get 就把 A 移回尾部：putFirst 的定位不是 sticky 的
firstEntry():         B,C,A        ← 显式定位方法不算访问，顺序不变
pollLastEntry():      B,C          ← 从尾部弹出 = 淘汰最近使用
reversed().get(B):    C,B | rev: B,C   ← 视图的 get = base.get：移到 base 尾部 = 视图首位
```

Javadoc 对最后一条有明确说明："Note that in the reversed view, an access to an entry moves it first in encounter order." 在访问序模式下，`putFirst/putLast/reversed` 的定位效果都会被后续任何一次访问覆盖——**访问序下「位置」只表达「最近访问时间」，不要用它表达业务上的显式顺序**。

---

## 8. 性能与代价

### 8.1 内存：每条目 +8 字节（压缩指针）/ +16 字节（非压缩）

按 HotSpot 对象布局推算（64 位）：`HashMap.Node` = 12 B 对象头 + 4 B `hash` + 3 × 4 B 引用（`key/value/next`）= 28 → 对齐到 **32 B**；`LinkedHashMap.Entry` 多 2 个引用 = 36 → 对齐到 **40 B**。`-XX:-UseCompressedOops` 下引用 8 B：48 B → 64 B。实测（JDK 21.0.6，`-XX:+UseSerialGC`，两个独立 JVM 各持有 400 万条 `Integer→Integer`，GC 稳定后取堆占用差）：

| 配置 | HashMap 节点 | LinkedHashMap 节点 | 差值 | 整 Map 实测（含装箱与 table 摊销） |
| --- | --- | --- | --- | --- |
| 压缩指针（默认，堆 < 32 GB） | 32 B | 40 B | **+8 B/条**（+25%） | 84 B → 92 B |
| `-XX:-UseCompressedOops` | 48 B | 64 B | **+16 B/条** | 106 B → 122 B |

### 8.2 时间：常数开销 + 迭代 O(size)

| 操作 | HashMap | LinkedHashMap（插入序） | LinkedHashMap（访问序） |
| --- | --- | --- | --- |
| `put` 新 key | O(1) | + 挂尾 2~4 次指针写 | 同左 |
| `put` 已有 key | O(1) | + 钩子条件判断（不移动） | + 摘链挂尾 ≈ 6 次指针写 + `modCount++` |
| `get` | O(1)，只读 | + 一次 `accessOrder` 判断 | **写操作**：移尾 + `modCount++` |
| `remove` | O(1) | + 摘链 | 同左 |
| 迭代 | O(capacity) | O(size) | O(size) |
| `containsValue` | O(capacity + size) 扫 table | O(size) 沿链表 | 同左 |

Javadoc 的评价是 "Performance is likely to be just slightly below that of HashMap, due to the added expense of maintaining the linked list, with one exception: Iteration ... proportional to the size of the map, regardless of its capacity"。访问序下 `get` 是写操作还有一个隐性代价：每次命中都把缓存行置脏，无法在多核间只读共享，也是 5.4 中「读要抢锁」的根因。

### 8.3 扩容时双向链表不用重建

**结论**：`HashMap#resize()` 只做桶级 `next` 重连（`loHead/loTail`、`hiHead/hiTail` 按 `hash & oldCap` 拆成两条），源码里**没有任何**对 `afterNodeRemoval/afterNodeAccess` 的调用，也不读写 `before/after`；树桶的 `TreeNode#split` 同样只处理 `next/prev/parent/left/right`。因此扩容前后的迭代顺序完全一致，且不产生额外的 O(n) 搬运——LinkedHashMap 的扩容代价与 HashMap 相同。树化/退化通过 `transferLinks` 搬运 `before/after`（见 2.5），顺序同样不变。

### 8.4 序列化：按链表顺序写，accessOrder 随对象保存

`HashMap#writeObject` 依次写 `capacity`（int）、`size`（int），然后调 `internalWriteEntries(s)`；LinkedHashMap 覆写为沿 `head → after` 逐个写 `key/value`，**所以序列化顺序 = 迭代顺序**。`readObject` 调 `reinitialize()`（LinkedHashMap 置 `head = tail = null`）后对每对 key/value 执行 `putVal(hash(key), key, value, false, false)`（`evict=false`），按写入顺序重建链表。`accessOrder` 标了 `@serial`，随 `defaultWriteObject` 一起保存；`head/tail/putMode` 是 `transient`。实测（JDK 21.0.6 / 8u202）：

```text
serialized bytes (access-order map, 3 entries): 244
deserialized order: B,C,A
after put(D):       B,C,A,D
after get(B):       C,A,D,B  <- accessOrder=true 被保留：B 移到尾部
```

**边界**：LRU 缓存子类若要可序列化，必须自己实现 `Serializable`；反序列化走 `evict=false`，超大 Map 反序列化后不会自动收缩到上限（见 5.3）。`clone()` 同理：`reinitialize()` + `putMapEntries(this, false)`，浅拷贝、保序、不淘汰。

---

## 9. 选型：什么时候用、什么时候不该用

| 维度 | LinkedHashMap | HashMap | TreeMap | ConcurrentHashMap |
| --- | --- | --- | --- | --- |
| 迭代顺序 | 插入序 / 访问序，可预测且扩容不变 | 无，随容量与哈希分布变化 | 按 key 排序 | 无，弱一致 |
| get / put / remove | O(1) | O(1) | O(log n) | O(1) |
| 迭代成本 | O(size) | O(capacity) | O(size) | O(capacity + size) |
| 每条目额外内存 | +8 B（压缩指针） | 基准 | 更大（parent/left/right + 颜色位；TreeMap.Entry 无 prev，prev 是 HashMap.TreeNode 的字段） | 更大 |
| 线程安全 | 否；访问序下 `get` 也是写 | 否 | 否 | 是 |
| 淘汰策略 | 内建（`removeEldestEntry`） | 无 | 无 | 无 |
| 典型用途 | 保序输出、LRU/FIFO 本地缓存 | 不关心顺序的通用 Map | 范围查询、排序遍历 | 并发读写共享 Map |

决策规则：

- **需要「按插入顺序输出」**（JSON 字段顺序、配置项顺序、请求参数顺序、去重保序）→ LinkedHashMap / LinkedHashSet；否则 HashMap 更省。
- **需要按 key 排序或范围查询** → TreeMap；LinkedHashMap 的「有序」是时间序不是大小序，这是最常见的误用。
- **需要本地缓存淘汰**：单线程或极低竞争、几十到几千条 → LinkedHashMap LRU；高并发、需要过期/权重/统计 → Caffeine；JDK 8 兼容且不想引依赖 → Guava。别用 `synchronizedMap(LinkedHashMap)` 扛高并发（5.4）。
- **什么时候不该用**：只是「听说它有序」就把所有 HashMap 换成它——白付 25% 节点内存与每次写的指针维护；把它当排序 Map 用；在访问序 Map 上做「遍历中 get」（4.2）；多线程直接共享。

---

## 10. 高频追问集

**Q1：LinkedHashMap 怎么保证有序？**
期望答案：每个 `Entry` 在 `HashMap.Node` 的 `next` 之外多 `before/after` 两个引用，整个 Map 用 `head/tail` 两个字段把所有节点串成一条无哨兵的双向链表；`newNode` 时 `linkNodeAtEnd` 挂尾，`afterNodeRemoval` 摘链，迭代器沿链表走而不是扫 table。扩容只重连 `next`，链表不动，所以顺序与容量无关。

**Q2：accessOrder 是什么？怎么开启？**
期望答案：`final boolean` 字段，`true` 为访问序、`false`（默认）为插入序；只能通过 `LinkedHashMap(int, float, boolean)` 三参构造器设定，拷贝构造器固定 `false`。访问序下 `get`/`put` 已有 key/`compute`/`merge`/`replace` 都会把节点移到尾部。

**Q3：手写一个 LRU？**
期望答案：`extends LinkedHashMap`，构造器 `super(cap, 0.75f, true)`，覆写 `removeEldestEntry` 返回 `size() > MAX`。原理是 `putVal` 末尾 `afterNodeInsertion(true)` → `removeEldestEntry(head)` → `removeNode(head)`。O(1) 因为查找走哈希、移尾与摘头都是常数次指针操作。白板版见 5.5。

**Q4：为什么访问序下遍历时 get 会抛 CME？containsKey 会吗？**
期望答案：`get` 命中后 `afterNodeAccess` 移动节点并 `++modCount`，迭代器 `nextNode` 检测到 `modCount != expectedModCount` 抛 CME；Javadoc 把访问序下的 `get` 定义为结构性修改。`containsKey` 不调钩子，不会。边界：get 已在尾部的节点不移动、不改 `modCount`，不抛。

**Q5：put 一个已存在的 key 算不算访问？**
期望答案：算。`putVal` 的 `e != null` 分支无条件调 `afterNodeAccess`，与 `onlyIfAbsent` 无关，所以 `putIfAbsent` 命中也算访问。插入序模式下这个调用是空操作，重新 put 不改变位置。

**Q6：LinkedHashSet 怎么保序？能有访问序的 Set 吗？**
期望答案：`LinkedHashSet` 的构造器全部委托 `HashSet(int, float, boolean dummy)` 包私有构造器，后者 `new LinkedHashMap<>(initialCapacity, loadFactor)`，元素做 key、共享 `PRESENT` 做 value。因为走的是两参构造器，`accessOrder` 固定 `false`，**没有访问序 Set**。

**Q7：LinkedHashMap 扩容时要重排链表吗？**
期望答案：不用。`resize()` 只按 `hash & oldCap` 拆桶内 `next` 链，不读写 `before/after`，不调任何钩子；`TreeNode#split` 同理。顺序在扩容前后一致，扩容代价与 HashMap 相同。

**Q8：树化会破坏双向链表吗？**
期望答案：不会。`TreeNode` 直接继承 `LinkedHashMap.Entry`，`treeifyBin` 用 `replacementTreeNode` 创建树节点时 LinkedHashMap 覆写为 `new TreeNode + transferLinks(q, t)`，把 `before/after` 原样搬过去；退化用 `replacementNode` 同样处理。

**Q9：putFirst / putLast 是什么？访问序下位置能保住吗？**
期望答案：JDK 21 SequencedMap 的方法，LinkedHashMap 用一个 `transient int putMode` 标志（`PUT_FIRST/PUT_LAST`）复用 `put`：新 key 在 `linkNodeAtEnd` 决定挂头/挂尾，已有 key 在 `afterNodeAccess` 的对应分支移头/移尾，`finally` 复位。它们不算访问，但在访问序模式下只是「此刻」的位置，之后任何一次 `get` 都会按访问序移尾。

**Q10：firstEntry() 返回的是 Map 里的真实节点吗？**
期望答案：不是。LinkedHashMap 没覆写 `firstEntry/lastEntry/poll*`，走 `SequencedMap` 默认实现：经迭代器取元素并拷贝成不可变的 `NullableKeyValueHolder`，`setValue` 抛 `UnsupportedOperationException`；`pollFirstEntry` 通过 `iterator.remove` 删除，O(1) 且不算访问。`entrySet()` 迭代器返回的才是活节点。

**Q11：LRU / LFU / FIFO 的区别？LRU 的缺陷是什么？**
期望答案：FIFO 淘汰最早插入、不看访问；LRU 淘汰最久未访问、依赖时间局部性；LFU 淘汰频率最低、依赖频率局部性但需要衰减。LRU 的缺陷是偶发批量扫描会冲掉热点（缓存污染），LFU 更抗污染。Redis 的 LRU/LFU 都是采样近似（24 bit 字段），不是精确链表。

**Q12：LinkedHashMap 序列化后顺序还在吗？clone 会触发淘汰吗？**
期望答案：在。`internalWriteEntries` 沿链表写 key/value，`readObject` 按写入顺序 `putVal` 重建链表，`accessOrder` 标 `@serial` 一起保存。`clone()` 与拷贝构造器、反序列化都传 `evict=false`，不触发 `removeEldestEntry`，超限不会自愈。

---

## 11. 参考资料

- Oracle JDK 21 API · LinkedHashMap：<https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/LinkedHashMap.html>
- Oracle JDK 21 API · SequencedMap：<https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/SequencedMap.html>
- Oracle JDK 21 API · Collections.synchronizedMap：<https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/Collections.html#synchronizedMap(java.util.Map)>
- Oracle JDK 8 API · LinkedHashMap：<https://docs.oracle.com/javase/8/docs/api/java/util/LinkedHashMap.html>
- JEP 431：Sequenced Collections（JDK 21）：<https://openjdk.org/jeps/431>
- LeetCode 146. LRU Cache：<https://leetcode.cn/problems/lru-cache/>
- Caffeine（W-TinyLFU 本地缓存）：<https://github.com/ben-manes/caffeine>
- 本机源码：Corretto 21.0.6 `lib/src.zip`（`java.base/java/util/LinkedHashMap.java`、`HashMap.java`、`HashSet.java`、`LinkedHashSet.java`、`SequencedMap.java`、`Collections.java`、`jdk/internal/util/NullableKeyValueHolder.java`）；JDK 8u202 `src.zip`（`java/util/LinkedHashMap.java`、`HashMap.java`）；Corretto 11.0.24 与 OpenJDK 23.0.2 用于版本比对
- 本文源码锚点：`LinkedHashMap.Entry`、`LinkedHashMap#head/#tail/#accessOrder`、`LinkedHashMap#linkNodeAtEnd` / `#transferLinks`、`LinkedHashMap#newNode` / `#replacementNode` / `#newTreeNode` / `#replacementTreeNode`、`LinkedHashMap#afterNodeAccess` / `#afterNodeInsertion` / `#afterNodeRemoval`、`LinkedHashMap#putMode`（`PUT_NORM/PUT_FIRST/PUT_LAST`）、`LinkedHashMap#putFirst` / `#putLast`、`LinkedHashMap#removeEldestEntry`、`LinkedHashMap#get` / `#getOrDefault` / `#containsValue`、`LinkedHashMap#clear` / `#reinitialize`、`LinkedHashMap#internalWriteEntries`、`LinkedHashMap#LinkedHashIterator`（`#nextNode` / `#remove`）、`LinkedHashMap#LinkedKeySet` / `#LinkedValues` / `#LinkedEntrySet`、`LinkedHashMap#forEach` / `#replaceAll`、`LinkedHashMap#newLinkedHashMap`、`LinkedHashMap#reversed` / `#ReversedLinkedHashMapView`、`HashMap#putVal` / `#putMapEntries` / `#removeNode` / `#replace` / `#computeIfAbsent` / `#computeIfPresent` / `#compute` / `#merge`、`HashMap#resize` / `#treeifyBin` / `#clear` / `#writeObject` / `#readObject` / `#clone` / `#containsKey`、`HashMap.TreeNode`、`SequencedMap#firstEntry` / `#lastEntry` / `#pollFirstEntry` / `#pollLastEntry`、`HashSet(int, float, boolean)` / `HashSet#add`、`LinkedHashSet` 四个构造器、`Collections.SynchronizedMap#get`、`jdk.internal.util.NullableKeyValueHolder#setValue`
- 兄弟专题：[HashMap 源码深度](hashmap-source-deep-dive.md)（putVal/resize/树化）、[Set 家族与去重](set-family-and-dedup.md)（LinkedHashSet API）、[集合框架全景](collection-framework-overview.md)（Sequenced Collections 总览）、[TreeMap 红黑树与排序体系](treemap-and-comparison.md)、[迭代器与 fail-fast](iterator-fail-fast-and-spliterator.md)、[集合的线程安全](thread-safe-collections-selection.md)、[并发容器与阻塞队列](../concurrency/concurrent-collections.md)、[Redis 常见面试题总结 §4](../../../redis/summary.md)、[JDK 标准库中的设计模式巡礼](../../../design-patterns/patterns-in-jdk.md)（模板方法：三个钩子就是 HashMap 留给子类的模板方法）

---

## 附：一页速记

**结构**
1. LinkedHashMap = HashMap 的 table + 一条无哨兵双向链表；`Entry extends HashMap.Node` 多 `before/after`，`head` 最老、`tail` 最新。
2. `TreeNode` 也继承 `LinkedHashMap.Entry`，树化/退化用 `transferLinks` 搬链表，顺序不变。
3. LinkedHashSet = HashSet + 两参 `LinkedHashMap`（`accessOrder=false`），元素做 key、`PRESENT` 做 value；没有访问序 Set。

**三个钩子（JDK 8 起不变）**
4. `afterNodeAccess`：`putVal` 命中已有 key、`replace`、`compute*`、`merge` 调用；`LinkedHashMap#get/getOrDefault` 自己调。
5. `afterNodeInsertion(evict)`：新 key 插入后调用；`evict=true` 才可能 `removeEldestEntry(head)`，每次最多淘汰一个；构造器/clone/反序列化传 `false`。
6. `afterNodeRemoval`：只在 `removeNode` 调用；`clear()` 与 `resize()` 都不调钩子，扩容不重排链表。

**顺序语义**
7. 访问序下 `get` 是结构性修改（移动 + `++modCount`）→ 遍历中 `get` 抛 CME；`containsKey` 不算访问；get 尾节点不移动不抛。
8. `forEach` 的 `modCount` 只在循环后比对：遍历中 `get` 会截断或乱序，最后才抛。
9. 插入序 + `removeEldestEntry` = FIFO；访问序 + `removeEldestEntry` = LRU；都是 O(1)。

**LRU 与代价**
10. 两行 LRU：`super(cap, 0.75f, true)` + `return size() > MAX`；初始容量 ≥ ⌈N/0.75⌉+1 避免扩容；容量 0 会立刻淘汰刚插入的节点。
11. 并发 LRU 别用 `synchronizedMap`（get 抢锁、迭代手动同步）→ Caffeine / Guava；LRU 怕批量扫描污染，LFU 抗污染。
12. 每条目 +8 B（压缩指针）/ +16 B（非压缩），节点 32 B → 40 B；迭代 O(size) 优于 HashMap 的 O(capacity)；序列化按链表顺序写、`accessOrder` 保存。

**JDK 21**
13. `putFirst/putLast` 靠 `transient int putMode` 复用 `put`；不算访问，访问序下会被后续 `get` 覆盖。
14. `firstEntry/lastEntry/poll*` 走 `SequencedMap` 默认实现，返回不可变拷贝 `NullableKeyValueHolder`；`reversed()` 是视图不是拷贝，`reversed().reversed() == this`。

**一句话**
> LinkedHashMap 的全部魔法就是 HashMap 留下的三个空方法：知道它们在 `putVal`/`removeNode` 的哪一行被调用、哪一行没有（`clear`、`resize`、`containsKey`），就知道它的顺序从哪来、CME 从哪来、LRU 为什么是 O(1)。

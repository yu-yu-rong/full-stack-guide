# TreeMap 红黑树与排序体系：Comparable/Comparator、范围视图、TimSort 契约

> 一句话概括：TreeMap/TreeSet 把「有序」从「排一次」变成「随时都有」——代价是所有判等与定位都交给 `compareTo`/`compare`，
> 于是比较器的契约成了整套排序体系的地基：它一致，`floorKey`/`subMap`/TimSort 都可靠；它不一致，Map 不再是 Map，排序会抛「Comparison method violates its general contract!」。
> 本文从红黑树的五条性质讲到 `fixAfterInsertion`/`fixAfterDeletion` 的旋转，再讲视图语义、JDK 21 SequencedMap 落地与比较器契约的翻车现场。

预计阅读时间：大约 110 分钟

所属主题：[Java 集合常见面试题总结](summary.md)

**版本基线**：以 JDK 21（LTS）源码为主基线，本机核验路径 `corretto-21.0.6/lib/src.zip`（内部 `java.base/java/util/…`）；JDK 8 是集合实现的分水岭，JDK 7/8 的行为差异单独注明（核验自 `jdk1.8.0_202/src.zip`）；JDK 9+ 特性注明引入版本（JDK 11 取 `corretto-11.0.24`、JDK 23 取 `openjdk-23.0.2` 交叉对照）；JDK 25 为当前最新 LTS（2025-09 发布）。文中源码锚点写成 `类名#方法名`，示例代码均在 JDK 21.0.6（Corretto，`java Demo.java` 单文件运行）下编译运行通过，个别示例同时标注了 JDK 8u202 的运行结果。无法核实的内容明确标注「未核实」。

---

## 0. 阅读路线

| 读者 | 建议阅读 | 关注点 |
| --- | --- | --- |
| 初级（1 年内） | 1.1、2.1、3.1~3.2、4.1、6.1、7.1、7.3 | TreeMap 是什么、put/get 怎么走、Comparable 与 Comparator 区别、为什么 BigDecimal 会「丢键」 |
| 中级（1~3 年） | 全部，重点 2.2~2.4、4.2~4.3、5、6.2、7.2、7.4~7.5 | 插入/删除的旋转修复、范围视图语义、SequencedMap 落地、TimSort 契约异常的来源与修复 |
| 高级（3 年+） | 1.2~1.3、2.5~2.6、3.3~3.4、4.4、7.5、8.5 | 红黑树 vs AVL 的取舍、O(n) 建树、不一致比较器破坏树结构的排查、失效场景清单 |
| 选型/架构 | 1.2~1.3、6.3、8、9 | TreeMap vs HashMap vs ConcurrentSkipListMap、多次范围查询 vs 一次性排序、什么时候不该用 TreeMap |

目录：

1. 红黑树：五条性质、与 AVL 的对比、JDK 为什么选它
2. TreeMap 结构与源码走读：put / get / remove / 旋转与修复
3. 相等性由 compareTo 决定：与 equals 不一致的翻车现场
4. SortedMap 与 NavigableMap：范围查询与视图语义
5. JDK 21 SequencedMap 在 TreeMap/TreeSet 上的落地
6. TreeSet：TreeMap 的 Set 外壳
7. Comparable 与 Comparator：契约、组合器、稳定性与 TimSort
8. 性能与选型：什么时候用 TreeMap，什么时候别用
9. 高频追问集
10. 参考资料

---

## 1. 红黑树：五条性质、与 AVL 的对比、JDK 为什么选它

### 1.1 五条性质与 TreeMap.Entry 的 color 字段

**结论**：红黑树是一棵「每个节点带一位颜色、对颜色分布做约束」的二叉搜索树，约束的目的是把最长路径限制在最短路径的两倍以内，于是查找、插入、删除都是 O(log n)。TreeMap 的节点就是 `TreeMap.Entry`，颜色用 `boolean` 表示，`RED = false`、`BLACK = true`。

```java
// TreeMap.java（JDK 21）第 2401~2415 行
private static final boolean RED   = false;
private static final boolean BLACK = true;

static final class Entry<K,V> implements Map.Entry<K,V> {
    K key;
    V value;
    Entry<K,V> left;
    Entry<K,V> right;
    Entry<K,V> parent;
    boolean color = BLACK;          // 新节点默认 BLACK，fixAfterInsertion 第一步再置 RED
    ...
}
```

五条性质（CLRS 口径，JDK 实现没有哨兵 nil 节点，而是把 `null` 视为黑色，见 `TreeMap#colorOf`：`p == null ? BLACK : p.color`）：

| # | 性质 | TreeMap 中的体现 |
| --- | --- | --- |
| 1 | 每个节点非红即黑 | `Entry.color` 一个布尔值 |
| 2 | 根节点是黑 | `fixAfterInsertion` 末尾强制 `root.color = BLACK` |
| 3 | 每个叶子（NIL）是黑 | `colorOf(null) == BLACK`，没有真实 nil 节点 |
| 4 | 红节点的两个子节点都是黑（不能有连续两个红节点） | `fixAfterInsertion` 的循环条件 `x.parent.color == RED` 就是在修复这条 |
| 5 | 任一节点到其所有后代叶子的路径上黑节点数相同（黑高 bh 相同） | 插入用「变色 + 旋转」保持；删除用 `fixAfterDeletion` 补「双重黑」 |

下面是一棵 11 个节点的合法红黑树（这正是 `buildFromSorted` 从有序序列 1..11 建出来的形状，见 2.5 节实测），黑高 bh = 3：

```mermaid
flowchart TD
    classDef black fill:#2b2b2b,stroke:#000,color:#fff
    classDef red fill:#d32f2f,stroke:#000,color:#fff
    N6["6 (B)"]:::black --> N3["3 (B)"]:::black
    N6 --> N9["9 (B)"]:::black
    N3 --> N1["1 (B)"]:::black
    N3 --> N4["4 (B)"]:::black
    N9 --> N7["7 (B)"]:::black
    N9 --> N10["10 (B)"]:::black
    N1 --> N2["2 (R)"]:::red
    N4 --> N5["5 (R)"]:::red
    N7 --> N8["8 (R)"]:::red
    N10 --> N11["11 (R)"]:::red
```

图中未画出的空子树（NIL）按性质 3 视为黑色。任取一条根到叶的路径，比如 6 → 3 → 1 → 2(R) → NIL，黑节点数 = 3（6、3、1），与 6 → 9 → 10 → 11(R) → NIL 的 3（6、9、10）相同；没有两个相邻红节点；根为黑。

**树高上限的推导思路**：从节点 x 往下走到叶子，至少一半的节点是黑的（性质 4），所以 bh(x) ≥ h(x)/2；另一方面以 x 为根的子树至少含 2^bh(x) − 1 个内部节点（黑高为 bh 的最「瘦」树是全黑的满树）。两式合起来：n ≥ 2^(h/2) − 1，即 **h ≤ 2·log₂(n+1)**。n = 11 时上限 ≈ 7.17，上图高度 4；100 万个节点上限约 40，理想（完全平衡）约 20。

**边界**：红黑树只保证「近似平衡」，不保证最短高度。2.5 节的实测会看到：按升序插入 1..7 得到高度 4、根为 2，而 `buildFromSorted` 直接建出高度 3、根为 4 的满树。两者都合法，但形状不同——面试里「TreeMap 一定是一棵平衡二叉树」要改成「近似平衡，高度不超过 2·log₂(n+1)」。

### 1.2 与 AVL 的对比

| 维度 | 红黑树（TreeMap） | AVL 树 |
| --- | --- | --- |
| 平衡条件 | 颜色约束：无相邻红节点 + 黑高相等，等价于「最长路径 ≤ 2 × 最短路径」 | 严格：左右子树高度差 ≤ 1 |
| 最坏高度 | 2·log₂(n+1) | 约 1.44·log₂(n) |
| 查找 | O(log n)，常数略大 | O(log n)，更矮更快 |
| 插入 | 最多 2 次旋转，变色可能沿路径向上 O(log n) | 最多 2 次旋转（单旋/双旋） |
| 删除 | 最多 3 次旋转，其余靠变色向上 | 可能需要沿路径回溯 O(log n) 次旋转 |
| 适合 | 插入/删除/查找混合、写多读少的通用有序容器 | 一次建树后以查找为主、几乎不删的数据 |

**追问：为什么 JDK 选红黑树不是 AVL？** TreeMap 是通用有序容器，Josh Bloch 与 Doug Lea 的实现直接改编自 CLRS（类注释第 42~43 行「Algorithms are adaptations of those in Cormen, Leiserson, and Rivest」），选红黑树的核心原因是**删除的旋转次数有常数上界**：AVL 删除可能一路回溯旋转到根，红黑树最多 3 次旋转就终止，其余用「变色」传播，而变色只是写一个布尔字段。读多写少的场景 AVL 更矮，但 TreeMap 面向的是增删查混合的通用场景，红黑树的总维护成本更低。同一个权衡也出现在 HashMap 的树化桶里（`HashMap.TreeNode` 同样是红黑树，见 [HashMap 源码深度](hashmap-source-deep-dive.md)）。

### 1.3 实测：高度到底有多高

用反射打印 `TreeMap.root`（需要 `--add-opens java.base/java.util=ALL-UNNAMED`，见 2.5 节的 `TreeShapeDemo`），JDK 21.0.6 下的两组数据：

| 场景 | n | 实测高度 | 2·log₂(n+1) | log₂(n)（理想） |
| --- | --- | --- | --- | --- |
| `Random(42)` 随机插入 10 万个 int | 99,998（有重复） | 20 | ≈ 33.2 | ≈ 16.6 |
| 升序插入 1..7 | 7 | 4 | ≈ 6.0 | ≈ 2.8 |

随机数据下高度只比理想值高 3 层左右，离 2·log₂(n+1) 的上限还很远；这就是红黑树「近似平衡足够用」的实证。

---

## 2. TreeMap 结构与源码走读

### 2.1 字段与 compare：ClassCastException 从哪来

```java
// TreeMap.java（JDK 21）第 123~146 行
public class TreeMap<K,V> extends AbstractMap<K,V>
    implements NavigableMap<K,V>, Cloneable, java.io.Serializable {
    private final Comparator<? super K> comparator;   // null 表示自然排序
    private transient Entry<K,V> root;
    private transient int size = 0;
    private transient int modCount = 0;               // fail-fast 用，见迭代器专题

    // 第 1603~1606 行：整棵树唯一的比较入口
    @SuppressWarnings("unchecked")
    final int compare(Object k1, Object k2) {
        return comparator==null ? ((Comparable<? super K>)k1).compareTo((K)k2)
            : comparator.compare((K)k1, (K)k2);
    }
}
```

**机制**：`compare` 只有这两条路——有 `Comparator` 就用它，否则把第一个参数**强转**为 `Comparable`。两件事由此而来：

- 泛型 `K` 没有任何 `extends Comparable<K>` 约束，所以放一个没实现 `Comparable` 的 key 进自然排序的 TreeMap，编译期不报错，第一次 `put` 时在 `compare(key, key)` 处抛 `ClassCastException`；放一个类型不对的 key（比如往 `TreeMap<Integer,String>` 里塞字符串，需用原始类型绕过编译器）则在 `String.compareTo` 内部抛 `ClassCastException`（见下方 `NullKeyDemo` 输出）。
- `null` key 在自然排序下走的是同一个强转：`((Comparable) null).compareTo(...)` → `NullPointerException`。有 `Comparator` 时 `null` 交给比较器决定——`Comparator.nullsFirst`/`nullsLast` 包装过的比较器允许 `null`（6.3 节实测）。

```java
// NullKeyDemo.java（节选）—— JDK 21.0.6 运行通过
TreeMap<Integer, String> natural = new TreeMap<>();
natural.put(null, "x");                                   // 自然排序：第一个 put 就炸
natural.put(1, "one");
natural.get(null);                                        // getEntry 的 requireNonNull
natural.containsKey(null);
((TreeMap) natural).put("str", "x");                      // 原始类型绕过编译器 → CCE
```

```text
natural.put(null, "x") -> java.lang.NullPointerException: Cannot invoke "java.lang.Comparable.compareTo(Object)" because "k1" is null
natural.get(null) -> java.lang.NullPointerException
natural.containsKey(null) -> java.lang.NullPointerException
raw.put("str", "x") -> java.lang.ClassCastException: class java.lang.Integer cannot be cast to class java.lang.String
```

### 2.2 put 走读：定位 → 挂节点 → fixAfterInsertion

**结论**：`put` 是一次 O(log n) 的 BST 查找（命中则覆盖 value，不改结构），未命中则挂上新节点并调用 `fixAfterInsertion` 做至多两次旋转。

```mermaid
flowchart TD
    S["put(key, value)"] --> R{"root == null ?"}
    R -- "是" --> C["addEntryToEmptyMap：<br/>compare(key, key) 做 type/null 检查<br/>root = new Entry(key, value, null)，size = 1"]
    R -- "否" --> L["从 root 开始：cmp = compare(key, t.key)"]
    L --> D{"cmp 结果与子树"}
    D -- "cmp < 0 且 t.left != null" --> L
    D -- "cmp > 0 且 t.right != null" --> L
    D -- "cmp == 0" --> OV["t.value = value（replaceOld 或旧值为 null）<br/>返回旧值，不修改结构"]
    D -- "对应子树为 null" --> NE["addEntry：new Entry 挂到 parent 左/右<br/>fixAfterInsertion(e)，size++，modCount++"]
```

```java
// TreeMap.java（JDK 21）第 817~865 行，put(key, value, true) 是公开 put 的真身；putIfAbsent 传 false
private V put(K key, V value, boolean replaceOld) {
    Entry<K,V> t = root;
    if (t == null) {
        addEntryToEmptyMap(key, value);          // compare(key, key); root = new Entry<>(key, value, null)
        return null;
    }
    int cmp;
    Entry<K,V> parent;
    Comparator<? super K> cpr = comparator;
    if (cpr != null) {                            // 路径 A：显式比较器
        do {
            parent = t;
            cmp = cpr.compare(key, t.key);
            if (cmp < 0)      t = t.left;
            else if (cmp > 0) t = t.right;
            else {
                V oldValue = t.value;
                if (replaceOld || oldValue == null) t.value = value;
                return oldValue;
            }
        } while (t != null);
    } else {                                      // 路径 B：自然排序，先挡 null
        Objects.requireNonNull(key);
        Comparable<? super K> k = (Comparable<? super K>) key;
        do { /* 同上，用 k.compareTo(t.key) */ } while (t != null);
    }
    addEntry(key, value, parent, cmp < 0);        // new Entry + fixAfterInsertion + size++/modCount++
    return null;
}
```

两个值得记住的细节：

1. **空树的第一个 `put` 要调 `compare(key, key)`**（`addEntryToEmptyMap`，第 811 行），源码注释写明是「type (and possibly null) check」——不是为了比较，而是让不合法的 key 在第一次插入时就失败，而不是等到第二次插入才暴露。
2. **`put` 命中已有 key 时只改 `value`，不新建节点、不改结构、不增加 `modCount`**——这正是 TreeMap 类注释里「merely changing the value associated with an existing key is not a structural modification」的源码依据，迭代中 `put` 已存在的 key 不会触发 fail-fast（机制见 [迭代器与 fail-fast](iterator-fail-fast-and-spliterator.md)）。

**fixAfterInsertion 的三组情形**（第 2611~2650 行）：

```mermaid
flowchart TD
    A["x.color = RED"] --> B{"x == root 或 parent(x) 为黑？"}
    B -- "是" --> Z["root.color = BLACK，结束（父黑：无需调整）"]
    B -- "否（父红，违反性质 4）" --> C{"叔叔节点 y 的颜色"}
    C -- "红" --> D["父、叔置黑，祖父置红<br/>x = 祖父，回到 B（叔红：变色向上递归）"]
    C -- "黑" --> E{"x 是内侧子节点？<br/>（父为左子时 x 为右子）"}
    E -- "是" --> F["x = parent(x)，rotateLeft(x)<br/>转成外侧情形"]
    E -- "否" --> G["parent 置黑，祖父置红<br/>rotateRight(祖父)（镜像情形对称）"]
    F --> G
    G --> Z
```

| 情形 | 触发条件 | 处理 | 是否继续向上 |
| --- | --- | --- | --- |
| 父黑 | `parent.color == BLACK` | 循环不进入，新节点留红 | 否 |
| 叔红 | 父红、叔叔红 | 父、叔变黑，祖父变红，`x = 祖父` | 是（可能一路递归到根） |
| 叔黑 + 内侧 | 父红、叔黑、x 与父「方向相反」 | 对父旋转一次，转成外侧情形 | 否 |
| 叔黑 + 外侧 | 父红、叔黑、x 与父同侧 | 父黑、祖父红，对祖父旋转一次 | 否 |

```java
// TreeMap.java（JDK 21）第 2611~2650 行（左半边；右半边完全对称）
private void fixAfterInsertion(Entry<K,V> x) {
    x.color = RED;
    while (x != null && x != root && x.parent.color == RED) {
        if (parentOf(x) == leftOf(parentOf(parentOf(x)))) {      // 父是祖父的左子
            Entry<K,V> y = rightOf(parentOf(parentOf(x)));       // 叔叔
            if (colorOf(y) == RED) {                             // Case 2：叔红 → 变色上移
                setColor(parentOf(x), BLACK);
                setColor(y, BLACK);
                setColor(parentOf(parentOf(x)), RED);
                x = parentOf(parentOf(x));
            } else {                                             // Case 3：叔黑
                if (x == rightOf(parentOf(x))) {                 //   内侧 → 先转外侧
                    x = parentOf(x);
                    rotateLeft(x);
                }
                setColor(parentOf(x), BLACK);
                setColor(parentOf(parentOf(x)), RED);
                rotateRight(parentOf(parentOf(x)));              //   外侧 → 对祖父右旋，结束
            }
        } else { /* 镜像 */ }
    }
    root.color = BLACK;
}
```

### 2.3 get / containsKey / remove 的查找：一条 O(log n) 的循环

```java
// TreeMap.java（JDK 21）第 376~394 行
final Entry<K,V> getEntry(Object key) {
    if (comparator != null)
        return getEntryUsingComparator(key);        // 拆开是为了性能：热路径少一次分支
    Objects.requireNonNull(key);                    // JDK 8 写法是 if (key == null) throw new NullPointerException()
    Comparable<? super K> k = (Comparable<? super K>) key;
    Entry<K,V> p = root;
    while (p != null) {
        int cmp = k.compareTo(p.key);
        if (cmp < 0)       p = p.left;
        else if (cmp > 0)  p = p.right;
        else               return p;                // compare == 0 就是「找到」
    }
    return null;
}
```

除 `containsValue`（沿 `successor` 遍历全树，第 260~265 行）外，所有「按键」操作——`containsKey`、`get`、`remove`、`replace`——都走 `getEntry` 或它的比较器版本 `getEntryUsingComparator`（第 402~419 行）。**全过程中没有任何一处调用 `equals`/`hashCode`**——第 3 节的全部推论都源于此。

### 2.4 remove / deleteEntry：successor 与 fixAfterDeletion

**结论**：删除比插入复杂，因为摘掉一个黑节点会让经过它的路径黑高减一（「双重黑」），需要向兄弟「借」黑或把缺陷向上推。

```mermaid
flowchart TD
    A["deleteEntry(p)"] --> B{"p 有两个子节点？"}
    B -- "是" --> C["s = successor(p)（右子树最左节点）<br/>把 s 的 key/value 复制进 p，p = s"]
    B -- "否" --> D["replacement = p.left ?? p.right"]
    C --> D
    D --> E{"replacement != null ?"}
    E -- "是" --> F["replacement 接替 p 的位置<br/>若 p 原为黑：fixAfterDeletion(replacement)"]
    E -- "否" --> G{"p 是 root？"}
    G -- "是" --> H["root = null"]
    G -- "否（叶子）" --> I["若 p 为黑：fixAfterDeletion(p)<br/>再从 parent 上摘掉 p"]
```

```java
// TreeMap.java（JDK 21）第 2655~2670 行
private void deleteEntry(Entry<K,V> p) {
    modCount++;
    size--;
    if (p.left != null && p.right != null) {        // 两个孩子：用后继顶替，真正被摘掉的是后继
        Entry<K,V> s = successor(p);
        p.key = s.key;
        p.value = s.value;
        p = s;
    }
    Entry<K,V> replacement = (p.left != null ? p.left : p.right);   // 最多一个孩子
    ...
}
```

`fixAfterDeletion`（第 2704~2764 行）以 `x` 为「缺一个黑」的位置，看兄弟 `sib` 的颜色与兄弟孩子的颜色分四种情形，源码里就是「三次 if」：

| 情形 | 条件 | 处理 | 效果 |
| --- | --- | --- | --- |
| a. 兄弟红 | `colorOf(sib) == RED` | 兄弟黑、父红，对父旋转，`sib = 新兄弟（必黑）` | 转成情形 b/c/d |
| b. 兄弟黑、两子皆黑 | `leftOf(sib)` 与 `rightOf(sib)` 都黑 | 兄弟红，`x = parent(x)` | 缺陷上推一层，继续循环 |
| c. 兄弟黑、远端子黑、近端子红 | `rightOf(sib)` 黑 | 近端子黑、兄弟红，对兄弟旋转，`sib = 新兄弟` | 转成情形 d |
| d. 兄弟黑、远端子红 | 其余 | `sib` 染成父色、父黑、远端子黑，对父旋转，`x = root` | 终止 |

**rotateLeft / rotateRight 图解**（第 2575~2608 行，注释只写了「From CLR」）：旋转只改 6 个指针，不改中序顺序。

```mermaid
flowchart LR
    subgraph before["rotateLeft(p) 之前"]
        G1["parent(p)"] --> P1["p"]
        P1 --> A1["p.left"]
        P1 --> R1["r = p.right"]
        R1 --> M1["mid = r.left"]
        R1 --> C1["r.right"]
    end
    subgraph after["rotateLeft(p) 之后"]
        G2["parent(p)"] --> R2["r"]
        R2 --> P2["p"]
        R2 --> C2["r.right"]
        P2 --> A2["p.left"]
        P2 --> M2["mid 改挂为 p.right"]
    end
    before -->|"r.left.parent = p；r.parent = p.parent（p 原为 root 则 root = r）；r.left = p；p.parent = r"| after
```

`rotateRight` 完全镜像。`rotateLeft` 被调用的时机只有两处：插入的内侧情形（对父）、外侧情形（对祖父）；删除的情形 a 与 d（对父）。所以「一次插入最多两次旋转、一次删除最多三次旋转」是可以从源码直接数出来的。

**实践/追问：TreeMap 的迭代器为什么可以 O(1) 平均步进？** `successor(t)`（第 2502~2519 行）：有右子树就找右子树最左节点；否则沿父指针向上，直到当前节点是父节点的左孩子。整棵树一次中序遍历每个节点的指针访问总量是 O(n)，均摊每步 O(1)，而且不需要栈或递归。`PrivateEntryIterator#nextEntry` 就是 `next = successor(e)`（第 2046~2055 行）。

### 2.5 buildFromSorted：O(n) 线性建树

**结论**：从一个**已经有序且比较器相同**的来源构造 TreeMap/TreeSet，不会逐个 `put`（n log n），而是用「中位数当根、递归建左右子树」的算法一次性建出一棵完全平衡的红黑树，并只在「最后一个不满层」染红。

```java
// TreeMap.java（JDK 21）第 2858~2865、2926~2945、2957~2959 行
private void buildFromSorted(int size, Iterator<?> it, ObjectInputStream str, V defaultVal) {
    this.size = size;
    root = buildFromSorted(0, 0, size-1, computeRedLevel(size), it, str, defaultVal);
}
private final Entry<K,V> buildFromSorted(int level, int lo, int hi, int redLevel, ...) {
    if (hi < lo) return null;
    int mid = (lo + hi) >>> 1;                       // 无符号防溢出的 (lo + hi) / 2
    Entry<K,V> left = (lo < mid) ? buildFromSorted(level+1, lo, mid-1, ...) : null;
    ...                                              // 从迭代器/流里按顺序取第 mid 个 entry
    Entry<K,V> middle = new Entry<>(key, value, null);
    if (level == redLevel) middle.color = RED;       // 只有「最后一个非满层」是红
    ...
}
private static int computeRedLevel(int size) {
    return 31 - Integer.numberOfLeadingZeros(size + 1);   // = floor(log2(size + 1))
}
```

哪些入口会走这条路（JDK 21 源码）：

| 入口 | 源码锚点 | 条件 |
| --- | --- | --- |
| `new TreeMap<>(SortedMap)` / `putAll(SortedMap)` | `TreeMap#putAll` 第 348~362 行 | 目标为空且两边 `comparator()` 相等（`Objects.equals`） |
| `new TreeSet<>(SortedSet)` / `addAll(SortedSet)` | `TreeSet#addAll` 第 302~314 行 → `TreeMap#addAllForTreeSet` 第 2820 行 | 同上，且底层是 `TreeMap` |
| `TreeMap#clone` | 第 941~964 行 | 用 `entrySet().iterator()` 重建 |
| 反序列化 `readObject` / `TreeSet#readObject` → `readTreeSet` | 第 2814 行 | 流里按 key 序写入 |

实测对比（`TreeShapeDemo`，JDK 21.0.6）：逐个 `put` 升序 1..7 得到高度 4、根为 2 的树；`new TreeSet<>(sortedSet)` 走 `buildFromSorted` 得到高度 3、根为 4 的满树（即 1.1 节那张图去掉红色叶子前的形状）。

**边界**：`buildFromSorted` **信任**输入有序且比较器相同，不做校验。如果传入的 `SortedSet` 实现本身坏了（比如比较器不一致），建出来的就是一棵不满足 BST 性质的「坏树」，之后所有查询都不可靠——这是一致性问题的又一处放大器。

### 2.6 JDK 8 → JDK 21 的实现差异

| 点 | JDK 8（1.8.0_202） | JDK 21（21.0.6） |
| --- | --- | --- |
| `put` | 单体方法 `put(K,V)`（第 535~586 行），命中时 `return t.setValue(value)` | 拆成 `put(K,V,boolean replaceOld)` + `addEntry` + `addEntryToEmptyMap`，`putIfAbsent` 复用同一套查找（JDK 11 仍是单体，第 533 行起） |
| `getEntry` 的 null 检查 | `if (key == null) throw new NullPointerException()` | `Objects.requireNonNull(key)` |
| `put` 命中时的覆盖条件 | 无条件覆盖 | `replaceOld \|\| oldValue == null`，服务于 `putIfAbsent` |
| `computeIfAbsent`/`compute` | 默认实现（基于 `get`+`put`） | 覆写并在映射函数后比对 `modCount`，检测到函数内修改 map 则抛 `ConcurrentModificationException`（`callMappingFunctionWithCheck`，best-effort） |
| `putFirst`/`putLast` | 不存在 | 显式覆写，固定抛 `UnsupportedOperationException`（`@since 21`） |
| `Spliterator` | 1.8 引入（late-binding、fail-fast） | 同，无变化 |

算法主体（`fixAfterInsertion`/`fixAfterDeletion`/`buildFromSorted`）从 JDK 8 到 JDK 21 一行未变；面试里说「TreeMap 的红黑树实现从 JDK 8 起就是现在这样」是准确的。

---

## 3. 相等性由 compareTo 决定：与 equals 不一致的翻车现场

### 3.1 结论与 Javadoc 依据

**结论**：TreeMap/TreeSet 用 `compare(key, other) == 0` 判定「同一个键」，`equals`/`hashCode` 完全不参与。于是两个 `equals` 为 false 但 `compareTo` 为 0 的对象，在 TreeMap 里是**同一个键**（后者覆盖前者），在 HashMap 里是**两个键**。

TreeMap 类注释原文（第 45~56 行）：

> Note that the ordering maintained by a tree map, like any sorted map, and whether or not an explicit comparator is provided, must be *consistent with equals* if this sorted map is to correctly implement the `Map` interface. ... This is so because the `Map` interface is defined in terms of the `equals` operation, but a sorted map performs all key comparisons using its `compareTo` (or `compare`) method, so two keys that are deemed equal by this method are, from the standpoint of the sorted map, equal. The behavior of a sorted map *is* well-defined even if its ordering is inconsistent with equals; it just fails to obey the general contract of the `Map` interface.

### 3.2 可运行反例：BigDecimal("1.0") 与 BigDecimal("1.00")

这是 `Comparable` 类注释亲自点名的例子（第 65~73 行：「One exception is java.math.BigDecimal, whose natural ordering equates BigDecimal objects with equal numerical values and different representations (such as 4.0 and 4.00)」），也是《Effective Java》（第 3 版）第 14 条「考虑实现 Comparable」讨论的典型。

```java
// CompareVsEqualsDemo.java —— JDK 21.0.6 运行通过
BigDecimal a = new BigDecimal("1.0"), b = new BigDecimal("1.00");
Map<BigDecimal, String> hashMap = new HashMap<>();
hashMap.put(a, "A"); hashMap.put(b, "B");                     // 哈希系：按 equals 判等
Set<BigDecimal> treeSet = new TreeSet<>();
TreeMap<BigDecimal, String> treeMap = new TreeMap<>();
treeMap.put(a, "A"); treeMap.put(b, "B");                     // 有序系：B 覆盖 A

// 修复：让比较器与 equals 一致（先比 unscaledValue，再比 scale）
Comparator<BigDecimal> consistentWithEquals =
        Comparator.comparing(BigDecimal::unscaledValue).thenComparingInt(BigDecimal::scale);
TreeSet<BigDecimal> fixed = new TreeSet<>(consistentWithEquals);
fixed.add(a); fixed.add(b);                                   // 两个都留下
```

运行输出：

```text
a.equals(b) = false, a.compareTo(b) = 0
HashMap size = 2
treeSet.add(a) = true
treeSet.add(b) = false, TreeSet size = 1
TreeMap size = 1, get(1.00) = B, containsKey(1.000) = true
fixed size = 2 = [1.0, 1.00]
```

### 3.3 修复原则

| 方案 | 做法 | 适用 |
| --- | --- | --- |
| 接受「数值相等即同一键」 | 保持 `BigDecimal` 自然序，但在 API/文档里写明该 TreeMap 以 `compareTo` 判等 | 业务语义本就是「同金额视为同键」（如按金额聚合） |
| 比较器与 equals 一致 | `Comparator.comparing(X::unscaledValue).thenComparingInt(X::scale)`，或 `Comparator.comparing(X::id)` 提取唯一键 | 需要同时保留 1.0 与 1.00 两个条目 |
| 键对象本身改成一致 | 修改 `compareTo`：`compareTo == 0` 当且仅当 `equals`；或用不可变的「规范形」作 key（如先 `stripTrailingZeros()`） | 你拥有 key 类型 |

Comparable 的 Javadoc 用词值得背下来（第 50 行、第 126~127 行）：类级说「**strongly recommended (though not required)** that natural orderings be consistent with equals」，方法级 `@apiNote` 说「It is strongly recommended, but *not* strictly required that `(x.compareTo(y)==0) == (x.equals(y))`」；违反时应注明「Note: this class has a natural ordering that is inconsistent with equals.」。Comparator 的用词更松一点（第 137~138 行）：「It is generally the case, but *not* strictly required」。而 SortedMap/SortedSet 则**要求**一致——上面 TreeMap 类注释的「must be consistent with equals」。

### 3.4 更隐蔽的坑：键「失踪」与树结构被破坏

**边界**：TreeMap 不缓存 hash，也不重新排序。下面三种情况都会让原本能查到的键「失踪」，而且**不抛异常**：

| 场景 | 机制 | 现象 |
| --- | --- | --- |
| 可变 key 插入后改了参与比较的字段 | 节点还挂在旧位置，`getEntry` 按新值走另一条路径 | `containsKey` 为 false，`remove` 删不掉，`size` 却算着它 |
| 比较器依赖外部可变状态（如依赖配置、时间） | 同上 | 时好时坏，典型「偶现」 |
| 比较器自身违反契约（非反对称/非传递） | 树的 BST 性质不再成立 | 排序会抛 IAE（7.5 节），TreeMap 则静默出错 |

**实践/排查**：遇到「TreeMap 里明明有却 get 不到」，先确认 key 是否不可变、`compareTo` 是否只依赖 final 字段；再写一个自检——把全部 key 两两比较，断言 `sgn(compare(a,b)) == -sgn(compare(b,a))` 与传递性（JDK-8058109 附带的 `exerciseComparator()` 思路）。修法几乎总是「换不可变 key」或「把可变部分排除出比较」，而不是改成 HashMap 掩盖问题。

---

## 4. SortedMap 与 NavigableMap：范围查询与视图语义

### 4.1 接口演进与 API 表

```mermaid
classDiagram
    direction LR
    class Map~K,V~ {
        <<interface>>
    }
    class SequencedMap~K,V~ {
        <<interface>>
        +reversed() SequencedMap
        +putFirst(K, V)
        +putLast(K, V)
        +firstEntry() Entry
        +lastEntry() Entry
    }
    class SortedMap~K,V~ {
        <<interface>>
        +comparator() Comparator
        +firstKey() K
        +lastKey() K
        +headMap(K) SortedMap
        +tailMap(K) SortedMap
        +subMap(K, K) SortedMap
    }
    class NavigableMap~K,V~ {
        <<interface>>
        +lowerEntry(K) Entry
        +floorEntry(K) Entry
        +ceilingEntry(K) Entry
        +higherEntry(K) Entry
        +pollFirstEntry() Entry
        +pollLastEntry() Entry
        +descendingMap() NavigableMap
        +subMap(K, boolean, K, boolean) NavigableMap
    }
    class TreeMap~K,V~
    Map <|-- SequencedMap
    SequencedMap <|-- SortedMap
    SortedMap <|-- NavigableMap
    NavigableMap <|.. TreeMap
```

| 方法 | 引入版本 | 语义 | TreeMap 实现（JDK 21 锚点） |
| --- | --- | --- | --- |
| `comparator()` | 1.2 | 返回比较器，自然排序返回 null | 字段 `comparator` |
| `firstKey()` / `lastKey()` | 1.2 | 最小/最大键；**空 map 抛 `NoSuchElementException`** | `getFirstEntry`/`getLastEntry` + `key()`（第 1635 行抛 NSEE） |
| `headMap(to)` / `tailMap(from)` / `subMap(from, to)` | 1.2 | `(-∞, to)`、`[from, +∞)`、`[from, to)`，即**左闭右开** | 委托到 boolean 版：`headMap(to, false)`、`tailMap(from, true)`、`subMap(from, true, to, false)` |
| `headMap(to, incl)` / `tailMap(from, incl)` / `subMap(from, fi, to, ti)` | 1.6 | 显式开闭区间 | `new AscendingSubMap<>(...)` |
| `lowerKey/floorKey/ceilingKey/higherKey`（及 `*Entry` 版） | 1.6 | 严格小于 / 小于等于 / 大于等于 / 严格大于 的最近键；没有返回 null | `getLowerEntry`/`getFloorEntry`/`getCeilingEntry`/`getHigherEntry` |
| `pollFirstEntry()` / `pollLastEntry()` | 1.6 | 取出并删除两端；空返回 null | `getFirstEntry` + `deleteEntry` |
| `descendingMap()` / `descendingKeySet()` | 1.6 | 降序视图 | `new DescendingSubMap<>(this, true, null, true, true, null, true)`，结果缓存在 `descendingMap` 字段 |
| `firstEntry()` / `lastEntry()` | 1.6 | 两端映射的**不可变快照**（`SimpleImmutableEntry`）；空返回 null | `exportEntry(...)` |

### 4.2 范围查询：四个导航方法与复杂度

| probe（查询键） | `lowerKey`（<） | `floorKey`（≤） | `ceilingKey`（≥） | `higherKey`（>） |
| --- | --- | --- | --- | --- |
| 5（map 中存在） | 3 | **5** | **5** | 7 |
| 6（不存在） | 5 | 5 | 7 | 7 |
| 0（比全部小） | null | null | 1 | 1 |
| 10（比全部大） | 9 | 9 | null | null |

（map = {1, 3, 5, 7, 9}，JDK 21.0.6 `NavigableDemo` 实测。）

**机制**：`getCeilingEntry(key)`（第 427~449 行）从 root 向下走：`cmp < 0` 时若有左子就往左，否则当前节点就是答案；`cmp > 0` 时若有右子往右，否则沿 `parent` 向上直到「当前节点是父节点的左孩子」，那个父节点就是答案；`cmp == 0` 直接返回。`getLowerEntry`/`getFloorEntry`/`getHigherEntry` 是同一段逻辑的镜像。

**复杂度**：单点导航 O(log n)；`subMap(a, b)` 构建视图本身 O(log n)（只定位两个边界 entry，不复制数据），迭代 k 个元素 O(log n + k)。

### 4.3 视图语义：backed view，改一处动全局

**结论**：`headMap`/`tailMap`/`subMap`/`descendingMap` 返回的是**底层 TreeMap 的视图**（`NavigableSubMap`），不是拷贝：通过视图写入会影响全 map，全 map 的修改也实时反映到视图；越界写入抛 `IllegalArgumentException("key out of range")`，越界读取/删除则**静默**返回 null/false。

```java
// NavigableDemo.java（节选）—— JDK 21.0.6 运行通过
TreeMap<Integer, String> m = new TreeMap<>(Map.of(1, "a", 3, "c", 5, "e", 7, "g", 9, "i"));
SortedMap<Integer, String> sub = m.subMap(3, 7);                 // [3, 7)
sub.put(4, "d");          // 全 map 变为 {1,3,4,5,7,9}
sub.remove(3);            // 全 map 变为 {1,4,5,7,9}
m.put(6, "f");            // sub 变为 {4,5,6}，视图实时可见
sub.put(8, "h");          // IllegalArgumentException: key out of range
new TreeMap<Integer,String>().firstKey();     // NoSuchElementException
new TreeMap<Integer,String>().firstEntry();   // null
```

| 操作 | 子 map 上的行为 | 源码锚点 |
| --- | --- | --- |
| `put`/`putIfAbsent`/`merge` | 越界抛 `IllegalArgumentException("key out of range")` | `NavigableSubMap#put` 第 1828~1832 行 |
| `compute`/`computeIfAbsent` | 越界时**先执行函数**，函数返回 null 则静默返回 null，否则抛 IAE（为与旧版默认实现兼容） | 第 1846~1864 行 |
| `get`/`remove`/`containsKey` | 越界返回 null / null / false | 第 1870~1876 行 |
| `size()` | 全范围视图返回 `m.size()`；否则**遍历计数并按 modCount 缓存**（O(k)） | `EntrySetView#size` 第 1978~1991 行 |
| `firstKey()` | 子范围为空抛 NSEE（与全 map 一致） | `NavigableSubMap#firstKey` 第 1910 行 |

**ascending / descending 的实现**：`NavigableSubMap` 用两个端点三元组 `(fromStart, lo, loInclusive)`、`(toEnd, hi, hiInclusive)` 描述范围，所有「绝对」操作（`absLowest`/`absCeiling`/...）都先判 `tooLow`/`tooHigh`（第 1701~1721 行），再委托给底层 TreeMap 的导航方法。`AscendingSubMap`（第 2197 行）的 `subCeiling = absCeiling`；`DescendingSubMap`（第 2281 行）则**反转语义**：`subCeiling = absFloor`、`subHigher = absLower`，迭代从 `absHighest()` 用 `predecessor` 往回走。`descendingMap()` 之所以能缓存，是因为它就是「覆盖全范围的 DescendingSubMap」（`fromStart = toEnd = true`）。

**边界/代价**：视图不是线程安全的，也不加锁；全 map 被结构性修改后，视图上正在进行的迭代会 fail-fast（`expectedModCount` 与 `m.modCount` 比对）。`firstEntry`/`ceilingEntry` 等返回的是 `SimpleImmutableEntry` 快照，`setValue` 抛 `UnsupportedOperationException`（类注释第 98~100 行，实测确认）。

### 4.4 实践/追问：什么时候用 `subMap` 而不是自己过滤

- 分页/滑窗取「第 500~600 名」：`subMap` + 迭代是 O(log n + k)，比 `entrySet().stream().filter(...)` 的 O(n) 划算得多；
- 需要把子范围交给别人**修改**（例如「只允许改 3~7 这段」的受限写入）：视图天然越界抛异常，是一个廉价的护栏；
- 需要脱离原 map 独立生命周期：用 `new TreeMap<>(sub)` 拷贝，并注意它走 `putAll` → 因 `sub` 是 `SortedMap` 且比较器相同，会触发 `buildFromSorted` 的 O(n) 建树。

---

## 5. JDK 21 SequencedMap 在 TreeMap/TreeSet 上的落地

**结论**：JDK 21 通过 JEP 431 引入 `SequencedCollection`/`SequencedSet`/`SequencedMap`，并把 `SortedMap` 改为 `extends SequencedMap`、`SortedSet` 改为 `extends SequencedSet`（JDK 21 源码 `SortedMap.java` 第 113 行、`SortedSet.java` 第 108 行）。于是 **TreeMap 和 TreeSet 自动成为 SequencedMap/SequencedSet**（实测 `SequencedMap.class.isAssignableFrom(TreeMap.class)` 与 `SequencedSet.class.isAssignableFrom(TreeSet.class)` 均为 true），但「序」是比较顺序，不是插入顺序，所以「显式定位」类方法全部抛 `UnsupportedOperationException`。接口总览见 [集合框架全景](collection-framework-overview.md)，这里只讲 TreeMap/TreeSet 的实现。

| SequencedMap/SortedMap 方法 | TreeMap 上的实现（JDK 21） | 空表行为 |
| --- | --- | --- |
| `firstEntry()` / `lastEntry()` | 既有 NavigableMap 方法（`@since 1.6`），返回 `SimpleImmutableEntry` 快照 | 返回 null |
| `pollFirstEntry()` / `pollLastEntry()` | `getFirstEntry`/`getLastEntry` + `deleteEntry` | 返回 null |
| `reversed()` | TreeMap 不覆写，走 `NavigableMap#reversed()` 默认实现 `return this.descendingMap()`（第 445~447 行）；`descendingMap()` 返回缓存的 `DescendingSubMap`。实测 `m.reversed() == m.descendingMap()` 为 **true** | 空 map 也返回非 null 的视图 |
| `putFirst(k, v)` / `putLast(k, v)` | TreeMap **显式覆写**（第 320~334 行，`@since 21`），方法体只有 `throw new UnsupportedOperationException()` | 同样抛 UOE |
| `firstKey()` / `lastKey()` | SortedMap 1.2 方法 | 抛 `NoSuchElementException` |

| SequencedSet/NavigableSet 方法 | TreeSet 上的实现（JDK 21） | 空集行为 |
| --- | --- | --- |
| `getFirst()` / `getLast()` | `SortedSet` 默认：`first()` / `last()` → `m.firstKey()` / `m.lastKey()` | 抛 `NoSuchElementException` |
| `removeFirst()` / `removeLast()` | `NavigableSet` 默认：`isEmpty()` 抛 NSEE，否则 `pollFirst()` / `pollLast()` | 抛 `NoSuchElementException` |
| `pollFirst()` / `pollLast()` | `m.pollFirstEntry()` 取 key（`@since 1.6`） | 返回 null |
| `reversed()` | `NavigableSet` 默认：`descendingSet()` → `new TreeSet<>(m.descendingMap())`（每次新建一个 TreeSet 包装降序视图） | — |
| `addFirst(e)` / `addLast(e)` | TreeSet **显式覆写**（第 475~489 行，`@since 21`）抛 UOE | 同样抛 UOE |

实测（`NavigableDemo`，JDK 21.0.6）：

```text
m.reversed() == m.descendingMap() : true
m.reversed().firstKey() = 9, m.reversed() lastKey = 1
m.putFirst(0, "z") -> java.lang.UnsupportedOperationException
m.firstEntry().setValue("x") -> java.lang.UnsupportedOperationException
TreeSet is SequencedSet : true, getFirst/getLast = 4/7
s.reversed() class = TreeSet, s.reversed().getFirst() = 7
s.addFirst(0) -> java.lang.UnsupportedOperationException
empty.pollFirst() = null / empty.removeFirst() -> NoSuchElementException / empty.getFirst() -> NoSuchElementException
```

**边界/追问：`pollFirstEntry` 与 `removeFirst`/`firstKey` 到底谁抛异常？** 规则是「Navigable 系的 `poll*` 返回 null，`Sorted`/`Sequenced` 系的 `first*`/`last*`/`remove*` 抛 `NoSuchElementException`」。`firstEntry()` 是 NavigableMap 的方法所以返回 null，`firstKey()` 是 SortedMap 的方法所以抛异常——这是面试常考的一组对照。

---

## 6. TreeSet：TreeMap 的 Set 外壳

### 6.1 结构与 add/contains/remove

```java
// TreeSet.java（JDK 21）第 96~105、237~239、258~260、279~281 行
public class TreeSet<E> extends AbstractSet<E>
    implements NavigableSet<E>, Cloneable, java.io.Serializable {
    private transient NavigableMap<E,Object> m;              // 外壳包着 NavigableMap
    private static final Object PRESENT = new Object();      // 所有元素共用的哑值

    public boolean contains(Object o) { return m.containsKey(o); }
    public boolean add(E e)           { return m.put(e, PRESENT)==null; }  // 之前不存在（旧值为 null）才算加入成功
    public boolean remove(Object o)   { return m.remove(o)==PRESENT; }     // 用 == 比较哑值
}
```

**结论**：TreeSet 没有自己的存储，去重依据就是 TreeMap 的 `compare == 0`——所以第 3 节的所有结论对 TreeSet 原样成立（BigDecimal 的例子已经在 3.2 演示过）。`add` 返回值的判据是「`put` 的返回值是否为 null」，而不是 `size` 是否变化；`remove` 则用 `== PRESENT` 判断确实删掉了一个映射。[Set 家族与去重](set-family-and-dedup.md) 只引用本节，不重复展开。

### 6.2 NavigableSet API

| 方法 | 引入 | 语义 | 实现锚点 |
| --- | --- | --- | --- |
| `iterator()` | 1.2 | 升序迭代 | `m.navigableKeySet().iterator()` |
| `descendingIterator()` / `descendingSet()` | 1.6 | 降序迭代 / 降序视图 | `m.descendingKeySet().iterator()` / `new TreeSet<>(m.descendingMap())` |
| `subSet(from, to)` / `headSet(to)` / `tailSet(from)` | 1.2 | `[from, to)`、`(-∞, to)`、`[from, +∞)` | 委托 boolean 版 |
| `subSet(from, fi, to, ti)` / `headSet(to, incl)` / `tailSet(from, incl)` | 1.6 | 显式开闭 | `new TreeSet<>(m.subMap(...))` 等 |
| `lower` / `floor` / `ceiling` / `higher` | 1.6 | 同 NavigableMap 的 `*Key` | `m.lowerKey(e)` 等 |
| `pollFirst()` / `pollLast()` | 1.6 | 取出并删除，空返回 null | `m.pollFirstEntry()` 取 key |
| `first()` / `last()` | 1.2 | 最小/最大元素；空集抛 `NoSuchElementException` | `m.firstKey()` / `m.lastKey()` |
| `comparator()` | 1.2 | | `m.comparator()` |
| `spliterator()` | 1.8 | late-binding、fail-fast，报告 `SIZED`、`DISTINCT`、`SORTED`、`ORDERED` | `TreeMap.keySpliteratorFor(m)` |
| `getFirst`/`getLast`/`removeFirst`/`removeLast`/`reversed`/`addFirst`/`addLast` | 21 | 见第 5 节 | — |

### 6.3 null 元素与 O(n) 构造

- **null 元素**：自然排序下 `add(null)` 在 `compare(key, key)` 处抛 `NullPointerException`；用 `Comparator.nullsFirst(...)`/`nullsLast(...)` 包装过的比较器允许 null（实测 `{null=null-key, 0=zero, 1=one}`，`firstKey()` 为 null）。Javadoc 对 `add` 的 `@throws NullPointerException` 写的是「if the specified element is null and this set uses natural ordering, or its comparator does not permit null elements」——把是否允许交给了比较器。
- **`TreeSet(SortedSet s)` 走 O(n) 建树**：构造器 `this(s.comparator()); addAll(s);`（第 174~177 行），`addAll` 判断「目标为空、来源是 `SortedSet`、比较器相等、底层是 TreeMap」后调用 `map.addAllForTreeSet(set, PRESENT)` → `buildFromSorted`（2.5 节）。而 `TreeSet(Collection c)` 走逐个 `add`，O(n log n)。实测 `new TreeSet<>(sortedSet(1..7))` 直接得到根为 4 的满树。
- **迭代 O(n) 且有序**：`KeyIterator` 用 `successor` 中序遍历，遍历一次全集 O(n)，不需要排序开销；`descendingIterator` 用 `predecessor` 反向走。迭代中结构性修改触发 fail-fast，机制见 [迭代器与 fail-fast](iterator-fail-fast-and-spliterator.md)。

---

## 7. Comparable 与 Comparator：契约、组合器、稳定性与 TimSort

### 7.1 两套契约（必考）

| 维度 | `Comparable<T>` | `Comparator<T>` |
| --- | --- | --- |
| 方法 | `int compareTo(T o)`，`java.lang` | `int compare(T o1, T o2)`，`java.util`，`@FunctionalInterface` |
| 归属 | 内建在类里，自然排序（natural ordering），一个类只有一种 | 外部策略，可同时存在多种排序，可序列化（建议实现 `Serializable`） |
| 反对称 | `sgn(x.compareTo(y)) == -sgn(y.compareTo(x))`，且一方抛异常另一方也必须抛 | 同 |
| 传递性 | `x.compareTo(y) > 0 && y.compareTo(z) > 0` ⇒ `x.compareTo(z) > 0` | 同 |
| 替代性 | `x.compareTo(y) == 0` ⇒ `sgn(x.compareTo(z)) == sgn(y.compareTo(z))` | 同 |
| 与 equals 一致 | 「strongly recommended, but not strictly required」 | 「generally the case, but not strictly required」 |
| 在 SortedMap/SortedSet 里 | 必须（或至少应当）一致，否则违反 Map/Set 契约 | 同 |
| 使用方式 | `new TreeMap<>()`、`Collections.sort(list)` | `new TreeMap<>(cmp)`、`list.sort(cmp)`、`Arrays.sort(arr, cmp)` |

自然排序 vs 定制排序的写法：

```java
class Order implements Comparable<Order> {              // 自然排序：写死在类里
    final long amount; final int priority;
    public int compareTo(Order o) {
        int c = Long.compare(amount, o.amount);
        return c != 0 ? c : Integer.compare(priority, o.priority);
    }
}
Comparator<Order> byAmountDesc =                        // 定制排序：外部注入
        Comparator.comparingLong(Order::amount).reversed().thenComparingInt(Order::priority);
new TreeSet<Order>();                                   // 用自然排序
new TreeSet<>(byAmountDesc);                            // 用定制排序
```

Comparator 作为策略模式在 JDK 中的位置（Context 是 `List#sort`/`Arrays#sort`）已在 [JDK 标准库中的设计模式巡礼 §11.1](../../../design-patterns/patterns-in-jdk.md) 讲过，本文不复述；PriorityQueue 也吃同一个比较器但只保证堆顶有序，见 [Queue 与 Deque 家族](queue-deque-and-priority-queue.md)。

### 7.2 Comparator 组合器（JDK 8 起）与 reversed 的作用域

所有静态工厂与 `reversed()`/`thenComparing` 默认方法都是 `@since 1.8`（`Comparator.java` 第 188、342、360、381、402、491、512、533 行）。

```java
// ComparatorChainDemo.java —— JDK 21.0.6 运行通过
record Order(String id, long amount, int priority, String region) {}

Comparator<Order> cmp = Comparator
        .comparingLong(Order::amount).reversed()      // 只反转「金额」这一级
        .thenComparingInt(Order::priority)
        .thenComparing(Order::region);                // 金额降序 -> 优先级升序 -> 区域升序

Comparator<Order> wholeChainReversed = Comparator
        .comparingLong(Order::amount).thenComparingInt(Order::priority)
        .reversed();                                  // 整条链反转：金额升序 + 优先级降序

List<String> regions = new ArrayList<>(Arrays.asList("US", "CN", null, "EU"));   // List.of 不允许 null
regions.sort(Comparator.nullsFirst(Comparator.naturalOrder()));   // [null, CN, EU, US]
regions.sort(Comparator.nullsLast(Comparator.reverseOrder()));    // [US, EU, CN, null]

Comparator<Order> explicit = Comparator
        .comparing(Order::amount, Comparator.reverseOrder())
        .thenComparing(Order::region, Comparator.naturalOrder());   // 键比较器显式传入的写法
```

| 工厂/组合器 | 作用 | 备注 |
| --- | --- | --- |
| `comparing(f)` / `comparing(f, cmp)` / `comparingInt/Long/Double(f)` | 提取键比较；`comparingLong` 避免装箱 | 键必须 `Comparable`，或显式给出键比较器 |
| `thenComparing(f)` / `thenComparing(f, cmp)` / `thenComparing(Comparator)` | 多级排序 | 前一级比较为 0 才进入下一级 |
| `reversed()` | 反转**当前整条**比较器 | 放在链尾反转全部，放在中间只反转前面部分（高频 bug） |
| `naturalOrder()` / `reverseOrder()` | 自然序 / 其反转 | 元素必须 `Comparable` |
| `nullsFirst(cmp)` / `nullsLast(cmp)` | null 排首/尾，非 null 交给 cmp | JDK 注释：传入 `null` 比较器视为「非 null 元素彼此相等」 |
| `reverseOrder(cmp)` | `cmp.reversed()` | |

### 7.3 compareTo 溢出坑：`a.id - b.id`

```java
// OverflowDemo.java —— JDK 21.0.6 运行通过
record Item(int id, String name) {}
Item big = new Item(Integer.MAX_VALUE, "MAX"), neg = new Item(-1, "NEG");
Comparator<Item> bad  = (a, b) -> a.id() - b.id();        // 反例
Comparator<Item> good = Comparator.comparingInt(Item::id); // 正例

bad.compare(big, neg)   // -2147483648：MAX - (-1) 溢出成负数
good.compare(big, neg)  // 1
List<Item> list = new ArrayList<>(List.of(new Item(0, "zero"), neg, big));
list.sort(bad);          // [MAX, -1, 0] —— 排序结果错误
// badSet（先插 -1 再插 0）.floor(MAX) 返回 null，goodSet 返回 0
```

运行输出：

```text
bad.compare(MAX, -1)     = -2147483648   (数学上 MAX > -1 应为正数，实际溢出为负)
good.compare(MAX, -1)    = 1
sorted with a.id - b.id     : [Item[id=2147483647, name=MAX], Item[id=-1, name=NEG], Item[id=0, name=zero]]
sorted with comparingInt(id): [Item[id=-1, name=NEG], Item[id=0, name=zero], Item[id=2147483647, name=MAX]]
badSet.floor(MAX)  = null
goodSet.floor(MAX) = Item[id=0, name=zero]
```

**结论**：永远用 `Integer.compare`/`Long.compare`/`Comparator.comparingInt`，不写减法。溢出后的比较器违反反对称性，受害的不只是排序，TreeMap/TreeSet 的 `floor`/`ceiling`/`contains` 都会给出错误答案且不报错。

### 7.4 排序调用链与稳定性

```mermaid
flowchart LR
    CS["Collections.sort(list)"] -->|"list.sort(null)"| LS["List#sort（默认实现）<br/>toArray -> Arrays.sort -> 写回"]
    AL["ArrayList#sort"] -->|"Arrays.sort(elementData, 0, size, c)"| AS["Arrays.sort(T[], from, to, Comparator)"]
    LS --> AS2["Arrays.sort(Object[]) / Arrays.sort(T[], Comparator)"]
    AS -->|"c == null"| CTS["ComparableTimSort.sort"]
    AS2 -->|"c == null"| CTS
    AS2 -->|"c != null"| TS["TimSort.sort"]
    AS -->|"c != null"| TS
    CTS --> LEG{"java.util.Arrays.useLegacyMergeSort ?"}
    TS --> LEG
    LEG -- "true" --> LMS["legacyMergeSort（JDK 6 的归并排序）"]
    LEG -- "false" --> RUN["runs + 二分插入 + 归并"]
```

| 环节 | 源码锚点（JDK 21） | 说明 |
| --- | --- | --- |
| `Collections.sort(list)` | `Collections.java` 第 144~146 行：`list.sort(null)` | 自然排序走 `Comparator` 为 null 的路径 |
| `Collections.sort(list, cmp)` / `list.sort(cmp)` | `List.java` 第 507~515 行默认实现：`toArray` → `Arrays.sort(a, (Comparator) c)` → `ListIterator.set` 写回 | 非随机访问的 List 也只遍历一次 |
| `ArrayList#sort` | `ArrayList.java` 第 1802~1806 行：`Arrays.sort(elementData, 0, size, c)`，之后比对 `modCount` | 绕过 toArray，原地排 |
| `Arrays.sort(Object[])` | `Arrays.java` 第 1038~1043 行 | `c == null` 时 `sort(T[],int,int,Comparator)` 委托到这里（第 1300~1302 行） |
| `ComparableTimSort` / `TimSort` | `TimSort.java` 第 210~223 行 | JDK 7 起替代「modified mergesort」（JDK-6804124，Fix Version 7） |
| 原始类型 `int[]`/`long[]` 等 | `DualPivotQuicksort.sort` | 无稳定性概念（也没有「相等元素」可区分） |

**稳定性**：TimSort 类注释第 30~36 行自述「A stable, adaptive, iterative mergesort that requires far fewer than n lg(n) comparisons when running on partially sorted arrays ... runs O(n log n) time (worst case). In the worst case, this sort requires temporary storage space for n/2 object references」。稳定性来自归并时「相等时先取左边 run」（`mergeLo` 里 `compare(tmp[cursor1], a[cursor2]) <= 0` 取 run1）。原始类型的双轴快排不保证稳定，也不需要——两个 `int` 相等就是同一个值。

**MIN_MERGE = 32**（`TimSort.java` 第 80 行；注释说 Tim Peters 的 C 版是 64，Java 版经验值 32）：长度小于 32 的数组只跑 `countRunAndMakeAscending + binarySort`（第 219~223 行），**不走归并**——这直接解释了 7.5 节「坏比较器在小数组上侥幸通过」的现象。

**`-Djava.util.Arrays.useLegacyMergeSort=true` 在 JDK 21 还在**：`Arrays.LegacyMergeSort.userRequested` 通过 `AccessController.doPrivileged(new GetBooleanAction("java.util.Arrays.useLegacyMergeSort"))` 读取（第 988~994 行），注释「To be removed in a future release」；JDK 23.0.2 同名类仍在（第 987~992 行）。JDK 8 也在（第 1193~1197 行）。它是 JDK 7 为兼容坏比较器留的逃生门，**不是修复手段**——7.5 节实测开启后坏比较器不再抛异常，但排序结果可能是错的。

### 7.5 「Comparison method violates its general contract!」

**结论**：这个 `IllegalArgumentException` 由 TimSort 在**归并阶段**抛出，位置只有两处：`TimSort#mergeLo` 第 781~782 行（`len1 == 0`）与 `TimSort#mergeHi` 第 903~904 行（`len2 == 0`），`ComparableTimSort` 对称（第 749、871 行）。含义是「run1 已经耗尽但 run2 还有元素、且比较器还在说 run1 的下一个元素更大」——这只可能发生在比较器自相矛盾时。

```java
// TimSort.java（JDK 21）第 776~788 行
if (len1 == 1) {
    assert len2 > 0;
    System.arraycopy(a, cursor2, a, dest, len2);
    a[dest + len2] = tmp[cursor1]; //  Last elt of run 1 to end of merge
} else if (len1 == 0) {
    throw new IllegalArgumentException(
        "Comparison method violates its general contract!");
} else { ... }
```

**复现**（`TimSortContractDemo.java`，JDK 21.0.6 与 JDK 8u202 均运行通过，输出一致，仅行号不同）：

```java
Comparator<Integer> noZero = (x, y) -> (x < y) ? -1 : 1;           // 相等时两方向都返回 1：违反反对称
Comparator<Integer> tolerance = (x, y) -> Math.abs(x - y) <= 1 ? 0 : Integer.compare(x, y); // 1≈2, 2≈3, 但 1<3：违反传递
Integer[] small = randomArray(20, 10, 1);    // Random(1).nextInt(10)，可复现
Integer[] big   = randomArray(1000, 10, 1);
Arrays.sort(small, noZero);                  // 20 < MIN_MERGE：不抛，结果「看起来对」
Arrays.sort(big, noZero);                    // IllegalArgumentException
```

```text
noZero.compare(5,5) = 1, noZero.compare(5,5) again = 1
tolerance: compare(1,2)=0, compare(2,3)=0, compare(1,3)=-1
noZero     len=20  : no exception (len=20)
noZero     len=1000 : java.lang.IllegalArgumentException: Comparison method violates its general contract!
    at java.base/java.util.TimSort.mergeLo(TimSort.java:781)   ← 向上依次 mergeAt / mergeCollapse / sort
tolerance  len=5000 : java.lang.IllegalArgumentException: Comparison method violates its general contract!
    ...（同样是 mergeLo:781）
```

加上 `-Djava.util.Arrays.useLegacyMergeSort=true` 再跑：两段坏比较器都「no exception」——旧归并排序静默容忍，结果可能无序。JDK 8u202 下同样在 `TimSort.mergeLo(TimSort.java:777)` 抛出。

**版本归属（已核实）**：

| 事实 | 依据 |
| --- | --- |
| TimSort 在 **JDK 7** 替换 `Arrays.sort`/`Collections.sort` 的对象排序 | OpenJDK bug JDK-6804124「(coll) Replace "modified mergesort" in java.util.Arrays.sort with timsort」，Enhancement，Fix Version 7（Resolved In Build b70） |
| 契约检测在 JDK 7 系列就已存在 | GitHub openjdk/jdk7u `TimSort.java` 中 `mergeLo`/`mergeHi` 已含该异常，`MIN_MERGE = 32` |
| 异常的含义与 `useLegacyMergeSort` 逃生门 | OpenJDK bug JDK-8058109（Troubleshooting Guide 草稿）：「The new sort implementation may throw an IllegalArgumentException if it detects a Comparable that violates the Comparable contract. The previous implementation silently ignored such a situation.」并建议用 `exerciseComparator()` 自检 |

主会话提到的 JDK-7073575 **未能核实**（bugs.openjdk.org 对本机访问返回 403），本文不引用该编号。

**修复原则**：

1. 修比较器，不开 `useLegacyMergeSort`——那个开关只把异常换成「静默错序」；
2. 排查顺序：先找「相等元素返回非 0」和「容差/近似比较」两类反模式，再查是否用了减法（7.3 节）或依赖可变状态（3.4 节）；
3. 小数据测不出：写单测时用 ≥ 32 个元素且含大量重复（MIN_MERGE 以上才走归并），最好再用随机数据做若干轮「排完后再检查 `compare(a[i], a[i+1]) <= 0`」的自检；
4. TreeMap/TreeSet 不会抛这个异常，它们根本没有检测机制——同一个坏比较器在有序集合里表现为**静默错误**，比排序异常更危险。

---

## 8. 性能与选型

### 8.1 复杂度对照

| 操作 | TreeMap / TreeSet | HashMap / HashSet | ConcurrentSkipListMap |
| --- | --- | --- | --- |
| `get`/`containsKey` | O(log n) | 平均 O(1)，最坏 O(log n)（树化后） | 平均 O(log n) |
| `put`/`remove` | O(log n)（含至多 2/3 次旋转） | 平均 O(1) | 平均 O(log n) |
| 有序遍历 | O(n)，中序 | O(capacity)，无序 | O(n) |
| 范围查询（`subMap` 迭代 k 个） | **O(log n + k)** | 需全量过滤 O(n) | O(log n + k) |
| `floor`/`ceiling`/`first`/`last` | **O(log n)** | 不支持 | O(log n) |
| 批量从有序源构造 | O(n)（`buildFromSorted`） | O(n) | O(n)（`ConcurrentSkipListMap(SortedMap)` → `buildFromSorted`） |
| 线程安全 | 否 | 否 | 是（无锁，跳表） |

### 8.2 内存：Entry 六个字段 vs Node 四个字段 + 表槽

| | TreeMap.Entry | HashMap.Node |
| --- | --- | --- |
| 字段 | `key`、`value`、`left`、`right`、`parent`（5 个引用）+ `color`（1 个 boolean） | `hash`（int）、`key`、`value`、`next`（3 个引用） |
| 单节点估算（压缩指针，64 位） | 12（头）+ 5×4 + 1 → 对齐到 40 B | 12 + 4 + 3×4 = 28 → 对齐到 32 B |
| 额外结构 | 无 | 哈希表数组（装填因子 ≤ 0.75，压缩指针下均摊每条约 5~11 B） |

粗测（JDK 21.0.6、SerialGC、`-Xmx2g`、200 万条 `Integer→Integer`，堆占用差值法）：TreeMap ≈ 35 B/条、HashMap ≈ 36 B/条（压缩指针），**基本持平**。所以内存不是 TreeMap 的主要代价；真正的代价是每次操作的比较开销（用户态 `compareTo`/`compare`，往往比 `hashCode` 一次整数运算贵）与更差的缓存局部性（节点分散、跳转多）。

### 8.3 TreeMap 的独有价值

只有需要下面任一能力时，TreeMap/TreeSet 才比 HashMap 有优势：

- 按 key 顺序遍历（排行榜、字典序输出、增量同步时按序 diff）；
- 范围查询/区间视图（`subMap`/`headMap`/`tailMap`，滑动窗口、分页按 key 游标）；
- 最近邻查询（`floor`/`ceiling`/`lower`/`higher`：调度找「下一个时间点」、路由表最长前缀、区间拼接）；
- 两端操作（`firstEntry`/`pollLastEntry`：带优先级的队列语义且需按 key 去重）。

### 8.4 多次范围查询 vs 一次性排序：决策表

| 需求形态 | 推荐 | 理由 |
| --- | --- | --- |
| 只判重/按键取值 | `HashMap`/`HashSet` | O(1)，不要求 key 可比较 |
| 一次性按某字段排序输出 | `list.sort(comparator)`（TimSort） | O(n log n) 一次，无树维护开销；稳定性还保留了原顺序 |
| 多次范围/最近邻查询、数据持续增删 | `TreeMap`/`TreeSet` | 每次查询 O(log n + k)，避免反复排序 |
| 排序后只读、之后不再修改 | 排序数组 / 不可变列表（见 [不可变集合与工具类坑](immutable-collections-and-pitfalls.md)） | 数组连续内存、缓存友好，二分查找 O(log n) |
| 需要按插入序而非 key 序 | `LinkedHashMap`（见 [LinkedHashMap 与 LRU](linkedhashmap-and-lru.md)） | TreeMap 的序永远是比较序 |
| 并发环境需要有序 | `ConcurrentSkipListMap`（见 [并发容器与阻塞队列](../concurrency/concurrent-collections.md)） | TreeMap 非线程安全，`Collections.synchronizedSortedMap` 只是串行化包装（见 [集合的线程安全](thread-safe-collections-selection.md)） |
| 只需堆顶/Top-K，不需全序 | `PriorityQueue`（见 [Queue 与 Deque 家族](queue-deque-and-priority-queue.md)） | O(log n) 入队、O(1) 看堆顶，无范围查询能力 |

### 8.5 失效场景与排查清单

| 症状 | 根因 | 排查/修法 |
| --- | --- | --- |
| `put` 抛 `ClassCastException` | key 不是 `Comparable` 或与树中 key 不是同一可比类型（`compare` 强转） | 统一 key 类型；给 TreeMap 显式 `Comparator` |
| `put`/`get` 抛 `NullPointerException` | 自然排序下 `null` key（`compare(key,key)` 或 `getEntry` 的 `requireNonNull`） | 用 `Comparator.nullsFirst/nullsLast`，或在入口处拦截 |
| 两个「不同」对象被当成同一键 | `compareTo == 0` 但 `equals` 为 false（BigDecimal 等） | 3.3 节：比较器与 equals 一致 |
| `contains` 为 false 但 `size` 算着它 | key 插入后可变字段被修改 | 用不可变 key；`compareTo` 只依赖 final 字段 |
| 排序抛「Comparison method violates its general contract!」 | 比较器非反对称/非传递 | 7.5 节：修比较器，不用 legacy 开关 |
| `floor`/`ceiling` 结果错但不报错 | 比较器溢出（减法写法）或依赖外部状态 | 7.3 节：`Integer.compare`/`comparingInt` |
| `subMap.put` 抛「key out of range」 | 越界写入视图 | 这是设计行为；需要写就放宽范围或写全 map |
| 遍历时 `ConcurrentModificationException` | 迭代中结构性修改 | 迭代器 `remove`，或先拷贝再改（见迭代器专题） |
| 多线程下树结构损坏/死循环 | TreeMap 无同步 | `ConcurrentSkipListMap` 或 `synchronizedSortedMap` |

---

## 9. 高频追问集

**Q1：TreeMap 的底层是什么？为什么用红黑树而不用 AVL 或哈希？**
期望答案：红黑树（`TreeMap.Entry` 六个字段，`color` 用 boolean 表示 RED=false/BLACK=true）。不用哈希是因为 TreeMap 的核心价值是「有序」——按 key 遍历、范围视图、`floor`/`ceiling`，哈希表做不到；不用 AVL 是因为 AVL 删除可能回溯旋转 O(log n) 次，而红黑树插入最多 2 次、删除最多 3 次旋转，其余靠变色，更适合增删查混合的通用容器。代价是树高上限 2·log₂(n+1) 比 AVL 的 1.44·log₂ n 略高，查找常数略大。

**Q2：描述 TreeMap 的 put 流程，什么时候旋转？**
期望答案：空树先 `compare(key, key)` 做类型/null 检查再建根；否则从 root 循环比较定位（命中只覆盖 value，不改结构、不加 modCount）；未命中挂新节点并置红，`fixAfterInsertion` 三组情形：父黑不处理；叔红则父叔变黑、祖父变红、把祖父当新节点继续向上；叔黑则内侧先旋成外侧，再把父染黑祖父染红并对祖父旋转，终止。全程最多两次旋转，最后 `root.color = BLACK`。

**Q3：TreeMap 怎么判断两个 key 相等？与 HashMap 的区别？**
期望答案：只用 `compare(k1, k2) == 0`（有 Comparator 用之，否则 `compareTo`），`equals`/`hashCode` 完全不参与；HashMap 先比 hash 再 `equals`。所以 `compareTo` 为 0 但 `equals` 为 false 的两个对象（如 BigDecimal 1.0/1.00）在 TreeMap 是一个键、在 HashMap 是两个。Javadoc 要求排序「must be consistent with equals」，否则只是不满足 Map 契约但行为仍「well-defined」。

**Q4：Comparable 和 Comparator 的区别？**
期望答案：`Comparable#compareTo` 是内建自然排序，一个类一种；`Comparator#compare` 是外部策略，可同时多种、可序列化。两者契约相同：反对称（sgn 相反）、传递、`==0` 时与第三方比较结果一致；与 equals 一致是「strongly recommended」而非强制，但 SortedMap/SortedSet 要求一致。JDK 8 起 `Comparator` 有 `comparing/thenComparing/reversed/nullsFirst` 等组合器。

**Q5：compareTo 与 equals 不一致会怎样？举例。**
期望答案：TreeMap/TreeSet 会把 `compareTo == 0` 的对象当同一个键——第二个 `put` 覆盖第一个、`add` 返回 false、`containsKey` 用「另一个对象」也能查到；违反 Map/Set 的通用契约。典型例子是 `BigDecimal("1.0")` 与 `("1.00")`。修法：比较器与 equals 一致（`comparing(unscaledValue).thenComparingInt(scale)` 或提取唯一键），或业务上明确接受「数值相等即同键」并写进文档。

**Q6：「Comparison method violates its general contract!」是谁抛的、为什么、怎么修？**
期望答案：TimSort 在归并阶段抛（`mergeLo` 的 `len1 == 0`、`mergeHi` 的 `len2 == 0`），表示比较器自相矛盾（run1 已耗尽却还说它更大）。JDK 7 起用 TimSort 替换归并排序（JDK-6804124）就带了这个检测，JDK 6 之前静默容忍。`len < 32`（MIN_MERGE）不走归并所以小数组测不出。修法是修比较器（相等返回 0、不用减法、不用容差），`-Djava.util.Arrays.useLegacyMergeSort=true` 只是把异常换成静默错序，不能作为修复。

**Q7：TreeMap 和 HashMap 怎么选？**
期望答案：只判重/按 key 取值用 HashMap（O(1)）；需要有序遍历、范围视图、`floor`/`ceiling`、两端操作时用 TreeMap（O(log n)，范围查询 O(log n + k)）；一次性排序用 `list.sort`，不要为了排序建 TreeMap；内存两者每条映射同一量级，TreeMap 的真实代价是比较开销和缓存局部性。

**Q8：floorKey 与 ceilingKey 的区别？lowerKey/higherKey 呢？**
期望答案：四个都是 NavigableMap（JDK 1.6）方法：`lowerKey` 严格小于、`floorKey` 小于等于、`ceilingKey` 大于等于、`higherKey` 严格大于，都返回最接近查询键的已有键，没有则 null。对 {1,3,5,7,9} 查 5：lower=3、floor=5、ceiling=5、higher=7；查 6：lower=5、floor=5、ceiling=7、higher=7。

**Q9：subMap 返回的是视图还是拷贝？**
期望答案：视图（`NavigableSubMap`/`AscendingSubMap`），底层还是那棵树：子 map 的 `put`/`remove` 影响全 map，全 map 的修改也实时可见；越界 `put` 抛 `IllegalArgumentException("key out of range")`，越界 `get`/`remove` 静默返回 null；`size()` 对非全范围视图是遍历计数。1.2 的 `subMap(from, to)` 是 `[from, to)`，1.6 的 boolean 重载可控制开闭。

**Q10：TreeSet 怎么去重？允许 null 吗？**
期望答案：TreeSet 是 `TreeMap<E,Object>` + 共享哑值 `PRESENT`，`add` 就是 `m.put(e, PRESENT) == null`，去重依据是 `compare == 0`。自然排序下 `add(null)` 抛 NPE；`Comparator.nullsFirst/nullsLast` 包装过的比较器允许 null。`new TreeSet<>(SortedSet)` 走 `buildFromSorted` O(n) 建树。

**Q11：TreeMap 允许 null key 吗？**
期望答案：自然排序不允许（`put` 在 `compare(key, key)`、`get` 在 `getEntry` 的 `requireNonNull` 抛 NPE）；有 Comparator 时交给比较器，`nullsFirst` 包装后允许。对照：HashMap 允许一个 null key；ConcurrentHashMap 任何 null 都不允许（见并发专题）。

**Q12：JDK 21 的 SequencedMap 对 TreeMap 意味着什么？putFirst 为什么抛异常？**
期望答案：JEP 431 让 `SortedMap extends SequencedMap`、`SortedSet extends SequencedSet`，TreeMap/TreeSet 自动获得 `firstEntry/lastEntry/pollFirstEntry/pollLastEntry/reversed`；`reversed()` 就是 `descendingMap()`（同一实例）。`putFirst/putLast`（TreeMap）与 `addFirst/addLast`（TreeSet）被显式覆写为抛 `UnsupportedOperationException`——顺序由比较器决定，不允许显式定位。

**Q13：TreeMap 线程安全吗？并发有序怎么做？**
期望答案：不安全，类注释明确要求外部同步或 `Collections.synchronizedSortedMap`；并发修改还会让迭代器 fail-fast。需要并发有序用 `ConcurrentSkipListMap`（跳表，O(log n)，弱一致迭代），见并发专题。

**Q14：删除节点怎么找到替换节点？为什么删除比插入复杂？**
期望答案：两个子节点时找 `successor`（右子树最左节点），把它的 key/value 复制进被删节点，再删后继；然后至多一个孩子的节点直接用孩子顶替。复杂在「摘掉黑节点让路径黑高减一」，`fixAfterDeletion` 要看兄弟颜色与兄弟孩子颜色分四种情形借黑或上推，最多三次旋转；插入只需处理「父红」一种冲突，最多两次旋转。

---

## 10. 参考资料

- Oracle JDK 21 API · TreeMap：<https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/TreeMap.html>
- Oracle JDK 21 API · TreeSet：<https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/TreeSet.html>
- Oracle JDK 21 API · NavigableMap / SortedMap / SequencedMap：<https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/NavigableMap.html>、<https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/SortedMap.html>、<https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/SequencedMap.html>
- Oracle JDK 21 API · Comparable / Comparator：<https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/Comparable.html>、<https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/Comparator.html>
- JEP 431 · Sequenced Collections（Release 21）：<https://openjdk.org/jeps/431>
- OpenJDK bug JDK-6804124 · Replace "modified mergesort" in java.util.Arrays.sort with timsort（Fix Version 7）：<https://bugs.openjdk.org/browse/JDK-6804124>
- OpenJDK bug JDK-8058109 · Troubleshooting Guide：排序契约异常与 `useLegacyMergeSort`：<https://bugs.openjdk.org/browse/JDK-8058109>
- OpenJDK jdk7u `TimSort.java`（契约检测在 JDK 7 系列已存在的核验来源）：<https://github.com/openjdk/jdk7u/blob/master/jdk/src/share/classes/java/util/TimSort.java>
- Tim Peters · listsort.txt（TimSort 算法说明，JDK 源码注释引用）：<http://svn.python.org/projects/python/trunk/Objects/listsort.txt>
- Cormen, Leiserson, Rivest, Stein · *Introduction to Algorithms*（TreeMap 类注释注明算法改编自此书）
- 本文源码锚点（JDK 21.0.6）：`TreeMap#compare`、`TreeMap#put(K,V,boolean)`、`TreeMap#addEntry`、`TreeMap#addEntryToEmptyMap`、`TreeMap#getEntry`、`TreeMap#getEntryUsingComparator`、`TreeMap#getCeilingEntry`、`TreeMap#remove`、`TreeMap#deleteEntry`、`TreeMap#successor`、`TreeMap#predecessor`、`TreeMap#rotateLeft`、`TreeMap#rotateRight`、`TreeMap#fixAfterInsertion`、`TreeMap#fixAfterDeletion`、`TreeMap#buildFromSorted`、`TreeMap#computeRedLevel`、`TreeMap#putAll`、`TreeMap#addAllForTreeSet`、`TreeMap#descendingMap`、`TreeMap#subMap`、`TreeMap#exportEntry`、`TreeMap.NavigableSubMap#put`、`TreeMap.NavigableSubMap.EntrySetView#size`、`TreeMap.PrivateEntryIterator#nextEntry`、`TreeMap#putFirst`/`#putLast`、`TreeSet#add`、`TreeSet#remove`、`TreeSet#contains`、`TreeSet#addAll`、`TreeSet#descendingSet`、`TreeSet#addFirst`/`#addLast`、`NavigableMap#reversed`、`NavigableSet#reversed`、`SortedSet#getFirst`/`#removeFirst`、`Collections#sort`、`List#sort`、`ArrayList#sort`、`Arrays#sort`、`Arrays.LegacyMergeSort`、`TimSort#sort`、`TimSort#mergeLo`、`TimSort#mergeHi`、`ComparableTimSort#mergeLo`/`#mergeHi`、`Comparable#compareTo`（Javadoc）、`Comparator#compare`（Javadoc）
- 兄弟专题：[集合框架全景](collection-framework-overview.md)、[HashMap 源码深度](hashmap-source-deep-dive.md)（HashMap.TreeNode 的红黑树化）、[Set 家族与去重](set-family-and-dedup.md)、[Map 家族与导航](map-family-and-navigation.md)、[Queue 与 Deque 家族](queue-deque-and-priority-queue.md)、[迭代器与 fail-fast](iterator-fail-fast-and-spliterator.md)、[LinkedHashMap 与 LRU](linkedhashmap-and-lru.md)、[不可变集合与工具类坑](immutable-collections-and-pitfalls.md)、[集合的线程安全](thread-safe-collections-selection.md)、[并发容器与阻塞队列](../concurrency/concurrent-collections.md)、[JDK 标准库中的设计模式巡礼](../../../design-patterns/patterns-in-jdk.md)

---

## 附：一页速记

**红黑树与 TreeMap 源码**
1. 五条性质：节点非红即黑、根黑、叶（null）黑、红不相邻、黑高相同；JDK 用 `boolean color`（RED=false、BLACK=true），`colorOf(null) == BLACK` 代替哨兵；树高 ≤ 2·log₂(n+1)。
2. AVL 更矮但删除要回溯旋转；红黑树插入 ≤ 2 次、删除 ≤ 3 次旋转，其余靠变色——通用容器选红黑树。
3. `Entry{key,value,left,right,parent,color=BLACK}`，`compare(k1,k2)`：有 Comparator 用之，否则强转 Comparable（CCE/NPE 的来源）。
4. put：空树 `compare(key,key)` 检查 → 循环定位（命中只改 value，不加 modCount）→ 挂节点置红 → fixAfterInsertion：父黑不管 / 叔红变色上移 / 叔黑内侧转外侧再旋转。
5. remove：两子节点用 successor 顶替 → 孩子接替 → 黑节点缺失走 fixAfterDeletion（兄弟红/兄弟黑两子黑/近端红/远端红）。
6. `buildFromSorted` O(n)：中位数当根、`computeRedLevel` 决定哪层染红；入口：`TreeMap(SortedMap)`/`putAll`、`TreeSet(SortedSet)`/`addAll`、`clone`、反序列化。

**相等性与契约**
7. TreeMap/TreeSet 判等只看 `compare == 0`，`equals`/`hashCode` 不参与；BigDecimal 1.0/1.00 在 TreeSet 是一个、在 HashSet 是两个。
8. Comparable「strongly recommended」、Comparator「generally the case」与 equals 一致；SortedMap/SortedSet 则要求一致。
9. 不写 `a.id - b.id`，用 `Integer.compare`/`comparingInt`；溢出后的比较器让排序与 `floor`/`ceiling` 都静默出错。
10. `reversed()` 作用于整条链，放在链中间只反转前面部分；`nullsFirst/nullsLast` 决定能否容纳 null。

**视图、SequencedMap、TreeSet**
11. `subMap/headMap/tailMap` 是视图：写透到全 map，越界 put 抛 `IllegalArgumentException("key out of range")`，越界 get/remove 静默；1.2 版 `[from, to)`，1.6 版可控制开闭。
12. 导航方法：lower(<) / floor(≤) / ceiling(≥) / higher(>)，O(log n)；`firstKey` 空抛 NSEE、`firstEntry` 空返回 null；`*Entry` 返回不可变快照。
13. JDK 21 JEP 431：`SortedMap extends SequencedMap`，TreeMap/TreeSet 自动成为 Sequenced；`reversed()` == `descendingMap()`；`putFirst/putLast`/`addFirst/addLast` 抛 UOE。
14. TreeSet = `TreeMap<E,Object>` + `PRESENT`，`add` 即 `put(e, PRESENT) == null`；自然排序拒 null，`nullsFirst` 允许。

**排序与 TimSort**
15. `Collections.sort(list)` → `list.sort(null)` → `Arrays.sort` → `ComparableTimSort`/`TimSort`；JDK 7 起替代归并（JDK-6804124）；稳定、自适应、最坏 O(n log n)，`MIN_MERGE = 32`，小数组只做二分插入。
16. 「Comparison method violates its general contract!」来自 `TimSort#mergeLo/#mergeHi`，只在归并阶段检测；修比较器，`useLegacyMergeSort`（JDK 21 仍在）只是把异常换成静默错序。
17. 选型：判重用 HashMap；一次性排序用 `list.sort`；多次范围/最近邻查询用 TreeMap；并发有序用 ConcurrentSkipListMap；Top-K 用 PriorityQueue。

**一句话**
> TreeMap 的一切都建立在「比较器是一个全序」这个前提上——它成立，你得到 O(log n) 的有序世界；它不成立，Map 不再是 Map，排序会当众抛异常，而 TreeMap 只会沉默地给你错误答案。

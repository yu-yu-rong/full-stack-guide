# 二叉树遍历、BST 与平衡树：从 Morris 到红黑树与 B+ 树

> 一句话概括：树的面试题看似千变万化，底层只有三件事——**怎么把递归的「局部答案」拼成「全局答案」**、**怎么用有序性把 O(n) 压到 O(log n)**、以及**在内存和磁盘两种介质上，平衡到底该由谁来做**；本文沿这三条线，从四种遍历讲到 Morris、BST、AVL、红黑树与 B+ 树。

预计阅读时间：大约 65 分钟

所属主题：[数据结构与算法常见面试题总结](summary.md)

**版本基线**：JDK 21（LTS）为基线，JDK 25 为当前最新 LTS（2025-09 发布），文中核心示例在 JDK 21（Corretto 21.0.6）下以 `java Xxx.java` 单文件运行验证；TreeMap/HashMap 结论对照 JDK 21 的 `src.zip`（`java.base/java/util/TreeMap.java`、`HashMap.java`），源码锚点写成 `类名#方法名`。

---
## 0. 阅读路线

| 读者 | 建议阅读 | 关注点 |
| --- | --- | --- |
| 初级（1 年内） | 1、2.1~2.4、3.1、4.1~4.2、8 | 术语、四种遍历、BST 为什么能二分、常见结构各管什么 |
| 中级（1~3 年） | 全部，重点 2.5~2.7、3.2~3.6、4.3~4.7、5.1~5.2、6.1~6.3 | Morris、递归返回值、BST 删除与迭代器、AVL 旋转、红黑树性质 |
| 高级（3 年+） | 2.6、3.3、4.4、5.3、6.2~6.6、7.3 | 栈溢出取舍、LCA 扩展、红黑树高度证明、HashMap 树化依据、B+ 树 IO 账本 |
| 资深 / 做选型 | 5.4、6.4~6.6、7、9 | AVL vs 红黑树 vs B+ 树 vs 跳表、源码取舍、翻车清单 |

目录：

1. 树的基础与两种表示
2. 四种遍历：递归、显式栈与 Morris
3. 递归思维：返回值设计与自顶向下
4. 二叉搜索树：有序性的全部红利
5. AVL：用旋转把高度锁在 1.44log n
6. 红黑树：用颜色换更少的旋转
7. B 树与 B+ 树：为磁盘页而生
8. 其他树：一句带过与指路
9. 边界与翻车清单
10. 高频追问集
11. 参考资料

---
## 1. 树的基础与两种表示

### 1.1 术语：先说清「深度」和「高度」

**结论**：术语不难，但「深度」「高度」「层」的起点各教材不同，答题先声明口径。

本文口径：**深度从 0 起**（根深度 0），**高度按结点数计**（叶高度 1，空树 0），对应代码 `height(null) == 0`、`height(leaf) == 1`。

| 术语 | 定义 | 备注 |
| --- | --- | --- |
| 结点的度 | 孩子个数 | 二叉树为 0/1/2 |
| 树的度 | 所有结点度的最大值 | 二叉树度为 2 |
| 叶子 | 度为 0 的结点 | 终端结点 |
| 层次 | 根为第 1 层 | 层 = 深度 + 1 |
| 深度 | 根到结点的边数 | 根为 0 |
| 高度 | 结点到最远叶子的边数 + 1 | 叶为 1 |
| 路径长度 | 路径上的边数 | k 个结点长度为 k−1 |
| 森林 | 互不相交的树的集合 | 删根即得森林 |

- 高度 h 的二叉树最多 `2^h − 1` 个结点，第 i 层最多 `2^(i−1)` 个。
- 叶子数 `n0` 与度为 2 的结点数 `n2` 满足 `n0 = n2 + 1`（由边数 `n0+n1+n2−1 = n1+2n2` 推出）。

### 1.2 链式表示

**结论**：面试默认用左右孩子指针；多叉树用孩子列表。插入删除只改指针，代价是指针开销与较差的局部性。

```java
static final class TreeNode {
    int val;
    TreeNode left, right;
    TreeNode(int val) { this.val = val; }
}
static final class GeneralNode {
    int val;
    List<GeneralNode> children = new ArrayList<>();
    GeneralNode(int val) { this.val = val; }
}
```

n 个结点的二叉树有 2n 个孩子指针域、n−1 条边，因此**空指针域有 n+1 个**。Morris 正是把这些空指针临时当「回去的路」。

**边界**：链式结构不能 O(1) 取第 k 个结点，也吃不到数组的缓存局部性；形态固定的完全二叉树用数组更好。

### 1.3 数组表示：完全二叉树的下标魔法

**结论**：完全二叉树可用数组连续存储，父子下标直接算，无需指针；这是堆的实现基础。

| 编号 | 父 | 左孩子 | 右孩子 |
| --- | --- | --- | --- |
| 0-indexed | `(i−1)/2` | `2i+1` | `2i+2` |
| 1-indexed | `i/2` | `2i` | `2i+1` |

**代价**：只对完全二叉树紧凑。高度 h 的斜树要 `2^h−1` 个槽位却只放 h 个结点，空间从 O(n) 退化到 O(2^n)；动态插入的 BST 不适合数组。

父指针表示只存 `parent[]`（根为 −1），只能向上，典型用途是并查集（[进阶数据结构](advanced-data-structures.md)），森林中多个 −1 就是多个根。

### 1.4 森林与孩子兄弟表示

**结论**：任意森林都能转成一棵二叉树，规则是「**左孩子、右兄弟**」：左指针指第一个孩子，右指针指下一个兄弟。

以 `A` 的孩子 `B、C、D` 为例：`A.left=B`、`B.right=C`、`C.right=D`；`B` 的孩子继续挂在 `B.left` 的右链上。

| 原树遍历 | 转换后二叉树 |
| --- | --- |
| 先根（根 → 子树） | 先序 |
| 后根（子树 → 根） | 中序 |

原因：先根先访问根再下到第一个孩子，对应「根 → 左」；后根处理完孩子才访问根，对应「左 → 根」。

**边界**：兄弟顺序保存在右链里；但「取第 k 个孩子」要沿右链扫描，频繁做这种操作时孩子数组更好。

---
## 2. 四种遍历：递归、显式栈与 Morris

### 2.1 递归三序

**结论**：三序的差别只是「访问根」放在哪个位置；时间 O(n)，空间 O(h)。

```java
// O(n) 时间，O(h) 空间
static void preorder(TreeNode r, List<Integer> out) {
    if (r == null) return;
    out.add(r.val);                 // 根
    preorder(r.left, out);          // 左
    preorder(r.right, out);         // 右
}
static void inorder(TreeNode r, List<Integer> out) {
    if (r == null) return;
    inorder(r.left, out);           // 左
    out.add(r.val);                 // 根
    inorder(r.right, out);          // 右
}
static void postorder(TreeNode r, List<Integer> out) {
    if (r == null) return;
    postorder(r.left, out);         // 左
    postorder(r.right, out);        // 右
    out.add(r.val);                 // 根
}
```

```mermaid
flowchart TD
    A["1"] -->|L| B["2"]
    A -->|R| C["3"]
    B -->|L| D["4"]
    B -->|R| E["5"]
    C -->|R| F["6"]
```

| 遍历 | 序列 | 记忆 |
| --- | --- | --- |
| 前序 | 1, 2, 4, 5, 3, 6 | 根最先 |
| 中序 | 4, 2, 5, 1, 3, 6 | 根在中间；BST 上即升序 |
| 后序 | 4, 5, 2, 6, 3, 1 | 根最后；先孩子后父亲 |

**边界**：平衡树 h=O(log n) 安全；BST 退化成链时 h=n，10 万结点就可能 `StackOverflowError`（见 2.6）。

### 2.2 显式栈统一模板：标记法

**结论**：用 `Frame(node, visited)`：第一次弹出时压回「访问自己」的标记，再按目标顺序压孩子；第二次弹出才输出。三序只改压栈顺序。

```java
// O(n) 时间，O(h) 空间
enum Order { PRE, IN, POST }
record Frame(TreeNode node, boolean visited) {}

static List<Integer> traverse(TreeNode root, Order order) {
    List<Integer> out = new ArrayList<>();
    Deque<Frame> stack = new ArrayDeque<>();
    if (root != null) stack.push(new Frame(root, false));
    while (!stack.isEmpty()) {
        Frame f = stack.pop();
        if (f.visited()) { out.add(f.node().val); continue; }
        switch (order) {
            case PRE -> {
                out.add(f.node().val);                 // 前序立即输出
                if (f.node().right != null) stack.push(new Frame(f.node().right, false));
                if (f.node().left != null)  stack.push(new Frame(f.node().left, false));
            }
            case IN -> {
                if (f.node().right != null) stack.push(new Frame(f.node().right, false));
                stack.push(new Frame(f.node(), true));
                if (f.node().left != null)  stack.push(new Frame(f.node().left, false));
            }
            case POST -> {
                stack.push(new Frame(f.node(), true));
                if (f.node().right != null) stack.push(new Frame(f.node().right, false));
                if (f.node().left != null)  stack.push(new Frame(f.node().left, false));
            }
        }
    }
    return out;
}
```

记忆：**想先处理谁，就后压谁**（栈后进先出）。中序要左先，就压右、访问标记、左；后序要左先，就压访问标记、右、左。

**边界**：`ArrayDeque` 不允许 `null`，不能用 null 当标记，要用 `Frame` 或哨兵；每结点进出栈两次，常数约为经典写法两倍。

### 2.3 经典迭代与后序逆序技巧

**结论**：前序「弹栈即访问，先压右再压左」；中序「一路向左压栈，弹出访问后转右」；后序可用「根→右→左，再头插逆序」。前两种直接按描述写即可，后序的逆序技巧如下：

```java
// 后序：O(n) 时间，O(h) 空间
static List<Integer> postorderIter(TreeNode root) {
    LinkedList<Integer> out = new LinkedList<>();
    if (root == null) return out;
    Deque<TreeNode> st = new ArrayDeque<>();
    st.push(root);
    while (!st.isEmpty()) {
        TreeNode n = st.pop();
        out.addFirst(n.val);            // 头插，O(1)
        if (n.left != null)  st.push(n.left);
        if (n.right != null) st.push(n.right);
    }
    return out;
}
```

**边界**：头插用 `LinkedList`（`ArrayList.add(0,x)` 每次搬数组，会退化成 O(n²)）；逆序技巧只适合「只要序列」，若后序位置要释放资源/删结点，必须用真正的后序（标记法或 `lastVisited` 单栈）。

### 2.4 层序 BFS

**结论**：队列实现，时间 O(n)，空间 O(w)，w 为最大宽度；按层处理靠进入内层前记录 `size`。

```java
// O(n) 时间，O(w) 空间
static List<List<Integer>> levelOrder(TreeNode root) {
    List<List<Integer>> ans = new ArrayList<>();
    if (root == null) return ans;
    Deque<TreeNode> q = new ArrayDeque<>();
    q.offer(root);
    while (!q.isEmpty()) {
        int size = q.size();
        List<Integer> level = new ArrayList<>(size);
        for (int i = 0; i < size; i++) {
            TreeNode n = q.poll();
            level.add(n.val);
            if (n.left != null)  q.offer(n.left);
            if (n.right != null) q.offer(n.right);
        }
        ans.add(level);
    }
    return ans;
}
```

**边界**：完全二叉树最后一层约 n/2，所以 w 最坏 O(n)；`ArrayDeque` 不允许 null，只能「有孩子才入队」；「最大宽度」要把空位编号算进去，不能只数队列长度。

### 2.5 Morris 中序：空指针变线索

**结论**：把「当前结点前驱」的右指针临时指向当前结点，就能从叶子回到祖先；中序 O(n) 时间、O(1) 额外空间，代价是**遍历期间临时改树**。

1. `cur.left == null`：访问 cur，`cur = cur.right`；
2. 否则找左子树最右结点 pred：`pred.right == null` 时建线索 `pred.right = cur` 并进入左子树；`pred.right == cur` 时拆线索、访问 cur、转向右。

```java
// O(n) 时间，O(1) 额外空间；会临时修改树
static List<Integer> morrisInorder(TreeNode root) {
    List<Integer> out = new ArrayList<>();
    TreeNode cur = root;
    while (cur != null) {
        if (cur.left == null) {
            out.add(cur.val);
            cur = cur.right;
        } else {
            TreeNode pred = cur.left;
            while (pred.right != null && pred.right != cur) pred = pred.right;
            if (pred.right == null) {          // 第一次到达：建线索
                pred.right = cur;
                cur = cur.left;
            } else {                           // 第二次到达：拆线索
                pred.right = null;
                out.add(cur.val);
                cur = cur.right;
            }
        }
    }
    return out;
}
```

对 2.1 的树（中序 4,2,5,1,3,6）：1 建 `5.right=1` → 2 建 `4.right=2` → 访问 4 → 拆 `4.right` 访问 2 → 访问 5 → 拆 `5.right` 访问 1 → 访问 3 → 访问 6。

**为什么 O(n)**：每个右指针最多建立/拆除一次，找前驱沿右链的每条边最多经过两次；嵌套 while 不等于 O(n log n)。

**边界（必答）**：遍历中树不是原样，并发读会看到环；异常或提前 return 会留下线索，后续遍历死循环；不是线程安全的；Java 的 O(1) 不含输出 `List`；前序在「建线索」时访问即可，后序要反转右链、实现复杂。生产代码用 `try/finally` 恢复，或直接用显式栈。

### 2.6 递归 vs 迭代：栈开销与溢出

**结论**：递归空间是调用栈、深度等于树高；迭代把栈搬到堆上，不受线程栈限制。Java 不优化尾递归。

| 维度 | 递归 | 显式栈 | Morris |
| --- | --- | --- | --- |
| 空间 | O(h) 调用栈 | O(h) 堆栈 | O(1) |
| 深树风险 | `StackOverflowError` | 堆够就安全 | 安全 |
| 可读性 | 最好 | 一般 | 最差 |
| 改结构 | 否 | 否 | 临时 |

JVM 线程栈默认通常在 512KB~2MB（本机 Corretto 21 aarch64 实测 `ThreadStackSize=2048`，即 2MB；`-Xss` 可改），一帧几十到上百字节，**经验上几千到几万层就可能溢出**；10 万结点的退化链递归几乎必炸。`-Xss` 只是推后阈值，不可信输入应改用显式栈。

### 2.7 由遍历序列重建

**结论**：中序提供左右子树边界，所以「前+中」「后+中」可唯一重建；「前+后」一般不行。

前序首元素是根，在中序中找到位置 k，左子树长度 `k−il` 同时切开前序：

```java
// O(n) 时间，O(n) 空间
static TreeNode build(int[] pre, int[] in) {
    Map<Integer, Integer> idx = new HashMap<>();
    for (int i = 0; i < in.length; i++) idx.put(in[i], i);
    return build(pre, 0, pre.length - 1, in, 0, in.length - 1, idx);
}
static TreeNode build(int[] pre, int pl, int pr, int[] in, int il, int ir,
                      Map<Integer, Integer> idx) {
    if (pl > pr) return null;
    int k = idx.get(pre[pl]);
    int leftSize = k - il;
    TreeNode root = new TreeNode(pre[pl]);
    root.left  = build(pre, pl + 1, pl + leftSize, in, il, k - 1, idx);
    root.right = build(pre, pl + leftSize + 1, pr, in, k + 1, ir, idx);
    return root;
}
```

后+中对称：后序最后一个是根。前+后的反例：

```text
1 只有左孩子 2：前 1,2  后 2,1
1 只有右孩子 2：前 1,2  后 2,1
```

两组序列完全相同，无法判断 2 在左还是右；中序恰好补上这个信息。

**边界**：重复值会让 Map 定位到同一下标，需要唯一 id 或「值→下标列表」；重建递归深度可能 O(n)；满二叉树等附加约束下前+后可以唯一，答题要带前提。

---
## 3. 递归思维：返回值设计与自顶向下

### 3.1 两种范式

**结论**：树形递归只有两种信息流——自顶向下带约束，自底向上收答案。先答三问：孩子给我什么？我给父亲什么？全局答案在哪更新？

| 范式 | 方向 | 典型参数/返回值 | 例子 |
| --- | --- | --- | --- |
| 自顶向下 | 父 → 子 | `lo/hi`、`target`、路径；返回 void/boolean | 验证 BST、路径总和 |
| 自底向上 | 子 → 父 | 高度、结点数、子树和；全局变量收答案 | 树高、直径、平衡判定 |
| 混合 | 双向 | 返回子树信息，参数带约束 | 验证 BST 同时返回范围、LCA |

返回值语义要统一：不要一个分支返回高度、另一个分支返回 −1 表示不平衡，调用方却把 −1 当高度用。

### 3.2 高度、直径与平衡

**结论**：高度是自底向上原型；直径要在**每个结点**用「左高+右高」更新，不能只在根算一次。求某结点的深度则相反：自顶向下带 `depth` 参数，进入孩子时 +1。

```java
// 直径：O(n) 时间，O(h) 空间；函数返回高度，同时更新全局 diameter
static int diameter = 0;
static int heightForDiameter(TreeNode root) {
    if (root == null) return 0;
    int l = heightForDiameter(root.left);
    int r = heightForDiameter(root.right);
    diameter = Math.max(diameter, l + r);
    return 1 + Math.max(l, r);
}
```

**边界**：直径可能不过根；空树按边数是 −1、按结点数是 0，先看题；对每个结点单独调 `height` 会 O(n²)；平衡判定同理，自底向上返回 −1 短路才能 O(n)。

### 3.3 最近公共祖先

**结论**：普通二叉树后序「左右各找一个」，两边都找到就是当前结点；BST 利用有序性从根往下走。

```java
// 普通二叉树：O(n) 时间，O(h) 空间；前提 p、q 都在树中
static TreeNode lca(TreeNode root, TreeNode p, TreeNode q) {
    if (root == null || root == p || root == q) return root;
    TreeNode l = lca(root.left, p, q), r = lca(root.right, p, q);
    if (l != null && r != null) return root;
    return l != null ? l : r;
}
// BST：O(h) 时间，O(1) 空间
static TreeNode lcaBst(TreeNode root, int p, int q) {
    TreeNode cur = root;
    while (cur != null) {
        if (p < cur.val && q < cur.val) cur = cur.left;
        else if (p > cur.val && q > cur.val) cur = cur.right;
        else return cur;
    }
    return null;
}
```

**边界**：p/q 可能不存在时，上面的普通写法会返回「找到的那个」而非 null，需要额外 found 标记；p 是 q 祖先时命中即返回，正确；有父指针可转成两条链表求交点；多次查询用二进制 lifting 或欧拉序+ST 表（[进阶数据结构](advanced-data-structures.md)）。

### 3.4 路径问题

**结论**：先分清「根到叶」「任意到任意」；前者自顶向下带 target，后者自底向上返回单边最大贡献。

```java
// 根到叶是否存在 target：O(n) 时间，O(h) 空间
static boolean hasPathSum(TreeNode root, int target) {
    if (root == null) return false;
    if (root.left == null && root.right == null) return target == root.val;
    return hasPathSum(root.left, target - root.val)
        || hasPathSum(root.right, target - root.val);
}
```

任意结点最大路径和的做法：后序在每个结点用 `当前值 + max(0, 左) + max(0, 右)` 更新全局答案，返回 `当前值 + max(0, 左, 右)` 给父亲。

**边界**：根到叶必须判叶子，不能在 `root==null` 比 0；有负数不能按「和已超 target」剪枝；统计路径条数用前缀和 `HashMap`（先放 `0→1`，递归后恢复）；最长路径和全局变量要重置，工程上可返回 `(单边, 全局)` 小对象。

### 3.5 序列化与反序列化

**结论**：只存值无法还原树，必须把空孩子编码进去；前序 + `#` 最简单。

```java
// O(n) 时间，O(h) 空间
static String serialize(TreeNode root) {
    StringBuilder sb = new StringBuilder();
    serialize(root, sb);
    return sb.toString();
}
static void serialize(TreeNode n, StringBuilder sb) {
    if (n == null) { sb.append("#,"); return; }
    sb.append(n.val).append(',');
    serialize(n.left, sb);
    serialize(n.right, sb);
}
static TreeNode deserialize(String data) {
    return deserialize(new ArrayDeque<>(Arrays.asList(data.split(","))));
}
static TreeNode deserialize(Deque<String> q) {
    String s = q.poll();
    if ("#".equals(s)) return null;
    TreeNode n = new TreeNode(Integer.parseInt(s));
    n.left = deserialize(q);
    n.right = deserialize(q);
    return n;
}
```

2.1 的树序列化为 `1,2,4,#,#,5,#,#,3,#,6,#,#,`。

**边界**：无 null 标记时 `1,2` 仍无法区分左右；BST 值唯一时前序本身带上下界，可 O(n) 重建；层序序列化用队列+null 占位更直观但 token 更多；递归反序列化深度=树高，不可信输入要限深/限节点数或改迭代；不要用 Java 原生反序列化处理不可信数据。

### 3.6 对称、翻转、合并

**结论**：三者都是「成对递归」，O(n) 时间、O(h) 空间，边界都在一边为空。

```java
static boolean isSymmetric(TreeNode a, TreeNode b) {
    if (a == null && b == null) return true;
    if (a == null || b == null || a.val != b.val) return false;
    return isSymmetric(a.left, b.right) && isSymmetric(a.right, b.left);
}
```

翻转：递归交换左右孩子（用临时变量暂存左孩子，再 `left = invert(right)`、`right = invert(tmp)`）；合并：一方为空返回另一方，否则值相加后递归合并左右孩子。

**边界**：翻转用前序或后序交换都对，中序会重复交换同一子树；合并会修改第一棵树，需要保留原树时先深拷贝。

### 3.7 递归翻车清单

| 现象 | 根因 | 修法 |
| --- | --- | --- |
| 多次调用结果不一致 | 全局变量未重置 | 调用前重置或封装状态 |
| 树高 O(n²) | 每结点重算 height | 后序一次返回高度，顺带更新答案 |
| 空树/单结点错 | 空树返回值约定不一 | 先定 0/−1/null 口径 |
| 路径把内部结点当终点 | 没判叶子 | `left==null && right==null` |
| 遍历错乱 | 递归中改树 | 先收集再改，或迭代 |
| `StackOverflowError` | 退化树深度 n | 显式栈、Morris、限深 |

---
## 4. 二叉搜索树：有序性的全部红利

### 4.1 定义与中序有序

**结论**：BST 满足「左子树所有值 < 根 < 右子树所有值」，因此**中序严格升序**；查找/插入/删除都是 O(h)。

随机插入平均 O(log n)，有序插入退化成链 O(n)；平衡树的价值就是把 h 变成有上界。重复值策略要先约定：`TreeMap` 把 `compare == 0` 视为同一个键并替换值。

**边界**：BST 的有序是全局约束，不是只和直接孩子比（见 4.4）。

### 4.2 查找与插入

**结论**：比当前值小往左、大往右，相等命中；插入走到空位挂结点。查找即一个 while 循环，迭代写法 O(h) 时间、O(1) 空间。

```java
// 插入：O(h) 时间，O(1) 空间；重复值忽略
static TreeNode insert(TreeNode root, int key) {
    if (root == null) return new TreeNode(key);
    TreeNode cur = root;
    while (true) {
        if (key == cur.val) return root;
        if (key < cur.val) {
            if (cur.left == null) { cur.left = new TreeNode(key); return root; }
            cur = cur.left;
        } else {
            if (cur.right == null) { cur.right = new TreeNode(key); return root; }
            cur = cur.right;
        }
    }
}
```

`TreeMap#put`（第 568 行）转调私有 `put(K,V,boolean)`（第 817 行）：有 Comparator 走 `compare`，否则走 `compareTo`；`cmp == 0` 替换值；否则 `addEntry`（第 799 行）挂结点并 `fixAfterInsertion`（第 2611 行）。

**边界**：`TreeMap` 用 `compare == 0` 判等而非 `equals`。`new TreeMap<>(Comparator.comparingInt((Integer x) -> Math.abs(x)))` 下，`put(-1,"a")`、`put(1,"b")` 后 `size()==1`、`keySet()` 只有 −1、`get(1)` 返回 `"b"`——键的唯一性被比较器改写。

### 4.3 删除：两孩子用中序后继

**结论**：叶子直接删；一个孩子用孩子顶替；两个孩子用**中序后继**（右子树最小）替换值，再删后继。后继无左孩子，问题降级为「0/1 个孩子」。

```java
// 删除：O(h) 时间，O(h) 空间（递归栈）
static TreeNode delete(TreeNode root, int key) {
    if (root == null) return null;
    if (key < root.val) root.left = delete(root.left, key);
    else if (key > root.val) root.right = delete(root.right, key);
    else {
        if (root.left == null)  return root.right;
        if (root.right == null) return root.left;
        TreeNode succ = root.right;
        while (succ.left != null) succ = succ.left;   // 后继无左孩子
        root.val = succ.val;
        root.right = delete(root.right, succ.val);
    }
    return root;
}
```

`TreeMap#deleteEntry`（第 2655 行）复制后继的 key/value 到当前结点（第 2661~2666 行），再把 p 指向后继删除，最后 `fixAfterDeletion`（第 2704 行）。复制而非摘链，是因为 `Entry` 可能被迭代器/外部引用持有。

**边界**：前驱（左子树最大）对称且同样正确；删根要更新 root；`TreeMap` 中旧 Entry 在删除后会显示后继的 key；普通 BST 删除后可能退化。

### 4.4 验证 BST：传上下界

**结论**：每个结点必须落在祖先传下来的开区间 `(lo, hi)`；只比父亲会漏掉跨层违规。

反例：根 5，右孩子 6，6 的左孩子 4——局部 4<6 合法，但 4 在根的右子树却小于 5。

```java
// O(n) 时间，O(h) 空间；严格升序
static boolean isValidBst(TreeNode root) { return valid(root, null, null); }
static boolean valid(TreeNode n, Integer lo, Integer hi) {
    if (n == null) return true;
    if ((lo != null && n.val <= lo) || (hi != null && n.val >= hi)) return false;
    return valid(n.left, lo, n.val) && valid(n.right, n.val, hi);
}
```

**边界**：不要用 `Integer.MIN_VALUE/MAX_VALUE` 当无边界哨兵，结点值相等会误判；用 `null` 或 `long`。允许重复时把 `<=`/`>=` 改一侧并说明重复放哪；中序「非降」不等于严格升序；合法 BST 不一定平衡。

### 4.5 第 k 小

**结论**：中序第 k 个即答案，O(h+k) 时间、O(h) 空间；实现就是 4.7 的迭代器加一个计数器，第 k 次 `pop` 时返回。频繁查询可给结点维护子树规模，O(h) 定位。

带子树规模：`k` 与 `size(left)+1` 比较，相等取当前，小于走左，大于 `k -= size(left)+1` 走右；插入/删除沿途更新 size。

**边界**：k 从 1 还是 0 开始；越界返回/抛异常；重复值影响定义；数据流频繁插入删除时用堆（[heap-and-top-k.md](heap-and-top-k.md)）或顺序统计平衡树。

### 4.6 范围查询

**结论**：中序 + 剪枝：值 < low 只走右，> high 只走左，落在区间内才输出并递归两边；O(h+k)。

**边界**：`low > high` 要显式校验；开闭区间统一。`TreeMap#subMap/floorKey/ceilingKey` 是同一逻辑的工程封装，先 O(h) 定位再 O(k) 后继遍历。

### 4.7 BST 迭代器

**结论**：维护左链栈：初始化压根及所有左孩子；`next()` 弹出、访问，再把右子树的左链压栈。均摊 O(1) 时间、O(h) 空间。

```java
static final class BstIterator {
    private final Deque<TreeNode> stack = new ArrayDeque<>();
    BstIterator(TreeNode root) { pushLeft(root); }
    private void pushLeft(TreeNode n) {
        while (n != null) { stack.push(n); n = n.left; }
    }
    boolean hasNext() { return !stack.isEmpty(); }
    int next() {
        TreeNode n = stack.pop();
        pushLeft(n.right);
        return n.val;
    }
}
```

**为什么均摊 O(1)**：每个结点最多压/弹一次，n 次 next 总操作 O(n)；单次最坏 O(h)。

**边界**：迭代中改树会让栈路径失效，`TreeMap` 用 `modCount` fail-fast（尽力检测，不保证并发安全）；两迭代器做 BST 两数之和，各 O(h) 空间。

---
## 5. AVL：用旋转把高度锁在 1.44log n

### 5.1 平衡因子与四种失衡

**结论**：AVL 每个结点维护 `BF = 左高 − 右高`，要求 `|BF| ≤ 1`；插入/删除后从修改点向上找第一个失衡结点，按 LL/RR/LR/RL 旋转。

| 形态 | 判定 | 操作 | 口诀 |
| --- | --- | --- | --- |
| LL | `BF(z)>1` 且 z.left 的 BF ≥ 0 | 右旋 z | 左左，右旋 |
| RR | `BF(z)<−1` 且 z.right 的 BF ≤ 0 | 左旋 z | 右右，左旋 |
| LR | `BF(z)>1` 且 z.left 的 BF < 0 | 先左旋 z.left，再右旋 z | 左右，先左后右 |
| RL | `BF(z)<−1` 且 z.right 的 BF > 0 | 先右旋 z.right，再左旋 z | 右左，先右后左 |

**边界**：BF 符号约定各书不同，代码统一即可；插入修复后祖先高度复原，**最多一次旋转操作（单旋或双旋）**；删除后子树可能变矮，要继续向上，最坏 O(log n) 次旋转。

### 5.2 旋转与插入实现

**结论**：旋转是「把一条父子边转向、保持中序」的指针操作；右旋提左孩子，左旋提右孩子，双旋是两次单旋。旋转后先更新下沉的旧根，再更新上升的新根。

```java
static final class AvlNode {
    int val, height = 1;
    AvlNode left, right;
    AvlNode(int val) { this.val = val; }
}
static int h(AvlNode n)       { return n == null ? 0 : n.height; }
static void update(AvlNode n) { n.height = 1 + Math.max(h(n.left), h(n.right)); }
static int bf(AvlNode n)      { return h(n.left) - h(n.right); }

static AvlNode rotateRight(AvlNode y) {
    AvlNode x = y.left;
    y.left = x.right;
    x.right = y;
    update(y); update(x);
    return x;
}
static AvlNode rotateLeft(AvlNode x) {
    AvlNode y = x.right;
    x.right = y.left;
    y.left = x;
    update(x); update(y);
    return y;
}
static AvlNode insert(AvlNode node, int val) {
    if (node == null) return new AvlNode(val);
    if (val < node.val)      node.left  = insert(node.left, val);
    else if (val > node.val) node.right = insert(node.right, val);
    else return node;
    update(node);
    int b = bf(node);
    if (b > 1 && val < node.left.val)  return rotateRight(node);              // LL
    if (b < -1 && val > node.right.val) return rotateLeft(node);              // RR
    if (b > 1 && val > node.left.val) {                                       // LR
        node.left = rotateLeft(node.left);
        return rotateRight(node);
    }
    if (b < -1 && val < node.right.val) {                                     // RL
        node.right = rotateRight(node.right);
        return rotateLeft(node);
    }
    return node;
}
```

插入 1..10 后中序为 1..10，树高 4。LL 是「左左过深」对 z 右旋；LR 是「左右过深」先对 y 左旋把内侧掰直，再对 z 右旋。

**边界**：`update` 顺序不能反；删除的旋转分支与插入相同，但每层都要重新 `update + rebalance`，不能像插入那样提前停。

### 5.3 高度上界：1.44log n 的来历

**结论**：高度 h 的 AVL 最少结点 `N(h)` 满足 `N(h)=N(h−1)+N(h−2)+1`，与斐波那契同阶，反解得 h ≤ 1.44log₂(n+1)。

```text
N(1)=1, N(2)=2
N(h)=N(h−1)+N(h−2)+1  →  1, 2, 4, 7, 12, 20, 33, …
N(h)=F(h+2)−1 ≈ φ^(h+2)/√5 − 1,  φ=(1+√5)/2≈1.618
n ≥ φ^(h+2)/√5 − 1  →  h ≤ log_φ(√5(n+1)) − 2 ≈ 1.4405·log₂(n+1) − 0.328
```

| n | AVL 上界 ≈1.44log₂(n+1) | 红黑树上界 2log₂(n+1) |
| --- | --- | --- |
| 10³ | ≈14.4 | ≈20 |
| 10⁶ | ≈28.7 | ≈39.8 |
| 10⁹ | ≈43.1 | ≈59.7 |

**边界**：这是最坏上界，随机数据接近 log₂n；红黑树最坏约高 39%（2/1.44），但同为 O(log n)。

### 5.4 读写代价与适用

**结论**：AVL 更矮、查找略快，但插入/删除的旋转与高度维护更频繁，删除可能一路旋到根；适合读多写少、建好后很少改的索引。与红黑树的逐项对比见 6.4，`TreeMap` 不选 AVL 的原因也在那里一并说明。

---
## 6. 红黑树：用颜色换更少的旋转

### 6.1 五条性质与 TreeMap 落地

**结论**：红黑树用颜色约束把最长路径限制在最短的两倍内，从而高度 O(log n)。

| # | 性质 | TreeMap 体现 |
| --- | --- | --- |
| 1 | 非红即黑 | `Entry.color` 一个 boolean |
| 2 | 根黑 | `fixAfterInsertion` 末尾置黑 |
| 3 | NIL 叶黑 | `colorOf(null)==BLACK` |
| 4 | 红结点的孩子都黑 | 循环条件 `x.parent.color==RED` |
| 5 | 所有根到 NIL 路径黑高相同 | 变色/旋转维护 |

```java
// TreeMap.java（JDK 21）第 2401~2415 行
private static final boolean RED = false;
private static final boolean BLACK = true;
static final class Entry<K,V> implements Map.Entry<K,V> {
    K key; V value;
    Entry<K,V> left, right, parent;
    boolean color = BLACK;     // 新结点默认黑，修复第一步再置红
}
```

**边界**：性质 3 的「叶子」是 NIL 空指针，不是业务叶子；Java 用 null 表示 NIL 并视为黑，省哨兵。

### 6.2 最长路径 ≤ 2×最短

**结论**：设黑高 bh 为根到 NIL 路径上的黑结点数（不含 NIL）。最短路径可全黑，有 bh 个结点；最长路径红黑交替且不能以红结尾，结点数不超过 2bh。故按结点数，最长 ≤ 2×最短。

由「黑高 bh 的子树至少 2^bh−1 个内部结点」得 `n ≥ 2^bh−1`，即 `bh ≤ log₂(n+1)`；树高（边数）`h ≤ 2bh−1 < 2bh`，所以 `h ≤ 2log₂(n+1)`。

**边界**：这是上界；红黑树不保证左右高度差 ≤1，随机插入通常只比理想 log₂n 高几层。

### 6.3 插入修复：三种情况

**结论**：新结点染红；父亲黑则结束；父亲红看叔叔：叔叔红就变色上移，叔叔黑就旋转+变色，旋转后循环必结束，因此**最多 2 次旋转**。

以父亲是祖父左孩子为例：

| 情况 | 条件 | 操作 |
| --- | --- | --- |
| 1 | 叔叔红 | 父、叔染黑，祖父染红，`x=祖父`，继续上移 |
| 2 | 叔叔黑，x 是内侧（右孩子） | 对父亲左旋，`x=父亲`，转情况 3 |
| 3 | 叔叔黑，x 是外侧（左孩子） | 父染黑、祖父染红，对祖父右旋，结束 |

```java
// TreeMap#fixAfterInsertion（第 2611~2650 行，压缩节选）
private void fixAfterInsertion(Entry<K,V> x) {
    x.color = RED;
    while (x != null && x != root && x.parent.color == RED) {
        if (parentOf(x) == leftOf(parentOf(parentOf(x)))) {
            Entry<K,V> y = rightOf(parentOf(parentOf(x)));   // 叔叔
            if (colorOf(y) == RED) {                          // 情况 1：变色上移
                setColor(parentOf(x), BLACK); setColor(y, BLACK);
                setColor(parentOf(parentOf(x)), RED);
                x = parentOf(parentOf(x));
            } else {
                if (x == rightOf(parentOf(x))) {              // 情况 2：掰成外侧
                    x = parentOf(x); rotateLeft(x);
                }
                setColor(parentOf(x), BLACK);                 // 情况 3：变色 + 右旋
                setColor(parentOf(parentOf(x)), RED);
                rotateRight(parentOf(parentOf(x)));
            }
        } else { /* 镜像：父是祖父右孩子，旋转方向相反 */ }
    }
    root.color = BLACK;
}
```

**边界**：情况 1 只变色但可能上移 O(log n) 层；删除修复有双黑四种情况，最多 3 次旋转 + O(log n) 变色，完整实现见 `TreeMap#fixAfterDeletion`（第 2704 行）。

### 6.4 红黑树 vs AVL

**结论**：AVL 更矮、查找略快；红黑树写入结构调整少。读多写少选 AVL，混合读写选红黑树。

| 维度 | 红黑树 | AVL |
| --- | --- | --- |
| 最坏高度 | 2log₂(n+1) | ≈1.44log₂(n+1) |
| 查找 | O(log n)，略高 | O(log n)，更矮略快 |
| 插入 | ≤2 旋转 + 变色 | ≤2 旋转 + 高度更新 |
| 删除 | ≤3 旋转 + 变色 | 最坏 O(log n) 旋转 |
| 典型 | TreeMap、HashMap 桶、Linux rbtree、std::map | 读多写少的内存索引 |

### 6.5 TreeMap 源码锚点

**结论**：插入是「迭代下降 + 父指针回溯修复」，删除是「复制后继 + 从替换点修复」。

| 阶段 | 方法（JDK 21） | 行为 |
| --- | --- | --- |
| 入口 | `TreeMap#put` 第 568 行 | 转调私有 put |
| 找位置 | 私有 `put` 第 817 行 | Comparator/Comparable 两条路径；cmp==0 替换 |
| 挂结点 | `TreeMap#addEntry` 第 799 行 | 挂到父结点，调用修复 |
| 插入修复 | `TreeMap#fixAfterInsertion` 第 2611 行 | 三情况，根置黑 |
| 旋转 | `TreeMap#rotateLeft/Right` 第 2575/2594 行 | 维护 parent 与根 |
| 删除 | `TreeMap#deleteEntry` 第 2655 行 | 两孩子复制后继 |
| 删除修复 | `TreeMap#fixAfterDeletion` 第 2704 行 | 双黑四情况 |
| 后继 | `TreeMap#successor` 第 2502 行 | 右子树最左或向上左转 |

**边界：比较器不一致**。`TreeMap` 的键相等由 `compare==0` 决定，不是 `equals`。比较器把不同键判 0 会覆盖值、`size` 变小、`get` 用任一键都取到同一值；不满足传递/反对称会让查找走丢、`subMap` 结果不可预期。键插入后不能修改参与比较的字段。这类问题不一定抛异常，先查比较器契约。

### 6.6 HashMap 桶树化：为什么是红黑树

**结论**：JDK 8+ 在插入后桶内结点数达到 9（即已有 8 个结点再插入时，`HashMap#putVal` 第 649 行的 `binCount == 7` 触发；8 只是阈值常量）且表容量 ≥64 时树化，扩容拆分后 ≤6 退回链表。8/6/64、泊松分布依据与源码走读见[哈希表篇 3.1「链地址法」](hash-tables-and-design.md#31-链地址法最简单最常用的兜底)。

**为什么是红黑树**：桶内树化是极端兜底，红黑树插入 ≤2、删除 ≤3 次旋转且最坏 O(log n)；AVL 删除旋转更多、收益小；跳表要多层 forward 指针、内存大，且只有期望复杂度，不如红黑树的最坏上界。`TreeNode` 仍保留 `next/prev`，迭代顺序不变。

---
## 7. B 树与 B+ 树：为磁盘页而生

### 7.1 B 树：阶、分裂与合并

**结论**：B 树是多路平衡搜索树，一个结点存多个 key 和多个孩子，结点大小对齐磁盘页；插入溢出分裂、删除下溢借用或合并，所有叶子同层，高度 O(log_m n)。

| 项目 | 规则（阶 m = 最多 m 个孩子） |
| --- | --- |
| 最多孩子 / 关键字 | m / m−1 |
| 除根外最少孩子 | ⌈m/2⌉ |
| 除根外最少关键字 | ⌈m/2⌉−1 |
| 根最少孩子 | 2（单结点树除外） |
| 叶子深度 | 全部相同 |

**插入**：总是插入叶子；溢出则从中间分裂，中间 key 上移父结点，父也溢出就继续，根分裂时树高 +1（向上长高）。**删除**：下溢先向兄弟借（通过父的分隔 key 旋转），不够就合并并把父的分隔 key 拉下来，可能传到根；根只剩一个孩子时树高 −1。

**边界**：「阶」有「最多孩子」和「最多关键字」两种口径，先声明；B 树点查可能在内部结点提前命中。

### 7.2 B+ 树：内部导航，叶子存记录

**结论**：B+ 树内部只存路由 key，所有记录在叶子，叶子用链表串起来；点查稳定到叶子，范围扫描沿叶链顺序读，扇出更高。

```mermaid
flowchart TD
    R["根: 30"] --> I1["内部: 10"]
    R --> I2["内部: 50"]
    I1 --> L1["叶子: 1 5"]
    I1 --> L2["叶子: 10 20"]
    I2 --> L3["叶子: 30 40"]
    I2 --> L4["叶子: 50 60"]
    L1 -.-> L2
    L2 -.-> L3
    L3 -.-> L4
```

图中每个内部结点 1 个 key 对应 2 个孩子；一般地，k 个 key 对应 k+1 个孩子，叶子区间由分隔 key 切分。

| 维度 | B 树 | B+ 树 |
| --- | --- | --- |
| 记录位置 | 内部和叶子都可能 | 只在叶子 |
| 内部内容 | key + 记录 + 孩子指针 | 只 key + 孩子指针 |
| 点查 | 可能内部提前命中 | 一定到叶子，路径稳定 |
| 范围查询 | 中序回溯，跨结点不连续 | 叶子链表顺序扫描 |
| 扇出 | 较低 | 更高 |
| 典型 | 部分文件系统/内存索引 | InnoDB 等数据库索引 |

**边界**：内部 key 是「叶子最小值副本」还是「分隔值」因实现而异；范围查询注意开闭区间与叶链结束条件。

### 7.3 为什么数据库/文件系统选 B+ 树

**结论**：磁盘按页读写（InnoDB 默认 16KB），随机 IO 比顺序贵几个数量级；B+ 树一结点一页、扇出数百到上千，把树高压到 3~4 层，点查 3~4 次页 IO，范围扫描沿叶链顺序读。

扇出估算：页 16KB，bigint 主键 8B + 页指针 6B ≈14B/条，理论扇出约 1170，考虑页头/槽位实际常见 500~1000。扇出 1000 时，3 层约 `1000²=10⁶` 个叶子页，4 层约 `10⁹` 个；每页几十到几百行，对应千万到百亿级记录。

| 结构 | 分支因子 | 10⁹ 记录典型高度（最坏） | 磁盘表现 | 场景 |
| --- | --- | --- | --- | --- |
| 红黑树 | 2 | ~30（最坏 ≤~60） | 每层可能一次随机 IO，页利用率低 | 内存有序容器 |
| 跳表 | 每层约 2 | 期望 ~log₂n | 多级指针、页局部性差 | 内存有序结构（Redis zset） |
| B+ 树 | 数百~上千 | 3~4 | 结点=页，叶链顺序，范围友好 | 数据库/文件系统索引 |

**边界**：纯内存、点查为主、数据量不大时红黑树/哈希更简单；B+ 树写放大大（页分裂、合并、redo/undo），随机 UUID 主键导致页分裂和碎片，顺序主键友好。InnoDB 聚簇索引叶子存整行、二级索引叶子存主键，覆盖索引免回表——详见 [MySQL 常见面试题总结](../mysql/summary.md)。

**与跳表对比**：Redis zset 用跳表是内存场景、要范围与排名、实现简单；LevelDB/RocksDB 的 MemTable 也用跳表，但那是内存写缓冲，落盘后是有序 SSTable + 索引，仍按页/块组织。没有万能结构，只有匹配介质的结构；跳表细节见 [跳表与 Redis 有序集合](../redis/skiplist-and-sorted-set.md)。

### 7.4 B 树家族变体

| 变体 | 差异 | 适用 |
| --- | --- | --- |
| B 树 | 内部/叶子都存记录，点查可提前命中 | 文件系统、内存索引 |
| B+ 树 | 记录只在叶子，叶链，扇出高 | 关系型数据库、范围查询 |
| B* 树 | 分裂前先与兄弟重分配，提高填充率 | 空间敏感 |
| LSM 树 | MemTable + 有序 SSTable + 合并 | 写多读少（RocksDB、HBase） |

**边界**：LSM 读放大（多层 SSTable + Bloom filter），B+ 树读稳定但随机写有页分裂成本；按读写比例、范围查询比例、延迟目标选型。

---
## 8. 其他树：一句带过与指路

| 结构 | 一句话 | 复杂度 | 详见 |
| --- | --- | --- | --- |
| Trie | 按字符分层，公共前缀共享；前缀匹配/补全 | O(L) | [string-algorithms.md](string-algorithms.md) |
| 线段树 | 区间聚合，数组存二叉树，可懒标记 | 建 O(n)，查/改 O(log n) | [进阶数据结构](advanced-data-structures.md) |
| 树状数组 | lowbit 维护前缀和，常数小 | O(log n) | [进阶数据结构](advanced-data-structures.md) |
| 二叉堆 | 完全二叉树 + 数组，堆序 | 取顶 O(1)，增删 O(log n) | [heap-and-top-k.md](heap-and-top-k.md) |
| 并查集 | 父指针森林 + 路径压缩 + 按秩合并 | 近似 O(1) | [进阶数据结构](advanced-data-structures.md) |
| Treap/Splay | 随机优先级/伸展的平衡 BST | 期望/均摊 O(log n) | 本文 5、6 的变体 |
| 图 | 树是连通无环图，BFS/DFS 是树遍历的推广 | O(V+E) | [graph-algorithms.md](graph-algorithms.md) |

选结构先问：内存还是磁盘？读多还是写多？要不要范围/前缀查询？答案基本能定位到本文某一章。

---
## 9. 边界与翻车清单

| 场景 | 症状 | 根因 | 修法 |
| --- | --- | --- | --- |
| 空树/单结点 | 0、−1、NPE 不一致 | 空树口径没定 | 先约定，递归入口判 null |
| 退化树递归 | `StackOverflowError` | 深度 = 树高 = n | 显式栈/Morris/限深 |
| Morris 恢复失败 | 死循环、树损坏 | 异常/提前 return 没拆线索 | try/finally 或不用 |
| BST 删两孩子 | 丢结点、重复、父指针断 | 忘删后继/没接后继右孩子 | 复制后继值后递归删后继 |
| 验证 BST 只比父亲 | 跨层违规漏判 | 没传上下界 | 参数带 `(lo,hi)`，用 null/long |
| 比较器不一致 | TreeMap 丢键、get 取错 | compare==0 当相等；不传递 | 与 equals 一致；键不可变 |
| 树化阈值误解 | 以为 8 个结点必树化 | 8 是泊松近似，且要第 9 个结点才触发、容量<64 先扩容 | 记住 8/6/64 与前提 |
| 迭代器改树 | CME/错乱 | modCount/栈路径失效 | 先收集再改；加锁 |
| 整数边界 | BST 验证误判 | 用 MIN_VALUE 当无边界 | null/long |
| 序列化尾逗号 | 少一个 # | split 丢尾部空串 | 显式 tokenizer/长度前缀 |
| 反序列化不可信输入 | 栈溢出/OOM | 深度、节点数无上限 | 限深限节点，迭代解析 |

**树化阈值再强调**：源码注释明确这是随机 hashCodes 下的近似，λ≈0.5 且忽略扩容方差；不是「哈希一定均匀」的证明，也不是「桶里 8 个结点必树化」的规则。真实系统还要防哈希洪水、可预测的 `String.hashCode`，并注意容量 <64 的扩容路径。

---
## 10. 高频追问集

**Q1：三序迭代能统一吗？** 能，`Frame(node, visited)`：第一次展开、第二次输出，三序只改压栈顺序；代价是每结点进出栈两次。

**Q2：Morris 为什么 O(1)，缺点？** 用左子树最右结点的空 right 临时指回当前结点；指针最多建立/拆除一次。缺点是遍历中改树、非线程安全、异常会留环，常数也更大。

**Q3：前+后为什么不能重建？** 前序只知道谁是孩子，后序只知道谁先处理完，无法判断左右。1 只有左孩子 2 与只有右孩子 2，前序都是 1,2、后序都是 2,1；加满二叉树等约束才可能唯一。

**Q4：BST 删除两孩子为什么用后继？用前驱行吗？** 后继是右子树最小、无左孩子，删除它只会落到 0/1 孩子。前驱（左子树最大）对称，同样正确。

**Q5：验证 BST 为什么不能只比父子？** 反例：根 5，右 6，6 的左 4；4<6 合法但 4 在根的右子树却小于 5。要传 `(lo,hi)`。

**Q6：第 k 小有哪些做法？** 中序 O(h+k)；子树规模 O(h)；频繁增删用顺序统计平衡树；数据流用堆（[heap-and-top-k.md](heap-and-top-k.md)）。

**Q7：BST 迭代器为什么均摊 O(1)？** 每结点最多压/弹一次，n 次 next 总操作 O(n)；单次最坏 O(h)。

**Q8：AVL 四种失衡？** LL 右旋、RR 左旋、LR 先左后右、RL 先右后左；口诀「哪边深往反方向旋，内侧先掰直」。

**Q9：AVL 高度为什么 1.44log n？** `N(h)=N(h−1)+N(h−2)+1` 与斐波那契同阶，反解 `n ≥ φ^(h+2)/√5−1`。

**Q10：红黑树五条性质？** 非红即黑、根黑、NIL 黑、红结点孩子黑、黑高相等；由此最长 ≤2×最短，h≤2log₂(n+1)。

**Q11：插入修复三情况？为什么最多两旋？** 叔叔红变色上移；叔叔黑内侧先旋转成外侧；叔叔黑外侧变色+旋转祖父。情况 2 只为转成 3，情况 3 后结束。

**Q12：红黑树 vs AVL 怎么选？** 读多写少选 AVL；混合读写选红黑树（删除旋转 ≤3）。通用库几乎都选红黑树。

**Q13：TreeMap 为什么用红黑树？** 通用有序 Map 读写混合；红黑树删除旋转常数上界；实现改编自 CLRS。源码见 `TreeMap#put/#fixAfterInsertion/#deleteEntry`。

**Q14：HashMap 为什么树化红黑树，不是 AVL/跳表？** 桶小、树化是兜底；红黑树写旋转少且有最坏 O(log n)；AVL 删除旋转多；跳表多层指针、内存大且只有期望复杂度。

**Q15：阈值为什么是 8？** 随机哈希 + 0.75 负载下桶长近似泊松（λ≈0.5），P(8)≈6×10⁻⁸；阈值为 8 表示「桶里已有 8 个结点，再插入第 9 个才树化」，TreeNode 约两倍大，只在极低概率下树化；8/6 滞回，容量<64 先扩容。分布是近似。

**Q16：数据库为什么用 B+ 树不用红黑树/跳表？** 磁盘按页 IO（InnoDB 默认 16KB，可配 4K~64K）；B+ 树结点=页、扇出千级，10⁹ 记录 3~4 层，点查 3~4 次页 IO，叶链范围扫描顺序读；红黑树二路典型约 30 层、最坏约 60 层，每层可能一次随机 IO；跳表页局部性差。

**Q17：B 树 vs B+ 树？** B 树内部也存记录、点查可提前命中；B+ 树内部只路由、记录全在叶子、叶链、扇出更高、范围查询更友好。

---
## 11. 参考资料

- CLRS《Introduction to Algorithms》第 12 章（BST）、第 13 章（红黑树）、第 18 章（B 树）。
- G. M. Adelson-Velsky, E. M. Landis. *An algorithm for the organization of information*, 1962（AVL 原始论文）。
- Leo J. Guibas, Robert Sedgewick. *A Dichromatic Framework for Balanced Trees*, 1978（红黑树经典表述）。
- Rudolf Bayer, Edward M. McCreight. *Organization and Maintenance of Large Ordered Indices*, 1972（B 树原始论文）；Douglas Comer 的 B 树综述。
- Robert Sedgewick, Kevin Wayne. *Algorithms*（4th ed.）第 3 章。
- OpenJDK 21：`TreeMap.java`（`put` 568、私有 put 817、`addEntry` 799、`fixAfterInsertion` 2611、`deleteEntry` 2655、`fixAfterDeletion` 2704、`rotateLeft/Right` 2575/2594）；`HashMap.java`（阈值 260/267/275、`putVal` 631、`treeifyBin` 761、`TreeNode#treeify` 2071、`#split` 2297）。
- 本库 [MySQL 常见面试题总结](../mysql/summary.md)、[跳表与 Redis 有序集合](../redis/skiplist-and-sorted-set.md)、[TreeMap 红黑树与排序体系](../backend/java/collections/treemap-and-comparison.md)。

---
## 附：一页速记

| 结构 | 查找 | 增删 | 高度/空间 | 一句话 |
| --- | --- | --- | --- | --- |
| 普通 BST | O(h)，最坏 O(n) | O(h) | h 可退化为 n | 有序但看输入脸色 |
| AVL | O(log n) | O(log n) | h≤1.44log₂(n+1) | 严格平衡，读快写修复多 |
| 红黑树 | O(log n) | O(log n) | h≤2log₂(n+1) | 近似平衡，删除旋转 ≤3 |
| B+ 树 | O(log_m n) | O(log_m n) | 3~4 层（扇出千级） | 页对齐，范围扫描之王 |
| 跳表 | 期望 O(log n) | 期望 O(log n) | 期望 O(log n) 层 | 内存有序，实现简单 |

- **遍历**：递归三序看根的位置；统一模板 `Frame(node,visited)`；后序可「根→右→左」头插逆序；层序队列 + 每层 size；Morris 用空指针当线索，O(1) 空间但临时改树。
- **BST**：中序升序；删除两孩子用中序后继；验证传上下界；第 k 小中序/子树规模；迭代器左链栈均摊 O(1)。
- **AVL**：LL 右旋、RR 左旋、LR 先左后右、RL 先右后左；`N(h)=N(h−1)+N(h−2)+1` → h≈1.44log₂n。
- **红黑树**：五性质 → 最长≤2×最短 → h≤2log₂(n+1)；插入最多 2 旋、删除最多 3 旋；TreeMap 锚点 `put→addEntry→fixAfterInsertion`、`deleteEntry→fixAfterDeletion`。
- **HashMap**：阈值 8/6/64；桶已有 8 个结点、再插入第 9 个才树化；泊松 λ≈0.5，P(8)≈6×10⁻⁸；树化是兜底不是常态。
- **B+ 树**：内部导航、叶子存记录且链表；扇出千级、10⁹ 记录 3~4 层；点查 3~4 次页 IO，范围扫描顺序读叶链。InnoDB 聚簇索引叶子存整行，二级索引叶子存主键。

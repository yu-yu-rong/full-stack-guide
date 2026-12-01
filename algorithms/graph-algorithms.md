# 图算法：遍历、拓扑、最短路、最小生成树与并查集

> 一句话概括：图算法的面试主线只有一条——**先把业务抽象成「点 + 边 + 权」，再回答「有没有权、权正不正、要不要全源、要不要成环」四个问题**；BFS/DFS 负责走通，拓扑排序负责定序，Dijkstra/Bellman-Ford/Floyd 负责量距离，Kruskal/Prim 负责连最小代价，并查集则是这一切背后的「连通性胶水」。

预计阅读时间：大约 75 分钟

所属主题：[数据结构与算法常见面试题总结](summary.md)

**版本基线**：JDK 21（LTS）为基线，JDK 25 为当前最新 LTS（2025-09 发布）；示例只用 Java 21 语法，已在 JDK 21.0.6（Amazon Corretto 21.0.6）上编译运行验证；`PriorityQueue` 锚点对照 `java.base/java/util/PriorityQueue.java`，源码位置统一写成 `类名#方法名`。

---

## 0. 阅读路线

| 读者 | 建议阅读 | 关注点 |
| --- | --- | --- |
| 初级（1 年内） | 1、2.1~2.2、4.1、5.2、7.3、文末速记 | 邻接表怎么写、BFS/DFS 模板、拓扑与 Dijkstra 能默写 |
| 中级（1~3 年） | 全部，重点 2.3~2.4、3、4.3、5.3~5.5、6 | 多源/双向 BFS、三色环检测、各最短路算法的适用边界 |
| 高级（3 年+） | 1.4、2.5、5.2 反例、5.5、7.2、8、10 | 复杂度推导、负权为何破坏 Dijkstra、A* 一致性、α(n) |
| 资深 / 做选型 | 1.1、6.4、8、9、10 | 表示与内存账本、MST vs 最短路、图数据库与分布式图计算 |

目录：

1. 图的表示与建模
2. BFS 与 DFS：遍历的两种性格
3. 环检测：无向图与有向图
4. 拓扑排序：DAG 的线性化
5. 最短路：四类算法与一张选型表
6. 最小生成树：Kruskal 与 Prim
7. 并查集：近似 O(1) 的连通性
8. 进阶结构：一句带过与指路
9. 工程权衡：规模、内存与查询
10. 边界与翻车清单
11. 高频追问集
12. 参考资料
13. 附：一页速记

---

## 1. 图的表示与建模

**结论**：表示方式决定复杂度的上限——邻接矩阵查边 `O(1)` 但遍历 `O(V²)`，邻接表遍历 `O(V+E)` 但查单条边要扫度数。**先看稀疏度，再选表示**，这是图算法的第一个工程决策。

### 1.1 三种基本表示

| 表示 | 空间 | 查边 `(u,v)` | 遍历 `u` 的邻居 | 遍历全图 | 典型用途 |
| --- | --- | --- | --- | --- | --- |
| 邻接矩阵 `int[V][V]` | `O(V²)` | `O(1)` | `O(V)` | `O(V²)` | 稠密图、Floyd、矩阵运算 |
| 邻接表 `List<List<E>>` | `O(V+E)` | `O(deg(u))` | `O(deg(u))` | `O(V+E)` | 绝大多数场景 |
| 边集数组 `int[][] edges` | `O(E)` | `O(E)` | 扫全表 `O(E)` | 枚举所有边 `O(E)` | 要从单点找邻居需扫全表，因此只适合按边扫描的算法（Kruskal、Bellman-Ford） |
| 前向星 / CSR | `O(V+E)` | `O(deg(u))` | `O(deg(u))` | `O(V+E)` | 大规模、内存敏感 |

**怎么选**：

- 稀疏图（`E ≪ V²`，绝大多数业务图都是）用邻接表；稠密图（`E` 接近 `V²`）或需要 `O(1)` 查边、做 Floyd/矩阵幂时用邻接矩阵。
- 粗略的分界线：`V ≤ 2000` 且边很密时矩阵可接受（`2000² × 4B ≈ 16MB`）；`V = 10⁵` 时矩阵是 40GB，直接出局。
- 边集数组不是「图」的完整表示，它只适合「按边扫描」的算法；Kruskal 排序后逐条处理，Bellman-Ford 每轮扫全部边，都不需要邻接关系。

### 1.2 Java 中的四种写法

```java
// 1) 无权图：最常用，注意 Integer 装箱；建图 O(V+E)
List<List<Integer>> adj = new ArrayList<>(n);
for (int i = 0; i < n; i++) adj.add(new ArrayList<>());
adj.get(u).add(v);
adj.get(v).add(u);              // 无向图加两条

// 2) 带权图：int[]{to, weight}
List<List<int[]>> wadj = new ArrayList<>(n);
for (int i = 0; i < n; i++) wadj.add(new ArrayList<>());
wadj.get(u).add(new int[]{v, w});

// 3) 顶点是字符串/对象：哈希邻接表
Map<String, List<String>> g = new HashMap<>();
g.computeIfAbsent("A", k -> new ArrayList<>()).add("B");

// 4) 大规模：前向星（链式），head[u] 指向第一条边，next[e] 指向下一条
int[] head = new int[n];
Arrays.fill(head, -1);
int[] to = new int[2 * m], next = new int[2 * m], wt = new int[2 * m];
int idx = 0;
// add(u, v, w): to[idx]=v; wt[idx]=w; next[idx]=head[u]; head[u]=idx++;
// 遍历：for (int e = head[u]; e != -1; e = next[e]) { int v = to[e]; ... }
```

**内存账本**（64 位、压缩指针，量级估算）：

| 写法 | `V=10⁵、E=10⁶` 的内存 | 说明 |
| --- | --- | --- |
| `List<List<Integer>>` | 约 20~25MB | 每个 `Integer` 对象约 16B，外加 4B 引用槽与 `ArrayList` 对象 |
| `List<List<int[]>>` | 约 30MB | 每个 `int[2]` 是独立对象，头开销比数据还大 |
| 前向星 `head/to/next/wt` | 有向约 12MB，无向约 24MB | 纯 `int` 数组，无对象头、无装箱，缓存友好 |
| 邻接矩阵 | `4V²` 字节 | `V=10⁵` 时 40GB，不可用 |

**边界与代价**：`List<List<Integer>>` 写法最直观，但每个 `Integer` 是独立对象，`1e6` 条边就有百万次装箱和一次 full GC 的风险；`int[]` 前向星省内存但可读性差、不支持动态加点。工程上常见折中：`V` 不大时用 `List<List<Integer>>`，`V/E` 上百万时换 CSR（按度数前缀和把边压进两个数组）。CSR 的构建是「先数度数、再前缀和、再填边」，建图 `O(V+E)`，之后遍历局部性最好。

### 1.3 有向、无向、带权与多重边

| 形态 | 存法 | 容易踩的坑 |
| --- | --- | --- |
| 无向图 | 每条边存两次 | 边数统计是 `2E`；自环只存一次，否则度数翻倍 |
| 有向图 | 只存 `u → v` | 需要反向边时（双向 BFS、Kosaraju）要另建反图 |
| 带权图 | `(v, w)` 二元组或三个平行数组 | 权可能为负、可能溢出 `int`，距离用 `long` |
| 多重边 | 同一对点多条边 | Dijkstra 可容忍但会多松弛；MST 排序后重复边会被并查集拒绝；**环检测按「父节点」跳过会漏判平行边**，要按边 id 跳过 |
| 自环 | `u == v` | 有向图自环让拓扑排序永远无法开始（入度不为 0），正好判环；无向图自环本身就是环 |

**实践与追问**：面试写图题，先在注释里写清楚三件事——**顶点编号范围（0-based 还是 1-based）、有向还是无向、边权类型**。这三件事错一个，后面全错。遇到「平行边」先问一句「是否允许重边」，不允许就先 `Set` 去重或只保留最小权。

### 1.4 把业务问题建成图：三个例子

**（1）依赖关系 → DAG + 拓扑排序**

Maven 多模块、Gradle task、npm 包、Airflow DAG、Spring Bean 依赖，本质都是「A 依赖 B」的有向边。约定 `A → B` 表示「A 依赖 B」，拓扑序里 B 必须排在 A 前面；如果成环，就是循环依赖：Maven 报 `The projects in the reactor contain a cyclic reference`，Gradle 报 circular dependency，Spring 构造器注入的循环依赖直接启动失败（setter/字段注入靠三级缓存绕过，见 [Bean 生命周期与循环依赖](../backend/java/spring/bean-lifecycle-and-circular-dependency.md)）。微服务之间的调用环同理，是[服务拆分](../system-design/scalability-and-service-decomposition.md)时要主动消除的结构。

**（2）状态转移 → 隐式图 + BFS/A***

单词接龙（每次改一个字母）、密码锁（每次拨一位）、八数码（每次移动空格）、倒水问题，都是「状态是点、一次操作是边」。这类图通常**不显式建边**：状态数可能上亿，邻居在扩展时现场生成。BFS 求最少操作数，A* 加启发式加速；状态要去重（`HashSet` 或编码成整数），否则会指数爆炸。

**（3）网格 → 隐式图 + 四/八连通**

迷宫、岛屿数量、腐烂橘子、01 矩阵、最短路径，都是「每格一个点，上下左右各一条边」。网格图不需要邻接表，`(r,c)` 加方向数组就是邻居函数；障碍物等于删点。网格的边权通常为 1（BFS），也可能为 0/1（0-1 BFS）或任意正数（Dijkstra）。

**边界与代价**：建模时最容易错的是「边的方向」和「点是什么」。把「模块」当点还是把「构建步骤」当点，把「单词」当点还是把「字母位置」当点，会得到完全不同的图规模和复杂度。先估算 `V` 和 `E` 的量级，再决定要不要建显式图。

---

## 2. BFS 与 DFS：遍历的两种性格

**结论**：BFS 按「距离层」向外扩散，无权图里**第一次到达就是最短**；DFS 一条路走到黑，适合连通性、环检测、拓扑排序和回溯。两者在邻接表上都是 `O(V+E)`，在邻接矩阵上都是 `O(V²)`。

### 2.1 BFS：队列、分层与无权最短路

```java
// O(V+E) 时间，O(V) 空间
static int[] bfs(List<List<Integer>> g, int s) {
    int n = g.size();
    int[] dist = new int[n];
    Arrays.fill(dist, -1);
    ArrayDeque<Integer> q = new ArrayDeque<>();
    dist[s] = 0;
    q.offer(s);
    while (!q.isEmpty()) {
        int u = q.poll();
        for (int v : g.get(u)) {
            if (dist[v] != -1) continue;   // 入队时就标记，避免重复入队
            dist[v] = dist[u] + 1;
            q.offer(v);
        }
    }
    return dist;
}
```

**为什么第一次到达就是最短**：BFS 按距离非降序扩展，队列中最多同时存在两个距离层（`d` 和 `d+1`）。一个点第一次被发现的路径长度，就是它到源点的最短边数；之后不会再出现更短的路径。CLRS 第 22.2 节用「队列中距离最多差 1」归纳证明了这一点。

**分层写法**：需要按层处理（如「第几分钟」、按层统计）时，用 `for (int i = q.size(); i > 0; i--)` 一次性消费当前层，层数加一；不要用「记录 `dist` 再比较」的写法，容易在多个源/多轮 BFS 中写错。

**边界与代价**：

- **无权才成立**。边权为 0/1 时普通 BFS 会错：一条 0 权边不该增加距离。此时用 0-1 BFS（`ArrayDeque`，0 权边 `addFirst`、1 权边 `addLast`），仍是 `O(V+E)`；权更大就用 Dijkstra。
- **`dist` 在入队时标记**。如果在出队时才标记，同一个点会被多个前驱重复入队，最坏把队列撑到 `O(E)`，层数也会算错。
- **只给出一棵树的最短路**。BFS 求的是「从单个源出发」的距离；多源要初始化多个源（见 2.2）。

### 2.2 多源 BFS：加一个虚拟源

**结论**：多源 BFS = 把所有源点的距离初始化为 0、一起入队，然后跑一次普通 BFS。它求的是「每个点到最近源点的距离」，复杂度仍是 `O(V+E)`。

等价理解：在图上加一个虚拟源 `S`，`S` 到每个源点连一条 0 权边，问题变成单源最短路；实现时不需要真的加边，直接把所有源入队即可。

**例 1：腐烂橘子（LeetCode 994）**。网格中 2 是腐烂橘子、1 是新鲜橘子、0 是空。每分钟腐烂橘子向四邻扩散，求所有橘子腐烂的最少分钟数。所有 2 入队，BFS 逐层扩散，答案是最大距离；如果最后还有 1，返回 `-1`。时间 `O(mn)`，空间 `O(mn)`。

**例 2：01 矩阵（LeetCode 542）**。求每个 1 到最近 0 的距离。所有 0 入队、距离 0，BFS 向外扩散：

```java
// O(mn) 时间，O(mn) 空间
static int[][] updateMatrix(int[][] mat) {
    int m = mat.length, n = mat[0].length;
    int[][] dist = new int[m][n];
    ArrayDeque<int[]> q = new ArrayDeque<>();
    for (int i = 0; i < m; i++)
        for (int j = 0; j < n; j++) {
            if (mat[i][j] == 0) { dist[i][j] = 0; q.offer(new int[]{i, j}); }
            else dist[i][j] = -1;
        }
    int[] dx = {1, -1, 0, 0}, dy = {0, 0, 1, -1};
    while (!q.isEmpty()) {
        int[] cur = q.poll();
        for (int d = 0; d < 4; d++) {
            int x = cur[0] + dx[d], y = cur[1] + dy[d];
            if (x < 0 || x >= m || y < 0 || y >= n || dist[x][y] != -1) continue;
            dist[x][y] = dist[cur[0]][cur[1]] + 1;
            q.offer(new int[]{x, y});
        }
    }
    return dist;
}
```

**边界与代价**：多源 BFS 求的是「到最近源」的距离，不能直接得到「每个源到所有点的距离」——后者要对每个源各跑一次，`O(k(V+E))`。如果边权是 0/1，多源也要配 0-1 BFS，不能直接套普通队列。

### 2.3 双向 BFS：把指数砍成平方根

**结论**：从起点和终点同时做 BFS，每次扩展**较小**的那一侧，两个搜索 frontier 相遇时停止。无权图、分支因子 `b`、最短距离 `d` 时，单向 BFS 要访问 `O(b^d)` 个点，双向只要 `O(b^(d/2))`——不是「少一半」，而是把指数级砍成了平方根级。

```java
// 单词接龙：O(b^(d/2)) 时间与空间，b 为每个单词的邻居数
static int ladderLength(String begin, String end, List<String> wordList) {
    Set<String> dict = new HashSet<>(wordList), visited = new HashSet<>();
    if (!dict.contains(end)) return 0;
    Set<String> front = new HashSet<>(), back = new HashSet<>();
    front.add(begin); back.add(end);
    visited.add(begin); visited.add(end);
    int steps = 1;
    while (!front.isEmpty() && !back.isEmpty()) {
        if (front.size() > back.size()) { Set<String> t = front; front = back; back = t; }
        Set<String> next = new HashSet<>();
        for (String w : front) {
            char[] cs = w.toCharArray();
            for (int i = 0; i < cs.length; i++) {
                char old = cs[i];
                for (char c = 'a'; c <= 'z'; c++) {
                    if (c == old) continue;
                    cs[i] = c;
                    String nw = new String(cs);
                    if (back.contains(nw)) return steps + 1;
                    if (dict.contains(nw) && visited.add(nw)) next.add(nw);
                }
                cs[i] = old;
            }
        }
        front = next;
        steps++;
    }
    return 0;
}
```

**为什么能砍一半**：单向 BFS 的第 `d` 层有 `b^d` 个点；双向各自只扩到 `d/2` 层，两侧各 `b^(d/2)`，相遇检查是 `O(1)` 的集合查询。以 `b=10、d=10` 为例，`10^10` 降到 `10^5`。

**边界与代价**：

- **每次必须扩小的一侧**。固定扩起点一侧会退化成单向 BFS；「扩小」保证两侧工作量均衡。
- **要有反向可达性**。无向图天然可逆；有向图必须能拿到反图，否则从终点扩展的方向是错的。
- **只适用于无权（或边权相同）**。带权图的双向搜索要按 `dist` 排序扩展（双向 Dijkstra），正确性和实现都复杂得多。
- **相遇判定要按层**。每次扩展完整一层后再检查交集，第一次相交的路径就是最短；如果在层内边扩边判，可能拿到非最优解。

### 2.4 DFS：递归、迭代与三色标记

```java
// 递归版：O(V+E) 时间，O(V) 栈空间（最坏退化成链）
static void dfs(List<List<Integer>> g, int u, boolean[] vis) {
    vis[u] = true;
    for (int v : g.get(u)) {
        if (!vis[v]) dfs(g, v, vis);
    }
}
```

递归 DFS 的代码最短，但**深度等于图的最长简单路径**；`10⁵` 个点的链会直接 `StackOverflowError`（默认栈约 512KB~1MB）。生产代码要么显式栈，要么限制深度或调 `-Xss`。

**迭代版（带后序）**：只用一个栈、出栈时才标记 `visited` 的写法会让同一个点被重复压栈，稠密图下栈可能膨胀到 `O(E)`；正确做法是压栈时标记，并用 `{node, nextNeighborIndex}` 帧保存「遍历到哪了」，这样才能在退出时得到后序：

```java
// O(V+E) 时间，O(V) 空间；post 为后序（退出顺序）
static List<Integer> dfsPostorder(int n, List<List<Integer>> g) {
    int[] color = new int[n];           // 0 白、1 灰、2 黑
    List<Integer> post = new ArrayList<>();
    for (int s = 0; s < n; s++) {
        if (color[s] != 0) continue;
        ArrayDeque<int[]> st = new ArrayDeque<>();  // {node, nextIndex}
        st.push(new int[]{s, 0});
        color[s] = 1;
        while (!st.isEmpty()) {
            int[] f = st.peek();
            int u = f[0];
            if (f[1] < g.get(u).size()) {
                int v = g.get(u).get(f[1]++);
                if (color[v] == 0) { color[v] = 1; st.push(new int[]{v, 0}); }
            } else {
                color[u] = 2;
                post.add(u);
                st.pop();
            }
        }
    }
    return post;
}
```

**三色标记**（CLRS 第 22.3 节）：白色 = 未发现，灰色 = 已发现但未完成（在当前递归栈上），黑色 = 已完成。它比 `boolean visited` 多出的信息，正是**有向图环检测**和**拓扑排序**需要的。

**边的分类**：有向图 DFS 把边分成树边、后向边（指向灰色）、前向边（指向黑色后代）、横叉边（指向黑色非后代）；无向图只有树边和后向边。**后向边存在 ⇔ 有环**，这是三色法的理论依据。

**欧拉路径一句话**：如果一张图能「一笔画」走完所有边且不重复，就用 Hierholzer 算法——DFS 每到死胡同就把节点压入结果并回退，最后反转；`O(V+E)`。无向图要求 0 或 2 个奇度点，且去掉孤立点后连通；有向图要求弱连通（去掉孤立点），且每个点入度等于出度（或恰有一个起点出度比入度大 1、一个终点入度比出度大 1）。

### 2.5 BFS 与 DFS 怎么选

| 维度 | BFS | DFS |
| --- | --- | --- |
| 数据结构 | 队列 | 栈 / 递归 |
| 扩展顺序 | 按距离层 | 按分支深入 |
| 无权最短路 | ✅ 首次到达即最短 | ❌ 不保证 |
| 空间 | `O(宽度)`，网格最坏 `O(V)` | `O(高度)`，链最坏 `O(V)` |
| 环检测 | 可以，但不如三色直观 | ✅ 三色/父边 |
| 拓扑排序 | Kahn 入度法 | ✅ 后序逆序 |
| 典型场景 | 最短路、层序、多源扩散 | 连通块、回溯、SCC、欧拉路径 |

**边界与代价**：BFS 的空间由「最宽的一层」决定，在网格里最坏是整个边界 `O(min(m,n))`，但在一般图里最坏 `O(V)`；DFS 的空间由「最深路径」决定，递归还会额外吃栈帧。两者时间复杂度相同，选谁看问题要的是「最短」还是「深入/回溯」。

---

## 3. 环检测：无向图与有向图

**结论**：无向图判环看「是否遇到非父边」（或并查集合并时发现同根）；有向图判环看「DFS 是否遇到灰色节点」或「拓扑排序输出是否少于 V 个点」。两者都是 `O(V+E)`。

### 3.1 无向图：父边与并查集

DFS 版本：记录「从哪条边来」，遇到已访问且不是父边的邻居，就有环。

```java
// O(V+E)；用边 id 而不是父节点，才能正确处理平行边
static boolean hasCycleUndirected(int n, int[][] edges) {
    List<List<int[]>> g = new ArrayList<>();
    for (int i = 0; i < n; i++) g.add(new ArrayList<>());
    for (int id = 0; id < edges.length; id++) {
        int u = edges[id][0], v = edges[id][1];
        g.get(u).add(new int[]{v, id});
        g.get(v).add(new int[]{u, id});
    }
    boolean[] vis = new boolean[n];
    for (int s = 0; s < n; s++) {
        if (vis[s]) continue;
        ArrayDeque<int[]> st = new ArrayDeque<>();
        st.push(new int[]{s, -1});      // {node, parentEdgeId}
        vis[s] = true;
        while (!st.isEmpty()) {
            int[] cur = st.pop();
            int u = cur[0], pe = cur[1];
            for (int[] e : g.get(u)) {
                int v = e[0], id = e[1];
                if (id == pe) continue; // 跳过来的那条边
                if (vis[v]) return true; // 非父边遇到已访问点 → 环
                vis[v] = true;
                st.push(new int[]{v, id});
            }
        }
    }
    return false;
}
```

**为什么必须按边 id 跳过**：如果只比较「邻居是不是父节点」，一对点之间有两条平行边时，两条边都指向父节点，都会被跳过，环就漏判了。自环（`u == v`）在加边时就应直接返回 `true`。

**并查集版本**：逐条边合并，若两个端点已经同根，说明这条边连接了同一连通块内的两个点 → 成环。`O(E α(V))`，适合边集已经就绪、不想建邻接表的场景（Kruskal 判环就是它）。

**边界与代价**：无向图判环不能简单用「访问过的点数 < 边数」代替——多重边、自环、非连通分量都会让计数失真；并查集版本只适用于无向图，不能直接用于有向图。

### 3.2 有向图：三色标记与拓扑排序

**三色 DFS**：遇到灰色节点（还在当前递归栈上）就是后向边，即成环；遇到黑色节点是已完成的分支，不是环。

```java
// O(V+E) 时间，O(V) 空间
static boolean hasCycleDirected(int n, int[][] edges) {
    List<List<Integer>> g = new ArrayList<>();
    for (int i = 0; i < n; i++) g.add(new ArrayList<>());
    for (int[] e : edges) g.get(e[0]).add(e[1]);
    int[] color = new int[n];                 // 0 白、1 灰、2 黑
    for (int i = 0; i < n; i++)
        if (color[i] == 0 && dfs(g, i, color)) return true;
    return false;
}
static boolean dfs(List<List<Integer>> g, int u, int[] color) {
    color[u] = 1;
    for (int v : g.get(u)) {
        if (color[v] == 1) return true;       // 回到栈上的点 → 环
        if (color[v] == 0 && dfs(g, v, color)) return true;
    }
    color[u] = 2;
    return false;
}
```

**拓扑排序版本**：Kahn 算法结束后，如果输出的点数小于 `V`，剩下的点入度都大于 0，说明它们被环「卡住」了。这个版本不需要递归，也不会爆栈，工程上更稳。

**两者对比**：

| 方法 | 复杂度 | 能否给出环上的点 | 栈风险 | 适用 |
| --- | --- | --- | --- | --- |
| 三色 DFS | `O(V+E)` | ✅ 灰色栈段就是环 | 递归深度 `O(V)` | 需要定位环、教学 |
| Kahn 计数 | `O(V+E)` | ⚠️ 只能给出「受影响」的点，不一定是环本身 | 无 | 工程判环、顺便拓扑 |

**实践与追问**：面试常问「有向图判环为什么不能用 visited？」——因为 `visited` 只区分「来过/没来过」，无法区分「当前路径上」和「已完成的分支」。A→B、A→C、B→C 是 DAG，但从 A 出发先访问 B、再访问 C 时，C 已访问却不是环；只有灰色才代表「还在当前路径上」。

### 3.3 工程意义

- **构建依赖环**：Maven/Gradle/npm 的模块图成环，构建直接失败；拓扑排序既能检测，也能给出构建顺序。
- **Spring Bean 循环依赖**：构造器注入成环无法解决；setter/字段注入靠三级缓存提前暴露引用，但本质仍是「用时间换环」。
- **配置/规则环**：`include` 链、继承链、路由重写规则成环会导致无限递归，启动时应用拓扑排序做一次校验。
- **死锁检测**：操作系统的 wait-for graph 是有向图，环即死锁；数据库死锁检测同理。
- **微服务调用环**：A→B→C→A 的同步调用会放大延迟和故障，服务拆分时应当消除（[可扩展架构与服务拆分](../system-design/scalability-and-service-decomposition.md)）。

**边界与代价**：不是所有环都是错误——状态机里的自环、重试策略里的循环、工作流里的回退边都可能是业务需要。判环的目的是「显式化」，不是「消灭所有环」。

---

## 4. 拓扑排序：DAG 的线性化

**结论**：拓扑排序把有向无环图排成一条线，使每条边 `u → v` 都满足 `u` 在 `v` 之前。两种实现——**Kahn 入度法**（反复摘掉入度为 0 的点）和 **DFS 后序逆序**（完成时间从晚到早）——都是 `O(V+E)`；要字典序最小，Kahn 把队列换成小顶堆。

### 4.1 Kahn 入度法

```java
// O(V+E) 时间，O(V+E) 空间；返回空数组表示有环
static int[] topoSort(int n, int[][] edges) {
    List<List<Integer>> g = new ArrayList<>();
    for (int i = 0; i < n; i++) g.add(new ArrayList<>());
    int[] indeg = new int[n];
    for (int[] e : edges) { g.get(e[0]).add(e[1]); indeg[e[1]]++; }
    ArrayDeque<Integer> q = new ArrayDeque<>();
    for (int i = 0; i < n; i++) if (indeg[i] == 0) q.offer(i);
    int[] order = new int[n];
    int k = 0;
    while (!q.isEmpty()) {
        int u = q.poll();
        order[k++] = u;
        for (int v : g.get(u)) {
            if (--indeg[v] == 0) q.offer(v);   // 入度减到 0 才入队
        }
    }
    return k == n ? order : new int[0];
}
```

**机制**：入度为 0 的点没有前置依赖，可以立刻执行；删掉它和它的出边后，可能让新的点入度归零。队列为空时若还有剩余点，说明存在环。

**边界与代价**：

- 每条边只被处理一次，`O(V+E)`；但**入度数组必须覆盖所有点**，包括孤立点（入度 0，会直接入队）。
- 平行边会让入度重复计数，但每条边也各减一次，结果仍正确；自环会让该点入度永远不为 0，正好判环。
- 队列的实现影响顺序但不影响正确性：`ArrayDeque` 是任意合法拓扑序，`PriorityQueue` 才是字典序最小。

### 4.2 DFS 后序逆序

DFS 完成一个点时把它加入列表，最后反转，就是拓扑序。直觉：`u → v` 时，`v` 一定先完成（先变黑），所以 `v` 在列表里排在 `u` 前面，反转后 `u` 在前。

**为什么后序逆序正确**：对边 `u → v`，DFS 要么先访问 `v` 并在 `u` 完成前完成它（树边/前向边），要么 `v` 已经是黑色（横叉边），两种情况 `v` 的完成时间都早于 `u`；按完成时间降序排列，`u` 必在 `v` 前。后向边（灰色）才会破坏这个性质，而它正是环。

**边界与代价**：递归深度 `O(V)`，长链会爆栈；而且 DFS 给出的顺序依赖邻居遍历顺序，**不能保证字典序最小**。例如 `0→2、1→2`，从 0 开始 DFS 可能得到 `1,0,2`，而字典序最小是 `0,1,2`。

### 4.3 字典序最小的拓扑序

把 Kahn 的队列换成小顶堆：每次从「当前入度为 0」的点里取编号最小的。`O((V+E) log V)`，正确性来自「每一步选最小可选点」的贪心——可选集合只增不减，选最小不会堵死后续更小的点。

注意：**DFS 后序逆序 + 邻居排序 ≠ 字典序最小**，上面的 `0→2、1→2` 就是反例。要字典序最小只能用 Kahn + 堆。

### 4.4 工程应用与 DAG 最短路

| 场景 | 图是什么 | 拓扑排序的作用 |
| --- | --- | --- |
| Maven / Gradle | 模块依赖 | 决定构建顺序，环则报错 |
| npm / apt | 包依赖 | 安装顺序，环则无法解析 |
| Airflow / 任务编排 | 任务 DAG | 决定执行顺序与并行层 |
| Spring Bean | Bean 依赖 | 决定创建顺序（构造器注入） |
| 课程表 | 先修关系 | 判断能否修完、给出修课顺序 |
| 电子表格 | 公式引用 | 重算顺序，环则 `#REF!` |

**DAG 最短路**：拓扑排序还有一个高频用法——按拓扑序松弛每条边，求单源最短路，`O(V+E)`，而且**允许负权**（因为没有环，不会无限松弛）。CLRS 第 24.2 节把它列为负权单源最短路的首选：先拓扑排序，再按顺序对每个点的出边做一次松弛。

**边界与代价**：拓扑排序只对 DAG 有定义；无向图、有环图都不行。非连通 DAG 仍可拓扑（每个分量各自排）；孤立点也要输出。拓扑序通常不唯一，**唯一的充要条件是 DAG 存在一条经过所有点的有向路径**（即存在哈密顿路径）。

---

## 5. 最短路：四类算法与一张选型表

**结论**：先问四个问题——**单源还是全源？有没有负权？有没有负环？图稠不稠？** 答案基本能唯一确定算法：无权 BFS，非负 Dijkstra，负权 Bellman-Ford/SPFA，全源小图 Floyd，启发式 A*。

### 5.1 一张分类表

| 算法 | 问题 | 负权 | 负环 | 时间复杂度 | 空间 | 适用 |
| --- | --- | --- | --- | --- | --- | --- |
| BFS | 单源无权 | — | — | `O(V+E)` | `O(V)` | 边权全 1 |
| DAG 拓扑松弛 | 单源 | ✅ | 不存在 | `O(V+E)` | `O(V)` | DAG、负权 |
| Dijkstra（二叉堆） | 单源 | ❌ | ❌ | `O((V+E) log V)` | `O(V+E)` | 非负权、最常用 |
| Bellman-Ford | 单源 | ✅ | ✅ 可判 | `O(VE)` | `O(V)` | 负权、小图 |
| SPFA（队列优化） | 单源 | ✅ | ✅ 可判 | 最坏 `O(VE)` | `O(V)` | 负权、稀疏、平均快 |
| Floyd-Warshall | 全源 | ✅ | ✅ 可判 | `O(V³)` | `O(V²)` | 小图、稠密、全源 |
| Johnson | 全源 | ✅ | ✅ 可判 | `O(VE + V² log V)`（斐波那契堆） | `O(V²)` | 稀疏图全源、负权 |
| A* | 单对 | ❌ | ❌ | 取决于启发式，最坏 `O(b^d)` | `O(b^d)` | 有可采纳启发式 |

```mermaid
flowchart TD
    A{"先问：单源还是全源？"} -->|"全源、V≤500"| F["Floyd O(V³)"]
    A -->|"单源"| B{"边权形态"}
    B -->|"全为 1"| BFS["BFS O(V+E)"]
    B -->|"非负"| D["Dijkstra + 堆 O((V+E)log V)"]
    B -->|"含负权"| C{"图是 DAG？"}
    C -->|"是"| T["拓扑序松弛 O(V+E)"]
    C -->|"否"| BF["Bellman-Ford / SPFA O(VE)"]
```

### 5.2 Dijkstra：贪心 + 优先队列

**结论**：Dijkstra 每次从「未确定」的点里取出 `dist` 最小的点，宣布它的距离已最终，然后用它松弛邻居。非负权保证「已取出的点不会再被更短的路径改写」，这是它 `O((V+E) log V)` 的前提。

```java
// O((V+E) log V) 时间，O(V+E) 空间；边权必须非负
static long[] dijkstra(List<List<int[]>> g, int s) {
    int n = g.size();
    long INF = Long.MAX_VALUE / 4;
    long[] dist = new long[n];
    Arrays.fill(dist, INF);
    dist[s] = 0;
    PriorityQueue<long[]> pq = new PriorityQueue<>((a, b) -> Long.compare(a[1], b[1]));
    pq.offer(new long[]{s, 0});
    while (!pq.isEmpty()) {
        long[] cur = pq.poll();
        int u = (int) cur[0];
        long d = cur[1];
        if (d > dist[u]) continue;          // 惰性删除：跳过过期条目
        for (int[] e : g.get(u)) {
            int v = e[0], w = e[1];
            if (dist[u] + w < dist[v]) {
                dist[v] = dist[u] + w;
                pq.offer(new long[]{v, dist[v]});   // 不做 decrease-key，直接插新条目
            }
        }
    }
    return dist;
}
```

**为什么是 `O((V+E) log V)`**：每条边最多触发一次成功松弛，也就是最多 `E` 次入堆；堆里最多 `O(E)` 个条目，每次 `offer/poll` 是 `O(log E) = O(log V)`（因为 `E ≤ V²`，`log E ≤ 2 log V`）。`PriorityQueue#offer`、`PriorityQueue#poll`、`PriorityQueue#siftUp`、`PriorityQueue#siftDown` 是这一套的 JDK 实现，细节见 [堆与 Top K](heap-and-top-k.md)。

**为什么不能有负权**：Dijkstra 的正确性依赖「弹出即最终」。设当前弹出 `u`，`dist[u] = d`；若之后存在更短路径到 `u`，沿该路径从已定稿集合跨到未定稿集合的第一条边是 `x→y`，则 `y` 的暂定距离满足 `dist[y] ≥ d`，且 `dist[y] ≤ dist[x] + w(x,y)`，所以 `dist[x] + w(x,y) ≥ d`；只要 `y` 到 `u` 的剩余边权非负，整条路径就不可能短于 `d`，负权边才能打破这一点。反例：

```
s → a = 1；s → b = 2
b → a = -2；a → c = 1
```

带 `visited` 的 Dijkstra 先弹出 `a`（距离 1）并宣布最终，把 `c` 松弛到 2；之后弹出 `b`（距离 2）发现 `b→a` 可以到 0，但 `a` 已被标记、不会重新展开，`c` 就停在 2。正确答案是 1（`s→b→a→c`）。

**一个容易被追问的细节**：如果实现里**没有** `visited` 标记、只靠「`d > dist[u]` 跳过过期条目」，在这个反例里它会再次松弛 `a` 并得到正确答案——但这个版本已经退化成「带优先队列的标签修正算法」，复杂度不再有 `O((V+E) log V)` 的保证，遇到负环还会死循环。所以「Dijkstra 不能处理负权」说的是**算法保证**，不是「这段代码一定算错」。

**边界与代价**：

- **0 权边可以**。非负包含 0；但 0/1 权用 0-1 BFS 更快，且不需要堆。
- **提前返回**：只求到某个目标的最短路时，目标第一次弹出即可 `break`（非负权下它已最终）；有负权时这个优化是错的。
- **稠密图**用 `O(V²)` 的数组版（每次线性找最小）反而比堆快，因为省掉了 `E` 次堆操作；稀疏图用堆。
- **`INF` 溢出**：用 `Long.MAX_VALUE / 4` 之类，避免 `INF + w` 回绕成负数。

### 5.3 Bellman-Ford 与 SPFA

**Bellman-Ford**：对全部边做 `V-1` 轮松弛。第 `i` 轮结束时，所有「最多 `i` 条边」的最短路都已经正确；任何简单最短路最多 `V-1` 条边，所以 `V-1` 轮足够。

```java
// O(VE) 时间，O(V) 空间；返回 null 表示存在可达负环
static long[] bellmanFord(int n, int[][] edges, int s) {
    long INF = Long.MAX_VALUE / 4;
    long[] dist = new long[n];
    Arrays.fill(dist, INF);
    dist[s] = 0;
    for (int i = 0; i < n - 1; i++) {
        boolean changed = false;
        for (int[] e : edges) {                 // e = {u, v, w}
            int u = e[0], v = e[1], w = e[2];
            if (dist[u] != INF && dist[u] + w < dist[v]) {
                dist[v] = dist[u] + w;
                changed = true;
            }
        }
        if (!changed) break;                    // 提前收敛
    }
    for (int[] e : edges) {                     // 第 V 轮还能松弛 → 负环
        int u = e[0], v = e[1], w = e[2];
        if (dist[u] != INF && dist[u] + w < dist[v]) return null;
    }
    return dist;
}
```

**负环判定**：如果第 `V` 轮仍有边可松弛，说明存在一条「绕负环再回来」的更短路径；此时负环上的最短路没有下界（可以无限小），算法只能报告「存在负环」，不能给出数值。

**SPFA**：Bellman-Ford 的队列优化——只有被松弛过的点才可能继续松弛别人，把它入队；用 `inQueue` 避免重复入队。平均很快（`O(kE)`，`k` 是小常数），但**最坏仍是 `O(VE)`**：竞赛中可以用网格图/特殊构造把每个点反复入队，所谓「SPFA 已死」。工程上除非图很小或负权且稀疏，否则优先 Dijkstra；需要判负环时 SPFA 记录「当前最短路的边数」，达到 `V` 即说明路径含环且环为负。

**边界与代价**：Bellman-Ford 只给出「从源点可达」的负环；不可达的负环不影响结果。负环存在时，`dist` 对环上及环下游的点都无意义，不能拿来做路径还原。SPFA 的「入队次数 ≥ V」是常见近似判据，严格实现建议按最短路边数判断。

### 5.4 Floyd-Warshall：三重循环里的 DP

**结论**：Floyd 求全源最短路，本质是动态规划：`d[i][j]` 表示「只允许经过编号 `0..k` 的中间点」时的最短距离，`k` 从 `0` 到 `n-1` 逐层放开。时间 `O(V³)`、空间 `O(V²)`，适合 `V` 在几百以内的稠密图。

```java
// O(V³) 时间，O(V²) 空间；w 为边集 {u, v, weight}
static int[][] floyd(int n, int[][] w) {
    int INF = 1_000_000_000;
    int[][] d = new int[n][n];
    for (int i = 0; i < n; i++) { Arrays.fill(d[i], INF); d[i][i] = 0; }
    for (int[] e : w) d[e[0]][e[1]] = Math.min(d[e[0]][e[1]], e[2]);
    for (int k = 0; k < n; k++)                 // k 必须在最外层
        for (int i = 0; i < n; i++)
            for (int j = 0; j < n; j++)
                if (d[i][k] + d[k][j] < d[i][j])
                    d[i][j] = d[i][k] + d[k][j];
    return d;
}
```

**为什么 `k` 必须最外层**：`d[i][j]` 在第 `k` 轮依赖的是「只经过 `0..k-1`」的 `d[i][k]` 和 `d[k][j]`。把 `k` 放最内层，`d[i][k]` 和 `d[k][j]` 可能还没被当前及更早的中间点更新完。反例：四个点，边 `0→3=1、3→2=1、2→1=1、0→1=10`，正确最短路 `0→1` 是 3；`k` 在内层时，处理 `(0,1)` 的那一刻 `d[0][2]` 和 `d[3][1]` 都还是 `INF`，结果停在 10。用两个中间点的路径才能暴露这个顺序错误（一个中间点的路径在内层也能碰巧算对）。

**负环**：跑完后若存在 `d[i][i] < 0`，说明点 `i` 处于（或可达）负环；此时全源结果不可信。初始化 `d[i][i] = 0`（空路径长度为 0），才能用「绕回自己为负」判断负环。

**边界与代价**：`V=1000` 时 `10⁹` 次操作，Java 大约几秒，通常只适合 `V ≤ 400~500`；空间 `V²` 个 `int`，`V=10⁴` 就是 400MB。稀疏图全源用 Johnson：先 Bellman-Ford 重赋权消除负边，再对每个点跑 Dijkstra。

### 5.5 A*：给 Dijkstra 装一个方向感

**结论**：A* 把「已走代价 `g`」和「到终点的估计 `h`」相加，优先扩展 `f = g + h` 最小的点。`h` **不高估**（可采纳）时，允许重新打开节点的 A* 仍能保证最优；工程上更常用更强的**一致性**条件，它让每个点只扩展一次、第一次弹出终点即最优。

**两个条件**：

- **可采纳（admissible）**：`h(u) ≤ h*(u)`，对任意点都不高估；它保证 A* 不会错过最优解（树搜索，或图搜索中允许重新打开节点）。
- **一致性（consistent / monotone）**：`h(u) ≤ c(u,v) + h(v)`，且 `h(goal) = 0`；它保证 `f` 沿路径不下降，因此点第一次被弹出时就是最终距离，不需要重新打开。一致性 ⇒ 可采纳，反之不成立。

**常用启发式**：

| 场景 | `h` | 说明 |
| --- | --- | --- |
| 四连通网格 | 曼哈顿距离 | `abs(dx) + abs(dy)`，每步代价 1 |
| 八连通网格 | 切比雪夫 / octile | 对角代价不同用 octile |
| 任意方向 | 欧氏距离 | 直线距离永不高估 |
| 无权图 | `h = 0` | 退化成 Dijkstra/BFS |

**边界与代价**：`h` 高估会得到次优解（Weighted A* 用 `f = g + w·h` 换速度，代价最多是最优的 `w` 倍）；`h` 太弱则退化成 Dijkstra；A* 的内存仍是 `O(b^d)`，大规模地图要用 IDA*、双向 A* 或分层寻路。启发式只对「边权代表真实代价下界」的图成立，网格里有传送门、负重变化时要重新设计。

### 5.6 对比与选型

| 场景 | 首选 | 理由 |
| --- | --- | --- |
| 无权图单源最短路 | BFS | `O(V+E)`，常数小 |
| 非负权单源、稀疏 | Dijkstra + 二叉堆 | `O((V+E) log V)` |
| 非负权单源、稠密 | Dijkstra 数组版 | `O(V²)`，省堆开销 |
| 负权单源、无负环 | Bellman-Ford / SPFA | `O(VE)` / 平均更快 |
| 负权单源、DAG | 拓扑排序 + 松弛 | `O(V+E)` |
| 全源、`V ≤ 500` | Floyd | 实现最短，`O(V³)` |
| 全源、稀疏、有负权 | Johnson | `O(VE + V² log V)` |
| 单对、有启发式 | A* | 平均远快于 Dijkstra |
| 0/1 权 | 0-1 BFS | `O(V+E)`，双端队列 |

**实践与追问**：面试里最容易被追问的是「为什么 Dijkstra 不能负权」「Floyd 为什么 `k` 在外层」「Bellman-Ford 为什么 `V-1` 轮」。三个问题分别对应：贪心的最终性、DP 的阶段划分、简单路径的边数上界。能把这三点讲清楚，最短路这一章就稳了。

---

## 6. 最小生成树：Kruskal 与 Prim

**结论**：MST 是「用 `V-1` 条边把所有点连通，且总权最小」，**不是最短路**。Kruskal 按边贪心 + 并查集，适合稀疏图；Prim 按点贪心 + 堆，适合稠密图。两者都依赖同一条定理：**切分性质**。

### 6.1 定义与两条性质

**定义**：连通无向带权图 `G=(V,E)` 的生成树是包含全部 `V` 个点、恰好 `V-1` 条边的无环连通子图；总权最小的那棵叫最小生成树（MST）。图不连通时，得到的是「最小生成森林」。

**切分性质（cut property，CLRS 第 23.1 节）**：对任意把 `V` 分成两部分的切分，横跨切分的最小权边一定属于某棵 MST。**环性质**：任意环中**严格最大**的边不属于任何 MST（有并列最大时，可能仍有 MST 包含其中一条）。

这两条性质是 Kruskal 和 Prim 正确性的共同基础：Kruskal 每次选「连接两个不同连通块的最小边」，Prim 每次选「连接已选集合与未选集合的最小边」，都是在一个合法的切分上选最小横跨边。

### 6.2 Kruskal：排序 + 并查集

```java
// O(E log E) 时间（排序主导），O(V+E) 空间
static int kruskal(int n, int[][] edges) {      // edges = {u, v, w}
    Arrays.sort(edges, Comparator.comparingInt(e -> e[2]));
    DSU dsu = new DSU(n);                       // 模板见 7.3
    int total = 0, used = 0;
    for (int[] e : edges) {
        if (dsu.union(e[0], e[1])) {            // 不同连通块才选
            total += e[2];
            if (++used == n - 1) break;
        }
    }
    return used == n - 1 ? total : -1;          // -1 表示不连通
}
```

**机制**：把所有边按权升序排列，依次尝试加入；如果两个端点已经在同一连通块（并查集同根），加入会成环，跳过；否则合并并计权。选够 `V-1` 条边即完成。

**边界与代价**：排序是瓶颈 `O(E log E)`，并查集部分是 `O(E α(V))`。适合**稀疏图**和「边已经以列表形式存在」的场景；不连通时返回森林或 `-1`，要提前判断。等权边会导致多棵 MST，但总权唯一。

### 6.3 Prim：从一个点长成一棵树

```java
// O(E log V) 时间（二叉堆），O(V+E) 空间；适合稠密图
static int prim(List<List<int[]>> g) {
    int n = g.size();
    boolean[] in = new boolean[n];
    PriorityQueue<int[]> pq = new PriorityQueue<>(Comparator.comparingInt(a -> a[1]));
    pq.offer(new int[]{0, 0});                  // {node, 连接它的边权}
    int total = 0, used = 0;
    while (!pq.isEmpty()) {
        int[] cur = pq.poll();
        int u = cur[0], w = cur[1];
        if (in[u]) continue;                    // 惰性删除
        in[u] = true;
        total += w;
        used++;
        for (int[] e : g.get(u))
            if (!in[e[0]]) pq.offer(new int[]{e[0], e[1]});
    }
    return used == n ? total : -1;
}
```

**机制**：维护「已选集合」，每次取连接已选与未选的最小边，把新点拉进来。堆里存的是「候选边」，同一个点可能有多条候选（惰性删除），弹出时已入树的跳过。

**复杂度**：二叉堆 `O(E log V)`；用数组每次线性找最小是 `O(V²)`，稠密图（`E ≈ V²`）反而更快；斐波那契堆理论 `O(E + V log V)`，工程上少见。

### 6.4 与最短路的区别、应用与边界

**最容易混的点**：MST 最小化「所有边的总权」，最短路最小化「源到目标的路径权」。反例：三角形 `0-1=1、1-2=1、0-2=1.5`。MST 选两条 1，总权 2；但 `0→2` 的最短路是直接边 1.5，比 MST 里的路径 2 更短。反过来，从 0 出发的最短路径树选 `0-1=1、0-2=1.5`，总权 2.5，也不是 MST。

**一个有用的性质**：MST 中任意两点间的路径，是原图中「最大边最小」的路径（minimax / 瓶颈最短路）。所以 MST 适合回答「怎么连最省」，不适合回答「怎么走最快」。

**应用**：

- **网络布线**：城市/机房/电路板布线，连接所有节点使总线缆最短。
- **聚类**：单链接聚类 = 跑 Kruskal，切掉最大的 `k-1` 条边，得到 `k` 个簇；这是层次聚类的一种。
- **近似 TSP**：度量空间 TSP 用 MST 做 2-近似（MST 总权 ≤ 最优 TSP，DFS 走 MST 每条边两次）。
- **图像分割**：像素当点、相似度当边权，MST 切分。

**边界与代价**：MST 只对**无向图**有定义；有向图的最小树形图要用 Chu-Liu/Edmonds 算法。负权不影响 MST（切分性质对任意实数权成立）。非连通图返回最小生成森林。等权边多解，但总权唯一。

---

## 7. 并查集：近似 O(1) 的连通性

**结论**：并查集（Disjoint Set Union）维护一组不相交集合，支持「查代表元」和「合并」；加上**路径压缩 + 按大小/秩合并**后，单次操作摊还 `O(α(n))`，`α` 是反阿克曼函数，实际规模下 `α(n) ≤ 4`（`n` 远小于 `2^65536`；工程口语常说 4~5），可以当成 `O(1)`。

### 7.1 模型：父数组构成的森林

每个集合是一棵树，`parent[x]` 指向父节点，根满足 `parent[root] == root`。`find(x)` 一路向上找根；`union(a,b)` 把一棵树的根挂到另一棵的根上。朴素实现下，树可能退化成链，`find` 最坏 `O(n)`。

### 7.2 两个优化

| 优化 | 做法 | 单独使用的复杂度 |
| --- | --- | --- |
| 路径压缩 | `find` 时把路径上的点直接挂到根上 | 摊还 `O(log n)` |
| 按秩/按大小合并 | 小树挂到大树根下，限制树高 | `O(log n)` |
| 两者同时 | 路径压缩 + 按大小 | 摊还 `O(α(n))` |

**路径压缩的写法**：递归版最直观，但深度大时可能爆栈；迭代版用「路径减半」（`parent[x] = parent[parent[x]]`）更稳，压缩效果略弱但足够。

### 7.3 实现模板

```java
// 初始化 O(n)；每次 find/union 摊还 O(α(n))；空间 O(n)
static final class DSU {
    private final int[] parent, size;
    private int count;                          // 连通块个数
    DSU(int n) {
        parent = new int[n];
        size = new int[n];
        count = n;
        for (int i = 0; i < n; i++) { parent[i] = i; size[i] = 1; }
    }
    int find(int x) {
        while (parent[x] != x) {                // 路径减半，迭代不爆栈
            parent[x] = parent[parent[x]];
            x = parent[x];
        }
        return x;
    }
    boolean union(int a, int b) {
        int ra = find(a), rb = find(b);
        if (ra == rb) return false;             // 已同集合，合并失败
        if (size[ra] < size[rb]) { int t = ra; ra = rb; rb = t; }
        parent[rb] = ra;
        size[ra] += size[rb];
        count--;
        return true;
    }
    boolean connected(int a, int b) { return find(a) == find(b); }
    int count() { return count; }
}
```

### 7.4 应用

| 问题 | 怎么用并查集 |
| --- | --- |
| 连通分量 / 岛屿数量 | 每个点初始独立，合并相邻点，最后数根 |
| Kruskal | 判断加入一条边是否成环 |
| 朋友圈 / 省份数量 | 人当点，朋友关系合并，数连通块 |
| 等式方程可满足性（LeetCode 990） | 先合并所有 `a==b`，再检查 `a!=b` 是否同根 |
| 账户合并（LeetCode 721） | 邮箱当点，同一账户的邮箱合并，按根聚合 |
| 冗余连接（LeetCode 684） | 逐条加边，第一条使两端同根的边就是答案 |
| 动态连通性 | 只加边时在线合并；删边要离线倒序或动态树 |
| 图像/栅格连通块 | 相邻像素合并，数根或标记分量 |

**边界与代价**：

- **只支持合并，不支持删除/分裂**。删除一条边后连通性可能断开，并查集无法回退；要么离线倒序处理（把删除变成加边），要么用 Link-Cut Tree。
- **路径压缩递归版可能爆栈**，`10⁶` 个点的链要用迭代。
- **只关心「是否连通」，不关心路径**。需要具体路径时用 BFS/DFS。
- **带权并查集**：在 `parent` 之外维护 `weight[x]`（`x` 到父的差值），`find` 时累加并压缩，可处理「变量之间的比值/相对关系」，如除法求值（LeetCode 399）。**种类并查集**：把一个点拆成 `2n`/`3n` 个副本表示「朋友/敌人」「A/B/C 食物链」，用副本之间的合并表达互斥关系。

**复杂度注记**：`α(n)` 是阿克曼函数的反函数，增长极慢；对任何实际可想象的 `n`（远小于 `2^65536`），`α(n) ≤ 4`（工程口语常说 4~5）。Tarjan 1975 年证明了「路径压缩 + 按秩合并」的 `O(m α(n))` 上界，这也是并查集被称为「近似 O(1)」的出处。

---

## 8. 进阶结构：一句带过与指路

| 主题 | 一句话 | 复杂度 | 典型应用 |
| --- | --- | --- | --- |
| 二分图判定 | BFS/DFS 二染色，相邻点异色；无奇环 ⇔ 二分图 | `O(V+E)` | 任务分配、冲突分组、染色 |
| 二分图最大匹配 | Hopcroft-Karp | `O(E√V)` | 匹配、覆盖、调度 |
| 强连通分量（SCC） | Tarjan 一次 DFS 用 `low` 找；Kosaraju 两次 DFS + 反图 | `O(V+E)` | 缩点 DAG、2-SAT、循环依赖 |
| 网络流 | 最大流 = 最小割；Dinic 在一般图 `O(V²E)` | 见左 | 匹配、最小割、项目选择 |
| 分布式图计算 | Pregel：以顶点为中心、超步（superstep）消息传递 | 每超步 `O(V+E)` 级 | PageRank、最短路、连通分量 |

**二分图**：从任意未染色点开始染 0，邻居染 1，冲突则不是二分图。它等价于「图中没有奇数长度的环」。应用：把冲突的任务分到两组、男女配对、课程/考场安排。

**SCC**：有向图中「互相可达」的最大点集。Tarjan 用 DFS 的 `dfn/low` 在一次遍历中找；Kosaraju 先对原图 DFS 求完成序，再在反图上按逆完成序 DFS，每次得到的是一整个 SCC。把每个 SCC 缩成一个点，得到 DAG，很多问题（2-SAT、依赖分析）都转成 DAG 上的拓扑/可达性问题。

**网络流**：每条边有容量，求从源到汇的最大流量；最大流最小割定理说二者相等。Ford-Fulkerson 用残量网络找增广路，Dinic 用分层图 + 阻塞流加速。二分图匹配可以建成「源→左部→右部→汇」的单位容量网络。

**Pregel**：Google 2010 年提出的以顶点为中心的图计算模型，计算按超步推进，每个顶点读取上一超步的消息、更新状态、向邻居发消息，直到所有顶点「停机」。Giraph、GraphX 的 Pregel API、Neo4j 的图算法库都受它影响。容错靠 checkpoint/重算，分区通常按点哈希或边切分。

---

## 9. 工程权衡：规模、内存与查询

**结论**：图算法的工程问题，80% 在「图有多大、内存放不放得下、要不要反复查」。先把 `V/E` 量级和查询模式定下来，再谈算法。

### 9.1 规模与表示

| `V` / `E` 量级 | 推荐表示 | 说明 |
| --- | --- | --- |
| `V ≤ 2000`、稠密 | 邻接矩阵 | `V²` 可接受，Floyd/矩阵运算方便 |
| `V ≤ 10⁵`、`E ≤ 10⁶` | `List<List<Integer>>` | 开发效率高，注意装箱 |
| `V ≥ 10⁶`、`E ≥ 10⁷` | CSR / 前向星 | 纯数组、缓存友好、无对象头 |
| 边需要反复排序/扫描 | 边集数组 | Kruskal、Bellman-Ford |
| 顶点是字符串 | `Map<String, Integer>` 编号 + 数组 | 先离散化，别用字符串当数组下标 |

### 9.2 重复边与多重图

- **去重**：用 `HashSet<Long>` 存 `(long) u * V + v`（无向图再存反向），或对边排序后去重；只保留最小权时用 `Map<Long, Integer>`。
- **不去重的代价**：Dijkstra 多几次松弛（通常无害，但堆更大）；Kruskal 多做几次 `find`；拓扑排序入度重复计数（仍正确）；最短路若要求「边不重复」则必须显式处理多重边。
- **平行边对环检测是陷阱**：按父节点跳过会漏判，按边 id 才对（见 3.1）。

### 9.3 随机游走与 PageRank

PageRank 把网页当点、链接当有向边，一个随机游走者以概率 `d`（通常 0.85）沿出边跳转、以 `1-d` 随机跳转，稳定分布就是排名。工程上用幂迭代：`r = (1-d)/N + d · Aᵀ r`，每轮 `O(E)`，几十轮收敛。它是「图上的特征向量计算」，也是推荐、反欺诈、影响力分析的基础；大规模图上的近似与采样见 [概率与海量数据算法](probabilistic-and-large-scale-data.md)。

### 9.4 图数据库与查询

- **图数据库**（Neo4j 等）用「无索引邻接」（index-free adjacency）：每个节点直接存相邻边的指针，沿一条边走到邻居是 `O(1)`，不像关系库要 join。
- **查询语言**：Cypher（`MATCH (a)-[:KNOWS]->(b)`）、Gremlin；适合多跳关系、路径查询、反欺诈环检测。
- **关系库**：递归 CTE（`WITH RECURSIVE`）能表达可达性，但多跳 join 的代价随深度爆炸；图查询是核心负载时才上专门的图库。
- **选型**：如果只是偶尔做一次 BFS/拓扑，内存里建图就够；如果需要持久化、并发多跳查询、路径模式匹配，才考虑图数据库。

**边界与代价**：图数据库擅长「多跳遍历」，不擅长「全表聚合」；超大规模图（十亿点）单机放不下，要用分布式图计算（Pregel/GraphX）或图分片，而幂律分布会让分区严重倾斜。

---

## 10. 边界与翻车清单

| 场景 | 症状 | 根因 | 修法 |
| --- | --- | --- | --- |
| Dijkstra 遇负权 | 最短路偏大 | 弹出即最终的贪心前提被破坏 | 换 Bellman-Ford/SPFA；DAG 用拓扑松弛 |
| Dijkstra 用 `visited` 提前返回 | 负权下答案错 | `visited` 点被永久冻结 | 非负才用；负权改用标签修正 |
| 0/1 权用普通 BFS | 距离偏大 | 0 权边不该增加层数 | 0-1 BFS（双端队列） |
| BFS 出队才标记 | 队列膨胀、层距错 | 同点被多次入队 | 入队时标记 |
| 非连通图 | 部分点距离为 `INF`、MST 返回 `-1` | 只从单源/单点开始 | BFS/DFS 外层遍历所有点；MST 判连通 |
| 递归 DFS | `StackOverflowError` | 深度 = 最长路径 | 显式栈 / 迭代 / 调 `-Xss` |
| 无向图平行边判环 | 漏判 | 按父节点跳过，两条边都被跳过 | 按父边 id 跳过 |
| 拓扑排序入度更新遗漏 | 误报环或漏点 | 只减了部分出边/忘记孤立点 | 统一在加边时建 `indeg`，逐条出边减 |
| Kahn 用「队列空」判完成 | 漏报环 | 没统计剩余点 | 统计已输出点数，`< V` 即环 |
| Floyd `k` 在内层 | 最短路偏大 | DP 阶段被破坏 | `k` 放最外层 |
| Floyd 初始化 `d[i][i]=INF` | 自身距离错误、负环判据失真 | 空路径长度应为 0 | 初始化 `0`，跑完查 `d[i][i]<0` |
| 并查集忘记路径压缩 | 链式退化，`find` 变 `O(n)` | 只做了 `union` | 压缩 + 按大小合并 |
| 并查集递归 `find` | 爆栈 | 树高 `O(n)` | 迭代路径减半 |
| 带权图用 `int` 存距离 | 溢出成负数 | `INF + w` 或长路径累加 | `long` + `INF/4` |
| 多重边/自环没处理 | MST/拓扑结果异常 | 边语义没统一 | 建图时去重、特判自环 |
| 网格越界/重复访问 | 数组越界、死循环 | 边界检查缺失 | 方向数组 + 访问标记 |
| A* 启发式高估 | 次优解 | `h > h*` | 用曼哈顿/欧氏等可采纳下界 |
| 双向 BFS 固定扩一侧 | 退化成单向 | 没扩小 frontier | 每轮比较两侧大小 |
| 有向图双向 BFS | 搜索方向错 | 没有反图 | 建反图或改单向 |
| 拓扑排序用于有环图 | 输出不全 | DAG 前提不成立 | 先判环，或返回剩余点 |

**再强调三个高频错误**：

1. **「Dijkstra 不能负权」不是实现细节，是算法不变量**：`visited` 版本会错，惰性版本虽可能算对但复杂度退化且负环死循环。
2. **「BFS 求最短路」只对无权图成立**：0/1 权要用 0-1 BFS，正权要用 Dijkstra。
3. **「并查集能删边」是误解**：它只支持合并；删边要离线倒序或换动态树。

---

## 高频追问集

**Q1：邻接表和邻接矩阵怎么选？**
先看稀疏度：`E ≪ V²` 用邻接表（遍历 `O(V+E)`），稠密图或需要 `O(1)` 查边/矩阵运算用矩阵（`O(V²)` 空间、`O(V²)` 遍历）。`V=10⁵` 时矩阵 40GB，直接排除；`V≤2000` 且边密时矩阵反而简单。

**Q2：BFS 为什么能求无权最短路？**
BFS 按距离非降序扩展，队列中最多两个距离层；一个点首次被发现的路径就是最短路径。首次之后不会再出现更短路径。带权图不成立，因为「边数少」不等于「权和小」。

**Q3：多源 BFS 的本质是什么？**
加一个虚拟源连所有源点（0 权边），跑单源 BFS。实现上把所有源距离置 0 一起入队。求的是「到最近源」的距离，复杂度仍 `O(V+E)`。

**Q4：双向 BFS 为什么能加速？什么时候不能用？**
两侧各扩 `d/2` 层，访问量从 `O(b^d)` 降到 `O(b^(d/2))`。要求无权（或等权）、能拿到反向边、每次扩小的一侧；带权图要用双向 Dijkstra，复杂得多。

**Q5：DFS 的三种颜色分别代表什么？为什么能判环？**
白=未发现，灰=在当前递归栈上，黑=已完成。有向图中遇到灰色节点说明有后向边，即环；无向图只有树边和后向边，遇到非父边即环。

**Q6：有向图判环，三色 DFS 和拓扑排序怎么选？**
要定位环上的点用三色 DFS（灰色栈段就是环）；只要判「有没有环」用 Kahn 更稳（无递归、不会爆栈），还能顺便得到拓扑序。两者都是 `O(V+E)`。

**Q7：拓扑排序的两种实现有什么区别？**
Kahn 按入度剥叶子，天然适合判环和字典序最小（换成小顶堆）；DFS 后序逆序更短，但递归深度 `O(V)`，且不能保证字典序最小。

**Q8：拓扑序唯一吗？**
不唯一。唯一的充要条件是 DAG 中存在一条经过所有点的有向路径（哈密顿路径）；否则在某个时刻至少有两个入度为 0 的点可以互换。

**Q9：Dijkstra 为什么不能处理负权？**
它依赖「弹出即最终」：已弹出点的距离不会再被更短路径改写。负权边可以让「尚未弹出的点」绕回来提供更短的路径，破坏这个不变量。反例：`s→a=1、s→b=2、b→a=-2、a→c=1`，正确答案 `dist[c]=1`，`visited` 版 Dijkstra 把 `a` 过早定稿，得到 2。

**Q10：Bellman-Ford 为什么是 `V-1` 轮？**
任何简单最短路最多 `V-1` 条边；第 `i` 轮保证「最多 `i` 条边」的最短路正确，归纳到 `V-1` 轮覆盖所有简单路径。第 `V` 轮还能松弛就说明有负环。

**Q11：SPFA 为什么会被卡？**
它只把被松弛的点入队，最坏情况下每个点反复入队 `O(V)` 次，总代价 `O(VE)`；网格图、特殊构造可以稳定触发。竞赛里「SPFA 已死」就是这个原因；工程上负权稀疏图才考虑。

**Q12：Floyd 为什么 `k` 必须在最外层？**
Floyd 是 DP：第 `k` 轮表示「只允许经过 `0..k` 的中间点」。更新 `d[i][j]` 时，`d[i][k]` 和 `d[k][j]` 必须已经包含「中间点只到 `k-1`」的信息；`k` 在外层才能保证这一点。`k` 在内层时，处理 `(i,j)` 的瞬间这两个值可能还没更新，两个以上中间点的路径会算错。

**Q13：Floyd 怎么判负环？**
跑完后检查 `d[i][i] < 0`。必须先初始化 `d[i][i]=0`（空路径），有负环时绕一圈回来距离为负；负环存在时其他点的全源结果也不可信。

**Q14：A* 的可采纳和一致性有什么区别？**
可采纳：`h(u) ≤ h*(u)`，不高估，保证最优（树搜索，或允许重新打开节点的图搜索）；一致性：`h(u) ≤ c(u,v)+h(v)`，保证 `f` 沿路径不下降、点只需扩展一次。一致性 ⇒ 可采纳，反之不成立；图搜索通常要求一致性（或允许重新打开节点）。

**Q15：Kruskal 和 Prim 怎么选？**
稀疏图/边已排序/需要并行化用 Kruskal（`O(E log E)`，并查集）；稠密图用 Prim（二叉堆 `O(E log V)`，数组版 `O(V²)`）。两者都依赖切分性质，结果的总权相同。

**Q16：MST 和最短路有什么区别？**
MST 最小化「所有选中边的总权」，最短路最小化「源到目标的路径权」。三角形 `1、1、1.5`：MST 总权 2，但 `0→2` 最短路是 1.5。MST 的路径是「瓶颈最短路」（最大边最小），不是「权和最短路」。

**Q17：并查集的复杂度为什么是 `α(n)`？**
路径压缩让树几乎扁平，按大小合并限制树高；Tarjan 证明 `m` 次操作的摊还代价是 `O(m α(n))`。`α` 是反阿克曼函数，实际规模下 `α(n) ≤ 4`（`n` 远小于 `2^65536`），近似常数。

**Q18：并查集能处理删边吗？**
不能直接删。动态连通性只支持加边；删边可以离线倒序（把删除变成加边）或用 Link-Cut Tree。带权并查集还能维护相对关系（比值、敌人关系），但同样不支持分裂。

**Q19：网格图需要建邻接表吗？**
不需要。网格是隐式图，`(r,c)` + 方向数组就是邻居函数，障碍物当删点。这样省掉 `O(mn)` 的边存储，BFS/DFS 仍然是 `O(mn)`。

**Q20：十亿个点的图怎么算最短路？**
单机放不下，要用分布式图计算（Pregel/GraphX）或分片 + 多源/近似算法；精确单源最短路在十亿点上通常不现实，工程上用 Landmark、contraction hierarchies（收缩层次）、A* 等加速，或接受近似。

---

## 参考资料

- Thomas H. Cormen 等，《算法导论》（第 3 版）：第 22 章（BFS、DFS、拓扑排序、强连通分量）、第 23 章（最小生成树、切分性质）、第 24 章（Bellman-Ford、DAG 最短路、Dijkstra、差分约束）、第 25 章（Floyd-Warshall、Johnson）。
- E. W. Dijkstra, *A note on two problems in connexion with graphs*, Numerische Mathematik, 1959：Dijkstra 原始论文。
- R. Bellman, *On a routing problem*, Quarterly of Applied Mathematics, 1958；L. R. Ford Jr., *Network Flow Theory*, 1956：Bellman-Ford 的来源。
- R. W. Floyd, *Algorithm 97: Shortest Path*, CACM, 1962；S. Warshall, *A Theorem on Boolean Matrices*, JACM, 1962。
- P. E. Hart, N. J. Nilsson, B. Raphael, *A Formal Basis for the Heuristic Determination of Minimum Cost Paths*, IEEE Transactions on Systems Science and Cybernetics, 1968：A* 原始论文。
- R. E. Tarjan, *Efficiency of a Good But Not Linear Set Union Algorithm*, JACM, 1975：并查集 `O(m α(n))` 上界。
- J. E. Hopcroft, R. M. Karp, *An n^(5/2) Algorithm for Maximum Matchings in Bipartite Graphs*, SIAM Journal on Computing, 1973。
- G. Malewicz 等, *Pregel: A System for Large-Scale Graph Processing*, SIGMOD, 2010。
- OpenJDK 21 源码（Corretto 21.0.6）`java.base/java/util/PriorityQueue.java`：`offer`、`poll`、`siftUp`、`siftDown`、`heapify`、`grow`。
- 本库：[二叉树遍历与平衡树](trees-traversal-and-balanced-trees.md)、[堆与 Top K](heap-and-top-k.md)、[贪心与回溯](greedy-and-backtracking.md)、[动态规划](dynamic-programming.md)、[概率与海量数据算法](probabilistic-and-large-scale-data.md)。

---

## 附：一页速记

| 算法 | 时间 | 空间 | 一句话 |
| --- | --- | --- | --- |
| BFS | `O(V+E)` | `O(V)` | 队列按层扩，无权最短路 |
| DFS | `O(V+E)` | `O(V)` | 栈/递归深入，三色判环 |
| 拓扑排序（Kahn） | `O(V+E)` | `O(V+E)` | 入度剥叶子，输出不足即环 |
| 拓扑排序（DFS） | `O(V+E)` | `O(V)` | 后序逆序，灰色即环 |
| Dijkstra（堆） | `O((V+E) log V)` | `O(V+E)` | 非负权，弹出即最终 |
| Bellman-Ford | `O(VE)` | `O(V)` | 松弛 `V-1` 轮，第 `V` 轮判负环 |
| SPFA | 最坏 `O(VE)` | `O(V)` | 队列优化，可能被卡 |
| Floyd | `O(V³)` | `O(V²)` | 全源，`k` 最外层 |
| Kruskal | `O(E log E)` | `O(V+E)` | 排序 + 并查集，稀疏图 |
| Prim | `O(E log V)` | `O(V+E)` | 堆，稠密图 |
| 并查集 | `O(α(n))` 摊还 | `O(V)` | 路径压缩 + 按大小 |

六句话记住这篇：

1. **先建模，再选算法**：点是什么、边是什么、有向无向、权正不正，四个问题定方向。
2. **BFS 求无权最短路，DFS 求连通/环/拓扑**；两者都是 `O(V+E)`，区别在扩展顺序与空间形态。
3. **多源 BFS = 虚拟源**；**双向 BFS = 两侧各走一半**，指数变平方根。
4. **拓扑排序 = DAG 线性化**：Kahn 看入度，DFS 看完成时间；字典序最小用 Kahn + 小顶堆。
5. **最短路四件套**：Dijkstra（非负）、Bellman-Ford（负权）、Floyd（全源小图）、A*（有启发式）；负权是 Dijkstra 的红线。
6. **MST 不是最短路**：Kruskal 按边 + 并查集，Prim 按点 + 堆；并查集只合并不删除，`α(n)` 近似常数。

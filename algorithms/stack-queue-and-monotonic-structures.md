# 栈、队列与单调结构：从括号匹配到滑动窗口最大值

> 一句话概括：栈和队列只有「后进先出 / 先进先出」两条规则，但把「延迟结算」藏进栈就得到单调栈，把「窗口淘汰」藏进双端队列就得到单调队列——面试真正考的是这两种衍生结构的**不变式、复杂度证明和边界**，而不是背模板。

预计阅读时间：大约 85 分钟

所属主题：[数据结构与算法常见面试题总结](summary.md)

**版本基线**：JDK 21（LTS）为源码与示例基线，JDK 25 为当前最新 LTS（2025-09 发布）；示例均在 JDK 21.0.6（本机 corretto-21.0.6）上编译运行，源码锚点写作 `类名#方法名`，无法核实的细节标注「待核实」。

---
## 0. 阅读路线

| 读者 | 建议阅读 | 关注点 |
| --- | --- | --- |
| 初级（1 年内） | 1.1~1.4、2.1~2.2、3.1、5.1 | 栈/队列怎么用、括号匹配、滑动窗口模板 |
| 中级（1~3 年） | 1.5~1.6、2.3~2.4、3.2~3.3、4.1~4.6、5.2~5.3 | 循环数组、表达式求值、单调栈不变式 |
| 高级（3 年+） | 4.7~4.8、5.4~5.5、7、8 | 相等元素口径、摊还分析、递归消除、翻车排查 |
| 资深 / 做选型 | 2.5、6、8、高频追问集 | 环形缓冲边界、什么时候不该用单调结构 |

目录：1 栈；2 队列；3 互相实现；4 单调栈；5 单调队列；6 工程应用；7 最小栈与递归消除；8 边界清单；9 高频追问集；10 参考资料；附 一页速记。

---
## 1. 栈：抽象、实现与表达式
### 1.1 抽象定义与两种物理实现
**结论**：栈是只允许在**同一端**插入和删除的线性表，这一端叫栈顶；它只承诺 `push/pop/peek/isEmpty`，换来「最近进入的最先离开」这条强约束。

**机制**：LIFO 是接口语义，不是实现细节。判断某序列能否由栈生成，可用「模拟入栈 + 出栈」在 O(n) 内完成；入栈顺序固定为 `1..n` 时，合法出栈序列数是第 n 个卡特兰数。

| 维度 | 数组栈 | 链式栈 |
| --- | --- | --- |
| 栈顶操作 | 下标 `top++/--`，摊还 O(1) | 头插/头删，严格 O(1) |
| 扩容 | 满时复制，单次 O(n) | 不需要 |
| 内存 | 连续，缓存友好 | 每节点有对象头 + next，缓存不友好 |
| 最坏延迟 | 偶发 O(n) | O(1) |
| 适用 | 绝大多数场景 | 容量剧烈变化、无连续内存、要稳定单次延迟 |

**边界/代价**：栈不支持下标访问和高效查找，`contains` 是 O(n)。「数组实现」不等于「随机访问」——只暴露栈顶，调用方就看不到下标。

**实践/追问**：最小示例 `Deque<Integer> stack = new ArrayDeque<>();`；数组与链表的工程对比见 [数组、链表与双指针](arrays-linked-lists-and-two-pointers.md)。追问「数组栈扩容为何摊还 O(1)」：n 次 push 的总复制量 `1+2+4+…+n < 2n`。
### 1.2 Java 里的栈：Stack vs ArrayDeque
**结论**：`java.util.Stack` 是 JDK 1.0 遗留类，继承 `Vector`，官方 Javadoc 明确建议改用 `Deque`；`ArrayDeque` 是今天做栈的默认选择。

**机制**（JDK 21 源码事实）：

- `Stack` 是 `public class Stack<E> extends Vector<E>`，`@since 1.0`；类注释原文：「A more complete and consistent set of LIFO stack operations is provided by the {@link Deque} interface and its implementations, which should be used in preference to this class.」
- `java.util.Stack#push` 只调用 `Vector#addElement`；`#pop`/`#peek` 都是 `synchronized`，空栈时 `peek` 抛 `EmptyStackException`；`#search` 返回从栈顶起算的 1-based 距离。
- `java.util.Vector#grow` 在 `capacityIncrement <= 0` 时按旧容量翻倍（`ArraysSupport.newLength`），所以 push 也是摊还 O(1)，但扩容要复制整个数组。
- `java.util.ArrayDeque#push` 等价 `addFirst`，`#pop` 等价 `removeFirst`；`#addFirst`/`#addLast` 第一行就是 `if (e == null) throw new NullPointerException()`。
- `ArrayDeque` 用 `head`/`tail` 维护环形数组，`#grow(int needed)` 在容量小于 64 时约翻倍、之后增长 50%，且**永远留一个 null 槽位**（`elements[tail]` 恒为 null）区分满/空。

| 维度 | `Stack` | `ArrayDeque` 作栈 |
| --- | --- | --- |
| 继承 | `extends Vector`，间接实现 `List` | `implements Deque`，不继承 `List` |
| 线程安全 | 单方法 `synchronized`，复合操作仍不安全 | 完全不安全 |
| null | 允许 | 禁止，push null 直接 NPE |
| 空栈 pop | `EmptyStackException` | `NoSuchElementException` |
| 危险 API | `get(i)/add(i,e)/set(i,e)/remove(i)` 都能破坏栈语义 | 只暴露 `Deque` 契约 |
| 性能 | 每个操作带锁 | 无锁、连续数组，通常更快 |

**边界/代价**：`Stack` 的 `synchronized` 只保证单方法原子，`if (!isEmpty()) pop()` 仍可能被插队；继承 `Vector` 后 `add(0,x)` 会把元素塞到栈底，`get(0)` 能直接读栈底——继承破坏封装的经典例子。两版遍历顺序相反（`Stack` 从栈底到栈顶，`ArrayDeque` 从栈顶到栈底），不要把遍历顺序当栈契约。`ArrayDeque` 禁 null 是为了让 `poll()` 返回 null 能可靠表示空。

**实践/追问**：

```java
Deque<Integer> stack = new ArrayDeque<>();
stack.push(1);                     // addFirst(1)
stack.push(2);
System.out.println(stack.pop());   // 2
System.out.println(stack.peek());  // 1
// stack.push(null);               // NullPointerException
// 时间：push/pop/peek 摊还 O(1)；空间 O(n)
```

「为什么不用 Stack」：继承 `Vector` 导致 API 泄漏、全同步、遗留类；「为什么不用 LinkedList 做栈」：节点开销和缓存不友好，详见 [Queue 与 Deque 家族](../backend/java/collections/queue-deque-and-priority-queue.md)。
### 1.3 调用栈、递归与栈溢出
**结论**：方法调用在 JVM 线程栈上分配栈帧，递归深度受 `-Xss` 限制，超过抛 `StackOverflowError`；Java 不做尾调用优化，尾递归也不会自动变循环。

**机制**：每个栈帧含局部变量表、操作数栈、动态链接和返回地址。递归每深入一层压一个帧，帧大小由局部变量数量和编译器布局决定。`StackOverflowError` 是 `Error`，可捕获，但捕获时栈已接近耗尽，继续调用容易再次溢出。

```java
public class StackDepth {
    static int depth;
    static void recurse() { depth++; recurse(); }
    public static void main(String[] args) {
        try { recurse(); }
        catch (StackOverflowError e) { System.out.println("depth=" + depth); }
    }
}
// 时间 O(深度)，空间 O(深度)
```

本机 JDK 21.0.6（macOS arm64）实测：默认 `depth=22008`，`-Xss256k` 时 `depth=1478`。这两个数**不是常量**，会随 JDK、平台、栈帧大小变化；面试只需说明「默认约几千到几万层，取决于 `-Xss` 与帧大小」。

**边界/代价**：`-Xss` 调大只能推迟溢出，不能把「深度与输入规模成正比」的递归变安全；递归转迭代不一定需要显式栈——尾递归可改循环，分治可改自底向上，只有需要回溯状态的递归（树遍历、DFS、表达式求值）才必须用显式栈。捕获 `StackOverflowError` 后不要继续复杂操作，应记录深度/输入规模后返回错误或降级。

**实践/追问**：深层 JSON、长表达式、深链表都是「递归清晰但深度不可控」的典型；工程上给解析器加最大嵌套层数，比无限加大 `-Xss` 更可靠。
### 1.4 括号匹配：从多类型到最长有效括号
**结论**：多类型括号匹配用一个栈存「期望的右括号」，右括号与栈顶比对；最长有效括号用栈存**下标**，把「合法段左边界」也记下来。

**机制（基础版）**：左括号入栈对应的右括号；右括号必须与栈顶相同，否则立即失败；结束后栈必须为空。

```java
static boolean isValid(String s) {
    Deque<Character> st = new ArrayDeque<>();
    for (char c : s.toCharArray()) {
        switch (c) {
            case '(' -> st.push(')');
            case '[' -> st.push(']');
            case '{' -> st.push('}');
            default -> { if (st.isEmpty() || st.pop() != c) return false; }
        }
    }
    return st.isEmpty();
}
// 时间 O(n)，空间 O(n)
```

测试：`"{[()]}" → true`，`"([)]" → false`，`")(" → false`。`")("` 的关键是第一个右括号到来时栈已空，直接失败。

**机制（最长有效括号）**：栈存「未匹配的左括号下标」，预置哑元 `-1` 作为当前合法段左边界。遇到 `)` 先弹栈；弹完栈空说明无匹配，把它自己的下标压入作为新边界；否则 `i - st.peek()` 就是以 `i` 结尾的最长合法长度。

```java
static int longestValidParentheses(String s) {
    Deque<Integer> st = new ArrayDeque<>();
    st.push(-1);
    int best = 0;
    for (int i = 0; i < s.length(); i++) {
        if (s.charAt(i) == '(') {
            st.push(i);
        } else {
            st.pop();
            if (st.isEmpty()) st.push(i);       // 无法匹配，成为新边界
            else best = Math.max(best, i - st.peek());
        }
    }
    return best;
}
// 时间 O(n)，空间 O(n)
```

测试：`"(()" → 2`，`")()())" → 4`，`"" → 0`。

**边界/代价**：只有一种括号时可用计数器把空间降到 O(1)（左 +1、右 -1，中途为负或最终非 0 就失败）；多种括号**不能**只用计数，因为 `([)]` 计数合法但顺序非法。哑元 `-1` 不是可有可无：没有它，从下标 0 开始的合法串无法用 `i - peek()` 计算。空串、全左、全右都要覆盖，全右时 `best` 保持 0。

**实践/追问**：压「期望的右括号」比压左括号少一次分支，失败更快。追问「能否 O(1) 空间」时先反问「几种括号」——一种可以，多种不行。
### 1.5 中缀转后缀与表达式求值
**结论**：Shunting-yard 用一个运算符栈把中缀转成后缀；一元负号是**右结合、优先级最高**的隐藏运算符，必须靠「当前位置是否期望操作数」识别，不能把所有 `-` 当二元减号。

**机制**：读到数字直接入操作数栈；读到运算符时，先弹出栈顶所有「优先级更高，或同优先级且当前左结合」的运算符结算，再压入当前运算符；读到 `)` 弹到 `(` 为止；结束后弹空运算符栈。

| 运算符 | 优先级 | 结合性 | 说明 |
| --- | --- | --- | --- |
| `u`（一元负号） | 3 | 右结合 | 只在期望操作数的位置出现 |
| `*`、`/` | 2 | 左结合 | `100/5/2 = 10` |
| `+`、`-` | 1 | 左结合 | `10-2-3 = 5` |
| `(` | 0 | — | 入栈哨兵，遇 `)` 才弹出 |

完整可运行版本（非负整数、`+ - * /`、括号、空格）：

```java
static int prec(char op) {
    return op == 'u' ? 3 : (op == '*' || op == '/') ? 2
         : (op == '+' || op == '-') ? 1 : 0;
}
static boolean shouldPop(char top, char cur) {
    if (top == 'u') return cur != 'u';          // 一元负号右结合
    int pt = prec(top), pc = prec(cur);
    return pt > pc || (pt == pc && cur != 'u');
}
static void apply(Deque<Long> nums, char op) {
    if (op == 'u') { nums.push(-nums.pop()); return; }
    long b = nums.pop(), a = nums.pop();
    nums.push(switch (op) {
        case '+' -> a + b; case '-' -> a - b;
        case '*' -> a * b; case '/' -> a / b;
        default -> throw new IllegalStateException("op " + op);
    });
}
static long evaluate(String s) {
    Deque<Long> nums = new ArrayDeque<>();
    Deque<Character> ops = new ArrayDeque<>();
    boolean expectOperand = true;
    for (int i = 0; i < s.length(); ) {
        char c = s.charAt(i);
        if (c == ' ') { i++; continue; }
        if (Character.isDigit(c)) {
            long v = 0;
            while (i < s.length() && Character.isDigit(s.charAt(i)))
                v = v * 10 + (s.charAt(i++) - '0');
            nums.push(v); expectOperand = false;
        } else if (c == '(') {
            ops.push(c); expectOperand = true; i++;
        } else if (c == ')') {
            while (ops.peek() != '(') apply(nums, ops.pop());
            ops.pop(); expectOperand = false; i++;
        } else {
            char op = (c == '-' && expectOperand) ? 'u' : c;
            while (!ops.isEmpty() && ops.peek() != '(' && shouldPop(ops.peek(), op))
                apply(nums, ops.pop());
            ops.push(op); expectOperand = true; i++;
        }
    }
    while (!ops.isEmpty()) apply(nums, ops.pop());
    return nums.pop();
}
// 时间 O(n)，空间 O(n)
```

实测：`1+2*3=7`、`10-2-3=5`、`-2+3*(-4)=-14`、`2*-3=-6`、`--3=3`、`-(3+4)*2=-14`、`100/5/2=10`。

**边界/代价**：一元负号只在「期望操作数」时变成 `u`；`2-3` 的 `-` 是二元，`2*-3` 的 `-` 是一元。左结合不能漏，否则 `10-2-3` 会算成 11。除零抛 `ArithmeticException`，整数除法向零截断（`-7/2=-3`）。示例用 `long` 存中间结果，但 `long` 也会溢出；`-2147483648` 会被拆成 `u` + 超过 `int` 的字面量，需按 `long` 解析。只处理非负整数，小数/科学计数法/变量要扩展 tokenizer。

**实践/追问**：后缀求值更简单——数字入栈，遇运算符弹两个（先弹的是右操作数），算完压回；这也是编译器/计算器常先转后缀的原因。追问「为什么不递归下降」：递归下降可读性好但深度受嵌套限制，显式栈无递归深度问题且更易流式解析。
### 1.6 单调栈前置：栈的「延迟结算」
**结论**：栈除了配对，还能「挂起」：把暂时没有答案的元素压入，等新元素到来再结算。单调栈就是在这个思路上加「栈内保持单调」的不变式。

**机制**：以「下一个更大」为例，暴力法对每个 `i` 向右扫描，最坏 O(n²)。维护「还没找到更大值」的下标栈；当 `a[i]` 大于栈顶时，栈顶答案就是 `i`，弹出结算；继续比较新栈顶。每个下标入栈一次、出栈一次，总代价 O(n)。

**边界/代价**：只有「最近依赖」适合栈——后出现的元素先结算，正好对应「右边第一个更大/更小」。左边第一个也能用栈，只是扫描方向和答案时机要调整；任意区间查询栈就不够了。

**实践/追问**：为什么弹出时结算不会漏？如果栈顶 `j` 在 `i` 之前已被某个更大值结算，它早就弹出了；仍留在栈里的 `j`，在 `(j,i)` 之间没有任何元素比 `a[j]` 大，所以 `i` 就是它的第一个更大值。这是第 4 节正确性与复杂度的核心。

---
## 2. 队列：循环数组与环形缓冲
### 2.1 抽象与家族
**结论**：队列一端进、另一端出（FIFO）；双端队列两端都开放；优先队列按优先级出队，不是 FIFO。三者解决不同的顺序问题，不能互相替代。

| 结构 | 出队顺序 | 典型实现 | 核心复杂度 |
| --- | --- | --- | --- |
| `Queue` | 先进先出 | `ArrayDeque`、`LinkedList`、`ArrayBlockingQueue` | offer/poll O(1) |
| `Deque` | 两端进出 | `ArrayDeque`、`LinkedBlockingDeque` | 两端 O(1) |
| `PriorityQueue` | 按优先级（默认最小堆） | 二叉堆 | offer/poll O(log n)，peek O(1) |
| 环形缓冲 | FIFO，有界、可覆盖 | 数组 + head/tail/sequence | O(1)，满时丢弃/覆盖/阻塞 |

**边界/代价**：`Queue` 的 `add/remove/element` 失败抛异常，`offer/poll/peek` 返回特殊值；`ArrayDeque` 禁 null，`LinkedList` 允许 null 但会让 `poll()==null` 的判空语义失真。优先队列细节见 [Queue 与 Deque 家族](../backend/java/collections/queue-deque-and-priority-queue.md)。

**实践/追问**：BFS 用 `Queue`，0-1 BFS 用 `Deque`，任务调度按优先级用 `PriorityQueue`；不要用 `PriorityQueue` 当 FIFO——它的迭代顺序不是插入顺序。
### 2.2 循环数组：head/tail 与三种满/空判定
**结论**：循环数组用固定容量和两个游标，把 enqueue/dequeue 都做到 O(1)，且不搬移元素；真正的难点是**在 `head == tail` 时区分空和满**。

**机制**：把数组看成环，`head` 指向队头，`tail` 指向下一个写入位置；写入后 tail 前进，读出后 head 前进，越界回 0。

```mermaid
flowchart LR
    subgraph ARR["容量 8 的环形数组"]
      direction LR
      A0["0"] --- A1["1"] --- A2["2"] --- A3["3"] --- A4["4"] --- A5["5"] --- A6["6"] --- A7["7"]
    end
    H["head = 6（队头）"] --> A6
    T["tail = 2（下一个写入位）"] --> A2
    A6 -. "已占用：6,7,0,1" .-> A1
```

| 写法 | 空判定 | 满判定 | 额外空间 | 有效容量 | 特点 |
| --- | --- | --- | --- | --- | --- |
| 计数器 `count` | `count == 0` | `count == capacity` | 1 个 int | 等于容量 | 最直观，LeetCode 622 常用 |
| 牺牲一个槽位 | `head == tail` | `(tail + 1) % capacity == head` | 0 | `capacity - 1` | 不用 count，但 `capacity=1` 永远满 |
| 单调游标 | `head == tail` | `tail - head == capacity` | 0 | 等于容量 | 适合 2 的幂 + 位掩码，Disruptor 风格 |

**写法 A：count 计数（LeetCode 622 风格）**

```java
static final class MyCircularQueue {
    private final int[] data;
    private int head, count;
    MyCircularQueue(int k) {
        if (k <= 0) throw new IllegalArgumentException("k must be > 0");
        data = new int[k];
    }
    boolean enQueue(int v) {
        if (isFull()) return false;
        data[(head + count) % data.length] = v; count++; return true;
    }
    boolean deQueue() {
        if (isEmpty()) return false;
        head = (head + 1) % data.length; count--; return true;
    }
    int Front() { return isEmpty() ? -1 : data[head]; }
    int Rear()  { return isEmpty() ? -1 : data[(head + count - 1) % data.length]; }
    boolean isEmpty() { return count == 0; }
    boolean isFull()  { return count == data.length; }
}
// 所有操作 O(1)，空间 O(k)
```

测试：容量 3，依次 `enQueue(1,2,3)` 成功，第 4 个失败；`Rear=3`；`deQueue` 后 `Front=2`，再 `enQueue(4)` 成功，`Rear=4`。

**写法 B：牺牲一个槽位**：`isEmpty: head == tail`，`isFull: (tail + 1) % cap == head`，有效容量 `cap-1`，`capacity=1` 时永远满。无需额外字段，但调用方必须先判空/满。

**写法 C：单调游标 + 2 的幂位掩码**

```java
static final class RingQueue<E> {
    private final Object[] data;
    private final int mask;
    private long head, tail;            // 只增不减的逻辑序号
    RingQueue(int capacity) {
        if (capacity <= 0 || capacity > (1 << 30))
            throw new IllegalArgumentException("capacity out of range");
        int cap = Integer.highestOneBit(Math.max(1, capacity - 1)) << 1;
        data = new Object[cap]; mask = cap - 1;
    }
    boolean offer(E e) {
        Objects.requireNonNull(e);
        if (tail - head == data.length) return false;   // 满
        data[(int) (tail & mask)] = e; tail++; return true;
    }
    @SuppressWarnings("unchecked") E poll() {
        if (head == tail) return null;                  // 空
        int idx = (int) (head & mask);
        E e = (E) data[idx]; data[idx] = null; head++; return e;
    }
    int size() { return (int) (tail - head); }
    int capacity() { return data.length; }
}
// 所有操作 O(1)，空间 O(容量)
```

测试：请求容量 5，实际分配 8；连续 8 次 `offer` 成功，第 9 次失败；随后 `poll` 依次得到 0..7，`size=0`。

**边界/代价**：容量 0 时 `% 0` 会抛 `ArithmeticException`，构造函数必须拒绝 `k <= 0` 或定义「永远满」。Java 的 `%` 对负数返回负值，`(head-1)%cap` 会越界，统一写 `(head-1+cap)%cap`。2 的幂取整会改变容量语义：请求 5 得到 8，有界队列若依赖「最多 5 个」要外包计数或用写法 A。`int` 游标 21 亿次操作后回绕，`tail-head` 差值在未完成元素 < 2^31 时仍正确，但用 `long` 更可读。并发环形队列的 `head/tail` 可能在同一缓存行，产生伪共享；Disruptor 用 padding/sequence 布局解决，不是简单数组能复制的。

**实践/追问**：LeetCode 622 用写法 A 最稳；固定容量高性能场景用写法 C；内存极紧且能接受少一个槽位用写法 B。追问「ArrayDeque 为什么不用计数器」：它用「永远留一个 null 槽位」+ `head == tail` 判空，`#grow` 时再处理环绕；这是库实现选择。
### 2.3 2 的幂与位运算：什么时候值得
**结论**：`i % 2^k` 可用 `i & (2^k - 1)` 代替，前提是容量确实是 2 的幂；这是局部优化，不是循环队列的语义要求。现代 JIT 对「除以常量 2 的幂」也能做强度削减，手写位运算收益没有想象中大。

**机制**：`2^k - 1` 是低 k 位全 1 的掩码，`i & mask` 丢掉高位，等价于对 `2^k` 取模。Disruptor 的 RingBuffer 强制容量为 2 的幂，用序列号 `sequence & (capacity - 1)` 定位槽位，wrap 也可预测。

**边界/代价**：不要照搬「ArrayDeque 容量必须是 2 的幂」。这是 JDK 8 时代不少资料的结论（JDK 8 源码未在本机核对，待核实）；JDK 21 的 `ArrayDeque#inc`/`#dec` 用「自增后越界归零」的条件判断（`if (++i >= modulus) i = 0;`），不再依赖位掩码，容量可以不是 2 的幂。另外 `new ArrayDeque(5)` 在 JDK 21 分配的是 `5+1=6` 个槽位，不是 8。位掩码只适用于非负索引，游标可能为负时用非负逻辑序号更稳。

**实践/追问**：HashMap 的桶索引 `(n-1) & hash` 是同一技巧，前提也是容量为 2 的幂，这也是它扩容翻倍的原因之一。面试要区分「HashMap 为了位掩码」和「ArrayDeque 并不要求」两个结论。
### 2.4 链式队列与双端队列
**结论**：链式队列用 head/tail 两个指针做到 enqueue/dequeue O(1)，没有扩容复制；代价是每节点有对象头和指针，缓存局部性差。绝大多数业务里 `ArrayDeque` 更快，除非需要无界、稳定单次延迟或大量中间删除。

**机制**：单链表保存 `head`（队头）和 `tail`（队尾）；enqueue 在 tail 后接新节点，dequeue 从 head 摘除；哑元头节点可消除空队列的特殊分支。双端队列用双向链表，或在数组上同时维护两端。

| 实现 | 底层 | 有界性 | 并发 | 适用 |
| --- | --- | --- | --- | --- |
| `ArrayDeque` | 循环数组 | 无界（扩容） | 非线程安全 | 单线程栈/队列/双端队列，默认首选 |
| `LinkedList` | 双向链表 | 无界 | 非线程安全 | 频繁中间插入/删除，或必须允许 null |
| `ConcurrentLinkedQueue` | 链表 + CAS | 无界 | 线程安全（弱一致） | 高并发生产者-消费者，`size()` 是 O(n) |
| `ArrayBlockingQueue` | 数组 + 锁 | 有界 | 线程安全 | 需要背压的线程池/生产者-消费者 |
| `LinkedBlockingQueue` | 链表 + 两把锁 | 可选有界 | 线程安全 | 默认 `Integer.MAX_VALUE`，近似无界，慎用 |

**边界/代价**：`LinkedList#get(i)` 是 O(n)，不要当随机访问 List；作为 Deque 用时两端才是 O(1)。`ConcurrentLinkedQueue#size()` 要遍历，O(n)，高频路径用 `isEmpty()` 或外部计数器。`LinkedBlockingQueue` 默认容量 `Integer.MAX_VALUE`，生产长期快于消费会堆到 OOM，生产环境显式传容量。链式节点分散在堆上，cache miss 多；同元素数量下 `ArrayDeque` 通常显著更快。

**实践/追问**：BFS 用 `ArrayDeque`；线程池工作队列用 `ArrayBlockingQueue`/`LinkedBlockingQueue`；需要「多生产者多消费者 + 有界 + 背压」时，阻塞队列比手写循环数组更安全。
### 2.5 环形缓冲的工程意义：日志、指标与 Disruptor
**结论**：环形缓冲的价值不在「环形」，而在「**预分配 + 有界 + 复用 + 无 GC**」：把内存分配从热路径拿掉，用固定容量换可预测延迟。代价是满了必须有策略，且并发实现远比单线程复杂。

**机制**：生产者拿序号，写入 `sequence & mask` 的槽位；消费者按序号读取；生产/消费通过序列号屏障协调，而不是锁整个队列。槽位预先创建，日志事件对象可复用，避免每条日志都 new 对象。

| 场景 | 为什么用环形缓冲 | 满了怎么办 |
| --- | --- | --- |
| 异步日志（Log4j2 AsyncLogger 可选 Disruptor） | 高频短事件，预分配 + 批量消费降低延迟 | 阻塞或丢弃（按配置） |
| 监控指标滑动窗口 | 固定保留最近 N 个采样点，天然环形 | 覆盖最旧点 |
| 高频交易/事件总线（Disruptor） | 单写者、序列号屏障、缓存行填充，追求极低延迟 | 生产者等待最慢消费者 |
| 音视频/网络收包 | 固定 buffer 复用，避免频繁分配 | 丢帧或背压 |

**边界/代价**：环形缓冲天然有界，「无界环形缓冲」自相矛盾；满时的丢弃/覆盖/阻塞必须由业务决定，不能藏在数据结构里。覆盖会丢未消费数据：日志可接受，订单/支付通常不可接受。Disruptor 的快来自「单写者 + 序列号屏障 + 缓存行填充 + 批量」，不是「用了环形数组」；自己抄数组 + 锁，可能还不如 `ArrayBlockingQueue`。Kafka 不用环形缓冲：它要持久化、可重放、按 offset 消费，环形覆盖会破坏未消费数据；Kafka 用分段日志 + 稀疏索引，是另一种取舍。

**实践/追问**：面试问「日志框架为什么用环形队列」，答「预分配减少 GC、固定容量提供背压、批量消费提高吞吐」，再补「代价是满时策略和并发序列号管理的复杂度」。不要把它说成「无限缓冲」。
### 2.6 优先队列只留链接
`PriorityQueue` 是二叉堆，不是 FIFO：`offer`/`poll` O(log n)，`peek` O(1)，迭代顺序不保证有序，不允许 null。适合「动态取最小/最大」「top-k」「Dijkstra」，不适合「按插入顺序消费」。堆的实现、`siftUp/siftDown`、`grow` 细节见 [Queue 与 Deque 家族](../backend/java/collections/queue-deque-and-priority-queue.md)，本文只在 5.3 节拿它和单调队列对比。

---
## 3. 互相实现与手写设计题
### 3.1 两个栈实现队列：摊还 O(1)，不是每次 O(1)
**结论**：`in` 栈接收 push，`out` 栈提供 pop；只有 `out` 为空时才把 `in` 全部倒进去。每个元素最多移动一次，所以 poll 的**摊还**复杂度 O(1)，但单次最坏 O(n)。

**机制**：倒栈把 `in` 的栈顶（最后进入）放到 `out` 的栈底，把 `in` 的栈底（最早进入）送到 `out` 的栈顶——正好是队头。只要 `out` 不空就不能再倒，否则新倒进来的元素会压在旧元素上面，破坏 FIFO。

```java
static final class TwoStackQueue<T> {
    private final Deque<T> in = new ArrayDeque<>();
    private final Deque<T> out = new ArrayDeque<>();
    void offer(T x) { in.push(x); }
    private void transfer() {
        if (out.isEmpty()) while (!in.isEmpty()) out.push(in.pop());
    }
    T poll() { transfer(); return out.pop(); }
    T peek() { transfer(); return out.peek(); }
    boolean isEmpty() { return in.isEmpty() && out.isEmpty(); }
    int size() { return in.size() + out.size(); }
}
// offer O(1)；poll/peek 摊还 O(1)，单次最坏 O(n)；空间 O(n)
```

测试：`offer(1,2,3)` → `poll` 得 1、2；再 `offer(4)` → `poll` 得 3、4；`isEmpty=true`。

**摊还证明（势能法）**：令势能 `Φ = in.size()`。`offer` 实际 1 次 push，势能 +1，摊还代价 2；一次 transfer 移动 k 个元素，实际 k 次，势能 -k，摊还代价 0；`poll` 在 `out` 上 O(1)。n 次操作总代价 O(n)。也可用计数：每个元素一生只经历「进 in、进 out、出 out」三次栈操作。

**边界/代价**：`out` 非空时绝不能 transfer，这是最常见的实现错误。空队列 `poll` 抛 `NoSuchElementException`；要返回 null 就先判空或包 `Optional`。摊还 O(1) 不代表延迟稳定：一次 transfer 可能卡住一次请求，尾延迟敏感的服务直接用 `ArrayDeque`。严格最坏 O(1) 需要更复杂的实时队列（增量转移/调度），面试说清「摊还 vs 最坏」即可。

**实践/追问**：LeetCode 232。追问「为什么两个栈够了」——栈逆序两次就是正序；「能不能用一个栈」——可以，但另一个栈的职责转移到递归调用栈，本质没变。
### 3.2 两个队列实现栈
**结论**：push 可以 O(1)，pop 要把「除最后一个外」的元素搬到另一个队列，因此 O(n)；反过来 push O(n)、pop O(1) 也可以，取决于哪个操作更频繁。

**机制**：push 直接进 `q1`；pop 时把 `q1` 前 `n-1` 个元素移到 `q2`，剩下的最后一个就是栈顶，弹出后交换 `q1/q2`。

```java
static final class TwoQueueStack<T> {
    private Deque<T> q1 = new ArrayDeque<>(), q2 = new ArrayDeque<>();
    void push(T x) { q1.offer(x); }
    T pop() {
        while (q1.size() > 1) q2.offer(q1.poll());
        T top = q1.poll();
        Deque<T> t = q1; q1 = q2; q2 = t;
        return top;
    }
    T top() {
        while (q1.size() > 1) q2.offer(q1.poll());
        T top = q1.poll(); q2.offer(top);   // 放回去，保持原顺序
        Deque<T> t = q1; q1 = q2; q2 = t;
        return top;
    }
    boolean isEmpty() { return q1.isEmpty(); }
}
// push O(1)；pop/top O(n)；空间 O(n)
```

测试：`push(1,2,3)` → `pop=3`、`top=2`、`pop=2`、`pop=1`、`empty=true`。

**边界/代价**：`top()` 不能直接 `pop()` 后丢弃，否则元素就没了；要么把栈顶放回 `q2`，要么先记录再恢复。空栈 `pop` 得到 null（`ArrayDeque.poll`），按题目要求抛异常或返回哨兵。两个队列的 O(n) 是**每次**，不是摊还。一个队列也能实现栈：push 后把前面 `n-1` 个移到队尾，pop 直接取队头，代价同样是 push O(n)。

**实践/追问**：LeetCode 225。面试更常考「两个栈实现队列」，因为摊还分析更有区分度；「两个队列实现栈」主要考边界和 `top` 的实现。
### 3.3 设计循环队列/双端队列（LeetCode 622/641）
**结论**：手写模板是「字段 → 不变式 → 边界 → 复杂度」四步；核心永远是 `head + count` 定位，而不是维护一个会互相干扰的 `tail`。

**机制**：`head` 表示队头下标、`count` 表示元素个数，队尾下标就是 `(head + count) % capacity`。这样不需要区分「tail 指向最后一个元素还是下一个空位」，满/空只看 `count`。

| 操作 | 索引/字段变化 | 前置检查 |
| --- | --- | --- |
| `insertFront(v)` | `head = (head - 1 + cap) % cap; data[head] = v; count++` | `isFull()` |
| `insertLast(v)` | `data[(head + count) % cap] = v; count++` | `isFull()` |
| `deleteFront()` | `head = (head + 1) % cap; count--` | `isEmpty()` |
| `deleteLast()` | `count--`（删前位置 `(head + count) % cap`） | `isEmpty()` |
| `getFront()` | `data[head]` | `isEmpty()` |
| `getRear()` | `data[(head + count - 1 + cap) % cap]` | `isEmpty()` |

**边界/代价**：`k <= 0` 必须拒绝，否则 `% 0` 或「永远满」的语义会把调用方搞疯。`insertFront` 的 `(head-1+cap)%cap` 不能省 `+cap`，Java 负数取模会得到负数。`deleteLast` 建议先算下标再 `count--`，更不容易写错。LeetCode 641 允许用 `ArrayDeque` 直接过题，但面试要求手写时不要调库。

**实践/追问**：先写字段和不变式（「`count` 永远等于有效元素数，`head` 永远指向队头」），再写四个修改操作，最后补 `isEmpty/isFull`；即使某个下标写错，面试官也能看出结构是对的。

---
## 4. 单调栈：把答案延迟到弹出时
### 4.1 核心不变式：栈内单调，弹出即结算
**结论**：单调栈在栈内维护「从栈底到栈顶单调」的候选下标；新元素破坏单调性时，弹出栈顶并结算它的答案。每个元素入栈一次、出栈一次，所以总时间 O(n)。

**机制**：以「下一个严格更大」为例，栈内下标对应的值从栈底到栈顶**严格递减**。新元素 `a[i]` 比栈顶大时，栈顶的「下一个更大」就是 `i`；弹出后继续比较新栈顶，直到栈空或栈顶不再比 `a[i]` 小，再把 `i` 压入。

```mermaid
flowchart TD
    A["i 从 0 到 n-1"] --> B{"栈非空且 a[栈顶] < a[i]?"}
    B -- 是 --> C["弹出 j：i 是 j 右边第一个严格更大值"]
    C --> B
    B -- 否 --> D["压入 i"]
    D --> A
```

```java
Deque<Integer> st = new ArrayDeque<>();      // 存下标，不存值
for (int i = 0; i < n; i++) {
    while (!st.isEmpty() && a[st.peek()] < a[i]) {
        int j = st.pop();
        // 在这里结算 j：i 就是 j 的答案位置
    }
    st.push(i);
}
// 时间 O(n)，空间 O(n)
```

**边界/代价**：只要答案需要距离、宽度、日期差，就必须存下标；存值无法反推位置。求「下一个更大」用递减栈，求「下一个更小」用递增栈；方向写反，弹出条件也反。有的题在**弹出时**结算（下一个更大、每日温度、柱状图），有的题在**压入前**用栈顶结算（上一个更小/更大、股票跨度），模板一样但答案位置不同。弹出后若还要读栈顶（柱状图算宽度），必须保证有哨兵或先判空。

**实践/追问**：为什么弹出时结算不会错？仍留在栈里的 `j`，在 `(j,i)` 之间没有任何元素大于 `a[j]`（否则早被弹出），所以 `i` 是它右边第一个更大值。这个「反证 + 栈不变式」是面试官最想听的解释。
### 4.2 下一个更大元素（LeetCode 496/503）
**结论**：从左到右扫描，维护递减栈；当前元素比栈顶大时，栈顶答案就是当前元素；扫描结束仍留在栈里的元素没有更大值，保持 -1。

```java
static int[] nextGreater(int[] a) {
    int n = a.length;
    int[] res = new int[n];
    Arrays.fill(res, -1);
    Deque<Integer> st = new ArrayDeque<>();
    for (int i = 0; i < n; i++) {
        while (!st.isEmpty() && a[st.peek()] < a[i])
            res[st.pop()] = a[i];
        st.push(i);
    }
    return res;
}
// 时间 O(n)，空间 O(n)
```

测试：`[2,1,2,4,3] → [4,2,4,-1,-1]`。下标 0 和 2 的值都是 2：下标 0 的 2 遇到 4 才结算，中间的下标 1（值 1）先被下标 2 的 2 结算；相等不弹出，所以下标 2 的 2 留到 4。

**边界/代价**：严格更大用 `<`；要「大于等于」改成 `<=`，相等会互相结算。循环数组（503）可遍历 `0..2n-1` 用 `i % n` 取值，只在 `i < n` 时写答案；或遍历两遍、第二遍只结算不压入。没有更大值保留 -1；要返回下标就把 `res` 初始化 -1 后存 `i`。

**实践/追问**：暴力法最坏 O(n²)（递减数组每个都要扫到底）；单调栈把「已确定不可能更早被结算」的元素弹出，总比较次数降到 O(n)。
### 4.3 每日温度（LeetCode 739）
**结论**：和「下一个更大」同一套栈，只是答案不是更大的值，而是距离 `i - j`，所以必须存下标。

```java
static int[] dailyTemperatures(int[] t) {
    int n = t.length;
    int[] res = new int[n];
    Deque<Integer> st = new ArrayDeque<>();
    for (int i = 0; i < n; i++) {
        while (!st.isEmpty() && t[st.peek()] < t[i]) {
            int j = st.pop();
            res[j] = i - j;
        }
        st.push(i);
    }
    return res;
}
// 时间 O(n)，空间 O(n)
```

测试：`[73,74,75,71,69,72,76,73] → [1,1,4,2,1,1,0,0]`。

**边界/代价**：「更暖」是严格大于，用 `<`；同温不算，相等元素保留。最后没有更暖的日子结果是 0（数组默认值），不需要填 -1。改成「更暖或同温」就把 `<` 改 `<=`。这题是「距离型」代表，存温度只能知道「有更暖的」，不知道「哪一天」。

**实践/追问**：面试常追问「为什么存下标不存温度」，答案就是距离；如果只需要「是否存在更暖」，存值也行，但通用模板统一存下标。
### 4.4 柱状图中的最大矩形（LeetCode 84）
**结论**：对每根柱子，向左右扩展到「第一根比它矮的柱子」，宽度是 `right-left-1`；递增栈在弹出时同时确定左右边界。首尾各加高度 0 的哨兵，省掉「栈空」和「收尾清栈」两段特殊逻辑。

```java
static int largestRectangleArea(int[] heights) {
    int n = heights.length;
    int[] h = new int[n + 2];                 // 首尾哨兵
    System.arraycopy(heights, 0, h, 1, n);
    Deque<Integer> st = new ArrayDeque<>();
    int best = 0;
    for (int i = 0; i < h.length; i++) {
        while (!st.isEmpty() && h[st.peek()] > h[i]) {
            int height = h[st.pop()];
            int width = i - st.peek() - 1;    // 弹出后栈顶就是左边界
            best = Math.max(best, height * width);
        }
        st.push(i);
    }
    return best;
}
// 时间 O(n)，空间 O(n)
```

`[2,1,5,6,2,3]` 的关键结算：i=2 弹出下标 1（高 2），面积 `2*(2-0-1)=2`；i=5 弹出下标 4、3，面积 `6*1=6`、`5*(5-2-1)=10`；i=7（右哨兵）弹出 6、5、2，面积 `3*1=3`、`2*4=8`、`1*6=6`；最大值 10。

**边界/代价**：左哨兵保证弹出后栈顶存在，右哨兵保证扫描完所有柱子都被结算；没有哨兵就要写 `st.isEmpty() ? -1 : st.peek()` 和收尾 `while`。相等高度用 `>` 时后一根会把前一根宽度算进去，用 `>=` 会提前弹出前一根；对最大面积两者结果相同，但「每根柱子的最大矩形」口径不同。`height*width` 极端数据可能溢出 `int`，工程代码用 `long`。空数组 `n=0` 时 `h` 长度 2，循环返回 0。

**实践/追问**：这是「最大子矩阵」的基石——每行当 histogram 累加高度，每行跑一次 O(m)，总 O(nm)。哨兵高度 0 是因为柱子高度非负；若高度可能为负，哨兵要改 `-1`。
### 4.5 接雨水：单调栈 vs 双指针（LeetCode 42）
**结论**：单调栈按「水平层」结算，适合讲清水怎么一层层填满，空间 O(n)；双指针按「列」结算，只需左右最大值，空间 O(1)。两者时间都 O(n)，工程优先双指针，面试两种都要会。

**单调栈版本**：维护递减栈。`h[i]` 高于栈顶时，栈顶是谷底，弹出后新栈顶是左边界，`i` 是右边界；这一层水量 `(min(h[left],h[i]) - h[bottom]) * (i-left-1)`。

```java
static int trapStack(int[] h) {
    Deque<Integer> st = new ArrayDeque<>();
    int water = 0;
    for (int i = 0; i < h.length; i++) {
        while (!st.isEmpty() && h[st.peek()] < h[i]) {
            int bottom = st.pop();
            if (st.isEmpty()) break;                 // 没有左边界，接不住水
            int left = st.peek();
            int width = i - left - 1;
            int bounded = Math.min(h[left], h[i]) - h[bottom];
            water += width * bounded;
        }
        st.push(i);
    }
    return water;
}
// 时间 O(n)，空间 O(n)
```

**双指针版本**：`leftMax <= rightMax` 时左边柱子的水量由 `leftMax` 决定（右边至少这么高），可安全结算左列并右移；否则结算右列。

```java
static int trapTwoPointers(int[] h) {
    int l = 0, r = h.length - 1, leftMax = 0, rightMax = 0, water = 0;
    while (l < r) {
        leftMax = Math.max(leftMax, h[l]);
        rightMax = Math.max(rightMax, h[r]);
        if (leftMax <= rightMax) water += leftMax - h[l++];
        else water += rightMax - h[r--];
    }
    return water;
}
// 时间 O(n)，空间 O(1)
```

两者对 `[0,1,0,2,1,0,1,3,2,1,2,1]` 都输出 6。

| 维度 | 单调栈 | 双指针 |
| --- | --- | --- |
| 时间 | O(n) | O(n) |
| 空间 | O(n) | O(1) |
| 结算 | 按水平层，弹出谷底时结算 | 按列，较矮一侧先确定 |
| 额外信息 | 能得到每层水量/区间 | 只能得到总量 |
| 适用 | 要解释「层」或做区间扩展 | 只要总水量、内存敏感 |

**边界/代价**：单调栈用严格 `<`；相等高度不弹出，平台上的水会在右侧更高时一次性结算，结果正确。双指针的 `<=` 放在哪边都行（相等时任选一边），但每次只能移动一侧，不能两边同时结算；示例放左边。空数组、长度小于 3 返回 0；`leftMax - h[l]` 不会为负，因为 `leftMax` 先包含了 `h[l]`；先结算再更新最大值就会算出负数。

**实践/追问**：为什么双指针不知道右边确切最大值也能结算左边？因为 `leftMax <= rightMax` 时，左边列的水位由 `leftMax` 封顶，右边再高也只会让水位更高，不影响这一列的 `min(leftMax,rightMax)=leftMax`。
### 4.6 股票跨度（LeetCode 901）
**结论**：股票跨度是「以今天结尾、价格不超过今天的连续天数」；递减栈存下标，弹出所有 `<=` 今天价格的历史，栈顶就是「上一个严格大于今天」的位置，跨度 `i - 栈顶`。

```java
static int[] stockSpan(int[] prices) {
    int n = prices.length;
    int[] span = new int[n];
    Deque<Integer> st = new ArrayDeque<>();
    for (int i = 0; i < n; i++) {
        while (!st.isEmpty() && prices[st.peek()] <= prices[i]) st.pop();
        span[i] = i - (st.isEmpty() ? -1 : st.peek());
        st.push(i);
    }
    return span;
}
// 时间 O(n)，空间 O(n)
```

测试：`[100,80,60,70,60,75,85] → [1,1,1,2,1,4,6]`。

**边界/代价**：相等价格要弹出（`<=`），因为「不超过今天」包含相等；只算严格小于才改 `<`。第一天没有历史，栈空，跨度 `0-(-1)=1`。这是「上一个更大或相等」的变体，和「下一个更大」方向相反，别把扫描方向搞混。

**实践/追问**：股票跨度可作为在线算法，每来一个价格均摊 O(1) 更新；正好对应监控里「当前值连续多少周期处于区间最大」。
### 4.7 为什么是 O(n)：摊还证明与相等元素
**结论**：单调栈的 O(n) 不是「每次比较 O(1)」推出来的，而是「每个下标最多入栈一次、出栈一次」推出来的；内层 `while` 总迭代不超过 n。

**证明**：外层循环 n 次，每次 `push(i)`，总入栈 n；每次 `while` 迭代执行一次 `pop()`，下标一旦弹出不再入栈，总弹出 ≤ n；因此内层总迭代 ≤ n，总操作 ≤ 2n，时间 O(n)，空间 O(n)。元素之间可能被比较多次（递减序列里新元素要和多个栈顶比较），但每次比较要么伴随弹出，要么是最后一次不弹出的比较；不弹出的比较每次外层最多一次，总比较仍 O(n)。

| 问题 | 弹出条件 | 相等元素 | 结果 |
| --- | --- | --- | --- |
| 下一个严格更大 | `<` | 保留 | 跳过相等 |
| 下一个更大或相等 | `<=` | 弹出 | 相等也算答案 |
| 每日温度（严格更暖） | `<` | 保留 | 同温不算 |
| 股票跨度（≤ 今天） | `<=` | 弹出 | 相等计入跨度 |
| 柱状图最大矩形 | `>` 或 `>=` | 保留/弹出均可 | 最大面积不变，单柱口径变 |
| 接雨水 | `<` | 保留 | 平台在更高处结算，结果正确 |

**边界/代价**：存值不存下标时，相等元素无法区分「哪一个」，也无法算距离。题目要求「每个位置的答案」而不是「全局最大」时，相等口径必须和定义严格对齐，否则会差 1。

**实践/追问**：面试问「每个元素不是可能被多次比较吗，为什么还是 O(n)」，用「入栈 n 次 + 出栈 ≤ n 次」回答，不要只说「每个元素只进一次出一次」而不解释比较次数。
### 4.8 常见变体与选型
**结论**：单调栈解决「最近更大/更小」类问题，四种方向只是扫描顺序和弹出条件不同；「任意区间最值」或「带修改的查询」不适用。

| 问题 | 扫描方向 | 弹出条件 | 答案时机 |
| --- | --- | --- | --- |
| 下一个更小 | 左 → 右 | `a[栈顶] > a[i]` | 弹出时，答案是 `i` |
| 下一个更大 | 左 → 右 | `a[栈顶] < a[i]` | 弹出时，答案是 `i` |
| 上一个更小 | 左 → 右 | `a[栈顶] >= a[i]` | 弹出后，栈顶是答案 |
| 上一个更大 | 左 → 右 | `a[栈顶] <= a[i]` | 弹出后，栈顶是答案 |

**什么时候不该用**：任意区间 `[l,r]` 最值且查询多，用线段树/稀疏表/树状数组；数组动态修改，单调栈答案依赖全量扫描，改后要重算，用线段树/平衡树；只需要全局最大值，一个变量 O(1) 空间；top-k 或动态优先级用堆；流式只需要当前窗口最值用单调队列（第 5 节），不是单调栈。

**实践/追问**：数组已有序时二分/双指针通常更简单（见 [二分与答案空间](binary-search-and-answer-space.md)）；接雨水这类双指针可解的题优先双指针，空间 O(1)。选型核心不是「哪个高级」，而是「查询模式和更新模式」。

---
## 5. 单调队列：滑动窗口的 O(n) 解法
### 5.1 滑动窗口最大值模板（LeetCode 239）
**结论**：双端队列存**下标**，队列里的值从队头到队尾严格递减；队头就是当前窗口最大值。新元素入队前从队尾弹掉所有不大于它的元素，同时从队头弹掉已滑出窗口的下标。

**机制**：窗口右端从 0 扫到 n-1。对每个 `i`：① 队头下标 `<= i-k` 就弹出；② 从队尾弹出所有 `nums[队尾] <= nums[i]` 的下标——它们更小且更早过期，永远不可能再成为最大值；③ 把 `i` 放入队尾；④ `i >= k-1` 时队头就是答案。

```java
static int[] maxSlidingWindow(int[] nums, int k) {
    if (k <= 0 || k > nums.length) return new int[0];
    int n = nums.length;
    int[] res = new int[n - k + 1];
    Deque<Integer> dq = new ArrayDeque<>();
    for (int i = 0; i < n; i++) {
        while (!dq.isEmpty() && dq.peekFirst() <= i - k) dq.pollFirst();
        while (!dq.isEmpty() && nums[dq.peekLast()] <= nums[i]) dq.pollLast();
        dq.offerLast(i);
        if (i >= k - 1) res[i - k + 1] = nums[dq.peekFirst()];
    }
    return res;
}
// 时间 O(n)，空间 O(k)
```

`[1,3,-1,-3,5,3,6,7]`、`k=3` 的关键步骤：i=1 弹掉 0，队列 `[1]`；i=2 队列 `[1,2]`，输出 3；i=4 淘汰 1、弹掉 3 和 2，队列 `[4]`，输出 5；i=6 队列 `[4,6]`，输出 6；i=7 淘汰 4、弹掉 6，队列 `[7]`，输出 7。最终 `[3,3,5,5,6,7]`。

**边界/代价**：`k <= 0` 或 `k > n` 必须提前返回空数组，否则 `n-k+1` 为负，`new int[负数]` 抛异常。顺序必须是「先淘汰队头 → 再弹队尾 → 入队 → 输出」；写反在 `k=1` 时可能把刚加入的元素又淘汰。存下标而不是值，因为要判断「是否滑出窗口」。相等元素从队尾弹出（`<=`），保证队头最新且最大；两种写法结果都对，`<=` 更常见。

**实践/追问**：为什么弹 `<=` 而不是 `<`？相等时保留旧下标也能得到同样最大值，但旧下标更早过期；弹掉它队列更短，且队头是「最新」最大值。
### 5.2 为什么是 O(n)
**结论**：每个下标最多入队一次、从队头出队一次、从队尾出队一次，总操作 O(n)；两个 `while` 合起来不超过 3n 次。

**证明**：`offerLast` 每个 `i` 一次，共 n 次；`pollFirst` 只在下标过期时执行，每个下标最多一次；`pollLast` 只弹比当前小的元素，每个下标最多一次。三种合计 ≤ 3n，均摊 O(1)/元素，总 O(n)。

**边界/代价**：窗口大小不固定（如「和 ≥ target 的最短子数组」）时单调队列仍可用，但窗口收缩逻辑要自己维护；窗口内的值会修改时单调队列失效，需要更复杂的数据结构。

**实践/追问**：面试官常把「每个元素最多进一次出一次」当答案；补一句「两个 while 的摊还分析」更有说服力。
### 5.3 与堆解法 O(n log k) 对比
**结论**：堆也能做：最大堆 + 懒删除过期下标，时间 O(n log k)。单调队列利用窗口滑动的单调性把 log 去掉，是更优解；但堆适用范围更广。

| 维度 | 单调队列 | 堆（`PriorityQueue`） |
| --- | --- | --- |
| 时间 | O(n) | O(n log k) |
| 空间 | O(k) | O(k)（懒删除可能更多） |
| 过期处理 | 队头直接淘汰 | 堆顶过期才弹，可能堆积 |
| 适用 | 固定窗口 max/min | 动态 top-k、任意优先级、第 k 大 |
| 实现 | 双端队列 + 两个 while | 堆 + 懒删除 |
| 常数 | 小 | sift 开销 |

**边界/代价**：堆的懒删除不及时清理会让空间退化到 O(n)；单调队列长度严格 ≤ k，空间更有保证。k 会变化或需要「窗口内第 k 大」时，单调队列不够，必须用堆/有序结构。

**实践/追问**：面试先写单调队列，再提「堆也能做，O(n log k)，但没必要」；追问「数据流 + 动态 k」时承认堆/平衡树更合适。
### 5.4 单调队列优化 DP（一句话）
当 DP 转移形如 `dp[i] = max/min { dp[j] + w(j) }`，且 `j` 被限制在长度为 k 的滑动窗口内，可以用单调队列维护窗口内 `dp[j]` 的最值，把 O(nk) 降到 O(n)；典型题「跳跃游戏 VI」。前提是 `w(j)` 不依赖 `i`（或可分离），否则队列单调性被破坏。详见 [动态规划](dynamic-programming.md)。

**边界/代价**：`w(i,j)` 不满足可分离性时单调队列不适用，可能需要斜率优化/凸包；窗口左右端点都单调移动时仍可用双端队列，但入队时机要跟 DP 计算顺序一致。
### 5.5 边界清单
- `k=1`：每个元素自己就是最大值；检查「先淘汰队头」不会误删当前元素。全部相等：`<=` 会弹掉旧元素，队列始终只有一个下标，输出正确。
- 严格递减：队列积累 k 个下标，队头逐个过期，输出每个窗口队头。`k > n`：返回空数组或按题意返回整个数组最大值，不要直接算 `n-k+1`。
- 窗口大小动态变化：过期条件从 `i-k` 变成左边界 `l`，需自己维护。多线程：`ArrayDeque` 非线程安全；每线程一个队列，或外部加锁。

---
## 6. 工程应用：从解析器到监控告警
### 6.1 解析器与括号
**结论**：所有「嵌套结构」的解析都可以用栈：左括号/开标签入栈，右括号/闭标签出栈校验；表达式解析还需要运算符栈。显式栈的好处是深度可控，不会因输入嵌套过深而栈溢出。

**机制**：JSON/XML 解析器可用递归下降，也可用「状态机 + 栈」；编译器解析表达式时，运算符栈负责优先级，操作数栈负责中间结果。浏览器解析 HTML 的标签栈也是同一类结构（容错规则更复杂）。

**边界/代价**：显式栈把递归深度转移到堆，深度仍受内存限制，但比线程栈大得多；仍应设置最大嵌套层数，防止恶意输入打爆内存。递归下降可读性更好，适合语法层次浅、输入可信的场景。

**实践/追问**：括号匹配和表达式求值的共同点是「最近依赖」：后打开的先关闭，后压入的运算符先结算。
### 6.2 浏览器前进后退与撤销栈
**结论**：浏览器历史是两个栈：`back` 存过去，`forward` 存未来；访问新页面时把当前页压入 `back` 并清空 `forward`。撤销/重做是同一模型，只是「页面」换成「命令」。

```java
static final class BrowserHistory {
    private final Deque<String> back = new ArrayDeque<>();
    private final Deque<String> forward = new ArrayDeque<>();
    private String current;
    BrowserHistory(String homepage) { current = homepage; }
    void visit(String url) {
        back.push(current); current = url; forward.clear();  // 新访问截断前进
    }
    String back(int steps) {
        while (steps-- > 0 && !back.isEmpty()) {
            forward.push(current); current = back.pop();
        }
        return current;
    }
    String forward(int steps) {
        while (steps-- > 0 && !forward.isEmpty()) {
            back.push(current); current = forward.pop();
        }
        return current;
    }
}
// visit 通常 O(1)，清空 forward 最坏 O(n)；back/forward O(steps)；空间 O(历史长度)
```

测试：从 `a.com` 访问 `b.com`、`c.com`，`back(1)=b.com`、`back(1)=a.com`、`forward(1)=b.com`；访问 `d.com` 后 `forward(2)=d.com`（前进历史被清空），`back(5)=a.com`（步数被截断）。

**边界/代价**：`visit` 必须清空 `forward`，否则会前进到已被新访问截断的页面。`steps` 大于历史长度要截断，不能抛异常；`back(0)/forward(0)` 返回当前页。历史无限增长会吃内存，生产浏览器会限制条数或落盘。撤销栈要区分「可撤销命令」和「已提交状态」，命令模式常用 `execute/undo`。

**实践/追问**：两个栈的「清空 forward」语义直观；若历史很长且要持久化，双向链表 + 当前节点更合适。`ArrayDeque#clear` 是 O(n) 清空数组，也可以直接换一个新栈。
### 6.3 监控告警：连续增长与区间峰值
**结论**：监控里的「当前值连续多少周期处于区间最大」可以用股票跨度（单调栈）；「最近 N 个周期峰值」用滑动窗口最大值（单调队列）；如果只是「连续上涨了几个周期」，一个计数器就够了，不需要单调结构。

| 需求 | 结构 | 每次更新 | 说明 |
| --- | --- | --- | --- |
| 连续上涨天数 | 计数器 | O(1) | `today > yesterday ? count+1 : 0` |
| 当前值在最近多少周期内最大 | 单调栈（股票跨度） | 摊还 O(1) | 弹出所有 ≤ 当前值的旧点 |
| 最近 N 个周期峰值 | 单调队列 | 摊还 O(1) | 窗口固定，队头即峰值 |
| 上一次超过当前值的时间 | 单调栈（previous greater） | 摊还 O(1) | 弹出后栈顶就是答案 |

`previousGreater` 的实现与 4.6 的股票跨度同构：`while (v[st.peek()] <= v[i]) st.pop(); res[i] = st.isEmpty() ? -1 : st.peek();`。测试 `[1,2,3,2,4,3] → [-1,-1,-1,2,-1,4]`。

**边界/代价**：监控数据是流式的，单调栈会无限增长（严格递减序列）；生产上要限制栈深度或改用固定窗口的单调队列。相等值口径要跟告警规则一致：`<=` 弹相等点，`<` 保留，「不低于」和「严格大于」是两种规则。指标回填/乱序到达会破坏「只看最近」的假设，需要按时间窗重算。

**实践/追问**：面试问「监控告警怎么用单调栈」时先澄清需求是「连续增长」还是「区间最大」；前者计数器，后者才需要单调结构。这种澄清本身就是加分项。
### 6.4 消息队列与 BFS 队列
**结论**：BFS 用 FIFO 队列保证按层访问；0-1 BFS 用双端队列，权 0 的边放队头、权 1 的放队尾；Dijkstra 用优先队列。三者都是「队列 + 不同出队顺序」。

| 算法 | 容器 | 出队顺序 | 适用 |
| --- | --- | --- | --- |
| BFS | `Queue`（`ArrayDeque`） | FIFO | 无权图最短路、层序遍历 |
| 0-1 BFS | `Deque` | 0 边队头、1 边队尾 | 边权只有 0/1 的图 |
| Dijkstra | `PriorityQueue` | 当前距离最小 | 非负权图 |

**边界/代价**：BFS 的 `ArrayDeque` 用 `offer/poll`，不要用 `push/pop`（那是栈）；0-1 BFS 的 `addFirst/addLast` 写反会退化成普通 BFS。消息队列的「队列」是持久化/跨进程的，和内存队列不是一回事；内存队列只负责进程内解耦，持久化、重试、顺序语义要靠 Kafka/RocketMQ 等（BFS/最短路细节见 [图算法](graph-algorithms.md)）。

**实践/追问**：线程池工作队列、生产者-消费者、BFS 都是队列，但语义不同：线程池关心阻塞/背压，BFS 关心访问顺序，消息队列关心持久化和投递语义。选型先问「队列在哪里、失败了怎么办」。
### 6.5 选型：什么时候不该用栈/队列
| 需求 | 首选 | 不该用 |
| --- | --- | --- |
| 最近依赖、嵌套、撤销 | `ArrayDeque` 作栈 | 递归（深度不可控时） |
| FIFO、层序、缓冲 | `ArrayDeque`/环形缓冲 | `Stack`（遗留、同步） |
| 固定窗口最值 | 单调队列 | 每次排序/堆（O(n log k)） |
| 最近更大/更小 | 单调栈 | 暴力 O(n²) |
| 全局最值 | 一个变量 | 单调栈/堆 |
| 任意区间最值、带修改 | 线段树/树状数组 | 单调栈 |
| top-k、动态优先级 | 堆 | 单调队列 |
| 随机访问、按下标删除 | `ArrayList`/`LinkedList` | 栈/队列 |
| 多线程生产消费 | `BlockingQueue` | `ArrayDeque` |

**资深判断**：数据结构的「高级」不等于「更适合」。单调栈/单调队列的优势是 O(n) 和低常数，代价是「只能回答特定模式的问题」；查询模式不匹配时，堆/线段树/哈希表反而更简单、更可维护。能说出「这个场景我不该用单调栈」比多背一个模板更有价值。

---
## 7. 最小栈、栈排序与递归消除
### 7.1 最小栈：辅助栈
**结论**：两个栈，一个存数据，一个存「当前最小值」；每次 push 都把 `min(x, 当前最小值)` 压入辅助栈。所有操作 O(1)，额外空间 O(n)。

```java
static final class MinStack {
    private final Deque<Integer> data = new ArrayDeque<>();
    private final Deque<Integer> mins = new ArrayDeque<>();
    void push(int x) {
        data.push(x);
        mins.push(mins.isEmpty() ? x : Math.min(x, mins.peek()));
    }
    void pop() { data.pop(); mins.pop(); }
    int top() { return data.peek(); }
    int getMin() { return mins.peek(); }
}
// push/pop/top/getMin 均 O(1)，空间 O(n)
```

测试：push 5、2、7、1 后 `getMin=1`；pop 后 `getMin=2`、`top=7`。

**边界/代价**：辅助栈必须**每次 push 都压**，不能只在更小时压；否则 pop 掉当前最小值后无法恢复上一个最小值（除非 pop 时额外判断，逻辑更绕）。空栈 `pop/top/getMin` 抛 `NoSuchElementException`。额外 O(n) 空间；元素多、内存敏感时考虑差值法。

**实践/追问**：LeetCode 155。追问「能不能用一个栈」——可以，用差值法；但差值法有溢出和可读性问题，工程上辅助栈更稳。
### 7.2 最小栈：差值法
**结论**：只用一个栈存「当前值与当前最小值的差」，用一个变量维护当前最小值；差为负说明新值更小，需要更新最小值。空间 O(1)（不算栈本身），但必须用 `long` 存差值，否则 `MAX_VALUE - MIN_VALUE` 溢出。

```java
static final class MinStackDiff {
    private final Deque<Long> diff = new ArrayDeque<>();
    private long min;
    void push(int x) {
        if (diff.isEmpty()) { min = x; diff.push(0L); }
        else { diff.push((long) x - min); if (x < min) min = x; }
    }
    int pop() {
        long d = diff.pop();
        if (d < 0) { int oldMin = (int) min; min = min - d; return oldMin; }
        return (int) (min + d);
    }
    int top() {
        long d = diff.peek();
        return d < 0 ? (int) min : (int) (min + d);
    }
    int getMin() { return (int) min; }
}
// push/pop/top/getMin 均 O(1)，额外空间 O(1)
```

测试：push `Integer.MAX_VALUE`、`Integer.MIN_VALUE`、0 后 `getMin=Integer.MIN_VALUE`；连续 pop 得到 0、`Integer.MIN_VALUE`、`Integer.MAX_VALUE`。

**边界/代价**：必须用 `long`，`int` 差值在 `MAX_VALUE - MIN_VALUE` 时溢出，`min + d` 也会错。元素是 `long` 时差值可能超出 `long`，差值法失效，用辅助栈或 `BigInteger`。可读性差、调试困难；除非明确要求 O(1) 额外空间，否则不推荐。`pop` 顺序不能错：先判断 `d < 0`，再还原 `min`。

**实践/追问**：面试先写辅助栈，再补「差值法省空间但要用 long 防溢出」。追问「为什么差值为负代表新最小值」，画数轴：`diff = x - min`，`x < min` 时 diff 为负，且 `min - diff = 旧 min`。
### 7.3 栈排序
**结论**：只能用栈操作时，用递归「先排剩余元素，再把当前元素插入正确位置」；时间 O(n²)，递归深度 O(n)。允许额外空间时直接 `Collections.sort` 是 O(n log n)，但那就不是「栈排序」题了。

```java
static void sortStack(Deque<Integer> st) {
    if (st.isEmpty()) return;
    int top = st.pop();
    sortStack(st);
    insertSorted(st, top);
}
static void insertSorted(Deque<Integer> st, int x) {
    if (st.isEmpty() || x < st.peek()) { st.push(x); return; }
    int top = st.pop();
    insertSorted(st, x);
    st.push(top);
}
// 时间 O(n²)，空间 O(n)（递归栈）
```

测试：`3,1,4,1,5,9,2,6` 依次 push 后排序，从栈顶到栈底为 `1,1,2,3,4,5,6,9`（升序弹出）。

**边界/代价**：递归深度等于栈大小，n 很大会 `StackOverflowError`；工程用显式栈或直接排序。`x < st.peek()` 让小的在上，弹出升序；反过来是降序。重复元素用 `<` 而不是 `<=`，相等元素相邻，稳定性取决于实现。

**实践/追问**：这题展示「递归 + 栈操作」的组合，不是生产排序方案；追问「有没有更快」时答「允许额外空间可归并/快排 O(n log n)，但题目限制只能用栈」。
### 7.4 用栈模拟递归
**结论**：递归转迭代的通用套路是「显式保存递归帧」：帧里放当前节点/状态/局部变量；循环里「深入」时压帧，「回溯」时弹帧。树的中序遍历是最经典的例子。

```java
static List<Integer> inorder(TreeNode root) {
    List<Integer> res = new ArrayList<>();
    Deque<TreeNode> st = new ArrayDeque<>();
    TreeNode cur = root;
    while (cur != null || !st.isEmpty()) {
        while (cur != null) { st.push(cur); cur = cur.left; }
        cur = st.pop();
        res.add(cur.val);
        cur = cur.right;
    }
    return res;
}
// 时间 O(n)，空间 O(h)，h 为树高
```

**边界/代价**：中序/前序/后序的差异在访问时机和右子树处理；后序要记录「右子树是否已访问」，帧里加状态位。显式栈把深度转移到堆，上限更大，但仍受内存限制；恶意深链要限制。代码比递归长、可读性差，只在深度不可控或需要暂停/恢复时值得。

**实践/追问**：树遍历的递归/迭代对比、Morris 遍历（O(1) 空间）见 [树与二叉树专题](trees-traversal-and-balanced-trees.md) 的「迭代遍历」一节；这里只强调「栈帧 = 局部变量 + 返回位置」。追问「递归为什么能改成栈」，答「递归的执行状态就是栈帧，显式栈只是把 JVM 调用栈搬到堆上」。

---
## 8. 边界与翻车清单

| 现象 | 根因 | 修复/规避 |
| --- | --- | --- |
| `Stack.pop()` 空栈抛 `EmptyStackException` | `Stack#peek` 显式检查 `len == 0` | 先 `isEmpty()`，或改用 `Deque#poll` 返回 null |
| `ArrayDeque.pop()` 空栈抛 `NoSuchElementException` | `removeFirst` 契约是「空则抛」 | 用 `pollFirst`；不要在空栈上 pop |
| `ArrayDeque.push(null)` 抛 NPE | `addFirst` 第一行 null 检查 | 用哨兵/Optional；或明确改用 `LinkedList` 并处理 null 语义 |
| 循环队列容量 0 时 `% 0` 崩溃 | 构造时没校验 `k > 0` | 拒绝 `k <= 0`，或定义「容量 0 永远满」 |
| 满/空都 `head == tail`，互相覆盖 | 没有 count 或牺牲槽位 | count、牺牲一个槽位、单调游标差值三选一 |
| `insertFront` 在 `head=0` 时越界 | Java 负数取模返回负数 | `(head - 1 + cap) % cap` |
| 单调栈存了值，算不出距离/宽度 | 值无法反推下标 | 存下标；需要值时用 `a[st.peek()]` |
| 相等元素导致答案差 1 | `<`/`<=` 与定义不一致 | 先写清「严格/非严格」，再选条件 |
| `k > n` 时 `new int[n-k+1]` 异常 | 没有边界检查 | `k <= 0` 或 `k > n` 时直接返回空数组 |
| `k=1` 时滑动窗口结果错 | 弹队尾/入队顺序反了 | 先淘汰过期队头 → 弹队尾 → 入队 → 输出 |
| 说「两个栈实现队列每次 O(1)」 | 把摊还当最坏 | 明确「摊还 O(1)，单次最坏 O(n)」 |
| `Stack` 里混入 `add(0,x)`，栈序错乱 | 继承 `Vector` 暴露下标 API | 用 `Deque` 作栈，不暴露 List 方法 |
| 深链/深 JSON 栈溢出 | 深度与输入成正比 | 显式栈/迭代；限制输入深度；`-Xss` 只止血 |
| 柱状图 `height*width` 溢出 | `int` 乘法 | 用 `long`，或先判断范围 |
| `10-2-3` 算成 11 | 同优先级没有左结合弹出 | `shouldPop` 同优先级且非右结合时弹出 |
| `-2*3` 算错 | 一元负号当二元减号 | `expectOperand` 识别一元，优先级最高、右结合 |
| `ArrayDeque` 多线程丢元素 | 非线程安全 | `BlockingQueue`/`ConcurrentLinkedQueue`，或外部加锁 |

**排查顺序**（答案不对时）：① 手算小例子，确认「严格/非严格」「窗口边界」「下标/值」口径；② 检查空/满分支（空时 pop、满时 push、容量 0、k > n）；③ 检查需要距离/宽度/日期差时是否存了下标；④ 检查顺序（先淘汰过期、再弹队尾、再入队；先弹栈、再读栈顶）；⑤ 检查相等元素 `<`/`<=`；⑥ 最后怀疑复杂度，确认内层是否摊还 O(1)。

---
## 9. 高频追问集

**Q1：为什么 Java 官方推荐 `ArrayDeque` 替代 `Stack`？**
`Stack` 继承 `Vector`，把 `List` 下标 API 暴露给调用方（`add(0,x)` 能破坏栈序），且每个方法 `synchronized`；`ArrayDeque` 用循环数组，无锁、连续内存、两端 O(1)，并明确禁 null，空值语义清晰。`Stack` 只剩老代码兼容价值。

**Q2：`ArrayDeque` 为什么不允许 null？内部数组需要是 2 的幂吗？**
禁 null 是为了让 `poll()/peek()` 返回 null 能唯一表示「空」；允许 null 就无法区分「空队列」和「队头是 null」。JDK 21 的 `ArrayDeque` **不要求**容量是 2 的幂：`#inc`/`#dec` 用越界归零的条件判断，`#grow` 按需扩容；「必须 2 的幂」是 JDK 8 时代部分资料的旧口径。

**Q3：两个栈实现队列，为什么说摊还 O(1)？最坏呢？**
每个元素最多进 `in` 一次、进 `out` 一次、出 `out` 一次，总操作 O(n)；势能法 `Φ=in.size()` 可算出每次摊还 O(1)。但一次 transfer 可能移动 n 个元素，单次 poll 最坏 O(n)；尾延迟敏感场景直接用一个队列。

**Q4：单调栈为什么 O(n)？元素不是可能被多次比较吗？**
关键不是比较次数，而是入栈/出栈次数：每个下标入栈一次、出栈至多一次，内层 `while` 每次迭代都伴随一次弹出，总迭代 ≤ n；不弹出的比较每次外层最多一次。总操作 ≤ 2n。

**Q5：单调栈存值还是存下标？**
优先存下标。答案涉及距离、宽度、日期差、窗口过期时必须知道位置；存值无法反推。即使只需值，存下标也能统一处理相等元素和重复值。

**Q6：柱状图最大矩形为什么要加哨兵？不加会怎样？**
左哨兵保证弹出后栈顶一定存在，可直接算 `i - st.peek() - 1`；右哨兵保证扫描结束所有柱子都被弹出结算。不加就要处理「栈空」和「收尾清栈」两段特殊逻辑，容易漏掉最后一根柱子。

**Q7：接雨水用单调栈还是双指针？**
只要总水量、内存敏感用双指针：O(n) 时间、O(1) 空间、代码短。需要解释「水一层层怎么填」或需要每层水量/区间信息用单调栈：O(n) 时间、O(n) 空间。面试先写双指针，再补单调栈思路。

**Q8：滑动窗口最大值为什么不用堆？O(n) 怎么来的？**
堆是 O(n log k)，懒删除还可能堆积过期元素；单调队列利用「窗口滑动时比当前元素小的旧元素永远不会再成为最大值」的单调性，每个下标最多入队/出队一次，总 O(n)。k 动态变化或需要第 k 大时，堆/平衡树才更合适。

**Q9：循环队列怎么区分满和空？三种写法怎么选？**
① 额外 `count`：空 `count==0`、满 `count==cap`；② 牺牲一个槽位：空 `head==tail`、满 `(tail+1)%cap==head`；③ 单调游标：空 `head==tail`、满 `tail-head==cap`，配 2 的幂位掩码。LeetCode 622 用 ① 最稳；固定容量高性能用 ③；内存极紧且能接受少一个槽位用 ②。

**Q10：最小栈差值法有什么坑？为什么用 `long`？**
差值 `x-min` 可能超出 `int`（`MAX_VALUE-MIN_VALUE` 约 42.9 亿），用 `int` 会溢出，导致 `pop` 还原错误最小值；必须用 `long`。元素本身是 `long` 时差值法可能溢出 `long`，应改用辅助栈。差值法可读性差，工程优先辅助栈。

**Q11：递归转迭代的通用套路是什么？**
把递归帧显式化：栈里存「当前节点 + 状态/局部变量」；能深入就压帧，不能深入就弹帧处理。树的中序是「一路向左压栈，弹出访问，转向右子树」；后序要额外状态位标记右子树是否已访问。显式栈把深度从线程栈搬到堆，但仍要限制输入深度。

**Q12：什么时候不该用单调栈/单调队列？**
需要任意区间最值、带修改查询、top-k、动态优先级时不该用：单调结构只回答「最近的更大/更小」或「固定窗口最值」，且依赖全量扫描。用线段树/稀疏表/堆更合适。另一个常见错误是「只需要全局最大值」却上单调栈——一个变量就够。

---
## 10. 参考资料

- JDK 21 源码（本机 `corretto-21.0.6` 的 `src.zip`）：`java.base/java/util/ArrayDeque.java`、`Stack.java`、`Vector.java`、`Deque.java`、`PriorityQueue.java`；本文锚点均来自这份源码。
- Oracle JDK 21 API 文档：[`ArrayDeque`](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/ArrayDeque.html)、[`Deque`](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/Deque.html)、[`Stack`](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/Stack.html)、[`PriorityQueue`](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/PriorityQueue.html)。
- Thomas H. Cormen et al., *Introduction to Algorithms*（《算法导论》）第 10 章「基本数据结构」：栈、队列、链表、有根树。
- LeetCode：20、32、150、155、225、232、239、496/503、739、84、42、901、622/641、1696。
- LMAX Disruptor 论文：*Disruptor: High Performance Alternative to Bounded Queues for Exchanging Data Between Concurrent Threads*（2011），环形缓冲 + 序列号屏障的工程背景。
- Log4j2 文档：Async Loggers（可选 Disruptor 实现）与环形队列的取舍，具体版本行为以官方文档为准；JVMS 第 2.6 节「Frames」定义了栈帧结构。

---
## 附：一页速记

| 模板 | 关键代码骨架 | 复杂度 | 一句话 |
| --- | --- | --- | --- |
| 括号匹配 | 左括号压「期望的右括号」，右括号比对栈顶 | O(n)/O(n) | 空栈遇右括号立即失败 |
| 表达式求值 | 运算符栈 + 操作数栈，一元负号标记 `u` | O(n)/O(n) | 同优先级左结合要弹出 |
| 两栈队列 | `in` 进、`out` 出，`out` 空才倒 | 摊还 O(1)/O(n) | 单次最坏 O(n) |
| 单调栈 | 栈内单调，弹出时结算 | O(n)/O(n) | 每个下标进出各一次 |
| 下一个更大 | `while (a[top] < a[i]) res[pop]=a[i]` | O(n)/O(n) | 相等不弹（严格更大） |
| 柱状图 | 递增栈 + 首尾 0 哨兵，`width=i-st.peek()-1` | O(n)/O(n) | 弹出后栈顶是左边界 |
| 接雨水（栈） | 弹出谷底，`min(left,right)-bottom` × 宽度 | O(n)/O(n) | 按水平层结算 |
| 接雨水（双指针） | 较矮一侧先结算，`leftMax/rightMax` | O(n)/O(1) | 只要总量优先双指针 |
| 股票跨度 | 弹出 `<=` 当前值，`i - 栈顶` | O(n)/O(n) | 相等计入跨度 |
| 滑动窗口最大值 | 双端队列存下标，值递减，队头淘汰 | O(n)/O(k) | 先淘汰队头再弹队尾 |

五句话记住全文：① 栈是最近依赖，队列是先后顺序，所有衍生结构都只是在这两条规则上加不变式；② 单调栈的核心是「弹出时结算」，仍留在栈里的元素在它和新元素之间没有更大的值；③ 单调队列的核心是「过期 + 淘汰」，队头管窗口过期，队尾管「比当前小的永远没用」；④ 循环队列的难点不是环，是满/空判定，count、牺牲槽位、单调游标三选一；⑤ 选型看查询模式，最近更大/更小用单调栈，固定窗口最值用单调队列，任意区间/带修改用线段树，top-k 用堆。

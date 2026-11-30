# 限流、熔断与降级：分布式系统的过载保护

> 一句话概括：限流管「进来多少」，熔断管「还要不要调」，降级管「调不成给什么」，隔离管「别互相拖累」——
> 四者加上自适应过载保护，构成微服务在流量洪峰与依赖故障下的完整防线；本文讲清每道防线的机制、源码、边界与选型。

预计阅读时间：大约 95 分钟

所属主题：[分布式系统常见面试题总结](summary.md)

本文以 **Sentinel 1.8.x**（源码锚点按 `1.8.6` tag 核实）、**Resilience4j 2.x**（要求 Java 17）、**Guava 33.x `RateLimiter`**（至今仍标注 `@Beta`）、**Redis 7.x**、**Spring Boot 3.x** 为基线。源码锚点用 `类名#方法名` 标注，版本差异单独说明。一个重要的版本注记：Sentinel 当前开发分支已把 1.8.x 的 `RateLimiterController` 重构为 `ThrottlingController`（源码注释 `@since 2.0`，"Refactored from legacy RateLimitController of Sentinel 1.x"），本文匀速排队一节以 1.8.x 的 `RateLimiterController` 为准。总结文档给结论，本文给机制与证据：每个机制按「结论 → 机制 → 边界/代价 → 实践/追问」展开。

---

## 0. 阅读路线

| 读者 | 建议阅读 | 关注点 |
| --- | --- | --- |
| 初级（1 年内） | 1、2.1、2.4、5.1~5.2、6.1~6.2、9.1 | 雪崩是什么、四种限流算法的直观区别、熔断三态、降级长什么样、429 怎么回 |
| 中级（1~3 年） | 全部，重点 2.2~2.3、3.1、4.2、5.3~5.4、7 | `LeapArray` 格子划分、Guava 预消费、Redis+Lua 原子计数、两套熔断器配置、隔离选型 |
| 高级（3 年+） | 2.2、3.2、4.4~4.5、5.5、8、9.3~9.4 | 滑动窗口的峰值边界（格子只改形状不改峰值）、冷启动梯形面积、集群限流降级路径、半开探测风暴、BBR 式自适应、阈值治理 |
| 选型/架构 | 1.2、2.5、4.5、5.4、7.4、8.1、9.4、10 | 五件套分工、精度/性能/可用性三角、Sentinel vs Resilience4j、fail-open vs fail-close |

目录：

1. 过载保护全景：一个慢依赖如何拖垮整条链
2. 限流四算法：固定窗口、滑动窗口、漏桶、令牌桶
3. Guava RateLimiter 深水区：预消费与冷启动
4. 分布式限流：Redis+Lua、redis-cell 与 Sentinel 集群限流
5. 熔断器：三态状态机与两套实现
6. 降级：自动 fallback 与手动预案
7. 隔离：线程池与信号量，舱壁模式
8. 自适应过载保护：从静态阈值到 BBR 思想
9. 限流响应与工程落地
10. 高频面试追问集
11. 参考资料

---

## 1. 过载保护全景：一个慢依赖如何拖垮整条链

### 1.1 雪崩效应

**结论**：分布式调用链上，**一个慢依赖就足以让整条链不可用**——不是因为它返回错误，而是因为它把调用方的线程「占住不还」。

看一个具体场景：订单服务依赖库存服务（健康，RT 20ms）和促销服务（突然劣化，RT 从 20ms 涨到 2s），订单服务 Tomcat 线程池 200 个线程，入口 QPS 100：

```mermaid
flowchart LR
    U["用户流量 QPS=100"] --> A["订单服务<br/>线程池 200"]
    A --> B["库存服务<br/>RT 20ms（健康）"]
    A --> C["促销服务<br/>RT 20ms → 2s（劣化）"]
    C -.->|"每个请求占住线程 2s"| A
    A -.->|"线程全部阻塞在促销调用上<br/>库存调用也拿不到线程"| U
```

用利特尔法则（第 8 章展开）算一笔账：并发线程数 ≈ QPS × RT = 100 × 2s = **200**，恰好打满线程池。此后：

1. 新请求在队列里排队或被拒绝，**健康的库存调用也一起遭殃**——故障从「一个依赖」扩散为「整个服务」；
2. 上游网关调订单服务也开始超时，网关线程被占住，故障继续向入口蔓延；
3. 各层超时触发重试，流量被进一步放大（见 1.3），劣化的促销服务承受更大压力，恢复更慢。

这就是**雪崩效应（cascading failure）**：故障沿调用链逐级放大，最终全链路不可用。Sentinel 官方文档对熔断降级的动机描述与此一致：慢依赖使调用方 RT 增长、线程堆积、线程池耗尽，进而「层层级联」成全链路雪崩。定位这类慢依赖靠链路追踪（见 [分布式追踪](distributed-tracing.md)），而**止血**靠本文的五件套。

### 1.2 五件套各自防什么

| 手段 | 防什么 | 触发方式 | 动作 | 视角 |
| --- | --- | --- | --- | --- |
| 限流（rate limiting） | 入口流量超过自身容量 | **主动**：预设阈值（QPS/并发数） | 拒绝、排队或匀速放行超额请求 | 保护自己不被打垮 |
| 熔断（circuit breaking） | 下游依赖持续失败/变慢 | **被动**：统计窗口内错误率/慢调用比例超阈值 | 一段时间内直接拒绝对该依赖的调用（快速失败） | 保护自己 + 给下游恢复时间 |
| 降级（degradation/fallback） | 调用已经失败或被拒 | 熔断/限流触发后，或手动开关 | 返回兜底结果（缓存、默认值、异步受理） | 保住用户体验的底线 |
| 隔离（isolation/bulkhead） | 一个依赖的故障占用全部资源 | 事前划分资源配额 | 每个依赖独立线程池/信号量配额 | 缩小故障域 |
| 自适应过载保护 | 静态阈值跟不上真实容量 | 系统指标（load/CPU/RT/线程数）联动 | 动态收紧入口流量 | 兜底，防止「阈值没配错但系统还是垮了」 |

**它们不是互斥选项，而是分层防线**：隔离保证「促销慢不会占满库存的线程」，熔断保证「促销持续失败时不再浪费线程去调它」，降级保证「调不到促销时订单页还能打开」，限流保证「秒杀流量不会超过订单服务容量」，自适应保护保证「没预料到的容量衰减时系统还能自保」。

**追问：熔断和限流到底有什么区别？** 一句话：**限流是主动的阈值（我每秒只处理这么多），熔断是被动的反应（你一直失败，我先不叫你了）**。限流针对入口流量、与下游健康无关；熔断针对某个依赖的调用质量、与入口流量大小无关。两者都表现为「拒绝请求」，但拒绝的理由和恢复条件完全不同。

### 1.3 与重试的关系：重试是流量放大器

**结论**：重试把「一次失败」变成「多次调用」，在过载场景下是**负反馈**——越失败越重试，越重试越失败。

数值示例：三层调用链（网关 → 订单 → 库存），**本文口径为每层重试 1 次（即共 2 次尝试）**，最底层一次故障会被放大成最多 2³ = **8 次**调用。放大倍数 = ∏(每层尝试次数)，所以「重试几次」必须先说清是「总尝试数」还是「额外重试数」：每层共 3 次尝试则是 3³ = 27 倍——[RPC 与服务治理 §6.2](rpc-and-service-governance.md) 就是这套假设（写作「每层重试 3 次，3×3×3=27 倍」），跨文档引用放大倍数时请先对齐口径。若各层超时设置不合理（外层超时 < 内层超时 × 重试次数），还会出现「外层已放弃、内层还在重试」的无效流量。

工程约束（重试策略的完整讨论见 [RPC 与服务治理](rpc-and-service-governance.md)）：

- **重试预算**：重试流量占比设上限（**统一取 10%~20%，本文示例取 10%**，与 [RPC 与服务治理 §6.2](rpc-and-service-governance.md) 一致），超预算直接失败，防止重试风暴；
- **退避 + 抖动**：指数退避加随机抖动，避免所有客户端同一时刻重试形成同步脉冲；
- **只重试幂等操作**：写操作重试必须配合幂等设计（见 [幂等与去重](idempotency-and-dedup.md)）；
- **被熔断/限流拒绝的请求不要重试**：`BlockException`（Sentinel）/`CallNotPermittedException`（Resilience4j）是保护机制的明确拒绝信号，重试它只会加重过载；
- **熔断器要能「看见」重试的失败**：重试耗尽后的最终失败应计入熔断统计，否则重试会掩盖故障、延迟熔断触发。

---

## 2. 限流四算法：固定窗口、滑动窗口、漏桶、令牌桶

### 2.1 固定窗口：最简单，也最容易被边界击穿

**结论**：固定窗口按自然时间片计数（如每整秒一个窗口），窗口内计数达到阈值就拒绝，下一个窗口清零。实现最简单，但**窗口边界两侧各打满一次，会在极短时间内通过 2 倍阈值的流量**。

机制：一个计数器 + 一个窗口起点。`INCR` 计数、`EXPIRE` 过期就是它的 Redis 形态（见 [Redis 总结 §10.3](../redis/summary.md)）。

数值示例（阈值 100 QPS）：

```text
窗口 1 [00:00:00.000, 00:00:01.000)     窗口 2 [00:00:01.000, 00:00:02.000)
                          ┌─ 100 个请求集中在 0.990~0.999s
                          └─ 100 个请求集中在 1.000~1.010s
→ 这 20ms 内通过 200 个请求；以任意跨越边界的 1s 区间看，流量 = 2 × 阈值
```

两个窗口各自都「没超阈值」，但合起来把下游打穿了。这就是**临界突刺问题**。

**边界/代价**：

- 临界突刺是算法固有缺陷，与实现无关；
- 窗口起点通常对齐「key 创建时刻」而非自然时钟，多实例各自为政时突刺位置不可预测；
- 优点也真实存在：一个计数器搞定，内存 O(1)，Redis 一条 `INCR` 就能做。

**实践**：对精度要求不高、阈值留了足够余量的内部接口可以用；对外暴露的配额类限流（如开放平台 API 每分钟 N 次）固定窗口反而常见——因为配额语义本来就是「自然分钟」。

### 2.2 滑动窗口：把窗口切成格子

**结论**：滑动窗口把统计区间切成若干小格子，统计「最近一个区间」内所有有效格子的计数之和；窗口随时间连续滑动，而不是整秒跳变。**格子越细，超额流量的持续时间越短、两波突刺的间隔越长，但 1s 窗口内的峰值不变（仍可接近 2× 阈值）；格子越细的代价是内存与计算开销越大**。

**机制（Sentinel 源码，1.8.6 核实）**：核心结构是 `com.alibaba.csp.sentinel.slots.statistic.base.LeapArray`——一个环形数组，每个元素是 `WindowWrap<T>`（格子包装：`windowLengthInMs`、`windowStart`、`value`）：

```java
// LeapArray 字段（Sentinel 1.8.6，简化）
protected int windowLengthInMs;   // 每格时长 = intervalInMs / sampleCount
protected int sampleCount;        // 格子数
protected int intervalInMs;       // 统计区间总长
protected final AtomicReferenceArray<WindowWrap<T>> array;  // 环形数组
```

默认参数（`StatisticNode`，1.8.6）：秒级统计 `rollingCounterInSecond = new ArrayMetric(SampleCountProperty.SAMPLE_COUNT, IntervalProperty.INTERVAL)`，其中 `SAMPLE_COUNT = 2`、`INTERVAL = RuleConstant.DEFAULT_WINDOW_INTERVAL_MS = 1000`——即 **1 秒窗口切 2 个 500ms 格子**；分钟级统计 `new ArrayMetric(60, 60 * 1000, false)`，60 个 1s 格子。`SAMPLE_COUNT` 的 javadoc 明确要求必须是 1000 的因子，且**不要直接改字段，必须走 `SampleCountProperty#updateSampleCount`（javadoc：直接改不生效）**。

格子定位与复用是 `LeapArray#currentWindow` 的三个分支：

```java
// LeapArray#currentWindow（Sentinel 1.8.6，简化）
int idx = (int)((timeMillis / windowLengthInMs) % array.length());  // 时间 → 环形下标
long windowStart = timeMillis - timeMillis % windowLengthInMs;      // 对齐格子起点
WindowWrap<T> old = array.get(idx);
if (old == null) {
    // 分支一：格子不存在 → CAS 创建，竞争失败 Thread.yield() 重试
    WindowWrap<T> window = new WindowWrap<>(windowLengthInMs, windowStart, newEmptyBucket(timeMillis));
    if (array.compareAndSet(idx, null, window)) return window;
} else if (windowStart == old.windowStart()) {
    return old;                                   // 分支二：命中当前格子，直接复用
} else if (windowStart > old.windowStart()) {
    // 分支三：格子已过期 → tryLock 后 resetWindowTo 清零复用；抢不到锁 Thread.yield()
    if (updateLock.tryLock()) {
        try { return resetWindowTo(old, windowStart); } finally { updateLock.unlock(); }
    }
}
```

三个设计值得注意：

1. **格子是复用的，不是无限新建**：环形数组长度固定为 `sampleCount`，时间前进只是把旧格子 `resetTo` 新起点并清零计数——内存恒定；
2. **创建用 CAS，重置用 tryLock**：创建是「无→有」适合 CAS；重置涉及「改起点 + 清计数」两步，用锁保证原子，抢不到锁就 `Thread.yield()` 让出时间片，避免忙等；
3. **过期判定**：`LeapArray#isWindowDeprecated` 即 `time - windowWrap.windowStart() > intervalInMs`；`values(timeMillis)` 聚合时跳过过期格子，所以「最近 1 秒 QPS」= 有效格子通过数之和 ÷ 窗口秒数。

数值示例（阈值 Q=100，默认 2×500ms 格子）：100 个请求集中在 t≈0.499s（格子 [0, 0.5) 末尾），这批计数要等到 t>1.0s（`time - 0 > 1000ms`）才过期，因此第二波 100 个最早只能在 t≈1.001s 通过——**两波突刺至少相隔一个格子（500ms）**，固定窗口那种「20ms 内 200 个」被消除了。

**边界/代价（诚实版）**：滑动窗口**并没有把任意 1 秒内的流量压到阈值**——它只改变超额流量的「时间形状」，不改变峰值。反例（N=10、w=100ms、Q=100）：t=99ms 的 100 个请求全落在 bucket0；t=1001ms 时 bucket0 的旧计数已过期（`1001 - 0 > 1000`）并被重置为 [1000, 1100)，其余格子为空，再放 100 个同样通过；滑动 1s 区间 [99, 1099] 内共 200 个 = **2Q**。**任意 N≥2，1s 滑动窗口的峰值都能接近 2× 阈值**：N 只影响两波突刺的最短间隔（1s − w）与超额持续时间（w = 1s/N），不降低峰值。换个度量口径才看得到 N 的作用：以长度 L 的区间度量，最坏均值 ≈ Q × (1 + 1s/L)，L 越大越收敛到 Q（L=1s 时 2Q，L=10s 时约 1.1Q）。所以「格子越细越准」只在「超额持续时间」意义上成立；要把任意窗口严格压到 1×，只能靠漏桶/令牌桶整形（2.3/2.4），而不是加密格子。代价则是格子数组与聚合开销随 N 线性增长。

**追问：Sentinel 的滑动窗口和「记录每个请求时间戳」的滑动日志有什么区别？** 滑动日志（如 Redis zset 存每个请求的时间戳）精确到单请求，但内存随请求量线性增长；`LeapArray` 是**滑动窗口计数**的近似实现，内存恒定 O(sampleCount)，用格子粒度换时间分辨率。两者的取舍见 4.2。

### 2.3 漏桶：恒定速率流出，天然整形

**结论**：漏桶把请求先放进桶（队列），以**恒定速率**流出处理；桶满则拒绝。它输出的是绝对平滑的流量，代价是**无法应对合理突发**——哪怕下游完全空闲，突发请求也要排队匀速通过。

数值示例（流出速率 10/s，即每 100ms 放行一个）：t=0 瞬间到达 5 个请求，放行时刻为 0、100、200、300、400ms。下游明明有余力，第 5 个请求也要等 400ms——这就是「整形」的两面性。

**机制（Sentinel 匀速排队，1.8.6 核实）**：`FlowRule.controlBehavior = RuleConstant.CONTROL_BEHAVIOR_RATE_LIMITER`（值 2）对应 `RateLimiterController#canPass`，官方文档明确「这种方式严格控制了请求通过的间隔时间……对应的是漏桶算法」，典型场景是消息队列式的间隔性突发：

```java
// RateLimiterController#canPass（Sentinel 1.8.6，简化）
long costTime = Math.round(1.0 * acquireCount / count * 1000);   // 每个请求的「间隔成本」
long expectedTime = costTime + latestPassedTime.get();           // 预期放行时刻
if (expectedTime <= currentTime) {
    latestPassedTime.set(currentTime);                           // 空闲已久：立即放行
    return true;
}
long waitTime = expectedTime - TimeUtil.currentTimeMillis();
if (waitTime > maxQueueingTimeMs) return false;                  // 排队太久：直接拒绝
long oldTime = latestPassedTime.addAndGet(costTime);             // 原子「占位」
waitTime = oldTime - TimeUtil.currentTimeMillis();
if (waitTime > maxQueueingTimeMs) {
    latestPassedTime.addAndGet(-costTime);                       // 占位后发现超时：回滚
    return false;
}
if (waitTime > 0) Thread.sleep(waitTime);                        // 睡到自己的放行时刻
return true;
```

要点：

- `latestPassedTime`（`AtomicLong`，初值 -1）记录「最后一个被放行请求的预期时刻」，每个请求把放行时刻向后推 `costTime`，形成匀速时间轴；
- 同步原语是 `addAndGet` + 失败回滚，**不是 CAS 重试循环**；快路径的 `set(currentTime)` 存在良性竞争（源码注释 "Contention may exist here, but it's okay"）；
- `maxQueueingTimeMs` 是队列长度的时间表达：等待超过它就拒绝，等价于「桶容量 = 速率 × 最大排队时长」；
- **排队靠 `Thread.sleep` 实现**——请求线程被占住，这是它最大的隐性代价（见下）。

配置示例（1.8.x API）：

```java
FlowRule rule = new FlowRule();
rule.setResource("orderCreate");
rule.setGrade(RuleConstant.FLOW_GRADE_QPS);
rule.setCount(10);                                   // 10 QPS → 每 100ms 放行一个
rule.setControlBehavior(RuleConstant.CONTROL_BEHAVIOR_RATE_LIMITER);
rule.setMaxQueueingTimeMs(500);                      // 最多排队 500ms，超出直接拒绝
FlowRuleManager.loadRules(Collections.singletonList(rule));
```

**边界/代价**：

- 无法利用下游空闲容量应对突发，吞吐上限被速率锁死；
- `Thread.sleep` 占住调用线程：高并发排队时线程池被「睡觉的线程」占满，反而制造 1.1 的雪崩——**匀速排队必须配合隔离与合理的 maxQueueingTimeMs**；
- 源码中 `InterruptedException` 被空 catch 吞掉并返回 false（中断标志也未恢复），对中断敏感的场景要注意；
- 版本注记：开发分支的 `ThrottlingController`（`@since 2.0`）支持自定义 `statDurationMs` 与纳秒精度（`LockSupport.parkNanos`），1.8.x 只有毫秒级、固定 1s 统计口径。

**实践**：适合「削峰填谷」——消息消费、定时批量任务、对下游速率有硬约束的接口（如第三方 API 限速）。不适合低延迟在线请求的默认选择。

### 2.4 令牌桶：允许突发的平滑

**结论**：令牌桶以恒定速率往桶里放令牌（桶有容量上限），请求拿到令牌才能通过。**桶里攒下的令牌允许一波突发消耗**，长期平均速率仍被令牌生成速率锁死——这是它与漏桶的本质区别。

数值示例（速率 5/s，桶容量 5）：空闲 2s 后桶攒满 5 个令牌，t=0 瞬间到达 5 个请求全部立即通过；t=0.1s 再来请求时桶里只有 0.5 个令牌，拒绝（或等待）。长期看通过速率 ≤ 5/s，但短时可以「透支攒下的额度」。

可运行示例（Guava 33.x）：

```java
import com.google.common.util.concurrent.RateLimiter;
import java.util.concurrent.TimeUnit;

public class TokenBucketDemo {
    public static void main(String[] args) {
        RateLimiter limiter = RateLimiter.create(5.0);   // 每秒 5 个令牌
        for (int i = 0; i < 6; i++) {
            double waited = limiter.acquire();           // 阻塞到拿到令牌，返回本次睡眠秒数
            System.out.printf("task %d, waited %.2f s%n", i, waited);
        }
        // 非阻塞版本：最多等 200ms，拿不到就放弃
        boolean ok = limiter.tryAcquire(200, TimeUnit.MILLISECONDS);
        System.out.println("tryAcquire: " + ok);
    }
}
```

典型输出：task 0 立即通过（预消费模型，见 3.1），task 1~5 各等约 0.20s——长期速率被压在 5/s。

**边界/代价**：突发上限 = 桶容量，容量配多大是个工程问题（Guava 默认攒 1 秒的量，见 3.1）；令牌桶保证的是「平均速率 + 有限突发」，**不保证任意短窗口内的速率**，对「任意 100ms 不得超过 N 个」这类硬约束要用漏桶。Redis 分布式令牌桶的 Lua 骨架见 [Redis 总结 §10.3](../redis/summary.md)，本文不重复。

### 2.5 四算法对照表

| 维度 | 固定窗口 | 滑动窗口 | 漏桶 | 令牌桶 |
| --- | --- | --- | --- | --- |
| 核心状态 | 计数器 + 窗口起点 | 环形格子数组 | 队列 + 恒定流出速率 | 令牌数 + 生成速率 |
| 突发容忍 | 边界处可达 2× 阈值（缺陷） | 任意 N 峰值仍近 2×，粒度只缩短超额持续时间 | **不允许突发**，强制匀速 | 允许 ≤ 桶容量的突发 |
| 输出形状 | 无整形 | 无整形（只统计） | 绝对平滑 | 平均平滑 + 突发 |
| 实现复杂度 | 最低 | 中（格子复用/并发） | 中（排队/超时） | 中（补令牌/预消费） |
| 内存 | O(1) | O(格子数)，恒定 | O(队列长度) | O(1) |
| 典型实现 | Redis `INCR`+`EXPIRE` | Sentinel `LeapArray` | Sentinel 匀速排队、redis-cell(GCRA) | Guava `RateLimiter`、Sentinel 热点参数 |
| 适用 | 粗粒度配额、内部接口 | 实时 QPS 统计与流控 | 削峰填谷、硬速率约束 | 在线服务默认选择 |

**选型口诀**：要「统计得准」用滑动窗口；要「输出得稳」用漏桶；要「平时稳、偶尔冲」用令牌桶；要「省事」用固定窗口并接受边界突刺。注意滑动窗口是**统计结构**，漏桶/令牌桶是**整形结构**，前者回答「过去一秒来了多少」，后者决定「现在让不让过」——Sentinel 把两者组合使用：`LeapArray` 统计 + 控制器决策。

---

## 3. Guava RateLimiter 深水区：预消费与冷启动

### 3.1 SmoothBursty：先拿令牌后付款

**结论**：Guava `RateLimiter` 的默认实现 `SmoothBursty` 采用**预消费（pre-consumption）模型**——当前请求永远不为自己的超额部分等待，而是把债务推给**下一个**请求。官方 javadoc 原话："the number of permits requested *never* affects the throttling of the request itself … it affects the throttling of the *next* request"。

**机制（源码按 Guava 主干核实，33.x 期间实现稳定）**：核心是 `SmoothRateLimiter#reserveEarliestAvailable`：

```java
// SmoothRateLimiter#reserveEarliestAvailable（Guava，简化）
resync(nowMicros);                                  // ① 按空闲时间补令牌
long returnValue = nextFreeTicketMicros;            // ② 返回「更新前」的下次可用时刻
double storedPermitsToSpend = min(requiredPermits, this.storedPermits);
double freshPermits = requiredPermits - storedPermitsToSpend;
long waitMicros = storedPermitsToWaitTime(this.storedPermits, storedPermitsToSpend)
                + (long) (freshPermits * stableIntervalMicros);   // ③ 超额部分折算成时间
this.nextFreeTicketMicros = saturatedAdd(nextFreeTicketMicros, waitMicros);  // ④ 债务推给未来
this.storedPermits -= storedPermitsToSpend;
return returnValue;                                 // ⑤ 当前请求只等到「旧」时刻
```

配合 `resync`：

```java
// SmoothRateLimiter#resync
if (nowMicros > nextFreeTicketMicros) {
    double newPermits = (nowMicros - nextFreeTicketMicros) / coolDownIntervalMicros();
    storedPermits = min(maxPermits, storedPermits + newPermits);   // 空闲时间 → 存储令牌，封顶
    nextFreeTicketMicros = nowMicros;
}
```

`SmoothBursty` 的三个关键参数：

- `maxPermits = maxBurstSeconds * permitsPerSecond`，`maxBurstSeconds` 默认 **1.0**——即最多攒 1 秒的令牌（`create(5.0)` 的桶容量是 5）；
- `storedPermitsToWaitTime(...) = 0`——**存储令牌消费零等待**，这就是「突发免费」的源码依据；
- `coolDownIntervalMicros() = stableIntervalMicros`——空闲时按稳定速率补令牌。

数值示例（`create(1.0)`，stableInterval = 1s，maxPermits = 1）：

```java
RateLimiter limiter = RateLimiter.create(1.0);
Thread.sleep(2000);                 // 空闲 2s，攒满 1 个存储令牌
limiter.acquire(5);                 // 立即返回！1 个存储令牌 + 4 个「赊账」令牌
double waited = limiter.acquire();  // 下一个请求买单：约睡 4s
```

`acquire(5)` 时：存储令牌出 1 个（零等待），新鲜令牌 4 个 × 1s = 4s 债务记入 `nextFreeTicketMicros`，但返回的是**更新前**的时刻，所以当前请求不睡；下一个 `acquire()` 拿到的是 4s 后的时刻，替上一笔突发买单。javadoc 里 `acquire(100)` 的例子同理：「让大请求立即开始执行，把代价推迟给后续请求」比「先干等 100 秒再执行」合理得多。

**边界/代价**：

- 预消费意味着**突发后的第一个请求可能等待远超平均间隔的时间**，对延迟敏感的调用方要用 `tryAcquire(timeout)` 显式封顶；
- `setRate` 同样遵循预消费：改速率后的第一个请求仍按旧债务付款（javadoc 明确 "the very next request … will pay the cost of the previous request"）；
- `RateLimiter` 至今标注 `@Beta`，且**不保证公平**（javadoc: "does not guarantee fairness"）；
- `acquire` 的睡眠不可中断（`sleepMicrosUninterruptibly`），线程池场景注意 shutdown 行为。

### 3.2 SmoothWarmingUp：冷启动的梯形面积

**结论**：`RateLimiter.create(permitsPerSecond, warmupPeriod, unit)` 返回 `SmoothWarmingUp`——系统冷启动时令牌「更贵」，随着消费逐步变便宜，经过 `warmupPeriod` 达到稳定速率。它保护的是**冷系统**：缓存未预热、连接池未建立、JIT 未编译时，瞬间打满流量会压垮系统（Sentinel 的 Warm Up 流控效果同源，`CONTROL_BEHAVIOR_WARM_UP = 1`）。

**机制**：把「每个令牌的等待时间」画成关于剩余存储令牌数的函数——横轴是 `storedPermits`（从右往左消费），纵轴是单令牌间隔：

```text
单令牌间隔
  coldInterval ┤          ╱──────────  ← 冷区：梯形斜边（令牌越多越贵）
               │        ╱
 stableInterval┤──────╱─────────────  ← 热区：水平线（稳定速率）
               └──────┬──────────┬──→ storedPermits
               0  thresholdPermits  maxPermits
                      ←─ 矩形 ─→←── 梯形 ──→
```

源码公式（`SmoothWarmingUp#doSetRate`，`coldFactor = 3.0` 硬编码传入）：

```java
double coldIntervalMicros = stableIntervalMicros * coldFactor;          // 冷区间隔 = 3 × 稳定间隔
thresholdPermits = 0.5 * warmupPeriodMicros / stableIntervalMicros;     // 热区令牌数
maxPermits = thresholdPermits
           + 2.0 * warmupPeriodMicros / (stableIntervalMicros + coldIntervalMicros);  // 梯形面积反解
slope = (coldIntervalMicros - stableIntervalMicros) / (maxPermits - thresholdPermits);
```

消费存储令牌的等待时间 = 函数曲线下面积（`storedPermitsToWaitTime`）：阈值以上按**梯形积分** `宽 × (上底 + 下底) / 2`，阈值以下按矩形 `stableInterval × 个数`。两段设计保证可加性：`acquire(3)` 的代价等于三次 `acquire(1)`。另外 `coolDownIntervalMicros() = warmupPeriodMicros / maxPermits`——空闲时回冷的速度比补令牌慢，闲置 `warmupPeriod` 后完全回到冷态（初始 `storedPermits = maxPermits`，即「出生即冷」）。

数值示例（`create(2.0, 2, TimeUnit.SECONDS)`）：

| 量 | 计算 | 值 |
| --- | --- | --- |
| stableInterval | 1s / 2 | 0.5s |
| coldInterval | 0.5s × 3 | 1.5s |
| thresholdPermits | 0.5 × 2s / 0.5s | 2 |
| maxPermits | 2 + 2×2s / (0.5s+1.5s) | 4 |
| 冷→热消费 4 个令牌的总等待 | 梯形 (4→2)：2×(1.5+0.5)/2 = 2s；矩形 (2→0)：2×0.5 = 1s | **3s**（稳定速率下只需 2s） |

即冷启动把前 4 个令牌的放行拉长到 3s，之后回到每 0.5s 一个。注意预消费模型在这里同样生效：等待记在 `nextFreeTicketMicros` 上，由后续请求承担。

**边界/代价**：warmup 期间吞吐低于配置速率是**特性不是 bug**；`coldFactor=3` 不可配（工厂方法硬编码）；系统「回冷」条件是闲置而非重启，长期低流量后突然来洪峰同样会经历预热——这正好匹配「缓存凉了」的真实风险。

### 3.3 单机限流的边界

**结论**：Guava `RateLimiter` 是**单 JVM** 限流器。多实例部署时，集群总阈值 = 单机阈值 × 实例数——这个等式只在「流量完全均匀」时成立。

两类失准：

1. **负载不均**：阈值 100/实例 × 10 实例，理想总量 1000。若负载均衡倾斜，实例 A 分到 300 QPS，它会在总量才 600 时就开始拒绝——**集群总量没超，用户却被限流了**；
2. **扩缩容**：实例从 10 扩到 20，总阈值悄悄变成 2000，下游按 1000 容量规划就会被压垮；缩容则反向误伤。

**实践**：单机限流适合「保护本进程资源」（线程、连接、内存），阈值按单机容量定，天然随扩缩容伸缩；要控制「集群对下游的总调用量」必须上分布式限流（第 4 章），或把单机阈值做成「全局阈值 ÷ 实例数」的动态配置（实例数来自注册中心，注意变更传播延迟）。

---

## 4. 分布式限流：Redis+Lua、redis-cell 与 Sentinel 集群限流

### 4.1 为什么需要全局视角

3.3 的两类失准说明：**只要限流目标是「集群总量」，计数就必须全局可见**。全局计数的载体无非三种：集中式存储（Redis）、独立令牌服务（Sentinel token server）、或客户端协商（ gossip/配额分摊，少见）。本节覆盖前两种。

### 4.2 Redis + Lua：原子计数

**结论**：Redis 单线程执行命令，Lua 脚本在执行期间不会被其他命令插入（官方文档："Redis guarantees the script's atomic execution … all server activities are blocked during its entire runtime"），因此「读-判断-写」的限流逻辑放进一个 Lua 脚本就是原子的。Lua 的原子性语义、与事务/Pipeline 的区别见 [Redis 总结 §8](../redis/summary.md)，此处只补限流特有的工程细节。

**固定窗口 Lua**（补齐 `INCR`+`EXPIRE` 两条命令写法的原子性漏洞）：

```lua
-- KEYS[1]=限流key  ARGV[1]=阈值  ARGV[2]=窗口秒数
local current = redis.call('INCR', KEYS[1])
if current == 1 then
    redis.call('EXPIRE', KEYS[1], ARGV[2])   -- 首个请求设置过期
end
if current > tonumber(ARGV[1]) then
    return 0                                  -- 超阈值：拒绝
end
return 1
```

为什么必须包进 Lua：两条命令分开写时，若 `INCR` 后进程崩溃/超时，`EXPIRE` 没执行，key 永不过期，计数只增不减——**该 key 永久限流**。脚本内原子执行消除了这个窗口。临界突刺问题（2.1）依然存在，Lua 只解决原子性，不解决算法缺陷。

**滑动窗口（zset 滑动日志）Lua**：

```lua
-- KEYS[1]=zset key  ARGV[1]=窗口毫秒  ARGV[2]=阈值  ARGV[3]=请求唯一ID
local t = redis.call('TIME')                          -- 用服务端时间，避免客户端时钟漂移
local now = t[1] * 1000 + math.floor(t[2] / 1000)
redis.call('ZREMRANGEBYSCORE', KEYS[1], 0, now - tonumber(ARGV[1]))
if redis.call('ZCARD', KEYS[1]) >= tonumber(ARGV[2]) then
    return 0
end
redis.call('ZADD', KEYS[1], now, ARGV[3])
redis.call('PEXPIRE', KEYS[1], tonumber(ARGV[1]))     -- 冷 key 自动清理
return 1
```

调用（`--eval` 用逗号分隔 KEYS 与 ARGV）：

```bash
redis-cli --eval sliding_window.lua rl:{order}:create , 1000 100 req-uuid-001
```

工程要点：

- **时间源**：Redis 7.x 默认脚本效果复制（effects replication，5.0 起默认，7.0 起彻底移除逐字复制），脚本内可自由使用 `TIME` 等非确定性命令——用服务端时间做窗口基准，多客户端时钟不一致也不会算错；
- **Cluster 约束**：脚本访问的所有 key 必须显式走 `KEYS` 且同槽，用 hash tag（如 `rl:{order}:create`）固定槽位；key 名不要程序化拼接（官方文档明确的 anti-pattern）；
- **内存代价**：滑动日志每个请求存一个 member，内存随 QPS × 窗口线性增长——10 万 QPS × 1s 窗口就是 10 万条 zset 记录。高 QPS 场景改用格子计数（Sentinel 思路）或令牌桶 Lua（骨架见 [Redis 总结 §10.3](../redis/summary.md)）；
- **脚本要短**：脚本期间 Redis 阻塞所有其他命令，`ZREMRANGEBYSCORE` 清理大量过期 member 时尤其要注意（大窗口 + 高 QPS = 大 zset）。

这套「Lua 原子读-改-写」与分布式锁的释放脚本是同一模式，可对照 [分布式锁](distributed-locks.md) 理解。

### 4.3 redis-cell：一条命令的 GCRA

[redis-cell](https://github.com/brandur/redis-cell) 是一个 Rust 写的 Redis 模块，用 **GCRA（Generic Cell Rate Algorithm，通用信元速率算法，漏桶的计量等价形态）**提供单命令限流：`CL.THROTTLE key max_burst count period [quantity]`，返回 `[是否拒绝, 总配额, 剩余配额, 建议重试秒数, 配额重置秒数]` 五个整数，后四项可直接映射 `X-RateLimit-*` / `Retry-After` 响应头。GCRA 用「理论到达时间」滚动计量，不需要后台滴水进程，精度高于固定窗口。**注意**：该项目已声明进入 "best effort" 维护模式，选型需评估维护风险；云托管 Redis 通常也不允许加载自定义模块。

### 4.4 Sentinel 集群限流：token server

**结论**：Sentinel 集群限流把计数集中到 **token server**，各实例作为 **token client** 在放行前向 server 申请令牌；server 按集群规则决定发放与否。它解决的是「集群总量精确控制」，代价是引入一个需要高可用设计的中心节点。

```mermaid
flowchart LR
    C1["实例 A<br/>Token Client"] -->|"申请令牌（Netty）<br/>requestTimeout 默认 20ms"| S["Token Server<br/>按 flowId 匹配规则<br/>滑动窗口全局计数"]
    C2["实例 B<br/>Token Client"] --> S
    C3["实例 C<br/>Token Client"] --> S
    S -.->|"连接失败 / 通信超时"| F["fallbackToLocalWhenFail=true<br/>普通规则降级为单机限流<br/>热点规则默认直接通过"]
```

**两种部署模式**（官方文档口径）：

| 维度 | 嵌入模式（Embedded） | 独立模式（Alone） |
| --- | --- | --- |
| 形态 | token server 与业务同进程，集群内实例**对等**，角色可随时切换 | 独立部署的 token server 进程 |
| 隔离性 | 差——server 消耗业务进程资源，须用 `maxAllowedQps`（1.4.1+）限制 server 自身总 QPS | 好——资源独立 |
| 运维 | 无需额外部署，适合**单应用集群内部**限流 | 需要额外部署与高可用，适合做全公司 **Global Rate Limiter** |
| 切换 | `setClusterMode?mode=0/1/-1`（client/server/关闭） | client 指向固定 server 地址 |

**两种阈值类型**（`ClusterFlowConfig.thresholdType`）：

| 类型 | 常量 | 语义 | 数值示例 |
| --- | --- | --- | --- |
| 单机均摊（默认） | `ClusterRuleConstant.FLOW_THRESHOLD_AVG_LOCAL`（0） | 配置值是**单机**承受量，server 按 namespace 下**当前连接数**折算总量 | 3 个 client 连接、count=10 → 集群总阈值 30 |
| 全局阈值 | `FLOW_THRESHOLD_GLOBAL`（1） | 配置值就是**集群总量**，与连接数无关 | count=100 → 无论几个实例，总量 100 |

单机均摊的妙处是**自动跟随扩缩容**（连接数变，总量变），但注意「连接数」不等于「健康实例数」——掉线未剔除、新实例未连上都会造成短暂偏差。

**token server 挂了怎么办**（高频追问，官方文档明确）：

- `fallbackToLocalWhenFail` 默认 `true`：**普通集群流控规则**在 client 未启用/连接失败/通信失败时**降级为本地限流**，按单机阈值继续保护；
- **集群热点参数规则例外：默认直接通过**（不降级本地）——这是一个容易踩的不对称设计，热点保护在 server 故障期间会失效，需要本地热点规则兜底；
- client 断连后按 `n × 2000ms` 递增间隔持续重连；单次请求超时默认 20ms（`ClusterClientConfig.requestTimeout`），超时按失败处理走降级；
- `flowId` 必须全局唯一（server 按它区分规则），规则建议走动态数据源（配置中心）管理，server 端按 namespace 注册 `ClusterFlowRuleManager.setPropertySupplier`。

**边界/代价**：每个请求多一次网络往返（20ms 超时预算内）；token server 是新的故障域与容量瓶颈（嵌入模式记得 `maxAllowedQps`）；降级为本地限流后精度退化为 3.3 的「单机 × 实例数」。**官方建议集群限流与单机限流叠加使用，单机做兜底**。

### 4.5 精度 vs 性能 vs 可用性三角

**结论**：分布式限流存在一个不可能三角——**每请求精确全局计数（精度）、零额外网络开销（性能）、中心故障不影响业务（可用性）**，三者最多取二。

| 方案 | 精度 | 性能 | 可用性 | 代价 |
| --- | --- | --- | --- | --- |
| 每请求同步问 Redis/token server | 高（全局实时计数） | 差（每请求 +1 RTT） | 差（中心故障需降级策略） | 中心节点容量与 HA |
| 纯本地限流 | 低（总量 = 单机 × N，随扩缩容漂移） | 最好（内存操作） | 最好（无外部依赖） | 3.3 的两类失准 |
| **本地 + 全局混合** | 中高 | 好 | 好 | 实现复杂度 |

**混合限流**是工程上最常见的折中：本地先挡掉大部分超额流量（本地阈值 ≈ 全局阈值 ÷ 实例数，略放宽），只有「本地通过」的请求才消耗全局配额；全局配额可以**批量领取**（一次申请 N 个令牌本地慢慢用）或**异步校准**（本地放行、后台对账，超发部分下个周期扣回）。批量领取把网络开销摊薄到 1/N，代价是瞬时精度下降与实例间配额不均；异步校准性能最好，但允许短时超发——**对下游是「硬容量约束」还是「弹性水位」决定了你能接受哪种误差**。

---

## 5. 熔断器：三态状态机与两套实现

### 5.1 为什么需要熔断

**结论**：熔断的价值不是「拒绝请求」本身，而是**快速失败释放资源 + 给下游恢复时间**。

回到 1.1：促销服务 RT 2s 时，每个调用占住线程 2s。有了熔断器，统计窗口内慢调用比例超阈值后直接 OPEN，后续调用**毫秒级拒绝**（抛异常走 fallback），线程立刻归还——订单服务的线程池不再被促销拖死。同时促销服务收到的流量骤降，获得喘息窗口；若没有熔断，重试 + 持续涌入的流量会让它永远恢复不了。

与限流的区别重申（1.2）：**限流是主动阈值，熔断是被动反应**；限流保护「自己不被过量流量打垮」，熔断保护「自己不被故障依赖拖垮」。

### 5.2 三态状态机

```mermaid
stateDiagram-v2
    CLOSED --> OPEN: 统计窗口内请求数达到最小请求数<br/>且 错误率 / 慢调用比例 / 异常数 超过阈值
    OPEN --> HALF_OPEN: 熔断时长到期<br/>（Sentinel：CAS 抢到探测资格的 1 个请求）
    HALF_OPEN --> CLOSED: 探测成功（RT 达标 / 无异常）<br/>重置统计，恢复放行
    HALF_OPEN --> OPEN: 探测失败<br/>重新计时熔断
```

| 状态 | 行为 | 存在意义 |
| --- | --- | --- |
| CLOSED（关闭） | 正常放行，同时统计调用质量 | 熔断器的「监控态」，名字反直觉：关闭=电路接通=正常 |
| OPEN（打开） | 直接拒绝（快速失败），不调下游 | 止血 + 给下游恢复时间 |
| HALF_OPEN（半开） | 放行**少量探测请求**，其余仍拒绝 | 验证下游是否真的恢复，避免「恢复瞬间全量流量再次打垮」 |

**为什么半开只放少量请求**：下游刚恢复时往往很脆弱（缓存冷、连接池重建、积压待处理），全量放行等于二次洪峰；少量探测既能验证恢复，又把试探成本控制在下游可承受范围。探测失败立即回到 OPEN 重新计时，失败成本只有一个请求。

### 5.3 Sentinel 1.8.x：DegradeRule 三策略

**结论**：Sentinel 1.8.0 对熔断降级做了全新升级（官方 wiki 明确「本文档针对 1.8.0 及以上」），`DegradeRule` 支持三种策略，统计窗口可配，半开只放**一个**探测请求。

| 策略 | grade 常量（1.8.6 源码） | count 的含义 | 触发条件 | 半开探测判定 |
| --- | --- | --- | --- | --- |
| 慢调用比例 | `DEGRADE_GRADE_RT`（0） | 慢调用临界 RT（ms） | 窗口内请求数 ≥ `minRequestAmount` 且慢调用比例 > `slowRatioThreshold` | 探测请求 RT < 临界 RT → 恢复 |
| 异常比例 | `DEGRADE_GRADE_EXCEPTION_RATIO`（1） | 异常比例阈值 [0.0, 1.0] | 窗口内请求数 ≥ `minRequestAmount` 且异常比例 > 阈值 | 探测请求无异常 → 恢复 |
| 异常数 | `DEGRADE_GRADE_EXCEPTION_COUNT`（2） | 异常数阈值 | 窗口内异常数 > 阈值 | 探测请求无异常 → 恢复 |

**版本注记（高频混淆点）**：1.8.x 中 grade=0 的常量名**仍叫 `DEGRADE_GRADE_RT`**（历史遗留），但语义已从「平均 RT」改为「慢调用比例」，官方 wiki 称之为 `SLOW_REQUEST_RATIO`；`RuleConstant` 里异常数策略的注释 "in the last 60 seconds" 也是旧版残留——1.8.6 源码中异常数与异常比例共用 `statIntervalMs` 窗口（见下）。配套字段：`minRequestAmount`（1.7.0 引入，默认 5）、`statIntervalMs`（1.8.0 引入，默认 1000ms）、`slowRatioThreshold`（1.8.0 引入，默认 1.0）、`timeWindow`（熔断时长，**秒**）。

配置示例（慢调用比例）：

```java
DegradeRule rule = new DegradeRule("promotionQuery")
    .setGrade(RuleConstant.DEGRADE_GRADE_RT)   // 值 0：1.8.x 语义为「慢调用比例」
    .setCount(200)                             // 慢调用临界 RT：200ms
    .setSlowRatioThreshold(0.5)                // 慢调用比例超过 50% 触发
    .setMinRequestAmount(10)                   // 窗口内至少 10 个请求才参与判定
    .setStatIntervalMs(10000)                  // 统计窗口 10s
    .setTimeWindow(10);                        // 熔断 10s 后进入半开探测
DegradeRuleManager.loadRules(Collections.singletonList(rule));
```

**机制（源码锚点，1.8.6 核实）**：

- 状态机骨架在 `AbstractCircuitBreaker#tryPass`：

```java
// AbstractCircuitBreaker#tryPass（Sentinel 1.8.6）
if (currentState.get() == State.CLOSED) return true;
if (currentState.get() == State.OPEN) {
    // 熔断到期 且 CAS 抢到 OPEN→HALF_OPEN 的那一个请求，才放行探测
    return retryTimeoutArrived() && fromOpenToHalfOpen(context);
}
return false;   // HALF_OPEN 期间其余请求全部拒绝
```

  `fromOpenToHalfOpen` 内是 `currentState.compareAndSet(State.OPEN, State.HALF_OPEN)`——**CAS 保证只有一个线程赢得探测资格**；`recoveryTimeoutMs = timeWindow × 1000`，到期时刻记在 `nextRetryTimestamp`。探测结束由子类决定 `fromHalfOpenToClose()`（成功，`resetStat()` 清统计）或 `fromHalfOpenToOpen()`（失败，重新计时）。还有个细节：探测请求若被**其他规则**（如限流）拦截，`entry.whenTerminate` 钩子会把状态从 HALF_OPEN 滚回 OPEN（issue #1638 的修复），避免卡死在半开。

- 异常统计在 `ExceptionCircuitBreaker#onRequestComplete`：每个完成请求 `totalCount+1`，有异常再 `errorCount+1`；CLOSED 态聚合窗口计数，`totalCount < minRequestAmount` 直接跳过（小样本保护），比例/异常数**严格大于**阈值才 `transformToOpen`。**窗口构造是 `new SimpleErrorCounterLeapArray(1, rule.getStatIntervalMs())`——单格子、长度即 statIntervalMs**，两种异常策略共用，不存在独立的 60s 计数器。

- **只统计业务异常**：Sentinel 自己的 `BlockException` 不计入熔断（被限流拒绝不等于依赖故障）。手动埋点要用 `Tracer.trace(ex)` 记录业务异常；Dubbo/Web 适配器与 `@SentinelResource` 会自动记录。

**边界/代价**：半开只有 1 个探测请求，恢复判定是「一锤定音」，偶发抖动可能让恢复多等一个 `timeWindow`；统计基于单机，集群中每个实例各自熔断（对同一故障下游，各实例独立触发、独立恢复，通常期望如此，但意味着没有集群级协调）。

### 5.4 Resilience4j 2.x：函数式熔断器

**结论**：Resilience4j 是 Hystrix 停止维护后的主流替代（2.x 要求 Java 17，官方 getting-started 明确；3.x 进一步要求 Java 21），`CircuitBreaker` 提供**计数滑动窗口**与**时间滑动窗口**两种统计口径，半开可放 N 个探测请求，配置粒度更细。

两种滑动窗口（官方文档）：

| 类型 | 结构 | 统计口径 | 内存 |
| --- | --- | --- | --- |
| `COUNT_BASED`（默认） | N 个测量值的环形数组，逐出时增量减掉旧值（Subtract-on-Evict） | 最近 N 次调用 | O(N) |
| `TIME_BASED` | N 个秒级桶，每桶 3 个 int（失败数/慢调用数/总数）+ 1 个 long（总耗时） | 最近 N 秒 | 近似 O(N)，不存单次调用 |

关键配置与默认值（官方文档核实）：

| 参数 | 默认 | 说明 |
| --- | --- | --- |
| `failureRateThreshold` | 50（%） | 失败率 ≥ 阈值触发 |
| `slowCallRateThreshold` | 100（%） | 慢调用率 ≥ 阈值触发 |
| `slowCallDurationThreshold` | 60000ms | 超过此时长算慢调用 |
| `slidingWindowSize` | 100 | 窗口大小（次数或秒数） |
| `minimumNumberOfCalls` | 100 | **至少记录这么多调用才计算比率**（小样本保护） |
| `waitDurationInOpenState` | 60000ms | OPEN 持续时长 |
| `permittedNumberOfCallsInHalfOpenState` | 10 | 半开允许的探测请求数 |
| `automaticTransitionFromOpenToHalfOpenEnabled` | false | false 时靠下一个调用触发 OPEN→HALF_OPEN；true 时起线程定时切换 |
| `recordExceptions` / `ignoreExceptions` | 空 | 白名单/黑名单：被 ignore 的异常既不算失败也不算成功 |

状态机与 Sentinel 同构（CLOSED/OPEN/HALF_OPEN，另有 DISABLED/FORCED_OPEN/METRICS_ONLY 三个运维态），差异在：OPEN 态拒绝抛 `CallNotPermittedException`；半开放行 N 个探测、**其余拒绝直到这 N 个全部完成**，再按失败率/慢调用率决定 CLOSED 或 OPEN；触发条件是「比率 ≥ 阈值」且达到 `minimumNumberOfCalls`（10 次调用里 9 次失败不会触发，若 minimum=100）。状态存于 `AtomicReference`，状态切换原子；**熔断器本身不限并发**——20 个线程可以同时穿过窗口大小为 15 的熔断器，并发控制要交给 Bulkhead（第 7 章）。

Spring Boot 3.x 落地（`resilience4j-spring-boot3` starter）：

```yaml
resilience4j.circuitbreaker:
  instances:
    inventory:
      sliding-window-type: COUNT_BASED
      sliding-window-size: 100
      minimum-number-of-calls: 20
      failure-rate-threshold: 50
      slow-call-rate-threshold: 80
      slow-call-duration-threshold: 2s
      wait-duration-in-open-state: 10s
      permitted-number-of-calls-in-half-open-state: 5
      automatic-transition-from-open-to-half-open-enabled: true
```

```java
@Service
public class StockService {
    @CircuitBreaker(name = "inventory", fallbackMethod = "stockFallback")
    public Stock queryStock(long skuId) {
        return inventoryClient.query(skuId);          // 远程调用
    }
    // fallback 签名 = 原方法参数 + Throwable
    public Stock stockFallback(long skuId, Throwable t) {
        return stockCache.getOrDefault(skuId, Stock.UNKNOWN);   // 本地缓存兜底，见第 6 章
    }
}
```

**Sentinel vs Resilience4j 速览**：Sentinel 强在流量控制全家桶（QPS 统计、匀速排队、热点参数、集群限流、系统自适应）与控制台生态；Resilience4j 强在函数式组合（CircuitBreaker/Retry/Bulkhead/TimeLimiter/RateLimiter 装饰器任意叠加）、细粒度熔断配置与 Spring Boot 3 原生注解。只要熔断+隔离+重试，Resilience4j 更轻；要完整流控体系，Sentinel 更省事。

### 5.5 边界与排查

- **小样本误熔断**：窗口内只有 2 个请求且都失败，失败率 100%——没有 `minimumNumberOfCalls`/`minRequestAmount` 就会误触发。两套实现都有这道闸，配置时别把它设得比窗口还大（永远不触发）；
- **业务异常 vs 系统异常**：参数校验失败（4xx 类）不该计入熔断，否则恶意请求能「刷熔断」你的正常服务。Resilience4j 用 `ignoreExceptions`，Sentinel 靠「只统计业务异常 + 自行决定 trace 哪些」；
- **半开探测风暴**：集群 100 个实例各自维护熔断器，下游恢复瞬间 100 个实例同时半开、各放探测——对下游仍是 100 个并发试探。Sentinel 单实例单探测已是最小粒度，集群级协调需要额外机制（如恢复流量灰度）；
- **熔断与重试的叠加顺序**：重试耗尽的最终失败要计入熔断统计；被熔断拒绝的调用不要再重试（1.3）；
- **排查抓手**：Sentinel 用 `EventObserverRegistry.getInstance().addStateChangeObserver(...)` 监听状态迁移（含触发时的 `snapshotValue`），Resilience4j 用 `getEventPublisher().onStateTransition(...)` 与 Actuator 的 `circuitbreakerevents` 端点。**熔断频繁开合（flapping）通常意味着阈值贴得太近或下游在恢复边缘震荡**，应加大 `waitDurationInOpenState` 或排查下游根因。

---

## 6. 降级：自动 fallback 与手动预案

### 6.1 自动降级 vs 手动降级

**结论**：降级是「调用不可用时给什么」的答案。自动降级由熔断/限流/超时触发，走代码里的 fallback；手动降级由人（或预案系统）通过开关触发，用于大促保核心、故障应急。

| 维度 | 自动降级 | 手动降级 |
| --- | --- | --- |
| 触发 | 熔断 OPEN、限流拒绝、超时、异常 | 配置中心开关、预案平台 |
| 时效 | 毫秒级，无需人介入 | 分钟级，依赖值班响应 |
| 粒度 | 单资源/单依赖 | 可全局（如关闭推荐模块、关闭评论） |
| 风险 | fallback 设计不当会二次故障 | 开关忘记恢复、预案未演练 |
| 典型 | 返回缓存/默认值 | 大促关闭非核心链路、写流量切异步 |

两者互补：自动降级兜住「来不及反应」的故障，手动预案兜住「自动策略没覆盖」的场景（如预期内的容量不足，提前关闭非核心功能保交易）。

### 6.2 读降级与写降级

**读降级**（返回次优但可用的数据）：

- 返回缓存旧数据（stale）：商品详情读不到实时库存，展示「有货」缓存值 + 下单时再校验；
- 返回兜底默认值：推荐服务挂了返回热门榜单（本地静态数据）；
- 返回部分结果：聚合页 5 个模块，促销模块超时则缺省渲染，其余照常。

**写降级**（保住受理，放弃实时）：

- **异步化/排队**：下单请求先落 MQ 或本地队列，立即返回「已受理」，后台按下游承受能力匀速消费——本质是把漏桶整形搬到了业务层。代价是用户看到「处理中」，且必须保证最终一致（见 [分布式事务](distributed-transactions.md)）与幂等消费（见 [幂等与去重](idempotency-and-dedup.md)）；
- **降级存储**：主库不可用时写备用存储（如先记 Redis/日志，恢复后回放），一致性与对账成本要事先设计；
- **直接拒绝非核心写**：保交易时关闭评论、点赞等写入，是最便宜的写降级。

### 6.3 fallback 设计原则

**结论**：fallback 是「故障时的最后一道防线」，它自己绝不能成为新的故障源。

1. **不能比原调用更重**：原调用是一次 RPC，fallback 再去调另一个 RPC（甚至同一个依赖的另一个接口）等于没降级。fallback 应优先本地内存/本地缓存/静态兜底数据；
2. **要幂等**：fallback 可能被高频触发（熔断期间每个请求都走它），若 fallback 里有写操作（如记降级日志到 DB），必须幂等或异步批量——写接口的幂等键与唯一索引方案见 [幂等与去重 §3（唯一索引与去重表）](idempotency-and-dedup.md#3-唯一索引与去重表)；
3. **区分异常类型**：不是所有异常都该走同一个 fallback——超时返回缓存、业务校验失败应原样抛出。Resilience4j 的 fallback 可按异常类型重载多个；Sentinel 的 `@SentinelResource` 支持 `blockHandler`（处理 `BlockException`）与 `fallback`（处理业务异常）分开配置；
4. **可观测**：fallback 触发必须打点（降级次数、原因），静默降级会让故障「看起来一切正常」，直到兜底数据过期引发更大问题；
5. **兜底数据要有有效期与置信标记**：返回 stale 缓存时明确告知前端数据可能过期，避免拿旧库存做硬决策。

### 6.4 降级开关与配置中心

手动降级的工程形态是「开关 + 配置中心」：开关值存配置中心（Nacos/Apollo 等），应用监听变更实时生效，无需重启。要点：

- 开关要**默认安全**（默认不降级），推送失败时保持上一状态；
- 开关变更走审批与灰度（先 1 台再全量），并记录操作审计；
- **预案要演练**：没演练过的降级开关等于没有——真实故障时才发现 fallback 抛 NPE 是经典事故；
- 自动恢复：手动降级要有明确的恢复条件与责任人，防止「大促结束忘了关开关」。

配置中心推送、动态规则数据源与服务治理体系的关系见 [RPC 与服务治理](rpc-and-service-governance.md)。Sentinel 的规则动态化同理：`FlowRuleManager.register2Property(...)` 接配置中心数据源，规则变更秒级生效，这也是 9.3 阈值治理的基础。

---

## 7. 隔离：线程池与信号量，舱壁模式

### 7.1 舱壁模式与故障域

**结论**：舱壁（bulkhead）模式源自轮船水密舱——一个舱进水不至于沉船。映射到服务：**给每个依赖分配独立的资源配额，一个依赖的故障最多耗尽自己的配额，不波及其他依赖**。

1.1 的雪崩里，促销与库存共享订单服务的 200 个线程，促销慢就占满全部线程。隔离后：

```mermaid
flowchart LR
    T["订单服务入口线程"] --> P1["促销调用配额<br/>线程池 20 / 信号量 20"]
    T --> P2["库存调用配额<br/>线程池 50 / 信号量 50"]
    P1 --> S1["促销服务（慢）"]
    P2 --> S2["库存服务（健康）"]
    S1 -.->|"最多占满 20，进不了库存的配额"| P1
```

促销再慢也只占满自己的 20 个配额，库存调用照常——故障域被限制在「促销」这一舱。

### 7.2 线程池隔离（Hystrix 模式）

**机制**：每个依赖一个**独立线程池 + 有界队列**，调用方把任务提交到依赖专属池，通过 Future 等待结果（可设超时）。Hystrix 是这一模式的代表（Netflix 已于 2018 年宣布 Hystrix 进入维护模式，不再新增特性）。

**代价**：

- **线程数量爆炸**：依赖数 × 池大小，几十个依赖就是上千线程，内存（每线程栈约 1MB）与上下文切换开销显著；
- **ThreadLocal 丢失**：任务在别的线程执行，trace 上下文、登录态等 ThreadLocal 需要显式传递/装饰；
- 提交-等待本身多一次线程切换，低延迟场景开销不可忽略。

收益也真实：调用线程与执行线程解耦，**超时控制可以独立于客户端**（Future.get(timeout) 到点就放弃，执行线程自生自灭），且依赖之间物理隔离最彻底。

### 7.3 信号量隔离与 Resilience4j Bulkhead

**机制**：不新建线程，只在**调用方线程**上用信号量限制「同时进入某依赖调用的并发数」，超过配额直接拒绝（或短暂等待）。Resilience4j 提供两种实现（官方文档）：

| 实现 | 机制 | 关键配置（默认值） | 执行线程 |
| --- | --- | --- | --- |
| `Bulkhead`（SemaphoreBulkhead） | 信号量计数 | `maxConcurrentCalls`（25）、`maxWaitDuration`（0，即不等待直接拒绝） | 调用方线程 |
| `ThreadPoolBulkhead` | 固定线程池 + 有界队列 | `coreThreadPoolSize`（CPU-1）、`maxThreadPoolSize`（CPU 数）、`queueCapacity`（100）、`keepAliveDuration`（20ms） | 独立池，返回 `CompletionStage` |

注意 Resilience4j 的信号量版**不提供** Hystrix 式的「影子线程池」可选切换（官方文档明确），线程池版则是独立的 `ThreadPoolBulkhead`，异步语义（`CompletionStage`）与同步装饰器不同。

```java
// 信号量舱壁：最多 20 个并发进入促销调用，超出立即拒绝
BulkheadConfig config = BulkheadConfig.custom()
    .maxConcurrentCalls(20)
    .maxWaitDuration(Duration.ZERO)
    .build();
Bulkhead bulkhead = Bulkhead.of("promotion", config);
Supplier<Stock> decorated = Bulkhead.decorateSupplier(bulkhead, () -> promotionClient.query(skuId));
```

### 7.4 对比与选型

| 维度 | 线程池隔离 | 信号量隔离 |
| --- | --- | --- |
| 额外线程 | 有（每依赖一池） | 无 |
| 开销 | 线程内存 + 上下文切换 + 任务提交 | 一次原子计数，近乎零 |
| 超时控制 | 可独立于客户端（Future 超时） | 依赖客户端自身超时配置 |
| ThreadLocal | 需显式传递 | 天然保留（同线程） |
| 异步支持 | 天然（提交即异步） | 同步语义 |
| 隔离彻底度 | 物理隔离，最彻底 | 逻辑配额，调用线程仍被占用 |
| 适用 | 依赖多、延迟不可控、需要独立超时 | 高频低延迟调用、依赖少、客户端超时可靠 |

**选型口诀**：信号量是默认选择（开销小、够用）；只有当「依赖的延迟完全不可控、必须强制超时放弃」或「需要异步执行」时才上独立线程池。**信号量隔离的前提是客户端超时可靠**——没有超时的信号量隔离，慢调用照样占住调用方线程，配额只是限制了「同时被占住的数量」。

一个时代注记：JDK 21 虚拟线程（见 [虚拟线程与结构化并发](../backend/java/concurrency/virtual-threads.md)）让「线程很贵」的前提松动，线程池隔离的成本下降；但**隔离的本质是限制对下游的并发压力，而不是省线程**——虚拟线程再便宜，下游容量有限，配额依然必要。

---

## 8. 自适应过载保护：从静态阈值到 BBR 思想

### 8.1 为什么静态阈值不够

**结论**：静态阈值假设「容量是常数」，但真实容量随**代码版本、依赖 RT、机器型号、GC 状态、缓存命中率**持续变化。压测时单机能扛 500 QPS，一次上线引入慢查询后可能只剩 200——阈值没变，系统已经跨过了安全水位。自适应保护用**实时系统指标**动态收紧入口流量，是静态规则之外的兜底防线。

### 8.2 利特尔法则：并发数的估算

利特尔法则（Little's Law）：稳态系统中 **在途请求数 L = 到达率 λ × 平均逗留时间 W**。映射到服务：

```text
并发线程数 ≈ QPS × 平均 RT
```

| 场景 | QPS | RT | 所需并发 | 200 线程的池 |
| --- | --- | --- | --- | --- |
| 正常 | 100 | 20ms | 2 | 绰绰有余 |
| 依赖劣化 | 100 | 500ms | 50 | 吃紧 |
| 依赖故障 | 100 | 2s | 200 | **打满，雪崩起点** |

这解释了 1.1 的全部机制，也给出自适应保护的抓手：**RT 上涨时，维持同样 QPS 需要的并发线性上涨**；反过来，控制住并发（在途请求数），就能在 RT 恶化时自动压低吞吐，保住系统不进入「排队→RT 更涨」的正反馈。

### 8.3 Sentinel 系统自适应规则

**结论**：Sentinel `SystemRule` 从应用整体维度做入口保护，**仅对入口流量（`EntryType.IN`）生效**，提供五种阈值类型；其中 Load 规则借鉴 TCP BBR 思想——**load 只是触发器，放行量由处理能力决定**。

| 类型 | SystemRule 字段 | 触发条件 | 备注 |
| --- | --- | --- | --- |
| Load | `highestSystemLoad` | load1 超阈值 **且** 当前并发超过估算容量 | 仅 Linux/Unix 生效；参考值 CPU 核数 × 2.5 |
| CPU usage | `highestCpuUsage` | 系统 CPU 使用率超阈值（0.0~1.0） | 1.5.0+ |
| 平均 RT | `avgRt` | 所有入口流量平均 RT 超阈值（ms） | |
| 并发线程数 | `maxThread` | 所有入口流量并发线程数超阈值 | |
| 入口 QPS | `qps` | 所有入口流量 QPS 超阈值 | |

**机制（`SystemRuleManager#checkSystem`，1.8.6 核实）**：依次检查 QPS → 线程数 → RT → Load → CPU，任一超标抛 `SystemBlockException`。Load 检查的精髓在 `checkBbr`：

```java
// SystemRuleManager#checkBbr（Sentinel 1.8.6）
private static boolean checkBbr(int currentThread) {
    if (currentThread > 1 &&
        currentThread > Constants.ENTRY_NODE.maxSuccessQps() * Constants.ENTRY_NODE.minRt() / 1000) {
        return false;   // 当前并发 > 估算容量 → 拒绝
    }
    return true;
}
```

即：**系统容量 ≈ maxSuccessQps × minRt**（历史最大成功 QPS × 最小 RT，单位换算 /1000），正是利特尔法则的「容量版」——系统在最优状态下能同时处理的请求数。load1 超阈值只说明「系统忙」，只有当「当前在途请求数超过处理能力」时才拒绝，避免盲目限流。load/CPU 由 `SystemStatusListener` 每秒采样一次。

**为什么这样设计（官方文档的 BBR 类比）**：传统做法直接拿 load1 当调节目标有两个毛病——**延迟性**（load 是「果」，调通过率后要过 1s 以上才见效，曲线震荡）和**恢复慢**（下游恢复后 RT 已降，load 仍高，通过率放不开）。TCP BBR 的启示是：不以丢包（间接指标）为信号，而是建模「瓶颈带宽 × 最小 RTT」直接控制 inflight。Sentinel 同理：load1 只作启动开关，放行量由「处理能力（minRt）× 处理速率（maxSuccessQps）」决定，目标是**不被拖垮的前提下吞吐最大化**，而不是把 load 压到某个数字。源码类注释里直接引用了 BBR 的「水管模型」：inflight = Capacity × RTprop 是约束线交点，超过它管道充满、排队导致 RT 线性上涨。

配置示例：

```java
SystemRule rule = new SystemRule();
rule.setHighestSystemLoad(Runtime.getRuntime().availableProcessors() * 2.5);
SystemRuleManager.loadRules(Collections.singletonList(rule));
```

### 8.4 边界与代价

- **load 是机器级指标**：同机其他进程（日志采集、备份任务）推高 load 时，系统规则会「误伤」本应用；官方文档明确此算法对「非应用自身造成的高 load」效果有限——容器化部署（独占 CPU 配额）能缓解；
- **minRt 的噪声**：最小 RT 取自秒级统计窗口，冷启动或流量稀疏时估算容量偏小，可能过度保守；`maxSuccessQps` 也需要历史流量「曾经达到过」才准；
- **只保护入口**：`EntryType.IN` 之外的内部调用、出站调用不受系统规则约束，出站保护靠熔断与隔离；
- **定位是兜底**：系统规则不能替代资源级限流/熔断——它不知道「哪个依赖坏了」，只知道「整体不行了」。最佳实践是静态规则做精细保护，系统规则做最后防线。

---

## 9. 限流响应与工程落地

### 9.1 被限流了怎么回：429 与排队

**结论**：限流拒绝的标准 HTTP 语义是 **429 Too Many Requests**（RFC 6585），配合 **`Retry-After`** 头（RFC 9110 §10.2.3，值为秒数或 HTTP 日期）告知客户端何时重试。客户端收到 429 应退避重试而非立即重试——否则限流反而制造重试风暴。

```http
HTTP/1.1 429 Too Many Requests
Retry-After: 2
X-RateLimit-Limit: 100
X-RateLimit-Remaining: 0
X-RateLimit-Reset: 1730000000
```

`X-RateLimit-*` 是事实标准（非 RFC），redis-cell 的返回值就是按这套头设计的（4.3）。内部 RPC 场景则用专用错误码（Sentinel `BlockException`、gRPC `RESOURCE_EXHAUSTED`），调用方 SDK 识别后走 fallback 而非重试。

**排队等待 vs 直接拒绝**：

| 维度 | 直接拒绝（默认） | 排队等待（匀速排队） |
| --- | --- | --- |
| 延迟 | 拒绝是毫秒级 | 通过请求延迟 = 排队时长，不可控 |
| 资源占用 | 立即释放 | 排队线程被 sleep 占住（2.3） |
| 适用 | 在线请求、容量确切已知（压测过水位） | 间隔性突发、消息消费、可容忍延迟的任务 |
| 配置 | Sentinel `CONTROL_BEHAVIOR_DEFAULT` | `CONTROL_BEHAVIOR_RATE_LIMITER` + `maxQueueingTimeMs` |

### 9.2 热点参数限流

**结论**：总量限流挡不住「单个热 key」——1000 QPS 的阈值下，某个爆款商品独占 900 QPS 照样打穿缓存。热点参数限流对**参数的每个取值**单独计数限流，热 key 单独阈值。

**机制（Sentinel `ParamFlowRule`，官方文档 + 1.8.6 源码核实）**：底层用 **LRU 缓存统计最近最常访问的 Top-K 参数值，结合令牌桶做参数级流控**（`ParamFlowSlot`，需引入 `sentinel-parameter-flow-control` 扩展包）。关键字段：`paramIdx`（参数索引，对应 `SphU.entry(name, args)` 的位置）、`count`（每个参数值的默认阈值）、`durationInSec`（统计窗口，默认 1s，1.6.0+）、`controlBehavior`（快速失败/匀速排队，1.6.0+）、`burstCount`（额外突发额度，默认 0）、`paramFlowItemList`（**例外项**：为指定参数值单独设阈值）。

```java
ParamFlowRule rule = new ParamFlowRule("querySku")
    .setParamIdx(0)                        // 第 0 个参数：skuId
    .setCount(5);                          // 默认每个 skuId ≤ 5 QPS
ParamFlowItem hot = new ParamFlowItem()
    .setObject("10086")                    // 大促爆款 SKU
    .setClassType(String.class.getName())
    .setCount(100);                        // 热值单独阈值 100 QPS
rule.setParamFlowItemList(Collections.singletonList(hot));
ParamFlowRuleManager.loadRules(Collections.singletonList(rule));
```

**边界/代价**：

- 例外项与集群模式**只支持基本类型和字符串**参数；复杂对象做不了热 key；
- `entry` 传了 args，`exit` 必须带同样的 args，否则统计错乱（官方文档明确）；
- LRU 容量有限，参数值极多时冷值统计被逐出——热点限流保的是 Top-K，不是全量精确；
- 集群热点规则在 token server 故障时**默认直接通过**（4.4），需要本地热点规则兜底。

### 9.3 阈值怎么定

**结论**：阈值不是拍脑袋，是「压测容量 × 安全水位」，再经灰度与动态调整收敛。

1. **压测找拐点**：单机压测逐步加压，记录 QPS-RT-错误率曲线，取「RT 开始陡增/错误率抬头」前的最大 QPS 为容量（如 500）；
2. **留水位**：阈值取容量的 60%~80%（如 350），余量吸收突发、GC 停顿与容量衰减；对下游是硬约束的场景（第三方限速）水位要更保守；
3. **灰度生效**：新阈值先推 1 台观察 passQps/blockQps/RT，再全量；规则走配置中心动态推送（6.4），避免重启；
4. **持续校准**：每次大版本上线后重压；监控 blockQps 占比——长期为 0 说明阈值偏松（或流量没到），长期过高说明容量规划不足，该扩容而不是调阈值；
5. **分层设阈**：入口（网关）粗限流保全局，应用内资源级细限流保核心接口，系统规则兜底（第 8 章）——三层阈值各自独立压测，不要互相「代偿」。

### 9.4 限流组件自身的高可用

**结论**：保护组件自己也会挂。设计原则是**明确每种故障下的行为（fail-open 还是 fail-close），并保证「保护失效」不等于「业务失效」**。

| 故障 | fail-open（放行） | fail-close（拒绝） | 常见选择 |
| --- | --- | --- | --- |
| Redis 限流不可用 | 业务不受影响，下游可能过载 | 业务大面积拒绝 | 降级本地限流（两者折中） |
| Sentinel token server 挂 | 集群精度丢失 | 业务拒绝 | `fallbackToLocalWhenFail=true` 降级本地（热点规则默认直接通过，需额外兜底） |
| 规则配置中心不可用 | 用本地缓存的上一版规则 | 无规则=不限制 | 本地规则快照兜底（Sentinel 动态数据源建议配合本地文件缓存） |
| 熔断器自身异常 | — | — | 状态在本地内存，无外部依赖，天然高可用 |

要点：

- **限流倾向 fail-open + 本地兜底**：限流组件故障时全量拒绝等于自造故障；但纯 fail-open 会失去保护，所以「降级为本地限流」是标准答案——精度下降，保护仍在；
- **规则要有本地快照**：配置中心推送失败/应用重启时，从本地缓存恢复上一版规则，避免「裸奔启动」；
- **token server 的 HA**：独立模式部署多实例 + 客户端可切换（配置中心下发 server 地址）；嵌入模式靠对等实例角色切换，但切换期间有短暂精度损失；
- **保护链路自身要可观测**：限流组件的异常、降级事件、规则加载失败都要打点告警——「保护静默失效」比「保护误触发」更危险。

---

## 10. 高频面试追问集

**Q1：令牌桶和漏桶的区别？**
期望答案：漏桶恒定速率流出，强制整形，不允许突发，适合削峰填谷与硬速率约束；令牌桶按速率补令牌、桶容量封顶，攒下的令牌允许一波突发，长期平均速率不变，适合在线服务。本质区别是「突发容忍」：漏桶输出绝对平滑，令牌桶输出平均平滑。Sentinel 匀速排队是漏桶（`RateLimiterController`），Guava `RateLimiter` 与 Sentinel 热点参数限流是令牌桶。

**Q2：滑动窗口怎么解决固定窗口的临界问题？彻底解决了吗？**
期望答案：固定窗口在边界两侧各打满会瞬时通过 2 倍阈值；滑动窗口把区间切成格子、统计最近一个区间的有效格子之和，窗口连续滑动，把突刺「摊开」。但**峰值没有降低**：任意 N≥2，1s 滑动窗口仍可接近 2 倍阈值（结束前打满一格，下一格过期后再打满一格即可），N 只决定两波最短间隔（1s−w）与超额持续时间（w=1s/N）；若按长度 L 的区间度量，最坏均值 ≈ Q(1+1s/L)，L 越大越收敛到 Q。要严格平滑用漏桶/令牌桶整形。

**Q3：分布式限流怎么保证原子性？**
期望答案：Redis 单线程 + Lua 脚本执行期间阻塞其他命令，「读-判断-写」整体原子；`INCR`+`EXPIRE` 分开写有崩溃窗口（key 永不过期），必须包进 Lua。Cluster 下所有 key 显式走 KEYS 且同槽（hash tag）；时间基准用脚本内 `TIME`（7.x 效果复制下允许非确定性命令），避免客户端时钟漂移。Sentinel 集群限流则靠 token server 集中计数，client 申请令牌。

**Q4：熔断半开态为什么只放少量请求？**
期望答案：下游刚恢复时脆弱（缓存冷、连接池重建），全量放行等于二次洪峰；少量探测既验证恢复又控制试探成本，失败立即回 OPEN 重新计时。Sentinel 1.8.x 用 `currentState.compareAndSet(OPEN, HALF_OPEN)` 保证只放 1 个；Resilience4j 放 `permittedNumberOfCallsInHalfOpenState`（默认 10）个，其余拒绝直到探测全部完成。集群中各实例独立半开，恢复瞬间探测总量 = 实例数 × 探测数，仍需注意。

**Q5：线程池隔离和信号量隔离怎么选？**
期望答案：信号量默认选——无额外线程、开销近零、ThreadLocal 天然保留，前提是客户端超时可靠；线程池隔离用于延迟完全不可控、需要独立超时放弃、或需要异步执行的依赖，代价是线程数爆炸、上下文切换、ThreadLocal 传递。Hystrix 是线程池模式代表（已停止维护），Resilience4j 两种都提供（`Bulkhead` / `ThreadPoolBulkhead`）。虚拟线程降低线程成本，但不消除「限制下游并发」的必要性。

**Q6：集群限流 token server 挂了怎么办？**
期望答案：`fallbackToLocalWhenFail=true`（默认）时普通集群规则降级为单机限流，按单机阈值继续保护；**集群热点规则例外，默认直接通过**，需本地热点规则兜底。client 按 n×2000ms 递增重连，单次请求超时默认 20ms。嵌入模式实例对等可切换角色，独立模式靠多实例 + 配置中心切换。官方建议集群限流始终叠加单机限流兜底。

**Q7：Guava acquire(100) 为什么当前请求不等待？**
期望答案：预消费模型——`reserveEarliestAvailable` 返回更新前的 `nextFreeTicketMicros`，当前请求只等到「旧」时刻，超额部分折算成债务推给下一个请求。javadoc 原话：请求的令牌数从不影响自身的节流，只影响下一个请求。好处是大任务立即开始而非干等；代价是突发后第一个请求等待可能远超平均间隔，延迟敏感场景用 `tryAcquire(timeout)`。

**Q8：熔断为什么需要最小请求数？**
期望答案：小样本下比率无统计意义——2 个请求全失败就是 100% 失败率，会误熔断。Sentinel `minRequestAmount`（默认 5）与 Resilience4j `minimumNumberOfCalls`（默认 100）都是这道闸：窗口内请求数不足时不计算比率、不触发。配置时注意别把最小请求数设得比窗口容量还大（永远不触发）。

**Q9：限流阈值怎么定？**
期望答案：压测找容量拐点（RT 陡增前的最大 QPS）→ 取 60%~80% 安全水位 → 灰度推送观察 passQps/blockQps → 配置中心动态调整 → 大版本后重压。分层设阈：网关粗限流、资源级细限流、系统规则兜底。长期 blockQps 过高说明该扩容而不是调阈值。

**Q10：重试和限流/熔断是什么关系？**
期望答案：重试放大流量——放大倍数 = ∏(每层尝试次数)：三层、每层重试 1 次（共 2 次尝试）→ 最多 2³ = 8 倍；若每层共 3 次尝试 → 3³ = 27 倍（[RPC 与服务治理 §6.2](rpc-and-service-governance.md) 的口径），过载时是负反馈。约束：重试预算（10%~20%，示例取 10%）、指数退避 + 抖动、只重试幂等操作、被 `BlockException`/`CallNotPermittedException` 拒绝的请求不重试、重试耗尽的最终失败计入熔断统计。完整策略见 [RPC 与服务治理](rpc-and-service-governance.md)。

---

## 11. 参考资料

- Sentinel 官方文档（sentinelguard.io）：[流量控制](https://sentinelguard.io/zh-cn/docs/flow-control.html)、[熔断降级](https://sentinelguard.io/zh-cn/docs/circuit-breaking.html)、[集群流控](https://sentinelguard.io/zh-cn/docs/cluster-flow-control.html)、[热点参数限流](https://sentinelguard.io/zh-cn/docs/parameter-flow-control.html)、[系统自适应保护](https://sentinelguard.io/zh-cn/docs/system-adaptive-protection.html)
- Sentinel Wiki：<https://github.com/alibaba/Sentinel/wiki>（[熔断降级（1.8.0+）](https://github.com/alibaba/Sentinel/wiki/%E7%86%94%E6%96%AD%E9%99%8D%E7%BA%A7)、[How it works](https://github.com/alibaba/Sentinel/wiki/How-it-works)）
- 本文 Sentinel 源码锚点（tag `1.8.6` 核实）：`LeapArray#currentWindow` / `#isWindowDeprecated`（`slots.statistic.base`）、`WindowWrap`、`StatisticNode`（`rollingCounterInSecond` / `rollingCounterInMinute`）、`SampleCountProperty.SAMPLE_COUNT`、`IntervalProperty.INTERVAL`、`RateLimiterController#canPass`、`AbstractCircuitBreaker#tryPass` / `#fromOpenToHalfOpen`、`ExceptionCircuitBreaker#onRequestComplete`、`DegradeRule`、`RuleConstant`、`SystemRuleManager#checkSystem` / `#checkBbr`、`ParamFlowRule`、`ClusterFlowConfig`。版本注记：开发分支 `RateLimiterController` 已重构为 `ThrottlingController`（`@since 2.0`）
- Guava 源码（主干核实，33.x 实现稳定）：[RateLimiter.java](https://github.com/google/guava/blob/master/guava/src/com/google/common/util/concurrent/RateLimiter.java)（`@Beta`、预消费 javadoc、`create` 工厂）、[SmoothRateLimiter.java](https://github.com/google/guava/blob/master/guava/src/com/google/common/util/concurrent/SmoothRateLimiter.java)（`#reserveEarliestAvailable`、`#resync`、`SmoothBursty#doSetRate`、`SmoothWarmingUp#doSetRate` / `#storedPermitsToWaitTime`）
- Resilience4j 官方文档：[CircuitBreaker](https://resilience4j.readme.io/docs/circuitbreaker)、[Bulkhead](https://resilience4j.readme.io/docs/bulkhead)、[Getting Started（2.x 要求 Java 17）](https://resilience4j.readme.io/docs/getting-started)
- Redis 官方文档：[Lua scripting（EVAL）](https://redis.io/docs/latest/develop/programmability/eval-intro/)（原子性、效果复制、TIME、KEYS 约束）
- redis-cell：<https://github.com/brandur/redis-cell>（GCRA、`CL.THROTTLE`、维护状态声明）；GCRA 背景：<https://en.wikipedia.org/wiki/Generic_cell_rate_algorithm>
- HTTP 语义：[RFC 6585 §4（429）](https://www.rfc-editor.org/rfc/rfc6585#section-4)、[RFC 9110 §10.2.3（Retry-After）](https://www.rfc-editor.org/rfc/rfc9110#section-10.2.3)、[MDN 429](https://developer.mozilla.org/zh-CN/docs/Web/HTTP/Status/429)
- Hystrix（维护模式声明）：<https://github.com/Netflix/Hystrix>
- 兄弟专题：[RPC 与服务治理](rpc-and-service-governance.md)、[幂等与去重](idempotency-and-dedup.md)、[分布式事务](distributed-transactions.md)、[分布式锁](distributed-locks.md)、[分布式追踪](distributed-tracing.md)、[虚拟线程与结构化并发](../backend/java/concurrency/virtual-threads.md)、[Redis 总结（§8 Lua、§10.3 限流三件套）](../redis/summary.md)

---

## 附：一页速记

**全景**
1. 雪崩 = 慢依赖占住线程 → 线程池耗尽 → 健康调用陪葬 → 沿链级联；并发 ≈ QPS × RT（利特尔法则）。
2. 五件套分工：限流管进来多少（主动阈值），熔断管还要不要调（被动反应），降级管调不成给什么，隔离管别互相拖累，自适应兜底容量漂移。
3. 重试是流量放大器：放大倍数 = ∏(每层尝试次数)，三层、每层重试 1 次（2 次尝试）→ 最多 8 倍；重试预算 10%~20%（示例取 10%）、退避、幂等，被熔断/限流拒绝的不重试。

**限流算法**
4. 固定窗口：边界两侧各打满 → 瞬时 2 倍阈值；滑动窗口切格子只把突刺「摊开」——峰值仍可近 2×，格子越细只缩短超额持续时间、拉长两波间隔（Sentinel 默认 1s 切 2×500ms，`LeapArray#currentWindow`：命中复用 / 过期 tryLock 重置 / 缺失 CAS 创建）。
5. 漏桶恒定流出、拒绝突发（Sentinel 匀速排队 `RateLimiterController#canPass`，`costTime = round(acquireCount/count*1000)`，排队靠 Thread.sleep，超 `maxQueueingTimeMs` 拒绝）；令牌桶允许 ≤ 桶容量的突发（Guava、Sentinel 热点参数）。
6. Guava 预消费：当前请求不为自己超额等待，债务推给下一个（`reserveEarliestAvailable` 返回更新前的 `nextFreeTicketMicros`）；SmoothBursty 攒 1 秒令牌、存储令牌零等待；SmoothWarmingUp 冷启动梯形面积，coldFactor=3，闲置回冷。
7. 单机限流总量 = 阈值 × 实例数，负载不均与扩缩容都失准；集群总量要全局计数。

**分布式限流**
8. Redis+Lua 原子「读-判断-写」；INCR+EXPIRE 分开写有永久限流漏洞；Cluster 同槽 + hash tag；时间用脚本内 TIME；滑动日志内存随 QPS 线性涨。
9. Sentinel 集群限流：token client/server，嵌入（对等、须 maxAllowedQps）vs 独立（隔离好）；单机均摊按连接数折算、全局阈值固定；server 挂 → 普通规则降级本地、**热点规则直接通过**。
10. 精度/性能/可用性三角：本地先挡大部分 + 全局批量领配额/异步校准是常见折中。

**熔断与降级**
11. 三态：CLOSED 统计 → 超阈值 OPEN 快速失败 → 到期 HALF_OPEN 少量探测 → 成功 CLOSED / 失败 OPEN。半开少量放行防二次洪峰；Sentinel CAS 单探测，Resilience4j 默认 10 个。
12. Sentinel 1.8 三策略：慢调用比例 / 异常比例 / 异常数；grade=0 常量仍名 `DEGRADE_GRADE_RT`（语义已变）；只统计业务异常；`minRequestAmount` 防小样本误熔断。Resilience4j：计数/时间双窗口，`minimumNumberOfCalls` 默认 100，2.x 要 Java 17。
13. 降级：自动 fallback（缓存/默认值）+ 手动开关（配置中心、要演练）；读降级给次优数据，写降级异步受理保最终一致；fallback 不能比原调用重、要幂等、要可观测。

**隔离与自适应**
14. 信号量隔离默认选（零额外线程，前提是客户端超时可靠）；线程池隔离用于不可控延迟/独立超时/异步，代价是线程爆炸与 ThreadLocal 丢失；虚拟线程省线程但不省配额。
15. 系统规则仅入口流量生效；Load 规则 BBR 思想：load1 只是触发器，容量 ≈ maxSuccessQps × minRt，当前并发超容量才拒（`SystemRuleManager#checkBbr`）。

**落地**
16. 拒绝回 429 + Retry-After；阈值 = 压测拐点 × 60%~80% 水位，灰度 + 动态推送；保护组件故障倾向「降级本地限流」而非全拒，规则要本地快照，保护静默失效最危险。

**一句话**
> 过载保护不是「配一个阈值」，而是让系统在流量与故障面前始终有得选：进来多少可控、坏了不调、调不成有兜底、坏了不扩散。

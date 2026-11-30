# full-stack-guide

> 一句话概括：这是一个面向全栈工程师的系统性学习与面试准备笔记库，按主题沉淀「原理 + 源码 + 工程取舍 + 面试表达」四层内容。

预计阅读时间：大约 5 分钟

仓库不是速查手册的堆砌，而是希望每篇文档都能回答三个问题：**它是什么、它的边界在哪、在真实项目里该怎么用**。因此文档普遍采用「一句话结论 → 机制展开 → 边界与代价 → 实践与追问」的组织方式，并配有表格、示意图和可直接运行的示例。

---

## 内容导航

- [项目说明](README.md)
- [`redis/`](redis/)
  - [Redis 常见面试题总结](redis/summary.md)
  - [跳表（Skip List）与 Redis 有序集合深度笔记](redis/skiplist-and-sorted-set.md)
- [`kafka/`](kafka/)
  - [Kafka 常见面试题总结](kafka/summary.md)
  - [Kafka 架构总览与请求处理全流程](kafka/architecture-and-request-flow.md)
  - [Kafka 日志存储与稀疏索引](kafka/log-storage-and-index.md)
  - [Kafka 为什么快：高性能原理与零拷贝](kafka/high-performance-and-zero-copy.md)
  - [Kafka 副本机制与 ISR](kafka/replication-and-isr.md)
  - [Kafka 生产者发送流程与分区策略](kafka/producer-and-partitioning.md)
  - [Kafka 消费者、消费组与重平衡](kafka/consumer-and-rebalance.md)
  - [Kafka 消息语义：幂等、事务与 Exactly-Once](kafka/exactly-once-and-transactions.md)
  - [KRaft 模式与 Controller：Kafka 元数据管理演进](kafka/kraft-and-controller.md)
  - [Kafka 可靠性工程：防丢、防重与积压治理](kafka/reliability-and-backlog.md)
  - [Kafka 生态选型与新版特性](kafka/ecosystem-and-new-features.md)
- [`design-patterns/`](design-patterns/)
  - [设计模式常见面试题总结](design-patterns/summary.md)
  - [设计原则与 UML 类图：设计模式的两个地基](design-patterns/principles-and-uml.md)
  - [单例模式全解：从七种写法到破坏与防御](design-patterns/singleton.md)
  - [工厂家族与建造者、原型：创建型模式实战](design-patterns/factory-and-builder.md)
  - [代理模式与动态代理：从静态代理到字节码增强](design-patterns/proxy.md)
  - [结构型模式辨析实战：适配器、装饰器、外观、组合、享元、桥接](design-patterns/structural-patterns.md)
  - [行为型模式实战：策略、模板方法、状态、命令](design-patterns/strategy-template-state-command.md)
  - [观察者与事件驱动：从 Observable 到响应式流](design-patterns/observer-and-event-driven.md)
  - [责任链与管线架构：从 GoF 到 Netty Pipeline](design-patterns/chain-of-responsibility.md)
  - [JDK 标准库中的设计模式巡礼](design-patterns/patterns-in-jdk.md)
  - [模式的现代演进与过度设计防线](design-patterns/modern-java-and-anti-patterns.md)
- [`backend/java/`](backend/java/)
  - [`spring/`](backend/java/spring/)
    - [Spring 常见面试题总结](backend/java/spring/summary.md)
    - [IoC & AOP 详解（快速搞懂）](backend/java/spring/ioc-and-aop.md)
    - [Bean 生命周期与循环依赖（三级缓存）源码详解](backend/java/spring/bean-lifecycle-and-circular-dependency.md)
    - [Spring 事务详解](backend/java/spring/transaction.md)
    - [Spring 中的设计模式详解](backend/java/spring/design-patterns.md)
    - [Spring Boot 自动装配原理详解](backend/java/spring/boot-autoconfiguration.md)
    - [Spring Boot 的 JAR 为什么可以直接运行？](backend/java/spring/boot-executable-jar.md)
    - [@Async 注解原理分析](backend/java/spring/async-annotation-principle.md)
    - [Spring MVC 请求处理流程详解](backend/java/spring/mvc-request-flow.md)
  - [`concurrency/`](backend/java/concurrency/)
    - [Java 并发编程常见面试题总结](backend/java/concurrency/summary.md)
    - [线程基础与生命周期](backend/java/concurrency/thread-basics-and-lifecycle.md)
    - [Java 内存模型与 volatile](backend/java/concurrency/jmm-and-volatile.md)
    - [synchronized 与锁升级](backend/java/concurrency/synchronized-and-lock-escalation.md)
    - [CAS 与原子类](backend/java/concurrency/cas-and-atomic-classes.md)
    - [AQS 与 Lock 家族](backend/java/concurrency/aqs-and-locks.md)
    - [线程池原理与工程实践](backend/java/concurrency/thread-pool.md)
    - [并发容器与阻塞队列](backend/java/concurrency/concurrent-collections.md)
    - [并发协调工具：CountDownLatch、CyclicBarrier、Semaphore 与 Phaser](backend/java/concurrency/concurrency-tools.md)
    - [Fork/Join 与 CompletableFuture 异步编排](backend/java/concurrency/forkjoin-and-completable-future.md)
    - [ThreadLocal 与上下文传递](backend/java/concurrency/threadlocal.md)
    - [死锁与并发问题排查](backend/java/concurrency/deadlock-and-troubleshooting.md)
    - [虚拟线程与结构化并发（JDK 21+）](backend/java/concurrency/virtual-threads.md)
  - [`mybatis/`](backend/java/mybatis/)
    - [MyBatis 常见面试题总结](backend/java/mybatis/summary.md)
    - [MyBatis 核心架构与 SQL 执行全流程](backend/java/mybatis/architecture-and-sql-execution.md)
    - [Mapper 接口动态代理与参数绑定](backend/java/mybatis/mapper-proxy-and-binding.md)
    - [动态 SQL 原理与 SQL 注入防御](backend/java/mybatis/dynamic-sql-and-injection.md)
    - [结果映射、TypeHandler 与懒加载](backend/java/mybatis/result-mapping-and-typehandler.md)
    - [MyBatis 一级与二级缓存机制](backend/java/mybatis/cache-mechanism.md)
    - [MyBatis 插件机制与分页原理](backend/java/mybatis/plugin-and-pagination.md)
    - [MyBatis 与 Spring 集成及事务管理](backend/java/mybatis/spring-integration-and-transaction.md)
    - [MyBatis 批量操作与性能优化](backend/java/mybatis/batch-and-performance.md)
    - [MyBatis-Plus 与 ORM 生态选型](backend/java/mybatis/mybatis-plus-and-ecosystem.md)
  - [`collections/`](backend/java/collections/)
    - [Java 集合常见面试题总结](backend/java/collections/summary.md)
    - [Java 集合框架全景：接口层次、实现地图、复杂度与选型](backend/java/collections/collection-framework-overview.md)
    - [List 深入：ArrayList 扩容与源码、LinkedList 链表实现、Vector/Stack 与选型](backend/java/collections/arraylist-and-linkedlist.md)
    - [HashMap 源码深度：hash 扰动、put/resize 走读、树化阈值与红黑树](backend/java/collections/hashmap-source-deep-dive.md)
    - [哈希契约与键设计：equals/hashCode、碰撞攻击、IdentityHashMap 与 WeakHashMap](backend/java/collections/hash-contract-and-special-maps.md)
    - [LinkedHashMap 与 LRU：双向链表、accessOrder、removeEldestEntry 手写](backend/java/collections/linkedhashmap-and-lru.md)
    - [TreeMap 红黑树与排序体系：Comparable/Comparator、范围视图、TimSort 契约](backend/java/collections/treemap-and-comparison.md)
    - [不可变集合与工具类坑：List.of/copyOf/unmodifiable/Arrays.asList/subList/Stream.toList](backend/java/collections/immutable-collections-and-pitfalls.md)
    - [Queue 与 Deque 家族：ArrayDeque 循环数组、PriorityQueue 二叉堆、Stack 退出历史](backend/java/collections/queue-deque-and-priority-queue.md)
    - [迭代器与 fail-fast：modCount、遍历中修改、ListIterator、Spliterator 与 Stream](backend/java/collections/iterator-fail-fast-and-spliterator.md)
    - [Set 家族与去重：HashSet/LinkedHashSet/TreeSet 底层、EnumSet、BitSet、并发 Set](backend/java/collections/set-family-and-dedup.md)
    - [Map 家族：Hashtable/Properties/EnumMap、Map 默认方法、SortedMap/NavigableMap 与 Map 选型](backend/java/collections/map-family-and-navigation.md)
    - [集合的线程安全：synchronized 包装、Hashtable、ConcurrentHashMap 与 CopyOnWrite 选型（集合视角）](backend/java/collections/thread-safe-collections-selection.md)
- [`frontend/`](frontend/)
  - [`html/`](frontend/html/)
    - [HTML 常见面试题总结](frontend/html/summary.md)
    - [文档结构、head 与语义化：HTML 的骨架怎么搭](frontend/html/document-structure-and-semantics.md)
    - [解析、脚本加载与渲染阻塞：从字节流到可交互 DOM](frontend/html/parsing-and-script-loading.md)
    - [图片、媒体与嵌入内容：img 响应式与 iframe 代价](frontend/html/media-and-embeds.md)
    - [表单与用户输入：原生控件与约束校验](frontend/html/forms-and-validation.md)
    - [可访问性与 ARIA：让所有人都能用](frontend/html/accessibility-and-aria.md)
    - [Web Components 与现代 HTML：从三件套到 popover](frontend/html/web-components-and-modern-html.md)
    - [HTML 与前端安全：转义、CSP 与 iframe 隔离](frontend/html/html-and-security.md)
  - [`css/`](frontend/css/)
    - [CSS 常见面试题总结](frontend/css/summary.md)
    - [盒模型、BFC 与文档流](frontend/css/box-model-bfc-and-flow.md)
    - [定位、包含块与层叠上下文](frontend/css/positioning-containing-block-and-stacking.md)
    - [层叠、优先级、继承与 CSS 变量](frontend/css/cascade-specificity-and-custom-properties.md)
    - [Flexbox 布局详解：从轴到弹性尺寸计算](frontend/css/flexbox-layout.md)
    - [Grid 布局与 Subgrid：二维布局的规则与取舍](frontend/css/grid-layout-and-subgrid.md)
    - [响应式、单位体系与移动端适配](frontend/css/responsive-units-and-adaptation.md)
    - [渲染管线、重排重绘与 CSS 性能](frontend/css/rendering-pipeline-and-performance.md)
    - [过渡、动画与滚动驱动动画](frontend/css/transitions-animations-and-scroll.md)
    - [现代选择器、Nesting 与 @scope](frontend/css/modern-selectors-and-nesting.md)
    - [经典布局与居中方案全解](frontend/css/classic-layouts-and-centering.md)
    - [颜色、字体与视觉效果](frontend/css/colors-typography-and-visuals.md)
    - [CSS 架构、方法论与工程化](frontend/css/css-architecture-and-scaling.md)
  - [`javascript/`](frontend/javascript/)
    - [JavaScript 基础常见面试题总结](frontend/javascript/summary.md)
    - [数据类型与类型转换：从 typeof 到 ToPrimitive](frontend/javascript/types-and-coercion.md)
    - [作用域、闭包与执行上下文](frontend/javascript/scope-closures-and-execution-context.md)
    - [this 绑定与函数调用](frontend/javascript/this-binding-and-function-call.md)
    - [原型链与继承演进](frontend/javascript/prototype-chain-and-inheritance.md)
    - [事件循环：浏览器与 Node 的异步调度](frontend/javascript/event-loop.md)
    - [Promise 与 async/await](frontend/javascript/promise-and-async-await.md)
    - [迭代器、生成器与异步迭代](frontend/javascript/iterators-and-generators.md)
    - [ES6+ 核心语法与现代 JavaScript 特性](frontend/javascript/es6-plus-and-modern-js.md)
    - [模块系统：CommonJS 与 ESM](frontend/javascript/modules-commonjs-and-esm.md)
    - [内存管理与垃圾回收](frontend/javascript/memory-management-and-gc.md)
    - [对象属性与深浅拷贝](frontend/javascript/objects-properties-and-copy.md)
  - [`react/`](frontend/react/)
    - [React 常见面试题总结](frontend/react/summary.md)
    - [JSX 与虚拟 DOM：从语法糖到渲染输入](frontend/react/jsx-and-virtual-dom.md)
    - [Fiber 架构与渲染流程详解](frontend/react/fiber-architecture.md)
    - [Diff 策略与 Key：列表更新为什么需要 Key](frontend/react/diff-and-keys.md)
    - [Hooks 原理：链表、闭包与状态更新](frontend/react/hooks-mechanics.md)
    - [useEffect 与副作用管理详解](frontend/react/effects-and-lifecycle.md)
    - [React 性能优化：memo、Context 与 React Compiler](frontend/react/performance-optimization.md)
    - [合成事件系统与表单处理](frontend/react/event-system-and-forms.md)
    - [组件设计与通信模式详解](frontend/react/component-patterns.md)
    - [React 状态管理与选型](frontend/react/state-management.md)
    - [并发特性与 React 19 详解](frontend/react/react19-and-concurrency.md)
    - [SSR 与 Server Components 深度解析](frontend/react/ssr-and-server-components.md)
  - [`nextjs/`](frontend/nextjs/)
    - [Next.js 常见面试题总结](frontend/nextjs/summary.md)
    - [App Router 路由系统与导航机制详解](frontend/nextjs/app-router-and-navigation.md)
    - [渲染策略详解：静态、动态、ISR、流式与 Cache Components](frontend/nextjs/rendering-strategies.md)
    - [缓存体系全景：四层缓存、use cache 与演进](frontend/nextjs/caching-system.md)
    - [数据获取与 Server Actions 工程详解](frontend/nextjs/data-fetching-and-server-actions.md)
    - [Server/Client 边界工程实践详解](frontend/nextjs/server-client-boundary.md)
    - [请求处理链：proxy、middleware 与 Route Handlers](frontend/nextjs/proxy-and-route-handlers.md)
    - [资产优化与元数据：next/image、next/font 与 Metadata API](frontend/nextjs/images-fonts-and-metadata.md)
    - [构建体系：Turbopack、SWC 与 React Compiler](frontend/nextjs/turbopack-and-build.md)
    - [部署形态与运行时：Vercel、self-hosting 与环境配置](frontend/nextjs/deployment-and-runtimes.md)
    - [Pages Router vs App Router：对比、迁移与取舍](frontend/nextjs/pages-router-vs-app-router.md)
  - [`remix/`](frontend/remix/)
    - [Remix 常见面试题总结](frontend/remix/summary.md)
    - [Remix 哲学与版本演进：Web 标准路线、React Router 7/8 与 Remix 3](frontend/remix/philosophy-and-evolution.md)
    - [嵌套路由与并行加载：路由模型、文件约定与资源管理](frontend/remix/nested-routing-and-resources.md)
    - [loader 与 action 数据流：执行模型、重新校验与并发导航](frontend/remix/loader-action-data-flow.md)
    - [表单与变更：渐进增强、fetcher 与乐观 UI](frontend/remix/forms-fetchers-optimistic-ui.md)
    - [SSR、水合与流式渲染：从 defer 到 single fetch](frontend/remix/ssr-hydration-and-streaming.md)
    - [错误边界：路由级错误模型、状态码与排查](frontend/remix/error-boundaries.md)
    - [Vite 工程化：插件架构、HMR/HDR 与部署适配](frontend/remix/vite-and-engineering.md)
    - [HTTP 语义实践：缓存头、Cookie 与会话](frontend/remix/http-semantics-cache-sessions.md)
    - [Remix vs Next.js：心智模型对比与选型判断](frontend/remix/remix-vs-nextjs-selection.md)
- [`distributed-systems/`](distributed-systems/)
  - [分布式系统常见面试题总结](distributed-systems/summary.md)
  - [CAP、BASE 与一致性模型：分布式系统的理论地基](distributed-systems/cap-and-consistency-models.md)
  - [共识算法：从 Paxos 到 Raft 与 ZAB](distributed-systems/consensus-and-raft.md)
  - [分布式事务：从 2PC 到 Seata 与消息最终一致性](distributed-systems/distributed-transactions.md)
  - [分布式锁：Redis、ZooKeeper 与 etcd 的实现与选型](distributed-systems/distributed-locks.md)
  - [分布式 ID：Snowflake、号段与 UUID 的取舍](distributed-systems/distributed-id-generation.md)
  - [幂等与去重：分布式系统的正确性防线](distributed-systems/idempotency-and-dedup.md)
  - [RPC 与服务治理：注册发现、负载均衡与无状态化](distributed-systems/rpc-and-service-governance.md)
  - [限流、熔断与降级：分布式系统的过载保护](distributed-systems/rate-limiting-and-circuit-breaking.md)
  - [一致性哈希与数据分片：分布、路由与扩容](distributed-systems/consistent-hashing-and-sharding.md)
  - [时钟与顺序：从 Lamport 时钟到 TrueTime 与 HLC](distributed-systems/clocks-and-ordering.md)
  - [分布式追踪：Dapper 模型与 OpenTelemetry 实践](distributed-systems/distributed-tracing.md)
- [`ai-coding/`](ai-coding/)
  - [AI Coding（AI 辅助编程）常见面试题总结](ai-coding/summary.md)
  - [大模型如何写代码：Token、上下文窗口与生成机制](ai-coding/llm-fundamentals-for-coding.md)
  - [代码补全工程：FIM、上下文拼接与低延迟](ai-coding/code-completion-engineering.md)
  - [提示词与上下文工程：让模型看见对的代码](ai-coding/prompt-and-context-engineering.md)
  - [仓库级检索与代码 RAG：从切块到 rerank](ai-coding/repo-retrieval-and-rag.md)
  - [Coding Agent 原理：Agent Loop、工具调用与任务规划](ai-coding/coding-agents.md)
  - [MCP 与工具生态：协议、能力与安全边界](ai-coding/mcp-and-tool-integration.md)
  - [AI 代码评审与测试：验证闭环怎么建](ai-coding/ai-code-review-and-testing.md)
  - [AI Coding 安全与治理：注入、泄露与供应链](ai-coding/security-and-governance.md)
  - [AI Coding 效果评估：基准、指标与 ROI](ai-coding/evaluation-and-metrics.md)
  - [团队落地与选型：从个人提效到流程重构](ai-coding/team-adoption-and-practices.md)

每个主题目录下的 `summary.md`（总结文档）为入口，其余为专题文档。后续会按「语言与运行时 → 数据库 → 缓存与消息 → 前端与 BFF → 系统设计与工程实践」逐步补充，新文档会同步补进上面的文件树。

---

## 目录约定

每个主题目录对应一个技术主题，可直接位于根目录（如 `redis/`），也可按领域分层（如 `backend/java/spring/`）；目录内按「一份总结 + 若干专题」组织。**总结文档在每个主题目录中固定命名为 `summary.md`**，是该主题的入口；专题文档使用英文 kebab-case 描述性命名。标题与正文为简体中文，具体文档见上方「内容导航」。

---

## 如何使用

- **先总后分**：先读某个主题下的总结类文档，建立整体认知；再按需读该主题目录下的专题文档，深挖底层实现与工程细节。
- **按问题查**：总结类文档的目录与文末速记可直接定位考点，适合临场复习。
- **对照源码读**：专题文档中的关键结构、函数通常标注了源码出处，建议边读边对照实现。
- 文档中的 mermaid 图需要支持 mermaid 的 Markdown 阅读器（GitHub、Typora、VS Code 插件等）才能正常渲染。

---

## 写作约定

新增文档时遵循以下约定，保持全库风格一致：

1. **入口固定**：每个主题目录的总结/入口文档统一命名为 `summary.md`，不因主题不同而改名；专题文档用英文 kebab-case 描述性命名。`summary.md` 在「怎么用」一节罗列本主题的专题文档及链接，新增专题时同步更新；专题文档开头用一行「所属主题」链接回 `summary.md`。
2. **开篇一句话概括**：用一段引用块说清这篇文档解决什么问题。
3. **给出阅读路线**：用表格区分初级 / 中级 / 高级 / 选型读者的关注章节，再列目录。
4. **表格优先**：对比、速查、复杂度、命令清单尽量用表格表达。
5. **讲清边界**：不仅写「怎么用」，还要写「什么时候不成立、代价是什么」。
6. **理论与实践结合**：关键结论配示意图、源码片段或可运行示例，面试类内容附追问方向。
7. **文末速记**：用几句话或一页内容帮助读者快速回忆。
8. **标注阅读时间**：开篇引用块后加一行「预计阅读时间：大约 xx 分钟」，按全文精读约 500 字/分钟估算、取 5 的整数倍。

---

## 参与维护

本项目为个人知识库，欢迎通过 Issue 指出错误或补充内容。提交前请确认：

- 文档可正常渲染，内部链接有效；
- 新增文档已登记到上方「内容导航」；
- 一次提交聚焦一个主题，提交信息说明新增或修改的文档。

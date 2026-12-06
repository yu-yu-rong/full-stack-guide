# JavaScript 高频面试题速记（80% 面试场景）

> 一句话定位：这是 JavaScript 面试前的小抄，只覆盖约 80% 面试场景的高频题，面试前 15 分钟速览用；完整深挖版见 [summary.md](summary.md)。

预计阅读时间：大约 15 分钟

## 高频考点速查表

| 考点 | 一句话答案（可直接背） | 常见追问方向 |
| --- | --- | --- |
| Q1 · 单线程为什么还能异步？ | 耗时操作交给宿主线程，回调入队由事件循环调度回主线程 | 宿主线程分工 / 长任务卡渲染 |
| Q2 · 八种类型与类型检测怎么选？ | 7 种原始类型加 object；typeof 认原始值，数组用 Array.isArray | typeof null / 跨 realm 失效 |
| Q3 · 隐式类型转换的规则？ | 对象转原始值先看 Symbol.toPrimitive，再试 valueOf | 空数组判等 / 加号拼接 |
| Q4 · ==、=== 与 Object.is 的区别？ | == 按规范转换，=== 不转换，Object.is 修正 NaN 与正负零 | null 与 0 / 判空写法 |
| Q5 · 0.1 加 0.2 为什么不是 0.3？ | number 是双精度浮点，十进制小数转二进制被截断，误差在表示时就产生 | toFixed 舍入 / 金额方案 |
| Q6 · var、let、const 与 TDZ？ | var 函数作用域且提升为 undefined，let/const 块级有 TDZ | const 锁绑定 / 全局挂载 |
| Q7 · 变量提升是怎么回事？ | 创建阶段登记声明：函数声明整体提升，var 只提升声明 | 函数表达式 / class 提升 |
| Q8 · 闭包是什么？有什么代价？ | 函数加定义处词法环境引用，捕获的是绑定；代价是变量常驻 | 内存泄漏 / 循环闭包 |
| Q9 · 循环里的 setTimeout 为什么同值？ | 回调共享同一个函数作用域变量；let 每轮新建块级绑定 | 共享绑定 / 无 let 怎么改 |
| Q10 · this 的绑定规则与优先级？ | 调用时确定：new 高于显式、显式高于隐式、隐式高于默认 | 严格模式 / bind 后被 new |
| Q11 · this 什么时候会丢？怎么修？ | 方法被赋值、传参、解构后脱离对象调用，this 落全局或 undefined | setTimeout / class 方法绑定 |
| Q12 · 原型链怎么串起来？ | 实例 __proto__ 指向构造函数 prototype，逐级向上直到 null | instanceof 手写 / 纯字典对象 |
| Q13 · ES5 继承有几种？class 是糖吗？ | 演进主线是修引用共享与父构造器重复调用；class 是糖但有差异 | 寄生组合式 / 与函数差异 |
| Q14 · 宏任务与微任务的顺序？ | 一个宏任务，再清空全部微任务，需要时渲染；rAF 不属于宏任务 | 微任务饿死 / Node 差异 |
| Q15 · Promise 状态机与 then 链？ | 三态不可逆，executor 同步、then 微任务，错误冒泡到最近 catch | 值穿透 / unhandledrejection |
| Q16 · async/await 的本质？ | 概念上等于生成器加自动执行器，返回 Promise，await 后续进微任务 | 串行并行 / 异常捕获 |
| Q17 · all、allSettled、any、race 怎么选？ | 快速失败用 all，全等齐用 allSettled，一成功用 any，一敲定用 race | 空数组语义 / 超时不取消 |
| Q18 · CommonJS 与 ESM 的本质差异？ | CJS 运行时加载、值拷贝；ESM 编译时静态、只读活绑定 | tree shaking / 循环依赖 |
| Q19 · 浅拷贝与深拷贝怎么实现？ | JSON 有损、structuredClone 有类型边界、手写要解循环保原型 | 丢失清单 / 函数怎么办 |
| Q20 · ES6+ 有哪些必会特性？ | 块级作用域、解构展开、箭头函数、class、Module、可选链与空值合并 | 默认值时机 / 与或混用 |
| Q21 · 线上内存泄漏怎么排查？ | 泄漏是不再需要却仍可达；看趋势，三快照加 Retainers 定位 | detached DOM / 弱引用 |

## 高频问答

### 一、语言模型与类型判断

#### Q1. JavaScript 是单线程的，为什么还能做异步？

**一句话结论**：JS 执行只有一个调用栈，但耗时操作交给宿主的其他线程或系统机制，完成后把回调排进队列，由事件循环调度回主线程。

**展开要点**：
- 浏览器里定时器、事件触发、网络各有线程，JS 主线程与渲染互斥
- Node 靠 libuv：文件 IO、DNS 走线程池（默认 4 线程），网络 IO 走系统异步机制
- CPU 密集任务用 Web Worker 或 worker_threads，不占主线程
- 长任务会卡住渲染与输入响应，这是性能题的底层原因
- 事件循环不属于 ECMAScript，宏任务与渲染归 HTML 标准

**常见追问**：
- 追问：单线程是缺点吗？→ 应对：是取舍，避免 DOM 多线程竞争；工程上拆长任务、把计算移出主线程
- 追问：Web Worker 能解决所有卡顿吗？→ 应对：不能，通信有序列化成本且无 DOM 访问，只适合把纯计算移出去
- 追问：事件循环是 ECMAScript 规定的吗？→ 应对：不是，ECMA-262 只管微任务，宏任务与渲染归 HTML 标准，Node 归 libuv

#### Q2. 八种数据类型是什么？类型检测怎么选？

**一句话结论**：七种原始类型加 object；检测手段各有失效边界，没有一种能通吃。

**展开要点**：
- undefined、null、boolean、number、string、symbol、bigint 加 object
- typeof null 返回 object，是早期类型标签的历史 bug；函数返回 function
- typeof 对未声明变量返回 undefined，但对 TDZ 中的 let 仍抛 ReferenceError
- instanceof 沿原型链找，原始值恒 false，跨 realm 失效
- Array.isArray 跨 realm 安全；toString.call 可被 Symbol.toStringTag 伪造

**常见追问**：
- 追问：跨 iframe 的数组为什么 instanceof 为 false？→ 应对：每个 realm 有自己的 Array.prototype，isArray 查内部槽所以安全
- 追问：typeof 能安全探测变量存在吗？→ 应对：只能探测未声明变量，TDZ 里的 let/const 照样抛错

#### Q3. 隐式类型转换是怎么发生的？

**一句话结论**：对象转原始值走 ToPrimitive，先试 Symbol.toPrimitive，否则按 hint 依次试 valueOf 与 toString；加号只要一侧是字符串就做拼接。

**展开要点**：
- hint 为 number 时 valueOf 优先，string 时 toString 优先，default 同 number
- Date 是例外：default hint 走 string，所以日期与字符串相加是拼接
- '5' - 2 得 3，减法只有数值语义；true + true 得 2
- Number(null) 是 0，Number(undefined) 是 NaN，Number('') 是 0
- falsy 只有八个：false、0、负零、0n、空串、null、undefined、NaN

**常见追问**：
- 追问：空数组与取反后的自己为什么相等？→ 应对：取反得 false，两侧先后转成 0，每步都是规范确定的算法
- 追问：对象什么时候会被转成字符串？→ 应对：加号与判等会触发 ToPrimitive，模板字符串走 string hint 先调 toString
- 追问：空数组加空对象是什么？→ 应对：'[object Object]'，两侧都转成字符串再拼接

#### Q4. == 和 === 有什么区别？什么时候该用 ==？

**一句话结论**：=== 不做类型转换，但 NaN 不等于自身、正负零相等；== 允许隐式转换，Object.is 修正这两处。

**展开要点**：
- null == undefined 为 true，且它们不等于任何其他值
- number 与 string 比较时 string 转 number；含 boolean 时先转 number
- 对象与原始值比较时对象走 ToPrimitive；NaN 与任何值都不等
- null >= 0 为 true 而 null == 0 为 false：关系与相等是两套算法
- 实践：判空用 == null 或 ??，其余比较一律 ===

**常见追问**：
- 追问：Object.is 和 === 差在哪？→ 应对：Object.is(NaN, NaN) 为 true，对正负零判不等
- 追问：为什么 ESLint 允许 == null？→ 应对：一次覆盖 null 与 undefined，是规范里唯一的豁免

#### Q5. 0.1 加 0.2 为什么不等于 0.3？金额怎么算？

**一句话结论**：number 是 IEEE754 双精度浮点，十进制小数转二进制常是无限循环，存储阶段就被截断，误差在表示时就产生了。

**展开要点**：
- 64 位双精度分 1 位符号、11 位指数、52 位尾数
- 0.1 加 0.2 得 0.30000000000000004，再与 0.3 比较为 false
- 安全整数上限是 2 的 53 次方减一，超过就同样失真
- toFixed 不是精确舍入，1.005 的 toFixed(2) 得到 '1.00'
- 金额用整数分存储运算，展示层再除；大整数用 BigInt 或字符串

**常见追问**：
- 追问：浮点数怎么比较相等？→ 应对：用误差容限，差值绝对值小于 Number.EPSILON 或业务精度
- 追问：为什么不直接用 BigInt 算金额？→ 应对：BigInt 不能与 Number 混算、不能直接 JSON 序列化，除法还会截断
- 追问：求和有没有新方案？→ 应对：Math.sumPrecise 是 ES2026 的补偿求和，只解决累积误差

### 二、作用域、提升与闭包

#### Q6. var、let、const 有什么区别？TDZ 是什么？

**一句话结论**：var 是函数作用域、提升并初始化为 undefined；let/const 是块级作用域、提升但不初始化，声明前访问落在 TDZ 抛 ReferenceError。

**展开要点**：
- var 可重复声明、可重新赋值，脚本里还会挂到 globalThis
- let/const 不可重复声明；const 锁的是绑定不是值，对象内容照改
- TDZ 让声明前使用从静默的 undefined 变成显式错误
- typeof 救不了 TDZ，照样抛 ReferenceError
- class 声明也在 TDZ 中，这点与函数声明不同

**常见追问**：
- 追问：const 定义的对象能改吗？→ 应对：能改属性，不能重新赋值绑定
- 追问：for 循环里的 let 为什么每轮独立？→ 应对：规范为每轮创建新绑定并拷贝上一轮的值

#### Q7. 变量提升是怎么回事？

**一句话结论**：提升发生在执行上下文的创建阶段，函数声明整体提升，var 只提升声明，let/const 提升但处于 TDZ。

**展开要点**：
- 函数声明连函数体一起提升，调用写在声明前也能跑
- var 只提升声明、值是 undefined，提前调用函数表达式是 TypeError
- let/const/class 不会整体提升，提前访问是 ReferenceError
- 提升不是把代码挪到顶部，而是创建阶段先登记声明
- 块级函数声明在 sloppy 模式还有 Annex B 遗留语义

**常见追问**：
- 追问：函数声明与表达式差异的根源？→ 应对：创建阶段前者绑定完整函数对象，后者只绑定 undefined
- 追问：TDZ 为什么要存在？→ 应对：把隐蔽的 undefined bug 提前暴露，也让 const 语义自洽

#### Q8. 闭包是什么？为什么能记住变量？

**一句话结论**：闭包是函数加它对定义处词法环境的引用；外层函数返回后，只要内层函数还被引用，捕获的变量就不会被回收。

**展开要点**：
- 词法作用域在写代码时确定，与调用位置无关
- 闭包捕获的是变量绑定不是值快照，所以共享绑定会看到终值
- V8 会做作用域分析，只保留真正被引用的变量
- 代价是被捕获变量常驻内存，捕获大对象长期持有就是泄漏温床
- 调试器里看到的 Scope 是活引用，不是复制了一份环境

**常见追问**：
- 追问：闭包一定会内存泄漏吗？→ 应对：不会，不再需要却仍被引用的闭包才是
- 追问：闭包有什么典型应用？→ 应对：防抖节流、curry、memoize、once、模块模式，本质都是保存状态
- 追问：闭包里的变量什么时候释放？→ 应对：最后一个引用消失后随词法环境一起回收，不能手动释放

#### Q9. 循环里的 setTimeout 为什么都打印同一个值？

**一句话结论**：var 版本三个回调共享同一个函数作用域的 i，回调执行时循环早已结束；let 版本每轮新建块级绑定，所以输出 0、1、2。

**展开要点**：
- 回调是异步的，真正执行时同步循环已经跑完
- var 的 i 只有一个，终值是 3，所以打印三个 3
- let 由规范保证每轮新绑定，并把上一轮的值拷进新绑定
- 用 IIFE 或 setTimeout 的第三个参数也能固定当时的值
- 这是闭包捕获绑定而非快照的直接证据

**常见追问**：
- 追问：不用 let 怎么改？→ 应对：IIFE 造新作用域，或用 setTimeout 的额外参数传值
- 追问：这里考的是闭包还是事件循环？→ 应对：两者都有，闭包决定看到哪个变量，事件循环决定何时执行

### 三、this、原型与继承

#### Q10. this 的绑定规则和优先级是什么？

**一句话结论**：this 在调用时确定，优先级是 new 高于显式 call/apply/bind，高于隐式 obj.fn()，高于默认；箭头函数继承定义处外层 this。

**展开要点**：
- 默认绑定：非严格模式指向 globalThis，严格模式是 undefined
- 隐式绑定只看调用点紧邻的对象，a.b.fn() 的 this 是 b
- 显式绑定传 null 或 undefined 时，非严格下回落到 globalThis
- new 优先级高于 bind，绑定的 this 被忽略但预置参数仍生效
- 箭头函数没有自己的 this、arguments、prototype，也不能 new

**常见追问**：
- 追问：bind 之后还能改 this 吗？→ 应对：不能，是硬绑定；但 new 调用会覆盖它
- 追问：对象方法能用箭头函数吗？→ 应对：不能，对象字面量不构成作用域，this 会指向外层

#### Q11. 什么情况下 this 会丢？怎么修？

**一句话结论**：把方法从对象上摘下来再调用就丢了隐式绑定，赋值、传参、解构、起别名都会触发。

**展开要点**：
- 赋值后直接调用，this 落到 globalThis（非严格模式）
- setTimeout(obj.fn) 的 this 在浏览器是 window，在 Node 是 Timeout 对象
- 三种修法：bind 硬绑定、箭头函数包裹、class 字段箭头
- class 字段箭头每实例一份函数，实例多时内存开销更大
- constructor 里 bind 让方法留在原型上共享，也更好测试

**常见追问**：
- 追问：a.b.fn() 的 this 为什么是 b？→ 应对：隐式绑定只看调用点紧邻的对象，前面的访问与 this 无关
- 追问：React 类组件为什么老要 bind？→ 应对：方法作为回调传递时丢了 this，函数组件加 Hooks 天然规避

#### Q12. 原型链是怎么串起来的？instanceof 原理是什么？

**一句话结论**：实例的 __proto__ 指向构造函数的 prototype，prototype 上的 constructor 指回函数，属性查找沿原型链向上，终点是 null。

**展开要点**：
- Person.__proto__ 是 Function.prototype，函数也是对象
- Object.prototype.__proto__ 是 null，这是原型链终点
- instanceof 就是沿原型链找 C.prototype，手写即循环 getPrototypeOf
- instanceof 对原始值恒 false，跨 realm 失效，可被 Symbol.hasInstance 改写
- Object.create(null) 没有原型链，适合做纯字典

**常见追问**：
- 追问：prototype 和 __proto__ 什么关系？→ 应对：前者是函数上的显式属性，后者是对象的隐式原型，指向构造函数的 prototype
- 追问：__proto__ 是标准吗？→ 应对：是 Annex B 的历史访问器，工程上改用 getPrototypeOf 与 setPrototypeOf

#### Q13. ES5 继承有几种？class 到底是不是语法糖？

**一句话结论**：演进主线是修两个缺陷——引用属性被共享、父构造器被重复调用；class 底层仍是原型链，但有可观察差异。

**展开要点**：
- 原型链继承借用父实例当原型，引用共享且不能给父传参
- 组合继承调了两次父构造器，寄生组合式只调一次，是 ES5 最优解
- class 声明在 TDZ 中、自动严格模式、不 new 就抛 TypeError
- class 原型方法不可枚举，私有字段是语言级私有（品牌检查）
- extends 同时接好实例链与静态链，super 在构造器里调用父构造器

**常见追问**：
- 追问：class 到底是不是糖？→ 应对：底层是原型继承，但规范加了额外约束，答完全等价是错的
- 追问：class 为什么必须先 super 才能用 this？→ 应对：this 由父构造器创建并绑定，super 之前还没有 this

### 四、事件循环与异步

#### Q14. 宏任务和微任务的区别是什么？输出题怎么做？

**一句话结论**：浏览器每轮取一个宏任务执行，然后清空整个微任务队列，需要时再进渲染；输出题按同步、微任务、宏任务、再微任务的顺序推。

**展开要点**：
- 宏任务：整体 script、setTimeout、I/O、UI 事件、postMessage
- 微任务：then/catch/finally、queueMicrotask、MutationObserver、await 后续
- requestAnimationFrame 在渲染步骤里绘制前执行，不是宏任务
- 微任务不清完不渲染，无限递归 queueMicrotask 会卡死页面
- setTimeout 嵌套超过五层且延时小于 4ms 时被钳制到 4ms

**常见追问**：
- 追问：await 一个非 Promise 也会让出吗？→ 应对：会，后续代码进微任务队列，至少等一轮
- 追问：Node 和浏览器差在哪？→ 应对：Node 是 libuv 六阶段，nextTick 优先于微任务，I/O 回调里 setImmediate 必先
- 追问：setTimeout 0 为什么不是立即执行？→ 应对：要等当前任务与微任务清完，嵌套超五层还会钳制到 4ms

#### Q15. Promise 的状态机和 then 链怎么讲？

**一句话结论**：Promise 是三态不可逆的状态机，executor 同步立即执行，then 回调进微任务，错误沿链冒泡到最近的 catch。

**展开要点**：
- 进入 fulfilled 或 rejected 后不可再变，重复 resolve 静默忽略
- then 返回新 Promise，回调的返回值、抛错、返回 Promise 决定它的状态
- 回调没有 return 时下一个拿到 undefined，这就是值穿透
- catch 就是 then(undefined, fn) 的语法糖，finally 透传原值
- 链尾不挂 catch 就会触发 unhandledrejection

**常见追问**：
- 追问：resolve 一个 thenable 会怎样？→ 应对：被同化，多一轮微任务；resolve 一个 Promise 则直接跟随
- 追问：Node 里未处理的 rejection 会怎样？→ 应对：Node 15+ 默认抛错终止进程，不是打条日志就完事

#### Q16. async/await 的本质是什么？

**一句话结论**：async 函数概念上等价于生成器加自动执行器（教学类比，不是规范字面语法糖），返回 Promise，await 把后续代码切进微任务。

**展开要点**：
- async 函数的返回值会被 Promise.resolve 包装，抛错则变 rejected
- await 先同步求值右侧，再让出执行权，后续约等于 then 回调
- 历史脉络是回调、Promise、generator 加 co、async/await
- 无依赖的请求要先同时发起再 await，循环里逐个 await 是串行
- await 之后的异常不在调用处的 try/catch 里，除非调用处也 await

**常见追问**：
- 追问：为什么说它像 generator？→ 应对：可暂停加自动驱动是同一思路，但引擎为 async 定义了独立求值机制
- 追问：怎么让一批请求并行又允许部分失败？→ 应对：Promise.allSettled 收口，别用 all 一刀切
- 追问：await 和 all 哪个快？→ 应对：无依赖时 all 一次发起更快，逐个 await 是串行

#### Q17. Promise.all、allSettled、any、race 怎么选？

**一句话结论**：按失败语义选：all 快速失败，allSettled 全部等齐，any 一个成功即可，race 一个敲定即可。

**展开要点**：
- all 任一 rejected 立即 reject，其余结果丢弃，结果数组按输入顺序
- allSettled 永远 fulfilled，返回 status 加 value 或 reason
- any 全部失败才 reject，抛 AggregateError，errors 里是全部原因
- race 由第一个敲定者决定结果，不管是成功还是失败
- all 传空数组立即成功返回空数组，any 传空数组立即 AggregateError

**常见追问**：
- 追问：超时竞速用 race 有什么坑？→ 应对：落败请求不会取消，要配 AbortController 真正 abort
- 追问：还有哪些新静态方法？→ 应对：Promise.withResolvers 是 ES2024，Promise.try 是 ES2025

### 五、模块、对象与工程

#### Q18. CommonJS 与 ESM 的本质差异是什么？

**一句话结论**：CJS 运行时同步加载、输出值拷贝；ESM 编译时静态分析、输出只读的活绑定，差异决定了循环依赖、tree shaking 与互操作方式。

**展开要点**：
- CJS 拿到的是当时 module.exports 的引用快照，重新赋值看不到
- ESM 导出的绑定只读，导入方赋值直接抛 TypeError
- 顶层 this：CJS 是 module.exports，ESM 是 undefined
- CJS 不支持顶层 await，ESM 支持（ES2022）
- tree shaking 靠 ESM 静态结构加 package.json 的 sideEffects 声明

**常见追问**：
- 追问：CJS 导出对象后改属性为什么外面看得到？→ 应对：拷贝的是对象引用，改在同一对象上；答成深拷贝是高频错误
- 追问：循环依赖表现一样吗？→ 应对：CJS 拿到半成品 exports 静默出错，ESM 靠函数提升可用，访问未初始化绑定则 TDZ 报错
- 追问：require(esm) 现在能用吗？→ 应对：Node 22.12.0 起默认开启，但模块图含顶层 await 会抛 ERR_REQUIRE_ASYNC_MODULE

#### Q19. 浅拷贝和深拷贝怎么实现？各有什么坑？

**一句话结论**：浅拷贝只拷一层，嵌套对象仍共享；深拷贝里 JSON 方案有损、structuredClone 有类型边界、手写要处理循环引用与原型。

**展开要点**：
- Object.assign 与展开只拷自有可枚举键（含 Symbol），不拷原型和描述符
- assign 会触发目标 setter，展开是定义新属性，两者都会求值 getter
- JSON 方案丢 undefined、function、symbol，NaN 与 Infinity 变 null
- JSON 方案里 Date 变字符串、Map 与 Set 变空对象，BigInt 和循环引用抛错
- structuredClone 支持循环、Map/Set/Date，但不支持函数、DOM、Symbol，且丢原型

**常见追问**：
- 追问：结构化克隆为什么不能拷函数？→ 应对：闭包环境无法序列化，这是结构化克隆的根本边界
- 追问：手写深拷贝的关键点？→ 应对：WeakMap 解循环、ownKeys 拿全量键、按类型分支、保留原型
- 追问：到底怎么选？→ 应对：纯数据用 structuredClone，要保原型或描述符就手写，函数一般不拷

#### Q20. ES6+ 有哪些必会特性？容易踩什么坑？

**一句话结论**：ES6 是最大的一次升级，主线是块级作用域、模块化、类、异步基础设施；日常高频是解构、展开、箭头函数、可选链与空值合并。

**展开要点**：
- 解构的默认值只在 undefined 时生效，null 不会触发
- 对象展开是 ES2018，展开与 assign 都是浅拷贝
- 可选链只在左侧为 null 或 undefined 时短路，保护整条链
- 可选链不保护未声明变量，未声明的标识符照样抛 ReferenceError
- 空值合并只在 null 或 undefined 时取右值，保留 0、空串、false；与逻辑与、逻辑或混用必须加括号

**常见追问**：
- 追问：空值合并和逻辑或差在哪？→ 应对：逻辑或把 0、空串、false 也当无值，计数为 0 时会被误伤
- 追问：默认参数有什么特别？→ 应对：缺参或 undefined 才生效，且有独立作用域，可引用前面的参数

#### Q21. 线上内存泄漏怎么排查？

**一句话结论**：泄漏是不再需要的对象仍然可达；浏览器用 Performance Monitor 看趋势、三快照加 Retainers 定位，Node 看 memoryUsage 趋势加堆快照。

**展开要点**：
- 高频场景：遗忘的定时器与监听、detached DOM、无淘汰缓存、模块级 Map
- 三快照：基线、反复操作、回退并强制 GC，用 Comparison 看持续增长的差值
- 沿 Retainers 找到谁在引用它，detached DOM 直接搜 Detached
- Node 看 heapUsed 的锯齿基线是否持续抬升，GC 后回不去就是信号
- WeakMap 键是弱引用所以不可枚举，WeakRef 不保证时机，别用于关键状态

**常见追问**：
- 追问：WeakMap 为什么不可枚举？→ 应对：GC 随时可能回收键，枚举结果不确定，规范干脆禁止遍历和 size
- 追问：调大老生代上限能解决吗？→ 应对：只是扩容不是修复，泄漏仍按原速率增长，要按快照定位持有链

## 经典对比与选型

**表一：变量声明怎么选**

| 维度 | var | let 与 const | 怎么选 |
| --- | --- | --- | --- |
| 作用域 | 函数作用域 | 块级作用域 | 新代码一律块级，别用 var |
| 提升行为 | 提升并初始化为 undefined | 提升但处于 TDZ | 要"声明前报错"就用 let/const |
| 重复声明 | 允许 | 报错 | 团队协作用报错兜底 |
| 重新赋值 | 允许 | let 允许，const 不允许 | 默认 const，要改再用 let |
| 全局挂载 | 脚本里挂到 globalThis | 不挂 | 避免污染全局 |
| 结论 | 只用于兼容老代码 | 现代代码默认 | 默认 const，循环计数器用 let |

**表二：Promise 链与 async/await 怎么选**

| 维度 | Promise 链 | async/await | 怎么选 |
| --- | --- | --- | --- |
| 可读性 | 链式，长链难读 | 同步写法，线性 | 多步依赖流程用 async/await |
| 错误处理 | catch 收口，容易漏 | try/catch 直观 | 需要局部兜底用 try/catch |
| 并行 | all 与 allSettled 顺手 | 容易误写成串行 | 无依赖先发起再 await |
| 调试 | 堆栈跨 then 变浅 | 堆栈更接近同步 | 排查复杂链路优先 async/await |
| 结论 | 组合与静态方法强 | 流程表达强 | 流程用 await，组合用静态方法 |

**表三：判等怎么选**

| 维度 | == | === | 怎么选 |
| --- | --- | --- | --- |
| 类型转换 | 按规范隐式转换 | 不转换 | 默认用 === |
| NaN | 不等于自身 | 不等于自身 | 判 NaN 用 Number.isNaN |
| 正负零 | 相等 | 相等 | 需要区分时用 Object.is |
| null 与 undefined | 互相相等 | 不相等 | 判空用 == null 或 ?? |
| 结论 | 只用于 == null | 日常默认 | 要 NaN 或正负零语义时用 Object.is |

## 场景题速答

### 手写深拷贝

- 先判原始值与 null，直接返回；函数通常不拷、共享引用
- 用 WeakMap 记录已克隆对象，进入即查表，解决循环引用与同一性
- 建壳用 Object.create 加 getPrototypeOf 保原型，数组用空数组
- 按类型分支处理 Date、RegExp、Map、Set、ArrayBuffer 与 TypedArray
- 用 Reflect.ownKeys 递归，Symbol 键也要拷；要保描述符就改用 defineProperty

### 防抖与节流

- 防抖：闭包保存 timer，每次触发先 clearTimeout 再重设，只执行最后一次
- 节流：记录上次执行时间或 timer 占位，固定间隔内至多执行一次
- 都用 apply 保留调用处 this，组件卸载必须 cancel
- 选型：关心最终状态用防抖（搜索、resize），关心过程频率用节流（scroll）
- 动画对齐帧用 requestAnimationFrame，不要用 setTimeout 凑帧

### 并发限制调度器

- 入参是"返回 Promise 的函数数组"，不能是已经开跑的 Promise 数组
- 开 limit 个 worker 槽位，每个槽位完成一个任务就领下一个
- 结果按输入索引回填，不要按完成顺序 push
- 任一失败立即 reject；要收集成败就换成 allSettled 语义
- 限流不等于限速，重试要幂等加指数退避，超时配 AbortController

### 事件循环输出题

- 先跑完所有同步代码，注意 async 函数体在第一个 await 之前是同步的
- 再清空微任务，await 后续与 then 回调同属微任务
- 然后取下一个宏任务，执行完再清一次微任务，循环往复
- 遇到 resolve 一个 thenable，要多算一轮微任务

## 易错点

- **CJS 的值拷贝就是深拷贝** → 正确口径：拷的是 module.exports 的对象引用，改属性外面看得到，看不到的是重新赋值整个 exports 与原始值导出。
- **class 和函数构造器完全等价** → 正确口径：底层同为原型链，但 class 有 TDZ、自动严格、必须 new、原型方法不可枚举等可观察差异。
- **await 之后的代码还在同一个栈里** → 正确口径：await 让出后剩余部分成为微任务，异常不会落进调用处的 try/catch。
- **微任务不影响渲染** → 正确口径：微任务不清完不渲染，长微任务或无限递归 queueMicrotask 会直接卡帧。
- **调大老生代上限能解决内存泄漏** → 正确口径：只是扩容，泄漏仍按原速率增长，要按三快照法定位持有链。

## 文末速记

1. 单线程指一个调用栈，异步靠宿主线程加事件循环；ECMA-262 只规定微任务。
2. 八种类型，typeof null 是 object；数组用 Array.isArray，内置品牌用 toString.call。
3. 对象转原始值走 ToPrimitive；八个 falsy 值背熟，判空用 == null 或 ??。
4. var 函数作用域且初始化为 undefined，let/const 块级且声明前是 TDZ，const 锁绑定。
5. 闭包捕获的是绑定不是快照；var 循环共享 i，let 每轮新绑定。
6. this 调用时定：new 高于显式、显式高于隐式、隐式高于默认；摘下来调用就丢。
7. 实例 __proto__ 指向构造函数 prototype，终点是 null；instanceof 沿链找 prototype。
8. 浏览器一轮一个宏任务，再清空微任务，按需渲染；rAF 不是宏任务。
9. Promise 三态不可逆，executor 同步、then 微任务；async/await 是流程写法，不负责变快。
10. CJS 值拷贝、ESM 活绑定；JSON 深拷贝有损，structuredClone 丢原型，手写要解循环。

> 本文是 80% 场景速记版，完整深挖版见 [JavaScript 基础常见面试题总结](summary.md)。

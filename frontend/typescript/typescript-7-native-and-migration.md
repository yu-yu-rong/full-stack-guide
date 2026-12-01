# TypeScript 版本演进：从 5.x 到 7.0 原生编译器

> 一句话概括：TypeScript 7.0 不是「又一个语言版本」，而是把同一套类型检查器从 JavaScript 移植到 Go——**语义不变、速度变了一个量级，代价是暂时丢掉 compiler API**；本文按 4.9→7.0 的时间线讲清每个版本解决了什么、6.0 为什么是一次「有意的破坏」、7.0 快在哪里又卡在哪里，以及一条可回滚的迁移路线。

预计阅读时间：大约 105 分钟

所属主题：[TypeScript 常见面试题总结](summary.md)

**版本基线**：以 **TypeScript 7.0.2**（npm 发布于 2026-07-08）为基线，**TypeScript 6.0**（2026-03-23）作为迁移对照，5.x 的行为只作历史对照、不代表当前默认值。编译器锚点：5.x/6.0 用 JS 实现的 `src/compiler/*.ts`（`program.ts`、`checker.ts`、`emitter.ts`、`watch.ts`、`commandLineParser.ts`）；7.0 为 Go 实现，本文只写模块职责，**不编造 Go 文件路径**（官方变更清单见 `typescript-go` 仓库 `CHANGES.md`）。类型系统没有 ECMAScript 那样的正式规范，规范锚点用官方 Handbook / Release Notes 与 `lib.*.d.ts` 位置。

> 与兄弟专题的分工：本文讲**版本、默认值、编译器实现与迁移**；`satisfies` 的类型推导细节见 [类型系统基础](type-system-foundations.md)，`using` 的运行时资源语义见 [ES6+ 与现代 JavaScript](../javascript/es6-plus-and-modern-js.md#83-explicit-resource-managementusing--await-using)，`verbatimModuleSyntax`/`isolatedModules` 的模块语义见 [模块、声明文件与类型发布](modules-declarations-and-publishing.md)，tsconfig 逐项含义与类型性能度量见 [tsconfig、构建管线与类型性能](tsconfig-build-and-type-performance.md)（版本默认值与迁移口径以本篇为准，该篇只做链接）。

---

## 0. 阅读路线

| 读者 | 建议阅读 | 关注点 |
| --- | --- | --- |
| 初级（1 年内） | 1.1、1.2、1.3、2.2、5.4、附 | `satisfies` 与类型标注的区别、6.0 改了哪些默认值、`types: []` 报错怎么修 |
| 中级（1~3 年） | 1 全部、2、3.2~3.4、4、7 | 每个 5.x 特性解决什么问题、7.0 的性能从哪来、迁移要改哪些配置 |
| 高级（3 年+） | 3.1、3.3、3.5、5、6、8 | 并行模型与共享内存、无 API 的生态缺口、`stableTypeOrdering`、模板字面量 Unicode 语义 |
| 选型/架构 | 2.1、3.5、6、7.1~7.4、8.3、10 | 现在该不该升 7、混合方案怎么落地、收益怎么算、7.1 之后怎么排期 |

目录：

1. 演进总表：4.9 → 7.0 每个版本解决了什么
2. TypeScript 6.0：最后一次 JS 实现，也是迁移桥
3. TypeScript 7.0：Go 原生移植（Corsa / tsgo）
4. 硬错误清单：6.0 弃用 → 7.0 移除
5. 7.0 的行为细节：一处承诺与三处变化
6. 生态影响与现实约束
7. 迁移路线：从 5.9 到 7.0
8. 性能与收益评估
9. 面试表达：四个必答问题
10. 未来：7.1 与之后的节奏
11. 高频追问集
12. 参考资料
- 附：一页速记

---

## 1. 演进总表：4.9 → 7.0 每个版本解决了什么

### 1.1 一张表看完八年

> 时间口径：下表「发布」列取 npm 上该 minor 首个稳定版的发布日期（`npm view typescript time` 核对），只写有把握的年月。

| 版本 | 发布 | 关键特性 | 面试价值 |
| --- | --- | --- | --- |
| **4.9** | 2022-11 | `satisfies` 操作符；`in` 收窄未列举属性；`accessor` 自动访问器 | 高：`satisfies` 是「校验但不拓宽」的标准答案 |
| **5.0** | 2023-03 | 标准（stage-3）装饰器；`const` 类型参数；所有 enum 成为联合 enum；`export type *`；`verbatimModuleSyntax`；`moduleResolution: bundler` | 极高：装饰器、`const`、E9 三项都在这里 |
| **5.1** | 2023-06 | getter/setter 类型解耦；JSX 命名空间属性；无返回值函数不再要求 `undefined` 返回 | 中：写 `get`/`set` 不同型时才想起它 |
| **5.2** | 2023-08 | `using` / `await using` 与 `Symbol.dispose`；装饰器 metadata；具名/匿名的元组元素 | 高：H6 资源确定性释放 |
| **5.3** | 2023-11 | import attributes（`with`）；`switch (true)` 收窄；`resolution-mode` | 高：H7 + E10 的交汇点 |
| **5.4** | 2024-03 | `NoInfer`；`--module preserve`；闭包内保留收窄；`Object.groupBy` 类型 | 中高：`NoInfer` 是泛型推断调参的利器 |
| **5.5** | 2024-06 | 推断类型谓词；`isolatedDeclarations`；`${configDir}`；正则语法检查 | 高：类型谓词自动推断 + 为 7.0 并行 emit 铺路 |
| **5.6** | 2024-09 | 迭代器 helper 类型；`strictBuiltinIteratorReturn`（strict 家族）；`noUncheckedSideEffectImports`；`--noCheck` | 中：严格迭代器返回值是常见「升级后 `.value` 变 `T \| undefined`」 |
| **5.7** | 2024-11 | `rewriteRelativeImportExtensions`；未初始化变量检查；`--target es2024` | 中高：让「Node 直接跑 TS」与 tsc 产物共用一份 import 写法 |
| **5.8** | 2025-02 | `--module nodenext` 下 `require()` ESM；`--module node18`；`--erasableSyntaxOnly`；`--libReplacement` | 高：E9 + Node 类型剥离 |
| **5.9** | 2025-07 | `import defer`；`--module node20`；`tsc --init` 重写为现代严格配置 | 中：`tsc --init` 的输出就是 6.0 默认值的预告 |
| **6.0** | 2026-03 | **最后一个 JS 代码库版本**：默认值大改、弃用清单、`ignoreDeprecations: "6.0"`、`stableTypeOrdering`、`es2025` | 极高：H2，迁移桥 |
| **7.0** | 2026-07 | **Go 原生移植**：8~12x、共享内存并行、LSP；**无 compiler API**；`tsc6` 兼容包 | 极高：H1 + H11 |

**读表要点**：4.9~5.9 是「语言与工程能力」的渐进积累；6.0 是**唯一一次以破坏性默认值为主线的版本**；7.0 是**实现重写**。把 6.0 当成普通 minor 升级是迁移里最常见的误判。

### 1.2 4.9 `satisfies`：校验但不拓宽（H5）

**结论**：`satisfies T` 让表达式**必须可赋值给 `T`**，但**结果仍保留推断出的窄类型**——它补上了「类型标注会拓宽、`as` 会绕过检查」之间的空档。

```ts
type Route = { path: string; auth: boolean };

// 标注：类型被拓宽成 Record<string, Route>，键信息全丢
const a: Record<string, Route> = { home: { path: "/", auth: false } };
a.home;                 // Route（但 a.typo 也能过）

// 断言：any 说成什么就是什么，运行时可能是 1 而不是 boolean
const b = JSON.parse('{"home":{"path":"/","auth":1}}') as Record<string, Route>;
b.home.auth;            // 类型 boolean，运行时是数字 1

// satisfies：检查每个属性，同时保留键与字面量
const c = {
  home: { path: "/", auth: false },
  admin: { path: "/admin", auth: true },
} satisfies Record<string, Route>;
c.home.path;            // string
c.typo;                 // 编译错误：Property 'typo' does not exist
type Keys = keyof typeof c;   // "home" | "admin"
```

**机制**（编译器锚点：`src/compiler/checker.ts` 的 `checkSatisfiesExpression`）：`satisfies` 走**赋值性检查**（assignability），失败报错；但它**不改变表达式的类型**，所以 `typeof` 拿到的仍是字面量推断结果。对象字面量的「新鲜度」（freshness）仍在，多余属性照常报错。

**边界/代价**：

- `satisfies` 不产生运行时行为，也不做深拷贝/冻结；要字面量类型还得配 `as const`（`as const satisfies T` 是常见组合，顺序不能反）；
- 它**不能替代**运行期校验：`satisfies` 只保证「编译期形状」，`JSON.parse` 的返回值依旧要 zod 之类兜底（见 [运行时边界与校验](runtime-boundary-and-validation.md)）；
- 它只保证「这一次表达式」可赋值，不改变值的类型：用 `let` 接住后再赋值，仍按推断类型检查；对本来就是 `any` 的值，`any` 能赋给任何 `T`，`satisfies` 拦不住。

**实践/追问**：配置表、路由表、主题 token、i18n 字典这类「既要校验又要保留键」的对象，首选 `as const satisfies`。

> **追问：`satisfies` 和 `as` 的区别？** 期望答案：`as` 是**断言**，只在「足够重叠」时放行，可能把错的东西说成对的；`satisfies` 是**检查**，不通过就报错，且不改变结果类型。前者骗编译器，后者让编译器帮你验。

### 1.3 5.0：装饰器、`const` 类型参数、`verbatimModuleSyntax`

5.0 是 5.x 里信息量最大的一个版本，下面五项各自对应一条面试主线。

**(1) 标准装饰器（stage-3）**：语法与 legacy `experimentalDecorators` 不同——装饰器收到「被装饰值 + context 对象」，**不能修改属性描述符**，参数装饰器不支持。机制与迁移见 [类、装饰器与运行时](classes-decorators-and-runtime.md)，这里只记结论：**新代码不要开 `experimentalDecorators`**；依赖参数装饰器的框架（NestJS 部分写法、旧 Angular）仍要 legacy 模式。

**(2) `const` 类型参数**：

```ts
// 不加 const：T 推断为 [string, number]（元组，但元素被拓宽）
declare function tuple<T extends readonly unknown[]>(...args: T): T;

// 加 const：T 推断为 readonly ["a", 1]（保留字面量并加 readonly）
declare function tupleConst<const T extends readonly unknown[]>(...args: T): T;

const t = tupleConst("a", 1);   // readonly ["a", 1]
```

**机制**：rest 参数配泛型数组本来就会推断成元组，`const` 修饰符改变的是**元素是否保留字面量**——它让推断器按字面量推断并加 `readonly`，等价于调用处写了 `as const`，但作用于类型参数而不是值（已在 7.0.2 实测：`tuple("a", 1)` 得 `[string, number]`，`tupleConst("a", 1)` 得 `readonly ["a", 1]`）。**边界**：它只影响推断，不做运行时冻结；对已有变量（非字面量）没有效果；推断出的 `readonly` 可能让下游需要 `readonly` 兼容的签名。**实践**：路由表、`defineConfig`、`createQueryKeys` 这类「保留字面量键」的 API 用它替代「要求调用方写 `as const`」。

**(3) enum 联合**：5.0 起**所有 enum 都是联合 enum**（此前含计算成员的 numeric enum 不是），所以 `E.A | E.B` 能精确到成员、`switch` 能做穷尽检查。enum 的运行时坑（反向映射、`const enum` 与 `isolatedModules`）见 [类、装饰器与运行时](classes-decorators-and-runtime.md)。

**(4) `export type *`**：只导出类型，配合 `verbatimModuleSyntax` 表达「这条 re-export 纯类型」。

**(5) `verbatimModuleSyntax`（E9）**：

**结论**：开启后，**类型-only 的 import/export 必须显式写 `type`**，否则编译器**原样保留**该语句——不再根据「是否只用于类型」自动删除 import。

```ts
import { type User, createUser } from "./user";   // User 被擦除，createUser 保留
import type { Post } from "./post";               // 整条擦除
export type * from "./types";                     // 纯类型 re-export
```

**机制**：默认行为下，`import { User } from "./user"` 若 `User` 只当类型用，tsc 会把整条 import 删掉——这让「单文件转译」的工具（esbuild/SWC/Babel）无法复现，因为它们没有类型信息。`verbatimModuleSyntax` 把决策权交还给源码：**写了就留，`type` 就删**，从而让 tsc 与转译器的输出一致。

**边界/代价**：与 CommonJS 互操作时不能混格式（`import x = require()` 与 ESM `import` 不能同时出现）；老代码要批量补 `type`；对 `export =` 的库不友好。细节与 `isolatedModules` 的分工见 [模块、声明文件与类型发布](modules-declarations-and-publishing.md#2-verbatimmodulesyntax让类型擦除变得可预测)。

> `isolatedModules` 是更早、更弱的约束：它只要求「每个文件都能独立转译」（`const enum`、跨文件类型 re-export 等受限）；`verbatimModuleSyntax` 在它之上进一步规定 import/export 的**保留/擦除规则**。两者都开时，`verbatimModuleSyntax` 是行为约束，`isolatedModules` 是兜底检查。

**实践/追问**：新项目直接开；Vite/esbuild/SWC 项目应开——它让「编辑器不报错、构建却找不到运行时导出」这类问题在编译期暴露。

**E10：`nodenext` 与 `bundler` 的解析差异**（同一份代码换 `moduleResolution` 就会变）

| 维度 | `nodenext` | `bundler` |
| --- | --- | --- |
| 相对导入扩展名 | ESM 下必须写 `.js`（CJS 可省略；或开 `allowImportingTsExtensions` + rewrite） | 可省略扩展名 |
| `exports` / `imports` | 完整执行 Node 条件（`node`/`import`/`require`） | 按打包器条件解析，`imports` 子路径需打包器支持 |
| `require` 条件 | 按文件格式在 `require`/`import` 条件间切换 | 以 `import` 条件为主（`require` 需 `module: preserve` 等显式支持） |
| 适用场景 | Node 直接执行、库发布 | Vite/esbuild/webpack/Rspack |

组合表与扩展名规则的完整说明见 [模块、声明文件与类型发布](modules-declarations-and-publishing.md) 第 4 节（4.2 组合表 / 4.3 扩展名规则）。

### 1.4 5.1：getter 与 setter 类型解耦

**结论**：5.1 起同一个属性的 `get`/`set` 可以是**不同类型**，只要 getter 的返回类型能赋给 setter 的参数类型（历史上要求两者一致）。

```ts
class Box {
  #v: string | number = 0;
  get value(): string { return String(this.#v); }        // 读：窄
  set value(v: string | number) { this.#v = v; }         // 写：宽（5.1 前必须与 getter 同型）
}
```

**机制**：检查器把访问器对当作「读类型 / 写类型」两个位置分别检查，读位置用 getter 类型，写位置用 setter 参数类型；约束是 **getter 的返回类型必须能赋给 setter 的参数类型**（读窄写宽），反过来不允许。**边界**：这只影响类型层，运行时仍是同一属性；`keyof` 与映射类型看到的是**读类型**，所以「读窄写宽」意味着「读出来再写回去」不一定合法（`string` 可写进 `string | number`，但 `string | number` 读不出来）；访问器不参与 `strictPropertyInitialization` 的检查。**实践**：适合「写入时接受多种形态、读取时统一成一种」的包装类（setter 归一化 `string | number`，getter 只暴露 `string`），但要意识到它放松了「读写同型」的直觉假设，调用方不能假设 `obj.value = obj.value` 恒等。

### 1.5 5.2 `using`：确定性资源释放（H6）

**结论**：`using x = expr` 在**离开作用域时自动调用 `x[Symbol.dispose]()`**；`await using` 调用 `Symbol.asyncDispose()`。它把 `try/finally` 的清理责任从「人记得写」变成「语言保证」。

```ts
class TempFile implements Disposable {
  constructor(readonly path: string) {}
  [Symbol.dispose]() { /* fs.unlinkSync(this.path) */ }
}

function work() {
  using tmp = new TempFile("/tmp/report.csv");
  // ... 抛错也没关系
}   // 离开函数时自动 dispose（含异常路径）
```

`DisposableStack` 用于「多个资源 + 条件注册」：

```ts
function withLock() {
  using stack = new DisposableStack();
  stack.defer(() => console.log("release lock"));
  const conn = stack.use(openConnection());   // 返回值原样可用，退出时释放
  // ...
}   // 逆序释放：conn 先、defer 后
```

**机制**（编译器锚点：`src/compiler/checker.ts` 对 `UsingDeclaration` 的处理；降级时由编译器注入 `__addDisposableResource` helper，定义在 `emitHelpers` 中）：声明处检查值的类型是否为 `Disposable | null | undefined`（`await using` 则要求 `AsyncDisposable`）；降级到低 target 时编译器插入 helper，把「注册 → try/finally → 逆序 dispose」展开。释放顺序是**后进先出**；多个 dispose 抛错时用 `SuppressedError` 串起来。

**边界/代价**：

- 需要 lib 支持：`"lib": ["esnext", "esnext.disposable"]`（或 `es2022` + `esnext.disposable`），否则 `Disposable`/`Symbol.dispose` 类型不存在；
- 运行时需要引擎支持（Chrome 134+ / Node 24+），旧环境靠 tsc 的 helper 降级，但 **helper 只在 target 足够低时才注入**；
- 模块顶层 `using` 的释放时机是「模块求值结束」，语义正确但容易误判生命周期；
- 它不替代 `FinalizationRegistry`：`using` 是**确定性**释放，GC 是**不确定**兜底。

**实践/追问**：文件句柄、数据库连接、锁、临时目录、AbortController 的清理用 `using`；异步清理（flush 日志、断开 socket）用 `await using`。面试要能说出「它解决的是『异常路径漏清理』，不是『内存泄漏』」。

### 1.6 5.3：import attributes 与 `switch` 收窄

**结论**：`import data from "./x.json" with { type: "json" }` 是**给运行时/打包器的断言**；tsc 只做类型检查，**不降级也不改写**这条属性。`switch (true)` 的分支按 case 条件做收窄。

```ts
import pkg from "./package.json" with { type: "json" };
```

```ts
type Shape =
  | { kind: "circle"; r: number }
  | { kind: "square"; s: number };

function area(shape: Shape): number {
  switch (true) {
    case shape.kind === "circle": return Math.PI * shape.r ** 2;  // 这里 shape 已收窄
    case shape.kind === "square": return shape.s ** 2;
    default: {
      const _never: never = shape;   // 穷尽检查
      return _never;
    }
  }
}
```

**机制**：import attributes 是 ECMAScript 语法（ES2025 定稿），TS 5.3 支持 `with`，并把旧的 `assert` 标为废弃；`switch (true)` 的每个 `case` 表达式按布尔收窄规则作用到被判断的变量上（等价于一串 `if`）。**边界**：`assert` 在 7.0 是**硬错误**；`with` 需要 `module: esnext|nodenext|preserve` 且运行时/打包器认识它，`tsc` 自己不会把 JSON 内联；`switch (true)` 只对检查器能证明的条件收窄，复杂布尔组合仍要显式判断。**实践/追问**：JSON/CSS 模块导入的写法见 [模块、声明文件与类型发布](modules-declarations-and-publishing.md#46-import-attributesh7-with--type-json)。

### 1.7 5.4：`NoInfer` 与 `--module preserve`

**结论**：`NoInfer<T>` 告诉推断器「**不要从这个位置反推 `T`**」，用于「有默认值、但希望由主参数决定类型」的 API。

```ts
declare function createFSM<S extends string>(config: {
  initial: NoInfer<S>;       // 不从 initial 推 S
  states: S[];               // 只从 states 推
}): void;

createFSM({ initial: "idle", states: ["idle", "running"] });   // S = "idle" | "running"
createFSM({ initial: "typo", states: ["idle", "running"] });   // 报错：typo 不在 S 里
```

**机制**：`NoInfer<T>` 是一个内置的「推断屏障」（编译器内部标记），在推断阶段阻止该位置贡献候选类型，在检查阶段仍按 `T` 校验。**边界**：它只影响**推断**，不影响可赋值性；层层嵌套的 `NoInfer` 不会「传染」；对显式传入类型参数无效（显式优先）。**实践**：`createStore(initial, defaults)`、`defineQuery(keys, options)` 这类「默认值不该决定键集合」的签名。

`--module preserve`（5.4）：**原样保留** `import`/`require` 写法，交给打包器决定最终格式；隐含 `moduleResolution: bundler`、`esModuleInterop`、`allowSyntheticDefaultImports`。**边界**：tsc 不再做 CJS/ESM 转换，产物不能直接给 Node 跑；适合 Vite/esbuild/Rspack 这类「tsc 只查类型」的管线。

### 1.8 5.5：推断类型谓词与 `isolatedDeclarations`

**结论**：返回布尔值的单表达式函数，若函数体是「对参数的类型守卫」，编译器会**自动推断出 `x is T`**，不必手写返回类型。

```ts
const isString = (x: unknown) => typeof x === "string";
// 推断为 (x: unknown) => x is string
[1, "a"].filter(isString);   // string[]
```

**机制**：检查器对「单一 return、无显式返回类型、return 表达式是收窄条件」的函数做谓词推断；推断出的谓词参与调用方的控制流分析。**边界**：多 return、带副作用、谓词依赖外部变量的函数不推断；递归函数一般不推断；显式写了 `boolean` 就**不会**被升级成谓词。**实践**：`filter`/`find` 的回调直接用箭头函数，比手写 `(x): x is T =>` 更不容易写错。

`isolatedDeclarations`（5.5）要求**每个导出声明都有可独立推导的显式类型**（导出函数写返回类型、导出 const 写类型标注），从而让 `.d.ts` 可以**按文件生成**，不必先建全量 `Program`。这是「并行 emit / 第三方工具生成声明」的基础，也是 7.0 并行 emit 能吃到收益的前提之一。**代价**：注解负担重，第三方 `.d.ts` 不受影响；需要 `declaration: true`。

### 1.9 5.6：迭代器 helper 类型与严格内建迭代器

**结论**：5.6 给 `Iterator.prototype.map/filter/take/drop/flatMap/reduce/toArray` 补齐了类型（`IteratorObject<T, TReturn, TNext>`）；同时把 `strictBuiltinIteratorReturn` 并入 `strict`，**内建迭代器的 `next().value` 变成 `T | undefined`**。

```ts
const first = [1, 2, 3].values().next().value;
// strict 下：number | undefined（因为迭代器可能已结束）
```

**机制**：`IteratorResult<T, TReturn>` 的第二个参数此前默认是 `any`，导致 `.value` 被当成 `T`；5.6 起内建迭代器的 `TReturn` 是 `undefined`，`done: true` 时 `value` 就是 `undefined`，类型必须体现。**边界**：这是**升级后最常见的「类型变宽」来源**，不是 bug；`lib` 需包含 `es2015.iterable` 及以上；自定义迭代器若返回 `TReturn = any` 不受影响。**实践**：用 `for...of` 或 `.toArray()` 而不是手动 `next().value`；确实知道非空时断言并注释原因。

同版本还有 `noUncheckedSideEffectImports`（6.0 起默认 `true`）与 `--noCheck`（只 emit 不检查，用于「转译交给 tsc、检查交给 CI」的拆分）。

### 1.10 5.7：`rewriteRelativeImportExtensions`

**结论**：5.7 的新增是 **`rewriteRelativeImportExtensions`**——源码里写 `./math.ts`，emit 时改写成 `./math.js`，让「Node 直接跑 TS（类型剥离）」与「tsc 产物」共用同一份 import 写法。**`paths` 可以脱离 `baseUrl` 是 4.1 起就有的能力，不是 5.7 的变化**；`baseUrl` 的弃用与移除发生在 6.0/7.0（见第 4 节）。

```json
{
  "compilerOptions": {
    "module": "nodenext",
    "allowImportingTsExtensions": true,
    "rewriteRelativeImportExtensions": true
  }
}
```

**机制**：`allowImportingTsExtensions` 允许源码写 `.ts` 后缀；`rewriteRelativeImportExtensions` 在 emit 时把**相对说明符**的扩展名换成运行时扩展名（`.ts/.tsx/.mts/.cts` → `.js/.jsx/.mjs/.cjs`）。两者配合，同一份源码既能被 Node 类型剥离直接执行，也能被 tsc 正常产出。

**边界/代价**：只改写**相对路径**，`node_modules` 与 `paths` 别名不动；`allowImportingTsExtensions` 与 `noEmit` 的互斥在 5.7 后放宽（有 rewrite 时可 emit）。**实践**：这是为「Node 24+ 直接执行 TS」准备的版本，与 `baseUrl` 迁移无关；升级 7.0 时只需删 `baseUrl`、保留 `paths`（见 7.4）。

> `paths` 与 `baseUrl` 的版本账：**4.1** 起 `paths` 可省略 `baseUrl`；**6.0** 弃用 `baseUrl`（TS5101）；**7.0** 移除（TS5102）。所以 5.7 不需要为「`paths` 相对化」负责，它只负责扩展名改写。

### 1.11 5.8：`require(esm)` 类型与 `--erasableSyntaxOnly`

**结论**：`--module nodenext` 下，`require()` 一个 ESM 文件会被**按模块命名空间类型**处理（对应 Node 22+ 的 `require(esm)` 能力）；`--erasableSyntaxOnly` 则禁止所有「有运行时语义、但无法被单文件擦除」的语法。

```ts
// module: nodenext
const esm = require("./esm-module.mjs");   // 类型 = 该模块的命名空间
```

```json
{
  "compilerOptions": {
    "module": "nodenext",
    "erasableSyntaxOnly": true
  }
}
```

`erasableSyntaxOnly` 会拒绝：`enum`、带值的 `namespace`、构造函数参数属性（`constructor(private x: number)`）、`import =` / `export =`。**机制**：这些语法都需要**代码生成**，而 Node 的 type stripping、esbuild/SWC 的单文件转译只能「删类型」，不能「造运行时代码」。**边界**：最激进的约束，存量项目几乎一定要改代码；但它换来的是「任何单文件转译器都能正确跑你的源码」。**实践/追问**：新库、要在 Node 里直接跑 `.ts` 的项目、以及想最大化 7.0 并行 emit 收益的项目，值得逐步打开；用 `const` 对象 + `as const` 替代 `enum`。

### 1.12 5.9：`import defer`、`--module node20` 与新 `tsc --init`

**结论**：`import defer * as ns from "./mod"` 让模块**延迟到首次访问属性时才求值**；`--module node20` 固定 Node 20 的解析行为；`tsc --init` 生成的默认配置被重写成「现代严格基线」。

```ts
import defer * as feature from "./feature.js";
// 模块此刻未求值
feature.run();   // 首次访问触发求值
```

**机制**：`import defer` 是 ECMAScript 的延迟模块求值提案，TS 只支持**命名空间导入**，且**不做降级**——只在 `module: esnext|preserve` 下可用。**边界**：命名导入/默认导入不支持；打包器与运行时支持参差；对「启动时不想加载的重模块」有价值，但不能替代动态 `import()`（后者是异步的）。

`tsc --init` 的新默认值（5.9 起）已经是 6.0 的预告：`module: nodenext`、`target: esnext`、`types: []`、`strict: true`、`verbatimModuleSyntax: true`、`isolatedModules: true`、`noUncheckedSideEffectImports: true`、`noUncheckedIndexedAccess: true`、`exactOptionalPropertyTypes: true`。**这意味着：5.9 新建的项目迁到 6.0 几乎无痛，老项目才是重灾区。**

---

## 2. TypeScript 6.0：最后一次 JS 实现，也是迁移桥（H2）

### 2.1 定位：不是功能版本，是「对齐 7.0 的校准版本」

**结论**：6.0（2026-03-23）官方定位是**最后一个基于 JavaScript 代码库的版本**，作用是「在 7.0 到来前，把默认值、弃用项、输出顺序都对齐到原生实现」，让 7.0 能宣称「**6.0 能干净编译的代码，7.0 编译结果一致**」。

```mermaid
flowchart LR
  A["5.9（2025-07）<br/>JS 实现，功能完备"] --> B["6.0（2026-03）<br/>JS 实现，默认值对齐 + 弃用"]
  B --> C["7.0（2026-07）<br/>Go 实现，语义一致"]
  B -.->|"同一份类型检查器逻辑"| C
  A -.->|"直接跳 7.0：默认值与硬错误混在一起，无法定位"| C
```

**机制**：6.0 与 7.0 共享同一套类型检查规则（7.0 是**移植**不是重写），所以 6.0 提前把「7.0 会报错的配置」变成「6.0 的弃用警告」，把「7.0 的确定性输出顺序」变成 `--stableTypeOrdering` 开关。**边界**：6.0 自己是**破坏性**的——默认值一改，大量「没写 strict」的项目会突然报错，这不是回归，是设计。**实践**：把 6.0 当作「一次性缴清技术债」的窗口，而不是可跳过的中间版本。

### 2.2 默认值变化：七项，每一项都有代价

| 选项 | 5.9 默认 | 6.0/7.0 默认 | 直接后果 |
| --- | --- | --- | --- |
| `strict` | `false` | **`true`** | 没显式配 strict 的项目突然出现大量 `strictNullChecks` 等错误 |
| `module` | 随 target 推导 | **`esnext`** | CJS 项目必须显式写 `commonjs`/`nodenext` |
| `target` | `es5`（5.9 实测默认；ES3 是 4.x 的默认，5.0 弃用、5.5 移除） | **当前最新稳定 ES（浮动，6.0 为 `es2025`）** | 产物不再向下兼容老运行时 |
| `types` | 自动加载全部 `@types/*` | **`[]`** | `process`/`Buffer`/`describe`/`expect` 全部「找不到名称」 |
| `rootDir` | 从输入文件推断 | **tsconfig 所在目录** | 产物多一层 `dist/src/...` |
| `noUncheckedSideEffectImports` | `false` | **`true`** | `import "./x.css"` 这类无声明副作用导入报错 |
| `libReplacement` | `true` | **`false`** | 不再自动找 `@typescript/lib-*` 替换包，减少每次构建的失败解析 |

**为什么改（面试要点，按「安全 / 性能 / 可预测」三条线归纳）**：

- **安全默认**：`strict: true`、`noUncheckedSideEffectImports: true` —— 新项目开箱即安全；副作用导入在编译期暴露，而不是运行时 `MODULE_NOT_FOUND`。
- **性能**：`types: []` 不再扫描 `node_modules/@types` 下所有包（官方称很多项目因此构建时间下降 20%~50%）；`libReplacement: false` 去掉每轮构建里大量失败的模块解析。
- **可预测产物**：`rootDir` 固定为配置目录，输出布局不再随 `include` glob 漂移；`target` 浮动避免「默认停在 es5」这种十年不动的陈旧基线。
- **对齐生态**：`module: esnext` 承认 ESM 已是默认交付格式。

**边界**：6.0/7.0 在 `module: esnext` 下 `moduleResolution` 的**实际默认是 `bundler`**（`--traceResolution` 可验证；官方发布说明未单列这一条推导）；仍建议**显式**写 `bundler`（打包器）或 `nodenext`（Node），避免编辑器/CI 的版本差异把默认值变化变成环境问题。

**实践**：一张「症状 → 修法」表放在迁移手册里最省事。

| 症状 | 原因 | 修法 |
| --- | --- | --- |
| `Cannot find name 'process'` | `types: []` | `"types": ["node"]`（测试配置再加 `"jest"`/`"vitest/globals"`） |
| 产物在 `dist/src/index.js` | `rootDir` 默认配置目录 | `"rootDir": "./src"`，并核对 `package.json` 的 `types`/`exports` |
| `Cannot find module './global.css'` | `noUncheckedSideEffectImports` | 补 `*.css` 的 `declare module`，或确认该导入应带类型 |
| 突然大量 `Object is possibly 'undefined'` | `strict: true` | 按目录渐进修，不要全局关 strict |
| `require`/`module` 不存在 | `module: esnext` | CJS 项目显式 `"module": "nodenext"` 或 `"commonjs"` |

### 2.3 弃用清单与 `ignoreDeprecations: "6.0"`

**结论**：6.0 把 7.0 的硬错误提前变成**弃用诊断**，用 `"ignoreDeprecations": "6.0"` 可以临时压掉，**但 7.0 不再支持任何被弃用项**——这个开关只是「延期」，不是「豁免」。

```json
{
  "compilerOptions": {
    "ignoreDeprecations": "6.0"
  }
}
```

**机制**：编译器在 `commandLineParser.ts` 里对每个已弃用选项发一条 category 为 deprecation 的诊断；`ignoreDeprecations` 的值是**版本字符串**（`"5.0"`/`"6.0"`），只压制「该版本及更早」的弃用。6.0 的完整清单见第 4 节。**边界**：`--downlevelIteration` 即便显式设为 `false` 也会报弃用错误（「任何设置都算」）；`outFile` 在 6.0 只是 **TS5101 弃用（仍可用）**，到 7.0 才以 **TS5102 移除**。**实践**：迁移期先开 `ignoreDeprecations: "6.0"` 让 CI 变绿，再逐条清；**上线 7.0 前必须删掉这个字段并确认零弃用**。

### 2.4 6.0 的新特性：少而实用

| 特性 | 一句话 | 对迁移的意义 |
| --- | --- | --- |
| 无 `this` 方法的推断改善 | 不引用 `this` 的函数/方法不再被视为「上下文敏感」，参数推断不再依赖属性书写顺序 | 减少「换个属性顺序就报错」的玄学 |
| `#/` subpath imports | `"imports": { "#/*": "./dist/*" }` 在 `nodenext`/`bundler` 下可用 | 包内私有别名，替代 `paths` 的部分场景 |
| `bundler` + `commonjs` | 允许 `module: commonjs` 配 `moduleResolution: bundler` | `node` 解析被弃用后的升级路径 |
| `stableTypeOrdering` | 让联合类型/声明输出的顺序与 7.0 一致 | 迁移期对比 `.d.ts` 的**诊断工具**，可能让检查慢 25% |
| `es2025` target/lib | 新增 `RegExp.escape`，并把 `Promise.try`、Iterator/Set 方法从 `esnext` 移入 | 不再需要 `esnext` 就能用这些 API |
| Temporal 类型 | `lib: ["esnext"]` 或 `["esnext.temporal"]` | 为 Temporal 落地提前拿到类型 |
| `getOrInsert` | `Map`/`WeakMap` 的 `getOrInsert`、`getOrInsertComputed` | 缓存/分组写法更短 |
| `dom` lib 合并 | `dom.iterable`/`dom.asynciterable` 并入 `lib.dom.d.ts`，原两个文件变空 | 只写 `"lib": ["dom"]` 就能 `for...of` 遍历 `NodeList` |

```ts
// getOrInsert（ES2026 的 Map upsert，6.0 起有类型）
const cache = new Map<string, string[]>();
cache.getOrInsertComputed("k", () => []).push("v");

// RegExp.escape（es2025 lib）
const safe = new RegExp(RegExp.escape("a.b"));
```

**边界**：`stableTypeOrdering` 在 6.0 是**开关**（默认关），在 7.0 是**恒为 true、不可关闭**；它只保证「顺序确定」，不改变类型本身。`#/` 只支持以 `#/` 开头的模式（Node 的 subpath imports 规则），不是任意 `#foo`。

### 2.5 TS5112 与 `--ignoreConfig`

**结论**：当目录里有 `tsconfig.json`、又在命令行直接传文件时，6.0 起报 **TS5112**（此前是「静默忽略配置」）；要保留旧行为必须显式加 `--ignoreConfig`。

```text
error TS5112: tsconfig.json is present but will not be loaded if files are specified on commandline. Use '--ignoreConfig' to skip this error.
```

```bash
# 单文件检查（明确不加载 tsconfig）
tsc --ignoreConfig --noEmit src/scratch.ts

# 正常项目检查
tsc -p tsconfig.json --noEmit
```

**机制**：命令行传文件与项目配置是两套互相矛盾的输入源，此前「传了文件就静默丢配置」导致大量「本地单文件过、项目构建挂」的误判；6.0 把它变成显式错误，把选择权交给用户。**边界**：`--ignoreConfig` 是 6.0 新增、7.0 保留；它只影响「是否加载 tsconfig」，不影响 `--noEmit` 等其它开关。**实践**：CI 里统一用 `tsc -p`；临时脚本检查用 `--ignoreConfig`，不要靠「文件参数」隐式绕过配置。

---

## 3. TypeScript 7.0：Go 原生移植（Corsa / tsgo）（H1）

### 3.1 从公布到 GA：16 个月

**结论**：7.0 是 TypeScript 编译器与语言服务的**Go 原生移植**，项目代号 **Corsa**（原 JS 代码库代号 Strada），预览期二进制叫 **tsgo**，2026-07-08 以 `typescript@7.0.2` 正式 GA。官方定位是 **port, not rewrite**：类型检查规则、错误信息、emit 结果都应与 6.0 一致。

| 时间 | 事件 |
| --- | --- |
| 2025-03-11 | Anders Hejlsberg 发布《A 10x Faster TypeScript》，公布 Go 移植计划与首批基准 |
| 2025 年内 | `@typescript/native-preview` 预览包（`tsgo`），逐步补齐命令行与语言服务 |
| 2026-03-23 | TypeScript 6.0 发布，作为迁移桥 |
| 2026-07-08 | TypeScript 7.0.2 GA，npm `typescript@latest` 指向 7.0.2 |
| 2026-09 起 | `typescript@next` nightly 进入 7.1 开发线 |

**机制**：移植保留了原有的编译管线与检查顺序（parse → bind → check → emit），只是把数据结构与调度换成 Go：AST/符号/类型用紧凑结构体 + 区域分配（arena），解析、检查、生成分片并行。**边界**：GA 时**没有 compiler API**（见 3.5），部分编辑器功能（如语义高亮、组织导入）在 beta 期缺失、GA 补齐；生态工具的适配滞后于编译器本身。**实践**：把 7.0 当成「同语义的更快 tsc + 新 LSP」，而不是「TS 7 语言」。

### 3.2 性能：官方数字与口径

**结论**：官方口径是**典型全量构建快 8~12 倍**；在 VS Code 这种超大仓库上，默认并行度（`--checkers 4`）做到 11.9x，调到 8 个 checker 可到 16.7x；峰值内存下降 6%~26%；编辑器「首个错误」从 17.5s 降到 1.3s 以内。

默认参数（`--checkers 4`，基线 TS 6.0）：

| 代码库 | TS 6.0 | TS 7.0 | 加速 |
| --- | --- | --- | --- |
| VS Code | 125.7s | 10.6s | 11.9x |
| Sentry | 139.8s | 15.7s | 8.9x |
| Bluesky | 24.3s | 2.8s | 8.7x |
| Playwright | 12.8s | 1.47s | 8.7x |
| tldraw | 11.2s | 1.46s | 7.7x |

`--checkers 8`：

| 代码库 | TS 6.0 | TS 7.0 | 加速 |
| --- | --- | --- | --- |
| VS Code | 125.7s | 7.51s | 16.7x |
| Sentry | 139.8s | 12.08s | 11.6x |
| Bluesky | 24.3s | 2.01s | 12.1x |
| Playwright | 12.8s | 1.16s | 11.0x |
| tldraw | 11.2s | 1.06s | 10.6x |

峰值内存：

| 代码库 | TS 6.0 | TS 7.0 | 变化 |
| --- | --- | --- | --- |
| VS Code | 5.2GB | 4.2GB | -18% |
| Sentry | 4.9GB | 4.6GB | -6% |
| Bluesky | 1.8GB | 1.3GB | -26% |
| Playwright | 1.0GB | 0.9GB | -11% |
| tldraw | 0.6GB | 0.5GB | -15% |

**边界（必须带口径引用）**：

- 这是「大型 TS 代码库 + 全量构建」的数字；小项目绝对值收益有限（量级示例：1.6s → 0.2s）；
- 加速比取决于仓库形状：类型极重、巨型联合多的库会明显低于 8x；I/O 受限的 CI 里 `tsc` 之外的时间不变，端到端提升会被摊薄（有团队测到约 28%）；
- 官方引用的企业案例是**端到端**口径：Slack 的 CI 类型检查从约 7.5 分钟降到 1.25 分钟、合并队列时间减少 40%；Canva 首个错误从约 58s 降到 4.8s；某微软内部团队每月省 400 小时。这些不能直接换算成你自己的项目。

### 3.3 架构对比：为什么「同样的检查」能快一个量级

```mermaid
flowchart TB
  subgraph S6["TypeScript 6.0 · JS 实现（Strada）"]
    A1["Node.js 单线程事件循环"] --> A2["Parser<br/>JS 对象 AST"]
    A2 --> A3["Binder / Checker<br/>单线程，全量常驻堆"]
    A3 --> A4["Emitter<br/>顺序输出"]
    A5["compiler API<br/>ts.createProgram 进程内对象图"] -.-> A3
    A6["watch：fs.watch + 轮询兜底"] -.-> A3
  end
  subgraph S7["TypeScript 7.0 · Go 实现（Corsa）"]
    B1["Go 运行时<br/>无 JIT 预热 / 无 JS GC 压力"] --> B2["Parser goroutines<br/>按文件并行"]
    B2 --> B3["共享只读的 AST / Symbol 表<br/>（共享内存，不做结构化克隆）"]
    B3 --> B4["Checker workers × --checkers（默认 4）"]
    B4 --> B5["Emitter（并行）"]
    B6["LSP 语言服务<br/>独立进程协议"] -.-> B4
    B7["7.0 不提供 compiler API<br/>7.1 计划新 API"] -.-> B4
    B8["--watch：Parcel watcher 的 Go 移植"] -.-> B2
  end
```

**三句话解释「为什么快」**：

1. **原生代码**：Go 编译成机器码，省掉 JS 引擎的解析/JIT 预热与对象头开销；AST/Type 用紧凑结构体，缓存局部性远好于 JS 对象图。
2. **真并行**：JS 是单线程，worker 之间只能靠消息传递 + 结构化克隆，共享 AST 的成本高到不可行；Go 的 goroutine 在**同一份共享内存**上分片检查，parse/check/emit 三段都能并行。
3. **算法没换**：官方明确「port, not rewrite」，类型推断与错误规则不变——所以快不是「少检查」，而是「同样检查跑得更快」。这条是面试里区分「背数字」和「懂原理」的关键。

### 3.4 并行模型：三个开关与一个默认值

| 开关 | 默认 | 作用 | 什么时候调 |
| --- | --- | --- | --- |
| `--checkers <n>` | **4** | 类型检查 worker 数 | 大仓库 + 多物理核 + 内存充足时调大（VS Code 上 8 个到 16.7x） |
| `--builders <n>` | 官方未单列 | `--build` 时并行构建的引用工程数 | monorepo 拓扑宽时调大；与 checkers **相乘**（4×4 = 最多 16 个 checker） |
| `--singleThreaded` | 关闭 | 把 checker 压到 1，parse/emit 也单线程 | 基准对比、定位并行差异、受限容器 |

```bash
# 全量检查，8 个 checker
tsc -p tsconfig.json --noEmit --checkers 8

# project references 并行构建
tsc -b --builders 4 --checkers 4

# 复现 6.0 式的单线程行为，用于 A/B
tsc -p tsconfig.json --noEmit --singleThreaded
```

**边界/代价**：

- `--checkers` 超过物理核数收益递减，内存**近似线性增长**——16 核 32GB 的 CI 跑 8 个 checker 很舒服，2 核 4GB 的容器跑 4 个会 swap；
- 并行分片后**诊断输出顺序不保证**与单线程一致（错误集合应一致）；`stableTypeOrdering` 恒为 true 保证的是 emit/`.d.ts` 的确定性，不是控制台顺序；
- 官方把 `--checkers`/`--builders` 定位为新选项，升级后应先 A/B（同一 commit 跑默认值与调参值，记录 `Total time` 与峰值内存）再写进 CI；
- `--watch` 换成了 `@parcel/watcher` 的 Go 移植，跨平台文件监听行为与 6.0 不完全相同，重命名/大小写敏感场景要回归。

### 3.5 没有 compiler API：7.0 最大的现实约束（H11）

**结论**：7.0 **不提供** JavaScript 侧的 compiler API（`ts.createProgram`、`TypeChecker`、transformer、`LanguageService` 那套）；官方计划在 **7.1** 提供一套**新的、与旧 API 不同**的 API。过渡期用 **`@typescript/typescript6`** 兼容包（提供 `tsc6` 二进制 + 6.0 API）。

```json
{
  "devDependencies": {
    "@typescript/native": "npm:typescript@^7.0.2",
    "typescript": "npm:@typescript/typescript6@^6.0.3"
  }
}
```

官方给出的并存布局是：`typescript` 这个**名字**别名指向 `@typescript/typescript6`（提供 6.0 API 与 `tsc6` bin），`@typescript/native` 别名指向 7.0（提供 `tsc` bin）。**bin 名由包自身的 `package.json` 决定，与安装别名无关**，所以 `node_modules/.bin/tsc` 是 7.0、`.bin/tsc6` 是 6.0；`import ts from "typescript"` 拿到的是 6.0 API。反过来把 7 装成 `typescript`、6 装成 `typescript6` 也能得到 `tsc`/`tsc6` 两个 bin，但 `import "typescript"` 会指向 7（无 API），依赖 API 的工具会挂。脚本里建议写**显式路径**（`./node_modules/.bin/tsc`）而不是依赖 `npx` 的解析顺序；caret 版本号仅作示例，实际按 lockfile 固定到 7.0.2 / 6.0.3。

> `@typescript/native` 是官方公告里的别名写法；GA 后的正式包名与安装说明以官方文档为准。

**机制**：7.0 的编译器是 Go 进程，JS 侧没有「把 AST/Type 暴露成 JS 对象」的边界；要让 typescript-eslint、vue-tsc、ts-loader 这类「进程内调用 API」的工具工作，只能要么等 7.1 的新 API（跨进程/新协议），要么在 JS 侧保留一份 6.0。

**边界/代价**：

- 「无 API」不等于「不能用 7.0」——`tsc --noEmit` 是独立进程，完全不依赖 API；
- 但**任何需要读取类型信息的工具**都会缺位：类型感知 lint、模板类型检查、自定义 transformer、API 文档生成、基于 AST 的 codemod；
- `tsc6` 是**桥不是长期方案**：它意味着两套编译器版本要同时维护、两套语义要同时验证，且 6.0 不再有新特性。

**实践**：把工具链拆成「CLI 检查」与「API 工具」两条线（第 6 节），CLI 先升 7.0 拿性能，API 工具留在 6.0 等 7.1。

---

## 4. 硬错误清单：6.0 弃用 → 7.0 移除

**结论**：下表左列在 6.0 是**弃用诊断**（可用 `ignoreDeprecations: "6.0"` 压制），在 7.0 是**硬错误或无操作**，没有兼容开关。

| 5.x 写法 | 6.0 | 7.0 | 替代 |
| --- | --- | --- | --- |
| `"target": "es5"` | 弃用 | 硬错误（最低 ES2015） | `es2015` 及以上，现代项目 `es2022`+ |
| `downlevelIteration` | 弃用（写 `false` 也报） | 硬错误 | 删除，靠 target ≥ es2015 |
| `"moduleResolution": "node"` / `"node10"` | 弃用 | 硬错误 | `bundler`（打包器）或 `nodenext`（Node） |
| `"moduleResolution": "classic"` | 弃用 | 硬错误 | `bundler` / `nodenext` |
| `"module": "amd"\|"umd"\|"systemjs"\|"none"` | 弃用 | 硬错误 | `esnext` / `preserve` / `nodenext` |
| `baseUrl` | 弃用（TS5101） | 移除（TS5102） | 删 `baseUrl`，`paths` 按 tsconfig 目录写（4.1 起支持；见 7.4） |
| `"esModuleInterop": false` | 弃用 | 硬错误（恒 true） | 删除 |
| `"allowSyntheticDefaultImports": false` | 弃用 | 硬错误 | 删除 |
| `"alwaysStrict": false` | 弃用 | 硬错误（恒 true） | 删除 |
| `module Foo {}` 命名空间写法 | 弃用 | 硬错误 | `namespace Foo {}`；`declare module "x" {}` 仍合法 |
| `import ... assert { type: "json" }` | 弃用 | 硬错误 | `with { type: "json" }` |
| `/// <reference no-default-lib="true" />` | 弃用 | 被忽略（不再支持） | `"lib": []` 或 `--noLib` |
| `outFile` | 弃用（TS5101，仍可用） | 移除（TS5102） | 交给打包器 |
| 有 tsconfig 时 `tsc src/a.ts` | TS5112 | TS5112 | `tsc --ignoreConfig src/a.ts` |

**补充**：`stableTypeOrdering` 在 7.0 **恒为 true、不可关闭**——它不是「可选项」，而是保证并行下 emit 可复现的机制；6.0 里它是开关（默认关），用来提前对比 7.0 的声明输出顺序。

**排查命令**（升级前先扫一遍配置）：

```bash
rg -n '"baseUrl"|"outFile"|"downlevelIteration"|"target"\s*:\s*"es5"|"moduleResolution"\s*:\s*"(node|node10|classic)"|"module"\s*:\s*"(amd|umd|systemjs|none)"' -g 'tsconfig*.json'
```

**代码层排查**（命名空间与 import 断言）：

```bash
rg -n '^\s*module\s+[A-Za-z_$]+\s*\{' --type ts
rg -n 'assert\s*\{\s*type\s*:' --type ts
```

**边界**：`declare module "some-lib" {}` 这种**环境模块**写法不受影响，只有「命名空间简写 `module Foo {}`」被禁；`outFile` 在 6.0 是 TS5101 弃用（还能构建），7.0 才以 TS5102 移除；`/// <reference no-default-lib />` 在 7.0 被**静默忽略**（不报错），要禁用默认库请用 `lib: []` 或 `noLib`，与 `libReplacement` 无关。

---

## 5. 7.0 的行为细节：一处承诺与三处变化

### 5.1 语义与 6.0 一致，但输出顺序固定

**结论**：7.0 官方兼容性承诺是——**在 6.0 下开启 `stableTypeOrdering`、且不依赖 `ignoreDeprecations` 的代码，在 7.0 中应编译出完全相同的结果**。类型检查语义不变，变的是「顺序确定性」与少数边缘行为。

**机制**：并行检查下，类型的创建顺序受调度影响；如果联合类型的成员顺序、`.d.ts` 的声明顺序随线程数漂移，产物就不可复现、diff 会爆炸。`stableTypeOrdering` 用稳定的排序键（类型 ID/声明位置）固定输出。**边界/代价**：稳定排序在 6.0 里可能让检查**慢最多 25%**（官方明说它是诊断工具，不是长期特性）；7.0 把它变成默认，代价被并行收益覆盖。**实践**：迁移期在 6.0 打开它，对比 `tsc --emitDeclarationOnly` 的产物与 7.0 是否逐字节一致——这是最硬的验收手段。

### 5.2 模板字面量类型改为按 Unicode 码点

**结论**：7.0 的模板字面量类型推断**以 Unicode 码点为单位**切分，而不是 UTF-16 码元。对 BMP 字符无影响，对 emoji、部分 CJK 扩展字符等**代理对**有影响。

```ts
type HeadTail<S> = S extends `${infer Head}${infer Tail}` ? [Head, Tail] : never;

type R = HeadTail<"😀abc">;
// 7.0:       ["😀", "abc"]        ← 一个码点
// 5.x/6.0:   ["\ud83d", "\ude00abc"]  ← 半个代理对
```

**机制**：JS 字符串是 UTF-16 码元序列，`"😀"` 占两个码元；旧实现按码元匹配 `infer`，于是把 emoji 劈成两半，得到只含半个代理对的字符串类型。7.0 按码点（code point）迭代，结果符合直觉。

**边界/代价**：这是**破坏性变更**——那些**故意**建模 UTF-16 码元的工具（典型是字符串长度/截断工具，如 `Length<S>`、`Slice<S, N>`）行为会变；依赖「按码元切分」做校验（如限制 140 个 UTF-16 单元的输入框）的类型级实现需要重写。**实践/追问**：受影响的是「类型级字符串处理库」与「emoji 相关的字面量类型」；普通业务代码几乎无感，但升级后要跑一遍模板字面量相关的类型测试。推断机制本身见 [条件类型、映射类型与模板字面量类型](conditional-mapped-and-template-types.md)。

### 5.3 JSDoc 类型分析收紧

**结论**：7.0 重做了对 `.js` 文件 JSDoc 的支持，**不再容忍「近似 TS 语法」的写法**；大量历史 JSDoc 习惯会在 7.0 报错。

| 旧写法 | 7.0 结果 | 改法 |
| --- | --- | --- |
| `@param {SomeValue}`（把值当类型） | 报错 | `typeof SomeValue` |
| `@enum {string}` | 不再特殊识别 | `@typedef` 到 `(typeof E)[keyof typeof E]` |
| 单独 `?` 作为类型 | 不可用 | `any`（或具体类型） |
| `@class` 让函数成为构造器 | 不再生效 | 写成 `class` 声明 |
| 后缀 `!` 非空断言 | 不支持 | 直接用 `T` |
| 类型名写在标识符旁 | 不支持 | `/** @typedef {T} Alias */` |
| Closure 风格 `function(string): void` | 不支持 | `(s: string) => void` |
| 别名 `this`、整体替换 `prototype` | 不再特殊处理 | 用 class / 显式类型 |

**机制**：JSDoc 类型解析器被重写为与 TS 语法更一致的实现，去掉了当年为兼容 Closure Compiler 留下的宽松分支。**边界**：`checkJs` 项目、用 JSDoc 给 `.js` 加类型的库（尤其老 npm 包）是重灾区；`.d.ts` 与 `.ts` 不受影响。**实践**：`allowJs + checkJs` 的项目升级前先跑 `tsc --noEmit`，把 JSDoc 报错集中修；长期看应把核心 `.js` 迁到 `.ts` 或生成 `.d.ts`。细节见 [模块、声明文件与类型发布](modules-declarations-and-publishing.md#83-ts-70-对-jsdoc-的收紧)。

### 5.4 两个「最坑默认值」：`types: []` 与 `rootDir` = tsconfig 目录

**结论**：6.0/7.0 的默认值里，**大多数升级事故来自这两个**——它们不报「配置错误」，只让代码或产物「悄悄不对」。

**(1) `types: []`**

```json
{
  "compilerOptions": {
    "types": ["node"]
  }
}
```

- 症状：`Cannot find name 'process'`、`Cannot find name 'Buffer'`、测试文件里 `describe`/`it`/`expect` 全部未定义；
- 原因：5.9 会自动把 `node_modules/@types/*` 全量塞进全局作用域；6.0 起**只加载显式列出的包**；
- 修法：主配置 `"types": ["node"]`；测试配置（`tsconfig.test.json`）追加 `"vitest/globals"` 或 `"jest"`；确实想恢复旧行为用 `"types": ["*"]`（不推荐，等于放弃这项性能收益）。
- 边界：`types` 只影响**全局声明**的自动加载，`import` 进来的类型不受影响；`typeRoots` 改变的是「去哪里找」，`types` 决定「加载哪些」。

**(2) `rootDir` = tsconfig 目录**

```json
{
  "compilerOptions": {
    "rootDir": "./src",
    "outDir": "./dist"
  }
}
```

- 症状：`outDir: "dist"` + `include: ["src"]`，产物落在 `dist/src/index.js` 而不是 `dist/index.js`；`package.json` 的 `main`/`types` 指错，发布后「找不到入口」；
- 原因：6.0 起 `rootDir` 恒为 tsconfig 所在目录（只有「命令行且无 tsconfig」时才从输入推断）；
- 修法：显式 `"rootDir": "./src"`；monorepo 每个包各自写；发库时同步核对 `exports` 里的 `types` 路径。
- 边界：`rootDir` 必须**包含所有输入文件**，否则报 TS6059；`composite`/`references` 下它对 `.d.ts` 的目录结构有强制约束。

**实践**：把这两条写进升级 PR 的检查清单第一行；用 `tsc --showConfig` 确认「最终生效值」，不要只看自己写的那份。

---

## 6. 生态影响与现实约束

### 6.1 谁被卡住：依赖 API 的工具清单

**结论**：7.0 的 CLI 可以独立使用，但**任何在进程内读取 TypeScript 类型系统的工具**在 7.0 都不可用，必须等 7.1 的新 API 或在 6.0 上运行。

| 生态 | 依赖方式 | 7.0 下状态 | 过渡方案 |
| --- | --- | --- | --- |
| **Vue / Volar（vue-tsc）** | `ts.createProgram` + LanguageService 做 SFC 模板检查 | 官方明确「暂不能利用 TS 7」 | 模板检查走 6.0（`vue-tsc` + `tsc6` 语义），CLI 检查走 7.0 |
| **Svelte（svelte-check）** | 同上，语言服务 + 虚拟文件 | 暂不可用 | 同上 |
| **Astro** | 语言工具 + 虚拟模块 | 暂不可用 | 同上 |
| **MDX** | 把 MDX 编译成 TSX 再喂给 TS | 暂不可用 | 同上 |
| **Angular** | Angular 编译器自带模板类型检查，依赖 TS API | 暂不可用 | 同上，等 Angular 适配 7.1 |
| **typescript-eslint** | 类型感知规则用 `TypeChecker` | 需版本支持 7 或用 6.0 API | npm alias 到 `@typescript/typescript6` |
| **ts-loader / fork-ts-checker**（webpack loader） | 深度依赖 compiler API 与增量信息 | 不可用 | 留在 6.0，或改用 SWC/esbuild loader |
| **ts-node / ts-jest** | 编译钩子 + 类型信息 | 部分不可用 | 改用 Node 类型剥离 / SWC 转译 |
| **ts-morph / API Extractor / 自定义 transformer** | 直接操作 AST/类型 | 不可用 | 留在 6.0，等 7.1 |

**边界**：这张表会随生态适配变化，**升级前查对应工具的最新 release notes**，不要按本文日期做长期判断；「暂时不可用」不等于「永远不可用」，官方给的时间点是 7.1 的新 API。

### 6.2 两条线：CLI 用 7，API 用 6

```mermaid
flowchart LR
  DEV["开发者保存文件"] --> ED["编辑器语言服务"]
  ED -->|"默认：TS 7 LSP<br/>首错 1.3s 内"| OK1["快速反馈"]
  ED -->|"命令：Disable TypeScript 7 Language Server"| ED6["切回 TS 6 语言服务"]
  CI["CI / pre-push"] --> CLI["tsc 7.0 --noEmit"]
  CLI --> GATE{"错误集合与 6.0 一致？"}
  GATE -->|"是"| PASS["通过"]
  GATE -->|"否"| INVEST["定位：JSDoc / 模板字面量 / 默认值"]
  TOOLS["vue-tsc / svelte-check / eslint typed / ts-loader"] --> API6["@typescript/typescript6<br/>tsc6 + 6.0 API"]
```

**结论**：现实可行的形态是**混合**——`tsc` 7.0 负责全量类型检查（CI、pre-commit）；编辑器默认用 7 的 LSP（首错最快），需要框架模板检查时切回 6 的语言服务；API 工具统一走 6.0。VS Code 提供「Disable TypeScript 7 Language Server」命令一键切回。

**机制**：CLI 与语言服务是两条独立路径；7.0 的语言服务是 LSP 实现，VS Code 通过内置扩展选择用哪个版本。API 工具读的是 `node_modules/typescript` 的 JS 入口，用 npm alias 指向 `@typescript/typescript6` 就能继续工作。

**边界/代价**：

- 两套版本意味着**两套语义边界**：JSDoc 收紧、模板字面量 Unicode 变化在 6.0 与 7.0 表现不同，可能出现「编辑器绿、CI 红」或反之；
- 编辑器用 6.0 时享受不到 7.0 的首错速度，但能保住模板检查；
- `tsc6` 是**桥**：它停留在 6.0 语义、不再有新特性，长期必须迁到 7.1 的新 API；
- 版本必须**精确锁定**（`7.0.2` / `6.0.3`），浮动版本会让「本地过、CI 挂」变成常态。

**实践**：把「CI 用 7.0 判定、编辑器用 6.0 兜底」写进团队约定，并在 CI 里额外跑一次 `tsc6 --noEmit` 作为「6.0 兼容性门禁」，直到所有 API 工具迁完。

### 6.3 `tsc6` 只是桥，不是长期方案

**结论**：`@typescript/typescript6` 的定位是**过渡包**——让生态工具有时间适配 7.1 的新 API，而不是让团队「永远双版本」。

**判断标准**：如果一年后你的 `package.json` 里还同时有 `typescript@7` 与 `@typescript/typescript6`，说明工具链没有推进；正确做法是跟踪 7.1 API 的适配进度，逐项替换。**边界**：6.0 不会再获得语言特性与性能改进；安全/正确性修复的窗口也有限。**实践**：给每个 API 工具记一条「适配 7.1 的 issue」，按季度清理。

---

## 7. 迁移路线：从 5.9 到 7.0

### 7.1 路线图

```mermaid
flowchart TD
  S["0 · 基线<br/>锁 Node/pnpm 版本<br/>记录 tsc --extendedDiagnostics 与 CI 时长"] --> A["1 · 升 6.0<br/>npm i -D typescript@6.0.3<br/>开 ignoreDeprecations: 6.0"]
  A --> B["2 · 清弃用<br/>baseUrl / outFile / target es5<br/>moduleResolution node / 命名空间简写 / import assert"]
  B --> C["3 · 对齐默认值<br/>types / rootDir / strict / module<br/>noUncheckedSideEffectImports"]
  C --> D["4 · 开 stableTypeOrdering<br/>对比 .d.ts 与诊断集合"]
  D --> E{"6.0 全绿<br/>零 error 零 deprecation？"}
  E -- 否 --> B
  E -- 是 --> F["5 · 关闭 ignoreDeprecations<br/>再跑全量检查"]
  F --> G{"仍有弃用项？"}
  G -- 是 --> B
  G -- 否 --> H["6 · 升 7.0<br/>npm i -D typescript@7.0.2<br/>tsc --version 校验"]
  H --> I["7 · CI 全量 + 计时/内存对比<br/>错误集合与 6.0 diff"]
  I --> J{"需要 API 的工具？"}
  J -- 是 --> K["8a · 并存<br/>typescript → @typescript/typescript6<br/>CLI 7 / 编辑器与工具 6"]
  J -- 否 --> L["8b · 全量切 7.0"]
  K --> M["9 · 观察一个迭代<br/>d.ts 逐字节一致 / 首错时间 / 内存"]
  L --> M
  M --> N{"触发回滚条件？<br/>错误集合不一致 / 产物不可复现 / 工具链阻塞"}
  N -- 是 --> R["回滚：按阶段逆序 revert + 锁 6.0.3"]
  N -- 否 --> O["10 · 固化 --checkers 数值<br/>写入 CI，更新团队文档"]
```

### 7.2 分阶段执行与通过标准

| 阶段 | 命令/动作 | 通过标准 |
| --- | --- | --- |
| 0 基线 | `npx tsc -p . --extendedDiagnostics > baseline.txt`；记录 CI 端到端耗时 | 有可对比的数字与 commit |
| 1 升 6.0 | `npm i -D typescript@6.0.3`；tsconfig 加 `"ignoreDeprecations": "6.0"` | `tsc --version` 为 6.0.x，构建能跑完 |
| 2 清弃用 | 按第 4 节表格逐项替换；`rg` 扫 tsconfig 与源码 | 删除 `ignoreDeprecations` 后零弃用 |
| 3 默认值 | `types`、`rootDir`、`module`、`moduleResolution`、`strict` 逐项显式声明 | 产物目录与发布入口不变 |
| 4 顺序对齐 | `"stableTypeOrdering": true`；`tsc --emitDeclarationOnly` 存档 | `.d.ts` 与 5.9 的差异可解释（仅顺序） |
| 5 升 7.0 | `npm i -D typescript@7.0.2`；`npx tsc --version` 确认 7.0.2 | 全量检查通过，错误集合与 6.0 相同 |
| 6 计时 | `time npx tsc -p . --noEmit --checkers 4` | 与 baseline 对比，记录加速比与峰值内存 |
| 7 生态 | 需要 API 的工具走 `@typescript/typescript6`；VS Code 决定语言服务版本 | 模板检查、lint、构建都不退化 |

**注意**：阶段 2 与阶段 3 会**互相掩盖**——默认值引发的报错（如 `types: []` 导致的 `process` 未定义）看起来像弃用问题。每个阶段单独一个 commit，不要把阶段 2、3 混在同一次提交里，否则回滚粒度太粗。

### 7.3 可执行检查清单

```bash
# 1) 版本与最终配置
npx tsc --version
npx tsc -p tsconfig.json --showConfig | head -40

# 2) 弃用项是否清干净（应无输出）
npx tsc -p tsconfig.json --noEmit 2>&1 | rg -i 'deprecat|TS51|TS60'

# 3) 单文件调试入口是否还在用旧写法
rg -n 'tsc\s+[^-].*\.ts' package.json .github scripts 2>/dev/null

# 4) 声明产物是否可复现（连续两次 emit 应完全一致）
npx tsc -p tsconfig.build.json --emitDeclarationOnly
find dist -name '*.d.ts' -print0 | sort -z | xargs -0 shasum -a 256 | shasum -a 256
```

**tsconfig 逐项自查表**（只列迁移必须确认的项；每项的完整语义见 [tsconfig、构建管线与类型性能](tsconfig-build-and-type-performance.md)）：

| 项 | 应该长这样 | 常见错法 |
| --- | --- | --- |
| `strict` | 显式 `true` | 依赖默认值，编辑器/CI 版本不一致时行为漂移 |
| `module` / `moduleResolution` | `esnext` + `bundler`，或 `nodenext` + `nodenext` | 只写 `module`，让 `moduleResolution` 隐式推导 |
| `types` | `["node"]` 或按需列举 | 直接删掉，以为「不写就不加载」 |
| `rootDir` | `"./src"` | 依赖自动推断 |
| `paths` | `{"@/*": ["./src/*"]}` | 仍配 `baseUrl` |
| `target` | `es2022` 及以上 | 留在 `es5` |
| 副作用导入 | 有 `*.css` 等模块声明 | 靠 `noUncheckedSideEffectImports: false` 掩盖 |

### 7.4 `baseUrl` 移除后 `paths` 怎么写

**结论**：`paths` 的每一项按 **tsconfig 所在目录**解析——**4.1 起 `paths` 就不再要求 `baseUrl`**；7.0 删掉 `baseUrl` 时，`paths` 一般原样保留，只需补上原来靠 `baseUrl` 解析裸名的映射。`baseUrl` 本身在 6.0 弃用（TS5101）、7.0 移除（TS5102）。

**改法对照**：

```json
{
  "compilerOptions": {
    "baseUrl": ".",
    "paths": {
      "@/*": ["src/*"],
      "utils/*": ["src/utils/*"]
    }
  }
}
```

```json
{
  "compilerOptions": {
    "paths": {
      "@/*": ["./src/*"],
      "utils/*": ["./src/utils/*"],
      "*": ["./src/*"]
    }
  }
}
```

**机制**：带 `paths` 的解析在 `baseUrl` 存在时以 `baseUrl` 为基准，否则以 tsconfig 文件所在目录为基准——后者从 4.1 起就是合法配置，与 5.7 无关。删掉 `baseUrl` 后，原来 `baseUrl: "."` + `import "utils/x"` 能解析到 `./utils/x` 的写法，需要 `"*": ["./src/*"]` 这类显式兜底（注意：`"*"` 会接管所有裸模块名，可能干扰 `node_modules` 解析，只在确有需要时加）。

**边界**：`paths` 只影响**类型解析**，运行时仍要打包器/`node --import` 的 alias 配合；tsconfig 在子目录（如 `configs/tsconfig.json`）时，路径基准是**该文件所在目录**，不是仓库根；若原 `baseUrl` 不是 tsconfig 目录（如 `"baseUrl": "./src"`），删掉后基准变了，`paths` 必须按新基准重写（`ts5to6` 可辅助）。**实践**：先跑 `tsc --traceResolution | rg '@/'` 确认解析路径，再改配置。

### 7.5 回滚策略

**结论**：回滚按**迁移阶段**组织——每个阶段一个独立 commit，出问题时**按阶段逆序** `git revert`；**版本回滚**（`npm i typescript@6.0.3`）与**配置回滚**（revert tsconfig）分开执行，不要合成一步。

| 层面 | 做法 |
| --- | --- |
| 版本 | 精确锁 `typescript@6.0.3`；保留 `@typescript/typescript6` 作为 API 兜底 |
| 配置 | 清弃用 / 对齐默认值 / `stableTypeOrdering` 各自一个 commit；回滚按阶段逆序 revert |
| CI | 升级期跑双版本矩阵（6.0 与 7.0 各一次），任一失败不阻塞主干但记录 |
| 产物 | 升级前存档一份 `dist/**/*.d.ts` 与 `--extendedDiagnostics` 输出，用于对比 |
| 触发条件 | 错误集合不一致、`.d.ts` 不可复现、模板检查失效且无替代、CI 超时 |

```bash
# 1) 先回退配置：按阶段逆序 revert（stableTypeOrdering → 默认值 → 弃用清理）
git revert <stage-commit-3> <stage-commit-2> <stage-commit-1>

# 2) 再回退版本
npm i -D typescript@6.0.3

npx tsc -p . --noEmit
```

**边界**：回滚**不能**解决「已经用 7.0 生成的 `.d.ts` 被发布出去」的问题——所以发布前必须在 6.0 下再验一次声明产物；也不能回滚「生态工具已经按 7.1 API 改写」的代码。

### 7.6 monorepo 与库发布者的额外注意事项

**monorepo**：

- **`types` 按包声明**：`extends` 会继承 `types`，但根配置写的 `["node"]` 未必适合每个包（纯浏览器包不需要 Node 全局）；更常见的坑是子包自有 tsconfig 却没 `extends`，默认 `[]` 下测试全局直接消失；
- **`rootDir` 逐包设置**：`composite` + `references` 要求每个包的 `rootDir` 覆盖其输入，否则 `.d.ts` 目录错位；
- **`--builders` 与 `--checkers` 相乘**：20 个包的图在 16 核机器上 `--builders 4 --checkers 4` 可能打满内存，先在 CI 上调小验证；
- **`--build` 的增量缓存**：`.tsbuildinfo` 在 6.0/7.0 之间**不保证兼容**，升级后首次构建应删缓存全量跑一次；
- **拓扑顺序**：并行构建不改变依赖顺序（仍按 references 图），但诊断输出顺序会变，脚本不要按行号断言错误。

**库发布者**：

| 事项 | 做法 |
| --- | --- |
| `.d.ts` 产物 | 用 7.0 生成，但**在 6.0 下再验一次可消费性**（消费者可能还在 6.0） |
| 确定性 | `stableTypeOrdering` 恒 true，联合成员顺序稳定，diff 更小；CI 里比对两次 emit 的哈希 |
| `exports` 的 `types` 条件 | 必须放在 `import`/`require` 之前；7.0 不改解析规则，但默认值变化会让错位的配置暴露 |
| `isolatedDeclarations` | 想用「并行生成 d.ts / 第三方工具生成声明」就开；否则不必 |
| 双格式 | `.d.mts`/`.d.cts` 与 `node16`/`nodenext` 的解析规则不变，见 [模块、声明文件与类型发布](modules-declarations-and-publishing.md#10-双格式发布的类型陷阱) |
| 校验工具 | 发布前跑 `arethetypeswrong` / `publint`；7.0 的默认值变化最容易让「入口路径」错一层 |

**边界**：库发布者比应用开发者多一层风险——**你的 `.d.ts` 会被别人的 6.0 或 7.0 消费**，所以「本仓库能编译」不等于「发布正确」；用 `tsc6` 与 `tsc` 各跑一次 `--noEmit` 消费测试是成本最低的保险。

---

## 8. 性能与收益评估

### 8.1 三个指标，别只看构建时间

| 指标 | 怎么量 | 7.0 的典型变化 | 谁在意 |
| --- | --- | --- | --- |
| CI 端到端时长 | CI 记录 step 耗时，含安装/缓存 | tsc 段 8~12x，端到端看占比 | 平台/效率团队 |
| 编辑器首错 | 打开大仓库到第一个红波浪线 | 17.5s → <1.3s（VS Code 口径） | 每个开发者 |
| 峰值内存 | `/usr/bin/time -v`（Linux）或 `-l`（macOS） | 下降 6%~26% | 容器规格与成本 |

```bash
# 量 tsc 自身
/usr/bin/time -l npx tsc -p . --noEmit --checkers 4

# 量诊断分布（6.0 与 7.0 都支持）
npx tsc -p . --noEmit --extendedDiagnostics | rg 'Check time|Total time|Memory used'
```

### 8.2 `--checkers` / `--builders` 调参摘要

**结论**：默认 `--checkers 4` 覆盖 4~8 核；调大只在「大工程 + 物理核足够 + 内存足够」时有收益，内存近似随 worker 线性增长；`--builders` 只在 `--build` + references 时有意义，且与 `--checkers` **相乘**（并发上限 = builders × checkers）。**边界**：CI 必须**固定数值**，否则基线与缓存不可比；`--singleThreaded` 只用于对照，不要用于生产。**实践**：从默认 4 起，按「+2 个 checker 的耗时/峰值内存」逐档 A/B，找到拐点就停。

完整的机器规格矩阵、容器内存上限与调参步骤见 [tsconfig、构建管线与类型性能](tsconfig-build-and-type-performance.md) 的「并行相关的三个开关」一节。

### 8.3 判断框架：升级收益 = 类型检查时间占比 × 提速倍数

**结论**：不要用「8x」直接乘总时长。正确的估算式是：

```text
收益 ≈ (T_typecheck / T_total) × (1 − 1 / S)
```

其中 `T_typecheck` 是端到端流程里**纯类型检查**的时间，`S` 是 7.0 的加速倍数。

| 场景 | T_total | T_typecheck | S | 端到端节省 |
| --- | --- | --- | --- | --- |
| 大型前端 CI | 10 min | 2 min | 10x | 108s，约 18% |
| 类型重、测试轻 | 6 min | 4 min | 8x | 3.5 min，约 58% |
| 小项目本地 | 20s | 1.5s | 8x | 1.3s，约 6.5% |
| I/O 受限 CI | 15 min | 1 min | 10x | 54s，约 6% |

**边界/代价**：

- 小项目（几十个文件）里启动与 I/O 占大头，8x 在绝对值上也只是「1.6s → 0.2s」，体感有限；
- 如果 CI 瓶颈在安装依赖、跑测试、打包，先优化那些，再考虑 7.0；
- 编辑器体验是**非线性收益**：首错 < 1.3s 意味着「边写边有反馈」，这部分价值无法用 CI 分钟数衡量。

**实践**：升级前先回答三个问题——① `tsc` 占端到端多少？② 团队是否被「打开项目等十几秒」困扰？③ 工具链是否被 API 卡住？前两个「是」且第三个「否」，就值得升。

---

## 9. 面试表达：四个必答问题

### 9.1 「TS 7 为什么快？」

**期望答案（三层，按重要性降序）**：

1. **原生实现**：Go 编译成机器码，没有 JS 引擎的解析/JIT 预热、没有 JS 对象头与 GC 压力；AST/Symbol/Type 用紧凑结构体与区域分配，缓存局部性好。这部分按**量级归因**大约 3~4x（非官方拆分）。
2. **共享内存的真并行**：JS 是单线程，Worker 之间只能靠消息传递 + 结构化克隆，共享 AST 的成本不可接受；Go 的 goroutine 在同一份只读数据上分片检查，parse/check/emit 都能并行。这部分再乘 2~3x。
3. **算法没变**：官方定位是 port 不是 rewrite，类型规则、错误信息、emit 结果与 6.0 一致——**快不是「少检查」**。

> 上面的 3~4x / 2~3x 是对总加速的**量级拆分**，官方只公布端到端倍数，没有给这个分解；面试时说清「两部分来源」即可，不要把它当成官方数字。

**加分点**：`--checkers` 默认 4、`--builders` 与 checkers 相乘、`--singleThreaded` 用于对照；并行带来的诊断顺序变化靠 `stableTypeOrdering` 固定 emit。

**扣分点**：说「换了个更快的类型算法」「7.0 类型检查更宽松所以快」——都不对。

### 9.2 「没有 compiler API 影响什么？」

**期望答案**：影响**所有在进程内读取类型系统的工具**，分三类——① 类型感知 lint（typescript-eslint typed rules）；② 模板/框架检查（vue-tsc/Volar、svelte-check、Angular、Astro、MDX）；③ AST/emit 钩子（ts-loader、ts-jest、ts-morph、自定义 transformer、API Extractor）。`tsc --noEmit` 是独立进程，不受影响。过渡方案是 `@typescript/typescript6`（`tsc6` + 6.0 API）双版本并存，7.1 提供新 API。

**加分点**：指出「无 API」是**架构必然**（Go 进程与 JS 对象图没有零成本边界），不是遗漏；并说明混合方案的风险是两套语义边界（JSDoc、模板字面量 Unicode）。

### 9.3 「6.0 默认值为什么改？」

**期望答案**：三条主线——① **安全**：`strict: true`、`noUncheckedSideEffectImports: true` 让新项目开箱安全；② **性能**：`types: []` 不再全量扫描 `@types`（很多项目 build 时间降 20%~50%），`libReplacement: false` 去掉大量失败解析；③ **可预测**：`rootDir` 固定为配置目录、`target` 浮动到最新稳定 ES、`module` 默认 `esnext`。本质是「把 7.0 的硬错误提前到 6.0 的警告」，所以 6.0 是**有意破坏**的迁移桥。

**加分点**：能说出两个最坑默认值的症状与修法（`types: ["node"]`、`rootDir: "./src"`）；指出 `module: esnext` 下 `moduleResolution` 实际默认 `bundler`（`--traceResolution` 可验证），但仍应显式声明。

### 9.4 「`satisfies` / `const` 类型参数 / `using` 各解决什么问题？」

**期望答案（一句话一个）**：

- **`satisfies`**：校验表达式符合某类型，但**保留窄推断**——补上「标注会拓宽、`as` 会绕过检查」的空档，典型是配置表/路由表。
- **`const` 类型参数**：让泛型**按字面量推断**（并加 `readonly`），等价于「调用方写 `as const`」但由 API 作者控制，典型是 `defineConfig`/`tuple`。
- **`using`**：**确定性资源释放**，离开作用域自动 `Symbol.dispose`，异常路径也不漏；解决的是「try/finally 忘写/写错」，不是内存泄漏。

**加分点**：各自说一条边界——`satisfies` 不做运行时校验、也不改变值本身的类型（`any` 拦不住）；`const` 只影响推断不冻结；`using` 需要 lib/运行时支持，顶层 `using` 的释放时机是模块求值结束。

---

## 10. 未来：7.1 与之后的节奏

**结论**：官方已表态的下一步只有两件——**7.1 提供新的 compiler API**，以及**继续补齐 7.0 的对等性缺口**（语言服务、watch、构建模式）。其余特性官方尚未公布，本文不预测。

| 时间 | 已公布内容 | 对团队的影响 |
| --- | --- | --- |
| 2026-07 | 7.0 GA：Go 编译器、LSP、无 API | CLI 可升，API 工具留 6.0 |
| 2026 下半年 | 7.1：新 API（与旧 API **不同**，不是 drop-in） | typescript-eslint/vue-tsc 等开始适配 |
| 之后 | 7.0 公告：后续功能版本约 **3~4 个月**一个（原文口径） | 按季度评估工具链适配 |

**机制**：7.0 把编译器与语言服务拆成独立进程，JS 侧没有「同一进程内共享 AST/Type」的通道；官方只说 7.1 会是一套「新的、与旧不同的 API」，**没有公布形态**。这意味着迁移成本目前无法估算，工具作者应按「重写适配」而不是「改个 import」预留预算。

**边界**：`typescript@next` 已是 7.1 开发线；nightly 行为不代表最终 API；不要把「7.1 会解决一切」当作不迁移的理由——6.0 的支持窗口有限。**实践**：给每个依赖 API 的工具建适配 issue，按 7.1 的发布节奏排期；CLI 侧可以先享受 7.0 的收益，不必等 API。

**官方已表态、可以引用的方向**（不展开预测）：

- 继续把 6.0 的语义对等性作为 7.x 的验收标准；
- 语言服务走 LSP，编辑器插件按 LSP 能力演进；
- 7.0 的 nightly 从 `@typescript/native-preview` 迁到 `typescript@next`；
- 旧 JS 代码库（6.x）在 7.x 成熟前继续维护，但不再加新特性。

---

## 11. 高频追问集

**Q1：TypeScript 7 为什么能快 8~12 倍？**
期望答案：两个独立来源——① Go 原生实现，省掉 JS 引擎的解析/JIT 预热与 JS 对象/GC 开销，数据结构更紧凑；② 共享内存的真并行，parse/check/emit 分片到多核，而 JS 单线程只能靠消息传递。官方只公布端到端 **8~12x**，**没有给这两部分的官方拆分**（3~4x / 2~3x 只是量级归因）。关键是**算法没换**：官方定位是 port，类型规则与错误信息与 6.0 一致，所以不是「少检查」。加分：`--checkers` 默认 4，VS Code 上 8 个到 16.7x。

**Q2：7.0 没有 compiler API，我们的工具怎么办？**
期望答案：`tsc` 是独立进程，不受影响；受影响的是进程内读类型系统的工具（typescript-eslint typed、vue-tsc/svelte-check/Angular 模板检查、ts-loader、ts-morph）。过渡用 `@typescript/typescript6`（`tsc6` + 6.0 API）双版本并存：CLI 用 7.0 拿性能，API 工具留 6.0，等 7.1 新 API。风险是两套语义边界与长期维护成本。

**Q3：6.0 改了哪些默认值？**
期望答案：`strict: true`、`module: esnext`、`target` 浮动到最新稳定 ES（6.0 为 `es2025`）、`types: []`、`rootDir` 为 tsconfig 所在目录、`noUncheckedSideEffectImports: true`、`libReplacement: false`。最坑的是 `types: []`（`process`/`Buffer`/测试全局消失，加 `"types": ["node"]`）和 `rootDir` 默认取 tsconfig 目录（产物多一层 `dist/src`，加 `"rootDir": "./src"`）。

**Q4：`baseUrl` 移除后 `paths` 怎么写？**
期望答案：`paths` 按 **tsconfig 所在目录**解析，**4.1 起**就不需要 `baseUrl`；7.0 删 `baseUrl` 时 `paths` 一般原样保留，原来靠 `baseUrl` 解析裸名的加显式映射或 `"*": ["./src/*"]` 兜底。注意 tsconfig 在子目录时基准是该目录；`paths` 只影响类型解析，运行时还要打包器 alias 配合。

**Q5：`types` 为什么默认变成空数组？**
期望答案：5.9 会自动加载 `node_modules/@types/*` 全部包，带来两个问题——构建慢（每次扫描、加载大量声明）与全局污染（隐式引入不需要的全局类型）；6.0 改为显式列举，官方称很多项目构建时间降 20%~50%。`"types": ["*"]` 可恢复旧行为，但不推荐。注意它只管全局声明的自动加载，`import` 不影响。

**Q6：`stableTypeOrdering` 是干什么的？**
期望答案：固定类型/声明的输出顺序，让联合成员顺序与 `.d.ts` 在并行检查下仍可复现。6.0 是开关（默认关，可能慢 25%，用于迁移期对比），7.0 恒为 true、不可关。它保证的是 **emit 确定性**，不是控制台诊断顺序。

**Q7：模板字面量按 Unicode 码点改了什么？影响谁？**
期望答案：`HeadTail<"😀abc">` 从 `["\ud83d","\ude00abc"]`（半个代理对）变成 `["😀","abc"]`。影响**故意**按 UTF-16 码元建模的工具（字符串长度/截断类型，如 `Length<S>`），以及 emoji 字面量类型；普通业务代码基本无感，升级后跑模板字面量类型测试即可。

**Q8：现在该不该升 7.0？**
期望答案：分两条线。CLI（`tsc --noEmit`）只要 6.0 迁移干净就可以升，收益看 `类型检查时间占比 × 提速倍数`；但如果工具链依赖 API（Vue/Svelte/Angular 模板检查、typescript-eslint typed、ts-loader），就必须走 6.0/7.0 混合，且接受两套语义边界。小项目、CI 瓶颈不在 tsc 的，收益有限，可以等 7.1 API 成熟再动。

**Q9：`tsc6` 能长期用吗？**
期望答案：不能。它是过渡包：6.0 语义、不再有新特性与性能改进，只为了让 API 工具在 7.1 之前继续工作。判断标准是「一年后是否还双版本」；正确做法是给每个 API 工具建 7.1 适配 issue，按季度清理。

**Q10：7.0 的类型检查会不会更严格或更宽松？**
期望答案：都不会。官方兼容性承诺是「6.0 下开 `stableTypeOrdering`、不依赖 `ignoreDeprecations` 的代码，7.0 编译结果一致」。变化集中在**边缘语义**（模板字面量 Unicode、JSDoc 收紧）与**配置硬错误**（第 4 节），不是类型规则本身。

**Q11：`--checkers` 是不是越大越好？**
期望答案：不是。收益在物理核数处拐弯，内存近似线性增长；2 核容器开 4 个反而更慢。默认 4 适合 4~8 核；16 核 32GB 可到 8；CI 必须固定数值保证基线可比。

**Q12：6.0 的 `strict: true` 默认会不会让老项目直接崩？**
期望答案：会——这正是 6.0 是「迁移桥」而非普通 minor 的原因。老项目要么显式 `"strict": false` 争取时间（不推荐长期），要么按目录渐进修；`strict` 的 9 项（8 个经典子开关 + 5.6 起的 `strictBuiltinIteratorReturn`）可以逐项开。升级前先用 `tsc --showConfig` 确认最终生效值，避免「以为没开/以为开了」。

---

## 12. 参考资料

**官方发布说明（版本口径的主要来源）**

- Announcing TypeScript 7.0：<https://devblogs.microsoft.com/typescript/announcing-typescript-7-0/>（基准、并行开关、无 API、`tsc6`、模板字面量/JSDoc 变更）
- Announcing TypeScript 6.0：<https://devblogs.microsoft.com/typescript/announcing-typescript-6-0/>（默认值、弃用清单、`ignoreDeprecations`、TS5112）
- A 10x Faster TypeScript（2025-03-11）：<https://devblogs.microsoft.com/typescript/typescript-native-port/>（Corsa/Strada、首批基准、LSP 计划）
- TypeScript 5.x 各版本：`https://www.typescriptlang.org/docs/handbook/release-notes/typescript-5-0.html` ~ `typescript-5-9.html`（把 `5-0` 换成对应版本号）
- TypeScript 4.9（`satisfies`）：<https://www.typescriptlang.org/docs/handbook/release-notes/typescript-4-9.html>

**仓库与变更清单**

- `typescript-go`：<https://github.com/microsoft/typescript-go>
- 7.0 行为变更清单 `CHANGES.md`：<https://github.com/microsoft/typescript-go/blob/main/CHANGES.md>
- 迁移辅助工具 `ts5to6`（`baseUrl`/`rootDir` 自动调整）：<https://github.com/andrewbranch/ts5to6>

**配置与类型锚点**

- tsconfig 参考：<https://www.typescriptlang.org/tsconfig>
- `lib.*.d.ts` 位置：`node_modules/typescript/lib/lib.es2025.d.ts`、`lib.esnext.disposable.d.ts`、`lib.esnext.temporal.d.ts`、`lib.dom.d.ts`
- 6.0 编译器源码锚点：`src/compiler/commandLineParser.ts`（选项与弃用诊断）、`src/compiler/program.ts`（Program 构建）、`src/compiler/checker.ts`（`checkSatisfiesExpression`、`using` 声明检查）、`src/compiler/emitter.ts`、`src/compiler/watch.ts`；7.0 为 Go 实现，对应模块**未逐行核实**，以 `CHANGES.md` 与发布说明为准

**相关提案与生态**

- Explicit Resource Management（`using`）：<https://github.com/tc39/proposal-explicit-resource-management>
- Decorators（stage 3）：<https://github.com/tc39/proposal-decorators>
- Node.js 类型剥离：<https://nodejs.org/api/typescript.html>
- `arethetypeswrong`：<https://arethetypeswrong.github.io/>

**兄弟专题**

- [类型系统基础](type-system-foundations.md)（`satisfies` 的推导细节）
- [泛型与推断](generics-and-inference.md)（`const` 类型参数、`NoInfer`）
- [条件类型、映射类型与模板字面量类型](conditional-mapped-and-template-types.md)（Unicode 码点变更的类型层影响）
- [模块、声明文件与类型发布](modules-declarations-and-publishing.md)（`verbatimModuleSyntax`、import attributes、`exports` 的 `types` 条件）
- [tsconfig、构建管线与类型性能](tsconfig-build-and-type-performance.md)（选项含义、`--generateTrace`、类型性能排查）
- [类、装饰器与运行时](classes-decorators-and-runtime.md)（标准装饰器与 enum 运行时）
- [运行时边界与校验](runtime-boundary-and-validation.md)（`satisfies` 不能替代运行时校验）
- [ES6+ 与现代 JavaScript](../javascript/es6-plus-and-modern-js.md#83-explicit-resource-managementusing--await-using)（`using` 的语言层语义）

---

## 附：一页速记

**版本主线**
1. 4.9 `satisfies`（校验不拓宽）；5.0 标准装饰器 + `const` 类型参数 + `verbatimModuleSyntax` + `bundler` 解析；5.2 `using`；5.3 import attributes；5.5 推断类型谓词 + `isolatedDeclarations`；5.7 `rewriteRelativeImportExtensions`；5.8 `erasableSyntaxOnly`；5.9 `import defer`。
2. **6.0（2026-03-23）= 最后一个 JS 版本 + 迁移桥**；**7.0（2026-07-08）= Go 原生移植**，语义一致、快 8~12x、**无 compiler API**。

**6.0 默认值（7.0 延续）**
3. `strict: true`、`module: esnext`、`target` 浮动（6.0 为 `es2025`）、`types: []`、`rootDir` = tsconfig 目录、`noUncheckedSideEffectImports: true`、`libReplacement: false`。
4. 最坑两个：`types: []` → 加 `"types": ["node"]`；`rootDir` 默认 tsconfig 目录 → 加 `"rootDir": "./src"`。
5. 弃用期用 `"ignoreDeprecations": "6.0"` 顶住，7.0 前必须清零。

**7.0 硬错误**
6. `target: es5`、`downlevelIteration`、`moduleResolution: node/node10/classic`、`module: amd/umd/systemjs/none`、`baseUrl`、`esModuleInterop: false`、`allowSyntheticDefaultImports: false`、`alwaysStrict: false`、`module Foo {}`、`import ... assert` 全部不可用；`no-default-lib` 被忽略、`outFile` 6.0 弃用（TS5101）、7.0 移除（TS5102）；有 tsconfig 时命令行传文件报 TS5112，需 `--ignoreConfig`。
7. `stableTypeOrdering` 在 7.0 恒 true、不可关；模板字面量按 **Unicode 码点**切分；JSDoc 收紧（值不能当类型、`@enum`、`?`、后缀 `!`、Closure 语法）。

**性能与迁移**
8. 快的原因：**原生代码 + 共享内存并行 + 算法没换**；`--checkers` 默认 4、`--builders` 与 checkers 相乘、`--singleThreaded` 用于对照；内存降 6%~26%，编辑器首错 < 1.3s。
9. 迁移：5.9 → 6.0（清弃用、对齐默认值）→ 7.0（删 `ignoreDeprecations`、验 CI 与编辑器）；`tsc6` 并存只到 7.1 新 API。
10. 收益 = `(类型检查时间 / 总时长) × (1 − 1/加速比)`；小项目与 I/O 受限 CI 收益有限，编辑器体验是另一笔账。

**一句话**
> 6.0 把「7.0 会拒绝的写法」提前变成警告，7.0 把「同一套检查」换成原生实现跑快一个量级——**升级的难点从来不是编译器，而是默认值与生态 API**。

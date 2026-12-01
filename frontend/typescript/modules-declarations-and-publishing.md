# 模块、声明文件与类型发布

> 一句话概括：TypeScript 的模块问题有两套并行的规则——**编译期怎么解析类型**与**运行期怎么加载模块**；声明文件是把类型世界接到 JS 世界的桥，而「发布类型」就是保证下游在两种模块格式、三种解析模式下都能找到这座桥。

预计阅读时间：大约 100 分钟

所属主题：[TypeScript 常见面试题总结](summary.md)

本文以 **TypeScript 7.0.2** 为基线（2026-07-08 GA 的 Go 原生编译器，npm `typescript@latest` 实测即 7.0.2），**TypeScript 6.0**（2026-03-23，最后一个 JS 代码库版本）作迁移对照，5.x 行为只在说明历史来源时出现并单独标注。类型行为与选项默认值优先对照官方 Handbook、`tsconfig` 参考与 Release Notes；编译器源码锚点使用 5.x/6.0 的 `src/compiler/*.ts` 路径（如 `program.ts`、`moduleNameResolver.ts`、`declarationEmitter.ts`），涉及 7.0 Go 实现时只做语义描述、不编造 Go 文件路径。文中标注「实测」的编译器行为，均在 **TypeScript 7.0.2** 下用 `tsc` 实际运行验证；未标注的声明增强、发布配置与工具命令示例按官方语义编写，未逐一编译或执行。

---

## 0. 阅读路线

| 读者 | 建议阅读 | 关注点 |
| --- | --- | --- |
| 初级（1 年内） | 1.1~1.2、2.1、3.1、4.1~4.2、6.1~6.2、7.1 | `import type` 怎么写、`.d.ts` 长什么样、`@types` 从哪来 |
| 中级（1~3 年） | 1~5、6、9、10 | 类型擦除与单文件转译、`nodenext` vs `bundler`、库的 `exports` 配置 |
| 高级（3 年+） | 2.2~2.4、3.1~3.2、4.3~4.5、5.3~5.4、10.2~10.3、11 | 条件解析顺序、双包类型不兼容、声明合并与全局污染 |
| 选型/架构 | 4.2、4.4、7.2、9、10、11 | 解析模式怎么选、`skipLibCheck` 的取舍、单格式还是双格式发布 |

本篇承载的清单项与章节对应：

| 清单项 | 含义 | 主要章节 |
| --- | --- | --- |
| M10（部分） | 模块 / tsconfig / 构建 | 2、3、4、9 |
| M11 | 声明文件 / `@types` | 6、7 |
| E9 | `isolatedModules` / `verbatimModuleSyntax` | 2、3 |
| E10 | 模块解析 `nodenext` / `bundler` | 4、5 |
| E11 | `.d.ts` 发布 | 9、10 |
| H7 | import attributes | 4.6 |

目录：

1. TS 模块语法与类型导入
2. `verbatimModuleSyntax`：让类型擦除变得可预测
3. `isolatedModules`：单文件转译的契约
4. `module` 与 `moduleResolution`：两套解析规则
5. CJS / ESM 的类型互操作
6. 声明文件编写
7. 类型来源：`@types`、`typeRoots`、`types`
8. JSDoc 类型标注
9. 库发布：声明产物与 `exports`
10. 双格式发布的类型陷阱
11. 边界与代价
12. 高频追问集
13. 参考资料
14. 附：一页速记

---

## 1. TS 模块语法与类型导入

### 1.1 为什么类型导入要单独存在

**结论**：TypeScript 的类型只存在于编译期，运行时被完全擦除。为了让「擦除」可预测——尤其是在 Babel、SWC、esbuild 这类**逐文件转译、不做类型检查**的工具链里——必须有一种语法明确告诉工具「这个绑定只用于类型，可以整条删掉」。`import type` / `export type` 就是这条边界。

**机制**：一个 `import` 语句可能同时引入值和类型：

```ts
// types.ts
export interface User {
  id: string;
  name: string;
}
export const defaults = { role: "user" } as const;
```

```ts
// ok.ts
import { defaults, type User } from "./types.js"; // 值与类型混在一个语句里

const u: User = { id: "1", name: defaults.role };
console.log(u);
```

编译后 `User` 相关的导入说明符被删掉，只剩 `defaults`：

```js
// ok.js（TS 7.0.2 实测输出，module: esnext）
import { defaults } from "./types.js";
const u = { id: "1", name: defaults.role };
console.log(u);
```

但如果一个文件只导入类型：

```ts
import { User } from "./types.js"; // 没有 type 修饰
const u: User = { id: "1", name: "a" };
console.log(u);
```

`tsc` 能基于整个程序判断 `User` 只是类型并擦除整条 import；**单文件转译器不能**——它看不到 `types.ts`，只能看到当前位置的 `User` 出现在类型标注里。不同工具对此的默认策略不同：esbuild/SWC 在 TS 模式下通常会删除「未作为值使用」的导入，而 Babel 的 `onlyRemoveTypeImports` 选项、`verbatimModuleSyntax` 则要求源码自己说清楚。**类型导入语法的作用，是把「这个绑定是类型」从工具推断变成源码事实。**

三种写法与版本：

| 写法 | 引入版本 | 语义 | 典型用途 |
| --- | --- | --- | --- |
| `import type { User } from "./types.js"` | TS 3.8 | 整条语句只导入类型，不能当值用 | 只引类型 |
| `import { type User, defaults } from "./types.js"` | TS 4.5 | 逐说明符标记，值与类型可同句 | 混用场景，避免拆成两条 import |
| `export type { User } from "./types.js"` | TS 3.8 | 只再导出类型 | barrel 文件 |
| `export type * from "./types.js"` | TS 5.0 | 再导出全部**命名**类型导出（不含 `default`） | 类型 barrel |
| `export type * as ns from "./types.js"` | TS 5.0 | 以 `ns` 命名空间再导出类型 | 需要命名空间形状时 |

**边界与代价**：

- `import type` 引入的绑定**不能出现在值位置**，包括 `typeof User`——`typeof` 需要值，而类型导入不产生值。要拿类的构造器类型，必须用普通导入。
- `export type *` 不会转发 `default`，和 `export *` 的规则一致。
- `import type` 不能与 `import x = require()` 组合；`import type` 也只能在模块顶层。
- 类型导入不是「更安全」的同义词：它只是让擦除边界显式化。是否必须写，取决于 `verbatimModuleSyntax` 与所用转译器（见第 2 节）。

**实践/追问**：团队里统一「只引类型就用 `import type`；同句混用就用 inline `type`」能显著减少 Babel/esbuild 产物里的悬空导入。追问「`import type` 和 `import { type }` 有什么区别」时，答**粒度与可混用性**：前者整句只能导入类型，后者允许一个语句里同时有值和类型说明符，且是 TS 4.5 才有的语法。

### 1.2 类型导入与「值/类型同名」的坑

**结论**：class、enum、namespace 同时占据**值空间**和**类型空间**；`import type` 只拿到类型空间的那一半，`import { type Foo }` 同理。判断一个导入能不能当值用，看它在源码里是否既声明了类型又声明了值。

```ts
// classes.ts
export class Point {
  constructor(public x: number, public y: number) {}
}
```

```ts
// a.ts
import type { Point } from "./classes.js";

const p: Point = { x: 1, y: 2 };     // ✅ 类型位置可用
const C = Point;                     // ❌ 'Point' cannot be used as a value
type P = typeof Point;               // ❌ 同上：typeof 需要值
```

**机制**：类型检查器为每个符号维护 `SymbolFlags`（`Type`、`Value`、`Namespace` 等）。`import type` 创建的别名只带类型侧标志；值侧在 checker 的 `getSymbolFlags` 路径上被裁掉。这也是 `import type` 能被完全擦除的原因——它本来就不承诺运行时存在任何东西。

**边界**：装饰器、`instanceof`、`extends`（值继承）、`React.Component` 之类「类型位置但需要值」的场景，都不能用类型导入；`extends` 在类型参数里是类型继承（可以），在 class 继承里是值（不可以）。装饰器与运行时元数据的完整讨论见 [类、装饰器与运行时](classes-decorators-and-runtime.md)。

---

## 2. `verbatimModuleSyntax`：让类型擦除变得可预测

### 2.1 结论与机制

**结论**：`verbatimModuleSyntax`（TS 5.0）要求编译器**原样保留**源码里的 `import` / `export` 语句——不再自动删除「只用于类型」的导入，也不再重写 `export { Foo }`。源码写成什么样，产物就是什么样；因此**类型必须由源码显式标记**。

```ts
// 错误：Foo 是类型但没标记（TS 7.0.2 实测）
import { Foo, value } from "./mod.js"; // TS1484: 'Foo' is a type and must be imported using a type-only import
```

```ts
// 正确
import { type Foo, value } from "./mod.js";
export { value };
export type { Foo };
```

三条硬规则：

| 规则 | 表现 |
| --- | --- |
| 只用于类型的命名导入必须加 `type` | `import { Foo }` → TS1484（实测） |
| 只用于类型的再导出必须用 `export type` | `export { Foo }` → TS1485 类错误 |
| `import =` / `export =` 与 ESM 语法不能混在同一模块格式里 | ESM 目标下 `import x = require()` 报 TS1202，`export =` 报 TS1203（实测） |

**机制**：普通模式下，tsc 的 emitter 会做「导入省略（import elision）」：扫描每个导入绑定的使用位置，只被类型引用的整条删掉。这个优化对 tsc 自己没问题，但对生态是灾难——Babel/SWC 各自实现一套近似规则，遇到 `export { Foo }`、装饰器、`const enum` 时行为不一致，同一份源码经 tsc 与经 Babel 可能产出不同的模块图。`verbatimModuleSyntax` 把 emitter 切成「保留原样」模式，让 tsc 的输出与单文件转译器对齐。

```ts
// 输入
import { type A, b } from "./m.js";
export type { A };
export { b };
```

```js
// verbatimModuleSyntax: true 的产物（TS 7.0.2 语义）
import { b } from "./m.js";
export { b };
```

注意 `export type { A }` 整条消失是**语法本身**规定的（类型导出没有运行时意义），而不是 emitter 的推断——区别在于：前者是源码写的，后者是工具猜的。

### 2.2 与历史选项的关系

**结论**：`verbatimModuleSyntax` 是 `importsNotUsedAsValues` 与 `preserveValueImports` 两个旧选项的**合并替代品**；旧选项在 5.0 被弃用，并在后续 5.x 移除，TS 6/7 传入会直接报未知选项。

| 旧选项 | 引入 | 作用 | 现状 |
| --- | --- | --- | --- |
| `importsNotUsedAsValues: "remove" / "preserve" / "error"` | TS 3.8 | 控制只用于类型的 import 是删除、保留还是报错 | 5.0 弃用，已移除；TS 7 报 TS5023 Unknown compiler option（实测） |
| `preserveValueImports` | TS 4.5 | 保留所有 import，即使只用于类型 | 同上；TS 7 报 TS5023（实测） |
| `verbatimModuleSyntax` | TS 5.0 | 一个开关同时表达「保留」与「必须标记类型」 | 当前唯一推荐 |

两者无法组合出 `verbatimModuleSyntax` 的完整语义：旧选项只管「保不保留」，不管「ESM 与 CJS 语法能否混用」，也不强制 `export type`。这就是 5.0 重新设计而不是继续打补丁的原因。

### 2.3 与 CJS 的关系：不是「禁用 `import =`」，而是「禁止混格式」

**结论**：`verbatimModuleSyntax` 并不无条件禁止 `import =` / `export =`；它禁止的是**同一文件里 ESM 语法与 CJS 语法混用**。是否允许，由该文件最终输出的模块格式决定。

| 文件形态 | `import =` / `export =` | ESM `import` / `export` |
| --- | --- | --- |
| `.cts` / CJS 上下文的 `.ts`（`module: node16/nodenext` + `type: "commonjs"`） | ✅ 允许 | ❌ 报错（ESM 语法不能出现在 CJS 模块） |
| `.mts` / ESM 上下文的 `.ts` | ❌ TS1202 / TS1203（实测） | ✅ 允许 |
| `module: preserve`（TS 5.4） | ✅ 允许（实测） | ✅ 允许（实测） |

`module: preserve` 是给打包器的模式：它假定下游 bundler 能同时处理两种语法，因此原样保留、不做格式判定。这也是为什么它下面两种写法都能通过。

**边界**：`verbatimModuleSyntax` 与 `module: commonjs` 组合时，ESM 语法会报错而不是被降级——这正是它的价值：**不允许编译器偷偷改写模块语义**。迁移存量 CJS 项目时，要么把文件改成 `.cts`，要么先别开这个开关。

### 2.4 与 Babel / SWC / Node 类型剥离的配合

**结论**：`verbatimModuleSyntax` 是「tsc 的类型检查」与「单文件转译器的输出」之间的对齐开关。开启后，tsc 不再做导入省略；只要源码把类型标注清楚，Babel/SWC/esbuild 的单文件擦除结果就与 tsc 对齐。

| 工具 | 与 `verbatimModuleSyntax` 的关系 |
| --- | --- |
| Babel（`@babel/preset-typescript`） | 默认会删除「只用于类型」的导入；`onlyRemoveTypeImports: true` 时只删显式 `import type`，其余保留——这与 `verbatimModuleSyntax` 的语义一致 |
| SWC | 有 `importsNotUsedAsValues` / `verbatimModuleSyntax` 兼容选项；开启后按语法保留 |
| esbuild / Vite | esbuild 不读类型信息，默认删除未作为值使用的导入；源码把类型标注成 `type` 后，产物行为自然对齐 |
| Node 类型剥离（22.18+ 默认开启，24.12+ 稳定） | **只做擦除、不做类型检查**；`enum`、`namespace`、参数属性等需要代码生成的语法在 strip 模式下不可用，`import =` 也不可用 |

**代价**：开启后源码更啰嗦——每个类型导入都要标记；从旧项目迁移会一次冒出大量 TS1484。收益是**产物可预测**：不再出现「tsc 构建正常、Vite 构建运行时 `does not provide an export named`」这类幽灵问题。迁移建议：先开 `verbatimModuleSyntax`，用编辑器的 quick fix 批量补 `type`，再跑一次完整构建与测试。

如果目标是「源码能被 Node 直接运行」，还要看 `--erasableSyntaxOnly`（TS 5.8）：它禁用 enum、namespace、参数属性、`import =` 等一切需要代码生成的语法，保证文件只靠擦除就能运行。这和 `verbatimModuleSyntax` 是互补的两个约束。

---

## 3. `isolatedModules`：单文件转译的契约

### 3.1 结论：每个文件必须能独立转译

**结论**：`isolatedModules` 声明「编译按文件独立进行，转译器不掌握跨文件类型信息」。它不会改变类型检查，而是把那些**依赖全程序信息才能正确转译**的语法标成错误，逼你换成单文件可处理的写法。

**机制**：tsc 做全程序编译，可以先解析所有文件、建立符号表，再决定每个 import 是否擦除、每个 `const enum` 成员是否内联。Babel/SWC/esbuild/Vite 只拿到一个文件（外加它的 AST），没有符号表。两类本领会分叉的语法就是 `isolatedModules` 的检查对象：

| 语法 | `isolatedModules` 下的结果 | 原因 |
| --- | --- | --- |
| `declare const enum` 成员访问 | ❌ TS2748（实测） | 环境 const enum 没有运行时对象，单文件无法内联值 |
| 非 ambient `const enum` | ✅ 允许，但**降级为运行时 enum**（实测产物是 IIFE 对象） | 无法跨文件内联，只能保留对象 |
| 全局脚本里的 `namespace` | ❌ TS1280（实测） | 跨文件 namespace 合并需要全程序信息 |
| 模块文件里的 `namespace` | ✅ 允许，但每个文件各自一个 IIFE，不能跨文件合并 | 有 `export {}` 就不再是全局脚本 |
| `export { Foo }`（Foo 仅为类型） | ❌ TS1205（实测） | 转译器无法判断该不该保留这条再导出 |
| `export =`（CJS 输出） | ✅ 允许 | 单文件即可确定；但 ESM 输出下报 TS1203（实测） |
| `import x = require()`（CJS 输出） | ✅ 允许 | 单文件即可转成 `require` |

**关键澄清**：「`isolatedModules` 禁用 `const enum`」是过度简化。准确说法是：**禁止访问 ambient const enum**；非 ambient 的 const enum 被保留成真实 enum 对象，失去内联优化。同理，「禁用 namespace」只针对**全局脚本**里的 namespace；模块文件里的 namespace 合法，只是不能跨文件合并。

```ts
// ambient.d.ts
declare const enum Direction {
  Up,
  Down,
}
```

```ts
// app.ts
import type {} from "./ambient.js";
const d = Direction.Up; // ❌ TS2748: Cannot access ambient const enums when 'isolatedModules' is enabled
```

**边界与代价**：

- `isolatedModules` 只保证「语法可单文件转译」，**不保证转译结果与 tsc 完全一致**。装饰器、`useDefineForClassFields`、`importsNotUsedAsValues` 等仍可能让 Babel 与 tsc 分叉（见 [类、装饰器与运行时](classes-decorators-and-runtime.md)）。
- 它也不做类型检查。Vite 项目里 `isolatedModules: true` 只影响 tsc 的检查（如果跑 `vue-tsc`/`tsc --noEmit`），Vite 的 esbuild 本来就不看类型。
- const enum 的降级会让产物里多出 enum 对象，体积略增；如果确实需要内联常量，用 `as const` 对象或普通常量替代。

### 3.2 为什么 Vite / esbuild / SWC 要求它

**结论**：因为它们的编译模型就是「逐文件、无类型信息」。`isolatedModules` 是让 **tsc 提前替它们报错**的静态契约，而不是运行时要求。

Vite 的 TS 处理链是 esbuild（开发）或 Rollup + esbuild/SWC（构建），类型检查交给独立的 `tsc --noEmit` / `vue-tsc`。如果源码里写了 `export { SomeType }` 而没加 `type`，esbuild 会保留这条再导出，运行时就会报「模块没有这个导出」；`isolatedModules` 让 tsc 在 CI 阶段先拦住。SWC 的文档也明确建议开启，并配合 `verbatimModuleSyntax` 让「哪些导入该删」由源码决定。

**实践**：现代 Vite/Next.js 模板通常同时开 `isolatedModules: true` 与 `verbatimModuleSyntax: true`。前者防止单文件不可转译的语法，后者防止导入省略策略分叉。两者职责不同，不要互相替代：

| 选项 | 管什么 | 典型报错 |
| --- | --- | --- |
| `isolatedModules` | 语法能否单文件转译 | TS2748、TS1280、TS1205 |
| `verbatimModuleSyntax` | 导入/导出是否原样保留、类型是否显式标记 | TS1484、TS1485、TS1202/1203 |

---

## 4. `module` 与 `moduleResolution`：两套解析规则

### 4.1 两个选项分别管什么

**结论**：`module` 决定**输出的模块语法**（ESM / CJS / 原样保留），`moduleResolution` 决定**编译器怎么把 `import "x"` 解析到文件**。前者影响 emit，后者只影响类型解析；二者必须匹配，否则 TS 会直接报配置错误。

| 选项 | 作用域 | 影响运行时吗 | 典型值 |
| --- | --- | --- | --- |
| `module` | emit 的模块语法 | 是（产物格式） | `esnext`、`preserve`、`commonjs`、`node16`、`nodenext` |
| `moduleResolution` | 类型解析算法 | 否（不改变 emit） | `bundler`、`node16`、`nodenext` |

TS 7.0.2 只接受 `node16` / `nodenext` / `bundler` 三种 `moduleResolution`（实测：传 `preserve` 或 `esnext` 报 TS6046）。`node` / `node10` / `classic` 在 6.0 弃用、7.0 移除，7.0 传入报 TS5108（实测 `node10`）。**注意**：`preserve` 是 `module` 的取值（TS 5.4 引入），不是 `moduleResolution` 的取值；`module: preserve` 默认搭配 `bundler`（实测无显式 resolution 时可通过）。

### 4.2 组合表

| `module` | 可用 `moduleResolution` | 输出 | 适用场景 | 注意 |
| --- | --- | --- | --- | --- |
| `esnext` | `bundler` | ESM | 前端应用、Vite/Rollup/webpack | 默认值（6.0 起）；扩展名可省略 |
| `preserve` | `bundler` | 原样保留 import/export，也允许 `import =`/`export =` | 库源码交给 bundler 处理 | 5.4 引入；假定下游能处理两种语法 |
| `node16` | `node16` | 按文件判定 ESM/CJS | Node 16+ 库、需要真实双格式 | 扩展名必须写；`package.json type` 决定格式 |
| `nodenext` | `nodenext` | 按当前 Node 语义 | Node 库的推荐值 | 同上，语义随 Node 演进 |
| `commonjs` | `bundler` | CJS | 存量 Node 项目、CJS 库 | `commonjs + bundler` 6.0 起允许（5.x 报 TS5095）；`amd`/`umd`/`systemjs`/`none` 6.0 弃用、7.0 移除；`node16`/`nodenext` 要求 `module` 同名 |

`module: node16` 与 `moduleResolution: node16` 必须成对；只改一个会报 TS5110（实测）。`nodenext` 同理。这是配置层面最容易踩的坑：很多旧模板只写 `"module": "commonjs"` 而不写 resolution，升级到 6/7 后行为与预期不同。

**默认值说明**：6.0 起 `module` 默认 `esnext`；6.0/7.0 在 `module: esnext` 时 `moduleResolution` **实际默认 `bundler`**（`tsc --traceResolution` 实测），因此无扩展名相对导入能通过。但仍建议显式写 `"moduleResolution": "bundler"` 或 `"nodenext"`，让解析模式可审查、也避免不同工具链对默认值的假设不一致。

### 4.3 扩展名规则：`.js` 指向 `.ts`

**结论**：在 `node16` / `nodenext` 下，**ESM 文件的相对导入必须写扩展名**，而且写的是**运行时的扩展名**——源码是 `a.ts`，导入要写 `./a.js`。TypeScript 负责把 `.js` 映射回 `.ts`，但**不改变你写的字符串**。

| 源码文件 | 导入写法 | TS 查找的源文件 | emit 后 |
| --- | --- | --- | --- |
| `a.ts` | `./a.js` | `a.ts` | `./a.js` |
| `a.mts` | `./a.mjs` | `a.mts` | `./a.mjs` |
| `a.cts` | `./a.cjs` | `a.cts` | `./a.cjs` |
| `a.tsx` | `./a.js` | `a.tsx` | `./a.js` |

```ts
// node 项目，package.json: { "type": "module" }
import { v } from "./a.js"; // ✅ 指向 a.ts，产物也是 ./a.js
```

```ts
import { v } from "./a.ts"; // ❌ TS5097: An import path can only end with a '.ts' extension when 'allowImportingTsExtensions' is enabled
```

两个相关开关：

| 选项 | 版本 | 作用 | 约束 |
| --- | --- | --- | --- |
| `allowImportingTsExtensions` | TS 5.0 | 允许导入路径写 `.ts` / `.tsx` / `.mts` / `.cts` | 必须同时有 `noEmit`、`emitDeclarationOnly` 或 `rewriteRelativeImportExtensions`（实测 TS5096） |
| `rewriteRelativeImportExtensions` | TS 5.7 | 允许写 `.ts`，emit 时自动改写成 `.js` | 只处理相对路径；实测 `import "./a.ts"` 产物为 `import "./a.js"` |

```json
{
  "compilerOptions": {
    "module": "nodenext",
    "moduleResolution": "nodenext",
    "rewriteRelativeImportExtensions": true,
    "outDir": "dist"
  }
}
```

**边界**：`rewriteRelativeImportExtensions` 解决的是「源码里想写 `.ts` 以获得编辑器跳转/Node 直跑」的场景，不是让你在发布产物里保留 `.ts`。它不改写 `paths` 别名、也不改写包名；`.json`、`.css` 等非 TS 扩展名同样不在它的处理范围。`allowImportingTsExtensions` 在需要 emit 时单独使用会报错——因为它无法保证产物里的 `.ts` 还能被运行时解析。

### 4.4 `paths` 与运行时解析的鸿沟

**结论**：`paths` **只在类型解析阶段生效**，tsc 不会重写 emit 出来的模块说明符，也不会在运行时做别名替换。`paths` 配得再漂亮，Node 运行时照样按字面量去找文件。

```json
{
  "compilerOptions": {
    "moduleResolution": "bundler",
    "paths": {
      "@/*": ["./src/*"]
    }
  }
}
```

```ts
import { db } from "@/lib/db"; // 类型解析成功
```

```js
// emit 产物（tsc 不会改写）
import { db } from "@/lib/db"; // 运行时 Node 找不到 "@/lib/db"
```

要让运行时也认识别名，必须由运行时/打包器接手：

| 场景 | 方案 |
| --- | --- |
| Vite / webpack / Rollup | 在 bundler 配置里写同义 `resolve.alias` |
| Node ESM | `package.json` 的 `imports`（`#` 前缀）、运行时 loader 或打包器 alias；`paths` 不够 |
| Node CJS + tsc 产物 | `tsc-alias` 后处理，或干脆用相对路径 |
| ts-node / tsx | 它们各自支持 `paths`（tsx 通过 esbuild 插件），但不是所有运行时都支持 |

**边界与代价**：`paths` 让「编译器认为能解析」与「运行时不认」之间产生裂缝，是 monorepo/前端项目最常见的线上 404 来源之一。排查口诀：**类型过、构建过、运行 404 → 先看别名是不是只配在 tsconfig**。`baseUrl` 在 6.0 弃用、7.0 移除，移除后 `paths` 的键值一律相对 **tsconfig.json 所在目录**解析；以前依赖 `baseUrl` 写 `"@/*": ["src/*"]` 的配置要改成 `"./src/*"`，7.0 传入 `baseUrl` 会直接报错。

### 4.5 解析流程（mermaid）

```mermaid
flowchart TD
    A["import x from 'pkg'"] --> B{"specifier 类型"}
    B -->|"相对 / 绝对路径"| C["按 moduleResolution 规则查找<br/>bundler：可省略扩展名<br/>node16/nodenext：必须写 .js"]
    B -->|"node: 内置模块"| D["@types/node 声明<br/>需显式 types 或 import 触发"]
    B -->|"# 开头的子路径"| E["package.json 的 imports 字段"]
    B -->|"裸包名"| F["node_modules/pkg/package.json"]
    F --> G{"有 exports 字段？"}
    G -->|"有"| H["按对象键序遍历条件<br/>types → import/require → node → default"]
    G -->|"没有"| I["types 字段 / main 同目录 index.d.ts"]
    H --> J{"目标声明文件存在？<br/>.d.ts / .d.mts / .d.cts"}
    I --> J
    J -->|"否"| K["回退 @types/pkg<br/>或 typeRoots 下的声明"]
    J -->|"是"| L["加载声明，完成类型解析"]
    K --> L
    C --> J
    E --> J
```

**边界**：这张图描述的是**类型解析**。运行时的 Node 解析遵循 `package.json` 的 `exports` + 文件存在性，不认 `paths`、不认 `types` 条件、也不做 `.js → .ts` 映射。两条链路必须在「发布的文件布局」上重合，否则就会出现「IDE 正常、CI 构建正常、用户运行时炸」。

### 4.6 import attributes（H7）：`with { type: "json" }`

**结论**：import attributes 在 ES2025 成为标准，TS 5.3 起支持 `with` 语法。它告诉宿主「按什么类型解析非 JS 模块」；类型层面 TS 会检查语法与模块模式，但**不会替你保证运行时支持**。

```ts
import pkg from "./package.json" with { type: "json" };
// pkg 的类型来自 resolveJsonModule 对 JSON 字面量的推断
console.log(pkg.name);
```

`assert` 到 `with` 的迁移只改关键字，静态与动态两种形式都要改：

```ts
// ❌ 7.0 硬错误：import assertions（旧名）
import oldWay from "./data.json" assert { type: "json" };
```

```ts
// ✅ ES2025 import attributes（新名）
import data from "./data.json" with { type: "json" };

// 动态 import 同样把 assert 换成 with
const dyn = await import("./data.json", { with: { type: "json" } });
```

**标准化脉络**：`assert` 与 `with` 是同一机制的两个名字；提案在 2023 年从 `assert` 改名为 `with`，随后进入 ES2025。TypeScript 5.3 起接受 `with`，5.x 对 `assert` 报弃用，**6.0 弃用、7.0 硬错误**；Node 22.0 移除 `assert` 语法，22.12 起 `with` 稳定。类型层只保证语法与模块模式成立，运行时的属性要求仍由宿主执行。

| 维度 | 规则 |
| --- | --- |
| 语法 | `with { type: "json" }`；`assert` 语法 6.0 弃用、7.0 硬错误 |
| 允许的 `module` | `esnext`、`preserve`、`nodenext`，以及 `node18`/`node20`（实测报错信息列出）；`commonjs` 下报 TS2823 |
| 类型来源 | `resolveJsonModule: true` 时按 JSON 字面量推断；否则模块无声明 |
| 命名导出 | JSON 模块只有 `default`，`import { name } from "./x.json"` 不行 |
| 运行时 | Node 22.12+ 要求 JSON 模块带 `type: "json"`；缺失时运行时报错，TS 的 `nodenext` 类型检查并不强制（实测无属性也能通过类型检查） |

**边界**：`module: nodenext` 且文件处于 CJS 上下文时，TS 会把 JSON 导入降级成 `require("./x.json")` 并丢掉属性——此时运行时也不走 ESM 的 attributes 检查。TypeScript 只负责「这段语法在类型上成立」，**模块类型是宿主契约**，两者不能混为一谈。import attributes 的运行时版本线见 [模块系统：CommonJS 与 ESM](../javascript/modules-commonjs-and-esm.md) 第 8.3 节。

---

## 5. CJS / ESM 的类型互操作

### 5.1 `esModuleInterop` 在 6/7 恒为 true

**结论**：TS 6.0 起 `esModuleInterop` 默认 `true`；7.0 起**设为 `false` 是硬错误**（7.0.2 实测：`esModuleInterop=false` 报 TS5108，选项已移除）。它让 `import d from "cjs-module"` 在类型上等价于取 `module.exports`，并在 CJS 输出时注入 `__importDefault` 等 helper。

| 选项 | 6/7 状态 | 作用 |
| --- | --- | --- |
| `esModuleInterop` | 恒 `true` | 默认导入的运行时 helper + 类型放宽 |
| `allowSyntheticDefaultImports` | 恒 `true`（不可设 false） | 仅类型层：允许对没有 `default` 的模块写默认导入 |
| `esModuleInterop: false` | 硬错误 | 5.x 用于关闭 helper 注入 |

两者的历史区别值得知道：`allowSyntheticDefaultImports` 只影响类型检查，不改 emit；`esModuleInterop` 同时影响类型与 emit（注入 `__importDefault` / `__importStar`）。6/7 把它们锁死为 true，意味着**你不能再通过配置回到「严格 CJS 语义」**——需要精确 CJS 绑定就写 `import x = require()`（CJS 输出）或直接用 `require`。

### 5.2 `export =`、`import = require`、`export as namespace`

**结论**：`export =` 是 CJS `module.exports =` 的类型写法；`import x = require("m")` 是它对应的导入写法，产物是 `const x = require("m")`。`export as namespace` 用于 UMD 声明，给 `<script>` 全局消费者一个名字。

```ts
// oldlib 的声明（典型 @types 包形态）
declare function oldlib(input: string): number;
declare namespace oldlib {
  const version: string;
}
export = oldlib;
```

```ts
// 消费者 A：CJS 输出，精确绑定
import oldlib = require("oldlib");
oldlib("x");
oldlib.version;
```

```ts
// 消费者 B：ESM 输出，默认导入
import oldlib from "oldlib";
oldlib("x");
```

**为什么 `import * as` 不行**（TS 7.0.2 实测）：

```ts
import * as oldlib from "oldlib";
oldlib.version; // ✅ 命名空间成员可读
oldlib("x");    // ❌ TS2349: This expression is not callable.
                //    Type 'typeof oldlib' has no call signatures.
```

`export =` 的值如果是「可调用对象 + 命名空间」，`import * as` 拿到的是**模块命名空间对象**，它把可调用值包在 `default` 上，所以命名空间成员能读、调用却失败。这是 `export =` 时代 `import = require` 存在的根本原因：它直接绑定 `module.exports`，不经过命名空间包装。

**现在的选择**：

| 场景 | 推荐写法 | 理由 |
| --- | --- | --- |
| CJS 输出的 Node 项目 | `import x = require("m")` | 与 `module.exports` 一一对应，无 interop helper |
| ESM 输出 / `verbatimModuleSyntax` | `import x from "m"` | `import =` 在 ESM 下非法（TS1202） |
| 只想用命名空间成员 | `import * as ns from "m"` | 但别调用它 |
| 发布 UMD 声明 | `export as namespace OldLib` | 仅声明文件；给 script 标签消费者 |

```ts
// UMD 声明
export as namespace OldLib;
export = oldlib;
```

**边界**：`export =` 只能出现一次、必须是顶层、且不能与其它 `export` 混用；`export as namespace` 只能写在声明文件里。`verbatimModuleSyntax` + ESM 的组合下，`import =` 会被直接拒绝，这不是「不推荐」而是「语法不允许」。

### 5.3 双包（dual package）的类型解析陷阱

**结论**：一个包同时发布 ESM 与 CJS、并用 `import` / `require` 条件分别指向时，**同一个包在 `node16`/`nodenext` 下会解析出两份不同的声明**，对应运行时的两个模块实例。**类型是否互不兼容，取决于声明里有没有名义成分**：含 `private` / `#private` / `protected` / `unique symbol` 等时，两份类型互不兼容；纯结构类型仍可互相赋值，但运行时双实例问题（单例失效、`instanceof` 失败、状态分叉）依然存在。

```json
{
  "name": "dual-lib",
  "type": "module",
  "exports": {
    ".": {
      "import": { "types": "./dist/index.d.mts", "default": "./dist/index.mjs" },
      "require": { "types": "./dist/index.d.cts", "default": "./dist/index.cjs" }
    }
  }
}
```

典型症状（错误信息形态）：

```text
Type 'import("dual-lib").Store' is not assignable to type 'import("dual-lib").Store'.
  Two different types with this name exist, but they are unrelated.
```

| 触发条件 | 后果 |
| --- | --- |
| 应用里同时有 ESM 与 CJS 消费者（含依赖树传递） | 两份 `Store` 声明各自独立 |
| 类含 `#private` / `private` / `protected` 成员 | 类型带名义性，结构相同也不兼容 |
| 纯结构类型（无私有成员） | 类型可互相赋值，但运行时仍是两份实例 |
| 两份声明来自不同生成批次 | 泛型默认值、`unique symbol` 等细节漂移 |
| 单例、`instanceof`、模块级缓存 | 运行时也是两份实例（dual package hazard） |

**缓解**：

1. **单一事实来源**：只维护一份实现，另一种格式做薄包装（ESM 包装 CJS 或反之），类型从同一份 `.d.ts` 派生；
2. **避免名义成员**：公共 API 的类型尽量不含 `private`/`#private`，或把类改成接口 + 工厂函数；
3. **单格式发布**：基线允许时只发 ESM（Node 22.12+ 可 `require` 同步 ESM）或只发 CJS；
4. **`module-sync` 条件**：让 `import` 与 `require` 指向同一份同步 ESM，从根上消除双实例（运行时机制见 [模块系统：CommonJS 与 ESM](../javascript/modules-commonjs-and-esm.md) 第 6.4 节）。

`skipLibCheck` 不能消除名义类型冲突：它跳过的是 `.d.ts` 内部的检查，你代码里「把 A 赋给 B」的兼容性检查仍然会报错（详见第 7.2 节与 [tsconfig、构建与类型性能](tsconfig-build-and-type-performance.md)）。

---

## 6. 声明文件编写

### 6.1 `.d.ts` 与 `.ts` 的关系

**结论**：`.d.ts` 是**只有声明、没有实现**的 TypeScript 文件；它描述已有 JS 的形状，本身不参与 emit。`.ts` 里也可以写 `declare`，那叫「环境声明」，同样不产生代码。

| 维度 | `.ts` | `.d.ts` |
| --- | --- | --- |
| 能否有实现 | 能 | 不能（只有 `declare` / 类型 / 接口） |
| 是否 emit | 是 | 否 |
| 典型来源 | 手写源码 | `declaration: true` 生成、手写、`@types` |
| 检查强度 | 完整类型检查 | 默认也检查，`skipLibCheck` 可跳过 |
| 与实现一致性 | 由编译器保证 | **无人保证**，可能漂移 |

`declaration: true` 让 tsc 从 `.ts` 生成 `.d.ts`；`declarationMap: true` 额外生成 `.d.ts.map`，让 IDE 的「转到定义」跳回 `.ts` 源码。没有 `declarationMap` 时，消费者点进声明只能停在 `.d.ts`。

```json
{
  "compilerOptions": {
    "declaration": true,
    "declarationMap": true,
    "outDir": "dist",
    "rootDir": "src"
  }
}
```

**注意**：6.0 起 `rootDir` 默认是 tsconfig 所在目录（不再从输入文件推断）。如果 tsconfig 在仓库根、源码在 `src/`，不显式写 `"rootDir": "src"` 会让产物变成 `dist/src/index.d.ts`，`exports` 里的路径就对不上。这是升级 6/7 后发布包「类型 404」的常见原因。

### 6.2 `declare`：变量、函数、类、命名空间

**结论**：`declare` 告诉编译器「这个东西运行时存在，别让我实现，也别 emit」。它只能描述形状，不能带初始化表达式。

```ts
// env.d.ts
declare const __APP_VERSION__: string;
declare let __DEV__: boolean;

declare function gtag(command: string, ...args: unknown[]): void;

declare class LegacyClient {
  constructor(endpoint: string);
  request(path: string): Promise<unknown>;
}

declare namespace NodeJS {
  interface ProcessEnv {
    APP_ENV: "development" | "production";
  }
}
```

| 形式 | 用途 | 注意 |
| --- | --- | --- |
| `declare const/let/var` | 全局变量、构建期注入常量 | `const` 适合不会变的值；`var` 才能被全局增强合并 |
| `declare function` | 全局函数、宿主 API | 重载可写多个 `declare function` |
| `declare class` | 全局类 | 只描述实例/静态形状，不能有方法体 |
| `declare namespace` | 全局命名空间、给函数/类挂静态成员 | 与 `declare module` 不同，后者描述模块 |
| `declare enum` / `declare const enum` | 环境枚举 | `const enum` 在 `isolatedModules` 下不可访问（第 3 节） |

**边界**：`declare const x = 1` 非法（环境上下文不能有初始化器）；`declare` 只影响类型，不会在产物里留下任何东西。若在 `.ts` 里写 `declare`，该文件仍会正常 emit 其它代码。

### 6.3 `declare module "x"`：环境模块与模块增强

**结论**：`declare module "x"` 有两种完全不同的含义，取决于**所在文件是不是模块**：

| 所在文件 | 含义 | 能做什么 |
| --- | --- | --- |
| 脚本 / 全局 `.d.ts`（无顶层 import/export） | **环境模块声明**（ambient module） | 为一个不存在的模块凭空定义类型 |
| 模块文件（有顶层 import/export） | **模块增强**（module augmentation） | 只能给已存在的模块补声明，不能新增顶层导出 |

环境模块的典型用法——给无类型库写 shim：

```ts
// src/types/untyped-lib.d.ts（该文件没有顶层 import/export）
declare module "untyped-lib" {
  export interface Options {
    retries?: number;
    timeoutMs?: number;
  }
  export function fetchAll(options?: Options): Promise<unknown[]>;
  export const version: string;
}
```

模块增强的典型用法——给 Express 的 `Request` 加字段：

```ts
// src/types/express.d.ts（有顶层 import，因此是模块）
import "express";

declare module "express" {
  interface Request {
    user?: {
      id: string;
      roles: string[];
    };
  }
}
```

```ts
// 使用处
import express from "express";
const app = express();
app.get("/me", (req, res) => {
  res.json(req.user?.id); // 增强生效
});
```

**边界**：

- 增强文件必须**先 import 目标模块**（或任何模块），否则它会被当成全局脚本，`declare module "express"` 就变成「重新声明一个叫 express 的环境模块」，可能覆盖真实类型。
- 增强**不能新增顶层导出名**，也不能改变导出形态（`export =` ↔ ESM）；只能合并已有声明。想加新 API，应该改库或写 wrapper。
- 通配符环境模块（`declare module "*.css"`）**必须**放在无顶层 import/export 的 `.d.ts` 里；放进模块文件会报「Invalid module name in augmentation」。

### 6.4 `declare global`：全局增强

**结论**：`declare global` 只能在**外部模块**里使用，用来给全局作用域（`Window`、`globalThis`、`NodeJS.ProcessEnv` 等）打补丁。因为它在模块文件里，必须用 `export {}` 或任意 import/export 把文件变成模块，否则 `declare global` 本身就没有意义（文件已经是全局脚本）。

```ts
// src/types/global.d.ts
export {}; // 关键：把脚本变成模块

declare global {
  interface Window {
    __APP__: {
      version: string;
      env: "dev" | "prod";
    };
  }

  var __FEATURE_FLAGS__: Record<string, boolean>;
}
```

```ts
window.__APP__.version; // ✅
console.log(__FEATURE_FLAGS__.newCheckout);
```

**边界与代价**：

- 全局增强是**全局污染**：所有文件、所有依赖都看得见；两个库给 `Window` 加同名但不同类型的属性会直接冲突。
- 用 `var` 声明全局变量；`let`/`const` 在全局增强里语义不同（块级绑定 vs 全局对象属性），容易踩坑。
- 只该在应用入口层使用；**库不要发布全局增强**，否则会污染消费者。需要扩展浏览器类型时，优先用模块化的接口（如传 `Window` 的子类型）而不是改全局。
- `export {}` 是最小成本的「脚本转模块」技巧；它同时让文件里的顶层声明默认成为模块作用域，避免意外全局化。

### 6.5 声明合并

**结论**：TypeScript 允许同名声明按固定规则合并。这是 `interface Window` 能被无数库扩展、`function` 能挂 `namespace` 静态成员的底层机制。

| 组合 | 是否合并 | 结果 |
| --- | --- | --- |
| `interface` + `interface` | ✅ | 成员合并；同名属性类型冲突报错 |
| `namespace` + `namespace` | ✅ | 导出成员合并 |
| `namespace` + `class` / `function` / `enum` | ✅ | namespace 成员成为静态属性/值成员 |
| `class` + `interface` | ✅ | interface 合并进实例类型 |
| `enum` + `namespace` | ✅ | 给枚举加静态方法 |
| `type` + `interface` / `class` / `enum` / 另一个 `type` | ❌ | 同一类型空间重复声明，报 Duplicate identifier |
| `type` + `const` / `function` | ✅（可共存） | 类型别名占类型空间，值声明占值空间，同名不冲突 |
| `const` + `const` | ❌ | 重复声明 |

```ts
// 函数 + namespace：给函数挂静态成员
declare function format(input: string): string;
declare namespace format {
  const version: string;
  function pad(input: string, width: number): string;
}

format("x");
format.version;
format.pad("x", 3);
```

**边界**：合并发生在**同一作用域**；模块内的声明不会和全局声明合并。声明合并是「补丁」而非「设计工具」——滥用会让类型来源难以追踪。类型系统的基础合并规则见 [类型系统基础](type-system-foundations.md)；`interface` 与 `type` 的取舍见同篇。

### 6.6 三斜线指令的现代替代

**结论**：三斜线指令是 tsconfig 普及前的「文件内配置」，现代项目绝大多数场景已被 `include` / `files` / `types` / `lib` 取代。仍保留价值的主要是 `/// <reference types="..." />`（让单个 `.d.ts` 自包含依赖）。

| 指令 | 旧用途 | 现代替代 |
| --- | --- | --- |
| `/// <reference path="./x.d.ts" />` | 手动引入声明文件 | `include` / `files` |
| `/// <reference types="node" />` | 引入 `@types/node` | `compilerOptions.types`（但自包含的 `.d.ts` 仍可用） |
| `/// <reference lib="dom" />` | 引入内置 lib | `compilerOptions.lib` |
| `/// <reference no-default-lib="true" />` | 禁用默认 lib | 7.0 起不再支持：该指令被忽略、不报错；改用 `lib: []` 或 `noLib` |
| `/// <amd-module>` / `/// <amd-dependency>` | AMD 时代产物 | 已无现代用途 |

**边界**：三斜线指令必须出现在文件**最顶部**、任何语句之前；写在中间会被当成普通注释。它们也不能替代 `import`——`reference types` 只加载全局声明，不建立模块依赖。

### 6.7 声明查找流程（mermaid）

```mermaid
flowchart LR
    A["类型来源"] --> B["项目内 .d.ts<br/>include / files 收集"]
    A --> C["依赖包自带 types"]
    A --> D["@types/*"]
    A --> E["手写 declare module shim"]
    B --> F["进入程序符号表"]
    C --> F
    D --> F
    E --> F
    F --> G{"文件有顶层 import/export？"}
    G -->|"有"| H["模块作用域<br/>只影响本模块"]
    G -->|"没有"| I["全局作用域<br/>污染全局，需 export {} 隔离"]
```

---

## 7. 类型来源：`@types`、`typeRoots`、`types`

### 7.1 `@types/*` 与 DefinitelyTyped 怎么工作

**结论**：`@types/foo` 是社区维护的类型包，发布在 npm 的 `@types` scope 下，源码集中在 DefinitelyTyped 仓库。TypeScript 在解析 `import "foo"` 时，如果 `foo` 自己没带声明，会回退到 `node_modules/@types/foo`。

```text
node_modules/
  foo/                 # 无类型
  @types/foo/
    index.d.ts         # 声明
    package.json       # { "types": "index.d.ts" }
```

查找顺序（简化）：

1. `foo/package.json` 的 `exports` / `types` / `typings`；
2. `foo` 同目录的 `index.d.ts`；
3. `@types/foo`（按 `typeRoots` 规则）；
4. 找不到 → TS7016「Could not find a declaration file for module 'foo'」。

`@types` 包的版本与运行时包**独立**：`foo@3` 可能配 `@types/foo@2`，也可能滞后半年。这就是「运行时升级了、类型没跟上」的常见来源（第 11 节）。

### 7.2 `types` 在 6/7 默认 `[]`

**结论**：TS 6.0 起 `types` 默认是空数组，**不再自动加载所有可见的 `@types/*`**。`@types/node` 的 `process`、`Buffer`，`@types/jest` 的 `describe`/`it` 等全局声明，必须显式列进 `types`，否则直接「找不到名字」；普通 npm 包的 `import` 回退不受影响（下一段细说）。

```json
{
  "compilerOptions": {
    "types": ["node", "vitest/globals"]
  }
}
```

| 配置 | 行为 |
| --- | --- |
| 不写 `types`（6/7） | `[]`：不自动加载任何 `@types` 全局声明 |
| `"types": ["node"]` | 只加载 `@types/node` |
| `"types": ["*"]` | 恢复 5.9 行为：加载所有可见 `@types` |
| `"types": []` | 显式空，语义同默认值 |

**关键区分**：`types` 控制的是**自动加载哪些全局声明包**。它不影响普通 npm 包的按需回退——显式 `import { foo } from "foo"` 时，TS 仍会去 `node_modules/@types/foo` 找声明（实测 `types: []` 下依然通过）。但 **Node 内置模块是例外**：`node:fs` 的声明来自 `@types/node` 提供的 ambient module，而不是 `@types/node:fs` 这个包，所以 `types` 不包含 `node` 时，连 `import fs from "node:fs"` 都会失败。

```ts
// types: [] 且已安装 @types/node（TS 7.0.2 实测）
import fs from "node:fs";   // ❌ TS2591: Cannot find name 'node:fs'.
                            //    提示把 'node' 加进 types
process.env.NODE_ENV;       // ❌ TS2591: Cannot find name 'process'.

// 普通 npm 包（node_modules/@types/foo 存在）
import { foo } from "foo";  // ✅ 仍能解析到 @types/foo，与 types 无关
```

```json
{ "compilerOptions": { "types": ["node"] } }
```

加上 `"types": ["node"]` 后，`node:fs`、`process`、`Buffer` 才全部可见（实测）。所以工程上的结论是：**应用/Node 项目必须显式写 `"types": ["node"]`**；只在声明文件里 `import` 某个普通包时，不必为该包补 `types`。

`typeRoots` 是另一层：

```json
{
  "compilerOptions": {
    "typeRoots": ["./node_modules/@types", "./src/types"]
  }
}
```

| 选项 | 作用 | 默认 |
| --- | --- | --- |
| `typeRoots` | 指定去哪里找「类型包目录」（每个子目录视为一个包） | 从当前目录向上所有 `node_modules/@types` |
| `types` | 指定自动加载哪些包 | 6/7 为 `[]` |

**边界**：`typeRoots` 一旦设置，默认的向上查找就**不再生效**；只列一个目录会把全局 `@types` 全断掉。多数项目不需要改 `typeRoots`，用 `types` + 正常 `node_modules` 即可。

### 7.3 `skipLibCheck` 的取舍

**结论**：`skipLibCheck: true` 跳过所有 `.d.ts` 文件的类型检查（包括你自己写的和依赖带的），只检查 `.ts`。它显著加快构建，但会把「依赖声明之间的冲突」和「声明与 lib 的不一致」一起藏起来。

| 开启理由 | 代价 |
| --- | --- |
| 大型项目 / monorepo 全量检查太慢 | 两份 `@types` 冲突（如两个版本的 `@types/node`）不再报错 |
| 依赖的 `.d.ts` 有历史错误，挡住构建 | 库作者发布错误声明时，你到运行时才发现 |
| `lib.dom.d.ts` 与某些 polyfill 类型冲突 | 自己写的 `.d.ts` 错误也不查 |

**实践**：应用项目通常开 `skipLibCheck: true`（生态现实），但库项目建议**至少 CI 里跑一次关闭的检查**，确认自己发布的声明没有内部错误。`skipLibCheck` 不会跳过 `.ts` 里的类型检查，也不会跳过你代码中对声明包的使用检查——它只跳过「声明文件内部的实现一致性」。类型性能的完整讨论见 [tsconfig、构建与类型性能](tsconfig-build-and-type-performance.md)。

### 7.4 为无类型库写 shim 与资源声明

**结论**：无类型库有三条路——装 `@types`、自己写 `declare module`、用 `// @ts-expect-error` 局部压制。前两条是正解，第三条只适合临时过渡。

```ts
// src/types/untyped-lib.d.ts
declare module "untyped-lib" {
  export interface Config {
    endpoint: string;
    retries?: number;
  }

  export function createClient(config: Config): {
    get<T>(path: string): Promise<T>;
    close(): void;
  };

  const _default: {
    createClient: typeof createClient;
  };
  export default _default;
}
```

资源声明（Vite/Webpack 项目）：

```ts
// src/types/assets.d.ts（无顶层 import/export）
declare module "*.css" {
  const classes: Record<string, string>;
  export default classes;
}

declare module "*.svg" {
  const src: string;
  export default src;
}

declare module "*.png" {
  const src: string;
  export default src;
}
```

**边界**：

- shim 是「你承诺的形状」，没有实现校验；库升级后 shim 可能与实际不符，属于声明漂移（第 11 节）。
- CSS Modules 的真实类型通常由 `vite/client` 或 `typed-css-modules` 生成，手写 `Record<string, string>` 会丢掉类名拼写检查。
- 通配符声明必须放全局 `.d.ts`；放进模块文件会变成非法的模块增强。

---

## 8. JSDoc 类型标注

### 8.1 `allowJs` / `checkJs` / `// @ts-check`

**结论**：TypeScript 可以直接检查 JavaScript：`allowJs` 允许 `.js` 进入程序，`checkJs` 对其做类型检查，`// @ts-check` 只对单个文件开启。这是渐进迁移最常用的入口。

```json
{
  "compilerOptions": {
    "allowJs": true,
    "checkJs": true,
    "noEmit": true
  }
}
```

```js
// @ts-check
/**
 * @param {string} name
 * @returns {string}
 */
function greet(name) {
  return `hello, ${name}`;
}

greet(42); // ❌ Argument of type 'number' is not assignable to parameter of type 'string'
```

| 开关 | 范围 | 说明 |
| --- | --- | --- |
| `allowJs` | 项目 | `.js` 参与编译/解析 |
| `checkJs` | 项目 | 对 `.js` 做类型检查（隐含 `allowJs`） |
| `// @ts-check` | 单文件 | 只检查该文件 |
| `// @ts-nocheck` | 单文件 | 跳过该文件 |

### 8.2 常用 JSDoc 标签

| 标签 | 作用 | 示例 |
| --- | --- | --- |
| `@typedef` | 定义类型别名 | `@typedef {{ id: string }} User` |
| `@param` | 参数类型 | `@param {User} user` |
| `@returns` | 返回值类型 | `@returns {Promise<User>}` |
| `@template` | 泛型参数 | `@template T` + `@param {T[]} items` |
| `@type` | 变量类型 | `/** @type {Map<string, User>} */` |
| `@satisfies` | 只校验不拓宽（TS 4.9） | `/** @satisfies {Config} */` |
| `@import` | 在 JS 里导入类型（TS 5.5） | `/** @import { User } from "./types" */` |

```js
// @ts-check
/**
 * @template T
 * @param {T[]} items
 * @param {(item: T) => boolean} predicate
 * @returns {T | undefined}
 */
export function find(items, predicate) {
  return items.find(predicate);
}
```

### 8.3 TS 7.0 对 JSDoc 的收紧

**结论**：7.0 把 JSDoc 的类型分析对齐到 TypeScript 自己的类型语法，关闭了一批「只在 JSDoc 里成立」的历史特例。依赖这些写法的老 JS 项目升级后会出现新错误。

| 变化 | 旧行为（5.x） | 7.0 行为 |
| --- | --- | --- |
| 值当类型用 | 某些位置把值名解析成其类型 | 按类型位置规则报错「refers to a value, but is being used as a type」 |
| `@enum` | 曾按枚举特殊处理（版本归属未核实） | 6.0/7.0 起不再特殊识别，按普通对象/值处理 |
| 可空前缀 `?` | `{?string}` 表示 `string` 或 `null` | 不再支持 |
| 非空后缀 `!` | `{!string}` 表示去掉 null/undefined | 不再支持 |
| Closure 函数语法 | `function(string): number` | 移除，改 `(s: string) => number` |

```js
// 7.0 下不再成立的写法
/** @type {?string} */        // ❌ 前缀 ? 不支持
/** @type {!string} */        // ❌ 后缀 ! 不支持
/** @type {function(string): number} */ // ❌ Closure 语法
```

### 8.4 迁移建议

**结论**：JSDoc 适合「不想改文件扩展名」的渐进迁移；一旦类型复杂到需要泛型、条件类型、声明合并，就应该转 `.ts`，不要在注释里重建一套类型系统。

| 阶段 | 做法 |
| --- | --- |
| 1 | `allowJs: true` + `checkJs: false`，先让 JS 进程序 |
| 2 | 关键模块加 `// @ts-check`，补 `@param` / `@returns` |
| 3 | 用 `@typedef` / `@template` 抽出公共类型，或用 `@import` 引 `.d.ts` |
| 4 | 逐文件改 `.ts`，删掉 JSDoc 类型（保留描述性注释） |
| 5 | 开 `strict`，处理 `any` 与隐式 any |

**边界**：JSDoc 类型不会生成 `.d.ts` 的完整表达力（尤其条件类型、映射类型、声明合并）；用 JSDoc 写复杂类型会迅速退化成 `any`。另外，7.0 的收紧意味着**升级前要先跑一遍 `tsc --noEmit`**，把依赖 JSDoc 特例的文件找出来。

---

## 9. 库发布：声明产物与 `exports`

### 9.1 `declaration` / `declarationMap` / 目录同构

**结论**：发布类型的最小要求是「`.d.ts` 与 JS 同构」——每个运行时入口旁边有同名声明，`exports` 能把两者配对。`declaration: true` 生成声明，`declarationMap: true` 让消费者跳回源码。

```text
dist/
  index.js
  index.d.ts
  index.d.ts.map
  utils.js
  utils.d.ts
```

```json
{
  "compilerOptions": {
    "declaration": true,
    "declarationMap": true,
    "sourceMap": true,
    "outDir": "dist",
    "rootDir": "src"
  }
}
```

| 选项 | 作用 | 边界 |
| --- | --- | --- |
| `declaration` | 生成 `.d.ts` | 必须能推断所有导出类型，否则报 TS4023 等 |
| `declarationMap` | 生成 `.d.ts.map` | 不发布 `src` 时映射指向空，IDE 跳转失效 |
| `emitDeclarationOnly` | 只产声明，JS 交给 bundler | 常与 `allowImportingTsExtensions` 搭配 |
| `isolatedDeclarations`（TS 5.5） | 要求导出显式标注类型，支持并行生成声明 | 未标注就报错；适合大型库 |

`isolatedDeclarations` 值得单独提：它把「声明生成」也变成单文件可完成的任务，配合 `--builders` 并行构建能显著加快 monorepo 的 d.ts 产出；代价是公共 API 必须写显式返回类型，不能全靠推断。

### 9.2 `exports` 中 `types` 条件必须放最前

**结论**：`exports` 的条件是**按对象键顺序匹配**的，先命中先用。TypeScript 在解析时寻找 `types` 条件；如果 `import` / `default` 排在前面并指向 `.js`，TS 会先解析到 JS，再尝试「同目录同名声明」的猜测——在双格式、不同扩展名、不同目录的包里，这个猜测经常失败或猜错。

```json
{
  "exports": {
    ".": {
      "types": "./dist/index.d.ts",
      "import": "./dist/index.mjs",
      "require": "./dist/index.cjs",
      "default": "./dist/index.mjs"
    }
  }
}
```

| 顺序 | 结果 |
| --- | --- |
| `types` 在最前 | TS 直接命中声明，Node 忽略 `types` 继续匹配 `import`/`require` |
| `import` 在最前 | TS 可能先拿到 `.mjs`，再找 `.d.mts`/`.d.ts`；找不到就报「Could not find a declaration file」或解析到错误声明 |
| `default` 在最前 | 所有条件都被 `default` 截胡，`types` 永远不生效 |

**机制**：Node 与 TypeScript 共用「条件导出」的对象结构，但关心的键不同。Node 不认识 `types`（会跳过），TS 认识 `types` 并优先取它。把 `types` 放最前对 Node 无副作用，对 TS 是唯一正确的顺序。`arethetypeswrong` 会把「types 不在最前」标成解析问题。

### 9.3 `typesVersions` 与旧字段

**结论**：`main` / `module` / `types` 是 exports 之前的旧协议；新包应以 `exports` 为准，旧字段只作兼容兜底。`typesVersions` 用于给不同 TS 版本提供不同声明，现代项目很少需要。

| 字段 | 消费者 | 现状 |
| --- | --- | --- |
| `main` | Node CJS、旧工具 | 仍需要，作为不支持 `exports` 的运行时兜底 |
| `module` | webpack/Rollup 等 bundler | 非标准，Node 不认；有 `exports` 后基本冗余 |
| `types` | TS（无 `exports` 时） | 顶层兜底；有 `exports` 时子路径以 `exports` 为准 |
| `exports` | Node 12.7+、TS 4.7+ | **现代唯一权威入口** |
| `typesVersions` | TS | 按 TS 版本重定向声明路径，兼容老编译器 |

```json
{
  "name": "compat-lib",
  "version": "2.0.0",
  "main": "./dist/index.cjs",
  "module": "./dist/index.mjs",
  "types": "./dist/index.d.cts",
  "exports": {
    ".": {
      "import": {
        "types": "./dist/index.d.mts",
        "default": "./dist/index.mjs"
      },
      "require": {
        "types": "./dist/index.d.cts",
        "default": "./dist/index.cjs"
      }
    },
    "./package.json": "./package.json"
  },
  "typesVersions": {
    "<4.7": {
      "*": ["dist/ts4.6/*"]
    }
  }
}
```

**边界**：顶层 `types` 与 `exports` 冲突时，**`exports` 赢**（对支持的解析模式）。如果顶层 `types` 指向的文件没有被 `exports` 暴露，`node16` 消费者可能完全看不到它；而 `node10` 消费者又只能靠它。这就是为什么双格式包要同时维护两者，并用 `attw` 的 `node10` 模式验证。

### 9.4 `arethetypeswrong` / `publint` 与 dts 打包

**结论**：类型发布的问题大多不是「写错类型」，而是「解析路径不对」。发布前用工具按不同解析模式跑一遍，比人肉检查可靠。

```bash
npx publint            # 检查 package.json 的入口/导出是否自洽
npx @arethetypeswrong/cli --pack .   # 按 node10 / node16-cjs / node16-esm / bundler 解析类型
```

| 工具 | 检查什么 | 典型告警 |
| --- | --- | --- |
| `publint` | `main`/`module`/`exports`/`types` 的文件是否存在、格式是否匹配 | "pkg.exports['.'].import.default is not a file" |
| `arethetypeswrong` | 各解析模式下类型能否正确解析、是否「伪装成 ESM/CJS」 | "Masquerading as ESM"、"No types"、"Types resolve to JS" |

dts 打包工具：

| 方案 | 做法 | 取舍 |
| --- | --- | --- |
| `rollup-plugin-dts` | 把多份 `.d.ts` 合成一份 | 需要处理 external；丢 per-file 声明与 declarationMap 粒度 |
| `api-extractor` | 生成 rollup `.d.ts` + API report | 强制 API 审查；配置重，适合大型库 |
| `tsup` / `unbuild` | 内置 dts 生成 | 开箱即用；复杂 re-export 可能需配置 |
| 原生 `tsc --emitDeclarationOnly` | 保留目录结构 | 最可控；但多入口/路径别名要自己处理 |

**边界**：打包成单文件 `.d.ts` 会改变模块增强的语义——`declare module "x"` 在 bundle 后可能失效或作用域变化；如果库依赖 augmentation，优先保留多文件声明。`api-extractor` 的 API report 应进版本控制，作为「公共 API 变更」的 review 依据。

---

## 10. 双格式发布的类型陷阱

### 10.1 `.d.mts` / `.d.cts` 的判定

**结论**：在 `node16`/`nodenext` 下，声明文件的模块格式由扩展名和最近的 `package.json type` 决定：

| 声明扩展名 | 格式 | 对应实现 |
| --- | --- | --- |
| `.d.mts` | 永远 ESM | `.mjs` |
| `.d.cts` | 永远 CJS | `.cjs` |
| `.d.ts` | 看最近 `package.json` 的 `type` | `.js` |

一个双格式包如果只发一份 `index.d.ts`，`import` 与 `require` 两条路径会共享同一份声明；当两条路径的实现格式不同（ESM vs CJS）时，这份声明的 `export =` 或默认导出语义必然对其中一条是错的。**正确做法是每个条件各自指向匹配的声明扩展名。**

### 10.2 最小正确 `exports` 配置

```json
{
  "name": "@acme/core",
  "version": "1.2.0",
  "type": "module",
  "exports": {
    ".": {
      "import": {
        "types": "./dist/index.d.mts",
        "default": "./dist/index.mjs"
      },
      "require": {
        "types": "./dist/index.d.cts",
        "default": "./dist/index.cjs"
      }
    },
    "./utils": {
      "types": "./dist/utils.d.ts",
      "default": "./dist/utils.js"
    },
    "./package.json": "./package.json"
  },
  "main": "./dist/index.cjs",
  "module": "./dist/index.mjs",
  "types": "./dist/index.d.cts",
  "files": ["dist"]
}
```

要点：

1. **每个分支内 `types` 在最前**，`default` 在最后；
2. `import` 分支指向 `.d.mts` + `.mjs`，`require` 分支指向 `.d.cts` + `.cjs`，格式一一对应；
3. 顶层 `types` 指向 CJS 声明，给不支持 `exports` 的旧解析器兜底；
4. `./package.json` 显式导出，很多工具需要读它；
5. `files` 只发布 `dist`，避免把 `src` 的 `.ts` 一起发出去造成「声明指向源码」的歧义。

单格式（ESM-only）则可以简化：

```json
{
  "name": "@acme/core",
  "type": "module",
  "exports": {
    ".": {
      "types": "./dist/index.d.ts",
      "default": "./dist/index.js"
    }
  },
  "types": "./dist/index.d.ts"
}
```

**注意**：`type: "module"` 下 `.d.ts` 被视为 ESM 声明；如果同时要兼容 `require`，Node 22.12+ 能 require 同步 ESM，但声明仍应让 `require` 消费者拿到 CJS 语义的类型——这就是双格式存在的理由。

### 10.3 `node16` 下「同一包两份类型」

**结论**：`node16` 的解析是**按消费者文件的模块格式**选择条件的。ESM 消费者走 `import` 分支，CJS 消费者走 `require` 分支；两条分支的声明即使由同一份源码生成，也是两个不同的模块符号。**是否互相不可赋值取决于名义成分**：含 `private` / `#private` / `protected` / `unique symbol` 时互不兼容；纯结构类型仍可赋值，但运行时仍是两份实例。

```ts
// esm-consumer.mts
import { Store } from "@acme/core";
export function useStore(s: Store) {}
```

```ts
// cjs-consumer.cts
import { Store } from "@acme/core";
export function useStore(s: Store) {}
```

如果两个消费者在同一个程序里互相传递 `Store`，或者一个库的声明同时引用了两种解析结果，就会出现「Two different types with this name exist, but they are unrelated」。

| 根因 | 解法 |
| --- | --- |
| 类含 `private`/`#private`，类型名义化 | 公共 API 改用接口/结构类型 |
| 两份声明由不同构建产生 | 同一份源码、同一批次生成 |
| 一份声明用 `export =`，另一份用 ESM | 两条分支分别写正确形态；不要复用同一份 `.d.ts` |
| 重复打包同一库的两份副本 | 依赖去重、`module-sync` 或单格式 |

**验证方法**：

```bash
npx @arethetypeswrong/cli --pack . --format table
```

重点看 `node16 (from CJS)` 与 `node16 (from ESM)` 两列是否都解析到声明、是否格式匹配。`publint` 则负责文件存在性与字段自洽。

---

## 11. 边界与代价

| 风险 | 机制 | 症状 | 治理 |
| --- | --- | --- | --- |
| `skipLibCheck` 掩盖依赖类型错误 | 跳过所有 `.d.ts` 内部检查 | 依赖升级后运行时才炸 | 库项目 CI 关闭一次；锁定 `@types` 版本 |
| `@types` 版本漂移 | 类型包与运行时包独立发版 | API 存在但类型没有，或反之 | 同 major 对齐；`npm ls @types/*` 审查 |
| 声明与实现不同步 | 手写 `.d.ts` 或发布旧 `dist` | 类型说有此方法，运行时报 undefined | 声明由 `tsc` 生成；发布前 `attw`/`publint` |
| `paths` 只在编译期生效 | tsc 不改写说明符 | 本地/CI 正常，运行时 404 | bundler alias / `imports` / `tsc-alias` |
| 全局增强污染 | `declare global` 修改 `Window`/`ProcessEnv` | 与其它库冲突、类型不可移植 | 只在应用层用；库不发布全局增强 |
| `types` 条件顺序错误 | 条件按 key 顺序匹配 | 类型解析到 JS 或解析失败 | `types` 放最前；`attw` 检查 |
| `bundler` 模式掩盖扩展名问题 | 允许省略扩展名 | 打包器正常，Node 直跑失败 | 库/Node 项目用 `nodenext`；应用可 `bundler` |
| `export =` 遇到 ESM 消费者 | 命名空间包装不可调用 | TS2349 / 默认导入语义错 | 双分支声明；或改 ESM 导出 |
| 双包两份类型 | 条件解析到两份声明 | 「Two different types」 | 单一事实来源；避免名义成员 |
| JSDoc 7.0 收紧 | 旧特例被移除 | 升级后新增错误 | 升级前 `tsc --noEmit`，逐步转 `.ts` |
| `moduleResolution` 与 `module` 不匹配 | 配置校验 | TS5110 | 成对配置；模板统一 |
| `rootDir` 默认变化 | 6.0 起默认 tsconfig 目录 | `dist/src/...` 路径错位 | 显式 `rootDir: "src"` |

**一句话总结代价**：TypeScript 的类型解析是「编译期的一张地图」，运行时是「另一张地图」。声明文件、`exports`、`paths`、`types` 都是让两张地图重合的手段；任何只改一张地图的配置，都会在某个边界上失效。

---

## 12. 高频追问集

**Q1：`declare` 和 `.d.ts` 有什么区别？**
期望答案：`declare` 是**声明修饰符**，表示「运行时存在、编译器不要生成代码」，可以写在 `.ts` 或 `.d.ts` 里；`.d.ts` 是**声明文件**，整个文件只能包含声明（没有实现、不 emit），通常由 `declaration: true` 生成或手写描述 JS 库。二者是「语法」与「文件类型」的关系，不是替代关系。

**Q2：`declare module` 和 `declare global` 分别什么时候用？**
期望答案：`declare module "x"` 在**全局脚本**里是环境模块声明（给无类型库写 shim）；在**模块文件**里是模块增强（给已有模块补字段，不能新增顶层导出）。`declare global` 只能在外部模块里用，给全局作用域（`Window`、`ProcessEnv`）打补丁，配合 `export {}` 把文件变成模块。库不应发布全局增强。

**Q3：`verbatimModuleSyntax` 解决什么问题？**
期望答案：让 tsc **原样保留** import/export，不做导入省略，从而与 Babel/SWC/esbuild 的单文件转译行为一致；代价是类型导入必须显式 `type`，且 ESM 与 CJS 语法不能混用（`import =`/`export =` 只在 CJS 上下文允许）。它取代了 5.0 弃用的 `importsNotUsedAsValues` 与 `preserveValueImports`。

**Q4：`isolatedModules` 为什么需要？它禁用了什么？**
期望答案：Vite/esbuild/SWC 逐文件转译，没有跨文件类型信息；`isolatedModules` 让 tsc 提前拦下依赖全程序信息的语法：ambient const enum 访问（TS2748）、全局脚本 namespace（TS1280）、类型再导出未加 `type`（TS1205）。它**不禁用**非 ambient const enum（会降级为运行时 enum），也不无条件禁用 `export =`（CJS 输出下合法）。它是语法契约，不是类型检查。

**Q5：`@types` 是怎么工作的？**
期望答案：`@types/foo` 是 DefinitelyTyped 发布的类型包。解析 `import "foo"` 时，若 `foo` 无自带声明，TS 回退到 `node_modules/@types/foo`（受 `typeRoots` 影响）。6/7 起 `types` 默认 `[]`，**不再自动加载所有 `@types` 全局声明**，所以 `@types/node` 的 `process`、`Buffer` 以及 `node:` 内置模块声明必须写进 `types`；普通 npm 包的 `import "foo"` 回退不受影响。

**Q6：库怎么发布类型？**
期望答案：`declaration: true` 生成与 JS 同构的 `.d.ts`（可加 `declarationMap`）；`package.json` 用 `exports` 暴露入口，每个条件内 `types` 放最前；双格式分别给 `.d.mts`/`.d.cts`；顶层保留 `main`/`module`/`types` 兜底；发布前跑 `publint` 与 `arethetypeswrong`，必要时用 `rollup-plugin-dts`/`api-extractor` 打包声明。

**Q7：为什么 `exports` 里的 `types` 必须放最前？**
期望答案：条件导出按对象键顺序匹配，先命中先用。Node 忽略 `types`，TS 只认 `types`；如果 `import`/`default` 在前，TS 会先解析到 JS，再靠「同目录同名声明」猜测，双格式/不同扩展名时经常猜错或失败。`types` 放最前对 Node 无影响，对 TS 是唯一可靠顺序。

**Q8：TS 6/7 的 `types: []` 影响什么？**
期望答案：影响**自动加载的全局声明包**。以前所有可见 `@types/*` 自动进程序，`process`、`Buffer`、`describe` 等全局不用配置就能用；现在默认不加载，必须显式 `"types": ["node", ...]`，或用 `["*"]` 恢复 5.9 行为。普通 npm 包的按需回退（`import "foo"` → `@types/foo`）不受影响；但 `node:` 内置模块依赖 `@types/node` 的 ambient module，`types` 不含 `node` 时连 `import "node:fs"` 都会报 TS2591。

**Q9：`import type` 和 `import { type Foo }` 有什么区别？**
期望答案：前者整条语句只能导入类型（TS 3.8），不能混值，也不能用于 `typeof`；后者是 TS 4.5 的 inline 修饰符，允许同一语句里值和类型混用，粒度到说明符。二者在擦除语义上一致，选择取决于是否要同句混用。

**Q10：为什么 `@types` 里 `export =` 的包要用 `import x = require()`？**
期望答案：`export =` 描述的是 `module.exports =`，值可能是「可调用对象 + 命名空间」。用 `import * as` 会得到命名空间包装对象，调用时报 TS2349；`import x = require()` 直接绑定 `module.exports`，保留可调用性与命名空间成员。在 ESM/`verbatimModuleSyntax` 下 `import =` 非法，改用默认导入（`esModuleInterop` 在 6/7 恒为 true）。

**Q11：`paths` 配了，为什么运行时还是 404？**
期望答案：`paths` 只参与类型解析，tsc 不改写 emit 的模块说明符。运行时需要打包器 alias、Node 的 `imports`，或 `tsc-alias` 后处理。排查顺序：看 emit 产物里的说明符是否仍是别名。

**Q12：`.d.ts`、`.d.mts`、`.d.cts` 怎么选？**
期望答案：按实现文件的模块格式选。ESM 实现配 `.d.mts`，CJS 实现配 `.d.cts`，`.d.ts` 跟随最近 `package.json` 的 `type`。双格式包必须在 `import`/`require` 两个条件里分别指向匹配的声明，否则一份声明无法同时正确描述两种格式。

---

## 13. 参考资料

**官方文档**

- TypeScript Handbook · Modules：<https://www.typescriptlang.org/docs/handbook/2/modules.html>
- TypeScript Handbook · Module Resolution Reference：<https://www.typescriptlang.org/docs/handbook/modules/reference.html>（`node16`/`nodenext`/`bundler` 的解析规则、扩展名映射、条件导出）
- TypeScript Handbook · Declaration Files：<https://www.typescriptlang.org/docs/handbook/declaration-files/introduction.html>（`declare module`、`declare global`、UMD、`export =`）
- TypeScript Handbook · Publishing：<https://www.typescriptlang.org/docs/handbook/declaration-files/publishing.html>
- TypeScript Handbook · JSDoc Reference：<https://www.typescriptlang.org/docs/handbook/jsdoc-supported-types.html>
- TSConfig Reference：<https://www.typescriptlang.org/tsconfig>（`module`、`moduleResolution`、`verbatimModuleSyntax`、`isolatedModules`、`types`、`typeRoots`、`skipLibCheck`、`allowImportingTsExtensions`、`rewriteRelativeImportExtensions`、`customConditions`）
- TypeScript 3.8 Release Notes（`import type` / `export type`）：<https://www.typescriptlang.org/docs/handbook/release-notes/typescript-3-8.html>
- TypeScript 4.5 Release Notes（inline `type` 修饰符）：<https://devblogs.microsoft.com/typescript/announcing-typescript-4-5/>
- TypeScript 5.0 Release Notes（`verbatimModuleSyntax`、`export type *`、`bundler`）：<https://devblogs.microsoft.com/typescript/announcing-typescript-5-0/>
- TypeScript 5.4 Release Notes（`module: preserve`）：<https://devblogs.microsoft.com/typescript/announcing-typescript-5-4/>
- TypeScript 5.7 Release Notes（`rewriteRelativeImportExtensions`）：<https://devblogs.microsoft.com/typescript/announcing-typescript-5-7/>
- TypeScript 6.0 / 7.0 发布说明（默认值迁移、`types: []`、`node`/`baseUrl` 的弃用与移除、JSDoc 收紧）：<https://devblogs.microsoft.com/typescript/>（6.0 于 2026-03-23、7.0 于 2026-07-08 发布；本文口径以官方发布说明与 npm `typescript@7.0.2` 实测为准）
- Node.js · Packages（`exports` / 条件导出 / `imports`）：<https://nodejs.org/api/packages.html>
- Node.js · ESM（import attributes、模块判定）：<https://nodejs.org/api/esm.html>
- ECMA-262 ES2025 · Modules：<https://tc39.es/ecma262/2025/multipage/ecmascript-language-scripts-and-modules.html>

**工具与生态**

- DefinitelyTyped：<https://github.com/DefinitelyTyped/DefinitelyTyped>
- Are The Types Wrong：<https://arethetypeswrong.github.io/>；CLI：<https://github.com/arethetypeswrong/arethetypeswrong.github.io>
- publint：<https://publint.dev/>
- API Extractor：<https://api-extractor.com/>
- rollup-plugin-dts：<https://github.com/Swatinem/rollup-plugin-dts>

**编译器锚点（TypeScript 5.x / 6.0，`src/compiler/`）**

- `moduleNameResolver.ts`：`resolveModuleName`、`nodeModuleNameResolver`、`bundlerModuleNameResolver`、条件导出匹配
- `program.ts`：`getSourceFile`、`resolveModuleNames`、`getAutomaticTypeDirectiveNames`（`types` / `typeRoots`）
- `checker.ts`：`getSymbolFlags`、导入绑定的类型/值空间裁剪、`resolveExternalModuleName`
- `declarationEmitter.ts`：`.d.ts` 生成；`transformers/declaration.ts`：声明转换
- `emitter.ts`：`import` 省略与 `verbatimModuleSyntax` 分支
- 7.0 Go 原生实现（Corsa）对应模块未逐行核实，本文只描述语义，不引用 Go 文件路径

**兄弟专题**

- [模块系统：CommonJS 与 ESM](../javascript/modules-commonjs-and-esm.md)（运行时机制：值拷贝 vs live binding、`exports` 条件、dual package hazard）
- [类、装饰器与运行时](classes-decorators-and-runtime.md)（enum/namespace 的运行时形态、装饰器 emit、`isolatedModules` 与装饰器）
- [tsconfig、构建与类型性能](tsconfig-build-and-type-performance.md)（`skipLibCheck`、project references、`--builders`、类型性能）
- [条件、映射与模板字面量类型](conditional-mapped-and-template-types.md)（`typeof import()`、模板字面量类型、类型级模块形状）
- [类型系统基础](type-system-foundations.md)（`interface` vs `type`、声明合并的基础规则）

---

## 14. 附：一页速记

**模块语法**
1. `import type`（3.8）整句只引类型；inline `type`（4.5）可同句混用；`export type *`（5.0）只转发命名类型，不含 default。
2. 类型导入不能当值用，也不能 `typeof`；class/enum/namespace 同时占值/类型空间，按需选导入方式。

**两个开关**
3. `verbatimModuleSyntax`（5.0）：原样保留 import/export，类型必须显式标记；ESM 与 CJS 语法不能混用；取代 `importsNotUsedAsValues`/`preserveValueImports`。
4. `isolatedModules`：单文件可转译契约——ambient const enum（TS2748）、全局脚本 namespace（TS1280）、类型再导出未加 `type`（TS1205）会报错；非 ambient const enum 降级为运行时 enum。

**解析**
5. `module` 管输出格式，`moduleResolution` 管类型解析；TS 7 只接受 `node16`/`nodenext`/`bundler`。
6. `nodenext` 下相对导入写**运行时扩展名**：`./a.js` 指向 `a.ts`；`allowImportingTsExtensions` 需 `noEmit`，`rewriteRelativeImportExtensions`（5.7）负责 emit 改写。
7. `paths` 只影响类型解析，运行时要打包器 alias / Node 的 `imports`；`baseUrl` 6.0 弃用、7.0 移除，paths 相对 tsconfig。
8. `preserve` 是 `module` 的值（5.4），不是 `moduleResolution` 的值；它允许 `import =` 与 ESM 语法共存。

**互操作**
9. `esModuleInterop` 在 6/7 恒 true；`export =` 的包用默认导入或 `import = require`（仅 CJS 输出）；`import * as` 不可调用（TS2349）。
10. 双包 = 两份声明；`node16` 按消费者格式选条件，两份类型互不兼容；解法是单一事实来源或单格式。

**声明**
11. `.d.ts` 只有声明；`declare` 可写在 `.ts`；`declare module` 在脚本里是 shim、在模块里是增强；`declare global` 需 `export {}`。
12. 声明合并：interface/namespace/函数+namespace 可合；type alias 不可合。
13. 三斜线指令基本被 `include`/`types`/`lib` 取代；7.0 起 `no-default-lib` 被忽略，禁用默认库用 `lib: []` 或 `noLib`。

**类型来源**
14. `@types` 是独立的类型包；6/7 起 `types` 默认 `[]`，全局声明必须显式列；`["*"]` 恢复旧行为。
15. `skipLibCheck` 跳过 `.d.ts` 内部检查，快但藏错；库项目 CI 应关一次。
16. 无类型库写 `declare module` shim；资源用通配符声明，必须放全局 `.d.ts`。

**JSDoc**
17. `allowJs` + `checkJs` + `// @ts-check` 渐进迁移；`@typedef`/`@param`/`@returns`/`@template`/`@import`（5.5）。
18. 7.0 收紧：值不能当类型、`@enum` 不再识别、`?` 前缀与 `!` 后缀、Closure 函数语法全部移除。

**发布**
19. `declaration` + `declarationMap`，`.d.ts` 与 JS 同构；6.0 起 `rootDir` 默认 tsconfig 目录，注意路径。
20. `exports` 里 `types` 必须最前；双格式用 `.d.mts`/`.d.cts` 分别匹配；顶层 `main`/`module`/`types` 兜底。
21. 发布前跑 `publint` + `arethetypeswrong`；dts 打包用 `rollup-plugin-dts`/`api-extractor`，注意模块增强语义。

**一句话**
> 类型解析与运行时解析是两张地图：`verbatimModuleSyntax` 让擦除可预测，`isolatedModules` 让单文件转译可成立，`exports.types` 让两张地图在发布边界上重合——三者合起来，才叫「类型能到消费者手里」。

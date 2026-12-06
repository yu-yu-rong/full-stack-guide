# TypeScript 常见面试题总结

> 一句话概括：TypeScript 面试考的不是背类型语法，而是你能不能讲清「类型只存在于编译期」这条边界——类型系统如何判断兼容、如何从值反推类型、擦除之后运行时还剩下什么，以及工程上怎么在边界处把安全补回来。

预计阅读时间：大约 105 分钟

> 版本基线：本文以 **TypeScript 7.0.2**（2026-07-08 GA 的 Go 原生编译器）为基线，**TypeScript 6.0**（2026-03-23，最后一个 JS 实现版本）作迁移对照；5.x 行为只在解释历史差异时出现，并标注 `TS x.y` 引入版本。TS 没有 ECMAScript 那样的正式语言规范，机制锚点用官方 Handbook / Release Notes 与 `lib.*.d.ts`；7.0 的 Go 实现只描述模块职责，不引用具体 Go 文件路径。

本文按面试真实提问顺序组织：基础认知 → 类型关系 → 收窄 → 泛型 → 类型级编程 → 类与装饰器 → 模块与发布 → 工程化 → 运行时边界 → React → 版本演进 → 快问快答。每节给**一句话结论 + 展开要点 + 追问方向**，机制深挖交给对应专题，避免在同一篇里复述源码细节。

---

## 0. 怎么用这篇文档

### 0.1 答题四段式

面试官问「`any` 和 `unknown` 有什么区别」，答「`unknown` 更安全」只能拿到 30 分。用四段式：

| 层次 | 内容 | 作用 |
| --- | --- | --- |
| ① 结论 | 一句话给出判断 | 让面试官知道你有整体认知 |
| ② 机制 | 关键规则，2~4 个点 | 证明不是背的 |
| ③ 边界 | 什么时候不成立 / 代价是什么 | **区分中级和高级的分水岭** |
| ④ 实践 | 项目里怎么用、踩过什么坑 | 把知识变成经验 |

> **结论**：`any` 关闭类型检查，`unknown` 保留检查——前者是逃生舱，后者是安全顶类型。
>
> **机制**：所有类型都能赋给 `any` 和 `unknown`；区别在反方向——`any` 能赋给任何类型（`never` 除外），并且让后续表达式继续是 `any`；`unknown` 只能赋给 `any` / `unknown`，访问属性、调用、`new` 之前必须先收窄。
>
> **边界**：`unknown` 不是自动安全——`typeof` / `instanceof` 只能判 JS 能判的形状，对象字段仍要逐层校验；显式 `any` 在 `noImplicitAny` 下依然合法，禁 `any` 要靠 lint 规则而不是编译器。
>
> **实践**：外部输入（`JSON.parse`、`fetch().json()`、`process.env`、`catch` 变量）统一先落 `unknown`，在边界用 zod 解析成具体类型；确实要接无类型库时，把 `any` 关进一个适配函数并写注释，不让它扩散到业务层。

### 0.2 面试官的四个考察层次

| 层次 | 典型问法 | 期望 |
| --- | --- | --- |
| 会不会用 | `interface` 和 `type` 选哪个、泛型怎么写、React props 怎么标 | 熟悉日常类型语法与工具类型 |
| 懂不懂原理 | 为什么 `as const` 能保留字面量、条件类型为什么分布式、结构化类型下 `private` 为什么变成名义 | 能讲清可赋值性、推断与控制流分析 |
| 能不能扛事 | 全仓 `strict` 怎么迁、类型检查 4 分钟怎么降到 1 分钟、线上 JSON 契约错配怎么兜底 | 有迁移路径、性能排查手段和边界方案 |
| 有没有判断力 | 该不该现在上 7.0、enum 还是 `as const` 对象、类型体操写到什么程度、zod 放边界还是全链路 | 能说「不该 / 还不能」的具体理由 |

### 0.3 阅读路线

| 读者 | 建议章节 |
| --- | --- |
| 初级（1 年内） | 1、2.3~2.6、3.3、6.2、10.1、12 快问快答 |
| 中级（1~3 年） | 2.1~2.2、3.1~3.4、4、5.1~5.5、7.1~7.2、9.1~9.2、10 |
| 高级（3 年+） | 5.6、6.4~6.5、7.3~7.5、8、9.3~9.5、11.2~11.4 |
| 选型/架构 | 2.3、6.2、7.5、8.2、9.3、11 全章、13.1，重点看每节的「边界」段落 |

### 0.4 本主题文档与目录

本主题按「一份总结 + 若干专题」组织，本文给结论与展开要点，机制深挖见下表：

| 文档 | 内容 |
| --- | --- |
| [类型系统基础](type-system-foundations.md) | 结构化类型、可赋值性与型变、interface vs type、any/unknown/never、断言与 satisfies |
| [联合、收窄与控制流](union-narrowing-and-flow.md) | 联合/交叉、收窄机制、判别联合、类型谓词与断言函数、穷尽检查 |
| [泛型与推断](generics-and-inference.md) | 泛型约束与默认值、推断来源、const 类型参数、重载与 this 类型 |
| [条件、映射与模板字面量类型](conditional-mapped-and-template-types.md) | 条件类型与 infer、分布式条件、映射类型与键重映射、模板字面量类型、递归 |
| [工具类型与类型模式](utility-types-and-type-patterns.md) | 内置工具类型实现、品牌类型、类型安全 builder、类型测试 |
| [类、装饰器与运行时](classes-decorators-and-runtime.md) | 类与修饰符、private vs #、enum/namespace 运行时、类型擦除、两种装饰器 |
| [模块、声明与发布](modules-declarations-and-publishing.md) | ESM/CJS 类型互操作、isolatedModules/verbatimModuleSyntax、.d.ts、@types、声明发布 |
| [tsconfig、构建与类型性能](tsconfig-build-and-type-performance.md) | tsconfig 选项、编译管线、tsc vs 转译器、增量与 project references、类型性能排障 |
| [运行时边界与校验](runtime-boundary-and-validation.md) | 类型擦除的边界、zod 等运行时校验、API 契约与代码生成、错误建模 |
| [React 与 TypeScript](react-and-typescript.md) | 组件 props、泛型组件、事件与 hooks 类型、ref 与 React 19 类型 |
| [TypeScript 7 原生编译器与迁移](typescript-7-native-and-migration.md) | 5.x 特性回顾、6.0 默认值与弃用、7.0 Go 原生编译器、生态限制与迁移 |
| [interview-high-frequency.md](interview-high-frequency.md) | 高频面试题速记（80% 场景版）：只收约 80% 面试场景的高频题，面试前 15 分钟速览 |

### 0.5 本文目录

1. 基础认知与版本基线
2. 类型系统与类型关系
3. 联合、交叉、收窄与控制流
4. 泛型与推断
5. 类型级编程与工具类型
6. 类、装饰器与运行时产物
7. 模块、声明文件与库发布
8. 工程化与类型性能
9. 运行时边界与类型安全
10. React 与 TypeScript
11. 版本演进
12. 快问快答 40 题
13. 面试答题模板与反问
14. 参考资料

---

## 1. 基础认知与版本基线

### 1.1 TypeScript 是什么

**结论**：TypeScript 是 JavaScript 的超集——在 JS 语法上增加类型标注、类型声明和类型级运算，由编译器在**编译期**检查；检查完把类型全部擦掉，产物仍是 JS。

| 层 | 由谁负责 | 产物 / 时机 |
| --- | --- | --- |
| 语法 | `tsc` 或转译器解析 | AST，类型语法在此被识别 |
| 类型检查 | `tsc`、IDE 语言服务、CI | 只有诊断信息，不产出代码 |
| 类型擦除 + 语法降级 | `tsc` / babel / swc / esbuild | `.js` 文件 |
| 运行时 | V8 / Node / 浏览器 | 只见 JS，不知道类型存在 |

所以「TS 是强类型语言」这个说法要加限定：它是**编译期强类型**，运行时和 JS 完全一样。`let n: number = 'x'` 在编译期报错，但编译产物里没有任何一行代码会检查 `n`。

### 1.2 编译期检查与类型擦除

**结论**：类型检查和代码生成是两条独立流水线。`tsc` 读 `.ts` 产出**诊断**，转译器产出 `.js`；类型信息在生成阶段被完全擦除，不会进入运行时。

```mermaid
flowchart LR
    A[".ts / .tsx 源码"] --> B["类型检查<br/>tsc / IDE / CI"]
    A --> C["类型擦除 + 语法降级<br/>tsc / babel / swc / esbuild"]
    C --> D[".js 产物"]
    D --> E["运行时<br/>V8 / Node / 浏览器"]
    B -.->|"类型信息止步于此"| F["编译期边界"]
```

三个直接推论：

- **不能对类型做运行时判断**：没有 `instanceof SomeInterface`，也没有「反射拿到泛型实参」这回事（除非自己把类型信息作为真实字段/参数传进去）。
- **不能依赖类型做分支**：判别联合能工作，是因为 `kind` 是真实存在的字段，不是类型本身在运行时起了作用。
- **跨进程边界的类型不可信**：HTTP、JSON、`process.env`、`localStorage` 进来的都是「编译期声称的形状」，编译器无从验证。

### 1.3 会生成运行时代码的少数语法

**结论**：绝大多数类型语法是「可擦除」的，但 enum、带值的 namespace、构造器参数属性、装饰器会生成真实代码——这是理解 `isolatedModules`、`erasableSyntaxOnly`、Node type stripping 的共同前提。

| 语法 | 产物 | 说明 |
| --- | --- | --- |
| `enum` | 运行时对象 | 数字枚举还带反向映射 |
| `const enum` | 常量内联 | 需要看到声明；隔离转译下保留对象、不内联 |
| 带值的 `namespace` | IIFE 对象 | 纯 `declare namespace` 不产出 |
| 构造器参数属性 | 赋值语句 | `constructor(private x: number)` |
| 装饰器 | helper 调用 | legacy 与标准装饰器都会生成 helper |
| `import x = require()` | `require` 调用 | 非 ESM 语法，在纯 ESM 下不可用 |

边界：这些语法让「单文件转译」与「全量类型检查」产生分歧。`erasableSyntaxOnly`（5.8）把项目限制在可擦除子集，Node 的 type stripping 也只支持这个子集——**能跑不等于能检查**，CI 仍要 `tsc --noEmit`。

### 1.4 与 JavaScript 的关系：能保证什么、不能保证什么

**结论**：TS 是**开发期的契约检查器**，不是运行时守卫，也不是数据校验器。

| 能保证 | 不能保证 |
| --- | --- |
| 属性名拼错、参数个数/类型不符、null 未判断、联合未穷尽 | 网络响应的真实形状、JSON 字段、环境变量、用户输入 |
| 重构改签名时找全调用点 | 运行时类型判断（类型已擦除） |
| 库 API 的静态契约、IDE 补全与跳转 | 业务不变量、数据合法性、鉴权与安全 |
| 编译期发现大部分「低级错误」 | 第三方库类型声明是否与实现一致 |

**追问：那 TS 到底提升了多少安全性？**
提升的是「代码内部一致性」：调用方与被调方、生产者与消费者在同一编译单元里对得上。**跨边界的一致性必须靠运行时校验或代码生成**（第 9 章）。把 TS 当安全网、不当保险箱，是这道题的及格线。

### 1.5 2026 年的版本基线

**结论**：2026 年 TS 完成了一次「换发动机」：6.0 是最后一个 JS 实现版本并改了一批默认值，7.0 把编译器与语言服务移植到 Go，典型全量构建快 8~12 倍。

| 版本 | 时间 | 定位 |
| --- | --- | --- |
| 4.9~5.x | 2022~2025 | `satisfies`、const 类型参数、标准装饰器、`using` 等特性积累期 |
| **6.0** | **2026-03-23** | 最后一个 JS 代码库版本 + 迁移桥；`strict`、`types`、`module` 等默认值大改 |
| **7.0（7.0.2）** | **2026-07-08 GA** | Go 原生编译器（代号 Corsa，预览二进制 `tsgo`）；语言服务改 LSP；不提供 compiler API |

```bash
npm view typescript version   # 7.0.2
npm view typescript dist-tags # latest: 7.0.2, beta: 7.1.0-beta
```

**追问：为什么面试突然爱问版本？**
因为 6.0/7.0 的默认值变化会**静默改变项目行为**（`types: []` 后 `@types/node` 不再自动加载；`target: es5` 在 6.0 弃用（TS5107）、7.0 移除（TS5108，报错）），而 7.0 的无 API 会打断一整条工具链。能说清「哪些变化影响我、迁移分几步」，比背特性列表值钱。

---

## 2. 类型系统与类型关系

### 2.1 结构化类型与字面量类型

**结论**：TS 的类型兼容是**结构化**的——只看成员形状，不看类型名字；两个类型只要成员兼容就能互相赋值，与是否 `implements` 无关。

```ts
interface Point { x: number; y: number }

const p = { x: 1, y: 2, z: 3 };
const q: Point = p;                       // OK：结构兼容，多余属性不管

// @ts-expect-error 新鲜对象字面量触发多余属性检查
const r: Point = { x: 1, y: 2, z: 3 };
```

「多余属性检查」（excess property check）只对**新鲜的对象字面量**生效：先赋给变量再传就不报了。这是「结构化 + 防手滑」的折中，不是精确性。

字面量类型是「值的类型」。`let` 和可变对象属性会把字面量**拓宽**成基础类型，`const` 只固定绑定、不固定对象内部：

```ts
let a = 'ok';                       // string（拓宽）
const b = 'ok';                     // 'ok'
const c = { kind: 'ok' };           // { kind: string }（属性被拓宽）
const d = { kind: 'ok' } as const;  // { readonly kind: 'ok' }
```

边界：`{}` 接受任何非 `null`/`undefined` 的值，`object` 只排除原始值，别把 `{}` 当「空对象」用：

| 类型 | 接受 | 拒绝 |
| --- | --- | --- |
| `{}` | 数字、字符串、对象、数组、函数 | `null`、`undefined` |
| `object` | 对象、数组、函数 | 所有原始值 |
| `unknown` | 一切 | 无 |

**追问：结构化类型有什么代价？**
同名不同义的形状会被判为兼容（两个 `{ id: string }` 可以互换），需要区分时用品牌类型（branded type）或 `#` 私有字段把类型变成名义的（2.2、6.1）。

### 2.2 可赋值性与型变

**结论**：TS 的对象属性与数组按**协变**检查——不健全：`Dog[]` 能赋给 `Animal[]`，一写入就破；函数参数在 `strictFunctionTypes` 下**逆变**，方法声明仍**双变**；`in`/`out` 标注不是注释，编译器会校验，且会实际影响可赋值性。

```ts
type Animal = { name: string };
type Dog = Animal & { bark(): void };

let handleAnimal: (a: Animal) => void = () => {};
const handleDog: (d: Dog) => void = handleAnimal; // OK：参数逆变，宽参数可服务窄场景

const dogs: Dog[] = [];
const animals: Animal[] = dogs;                   // OK：数组协变，但不安全
animals.push({ name: 'cat' });                    // dogs 里混进了没有 bark 的对象
```

| 位置 | 规则 | 开关 | 备注 |
| --- | --- | --- | --- |
| 对象属性 | 协变（不健全） | 无 | 属性可写，写入即破坏假设 |
| 数组元素 | 协变（不健全） | 无 | `Dog[]` 可赋给 `Animal[]`，写入即破 |
| 函数返回值 | 协变 | 无 | — |
| 函数参数 | **逆变** | `strictFunctionTypes`（`strict` 内含） | 方法声明例外，仍双变 |
| 泛型参数 | 由使用位置推断 | `in` / `out` 标注（4.7） | 标注会被校验；`in out` 会阻止原本可通过的协变赋值 |

边界：`readonly T[]` / `Readonly<T>` 只能堵住「通过别名写入」，堵不住原本就持有可变引用的那一方；型变标注不是纯提示——写反了会报错，标成 invariant（`in out`）会实际阻止赋值，例如 `type P<in out T> = () => T` 时，`P<'dog'>` 不能赋给 `P<string>`。

**追问：为什么方法参数是双变的？**
为了兼容大量既有代码（尤其是 DOM 与回调风格 API）。`strictFunctionTypes` 只对「函数类型字面量」严格，方法语法保持宽松——所以把方法改写成属性箭头函数，检查会变严，这是升级 `strict` 时常见的破窗点。

### 2.3 interface vs type

**结论**：两者 90% 场景可互换；`interface` 胜在**可声明合并、可被扩展**，`type` 胜在**能表达联合、映射、条件、元组**。选择标准是「这个类型会不会被别人扩展」，不是性能玄学。

| 维度 | `interface` | `type` |
| --- | --- | --- |
| 扩展方式 | `extends` 多个 | `&` 交叉 |
| 声明合并 | **支持**（同名自动合并） | 不支持，重名报错 |
| 表达联合/元组 | 不能直接定义 | 可以 |
| 映射/条件/模板字面量 | 不能 | 可以 |
| `class implements` | 可以 | 可以（对象形状） |
| 错误信息 | 通常保留名字，更易读 | 复杂别名可能被展开 |
| 递归 | 支持 | 支持（对象/数组/tuple 形式） |

```ts
interface User { id: string }
interface User { name: string }   // 合并：{ id: string; name: string }

type Id = string | number;        // type 才能直接定义联合
type Keys = keyof User;           // 'id' | 'name'
```

工程判断：

- 对外暴露的对象契约、需要被消费方 augmentation 的（如 `Window`、第三方模块）→ `interface`。
- 联合、映射、条件、函数重载集合、需要 `Omit`/`Pick` 组合的 → `type`。
- **同一仓库统一一种默认风格**比争论「哪个更快」更有价值；类型别名的「性能」差异只在极端嵌套时可见。

**追问：声明合并有什么用？**
扩展第三方类型（`declare module 'express' { interface Request { user?: User } }`）、给全局对象加字段、插件系统注册表。`type` 做不到，这是选 `interface` 的唯一硬理由。

### 2.4 any / unknown / never / void

**结论**：四个类型对应四种「边界语义」：`any` 是关闭检查的逃逸，`unknown` 是安全的顶类型，`never` 是表示「不可能有值」的底类型，`void` 是「返回值被忽略」的占位。

| 类型 | 角色 | 赋值方向 | 典型用途 | 坑 |
| --- | --- | --- | --- | --- |
| `any` | 双向逃逸 | 与任何类型互赋（`never` 除外） | 迁移旧代码、无类型库适配 | 会传播：`any` 上做任何操作都不报错 |
| `unknown` | 顶类型 | 任意 → `unknown`；`unknown` → 仅 `unknown` / `any` | 外部输入、`catch` 变量 | 不收窄就不能用 |
| `never` | 底类型 | `never` → 任意；除 `never` 自身外，任何类型都不能赋给它 | 穷尽检查、过滤联合、不返回的函数 | 函数返回 `never` 表示 throw 或死循环 |
| `void` | 返回占位 | 特殊：`() => void` 接受返回任意值的函数 | 回调签名 | 与 `undefined` 不是一回事；`void` 不能赋给 `undefined` |

```ts
const data: any = JSON.parse('{}');
const n: number = data.count;        // 编译通过，运行时是 undefined

function fail(msg: string): never { throw new Error(msg); }

type T = string | number | null;
type NonNull = T extends null ? never : T; // string | number
```

`void` 的关键在函数赋值方向：

```ts
type Callback = () => void;
const f: Callback = () => 42;        // OK：返回值被忽略
```

这让「传一个返回值的函数给回调」合法，也是 `Array.prototype.forEach` 能接收任意返回值回调的原因。反过来不成立：`void` 类型的值不能赋给 `undefined`。

**追问：`any` 和 `unknown` 都能接住一切，为什么还留着 `any`？**
迁移与互操作。JS 代码迁 TS 时先 `any` 跑通、再逐步收紧；无类型第三方库需要适配层。正确姿势是**把 `any` 困在边界**，而不是让它在业务代码里流通。

### 2.5 断言、非空断言与 satisfies

**结论**：`as` 是「我保证这是 T」，编译器只在有重叠时放行；`!` 是「我保证不是 null/undefined」，不生成任何检查；`satisfies`（4.9）是「检查它符合 T，但保留它自己的窄类型」——三者的区别就是「改类型 / 删空值 / 只校验」。

```ts
type Colors = 'red' | 'green' | 'blue';
const palette = {
  red: [255, 0, 0],
  green: '#00ff00',
  blue: [0, 0, 255],
} satisfies Record<Colors, string | [number, number, number]>;

palette.green.toUpperCase();  // OK：仍是 string，不是 string | number[]
```

对比三种写法（表中 `ColorValue` 代指颜色值类型）：

| 写法 | 类型结果 | 校验 | 风险 |
| --- | --- | --- | --- |
| `const p: Record<Colors, ColorValue> = {...}` | 宽类型 `ColorValue` | 有 | 丢掉具体字面量信息 |
| `const p = {...} as Record<Colors, ColorValue>` | 宽类型 | **无**（只要求重叠） | 写错键也不报 |
| `const p = {...} satisfies Record<Colors, ColorValue>` | 保留窄类型 | 有 | 无（4.9+） |

`as` 的边界：不接受「毫无重叠」的断言，需要 `as unknown as T` 双跳——这本身就是代码坏味道的信号。`as const` 是把字面量收窄为只读字面量类型，常用于配置表与路由表。

**追问：`satisfies` 能替代类型注解吗？**
不能。注解会把变量类型变宽，`satisfies` 只校验、不改变类型推断；需要「对外宽、对内窄」时，可以 `satisfies` 后用窄类型导出，或用注解在模块边界收口。

### 2.6 strict 家族

**结论**：`strict` 是 **9 个开关**的合集（5.6 起包含 `strictBuiltinIteratorReturn`），6.0 起默认 `true`；但**最严格**还差几项，它们不在 `strict` 里，需要单独打开。

| 选项 | 作用 | 在 `strict` 内 |
| --- | --- | --- |
| `noImplicitAny` | 禁止隐式 `any` | ✓ |
| `strictNullChecks` | `null`/`undefined` 不再属于所有类型 | ✓ |
| `strictFunctionTypes` | 函数参数逆变检查 | ✓ |
| `strictBindCallApply` | `call`/`apply`/`bind` 参数检查 | ✓ |
| `strictPropertyInitialization` | 类字段必须初始化 | ✓ |
| `noImplicitThis` | `this` 隐式 `any` 报错 | ✓ |
| `alwaysStrict` | 输出 `"use strict"`（6.0 起不能关） | ✓ |
| `useUnknownInCatchVariables` | `catch` 变量为 `unknown`（4.4） | ✓ |
| `strictBuiltinIteratorReturn` | 内建迭代器 `value` 为 `T \| undefined`（5.6 起） | ✓ |
| `noUncheckedIndexedAccess` | 索引访问结果加 `undefined` | ✗ |
| `exactOptionalPropertyTypes` | `?:` 不接受显式 `undefined` | ✗ |
| `noImplicitOverride` | 覆写必须写 `override` | ✗ |
| `noPropertyAccessFromIndexSignature` | 索引签名只能用 `[]` 访问 | ✗ |
| `noFallthroughCasesInSwitch` | `switch` 贯穿报错 | ✗ |

**追问：「我们开了 strict」等于最严格吗？**
不等于。比如 `strictBuiltinIteratorReturn`（5.6 起随 `strict` 开启）会让 7.0 默认 strict 下的 `[1].values().next().value` 推断为 `number | undefined`，而不是 `number`。而 `noUncheckedIndexedAccess` 和 `exactOptionalPropertyTypes` 仍不在 `strict` 里，会带来大量真实修复（数组越界、可选字段显式 undefined），多数团队是分阶段开的。面试里主动说「我们 strict 全开，另外补了 noUncheckedIndexedAccess」，可信度立刻不一样。

---

## 3. 联合、交叉、收窄与控制流

### 3.1 联合与交叉

**结论**：联合是「或」，交叉是「且」；交叉对象会合并成员，冲突的字面量属性会变成 `never`；联合上只能访问所有成员共有的属性，想访问差异属性必须先收窄。

```ts
type A = { a: string };
type B = { b: number };

type C = A & B;                       // { a: string; b: number }
type D = A | B;                       // 访问 d.a 报错
type Impossible = { kind: 'a' } & { kind: 'b' }; // kind: never
```

边界：交叉不是「取交集后更窄」的数学运算，而是「同时满足」；对联合做交叉会分配到每个成员（`(A | B) & C` = `(A & C) | (B & C)`），这是很多人写工具类型时「类型突然爆炸」的原因。

### 3.2 收窄机制全表

**结论**：TS 的控制流分析会根据运行时检查逐步缩小类型；收窄对**绑定**有效，但进入闭包、属性访问和后续赋值会受保守规则限制——不是「进回调就全失效」。

| 手段 | 例子 | 失效 / 边界 |
| --- | --- | --- |
| `typeof` | `typeof v === 'string'` | 只区分 JS 类型；`null` 是 `'object'` |
| `instanceof` | `v instanceof Date` | 跨 realm 失效；接口无法 `instanceof` |
| `in` | `'x' in v` | 只判属性存在，不判类型 |
| 字面量 / 判别属性 | `v.kind === 'circle'` | tag 必须每个成员都有 |
| 真值判断 | `if (v)` | `0`、`''`、`false` 会被排除 |
| `Array.isArray` | `Array.isArray(v)` | 只认数组 |
| 自定义谓词 | `isUser(v)` | 实现可以「撒谎」，编译器不验证 |
| 断言函数 | `assertUser(v)` | 目标变量必须有显式类型标注 |
| 赋值 / `return` | `v = makeUser()` | 重新赋值会重置之前的收窄 |
| 别名条件（4.4） | `const ok = v !== null; if (ok)` | 要求别名是 `const` |

```ts
function format(v: string | number | null) {
  if (v == null) return '';
  if (typeof v === 'number') return v.toFixed(2);
  return v.trim();               // 此处 v: string
}
```

**追问：回调里的收窄到底保不保留？**

取决于被捕获的是「绑定」还是「属性」：

```ts
declare function readInput(): string | null;
function load() {
  const input = readInput();
  if (input === null) return;
  setTimeout(() => input.toUpperCase());   // OK：const 绑定，闭包保留收窄
}

type Box = { value: string | null };
function watch(box: Box) {
  if (box.value === null) return;
  // @ts-expect-error 属性收窄不进入闭包
  setTimeout(() => box.value.toUpperCase());
}
```

规则（7.0.2 / 5.9.3 实测一致）：

- 闭包内，`const` 或收窄后**从未再赋值**的绑定保留收窄；5.4 起引入该行为，更早版本会丢。
- **属性访问不保留**：回调执行时对象可能已被改，编译器不会把 `box.value` 的收窄带进闭包。
- **收窄点之后对变量再赋值**会让收窄失效，按新赋值的类型重新分析。
- 普通函数调用与 getter 读取**不会**重置已有属性收窄——不要把它们当成「收窄一定失效」的理由。

实践：跨回调时把需要的值先拷进 `const cur = box.value`。机制细节见 [联合、收窄与控制流](union-narrowing-and-flow.md#6-控制流分析cfa)。

### 3.3 判别联合与穷尽检查

**结论**：用一个所有成员都有的字面量字段（discriminant）区分联合成员，`switch` 后每个分支自动收窄；`default` 里把值赋给 `never`，新增成员而忘记处理时编译期就会报错。

```ts
type Shape =
  | { kind: 'circle'; r: number }
  | { kind: 'square'; side: number };

function area(s: Shape): number {
  switch (s.kind) {
    case 'circle': return Math.PI * s.r ** 2;
    case 'square': return s.side ** 2;
    default: {
      const _exhaustive: never = s;
      return _exhaustive;
    }
  }
}
```

边界：

- tag 不能是可选的（`kind?: 'circle'` 会让收窄失效），也不能是宽类型 `string`。
- 判别字段不必叫 `kind`，但必须每个成员都有且类型互不重叠。
- 穷尽检查依赖 `never` 是底类型；如果函数标注返回 `number`，`default` 里返回 `_exhaustive` 也合法，因为 `never` 可赋给 `number`。

**追问：穷尽检查只能写在 `switch` 里吗？**
不是。`if/else` 的最后一个 `else` 里写 `const _never: never = s` 同样生效；关键是「所有分支都被处理」，`switch` 只是最自然的组织方式。

### 3.4 类型谓词与断言函数

**结论**：类型谓词 `v is T` 让一个返回 `boolean` 的函数参与控制流收窄；断言函数 `asserts v is T` 让「不通过就抛错」的函数在其后收窄。两者都是**开发者声明**，编译器不检查实现是否真的验证了。

```ts
function isString(v: unknown): v is string {
  return typeof v === 'string';
}

function assertDefined<T>(v: T | null | undefined): asserts v is T {
  if (v == null) throw new Error('unexpected nullish');
}

declare const input: string | null;
assertDefined(input);
input.toUpperCase();             // OK
```

边界：

- 谓词函数返回 `true` 但实现没检查，编译器照单全收——**谓词是契约，不是证明**。
- 断言函数要求调用处的目标变量有**显式类型标注**（`const input: string | null`），否则无法参与收窄。
- 5.5 起，简单函数（单个 `return typeof ...` 等）可以**推断出**类型谓词，不必手写；复杂逻辑仍要显式标注。

---

## 4. 泛型与推断

### 4.1 约束与默认值

**结论**：`extends` 给类型参数一个上界，保证函数体里能安全使用某些成员；`= Default` 给推断失败时的兜底。约束是「至少具备这些能力」，不是「就是某个类型」。

```ts
type Entity = { id: string };

function indexById<T extends Entity>(items: T[]): Map<string, T> {
  return new Map(items.map((it) => [it.id, it]));
}

type ApiResponse<T extends Entity = Entity> = { data: T };
```

边界：约束越宽，函数体能做的事越少；约束越窄，调用方越难满足。公共库的泛型约束应该只包含**实现真正用到的成员**，不要把整个业务实体塞进约束。

### 4.2 推断从哪里来

**结论**：推断来源按优先级大致是：实参、返回值上下文、默认值、约束；多个候选会取「最佳公共类型」，推断不出来就回退到约束或 `unknown`。

```ts
function first<T>(arr: T[]): T | undefined {
  return arr[0];
}
const x = first([1, 2, 3]);        // number | undefined

const el = document.querySelector('#app'); // Element | null（来自 lib.dom 的重载）
```

`NoInfer<T>`（5.4）用于「这个位置不参与推断」：

```ts
declare function createFSM<T extends string>(config: {
  initial: NoInfer<T>;
  states: T[];
}): T;

createFSM({ initial: 'idle', states: ['idle', 'running'] }); // T = 'idle' | 'running'
```

没有 `NoInfer` 时，`initial` 也会贡献候选，可能把 `T` 推成 `'idle'`，导致 `states` 里其他值报错。5.4 之前的写法是 `[T][T extends any ? 0 : never]` 这类体操，可读性差得多。

### 4.3 const 类型参数（5.0）

**结论**：`<const T>` 让调用处的字面量与对象/数组保持最窄的只读类型，等价于让调用方在每个实参上写 `as const`，但由签名统一施加。

```ts
function tuple<const T extends readonly unknown[]>(...args: T): T {
  return args;
}

const t = tuple('a', 1);      // readonly ["a", 1]
```

对比：不加 `const` 时推断为 `(string | number)[]`，丢掉了位置与字面量信息。这个特性让「配置对象 → 字面量类型」的库 API 不需要调用方到处写 `as const`。

边界：`readonly` 只来自 `readonly` 约束（如本节的 `readonly unknown[]`）或调用方 `as const`；约束写成可变数组时，5.3 起推断可变元组，5.0~5.2 会回退（升级时留意元组是否带 `readonly`）。它只影响推断，不改变运行时；函数体需要可变数组时自己拷贝。

### 4.4 重载

**结论**：重载签名对外可见，实现签名对外不可见；调用时按声明顺序取第一个匹配的签名。它适合「返回类型随输入变化」的场景，不适合单纯放宽参数。

```ts
function parse(input: string): object;
function parse(input: object): string;
function parse(input: string | object): string | object {
  return typeof input === 'string' ? JSON.parse(input) : JSON.stringify(input);
}

parse('{}');        // object
parse({ a: 1 });    // string
// @ts-expect-error 实现签名不对外暴露
parse(1);
```

边界：

- 重载顺序影响结果，宽泛的签名放前面会「吃掉」后面的。
- 实现签名必须兼容所有重载，但实现签名本身不参与调用检查——容易写出「对外很严、对内很松」的假安全。
- 能用「泛型 + 条件类型」表达时优先用它；重载多了可读性会崩。
- 箭头函数不能直接写重载，需要用对象类型或 `interface` 的 call signature。

**追问：重载和「泛型 + 条件类型」怎么选？**
返回类型与参数「一一对应」时优先条件类型（一个签名、可推断、报错集中）；参数形状完全不同、或想给每个签名写独立文档时用重载。

### 4.5 this 类型

**结论**：`this` 可以作为「伪参数」标注在函数第一位，用来约束调用上下文；类里的 `this` 返回类型是**多态 this**，子类链式调用会保留子类类型。

```ts
class QueryBuilder {
  private parts: string[] = [];
  where(clause: string): this {
    this.parts.push(clause);
    return this;
  }
  build(): string {
    return this.parts.join(' AND ');
  }
}

class SubQuery extends QueryBuilder {
  limit(n: number): this {
    return this;
  }
}

new SubQuery().where('a = 1').limit(10).build(); // 链式调用不丢子类类型
```

`this` 参数在编译后会被擦除，不影响运行时；它也常用于类型守卫：`isPositive(this: number): this is number` 这类写法在工具函数里偶见。

---

## 5. 类型级编程与工具类型

### 5.1 keyof / typeof / 索引访问

**结论**：`keyof T` 取键的联合，`typeof v` 在类型位置取值的类型，`T[K]` 取索引访问的类型——三者组合是「从运行时值反推类型」的基本工具。

```ts
const config = { host: 'localhost', port: 5432 };

type Config = typeof config;     // { host: string; port: number }
type Key = keyof Config;         // 'host' | 'port'
type Port = Config['port'];      // number
```

边界：`keyof` 对**手写索引签名** `{ [k: string]: T }` 返回 `string | number`，对**映射类型** `{ [K in string]: T }` 只返回 `string`——两者别混；`typeof` 只能用在有值的标识符上，不能对类型用；`T[K]` 的 `K` 必须是 `keyof T` 的子集（除非 `T` 有索引签名）。

### 5.2 条件类型与 infer

**结论**：`T extends U ? X : Y` 在类型层做分支；`infer` 在 `extends` 模式里声明「待推断的占位」；当 `T` 是**裸类型参数**且传入联合时，条件类型会**分布式**展开。

```ts
type Unwrap<T> = T extends Promise<infer U> ? U : T;
type A = Unwrap<Promise<string>>;                    // string

type Elems<T> = T extends readonly (infer E)[] ? E : never;
type B = Elems<readonly [1, 2, 3]>;                  // 1 | 2 | 3

type Dist<T> = T extends any ? T[] : never;
type C = Dist<'a' | 'b'>;                            // 'a'[] | 'b'[]

type NoDist<T> = [T] extends [any] ? T[] : never;
type D = NoDist<'a' | 'b'>;                          // ('a' | 'b')[]
```

边界：分布式只发生在「裸」类型参数上，`[T] extends [U]` 或 `T & {}` 会阻止分配；`infer` 同一位置出现多个候选时，**协变位置取并集、逆变位置取交集**；递归条件类型有深度上限，写深了会报 `Type instantiation is excessively deep`。

**追问：`T extends any` 为什么也会分发？**
分发只由**裸类型参数**触发，与右侧是不是 `any` 无关：`T extends any` 只是一个恒真条件，`T extends unknown` 同样会逐成员求值。`[T] extends [U]` 把 `T` 包进元组，`T` 不再是裸参数，分发才被关闭——`Exclude` / `Extract` 能逐个过滤联合，靠的也是裸参数。

### 5.3 映射类型与键重映射

**结论**：`{ [K in keyof T]: ... }` 遍历键生成新对象类型；`as` 子句（4.1）可以重命名键，返回 `never` 则删除该键；`+?`/`-?`、`+readonly`/`-readonly` 控制修饰符。

```ts
type Getters<T> = {
  [K in keyof T as `get${Capitalize<string & K>}`]: () => T[K];
};

type PickByValue<T, V> = {
  [K in keyof T as T[K] extends V ? K : never]: T[K];
};

type User = { id: string; name: string; age: number };
type StringFields = PickByValue<User, string>; // { id: string; name: string }
```

`string & K` 是因为 `K` 可能是 `string | number | symbol`，而 `Capitalize` 只接受 `string`。

边界：映射的源是 `keyof T` 时（同态，包括带 `as` 的键重映射），可选性和 `readonly` 会保留；源是任意键集合时不保留。键重映射产生的新键如果重复，值类型会**合并为联合**，且不会报错：`{ [K in 'a' | 'b' as 'x']: K }` 的 `x` 是 `'a' | 'b'`。

### 5.4 模板字面量类型

**结论**：模板字面量类型把字符串拼接带到类型层，配合 `infer` 可以解析路由、事件名、CSS 变量名；配合内置的 `Uppercase` 等 intrinsic 类型做大小写变换。

```ts
type CSSVar = `--${string}`;
type EventName<T extends string> = `on${Capitalize<T>}`;
type E = EventName<'click'>;       // 'onClick'

type RouteParams<T extends string> =
  T extends `${string}:${infer P}/${infer Rest}`
    ? P | RouteParams<Rest>
    : T extends `${string}:${infer P}`
      ? P
      : never;

type P = RouteParams<'/users/:id/posts/:postId'>; // 'id' | 'postId'
```

边界：联合 × 联合会产生笛卡尔积，模板里嵌 `string` 会退化成宽泛匹配；TS 7.0 起模板字面量类型按 **Unicode 码点**而非 UTF-16 码元处理，emoji/代理对场景的行为与 5.x 不同。

### 5.5 内置工具类型

**结论**：内置工具类型大多是「映射 + 条件」的薄封装，理解实现比背名字重要；它们的边界往往藏在「不校验键是否存在」「分布式与否」这些细节里。

| 工具类型 | 等价实现 | 备注 |
| --- | --- | --- |
| `Partial<T>` | `{ [K in keyof T]?: T[K] }` | 同态，保留结构 |
| `Required<T>` | `{ [K in keyof T]-?: T[K] }` | 去掉可选 |
| `Readonly<T>` | `{ readonly [K in keyof T]: T[K] }` | 浅只读 |
| `Pick<T, K>` | `{ [P in K]: T[P] }` | `K` 必须是 `keyof T` 子集 |
| `Omit<T, K>` | `Pick<T, Exclude<keyof T, K>>` | **不检查 K 是否存在** |
| `Record<K, T>` | `{ [P in K]: T }` | `K` 可为 `string`/`number`/`symbol` 联合 |
| `Exclude<T, U>` | `T extends U ? never : T` | 分布式 |
| `Extract<T, U>` | `T extends U ? T : never` | 分布式 |
| `NonNullable<T>` | `T & {}` | 去掉 `null`/`undefined` |
| `Parameters<T>` | `T extends (...args: infer P) => any ? P : never` | 函数参数元组 |
| `ReturnType<T>` | `T extends (...args: any) => infer R ? R : any` | 返回值 |
| `Awaited<T>` | 递归展开 Promise（4.5） | 支持 thenable 嵌套 |
| `NoInfer<T>` | intrinsic（5.4） | 阻止推断 |

**追问：`Omit` 有什么坑？**
`Omit<User, 'nmae'>`（拼错）不会报错，只是原样返回 `User`——因为 `Exclude<keyof T, K>` 对不存在的键不敏感。要严格校验键，自己写 `OmitStrict<T, K extends keyof T>`。这是「工具类型不是越内置越安全」的典型例子。

### 5.6 类型体操的边界

**结论**：类型级编程是图灵完备的，但**能写不等于该写**；复杂度直接转化为编译时间、内存和不可读的报错，工程上只应该为「API 契约与 IDE 提示」付费。

代价清单：

| 代价 | 表现 | 治理 |
| --- | --- | --- |
| 编译变慢 | 条件类型递归、大联合映射 | `--generateTrace` 定位；能预计算就预计算 |
| 内存上涨 | 类型实例化数量爆炸 | 减少泛型嵌套层数，避免对超大联合做映射 |
| 报错不可读 | 一屏 `Type 'X' is not assignable to type 'Y'` | 给中间类型起名、用 `// ^?` 注释、拆小 |
| 递归上限 | `Type instantiation is excessively deep` | 尾递归写法（4.5 起优化）、限制输入规模 |
| 联合规模上限 | `union type that is too complex` | 分桶、用索引签名或运行时校验替代 |

判断标准：如果类型定义比实现还长、只有作者能看懂、改一个字段要调半小时，就该退回「运行时校验 + 简单泛型」。类型测试（`tsd`、`expect-type`、Vitest 的 `expectTypeOf`）可以把关键契约固定下来，避免类型重构悄悄改变行为。

---

## 6. 类、装饰器与运行时产物

### 6.1 修饰符：private 不是 #

**结论**：`private`/`protected`/`readonly` 是**编译期**约束，产物里没有；`#` 是 ES2022 的**运行时硬私有**，外部访问直接语法错误，并且让类变成近似名义类型。

```ts
class Account {
  constructor(private readonly id: string, public balance = 0) {}
}

class A { private secret = 1 }
class B { private secret = 1 }
// A 与 B 不兼容：private 成员让类型比较要求「同一处声明」
```

| 维度 | `private` | `#field` |
| --- | --- | --- |
| 生效时机 | 编译期 | 运行时 |
| 外部访问 | 编译报错，运行时可绕过（`(obj as any).x`） | 语法错误，无法绕过 |
| 类型兼容 | 使类近似名义 | 同样近似名义，且有 brand check |
| 降级产物 | 普通属性 | 低 target 下用 WeakMap 模拟，有额外开销 |
| 适用 | 团队内部封装 | 安全边界、库的不变量 |

边界：`readonly` 也只是编译期，运行时可改（除非 `Object.freeze`）；构造器参数属性会生成赋值语句，因此不可擦除（1.3）。

### 6.2 enum 的坑与替代

**结论**：`enum` 会生成运行时代码、有反向映射和运行时对象；多数场景用 `as const` 对象 + 联合类型更透明、可擦除、对打包器友好。

```ts
enum Status { Idle, Running }        // 0, 1，且有 { 0: 'Idle', 1: 'Running' }
enum Code { Ok = 'OK' }              // 字符串枚举，无反向映射
const enum Flag { A = 1 }            // 内联；隔离转译下不保证内联
```

坑清单：

- **生成运行时代码**：`enum` 不是纯类型，`erasableSyntaxOnly` 与 Node type stripping 都不接受。
- **数字枚举的反向映射**：`Status[0] === 'Idle'`，多出一份运行时对象。
- **`const enum` 与隔离转译**：ambient 的 `declare const enum` 在 `isolatedModules` 下被访问会报 TS2748；非 ambient 的 `const enum` 在 `isolatedModules` 下仍合法，但 7.0.2 实测会保留 enum 对象、引用处不再内联（单文件转译器同样不内联）。「const enum 省体积」只在编译器能看到声明、且未开启隔离转译时成立。
- **异构枚举**（数字 + 字符串混用）语义混乱，官方也不推荐。

替代写法：

```ts
const Status = { Idle: 'idle', Running: 'running' } as const;
type Status = (typeof Status)[keyof typeof Status]; // 'idle' | 'running'
```

代价：`as const` 对象是结构类型，同形状的字符串能混进来；`enum` 有名义性，不同 enum 之间不会误传。需要名义性时用品牌类型补。

**追问：那 NestJS 为什么还在用 enum？**
生态惯性 + 装饰器元数据（`emitDecoratorMetadata`）需要运行时值。新项目如果没有反射需求，`as const` 联合更轻。

### 6.3 namespace

**结论**：`namespace` 会生成 IIFE 对象，现代代码应该用 ESM；它剩下的价值是**声明合并**与全局脚本时代的类型组织。6.0 弃用了 `module Foo {}` 写法，统一用 `namespace`。

```ts
namespace Validation {
  export const isEmail = (s: string) => /@/.test(s);
}
```

边界：`declare namespace` 是纯类型声明，不生成代码；带值的 `namespace` 生成对象，和 `enum` 一样破坏可擦除性。7.0 起 `module Foo {}` 直接报错。

### 6.4 哪些语法会生成代码

**结论**：类型擦除不是「删掉所有类型关键字」这么简单——带运行时语义的语法会保留并生成 helper，这正是「TS 转译器」和「类型检查器」必须分开的原因。

| 语法 | 擦除后 | 运行时语义 |
| --- | --- | --- |
| 类型注解 / `interface` / `type` / 泛型 / `as` | 删除 | 无 |
| `enum` | 对象 + 反向映射 | 有 |
| `namespace`（带值） | IIFE | 有 |
| 构造器参数属性 | 赋值语句 | 有 |
| 装饰器 | helper 调用 | 有（含元数据） |
| `import type` | 整条删除 | 无（本来就不该有） |

### 6.5 legacy 装饰器 vs 标准装饰器

**结论**：TS 5.0 默认支持 TC39 Stage 3 标准装饰器；`experimentalDecorators` 打开的是旧提案（legacy），两者**不能混用**，签名、能力和生态都不同。

| 维度 | legacy（`experimentalDecorators`） | 标准（5.0 默认） |
| --- | --- | --- |
| 签名 | `(target, key, descriptor)` | `(value, context)` |
| 参数装饰器 | 支持 | 不支持 |
| 类型元数据 | `emitDecoratorMetadata` + `reflect-metadata` | 无自动类型元数据（可用 `Symbol.metadata`） |
| 初始化钩子 | 无 | `context.addInitializer` |
| 顺序 | 属性/方法先于类，自下而上 | 定义顺序，方法先于类 |
| 生态 | NestJS、Angular、TypeORM | 新库、标准提案 |

边界：`emitDecoratorMetadata` 会读取类型信息生成 `design:type`，这是**类型擦除的例外**，也是 legacy 装饰器必须依赖 `reflect-metadata` 的原因；标准装饰器没有这层能力，DI 框架需要显式传 token 或另建元数据。

**追问：升级 NestJS 会被影响吗？**
只要继续开 `experimentalDecorators` + `emitDecoratorMetadata` 就不受影响；但这也意味着项目被锁在 legacy 语义上，未来要迁标准装饰器需要框架层面先动。

---

## 7. 模块、声明文件与库发布

### 7.1 type-only 导入导出

**结论**：`import type` / `export type` 明确告诉编译器「这条导入只用于类型」，编译后整条删除；在 `isolatedModules` / `verbatimModuleSyntax` 下，或需要 `export type` 再导出时，这不是风格问题，而是正确性问题。

```ts
import type { User } from './types.js';
import { type Config, loadConfig } from './config.js';

export type { User };
export type * from './models.js';   // 5.0
```

为什么必须：

- 单文件转译器（babel/swc/esbuild）不知道 `User` 是类型还是值，若不显式标注，可能保留一条无用的运行时导入，甚至触发被导入模块的副作用。
- 循环依赖里，type-only 导入被删除后不会造成运行时环。
- `verbatimModuleSyntax` 会严格按书写保留/删除，混用 CJS 与 ESM 语法会直接报错。

### 7.2 isolatedModules / verbatimModuleSyntax / erasableSyntaxOnly

**结论**：三个选项解决同一类问题的不同层次——「每个文件能否独立转译」「导入语法是否原样保留」「语法是否必须可擦除」。

| 选项 | 解决什么 | 主要约束 |
| --- | --- | --- |
| `isolatedModules` | 让 babel/swc/esbuild 等单文件转译器安全 | 类型再导出必须 `export type`；`const enum`、带值 `namespace` 受限 |
| `verbatimModuleSyntax`（5.0） | import/export 按书写原样保留或删除 | CJS 文件里不能用 ESM 语法（用 `import x = require()`） |
| `erasableSyntaxOnly`（5.8） | 只允许可擦除语法 | 禁 `enum`、带值 `namespace`、参数属性、`import =` |

边界：`verbatimModuleSyntax` 比 `isolatedModules` 更严格，开启后「写什么就编译什么」，迁移时常见报错是 CJS 文件里的 `import` 声明；`erasableSyntaxOnly` 是 Node type stripping 的项目级护栏，不是运行时能力。

### 7.3 模块解析：nodenext 与 bundler

**结论**：`moduleResolution` 决定「编译器按谁的规则找模块」——`nodenext` 跟 Node 的 ESM/CJS 规则（相对导入要写扩展名、读 `exports`），`bundler` 跟打包器规则（可省略扩展名、默认按 `import` 条件解析）。

| 模式 | 适用 | 相对导入扩展名 | 关键行为 |
| --- | --- | --- | --- |
| `node16` / `nodenext` | Node 库、Node 应用 | ESM 必须写 `.js` | 按文件格式区分 CJS/ESM，读 `exports`/`imports` |
| `bundler` | Vite/webpack 等打包项目 | 可省略 | 默认按 `import` 条件解析；`module: preserve` 下 import/require 各按对应条件 |
| `node10` / `classic` | — | — | 6.0 弃用、7.0 硬错误 |

`module: preserve`（5.4）不是 `moduleResolution` 的取值：它让 `import`/`require` 原样保留、配套 `moduleResolution: bundler`，适合双格式或需要保留语法的项目。6.0 起 `module: commonjs` 也可以配 `moduleResolution: bundler`（此前只允许 `esnext`/`preserve`），方便仍需 CJS 输出的打包项目。

**注意**：6.0/7.0 在 `module: esnext` 时，`moduleResolution` 实际默认为 `bundler`（`tsc --traceResolution` 实测）；但仍建议在 tsconfig 里显式写出 `bundler`（应用）或 `nodenext`（库/Node），避免工具差异带来意外。

**追问：库应该用哪个 `moduleResolution`？**
发布给 Node 的库用 `nodenext`：它要求声明文件里相对导入带 `.js` 扩展名，对消费者最严格、问题暴露最早；只服务打包器的应用可以 `bundler`，但库不建议，否则消费方的 Node 环境可能解析失败。

### 7.4 .d.ts 与 @types

**结论**：`.d.ts` 是「只有类型、没有实现」的声明文件，来源有三类：手写、`declaration: true` 生成、`@types/*` 社区包。6.0 起 `types` 默认 `[]`，`@types` 不再自动全量加载。

```ts
// assets.d.ts —— 脚本文件（无 import/export），声明通配模块
declare module '*.css' {
  const classes: Record<string, string>;
  export default classes;
}
```

```ts
// env.d.ts —— 有 export {} 才是模块，declare global 才合法
export {};

declare global {
  interface Window {
    __APP_VERSION__: string;
  }
}
```

**容易踩的坑**：同一个 `.d.ts` 不能既做「通配模块声明」又做「全局增强」——前者要求文件是脚本（无 `import`/`export`），后者要求文件是模块（有 `import`/`export`）。分成两个文件，或用 `declare module '*.css'` 时不要加 `export {}`。

要点：

- `declare module 'x'` 是环境声明（ambient），不会生成代码；`declare global` 只能出现在模块文件里。
- `types: []`（6.0 默认）意味着不再自动加载 `@types/*`：`@types/jest` 这类全局声明包需显式列进 `types`；普通 `@types/foo` 可以通过显式 `import` 触发。**Node 内置模块是例外**：`import fs from 'node:fs'` 仍报 TS2591，显式 import 不能兜底，必须写 `types: ["node"]`。写 `["*"]` 恢复 5.9 的「全部自动加载」。
- `skipLibCheck: true` 只跳过 `.d.ts` **内部**的类型检查，不跳过你使用处的兼容性检查——它治的是「依赖声明互相打架」，不治「你用错了」。
- `/// <reference no-default-lib />` 从 7.0 起不再支持（被忽略，不报错）；要禁用默认库用 `lib: []` 或 `noLib`。

### 7.5 发布一个带类型的库

**结论**：类型入口必须写进 `exports` 的 `types` 条件，且**放在最前面**；`declaration` + `declarationMap` 让消费方能跳回源码；发布前用 `arethetypeswrong` / `publint` 检查。

```json
{
  "name": "my-lib",
  "type": "module",
  "exports": {
    ".": {
      "types": "./dist/index.d.ts",
      "import": "./dist/index.js",
      "require": "./dist/index.cjs"
    }
  },
  "types": "./dist/index.d.ts"
}
```

边界与坑：

- `types` 条件如果放在 `import`/`require` 后面，可能被条件匹配绕过，导致解析失败或类型退化；发布前用 `arethetypeswrong` / `publint` 验证。
- 双格式发布时，两份 `.d.ts` 可能被 TS 视为**不同类型**（尤其含 `#` 私有字段或 `declare module` 时），造成 dual package hazard 的类型版本；尽量让两条路径共享声明或统一入口。
- 用 `moduleResolution: nodenext` 的消费方要求 `.d.ts` 里的相对导入带 `.js` 扩展名。
- `typesVersions` 只在老版本 TS 上有意义，现代包优先 `exports`。

---

## 8. 工程化与类型性能

### 8.1 tsconfig 关键项与 6.0 默认值

**结论**：tsconfig 的默认值在 6.0 发生了方向性变化——更严格、更显式；迁移时最容易被「默认值静默改变行为」坑到的是 `types`、`target`、`module`。

| 选项 | 6.0 默认 | 7.0 变化 / 说明 |
| --- | --- | --- |
| `strict` | `true` | 延续；见 2.6 |
| `module` | `esnext` | 延续 |
| `target` | 当前最新稳定 ES（6.0 为 `es2025`，官方称浮动目标） | 延续；`es5` 在 6.0 弃用（TS5107）、7.0 移除（TS5108） |
| `types` | `[]` | 延续；不再自动加载全部 `@types/*` |
| `rootDir` | `tsconfig.json` 所在目录 | 延续；不再从输入文件推断 |
| `noUncheckedSideEffectImports` | `true` | 延续 |
| `libReplacement` | `false` | 延续 |
| `stableTypeOrdering` | 未强制 | 恒为 `true`，不可关闭 |
| `skipLibCheck` | `false` | 延续；大项目通常手动开 |
| `isolatedModules` | `false` | 延续；用转译器构建时开 |
| `verbatimModuleSyntax` | `false` | 延续 |
| `noEmit` | `false` | 延续；CI 类型检查常用 |

### 8.2 tsc 与 babel/swc/esbuild 的分工

**结论**：转译器只做「语法 → 语法」，不做类型检查；`tsc` 做类型检查与声明生成。生产实践的标配是「打包器转译 + CI 跑 `tsc --noEmit` + 库构建生成 `.d.ts`」。

| 能力 | `tsc` | babel / swc / esbuild |
| --- | --- | --- |
| 类型检查 | ✓ | ✗ |
| 类型擦除 | ✓ | ✓ |
| `const enum` 跨文件内联 | ✓（未开 `isolatedModules`） | ✗（不内联，退化为运行时对象） |
| `emitDecoratorMetadata` | ✓ | 部分支持，语义可能不同 |
| 带值 `namespace` | ✓ | 部分支持 |
| 速度 | 慢（7.0 大幅提升） | 快 |
| 典型角色 | CI 检查、声明生成 | 开发服务器、生产构建 |

边界：不要指望「esbuild 构建通过」等于类型正确；也不要在库构建里用转译器生成 `.d.ts`（它不会做类型推断），用 `tsc --emitDeclarationOnly` 或 `rollup-plugin-dts` / `api-extractor`。

### 8.3 增量构建与 project references

**结论**：`incremental` 用 `.tsbuildinfo` 缓存上次结果；`composite` + `references` 把仓库拆成有依赖关系的项目，`tsc -b` 只重建受影响的部分；7.0 用 `--builders n` 并行构建。

```json
{
  "compilerOptions": {
    "composite": true,
    "declaration": true,
    "incremental": true,
    "rootDir": "src",
    "outDir": "dist"
  },
  "references": [{ "path": "../shared" }]
}
```

边界：

- `tsbuildinfo` 是缓存不是真相，损坏或配置变更后删除重建；不要提交到仓库。
- references 要求每个项目 `composite: true`、`rootDir`/`outDir` 正确，否则会出现「声明文件指向源码目录」的怪问题。
- `paths` 与 references 混用时，确保解析到的是**源码项目**而不是旧的 `dist`，否则增量会失效或读到过期类型。
- 7.0 的 `--builders` 并行的是项目图，不是单项目内的类型检查；单文件热点仍要靠 `--checkers` 与拆分。

### 8.4 类型检查变慢怎么排查

**结论**：先量化再优化——`--extendedDiagnostics` 看总时长/实例化数量，`--generateTrace` 看具体类型热点；绝大多数慢来自「大联合 + 递归条件类型 + 巨型 `.d.ts` + 单文件过大」。

```bash
tsc --noEmit --extendedDiagnostics
tsc --noEmit --generateTrace trace
npx @typescript/analyze-trace trace
```

| 症状 | 可能原因 | 手段 |
| --- | --- | --- |
| 全量检查慢 | 大联合映射、递归条件类型 | trace 定位热点类型，预计算或拆类型 |
| 单文件打开卡 | 单文件几千行、复杂 JSX/泛型 | 拆文件；用 `--singleThreaded` 对比确认 |
| 内存高 | `.d.ts` 膨胀、`skipLibCheck: false` | 开 `skipLibCheck`，升级依赖，减少全局声明 |
| 增量不生效 | `tsbuildinfo` 冲突、`rootDir` 变动 | 清缓存，检查 references 与 paths |
| 7.0 并行不加速 | 单 checker 热点、单文件瓶颈 | 调 `--checkers`，仍看单文件；必要时拆包 |

7.0 的并行是「多 checker 并行分片」，默认 `--checkers 4`；对多核机器可以调高，但**类型体操造成的单点热点不会因为并行变快**。

**追问：`skipLibCheck: true` 能解决类型慢吗？**
只能减少 `.d.ts` 内部检查，对你自己代码的类型复杂度无效。如果 trace 里热点确实在 `node_modules` 的声明文件，先升级依赖或降级该包，再考虑 `skipLibCheck`；把它当万能开关会掩盖真正的类型爆炸。

---

## 9. 运行时边界与类型安全

### 9.1 类型不保证运行时

**结论**：所有跨边界的数据在编译期都只是「声称的形状」；`JSON.parse` 返回 `any`、`fetch().json()` 返回 `Promise<any>`、`process.env` 是字符串字典——不校验就断言，等于把编译器骗过去。

```ts
type User = { id: string; name: string };

const user = JSON.parse('{"id":1}') as User;
user.name.toUpperCase();   // 编译通过，运行时 TypeError: Cannot read properties of undefined
```

三类高频事故：

- 后端改字段名/类型，前端类型没跟上，编译全绿、上线白屏。
- `as` 把 `any` 一路带进业务层，错误在很远的地方才爆。
- 环境变量缺省值没校验，服务在生产环境启动即挂。

### 9.2 schema 校验：zod / valibot / arktype

**结论**：在边界用 schema 定义「唯一事实来源」，运行时 parse 一次，类型用 `z.infer` 反推；边界之内信任类型，边界之外一律不信任。

```ts
import { z } from 'zod';

const UserSchema = z.object({
  id: z.string(),
  name: z.string().min(1),
  age: z.number().int().nonnegative().optional(),
});

type User = z.infer<typeof UserSchema>;

declare const res: Response;
const user = UserSchema.parse(await res.json()); // 运行时校验 + 类型收窄
```

| 方案 | 特点 | 适用 |
| --- | --- | --- |
| zod | 生态最大，链式 API，v4 起有更轻的 mini 变体 | 大多数业务边界 |
| valibot | 函数式、模块化、可摇树，包体积小 | 对体积敏感的浏览器端 |
| arktype | 直接用 TS 语法写 schema，推断性能好 | 类型复杂、追求性能 |
| yup | 老牌，异步校验成熟 | 表单校验存量项目 |

边界：schema 只校验结构，不校验业务不变量（「余额不能为负」这类仍要业务层做）；`parse` 抛错要用 `safeParse` 或统一错误处理；全链路都 parse 会拖性能，通常只在**进程/网络边界**做一次。

**追问：zod schema 和 TS 类型谁是源头？**
同一仓内 schema 是运行时源头，类型用 `z.infer` 反推；反过来「先写类型再手写 schema」必然漂移。跨语言契约则反过来：OpenAPI/IDL 是源头，类型与校验都从它生成。

### 9.3 API 契约与代码生成

**结论**：类型可以「生成」而不是「手写」，但生成类型只保证编译期一致，运行时校验仍要单独决定由谁做。

| 方案 | 类型来源 | 运行时校验 | 适用 |
| --- | --- | --- | --- |
| OpenAPI + `openapi-typescript` | 从 spec 生成类型 | 需自己加校验或信任网关 | 对外 REST |
| `orval` | 生成类型 + 请求客户端 | 可选生成 zod | 前端消费 REST |
| GraphQL codegen | schema 生成 operation 类型 | 服务端校验 | GraphQL |
| tRPC | 直接推导 router 类型 | 输入用 zod 校验 | 同仓 TS 全栈 |
| gRPC / protobuf | proto 生成 | 二进制层校验 | 跨语言 |

边界：生成类型与后端实现可能「版本错位」；契约变更要有版本化与兼容策略（参见 [API 设计与契约治理](../../system-design/api-design-and-contract-governance.md)）。tRPC 的端到端类型很爽，但把前后端绑在同一个 TS 仓库，跨团队/跨语言就不适用。

### 9.4 环境变量校验

**结论**：`process.env` 在类型上是 `Record<string, string | undefined>`，必须在启动时校验并转成强类型配置，失败即退出（fail fast），不要在各个模块里零散读。

```ts
import { z } from 'zod';

const EnvSchema = z.object({
  DATABASE_URL: z.string().min(1),
  PORT: z.coerce.number().int().default(3000),
  NODE_ENV: z.enum(['development', 'test', 'production']).default('development'),
});

export const env = EnvSchema.parse(process.env);
```

边界：构建期注入（Vite 的 `import.meta.env`、Next 的 `NEXT_PUBLIC_*`）与运行期注入是两套来源，别混；`z.coerce` 会把 `"0"` 转成 `0`，但空字符串也会变 `0`，必要时先 `min(1)`。

### 9.5 错误建模

**结论**：`catch` 变量在 `strict` 下是 `unknown`；TS 没有 checked exception，`throw` 不进函数签名——错误要么用判别联合显式建模，要么用 `Result` 风格返回，别指望类型系统提醒调用方。

```ts
type ApiError =
  | { kind: 'network'; cause: unknown }
  | { kind: 'http'; status: number; body: string }
  | { kind: 'parse'; cause: unknown };

function isApiError(e: unknown): e is ApiError {
  return typeof e === 'object' && e !== null && 'kind' in e;
}
```

取舍：`throw` 写法自然但调用方容易漏 catch；`Result<T, E>` 把错误放进类型，强迫处理，但嵌套多了可读性差。团队统一一种，比争论哪种更「函数式」重要。

---

## 10. React 与 TypeScript

### 10.1 props 与 children

**结论**：显式声明 props 类型、用 `React.ReactNode` 标 `children`；`React.FC` 在 React 18 起不再隐含 `children`，且对泛型组件不友好，新代码不推荐。

```tsx
type ButtonProps = {
  variant?: 'primary' | 'ghost';
  children?: React.ReactNode;
  onClick?: (e: React.MouseEvent<HTMLButtonElement>) => void;
};

export function Button({ variant = 'primary', children, onClick }: ButtonProps) {
  return <button data-variant={variant} onClick={onClick}>{children}</button>;
}
```

复用原生 props：

```tsx
type InputProps = React.ComponentProps<'input'> & { label: string };
```

边界：`ReactNode` 包含 `string | number | bigint | boolean | null | undefined | ReactElement | Iterable<ReactNode>`，React 19 类型还加入了 `Promise<AwaitedReactNode>`，比 `JSX.Element` 宽；`PropsWithChildren<T>` 只是 `T & { children?: ReactNode }` 的语法糖。

### 10.2 泛型组件

**结论**：泛型组件就是「带类型参数的函数组件」，用 `const` 类型参数（5.0）可以让调用处的字面量数组保留联合类型，避免手写 `as const`。

```tsx
type SelectProps<T extends string> = {
  options: readonly T[];
  value: T;
  onChange: (value: T) => void;
};

function Select<const T extends string>({ options, value, onChange }: SelectProps<T>) {
  return (
    <select value={value} onChange={(e) => onChange(e.target.value as T)}>
      {options.map((o) => <option key={o} value={o}>{o}</option>)}
    </select>
  );
}

<Select options={['a', 'b']} value="a" onChange={(v) => {}} />; // v: 'a' | 'b'
```

边界：泛型组件不能直接配 `React.memo`/`forwardRef` 而不丢类型，需要显式断言或包裹；`as T` 在事件回调里是必要的，因为 DOM 事件值永远是 `string`。

### 10.3 事件与 hooks

**结论**：事件类型用 `React.XxxEvent<HTMLXxxElement>`，不要用全局 `Event`；hooks 的类型大多能推断，推断不出来时优先给初始值而不是滥用泛型。

```tsx
import { useReducer, useRef, useState } from 'react';

type User = { id: string };
type Action = { type: 'inc' } | { type: 'reset' };

function reducer(state: number, action: Action) {
  return action.type === 'inc' ? state + 1 : 0;
}

function Example() {
  const [count, setCount] = useState(0);                 // number
  const [user, setUser] = useState<User | null>(null);   // 需要显式联合
  const [state, dispatch] = useReducer(reducer, 0);
  const ref = useRef<HTMLInputElement>(null);            // RefObject<HTMLInputElement | null>

  return <input ref={ref} value={count} onChange={(e) => setCount(Number(e.target.value))} />;
}
```

要点：

- `useState<T>()` 不传初始值会得到 `T | undefined`，不如 `useState<T | null>(null)` 明确。
- 自定义 hook 返回元组时用 `as const` 保持位置类型：`return [value, setValue] as const`。
- `createContext<T | null>(null)` + 自定义 hook 里判空抛错，避免每个消费方都判空。

### 10.4 ref 与 React 19

**结论**：React 19 把 `ref` 变成普通 prop，函数组件不再需要 `forwardRef`；类型上 `ref` 回调可以返回清理函数，`useRef` 必须传实参（可为 `null`/`undefined`），全局 `JSX` 命名空间被移除，统一用 `React.JSX`。

```tsx
import { useRef } from 'react';

function Input({ ref, ...props }: React.ComponentProps<'input'>) {
  return <input ref={ref} {...props} />;
}

const el = useRef<HTMLInputElement>(null);
<Input ref={el} />;
```

升级时的高频报错：

| 报错 | 原因 | 修法 |
| --- | --- | --- |
| `ref` 不存在于 props | 还在用 React 18 类型 | 升级 `@types/react` 到 19 |
| `useRef()` 缺少参数 | React 19 类型要求传实参（可为 `null`/`undefined`） | `useRef<T>(null)` |
| ref 回调返回值类型不兼容 | 19 支持返回清理函数，隐式返回会报错 | 用块体：`ref={(el) => { r.current = el; }}` |
| `JSX.Element` 找不到 | 全局 JSX 命名空间移除 | 改 `React.JSX.Element` |
| `forwardRef` 警告 | 官方计划弃用 | 改 ref as prop |

边界：`forwardRef` 目前仍可用，但新代码没必要；类组件与 `React.FC` 的 ref 语义不同，升级时逐个组件核对，不要全局 sed。

**追问：升级 React 19 类型后最常见的报错是什么？**
`useRef()` 不传参、ref 回调隐式返回、`JSX.Element` 找不到（改 `React.JSX.Element`）。这三个都来自类型定义收紧，不是运行时行为变化。

---

## 11. 版本演进

### 11.1 4.9 → 5.x：现代 TS 的特性底座

**结论**：4.9 到 5.x 的主线是「让类型更贴近值」——`satisfies`、const 类型参数、标准装饰器、`using`、import attributes 都是这条线上的节点。

| 版本 | 年份 | 关键特性 | 面试价值 |
| --- | --- | --- | --- |
| 4.9 | 2022 | `satisfies` | 校验但不拓宽 |
| 5.0 | 2023 | const 类型参数、标准装饰器、`moduleResolution: bundler`、`verbatimModuleSyntax`、`export type *` | 现代工程基线 |
| 5.1 | 2023 | 更宽松的返回值推断、getter/setter 独立类型 | 细节 |
| 5.2 | 2023 | `using` / `await using`（显式资源管理） | 确定性释放 |
| 5.3 | 2023 | import attributes（`with`）、`switch (true)` 收窄 | 替代 `assert` |
| 5.4 | 2024 | `NoInfer`、`--module preserve`、`--noCheck` | 推断控制 |
| 5.5 | 2024 | `isolatedDeclarations`、推断类型谓词 | 声明生成、守卫 |
| 5.6 | 2024 | `noUncheckedSideEffectImports`、内置迭代器严格返回 | 副作用导入 |
| 5.7 | 2024 | 相对路径重写（`rewriteRelativeImportExtensions`）、never 初始化检查 | ESM 迁移 |
| 5.8 | 2025 | `erasableSyntaxOnly`、`libReplacement` | 可擦除语法 |
| 5.9 | 2025 | 5.x 收尾（模块解析与性能） | 6.0 迁移前置 |

两个值得单独记的运行时特性：**`using`**（5.2）基于 `Symbol.dispose` / `Symbol.asyncDispose`，离开作用域自动释放文件、锁、事务，需配 `esnext.disposable` lib；**import attributes**（5.3）用 `with { type: 'json' }` 替代旧的 `assert`，让 JSON 模块导入在 Node 与浏览器有统一语法，7.0 起 `assert` 直接报错。

### 11.2 6.0：默认值与弃用

**结论**：6.0 是「最后一个 JS 代码库版本 + 迁移桥」，它把一批更严格的默认值变成默认，同时把老配置标记弃用，为 7.0 清场。

默认值（6.0 引入，7.0 延续）：

| 选项 | 默认 |
| --- | --- |
| `strict` | `true` |
| `module` | `esnext` |
| `target` | 当前最新稳定 ES（6.0 为 `es2025`，浮动目标） |
| `types` | `[]`（不再自动加载全部 `@types/*`；`["*"]` 恢复 5.9 行为） |
| `rootDir` | `tsconfig.json` 所在目录 |
| `noUncheckedSideEffectImports` | `true` |
| `libReplacement` | `false` |

7.0 的变化：`stableTypeOrdering` 恒为 `true`、不可关闭（6.0 尚未强制）。

6.0 弃用、7.0 移除或收紧的配置：

| 配置 | 6.0 行为 | 7.0 行为 | 替代 |
| --- | --- | --- | --- |
| `target: es5` | 弃用（TS5107） | 移除（TS5108，报错） | ES2015+，老浏览器交给打包器降级 |
| `downlevelIteration` | 弃用 | 报错 | 同上 |
| `moduleResolution: node` / `node10` / `classic` | 弃用 | 报错 | `bundler` 或 `nodenext` |
| `module: amd` / `umd` / `systemjs` / `none` | 弃用 | 报错 | `esnext` / `commonjs` / `preserve` |
| `baseUrl` | 弃用 | 报错 | `paths` 相对 tsconfig 解析 |
| `esModuleInterop: false` | 弃用 | 报错 | 保持默认 `true` |
| `allowSyntheticDefaultImports: false` | 弃用 | 报错 | 同上 |
| `alwaysStrict: false` | 弃用 | 报错 | 保持 `true` |
| `module Foo {}` | 弃用 | 报错 | `namespace Foo {}` |
| import `assert` | 弃用 | 报错 | import `with` |
| `/// <reference no-default-lib />` | 弃用 | 不再支持（忽略，不报错） | `lib: []` 或 `noLib` |
| 有 tsconfig 时命令行直接传文件 | 弃用 | 报错 | `--ignoreConfig` |
| `outFile` | 弃用（TS5101） | 移除（TS5102） | 打包器 |

### 11.3 7.0：Go 原生编译器

**结论**：7.0 把编译器与语言服务移植到 Go（代号 Corsa，预览二进制 `tsgo`），官方称典型全量构建快 8~12 倍；语言服务改走 LSP，**不提供 compiler API**，新 API 计划 7.1，生态通过 `@typescript/typescript6`（提供 `tsc6` 与 6.0 API）过渡。

新增/变化：

- `--checkers <n>`：类型检查 worker 数，默认 4；`--builders <n>`：project references 并行构建；`--singleThreaded` 用于对比排查；`--ignoreConfig` 允许绕过 tsconfig 直接传文件。
- 语言服务改 LSP，编辑器插件需要适配。
- 模板字面量类型按 **Unicode 码点**而非 UTF-16 码元处理；`stableTypeOrdering` 恒为 `true`。
- JSDoc 类型分析收紧：值不能当类型、`@enum` 不再特殊识别、`?` 与后缀 `!` 不再支持。

边界：8~12 倍是官方典型全量构建数据，实际收益受 I/O、单文件热点、类型体操影响；无 API 会打断 typescript-eslint、ts-jest、ts-node、自定义 transformer 等工具链，升级前必须逐个核实兼容性，别只看 `tsc` 能不能跑。

**追问：7.0 之后还需要 `tsc --noEmit` 吗？**
需要。7.0 提速的是检查本身，不是把检查变成运行时；CI 仍要跑类型检查，只是等待时间变短。无 API 期间，依赖编译器 API 的工具要走 `tsc6` 过渡。

### 11.4 迁移路线

**结论**：按「5.9 清障 → 6.0 对齐默认 → 7.0 换引擎」三步走，每步都以 `tsc --noEmit` 全绿为验收；不要从 5.9 直接跳 7.0，否则默认值、弃用项、工具链问题会一次性爆发。

| 阶段 | 动作 | 验收 |
| --- | --- | --- |
| 1. 5.9 清障 | 开 `strict`（或逐项）、清掉已知将移除的配置（`es5`、`baseUrl`、老 `moduleResolution`）、修 `any` 与隐式错误 | `tsc --noEmit` 绿，配置项可枚举 |
| 2. 6.0 对齐默认 | 显式 `types`、`module`、`moduleResolution`、`rootDir`；删 `baseUrl`；改 `namespace` 与 `with` | 行为与 5.9 一致，产物 diff 可控 |
| 3. 7.0 切换 | 换 `tsc`、对比耗时、检查 API 依赖工具、调 `--checkers` | CI 时间下降，产物与类型检查结果一致 |

边界：6.0 是迁移桥而不是长期维护分支，它的价值是「让默认值变化先发生一次」；7.0 初期生态适配不齐时，可以「构建用 7.0、部分工具暂留 6.0（`tsc6`）」，但要明确这是过渡态。

---

## 12. 快问快答 40 题

| # | 问题 | 一句话答案 |
| --- | --- | --- |
| 1 | TS 和 JS 什么关系 | JS 超集；类型只在编译期，产物是普通 JS，运行时无检查 |
| 2 | 哪些语法擦不掉 | `enum`、带值 `namespace`、构造器参数属性、装饰器 helper |
| 3 | interface vs type | interface 可声明合并/extends；type 可联合/映射/条件，不可合并 |
| 4 | 什么时候必须用 type | 联合、元组、映射/条件/模板字面量类型 |
| 5 | any vs unknown | any 双向兼容且传播；unknown 只能接收，用前必须收窄 |
| 6 | never 用来干嘛 | 底类型：穷尽检查、不可达返回、从联合中排除 |
| 7 | void 与 undefined | void 表示返回值被忽略，`() => void` 接受任意返回；undefined 是值 |
| 8 | 结构化类型是什么 | 看形状不看名字；多余属性只在新对象字面量上报错 |
| 9 | 型变规则 | 属性/数组协变（不健全），函数参数逆变，方法双变；`in`/`out` 会被校验 |
| 10 | 怎么模拟名义类型 | 品牌字段交叉类型，或 `private` / `#` 成员 |
| 11 | as / ! / satisfies 区别 | 断言改类型、`!` 去 null、satisfies 校验但保留推断 |
| 12 | strict 包含什么 | 9 项（5.6 起含 `strictBuiltinIteratorReturn`）；`noUncheckedIndexedAccess` 与 `exactOptionalPropertyTypes` 不在内 |
| 13 | 判别联合怎么写 | 共同字面量 tag + `switch` + `never` 兜底 |
| 14 | 收窄何时失效 | 闭包只保留 const/未再赋值绑定；属性收窄不进闭包；之后再赋值失效 |
| 15 | 类型谓词怎么写 | `(v: unknown): v is T`，实现不校验 |
| 16 | 断言函数 | `asserts v is T`；目标变量必须有显式类型标注 |
| 17 | 泛型约束是什么 | `extends` 上界；默认值 `<T = X>` 兜底 |
| 18 | const 类型参数 | 调用处保留字面量；`readonly` 取决于 `readonly` 约束或 `as const`（5.0） |
| 19 | 重载 vs 联合参数 | 返回类型随输入变用重载；同返回用联合 + 泛型 |
| 20 | keyof / typeof / infer | 键联合 / 取值的类型 / 条件类型中提取 |
| 21 | 分布式条件何时发生 | 裸类型参数遇到联合；`[T] extends [U]` 可关闭 |
| 22 | 映射类型能删键吗 | `as` 重映射到 `never`（4.1） |
| 23 | 常用工具类型实现 | 映射（Partial/Required/Readonly/Pick/Omit/Record）+ 条件（Exclude/Extract/NonNullable）+ infer（Parameters/ReturnType）+ Awaited 递归 |
| 24 | 类型体操的代价 | 编译慢、报错难读、递归/联合上限；只服务契约 |
| 25 | 声明合并用在哪 | 扩展第三方接口、全局 augmentation；type 不支持 |
| 26 | enum 的坑 | 生成运行时代码、反向映射；const enum 跨文件内联在隔离转译下失效 |
| 27 | private vs # | 编译期 vs 运行时硬私有；# 让类近似名义 |
| 28 | 两种装饰器 | legacy 三元签名 + 元数据；标准 `(value, context)` + addInitializer |
| 29 | isolatedModules 为什么 | 单文件转译无法跨文件分析，必须显式 type-only |
| 30 | verbatimModuleSyntax | 按书写原样保留/删除导入，强制区分 type 与 value |
| 31 | nodenext vs bundler | Node 规则（扩展名/exports/CJS 区分）vs 打包器规则（免扩展名） |
| 32 | .d.ts 怎么发布 | `exports.types` 放第一，`declaration` + `declarationMap`，用 attw 检查 |
| 33 | types: [] 变化 | 6.0 起不自动加载 @types；node 内置模块必须显式 `types: ["node"]`，`["*"]` 恢复旧行为 |
| 34 | tsc 和 babel/esbuild 分工 | 转译器不检查类型；CI 跑 `tsc --noEmit` |
| 35 | 类型检查慢怎么查 | `--generateTrace` / `--extendedDiagnostics`；7.0 用 `--checkers` |
| 36 | using 与 import attributes | 显式资源管理（5.2）；`with { type: 'json' }`（5.3）替代 assert |
| 37 | 类型能保证运行时安全吗 | 不能；边界用 zod/valibot，契约用生成类型 |
| 38 | React props 怎么标 | 显式 props 类型 + `ReactNode` children；`React.FC` 非必需 |
| 39 | React 19 ref 变化 | ref 变普通 prop、无需 forwardRef；`useRef` 必传参、`React.JSX` |
| 40 | TS 7.0 是什么 | Go 原生编译器，8~12x，LSP，无 compiler API（7.1 提供） |

---

## 13. 面试答题模板与反问

### 13.1 项目表达示例：全仓类型治理

问「你做过什么 TypeScript 工程化的事」，用「背景 → 方案 → 权衡 → 结果」：

> **背景**：BFF + 前端共 30 多个包，历史代码大量 `any`，`tsc --noEmit` 要跑 4 分钟，CI 里经常被人跳过；线上出过两次后端改字段、前端类型没跟上导致的白屏。
>
> **方案**：分三层——① 先开 `strict` 的 `noImplicitAny` 和 `strictNullChecks`，按包逐步修；② 所有 HTTP 出口和 `process.env` 用 zod 收口，类型从 schema 反推；③ 用 project references 拆包，CI 只检查受影响项目，配合 7.0 的 `--checkers` 并行。
>
> **权衡**：没有全仓上类型体操，也没有把所有接口都换成 tRPC——跨团队还有 Java 服务，契约仍走 OpenAPI 生成；`noUncheckedIndexedAccess` 暂时没开，因为数组访问太多，先记录为下一阶段。
>
> **结果**：全量检查从 4 分钟降到 50 秒左右，契约类线上问题归零；沉淀了「边界必须校验、内部信任类型」的评审清单。

### 13.2 不会答时怎么办

不要编。可以：

- 「这个特性我没在生产用过，我的理解是……（讲机制），落地前我会先在 Playground 验证。」
- 把问题拉回相邻领域：「这和 `satisfies` 的取舍类似，本质都是校验与保留推断的平衡。」
- 版本归属拿不准就明说「我印象里是 5.x，具体版本我会查 Release Notes」——**比张口就错强**。

### 13.3 可以反问的问题

- 你们现在 TS 是 6.0 还是 7.0？typescript-eslint / ts-jest / ts-node 这些依赖 compiler API 的工具怎么处理？
- `strict` 是一次性开还是按包开？`noUncheckedIndexedAccess`、`exactOptionalPropertyTypes` 开了吗？
- 运行时边界用 zod 还是代码生成？契约变更怎么通知下游？
- CI 里类型检查多久？有没有用 `--generateTrace` 排过类型热点？
- 新代码倾向 `interface` 还是 `type`？enum 还允许用吗？

这些问题能让面试官感觉你维护过真实的 TS 仓库，而不是只刷过类型体操。

---

## 14. 参考资料

- TypeScript Handbook：<https://www.typescriptlang.org/docs/handbook/intro.html>（Everyday Types、Narrowing、Generics、Type Manipulation 各章）
- TSConfig 参考：<https://www.typescriptlang.org/tsconfig>（每个选项的默认值与版本说明）
- TypeScript 4.9 发布说明（`satisfies`）：<https://devblogs.microsoft.com/typescript/announcing-typescript-4-9/>
- TypeScript 5.0 发布说明（const 类型参数、标准装饰器、bundler、verbatimModuleSyntax）：<https://devblogs.microsoft.com/typescript/announcing-typescript-5-0/>
- TypeScript 5.2 发布说明（`using`）：<https://devblogs.microsoft.com/typescript/announcing-typescript-5-2/>
- TypeScript 5.3 发布说明（import attributes）：<https://devblogs.microsoft.com/typescript/announcing-typescript-5-3/>
- TypeScript 5.4 发布说明（`NoInfer`、`--module preserve`）：<https://devblogs.microsoft.com/typescript/announcing-typescript-5-4/>
- TypeScript 5.5 发布说明（`isolatedDeclarations`、推断类型谓词）：<https://devblogs.microsoft.com/typescript/announcing-typescript-5-5/>
- TypeScript 5.8 发布说明（`erasableSyntaxOnly`）：<https://devblogs.microsoft.com/typescript/announcing-typescript-5-8/>
- TypeScript 6.0 发布说明：<https://devblogs.microsoft.com/typescript/announcing-typescript-6-0/>（默认值与弃用项）
- TypeScript 7.0 发布说明：<https://devblogs.microsoft.com/typescript/announcing-typescript-7-0/>（Go 原生编译器、无 compiler API、迁移）
- `lib.*.d.ts` 源码位置：<https://github.com/microsoft/TypeScript/tree/main/src/lib>（标准库类型与 `es2025` 等 lib 的实际定义）
- DefinitelyTyped：<https://github.com/DefinitelyTyped/DefinitelyTyped>（`@types/*` 的来源与贡献规范）
- Are the types wrong?：<https://arethetypeswrong.github.io/>（包类型入口与双格式检查）
- type-challenges：<https://github.com/type-challenges/type-challenges>（类型体操练习，按难度分级）
- TypeScript Playground：<https://www.typescriptlang.org/play>（验证类型行为最快的方式）
- React 19 类型变更：<https://react.dev/blog/2024/12/05/react-19>（ref as prop、`React.JSX` 与 `@types/react` 19 的破坏性变化）

---

## 附：一页速记

**本质与边界**
1. TS = JS + 编译期类型系统；类型检查产出诊断，类型擦除产出 JS；运行时没有类型。
2. 能保证代码内部一致性，不保证跨边界数据；`JSON.parse`、`fetch().json()`、`process.env` 一律当 `unknown`。
3. 会生成代码的语法：`enum`、带值 `namespace`、构造器参数属性、装饰器——这也是 `erasableSyntaxOnly` 的边界。

**类型关系**
4. 结构化兼容看形状；多余属性只查新鲜字面量；`as const` 保留字面量并只读。
5. 属性/数组协变（不健全），函数参数逆变（`strictFunctionTypes`），方法双变；`in`/`out` 会被校验并影响可赋值性。
6. `interface` 可合并可扩展，`type` 能表达联合/映射/条件；对外契约优先 interface。
7. `any` 关闭检查且传播；`unknown` 是安全顶类型；`never` 是底类型；`void` 只表示返回值被忽略，且 `void` 不能赋给 `undefined`。
8. `as` 是声称，`!` 是删空值，`satisfies` 是校验但保留窄类型（4.9）。
9. `strict` 是 9 项合集（5.6 起含 `strictBuiltinIteratorReturn`），6.0 默认开；`noUncheckedIndexedAccess`、`exactOptionalPropertyTypes` 不在其中。

**收窄与泛型**
10. 收窄靠 `typeof`/`instanceof`/`in`/判别字段/谓词/断言函数；闭包只保留 const/未再赋值绑定，属性收窄不进闭包，之后再赋值会失效。
11. 判别联合 = 共同字面量 tag + `switch` + `never` 穷尽；tag 不能可选。
12. 泛型约束是上界；推断来自实参/上下文/默认值；`NoInfer` 阻止某位置参与推断（5.4）。
13. `const` 类型参数（5.0）保留字面量；`readonly` 取决于 `readonly` 约束或 `as const`；重载适合返回类型随输入变化。

**类型级编程**
14. `keyof` 取键、`typeof` 取值类型、`T[K]` 取索引；`infer` 在条件类型里提取。
15. 裸类型参数遇联合会分布式；`[T] extends [U]` 关闭；映射类型用 `as` 重命名或删键（4.1）。
16. 工具类型都是薄封装；`Omit` 不校验键存在；`Awaited` 递归展开 Promise。
17. 类型体操有递归/联合上限，代价是编译时间与可读性；只服务契约，关键行为用类型测试固定。

**类与模块**
18. `private` 是编译期，`#` 是运行时硬私有并让类近似名义；`readonly` 运行时无效。
19. `enum` 生成运行时代码、有反向映射；`as const` 对象 + 联合更透明，但失去名义性。
20. 标准装饰器（5.0 默认）签名 `(value, context)`；legacy 才有参数装饰器和 `emitDecoratorMetadata`，两者不能混用。
21. `import type` 在 isolatedModules/verbatimModuleSyntax 或类型再导出时必须显式；`isolatedModules` 保转译、`verbatimModuleSyntax` 保语法、`erasableSyntaxOnly` 保可擦除。
22. `nodenext` 跟 Node（扩展名/exports），`bundler` 跟打包器；6.0/7.0 在 `module: esnext` 下实际默认 bundler，但仍应显式写。
23. 6.0 起 `types: []`，`@types` 要显式（node 内置模块尤其）；`skipLibCheck` 只跳 `.d.ts` 内部检查。
24. 发布库：`exports.types` 放第一，`declaration` + `declarationMap`，用 attw/publint 检查。

**工程与运行时**
25. 转译器不检查类型；CI 跑 `tsc --noEmit`，库构建用 `tsc` 或 dts 插件生成声明。
26. 增量靠 `.tsbuildinfo`，多包靠 `composite` + references；7.0 用 `--builders` 并行。
27. 类型慢先 `--extendedDiagnostics`/`--generateTrace`；热点多是大联合、递归条件类型、巨型 d.ts、单文件过大。
28. 运行时校验放边界（zod/valibot/arktype），契约用 OpenAPI/GraphQL/tRPC 生成；env 启动即校验，错误用判别联合建模。

**React 与版本**
29. props 显式声明，children 用 `ReactNode`；泛型组件 + `const` 类型参数；事件用 `React.XxxEvent`。
30. React 19：ref 是普通 prop、`forwardRef` 非必需、`useRef` 必传参、`React.JSX` 取代全局 JSX。
31. 4.9 `satisfies` → 5.0 const 类型参数/标准装饰器/bundler → 5.2 `using` → 5.3 import attributes → 5.4 `NoInfer` → 5.5 `isolatedDeclarations` → 5.8 `erasableSyntaxOnly`。
32. 6.0 是最后 JS 实现 + 迁移桥：`strict`/`module`/`types`/`rootDir` 默认值大改，老配置弃用；7.0 移除或收紧。
33. 7.0 是 Go 原生编译器：8~12x、LSP、`--checkers` 默认 4、无 compiler API（7.1 提供，`@typescript/typescript6` 过渡），模板字面量按码点。

**一句话**

> TypeScript 的所有面试题，最终都指向同一个判断：**你清不清楚类型只在编译期有效——它能让代码内部自洽，却挡不住任何一条跨边界的数据；真正的工程能力，是把校验放在边界、把类型留在内部，并且知道什么时候该停止写类型。**

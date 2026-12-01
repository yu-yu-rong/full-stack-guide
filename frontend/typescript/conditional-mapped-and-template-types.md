# 条件类型、映射类型与模板字面量类型

> 一句话概括：这三套类型操作符把 TypeScript 从「给已有结构贴标签」变成「在类型层做计算」——条件类型负责分支、映射类型负责结构变换、模板字面量类型负责字符串模式匹配；它们真正的难点不是语法，而是**分发语义、递归成本与可读性代价**。

预计阅读时间：大约 80 分钟

所属主题：[TypeScript 常见面试题总结](summary.md)

**版本基线**：以 **TypeScript 7.0.2** 为基线（2026-07-08 GA 的 Go 原生移植，npm `typescript@latest` 实测即 7.0.2），**TypeScript 6.0**（2026-03-23，最后一个 JS 代码库版本）作迁移对照；5.x 行为只在解释历史差异时出现并明确标注。文中「实测」指 2026-11-30 在本机以 `tsc 7.0.2`（对照 `6.0.3`）加 `--strict` 编译验证；语言行为锚点用官方 Handbook / Release Notes 与 `lib.es5.d.ts`，编译器源码锚点为 TypeScript 5.x/6.0 的 `src/compiler/checker.ts`（`getConditionalType`、`instantiateType`、`getTypeFromMappedType`、`getTemplateLiteralType`），7.0 的 Go 实现对应模块未逐行核实，凡涉 7.0 的判断以实测为准。

---

## 0. 阅读路线

| 读者 | 建议阅读 | 关注点 |
| --- | --- | --- |
| 初级（1 年内） | 1、2.1、5.1、6.1、附：一页速记 | `keyof typeof` 怎么写、条件类型和映射类型的最小可用形态 |
| 中级（1~3 年） | 2、3、4、5、6.1~6.4 | 可赋值性判定、`infer` 的四种拆法、分发开关、键重映射 |
| 高级（3 年+） | 4.5~4.6、6.5、7、9、10 | 笛卡尔积、Unicode 码点变化、递归上限与性能定位 |
| 选型/架构 | 8、9.4、10.2~10.3、11 | 类型体操该放在哪一层、什么时候用重载/运行时校验替代 |

目录：

1. [地基：五个类型操作符](#1-地基五个类型操作符)
2. [条件类型：一次可赋值性判定](#2-条件类型一次可赋值性判定)
3. [`infer`：在模式里声明未知量](#3-infer在模式里声明未知量)
4. [分布式条件类型：最容易踩的一脚](#4-分布式条件类型最容易踩的一脚)
5. [映射类型：按 key 批量改写结构](#5-映射类型按-key-批量改写结构)
6. [模板字面量类型：把字符串当结构](#6-模板字面量类型把字符串当结构)
7. [递归类型：能力与硬上限](#7-递归类型能力与硬上限)
8. [类型级计算实战](#8-类型级计算实战)
9. [性能边界](#9-性能边界)
10. [边界与代价：什么时候不该写](#10-边界与代价什么时候不该写)
11. [高频追问集](#11-高频追问集)
12. [参考资料](#12-参考资料)

---

## 1. 地基：五个类型操作符

**结论**：`keyof` 取键的联合，`typeof` 把值提升为类型，`T[K]` 按下标取值，`in` 在映射类型里遍历键，`readonly` / `?` 控制属性修饰。五个操作符单独看都很朴素，组合起来才是后面所有「类型体操」的字母表。

### 1.1 `keyof`：键的联合

```ts
type Person = { name: string; age: number };

type PersonKey = keyof Person;          // 'name' | 'age'
type PersonValue = Person[PersonKey];   // string | number
```

`keyof` 的结果随输入形态变化，这张表值得记住：

| 输入 `T` | `keyof T` | 说明 |
| --- | --- | --- |
| `{ a: 1; b: 2 }` | `'a' \| 'b'` | 字面量键 |
| `{ [k: string]: number }` | `string \| number` | 手写字符串索引签名允许数字键 |
| `{ [K in string]: number }` | `string` | 映射出来的索引只按 `string` 建（实测差异，§5.5） |
| `any` | `string \| number \| symbol` | 等价于 `keyof any` |
| `unknown` | `never` | 没有任何已知键 |
| `never` | `string \| number \| symbol` | `never` 可赋给一切，取键反而全量（实测） |
| `A \| B` | `keyof A & keyof B` | 联合取**交集** |
| `T[]` | `number \| 'length' \| 'map' \| ...` | 数组方法名也在键集合里 |

**为什么联合取交集？** 访问一个「可能是 A 也可能是 B」的值时，只有两边都存在的键才保证可读。`keyof ({ a: 1; b: 2 } | { b: 3; c: 4 })` 是 `'b'`，实测如此。这条规则直接决定了「用 `keyof` 做通用对象操作」时，联合类型会收窄到公共键。

**实践**：通用 `get` / `set` 的键参数用 `K extends keyof T`；对联合类型先 `keyof` 收窄，再决定能不能安全读写，不要把 `keyof (A | B)` 当成 `keyof A | keyof B`。

### 1.2 `typeof`：值到类型

```ts
const config = { host: 'localhost', port: 8080 };
type Config = typeof config;            // { host: string; port: number }
type ConfigKey = keyof typeof config;   // 'host' | 'port'

const routes = { home: '/', user: '/users/:id' } as const;
type RouteName = keyof typeof routes;              // 'home' | 'user'
type RoutePath = (typeof routes)[RouteName];       // '/' | '/users/:id'
```

**机制**：类型位置的 `typeof` 是「类型查询」，操作对象必须是**有值的名字**（标识符或限定名，如 `typeof ns.foo`），拿到的是该声明在类型层的样子。它不做运行时求值，也不能查询表达式（`typeof getConfig()` 非法）。

**边界/代价**：

- 没有 `as const` 时，对象属性会被**拓宽**（`'localhost'` → `string`），`keyof typeof` 就只是普通键联合，拿不到字面量值。这是「为什么我的常量表推不出联合」的第一大原因。
- `as const` 会把属性变 `readonly`。需要可变字面量时，可以 `as const` 后再用 `-readonly` 映射（§5.2），或对值显式标注、用 `satisfies` 保留检查（见 [类型系统基础](type-system-foundations.md)）。
- 自引用对象的 `typeof` 容易触发隐式 `any`（TS7022/7023），需要显式标注断环。

### 1.3 索引访问 `T[K]`

```ts
type Person = { name: string; age: number };

type Name = Person['name'];           // string
type Values = Person[keyof Person];   // string | number

type Matrix = number[][];
type Cell = Matrix[number][number];   // number

type Dict = Record<string, boolean>;
type Bool = Dict[string];             // boolean
```

**机制**：`T[K]` 要求 `K` 是 `T` 的键（或键的子集）。在泛型函数里必须写成约束形式，否则编译器无法证明 `obj[key]` 合法：

```ts
function get<T, K extends keyof T>(obj: T, key: K): T[K] {
  return obj[key];
}

const p = { name: 'ada', age: 36 };
const n = get(p, 'name'); // string
```

**边界**：

- `K` 不在 `keyof T` 里是编译错误，不是 `undefined`。
- `T[never]` 是 `never`；`T[any]` **不是**「任意属性值」，而是错误 `Type 'any' cannot be used as an index type`（实测 TS2538）。要「所有值的联合」用 `T[keyof T]`。
- 开了 `noUncheckedIndexedAccess` 后，索引签名取值会带上 `undefined`，`Dict[string]` 变 `boolean | undefined`——类型层计算结果会跟着配置变，见 [tsconfig、构建与类型性能](tsconfig-build-and-type-performance.md)。

### 1.4 `in`：只在映射类型里遍历键

```ts
type Flags = { [K in 'read' | 'write' | 'exec']: boolean };
// { read: boolean; write: boolean; exec: boolean }

type Clone<T> = { [K in keyof T]: T[K] };
```

`in` 不是 JS 的 `in` 运算符，也不能出现在普通对象类型里；它唯一的语法位置是映射类型的 `[K in ...]`。右侧可以是 `keyof T`、字面量联合、`string`、模板字面量类型或 `unique symbol`。

**实践/追问**：`[K in keyof T]` 是「复制并改造对象」的标准起点；问「映射类型会不会改原类型」时，答「不会，类型层只生成新类型，运行时没有任何动作」。

### 1.5 `readonly` 与 `?` 修饰

| 位置 | 写法 | 效果 |
| --- | --- | --- |
| 对象类型 | `readonly id: number` | 属性只读 |
| 对象类型 | `name?: string` | 可选，读取类型是 `string \| undefined` |
| 映射类型 | `+readonly` / `-readonly` | 加 / 去只读（默认保留） |
| 映射类型 | `+?` / `-?` | 加 / 去可选（默认保留） |

```ts
type User = { readonly id: number; name?: string };

type Mutable<T> = { -readonly [K in keyof T]: T[K] };
type Concrete<T> = { [K in keyof T]-?: T[K] };

type M = Mutable<User>;   // { id: number; name?: string }
type C = Concrete<User>;  // { id: number; name: string }
```

**注意 `-?` 的副作用**：它不只去掉 `?`，还会把 `undefined` 从值类型里剔掉。实测 `Required<{ a?: string }>['a']` 是 `string`，不是 `string | undefined`；`C` 的注释 `{ id: number; name: string }` 与实测一致。做「可选转必选」时不要假设 `undefined` 会保留，它与 `exactOptionalPropertyTypes` 的语义相关，详见 [tsconfig、构建与类型性能](tsconfig-build-and-type-performance.md)。

### 1.6 `keyof typeof` 的组合速查

| 需求 | 写法 | 结果 |
| --- | --- | --- |
| 常量对象的键 | `keyof typeof config` | `'host' \| 'port'` |
| 常量对象的值联合 | `(typeof config)[keyof typeof config]` | `string \| number` |
| 字面量键 + 字面量值 | `as const` 后再 `keyof typeof` | 精确字面量 |
| 用对象模拟枚举 | `keyof typeof Status` + `(typeof Status)[keyof typeof Status]` | 键联合 / 值联合 |
| 从函数返回值取类型 | `ReturnType<typeof fn>` | 返回类型 |

**实践**：`as const` + `typeof` 是「用值定义类型」的标准姿势——路由表、i18n key、状态机配置都适用。它比手写两份（一份值、一份类型）更不容易漂移。

**追问：`keyof` 联合为什么是交集？** 因为联合类型的值只保证共有成员存在；用 `keyof` 取「所有成员都可能有的键」，自然只剩公共部分。这也解释了 `Object.keys` 在泛型里返回 `string[]` 而不是 `(keyof T)[]`——运行时无法保证只有声明过的键。

---

## 2. 条件类型：一次可赋值性判定

**结论**：`T extends U ? X : Y` 问的不是「T 和 U 是否相等」，而是「T 能否赋值给 U」。它只有两个分支，没有「部分匹配」；所有反直觉行为（`any` 出两个分支、`never` 消失、`boolean` 拆开）都源自这一条。

### 2.1 可赋值性，而不是相等

```ts
type A = { a: 1; b: 2 } extends { a: 1 } ? true : false;      // true
type B = { a: 1 } extends { a: 1; b?: 2 } ? true : false;      // true
type C = 'a' extends string ? true : false;                    // true
type D = string extends 'a' ? true : false;                    // false
```

**机制**：条件类型调用的是与变量赋值、函数实参相同的可赋值性关系（`isTypeAssignableTo`），包含结构化比较、可选属性、函数型变等规则。所以「成员多的可以赋给成员少的」（width subtyping），「可选属性视为可以缺省」，`{ a: 1 }` 能赋给 `{ a: 1; b?: 2 }`。

**推论**：条件类型**无法表达「类型恰好相等」**。社区常用的 `Equal` 借用了「泛型函数签名恒等」的技巧：

```ts
type Equal<X, Y> =
  (<T>() => T extends X ? 1 : 2) extends (<T>() => T extends Y ? 1 : 2)
    ? true
    : false;

type E1 = Equal<any, unknown>;   // false（互相可赋值，但不是同一类型）
type E2 = Equal<'a', string>;    // false
```

两个函数类型只有在参数与返回被视为同一类型时才互相可赋值，因此它比「双向 `extends`」更严格，能区分 `any` 与 `unknown` 这类「互相可赋值但不同」的类型。代价是它依赖编译器内部的身份判定，属于**测试工具**而非业务类型。类型测试的工程用法（选 `expect-type` 还是 `tsd`、断言组织与 CI）见 [内置工具类型与类型级编程实战](utility-types-and-type-patterns.md)，本文只保留 `Equal` 的推导，避免同一实现两处漂移。

### 2.2 `never`：分发时的特例

```ts
type IsNever<T> = T extends never ? true : false;

type R1 = IsNever<never>;                        // never ← 不是 true
type R2 = [never] extends [never] ? true : false; // true
```

**机制**：当被检查的是裸类型参数、实参是 `never`（空联合）时，分发产生**零个**分支结果；零个结果的联合仍是 `never`。而在非泛型位置，`never extends string ? 1 : 2` 是普通判定，走 true 分支（实测为 `1`）。

**边界**：这就是 `Exclude<never, X>` 仍是 `never`、`ReturnType<never>` 是 `never` 的原因。写 `IsNever`、`IsAny`、`IsUnion` 这类工具时，必须用元组把参数包起来，否则会得到「永远 never」的假工具。

### 2.3 `any` 与 `unknown`

| 表达式 | 结果 | 原因 |
| --- | --- | --- |
| `any extends string ? 1 : 2` | `1 \| 2` | `any` 与任何类型都「兼容」，两个分支都成立 |
| `any extends never ? 1 : 2` | `1 \| 2` | 同上，`never` 也不例外（实测） |
| `unknown extends string ? 1 : 2` | `2` | `unknown` 只与 `any` / `unknown` 兼容 |
| `unknown extends any ? 1 : 2` | `1` | 任何类型都可赋给 `any` |
| `string extends any ? 1 : 2` | `1` | — |
| `string extends unknown ? 1 : 2` | `1` | 任何类型都可赋给 `unknown` |
| `never extends string ? 1 : 2` | `1` | 非泛型位置，普通判定 |

**机制**：`any` 在类型关系里是「双向都成立」的万能类型，条件类型对 `any` 会保留两个分支的联合，而不是随便选一个。这条性质被用来实现 `IsAny`：

```ts
type IsAny<T> = 0 extends 1 & T ? true : false;
type A = IsAny<any>;    // true（any 会污染交叉类型）
type B = IsAny<unknown>; // false
```

**实践**：库的类型工具里，入口处先用 `IsAny<T>` 短路，能避免 `any` 悄悄把整个工具的输出变成 `any`/联合。

### 2.4 嵌套条件与可读性

条件类型写成「else if 链」是常见做法，缩进规则是「每个 `:` 后换行、多缩进一级」：

```ts
type KindOf<T> =
  T extends string ? 'string'
  : T extends number ? 'number'
  : T extends boolean ? 'boolean'
  : T extends readonly unknown[] ? 'array'
  : 'object';
```

超过三四层就该换写法：

```ts
// ① 查表：值类型 → 标签
type KindMap = { string: 'string'; number: 'number'; boolean: 'boolean' };
type KindOf2<T extends keyof KindMap> = KindMap[T];

// ② 每个分支起名，避免错误信息里出现巨型内联类型
type ParseStringResult = { kind: 'string'; value: string };
type ParseNumberResult = { kind: 'number'; value: number };
type ParseResult<T> = T extends string
  ? ParseStringResult
  : T extends number
    ? ParseNumberResult
    : never;
```

**边界/代价**：条件类型是**声明式但不可调试**的——没有断点、没有日志，只能靠 hover 和「故意赋错类型读报错」。嵌套越深，错误位置越容易漂移到使用点，而不是定义点。生产代码里「一层条件 + 一个映射」是常见上限，再复杂就抽成命名类型或改用重载。

**追问：条件类型能替代函数重载吗？** 只能替代「返回值随输入类型变化」的一部分场景。重载在调用点可读、错误信息指向具体签名；条件类型在实现里集中，但推断失败时几乎无法定位。库作者常用条件类型保证 API 内部一致，业务代码优先重载。

---

## 3. `infer`：在模式里声明未知量

**结论**：`infer` 只能出现在条件类型 `extends` 的右侧，语义是「这个位置的类型未知，先起个名字，匹配成功后在 true 分支里使用」。它匹配的是**结构**，所以函数、数组、Promise、构造函数、字符串都能拆。

### 3.1 四个最常见位置

```ts
type MyReturnType<T> = T extends (...args: any[]) => infer R ? R : never;
type MyParameters<T> = T extends (...args: infer P) => any ? P : never;
type ElementOf<T> = T extends readonly (infer E)[] ? E : never;
type Unwrap<T> = T extends Promise<infer U> ? U : never;

declare function f(a: string, b: number): boolean;
type R = MyReturnType<typeof f>;   // boolean
type P = MyParameters<typeof f>;   // [a: string, b: number]
type E = ElementOf<string[]>;      // string
type U = Unwrap<Promise<number>>;  // number
```

**机制**：匹配函数类型时，参数位置与返回位置分别建立推断候选；`any[]` 让任意参数列表都能匹配。库实现里通常写 `(...args: any[])` 而不是 `unknown[]`，因为参数是逆变位置，`unknown[]` 可能拒绝某些具体函数签名。

**边界**：

- `infer` 只做类型层解构，不检查函数体，也不覆盖全部重载。
- **重载函数只取最后一个签名**。实测：

```ts
declare function ov(x: string): number;
declare function ov(x: number): string;

type Last = ReturnType<typeof ov>; // string ← 最后一个重载
```

标准库的 `Parameters` / `ReturnType` 都只反映最后一个重载；要覆盖全部重载，需要额外的类型技巧或直接为每个重载声明类型别名。

### 3.2 多 `infer` 与递归

```ts
type Head<T extends readonly unknown[]> =
  T extends readonly [infer H, ...unknown[]] ? H : never;

type Tail<T extends readonly unknown[]> =
  T extends readonly [unknown, ...infer R] ? R : never;

type DeepAwaited<T> = T extends Promise<infer U> ? DeepAwaited<U> : T;

type H = Head<[1, 2, 3]>;              // 1
type T2 = Tail<[1, 2, 3]>;             // [2, 3]
type D = DeepAwaited<Promise<Promise<number>>>; // number
```

**同一个 `infer` 名出现多次时，候选合并成联合，而不是要求相等**：

```ts
type Same<T> = T extends [infer U, infer U] ? U : never;
type S1 = Same<[1, 1]>; // 1
type S2 = Same<[1, 2]>; // 1 | 2 ← 不是 never（实测）
```

### 3.3 协变与逆变：并集还是交集

| `infer` 出现的位置 | 例子 | 从 `A \| B` 推断 |
| --- | --- | --- |
| 协变（返回值、只读属性、数组元素） | `Box<infer U>`、`() => infer R` | 并集 `A \| B` |
| 逆变（函数参数） | `(x: infer P) => void` | 交集 `A & B`（且要先关闭分发） |

```ts
type Box<T> = { value: T };
type Unbox<T> = T extends Box<infer U> ? U : never;
type R1 = Unbox<Box<string> | Box<number>>; // string | number

type Fn = ((x: { a: 1 }) => void) | ((x: { b: 2 }) => void);
type P1<T> = T extends (x: infer P) => void ? P : never;      // { a: 1 } | { b: 2 }
type P2<T> = [T] extends [(x: infer P) => void] ? P : never;  // { a: 1 } & { b: 2 }
```

**机制**：协变位置是「每个成员都能产出一个值」，合并取并；逆变位置是「调用方可能传入任一成员的参数」，只有交集才安全。`P1` 之所以得到并集，是因为 `T` 是裸类型参数，**先被分发成两支**，分发发生在逆变合并之前——这正是 §4 要讲的规则。

### 3.4 `infer ... extends`（TS 4.7）

4.7 允许在 `infer` 上直接写约束，省掉一层嵌套条件：

```ts
// 4.7 之前：先推断，再判断
type FirstStringOld<T> =
  T extends [infer S, ...unknown[]]
    ? S extends string ? S : never
    : never;

// 4.7 起：约束写在 infer 上
type FirstString<T> =
  T extends [infer S extends string, ...unknown[]] ? S : never;

type A = FirstString<['a', 2]>; // 'a'
type B = FirstString<[1, 2]>;   // never
```

约束失败时走 **false 分支**（上例是 `never`），不是报错。这在模板字面量里尤其顺手：

```ts
type NumPart<S extends string> = S extends `${infer N extends number}` ? N : never;
type N = NumPart<'42'>;   // 42
type N2 = NumPart<'42px'>; // never
```

### 3.5 构造函数

```ts
type CtorArgs<T> = T extends abstract new (...args: infer P) => any ? P : never;

class Svc {
  constructor(public name: string, private n: number) {}
}

type Args = CtorArgs<typeof Svc>; // [name: string, n: number]
```

`abstract new` 同时匹配抽象类与普通类；`new` 只匹配可实例化的构造器。注意 `typeof Svc` 取的是**构造器（静态侧）**，`Svc` 本身是实例类型。

### 3.6 递归 `infer`

`infer` 递归是「类型层解析器」的基础，例如把嵌套数组拍平：

```ts
type Flatten<T> = T extends readonly (infer U)[] ? Flatten<U> : T;

type F1 = Flatten<number[][][]>;        // number
type F2 = Flatten<(string | number)[]>; // string | number
```

**边界/代价**：每递归一层就多一次实例化，深度受 §7 的上限约束；对联合输入，每层还会分发，规模可能按乘积增长。写递归 `infer` 前先估算「深度 × 每层分支」。

**追问：`infer` 能用在非条件类型里吗？** 不能。`infer` 只在条件类型的 `extends` 右侧有定义，单独写 `type X = infer U` 是语法错误。它的生命周期仅限该条件类型：匹配成功后在 true 分支可见，失败则不可见。

---

## 4. 分布式条件类型：最容易踩的一脚

**结论**：当被检查的类型是**裸类型参数**、且实参是联合时，条件类型会对联合的每个成员分别求值，再把结果联合起来。想关闭分发，用元组把参数包起来。

### 4.1 什么算「裸」

```ts
type Dist<T> = T extends any ? [T] : never;
type A = Dist<'a' | 'b'>; // ['a'] | ['b']

type NoDist<T> = [T] extends [any] ? [T] : never;
type B = NoDist<'a' | 'b'>; // ['a' | 'b']
```

| 写法 | 是否分发 | 原因 |
| --- | --- | --- |
| `T extends U` | 是 | `T` 是裸类型参数 |
| `T['k'] extends U` | 否 | 做了索引访问，不再是裸参数 |
| `[T] extends [U]` | 否 | 比较对象变成了元组 |
| `Promise<T> extends Promise<U>` | 否 | 外面包了构造器 |
| `T & {} extends U` | 否 | 交叉后不是裸参数 |
| `keyof T extends U` | 否 | 取键后是新的联合 |

### 4.2 `T extends any` 的用途

它是「对联合每个成员做映射」的最小写法，也是很多高级工具的骨架：

```ts
type UnionToIntersection<U> =
  (U extends any ? (x: U) => void : never) extends (x: infer I) => void
    ? I
    : never;

type I = UnionToIntersection<{ a: 1 } | { b: 2 }>; // { a: 1 } & { b: 2 }
```

**机制**：第一段把联合的每个成员变成函数参数的**逆变位置**，得到 `((x: {a:1}) => void) | ((x: {b:2}) => void)`；第二段从联合函数里推断参数，逆变合并成交集。这是「联合转交叉」「取重载最后一个签名」等技巧的基础。

### 4.3 `[T] extends [U]` 为什么能关闭分发

因为被检查的已经是**元组类型** `[T]`，不是裸参数。联合 `'a' | 'b'` 被塞进元组后是 `['a' | 'b']`，只与 `[U]` 比较一次。

代价是语义变了：从「每个成员分别满足 U」变成「整个联合能否赋给 U」。这两个语义在 `never`、`any`、`boolean` 上差异巨大：

```ts
type IsNever<T> = [T] extends [never] ? true : false;
type IsUnion<T, U = T> = T extends any ? ([U] extends [T] ? false : true) : never;

type A = IsNever<never>;      // true
type B = IsUnion<'a' | 'b'>;  // true
type C = IsUnion<'a'>;        // false
```

`IsUnion` 的写法值得拆解：外层 `T extends any` 故意分发，进入每个成员后，用 `[U] extends [T]` 检查「原始联合是否整体可赋给这个成员」——只有单成员联合才成立，所以多成员时得到 `true`。

### 4.4 `never` 不分发

空联合没有成员可分，结果是 `never`，而不是「所有成员都失败」的 false 分支。这就是 §2.2 的 `IsNever<never> === never`。**推论**：任何依赖分发做过滤的工具（`Exclude`、`Extract`、自定义 `Filter`），传入 `never` 都会得到 `never`，这通常是符合预期的，但如果你写的是「对 never 返回默认值」的工具，就会静默失效。

### 4.5 联合分发导致的「非预期笛卡尔积」

```ts
type Pairwise<A, B> = A extends any ? (B extends any ? [A, B] : never) : never;

type P = Pairwise<'a' | 'b', 1 | 2>;
// ['a', 1] | ['a', 2] | ['b', 1] | ['b', 2]  ← 4 个，不是 2 个
```

两处裸参数各自分发，结果规模是**乘积**。常见的 bug 是「想写 A 与 B 的一一对应，却写出了所有组合」：

```ts
// 想要：{ a: 1 } | { b: 2 } 这样的配对
// 实际：所有 A × B 组合
type AllPairs<A extends string, B extends number> =
  A extends any ? (B extends any ? Record<A, B> : never) : never;
```

**修法**：

- 只让一处分发：另一处用 `[B]` 包住；
- 用映射类型按 key 对齐：`{ [K in keyof A]: [K, B[K]] }`；
- 先把联合转成对象/元组，再逐项映射。

### 4.6 `boolean` 是 `true | false`

```ts
type YesNo<T> = T extends true ? 'yes' : 'no';
type R = YesNo<boolean>; // 'yes' | 'no' ← 不是 'no'

type YesNoStrict<T> = [T] extends [true] ? 'yes' : 'no';
type R2 = YesNoStrict<boolean>; // 'no'
```

`boolean` 在类型层就是 `true | false` 的联合，所以任何 `T extends true` 都会拆成两支。业务上「开关字段」用 `boolean` 做条件判断时，若期望「只有确定为 `true` 才算」，必须用 `[T] extends [true]`；如果期望「布尔都算」，那就直接写 `T extends boolean`，而不是依赖 `extends true` 的直觉。

**实践/追问**：手写 `IsUnion<T>`；解释 `Exclude<T, U>` 为什么能过滤联合——它的定义是 `T extends U ? never : T`，裸参数分发，命中者变 `never` 后被联合吸收。

---

## 5. 映射类型：按 key 批量改写结构

**结论**：`{ [K in keyof T]: ... }` 遍历 `T` 的键生成新对象类型；当约束是裸 `keyof T` 时是**同态**映射，自动保留 `readonly` 与 `?`；`as` 子句（TS 4.1）能重命名或过滤键。

### 5.1 基本形态

```ts
type Clone<T> = { [K in keyof T]: T[K] };
type Nullable<T> = { [K in keyof T]: T[K] | null };
type Flags = { [K in 'read' | 'write']: boolean };
type ByString = { [K in string]: number }; // 等价于索引签名
```

键的来源可以是 `keyof T`、字面量联合、`string`、模板字面量类型或 `unique symbol`。

### 5.2 同态与修饰符

```ts
type User = { readonly id: number; name?: string; age: number };

type Mutable<T> = { -readonly [K in keyof T]: T[K] };
type Required2<T> = { [K in keyof T]-?: T[K] };
type Optional<T> = { [K in keyof T]+?: T[K] };
```

**「同态」的判定**：约束必须是裸 `keyof T`，或者一个约束为 `keyof T` 的类型参数（标准库 `Pick<T, K extends keyof T> = { [P in K]: T[P] }` 属于后者，因此保留修饰符）。一旦约束被加工过，就不再同态：

```ts
type Pick4<T> = { [P in keyof T & string]: T[P] };

// 实测 Pick4<User>：
// { id: number; name: string | undefined; age: number }
// readonly 与 ? 都丢失；name 变成必选，且 undefined 留在值类型里
```

这是「自己写的 `Pick` 变体为什么丢修饰符」的常见根因——标准库 `Pick` 的约束是类型参数 `K extends keyof T`，属于同态；一旦你把它改成 `keyof T & string` 之类的加工形式，就不再同态。修法：用标准库 `Pick`，或显式写 `+?` / `+readonly`，不要依赖「看起来差不多」的约束能保留修饰符。

### 5.3 `as` 键重映射（TS 4.1）

```ts
type Getters<T> = {
  [K in keyof T as `get${Capitalize<string & K>}`]: () => T[K];
};

type G = Getters<{ name: string; age: number }>;
// { getName: () => string; getAge: () => number }
```

`as never` 用来**删除键**，这是「按值类型过滤属性」的标准写法：

```ts
type OmitByType<T, U> = {
  [K in keyof T as T[K] extends U ? never : K]: T[K];
};

type R = OmitByType<{ a: string; b: number; c: boolean }, number>;
// { a: string; c: boolean }
```

**边界**：

- 多个键映射到同一个键时，**值类型合并为联合**，不是后者覆盖。实测 `{ [K in 'a' | 'b' as 'x']: K }` 的 `x` 是 `'a' | 'b'`。需要确定性结果，就保证 `as` 的输出键唯一。
- `as` 里做字符串加工时，键要先 `string & K` 去掉 `symbol` / `number`，否则 `Capitalize` 不接受。
- `as` 子句让映射在视觉上更长，但仍然是同态的：`{ [K in keyof T as K]: T[K] }` 会保留 `readonly` / `?`（实测）。

### 5.4 映射联合 vs `Record`

```ts
type U = { a: 1 } | { b: 2 };
type PU = Partial<U>;   // { a?: 1 } | { b?: 2 } ← 同态映射对联合分发

type R = Record<'a' | 'b', number>; // { a: number; b: number }
```

| 维度 | 映射类型 | `Record<K, V>` |
| --- | --- | --- |
| 键来源 | 任意 `in` 右侧 | `K extends keyof any` |
| 可选性 | 可用 `?` | 全部必选 |
| 值随键变化 | `T[K]` 可逐键不同 | 所有键同一个 `V` |
| 联合输入 | 同态时按成员分发 | 只按 `K` 建对象 |
| 本质 | 结构变换 | `{ [P in K]: V }` 的别名 |

`Record<string, T>` 生成索引签名；`Record<'a' | 'b', T>` 生成具体键。`Record` 表达不了「键可选」或「值随键变化」，后者必须用映射。

### 5.5 索引签名与映射的交互

```ts
type ByString = { [K in string]: number };
type Written = { [k: string]: number };
```

两者结构上可互相赋值，但 `keyof` 不同（实测）：

```ts
type K1 = keyof Written;  // string | number
type K2 = keyof ByString; // string
```

手写 `[k: string]` 允许数字键（数字会被转成字符串），映射出来的 `[K in string]` 只按 `string` 建索引。这类差异不会报错，只会在 `keyof` 参与后续计算时体现。

其余交互点：

- **同态映射保留索引签名**：`{ [K in keyof T]: T[K] }` 作用在带索引签名的 `T` 上，结果仍有索引签名。
- **模板字面量索引签名**（TS 4.4）：`{ [k: \`data-${string}\`]: string }` 可以只允许 `data-*` 键；`keyof` 直接就是 `` `data-${string}` ``。
- **映射里不能写方法简写**：`{ [K in 'a'](): void }` 是语法错误，要写属性函数 `{ [K in 'a']: () => void }`（实测）。
- **`Record<string, unknown>` 不是万能对象约束**：没有索引签名的 `interface` 不满足它，而对象类型别名满足（实测）。需要「任意对象」参数时用 `object`，不要拿 `Record<string, unknown>` 当 `object` 用。

---

## 6. 模板字面量类型：把字符串当结构

**结论**：`` `...${T}...` `` 在类型层做字符串拼接与模式匹配；联合在插值位展开成笛卡尔积；配合 `infer` 可以解析路由、单位、事件名。TS 7.0 起按 **Unicode 码点**处理，不再拆代理对（H12）。

### 6.1 拼接与联合展开

```ts
type Greeting = `hello ${'world'}`; // 'hello world'

type Color = 'red' | 'blue';
type Fish = `${Color | 'big'} fish`; // 'red fish' | 'blue fish' | 'big fish'

type Axis = 'x' | 'y';
type Dir = 'left' | 'right';
type Move = `${Axis}-${Dir}`; // 'x-left' | 'x-right' | 'y-left' | 'y-right'
```

**机制**：模板字面量类型对每个插值位的联合做**笛卡尔积**。两个各 10 成员的插值位就是 100 个字符串字面量，三个就是 1000 个——这是模板类型体积膨胀的根源，也是 §9 性能问题的常见来源。

**边界**：插值位只接受 `string | number | bigint | boolean | null | undefined` 的字面量类型；普通 `string` 会得到宽泛的 `` `prefix${string}` ``，无法枚举。

### 6.2 内置字符串工具类型

| 工具 | 作用 | 例 |
| --- | --- | --- |
| `Uppercase<S>` | 全大写 | `Uppercase<'ab'>` → `'AB'` |
| `Lowercase<S>` | 全小写 | `Lowercase<'AB'>` → `'ab'` |
| `Capitalize<S>` | 首字母大写 | `Capitalize<'foo'>` → `'Foo'` |
| `Uncapitalize<S>` | 首字母小写 | `Uncapitalize<'Foo'>` → `'foo'` |

四个都是编译器内置的 intrinsic 类型，**对联合分发**：

```ts
type A = Uppercase<'a' | 'b'>;        // 'A' | 'B'
type B = Capitalize<'foo' | 'bar'>;   // 'Foo' | 'Bar'
```

**边界**：对宽泛的 `string` 调用返回 `string`，不会展开；所以 `Capitalize<K>` 只有在 `K` 是字面量联合时才有意义。大小写转换遵循运行时 `toUpperCase` / `toLowerCase` 的语义，个别字符转换后长度会变（例如德语 `ß` → `SS`），做定长字符串校验时要留意。

### 6.3 模式匹配 `infer`

**路由参数**：

```ts
type RouteParams<S extends string> =
  S extends `${string}:${infer P}/${infer Rest}` ? P | RouteParams<`/${Rest}`>
  : S extends `${string}:${infer P}` ? P
  : never;

type P = RouteParams<'/users/:id/posts/:postId'>; // 'id' | 'postId'
```

第一个分支匹配「冒号 + 参数名 + `/` + 剩余」，把剩余重新加上 `/` 递归；第二个分支收尾最后一个参数。

**CSS 单位**：

```ts
type Unit = 'px' | 'rem' | 'em';
type Length = `${number}${Unit}`;

const a: Length = '1.5rem';
// @ts-expect-error 单位不在集合里
const b: Length = '10vh';
```

**边界（实测）**：`${number}` 不是严格数字语法，它按「字符串能否被转成 number」判断，因此接受 `'0x10'`、`' 1'`、`'1.'`、`'.5'`、`'+1'`，却拒绝 `'NaN'`、`'Infinity'`、`'1_000'`。所以 `${number}px` 只能做粗筛，真正的格式校验仍要运行时（见 [运行时边界与校验](runtime-boundary-and-validation.md)）。

**事件名**：

```ts
type EventMap = { click: MouseEvent; focus: FocusEvent };

type HandlerName<K extends keyof EventMap> = `on${Capitalize<K>}`;
type H = HandlerName<'click' | 'focus'>; // 'onClick' | 'onFocus'

type EventOf<S extends string> = S extends `on${infer E}` ? Uncapitalize<E> : never;
type E = EventOf<'onClick'>; // 'click'
```

前者把事件名映射成 `onXxx` 属性名，后者把 `onXxx` 反解回事件名，合起来可以约束「注册与触发必须成对」。

### 6.4 递归 `Split` / `Join` / `Replace`

```ts
type Split<S extends string, D extends string> =
  S extends `${infer H}${D}${infer T}` ? [H, ...Split<T, D>] : [S];

type Join<T extends readonly string[], D extends string> =
  T extends readonly [infer F extends string, ...infer R extends string[]]
    ? R extends [] ? F : `${F}${D}${Join<R, D>}`
    : '';

type ReplaceAll<S extends string, F extends string, To extends string> =
  F extends '' ? S
  : S extends `${infer A}${F}${infer B}` ? `${A}${To}${ReplaceAll<B, F, To>}`
  : S;

type S1 = Split<'a,b,c', ','>;       // ['a', 'b', 'c']
type J1 = Join<['a', 'b', 'c'], '-'>; // 'a-b-c'
type R1 = ReplaceAll<'a-b-c', '-', '_'>; // 'a_b_c'
```

**边界**：

- **惰性匹配**：模板里的第一个 `infer` 取**最短**匹配，所以 `Split` 按第一个分隔符切分。实测 `S extends \`${infer A}-${infer B}\`` 对 `'a-b-c'` 得 `['a', 'b-c']`。
- **空分隔符要特判**：`Split<'abc', ''>` 得到 `['a', 'b', 'c', '']`（末尾多一个空串，实测），不是「按字符切」的直觉结果；`ReplaceAll` 的 `F = ''` 会无限匹配，必须先 `F extends '' ? S` 短路。
- **没有正则**：模板字面量只能做字面前缀/后缀/分隔符匹配，没有 `.*`、字符类、回溯。需要正则语义就只能上运行时。
- **每段一层递归**：`Split` 的结果元组用 `[H, ...R]` 构造，是**非尾递归**，段数一多就触顶（§7）。

### 6.5 TS 7.0：按 Unicode 码点处理（H12）

官方 7.0 发布说明的原话：

> TypeScript 7.0 now treats Unicode code points more naturally when inferring from template literal types.
>
> This is a breaking change for type-level string manipulation that intentionally modeled UTF-16 code units, such as some string `Length` utilities.

含义：过去模板字面量推断沿用 JS 的 UTF-16 索引语义，`"😀"` 会被拆成代理对的两半；7.0 起按码点整体匹配。实测对照：

```ts
type HeadTail<S extends string> =
  S extends `${infer H}${infer T}` ? [H, T] : never;

type Count<S extends string, Acc extends unknown[] = []> =
  S extends `${string}${infer R}` ? Count<R, [...Acc, 0]> : Acc['length'];
```

| 表达式 | TypeScript 6.0.3 | TypeScript 7.0.2 |
| --- | --- | --- |
| `HeadTail<'😀abc'>` | `['\ud83d', '\ude00abc']` | `['😀', 'abc']` |
| `Count<'😀'>` | `2` | `1` |

**影响面**：

- 所有「按 UTF-16 码元数长度」的类型工具（定长字符串校验、padding、slice、`Length`、按码元切分的解析器）结果会变。这不是修 bug，而是**语义基线换了**。
- 6.x 下 `HeadTail` 产出的 `'\ud83d'` 是孤立代理项：类型上合法，但运行时无法正常显示或比较，这类结果本来就是「实现细节泄漏」。
- 7.0 的类型层长度对齐的是**码点迭代**（`[...'😀'].length === 1`），而运行时 `'😀'.length === 2`。**类型层与 `String.prototype.length` 从此不一致**，依赖两者相等的代码要重新审视。
- 依赖旧行为的测试快照需要更新：`expect-type`、直接 `tsc` 的类型断言等。**`tsd` 是例外**——`tsd@0.33` 依赖 `@tsd/typescript@^5.9.2`，用 5.9 检查器跑断言，既不受 7.0 码点变化影响，也测不到 7.0 语义；要验证本条迁移必须用 7.0 的 `tsc`。CI 要固定 TypeScript 版本，避免 6→7 升级时类型输出无声变化。
- 迁移细节与编译器整体变化见 [TypeScript 7：原生编译器与迁移](typescript-7-native-and-migration.md)。

### 6.6 模板字面量类型的边界

- 只存在于编译期，不能用来解析运行时用户输入；它约束的是「调用方传进来的字面量」。
- 缺少 `as const` 时字面量被拓宽，模式匹配直接失效。
- 多个联合插值位会做笛卡尔积，联合一大，类型体积和 IDE 负担都会上去。
- 模板字面量类型不能替代运行时校验：`\`${number}\`` 连 `'0x10'` 都接受，金额、ID、URL 这类格式必须运行时兜底。

---

## 7. 递归类型：能力与硬上限

**结论**：递归条件类型能做字符串解析、深度变换，但受**实例化深度**与**联合规模**两个上限约束。TS 4.5 的尾递归消除能把可用深度从几十层提到约一千层，但仍有顶。

### 7.1 求值流程与深度上限

```mermaid
flowchart TD
    A["遇到 T extends U ? X : Y"] --> B{"T 是裸类型参数<br/>且实参是联合？"}
    B -- 是 --> C["对每个成员 M 分别求值<br/>结果取联合"]
    B -- 否 --> D["做一次可赋值性检查<br/>T 能否赋给 U"]
    D --> E{"可赋值？"}
    E -- 是 --> F["求值 X 分支<br/>infer 在此绑定"]
    E -- 否 --> G["求值 Y 分支"]
    C --> H["合并 M1 结果 | M2 结果 | ..."]
    F --> I["返回"]
    G --> I
    H --> I
```

递归就发生在上图的「求值 X/Y 分支」里再次遇到条件类型。编译器为每次嵌套实例化维护深度计数，超过上限就主动放弃：

```
error TS2589: Type instantiation is excessively deep and possibly infinite.
```

**机制**：checker 同时限制**实例化深度**（嵌套层数，约 100 层）与**实例化总量**（百万级）。每个嵌套的条件类型、映射类型、索引访问实例化都计数，所以「递归 100 次」不等于「深度 100」——一个递归层里套两个类型操作就可能吃掉两层额度。

实测（TS 7.0.2，同一累加器改写成两种形态）：

| 形态 | 40 层 | 45 层 | 90 层 | 996 层 | 1000 层 |
| --- | --- | --- | --- | --- | --- |
| 非尾递归 `[0, ...NTuple<N>]` | ✅ | ❌ TS2589 | ❌ | — | — |
| 尾递归 `TTup<N>` | — | — | — | ✅ | ❌ TS2589 |

`6.0.3` 在同样输入上报错位置一致，说明这条上限不是 7.0 引入的。

### 7.2 尾递归消除（TS 4.5）

**结论**：如果条件类型的递归调用**就是某个分支的整个返回值**（不被拼接、不被包进数组、不被联合消费），TS 4.5 起会做尾递归消除，不再为每层保留中间实例化，可用深度大幅提升。

```ts
// 非尾递归：递归结果被模板拼接消费
type RepeatBad<S extends string, N extends number, Acc extends unknown[] = []> =
  Acc['length'] extends N ? S : `${S}${RepeatBad<S, N, [...Acc, 0]>}`;

// 尾递归：递归调用就是分支的返回值，工作挪进参数
type Repeat<S extends string, N extends number, Out extends string = '', Acc extends unknown[] = []> =
  Acc['length'] extends N ? Out : Repeat<S, N, `${Out}${S}`, [...Acc, 0]>;
```

**改写口诀**：「把已经算出的部分放进累加器参数，让递归调用裸奔返回」。官方 4.5 说明只定性描述为「much more generous」，没有给具体数字；本机实测 `Repeat<'a', 900>` 通过、`Repeat<'a', 1000>` 报 TS2589（元组版 `TTup` 实测 996 通过、1000 失败）。

```mermaid
flowchart TD
    A["Build&lt;3&gt;"] --> B["Build&lt;3, []&gt;"]
    B -->|"length 0 ≠ 3：继续"| C["Build&lt;3, [0]&gt;"]
    C -->|"length 1 ≠ 3：继续"| D["Build&lt;3, [0,0]&gt;"]
    D -->|"length 2 ≠ 3：继续"| E["Build&lt;3, [0,0,0]&gt;"]
    E -->|"length 3 = 3：命中基线"| F["返回 [0,0,0]"]
    F -.->|"尾位置直接返回<br/>不构造中间结果"| G["调用方拿到最终类型"]
```

上图的形态是尾递归：每次调用只把「新累加器」交给下一次，基线命中后原样返回，编译器可以复用同一个实例化帧。若写成 `[0, ...Build<...>]`，每层都要等内层返回后再拼装，栈式展开，深度很快耗尽。

### 7.3 递归 × 联合 = 分布爆炸

```ts
type Flatten<T> = T extends readonly (infer U)[] ? Flatten<U> : T;
```

单看是线性递归，但每一层的输入如果是联合，就会在该层分发；下一层的每个结果又可能是联合。成本大致是 `每层分支数 ^ 深度`。`Path<T>`（§8.3）是典型：每层键数相乘，三层、每层 8 个键就能生成几百个字符串字面量。

### 7.4 改写策略：累加器、分治、深度预算

| 策略 | 做法 | 适用 |
| --- | --- | --- |
| 累加器（尾递归） | 把中间结果放进参数，递归调用直接返回 | 字符串/元组线性遍历 |
| 分治 | 先把输入切成两半，分别递归再合并 | 深度大但每层可分割的结构 |
| 深度预算 | 显式传一个递减的计数器，到 0 返回保守类型 | 深层对象变换（`DeepReadonly`/`DeepPartial`） |
| 规模上限 | 先用 `T extends { length: infer L }` 之类判断规模，超限走 fallback | 用户输入不可控的库 |

深度预算的写法：

```ts
type Prev = [never, 0, 1, 2, 3, 4, 5, 6, 7, 8, 9];

type DeepReadonly<T, D extends number = 5> =
  D extends 0 ? T
  : T extends (...args: any[]) => any ? T
  : T extends object ? { readonly [K in keyof T]: DeepReadonly<T[K], Prev[D]> }
  : T;

type R = DeepReadonly<{ a: { b: { c: string } } }>;
// { readonly a: { readonly b: { readonly c: string } } }
```

`Prev[D]` 在 `D` 为 0 时已在上一行短路，所以不会越界。这类「预算」不能提高上限，但能把「编译直接报错」换成「截断到保守类型」，对库的可用性更友好。

---

## 8. 类型级计算实战

每个例子都按「用途 → 实现 → 代价」给，重点不是炫技，而是判断**值不值得**。

### 8.1 `Add` / `Subtract`：用元组长度做算术

```ts
type Build<N extends number, Acc extends unknown[] = []> =
  Acc['length'] extends N ? Acc : Build<N, [...Acc, unknown]>;

type Add<A extends number, B extends number> =
  [...Build<A>, ...Build<B>]['length'];

type Sub<A extends number, B extends number> =
  Build<A> extends [...Build<B>, ...infer Rest] ? Rest['length'] : never;

type A1 = Add<3, 4>;   // 7
type S1 = Sub<10, 3>;  // 7
type S2 = Sub<3, 10>;  // never
```

**用途**：类型层校验索引不越界、分页偏移、固定长度元组的长度约束。

**代价与边界（实测）**：

- 成本是 O(A+B) 次实例化；`A + B` 超过约 996 就会触顶（实测 `Build<996>` 通过、`Build<1000>` 报 TS2589）。
- `Add<-1, 2>` 无限递归直到 TS2589——负数无法用元组长度表示。
- `Add<number, 2>` **不报错**，直接得 `2`，因为 `0 extends number` 成立，`Build<number>` 立即返回空元组。非字面量 `number` 静默给出错误答案，比报错更危险。
- 结论：只在小字面量、且输入被泛型约束为字面量时使用；业务算术交给运行时。

### 8.2 `Split`：把路径/版本号拆成段

```ts
type Split<S extends string, D extends string> =
  S extends `${infer H}${D}${infer T}` ? [H, ...Split<T, D>] : [S];

type Version = Split<'1.2.3', '.'>; // ['1', '2', '3']
type Segments = Split<'/users/42/posts', '/'>; // ['', 'users', '42', 'posts']
```

**用途**：类型层校验版本号段数、把路由拆成段后做逐段约束。

**代价**：每段一层非尾递归，段数超过几十就触顶；空分隔符有末尾空串问题（§6.4）。

### 8.3 `Path` / `PathValue`：类型安全的取值路径

```ts
type Path<T> = {
  [K in keyof T & string]: T[K] extends Record<string, unknown>
    ? K | `${K}.${Path<T[K]>}`
    : K;
}[keyof T & string];

type PathValue<T, P extends string> =
  P extends `${infer K}.${infer Rest}`
    ? K extends keyof T ? PathValue<T[K], Rest> : never
    : P extends keyof T ? T[P] : never;

type Data = {
  user: { name: string; address: { city: string } };
  active: boolean;
};

type P = Path<Data>;
// 'user' | 'active' | 'user.name' | 'user.address' | 'user.address.city'
type V = PathValue<Data, 'user.address.city'>; // string
type Bad = PathValue<Data, 'user.age'>;        // never
```

配一个取值函数：

```ts
declare function get<T, P extends Path<T>>(obj: T, path: P): PathValue<T, P>;

const data: Data = { user: { name: 'ada', address: { city: 'SH' } }, active: true };
const city = get(data, 'user.address.city'); // string
// get(data, 'user.age');                    // 编译错误
```

**用途**：表单库、i18n、配置系统里「路径字符串是外部输入」的场景，能在编译期拒绝拼错的 key。

**代价**：

- `Path<T>` 的规模约等于各层键数的乘积；宽而深的对象会生成大量字符串字面量，拖慢 hover 与补全。
- 数组、可选属性、索引签名需要额外处理：`keyof T & string` 会把数组方法名也当成路径。
- 错误信息极长（会把整个 `Path` 联合打印出来），团队里不熟的人很难读。
- 结论：只有「路径来自字面量配置且必须编译期校验」时才值得；普通业务取值直接 `obj.user.address.city`。

### 8.4 `DeepPartial`（预告）

```ts
type DeepPartial<T> =
  T extends (...args: any[]) => any ? T
  : T extends readonly unknown[] ? { [K in keyof T]: DeepPartial<T[K]> }
  : T extends object ? { [K in keyof T]?: DeepPartial<T[K]> }
  : T;
```

**用途**：深层配置合并、测试 fixture、PATCH 请求体。

**代价**：没有深度上限，深层类型会触 TS2589；数组、`Date`、`Map` 的语义要逐个特判；对联合会分发，可能产生意外的分支。完整讨论与更多工具类型见 [工具类型与类型模式](utility-types-and-type-patterns.md)。

### 8.5 类型安全的事件名 / 路由参数

```ts
type EventMap = { click: MouseEvent; focus: FocusEvent };

// 用 as 重映射生成反查表：{ onClick: 'click'; onFocus: 'focus' }
type OnNameMap = { [K in keyof EventMap as `on${Capitalize<K>}`]: K };

function on<N extends keyof OnNameMap>(
  name: N,
  fn: (e: EventMap[OnNameMap[N]]) => void,
): void {
  // 运行时注册略
}

on('onClick', (e) => e.clientX);          // e: MouseEvent
// on('onClick', (e: FocusEvent) => {});  // 错误：回调类型不匹配
```

**边界**：不能直接写 `name: \`on${Capitalize<K>}\`` 指望从 `'onClick'` 反推 `K`——TypeScript 不会穿过 `Capitalize` 做反向推断，`K` 会退化成整个 `keyof EventMap`，回调参数变成 `MouseEvent | FocusEvent`（实测）。先显式生成反查表，再用普通键推断，才能拿到精确的事件类型。

```ts
type ParamsOf<S extends string> =
  S extends `${string}:${infer P}/${infer Rest}` ? P | ParamsOf<`/${Rest}`>
  : S extends `${string}:${infer P}` ? P
  : never;

function navigate<S extends string>(
  route: S,
  params: Record<ParamsOf<S>, string>,
): void {}

navigate('/users/:id/posts/:postId', { id: '42', postId: '7' });
// navigate('/users/:id', {}); // 错误：缺少 id
```

**代价**：推断依赖字面量，`route` 变量必须先 `as const`；可选段、通配、正则约束会让类型迅速复杂化；运行时仍然要解析和校验，类型只保证调用点写对。

---

## 9. 性能边界

**结论**：类型检查成本 ≈ 实例化次数 × 单次复杂度；联合分发与递归会把这两项乘起来。定位靠 `--extendedDiagnostics` 与 `--generateTrace`，治理靠「减少分发维度、给递归设上限、把体操关进库内部」。

### 9.1 成本来源

| 来源 | 成本 | 何时爆炸 |
| --- | --- | --- |
| 联合分发 | 每个成员一次实例化 | 联合大且条件类型多 |
| 映射类型 | 每个键一次 | `keyof` 大对象、`as` 生成大量键 |
| 递归 | 深度 × 每层分支 | 字符串解析、深对象 |
| `keyof` | 收集键一次 | 巨型对象；结果本身参与后续分发时按成员计 |
| 模板字面量 | 每个组合一个字面量 | 多个联合插值位 |
| 泛型组合 | 每套类型实参一份实例化 | 同一工具被不同实参反复调用 |

### 9.2 一组实测数据

单文件、冷启动、TS 7.0.2、Apple Silicon，用两个各 N 成员的联合做笛卡尔积：

```ts
type Prod<X, Y> = X extends any ? (Y extends any ? [X, Y] : never) : never;

type Small = Prod<'a0' | 'a1', 'b0' | 'b1'>;
// ['a0','b0'] | ['a0','b1'] | ['a1','b0'] | ['a1','b1']，共 4 个
```

把 `Small` 换成 N 个成员的联合后测得：

| `N × N` | 结果联合规模 | Instantiations | Check time |
| --- | --- | --- | --- |
| 60 × 60 | 3,600 | 42,634 | 0.23s |
| 150 × 150 | 22,500 | 118,414 | 0.22s |
| 300 × 300 | 90,000 | 388,714 | 0.24s |

读数要点：

- 结果规模是平方增长，实例化次数也随之增长，但 7.0 的 Go checker 在十万级联合内仍然很快；**单个巨型类型不是最常见的慢因**。
- 真实项目的慢通常来自「多文件重复实例化 + 泛型组合 + 声明文件膨胀」：同一个 `Path<T>` 在 200 个组件里各实例化一次，成本是累加的。
- 上表只是微基准，不能外推为「90k 联合一定没问题」；内存、增量构建、编辑器语言服务都会放大成本。

### 9.3 定位方法

```bash
# 汇总：Types / Instantiations / Check time
tsc -p tsconfig.json --extendedDiagnostics

# 生成 trace/trace.json 与 types.json，用 Chrome tracing 打开
tsc -p tsconfig.json --generateTrace trace
```

7.0 还提供实验性的 `--checkers <n>`（类型检查 worker 数，默认 4）与 `--builders <n>`（project references 并行构建），以及 `--singleThreaded`（复现单线程基线）。看 trace 时关注两类热点：巨大的 union/intersection 类型、被反复实例化的泛型。完整方法与构建侧优化见 [tsconfig、构建与类型性能](tsconfig-build-and-type-performance.md)。

### 9.4 分寸：库内部 vs 业务代码

| 场景 | 建议 |
| --- | --- |
| 库 / 框架（路由、ORM、schema） | 可以把体操封在 `.d.ts` 里，暴露窄 API；用 `expect-type` 锁行为；给递归设深度预算 |
| 业务代码 | 优先显式类型、重载、`satisfies`；只在「输入是字面量、输出必须跟着变」的地方用条件/模板类型 |
| 跨包边界 | 发布前看 `.d.ts` 体积与 `--extendedDiagnostics`；避免把巨型联合暴露给消费者 |
| 类型工具本身 | 超过约 20 行、或需要注释解释分发规则，就该重新评估是否值得 |

类型体操的收益是**编译期约束**，成本由整个团队、CI 和编辑器共同承担。库内部可以承担一次，业务代码要谨慎复制。

---

## 10. 边界与代价：什么时候不该写

### 10.1 四类代价

| 代价 | 表现 | 典型例子 |
| --- | --- | --- |
| 可读性 | 类型定义比实现长，新人不敢改 | `Path`、`DeepPartial` |
| 错误信息 | 报错指向使用点，展开成巨型类型 | 嵌套条件、递归 `infer` |
| IDE | hover/补全变慢，跳转变差 | 大联合、深递归 |
| 版本 | 升级后类型输出变化 | 7.0 Unicode 码点（H12） |

### 10.2 分布式语义误用（静默错误清单）

| 写法 | 期望 | 实际 | 修法 |
| --- | --- | --- | --- |
| `T extends never ? true : false` | `true` | `never` | `[T] extends [never]` |
| `T extends true ? A : B` 且 `T = boolean` | 只走 B | `A \| B` | `[T] extends [true]` |
| `A extends any ? B extends any ? ...` | 一一配对 | 笛卡尔积 | 只分发一处 / 按 key 映射 |
| `T extends U ? ...` 且 `T = any` | 选一支 | 两支联合 | 入口 `IsAny` 短路 |
| `Add<number, 2>` | 报错 | `2` | 约束为字面量 |
| 映射约束写成 `keyof T & string` | 保留修饰符 | `readonly` / `?` 丢失 | 用标准库 `Pick` |

共同点：**没有报错，只是结果不对**。防御手段是给类型工具写 `Equal` 断言测试，并在 CI 里跑 `tsc --noEmit`。

### 10.3 替代方案

| 需求 | 类型层方案 | 更稳的替代 |
| --- | --- | --- |
| 函数随输入变形 | 条件类型 | 重载 / 泛型 + 显式返回 |
| 对象字段变换 | 映射类型 | 显式接口 / 标准工具类型 |
| 字符串格式 | 模板字面量 | 品牌类型 + 运行时校验（zod） |
| 配置常量推断 | `as const` + `keyof typeof` | `satisfies` 保留检查 |
| 数值计算 | 元组长度 | 运行时计算，类型只约束范围 |
| JSON Schema 推导 | 递归 `infer` | 从 schema 生成类型（zod / OpenAPI codegen） |
| 深层对象变换 | 递归映射 | 显式 `DeepReadonly` 实现 + 深度预算 |

**判断标准**：如果输入来自运行时（用户、网络、配置文件），类型层只能约束「调用方写下的字面量」，真正的保证必须落在运行时校验。类型体操适合「编译期已知的结构」，不适合「运行时才知道的数据」。

### 10.4 版本差异清单

| 版本 | 变化 | 对本篇的影响 |
| --- | --- | --- |
| 4.1 | 模板字面量类型、`as` 键重映射、递归条件类型 | 现代工具类型的地基 |
| 4.4 | 模板字面量索引签名 | `data-*` 建模 |
| 4.5 | 尾递归消除 | 可用深度从几十层到约千层 |
| 4.7 | `infer ... extends` | 少一层嵌套条件 |
| 7.0 | 模板字面量按 Unicode 码点 | H12 破坏性变化，见 §6.5 |

---

## 11. 高频追问集

**Q1：`infer` 怎么用？**
期望答案：只能写在条件类型 `extends` 右侧，用来声明「待推断的类型变量」。常见拆法：函数 `T extends (...args: infer P) => infer R`、数组 `T extends (infer E)[]`、Promise `T extends Promise<infer U>`、构造函数 `T extends abstract new (...args: infer A) => any`、元组 `T extends [infer H, ...infer R]`、字符串 `S extends \`${infer A}-${infer B}\``。匹配成功后在 true 分支使用；同一名字多次出现会合并成联合；函数重载只取最后一个签名。

**Q2：分布式条件类型是什么？**
期望答案：当被检查的是裸类型参数且实参为联合时，条件类型对每个成员分别求值再取联合。`type D<T> = T extends any ? [T] : never` 对 `'a'|'b'` 得 `['a'] | ['b']`。它让 `Exclude`/`Extract` 这类工具成立，也会带来 `boolean` 拆两支、双裸参数笛卡尔积、`never` 不分发等陷阱。

**Q3：`[T] extends [U]` 为什么能关闭分发？**
期望答案：分发只对裸类型参数生效；`[T]` 是元组类型，联合被整体放进元组后只比较一次。代价是语义从「每个成员都满足」变成「整个联合满足」，所以 `never`、`any`、`boolean` 的结果会变。典型用途：`IsNever`、`IsUnion`、精确比较整个联合。

**Q4：映射类型和索引签名有什么区别？**
期望答案：索引签名描述「任意 string/number 键都映射到同一个值类型」，只有一条规则；映射类型遍历一个键集合，可以为每个键生成不同的属性（`T[K]`）、可选性、只读性，还能用 `as` 重命名/过滤。`Record<string, V>` 本质是索引签名；`{ [K in keyof T]: ... }` 是结构变换。`keyof` 上也有差异：手写 `[k: string]` 得 `string | number`，`[K in string]` 得 `string`（实测）。

**Q5：`as` 键重映射能做什么？**
期望答案：TS 4.1 起，映射类型的 `[K in keyof T as NewKey]` 可以改键名（常配模板字面量生成 `getXxx`）、用 `as never` 删除键（按值类型过滤）、把多个键合并到一个键（值类型会合并成联合）。边界：`as` 结果键必须唯一才可控；做字符串加工前要 `string & K` 去掉 symbol/number。

**Q6：模板字面量类型能做什么？**
期望答案：字符串拼接与联合展开（`${'a'|'b'}x`）、模式匹配 `infer`（路由参数、CSS 单位、事件名）、递归 Split/Join/Replace、约束「只允许某种格式的字符串」（`${number}px`、`data-${string}` 索引签名）。边界：只作用于字面量类型、多个联合插值位做笛卡尔积、`${number}` 不是严格数字语法（接受 `0x10`、` 1`）、7.0 起按 Unicode 码点匹配。

**Q7：类型体操为什么会「爆栈」？**
期望答案：递归条件类型每层都是一次类型实例化，编译器有深度上限（约 100 层嵌套）与总量上限；非尾递归每层还要保留中间结果，几十层就可能报 TS2589。TS 4.5 的尾递归消除让「递归调用直接作为分支返回值」的形态可到约千层（元组累加器实测 996 通过、1000 失败）。治理：累加器改写、深度预算、分治、减少每层分支。

**Q8：TS 7.0 的 Unicode 变化影响什么？**
期望答案：模板字面量推断从 UTF-16 码元改为 Unicode 码点。`HeadTail<'😀abc'>` 在 6.0 是 `['\ud83d','\ude00abc']`，7.0 是 `['😀','abc']`；`Count<'😀'>` 从 2 变 1。所有按码元计长的类型工具（Length、padding、slice）结果会变，属于官方明示的 breaking change；同时类型层长度与运行时 `str.length`（仍是 2）不再一致，测试快照要更新。

**Q9：`any` 和 `unknown` 在条件类型里有什么区别？**
期望答案：`any` 与任何类型都兼容，条件类型会保留两个分支的联合（`any extends string ? 1 : 2` 得 `1 | 2`，`any extends never` 也一样）；`unknown` 只与 `any`/`unknown` 兼容，`unknown extends string` 走 false 分支。`any` 还会污染交叉类型，因此常用 `0 extends 1 & T` 实现 `IsAny`。

**Q10：什么时候不该用条件类型/映射类型？**
期望答案：输入来自运行时、格式需要严格校验、团队读不懂、错误信息已经难以定位、类型检查明显变慢时，都该换方案：重载表达函数多形态、显式接口表达对象结构、`satisfies` + `as const` 表达配置、zod/OpenAPI codegen 处理运行时数据。类型层只保证「编译期已知结构」的一致性，不能替代运行时校验。

---

## 12. 参考资料

**官方 Handbook 与 Release Notes**

- Conditional Types：<https://www.typescriptlang.org/docs/handbook/2/conditional-types.html>（分发、`infer`、`DistributiveConditionalTypes`）
- Mapped Types：<https://www.typescriptlang.org/docs/handbook/2/mapped-types.html>（同态映射、`as`、修饰符）
- Template Literal Types：<https://www.typescriptlang.org/docs/handbook/2/template-literal-types.html>（`Uppercase` 等 intrinsic、模式匹配）
- Generics：<https://www.typescriptlang.org/docs/handbook/2/generics.html>
- TypeScript 4.1（模板字面量、`as` 重映射、递归条件类型）：<https://devblogs.microsoft.com/typescript/announcing-typescript-4-1/>
- TypeScript 4.4（symbol / 模板字面量索引签名）：<https://devblogs.microsoft.com/typescript/announcing-typescript-4-4/>
- TypeScript 4.5（尾递归消除）：<https://devblogs.microsoft.com/typescript/announcing-typescript-4-5/>
- TypeScript 4.7（`infer ... extends`）：<https://devblogs.microsoft.com/typescript/announcing-typescript-4-7/>
- TypeScript 7.0（Unicode 码点、原生编译器）：<https://devblogs.microsoft.com/typescript/announcing-typescript-7-0/>

**源码与类型定义锚点**

- 标准库工具类型：`lib.es5.d.ts` 中的 `Partial` / `Required` / `Readonly` / `Pick` / `Record` / `Exclude` / `Extract` / `ReturnType` / `Parameters`（`node_modules/typescript/lib/lib.es5.d.ts`）
- 条件类型求值：TypeScript 5.x/6.0 `src/compiler/checker.ts` 的 `getConditionalType`
- 类型实例化与深度限制：同文件 `instantiateType`，以及实例化深度 / 实例化总量的计数检查
- 映射类型：`getTypeFromMappedType`；模板字面量：`getTemplateLiteralType`
- 7.0 的 Go 实现：对应模块未逐行核实，本文相关结论以 `tsc 7.0.2` 实测为准

**工具与延伸阅读**

- `tsc --extendedDiagnostics` / `--generateTrace`：先用 `tsc --help --all` 确认当前版本可用，再用 TypeScript Performance Wiki 的方法读结果：<https://github.com/microsoft/TypeScript/wiki/Performance>
- type-challenges（类型体操题库，建议只作为练习，不进业务代码）：<https://github.com/type-challenges/type-challenges>

**兄弟专题**

- [泛型与类型推断](generics-and-inference.md)（泛型约束、推断、`const` 类型参数）
- [工具类型与类型模式](utility-types-and-type-patterns.md)（内置工具类型实现与常用模式）
- [TypeScript 7：原生编译器与迁移](typescript-7-native-and-migration.md)（7.0 变化全貌）
- [tsconfig、构建与类型性能](tsconfig-build-and-type-performance.md)（`--extendedDiagnostics`、trace、增量构建）
- [类型系统基础](type-system-foundations.md)（结构化类型、`satisfies`、`any`/`unknown`/`never`）
- [联合类型、收窄与控制流](union-narrowing-and-flow.md)（判别联合与收窄）
- [运行时边界与校验](runtime-boundary-and-validation.md)（zod、schema 与类型安全边界）

---

## 附：一页速记

1. **`keyof T`** 取键联合；`keyof (A | B)` 是交集；`keyof` 索引签名得 `string | number`。
2. **`typeof`** 把值提升为类型；没有 `as const` 会拓宽字面量，`keyof typeof` 就拿不到精确键。
3. **`T[K]`** 要求 `K extends keyof T`；`T[keyof T]` 是所有值的联合；`T[any]` 是错误，不是通配。
4. **条件类型判的是可赋值性**，不是相等；`Equal` 要用「泛型函数签名恒等」技巧。
5. **`never` 分发时零分支**：`IsNever<never>` 是 `never`，必须 `[T] extends [never]`。
6. **`any` 出两支、`unknown` 只认 any/unknown**；`boolean` 是 `true | false`，会被 `extends true` 拆开。
7. **只有裸类型参数才分发**；`[T] extends [U]` 关闭分发，代价是语义变成「整体比较」。
8. **双裸参数 = 笛卡尔积**；想一一对应就只分发一处，或按 key 用映射对齐。
9. **同态映射**（裸 `keyof T`）保留 `readonly`/`?`；`keyof T & string` 会丢，`-?` 还会去掉 `undefined`。
10. **`as` 重映射**用来改名、`as never` 过滤键；多个键撞到同一个键时值合并为联合。
11. **模板字面量类型**做拼接、模式匹配、递归解析；多个联合插值位相乘，`${number}` 不是严格数字语法。
12. **TS 7.0 按码点匹配**：`HeadTail<'😀abc'>` 从 `['\ud83d','\ude00abc']` 变 `['😀','abc']`，类型层长度与运行时 `.length` 不再一致（H12）。
13. **递归上限**：非尾递归约 40 层触顶，尾递归约 1000 层（实测 996 通过）；用累加器、深度预算、分治改写。
14. **性能**：实例化次数 × 复杂度；用 `--extendedDiagnostics` / `--generateTrace` 定位，体操关进库内部。
15. **最重要的判断**：类型层只保证「编译期已知结构」；运行时数据、格式校验、业务算术，都别指望类型体操。

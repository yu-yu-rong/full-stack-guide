# 联合类型、类型收窄与控制流分析

> 一句话概括：联合类型回答「一个值可能是哪几种形状」，收窄回答「在某个控制流位置上，编译器凭什么相信它只能是其中一种」——**`typeof` / `instanceof` / `in` / 判别字段是编译器内建的证据，类型谓词与断言函数是把运行时检查翻译成编译期事实的两种用户声明，而控制流分析（CFA）的保守边界决定了这些事实能活多久、在哪里失效。**

预计阅读时间：大约 100 分钟

所属主题：[TypeScript 常见面试题总结](summary.md)

**版本基线**：本文以 **TypeScript 7.0.2**（2026-07-08 GA，编译器与语言服务的 Go 原生移植）为基线，**TypeScript 6.0**（最后一个 JS 实现版本）作迁移对照；涉及 5.x 引入的收窄能力会单独标注版本，并在 5.9.3 上做行为对照。编译器锚点使用 TypeScript 5.9.3 的 `src/compiler/checker.ts` 行号；TS 7.0 为 Go 实现，对应模块未逐行核实，行为以 `tsc 7.0.2` 实测为准。文中 `ts` 示例除特别说明外均在 `tsc 7.0.2`（默认 `strict: true`）下编译通过，标注 `@ts-expect-error` 的行是故意展示的编译错误。TS 7.0 默认 `strict: true` 已实测确认。

---

## 0. 阅读路线

| 读者 | 建议阅读 | 关注点 |
| --- | --- | --- |
| 初级（1 年内） | 1.1、2.1~2.2、3.1~3.3、7.1、8 的对照表 | 联合/交叉怎么读、常用收窄怎么写、判别联合长什么样、`as` 与 `satisfies` 的区别 |
| 中级（1~3 年） | 2、3、4.1~4.3、5.1~5.2、6.1~6.3 | 每种收窄的失效条件、类型谓词、断言函数、赋值收窄与 `let`/`const` |
| 高级（3 年+） | 4.2、5.3、6.4~6.7、7.3、10 | 谓词的信任边界、断言函数的编译器约束、闭包/属性收窄的保守性、穷尽性检查与排查 |
| 选型/资深 | 8、9、10、附：一页速记 | 收窄/断言/校验的选型、判别联合建模、CFA 的代价与工程约束 |

目录：

1. 联合与交叉：类型的集合代数
2. 收窄手段全景
3. 判别联合（discriminated union）
4. 用户定义类型守卫
5. 断言函数
6. 控制流分析（CFA）
7. 穷尽性检查
8. 收窄、断言与 `satisfies` 的区别
9. 建模实践
10. 边界与代价
11. 高频追问集
12. 参考资料

附录（不编号）：一页速记

---

## 1. 联合与交叉：类型的集合代数

### 1.1 `A | B` 与 `A & B` 的语义

**结论**：`A | B` 是**值集合的并集**——一个值只要满足 A 或 B 之一就属于它；`A & B` 是**交集**——必须同时满足 A 和 B。对象类型上，联合让「共同成员」可用，交叉让「所有成员」可用；原始类型上，交集通常直接归约为 `never`。

```ts
type A = { a: string };
type B = { b: number };

type U = A | B;
declare const u: U;
// @ts-expect-error 属性 a 不存在于 B
u.a;

type I = A & B;
const both: I = { a: 'x', b: 1 };
both.a.toUpperCase();
both.b.toFixed();

type Prim = string & number; // never：不存在同时是 string 和 number 的值
type Narrow = 'a' & string;   // 'a'：字面量是 string 的子集
```

**机制**：联合/交叉都是**结构化**的，不引入运行时标签。一个 `{ a: 'x', b: 1 }` 的字面量既属于 `A` 也属于 `B`，因此也属于 `A | B`；联合只约束「使用方至少能安全访问哪些成员」，不阻止值同时属于多个成员。交叉则是把成员表合并，同名属性做类型相交。

**边界/代价**：

- 联合不排斥「同时满足多个成员」的值，所以 `A | B` 上访问 `a` 报错，不是因为值一定不是 A，而是因为**不能证明所有分支都有 `a`**。需要访问分支私有成员时，必须先收窄（第 2 章）。
- 交叉不是运行时的「合并对象」：`Object.assign` 的返回类型、展开 `{...a, ...b}` 的推断都与交叉类型不是一回事。交叉只描述**静态可赋值性**。
- 结构化类型允许「多余属性」：把带额外字段的变量赋给 `A` 是合法的；只有**新鲜对象字面量**才触发多余属性检查（excess property check）。这与判别联合的「退化」问题直接相关（3.5）。

### 1.2 `never` / `unknown` / `any` 的吸收律

**结论**：`never` 是底类型（没有任何值），`unknown` 是顶类型（所有值），`any` 同时扮演两者并关闭检查。它们与联合/交叉的化简规则如下：

| 表达式 | 结果 | 原因 |
| --- | --- | --- |
| `T \| never` | `T` | `never` 不贡献任何成员 |
| `T & never` | `never` | 必须同时属于 `T` 和空集，无值 |
| `T \| unknown` | `unknown` | `unknown` 是全集 |
| `T & unknown` | `T` | `unknown` 不增加约束 |
| `T \| any` | `any` | `any` 传染 |
| `T & any` | `any` | 同上 |

```ts
type U = string | never; // string
type I = string & never; // never

const u: U = 'x';
// @ts-expect-error never 没有任何值
const i: I = 'x';
```

**机制**：编译器在构造联合/交叉时做规范化（normalization），`never` 成员直接从联合里删除，交叉里出现 `never` 则整体失败。这与条件类型里的「分布式」行为配合，构成大量工具类型的基础（见 [条件、映射与模板字面量类型](conditional-mapped-and-template-types.md)、[工具类型与类型模式](utility-types-and-type-patterns.md)）。

**边界/代价**：

- `never` 可赋值给**所有**类型，所以一个 `never` 值可以冒充 `string`、`number` 而不报错——这正是交叉冲突「静默」的根源（1.3）。
- 函数「永不返回」（总是 `throw`）的返回类型是 `never`；断言函数、`assertNever` 辅助函数都依赖这一点（第 7 章）。
- 不要把 `never` 与 `{}`、`object` 混淆：`{}` 接受除 `null`/`undefined` 外的所有值，`object` 接受所有非原始值，二者都不是空集。

**实践/追问**：面试里问「`never` 有什么用」，标准回答要覆盖三件事：**不可能的类型 / 穷尽性检查的哨兵 / 条件类型的分发单位**。只答「表示永远不会返回」是不够的。

### 1.3 交叉类型属性冲突：`never` 是静默的

**结论**：`{ a: string } & { a: number }` 的属性 `a` 类型是 `never`，但**对象类型本身不会报错**；更隐蔽的是，`never` 可以赋给任意类型，所以 `const s: string = ab.a` 能通过编译，直到运行时才炸。

```ts
type A = { a: string };
type B = { a: number };
type AB = A & B;

declare const ab: AB;
const s: string = ab.a; // 合法：never 可赋给 string
const n: number = ab.a; // 也合法：never 可赋给 number
// @ts-expect-error never 上不存在 toUpperCase
ab.a.toUpperCase();

// 运行时可以构造出违反静态假设的值
const runtime = { a: 42 } as unknown as AB;
const text: string = runtime.a; // 编译通过，运行时 text 其实是 number
```

**机制**：交叉类型逐属性求交，`string & number` 归约为 `never`；而 TypeScript 的可赋值关系规定 `never` 是任何类型的子类型，于是「读出来当 string 用」不会报错。这不是编译器漏判，而是 `never` 的语义决定的：空集上的每个元素都满足任意命题（真空真）。

**判别字段冲突更严重**：当冲突属性是**字面量类型**（或 `unique symbol`）时，编译器会把整个交叉归约为 `never`：

```ts
type Circle = { kind: 'circle'; r: number };
type Square = { kind: 'square'; side: number };
type Impossible = Circle & Square;

declare const x: Impossible;
// @ts-expect-error 整个交叉被归约为 never
x.kind;
```

错误信息会直接说明：`The intersection 'Impossible' was reduced to 'never' because property 'kind' has conflicting types in some constituents.` 这是判别联合「用交叉组合两个互斥成员」时最常见的自伤方式。

**边界/代价**：

- 普通属性冲突保留为 `{ a: never }`，对象类型仍可被构造（用 `undefined as never` 之类的谎言），所以编译器不会在声明处拦截。
- 字面量判别属性冲突会整体归约为 `never`，表现为「访问任何属性都报 `Property does not exist on type 'never'`」，比属性级 `never` 更容易定位。
- 方法同名冲突不会变成 `never`，而是**交叉成重载**：两个签名都可调用——这往往不是你想要的重载。

**实践/追问**：看到「属性不存在于 never」优先怀疑三件事：交叉了互斥的判别成员、条件类型分发出 `never`、穷尽性检查里真的漏了分支。

### 1.4 `interface extends` 与交叉的区别

**结论**：`interface B extends A` 在**声明处**检查兼容性，冲突直接报 `TS2430`；`type AB = A & B` 延迟到**使用处**，冲突静默变成 `never` 或重载。前者适合「我必须兼容父接口」的契约，后者适合「组合多个能力」的类型运算。

```ts
interface IA { a: string }
// @ts-expect-error TS2430: 类型 number 不能赋给 string
interface IB extends IA { a: number }

type TA = { f(x: string): void };
type TB = { f(x: number): void };
type TAB = TA & TB;

declare const tab: TAB;
tab.f('a'); // 合法
tab.f(1);   // 也合法：交叉后是两个重载签名
```

| 维度 | `interface B extends A` | `type AB = A & B` |
| --- | --- | --- |
| 冲突检查时机 | 声明处，`TS2430` | 使用处，属性变 `never` 或整体 `never` |
| 同名方法冲突 | 编译错误（参数不兼容） | 变成重载，两个签名都可调用 |
| 声明合并 | 支持（同名 interface 合并） | 不支持 |
| 运行时 | 完全擦除 | 完全擦除 |
| 适用场景 | 稳定的公共契约、可扩展的库类型 | 组合、条件类型、工具类型内部 |

**机制**：`extends` 走的是「子类型必须可赋值给父类型」的检查，编译器必须立即判断兼容性；交叉类型只是构造一个新的类型节点，冲突要到成员访问或赋值时才暴露。方法在交叉里按「函数类型的交叉 = 重载」处理，这是 TS 处理 call signature 交集的既定规则。

**边界/代价**：

- `extends` 的检查是**结构化**的，不要求显式声明 `implements`；但同名属性类型必须兼容，否则报错。
- 交叉的「重载」不是运行时重载：调用时按参数匹配签名，实现只有一个；如果两个签名语义冲突，运行时会得到错误结果而编译器不会阻止。
- 接口声明合并会让 `extends` 的结果依赖「所有同名声明」，排查时要看全量声明（见 [类型系统基础](type-system-foundations.md)）。

**实践/追问**：库的公共 API 用 `interface extends` 让冲突尽早暴露；内部类型组合、`Omit`/`Pick` 之后再交叉，用 `type`。二者不是「谁更好」，而是**检查时机**的取舍。

---

## 2. 收窄手段全景

### 2.1 全景表

**结论**：收窄手段分三类——**编译器内建判别**（`typeof`、`instanceof`、`in`、真值、相等、`Array.isArray`、`switch`）、**结构化判别**（判别字段）、**用户声明**（类型谓词、断言函数）。内建手段有明确的失效边界，用户声明则把「正确性」的责任转移给了实现者。

| 手段 | 最小示例 | 收窄结果 | 主要失效条件 |
| --- | --- | --- | --- |
| `typeof` | `typeof v === 'string'` | 原始类型、`function` | `typeof null === 'object'`；对象不细分；`typeof x === 'object'` 会保留 `null` 与数组 |
| `instanceof` | `v instanceof Date` | 类实例 | 接口/类型别名没有运行时构造器；跨 realm 原型不同；原始值恒 `false` |
| `in` | `'swim' in v` | 含该属性的联合成员 | 会查原型链（`'toString' in {}` 为 `true`）；可选属性仍保留 `undefined`；键必须是字面量（或字面量联合） |
| 真值判断 | `if (v)` | 去掉 `null`/`undefined`/`false`/`0`/`NaN`/`''` | 空字符串、`0` 被误杀；编译器不会提醒 |
| `===` / 字面量 | `v === 'a'`、`v == null` | 选中字面量成员；`== null` 同时去 `null` 与 `undefined` | 无重叠的比较报 `TS2367`；对象比较只看引用类型 |
| `Array.isArray` | `Array.isArray(v)` | `any[]` | 只到「数组」粒度；元素类型丢失；`unknown` 会被窄成 `any[]` |
| `switch` | `switch (v.kind)` | 每个 `case` 的成员 | `case` 不是字面量时无效；`switch` 用 `===` 语义 |
| 别名条件 | `const isString = typeof x === 'string'; if (isString)` | 同被别名的守卫 | 被守卫的值不是 `const`/`readonly`/未修改参数时失效（TS 4.4） |
| `switch (true)` | `switch (true) { case typeof x === 'string': ... }` | 各 `case` 条件分别收窄 | TS 5.3；fall-through 时是前面分支的并集 |
| 判别字段 | `v.kind === 'a'` | 整个联合成员 | 判别字段被拓宽成 `string`、缺失、或一个成员含多个字面量 |
| 类型谓词 | `isString(v)` | 声明的 `v is string` | 实现说谎编译器不管；对属性谓词不会窄化整个对象 |
| 断言函数 | `assertString(v)` | 调用点之后的整个作用域 | 需要显式返回类型、调用目标显式注解、不能是 `async`、运行时抛错 |

### 2.2 `typeof`、`instanceof`、`in`

**结论**：三者分别回答「原始类型是什么」「原型链上有没有某个构造器」「对象有没有某个属性」。它们都是**运行时检查**，因此只在检查结果与静态类型有对应关系时才收窄。

```ts
function render(v: string | number | Date | string[] | null): string {
  if (typeof v === 'string') return v.toUpperCase();
  if (typeof v === 'number') return v.toFixed(2);
  if (v instanceof Date) return v.toISOString();
  if (Array.isArray(v)) return v.join(',');
  if (v === null) return '';
  return 'unreachable'; // 此时 v 是 never
}

type Fish = { swim: () => void };
type Bird = { fly: () => void };
function move(a: Fish | Bird) {
  if ('swim' in a) a.swim();
  else a.fly();
}
```

**边界/代价**：

- `typeof null === 'object'`：`typeof v === 'object'` 只会把 `string | string[] | null` 窄成 `string[] | null`，必须再判 `null`（官方 Handbook 的经典例子）。
- `instanceof` 依赖**运行时原型身份**：跨 iframe / `node:vm` 的同名类不共享 `prototype`，`instanceof` 为 `false`；接口和 `type` 别名在运行时不存在，不能用在右侧。
- `in` 查的是**整条原型链**：`'toString' in {}` 为 `true`，所以 `in` 适合判别自有字段，不适合判断「有没有某个能力」。另外，`'a' in m` 对 `{ a?: string }` 只证明属性存在，不证明值非 `undefined`：

```ts
type Maybe = { a?: string };
declare const m: Maybe;
if ('a' in m) {
  // @ts-expect-error m.a 仍是 string | undefined
  m.a.toUpperCase();
}
```

### 2.3 真值、相等与字面量

**结论**：真值判断去掉所有 falsy 值；`===` 在**有重叠**的类型之间收窄到交集，字面量比较可以选中联合成员；`== null` 是同时排除 `null` 与 `undefined` 的惯用法。

```ts
function firstChar(s: string | null | undefined): string {
  if (s) return s[0];   // '' 也会走进 else
  return '';
}

function eq(x: string | number, y: string | boolean) {
  if (x === y) {
    x.toUpperCase(); // 两者都窄到 string
    y.toLowerCase();
  }
}

type Box = { value: number | null | undefined };
function scale(box: Box, k: number) {
  if (box.value != null) {
    box.value *= k; // 窄到 number
  }
}
```

**边界/代价**：

- 真值判断对 `string` 是**语义陷阱**：`if (s)` 会把 `''` 当成「没有值」，但业务上空字符串往往是合法输入。编译器无法知道你的领域语义，Handbook 明确说这里要靠 lint 或显式 `!== undefined`。
- 对 `number` 同理：`if (n)` 会排除 `0` 和 `NaN`；金额、计数场景要用 `!== undefined` 或 `Number.isFinite`。
- 类型层面只会排除字面量联合中的 `false`/`0`/`''`/`null`/`undefined`；宽类型 `string` 收窄后仍是 `string`，类型系统无法表达「非空字符串」。
- `===` 只在类型有重叠时收窄；比较两个不相交的字面量会报 `TS2367`（"This comparison appears to be unintentional"），这是判别联合拼写错误的第一道防线。
- `x === y` 的收窄是**双向**的：两个变量都窄到共同类型；不要误以为只窄化左边。

### 2.4 `Array.isArray`、`switch` 与判别字段

**结论**：`Array.isArray` 是跨 realm 安全的数组判定；`switch` 对字面量做 `===` 匹配并逐 `case` 收窄；判别字段把「属性比较」升级为「整个联合成员的筛选」。

```ts
function join(v: string | string[]): string {
  return Array.isArray(v) ? v.join(',') : v.toUpperCase();
}

type Kind = 'idle' | 'loading' | 'done';
function label(k: Kind): string {
  switch (k) {
    case 'idle': return '空闲';
    case 'loading': return '加载中';
    case 'done': return '完成';
  }
}

type Shape =
  | { kind: 'circle'; r: number }
  | { kind: 'square'; side: number };
function area(s: Shape): number {
  return s.kind === 'circle' ? Math.PI * s.r ** 2 : s.side ** 2;
}
```

**边界/代价**：

- `Array.isArray` 的签名是 `arg is any[]`：它会把 `unknown` 窄成 `any[]`，元素类型需要额外校验；它只回答「是不是数组」，不回答「元素是不是 T」，边界数据仍应交给 schema 校验。
- `switch` 的 `case` 必须是可与被切换值比较的字面量；`case someVariable` 不会产生判别式收窄。`switch` 有 fall-through，后续 `case` 的类型是前面分支的并集。
- 判别字段必须满足「每个成员都有、且类型是互不重叠的字面量」；`kind: string` 不构成判别联合（3.2）。

### 2.5 收窄决策流程

```mermaid
flowchart TD
  A["值的静态类型：联合 / unknown / any"] --> B{"有运行时证据吗？"}
  B -- "typeof" --> C["原始类型 / function"]
  B -- "instanceof" --> D["类实例（原型链）"]
  B -- "in" --> E["含该属性的成员"]
  B -- "真值 / === / 字面量" --> F["去掉 falsy 或选中成员"]
  B -- "Array.isArray" --> G["any[]"]
  B -- "判别字段" --> H["整个联合成员"]
  B -- "类型谓词 / 断言函数" --> I["声明的类型（信任实现）"]
  C --> J{"检查结果与静态类型有对应？"}
  D --> J
  E --> J
  F --> J
  G --> J
  H --> J
  I --> K["按声明收窄"]
  J -- "是" --> K
  J -- "否（如 typeof null）" --> L["不收窄或只窄一部分"]
  K --> M["在该控制流位置使用更具体的类型"]
  L --> N["补检查 / 改判别方式 / 运行时校验"]
```

**实践/追问**：面试里被问「TS 有哪些收窄方式」，不要只背列表，按「运行时证据 → 静态对应」这条主线讲：`typeof` 对应原始类型标签，`instanceof` 对应原型链，`in` 对应属性存在性，判别字段对应字面量成员，谓词/断言对应你自己声明的契约。再补一句「每种都有失效边界」，就能从背书升级到理解。

---

## 3. 判别联合（discriminated union）

### 3.1 三要素与典型建模

**结论**：判别联合由三件事构成——**每个成员都有一个同名属性**、该属性是**字面量类型**、**各成员的字面量互不重叠**。满足后，比较该属性就能把整个联合收窄到单个成员。

```ts
type Result<T, E = Error> =
  | { ok: true; value: T }
  | { ok: false; error: E };

function unwrap<T, E>(r: Result<T, E>): T {
  if (r.ok) return r.value;
  throw r.error;
}

type ApiResponse<T> =
  | { ok: true; data: T; traceId: string }
  | { ok: false; error: { code: string; message: string }; traceId: string };

type UiEvent =
  | { type: 'click'; x: number; y: number }
  | { type: 'keydown'; key: string; meta: boolean };
```

**机制**：编译器在比较 `s.kind === 'circle'` 时，会检查联合中每个成员的 `kind` 属性类型是否与 `'circle'` 有重叠；无重叠的成员被排除，剩下的成员就是该分支的类型。这就是 TS 2.0 引入的 "tagged union types"（当时只支持字符串字面量判别字段；数字、布尔、`unique symbol` 在现代版本也可用）。`unique symbol` 判别字段的最小示例（7.0.2 编译通过）：

```ts
const circleKind = Symbol('circle');
const squareKind = Symbol('square');

type Shape =
  | { kind: typeof circleKind; r: number }
  | { kind: typeof squareKind; side: number };

declare const shape: Shape;
if (shape.kind === circleKind) {
  shape.r;
  // @ts-expect-error 已排除 square 成员
  shape.side;
}
```

### 3.2 为什么判别字段必须是字面量

**结论**：`kind: string` 与任何字符串都有重叠，比较 `kind === 'circle'` 无法排除任何成员；对象字面量的属性默认还会**拓宽**为 `string`，所以不写注解的 `const s = { kind: 'circle', r: 1 }` 根本不能赋给判别联合。

```ts
type Shape = { kind: 'circle'; r: number } | { kind: 'square'; side: number };

const widened = { kind: 'circle', r: 1 };        // { kind: string; r: number }
// @ts-expect-error kind 是 string，不能赋给 'circle' | 'square'
const s1: Shape = widened;

const annotated: Shape = { kind: 'circle', r: 1 }; // 上下文类型保留字面量
const satisfied = { kind: 'circle', r: 1 } satisfies Shape; // kind: 'circle'
const frozen = { kind: 'circle', r: 1 } as const;           // readonly kind: 'circle'

const k: 'circle' = satisfied.kind; // 合法
```

| 写法 | `kind` 的推断类型 | 能赋给 `Shape` | 判别是否有效 |
| --- | --- | --- | --- |
| `const s = { kind: 'circle', r: 1 }` | `string` | 否 | — |
| `const s: Shape = { ... }` | `'circle'`（声明类型） | 是 | 是 |
| `const s = { ... } satisfies Shape` | `'circle'`（保留字面量） | 是 | 是 |
| `const s = { ... } as const` | `'circle'`（`readonly`） | 是 | 是 |

**边界/代价**：

- **可选判别字段**：`kind?: 'a' | 'b'` 仍然可以判别（`undefined` 不与字面量重叠），但风格上应尽量必填；一旦写成 `kind?: string` 就失去判别能力。
- **一个成员含多个字面量**：`{ kind: 'a' | 'b'; ... }` 会在 `kind === 'a'` 时保留该成员，无法把它排除，判别退化。
- **判别字段缺失**：联合退化为普通联合，访问分支私有属性会报「属性不存在于所有成员」；这时只能用 `in` 或自定义谓词补救。
- **`satisfies` 保留字面量**靠的是上下文类型推断，不是「`satisfies` 会改类型」；它只是校验并保留表达式本来的精确类型（见第 8 章）。

### 3.3 嵌套判别联合

**结论**：嵌套判别联合就是「外层判别字段选中成员后，成员内部还有一个判别字段」。每一层都用独立的 `switch`/比较收窄，不要把两层字段压成一个字符串去拼。

```ts
type Content =
  | { kind: 'text'; text: string }
  | { kind: 'image'; url: string; alt: string };

type Message =
  | { role: 'user'; content: Content }
  | { role: 'assistant'; content: Content; model: string };

function describe(m: Message): string {
  switch (m.role) {
    case 'user':
      return m.content.kind === 'text' ? m.content.text : m.content.alt;
    case 'assistant':
      return `${m.model}: ${
        m.content.kind === 'text' ? m.content.text : m.content.url
      }`;
  }
}
```

**边界/代价**：嵌套层数越多，`switch` 的组合越深；如果内层成员只在外层某个分支合法，应该把内层类型直接放进外层成员，而不是在外层放一个「大而全」的内层联合，否则会出现「外层已排除、内层仍有非法组合」的模型漏洞。

### 3.4 状态机建模

**结论**：把异步状态建模为 `idle | loading | success | error` 的判别联合，可以消灭「`loading` 和 `error` 同时为 true」「`success` 却没有 `data`」这类非法状态；编译器保证你只在 `success` 分支访问 `data`。

```mermaid
stateDiagram-v2
  [*] --> Idle
  Idle --> Loading: fetch
  Loading --> Success: resolve(data)
  Loading --> Error: reject(error)
  Error --> Loading: retry
  Success --> Loading: refresh
  Success --> Idle: reset
  Error --> Idle: reset
```

```ts
type AsyncState<T> =
  | { status: 'idle' }
  | { status: 'loading' }
  | { status: 'success'; data: T }
  | { status: 'error'; error: Error };

type AsyncEvent<T> =
  | { type: 'fetch' }
  | { type: 'resolve'; data: T }
  | { type: 'reject'; error: Error }
  | { type: 'retry' }
  | { type: 'refresh' }
  | { type: 'reset' };

function reduce<T>(s: AsyncState<T>, e: AsyncEvent<T>): AsyncState<T> {
  switch (e.type) {
    case 'fetch': return { status: 'loading' };
    case 'resolve': return { status: 'success', data: e.data };
    case 'reject': return { status: 'error', error: e.error };
    case 'retry':
    case 'refresh': return { status: 'loading' };
    case 'reset': return { status: 'idle' };
    default: {
      const _exhaustive: never = e;
      return s;
    }
  }
}
```

**边界/代价**：类型系统只保证**状态形状**合法，不保证**转移**合法——上面的 `resolve` 事件在 `idle` 状态也能被 reducer 接受。要约束转移，可以把事件类型参数化为「源状态」，或用 `from` 字段建模（`{ from: 'loading'; type: 'resolve'; ... }`），但会显著增加类型复杂度；多数业务只需形状正确 + reducer 内部守卫。

### 3.5 边界与代价

- 判别字段是**编译期契约**，不是运行时校验：`JSON.parse` 出来的对象只要断言成 `Shape`，非法数据照样进入分支。边界数据必须用 schema 校验（见 [运行时边界与校验](runtime-boundary-and-validation.md)）。
- 结构化类型允许成员带额外字段，也允许「两个成员形状相同但判别值不同」；后者在收窄后仍能工作，但运行时的值可能不符合预期。
- 判别联合的成员越多，`switch` 越长，CFA 的流图越大；几十个成员的联合仍可接受，上百个要考虑分组或表驱动（第 10 章）。

**实践/追问**：新增成员时先补判别字段与 `never` 检查，让编译器列出所有未处理分支，再逐个补 reducer/渲染逻辑；不要用 `as` 或 `default` 吞掉新成员，否则穷尽性检查形同虚设。

---

## 4. 用户定义类型守卫

### 4.1 签名与语义

**结论**：类型谓词写成 `function isX(v: unknown): v is X`，返回 `boolean`；调用处 `if (isX(v))` 为真时把 `v` 收窄为 `X`，为假时排除 `X`。它把「运行时检查」与「编译期声明」绑定在同一个函数上。

```ts
function isString(v: unknown): v is string {
  return typeof v === 'string';
}

declare const input: unknown;
if (isString(input)) {
  input.toUpperCase();
} else {
  // 这里 input 排除了 string
  String(input);
}

const values: (string | null)[] = ['a', null, 'b'];
const strings: string[] = values.filter(isString);
```

**机制**：谓词是**函数签名的一部分**，编译器在调用点读取返回类型里的 `v is X`，把「调用结果为 true」翻译成控制流事实。函数体不被分析——编译器不会检查 `return typeof v === 'string'` 是否真的对应 `v is string`，这是与 `as` 同级的「声明式信任」。

**边界/代价**：

- 谓词只能作用于**参数**（或 `this`），不能写 `obj.prop is X`；对属性做谓词不会窄化整个对象（4.5）。
- 谓词返回 `false` 时表示「不是 X」，即 **if-and-only-if** 语义；如果实现只做了单向检查（例如 `isArrayLike` 只保证「像数组」不保证「是数组」），把它写成 `v is T[]` 就会在 else 分支制造错误排除。
- `filter(isString)` 的返回类型依赖谓词；在 TS 5.5 之前，内联箭头 `filter(v => typeof v === 'string')` 不会推断谓词，需要显式标注或抽成函数。

### 4.2 信任边界：谓词说谎，编译器不管

**结论**：谓词是**声明**，不是证明。实现写错时，编译器不会报错，而是把错误类型带到调用点——轻则分支变成 `never`，重则运行时崩溃。官方 5.5 发布说明甚至直言：「显式类型谓词（`is`）并不比类型断言（`as`）更安全。」

```ts
function isString(v: unknown): v is string {
  return typeof v === 'number'; // 实现与声明矛盾，编译通过
}

declare const n: number;
if (isString(n)) {
  // 真分支里 n 被收窄为 number & string = never
  // @ts-expect-error never 上不存在 toUpperCase
  n.toUpperCase();
}
```

更危险的版本是「检查得太浅」：

```ts
type User = { name: string; age: number };

function isUser(v: unknown): v is User {
  return typeof v === 'object' && v !== null && 'name' in v;
  // 没有检查 age，但调用方会认为 v.age 一定存在
}

declare const data: unknown;
if (isUser(data)) {
  data.age.toFixed(); // 编译通过；运行时可能是 undefined
}
```

**机制**：谓词在类型层面是一份由实现单方面提供的契约：调用方只能相信声明。编译器没有能力（也不打算）做「函数体是否覆盖所有 X 的必要条件」的证明，那等价于程序验证。

**边界/代价**：

- 谓词适合**浅层、可判定**的检查（`typeof`、`instanceof`、判别字段）；深层对象结构应交给 zod/valibot 等 schema 库，在边界一次性解析成可信类型。
- 谓词与 `as` 都不做运行时保证，区别在生效方式：`as` 直接改表达式类型，谓词只在控制流分支里改引用的类型，并且至少要求调用一个真实函数。
- 谓词的错误是**静默**的：不会像断言函数那样在运行时立刻抛错，可能把坏数据带到很远的地方。

### 4.3 TS 5.5 起能推断简单谓词

**结论**：TS 5.5 起，满足四个条件的函数会自动获得类型谓词签名，不再需要手写 `v is T`。四个条件是：**没有显式返回类型/谓词注解、只有一条 `return` 且没有隐式返回、没有修改参数、返回的是与参数收窄相关的布尔表达式**。

```ts
const isString = (v: unknown) => typeof v === 'string';
// 推断为 (v: unknown) => v is string

const isNonNil = <T,>(v: T) => v != null;
// 推断为 <T>(v: T) => v is NonNullable<T>（.tsx 中泛型箭头要写 <T,>）

declare const maybe: string | null;
if (isNonNil(maybe)) {
  maybe.toUpperCase();
}

// 类方法同样参与推断
class Guard {
  isString(v: unknown) {
    return typeof v === 'string';
  }
}
declare const guard: Guard;
declare const unknownValue: unknown;
if (guard.isString(unknownValue)) {
  unknownValue.toUpperCase();
}
```

**推断失败的常见情形**：

| 写法 | 是否推断 | 原因 |
| --- | --- | --- |
| `v => typeof v === 'string'` | 是 | 单表达式、参数未修改 |
| `v => { if (...) return true; return false; }` | 否 | 多条 `return`，不满足「单一 return」 |
| `(v): boolean => typeof v === 'string'` | 否 | 显式 `boolean` 返回类型关闭推断 |
| `v => { v = 1; return typeof v === 'string'; }` | 否 | 修改了参数 |
| `score => !!score`（`score: number \| undefined`） | 否 | 真值检查对 `0` 有歧义，无法断言「false 就不是 number」 |
| 类方法 `isString(v) { return typeof v === 'string' }` | 是 | 方法也参与推断（见上方 `Guard` 示例，7.0.2 编译通过） |

**边界/代价**：推断让 `filter` 的类型变精确，这是**破坏性变更**——TS 5.4 里 `[1, null].filter(x => x !== null)` 推断为 `(number | null)[]`，5.5 起是 `number[]`；如果下游还要 `push(null)`，需要显式标注回宽类型。升级时要把这类「变精确」当成 API 变化审查。

### 4.4 谓词与泛型结合

**结论**：谓词可以泛型化，最常用的是「非空断言」：`function isNonNull<T>(v: T | null | undefined): v is T`。它保留了 `T` 的具体类型，比 `v is {}` 精确得多。

```ts
function isNonNull<T>(v: T | null | undefined): v is T {
  return v !== null && v !== undefined;
}

const raw: (string | null | undefined)[] = ['a', null, undefined];
const clean: string[] = raw.filter(isNonNull);

function compact<T>(xs: (T | null | undefined)[]): T[] {
  return xs.filter(isNonNull);
}
```

**边界/代价**：

- 泛型谓词在**调用点**才确定 `T`；如果实参本身是 `unknown`，`T` 可能是 `unknown`，谓词退化为「非空」而非「具体类型」。
- 谓词不能表达「把 `T` 变成 `NonNullable<T>` 且排除 `0`」这类多条件；需要更复杂的谓词时，拆成多个守卫或改用 schema。
- 谓词与重载结合时，重载解析先于谓词收窄；不要指望用谓词解决重载选择问题（见 [泛型与类型推断](generics-and-inference.md)）。

### 4.5 边界：属性谓词、`this` 与 `filter`

**结论**：谓词只能窄化「传入的那个引用」。`hasName(user)` 检查的是 `user.name`，TS 5.5 不会因此推断出 `u is ...`（实测推断结果仍是 `(u: User) => boolean`），属性收窄也不会自动传播到对象；需要显式声明谓词类型。

```ts
interface User { name?: string }

const hasName = (u: User) => u.name !== undefined;
// 推断结果是 (u: User) => boolean，不是类型谓词

declare const user: User;
if (hasName(user)) {
  // @ts-expect-error user.name 仍是 string | undefined
  user.name.toUpperCase();
}

// 显式声明谓词：把「name 必填」写进返回类型
function hasNameStrict(u: User): u is User & { name: string } {
  return u.name !== undefined;
}
if (hasNameStrict(user)) {
  user.name.toUpperCase(); // 合法
}
```

> 为什么推断不出来：5.5 的推断要求布尔表达式直接收窄**参数本身**；`u.name !== undefined` 收窄的是属性，参数 `u` 的整体类型没有变化，所以不构成谓词。不要指望「检查了某个字段」就自动获得对象级谓词。

`this is T` 用于类的方法式守卫：

```ts
class AsyncNode {
  value: string | null = null;
  isReady(): this is this & { value: string } {
    return this.value !== null;
  }
  run() {
    if (this.isReady()) this.value.toUpperCase();
  }
}
```

**边界/代价**：`this is T` 的 `T` 必须是 `this` 的子类型；它能窄化方法链中的 `this`，但不能窄化外部持有的对象引用。`filter` 只对数组元素有效，对 `Map`/`Set` 需要先转数组或写自定义迭代。

**实践/追问**：把谓词集中在 `guards.ts` 并配单元测试；谓词只做浅层检查，深层结构交给 schema。面试追问「谓词和 `as` 谁更安全」时，答「都不被编译器验证，谓词至少有一个运行时可测试的落点」。

---

## 5. 断言函数

### 5.1 两种签名

**结论**：断言函数用 `asserts` 返回类型声明「函数正常返回时，某个条件/类型必然成立」；它没有返回值（返回 `void`），不成立时**抛错**。两种形式：`asserts condition`（条件断言）与 `asserts v is T`（类型断言）。

```ts
function assert(cond: unknown, msg = 'assertion failed'): asserts cond {
  if (!cond) throw new Error(msg);
}

function assertString(v: unknown): asserts v is string {
  if (typeof v !== 'string') throw new Error(`expected string, got ${typeof v}`);
}

declare const input: unknown;
assertString(input);
input.toUpperCase(); // 调用之后的整个作用域都窄化

assert(typeof input === 'string');
```

**机制**：编译器把「调用一个返回 `asserts ...` 的函数」视为控制流中的一个**终止点**：正常返回意味着断言成立，抛错则离开当前作用域。因此收窄作用于调用点之后的代码，而不是像谓词那样只作用于 `if` 分支。

### 5.2 编译器的硬约束

**结论**：断言函数有六类约束，违反时分别报不同错误；最容易被忽略的是「返回类型必须显式写」与「调用目标必须有显式类型注解」。

| 约束 | 反例 | 结果 |
| --- | --- | --- |
| 必须显式写 `asserts` 返回类型 | `function f(v: unknown) { if (...) throw ... }` | 被当作普通 `void` 函数，**调用处不收窄**（无报错） |
| 调用目标必须是标识符或限定名 | `(0, assert)(x)`、`obj['assert'](x)` | `TS2776` |
| 调用目标里的名字必须有显式类型注解 | `const f = (v: unknown): asserts v is string => ...` 后直接调用 | `TS2775` |
| 不能是 `async` | `async function f(v: unknown): asserts v is string` | `TS1064`（返回类型必须是 `Promise<T>`） |
| 只能断言参数标识符 | 剩余参数、解构元素 | `TS1229` / `TS1230` |
| 返回类型必须是 `void` 语义 | 在断言函数里 `return true` | `TS2322`（`boolean` 不能赋给 `void`） |

```ts
// 1) 忘记写 asserts：调用不窄化
function assertStringLoose(v: unknown) {
  if (typeof v !== 'string') throw new Error('not string');
}
declare const a: unknown;
assertStringLoose(a);
// @ts-expect-error a 仍是 unknown
a.toUpperCase();

// 2) 箭头函数：变量必须显式标注
const assertNumber = (v: unknown): asserts v is number => {
  if (typeof v !== 'number') throw new Error('not number');
};
declare const b: unknown;
// @ts-expect-error TS2775
assertNumber(b);

const assertNumber2: (v: unknown) => asserts v is number = (v) => {
  if (typeof v !== 'number') throw new Error('not number');
};
assertNumber2(b); // 合法
b.toFixed();

// 3) 类实例上的断言方法：实例变量也要显式标注
class Validator {
  assertString(v: unknown): asserts v is string {
    if (typeof v !== 'string') throw new Error('not string');
  }
}
const v1 = new Validator();
declare const c: unknown;
// @ts-expect-error TS2775
v1.assertString(c);

declare const v2: Validator;
v2.assertString(c); // 合法
c.toUpperCase();
```

**机制（编译器锚点）**：TypeScript 5.9.3 `src/compiler/checker.ts` 第 37761~37771 行显示，断言调用目标的校验只在以下条件同时满足时处理：

```text
// checker.ts:37761-37771（TypeScript 5.9.3）
if (
    node.kind === SyntaxKind.CallExpression && !node.questionDotToken &&
    node.parent.kind === SyntaxKind.ExpressionStatement &&
    returnType.flags & TypeFlags.Void && getTypePredicateOfSignature(signature)
) {
    if (!isDottedName(node.expression)) {
        error(node.expression, Diagnostics.Assertions_require_the_call_target_to_be_an_identifier_or_qualified_name);
    }
    else if (!getEffectsSignature(node)) {
        const diagnostic = error(node.expression, Diagnostics.Assertions_require_every_name_in_the_call_target_to_be_declared_with_an_explicit_type_annotation);
        getTypeOfDottedName(node.expression, diagnostic);
    }
}
```

这段代码解释了三件事：

1. **调用目标的校验只在调用本身是独立表达式语句时执行**（`parent.kind === ExpressionStatement`）；`fn?.(x)` 因为 `questionDotToken` 被排除，不会按断言处理（实测不窄化）。工程上应把断言调用写成独立语句。
2. **调用目标只能是标识符或限定名**；`(0, f)(x)`、`obj['f'](x)` 触发 `TS2776`。
3. **调用目标里的名字必须有显式类型注解**；否则无法稳定解析断言的 effect signature，触发 `TS2775`。这不是「箭头函数不能用」，而是「通过变量调用时，变量本身要有注解」。

**边界/代价**：

- 断言函数在运行时**真的会抛错**；如果传入非法数据且没有 try/catch，进程/请求会中断。边界输入应返回 `Result`，而不是用断言代替错误处理。
- `asserts v is T` 不会做深度校验；它只声明「函数返回即 T」，实现仍要自己检查。
- 有些构建工具/压缩器不会删除 `assert` 调用（因为它有副作用）；不要把它当成「只在开发期存在」的零成本检查。

### 5.3 与 `node:assert`、`console.assert`、`invariant` 的区别

**结论**：Node 的 `assert` 是**运行时库**，它的类型声明恰好带 `asserts`，因此能收窄；`console.assert` **只打印不抛错**，没有断言签名，不能收窄；`invariant` 一类用户态库是「条件断言」的常见封装。

| 手段 | 运行时行为 | 类型签名 | 能收窄 |
| --- | --- | --- | --- |
| `node:assert` 的 `assert(value)` | 不满足时抛 `AssertionError` | `asserts value`（`@types/node` 实测） | 是 |
| `assert.ok(value)` | 同上 | `asserts value` | 是 |
| `assert.ifError(value)` | 非 `null`/`undefined` 时抛 | `asserts value is null \| undefined` | 是 |
| `console.assert(cond)` | 只打印错误日志，不抛 | `void` | 否 |
| 自写 `assert(cond)` | 抛 `Error` | `asserts cond` | 是 |
| `zod.parse(data)` | 不匹配时抛 `ZodError` | 返回 `T`（不是 `asserts`） | 是（通过返回值） |

```ts
import assert from 'node:assert';

declare const payload: unknown;
assert(typeof payload === 'object' && payload !== null);
const obj: object = payload; // 断言返回后，payload 窄到 object

declare const maybe: string | null;
console.assert(maybe !== null); // 只打印，不抛错，也没有断言签名
// @ts-expect-error console.assert 不会收窄
maybe.toUpperCase();
```

**边界/代价**：

- `node:assert` 是 Node 内置模块，浏览器打包需要 polyfill 或改用用户态 `invariant`；它会增加包体。
- 有些用户态 `assert` 包在生产构建里被替换成空函数；这时类型仍宣称「返回即成立」，但运行时没有任何检查——这是最危险的「类型谎言」之一。选库时要确认生产行为。
- 断言函数的错误消息可能包含敏感数据；生产环境要控制消息内容。

### 5.4 实践/追问

- 断言函数适合**内部不变量**：配置已加载、依赖已注入、状态机不可能分支。它们应该在「继续执行会得到无意义结果」的地方失败。
- 用户输入/网络响应不要用断言函数当校验器：你需要可恢复的错误、字段级错误信息、国际化；用 schema 解析成 `Result`/`Either`。
- 面试常问「断言函数和类型谓词的区别」：谓词返回 `boolean`、收窄 `if` 分支、可用于表达式；断言返回 `void`、抛错、收窄调用点之后的作用域、约束更多。

---

## 6. 控制流分析（CFA）

### 6.1 赋值收窄与声明类型

**结论**：TypeScript 为每个引用维护一张控制流图；每次赋值、条件判断、`return`/`throw` 都会改变「当前位置的类型」。**收窄后的类型只在当前控制流位置有效，声明类型始终是赋值兼容性的检查基准。**

```ts
let x: string | number = 'a';
x.toUpperCase(); // 此处 x 是 string
x = 1;
x.toFixed();     // 此处 x 是 number

// @ts-expect-error 声明类型仍是 string | number，boolean 不能赋给它
x = true;
```

**机制**：`let x: string | number` 的声明类型是联合；初始化/赋值时，CFA 把当前位置的类型收窄为「赋值表达式的类型与声明类型的交集」。后续再赋值会重新计算；`x = true` 报错，因为赋值检查针对**声明类型**，不是当前收窄类型。

### 6.2 `let` 与 `const`

**结论**：`const` 绑定不可重新赋值，所以收窄结果在闭包里更稳定；`let` 可重新赋值，CFA 必须在赋值点重置收窄。`const` 只保证**绑定**不变，不保证对象内容不变。

| 写法 | 推断/声明类型 | 说明 |
| --- | --- | --- |
| `const a = 'x'` | `'x'` | 字面量类型 |
| `let b = 'x'` | `string` | 拓宽 |
| `const c: 'x' \| 'y' = 'x'` | 声明 `'x' \| 'y'`，当前位置 `'x'` | 赋值兼容按声明类型 |
| `const o = { kind: 'x' }` | `{ kind: string }` | 属性拓宽，判别联合的坑 |
| `const o = { kind: 'x' } as const` | `{ readonly kind: 'x' }` | 保留字面量并只读 |

**边界/代价**：

- `const o = { kind: 'x' }` 的 `kind` 是 `string`，所以不能直接赋给 `{ kind: 'x' }`；这是「判别字段被拓宽」的最常见来源。
- `const arr = [1, 2]` 的类型是 `number[]`，不是 `[1, 2]`；需要元组时写 `const arr = [1, 2] as const` 或显式元组注解。
- `readonly` 只影响 TypeScript 的可写性检查，运行时仍可被 `Object.freeze` 之外的代码修改；不要把它当运行时不可变。

### 6.3 真值、`switch` 与 `never` 收窄

**结论**：CFA 不仅处理 `typeof`，还处理真值、`switch` 的逐个 `case`、以及「所有分支都返回后剩余代码不可达」；当所有成员都被处理完，剩余值的类型是 `never`。

```ts
type Shape =
  | { kind: 'circle'; r: number }
  | { kind: 'square'; side: number }
  | { kind: 'triangle'; base: number; height: number };

function area(s: Shape): number {
  switch (s.kind) {
    case 'circle': return Math.PI * s.r ** 2;
    case 'square': return s.side ** 2;
    case 'triangle': return (s.base * s.height) / 2;
  }
  // 所有分支都 return 后，这里不可达，s 是 never
  const _unreachable: never = s;
  return _unreachable;
}
```

**边界/代价**：CFA 的「不可达」是**静态**的；如果判别字段被拓宽、或者 `switch` 不是穷尽的，尾部代码仍然可达，`never` 赋值就会报错（这正好是第 7 章的穷尽性检查）。

### 6.4 CFA 的保守性：闭包与属性

**结论**：CFA 是**流敏感但过程内**的分析：不建调用图、不做副作用摘要，只在当前函数体内根据赋值与分支传播收窄；进入闭包时，按「绑定是否可变、访问的是否属性」做近似。下表是 7.0.2 与 5.9.3 的实测结果：

| 场景 | 闭包内是否保留收窄 | 说明 |
| --- | --- | --- |
| `const` 原始值/参数（未再赋值） | 保留 | 绑定不可变，闭包看到的是同一个值 |
| 参数在函数体内从未赋值 | 保留 | 同上 |
| `let` 在收窄点之后有赋值 | **失效** | 闭包可能在该赋值之后执行 |
| `let` 的赋值都发生在收窄之前 | 保留 | 后续没有赋值，收窄仍成立 |
| 解构出的 `const` | 保留 | 等价于 const 绑定 |
| 可变属性访问 `obj.p` / `this.state.p` | **不保留** | 对象可能在闭包执行前被修改 |
| `readonly` / `as const` 属性 | **本文实测也不保留** | 闭包边界重置收窄；`readonly` 只阻止对属性自身赋值 |
| 在闭包内调用断言函数 | 只影响闭包内 | 调用点之后的闭包作用域才收窄 |

```ts
declare function schedule(cb: () => void): void;

let token: string | null = 'abc';
if (token !== null) {
  // @ts-expect-error TS18047: 'token' is possibly 'null'
  schedule(() => token.toUpperCase());
}
token = null; // 收窄点之后存在赋值，闭包内回退到声明类型

const store: { user: { name: string } | null } = { user: { name: 'ada' } };
if (store.user !== null) {
  // @ts-expect-error TS18047: 'store.user' is possibly 'null'
  schedule(() => store.user.name);
}
```

**关于 `readonly` 与 constant-reference 分析**：同一函数内，`readonly` 属性不会因为「对自身赋值」而失效（本来就不允许写），所以它的收窄比可变属性更稳；但本文在 7.0.2 实测，`readonly`、`as const`、`Object.freeze` 得到的只读属性，其收窄在**进入闭包后同样丢失**。从行为上看，constant-reference 分析影响的是同一函数内的赋值失效判定，不改变闭包边界。换言之：不要把「属性是 readonly」当成「闭包内还能用旧收窄」的理由；闭包内仍要快照或重新守卫。

```ts
declare function schedule(cb: () => void): void;

const ro: { readonly p: string | number } = { p: 'x' };
if (typeof ro.p === 'string') {
  schedule(() => {
    // @ts-expect-error 闭包内 readonly 属性的收窄同样丢失
    ro.p.toUpperCase();
  });
}
```

### 6.5 三个流传很广、但需要纠正的说法

**结论**：关于 CFA，社区里常听到三句话——「闭包里一律不保留收窄」「函数调用后属性收窄失效」「getter 每次调用视为新值」。**第一句只在部分绑定上成立；后两句作为普遍规则是错的，真实规则见下表。** 把限定条件记住，比背口号有用。

| 说法 | 实测结果（tsc 7.0.2 / 5.9.3） | 真正会失效的情形 |
| --- | --- | --- |
| 闭包内一律不保留收窄 | 错。`const`、未再赋值的参数、赋值都在收窄前的 `let` 都保留 | 可变属性访问失效（`readonly`/`as const` 见 6.4 实测）；`let` 在收窄点之后还有赋值时失效 |
| 函数调用后属性收窄失效 | 错。`obj.p` 的收窄会跨过任意函数调用保留，即使该调用在运行时修改了 `obj.p` | 编译器能看到对 `obj.p` 的**直接赋值**时失效；跨函数的修改它看不见（这是不健全，不是保守） |
| getter 每次调用视为新值 | 错。`b.value` 收窄后，再次读取仍按收窄类型处理 | 运行时 getter 可能返回不同值；编译器不做「访问器可能变化」的建模 |

```ts
declare function mutate(o: { p: string | number }): void;

const obj: { p: string | number } = { p: 'x' };
if (typeof obj.p === 'string') {
  mutate(obj);          // 运行时可能把 obj.p 改成 number
  obj.p.toUpperCase();  // 仍然编译通过：TS 不追踪跨函数修改
}

class TokenStore {
  #n = 0;
  get token(): string | null {
    return this.#n++ === 0 ? 'abc' : null;
  }
}
const store = new TokenStore();
if (store.token !== null) {
  store.token.toUpperCase(); // 编译通过；第二次读取实际是 null
}
```

**为什么**：跨函数/访问器的可变状态分析需要别名分析、调用图、副作用摘要，成本和误报都不可接受；TypeScript 选择「过程内、流敏感、对属性只做直接赋值失效」的近似。代价是**不健全**：编译器可能相信一个已经变化的属性。工程上要在「调用可能修改对象」之后重新取快照或重新守卫，而不是依赖 CFA。

### 6.6 完整例子：为什么回调里报错，以及三种解法

**结论**：回调里报错的根因不是「TS 不支持闭包」，而是「闭包可能在收窄失效之后执行」。解法有三种：**局部快照**（最常用）、**参数传入**（把值固定为参数）、**重新守卫**（在闭包内再检查一次）。

```ts
declare function schedule(cb: () => void): void;
type Store = { user: { name: string } | null };
const store: Store = { user: { name: 'ada' } };

// 报错版本
if (store.user !== null) {
  // @ts-expect-error TS18047
  schedule(() => store.user.name);
}
```

```ts
declare function schedule(cb: () => void): void;
type Store = { user: { name: string } | null };
const store: Store = { user: { name: 'ada' } };

// 解法 1：局部快照（const 绑定，闭包捕获的是快照）
if (store.user !== null) {
  const user = store.user;
  schedule(() => console.log(user.name));
}

// 解法 2：参数传入（把收窄后的值作为实参固定下来）
const run = (u: { name: string }) => schedule(() => console.log(u.name));
if (store.user !== null) run(store.user);

// 解法 3：重新守卫（接受闭包执行时对象可能变化）
schedule(() => {
  if (store.user !== null) console.log(store.user.name);
});
```

**取舍**：

| 解法 | 优点 | 代价/适用 |
| --- | --- | --- |
| 局部快照 | 简单、类型最稳 | 固定的是引用而非深拷贝；对象属性后续变化仍可见 |
| 参数传入 | 依赖显式、易测试 | 需要改函数签名；适合把「已收窄的值」作为输入 |
| 重新守卫 | 对运行时变化最稳 | 闭包内多一次检查；如果对象已变成非法状态，行为要定义 |

### 6.7 CFA 与性能

**结论**：CFA 的成本与「控制流分支数 × 引用数 × 联合成员数」相关；普通业务代码不是瓶颈，但超大判别联合、深层嵌套条件、巨型 `switch` 会拖慢检查。优化手段是**在模块边界写显式类型**、拆分巨型联合、避免在同一函数里堆几百个分支。

- 显式返回类型/参数类型能减少推断链，编译器和 IDE 都更快。
- `never` 穷尽检查本身很便宜：它只比较剩余联合是否为空。
- 类型性能的度量与 `--generateTrace` 见 [tsconfig、构建与类型性能](tsconfig-build-and-type-performance.md)。
- TS 7.0 的 `--checkers <n>` 提供类型检查并行度（默认 4），但复杂联合的流分析本身仍有单点成本；不要把「多核」当成「无限加分支」的理由。

**实践/追问**：如果 IDE 在某个文件变卡，先用 `--generateTrace` 定位是哪个类型/分支爆炸，再拆联合或加显式注解；不要靠 `// @ts-ignore` 掩盖性能问题，那只是把检查推迟到运行时。

---

## 7. 穷尽性检查

`never` 的类型论（底类型、吸收律、与条件类型的关系）已在 [类型系统基础](type-system-foundations.md) 展开；本章只讲「用 `never` 做穷尽性检查」的工程写法，不重复类型论部分。

### 7.1 `never` 赋值的原理

**结论**：在所有成员都被处理的分支之后，剩余值的类型是 `never`；把剩余值赋给 `never` 变量，就能让「新增成员」变成编译错误。

```ts
type Shape =
  | { kind: 'circle'; r: number }
  | { kind: 'square'; side: number }
  | { kind: 'triangle'; base: number; height: number };

function area(s: Shape): number {
  switch (s.kind) {
    case 'circle': return Math.PI * s.r ** 2;
    case 'square': return s.side ** 2;
    case 'triangle': return (s.base * s.height) / 2;
    default: {
      const _exhaustive: never = s;
      return _exhaustive;
    }
  }
}
```

新增 `{ kind: 'hexagon'; ... }` 后，`default` 分支里的 `s` 不再被前面的 `case` 排除，类型是 `{ kind: 'hexagon'; ... }`，不能赋给 `never`，报 `TS2322`：

```text
Type '{ kind: "hexagon"; ... }' is not assignable to type 'never'.
```

**机制**：`switch` 在每个 `case` 后从联合中移除匹配成员；`default` 是「剩余成员」的汇合点。`never` 是空集，只有空集能赋给它；新增成员让剩余集合非空，赋值失败。

### 7.2 四种写法对比

| 写法 | 代码 | 优点 | 边界 |
| --- | --- | --- | --- |
| `const` 哨兵 | `const _: never = s;` | 直观、类型信息明确 | 需要 `default`/尾部可达；`_` 可能被 lint 忽略 |
| `satisfies never` | `s satisfies never;` | 不引入变量、无运行时代码（TS 4.9+） | 仍然是编译期检查，不抛错 |
| `assertNever` | `default: return assertNever(s);` | 运行时也会抛错，适合防御 | 需要额外函数；生产环境会真的抛 |
| 无 `default` 的穷尽 `switch` | 所有 `case` 后 `s` 为 `never` | 代码最少 | 依赖返回类型检查（漏 `case` 报 `TS2366`）；尾部不可达 |

```ts
type Shape =
  | { kind: 'circle'; r: number }
  | { kind: 'square'; side: number }
  | { kind: 'triangle'; base: number; height: number };

function assertNever(x: never): never {
  throw new Error(`Unexpected value: ${JSON.stringify(x)}`);
}

function area2(s: Shape): number {
  switch (s.kind) {
    case 'circle': return Math.PI * s.r ** 2;
    case 'square': return s.side ** 2;
    case 'triangle': return (s.base * s.height) / 2;
    default: return assertNever(s);
  }
}

// satisfies never：不引入变量
function area3(s: Shape): number {
  switch (s.kind) {
    case 'circle': return Math.PI * s.r ** 2;
    case 'square': return s.side ** 2;
    case 'triangle': return (s.base * s.height) / 2;
    default: {
      s satisfies never;
      return 0;
    }
  }
}
```

**边界/代价**：

- `satisfies never` 只做编译期检查，**不会**在运行时抛错；如果新成员来自外部数据，仍需要运行时兜底。
- `const _: never = s` 里的 `_` 如果有 `noUnusedLocals`，需要确认 lint 规则是否豁免 `_` 前缀；否则改用 `satisfies never`。
- 没有 `default` 的 `switch` 在「新增成员」时不一定报错：如果函数返回类型是 `number | undefined`，漏掉的路径会返回 `undefined` 而不报错。显式 `never` 检查更可靠。

### 7.3 与 `satisfies` 的关系

**结论**：`satisfies` 是「校验表达式可赋给某类型，但不改变表达式类型」；它本身不做收窄，也不做穷尽性检查。`s satisfies never` 之所以能检查穷尽性，是因为 `s` 已经被 CFA 收窄成剩余联合，`satisfies` 只是把「剩余联合必须是空集」这个要求表达出来。

```ts
type Shape =
  | { kind: 'circle'; r: number }
  | { kind: 'square'; side: number }
  | { kind: 'triangle'; base: number; height: number };

type Kind = 'circle' | 'square' | 'triangle';

const handlers = {
  circle: (s: Extract<Shape, { kind: 'circle' }>) => Math.PI * s.r ** 2,
  square: (s: Extract<Shape, { kind: 'square' }>) => s.side ** 2,
  triangle: (s: Extract<Shape, { kind: 'triangle' }>) => (s.base * s.height) / 2,
} satisfies { [K in Kind]: (s: Extract<Shape, { kind: K }>) => number };
```

这里 `satisfies` 的价值是**定义处穷尽**：少写一个 key 会报错，多写一个 key 也会报错（对象字面量的多余属性检查）。它不替代 `switch` 里的 `never` 检查——运行时仍要处理未知 `kind`。

**边界/代价**：

- `satisfies` 不会把 `handlers` 的类型改成注解类型；`handlers.circle` 仍保留精确参数类型，这正是它比 `: Record<Kind, Handler>` 好用的地方。
- `satisfies` 检查的是被校验的表达式：把 `Kind` 作为映射键时，新增成员会让 `handlers` 缺 key 而报错；但它管不到 `switch` 分支——没写 `switch` 的地方不会自动获得检查，二者要配合使用。

**实践/追问**：对外 API 的成员新增要当成 breaking change 审查；内部 `switch` 用 `never` 哨兵，表驱动用 `satisfies Record<Kind, ...>`，两处都保留运行时兜底，才能同时覆盖「编译期漏分支」和「运行时脏数据」。

---

## 8. 收窄、断言与 `satisfies` 的区别

**结论**：`as` 是「我保证」、`satisfies` 是「你检查但别改我」、类型守卫是「运行时检查 + 编译期声明」、断言函数是「运行时抛错 + 编译期声明」。四者的信任模型和生效范围完全不同。

| 手段 | 运行时检查 | 编译期检查 | 改变后续控制流 | 类型安全 |
| --- | --- | --- | --- | --- |
| 类型注解 `: T` | 无 | 初始化/赋值兼容性 | 设定声明类型，不额外收窄 | 高（但只到声明） |
| `as T` | 无 | 仅检查「足够重叠」，可用 `as unknown as T` 绕过 | 否 | 低：可撒谎 |
| `as const` | 无 | 字面量/只读推断 | 否 | 高：只影响推断 |
| `satisfies T` | 无 | 完整可赋值检查 + 上下文推断 | 否 | 高：声明处校验 |
| 类型谓词 `v is T` | 有（函数体） | 无（信任声明） | 是（`if` 分支） | 取决于实现 |
| 断言函数 `asserts v is T` | 有（抛错） | 无（信任声明） | 是（调用点之后） | 取决于实现 |
| schema 校验（zod 等） | 有（解析） | 由 schema 推导 | 是（返回值/抛错） | 高：边界可信 |

```ts
declare const raw: unknown;

const a = raw as string;          // 不检查，a 是 string
// @ts-expect-error unknown 不能赋给 string
const b: string = raw;
// @ts-expect-error satisfies 会检查，unknown 不满足 string
const c = raw satisfies string;

const kind = 'circle' as const;   // 'circle'
const kind2 = 'circle' satisfies 'circle' | 'square'; // 'circle'
```

**边界/代价**：

- `as` 不改变控制流：`if (x as string)` 不会让后面的 `x` 变成 `string`；它只改表达式类型。非空断言 `x!` 同理，只是去掉 `null`/`undefined`，不做运行时检查。
- `satisfies` 不改变表达式类型，也不窄化变量；它适合「我想校验这个字面量/对象，但想保留最精确的推断」。
- 谓词/断言的「检查」发生在运行时，但编译器**不验证**检查是否充分；这是它们与 schema 校验的本质区别。
- 在边界（HTTP、`JSON.parse`、`postMessage`、`localStorage`）优先用 schema；在内部不变量用断言；在类型运算用 `satisfies`；`as` 只用于「编译器无法表达但人工已证明」的场景。

**实践/追问**：团队规范里可以把「禁止裸 `as`、边界必须 schema、`switch` 必须 `never`」写成 lint 规则；`as` 出现时要求注释说明不变量，否则 review 不通过。

---

## 9. 建模实践

### 9.1 用判别联合替代可选字段

**结论**：`{ loading: boolean; data?: T; error?: Error }` 允许 8 种组合，其中只有 4 种是合法状态，另外 4 种是非法组合；判别联合把合法状态压缩成 4 个成员，非法组合在类型层面不存在。

| 方案 | 合法状态数 | 非法组合 | 访问 `data` 的前置条件 |
| --- | --- | --- | --- |
| 三个可选字段 | 8（布尔 × 可选 × 可选） | 4 | 手动检查 `!loading && !error && data` |
| 判别联合 | 4 | 0 | `status === 'success'` 后直接访问 |

```ts
type AsyncState<T> =
  | { status: 'idle' }
  | { status: 'loading' }
  | { status: 'success'; data: T }
  | { status: 'error'; error: Error };

function render<T>(s: AsyncState<T>): string {
  switch (s.status) {
    case 'idle': return '等待中';
    case 'loading': return '加载中';
    case 'success': return `成功：${String(s.data)}`;
    case 'error': return `失败：${s.error.message}`;
    default: {
      const _exhaustive: never = s;
      return _exhaustive;
    }
  }
}
```

### 9.2 Result / Option

**结论**：`Result<T, E>` 用 `ok` 布尔字面量判别，强制调用方处理错误分支；`Option<T>` 用 `some` 判别，替代「`T | null` + 到处判空」。

```ts
type Result<T, E = Error> =
  | { ok: true; value: T }
  | { ok: false; error: E };

function unwrap<T, E>(r: Result<T, E>): T {
  if (r.ok) return r.value;
  throw r.error;
}

type Option<T> = { some: true; value: T } | { some: false };

function orElse<T>(o: Option<T>, fallback: T): T {
  return o.some ? o.value : fallback;
}
```

**边界/代价**：`Result` 的 `E` 默认 `Error`，但业务错误往往是可判别联合（`{ code: 'NOT_FOUND' } | { code: 'TIMEOUT' }`）；把错误也建模成判别联合，调用方才能穷尽处理。`throw r.error` 在类型上允许任意 `E`，但非 `Error` 值会丢失堆栈，工程上应把 `E` 约束为 `Error` 或带 `cause` 的错误对象。

### 9.3 表单字段与事件

**结论**：表单字段的「类型」与「值类型」应该绑定在同一个判别联合里；事件用 `type` 判别，处理函数按 `switch` 分派。

```ts
type Field =
  | { type: 'text'; value: string }
  | { type: 'number'; value: number }
  | { type: 'checkbox'; value: boolean };

function serialize(f: Field): string {
  switch (f.type) {
    case 'text': return f.value;
    case 'number': return f.value.toFixed(2);
    case 'checkbox': return f.value ? '1' : '0';
  }
}

type UiEvent =
  | { type: 'click'; x: number; y: number }
  | { type: 'keydown'; key: string; meta: boolean };

function handle(e: UiEvent): string {
  switch (e.type) {
    case 'click': return `${e.x},${e.y}`;
    case 'keydown': return e.meta ? `Meta+${e.key}` : e.key;
  }
}
```

**边界/代价**：表单的运行时值来自 DOM，`input.value` 永远是 `string`；判别联合描述的是**解析后**的模型，解析器负责把字符串转成 number/boolean 并处理非法输入。不要把判别联合当成运行时校验。

### 9.4 Redux action 联合

**结论**：Redux 的 action 天然是判别联合：`type` 是判别字段，`payload` 随 action 变化。reducer 用 `switch (action.type)` 收窄，穷尽性检查保证新增 action 时所有 reducer 都更新。

```ts
type Todo = { id: string; title: string; done: boolean };

type TodoAction =
  | { type: 'todos/added'; payload: Todo }
  | { type: 'todos/toggled'; payload: { id: string } }
  | { type: 'todos/removed'; payload: { id: string } };

function reducer(state: Todo[], action: TodoAction): Todo[] {
  switch (action.type) {
    case 'todos/added':
      return [...state, action.payload];
    case 'todos/toggled':
      return state.map(t =>
        t.id === action.payload.id ? { ...t, done: !t.done } : t
      );
    case 'todos/removed':
      return state.filter(t => t.id !== action.payload.id);
    default: {
      const _exhaustive: never = action;
      return state;
    }
  }
}
```

Redux Toolkit 的 `createSlice` 会自动从 reducers 生成 action 联合，`PayloadAction<T>` 把 payload 类型绑定到 action；原理与上面一致，细节见 [Redux 常见面试题总结](../redux/summary.md) 与 [Redux Toolkit 2.x 工程化详解](../redux/redux-toolkit-deep-dive.md)。

### 9.5 API 响应与嵌套判别

**结论**：HTTP 响应先按 `ok` 判别传输层结果，再按业务 `code` 判别错误类型；两层判别联合让调用方既能处理网络失败，也能穷尽业务错误。

```ts
type ApiError =
  | { code: 'NOT_FOUND'; message: string }
  | { code: 'TIMEOUT'; message: string; retryable: true }
  | { code: 'UNAUTHORIZED'; message: string };

type ApiResponse<T> =
  | { ok: true; data: T; traceId: string }
  | { ok: false; error: ApiError; traceId: string };

function read<T>(r: ApiResponse<T>): T | null {
  if (!r.ok) {
    console.error(r.error.code, r.error.message, r.traceId);
    return null;
  }
  return r.data;
}
```

**边界/代价**：服务端返回的 JSON 不受类型系统约束；`ApiResponse<T>` 只是客户端的**期望模型**，必须用 schema 校验（或至少检查 `ok` 字段）后再断言。契约治理见 [API 设计与契约治理](../../system-design/api-design-and-contract-governance.md)。

**实践/追问**：先定义传输层 `ok`/HTTP 状态与业务 `code` 的映射，再写判别联合；错误码用字面量联合而不是 `string`，否则穷尽处理又会退化。面试追问「前端如何保证接口类型安全」时，答「契约生成 + 运行时 schema + 判别联合」三层，而不是只答「定义 interface」。

---

## 10. 边界与代价

### 10.1 失效场景总表

| 症状 | 根因 | 修复 |
| --- | --- | --- |
| `Property 'x' does not exist on type 'A \| B'` | 还没收窄就访问分支私有属性 | 加判别/`in`/谓词收窄 |
| `kind === 'a'` 后仍不窄化 | 判别字段是 `string`、被拓宽、或成员含多个字面量 | 注解/`satisfies`/`as const`；确保字面量 |
| 分支里类型是 `never` | 谓词说谎、交叉了互斥成员、穷尽检查真的漏了 | 检查谓词实现；拆分交叉；补分支 |
| 回调里 `possibly null/undefined` | 属性收窄不进入闭包；或 `let` 在收窄后有赋值 | 快照、参数传入、重新守卫（6.6） |
| 属性已变但仍按旧类型使用 | TS 不追踪跨函数修改/getter 变化（不健全） | 调用后重新取快照/重新守卫 |
| `instanceof` 对接口恒 false | 接口没有运行时构造器 | 改用判别联合或类型谓词 |
| `typeof v === 'object'` 后仍可能 null | `typeof null === 'object'` | 先 `v !== null`，或用 `v && typeof v === 'object'` |
| `'x' in obj` 误判 | `in` 查原型链 | 用 `Object.hasOwn` + 判别字段 |
| 断言函数调用后不收窄 | 没写 `asserts`、调用目标没注解、用了 `?.()` | 补显式返回类型/变量注解；改成独立语句 |
| 生产环境断言被移除 | 用户态 `assert` 被构建替换为空函数 | 用不会被移除的校验，或 schema |
| 新增成员没被发现 | 判别字段拓宽、`default` 吞掉、没有 `never` 检查 | 加 `never`/`satisfies never`，审查 `default` |
| 类型检查变慢 | 巨型判别联合、深层条件、单函数数百分支 | 拆分联合、显式边界类型、`--generateTrace` 定位 |

### 10.2 代价清单

- **判别联合的维护成本**：每加一个成员，所有 `switch` 都要改；这是特性不是缺陷——编译器会告诉你哪里漏了，前提是写了 `never` 检查。
- **断言函数的运行时成本**：抛错、堆栈、错误消息；热路径不要用断言做逐元素校验。
- **谓词的信任成本**：实现写错不会报错，测试要覆盖「合法值返回 true」「非法值返回 false」两个方向，尤其是浅层检查。
- **CFA 的不健全**：属性/getter 的收窄可能过期；涉及可变共享状态时，快照比收窄可靠。
- **类型性能**：超大联合 + 深层条件类型会拖慢 IDE；把复杂类型收敛在模块边界，业务代码用简单别名。

---

## 11. 高频追问集

**Q1：TypeScript 是如何做类型收窄的？**

A：编译器为每个引用建立控制流图，在 `if`/`switch`/赋值/`return` 等节点上根据**运行时证据**（`typeof`、`instanceof`、`in`、真值、相等、判别字段）或**用户声明**（类型谓词、断言函数）把当前类型替换为更具体的类型；收窄只在当前控制流位置有效，声明类型仍是赋值检查的基准。

**Q2：`is` 和 `as` 有什么区别？**

A：`as` 是类型断言，只改表达式的静态类型，不做运行时检查，也不改变后续控制流；`is` 是类型谓词的返回类型，函数在运行时返回 `boolean`，调用点的 `if` 分支据此收窄。`as` 可以撒谎且不需要实现；`is` 也需要实现，但至少有一个运行时检查的落点。两者「实现是否与声明一致」都不被编译器验证，安全边界不同。

**Q3：断言函数有哪些限制？**

A：必须显式写 `asserts ...` 返回类型（否则退化为普通 `void` 函数）；调用目标必须是标识符/限定名（`TS2776`），变量调用时变量必须有显式类型注解（`TS2775`）；不能是 `async`（`TS1064`）；不能断言剩余参数/解构元素（`TS1229`/`TS1230`）；返回类型必须是 `void` 语义；调用应当是独立表达式语句，`?.()` 不会被识别。

**Q4：为什么回调里收窄会失效？三种解法？**

A：闭包可能在收窄失效之后执行：`let` 在收窄点后有赋值，或访问的是对象属性（属性收窄不进入闭包），编译器就回退到声明类型/属性类型。解法：局部 `const` 快照、把收窄后的值作为参数传入、在闭包内重新守卫。

**Q5：`never` 穷尽检查怎么写？为什么能发现新成员？**

A：在 `default`/尾部写 `const _: never = value;` 或 `value satisfies never;`。所有成员都被 `case` 排除后，剩余类型是 `never`；新增成员使剩余类型非空，不能赋给 `never`，编译失败（`TS2322`）。这是编译期检查，运行时仍需兜底。

**Q6：如何设计可辨识联合？判别字段为什么必须是字面量？**

A：给每个成员一个同名、必填、字面量类型的判别字段（`kind`/`type`/`status`/`ok`），各成员的值互不重叠；用 `switch` 或比较收窄。字面量是收窄的依据：`string` 与任何字符串重叠，无法排除成员；对象字面量的属性还会拓宽，需要注解、`satisfies` 或 `as const` 保留字面量。

**Q7：`A & B` 冲突属性为什么是 `never`？**

A：交叉要求同时满足 A 和 B；同名属性类型取交集，`string & number` 没有值，归约为 `never`。`never` 可赋给任何类型，所以读取不报错，直到调用方法或运行时才暴露；判别字段（字面量）冲突更会让整个交叉归约为 `never`。

**Q8：`interface extends` 和交叉类型有什么区别？**

A：`extends` 在声明处检查兼容性，冲突报 `TS2430`，同名方法冲突也报错；交叉延迟到使用处，属性冲突变 `never`，方法冲突变重载（两个签名都可调用），不报错。公共契约用 `extends`，内部组合用交叉。

**Q9：`satisfies` 和类型注解、`as` 有什么区别？**

A：注解设定声明类型并检查初始化；`as` 只改表达式类型、不做运行时检查；`satisfies` 校验表达式可赋给目标类型，但保留表达式最精确的推断类型，且不改变控制流。`satisfies` 适合「既要校验又要保留字面量/精确结构」的场景。

**Q10：`typeof`、`instanceof`、`in` 各自的边界？**

A：`typeof` 对原始类型和函数可靠，但 `typeof null === 'object'`，对象不细分；`instanceof` 依赖原型链，接口/类型别名不可用，跨 realm 失效，原始值恒 `false`；`in` 查原型链会误判（`'toString' in {}`），可选属性只证明存在不证明非空，键必须是字面量。

**Q11：类型谓词写错了会怎样？**

A：编译器不检查函数体与谓词声明是否一致。写错会把错误类型带到调用点：真分支可能变成 `never`，或者把非法值当成合法类型，运行时崩溃。官方明确说显式谓词并不比 `as` 更安全；谓词要配测试，深层校验用 schema。

**Q12：大量判别联合会影响编译性能吗？**

A：会。CFA 的成本随控制流分支、引用数、联合成员数增长；上百成员、深层嵌套 `switch`、巨型条件类型会拖慢检查。拆分联合、在模块边界写显式类型、用 `--generateTrace` 定位热点；TS 7.0 的 `--checkers` 能并行文件级检查，但不能消除单文件内的复杂流分析。

---

## 12. 参考资料

- TypeScript Handbook · Narrowing（`typeof`/真值/相等/`in`/`instanceof`/类型谓词/判别联合/`never` 穷尽检查）：<https://www.typescriptlang.org/docs/handbook/2/narrowing.html>
- TypeScript 2.0 Release Notes · Tagged union types（判别联合的引入，字符串字面量判别字段）：<https://www.typescriptlang.org/docs/handbook/release-notes/typescript-2-0.html#tagged-union-types>
- TypeScript 2.7 Release Notes · Type guards inferred from `in` operator：<https://www.typescriptlang.org/docs/handbook/release-notes/typescript-2-7.html#type-guards-inferred-from-in-operator>
- TypeScript 3.7 Release Notes · Assertion functions（`asserts condition` / `asserts v is T`）：<https://www.typescriptlang.org/docs/handbook/release-notes/typescript-3-7.html#assertion-functions>
- TypeScript 4.4 · Control Flow Analysis of Aliased Conditions and Discriminants：<https://devblogs.microsoft.com/typescript/announcing-typescript-4-4/#control-flow-analysis-of-aliased-conditions-and-discriminants>
- TypeScript 4.9 · The `satisfies` operator：<https://devblogs.microsoft.com/typescript/announcing-typescript-4-9/#the-satisfies-operator>
- TypeScript 5.3 · Narrowing with `switch (true)`：<https://devblogs.microsoft.com/typescript/announcing-typescript-5-3/#narrowing-with-switch-true>
- TypeScript 5.5 · Inferred Type Predicates（四条推断条件、`filter` 行为变化）：<https://devblogs.microsoft.com/typescript/announcing-typescript-5-5/#inferred-type-predicates>
- TypeScript 编译器断言调用检查（`checker.ts:37761-37771`，5.9.3）：<https://github.com/microsoft/TypeScript/blob/v5.9.3/src/compiler/checker.ts#L37761-L37771>
- TypeScript 诊断信息（`TS2775`/`TS2776`/`TS1064`/`TS1229`/`TS1230`/`TS2430` 的官方文案）：<https://github.com/microsoft/TypeScript/blob/v5.9.3/src/compiler/diagnosticMessages.json>
- `@types/node` 的 `assert` 声明（`asserts value`、`asserts value is null | undefined`）：<https://github.com/DefinitelyTyped/DefinitelyTyped/blob/master/types/node/assert.d.ts>
- MDN · `typeof`：<https://developer.mozilla.org/zh-CN/docs/Web/JavaScript/Reference/Operators/typeof>
- MDN · `instanceof`：<https://developer.mozilla.org/zh-CN/docs/Web/JavaScript/Reference/Operators/instanceof>
- MDN · `in`：<https://developer.mozilla.org/zh-CN/docs/Web/JavaScript/Reference/Operators/in>
- npm `typescript`（7.0.2 版本基线）：<https://www.npmjs.com/package/typescript>

---

## 附：一页速记

**联合/交叉**

1. `A | B` 是并集，`A & B` 是交集；联合只保证共同成员可用，交叉合并所有成员。
2. `T | never = T`，`T & never = never`；`unknown` 是顶，`any` 传染。
3. 同名属性类型冲突 → 属性 `never`；`never` 可赋给任何类型，读取不报错，调用方法才报错。
4. 字面量判别字段冲突 → 整个交叉归约为 `never`。
5. `interface extends` 冲突报 `TS2430`；交叉冲突静默变 `never`/重载。

**收窄手段**

6. `typeof` 管原始类型和函数，`typeof null === 'object'`；`instanceof` 管类实例，接口/跨 realm 不行；`in` 查原型链，可选属性仍可能 `undefined`。
7. 真值判断会误杀 `''`/`0`/`NaN`；判空用 `!= null` 或 `!== undefined`。
8. `Array.isArray` 跨 realm 安全但只到 `any[]`；`switch` 用 `===`，`case` 必须是字面量。
9. 判别联合 = 同名 + 字面量 + 互不重叠；`kind: string` 不构成判别，对象字面量需注解/`satisfies`/`as const`。
10. 谓词 `v is T` 是运行时检查 + 编译期声明，编译器不验证实现；TS 5.5 起单 return、不修改参数、无显式 `boolean` 时可自动推断。
11. 断言函数 `asserts v is T` 返回 `void`、失败抛错；必须显式返回类型、调用目标显式注解；`async`/剩余参数/解构元素都不行。

**CFA**

12. 收窄只在当前控制流位置有效，声明类型仍是赋值检查基准。
13. 闭包内：`const`/未再赋值的参数保留；`let` 在收窄后有赋值则失效；**可变属性访问不保留**（`readonly`/`as const` 本文实测也不保留，见 6.4）。
14. 函数调用不会让属性收窄失效（TS 不追踪跨函数修改）；getter 也不会被当成新值——这两点是不健全（unsound），不能当安全保证。
15. 回调报错的三解法：`const` 快照、参数传入、闭包内重新守卫。

**穷尽与选型**

16. `default: const _: never = value` 或 `value satisfies never`；新增成员 → `TS2322`。
17. `never` 检查是编译期的，运行时仍要兜底；`satisfies` 只校验不改变类型。
18. `as` 只改类型不检查；`satisfies` 校验但保留精确类型；谓词/断言是运行时检查 + 声明；边界数据用 schema。
19. 状态机、`Result`、表单、Redux action、API 响应都用判别联合；非法状态在类型层面不存在。
20. 代价：判别联合每加成员要改所有 `switch`；断言有运行时开销；谓词可能说谎；CFA 对属性/getter 不健全。

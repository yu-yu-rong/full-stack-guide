# 泛型与类型推断：从约束到 const 类型参数

> 一句话概括：泛型不是「让函数接受任意类型」，而是**把类型作为参数传进去，并在输入、输出、键与值之间维持同一条关系**；推断则是编译器在你省略类型实参时，按实参、上下文与约束反推这条关系的过程。回答泛型题的关键不是背语法，而是说清「候选从哪来、约束怎么卡、推断失败回退到哪」。

预计阅读时间：大约 95 分钟

所属主题：[TypeScript 常见面试题总结](summary.md)

**版本基线**：以 **TypeScript 7.0.2** 为基线（2026-07-08 GA 的 Go 原生移植，npm `typescript@latest` 实测 7.0.2），**TypeScript 6.0**（2026-03-23，最后一个 JS 代码库版本）作迁移对照；5.x 只用于标注特性引入版本与历史行为差异。6.0/7.0 的 `strict` 默认为 `true`、`target` 为浮动的最新稳定 ES，因此文中示例默认按 `--strict` 语义讨论，不再逐例声明。类型系统锚点以 7.0.2 的 `lib.*.d.ts` 与本地 `tsc --strict --noEmit` 实测为准；编译器实现锚点用 5.x/6.0 的 `src/compiler/checker.ts`（7.0 为 Go 重写，对应模块**未逐行核实**，不编造 Go 文件路径）。除特别注明外，文中的 `ts` 示例已在 **TypeScript 7.0.2 / `--strict --noEmit`** 下编译通过。

---

## 0. 阅读路线与目录

| 读者 | 建议章节 | 关注点 |
| --- | --- | --- |
| 初级（1 年内） | 1、2、5.1~5.5、12、高频追问 Q1~Q3 | 泛型函数怎么写、`<T>` 是什么意思、`useState([])` 为什么报错 |
| 中级（1~3 年） | 3、4、5.6~5.7、6、9、10 | 约束与默认值、推断来源与回退、重载选择、`this` 类型 |
| 高级（3 年+） | 7、8、9.5、11、12 | `const` 类型参数、变型与 `strictFunctionTypes`、库重载解读、API 设计 |
| 选型/架构 | 6.4、7.5、9.4、11、12 | `NoInfer` 与 `const T` 该不该上、重载还是联合、泛型 API 的推断体验 |

**目录**

1. 为什么需要泛型：三个反例
2. 声明形态：函数、接口、别名、类
3. 约束 `extends`：从对象形状到 `keyof`
4. 默认类型参数：`<T = string>` 的适用边界
5. 推断来源：实参、上下文、返回值与字面量拓宽
6. `NoInfer<T>`：阻止兜底值污染推断
7. `const` 类型参数：让调用点近似 `as const`
8. 泛型与变型：协变、逆变与 `strictFunctionTypes`
9. 重载：签名、顺序与库 API 解读
10. `this` 类型与多态 `this`
11. 泛型设计原则：关系、契约与推断体验
12. 常见坑与排查
13. 高频追问集
14. 参考资料
- 附：一页速记

---

## 1. 为什么需要泛型：三个反例

**结论**：泛型解决的不是「类型太少」，而是「类型之间的关系丢失」。`any` 丢掉检查，联合类型丢掉相关性，重载堆叠丢掉可维护性；泛型用**类型参数化 + 关系保持**同时补上这三块。

### 1.1 反例一：`any` 让信息双向丢失

```ts
function firstAny(arr: any[]): any {
  return arr[0];
}

const n = firstAny([1, 2, 3]);
n.toUpperCase(); // 编译通过，运行时 TypeError
```

`any` 的问题有两层：

| 位置 | 后果 |
| --- | --- |
| 参数 `any[]` | 任何东西都能传，数组元素类型不参与检查 |
| 返回值 `any` | 污染下游：`n` 之后的所有属性访问、调用都不再检查 |
| 类型关系 | 「返回第一个元素」这个语义完全没表达，`firstAny([1])` 可以是 `string` |

`any` 是双向逃生舱：进也放行、出也放行。用 `unknown` 只能堵住出口，仍然表达不了「出参与入参同型」。

### 1.2 反例二：联合类型让相关性爆炸

```ts
function wrap(x: string | number): { value: string | number } {
  return { value: x };
}

const w = wrap(1);
// w.value 的类型是 string | number，拿不回 number
```

参数用联合、返回值也用联合，看似「支持多种类型」，实际丢了两件东西：

- **相关性**：`wrap(1)` 的 `value` 一定是 `number`，但类型系统不知道；
- **组合爆炸**：两个参数各有 n 种类型，要精确表达就得 n² 种组合。`pair(a, b)` 想让 `a`、`b` 同型并保留各自类型，联合类型写法是 `[string, string] | [number, number] | ...`，类型数量随参数个数指数增长。

```mermaid
flowchart LR
    A["参数 1：string / number / boolean"] --> C["联合组合"]
    B["参数 2：string / number / boolean"] --> C
    C --> D["精确类型需要 3 × 3 = 9 种组合"]
    D --> E["再加一个参数 → 27 种"]
```

### 1.3 反例三：重载堆叠

```ts
function pair(a: string, b: string): [string, string];
function pair(a: number, b: number): [number, number];
function pair(a: boolean, b: boolean): [boolean, boolean];
function pair(a: unknown, b: unknown): [unknown, unknown] {
  return [a, b];
}
```

三个类型、两个参数就要 3 条签名；混合类型（`string` + `number`）还得继续加。每加一种类型，重载数量线性增长，签名的维护成本、错误信息长度、编辑器补全噪音一起上涨。而且重载只能表达「列举过的组合」，表达不了「任意同型组合」。

### 1.4 泛型 = 类型参数化 + 关系保持

```ts
function pair<T>(a: T, b: T): [T, T] {
  return [a, b];
}

const p1 = pair(1, 2);        // [number, number]
const p2 = pair("a", "b");    // [string, string]
// pair(1, "b");              // 报错：T 不能同时是 number 和 string
```

这条签名做了两件事：

1. **类型参数化**：`T` 是一个「类型变量」，调用时才绑定具体类型；
2. **关系保持**：两个参数、返回值都用同一个 `T`，于是「同型」和「返回值等于参数类型」被写进了类型。

用一句话区分三种写法：

| 写法 | 表达的能力 | 丢失的信息 |
| --- | --- | --- |
| `any` | 接受一切、返回一切 | 所有类型信息 |
| 联合类型 | 接受若干已知类型的并集 | 输入与输出的对应关系 |
| 重载 | 列举若干具体调用形态 | 未列举的组合、参数间关系 |
| 泛型 | 对任意类型保持同一关系 | 运行时仍不做检查（类型擦除） |

### 1.5 与 JavaScript 无泛型时的表达方式对比

JavaScript 运行时没有类型，所谓「泛型」只能靠文档、JSDoc 或运行时校验：

| 表达方式 | 能表达什么 | 丢失什么 |
| --- | --- | --- |
| 动态类型 + 运行时判断 | 接受任意值，出错在运行时 | 编译期完全无关系 |
| JSDoc `@template` + `checkJs` | 编辑器提示与部分检查 | 需要工具链开启、表达力弱于 TS |
| TypeScript 泛型 | 编译期参数化与关系推导 | 运行时不存在（类型擦除） |
| 运行时 Schema（zod 等） | 运行时校验数据结构 | 与静态类型的同步成本 |

[ES6+ 与现代 JavaScript](../javascript/es6-plus-and-modern-js.md) 里的解构、展开、`Map` 是**值层面**的复用；泛型是**类型层面**的复用。二者经常配合：`function pick<T, K extends keyof T>(obj: T, keys: K[]): Pick<T, K>` 就是把「按 key 取值」的值语义提升成了类型关系。

> **追问：`any` 和泛型都能「接受任意类型」，区别是什么？**
> `any` 放弃检查，进出都不管；泛型保留「进来什么、出去什么」的关系，仍然做约束与赋值检查。`function id<T>(x: T): T` 与 `function id(x: any): any` 在调用侧都能接收任意值，但前者能把 `"a"` 的字面量类型带回来，后者带回来的是 `any`。

---

## 2. 声明形态：函数、接口、别名、类

**结论**：泛型可以挂在函数、接口、类型别名、类上；调用时**能推断就不写**，写就要按位置写全。四种形态的差别不在「能力」，而在「类型参数属于谁、在哪里被绑定」。

### 2.1 泛型函数

```ts
function first<T>(xs: T[]): T | undefined {
  return xs[0];
}

const a = first([1, 2, 3]);      // number | undefined
const b = first<string>(["a"]);  // 显式传参
// first<number>(["a"]);         // 报错：string 不能赋给 number
```

**机制**：`<T>` 是声明处的类型参数列表；调用时编译器先尝试从实参推断 `T`，推断成功就用推断结果，显式写了 `<number>` 就以显式为准并检查实参。

**边界**：

- 泛型箭头函数在 `.ts` 里写 `<T>(x: T) => x`，在 `.tsx` 里必须写成 `<T,>` 或 `<T extends unknown>`，否则 `<T>` 会被解析成 JSX 标签；
- 显式类型实参**没有命名参数**，必须按声明顺序给；只给一部分时，剩下的必须能靠默认值补齐（见 4.1）；
- 显式传参不是「断言」：`first<number>(["a"])` 仍会检查实参，不会绕过类型系统。

### 2.2 泛型接口

```ts
interface Box<T> {
  value: T;
  map<U>(fn: (value: T) => U): Box<U>;
}

declare const numBox: Box<number>;
const strBox = numBox.map(n => n.toFixed(2)); // Box<string>
```

接口适合描述「容器 / 服务 / 仓库」这类带类型参数的对象形状。方法上还可以再引入自己的类型参数（`map<U>`），形成「外层 T、内层 U」的两级参数。

### 2.3 泛型类型别名

```ts
type Result<T, E = Error> =
  | { ok: true; value: T }
  | { ok: false; error: E };

type AsyncResult<T> = Promise<Result<T>>;
```

类型别名常用于组合：`Result<T, E>` 把「成功值类型」和「错误类型」都参数化，配合判别联合（见 [联合类型与收窄](union-narrowing-and-flow.md)）可以在 `if (r.ok)` 后精确收窄。

### 2.4 泛型类

```ts
class Stack<T> {
  private items: T[] = [];

  push(item: T): this {
    this.items.push(item);
    return this;
  }

  pop(): T | undefined {
    return this.items.pop();
  }
}

const stack = new Stack<number>();
stack.push(1);
// stack.push("a"); // 报错
```

**边界**：泛型类的**静态成员不能引用类的类型参数**（`static` 属于类本身，而 `T` 属于每个实例化），编译器报 `TS2302`：

```ts
class Box<T> {
  static make(value: T) { return { value }; }
  //     ~~~~ error TS2302: Static members cannot reference class type parameters.
}
```

需要静态工厂时，把类型参数提到方法上：`static make<U>(value: U) { return new Box<U>(); }`（静态方法自己的 `U` 与类的 `T` 无关）。

### 2.5 显式传参与推断

| 场景 | 写法 | 结果 |
| --- | --- | --- |
| 能从实参推断 | `first([1, 2])` | `number \| undefined` |
| 推断不出 / 想固定 | `first<number>([])` | `number \| undefined` |
| 泛型类实例化 | `new Stack<string>()` | `Stack<string>` |
| 类型别名 | `Result<User>` | `E` 取默认 `Error` |
| 只给部分类型实参 | `Pair<number>`（`B` 有默认值） | `[number, string]` |
| 只给部分且后者无默认 | `Pair2<number>` | 报错：需要 2 个类型实参 |

TypeScript **不支持部分类型实参推断**（也没有命名类型实参）：一旦显式写出类型实参，就必须从第一个开始按位置给，未给的只能走默认值，不能「这个显式、那个推断」。

### 2.6 类型参数命名惯例

| 名称 | 惯例含义 | 典型签名 |
| --- | --- | --- |
| `T` | 通用类型（Type） | `identity<T>(x: T): T` |
| `K` | 键（Key） | `get<T, K extends keyof T>(o: T, k: K): T[K]` |
| `V` | 值（Value） | `Map<K, V>`、`entries<V>()` |
| `E` | 元素（Element）或错误（Error） | `Result<T, E>`、`Array<E>` |
| `U`、`R` | 第二个类型 / 返回类型 | `map<U>(fn: (x: T) => U): U[]` |
| `P`、`S` | Props / State | React 组件与 hook 类型 |
| `A`、`B` | 任意两个类型（教学示例） | `pipe<A, B>(f: (a: A) => B)` |

命名是约定不是语法。公开 API 里用有意义的名字（`Key`、`Value`、`Props`）比单字母更利于阅读；但短小的局部泛型用 `T`、`U` 是社区惯例，不必教条。

---

## 3. 约束 `extends`：从对象形状到 `keyof`

**结论**：`T extends C` 不是「继承」，而是「`T` 必须是 `C` 的子类型」。约束的价值有两个：让泛型体内能安全访问 `C` 的成员；把「调用方必须满足的契约」写进签名，而不是留到运行时。

### 3.1 对象形状约束

```ts
function pluckIds<T extends { id: string }>(items: T[]): string[] {
  return items.map(item => item.id); // 没有约束时 item.id 不存在
}

pluckIds([{ id: "1", name: "a" }]); // T 保留 { id: string; name: string }
pluckIds([{ name: "a" }]);          // 报错：缺少 id
```

**机制**：约束是最低契约，不是「把 T 收窄成 `{ id: string }`」。`T` 仍然保留实参的完整类型（包括 `name`），只是保证至少有 `id`。这正是泛型比「参数直接标注 `{ id: string }[]`」更强的地方：后者会丢掉额外字段。

**边界**：对象字面量直接传参时会触发**多余属性检查**（excess property check），报 `TS2353`，而不是约束失败：

```ts
pluckIds([{ id: "1", extra: true }]); // OK：T 捕获了 { id: string; extra: boolean }，约束只要求至少有 id
const bad = { idd: "1" };
pluckIds([bad]);                      // 报错：Property 'id' is missing（TS2741/TS2345，取决于嵌套位置）
```

`extra` 能通过，是因为约束 `{ id: string }` 只是最低要求，`T` 保留了完整类型；如果函数参数直接写成 `{ id: string }[]`（不用泛型），同样的调用反而会触发多余属性检查。是否触发还取决于「新鲜度」（freshness）：直接写在调用里的对象字面量更严格，先赋给变量再传则按结构兼容检查。

### 3.2 `keyof` 约束：`K extends keyof T`

这是泛型里最重要的「双参数关系」模式：

```ts
function get<T, K extends keyof T>(obj: T, key: K): T[K] {
  return obj[key];
}

const s = get({ id: 1, name: "a" }, "name"); // string
const n = get({ id: 1, name: "a" }, "id");   // number
get({ id: 1 }, "missing");                    // TS2345
```

三个位置各司其职：

| 位置 | 作用 |
| --- | --- |
| `K extends keyof T` | 限制 `key` 只能是 `T` 的键 |
| 参数 `key: K` | 把调用方实际传的键保留为字面量类型 |
| 返回 `T[K]` | 用索引访问类型把「键」映射回「值类型」 |

如果写成 `function get<T>(obj: T, key: string): unknown`，就丢了 `K` 与返回值的关系；写成 `key: keyof T` 再返回 `T[keyof T]`，则只能得到所有值的联合，无法根据具体键收窄。`K` 必须作为独立类型参数出现，关系才成立。

**边界**：`keyof T` 对索引签名会退化为 `string | number`；对联合类型会取交集（`keyof (A | B)` 是公共键）。这些细节见 [条件、映射与模板字面量类型](conditional-mapped-and-template-types.md)。

### 3.3 联合约束

```ts
function toKey<T extends string | number>(value: T): string {
  return String(value);
}
```

联合约束适合「允许若干类型，但不需要保留更细关系」的场景。它的边界是：`T` 仍然是一个联合，函数体内不能假设具体分支；若需要「输入 string 返回 string[]、输入 number 返回 number[]」这种**按类型分支的返回关系**，就要用条件类型，而不是联合约束：

```ts
type Boxed<T> = T extends string ? { text: T } : { num: T };

function box<T extends string | number>(value: T): Boxed<T> {
  return (typeof value === "string"
    ? { text: value }
    : { num: value }) as Boxed<T>; // 实现处需要断言，签名处关系是精确的
}

const b1 = box("a"); // { text: "a" }
const b2 = box(1);   // { num: 1 }
```

### 3.4 条件式 / 映射式约束

约束本身可以是一个映射类型，用来表达「所有属性都满足某条件」：

```ts
type StringProps<T> = { [K in keyof T]: string };

function assertStringProps<T extends StringProps<T>>(obj: T): T {
  return obj;
}

assertStringProps({ a: "x", b: "y" }); // OK
assertStringProps({ a: "x", b: 1 });   // TS2322：number 不能赋给 string
```

也可以写成 `T extends Record<keyof T, string>`，效果相近。**代价**：自引用约束（约束里出现 `T` 自己）会增加类型检查成本，错误信息也更绕；属性很多时，报错会指向具体某个属性而不是「约束不满足」。这类约束适合边界清晰的配置对象，不建议套在深层嵌套的大型类型上。

### 3.5 `T extends object` vs `Record<string, unknown>`

这两个约束经常被混用，行为差别很大：

| 约束 | 接受 | 拒绝 | 能否索引字符串键 |
| --- | --- | --- | --- |
| `T extends object` | 数组、函数、`Date`、类实例、接口、对象字面量 | `string`/`number`/`boolean`/`null`/`undefined` | 否（`T` 不一定有索引签名） |
| `T extends Record<string, unknown>` | 对象字面量（隐式索引签名）、`Record` 类型 | **接口、类实例、数组**（缺字符串索引签名） | 是 |
| `T extends Record<string, any>` | 同上，但值不检查 | 同上 | 是，但值失去检查 |
| `T extends {}` | 除 `null`/`undefined` 外的一切（含原始值） | `null`/`undefined` | 否 |

实测报错（TS 7.0.2）：

```ts
interface User { id: string; name: string }
declare function rec<T extends Record<string, unknown>>(x: T): T;

const u: User = { id: "1", name: "n" };
rec(u);
// TS2345: Argument of type 'User' is not assignable to parameter of type
// 'Record<string, unknown>'. Index signature for type 'string' is missing in type 'User'.

rec([1, 2]);
// TS2345: ... Index signature for type 'string' is missing in type 'number[]'.
```

**选择口径**：

- 需要「任意非原始值」参数 → `T extends object`；数组、函数、类实例都满足，且不要求可索引；
- 需要「可按任意字符串键索引的字典」→ `Record<string, unknown>`；它要求索引签名，所以没有索引签名的 interface、数组不满足，这是选择它的前提；
- 需要「保持 T 自身的键集合」→ `Record<keyof T, ...>` 或映射约束；
- 不要用 `{}` 当「对象」——它会接受 `string`、`number`，是常见误用。

### 3.6 约束失败的错误信息怎么读

| 错误码 | 触发点 | 首行含义 | 读法 |
| --- | --- | --- | --- |
| `TS2344` | 显式类型实参 | `Type 'X' does not satisfy the constraint 'Y'` | 你写的类型实参不满足声明约束，看 `Y` 缺什么 |
| `TS2345` | 实参 | `Argument of type 'X' is not assignable to parameter of type 'Y'` | 实参结构与形参（可能是实例化后的 `T`）不兼容 |
| `TS2353` | 对象字面量 | `Object literal may only specify known properties` | 多余属性检查；不是约束本身失败 |
| `TS2769` | 重载调用 | `No overload matches this call` | 逐个看重载候选，最后一条常给出具体原因 |
| `TS2744` | 类型参数默认值 | `Type parameter defaults can only reference previously declared type parameters` | 默认值引用了后面的参数 |
| `TS2302` | 泛型类静态成员 | `Static members cannot reference class type parameters` | 静态成员不属于实例，不能碰 `T` |
| `TS2693` | 类型当值用 | `'T' only refers to a type, but is being used as a value here` | 泛型被擦除，不能 `new T()` / `instanceof T` |
| `TS2683` | `this` | `'this' implicitly has type 'any'` | 开启 `noImplicitThis` 后必须标注 `this` |

读错误信息的方法：**先看第一行的「谁不满足谁」，再看缩进的结构差异**。例如：

```text
Type '{ name: string; }' is not assignable to parameter of type '{ id: string; }'.
  Property 'id' is missing in type '{ name: string; }' but required in type '{ id: string; }'.
```

第二行直接告诉你缺的是 `id`，而不是「泛型写错了」。如果错误来自深层实例化（`T[K]`、条件类型），可以把类型参数显式写死再复现，缩小范围。

### 3.7 约束检查流程

```mermaid
flowchart TD
    A["调用点：候选类型从实参/上下文收集"] --> B{"显式写了类型实参？"}
    B -- 是 --> C["按位置绑定类型参数"]
    C --> C1{"满足约束？"}
    C1 -- 否 --> E1["报错：显式类型实参不满足约束（TS2344）"]
    C1 -- 是 --> K["实例化签名，检查实参与返回值"]
    B -- 否 --> D["从推断位置收集候选"]
    D --> E["求最佳公共类型"]
    E --> F{"候选存在？"}
    F -- 否 --> G{"有默认类型参数？"}
    G -- 是 --> H["使用默认值"]
    G -- 否 --> I["使用约束；无约束则为 unknown"]
    H --> K
    I --> K
    F -- 是 --> J{"候选满足约束？"}
    J -- 是 --> K
    J -- 否 --> L["丢弃不满足约束的候选"]
    L --> M{"还有候选？"}
    M -- 有 --> J
    M -- 无 --> R["报错：最终候选仍不满足约束<br/>（const + 可变约束的 readonly 回退例外，见 7.5）"]
    K --> N["通过"]
```

这张图对应 5.6 的「推断优先级」：候选不是「一个类型」，而是「一组候选」，约束负责过滤。默认值只在**从头就没有任何候选**时兜底；只要出现过候选、最终全部被约束过滤，就是**报错**，不会静默退回默认值或约束（与 4.2 一致）。唯一例外是 `const` 类型参数遇到可变约束时，`readonly` 候选被丢弃后回退到约束，这是编译器特意的行为（见 7.5），不是通用回退规则。

---

## 4. 默认类型参数：`<T = string>` 的适用边界

**结论**：默认类型参数让「调用方不写类型实参」时有一个确定的兜底类型；它只在**推断没有产生任何候选**时生效，不是「推断失败就用默认值」。

### 4.1 基本形态

```ts
interface ApiResponse<T = unknown, E = Error> {
  data: T;
  error?: E;
}

type Pair<A, B = A> = [A, B];

type P1 = Pair<number>;        // [number, number]
type P2 = Pair<number, string>; // [number, string]

class Store<T = string> {
  constructor(public initial: T) {}
}
new Store("a"); // Store<string>
```

默认值可以引用**前面**的类型参数（`B = A`），这是常见技巧：让第二个参数默认跟随第一个。

### 4.2 默认值与推断失败的交互

```ts
declare function box<T = string>(value?: T): T;

const b1 = box();      // string：没有实参，没有候选，用默认值
const b2 = box(1);     // number：有候选，用推断
box<string>(1);        // 报错：1 不能赋给 string
```

关键区别：

| 情况 | 是否使用默认值 | 结果 |
| --- | --- | --- |
| 没有实参 / 没有推断位置 | 是 | 默认值 |
| 有实参，推断出候选 | 否 | 推断结果 |
| 有实参，但候选不满足约束 | 否（先报约束错误） | 报错，不会静默退默认 |
| 显式传了类型实参 | 否 | 显式类型 |

所以「泛型默认值导致放宽」的典型事故是：API 用 `<T = unknown>` 兜底，调用方漏传类型参数时不报错，返回值变成 `unknown`，错误被推迟到使用处。默认值应该选「安全且有意义」的类型，而不是「能编译过的类型」。

### 4.3 为什么默认值不能引用后面的类型参数

```ts
type Bad<T = U, U = string> = [T, U];
//       ~~~~ error TS2744: Type parameter defaults can only reference
//            previously declared type parameters.
```

**机制**：类型参数按书写顺序从左到右处理；`T` 的默认值在 `U` 尚未声明时求值，无法解析。这与函数默认参数引用后面参数踩 TDZ 的直觉类似（见 [ES6+ 与现代 JavaScript](../javascript/es6-plus-and-modern-js.md) 的默认参数一节），但这里是**声明期**的约束，不是运行期。

**边界**：

- 默认值必须满足约束：`type D<T extends number = string> = T` 报 `TS2344`；
- 默认值本身可以是复杂类型（条件类型、映射类型），但同样只能引用前面已声明的参数；
- 接口/类的默认值在**使用处**生效，不改变声明处的约束检查。

### 4.4 实践判断

| 适合用默认值 | 不适合用默认值 |
| --- | --- |
| 错误类型默认 `Error`、容器默认 `unknown` | 用默认值掩盖「调用方忘了传类型」 |
| 第二个参数默认跟随第一个（`B = A`） | 默认值与约束冲突，靠默认值「绕过」检查 |
| 公开 API 的渐进增强（老调用不受影响） | 默认值让返回值失去信息（`any`/`unknown` 泛滥） |

> **追问：`<T = string>` 和 `<T extends string>` 有什么区别？**
> `extends` 是约束（必须满足），`=` 是默认值（没候选时用）。两者可以同时写：`<T extends string = "default">`。约束在**每次**实例化时检查，默认值只在**省略类型实参且无候选**时参与。

---

## 5. 推断来源：实参、上下文、返回值与字面量拓宽

**结论**：TypeScript 的推断是「从有类型信息的地方收集候选，再求最佳公共类型」；泛型推断主要看**实参**，其次看**上下文**，函数返回值只影响函数自身类型，不会反向决定泛型参数。

### 5.1 实参推断

```ts
declare function id<T>(x: T): T;

const a = id("a");            // "a"（原始字面量保留）
const b = id({ kind: "a" });  // { kind: string }（对象属性拓宽）
const c = id(["a", "b"]);     // string[]
```

**机制**：编译器在每个「推断位置」（这里是参数 `x`）收集实参类型作为候选。原始字面量 `"a"` 在泛型参数位置通常保留字面量类型；对象属性、数组元素默认**拓宽**（widening），因为后续可能被修改。

### 5.2 上下文推断（contextual typing）

```ts
const nums = [1, 2, 3];
nums.map(n => n.toFixed(2)); // n 推断为 number

const handler: (e: MouseEvent) => void = e => {
  e.preventDefault(); // e 由左侧类型上下文推断
};
```

上下文推断是「从预期类型反推表达式内部类型」：回调参数、对象字面量属性、返回值都可以由上下文提供类型。它与泛型实参推断方向相反——泛型是「从实参往上推」，上下文是「从预期往下压」。

**边界**：上下文推断要求表达式出现在有明确预期类型的位置；把回调先赋给 `any` 或 `unknown`，上下文就断了：

```ts
const loose: any = (e) => e.foo; // e 是 any（noImplicitAny 也不报，因为上下文是 any）
```

### 5.3 返回类型推断

```ts
function makeUser() {
  return { id: 1, name: "a" };
}
// 返回类型：{ id: number; name: string }
```

函数返回类型通常由函数体推断。但**泛型函数的返回类型不参与参数推断**：

```ts
declare function parse<T>(input: string): T;

const n = parse<number>("1"); // 你显式告诉它 T = number，它不会检查 "1"
```

这也是「伪泛型」的危险之处：`parse<T>` 只是把断言从调用方挪进了签名，运行时没有任何校验（见 11.2）。

### 5.4 解构与 rest

```ts
function usePair<T>({ first, second }: { first: T; second: T }): T[] {
  return [first, second];
}

const pair = usePair({ first: 1, second: 2 }); // number[]

function tuple<T extends unknown[]>(...args: T): T {
  return args;
}
const t = tuple(1, "a", true); // [number, string, boolean]
```

- 解构参数：类型来自参数注解，泛型 `T` 从解构后的值推断；
- rest 参数：`...args: T` 配合 `T extends unknown[]` 能推断出**元组**，这是 `tuple()`、`Promise.all` 等 API 的基础；
- 数组解构自身不会产生新的泛型关系，它只是把已有类型拆开。

### 5.5 字面量拓宽

| 写法 | 推断结果 | 原因 |
| --- | --- | --- |
| `let x = "a"` | `string` | `let` 可变，拓宽 |
| `const x = "a"` | `"a"` | `const` 绑定不可变，保留字面量 |
| `const o = { kind: "a" }` | `{ kind: string }` | 对象属性可变，属性拓宽 |
| `const arr = ["a"]` | `string[]` | 数组元素可变，拓宽 |
| `id({ kind: "a" })` | `{ kind: string }` | 泛型实参默认也按可变位置拓宽 |
| `<const T>` 版本的 `id({ kind: "a" })` | `{ readonly kind: "a" }` | const 类型参数关闭拓宽 |
| `{ kind: "a" } as const` | `{ readonly kind: "a" }` | const 断言 |

理解「为什么会拓宽」比记住规则重要：类型系统假设可变位置后续会被修改，因此选一个更宽的类型；`const` 类型参数和 `as const` 都是在告诉编译器「这个位置不会被改，请保留最窄类型」。

### 5.6 推断优先级与「推断不出就用约束」

多个候选时的处理顺序（简化）：

1. 收集所有推断位置的候选；
2. 过滤掉不满足约束的候选；
3. 求最佳公共类型（best common type）：多个对象候选取兼容的公共形状，多个字面量候选可能得到联合；
4. 没有候选时：有默认值用默认值，否则用约束；
5. 连约束都没有：得到 `unknown`（TS 3.5 起；更早是 `{}`）。

```ts
declare function noArg<T extends string>(): T;
const s = noArg(); // string（没有候选 → 约束）

declare function anyArg<T>(): T;
const u = anyArg(); // unknown（没有候选、没有约束）
```

**边界**：「用约束」不等于「检查通过」——`noArg<number>()` 会报 `TS2344`；而无候选时用约束只是让**调用**能成立。

### 5.7 空数组推断成 `never[]` 的坑与解法

```ts
declare function first<T>(xs: T[]): T | undefined;
const x = first([]); // T = never → 返回 undefined
```

空数组 `[]` 没有任何元素可以提供候选，`T` 被推断为 `never`（底类型），于是：

- `first([])` 的返回类型是 `never | undefined`，即 `undefined`；
- React 里 `useState([])` 得到 `never[]`，后续 `setItems([1])` 报错（见 12.1）。

三种解法：

```ts
// 1. 显式类型实参（最直接）
const [items, setItems] = useState<number[]>([]);

// 2. 给变量/参数标注类型
const empty: string[] = [];
append(empty, "a");

// 3. 用非空初始值让推断有候选（业务允许时）
const [list, setList] = useState([0]);
```

不要用 `[] as any[]` 或 `useState<never[]>([])`：前者把检查关掉，后者把错误固化。

### 5.8 推断管线

```mermaid
flowchart LR
    A["实参类型"] --> D["候选集合"]
    B["上下文预期类型"] --> D
    C["显式类型实参"] --> E["直接绑定"]
    D --> F["按约束过滤"]
    F --> G["最佳公共类型"]
    G --> H["实例化泛型签名"]
    E --> H
    H --> I["检查实参 / 返回值"]
    G -. 无候选 .-> J["默认值 → 约束 → unknown"]
    J --> H
```

> **追问：为什么 `first([])` 不推断成 `any[]`？**
> `any` 会污染下游，`never` 是「没有元素」的精确类型（空集合）。空数组确实是 `never[]` 的子类型，推断成 `never[]` 在类型上最保守；代价是调用方必须显式提供类型。

---

## 6. `NoInfer<T>`：阻止兜底值污染推断

**结论**：`NoInfer<T>`（TS 5.4）把某个参数位置从「推断来源」降级为「只做检查」，用来表达「这个参数应该服从其他参数推断出的类型，而不是反过来贡献候选」。典型场景是默认值/兜底值把类型放宽。

> 本节只讲机制与设计取舍；`NoInfer` 在工具类型清单中的位置、类型测试（`tsd` / `expect-type`）的写法见 [工具类型与类型模式](utility-types-and-type-patterns.md)，避免两处重复维护。

### 6.1 问题：兜底值成为推断候选

```ts
function createStreetLight<C extends string>(colors: C[], defaultColor?: C) {}

createStreetLight(["red", "yellow", "green"], "blue");
// 通过！C 被推断为 "red" | "yellow" | "green" | "blue"
```

`colors` 本应是「合法颜色的唯一来源」，`defaultColor` 只能从里面选。但推断把 `"blue"` 也当成候选，于是 `C` 被放宽，非法值混了进来。

### 6.2 机制：`NoInfer` 阻止向内探索

TS 5.4 起内置 `NoInfer<T>`，7.0.2 的定义在 `lib.es5.d.ts`（本机平台包 `@typescript/typescript-darwin-arm64/lib/lib.es5.d.ts:1678`）：

```ts
type NoInfer<T> = intrinsic;
```

`intrinsic` 表示由编译器特殊处理：被 `NoInfer` 包住的位置**不参与候选收集**，只保留「检查实参是否可赋给已推断出的 T」的作用。

```ts
function createStreetLight2<C extends string>(
  colors: C[],
  defaultColor?: NoInfer<C>,
) {}

createStreetLight2(["red", "yellow", "green"], "red");  // OK
createStreetLight2(["red", "yellow", "green"], "blue"); // TS2345
```

实测错误：

```text
Argument of type '"blue"' is not assignable to parameter of type
'"red" | "yellow" | "green" | undefined'.
```

### 6.3 对比：三种写法

| 写法 | `"blue"` 是否报错 | `C` 的推断 | 评价 |
| --- | --- | --- | --- |
| `defaultColor?: C` | 否 | `"red" \| "yellow" \| "green" \| "blue"` | 兜底值污染 |
| `defaultColor?: NoInfer<C>` | 是 | `"red" \| "yellow" \| "green"` | 推荐，签名简洁 |
| 第二类型参数 `D extends C`（5.4 前） | 是 | 同上 | 有效，但 `D` 只出现一次，是「伪泛型」味道 |

5.4 之前的经典替代：

```ts
function createStreetLight3<C extends string, D extends C>(
  colors: C[],
  defaultColor?: D,
) {}
```

它工作正常，但 `D` 在返回类型、其他参数里都不出现，违反 11.2 的「参数之间要有关系」原则；`NoInfer` 正是为了消除这类「为了推断而造的参数」。

### 6.4 边界与代价

- **只影响推断，不影响检查**：`NoInfer<C>` 位置仍然要求实参可赋给 `C`；
- **只包住内层**：`NoInfer<T>[]` 与 `NoInfer<T[]>` 语义不同，前者阻止元素推断，后者阻止整个数组推断；
- **不能替代显式类型实参**：如果所有位置都被 `NoInfer`，就没有候选，只能靠默认值/约束；
- **不要滥用**：它解决的是「某位置不该贡献候选」的明确设计问题，不是「让报错消失」的补丁；
- **版本**：TS 5.4+；5.4 之前需要自己声明 `type NoInfer<T> = [T][T extends any ? 0 : never]` 之类的 hack，7.0 直接用内置版本即可。

> **追问：`NoInfer` 和 `as const` 是一类东西吗？**
> 不是。`as const` 改变**表达式**的推断（保留字面量/只读）；`NoInfer` 改变**参数位置**在泛型推断中的角色（不贡献候选）。前者作用于值，后者作用于签名。

---

## 7. `const` 类型参数：让调用点近似 `as const`

**结论**：`<const T>`（TS 5.0）把「按 `as const` 推断」的责任从调用方移到 API 声明处：调用方直接传对象/数组字面量时，`T` 保留字面量、`readonly` 与元组结构，不需要在每个调用点写 `as const`。

### 7.1 问题：默认推断会拓宽

```ts
type HasNames = { names: readonly string[] };

function getNamesExactly<T extends HasNames>(arg: T): T["names"] {
  return arg.names;
}

const names = getNamesExactly({ names: ["Alice", "Bob", "Eve"] });
// names: string[]（期望 readonly ["Alice", "Bob", "Eve"]）
```

调用方要得到精确类型，只能写 `as const`：

```ts
const names2 = getNamesExactly({ names: ["Alice", "Bob", "Eve"] } as const);
// readonly ["Alice", "Bob", "Eve"]
```

问题是：**每个调用点都要记得写**，而且写漏了不会报错，只会悄悄变宽。

### 7.2 机制：`<const T>`

```ts
function getNamesExactly2<const T extends HasNames>(arg: T): T["names"] {
  return arg.names;
}

const names3 = getNamesExactly2({ names: ["Alice", "Bob", "Eve"] });
// readonly ["Alice", "Bob", "Eve"]
```

`const` 修饰符只改**推断偏好**：对调用中直接写出的对象、数组、原始值字面量，按 const 断言的方式推断（属性 `readonly`、数组变只读元组、原始值保留字面量）。它不改变运行时，也不改变约束。

### 7.3 与 `as const`、`readonly T[]` 的区别

| 写法 | 作用点 | 推断结果（传入 `["/", "/users"]`） | 谁承担写法 |
| --- | --- | --- | --- |
| `T extends readonly string[]` | 约束 | `string[]`（字面量仍丢失） | 无 |
| `T extends readonly string[]` + 调用方 `as const` | 调用表达式 | `readonly ["/", "/users"]` | 调用方 |
| `const T extends readonly string[]` | 声明处推断偏好 | `readonly ["/", "/users"]` | API 作者一次 |
| `const T extends string[]` | 声明处推断偏好 | 5.0~5.2 回退 `string[]`；5.3+ 可变元组 `["/", "/users"]` | API 作者一次 |
| `readonly T[]`（返回/参数注解） | 类型本身的只读修饰 | 与推断无关，只约束可变性 | 注解作者 |

三个概念经常被混为一谈：

- **`readonly T[]`** 是「数组不可变」的类型修饰，管的是**类型形状**；
- **`as const`** 是表达式级断言，管的是**这个字面量怎么推断**；
- **`const T`** 是类型参数级修饰，管的是**这个泛型在所有调用点怎么推断**。

### 7.4 适用场景

**① 路由表 / 权限表**

```ts
function defineRoutes<const T extends readonly string[]>(routes: T): T {
  return routes;
}

const routes = defineRoutes(["/", "/users", "/settings"]);
// readonly ["/", "/users", "/settings"]
type Route = (typeof routes)[number]; // "/" | "/users" | "/settings"
```

`Route` 直接由路由表推导，新增路由自动进入联合类型，不需要手写第二份列表。

**② 配置对象**

```ts
function defineConfig<const T extends Record<string, unknown>>(config: T): T {
  return config;
}

const config = defineConfig({
  port: 3000,
  env: "production",
  features: ["auth", "payments"],
});
// {
//   readonly port: 3000;
//   readonly env: "production";
//   readonly features: readonly ["auth", "payments"];
// }
```

**③ 元组 / 事件名 / i18n key**

```ts
function event<const T extends string>(name: T): { type: T } {
  return { type: name };
}
const e = event("user:login"); // { type: "user:login" }
```

### 7.5 边界与代价

| 边界 | 说明 |
| --- | --- |
| 只作用于调用中直接写出的字面量 | `const arr = ["a"]; fn(arr)` 中 `arr` 已经是 `string[]`，`const T` 无法把历史推断倒回去 |
| 可变约束会丢 readonly 候选 | `const T extends string[]` 在 5.0~5.2 推断候选 `readonly [...]` 不可赋给 `string[]`，回退为 `string[]`；5.3 起改为推断可变元组（本地 5.0.4 复现回退，5.3.3 与 7.0.2 复现元组） |
| 没有运行时效果 | `readonly` 只在类型层，对象运行时仍可被改；需要运行时不可变请 `Object.freeze` |
| 深度只读可能影响易用性 | 嵌套属性全变 `readonly`，下游若要求可变类型会不兼容 |
| 不等于校验 | 它只保留字面量，不检查值是否合法；合法性仍靠约束或运行时 schema |
| 版本 | TS 5.0+；TS 6/7 行为延续 |

和 `satisfies` 的分工：`satisfies` 让「表达式在满足类型的同时保留自己的推断」，`const T` 让「被调函数按 const 方式推断实参」。二者经常一起用：配置对象先 `satisfies` 校验形状，再传给 `const T` 的工厂函数保留字面量。`satisfies` 的细节见 [TypeScript 7 原生编译器与迁移](typescript-7-native-and-migration.md) 与 [工具类型与类型模式](utility-types-and-type-patterns.md)。

> **追问：`const T` 能替代 `as const` 吗？**
> 在「API 作者能控制签名」的场景可以，而且更好——调用方不用记。但它替代不了调用方对**独立变量**的 const 断言：`const arr = ["a"]` 之后再传，`const T` 不会追溯改变 `arr` 的类型。

---

## 8. 泛型与变型：协变、逆变与 `strictFunctionTypes`

**结论**：变型描述「`A` 可赋给 `B` 时，`Box<A>` 是否可赋给 `Box<B>`」。TypeScript 按类型参数出现的位置决定方向：返回值/只读属性协变，函数参数逆变，可变属性在类型论上应不变、但 TS 实际按协变检查（不健全），方法参数双变（历史兼容）。

### 8.1 四个概念

| 变型 | 方向 | 例子 | 直觉 |
| --- | --- | --- | --- |
| 协变（covariant） | `A → B` 则 `Box<A> → Box<B>` | `Producer<T> { get(): T }` | 生产者：更具体的值可以当更宽的用 |
| 逆变（contravariant） | `A → B` 则 `Box<B> → Box<A>` | `Handler<T> { handle: (x: T) => void }` | 消费者：能处理更宽输入的也能处理更窄的 |
| 双变（bivariant） | 两个方向都允许 | 方法参数 | 历史兼容，不严格但实用 |
| 理论不变 / TS 协变检查（不健全） | 理论上只允许同型 | 可变属性 `T` | 读写兼备时本应不变，TS 为易用性放宽为协变检查，存在写入漏洞 |

### 8.2 位置决定方向

```ts
interface Producer<T> { get(): T }               // 协变（只读位置）
interface Consumer<T> { handle: (x: T) => void } // 逆变（函数属性）
interface Mutable<T> { value: T }                 // 理论不变；TS 实际按协变检查（不健全）
```

`strictFunctionTypes`（`strict` 家族成员，6.0 起默认开启）会严格检查**函数类型位置**的参数：参数按逆变比较。

```ts
interface Animal {
  kind: string;
}
interface Dog extends Animal {
  bark(): void;
}

declare const dogBox: Mutable<Dog>;
const animalBox: Mutable<Animal> = dogBox; // 通过：TS 对可变属性按协变检查
animalBox.value = { kind: "cat" };         // 合法：写入一个普通 Animal
dogBox.value.bark();                       // 编译通过，运行时 TypeError：cat 没有 bark

declare let f1: (a: Animal) => void;
declare let f2: (d: Dog) => void;

f1 = f2;
// TS2322: Type '(d: Dog) => void' is not assignable to type '(a: Animal) => void'.
//   Types of parameters 'd' and 'a' are incompatible.
//     Property 'bark' is missing in type 'Animal' but required in type 'Dog'.
```

原因：`f1` 承诺「任何 Animal 都能处理」，`f2` 只能处理 Dog；把 `f2` 赋给 `f1` 后，调用方传一个没有 `bark` 的 Animal 就会炸。所以「参数更窄的函数」不能赋给「参数更宽的函数」。

`Mutable<T>` 的例子暴露的是另一类不健全：`Mutable<Dog>` 被允许赋给 `Mutable<Animal>`，于是可以通过 `animalBox` 往一个原本装 Dog 的盒子里写入任意 Animal；`dogBox.value.bark()` 在类型上仍然成立，运行时却可能失败。TypeScript 没有把可变属性按不变检查（那样 `Mutable<Dog>` 就不能赋给 `Mutable<Animal>`），这是可用性上的取舍；`strictFunctionTypes` 只收紧函数类型参数，管不到属性写入。需要真正的不变性时，用 `in out` 显式标注（见 8.5），或把写入封装进方法、对外的只读视图用 `Readonly<T>`。

### 8.3 方法参数的双变例外

同样的结构，用**方法简写**声明时，`strictFunctionTypes` 不检查：

```ts
class Animal { kind = "animal"; }
class Dog extends Animal { bark() {} }

interface CmpMethod { m(a: Animal): void }
interface DogMethod { m(a: Dog): void }

declare let cm: CmpMethod;
declare let dm: DogMethod;
cm = dm; // 通过（方法参数双变）
```

而函数属性写法会报错：

```ts
interface CmpFn { m: (a: Animal) => void }
interface DogFn { m: (a: Dog) => void }
declare let cf: CmpFn;
declare let df: DogFn;
cf = df; // TS2322
```

**代价**：双变是不安全的（运行时可能传入不匹配的值），但数组方法、DOM 接口大量使用方法签名，严格逆变会破坏现有生态。这是「类型健全性」对「可用性」的妥协，也是面试常问的「为什么方法不报错」。

### 8.4 泛型回调的兼容问题

```ts
function map<T, U>(xs: T[], f: (x: T) => U): U[] {
  return xs.map(f);
}

const animals: Animal[] = [{ kind: "dog", bark() {} } as Dog];
map(animals, (d: Dog) => d.bark());
// TS2345: Argument of type 'Animal[]' is not assignable to parameter of type 'Dog[]'.
//   Property 'bark' is missing in type 'Animal' but required in type 'Dog'.
```

`T` 同时出现在 `xs: T[]`（协变位置）和 `f: (x: T) => U`（逆变位置），两个位置分别给出 `Animal` 和 `Dog` 两个候选；编译器最终选了更窄的 `Dog`，于是第一个实参 `Animal[]` 反而不能赋给 `Dog[]`。这不是「回调参数太窄」的单向问题，而是**协变/逆变候选冲突**的结果。把回调参数放宽到 `Animal` 就能通过，再在运行时收窄：

```ts
const isDog = (a: Animal): a is Dog => "bark" in a;
map(animals, a => (isDog(a) ? a.bark() : undefined));
```

### 8.5 变型标注（TS 4.7）

```ts
interface Provider<out T> { get(): T }
interface Consumer<in T> { set(value: T): void }
```

`out`/`in` 是**显式变型标注**：声明这个参数只出现在输出/输入位置。它不是注释——编译器会校验明显冲突的标注（例如给只读的 `get(): T` 标 `in` 会报 `TS2636`），标注本身也**参与可赋值性**：`in out` 会把 `T` 固定为不变，即使结构上只出现在输出位置，也不能协变赋值。

```ts
type P<in out T> = () => T; // 结构上只输出 T，但 in out 声明为不变

declare let pDog: P<Dog>;
declare let pAnimal: P<Animal>;
pAnimal = pDog;
// TS2322: Type 'P<Dog>' is not assignable to type 'P<Animal>'.
```

所以 `in out` 不只是文档：它能在可变属性/函数混合的泛型上主动关掉 TS 默认的放宽，表达「读写兼备、必须同型」的契约。多数场景不用手写（编译器本来就能推断），价值在于：

- 大型泛型类型上减少重复的结构比较，改善检查性能；
- 让 API 的变型意图显式化，报错更早；
- 需要真正不变性时，用 `in out` 覆盖默认的协变/逆变检查。

> **追问：为什么 `Array<Dog>` 可以赋给 `Array<Animal>`，但 `Array<Animal>` 不能赋给 `Array<Dog>`？**
> 数组可读可写（`push` 接受 `T`、索引读取返回 `T`），理论上应是不变的；TypeScript 出于可用性把数组按协变处理（`Array<Dog> → Array<Animal>` 允许），代价是 `arr.push(cat)` 这类操作可能破坏元素类型。这与 8.2 的 `Mutable<T>` 是同一个不健全取舍，只是数组更常用、更少被质疑。

---

## 9. 重载：签名、顺序与库 API 解读

**结论**：重载用多条「对外签名」描述同一函数的不同调用形态，实现签名只负责兼容所有签名、**不对外可见**。重载适合「参数个数/类型组合不同、返回值与具体形态绑定」的 API；能用泛型或联合表达时优先不用重载。

### 9.1 重载签名与实现签名

```ts
function parseInput(input: string): string[];
function parseInput(input: string[]): string[];
function parseInput(input: string | string[]): string[] {
  return Array.isArray(input) ? input : [input];
}
```

| 部分 | 是否对外 | 作用 |
| --- | --- | --- |
| 重载签名（前两条） | 是 | 调用方看到的候选 |
| 实现签名（最后一条） | 否 | 只约束实现体，必须兼容所有重载签名 |

调用时只按重载签名检查，实现签名不参与：

```ts
parseInput(true);
// TS2769: No overload matches this call.
//   The last overload gave the following error.
//     Argument of type 'boolean' is not assignable to parameter of type 'string[]'.
```

实现签名必须「足够宽」：参数能接收所有重载的参数类型，返回值能赋给所有重载的返回类型。常见错误是实现签名写窄了，编译器报「此重载签名与其实现签名不兼容」。

### 9.2 特殊化优先与顺序敏感

重载解析不是严格的「第一个匹配」。更准确的口径是：**更具体（特殊化）的签名优先；同等具体时按声明顺序**。官方 Handbook 的 "first matching overload" 是简化说法。两个实测：

```ts
class A { a = 1 }
class B extends A { b = 2 }

declare function k1(x: A): "A";
declare function k1(x: B): "B";
const r1 = k1(new B()); // "A" ← 两个都是普通类重载，按声明顺序先命中 A

declare function k3(x: string): 1;
declare function k3(x: "lit"): 2;
const r3 = k3("lit");   // 2 ← 字面量签名属于特殊化签名，写在后面也优先
```

`k3` 与 `k1` 并不矛盾：`k3` 的字面量重载属于编译器的**特殊化签名**（带字面量类型、类型谓词等），会被优先尝试；`k1` 的两个重载都是普通类类型，`B` 虽然窄于 `A`，但不会仅凭「子类型关系」就被当成特殊化签名，因此仍按声明顺序命中 `A`。工程口径仍是官方建议的「从最具体到最宽泛排列」，并避免写两个参数类型有包含关系的重载；如果确实需要 `B` 优先，就把 `B` 写在前面，或改用泛型/条件类型表达关系。以上是 7.0.2 的实测口径，特殊化签名的内部判定属编译器实现细节（7.0 Go 实现未逐行核实）。

### 9.3 重载 vs 联合 vs 条件类型

| 需求 | 选择 | 理由 |
| --- | --- | --- |
| 参数形态相同，返回值只由值类型决定 | 泛型 | 一份签名保持关系 |
| 参数个数/类型组合不同，返回值与具体形态绑定 | 重载 | 每种调用形态一条签名，错误信息明确 |
| 输入是若干已知类型，逻辑一致 | 联合类型 | 简单、无重复 |
| 返回类型需要按输入类型做类型级映射 | 泛型 + 条件类型 | 关系在类型层表达，见 [条件、映射与模板字面量类型](conditional-mapped-and-template-types.md) |
| 需要兼容旧调用形态 / 库 API | 重载 | 对外契约稳定，内部可重构 |

经验法则：**先试泛型，再试联合，最后才重载**。重载是「列举」，泛型是「关系」；能用关系表达的，不要用列举。

### 9.4 常见库重载解读：`document.createElement` 与 `querySelector`

7.0.2 的 `lib.dom.d.ts`（本机平台包）里：

```ts
// lib.dom.d.ts:12929-12932
createElement<K extends keyof HTMLElementTagNameMap>(
  tagName: K,
  options?: ElementCreationOptions,
): HTMLElementTagNameMap[K];
createElement<K extends keyof HTMLElementDeprecatedTagNameMap>(
  tagName: K,
  options?: ElementCreationOptions,
): HTMLElementDeprecatedTagNameMap[K];
createElement(tagName: string, options?: ElementCreationOptions): HTMLElement;
```

```ts
// lib.dom.d.ts:27086-27091
querySelector<K extends keyof HTMLElementTagNameMap>(selectors: K): HTMLElementTagNameMap[K] | null;
querySelector<K extends keyof SVGElementTagNameMap>(selectors: K): SVGElementTagNameMap[K] | null;
querySelector<K extends keyof MathMLElementTagNameMap>(selectors: K): MathMLElementTagNameMap[K] | null;
querySelector<K extends keyof HTMLElementDeprecatedTagNameMap>(selectors: K): HTMLElementDeprecatedTagNameMap[K] | null;
querySelector<E extends Element = Element>(selectors: string): E | null;
```

读法：

1. 字面量标签名走第一个泛型重载，通过 `HTMLElementTagNameMap[K]` 得到精确元素类型（`"a"` → `HTMLAnchorElement`）；
2. 非字面量的 `string` 走最后一个宽泛重载，返回 `HTMLElement` / `Element | null`；
3. `querySelector` 的最后一个重载带默认类型参数 `E extends Element = Element`，所以可以 `querySelector<HTMLDivElement>(".x")` 显式指定——这是**类型实参**，不是运行时检查，选择器写错不会报错。

```ts
const a = document.createElement("a");       // HTMLAnchorElement
const d = document.createElement("div");     // HTMLDivElement

const tag = "a";
const el = document.createElement(tag);      // HTMLAnchorElement（const 变量保留字面量）
let dynamicTag: string = "a";
const el2 = document.createElement(dynamicTag); // HTMLElement（宽泛重载）

const q = document.querySelector(".cls");    // Element | null
const q2 = document.querySelector<HTMLDivElement>(".cls"); // HTMLDivElement | null
```

这里也顺带解释了 7.5 的「`const` 变量保留字面量」：`const tag = "a"` 不需要 `as const` 就是 `"a"`，所以能命中精确重载；`let dynamicTag: string` 才退化。

### 9.5 泛型 + 重载推断失败

两个常见现象：

**① 泛型重载与上下文冲突**。重载签名里带泛型时，推断只在选中的那条签名内进行；如果实参同时匹配多条，先选签名再推断，选错就得到宽类型。

**② React `useState` 的函数重载陷阱**：

```tsx
const [count, setCount] = useState(() => 1); // S = number，函数被当作惰性初始化
const myFn = () => {};
const [fn, setFn] = useState<() => void>(() => myFn);
// 想存函数本身，外层必须再包一层初始化函数，否则 React 会把 myFn 当惰性初始化执行
```

`useState<S>(initialState: S | (() => S))` 把「函数值」和「惰性初始化函数」放在同一个联合里，运行时 React 通过 `typeof initialState === "function"` 区分；类型层面只能靠显式类型实参 + 外层包裹表达意图，否则运行时拿到的是 `myFn()` 的返回值而不是 `myFn`。这与 [React 组件模式](../react/component-patterns.md) 里的受控/非受控、render props 重载是同一类问题。

处理策略：

- 能显式写类型实参就写（`useState<Item[]>([])`）；
- 调整重载顺序，把更具体的放前面；
- 用泛型 + 条件类型替代重载，让关系在一条签名里表达；
- 用 `satisfies` 固定实参形状，减少上下文干扰。

---

## 10. `this` 类型与多态 `this`

**结论**：TypeScript 的 `this` 类型是**编译期的多态类型**，表示「当前这个子类型」；它与 JavaScript 运行时 `this` 的绑定规则是两套机制——前者只影响类型检查，后者决定实际指向。

### 10.1 多态 `this`：链式调用保持子类型

```ts
class QueryBuilder {
  protected parts: string[] = [];

  where(cond: string): this {
    this.parts.push(cond);
    return this;
  }

  build(): string {
    return this.parts.join(" AND ");
  }
}

class PagedQuery extends QueryBuilder {
  limit(n: number): this {
    this.parts.push(`LIMIT ${n}`);
    return this;
  }
}

const sql = new PagedQuery().where("a = 1").limit(10).build();
// where 返回 this = PagedQuery，所以后面能接 limit
```

如果 `where` 返回 `QueryBuilder`，`new PagedQuery().where(...).limit(...)` 就会报错——链式 API 的流畅性依赖 `this` 类型而不是类名。

### 10.2 `this` 参数

`this` 参数是函数的**伪参数**，写在参数列表第一位，运行时被擦除，只用于类型检查调用上下文：

```ts
function getTitle(this: { title: string }, prefix = ""): string {
  return prefix + this.title;
}

const t = getTitle.call({ title: "x" }); // OK
getTitle(); // 报错：this 上下文不匹配
```

`this` 参数的价值：

- 约束「这个方法只能挂在什么对象上调用」，替代 `bind` 后的类型丢失；
- 在回调、工具函数里保留接收者类型；
- 箭头函数不能声明 `this` 参数（箭头函数没有自己的 `this`）。

### 10.3 `ThisType<T>`

`ThisType<T>` 是一个空标记接口，用来给**对象字面量里的方法**提供上下文 `this` 类型：

```ts
type State = {
  count: number;
  inc(): void;
};

const state: State & ThisType<State> = {
  count: 0,
  inc() {
    this.count++; // this 被 ThisType<State> 标注为 State
  },
};
```

Vue 2 的 Options API 类型、部分 ORM/链式 DSL 用它给 `methods`、`computed` 里的 `this` 提供类型。**边界**：`ThisType` 只在对象字面量的上下文类型中生效，不能给任意函数“安装” this 类型；它不产生运行时行为。

### 10.4 `noImplicitThis`

`noImplicitThis`（`strict` 家族成员）禁止「`this` 隐式 any」：

```ts
function badThis() {
  return this.x;
  // TS2683: 'this' implicitly has type 'any' because it does not have a type annotation.
}
```

修复方式：标注 `this` 参数、使用箭头函数、或把函数放进有 `ThisType` 上下文的对象字面量。

### 10.5 与 JavaScript 运行时 `this` 的关系

| 概念 | 编译期作用 | 运行时行为 |
| --- | --- | --- |
| 多态 `this` 返回类型 | 让链式调用保持子类型 | 无影响，返回的仍是普通对象 |
| `this` 参数 | 检查调用方提供的接收者类型 | 被擦除，不占实参位置 |
| `ThisType<T>` | 给对象字面量方法提供 `this` 上下文 | 无影响 |
| 箭头函数 | 不能声明 `this` 参数 | 继承定义处词法 `this` |
| `bind/call/apply` | 类型签名会检查接收者 | 真正改变 `this` 绑定 |

TypeScript 不会改变 `this` 的运行时绑定规则：`const f = obj.method; f()` 仍然丢 `this`，类型系统只能通过 `this` 参数或 `noImplicitThis` 提前暴露一部分问题。五种绑定规则、隐式丢失、箭头函数与 `new` 的优先级见 [this 绑定与函数调用](../javascript/this-binding-and-function-call.md)。

> **追问：`this` 返回类型和 `this` 参数有什么区别？**
> `this` 返回类型写在返回值位置（`where(): this`），表示「返回当前子类型」，用于链式调用；`this` 参数写在参数列表第一位（`function f(this: T)`），表示「调用时必须提供 T 类型的接收者」，用于约束调用上下文。二者可以同时出现。

---

## 11. 泛型设计原则：关系、契约与推断体验

**结论**：好的泛型签名让「类型参数之间有关系、返回值只依赖参数、约束表达契约、调用方不用写类型实参」。坏泛型则是「类型参数只出现一次」「返回值凭空造类型」「用 `any` 当约束」。

### 11.1 参数之间要有关系

| 关系 | 签名 | 说明 |
| --- | --- | --- |
| `T → T[]` | `function list<T>(x: T): T[]` | 输入元素类型决定数组元素类型 |
| `K → T[K]` | `function get<T, K extends keyof T>(o: T, k: K): T[K]` | 键决定值类型 |
| `T → Promise<T>` | `function delay<T>(value: T): Promise<T>` | 异步包装保持类型 |
| `T → (x: T) => T` | `function tap<T>(f: (x: T) => T): (x: T) => T` | 高阶函数保持输入输出 |
| `A → B` | `function pipe<A, B>(f: (a: A) => B): (a: A) => B` | 组合保持链路 |

判断标准：**把类型参数删掉，签名是否还能表达同样的约束？** 如果不能，说明这个 `T` 有存在价值；如果能（比如 `T` 只在一个参数里出现），它大概率是伪泛型。

### 11.2 避免「只出现一次」的伪泛型

```ts
// 伪泛型：T 只出现一次，调用方无法推断，只能显式指定
function log<T>(message: string): void {
  console.log(message);
}

// 更危险：返回类型凭空造 T，编译通过但运行时是谎言
function parseJson<T>(text: string): T {
  return JSON.parse(text); // JSON.parse 返回 any，赋给 T 不报错
}

const user = parseJson<User>(text); // 没有任何运行时校验
```

`log<T>` 的 `T` 完全没用到，调用 `log("x")` 时 `T` 只能退化成 `unknown`，纯属噪音。`parseJson<T>` 则是把「断言」藏进签名：类型检查通过，但 `text` 不是合法 User 时运行时才炸，且错误发生在使用 `user` 的地方，很难定位。

正确做法：

- 不需要关系就不要泛型：`function log(message: string): void`；
- 需要「解析并校验」就用运行时 schema（zod、valibot），类型从 schema 推导，而不是 `as T`；
- 需要「工厂」就让类型参数出现在参数里：`function create<T>(factory: () => T): T`。

### 11.3 返回类型只依赖参数

```ts
// 反例：返回类型与参数无关，调用方只能显式指定
function empty<T>(): T[] {
  return [];
}

// 正例：用参数或默认值给 T 一个来源
function empty2<T = never>(): T[] {
  return [];
}
```

`empty<T>()` 不是不能写，而是调用方永远要写 `empty<number>()`，否则得到 `unknown[]`。如果 API 确实需要「由调用方决定类型」，那就把它设计成显式类型实参，并在文档里说明；不要假装能推断。

### 11.4 用约束表达契约

```ts
// 弱：运行时才检查
function getId(obj: any): string {
  if (typeof obj.id !== "string") throw new Error("id required");
  return obj.id;
}

// 强：编译期表达契约
function getId2<T extends { id: string }>(obj: T): string {
  return obj.id;
}
```

约束越精确，函数体内越不需要防御性检查，调用方越早发现错误。但约束也不是越窄越好：约束太窄会排斥合法调用（比如 `Record<string, unknown>` 排斥接口），需要在「契约强度」和「兼容性」之间取舍（见 3.5）。

### 11.5 公开 API 的推断体验

公开泛型 API 的验收标准不是「能编译」，而是「调用方不写类型实参也能得到正确类型」。检查清单：

| 检查项 | 反例 | 改进 |
| --- | --- | --- |
| 调用方能否省略类型实参 | `empty<T>()` | 给参数来源或默认值 |
| 返回值是否保留字面量 | 配置工厂返回 `string` | `<const T>` |
| 兜底值是否污染推断 | 默认值参与候选 | `NoInfer<T>` |
| 约束是否过窄 | `Record<string, unknown>` 排斥接口 | `T extends object` 或 `Record<keyof T, ...>` |
| 错误信息是否可读 | 深层条件类型 | 拆成命名类型 / 加约束 |
| 是否需要类型测试 | 只靠手测 | `tsd` / `expect-type` 做类型断言测试 |

### 11.6 反例：`function identity<T>(x: T): T` 何时有意义

```ts
function identity<T>(x: T): T {
  return x;
}
```

单看这一行，它「什么都没做」：参数和返回值同型，调用 `identity(1)` 得到 `1`，和直接写 `1` 没区别。它有意义的地方在**作为值传递**：

```ts
const ids = items.map(identity);          // 保留元素类型
const result = pipe(f, identity, g);      // 占位/默认转换器
const stable = useMemo(() => identity, []); // 把 identity 本身作为稳定函数值
```

在这些场景里，`identity` 是**高阶函数的参数**，它的泛型签名让「输入输出同型」参与组合推断；如果写成 `(x: any) => any`，`map(identity)` 的结果就会退化成 `any[]`。

判断口径：

| 场景 | `identity<T>` 是否有价值 |
| --- | --- |
| 单独调用 `identity(1)` | 几乎没有，直接写 `1` |
| 作为 `map`/`pipe`/`then` 的参数 | 有，保持链路类型 |
| 作为默认回调 `onSuccess = identity` | 有，避免 `any` |
| 为了「看起来泛型」而包一层 | 无，属于伪泛型 |

---

## 12. 常见坑与排查

**结论**：泛型相关的线上/编译问题，大多不是「语法不会」，而是「推断来源被污染」「类型参数被擦除」「默认值掩盖了错误」。下面按症状给出机制与解法。

### 12.1 `useState<T>` 与空数组

```tsx
const [items, setItems] = useState([]);
// items: never[]
setItems([1]); // 报错：number 不能赋给 never

const [items2, setItems2] = useState<number[]>([]); // 正确
const [items3, setItems3] = useState<Item[]>([]);    // 业务类型同理
```

**机制**：`useState` 的签名是 `useState<S>(initialState: S | (() => S))`，`[]` 没有元素候选，`S` 推断为 `never[]`。**解法**：显式写 `useState<T[]>([])`，或用非空初始值。不要写 `useState<never[]>([])`，那只是把错误固化。

### 12.2 泛型默认值导致放宽

```ts
declare function request<T = unknown>(url: string): Promise<T>;

async function load() {
  const data = await request("/api/user");
  // data: unknown，使用处才报错
  return data;
}
```

默认值让「忘了传类型」的调用也能编译，错误被推迟。**解法**：

- 默认值选更安全的具体类型（如 `Record<string, unknown>`）而不是 `unknown`；
- 要求调用方显式传类型（去掉默认值），让遗漏在调用处暴露；
- 用运行时 schema 推导类型，而不是 `request<User>` 这种断言式泛型。

### 12.3 泛型 + 重载推断失败

```ts
function createElement(tag: "div"): HTMLDivElement;
function createElement(tag: string): HTMLElement;
function createElement(tag: string): HTMLElement {
  return document.createElement(tag);
}

const tag: string = "div";
const el = createElement(tag); // HTMLElement，不是 HTMLDivElement
```

**机制**：重载先看实参的**静态类型**，`tag` 是 `string` 就命中宽泛重载，和运行时值无关。**解法**：把变量声明为字面量类型（`const tag = "div"`）、用 `as const`、或显式调用泛型重载。

### 12.4 泛型类静态成员不能引用类型参数

```ts
class Repository<T> {
  static create(): T {
    // TS2302: Static members cannot reference class type parameters.
    throw new Error("not implemented");
  }
}
```

**机制**：`T` 是实例级参数，静态成员属于类构造器，二者生命周期不同。**解法**：把类型参数放到静态方法上（`static create<U>(): U`），或改用工厂函数 `function createRepository<T>(): Repository<T>`。

### 12.5 泛型不能在运行时判断（类型擦除）

```ts
function create<T>(): T {
  return new T();
  // TS2693: 'T' only refers to a type, but is being used as a value here.
}

function isType<T>(value: unknown): value is T {
  return value instanceof T;
  // TS2693：同上
}
```

**机制**：泛型在编译后完全擦除，运行时没有 `T` 的信息。**解法**：

- 传入构造器：`function create<T>(Ctor: new () => T): T { return new Ctor(); }`；
- 传入判别函数：`function isType<T>(value: unknown, guard: (v: unknown) => v is T): v is T`；
- 传入 schema（zod 等）在边界做运行时校验；
- 用可辨识联合的 `kind` 字段替代 `instanceof` 泛型。

### 12.6 其他高频坑

| 坑 | 症状 | 解法 |
| --- | --- | --- |
| `.tsx` 里的泛型箭头 | `<T>(x: T) => x` 被当 JSX | 写 `<T,>` 或 `<T extends unknown>` |
| `T extends any` / `T extends unknown` 用作条件 | 裸类型参数仍会分发，`unknown` 关不掉 | 用 `[T] extends [U]`（或把 `T` 放进元组/数组/构造器）关闭分发 |
| `keyof any` | 得到 `string \| number \| symbol` | 明确键类型，别用 `keyof any` 当 `string` |
| `Record<string, any>` 当约束 | 接口不兼容、值失去检查 | `Record<string, unknown>` 或 `T extends object` |
| `JSON.parse` 直接 `as T` | 运行时无校验 | schema 校验或类型守卫 |
| 泛型默认值 `= any` | 全局污染 | `unknown` + 显式类型实参 |
| 类泛型 + `static` | TS2302 | 类型参数提到静态方法 |
| `new T()` / `instanceof T` | TS2693 | 传构造器/守卫 |

### 12.7 排查顺序

```mermaid
flowchart TD
    A["类型不对 / 报错"] --> B{"错误码？"}
    B -- TS2344/2345 --> C["约束或实参不匹配：看结构差异"]
    B -- TS2769 --> D["重载无匹配：逐个看候选"]
    B -- TS2302 --> E["静态成员引用 T：提到方法级"]
    B -- TS2693 --> F["类型当值用：擦除限制"]
    B -- TS2744 --> G["默认值顺序：调整声明"]
    C --> H["显式写出类型实参复现"]
    D --> H
    H --> I["缩小到最小示例，判断是推断源污染还是约束过窄"]
```

---

## 13. 高频追问集

**Q1：泛型约束 `extends` 和默认值 `=` 有什么区别？**
`extends` 是约束：每次实例化都必须满足，否则 `TS2344`/`TS2345`；`=` 是默认值：只在**没有推断候选且没显式传参**时使用。二者可组合：`<T extends string = "default">`。默认值也必须满足约束。

**Q2：为什么需要 `extends`？不写约束会怎样？**
不写约束时 `T` 是 `unknown`，函数体内不能访问任何属性（`T` 上不存在 `id`），只能做「原样传递」。约束让你能安全使用 `T` 的成员，并把调用方契约写进签名；它不改变 `T` 的完整类型，只保证最低形状。

**Q3：`const` 类型参数解决什么问题？和 `as const` 有什么区别？**
它让 API 声明处指定「按 const 方式推断」，调用方传对象/数组字面量时自动保留字面量与 `readonly` 元组，不用在每个调用点写 `as const`。`as const` 是调用方对表达式的断言；`const T` 是 API 作者对推断策略的声明。二者都只在类型层生效。注意它只作用于调用中直接写出的字面量，且可变约束在 5.0~5.2 会回退（5.3+ 推断可变元组）。

**Q4：重载、联合类型、条件类型怎么选？**
先看「关系」：同一组参数、返回值由值类型决定 → 泛型；输入是若干已知类型、逻辑一致 → 联合；返回类型要按输入类型做类型级映射 → 泛型 + 条件类型；参数个数/类型组合不同、返回值与具体形态绑定 → 重载。重载是列举，泛型是关系，能关系就不列举。

**Q5：泛型为什么不能运行时判断？**
类型在编译后被擦除，运行时没有 `T` 的值；`new T()`、`instanceof T` 都会报 `TS2693`。需要运行时行为时，传构造器、类型守卫或 schema，把「类型信息」变成「值」传进去。

**Q6：`NoInfer<T>` 的用途是什么？**
阻止某个参数位置参与类型推断，只保留检查作用。典型场景是兜底值/默认值把类型放宽（`createStreetLight(colors, "blue")`）；`NoInfer` 让 `"blue"` 不再成为候选，从而报错。它是 5.4 内置类型，5.4 前的替代是第二类型参数 `D extends C`。

**Q7：空数组为什么推断成 `never[]`？**
空数组没有元素候选，`T` 取底类型 `never`，于是 `T[]` 是 `never[]`。React 的 `useState([])` 因此得到 `never[]`，`setState([1])` 报错；解法是显式 `useState<T[]>([])` 或给非空初始值。

**Q8：推断不出类型时，编译器用什么？**
优先级：显式类型实参 → 实参/上下文候选 → 默认值 → 约束 → `unknown`。注意「推断失败」和「没有候选」不同：有实参但候选不满足约束会报错，不会静默退默认值。

**Q9：为什么泛型回调在 `strictFunctionTypes` 下报错，方法却不报？**
函数类型位置的参数按逆变检查：参数更窄的函数不能赋给参数更宽的变量。方法签名被豁免（双变），这是为了兼容数组/DOM 等大量方法式 API 的历史取舍，代价是不健全。

**Q10：什么时候不该用泛型？`identity<T>` 有意义吗？**
类型参数只出现一次、返回值凭空造 `T`、或只是把 `any` 换成 `T` 时，不该用泛型。`identity<T>` 单独调用没价值，但作为 `map`/`pipe`/`then` 的参数能保持链路类型，这时有意义。

**Q11：类型参数为什么习惯叫 `T`、`K`、`V`、`E`？**
社区惯例：`T` 通用类型，`K` 键，`V` 值，`E` 元素/错误，`U`/`R` 第二类型/返回类型。命名不影响语义，公开 API 用有意义的名字更利于阅读，局部短泛型用单字母是惯例。

**Q12：泛型类的静态成员为什么不能用 `T`？**
`T` 属于实例化后的类，静态成员挂在类构造器上，不依赖具体实例；同一个 `Repository` 构造器可能对应 `Repository<User>`、`Repository<Order>` 多个实例类型，静态成员无法确定用哪个 `T`。把类型参数提到静态方法上即可。

---

## 14. 参考资料

**官方文档**

- TypeScript Handbook — Generics：<https://www.typescriptlang.org/docs/handbook/2/generics.html>
- TypeScript Handbook — More on Functions（重载、`this` 参数）：<https://www.typescriptlang.org/docs/handbook/2/functions.html>
- TypeScript 5.0 Release Notes — const Type Parameters：<https://www.typescriptlang.org/docs/handbook/release-notes/typescript-5-0.html>
- TypeScript 5.4 Release Notes — NoInfer：<https://www.typescriptlang.org/docs/handbook/release-notes/typescript-5-4.html>
- TypeScript 5.3 Release Notes（const 参数可变约束行为变化）：<https://www.typescriptlang.org/docs/handbook/release-notes/typescript-5-3.html>
- TypeScript 4.7 Release Notes — Variance Annotations：<https://www.typescriptlang.org/docs/handbook/release-notes/typescript-4-7.html>
- TypeScript 2.6 Release Notes — strictFunctionTypes：<https://www.typescriptlang.org/docs/handbook/release-notes/typescript-2-6.html>
- TypeScript 2.3 Release Notes — Generic Parameter Defaults：<https://www.typescriptlang.org/docs/handbook/release-notes/typescript-2-3.html>
- Release Notes 总览（6.0/7.0 版本口径）：<https://www.typescriptlang.org/docs/handbook/release-notes/overview.html>

**类型定义与编译器锚点**

- `lib.es5.d.ts`：`type NoInfer<T> = intrinsic;`（7.0.2 平台包 `@typescript/typescript-darwin-arm64/lib/lib.es5.d.ts:1678`）
- `lib.dom.d.ts`：`createElement` 重载（7.0.2 平台包第 12929~12932 行）、`querySelector` 重载（第 27086~27091 行）
- 推断与重载实现：TypeScript 5.x/6.0 `src/compiler/checker.ts` 的 `inferTypeArguments`、`chooseOverload`、`resolveCall` 一带（<https://github.com/microsoft/TypeScript/blob/main/src/compiler/checker.ts>）；7.0 为 Go 重写，对应模块**未逐行核实**
- 7.0.2 npm 包的 `lib.*.d.ts` 不在 `typescript/lib`，而在平台依赖包 `@typescript/typescript-<platform>/lib`（本机实测）

**兄弟专题**

- [TypeScript 类型系统基础](type-system-foundations.md)：结构化类型、`any`/`unknown`/`never`、断言与 `satisfies`
- [联合类型与类型收窄](union-narrowing-and-flow.md)：判别联合、控制流收窄
- [条件、映射与模板字面量类型](conditional-mapped-and-template-types.md)：条件类型、`infer`、分布式条件类型
- [工具类型与类型模式](utility-types-and-type-patterns.md)：`Pick`/`Omit`/`Record` 等内置工具类型与组合模式
- [React 与 TypeScript](react-and-typescript.md)：`useState<T>`、组件泛型、事件类型
- [React 组件设计与通信模式](../react/component-patterns.md)：受控/非受控、render props 与重载
- [this 绑定与函数调用](../javascript/this-binding-and-function-call.md)：运行时 `this` 规则
- [ES6+ 核心语法与现代 JavaScript](../javascript/es6-plus-and-modern-js.md)：解构、默认参数、展开与字面量语义

**规范说明**

TypeScript 没有 ECMAScript 式的正式语言规范；本文的类型行为以官方 Handbook/Release Notes + `lib.*.d.ts` + 本地 `tsc` 实测为准。编译器内部函数名以 5.x/6.0 代码库为准，7.0 Go 实现可能存在模块划分差异。

---

## 附：一页速记

**泛型本质**

1. 泛型 = 类型参数化 + 关系保持；`any` 丢检查，联合丢相关性，重载丢可维护性。
2. `T → T[]`、`K → T[K]`、`T → Promise<T>` 是三种最基本的关系；类型参数只出现一次通常是伪泛型。
3. `identity<T>` 单独调用无价值，作为 `map`/`pipe` 的参数才有价值。

**声明与约束**

4. 四种形态：泛型函数、泛型接口、泛型别名、泛型类；调用能推断就不写，写就按位置写全。
5. `T extends C` 是最低契约，不是收窄；`K extends keyof T` + 返回 `T[K]` 是键值关系的标准写法。
6. `T extends object` 接受数组/函数/接口；`Record<string, unknown>` 要求字符串索引签名，接口和数组会失败。
7. 约束错误先读第一行「谁不满足谁」，再看缩进的结构差异；`TS2344` 是类型实参，`TS2345` 是实参。

**默认值与推断**

8. 默认值只在「没有候选」时生效，不是「推断失败」时生效；默认值不能引用后面的类型参数（TS2744）。
9. 推断来源：实参 → 上下文 → 返回类型（不反向）；无候选用默认值 → 约束 → `unknown`。
10. 空数组没有候选 → `never[]`；`useState([])` 要写 `useState<T[]>([])`。

**5.x 新特性**

11. `NoInfer<T>`（5.4）：阻止某位置贡献候选，解决兜底值污染；5.4 前用 `D extends C`。
12. `<const T>`（5.0）：调用点近似 `as const`，保留字面量与 `readonly` 元组；只作用于直接写出的字面量。
13. `const T` 与可变约束：5.0~5.2 回退 `string[]`，5.3+ 推断可变元组；`readonly T[]` 只是类型修饰，不是推断开关。

**变型、重载、this**

14. 返回值/只读属性协变，函数参数逆变，可变属性理论不变但 TS 按协变检查（不健全），方法参数双变；`strictFunctionTypes` 只管函数类型位置，`in out` 可强制不变。
15. 重载：特殊化（字面量/类型谓词等）签名优先，其余按声明顺序；官方 "first matching overload" 是简化说法。
16. `document.createElement("a")` → `HTMLAnchorElement` 靠泛型重载 + `HTMLElementTagNameMap[K]`；`string` 变量退化到 `HTMLElement`。
17. 多态 `this` 保链式调用；`this` 参数约束接收者；`ThisType` 给对象字面量方法提供 `this`；三者都不改变运行时绑定。

**一句话**

> 泛型的价值不在「接受任意类型」，而在「记住类型之间的关系」；推断不是玄学，而是「候选从哪来、约束怎么过滤、失败回退到哪」的一条流水线。把这三步说清楚，泛型题就答到了底层。

# 类型系统地基：结构化类型、可赋值性与型变

> 一句话概括：TypeScript 的类型只活在编译期——**类型注解、接口、泛型、断言都会被擦除**，真正决定两个类型能否互相赋值的是「结构是否兼容」以及一组关于协变、逆变、双变的规则；理解这套规则，才能解释为什么 `Dog[]` 能赋给 `Animal[]`、为什么 `readonly` 挡不住赋值、为什么 `{}` 能接收函数。

预计阅读时间：大约 125 分钟

所属主题：[TypeScript 常见面试题总结](summary.md)

**版本基线**：本文以 **TypeScript 7.0.2** 为基线（7.0 于 2026-07-08 GA，是 Go 原生编译器，项目代号 Corsa，预览期二进制 `tsgo`），**TypeScript 6.0**（2026-03-23，最后一个 JS 代码库版本）作迁移对照，5.x 行为只在对照处单独注明。6.0/7.0 的默认值：`strict: true`、`module: esnext`、`target` 为当前最新稳定 ES（浮动目标）、`types: []`（不再自动加载全部 `@types/*`）、`noUncheckedSideEffectImports: true`。7.0 不提供 compiler API，生态用 `@typescript/typescript6`（提供 `tsc6` 与 6.0 API）过渡，新 API 计划在 7.1；本文不依赖 compiler API。TypeScript 没有 ECMAScript 那样的正式语言规范，「规范锚点」用官方 Handbook / Release Notes 章节加 `lib.*.d.ts` 声明位置替代；编译器源码锚点用 5.x/6.0 的 `src/compiler/checker.ts`，TS 7.0 的 Go 实现对应模块未逐行核实，不编造 Go 文件路径。文中标 `tsc 7.0.2 --strict` 的示例已在本机编译核对，负面示例用 `// @ts-expect-error` 标注（整段在对应选项下可通过编译）；未特别标注的示例默认也在 `tsc 7.0.2 --strict`（6.0/7.0 默认）下检查，涉及 `exactOptionalPropertyTypes`/`noUncheckedIndexedAccess` 的段落会单独标注。组合代码块为展示做过裁剪，可能沿用上一段的 `Animal`/`Dog` 等声明。

---

## 0. 阅读路线

| 读者 | 建议章节 | 关注点 |
| --- | --- | --- |
| 初级（1 年内） | 1、2、3.1、3.4、5.1、6.4、12 | 类型为什么运行时不存在、常用类型怎么写、`any` 与 `unknown` 怎么选、断言别乱用 |
| 中级（1~3 年） | 2、3、4、5、6、7、8.1~8.3、10 | 对象类型的细节、interface/type 取舍、结构化赋值、数组协变的坑、strict 选项 |
| 高级（3 年+） | 8.4~8.8、9、10、11 | 函数参数逆变、方法双变、`readonly` 与可选属性的可赋值性、显式 `in`/`out` 标注、型变导致的运行时事故 |
| 选型/资深 | 4、7、10、11 | 公共 API 用 interface 还是 type、品牌类型、strict 家族治理、类型系统的代价 |

目录：

1. 类型与值：类型只活在编译期
2. 类型分类速查：从原始类型到联合与交叉
3. 对象类型细节：可选、只读、索引签名、freshness 与拓宽
4. `interface` vs `type`：能力矩阵与选择
5. `any` / `unknown` / `never` / `void` / `null` / `undefined`
6. 断言与 `satisfies`：校验、断言、守卫的边界
7. 结构化类型 vs 名义类型：为什么它们能互相赋值
8. 可赋值性与型变：协变、逆变、双变
9. 顶层与底层的直觉：`unknown`、`never` 与 `strictFunctionTypes` 的作用域
10. 编译选项对语义的影响：strict 家族与两个「额外开关」
11. 边界与代价：意外兼容、断言与型变坑
12. 高频追问集
13. 参考资料
14. 附：一页速记

---

## 1. 类型与值：类型只活在编译期

### 1.1 TS 是 JS 的超集，但「超集」不等于「运行时多一层」

**结论**：TypeScript 在语法层面设计为 JavaScript 的超集，增加的是**编译期类型层**；类型注解、接口、类型别名、泛型参数、断言、`satisfies`、`as const` 在编译产物中全部消失，运行时执行的仍是原样的 JavaScript。

**机制**：`tsc` 先解析（parse）源码，建立 AST，再做类型检查（check），最后 emit 时把类型节点当空白丢掉。下面这段代码（`tsc 7.0.2 --strict`）：

```ts
interface User {
  name: string;
  age?: number;
}

type Id = string | number;

function first<T>(items: T[]): T | undefined {
  return items[0];
}

const user = { name: 'ada' } as User;
const id = 'u1' as unknown as Id;
const tuple = [1, 'a'] as const;
const config = { mode: 'dev' } satisfies { mode: 'dev' | 'prod' };
```

编译产物（删去无关语句）是：

```js
function first(items) {
  return items[0];
}
const user = { name: 'ada' };
const id = 'u1';
const tuple = [1, 'a'];
const config = { mode: 'dev' };
```

`interface`、`type`、`<T>`、`as`、`satisfies`、`as const` 一个都没留下。这解释了为什么不能写 `instanceof User`：接口没有运行时值，`instanceof` 的右操作数必须是一个有 `prototype` 的函数。

**边界/代价**：不是所有 TS 语法都被擦除。`enum`（非 `const enum`）、带值的 `namespace`、构造函数参数属性（`constructor(public x: number)`）、装饰器都会生成运行时代码；`class` 本身就是运行时构造器。需要区分「类型层语法」和「会生成值的 TS 语法」，后者见 [类、装饰器与运行时](classes-decorators-and-runtime.md)。另外，Node 的原生 TS 支持（22.18+/23.6+ 默认开启 type stripping，24.12 起稳定）只是**把类型注解替换成空白，不做类型检查**，也不读 `tsconfig`；CI 里仍要单独跑 `tsc --noEmit`（对照 [JavaScript 基础总结](../javascript/summary.md) §1.4）。

**实践/追问**：面试问「TS 编译后是什么」时，答「类型擦除，运行时就是 JS」只是及格；补一句「`enum`/`namespace`/参数属性/装饰器是例外，它们有运行时产物」才是完整答案。

### 1.2 两套「类型」：JS 运行时类型 vs TS 静态类型

**结论**：JS 的「类型」是值在运行时的内部标签，只有 8 种；TS 的「类型」是源码里的编译期描述，数量无限、粒度更细、编译后不存在。两者名字相似，但不是同一套东西。

| 维度 | JS 运行时类型 | TS 静态类型 |
| --- | --- | --- |
| 数量 | 7 种原始类型 + Object（`Function` 是可调用对象） | 无限：字面量、联合、交叉、泛型、条件、映射、模板字面量…… |
| 存在形式 | 值内部的类型标签 / 原型链 | 源码中的类型节点，编译后擦除 |
| 判定方式 | `typeof`、`instanceof`、`Object.prototype.toString` | 结构化可赋值性（assignability） |
| `number` 的粒度 | 不区分整数、`NaN`、`-0` | 可区分字面量 `1`、`2`，也可用品牌类型区分语义 |
| `null` | `typeof null === 'object'`（历史 bug） | `strictNullChecks` 下是独立类型 |
| 接口/泛型 | 不存在 | 编译期存在，运行时不可观测 |
| 断言 | 不存在 | `as` / `!` / `satisfies`，只影响检查 |

一个具体对照：运行时 `typeof` 只能告诉你「是个对象」，TS 的 `User` 能告诉你「有 `name: string`、`age?: number`」；反过来，TS 无法在运行时回答「这个值是不是 `User`」，因为 `User` 已经被擦除。JS 侧的 `typeof`、`instanceof`、`Object.prototype.toString` 的完整边界见 [数据类型与类型转换](../javascript/types-and-coercion.md)。

**边界/代价**：TS 静态类型不能替代运行时类型检测。`typeof x === 'object'` 既可能是数组、`Date`，也可能是 `null`；`instanceof` 跨 realm 失效、可被 `Symbol.hasInstance` 改写。这些都不是 TS 能修的——TS 只检查「在它能看到的世界里，类型是否自洽」。

**实践/追问**：面试常问「TS 能消除 `==` 的隐式转换坑吗」「TS 能保证接口返回值吗」。答案都是不能：类型擦除后运行时语义与 JS 完全一致，接口返回值要靠运行时校验（见 [运行时边界与校验](runtime-boundary-and-validation.md)）。

### 1.3 「类型是编译期的证明，不是运行时的检查」

**结论**：类型检查发生在 `tsc`/IDE，运行时没有任何类型 guard；所谓「证明」是**编译期的证明义务**（proof obligation），而且这套证明系统本身是**不健全的**（unsound）——`any`、断言、数组协变都能绕过它。

**机制**：checker 比较源类型与目标类型，能证明兼容就放行；emit 时类型信息全部丢弃。`tsc --noEmit` 只做检查、不产出文件；打包器（babel/swc/esbuild）通常只转译、不做完整类型检查（见 [tsconfig、构建与类型性能](tsconfig-build-and-type-performance.md)）。运行时没有任何东西记得 `user` 曾被声明为 `User`。

**边界/代价**：下面两行都能通过编译，但运行时完全可能拿到错误形状：

```ts
interface User {
  name: string;
  age: number;
}

// JSON.parse 返回 any，satisfies 对 any 的检查等于没检查
const a = JSON.parse('{"name": 1}') satisfies User;
const b = JSON.parse('{"name": 1}') as User;
```

`a.name` 在运行时是 `1`，不是 `string`；`a.age` 是 `undefined`。TS 不会在运行时补一个 `typeof` 检查。这就是「类型是编译期证明，不是运行时检查」的真实含义。

**实践/追问**：把类型当作「局部契约 + 编辑器提示 + CI 门禁」，而不是安全边界。所有 I/O 入口（HTTP 响应、`localStorage`、`postMessage`、URL 参数、数据库行）都要用 schema 校验（zod/valibot/io-ts 等），校验后再断言/收窄；契约治理见 [API 设计与契约治理](../../system-design/api-design-and-contract-governance.md)。

---

## 2. 类型分类速查：从原始类型到联合与交叉

### 2.1 一张表记住 TS 的类型家族

| 类别 | 典型写法 | 例子 | 关键边界 |
| --- | --- | --- | --- |
| 原始类型 | `string` / `number` / `boolean` / `bigint` / `symbol` | `let s: string` | `number` 包含 `NaN`、`Infinity`；`bigint` 不能与 `number` 混算 |
| `null` / `undefined` | `null` / `undefined` | `let x: null` | 只在 `strictNullChecks` 下独立；否则可赋给一切 |
| 字面量类型 | `'a'` / `42` / `true` / `1n` | `type Mode = 'dev' \| 'prod'` | 字符串/数字/布尔/大整数字面量；模板字面量类型另算 |
| 对象类型 | `{ a: number }` / `interface` / `class` / `Date` | `interface User { name: string }` | 结构化比较；类有私有成员时近似名义类型 |
| 数组 | `T[]` / `Array<T>` / `readonly T[]` | `string[]` | 数组协变，写入不安全（见 8.3） |
| 元组 | `[A, B]` / `[name: string, age?: number]` / `[...T]` | `[number, string]` | 定长、按下标类型；`readonly` 元组不可写 |
| 函数 | `(a: A) => R` / `new () => T` / 重载 | `(x: number) => string` | 参数逆变/双变、返回值协变（见 8.4~8.5） |
| 联合 | `A \| B` | `string \| number` | 收窄见 [联合类型与收窄](union-narrowing-and-flow.md) |
| 交叉 | `A & B` | `{ a: 1 } & { b: 2 }` | 成员合并；冲突属性变 `never` |
| 特殊类型 | `any` / `unknown` / `never` / `void` | `unknown` | 见第 5 节 |
| 空对象类型 | `{}` / `object` / `Object` | `function f(x: {})` | 三者语义不同，见 5.7 与 7.4 |
| 枚举 | `enum` / `const enum` | `enum Color { Red }` | `enum` 有运行时产物；`const enum` 通常内联、无运行时对象（`preserveConstEnums` 例外），见 [类、装饰器与运行时](classes-decorators-and-runtime.md) |

`interface` 和 `type` 都是「声明对象类型」的语法，但 `type` 还能声明联合、交叉、元组、条件、映射、模板字面量、原始类型别名；`interface` 只能声明对象形状（可以带调用/构造签名）。两者的完整取舍见第 4 节。

### 2.2 类型空间与值空间：为什么接口没有运行时实体

**结论**：TS 有两套并行的命名空间：**类型空间**（type space）和**值空间**（value space）。同一个名字可以在两边分别存在；`interface`/`type` 只进类型空间，`const`/`function` 只进值空间，`class`/`enum` 两边都进。

| 声明 | 类型空间 | 值空间 | 说明 |
| --- | --- | --- | --- |
| `interface Foo {}` | ✓ | ✗ | 只能当类型用；不能 `new Foo()` |
| `type Foo = ...` | ✓ | ✗ | 同上；别名不是值 |
| `class Foo {}` | ✓（实例类型） | ✓（构造器） | `new Foo()` 与 `let x: Foo` 都合法 |
| `const Foo = ...` | ✗（除非 `typeof Foo`） | ✓ | 值不能直接当类型 |
| `function Foo() {}` | ✗（除非 `typeof Foo`） | ✓ | 函数值 |
| `enum Foo {}` | ✓ | ✓ | 有运行时对象 |
| `namespace Foo {}` | 部分（`Foo.T` 可作类型限定符，不能直接 `let x: Foo`） | ✓ | 有运行时对象（除非只含类型） |

这解释了三件事：

1. **接口不能 `instanceof`**：`interface` 不在值空间，没有构造器。
2. **`typeof` 有两个身份**：JS 的 `typeof` 运算符在运行时读类型标签；TS 类型位置的 `typeof Foo` 是「取值 `Foo` 的静态类型」，二者完全不同（见 [数据类型与类型转换](../javascript/types-and-coercion.md) §2）。
3. **类型导入应显式标注 `import type`**：类型导入如果被当成值导入，打包器可能保留一个不存在的运行时绑定；`verbatimModuleSyntax`/`isolatedModules` 的细节见 [模块、声明与发布](modules-declarations-and-publishing.md)。

**边界/代价**：`class` 同时占据两个空间，所以「类类型」既有实例成员（类型侧），又有静态成员（值侧）；`typeof Foo` 拿到的是构造器类型，不是实例类型。`enum` 也会生成运行时对象，不能当纯类型擦除。

**实践/追问**：看到「`interface` 能不能 `instanceof`」「`typeof` 在 TS 里是什么意思」这类题，先分清问的是类型空间还是值空间，答案自然出来。

### 2.3 `null` / `undefined` 与 `strictNullChecks`

**结论**：`strictNullChecks` 打开时，`null` 和 `undefined` 是独立类型，不能赋给 `string`/`number` 等；关闭时它们可赋给一切类型，可选属性读取也不再带 `undefined`。TS 6.0/7.0 的 `strict` 默认为 `true`，所以新项目默认是前者；5.x 若没开 `strict`，默认是后者。

```ts
// tsc 7.0.2 --strict：下面两行报错
// @ts-expect-error null 不能赋给 string
const a: string = null;
// @ts-expect-error undefined 不能赋给 number
const b: number = undefined;

// tsc 7.0.2 --strict false --strictNullChecks false：去掉上面两行的 @ts-expect-error 后，两行都通过
```

机制上，`strictNullChecks` 把 `null`/`undefined` 从「所有类型的隐式成员」变成「显式的联合成员」：

```ts
interface User {
  name: string;
  age?: number;
}

declare const u: User;
// @ts-expect-error age 是 number | undefined
const age: number = u.age;
const safeAge: number = u.age ?? 0; // 收窄后是 number
```

**边界/代价**：

- `undefined` 可以赋给 `void`，`null` 不行（`strict` 下）；`null`/`undefined` 都可以赋给 `any`/`unknown`。
- `strictNullChecks` 关闭时，`null`/`undefined` 也会从联合类型中「消失」，`string | null` 退化成 `string`；这是老代码升级时最常见的语义变化。
- `exactOptionalPropertyTypes` 和 `noUncheckedIndexedAccess` **不属于** `strict`，需要单独打开（见第 10 节）。

**实践/追问**：判空用 `x == null`（同时覆盖 `null`/`undefined`）或 `??`；不要用 `!` 把空值「按下去」（见 6.2）。运行时 `null`/`undefined` 的细节见 [数据类型与类型转换](../javascript/types-and-coercion.md) §4.3。

---

## 3. 对象类型细节：可选、只读、索引签名、freshness 与拓宽

### 3.1 可选属性 `?`

**结论**：`a?: T` 表示「这个键可以不存在」；读取时类型是 `T | undefined`（`strictNullChecks` 下），写入时可以省略。`exactOptionalPropertyTypes` 打开后，「可以省略」和「可以显式写 `undefined`」被区分开：显式写 `undefined` 不再允许。

```ts
interface Config {
  mode?: 'dev' | 'prod';
}

const a: Config = {};                    // ok
const b: Config = { mode: undefined };   // EOPT 关闭时 ok；打开时报错
const mode: Config['mode'] = undefined;  // 'dev' | 'prod' | undefined
```

`?` 与 `| undefined` 的区别不只是写法：

| 写法 | 键可省略 | 显式写 `undefined`（EOPT 关闭） | 显式写 `undefined`（EOPT 打开） | 读取类型 |
| --- | --- | --- | --- | --- |
| `a?: string` | ✓ | ✓ | ✗ | `string \| undefined` |
| `a: string \| undefined` | ✗（必须写出键） | ✓ | ✓ | `string \| undefined` |

**边界/代价**：`?` 不影响运行时——`{ mode: undefined }` 和 `{}` 在 `Object.keys`、`in`、JSON 序列化、对象展开下行为不同。`{ a?: string }` 不能赋给 `{ a: string | undefined }`（目标要求键必须存在，这与 EOPT 无关），反向在 EOPT 打开后也不能（源可能显式带 `undefined`）。这能抓住「用 `undefined` 表示缺失」的隐藏 bug，但会让大量老代码报错。

**实践/追问**：需要区分「缺省」和「显式空值」时，用 `a?: T` + EOPT，或者用 `a: T | null` 明确表达「存在但为空」；不要混用。JSON API 里「字段缺失」和「字段为 null」语义不同，类型应如实表达。

### 3.2 `readonly`

**结论**：`readonly` 是纯编译期约束：阻止给属性赋值、阻止 `readonly` 数组的 `push`/下标写入；它不改变运行时，也不深入冻结对象内容。更关键的是：**`readonly` 属性不参与可赋值性检查**——`{ readonly id: number }` 与 `{ id: number }` 可以互相赋值。

```ts
interface RO {
  readonly id: number;
}
interface RW {
  id: number;
}

declare const ro: RO;
declare const rw: RW;

const a: RW = ro; // ok
const b: RO = rw; // ok

const arr: readonly number[] = [1, 2];
// @ts-expect-error readonly 数组不能赋给可变数组
const arr2: number[] = arr;
```

官方 Handbook 的原话是：「TypeScript doesn't factor in whether properties on two types are `readonly` when checking whether those types are compatible, so `readonly` properties can also change via aliasing.」数组/元组是例外：`readonly T[]` 不能赋给 `T[]`。

**边界/代价**：

- `readonly` 只约束「属性本身不能被重新赋值」，嵌套对象仍可变：`home.resident.age++` 合法。
- `Readonly<T>` 是浅层工具类型，不会递归；深只读要自己写递归映射类型（见 [工具类型与类型模式](utility-types-and-type-patterns.md)）。
- 运行时没有只读保证：`Object.freeze` 是另一套机制，而且只冻结第一层；`as const` 也不生成 `Object.freeze`（见 3.5）。
- `readonly` 不影响可赋值性，所以把一个只读对象交给「可变引用」后，对方仍可写——这是官方明确接受的不健全点。

**实践/追问**：公共 API 的入参用 `readonly T[]` 表达「我不会改你的数组」；返回值如果要防止调用方修改，用 `Readonly<T>` 或 `readonly` 数组。不要指望 `readonly` 阻止运行时修改。

### 3.3 索引签名

**结论**：`[key: string]: T` 声明「任意字符串键都存在，值都是 `T`」；所有具名属性必须兼容 `T`。读取返回 `T`，开启 `noUncheckedIndexedAccess` 后返回 `T | undefined`。索引签名会让目标类型接受多余属性（因为任何键都「已知」）。

```ts
interface Dict {
  [key: string]: number;
}

const d: Dict = { a: 1, b: 2 }; // 额外属性被索引签名吸收
const v: number = d['missing']; // 默认 number；NUIA 下是 number | undefined

interface Bad {
  [key: string]: number;
  // @ts-expect-error string 不兼容 number
  name: string;
}
```

**边界/代价**：索引签名是一个「善意的谎言」——它声称所有键都存在，但运行时 `Object.keys` 可能为空，`d['missing']` 是 `undefined`。`noUncheckedIndexedAccess` 就是为这个谎言打的补丁，但它不属于 `strict`，默认关闭。另一个常见坑：`object` 不能赋给 `Record<string, unknown>`（`object` 没有索引签名），反过来可以。

**实践/追问**：字典优先用 `Record<string, T>` 或 `Map`；需要「任意键但值类型固定」时用索引签名；需要「键集合已知」时用对象字面量类型或 `Record<Keys, T>`，不要用 `[key: string]` 偷懒。

### 3.4 对象字面量的 freshness 与多余属性检查

**结论**：对象字面量在「刚创建就被赋给某个类型」时是 **fresh** 的，TS 会对它做**多余属性检查**（excess property check，EPC）：出现目标类型没有的属性就报错。把字面量先赋给变量，freshness 消失，EPC 不再触发；展开、`Object.assign`、`as` 断言也能绕过。另有一个独立的**弱类型检测**：目标所有属性都可选、源又没有任何共同属性时，即使不是字面量也报错。

```ts
interface User {
  name: string;
  age: number;
}

const wide = { name: 'a', age: 1, role: 'admin' };
const ok: User = wide; // ok：变量不是 fresh

// @ts-expect-error 直接赋 fresh 字面量，role 是多余属性
const bad: User = { name: 'a', age: 1, role: 'admin' };

const ok2: User = { ...wide }; // ok：展开属性不触发 EPC
const ok3: User = { name: 'a', age: 1, role: 'admin' } as User; // 断言绕过
const ok4: User = Object.assign({}, wide); // ok
```

弱类型检测（`weak type detection`）：

```ts
interface Options {
  timeout?: number;
  retries?: number;
}

// @ts-expect-error 多余属性
const a: Options = { verbose: true }; // 字面量：多余属性

const opts = { verbose: true };
// @ts-expect-error 弱类型：和 Options 没有任何共同属性
const b: Options = opts;

const c: Options = {}; // ok：空对象是允许的
```

**机制**：EPC 不是可赋值性规则，而是「字面量疑似笔误」的启发式检查。变量赋值时，TS 只按结构比较成员，`wide` 有 `name`/`age`，满足 `User`，`role` 被忽略；fresh 字面量则被视为「你刚刚写下的意图」，多出的键很可能是拼写错误，所以报错。弱类型检测解决的是另一个问题：目标全是可选属性时，结构比较会 vacuously 通过（`{ verbose: true }` 和 `Options` 没有冲突成员），TS 额外要求至少有一个共同属性。

**边界/代价**：

- EPC 只对 fresh 字面量生效，**不是安全检查**；`const wide = ...` 或 `{ ...wide }` 轻松绕过。真正的契约校验要靠运行时 schema。
- 目标带索引签名时，EPC 不触发（任何键都「已知」），这也是 `Dict` 能接收 `{ a: 1, b: 2 }` 的原因。
- 函数返回值、数组元素里的 fresh 字面量同样会触发 EPC；`satisfies` 也会触发（见 6.3）。
- 弱类型检测对「空对象」放行，所以 `{}` 仍可赋给全可选类型；别把「通过编译」当成「字段正确」。

**实践/追问**：面试常问「为什么变量赋值能过、直接传字面量报错」——答 freshness + EPC，并补一句「这不是 soundness 规则，是 typo 检测；用变量/展开/断言都能绕过，所以别拿它当契约校验」。需要保留检查又想保留窄类型时，用 `satisfies`。

### 3.5 类型拓宽（widening）与 `as const`

**结论**：TS 会把「没有上下文约束的可变位置」里的字面量拓宽成更宽的类型：`let a = 'a'` 是 `string`，`const b = 'b'` 是 `'b'`，对象属性 `{ kind: 'circle' }` 的 `kind` 是 `string`，数组 `[1, 2]` 是 `number[]`。`as const` 阻止拓宽：字面量保持字面量类型，对象属性变 `readonly`，数组变 `readonly` 元组。

```ts
let a = 'a';                 // string
const b = 'b';               // 'b'
const obj = { kind: 'circle' };          // { kind: string }
const objConst = { kind: 'circle' } as const; // { readonly kind: 'circle' }
const arr = [1, 2];          // number[]
const tuple = [1, 2] as const; // readonly [1, 2]

// @ts-expect-error 属性已被拓宽为 string
const k: 'circle' = obj.kind;
const k2: 'circle' = objConst.kind; // ok
```

`as const` 的边界：

- **只能用于简单字面量**：字符串、数字、布尔、数组、对象、枚举成员；不能用于 `Math.random() < 0.5 ? 0 : 1` 这类表达式（TS1355）。
- **对字面量语法递归生效**：`{ a: { b: 1 }, list: [1, 2] } as const` 里 `a.b` 和 `list` 都是只读的；但通过变量引用进来的对象/数组不会被深入只读。
- **运行时不做任何事**：不调用 `Object.freeze`，不阻止 `any`/断言绕过；只影响编译期类型。

```ts
const config = { mode: 'dark', nested: { level: 1 } } as const;
// @ts-expect-error 顶层属性只读
config.mode = 'light';
// @ts-expect-error 嵌套字面量也递归只读
config.nested.level = 2;

const inner = { level: 1 };
const withRef = { inner } as const;
withRef.inner.level = 2; // ok：引用进来的对象不被深入只读
// @ts-expect-error 属性本身只读
withRef.inner = { level: 2 };
```

**实践/追问**：`as const` 适合「配置表、路由表、常量元组、字面量联合」；不适合给普通业务对象加只读——它会让类型过窄，调用方难以复用。需要「校验 + 保留字面量」时，用 `as const satisfies T` 组合（见 6.3）；目标里的元组/数组应声明为 `readonly`，否则 `readonly` 元组不能赋给可变元组（TS4104）。

---

## 4. `interface` vs `type`：能力矩阵与选择

### 4.1 能力矩阵

| 能力 | `interface` | `type` | 说明 |
| --- | --- | --- | --- |
| 声明对象形状 | ✓ | ✓ | 两者最常见的用法 |
| 声明合并（同名多次声明） | ✓ | ✗ | `interface` 会合并；`type` 重复声明报 TS2300 |
| 被模块增强/`declare global` 扩展 | ✓ | ✗ | 库的类型扩展通常要求 `interface` |
| `implements` | ✓ | ✓（对象类型） | `class C implements Alias` 合法 |
| 自身使用 `extends` | ✓（对象类型/交叉） | ✗（用 `&`） | `interface X extends A, B` 近似交叉 |
| 被 `interface extends` | ✓ | ✓（静态可知的对象类型） | 不能 `extends` 联合类型 |
| 声明联合 | ✗ | ✓ | `type T = A \| B` |
| 声明交叉 | 只能通过 `extends A, B` 近似 | ✓ | `type T = A & B` |
| 元组/命名元组 | ✗ | ✓ | `type T = [name: string, age: number]` |
| 映射类型 | ✗ | ✓ | `{ [K in Keys]: T }` |
| 条件类型 | ✗ | ✓ | `T extends U ? X : Y` |
| 模板字面量类型 | ✗ | ✓ | `` `get${Capitalize<K>}` `` |
| 原始类型别名 | ✗ | ✓ | `type ID = string \| number` |
| `typeof` 取值类型 | ✗（不能直接别名） | ✓ | `type T = typeof config` |
| 递归 | ✓ | ✓（TS 3.7 起支持递归类型别名） | JSON 类型常用 `type Json = ...` |
| 调用/构造签名 | ✓ | ✓ | 两者都能描述可调用对象 |
| 错误信息可读性 | 通常以名字出现 | 深层组合可能展开成匿名结构 | 经验倾向，不是规范保证 |
| 编译性能 | 具名类型利于缓存 | 深层交叉/条件需要展开 | 无官方基准，见 4.3 |

一个易错点：`interface` 不能 `extends` 联合类型，但可以 `extends` 一个对象类型的 `type` 别名：

```ts
type Shape = { kind: 'circle' } | { kind: 'square' };

// @ts-expect-error 接口不能 extends 联合类型
interface Bad extends Shape {}

interface Good extends Record<string, unknown> {
  id: string;
}
```

### 4.2 声明合并

**结论**：声明合并只发生在**同名的类型/值声明**之间，而且有明确的组合规则：`interface` + `interface`、`namespace` + `namespace`、`enum` + `enum` 会合并；`function`/`class`/`enum` 可以和同名 `namespace` 合并；`class` + `interface` 时，接口合并到类的**实例侧**。`type` 别名不能重复声明，也不能参与合并；跨作用域（命名空间内 vs 顶层）的同名声明不会自动合并。

**机制**：按声明种类分规则：

| 组合 | 合并结果 | 关键规则 |
| --- | --- | --- |
| `interface` + `interface` | 成员合并 | 同名非函数成员类型必须相同；同名方法按重载合并，后声明的重载整体排在前面（单字符串字面量参数的重载会冒泡到顶部，属例外） |
| `namespace` + `namespace` | 导出成员合并 | 只有 `export` 的成员对外可见；非导出成员不跨声明块共享 |
| `function` + `namespace` | 函数值 + 命名空间成员 | 常见「函数挂静态属性/版本号」写法 |
| `class` + `namespace` | 类值 + 命名空间静态成员 | 常用于给类挂静态工具/常量 |
| `enum` + `enum` | 成员合并 | 多个声明中只能有一个声明为第一个成员省略初始值 |
| `class` + `interface` | 类实例类型 + 接口成员 | 接口成员加到实例侧；同名成员类型必须兼容 |
| `interface` + `namespace` | 类型 + 值 | 接口当类型，命名空间提供常量/工厂 |
| `type` + `type`（同名） | 不合并 | 重复 `type` 报 TS2300；用交叉/组合代替 |

`type` 别名只占类型空间，所以 `type Foo` 可以和同名的 `const Foo`/`function Foo`/`namespace Foo` 并存；但两个**值**声明之间仍受值空间规则约束（例如 `const Foo` + `namespace Foo` 会冲突）。两个同名 `type` 才是 TS2300。

```ts
interface Box {
  a: number;
}
interface Box {
  b: string;
}
const box: Box = { a: 1, b: 'x' }; // ok：两个 interface 合并

// @ts-expect-error type 不能重复声明
type Alias = { a: number };
// @ts-expect-error
type Alias = { b: string };

namespace Lib {
  export const a = 1;
}
namespace Lib {
  export const b = 2;
}
const sum = Lib.a + Lib.b; // ok：namespace 合并

function format(x: number): string {
  return String(x);
}
namespace format {
  export const version = '1.0';
}
const version = format.version; // 函数挂静态属性
const formatted = format(1);

enum Color {
  Red,
}
enum Color {
  Green = 2,
}
const color: Color = Color.Green; // ok：enum 合并

interface Conflicting {
  value: number;
}
interface Conflicting {
  // @ts-expect-error 后续属性声明必须同类型
  value: string;
}

class Point2 {
  x = 0;
}
interface Point2 {
  y: number;
}
const point: Point2 = Object.assign(new Point2(), { y: 1 }); // 接口补实例侧

interface Factory {
  size: number;
}
namespace Factory {
  export const empty: Factory = { size: 0 };
}
const empty = Factory.empty; // 接口 + namespace：类型 + 值
```

**边界/代价**：

- 合并是全局/模块级行为：第三方库的 `Window`、`JSX.IntrinsicElements` 很容易被意外扩展；声明文件加载顺序会影响重载顺序和冲突报错的位置。
- 同名非函数成员类型冲突报 TS2717；同名方法合并为重载，**后声明的重载整体排在前面**，但单字符串字面量参数的重载会冒泡到顶部，可能改变重载解析结果。
- `enum` 合并时，多个声明中只能有一个声明为第一个成员省略初始值；依赖隐式数值顺序的合并很脆弱。
- `type` 不能参与合并；库的类型扩展点通常要求 `interface` + 模块增强（`declare module` / `declare global`），完整写法见 [模块、声明与发布](modules-declarations-and-publishing.md)。

**实践/追问**：业务代码里不要用同名接口「隐式合并」来拼对象，显式组合（`type A = B & C` 或一个完整接口）更可读；只有做第三方类型扩展/全局增强时才用声明合并，并把增强集中到 `types/` 或 `*.d.ts`。面试追问「interface 为什么能扩展而 type 不能」——答声明合并 + 模块增强，别只背结论。

### 4.3 官方立场与团队实践

**结论**：官方 Handbook 的立场很克制：「Type aliases and interfaces are very similar, and in many cases you can choose between them freely.」并给出启发式：「If you would like a heuristic, use `interface` until you need to use features from `type`.」团队实践通常也是这个方向：**公共 API/对象形状优先 `interface`，需要联合、条件、映射、元组、原始别名时用 `type`**。

为什么公共 API 倾向 `interface`：

- 可扩展：消费方可以通过声明合并补充字段（尤其是库的配置、主题、全局类型）。
- 错误信息通常更可读：类型名会出现在报错里，而不是一长串匿名结构。
- 语义清晰：`interface` 传达「这是一个可被实现/扩展的对象契约」。

为什么必须用 `type`：

```ts
type Result<T> = { ok: true; value: T } | { ok: false; error: Error }; // 联合
type Keys = 'a' | 'b';                                                  // 字面量联合
type Pair = [string, number];                                           // 元组
type AsyncReturn<T> = T extends Promise<infer U> ? U : T;               // 条件
type PartialBy<T, K extends keyof T> = Omit<T, K> & Partial<Pick<T, K>>; // 映射+交叉
type Handler = (e: Event) => void;                                      // 函数别名
type ID = string & { readonly __brand: 'ID' };                          // 品牌类型
```

**边界/代价**：

- **错误信息**：接口通常以名字出现，`type` 的深层交叉/条件更容易展开成大段匿名结构；但 TS 也会保留别名名（例如「not assignable to type 'Alias'」），不能一概而论。把它当倾向，不当规则。
- **编译性能**：官方没有公开 `interface` vs `type` 的基准。可解释的机制是：具名 `interface` 在 checker 中可以作为命名类型被缓存/延迟比较，而 `type` 的交叉、条件、映射在深层嵌套时需要展开；但类型别名同样有缓存，实际差异取决于形状。TS 7.0 只公布整体构建快 8~12 倍，没有二者对照，不能把社区经验当量化结论。
- **不要为了「统一风格」强行二选一**：一个文件里混用两种声明是正常的；关键是让读者一眼看出「这是可扩展契约」还是「这是类型运算的结果」。

**实践/追问**：面试标准答法：先给能力矩阵（声明合并、union、mapped、tuple），再说官方启发式「interface until you need type」，最后补边界（错误信息/编译性能没有绝对结论）。只答「interface 性能更好」会被追问「有基准吗」。

---

## 5. `any` / `unknown` / `never` / `void` / `null` / `undefined`

### 5.1 可赋值矩阵

下表是 `strictNullChecks` 打开时的核心结论（✓ 表示源可赋给目标；`tsc 7.0.2 --strict` 实测）：

| 源 \ 目标 | `any` | `unknown` | `never` | `void` | `undefined` | `null` | `{}` | `object` |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `any` | ✓ | ✓ | **✗** | ✓ | ✓ | ✓ | ✓ | ✓ |
| `unknown` | ✓ | ✓ | ✗ | ✗ | ✗ | ✗ | ✗ | ✗ |
| `never` | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| `void` | ✓ | ✓ | ✗ | ✓ | ✗ | ✗ | ✗ | ✗ |
| `undefined` | ✓ | ✓ | ✗ | ✓ | ✓ | ✗ | ✗ | ✗ |
| `null` | ✓ | ✓ | ✗ | ✗ | ✗ | ✓ | ✗ | ✗ |
| `{}` | ✓ | ✓ | ✗ | ✗ | ✗ | ✗ | ✓ | ✓ |
| `object` | ✓ | ✓ | ✗ | ✗ | ✗ | ✗ | ✓ | ✓ |

三个反直觉点，面试最爱问：

1. **`any` 不能赋给 `never`**。`any` 可以赋给除 `never` 外的所有类型；`never` 只能接收 `never`（`any` 也不行）。
2. **`{}` 能接收原始值和函数**，但不能接收 `null`/`undefined`；`object` 只接收非原始值。
3. **`void` 既不是 `undefined` 也不是 `never`**：`undefined` 可赋给 `void`，`void` 不能赋给 `undefined`/`null`/`string`。

### 5.2 `any`：关闭检查的逃生门

**结论**：`any` 表示「放弃检查」：它可以赋给除 `never` 外的任何类型，任何类型也可以赋给它；对 `any` 做任何操作都不报错，结果通常还是 `any`。它是**传染的**——一个 `any` 进入表达式/泛型推断，污染会沿着调用链扩散。

```ts
declare const anyVal: any;

const a: string = anyVal;   // ok
const b: number = anyVal;   // ok
const c = anyVal.foo.bar(); // ok，c 是 any
// @ts-expect-error any 也不能赋给 never
const d: never = anyVal;

function takesString(s: string) {}
takesString(anyVal); // ok
```

**传染路径**：

- 属性访问：`anyVal.foo` 是 `any`，再 `.bar()` 还是 `any`。
- 函数返回值：返回 `any` 的函数把污染带进调用方。
- 泛型推断：`function id<T>(x: T): T` 传入 `any`，`T` 推断为 `any`，返回值也是 `any`。
- 数组/对象字面量：`any[]` 的元素是 `any`，`Record<string, any>` 的深层访问一路 `any`。

**边界/代价**：`noImplicitAny` 只拦「隐式 any」（没写类型、TS 也推断不出来），不拦显式 `any`；`JSON.parse`、`fetch().json()`、`response.data`（Axios 默认）都返回 `any`，这是运行时边界最常见的污染源。`catch (e)` 在 `strict` 下已经是 `unknown`（`useUnknownInCatchVariables`），但老代码/关闭 strict 时仍是 `any`。

**实践/追问**：边界处用 `unknown` 代替 `any`，收窄后再用；显式 `any` 加 lint（`@typescript-eslint/no-explicit-any`）和注释说明理由；不要把 `any` 当「万能兼容层」，它会把类型错误推迟到运行时。

### 5.3 `unknown`：安全的顶类型

**结论**：`unknown` 是顶类型：所有类型都可赋给它，但它只能赋给 `unknown`/`any`；对它做任何操作（读属性、调用、运算）都必须先收窄。它是 `any` 的类型安全替代品。

```ts
declare const unk: unknown;

// @ts-expect-error unknown 不能直接当 string 用
const a: string = unk;
const b: unknown = 'x'; // 任何值都能赋给 unknown

if (typeof unk === 'string') {
  const c: string = unk; // 收窄后 ok
}
```

收窄手段：`typeof`、`instanceof`、`in`、相等比较、自定义类型守卫、断言函数（详见 [联合类型与收窄](union-narrowing-and-flow.md)）。`unknown` 也是 `catch` 变量的默认类型（`strict` 下），以及「外部输入」的推荐类型。

| 维度 | `any` | `unknown` |
| --- | --- | --- |
| 可赋给其他类型 | 除 `never` 外都可以 | 只能给 `unknown`/`any` |
| 其他类型可赋给它 | ✓ | ✓ |
| 属性访问/调用/运算 | 不报错 | 必须先收窄 |
| 类型安全 | 关闭检查 | 强制收窄 |
| 适用 | 迁移旧代码、临时逃生 | I/O 边界、`catch`、动态数据 |

**边界/代价**：`unknown` 不是「万能对象」——它不能赋给 `{}`（因为可能是 `null`/`undefined`），也不能直接 `Object.keys(unk)`。收窄是运行时行为，TS 只根据你写的 guard 相信你；guard 写错，类型也会错。

**实践/追问**：面试问「any 和 unknown 区别」，答「unknown 是顶类型、必须收窄、只能赋给 unknown/any；any 关闭检查、可赋给除 never 外所有类型、会传染」，再补「I/O 边界用 unknown + schema 校验」。

### 5.4 `never`：没有值的底类型

**结论**：`never` 是底类型：它可赋给所有类型，但没有值能赋给它（`any` 也不行，只有 `never` 自己）。它表示「不可能发生」：永远抛错的函数、穷尽检查的 `default`、不可能的状态。

```ts
declare const nev: never;

const a: string = nev; // ok
const b: number = nev; // ok
// @ts-expect-error 没有值可以赋给 never
const c: never = 1;

function fail(msg: string): never {
  throw new Error(msg);
}

type Shape = { kind: 'circle' } | { kind: 'square' };

function assertNever(x: never): never {
  throw new Error(`unexpected shape: ${JSON.stringify(x)}`);
}

function area(s: Shape): number {
  switch (s.kind) {
    case 'circle':
      return 1;
    case 'square':
      return 2;
    default:
      return assertNever(s); // 穷尽检查：新增成员时这里报错
  }
}
```

**用途**：

- 穷尽检查：`switch`/`if` 覆盖所有联合成员后，剩余分支的类型是 `never`；新增成员时 `assertNever(s)` 报错。
- 不可能状态：`type State = 'idle' | 'loading' | 'done'`，某个分支理论上不可达时用 `never` 标注。
- 条件类型过滤：`Exclude<T, U>`、`NonNullable<T>` 的实现依赖 `never` 在联合中消失（`T | never = T`）。
- 空集合：`never[]` 表示「不可能有元素的数组」，但注意 `const a = []` 推断的是 evolving `any[]`，不是 `never[]`；要显式 `const a: never[] = []`。

**边界/代价**：`never` 不是 `void`：`void` 表示「返回值为空/被忽略」，`never` 表示「永远不返回」。`never` 在交叉中会吸收一切（`T & never = never`），在联合中消失；条件类型里 `never` 作为裸类型参数会短路（分布式条件类型的空联合）。`never` 也不能被 `any` 赋值，这是很多人误以为「any 什么都能干」的反例。

**实践/追问**：`never` 的高频用途是穷尽检查；被问「never 和 void 区别」时，答「void 有返回值但值被忽略，never 表示函数不返回/类型无值」。穷尽检查依赖的收窄与断言函数机制，完整见 [联合类型与收窄](union-narrowing-and-flow.md)。

### 5.5 `void`：返回值被忽略

**结论**：`void` 主要用在函数返回值位置，表示「调用方不应使用返回值」。因此 `() => number` 可以赋给 `() => void`（返回值被忽略），但 `() => void` 不能赋给 `() => number`（拿不到 number）。`void` 的**值层面只有 `undefined`**（`strict` 下 `null` 不行）；**类型层面还可接收 `never`、`any`、`void` 自身**，见 5.1 可赋值矩阵。

```ts
type VoidFn = () => void;

const f: VoidFn = () => 42; // ok：返回值被忽略
// @ts-expect-error void 不能赋给 number
const g: () => number = f;

const x: void = undefined;
// @ts-expect-error null 不是 void
const y: void = null;
```

这是回调设计的核心：`Array.prototype.forEach(callback: (v: T) => void)` 允许你传 `(v) => arr.push(v)`（返回 `number`），因为 `forEach` 不关心返回值。`void` 不改变函数运行时行为，只是类型层面的「忽略返回值」约定。

**边界/代价**：`void` 不是 `undefined` 的别名：`undefined` 可以赋给 `void`，反向不行；`() => void` 也不能赋给 `() => undefined`。在泛型/条件类型里把 `void` 当 `undefined` 用会踩坑。`void` 运算符（`void expr`）是另一件事，它求值后返回 `undefined`。

**实践/追问**：`() => void` 的语义是「返回值不重要」，不是「没有返回值」；这也是为什么把返回 `Promise<void>` 的函数传给 `() => void` 回调时，TS 不报错但可能产生未处理的 Promise——运行时边界要自己处理。

### 5.6 `null` / `undefined` 的语义

**结论**：`null` 和 `undefined` 都是「空值」，但语义不同：`undefined` 通常表示「未定义/缺失」，`null` 通常表示「显式的空」。在 `strictNullChecks` 下它们各自独立；在 `exactOptionalPropertyTypes` 下，可选属性的「缺失」与「显式 `undefined`」进一步区分。

| 场景 | 推荐表达 | 说明 |
| --- | --- | --- |
| 可选字段，缺失即无 | `a?: T` | 读取是 `T \| undefined`；EOPT 下不能显式写 `undefined` |
| 字段存在但可能为空 | `a: T \| null` | 键必须存在，值为 `null` 表示空 |
| 函数无返回值 | `void` | 不是 `undefined` |
| 不可能发生 | `never` | 不是 `void` |
| 外部未知输入 | `unknown` | 收窄后再用 |

**边界/代价**：`null` 和 `undefined` 在 JS 运行时行为不同（`typeof null === 'object'`、`JSON.stringify({a: undefined})` 丢键），类型层面却经常被混用；API 契约要明确选一个。`strictNullChecks` 关闭时，所有这些区分都退化成「可空」，老代码升级要特别小心。

**实践/追问**：判空用 `x == null` 或 `x ?? fallback`；不要用 `!` 断言「一定非空」（见 6.2）。运行时 `null` 的历史坑见 [数据类型与类型转换](../javascript/types-and-coercion.md) §1.4。

### 5.7 `object` vs `{}` vs `Object`

**结论**：三者经常被混用，但语义不同：`object` 表示「非原始值」；`{}` 表示「非 `null`/`undefined` 的任何值」（包括原始值和函数）；`Object` 表示「有 `Object.prototype` 成员的非空值」（也接受原始值，通过装箱）。

| 类型 | 接受原始值 | 接受函数/数组 | 接受 `null`/`undefined` | 有 `Object` 成员 | 语义 |
| --- | --- | --- | --- | --- | --- |
| `object` | ✗ | ✓ | ✗ | ✗ | 非原始值 |
| `{}` | ✓ | ✓ | ✗ | ✗ | 任意非空值（不是「空对象」） |
| `Object` | ✓ | ✓ | ✗ | ✓ | 非空值 + `Object` 接口成员 |
| `Record<string, unknown>` | ✗ | ✗（需显式索引签名） | ✗ | ✗ | 字符串键字典 |

```ts
const a: {} = () => 1;   // ok
const b: {} = 42;        // ok
// @ts-expect-error object 不接受原始值
const c: object = 42;
const d: Object = 42;    // ok（装箱）
// @ts-expect-error {} 不接受 null
const e: {} = null;

declare const empty: {};
const asObject: object = empty; // tsc 7.0.2 允许：{} -> object 的类型层漏洞
```

最后一行是真实的兼容陷阱：`{}` 的值可能是 `1`，但 `{}` 与 `object` 都没有成员要求，primitive 排除规则没有体现为成员约束，于是类型层赋值通过了。反过来 `object` 可以赋给 `{}`。`Object` 与 `object` 也几乎可以互相赋值，尽管它们的值集合不同。

**边界/代价**：`{}` 不是「空对象」的同义词，它是「非空值」；把它当参数类型等于接受数字、字符串、函数。`Object` 带 `toString`/`hasOwnProperty` 等成员，容易诱导你调用它们，但运行时可能被覆盖或不存在（`Object.create(null)`）。`object` 不保证有索引签名，所以不能当字典用。

**实践/追问**：需要「任意对象」用 `Record<string, unknown>`（字典）或 `object`（非原始值）；需要「任意值」用 `unknown`；不要用 `{}` 当「对象」的简写。ESLint 的 `@typescript-eslint/no-empty-object-type`（旧名 `no-empty-interface`）就是拦这个。

---

## 6. 断言与 `satisfies`：校验、断言、守卫的边界

### 6.1 `as`：类型断言

**结论**：`as T` 告诉编译器「把这个表达式当 `T` 看」，只做编译期转换，不做运行时检查。它要求源类型和目标类型「足够重叠」，否则报 TS2352；实在要转，可以双重断言 `as unknown as T` 或 `as any as T`。

```ts
// @ts-expect-error string 与 number 不重叠
const a = 'x' as number;

const b = 'x' as unknown as number; // 双重断言：绕过重叠检查
const c = 'x' as any as number;     // 也可以，但更脏

declare const maybe: { value: number } | null;
const v = (maybe as { value: number }).value; // 断言掉 null，运行时可能崩
```

**边界/代价**：`as` 不是转换，不会 `Number(x)`、不会 `JSON.parse`、不会补默认值；它只是让编译器闭嘴。断言错了，运行时才暴露。双重断言把「类型不重叠」的检查也绕过了，是最危险的形式之一。

**实践/追问**：只在「你已经通过运行时校验/外部保证知道类型」时用 `as`，并尽量把断言收窄到边界的一行；不要用 `as` 修类型错误——那通常意味着上游类型/数据有问题。

### 6.2 非空断言 `!`

**结论**：`x!` 从 `x` 的类型里去掉 `null`/`undefined`，编译期删除，运行时没有任何检查。如果 `x` 实际为 `null`，错误会推迟到后续属性访问。

```ts
declare const maybe: { value: number } | null;
const v = maybe!.value; // 编译通过；maybe 为 null 时运行时抛 TypeError

// 需要 DOM lib；元素不存在时运行时崩
const el = document.getElementById('app')!;
```

**边界/代价**：`!` 和 `as` 一样是「我说了算」，不是收窄。`noUncheckedIndexedAccess` 打开后，`arr[0]!` 也常被用来消掉 `undefined`，但越界时仍是 `undefined`。在 React ref、DOM 查询、`Map.get` 之后滥用 `!`，是线上空指针的常见来源。

**实践/追问**：优先用 `if (x != null)`、`??`、可选链；确实有外部不变式（例如「挂载后 ref 一定存在」）时，用注释说明并用 `!`，或者写一个会抛错的 `assertDefined` 断言函数。

### 6.3 `satisfies`：校验但不改变类型

**结论**：`satisfies T`（TS 4.9）检查表达式是否满足 `T`，但**不把表达式的类型改成 `T`**，因此既保留了推断出的窄类型，又能享受目标类型的校验（包括多余属性检查）。它不改变运行时，也不做运行时校验。

官方给出的动机是：我们既想确保表达式匹配某个类型，又想保留表达式最具体的类型。典型例子：

```ts
type RGB = readonly [number, number, number];
type Palette = Record<string, string | RGB>;

const annotated: Palette = { primary: '#05f', accent: [255, 0, 128] };
// @ts-expect-error 注解把 accent 拓宽成 string | RGB
const r: number = annotated.accent[0];

const inferred = { primary: '#05f', accent: [255, 0, 128] } satisfies Palette;
const r2: number = inferred.accent[0]; // ok：accent 仍是元组
const primary: string = inferred.primary; // 注意：primary 仍是 string，不是字面量 '#05f'

const frozen = { primary: '#05f', accent: [255, 0, 128] } as const satisfies Palette;
const p2: '#05f' = frozen.primary; // ok：as const 保留字面量
const c2: 255 = frozen.accent[0];  // ok
const frozenPalette: Palette = frozen; // ok：readonly 元组可赋给 readonly 元组
// @ts-expect-error readonly 元组没有 push
frozen.accent.push(1);
```

反例：如果把 `RGB` 写成可变元组 `[number, number, number]`，`as const satisfies Palette` 在 `tsc` 6.0.3/7.0.2 下仍能通过（该 `Record` 索引签名场景存在宽松检查），但 `const p: Palette = frozen` 会报 TS4104。**`satisfies` 的通过不能用来证明 `readonly` 会被保留**。

`satisfies` 也能做「键的精确性」检查：

```ts
type Colors = 'red' | 'green' | 'blue';

const palette = {
  red: [255, 0, 0],
  green: '#00ff00',
  blue: [0, 0, 255],
  // @ts-expect-error 多出来的键会被 satisfies 抓到
  bleu: [0, 0, 255],
} satisfies Record<Colors, string | [number, number, number]>;
```

**边界/代价**：

- **不做运行时校验**：`JSON.parse` 返回 `any`，`any satisfies User` 永远通过：

```ts
interface User {
  name: string;
  age: number;
}
const data = JSON.parse('{"name": 1}') satisfies User; // 通过，但运行时 name 是 1
```

- **不阻止字面量拓宽**：`satisfies` 保留的是「推断类型」，普通对象属性仍会从 `'#05f'` 拓宽为 `string`；需要字面量时加 `as const`。
- **不替代注解**：如果调用方需要的是宽类型（例如导出 `Palette`），注解更合适；如果调用方需要窄类型，用 `satisfies`。
- **组合顺序**：`as const satisfies T` 是常见写法，但 `satisfies` 的通过不能证明 `readonly` 会保留：在该 `Record` 索引签名场景下，目标含可变元组时它可能宽松通过，而把结果直接赋给同一目标会报 TS4104（readonly 元组不能赋给可变元组）。目标里的元组/数组应声明为 `readonly`（如 `readonly [number, number, number]`），或者不要用 `as const`。

**实践/追问**：`satisfies` 的最佳场景是「配置表/路由表/主题表」：既要检查每个键值是否符合契约，又要让每个键保留具体类型。面试问「satisfies 和 as 区别」，答：`as` 是断言（不检查、改类型），`satisfies` 是校验（检查、不改类型）。

### 6.4 断言、`satisfies`、类型守卫、断言函数对比

| 手段 | 编译期检查 | 结果类型 | 运行时行为 | 适用 |
| --- | --- | --- | --- | --- |
| 类型注解 `const x: T = ...` | ✓（含 EPC） | 变成 `T` | 无 | 需要宽类型/契约 |
| `as T` | 仅重叠检查 | 变成 `T` | 无 | 已校验的边界、迁移旧代码 |
| `as unknown as T` | 无（绕过重叠） | 变成 `T` | 无 | 最后手段，需注释 |
| `satisfies T` | ✓（含 EPC） | 保留推断类型 | 无 | 配置表、保留窄类型 |
| 非空断言 `x!` | 去掉 nullish | 去掉 `null \| undefined` | 无 | 外部不变式 |
| 类型守卫 `x is T` | 返回值声明 | 收窄 | 有（返回 boolean） | 运行时判断 |
| 断言函数 `asserts x is T` | 声明 | 收窄后续代码 | 有（失败抛错） | 参数校验、前置条件 |

类型守卫和断言函数是「有运行时逻辑」的收窄，**完整机制见 [联合类型与收窄](union-narrowing-and-flow.md)**。断言函数必须显式标注返回类型，且调用点之后的收窄依赖它真的抛错；写错 guard 比 `as` 更隐蔽。

### 6.5 断言的风险与使用边界

**结论**：断言的本质是「把证明责任转移给程序员」。它不是类型转换，不是运行时校验，也不是文档；用错会把编译期错误变成运行时错误。

风险清单：

- `as` 掩盖数据结构不匹配（接口字段改名、后端返回 `null`）。
- `as unknown as T` 绕过所有检查，等于关掉这一段的类型系统。
- `!` 在 DOM/ref/Map 查询后滥用，空值在运行时才爆。
- `satisfies` 遇到 `any` 等于没检查；`JSON.parse` 是最大来源。
- 断言函数写错 guard，后续代码都被错误收窄。

**实践**：边界处先校验再断言；用 `unknown` 接外部数据；用 schema 库（zod/valibot）产出类型；CI 开 `strict`、`noUncheckedIndexedAccess`、`exactOptionalPropertyTypes`（按团队承受度）；lint 限制 `as`/`!`/`any`。

---

## 7. 结构化类型 vs 名义类型：为什么它们能互相赋值

### 7.1 结构化类型：只看成员

**结论**：TS 是结构化类型系统：只要源类型「至少拥有」目标类型要求的成员，就可以赋值，不管它们叫什么名字、有没有显式 `implements`。官方原话：「Type compatibility in TypeScript is based on structural subtyping. Structural typing is a way of relating types based solely on their members.」

```ts
interface Pet {
  name: string;
}
interface Dog {
  name: string;
  owner: string;
}

const dog: Dog = { name: 'Lassie', owner: 'Rudd' };
const pet: Pet = dog; // ok：Dog 有 Pet 的所有成员

// @ts-expect-error 字面量 fresh，owner 是多余属性
const pet2: Pet = { name: 'Lassie', owner: 'Rudd' };
```

注意最后一行：结构化类型允许 `Dog` 赋给 `Pet`（多余属性不阻碍变量赋值），但 fresh 字面量会触发 EPC。结构化是「成员兼容」，EPC 是「字面量 typo 检测」，两者不要混为一谈。

**边界/代价**：

- **意外兼容**：`Point { x, y }` 与 `Vector { x, y }` 可以互相赋值；`UserId` 与 `OrderId` 都是 `string`，可以互传。结构化系统没有「名义」保护。
- **空类型**：`{}` 接受一切非空值，`interface Empty {}` 也一样；这是结构化 + 空成员集的必然结果。
- **私有成员**：类如果有 `private`/`protected` 成员，兼容性会要求「来自同一个声明」，此时类近似名义类型；这也是模拟名义类型的一种手段（见 7.3）。
- **运行时不可见**：接口擦除后，`instanceof` 无法判断；结构化兼容只在编译期。

**实践/追问**：面试问「为什么 TS 是结构化类型」，答「类型兼容只看成员，不看名字/继承声明；这贴合 JS 的鸭子类型写法，但代价是意外兼容，需要品牌类型/私有字段补名义性」。

### 7.2 名义类型：Java/C# 的做法

**结论**：Java/C# 是名义类型：一个类只有显式 `implements`/`extends` 了某个接口/类，才算它的子类型；形状相同但没声明关系，不能赋值。

```java
// Java 伪代码：形状相同但没 implements，编译不过
interface Pet { String name(); }
class Dog { public String name() { return "Lassie"; } }
Pet p = new Dog(); // 错误：Dog 没有 implements Pet
```

TS 的结构化系统更贴近 JS 的写法（对象字面量、鸭子类型），但缺少「名义」保护。需要名义性时，有三种常见手段：

1. **品牌类型**（branded type）：交叉一个只存在于类型层的标记属性（见 7.3）。
2. **私有成员**：类里加 `private`/`protected` 字段，只有同一继承体系/同一类的实例才能兼容。
3. **`unique symbol` 标记**：接口里放一个 `readonly [brand]: true`，外部无法伪造（但 `as` 仍可绕过）。

### 7.3 品牌类型：用结构模拟名义

**结论**：品牌类型 = 基础类型 & 一个带 `unique symbol` 键的只读标记。两个品牌即使底层都是 `string`，也不能互相赋值；品牌属性在运行时不存在，零成本，但需要工厂函数/断言在边界处「打标」。

```ts
declare const UserIdBrand: unique symbol;
declare const OrderIdBrand: unique symbol;

type UserId = string & { readonly [UserIdBrand]: 'UserId' };
type OrderId = string & { readonly [OrderIdBrand]: 'OrderId' };

function toUserId(raw: string): UserId {
  // 真实项目里这里应先做格式校验
  return raw as UserId;
}

const id: UserId = toUserId('u1');
const plain: string = id; // 品牌可以退化成 string

// @ts-expect-error 普通 string 不是 UserId
const raw: UserId = 'u1';
// @ts-expect-error 两个品牌不兼容
const mixed: UserId = 'o1' as OrderId;
```

**边界/代价**：

- 品牌只在编译期；运行时就是普通字符串，JSON 序列化后品牌丢失，反序列化要重新校验/打标。
- `as UserId` 可以伪造品牌，所以品牌不能替代运行时校验；它只是防止「无意混用」。
- 品牌属性不存在于运行时，`Object.keys`/`JSON.stringify` 看不到；不要试图在运行时读它。
- 模板字面量品牌（如 `` `user-${string}` ``）可以表达格式约束，但仍然是编译期；细节见 [工具类型与类型模式](utility-types-and-type-patterns.md)。

**实践/追问**：品牌类型适合 ID、货币单位、已验证字符串、坐标系统等「底层类型相同但语义不同」的场景；工厂函数统一打标，避免到处 `as`。面试追问「品牌类型运行时存在吗」——不存在，纯编译期。

### 7.4 空对象类型 `{}` 的兼容陷阱

**结论**：`{}` 不是「空对象」，而是「非 `null`/`undefined` 的任意值」；函数、数字、字符串都能赋给它。更隐蔽的是，`{}` 类型的变量可以赋给 `object`（`tsc 7.0.2` 实测），因为可赋值性只看类型成员，不追溯「`{}` 可能来自原始值」。

```ts
const fn: {} = () => 1;
const num: {} = 42;
const str: {} = 'x';

function logMeta(meta: {}) {
  return Object.keys(meta); // 编译通过，但 meta 可能是 42
}
logMeta(42); // 运行时 Object.keys(42) 返回 []

declare const empty: {};
const asObject: object = empty; // 编译通过：类型层的洞
```

**边界/代价**：`{}` 作为参数类型等于放弃约束；`Object.keys(42)` 不报错但返回 `[]`，`meta.toString()` 可能被覆盖。`interface Empty {}` 同样接受一切非空值，ESLint 的 `no-empty-object-type` 就是拦这个。`object` 与 `Object` 也几乎可以互相赋值，尽管值集合不同。

**实践/追问**：用 `Record<string, unknown>` 表示字典，用 `object` 表示「非原始值」，用 `unknown` 表示「任意值」；不要把 `{}` 当「对象」用。面试问「`{}` 为什么能接收函数」，答「空成员集对任何非空值都 vacuously 成立；`{}` 的语义是「非 nullish」，不是「空对象」」。

---

## 8. 可赋值性与型变：协变、逆变、双变

### 8.1 可赋值性判定流程

**结论**：`S` 可赋给 `T`，大致按「特殊类型 → 空值 → 原始类型 → 对象成员 → 函数签名 → 索引签名/私有成员」的顺序判定；对象成员递归比较，函数参数按逆变/双变、返回值按协变。下面的流程图是简化版，细节以 checker 的 `isTypeAssignableTo`/`checkTypeAssignableTo` 为准。

```mermaid
flowchart TD
    A["源类型 S 赋给目标类型 T"] --> B{"S 是 any？"}
    B -- "是" --> B1{"T 是 never？"}
    B1 -- "是" --> NO["不允许"]
    B1 -- "否" --> YES["允许"]
    B -- "否" --> C{"T 是 any 或 unknown？"}
    C -- "是" --> YES
    C -- "否" --> D{"S 是 never？"}
    D -- "是" --> YES
    D -- "否" --> E{"涉及 null / undefined？"}
    E -- "是" --> E1{"strictNullChecks 且目标不接受 nullish？"}
    E1 -- "是" --> NO
    E1 -- "否" --> YES
    E -- "否" --> F{"S 是原始类型？"}
    F -- "是" --> F1{"与 T 同类或 T 是更宽的字面量联合？"}
    F1 -- "是" --> YES
    F1 -- "否" --> NO
    F -- "否" --> G["逐成员比较：属性、索引签名、调用签名"]
    G --> H{"所有必需成员都存在且可赋值？"}
    H -- "否" --> NO
    H -- "是" --> I{"是 fresh 字面量且有额外属性？"}
    I -- "是" --> NO
    I -- "否" --> J{"调用签名参数：strictFunctionTypes 且不是方法？"}
    J -- "是" --> K["参数逆变 + 返回值协变"]
    J -- "否" --> L["参数双变 + 返回值协变"]
    K --> M{"通过？"}
    L --> M
    M -- "是" --> YES
    M -- "否" --> NO
```

`undefined → void`、`never` 等特例没有画全，精确结论以第 5.1 节矩阵为准。

几个易错点：

- `any`/`unknown`/`never` 是特殊规则，先于结构比较。
- `strictNullChecks` 关闭时，`null`/`undefined` 走「可赋给一切」分支。
- fresh 字面量的 EPC 是**额外**检查，不是可赋值性本身；变量赋值不走这条。
- 函数参数的方向容易记反：**参数逆变**（target 的参数类型要能赋给 source 的参数类型），**返回值协变**（source 的返回值要能赋给 target 的返回值）。
- 方法参数是双变，不遵循 `strictFunctionTypes` 的逆变规则（见 8.5）。

### 8.2 属性协变

**结论**：对象属性按协变检查：`{ a: Dog }` 可以赋给 `{ a: Animal }`。这对只读属性是安全的，但 TS 对**可变属性**也这么检查，于是留下写入漏洞。

```ts
interface Animal {
  name: string;
}
interface Dog extends Animal {
  bark(): void;
}

interface Kennel {
  dog: Dog;
}

declare const kennel: Kennel;
const box: { dog: Animal } = kennel; // 协变：Dog 可赋给 Animal
box.dog = { name: 'cat' };           // 编译通过，但 kennel.dog 现在没有 bark
```

**机制**：结构比较只看「`Kennel.dog` 是否可赋给目标 `dog`」，`Dog` 有 `Animal` 的所有成员，所以通过。TS 没有对可变属性做不变（invariant）检查，因为那会拒绝大量常见写法（例如把 `Dog` 放进 `Animal` 容器）。

**边界/代价**：这是 TS 明确接受的不健全点，官方文档也承认「TypeScript's type system allows certain operations that can't be known at compile-time to be safe… it is said to not be 'sound'」。要避免，用 `readonly dog: Dog` 或让容器只读；但 `readonly` 不参与可赋值性，仍可能被别名绕过。

**实践/追问**：面试问「属性协变有什么坑」，答「可变属性协变会允许把父类型写进子类型槽位；TS 为了兼容常见写法选择不健全，读多写少的场景可接受，写入敏感的场景用 `readonly`/不可变数据/品牌类型」。

### 8.3 数组协变与运行时坑

**结论**：TS 把 `T[]` 当作协变：`Dog[]` 可以赋给 `Animal[]`。但数组是可变的，`Animal[]` 的 `push` 可以塞进 `Cat`，于是 `Dog[]` 里混入了非 `Dog`，运行时访问 `bark` 就是 `undefined`。

```ts
interface Animal {
  name: string;
}
interface Dog extends Animal {
  bark(): string;
}

const dogs: Dog[] = [{ name: 'rex', bark: () => 'woof' }];
const animals: Animal[] = dogs;          // 协变
animals.push({ name: 'cat' });           // 编译通过
// 运行时：dogs.length === 2，dogs[1].bark 是 undefined
```

实测（`tsc 7.0.2 --strict` 编译后 Node 运行）：

```text
length 2
second has bark? undefined
cat
```

**为什么允许**：JS 数组在运行时没有元素类型，TS 为了贴合常见写法（把 `Dog[]` 传给接受 `Animal[]` 的函数）选择协变；而 `Array<T>` 的 `push` 是**方法**，方法参数双变（见 8.5），所以 `Dog[]` 到 `Animal[]` 的赋值不会被 `strictFunctionTypes` 拦下。这是「方法双变」存在的重要理由之一。

**修复/缓解**：

```ts
const roAnimals: readonly Animal[] = dogs; // 只读数组
// @ts-expect-error readonly 数组没有 push
roAnimals.push({ name: 'cat' });
```

- 入参用 `readonly T[]`/`ReadonlyArray<T>`，禁止被调用方写入。
- 不要共享可变数组；需要副本时 `[...dogs]`，但副本仍是 `Dog[]`，协变问题还在。
- 运行时 `Object.freeze` 可兜底，但只冻结数组本身，元素仍可变，且有性能成本。
- 不要指望 `noUncheckedIndexedAccess` 修这个问题——它只影响读取时的 `undefined`，不影响写入。

**实践/追问**：这是「型变规则导致运行时坑」的标准案例。面试答「数组协变 + push 不安全；`readonly` 数组可以阻止写入；根本原因是 JS 数组运行时无类型 + 方法参数双变」。

### 8.4 函数参数逆变

**结论**：在 `strictFunctionTypes` 下，函数类型参数按**逆变**检查：`(a: Animal) => void` 可以赋给 `(a: Dog) => void`（因为能处理所有 Animal 的函数当然能处理 Dog），反过来不行。返回值按**协变**：返回 `Dog` 的函数可以赋给返回 `Animal` 的函数。

```ts
declare let fAnimal: (a: Animal) => void;
declare let fDog: (d: Dog) => void;

// @ts-expect-error 参数逆变：fDog 只能处理 Dog，不能当 Animal 处理器
fAnimal = fDog;
fDog = fAnimal; // ok：fAnimal 能处理所有 Animal，当然能处理 Dog

declare let rDog: () => Dog;
declare let rAnimal: () => Animal;
rAnimal = rDog; // ok：返回值协变
// @ts-expect-error 返回值不能从 Animal 缩到 Dog
rDog = rAnimal;
```

**记忆法**：把函数看成「消费者」——参数是输入，越宽越安全；返回值是输出，越窄越安全。所以参数逆变（宽接受窄）、返回值协变（窄产出宽）。

**边界/代价**：`strictFunctionTypes` 只作用于**函数类型位置**（type alias、接口里的函数属性、回调参数），不作用于方法声明（见 8.5）。关闭它时，函数参数按双变检查，`fAnimal = fDog` 也能过，但这是不健全的。

### 8.5 方法参数双变（bivariance）与 bivarianceHack

**结论**：方法声明（`foo(x: T): void`）的参数即使在 `strictFunctionTypes` 下也是**双变**的：`Dog` 方法和 `Animal` 方法可以互相赋值。函数属性（`foo: (x: T) => void`）则严格按逆变检查。

```ts
interface PropArray<T> {
  push: (...items: T[]) => number;
}
interface MethArray<T> {
  push(...items: T[]): number;
}

declare const pd: PropArray<Dog>;
// @ts-expect-error 函数属性位置：参数逆变
const pa: PropArray<Animal> = pd;

declare const md: MethArray<Dog>;
const ma: MethArray<Animal> = md; // ok：方法参数双变
```

**为什么**：TS 2.6 发布说明明确写了：「The stricter checking applies to all function types, except those originating in method or constructor declarations. Methods are excluded specifically to ensure generic classes and interfaces (such as `Array<T>`) continue to mostly relate covariantly.」如果 `Array<T>` 的 `push` 按逆变检查，`Dog[]` 就不能赋给 `Animal[]`，大量现有代码会崩；方法双变是对「数组协变 + JS 生态」的妥协。

**bivarianceHack**：当你需要「方法式双变」但又想把它抽成独立类型时，可以借助方法语法 + 索引访问：

```ts
interface EventLike {
  type: string;
}
interface MouseEventLike extends EventLike {
  x: number;
}

type BivariantHandler<E> = {
  bivarianceHack(event: E): void;
}['bivarianceHack'];

declare const mouse: BivariantHandler<MouseEventLike>;
const eventHandler: BivariantHandler<EventLike> = mouse; // ok
const back: BivariantHandler<MouseEventLike> = eventHandler; // ok
```

这个模式在 React 的事件 handler 类型里很常见（`bivarianceHack` 的命名就来自社区），目的是让「更具体的 handler」能赋给「更宽的 handler 类型」，同时保留方法语法的双变。

**边界/代价**：双变是不健全的——一个只接受 `Dog` 的方法被当成 `Animal` 方法调用时，可能收到 `Cat`。它存在是为了兼容 `Array<T>`、DOM 事件、类层次等现实代码；不要在新 API 里主动依赖双变，除非你确实需要「宽进窄出」的灵活性。

**实践/追问**：面试问「为什么方法参数是双变」，答「`strictFunctionTypes` 只对函数类型位置生效；方法被排除是为了让 `Array<T>` 等泛型容器保持协变，否则 `Dog[]` 不能赋给 `Animal[]`，生态大量代码会破」。再补一句「需要严格检查时，把方法写成函数属性」。

### 8.6 `readonly` 属性为什么「双向可赋」

**结论**：`readonly` 只是「禁止通过这个引用写」的编译期标记，TS 在可赋值性检查中**完全忽略属性的 `readonly` 修饰符**，所以 `{ readonly a: number }` 与 `{ a: number }` 可以互相赋值。数组/元组是例外：`readonly T[]` 不能赋给 `T[]`。

```ts
interface RO {
  readonly id: number;
}
interface RW {
  id: number;
}
declare const ro: RO;
declare const rw: RW;

const a: RW = ro; // ok
const b: RO = rw; // ok
```

**为什么**：官方 Handbook 说得很直白：「TypeScript doesn't factor in whether properties on two types are `readonly` when checking whether those types are compatible, so `readonly` properties can also change via aliasing.」原因是别名无处不在：即使源类型是只读的，别处可能还有一个可变引用指向同一个对象；类型系统无法可靠追踪，所以干脆不把 `readonly` 纳入可赋值性。数组例外是因为 `readonly T[]` 的方法集不同（没有 `push`/下标写），可以在类型层面安全地拒绝。

**边界/代价**：`readonly` 是「意图声明」，不是「不可变保证」。把只读对象交给可变引用后，对方写它，原引用也会看到变化；`Readonly<T>` 是浅层，嵌套仍可变；运行时 `Object.freeze` 才能兜底（也只冻结第一层）。

**实践/追问**：面试问「readonly 为什么双向可赋」，答「readonly 不参与可赋值性，官方明确接受别名导致的可变；数组/元组例外，因为方法集不同」。再补「需要真不可变用 `Object.freeze`/不可变数据，别只靠 `readonly`」。

### 8.7 显式型变标注 `in` / `out`

**结论**：TS 4.7 起可以在类型参数上写 `in`/`out` 标注；它不是注释，编译器会**校验标注与实际使用是否一致**，并把它纳入可赋值性判断。`out` 表示协变，`in` 表示逆变，`in out` 表示不变（invariant）。

```ts
type Cov<out T> = () => T;
type Inv<in out T> = () => T;
type Contra<in T> = (x: T) => void;

declare const covDog: Cov<'dog'>;
const covString: Cov<string> = covDog; // ok：协变

declare const invDog: Inv<'dog'>;
// @ts-expect-error in out 使 T 不变
const invString: Inv<string> = invDog;

declare const contraString: Contra<string>;
const contraDog: Contra<'dog'> = contraString; // ok：逆变

// @ts-expect-error T 只出现在输出位置，in 标注与实际使用不一致
type BadIn<in T> = () => T;
```

**边界/代价**：标注写错会报错；`in out` 会阻止原本可用的协变赋值，不要无脑加。标注只对类型别名/接口/类等声明有效，函数类型参数本身不能标注；它和 `strictFunctionTypes` 是两套机制——方法参数双变仍然存在，显式 `in out` 才会强制不变。别把 `in`/`out` 当成「给读者的提示」。

**实践/追问**：需要表达「生产者协变、消费者逆变」时可以用标注锁定意图，但大多数业务类型靠结构推断即可；只有在你发现推断方向不符合预期、或要防止协变赋值时，才显式标注并接受它带来的限制。

### 8.8 可选属性与 `exactOptionalPropertyTypes`

**结论**：默认（EOPT 关闭）下，`a?: string` 被当作 `a?: string | undefined`：可以省略，也可以显式写 `undefined`。EOPT 打开后，`?` 严格表示「可以不存在」，显式写 `undefined` 不再允许；`{ a?: string }` 与 `{ a: string | undefined }` 也不再双向兼容。

| 赋值方向 | EOPT 关闭 | EOPT 打开 |
| --- | --- | --- |
| `{}` → `{ a?: string }` | ✓ | ✓ |
| `{ a: undefined }` → `{ a?: string }` | ✓ | ✗（TS2375） |
| `{ a: string \| undefined }` → `{ a?: string }` | ✓ | ✗ |
| `{ a?: string }` → `{ a: string \| undefined }` | ✗（目标要求键存在） | ✗ |
| 读取 `p.a` | `string \| undefined` | `string \| undefined` |

```ts
interface P {
  a?: string;
}
interface Q {
  a: string | undefined;
}

const p1: P = {};                  // ok
const p2: P = { a: undefined };    // EOPT 关闭 ok；打开报错

declare const p: P;
// @ts-expect-error 可选属性读取仍是 string | undefined
const s: string = p.a;

declare const q: Q;
const p3: P = q;                   // EOPT 关闭 ok；打开报错
// @ts-expect-error 目标要求 a 必须存在
const q2: Q = p;
```

**边界/代价**：EOPT 能抓住「用 `undefined` 表示缺失」的 bug，但需要改大量代码（尤其是可选字段显式赋 `undefined` 的写法）；它不属于 `strict`，默认关闭。开启前先确保 `strictNullChecks` 打开（EOPT 依赖它）。注意：`{ a?: string }` 赋给 `{ a: string | undefined }` 在**任何 EOPT 设置下都报错**（可选不能赋给必需），这是与 EOPT 无关的独立规则。

**实践/追问**：API 契约里「字段缺失」和「字段为 null」是不同语义；需要精确表达时用 EOPT + `?:`，或者统一用 `| null` 表示「存在但为空」。序列化/反序列化时要确认 `undefined` 是否被 JSON 丢弃。

---

## 9. 顶层与底层的直觉：`unknown`、`never` 与 `strictFunctionTypes` 的作用域

### 9.1 `unknown` 是顶类型，`never` 是底类型

**结论**：把类型系统想成一个偏序集：`unknown` 在最上面（所有类型都可赋给它），`never` 在最下面（它可赋给所有类型）。`any` 不是严格的顶/底，而是「关闭检查的逃生门」：可赋给除 `never` 外的所有类型，所有类型也可赋给它。

| 类型 | 位置 | 谁能赋给它 | 它能赋给谁 | 运行时值 |
| --- | --- | --- | --- | --- |
| `unknown` | 顶类型 | 所有类型 | `unknown`、`any` | 任意值 |
| `never` | 底类型 | 只有 `never`（`any` 也不行） | 所有类型 | 没有值 |
| `any` | 逃生门 | 所有类型 | 除 `never` 外的所有类型 | 任意值 |
| `void` | 特殊 | `undefined`、`never`、`any`、`void` 自身 | `any`、`unknown`、`void` 自身 | `undefined` |
| `{}` | 非空值 | 所有非 `null`/`undefined` 值 | `{}`、`object`、`Object`、`unknown`、`any` | 任意非空值 |

常见误解：

- 「`any` 是底类型，所以能赋给 `never`」——错，`any → never` 报错（实测）。
- 「`never` 是 `void` 的一种」——错，`void` 有返回值但被忽略，`never` 表示不返回。
- 「`unknown` 等于 `{}`」——错，`unknown` 可能是 `null`/`undefined`，不能赋给 `{}`。
- 「`Object` 等于 `object`」——值集合不同，但可赋值性几乎互通，见 5.7。

**实践/追问**：面试问「TS 的顶类型和底类型」，答 `unknown` 顶、`never` 底，再补「`any` 不是严格底类型，不能赋给 `never`；`void` 也不是底类型」。这个细节能区分「背过八股」和「真编译过」。

### 9.2 `strictFunctionTypes` 只作用于函数类型位置

**结论**：`strictFunctionTypes` 让**函数类型位置**的参数按逆变检查；**方法声明**仍然双变。这个区分是 TS 2.6 刻意设计的，不是遗漏。

| 位置 | 参数检查 | 返回值 | 例子 |
| --- | --- | --- | --- |
| 函数类型别名 | 逆变（SFT 开） | 协变 | `type F = (a: Animal) => void` |
| 接口里的函数属性 | 逆变（SFT 开） | 协变 | `{ handler: (e: Event) => void }` |
| 方法声明 | **双变** | 协变 | `{ handle(e: Event): void }` |
| 回调参数 | 逆变（SFT 开） | 协变 | `forEach((x: T) => void)` |
| 构造函数参数 | 不在本文展开 | — | 另有规则 |

```ts
interface Handler {
  handle(a: Animal): void; // 方法：双变
}
interface DogHandler {
  handle(a: Dog): void;
}

declare let hAnimal: Handler;
declare let hDog: DogHandler;

hAnimal = hDog; // ok
hDog = hAnimal; // ok

interface StrictHandler {
  handle: (a: Animal) => void; // 函数属性：逆变
}
interface StrictDogHandler {
  handle: (a: Dog) => void;
}
declare let sAnimal: StrictHandler;
declare let sDog: StrictDogHandler;
// @ts-expect-error 函数属性位置：参数逆变
sAnimal = sDog;
```

**实践/追问**：需要严格检查时，把方法写成函数属性（`handle: (e: Event) => void`）；需要双变兼容时，保留方法语法或用 `bivarianceHack`。不要以为开了 `strictFunctionTypes` 就「所有函数参数都逆变」——方法例外是高频追问。

---

## 10. 编译选项对语义的影响：strict 家族与两个「额外开关」

### 10.1 strict 家族

TS 6.0/7.0 的 `strict` 默认为 `true`（5.x 默认 `false`，需要显式开）。7.0 的 `strict` 家族共 **9 项**：`alwaysStrict`、`strictNullChecks`、`strictFunctionTypes`、`strictBindCallApply`、`strictPropertyInitialization`、`noImplicitAny`、`noImplicitThis`、`useUnknownInCatchVariables`、`strictBuiltinIteratorReturn`。其中 `alwaysStrict` 从 6.0 起恒开（7.0 设 `false` 是硬错误），`strictBuiltinIteratorReturn` 从 5.6 起纳入 `strict`。

| 选项 | 6.0/7.0 默认 | 属于 `strict` | 作用 | 关闭后的语义 |
| --- | --- | --- | --- | --- |
| `strict` | `true` | — | 总开关 | 5.x 默认关闭，老代码可能大量报错 |
| `alwaysStrict` | `true` | ✓（6.0 起恒开） | 输出 `"use strict"`、按严格模式解析 | 5.x 可关闭；6.0 起不可关闭，7.0 设 `false` 为错误 |
| `strictNullChecks` | `true` | ✓ | `null`/`undefined` 独立 | 可赋给一切；可选属性读取不带 `undefined` |
| `strictFunctionTypes` | `true` | ✓ | 函数类型参数逆变 | 参数双变 |
| `noImplicitAny` | `true` | ✓ | 隐式 `any` 报错 | 隐式 `any` 放行 |
| `useUnknownInCatchVariables` | `true` | ✓ | `catch (e)` 是 `unknown` | `catch (e)` 是 `any` |
| `strictPropertyInitialization` | `true` | ✓ | 类字段必须初始化（依赖 `strictNullChecks`） | 未初始化字段不报错 |
| `strictBindCallApply` | `true` | ✓ | `bind`/`call`/`apply` 参数检查 | 参数不检查 |
| `noImplicitThis` | `true` | ✓ | 隐式 `this` 报错 | `this` 是 `any` |
| `strictBuiltinIteratorReturn` | `true` | ✓（5.6 起） | 内建迭代器 `next().value` 含 `undefined` | 内建迭代器的 `TReturn` 变 `any`，读取退化为 `any` |
| `exactOptionalPropertyTypes` | **`false`** | ✗ | `?` 精确语义 | `?` 自动加 `\| undefined` |
| `noUncheckedIndexedAccess` | **`false`** | ✗ | 索引读取加 `undefined` | 索引读取是 `T` |

7.0 默认 `strict` 下，`[1].values().next().value` 的类型是 `number | undefined`；`--strictBuiltinIteratorReturn false` 时退化为 `any`。前者会让「迭代器一定返回元素」的假设在类型层面暴露出来。

两个「额外开关」默认关闭，因为它们会大量报错：

- `exactOptionalPropertyTypes`：要求 `?` 精确表示「可缺失」，显式 `undefined` 不允许；需要 `strictNullChecks`。
- `noUncheckedIndexedAccess`：数组/索引签名读取变成 `T | undefined`，连 `for (let i = 0; i < arr.length; i++)` 都要额外检查。

### 10.2 同一声明在不同选项下的结果

| 声明/表达式 | 默认（`strict`） | 改一个选项 | 结果 |
| --- | --- | --- | --- |
| `const s: string = null` | 报错 | `--strictNullChecks false` | 通过 |
| `function f(x) {}` | 报错（隐式 any） | `--noImplicitAny false` | 通过 |
| `fAnimal = fDog` | 报错（参数逆变） | `--strictFunctionTypes false` | 通过 |
| `const p: P = { a: undefined }`（`a?: string`） | 通过 | `--exactOptionalPropertyTypes` | 报错 |
| `const s: string = arr[0]` | 通过 | `--noUncheckedIndexedAccess` | 报错（`string \| undefined`） |
| `catch (e) { e.message }` | 报错（`e` 是 `unknown`） | `--useUnknownInCatchVariables false` | 通过（`e` 是 `any`） |
| `const p3: P = q`（`P.a?: string`，`Q.a: string \| undefined`） | 通过 | `--exactOptionalPropertyTypes` | 报错 |

示例（每段单独编译，选项已标注）：

```ts
// tsc 7.0.2 --strict
// @ts-expect-error strictNullChecks：null 不能赋给 string
const a: string = null;

// @ts-expect-error noImplicitAny：参数隐式 any
function f(x) {
  return x;
}

try {
  throw new Error('x');
} catch (e) {
  // @ts-expect-error useUnknownInCatchVariables：catch 变量是 unknown
  e.message;
}
```

```ts
// tsc 7.0.2 --strict --noUncheckedIndexedAccess
// @ts-expect-error arr[0] 是 string | undefined
const s: string = ([] as string[])[0];
```

```ts
// tsc 7.0.2 --strict --exactOptionalPropertyTypes
// @ts-expect-error 显式 undefined 不允许
const p: { a?: string } = { a: undefined };
```

**边界/代价**：`strict` 默认 `true` 是 6.0 的破坏性变化；从 5.x 升级时，很多「能跑」的代码会突然报错，尤其是 `null` 赋值、隐式 `any`、`catch` 变量。EOPT/NUIA 更激进，建议新项目直接开，老项目逐步开（先修一个目录/包）。`strictPropertyInitialization` 依赖 `strictNullChecks`，关闭后者时它无效。

**实践/追问**：面试问「strict 包含哪些」，答 9 项（null checks、function types、noImplicitAny、catch unknown、property initialization、alwaysStrict、builtin iterator return 等），再补「EOPT 和 NUIA 不属于 strict」。问「为什么 EOPT/NUIA 不默认开」，答「会大量报错，生态迁移成本高，官方选择 opt-in」。

---

## 11. 边界与代价：意外兼容、断言与型变坑

### 11.1 结构化类型带来的「意外兼容」

**结论**：结构化类型让「形状相同、语义不同」的类型可以互相赋值，这是它最大的便利，也是最大的风险。

典型场景：

- `Point { x: number; y: number }` 与 `Vector { x: number; y: number }` 互传。
- `UserId = string` 与 `OrderId = string` 互传，订单 ID 传进用户接口。
- `Celsius = number` 与 `Fahrenheit = number` 互传，温度算错。
- 两个不同领域的 DTO 恰好字段相同（`{ id, name }`），被误用。
- `{}` / `object` / `Object` 互相赋值，丢约束。

**缓解**：

1. 品牌类型（7.3）区分语义。
2. 私有字段/`unique symbol` 标记让类/接口近似名义。
3. 在边界做运行时校验（字段名、格式、范围），不要只靠类型。
4. 公共 API 用明确的领域类型，不要到处传裸 `string`/`number`。

### 11.2 断言掩盖错误

**结论**：`as`、`!`、双重断言都是「让编译器别管」，它们不会修复数据，只会把错误推迟到运行时。

```ts
interface ApiUser {
  id: string;
  name: string;
}

async function loadUser() {
  // 后端实际返回 { id: 1, nickname: 'a' }
  const user = (await fetch('/api/user').then(r => r.json())) as ApiUser;
  user.name.toUpperCase(); // 运行时 undefined.toUpperCase() → TypeError
}
```

**治理**：

- 外部数据先 `unknown`，再用 schema 校验，校验后由 schema 推导类型（`z.infer`）。
- 限制 `as`/`!` 的使用范围，lint 规则（`@typescript-eslint/consistent-type-assertions`、`no-non-null-assertion`）。
- Code review 里追问「这个断言凭什么成立」；没有运行时依据就改成校验。
- `satisfies` + `any` 不等于校验；`JSON.parse` 的结果必须校验。

### 11.3 `satisfies` 不能替代运行时校验

**结论**：`satisfies` 只检查静态类型；当表达式是 `any`（`JSON.parse`、`fetch().json()`、Axios 响应）时，检查恒通过。它不能替代 schema 校验。

```ts
const payload = JSON.parse(localStorage.getItem('user') ?? '{}') satisfies {
  id: string;
  name: string;
};
// payload 通过编译，但 localStorage 里可能是 { id: 1 } 或 null
```

**实践**：I/O 边界用 `unknown` + zod/valibot/io-ts；`satisfies` 用于「编译期已知的配置对象」，不用于「运行时未知的数据」。运行时校验与类型推导的衔接见 [运行时边界与校验](runtime-boundary-and-validation.md)。

### 11.4 型变规则导致的运行时坑

**结论**：TS 的型变规则在几个地方是不健全的，编译通过不代表运行时安全：

| 坑 | 编译期 | 运行时 | 缓解 |
| --- | --- | --- | --- |
| 数组协变 + `push` | `Dog[]` → `Animal[]` 通过 | `Dog[]` 里混入 `Cat`，`bark` 是 `undefined` | `readonly Animal[]`、不共享可变数组 |
| 可变属性协变 | `{ dog: Dog }` → `{ dog: Animal }` 通过 | 目标写入 `Animal`，源对象失去 `bark` | `readonly` 属性、不可变数据 |
| 方法参数双变 | 窄参数方法赋给宽参数方法 | 宽调用传入不兼容值 | 函数属性 + `strictFunctionTypes` |
| `readonly` 双向可赋 | 只读对象赋给可变引用 | 可变引用写入，原引用看到变化 | 运行时不可变/复制 |
| `{}` 接收原始值 | `{}` 参数接受 `42` | `Object.keys(42)` 等行为异常 | 用 `object`/`Record`/`unknown` |

这些不是 bug，而是 TS 为了贴合 JS 生态做的取舍；官方文档明确说类型系统「not sound」。工程上要知道边界在哪，别把编译通过当成运行时正确。

### 11.5 类型擦除带来的能力边界

**结论**：类型擦除意味着运行时没有反射：不能 `instanceof` 接口、不能 `new T()`、不能枚举泛型参数、不能根据类型做序列化/反序列化。

| 想做 | 能不能 | 替代方案 |
| --- | --- | --- |
| `instanceof User`（接口） | ✗ | 判别联合 + 运行时字段检查、schema |
| `new T()`（泛型） | ✗ | 传入构造器 `new (...args) => T` |
| 在运行时枚举类型键 | ✗ | 运行时对象 + `keyof` 类型 |
| 根据类型自动反序列化 | ✗ | schema/解码器（zod、io-ts） |
| 运行时判断泛型参数 | ✗ | 显式传入 tag/构造器 |
| `enum` 反射 | 部分 | `enum` 有运行时对象；`const enum` 内联后没有 |

### 11.6 类型性能与编译成本

**结论**：类型系统不是免费的。深层条件类型、递归映射、巨大联合、交叉展开都会增加 checker 工作量；`interface` vs `type` 的性能差异没有官方基准，不能量化断言。

- 深层递归类型（JSON、路径解析、ORM 模型）容易触发「Type instantiation is excessively deep」。
- 巨大联合（成百上千个字面量）会让比较/收窄变慢。
- 交叉类型嵌套过深会展开成大量成员，错误信息也变得不可读。
- `satisfies` 需要推断 + 校验，是否有可测量的性能代价没有官方基准，按可读性优先，不要为想象中的性能牺牲类型安全。
- TS 7.0 官方称典型全量构建快 8~12 倍（Go 原生实现），但这是整体数字，不是 `interface`/`type` 的对照；类型性能排查用 `tsc --generateTrace`，见 [tsconfig、构建与类型性能](tsconfig-build-and-type-performance.md)。

---

## 12. 高频追问集

**Q1：`interface` 和 `type` 怎么选？**

期望答案：两者大多数场景可互换。`interface` 支持声明合并、模块增强、`extends`/`implements`，错误信息通常更可读，适合公共 API/对象契约；`type` 能声明联合、交叉、元组、条件、映射、模板字面量、原始别名、`typeof` 别名，适合类型运算。官方启发式：「use `interface` until you need to use features from `type`」。不要断言「interface 性能一定更好」，没有官方基准。

**Q2：`any` 和 `unknown` 的区别？**

期望答案：`any` 关闭检查，可赋给除 `never` 外所有类型，任何类型也可赋给它，操作不报错，会传染；`unknown` 是顶类型，所有类型可赋给它，但它只能赋给 `unknown`/`any`，操作前必须收窄。I/O 边界用 `unknown` + schema，旧代码迁移才用 `any`。

**Q3：`never` 有什么用？**

期望答案：底类型，表示「没有值/不可能发生」。用途：穷尽检查（`assertNever`）、不可能状态、条件类型过滤（`Exclude`/`NonNullable`）、永远抛错的函数。注意 `never` 不是 `void`；`any` 不能赋给 `never`。

**Q4：`satisfies` 和 `as` 的区别？**

期望答案：`as` 是断言，只做「足够重叠」检查，结果类型变成目标类型，可以撒谎；`satisfies` 是校验，检查表达式是否满足目标类型（含多余属性检查），但不改变推断类型，保留窄类型。`satisfies` 不做运行时校验，`any` 表达式会直接通过。

**Q5：为什么说 TS 是结构化类型？**

期望答案：兼容性只看成员，不看名字/显式继承声明；`Dog { name, owner }` 可以赋给 `Pet { name }`，多余属性在变量赋值时被忽略。代价是「形状相同、语义不同」的类型会意外兼容；用品牌类型、私有字段、运行时校验补名义性。

**Q6：`strictFunctionTypes` 为什么方法参数是双变？**

期望答案：TS 2.6 的 `strictFunctionTypes` 只对函数类型位置做逆变检查，方法/构造声明被排除；官方理由是让 `Array<T>` 等泛型容器保持协变（否则 `Dog[]` 不能赋给 `Animal[]`，大量代码会破）。代价是不健全：只接受 `Dog` 的方法可能被当成 `Animal` 方法调用。需要严格检查时把方法写成函数属性。

**Q7：`readonly` 为什么双向可赋？**

期望答案：`readonly` 不参与可赋值性检查，官方明确接受「别名可能导致只读对象被修改」；`readonly` 只是编译期意图，不是不可变保证。数组/元组例外：`readonly T[]` 不能赋给 `T[]`，因为方法集不同。需要真不可变用 `Object.freeze`/不可变数据。

**Q8：`{}` 为什么能接收函数/数字？**

期望答案：`{}` 是「空成员集」，不是「空对象」；任何非 `null`/`undefined` 值都至少满足零个成员，所以函数、数字、字符串都能赋给它。`object` 才是「非原始值」，`Object` 是「有 `Object` 成员的非空值」。`{}` 作为参数类型等于放弃约束，建议用 `object`/`Record<string, unknown>`/`unknown`。

**Q9：为什么 `Dog[]` 能赋给 `Animal[]`？有什么坑？**

期望答案：数组协变；`Array<T>` 的 `push` 是方法，方法参数双变，所以 `strictFunctionTypes` 不拦。坑是 `Animal[]` 可以 `push` 一个 `Cat`，原 `Dog[]` 里混入非 `Dog`，运行时访问 `bark` 得到 `undefined`。缓解：入参用 `readonly Animal[]`，不共享可变数组；这是 TS 明确接受的不健全点。

**Q10：`unknown` 是顶类型、`never` 是底类型，那 `any` 呢？**

期望答案：`any` 不是严格的顶/底，而是「关闭检查」：可赋给除 `never` 外所有类型，所有类型也可赋给它；`any → never` 会报错（实测）。`unknown` 可赋给 `unknown`/`any`；`never` 可赋给所有类型，但只有 `never` 能赋给 `never`。`void` 也不是底类型。

**Q11：`as const` 和 `satisfies` 怎么配合？**

期望答案：`as const` 阻止字面量拓宽、把对象属性/数组变只读；`satisfies` 做校验但保留推断类型。需要「校验 + 字面量」时写 `as const satisfies T`；目标中的元组/数组要声明为 `readonly`，否则 `readonly` 元组不能赋给可变元组（TS4104）；`satisfies` 通过不代表 `readonly` 被保留。

**Q12：`strict` 包含哪些？EOPT/NUIA 为什么不在里面？**

期望答案：7.0 的 `strict` 共 9 项：`alwaysStrict`、`strictNullChecks`、`strictFunctionTypes`、`strictBindCallApply`、`strictPropertyInitialization`、`noImplicitAny`、`noImplicitThis`、`useUnknownInCatchVariables`、`strictBuiltinIteratorReturn`。6.0/7.0 默认 `true`，5.x 默认 `false`；`alwaysStrict` 从 6.0 起恒开，`strictBuiltinIteratorReturn` 从 5.6 起纳入。`exactOptionalPropertyTypes` 和 `noUncheckedIndexedAccess` 不属于 `strict`，默认关闭，因为它们会大量报错、迁移成本高；新项目建议开，老项目逐步开。

---

## 参考资料

**官方 Handbook / 文档**

- Optional Properties：<https://www.typescriptlang.org/docs/handbook/2/objects.html#optional-properties>
- `readonly` Properties：<https://www.typescriptlang.org/docs/handbook/2/objects.html#readonly-properties>
- Excess Property Checks：<https://www.typescriptlang.org/docs/handbook/2/objects.html#excess-property-checks>
- Type Compatibility（结构化类型、函数参数双变、`any`/`unknown`/`never`/`void` 规则）：<https://www.typescriptlang.org/docs/handbook/type-compatibility.html>
- Function Parameter Bivariance：<https://www.typescriptlang.org/docs/handbook/type-compatibility.html#function-parameter-bivariance>
- Declaration Merging（interface/namespace/function/enum/class 合并与重载顺序）：<https://www.typescriptlang.org/docs/handbook/declaration-merging.html>
- Everyday Types — Differences Between Type Aliases and Interfaces：<https://www.typescriptlang.org/docs/handbook/2/everyday-types.html#differences-between-type-aliases-and-interfaces>
- tsconfig `strict`：<https://www.typescriptlang.org/tsconfig#strict>
- tsconfig `alwaysStrict`：<https://www.typescriptlang.org/tsconfig#alwaysStrict>
- tsconfig `strictBuiltinIteratorReturn`：<https://www.typescriptlang.org/tsconfig#strictBuiltinIteratorReturn>
- tsconfig `exactOptionalPropertyTypes`：<https://www.typescriptlang.org/tsconfig#exactOptionalPropertyTypes>
- tsconfig `noUncheckedIndexedAccess`：<https://www.typescriptlang.org/tsconfig#noUncheckedIndexedAccess>

**Release Notes（版本归属与行为）**

- TS 2.2 — `object` 类型：<https://www.typescriptlang.org/docs/handbook/release-notes/typescript-2-2.html>
- TS 2.6 — `strictFunctionTypes`、方法双变、`Array<T>` 协变：<https://www.typescriptlang.org/docs/handbook/release-notes/typescript-2-6.html>
- TS 3.0 — `unknown` 顶类型：<https://www.typescriptlang.org/docs/handbook/release-notes/typescript-3-0.html>
- TS 3.4 — `as const`：<https://www.typescriptlang.org/docs/handbook/release-notes/typescript-3-4.html>
- TS 4.1 — `noUncheckedIndexedAccess`：<https://www.typescriptlang.org/docs/handbook/release-notes/typescript-4-1.html>
- TS 4.4 — `exactOptionalPropertyTypes`：<https://www.typescriptlang.org/docs/handbook/release-notes/typescript-4-4.html>
- TS 4.7 — Optional Variance Annotations for Type Parameters：<https://www.typescriptlang.org/docs/handbook/release-notes/typescript-4-7.html#optional-variance-annotations-for-type-parameters>
- TS 4.9 — `satisfies`：<https://www.typescriptlang.org/docs/handbook/release-notes/typescript-4-9.html>
- TS 5.6 — Strict Builtin Iterator Checks：<https://www.typescriptlang.org/docs/handbook/release-notes/typescript-5-6.html#strict-builtin-iterator-checks-and---strictbuiltiniteratorreturn>

**实现与运行时**

- 声明文件：`lib.es5.d.ts` 中的 `interface Object`、`type Record<K extends keyof any, T>`、`type Readonly<T>`、`interface ReadonlyArray<T>`；`lib.es2015.*.d.ts` 中的 `Symbol`/`Promise` 等。
- 编译器源码锚点（5.x/6.0）：`src/compiler/checker.ts` 的 `isTypeAssignableTo`、`checkTypeAssignableTo`；TS 7.0 为 Go 实现，对应模块未逐行核实。
- Node.js 原生 TS 支持：<https://nodejs.org/api/typescript.html>
- npm `typescript` 版本：<https://www.npmjs.com/package/typescript>

**兄弟专题**

- [联合类型与收窄](union-narrowing-and-flow.md)：判别联合、类型守卫、断言函数、`never` 穷尽检查
- [泛型与推断](generics-and-inference.md)：类型参数、约束、推断、`const` 类型参数
- [条件、映射与模板字面量类型](conditional-mapped-and-template-types.md)：分布式条件类型、`infer`、键重映射
- [工具类型与类型模式](utility-types-and-type-patterns.md)：内置工具类型、品牌类型、递归类型
- [类、装饰器与运行时](classes-decorators-and-runtime.md)：`class`、`enum`、参数属性、装饰器的运行时产物
- [模块、声明与发布](modules-declarations-and-publishing.md)：声明合并、模块增强、`d.ts` 发布
- [tsconfig、构建与类型性能](tsconfig-build-and-type-performance.md)：strict 家族、`--generateTrace`、构建工具
- [运行时边界与校验](runtime-boundary-and-validation.md)：zod/valibot、I/O 校验、类型安全 API
- [React 与 TypeScript](react-and-typescript.md)：组件 props、事件 handler、泛型组件
- [TypeScript 7 原生编译器与迁移](typescript-7-native-and-migration.md)：Go 实现、6.0 默认值迁移、生态影响

**现有前端文档**

- [JavaScript 基础总结](../javascript/summary.md)
- [数据类型与类型转换](../javascript/types-and-coercion.md)
- [对象属性与深浅拷贝](../javascript/objects-properties-and-copy.md)
- [API 设计与契约治理](../../system-design/api-design-and-contract-governance.md)

---

## 附：一页速记

**类型与值**

1. TS 是 JS 的超集；类型注解、接口、泛型、`as`、`satisfies`、`as const` 编译后全部擦除。
2. `enum`/`namespace`/参数属性/装饰器有运行时产物，不是纯类型。
3. 运行时只有 8 种 JS 类型；TS 静态类型是编译期描述，运行时不可观测。
4. 类型是编译期证明义务，不是运行时检查；TS 本身不健全，I/O 边界必须运行时校验。

**对象类型**

5. `a?: T` 读取是 `T | undefined`；EOPT 下显式 `undefined` 不允许。
6. `readonly` 是编译期意图，不参与可赋值性；`readonly T[]` 不能赋给 `T[]`。
7. 索引签名声称「所有键都存在」；NUIA 让读取变成 `T | undefined`。
8. fresh 字面量触发多余属性检查；变量/展开/`as` 可绕过；弱类型检测独立存在。
9. `let`/对象属性/数组会拓宽；`as const` 阻止拓宽，字面量递归只读，但不 freeze。

**interface vs type**

10. `interface` 可声明合并、模块增强；`type` 能联合/交叉/元组/条件/映射/模板字面量/原始别名。
11. 官方启发式：「use interface until you need features from type」。
12. 错误信息/编译性能没有绝对结论；别把社区经验当量化事实。

**特殊类型**

13. `any` 关闭检查、会传染、不能赋给 `never`；`unknown` 是顶类型、必须收窄。
14. `never` 是底类型、没有值、可赋给一切、只能接收 `never`；用途是穷尽检查/不可能状态。
15. `void` 表示返回值被忽略；`() => number` 可赋给 `() => void`，反向不行。
16. `{}` 是「非空值」不是「空对象」；`object` 是非原始值；`Object` 带 `Object` 成员。

**断言**

17. `as` 只做重叠检查，双重断言绕过；`!` 去掉 nullish，运行时可能崩。
18. `satisfies` 校验但不改类型；`any` 表达式恒通过，不能替代运行时校验。
19. 类型守卫/断言函数有运行时逻辑，能真正收窄；断言不是转换。

**型变**

20. 对象属性协变、返回值协变；函数类型参数逆变（SFT）；方法参数双变。
21. 数组协变 + `push` 是运行时坑；`readonly` 数组可阻止写入。
22. `readonly` 属性双向可赋；`strictFunctionTypes` 只管函数类型位置。
23. `unknown` 顶、`never` 底、`any` 是逃生门（不能赋给 `never`）。

**一句话**

> TS 的类型系统是一套**结构化、编译期、刻意不健全**的证明系统：它用结构兼容换取 JS 生态的可用性，用 `strict` 家族把常见错误前移，用 `satisfies`/类型守卫在「校验」和「窄类型」之间折中——但运行时安全永远要自己守。

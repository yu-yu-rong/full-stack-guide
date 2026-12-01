# 内置工具类型与类型级编程实战

> 一句话概括：内置工具类型不是一长串要背的名字，而是「映射类型 + 条件类型」两块原语（`infer` 是条件类型的一部分）在标准库里的最小示例集；读懂这些定义，才能写出 `DeepPartial`、品牌类型、typestate builder 这类真正解决问题的类型代码，也才知道什么时候**不该**写。

预计阅读时间：大约 125 分钟

所属主题：[TypeScript 常见面试题总结](summary.md)

版本基线：本文以 **TypeScript 7.0.2**（2026-07-08 GA，编译器与语言服务的 Go 原生移植）为基线，**TS 6.0**（2026-03-23，最后一个 JS 代码库版本）作迁移对照，5.x 差异单独标注。工具类型签名与行号按 `typescript@6.0.3` 包内 `lib/lib.es5.d.ts` 核对；7.0.2 平台包 `@typescript/typescript-<platform>/lib/lib.es5.d.ts` 中抽查的关键定义与行号一致。编译器行为锚点用 5.x/6.0 的 `src/compiler/checker.ts`、`src/compiler/types.ts` 等路径；7.0 的 Go 实现对应模块未逐行核实。核心类型定义与断言示例在 `typescript@7.0.2` + `strict: true` 下实际编译通过，反例用 `@ts-expect-error` 验证；依赖 zod/tsd/expect-type 的片段是 API 示意，未安装这些包运行。

---

## 0. 阅读路线与目录

| 读者 | 建议章节 | 关注点 |
| --- | --- | --- |
| 初级（1 年内） | 1、2.1~2.4、3.1、4.1~4.3、5.1、13 | 每个工具类型干什么、签名怎么读、`Partial`/`Pick`/`Omit` 别用错 |
| 中级（1~3 年） | 2.2~2.6、3.2~3.4、4.4~4.6、6、7.1~7.4、10 | 手写实现、联合分配律、重载与泛型的局限、深拷贝类型的写法 |
| 高级（3 年+） | 4.7~4.8、7.5、8、9、10.3~10.7、11.7 | 类型级编程的代价、品牌类型收口、typestate、类型测试与 semver |
| 库作者/架构 | 8、10、11、12 | 对外类型 API 怎么设计、哪些类型变更算 breaking、团队规范怎么定 |

目录：

1. 全景：工具类型分类与两块原语
2. 对象工具类型：改形状
3. 联合工具类型：筛成员
4. 函数工具类型：抽签名
5. `Awaited`：把 thenable 拆到底
6. 字符串、`NoInfer` 与 `ThisType`：编译器内建与推断开关
7. 深拷贝工具类型：递归的收益与代价
8. 品牌类型：让 `string` 不再互相冒充
9. 类型安全 builder 与 typestate
10. 类型测试：把类型当代码测
11. 库作者的类型 API 设计
12. 反模式与团队规范
13. 高频追问集
14. 参考资料
15. 附：一页速记

> 覆盖说明：本篇承载清单 **M8（内置工具类型）** 与 **E6（工具类型实现）**，并串联 M6/M7 的泛型推断、条件类型与映射类型基础。

---

## 1. 全景：工具类型分类与两块原语

### 1.1 按用途分组的全景表

**结论**：标准库的工具类型可以压成五组；真正需要理解的只有「映射类型改形状」和「条件类型做选择」两条主线，其余都是它们的特例或编译器内建。

| 分组 | 工具类型 | 一句话作用 | 依赖的原语 | 引入版本 |
| --- | --- | --- | --- | --- |
| 对象 | `Partial<T>` | 所有属性变可选 | 同态映射 + `?` | TS 2.1 |
| 对象 | `Required<T>` | 所有属性变必选 | 同态映射 + `-?` | TS 2.1 |
| 对象 | `Readonly<T>` | 所有属性变只读（浅） | 同态映射 + `readonly` | TS 2.1 |
| 对象 | `Pick<T, K>` | 只保留指定键 | 映射 + `keyof` | TS 2.1 |
| 对象 | `Omit<T, K>` | 去掉指定键 | `Pick` + `Exclude` | TS 3.5 |
| 对象 | `Record<K, T>` | 构造键为 `K`、值为 `T` 的对象 | 映射 | TS 2.1 |
| 联合 | `Exclude<T, U>` | 从联合中剔除可赋给 `U` 的成员 | 分配式条件类型 | TS 2.8 |
| 联合 | `Extract<T, U>` | 从联合中保留可赋给 `U` 的成员 | 分配式条件类型 | TS 2.8 |
| 联合 | `NonNullable<T>` | 去掉 `null` / `undefined` | 交叉类型 `T & {}` | TS 2.8 引入；4.8 起为 `T & {}` |
| 函数 | `Parameters<F>` | 取参数元组 | `infer` + 条件类型 | TS 2.8 |
| 函数 | `ConstructorParameters<C>` | 取构造器参数元组 | `infer` + `abstract new` | TS 2.8 |
| 函数 | `ReturnType<F>` | 取返回值类型 | `infer` + 条件类型 | TS 2.8 |
| 函数 | `InstanceType<C>` | 取构造器实例类型 | `infer` + `abstract new` | TS 2.8 |
| 函数 | `ThisParameterType<F>` | 取 `this` 参数类型 | `infer` + `this` | TS 3.3 |
| 函数 | `OmitThisParameter<F>` | 去掉 `this` 参数 | 条件类型 + 元组 `infer` | TS 3.3 |
| 异步 | `Awaited<T>` | 递归拆 Promise / thenable | 递归条件类型 | TS 4.5 |
| 字符串 | `Uppercase<S>` / `Lowercase<S>` | 字面量大小写转换 | 编译器 intrinsic | TS 4.1 |
| 字符串 | `Capitalize<S>` / `Uncapitalize<S>` | 首字母大小写转换 | 编译器 intrinsic | TS 4.1 |
| 推断控制 | `NoInfer<T>` | 阻止某个位置参与推断 | 编译器 intrinsic | TS 5.4 |
| this 标记 | `ThisType<T>` | 给对象字面量提供上下文 `this` | 标记接口 | TS 2.3 |

### 1.2 只有两块原语

```mermaid
flowchart TB
    U["内置工具类型"] --> M["映射类型族<br/>Partial / Required / Readonly<br/>Pick / Omit / Record"]
    U --> C["条件类型族<br/>Exclude / Extract<br/>Parameters / ReturnType / Awaited"]
    U --> X["交叉/内建标记<br/>NonNullable = T & {}（4.8 起）"]
    U --> I["编译器 intrinsic<br/>Uppercase 家族 / NoInfer"]
    U --> K["标记接口<br/>ThisType"]
    M --> M1["[P in keyof T]<br/>改属性修饰符或值类型"]
    C --> C1["T extends U ? X : Y<br/>+ infer 抽取"]
```

- **映射类型**：遍历 `keyof T`，对每个键决定「保留/删除、可选/必选、只读/可写、值类型怎么变」。`Partial`、`Required`、`Readonly`、`Pick`、`Record` 全是这一条。
- **条件类型**：把类型当成「输入」，用 `extends` 做判断，用 `infer` 把结构里的片段抽出来。`Exclude`、`Extract`、`Parameters`、`ReturnType`、`Awaited` 都是这一条。
- **交叉/内建标记**：`NonNullable<T>` 自 TS 4.8 起是 `T & {}`，只去掉 `null`/`undefined`，**不是条件类型**；`ThisType` 是空标记接口，靠上下文推断消费。
- **`infer`** 是条件类型里的「模式匹配变量」，只能出现在 `extends` 右侧；函数参数、返回值、数组元素、Promise 的 then 回调参数都靠它抽取。
- **intrinsic**（`Uppercase` 家族、`NoInfer`）没有用户可写的定义，由编译器直接实现。

### 1.3 版本时间线（面试常问「这个类型什么时候加的」）

| 版本 | 新增/变化 |
| --- | --- |
| TS 2.1 | `Partial`、`Required`、`Readonly`、`Pick`、`Record` |
| TS 2.3 | `ThisType` |
| TS 2.8 | `Exclude`、`Extract`、`NonNullable`、`Parameters`、`ConstructorParameters`、`ReturnType`、`InstanceType` |
| TS 3.3 | `ThisParameterType`、`OmitThisParameter` |
| TS 3.5 | `Omit`（并把约束定为 `K extends keyof any`） |
| TS 4.1 | `Uppercase`、`Lowercase`、`Capitalize`、`Uncapitalize` |
| TS 4.5 | `Awaited`（替代此前社区常用的 `PromiseType`） |
| TS 4.8 | `NonNullable<T>` 改为 `T & {}`，`NonNullable<unknown>` 从 `unknown` 变为 `{}` |
| TS 5.4 | `NoInfer` 进入标准库 |

### 1.4 使用总则：类型层不产生运行时行为

**结论**：所有工具类型都在编译期被擦除；它们只改变「编译器允许你写什么」，不改变对象在运行时的形状、不校验外部输入、不冻结对象。

**边界/代价**：

- `Readonly<T>` 不会让 `Object.freeze` 发生；`Partial<T>` 不会让属性真的可缺省；`Awaited<T>` 不会替你 `await`。
- 外部数据（JSON、HTTP、数据库）在运行时仍是 `any`/`unknown`，必须先经过校验或解析函数才能收窄成领域类型，见 [运行时边界与校验](runtime-boundary-and-validation.md)。
- 类型层能表达「形状」，不能表达「值满足某条业务规则」；`UserId` 品牌只防混用，不防伪造，除非配解析函数。

**实践**：把工具类型当「结构变换的声明式写法」，把运行时约束放在边界层（zod/valibot/手写 guard）；两者不要互相冒充。

---

## 2. 对象工具类型：改形状

### 2.1 一张表看完签名、手写实现与源码位置

| 类型 | 官方签名（`lib.es5.d.ts`） | 手写等价 | 行号 | 关键边界 |
| --- | --- | --- | --- | --- |
| `Partial<T>` | `{ [P in keyof T]?: T[P] }` | 同左 | L1583 | 浅层；保留 `readonly`；数组变 `(T \| undefined)[]` |
| `Required<T>` | `{ [P in keyof T]-?: T[P] }` | 同左 | L1590 | 浅层；`-?` 会去掉属性类型里的 `undefined` |
| `Readonly<T>` | `{ readonly [P in keyof T]: T[P] }` | 同左 | L1597 | 浅层；不阻止方法内部修改；不冻结运行时 |
| `Pick<T, K>` | `{ [P in K]: T[P] }`，`K extends keyof T` | 同左 | L1604 | 未知键报错；联合类型只取公共键 |
| `Omit<T, K>` | `Pick<T, Exclude<keyof T, K>>`，`K extends keyof any` | 同左 | L1628 | 键名拼错不报错；联合类型会塌缩 |
| `Record<K, T>` | `{ [P in K]: T }`，`K extends keyof any` | 同左 | L1611 | 联合键必须齐全；不等同于「任意对象」 |

> 行号按 `typescript@6.0.3` 的 `lib/lib.es5.d.ts`；7.0.2 平台包中这六个定义的行号与内容一致。

### 2.2 `Partial` / `Required`：可选性修饰符

**结论**：两者都是**同态映射类型**（`[P in keyof T]` 直接遍历 `T` 的键），只改属性的 `?` 修饰符：`?` 加上可选，`-?` 去掉可选。

```ts
type Partial<T> = { [P in keyof T]?: T[P] };
type Required<T> = { [P in keyof T]-?: T[P] };

interface User {
  readonly id: string;
  name: string;
  age?: number;
}

type Draft = Partial<User>;
// { readonly id?: string; name?: string; age?: number }

type Complete = Required<User>;
// { readonly id: string; name: string; age: number }
```

**机制**：

- 同态映射会**保留原属性的修饰符**：`Partial` 只加 `?`，不会去掉 `readonly`（实测 `Partial<Readonly<{ a: string }>>` 仍是 `readonly a?`）。
- 同态映射对数组/元组有特殊处理：`Partial<string[]>` 是 `(string | undefined)[]`，`Partial<[string, number]>` 是两个可选元素，而不是「带可选数组方法的对象」（实测）。
- `Required` 的 `-?` 不只是去掉问号：在默认 `exactOptionalPropertyTypes: false` 下，它会连属性类型里的 `undefined` 一起去掉。`Required<{ a?: string | undefined }>` 得到 `{ a: string }`，所以它**不是** `Partial` 的严格逆运算。

**边界/代价**：

- 只处理第一层。嵌套对象仍然完整，深拷贝要自己递归（见第 7 节）。
- `Partial` 对索引签名不是「无效」，而是把值类型加上 `| undefined`：`Partial<{ [k: string]: number }>` 是 `{ [k: string]: number | undefined }`（实测），索引签名本身仍然允许任意键，读出来可能为 `undefined`。
- 开启 `exactOptionalPropertyTypes` 后，`Partial<{ a: string }>` 是「可以没有 `a`，但有了必须是 `string`」，显式写 `{ a: undefined }` 会报错（实测）；这与默认模式下「`a?: string` 读出来是 `string | undefined`」不同。
- `Partial<any>` 会得到 `{ [x: string]: any }`，`Partial<unknown>` 是 `{}`；对 `any` 使用工具类型等于放弃检查。

**实践/追问**：表单草稿、PATCH 请求体、`updateUser(id, patch: Partial<Omit<User, 'id'>>)` 是典型用法。追问「`Partial` 是深拷贝吗」——不是，它只改第一层修饰符。

### 2.3 `Readonly`：只读是浅的，也不是冻结

**结论**：`Readonly<T>` 把第一层属性标成 `readonly`；它约束的是**属性赋值**，不约束对象内部状态，也不产生运行时冻结。

```ts
type Readonly<T> = { readonly [P in keyof T]: T[P] };

interface Config {
  host: string;
  nested: { retries: number };
  tags: string[];
}

declare const cfg: Readonly<Config>;
// @ts-expect-error 第一层属性只读
cfg.host = 'x';
cfg.nested.retries = 3;  // ✓ 内层没被只读
cfg.tags.push('new');    // ✓ 数组内容仍可改
```

**机制**：同态映射保留原修饰符，只加 `readonly`；对数组类型 `Readonly<string[]>` 得到 `readonly string[]`（实测），对元组得到只读元组。

**边界/代价**：

- `Readonly<Map<K, V>>` **不能**阻止 `map.set()`：它只是把 `set` 属性标成只读，方法调用仍然修改内部槽（实测）。要表达只读映射用 `ReadonlyMap<K, V>`，只读集合用 `ReadonlySet<T>`。
- `Readonly<T>` 不会递归，也不会调用 `Object.freeze`；运行时仍可被 `as any` 或 JS 调用方修改。需要运行时兜底时用 `Object.freeze`（浅冻结）或 `deepFreeze`，见 [对象属性与深浅拷贝](../javascript/objects-properties-and-copy.md)。
- 对 class 实例使用 `Readonly<Instance>` 会把方法也变成只读属性；`private`/`#private` 字段不在 `keyof` 里，不会被保留。

**实践/追问**：对外暴露的配置、Redux state 的读取侧、函数参数用 `Readonly<T>` 表达「我不改你的对象」；需要真正不可变时，类型 + 运行时冻结 + 不可变更新三件事一起做。

### 2.4 `Pick` / `Omit`：键的选择与删除

**结论**：`Pick` 从 `T` 中挑键，`Omit` 从 `T` 中删键；`Omit` 的实现是 `Pick<T, Exclude<keyof T, K>>`，所以它继承了 `Pick` 的映射行为，也继承了 `Exclude` 对**键联合**的分配行为——但分配只发生在 `keyof T` 这组键上，不会分配到对象联合的成员上。

```ts
type Pick<T, K extends keyof T> = { [P in K]: T[P] };
type Omit<T, K extends keyof any> = Pick<T, Exclude<keyof T, K>>;

interface User {
  id: string;
  name: string;
  password: string;
  readonly createdAt: Date;
}

type PublicUser = Omit<User, 'password'>;
// { id: string; name: string; readonly createdAt: Date }

type NameOnly = Pick<User, 'name'>;
// { name: string }
```

**机制与边界**：

| 行为 | `Pick` | `Omit` |
| --- | --- | --- |
| 键约束 | `K extends keyof T`，未知键**报错**（实测） | `K extends keyof any`，拼错键**不报错**，等价于没删（实测 `Omit<{ a: 1 }, 'b'>` 仍是 `{ a: 1 }`） |
| 修饰符 | 保留被选属性的 `readonly`/`?`（实测） | 保留剩余属性的 `readonly`/`?`（实测） |
| 对象联合 | `keyof (A \| B)` 是**公共键**的交集，结果丢失判别信息 | 同样只处理公共键，联合会塌缩 |
| 索引签名 | 可以挑出具体键 | 不能只删索引签名里的某一个键 |

联合类型的坑要单独看：

```ts
type Event =
  | { kind: 'click'; x: number; y: number }
  | { kind: 'keydown'; key: string };

type KindOnly = Pick<Event, 'kind'>;
// { kind: 'click' | 'keydown' } —— 不是判别联合

type WithoutKind = Omit<Event, 'kind'>;
// {} —— keyof Event 只有 'kind'，删掉后没有公共键

// 要逐成员删除，必须让条件类型分配：
type DistributiveOmit<T, K extends PropertyKey> = T extends unknown ? Omit<T, K> : never;
type Fixed = DistributiveOmit<Event, 'kind'>;
// { x: number; y: number } | { key: string }
```

`DistributiveOmit` 之所以有效，是因为 `T extends unknown ? ... : ...` 里的 `T` 是裸类型参数，条件类型会**对联合的每个成员分别求值**（分配律），细节见 [条件类型、映射类型与模板字面量类型](conditional-mapped-and-template-types.md)。

**代价**：`Omit` 的 `K extends keyof any` 是为了让「删除不存在的键」也能写，但代价是拼写错误静默通过。团队里可以把 `Omit` 包一层做键校验，或用类型测试覆盖关键 DTO。

```ts
type OmitStrict<T, K extends keyof T> = Omit<T, K>;

// @ts-expect-error 'nmae' 不在 keyof T，拼错会报错
type Typo = OmitStrict<{ id: string; name: string }, 'nmae'>;
```

**实践/追问**：`Omit<User, 'password' | 'salt'>` 做对外 DTO；`Pick<User, 'id' | 'name'>` 做列表项；联合类型上的删除用 `DistributiveOmit`。追问「`Omit` 和 `Exclude` 区别」——前者删对象属性，后者筛联合成员，下一节展开。

### 2.5 `Record`：字典类型，不是「任意对象」

**结论**：`Record<K, T>` 构造一个「键集合为 `K`、每个键的值都是 `T`」的对象类型；当 `K` 是有限字面量联合时，它要求**每个键都存在**。

```ts
type Record<K extends keyof any, T> = { [P in K]: T };

type Page = 'home' | 'user' | 'settings';
type PageTitle = Record<Page, string>;
// { home: string; user: string; settings: string }

const titles: PageTitle = {
  home: '首页',
  user: '用户',
  settings: '设置',
}; // 少一个键就报错

type Dict = Record<string, unknown>; // 字符串索引签名
type Flags = Partial<Record<Page, boolean>>; // 可选的部分映射
```

**机制**：`keyof any` 等于 `string | number | symbol`；`Record` 本质是映射类型，`K` 是字面量联合时逐键展开，`K` 是 `string`/`number`/`symbol` 时生成索引签名。

**边界/代价**：

- `Record<string, T>` 与 `{ [k: string]: T }` 在多数场景等价，但 `Record` 是类型别名、可参与映射组合（如 `Partial<Record<...>>`），索引签名更适合 interface 继承。
- `Record<Page, T>` 要求键齐全；想要「部分」必须 `Partial<Record<Page, T>>`，否则漏键报错。
- `Record<string, unknown>` 不等于 `{}`：前者有索引签名，任意字符串键都可读（类型为 `unknown`）；`{}` 几乎接受所有非 null/undefined 值，是最宽松的「对象」写法，不该拿来当字典。
- `Record<string, unknown>` 需要**索引签名**：没有索引签名的 `interface` 和数组不满足它；需要「任意非原始值」参数时用 `object`，需要可索引字典才用 `Record<string, unknown>`。
- `Record` 不会把值变成只读；需要只读字典用 `Readonly<Record<K, V>>` 或 `ReadonlyMap`。

**实践/追问**：`Record<Union, Handler>` 做穷尽映射（配合 `satisfies` 保留键），`Record<string, unknown>` 做未知形状的字典，`Partial<Record<...>>` 做可选配置。追问「`Record<string, unknown>` 和 `object` 区别」——前者要求索引签名、可索引；后者接受接口/数组但不能索引，适合「任意非原始值」参数。

### 2.6 组合实践：DTO / Patch / 表单草稿

```ts
interface User {
  id: string;
  name: string;
  email: string;
  passwordHash: string;
  readonly createdAt: Date;
}

// 对外 DTO：删敏感字段
type PublicUser = Omit<User, 'passwordHash'>;

// 更新载荷：不能改 id/createdAt，其余可选
type UserPatch = Partial<Omit<User, 'id' | 'createdAt'>>;

// 列表项：只取展示字段
type UserListItem = Pick<User, 'id' | 'name' | 'email'>;

// 创建载荷：服务端生成字段全部排除
type CreateUserInput = Omit<User, 'id' | 'createdAt' | 'passwordHash'> & {
  password: string;
};
```

这四个别名几乎覆盖了业务里 80% 的对象工具类型用法。**不要**为了「优雅」把 `UserPatch` 写成多层条件类型；能在 `Omit`/`Pick`/`Partial` 一层解决的就不要递归。

---

## 3. 联合工具类型：筛成员

### 3.1 签名、手写实现与源码位置

| 类型 | 官方签名 | 手写等价 | 行号 | 作用对象 |
| --- | --- | --- | --- | --- |
| `Exclude<T, U>` | `T extends U ? never : T` | 同左 | L1618 | 联合成员 |
| `Extract<T, U>` | `T extends U ? T : never` | 同左 | L1623 | 联合成员 |
| `NonNullable<T>` | `T & {}` | 4.8 前：`T extends null \| undefined ? never : T` | L1633 | 可空类型 |

这三个都定义在 `lib.es5.d.ts`，不依赖其他工具类型；`NonNullable` 在 TS 4.8 改成了交叉类型实现。

### 3.2 分配律：为什么 `Exclude` 能逐成员过滤

**结论**：`Exclude<T, U>` 的条件类型左侧是**裸类型参数** `T`，所以当 `T` 是联合时，条件类型会分配到每个成员上分别判断，再把结果合并。

```ts
type Exclude<T, U> = T extends U ? never : T;

type A = Exclude<'a' | 'b' | 'c', 'a'>;        // 'b' | 'c'
type B = Exclude<string | number | null, null>; // string | number
type C = Exclude<'a' | 'b', 'a' | 'b'>;         // never

type Shape =
  | { kind: 'circle'; r: number }
  | { kind: 'square'; side: number }
  | { kind: 'triangle'; base: number; height: number };

type NoCircle = Exclude<Shape, { kind: 'circle' }>;
// { kind: 'square'; ... } | { kind: 'triangle'; ... }
```

机制拆解：

1. `T` 是裸参数 → 分配律触发：`(A | B) extends U ? ...` 等价于 `(A extends U ? ...) | (B extends U ? ...)`。
2. 每个成员独立判断 `extends U`；命中返回 `never`，不命中返回自身。
3. 联合中的 `never` 会被吸收：`'b' | 'c' | never` 就是 `'b' | 'c'`。

**边界/代价**：

- 分配律只在 `T` 是**裸类型参数**时生效。如果把 `T` 包起来（如 `[T] extends [U]`），就不再分配——这常被用来「关闭分配」。
- `Exclude` 判断的是**可赋值性**，不是「完全相等」。`Exclude<'a' | 'b', string>` 会把两个都删掉，因为字面量都可赋给 `string`。
- `Exclude<any, U>` 仍是 `any`（条件类型对 `any` 返回两个分支的联合，`never | any` 归一为 `any`）；对 `any` 做筛选没有意义。

**实践/追问**：`Exclude<keyof T, 'id'>` 是最常见的键过滤；追问「为什么 `Exclude` 能分配而 `Omit` 不能」——因为前者的 `T` 是裸参数，后者内部先做 `keyof`，拿到的已经不是联合成员了。

### 3.3 `Exclude` 与 `Omit` 的区别（高频混淆）

| 维度 | `Exclude<T, U>` | `Omit<T, K>` |
| --- | --- | --- |
| 作用对象 | 联合类型的**成员** | 对象类型的**属性键** |
| 第二个参数 | 任意类型 `U`，按可赋值性比较 | 键 `K`，`K extends keyof any` |
| 是否分配 | 是（裸 `T`） | 否（内部 `keyof T` 不是裸参数） |
| 典型用法 | 去掉 `'debug'` 字面量、去掉某类事件 | 去掉 `password` 字段 |
| 组合关系 | `Omit` 内部用它算剩余键 | `Omit<T, K> = Pick<T, Exclude<keyof T, K>>` |

一句话：**`Exclude` 筛「有哪些类型」，`Omit` 删「有哪些字段」**。`Omit` 的联合塌缩问题（2.4）本质是 `keyof` 先取交集、`Exclude` 只在这个交集上工作，而不是对联合成员逐个 `Omit`。

### 3.4 `Extract`：按结构挑成员

**结论**：`Extract<T, U>` 保留联合中可赋给 `U` 的成员，是 `Exclude` 的对偶。

```ts
type Extract<T, U> = T extends U ? T : never;

type Primitive = string | number | boolean | null | undefined;
type StringOrNumber = Extract<Primitive, string | number>; // string | number

type Action =
  | { type: 'add'; payload: number }
  | { type: 'remove'; id: string }
  | { type: 'reset' };

type PayloadAction = Extract<Action, { payload: unknown }>;
// { type: 'add'; payload: number } —— 只有它有 payload

type AddAction = Extract<Action, { type: 'add' }>;
// { type: 'add'; payload: number }
```

**边界**：`Extract` 同样按可赋值性而不是「键完全相等」；`Extract<Action, { type: string }>` 会把三个成员全留下，因为每个 `type` 都是 `string` 字面量。要精确匹配判别值，写具体的字面量。

**实践**：`Extract<Action, { type: 'add' }>` 做 handler 参数；`Exclude<keyof T, 'id'>` 做可更新键；`Extract<T, Function>` 挑出函数属性。

### 3.5 `NonNullable`：`T & {}` 与它的历史

**结论**：`NonNullable<T>` 去掉 `null` 和 `undefined`；TS 4.8 起实现是 `T & {}`，不再用条件类型。

```ts
type NonNullable<T> = T & {};

type A = NonNullable<string | null | undefined>; // string
type B = NonNullable<unknown>;                    // {}（4.8 起）
type C = NonNullable<any>;                        // any
type D = NonNullable<never>;                      // never
```

**机制**：`{}` 表示「任何非 null/undefined 的值」，交叉 `T & {}` 会把 `null`/`undefined` 过滤掉；交叉类型对联合天然分配：`(string | null) & {}` = `string & {} | null & {}` = `string | never`。

**边界/代价**：

- 4.8 之前是 `T extends null | undefined ? never : T`，`NonNullable<unknown>` 得到 `unknown`；现在是 `{}`。这是 4.8 的**行为变更**，升级时要检查是否有代码依赖旧结果。
- `NonNullable` 不去掉 `void`、`0`、`''`、`false` 这些「falsy 但非空」的值；它不是「truthy 过滤」。
- `NonNullable<any>` 仍是 `any`，`NonNullable<never>` 是 `never`；不要用它做运行时判空。

**实践**：函数参数收窄 `function f(x: NonNullable<T>)`、配置默认值、从可选字段推导必填字段。运行时判空仍用 `x != null` 或 `??`。

---

## 4. 函数工具类型：抽签名

### 4.1 签名、手写实现与源码位置

| 类型 | 官方签名 | 手写等价 | 行号 | 关键边界 |
| --- | --- | --- | --- | --- |
| `Parameters<T>` | `T extends (...args: infer P) => any ? P : never` | 同左 | L1638 | 只取最后一个重载；泛型函数得到约束/`unknown` |
| `ConstructorParameters<T>` | `T extends abstract new (...args: infer P) => any ? P : never` | 同左 | L1643 | 只接受构造签名；支持抽象类 |
| `ReturnType<T>` | `T extends (...args: any) => infer R ? R : any` | 同左 | L1648 | 只取最后一个重载；泛型函数得到 `unknown`；失败回退 `any` |
| `InstanceType<T>` | `T extends abstract new (...args: any) => infer R ? R : any` | 同左 | L1653 | 取实例类型，不是构造器类型 |
| `ThisParameterType<T>` | `T extends (this: infer U, ...args: never) => any ? U : unknown` | 同左 | L322 | 没有 `this` 参数时是 `unknown` |
| `OmitThisParameter<T>` | `unknown extends ThisParameterType<T> ? T : T extends (...args: infer A) => infer R ? (...args: A) => R : T` | 同左 | L327 | 只影响类型，不影响运行时绑定 |

### 4.2 `Parameters`：把参数列表变成元组

**结论**：`Parameters<F>` 用 `infer P` 匹配函数的剩余参数位置，得到一个**元组类型**，可选参数、rest 参数都会保留。

```ts
type Parameters<T extends (...args: any) => any> =
  T extends (...args: infer P) => any ? P : never;

function greet(name: string, age?: number, ...tags: string[]): string {
  return `${name}${age ?? ''}${tags.join(',')}`;
}

type P = Parameters<typeof greet>;
// [name: string, age?: number, ...tags: string[]]

type First = P[0];       // string
type Second = P[1];      // number | undefined
```

**边界/代价**：

- 只适用于函数类型；class 构造器要用 `ConstructorParameters`，`Parameters<typeof SomeClass>` 会报约束错误。
- 重载函数只拿**最后一个签名**（实测：`Parameters<typeof overloaded>` 是 `[x: number]`，不是第一个 `[x: string]`）。
- 泛型函数会被**单态化**：`Parameters<typeof identity>` 是 `[x: unknown]`（`identity<T>(x: T): T`），不是「对任意 `T` 都成立」。
- 参数名（`name:`、`age?:`）只是标签，不影响可赋值性；但会影响 IDE 提示和 `Equal` 的严格比较。

**实践**：`type Args = Parameters<typeof handler>` 给高阶函数/装饰器传参；需要保留全部重载时不要用它，改用接口持有调用签名。

### 4.3 `ReturnType`：取返回值，以及它的三个局限

**结论**：`ReturnType<F>` 用 `infer R` 抽取返回值；约束是 `(...args: any) => any`，匹配失败时回退 `any`（不是 `never`）。

```ts
type ReturnType<T extends (...args: any) => any> =
  T extends (...args: any) => infer R ? R : any;

function parse(input: string): { ok: true; value: number } | { ok: false; error: string } {
  // ...
  return input ? { ok: true, value: 1 } : { ok: false, error: 'empty' };
}
type Result = ReturnType<typeof parse>;
// { ok: true; value: number } | { ok: false; error: string }
```

三个必须知道的局限：

1. **重载只取最后一个**。声明顺序决定结果，实现签名不参与。
2. **泛型函数丢失多态**。`ReturnType<typeof identity>` 是 `unknown`；如果 `T extends string`，会得到 `string`，但拿不到「传入什么就返回什么」的关系。要保留关系，只能把泛型参数留在调用处，或写专门的 helper 类型；推断机制见 [泛型与类型推断](generics-and-inference.md)。
3. **异步函数得到 `Promise<T>`**。要拿 resolved 类型，套 `Awaited<ReturnType<F>>`。

```ts
function identity<T>(x: T): T { return x; }
type R1 = ReturnType<typeof identity>; // unknown

async function load(): Promise<number> { return 1; }
type R2 = ReturnType<typeof load>;      // Promise<number>
type R3 = Awaited<ReturnType<typeof load>>; // number
```

**边界**：`ReturnType<any>` 是 `any`；`ReturnType<never>` 是 `never`；对非函数类型会在约束处报错。回退 `any` 是标准库的宽容设计，但也意味着「传错类型」可能静默变成 `any`。

**实践**：`Awaited<ReturnType<F>>` 是异步 API 客户端最常用的派生类型；对泛型函数不要用 `ReturnType` 猜返回值，显式传类型参数或保留泛型关系。

### 4.4 `ConstructorParameters` / `InstanceType`：构造器两件套

**结论**：这两个类型用 `abstract new (...args: any) => any` 作为约束，因此既能接受普通 class，也能接受抽象 class；`InstanceType` 取的是「`new` 出来的实例类型」。

```ts
type ConstructorParameters<T extends abstract new (...args: any) => any> =
  T extends abstract new (...args: infer P) => any ? P : never;

type InstanceType<T extends abstract new (...args: any) => any> =
  T extends abstract new (...args: infer R) => any ? R : any;

class UserService {
  constructor(private readonly db: Database, private readonly logger: Logger) {}
}

interface Database { query(sql: string): Promise<unknown> }
interface Logger { info(message: string): void }

type Deps = ConstructorParameters<typeof UserService>;
// [db: Database, logger: Logger]
type Service = InstanceType<typeof UserService>; // UserService

abstract class Base { abstract run(): void }
type B = InstanceType<typeof Base>; // Base（抽象类也可取）
```

**边界**：

- 传的是**构造器类型** `typeof Class`，不是实例类型 `Class`；写 `InstanceType<UserService>` 会报约束错误。
- 私有/受保护构造器的 class **不满足** `abstract new` 约束（`typeof C` 的构造签名可见性不匹配），`ConstructorParameters`/`InstanceType` 会报约束错误（实测）；需要提取时改用公共工厂函数或显式声明一个公共构造签名接口。
- 工厂函数、`interface` 的构造签名也适用；`InstanceType` 不会执行构造器，也不会带上私有字段的运行时值。

**实践**：依赖注入容器用 `ConstructorParameters<typeof Service>` 推导构造参数，用 `InstanceType<typeof Service>` 统一注册表里的实例类型。

### 4.5 `ThisParameterType` / `OmitThisParameter`：给 `this` 做类型手术

**结论**：`ThisParameterType<F>` 提取函数类型里显式声明的 `this` 参数；`OmitThisParameter<F>` 返回去掉 `this` 后的函数类型。两者都只影响类型，不改变运行时绑定。

```ts
type ThisParameterType<T> =
  T extends (this: infer U, ...args: never) => any ? U : unknown;

type OmitThisParameter<T> =
  unknown extends ThisParameterType<T>
    ? T
    : T extends (...args: infer A) => infer R ? (...args: A) => R : T;

function withThis(this: { id: number }, x: string): boolean {
  return this.id > 0 && x.length > 0;
}

type This = ThisParameterType<typeof withThis>;   // { id: number }
type Bare = OmitThisParameter<typeof withThis>;   // (x: string) => boolean

function noThis(x: string): void {}
type NoThis = ThisParameterType<typeof noThis>;   // unknown
type Same = OmitThisParameter<typeof noThis>;      // typeof noThis
```

**机制**：`...args: never` 是「任意参数列表」的底层类型技巧——`never` 是底部类型，任何函数都能匹配这个模式，从而只把 `this` 抽出来。`OmitThisParameter` 先用 `unknown extends ThisParameterType<T>` 判断「有没有 `this`」，没有就原样返回。

**边界**：

- 只处理类型层的 `this` 参数；`Function.prototype.bind/call/apply` 的运行时行为不受影响。
- 重载函数仍然只取最后一个签名；`this` 类型在重载之间不同时，结果可能不符合预期。
- 对箭头函数没有意义（箭头函数没有自己的 `this` 参数）；对 class 方法提取时，`this` 参数通常不会出现在 `typeof obj.method` 里（取决于声明方式）。

**实践**：给回调适配器去掉 `this` 类型时用 `OmitThisParameter`；运行时仍要 `fn.bind(ctx)`，类型手术不会替你绑定。

### 4.6 重载：为什么只能拿到最后一个签名

**结论**：条件类型推断面对重载时，会遍历重载列表并取**最后一个匹配的签名**；实现签名不对外暴露。`Parameters`、`ReturnType`、`ThisParameterType` 都受这条规则影响。

```ts
function parse(input: string): number;
function parse(input: number): string;
function parse(input: string | number): number | string {
  return typeof input === 'string' ? input.length : String(input);
}

type R = ReturnType<typeof parse>; // string（最后一个重载）
type P = Parameters<typeof parse>; // [input: number]
```

**边界/代价**：

- 标准库没有「枚举全部重载」的工具类型。`T extends { (...args: infer A): infer R }` 每次只能匹配一个签名，拿不到重载集合。
- 重载顺序是 API 的一部分：把最宽泛的签名放最后、最具体的放前面，是常见的库设计约定；但这会让 `ReturnType` 拿到最宽泛的结果。
- 需要保留全部重载时，只能：① 在声明处手写一个 interface 持有所有调用签名；② 把 API 改成「判别联合参数 + 单一返回类型」；③ 为每个重载单独导出类型别名。

```ts
// 用接口保留全部重载，至少让调用方能看到完整签名
interface Parser {
  (input: string): number;
  (input: number): string;
}
```

**实践**：库作者应把「用户会用 `ReturnType` 提取」当成契约的一部分，在文档里写清「取最后一个重载」；内部实现不要依赖 `ReturnType` 去拿某个特定重载。

### 4.7 柯里化类型：能写，但只适合固定元数

**结论**：柯里化类型用条件类型递归拆参数元组：每次取第一个参数 `A`，剩余参数 `R` 继续递归，直到 `R` 为空。

```ts
type Curry<F> =
  F extends (a: infer A, ...rest: infer R) => infer Ret
    ? R extends [] ? (a: A) => Ret : (a: A) => Curry<(...args: R) => Ret>
    : never;

declare function add3(a: number, b: string, c: boolean): Date;

type Curried = Curry<typeof add3>;
// (a: number) => (b: string) => (c: boolean) => Date

declare const curried: Curried;
const step1 = curried(1);          // (b: string) => (c: boolean) => Date
const result: Date = curried(1)('x')(true);
```

**边界/代价**：

- 只处理「一元链」；可选参数、rest 参数、`this` 参数、重载、泛型函数都会让递归失真或直接退化为 `never`。
- 参数超过 4~5 个时，实例化次数和错误信息迅速变长；IDE 提示会变成层层嵌套的函数类型。
- 运行时柯里化与类型柯里化是两件事：类型只描述形状，运行时要自己实现 `fn.length` 判断或显式 `curry(fn)`。

**实践**：函数式工具库可以为 2~3 个参数手写重载，超过就用 `Curry` 并文档化限制；业务代码里不要为了「类型炫技」把普通多参函数柯里化。

### 4.8 给库作者的建议

| 建议 | 原因 |
| --- | --- |
| 公共 API 优先写显式重载，而不是复杂条件类型 | 调用方能看到签名，`ReturnType`/`Parameters` 行为可预测，错误信息短 |
| 重载数量控制在 3 个以内 | 超过后重载解析和错误提示都会变差，考虑判别联合参数 |
| 把最宽泛的签名放最后 | 符合重载解析习惯，也让 `ReturnType` 落到「兜底」类型 |
| 文档写明「`ReturnType` 取最后一个重载」 | 避免用户以为能拿到第一个 |
| 泛型 API 不要把「多态返回」寄托在 `ReturnType` 上 | `ReturnType` 会单态化；需要关系就保留泛型参数或提供 helper |
| 对外类型用 `interface` 持有调用签名 | 可扩展、可声明合并、IDE 展示更友好 |

---

## 5. `Awaited`：把 thenable 拆到底

### 5.1 官方定义

```ts
type Awaited<T> =
  T extends null | undefined ? T :
  T extends object & { then(onfulfilled: infer F, ...args: infer _): any } ?
    F extends ((value: infer V, ...args: infer _) => any) ? Awaited<V> : never :
  T;
```

源码位置：`lib.es5.d.ts` **L1568**。注意它**不在** `lib.es2015.promise.d.ts`：`Promise` / `PromiseConstructor` 声明在 `lib.es2015.promise.d.ts` L17 起，而 `Awaited` 描述的是语言级 `await` 的拆包语义，所以放在基础库。

### 5.2 递归机制：四步

**结论**：`Awaited` 模拟 `await` 的运行时行为——`null`/`undefined` 原样返回；对象且带可调用 `then` 的 thenable 才拆；拆出 `then` 第一个回调的参数 `V`，再递归 `Awaited<V>`；其他类型原样返回。

```ts
type A1 = Awaited<Promise<Promise<number>>>;     // number
type A2 = Awaited<string | Promise<number>>;      // string | number
type A3 = Awaited<PromiseLike<boolean>>;          // boolean
type A4 = Awaited<null | Promise<string>>;        // null | string
type A5 = Awaited<Promise<void>>;                 // void

interface Thenable<T> { then(cb: (value: T) => void): void }
type A6 = Awaited<Thenable<number>>;              // number
```

逐步拆解：

1. **`T extends null | undefined ? T`**：保留空值。注释说明这是为了兼容 `strictNullChecks` 关闭的场景。
2. **`T extends object & { then(onfulfilled: infer F, ...args: infer _): any }`**：只有「对象 + 有 `then` 方法」才继续；原始值、没有 `then` 的对象直接落到最后的 `T`。
3. **`F extends ((value: infer V, ...args: infer _) => any)`**：从 `then` 的第一个回调参数抽出 `V`；如果 `then` 的参数不是函数，返回 `never`（对应「非 Promise thenable 不应被拆」的注释）。
4. **`Awaited<V>`**：递归，因此 `Promise<Promise<number>>` 会被拆到 `number`。

因为 `T` 是裸类型参数，`Awaited` 对联合**分配**：`Awaited<string | Promise<number>>` 是 `string | number`（实测）。

### 5.3 边界与代价

| 输入 | 结果 | 说明 |
| --- | --- | --- |
| `Awaited<any>` | `any` | 条件类型对 `any` 返回两分支联合，归一为 `any` |
| `Awaited<unknown>` | `unknown` | 不匹配 null/undefined，也不匹配 thenable |
| `Awaited<never>` | `never` | 空联合 |
| `Awaited<Promise<void>>` | `void` | 实测可赋给 `void`；写成 `const u: undefined = v` 会报 TS2322 |
| 自定义 thenable | 取决于 `then` 的第一个回调签名 | 签名不匹配时可能得到 `never` |
| 超深嵌套 `Promise<Promise<...>>` | 可能触发 `TS2589` | 递归有实例化上限；4.5 起条件类型有尾递归优化，但并非无限 |

**边界**：

- `Awaited` 只做类型推导，不执行任何 Promise；运行时仍需 `await` 或 `.then`。
- 它不会「解开」一个返回 Promise 的函数，只解开类型本身；函数要用 `Awaited<ReturnType<F>>`。
- 对 `PromiseLike` 的自定义实现，`then` 的参数签名必须能被 `infer F` 匹配；重载 `then` 可能只取最后一个。

**实践**：`type AsyncResult<F extends (...args: any) => any> = Awaited<ReturnType<F>>` 是封装 API 客户端时最常用的派生类型；把 `Promise<T>` 统一成 `T` 做 UI 状态时也用它。

---

## 6. 字符串、`NoInfer` 与 `ThisType`：编译器内建与推断开关

### 6.1 `Uppercase` 家族：intrinsic，不是普通类型别名

| 类型 | 签名 | 手写实现 | 行号 |
| --- | --- | --- | --- |
| `Uppercase<S>` | `type Uppercase<S extends string> = intrinsic` | 无法手写 | L1658 |
| `Lowercase<S>` | `type Lowercase<S extends string> = intrinsic` | 无法手写 | L1663 |
| `Capitalize<S>` | `type Capitalize<S extends string> = intrinsic` | 无法手写 | L1668 |
| `Uncapitalize<S>` | `type Uncapitalize<S extends string> = intrinsic` | 无法手写 | L1673 |

```ts
type T1 = Uppercase<'abc'>;        // 'ABC'
type T2 = Capitalize<'abc'>;       // 'Abc'
type T3 = Uncapitalize<'ABC'>;     // 'aBC'
type T4 = Lowercase<'ABC'>;        // 'abc'

// 典型用法：从字段名生成 getter/setter 键
type Getter<K extends string> = `get${Capitalize<K>}`;
type G = Getter<'name' | 'age'>;   // 'getName' | 'getAge'
```

**机制**：这四个是编译器 intrinsic，类型检查器直接对**字符串字面量**做大小写映射；它们不能由用户代码定义，也不能在运行时调用。`Capitalize`/`Uncapitalize` 只处理第一个字符，空字符串保持空字符串。

**边界/代价**：

- 只对字面量类型求值；`Uppercase<string>` 不是 `string` 的别名：它可以赋给 `string`，但 `string` 不能赋给它（7.0.2 实测），具体字面量可以赋进去。不要把它当「任意大写字符串」的运行时保证。
- 使用 Unicode 默认大小写映射，不是 locale 相关转换；土耳其语 `i` 等场景不能用它替代 `toLocaleUpperCase`。
- TS 7.0 起模板字面量类型按 **Unicode 码点**而不是 UTF-16 码元处理（7.0 变更），涉及 emoji/代理对时行为与 5.x 不同；落地前用目标版本验证。
- 组合爆炸：`Uppercase` 套模板字面量再套联合，容易生成大量字面量类型，拖慢 IDE。

**实践**：`get${Capitalize<K>}` 生成 getter 键、`on${Capitalize<Event>}` 生成事件名；只对短字面量联合使用，避免 `Uppercase` 套大联合。

### 6.2 `NoInfer`：工具清单里的「推断开关」

**结论**：`NoInfer<T>`（TS 5.4，`lib.es5.d.ts` L1678）把某个参数位置从「推断来源」降级为「只做检查」；结果类型仍是 `T`，只影响推断，不改变运行时。

**机制**：候选收集、为什么兜底值会污染 `C`、以及 `NoInfer` 与「第二类型参数」的对比，见 [泛型与类型推断](generics-and-inference.md) §6；本文只保留工具清单与类型测试视角。

```ts
declare function withDefault<T extends string>(values: T[], fallback?: NoInfer<T>): T;

// 类型测试视角：非法候选应被拒绝
// @ts-expect-error 'blue' 不在 values 推断出的联合里
withDefault(['red', 'green'], 'blue');
```

**边界/代价**：

- 只阻止**该位置**的推断；其他参数仍会参与。不要给所有参数都包 `NoInfer`，否则 API 变得难以推断。
- 不改变运行时，也不做校验；它只是推断开关。
- 5.4 之前的社区写法 `type NoInfer<T> = [T][T extends any ? 0 : never]` 把 `T` 包进元组再索引，推断器无法从该位置反向推断 `T`；type-fest 也维护过同类 helper。它是 workaround，语义不如编译器内建完整，新代码直接用内置 `NoInfer`。
- 过度使用会让错误信息变成「`NoInfer<string>` 不能赋给 ...」，对调用方不友好。

**实践/测试**：默认值、兜底配置、`devtools` 开关是 `NoInfer` 的典型位置；类型测试用 `@ts-expect-error` 断言非法候选被拒绝，比断言 `NoInfer<T>` 的内部结构更稳。

### 6.3 `ThisType`：给对象字面量一个上下文 `this`

**结论**：`ThisType<T>` 是一个空标记接口；它本身不定义任何成员，只在对象字面量的上下文类型里告诉编译器「这个对象里的方法，`this` 是 `T`」。

```ts
interface ThisType<T> {} // lib.es5.d.ts L1683

type ObjectDescriptor<D, M> = {
  data?: D;
  methods?: M & ThisType<D & M>;
};

function makeObject<D, M>(desc: ObjectDescriptor<D, M>): D & M {
  const data: object = desc.data ?? {};
  const methods: object = desc.methods ?? {};
  return { ...data, ...methods } as D & M;
}

const obj = makeObject({
  data: { x: 0, y: 0 },
  methods: {
    moveBy(dx: number, dy: number) {
      this.x += dx; // this 被推断为 { x: number; y: number } & { moveBy(...): void }
      this.y += dy;
    },
  },
});
obj.moveBy(5, 5);
```

**机制**：`M & ThisType<D & M>` 把 `ThisType` 混进 `methods` 的上下文类型；对象字面量里的方法在检查时，`this` 被赋成 `D & M`。这是 Vue 2 Options API 类型定义的经典手法。

**边界/代价**：

- 只对**对象字面量**的上下文推断有效；直接写 `interface Foo extends ThisType<Bar>` 不会让 `Foo` 的方法获得 `this`。
- 需要 `noImplicitThis`（`strict` 已包含）；否则 `this` 仍是 `any`。
- 没有运行时行为；class 里请用显式 `this` 参数或普通 `this` 类型。
- 现代组合式 API / 函数式代码很少需要它，读老库类型时会遇到。

**实践**：读 Vue 2/老库类型时会遇到 `ThisType`；自己设计新 API 时优先用显式 `this` 参数或函数式设计，别为了「魔法 this」引入标记接口。

---

## 7. 深拷贝工具类型：递归的收益与代价

### 7.1 为什么内置工具类型都是浅的

**结论**：标准库的 `Partial`/`Readonly`/`Required` 只改第一层，因为「深」没有唯一正确答案：数组、元组、函数、`Map`、`Set`、`Date`、class 实例、循环引用，每种类型的「深度」语义都不同。标准库选择最小、可预测的浅层语义，把深层语义留给使用者。

| 场景 | 浅层够用 | 需要深层 |
| --- | --- | --- |
| 表单草稿 | `Partial<Form>` | 嵌套表单组 |
| 只读 DTO | `Readonly<User>` | 冻结整棵配置树 |
| 配置合并 | `Partial<Config>` | 嵌套配置默认值 |
| 不可变状态 | 顶层 `Readonly` | 深层 state（通常用 Immer 的类型） |

### 7.2 `DeepPartial`：递归写法与特殊类型分支

```ts
type DeepPartial<T> =
  T extends (...args: never[]) => unknown ? T :
  T extends readonly (infer U)[] ? DeepPartial<U>[] :
  T extends Map<infer K, infer V> ? Map<K, DeepPartial<V>> :
  T extends Set<infer U> ? Set<DeepPartial<U>> :
  T extends Date | RegExp ? T :
  T extends object ? { [K in keyof T]?: DeepPartial<T[K]> } :
  T;

interface User {
  id: string;
  profile: { name: string; tags: string[]; createdAt: Date };
  fetch: (id: string) => Promise<void>;
  cache: Map<string, { hit: number }>;
  seen: Set<{ at: number }>;
}

declare const draft: DeepPartial<User>;
draft.profile?.name;              // string | undefined
draft.profile?.createdAt;         // Date | undefined
draft.cache;                      // Map<string, DeepPartial<{ hit: number }>> | undefined
draft.fetch;                      // ((id: string) => Promise<void>) | undefined
```

分支顺序很重要：

1. **函数优先**：函数也是对象，如果先走 `T extends object`，会被映射成「一堆只读/可选的方法属性」，调用签名丢失。
2. **数组在对象之前**：数组也是对象，先匹配 `readonly (infer U)[]` 才能把元素类型递归下去，而不是把 `push`/`length` 当普通属性映射。
3. **`Map`/`Set` 单独处理**：它们的「元素」不在 `keyof` 里，映射类型看不到；必须用 `infer` 把键值抽出来。
4. **`Date`/`RegExp` 原样返回**：它们的内部槽无法用属性映射表达，递归映射会得到一个「看起来像 Date 但不是 Date」的对象。
5. **最后才是普通对象**：`{ [K in keyof T]?: DeepPartial<T[K]> }`。

**边界/代价**：

- 数组分支写成 `DeepPartial<U>[]` 时，**元素不会变成可选**；如果你想要 `(U | undefined)[]`，要显式写 `(DeepPartial<U> | undefined)[]`，或让同态映射处理数组（但那样会丢失「数组」语义的精确控制）。
- 元组会被 `readonly (infer U)[]` 捕获并退化成普通数组；要保留元组形状，需要额外的 `T extends readonly [infer H, ...infer R]` 分支。
- class 实例的 `private`/`#private` 字段不在 `keyof` 里，递归结果会丢字段；方法会变成可选属性，`this` 类型也可能失真。
- 可选属性的 `undefined` 在 `exactOptionalPropertyTypes` 下语义不同：`DeepPartial` 递归出的 `?` 不等于「值可以是 undefined」。

**实践**：`DeepPartial` 只用于「补丁/草稿」这类确实要递归可选的场景；普通 PATCH 用 `Partial<Omit<T, 'id'>>` 就够，别为了统一而上深递归。

### 7.3 `DeepReadonly`：只读要递归，但内置容器要换只读接口

```ts
type DeepReadonly<T> =
  T extends (...args: never[]) => unknown ? T :
  T extends Map<infer K, infer V> ? ReadonlyMap<DeepReadonly<K>, DeepReadonly<V>> :
  T extends Set<infer U> ? ReadonlySet<DeepReadonly<U>> :
  T extends Date | RegExp ? T :
  T extends object ? { readonly [K in keyof T]: DeepReadonly<T[K]> } :
  T;

interface TreeNode {
  value: number;
  children: TreeNode[];
  next?: TreeNode;
}

declare const tree: DeepReadonly<TreeNode>;
tree.value;              // number
tree.children;           // readonly DeepReadonly<TreeNode>[]
tree.next;               // DeepReadonly<TreeNode> | undefined

// @ts-expect-error readonly
tree.value = 1;
// @ts-expect-error readonly array
tree.children.push(tree);
```

**关键点**：

- 数组通过同态映射自然变成 `readonly T[]`（实测 `DeepReadonly<string[]>` 是 `readonly string[]`），不需要额外分支。
- `Map`/`Set` 必须换成 `ReadonlyMap`/`ReadonlySet`，否则 `Readonly<Map>` 仍允许 `.set()`（见 2.3，实测）。
- `Date`/`RegExp` 这类带可变方法的宿主对象，递归映射成「只读属性 + 仍可调用的 mutator」并不真正只读；要么原样返回，要么定义专门的只读接口。

**边界**：`DeepReadonly` 只影响类型；运行时对象仍可被 JS 或 `as any` 修改。需要运行时保证时，配 `Object.freeze`/`deepFreeze`（[对象属性与深浅拷贝](../javascript/objects-properties-and-copy.md)）。

**实践**：`DeepReadonly` 适合配置树/常量表；对 class 实例和带方法的对象慎用，映射会把方法变成只读属性，类型可能失真。

### 7.4 `DeepRequired`：`-?` 的递归版本

```ts
type DeepRequired<T> =
  T extends (...args: never[]) => unknown ? T :
  T extends readonly (infer U)[] ? DeepRequired<U>[] :
  T extends object ? { [K in keyof T]-?: DeepRequired<T[K]> } :
  T;

interface Loose {
  a?: string;
  nested?: { b?: number };
}

declare const full: DeepRequired<Loose>;
full.a;        // string
full.nested.b; // number
```

**边界**：

- `-?` 会去掉属性类型里的 `undefined`（见 2.2，实测），所以 `DeepRequired<{ a?: string | undefined }>` 的 `a` 是 `string`，不是 `string | undefined`。
- 对数组元素不会「去掉 undefined」；数组元素类型保持原样。
- 对 `Map`/`Set`/`Date` 没有特殊处理，会走 `object` 分支，可能得到不符合直觉的结果；需要时像 `DeepPartial` 一样加分支。

**实践**：`DeepRequired` 适合「默认配置补齐后」的最终形态；不要在外部输入上直接用它，先校验、再补默认值，最后才收窄成 required。

### 7.5 递归的代价：深度、循环、IDE 卡顿

**结论**：类型层面的递归没有运行时成本，但有**编译器成本**：每展开一层就实例化一个新类型，深度、联合大小、映射次数都会累积；类型系统**无法检测循环引用**，只能靠深度上限或结构设计避免无限展开。

**机制与现象**：

- 递归映射类型是**惰性**的：`DeepReadonly<TreeNode>` 声明本身通常能通过，只有访问 `tree.next.next...` 时才逐层展开。因此「能编译」不代表「任意深度都安全」。
- 强制完全展开的操作——两个深类型做严格相等比较、生成 `.d.ts`、IDE hover 显示完整类型、把深类型赋给另一个深类型——更容易触发 `TS2589: Type instantiation is excessively deep and possibly infinite`。
- 自引用类型（`interface Node { next?: Node }`）在类型层是合法的；但 `DeepReadonly<Node>` 的展开没有「已访问集合」可记，类型系统不会像运行时 `WeakMap` 那样检测环，只能靠递归上限截断。
- 大联合 + 分配式条件类型 + 模板字面量组合会指数级放大实例化次数；`tsc --extendedDiagnostics` 的 `Instantiations` 和 `Types` 是观察指标，`--generateTrace` 可定位具体类型。

**控制手段**：给递归类型加深度参数（尾递归计数）：

```ts
type Prev = [never, 0, 1, 2, 3, 4, 5, 6, 7, 8, 9, ...0[]];

type DeepReadonlyDepth<T, D extends number = 5> =
  [D] extends [never] ? T :
  T extends (...args: never[]) => unknown ? T :
  T extends object ? { readonly [K in keyof T]: DeepReadonlyDepth<T[K], Prev[D]> } : T;

interface Nested { a: { b: { c: { d: { e: { f: string } } } } } }
declare const n: DeepReadonlyDepth<Nested>;
n.a.b.c.d.e; // 深度用尽后保持原类型
```

`Prev` 元组末尾的 `...0[]` 让 `Prev[D]` 对任意 `number` 都有索引签名；`D` 减到 `never` 时停止递归。代价是**类型不再完全精确**：超过深度的部分保持可变/原样。这是「可预测的近似」换「编译器稳定」。

**实践**：

- 业务代码优先用浅层工具类型；深类型只在「确实需要递归约束」的库/基础设施里用。
- 给深类型设深度上限，并在 CI 里跑类型检查，避免某次数据结构变深后突然 `TS2589`。
- 循环引用场景下，不要试图用类型表达「整棵图」；在边界处把图拍平（id → entity 映射），类型只描述单层。

### 7.6 与运行时深拷贝的对照

| 维度 | 类型层 `DeepReadonly` | 运行时 `deepClone` / `structuredClone` |
| --- | --- | --- |
| 作用 | 编译期禁止写 | 运行时复制值 |
| 循环引用 | 无法检测，靠深度上限 | `WeakMap`/memory map 可处理 |
| 函数 | 原样保留类型 | 通常共享引用或抛 `DataCloneError` |
| class 私有字段 | `keyof` 看不到，会丢 | 描述符复制/构造器决定 |
| 原型 | 类型上保留（结构） | 可能丢原型 |
| 代价 | 编译器实例化 | 时间/内存/语义损失 |

两者解决的是不同问题：类型层防「写错」，运行时防「改到原对象」。完整运行时分析见 [对象属性与深浅拷贝](../javascript/objects-properties-and-copy.md)。

---

## 8. 品牌类型：让 `string` 不再互相冒充

### 8.1 问题：结构化类型让同形状的值互通

**结论**：TypeScript 是结构化类型系统，`type UserId = string` 和 `type OrderId = string` 完全等价；任何 string 都能传给要求 `OrderId` 的函数，编译期抓不到「把用户 ID 当订单 ID」的错误。

```ts
type UserId = string;
type OrderId = string;

declare function cancelOrder(id: OrderId): void;
declare const userId: UserId;

cancelOrder(userId); // ✓ 编译通过，但业务上大概率是 bug
```

### 8.2 朴素品牌与 `unique symbol`

**结论**：品牌类型（branded / opaque type）用「交叉一个带唯一属性的对象类型」制造名义区分；用 `unique symbol` 作属性键比字符串键更安全，因为外部代码无法命名这个键。

```ts
// 朴素写法：字符串键可被碰撞/伪造
type NaiveUserId = string & { readonly __brand: 'UserId' };

// 更安全：unique symbol 键
declare const brand: unique symbol;
type Brand<T, B extends string> = T & { readonly [brand]: B };

type UserId = Brand<string, 'UserId'>;
type OrderId = Brand<string, 'OrderId'>;

declare function cancelOrder(id: OrderId): void;
declare const userId: UserId;

// @ts-expect-error UserId 不能当 OrderId
cancelOrder(userId);

const raw: string = userId; // ✓ 可以放宽成 string
// @ts-expect-error 任意 string 不能当 UserId
const forged: UserId = 'u_1';
```

**机制**：

- `unique symbol` 是「每个声明唯一」的符号类型，只能用于 `const` 声明或类的 `static readonly` 属性；不同模块/不同声明生成的 symbol 类型互不兼容。
- 把 symbol 键放在类型里，等于给 `string` 加了一个**运行时不存在、编译期不可构造**的标记；普通 string 没有这个属性，所以不能赋值。
- 交叉类型保留 `string` 的所有方法，`userId.toUpperCase()` 仍可用；它仍是 string 的子类型。

**边界/代价**：

- 品牌在运行时**完全擦除**：`typeof userId === 'string'`，`JSON.stringify(userId)` 就是普通字符串；从 JSON/数据库/URL 拿回来的值没有品牌，必须重新解析。
- `as UserId` 永远能绕过；品牌防的是「无意混用」，不是「恶意伪造」。安全边界仍要靠校验函数。
- 两个包各自 `declare const brand: unique symbol`，即使标签都叫 `'UserId'`，类型也不兼容（symbol 身份不同）。跨包共享品牌要共享同一个 symbol 声明或构造函数。
- 品牌会让日志、测试快照、错误信息里多出 `string & { readonly [brand]: "UserId" }`，可读性下降；只给真正需要区分的值加。

### 8.3 收口：用解析函数代替裸断言

**结论**：品牌类型必须配一个**唯一的构造入口**：要么解析并校验（`parseUserId`），要么明确标记为「可信来源，不做校验」（`unsafeUserId`）。不要让业务代码到处 `as UserId`。

```ts
const USER_ID_RE = /^u_[0-9a-f]{16}$/;

export function parseUserId(raw: string): UserId {
  if (!USER_ID_RE.test(raw)) {
    throw new RangeError(`invalid user id: ${raw}`);
  }
  return raw as UserId; // 唯一允许的断言点
}

export function isUserId(raw: string): raw is UserId {
  return USER_ID_RE.test(raw);
}

// 仅用于已经校验过的内部数据（如数据库主键），命名必须显眼
export function unsafeUserId(raw: string): UserId {
  return raw as UserId;
}
```

```mermaid
flowchart LR
    A["外部输入<br/>JSON / URL / DB row"] --> B["parseUserId(raw)<br/>运行时校验"]
    B -->|"通过"| C["UserId = string & brand"]
    B -->|"失败"| D["throw / Result"]
    C --> E["领域函数<br/>getUser(id: UserId)"]
    C --> F["序列化<br/>还原为 string"]
    F --> A
    G["as UserId<br/>裸断言"] -.->|"绕过校验，禁止"| C
```

**边界**：

- 解析函数只保证「进入领域层时是合法的」；出了边界（写日志、发 HTTP、存库）又变回 string，下次进来还要再解析。
- 抛异常 vs 返回 `Result<T, E>` 是 API 风格选择；关键是**只有一个入口**，且命名能看出是否校验。
- 类型守卫 `isUserId` 适合「可能失败但不想抛」的场景；它同样只是类型收窄，运行时仍执行正则。

### 8.4 与 zod `.brand()` 结合

**结论**：zod 的 `.brand<'UserId'>()` 把「运行时 schema 校验」和「编译期品牌」合成一步：`parse` 成功后的返回值就是品牌类型，失败则抛错；品牌本身仍是类型层的，校验来自 schema。

```ts
import { z } from 'zod';

const UserIdSchema = z
  .string()
  .regex(/^u_[0-9a-f]{16}$/, 'invalid user id')
  .brand<'UserId'>();

type UserId = z.infer<typeof UserIdSchema>; // string & z.$brand<'UserId'>

declare const input: unknown;
const id: UserId = UserIdSchema.parse(input); // 运行时校验 + 类型品牌
const result = UserIdSchema.safeParse(input); // 不抛错的版本
```

**机制**：zod 4 的 `.brand<T>()` 返回 `$ZodBranded<this, T>`，其输出类型带 `z.$brand<'UserId'>` 标记。zod 4.6.7 同时导出 `z.$brand` 与 `z.core.$brand`，二者是同一个 `unique symbol` 类型，两种写法等价；本文统一用 `z.$brand`。`.brand()` 不增加运行时校验，校验来自前面的 `.regex()`/`.uuid()` 等。

**边界/代价**：

- `.brand()` 只改类型；如果 schema 本身没有约束，`z.string().brand<'UserId'>()` 接受任意字符串——品牌不等于校验。
- `z.infer` 得到的是 zod 的品牌，不是你自己的 `Brand<T, B>`；两种品牌不要混用，否则会出现「都是 UserId 但不能互相赋值」。
- 如果打包出两份 zod 实例，`z.$brand`（即 `z.core.$brand`）的 `unique symbol` 不同，品牌可能互不兼容（dual package hazard 在类型层的表现）；库作者应把 schema 作为唯一入口导出。
- 跨 JSON 传输后品牌丢失，接收方必须重新 `parse`；不要在 DTO 类型里假设品牌能过网线。

完整边界校验策略见 [运行时边界与校验](runtime-boundary-and-validation.md)。

### 8.5 过度品牌化：什么时候不该用

| 该用 | 不该用 |
| --- | --- |
| 同形状但语义不同的 ID（`UserId`/`OrderId`） | 只在一个函数内用的临时 string |
| 单位（`Cents`/`Dollars`、`Ms`/`Seconds`） | 已经由类型系统区分的 number 子类型 |
| 安全字符串（`SanitizedHtml`/`RawHtml`） | 每个字段都包一层品牌 |
| 经过校验的输入（`Email`/`Url`） | 内部已经可信、不再跨边界的数据 |

品牌的成本是「每次跨边界都要转换 + 类型信息变长 + 新人学习成本」；收益是「编译期抓住高危混用」。只在收益明确的地方用。

---

## 9. 类型安全 builder 与 typestate

### 9.1 结论：用泛型状态参数编码调用顺序

**结论**：typestate 把「对象当前处于哪个状态」编码进类型参数，builder 的每个方法只允许在特定状态下调用，从而在编译期强制调用顺序（如「必须先 `from` 再 `select` 再 `build`」）。

```ts
interface Query {
  table: string;
  columns: string[];
}

class QueryBuilder<S extends 'empty' | 'from' | 'select'> {
  // 关键：让状态参数出现在成员类型里，否则不同状态的结构完全一样
  declare private readonly __state: S;

  private constructor(private readonly q: Partial<Query>) {}

  static create(): QueryBuilder<'empty'> {
    return new QueryBuilder<'empty'>({});
  }

  from(this: QueryBuilder<'empty'>, table: string): QueryBuilder<'from'> {
    return new QueryBuilder<'from'>({ table });
  }

  select(this: QueryBuilder<'from'>, ...columns: string[]): QueryBuilder<'select'> {
    return new QueryBuilder<'select'>({ ...this.q, columns });
  }

  build(this: QueryBuilder<'select'>): Query {
    return { table: this.q.table!, columns: this.q.columns! };
  }
}

const q: Query = QueryBuilder.create().from('users').select('id', 'name').build();

// @ts-expect-error 必须先 from
QueryBuilder.create().select('id');

// @ts-expect-error 必须先 select 才能 build
QueryBuilder.create().from('users').build();

// @ts-expect-error 不能 from 两次
QueryBuilder.create().from('users').from('other');
```

### 9.2 机制：状态参数必须「参与结构」

**结论**：只写 `class QueryBuilder<S>` 而不把 `S` 放进任何成员类型，TypeScript 会认为所有 `QueryBuilder<...>` 结构相同，状态约束失效；必须加一个 phantom 字段。

**实测证据**：把 `__state` 去掉、只保留方法上的 `this: QueryBuilder<'empty'>` 参数时，上面三个 `@ts-expect-error` 全部变成「未使用的指令」——也就是说错误调用**编译通过**了。原因是 `this` 参数不参与类型的可赋值性比较，`QueryBuilder<'from'>` 和 `QueryBuilder<'empty'>` 在没有其他成员差异时互相可赋值。

```ts
// 反例：没有 phantom 字段，状态不生效
class BadBuilder<S extends 'empty' | 'from'> {
  from(this: BadBuilder<'empty'>, table: string) { return new BadBuilder<'from'>(); }
  select(this: BadBuilder<'from'>) {}
}
// BadBuilder<'from'> 可赋给 BadBuilder<'empty'>，select 的 this 约束拦不住
```

**两种写法**：

| 写法 | 特点 | 代价 |
| --- | --- | --- |
| `declare private readonly __state: S` | 私有 phantom，外部不可见；`declare` 不生成运行时代码 | 类型展示里可能出现私有字段；需要 TS 3.7+ 的 `declare` 类字段 |
| `readonly __state?: S`（public） | 结构上可区分，写法简单 | 字段对外可见，可能被用户构造/读取 |
| 用判别联合 + 独立函数 | 不需要 class，状态即联合成员 | 链式调用体验差，代码量大 |

### 9.3 与运行时 builder 的配合

**结论**：typestate 只保证「TypeScript 调用方」的顺序；JS 调用方、`as any`、反序列化的 builder 都能绕过。运行时仍要校验。

```ts
build(this: QueryBuilder<'select'>): Query {
  if (!this.q.table || !this.q.columns?.length) {
    throw new Error('incomplete query'); // 运行时兜底
  }
  return { table: this.q.table, columns: this.q.columns };
}
```

**边界/代价**：

- **类型复杂度**：状态越多，泛型实例越多，IDE 提示和错误信息越长（错误可能显示 `QueryBuilder<"from">` 而不是「你不能在这里 build」）。
- **重构成本**：加一个状态要改所有方法的 `this` 约束和返回类型；状态转移图复杂时，类型代码会超过运行时代码。
- **API 可发现性**：用户不知道下一步能调什么，只能靠 IDE 补全；文档要配状态图。
- **无法表达动态状态**：状态在运行时由数据决定（如「根据配置决定是否允许 join」）时，typestate 无能为力，应该用运行时状态机 + 判别联合返回值。

```mermaid
stateDiagram-v2
    [*] --> Empty
    Empty --> From: from(table)
    From --> Select: select(...columns)
    Select --> [*]: build()
```

图注：未画出的转移（如 `Empty` 直接 `build`、`From` 再 `from`、`Select` 再 `select`）在类型层被拒绝；图只画合法路径。

### 9.4 适用场景

| 适合 | 不适合 |
| --- | --- |
| SDK 的流式 API（必须先 auth 再 request） | 简单配置对象（`{ a, b, c }`） |
| 测试数据 builder（必须设置必填字段） | 状态由运行时数据决定的流程 |
| 协议握手/迁移脚本（步骤严格） | 需要动态分支、回退的流程 |
| 编译期就能确定顺序的 DSL | 对外暴露给 JS 用户的 API（类型约束会被绕过） |

**实践**：优先用「判别联合 + 函数参数」表达顺序（如 `step1(): Step2`），只有在链式调用体验确实重要时才上 class + 泛型状态；并且始终保留运行时校验。

---

## 10. 类型测试：把类型当代码测

### 10.1 为什么需要类型测试

**结论**：类型也是公共 API 的一部分；重构、升级 TS、改泛型默认值都可能让类型**静默变宽**（从 `string` 变成 `any`、从必填变成可选），运行时测试完全发现不了。类型测试就是把「类型应该是什么」写成会被编译器检查的断言。

### 10.2 四种手段对比

| 手段 | 写法 | 失败条件 | 适用 | 代价 |
| --- | --- | --- | --- | --- |
| `// @ts-expect-error` | 注释在错误行上一行 | 下一行**没有**错误时报 TS2578 | 反例断言、少量边界 | 只能断言「有错」，不能断言「错在哪」 |
| `// @ts-ignore` | 注释 | 永不失败 | 临时绕过（不推荐） | 会掩盖真实错误，lint 通常禁用 |
| `tsd` | `.test-d.ts` + `expectType`/`expectError` | 类型不匹配 | 库的公开类型 | 依赖 `@tsd/typescript`，版本与主 tsc 不同步 |
| `expect-type` | `expectTypeOf<T>().toEqualTypeOf<U>()` | 类型不相等 | 任意项目、Vitest 集成 | 纯类型库，需要自己组织测试文件 |

### 10.3 `@ts-expect-error` 与 `@ts-ignore`

**结论**：两者都作用于**下一行**；`@ts-ignore` 无条件压制错误，`@ts-expect-error` 则要求下一行**必须**有错误，否则报「未使用的指令」。

```ts
// @ts-expect-error 任意 string 不能当 UserId
const bad: UserId = 'u_1';

// @ts-ignore 这一行即使没有错误也不会报
const alsoBad: UserId = 'u_1';
```

**机制**：`@ts-expect-error` 是 TS 3.9 引入的「反向断言」：编译器先正常检查下一行，如果有错就吞掉并标记已使用；如果没错误，就报 TS2578。这让「预期错误」本身也被测试覆盖，类型变宽时测试会失败。

**边界/代价**：

- 只作用于下一行；多行表达式要放在报错的那一行之前。
- 不能断言「错误的类型是什么」，只能断言「有错误」；精确断言用 `Equal`/`expect-type`。
- `@ts-ignore` 应该被 lint 禁止（`@typescript-eslint/ban-ts-comment`）；迁移老代码时用 `@ts-expect-error` 并加说明。

### 10.4 类型级断言：`Expect<Equal<A, B>>`

**结论**：工程上把 `Equal` 当作「类型测试的严格相等断言」：`Expect<Equal<A, B>>` 编译通过，表示 `A`、`B` 类型恒等；它比普通可赋值性更严格，能抓住 `any` 逃逸和修饰符丢失。

```ts
// 测试工具：定义即条件类型篇 §2.1 的 Equal 技巧；放到 types/assert.ts 供所有 *.test-d.ts 复用
type Equal<X, Y> =
  (<T>() => T extends X ? 1 : 2) extends
  (<T>() => T extends Y ? 1 : 2) ? true : false;

type Expect<T extends true> = T;

type _1 = Expect<Equal<Partial<{ a: string }>, { a?: string }>>;

declare function parse(input: string): { ok: true; value: number } | { ok: false; error: string };
type _2 = Expect<Equal<ReturnType<typeof parse>, { ok: true; value: number } | { ok: false; error: string }>>;

// @ts-expect-error 类型不相等时，Expect<false> 不满足约束
type _3 = Expect<Equal<string, number>>;
```

**机制**：`Equal` 为什么用「两个泛型函数签名」逼近类型恒等、为什么能区分 `any`/`readonly`/`?`，推导见 [条件类型、映射类型与模板字面量类型](conditional-mapped-and-template-types.md) §2.1；这里只保留工程用法。

**工程用法**：断言成功就是该 `type` 别名编译通过；失败时 `Expect<false>` 不满足 `true` 约束，错误会定位到断言行。把断言集中到 `.test-d.ts`，由 `tsc --noEmit` 或 `tsd` 统一跑（10.7），不要让业务代码承担类型断言。

**边界**：

- `Equal` 不是语言规范的一部分，是社区技巧；极少数交叉类型/条件类型边缘情况可能误判。`expect-type` 的内部实现更复杂，库作者优先用它。
- 只能做「相等/不等」断言；要断言「可赋值」用 `expectTypeOf<T>().toMatchTypeOf<U>()` 或 `const x: U = value`。
- 断言失败时的错误信息通常只显示 `false` 不满足 `true`，不如 `expect-type` 的可读性好。

### 10.5 `tsd`：库作者的传统选择

**结论**：`tsd` 读取 `package.json` 的 `types` 入口，运行 `.test-d.ts` 里的 `expectType`/`expectError`，是发布前验证公开类型的常用工具；但它**自带 TypeScript**，不等于你项目用的 TS 版本。

```ts
// index.test-d.ts
import { expectType, expectError } from 'tsd';
import { parseUserId, type UserId } from './index';

expectType<UserId>(parseUserId('u_0123456789abcdef'));
expectError(parseUserId(123)); // number 不是 string，类型层报错
// 注意：parseUserId('not-a-user-id') 的类型是合法的（运行时才抛错），
// 类型测试抓不到这种错误，必须另写运行时测试。
```

**关键事实（npm 元数据核对）**：`tsd@0.33.0` 依赖 `@tsd/typescript@^5.9.2`，也就是说它用 **5.9 的检查器**跑类型测试，而不是你项目里的 TS 7.0.2。好处是稳定、不受项目 TS 升级影响；坏处是**测不到 TS 7 的新行为**。在 TS 7 基线项目里，tsd 仍可作为「5.9 兼容性」测试，但 7.0 语义要用 `tsc --noEmit` + `expect-type` 覆盖。

**边界**：`expectError` 只断言「有错误」；`expectType` 是**严格同型**断言（双向可赋值 + 类型标识），宽松的可赋值断言用 `expectAssignable`；tsd 需要 `types` 字段和 `test-d` 目录约定，配置不灵活。

### 10.6 `expect-type`：纯类型、跟随你的 tsc

**结论**：`expect-type` 是纯类型库（无运行时依赖），通过 `expectTypeOf<T>()` 链式断言，跟随项目安装的 TypeScript 版本；适合 Vitest 的 `typecheck` 模式或独立的 `tsc --noEmit`。

```ts
import { expectTypeOf } from 'expect-type';
import { parseUserId, type UserId } from './index';

expectTypeOf<Partial<{ a: string }>>().toEqualTypeOf<{ a?: string }>();
expectTypeOf<string>().not.toEqualTypeOf<number>();
expectTypeOf<{ a: 1 }>().toMatchTypeOf<{ a: number }>();
expectTypeOf(parseUserId).returns.toEqualTypeOf<UserId>();
```

**机制**：所有断言都在类型层，编译通过即测试通过；运行时不产生代码（`expectTypeOf` 调用被擦除）。`toEqualTypeOf` 比 `toMatchTypeOf` 严格，能区分 `any`/`readonly`/可选。

**边界**：需要把测试文件纳入 `tsc` 的 `include`；错误信息比 `Equal<false>` 友好，但复杂类型仍可能很长；不检查运行时行为（运行时断言另写）。

### 10.7 CI 中怎么跑

**结论**：类型测试的最小闭环是「一个独立的 tsconfig + `tsc --noEmit`」；库再加 `tsd`/`expect-type`，应用可以只跑 `tsc --noEmit` + 少量 `@ts-expect-error`。

```jsonc
// tsconfig.type-tests.json
{
  "extends": "./tsconfig.json",
  "compilerOptions": {
    "noEmit": true,
    "strict": true,
    "types": []
  },
  "include": ["src/**/*.test-d.ts", "src/**/*.type-test.ts"]
}
```

```jsonc
// package.json
{
  "scripts": {
    "typecheck": "tsc --noEmit",
    "test:types": "tsc -p tsconfig.type-tests.json"
  }
}
```

要点：

- 测试文件用 `.test-d.ts` 或 `*.type-test.ts`，避免被运行时测试框架收集执行。
- `noEmit: true` 只做检查；CI 里和单测并行跑。
- Vitest 用户可开 `test.typecheck.enabled`，它会调用 `tsc`/`vue-tsc` 检查 `.test-d.ts`，本质仍是 `tsc --noEmit`。
- **TS 7 注意**：7.0 不提供 compiler API（计划 7.1 补），依赖 TypeScript API 的工具需要 `@typescript/typescript6` 过渡；`expect-type` 是纯类型库不受影响，`tsd` 因自带 5.9 检查器也不受影响，但两者都不能替代 7.0 的 `tsc --noEmit`。

### 10.8 `dtslint` 的历史定位

**结论**：`dtslint` 是 DefinitelyTyped 早期的类型测试工具，用 `// $ExpectType` / `// $ExpectError` 注释和「多 TS 版本矩阵」跑测试；它已经被更轻量的 `tsd`/`expect-type`/`eslint-plugin-expect-type` 取代，新项目不应再选。

**机制**：dtslint 读取测试文件里的 `$ExpectType` 注释，对每个支持的 TS 版本跑 `tsc`，比较推断出的类型字符串；`$ExpectError` 断言下一行报错。它强依赖「打印类型字符串」和版本矩阵，速度慢、对格式化敏感。

**边界**：npm 上 `dtslint@4.2.1` 的 peer 仍是 `typescript >= 3.0.0-dev` 系列，维护停留在旧时代；DefinitelyTyped 的工具链已转向 `@definitelytyped/*` 与基于 ESLint 的 `$ExpectType` 检查，dtslint 不再是新项目的选择。读老库时认识 `$ExpectType` 即可，不要在新项目引入。

---

## 11. 库作者的类型 API 设计

### 11.1 七条原则

| 原则 | 做法 | 反例 |
| --- | --- | --- |
| 泛型默认值安全 | `<T = unknown>` | `<T = any>` 静默关闭检查 |
| 推断友好 | 把类型参数放在参数位置 | `<T>` 只出现在返回值，无法推断 |
| 不强迫断言 | 接受 `unknown`，用 guard/parser 收窄 | 让用户 `as Foo` |
| 不泄漏内部类型 | 只导出公共类型，品牌 symbol 不导出 | `export type InternalState = ...` |
| 显式导出类型 | `export type { Foo }` | 依赖默认导出/隐式推断 |
| 用 `satisfies` 校验配置 | 保留字面量键，同时检查形状 | 注解成 `Record<string, ...>` 丢键 |
| 把类型变更当 semver | 类型破坏 = breaking change | 「运行时没变，算 patch」 |

### 11.2 泛型默认值：`unknown` 而不是 `any`

```ts
// 不好：T 推不出来时静默变成 any
declare function request<T = any>(url: string): Promise<T>;
```

```ts
// 好：默认 unknown，强制调用方收窄
declare function request<T = unknown>(url: string): Promise<T>;

interface User { id: string }
const a = await request('/api/user'); // unknown，使用前必须检查
const b = await request<User>('/api/user'); // 显式指定
```

**机制**：默认值只在「没有推断来源」时生效；`any` 默认会让所有下游检查失效，`unknown` 默认把「未知」诚实地传给调用方。

**边界**：`unknown` 会增加调用方负担；对「一定会返回某种形状」的 API，可以用重载或必填泛型参数，而不是默认 `any`。

### 11.3 推断友好：类型参数要能被参数推断

```ts
// 不好：T 只在返回值，调用方无法推断，只能显式指定或落到默认值
declare function makeBad<T = unknown>(): T;

// 好：T 出现在参数，返回值跟随
declare function make<T>(value: T): T;

// 用 NoInfer 防止默认值/配置项污染推断
interface Store<S> { getState(): S }
declare function createStore<S>(initial: S, devtools?: NoInfer<S>): Store<S>;
```

**边界**：`NoInfer` 只阻止指定位置推断，不要滥用；过度约束（如 `T extends object`）会把合法输入挡在外面。

### 11.4 不要强迫调用方断言

**结论**：库的返回值应该尽量精确；如果只能返回宽类型，提供类型守卫或解析函数，而不是让用户 `as`。

```ts
// 不好：返回 any，用户只能断言
function parseConfig(raw: string): any { /* ... */ }

// 好：返回 unknown + 守卫
interface Config { port: number }
declare function parseConfigSafe(raw: string): unknown;
declare function isConfig(x: unknown): x is Config;

// 更好：解析即校验（zod/valibot），返回 Result
import { z } from 'zod';
const ConfigSchema = z.object({ port: z.number().int().positive() });
type ParsedConfig = z.infer<typeof ConfigSchema>;
```

**边界**：运行时校验有成本；对内部可信数据可以用 `unsafe*` 函数并命名标注，但不要把它当默认。

### 11.5 不泄漏内部类型

```ts
// 内部实现
type InternalState = { phase: 'idle' | 'running'; buffer: Uint8Array };

// 对外只导出必要类型
export type PublicStatus = 'idle' | 'running';
export type { Result } from './result';
```

**机制**：导出的类型就是 API 契约；一旦用户依赖，改名/改结构就是 breaking change。品牌 symbol、内部状态机、实现细节类型都应该保持私有。

**边界**：完全不导出会导致用户无法标注变量；折中是导出「语义化别名」而不是内部结构。`export type` 在 `verbatimModuleSyntax`/`isolatedModules` 下是必须的，见 [模块、声明文件与发布](modules-declarations-and-publishing.md)。

### 11.6 `satisfies`：校验配置但不丢字面量

**结论**：`satisfies` 在保留表达式推断类型的同时检查它是否满足某个类型；配置对象用它，既能校验形状，又能保留键的字面量联合。

```ts
const routes = {
  home: { path: '/' },
  user: { path: '/users/:id' },
} satisfies Record<string, { path: string }>;

type RouteKey = keyof typeof routes; // 'home' | 'user'（没有丢）

// 对比：注解会拓宽
const widened: Record<string, { path: string }> = routes;
type WidenedKey = keyof typeof widened; // string
```

**边界**：`satisfies` 不改变运行时；它不能替代运行时校验；对函数返回值使用时要确保返回类型确实被检查，而不是被上下文推断掩盖。

### 11.7 类型层面的 semver：哪些变更算 breaking

| 变更 | 是否 breaking | 原因 |
| --- | --- | --- |
| 参数对象新增必填属性 | 是 | 现有调用方缺字段 |
| 返回值新增必填属性 | 可能 | 解构/构造返回值的代码可能不兼容 |
| 返回值从 `T` 收窄为 `T & X` | 通常否 | 更精确，但可能影响重载/相等断言 |
| 参数从 `T` 放宽为 `T \| U` | 可能 | 取决于参数是输入还是回调：输入变宽通常安全，回调类型方差可能不兼容 |
| 属性从可变改为 `readonly` | 是 | 现有写入代码报错 |
| 属性从必填改为可选 | 是 | 读取方可能不再能直接访问 |
| 泛型默认值改变 | 是 | 未显式传参的调用方类型变化 |
| 删除/重命名导出类型 | 是 | 直接编译失败 |
| `interface` 改 `type` | 是 | 声明合并失效 |
| 添加品牌 | 是 | 现有 string/number 不再可赋值 |
| `any` 改 `unknown` | 是 | 调用方需要收窄 |

**实践**：类型变更写进 changelog，标注「Type-only breaking」；重大版本用 `@deprecated` 过渡；用 `api-extractor` 生成 API report 做 diff。

### 11.8 `arethetypeswrong` / `publint` 预告

**结论**：发布前用 `@arethetypeswrong/cli` 检查「类型解析是否与运行时入口一致」（ESM/CJS 伪装、`types` 条件、默认导出错配），用 `publint` 检查 `package.json` 的发布配置；这两个工具解决的是「包发出去后用户解析不到正确类型」的问题。

```bash
npx @arethetypeswrong/cli --pack .
npx publint
```

细节（`exports` 条件、`types` 字段、双格式发布）见 [模块、声明文件与发布](modules-declarations-and-publishing.md)。

---

## 12. 反模式与团队规范

### 12.1 把工具类型当业务逻辑

**结论**：类型只能约束「编译期能看见的形状」，不能替代运行时规则；把权限、状态机、金额计算规则只写在类型里，等于没有实现。

| 反模式 | 问题 | 正确做法 |
| --- | --- | --- |
| 只用 `type Role = 'admin' \| 'user'` 控制权限 | 运行时角色来自 token，类型不校验 | 运行时 guard + 类型收窄 |
| 用 typestate 表达订单状态机 | JS 调用方/数据库数据可绕过 | 运行时状态机 + 判别联合 |
| `as User` 处理 API 响应 | 未校验字段 | zod/valibot 解析 |
| 用 `DeepReadonly` 当不可变保证 | 运行时仍可改 | `Object.freeze` + 不可变更新 |

### 12.2 层层嵌套导致 IDE 卡顿

**症状**：hover 一个变量要几秒；补全变慢；`tsc` 报 `TS2589`；`--extendedDiagnostics` 的 `Instantiations` 达到百万级。

**诊断**：

```bash
tsc --noEmit --extendedDiagnostics
tsc --generateTrace trace --noEmit
```

再用 `@typescript/analyze-trace` 分析生成的 trace。

**修复优先级**：

1. 给递归类型加深度上限（7.5）。
2. 用 `interface` 代替大型交叉/映射类型，利用惰性求值。
3. 拆小联合：把 50 个成员的字面量联合拆成层级/判别联合。
4. 避免「模板字面量 × 大联合 × 分配式条件」的三重组合。
5. 给复杂类型起名字（类型别名），避免每次内联展开。
6. 把类型检查从业务热路径移到包边界，用 `.d.ts` 固化。

### 12.3 `any` 逃逸

| 逃逸方式 | 后果 | 替代 |
| --- | --- | --- |
| `as any` | 关闭该表达式所有检查 | `unknown` + 收窄 |
| `@ts-ignore` | 静默吞错 | `@ts-expect-error` + 说明 |
| `Function` | 参数/返回值全 any | 具体函数签名 |
| `object` | 不能索引，但能接受接口/数组 | 需要「任意非原始值」参数时用它；要可索引字典才用 `Record<string, unknown>` |
| `{}` | 接受几乎所有非空值 | 明确形状 |
| `!` 非空断言 | 运行时可能 null | 判空 + 提前返回 |

注意：`Record<string, unknown>` 需要索引签名，没有索引签名的 `interface` 与数组**不满足**它；这两种值要用 `object`。确实要按字符串键索引时，先显式转成 `Record<string, unknown>` 视图（必要时经 `unknown` 中转）。

### 12.4 过度品牌化

见 8.5。额外一条：不要给「已经由运行时 schema 保证」的值再加品牌；品牌应该加在**跨边界**的领域 ID 上，而不是每个内部变量。

### 12.5 用类型断言替代校验

**结论**：`as` 是「向编译器承诺」，不是「向运行时证明」；外部输入必须校验，内部不变量才可以用断言。

```ts
interface User { id: string }
declare const UserSchema: { parse(input: unknown): User };
declare const res: Response;

// 危险：API 返回什么就信什么
const user = (await res.json()) as User;

// 安全：解析后再用
const safeUser = UserSchema.parse(await res.json());
```

**边界**：校验有性能成本；对高频内部调用可以只在边界校验一次，之后用品牌/不可变类型传递「已校验」的事实。

### 12.6 团队规范建议

| 规范 | 理由 |
| --- | --- |
| 业务代码只用浅层工具类型（`Partial`/`Pick`/`Omit`/`Record`） | 可读性优先，深层类型集中在基础设施 |
| 类型体操集中在 `packages/types` 或 `src/lib/types` | 一处维护、一处测试、避免散落 |
| 公共 API 必须有类型测试（`expect-type`/`tsd`） | 防止类型静默变宽 |
| 禁止 `@ts-ignore`；`@ts-expect-error` 必须带原因 | 让抑制可审计 |
| 品牌类型只用于 ID/单位/安全字符串 | 控制转换成本 |
| 深度递归类型必须有深度上限和性能检查 | 防止 `TS2589` 与 IDE 卡顿 |
| CI 跑 `tsc --noEmit` + 类型测试；库加 `attw`/`publint` | 把类型当质量门禁 |
| Code review 检查「`as` 是否在边界外」 | 断言是最常见的类型漏洞 |

---

## 13. 高频追问集

**Q1：`Partial<T>` 怎么实现？为什么是浅的？**
期望答案：`type Partial<T> = { [P in keyof T]?: T[P] }`，同态映射遍历 `keyof T`，给每个属性加 `?`；它只处理第一层，嵌套对象类型不变。它保留 `readonly`；对数组会得到 `(T | undefined)[]`；开启 `exactOptionalPropertyTypes` 后 `{ a: undefined }` 不再合法。深层要自己写 `DeepPartial`。

**Q2：`Pick` 和 `Omit` 的区别？`Omit` 对联合类型为什么会出问题？**
期望答案：`Pick<T, K extends keyof T>` 保留指定键，未知键报错；`Omit<T, K extends keyof any> = Pick<T, Exclude<keyof T, K>>` 删除指定键，键名拼错不报错。对联合类型，`keyof (A | B)` 只取公共键，`Omit` 不是分配式的，所以 `Omit<A | B, 'kind'>` 会塌缩成公共剩余键（常常是 `{}`）。修复：`type DistributiveOmit<T, K extends PropertyKey> = T extends unknown ? Omit<T, K> : never`。

**Q3：`ReturnType` 的原理？重载和泛型函数分别拿到什么？**
期望答案：`T extends (...args: any) => infer R ? R : any`，用 `infer R` 抽返回值，失败回退 `any`。重载只取**最后一个**签名（实现签名不参与）；泛型函数会被单态化，`ReturnType<typeof identity>` 是 `unknown`（若 `T extends string` 则是 `string`），拿不到「传入什么返回什么」的多态关系。异步函数得到 `Promise<T>`，要 `Awaited<ReturnType<F>>` 才拿到 `T`。

**Q4：`Awaited` 怎么递归？为什么在 `lib.es5.d.ts`？**
期望答案：先排除 `null | undefined`；再匹配「对象 + 有可调用 `then`」的 thenable，用 `infer F` 取 `then` 的第一个回调，`infer V` 取回调参数，递归 `Awaited<V>`；非 thenable 原样返回。它描述语言级 `await` 的拆包语义，不依赖 Promise 库，所以放在 `lib.es5.d.ts`（L1568）；`Promise` 接口在 `lib.es2015.promise.d.ts`。它对联合分配，`Awaited<string | Promise<number>>` 是 `string | number`。

**Q5：`Exclude` 和 `Omit` 的区别？**
期望答案：`Exclude<T, U>` 筛**联合成员**，按可赋值性删除，裸 `T` 触发分配律；`Omit<T, K>` 删**对象属性**，内部是 `Pick<T, Exclude<keyof T, K>>`。`Exclude` 用于 `'a' | 'b'` 去成员，`Omit` 用于对象去字段；`Omit` 对联合不分配，需要 `DistributiveOmit`。

**Q6：如何做品牌类型？`unique symbol` 比字符串键好在哪？运行时能校验吗？**
期望答案：`declare const brand: unique symbol; type Brand<T, B extends string> = T & { readonly [brand]: B }`，再配 `parseUserId(raw): UserId` 作为唯一入口。`unique symbol` 每个声明唯一、外部无法命名该键，避免字符串键碰撞/伪造；字符串键 `__brand` 容易和别的类型撞。品牌在运行时完全擦除，`typeof` 仍是 `string`，JSON 后丢失，必须在边界重新解析；`as UserId` 永远能绕过。与 zod 结合：`z.string().regex(...).brand<'UserId'>()`，校验来自 schema，品牌只是类型。

**Q7：如何写类型测试？`@ts-expect-error` 和 `@ts-ignore` 有什么区别？**
期望答案：`@ts-ignore` 无条件压制下一行错误，永不失败；`@ts-expect-error` 要求下一行必须有错误，否则报 TS2578，是反向断言。精确相等用 `Expect<Equal<A, B>>` 或 `expect-type` 的 `toEqualTypeOf`；库可用 `tsd`。CI 里用独立 `tsconfig.type-tests.json` + `tsc --noEmit`，Vitest 可开 `typecheck`。TS 7 没有 compiler API（7.1 计划），依赖 API 的工具用 `@typescript/typescript6`；`tsd` 自带 5.9 检查器，测不到 7.0 语义。

**Q8：工具类型有性能代价吗？怎么定位？**
期望答案：有，代价在编译器：映射/条件/递归类型会增加实例化次数和类型大小；深递归、大联合、模板字面量组合会导致 `TS2589`、IDE 卡顿、`tsc` 变慢。用 `tsc --extendedDiagnostics` 看 `Instantiations`/`Types`，`--generateTrace` + `@typescript/analyze-trace` 定位具体类型；修复靠深度上限、`interface` 惰性、拆联合、命名别名、避免三重组合。运行时零成本，但编译期不是免费。

**Q9：`DeepPartial` 怎么处理数组、函数、`Map`、`Set`、`Date`？循环引用怎么办？**
期望答案：分支顺序：函数先原样返回（否则调用签名丢），数组用 `readonly (infer U)[]` 递归元素，`Map`/`Set` 用 `infer` 抽键值递归，`Date`/`RegExp` 原样返回，最后普通对象 `{ [K in keyof T]?: DeepPartial<T[K]> }`。类型层无法检测循环引用，自引用类型靠惰性展开，强制完全展开时可能 `TS2589`；用深度参数（`Prev` 元组）截断，或避免在类型层表达整张图。运行时循环引用用 `WeakMap`，见 JS 深拷贝文档。

**Q10：类型安全 builder 怎么实现？为什么只加 `this` 参数不够？**
期望答案：用泛型状态参数 `QueryBuilder<S extends 'empty' | 'from' | 'select'>`，每个方法用 `this: QueryBuilder<'...'>` 限制可调用状态，并返回下一个状态。只加 `this` 参数不够，因为 `this` 参数不参与可赋值性比较，去掉 phantom 字段后 `QueryBuilder<'from'>` 和 `QueryBuilder<'empty'>` 结构相同、互相可赋值，错误顺序会编译通过（实测）。必须加 `declare private readonly __state: S` 之类的 phantom 成员，让状态参与结构。运行时仍要兜底校验，类型状态会被 JS/`as any` 绕过。

**Q11：库作者如何避免类型破坏性变更？**
期望答案：把类型当 API：新增必填属性、收窄/放宽参数、改 `readonly`/可选性、改泛型默认值、删导出、`interface` 改 `type`、加品牌都可能是 breaking；在 changelog 标注 type-only breaking，用 `@deprecated` 过渡，`api-extractor` 做 API report diff；发布前 `attw`/`publint` 检查类型解析。默认泛型用 `unknown` 不用 `any`，不泄漏内部类型，公共 API 配类型测试。

---

## 14. 参考资料

- TypeScript Handbook · Utility Types：<https://www.typescriptlang.org/docs/handbook/utility-types.html>（各工具类型的官方说明与示例）
- TypeScript Handbook · Mapped Types：<https://www.typescriptlang.org/docs/handbook/2/mapped-types.html>（同态映射、修饰符）
- TypeScript Handbook · Conditional Types：<https://www.typescriptlang.org/docs/handbook/2/conditional-types.html>（`infer`、分配式条件类型）
- TS 4.5 Release Notes · `Awaited`：<https://www.typescriptlang.org/docs/handbook/release-notes/typescript-4-5.html>
- TS 5.4 Release Notes · `NoInfer`：<https://www.typescriptlang.org/docs/handbook/release-notes/typescript-5-4.html>
- TS 4.8 Release Notes · `NonNullable` 变更：<https://www.typescriptlang.org/docs/handbook/release-notes/typescript-4-8.html>
- TS 3.5 Release Notes · `Omit`：<https://www.typescriptlang.org/docs/handbook/release-notes/typescript-3-5.html>
- TS 4.1 Release Notes · 模板字面量类型与 `Uppercase` 家族：<https://www.typescriptlang.org/docs/handbook/release-notes/typescript-4-1.html>
- 标准库源码锚点：`typescript@6.0.3` 包内 `lib/lib.es5.d.ts` L322（`ThisParameterType`）、L327（`OmitThisParameter`）、L1568（`Awaited`）、L1583–L1683（对象/联合/函数/字符串/`NoInfer`/`ThisType`）；`lib/lib.es2015.promise.d.ts` L17（`PromiseConstructor`）。7.0.2 平台包同名文件行号一致。
- 编译器锚点：`src/compiler/checker.ts`（条件类型/映射类型实例化、重载解析）、`src/compiler/types.ts`（类型种类）；7.0 Go 实现未逐行核实。
- `tsd`：<https://github.com/tsdjs/tsd>（npm `tsd@0.33.0`，依赖 `@tsd/typescript@^5.9.2`）
- `expect-type`：<https://github.com/mmkal/expect-type>（npm `expect-type@1.4.0`）
- `dtslint`：<https://github.com/microsoft/dtslint>（npm `dtslint@4.2.1`，历史工具）
- `@arethetypeswrong/cli`：<https://github.com/arethetypeswrong/arethetypeswrong.github.io>
- `publint`：<https://publint.dev>
- zod · Branded types：<https://zod.dev>（`zod@4.6.7` 的 `.brand()` 类型定义已核对）
- 兄弟专题：[类型系统基础](type-system-foundations.md)、[联合类型、收窄与控制流](union-narrowing-and-flow.md)、[泛型与类型推断](generics-and-inference.md)、[条件类型、映射类型与模板字面量类型](conditional-mapped-and-template-types.md)、[运行时边界与校验](runtime-boundary-and-validation.md)、[模块、声明文件与发布](modules-declarations-and-publishing.md)、[tsconfig、构建与类型性能](tsconfig-build-and-type-performance.md)
- JavaScript 对照：[对象属性与深浅拷贝](../javascript/objects-properties-and-copy.md)（运行时深拷贝、冻结、原型与描述符）

---

## 附：一页速记

**全景**
1. 工具类型只有两块原语：映射（`[P in keyof T]`）改形状，条件（`T extends U ? X : Y` + `infer`）做选择；`Uppercase` 家族与 `NoInfer` 是编译器 intrinsic，`ThisType` 是标记接口。
2. 对象六件套：`Partial`/`Required`/`Readonly`/`Pick`/`Omit`/`Record`；联合三件套：`Exclude`/`Extract`/`NonNullable`；函数六件套：`Parameters`/`ConstructorParameters`/`ReturnType`/`InstanceType`/`ThisParameterType`/`OmitThisParameter`；异步 `Awaited`。

**对象**
3. `Partial<T> = { [P in keyof T]?: T[P] }`，浅层、保留 `readonly`；数组变 `(T | undefined)[]`。
4. `Required<T> = { [P in keyof T]-?: T[P] }`，`-?` 会去掉随可选性出现的 `undefined`，不是 `Partial` 的严格逆运算。
5. `Readonly<T>` 浅只读；`Readonly<Map>` 仍能 `.set()`，要用 `ReadonlyMap`；不冻结运行时。
6. `Pick` 未知键报错；`Omit` 的 `K extends keyof any` 让拼错键静默通过；`Omit` 对联合不分配，用 `DistributiveOmit`。
7. `Record<K, T>` 联合键必须齐全；`Record<string, unknown>` 不是 `{}`。

**联合**
8. `Exclude`/`Extract` 靠裸 `T` 的分配律逐成员筛选；`Exclude` 筛类型，`Omit` 删字段。
9. `NonNullable<T> = T & {}`（4.8+），`NonNullable<unknown>` 是 `{}`，不去 `void`/falsy。

**函数**
10. `Parameters`/`ReturnType` 用 `infer` 抽参数元组/返回值；重载只取最后一个，泛型函数单态化（`ReturnType` 常为 `unknown`）。
11. `ConstructorParameters`/`InstanceType` 约束是 `abstract new`，可接受抽象类；传 `typeof Class`。
12. `ThisParameterType` 用 `this: infer U, ...args: never` 抽 `this`；`OmitThisParameter` 重建 `(...args: A) => R`。
13. 柯里化类型只适合固定一元链；可选/rest/重载/泛型会失真。

**异步**
14. `Awaited` 递归拆 thenable：排除 null/undefined → 匹配 `then` → 抽回调参数 `V` → `Awaited<V>`；在 `lib.es5.d.ts` L1568，不在 promise 库。

**字符串/推断**
15. `Uppercase` 家族只对字面量求值，`Uppercase<string>` 不等于 `string`；TS 7 按 Unicode 码点处理模板字面量。
16. `NoInfer` 阻止指定位置参与推断（5.4）；`ThisType` 只对对象字面量上下文有效。

**深类型**
17. `DeepPartial` 分支顺序：函数 → 数组 → `Map`/`Set` → `Date`/`RegExp` → 普通对象；`DeepReadonly` 的 `Map`/`Set` 要换 `ReadonlyMap`/`ReadonlySet`。
18. 类型层无法检测循环；递归有实例化上限，强制展开会 `TS2589`；用 `Prev` 元组做深度上限。

**品牌/typestate**
19. 品牌：`declare const brand: unique symbol; type Brand<T, B extends string> = T & { readonly [brand]: B }`；运行时擦除，必须用解析函数收口；zod `.brand()` 把校验和品牌结合。
20. typestate：泛型状态参数 + `this` 约束 + **phantom 私有字段**（否则状态不参与结构比较）；运行时仍要兜底。

**类型测试/库设计**
21. `@ts-ignore` 永不失败，`@ts-expect-error` 要求下一行有错（否则 TS2578）；`Equal<A,B>` 做严格相等，`expect-type` 更可读，`tsd` 自带 5.9 检查器。
22. CI：独立 tsconfig + `tsc --noEmit`；库加 `tsd`/`expect-type` + `attw`/`publint`。
23. 库类型 API：默认 `unknown` 不用 `any`；类型参数放参数位置；不泄漏内部类型；`satisfies` 校验配置；类型变更按 semver 处理。

**一句话**
> 工具类型是「用类型描述类型变换」的最小工具箱：先问「我要改形状还是筛成员」，再选映射或条件；深递归、品牌、typestate 都是在这两块原语上叠出来的，叠得越深，越要问一句——**这点类型安全，值不值得编译器和团队付出的代价**。

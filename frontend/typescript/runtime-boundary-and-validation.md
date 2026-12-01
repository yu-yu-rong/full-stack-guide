# 运行时边界与类型安全：校验、契约与错误建模

> 一句话概括：TypeScript 只能保证「编译期你以为的类型」，凡是跨过程序边界的数据——HTTP 响应、`JSON.parse`、`localStorage`、URL、环境变量、`postMessage`、第三方 SDK——都必须在边界处用一次运行时解析变成领域类型，内部只传递已解析类型；本文讲这条边界怎么划、用什么工具守、守不住时代价是什么。

预计阅读时间：大约 110 分钟

所属主题：[TypeScript 常见面试题总结](summary.md)

本文以 **TypeScript 7.0.2** 为基线（2026-07-08 GA 的 Go 原生移植编译器，npm `typescript@latest` 为 7.0.2），**TypeScript 6.0**（2026-03-23，最后一个 JS 实现版本）作迁移对照，5.x 行为只在单独标注处作历史对照。6.0/7.0 的默认值直接影响本文示例的编译语境：`strict: true` 让 `useUnknownInCatchVariables` 默认开启；`types: []` 意味着用 `process.env` 时必须显式把 `@types/node` 加进 `types`。类型系统锚点引用官方 Handbook / Release Notes 与 `lib.*.d.ts`；编译器实现锚点用 TypeScript 6.0 的 `src/compiler/*.ts`，7.0 的 Go 实现只注明「对应模块」，不逐行引用 Go 文件路径（7.0 暂不提供 compiler API，计划在 7.1 提供）。运行时库版本以 2026-11-30 的 npm registry 为准，统一列在 3.1。

---

## 0. 阅读路线与目录

| 读者 | 建议阅读 | 关注点 |
| --- | --- | --- |
| 初级（1 年内） | 1、2.1～2.2、3.1、6.1、7.1～7.2 | 为什么 `JSON.parse` 是 `any`、`as` 为什么不算校验、zod 最小用法 |
| 中级（1～3 年） | 2、3、4、5、6、7 | parse-don't-validate、schema 与类型一致性、错误建模 |
| 高级（3 年+） | 3.6～3.7、4.3、5.3、8、9、10 | 选型边界、契约漂移、DTO 分层、双重校验与性能代价 |
| 选型/架构 | 3.6、5.5～5.6、10 | 契约单一事实源、代码生成 vs 运行时校验、治理分工 |

目录：

1. 类型擦除：编译期与运行时的鸿沟
2. Parse, don't validate：把 `unknown` 变成领域类型
3. 运行时校验库对比与选型
4. schema 与类型的一致性
5. API 契约与代码生成
6. 环境与配置
7. 错误建模
8. DTO 与领域类型分层
9. 数据库与 ORM 类型
10. 边界与代价
11. 高频追问集
12. 参考资料
13. 附：一页速记

---

## 1. 类型擦除：编译期与运行时的鸿沟

**结论**：TypeScript 的类型注解在编译后被完全擦除，运行时只剩 JavaScript 值；因此任何「类型标注」都不构成对运行时数据的检查，`as` 只是让编译器闭嘴，不产生任何校验代码。

### 1.1 擦除之后还剩什么

**机制**：`tsc` 的类型检查发生在编译期，产物里没有类型信息。大部分语法是纯注解（`: T`、`interface`、`type`、泛型参数、`as`、`satisfies`、`!`），擦除后不留痕迹；少数语法会生成运行时代码：

| 语法 | 擦除后 | 说明 |
| --- | --- | --- |
| 类型注解、`interface`、`type` | 无 | 纯编译期 |
| 泛型、`as`、`satisfies`、非空 `!` | 无 | 只影响检查 |
| `import type` / 类型导入 | 无 | `verbatimModuleSyntax` 下必须显式区分 |
| `enum` | 生成对象（`const enum` 内联） | 唯一「带运行时产物」的常见类型语法，见 [类、装饰器与运行时](classes-decorators-and-runtime.md) |
| 标准装饰器 | 生成 `__esDecorate`/`__runInitializers` helper 调用 | 装饰器函数本身是运行时代码；`__decorate`/`__metadata`/`__param` 属于 legacy 装饰器 |
| 构造器参数属性 `constructor(private x: T)` | 生成 `this.x = x` | 参数类型仍被擦除 |

**边界**：擦除意味着「同一份源码，类型再漂亮，运行时也可能收到完全不符合类型的值」。更隐蔽的是**类型只描述你相信的世界**：接口 `User` 写在那里，不代表任何地方真的产生过 `User`。

**实践**：把类型系统当「编译期的文档 + 局部推理工具」，把运行时校验当「进入程序的数据的安检门」。两者是互补关系，不是替代关系。类型擦除与 `isolatedModules`/`verbatimModuleSyntax` 的工程影响见 [模块、声明与发布](modules-declarations-and-publishing.md)。

### 1.2 不可信输入清单

**结论**：凡是从「你的代码之外」进入的值都不可信——不只是网络，还包括浏览器存储、URL、环境变量、跨窗口消息、第三方 SDK，以及被 ORM 类型「担保」过的数据库行。

| 来源 | 编译期拿到的类型 | 运行时真实情况 | 典型事故 |
| --- | --- | --- | --- |
| `fetch(...).json()` | `Promise<any>` | 任意 JSON，可能是 HTML 错误页 | `data.items.map` 崩在 `undefined` |
| `JSON.parse(text)` | `any` | 任意值 | 数字 ID 变字符串、字段缺失 |
| 请求体 / query（服务端） | 由你标注 | 攻击者可构造任意结构 | 批量赋值、类型混淆 |
| `localStorage` / `sessionStorage` | `string \| null` | 旧版本写入的旧结构、被用户篡改 | 升级后读旧缓存崩溃 |
| URL 参数 / 路由参数 | `string`（甚至 `any`） | 任意字符串、重复参数、编码差异 | `Number("abc")` → `NaN` |
| 环境变量 | `string \| undefined` | 缺失、空串、拼写错误 | 连错数据库、密钥为空 |
| `postMessage` / `BroadcastChannel` | 由你标注 | 任意来源、任意结构 | 信任了不可信 origin |
| 第三方 SDK / Webhook | SDK 的 `.d.ts` | 服务端实际返回可能已变 | SDK 类型滞后于 API |
| 数据库行 | ORM 生成类型 | 迁移未跑、列可空、手工改库 | `null` 却标成 `string` |
| Cookie / JWT payload | 解码后的对象 | Base64 不是签名验证 | 直接信 `role` 字段 |

这张表的核心不是「哪里危险」，而是**危险的位置恰好是类型系统最愿意给你 `any` 的位置**：`JSON.parse`、`response.json()`、`import.meta.env`、事件回调的 `event.data`，默认类型都是 `any`，`any` 会顺着赋值一路污染下去，直到某一行运行时抛错。

### 1.3 `JSON.parse` 为什么是 `any`

**机制**：`lib.es5.d.ts` 里 `JSON.parse` 的签名是：

```ts
parse(text: string, reviver?: (this: any, key: string, value: any) => any): any;
```

返回 `any` 是历史选择：解析结果是运行时才知道的形状，标准库无法表达「取决于输入字符串」。`any` 的双向可赋值性让它能塞进任何变量：

```ts
interface User {
  id: string;
  createdAt: Date;
}

const raw: unknown = '{"id":1,"createdAt":"2026-11-30T00:00:00Z"}';
const user: User = JSON.parse(raw as string); // ✅ 编译通过
user.createdAt.getTime();                      // ❌ 运行时 TypeError: getTime is not a function
```

三个错误同时发生：`id` 实际是 `number` 不是 `string`；`createdAt` 实际是字符串不是 `Date`；`JSON.parse` 的 `any` 让编译器对这两个错误一无所知。

**边界**：给 `JSON.parse` 加泛型（`JSON.parse(text) as User`）只是把 `any` 换成了断言，仍然没有校验。社区有些封装提供 `JSON.parse<T>` 的「类型化」版本，本质仍是 `as`。

**实践**：只在边界调用一次 `JSON.parse`，紧接着把结果当 `unknown` 交给 schema：

```ts
function parseJson(text: string): unknown {
  return JSON.parse(text) as unknown; // 唯一合理的断言：把 any 收窄成 unknown
}
```

`as unknown` 在这里是合理的——它不假装知道结构，只是阻止 `any` 继续扩散。这是本文认可的两类 `as` 之一（另一类见 2.4 的品牌构造）。

### 1.4 `as` 只是让编译器闭嘴

**结论**：`as T` 是**类型断言**，不是转换、不是校验、不生成代码；它只改变编译器对值的看法。断言错了，运行时不会有任何提示。

```ts
const value = "42" as unknown as number; // 编译通过
value.toFixed(2);                         // 运行时 TypeError: value.toFixed is not a function
```

`as` 的几种变体与风险：

| 写法 | 含义 | 风险 |
| --- | --- | --- |
| `x as T` | 断言 x 是 T（需类型有重叠） | 重叠不代表运行时正确 |
| `x as unknown as T` | 绕过重叠检查的双重断言 | 完全关闭编译器保护 |
| `x!` | 非空断言，去掉 `null \| undefined` | 值真为 null 时运行时崩 |
| `<T>x` | 尖括号断言（`.tsx` 中不可用） | 同 `as` |
| `satisfies T` | **检查**而非断言，保留窄类型 | 不改变运行时，但是安全的（见 4.4） |

**边界**：`as` 不是一无是处。合法场景有三类：① 刚完成运行时校验后的窄化（schema 已保证结构）；② 品牌类型的构造函数内部（2.4）；③ 编译器无法表达但运行时确实成立的场景（DOM 查询后、测试夹具、模块互操作）。判断标准只有一条：**在这行 `as` 之前，是否有运行时代码真的检查过？** 没有，就是自欺欺人。

**实践/追问**：面试常问「`as` 和类型守卫的区别」——类型守卫（`x is T`）要求你写运行时判断，`as` 不要求；「`as const` 是断言吗」——它是让字面量保持窄类型的修饰，不涉及运行时，和 `as T` 不是一回事。

---

## 2. Parse, don't validate：把 `unknown` 变成领域类型

**结论**：校验（validate）返回布尔值，调用方仍拿着原来的宽类型；解析（parse）返回一个新类型，**类型系统从此知道这份数据已经被检查过**。边界处解析一次，内部只传已解析类型，是类型安全工程化的主线。

### 2.1 validate 与 parse 的签名差异

| 方式 | 签名 | 调用方拿到什么 | 问题 |
| --- | --- | --- | --- |
| 校验 | `isUser(x: unknown): x is User` | 原值 + 一个布尔 | 守卫通过后仍需带着 `unknown` 走，容易漏判 |
| 校验（抛错） | `assertUser(x: unknown): asserts x is User` | 原值 | 实现可用箭头函数/方法，但必须显式标注 `asserts`；变量作为调用目标需显式类型注解（TS2775），`?.()`、async、解构调用不生效 |
| 解析 | `parseUser(x: unknown): Result<User, ValidationError>` | **新的 `User` 值** | 需要处理失败分支 |
| 解析（抛错） | `parseUser(x: unknown): User` | 新的 `User` 值 | 失败用异常表达，适合边界统一兜底 |

**机制**：解析函数内部完成「检查 + 构造」两件事：检查结构，必要时做转换（字符串转 `Date`、去空白、补默认值），最后返回一个**只能由解析器产生**的值。配合品牌类型（2.4），编译器可以强制「未经解析的裸对象不能当领域类型用」。

```ts
type ParseResult<T, E> =
  | { readonly ok: true; readonly value: T }
  | { readonly ok: false; readonly error: E };

type ValidationError = {
  readonly kind: "validation";
  readonly issues: ReadonlyArray<{ path: string; message: string }>;
};
```

**边界**：parse 只保证「结构和局部约束」，不保证业务不变量。`startDate < endDate` 可以用跨字段 refine 表达；「账户余额足够」「订单状态允许取消」「当前用户有权操作这个订单」依赖外部状态，属于领域层/授权层，塞进 schema 只会让 schema 变成第二个业务逻辑层。

### 2.2 只解析一次，内部传递已解析类型

**结论**：把 schema 调用收敛到**边界模块**（`api/`、`storage/`、`env.ts`、`messaging/`），内部函数签名只接受领域类型；一旦内部还出现 `unknown`/`any` 参数，说明边界漏了。

```ts
// boundary/user.ts —— 唯一允许接触 unknown 的地方
import * as z from "zod";

const UserSchema = z.object({
  id: z.string().min(1),
  name: z.string().min(1).max(64),
  createdAt: z.iso.datetime().transform((s) => new Date(s)),
});

export type User = z.infer<typeof UserSchema>;

export function parseUser(input: unknown): ParseResult<User, ValidationError> {
  const result = UserSchema.safeParse(input);
  if (!result.success) {
    return {
      ok: false,
      error: {
        kind: "validation",
        issues: result.error.issues.map((i) => ({
          path: i.path.join("."),
          message: i.message,
        })),
      },
    };
  }
  return { ok: true, value: result.data };
}
```

```ts
// domain/user-service.ts —— 只接受已解析类型
import type { User } from "../boundary/user";

export function displayName(user: User): string {
  return user.name.trim(); // 不需要再判空、再转 Date
}
```

这条规矩的收益是**类型信息变成了可信的局部不变量**：`displayName` 不需要防御 `user.name` 是 `number`，`user.createdAt` 一定是 `Date`。代价是边界模块必须覆盖所有入口，且解析失败要有统一归宿（见第 7 章）。

**边界**：如果同一份数据在多个层被反复解析（controller 解析一次、service 又解析一次、repository 再解析一次），说明类型没有在层间正确传递，或者各层对「领域类型」的定义不一致。重复解析既浪费又有漂移风险。

### 2.3 返回 `Result` 还是抛错

**结论**：**预期内的失败**（用户输入非法、资源不存在、业务规则拒绝）用返回值建模；**程序错误**（不可能分支、依赖契约被破坏、初始化失败）用异常。边界解析通常返回 `Result` 或抛一个专门的 `ValidationError` 由框架统一转 400，二者不要混用在同一层。

| 维度 | 返回 `Result<T, E>` | 抛异常 |
| --- | --- | --- |
| 调用方是否被迫处理 | 是（类型上必须分支） | 否（可被上层 catch 吞掉） |
| 控制流可见性 | 显式、可组合 | 隐式、跨栈 |
| 适合 | 输入校验、业务规则拒绝、可恢复错误 | 编程错误、初始化失败、不可恢复状态 |
| 性能 | 无栈展开成本 | 抛错有栈采集成本（V8 默认采集 stack） |
| 生态 | 需要 `Result` 工具库或手写 | 语言原生、框架原生（Express/Nest 异常过滤器） |

一个实用的分层约定：

| 层 | 失败表达 |
| --- | --- |
| HTTP/消息入口 | schema 解析失败 → 抛 `ValidationError` 或返回 400 `Result` |
| 应用服务 | 业务拒绝 → 返回判别联合错误（7.2） |
| 领域模型 | 不变量破坏 → 抛 `InvariantError`（说明代码有 bug） |
| 基础设施 | 网络/DB 失败 → 转成可重试/不可重试的错误类型 |

**边界**：`Result` 在 TypeScript 里没有语言级支持（没有 `?` 运算符），链式组合会啰嗦；如果团队不习惯，最终会到处 `unwrap`，等于没建模。异常的问题是容易被 `catch {}` 静默吞掉，且类型系统不追踪「可能抛什么」。选一种并在团队内统一，比讨论哪种更「函数式」重要。

### 2.4 品牌类型标记「已校验」

**结论**：TypeScript 是结构化类型，两个形状相同的类型可以互相赋值；品牌类型（branded type / opaque type）给类型挂一个编译期标记，让「裸 `string`」不能冒充「已校验的 `UserId`」。

```ts
declare const userIdBrand: unique symbol;

export type UserId = string & { readonly [userIdBrand]: true };

export function parseUserId(raw: string): UserId | null {
  if (!/^usr_[0-9a-zA-Z]{16}$/.test(raw)) return null;
  return raw as UserId; // 唯一合法的断言点：刚完成格式校验
}
```

`declare const ... unique symbol` 不产生运行时代码，标记只存在于类型层。手写品牌的成本是要为每个品牌写解析函数；用 zod 可以直接在 schema 上挂品牌：

```ts
const UserIdSchema = z.string().regex(/^usr_[0-9a-zA-Z]{16}$/).brand<"UserId">();
type UserId = z.infer<typeof UserIdSchema>; // string & z.$brand<"UserId">

const id = UserIdSchema.parse("usr_0123456789abcdef"); // 运行时校验 + 类型品牌
```

zod 同时导出 `z.$brand` 与 `z.core.$brand`，二者等价；`z.infer` 展开成 `string & z.$brand<"UserId">`，本文统一写 `z.$brand`。

Zod 4 默认只给**输出类型**打品牌（输入仍是 `string`），4.2 起可用第二个泛型参数选择方向：`.brand<"UserId", "out">()`（默认）、`"in"`、`"inout"`。品牌是纯静态构造，不改变 `.parse` 的运行时结果。

品牌类型还能区分同形状的 ID：`UserId` 不能传给要 `OrderId` 的函数，避免「两个 string 参数顺序传反」这类经典 bug。更多类型层技巧（`unique symbol`、`satisfies`、工具类型）见 [工具类型与类型模式](utility-types-and-type-patterns.md) 与 [类型系统基础](type-system-foundations.md)。

**边界**：品牌不是万能的。① 它只防「误用」，不防「伪造」——任何 `as UserId` 都能绕过；② 运行时品牌标记不存在，日志/序列化后品牌丢失，跨进程传递后要在边界重新解析；③ 品牌过多会让函数签名难读，通常只给 ID、金额、邮箱这类「语义强、易混用」的值加品牌。

### 2.5 请求边界的解析流程

```mermaid
flowchart LR
    A["外部输入<br/>HTTP body / query / storage / env"] --> B["unknown"]
    B --> C{"schema.safeParse(input)"}
    C -- success --> D["领域类型<br/>User & branded UserId"]
    C -- failure --> E["ValidationError<br/>issues → path + message"]
    D --> F["应用服务 / 领域函数<br/>签名只收领域类型"]
    F --> G["持久化 / 序列化 / 渲染"]
    E --> H["统一错误响应<br/>400 / 表单 fieldErrors"]
    D -.->|"内部不再解析"| F
```

**实践/追问**：面试问「parse 和 validate 有什么区别」，答「validate 返回布尔、类型不变；parse 返回新类型、失败显式」。追问「品牌类型解决什么问题」，答「结构化类型下同形状类型可互换，品牌把『经过校验』编码进类型，防止裸值冒充」。追问「parse 一次就够吗」，答「同一个信任边界内一次就够；跨进程/跨存储后要重新 parse，因为运行时值可能被改过」。

---

## 3. 运行时校验库对比与选型

### 3.1 版本基线（2026-11-30 npm registry）

| 包 | 版本 | 备注 |
| --- | --- | --- |
| `zod` | 4.6.7 | v4 主线；`zod/mini` 为体积优化入口 |
| `valibot` | 1.5.0 | 函数式、可摇树 |
| `arktype` | 2.2.10 | 类型字符串语法 |
| `typebox` | 1.4.7 | 1.x ESM-only；`@sinclair/typebox` 0.34.52 为 0.x LTS |
| `io-ts` | 2.2.22 | 依赖 `fp-ts` |
| `neverthrow` | 8.2.0 | `Result`/`ResultAsync` |
| `@standard-schema/spec` | 1.1.0 | 跨库 schema 接口规范 |
| `openapi-typescript` / `openapi-fetch` | 7.13.0 / 0.17.0 | 只生成类型 / 类型化 fetch 客户端 |
| `@graphql-codegen/cli` | 8.0.0 | GraphQL 代码生成 |
| `@trpc/server` | 11.32.2 | 端到端类型共享 |
| `@t3-oss/env-nextjs` | 0.13.11 | 环境变量校验 |
| `envsafe` | 2.0.3 | 较早的环境变量校验库 |
| `kysely` / `kysely-codegen` | 0.29.9 / 0.20.0 | 类型安全 SQL / 类型生成 |
| `drizzle-orm` | 0.45.4 | TS schema 即类型源 |
| `prisma` | 8.0.0-rc.36（`prev` tag 为 7.10.1） | npm `latest` 指向 RC，生产选稳定 tag |
| `ts-to-zod` | 5.1.0 | 从 TS 类型生成 zod schema |
| `react-error-boundary` | 6.1.6 | 函数式错误边界封装 |
| `@bufbuild/protobuf` / `ts-proto` | 2.17.0 / 2.23.9 | protobuf 运行时与代码生成 |

> 版本号是撰写时 registry 的实测值，只用于说明「当前主流 API 长什么样」，不构成升级建议。体积与性能数字本文不引用未复核的基准。

### 3.2 zod：生态默认选项

**结论**：zod 是当前生态最大、集成最广的 schema 库；v4 把字符串格式提到顶层（`z.email()`）、统一错误定制参数为 `error`、改进类型推断性能，并提供 Standard Schema 兼容接口。

```ts
import * as z from "zod";

const UserSchema = z.object({
  id: z.string().min(1).brand<"UserId">(),
  email: z.email(),                       // v4 顶层 API；z.string().email() 已废弃
  age: z.number().int().min(0).optional(),
  createdAt: z.iso.datetime().transform((s) => new Date(s)),
});

type User = z.infer<typeof UserSchema>;
// { id: string & z.$brand<"UserId">; email: string; age?: number; createdAt: Date }

type UserWire = z.input<typeof UserSchema>;
// { id: string; email: string; age?: number; createdAt: string }
```

| API | 作用 | 注意 |
| --- | --- | --- |
| `z.object({...})` | 对象 schema，默认**剥离**未知键 | 对外响应解析用默认行为，别用 `z.strictObject` |
| `z.strictObject` / `z.looseObject` | 未知键报错 / 保留 | `.strict()`、`.passthrough()` 已废弃 |
| `z.infer<S>` | 输出类型 | 有 transform 时输出 ≠ 输入 |
| `z.input<S>` / `z.output<S>` | 输入/输出类型 | 表单校验常需要输入类型 |
| `schema.safeParse(x)` | 返回 `{ success, data/error }` 判别联合 | 不抛错，适合边界 |
| `schema.parse(x)` | 失败抛 `ZodError` | 适合「非法即 bug」的场景 |
| `.brand<T>()` | 输出类型打品牌 | 4.2+ 支持方向泛型 |
| `z.flattenError(err)` | `{ formErrors, fieldErrors }` | 表单场景最常用 |
| `z.treeifyError(err)` | 嵌套结构，镜像 schema | 复杂嵌套表单 |
| `z.prettifyError(err)` | 人类可读多行字符串 | 日志/开发期 |
| `.validate(x)` | 返回类型谓词（仍是 boolean，`data is z.input<S>`），内部仍走解析、但不构造 issues | 失败输入上比 `safeParse().success` 省掉错误对象 |

错误处理示例（zod 4 的 `.format()`/`.flatten()` 已废弃，用顶层函数）：

```ts
const result = UserSchema.safeParse(input);
if (!result.success) {
  const { formErrors, fieldErrors } = z.flattenError(result.error);
  // fieldErrors: { email?: string[]; age?: string[] }
  return { ok: false, formErrors, fieldErrors };
}
```

**边界**：`z.object` 默认剥离未知键，既是兼容性的朋友（后端加字段不会炸），也是陷阱（如果你依赖某个字段但 schema 没声明，它会被静默删掉）。`z.coerce.*` 的输入类型在 v4 是 `unknown`，缺字段不再被当成 `undefined` 放过，需要显式 `.default()`。`safeParse` 会收集**全部** issue，超大输入要先限制体积（第 10 章）。

**实践**：新项目默认 zod；它的生态覆盖 tRPC、t3-env、表单库、AI SDK 等，且实现 Standard Schema，能被只认 `~standard` 的工具直接消费。

### 3.3 valibot：模块化与体积

**结论**：valibot 用「许多小函数 + `pipe` 组合」替代「大对象上挂方法」，每个校验器独立导出，打包器只保留用到的部分；API 风格更函数式。

```ts
import * as v from "valibot";

const UserSchema = v.object({
  email: v.pipe(v.string(), v.email()),
  password: v.pipe(v.string(), v.minLength(8)),
});

type User = v.InferOutput<typeof UserSchema>;

const result = v.safeParse(UserSchema, input);
if (result.success) {
  result.output; // User
} else {
  result.issues; // 扁平 issue 数组
}
```

| 维度 | 说明 |
| --- | --- |
| 组合方式 | `v.pipe(schema, action1, action2)`，校验与转换都是 action |
| 类型工具 | `v.InferOutput` / `v.InferInput` |
| 体积策略 | 每个校验器单独导出，未引用即被 tree-shaking 删除 |
| 生态 | 比 zod 小，但支持 Standard Schema，主流表单/工具逐步兼容 |
| 迁移 | 官方提供从 zod 迁移指南，API 可一一对应 |

**边界**：函数式 `pipe` 对不熟悉组合风格的团队有学习成本；生态插件数量不如 zod；一些「对象方法式」的第三方集成默认按 zod 写，需要适配层。

**实践**：对首屏体积敏感（营销页、嵌入脚本、边缘函数）且校验逻辑不复杂时，valibot 是合理选择；不要为了「体积」在没有测量前迁移——先看打包分析里 schema 库到底占多少。

### 3.4 arktype：类型语法即 schema

**结论**：arktype 把 TypeScript 的类型语法直接当 schema DSL：`type("string | number")`、`type({ name: "string" })`，类型解析发生在**类型层**，推断出的 TS 类型与 schema 定义是同一份。

```ts
import { type } from "arktype";

const User = type({
  id: "string",
  "name?": "string",
  age: "number >= 0",
});

type User = typeof User.infer; // { id: string; name?: string; age: number }

const out = User(input);
if (out instanceof type.errors) {
  out.summary; // 人类可读错误摘要
} else {
  out.name;    // 已收窄为 string
}
```

| 维度 | 说明 |
| --- | --- |
| 语法 | 字符串表达式 + 对象字面量；`"string.email"`、`"number.integer"` 等 |
| 校验入口 | 直接调用 `User(input)`，返回数据或 `type.errors` |
| 未知键 | **默认保留**未声明键（2.2.x）；`.onUndeclaredKey("delete")` 剥离，`"reject"` 报错 |
| 环境要求 | TS ≥ 5.1，`strict`/`strictNullChecks` 必须开启 |
| 优势 | 表达力强（联合、范围、morph），推断精确，无需两套语法 |
| 代价 | 字符串 DSL 需要 IDE 插件/自动补全支持；生态较小；复杂 schema 的编译期开销需实测 |

**边界**：arktype 的「类型即 schema」在简单结构上非常优雅，但把校验规则写进字符串后，错误提示、IDE 跳转、重构工具的支持都不如对象式 API 成熟；团队协作时要确认编辑器配置（官方建议开启字符串自动补全）。

### 3.5 TypeBox：JSON Schema 是事实源

**结论**：TypeBox 用构造函数生成**标准 JSON Schema 对象**，再用 `Static<typeof T>` 把同一份 schema 解析成 TS 类型；校验可以直接交给 JSON Schema 编译器，适合「schema 要被别的系统消费」的场景。

```ts
import Type from "typebox";
import Schema from "typebox/schema";

const User = Type.Object({
  id: Type.String(),
  age: Type.Integer({ minimum: 0 }),
});

type User = Type.Static<typeof User>; // { id: string; age: number }

const validator = Schema.Compile(User);
if (!validator.Check(input)) {
  throw new Error("invalid user");
}
```

| 维度 | 说明 |
| --- | --- |
| 事实源 | JSON Schema（可导出给 OpenAPI、API 网关、其他语言） |
| 类型推断 | `Type.Static<typeof T>` |
| 校验 | `typebox/schema` 的 `Compile`（JIT，支持 Draft 3～2020-12） |
| 版本线 | `typebox` 1.x（ESM-only，TS 6/7 支持）与 `@sinclair/typebox` 0.x LTS |
| 适用 | 已有 JSON Schema 资产、需要跨语言/跨系统共享 schema、后端主导契约 |

**边界**：JSON Schema 表达不了 TS 的全部类型（函数、类、模板字面量的精细约束），`Static` 推断也有损；用 `Check` 通过后仍需 `as` 或 `Parse` 才能拿到类型化值，这是「校验与类型分离」的固有缝隙。

### 3.6 io-ts：fp-ts 生态的编解码器

**结论**：io-ts 把 schema 建模为 **codec**（`Decode` + `Encode`），解码结果是 `Either<Errors, A>`；它是 fp-ts 生态的一部分，适合已经全面使用 fp-ts 的代码库。

```ts
import * as t from "io-ts";
import { isLeft } from "fp-ts/Either";

const User = t.type({
  id: t.string,
  age: t.number,
});

type User = t.TypeOf<typeof User>;

const result = User.decode(input);
if (isLeft(result)) {
  result.left;  // Errors
} else {
  result.right; // User
}
```

| 维度 | 说明 |
| --- | --- |
| 模型 | codec：解码 + 编码，天然适合「进出都要转换」 |
| 类型 | `t.TypeOf<typeof C>` / `t.OutputOf<typeof C>` |
| 依赖 | `fp-ts` 是 peer dependency |
| 生态 | 稳定但活跃度低；新项目采用率下降 |
| 适用 | 存量 fp-ts 代码库、需要 encode 方向的场景 |

**边界**：`fp-ts` 的学习曲线与包体积是门槛；社区新库大多转向 Standard Schema，io-ts 的集成面在收缩。新项目没有 fp-ts 包袱时，不建议为了「函数式」选它。

### 3.7 对比与选型

| 维度 | zod | valibot | arktype | TypeBox | io-ts |
| --- | --- | --- | --- | --- | --- |
| 事实源 | TS schema 对象 | TS schema 对象 | 类型字符串/对象 | JSON Schema | codec |
| 类型推断 | `z.infer` | `InferOutput` | `typeof T.infer` | `Static<typeof T>` | `TypeOf` |
| 体积策略 | 按需 + `zod/mini` | 细粒度函数，可摇树 | 未强调 | 中等（含 JSON Schema 生成） | 依赖 fp-ts，偏大 |
| 失败模型 | `safeParse` 判别联合 | `safeParse` 判别联合 | 返回值或 `type.errors` | `Check` 布尔 / `Parse` | `Either` |
| 生态/集成 | 最广（tRPC、t3-env、表单、AI SDK） | 增长中，Standard Schema | 小众但活跃 | OpenAPI/JSON Schema 场景强 | fp-ts 圈 |
| 适用 | 默认选择、全栈 TS | 体积敏感、函数式风格 | 喜欢类型语法、强推断 | 跨语言契约、已有 JSON Schema | 存量 fp-ts |

选型判断按顺序问四个问题：

1. **契约的事实源在哪？** 如果后端已有 OpenAPI/JSON Schema，优先让代码生成产出类型，运行时校验可以用 TypeBox 或轻量手写，不必再造一套 zod schema。
2. **是否要跨语言/跨系统共享？** 要，选 JSON Schema 系（TypeBox）或 protobuf/OpenAPI；只在 TS 内部，选 zod/valibot/arktype。
3. **体积是否是硬指标？** 是，valibot 或 `zod/mini`；否，优先生态。
4. **团队是否已有函数式基础设施？** 有 fp-ts，io-ts 可延续；没有，别引入。

**边界**：schema 库只解决「结构 + 局部约束」，不解决鉴权、限流、资源上限、业务不变量；也不保证错误文案可直接给用户看（可能泄露内部字段名/规则）。选型时把这些职责分清楚，比比较 API 风格更重要。

### 3.8 跨库互操作：Standard Schema

**结论**：Standard Schema 定义了一个最小接口 `~standard`（`version`、`vendor`、`validate`、可选的 `types`），让工具接受「任意兼容库的 schema」，不需要为每个库写适配器。

```ts
// 工具侧只依赖这个形状，不 import zod/valibot
interface StandardSchemaV1<Input = unknown, Output = Input> {
  readonly "~standard": {
    readonly version: 1;
    readonly vendor: string;
    readonly validate: (value: unknown) =>
      | { value: Output; issues?: undefined }
      | { issues: ReadonlyArray<{ message: string; path?: ReadonlyArray<PropertyKey> }> };
  };
}
```

zod 4、valibot、arktype 都实现了该规范，t3-env 文档也明确「Zod or any Standard Schema validator」。工程含义：**库的边界在变薄**——表单库、RPC 框架、env 校验不再绑死 zod，选型时可以按体积/语法偏好选，而不用担心生态锁定。

**边界**：Standard Schema 只标准化「校验入口 + 类型推断」，不标准化错误结构细节、transform、brand、JSON Schema 导出；跨库迁移仍需处理这些差异。

---

## 4. schema 与类型的一致性

**结论**：运行时 schema 和静态类型是同一份契约的两种表示，必须只有一个事实源；「类型定义 + 手写校验」是两份独立维护的代码，编译器不会检查它们是否一致。

### 4.1 schema-first：schema 是源，类型是推导

```ts
const OrderSchema = z.object({
  id: z.string(),
  totalCents: z.number().int().nonnegative(),
  status: z.enum(["PENDING", "PAID", "SHIPPED"]),
});

export type Order = z.infer<typeof OrderSchema>;
```

这是最稳的模式：类型由 schema 推导，**结构上不可能漂移**。改 schema 立刻改类型，改类型只能通过改 schema。缺点是类型能力受 schema 库表达力限制（条件类型、模板字面量、泛型约束表达不了），复杂类型要拆成「schema 可表达的部分 + 类型层派生」。

**边界**：`z.infer` 得到的是**输出**类型，有 transform 时与线上原始 JSON 不同；需要描述「线上形状」时用 `z.input`。另外 schema 写在运行时模块里，类型导入要用 `import type`，避免把 zod 带进不需要它的 bundle。

### 4.2 type-first：从类型生成 schema

```bash
npx ts-to-zod src/types/order.ts src/schemas/order.zod.ts
```

type-first 适合「类型已经存在」的存量项目：领域类型先写在 `types/`，用 `ts-to-zod` 生成 schema，再把生成文件纳入 CI（生成物不入库或入库但标注 `@generated`，禁止手改）。

| 维度 | schema-first | type-first |
| --- | --- | --- |
| 事实源 | schema | TS 类型 |
| 类型来源 | `z.infer` 推导 | 手写/领域层定义 |
| 漂移可能 | 无（同一份） | 生成物过期才漂移，需要 CI 校验 |
| 表达力 | 受 schema 库限制 | 可用 TS 全部类型能力 |
| 生成工具 | 无 | `ts-to-zod` 等 |
| 适用 | 新项目、边界 DTO | 存量领域模型、类型先行的 DDD 代码库 |

**边界**：`ts-to-zod` 依赖 TypeScript 编译器 API 做 AST 分析（据其实现方式推断，待核实）；TS 7.0 暂不提供 compiler API（计划 7.1），迁移期这类工具预计通过 `@typescript/typescript6` 使用 6.0 API（以工具发布说明为准）。复杂类型（条件类型、映射类型、递归泛型）通常无法自动转成 schema，工具会退化为 `z.custom`/`z.unknown`，需要人工补校验——**生成器不是免死金牌**。

### 4.3 双向同步的漂移风险

**结论**：只要 schema 和类型是两份手写代码，就一定会漂移；漂移不会在编译期报错，只会在运行时表现为「校验放过了非法值」或「校验拒绝了合法值」。

```ts
// types.ts
export interface Order {
  id: string;
  totalCents: number;
  note?: string;       // 新增可选字段
}

// validate.ts（忘了同步）
export function isOrder(x: any): x is Order {
  return typeof x?.id === "string" && typeof x?.totalCents === "number";
}
// note 是 number 也能通过；类型却宣称它是 string | undefined
```

三种典型漂移：

| 漂移 | 后果 | 发现时机 |
| --- | --- | --- |
| 类型加字段、校验没加 | 非法值进入系统，下游崩 | 线上 |
| 校验加约束、类型没加 | 合法值被拒，功能不可用 | 联调/线上 |
| 字段改名/改类型，两边各改一半 | 部分路径通过、部分崩 | 最难查 |

**机制**：编译器只检查「类型与类型」的一致性，不检查「类型与运行时函数」的一致性。`x is Order` 是一个**声明**，编译器无法验证函数体真的实现了它——除非你写类型级断言测试。

一个低成本的兜底：用类型级相等断言把 schema 输出和领域类型绑在一起，漂移时编译失败：

```ts
type Equal<A, B> =
  (<T>() => T extends A ? 1 : 2) extends (<T>() => T extends B ? 1 : 2) ? true : false;
type Expect<T extends true> = T;

type _OrderShape = Expect<Equal<z.infer<typeof OrderSchema>, Order>>;
```

这只能保证「类型形状一致」，不能保证运行时校验真的执行了；后者要靠契约测试（5.6）或集成测试。

### 4.4 用 `satisfies` 约束配置对象

**结论**：`satisfies T` 在**保留窄类型**的前提下检查对象符合 `T`；它适合配置表、错误码映射、路由表这类「既要穷举检查、又要保留字面量类型」的场景。

```ts
type ErrorCode =
  | "INVALID_INPUT"
  | "UNAUTHENTICATED"
  | "ORDER_STOCK_INSUFFICIENT"
  | "RATE_LIMITED"
  | "INTERNAL";

const ERROR_COPY = {
  INVALID_INPUT: "checkout.error.invalidInput",
  UNAUTHENTICATED: "checkout.error.loginRequired",
  ORDER_STOCK_INSUFFICIENT: "checkout.error.stock",
  RATE_LIMITED: "checkout.error.tooManyRequests",
  INTERNAL: "checkout.error.internal",
} satisfies Record<ErrorCode, string>;

type CopyKey = (typeof ERROR_COPY)[ErrorCode];
// "checkout.error.invalidInput" | ... 字面量联合，可直接传给 i18n 的 key 类型
```

如果写成 `const ERROR_COPY: Record<ErrorCode, string>`，检查同样通过，但每个值的类型被拓宽成 `string`，i18n 的 key 校验就失效了。`satisfies` 同时拿到「穷举检查」和「字面量保留」——这也是它比 `as` 安全的原因：`as` 不检查，`satisfies` 检查。

**边界**：`satisfies` 不能用于「运行时校验」，它仍然是编译期构造；对函数返回值使用时要小心上下文类型推断的变化。它与 `as const` 可以组合：`as const satisfies T`。

### 4.5 为什么「类型 + 手写校验」容易分叉

**结论**：因为两者服务不同目的、写在不同文件、由不同时间的人修改，且没有编译器强制的连接点。

| 原因 | 表现 |
| --- | --- |
| 两份事实源 | 改一处忘另一处 |
| 类型是「期望」，校验是「现实」 | 开发者按期望写校验，漏掉边界值 |
| 校验函数用 `any` 参数 | 函数体内部没有类型提示，写错也不报 |
| 没有契约测试 | 只有联调时才发现不一致 |
| 生成物未纳入 CI | 生成文件过期仍被使用 |

**解法优先级**：① 能 schema-first 就 schema-first；② 不能时把「类型 ↔ schema」的一致性做成 CI 检查（生成 diff、类型级断言）；③ 边界处只允许一个解析函数，禁止各层各写一份 `isXxx`；④ 对关键响应加契约测试（Pact/录制回放）。

---

## 5. API 契约与代码生成

**结论**：代码生成解决的是「类型形状与后端契约一致」，运行时校验解决的是「这个值此刻真的符合形状」；两者不能互相替代——生成的类型在运行时同样会被擦除。

### 5.1 OpenAPI → `openapi-typescript`

```bash
npx openapi-typescript ./openapi.yaml -o ./src/api/schema.d.ts
```

生成的是**纯类型文件**（无运行时代码），按 `paths`、`components` 组织：

```ts
import type { paths, components } from "./api/schema";

type Order = components["schemas"]["Order"];
type ListResponse =
  paths["/v1/orders"]["get"]["responses"][200]["content"]["application/json"];
```

配合 `openapi-fetch` 得到端到端类型化的客户端：

```ts
import createClient from "openapi-fetch";
import type { paths } from "./api/schema";

const client = createClient<paths>({ baseUrl: "/api" });

const { data, error } = await client.GET("/v1/orders/{id}", {
  params: { path: { id: "ord_01J8Z3" } },
});
// data: Order | undefined；error: 由契约声明的错误体
```

| 维度 | 说明 |
| --- | --- |
| 事实源 | OpenAPI 文档（3.0/3.1） |
| 生成物 | `.d.ts` 类型，无运行时 |
| 运行时校验 | **没有**；响应仍需 schema 解析（至少对关键字段） |
| 错误响应 | 只有契约声明了 `4xx/5xx` 才有类型；很多文档只写 200 |
| 现状 | 官方文档站标注进入维护模式，选型时评估长期维护风险 |

**边界**：OpenAPI 常由后端代码扫描生成，容易缺错误响应、示例、`nullable` 语义；`openapi-typescript` 生成的是「文档声称的形状」，不是「服务端实际返回的形状」。前端如果完全信任生成类型而不做运行时校验，后端一次不合规发布就会炸在渲染层。

### 5.2 GraphQL → `graphql-codegen`

```ts
// codegen.ts
import type { CodegenConfig } from "@graphql-codegen/cli";

const config: CodegenConfig = {
  schema: "https://api.example.com/graphql",
  documents: ["src/**/*.graphql"],
  generates: {
    "./src/gql/": { preset: "client" },
  },
};
export default config;
```

`client` preset 生成：每个操作的 `TypedDocumentNode`（把结果类型与文档绑定）、schema 类型、`fragment` 类型。调用侧：

```ts
import { graphql } from "./gql";
import { useQuery } from "@apollo/client";

const OrderQuery = graphql(`
  query Order($id: ID!) {
    order(id: $id) { id total { amount currency } }
  }
`);

const { data } = useQuery(OrderQuery, { variables: { id } });
// data.order.total.amount 有类型
```

| 维度 | 说明 |
| --- | --- |
| 事实源 | GraphQL SDL（服务端 schema） |
| 生成物 | 类型 + 文档节点（有少量运行时代码） |
| 运行时校验 | 服务端按 schema 执行；客户端拿到的是 JSON，仍可能因版本/错误部分缺失 |
| 适用 | 多端聚合、字段裁剪、schema 由服务端强约束 |

**边界**：GraphQL 的强类型只覆盖「查询形状」，不覆盖「业务错误」——错误通常走 `errors` 数组，和 `data` 可能同时存在（partial success），需要单独建模；`@include/@skip` 会让字段在类型上可选，但运行时可能缺失。

### 5.3 tRPC：端到端类型共享的边界

**结论**：tRPC 不做代码生成，而是让客户端直接 import 服务端的 router **类型**；类型共享成立的前提是「同一 TS 工程/单体仓库 + 同一份源码」，跨语言、跨仓库、对外 API 都不适用。

```ts
// server/router.ts
import { initTRPC } from "@trpc/server";
import * as z from "zod";

const t = initTRPC.create();

export const appRouter = t.router({
  getUser: t.procedure
    .input(z.object({ id: z.string() }))
    .query(({ input }) => db.user.findUnique({ where: { id: input.id } })),
});

export type AppRouter = typeof appRouter;
```

```ts
// client.ts
import { createTRPCClient, httpBatchLink } from "@trpc/client";
import type { AppRouter } from "../server/router";

const api = createTRPCClient<AppRouter>({
  links: [httpBatchLink({ url: "/trpc" })],
});

const user = await api.getUser.query({ id: "usr_1" });
// user 的类型由服务端实现推断
```

| 维度 | 说明 |
| --- | --- |
| 类型来源 | 服务端 router 的类型（`typeof appRouter`） |
| 代码生成 | 无 |
| 运行时校验 | 只有 `.input()` 的 validator 会执行；**输出不校验** |
| 前提 | 客户端能 import 服务端类型：同一 tsconfig/路径别名、monorepo 或发布的类型包 |
| 不适用 | 对外 API、非 TS 客户端、跨团队独立发版、需要 HTTP 缓存语义的接口 |

**边界**（最容易被误解的三点）：

1. **「类型安全」不等于「运行时安全」**。客户端编译时知道 `getUser` 返回 `User`，但服务端实现改了、客户端没重新编译，运行时仍可能拿到旧形状；`.input()` 只校验入参，出参没有 schema。
2. **部署偏斜**。前后端独立部署时，旧客户端可能打到新服务端；tRPC 的类型只在构建期对齐，运行期要靠兼容性纪律（只加不改）或版本化。
3. **类型共享的成本**。客户端为了 import 类型，构建链要能解析服务端源码/类型包，容易把服务端依赖（数据库、Node API）拖进前端构建；常见做法是拆 `packages/api-types` 只导出类型。

**实践**：tRPC 适合「全栈 TS 小团队、单体仓库、内部产品」；一旦有移动端原生、合作方、多语言服务，回到 OpenAPI/gRPC 这类有独立契约文件的方案。

### 5.4 gRPC / protobuf 代码生成

```proto
syntax = "proto3";
package order.v1;

message Order {
  string id = 1;
  int64 total_cents = 2;
  reserved 3;
}
```

用 `buf generate` 配合 `ts-proto` 或 `@bufbuild/protobuf`（protobuf-es）生成 TS 类型与消息类。与 JSON 方案的关键差异：

| 维度 | JSON/OpenAPI | protobuf/gRPC |
| --- | --- | --- |
| 类型承载 | 文档 + 生成类型 | 二进制 wire format + 生成代码 |
| 运行时校验 | 需要额外 schema | **解码即校验**结构（字段号/类型），但业务约束仍要手写 |
| 兼容规则 | 宽松，未知字段可忽略 | 字段号永不复用，删除用 `reserved` |
| 默认值 | `undefined`/缺失 | 标量有默认值（0/""/false），**无法区分「未设置」与「设为默认值」**（proto3 非 optional） |
| 前端可用性 | 原生 | 浏览器需 grpc-web/Connect + 代理 |

**边界**：protobuf 的「解码成功」只说明 wire format 合法，不说明业务值合理（`total_cents` 仍可能为负）；proto3 的默认值语义常导致「0 到底是没传还是真的是 0」的 bug，需要 `optional` 或 wrapper 类型。

### 5.5 契约治理的分工

前端在契约治理里只负责「消费 + 防御」，不负责制定：

| 角色 | 职责 | 产物 |
| --- | --- | --- |
| 后端/契约 owner | 定义 schema、版本策略、错误模型、弃用计划 | OpenAPI/proto/SDL |
| 平台/CI | schema lint、breaking change 检测、生成流水线 | `buf breaking`、schema diff、生成物 |
| 前端 | 消费生成类型、边界运行时校验、兼容性防御、契约测试 | 类型化 client、parse 层、Pact |
| 网关/BFF | 横切、聚合、协议适配 | 路由/限流/错误映射 |

契约本身的设计（资源建模、错误体、分页、幂等、版本演进）见 [API 设计与契约治理](../../system-design/api-design-and-contract-governance.md)，本文只讲 TS 侧怎么接住它。

### 5.6 版本演进与兼容性（前端视角）

| 后端变更 | 生成类型的变化 | 前端运行时后果 | 前端对策 |
| --- | --- | --- | --- |
| 新增可选字段 | 类型多一个 `?:` | 无（`z.object` 剥离未知键） | 默认安全 |
| 新增必填字段（响应） | 类型变必填 | 旧服务端不返回 → 解析失败 | 解析时给默认值/放宽 |
| 新增枚举值 | 联合类型多一项 | `z.enum` 解析失败 | `z.enum([...]).catch("UNKNOWN")` + default 分支 |
| 删除字段 | 类型少一项 | 读取 `undefined` | 先标 optional、观察用量再删 |
| 改字段类型 | 类型变化 | 解析失败或静默错值 | 版本化端点，不要原地改 |
| 改语义/单位 | 类型不变 | **最危险**：类型全对、值全错 | 契约测试 + 字段命名带单位 |
| 收紧校验 | 类型不变 | 旧请求被 4xx | 前端提前对齐规则 |
| 放宽校验 | 类型不变 | 无 | 安全 |

**机制**：生成类型只能反映「编译时拿到的文档版本」，不能反映「运行时服务端版本」。所以：

- 对**自己依赖的字段**做最小运行时校验，而不是复刻后端全量 schema；否则后端加字段/收紧规则会让前端误报。
- 枚举一律留 `UNKNOWN` 分支，UI 用兜底文案，不要把枚举穷举当成封闭世界。
- 关键响应（金额、状态、权限）加契约测试，覆盖「字段缺失、类型错误、未知枚举」三类变形。

---

## 6. 环境与配置

**结论**：`process.env` 的每个值都是 `string | undefined`；环境变量是典型不可信输入（拼写错误、空串、类型混淆），应在进程启动时用 schema 解析一次，失败即退出；前端构建期注入的变量会进入 bundle，任何密钥都不能放进去。

### 6.1 `process.env` 的类型真相

```ts
// @types/node 的声明（简化）
interface ProcessEnv {
  [key: string]: string | undefined;
}
```

三个后果：① 任何 key 都能访问，拼错不报错；② 值可能是 `undefined`；③ 值永远是字符串，`PORT=3000` 拿到的是 `"3000"`。

TS 6.0/7.0 把 `types` 默认设为 `[]`，不再自动加载全部 `@types/*`；用 `process` 必须在 `tsconfig.json` 显式声明：

```json
{
  "compilerOptions": {
    "types": ["node"]
  }
}
```

否则 `process` 直接是「找不到名称」，而不是「类型不对」——这是 6.0 迁移期最常见的「代码没改但编译不过」之一。

### 6.2 用 schema 校验环境变量

```ts
// env.ts
import * as z from "zod";

const EnvSchema = z.object({
  NODE_ENV: z.enum(["development", "test", "production"]).default("development"),
  DATABASE_URL: z.url(),
  PORT: z.coerce.number().int().min(1).max(65535).default(3000),
  JWT_SECRET: z.string().min(32),
});

export const env = EnvSchema.parse(process.env);
// env.PORT: number；env.JWT_SECRET: string
```

要点：

| 做法 | 原因 |
| --- | --- |
| 模块顶层 `parse` 一次 | 启动即失败（fail fast），不要等到第一次请求 |
| `z.coerce.number()` | 环境变量是字符串，必须显式转换 |
| `.default()` 只给非敏感项 | 密钥缺失必须报错，不能有默认值 |
| 不把 `process.env` 传给业务代码 | 业务只依赖 `env` 对象，避免散落读取 |
| 测试环境用 `.parse({...})` 显式构造 | 测试不依赖本机环境 |

**边界**：`z.coerce.number()` 的输入类型在 zod 4 是 `unknown`，`""` 会被转成 `0`（`Number("") === 0`），需要额外 `z.string().min(1)` 或 `.refine` 拒绝空串；布尔值 `"false"` 是真值字符串，必须用 `z.enum(["true","false"]).transform(v => v === "true")` 之类的显式转换。

### 6.3 t3-env 与 envsafe

`@t3-oss/env-nextjs` 把「server/client 分离 + 运行时注入」封装成 `createEnv`：

```ts
// src/env/client.ts
import { createEnv } from "@t3-oss/env-nextjs";
import * as z from "zod";

export const env = createEnv({
  client: {
    NEXT_PUBLIC_API_BASE_URL: z.url(),
  },
  runtimeEnv: {
    NEXT_PUBLIC_API_BASE_URL: process.env.NEXT_PUBLIC_API_BASE_URL,
  },
});
```

| 特性 | 说明 |
| --- | --- |
| server/client 分区 | server 变量只在服务端可读；client 必须以 `NEXT_PUBLIC_` 开头 |
| `runtimeEnv` 严格解构 | Next.js 只打包显式访问的变量，缺 key 会类型报错 |
| 构建期校验 | 推荐在 `next.config.ts` 里 import env 文件，让非法配置在 build 阶段失败 |
| 安全注意 | server/client 写在同一文件时，server 的 schema 也会进客户端 bundle；变量**名**敏感时要拆文件 |

`envsafe`（2.0.3）提供类似的「启动时校验 + 类型化」能力，但生态与维护活跃度不如 t3-env；新项目优先 t3-env，非 Next 项目可以用 `@t3-oss/env-core` 或直接手写 zod 解析。

### 6.4 构建期注入：Vite 的 `import.meta.env`

```ts
// vite-env.d.ts
/// <reference types="vite/client" />

interface ImportMetaEnv {
  readonly VITE_API_BASE_URL: string;
  readonly VITE_ENABLE_MOCK: string; // 注意：构建期注入的都是字符串
}
```

| 事实 | 含义 |
| --- | --- |
| 默认 `ImportMetaEnv` 有 `[key: string]: any` | 不声明也能访问，类型是 `any` |
| 默认只有 `VITE_` 前缀会暴露给客户端 | 其他变量不会注入（但仍可能被打包器/插件读到） |
| 值在**构建时**被静态替换 | 改环境变量必须重新构建；不是运行时读取 |
| `DEV`/`PROD`/`MODE` 是内置布尔/字符串 | 可直接用于分支，但不要用来做安全判断 |
| `import.meta.env` 对象本身可被枚举 | 所有注入的变量都能在 bundle 里找到 |

```ts
const baseUrl = import.meta.env.VITE_API_BASE_URL; // 默认 any，声明后是 string
```

**边界**：不要在运行时用 `import.meta.env` 做「是否生产」的安全判断——客户端可以改内存、改请求；也不要把「只有管理员可见」的逻辑建立在前端变量上。

### 6.5 敏感配置不进前端 bundle

**结论**：凡是进入前端 bundle 的字符串都是公开的。`NEXT_PUBLIC_*`、`VITE_*` 不是「加密的前缀」，而是「会被内联进 JS 的标记」。

| 配置 | 正确位置 | 错误做法 |
| --- | --- | --- |
| 数据库连接串 | 服务端运行时 env | 放进 `VITE_`/`NEXT_PUBLIC_` |
| 第三方 secret key | 服务端，经 BFF 代理调用 | 前端直连带 secret |
| 内部服务地址 | 服务端/BFF 路由 | 前端 bundle 暴露内网拓扑 |
| 功能开关 | 可公开的布尔值 | 用开关做权限控制 |
| 公钥/可公开 ID | 前端可以 | 误把它当 secret 管理 |

**机制**：Vite/Next 在构建时把匹配前缀的变量替换成字面量；source map、`strings` 扫描、浏览器 DevTools 都能拿到。即使是「只在某个分支使用」的变量，只要被引用就会进 bundle。

**实践**：需要保密的调用一律走 BFF/Route Handler，前端只拿短期 token 或签名 URL；env 校验在服务端启动时执行，前端只校验「公开配置是否存在」。

---

## 7. 错误建模

**结论**：错误不是「字符串消息」，而是带类型的分支信息；好的错误模型让调用方能**穷举处理**、能**决定是否重试**、能**把技术细节和用户文案分开**。

### 7.1 异常 vs 返回值

| 维度 | 异常 | 返回值（`Result`/判别联合） |
| --- | --- | --- |
| 类型可见性 | 签名不体现（除非文档） | 签名强制体现 |
| 忘记处理 | 可能静默冒泡/被吞 | 编译器提示未处理分支 |
| 跨异步边界 | `try/catch` 包不住回调（见 [JS 总结](../javascript/summary.md) 第 7 章） | 随值传递，不受调用栈限制 |
| 性能 | 抛错采集 stack 有成本 | 无 |
| 与框架契合 | Express/Nest 异常过滤器天然支持 | 需要适配层 |
| 适合 | 编程错误、初始化失败 | 预期失败、业务拒绝 |

**实践**：边界层（HTTP handler、消息消费者、CLI 入口）允许抛异常，因为那里有统一的错误转换器；领域层和应用层用返回值表达可预期失败；不要用异常做「查不到就抛、上层再 catch」的常规控制流。

### 7.2 `Result<T, E>` 与判别联合错误

```ts
type ApiError =
  | { readonly kind: "network"; readonly retryable: true }
  | { readonly kind: "unauthenticated"; readonly code: "UNAUTHENTICATED"; readonly retryable: false }
  | { readonly kind: "validation"; readonly code: "INVALID_INPUT"; readonly fieldErrors: Record<string, string[]>; readonly retryable: false }
  | { readonly kind: "conflict"; readonly code: "ORDER_STOCK_INSUFFICIENT"; readonly retryable: false }
  | { readonly kind: "rateLimited"; readonly code: "RATE_LIMITED"; readonly retryAfterSec: number; readonly retryable: true }
  | { readonly kind: "server"; readonly code: string; readonly traceId: string; readonly retryable: boolean };

type ApiResult<T> =
  | { readonly ok: true; readonly value: T }
  | { readonly ok: false; readonly error: ApiError };
```

判别联合的好处：`switch (error.kind)` 能穷举，新增分支时 `never` 检查会报错：

```ts
function assertNever(x: never): never {
  throw new Error(`unhandled error: ${JSON.stringify(x)}`);
}

function isRetryable(error: ApiError): boolean {
  switch (error.kind) {
    case "network": return true;
    case "unauthenticated": return false;
    case "validation": return false;
    case "conflict": return false;
    case "rateLimited": return true;
    case "server": return error.retryable;
    default: return assertNever(error);
  }
}
```

用 `neverthrow` 可以少写一些样板：

```ts
import { ok, err, ResultAsync, type Result } from "neverthrow";

function parsePort(raw: string | undefined): Result<number, "MISSING_PORT" | "BAD_PORT"> {
  if (raw === undefined) return err("MISSING_PORT");
  const n = Number(raw);
  return Number.isInteger(n) && n > 0 && n < 65536 ? ok(n) : err("BAD_PORT");
}

const port = parsePort(process.env.PORT).match(
  (n) => n,
  (e) => { throw new Error(`invalid PORT: ${e}`); },
);

// 异步：把 Promise 的 rejection 收进 Result
const res = await ResultAsync.fromPromise(
  fetch("/api/orders"),
  (e) => ({ kind: "network" as const, retryable: true as const }),
);
```

`ResultAsync.fromPromise(promise, errorHandler)` 的第二个参数负责把 `unknown` 的 rejection 映射成你的错误类型——这是「未知异常 → 已知错误」的关键转换点。

**边界**：`Result` 链太长时可读性下降；`_unsafeUnwrap()` 只应在测试里用（neverthrow 官方明确）；如果团队没有 lint 约束（如 `eslint-plugin-neverthrow`），`Result` 很容易被 `unwrap` 回异常。

### 7.3 错误码与用户文案分离

**结论**：错误码是给代码分支和日志用的稳定标识；用户文案是给终端用户看的本地化字符串。两者必须分开，否则改文案会破坏分支逻辑，或者把内部实现暴露给用户。

下面沿用 4.4 定义的 `ErrorCode`（`INVALID_INPUT`、`UNAUTHENTICATED`、`ORDER_STOCK_INSUFFICIENT`、`RATE_LIMITED`、`INTERNAL`）：

```ts
const ERROR_COPY = {
  INVALID_INPUT: "checkout.error.invalidInput",
  UNAUTHENTICATED: "checkout.error.loginRequired",
  ORDER_STOCK_INSUFFICIENT: "checkout.error.stock",
  RATE_LIMITED: "checkout.error.tooManyRequests",
  INTERNAL: "checkout.error.internal",
} satisfies Record<ErrorCode, string>;

function messageFor(code: ErrorCode, t: (key: string) => string): string {
  return t(ERROR_COPY[code]);
}
```

| 层 | 内容 | 受众 |
| --- | --- | --- |
| `code` | 稳定枚举（`ORDER_STOCK_INSUFFICIENT`） | 代码、监控、告警 |
| `message`（服务端） | 技术描述（可选，英文） | 日志、开发 |
| `traceId` | 链路 ID | 排障 |
| `fieldErrors` | 字段级错误码/文案 key | 表单 |
| 用户文案 | i18n key → 本地化字符串 | 终端用户 |

**边界**：不要直接把服务端 `message` 渲染给用户：可能含内部字段名、SQL、堆栈；也不要把动态值塞进 `code`（`STOCK_2`），否则无法枚举。错误码对外发布即契约，只能新增不能改语义（与 [API 契约治理](../../system-design/api-design-and-contract-governance.md) 第 5 章一致）。

### 7.4 `unknown` catch 与 `useUnknownInCatchVariables`

**结论**：`catch (e)` 的 `e` 在 `strict` 下是 `unknown`（TS 4.4 引入 `useUnknownInCatchVariables`，随 `strict` 默认开启），必须显式窄化；这逼你处理「抛出来的可能不是 Error」的情况。

```ts
try {
  await saveOrder(order);
} catch (e: unknown) {
  if (e instanceof Error) {
    logger.error(e.message, { stack: e.stack });
    throw e;
  }
  // 非 Error：字符串、对象、甚至 undefined
  logger.error("non-error thrown", { value: e });
  throw new Error("unexpected failure");
}
```

三个边界：

- `instanceof Error` **跨 realm 会失效**（iframe、Node `vm`、部分 worker 场景）；ES2026 的 `Error.isError()` 提供了跨 realm 判定，但需要新引擎。
- `throw "string"` 是合法的，`e.message` 会是 `undefined`；库代码应只抛 `Error` 子类。
- `AbortError`（`DOMException`）也是 `Error` 的子类路径之一，要单独识别，不要当成网络失败重试。

### 7.5 错误边界（React）与 API 错误映射

**结论**：React 错误边界只能捕获**渲染期**错误（含 `startTransition` 内抛出的错误），捕获不了事件处理器、异步回调、SSR 和边界自身；API 错误要在数据层映射成 UI 状态，不要指望错误边界兜底。

```tsx
import React from "react";

type Props = { fallback: React.ReactNode; children: React.ReactNode };
type State = { hasError: boolean };

export class ErrorBoundary extends React.Component<Props, State> {
  state: State = { hasError: false };

  static getDerivedStateFromError(): State {
    return { hasError: true };
  }

  componentDidCatch(error: Error, info: React.ErrorInfo): void {
    reportError(error, { componentStack: info.componentStack });
  }

  render(): React.ReactNode {
    return this.state.hasError ? this.props.fallback : this.props.children;
  }
}
```

| 错误来源 | 谁来接 |
| --- | --- |
| 渲染期异常 | 错误边界（class 组件 / `react-error-boundary`） |
| 事件处理器 | 组件内 `try/catch` + 局部状态 |
| 异步请求失败 | 数据层返回 `ApiResult`，组件渲染错误态 |
| SSR 异常 | 框架级错误页（Next/Remix 的 error boundary） |
| 边界自身异常 | 更外层的边界 |

React 19 的 `createRoot` 还提供 `onCaughtError`/`onUncaughtError`/`onRecoverableError` 根级回调（以 `react-dom` 类型声明为准），用于统一上报；但「捕获」仍然靠边界组件。

**实践**：把「API 错误 → UI 状态」做成显式映射表：

```ts
type UiState =
  | { kind: "idle" }
  | { kind: "loading" }
  | { kind: "error"; messageKey: string; retryable: boolean; traceId?: string }
  | { kind: "success"; data: Order };

function toUiState(error: ApiError): UiState {
  switch (error.kind) {
    case "network":
      return { kind: "error", messageKey: "common.network", retryable: true };
    case "unauthenticated":
      return { kind: "error", messageKey: "common.loginRequired", retryable: false };
    case "validation":
      return { kind: "error", messageKey: "common.invalid", retryable: false };
    case "rateLimited":
      return { kind: "error", messageKey: "common.tooMany", retryable: true };
    case "conflict":
      return { kind: "error", messageKey: "order.stock", retryable: false };
    case "server":
      return { kind: "error", messageKey: "common.server", retryable: error.retryable, traceId: error.traceId };
  }
}
```

### 7.6 错误建模流程

**结论**：所有失败入口先收敛到同一套 `ApiError.kind`，再统一映射为「是否重试 + 文案 key + 日志」，避免每个调用点各写一套 if/else。

先看 HTTP 信号到 `ApiError.kind` 的映射（与 7.2 的联合类型、`retryable` 字段保持一致）：

| 入口信号 | `ApiError.kind` | `retryable` | 处理 |
| --- | --- | --- | --- |
| fetch reject / 超时 / 离线 | `network` | `true` | 提示网络，指数退避 |
| 401 / token 过期 | `unauthenticated` | `false` | 跳登录，不重试 |
| 400 / 422 且 `code` 可识别 | `validation` | `false` | 字段错误 → 表单 |
| 409 + 业务码 | `conflict` | `false` | 业务提示 |
| 429 + `Retry-After` | `rateLimited` | `true` | 按间隔重试 |
| 5xx；`code` 不可识别；响应结构解析失败 | `server` | 取响应 `retryable`，缺省 `false` | 上报 `traceId`，谨慎重试 |

```mermaid
flowchart TD
    S["调用边界<br/>fetch / db / JSON.parse"] --> T{"失败来源"}
    T -- "网络/超时" --> N["kind: network<br/>retryable: true"]
    T -- "401 / token 失效" --> A["kind: unauthenticated<br/>retryable: false"]
    T -- "HTTP 4xx + 错误体" --> V["解析 Problem Details"]
    V --> C{"code 可识别?"}
    C -- "400/422" --> K["kind: validation<br/>retryable: false"]
    C -- "409" --> F["kind: conflict<br/>retryable: false"]
    C -- "429" --> L["kind: rateLimited<br/>retryable: true"]
    C -- "否" --> U["kind: server<br/>code: 原始 code<br/>retryable: false"]
    T -- "HTTP 5xx" --> R["kind: server<br/>retryable: 取响应字段，缺省 false"]
    T -- "结构解析失败" --> P["kind: server<br/>code: CONTRACT_MISMATCH<br/>retryable: false"]
    K --> M["errorCode → 文案 key"]
    F --> M
    L --> M
    A --> M
    N --> M
    R --> M
    U --> M
    P --> M
    M --> UI["UI 状态：提示 / 重试 / 登录 / 兜底页"]
    K -.->|"4xx 可详细"| LOG["日志：脱敏 + traceId"]
    R -.->|"5xx 不泄露细节"| LOG
```

**追问**：为什么 `code` 不可识别或结构解析失败时默认不可重试？因为无法判断语义（可能是参数错误，也可能是服务端 bug），盲目重试会放大故障；只有 `network`、`rateLimited`、或 `server.retryable === true` 才重试。

---

## 8. DTO 与领域类型分层

**结论**：数据库行、传输 DTO、领域模型是三种不同的类型，生命周期和信任级别都不同；用同一个类型贯穿三层，等于把「数据库 schema」「对外契约」「业务不变量」绑死在一起。

### 8.1 三层类型

| 层 | 例子 | 谁产生 | 特点 |
| --- | --- | --- | --- |
| 行类型（Row） | `UserRow` | ORM/DB 驱动 | 含内部字段（`password_hash`）、`Date`/`Buffer`、可空列 |
| 传输 DTO | `UserDto` | API 契约 | 线上形状：字符串、可选字段、枚举、无方法 |
| 领域模型 | `User` | 解析器/工厂 | 品牌 ID、`Date`、不变量已校验、无内部字段 |

```ts
type UserRow = {
  id: string;
  email: string;
  password_hash: string;
  created_at: Date;
};

type UserDto = {
  id: string;
  email: string;
  createdAt: string; // ISO 8601
};

type User = {
  id: UserId;
  email: Email;
  createdAt: Date;
};
```

映射要显式写，不要 `{ ...row }`：

```ts
function toDto(row: UserRow): UserDto {
  return { id: row.id, email: row.email, createdAt: row.created_at.toISOString() };
}

function toDomain(dto: UserDto): ParseResult<User, ValidationError> {
  const parsed = UserDtoSchema.safeParse(dto);
  // ...解析后构造品牌 ID / Email
}
```

**边界**：`{ ...row }` 会把 `password_hash` 一起带到响应里（过度暴露，OWASP API3）；TypeScript 的「多余属性检查」只在对象字面量赋值时生效，`const dto: UserDto = row` 这种变量赋值**不会因为多出字段而报错**（缺字段/类型不符仍会报）。

### 8.2 品牌类型区分 ID

```ts
declare const orderIdBrand: unique symbol;
export type OrderId = string & { readonly [orderIdBrand]: true };

function getOrder(userId: UserId, orderId: OrderId): Promise<Order> { /* ... */ }

// getOrder(orderId, userId); // ❌ 编译错误：两个品牌不兼容
```

| 场景 | 不加品牌 | 加品牌 |
| --- | --- | --- |
| 多 ID 参数 | 顺序传反不报错 | 编译期拦截 |
| Map 键 | `Map<string, X>` 混用 | `Map<UserId, X>` 自文档 |
| 函数返回 | 裸 string 可冒充 | 必须经过解析/构造 |

**边界**：品牌增加类型噪音；跨进程/序列化后品牌丢失，接收端要重新解析；`as OrderId` 仍可伪造，品牌防的是「无意误用」不是「恶意构造」。

### 8.3 `Readonly` 与 `DeepReadonly` 防误改

```ts
type DeepReadonly<T> =
  T extends (infer U)[]
    ? ReadonlyArray<DeepReadonly<U>>
    : T extends object
      ? { readonly [K in keyof T]: DeepReadonly<T[K]> }
      : T;

type FrozenOrder = DeepReadonly<Order>;
```

| 手段 | 深度 | 运行时效果 |
| --- | --- | --- |
| `Readonly<T>` | 仅第一层 | 无 |
| `as const` | 字面量深度只读 | 无 |
| `DeepReadonly<T>` | 递归（数组/对象） | 无 |
| `Object.freeze` | 第一层 | 浅冻结（嵌套仍可改） |
| Immer `produce` | 结构共享 + 冻结 | 开发期可 `freeze` |

**边界**：`DeepReadonly` 会把函数、`Date`、`Map`/`Set` 也递归处理，可能得到不可用的类型；生产代码通常只对「配置/常量/状态快照」用，不要给所有领域类型套。运行时不可变需要 `Object.freeze`/Immer，类型只读不能阻止 `as any` 或外部库修改。

### 8.4 序列化边界：JSON 会丢什么

| 值 | `JSON.stringify` 结果 | 恢复后 |
| --- | --- | --- |
| `Date` | ISO 字符串 | 字符串，不是 `Date` |
| `Map` / `Set` | `{}` | 空对象 |
| `undefined`（对象属性） | 键消失 | 缺失 |
| `undefined`（数组元素） | `null` | `null` |
| `NaN` / `Infinity` | `null` | `null` |
| `BigInt` | 抛 `TypeError` | — |
| 函数 / `Symbol` | 键消失或 `null` | 丢失 |
| 类实例 | 自有可枚举属性 | 普通对象，原型丢失 |
| 循环引用 | 抛 `TypeError` | — |

**结论**：JSON 是「无类型、有损」的传输格式；`Date`、`Map`、`Set`、`BigInt` 必须在边界显式转换（DTO 用 ISO 字符串/数组/字符串化 BigInt），接收端再解析回领域类型。

```ts
// 序列化侧
const dto = { createdAt: date.toISOString(), tags: [...set] };

// 反序列化侧（zod）
const Schema = z.object({
  createdAt: z.iso.datetime().transform((s) => new Date(s)),
  tags: z.array(z.string()).transform((a) => new Set(a)),
});
```

`structuredClone` 能保留 `Date`/`Map`/`Set`/循环引用，但会丢原型、不能克隆函数/DOM 节点；它适合进程内深拷贝，不适合跨网络传输。细节见 [对象属性与深浅拷贝](../javascript/objects-properties-and-copy.md) 第 10 章。

---

## 9. 数据库与 ORM 类型

**结论**：ORM 生成类型让「查询结果」在编译期有形状，但类型来自 schema 文件/迁移状态，不是数据库实时状态；迁移与类型生成不同步，就会产生「类型说非空、运行时是 null」的漂移。

### 9.1 Prisma：生成客户端与 `select` 推断

```ts
const user = await prisma.user.findUnique({
  where: { id },
  select: { id: true, email: true },
});
// user: { id: string; email: string } | null

// import type { Prisma } from "@prisma/client";
type UserWithOrders = Prisma.UserGetPayload<{ include: { orders: true } }>;
```

| 特性 | 说明 |
| --- | --- |
| 类型来源 | `schema.prisma` → `prisma generate` 生成客户端 |
| `select`/`include` 推断 | 只返回选中的字段，类型精确 |
| 迁移 | `prisma migrate` 改数据库；类型要重新 `generate` |
| 漂移点 | 迁移没跑/没 generate；手改数据库；生产库与迁移历史不一致 |

**边界**：Prisma 的返回类型是「schema 声称的形状」，`select` 没选的字段不会出现，但**可空性**依赖 schema 的 `?`；如果数据库实际有 NULL 而 schema 标了非空，运行时会拿到 `null` 而类型说 `string`。

### 9.2 Drizzle：schema 即类型源

```ts
import { pgTable, text, integer, timestamp } from "drizzle-orm/pg-core";

export const orders = pgTable("orders", {
  id: text("id").primaryKey(),
  totalCents: integer("total_cents").notNull(),
  createdAt: timestamp("created_at", { withTimezone: true }).notNull().defaultNow(),
});

export type Order = typeof orders.$inferSelect;
export type NewOrder = typeof orders.$inferInsert;
```

| 特性 | 说明 |
| --- | --- |
| 类型来源 | TS schema 定义，`$inferSelect`/`$inferInsert` 推导 |
| 迁移 | `drizzle-kit generate` 生成 SQL，`migrate` 执行 |
| 优势 | 类型与 schema 同一份 TS，改字段立刻反映 |
| 漂移点 | 代码已改、迁移未执行（部署顺序）；数据库被手工改 |

**边界**：TS 类型更新是「立即」的，数据库结构更新是「部署时」的；先发代码后跑迁移会导致查询失败。Drizzle 的类型不会替你做运行时校验，从 DB 读出的值仍可能因脏数据不符合类型。

### 9.3 Kysely：手写 SQL 的类型安全

```ts
import type { Generated } from "kysely";

interface DB {
  users: {
    id: string;
    email: string;
    created_at: Generated<Date>;
  };
}

const rows = await db
  .selectFrom("users")
  .select(["id", "email"])
  .where("id", "=", userId)
  .execute();
// rows: { id: string; email: string }[]
```

| 特性 | 说明 |
| --- | --- |
| 类型来源 | 手写/`kysely-codegen` 生成的 `DB` interface |
| 优势 | SQL 表达力 + 类型检查，`select` 精确推断 |
| 迁移 | 不负责；用 Prisma/Drizzle/自建迁移工具 |
| 漂移点 | `DB` interface 与真实库不同步（列改名、可空性变化） |
| 边界 | `sql<T>` 模板里的断言是 `as`，`sql` 片段绕过类型检查 |

**边界**：Kysely 的类型安全覆盖「查询构造」，不覆盖「运行时结果」；`execute()` 返回的行仍是 DB 驱动给的普通对象，`Date`/`numeric` 的驱动表示（字符串 vs number）要自己处理。

### 9.4 迁移与类型漂移

| 漂移场景 | 现象 | 防法 |
| --- | --- | --- |
| 迁移未执行 | 查询报「列不存在」 | 部署流水线先迁移后发代码；启动时检查 schema 版本 |
| 类型未重新生成 | 编译通过、运行时字段缺失 | CI 校验 `generate` 后无 diff |
| 列可空但类型非空 | 运行时 `null`，下游崩 | 迁移加列时默认值/回填；类型与 DB 约束同源 |
| 手改生产库 | 类型与数据不一致 | 禁止手工 DDL；审计 |
| 多服务共库 | 各自 schema 认知不同 | 契约/所有权划分；只读视图 |

**实践**：把「生成类型」纳入 CI：`prisma generate && git diff --exit-code`、`kysely-codegen && git diff --exit-code`；迁移与代码同 PR，部署顺序固定（先迁移后代码，破坏性变更分两步）。

### 9.5 对比

| 维度 | Prisma | Drizzle | Kysely |
| --- | --- | --- | --- |
| 类型来源 | `schema.prisma` 生成 | TS schema 推导 | `DB` interface |
| 查询风格 | 客户端 API | TS 查询构造器 | SQL 构造器 |
| `select` 推断 | 强 | 强 | 强 |
| 迁移 | 内置 migrate | drizzle-kit | 无（外接） |
| 手写 SQL | `$queryRaw` 弱类型 | `sql` 模板 | `sql` 模板 |
| 适合 | 快速 CRUD、团队统一 | 类型即 schema、轻量 | 复杂 SQL、精细控制 |

---

## 10. 边界与代价

### 10.1 校验的性能与包体积

| 成本 | 来源 | 控制手段 |
| --- | --- | --- |
| CPU | 递归遍历 + 正则 + 错误对象构造 | 只校验边界；大数组分页；热点用 `.validate()` 只取布尔 |
| 内存 | `safeParse` 收集全部 issue；大输入复制 | 先限制 body/数组长度，再解析 |
| 包体积 | schema 库 + 所有 schema 定义 | 按需导入；`zod/mini`/valibot；schema 放服务端或懒加载 |
| 启动 | 顶层解析大量 schema | 懒加载非关键 schema；env 解析保留 |
| 类型检查 | 超大 schema 的推断 | 拆分 schema、避免巨型联合 |

**边界**：不要为了「性能」跳过边界校验——一次线上类型错误的排查成本远高于解析开销。真正要避免的是「同一份数据在多个层反复解析」「在渲染循环里每帧解析」「对 10 万条数组逐条 `safeParse` 并保留全部 issue」。

### 10.2 双重校验：前端 + 后端

| 层 | 目的 | 能否省略 |
| --- | --- | --- |
| 前端（表单/输入） | 即时反馈、减少无效请求 | 可省略，但体验差 |
| BFF/网关 | 聚合层参数校验、防脏数据透传 | 不建议 |
| 后端服务 | **信任边界**、安全、数据完整性 | **不可省略** |
| 数据库约束 | 最后防线（唯一键、非空、CHECK） | 不可省略 |

**结论**：前端校验是 UX，后端校验是安全。两者用同一份 schema（共享包/生成）可以减少规则漂移，但不能因为前端校验过就信任请求——攻击者直接调接口。

**边界**：共享 schema 也要注意「前端只需要子集」：后端 schema 含内部字段/严格规则时，前端复刻会导致误报；共享的是「公共契约部分」，不是全部实现细节。

### 10.3 schema 版本漂移

| 场景 | 风险 | 对策 |
| --- | --- | --- |
| 移动端/旧客户端长期在线 | 旧 schema 解析新响应失败 | 只加不改；未知字段剥离；未知枚举兜底 |
| 微前端/独立部署 | 各子系统契约版本不同 | 契约版本化；BFF 适配 |
| 缓存（localStorage/SW） | 旧结构缓存被新代码读取 | 缓存带版本号；读取时解析失败即丢弃 |
| 消息队列/事件 | 生产者升级、消费者未升级 | schema registry；向后兼容字段 |

**实践**：缓存写入时带 `version`，读取时先校验版本再解析；解析失败视为缓存未命中，不抛给用户。

### 10.4 `as` 的合理使用场景

| 场景 | 是否合理 | 理由 |
| --- | --- | --- |
| `JSON.parse` 结果转 `unknown` | ✅ | 阻止 `any` 扩散，不假装知道结构 |
| 品牌类型构造函数内 `as UserId` | ✅ | 刚完成格式校验 |
| schema 解析成功后拿输出 | ✅（通常不需要） | `safeParse` 已给类型；只有库 API 缺失时才断言 |
| `Array.isArray` / `in` 守卫后 | ✅ | 运行时已检查 |
| DOM `querySelector` 后 | ⚠️ | 需确认元素存在，`!` 更危险 |
| 测试夹具/ mock | ✅ | 测试环境可控 |
| `fetch().json() as User` | ❌ | 没有任何运行时检查 |
| `as unknown as T` 绕过不兼容 | ❌ | 关闭编译器保护，除非有注释说明运行时保证 |
| 模块互操作（CJS/ESM 类型不匹配） | ⚠️ | 优先修类型声明，实在不行局部断言 + 注释 |

**判断口诀**：`as` 之前必须有「运行时证据」；没有证据的 `as` 等于把 bug 推迟到线上。

### 10.5 类型安全不能替代的东西

| 维度 | 为什么类型系统管不了 | 正确防线 |
| --- | --- | --- |
| 鉴权/越权（BOLA） | 类型不描述「谁有权访问这个对象」 | 每个带 ID 的入口做对象级鉴权（见契约治理 10.3） |
| 限流/配额 | 类型不描述调用频率 | 网关/服务端限流，429 + `Retry-After` |
| 输入长度/资源上限 | `z.string()` 不限制长度 | `.max()` + body size limit + 分页上限 |
| 注入（SQL/XSS/命令） | 类型不描述字符串语义 | 参数化查询、转义、CSP |
| 正则 DoS | 用户提供的 pattern 可能灾难性回溯 | 不接受用户正则；限制长度；RE2 |
| 业务不变量 | 跨聚合/外部状态 | 领域层校验 + 数据库约束 |
| 数据新鲜度 | 类型不描述时间 | 缓存 TTL、版本号、ETag |

**结论**：类型安全是「编译期契约」，安全是「运行时边界」；两者正交。面试时说「用了 TypeScript 所以安全」是明确的减分项。

---

## 11. 高频追问集

**Q1：TypeScript 的类型能保证运行时安全吗？**
不能。类型在编译后被擦除，运行时执行的是 JS；`JSON.parse` 返回 `any`、HTTP 响应、env、storage 都不受类型约束。类型只保证「你写的代码在编译期自洽」，不保证「外部数据符合类型」。要运行时安全，必须在边界做 schema 解析。

**Q2：zod 的原理是什么？**
用 TS 值（schema 对象）描述结构，`parse` 时递归遍历输入、按 schema 节点校验并构造输出；`z.infer` 通过条件类型从 schema 的泛型参数反推 TS 类型。它不是「把类型变成运行时」，而是「用另一份运行时描述 + 类型层映射」实现双向一致。zod 4 还实现了 Standard Schema 的 `~standard.validate`，供其他工具消费。

**Q3：如何保证前后端类型一致？**
三条路：① 单一契约源 + 代码生成（OpenAPI → `openapi-typescript`、GraphQL → codegen、proto → buf generate）；② 同一 TS 工程共享类型（tRPC，仅限 monorepo/同栈）；③ 手写 + 契约测试（Pact）。无论哪种，运行时仍要校验：生成的类型不校验值，tRPC 只校验入参。

**Q4：`as` 什么时候可以用？**
在「运行时已经证明」之后：schema 解析后的品牌构造、`Array.isArray`/`in` 守卫后、测试夹具、`JSON.parse` 转 `unknown`。不能用于「让报错消失」：`fetch().json() as User`、`as unknown as T` 绕过不兼容、`!` 掩盖可能为 null 的值。判断标准是这行断言前有没有真实检查。

**Q5：怎么处理 `JSON.parse` 的返回值？**
立刻转 `unknown`，交给 schema 的 `safeParse`；不要赋给业务类型，不要用泛型参数假装类型。解析失败按「契约错误」处理（记录原文摘要 + 告警），不要静默返回 `null` 让下游猜。

**Q6：tRPC 的适用边界是什么？**
适合同一 TS 工程/单体仓库的全栈小团队：类型通过 `typeof appRouter` 共享，无代码生成。不适合对外 API、非 TS 客户端、跨团队独立发版、需要 HTTP 缓存/标准 REST 语义的场景。注意三点：只校验 `.input()`、输出不校验；部署偏斜时类型不对齐；客户端 import 服务端类型可能拖入服务端依赖。

**Q7：错误该怎么建模？**
区分「预期失败」和「程序错误」：预期失败用返回值（`Result` 或判别联合），程序错误用异常。错误对象带稳定 `code`、`retryable`、`traceId`、`fieldErrors`；用户文案用 i18n key 与 code 分离；`switch` 穷举 + `assertNever` 防漏分支；5xx 不泄露内部细节，4xx 可详细。

**Q8：环境变量怎么校验？**
在进程启动时用 schema 解析 `process.env` 一次，失败即退出：`z.object({ PORT: z.coerce.number(), DATABASE_URL: z.url() }).parse(process.env)`；Next 用 t3-env 做 server/client 分区；Vite 的 `import.meta.env` 是构建期注入、默认 `any`，要自己声明类型，且只有 `VITE_` 前缀会进客户端——任何密钥都不能放进去。

**Q9：为什么不能只靠 ORM 的类型？**
ORM 类型来自 schema 文件/生成物，不是数据库实时状态：迁移没跑、类型没重新生成、列可空性不一致、手改生产库，都会让「类型说非空、运行时是 null」。ORM 类型只保证查询构造正确，不保证结果值符合业务约束；关键路径仍要运行时校验 + 数据库约束。

**Q10：schema 校验会不会太慢/太大？**
校验成本与 schema 复杂度和输入规模成正比；把校验放在边界、限制输入体积、避免重复解析，通常不是瓶颈。包体积可以按需导入、用 `zod/mini`/valibot、把 schema 放服务端或懒加载。不要用「性能」当跳过校验的理由——线上一次类型错误的成本更高。

**Q11：品牌类型（brand）解决什么问题？**
结构化类型下 `UserId` 和 `OrderId` 都是 `string`，可以互换；品牌给类型加编译期标记，让裸 `string` 不能冒充已校验 ID，防止参数顺序传反、Map 键混用。品牌是静态构造，运行时不存在，序列化后会丢失，接收端要重新解析；`as` 仍可伪造，它防误用不防恶意。

**Q12：前端校验和后端校验重复吗？**
不重复，目的不同：前端是 UX（即时反馈、减少无效请求），后端是安全（信任边界、数据完整性），数据库约束是最后防线。可以共享「公共契约部分」的 schema 减少漂移，但后端不能因为前端校验过就信任请求；前端也不要复刻后端全部严格规则，否则后端演进会让前端误报。

---

## 12. 参考资料

**TypeScript 官方**

- TypeScript Handbook · Everyday Types / Narrowing / Generics：<https://www.typescriptlang.org/docs/handbook/2/everyday-types.html>
- TS 4.4 Release Notes（`useUnknownInCatchVariables`、`unknown` catch）：<https://devblogs.microsoft.com/typescript/announcing-typescript-4-4/>
- TS 4.9 Release Notes（`satisfies`）：<https://devblogs.microsoft.com/typescript/announcing-typescript-4-9/>
- TS 6.0 / 7.0 迁移与默认值：以官方 Release Notes 与 `tsconfig` 参考为准（`types`、`strict`、`module` 默认值）
- `lib.es5.d.ts` 中 `JSON.parse` 签名（TypeScript 仓库 `src/lib/es5.d.ts`）

**校验库**

- Zod 文档（v4.6）：<https://zod.dev/>；API 与 `.brand()`：<https://zod.dev/api>；错误格式化：<https://zod.dev/error-formatting>；v4 迁移：<https://zod.dev/v4/changelog>
- Valibot：<https://valibot.dev/guides/introduction/>
- ArkType：<https://arktype.io/docs/cheat-sheet>
- TypeBox：<https://github.com/sinclairzx81/typebox>
- io-ts：<https://github.com/gcanti/io-ts>
- Standard Schema：<https://standardschema.dev/>
- neverthrow：<https://github.com/supermacro/neverthrow>

**契约与代码生成**

- OpenAPI TypeScript：<https://openapi-ts.dev/introduction>
- GraphQL Code Generator：<https://the-guild.dev/graphql/codegen>
- tRPC：<https://trpc.io/docs/concepts>
- Buf / protobuf-es / ts-proto：<https://buf.build/docs/>、<https://github.com/bufbuild/protobuf-es>、<https://github.com/stephenh/ts-proto>
- OpenAPI Specification：<https://spec.openapis.org/oas/latest.html>

**配置、错误与数据层**

- t3-env：<https://env.t3.gg/docs/nextjs>
- Vite 环境变量：<https://vite.dev/guide/env-and-mode>
- React 错误边界：<https://react.dev/reference/react/Component#catching-rendering-errors-with-an-error-boundary>
- Prisma 类型与 `select`：<https://www.prisma.io/docs>
- Drizzle `$inferSelect`：<https://orm.drizzle.team/docs>
- Kysely：<https://kysely.dev/>

**交叉链接**

- 同主题：[类型系统基础](type-system-foundations.md)、[工具类型与类型模式](utility-types-and-type-patterns.md)、[模块、声明与发布](modules-declarations-and-publishing.md)、[tsconfig、构建与类型性能](tsconfig-build-and-type-performance.md)、[React 与 TypeScript](react-and-typescript.md)
- 跨主题：[JavaScript 基础总结](../javascript/summary.md)、[对象属性与深浅拷贝](../javascript/objects-properties-and-copy.md)、[API 设计与契约治理](../../system-design/api-design-and-contract-governance.md)、[SSR 与 Server Components](../react/ssr-and-server-components.md)、[Server/Client 边界](../nextjs/server-client-boundary.md)

---

## 13. 附：一页速记

1. **类型擦除**：类型不进运行时；`as` 不校验，只改编译器看法；`JSON.parse`/`response.json()`/`import.meta.env` 默认 `any`，是污染源。
2. **不可信输入**：HTTP、storage、URL、env、`postMessage`、第三方 SDK、DB 行——凡是跨边界的都要解析。
3. **Parse, don't validate**：边界把 `unknown` 解析成领域类型；内部签名只收领域类型；解析一次，失败显式。
4. **`Result` vs 抛错**：预期失败用返回值，程序错误用异常；边界统一转换，不要混层。
5. **品牌类型**：`UserId = string & { [brand]: true }`，防同形状类型互换；zod `.brand()` 可自动打；运行时不存在，序列化后要重解析。
6. **库选型**：zod 生态默认；valibot 体积敏感；arktype 类型语法；TypeBox 以 JSON Schema 为源；io-ts 仅存量 fp-ts。
7. **一致性**：schema-first 用 `z.infer` 不可能漂移；type-first 用 `ts-to-zod` + CI；手写「类型 + 校验」必分叉，用类型级断言/契约测试兜底。
8. **契约**：OpenAPI → `openapi-typescript`（只生成类型）；GraphQL → codegen；tRPC 仅同栈同仓；protobuf 解码即结构校验。生成类型不校验运行时值。
9. **版本兼容**：只加不改；未知字段剥离；未知枚举 `catch("UNKNOWN")`；改类型/改语义必须版本化。
10. **环境**：`process.env` 是 `string | undefined`；启动时 schema 解析、失败退出；Vite/Next 的公开前缀 = 会进 bundle，密钥绝不进去。
11. **错误**：稳定 `code` + `retryable` + `traceId` + `fieldErrors`；文案用 i18n key；`switch` 穷举；5xx 不泄露细节；错误边界只管渲染期。
12. **分层**：Row（内部字段/Date）→ DTO（线上字符串/无方法）→ Domain（品牌/不变量）；显式映射，别 spread；JSON 丢 Date/Map/Set/BigInt。
13. **ORM**：类型来自 schema/生成物，不是数据库实时状态；迁移与 `generate` 同步进 CI；`select` 推断强，但运行时值仍要防。
14. **代价**：校验放边界、限制输入体积、避免重复解析；前端校验是 UX，后端校验是安全；类型安全不替代鉴权、限流、长度限制。

**一句话**

> 类型系统负责「让错误的代码编译不过」，运行时校验负责「让错误的数据进不来」——把解析放在边界、把已解析类型传进内部、把失败建模成可穷举的分支，三者合起来才是端到端的类型安全。

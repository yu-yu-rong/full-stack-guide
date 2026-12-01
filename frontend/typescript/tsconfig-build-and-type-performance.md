# tsconfig、构建管线与类型性能

> 一句话概括：tsconfig 回答「编译哪些文件、按什么语义编译、和别的工程什么关系」三个问题；`tsc` 是一条固定管线（scanner → parser → binder → checker → emitter），**类型检查只发生在 checker**，所以 Babel/SWC/esbuild 这类单文件转译器天然不做类型检查；而「类型检查慢」几乎总能拆成「输入规模 × 类型实例化量 ÷ 并行度」三个可测量的因子。

预计阅读时间：大约 90 分钟

所属主题：[TypeScript 常见面试题总结](summary.md)

本文以 **TypeScript 7.0.2** 为基线（7.0 于 2026-07-08 GA，是编译器与语言服务的 Go 原生移植，项目代号 Corsa），**TypeScript 6.0**（2026-03-23，最后一个 JS 代码库版本）作迁移对照；5.x 只用于解释历史行为与版本归属，不当作当前默认。编译器源码锚点用 5.x/6.0 的 `src/compiler/*.ts` 路径；涉及 7.0 的 Go 实现时注明「Go 实现对应模块，未逐行核实」，不编造 Go 文件路径。配置语义以官方 TSConfig Reference 与 Release Notes 为准。

---

## 0. 阅读路线

| 读者 | 建议阅读 | 关注点 |
| --- | --- | --- |
| 初级（1 年内） | 1.1~1.2、2.1~2.3、3.1、4.1、附：一页速记 | 一个 tsconfig 由哪些块组成、strict 到底开了什么、为什么 Vite 不报类型错误 |
| 中级（1~3 年） | 全部，重点 1.3~1.4、2.5、3.2~3.4、4.2~4.3、5、6.1~6.3 | extends 合并规则、checker 的职责、isolatedModules 的由来、CI 怎么放类型检查 |
| 高级（3 年+） | 3.3~3.4、6.4~6.5、7 全部、8、10 | 增量与 references 的失效条件、类型实例化怎么度量、TS 7 的并行模型 |
| 选型/架构 | 2.5、4.3~4.4、5.3、8.3~8.4、9、10 | 转译与检查分离的代价、monorepo 编排、7.0 迁移顺序、哪些优化不该做 |

目录：

1. tsconfig 的结构与合并
2. 关键选项分组（含 6.0/7.0 默认值变化）
3. 编译管线：从源码到 `.js` 与 `.d.ts`
4. tsc vs 转译器
5. 类型检查放在哪
6. 增量与 monorepo
7. 类型性能
8. TS 7.0 的性能模型
9. 从 5.9/6.0 迁移到 7.0 的配置清单
10. 边界与代价
11. 高频追问集
12. 参考资料
附：一页速记

---

## 1. tsconfig 的结构与合并

### 1.1 一个 tsconfig 只有三层职责

**结论**：`tsconfig.json` 的所有字段都可以归入三层——**输入集合**（编译哪些文件）、**编译语义**（`compilerOptions`）、**工程关系**（`references`/`watchOptions`/`extends`）。配置出问题，先判断错在哪一层，比逐项猜选项快得多。

| 层 | 字段 | 作用 | 常见误用 |
| --- | --- | --- | --- |
| 输入集合 | `files`、`include`、`exclude` | 决定传给 `createProgram` 的 `rootNames` | 以为 `exclude` 能挡住被 `import` 的文件 |
| 编译语义 | `compilerOptions` | 目标、模块、严格度、输出、性能开关 | 把打包器/运行时选项写进 tsconfig（如 `baseUrl` 当路径别名） |
| 工程关系 | `references`、`composite`、`extends`、`watchOptions` | 工程间依赖、配置继承、监听策略 | 以为 `extends` 会继承 `references`（不会） |

### 1.2 files / include / exclude：输入集合的展开规则

**结论**：`files` 是精确清单，`include` 是 glob，`exclude` **只从 `include` 的结果里减**，不减 `files`，也挡不住任何被 `import`/`require` 解析到的文件。

```json
{
  "files": ["src/polyfills.ts"],
  "include": ["src/**/*.ts", "src/**/*.tsx"],
  "exclude": ["src/**/*.test.ts", "dist"]
}
```

机制要点：

- 未写 `files` 与 `include` 时，`include` 默认等价于 `**/*`；
- `include` 的默认扩展名是 `.ts`、`.tsx`、`.d.ts`；开 `allowJs` 后追加 `.js`、`.jsx`；
- `exclude` 的默认值是 `node_modules`、`bower_components`、`jspm_packages` 以及 `outDir`；
- `exclude` 只是「不主动加入」，**模块解析到的依赖仍会进 Program**——这就是「我 exclude 了测试文件，但构建里还是报测试文件的错」的根因：某处 `import` 了它，或它被另一个被包含的文件引用。
- TS 6.0 起 `rootDir` 默认是 **tsconfig 所在目录**（不再从输入文件推断公共根）。因此 `include: ["src"]` 且未写 `rootDir` 时，`outDir` 下会多出一层 `src/`；迁移时要显式写 `"rootDir": "src"`。

**边界**：想真正阻止「通过 import 扩张文件集」只能用 `noResolve`（几乎没人用，会破坏正常解析）或把不该进编译的文件移出目录；`exclude` 不是安全边界。**实践**：用 `tsc --listFilesOnly` 看最终文件清单，用 `tsc --explainFiles` 看「每个文件为什么被加进来」。

### 1.3 extends：合并规则与路径基准

**结论**：`extends` 合并的是 **`compilerOptions` 的浅层覆盖**；`files`/`include`/`exclude` 是**整体替换**；`references` 不继承。理解「浅合并 + 路径相对声明文件」两条，能解释 90% 的继承怪象。

| 被继承字段 | 合并行为 | 说明 |
| --- | --- | --- |
| `compilerOptions` | 逐 key 覆盖（浅合并） | 子配置写 `"lib": [...]` 会**整体替换**父配置的 `lib`，不会拼接 |
| `files` / `include` / `exclude` | 整体覆盖 | 子配置一旦声明，父配置的对应字段完全失效 |
| `references` | **不继承** | 每个工程显式声明自己的引用 |
| `watchOptions` | 浅合并 | 同上 |
| `compileOnSave` | 覆盖 | 见 1.5 |

路径基准（高频坑）：

- 父配置里的 `outDir`、`rootDir`、`paths`、`include` 等**相对路径，相对于声明它的那个配置文件**解析，而不是相对于最终使用它的子配置；
- 子配置里覆盖的路径，则相对于子配置文件；
- `extends` 的值按 Node 模块解析（`"./tsconfig.base.json"`、`"@org/tsconfig/base.json"` 都行）；
- TypeScript 5.0 起 `extends` 支持**数组**，后面的覆盖前面的；循环继承报错。

```json
{
  "extends": ["@org/tsconfig/base.json", "./tsconfig.overrides.json"],
  "compilerOptions": { "rootDir": "src", "outDir": "dist" }
}
```

**边界**：`extends` 解决「配置复用」，不解决「工程依赖」——共享一份 base 不会让 A 包看见 B 包的类型。跨包类型可见性归 `references`（第 6 节）。**实践**：base 只放与目录无关的语义开关；`rootDir`/`outDir`/`include` 留给每个包自己写。

### 1.4 references：工程之间的构建关系

**结论**：`references` 声明「本工程依赖哪些其他 tsconfig 工程」，让 `tsc --build` 按拓扑序构建、让编辑器跨工程跳转；被引用的工程必须 `composite: true`。它解决的是**构建编排与增量**，不是模块解析。

```json
{
  "files": [],
  "references": [
    { "path": "./packages/tokens" },
    { "path": "./packages/ui" },
    { "path": "./apps/web" }
  ]
}
```

`composite` 会隐式打开 `declaration`、`incremental`，并默认把 `rootDir` 设为配置目录；这些联动是后面 6.4 的坑源。细节留到第 6 节。

### 1.5 compileOnSave：一个遗留的编辑器约定

**结论**：`compileOnSave` 是**顶层字段**，语义是「保存文件时让 IDE 编译」，但 `tsc` 本身不读它，VS Code 也不实现它；今天它基本是历史遗留。

- 只有部分 IDE（Visual Studio 等）实现该约定；
- 现代替代：`tsc --watch` / `tsc -b --watch` 负责持续编译，编辑器语言服务负责即时诊断，保存时格式化/ lint 交给编辑器任务；
- 不要把它当「保存即类型检查」的开关——类型检查本来就在编辑器里实时发生（第 5 节）。

### 1.6 用 `--showConfig` 看「最终生效的配置」

**结论**：排查配置问题的第一步不是读文件，而是让编译器把它实际理解的结果打出来。

```bash
tsc --showConfig                      # 当前目录最近的项目
tsc -p apps/web/tsconfig.json --showConfig
tsc --showConfig | jq '.compilerOptions'
```

输出包含 `extends` 链合并后的 `compilerOptions` 与**展开后的 `files` 列表**（不再是 `include` 模式）。注意：

- 它不保证把每个隐式默认值都展开（例如由 `target` 推导的 `lib`），需要与文档/`--extendedDiagnostics` 对照；
- 配套三件套：`--listFilesOnly`（有哪些文件）、`--explainFiles`（为什么进来）、`--traceResolution`（模块怎么解析的）。

**实践**：CI 里可以把 `tsc --showConfig > tsconfig.effective.json` 作为产物存档，升级 TS 版本后 diff 一次，默认值变化一目了然。

---

## 2. 关键选项分组（含 6.0/7.0 默认值变化）

### 2.1 类型检查组：strict 及其 9 个子开关

**结论**：`strict` 是一个**开关组**：8 个经典子选项 + 5.6 起并入的 `strictBuiltinIteratorReturn`，共 9 项；`noUncheckedIndexedAccess`、`exactOptionalPropertyTypes` 等**不在 strict 内**，需要单独开。6.0 起 `strict` 默认为 `true`。

`strict` 展开的 9 项：

| 子选项 | 作用 | 典型影响 |
| --- | --- | --- |
| `noImplicitAny` | 推断不出类型时不许隐式 `any` | 未标注参数的函数、`obj[key]` 无索引签名 |
| `strictNullChecks` | `null`/`undefined` 不自动可赋值给一切 | `const x: string = maybeNull` |
| `strictFunctionTypes` | 函数参数**逆变**检查（方法声明除外） | 把 `(a: Dog) => void` 赋给 `(a: Animal) => void` |
| `strictBindCallApply` | `bind`/`call`/`apply` 参数类型校验 | `fn.call(obj, 多余参数)` |
| `strictPropertyInitialization` | 类字段必须在构造函数或声明处初始化 | `class A { x: number }` |
| `noImplicitThis` | `this` 推断为 `any` 时报错 | 独立函数里用 `this` |
| `alwaysStrict` | 输出 `"use strict"`，按严格模式解析 | 7.0 起设为 `false` 是硬错误 |
| `useUnknownInCatchVariables` | `catch (e)` 的 `e` 是 `unknown` 而非 `any` | `catch (e) { e.message }` |
| `strictBuiltinIteratorReturn` | 内置迭代器的 `TReturn` 为 `undefined`：`next().value` 在 done 时为 `undefined` | `[1].values().next().value` 推断为 `number \| undefined` |

strict 之外、但仍属「类型检查」的高价值选项：

| 选项 | 引入 | 语义 | 代价 |
| --- | --- | --- | --- |
| `noUncheckedIndexedAccess` | 4.1 | `arr[i]`、`record[key]` 结果加 `undefined` | 存量代码大量非空断言/判空，迁移成本最高的一项 |
| `exactOptionalPropertyTypes` | 4.4 | `{ a?: string }` 不再接受 `{ a: undefined }` | 与大量第三方类型定义冲突，通常要配合库升级 |
| `noImplicitOverride` | 4.3 | 覆写成员必须写 `override` | 小，建议开 |
| `noFallthroughCasesInSwitch` | 早期版本 | `switch` case 穿透报错 | 几乎无成本 |
| `noPropertyAccessFromIndexSignature` | 4.2 | 索引签名只能用 `obj["k"]`，不能 `obj.k` | 风格统一成本 |
| `useUnknownInCatchVariables` | 4.4 | 见上，strict 已含 | 需要收窄后才能访问属性 |

**边界**：`strictNullChecks` 是其余多数检查的地基，单独关它会让 `strict` 名存实亡；`exactOptionalPropertyTypes` 在 React props、第三方 SDK 上经常「类型定义本身就不精确」，全量开启前先评估依赖质量。**实践**：新项目全开 strict + `noUncheckedIndexedAccess` + `noImplicitOverride`；存量项目按目录渐进，`// @ts-expect-error` 要带原因且禁止裸 `@ts-ignore`。

### 2.2 模块/语言组

**结论**：`target`/`lib` 决定「语法降级到哪一版 + 默认加载哪些内置类型」，`module`/`moduleResolution` 决定「产物模块格式 + 如何找模块」，两者必须成对理解。

| 选项 | 6.0/7.0 默认 | 作用 | 备注 |
| --- | --- | --- | --- |
| `target` | `es2025`（浮动目标，随最新稳定 ES 走） | 降级语法、决定默认 `lib` | 5.x 默认是 `es5`；6.0 起 `es5` 弃用、7.0 硬错误 |
| `lib` | 由 `target` 推导 | 声明可用的内置 API 与 DOM | 浏览器项目显式写 `["es2024", "dom", "dom.iterable"]` 更可控 |
| `module` | `esnext` | 产物模块语法 | 5.x 默认随 `target`（`commonjs`/`es6`） |
| `moduleResolution` | `bundler`（`module: esnext` 时；trace 实测） | 模块查找算法 | 仍建议显式写 `bundler`（打包器）或 `nodenext`（Node） |
| `jsx` | 无默认（`.tsx` 必须显式） | JSX 转换方式 | React 17+ 用 `react-jsx`；不设会报 TS17004 |
| `verbatimModuleSyntax` | `false` | 原样保留 import/export 语法，只擦除 `import type` | 5.0 引入；单文件转译的最强约束 |
| `isolatedModules` | `false` | 禁止依赖跨文件类型信息才成立的写法 | 见 4.2 |
| `allowImportingTsExtensions` | `false` | 允许 `import "./x.ts"` | 5.0；必须配 `noEmit` 或 `emitDeclarationOnly`（5.7 起可配 `rewriteRelativeImportExtensions` 输出） |

`moduleResolution` 的默认值：6.0/7.0 在 `module: esnext` 下实际默认为 `bundler`（trace 实测）；5.x 文档表格的口径则是「`commonjs` → `node10`，`node16/nodenext` → 对应值，`preserve` → `bundler`，其余 → `classic`」。即使当前默认符合预期，**也建议显式声明**：打包器项目写 `bundler`，Node 项目写 `nodenext`，并在 CI 里用 `--showConfig` 固化，避免默认值再变。

其他 6.0/7.0 相关事实：

- `esModuleInterop`、`allowSyntheticDefaultImports`、`alwaysStrict` 在 7.0 已不能设为 `false`（分别等价于恒 `true`/`true`/跟随 strict）；
- `baseUrl` 在 6.0 弃用、7.0 硬错误；`paths` 自 **TS 4.1** 起即可**相对 tsconfig 文件本身**解析，不再需要 `baseUrl`；
- `module: preserve`（5.4）适合「源码交给打包器、同时允许 `import x = require()`」的场景；
- `resolveJsonModule` 让 `.json` 可被 import 并获得结构化类型，但产物里仍是运行时解析。

### 2.3 输出组

**结论**：输出选项里只有 `outDir`/`rootDir` 影响**目录结构**，`declaration`/`declarationMap`/`sourceMap` 影响**可调试性与发布形态**，`noEmit` 把 tsc 降级为纯检查器。

| 选项 | 作用 | 边界/代价 |
| --- | --- | --- |
| `outDir` | JS 与 `.d.ts` 的输出根 | 与 `rootDir` 共同决定层级；`rootDir` 之外的源文件报 TS6059 |
| `rootDir` | 源码根（6.0 起默认配置目录） | 不写会在 `dist` 下多套一层 `src/` |
| `declaration` | 生成 `.d.ts` | 需要 checker 计算推断类型，**不能跳过类型检查** |
| `declarationMap` | 生成 `.d.ts.map`，支持跳到源码 | 发布时要带 `sourcesContent` 或源码，否则跳转失效 |
| `sourceMap` | 生成 `.js.map` | 与打包器自己的 sourcemap 叠加时注意 `sources` 路径 |
| `noEmit` | 不写任何文件 | CI/打包器项目的标准形态；与 `incremental` 同用建议指定 `tsBuildInfoFile` |
| `removeComments` | 删除注释 | 会删掉注释，包括部分工具依赖的标记注释；license 头有专门的保留规则，但整体仍不建议依赖 |
| `emitDeclarationOnly` | 只出 `.d.ts` | 配合 `allowImportingTsExtensions` 或「打包器出 JS、tsc 只出类型」 |

**实践**：应用项目 `noEmit: true`，产物交给 esbuild/SWC/Vite；库项目 `declaration + declarationMap + sourceMap`，CI 里额外跑一次**不带** `skipLibCheck` 的发布检查（见 7.2）。

### 2.4 性能组

| 选项 | 默认 | 作用 | 什么时候用 |
| --- | --- | --- | --- |
| `skipLibCheck` | `false`（模板普遍显式开） | 跳过所有 `.d.ts` 的类型检查 | 应用默认开；库发布检查时关 |
| `incremental` | `false`（`composite` 时隐式开） | 把上次编译信息写入 `.tsbuildinfo` | 本地 watch、CI 需要跨次加速时 |
| `tsBuildInfoFile` | 有 `outDir` 时在 `outDir` 内，否则在 tsconfig 旁 | 指定缓存文件位置 | 想集中放 `node_modules/.cache` 时 |
| `assumeChangesOnlyAffectDirectDependencies` | `false` | watch/增量时只重查「变更文件 + 直接 import 它的文件」 | 大仓库 watch 想更快、且能接受偶尔全量跑一次 |
| `noCheck` | `false`（5.4 引入） | 只转译不检查 | 明确把检查拆到 CI 时；不能替代 `--noEmit` 的正确性 |

一个容易被记错的版本归属：`assumeChangesOnlyAffectDirectDependencies` 属于 **watchOptions**，官方 TSConfig Reference 标注的发布版本是 **3.8**（有些资料把它记成 5.4）；5.4 引入的是 `--noCheck`。二者都是「快而松」的加速开关，含义不要混。

### 2.5 6.0/7.0 默认值变化（迁移必背）

| 选项 | 5.9 默认 | 6.0/7.0 默认 | 迁移影响 |
| --- | --- | --- | --- |
| `strict` | `false` | **`true`** | 存量项目升级即爆错，需先按目录修 |
| `module` | 随 `target`（`commonjs`/`es6`） | **`esnext`** | Node CJS 项目必须显式写 `commonjs` 或改 `nodenext` |
| `target` | `es5` | **`es2025`**（浮动） | 产物语法变化，旧浏览器支持要重新评估 |
| `types` | 未指定 = 加载全部可见 `@types/*` | **`[]`** | `process`、`describe` 等全局消失，必须显式列 `types` |
| `rootDir` | 从输入文件推断公共根 | **tsconfig 所在目录** | `dist` 多一层 `src/`，库的 `types` 入口会错位 |
| `noUncheckedSideEffectImports` | `false` | **`true`** | `import "./x.css"` 需要 `*.css` 的模块声明 |
| `libReplacement` | `true` | **`false`** | 自定义 `lib` 替换行为变化，少见于业务项目 |
| `stableTypeOrdering` | 无此选项 | **7.0 恒为 `true`，不可关** | 保证并行检查下类型编号与产物稳定 |

这些项里，**`types` 与 `rootDir` 是升级后最常见的两类「莫名其妙」错误**：前者表现为 `Cannot find name 'process'`/`describe`，后者表现为发布包里类型路径多一层或声明文件找不到。

### 2.6 一份可直接用的基线配置

应用（打包器 + 独立类型检查）：

```json
{
  "compilerOptions": {
    "target": "es2024",
    "lib": ["es2024", "dom", "dom.iterable"],
    "module": "esnext",
    "moduleResolution": "bundler",
    "jsx": "react-jsx",
    "strict": true,
    "noUncheckedIndexedAccess": true,
    "noImplicitOverride": true,
    "noFallthroughCasesInSwitch": true,
    "noPropertyAccessFromIndexSignature": true,
    "verbatimModuleSyntax": true,
    "isolatedModules": true,
    "skipLibCheck": true,
    "noEmit": true,
    "incremental": true,
    "tsBuildInfoFile": "./node_modules/.cache/tsconfig.tsbuildinfo",
    "types": ["node"]
  },
  "include": ["src"],
  "exclude": ["dist", "coverage"]
}
```

Node 服务（不打包或只做轻打包）：

```json
{
  "compilerOptions": {
    "target": "es2024",
    "lib": ["es2024"],
    "module": "nodenext",
    "moduleResolution": "nodenext",
    "types": ["node"],
    "strict": true,
    "noEmit": true
  },
  "include": ["src"]
}
```

**边界**：`types: ["node"]` 要求装了 `@types/node`；测试全局（`vitest/globals`、`jest`）不要塞进主配置，单独建 `tsconfig.test.json` 继承主配置再追加，避免测试类型污染生产代码的全局环境。

---

## 3. 编译管线：从源码到 `.js` 与 `.d.ts`

### 3.1 五个阶段与 `Program`

**结论**：`tsc` 的处理是单向五段——**scanner（词法）→ parser（语法）→ binder（符号）→ checker（类型）→ emitter（产物）**；`Program` 是贯穿全程的容器，`TypeChecker` 只是 checker 暴露给外部的查询接口。

```mermaid
flowchart LR
    A["rootNames<br/>files / include 展开"] --> B["Program<br/>文件集 + 选项 + CompilerHost"]
    B --> C["Scanner<br/>文本 → Token"]
    C --> D["Parser<br/>Token → AST / SourceFile"]
    D --> E["Binder<br/>AST → Symbol 表"]
    E --> F["Checker<br/>Symbol → Type + 语义诊断"]
    F --> G["Emitter<br/>.js / .d.ts / .map"]
    B -.->|按需查询| H["Language Service / tsserver"]
    F -.->|类型信息| H
```

| 阶段 | 输入 → 输出 | 关键数据结构 | 产出诊断 |
| --- | --- | --- | --- |
| Scanner | 字符流 → token | `SyntaxKind`、token 位置 | 无（词法错误极少） |
| Parser | token → AST | `Node`、`SourceFile`（含 `text`、行映射） | **语法诊断** |
| Binder | AST → 符号表 | `Symbol`（flags、declarations、parent）、`SourceFile.locals` | 少量绑定错误（重复声明等） |
| Checker | AST + Symbol + lib → Type | `Type`、`Signature`、关系缓存 | **语义/类型诊断** |
| Emitter | AST + checker 类型信息 → 文件 | 输出文本、sourcemap | 少量 emit 诊断 |

细节（5.x/6.0 源码路径）：

- **scanner**（`src/compiler/scanner.ts`）：按需切 token，支持前瞻与 `reScan`（正则、模板字符串、JSX 需要重新扫描）；
- **parser**（`parser.ts`）：错误恢复式解析，尽量产出 AST 并继续；JSX 与类型语法都在这里处理；
- **binder**（`binder.ts`）：遍历 AST 建立作用域与符号，处理 `var` 提升、块级作用域、导出表、控制流容器；`Symbol` 的「声明身份」在这一步确定；
- **checker**（`checker.ts`）：最重的一段，负责类型构造、赋值兼容、收窄、泛型推断；`Type` 是惰性创建的，并用 identity/relation/subtype 多级缓存加速；
- **emitter**（`emitter.ts`、`declarationEmitter.ts`）：打印 JS；生成 `.d.ts` 时必须向 checker 要推断类型，所以**开 `declaration` 就不可能跳过检查**。

`Program`（`program.ts`）持有 `rootNames`、`CompilerOptions`、`CompilerHost`、`SourceFile[]`，负责模块解析、诊断聚合与 `emit`；`program.getTypeChecker()` 返回全局唯一的 `TypeChecker`。**Program 是一次快照**：watch 模式下文件变化会创建新 Program，但未变的 `SourceFile`/AST 会被复用。

### 3.2 Symbol 与 Type 的分工

**结论**：`Symbol` 回答「这个名字声明在哪」，`Type` 回答「这个值长什么样」；前者由 binder 建，后者由 checker 按需算。

```ts
interface User { id: string; name: string }

declare const u: User;
// Symbol: "u" 的声明（变量声明节点）
// Type:   { id: string; name: string }（checker 构造的结构类型）
```

- `Symbol` 带 `flags`（Class/Interface/Variable/Alias…）与 `declarations`，同名声明合并后挂在同一个 Symbol 上；
- `Type` 有结构（properties、call signatures）与身份（identity），关系缓存以类型对象为 key；
- 类型别名与接口在 checker 里的待遇不同：**接口有基于身份的 relation 缓存**，大对象形状用 `interface` 往往比反复展开的 `type` 交叉更快（第 7 节）。

**边界**：`Symbol` 不等于运行时对象——它只是编译期记录；`const enum` 成员、类型别名在运行时都不存在（见 4.2 与 [模块、声明与发布](modules-declarations-and-publishing.md)）。

### 3.3 「类型检查」到底发生在哪一步

**结论**：类型检查 = **checker 对每个 `SourceFile` 执行 `checkSourceFile`**，在你调用 `getSemanticDiagnostics()`、`getTypeAtLocation()`、`getQuickInfoAtPosition()` 时才真正发生；parser 只保证语法合法，binder 只建符号，emitter 假定前面都对。

```ts
// 语法错误 → parser 报；类型错误 → checker 报
const n: number = "1"; // parser 不报，checker 报 TS2322
```

这解释了三件事：

1. `noEmit` 不等于「不检查」——它只关掉写文件，checker 照跑；
2. `--noCheck` 才是真正跳过 checker（5.4），只做解析与 emit；因此它不能与 `declaration` 同用（没有类型信息可写声明）；
3. 编辑器「打开文件秒出红」是因为语言服务只检查**打开文件所在的项目子集**，而 CI 的 `tsc` 检查全量。

### 3.4 语言服务与 watch

**结论**：tsserver（7.0 起为 LSP 实现）复用同一套 scanner/parser/binder/checker，只是把「全量 Program」换成「按项目、按文件增量的 Program + 查询接口」；`--watch` 则是在 CLI 侧用文件监听驱动机重建。

| 能力 | 入口（5.x/6.0） | 说明 |
| --- | --- | --- |
| 语言服务 | `services.ts` 的 `createLanguageService` | 补全、跳转、hover、按文件诊断；宿主提供 `getScriptFileNames`、`getScriptSnapshot` |
| tsserver | `tsserver.ts`、`projectService.ts` | JSON 协议；按打开的工程懒加载；`geterr` 按文件批量要诊断 |
| watch | `watch.ts`、`watchPublic.ts` | 文件监听 → 触发重解析 → 新 Program；未变文件复用 AST |
| 7.0 | Go 实现 + LSP | 官方称编辑器打开含错文件从 17.5s 降到 1.3s 量级（VS Code 代码库口径），Go 模块路径未逐行核实 |

**边界**：语言服务与 CLI **可能用不同配置**（编辑器读最近 tsconfig，CLI 读 `-p` 指定的），出现「编辑器不报、CI 报」时先对齐 `--showConfig` 输出。watch 的增量依赖文件监听正确性，Docker/网络盘上事件丢失会表现为「改了不生效」，需要 `watchOptions.fallbackPolling` 兜底。

### 3.5 为什么 Babel 不做类型检查

**结论**：Babel 的插件模型是「**单文件 AST 进、单文件 AST 出**」，没有 Program、没有模块图、没有 `lib.d.ts`、没有符号表，因此它在结构上不可能做赋值兼容、泛型推断这类跨文件语义判断。

- 类型检查需要：全量文件集、模块解析结果、全局/模块作用域符号、内置 lib 类型、以及带缓存的类型关系计算——这些都属于 `Program` + `Checker`，不是单个文件能提供的；
- Babel 甚至不知道 `import { Foo }` 里的 `Foo` 是类型还是值（除非你写 `import type`），这正是 `isolatedModules` 存在的原因（4.2）；
- 反过来，Babel 能做的是**语法级转换**：擦除注解、转换 JSX、按插件改写 AST；它输出的 JS 不依赖类型信息。

**边界**：所以「Babel 能编译 TS」只说明语法兼容，不说明语义正确；同理，esbuild/SWC 也一样。**实践**：任何「转译器通过」都不构成类型正确的证据，CI 必须另有 `tsc --noEmit`。

---

## 4. tsc vs 转译器

### 4.1 一张表看清分工

**结论**：选择转译器的核心不是「谁快」，而是「它是否需要跨文件类型信息」——需要的只有 `tsc`（和基于 tsc 的 ts-node/ts-loader），其余都是单文件擦除器。

| 工具 | 是否类型检查 | 转译单位 | 支持 const enum/namespace | 装饰器 | 适用 |
| --- | --- | --- | --- | --- | --- |
| `tsc` | **是**（checker 全量） | 整个 Program（多文件） | 完整：跨文件内联 `const enum`、namespace 合并、`import =` | legacy（`experimentalDecorators`）与标准（5.0+），legacy 可带 `emitDecoratorMetadata` | CI 类型检查、`.d.ts` 生成、需要精确语义的构建 |
| Babel（`@babel/preset-typescript`） | 否 | 单文件 | `const enum` 仅单文件内联（`optimizeConstEnums`），跨文件不内联；namespace 可输出 IIFE | legacy 插件；标准装饰器插件（2023-11 提案版本） | 已有 Babel 管线、依赖 Babel 插件生态（如某些 CSS-in-JS、React Compiler） |
| SWC | 否 | 单文件 | `const enum` 单文件内联；namespace 支持 | legacy 与 2022-03 标准装饰器，metadata 可配 | Next.js、Rspack 等 Rust 构建链 |
| esbuild | 否 | 单文件 | `const enum` 单文件内联（跨文件退化为普通 enum 语义）；namespace 支持 | legacy 可用（依赖 tsconfig 开关），标准装饰器支持滞后，用前查版本 | Vite dev、tsup、轻量打包 |
| Vite/Rollup 插件 | 取决于插件 | 单文件（esbuild/SWC）或整包（TS 插件） | 取决于底层 | 取决于底层 | 前端应用构建；类型检查交给 `tsc`/`vue-tsc` |
| ts-node | **是**（默认） | Program，按需编译 | 完整 | 同 tsc | Node 脚本、测试；`transpileOnly` 可关检查 |
| tsx | 否 | 单文件（esbuild） | 同 esbuild | 同 esbuild | 本地跑 TS 脚本、快速启动 |

**边界**：表里的「支持」是语义级近似，具体版本行为要以各工具当前文档为准；`const enum` 跨文件内联是 `tsc` 独有能力，也是「换 esbuild 后包体积/常量值变化」的经典来源。**实践**：团队规范里直接禁用跨文件 `const enum`（或改用 `as const` 对象），比争论工具差异更有效。

### 4.2 isolatedModules 的由来

**结论**：`isolatedModules` 是给**单文件转译器**上的保险——它把「必须看到别的文件才知道怎么擦除」的写法变成编译错误，保证每个文件都能独立转译。

单文件转译器必须在不看类型的情况下决定「这个 import 要不要保留」。危险写法：

```ts
// a.ts
export interface Foo { x: number }
export const bar = 1;

// b.ts
import { Foo, bar } from "./a";
// 转译器不知道 Foo 是类型，可能保留 import { Foo } → 运行时 Foo 不存在
```

`isolatedModules` 报错的典型场景：

- 重新导出类型却不用 `export type`：`export { Foo } from "./a"`；
- 在非模块文件里写 `namespace`（无法判断是否可擦除）；
- 引用 ambient `const enum` 成员（跨文件内联需要类型信息）；
- 5.4 新增：type-only import 与本地值同名冲突。

**更强替代**：`verbatimModuleSyntax`（5.0）不再「猜」，而是**原样保留**所有 import/export，只擦除显式 `import type`；同时不允许把 ESM 语法 emit 成 CJS（要写 `import x = require()`）。新项目直接用 `verbatimModuleSyntax`，`isolatedModules` 可视为它的子集保障。

**边界**：开了 `verbatimModuleSyntax` 后，`import { type Foo, bar }` 这种行内修饰必须写全，存量代码需要 codemod；Node 的 `nodenext` 项目还要注意 `.js` 扩展名与 `type` 字段。

### 4.3 为什么生产构建通常「esbuild/SWC 转译 + tsc --noEmit」

**结论**：转译是**逐文件、可并行、无需类型信息**的工作，esbuild（Go）/SWC（Rust）能做到毫秒级；类型检查是**全程序、需要符号与关系缓存**的工作，6.0 的 JS 实现只能单线程。拆开各干各的，总时间最短，且失败原因清晰。

```mermaid
flowchart LR
    S["src/*.ts"] --> E["esbuild / SWC<br/>单文件转译"]
    E --> B["bundle / 产物"]
    S --> T["tsc --noEmit<br/>全量类型检查"]
    T --> C["CI 门禁"]
```

三类理由：

1. **性能**：转译器跳过 binder/checker，常见项目快一个数量级；打包器还能并行处理文件；
2. **职责**：打包器负责 chunk、tree shaking、资源、HMR；`tsc` 负责语义正确性与 `.d.ts`；
3. **可观测**：类型错误由一条命令统一报告，不被 loader 的增量/缓存掩盖。

**代价**：

- 两套解析器对语法的理解可能有差异（装饰器版本、`const enum`、`import =`），所以要用 `isolatedModules`/`verbatimModuleSyntax` 把「只有 tsc 能处理」的写法提前禁掉；
- 转译器不生成 `.d.ts`，库仍然要 `tsc --emitDeclarationOnly`（或 `tsc -b`）；
- 两套 sourcemap 叠加时，调试定位可能偏一层，需要验证 `sources` 路径。

**实践**：`build = esbuild && tsc --noEmit` 的串行写法只适合小项目；大项目让两者在 CI 并行（两个 job），打包任务不阻塞类型检查，最后统一门禁。

### 4.4 什么时候反而该用 tsc/ts-node

- **库发布**：需要 `.d.ts`、`declarationMap`，且必须用 tsc 的完整语义；
- **Node 脚本/测试**：ts-node 默认检查，能直接暴露类型问题；追求启动速度再用 `transpileOnly` + 单独 `tsc --noEmit`；
- **依赖 `emitDecoratorMetadata` 的框架**（NestJS、TypeORM 等）：Babel/esbuild 对 metadata 的支持不完整，tsc/SWC 更稳；
- **需要跨文件 `const enum` 内联**：只有 tsc 能保证。

---

## 5. 类型检查放在哪

### 5.1 五个位置与取舍

**结论**：类型检查有五个落点——编辑器、CI、构建进程内、独立检查进程、lint；正确姿势是「编辑器求快、CI 求全、构建期不重复全量检查」。

| 位置 | 工具 | 类型信息范围 | 延迟 | 代价/边界 |
| --- | --- | --- | --- | --- |
| 编辑器 | tsserver / LSP | 当前工程（可懒加载引用） | 毫秒级 | 只覆盖打开的文件与项目；配置可能与 CLI 不同 |
| CI | `tsc --noEmit` / `tsc -b` | 全量 | 分钟级（7.0 十秒级） | 反馈最晚，但唯一能保证全量正确 |
| 构建进程内 | `ts-loader`（`transpileOnly: false`） | 全量 | 阻塞构建 | 慢，且与打包耦合，不推荐大项目 |
| 独立检查进程 | `fork-ts-checker-webpack-plugin` | 全量 | 与构建并行 | 多一份内存；配置 `async: false` 才会阻塞产物 |
| 独立检查进程（Vite） | `vite-plugin-checker` | 全量（按 tsconfig，含跨文件） | dev 覆盖层 | 仅 dev 体验；`vite build` 不做类型检查 |
| lint | typescript-eslint 类型感知规则 | 全量（按 project service） | 秒~分钟 | 慢 2~10 倍；只跑规则，不做完整类型检查 |

### 5.2 构建期 vs 提交期：把检查放在「错误最便宜」的地方

**结论**：**提交期只做快检查，构建/CI 做全量**。把全量 `tsc` 塞进 pre-commit 会让提交变成分钟级，团队会开始用 `--no-verify` 绕过——这比不检查更糟。

| 时机 | 跑什么 | 目的 |
| --- | --- | --- |
| 保存/输入 | 编辑器语言服务 | 即时反馈 |
| pre-commit | lint-staged（eslint 单文件规则、prettier） | 拦格式与明显错误 |
| pre-push（可选） | 受影响包的 `tsc -b` | 减少 CI 往返 |
| CI PR | `tsc -b`（references 仓，产出 `.d.ts`）或 `tsc --noEmit`（单工程）+ 类型感知 lint | 全量门禁 |
| 发布 | 不带 `skipLibCheck` 的 `tsc -p tsconfig.build.json` | 保证 `.d.ts` 可消费 |

**边界**：lint-staged 对单文件跑 `tsc` 意义不大——单文件检查会丢失跨文件上下文，还会因缺少项目配置报一堆无关错；要检查就按项目跑，或用 `tsc --noEmit` 的增量模式。

### 5.3 具体接法

**webpack + fork-ts-checker**：

```js
// webpack.config.js（示意）
const ForkTsCheckerWebpackPlugin = require("fork-ts-checker-webpack-plugin");

module.exports = {
  module: {
    rules: [{ test: /\.tsx?$/, loader: "ts-loader", options: { transpileOnly: true } }],
  },
  plugins: [new ForkTsCheckerWebpackPlugin({ async: false })],
};
```

`transpileOnly: true` 让 ts-loader 只擦类型，检查交给 fork 出去的进程；`async: false` 让构建在类型错误时失败（CI 用），本地 dev 可设 `true` 不阻塞。

**Vite + vite-plugin-checker**：

```ts
// vite.config.ts
import checker from "vite-plugin-checker";

export default {
  plugins: [checker({ typescript: { tsconfigPath: "./tsconfig.json" } })],
};
```

它在 worker 里按 tsconfig 跑一次完整 `tsc`（Vue 项目用 `vue-tsc`），把错误显示为浏览器覆盖层；**只服务 dev 体验**，`vite build` 仍然不做类型检查，CI 要单独跑 `tsc --noEmit`。

**typescript-eslint 类型感知规则**：

```js
// eslint.config.js（flat config，示意）
import tseslint from "typescript-eslint";

export default tseslint.config({
  files: ["src/**/*.ts", "src/**/*.tsx"],
  languageOptions: {
    parser: tseslint.parser,
    parserOptions: { projectService: true, tsconfigRootDir: import.meta.dirname },
  },
  rules: {
    "@typescript-eslint/no-floating-promises": "error",
    "@typescript-eslint/no-misused-promises": "error",
    "@typescript-eslint/await-thenable": "error",
  },
});
```

这类规则（`no-floating-promises`、`no-misused-promises`）依赖类型信息，是 `tsc` 查不出来的；代价是 lint 时间显著上升，建议只对 `src/**` 开，测试与配置文件用非类型感知规则。

### 5.4 缓存：让 typecheck 变成可缓存任务

**结论**：monorepo 里类型检查应当是一个**有输入哈希、有产物、可远程缓存**的任务；Turborepo/Nx 都能做到，但前提是把 `tsconfig`、lockfile、源码都纳入哈希，并把 `.tsbuildinfo` 声明为产物。

```json
{
  "$schema": "https://turbo.build/schema.json",
  "tasks": {
    "typecheck": {
      "dependsOn": ["^build"],
      "outputs": ["*.tsbuildinfo", "node_modules/.cache/*.tsbuildinfo"]
    },
    "build": {
      "dependsOn": ["^build"],
      "outputs": ["dist/**"]
    }
  }
}
```

- `dependsOn: ["^build"]`：上游包先产出 `.d.ts`，下游才有类型可查；若全仓统一用 `tsc -b`，也可以只留一个根任务。
- Turbo 自动把 `package.json`、lockfile、`tsconfig*.json`、源码纳入哈希；漏掉自定义配置文件会导致「改了配置仍命中旧缓存」。
- Nx 侧用 `nx affected -t typecheck` 只跑受影响项目，配合 `@nx/js:tsc` 的 `outputs` 与远程缓存。

**边界**：缓存键不包含**环境**（Node 版本、TS 版本、`NODE_OPTIONS`），跨环境共享远程缓存可能拿到不兼容的 `.tsbuildinfo`；升级 TS 大版本后要主动清一次缓存。

---

## 6. 增量与 monorepo

### 6.1 incremental 与 `.tsbuildinfo`

**结论**：`incremental` 把「上次编译的文件版本、选项哈希、诊断、emit 签名、引用工程状态」写进 `.tsbuildinfo`；下次启动先读它，只重查受影响文件。它是**本地 watch 与 CI 跨次加速**的基础。

```bash
tsc -p . --incremental --tsBuildInfoFile node_modules/.cache/tsconfig.tsbuildinfo
```

- 默认位置：有 `outDir` 时放在 `outDir` 内，否则在 tsconfig 旁；
- 文件可安全删除，删了只是退化为全量；
- 写入是「尽力而为」：进程被强杀可能留下不完整缓存，表现为奇怪诊断，清掉重跑即可；
- 与 `noEmit` 同用建议显式指定 `tsBuildInfoFile`，否则缓存文件会落在 tsconfig 旁，容易误提交或误删；

**边界**：`.tsbuildinfo` 的正确性依赖「文件内容哈希 + 选项 + 依赖图」，任何一项没被记录都会造成**陈旧诊断**（该报的错没报）。TS 版本升级会改变内部格式，通常直接失效重建。

### 6.2 `--watch` 的工作方式

**结论**：`--watch` 用文件监听替代「每次全量启动」，变化时重建 Program，但复用未变文件的 AST 与类型缓存；7.0 把监听器换成 Parcel 文件监听器的 Go 移植，空闲 CPU/内存更低。

```bash
tsc -p . --watch --preserveWatchOutput
tsc -b --watch
```

- 监听失效的常见环境：Docker 挂载盘、NFS、某些 CI 容器；用 `watchOptions.fallbackPolling` 兜底；
- `--preserveWatchOutput` 避免清屏，便于看历史错误；
- `assumeChangesOnlyAffectDirectDependencies` 可进一步只重查直接依赖，代价是可能漏掉「间接依赖但类型确实变了」的诊断，需要定期全量。

### 6.3 project references：构建图而不是路径别名

**结论**：`references` 建立**工程级依赖图**：被引用工程先构建出 `.d.ts`，引用方只消费声明文件。它同时解决三件事——构建顺序、增量边界、编辑器跨包跳转；但它**不是** `paths` 的替代品。

```json
{
  "compilerOptions": {
    "composite": true,
    "declaration": true,
    "declarationMap": true,
    "rootDir": "src",
    "outDir": "dist"
  },
  "include": ["src"]
}
```

`composite: true` 的联动：隐式 `declaration: true`、`incremental: true`，并默认把 `rootDir` 设为配置目录；因此 base 配置里的 `noEmit: true` 必须被覆盖为 `false`，否则报错。

```bash
tsc -b                 # 按拓扑序构建所有引用工程
tsc -b --verbose       # 看每个工程是否 up-to-date
tsc -b --dry           # 只报告将构建什么
tsc -b --force         # 忽略 .tsbuildinfo 全量重建
tsc -b --clean         # 清理产物与缓存
```

```mermaid
flowchart TD
    R["根 tsconfig.json<br/>files: [] + references"] --> W["apps/web"]
    R --> U["packages/ui"]
    R --> T["packages/tokens"]
    W -->|references| U
    U -->|references| T
```

依赖边只表达「谁引用谁」；构建顺序由 `tsc -b` 按拓扑决定：`tokens → ui → web`，被依赖方先产出 `.d.ts` 与 `.tsbuildinfo`，引用方再消费声明。

### 6.4 pnpm workspace + references 的典型布局

```text
repo/
├── pnpm-workspace.yaml
├── package.json
├── tsconfig.base.json          # 只放语义开关
├── tsconfig.json               # solution：files: [] + references
├── packages/
│   ├── tokens/
│   │   ├── tsconfig.json       # composite
│   │   └── src/
│   └── ui/
│       ├── tsconfig.json       # composite + references: ../tokens
│       └── src/
└── apps/
    └── web/
        ├── tsconfig.json       # references: ../../packages/ui
        └── src/
```

```yaml
# pnpm-workspace.yaml
packages:
  - "apps/*"
  - "packages/*"
```

`packages/ui/tsconfig.json`：

```json
{
  "extends": "../../tsconfig.base.json",
  "compilerOptions": {
    "composite": true,
    "rootDir": "src",
    "outDir": "dist",
    "noEmit": false
  },
  "include": ["src"],
  "references": [{ "path": "../tokens" }]
}
```

**实践要点**：

- 每个包都显式 `rootDir`/`outDir`，否则 6.0 的 `rootDir` 默认值会把目录结构搞乱；
- 包的 `package.json` 里 `types` 指向 `dist/index.d.ts`，`exports` 同时给 `import`/`require` 条件（见 [模块、声明与发布](modules-declarations-and-publishing.md)）；
- pnpm 的 symlink 结构下，`preserveSymlinks` 一般保持默认（false），让 TS 按真实路径解析；
- 根 `tsconfig.json` 用 `files: []` 防空输入报错（TS18003）。

**边界**：references 要求每个工程都能独立构建，交叉引用（A 引 B、B 又引 A）直接失败；对只有两三个包的小仓库，references 的编排成本大于收益，单个 tsconfig + 打包器即可。

### 6.5 TS 7 的 `--builders`

**结论**：7.0 在 `--build` 模式下新增 `--builders <n>`，让**相互独立的引用工程**并行构建；它与 `--checkers` 相乘，`--builders 4 --checkers 4` 最多 16 个并发检查器。

```bash
tsc -b --builders 4 --checkers 4
```

**边界**：并行度受工程图拓扑限制（有依赖的工程不能并行），且内存随并发线性上升；CI 容器 CPU 配额小于 4 时调大只会更慢。发布构建建议固定 `--builders` 数值，避免机器差异导致缓存/基线漂移。

---

## 7. 类型性能

### 7.1 类型检查为什么慢

**结论**：类型检查的成本可以定性写成 **Σ 每文件的解析/绑定成本 + 类型实例化量 × 单次类型比较成本，再除以并行度**（定性公式，不是可代入的精确模型）；其中最容易失控的是**泛型实例化**与**条件/映射类型的组合爆炸**，而不是「代码行数」。

| 因素 | 机制 | 缓解 |
| --- | --- | --- |
| 类型实例化 | 每次把泛型应用到具体类型，checker 可能创建新的 `Type` 并做关系比较；缓存 key 复杂 | 给中间结果起名字（类型别名/接口），减少重复展开 |
| 条件/映射的笛卡尔积 | 分布式条件类型对联合的每个成员分别求值；映射类型 × 联合 = 成员数相乘 | 收敛联合规模、拆分大类型、避免在超大对象上做 `DeepPartial` |
| 递归深度 | 递归类型每层都实例化；5.x checker 常量：实例化深度 100、单次编译实例化总数上限 5,000,000，超出报 TS2589 | 改成迭代式/尾递归、限制输入规模、必要时手写展开 |
| 声明文件规模 | `lib.dom.d.ts`、大体积 `@types` 都要 parse/bind，checker 还要检查其内容 | `skipLibCheck`、`types` 收敛、升级依赖 |
| `@types` 全量加载 | 5.x 默认把可见的 `node_modules/@types/*` 全部作为全局类型加入 | 6.0 起默认 `types: []`，显式声明需要的包 |
| 模块解析 | 每个 import 都要走解析算法；barrel 文件放大图 | `moduleResolution: bundler`、减少巨型 barrel、`paths` 精确映射 |

一个典型的「类型层性能事故」：

```ts
type DeepPartial<T> = T extends object
  ? { [K in keyof T]?: DeepPartial<T[K]> }
  : T;

type Paths<T, P extends string = ""> = {
  [K in keyof T & string]: T[K] extends object
    ? `${P}${K}` | Paths<T[K], `${P}${K}.`>
    : `${P}${K}`;
}[keyof T & string];
```

在几百个字段的领域模型上对 `DeepPartial<Model>` 或 `Paths<Model>` 做一次推断，就可能触发大量实例化；如果它又出现在一个被反复调用的泛型函数签名里，成本会按调用点放大。**改法**：把常用的部分固化成具名类型、限制递归深度、用 `interface` 承载对象形状、把「路径字符串」这类计算从热路径移到构建期生成。

### 7.2 skipLibCheck 的作用与风险

**结论**：`skipLibCheck` **跳过所有 `.d.ts` 的类型检查**（包括你自己的声明文件），但**不跳过解析和绑定**，也不跳过你使用这些声明时的检查；它省的是「检查依赖声明内部一致性」的时间。

| 它跳过 | 它不跳过 |
| --- | --- |
| 第三方 `.d.ts` 内部的类型错误 | `import` 该包时的签名匹配 |
| 多个 `@types` 之间的全局声明冲突检查 | `.d.ts` 的解析与符号绑定 |
| 你自己 emit 的 `.d.ts` 的再检查 | 你的 `.ts` 源码的完整检查 |

**风险**：

- 依赖包声明文件本身坏了（错误的泛型约束、重复全局声明），你会在**使用处**看到莫名其妙的错误，而不是在依赖处；
- 两个 `@types` 包声明同一个全局（老版 `@types/node` 与 DOM）时，冲突被掩盖，运行时行为仍可能不对；
- **库作者**如果发布时也开 `skipLibCheck`，可能发出消费者无法使用的 `.d.ts`。

**实践**：应用默认 `true`；库的发布 CI 用 `skipLibCheck: false` 跑一次 `tsc -p tsconfig.build.json`，在 `tsconfig.build.json` 里覆盖 `noEmit: false` 生成声明后做一次消费测试（`arethetypeswrong` 之类工具也可用）。

### 7.3 把 `types` 收敛到必要包

**结论**：6.0 起 `types` 默认 `[]`，这是性能与正确性的双重改进：不再把整棵 `@types` 树塞进全局作用域，也让「我到底依赖哪些全局」显式化。

```json
{
  "compilerOptions": {
    "types": ["node"]
  }
}
```

- 测试全局（`vitest/globals`、`jest`）放到 `tsconfig.test.json`；
- 只在某个文件需要的环境类型，用 `/// <reference types="..." />` 局部引入；
- `typeRoots` 默认是向上查找的 `node_modules/@types`，自定义 monorepo 时确认没有把整个仓库的 `@types` 都暴露进来；
- 5.x 迁移时若懒得逐个列，可临时 `"types": ["*"]` 恢复旧行为，但这是**过渡手段**，不是终点。

### 7.4 避免巨型联合与深层条件类型

**结论**：类型层的性能问题大多来自「结构上合法但组合上爆炸」的写法；优化方向是**减少实例化点、给类型命名、限制递归**，而不是换机器。

```ts
type Size = "xs" | "sm" | "md" | "lg" | "xl";
type Tone = "primary" | "neutral" | "danger";
type Kind = "solid" | "outline" | "ghost";

// 差：三个维度直接做模板字面量笛卡尔积，联合成员数 = 5 × 3 × 3 = 45；
// 它一旦出现在泛型签名里，每个调用点都可能重新展开
type Variant = `${Size}-${Tone}-${Kind}`;

// 好：把维度参数化，联合只在真正需要收敛的地方计算，且中间结果有名字
type VariantOf<S extends Size, T extends Tone, K extends Kind> = `${S}-${T}-${K}`;
```

维度越多，乘积增长越快：4 个 10 成员维度就是 10,000 个成员，任何「对 `Variant` 做 `keyof`/条件分发/映射」的操作都会按这个规模展开。**改法**：参数化维度、限制组合数、把「全排列」这类计算移到构建期生成。

三条经验规则：

1. **对象形状优先 `interface`**：接口有基于身份的 relation 缓存，交叉类型/映射类型每次都要重新比较结构；
2. **中间类型起名**：`type UserPatch = Partial<Pick<User, "name" | "email">>` 比在内联位置反复写表达式更容易被缓存与阅读；
3. **限制递归**：模板字面量 + 递归（如路由路径解析）一定要有深度上限或输入约束，否则一次错误输入就能拖垮编辑器。

### 7.5 度量：`--diagnostics`、`--extendedDiagnostics` 与 `--generateTrace`

**结论**：不要凭感觉优化类型。先用 `--extendedDiagnostics` 看**哪一阶段**慢，再用 `--generateTrace` 看**哪个文件/哪个类型**慢。

```bash
tsc -p . --diagnostics
tsc -p . --extendedDiagnostics
tsc -p . --generateTrace ./trace
```

`--extendedDiagnostics` 的示意输出（数值随项目变化）：

```text
Files:                         1284
Lines of TypeScript:         412033
Identifiers:                 612884
Symbols:                     498211
Types:                       302144
Instantiations:             2100342
Memory used:                612345K
Assignability cache size:    182034
Identity cache size:          92011
Subtype cache size:           30122
I/O read time:                0.42s
Parse time:                   1.80s
ResolveModule time:           0.31s
Bind time:                    0.55s
Check time:                   8.40s
printTime:                    0.02s
Emit time:                    0.00s
Total time:                  11.48s
```

| 指标 | 看什么 |
| --- | --- |
| `Files` / `Lines` | 输入规模是否异常（有没有把 `dist`、测试快照带进来） |
| `Instantiations` | 类型实例化总量，通常是最直接的成本信号 |
| `Types` / `Symbols` | 类型/符号规模，过大说明声明或联合太肥 |
| `Check time` 占比 | 若远大于 Parse/Bind，优化重点在类型而非文件数 |
| `Memory used` | 与 CI 容器内存对照，决定是否需要分片 |
| 关系缓存大小 | 缓存命中差（size 巨大）说明类型比较重复 |

`--generateTrace <dir>` 会产出 `trace.json` 与 `types.json`：

- `trace.json`：Chrome Trace Event 格式，记录 `checkSourceFile`、`checkExpression`、`instantiateType`、`structuredTypeRelatedTo` 等区间；
- `types.json`：每个类型的 id、`symbolName`、`instantiatedType`、`typeArguments`，用来找「谁被实例化了最多次」。

查看方式：

1. Chrome DevTools → Performance → **Load profile** → 选 `trace.json`；
2. Edge 打开 `edge://tracing` 导入（同样的 Trace Event 格式）；
3. 或上传 [Perfetto](https://ui.perfetto.dev)。

看什么：按 `checkSourceFile` 总耗时排序找最慢文件；展开 `checkExpression` 找具体表达式；在 `types.json` 里按实例化次数/类型参数规模排序找「类型大户」。**边界**：trace 本身有开销、文件很大，只对复现问题的子项目开，不要在全仓 CI 常开。

### 7.6 「类型检查慢」排查清单

| 步骤 | 命令/动作 | 判断 |
| --- | --- | --- |
| 1 量化阶段 | `tsc --extendedDiagnostics` | Check 占比高 → 类型问题；Parse/Bind 高 → 文件/声明太多 |
| 2 看输入 | `tsc --listFilesOnly`、`--explainFiles` | 是否包含 `dist`、测试、生成代码、重复 `@types` |
| 3 看声明 | `--traceResolution`、检查 `types` | 是否加载了不需要的 `@types` 或重复版本 |
| 4 对比 `skipLibCheck` | 开/关各跑一次 | 差值大 → 依赖声明质量/体积问题 |
| 5 定位文件 | `--generateTrace`，按 `checkSourceFile` 排序 | 找 top 10 慢文件 |
| 6 定位类型 | `types.json` 按实例化排序 | 找泛型/条件类型大户 |
| 7 改类型 | 命名、拆联合、interface 化、限制递归 | 改完重跑步骤 1 对比 |
| 8 工程手段 | `incremental`、references、`--checkers`、CI 分片 | 前 7 步无解时再上 |

**实践**：把步骤 1 的输出存进 CI 日志，升级依赖或 TS 版本后对比 `Instantiations` 与 `Check time`，比「感觉变慢了」可靠得多。

---

## 8. TS 7.0 的性能模型

### 8.1 为什么快：原生二进制 + 共享内存并行

**结论**：官方口径是端到端 **8~12x**，不提供「原生 / 并行」的官方拆分；社区常见的量级归因是 Go 原生二进制约 3~4x、共享内存并行约 2~3x，这只是解释来源，不是官方数字（深入见 [TypeScript 7 原生编译器与迁移](typescript-7-native-and-migration.md) 3.2）；7.0 官方强调的是「同样的类型、同样的错误、同样的 JS 输出，只是更快」。

官方基准（完整构建，TS 6.0 → 7.0）：

| 项目 | TS 6.0 | TS 7.0 | 加速 |
| --- | --- | --- | --- |
| VS Code | 125.7s | 10.6s | 11.9x |
| Sentry | 139.8s | 15.7s | 8.9x |
| Bluesky | 24.3s | 2.8s | 8.7x |
| Playwright | 12.8s | 1.47s | 8.7x |
| TLDraw | 11.2s | 1.46s | 7.7x |

内存（峰值）：

| 项目 | TS 6.0 | TS 7.0 | 变化 |
| --- | --- | --- | --- |
| VS Code | 5.2GB | 4.2GB | -18% |
| Sentry | 4.9GB | 4.6GB | -6% |
| Bluesky | 1.8GB | 1.3GB | -26% |
| Playwright | 1.0GB | 0.9GB | -11% |
| TLDraw | 0.6GB | 0.5GB | -15% |

**边界**：这些是「大型 TS 代码库、全量构建」的口径；独立测试在类型极重的库上落在 3.9x~7.3x；I/O 受限的 CI 里，端到端提升还会被安装、测试、打包等环节摊薄（二手观测，口径不一）。**编译器不是流水线里唯一的瓶颈**，引用数字必须带项目与口径。

### 8.2 并行相关的三个开关

| 开关 | 默认 | 作用 | 何时调 |
| --- | --- | --- | --- |
| `--checkers <n>` | **4** | 类型检查 worker 数 | 大项目 + 多核可调大（VS Code 上 8 个到 16.7x）；小项目无收益 |
| `--builders <n>` | 未单列 | `--build` 时并行构建的引用工程数 | monorepo 拓扑宽时调大；与 checkers 相乘 |
| `--singleThreaded` | 关闭 | 关闭所有并行 | 基准测试、定位并行相关差异、受限容器 |

```bash
tsc -p . --checkers 8
tsc -b --builders 4 --checkers 4
tsc -p . --singleThreaded          # 复现/对比 6.0 行为
```

### 8.3 调参与可复现性

**结论**：默认 4 已经覆盖多数机器；调大只在「大工程 + 物理核足够 + 内存足够」时有效，且**CI 必须固定数值**，否则基线、缓存与诊断顺序都会漂移。

- `--checkers` 超过物理核数收益递减，内存近似随 worker 线性增长；
- 并行分片后，**诊断的输出顺序**不保证与单线程一致（错误集合应一致）；7.0 用 `stableTypeOrdering`（恒为 true、不可关）固定类型编号，保证 emit/`.d.ts` 可复现；
- CI 与本地用同一个 `--checkers` 值，否则「本地过、CI 挂」的排查会被顺序差异干扰；
- 怀疑并行引入的不确定性时，用 `--singleThreaded` 跑一遍对照。

**边界**：`--checkers`/`--builders` 是 7.0 新增选项，升级后先 A/B：同一 commit 分别跑默认与调参值，记录 `Total time` 与峰值内存，再决定是否写进脚本。

### 8.4 什么时候不该追 7.0 的加速

- 项目只有几十个文件：启动与 I/O 占大头，8x 在绝对值上是「0.8s → 0.2s」，体验收益有限；
- 工具链依赖 compiler API（Vue/Svelte/Angular 模板检查、部分 lint 插件、ts-loader、自定义 transformer）：7.0 不提供 API，需要 6.0 并存（见第 9 节）；
- CI 瓶颈在安装、测试、打包而非 `tsc`：先量端到端，再决定是否值得迁移。

---

## 9. 从 5.9/6.0 迁移到 7.0 的配置清单

### 9.1 三段式升级路径

**结论**：官方推荐「**先升 6.0 清警告 → 修默认值与弃用项 → 再升 7.0**」；不要在 5.9 上直接跳 7.0，否则默认值变化与硬错误会混在一起，无法定位。

| 阶段 | 动作 | 通过标准 |
| --- | --- | --- |
| 0 基线 | 固定 Node/pnpm 版本，记录 `tsc --extendedDiagnostics` 与构建耗时 | 有可对比数字 |
| 1 升 6.0 | `npm i -D typescript@6`，全量 `tsc -p . --noEmit`，清掉所有 deprecation 警告 | 0 warning、0 error |
| 2 修默认值 | `types`、`rootDir`、`module`/`moduleResolution`、`baseUrl`、`target: es5`、`esModuleInterop: false`、`alwaysStrict: false` | 产物目录不变、声明入口正确、编辑器无红 |
| 3 升 7.0 | `npm i -D typescript@7`，`npx tsc --version` 确认 7.0.2，跑 `tsc -b --checkers 4` | CI 绿，耗时/内存与基线对比 |
| 4 生态并存 | 需要 API 的工具按 6.3 的并存方案装 `@typescript/typescript6`（`tsc6`，入口见 9.4） | 工具链可用，CLI 检查走 7.0 |

### 9.2 6.0 弃用 → 7.0 硬错误的配置项

| 5.x 写法 | 7.0 结果 | 替代 |
| --- | --- | --- |
| `"target": "es5"` | 硬错误 | `es2015` 及以上（现代项目用 `es2022`+） |
| `downlevelIteration` | 硬错误 | 删除，靠 target ≥ es2015 |
| `"moduleResolution": "node"` / `"node10"` / `"classic"` | 硬错误 | `bundler`（打包器）或 `nodenext`（Node） |
| `"module": "amd"` / `"umd"` / `"systemjs"` / `"none"` | 硬错误 | `esnext` / `preserve` / `nodenext` |
| `baseUrl` | 硬错误 | `paths` 相对 tsconfig 写 |
| `"esModuleInterop": false` | 硬错误 | 删除（恒 true） |
| `"allowSyntheticDefaultImports": false` | 硬错误 | 删除 |
| `"alwaysStrict": false` | 硬错误 | 删除 |
| `module Foo {}` 命名空间写法 | 硬错误 | `namespace Foo {}` |
| `import ... assert { type: "json" }` | 硬错误 | `with { type: "json" }` |
| `outFile` | 6.0 弃用（TS5101），7.0 移除（TS5102） | 交给打包器 |
| 有 tsconfig 时 `tsc src/a.ts` | 硬错误 | `tsc --ignoreConfig src/a.ts` |

### 9.3 默认值引发的三处静默变化

1. **`types: []`**：`process`、`Buffer`、`describe`、`expect` 全部消失。修法：主配置 `types: ["node"]`，测试配置追加测试框架类型。
2. **`rootDir` 默认配置目录**：`outDir: "dist"` + `include: ["src"]` 会产出 `dist/src/index.js`。修法：显式 `"rootDir": "src"`；库的 `package.json` `types` 路径同步检查。
3. **`noUncheckedSideEffectImports: true`**：`import "./global.css"`、`import "some-lib/styles.css"` 这类无法解析到类型声明的副作用导入会报「找不到模块」。修法：补 `*.css` 的模块声明，或确认该导入确实需要类型。

### 9.4 `--ignoreConfig` 与 API 并存

- `--ignoreConfig`：7.0 在有 tsconfig 的目录里直接传文件会报错（防止命令行参数与项目配置打架）；确实要单文件转译时显式加 `--ignoreConfig`：
  ```bash
  tsc --ignoreConfig --noEmit src/scratch.ts
  ```
- **`tsc6` / API 并存**：CLI 用 7、需要 compiler API 的工具用 6 的安装与混合配置，见 [TypeScript 7 原生编译器与迁移](typescript-7-native-and-migration.md) 6.3；本文不重复第二套配方。

### 9.5 生态限制（点到为止）

7.0 不提供公开 compiler API（计划在 7.1），以下工具在过渡期仍需 6.0：

| 生态 | 影响 |
| --- | --- |
| typescript-eslint | 依赖 TS API 做类型感知规则，版本需支持 7 或走 6.0 并存 |
| ts-loader / fork-ts-checker | 深度依赖 compiler API，升级前确认版本 |
| Vue / Svelte / Angular | 模板类型检查（`vue-tsc`、`svelte-check`、Angular 编译器）依赖 API |
| 自定义 transformer / ts-morph 类工具 | 无 API 即不可用 |

**边界**：这些不是「7.0 不能用」的理由，而是「升级要分 CLI 与 API 两条线」的理由；具体版本矩阵与替代方案见 [TypeScript 7 原生编译器与迁移](typescript-7-native-and-migration.md)。

---

## 10. 边界与代价

### 10.1 每种手段都有反作用

| 手段 | 收益 | 代价 | 什么时候不该用 |
| --- | --- | --- | --- |
| `skipLibCheck` | 显著缩短检查时间 | 掩盖依赖声明问题；库发布可能发出坏 `.d.ts` | 库发布检查、依赖声明质量存疑时 |
| 一次开满 `strict` | 一次性获得最强保护 | 存量项目迁移量巨大，团队会集体 `any` 化 | 大存量仓库应先按目录/规则渐进 |
| project references | 构建有序、增量精确、跨包跳转 | 每个包都要 composite 与正确 rootDir/outDir；拓扑复杂度上升 | 两三个包的小仓库 |
| `incremental` | 二次编译快 | 缓存失效/损坏时出现陈旧诊断 | CI 每次全新容器且不缓存 `.tsbuildinfo` |
| `types: []` | 全局环境干净、启动快 | 需要显式维护类型依赖，漏一个就报错 | 依赖大量隐式全局的老项目（先 `["*"]` 过渡） |
| 转译器只转译 | 构建快 | 类型正确性完全依赖另一条命令 | 没有 CI 类型检查的项目 |
| `--checkers` 调大 | 大项目全量快 | 内存线性上升；小项目无收益 | 容器 CPU/内存受限 |

### 10.2 增量缓存的失效场景

`.tsbuildinfo` 与任务缓存都不是「永远正确」，以下变化必须让缓存失效：

- **配置变更**：`tsconfig` 任意字段、`extends` 链上的 base 文件；
- **依赖变更**：lockfile 变化、`@types` 升级、引用的包重新发布 `.d.ts`；
- **编译输入变更**：源码内容、生成代码、`paths` 指向的文件；
- **TS 版本变更**：内部缓存格式与语义都可能变；
- **环境变更**：Node 版本、`NODE_OPTIONS`、平台路径大小写；
- **符号链接/挂载**：pnpm store 移动、Docker 卷重建后 inode 变化。

**实践**：CI 的缓存 key 至少包含 lockfile 哈希 + `tsconfig` 哈希 + TS 版本；出现「本地对、CI 错」或「改了没反应」时，第一步是 `rm -rf node_modules/.cache` 与所有 `.tsbuildinfo` 后重跑。

### 10.3 类型检查与运行时行为不一致

类型系统在编译期被完全擦除，以下情况类型检查给不了保证：

- `JSON.parse` 的结果被 `as` 成接口，字段缺失运行时才炸；
- 外部 API/环境变量/`localStorage` 的值没有校验；
- `as`、非空断言、`@ts-expect-error` 都是「向编译器承诺」，承诺错了它不知道；
- 跨包 `.d.ts` 与运行时实现不同步（发布时漏构建、版本错配）。

**结论**：类型检查保证的是「代码内部一致」，不是「输入合法」。边界处的运行时校验（zod、valibot、手写 guard）与类型检查是互补关系，见 [运行时边界与校验](runtime-boundary-and-validation.md)。

---

## 11. 高频追问集

**Q1：tsc 和 Babel 的区别？**
期望答案：`tsc` 是「全程序编译器」——scanner/parser/binder/checker/emitter 五段，能跨文件做类型检查、`const enum` 内联、namespace 合并、生成 `.d.ts`；Babel 是「单文件 AST 转换器」，只擦类型与转语法，不做类型检查，也没有 `Program` 概念。所以 Babel 快但不可信，CI 仍需 `tsc --noEmit`。

**Q2：为什么需要 isolatedModules？**
期望答案：单文件转译器看不到别的文件，无法判断一个 import 是类型还是值。`isolatedModules` 把「必须跨文件信息才能正确擦除」的写法变成错误（类型重导出要 `export type`、禁 ambient `const enum`、禁全局 script 里的 namespace），保证逐文件转译安全。`verbatimModuleSyntax` 是更强的替代：不猜，只擦 `import type`。

**Q3：skipLibCheck 安全吗？**
期望答案：对应用通常安全，对库发布不安全。它跳过所有 `.d.ts` 的检查，能显著提速，但会掩盖依赖声明错误与全局冲突，还可能让你发出消费者无法用的声明。应用开、库的发布 CI 关，是常见折中。

**Q4：为什么 6.0 把 `types` 默认改成 `[]`？**
期望答案：5.x 会把所有可见 `@types/*` 自动塞进全局，造成启动慢、全局污染、同名声明冲突。改成 `[]` 后，全局类型必须显式声明（`types: ["node"]`），既快又可控；`["*"]` 可临时恢复旧行为。

**Q5：project references 解决什么问题？**
期望答案：解决「多包仓库的构建顺序、增量边界、跨包类型跳转」。被引用工程先产 `.d.ts`，引用方消费声明而非源码；`tsc -b` 按拓扑序构建并用 `.tsbuildinfo` 判断 up-to-date。它不是路径别名，`paths` 管解析、references 管构建图。

**Q6：类型检查慢，怎么排查？**
期望答案：先 `--extendedDiagnostics` 分阶段（Check 高还是 Parse/Bind 高），再 `--listFilesOnly`/`--explainFiles` 看输入是否失控，`--traceResolution` 看 `@types`，然后 `--generateTrace` 定位慢文件与实例化大户；最后才用 incremental/references/`--checkers` 这类工程手段。

**Q7：`--generateTrace` 看什么？**
期望答案：产出 `trace.json`（Chrome Trace Event）与 `types.json`（类型 id、symbolName、typeArguments）。在 Chrome DevTools Performance 的 Load profile、Edge `edge://tracing` 或 Perfetto 里按 `checkSourceFile`/`checkExpression`/`instantiateType` 的耗时找热点；`types.json` 找被反复实例化的泛型。开销大，只对问题子项目开。

**Q8：TS 7 为什么快，8~12x 可信吗？**
期望答案：官方只给端到端 8~12x，不提供「原生 / 并行」的官方拆分；社区量级归因是 Go 原生约 3~4x、共享内存并行约 2~3x（非官方数字，见 [TypeScript 7 原生编译器与迁移](typescript-7-native-and-migration.md) 3.2）。官方基准 VS Code 11.9x、Sentry 8.9x，内存降 6%~26%；但这是大型代码库全量构建口径，类型极重的库独立测试约 3.9x~7.3x，I/O 受限 CI 的端到端提升会被其他环节摊薄。引用必须带项目与口径。

**Q9：为什么生产构建用 esbuild/SWC 转译 + `tsc --noEmit`，而不是 ts-loader？**
期望答案：转译是逐文件、可并行、不需要类型信息的工作，Rust/Go 实现快一个数量级；类型检查是全程序工作，塞进构建会阻塞且难缓存。拆开后打包与检查可并行，失败原因也清晰。代价是要用 `isolatedModules`/`verbatimModuleSyntax` 约束「只有 tsc 能处理」的语法。

**Q10：`--checkers` 设多大？CI 为什么要固定？**
期望答案：默认 4；调到物理核数附近为止，再大收益递减且内存线性上升。并行会让诊断输出顺序不稳定（集合一致），CI 固定数值才能让基线、缓存和对比可信；7.0 的 `stableTypeOrdering` 保证类型编号与 emit 可复现，但顺序策略仍建议固定。

**Q11：`noUncheckedIndexedAccess` 和 `exactOptionalPropertyTypes` 要不要开？**
期望答案：新项目建议开 `noUncheckedIndexedAccess`（索引访问显式处理 `undefined`），它是 strict 之外性价比最高的一项；`exactOptionalPropertyTypes` 更严格但常与第三方类型冲突，适合类型质量高的代码库或新包，存量项目谨慎。两者都不在 `strict` 内，需要单独开。

**Q12：升级 7.0 前必须改哪些配置？**
期望答案：先在 6.0 清完弃用警告；再修 `types`（显式列包）、`rootDir`（显式 `src`）、`module`/`moduleResolution`（`esnext`+`bundler` 或 `nodenext`）、`baseUrl`（迁到 `paths`）、`target: es5`、`esModuleInterop/alwaysStrict: false`；然后升 7.0。依赖 API 的工具用 `@typescript/typescript6` 并存，单文件编译加 `--ignoreConfig`。

---

## 12. 参考资料

- 官方配置与工程：
  - [TSConfig Reference](https://www.typescriptlang.org/tsconfig/)（全部选项、默认值、Released 版本）
  - [Project References](https://www.typescriptlang.org/docs/handbook/project-references.html)（`composite`、`references`、`--build`）
  - [tsc CLI Options](https://www.typescriptlang.org/docs/handbook/compiler-options.html)（`--showConfig`、`--generateTrace`、`--extendedDiagnostics`）
  - [TypeScript 3.4 Release Notes](https://www.typescriptlang.org/docs/handbook/release-notes/typescript-3-4.html)（`incremental`、`tsBuildInfoFile`）
  - [TypeScript 5.0 Release Notes](https://www.typescriptlang.org/docs/handbook/release-notes/typescript-5-0.html)（`verbatimModuleSyntax`、`moduleResolution: bundler`、多配置 `extends`）
  - [TypeScript 5.4 Release Notes](https://www.typescriptlang.org/docs/handbook/release-notes/typescript-5-4.html)（`--noCheck`、`module: preserve`）
  - [TypeScript 7.0 Announcement](https://devblogs.microsoft.com/typescript/announcing-typescript-7-0/)（原生编译器、8~12x、`--checkers`）
- 性能：
  - [TypeScript Wiki: Performance](https://github.com/microsoft/TypeScript/wiki/Performance)（`--diagnostics`、`--generateTrace`、类型性能建议）
  - [Using the Compiler API](https://github.com/microsoft/TypeScript/wiki/Using-the-Compiler-API)（`Program`、`TypeChecker`、`SourceFile`）
- 转译器与检查工具：
  - [Babel: @babel/preset-typescript](https://babeljs.io/docs/babel-preset-typescript)
  - [esbuild: TypeScript](https://esbuild.github.io/content-types/#typescript)
  - [SWC: Compilation](https://swc.rs/docs/configuration/compilation)
  - [fork-ts-checker-webpack-plugin](https://github.com/TypeStrong/fork-ts-checker-webpack-plugin)
  - [vite-plugin-checker](https://github.com/fi3ework/vite-plugin-checker)
  - [typescript-eslint: Typed Linting](https://typescript-eslint.io/getting-started/typed-linting/)
- 缓存与 monorepo：
  - [Turborepo: Running Tasks](https://turborepo.com/docs/crafting-your-repository/running-tasks)
  - [Nx: Cache Task Results](https://nx.dev/features/cache-task-results)
- 兄弟专题：[模块、声明与发布](modules-declarations-and-publishing.md)、[TypeScript 7 原生编译器与迁移](typescript-7-native-and-migration.md)、[条件、映射与模板字面量类型](conditional-mapped-and-template-types.md)、[运行时边界与校验](runtime-boundary-and-validation.md)

---

## 附：一页速记

1. tsconfig 三层：输入（`files`/`include`/`exclude`）、语义（`compilerOptions`）、工程关系（`references`/`extends`）。`exclude` 只减 `include`，挡不住 import。
2. `extends` 是浅合并：`compilerOptions` 逐 key 覆盖，`files`/`include`/`exclude` 整体替换，`references` 不继承；相对路径相对声明文件解析。
3. `strict` = 8 个经典子开关（`noImplicitAny`、`strictNullChecks`、`strictFunctionTypes`、`strictBindCallApply`、`strictPropertyInitialization`、`noImplicitThis`、`alwaysStrict`、`useUnknownInCatchVariables`）+ 5.6 起并入的 `strictBuiltinIteratorReturn`，共 9 项；6.0 起默认 true。
4. 6.0/7.0 默认变化：`strict=true`、`module=esnext`、`target=es2025`、`types=[]`、`rootDir=配置目录`、`noUncheckedSideEffectImports=true`；7.0 的 `stableTypeOrdering` 恒 true。
5. 管线：scanner → parser（语法诊断）→ binder（Symbol）→ checker（Type + 类型诊断）→ emitter；`Program` 是容器，`TypeChecker` 是查询接口。
6. 类型检查只发生在 checker；`noEmit` 不跳过检查，`--noCheck` 才跳过；`declaration` 必须检查。
7. Babel/SWC/esbuild 都是单文件转译、不检查；`isolatedModules` 为它们上保险，`verbatimModuleSyntax` 是更强约束。
8. 生产常态：esbuild/SWC 转译 + `tsc --noEmit`（或 `tsc -b`）；库另需 `tsc --emitDeclarationOnly`。
9. 检查落点：编辑器求快、CI 求全、构建期不重复全量；`fork-ts-checker`/`vite-plugin-checker` 只改善反馈速度；类型感知 lint 查 `tsc` 查不出的问题。
10. 增量：`incremental` + `.tsbuildinfo`；references = `composite` + 拓扑 `tsc -b`；缓存失效看配置、依赖、TS 版本、环境。
11. 类型性能三因子：输入规模 × 实例化量 ÷ 并行度；`--extendedDiagnostics` 分阶段，`--generateTrace` 定位文件与类型，`types` 收敛 + `skipLibCheck` 是低成本大招。
12. TS 7：官方端到端 8~12x（不提供原生/并行拆分），内存降 6%~26%；`--checkers` 默认 4、`--builders`、`--singleThreaded`；CI 固定并行参数。
13. 迁移顺序：5.9 → 6.0 清警告 → 修默认值（`types`/`rootDir`/`moduleResolution`/`baseUrl`/`target: es5`）→ 7.0；API 工具用 `@typescript/typescript6`（`tsc6`）并存，单文件编译加 `--ignoreConfig`。
14. 一句话：**tsc 管正确性，转译器管速度，缓存管重复劳动；三者分离、各自可度量，就是这套工程体系的全貌。**

> 与构建工具（Turbopack/SWC/Vite）的分工关系见 [Next.js 构建体系](../nextjs/turbopack-and-build.md)：框架构建负责模块图与产物，TypeScript 的类型检查永远是另一条独立管线。

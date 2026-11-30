# Vite 工程化：插件架构、HMR/HDR 与部署适配

> 一句话概括：Remix v2 的工程化主线是一次编译器换代——自研 esbuild Classic Compiler 退场、Vite 插件上位（v2.7.0 起稳定），从此 dev 期是「一个 Vite dev server + `ssrLoadModule` 双模块图」，build 期是「Rollup 双构建出 `build/client` + `build/server`」，HMR/HDR 让改 loader 不再整页刷新，部署则靠 adapter 把标准 Request→Response 桥接到 Node、边缘与静态托管三种形态。读完后你应能说清插件配置面、HMR/HDR 的边界、产物的裁剪逻辑，以及 v2→React Router 7 在工程层的迁移要点。

预计阅读时间：大约 95 分钟

所属主题：[Remix 常见面试题总结](summary.md)

本文以 Remix v2（最终维护版线 2.17.5）为 API 基线：Remix v2 已于 2026-06-17 随 React Router v8 发布宣布 EOL，其框架特性已合并进 React Router 7+ Framework Mode（v7 2024-11-22 发布；v8 2026-06-17 发布）；Remix 3 是不基于 React 的全新框架，3.0.0 stable 已于 2026-10-01（Remix Jam 2026 于 10-02 举行）前夜发布（官方渠道 Newsletter，博客无单独 GA 文），涉及处单独注明。源码锚点用 `包名/路径#导出名` 形式，v2 源码对照 GitHub remix-run/remix tag `remix@2.17.5`（本文核心：`@remix-run/dev` 的 `packages/remix-dev/vite/plugin.ts#remixVitePlugin`），关键处注明 RR7/8 对应写法（`@remix-run/dev` → `@react-router/dev`、`remix vite:dev` → `react-router dev`、`react-router typegen`）。注意：Remix v2 自 v2.4.0 引入 Client Data APIs（`clientLoader`/`clientAction`/`HydrateFallback`），SPA Mode 于 v2.5.0 unstable、v2.7.0 转正。总结文档给结论，本文给机制与证据：每个机制按「结论 → 机制 → 边界/代价 → 实践/追问」展开。

---

## 0. 阅读路线

| 读者 | 建议阅读 | 关注点 |
| --- | --- | --- |
| 初级（1 年内） | 1.2、2.1、3.1~3.2、4.2、8.1 | `vite.config.ts` 长什么样、dev/build 各产出什么、HMR 为什么保留状态、测试怎么搭 |
| 中级（1~3 年） | 全部，重点 1.3、2.2、3.3、4.1、5.1~5.2、6.1~6.3、7 | 插件配置面与 preset、虚拟模块、HDR 机制、adapter 桥接、split route modules、typegen |
| 高级（3 年+） | 2.2~2.3、3.3（源码注记）、4.3~4.4、6.2~6.4、8.3、9 | 虚拟模块与 HMR 事件链路、server 依赖外置、chunk 裁剪决策、环境变量泄漏排查 |
| 选型/架构 | 1.1、5.2~5.4、6.4、9 | 部署形态选型、Docker 化要点、v2→RR7 迁移步骤与风险、classic→Vite 的因果 |

目录：

1. 编译器演进：从 Classic Compiler 到 Vite 插件
2. Dev 期：一个 Vite dev server 与双模块图
3. HMR 与 HDR：状态保留与数据热更新
4. Build 期：Rollup 双构建与产物结构
5. 部署适配：adapter 桥接与三种部署形态
6. 代码分割与性能：chunk 怎么切、依赖怎么预构建
7. 类型生成与类型安全：从 `typeof loader` 到 typegen
8. 测试与工程配套：stub、ESLint、环境变量边界
9. 高频追问集
10. 参考资料
- 附：一页速记

---

## 1. 编译器演进：从 Classic Compiler 到 Vite 插件

### 1.1 时间线：Vite 怎样一步步成为唯一编译器

**结论**：Remix v2 同时存在两套编译方案——自研 esbuild 体系的 **Classic Remix Compiler**（`remix build`/`remix dev` + `remix.config.js`）与 **Remix Vite**（`vitePlugin` 插件 + `remix vite:build`/`remix vite:dev`）。Vite 支持于 v2.2.0 以 unstable 形态引入、**v2.7.0（2024-02-20）转正**；classic 编译器此后不再获得新能力（v2 后期的多数 flag 与特性是 Vite-only），React Router 7 起 Vite 成为唯一编译器。

| 时间 | 版本/事件 | 证据 |
| --- | --- | --- |
| v2.2.0 | Unstable Vite support for Node-based Remix apps（#7590）：`remix build` 👉 `vite build && vite build --ssr`、`remix dev` 👉 `vite dev`；「Other runtimes (e.g. Deno, Cloudflare) not yet supported」 | `packages/remix-dev/CHANGELOG.md` |
| v2.2.0 前后 | 官方博客《Remix ♥ Vite》宣布 unstable 支持（changelog 中「initial unstable release of Remix Vite」即指向此文） | remix.run/blog |
| v2.6.0 | Unstable Vite Plugin updates：为转正铺路，在 unstable 期引入若干 breaking change | 同上 |
| **v2.7.0（2024-02-20）** | 「support for Vite is now stable in Remix 2.7.0」；同批转正的还有 **SPA Mode**（`unstable_ssr → ssr`）、**Server Bundles**、`basename` 与 **Cloudflare preset**（「Stabilize the Remix Vite plugin, Cloudflare preset, and all related types by removing all `unstable_`/`Unstable_` prefixes」，#8713） | 同上 + GitHub release |
| v2.9~v2.15 | 新特性基本只落在 Vite 插件：`v3_singleFetch`、`v3_lazyRouteDiscovery`、`v3_routeConfig` 等关键 future flag 均「requires the Vite plugin」 | v2 future flags 文档 |
| RR7（2024-11-22） | `@remix-run/dev` → `@react-router/dev`，framework mode 只有 Vite 一条编译管线 | reactrouter.com |

**classic 编译器的「废弃」是怎么发生的（已核实的口径）**：v2 的 changelog 与文档中**没有**某一条「Deprecated Classic Compiler」的版本条目——它是一次过程性退场，体现在三个信号上：

1. 文档口径：Vite 指南原文「we now support Vite as an alternative compiler. In the future, Vite will become the default compiler for Remix」，且「Moving forwards, documentation will assume usage of Remix Vite unless otherwise stated」；
2. 能力断供：`v3_singleFetch`、`v3_routeConfig` 等 flag 在文档中明确标注「This flag requires the Vite plugin」，官方原话警告 Vite-only 特性「will render the existing Remix compiler unable to compile your app」——用了 Vite-only 能力，classic 编译器就编不了你的应用；
3. 换代完成：RR7 的 `@react-router/dev` 不再提供 classic 编译器（esbuild 管线整体移除，v2 时代 changelog 中的措辞也变为「the `esbuild` compiler」以与 Vite 对举）。

> 核实注记：**「classic 编译器在哪一个小版本被标记 deprecated」无法精确核实**——`packages/remix-dev/CHANGELOG.md`（截至 2.17.5）与根 CHANGELOG 的可见部分均无该条目。面试中安全的说法是「v2.7 起 Vite 稳定并成为推荐，classic 编译器此后停止演进、RR7 移除」，不要报一个具体的废弃小版本号。

**边界与代价**：classic 编译器不是「坏的」，它的问题在 1.4 节展开；但停在 classic 意味着拿不到 single fetch、routes.ts、HDR 的 Vite 实现，且 RR7 迁移时编译层要整个换掉——v2 内先迁 Vite 是官方迁移路径的第一步（见 9 章 Q2）。

### 1.2 `vite.config.ts` 与 `remix()` 插件配置面

**结论**：Vite 化之后，`remix.config.js` 的职责整体并入 `vite.config.ts` 中 `vitePlugin as remix` 的插件参数——路由约定、future flags、构建目录都从这里走；Vite 自身的配置（`server`/`build`/`resolve`）与 Remix 配置在同一个文件里天然共存。

```ts
// vite.config.ts —— Remix v2 Vite 模式的最小完整配置
import { vitePlugin as remix } from "@remix-run/dev";
import { installGlobals } from "@remix-run/node";
import { viteTsConfigPaths } from "vite-tsconfig-paths";
import { defineConfig } from "vite";

installGlobals(); // 给 Node 运行时补 Web 标准 fetch API 全局量（Node 20+ 起官方迁移指引已允许移除）

export default defineConfig({
  server: { port: 3000 },        // Vite 默认端口与 remix-serve 不同，官方示例统一到 3000
  build: { target: "es2022" },
  plugins: [
    remix({
      buildDirectory: "build",
      future: {
        v3_fetcherPersist: true,
        v3_relativeSplatPath: true,
        v3_throwAbortReason: true,
        v3_lazyRouteDiscovery: true,
        v3_singleFetch: true,     // 需要 Future 接口类型增强
        v3_routeConfig: true,     // 启用 app/routes.ts（v2.15.0 转正）
        unstable_optimizeDeps: true, // 依赖预构建（见 6.3）
      },
      ignoredRouteFiles: ["**/*.css"],
      serverBuildFile: "index.js",
    }),
    viteTsConfigPaths(),
  ],
});
```

插件参数（`packages/remix-dev/vite/plugin.ts#VitePluginConfig`，官方 vite-config 文档核实）：

| 选项 | 类型/默认 | 作用 |
| --- | --- | --- |
| `appDirectory` | 默认 `"app"` | 应用目录路径（相对项目根） |
| `basename` | 可选 | 路由 basename，透传给 React Router（资源路径不管这个，走 Vite 的 `base`） |
| `buildDirectory` | 默认 `"build"` | 构建目录；取代 classic 的 `assetsBuildDirectory` + `serverBuildDirectory` 两个配置 |
| `buildEnd` | 函数 | 整个 Remix 构建完成后的回调（RR7 中签名带 `buildManifest`/`reactRouterConfig`/`viteConfig`） |
| `future` | 对象 | future flags 开关（见 1.1 与 6 章） |
| `ignoredRouteFiles` | minimatch globs | 读取 `app/routes` 时忽略的文件（同目录样式/测试文件） |
| `routes` | `(defineRoutes) => …` | 在文件系统约定之外追加自定义路由（异步函数需先做异步工作再进 `defineRoutes` 回调，嵌套靠调用栈） |
| `manifest` | 默认 `false` | 是否把 `.remix/manifest.json` 写入构建目录（路由/资源映射；启用 `serverBundles` 时包含 route→bundle 映射，建议开启） |
| `presets` | 数组 | preset 集成机制（见 1.3） |
| `serverBuildFile` | 默认 `"index.js"` | server 产物入口文件名；取代 classic 的 `serverBuildPath` |
| `serverBundles` | 函数 | 按路由分支给 server bundle 分组（见 4.3） |
| `serverModuleFormat` | `"cjs" \| "esm"`，默认 `"esm"` | server 构建输出格式 |

classic → Vite 的配置映射（官方迁移指南核实）：

| classic（`remix.config.js`） | Vite 时代去向 |
| --- | --- |
| `assetsBuildDirectory` + `serverBuildDirectory` | `buildDirectory`（一个目录，下面分 `client/`、`server/`） |
| `serverBuildPath` | `serverBuildFile`（server 目录内） |
| `publicPath`（默认 `/build/`） | Vite 的 `base` 选项（默认 `/`） |
| `serverDependenciesToBundle` | Vite 的 `ssr.noExternal`（见 4.4） |
| `tailwind`/`postcss` 开关 | 直接用 PostCSS 配置文件（Vite 生态原生） |
| classic `remix dev` 的 dev server（`unstable_dev`） | `remix vite:dev` 内建的极简 dev server（见 2.1） |

**边界与代价**：插件只负责「Remix 语义」，与打包相关的决策（压缩、target、分包策略）交给 Vite/Rollup——这是简化，也是新的坑位来源：很多 classic 时代的「Remix 配置」变成 Vite 配置后，报错也变成 Vite 风格的，排查入口从 `remix.config.js` 换到了 `vite.config.ts` 与 Vite 生态。

**实践/追问**：`vitePlugin` 是包的导出名，源码本体是 `packages/remix-dev/vite/plugin.ts#remixVitePlugin`（2.17.5 的 `@remix-run/dev` 同时导出 `cloudflareDevProxyVitePlugin`、`Preset`/`VitePluginConfig`/`ServerBundlesFunction` 等类型）。RR7/8 对应：插件名变 `reactRouter`（`@react-router/dev`），Remix 专属参数拆成 `react-router.config.ts` 顶层配置项（如 `ssr`、`splitRouteModules`、`routeDiscovery`、`prerender`），`future` 里只剩真正的 flag。

### 1.3 preset 机制：把平台集成的配置决策权交给包

**结论**：preset 是 Remix Vite 插件的官方集成点——一个 preset 只能做两件事：**代为填充插件配置**与**校验最终配置**，本质是把「平台该怎么配 Remix」封装成可发布的 npm 包。

**机制**（v2 docs Presets 指南 + 源码类型核实）：

```ts
// Preset 类型（@remix-run/dev，源码 packages/remix-dev/vite/plugin.ts#Preset）
type Preset = {
  name: string;
  remixConfig?: (args: { remixUserConfig: VitePluginConfig }) => RemixConfigPreset | Promise<RemixConfigPreset>;
  remixConfigResolved?: (args: { remixConfig: ResolvedVitePluginConfig }) => void | Promise<void>;
};
```

- 合并顺序：按 presets 数组顺序合并；**用户直接传给插件 configs 最后合并**——用户配置永远压过 preset；
- `remixConfigResolved` 用于「被覆盖即报错」的强校验（如断言自己的 `serverBundles` 没被别人替换）；
- 官方用例：preset 内置 `serverBundles` 分组策略（按 `_authenticated` 路由段拆分）。

```ts
// 使用 preset
import { vitePlugin as remix } from "@remix-run/dev";
import { myCoolPreset } from "remix-preset-cool";

export default defineConfig({
  plugins: [remix({ presets: [myCoolPreset()] })],
});
```

**已核实的修正（Cloudflare preset）**：v2.7.0 changelog 原文确有「Stabilize the Remix Vite plugin, **Cloudflare preset**, and all related types」（#8713），但对照 2.17.5 的实际导出面（`@remix-run/dev/dist/index.d.ts`、`@remix-run/cloudflare/dist/`），**不存在独立的 `cloudflarePreset` 值导出**——`@remix-run/dev` 导出的是 `Preset` 类型与 `cloudflareDevProxyVitePlugin`，`@remix-run/cloudflare` 只有运行时 API（session storage、`createRequestHandler` 再导出等）。工程上的 Cloudflare 集成形态是 dev proxy 插件 + 运行时 adapter（见 2.4 与 5.3），不要在面试里说「`remix({ presets: [cloudflarePreset()] })`」这句 v2 代码。

**版本归属**：RR7/8 把 presets 机制保留为 `react-router.config.ts` 的顶层 `presets` 选项，类型从 `@react-router/dev/config` 导入（`Preset`/`Config`/`ServerBundlesFunction`），钩子相应改名 `reactRouterConfig`/`reactRouterConfigResolved`；官方明确 presets 仅 Framework Mode 可用（Data/Declarative 模式不支持），首方平台集成走 templates + preset 组合。

**边界与代价**：preset 能改的只是 Remix 插件自身的配置面，改不了 Vite 配置本体——需要动 Vite 行为的平台集成只能以「Vite 插件」形态存在（`cloudflareDevProxyVitePlugin` 就是这么干的）。

### 1.4 为什么 classic compiler 被 Vite 替代（追问素材）

**结论**：替代的根因是**双工具链的维护成本**与**生态兼容**——esbuild 只做转译不做 dev server，Remix 被迫自研 dev server、CSS 管线、依赖处理，每一项都在追赶 Vite 生态的现成答案。

| 维度 | Classic Compiler（esbuild） | Remix Vite |
| --- | --- | --- |
| dev server | 自研 `remix dev`（v1.12.0 起的 `unstable_dev` 体系，管理应用服务器子进程） | Vite dev server 原生，HMR/预构建/静态服务全是 Vite 现成能力 |
| CSS | 自研 CSS bundling + `@remix-run/css-bundle`（Vite 模式下该包 `cssBundleHref` 恒为 `undefined`，迁移清单要求卸载） | side-effect import CSS、CSS Modules、PostCSS、Tailwind 均走 Vite 生态 |
| 依赖处理 | `serverDependenciesToBundle` 手工指定哪些包必须打进 server bundle（CJS/ESM 互操作黑洞） | Vite `ssr.external`/`ssr.noExternal` 语义 + 依赖预构建（6.3） |
| 插件生态 | 无 | MDX、vanilla-extract 等 Vite 插件直接可用（注意 MDX 插件必须放在 `remix()` 之前） |
| 维护面 | esbuild 转译 + 自研 dev server + 自研 CSS + HMR 补丁，四条线并行 | 一条 Vite 插件线（RR7 合并后只有它） |

官方后来的复盘印证了这个判断：合并 Remix 与 React Router 的公告（2024-05）把「Vite 优先」作为既定方向，RR7 起 `@remix-run/dev` 的 Vite 插件代码几乎原样搬入 `@react-router/dev`。版本演进与合并动机的完整叙述见 [Remix 哲学与版本演进](philosophy-and-evolution.md)。

**边界与代价**：换 Vite 不是免费的——classic 项目的迁移是一次真实的工程投资（配置搬家、`remix.env.d.ts` 清理、`<LiveReload/>` 移除、CSS `?url` 语法、MDX/样式管线重接），v2 时代它常被称为「最大的单笔工程改造」；但这条路的终点是 RR7 的默认形态，早迁早收益。

---

## 2. Dev 期：一个 Vite dev server 与双模块图

### 2.1 dev 架构：`remix vite:dev` 内建的极简 dev server

**结论**：Vite 模式下不再需要「`remix dev -c` 启动应用服务器」的两进程模型——**`remix vite:dev` 直接就是 Vite dev server**，文档请求由它承接：客户端模块走 Vite 原生按需编译，服务端模块走 `ssrLoadModule("virtual:remix/server-build")` 现场执行。classic 时代的 `remix-serve`、`--manual`、`remix dev -c` 概念在 dev 期整体消失（生产期 `remix-serve ./build/server/index.js` 依旧存在，见 5.2）。

```mermaid
flowchart LR
    B["浏览器"] -->|"文档请求"| D["Vite dev server<br/>（remix vite:dev）"]
    D -->|"客户端模块：按需转换 + 原生 HMR"| B
    D -->|"文档请求：服务端执行"| S["ssrLoadModule<br/>virtual:remix/server-build"]
    S --> L["匹配路由 → 执行 loader → 服务端渲染"]
    L --> H["HTML 响应<br/><Scripts/> 已注入 Vite 客户端运行时"]
    H --> B
    D -.->|"remix:hmr 自定义事件"| B
```

**机制**（官方 Vite 指南核实）：

- **没有全局 Node polyfill**：classic 编译器会自动补 `fetch`/`Headers` 等 Web 全局量，Vite 模式改为在 `vite.config.ts` 顶部显式 `installGlobals()`（Node 20+ 官方已允许移除，见 1.2 注）；
- **`<Scripts/>` 自动包含 Vite 客户端运行时**与 dev-only 脚本；`<LiveReload/>` 组件就此废弃（迁移清单第一步就是删掉它，保留 `<Scripts/>`）；
- **dev 端口默认与 `remix-serve` 不同**，官方示例用 Vite 的 `server.port: 3000` 对齐；
- `<LiveReload/>` 之外，classic 时代的 `remix dev` 子进程管理、`broadcastDevReady` 握手在纯 Vite dev 模式下都不再需要。

**边界与代价**：dev server 即生产形态的近似度下降——生产跑的是 `build/server/index.js`，dev 跑的是 `ssrLoadModule` 现场编译，「dev 正常、build 报错」的窗口比 classic 时代更值得用 CI 里的 `remix vite:build` 兜底。

### 2.2 虚拟模块：Remix 插件在模块图里注入的五个桩

**结论**：Remix Vite 插件在模块图里维护五个虚拟模块，它们是「Remix 编译期知识」进入运行时的通道——理解它们，dev/build/HDR 的很多行为都能对上号。

**机制**（源码核实：`packages/remix-dev/vite/plugin.ts`，`VirtualModule.id(...)`）：

| 虚拟模块 | 作用 | 消费方 |
| --- | --- | --- |
| `server-build` | dev 期 server bundle 的现场执行入口 | `ssrLoadModule("virtual:remix/server-build")`、自定义服务器 |
| `server-manifest` | 服务端路由清单（每条路由 `hasLoader`/`hasAction` 等元数据） | 服务端渲染、HMR 元数据比对 |
| `browser-manifest` | 客户端路由清单 | 客户端路由器、资源预加载 |
| `hmr-runtime` | HMR 运行时代码 | 注入到客户端 bundle |
| `inject-hmr-runtime` | 把 HMR runtime 注入模块图的胶水 | 插件内部（`remix-inject-hmr-runtime`） |

- 解析由 `remix-virtual-modules` 插件承担（`enforce: "pre"`）；`remix:hmr-updates` 插件的 `handleHotUpdate` 会 `ssrLoadModule(serverManifestId)` 拿旧路由元数据、与新元数据比对（3.3 展开）；
- dev 与 build 的分野在这里很清晰：dev 期 `server-build` 是虚拟的，build 期被 Rollup 真实产出为 `build/server/index.js`。

**边界与代价**：虚拟模块意味着 dev 期的模块图里有「不落盘的代码」，断点调试与 sourcemap 要认得 `virtual:remix/*` 路径；官方调试姿势是 `NODE_OPTIONS="--inspect-brk"` 与 `vite-plugin-inspect`。

### 2.3 自定义服务器：middlewareMode 与生产/开发双态

**结论**：需要自定义 Express/Koa 服务器（自定义中间件、socket、静态策略）时，dev 期把 Vite 以 `middlewareMode` 挂进应用服务器，prod 期直接 import 构建产物——同一个 `createRequestHandler` 接两种 `build`。

```js
// server.mjs —— 官方 Vite 指南的自定义服务器骨架（节选）
import { createRequestHandler } from "@remix-run/express";
import express from "express";

const viteDevServer =
  process.env.NODE_ENV === "production"
    ? undefined
    : await import("vite").then((v) =>
        v.createServer({ server: { middlewareMode: true } })
      );

const app = express();
app.use(express.static("build/client", { maxAge: "1h" })); // Vite 模式：静态产物在 build/client

const build = viteDevServer
  ? () => viteDevServer.ssrLoadModule("virtual:remix/server-build") // dev：现场执行
  : await import("./build/server/index.js");                        // prod：真实产物

app.all("*", createRequestHandler({ build }));
app.listen(3000);
```

**机制**：`createRequestHandler` 接受 `build` 为「对象或返回对象的函数」——dev 期传函数，让每次请求都拿到热更新后的 server build；prod 期传静态 import。这就是「一个应用服务器吃两种形态」的全部机关。

**边界与代价**：TS 写自定义服务器需要 `tsx`/`tsm` 这类运行器（官方注明可能有启动变慢）；manual mode 的完整姿势见 v2 文档 Guides → Manual Dev Server。

### 2.4 Cloudflare dev 代理：workerd 语义提前到 dev

**结论**：Cloudflare 部署形态在 dev 期要加 `cloudflareDevProxyVitePlugin()`（来自 `@remix-run/dev`），且**必须放在 `remix()` 之前**——它要抢在 Vite dev server 的 middleware 之前接管，把 server 代码的执行语义对齐到 `workerd`。

**机制**（官方文档核实）：代理把 `context.cloudflare`（含 `env`、`cf`、`ctx`）暴露给 loader/action 的 `context`，本地密钥写 `.dev.vars`（而非 `.env`）；生产侧 Wrangler 跑 server 代码于 workerd，`process.env` 心智整体换成 `context.cloudflare.env`（见 8.3）。源码锚点：`packages/remix-dev/vite/cloudflare-proxy-plugin.ts`。

**边界与代价**：dev proxy 只在 dev 期生效，build 产物仍要按 Pages/Workers 形态部署（5.3）；`wrangler pages dev ./build/client` 本地预览产物时与 `remix vite:dev` 是两条链路，别混用配置。

---

## 3. HMR 与 HDR：状态保留与数据热更新

### 3.1 与 classic 时代的差异：从 LiveReload 到原生 HMR

**结论**：classic 编译器时代的热更新主打「LiveReload 组件 + 整页刷新」，dev 体验的天花板低；Vite 模式下 HMR/RFR 开箱即用，官方文档的标志性卖点是**浏览器状态跨更新保留**——弹窗里的表单填到一半改代码，弹窗不关、内容不丢。

| 维度 | Classic Compiler 时代 | Remix Vite |
| --- | --- | --- |
| 更新机制 | dev server 重建 + `<LiveReload/>` 轮询触发刷新 | Vite 原生 HMR + React Fast Refresh（RFR） |
| 状态保留 | 整页刷新，表单/弹窗/滚动全丢 | 组件级热替换，状态尽量保留（官方示例：modal 内 form 原地保留） |
| CSS | 独立 CSS 管线 | side-effect import 即热更新（源码：`packages/remix-dev/vite/styles.ts`） |
| 需要的组件 | `<LiveReload/>` 必须渲染 | 删除 `<LiveReload/>`，`<Scripts/>` 自动注入 Vite runtime |

### 3.2 React Fast Refresh 的边界：什么时候热更新会退化成整页刷新

**结论**：RFR 只对「具名函数组件」的导出做状态保留热更新，其余一切——匿名组件、类组件、路由文件里的杂项导出、hooks 增删——都会触发 full reload。Remix 的贡献是把**路由约定导出**纳入了 HMR 兼容处理。

**机制**（v2 HMR 讨论页原文核实）：

```js
// 这些导出由 Remix Vite 插件处理，保持 HMR 兼容
export const meta = () => [{ title: "Home" }];                    // ✅ 插件处理
export const links = [{ rel: "stylesheet", href: "x" }];  // ✅ 插件处理

// 这些导出被插件从客户端模块中移除，永远不会影响 HMR
export const headers = () => ({ "Cache-Control": "max-age=3600" }); // ✅ 服务端导出（v2 中 headers 必须是函数）
export const loader = async () => {};                       // ✅ 服务端导出
export const action = async () => {};                       // ✅ 服务端导出

// 既不是组件导出也不是 Remix 约定导出 → 该路由整页刷新
export const myValue = "some value";                        // ❌

export default function Route() {} // ✅ 具名函数组件，状态保留
```

| 触发整页刷新的写法 | 原因 | 规避 |
| --- | --- | --- |
| `export default () => {}` / `export default function () {}` | 匿名组件无法被 RFR 追踪 | 具名默认导出 |
| `export class ComponentA extends Component {}` | 类组件不支持状态保留 | 函数组件；HOC 返回类组件同样中招 |
| 组件里**增删 hooks** | RFR 无法追踪 hooks 变化 | 只触发下一次整页刷新，之后恢复热更新 |
| 解构 hook 返回值且改了键名（`{ stuff }` → `{ things }`） | RFR 追踪不到解构键变化 | 直接用 `data.stuff` 访问；必要时给兄弟节点加 `key` |
| 路由文件导出杂项值 | 既非组件也非约定导出 | 可复用值放进独立非路由模块 |

**边界与代价**：路由模块的「客户端可见面」越干净，HMR 越稳——把组件、工具函数、常量分层到独立模块，路由文件只留约定导出与默认组件，是最省心的纪律。

### 3.3 HDR（Hot Data Revalidation）：改 loader 不再整页刷新

**结论**：HDR 解决的是「loader/action 属于服务端代码，但它写在路由模块里」这一 Remix 特有的热更新难题——**修改 loader 内容时，客户端做数据级重验证（revalidate），页面不整刷**。该能力最早随 v1.14.0 的 `unstable_dev` dev server 落地，Vite 插件沿用同一语义。

**机制**：

- **起源（v1.14.0 changelog 原文）**：「Hot Module Replacement and Hot Data Revalidation（#5259）——HMR provided through React Refresh; HMR for component and style changes; **HDR when loaders for current route change**」，并注明 MVP 期局限：「Revalidates _all_ loaders on route when loader changes are detected」「Loader changes do not account for imported dependencies changing」；
- **Vite 插件的实现链路**（源码核实：`packages/remix-dev/vite/plugin.ts`）：
  1. `remix-hmr-updates.handleHotUpdate` 对每个变更文件判断是否路由模块（比对 `appDirectory` 内路径），然后用 `ssrLoadModule(serverManifestId)` 读取旧路由元数据、与新元数据比对 `hasLoader/hasClientLoader/hasAction/hasClientAction/hasErrorBoundary` 五个键；
  2. 无论比对结果如何，都向客户端广播 `{ type: "custom", event: "remix:hmr", data: { route } }` 自定义事件，携带新路由元数据；
  3. 仅当**导出集结构变化**（增删了 loader/action/ErrorBoundary 等）时才 `invalidateVirtualModules(server)` 重建虚拟模块（manifest 级更新，语义上接近轻量整备）；
  4. 纯服务端模块的变更由 `remix-server-change-trigger-client-hmr` 插件转化为客户端模块热更新（Vite 6+ 走 `server.environments.client.reloadModule`；Vite 5 共享单模块图时为 no-op）；
  5. 客户端路由器依据 `remix:hmr` 事件与元数据做数据重验证（HDR），组件部分照常走 RFR。
- **诚实注记**：`handleHotUpdate` 源码本身不发 revalidate 指令——客户端对 `remix:hmr` 的消费逻辑在 `@remix-run/react` 运行时，本文核验到插件层（事件与元数据链路）为止，「loader 内容变更 → 数据重验证、不整页刷新」的行为口径以官方文档与 changelog 为准。

**边界与代价**：

- HDR 的粒度受 3.2 的边界约束：loader **内容**修改走数据热更新；loader **增删**改变路由元数据结构，代价更大（虚拟模块失效）；
- v1 期已知的局限（「loader 变更不感知其依赖模块的变更」）提示：loader 引入的 `.server` 工具模块变更后的行为要实测确认，不要默认依赖链全量热更；
- HDR 只覆盖「当前路由」的 loader 语义——跨路由共享的数据模块变更不在此列。

**实践/追问**：面试答「Remix 的 dev 体验好在哪」，按「RFR 保状态（3.2）→ HDR 保数据（3.3）→ 两者由同一个 `remix:hmr` 事件链路驱动」三层答，比背「Vite 快」高一个层级。

---

## 4. Build 期：Rollup 双构建与产物结构

### 4.1 管线全景：一个命令，两次 Rollup 构建

**结论**：`remix vite:build` 内部是两次 Rollup 构建——client 构建产出 `build/client/`（含 `public/` 拷贝），server 构建产出 `build/server/index.js`（`serverBuildFile`）；产物布局与 classic 时代的 `public/build/` 约定不同，部署脚本里所有写死路径的地方都要跟着改。

```mermaid
flowchart TB
    subgraph BUILD["remix vite:build"]
        direction TB
        C["client 构建（vite build）"] --> COUT["build/client/<br/>assets/* + entry.client chunk<br/>+ public/ 目录拷贝"]
        S["server 构建（vite build --ssr）<br/>ssr.external: ssrExternals<br/>manifest: true（Vite 自身 manifest）<br/>ssrEmitAssets: true"] --> SOUT["build/server/index.js<br/>（serverBuildFile，serverModuleFormat=esm）"]
    end
    COUT --> ADP["部署适配器 / remix-serve"]
    SOUT --> ADP
    ADP --> RUN["运行时 createRequestHandler({ build })"]
```

**机制**（源码核实：`packages/remix-dev/vite/build.ts`、`plugin.ts` 的 `config` 钩子）：

- client 构建照常处理 `public/`——「Vite copies files from the `public` directory into the client build directory, whereas the Remix compiler left the `public` directory untouched」（官方迁移指南原文）；
- server 构建的关键配置全部来自插件 `config` 钩子：`build.ssrEmitAssets: true`、`copyPublicDir: false`、`manifest: true`（Vite 自身的构建 manifest，用于 server 侧资产信息）、`outDir` 为 server 构建目录、`output.entryFileNames` 为 `serverBuildFile`、格式为 `serverModuleFormat`；
- 资源路径心智：`publicPath`（classic 默认 `/build/`）被 Vite `base`（默认 `/`）取代——`build/client` 整个目录是站点根。

**边界与代价**：双构建意味着「两份 sourcemap、两份 stats」，产物对账（哪些 chunk 进了哪端）要分开看；`build/client` 是纯静态可 CDN 化的，`build/server` 必须与 Node 运行时同在（除非 SPA mode，见 5.4）。

### 4.2 产物结构与 bundle 分析

**结论**：官方推荐的产物形态是「`build/client` 可上 CDN、`build/server` 留给运行时」，体积分析用 `rollup-plugin-visualizer`——且必须 `emitFile: true`，因为 Remix 构建不止一个 bundle。

```text
build
├── client
│   ├── assets/        # 哈希命名的 JS/CSS chunk、字体等
│   ├── favicon.ico    # public/ 拷贝
│   └── stats.html     # visualizer 产物（client 侧）
└── server
    ├── index.js       # serverBuildFile
    └── stats.html     # server 侧 stats
```

```ts
// vite.config.ts —— bundle 分析（官方示例）
import { visualizer } from "rollup-plugin-visualizer";

export default defineConfig({
  plugins: [
    remix(),
    visualizer({ emitFile: true }), // 「emitFile is necessary since Remix builds more than one bundle!」
  ],
});
```

**实践/追问**：`remix vite:build --profile` 与 `remix vite:dev --profile` 可产出 `.cpuprofile`（官方推荐导入 speedscope.app 分析编译耗时）；排查构建慢时先看是哪一侧构建拖尾。

### 4.3 `serverBundles`：把一个 server bundle 拆成多个

**结论**：`serverBundles({ branch }) => bundleId` 允许按路由分支把 server 代码拆进 `build/server/<bundleId>/` 子目录——典型用途是把鉴权区与非鉴权区的服务端代码（连同其重依赖）隔离成不同部署单元。

**机制**：

```ts
// 官方 Presets 指南示例：按是否 _authenticated 路由段分组
serverBundles: ({ branch }) => {
  const isAuthenticatedRoute = branch.some((route) =>
    route.id.split("/").includes("_authenticated")
  );
  return isAuthenticatedRoute ? "authenticated" : "unauthenticated";
},
```

- 开启 `serverBundles` 时建议同时开 `manifest: true`——manifest 包含 route→bundle 的映射，部署侧才知道哪个路由落在哪个 bundle；
- 该特性与 SPA Mode、`basename` 同批在 v2.7.0 转正（changelog 原文）。

**边界与代价**：多 bundle 是部署单元的拆分，不是自动的冷启动优化——只有当部署平台按 bundle 独立加载（或路由分区加载）时才有收益；单机 Node 部署下意义有限。

### 4.4 server 依赖：外置清单与 noExternal 补丁

**结论**：Vite 模式的 server 构建遵循 Vite SSR 语义——**依赖默认外置（不进 server bundle）**，插件只维护一份外置清单；ESM/CJS 互操作出问题的包用 `ssr.noExternal` 强制内联，对应 classic 时代的 `serverDependenciesToBundle`。

**机制**（源码核实：`packages/remix-dev/vite/plugin.ts` 的 `config` 钩子返回 `ssr: { external: ssrExternals }`；清单来源 `packages/remix-dev/vite/ssr-externals.ts`）：

- 外置清单覆盖 Node 内建模块与 Remix 自家运行时包等（`getDependenciesToBundle` 也在 `@remix-run/dev` 导出面中，供平台集成用）；
- 官方指南口径：「you can also explicitly configure which dependencies to bundle into your server bundle with Vite's `ssr.noExternal` option to emulate the Remix compiler's `serverDependenciesToBundle`」；
- dev 与 prod 的差异坑：dev 期某些服务端代码错误只在开发出现（Vite dev 不做 tree-shake），生产构建由 Rollup tree-shake 掉——官方 FAQ 场景「`process is not defined` 只发生在 development」的根源；
- ESM/CJS 互操作：报「not properly configured to support ESM」时，官方工具链是 `publint`、Are The Types Wrong、`vite-plugin-cjs-interop`。

**边界与代价**：依赖外置直接影响部署产物——**Docker/服务器形态必须把 `node_modules`（生产依赖）带上**（5.2），而想最小化镜像就要反向操作：把可内联的依赖 `ssr.noExternal` 打进 bundle、少带运行时依赖。两种策略没有对错，按团队依赖治理能力选。

---

## 5. 部署适配：adapter 桥接与三种部署形态

### 5.1 adapter 桥接模型：一切平台都是 Request→Response

**结论**：Remix 的 build 产物是一个标准服务端接口（`ServerBuild`），**部署适配器**的唯一职责是把各平台的请求模型归一化成 Web `Request`、把处理结果交回平台——应用代码跨 Node 服务器与边缘运行时复用的关键就在这层薄桥。

```mermaid
sequenceDiagram
    participant P as 运行时平台
    participant A as 部署适配器
    participant B as server build（build/server/index.js）
    P->>A: 平台请求（express req / CF Request / lambda event）
    A->>A: 归一化为 Web Request（installGlobals 后 Node 同构）
    A->>B: createRequestHandler({ build })(request, loadContext)
    B->>B: 匹配路由 → 并行 loader → render
    B->>A: Web Response（HTML / 数据）
    A->>P: 平台响应（express res / CF Response / lambda 返回值）
```

**机制**：

- `createRequestHandler({ build, getLoadContext })` 是所有 adapter 的公共内核（`packages/remix-dev/vite/node-adapter.ts` 提供 Node 流 ↔ Web 流转换）；`getLoadContext` 是平台上下文进入 loader `context` 的唯一入口（Express 里塞数据库客户端，Cloudflare 里塞 `context.cloudflare`）；
- v2 adapter 家族：`@remix-run/serve`（开箱 Node 服务器）、`@remix-run/express`、`@remix-run/node`（原语）、`@remix-run/cloudflare`、`@remix-run/vercel`、`@remix-run/netlify`、`@remix-run/architect`（详见 v2 文档 Discussion → Runtimes）；
- **RR7/8 对应**：`@react-router/serve` + `react-router-serve` CLI、`@react-router/node`、`@react-router/express`、`@react-router/cloudflare` 等；包名换了、桥接模型不变。`remix vite:dev` → `react-router dev`。

**边界与代价**：平台差异会漏出桥接层——Node API（`fs`、crypto 原生模块）、长连接、文件系统在边缘运行时不可用；跨平台迁移前先审 loader 里对运行时 API 的依赖（这也是把平台调用收敛到 `getLoadContext`/`context` 的理由）。

### 5.2 部署形态一：Node 服务器与 Docker 化要点

**结论**：`remix-serve ./build/server/index.js` 是最小 Node 部署（内部即 Express + adapter）；生产化时的 Docker 要点集中在**构建/运行分离、NODE_ENV、依赖裁剪、.env 不落盘、健康检查**五件事上。

**机制与清单**：

1. **两阶段构建**：builder 阶段全量依赖 + `remix vite:build`；runtime 阶段只装生产依赖、拷 `build/` 与 `package.json`；
2. **NODE_ENV=production**：构建以 `process.env.NODE_ENV` 决定模式（无效值回落 production），运行时同样要置 production——官方自定义服务器示例就是 `cross-env NODE_ENV=production node ./server.mjs`；
3. **`.env` 不会在生产被加载**：官方原文「You should not use them in production, so Remix doesn't load them when running `remix serve`」——容器里注入环境变量要靠编排平台（`ENV`/secret 机制），别指望 `.env` 文件；
4. **依赖外置 → 运行时需要 `node_modules`**（4.4）：`npm ci --omit=dev` 后镜像里只有生产依赖；想把 server 依赖打进 bundle 减少运行时体积，用 `ssr.noExternal` 反向操作；
5. **健康检查**：加一条资源路由（loader 返回 JSON、无 UI），`HEALTHCHECK` 直打；副本级探针/就绪探针同理；
6. 收尾：非 root 用户运行、固定端口、`graceful shutdown`（SIGTERM 处理由应用服务器层负责）。

```dockerfile
# 两阶段 Dockerfile 骨架（Remix v2 Vite 模式）
FROM node:20-alpine AS build
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build          # remix vite:build

FROM node:20-alpine
WORKDIR /app
ENV NODE_ENV=production
COPY package*.json ./
RUN npm ci --omit=dev
COPY --from=build /app/build ./build
EXPOSE 3000
USER node
HEALTHCHECK CMD wget -qO- http://127.0.0.1:3000/healthz || exit 1
CMD ["npm", "run", "start"] # remix-serve ./build/server/index.js
```

**边界与代价**：server 依赖外置 + 哈希 chunk 的 client 产物意味着「镜像里有两类资产」——`build/server` 与运行时强耦合（Node 版本、依赖版本），`build/client` 可独立推 CDN；CI 里把两者拆开发布是常见优化。

### 5.3 部署形态二：边缘运行时（Cloudflare 为例）

**结论**：边缘部署的产物是「静态资产（`build/client`）+ 每请求执行的 server 模块」，Cloudflare Pages 的接入点是 `functions/[[path]].ts` 的 catch-all handler，本地语义由 dev proxy 提前对齐。

**机制**（官方迁移指南核实）：

```ts
// functions/[[path]].ts —— Cloudflare Pages 接入点
import { createPagesFunctionHandler } from "@remix-run/cloudflare-pages";

// @ts-ignore
import * as build from "../build/server";

export const onRequest = createPagesFunctionHandler({
  build,
  getLoadContext(context) {
    return { cloudflare: { env: context.env, cf: context.cf, ctx: context.ctx } };
  },
});
```

- 脚本形态：`preview: wrangler pages dev ./build/client`、`deploy: wrangler pages deploy ./build/client`；官方明确**只支持 Cloudflare Pages**，不含 Workers Sites；
- dev 期 `cloudflareDevProxyVitePlugin()` 让 loader 里直接写 `context.cloudflare.env`（8.3）；`wrangler.toml` 变更后跑 `wrangler types`；
- 运行时约束：workerd 无 Node 内建模块，`.server` 代码只能用 Web API 与平台绑定——这是 edge 形态最硬的边界。

### 5.4 部署形态三：SPA mode 与静态托管

**结论**：`ssr: false`（SPA mode，v2.5.0 能力线引入、v2.7.0 转正 `unstable_ssr → ssr`）把构建产物收敛为 `build/client` 纯静态资产——保留 loader/action 的**架构**（Client Data APIs、`HydrateFallback`），去掉 SSR 运行时，适合内网工具与无 SEO 诉求的后台。

- 代价：无服务端秘密管理、loader 内不能放密钥、渐进增强失守（JS 不加载则不可用）；机制与水合细节见 [SSR、水合与流式渲染](ssr-hydration-and-streaming.md)；
- RR7/8 增强：`prerender` 配置（构建时预渲染路径清单）+ SPA fallback 组合（RR 7.2.0 「Prerendering with a SPA Fallback」），部分页面 SSG、其余 SPA；
- 三形态速查：

| 形态 | 产物 | 秘密管理 | 渐进增强 | 适用 |
| --- | --- | --- | --- | --- |
| Node 服务器 | `build/client` + `build/server` | 完整（process.env/session） | 完整 | 默认形态、BFF、需要 session 的产品 |
| 边缘（CF Pages/Workers） | 静态资产 + server 函数 | `context.cloudflare.env`（绑定） | 完整 | 全球分发、冷启动敏感 |
| SPA mode | 仅 `build/client` | 无 | 仅文档壳 | 后台工具、内网应用 |

---

## 6. 代码分割与性能：chunk 怎么切、依赖怎么预构建

### 6.1 路由级分割与服务端导出剥离

**结论**：客户端 chunk 以**路由模块**为单位懒加载（导航时按 manifest 取对应 chunk），而路由模块中的服务端导出在客户端构建时被**整段移除**——`loader`/`action`/`headers` 三个导出不进客户端 bundle，这是「loader 是服务端专属」在构建层的落实。

**机制**（源码核实：`packages/remix-dev/vite/plugin.ts` + `packages/remix-dev/vite/remove-exports.ts`）：

```ts
// plugin.ts 内的两个清单
const SERVER_ONLY_ROUTE_EXPORTS = ["loader", "action", "headers"];
// 客户端保留导出：
const CLIENT_ROUTE_EXPORTS = ["clientAction", "clientLoader", "default", "ErrorBoundary",
  "handle", "HydrateFallback", "Layout", "links", "meta", "shouldRevalidate"];
```

- 插件 `remix-route-exports` 在转换路由模块时调用 `removeExports(code, SERVER_ONLY_ROUTE_EXPORTS)`（源码：`remove-exports.ts`，附测试文件 `remove-exports-test.ts`）——所以 3.2 中「loader 修改永远不影响 HMR」的根因就是：loader 根本不在客户端模块里；
- `.server`/`.client` 文件约定继续有效（语义见 v2 文档 File Conventions），配合 `vite-env-only` 可以把非路由模块中的服务端代码从客户端图中剥离；失败症状是浏览器控制台 `process is not defined`，且官方注明「only occur in development」（生产 tree-shake 会兜住）。

**边界与代价**：v2 中一条路由的客户端代码（组件 + clientLoader + meta/links 等）打成**一个** chunk——组件与 `clientLoader` 无法独立加载，这正是 split route modules（6.2）要解决的问题。

### 6.2 splitRouteModules：路由模块内部再切分

**结论**：split route modules 把路由模块按导出再拆成多个 chunk，让 `clientLoader` 等客户端导出与路由组件**独立加载**——v2 没有、RR 7.2.0 引入（unstable）、RR 7.10.0 稳定、**RR8 起默认开启**。

**版本归属（逐级核实）**：

| 阶段 | 版本 | 证据 |
| --- | --- | --- |
| 引入（unstable） | **RR 7.2.0**：「Add unstable support for splitting route modules in framework mode via `future.unstable_splitRouteModules`（#11871）」 | reactrouter.com 7.3.0 pinned changelog |
| 稳定为 v8 flag | **RR 7.10.0**：「Stabilized `future.v8_splitRouteModules`」 | 8.0.0 pinned changelog ToC |
| 升级预警 | RR 7.16.0：为 v8 flags 输出迁移警告（`v8_middleware`、`v8_splitRouteModules` 等） | 8.0.0 pinned changelog |
| **默认开启** | **RR 8.0.0**：「Move `future.v8_splitRouteModules` to a top-level `splitRouteModules` config option and change the default behavior to `true`（#15086）」 | 8.0.0 pinned changelog |

**机制**（RR8 官方文档原文）：「Split route modules into multiple chunks when possible, so client-side route exports such as `clientLoader` can load independently from the route component. Set it to `false` to keep each route module in a single chunk, or `"enforce"` to fail the build when a route can't be split.」

- 收益方向一：水合只需要 `clientLoader` 数据时不必等组件 chunk；收益方向二：路由组件大而 clientLoader 小的页面，交互数据路径更短；
- `"enforce"` 是治理开关：构建期强制所有路由可拆分，防止「不知不觉又把路由模块写成单体」。

**边界与代价**：拆分把「一个路由一个 chunk」的心智变成「一个路由多个 chunk」——bundle 分析（4.2）的对应关系变细；服务端导出（loader/action/headers）本来就在服务端构建中，拆分针对的是**客户端导出之间**的加载顺序。

### 6.3 `unstable_optimizeDeps`：dev 期依赖预构建

**结论**：Vite 在 dev 期对依赖做预打包（pre-bundle），但需要知道「从哪里开始爬模块图」——Remix 插件默认不把路由模块与客户端入口告诉 Vite，导致边导航边发现新依赖、触发 `504 Outdated Dependency`；`future.unstable_optimizeDeps`（v2.12.0 引入）让插件自动完成这件事，**只影响 development，不影响生产构建**。

**机制**（官方 Dependency optimization 指南原文核实）：

- 「Previously, Remix did not inform Vite to start dependency detection at route modules nor at the client entry」→ 后果：依赖发现滞后，「which could break HMR, abort link navigations, and make navigation feel sluggish」；
- 版本小插曲（changelog 核实）：v2.13.0 曾把它稳定为 `future.v3_optimizeDeps`，**v2.13.1 又回退**为 `unstable_optimizeDeps`（「it was not intended to stabilize in Remix v2」），官方口径「This flag will remain in an 'unstable' state until React Router v7」——RR7 起依赖优化成为默认行为，不再需要 flag；
- 排除依赖：与 Vite 原生一致，用 `optimizeDeps.exclude`；官方排障路径「`Failed to resolve entry for package`」→ `publint` 查包配置 → `npm why` 找到**直接依赖** → 把直接依赖加进 `exclude`：

```ts
export default defineConfig({
  optimizeDeps: { exclude: ["svg2img"] }, // 间接依赖 jimp 的问题在直接依赖 svg2img 上处理
});
```

**边界与代价**：预构建只治 dev 期的「边走边发现」——生产构建的依赖处理完全由 Rollup 决定；dev 期改依赖（装新包）仍可能触发预构建重跑，这与 HMR 无关，不要误报成 HMR 缺陷。

### 6.4 客户端路由清单与懒发现

**结论**：客户端导航要知道「下一跳加载什么」，依据是路由清单（manifest）——v2 默认把全量清单下发，`v3_lazyRouteDiscovery` flag 改为「只下发已渲染路由 + 导航时按需拉取」（fog of war）；RR8 起 `routeDiscovery` 配置默认 `mode: "lazy"`、清单路径 `/__manifest`。

- 收益：大路由表应用的初始 HTML 不再背全量路由清单（与 `prefetch="intent"` 组合见 [嵌套路由与资源路由](nested-routing-and-resources.md)）；
- 边界：lazy 模式下首次导航多一次清单请求，深层导航的「发现」链路变长——配合 `discover`/`prefetch` 声明才能拿到接近全量模式的体验。

---

## 7. 类型生成与类型安全：从 `typeof loader` 到 typegen

### 7.1 v2 的形态：没有 typegen 命令，类型靠推断

**结论**：Remix v2 **没有**独立的类型生成命令——`remix vite:build` 也不产类型文件；全链路类型靠「从 loader 定义推断」：`useLoaderData<typeof loader>()` 拿 loader 返回值的序列化语义，loader 参数则用 `LoaderFunctionArgs` 这类宽泛类型，`params` 是 `string | undefined` 而非精确形状。

```tsx
// v2：类型从定义推断
import { useLoaderData } from "@remix-run/react";
import type { LoaderFunctionArgs } from "@remix-run/node";

export async function loader({ params }: LoaderFunctionArgs) {
  //            params: { id?: string } —— 只有宽泛形状
  return { planet: `world #${params.id}` };
}

export default function Component() {
  const { planet } = useLoaderData<typeof loader>(); // 返回值经序列化语义推断
}
```

- 返回值侧的类型由 `SerializeFrom` 语义承载（v2 后期已列入弃用清单，见 8.2）；
- **route config 的后门**：v2.14.0 以 `future.unstable_routeConfig` 引入 `app/routes.ts` 支持（「to assist with the migration to React Router v7」，#10107），v2.15.0 稳定为 `future.v3_routeConfig`（#10236），且 routes.ts 的导出形态从命名导出改为 **default export**（`export default [] satisfies RouteConfig`）——配套包为 `@remix-run/route-config`、`@remix-run/fs-routes`、`@remix-run/routes-option-adapter`。注意：这只是把 RR7 的路由配置方式**提前搬进 v2**，v2 依然不生成路由类型。

**边界与代价**：推断式类型有两个天花板——`params` 形状不精确（动态段拼接出来的 key 只有运行时知道）；跨文件消费 loader 数据（`useRouteLoaderData`）时类型要手工对齐。这正是 RR7 改为生成式的动机。

### 7.2 RR7/8 的 typegen：生成 `.react-router/types` 与 `+types` 导入

**结论**：RR7 起 typegen 成为框架能力——插件**执行**你的路由配置（`app/routes.ts`），为每条路由生成 `+types/<route file>.d.ts`，落在 gitignore 的 `.react-router/types/` 目录；配合 tsconfig 的 `rootDirs`，生成文件可以「像路由模块的隔壁邻居」一样被相对导入。

**机制**（reactrouter.com Type Safety 文档原文核实）：

- 生成触发：跑 `react-router dev`（或自定义服务器 `vite.createServer`）时自动保持最新；独立命令 `react-router typegen`（支持 `--watch`）；CI 的 typecheck 脚本必须先生成再检查——`"typecheck": "react-router typegen && tsc"`；
- tsconfig 接线：

```jsonc
{
  "include": [".react-router/types/**/*"],
  "compilerOptions": {
    "rootDirs": [".", "./.react-router/types"]
  }
}
```

- 每条路由生成 7 个类型助手：`LoaderArgs`、`ClientLoaderArgs`、`ActionArgs`、`ClientActionArgs`、`HydrateFallbackProps`、`ComponentProps`（默认导出）、`ErrorBoundaryProps`；
- 导入约定是 `import type { Route } from "./+types/<route file>"`；开启 `verbatimModuleSyntax` 可让编辑器自动写成 `import type`（帮助打包器把类型模块排除出 bundle）。

### 7.3 前后对比：params 与组件 props 的类型从哪来

```tsx
// React Router 7+：类型由 typegen 生成，params 精确到 { id: string }
import type { Route } from "./+types/product";

export function loader({ params }: Route.LoaderArgs) {
  //            👆 { id: string } —— 从 routes.ts 的 "products/:id" 精确推出
  return { planet: `world #${params.id}` };
}

export default function Component({
  loaderData, // 👆 { planet: string } —— 直接从 loader 返回值接住
}: Route.ComponentProps) {
  return <h1>Hello, {loaderData.planet}!</h1>;
}
```

| 维度 | v2（推断式） | RR7/8（生成式） |
| --- | --- | --- |
| 类型来源 | `typeof loader` + `SerializeFrom` 语义 | 执行 `routes.ts` 生成的 `.d.ts` |
| `params` 形状 | `string \| undefined` 宽泛形状 | 按路由 path 精确生成 |
| 组件 props | `useLoaderData()` 手工取 | `Route.ComponentProps` 直接解构 `loaderData` |
| 工程动作 | 无 | typegen 命令 + tsconfig `include`/`rootDirs` + gitignore `.react-router/` |
| 对应 CLI | 无 | `react-router typegen`（`--watch`） |

**边界与代价**：生成式类型把「改路由配置」与「类型失效」绑在一起——CI 里漏跑 typegen 会拿到陈旧类型；多 tsconfig 项目（如 `tsconfig.node.json`）要把 `include`/`rootDirs` 配在**包含 app 目录的那个**上（官方以 `node-custom-server` 模板为例强调）。设计决策原文见官方 decisions/0012-type-inference 文档。

---

## 8. 测试与工程配套：stub、ESLint、环境变量边界

### 8.1 组件测试：`createRemixStub` 与 RR7 的 `createRoutesStub`

**结论**：Remix 的组件测试支点是**路由级 stub**——v2 用 `@remix-run/testing` 的 `createRemixStub`（原理：mock 编译器产出的路由/资产清单，用 `createMemoryRouter` 生成内存路由器），RR7/8 对应 API 为 **`createRoutesStub`，从 `react-router` 主包导出**（不再单独装 testing 包）。

```ts
// v2：npm i -D @remix-run/testing（RR7+: 直接 from "react-router" 的 createRoutesStub）
import { json } from "@remix-run/node";
import { useLoaderData } from "@remix-run/react";
import { createRemixStub } from "@remix-run/testing";
import { render, screen, waitFor } from "@testing-library/react";

test("renders loader data", async () => {
  function MyComponent() {
    const data = useLoaderData() as { message: string };
    return <p>Message: {data.message}</p>;
  }

  const RemixStub = createRemixStub([
    { path: "/", Component: MyComponent, loader() { return json({ message: "hello" }); } },
  ]);

  render(<RemixStub />);
  await waitFor(() => screen.findByText("Message: hello"));
});
```

- 官方定位：stub 覆盖「依赖 `useLoaderData`/`useFetcher` 等难 mock 的 hooks」的组件与 hooks 测试；点击链接、页面导航等流程交给 Cypress/Playwright 的 E2E；
- 与 Vite 配置的衔接：单测环境要排除 Remix 插件——`plugins: [!process.env.VITEST && remix()]`；vitest 场景用 `loadEnv("test", process.cwd(), "")` 读 `.env.test`（官方示例）；
- 边界：stub 掩盖不了水合差异——SSR 特有的 mismatch、内嵌数据问题要靠 E2E 或真实环境（见 [SSR、水合与流式渲染](ssr-hydration-and-streaming.md)）。

### 8.2 ESLint：官方配置包已弃用

**结论**：`@remix-run/eslint-config` 已被官方弃用，最终版本 2.17.5——npm registry 的弃用声明原文是「**Will no longer be maintained in React Router v7**」，v2 文档的 Deprecations 清单也列有该包；RR7/8 无官方 ESLint 配置包，lint 策略回归社区自组（typescript-eslint + eslint-plugin-react-hooks + eslint-plugin-react-refresh）。

- 弃用的合理性：旧配置包主要为 classic 编译器时代的类型约定服务（`SerializeFrom`、上传工具 API 等弃用项的 lint 规则），RR7 的类型生成让「框架专属 lint 规则」大幅缩水；
- 同批列入 v2 弃用清单的还有 `json()`/`defer()`（single fetch 后直接返回对象）、`SerializeFrom`、multipart 上传工具族——迁移时 lint 规则要跟着 API 走。

### 8.3 环境变量与密钥：process.env、import.meta.env 与 window.ENV

**结论**：Remix 的环境变量心智是**服务端为主**——loader/action 只跑服务端且不进客户端 bundle，`process.env` 直读即可；客户端需要的非密钥运行时配置，官方推荐用 **root loader 下发 `window.ENV`**，而不是 Vite 的 `VITE_` 前缀静态内联。

**机制**（v2 envvars 指南原文核实）：

- 服务端：`remix dev` 内建 dotenv 支持（读项目根 `.env`，值经 `process.env.SOME_SECRET` 进 loader/action）；「Loaders only run on the server and are never bundled into your client-side JavaScript」；生产由托管平台注入（Netlify/Fly/Cloudflare/Vercel/Architect 各自的 secret 机制），**`remix serve` 不加载 `.env`**；
- 客户端为什么不走「打进 bundle」：官方列出三个问题——「It's not really an environment variable（构建期就要知道部署目标）」「You can't change the values without a rebuild and redeploy」「It's easy to accidentally leak secrets into publicly accessible files!」；
- 官方推荐的 `window.ENV` 模式（root loader 下发 + `<Scripts/>` 前内联）：

```jsx
// app/root.tsx —— 只下发非密钥运行时配置
export async function loader() {
  return json({
    ENV: {
      STRIPE_PUBLIC_KEY: process.env.STRIPE_PUBLIC_KEY,
      FAUNA_DB_URL: process.env.FAUNA_DB_URL,
    },
  });
}

function App() {
  const data = useLoaderData<typeof loader>();
  return (
    <html>
      <head />
      <body>
        <Outlet />
        <script
          dangerouslySetInnerHTML={{ __html: `window.ENV = ${JSON.stringify(data.ENV)}` }}
        />
        <Scripts />
      </body>
    </html>
  );
}
```

- **Vite 原生路径的定位**：`import.meta.env.VITE_*` 是 Vite 的机制（仅 `VITE_` 前缀变量暴露给客户端、构建期静态替换，依据 vitejs.dev/guide/env-and-mode），值会被**物理内联进客户端 JS**——放任何机密都会进公网产物。v2 的官方 envvars 指南通篇未采用 `import.meta.env` 心智，把运行时配置一律收敛到服务端下发；工程上若团队习惯 Vite 约定，最多只放「公开安全、可重新构建」的值，并接受「改值要重建」的代价；
- Cloudflare：本地值写 `.dev.vars`，运行时从 `context.cloudflare.env` 读（不是 `process.env`）；
- 密钥纪律：`.env` 不进 git；`.server` 后缀模块保证模块级的服务端边界（配合 6.1 的导出剥离形成双保险）。

**边界与代价**：`window.ENV` 是请求时下发——刷新/导航拿到的是最新值，但首屏前若依赖它初始化 SDK，要等水合；对「必须构建期已知」的值（如 CDN 域名），`VITE_` 内联反而更合适。按「值在什么时刻确定」选通道，与渲染形态的选型逻辑同构。

---

## 9. 高频追问集

**Q1：classic compiler 为什么被 Vite 插件替代？给因果。**
期望答案：两层原因。① 工具链成本：esbuild 只解决转译，dev server、CSS 管线、依赖互操作都要 Remix 自研——v1.12 起 `unstable_dev`、`serverDependenciesToBundle`、`@remix-run/css-bundle` 都是在补 Vite 生态的现成答案，双线维护不可持续；② 生态兼容：Vite 化后 MDX/vanilla-extract/Tailwind 等直接复用 Vite 插件，依赖预构建解决 dev 期 `504 Outdated Dependency`。时间线：v2.2.0 unstable → v2.7.0（2024-02-20）稳定（连同 SPA Mode、server bundles、basename）→ v2 后期关键 flag（`v3_singleFetch`/`v3_routeConfig`）Vite-only → RR7 起唯一编译器。注意不要说「classic 在某个 v2 小版本被 deprecated」——官方没有这样的版本条目，是过程性退场。

**Q2：v2 → React Router 7 升级，工程步骤与风险点？**
期望答案：步骤——① 在 v2 内先迁 Vite 插件、开齐 future flags（`v3_singleFetch`/`v3_routeConfig` 等），消化全部行为变化；② 跑官方 codemod（`npx codemod remix/2/react-router/upgrade`）改 import（`@remix-run/react` → `react-router`）；③ 构建层换包：`@remix-run/dev` → `@react-router/dev`，`remix vite:dev/build` → `react-router dev/build`，新增 `app/routes.ts` 与 `react-router.config.ts`；④ 接入 typegen（tsconfig `include` + `rootDirs`、`react-router typegen && tsc`）。风险点：v8 起基线抬高（Node 22.22+/Vite 7+/ESM-only）；`splitRouteModules` 默认开启改变 chunk 形态（回归依赖 chunk 对应关系的水合假设）；序列化语义已由 single fetch/turbo-stream 统一，残留的 `json()`/`SerializeFrom` 用法要清；自定义服务器的 `virtual:remix/server-build` 换成 RR 的对应虚拟模块。整体官方定位是 non-breaking 的「boring upgrade」。

**Q3：server bundle 与 client bundle 各自怎么裁剪？**
期望答案：client 侧三个层次——路由级 chunk（导航按 manifest 懒加载）、服务端导出剥离（`SERVER_ONLY_ROUTE_EXPORTS = loader/action/headers` 在构建期 `removeExports`）、RR7+ 的 `splitRouteModules`（clientLoader 与组件独立成 chunk）；配合 route-level CSS（Vite side-effect import）与 lazy route discovery 控制首屏清单。server 侧——依赖默认外置（`ssr.external` 清单），重依赖可按 `serverBundles` 拆部署单元，`ssr.noExternal` 用于强制内联有互操作问题的包；Docker 场景反过来用内联换 `node_modules` 体积。判断口诀：client 裁剪看「导航与水合要下载什么」，server 裁剪看「冷启动与镜像要装什么」。

**Q4：SSR 版 Remix 应用的 Docker 部署要注意什么？**
期望答案：① 两阶段构建，runtime 阶段 `npm ci --omit=dev`；② `NODE_ENV=production`（构建与运行都要）；③ server 依赖默认外置 → 镜像必须带生产 `node_modules`，或用 `ssr.noExternal` 内联换取更薄镜像；④ `.env` 不被 `remix serve` 加载（官方原文），secrets 走编排平台注入；⑤ 健康检查用资源路由（如 `/healthz`）配 `HEALTHCHECK`；⑥ client 产物与 server 产物解耦发布（`build/client` 可推 CDN）；⑦ 非 root 用户与优雅退出。加分点：说明 dev/prod 的构建差异（dev 是 `ssrLoadModule`，prod 是产物 import），CI 里用 `remix vite:build` 兜住「dev 正常 build 挂」的窗口。

**Q5：改了 loader，页面偶尔整页刷新而不是热更新，怎么排查？**
期望答案：先分三类。① loader **内容**变更本应走 HDR（数据重验证、不整页刷新）——若整刷，检查是否改动了路由的**导出集结构**（增删 loader/action/ErrorBoundary 会触发虚拟模块失效）；② 整刷常来自 RFR 边界：路由文件里加了杂项导出、组件匿名化、类组件、hooks 增删、解构键改名——按官方 HMR 讨论页清单对号；③ 依赖预构建窗口：新装依赖触发 pre-bundle 重跑，可能中断 HMR（`unstable_optimizeDeps` 缓解）。工具侧 `vite-plugin-inspect` 看模块图、`NODE_OPTIONS="--inspect-brk"` 调试插件。

**Q6：`serverDependenciesToBundle` 在 Vite 模式下去哪了？dev 正常、生产报 CJS 互操作错误怎么办？**
期望答案：对应 Vite 的 `ssr.noExternal`（Remix 插件自己维护 `ssr.external: ssrExternals` 清单）。排查路径：`publint` 验证包的 ESM 配置 → `npm why` 找到引入它的**直接依赖** → 把直接依赖加进 `optimizeDeps.exclude`（dev 期预构建问题）或 `ssr.noExternal`（server 构建内联）；互操作补丁用 `vite-plugin-cjs-interop`。指出「该问题多因依赖包 ESM 配置不规范」并给出 publint 这类工具链，比直接堆 `noExternal` 更像有经验的做法。

---

## 10. 参考资料

**Remix v2 官方文档（v2.remix.run，v2 版本线冻结文档）**

- Vite 指南（编译器对举、迁移清单、自定义服务器、bundle 分析）：<https://v2.remix.run/docs/guides/vite>
- Vite 插件配置（选项与默认值）：<https://v2.remix.run/docs/file-conventions/vite-config>
- Presets：<https://v2.remix.run/docs/guides/presets>
- HMR 与 React Fast Refresh 边界：<https://v2.remix.run/docs/discussion/hot-module-replacement>
- Future flags（含 Vite-only 标注与 Deprecations 清单）：<https://v2.remix.run/docs/start/future-flags>
- 依赖优化：<https://v2.remix.run/docs/guides/dependency-optimization>
- 环境变量：<https://v2.remix.run/docs/guides/envvars>
- SPA Mode：<https://v2.remix.run/docs/guides/spa-mode>
- `@remix-run/testing`（`createRemixStub`）：<https://v2.remix.run/docs/other-api/testing>
- Runtimes / Adapters / Templates：<https://v2.remix.run/docs/discussion/runtimes>

**React Router（RR7/8）官方文档**

- Route Module Type Safety（tsconfig 接线、typegen 命令）：<https://reactrouter.com/how-to/route-module-type-safety>
- Type Safety 解释（生成机制、7 个 Route 类型助手）：<https://reactrouter.com/explanation/type-safety>
- Presets（RR8 版）：<https://reactrouter.com/how-to/presets>
- `react-router.config.ts` API（`splitRouteModules` 默认 `true`、`routeDiscovery` 默认 lazy）：<https://reactrouter.com/api/framework-conventions/react-router.config.ts>
- RR 8.0.0 changelog（splitRouteModules 转正为顶层配置、v8 flags 默认化）：<https://reactrouter.com/8.0.0/changelog>
- RR 7.3.0 changelog（7.2.0 引入 `unstable_splitRouteModules` 的条目）：<https://reactrouter.com/7.3.0/changelog>

**版本与发布物**

- Remix v2 根 CHANGELOG（v2.7.0「Stabilized Vite Plugin」、v2.2.0 unstable、v2.12.0/2.13.0/2.13.1 optimizeDeps、v2.14.0/2.15.0 routeConfig）：<https://github.com/remix-run/remix/blob/v2/CHANGELOG.md>
- `packages/remix-dev/CHANGELOG.md`（v2 分支）：<https://github.com/remix-run/remix/blob/v2/packages/remix-dev/CHANGELOG.md>
- GitHub release remix@2.7.0（2024-02-20）：<https://github.com/remix-run/remix/releases/tag/remix@2.7.0>
- Remix v1.14.0 HMR/HDR 引入（#5259）：见 `packages/remix-dev/CHANGELOG.md` v1.14.0 条目
- Vite 环境变量（`VITE_` 前缀暴露语义）：<https://vitejs.dev/guide/env-and-mode>
- npm registry `@remix-run/eslint-config`（弃用声明）：<https://registry.npmjs.org/@remix-run/eslint-config>

**源码锚点（GitHub remix-run/remix tag `remix@2.17.5`）**

- 插件主体与配置/HMR 逻辑：`@remix-run/dev/packages/remix-dev/vite/plugin.ts#remixVitePlugin`（虚拟模块 `server-build`/`server-manifest`/`browser-manifest`/`hmr-runtime`/`inject-hmr-runtime`、`handleHotUpdate` 与 `remix:hmr` 事件、`SERVER_ONLY_ROUTE_EXPORTS`、`ssr: { external: ssrExternals }`）
- 服务端导出剥离：`@remix-run/dev/packages/remix-dev/vite/remove-exports.ts`
- server 外置清单：`@remix-run/dev/packages/remix-dev/vite/ssr-externals.ts`
- 构建编排：`@remix-run/dev/packages/remix-dev/vite/build.ts`；Cloudflare dev 代理：`@remix-run/dev/packages/remix-dev/vite/cloudflare-proxy-plugin.ts`
- RR7/8 对应：`@react-router/dev`（`packages` 结构同源），配置类型 `@react-router/dev/config#Preset/#Config`

**兄弟专题**：[Remix 常见面试题总结](summary.md)、[Remix 哲学与版本演进](philosophy-and-evolution.md)、[嵌套路由与资源路由](nested-routing-and-resources.md)、[loader 与 action 数据流](loader-action-data-flow.md)、[SSR、水合与流式渲染](ssr-hydration-and-streaming.md)、[HTTP 语义与缓存、会话](http-semantics-cache-sessions.md)、[Remix 与 Next.js 选型](remix-vs-nextjs-selection.md)、[SSR 与 Server Components（React 侧对照）](../react/ssr-and-server-components.md)

---

## 附：一页速记

**编译器与插件**

1. 两套编译器：Classic（esbuild + `remix.config.js`）vs Remix Vite（`vitePlugin` + `remix vite:build/dev`）；v2.2.0 unstable → **v2.7.0 稳定（2024-02-20）**，同批转正 SPA Mode（`ssr`）、server bundles、basename；RR7 起 Vite 是唯一编译器。
2. classic 的废弃没有版本条目：文档口径切换 + Vite-only 特性（`v3_singleFetch`/`v3_routeConfig`）编不了 + RR7 移除——别报具体废弃版本号。
3. `vite.config.ts` 关键项：`buildDirectory`（默认 `build`）、`serverBuildFile`（`index.js`）、`routes`、`ignoredRouteFiles`、`serverBundles`、`manifest`（默认 false）、`presets`、`future`；`serverDependenciesToBundle` → `ssr.noExternal`，`publicPath` → Vite `base`。
4. preset 只能填配置与校验配置（`Preset#remixConfig`/`remixConfigResolved`），用户配置永远最后合并压过 preset；2.17.5 无独立 `cloudflarePreset` 导出，Cloudflare 集成用 `cloudflareDevProxyVitePlugin`（放在 `remix()` 之前）。

**Dev 期**

5. `remix vite:dev` = Vite dev server 本体；服务端走 `ssrLoadModule("virtual:remix/server-build")`；`<LiveReload/>` 废弃，`<Scripts/>` 注入 Vite runtime；`installGlobals()` 补 Web 全局量（Node 20+ 可省）。
6. 五个虚拟模块：`server-build`/`server-manifest`/`browser-manifest`/`hmr-runtime`/`inject-hmr-runtime`。
7. HMR 保状态（RFR）；整页刷新清单：杂项导出、匿名/类组件、hooks 增删、解构键改名——路由文件只留约定导出与具名默认组件。
8. HDR：改 loader 内容 → 数据重验证不整页刷新；链路 = `handleHotUpdate` 比对路由元数据（hasLoader/hasAction…）→ 广播 `remix:hmr` → 客户端重验证；导出集增删才升级为虚拟模块失效。origin：v1.14.0 `unstable_dev`。

**Build 与部署**

9. `remix vite:build` = Rollup 双构建：`build/client`（assets + public 拷贝，可 CDN）+ `build/server/index.js`（`ssrEmitAssets`、`copyPublicDir:false`、`manifest:true`）。
10. server 依赖默认外置（`ssr.external` 清单）；`ssr.noExternal` 补丁；`serverBundles` 按路由分支拆部署单元（配 `manifest:true`）。
11. adapter = Request→Response 薄桥：`createRequestHandler({ build, getLoadContext })`；v2 家族 serve/express/node/cloudflare/vercel/netlify/architect → RR7/8：`react-router-serve`、`@react-router/{node,express,cloudflare}`。
12. Docker 五件事：两阶段构建、`NODE_ENV=production`、生产 `node_modules`（依赖外置）、`.env` 生产不加载（`remix serve` 不读）、资源路由健康检查。
13. SPA mode（`ssr:false`）：只要 `build/client`，保留 loader/action 架构（Client Data APIs），无服务端秘密；RR7.2+ 加 prerender + SPA fallback。

**分割与性能**

14. 客户端路由 chunk 懒加载；`loader/action/headers` 构建期被剥离（`remove-exports.ts`），meta/links 保留在客户端。
15. splitRouteModules：RR 7.2.0 unstable → 7.10.0 稳定 → **RR8 默认开启**（顶层配置项，`false`/`"enforce"`）——`clientLoader` 与组件独立成 chunk。
16. `unstable_optimizeDeps`（v2.12.0；2.13.0 短暂转正、2.13.1 回退）：dev 期自动依赖预构建，治 `504 Outdated Dependency`；只影响 development；RR7 起默认。排除用 `optimizeDeps.exclude` + `publint`/`npm why`。
17. lazy route discovery：v2 flag `v3_lazyRouteDiscovery` → RR8 `routeDiscovery` 默认 `mode:"lazy"`（清单走 `/__manifest`）。

**类型与配套**

18. v2 无 typegen：`useLoaderData<typeof loader>()` 推断；v2.14.0 unstable → v2.15.0 `v3_routeConfig` 稳定引入 `app/routes.ts`（default export），只是迁移后门。
19. RR7 typegen：执行 `routes.ts` 生成 `.react-router/types/**/+types/*.d.ts`；tsconfig `include` + `rootDirs`；`react-router typegen`（`--watch`）；7 个 Route 类型助手；params 精确化是核心收益。
20. 测试：v2 `@remix-run/testing#createRemixStub`（内存路由器）→ RR7/8 `react-router#createRoutesStub`；vitest 场景 `!process.env.VITEST && remix()`。
21. `@remix-run/eslint-config` 已弃用（「Will no longer be maintained in React Router v7」），lint 自组 typescript-eslint。
22. 环境变量：服务端 `process.env`（loader 不进 bundle）+ root loader 下发 `window.ENV`（官方推荐）；`VITE_` 前缀会被静态内联进客户端产物——只放公开值；Cloudflare 走 `context.cloudflare.env` + `.dev.vars`。

**一句话**

> Remix 的工程化答案可以压缩成一条链：**Vite 插件把编译期知识做成五个虚拟模块与一份路由元数据（dev 双模块图、HMR/HDR、build 双构建），adapter 再把产物桥接到任何能跑 Request/Response 的地方——把「哪些代码属于哪端、哪个 chunk 何时下载」说清楚，v2 与 RR7 的工程题就都落在同一套模型上。**

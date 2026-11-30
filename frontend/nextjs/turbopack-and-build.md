# 构建体系：Turbopack、SWC 与 React Compiler

> 一句话概括：Next.js 的构建体系是「命令分层（dev / build / start）+ 两个 Rust 工具（SWC 编译、Turbopack 打包）+ 一个可选编译器（React Compiler 自动 memo）」的组合；面试真正考的不是"会不会配置"，而是**版本归属、每个环节为什么快、哪里不兼容 webpack、缓存与指标的前提和代价**。

预计阅读时间：大约 65 分钟

所属主题：[Next.js 常见面试题总结](summary.md)

本文以 Next.js 16（2025-10-21 GA；官方支持策略中 16.x 为 Active LTS，写作时该线最新 minor 为 16.4，2026-10-06 发布）为基线，所有版本归属与性能数字均注明出处与口径。机制按「结论 → 机制 → 边界/代价 → 实践/追问」展开；React Compiler 的编译器本体机制不在这里重复，见 [React 性能优化：从 bailout 到 Compiler](../react/performance-optimization.md)。

---

## 0. 阅读路线

| 读者 | 建议阅读 | 关注点 |
| --- | --- | --- |
| 初级（1 年内） | 1.1~1.2、2.1、4.1、5.2、6.1、8 速记 | 三个命令各做什么、SWC/Turbopack 分工、时间线上每版带来什么 |
| 中级（1~3 年） | 全部，重点 1.3、2.3~2.5、3.1、5.3~5.5、6.2 | 为什么快、缓存与 CI 配置、分包逻辑、First Load JS 被移除的原因 |
| 高级（3 年+） | 3.2~3.6、4.2~4.4、5.6、6.3、7 | 增量计算模型、插件迁移成本、Rust Compiler、内存排查、monorepo |
| 选型/架构 | 1.3~1.4、2.2、3.4~3.5、5.4、6.2~6.3 | 与 Vite 心智对比、还必须用 webpack 的场景、度量体系、团队升级策略 |

目录：

1. 构建工具链全景：dev、build、start 与两个 Rust 工具
2. Turbopack：演进时间线与性能口径（版本归属必考）
3. Turbopack 架构：为什么快
4. React Compiler 集成
5. Bundle 优化工程实践
6. 构建产物与缓存策略
7. 高频追问集
8. 参考资料

---

## 1. 构建工具链全景：dev、build、start 与两个 Rust 工具

### 1.1 next dev / next build / next start 各做什么

**结论**：三个命令对应「开发期按需编译 → 生产期全量优化 → 运行期消费产物」三段；理解它们各自"不做"什么（dev 不 minify、start 不编译），是回答一切构建问题的关键前提。

| 命令 | 阶段 | 做什么 | 明确不做什么 | 依赖的产物 |
| --- | --- | --- | --- | --- |
| `next dev` | 开发 | 路由**按需编译**（打开哪个路由编译哪个）、Fast Refresh、类型错误提示 | 不做压缩、不做内容哈希 | `.next/dev/` 与 dev 缓存 `.next/dev/cache/turbopack` |
| `next build` | 构建 | 全量编译 → TypeScript 检查 → 收集页面数据 → 生成静态页 → 最终优化 | 不启动服务（16 起各步骤打印耗时） | 产出 `.next/`（见 6.1） |
| `next start` | 运行 | 用 Node 承载 `.next` 产物提供生产服务 | 不做任何编译 | 必须先 `next build` |

Next.js 16 起构建日志按步骤输出耗时（官方博客示例）：

```text
▲ Next.js 16 (Turbopack)
✓ Compiled successfully in 615ms        ← Turbopack 编译
✓ Finished TypeScript in 1114ms         ← 类型检查
✓ Collecting page data in 208ms         ← 收集页面配置与数据依赖
✓ Generating static pages in 239ms      ← 执行 SSG/ISR 预渲染
✓ Finalizing page optimization in 5ms   ← 收尾优化
```

这条日志本身就是面试素材：**「build 卡在哪一步」和「dev 慢」是完全不同的问题**——前者看这五行哪段最长（编译慢看 trace，静态页慢查 `generateStaticParams`/数据获取），后者看路由按需编译与缓存（见 3.2、6.2）。

**边界与代价**：dev 与 build 行为并非逐位一致——dev 不压缩、不哈希、按需编译，所以"dev 里快"从不构成"生产也快"的证据；性能结论必须回到生产构建或线上度量（见 5.5）。

### 1.2 SWC 与 Turbopack 的分工

**结论**：SWC 是**编译器**（单文件进、单文件出的 transform），Turbopack 是**打包器**（模块图、chunk、缓存编排）；两者都是 Rust 实现，但解决的是流水线上不同环节的问题。

| 维度 | SWC | Turbopack |
| --- | --- | --- |
| 定位 | Rust 编译器（对标 Babel + Terser） | Rust 增量打包器（对标 webpack） |
| 引入版本 | Next 12（2021-10）起取代 Babel（Terser 压缩 12 为 opt-in `swcMinify`，13 起默认） | Next 13（2022-10）以 alpha 引入，16 成为默认 |
| 职责 | JS/TS/JSX 编译、**minify**、模块替换类优化 | 模块图构建、按路由分包（chunking）、代码分割、持久缓存 |
| Next 12 博客口径 | Rust 编译 **17x faster than Babel**；压缩 **7x faster than Terser** | — |
| 可配置点 | — | 顶层 `turbopack` 键：`rules`（挂 webpack loaders）、`resolveAlias`、`resolveExtensions`、`root`（见 2.5） |
| 开关 | `turbopackMinify`：dev `false` / build `true` | — |

两者的衔接关系：Turbopack 负责把「哪些文件、以什么顺序、组成哪些 chunk」编排清楚；文件级 transform 既走内建编译链（TypeScript/JSX/CSS 等），也允许通过 `turbopack.rules` 挂载社区 webpack loader。minify 默认只在生产构建开启（dev 关闭，省 CPU）。Next 一些内建优化同样跑在这套构建链上——例如 `next/font` 在**构建期**完成字体自托管与预加载声明（机制见 [图片、字体与 Metadata](images-fonts-and-metadata.md)），不产生运行时请求。

**追问：用了 Turbopack 之后 SWC 还在吗？** 在。Turbopack 替代的是 webpack 的**打包**位置，编译/压缩仍是 SWC 系实现（Turbopack 自身也内置了大量 Rust 级 transform）；`turbopackMinify` 就是这一层的开关。

### 1.3 与 Vite/Rollup/esbuild 的心智对比

**结论**：Vite 的经典模型是 **esbuild（dev 依赖预构建）+ Rollup（生产构建）两段式**；Turbopack 的核心主张是**一套引擎同时服务 dev 与 build**（unified graph），并用增量计算把"改一个文件重算多少"压到最小。

| 维度 | Vite（经典两段式） | Turbopack | webpack |
| --- | --- | --- | --- |
| dev 策略 | 源码走浏览器原生 ESM，仅依赖用 esbuild 预打包 | **dev 也打包**，但按路由按需、增量进行 | 全量打包（dev） |
| build 引擎 | Rollup（社区正推进 Rust 的 Rolldown 一体化方向） | Turbopack（与 dev 同引擎） | webpack |
| 增量粒度 | dev 请求级（模块级失效重拉） | **函数级**（value cell，见 3.1）+ 持久化 | 文件级缓存（webpack 5 filesystem cache） |
| dev/build 行为差 | 两段式天然存在行为差异 | 同一张模块图，官方要求"dev 构建贴近生产" | 同引擎，但全量 |
| 大应用 dev 风险 | 原生 ESM 请求数爆炸（Turbopack 文档明确点名这一点） | 打包在 dev 内解决请求瀑布 | dev 全量慢 |
| 插件生态 | Rollup/Vite 插件体系 | **不兼容 webpack plugins**；loaders 经 `rules` 可用（见 3.4） | tapable 插件生态 |

Turbopack 官方文档给的四条"为什么"可以背下来：**Unified Graph**（client/server/edge 多环境共用一张图，避免多编译器拼装）、**Bundling vs Native ESM**（dev 也打包，避免大应用原生 ESM 的请求风暴）、**Incremental Computation**（多核并行 + 函数级缓存 + 落盘）、**Lazy Bundling**（只打包 dev server 实际请求到的部分）。

**边界与代价**：unified graph 换来一致性的同时，也把"dev 与 build 配置面统一"变成了硬约束——webpack 里能配的东西（plugins、复杂的 loader 管线）不能原样搬进来，这就是 3.4 的迁移成本。

**追问：Turbopack 为什么快（面试标准答案）？** 三层递进：① Rust + 多核并行（对比 JS 单线程瓶颈）；② **增量计算到函数级**——不是"缓存文件"，而是缓存编译过程中的中间结果（AST、导入导出元数据、chunk 信息），文件没变就一个字节都不重算（见 3.1）；③ **按需编译 + 持久化**——dev 只编译被请求的路由，跨进程重启还能从磁盘缓存恢复。对比 Vite：Vite 靠"dev 不打包"绕开打包成本，但代价是 dev/build 两段式行为差与大应用请求瀑布；Turbopack 选择"dev 也打包但打得起"。

### 1.4 边界：什么时候还必须用 webpack

**结论**：Next 16 保留 `--webpack` 退出通道，真实需要它的场景集中在**插件生态依赖**与**平台限制**两类，而不是"习惯问题"。

| 场景 | 原因 | 处置 |
| --- | --- | --- |
| 依赖 webpack plugins 的三方工具（旧版监控/PWA/分析插件等） | Turbopack 不支持 webpack 插件体系（见 3.4） | 升级到有 Turbopack 支持的版本，或 `next build --webpack` |
| `sassOptions.functions`（JS 函数参与 Sass 编译） | Rust 架构无法执行 JS 回调 | 官方明确：需用 webpack |
| Yarn PnP、`experimental.urlImports`、`experimental.esmExternals` | 官方列为 unplanned | 维持 webpack 或改依赖形态 |
| 无原生绑定的平台（FreeBSD、OpenBSD 等） | 回退到 WASM bindings，不支持 Turbopack | `--webpack` |

---

## 2. Turbopack：演进时间线与性能口径（版本归属必考）

### 2.1 演进时间线

**结论**：Turbopack 的版本归属是一条"先 dev 后 build、先 alpha 后默认"的四年长线，**每个状态变化对应一个明确的 Next.js 版本**——这是 Next 面试最高频的"版本题"。

| 版本 | 时间 | Turbopack 状态 | 关键内容 |
| --- | --- | --- | --- |
| Next 13 | 2022-10-25 | **alpha**（`next dev --turbo`） | "Rust-based successor to Webpack" 首次亮相；仅支持 dev；alpha 口径：updates 比 webpack 快 700x、比 Vite 快 10x，3000 模块应用启动 1.8s（webpack 16.5s、Vite 11.4s） |
| Next 15.0 | 2024-10-21 | **dev stable**（`--turbopack` 显式开启） | 官方口径（vercel.com 实测）：本地服务启动最高快 76.7%、Fast Refresh 最高快 96.3%、无缓存下首路由编译最高快 45.8% |
| Next 15.3 | 2025 | build **experimental**（`next build --turbopack`） | 打包器进入构建侧试验（Next 16 发布时引用的采纳数据即来自 15.3+：50% dev 会话、20% 生产构建已在用 Turbopack） |
| Next 15.5 | 2025 | build **beta** | `next lint` 同版弃用 |
| Next 16.0 | 2025-10-21 | **dev + build stable，默认 bundler** | 2–5× 更快生产构建、最高 10× 更快 Fast Refresh；文件系统缓存（beta）；自定义 webpack 配置使 `next build` 失败（见 3.5）；配置从 `experimental.turbopack` 上移到顶层 `turbopack` 键 |
| Next 16.1 | 2025-12-18 | dev 文件系统缓存 **stable 且默认开启** | 首路由编译：react.dev ~10×（3.7s→380ms）、nextjs.org ~5×（3.5s→700ms）、Vercel 内部大应用 ~14×（15s→1.1s）；Bundle Analyzer（experimental）；`next dev --inspect`；安装体积缩小 20MB |
| Next 16.2 | 2026-03-18 | 构建加速 + 200+ 修复 | dynamic imports 的 tree shaking、Server Fast Refresh、SRI、`postcss.config.ts`、内联 loader 配置 |
| Next 16.3 | 2026-08-03 | build 文件系统缓存 **stable 且默认开启** | dev 内存逐出（官方称 dev 内存占用最多降 90%）；build 缓存实测：nextjs.org ~2.3×（21s→9.2s）、vercel.com/geist ~5.5×（30s→5.5s）；experimental Rust React Compiler（见 4.2）；`import.meta.glob` |
| Next 16.4 | 2026-10-06 | lazy compilation、产物瘦身 | lazy server HMR（默认）；lazy dynamic imports（opt-in）；export mangling 与 CSS Module 类名缩短；Turbopack runtime 合并为共享单 chunk；磁盘缓存体积省 20–25%（Zstd）；React 19.3 |

**口径提醒**：表中每个"×倍"都有各自的基准对象（webpack？上一版？冷启动？带缓存？）和测试应用（vercel.com、nextjs.org、内部应用），**面试引用时必须带上这两项**。Next 13 的"700x"是 alpha 期特定微基准（HMR 更新），Next 16 的"2–5×"是生产构建整体口径——直接把它们混为一谈是典型的减分回答。

**追问：dev stable 与 build stable 为什么差了两年？** dev 的正确性半径小（编译错了刷新即恢复），build 产物直接上生产，还叠加 tree shaking、chunking、minify 等全量优化要逐项对齐 webpack 的行为（"dev builds that closely match production" 是官方列出的硬性要求）。

### 2.2 文件系统缓存：从 beta 到 dev/build 双 stable

**结论**：Turbopack 的持久化缓存分两条独立开关，**dev 缓存 16.1 默认开启、build 缓存 16.3 默认开启**；缓存放进 `.next` 目录，所以"CI 上有没有缓存"完全取决于你是否 restore 了 `.next/cache`（见 6.2）。

| 配置 | 路径 | 默认 | 版本归属 |
| --- | --- | --- | --- |
| `experimental.turbopackFileSystemCacheForDev` | `.next/dev/cache/turbopack` | `true` | 16.0 beta → **16.1 stable 默认开** |
| `experimental.turbopackFileSystemCacheForBuild` | `.next/cache/turbopack` | `true`（环境不保留 `.next/cache` 时应显式 `false`） | 16.0 beta → **16.3 stable 默认开** |

版本史（官方文档）：16.0 beta 双开关、16.1 dev 默认、16.3 build 默认；再往前，15.5 已在 canary 上以 experimental 形态试验持久化缓存。16.4 进一步把磁盘缓存体积压缩 20–25%（数据用 Zstandard、元数据保留 LZ4）。

**机制**：持久化的是 3.1 中的整套中间结果——依赖图、聚合图与 value cell 内容。重启 dev server 或开始下一次 build 时先读缓存再编译增量，因此冷/热差距巨大（16.1/16.3 实测口径见上表）。

**边界与代价**：① 缓存命中依赖「缓存目录被保留 + 输入一致」，容器化 CI 每次从干净层起步时**写缓存不读缓存，纯属浪费磁盘**，官方明确建议此时 `turbopackFileSystemCacheForBuild: false`；② 持久化引入了一整类缓存失效 bug 的风险面，官方工程博客（Inside Turbopack）自述文件系统缓存打磨超过一年才达到质量门槛——这也是"dev stable 到 build stable 拉长"的另一个原因。

### 2.3 lazy compilation：按需编译的两个层次

**结论**：「dev 只编译被请求的路由」从 Turbopack 第一天就是核心设计（Lazy Bundling）；16.4 把"按需"又推进了两步——**服务端模块更新也按需编译（默认开启）**、**客户端动态 import 可选按需编译（opt-in）**。

```mermaid
flowchart LR
    A["dev server 启动"] --> B["只建立路由清单<br/>不预编译全部模块"]
    B --> C{"浏览器请求路由 X？"}
    C -- "是" --> D["沿 X 的模块图增量编译<br/>只算缺失部分（active query）"]
    C -- "否" --> E["不编译<br/>（节省 CPU 与内存）"]
    D --> F["后续请求命中缓存<br/>仅增量重算变更"]
```

| 能力 | 版本 | 开关 | 语义 |
| --- | --- | --- | --- |
| 按路由 lazy bundling | 13 alpha 起 | 默认 | dev 只编译实际请求的路由，启动时间与内存随"访问过的路由"增长而非"全部路由" |
| **Lazy server HMR** | **16.4，默认开启** | 无开关 | 过去改一个共享 server 模块会触发本会话中访问过的所有页面的更新；16.4 起服务端更新只在**请求需要时**才编译与应用——浏览中的页面照常热更，没在浏览的路由等被再次请求 |
| **Lazy dynamic imports** | **16.4，opt-in** | `experimental.turbopackLazyDynamicImports: true` | 客户端 `import()`/`next/dynamic` 的代码默认仍在 dev 期提前编译；开启后仅在浏览器真正请求时编译，显著降低"还没用到的重组件"的首轮编译量 |

**边界与代价**：官方对 lazy dynamic imports 的原话是 **"Some `next/dynamic` imports are still compiled eagerly"**——静态 import 与动态 import 混在同一模块图里时，被静态引用的部分无法推迟；所以它是**编译量优化**，不改变运行时分包语义（分包语义见 5.2）。16.1 的"async import bundling 改进"（减少 dev 期 async import 产生的 chunk 数量）与 16.2 的"dynamic imports tree shaking"都在同一个方向上：动态 import 的处理从"粗粒度豁免"走向"参与全量优化"。

### 2.4 配置上移：experimental.turbopack → turbopack

**结论**：Next 16 把 Turbopack 配置从 `experimental.turbopack` **上移到顶层 `turbopack` 键**（升级指南列为配置位置变更），信号是"这是正式配置面而非实验开关"。

```ts
// next.config.ts —— Next 16 基线写法
import type { NextConfig } from 'next';

const nextConfig: NextConfig = {
  turbopack: {
    rules: {
      '*.svg': { loaders: ['@svgr/webpack'], as: '*.js' }, // webpack loaders 经 rules 挂载
    },
    resolveAlias: { underscore: 'lodash' },
    resolveExtensions: ['.mdx', '.tsx', '.ts', '.jsx', '.js', '.mjs', '.node', '.json'],
    // root: 模块解析根目录（monorepo 场景，见 6.3）
  },
};

export default nextConfig;
```

仍在 `experimental` 下的是运行行为开关：`turbopackFileSystemCacheForDev/ForBuild`（默认 `true`）、`turbopackGc`（默认 `false`，清理内存与持久缓存中的不可达工作）、`turbopackMemoryEviction`（16.3，依赖 dev 缓存，默认开启）、`turbopackLazyDynamicImports`（16.4，默认关闭）、`turbopackRustReactCompiler`（16.4，见 4.2）。构建输出行为项则由文档表格统一登记：`turbopackMinify`（dev `false`/build `true`）、`turbopackScopeHoisting`（dev 恒关/build `true`）、`turbopackModuleIds`（dev `named`/build `deterministic`）、`turbopackRemoveUnusedExports/Imports`（build `true`）。

**实践**：升级 codemod 会迁移 `experimental.turbopack`；自己改配置时注意两代写法并存会让"到底哪个生效"变成排查题——以顶层键为准。

---

## 3. Turbopack 架构：为什么快

### 3.1 Rust 增量计算：函数级缓存与 value cells

**结论**：Turbopack 的增量不是"文件级缓存"，而是**函数级**——内部每个编译函数的调用与它**实际读到的值**都被自动追踪，任何输入变化只重算"读过那个值的函数"，其余全部复用。

**机制**（官方工程博客 *Inside Turbopack: Building Faster by Building Less*）：

1. **value cell（`Vc<T>`）**：一切中间结果都存在"值单元"里——磁盘上的文件、AST、模块的导入导出元数据、chunk 聚类信息……读一个 cell 时，运行时把「当前正在执行的函数 + 它读过的所有 cell」记成依赖关系，官方类比是"电子表格单元格"，实现上借鉴了 SolidJS 信号、rust-analyzer/Ruff 的 Salsa、rustc query system、Adapton 等十余年研究积累；
2. **dirty 传播**：文件监听器发现源码变化 → 把"读过该文件 cell"的函数标记 dirty 入队 → 重算后更新下游 cell，**内容相等的 cell 更新直接跳过**，传播沿依赖图冒泡直到无受影响函数；
3. **需求驱动（demand-driven）**：dirty 函数**推迟到成为 active query 的一部分才重算**——dev 里 active query 是"当前打开的页面（热更）"，build 里是"对完整生产应用的请求"。所以 dev 期改一个没人引用的文件可能完全不触发编译；
4. **聚合图（aggregation graph）**：细粒度缓存意味着图上可能有数十万到百万级节点，"收集某子图全部报错/等它算完"这类全局查询不能裸遍历——Turbopack 维护一层层分辨率递减的聚合节点做汇总，牺牲精度换遍历速度。

```mermaid
flowchart TD
    A["文件系统监听：module.tsx 变更"] --> B["标记读过该 cell 的函数为 dirty"]
    B --> C{"是否属于 active query？<br/>（当前页面 / 生产构建请求）"}
    C -- "否" --> D["挂起：暂不重算"]
    C -- "是" --> E["重算函数 → 更新其产出 cell"]
    E --> F{"产出与旧值相等？"}
    F -- "是" --> G["下游跳过（传播终止）"]
    F -- "否" --> H["继续向下游传播 dirty"]
```

**边界与代价**：官方同样坦白代价——"Incremental computation can introduce significant complexity and opportunities for bugs. Caches require extra tracking and copies of data, adding both CPU and memory overhead."。粗粒度缓存（比如 GNU make 的文件级）数据量小、好理解，细粒度换来的是"编译时间正比于改动大小而非应用大小"，但内存与正确性成本由引擎承担——这正是 16.3 dev 内存逐出、16.4 `turbopackGc` 存在的原因（见 3.6）。

**追问：为什么 webpack 做不到函数级缓存？** webpack 的缓存挂在模块级（webpack 5 filesystem cache 缓存模块产物），而 Turbopack 的依赖关系是**运行时自动记录**的（读 cell 才记账），不依赖人手工声明规则依赖——手工声明"理论上最优，实践中必错"，这是官方博客的原话逻辑。

### 3.2 按路由编译与模块图差异

**结论**：webpack 构建的是**全程序静态模块图**（entry 出发一路展开到底），Turbopack 维护的是**按需激活的子图**——dev 由请求激活、build 由产物清单激活，两者共用同一张图与同一套缓存。

三个直接后果：

- **dev 启动成本与路由总数解耦**：3000 个模块的应用不必先编译 3000 个模块，先编译"首页用到的那些"（Next 13 博客的 1.8s 启动数字即来自这一设计）；
- **dev/build 行为一致性有图论基础**：不是"dev 模拟 build"，而是同一张 unified graph 换个激活范围——client/server/edge 环境差异也在图内建模，不需要 webpack 时代"多编译器实例 + 拼装"；
- **缓存跨会话有意义**：子图 + 持久化后，"上次会话编译过的路由"本次直接恢复（2.2），全量 webpack 缓存很难做到这点（模块图整体重构）。

**边界与代价**：按需意味着**首次访问新路由时才付编译成本**——冷启动数字漂亮，但"第一次打开某个深路由"仍有一次编译等待；缓存 miss（依赖树大改、CI 无缓存）时退化为接近冷编译。

### 3.3 插件体系：loaders 可以，plugins 不行

**结论**：Turbopack **支持 webpack loaders**（经 `turbopack.rules` 配置），**不支持 webpack plugins**——这是迁移成本的分水岭，因为 Next 生态里大量工具恰恰是以 plugin 形态接入的。

官方文档原话："Turbopack does not support webpack plugins. This affects third-party tools that rely on webpack's plugin system for integration. We do support webpack loaders. If you depend on webpack plugins, you'll need to find Turbopack-compatible alternatives or continue using webpack until equivalent functionality is available."

| 迁移项 | Turbopack 对应 | 成本 |
| --- | --- | --- |
| webpack loader（babel-loader、@svgr/webpack 等） | `turbopack.rules` 逐 glob 配置 | 低——多数 loader 原样可用（Babel 场景 16 起检测到 babel 配置自动启用） |
| webpack plugins（tapable 钩子生态） | **无对应物**；找 Turbopack 原生替代或留在 webpack | **高**——hooks 管线（compiler.hooks.*）整个不存在 |
| `webpack()` 配置函数 | `turbopack` 键（不识别 webpack 配置，见 3.5） | 中——逐项映射到 rules/resolveAlias |
| CSS/Sass 行为差异 | Lightning CSS：小数精度 5 位（webpack 10 位）、CSS Module 顺序按 JS import 顺序、Sass `~` 前缀不支持（可用 `resolveAlias: { '~*': '*' }` 平移） | 低但**隐蔽**——渲染层细微变化，靠视觉回归兜底 |
| `sassOptions.functions` | 不支持（Rust 无法执行 JS 回调） | 需要时留 webpack |

**边界与代价**：loader 虽可用，但每个 loader 仍是 JS 进程里的执行单元，Turbopack 默认用独立子进程承载它们（16.4 提供 `experimental.turbopackPluginRuntimeStrategy: 'workerThreads'` 尝试收敛进单进程）——**loader 越多，Rust 增量引擎的收益越被 JS 侧吃掉**，这是"配置了一堆自定义 loader 后 Turbopack 没那么快"的常见根因。

### 3.4 `--webpack` 退出路径与"build 失败"的设计

**结论**：Next 16 把默认切到 Turbopack 的同时，把「带着自定义 webpack 配置跑 Turbopack build」定义成**硬失败**——这是防止静默丢失配置的防御性设计，不是 bug。

升级指南原文：如果项目有自定义 webpack 配置，`next build`（默认 Turbopack）**会失败以防止误配置**，三条出路：

1. `next build --turbopack`：坚持 Turbopack，**忽略 webpack 配置**（适合确认配置已无用的场景）；
2. 完全迁移：把 webpack 配置逐项搬到 `turbopack` 键；
3. `next build --webpack`：整体退出，继续用 webpack 构建（可以 dev 用 Turbopack、build 用 webpack 的混合形态，但官方建议两端统一用 Turbopack）。

配套的好信息：16 起检测到 babel 配置文件会**自动启用 Babel**（此前直接报错退出）——降低老项目接入摩擦。还有一个高频坑：**你明明没写 webpack 配置却构建失败**，通常是某个插件在往配置里注入 `webpack` 字段（升级指南 "Good to know" 原话）——先定位注入方（老版本 `@sentry/nextjs` 是常客），升级或移除。

**边界与代价**：混合形态（dev Turbopack / build webpack）意味着 dev 与生产产物来自两套引擎，行为差异重新出现；长期正确的方向只有一条——迁移完配置后两端统一。

### 3.5 排查工具：trace 与内存

**结论**：Turbopack 时代的构建排查有两把尺——**trace（时间花在哪）** 与 **GC/逐出（内存花在哪）**；两者都是官方一等工具，不是社区 hack。

**trace**（本地开发指南）：

```bash
next dev --internal-trace            # 新版入口；旧版用 NEXT_TURBOPACK_TRACING=1 next dev
# 复现慢的操作（打开路由、改文件），然后停掉 dev server
# 项目根 .next-profiles/trace-turbopack.bin（旧版本在 .next 目录内）
npx next internal trace .next-profiles/trace-turbopack.bin
# 浏览器打开 https://trace.nextjs.org/ 查看（右上角可切 Aggregated / Spans）
```

trace 记录每个模块的编译耗时与相互关系、每个 transform 的分项耗时（旧版命令名为 `next internal turbo-trace-server`）。典型产出结论：barrel file 大包拖慢解析、某 loader 管线过重、某目录被意外重复编译。

**内存**：

| 工具/配置 | 版本 | 作用 |
| --- | --- | --- |
| `turbopackMemoryEviction`（experimental） | 16.3，默认开启 | 依赖 dev 磁盘缓存，把内存中已持久化的缓存**逐出**，官方称长会话 dev 内存最多降 90%；排查缓存问题时可关 |
| `turbopackGc`（experimental） | 16.4，默认 `false` | 更进一步：把**内存与持久缓存里都不可达**的工作清除，还能回收已删路由的旧缓存数据 |

**实践**：内存爆了先看三件事——是否 16.3+（有逐出）、dev 缓存是否被关（逐出依赖它）、`node_modules` 里是否有重复大依赖（用 5.4 的 analyzer 看，这不完全是 Turbopack 的问题）。

---

## 4. React Compiler 集成

### 4.1 开启方式与版本演进

**结论**：Next 16 起内置 React Compiler 集成为 **stable 但默认关闭**（opt-in）；16.3/16.4 有一条平行的 experimental Rust 实现路线。这是框架侧"能力就绪 ≠ 默认打开"的典型决策样本。

| 阶段 | 版本 | 状态 | 说明 |
| --- | --- | --- | --- |
| `experimental.reactCompiler` | Next 15 | experimental | 集成实验期 |
| `reactCompiler: true`（顶层键） | **Next 16（2025-10-21）** | **stable，默认关闭** | 随 React Compiler v1.0（2025-10-07）转正；需安装 `babel-plugin-react-compiler@latest` |
| experimental Rust React Compiler | **16.3 引入（experimental）** | experimental | `experimental.turbopackRustReactCompiler: true` + `reactCompiler: true`，编译直接在 Next.js/Turbopack 内完成，不经过 Babel |

```ts
// next.config.ts —— Next 16 基线
const nextConfig: NextConfig = {
  reactCompiler: true, // + npm i babel-plugin-react-compiler@latest
};
```

为什么默认关闭？官方原话：*"It is not enabled by default as we continue gathering build performance data across different application types. Expect compile times in development and during builds to be higher when enabling this option as the React Compiler relies on Babel."*——两个理由：构建性能数据还在收集，且当前集成依赖 Babel 管线、**开它有实打实的编译时间代价**。

### 4.2 与 babel-plugin-react-compiler 的关系：从 Babel 管线到 Rust 内置

**结论**：Next 的 stable 集成 = 把社区的 `babel-plugin-react-compiler` 接进构建管线（所以慢）；16.3 起的 experimental 路线 = **Rust 版编译器直接跑在 Turbopack 内**（绕过 Babel），这是"编译器下沉进打包器"的信号事件。

- **Babel 路线（stable）**：`babel-plugin-react-compiler` 作为 Babel 插件执行。React Compiler 官方要求该插件**最先执行**（需要原始源码信息做分析，机制见 [React 性能优化](../react/performance-optimization.md) 7.3）；Next 侧只负责把它编排进编译序列并处理产物，代价就是 Babel 管线本身的耗时；
- **Rust 路线（experimental，16.3 起）**：`experimental.turbopackRustReactCompiler: true` 时编译器"runs directly inside Next.js instead of through Babel"，并带一个快速检查跳过不需要优化的文件；官方 16.3 博客口径（以 v0 应用为测试对象）：dev **冷启动 -34%、热启动 -46%**。仍需与 `reactCompiler: true` 同时开启，状态是 experimental——生产跟随 stable Babel 路线，experimental 关注演进。

**边界与代价**：两条路线优化的是同一套语义（缓存槽数组 `_c`/`useMemoCache`），但实现进程不同；切换 experimental 路线前后应做一次产物 diff（React DevTools 的 Memo ✨ 徽标与 Profiler 复测，见 4.4），不要假设行为逐位一致。

### 4.3 对 Rules of React 的要求与 Next 侧实践

**结论**：编译器的前提是**组件遵守 Rules of React**（渲染纯、Hook 顺序稳定），违规组件会被**跳过优化**而不是编译出错；Next 侧的实践就是「lint 先行、渐进开启、度量收益」三步，机制细节不在这里重复。

| 步骤 | 动作 | 工具 |
| --- | --- | --- |
| ① 体检 | 开启 `eslint-plugin-react-hooks` 的 recommended 预设（Compiler 规则已并入），清理违规项 | ESLint（不需要装 Compiler） |
| ② 渐进开启 | `reactCompiler: true` 先在低风险目录/分支验证；healthcheck 统计可优化组件比例 | `npx react-compiler-healthcheck` |
| ③ 度量 | 同一交互前后对比：重渲染范围、热点组件耗时、构建时间变化 | React DevTools Profiler、`next build` 各步骤耗时（1.1）、5.4 的 analyze 快照 |

**追问：开了 Compiler 还要手写 memo 吗？** 新代码原则上不用（编译器插入等价缓存），存量热点在确认生效后可逐步移除；但「减少更新传播范围」的设计（Context 拆分、状态下放、虚拟列表）不归编译器管——完整论证见 [React 性能优化：从 bailout 到 Compiler](../react/performance-optimization.md) 7.5 与 9。

---

## 5. Bundle 优化工程实践

### 5.1 分包的骨架：server 图与 client 图

**结论**：App Router 的 bundle 模型由 `"use client"` 边界决定：**client bundle 只包含 client 图**——Server Components 及其依赖（数据库驱动、密钥库、重型后端库）永远不进客户端产物，这是 Next 体积优化与 webpack SPA 时代最本质的区别。

| 关注点 | 语义 |
| --- | --- |
| Server Component | 零客户端 JS；其 import 的重型依赖留在服务端 |
| Client Component | 进入 client bundle；从 server 组件 import 它 = 在边界处"下探" |
| 边界通信 | props 序列化（可序列化值），函数不能跨边界 |

路由级切分（layout/page/server 子树如何决定 chunk）与导航预取策略属于路由体系的范畴，见 [App Router 与导航](app-router-and-navigation.md)；本节只讲构建侧的抓手。

**实践**：体积问题先问"这块代码在图的哪一侧"——把交互逻辑以外的部分尽量留在 server 图，往往比任何 loader 级优化收益都大；剩下的 client 图问题再交给 5.2~5.4 的工具。

### 5.2 next/dynamic 与 React lazy：构建语义

**结论**：`next/dynamic` 与 `React.lazy` 都把目标模块**从引用方的初始 chunk 里拆出去**，运行时按需加载；差别是 `next/dynamic` 补齐了 SSR 语义与 Next 的加载约定。App Router 下 `ssr: false` 只允许出现在 Client Component 内——这是最高频的混淆点。

```tsx
'use client';
import dynamic from 'next/dynamic';

const HeavyChart = dynamic(() => import('./heavy-chart'), {
  loading: () => <p>Loading…</p>,
  // ssr: false —— App Router 中只能在 Client Component 里使用
});
```

| 点 | 结论 |
| --- | --- |
| 与 `React.lazy` 的关系 | `next/dynamic` 内部封装 lazy + Suspense，外加 SSR 语义处理 |
| `ssr: false` | 跳过服务端渲染该组件（涉及 `window` 的组件用）；**Server Component 中不可用**，需包在 Client Component 里 |
| 与 lazy compilation 的区别 | 分包是**运行时**按需加载（产物级）；16.4 的 lazy dynamic imports 是**编译期**按需编译（开发期 CPU 优化）——两者正交（见 2.3） |
| 16.2 相关变化 | dynamic imports 的 tree shaking 进入常规优化管线；dev 期 async import 的 chunk 生成更收敛 |

**边界与代价**：动态 import 不是免费的——运行时多一次网络请求与解析；被"静态 import + 动态 import 混用" defeating 是 analyzer 的高频发现（一个模块从 A 处 lazy、从 B 处静态引入，则它仍在初始 chunk 里），16.4 analyzer 用 "Initial + async paths" 标签直接暴露这类问题。

### 5.3 serverExternalPackages：服务端依赖外部化

**结论**：`serverExternalPackages` 让指定 npm 包**不进服务端打包产物**，运行时直接从 `node_modules` require——适合带原生绑定、动态 require 或自带插件体系的包（Prisma、sharp、各类 ORM/驱动）。

```ts
const nextConfig: NextConfig = {
  serverExternalPackages: ['prisma-driver-xyz'],
};
```

版本要点：**16.1 起 Turbopack 正确解析并外部化"传递依赖"**——此前只有直接依赖可靠，传递依赖可能被误打进产物造成版本冲突；16.1 博客原话是 "correctly resolves and externalizes transitive dependencies in serverExternalPackages without additional configuration"。

**边界与代价**：外部化 = 放弃对该包的打包优化（tree shaking 失效、部署产物必须带上 node_modules），换来兼容性与冷启动确定性；二者的部署侧权衡（standalone 产物、冷启动）见 [部署与运行时](deployment-and-runtimes.md)。

### 5.4 Bundle Analyzer：next analyze 与 agent skill

**结论**：16.1 起 Next 内置 **Turbopack Bundle Analyzer**（experimental，`next experimental-analyze`；后续版本转正为 `next analyze`），基于 Turbopack 模块图；16.4 加入快照 diff 与 AI agent skill。它**要求 Turbopack**（读的就是那张模块图），webpack 项目继续用 `@next/bundle-analyzer` 插件。

| 工具 | 版本 | 用法 | 产出 |
| --- | --- | --- | --- |
| 内建 Analyzer | 16.1（experimental） | `next experimental-analyze` | 交互 UI（本地服务）：按路由/环境（client/server）/类型过滤，treemap + **import chain 追溯**（点模块看"谁把它带进包里"） |
| 静态输出/快照 | `next analyze` 转正后（16.4 期） | `npx next analyze --output`（写入 `.next/diagnostics/analyze`）、`--snapshot before` | 供拷走对比；16.4 起快照自动保存，可直接 diff 优化前后 |
| 图数据导出 | 16.4 时代（ship-less-javascript 博客，2026-10-28） | `npx next analyze export --snapshot after > bundle-graph.jsonl`（可 `--route` 限定） | JSON Lines，喂给自己的脚本或 agent |
| **agent skill** | 16.4 | `npx skills add vercel/next.js --skill next-bundle-optimizer`，在 agent 里跑 `/next-bundle-optimizer`（默认只报告；`/next-bundle-optimizer fix` 才改代码） | agent 基于模块图/chunk 图做导入链追溯与最小割分析，找"可延迟的导入边界"、可迁移 RSC 的逻辑、重复版本依赖、tree shaking 失效点 |
| `@next/bundle-analyzer` | webpack 专用 | 包装 `next.config.js` + `ANALYZE=true next build` | 三个 HTML 报告页（无 Turbopack 模块图语义） |

16.4 交互增强：路由摘要首页（列出最大 client 路由）、按体量排序的表格视图、**critical render path 过滤**（隐藏 async 依赖，只看首屏必载）、快照 diff。官方在 v0 与 vercel.com 上用该 skill 清理了近 2MB 压缩 JS。

**实践路径**：`npx next analyze` → 按"最大 client 路由"排序 → 查 "Initial + async paths" 标签与解释不了的依赖 → 修（动态 import/下沉 server 图/升级重复依赖）→ `--snapshot` 前后对比 → 用 Profiler/CWV 复测真实用户指标。

### 5.5 First Load JS 指标为什么被移除（16）

**结论**：Next 16 **从 `next build` 输出中移除了 size / First Load JS 指标列**——不是"不再关心体积"，而是旧指标在 RSC 架构下**算不准**，宁可撤掉也不给假数据。

官方升级指南口径（原文）：这些指标"inaccurate in server-driven architectures using React Server Components. Both our Turbopack and Webpack implementations had issues, and disagreed on how to account for Client Components payload"——Turbopack 与 webpack 两套实现连口径都互相不一致；最有效的度量改用 Chrome Lighthouse、Vercel Analytics 等**聚焦 Core Web Vitals 与实际下载资源体积**的工具。

| 旧指标 | 问题 | 替代 |
| --- | --- | --- |
| Size / First Load JS（构建期静态估算） | RSC 下"路由的客户端负载"与静态估算模型对不上；两套打包器口径打架 | ① `next analyze`（真实模块图/路由视角）；② Lighthouse / CWV（真实下载与体验）；③ 部署平台 Analytics |

**追问：没有 First Load JS 表格了，怎么在 PR 上看体积回归？** 用 5.4 的快照 diff（`--snapshot before/after`）替代表格列；体积结论最终以 CWV 与真实下载量为准——"构建期估算"让位于"真实度量"是这一变化的本质。

### 5.6 产物瘦身：16.4 的 export mangling 与类名缩短

**结论**：16.4 起两项默认开启、无配置的瘦身——**export mangling**（缩短连接模块的内部导出名）与 **CSS Module 生产类名缩短**（HTML/JS/CSS 三处一起变小）；配套把 Turbopack runtime 收进**单 chunk 跨路由共享**，提升缓存命中率。

```ts
// app.module.css
.title { color: red; }
// 生产构建类名（示意）：16.4 前类似 Title_title__hash 较长，16.4 起生成更短类名
// dev 保持长类名，便于调试定位
```

| 项 | 版本 | 开关 | 说明 |
| --- | --- | --- | --- |
| export mangling | 16.4 | 默认，无配置 | 缩短模块间连接用的内部导出名，减小 bundle |
| CSS Module 类名缩短 | 16.4 | 默认，无配置 | 生产缩短、**开发保持长类名**（调试友好） |
| Turbopack runtime 共享单 chunk | 16.4 | 默认 | 跨路由共享 runtime，下载更小、缓存命中更好 |
| 磁盘缓存压缩 | 16.4 | 默认 | Zstd + 元数据 LZ4，缓存体积省 20–25% |
| `turbopackMinify` / `turbopackScopeHoisting` / `turbopackRemoveUnusedExports` | — | dev `false`/build `true` | minify（SWC）、作用域提升、无用导出剔除在生产默认开启 |

**边界与代价**：类名缩短意味着**生产 DOM 与样式表中类名不可预测**——依赖生成类名写 CSS 选择器（`:global` 之外的 hack）、E2E 测试用类名定位元素的做法会碎；`turbopackModuleIds` build 默认 `deterministic` 保证产物可复现缓存，但改动 import 结构仍可能引发哈希变化。

---

## 6. 构建产物与缓存策略

### 6.1 `.next` 目录概览

**结论**：`.next` 同时装着「产物」与「缓存」，两类内容的正确处置完全不同——**产物按次构建重建，缓存（`.next/cache`）跨构建增值**；CI 上缓存 `.next/cache` 而不是缓存整个 `.next` 是最常见误区。

| 路径 | 内容 | CI 处置 |
| --- | --- | --- |
| `.next/server/` | 服务端产物（SSR/Route Handlers 的编译结果） | 不缓存（每构建重建） |
| `.next/static/` | 客户端静态资源（带内容哈希） | 不缓存 |
| `.next/cache/` | **跨构建缓存**：`turbopack`（build fs cache）、图片优化缓存等 | **必须缓存/restore** |
| `.next/dev/` | dev 产物与 dev 缓存（`.next/dev/cache/turbopack`） | 不进 CI（本地开发域） |
| `.next/diagnostics/analyze` | analyze 静态输出/快照 | 按需留存 |
| `.next/types` 等辅助目录 | 路由类型等生成物 | 不缓存 |

目录布局随版本演进（16 系新增 dev/diagnostics 等），上表只列本文涉及的关键路径；以当版产物为准。

### 6.2 CI 缓存：`.next/cache` 必须显式 restore

**结论**：构建缓存在 `.next/cache`，**CI 不主动 restore 它就永远冷启动**——Next 会报 "No Cache Detected"，16.3 起 build 缓存默认开启的价值也就拿不到。

```yaml
# GitHub Actions（官方指南示例，actions/cache@v4）
- uses: actions/cache@v4
  with:
    path: |
      ~/.npm
      ${{ github.workspace }}/.next/cache
    key: ${{ runner.os }}-nextjs-${{ hashFiles('**/package-lock.json') }}-${{ hashFiles('**/*.js', '**/*.jsx', '**/*.ts', '**/*.tsx') }}
    restore-keys: |
      ${{ runner.os }}-nextjs-${{ hashFiles('**/package-lock.json') }}-
```

key 同时混入锁文件与源码哈希：依赖变了全量换缓存，源码变了在 `restore-keys` 前缀下**部分命中**（Turbopack 只重算失效部分，正是增量计算+持久化的组合拳）。CircleCI/Travis/GitLab/Azure/Jenkins 等平台的配置在官方 CI 指南里都有对应示例，模式统一：**缓存路径加 `.next/cache`**。

**边界与代价**：① 环境从不保留 `.next/cache`（一次性容器）→ 显式 `turbopackFileSystemCacheForBuild: false`，别白写缓存；② 缓存 key 只带锁文件不带源码 → 依赖未变时源码改动也能命中旧缓存增量重算，这是收益来源，但**缓存损坏/内容过期**类疑难杂症的解法都是清缓存重跑；③ Vercel 平台自动配置，无需手动管理。

### 6.3 Monorepo 与增量构建

**结论**：monorepo 下两件事决定成败——**模块解析根（`turbopack.root`）**与**缓存分层（Turborepo 管任务级、Turbopack 管编译级，互补不重叠）**。

| 层 | 工具 | 缓存对象 | 失效粒度 |
| --- | --- | --- | --- |
| 任务级（build/test/lint 各包任务） | Turborepo | 任务输入哈希 → 产物 | 包/任务 |
| 编译级（包内 `next build` 内部） | Turbopack fs cache | 函数级中间结果（`.next/cache`） | 模块/函数 |

要点：

- **`turbopack.root`**：Turbopack 以根目录为模块解析边界，根目录外的文件不解析。monorepo 里 workspace 包在应用目录之外时，需要把根指向上层（或用 16.4 的 `experimental.turbopackAdditionalRoots` 声明 symlink 额外根，如 pnpm 全局虚拟 store 目录）；
- **CI 布局**：多应用 monorepo 给每个应用的 `.next/cache` 分别配缓存路径，并用 `restore-keys` 允许部分命中；Turborepo 的远程缓存先决定"这个应用要不要 build"，Turbopack 缓存再决定"build 内部算多少"——两层各自命中才有完整收益；
- **边界**：跨包改动（比如 UI 库发版）会击穿依赖它的应用缓存，增量收益集中在"应用内部改动"的常见路径上。

---

## 7. 高频追问集

**Q1：Turbopack 为什么快？和 Vite 的本质区别？**
期望答案：Rust 多核并行是表层，核心是**函数级增量计算**（value cell 自动记账，文件级缓存做不到）+ **按需编译**（dev 只编译被请求的路由）+ **持久化**（16.1/16.3 dev/build 双 stable，跨会话恢复）。与 Vite 的本质区别：Vite dev 用原生 ESM + esbuild 预构建、build 换 Rollup（两段式，行为有差，大应用有请求风暴）；Turbopack 一套引擎统一 dev/build（unified graph），"dev 也打包但打得起"。

**Q2：什么时候还必须用 webpack？**
期望答案：依赖 webpack plugins（tapable 钩子体系）的三方工具、`sassOptions.functions`、Yarn PnP/`urlImports`/`esmExternals`（官方 unplanned）、无原生绑定平台（WASM 回退不支持 Turbopack）。注意"自定义 webpack 配置会让 `next build` 直接失败"是防御性设计，三条出路：`--turbopack` 忽略配置、迁移到 `turbopack` 键、`--webpack` 退出。

**Q3：React Compiler 开了还要手写 memo 吗？**
期望答案：新代码原则上不写（编译器自动插入等价 useMemo/useCallback/memo）；前提是遵守 Rules of React，违规组件被跳过。但 Compiler 只管"值/组件级缓存"，Context 拆分、状态下放、虚拟列表这类"减少传播范围"的设计仍需人工；且 Next 16 集成走 Babel 管线，**编译时间会变长**，默认 opt-in。机制见 [React 性能优化](../react/performance-optimization.md)。

**Q4：构建内存爆了怎么查？**
期望答案：① 确认 ≥16.3（dev 内存逐出，官方称最多降 90%；逐出依赖 dev fs cache，别把它关了）；② `npx next internal trace` 看编译热点（barrel file、loader 管线）；③ `next analyze` 找重复版本大依赖（很多"内存高"其实是依赖问题不是引擎问题）；④ 16.4 的 `turbopackGc` 清理内存与持久缓存中的不可达工作；⑤ CI 场景注意 build worker 数量与容器内存配额（16.1 起构建日志会打印 worker 线程数）。

**Q5：First Load JS 没了，体积怎么管？**
期望答案：16 移除构建输出的 size/First Load JS 是因为 RSC server-driven 架构下估算不准、两套打包器口径不一致。替代：`next analyze`（真实模块图 + 快照 diff）管"包里有什么"，Lighthouse/CWV/Analytics 管"用户实际下载多少与体验"。

**Q6：Turbopack 的文件系统缓存和 Turborepo 缓存什么关系？**
期望答案：互补不重叠——Turborepo 缓存**任务级**（输入哈希命中则跳过整个 build），Turbopack 缓存**编译级**（任务真的要跑时，内部只算增量）。CI 两者都要配：Turborepo 远程缓存 + `.next/cache` 的 restore。

**Q7：dev 快就代表生产快吗？**
期望答案：不。dev 不 minify、按需编译、有缓存加持；生产数字要用生产构建（2–5× 口径的对照物是 webpack build）与线上 CWV 验证。dev/build 行为差还包括：类名长度（16.4 生产缩短）、`turbopackMinify`/`ScopeHoisting` 只在生产开启。

**Q8：升级 Next 16 后 build 报"发现 webpack 配置"失败，但我没写 webpack 配置？**
期望答案：某个依赖/插件在向 next.config 注入 `webpack` 字段（升级指南 Good to know 场景）。先找注入方升级（如旧版监控 SDK），或临时 `--webpack` 退出；不要用 `--turbopack` 硬压——那会静默丢掉注入方想要的行为。

**Q9：lazy compilation 会让用户请求变慢吗？**
期望答案：16.4 的 lazy server HMR 只作用于 **dev**（更新按请求编译，生产构建不受影响）；lazy dynamic imports 也是 dev 编译量优化，且官方注明部分 next/dynamic 仍会提前编译。生产运行时的按需加载语义仍由代码分割（5.2）决定，两者别混。

**Q10：React Compiler 的 Rust 实现和 Babel 插件是什么关系？**
期望答案：同一优化语义的两条实现路线——stable 路线把 `babel-plugin-react-compiler` 接进 Babel 管线（可靠但有编译时间代价）；experimental 路线（16.3 起 `turbopackRustReactCompiler`）让 Rust 版编译器直接跑在 Next.js/Turbopack 内，dev 冷启动 -34%、热启动 -46%（16.3 博客口径，测 v0），尚未默认。

---

## 8. 参考资料

- 官方博客：
  - [Next.js 16](https://nextjs.org/blog/next-16)（2025-10-21：Turbopack stable/默认、2–5× builds、10× Fast Refresh、fs cache beta、React Compiler stable、turbopack 键上移、Node 20.9+）
  - [Next.js 16.1](https://nextjs.org/blog/next-16-1)（2025-12-18：dev fs cache stable、Bundle Analyzer、`--inspect`、serverExternalPackages 传递依赖）
  - [Turbopack: What's New in Next.js 16.2](https://nextjs.org/blog/next-16-2-turbopack)（2026-03-18：dynamic imports tree shaking、Server Fast Refresh、SRI）
  - [Turbopack: What's New in Next.js 16.3](https://nextjs.org/blog/next-16-3-turbopack)（2026-08-03 stable：内存逐出 90%、build fs cache 默认、experimental Rust React Compiler）
  - [Next.js 16.4](https://nextjs.org/blog/next-16-4)（2026-10-06：lazy compilation、export mangling/类名缩短、React 19.3、bundle analyzer 与 agent skill）
  - [Ship less JavaScript in Next.js with your AI agent](https://nextjs.org/blog/ship-less-javascript-with-ai)（2026-10-28：next-bundle-optimizer、next analyze export）
  - [Inside Turbopack: Building Faster by Building Less](https://nextjs.org/blog/turbopack-incremental-computation)（2026-01-20：value cells、聚合图、持久化）
  - [Turbopack Dev is Now Stable](https://nextjs.org/blog/turbopack-for-development-stable)（2024-10-21：dev stable 口径）
  - [Next.js 13](https://nextjs.org/blog/next-13)（2022-10-25：Turbopack alpha 引入）
- 官方文档：
  - [Turbopack API Reference](https://nextjs.org/docs/app/api-reference/turbopack)（统一图/增量/按需、turbopack 键、webpack plugins 边界、版本史）
  - [Turbopack FileSystem Caching](https://nextjs.org/docs/app/api-reference/config/next-config-js/turbopackFileSystemCache)（两条缓存开关、路径、版本史）
  - [How to optimize your local development environment](https://nextjs.org/docs/app/guides/local-development)（trace：`--internal-trace`、`npx next internal trace`、trace.nextjs.org）
  - [CI Build Caching](https://nextjs.org/docs/app/guides/ci-build-caching)（`.next/cache`、各 CI 平台示例）
  - [Optimizing package bundling](https://nextjs.org/docs/app/guides/package-bundling)（`npx next analyze`、`--output`/`--snapshot`、`@next/bundle-analyzer`）
  - [Upgrading to version 16](https://nextjs.org/docs/pages/guides/upgrading/version-16)（webpack 配置 build 失败三出路、turbopack 键上移、First Load JS 移除原因）
  - [Support Policy](https://nextjs.org/support-policy)（16.x Active LTS、15.x Maintenance LTS）
- 兄弟专题：[Next.js 常见面试题总结](summary.md)、[App Router 与导航](app-router-and-navigation.md)、[图片、字体与 Metadata](images-fonts-and-metadata.md)、[部署与运行时](deployment-and-runtimes.md)、[React 性能优化：从 bailout 到 Compiler](../react/performance-optimization.md)

---

## 附：一页速记

**工具链**
1. `next dev` 按需编译不压缩；`next build` 五步（编译→TS→收集页面数据→生成静态页→收尾优化）；`next start` 只消费 `.next` 产物。
2. SWC 管编译/压缩（12 起取代 Babel/Terser：17x/7x，Next 12 博客口径）；Turbopack 管打包/分包/缓存（13 引入、16 默认）。
3. Turbopack 四条为什么：unified graph、dev 也打包、函数级增量、按需编译；对比 Vite：两段式（esbuild+Rollup）有行为差与请求风暴。

**时间线（版本归属）**
4. 13 alpha（2022-10）→ 15 dev stable（2024-10）→ 15.3 build experimental → 15.5 build beta → **16 dev+build stable 且默认（2025-10-21）**。
5. 缓存：16.1 dev fs cache stable 默认开（`.next/dev/cache/turbopack`）→ 16.3 build 默认开（`.next/cache/turbopack`）；CI 必须 restore `.next/cache`。
6. 16.3 内存逐出（dev 内存最多 -90%）；16.4 lazy server HMR（默认）+ lazy dynamic imports（opt-in）+ export mangling/类名缩短。
7. 性能数字必须带对照物：16 口径 2–5× builds、10× Fast Refresh；13 的 700× 是 alpha 微基准，别混用。

**架构与边界**
8. value cell 自动记账：读过才记依赖，dirty 需求驱动重算，产出相等即终止传播；聚合图解决百万级节点查询。
9. webpack loaders 可经 `turbopack.rules` 挂载；**webpack plugins 不支持**——迁移成本的分水岭；`sassOptions.functions`、Yarn PnP 留 webpack。
10. 自定义 webpack 配置 → `next build` 硬失败（防静默丢配置）；出路三条：忽略/迁移/`--webpack`。
11. 排查：`next dev --internal-trace` → `npx next internal trace <file>` → trace.nextjs.org；内存先看逐出/GC 与重复依赖。

**React Compiler 与 Bundle**
12. Next 16 `reactCompiler: true`（stable、opt-in、默认关，Babel 管线有编译代价）；16.3 起 experimental Rust 版（dev 冷启动 -34%/热启动 -46%）；前提 Rules of React，违规组件被跳过。
13. client bundle 只含 client 图；`ssr: false` 只能在 Client Component；serverExternalPackages 外部化服务端依赖（16.1 起含传递依赖）。
14. 度量：`next analyze`（16.1 以 `experimental-analyze` 引入、后转正，模块图 import chain）→ 快照 diff → CWV 收口；First Load JS 指标 16 移除——RSC 下算不准，让位于真实度量。

**一句话**
> Next.js 构建体系的全部考点，都指向一个判断框架：**这条流水线的每一环（编译、打包、缓存、度量）由谁负责、从哪个版本开始、前提与代价是什么**——SWC 换来了编译速度但保留了 Babel 逃生门，Turbopack 换来了增量与统一但放弃了 webpack 插件生态，React Compiler 换来了自动 memo 但把编译时间与 Rules of React 的纪律摆上了台面。

# 请求处理链：proxy、middleware 与 Route Handlers

> 一句话概括：Next.js 把「一条 HTTP 请求进来之后、业务路由执行之前」的拦截层收敛为一个 `proxy.ts`（Next 16 起由 `middleware.ts` 改名而来，固定跑在 Node.js runtime），把「对外端点」收敛为 `route.ts`；理解这条链的执行顺序、每一段的能力边界与成本，是回答「鉴权放哪、CORS 放哪、A/B 放哪、API 层怎么写」这类工程题的地基。

预计阅读时间：大约 60 分钟

所属主题：[Next.js 常见面试题总结](summary.md)

本文以 Next.js 16（2025-10-21 GA，Active LTS 为 16.4.x，截至 2026-11-30 检索）为基线，版本归属单独标注：middleware 可直接返回响应体（13.1）、Route Handlers 引入（13.2）、middleware 的 Node.js runtime 实验性（15.2）与转正（15.5）、`params` 变 Promise 与 GET Route Handler 默认不缓存（15.0）、`request.geo`/`request.ip` 移除（15.0）、`proxy` 改名 + Node.js 默认（16.0）、Build Adapters stable（16.2）、Edge Route Handler cookie 内部头泄漏修复（16.4.5 / 15.5.29，2026-11-03）。每个机制按「结论 → 机制 → 边界/代价 → 实践/追问」展开；缓存语义只做接口级简述，机制深挖见 [缓存系统](caching-system.md)。

---

## 0. 阅读路线与目录

| 读者 | 建议阅读 | 关注点 |
| --- | --- | --- |
| 初级（1 年内） | 1.1、2.1~2.2、3.1、5.1~5.2、8 | 一条请求怎么走、proxy 怎么迁移、route.ts 怎么写 |
| 中级（1~3 年） | 全部，重点 1.2~1.3、3.2~3.4、4、5.4~5.5 | 执行顺序、matcher 与成本、四种典型模式、缓存语义、与 Server Action 分工 |
| 高级（3 年+） | 2.3~2.4、6、7、8 | 改名与换运行时的深层原因、Edge 现状、安全案例与升级纪律 |
| 选型/架构 | 1.3、2.4、4.5、5.5、6.3 | 中间件层 vs 业务层职责划分、端点层选型、边缘部署与第三方平台适配 |

目录：

1. 请求生命周期全景
2. middleware.ts → proxy.ts：Next 16 的重点变更
3. proxy 的能力与边界
4. 典型模式与分层原则
5. Route Handlers：App Router 的端点层
6. Edge Runtime 参考
7. 安全案例：`x-middleware-set-cookie` 内部头泄漏
8. 高频追问集
9. 参考资料
10. 附：一页速记

---

## 1. 请求生命周期全景

### 1.1 一条请求的完整旅程

**结论**：App Router 下一条进入 Next.js 服务器的请求，先经过可选的 `proxy.ts` 拦截层，再按 URL 形态分流——页面请求交给 Server Components 渲染、端点请求交给 `route.ts`；proxy 对每条被 matcher 命中的请求都执行一次，是整条链上「最早运行的业务代码」。

```mermaid
flowchart LR
    C["客户端请求"] --> P["proxy.ts<br/>（可选，Node.js runtime）"]
    P -->|"redirect / rewrite / 直接返回 Response"| C
    P -->|"NextResponse.next() 放行<br/>（可注入请求头、改写 cookie）"| R{"按路径解析路由"}
    R -->|"页面路由 page / layout"| SC["Server Components 渲染<br/>→ HTML + RSC Payload"]
    R -->|"route.ts"| RH["Route Handler<br/>GET / POST / ..."]
    R -->|"'use server' 的 Server Function"| SF["POST 到定义处所在路由<br/>（不是独立路由）"]
    SC --> C
    RH --> C
    SF --> C
```

**机制**（三个要点）：

- **proxy 是可选的**：没有 `proxy.ts` 的项目直接从路由解析开始；有则每条被 matcher 命中的请求都先过它；
- **渲染与端点共用同一个 HTTP 入口**：页面请求（HTML / RSC Payload）、`route.ts`、Server Function 都走同一个服务器进程。Server Function 并不是独立路由——它是对「定义处所在路由」的 POST（官方文档口径），因此 matcher 排除某条路径时，该路径上的 Server Function 调用也会一起被 proxy 跳过；
- **proxy 的输出只有三种**：改写请求继续走（`next()`）、把请求改道（`redirect()` / `rewrite()`）、自己直接回答（返回 `Response`）。

路由解析与 RSC 渲染的整体机制见 [App Router 与导航](app-router-and-navigation.md)；Server Function 的网络边界与安全模型见 [SSR 与 Server Components（React 主题）](../react/ssr-and-server-components.md)，本文不重复展开。

### 1.2 proxy 在执行顺序中的位置

**结论**：proxy 排在 `next.config` 的静态 `headers` / `redirects` 之后、文件系统路由之前——配置文件能解决的别用 proxy，这是官方入门文档的明确建议（"For simple redirects, consider using the redirects configuration in next.config.ts first"）。

| 次序 | 环节 | 说明 |
| --- | --- | --- |
| 1 | `next.config` 的 `headers` | 静态响应头，无逻辑 |
| 2 | `next.config` 的 `redirects` | 静态重定向表 |
| 3 | **proxy.ts** | 唯一可写代码的拦截层 |
| 4 | `beforeFiles` rewrites | |
| 5 | 文件系统路由（`public/`、`_next/static/`、`pages/`、`app/`） | |
| 6 | `afterFiles` rewrites | |
| 7 | 动态路由（`/blog/[slug]`） | |
| 8 | `fallback` rewrites | |

**边界与代价**：`skipTrailingSlashRedirect` 与 `skipProxyUrlNormalize`（16 起由 `skipMiddlewareUrlNormalize` 改名，两开关均为 13.1 引入）存在的理由正在于此——Next 默认对 URL 做尾斜杠重定向与归一化，想让 proxy 全权接管 URL 语义时需要显式关闭（例如 `skipProxyUrlNormalize: true` 可让 `/_next/data/build-id/hello.json` 保持原样、不被归一化成 `/hello`）。

### 1.3 与 API Routes、Express 中间件的定位对比

**结论**：三者回答三个不同的问题——Pages Router API Routes 是「端点怎么写」，Express 中间件是「请求管道怎么串」，proxy 是「框架级、每请求一次的网络边界钩子」；Next 16 用改名主动切断了第三者与第二者的语义混淆。

| 维度 | Pages Router API Routes（`pages/api/*.ts`） | Express 中间件 | proxy（Next 16） |
| --- | --- | --- | --- |
| 定位 | 每文件一个端点（Node `req`/`res`） | 请求处理管道的一节，可叠任意多层 | 全应用唯一、框架调度的前置钩子 |
| 数量与组织 | 任意多个文件 | `app.use` / router 级任意叠加 | 每项目一个文件（可拆模块 import 汇总） |
| 执行时机 | 命中路由后 | 进入对应处理器前，按注册顺序 | 渲染 / 端点解析前，每条被命中的请求一次 |
| 控制流 | 无管道概念 | `next()` 串联，可不调用以短路 | 返回值驱动：`next()` / `redirect()` / `rewrite()` / 直接 `Response` |
| 运行时 | Node.js | Node.js | **Node.js（固定，不可配置）**；旧 `middleware.ts` 可选 Edge（废弃中） |
| 完整 Node API | 是 | 是 | 是（16 起默认 Node）；Edge 时代只有 Web API 子集 |
| 演进状态 | Pages Router 仍在维护；App Router 用 Route Handlers（13.2 起） | 不变 | `middleware.ts` 废弃，`proxy.ts` 为现行约定 |

**一句话**：proxy 不是「框架里的 Express 中间件」——它没有链、没有 `next(error)`、每个应用只有一份；把 Express 的心智模型（层层叠加、顺序即逻辑）套在它上面，正是官方要用改名纠正的认知。

---

## 2. middleware.ts → proxy.ts：Next 16 的重点变更

### 2.1 结论：改了什么

| 变更项 | 16 之前（middleware） | 16 起（proxy） |
| --- | --- | --- |
| 文件名 | `middleware.ts`（项目根或 `src` 下，与 `app`/`pages` 同级） | `proxy.ts`；`middleware.ts` 仍可用但**已废弃**——官方原话 "will be removed in a future version" |
| 导出函数 | `middleware`（或 default export） | `proxy`（或 default export）；类型简写 `NextProxy` 可同时推导 `NextRequest` 与 `NextFetchEvent` 两个参数 |
| 运行时 | Edge 默认（历史上）→ 15.2 起 Node 实验性 → 15.5 转 stable | **Node.js 默认**；`runtime` 配置项不可用——"Setting the runtime config option in Proxy will throw an error" |
| 配置开关 | `skipMiddlewareUrlNormalize` | 改名 `skipProxyUrlNormalize`（语义不变） |
| 迁移工具 | — | `npx @next/codemod@canary middleware-to-proxy .`（改文件名 + 函数名，逻辑不动） |

官方口径（Next 16 博客原文）：

> "`proxy.ts` replaces `middleware.ts` and makes the app's network boundary explicit. `proxy.ts` runs on the Node.js runtime." —— 理由是 "Clearer naming and a single, predictable runtime for request interception."

> "The `middleware.ts` file is still available for Edge runtime use cases, but it is deprecated and will be removed in a future version."

### 2.2 机制：时间线与迁移

版本时间线（官方文档版本记录汇总）：

| 版本 | 事件 |
| --- | --- |
| 13.1 | middleware 可直接返回 `Response` / `NextResponse`；`skipMiddlewareUrlNormalize` 等开关引入 |
| 15.2.0 | middleware 的 Node.js runtime（实验性） |
| 15.5.0 | middleware 的 Node.js runtime 转正（stable） |
| 16.0.0（2025-10-21） | middleware 废弃并改名 Proxy；proxy 默认 Node.js runtime |
| 16.2（2026-03-18） | Build Adapters API 转 stable（部署平台定制构建的官方通道） |

迁移动作是「两改一查」：跑 codemod 自动改文件名与导出名；全局搜一遍 `skipMiddlewareUrlNormalize` 配置项；确认 proxy 里没有 `runtime` 段配置（不支持，会抛错）。行为层面官方承诺 "Logic stays the same"——matcher、NextResponse 等 API 语义均不变。

### 2.3 为什么改名与换运行时

**结论**：这次变更是两笔工程债的一次性清算——「middleware」这个名字在框架间早已语义过载；而「一套逻辑、两种 runtime」的维护成本，在 Node runtime 成熟后不再值得支付。

**机制**（两层原因）：

1. **语义混淆**：官方在文档中把名字问题归因于 "middleware" 与 Express.js middleware 混淆——Express/Koa/Fastify 各有一套「中间件」语义（链式、可叠加、`next()` 驱动），而 Next.js 的这个文件是单例、框架调度、返回值驱动的钩子。`proxy` 这个词准确传达它真正的角色：应用前面的一道网络代理（网络边界），而不是「管道节点」。
2. **统一 runtime 的维护成本**：middleware 时代默认跑在 Edge Runtime——一个 Web API 子集（无文件系统、禁动态求值、ESM-only、不支持 ISR，详见第 6 章）。直接后果是：npm 包要逐个验证「Edge 兼容」（是否用 Node 原生模块、是否动态 require），同一份鉴权/分流逻辑在自托管与不同平台上的行为可能不一致，框架要同时维护两条编译与执行路径。Node runtime（15.2 实验 → 15.5 stable）验证成熟后，16 把默认值直接切过去；「两种 runtime」的分支只留给确实需要 Edge 的存量 `middleware.ts`（废弃中）。

**边界与代价**：换 runtime 不是零成本——执行位置从「离用户最近的边缘节点」回到「应用服务器所在区域」，依赖边缘低延迟的场景（geo 路由、A/B、近用户乐观鉴权）会损失首跳延迟；替代方案见 2.4。

### 2.4 原 Edge 场景的替代方案与平台适配

| 原 Edge 场景 | 替代方案 |
| --- | --- |
| geo 路由 / 多语言分流 | proxy（Node）里读反代/CDN 注入的地理位置头再 rewrite（`request.geo`/`request.ip` 已在 15.0 移除，见 3.3） |
| A/B 实验 | proxy（Node）+ cookie 分桶 + rewrite（4.4） |
| 近用户鉴权乐观检查 | proxy（Node）做 cookie 存在性检查 + 业务层（layout / Handler / Action）真实校验（4.5） |
| 真需要物理边缘（自托管 CDN） | 保留 `middleware.ts`（Edge 用例仍支持、废弃中）；或把边缘逻辑交给平台层（CDN 边缘脚本 / Cloudflare Workers 生态，见 6.3） |

第三方部署平台的适配通道是 **Build Adapters API**：16.0 以 alpha 引入（`experimental.adapterPath`，RFC 见 vercel/next.js#77740，定位 "allows platforms to customize the build process"），16.2（2026-03-18）转 stable。OpenNext 这类社区部署适配层正是经由该 API 与 Next 16 的 proxy / 构建变化跟进对齐（官方博客未点名具体平台实现；OpenNext 为社区项目）。

---

## 3. proxy 的能力与边界

### 3.1 四类能力：redirect、rewrite、改头、直接响应

**结论**：proxy 手里的 `NextResponse` 能做四件事——重定向、重写、改请求/响应头（含 cookie）、直接返回响应体。最后一项自 13.1 起就支持，「proxy 不能返回 body」是流传甚广的过时认知。

```ts
// proxy.ts —— 四类能力各一行
import { NextResponse, type NextRequest } from 'next/server';

export function proxy(request: NextRequest) {
  // ① redirect：浏览器地址栏会变，多一跳
  if (request.nextUrl.pathname === '/old') {
    return NextResponse.redirect(new URL('/new', request.url));
  }

  // ② rewrite：地址栏不变，服务端内部改道
  if (request.nextUrl.pathname === '/docs') {
    return NextResponse.rewrite(new URL('/docs/v2', request.url));
  }

  // ③ 改请求头（对下游可见、对客户端不可见）+ 放行 + 改响应
  const headers = new Headers(request.headers);
  headers.set('x-trace-id', crypto.randomUUID());
  const res = NextResponse.next({ request: { headers } });
  res.headers.set('x-frame-options', 'DENY');            // 响应头
  res.cookies.set('visited', '1', { path: '/' });        // 响应 cookie
  return res;

  // ④ 直接响应（13.1 起）：网关式短路
  // return Response.json({ error: 'forbidden' }, { status: 403 });
}
```

**机制**：

- `NextResponse.next({ request: { headers } })` 注入的头是给**上游消费方**（Server Components、Route Handler、rewrite 目标）用的，不是写给浏览器的；`request.cookies.set/delete` 同理改的是「这条请求继续往里走时的样子」；
- `NextResponse.redirect` 也可以直接用 Web 标准的 `Response.redirect`；
- proxy 的第二参数是 `NextFetchEvent`，`event.waitUntil(promise)` 可让日志/上报等异步任务活到响应之后（官方建议只声明用到的参数）。

**边界与代价**：

- **RSC 内部头被剥离**：`rsc`、`next-router-state-tree`、`next-router-prefetch` 这几个框架内部头不会原样出现在 `request.headers` 里（框架主动剥离）；`NextResponse.rewrite()` 会自动补齐 rewrite 所需的 RSC 头，但**手工伪造**这些内部头的逻辑是脆弱的；
- 响应头过大（比如往每条响应都塞长 header）会触发 `431 Request Header Fields Too Large`；
- proxy 里 `use cache` / `use server` 指令不生效（官方口径："Proxy does not apply directive transforms"），`fetch` 的 `cache` / `next.revalidate` / `next.tags` 也不会缓存——proxy 不是 React 树的一环，要复用数据要么走外部缓存，要么把活挪到 Server Component / Route Handler。

### 3.2 matcher：让 proxy 只在需要的路径上跑

**结论**：不配 matcher 时 proxy 在**每条请求**上执行——包括 `_next/static`、`_next/image`、`public/` 静态资源；matcher 是性能的第一道闸门，且它的值必须是**构建期可静态分析的字面量**（官方口径："Dynamic values such as variables will be ignored"）。

```ts
export const config = {
  matcher: [
    // 负向匹配：排除静态资源
    '/((?!_next/static|_next/image|favicon.ico|images/).*)',
    // 具名参数与正则
    '/dashboard/:path*',      // /dashboard 及其子路径
    '/blog/(.*)',             // 等价于 /blog/:path*
  ],
};
```

**机制**（matcher 语法规则，官方口径）：

| 规则 | 示例 |
| --- | --- |
| 必须以 `/` 开头 | `'/about'` |
| 具名参数只匹配一段 | `/about/:path` 匹配 `/about/a`，不匹配 `/about/a/c` |
| 修饰符 `*` / `+` / `?` | `:path*` 零或多、`+` 一或多、`?` 零或一 |
| 括号内为正则 | `/about/(.*)` 等价于 `/about/:path*` |
| 前缀锚定 | `/about` 匹配 `/about`、`/about/team`，不匹配 `/blog/about` |
| 对象形态带条件 | `{ source, locale, has, missing }`：可按请求头 / 查询参数 / cookie 的存在与否附加匹配条件 |
| `/public` 恒等于 `/public/index` | `/public/:path` 会命中它 |

**边界与代价**：

- `_next/data`（Pages Router 数据请求）即使被负向匹配排除，proxy 仍会被调用——官方文档明示的例外；
- matcher 排除某条路径 = 该路径上的 Server Function 调用也跳过 proxy，因此 matcher 不能当安全边界用（见 4.5）；
- 单测支持（实验性）：`next/experimental/testing/server` 的 `unstable_doesMiddlewareMatch`（15.1 引入）可离线断言 matcher 命中情况。

### 3.3 能力边界清单

| 问题 | 现状（16 基线） |
| --- | --- |
| 能否直接返回响应体？ | **能**（13.1 起），如 `Response.json(...)` / `NextResponse.json(...)` |
| 能否慢取数？ | 不该——官方原话 "Proxy is *not* intended for slow data fetching"，每条请求都付这笔延迟 |
| 能否当完整鉴权方案？ | 不能——"should not be used as a full session management or authorization solution"，只适合 optimistic checks（乐观检查） |
| 能否配置运行时？ | 不能——Node.js 固定，写 `runtime` 直接抛错 |
| 能否拿 geo/IP？ | `request.geo` / `request.ip` 已在 **15.0.0 移除**（NextRequest 版本记录）；改为自行读反代/CDN 头（如 `x-forwarded-for`；Vercel 平台另有 `x-vercel-ip-*` 系列头——平台能力，非 Next.js API） |
| 能否用 React/Next 的缓存与指令？ | 不能——`use cache` / `use server` 不生效，fetch 缓存选项无效 |

### 3.4 成本：最前沿的位置意味着每请求都付费

**结论**：proxy 在每条被命中的请求的最前沿同步执行，耗时直接加进 TTFB；matcher 越宽、逻辑越重，全站延迟基线越高。

**机制**：无 matcher 时连静态资源请求都会先进 proxy；哪怕逻辑只是「读一个 cookie」，也是一次函数调用加 `NextRequest` 包装的开销。把重计算（JWT 验签、查外部会话库）放进 proxy，等于给全站每条请求加一次固定税——这正是「乐观检查而非完整鉴权」建议的性能侧原因。

**实践**：matcher 收窄到需要拦截的业务路径；proxy 内只做 O(1) 判断；重活下沉到渲染层或 Route Handler（4.5）。

---

## 4. 典型模式与分层原则

### 4.1 登录态重定向：redirect 还是 rewrite

**结论**：未登录访问受保护页 → `redirect` 到登录页（用户需要看到地址变化）；已登录访问登录页 → 可 `rewrite` 到个人主页（地址不变，体验更好）；proxy 只检查 cookie 存在性，**不验会话真伪**。

```ts
// proxy.ts
import { NextResponse, type NextRequest } from 'next/server';

export function proxy(request: NextRequest) {
  const session = request.cookies.get('session')?.value;
  const { pathname } = request.nextUrl;

  if (!session && pathname.startsWith('/dashboard')) {
    const login = new URL('/login', request.url);
    login.searchParams.set('from', pathname);          // 登录后跳回
    return NextResponse.redirect(login);
  }
  if (session && pathname === '/login') {
    return NextResponse.rewrite(new URL('/dashboard', request.url));
  }
  return NextResponse.next();
}

export const config = { matcher: ['/dashboard/:path*', '/login'] };
```

**机制**：redirect 与 rewrite 的本质区别是「谁换 URL」——redirect 让浏览器发起第二次请求（地址栏变化、多一跳 RTT）；rewrite 在服务端内部改道（地址栏不变、单跳）。需要用户感知导航（登录跳转、登出清理）用 redirect；只想换内容（A/B、灰度、短链）用 rewrite。

**边界与代价**：cookie 存在 ≠ 会话有效——被吊销/过期的会话能通过 proxy 的乐观检查，真实校验必须在 layout（渲染期 `await cookies()` 后查会话）、Route Handler 或 Server Function 内完成。proxy 文档同时提醒：Server Function 的鉴权校验必须在函数内部做，"rather than relying on Proxy alone"。

### 4.2 请求头注入：x-forwarded-* 与 trace id

**结论**：proxy 是「给整条请求链补上下文」的最佳位置——在这里注入 trace id、原始路径、反代转发头，下游所有 Server Components 与 Route Handler 都能读到，且不会泄露给浏览器。

```ts
export function proxy(request: NextRequest) {
  const headers = new Headers(request.headers);
  headers.set('x-trace-id', request.headers.get('x-request-id') ?? crypto.randomUUID());
  headers.set('x-original-url', request.nextUrl.pathname + request.nextUrl.search);
  headers.set('x-forwarded-host', request.headers.get('host') ?? '');
  return NextResponse.next({ request: { headers } });
}
```

**边界与代价**：注入只能「发给下游」，不能改已收到的请求体；同名头是覆盖不是追加（要保留原值需自己拼接）；头体积有上限（过大触发 431）。

### 4.3 CORS 预检

**结论**：浏览器发出的 OPTIONS 预检没有业务语义，在 proxy 里直接应答可以把预检从每个 Route Handler 里省掉——官方文档给「多个 Handler 共享 CORS 头」的两个推荐位置正是 proxy 与 `next.config` 的 `headers`。

```ts
export function proxy(request: NextRequest) {
  if (request.method === 'OPTIONS' && request.nextUrl.pathname.startsWith('/api/')) {
    return new Response(null, {
      status: 204,
      headers: {
        'Access-Control-Allow-Origin': 'https://app.example.com',
        'Access-Control-Allow-Methods': 'GET,POST,PUT,DELETE,OPTIONS',
        'Access-Control-Allow-Headers': 'Content-Type, Authorization',
        'Access-Control-Max-Age': '86400',   // 预检结果缓存一天
      },
    });
  }
  return NextResponse.next();
}
```

**边界与代价**：`Access-Control-Allow-Origin` 反射任意 Origin 等于没设 CORS；带凭据（cookie）时不能用 `*`。跨域放行策略应收敛在一处（proxy 或 config），别每个 Handler 各写一份。

### 4.4 A/B 分流

**结论**：A/B 的标准姿势是「cookie 分桶 + rewrite」——首次访问随机定桶并写 cookie，后续请求按桶 rewrite 到不同版本，地址栏对用户保持一致。

```ts
export function proxy(request: NextRequest) {
  const KEY = 'ab-bucket';
  let bucket = request.cookies.get(KEY)?.value;
  if (!bucket) {
    bucket = Math.random() < 0.5 ? 'a' : 'b';
  }
  const res = bucket === 'b'
    ? NextResponse.rewrite(new URL('/home-b', request.url))
    : NextResponse.next();
  if (!request.cookies.get(KEY)) {
    res.cookies.set(KEY, bucket, { maxAge: 30 * 24 * 3600, sameSite: 'lax' });
  }
  return res;
}
```

**边界与代价**：rewrite 的目标路径必须真实存在（或配好 rewrite 表）；分桶必须粘性（cookie），否则刷新就换体验；实验埋点要在桶确定之后完成，避免归因错位。

### 4.5 分层原则：proxy 只做路由级拦截

**结论**：proxy 的正确职责是「路由级」的——要不要放行、改道到哪、补什么上下文；**鉴权判定、权限计算、写操作保护**全部下沉到 layout / Route Handler / Server Function，proxy 的检查最多算「省一次渲染的乐观短路」。

| 层 | 适合放什么 | 为什么 |
| --- | --- | --- |
| proxy | cookie 存在性检查、URL 改道、请求头注入、CORS 预检、A/B | 每请求最前沿、拿到完整请求上下文、能改写路由 |
| layout / page（渲染期） | 会话真伪校验、按角色渲染分支 | 拿到业务数据源，判定结果可参与渲染与缓存 |
| Route Handler | 端点级鉴权 + 参数校验 | 对外端点，请求完全可控 |
| Server Function | **每个函数内**必做鉴权与校验 | matcher 排除路径会连 Action 一起跳过 proxy；Action 参数完全受客户端控制（见 [Server/Client 边界](server-client-boundary.md) 与 [SSR 与 Server Components](../react/ssr-and-server-components.md) 的 network boundary 一节） |

**追问：为什么不能只在 proxy 做鉴权？** 三个理由：① matcher 有 `_next/data` 例外与静态分析限制，覆盖面有洞；② Server Function 不是独立路由，matcher 排除即绕过；③ 会话吊销/权限变更只有业务层能感知。proxy 检查的收益只是「把明显未登录的请求早点弹走」，不是安全边界。

---

## 5. Route Handlers：App Router 的端点层

### 5.1 位置、导出方法与参数

**结论**：`route.ts` 放在 `app` 目录的对应段上，导出与 HTTP 方法同名的函数即成为端点（`GET`/`POST`/`PUT`/`PATCH`/`DELETE`/`HEAD`/`OPTIONS`；`OPTIONS` 不写时框架按其余已导出方法自动生成 `Allow` 头）；动态段参数 `params` 是 **Promise，必须 `await`**（15.0 起改为 Promise，16 移除同步访问）。

```ts
// app/users/[id]/route.ts
import type { NextRequest } from 'next/server';

export async function GET(
  request: NextRequest,
  { params }: { params: Promise<{ id: string }> },   // 15.0 起是 Promise
) {
  const { id } = await params;
  return Response.json({ id, query: request.nextUrl.searchParams.get('q') });
}

// 类型辅助：RouteContext 从路由字面量推导 params 类型（next dev / build / typegen 生成）
export async function POST(request: NextRequest, ctx: RouteContext<'/users/[id]'>) {
  const { id } = await ctx.params;
  const body = await request.json();
  return Response.json({ ok: true, id, body });
}
```

**机制**：入参一是 `NextRequest`（Web `Request` 的扩展：多出 `nextUrl`、`cookies`），入参二是 `context.params`；处理函数完全基于 Web `Request` / `Response` API——这与 Pages Router API Routes 的 Node `req` / `res` 是代际差异，也是 Route Handler 曾经能选跑 Edge runtime 的前提。

### 5.2 cookies()、headers() 与 NextResponse

**结论**：Route Handler 里 `cookies()` **可读可写**（Server Components 里只读），`headers()` 只读——「handler 里 cookies() 只能读」是另一条常见误传；写入的本质是往响应补 `Set-Cookie`，因此不能在响应体开始流出之后进行。

```ts
// app/api/session/route.ts
import { cookies, headers } from 'next/headers';
import { NextResponse } from 'next/server';

export async function GET() {
  const cookieStore = await cookies();          // 15.0 起 async
  const token = cookieStore.get('token');

  cookieStore.set('last-seen', new Date().toISOString(), {
    httpOnly: true, secure: true, sameSite: 'lax', path: '/',
  });
  cookieStore.delete('legacy-flag');

  const referer = (await headers()).get('referer');   // headers 只读
  return NextResponse.json({ token: token?.value, referer });
}
```

**机制**：官方口径原文——"`cookies` is an async function that allows you to read the HTTP incoming request cookies in Server Components, and read/write outgoing request cookies in Server Functions or Route Handlers"；写入限制的原因："HTTP does not allow setting cookies after streaming starts"。`headers()` 则明确只读，要回写响应头就返回带头的 `Response` / `NextResponse`；也可以完全绕开 `next/headers`，直接在返回的 Response 上手写 `Set-Cookie`。

**边界与代价**：`delete` 要求与写入时同域、同协议；流式响应一旦开始，`set` 失效——写 cookie 必须发生在构造 Response 的阶段。

### 5.3 流式响应

**结论**：Route Handler 原生支持流式返回——返回一个 `ReadableStream` 包成的 `Response` 即可；LLM 逐 token 输出、大文件分块、长任务进度推送都是标准场景。

```ts
// app/api/chat/route.ts
export async function POST(request: Request) {
  const encoder = new TextEncoder();
  const stream = new ReadableStream({
    async start(controller) {
      for await (const chunk of llmStream(await request.json())) {
        controller.enqueue(encoder.encode(chunk));
      }
      controller.close();
    },
  });
  return new Response(stream, {
    headers: { 'Content-Type': 'text/plain; charset=utf-8' },
  });
}
```

**边界与代价**：一旦开始流出，状态码与响应头不可再改（错误只能在流内表达）；上游链路要支持流式转发（部分反代会缓冲整响应，破坏流式语义）。

### 5.4 缓存语义：从 13 的默认缓存到 16 的显式化

**结论**：GET Route Handler 的缓存默认值走过一条「默认缓存 → 默认动态 → 显式声明」的路线，与 fetch、页面缓存是同一次方向转向；机制深挖见 [缓存系统](caching-system.md)。

| 阶段 | GET Route Handler 默认 | 开启缓存的方式 |
| --- | --- | --- |
| Next 13~14 | **缓存**（静态化） | 默认即缓存，可用段配置调整 |
| Next 15（15.0.0-RC） | **动态**（不缓存）——官方版本记录："The default caching for `GET` handlers was changed from static to dynamic" | `export const dynamic = 'force-static'`、`export const revalidate = 60` |
| Next 16（cacheComponents） | 动态执行；`dynamic` / `revalidate` / `fetchCache` 段配置在启用 cacheComponents 时**移除** | `use cache` 显式缓存，可与 `generateStaticParams` 组合预生成参数 |

**边界与代价**：升级 15+ 的静默回退风险与 [缓存系统](caching-system.md) 所述一致——原来被缓存的 GET 端点不报错地变成每请求执行；上游若依赖 CDN 缓存语义，需自行补 `Cache-Control`。

### 5.5 Route Handler vs Server Action：选择标准

**结论**：判断标准就一条——**这个端点有没有「自家 React 树之外」的消费方**；没有就优先 Server Action（类型直通、渐进增强），有就用 Route Handler（HTTP 语义原生）。

| 维度 | Route Handler | Server Action |
| --- | --- | --- |
| 消费方 | 任意 HTTP 客户端（Webhook、三方、移动端、`curl`） | 只有自家 React 树 |
| 契约 | URL + HTTP 方法 + 手写调用代码 | TypeScript 函数签名，引用随 RSC Payload 下发 |
| 语义 | 标准 HTTP（幂等性、状态码、缓存头自由控制） | RPC 风格（POST 到定义处所在路由） |
| 缓存失效 | 返回响应；服务端代码中可调 `revalidateTag` 联动 | 可直接调用 `revalidateTag` / `updateTag` / `refresh` |
| 渐进增强 | 无 JS 也可被原生表单提交（自己处理编码与解析） | `<form action={fn}>` 原生支持 |
| 适合 | 对外 API、Webhook 回调、RSS/sitemap 等非 HTML 产物、流式端点 | 产品内「组件 → 服务端」的粘合层 |

机制与网络边界（参数完全受客户端控制、反序列化攻击面）见 [SSR 与 Server Components](../react/ssr-and-server-components.md) 第 5、8 章；Server Function 的取数与缓存联动见 [数据获取与 Server Actions](data-fetching-and-server-actions.md)。

---

## 6. Edge Runtime 参考

### 6.1 段配置 runtime 的现状：'edge' 已废弃

**结论**：16 时代 Edge 的地位是「参考保留」——段配置 `runtime` 的合法值只剩 `'nodejs' | 'edge' (deprecated)`，官方 `edge-runtime-deprecated` 报错消息页原话："The Edge Runtime is deprecated. Remove the `runtime` export from your route files."；proxy 不可配置运行时（固定 Node.js），`middleware.ts` 是仍可跑 Edge 的唯一入口（废弃中）。

| 位置 | 16 基线下的状态 |
| --- | --- |
| `proxy.ts` | Node.js 固定，写 `runtime` 抛错 |
| `middleware.ts` | 仍可用于 Edge 用例（官方保留，废弃中，未来版本移除） |
| `route.ts` / `page` / `layout` | `runtime = 'edge'` 仍可写但已标废弃，官方建议删除该导出（Node 为默认，无需替代品）；`experimental-edge` 值 15.0 已废弃 |
| 启用 cacheComponents 时 | 整个 `runtime` 导出（含 `'nodejs'`）都应移除 |

**机制**：Edge 的卖点（冷启动短、离用户近）在自托管 Node 部署里无从兑现，在平台上又与「应用整体跑 Node」的架构趋势冲突——16 的选择是把 Edge 降级为存量兼容能力。两点文档口径说明：官方 `edge-runtime-deprecated` 报错指南未标注废弃的起始版本号（截至 2026-11-30 检索），口径以「当前已废弃、建议移除」为准；Edge Runtime 参考页仍写 Edge "used in Proxy"，与 proxy 文件约定页「runtime 不可配置、默认 Node.js」存在残留矛盾，以文件约定页为准。

### 6.2 Web API 子集与语言限制

**结论**：Edge Runtime 是一个「Web API 子集 + 语言层裁剪」的执行环境，不是小一号的 Node.js。

| 类别 | 内容 / 限制 |
| --- | --- |
| 有 | Web 网络 API（`fetch`/`Request`/`Response`/`Headers`/`FormData`/`WebSocket` 等）、编解码（`TextEncoder`/`atob`/`btoa`）、Streams 全家、`crypto`/`SubtleCrypto`、`URLPattern`、`structuredClone`；`process.env` 可读 |
| 无 | 原生 Node API（不能读写文件系统）、直接 `require`（必须 ESM）；`AsyncLocalStorage` 有官方 polyfill |
| 语言层禁用 | `eval`、`new Function(string)`、`WebAssembly.compile` / `instantiate`——动态代码求值在构建期被检查 |
| 逃生舱 | proxy 的 `config.unstable_allowDynamic`（glob 白名单），但运行期真执行到仍会抛错 |
| 框架能力 | **不支持 ISR**；流式支持取决于部署适配层 |

**边界与代价**：这套限制的直接工程后果是 npm 包兼容性审计——任何依赖 Node 原生模块、动态 require、动态求值的包在 Edge 上都可能失效或构建报错，这正是 2.3 中「统一 runtime」决策的成本来源。

### 6.3 什么时候还需要 Edge

**结论**：当前（16 基线）需要 Edge 的场景收敛为一类——**应用代码必须物理运行在离用户最近的 CDN 边缘节点、且该节点不由 Next.js 的 Node 服务器承担**；其余场景默认 Node 即可。

| 场景 | 建议 |
| --- | --- |
| 一般全栈应用（渲染 + 端点） | Node.js 默认，无需 Edge |
| 存量 middleware 依赖 Edge 包/行为 | 暂留 `middleware.ts`（废弃中），规划迁 Node proxy 或平台层 |
| 自托管 CDN 边缘逻辑（鉴权短路、geo 改道） | CDN 平台的边缘脚本能力，或 Cloudflare Workers 生态——OpenNext 等社区适配层把 Next.js 应用（含 proxy / Route Handler）带到非 Vercel 的 Node / Workers 运行时，经 16.2 stable 的 Build Adapters API 对接构建产物 |
| 极致冷启动的纯 API 小端点 | 评估纯 Workers / 边缘函数方案，而不是塞进 Next.js |

部署形态与 runtime 的关系（自托管、容器、Adapters）见 [部署与运行时](deployment-and-runtimes.md)。

---

## 7. 安全案例：`x-middleware-set-cookie` 内部头泄漏（2026-11-03）

**结论**：Next.js 2026-11-03 安全公告（GHSA-f3mh-rxg3-f5g2，Medium）披露：App Router **Edge Route Handler** 与 Pages Router Edge API Route 在用 `NextResponse.cookies.set()` 写 cookie 时，序列化后的 cookie 会出现在内部响应头 `x-middleware-set-cookie` 里——这个头不像 `Set-Cookie` 那样被浏览器隔离，**同源 JavaScript 可直接读取，HttpOnly 也拦不住**；修复版本为 **16.4.5（Active LTS）与 15.5.29（Maintenance LTS）**。

**机制**（公告原文口径）：

> "App Router Edge Route Handlers and Pages Router Edge API routes that set cookies with `NextResponse.cookies.set()` can expose the serialized cookie in the internal `x-middleware-set-cookie` response header. Unlike `Set-Cookie`, this header can be read by same-origin JavaScript, exposing cookie values even when they are marked `HttpOnly`."

三个关键限定（公告同样明确）：

| 条件 | 公告口径 |
| --- | --- |
| 利用前提 | 需要敏感 cookie 被设置在受影响的响应上 + 同源存在攻击者可控 JS（"attacker-controlled JavaScript running on the same origin"）——不是独立的 JS 执行入口 |
| 不受影响 | Node.js Route Handler、以及通过 `cookies().set()` 写 cookie 的路由（"The reproduced leak did not affect Node.js Route Handlers or routes setting cookies through `cookies().set()`"） |
| 根因性质 | 框架**内部实现头**（middleware 设置 cookie 的内部载体）漏进了对外响应，而不是业务代码写错 |

**这次公告的全貌**：同一批次共 7 项，除本条外还有 1 项 High（`unstable_cache` 与 `use cache` 混用导致跨租户缓存泄露，GHSA-mfr8-8qww-v76h）与 5 项 Medium（嵌套 `use cache` 跨根参数泄露、二进制参数缓存身份碰撞、自托管共享 shell 缓存投毒、压缩响应错误分帧、图片优化 SVG 拦截绕过），全部修复于 16.4.5 / 15.5.29。

**教训**（实践）：

1. **内部实现细节也是攻击面**：`x-middleware-set-cookie` 本是框架自用的约定头，一旦进入对外响应就成了可读通道。审查依赖时不要只看「文档化 API」，对响应里出现的非标准头（`x-middleware-*`、`x-nextjs-*` 等）保持敏感，并及时升级到修复版本（16.4.5 / 15.5.29）；
2. **写 cookie 的姿势有安全差异**：同样写一个 HttpOnly cookie，走 `cookies().set()` 与走 `NextResponse.cookies.set()` 在（受影响的）Edge 端点上行为不同——安全公告经常揭示这类「等价 API 不等价」的缝隙，统一团队写法能缩小审计面；
3. **同源 JS 可读 ≠ 无害**：HttpOnly 防的是 XSS 直接 `document.cookie`，但任何「响应头里带敏感值」的通道都会被同源脚本（如 fetch 的 `getAllResponseHeaders()`）绕过；敏感值只进 `Set-Cookie`、不进普通响应头；
4. **升级纪律**：与 [SSR 与 Server Components](../react/ssr-and-server-components.md) 8.3 的 React 反序列化漏洞事件同一原则——安全补丁版本进 SLA，Active LTS / Maintenance LTS 双线都要打上。

---

## 8. 高频追问集

**Q1：proxy 和 Express 中间件有什么区别？**
期望答案：Express 中间件是可叠加的管道节点（`app.use` 任意多层、`next()` 串联、顺序即逻辑、可短路）；proxy 是每项目唯一、框架调度的前置钩子，控制流靠返回值（`next()` / `redirect()` / `rewrite()` / 直接 Response）而不是调用 `next()`。执行位置也不同：proxy 固定在路由解析之前，且有 matcher 静态分析、URL 归一化开关这些框架级语义。Next 16 改名的部分原因正是「middleware」让人拿 Express 的心智模型来套（官方归因：与 Express.js middleware 混淆）。

**Q2：proxy 为什么不能承担完整鉴权、不能慢取数、fetch 缓存也无效？**
期望答案：定位上是乐观检查——官方原话 "Proxy is not intended for slow data fetching… should not be used as a full session management or authorization solution"；机制上 proxy 不参与 React 渲染树与指令转换（`use cache` / `use server` 不生效），fetch 缓存选项也不生效；覆盖面上 matcher 有 `_next/data` 例外、排除路径连 Server Function 一起跳过。所以 proxy 只做路由级拦截，鉴权下沉到 layout / Handler / Action。

**Q3：proxy 能不能直接返回响应体？**
期望答案：能。自 13.1 起支持直接返回 `Response` / `NextResponse`（如 `Response.json(...)` 返回 401/403、CORS 预检应答）；「middleware 只能 rewrite/redirect/改头」是过时认知。但直接应答意味着这条请求不进渲染管线，适合网关式短路而非业务响应。

**Q4：matcher 怎么排除静态资源？为什么排了 `_next/data` 还是会执行？**
期望答案：负向匹配 `/((?!_next/static|_next/image|favicon.ico).*)` 排除静态资源；matcher 值必须是构建期可静态分析的字面量，对象形态可加 `has` / `missing` 条件；`_next/data` 是官方明示的例外——即使被负向排除 proxy 仍会被调用，所以不能拿 matcher 当安全边界。另外无 matcher 时 proxy 对每条请求（含静态资源）都执行，是最常见的性能坑。

**Q5：Route Handler 和 Server Action 怎么选？**
期望答案：看有没有第二个消费方——有（Webhook、三方、移动端）用 Route Handler，拿标准 HTTP 语义；没有用 Server Action，拿类型端到端、渐进增强和缓存 API 直调。对外 API 永远是 Route Handler / 独立服务；Server Action 是产品内粘合层，且每个函数内必须自行鉴权校验（参数完全受客户端控制）。

**Q6：为什么 Next 16 把 middleware 改名 proxy 并换 Node runtime？**
期望答案：两层原因：① 「middleware」与 Express 等框架的中间件语义混淆，proxy 准确表达「应用前面的网络边界」；② 「一套逻辑两种 runtime」维护成本高——Edge 是 Web API 子集（无 Node API、禁动态求值、包兼容问题），Node runtime 在 15.2 实验、15.5 转正后，16 把默认切到 Node，Edge 降级为 `middleware.ts`（废弃中）里的存量能力。

**Q7：Route Handler 里 `cookies()` 能写吗？Server Components 里呢？**
期望答案：Handler 里可读可写（15.0 起 `await cookies()`），写入落在响应的 `Set-Cookie` 上，因此必须在响应体开始流出之前完成；Server Components 里只读（cookie 本质是客户端存储，渲染期不能改），改 cookie 要走 Server Function 或 Route Handler。`headers()` 则始终只读。

**Q8：`request.geo` / `request.ip` 没了，geo 路由怎么做？**
期望答案：Next 15.0.0 移除了这两个属性（NextRequest 版本记录）。替代做法是在 proxy 里读反代/CDN 注入的头（`x-forwarded-for` 取 IP；Vercel 平台的 `x-vercel-ip-country` 等地理头——平台能力，非 Next.js API），再决定 rewrite 目标；自托管时要确认前置反代确实注入了这些头并做防伪造过滤。

**Q9：GET Route Handler 想缓存怎么办？**
期望答案：15 起默认动态，需显式开启：旧模型用段配置（`dynamic = 'force-static'` / `revalidate = 60`）；16 的 cacheComponents 模型用 `use cache` + `generateStaticParams`（此时旧段配置被移除）。升级的最大风险是静默回退——原来缓存的端点不报错地变成每请求执行。

**Q10：`x-middleware-set-cookie` 漏洞说明了什么？**
期望答案：框架内部实现头也会成为攻击面——Edge Route Handler 用 `NextResponse.cookies.set()` 时序列化 cookie 进了内部头 `x-middleware-set-cookie`，同源 JS 可读、HttpOnly 无效（GHSA-f3mh-rxg3-f5g2，修复 16.4.5 / 15.5.29）。三条实践：响应里的非标准头保持敏感并打补丁；团队统一 cookie 写法缩小审计面；敏感值只进 `Set-Cookie` 不进普通响应头。

---

## 9. 参考资料

**Next.js 官方文档**

- proxy 文件约定（改名、Node runtime、matcher、直接响应）： <https://nextjs.org/docs/app/api-reference/file-conventions/proxy>
- Proxy 入门（定位、适用场景、optimistic checks）： <https://nextjs.org/docs/app/getting-started/proxy>
- Route Handlers（route.ts、params Promise、缓存版本记录）： <https://nextjs.org/docs/app/api-reference/file-conventions/route>
- `cookies()` 函数（读写位置与限制）： <https://nextjs.org/docs/app/api-reference/functions/cookies>
- `NextRequest`（`ip` / `geo` 于 15.0.0 移除）： <https://nextjs.org/docs/app/api-reference/functions/next-request>
- Edge Runtime（API 子集与限制）： <https://nextjs.org/docs/app/api-reference/edge>
- Route Segment Config 总览与 `runtime` 选项（`'edge' (deprecated)`）： <https://nextjs.org/docs/app/api-reference/file-conventions/route-segment-config> · <https://nextjs.org/docs/app/api-reference/file-conventions/route-segment-config/runtime>
- Edge Runtime Deprecated 报错消息页： <https://nextjs.org/docs/messages/edge-runtime-deprecated>

**发布公告**

- Next.js 16（2025-10-21；proxy.ts 替代 middleware.ts、Build Adapters alpha）： <https://nextjs.org/blog/next-16>
- Next.js 16.2（2026-03-18；Build Adapters stable）： <https://nextjs.org/blog/next-16-2>
- 2026-11 安全公告（GHSA-f3mh-rxg3-f5g2 等 7 项，修复 16.4.5 / 15.5.29）： <https://nextjs.org/blog/november-2026-security-release>
- Build Adapters RFC： <https://github.com/vercel/next.js/discussions/77740>

**兄弟专题**：[Next.js 常见面试题总结](summary.md)、[App Router 与导航](app-router-and-navigation.md)、[数据获取与 Server Actions](data-fetching-and-server-actions.md)、[Server/Client 边界](server-client-boundary.md)、[缓存系统](caching-system.md)、[部署与运行时](deployment-and-runtimes.md)、[SSR 与 Server Components（React 主题）](../react/ssr-and-server-components.md)

---

## 附：一页速记

**请求链与 proxy**

1. 生命周期：请求 → `proxy.ts`（可选，matcher 控制）→ 路由解析 → Server Components / Route Handler / Server Function → 响应；proxy 输出只有改道（redirect / rewrite）、放行（`next()`）、直接应答（Response，13.1 起）。
2. Next 16：`middleware.ts` → `proxy.ts`、`middleware()` → `proxy()`、`skipMiddlewareUrlNormalize` → `skipProxyUrlNormalize`；middleware.ts 废弃保留（Edge 用例），未来版本移除；codemod `middleware-to-proxy`。
3. proxy 固定 Node.js runtime（15.2 实验 → 15.5 stable → 16 默认），`runtime` 配置写了就抛错；改名原因：Express 语义混淆 + 统一 runtime 降维护成本。
4. proxy 排在 next.config 的 headers/redirects 之后、文件系统路由之前；简单重定向优先用 config。
5. matcher：不配则每请求执行（含静态资源）；值必须构建期字面量；负向匹配排静态资源；`_next/data` 排了仍执行——不是安全边界。
6. proxy 三不做：不做慢取数、不做完整鉴权（只做乐观检查）、fetch 缓存 / `use cache` / `use server` 全不生效；`request.geo` / `request.ip` 15.0 移除，改读反代/CDN 头。
7. 分层原则：proxy 管路由级拦截（改道 / 注头 / CORS / A/B），鉴权判定下沉 layout / Handler / Action，Server Function 内必做校验（matcher 排除即跳过 proxy）。

**Route Handlers**

8. `route.ts` 导出方法即端点（OPTIONS 自动生成）；`params` 是 Promise 必须 await（15.0 起，16 移除同步访问）；`RouteContext<'/users/[id]'>` 推导类型。
9. `cookies()`：Handler / Server Function 可读写，Server Components 只读；写入即 `Set-Cookie`，流式开始后不可写；`headers()` 只读。
10. 流式响应 = 返回 `ReadableStream` 包的 Response；流一旦开始，状态码与响应头不可改。
11. 缓存演进：13/14 GET 默认缓存 → 15 默认动态 → 16 cacheComponents 显式 `use cache`（旧段配置移除）；升级警惕静默回退。
12. Handler vs Action：有第二个消费方用 Handler，没有用 Action；对外 API 永远走 HTTP 语义层。

**Edge 与安全**

13. Edge 现状：段配置 `runtime = 'edge'` 已标废弃（官方建议移除导出）；Web API 子集、无 Node API、禁 `eval` / `new Function`、不支持 ISR；真需要物理边缘交给 CDN 平台 / Workers 生态（OpenNext 经 16.2 stable 的 Build Adapters 对接）。
14. GHSA-f3mh-rxg3-f5g2（2026-11-03，Medium）：Edge Route Handler 用 `NextResponse.cookies.set()` 时 cookie 泄进内部头 `x-middleware-set-cookie`，同源 JS 可读、HttpOnly 无效；修复 16.4.5 / 15.5.29；Node Handler 与 `cookies().set()` 路径不受影响——内部实现细节也是攻击面。

**一句话**

> proxy 是「路由级拦截 + 上下文注入」的框架钩子，Route Handler 是「对外 HTTP 端点」——把鉴权判定、权限计算留给渲染层与端点层，把改道与注头留给 proxy，把版本号（16.4.5）写进升级 SLA，这条请求处理链就没有隐性成本。

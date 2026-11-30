# Grid 布局与 Subgrid：二维布局的规则与取舍

> 一句话概括：Grid 把「先划格子、再放内容」变成一条可计算的流水线——轨道尺寸算法决定每条轨道多宽，放置算法决定每个项目落在哪一格；`fr` 不是「平均分」，它的最小值是 `auto`，所以 `minmax(0, 1fr)` 才是防溢出的默认答案；Subgrid 把这条流水线向下打通一层，让子组件共享父级轨道，代价是嵌套网格失去独立的尺寸主权。

预计阅读时间：大约 70 分钟

所属主题：[CSS 常见面试题总结](summary.md)

版本基线声明：规范依据 CSS Grid Layout Module Level 1/2；Subgrid 属于 Level 2，MDN 标注 **Baseline Widely available，自 2023 年 9 月起跨浏览器可用**（Chrome/Edge 117、Safari 16.0、Firefox 71；caniuse 2026-10 全球约 94.7%）。Masonry 的标准化形态是 CSS Grid Level 3 的 **`display: grid-lanes`**（配套 `flow-tolerance`），截至 2026-11 仍是实验特性、未进 Baseline（详见 6.4），不要照着旧博客的 `grid-template-rows: masonry` 直接上生产。本文每个机制按「结论 → 机制 → 边界/代价 → 实践/追问」展开，先给判断，再给证据，最后说清什么时候不成立。

---

## 0. 阅读路线

| 读者 | 建议阅读 | 关注点 |
| --- | --- | --- |
| 初级（1 年内） | 1.1~1.3、2.1~2.3、4.1、6.5 | 显式/隐式网格、线编号、`fr` 与 `auto-fit` 怎么写卡片网格、Grid 与 Flex 怎么选 |
| 中级（1~3 年） | 全部，重点 2.2、2.4、3.2~3.3、5.1~5.3 | `fr` 为何被内容撑破、auto-placement 的 sparse/dense、Subgrid 的对齐价值 |
| 高级（3 年+） | 2.4、3.5、5.4、7 | Track Sizing 分阶段、dense 的可访问性代价、轨道规模与布局成本 |
| 选型/架构 | 1.4、2.5、6.4~6.6、7.4 | 页面骨架选型、Masonry 的真实状态、降级策略 |

目录：

1. 基本模型：显式网格、隐式网格与线/区域
2. 尺寸计算：从 `minmax()` 到 `fr` 的真实语义
3. 放置：auto-placement 的规则与 `dense` 的代价
4. 对齐与间距：items / content / self 三层
5. Subgrid：共享父级轨道
6. 布局模式与选型：RAM、圣杯、仪表盘、Masonry
7. 边界与性能
8. 高频追问集
9. 参考资料
附：一页速记

---

## 1. 基本模型：显式网格、隐式网格与线/区域

### 1.1 两套网格：你画的，和浏览器补的

**结论**：Grid 容器里同时存在两套网格——**显式网格**由 `grid-template-*` 明确定义；**隐式网格**由放置算法在越界时自动扩张，尺寸由 `grid-auto-rows` / `grid-auto-columns` 决定。绝大多数「布局莫名其妙多出一行」都来自隐式网格。

| 类别 | 属性 | 作用 |
| --- | --- | --- |
| 显式轨道 | `grid-template-columns` / `grid-template-rows` | 定义具名轨道序列，可用 `repeat()`、`minmax()`、`fr` |
| 显式区域 | `grid-template-areas` | 用 ASCII 图定义命名区域，必须矩形 |
| 显式简写 | `grid-template` | 行 / 列 + 区域图三合一 |
| 隐式轨道 | `grid-auto-rows` / `grid-auto-columns` | 自动新增轨道的尺寸（默认 `auto`） |
| 隐式方向 | `grid-auto-flow` | `row`（默认）/ `column`，可加 `dense` |
| 全量简写 | `grid` | 重置包括 `grid-auto-*` 在内的全部网格属性 |

**机制**：`grid-template` 简写只设置显式网格；`grid` 简写是「重置一切」——它会把 `grid-auto-flow`、`grid-auto-rows/columns` 一并复位。团队里出现「我只写了 `grid: ...`，为什么 auto-flow 变回 row 了」，根因就在这里。

**边界**：隐式轨道默认 `auto`，会随内容长高，不会与显式轨道等高。想要「所有自动行至少 120px、内容多则继续长」，写 `grid-auto-rows: minmax(120px, auto)`；写 `grid-auto-rows: 1fr` 在容器高度不确定时不会得到等高行（见 7.2）。

**实践/追问**：看到网格「多出一列/一行」，先查三件事：是否有项目被显式定位到 `-1` 之外；`grid-column: span N` 是否超出显式列数；`grid-auto-flow: column` 是否把新项目推成了隐式列。

### 1.2 网格线与编号：正数、负数与 span

**结论**：一个 `N` 列的网格有 `N + 1` 条列线。正编号从左（行内起始）数起，负编号从**显式网格末尾**倒着数，`-1` 是最后一条线；`span` 表示「跨过几条轨道」，不能单独决定起点。

```mermaid
flowchart LR
    subgraph COLS["3 列显式网格 = 4 条列线"]
        direction LR
        L1["线 1<br/>负编号 -4"] --> A["第 1 列"] --> L2["线 2<br/>负编号 -3"] --> B["第 2 列"] --> L3["线 3<br/>负编号 -2"] --> C["第 3 列"] --> L4["线 4<br/>负编号 -1"]
    end
```

| 写法 | 含义 | 易错点 |
| --- | --- | --- |
| `grid-column: 2 / 4` | 从线 2 到线 4，占 2 列 | 终点线不包含在区域内 |
| `grid-column: 2 / span 2` | 从线 2 起跨 2 列 | 与 `2 / 4` 等价，语义更稳 |
| `grid-column: 1 / -1` | 从第一条线到最后一条线 | **负编号只数显式网格**；有隐式列时不会跨过去 |
| `grid-column: -2 / -1` | 显式网格的最后一列 | 与「视觉最后一列」在隐式扩张后可能不一致 |
| `grid-area: 1 / 2 / 3 / 4` | 行起 / 列起 / 行止 / 列止 | 顺序是 row-start / column-start / row-end / column-end |

**边界**：`-1` 的语义是「显式网格的最后一条线」，不是「整个网格的最后一条线」。如果项目被自动放置撑出了隐式列，`1 / -1` 仍然只铺满显式部分——这是「通栏卡片没铺满」的经典原因。

**实践/追问**：跨整行优先用命名线或 `grid-template-areas`，少用裸 `-1`；必须在隐式网格里通栏时，显式声明列数或改用 `grid-column: 1 / -1` 配合固定显式列数。

### 1.3 命名线、命名区域与 `grid-template`

**结论**：命名线让定位与结构解耦；`grid-template-areas` 用可视化的字符串图定义矩形区域，并自动生成 `name-start` / `name-end` 四条隐式命名线。两者可以混用，但**同一轴上的区域必须构成矩形**。

```css
.layout {
  display: grid;
  grid-template-columns: [full-start] minmax(1rem, 1fr)
                         [main-start] minmax(0, 72rem)
                         [main-end] minmax(1rem, 1fr) [full-end];
  grid-template-rows: auto 1fr auto;
  grid-template-areas:
    "header header header"
    "nav    main   aside"
    "footer footer footer";
}
```

**机制**：

- 方括号里的 `[name]` 是线名，一个位置可以有多个名字（`[main-start content-start]`）；`foo-start` + `foo-end` 会自动合成一个名为 `foo` 的隐式区域；
- `grid-template-areas` 每一行字符串的单元格数必须相同，`.`（可连续多个）表示空格，整条属性为 `none` 表示不定义区域；同名区域必须连成矩形，否则整条声明失效；
- `grid-template` 简写的语法是「行尺寸 + 区域字符串，最后 `/` 列尺寸」：

```css
.page {
  grid-template:
    "header header" auto
    "nav    main"   1fr
    "footer footer" auto
    / 200px minmax(0, 1fr);
}
```

**边界与代价**：

- 区域图可读性极好，但列宽只能写在最后的 `/` 后面，响应式改列宽时容易和区域图脱节；
- 区域名是全局的「隐式线名」，同名区域会互相污染命名线；
- `grid-template-areas` 不能用在不规则（非矩形）布局上，L 形区域必须拆成两个区域。

**实践/追问**：页面级骨架用 `grid-template-areas`（结构自解释、改布局只改字符串），组件内部用线定位或 `span`（粒度细、少一层命名负担）。

### 1.4 可运行的页面骨架

```html
<!doctype html>
<html lang="zh-CN">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>Grid 页面骨架</title>
  <style>
    * { box-sizing: border-box; }
    body { margin: 0; font: 16px/1.6 system-ui, sans-serif; }

    .page {
      min-height: 100dvh;
      display: grid;
      grid-template-columns: 220px minmax(0, 1fr) 280px;
      grid-template-rows: auto 1fr auto;
      grid-template-areas:
        "header header header"
        "nav    main   aside"
        "footer footer footer";
      gap: 16px;
      padding: 16px;
    }

    .page > * { padding: 16px; border: 1px solid #d0d7de; border-radius: 8px; }
    .site-header { grid-area: header; }
    .site-nav    { grid-area: nav; }
    .site-main   { grid-area: main; min-width: 0; }
    .site-aside  { grid-area: aside; }
    .site-footer { grid-area: footer; }

    /* 窄屏：导航与侧栏落到主内容下方，区域图整体重排 */
    @media (max-width: 900px) {
      .page {
        grid-template-columns: minmax(0, 1fr);
        grid-template-rows: auto auto 1fr auto auto;
        grid-template-areas:
          "header"
          "nav"
          "main"
          "aside"
          "footer";
      }
    }
  </style>
</head>
<body>
  <div class="page">
    <header class="site-header">Header</header>
    <nav class="site-nav">Nav</nav>
    <main class="site-main">Main</main>
    <aside class="site-aside">Aside</aside>
    <footer class="site-footer">Footer</footer>
  </div>
</body>
</html>
```

**边界**：`minmax(0, 1fr)` 与 `min-width: 0` 不是装饰——中间列里放长表格、`pre`、嵌套 Flex 时，缺了它们就会出现横向溢出（原因见 2.2 与 2.5）。

---

## 2. 尺寸计算：从 `minmax()` 到 `fr` 的真实语义

### 2.1 轨道尺寸函数速查

| 值 | 含义 | 典型用途 | 边界 |
| --- | --- | --- | --- |
| `120px` / `30%` | 固定长度 / 相对容器内容盒的百分比 | 侧栏、固定卡宽 | 百分比在不定尺寸容器里按 `auto` 处理 |
| `auto` | 最小值取项目最小尺寸，最大值取 `max-content` | 内容驱动列 | 会随内容变化，不适合严格对齐 |
| `min-content` | 该轨道最窄可到的宽度（最长不可断词/元素） | 「能多窄就多窄」 | 长英文单词、`pre` 会撑大 |
| `max-content` | 内容不换行时的理想宽度 | 「能多宽就多宽」 | 长文本会导致超宽 |
| `minmax(a, b)` | 尺寸区间 `[a, b]`，`b < a` 时按 `a` | 弹性但有上下限 | `fr` 只能出现在最大值位 |
| `fit-content(20rem)` | `min(max-content, max(min-content, 20rem))` | 「最多 20rem，内容少则收缩」 | 不是「固定 20rem」 |
| `1fr` | 剩余空间按比例分配 | 主内容列、等分卡片 | 隐含最小值为 `auto`，会被内容撑破 |
| `minmax(0, 1fr)` | 最小值强制为 0 的弹性轨道 | 防溢出的事实标准 | 项目自身仍可能溢出轨道 |

### 2.2 `fr` 的本质：分配「剩余空间」，不是「平均分」

**结论**：`fr` 是**剩余空间**的分配比例。轨道先按各自的最小尺寸得到 base size，容器减去所有 base 与 `gap` 后剩下的空间才按 `fr` 比例分。裸 `1fr` 等价于 `minmax(auto, 1fr)`，而 `auto` 最小值通常等于 `min-content`——所以内容的最小尺寸一旦超过容器，`fr` 没有空间可分，网格就被撑破。

**机制**：MDN 对 `<flex>` 的原文是「Each `<flex>`-sized track takes a share of the remaining space in proportion to its flex factor」，并明确「When appearing outside a `minmax()` notation, it implies an automatic minimum (i.e., `minmax(auto, <flex>)`)」。`auto` 作为最小值「represents the largest minimum size of items in that track… This often corresponds to the `min-content` size, but not always」。

用数字走一遍：

```css
.layout {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 16px;
  width: 800px;
}
.layout pre { white-space: pre; } /* 每个 pre 的 min-content = 600px */
```

| 步骤 | 计算 | 结果 |
| --- | --- | --- |
| 1. 求 base | 两列 `auto` 最小值各取项目 min-content | 600px + 600px = 1200px |
| 2. 求剩余 | 800px − 1200px − 16px gap | **−416px** |
| 3. 分 `fr` | 剩余为负，无可分配 | 轨道保持 600px |
| 4. 布局 | 网格总宽 1216px > 容器 800px | 横向溢出 |

**边界与代价**：把 `1fr` 改成 `minmax(0, 1fr)` 只是把**轨道**的最小值压到 0；项目自身的 `min-width: auto` 仍可能让它溢出轨道，所以长内容还要在项目层补 `min-width: 0`（或 `overflow: hidden` / `overflow: auto`）。两层都要处理：

```css
.layout { grid-template-columns: minmax(0, 1fr) minmax(0, 1fr); }
.layout > * { min-width: 0; }          /* 允许项目比内容更窄 */
.layout pre { overflow: auto; }        /* 溢出在项目内部消化 */
```

**实践/追问**：面试常问「`1fr` 和 `minmax(0, 1fr)` 有什么区别」——标准答案是「`1fr` 的最小值是 `auto`（内容驱动），`minmax(0, 1fr)` 的最小值是 0（可无限压缩）」。项目里可以记一条纪律：**凡是主内容列、代码块列、嵌套 Flex/Grid 的列，默认写 `minmax(0, 1fr)`**。

### 2.3 `repeat()`、`auto-fill` 与 `auto-fit`

**结论**：`repeat()` 负责展开轨道列表；`auto-fill` 与 `auto-fit` 都按容器能容纳的数量重复，区别只在**空轨道**：`auto-fill` 保留空轨道，`auto-fit` 在放置后把空轨道折叠为 0 并吞掉两侧 gap。

**机制**：两者的重复次数计算完全相同（在最大尺寸下不溢出的最大重复数，或满足最小尺寸的最少重复数）。差异发生在放置之后：

| 场景（容器可容纳 5 条 12rem 轨道） | `auto-fill` | `auto-fit` |
| --- | --- | --- |
| 3 个项目 | 生成 5 条轨道，前 3 条有内容，后 2 条留白 | 生成 5 条，2 条空轨道折叠为 0px，3 个项目拉伸铺满 |
| 1 个项目 | 项目只占 1 条轨道，右侧 4 条留白 | 项目铺满整行（可能过宽） |
| 轨道尺寸 | 每条保持 `minmax(12rem, 1fr)` 的分配结果 | 空轨道按 `0px` 固定，gap 一并折叠 |

MDN 的原文是「after placing grid items, any empty repeated tracks are collapsed」，且折叠后的轨道「is treated as having a single fixed track sizing function of `0px`, and the gutters on either side of it collapse」。

**现代写法**：

```css
.cards {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(min(100%, 18rem), 1fr));
  gap: 1rem;
}
```

- `min(100%, 18rem)`：容器窄于 18rem 时取 100%，保证**永远至少放得下一条不溢出的轨道**；宽于 18rem 时按 18rem 作为下限；
- `auto-fill`：卡片少时不被拉成巨型卡片，网格保持稳定；
- 想要「少量卡片撑满一行」就换 `auto-fit`，但要接受「只有一张卡片时它占满整行」的视觉后果。

**边界与代价**：

- 一个 `grid-template-*` 里**最多一个** `auto-repeat`，其余 `repeat()` 必须是整数次数；`repeat()` 不能嵌套；
- `auto-fit` 的折叠发生在放置后，所以同一段 CSS 在 1 个项目与 10 个项目下布局不同——做截图回归时要注意数据量；
- `auto-repeat` 不能和「完全固有尺寸或弹性尺寸」的固定重复混用，MDN 明确给出反例：

```css
/* 无效：auto-repeat 与固有尺寸的固定 repeat 混用 */
grid-template-columns: repeat(auto-fill, 10px) repeat(2, minmax(min-content, max-content));
```

- `repeat(auto-fill, subgrid)` 也不合法：auto-repeat 只能重复轨道尺寸列表，不能与 `subgrid` 混用；需要继承父级轨道时，直接在 `grid-template-columns` / `grid-template-rows` 上写 `subgrid`（见 5.2）。

**实践/追问**：卡片墙用 `auto-fill` + `minmax(min(100%, 18rem), 1fr)`；「一行放满、少量也撑开」用 `auto-fit`；需要严格列数（如 3 列）就直接 `repeat(3, minmax(0, 1fr))`，别用 auto 系列猜。

### 2.4 Track Sizing Algorithm：五个阶段与 `fr` 的位置

**结论**：CSS Grid 1 §11（Grid Layout Algorithm）里的轨道尺寸算法分阶段执行：初始化 → 解析固有尺寸 → 最大化 → 展开弹性轨道 → 拉伸 `auto` 轨道。`fr` 只在「展开弹性轨道」阶段参与，前面阶段已经把内容的最小尺寸写进了 base size——这就是「`fr` 容器会被内容撑破」的规范层解释。

| 阶段 | 做什么 | 与 `fr` 的关系 |
| --- | --- | --- |
| 1. Initialize Track Sizes | 为每条轨道算 base size 与 growth limit；`fr` 的 growth limit 先记为无穷 | `1fr` 的 base 来自 `auto` 最小值 |
| 2. Resolve Intrinsic Track Sizes | 用 `min-content` / `max-content` / `auto` / `fit-content()` 解析内容相关尺寸 | 内容最小尺寸在此进入 base |
| 3. Maximize Tracks | 把剩余空间分给各轨道的 growth limit | 此时弹性轨道的上限仍是无穷 |
| 4. Expand Flexible Tracks | 用「剩余空间 ÷ fr 总和」求 1fr 的大小，再按比例分配；若某轨道 base 已大于该值，则把它当固定轨道重算 | **`fr` 真正生效的唯一阶段** |
| 5. Expand Stretched auto Tracks | `align-content: normal/stretch` 时把剩余空间给 `auto` 上限的轨道 | 与 `fr` 互斥：有 `fr` 时通常已无剩余 |

**边界**：规范只规定结果，不规定实现。浏览器可能在一次布局里合并多个阶段、缓存中间结果；「阶段」是理解工具，不是可以逐行断点的执行模型。面试里能说清「`fr` 分的是剩余空间、最小值是 `auto`、所以内容会先占坑」即可，不必背规范每一步的伪代码。

**实践/追问**：调试时用 `getComputedStyle(el).gridTemplateColumns` 读**已使用值**（通常是像素列表），能直接看到每条轨道最终多宽；再对照 `min-content` 判断是内容撑大还是分配问题。

### 2.5 为什么 `fr` 容器会被内容撑破：三个真实来源

| 来源 | 现象 | 修复 |
| --- | --- | --- |
| 轨道最小值是 `auto` | 长单词、`pre`、不可断 URL 把列撑宽 | `minmax(0, 1fr)` |
| 项目 `min-width: auto` | 轨道已压缩，项目仍溢出到相邻列 | 项目加 `min-width: 0` 或 `overflow: hidden/auto` |
| 嵌套 Flex/Grid 的固有尺寸 | 子容器 `min-content` 很大，向上传播 | 子容器也写 `minmax(0, 1fr)` + `min-width: 0` |

**结论**：三层是叠加关系，只改其中一层往往「看起来好了但仍差几像素」——因为溢出只是被挪到了下一层。

**机制**：grid item 的自动最小尺寸默认是 content-based minimum；当项目是嵌套的 Flex/Grid 容器时，它的 `min-content` 由内部最宽不可压缩内容决定，继续向上传递。`overflow` 不是 `visible` 时，自动最小尺寸会退化为 0，所以 `overflow: hidden` 也能「治好」溢出——但它同时裁掉了内容，属于副作用较大的方案。

**实践/追问**：排查顺序——先在 DevTools 里选中网格看轨道尺寸，再临时给项目加 `outline: 1px solid red` 看谁超出轨道，最后逐层加 `min-width: 0`。不要一上来就 `overflow: hidden` 掩盖问题。

---

## 3. 放置：auto-placement 的规则与 `dense` 的代价

### 3.1 放置属性速查

| 属性 | 作用 | 值的形式 |
| --- | --- | --- |
| `grid-column-start` / `grid-column-end` | 列方向起止线 | `<line>`、`span <n>`、`span <name>`、`auto` |
| `grid-row-start` / `grid-row-end` | 行方向起止线 | 同上 |
| `grid-column` | 列简写 `start / end` | `2 / 4`、`2 / span 3`、`main-start / main-end` |
| `grid-row` | 行简写 `start / end` | `1 / -1`、`span 2` |
| `grid-area` | 四值简写 `row-start / column-start / row-end / column-end` | `header`、`1 / 2 / 3 / 4` |
| `order` | 改变自动放置与绘制顺序 | 整数，默认 0 |

**边界**：`span` 只能作为终点或起点的一部分，不能单独写 `grid-column: span 2` 又指望它从某个特定线开始——没有起点时由放置算法决定。`grid-area: header` 这种单值写法要求存在名为 `header` 的区域或隐式命名线。

### 3.2 自动放置算法：四步与两个游标

**结论**：auto-placement 按「先放确定的，再放半确定的，最后按游标扫剩下的」四步执行；`sparse`（默认）的游标只前进不回头，`dense` 允许每个项目回到起点找洞。

```mermaid
flowchart TD
    S["所有 grid item<br/>按 order 修改后的文档顺序"] --> A["步骤 1：放置行列都确定的项目"]
    A --> B["步骤 2：放置行确定、列自动的项目<br/>锁定行内从左到右找空位"]
    B --> C["步骤 3：确定隐式网格的列数"]
    C --> D["步骤 4：其余项目按 grid-auto-flow 方向<br/>用游标逐格扫描"]
    D --> E{"dense？"}
    E -- "否（sparse）" --> F["游标只向前，永不回头<br/>保持文档顺序，可能留洞"]
    E -- "是" --> G["每个项目都从网格起点重新找洞<br/>填满空洞，视觉顺序可能错乱"]
    F --> H["越界则扩张隐式轨道<br/>尺寸由 grid-auto-rows/columns 决定"]
    G --> H
```

**机制细节**：

- 步骤 2 的「锁定行」项目会创建一个**行内游标**，在同一行里从左到右找空位；它不会因为后面有更合适的洞而回头；
- 步骤 4 的主游标按 `grid-auto-flow` 的方向移动：`row` 时逐行填、`column` 时逐列填；
- 跨行/跨列项目占位时，算法会跳过被占用的单元格；`span` 越大，留下的洞越多；
- 所有自动放置的项目都受 `order` 影响——`order` 改变的是**放置顺序**，不只是绘制顺序。

**边界**：`dense` 只改变「找洞」策略，不改变显式定位项目的优先级；显式定位永远先于自动放置，`dense` 也抢不走它们的格子。

### 3.3 `sparse` vs `dense`：一个具体例子

3 列网格，四个项目：A 跨 2 列，B 跨 2 列，C 普通，D 普通。

| 项目 | 声明 | `sparse` 结果 | `dense` 结果 |
| --- | --- | --- | --- |
| A | `grid-column: span 2` | 第 1 行 1~2 列 | 第 1 行 1~2 列 |
| B | `grid-column: span 2` | 第 2 行 1~2 列（第 1 行第 3 列容不下两格，游标下移） | 第 2 行 1~2 列 |
| C | 自动 | 第 2 行第 3 列 | **第 1 行第 3 列**（回头填洞） |
| D | 自动 | 第 3 行第 1 列 | 第 2 行第 3 列 |

`sparse` 下第 1 行第 3 列留下空洞，D 被推到第 3 行；`dense` 下 C 回到第 1 行填洞，视觉顺序变成 A、C、B、D——**与 DOM 顺序不一致**。

**边界与代价**：

| 维度 | `sparse`（默认） | `dense` |
| --- | --- | --- |
| 文档顺序 | 视觉顺序与 DOM 顺序一致 | 可能错位 |
| 空洞 | 允许留白 | 尽量填满 |
| 键盘 Tab / 读屏顺序 | 与视觉一致 | 与视觉不一致，可能违反 WCAG 1.3.2「有意义的顺序」 |
| 适用 | 绝大多数内容布局 | 图片墙、瀑布流等「顺序不重要」的场景 |

**实践/追问**：`dense` 不是「更紧凑所以更好」。只要内容有阅读顺序（表单、文章列表、导航），就不要用；只有纯展示、无交互顺序的图库才考虑，并且要保证 DOM 顺序本身就是合理的阅读顺序。

### 3.4 显式定位、重叠与 `z-index`

**结论**：显式定位允许项目重叠——把多个项目放进同一个 `grid-area` 即可。Grid item 即使 `position: static`，`z-index` 也生效（规范明确它像 inline-block 一样参与绘制顺序）。

```css
.hero {
  display: grid;
  grid-template: 1fr / 1fr;
  min-height: 420px;
}
.hero > .bg,
.hero > .copy { grid-area: 1 / 1; }   /* 同一格，重叠 */
.hero > .copy {
  z-index: 1;
  align-self: end;
  padding: 2rem;
}
```

**边界**：`z-index` 只控制同一堆叠上下文内的顺序；父级如果有 `transform`、`opacity < 1`、`filter` 等，会创建新的堆叠上下文，跨父级的 `z-index` 比较会失效。重叠项目的可点击区域按绘制顺序决定，后绘制的在上层。

**实践/追问**：Hero 图、角标、加载遮罩都适合「同格重叠」；需要点击穿透时用 `pointer-events: none`，不要靠负 margin 硬挪。

### 3.5 仪表盘：显式区域 + 跨格

```css
.dashboard {
  display: grid;
  grid-template-columns: repeat(4, minmax(0, 1fr));
  grid-template-rows: auto minmax(240px, auto) minmax(200px, auto);
  grid-template-areas:
    "kpi-a kpi-a kpi-b kpi-b"
    "chart chart side  side"
    "chart chart side  side";
  gap: 16px;
}
.kpi-a { grid-area: kpi-a; }
.kpi-b { grid-area: kpi-b; }
.chart { grid-area: chart; }
.side  { grid-area: side; }

@media (max-width: 720px) {
  .dashboard {
    grid-template-columns: minmax(0, 1fr);
    grid-template-rows: repeat(4, auto);
    grid-template-areas:
      "kpi-a"
      "kpi-b"
      "chart"
      "side";
  }
}
```

**边界**：区域图要求矩形，`chart` 跨两行两列没问题；如果仪表盘需要「L 形」或「品字形」拼块，改用 12 列线定位更灵活。区域名过多时，维护成本会超过线定位。

---

## 4. 对齐与间距：items / content / self 三层

### 4.1 三层对齐：谁在谁里面

**结论**：Grid 的对齐分三层——`justify-items` / `align-items` 管**项目在单元格内**；`justify-content` / `align-content` 管**整组轨道在容器内**；`justify-self` / `align-self` 在单个项目上覆盖 items。`place-*` 是对应的两轴简写。

| 属性 | 对齐对象 | 轴 | 初始值 / 网格中的默认表现 |
| --- | --- | --- | --- |
| `justify-items` | 项目在网格区域内 | 行内轴 | 初始值 `legacy`，行为同 `normal`；`normal` 对无宽高比、无固有尺寸的盒子表现为 `stretch` |
| `align-items` | 项目在网格区域内 | 块轴 | 初始值 `normal`；`normal` 同样表现为 `stretch`（例外同上） |
| `justify-content` | 轨道组在容器内 | 行内轴 | `normal`，网格中表现为 `stretch`（拉伸 `auto` 轨道） |
| `align-content` | 轨道组在容器内 | 块轴 | 同上；容器有剩余空间时才可见 |
| `justify-self` / `align-self` | 单个项目 | 各自轴 | `auto`，继承父级 `items` |
| `place-items` / `place-content` / `place-self` | 上述的简写 | 两轴 | `align` 在前、`justify` 在后 |

**机制**：`normal` 在 Grid 中「leads to a behavior similar to the one of `stretch`, except for boxes with an aspect ratio or an intrinsic size where it behaves like `start`」。所以默认情况下，普通 `div` 会被拉伸填满单元格；带 `aspect-ratio` 的图片则保持比例、从起始边对齐。

**边界**：`justify-items: stretch` 只对 `auto` 尺寸的项目生效，且受 `max-width` 约束；项目有固定 `width` 时不会拉伸。`justify-content` 在轨道全是 `1fr` 时通常看不到效果，因为没有剩余空间（见 4.2）。

### 4.2 `justify-content` 为什么「没反应」

**结论**：`justify-content` 分配的是**轨道之外的剩余空间**。如果列宽用 `1fr` 吃掉了全部空间，或者轨道总宽正好等于容器，就没有可分配的空间，任何 `center` / `space-between` 都无效。

```css
/* 有效：固定轨道 + 剩余空间 */
.grid-a {
  display: grid;
  grid-template-columns: repeat(3, 120px);
  justify-content: space-between;
}

/* 无效：1fr 已占满，没有剩余空间 */
.grid-b {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  justify-content: center; /* 看不出变化 */
}
```

**边界**：按 CSS Box Alignment 3 §5.2，剩余空间为负（轨道总宽超过容器）时，`space-*` 的回落规则并不相同：

| `justify-content` | 负剩余空间时的表现 |
| --- | --- |
| `space-between` | 退化为 `start`：轨道组贴起始边，溢出全部落在末端 |
| `space-around` | 退化为 `center`：轨道组居中，向两侧同时溢出 |
| `space-evenly` | 退化为 `center`：轨道组居中，向两侧同时溢出 |

`center` 本身在负剩余时也是两侧溢出；`safe center` 可以退回 `start`，避免起始内容被裁。这与 [Flexbox 布局详解](flexbox-layout.md) §2.2 的回落表一致（flex 中 `space-between` 退化为 `flex-start`，语义等同 `start`）。

**实践/追问**：要「整组卡片居中且保持固定宽度」，用固定轨道 + `justify-content: center`；要「每张卡片等分」，用 `1fr`，不要再加 `justify-content`。

### 4.3 `gap` 与 `margin` 的差异

**结论**：`gap` 是容器级的「轨道间距」，只在轨道之间生效、不产生首尾间距、不允许负值、不参与外边距合并；`margin` 是项目级的盒模型外边距，四边都有、可为负、在常规流中会合并。

| 维度 | `gap`（`row-gap` / `column-gap`） | `margin` |
| --- | --- | --- |
| 归属 | 容器 | 项目 |
| 位置 | 仅轨道之间，容器边缘没有 | 项目四边都有 |
| 负值 | 不允许 | 允许 |
| 外边距合并 | 不参与 | 常规流中会合并；Grid 项目之间不合并，但用 margin 做 gutter 仍要处理首尾多一份 |
| 百分比 | 相对容器内容盒 | 相对包含块**宽度**（纵向百分比也按宽度算） |
| 命中测试 | gap 区域属于容器，点击不落在任何项目上 | margin 不可点击，但属于项目盒模型，会影响定位与滚动尺寸 |
| 动画 | 可过渡（现代浏览器） | 可过渡 |

```css
/* 推荐：容器统一管间距 */
.list {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(min(100%, 16rem), 1fr));
  gap: 12px 20px; /* row-gap column-gap */
}

/* 不推荐：用 margin 做 gutter，首尾会多一份 */
.list > * + * { margin-left: 20px; }
```

**边界**：`gap` 不会扩大项目的可点击区域——卡片背景、边框、padding 才是点击区，gap 是容器留白；想让整张卡片可点，用 `<a>` 包住卡片或给卡片加 `cursor: pointer` + 事件，而不是加大 gap。

**实践/追问**：Grid/Flex 里一律优先 `gap`；只有需要「某项单独偏移」「负间距重叠」时才用 margin。`margin-inline: auto` 在 Grid 项目里会吸收所在区域的多余空间，效果类似 `justify-self: center`，但会覆盖 `stretch`，这是面试里的细节题。

### 4.4 `place-self` 与单点覆盖

```css
.grid { display: grid; place-items: center; }
.grid > .full { place-self: stretch; } /* 只让这一项拉伸 */
```

**边界**：`place-self` 只影响单个项目，不改变轨道尺寸；项目被拉伸后，内部内容仍按自己的对齐规则排。`align-self: baseline` 要求项目参与基线对齐，跨行时可能把整行撑高。

---

## 5. Subgrid：共享父级轨道

### 5.1 它解决什么问题

**结论**：嵌套网格默认是「独立王国」——子网格自己算轨道，和父网格没有尺寸关系。Subgrid 让子网格在某一轴（或两轴）**直接复用父网格的轨道**，于是跨组件的「标题对齐、按钮底边对齐、表单标签对齐」不再靠魔法数字或 JS 测量。

**机制**：把 `grid-template-columns` 或 `grid-template-rows` 设为 `subgrid`，子网格就不再定义新轨道，而是继承父网格在对应轴上的轨道；子网格必须自己是一个 grid item，并跨过相应数量的父轨道。

```css
.plans {
  display: grid;
  grid-template-columns: repeat(3, minmax(0, 1fr));
  grid-template-rows: auto 1fr auto; /* 标题 / 描述 / 按钮 */
  column-gap: 20px;
  row-gap: 12px;
}

.plan {
  display: grid;
  grid-row: span 3;              /* 跨过父级 3 条行轨道 */
  grid-template-rows: subgrid;   /* 这 3 行直接复用父级轨道 */
  row-gap: 12px;
  padding: 20px;
  border: 1px solid #d0d7de;
  border-radius: 8px;
}
```

```mermaid
flowchart TB
    P["父网格：3 列 × 3 行<br/>行：auto / 1fr / auto"]
    P --> C1["卡片 A<br/>grid-row: span 3<br/>grid-template-rows: subgrid"]
    P --> C2["卡片 B<br/>grid-row: span 3<br/>grid-template-rows: subgrid"]
    P --> C3["卡片 C<br/>grid-row: span 3<br/>grid-template-rows: subgrid"]
    C1 --> R1["第 1 行 = 所有卡片的标题基线"]
    C1 --> R2["第 2 行 = 所有卡片的描述区"]
    C1 --> R3["第 3 行 = 所有卡片的按钮底边"]
```

**边界**：Subgrid 只对**直接子元素**生效；子网格内部再嵌套的网格不会自动继承。子网格在继承轴上**没有隐式轨道**——多出来的项目会挤进最后一条轨道，而不是新建一行（见 5.4）。

### 5.2 语法：单轴、双轴与跨行列

| 写法 | 含义 | 前提 |
| --- | --- | --- |
| `grid-template-rows: subgrid` | 只继承父级行轨道，列仍自定义 | 子项跨多行 |
| `grid-template-columns: subgrid` | 只继承父级列轨道，行仍自定义 | 子项跨多列 |
| `grid-template-rows: subgrid` + `grid-template-columns: subgrid` | 两轴都继承，必须分别写长属性 | 子项跨多行多列 |
| `grid-template-columns: subgrid [a] [b] [c]` | 继承的同时给线加名字 | 名字会**追加**到父级线上 |

**机制细节**：

- **线编号在子网格内重新开始**：子网格的第 1 条线是它自己的第一条线，不是父网格的全局线号。这让组件可以「位置无关」地复用——不管卡片在第几列，内部都从 1 数起；
- **命名线会传递**：父级的 `[main-start]` 等线名进入子网格，子网格可以直接 `grid-column: main-start / main-end`；子网格自己声明的线名会追加，不会覆盖父级；
- **`gap` 会继承**：父级的 `gap` / `row-gap` / `column-gap` 传入子网格，产生与父级一致的间距；子网格可以覆盖（如 `row-gap: 0`）；
- **跨行列的 subgrid**：子网格可以 `grid-column: span 2` 再 `grid-template-columns: subgrid`，继承父级两列并按父级列宽分配。

**边界**：`subgrid` 的值写在 `grid-template-columns` / `grid-template-rows` 上；`grid-template` 简写会把未列出的 `grid-template-areas` 重置为 `none`，涉及 subgrid 时建议用长属性，语义更清楚；同一轴上不能既 `subgrid` 又 `grid-template-areas`。

### 5.3 浏览器支持与降级

**结论**：Subgrid 已经是 Baseline Widely available（2023-09 起），现代浏览器可直接用；需要覆盖 Opera Mini、UC、QQ、百度等旧内核时，用 `@supports` 做渐进增强。

| 浏览器 | 起始版本 |
| --- | --- |
| Chrome / Edge | 117（114–116 默认关闭） |
| Safari / iOS Safari | 16.0 |
| Firefox | 71 |
| Opera | 103 |
| Samsung Internet | 24 |

来源：caniuse「CSS Subgrid」，2026-10 全球约 94.7%。MDN 标注「available across browsers since September 2023」。

**降级方案**：

```css
/* 默认：普通嵌套网格，能看但跨卡片不对齐 */
.plan {
  display: grid;
  grid-template-rows: auto 1fr auto;
  row-gap: 12px;
}

/* 支持 subgrid 时升级 */
@supports (grid-template-rows: subgrid) {
  .plan {
    grid-row: span 3;
    grid-template-rows: subgrid;
  }
}
```

**边界**：降级版不能靠「猜父级行高」对齐，只能接受「各卡片按钮高度不一致」；如果业务强依赖对齐，可以退到「固定行高 + `min-height`」的近似方案，或者用 JS 测量取最大高度（成本高、易抖动，不推荐）。

**实践/追问**：`@supports` 的条件要写**属性 + 值**（`grid-template-rows: subgrid`），只写 `display: grid` 会把不支持 subgrid 的浏览器也放进来。

### 5.4 常见坑

| 坑 | 现象 | 原因 / 修复 |
| --- | --- | --- |
| 子网格没跨够轨道 | 只继承了 1 行，内容挤在一起 | 加 `grid-row: span 3`（数量等于父级该轴轨道数） |
| 多出的项目堆在最后一行 | 第 4 个项目覆盖第 3 个 | 继承轴没有隐式轨道；控制项目数或改用普通网格 |
| 线号对不上 | `grid-column: 2` 指到了意料之外的列 | 子网格线号从 1 重新开始；跨组件用命名线 |
| gap 双重叠加 | 卡片内间距比预期大 | 父级 gap 已继承；子网格不要再重复加 margin |
| 父级行不是显式轨道 | 继承不到轨道，subgrid 轴没有可用的轨道尺寸 | 父级必须显式写 `grid-template-rows`，不能只靠 `grid-auto-rows` |
| 用 `grid-template` 简写同时改区域 | 未列出的 `grid-template-areas` 被重置为 `none` | 涉及 subgrid 时改用长属性，语义更清楚 |

**实践/追问**：Subgrid 的价值不在「少写几行 CSS」，而在**跨组件对齐**——卡片网格、表单的 label/control 两列、导航的分组标题。它把「对齐」从「每个组件自己算」变成「父级统一分配」，这是设计系统里最实用的部分。

---

## 6. 布局模式与选型：RAM、圣杯、仪表盘、Masonry

### 6.1 RAM：Repeat Auto Minmax 响应式卡片

**结论**：RAM 是「`repeat(auto-fill/auto-fit, minmax(最小宽度, 1fr))`」这一模式的简称，用一行声明实现「列数随容器变化、卡片等宽、间距一致」。

```css
.cards {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(min(100%, 18rem), 1fr));
  gap: 1rem;
}
```

| 变体 | 写法 | 效果 |
| --- | --- | --- |
| 稳定列宽 | `repeat(auto-fill, minmax(18rem, 1fr))` | 卡片少时右侧留白，网格稳定 |
| 少量撑满 | `repeat(auto-fit, minmax(18rem, 1fr))` | 卡片少时被拉宽 |
| 窄容器安全 | `repeat(auto-fill, minmax(min(100%, 18rem), 1fr))` | 容器 < 18rem 时单列不溢出 |
| 固定列数 | `repeat(3, minmax(0, 1fr))` | 严格 3 列，靠媒体查询切换 |

**边界**：`minmax(18rem, 1fr)` 在容器窄于 18rem 时会溢出，因为 18rem 是硬下限；`min(100%, 18rem)` 把下限变成「最多 100%」，这是现代写法的关键。`auto-fit` 在只有 1~2 张卡片时会把它们拉成巨幅，通常用 `max-width` 或改回 `auto-fill`。

### 6.2 圣杯布局：`grid-template-areas` 版

**结论**：三栏 + 头尾的圣杯布局，Grid 版只需要一张区域图；相比 float/flex 版，不需要清浮动、不需要负 margin、不需要 `min-height` hack。

```css
.holy-grail {
  min-height: 100dvh;
  display: grid;
  grid-template:
    "header header header" auto
    "nav    main   aside"  1fr
    "footer footer footer" auto
    / 200px minmax(0, 1fr) 240px;
  gap: 0;
}

.holy-grail > header { grid-area: header; }
.holy-grail > nav    { grid-area: nav; }
.holy-grail > main   { grid-area: main; min-width: 0; }
.holy-grail > aside  { grid-area: aside; }
.holy-grail > footer { grid-area: footer; }
```

**边界**：`1fr` 的中间行让 main 撑满剩余高度；如果内容超过视口，`1fr` 会按内容增长，页面正常滚动。要「main 独立滚动、头尾固定」，给 main 加 `overflow: auto` 和 `min-height: 0`——这也是 Flex 圣杯的经典坑，Grid 里同样存在。

**实践/追问**：圣杯布局面试常对比三种实现——float（负 margin + 清浮动）、flex（`order` + `flex: 1`）、grid（区域图）。Grid 版代码最短、语义最清晰，缺点是老浏览器（IE11）不支持，需要降级。

### 6.3 整页骨架与仪表盘的分工

| 场景 | 推荐 | 理由 |
| --- | --- | --- |
| 整页 header/nav/main/aside/footer | `grid-template-areas` | 结构自解释，响应式只改字符串 |
| 仪表盘 KPI + 图表 + 侧栏 | 12 列线定位或 4 列区域图 | 跨格灵活，能表达不等宽 |
| 卡片列表 | RAM（`auto-fill` + `minmax`） | 列数自适应，代码一行 |
| 表单 label/control | 两列 `subgrid` 或 `grid-template-columns: max-content 1fr` | 标签列宽统一 |
| 图片墙 | CSS columns 降级 / grid lanes（实验） | 见 6.4 |

### 6.4 Masonry：真实状态（截至 2026-11）

**结论**：CSS 瀑布流的标准化形态是 CSS Grid Level 3 的 `display: grid-lanes`（配套 `flow-tolerance`）：Safari 26.4 起支持最终语法；Chrome/Edge 140 起 flag 后提供的是替代提案，最终语法仍在实现中；Firefox 仅 Nightly 提供旧语法 `grid-template-*: masonry`；MDN 标 Experimental / Limited availability，未进 Baseline，检测用 `@supports (display: grid-lanes)`，覆盖率以 caniuse 当日为准。

| 项 | 状态 |
| --- | --- |
| 规范 | CSS Grid Layout Module Level 3（Editor's Draft），`display: grid-lanes` / `inline-grid-lanes`，配套 `flow-tolerance` |
| Safari | 26.4 起支持最终语法 |
| Chrome / Edge | 140 起 flag 后提供替代提案，最终语法仍在实现中 |
| Firefox | 仅 Nightly 提供旧语法 `grid-template-*: masonry` |
| Baseline | **未进入**；MDN 标 Experimental / Limited availability |
| 覆盖率 | 以 caniuse 当日为准 |

**机制**：grid lanes 在一个轴保持严格网格（grid axis），另一个轴按「放入当前可用空间最多的 lane」堆叠（stacking axis）。默认按列：

```css
.wall {
  display: grid-lanes;
  gap: 1rem;
  grid-template-columns: repeat(auto-fill, minmax(18rem, 1fr));
}
```

**降级方案（CSS columns）**：

```css
.wall {
  columns: 3 18rem;      /* 列数 / 最小列宽 */
  column-gap: 1rem;
}
.wall > * {
  break-inside: avoid;   /* 防止卡片被拆到两列 */
  margin-bottom: 1rem;
}

@supports (display: grid-lanes) {
  .wall {
    columns: auto;
    display: grid-lanes;
    grid-template-columns: repeat(auto-fill, minmax(18rem, 1fr));
    gap: 1rem;
  }
  .wall > * { margin-bottom: 0; }
}
```

**边界与代价**：

- `columns` 的填充顺序是**先填满第一列再填第二列**，阅读顺序是纵向的；masonry 是逐项放到最短列，阅读顺序近似横向。两者视觉相似但 DOM/视觉顺序不同，做无障碍时要选一个与 DOM 一致的方案；
- `columns` 不支持「某项跨列」，也不支持精确的项间距（只能靠 margin）；
- 除 Safari 26.4+ 外，Chrome/Edge 与 Firefox 都不能默认使用 grid lanes；检测用 `@supports (display: grid-lanes)`，覆盖率以 caniuse 当日为准；
- 旧博客里的 `grid-template-rows: masonry` 在 Chromium 里不是当前语法，照抄会失效。

**实践/追问**：面试里能说清「标准化形态是 `display: grid-lanes`（配套 `flow-tolerance`）、Safari 26.4 起支持最终语法、Chrome/Edge 140 起 flag 后只是替代提案、Firefox 仅 Nightly 旧语法、未进 Baseline」就已经超过大多数候选人；再补一句「生产用 columns 或 JS 库降级，检测用 `@supports (display: grid-lanes)`」就是完整答案。

### 6.5 Grid vs Flex：选型对照

| 维度 | Grid | Flex |
| --- | --- | --- |
| 维度 | 二维（行 + 列同时控制） | 一维（主轴 + 交叉轴） |
| 设计取向 | 布局驱动：先划轨道，再放内容 | 内容驱动：内容决定主轴尺寸，空间按 flex 分配 |
| 对齐 | 行/列两轴独立对齐，`items`/`content`/`self` 三层 | 主轴用 `justify-content`，交叉轴用 `align-items`，单行/多行行为不同 |
| 换行 | 轨道天然换行，`auto-fill` 自动列数 | 需 `flex-wrap: wrap`，换行后行间对齐弱 |
| 重叠 | 天然支持（同格放置） | 需要负 margin / 绝对定位 |
| 间距 | `gap` 两轴独立 | `gap` 仅主轴/交叉轴间距，历史上有兼容问题（现代已好） |
| 代码可读性 | 区域图自解释，适合页面骨架 | 适合工具栏、按钮组、标签流 |
| 典型场景 | 页面骨架、仪表盘、卡片网格、表单对齐 | 导航、按钮组、居中、内容驱动的流式排列 |

**选型一句话**：

- 需要「行列同时对齐」「元素重叠」「页面级骨架」→ Grid；
- 需要「内容决定尺寸」「单轴排列」「最后一项靠右」→ Flex；
- 两者可以嵌套：Grid 管页面分区，Flex 管分区内部的按钮组。

### 6.6 一个组合示例：卡片网格 + 卡内 Flex

```css
.cards {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(min(100%, 18rem), 1fr));
  gap: 1rem;
}

.card {
  display: flex;
  flex-direction: column;
  gap: 0.75rem;
  padding: 1rem;
  border: 1px solid #d0d7de;
  border-radius: 8px;
}

.card > .actions {
  margin-top: auto;   /* 按钮沉底 */
  display: flex;
  gap: 0.5rem;
  justify-content: flex-end;
}
```

**边界**：`margin-top: auto` 在 Flex 列里吸收剩余空间，让按钮沉底；如果卡片高度由 Grid 行决定（`align-items: stretch` 默认），这个技巧才有效。卡片内容高度不一致时，Grid 行会按最高卡片拉伸，其他卡片留白——这通常是想要的效果。

---

## 7. 边界与性能

### 7.1 轨道数量与布局成本

**结论**：Grid 的布局成本随「轨道数 × 跨轨道项目数」增长。一屏几十条轨道没问题；上千条轨道（比如 `repeat(1000, 1fr)` 做像素级网格）会让每次布局都付出可观的 track sizing 成本。

| 规模 | 影响 | 建议 |
| --- | --- | --- |
| < 100 条轨道 | 通常无感 | 正常使用 |
| 数百条轨道 + 大量跨格 | 布局时间上升，滚动/resize 可能掉帧 | 合并轨道、减少 `span` 项目 |
| 上千条轨道 | 明显的 style/layout 开销 | 改用虚拟列表、Canvas/SVG，或只渲染可视区 |
| 数千个项目自动放置 | DOM 成本主导，`dense` 可能反复扫描 | 分页/虚拟化，避免一次性渲染 |

**边界**：轨道数不是唯一变量——每个项目的 `min-content` 计算、跨轨道项目的分配、`dense` 的回溯都会放大成本。用 Performance 面板看 `Layout` 时长，不要凭轨道数猜。

### 7.2 隐式网格无限扩张

**结论**：自动放置的项目越多，隐式网格越有可能「无限长」。`grid-auto-flow: column` + 不定宽容器会生成大量隐式列，导致横向滚动条；`grid-auto-rows: 1fr` 在自动高度容器里不会得到等高行。

```css
/* 反例：容器高度不定，1fr 行不会等高 */
.feed {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(16rem, 1fr));
  grid-auto-rows: 1fr; /* 在 auto 高度容器里按内容高度处理，不是等分 */
}
```

**机制**：`fr` 需要「确定的可用空间」才能分配；容器高度为 `auto` 时，可用空间不确定，`1fr` 退化为内容驱动（近似 `max-content`），所以各行高度由内容决定。要等高，给容器确定高度，或用 `grid-auto-rows: minmax(200px, auto)` 设下限。

**实践/追问**：长列表用 `grid-auto-rows: minmax(120px, auto)` + 虚拟滚动；横向滚动的卡片轨道用 `grid-auto-flow: column` + `grid-auto-columns: 18rem`，并给容器 `overflow-x: auto`。

### 7.3 Grid 与容器查询、Subgrid 的配合

**结论**：容器查询负责「组件级断点」，Subgrid 负责「跨组件轨道对齐」，两者互补；但 `container-type: inline-size` 会引入尺寸 containment，组件的固有尺寸不再向外传播，Grid 的 `auto` 轨道可能因此拿不到内容宽度。

```css
.card-wrap { container-type: inline-size; }

@container (min-width: 30rem) {
  .card {
    display: grid;
    grid-template-columns: 120px minmax(0, 1fr);
    gap: 1rem;
  }
}
```

**边界**：容器查询单位 `cqw` / `cqi` 可用于轨道尺寸（如 `grid-template-columns: repeat(auto-fill, minmax(min(100%, 18cqi), 1fr))`）；但 `container-type: inline-size` 会引入尺寸 containment，组件内部的固有宽度不再向外传播——外层 Grid 的 `auto` 轨道因此可能拿不到组件的真实内容宽度，需要显式给出轨道下限。

**实践/追问**：设计系统里常见的组合是「页面级 Grid + 组件级容器查询 + 卡片内 Subgrid」；先保证组件在任意容器宽度下自洽，再用 Subgrid 做跨卡片对齐。

### 7.4 旧浏览器降级策略

**结论**：Grid 自 2017 年起就是 Baseline Widely available，2026 年不需要为现代浏览器准备 fallback；只有面向旧内核（IE11、旧 Android WebView、部分国产浏览器）时才需要。

| 策略 | 做法 | 适用 |
| --- | --- | --- |
| `@supports` 渐进增强 | 默认 Flex/float，支持 Grid 时升级 | 需要覆盖旧内核 |
| Flex fallback | 用 Flex 实现近似布局，Grid 只做增强 | 卡片网格、导航 |
| 固定宽度 + 浮动 | 老项目维护 | IE11 时代遗留 |
| 直接放弃 | 现代浏览器基线 | 大多数 2026 年新项目 |

**边界**：Autoprefixer 不能把 Grid 语法降级成 IE11 的 `-ms-grid`（两者模型不同）；IE11 的 `-ms-grid` 需要手写，且不支持 `gap`、`auto-fill`、`subgrid`。不要为了 IE11 把新代码写成两套。

**实践/追问**：面试里被问「Grid 兼容性」，答「Baseline 2017，现代项目直接用；需要旧浏览器就用 `@supports` 做增强，不要试图 polyfill 整个模型」即可。

---

## 8. 高频追问集

**Q1：`1fr` 和 `minmax(0, 1fr)` 有什么区别？为什么 `1fr` 会被内容撑破？**
期望答案：`1fr` 等价于 `minmax(auto, 1fr)`，最小值 `auto` 取项目的自动最小尺寸（通常等于 `min-content`）。轨道先按最小尺寸得到 base，容器减去 base 和 gap 后的剩余空间才按 `fr` 分；内容最小尺寸超过容器时剩余为负，`fr` 无法压缩，网格溢出。`minmax(0, 1fr)` 把轨道下限压到 0，允许轨道比内容窄；项目自身还要 `min-width: 0` 或 `overflow` 才能让内容真正收缩/滚动。

**Q2：`auto-fill` 和 `auto-fit` 的区别？什么时候用哪个？**
期望答案：两者计算重复次数的方式相同，区别在空轨道：`auto-fill` 保留空轨道（卡片少时右侧留白，网格稳定）；`auto-fit` 在放置后把空轨道折叠为 `0px` 并吞掉两侧 gap（卡片少时被拉宽）。卡片墙通常用 `auto-fill`；希望少量卡片撑满一行用 `auto-fit`，但要接受「一张卡片占满整行」。

**Q3：显式网格和隐式网格的区别？`-1` 为什么有时不灵？**
期望答案：显式网格由 `grid-template-*` 定义；隐式网格由放置越界自动扩张，尺寸由 `grid-auto-rows/columns` 决定。负编号只相对**显式网格**计数，`-1` 是显式网格最后一条线，不会跨到隐式轨道；有隐式列时 `1 / -1` 不会铺满整个视觉宽度。

**Q4：`grid-auto-flow: dense` 有什么副作用？**
期望答案：`dense` 让放置算法回头填洞，视觉顺序可能与 DOM 顺序不一致；键盘 Tab、读屏的阅读顺序仍按 DOM，导致「看到的是 D，Tab 到的是 C」。有阅读顺序的内容不要用；只有纯展示图库可用，并保证 DOM 顺序本身合理。

**Q5：`justify-items` / `align-items` 的默认值是什么？`justify-content` 为什么没效果？**
期望答案：`justify-items` 初始值 `legacy`（行为同 `normal`），`align-items` 初始值 `normal`；Grid 中 `normal` 对无宽高比、无固有尺寸的盒子表现为 `stretch`，带 `aspect-ratio` 的盒子表现为 `start`。`justify-content` 分配的是轨道之外的剩余空间，轨道用 `1fr` 占满或总宽等于容器时没有剩余空间，所以看不到效果。

**Q6：Subgrid 解决什么问题？有哪些坑？**
期望答案：让子网格继承父网格轨道，实现跨组件对齐（卡片标题/按钮、表单 label/control），不用 JS 测量。坑：子网格必须跨够轨道（`grid-row: span 3`）；线号在子网格内从 1 重新开始；父级 gap 会继承；继承轴没有隐式轨道，多出的项目挤进最后一条；`grid-template` 简写会把未列出的 `grid-template-areas` 重置为 `none`，涉及 subgrid 时建议用长属性；只对直接子元素生效。

**Q7：Grid 和 Flex 怎么选？**
期望答案：二维、行列同时对齐、重叠、页面骨架 → Grid；一维、内容驱动、单轴排列、最后一项靠右 → Flex。两者可嵌套：Grid 管分区，Flex 管分区内部。不要用 Grid 做「一行按钮」，也不要用 Flex 硬做「行列都对齐的仪表盘」。

**Q8：Masonry 现在能上生产吗？**
期望答案：截至 2026-11 不能默认使用。CSS 瀑布流的标准化形态是 CSS Grid Level 3 的 `display: grid-lanes`（配套 `flow-tolerance`）：Safari 26.4 起支持最终语法；Chrome/Edge 140 起 flag 后提供的是替代提案，最终语法仍在实现中；Firefox 仅 Nightly 提供旧语法 `grid-template-*: masonry`；MDN 标 Experimental / Limited availability，未进 Baseline，检测用 `@supports (display: grid-lanes)`，覆盖率以 caniuse 当日为准。生产用 CSS `columns` 或 JS 库降级。

**Q9：`gap` 和 `margin` 有什么区别？**
期望答案：`gap` 是容器级、只在轨道之间、无首尾间距、不允许负值、不参与外边距合并、百分比相对容器内容盒；`margin` 是项目级、四边都有、可为负、常规流中会合并。`gap` 区域属于容器，不扩大项目可点击区域；用 margin 做 gutter 要处理首尾多一份。

**Q10：为什么 `grid-auto-rows: 1fr` 没有让行等高？**
期望答案：`fr` 需要确定的可用空间；容器高度为 `auto` 时可用空间不确定，`1fr` 退化为内容驱动，各行按内容高度排。给容器确定高度，或用 `minmax(200px, auto)` 设下限；要严格等高可给项目 `aspect-ratio` 或固定行高。

---

## 9. 参考资料

- MDN · CSS Grid Layout 指南（基本概念、线/区域、auto-placement）：<https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_grid_layout>
- MDN · Subgrid（Baseline 2023-09、线号重排、命名线传递、gap 继承、无隐式轨道）：<https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_grid_layout/Subgrid>
- MDN · `repeat()`（`auto-fill` / `auto-fit` 的折叠规则、auto-repeat 限制）：<https://developer.mozilla.org/en-US/docs/Web/CSS/repeat>
- MDN · `grid-auto-flow`（`row` / `column` / `dense`、sparse 不回头）：<https://developer.mozilla.org/en-US/docs/Web/CSS/grid-auto-flow>
- MDN · `grid-template-columns`（`<flex>` 与 `minmax()`、`auto` 最小值的精确定义）：<https://developer.mozilla.org/en-US/docs/Web/CSS/grid-template-columns>
- MDN · `justify-items`（初始值 `legacy`、`normal` 在 Grid 中的 stretch 行为）：<https://developer.mozilla.org/en-US/docs/Web/CSS/justify-items>
- MDN · Grid lanes layout（原 Masonry 页面，Experimental / Limited availability）：<https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_grid_layout/Masonry_layout>
- CSS Grid Layout Module Level 1 · §8.5 Grid Item Placement Algorithm：<https://www.w3.org/TR/css-grid-1/#auto-placement-algo>
- CSS Grid Layout Module Level 1 · §11 Grid Layout Algorithm（Grid Sizing / Track Sizing）：<https://www.w3.org/TR/css-grid-1/#layout-algorithm>
- CSS Grid Layout Module Level 2 · Subgrids：<https://www.w3.org/TR/css-grid-2/#subgrids>
- CSS Grid Layout Module Level 3 · Grid Lanes：<https://drafts.csswg.org/css-grid-3/>
- caniuse · CSS Subgrid（Chrome 117 / Safari 16.0 / Firefox 71，全球约 94.7%）：<https://caniuse.com/css-subgrid>
- caniuse · CSS Grid Lanes（Safari 26.4 起最终语法；Chrome/Edge 替代提案、Firefox Nightly 旧语法；覆盖率以当日为准）：<https://caniuse.com/css-grid-lanes>
- Chrome for Developers · Brick by brick: Help us build CSS Masonry（grid lanes 语法与 140 起的替代提案）：<https://developer.chrome.com/blog/masonry-update>
- web.dev · New to the web platform in March 2026（Safari 26.4 支持 `display: grid-lanes`）：<https://web.dev/blog/web-platform-03-2026>

兄弟专题：[Flexbox 布局详解](flexbox-layout.md)、[经典布局与居中方案全解](classic-layouts-and-centering.md)、[响应式、单位体系与移动端适配](responsive-units-and-adaptation.md)、[盒模型、BFC 与文档流](box-model-bfc-and-flow.md)

---

## 附：一页速记

**模型**
1. 显式网格 `grid-template-*`，隐式网格 `grid-auto-*`；`grid` 简写重置一切，`grid-template` 只设显式部分。
2. `N` 列有 `N+1` 条线；负编号只数显式网格，`-1` 不是「视觉最后一条线」。
3. `grid-template-areas` 必须矩形；`foo-start` / `foo-end` 会合成隐式区域 `foo`。

**尺寸**
4. `fr` 分的是剩余空间；裸 `1fr` = `minmax(auto, 1fr)`，`auto` 最小值通常等于 `min-content`。
5. 防溢出两层：轨道 `minmax(0, 1fr)` + 项目 `min-width: 0` / `overflow`。
6. `auto-fill` 留空轨道，`auto-fit` 折叠空轨道；卡片墙默认 `repeat(auto-fill, minmax(min(100%, 18rem), 1fr))`。
7. Track Sizing 五阶段：初始化 → 解析固有尺寸 → 最大化 → 展开 `fr` → 拉伸 `auto`。

**放置**
8. auto-placement 四步：确定项 → 行确定项 → 定隐式列数 → 游标扫剩余；sparse 不回头，dense 回头填洞。
9. `dense` 会让视觉顺序偏离 DOM，影响 Tab/读屏顺序；有阅读顺序的内容别用。
10. 显式定位可重叠；Grid item `position: static` 也能用 `z-index`。

**对齐**
11. `justify-items` / `align-items` 管项目在格内，默认 `normal` ≈ `stretch`（带 `aspect-ratio` 则 `start`）。
12. `justify-content` / `align-content` 管轨道组在容器内；`1fr` 占满时无效果。
13. `gap` 容器级、只在轨道间、无首尾、不可负；`margin` 项目级、四边、可合并。

**Subgrid**
14. 子网格跨够父轨道 + `grid-template-rows: subgrid`，实现跨卡片对齐；线号从 1 重排，命名线与 gap 继承。
15. 继承轴无隐式轨道，多出的项目挤最后一条；涉及 subgrid 建议用长属性，`grid-template` 简写会重置未列出的 `grid-template-areas`。
16. Baseline 2023-09；Chrome/Edge 117、Safari 16.0、Firefox 71；旧内核用 `@supports` 降级。

**选型与边界**
17. RAM 做卡片，区域图做骨架，12 列/4 列做仪表盘；Grid 管二维，Flex 管一维。
18. CSS 瀑布流的标准化形态是 grid lanes（Level 3，`display: grid-lanes` + `flow-tolerance`）；Safari 26.4 起最终语法，Chrome/Edge 140 起仅替代提案，Firefox 仅 Nightly 旧语法；未进 Baseline，生产用 `columns` 降级。
19. 上千条轨道会推高布局成本；隐式网格会随项目无限扩张，长列表要虚拟化。

**一句话**
> Grid 的核心不是「能画格子」，而是「先算轨道、再放项目」这两步都可预测：轨道算错（`fr` 的最小值是 `auto`）就会溢出，放置算错（`dense` 回头）就会打乱阅读顺序；Subgrid 把轨道所有权交给父级，换来跨组件对齐，代价是嵌套网格不再独立。

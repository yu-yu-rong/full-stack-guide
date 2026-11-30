# 颜色、字体与视觉效果

> 一句话概括：颜色、字体与视觉效果看起来是 CSS 里最像「审美」的一层，实际上背后是三套可计算的系统——色彩空间决定「同一个亮度差在不同色相上是否看起来一样亮」，字体度量与加载策略决定「文字什么时候出现、出现时会不会把页面顶动」，滤镜与混合则决定「这一帧要多少 GPU 填充率、以及会不会顺手改写层叠与定位语义」；把这三套系统讲清楚，调色板、主题、字体性能与毛玻璃效果才不是碰运气。

预计阅读时间：大约 150 分钟

所属主题：[CSS 常见面试题总结](summary.md)

版本基线声明：规范依据 CSS Color 4/5、CSS Fonts 4、CSS Text 4、CSS Images 4、CSS Filters 1、CSS Masking 1；oklch/color-mix/light-dark/text-wrap 等 Baseline 年份已按 MDN 与 caniuse 核实（2026-11 现状）：`oklch()` 与 `color-mix()` 自 2023-05 起 Widely available，`light-dark()` 自 2024-05 起 Widely available，`text-wrap: balance` 为 Baseline 2024（Chrome 114 起部分、130 起完整，Safari 17.5、Firefox 121），`font-size-adjust` 为 2024-07 newly available，`backdrop-filter` 为 2024-09 newly available，`mask-image` 自 2023-12 起 Widely available，标准滚动条属性 `scrollbar-color`/`scrollbar-width` 的 Baseline 为 2025-12（Safari 26.2 才完整支持）。本文每个机制按「结论 → 机制 → 边界/代价 → 实践/追问」展开：先给可背的判断，再拆规范与浏览器行为，最后落到项目写法与面试追问。

---

## 0. 阅读路线

| 读者 | 建议阅读 | 关注点 |
| --- | --- | --- |
| 初级（1 年内） | 1.1、1.2、2.1~2.3、3.6~3.8、4.1~4.2、7（Q1、Q4、Q6） | 颜色函数怎么选、主题变量怎么写、字体栈与 line-height、渐变基本语法 |
| 中级（1~3 年） | 1.3~1.6、2.4~2.5、3.1~3.5、4.3~4.5、5.1~5.4、7（Q2、Q3、Q5、Q7） | oklch 调色板、`color-mix`、font-display 与 preload、渐变边框、滤镜与混合 |
| 高级（3 年+） | 1.7、3.9~3.10、5.5~5.6、6 全部 | 对比度计算、可变字体细节、mask/clip-path、GPU 成本与可访问性边界 |
| 选型/架构 | 2.2、3.3、5.3、6.1、6.3 | 暗色模式三种方案、字体加载策略、毛玻璃成本、forced-colors 兼容 |

目录：

1. 颜色模型：坐标、色域与感知均匀性
2. 主题与色彩工程
3. 字体与排版
4. 背景与渐变
5. 滤镜与混合
6. 性能与可访问性边界
7. 高频追问集
8. 参考资料

---

## 1. 颜色模型：坐标、色域与感知均匀性

### 1.1 七种颜色函数，三套坐标系统

**结论**：`rgb()`/`hsl()`/`hwb()` 都是 **sRGB** 的不同参数化，适合兼容与手调；`lab()`/`lch()` 是 CIELAB 及其极坐标形式，追求感知均匀；`oklab()`/`oklch()` 是 Oklab 及其极坐标形式，修正了 CIELAB 在蓝色区的色相偏移，是当下做调色板、混色与渐变的首选。选哪个不是风格问题，而是「你要不要跨色相比较亮度、要不要广色域」。

| 函数 | 色彩空间 | 坐标含义 | 感知均匀 | 能否表示 sRGB 外颜色 | 典型用途 |
| --- | --- | --- | --- | --- | --- |
| `rgb()` | sRGB（伽马编码） | R/G/B，0~255 或 0%~100% | 否 | 否 | 兼容写法、设计稿取色、回退值 |
| `hsl()` | sRGB 的极坐标 | H 0~360deg、S 0%~100%、L 0%~100% | 否（L 不是亮度） | 否 | 快速手调「同色相变亮变暗」 |
| `hwb()` | sRGB 的另一种极坐标 | H、W 白度、B 黑度（W + B 超过 100% 时按比例归一化为灰） | 否 | 否 | 「往颜色里掺白/掺黑」的直觉写法 |
| `lab()` | CIELAB（D50 白点） | L 0~100、a 绿→红、b 蓝→黄 | 较好 | 是 | 色差计算、印刷色彩 |
| `lch()` | CIELAB 极坐标 | L、C 彩度、H 色相 | 较好 | 是 | 旧版调色板方案 |
| `oklab()` | Oklab | L 0~1、a、b | 好 | 是 | `color-mix()` 默认空间、平滑混色 |
| `oklch()` | Oklab 极坐标 | L 0~1、C（100% = 0.4）、H | 好 | 是 | 设计令牌、颜色阶、hover 派生 |

**机制**：三套系统的差别在「坐标怎么定义」。

- **sRGB** 是设备参考空间，通道经过约 2.2 的伽马编码。`hsl()` 只是把 sRGB 的 RGB 立方体换成了「色相环 + 饱和度 + 亮度」的柱坐标：`L = (max + min) / 2`。所以 `hsl(60 100% 50%)`（黄）和 `hsl(240 100% 50%)`（蓝）的 `L` 都是 50%，但前者的相对亮度约 0.93、后者约 0.07——**HSL 的 L 不是感知亮度，等步长的 L 不等于等步长的明暗**。这正是「用 HSL 自动生成 hover 色，黄色几乎没变化、蓝色却瞬间发黑」的原因。
- **CIELAB** 以 D50 为白点，L 表示明度，a/b 是两个对立色轴；转成极坐标就是 `lch()`，C 是到中性轴的距离、H 是色相角。CIELAB 在蓝色区有著名的色相偏移：提高蓝色明度时色相会往紫偏，所以用它生成蓝色阶仍然会「跑色」。
- **Oklab** 由 Björn Ottosson 在 2020 年提出：先把 sRGB 线性光转换到 LMS 锥体响应，取立方根压缩，再做线性变换。它的 L 更接近人眼对明暗的感知，且色相在明度变化时更稳定。`oklch()` 是它的极坐标形式：**L 0~1、C 0~0.4（规范里 `100%` 对应 `0.4`，不是 `1`）、H 是角度；0deg 是品红，红色约在 41deg**（MDN 明确说明，和 HSL 的 0deg 红不同）。

**边界/代价**：

- **C 的上限随 L 与 H 变化**。`oklch(0.9 0.3 30)` 这类颜色超出 sRGB 甚至 P3 色域，浏览器会按 CSS Color 4 的色域映射算法（在 OKLCH 中压缩 chroma、尽量保持 L/H）映射到显示设备能表现的范围。结果是「你写的值和屏幕上看到的不是精确相等」，做品牌色精确复现时要验证。
- **色相角不通用**。把 HSL 的 `hsl(240 ...)` 直接改成 `oklch(0.5 0.1 240)`，得到的是另一个色相。品牌色应整体转换后固化成令牌，而不是手写角度。
- **兼容性不是零成本**。`oklch()` 自 2023-05 起 Baseline Widely available，但邮件客户端、PDF 生成器、部分小程序 WebView 仍可能不认；`color()`/`lab()` 的解析失败会让整条声明失效，必须留回退。
- **相对亮度与 WCAG 对比度仍按 sRGB 计算**。oklch 的 L 不能直接拿来算对比度（见 1.7）。

**实践/追问**：

```css
:root {
  --brand: #4f46e5;                    /* 回退：老环境 */
}

@supports (color: oklch(0.5 0.1 264)) {
  :root {
    --brand: oklch(0.55 0.19 264);     /* 现代环境：可预测的 L/C/H */
  }
}
```

广色域是另一层渐进增强，检测的是**显示设备**而不是浏览器语法支持：

```css
:root {
  --brand-vivid: #4f46e5;                       /* sRGB 回退 */
}

@supports (color: color(display-p3 1 1 1)) {
  @media (color-gamut: p3) {
    :root {
      --brand-vivid: color(display-p3 0.31 0.27 0.9);  /* P3 分量是 0~1，不是 0~255 */
    }
  }
}
```

`@media (color-gamut: p3)` 只在显示器能覆盖 P3 时命中；`color(display-p3 ...)` 在 sRGB 屏幕上会被色域映射到 sRGB，所以顺序必须是「先给 sRGB 回退，再在媒体查询里覆盖」。三层条件（`@supports` + `color-gamut` + 回退声明）缺一不可，否则老浏览器会拿到一条无法解析的声明而整条失效。

面试追问「为什么不用 HSL 做设计系统」时，标准答法是：HSL 的 L 不是感知亮度，跨色相无法保证「500 号色看起来一样亮」；Oklch 保持 L/C/H 三个可独立操作的维度，改亮度不会顺带改色相，改彩度不会顺带改明度，所以能生成一致的 hover/active/disabled 派生色。补一句边界：Oklch 的 C 受色域限制，不能假设所有色相都能取到同一个 C。

### 1.2 alpha 的两种写法与合成语义

**结论**：现代写法是空格分隔 + `/ alpha`（`rgb(0 0 0 / 50%)`），或 4/8 位十六进制（`#0008`、`#00000080`）；旧的逗号语法不能混用 `/`。alpha 不是「把颜色调暗」，而是让颜色与背景做 source-over 合成——**50% 黑叠在白底上得到的是中灰，不是「50% 的亮度」**。

| 写法 | 示例 | 说明 |
| --- | --- | --- |
| 空格 + 斜杠 | `rgb(0 0 0 / 50%)`、`hsl(0 0% 0% / .5)` | 现代语法；通道可用数字或百分比 |
| 4 位十六进制 | `#0008` | `#RGBA`，最后一位是 alpha，`8` ≈ 50% |
| 8 位十六进制 | `#00000080` | `#RRGGBBAA`，alpha 为 8 bit（0~255） |
| 关键字 | `transparent` | 等价于 `rgb(0 0 0 / 0)` |
| 旧语法 | `rgba(0, 0, 0, 0.5)` | 仍可用；但 `rgba(0 0 0 / .5)` 这类混写不合法 |

**机制**：source-over 合成公式为 `Cresult = Csrc × αs + Cdst × αd × (1 − αs)`（预乘前形式）。两层 50% 黑叠加：第一层把白压到 50% 灰，第二层再压一半，最终是 75% 黑，而不是 100%。这就是「半透明遮罩叠两层比一层暗得多」的来源，也是设计稿里 `rgba(0,0,0,.08)` 的阴影在深色背景上几乎不可见的原因。

**边界/代价**：

- **半透明文本的对比度无法静态计算**。文字背后是图片、渐变或视频时，WCAG 对比度必须按「最差背景」估算；工程上要么给文字加不透明底色（scrim），要么把 alpha 提到足以在任意背景上达标。
- **半透明色叠加会改变色相**。`rgb(255 0 0 / .5)` 叠在蓝底上得到紫，而不是「半亮红」；做品牌色蒙层时要在目标背景上验证，而不是只看色值。
- **`transparent` 在渐变里的历史坑**：`transparent` 是透明黑，sRGB 插值时容易在中间出现灰带。CSS Images 4 的渐变按预乘 alpha 插值，现代浏览器已大幅改善，但跨浏览器仍建议写成「同色相 + alpha 0」：`rgb(255 255 255 / 0)` 而不是 `transparent`。

**实践/追问**：需要「同一品牌色的 12% 底色」时，不要手写 `rgba`，用相对颜色或 `color-mix()` 从令牌派生（见 1.3、1.4），这样品牌色换一次，所有透明度变体一起换。

### 1.3 相对颜色语法：从一个颜色派生另一个

**结论**：相对颜色（relative color）允许把任意颜色转换到目标空间后，读取它的通道并用 `calc()` 改写：`rgb(from var(--c) r g b / 0.5)`、`oklch(from var(--brand) calc(l + 0.07) c h)`。它把「lighten/darken/alpha 变体」从预处理器函数变成了 CSS 运行时能力。

**机制**：语法是 `<function>(from <origin-color> <channels>)`。origin 会先转换到该函数对应的空间，通道关键字暴露为该空间的数值：

| 目标空间 | 可用通道关键字 | 数值范围（相对颜色中） |
| --- | --- | --- |
| `rgb()` | `r`、`g`、`b`、`alpha` | 0~255（`alpha` 0~1） |
| `hsl()` | `h`、`s`、`l`、`alpha` | `h` 角度，`s`/`l` 0~100 |
| `lab()` | `l`、`a`、`b`、`alpha` | `l` 0~100，`a`/`b` 约 ±125 |
| `lch()` | `l`、`c`、`h`、`alpha` | `l` 0~100，`c` 0~150，`h` 角度 |
| `oklab()` | `l`、`a`、`b`、`alpha` | `l` 0~1，`a`/`b` 约 ±0.4 |
| `oklch()` | `l`、`c`、`h`、`alpha` | `l` 0~1，`c` 0~0.4，`h` 0~360 |

注意：相对颜色里 `l` 是 **number**，不是百分比，所以要写 `calc(l + 0.07)`，不能写 `calc(l + 7%)`；`oklch()` 的 `c` 在相对语法中按 0~0.4 暴露（MDN 明确给出），和绝对语法里 `100% = 0.4` 对应。

```css
:root {
  --brand: oklch(0.55 0.19 264);
}

.button {
  --brand-hover: oklch(from var(--brand) calc(l + 0.06) c h);
  --brand-active: oklch(from var(--brand) calc(l - 0.05) c h);
  --brand-soft: oklch(from var(--brand) l calc(c * 0.3) h / 0.12);
  --brand-ring: oklch(from var(--brand) l c h / 0.35);

  background: var(--brand);
  box-shadow: 0 0 0 3px var(--brand-ring);
}
.button:hover { background: var(--brand-hover); }
.button:active { background: var(--brand-active); }
```

**边界/代价**：

- **支持时间晚于 oklch 本身**：Chrome 119、Safari 16.4、Firefox 128 起支持（2024 年起可用），MDN 没有给相对颜色单独挂 Baseline 徽标，生产上仍建议 `@supports (color: rgb(from red r g b))` 包一层。
- **通道值可能是 `none`**。origin 颜色若带 `none` 通道（例如某些系统颜色或 `color-mix` 结果），`calc()` 会传播 `none`，结果可能不是你以为的值；做派生色时尽量用具体颜色令牌。
- **每次使用都会在计算值阶段求值**，大量元素上滥用相对颜色会增加样式计算量；把派生结果定义在 `:root` 的自定义属性上，比在每个选择器里重复写更划算。

**实践/追问**：相对颜色的最大价值是「主题只维护一个品牌色」。深色模式下不是简单 `l + 0.06`，而是方向可能反过来（深色背景上的 hover 应该更亮），所以仍要在主题层定义 `--brand-hover` 的语义令牌，而不是在组件里硬算。

### 1.4 `color-mix()`：在指定空间里混色

**结论**：`color-mix(in oklch, var(--brand) 12%, transparent)` 是现代 CSS 的混色原语。**默认插值空间是 `oklab`**，极坐标空间默认走 `shorter hue`；混色按预乘 alpha 计算，所以「与透明色混合」得到的是半透明原色，而不是变暗的原色。

```css
:root {
  --brand: oklch(0.55 0.19 264);
}

.badge {
  background: color-mix(in oklch, var(--brand) 12%, transparent);
  border: 1px solid color-mix(in oklch, var(--brand) 30%, transparent);
  color: color-mix(in oklch, var(--brand) 70%, black);
}

.button:hover {
  background: color-mix(in oklch, var(--brand), white 12%);
}
```

**机制**：

- 语法：`color-mix(in <color-space> [<hue-interpolation-method>], <color> [<percentage>], <color> [<percentage>])`。
- 两个百分比都省略 → 50/50；只给一个 → 另一个补足到 100%；两个都给但和不为 100% → 按比例归一化。
- 默认空间是 `oklab`；`color-mix(red, blue)` 等价于 `color-mix(in oklab, red, blue)`。极坐标空间（`hsl`/`hwb`/`lch`/`oklch`）默认 `shorter hue`，需要彩虹式过渡时显式写 `longer hue`。
- 选空间的经验（MDN 的指导）：模拟光的物理混合用 `srgb-linear` 或 XYZ；要感知均匀的渐变用 `oklab`；要尽量保持彩度、避免发灰用 `oklch`；只有为了匹配某个 sRGB 设备/软件才用 `srgb`。

**边界/代价**：

- **混色不是调色**。`color-mix(in srgb, red, white)` 会发灰、色相偏移；`in oklch` 更接近设计师说的「加白」。但即便如此，混出来的中间色也不保证落在某个色阶上，设计系统仍应固化令牌。
- **与 `transparent` 混合的行为**：预乘 alpha 下得到「同色相、低 alpha」，不会变黑；但如果混的是 `black` 而不是 `transparent`，就会真的变暗。两者别混用。
- **百分比与 alpha 的交互**：`color-mix(in oklch, red 50%, transparent)` 的 alpha 是 0.5，不是 1；需要「不透明但更浅」时混白色，不要混透明。
- **兼容性**：Baseline Widely available（2023-05），但 `in <custom-color-space>`、颜色列表等扩展语法支持参差；常规 `in oklch` 已足够安全。

**实践/追问**：设计系统里用 `color-mix` 生成「12% 品牌底」「30% 边框」「70% 文字」三类 alpha 变体，比维护十几个 rgba 常量可维护得多。面试可补一句：混色空间选错，最典型的症状是「红蓝渐变中间发灰」——那是 sRGB 插值，不是浏览器 bug。

### 1.5 `currentColor` 与系统颜色

**结论**：`currentColor` 取的是**使用处元素的 `color` 计算值**，是「跟随文字颜色」的语义色；系统颜色（`Canvas`、`CanvasText`、`AccentColor` 等）则是「跟随用户主题/强制颜色模式」的语义色。两者都不是固定色值，不能拿来做精确品牌色。

**机制**：

- `currentColor` 在使用值（used value）阶段解析为该元素的 `color`。`border: 1px solid currentColor` 是边框的默认行为；SVG 的 `fill="currentColor"` 让图标跟随文字；`box-shadow: 0 0 0 3px color-mix(in srgb, currentColor 30%, transparent)` 可以做出跟随文字色的焦点环。
- 特例：在 `color` 属性自身上写 `currentColor` 等于继承值（规范定义），所以 `color: currentColor` 是无意义的 no-op，不要写。
- 系统颜色是 CSS Color 4 定义的关键字，会随 `color-scheme` 与强制颜色模式变化：

| 系统颜色 | 典型用途 |
| --- | --- |
| `Canvas` / `CanvasText` | 页面/控件背景与正文 |
| `LinkText` / `VisitedText` / `ActiveText` | 链接三态 |
| `ButtonFace` / `ButtonText` / `ButtonBorder` | 按钮表面、文字、边框 |
| `Field` / `FieldText` | 输入框背景与文字 |
| `Highlight` / `HighlightText` | 选中文本 |
| `GrayText` | 禁用文字 |
| `AccentColor` / `AccentColorText` | 强调色（复选框、进度条等） |
| `Mark` / `MarkText` | 高亮标记 |

**边界/代价**：

- 系统颜色在不同平台、不同 `color-scheme` 下值不同，不能用于品牌视觉；它们的主战场是 `forced-colors` 模式（见 6.3）。
- `currentColor` 只跟随 `color`，不跟随 `background-color`；在渐变或伪元素里使用时，解析的是该伪元素自身的 `color`（通常继承自宿主）。
- `accent-color: var(--brand)` 可以一次性给 checkbox/radio/range/progress 上品牌色（Baseline 2022），但不同浏览器对禁用态、对比度的处理不完全一致。

**实践/追问**：做单色图标系统时，优先「inline SVG + `fill="currentColor"`」或「mask + `background-color: currentColor`」，而不是为每个颜色导出多套图片；前者在暗色模式和 forced-colors 下都能自动跟随。

### 1.6 `color-scheme` 与 `light-dark()`

**结论**：`color-scheme: light dark` 告诉浏览器「这个页面支持两种配色」，于是 UA 绘制的滚动条、表单控件、默认画布、系统颜色都会跟随用户偏好；`light-dark(a, b)` 则在这个前提下，按**元素实际使用的 color scheme** 返回 a 或 b。它比 `@media (prefers-color-scheme)` 少一层媒体查询，但不能替代所有场景。

```css
:root {
  color-scheme: light dark;
  --surface: light-dark(oklch(0.99 0.002 264), oklch(0.19 0.01 264));
  --text: light-dark(oklch(0.24 0.01 264), oklch(0.93 0.006 264));
  background: var(--surface);
  color: var(--text);
}
```

**机制**：

- `color-scheme` 的取值顺序表达偏好：`light dark` 表示浅色优先、深色可接受；`dark` 表示只支持深色；`only light` 表示拒绝深色（用于强制浅色的嵌入场景）。
- `light-dark()` 的第一个参数用于「used color scheme 是 light 或没有偏好」，第二个用于 dark；它只接受 `<color>` 或 `<image>`，不能塞长度、阴影、`none` 以外的任意值。
- 元素级覆盖：`.dark-section { color-scheme: dark; }` 会让该子树内的 `light-dark()` 和系统颜色都切到深色。这也是「局部深色区块」最干净的实现。
- `light-dark()` 与 `prefers-color-scheme` 的关系：前者看的是「元素实际使用的 scheme」，后者看的是「系统偏好」。当你在 `[data-theme="light"]` 上强制 `color-scheme: light` 时，系统是深色但该子树仍走浅色——这是手动覆盖能生效的关键。

**边界/代价**：

- **必须设置 `color-scheme`**，否则 `light-dark()` 不生效（MDN 明确要求）。
- 只能切颜色/图片，切不了 `box-shadow` 的结构、背景图、间距、显示隐藏；这些仍要媒体查询或 `data-theme`。
- 旧浏览器不认 `light-dark()`。自定义属性不会在解析期校验值，所以 `--surface: #fff; --surface: light-dark(...)` 这种「双声明回退」对自定义属性无效——后一条会覆盖前一条，最终在旧浏览器里变成一个无效值。回退要写在**使用处**或 `@supports` 里。

**实践/追问**：先用 `color-scheme` + `light-dark()` 覆盖 80% 的颜色切换；需要用户手动选「浅色/深色/跟随系统」时，再用 `data-theme` 控制 `color-scheme` 的值（见 2.2）。两者不是互斥，而是分层。

### 1.7 对比度：WCAG 的 4.5:1 / 3:1 与三个陷阱

**结论**：WCAG 2.x 的可读性门槛是——普通文本对比度 ≥ **4.5:1**，大文本 ≥ **3:1**，UI 组件与图形对象 ≥ **3:1**。对比度按 sRGB 相对亮度计算，**必须在最终合成后的颜色上算**；半透明、暗色模式、渐变文字是三个高频翻车点。

**机制**：

- 相对亮度：把 sRGB 通道线性化（`c ≤ 0.03928 ? c/12.92 : ((c+0.055)/1.055)^2.4`），再按 `0.2126R + 0.7152G + 0.0722B` 加权。
- 对比度：`(L1 + 0.05) / (L2 + 0.05)`，L1 是较亮者。
- 大文本定义（WCAG）：≥ 18pt（24px）常规字重，或 ≥ 14pt（约 18.66px）粗体。
- WCAG 2.1/2.2 的 1.4.11 把 3:1 扩展到「非文本对比度」：输入框边框、图标按钮、图表关键元素、焦点指示器。WCAG 2.2 的 2.4.13 Focus Appearance（AAA）还要求焦点指示器与未聚焦状态之间有足够的对比与面积；2.4.11 Focus Not Obscured（Minimum, AA）则要求键盘焦点不被内容遮挡。

| 场景 | 门槛 | 说明 |
| --- | --- | --- |
| 正文、表单值、占位符 | 4.5:1 | 占位符同样算文本，不能因为「只是提示」就放过 |
| 大标题（≥24px 或 ≥18.66px 粗体） | 3:1 | 仅限大文本；小字加粗不算 |
| 输入框边框、图标、图表线 | 3:1 | 用于识别组件/理解内容所必需时 |
| 焦点环 | 3:1（相对相邻色） | 建议 2px 以上并留 offset |
| 禁用控件 | 1.4.3 豁免 | 但仍应可辨认，别用 0.2 透明度 |

**边界/代价（三个陷阱）**：

1. **透明度叠加**：`color: rgb(0 0 0 / .6)` 在白底上算出来的对比度约 5.7:1，但在浅灰卡片上可能掉到 4:1 以下；文字压在图片/渐变上时，必须按最暗/最亮区域分别算，或者加 scrim。**设计稿上的色值不等于屏幕上的对比度**。
2. **暗色模式陷阱**：纯白 `#fff` 配纯黑 `#000` 会产生光晕（halation），长时间阅读反而累；更常见的是把浅色模式的 `#6b7280` 灰直接搬到深色背景，结果对比度不足。深色模式要用「更亮的表面 = 更高层级」来表达 elevation，而不是靠阴影。
3. **品牌色当文字**：品牌色在白底上达标，不代表在深色底上达标；蓝色系尤其容易在深色背景上「糊掉」。做法是给文字单独定义 `--color-brand-text`，按主题取不同亮度，而不是复用按钮背景色。

**实践/追问**：

```css
:root {
  --color-text: light-dark(oklch(0.24 0.01 264), oklch(0.93 0.006 264));
  --color-text-muted: light-dark(oklch(0.46 0.012 264), oklch(0.74 0.01 264));
  --color-border-strong: light-dark(oklch(0.62 0.01 264), oklch(0.58 0.012 264));
}
@media (prefers-contrast: more) {
  :root {
    --color-text-muted: light-dark(oklch(0.34 0.01 264), oklch(0.86 0.008 264));
    --color-border-strong: light-dark(oklch(0.4 0.01 264), oklch(0.8 0.01 264));
  }
}
```

面试追问「oklch 的 L 能不能直接算对比度」：不能。oklch 的 L 是感知明度，WCAG 用的是 sRGB 相对亮度，两者非线性、不同空间；用 L 差值估算只能当启发式，正式验收要用对比度工具/axe。可以补一句 APCA（WCAG 3 草案）按感知对比度建模，但目前不是规范要求。

---

## 2. 主题与色彩工程

### 2.1 语义令牌：primitive → semantic → component 三层

**结论**：可维护的主题不是「一堆十六进制变量」，而是三层令牌：**原始色阶（primitive）→ 语义角色（semantic）→ 组件局部（component）**。组件只消费语义层，主题切换只重映射语义层，原始色阶保持不变。

| 层级 | 示例 | 谁使用 | 换主题时是否变 |
| --- | --- | --- | --- |
| Primitive | `--blue-500`、`--gray-950` | 只被 semantic 引用 | 不变 |
| Semantic | `--color-surface`、`--color-text`、`--color-border`、`--color-brand`、`--color-danger`、`--color-focus-ring` | 组件、页面 | 变 |
| Component | `--button-bg`、`--card-border` | 单个组件内部 | 通常由 semantic 派生 |

命名纪律：语义层按**角色**命名（`surface`、`text-muted`、`border-strong`），不要按外观命名（`light-gray`、`dark-blue`）——按外观命名的变量在暗色模式下会自相矛盾。

```css
:root {
  /* primitive：固定色阶，H 恒定，L 单调 */
  --brand-50:  oklch(0.971 0.014 264);
  --brand-100: oklch(0.936 0.032 264);
  --brand-200: oklch(0.885 0.062 264);
  --brand-300: oklch(0.808 0.104 264);
  --brand-400: oklch(0.704 0.152 264);
  --brand-500: oklch(0.606 0.192 264);
  --brand-600: oklch(0.541 0.196 264);
  --brand-700: oklch(0.476 0.176 264);
  --brand-800: oklch(0.408 0.142 264);
  --brand-900: oklch(0.352 0.108 264);
  --brand-950: oklch(0.262 0.074 264);

  /* semantic：按角色映射，主题切换只改这一层 */
  --color-surface: light-dark(oklch(0.99 0.002 264), oklch(0.19 0.01 264));
  --color-surface-raised: light-dark(oklch(1 0 0), oklch(0.24 0.012 264));
  --color-text: light-dark(oklch(0.24 0.01 264), oklch(0.93 0.006 264));
  --color-text-muted: light-dark(oklch(0.48 0.012 264), oklch(0.72 0.01 264));
  --color-border: light-dark(oklch(0.9 0.006 264), oklch(0.32 0.012 264));
  --color-brand: light-dark(var(--brand-600), var(--brand-300));
  --color-brand-hover: light-dark(var(--brand-700), var(--brand-200));
  --color-focus-ring: light-dark(var(--brand-600), var(--brand-300));
}
```

**边界/代价**：令牌不是越多越好。语义层膨胀到几十个（`--color-card-header-bg`）会把主题维护变成体力活；组件局部变量应在组件内部用 `color-mix()` 或相对颜色从语义层派生，而不是都提到 `:root`。另外，`light-dark()` 只能切颜色，`box-shadow` 的模糊半径、背景图、边框宽度这些结构差异仍要按主题分别定义。

**实践/追问**：Tailwind 风格的 50~950 色阶，本质是「H 恒定、L 单调、C 在中间段最高」；不要用 sRGB 的 `mix(black/white)` 去生成，否则高亮端会褪色、暗端会偏色。生成脚本可以离线跑，产物固化成 CSS 令牌提交，而不是运行时对每个元素计算。

### 2.2 暗色模式的三种方案

**结论**：三种方案各有明确适用面——`prefers-color-scheme` 直接写适合「只跟随系统、不需要手动切换」；`data-theme` + 变量适合「三态切换 + 持久化 + 局部覆盖」；`light-dark()` 适合「颜色为主、想少写代码」的场景。真实项目通常是「`data-theme` 控制 `color-scheme`，颜色值用 `light-dark()`」的组合。

| 方案 | 实现方式 | 优点 | 代价/边界 |
| --- | --- | --- | --- |
| 媒体查询直接写 | `@media (prefers-color-scheme: dark) { :root { ... } }` | 零 JS、无闪烁、SSR 安全 | 用户不能手动覆盖；无法做「浅色预览」；规则重复 |
| `data-theme` + 变量 | JS 在 `<html>` 上设 `data-theme`，CSS 按属性重映射变量 | 支持 light/dark/auto 三态、可持久化、可局部覆盖 | 需要内联脚本防闪；首屏依赖 JS；SSR 要知道主题 |
| `light-dark()` | `color-scheme: light dark` + `light-dark(a, b)` | 代码最少、天然跟随系统、可在子树覆盖 | 只能切颜色/图片；旧浏览器不支持；结构差异仍要媒体查询 |

**机制**：三态切换的关键是「auto 不是第三个颜色值，而是没有 `data-theme` 属性」。

```css
:root {
  color-scheme: light;
  --color-bg: #fff;
  --color-text: #18181b;
}

/* auto：没有 data-theme 时跟随系统 */
@media (prefers-color-scheme: dark) {
  :root:not([data-theme]) {
    color-scheme: dark;
    --color-bg: #121214;
    --color-text: #e4e4e7;
  }
}

/* 手动深色 */
:root[data-theme="dark"] {
  color-scheme: dark;
  --color-bg: #121214;
  --color-text: #e4e4e7;
}

/* 手动浅色：显式压过系统偏好 */
:root[data-theme="light"] {
  color-scheme: light;
}
```

```js
// 三态：localStorage 里存 'light' | 'dark'，没有值就是 auto
const root = document.documentElement;
const stored = localStorage.getItem('theme');
if (stored === 'light' || stored === 'dark') {
  root.dataset.theme = stored;
}
```

**边界/代价**：

- `:root:not([data-theme])` 与 `:root[data-theme="dark"]` 的优先级要算清楚：前者在媒体查询里，后者是属性选择器；两者都作用于 `:root`，靠源码顺序与 specificity 决定。把「手动覆盖」放在媒体查询之后，能保证手动值赢。
- `light-dark()` 方案下，手动覆盖要改的是 `color-scheme`，不是颜色本身：`:root[data-theme="dark"] { color-scheme: dark; }`，这样所有 `light-dark()` 一起翻转。
- 系统偏好变化（用户中途切换系统主题）时，`auto` 模式要监听 `matchMedia('(prefers-color-scheme: dark)')` 的 `change` 事件，否则页面不会实时跟着变；`light-dark()` 由浏览器自动处理，这是它的优势。

**实践/追问**：面试常问「为什么不用纯 CSS 做三态」——因为「用户手动选择」必须持久化，CSS 没有存储能力；必须有一段 JS 把选择写到 DOM 上。另一个追问是「SSR 下怎么避免 hydration mismatch」：服务端不知道 localStorage，通常用 cookie 把主题带到服务端，或接受首帧由内联脚本修正，并在框架层抑制该属性的 hydration 警告。

### 2.3 避免 FOUC/闪白：把主题初始化内联在 `<head>`

**结论**：闪白的根因是「HTML 已经绘制、主题脚本还没跑」。解法是把**同步、内联、极短**的主题脚本放在 `<head>` 里、任何样式表之前，先给 `<html>` 设好 `data-theme` 与 `color-scheme`；同时用 `<meta name="color-scheme">` 让浏览器在 CSS 到达前就用正确的画布颜色绘制。

```html
<!doctype html>
<html lang="zh-CN">
<head>
  <meta charset="utf-8">
  <meta name="color-scheme" content="light dark">
  <script>
    (function () {
      try {
        var stored = localStorage.getItem('theme');
        var prefersDark = matchMedia('(prefers-color-scheme: dark)').matches;
        var dark = stored ? stored === 'dark' : prefersDark;
        var root = document.documentElement;
        if (stored) root.dataset.theme = dark ? 'dark' : 'light';
        root.style.colorScheme = dark ? 'dark' : 'light dark';
      } catch (e) {
        /* localStorage 被禁用时退回系统偏好 */
      }
    })();
  </script>
  <link rel="stylesheet" href="/assets/app.css">
</head>
<body>...</body>
</html>
```

**机制**：

- 浏览器解析到 `<head>` 里的同步脚本会立即执行，此时 `<body>` 还没解析，更没绘制；设置 `data-theme`/`color-scheme` 后，后续样式计算直接按目标主题进行，不会先画一帧浅色再翻黑。
- `style.colorScheme` 是内联样式，优先级高于样式表，能保证在 CSS 下载完成前滚动条、表单控件、画布就是对的。
- `<meta name="color-scheme">` 让 UA 在 CSSOM 就绪前决定初始画布背景；没有它，深色主题在慢网络下仍可能闪一帧白。
- 还可以加 `<meta name="theme-color" media="(prefers-color-scheme: dark)" content="#121214">`，让移动端浏览器地址栏颜色同步。

**边界/代价**：

- **内联脚本受 CSP 限制**。有 `script-src` 的站点需要 nonce/hash；用外链同步脚本会多一个 RTT，反而更容易闪。折中是「极小的内联脚本 + nonce」。
- **不要在 `:root` 上直接写 `transition: background-color .3s`**。首屏主题初始化时，浏览器会把「默认白 → 深色」当成一次状态变化，产生 300ms 的渐变闪白。做法是等首帧后再加 `.theme-ready` 类，或只在用户主动切换时临时开启过渡。
- **SSR/静态站点**：服务端渲染的 HTML 若已经带了浅色 class，内联脚本要在绘制前改掉；React 等框架可能报 hydration 属性不一致，需要在根节点处理（例如把这个属性标记为客户端专属）。
- **localStorage 可能抛异常**（隐私模式/被禁用），脚本要 `try/catch`，失败时退回 `prefers-color-scheme`，而不是让整个页面脚本挂掉。

**实践/追问**：判断有没有闪白，不要只看本机热缓存；用 DevTools 的「Disable cache + Slow 3G」硬刷新，录屏看第一帧。另一个细节：主题切换时如果图片、`box-shadow`、`background-image` 也变，单靠 `color-scheme` 不够，仍要在 `data-theme` 上写对应规则。

### 2.4 颜色不变式：hover、disabled、focus 与边框

**结论**：主题要稳定，靠的不是「每个组件手写颜色」，而是几条**颜色不变式**：hover 只改感知亮度（保持 C/H），active 比 hover 再深一档，disabled 用透明度 + 去交互，focus 环与相邻色 3:1，边框在两种主题下都可见。把这些写成令牌或工具类，组件就不需要知道当前是什么主题。

| 状态 | 推荐做法 | 反例/代价 |
| --- | --- | --- |
| Default | `--color-brand` | 直接用 primitive，主题切换时失控 |
| Hover | `oklch(from var(--color-brand) calc(l + 0.06) c h)` 或主题令牌 | 用 `filter: brightness(1.1)` 会连带影响子元素与图片 |
| Active | 在 hover 基础上再 `-0.04` 左右 | 与 hover 差异太小，用户感知不到 |
| Disabled | `opacity: .45` + `cursor: not-allowed` + 去掉 hover | 只用 `opacity: .3` 导致文字不可读；不要只靠颜色表达禁用 |
| Focus | 2px 实线 + 2px offset，3:1 对比 | `outline: none` 且无替代，键盘用户失去位置感 |
| Border | `color-mix(in oklab, currentColor 18%, transparent)` 或语义边框令牌 | 用固定 `#e5e7eb`，深色模式下几乎不可见 |

**机制**：hover 用 oklch 的相对颜色，是因为它只改 L，不会像 `filter: brightness()` 那样把子元素、图片、阴影一起变亮，也不会像 HSL 那样在改变 L 时顺带偏色。disabled 用透明度而不是换一个灰色，是因为它要保留组件的形状与层级；但透明度会降低对比度，所以 WCAG 对「 inactive UI component」有豁免，产品上仍建议保持可辨认。

**边界/代价**：

- 深色模式下 hover 的方向要反过来：浅色主题 hover 变暗（L 减小），深色主题 hover 变亮（L 增大）。所以 `--color-brand-hover` 必须是语义令牌，不能在组件里统一写 `calc(l - 0.05)`。
- `opacity` 小于 1 会创建层叠上下文，改变 `z-index` 的作用域（但它不会成为 `fixed` 的包含块）；不要在大容器上随手加 `opacity: .99` 做动画。
- 边框的 3:1 要求只针对「识别组件所必需」的边界；纯装饰分割线可以更淡，但输入框边框通常算必需。

**实践/追问**：把「状态色」做成一个 `color-mix`/相对颜色的工具函数（或 PostCSS 函数），组件只写 `data-state="hover"`；主题层只维护 base 色。面试可答：hover 不是「加一层白色 overlay」那么简单，overlay 会改变色相与对比度，oklch 的 L 位移才是可控的。

### 2.5 颜色阶：50~950 怎么生成才不脏

**结论**：一个可用的色阶要满足三件事：**H 恒定、L 单调递减、C 在中段达到峰值**。50 接近白但保留一点色相，950 接近黑但仍有品牌倾向；中间 500/600 是主色。用 oklch 手写或脚本生成，再固化成令牌；不要用 sRGB 的「加黑/加白」直接混。

```css
/* 以 H=264 为例：L 从 0.97 降到 0.26，C 在 500~600 最高 */
:root {
  --brand-50:  oklch(0.971 0.014 264);
  --brand-100: oklch(0.936 0.032 264);
  --brand-200: oklch(0.885 0.062 264);
  --brand-300: oklch(0.808 0.104 264);
  --brand-400: oklch(0.704 0.152 264);
  --brand-500: oklch(0.606 0.192 264);
  --brand-600: oklch(0.541 0.196 264);
  --brand-700: oklch(0.476 0.176 264);
  --brand-800: oklch(0.408 0.142 264);
  --brand-900: oklch(0.352 0.108 264);
  --brand-950: oklch(0.262 0.074 264);
}
```

**机制**：L 的步长不是等差的，而是「两端密、中间疏」——50→100 只差 0.035，400→500 差 0.098；因为人眼对亮部差异更敏感，等步长会让高亮端看起来「几档几乎一样」。C 在两端收敛，是为了让 50 不至于像荧光色、950 不至于像纯黑。H 保持不变，品牌感才一致；如果每个色阶都重新取色，色阶之间会出现「跳色」。

**边界/代价**：

- 不同色相的可用 C 上限不同。黄色在 L 高时能取到较大的 C，蓝色在 L 低时 C 上限更高；一套固定的 C 曲线套到所有色相，会在某些色相上越界并被色域映射，表现为「色阶不齐」。脚本生成时要按色相裁剪 C。
- 色阶不是设计令牌的终点。组件不该直接用 `--brand-500`，而应通过 `--color-brand` 语义层；否则换主题时所有组件都要改。
- 暗色模式不是简单把色阶倒过来：深色背景上的主色通常要选更亮的档位（如 `--brand-300`），否则对比度不足。

**实践/追问**：Tailwind 的 50~950 是「生成规则的参考」，不是必须逐值复刻；品牌色固定后，用脚本在 oklch 空间按 L 曲线采样，输出 CSS 变量与设计工具同步。面试追问「为什么你的 500 和 600 看起来差别不大」——多半是 L 步长在中间段太小，或者 C 曲线没有峰值，导致中间几档挤在一起。

---

## 3. 字体与排版

### 3.1 `@font-face` 与 `src`：只发 woff2，声明清楚描述符

**结论**：2026 年的 Web 字体只需要 **WOFF2**（Brotli 压缩，三大引擎全支持）；`@font-face` 里要把 `font-weight`/`font-style` 的范围、`font-display`、`unicode-range` 写全，否则浏览器会合成字重或下载不必要的子集。

```css
@font-face {
  font-family: "InterVariable";
  src: url("/fonts/InterVariable.woff2") format("woff2") tech(variations);
  font-weight: 100 900;          /* 可变字体：声明整个轴范围 */
  font-style: normal;
  font-display: swap;
  unicode-range: U+0000-00FF, U+0131, U+0152-0153, U+2000-206F;
}
```

| 格式 | 压缩 | 支持 | 建议 |
| --- | --- | --- | --- |
| WOFF2 | Brotli | 全现代浏览器 | **唯一首选** |
| WOFF | zlib | 旧浏览器兜底 | 仅在需要支持很老的 WebView 时保留 |
| TTF/OTF | 无额外压缩 | 全支持但体积大 | 不作为 Web 首资源 |
| SVG 字体 | — | 已废弃 | 不要使用 |

**机制**：

- `format()` 是给浏览器的提示，避免下载不支持的格式；可变字体用 `tech(variations)` 声明（旧写法 `format("woff2-variations")` 仍能见到）。
- `font-weight: 100 900` 告诉浏览器这个文件覆盖整个字重轴；如果只声明 `400`，请求 `font-weight: 500` 会匹配到 400 面（不会合成粗体）；声明 `100 900` 的价值是让 450/620 等中间值真正落在变量轴上（合成粗体发生在请求 ≥600 且缺粗体面时）。
- `font-style: oblique 0deg 10deg` 可以声明倾斜轴范围；普通斜体用 `font-style: italic`。
- 字体是 CORS 资源：跨域托管时服务器必须返回 `Access-Control-Allow-Origin`，否则字体加载失败且控制台只给一条含糊的 CORS 错误。

**边界/代价**：

- `local()` 可以省一次下载，但用户本机字体版本可能和设计稿不一致，且 `local()` 的匹配依赖字体全名/PostScript 名，容易失效；品牌字体通常不建议用。
- 一个 `@font-face` 只描述一个「字面」（family + style + weight 范围 + unicode-range）；同一家族的多字重、多子集要写多条，浏览器按需下载。
- 字体文件没有「按需裁剪」的魔法：WOFF2 只压缩，不删字形；真正减小体积要靠子集化（`unicode-range` + 构建时裁剪）。

**实践/追问**：自托管时给字体加长缓存（`Cache-Control: public, max-age=31536000, immutable`），文件名带 hash；用 `preconnect` 连接第三方字体域，但更好的方案是自托管，省掉 DNS/TLS 与隐私问题。

### 3.2 `font-display`：五个值与 FOUT/FOIT 的准确语义

**结论**：`font-display` 控制字体加载期间的三段时间——**block period（文本不可见，FOIT）**、**swap period（回退字体可见，FOUT）**、**failure period（放弃本次替换）**。`block` = 长 block + 无限 swap；`swap` = 极短 block + 无限 swap；`fallback` = 极短 block + 短 swap；`optional` = 极短 block + 无 swap；`auto` 由 UA 决定。

| 值 | block period | swap period | 用户体验 | 适用 |
| --- | --- | --- | --- | --- |
| `auto` | UA 决定 | UA 决定 | 通常接近 `block` | 不推荐显式依赖 |
| `block` | 长（约 3s） | 无限 | 先 FOIT，后 FOUT | 品牌标题、图标字体（可接受短暂空白） |
| `swap` | 极短（约 100ms） | 无限 | 立即 FOUT，加载后替换 | 正文、大多数网站 |
| `fallback` | 极短（约 100ms） | 短（约 3s） | 短暂 FOIT 后 FOUT，超时则本次不换 | 折中方案 |
| `optional` | 极短（约 100ms） | 无 | 本次几乎不换字体，零 CLS | 追求稳定布局的营销页 |

> 注：MDN 只给「short / extremely small / infinite」的定性描述，具体毫秒数由浏览器实现决定；Chrome 的常见实现约为 block 3s、极短 100ms、短 swap 3s。

**机制**：时间线从「UA 尝试使用该字体」开始。block period 内若字体未就绪，用**不可见的回退字体**渲染（布局按回退字体度量走）；swap period 内用回退字体可见渲染，字体一到就替换；failure period 则本次导航不再替换。`optional` 没有 swap period，字体在极短 block 内没到就放弃，但浏览器可能在后台下载，供下一次导航使用。

```mermaid
flowchart TD
    A["HTML 解析 → CSSOM 就绪"] --> B["首次布局：文本需要字形"]
    B --> C{"字体文件已缓存？"}
    C -- "是" --> D["直接使用 Web 字体<br/>无 FOUT / FOIT"]
    C -- "否" --> E["发起字体请求<br/>（CORS 模式）"]
    E --> F["block period<br/>回退字体占位但文本不可见<br/>= FOIT"]
    F --> G{"block 结束前加载完成？"}
    G -- "是" --> H["切换到 Web 字体"]
    G -- "否" --> I{"font-display 有 swap period？"}
    I -- "有（block / swap / fallback）" --> J["swap period<br/>回退字体可见<br/>= FOUT"]
    J --> K{"swap period 内加载完成？"}
    K -- "是" --> H
    K -- "否：fallback 的短 swap 已结束" --> L["failure period<br/>本次导航不再切换"]
    K -- "否：block / swap 的 swap 无限" --> W["继续等待<br/>加载完成后仍会替换"]
    W --> H
    I -- "无（optional）" --> L
    H --> M["字形与度量变化<br/>可能触发 Layout → Paint"]
```

**与渲染管线的关系**：字体不是「画上去就完了」，它参与 **Layout**——文本的宽度、换行、行高都由字体度量决定。字体替换时，如果新字体度量与回退字体不同，整段文本会重新排版（reflow），进而重绘；如果度量被 `size-adjust`/`ascent-override` 对齐，则可能只重绘字形。这就是字体导致 CLS 的机制。

```mermaid
flowchart LR
    subgraph R["渲染管线"]
        direction LR
        S["Style<br/>解析 font-family"] --> L["Layout<br/>用字体度量排版"]
        L --> P["Paint<br/>栅格化字形"]
        P --> C["Composite"]
    end
    F["字体下载完成"] -. "度量不同 → 整段重排" .-> L
    F -. "仅字形不同 → 重绘" .-> P
```

**边界/代价**：

- `swap` 不是「没有代价」：它把 FOIT 换成了 FOUT + 可能的布局跳动。正文用 `swap` 时，必须配**度量匹配的回退字体**（`size-adjust`、`ascent-override`、`descent-override`）或 `font-size-adjust`，否则 CLS 很难看。
- `block` 的 3 秒不可见文本会伤害 LCP（如果 LCP 元素是文字），也会让用户以为页面卡住；只适合「品牌标题必须用指定字体」的场景。
- `optional` 的「零 CLS」是以「本次可能看不到品牌字体」换来的；首次访问慢网时用户看到的是回退字体，第二次访问才用上。品牌强相关的首屏要谨慎。
- `auto` 的行为由 UA 决定，不同浏览器可能不同，不要把它当稳定语义。

**实践/追问**：推荐组合是「正文 `swap` + 预加载关键字体 + 度量匹配回退」；「标题 `swap` + 预加载」；「对 CLS 极敏感的营销页 `optional`」。面试追问「FOIT 和 FOUT 分别对应哪段」——FOIT 是 block period（文本不可见），FOUT 是 swap period（回退字体可见后被替换）。

### 3.3 字体加载策略：preload、preconnect 与 crossorigin

**结论**：`preload` 能提前发起字体请求，缩短 block/swap 的时间，但**必须写 `crossorigin`**，否则预加载的请求与 CSS 触发的字体请求凭据模式不一致，浏览器会下载两次。只预加载首屏真正用到的那一个子集，不要把整个字重家族都 preload。

```html
<link rel="preconnect" href="https://fonts.example.com" crossorigin>
<link
  rel="preload"
  href="/fonts/InterVariable-latin.woff2"
  as="font"
  type="font/woff2"
  crossorigin
>
```

| 手段 | 作用 | 注意 |
| --- | --- | --- |
| `preconnect` | 提前 DNS/TLS/连接 | 只对第三方域有意义；自托管不需要 |
| `preload as="font"` | 提前下载，缩短字体就绪时间 | 必须 `crossorigin`；只预加载关键子集 |
| `font-display: swap` | 避免长时间 FOIT | 需要度量匹配回退 |
| `unicode-range` | 按字符范围拆分文件 | 浏览器只下载命中的子集 |
| 自托管 + 长缓存 | 去掉第三方 RTT、可控缓存 | 需要自己处理子集化与版本 |

**机制**：字体请求是 CORS 模式（anonymous），即使同源也按 CORS 处理；`preload` 不带 `crossorigin` 时，预加载的响应无法与后续字体请求匹配，浏览器会重新发起一次。`as="font"` + `type="font/woff2"` 让预加载优先级与资源类型正确，避免被当成普通 fetch 低优先级处理。

**边界/代价**：

- **preload 太多会适得其反**：每个 preload 都抢带宽，首屏关键 CSS/JS 可能被推迟；未使用的 preload 还会在控制台警告。一般只 preload 1~2 个文件（正文字体 + 标题字体）。
- **preload 不解决「字体文件太大」**：如果 WOFF2 有 300KB，提前 100ms 发起也只是把下载窗口前移；真正的解法是子集化与可变字体。
- **`preconnect` 对自托管无意义**，对第三方字体 CDN 有价值；但第三方 CDN 的隐私与可用性是另一层成本。
- **`font-display: optional` + preload** 仍可能「预加载了但没用上」：如果 block 窗口内没下载完，本次导航就是回退字体；预加载只是提高命中率，不保证。

**实践/追问**：面试常问「为什么 preload 字体要加 crossorigin，而同源图片不用」——因为字体规范要求按 CORS 模式获取，凭据模式不同会导致缓存键不匹配；这是「看起来多余、实则必需」的典型。另一个追问是「preload 了字体还是闪」：先看是否 `crossorigin` 缺失导致双下载，再看 `font-display` 是否是 `optional`，最后看字体文件是否被 `unicode-range` 拆成了多个子集而预加载错了文件。

### 3.4 `unicode-range`：子集化与按字符下载

**结论**：`unicode-range` 是 `@font-face` 的「字符范围过滤器」：浏览器只在页面用到范围内字符时才下载该文件；同一 `font-family` 可以挂多个不同 range 的 `@font-face`，实现「拉丁子集 + CJK 子集 + 符号子集」按需加载。

```css
/* 拉丁子集 */
@font-face {
  font-family: "Noto Sans SC";
  src: url("/fonts/noto-sans-sc-latin.woff2") format("woff2");
  unicode-range: U+0000-00FF, U+0131, U+0152-0153, U+2000-206F;
  font-display: swap;
}

/* 常用汉字子集（示例，实际由构建工具生成） */
@font-face {
  font-family: "Noto Sans SC";
  src: url("/fonts/noto-sans-sc-cjk-1.woff2") format("woff2");
  unicode-range: U+4E00-9FFF;
  font-display: swap;
}
```

**机制**：浏览器在样式计算时知道文本用到了哪些码点，再与每个 face 的 `unicode-range` 求交；没有交集的 face 不下载。Google Fonts 的 CSS 就是把一个字体拆成几十个 range 的子集，页面只加载命中的那几块。`unicode-range` 只决定「是否考虑这个 face」，不保证字形存在；如果 face 里缺某个字形，仍会继续沿 `font-family` 列表回退。

**边界/代价**：

- **CJK 子集化很难「刚刚好」**：汉字有几万个，按 unicode 区间切会让单文件仍然很大；常见做法是「常用字子集 + 动态子集（按页面文本生成）」，或者干脆用系统字体。`unicode-range` 不是压缩算法，切得再细，命中的文件里仍可能有一堆用不到的字形。
- **子集文件多了，请求数上升**：HTTP/2 多路复用能缓解，但每多一个文件就多一次解析与缓存条目；要按实际收益权衡。
- **`unicode-range` 写错会导致「字体不生效」**：范围没覆盖到实际字符（比如中文标点 U+3000-303F、全角字符 U+FF00-FFEF）时，浏览器认为该 face 不适用，直接回退。
- **不要用它做「字体切换开关」**：它是按码点匹配的，不按语言/元素匹配。

**实践/追问**：中文站点更现实的策略是「正文用系统字体栈，品牌标题用子集化的 Web 字体」；把整个中文字体（几 MB）作为正文字体，在移动端基本不可接受。面试追问「unicode-range 和 font-family 回退的关系」——前者决定某个 face 是否参与候选，后者决定候选顺序；两者是「过滤」与「排序」的关系。

### 3.5 可变字体：一个文件多字重

**结论**：可变字体（variable font）把多个字重/字宽/倾斜轴收进一个文件，通过 `font-weight: 450`、`font-stretch`、`font-style: oblique 5deg` 或 `font-variation-settings` 连续取值。它减少请求数与总体积（相比 4 个静态字重），但单文件仍可能比「只用一个静态字重」大，需要子集化。

```css
@font-face {
  font-family: "InterVariable";
  src: url("/fonts/InterVariable.woff2") format("woff2") tech(variations);
  font-weight: 100 900;
  font-stretch: 75% 125%;
  font-style: oblique 0deg 10deg;
  font-display: swap;
}

.title {
  font-weight: 620;              /* 连续取值，不需要 600/700 两档 */
  font-stretch: 90%;
  font-optical-sizing: auto;     /* 自动使用 opsz 轴 */
}

.code {
  font-variation-settings: "wght" 450, "MONO" 1;  /* 低层接口，自定义轴用大写标签 */
}
```

| 轴标签 | 含义 | 常见范围 | 高层属性 |
| --- | --- | --- | --- |
| `wght` | 字重 | 100~900 | `font-weight` |
| `wdth` | 字宽 | 75~125 | `font-stretch` |
| `slnt` | 倾斜 | -10~0 | `font-style: oblique` |
| `ital` | 斜体 | 0/1 | `font-style: italic` |
| `opsz` | 光学尺寸 | 8~144 | `font-optical-sizing` |
| 自定义（大写） | 厂商自定义 | 视字体 | 只能用 `font-variation-settings` |

**机制**：可变字体在文件里带一张「轴 + 默认值 + 范围」表，渲染时按当前轴值插值轮廓。`font-weight: 450` 这类高层属性会被映射到 `wght` 轴；`font-variation-settings` 是底层逃生舱，直接写轴标签与值，**优先级高于对应的高层属性**，未指定的轴回到默认值。自定义轴没有高层属性，只能用它。

**边界/代价**：

- **`font-variation-settings` 会覆盖高层属性**，混用时容易出现「我明明写了 `font-weight: 700` 却没变粗」——因为同一条规则里 `font-variation-settings: "wght" 400` 把它压住了。优先用高层属性，只有自定义轴才下沉。
- **可变字体不是无条件更小**：一个包含完整 CJK 字形集的变量字体可能有几 MB；变量字体适合「拉丁 + 多字重」，CJK 仍要子集化或系统字体。
- **合成与回退**：如果字体只有 `wght` 轴，写 `font-stretch: 90%` 只会匹配最近的可用宽度，浏览器不会真的把字形横向拉扁；`font-synthesis: none` 禁止的是字重/斜体/小型大写的合成，不是字宽。
- **`font-optical-sizing: auto` 是默认行为**，除非你要手动控制 `opsz`；不要同时写 `font-variation-settings: "opsz" ...`，否则自动光学尺寸失效。

**实践/追问**：面试可答「可变字体解决的是请求数与设计粒度，不是体积本身」；一个文件覆盖 100~900，比 4 个静态文件小，但比「只用 400 一个文件」大。追问「`font-weight: 450` 在静态字体上会怎样」——浏览器会在 400/500 之间选最近可用字重，或合成，具体取决于字体与浏览器。

### 3.6 中英文混排的字体栈

**结论**：字体栈的顺序是「**拉丁字体在前，CJK 字体在后，通用族最后**」。浏览器按字符逐个回退：拉丁字符先用前面的西文字体，汉字在前面的字体里没有 glyph 时继续往后找，直到 CJK 字体。把 `PingFang SC` 放在最前，会让 macOS 上的拉丁字符也用 PingFang 的西文字形（不一定难看，但跨平台不一致）；把西文字体放前面，则中文仍会回退到后面的 CJK 字体。

```css
:root {
  --font-sans:
    system-ui,
    -apple-system,
    "Segoe UI",
    Roboto,
    "Helvetica Neue",
    Arial,
    "PingFang SC",
    "Hiragino Sans GB",
    "Microsoft YaHei",
    "Noto Sans SC",
    sans-serif;

  --font-mono:
    ui-monospace,
    SFMono-Regular,
    "SF Mono",
    Menlo,
    Consolas,
    "Liberation Mono",
    "Courier New",
    monospace;
}

body {
  font-family: var(--font-sans);
}
```

**机制**：

- `system-ui` 是「平台 UI 字体」的通用族：macOS 上是 San Francisco，Windows 上是 Segoe UI，Android 上是 Roboto；它对中英文都有效，但不同平台的字形差异大。
- `-apple-system` 是旧版 Safari/macOS 的别名，`BlinkMacSystemFont` 是旧版 Chrome 的别名；现代浏览器用 `system-ui` 即可，保留它们只是为了兼容老环境。
- `PingFang SC`（macOS/iOS）、`Microsoft YaHei`（Windows）、`Noto Sans SC`（Linux/Android）、`Source Han Sans SC`（Adobe 开源）是 CJK 的主要候选；顺序按目标用户平台排。
- 末尾必须有通用族（`sans-serif`/`serif`/`monospace`），否则字体全部缺失时浏览器会使用默认字体，但显式写出来更可控。

**边界/代价**：

- **字重不齐**：PingFang SC 有 6 个字重，Microsoft YaHei 通常只有 Regular/Bold；写 `font-weight: 500` 会落到 400 面，视觉上不会变粗（请求 ≥600 且缺粗体面时才会合成）。跨平台设计尽量用 400/700 两档，或为 CJK 单独加载字体。
- **标点与全角字符**：中文引号、破折号、省略号在不同字体里的宽度与位置不同；混排时可能出现「标点跑到行首」或「中英文间距不均」。用 `line-break: strict`、`text-spacing-trim`（支持尚不完整）或手动调整。
- **`lang` 属性影响字形**：`lang="zh-CN"` 与 `lang="zh-TW"` 会选不同的汉字字形（简/繁、地区写法），也会影响 `hyphens` 与断行规则；HTML 根节点要写对。
- **`font-family` 不是「按语言选字体」**，而是「按字符回退」；同一段文本里中英文会各自命中不同字体，这是特性也是排版复杂度的来源。

**实践/追问**：面向国内用户的站点，常见栈是 `system-ui, -apple-system, "PingFang SC", "Microsoft YaHei", "Noto Sans SC", sans-serif`；面向跨平台一致性要求高的品牌站，则自托管「拉丁字体 + 思源黑体子集」，并显式声明 `font-weight` 范围。面试追问「为什么中文站点不直接把中文字体放最前」——因为中文字体里的西文字形往往不是最优，且文件大；让西文字体先命中，中文再回退，是质量与体积的折中。

### 3.7 `line-height`：无单位值与继承

**结论**：`line-height` 优先用**无单位数字**（如 `1.5`）。无单位值继承的是「数字」，每个元素用自己的 `font-size` 重新计算；带单位/百分比的值继承的是「计算后的长度」，子元素字号变大时行高不会跟着变，导致大字号标题行距过窄。

```css
body {
  font-size: 16px;
  line-height: 1.5;      /* 继承 1.5，子元素各自 × 自己的 font-size */
}

.hero-title {
  font-size: 48px;
  /* 行高 = 48 × 1.5 = 72px */
}

.card-title {
  font-size: 20px;
  line-height: 1.3;      /* 标题可以更紧 */
}
```

| 写法 | 继承的值 | 子元素 32px 时的行高 | 结果 |
| --- | --- | --- | --- |
| `line-height: 1.5` | 数字 1.5 | 32 × 1.5 = 48px | 正确缩放 |
| `line-height: 24px` | 24px | 24px | 大字号行距过窄 |
| `line-height: 150%` | 计算后的 24px | 24px | 同长度，不缩放 |

**机制**：CSS 对 `line-height` 的继承做了特殊规定：`<number>` 继承数字本身，`<length>`/`<percentage>` 继承计算值。百分比在计算值阶段就乘上了当前 `font-size`，所以子元素拿到的是固定长度。

**边界/代价**：

- `line-height: normal` 由字体决定（通常 1.15~1.2），不同字体差异大；做垂直节奏时不要依赖 `normal`。
- 行高过小会导致中文上下被裁切（尤其是 `overflow: hidden` 的容器），因为字体的 em 框大于 `line-height`；标题用 1.1~1.2 时要留 padding。
- 行高会影响可点击区域与阅读节奏；正文 1.5~1.7 是常见区间，CJK 可以到 1.7~1.8。
- `line-height` 与 `font-size` 的乘积构成垂直节奏的基本单位；间距（margin/padding）尽量取这个单位的整数倍。

**实践/追问**：垂直节奏的简单做法是「基准行高 24px（16px × 1.5），所有间距用 4/8/24 的倍数」。面试追问「为什么 `line-height: 1.5` 比 `150%` 好」——因为前者把「比例」传下去，后者把「算好的长度」传下去；在组件复用的场景里，前者不会因为父级字号不同而失真。

### 3.8 `text-wrap`：balance 与 pretty 的边界

**结论**：`text-wrap: balance` 让短文本（标题、卡片标题）按行数均衡换行，避免「最后一行只剩一个字」；`text-wrap: pretty` 让正文避免孤行/寡行（orphans/widows），但算法更慢、支持更窄。两者都是**渐进增强**，不能当作布局保证。

```css
h1, h2, .card-title {
  text-wrap: balance;
  max-width: 30ch;
}

p, .article-body {
  text-wrap: pretty;
}
```

| 值 | 作用 | 支持（2026-11） | 边界 |
| --- | --- | --- | --- |
| `balance` | 均衡各行字符数 | Baseline 2024；Chrome 114 起部分、130 起完整；Safari 17.5；Firefox 121 | 只对有限行数生效（Chromium ≤6 行，Firefox ≤10 行）；长正文不要用 |
| `pretty` | 优化孤行/寡行 | Chrome 117+；Safari 26+；Firefox 截至 2026-11 未支持（caniuse） | 算法慢，MDN 明确提示对性能有负面影响；适合正文，不适合大列表 |
| `nowrap` | 不换行 | 广泛支持 | 等价于 `white-space: nowrap` 的换行部分，溢出要自己处理 |

**机制**：`text-wrap` 是 `text-wrap-mode`（是否换行）与 `text-wrap-style`（如何换行）的简写。`balance` 会在可用宽度内尝试不同的断行方案，让各行长度尽量接近；因为要枚举，成本高，所以浏览器限制行数。`pretty` 则用更慢的算法优化段落末尾的孤行，MDN 明确说它「favoring layout over speed」。

**边界/代价**：

- `balance` 在超出行数上限时**静默退化为 `wrap`**，不是报错；所以大段正文加了也没用，反而可能让浏览器做一次无谓的计算。
- `pretty` 的 Firefox 缺失意味着「同一段文字在 Chrome 与 Firefox 的换行不同」；如果设计要求严格一致，不能依赖它。
- 两者都会与 `text-align: justify`、`hyphens`、CJK 断行交互，结果不一定符合预期；CJK 的「孤字」问题更多靠 `line-break` 与手动 `&nbsp;`/`<wbr>` 解决。
- `text-wrap: balance` 作用在块容器上，对 inline 元素无效；要作用在标题的父块上。

**实践/追问**：标题用 `balance` + `max-width`（如 20~30ch），正文用 `pretty` 作为增强；不要给表格单元格、按钮、长列表项加 `balance`。面试追问「balance 为什么只支持 6 行」——因为它是枚举式优化，行数一多组合爆炸；浏览器选择「短文本收益最大、成本可控」的折中。

### 3.9 断行、缩进与连字符

**结论**：断行相关的四个属性各管一件事：`overflow-wrap` 管「长单词/URL 放不下时是否强制断」，`word-break` 管「CJK/非 CJK 的断词规则」，`hyphens` 管「是否按语言字典加连字符」，`line-break` 管「CJK 标点的禁则」。中文首行缩进用 `text-indent: 2em`，它相对 `font-size` 缩放。

| 属性 | 常用值 | 作用 | 典型场景 |
| --- | --- | --- | --- |
| `overflow-wrap` | `normal` / `break-word` / `anywhere` | 长单词溢出时是否断 | 长 URL、用户生成内容 |
| `word-break` | `normal` / `break-all` / `keep-all` | 是否允许任意字符间断 | `break-all` 适合 CJK/URL；`keep-all` 禁止 CJK 内断 |
| `hyphens` | `none` / `manual` / `auto` | 是否按语言字典连字符 | 英文正文（需要 `lang` 与字典） |
| `line-break` | `auto` / `loose` / `normal` / `strict` | CJK 标点禁则严格度 | 中文排版避免行首标点 |

```css
.prose {
  text-indent: 2em;            /* 首行缩进两个汉字宽 */
  line-break: strict;          /* 避免「，。」出现在行首 */
  overflow-wrap: break-word;   /* 长英文/URL 不撑破容器 */
}

.prose :lang(en) {
  hyphens: auto;
}

.url {
  overflow-wrap: anywhere;     /* 比 break-word 更激进：影响 min-content 宽度 */
}
```

**机制**：

- `overflow-wrap: break-word` 只在「整词放不下」时断，且**不影响元素的最小内容宽度**（min-content）；`anywhere` 则会把「可断点」计入 min-content 计算，适合 flex/grid 里需要收缩的场景。
- `word-break: break-all` 允许在任意字符间断（包括英文单词中间），对 CJK 影响不大，对英文很难看；`keep-all` 禁止 CJK 字符间断行（主要给韩文，中文一般不需要）。
- `hyphens: auto` 需要 `lang` 属性与浏览器词典；没有词典时等于 `manual`。CJK 不使用连字符。
- `line-break: strict` 会应用更严格的 CJK 禁则（行首不能是 `，`、`。`、`）` 等），代价是可能产生更多松散行。

**边界/代价**：

- `text-indent` 只影响**块的第一行**；`hanging`/`each-line` 值支持有限，不要依赖。对 `display: flex` 的容器，`text-indent` 作用在块级盒上，不是每个 flex item。
- `overflow-wrap: anywhere` 会影响布局计算（min-content 变小），在 grid/flex 里可能让列宽比预期更窄；只在确实需要时用。
- `word-break: break-all` 对中英混排会把英文单词拆开，阅读体验差；优先 `overflow-wrap`。
- 连字符与 `text-align: justify` 一起用时，行尾会出现连字符，可能影响「复制文本」的体验。

**实践/追问**：长 URL/用户昵称的经典修法是「`min-width: 0`（flex/grid 子项）+ `overflow-wrap: anywhere`」；只写 `overflow-wrap` 但父级 `min-width: auto`，在 flex 里仍然会被撑开。面试追问「`break-word` 和 `anywhere` 的区别」——前者断行但不改 min-content，后者把断点计入固有尺寸计算。

### 3.10 数字、连字与首字下沉

**结论**：表格/价格/计时器用 `font-variant-numeric: tabular-nums` 让数字等宽；代码关闭连字用 `font-variant-ligatures: none` 或 `font-feature-settings: "liga" 0`；首字下沉用 `::first-letter` + `float`，`initial-letter` 是更语义化的渐进增强。

```css
.metrics td {
  font-variant-numeric: tabular-nums;   /* 等宽数字，列对齐 */
}

.price {
  font-variant-numeric: tabular-nums slashed-zero;
}

pre, code {
  font-variant-ligatures: none;         /* 关闭 => != 之类的连字 */
  font-feature-settings: "liga" 0, "calt" 0;
}

.drop-cap::first-letter {
  float: left;
  font-size: 3.2em;
  line-height: 1;
  padding: 0.05em 0.08em 0 0;
  font-weight: 700;
}
```

| 需求 | 高层属性 | 低层属性 | 说明 |
| --- | --- | --- | --- |
| 等宽数字 | `font-variant-numeric: tabular-nums` | `"tnum" 1` | 需要字体带 `tnum` 特性 |
| 斜杠零 | `slashed-zero` | `"zero" 1` | 区分 0/O |
| 关闭连字 | `font-variant-ligatures: none` | `"liga" 0, "clig" 0` | 代码编辑器常用 |
| 启用风格集 | 无高层等价 | `"ss01" 1`、`"cv11" 1` | 字体厂商自定义 |
| 字距 | `font-kerning: normal` | `"kern" 1` | 默认开启 |

**机制**：OpenType 字体带特性表（`tnum`、`liga`、`kern`、`ss01` 等），CSS 的 `font-variant-*` 是高层映射，`font-feature-settings` 是直接开关。高层属性可组合、可继承、语义清楚；低层属性适合字体厂商的自定义特性（风格集、字符变体），但可读性差、容易覆盖高层设置。

**边界/代价**：

- `tabular-nums` 只在字体包含该特性时生效；没有 `tnum` 的字体，数字仍然比例宽度。可以用 `font-feature-settings` 探测，或换字体。
- `::first-letter` 只作用于块级容器，且必须是内容的第一个字母；前面有空白/标点时行为因浏览器而异。`float: left` 会脱离文档流，后续行环绕，需要控制 `line-height` 与 `margin`。
- `initial-letter`（`initial-letter: 3`）语义更好，但截至 2026-11 主要是 Safari 支持，Chromium/Firefox 支持不完整；作为渐进增强，不要作为唯一方案。
- `-webkit-font-smoothing: antialiased` 只在 macOS 的 WebKit/Blink 生效，会让文字变细、对比度下降；不要在深色背景上无脑开。

**实践/追问**：财务/数据表格必须用 `tabular-nums`，否则数字列对不齐；代码块关闭连字，避免 `=>` 被渲染成箭头导致「复制出来不一样」。面试追问「`font-feature-settings` 和 `font-variant-*` 哪个优先」——底层 `font-feature-settings` 会覆盖对应的高层特性，所以两者不要同时设置同一个特性。

### 3.11 `font-size-adjust`：让回退字体的 x-height 对齐

**结论**：`font-size-adjust` 按「x-height / font-size」的比例调整字号，让不同字体在相同 `font-size` 下看起来大小一致，减少字体替换时的视觉跳变与布局抖动。它是 `@font-face` 的 `size-adjust`/`ascent-override` 之外的另一种度量对齐手段。

```css
body {
  font-family: "Inter", "Helvetica Neue", Arial, sans-serif;
  font-size-adjust: 0.52;   /* 以 x-height 比例为基准 */
}

@supports (font-size-adjust: from-font) {
  body {
    font-size-adjust: from-font;  /* 用第一个可用字体的度量 */
  }
}
```

**机制**：不同字体的 x-height 比例差异很大（有的 0.48，有的 0.56）；同样 16px，x-height 小的字体看起来更小。`font-size-adjust: 0.52` 会让浏览器调整每个字体的实际字号，使 x-height 比例接近 0.52。两值语法 `font-size-adjust: ex-height 0.52` 还能指定用哪种度量（`ex-height`、`cap-height`、`ch-width` 等），但支持更晚。

**边界/代价**：

- Baseline 2024-07 newly available；两值语法与 `from-font` 的支持更晚，使用前查目标浏览器。
- 它会改变字体的实际渲染字号，可能让行高、换行与设计稿不一致；适合「字体回退稳定性」优先的场景，不适合像素级还原。
- 与 `@font-face` 的 `size-adjust` 作用点不同：`font-size-adjust` 是元素级属性，`size-adjust` 是字体面级描述符；两者同时用会叠加，调试时要分清。

**实践/追问**：字体加载导致 CLS 的标准修法是「`size-adjust` + `ascent-override`/`descent-override` 让回退字体度量接近 Web 字体」，`font-size-adjust` 是更轻量的替代；面试可答「它对齐的是 x-height，不是行高，所以不能完全消除布局跳动」。

---

## 4. 背景与渐变

### 4.1 `background` 多层语法：颜色、图片与裁剪

**结论**：`background` 是八个子属性的简写，支持逗号分隔的多层；**只有最后一层可以带颜色**，颜色永远画在最底层。两个最容易错的默认值：`background-origin` 默认 `padding-box`，`background-clip` 默认 `border-box`——图片从 padding 区开始铺，却裁到 border 区。

```css
.hero {
  background:
    url("/images/noise.svg") center / 180px repeat,
    linear-gradient(160deg in oklch, oklch(0.72 0.16 40), oklch(0.55 0.2 300)) padding-box,
    #0f172a;
  background-clip: padding-box, padding-box, border-box;
  background-origin: padding-box;
}
```

| 子属性 | 默认值 | 作用 |
| --- | --- | --- |
| `background-image` | `none` | 图片/渐变，多层逗号分隔 |
| `background-position` | `0% 0%` | 位置，可写关键字/长度/百分比 |
| `background-size` | `auto` | `cover`/`contain`/长度；简写中用 `/` 分隔 |
| `background-repeat` | `repeat` | `no-repeat`/`repeat-x`/`repeat-y`/`space`/`round` |
| `background-attachment` | `scroll` | `fixed`/`local`；`fixed` 在移动端性能差 |
| `background-origin` | `padding-box` | 图片定位的参考框 |
| `background-clip` | `border-box` | 背景绘制的裁剪框（含 `text`） |
| `background-color` | `transparent` | 只能出现在最后一层 |

**机制**：多层背景的绘制顺序是「第一层在最上面，最后一层在最下面」；颜色作为最后一层的底色。简写里 `position / size` 必须成对出现，且 `size` 只能紧跟在 `position` 后面用 `/` 分隔。`background-clip: text` 是特例：背景被裁剪成文字形状，常配合 `color: transparent` 做渐变文字（见 4.5）。

**边界/代价**：

- `background-attachment: fixed` 在移动端（尤其 iOS）会被忽略或严重掉帧，且会触发整页重绘；做视差效果优先用 `transform`，不要用它。
- `background-origin` 与 `background-clip` 的默认值不同，是「背景图从哪开始」与「画到哪为止」两个问题；写渐变边框时经常要显式设置两者。
- 多层背景每层都可能触发绘制；全屏多层渐变 + 图片 + 噪点在低端机上成本不低，能用 CSS 渐变合成的就不要叠图片。
- 背景图没有 `alt`，不能承载信息；内容图片用 `<img>` + `object-fit`。

**实践/追问**：`background` 简写会重置所有子属性（包括 `background-color`），在覆盖某个子属性时容易把别的清掉；组件库里更稳妥的是分开写 `background-image`/`background-color`。

### 4.2 线性、径向、锥形渐变与插值空间

**结论**：`linear-gradient()` 按角度/方向过渡，`radial-gradient()` 从中心向外，`conic-gradient()` 绕中心旋转；三者都支持 `in <color-space>` 指定插值空间。**默认 sRGB 插值会让红→蓝中间发灰**，用 `in oklch` 能得到更鲜艳、更符合直觉的过渡。

```css
/* 线性：0deg 指向上，90deg 指向右，顺时针增加 */
.linear {
  background: linear-gradient(135deg in oklch, #f97316, #7c3aed);
}

/* 径向：圆形，中心在 30% 30% */
.radial {
  background: radial-gradient(circle at 30% 30% in oklch, #fde68a, #7c3aed 70%);
}

/* 锥形：从 0deg（正上方）开始，顺时针 */
.conic {
  background: conic-gradient(from 0deg at 50% 50% in oklch,
    #ef4444, #f59e0b, #84cc16, #06b6d4, #6366f1, #ef4444);
}

/* 饼图：硬停止 */
.pie {
  background: conic-gradient(#6366f1 0 40%, #22c55e 40% 70%, #f59e0b 70% 100%);
  border-radius: 50%;
}
```

| 渐变 | 方向/中心 | 常用语法 | 典型用途 |
| --- | --- | --- | --- |
| `linear-gradient()` | 角度或 `to <side>` | `135deg`、`to right` | 背景、遮罩、条纹 |
| `radial-gradient()` | 形状 + 位置 | `circle at 30% 30%`、`ellipse farthest-corner` | 光晕、聚光灯 |
| `conic-gradient()` | 起始角 + 中心 | `from 90deg at 50% 50%` | 饼图、色轮、进度环 |

**机制**：

- 线性渐变的角度：`0deg` 指向上，`90deg` 指向右，`180deg` 指向下；`to right` 等价于 `90deg`。角度是「渐变线的方向」，不是「颜色从哪开始」。
- 颜色停止点可写位置（`red 0 20%` 是双位置硬停止），不写则均匀分布；位置可以重叠/回退，形成硬边。
- 径向渐变的 `circle`/`ellipse` 与 `closest-side`/`farthest-corner` 等 sizing keyword 决定渐变范围；默认是 `farthest-corner`。
- 锥形渐变的 `0deg` 在正上方，顺时针增加；`from` 改起始角，`at` 改中心。
- 插值空间写在方向/中心之后、颜色停止之前：`linear-gradient(135deg in oklch, ...)`；极坐标空间还可加 `shorter hue`/`longer hue`。

**边界/代价**：

- **sRGB 插值的「灰带」**：红到蓝在 sRGB 里中间是暗紫灰；`in oklch` 保持彩度，中间是鲜艳紫。`in oklab` 更平滑但彩度略低。设计稿若按 sRGB 画，改用 oklch 会「变艳」，要重新对齐。
- **`transparent` 的色相问题**：`transparent` 是透明黑，和品牌色做渐变时中间可能发灰；用 `rgb(品牌色 / 0)` 或 `oklch(... / 0)` 保持色相。
- **渐变重绘**：渐变本身是绘制指令，不是图片；全屏渐变在滚动/缩放时会重绘，`background-attachment: fixed` 会放大成本。
- **色带（banding）**：低色深屏幕上大面积渐变可能出现条纹；加一层极轻的噪点（SVG feTurbulence 或半透明噪点图）可缓解。

**实践/追问**：做「品牌渐变」时，先确定插值空间再定色标；`in oklch` 适合鲜艳品牌色，`in oklab` 适合柔和过渡，`in srgb` 只在需要匹配旧设计时用。面试追问「为什么渐变中间发灰」——因为默认在 sRGB 的伽马编码值上线性插值，不是感知空间。

### 4.3 重复渐变：条纹、棋盘与网格

**结论**：`repeating-linear-gradient()`/`repeating-conic-gradient()` 用「一个周期的色标」平铺出条纹、棋盘、网格；关键是让色标在周期边界处闭合，否则接缝会错位。

```css
/* 45° 条纹 */
.stripes {
  background: repeating-linear-gradient(
    45deg,
    #111 0 10px,
    #fff 10px 20px
  );
}

/* 棋盘：一个 24px 周期内两块灰、两块白 */
.checkerboard {
  background:
    repeating-conic-gradient(#e5e7eb 0% 25%, #fff 0% 50%)
    0 0 / 24px 24px;
}

/* 网格：两条重复线性渐变叠加 */
.grid {
  background-image:
    repeating-linear-gradient(to right, rgb(0 0 0 / 0.08) 0 1px, transparent 1px 24px),
    repeating-linear-gradient(to bottom, rgb(0 0 0 / 0.08) 0 1px, transparent 1px 24px);
}
```

**机制**：重复渐变把「最后一个色标的位置」作为一个周期，超出部分循环。条纹用两个硬停止（`0 10px`、`10px 20px`）保证边界清晰；棋盘用 `repeating-conic-gradient` 在一个 2×2 的锥形周期里放四种颜色，再用 `background-size` 控制格子大小；网格是两条 1px 线 + 透明间隔的重复渐变叠加。

**边界/代价**：

- 硬停止的边界可能因抗锯齿出现 1px 模糊/缝隙；给色标留极小重叠（如 `0 10px, 10px 20px`）通常够，必要时调 `background-size` 为整数像素。
- 重复渐变在超大区域上仍是逐像素绘制；大面积棋盘/网格在低端机上不如一张平铺 PNG（但后者有请求与缩放问题）。
- `repeating-conic-gradient` 的周期与 `background-size` 必须匹配，否则棋盘会「斜切」；调试时先去掉 `background-size` 看默认周期。

**实践/追问**：用 CSS 画棋盘/网格适合「装饰性、可缩放」的场景；需要精确像素对齐的占位图，仍建议用图片。面试追问「重复渐变的周期怎么定」——最后一个色标的位置就是周期，`background-size` 只是把绘制结果缩放/平铺，不改变渐变本身的周期。

### 4.4 渐变边框：`padding-box` 技巧与 mask 方案

**结论**：渐变边框有三种做法：**双层背景**（`padding-box` 盖住内部、`border-box` 露出边框）最通用；`border-image` 最简单但**不支持 `border-radius`**；**mask 合成**能做圆角渐变环，但代码最重。

```css
/* 方案一：双层背景，支持圆角 */
.gradient-border {
  border: 1px solid transparent;
  border-radius: 16px;
  background:
    linear-gradient(var(--surface), var(--surface)) padding-box,
    linear-gradient(135deg in oklch, #f59e0b, #ec4899) border-box;
}
```

```css
/* 方案二：mask 合成，圆角渐变环 */
.ring {
  position: relative;
  border-radius: 16px;
}
.ring::before {
  content: "";
  position: absolute;
  inset: 0;
  padding: 1px;
  border-radius: inherit;
  background: linear-gradient(135deg in oklch, #f59e0b, #ec4899);
  -webkit-mask:
    linear-gradient(#000 0 0) content-box,
    linear-gradient(#000 0 0);
  -webkit-mask-composite: xor;
  mask:
    linear-gradient(#000 0 0) content-box,
    linear-gradient(#000 0 0);
  mask-composite: exclude;
  pointer-events: none;
}
```

**机制**：

- 双层背景：第一层用不透明表面色铺满 `padding-box`，第二层渐变铺 `border-box`；边框区域是透明的，于是只露出第二层的渐变。`border: 1px solid transparent` 是为了让边框占位，同时不遮挡背景。
- `border-image: linear-gradient(...) 1` 把渐变切成九宫格贴到边框上，但它按边框图像绘制，**圆角会被忽略**（仍是直角）。
- mask 方案：伪元素铺满渐变，再用两层 mask 的 `exclude`（WebKit 旧语法 `xor`）挖掉内容区，只留下 1px 环；`padding: 1px` 控制环宽。

**边界/代价**：

- 双层背景要求内部表面色是**不透明**的；如果卡片本身要半透明/毛玻璃，第一层会盖住背景，需要改用 mask 方案。
- `border-image` 的九宫格切片参数（`1`）与 `border-width` 相关，改边框宽度要同步改切片；且它不支持圆角、不参与 `box-shadow` 的常规表现。
- mask 方案在旧 WebKit 上要用 `-webkit-mask-composite: xor`，标准语法是 `mask-composite: exclude`；两套都写，顺序上标准属性在后。
- 渐变边框在 forced-colors 模式下可能完全消失；需要 `@media (forced-colors: active)` 回退为 `border: 1px solid CanvasText`。

**实践/追问**：需要圆角 + 半透明内部时用 mask；普通不透明卡片用双层背景，代码最少、兼容最好；`border-image` 只在直角边框、且不想加伪元素时用。面试追问「为什么 `border-image` 不支持圆角」——它绘制的是边框图像，不遵循 `border-radius` 的裁剪几何。

### 4.5 背景图、`aspect-ratio` 与 `object-fit`

**结论**：装饰性图片用 `background-image` + `aspect-ratio` 预留空间；内容图片用 `<img>` + `width`/`height` + `object-fit`。两者都能避免 CLS，但只有 `<img>` 有 `alt`、可被搜索引擎/读屏器理解。

```css
.cover {
  aspect-ratio: 16 / 9;
  background: url("/images/hero.avif") center / cover no-repeat;
}

.thumb {
  width: 100%;
  aspect-ratio: 1;
  object-fit: cover;
  object-position: 50% 30%;
  border-radius: 12px;
}
```

| 属性/值 | 行为 | 适用 |
| --- | --- | --- |
| `background-size: cover` | 铺满容器，可能裁切 | 装饰背景 |
| `background-size: contain` | 完整显示，可能留白 | Logo/图表 |
| `object-fit: cover` | 内容铺满，裁切 | 头像、卡片图 |
| `object-fit: contain` | 完整显示，留白 | 商品图、截图 |
| `object-fit: fill` | 拉伸（默认），会变形 | 很少用 |
| `object-fit: none` | 原始尺寸，不缩放 | 图标/像素图 |
| `object-position` | 类似 `background-position` | 控制裁切焦点 |

**机制**：`aspect-ratio` 在布局阶段预留宽高比，图片加载前后盒子大小不变，避免 CLS；`background-size: cover` 按「覆盖容器」缩放并居中裁切；`object-fit` 是替换元素的内容适配，和 `background-size` 类似但作用于 `<img>`/`<video>` 的内容。

**边界/代价**：

- `aspect-ratio` 与 `width: 100%`、`height: auto` 一起用时，浏览器按比例算高度；如果同时写死 `height`，`aspect-ratio` 会被覆盖。
- `background-image` 不会被读屏器朗读，不能放正文信息；`<img>` 的 `alt=""` 表示装饰图。
- 高 DPI 图用 `image-set()` 提供 2x，或用 `<picture>` + `srcset`；否则 1x 图在高分屏上发虚。
- `object-fit: cover` 会裁切，重要内容（人脸、文字）要配合 `object-position`；不同宽高比下裁切结果不同，要在多个断点验证。

**实践/追问**：图片 CLS 的标准修法是「`width`/`height` 属性 + CSS `aspect-ratio`」；背景图则用 `aspect-ratio` 撑住容器。面试追问「`background-size: cover` 和 `object-fit: cover` 的区别」——前者是背景绘制，后者是替换元素内容；前者没有语义/alt，后者有。

### 4.6 `background-clip: text`：渐变文字与回退

**结论**：渐变文字用 `background-clip: text`（以及 `-webkit-background-clip: text`）+ 透明文字色；必须用 `@supports` 保护，否则不支持的环境会得到「透明文字 = 看不见」。forced-colors 模式下要回退为系统文字色。

```css
.gradient-text {
  color: #6366f1;                       /* 回退色 */
  background: linear-gradient(90deg in oklch, #6366f1, #ec4899);
}

@supports ((background-clip: text) or (-webkit-background-clip: text)) {
  .gradient-text {
    -webkit-background-clip: text;
    background-clip: text;
    color: transparent;
    -webkit-text-fill-color: transparent;
  }
}

@media (forced-colors: active) {
  .gradient-text {
    background: none;
    color: CanvasText;
    -webkit-text-fill-color: CanvasText;
  }
}
```

**机制**：`background-clip: text` 把背景裁剪成文字字形；文字颜色必须透明，才能露出背景。WebKit 需要 `-webkit-` 前缀与 `-webkit-text-fill-color`，后者比 `color: transparent` 更可靠（某些 WebKit 版本对 `color` 的处理不同）。

**边界/代价**：

- **可读性**：渐变两端的对比度可能一端达标、一端不达标；渐变文字通常只用于大标题，正文不要用。
- **回退**：不支持 `background-clip: text` 时，`color: transparent` 会让文字消失；必须把透明色放在 `@supports` 内，或先给一个实色回退。
- **forced-colors**：强制颜色模式会忽略背景，透明文字直接不可见；必须显式回退 `CanvasText`。
- **打印**：部分浏览器打印时会丢弃背景，文字变透明；打印样式里要回退实色。

**实践/追问**：渐变文字是「装饰性强调」，不要用在关键信息上；如果品牌要求必须用，至少保证最暗端与背景 4.5:1。面试追问「为什么用了 `background-clip: text` 文字不见了」——多半是忘了 `color: transparent`，或者背景被 `background` 简写重置了。

### 4.7 可运行示例：渐变卡片

下面这段可以直接存成 HTML 打开，覆盖了本节的多层背景、渐变边框、`oklch`、`aspect-ratio` 与 `color-mix`：

```html
<!doctype html>
<html lang="zh-CN">
<head>
  <meta charset="utf-8">
  <meta name="color-scheme" content="light dark">
  <style>
    :root {
      color-scheme: light dark;
      --surface: light-dark(oklch(0.99 0.002 264), oklch(0.2 0.012 264));
      --text: light-dark(oklch(0.24 0.01 264), oklch(0.93 0.006 264));
      --muted: light-dark(oklch(0.5 0.012 264), oklch(0.72 0.01 264));
      --brand: oklch(0.62 0.19 300);
    }

    body {
      margin: 0;
      min-height: 100vh;
      display: grid;
      place-items: center;
      background: light-dark(oklch(0.96 0.008 264), oklch(0.14 0.01 264));
      font-family: system-ui, "PingFang SC", "Microsoft YaHei", sans-serif;
      color: var(--text);
    }

    .card {
      position: relative;
      width: min(420px, 90vw);
      padding: 28px;
      border: 1px solid transparent;
      border-radius: 20px;
      background:
        linear-gradient(var(--surface), var(--surface)) padding-box,
        linear-gradient(135deg in oklch, oklch(0.72 0.18 40), var(--brand)) border-box;
      box-shadow: 0 20px 50px -20px color-mix(in oklch, var(--brand) 45%, transparent);
    }

    .card::after {
      content: "";
      position: absolute;
      inset: 12% 10% auto auto;
      width: 120px;
      aspect-ratio: 1;
      border-radius: 50%;
      background: radial-gradient(circle at 35% 35% in oklch,
        oklch(0.9 0.12 80 / 0.9), transparent 70%);
      filter: blur(6px);
      pointer-events: none;
    }

    .eyebrow {
      margin: 0 0 8px;
      font-size: 12px;
      letter-spacing: 0.14em;
      text-transform: uppercase;
      color: var(--muted);
    }

    h2 {
      margin: 0 0 12px;
      font-size: 28px;
      line-height: 1.2;
      text-wrap: balance;
    }

    p {
      margin: 0;
      line-height: 1.65;
      color: var(--muted);
      text-wrap: pretty;
    }
  </style>
</head>
<body>
  <article class="card">
    <p class="eyebrow">CSS Visuals</p>
    <h2>颜色、字体与视觉效果</h2>
    <p>渐变边框、多层背景、oklch 调色与 text-wrap，全部用现代 CSS 完成。</p>
  </article>
</body>
</html>
```

---

## 5. 滤镜与混合

### 5.1 `filter`：函数、参数与成本

**结论**：`filter` 对元素（含子元素）应用图形滤镜，多个函数按顺序链式生效。它是**绘制后处理**，会创建层叠上下文，并让元素成为固定/绝对定位后代的包含块；`blur()`/`drop-shadow()` 在大面积上很贵。

| 函数 | 参数 | 作用 | 成本/注意 |
| --- | --- | --- | --- |
| `blur(px)` | 长度 | 高斯模糊 | GPU 填充率随面积 × 半径增长；边缘会被裁切 |
| `brightness(n)` | 数字/百分比 | 乘亮度 | 与 `opacity` 不同，会影响颜色对比 |
| `contrast(n)` | 数字/百分比 | 调整对比，围绕 0.5 灰 | 过度使用会丢暗部/亮部细节 |
| `grayscale(n)` | 0~1 | 去色 | 常用于禁用/纪念日效果 |
| `sepia(n)` | 0~1 | 棕褐色 | 复古滤镜 |
| `saturate(n)` | 数字/百分比 | 饱和度 | 与 `grayscale` 反向 |
| `hue-rotate(deg)` | 角度 | 色相旋转 | 线性矩阵近似，不是精确 HSL 旋转 |
| `invert(n)` | 0~1 | 反相 | 暗色图片 hack，慎用 |
| `opacity(n)` | 0~1 | 透明度 | 与 `opacity` 属性类似，但参与滤镜链 |
| `drop-shadow(x y blur color)` | 偏移/模糊/颜色 | 按 alpha 轮廓投影 | 比 `box-shadow` 贵；无 spread |
| `url(#id)` | SVG 滤镜 | 自定义 | 能力最强，调试最难 |

```css
.hero-image {
  filter: saturate(1.1) contrast(1.05) brightness(0.95);
}

.icon-shadow {
  filter: drop-shadow(0 4px 8px rgb(0 0 0 / 0.25));
}

.blurred {
  filter: blur(12px);
  transform: translateZ(0);  /* 某些引擎可提示合成，但不要滥用 */
}
```

**机制**：`filter` 的函数按书写顺序依次作用，前一个的输出是后一个的输入；参数为百分比时，`100%` 表示「不变」，`0%` 表示「归零」。`hue-rotate()` 用线性矩阵近似色相旋转，超出 sRGB 的中间值会被裁剪，所以大角度旋转会出现色偏。`drop-shadow()` 按元素的 alpha 通道生成阴影，透明 PNG/SVG 图标也能正确投影；`box-shadow` 按盒子矩形投影，不关心透明区域。

**边界/代价**：

- **滤镜创建包含块**：祖先元素有 `filter` 时，后代的 `position: fixed` 会相对该祖先定位，而不是视口——这是「弹窗/吸顶导航突然不 fixed」的经典根因（见 6.2）。
- **`blur()` 的边缘裁切**：滤镜区域默认是元素边界，模糊会把边缘「切掉」；需要给父级留 padding 或扩大滤镜区域。
- **`drop-shadow()` 性能**：它要遍历 alpha 通道，面积大时比 `box-shadow` 贵；不要给全屏图片加。
- **`filter` 不可继承**，但会作用于整个子树；给容器加滤镜会连带改变子元素颜色，和「只改背景」的直觉不同。

**实践/追问**：图片调色用 `filter` 很便宜（单张图），但不要用它做主题切换（会把子元素一起改）。面试追问「`drop-shadow` 和 `box-shadow` 的区别」——前者跟随 alpha 轮廓、无 spread、更贵；后者跟随盒子、有 spread、更便宜。

### 5.2 `backdrop-filter`：毛玻璃的成本与前置条件

**结论**：`backdrop-filter` 对元素**背后**的内容做滤镜，是毛玻璃效果的核心。它要求元素自身背景透明/半透明，会创建层叠上下文与 backdrop root；在滚动/动画中每帧重新采样背景，移动端成本很高。

```css
.glass {
  background: rgb(255 255 255 / 0.18);
  border: 1px solid rgb(255 255 255 / 0.3);
  -webkit-backdrop-filter: blur(16px) saturate(1.4);
  backdrop-filter: blur(16px) saturate(1.4);
}
```

**机制**：浏览器先绘制元素背后的内容，再以该结果为输入执行滤镜，最后把元素自身（背景、边框、文字）合成上去。元素必须有透明/半透明背景，否则滤镜结果被自身背景完全遮住。`backdrop-filter` 的生效范围受 **backdrop root** 限制：最近的、创建了 backdrop root 的祖先（有 `filter`、`opacity < 1`、`mask`、`clip-path`、`mix-blend-mode`、`backdrop-filter`、`will-change` 等）到元素之间的内容才会被采样。

**边界/代价**：

- **没有透明背景 = 看不出效果**：这是「代码写了但没反应」的第一大原因。
- **祖先创建 backdrop root**：如果父级有 `filter: blur(0)`、`opacity: .99`、`transform` 之外的某些属性，毛玻璃可能只采样到一小块，表现为「模糊区域不对」。
- **Safari 前缀**：Safari 长期只认 `-webkit-backdrop-filter`（无前缀支持较晚），要用 `@supports` 或双写。
- **性能**：每帧读取背景、做高斯模糊，面积越大越贵；滚动列表里的固定毛玻璃导航是掉帧重灾区。移动端建议降低模糊半径、缩小面积，或在小屏直接禁用。
- **可访问性**：`prefers-reduced-transparency` 目前尚未进入 Baseline（MDN 标 Limited availability），只能当渐进增强；仍需保证文字在模糊背景上的对比度。

**实践/追问**：

```css
@supports ((-webkit-backdrop-filter: blur(1px)) or (backdrop-filter: blur(1px))) {
  .glass {
    background: rgb(255 255 255 / 0.18);
    -webkit-backdrop-filter: blur(16px);
    backdrop-filter: blur(16px);
  }
}
```

面试追问「毛玻璃为什么卡」——因为它不是一次性绘制，而是每帧对背后区域重新采样 + 模糊；面积、半径、滚动频率三者相乘决定成本。追问「为什么没效果」——先查背景是否透明，再查祖先是否创建了 backdrop root，最后查前缀。

### 5.3 `mix-blend-mode` 与 `isolation`

**结论**：`mix-blend-mode` 让元素与**同一层叠上下文内的背景**按指定模式混合；`isolation: isolate` 创建一个隔离组，阻止内部元素与组外背景混合。混合模式不是「调色」，而是像素级的颜色运算，容易让文字对比度失控。

| 模式 | 效果 | 典型用途 |
| --- | --- | --- |
| `normal` | 不混合 | 默认 |
| `multiply` | 正片叠底，变暗 | 纹理叠加、阴影 |
| `screen` | 滤色，变亮 | 光晕、发光 |
| `overlay` | 叠加，增强对比 | 图片质感 |
| `darken` / `lighten` | 取暗/取亮 | 双色调 |
| `color-dodge` / `color-burn` | 提亮/压暗 | 高对比艺术效果 |
| `difference` / `exclusion` | 差值/排除 | 反色、故障风 |
| `hue` / `saturation` / `color` / `luminosity` | 分离色相/饱和度/颜色/明度 | 单色化、着色 |

```css
.duotone {
  position: relative;
  isolation: isolate;
}
.duotone::after {
  content: "";
  position: absolute;
  inset: 0;
  background: linear-gradient(135deg, #f97316, #7c3aed);
  mix-blend-mode: multiply;
}
```

**机制**：混合发生在「元素与其 backdrop」之间，backdrop 是同一层叠上下文内、元素之下的已绘制内容。`isolation: isolate` 会创建一个新的层叠上下文，把内部混合限制在组内，避免与页面背景发生意外混合；`opacity < 1`、`transform`、`filter` 等也会隐式创建隔离组。

**边界/代价**：

- 混合模式会改变文字/图标的实际颜色，**对比度不能再按原始色值算**；文字上叠 `multiply` 可能直接不可读。
- `mix-blend-mode` 创建层叠上下文，影响 `z-index` 与定位；调试时先看层叠关系。
- 不同浏览器对某些模式的实现有细微差异（尤其 `color-dodge`/`color-burn`），跨端一致性要求高时慎用。
- 大面积混合会强制合成/读回，滚动时可能掉帧。

**实践/追问**：双色调图片用「灰度图 + 渐变 + `multiply`/`screen`」；文字区域避免混合，或给文字加不透明底板。面试追问「`isolation` 解决什么」——防止子元素的混合模式影响到父级之外的背景，是「混合作用域」的边界。

### 5.4 `mask`：渐隐、图标着色与合成

**结论**：`mask-image` 用一张图的 alpha（或亮度）决定元素哪些部分可见，常用来做「底部渐隐」「图标换色」「异形裁切」。`mask-composite` 控制多层 mask 的合成方式；标准语法与旧 WebKit 的 `-webkit-mask-composite` 关键字不同。

```css
/* 底部渐隐 */
.fade-bottom {
  -webkit-mask-image: linear-gradient(to bottom, #000 70%, transparent);
  mask-image: linear-gradient(to bottom, #000 70%, transparent);
}

/* 图标跟随文字色：比多套 PNG 更灵活 */
.icon {
  width: 24px;
  height: 24px;
  background-color: currentColor;
  -webkit-mask: url("/icons/check.svg") center / contain no-repeat;
  mask: url("/icons/check.svg") center / contain no-repeat;
}

/* 只保留两圆相交区域 */
.intersect {
  mask-image: radial-gradient(circle at 35% 50%, #000 40%, transparent 41%),
              radial-gradient(circle at 65% 50%, #000 40%, transparent 41%);
  mask-composite: intersect;
}
```

**机制**：mask 的每个像素决定元素的可见度：`mask-mode: alpha`（默认）用 alpha 通道，`mask-mode: luminance` 用亮度。`mask-composite` 的标准值是 `add`/`subtract`/`intersect`/`exclude`；旧 WebKit 的 `-webkit-mask-composite` 用 `source-over`/`source-in`/`source-out`/`xor` 等，语义相近但不完全一一对应。`mask` 简写会重置 `mask-composite` 等子属性，混用时要注意顺序。

**边界/代价**：

- **mask 创建层叠上下文**（值非 `none` 时），并可能影响定位/合成；在动画中频繁改 mask 成本不低。
- **Safari/旧 WebKit 前缀**：`-webkit-mask-*` 仍常见；`mask-composite` 的标准值在旧 WebKit 不支持，需要双写。
- **mask 图片加载失败** = 元素完全不可见（或按 `mask-mode` 表现异常），要确保资源可用；用 CSS 渐变做 mask 更可控。
- **可访问性**：mask 只影响视觉，不影响读屏器；不要把关键信息只放在 mask 出来的图形里。

**实践/追问**：单色图标系统用「mask + `currentColor`」，比 `<img>` 多套颜色图更省、更能跟随主题；但 forced-colors 模式下 `background-color` 会被强制，图标可能消失，关键图标建议 inline SVG。面试追问「mask 和 `clip-path` 的区别」——mask 用图像/渐变控制逐像素透明度，能做羽化渐隐；`clip-path` 用几何路径硬裁切，边缘锐利、可动画。

### 5.5 `clip-path` 与 `shape-outside`

**结论**：`clip-path` 用几何形状裁切元素（`circle()`、`inset()`、`polygon()`、`path()`），裁掉的部分不显示但仍占布局空间；`shape-outside` 让浮动元素的内容轮廓影响周围文字环绕，常配合 `clip-path` 做「文字绕图」。

```css
.blob {
  clip-path: polygon(50% 0%, 100% 38%, 82% 100%, 18% 100%, 0% 38%);
}

.avatar {
  clip-path: circle(50% at 50% 50%);
}

.card {
  clip-path: inset(0 round 16px);
}

/* 文字环绕圆形头像 */
.portrait {
  float: left;
  width: 160px;
  aspect-ratio: 1;
  shape-outside: circle(50%);
  shape-margin: 1rem;
  clip-path: circle(50%);
}
```

**机制**：`clip-path` 的坐标系是元素的 border box；`circle(r at x y)`、`ellipse()`、`inset(top right bottom left round r)`、`polygon(x y, ...)`、`path("...")` 都是几何裁切。裁切不影响布局尺寸，被裁掉的区域仍参与文档流。`shape-outside` 只对浮动元素生效，定义「文字环绕的轮廓」，`shape-margin` 加外扩间距。

**边界/代价**：

- **动画限制**：`clip-path` 可在相同函数、相同点数之间插值；`polygon()` 点数不同、`path()` 命令不同都无法平滑过渡。做形变动画时保持点数一致。
- **`clip-path` 裁掉阴影**：`box-shadow` 也会被裁切；需要阴影时用外层容器或 `filter: drop-shadow()`。
- **`shape-outside` 只影响行内内容环绕**，不影响 flex/grid 布局；必须配合 `float`，而 float 本身会带来清除浮动等老问题。
- **可访问性**：裁切只是视觉，读屏器仍读完整内容；不要用 `clip-path` 隐藏敏感/关键信息（用 `display: none` 或 `visibility`）。

**实践/追问**：`clip-path` 适合「装饰性异形卡片、头像、进度环」；`shape-outside` 适合杂志式图文混排。面试追问「`clip-path` 和 `overflow: hidden` 的区别」——前者是任意几何裁切、可动画，后者是矩形裁切、影响滚动容器；前者不改变布局，后者也不改变布局但会创建滚动/裁剪上下文。

### 5.6 `object-fit`/`object-position` 与滚动条

**结论**：`object-fit` 控制替换元素内容如何适配盒子，`object-position` 控制焦点；滚动条样式有标准属性（`scrollbar-color`/`scrollbar-width`）与 WebKit 伪元素两套，能力与兼容性不同。

| 能力 | 标准属性 | `::-webkit-scrollbar` |
| --- | --- | --- |
| 宽度 | `scrollbar-width: auto / thin / none` | `width` |
| 颜色 | `scrollbar-color: <thumb> <track>` | `background`、`border-radius` |
| 圆角/内边距 | 不支持 | 支持 |
| 悬停态 | 不支持 | `:hover` |
| Firefox | 支持（64+） | 不支持 |
| Safari | 26.2 起完整支持 | 支持（旧版本唯一方案） |
| Chrome | 121+ | 支持 |

```css
.scroller {
  scrollbar-width: thin;
  scrollbar-color: var(--color-border) transparent;
  scrollbar-gutter: stable;   /* 预留滚动条槽，避免布局跳动 */
}

/* 旧 WebKit 兜底：注意与标准属性混用时可能失效 */
.scroller::-webkit-scrollbar { width: 8px; }
.scroller::-webkit-scrollbar-thumb {
  background: var(--color-border);
  border-radius: 4px;
}
```

**机制**：标准属性只暴露「宽度/颜色」两个维度，浏览器保证原生滚动条的可访问性与平台一致性；WebKit 伪元素允许完全自定义（圆角、阴影、轨道），但只在 WebKit/Blink 生效，且部分平台（macOS overlay scrollbar）会忽略宽度。`scrollbar-gutter: stable` 在容器上预留滚动条空间，避免内容出现/消失时横向跳动。

**边界/代价**：

- **混用两套方案**：设置了标准 `scrollbar-width`/`scrollbar-color` 后，Chrome 可能不再应用 `::-webkit-scrollbar` 的部分样式；要么只用标准，要么只用伪元素（并接受 Firefox 无样式）。
- **隐藏滚动条**（`scrollbar-width: none` / `::-webkit-scrollbar { display: none }`）会让键盘/触控用户失去位置感；如必须隐藏，提供其他滚动提示。
- **对比度**：滚动条 thumb 与 track 也要满足 3:1 的非文本对比（如果它是识别滚动位置所必需）；不要用几乎透明的颜色。
- **overlay scrollbar**：macOS 默认滚动条会自动隐藏，`scrollbar-color` 的效果可能只在滚动时可见。

**实践/追问**：现代项目优先用标准属性 + `scrollbar-gutter: stable`，把伪元素只当旧 WebKit 的渐进增强；不要为了「好看」把滚动条做得又细又淡。面试追问「为什么自定义滚动条在 Firefox 不生效」——Firefox 不支持 `::-webkit-scrollbar`，只支持标准属性；这是「标准 vs 私有伪元素」的典型。

---

## 6. 性能与可访问性边界

### 6.1 成本模型：模糊、阴影、渐变与混合

**结论**：视觉效果的渲染成本大致是「**受影响像素面积 × 每像素运算量 × 每帧是否重算**」。`blur`/`backdrop-filter` 是每像素卷积，最贵；大面积 `box-shadow` 与渐变是绘制成本；`mix-blend-mode` 与 `mask` 可能强制合成/读回。动画时优先动 `transform`/`opacity`，不要动 `filter`/`box-shadow`/`clip-path` 这些会触发重绘的属性。

| 效果 | 成本来源 | 高风险场景 | 降级手段 |
| --- | --- | --- | --- |
| `blur()` | 高斯卷积，面积 × 半径 | 全屏背景、滚动中 | 缩小面积/半径、静态图替代、移动端禁用 |
| `backdrop-filter` | 每帧采样背景 + 卷积 | 固定导航、滚动列表 | 降低半径、减少面积、`@media` 禁用 |
| 大面积 `box-shadow` | 模糊阴影绘制 | 卡片列表、滚动 | 分层小阴影、伪元素 + `opacity` 动画 |
| 全屏渐变 | 逐像素绘制 | `background-attachment: fixed` | 用图片/`transform` 视差 |
| `mix-blend-mode` | 合成/读回 | 大面积图片、滚动 | 限制在小元素、`isolation` 隔离 |
| `mask`/`clip-path` 动画 | 每帧重算裁剪 | 大元素形变 | 用 `transform` 替代、减少点数 |
| `filter` 动画 | 每帧重跑滤镜链 | hover 过渡 | 预渲染两态、动 `opacity` |

**机制**：合成器能把 `transform`/`opacity` 动画放到 GPU 上独立合成，不触发 layout/paint；而 `filter`、`box-shadow`、`background`、`clip-path` 的变化通常要重新绘制，`backdrop-filter` 还要重新读取背景。`will-change` 可以提前提升图层，但滥用会导致图层爆炸与内存上涨。

**边界/代价**：

- `will-change: filter` 不是万能加速：它只是提示浏览器提前分层，滤镜本身的每帧计算仍在；长期挂着还会占显存。
- `transform: translateZ(0)` 这类「强制 GPU」的旧技巧，在现代浏览器里可能反而增加合成成本；只在实测有收益时用。
- 移动端 GPU 的填充率有限，大面积半透明/模糊在低端安卓上最容易掉帧；用 `@media (max-width: 768px)` 或 `(prefers-reduced-motion)` 降级是常见策略。
- 性能问题要用 DevTools 的 Performance/Rendering 面板实测，不要凭「看起来复杂」判断。

**实践/追问**：毛玻璃导航在滚动时掉帧，优先「减小模糊半径 + 缩小高度 + 滚动时降低透明度」，而不是加 `will-change`。面试追问「为什么动画 `box-shadow` 会卡」——每一帧的阴影模糊都要重绘，且阴影面积大；改用伪元素承载阴影、只动 `opacity`。

### 6.2 滤镜、层叠上下文与包含块：联动定位

**结论**：`filter`、`backdrop-filter`、`transform`、`perspective`、`will-change`（这些属性的）、`contain: paint/layout` 会创建**固定定位后代的包含块**；`opacity < 1`、`mask`、`clip-path`、`mix-blend-mode`、`isolation`、`filter` 等会创建**层叠上下文**。两个后果经常一起出现：`position: fixed` 不再相对视口，`z-index` 的分层关系也变了。

| 属性/值 | 创建层叠上下文 | 成为 fixed 后代的包含块 |
| --- | --- | --- |
| `transform`（非 none） | 是 | 是 |
| `filter`（非 none） | 是 | 是 |
| `backdrop-filter`（非 none） | 是 | 是 |
| `perspective` | 是 | 是 |
| `will-change: transform/filter` | 是 | 是 |
| `contain: paint / layout` | 是 | 是 |
| `opacity < 1` | 是 | 否 |
| `mask` / `clip-path`（非 none） | 是 | 否 |
| `mix-blend-mode`（非 normal） | 是 | 否 |
| `isolation: isolate` | 是 | 否 |

```css
/* 反例：祖先有 filter，fixed 子元素相对祖先定位 */
.toolbar {
  filter: drop-shadow(0 2px 4px rgb(0 0 0 / 0.2));
}
.toolbar .dropdown {
  position: fixed;   /* 实际相对 .toolbar，而不是视口 */
  top: 64px;
}
```

**机制**：CSS 定位规范规定，`fixed` 元素的包含块通常是视口，但如果祖先建立了「固定定位包含块」（transform/filter/backdrop-filter/perspective/contain 等），就相对该祖先。滤镜同时创建层叠上下文，所以 `z-index` 的比较范围也被限制在该上下文内。

**边界/代价**：

- 这类问题往往在「加了一个 hover 阴影/模糊」后才出现，排查时要顺着祖先链找 `filter`/`transform`/`backdrop-filter`/`will-change`。
- 解决方式：把滤镜移到伪元素/兄弟元素上，不让它成为 fixed 元素的祖先；或者用 Portal 把弹窗挂到 `body`；或者改用 `position: absolute` + 滚动容器。
- `opacity < 1` 只创建层叠上下文、不创建 fixed 包含块，但会让子元素的 `z-index` 作用域变化；不要用它做「几乎不透明」的动画。

**实践/追问**：面试经典题「为什么给父元素加了 `filter: blur(0)` 之后 `position: fixed` 失效」——因为 `filter` 非 `none` 就成为固定定位包含块，`blur(0)` 也算非 `none`。追问「`opacity: 0.99` 会吗」——不会成为 fixed 包含块，但会创建层叠上下文。

### 6.3 可访问性：对比度偏好、强制颜色与暗色图片

**结论**：视觉效果必须给三类用户留退路：低视力/高对比需求（`prefers-contrast`）、强制颜色模式（`forced-colors`，Windows 高对比度）、减少透明/动画偏好。`forced-colors` 会覆盖作者颜色、把渐变/阴影等非 `url()` 图像强制为 `none`；`url()` 背景图通常保留但颜色/对比不可控，语义图标/信息不应只靠背景图，必须用系统颜色和边框补回。

```css
@media (prefers-contrast: more) {
  .card {
    border-color: CanvasText;   /* 或在普通模式下用更强的语义边框 */
    box-shadow: none;
  }
}

@media (forced-colors: active) {
  .card {
    border: 1px solid CanvasText;
    background: Canvas;
    color: CanvasText;
  }
  .decorative-gradient {
    background: none;
  }
  /* 只有颜色本身承载信息（图表/logo）时才关闭强制调整 */
  .brand-logo {
    forced-color-adjust: none;
  }
}
```

**机制**：

- `prefers-contrast: more` 表示用户要求更高对比；可以加深文字、加强边框、去掉低对比装饰，但不能只改颜色而破坏布局。
- `forced-colors: active` 下，浏览器用系统调色板强制覆盖 `color`、`background-color`、`border-color`、`box-shadow` 等；渐变、阴影等非 `url()` 图像会被强制为 `none`，`url()` 背景图通常保留但颜色/对比不可控。作者可以用系统颜色（`Canvas`、`CanvasText`、`ButtonText`、`Highlight`）显式适配。
- `forced-color-adjust: none` 让元素保留作者颜色，只应用于「颜色本身是内容」的场景（品牌 logo、数据可视化），滥用会导致对比度不足。
- `-ms-high-contrast` 是 IE10/Edge Legacy 的旧媒体特性（`-ms-high-contrast: active`），已被 `forced-colors` 取代；新代码不要写，但维护老项目时会遇到。

**边界/代价**：

- `forced-colors` 下渐变/阴影等非 `url()` 背景图会被强制为 `none`；`url()` 背景图通常保留但颜色/对比不可控，语义图标仍应改用 inline SVG + `fill: currentColor`，或在 forced-colors 里用 `border`/`text` 替代。
- 渐变文字（4.6）在 forced-colors 下会变透明，必须回退 `CanvasText`。
- `prefers-reduced-transparency` 尚未 Baseline（MDN 标 Limited availability），不能作为唯一降级手段；更可靠的是「默认就给不透明/高对比的回退」。
- 暗色模式图片：`filter: invert()`/`brightness()` 的 hack 会把品牌色一起改掉，且对照片效果差；优先 `<picture>` + `media="(prefers-color-scheme: dark)"` 提供专门素材，或用 `currentColor` 的 SVG。

**实践/追问**：

```html
<picture>
  <source srcset="/images/hero-dark.avif" media="(prefers-color-scheme: dark)" type="image/avif">
  <img src="/images/hero-light.avif" alt="产品界面截图" width="1200" height="630">
</picture>
```

面试追问「forced-colors 下怎么保证图标可见」——不要用背景图承载语义图标，改用 inline SVG/`currentColor` 或系统颜色；必须保留的品牌图形用 `forced-color-adjust: none`，但要自己保证对比度。

### 6.4 上线前检查清单

| 检查项 | 方法 | 常见问题 |
| --- | --- | --- |
| 文本对比度 | DevTools/axe 按最终合成色检查 | 半透明文字、渐变文字、暗色模式灰字 |
| 非文本对比度 | 检查输入框边框、图标、焦点环 | 边框太淡、focus 环被 `outline: none` 去掉 |
| 主题闪烁 | Slow 3G + 禁缓存硬刷新录屏 | 内联脚本缺失、`color-scheme` 未设 |
| 字体 CLS | Performance 面板看 layout shift | `font-display: swap` 无度量匹配、字体太晚 |
| 字体请求 | Network 面板看是否双下载 | preload 缺 `crossorigin` |
| 移动端滤镜 | 真机滚动/动画帧率 | 大面积 `backdrop-filter`、全屏 `blur` |
| 暗色图片 | 切换主题逐页检查 | 白底图、透明 PNG 边缘、阴影消失 |
| 强制颜色 | DevTools「Emulate forced-colors」 | 渐变/阴影被移除、url() 背景图颜色不可控、渐变文字不可见 |
| 缩放 200% | 浏览器缩放 + 文本放大 | 固定高度容器裁切文字 |

---

## 7. 高频追问集

**Q1：`hsl()` 和 `oklch()` 有什么区别？为什么设计系统用 oklch 做色阶？**
期望答案：HSL 是 sRGB 的柱坐标重参数化，`L = (max+min)/2` 不是感知亮度，同 L 的黄和蓝看起来亮度差极大，调 L 还会改变色相/彩度；Oklch 的 L 接近感知明度，L/C/H 三维可独立操作，适合生成「同亮度、同色相、不同彩度」的色阶与 hover 派生色。边界：Oklch 的 C 上限随 L/H 变化，超色域会被映射；oklch 的 L 不能直接算 WCAG 对比度。

**Q2：`color-mix()` 默认在哪个空间混色？和 `transparent` 混会变暗吗？**
期望答案：默认 `oklab`，极坐标空间默认 `shorter hue`；混色按预乘 alpha 计算，`color-mix(in oklch, red, transparent)` 得到半透明红，不会变暗；想变浅混白色，想变暗混黑色。百分比会归一化，省略一个则另一个补足 100%。红蓝渐变发灰是 sRGB 插值导致的，换 `in oklch` 可改善。

**Q3：`light-dark()` 怎么用？和 `prefers-color-scheme`、`data-theme` 怎么选？**
期望答案：先设 `color-scheme: light dark`，再用 `light-dark(lightVal, darkVal)`；它按元素实际使用的 scheme 取值，性能好、代码少，但只能切颜色/图片。需要用户手动三态切换、持久化、切阴影/图片/结构时，用 `data-theme` + 变量；需要跟随系统且零 JS 时，用媒体查询。真实项目常组合：`data-theme` 控制 `color-scheme`，颜色用 `light-dark()`。

**Q4：`font-display: swap` 和 `optional` 的区别？FOUT/FOIT 分别对应哪段？**
期望答案：`swap` 是极短 block（约 100ms）+ 无限 swap，字体未到时先显示回退字体（FOUT），到了再替换；`optional` 是极短 block + 无 swap，block 内没到就本次不替换，零 CLS 但可能看不到品牌字体。FOIT 是 block period 的不可见文本；FOUT 是 swap period 的回退字体可见。`block` 是长 block（约 3s）+ 无限 swap；`fallback` 是极短 block + 短 swap。

**Q5：为什么 `preload` 字体必须加 `crossorigin`？**
期望答案：字体按 CORS 模式获取，即使同源也带 anonymous 凭据模式；preload 不带 `crossorigin` 时，预加载请求与后续字体请求的凭据模式/缓存键不匹配，浏览器会再下载一次。跨域字体还要求服务器返回 `Access-Control-Allow-Origin`。只预加载首屏真正用到的子集，避免抢带宽。

**Q6：`line-height` 为什么推荐无单位数字？**
期望答案：无单位值继承的是数字，每个元素用自己的 `font-size` 重新计算；带单位/百分比继承的是计算后的固定长度，子元素字号变大时行高不跟着变，导致大标题行距过窄。正文常用 1.5~1.7，标题 1.1~1.3；`normal` 由字体决定，不适合做垂直节奏。

**Q7：`text-wrap: balance` 和 `pretty` 的支持与边界？**
期望答案：`balance` 为 Baseline 2024（Chrome 114 部分/130 完整、Safari 17.5、Firefox 121），只对有限行数生效（Chromium ≤6、Firefox ≤10），适合标题；`pretty` 避免孤行，Chrome 117+、Safari 26+，Firefox 截至 2026-11 未支持，且 MDN 提示性能有负面影响。两者都是渐进增强，不能当布局保证。

**Q8：`backdrop-filter` 不生效或很卡，怎么排查？**
期望答案：先看元素背景是否透明/半透明（不透明会遮住滤镜）；再看祖先是否创建了 backdrop root（`filter`、`opacity < 1`、`mask`、`clip-path`、`mix-blend-mode`、`will-change` 等），导致采样范围不对；再看 Safari 是否需要 `-webkit-` 前缀。卡顿来自每帧重新采样 + 高斯模糊，面积、半径、滚动频率相乘；降低半径/面积、移动端禁用、提供不透明回退。

**Q9：为什么祖先加了 `filter` 后 `position: fixed` 失效？**
期望答案：`filter` 非 `none` 会成为固定定位后代的包含块（和 `transform` 一样），`fixed` 改为相对该祖先定位；同时创建层叠上下文，`z-index` 作用域也变了。`blur(0)` 也算非 `none`。解决：把滤镜移到伪元素/兄弟，或用 Portal 把弹层挂到 `body`，或改 `absolute` + 滚动容器。

**Q10：暗色模式与 forced-colors 下最容易踩的坑？**
期望答案：暗色模式下纯白/纯黑光晕、浅色灰字直接搬过来导致对比度不足、品牌色当文字不达标、阴影不可见；要用更亮的表面表达层级、单独定义 `--color-text-muted`/`--color-brand-text`，按最终合成色验对比度。forced-colors 会覆盖作者颜色、把渐变/阴影等非 `url()` 图像强制为 `none`，`url()` 背景图通常保留但颜色不可控；用系统颜色/边框适配，关键图标改 inline SVG + `currentColor`，`forced-color-adjust: none` 只用于颜色即内容的场景，`-ms-high-contrast` 是旧 IE/Edge 的历史写法。

---

## 8. 参考资料

**MDN（Baseline 与语法均按 2026-11 现状核对）**

- `<color>` 与颜色空间：<https://developer.mozilla.org/en-US/docs/Web/CSS/color_value>
- `oklch()`（坐标、0deg 品红、C 100% = 0.4、相对颜色示例）：<https://developer.mozilla.org/en-US/docs/Web/CSS/color_value/oklch>
- `color-mix()`（默认 oklab、shorter hue、空间选择建议）：<https://developer.mozilla.org/en-US/docs/Web/CSS/color_value/color-mix>
- `light-dark()`（需 `color-scheme`、取值规则）：<https://developer.mozilla.org/en-US/docs/Web/CSS/color_value/light-dark>
- `color-scheme`：<https://developer.mozilla.org/en-US/docs/Web/CSS/color-scheme>
- `@font-face` / `font-display`（五个值与三段时间）：<https://developer.mozilla.org/en-US/docs/Web/CSS/@font-face/font-display>
- `font-size-adjust`（Baseline 2024-07、两值语法）：<https://developer.mozilla.org/en-US/docs/Web/CSS/font-size-adjust>
- `text-wrap` / `text-wrap-style`（balance 行数限制、pretty 性能提示）：<https://developer.mozilla.org/en-US/docs/Web/CSS/text-wrap>
- `mask-image`：<https://developer.mozilla.org/en-US/docs/Web/CSS/mask-image>
- `backdrop-filter`（透明背景、backdrop root）：<https://developer.mozilla.org/en-US/docs/Web/CSS/backdrop-filter>
- `scrollbar-color`：<https://developer.mozilla.org/en-US/docs/Web/CSS/scrollbar-color>
- `prefers-reduced-transparency`（Limited availability）：<https://developer.mozilla.org/en-US/docs/Web/CSS/@media/prefers-reduced-transparency>

**规范条款**

- CSS Color 4：颜色空间与转换、插值、色域映射 —— <https://drafts.csswg.org/css-color-4/>
- CSS Color 5：相对颜色、`light-dark()`、`color-mix()` —— <https://drafts.csswg.org/css-color-5/>
- CSS Fonts 4：`@font-face` 描述符与 `font-display` —— <https://drafts.csswg.org/css-fonts-4/#font-display-desc>
- CSS Text 4：`text-wrap`、断行与连字符 —— <https://drafts.csswg.org/css-text-4/>
- CSS Images 4：渐变、`image-set()`、插值 —— <https://drafts.csswg.org/css-images-4/>
- Filter Effects 1：`filter` 函数定义 —— <https://drafts.fxtf.org/filter-effects-1/>
- Filter Effects 2：`backdrop-filter` 与 backdrop root —— <https://drafts.fxtf.org/filter-effects-2/#BackdropFilterProperty>
- CSS Masking 1：`mask`、`clip-path`、`shape-outside` —— <https://drafts.fxtf.org/css-masking-1/>
- WCAG 2.2：1.4.3 对比度（最小）、1.4.11 非文本对比度、2.4.13 焦点外观（AAA）、2.4.11 焦点不被遮挡（AA） —— <https://www.w3.org/TR/WCAG22/>

**caniuse**

- `text-wrap: balance`：<https://caniuse.com/css-text-wrap-balance>
- `text-wrap: pretty`：<https://caniuse.com/mdn-css_properties_text-wrap_pretty>
- 标准滚动条样式：<https://caniuse.com/css-scrollbar>
- 相对颜色语法：<https://caniuse.com/mdn-css_types_color_relative_color_syntax>

**兄弟专题**

- [响应式、单位体系与移动端适配](responsive-units-and-adaptation.md)
- [层叠、优先级、继承与 CSS 变量](cascade-specificity-and-custom-properties.md)
- [渲染管线、重排重绘与 CSS 性能](rendering-pipeline-and-performance.md)
- [过渡、动画与滚动驱动动画](transitions-animations-and-scroll.md)
- [CSS 架构、方法论与工程化](css-architecture-and-scaling.md)

---

## 附：一页速记

**颜色模型**
1. `rgb`/`hsl`/`hwb` 都是 sRGB；`lab`/`lch` 是 CIELAB；`oklab`/`oklch` 是感知更均匀的 Oklab。HSL 的 L 不是亮度，同 L 的黄和蓝明暗差巨大。
2. Oklch 坐标：L 0~1、C 0~0.4（100% = 0.4）、H 角度；0deg 是品红，红色约 41deg。C 上限随 L/H 变，超色域会被映射。
3. alpha 写法：`rgb(0 0 0 / 50%)`、`#0008`、`#00000080`；`transparent` = 透明黑。合成是 source-over，50% 黑叠白得到中灰。
4. 相对颜色：`oklch(from var(--brand) calc(l + 0.06) c h)`；通道是 number，别写百分比；Chrome 119/Safari 16.4/Firefox 128 起。
5. `color-mix()` 默认 `oklab`，极坐标默认 `shorter hue`，预乘 alpha；混透明不变暗，混黑才变暗。
6. `currentColor` 跟随 `color`；系统颜色（`Canvas`/`CanvasText`/`AccentColor`）跟随 `color-scheme` 与 forced-colors。
7. `light-dark()` 需要 `color-scheme: light dark`；只切颜色/图片，切不了结构。
8. 对比度：正文 4.5:1、大字 3:1、UI/图形 3:1；按最终合成色算；焦点外观见 WCAG 2.2 的 2.4.13（AAA）。半透明、暗色模式、品牌色当文字是三大坑。

**主题工程**
9. 令牌三层：primitive → semantic → component；组件只消费 semantic，主题只重映射 semantic。
10. 暗色三方案：媒体查询（零 JS、不可手动）、`data-theme` + 变量（三态、可持久化）、`light-dark()`（代码少、只切颜色）。
11. 防闪白：`<head>` 内联同步脚本设 `data-theme` + `color-scheme`；`<meta name="color-scheme">`；首帧不要给 `:root` 加颜色过渡。
12. 颜色不变式：hover 改 oklch L（深色模式方向相反）、active 再深一档、disabled 透明度 + 去交互、focus 环 3:1。
13. 色阶 50~950：H 恒定、L 单调、C 中段峰值；不要用 sRGB 加黑/加白生成。

**字体**
14. 只发 WOFF2；`@font-face` 写全 `font-weight` 范围、`font-display`、`unicode-range`；字体是 CORS 资源。
15. `font-display`：`swap` = 极短 block + 无限 swap（FOUT）；`block` = 长 block + 无限 swap（FOIT）；`fallback` = 极短 block + 短 swap；`optional` = 极短 block + 无 swap（零 CLS，可能看不到品牌字体）。
16. 字体参与 Layout：度量变化会 reflow；用 `size-adjust`/`ascent-override`/`font-size-adjust` 对齐回退字体，减少 CLS。
17. `preload as="font"` 必须 `crossorigin`，否则双下载；只预加载关键子集。
18. 可变字体：`font-weight: 100 900` + `font-weight: 450`；只声明 400 时 500 会落到 400 面，不会合成粗体（合成发生在请求 ≥600 且缺粗体面时）；`font-variation-settings` 是低层接口，会覆盖高层属性，自定义轴用大写标签。
19. 中英文栈：拉丁字体在前、CJK 在后、通用族收尾；`PingFang SC`/`Microsoft YaHei`/`Noto Sans SC` 按平台排；`lang` 影响字形与断行。
20. `line-height` 用无单位；`text-wrap: balance` 只适合短标题（行数有限），`pretty` 支持窄且慢；`text-indent: 2em` 首行缩进；数字用 `tabular-nums`；代码关连字；`::first-letter` 做首字下沉。

**背景与滤镜**
21. `background` 多层：第一层在最上、颜色只能在最后一层；`origin` 默认 `padding-box`、`clip` 默认 `border-box`。
22. 渐变默认 sRGB 插值，红蓝中间发灰；`in oklch` 更鲜艳。`transparent` 是透明黑，渐隐用同色 alpha 0。
23. 渐变边框：双层背景（`padding-box` + `border-box`）支持圆角；`border-image` 不支持圆角；mask `exclude` 做圆角环。
24. `filter` 创建层叠上下文与 fixed 包含块；`blur`/`drop-shadow` 贵；`drop-shadow` 跟随 alpha，`box-shadow` 跟随盒子。
25. `backdrop-filter` 需要透明背景，受 backdrop root 限制，Safari 要前缀，滚动中每帧重采样。
26. `mix-blend-mode` 与 backdrop 混合，`isolation: isolate` 限制作用域；`mask` 做渐隐/图标着色，`clip-path` 做几何裁切与动画，`shape-outside` 做文字环绕。
27. 标准滚动条属性（`scrollbar-color`/`scrollbar-width`）能力有限但跨浏览器；`::-webkit-scrollbar` 可深度定制但仅 WebKit/Blink；Safari 26.2 才完整支持标准属性。
28. 性能公式：面积 × 每像素运算量 × 每帧是否重算；动画优先 `transform`/`opacity`，别动 `filter`/`box-shadow`/`backdrop-filter`。
29. 可访问性：`prefers-contrast` 加强对比；`forced-colors` 会把渐变/阴影等非 `url()` 图像强制为 `none`，`url()` 背景图通常保留但颜色不可控，用系统颜色/边框补回语义；`-ms-high-contrast` 是旧写法；暗色图片用 `<picture>` 而不是 `filter: invert()`。

**一句话**
> 颜色选空间（oklch 管感知、sRGB 管兼容），字体管时间（block/swap 决定文字何时出现、度量决定会不会顶动页面），效果管成本（每一帧的模糊、混合、裁切都要用像素面积买单）——三件事都算清楚，视觉才既好看又不闯祸。

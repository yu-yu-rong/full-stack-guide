# React 与 TypeScript：组件、Hooks 与 React 19 类型

> 一句话概括：React 的类型不是「给 props 加标注」，而是分别给**组件输入契约、Hooks 的状态槽位、ref 的可达面、服务端/客户端序列化边界**建模；React 19 改掉了其中两处地基——`ref` 变成普通 prop，`useRef` 变成必须传实参（可为 `null`/`undefined`）且返回可变的 `RefObject`。

预计阅读时间：大约 140 分钟

所属主题：[TypeScript 常见面试题总结](summary.md)

**版本基线**：以 **TypeScript 7.0.2** 为基线（2026-07-08 GA 的 Go 原生移植，npm `typescript@latest` 实测 7.0.2），TS 6.0 的默认值与弃用口径只在影响类型写法时提及，5.x 只用于标注特性引入版本。React 侧以 **React 19.3.1 / `@types/react` 19.3.3 / `@types/react-dom` 19.x** 为准，React 18（`@types/react` 18.3.12）与 17（17.0.83）用于迁移对照，差异逐处标注。文中**不依赖第三方库**的核心 TSX 示例，均已在 **TS 7.0.2 `--strict`、`jsx: react-jsx`、`moduleResolution: bundler`、`lib: dom + es2022`** 下编译通过；反例的报错码（TS2554、TS2559、TS2503、TS2353 等）为本地实测输出；涉及 styled-components / clsx / Testing Library 的片段只做类型示意，未安装对应包编译（各节已标注）。类型声明的锚点是 `@types/react@19.3.3` 的 `index.d.ts`（接口名与字段），运行时机制不在类型声明里，引用 react.dev 与 React 仓库惯例，不编造文件行号。

---

## 0. 阅读路线与目录

| 读者 | 建议章节 | 关注点 |
| --- | --- | --- |
| 初级（1 年内） | 1.1~1.2、2、3、5.1~5.3、6.1、6.3 | props 怎么标、`React.FC` 能不能用、children 写什么、事件参数类型怎么选 |
| 中级（1~3 年） | 1.3~1.5、4、6.2~6.6、7、8.1~8.3 | 扩展原生属性、Omit 覆盖、泛型组件推断、useReducer 判别联合、Context 收口 |
| 高级（3 年+） | 8.4~8.5、9、11、12 | React 19 ref 迁移、RefObject 可变性、Actions/RSC 类型边界、类型漏洞清单 |
| 选型/架构 | 2、11、13 全部 | 团队规范（禁用 FC、ref 写法）、`@types` 版本治理、什么时候类型帮不上忙 |

**目录**

1. props 契约建模
2. `React.FC` 争议与团队规范
3. `children` 类型家族
4. 泛型组件
5. 事件类型
6. Hooks 类型
7. Context 类型
8. ref 与 React 19（H9）
9. React 19 新增 API 的类型面
10. 样式与静态资源
11. 常见坑清单
12. 测试与类型
13. 高频追问集
14. 参考资料
- 附：一页速记

---

## 1. props 契约建模

### 1.1 `type` 还是 `interface`

**结论**：组件 props 默认用 `type`；只有当你需要**声明合并**（库的类型扩展点、模块增强）或 `interface extends` 的可读继承链时才用 `interface`。两者在「描述一个对象形状」上等价，差异集中在可合并性、可表达性与冲突时的报错位置。

**机制**：`type` 是别名，不能重复声明，但能表达联合、交叉、条件、映射、模板字面量；`interface` 是可合并的命名对象类型，同名声明自动合并（方法还会重载），适合被别人 `declare module` 扩展。

| 维度 | `type` | `interface` |
| --- | --- | --- |
| 可表达性 | 联合、交叉、条件、映射、模板字面量 | 对象形状为主，可 `extends` 多个基类型 |
| 同名声明合并（E14） | ❌（Duplicate identifier） | ✅ 自动合并，适合做库的类型扩展点 |
| 属性冲突 | 交叉成 `never`，错误落在使用处 | 定义处直接报类型不兼容 |

完整的类型系统对照（与 `Omit`/`Pick` 的组合、错误信息可读性、编译开销）见 [类型系统基础](type-system-foundations.md)；这里只保留 React 场景的选型结论。

```tsx
// ✅ 默认选择：type，能直接和工具类型组合
type ButtonProps = {
  variant?: 'primary' | 'ghost';
  onPress: (id: string) => void;
  children?: React.ReactNode;
};

// ✅ 需要被外部扩展时才用 interface（如主题、i18n 资源类型）
export interface ThemeRegistry {
  colors: Record<string, string>;
}
```

**边界与代价**：声明合并是双刃剑——它让库可以给 `Theme` 增补字段，也让「两个同名 interface 悄悄合并出一个谁都没设计过的类型」成为可能；`type` 交叉冲突会得到 `never`，错误往往出现在赋值处而不是定义处，排查成本更高。所以**公共 API 用 type，扩展点用 interface** 是更稳的分工。

**实践/追问**：面试常问「interface 和 type 的区别」，落到 React 上要加一句业务判断：props 是组件的对外契约，用 `type` 便于 `Omit`/`Pick`/联合建模，也避免被使用者意外合并；而 `styled-components` 的 `DefaultTheme`、MUI 的 `Theme` 这类「主题增强」必须用 interface。

### 1.2 可选 props 与默认值

**结论**：可选属性写 `?`，默认值写**解构默认参数**；不要再用 `defaultProps`——React 19 已移除函数组件的 `defaultProps` 与 `propTypes` 运行时支持，`@types/react` 19 也从 `FunctionComponent` 上删掉了 `defaultProps` 字段（实测赋值报 TS2339）。

**机制**：`prop?: T` 展开为 `T | undefined`，不是 `T | null`；解构默认值只在值为 `undefined` 时生效，且会让函数体里的类型收窄为非可选。`defaultProps` 则是 class 时代的运行时补默认值机制，19 之后只剩类组件还能用（没有 ES6 等价物）；类型侧 `@types/react` 19 同步删除了 `FC` 的 `defaultProps` 字段（实测赋值报 TS2339）。

```tsx
type BadgeProps = {
  label: string;
  tone?: 'info' | 'warn' | 'danger';
  count?: number;
};

function Badge({ label, tone = 'info', count = 0 }: BadgeProps) {
  // tone 在函数体内已是 'info' | 'warn' | 'danger'，不再是 undefined
  return <span data-tone={tone}>{label}（{count}）</span>;
}
```

| 写法 | 版本 | 类型层效果 | 运行时效果 |
| --- | --- | --- | --- |
| `tone?: T` + 解构 `tone = 'info'` | 现在 | 调用方可省略；函数体内收窄 | 省略或传 `undefined` 时取默认 |
| `Component.defaultProps = {...}` | ≤18 | 18 类型允许 | 19 起被忽略 |
| `tone!: T` 非空断言 | 任何时候 | 骗过编译器 | 没值就是 `undefined`，运行时炸 |
| `tone?: T` + 内部 `tone ?? 'info'` | 现在 | 可选 | 还能兜住 `null`（类型上不允许，JS 调用方可能传） |

**边界与代价**：默认参数只处理 `undefined`。父组件传 `null`（常见于后端字段直传）时默认值不生效，而类型系统也不会允许——这正是「类型正确但线上空指针」的缝隙。若开了 `exactOptionalPropertyTypes`（TS 4.4，**不属于 `strict` 家族**，需显式开启），`tone: undefined` 与「不传」被视为不同，React props 的透传场景常因此报错，团队要么不开，要么在 props 上显式写 `tone?: T | undefined`。

**实践/追问**：`defaultProps` 的另一个坑是它不会进入推断——`React.FC<Props>` 配 `defaultProps`，调用方仍然必须传齐字段。迁移到解构默认值后类型与运行时才一致。追问「`size = 'md'` 和 `size ?? 'md'` 有什么区别」，答：前者只在 `undefined` 生效且收窄类型；后者顺带兜住 `null`，但类型里 `size` 仍是可选。

### 1.3 `style` 与 `className`

**结论**：`className?: string`（不是 `string[]`），`style?: React.CSSProperties`（对象、camelCase、数值按属性自动补 `px`）。CSS 自定义属性（`--x`）不在 `CSSProperties` 的键里，直接写会报 TS2353。

**机制**：`CSSProperties` 来自 `csstype`，是「所有已知 CSS 属性的 camelCase 映射」；React 运行时对数值型长度属性补 `px`（`lineHeight`、`zIndex` 等无单位属性除外）。自定义属性属于「任意字符串键」，csstype 默认不开放索引签名，因此需要断言或扩展。

```tsx
import type { CSSProperties } from 'react';

const ok: CSSProperties = { display: 'grid', gap: 8, color: 'var(--fg)' };

// ❌ 实测 TS2353：'--gap' does not exist in type 'Properties<...>'
const bad: CSSProperties = { '--gap': '8px' };

// ✅ 断言：约定清晰，但放弃了这一项的检查
const withVars = { '--gap': '8px' } as CSSProperties;
```

**边界与代价**：`style` 每次渲染都是新对象，作为 props 传给 `memo` 子组件会让浅比较必然失败；高频动画属性（`transform`）走内联 style 还会绕过 CSS 缓存与合成层优化。团队通常约定：**布局与主题用 className/CSS 变量，只有动态计算的少量数值才用 style**。

**追问**：为什么 React 不支持 `style="color:red"` 字符串？官方理由是避免解析开销、便于与上一次对象做引用比较；类型层则直接把它定义为 `CSSProperties`，字符串写法根本过不了编译。

### 1.4 扩展原生元素属性：`ComponentProps<'button'>`

**结论**：包装原生元素时用 `ComponentProps<'button'>` 取全量原生 props，再交叉自己的字段；它比手抄 `ButtonHTMLAttributes` 完整，也比 `HTMLAttributes` 准确（后者缺 `type`、`disabled`、`form` 等按钮专有属性）。

**机制**：`ComponentProps<T>` 对 T 做条件分发——传入组件类型时取它的 props，传入内置标签名时取 `JSX.IntrinsicElements[T]`；内置标签的 props 是 `DetailedHTMLProps<E, T> = ClassAttributes<T> & E`，**从 `@types/react` 18 起就同时含 `key`（`React.Attributes`）与 `ref`**（18 的 `ref` 是 `LegacyRef<T> = string | Ref<T>`，19 收窄为 `Ref<T>`，string ref 移除）。所以 19 的变化不在 `ComponentProps` 本身，而在：函数组件可以把 `ref` 当普通 prop 接收（不再必须 `forwardRef`），以及 `RefObject<T>.current` 变成可写。

```tsx
import type { ComponentProps, ReactNode } from 'react';

type IconButtonProps = ComponentProps<'button'> & {
  icon: ReactNode;
  label: string;                       // 可访问性：图标按钮必须有文字说明
};

function IconButton({ icon, label, className, ...rest }: IconButtonProps) {
  return (
    <button {...rest} className={className} aria-label={label} type={rest.type ?? 'button'}>
      {icon}
    </button>
  );
}
```

| 取 props 的写法 | 覆盖范围 | 典型误用 |
| --- | --- | --- |
| `ComponentProps<'button'>` | 全部原生属性 + `ref`/`key`（**18 起就有**；18 的 ref 为 `LegacyRef`） | 以为组件已支持 ref，实际没转发 |
| `ComponentPropsWithoutRef<'button'>` | 去掉 `ref` | 想转发 ref 时又要手动补 |
| `ComponentPropsWithRef<'button'>` | 显式包含 `ref`（18 下与 `ComponentProps` 等价，19 下语义更清楚） | —— |
| `ButtonHTMLAttributes<HTMLButtonElement>` | 原生属性，**不含 ref/key** | 透传 ref 时类型对不上 |
| `HTMLAttributes<HTMLButtonElement>` | 通用 HTML 属性 | 丢 `type`/`disabled`，调用方传 `type="submit"` 报错 |

**边界与代价**：`ComponentProps<'button'>` 把 `type?: 'submit' | 'reset' | 'button'` 带进来，而原生 `<button>` 在表单里的默认 `type` 是 `submit`——包装组件若不显式设 `type="button"`，点击会意外提交表单。这是「类型完整」带来的行为陷阱，不是类型能拦住的。

**实践/追问**：追问「`HTMLAttributes` 和 `ComponentProps<'div'>` 有什么区别」，答：前者是手动维护的通用属性集合，后者是从 JSX 内置元素反推的完整集合，**从 18 起就包含 `ref`/`key`（经 `ClassAttributes`/`React.Attributes`），不是 19 新增**；19 新增的是「函数组件的 props 可以直接声明 `ref`」。新代码一律用 `ComponentProps`，别手抄属性接口。

### 1.5 用 `Omit` 覆盖冲突属性

**结论**：当自定义语义与原生属性同名（`size`、`value`、`onChange`、`color`），必须**先 `Omit` 再交叉**。直接 `A & B` 会把冲突属性求交成 `never`，错误出现在使用处；`interface extends` 则会在定义处报「类型不兼容」。

**机制**：交叉类型对同名属性做「交集」：`number & 'sm' | 'md'` 没有公共值，结果是 `never`。`Omit<T, K>` 是映射类型删键，删完再补上新类型，语义才干净。

```tsx
import type { ComponentProps } from 'react';

// 原生 input 有 size?: number（字符宽度），我们要的是视觉尺寸
type RatingProps = Omit<
  ComponentProps<'input'>,
  'size' | 'value' | 'defaultValue' | 'onChange'
> & {
  value: number;                        // 0~5
  size?: 'sm' | 'md' | 'lg';
  onChange: (value: number) => void;
};

function Rating({ value, size = 'md', onChange, ...rest }: RatingProps) {
  return (
    <input
      {...rest}
      type="range"
      data-size={size}
      min={0}
      max={5}
      value={value}
      onChange={(e) => onChange(Number(e.currentTarget.value))}
    />
  );
}
```

**边界与代价**：`Omit` 删掉的不只是类型，还有**兼容性**——把 `onChange` 换成 `(value: number) => void` 后，这个组件不再是 `<input>` 的 drop-in replacement：`react-hook-form` 的 `register()` 返回的 `onChange` 是 `ChangeEventHandler`，直接 spread 会类型冲突。更兼容的设计是保留原生 `onChange`，另起 `onValueChange` 表达业务语义（Radix/shadcn 系组件普遍这么做）。

**追问**：`Omit<A, 'x'> & { x: number }` 与 `interface B extends A { x: number }` 的区别？前者能组合联合/工具类型，但冲突时定义处不报错；后者在定义处就报「Property 'x' in type 'B' is not assignable to the same property in base type 'A'」，更适合早暴露。

### 1.6 `...rest` 透传的类型语义

**结论**：解构剩余 `...rest` 的类型是「props 去掉已解构键」的精确剩余，可以安全 spread 到 DOM；但 `key`、`ref`、`children` 三个特殊 prop 要单独想清楚。

```tsx
type FieldProps = { label: string } & Omit<ComponentProps<'input'>, 'children'>;

function Field({ label, ...rest }: FieldProps) {
  return (
    <label>
      {label}
      <input {...rest} />
    </label>
  );
}
```

**边界**：① `key` 在 React 19 类型里通过 `React.Attributes` 对**所有** JSX 元素开放，但它**不会进入 props**——把 `key` 写进 props 类型是「类型说有、运行时没有」的谎报（见 11.4）。② `ref` 在 19 是普通 prop，spread 到 DOM 是合法的；但 spread 到一个不转发 ref 的自定义组件上，ref 会被静默忽略。③ `children` 若被 spread 到 `<input>` 这类 void 元素，类型会报错（`children` 不在 input props 里），这反而是好事。

**追问**：为什么 `{...rest}` 放在 `className` 之后会覆盖前者？JSX 属性按书写顺序求值，后者覆盖前者；需要「外部 className 参与合并」时用 `clsx(className, ...)` 并把 `{...rest}` 放前面（见 10.2）。

把这一节的检查链画成一条流：

```mermaid
flowchart LR
    A["JSX 使用点<br/>IconButton 带 icon 与 type"] --> B["属性检查<br/>Props 交叉 React.Attributes"]
    B --> C{"属性名在 props 类型中？"}
    C -- "否" --> C1["TS2322 / TS2353<br/>未知属性"]
    C -- "是" --> D["按属性类型检查值<br/>icon: ReactNode<br/>type: 三值联合"]
    D --> E["组件函数收到 props<br/>解构 + ...rest"]
    E --> F["children 是声明的类型<br/>ReactNode / ReactElement / 函数"]
    E --> G["rest 透传给宿主元素<br/>ComponentProps 的剩余属性"]
    F --> H["返回值可赋给声明的返回类型<br/>ReactNode 或 ReactElement"]
```

---

## 2. `React.FC` 争议与团队规范

**结论**：新代码不要用 `React.FC`。直接写 `function Button(props: ButtonProps)` 或 `const Button = (props: ButtonProps) => ...`，需要 ref 就显式声明 `ref?: Ref<HTMLButtonElement>`。`FC` 的历史便利（隐式 children）在 `@types/react` 18 已删除，剩下的只有约束与噪音。

**机制**：三个版本的定义差异决定了它的争议点。

| 维度 | `@types/react` 17 | 18 | 19 |
| --- | --- | --- | --- |
| 隐式 `children` | ✅ 有（`PropsWithChildren<P>`） | ❌ 删除 | ❌ 删除 |
| 返回类型 | `ReactElement \| null` | `ReactNode` | `ReactNode \| Promise<ReactNode>` |
| `defaultProps` | ✅ 有 | ✅ 有 | ❌ 类型上已删除 |
| `propTypes` | ✅ | ✅ | 保留但标 deprecated（运行时已忽略） |
| `displayName` | ✅ | ✅ | ✅ |

实测三段证据（TS 7.0.2 + 对应 `@types/react`）：

```tsx
// @types/react 17：通过
// @types/react 18/19：TS2559
// Type '{ children: string; }' has no properties in common with type 'IntrinsicAttributes'.
const Old: React.FC = () => null;
const el = <Old>text</Old>;

// @types/react 19：TS2339 — Property 'defaultProps' does not exist on type 'FC<...>'
Old.defaultProps = {};
```

**四个具体问题**：

1. **隐式 children 已不存在**。React 18 类型起 `FC` 的 `P` 默认 `{}`，写 `<Old>text</Old>` 直接报 TS2559。很多老教程仍在教「用 FC 就有了 children」，那是 React 18 类型之前的记忆。
2. **泛型组件无法参数化**。`const List: React.FC<ListProps> = ...` 里的 `P` 是固定的 `ListProps`（其类型参数只能写成 `ListProps<unknown>`），调用处无法 `<List<User> .../>`；而 `function List<T>(props: ListProps<T>)` 可以。
3. **返回类型的松紧被讲乱了**。很多资料说「FC 把返回类型限制为 `ReactElement | null`」——这只对 `@types/react` 17 成立；18.3 起 `FC` 已返回 `ReactNode`（实测 `const C: React.FC = () => 'text'` 通过），19 又加了 `Promise<ReactNode>`。19 这一步把「客户端 async 组件」也放进类型，可运行时客户端组件不能 async——类型比运行时宽，坑反而更深（见 9.5）。
4. **多余的间接层**。`FC` 只多出 `displayName`/`propTypes` 两个字段；命名函数本身就有 `name`，DevTools 能显示，`displayName` 只在 HOC 包装等少数场景需要，直接赋值即可。

```tsx
// ✅ 团队推荐：显式 props + 函数声明，推断与泛型都自然
type ButtonProps = {
  variant?: 'primary' | 'ghost';
  onPress: () => void;
  children?: React.ReactNode;
};

export function Button({ variant = 'primary', onPress, children }: ButtonProps) {
  return <button data-variant={variant} onClick={onPress}>{children}</button>;
}

// 需要 ref（React 19）
import type { Ref } from 'react';
export function FancyButton({ ref, ...rest }: ButtonProps & { ref?: Ref<HTMLButtonElement> }) {
  return <button {...rest} ref={ref} />;
}
```

**边界与代价**：`React.FC` 并非「错」，存量代码大量使用，它至少统一了组件签名；但新代码用它得不到任何类型收益，还丢掉泛型能力。真正需要统一签名的组件注册表（如 `Record<string, ComponentType>`）应该用 `ComponentType<P>`——注意它同时接受函数与类组件，比 `FC` 更宽也更准确。

**实践/追问**：追问「`React.FC` 有什么好处」，期望答案分两层：历史上它提供隐式 children 与统一签名；现在只剩「统一签名 + displayName」这点边际收益，代价是泛型不可参数化、返回类型受限、与 19 的 async 语义错位。团队规范一句话：**禁用 `React.FC`，props 显式声明，需要 ref 用 `ref?: Ref<T>`**。

---

## 3. `children` 类型家族

**结论**：默认用 `ReactNode`；确定「只能有一个元素」时用 `ReactElement`；需要「元素 + 已知 props」时用 `ReactElement<Props>`；需要「父组件把数据交给子组件渲染」时用函数类型 `(data: T) => ReactNode`；只有纯文本场景才用 `string`。

**机制**：`children` 只是名为 `children` 的普通 prop，类型选择等于「允许调用方传什么」。

| 类型 | 接受的值（19 实测定义） | 典型用途 | 组件内不能做什么 |
| --- | --- | --- | --- |
| `ReactNode` | `ReactElement`、`string`、`number`、`bigint`、`Iterable<ReactNode>`、`ReactPortal`、`boolean`、`null`、`undefined`、`Promise<AwaitedReactNode>`（19 定义） | 绝大多数容器组件 | 不能假设是元素：不能 `cloneElement`、不能读 props、不能挂 ref |
| `ReactElement` | 单个元素（props 默认 `unknown`） | 要求「一个子节点」的布局组件 | 不能接受字符串/数组/条件值 |
| `React.JSX.Element` | `ReactElement<any, any>` 的别名 | 组件返回类型、需要明确「这是一个元素」的位置 | 同上；且 19 起必须带 `React.` 前缀 |
| `ReactElement<P>` | 元素，且 `props` 类型为 P | `asChild` 注入 className/ref（Radix 模式） | 需要调用方元素类型匹配 |
| `(data: T) => ReactNode` | 函数 | render props / 虚拟列表 `itemRenderer` | 不是「子节点」，不能直接 `{children}` 渲染 |
| `string` | 仅文本 | `Label`、`Button` 的纯文字场景 | 传 `<b>` 就报错 |

```tsx
import type { PropsWithChildren, ReactElement, ReactNode } from 'react';

// 1) 默认：ReactNode
function Card({ title, children }: PropsWithChildren<{ title: string }>) {
  return <section><h3>{title}</h3>{children}</section>;
}

// 2) 单个元素：布局组件要求唯一子节点
function OnlyOne({ children }: { children: ReactElement }) {
  return <div className="slot">{children}</div>;
}

// 3) 渲染函数：把数据交给调用方
function RenderProp({ children }: { children: (n: number) => ReactNode }) {
  return <div>{children(42)}</div>;
}

// 4) 纯文本
function Label({ children }: { children: string }) {
  return <span>{children}</span>;
}

// 5) 元素 + 已知 props：给子元素注入属性
type CloneProps = { children: ReactElement<{ className?: string }> };
function InjectClass({ children }: CloneProps) {
  return <div className="injected">{children}</div>;
}
```

`PropsWithChildren<P>` 的定义就是 `P & { children?: ReactNode }`（`@types/react` 19 里 `P` 默认 `unknown`），用在「其余 props 已经很复杂、只补 children」的场景，比手写交叉干净。

**为什么 `ReactNode` 是默认选择**：调用方自由——可以传文本、多个元素、条件渲染的 `false`/`null`、数组、Portal；组件只负责「放在这里」。代价是组件内部失去结构保证：想给 children 注入 props、读取 children 的 props、或给 children 挂 ref，都必须改用 `ReactElement<Props>` 或在文档里约定。

**边界与代价**：

- **`ReactNode` 在 19 里包含 Promise**（`ReactNode` 定义末尾有 `Promise<AwaitedReactNode>`），所以 `<Suspense>{asyncData}</Suspense>` 这类写法类型上可能通过，但运行时仍要求用 `use()` 解包或由 RSC 产出。类型放行 ≠ 运行时可用。
- **`ReactElement` 的 props 默认是 `unknown`**（19 的变更，18 是 `any`）。写 `child.props.className` 会直接报错，必须先 `ReactElement<{ className?: string }>` 或 `isValidElement` + 断言。
- **`React.JSX.Element` 不是全局的**。`@types/react` 19 移除了全局 `JSX` 命名空间（实测 `type G = JSX.Element` 报 TS2503 `Cannot find namespace 'JSX'`），必须写 `React.JSX.Element` 或 `ReactElement`。这是升级 19 时最常见的批量报错来源之一。
- **`children` 是函数的组件**，类型上必须显式写成函数类型；写成 `ReactNode` 然后调用会报「This expression is not callable」。

**实践/追问**：追问「children 到底怎么定义」，答：先问组件要对 children 做什么——只是摆放就 `ReactNode`；要保证单个元素/注入 props 就 `ReactElement<Props>`；要交出渲染权就函数类型。再补一句 19 的变化：`ReactNode` 含 Promise、全局 `JSX` 命名空间被移除。

---

## 4. 泛型组件

**结论**：泛型组件把「数据元素类型」与「渲染回调的参数类型」绑定起来：`function List<T>({ items, render }: ListProps<T>)`。推断发生在 JSX 属性上——`items` 提供候选，`render` 的参数随之得到类型；推断不到时用显式类型实参 `<List<User> ... />`。

**机制**：组件就是一个函数，泛型组件的类型检查与普通泛型函数完全一致：从实参（这里是一个 props 对象字面量）反推 `T`，再用 `T` 检查其余属性。React 不做任何特殊处理；约束、推断回退与变型的完整规则见 [泛型与类型推断](generics-and-inference.md)。

```tsx
import type { ReactNode } from 'react';

type ListProps<T> = {
  items: readonly T[];
  getKey: (item: T) => string;
  render: (item: T) => ReactNode;
  empty?: ReactNode;
};

function List<T>({ items, getKey, render, empty }: ListProps<T>) {
  if (items.length === 0) return <>{empty}</>;
  return (
    <ul>
      {items.map((item) => (
        <li key={getKey(item)}>{render(item)}</li>
      ))}
    </ul>
  );
}

type User = { id: string; name: string };
const users: User[] = [{ id: '1', name: 'Ada' }];

// T 从 items 推断为 User；u 自动是 User，拼错字段立刻报错
const view = <List items={users} getKey={(u) => u.id} render={(u) => <span>{u.name}</span>} />;
```

推断链是「`items: readonly T[]` → `T = User` → `getKey: (item: User) => string` → `render: (item: User) => ReactNode`」。如果 `items` 是 `unknown[]`（例如来自 JSON 未校验），`T` 就是 `unknown`，`render` 里访问字段全部报错——这其实是好事，它把「运行时校验」的问题暴露在类型层（见 [运行时边界与校验](runtime-boundary-and-validation.md)）。

**`.tsx` 里的箭头函数歧义**：`<T>(props: ListProps<T>) => ...` 会被解析成 JSX 起始标签，报「JSX element 'T' has no corresponding closing tag」。两种合法写法：

```tsx
// ✅ 加尾逗号：告诉解析器这是类型参数列表
const ListArrow = <T,>({ items, render }: { items: readonly T[]; render: (item: T) => ReactNode }) => (
  <ul>{items.map((item, i) => <li key={i}>{render(item)}</li>)}</ul>
);

// ✅ 加约束：类型参数出现在约束位置，同样消除歧义
const ListConstrained = <T extends unknown>(props: ListProps<T>) => <List {...props} />;
```

**泛型默认值**：`type SelectProps<T = string>` 让「调用方不写类型实参」时回退到 `string`，适合「最常见场景 + 可覆盖」的 API。默认值只影响省略时的推断，不阻止显式指定。

```tsx
type SelectProps<T = string> = {
  options: readonly T[];
  value: T;
  onChange: (value: T) => void;
};

function Select<T = string>({ options, value, onChange }: SelectProps<T>) {
  return (
    <select value={String(value)} onChange={(e) => onChange(options[Number(e.currentTarget.value)])}>
      {options.map((o, i) => <option key={i} value={i}>{String(o)}</option>)}
    </select>
  );
}
```

**泛型 Context 与泛型 Hook**：两者都是「把类型参数从调用点带进闭包」的同一套思路。

```tsx
import { createContext, useContext, useState, type ReactNode } from 'react';

// 泛型 Provider：value 的类型由使用处决定，Provider 本身可复用
function createStoreContext<T>() {
  const Ctx = createContext<T | null>(null);
  function useStore(): T {
    const value = useContext(Ctx);
    if (value === null) throw new Error('useStore must be used within its Provider');
    return value;
  }
  return [Ctx, useStore] as const;
}

const [CartCtx, useCart] = createStoreContext<{ count: number }>();

function CartProvider({ value, children }: { value: { count: number }; children: ReactNode }) {
  return <CartCtx value={value}>{children}</CartCtx>;   // React 19：Context 直接作 Provider
}

// 泛型 Hook：返回值类型跟随入参
function useToggle(initial = false): [boolean, () => void] {
  const [on, setOn] = useState(initial);
  return [on, () => setOn((v) => !v)];
}
```

**边界与代价**：

- **泛型无法从 `children` 推断**。`children` 的类型是 `ReactNode`，不含元素类型信息；`<Select>{options.map(...)}</Select>` 推不出 `T`。要么显式 `<Select<User> ... />`，要么改成 render prop（`children: (item: T) => ReactNode`）让函数参数承载类型。
- **多个类型参数时推断顺序有讲究**。TS 按参数位置与约束求解，`<T, U extends T>` 里 `U` 依赖 `T`，把 `T` 放在前面的属性上更容易推对；实在推不出就显式指定，别硬拗。
- **泛型 + `memo`/`forwardRef` 会丢类型**（见 11.9）：`memo(List)` 把 `T` 实例化成 `unknown`，调用处 `u` 变 `unknown`（实测 TS18046）。

**实践/追问**：追问「什么时候不该用泛型组件」，答：只有两种具体类型时，联合类型或重载更可读；泛型只在「类型之间有关系需要保持」时才有价值——`List` 的 `items` 与 `render` 参数、`Select` 的 `options` 与 `value` 是典型关系，而「一个 props 字段可以是任意类型」用泛型只是把 `any` 包装得更体面。

---

## 5. 事件类型

**结论**：React 事件类型 = 「事件种类 + 挂载元素」两个维度：`React.ChangeEvent<HTMLInputElement>`、`React.MouseEvent<HTMLButtonElement>`、`React.FormEvent<HTMLFormElement>`。处理器类型用 `ChangeEventHandler<T>` 等别名；读值优先 `e.currentTarget`，但要知道 `ChangeEvent<T>` 覆写了 `target` 的类型，input 场景 `e.target.value` 也合法（见机制）。

**机制**：所有合成事件都继承 `BaseSyntheticEvent<E, C, T>`，其中 `currentTarget` 的类型是 `EventTarget & C`，`target` 默认是 `EventTarget`（个别事件会覆写，见下）。

```ts
// @types/react 19 的定义（简化）
interface SyntheticEvent<T = Element, E = Event>
  extends BaseSyntheticEvent<E, EventTarget & T, EventTarget> {}
```

通用 `SyntheticEvent<T>` 的 `currentTarget` 是 `EventTarget & T`，`target` 只是 `EventTarget`——这正是「读值用 currentTarget」的由来。但 `ChangeEvent<T>` 是特例：它在 18/19 都覆写了 `target: EventTarget & T`（19 的声明注释说明这是为兼容保留到 React 20），所以 input 场景 `e.target.value` 能通过类型检查。真正的风险场景是通用合成事件与事件委托/冒泡：`target` 可能是子元素，不保证是绑定监听器的那个元素。

| 场景 | 事件类型 | 处理器类型 | 读值方式 |
| --- | --- | --- | --- |
| 输入框内容变化 | `ChangeEvent<HTMLInputElement>` | `ChangeEventHandler<HTMLInputElement>` | `e.currentTarget.value`；`ChangeEvent` 的 `e.target.value` 也合法 |
| 按钮/任意元素点击 | `MouseEvent<HTMLButtonElement>` | `MouseEventHandler<HTMLButtonElement>` | `e.currentTarget.disabled` 等 |
| 表单提交 | `FormEvent<HTMLFormElement>` | `FormEventHandler<HTMLFormElement>` | `new FormData(e.currentTarget)` |
| 键盘 | `KeyboardEvent<HTMLInputElement>` | `KeyboardEventHandler<T>` | `e.key`、`e.currentTarget` |
| 聚焦/失焦 | `FocusEvent<HTMLInputElement>` | `FocusEventHandler<T>` | `e.currentTarget.select()` |
| 兜底/自定义 | `SyntheticEvent<HTMLInputElement, Event>` | 直接写函数类型 | 按第二参数取 `nativeEvent` |

```tsx
import type { ChangeEvent, ChangeEventHandler, FormEvent, KeyboardEvent, SyntheticEvent } from 'react';

function Events() {
  const onChange = (e: ChangeEvent<HTMLInputElement>) => {
    console.log(e.currentTarget.value);
  };

  const onChangeHandler: ChangeEventHandler<HTMLInputElement> = (e) => {
    console.log(e.currentTarget.value);
  };

  const onSubmit = (e: FormEvent<HTMLFormElement>) => {
    e.preventDefault();
    const data = new FormData(e.currentTarget);          // currentTarget 是 form
    console.log(data.get('name'));
  };

  const onKeyDown = (e: KeyboardEvent<HTMLInputElement>) => {
    if (e.key === 'Enter') e.currentTarget.blur();
  };

  // 兜底：接受比 ChangeEvent 更宽的合成事件类型
  const onAny = (e: SyntheticEvent<HTMLInputElement, Event>) => {
    console.log(e.currentTarget.value);
  };

  // ChangeEvent 覆写了 target，input 场景直接读 target 也合法
  const viaTarget = (e: ChangeEvent<HTMLInputElement>) => {
    console.log(e.target.value);
  };

  // 通用 SyntheticEvent 的 target 只是 EventTarget：读值必须 currentTarget（实测 TS2339）
  // const wrong = (e: SyntheticEvent<HTMLInputElement>) => e.target.value;

  return (
    <form onSubmit={onSubmit}>
      <input name="name" onChange={onChangeHandler} onKeyDown={onKeyDown} />
      <input name="alias" onChange={onChange} onBlur={onAny} />
      <input name="email" onChange={viaTarget} />
    </form>
  );
}
```

**受控组件的类型建模**：两种风格，选一种并统一。

```tsx
import type { ComponentProps } from 'react';

// A. 业务语义回调：value 是 string，组件内部负责从事件取值
function TextField({ value, onChange }: { value: string; onChange: (v: string) => void }) {
  return <input value={value} onChange={(e) => onChange(e.currentTarget.value)} />;
}

// B. 直接复用原生处理器类型：最适合包装原生控件
type FieldProps = { label: string } & Pick<
  ComponentProps<'input'>,
  'value' | 'onChange' | 'placeholder' | 'disabled'
>;

function Field({ label, ...rest }: FieldProps) {
  return <label>{label}<input {...rest} /></label>;
}
```

**边界与代价**：

- **不要用全局 DOM 事件类型**。`ChangeEvent` 在 DOM lib 里也有（原生 `change` 事件），`MouseEvent`、`KeyboardEvent` 同理。漏写 `React.` 前缀时 TS 会解析到全局版本，编译器不报错但字段完全不同（没有 `currentTarget` 的元素类型、没有 `nativeEvent`）。显式 `import type { ChangeEvent } from 'react'` 是最稳的写法。
- **`currentTarget` 只在处理器执行期间有效**。React 在派发结束后会把 `currentTarget` 置空（事件池虽已移除，但这是 DOM 事件语义），异步回调里再读会得到 `null`。需要在异步里用，先 `const value = e.currentTarget.value` 取出。
- **`onChange` 的语义与原生不同**：React 的 `onChange` 对应原生 `input` 事件（每次输入都触发），不是原生 `change`（失焦才触发）。类型同名，行为不同，面试常考。
- **受控组件的 `value` 类型**：`<input value={42} />` 在类型上合法（`string | number | readonly string[]`），但数字输入框里 `e.currentTarget.value` 永远是 string，`Number('')` 是 `0` 而不是空——这是「类型对了、业务错了」的经典坑。

**表单库预告**：`react-hook-form`（7.x）的类型是「schema 驱动」的：`useForm<FormValues>()` 后，`register('name')` 返回 `UseFormRegisterReturn`，`formState.errors` 是 `FieldErrors<FormValues>`，`handleSubmit(onValid)` 的 `onValid` 参数自动是 `FormValues`；配 `zodResolver(schema)` 时 `z.infer<typeof schema>` 可以替代手写 `FormValues`（细节与运行时校验见 [运行时边界与校验](runtime-boundary-and-validation.md)）。

**追问**：为什么 React 不直接暴露原生事件类型？因为合成事件抹平了浏览器差异、统一了优先级调度与事件委托；类型层保留 `nativeEvent` 作为逃生口，是「抽象 + 可下钻」的设计。

---

## 6. Hooks 类型

### 6.1 `useState<T>`

**结论**：空数组、联合类型、`null` 初始值必须显式写类型参数；惰性初始化传函数；更新用函数式写法。`useState` 的类型参数决定 setter 的入参，推断错了整条数据流都错。

```tsx
import { useState } from 'react';

type Status = 'idle' | 'loading' | 'done';
type User = { id: string; name: string };

function Hooks() {
  const [items, setItems] = useState<User[]>([]);          // ✅ 显式 T
  const [status, setStatus] = useState<Status>('idle');    // ✅ 联合收窄
  const [user, setUser] = useState<User | null>(null);     // ✅ 可空
  const [count, setCount] = useState(() => 0);             // ✅ 惰性初始化

  function add() {
    setItems((prev) => [...prev, { id: '2', name: 'B' }]);  // 函数式更新
    setCount((c) => c + 1);
    setUser(null);
    setStatus('loading');
  }

  return <button onClick={add}>{items.length}{status}{user?.name}{count}</button>;
}
```

| 写法 | 推断结果 | 问题 |
| --- | --- | --- |
| `useState([])` | `never[]` | `setItems([user])` 报错，必须显式 `useState<User[]>([])` |
| `useState(null)` | `null` | setter 只接受 `null`，要写 `useState<User \| null>(null)` |
| `useState('idle')` | `string` | 联合类型被拓宽，要写 `useState<Status>('idle')` 或 `as const`（不推荐） |
| `useState<Partial<User>>({})` | `Partial<User>` | 读字段处处可选，通常是建模偷懒 |
| `useState(fn)` | `T`（初始化器的返回值） | 想存函数本身时被当成惰性初始化（见下） |

**函数值 state 的歧义**：`useState` 把函数实参当惰性初始化器，所以「state 本身是函数」必须再包一层：

```tsx
declare function doSomething(): void;

function useHandler() {
  // ❌ 想存 handler 本身，React 却把它当惰性初始化器执行了一次，state 变成 void
  const [handler, setHandler] = useState(doSomething);

  // ✅ 再包一层，返回函数本身
  const [handler2, setHandler2] = useState<() => void>(() => doSomething);
  return { handler, setHandler, handler2, setHandler2 };
}
```

**边界**：`setState` 的类型是 `Dispatch<SetStateAction<T>>`，即「值或 `(prev: T) => T`」；传函数会被当成 updater，不接受「函数作为值」——这是上面那个坑的类型层根源。注意 `useState(doSomething)` 并不会报错，只是把 `T` 推成了 `void`，要靠「`handler` 是 void 类型」这个信号自己发现问题。另外 React 19 的类型没有放宽 `useState` 的任何行为，网上「19 改了 useState 类型」的说法不成立。

**追问**：为什么 setter 的类型是 `Dispatch<SetStateAction<T>>` 而不是 `(v: T) => void`？因为函数式更新是这个 API 的一半语义——类型必须同时接受「新值」和「基于旧值的 updater」，否则批处理场景下拿不到 `prev`。

### 6.2 `useReducer`

**结论**：用**判别联合**建模 state 与 action，`switch` 穷尽检查；昂贵的初始状态用第三参 `init`；dispatch 的类型由 reducer 推断，不需要手写。

```tsx
import { useReducer } from 'react';

type State =
  | { status: 'idle' }
  | { status: 'loading' }
  | { status: 'success'; data: string[] }
  | { status: 'error'; message: string };

type Action =
  | { type: 'fetch' }
  | { type: 'resolve'; data: string[] }
  | { type: 'reject'; message: string };

function reducer(state: State, action: Action): State {
  switch (action.type) {
    case 'fetch':
      return { status: 'loading' };
    case 'resolve':
      return { status: 'success', data: action.data };   // action 已收窄
    case 'reject':
      return { status: 'error', message: action.message };
    default: {
      const exhaustive: never = action;                   // 新增 action 忘记处理时在这里报错
      return exhaustive;
    }
  }
}

function init(arg: { initial: string[] }): State {
  return arg.initial.length ? { status: 'success', data: arg.initial } : { status: 'idle' };
}

function Todos() {
  const [state, dispatch] = useReducer(reducer, { initial: [] }, init);
  if (state.status === 'success') return <ul>{state.data.map((d) => <li key={d}>{d}</li>)}</ul>;
  return <button onClick={() => dispatch({ type: 'fetch' })}>load</button>;
}
```

**机制**：`@types/react` 19 把 dispatch 定义为 `ActionDispatch<A>`（`A` 是 reducer 的参数元组），所以 `dispatch({ type: 'fetch' })` 的实参被精确检查；无 action 参数的 reducer 才会得到可零参调用的 dispatch。`useReducer(reducer, initialArg, init)` 的三参重载里，`initialArg` 的类型 `I` 与 `init: (i: I) => S` 解耦，适合从 props/本地存储构造初始值。

**边界与代价**：`default` 分支的 `never` 检查是「穷尽性」的唯一保障，但它要求 action 联合是封闭的——如果 action 来自外部（如 WebSocket 消息），先做运行时校验再收窄，别把 `any` 断言成 `Action`。另外 state 是判别联合时，读字段前必须先按 `status` 收窄，否则 `state.data` 报错——这不是麻烦，而是逼你处理每个状态。

**追问**：`useReducer` vs `useState` 的类型判据？多字段联动、状态转移有名字（fetch/resolve/reject）用 reducer；单一值、更新逻辑一行用 useState。判别联合 + reducer 是「把状态机写进类型」的最直接方式。

### 6.3 `useRef`

**结论**：三种用途、三种类型写法——DOM 引用 `useRef<HTMLDivElement>(null)`、可变盒子 `useRef<number | null>(null)`、保存最新值 `useRef(value)`。`@types/react` 19 起**必须传实参**（零参报 TS2554）：实参可以是 `null`/`undefined`，返回类型由重载决定——`useRef<T>(null)` 得 `RefObject<T | null>`，`useRef<T | undefined>(undefined)` 得 `RefObject<T | undefined>`；且 `current` 永远可写。

```tsx
import { useRef } from 'react';

function Refs() {
  const inputRef = useRef<HTMLInputElement>(null);   // RefObject<HTMLInputElement | null>
  const timerRef = useRef<number | null>(null);      // RefObject<number | null>
  const latest = useRef(0);                          // RefObject<number>，跟随初始值推断

  latest.current = 1;                                 // ✅ 19 全类型可写
  return <input ref={inputRef} onChange={(e) => { timerRef.current = Number(e.currentTarget.value); }} />;
}

// @types/react 19：TS2554 Expected 1 arguments, but got 0
// const bad = useRef<HTMLDivElement>();

// 需要「先空后赋值」时显式写 undefined，返回 RefObject<HTMLDivElement | undefined>
function useMaybeNode() {
  return useRef<HTMLDivElement | undefined>(undefined);
}
```

| 版本 | `useRef` 重载 | `RefObject<T>` | `MutableRefObject` |
| --- | --- | --- | --- |
| 18 | `useRef<T>(v: T)`、`useRef<T>(v: T \| null)`、`useRef<T = undefined>()` | `readonly current: T \| null` | 存在，`current: T` |
| 19 | `useRef<T>(v: T)`、`useRef<T>(v: T \| null)`、`useRef<T>(v: T \| undefined)` | `current: T`（可变） | 标 `@deprecated Use RefObject instead` |

**机制**：19 的类型重写把「ref 初始为 null 所以只读」这个历史包袱删掉了：`RefObject<T>` 不再内建 `| null`，需要空值的场景由类型参数自己表达（`RefObject<HTMLDivElement | null>`）。`useRef<T>(null)` 有专门的便捷重载，返回 `RefObject<T | null>`；显式写 `useRef<T | undefined>(undefined)` 则返回 `RefObject<T | undefined>`。

**边界与代价**：① ref 变化不触发渲染，别把「要显示的数据」放 ref；② 渲染期间读写 `ref.current` 违反 React 的纯函数约定（初始化时的惰性赋值是唯一官方豁免）；③ DOM ref 在首次渲染时是 `null`，组件内访问要 `inputRef.current?.focus()`；④ 19 升级时第三方库若仍声明 `RefObject<HTMLDivElement>`（旧语义 = 可能为 null），与你的 `RefObject<HTMLDivElement | null>` 不再兼容，这是生态迁移期的真实摩擦（见 8.5）。

**追问**：`RefObject<T>` 与 `MutableRefObject<T>` 现在还有区别吗？19 里两者结构相同（`current: T`），区别只在语义与弃用状态：`RefObject` 是唯一推荐类型，`MutableRefObject` 仅为兼容保留。18 里区别是「只读 vs 可写」，很多老博客的对照表已经过期。

### 6.4 `useContext` 与自定义 Hook 收口

**结论**：`createContext<T | null>(null)` + 自定义 Hook 内判空抛错，是把「Provider 忘记包」从运行时事故变成**类型可见的 null** 的标准做法。不要让 `useContext` 散落在组件里，也不要 `createContext<T>({} as T)`。

```tsx
import { createContext, useContext } from 'react';

type Theme = { mode: 'light' | 'dark'; toggle: () => void };
const ThemeContext = createContext<Theme | null>(null);

export function useTheme(): Theme {
  const ctx = useContext(ThemeContext);
  if (ctx === null) throw new Error('useTheme must be used within <ThemeProvider>');
  return ctx;                       // 返回类型是非空 Theme
}
```

**机制**：`createContext<T>(defaultValue: T)` 的默认值是**必填**的（和 19 的 useRef 一样，官方有意要求显式传入）；`Context<T>` 的 Provider 只接受 `value: T`。默认值只在「上方找不到任何 Provider」时生效，且永不更新。

**边界**：`createContext<Theme>({} as Theme)` 会让 `useContext` 永远非空，但忘记包 Provider 时得到的是一个空壳对象，错误推迟到调用 `toggle()` 才炸；`createContext<Theme | null>(null)` 把错误提前到 hook 里，且错误信息可读。代价是每个消费点必须走自定义 Hook（不能直接 `useContext`），这恰好也是想要的约束。

**追问**：为什么不在组件里直接 `useContext`？因为那样每个调用点都要重复判空，且「本组件要求 Provider」这一契约散落在各处；收口成 `useTheme()` 后，返回类型是非空 `Theme`，判空逻辑只有一份。

### 6.5 `useCallback` / `useMemo` 的推断

**结论**：两者的类型参数都由回调/工厂函数推断，不需要手写；`useCallback` 返回**同一个函数类型**（保留参数与返回值），`useMemo` 返回工厂的返回值类型。依赖数组不参与类型检查。

```tsx
import { useCallback, useMemo } from 'react';

type Item = { id: string; name: string };

function useSorted(items: Item[]) {
  const handleSelect = useCallback((id: string) => {
    console.log(id);
  }, []);                                   // (id: string) => void

  const sorted = useMemo(
    () => [...items].sort((a, b) => a.name.localeCompare(b.name)),
    [items],
  );                                        // Item[]
  return { handleSelect, sorted };
}
```

**机制**：`useCallback<T extends Function>(callback: T, deps): T`——它不改变函数类型，只承诺「依赖不变时返回同一引用」；`useMemo<T>(factory: () => T, deps): T` 同理。所以泛型函数经过 `useCallback` 仍然保留泛型。

**边界与代价**：依赖数组的类型是 `readonly unknown[]`，**写错依赖不会报错**——漏写依赖导致的 stale closure 只能靠 `eslint-plugin-react-hooks` 的 `exhaustive-deps` 捕获。类型系统在这里帮不上忙，这是「Hooks 规则与类型无关」的又一个例证（见 11.8）。另外不要为了「看起来有类型」给 `useMemo` 显式加宽泛型（`useMemo<Item[]>(...)`），推断已经够用，显式标注反而可能掩盖返回值错误。

**追问**：`useCallback` 会让泛型函数丢类型吗？不会——它的类型是 `<T extends Function>(fn: T, deps) => T`，`T` 就是传入函数本身的类型，泛型签名被完整保留；丢泛型的是 `memo`/`forwardRef`（它们把组件当值实例化）。

### 6.6 `useId`

**结论**：`useId(): string`，用于生成 SSR 安全的稳定 id（表单 `htmlFor`/`aria-describedby`），不是列表 key 的替代品。

```tsx
import { useId } from 'react';

function EmailField() {
  const id = useId();
  return (
    <>
      <label htmlFor={id}>邮箱</label>
      <input id={id} type="email" />
    </>
  );
}
```

**边界**：id 的格式在 19.x 小版本间变过（据 React 19.1/19.2 的版本说明与社区记录，19.1 曾为 `«r123»` 形式，19.2 起改为 `_r_` 前缀以适配 `view-transition-name` 与 XML 名称合法性；**未逐版验证**），结论不受格式影响：**不要把它拼进 CSS 选择器或持久化**；需要可预测 id 时用业务主键。列表 key 用 `useId` 会导致每次挂载都变，正确做法是稳定业务 id。

**追问**：`useId` 和 `crypto.randomUUID()` 怎么选？前者在 SSR 与客户端水合时保持一致（同一组件树位置生成同一 id），后者每次调用都不同、会造成水合 mismatch；但 `useId` 只保证「稳定」，不保证「全局唯一可读」，两者用途不同。

### 6.7 Hook 类型签名速查

| Hook | 签名（`@types/react` 19.3.3 简化） | 备注 |
| --- | --- | --- |
| `useState` | `<S>(initial: S \| (() => S)) => [S, Dispatch<SetStateAction<S>>]` | 空数组/联合必须显式 S |
| `useReducer` | `<S, A>(reducer: (s: S, ...a: A) => S, initial: S) => [S, ActionDispatch<A>]` | 19 用 `ActionDispatch`，dispatch 参数被精确检查 |
| `useRef` | `<T>(v: T \| null) => RefObject<T \| null>` 等三个重载 | 19 无零参；current 可写 |
| `useContext` | `<T>(ctx: Context<T>) => T` | 默认值不参与类型收窄 |
| `useCallback` | `<T extends Function>(fn: T, deps) => T` | 保留泛型与参数类型 |
| `useMemo` | `<T>(factory: () => T, deps) => T` | 不要手写宽泛型 |
| `useId` | `() => string` | 不做 key |
| `useTransition` | `() => [boolean, TransitionStartFunction]`，回调 `() => void \| Promise<void>` | 19 起回调可为 async（Actions） |
| `useDeferredValue` | `<T>(value: T, initialValue?: T) => T` | 返回同类型 |
| `useActionState` | `<S, P>(action: (s: Awaited<S>, p: P) => S \| Promise<S>, init: Awaited<S>) => [Awaited<S>, (p: P) => void, boolean]` | 见 9.1 |
| `useOptimistic` | 两个重载：无 reducer 时 `<S>(passthrough: S) => [S, (a: S \| ((s: S) => S)) => void]`；有 reducer 时 `<S, A>(passthrough: S, reducer: (s: S, a: A) => S) => [S, (a: A) => void]` | 见 9.3 |
| `useFormStatus` | `() => FormStatus`（react-dom） | 判别联合，见 9.2 |
| `use` | `<T>(usable: Usable<T>) => T` | Promise 或 Context，可条件调用 |

---

## 7. Context 类型

**结论**：Context 的类型设计只有三件事——**默认值写什么、Provider 的 value 是什么类型、消费端怎么保证非空**。推荐 `createContext<T | null>(null)` + 自定义 Hook 收口；默认值只是「无 Provider 时的兜底」，不是初始值。

**机制**：`createContext<T>(defaultValue: T)` 返回 `Context<T>`；Provider 的 props 是 `{ value: T; children?: ReactNode }`，React 19 起可以直接 `<Ctx value={...}>` 而不写 `.Provider`。`useContext` 读最近一层 Provider 的值；`value` 变化用 `Object.is` 比较，变化会唤醒**所有**消费者。

```tsx
import { createContext, useContext, useMemo, useState, type PropsWithChildren } from 'react';

type Theme = { mode: 'light' | 'dark'; toggle: () => void };
const ThemeContext = createContext<Theme | null>(null);

export function ThemeProvider({ children }: PropsWithChildren) {
  const [mode, setMode] = useState<'light' | 'dark'>('light');
  const value = useMemo<Theme>(
    () => ({ mode, toggle: () => setMode((m) => (m === 'light' ? 'dark' : 'light')) }),
    [mode],
  );
  return <ThemeContext value={value}>{children}</ThemeContext>;
}

export function useTheme(): Theme {
  const ctx = useContext(ThemeContext);
  if (ctx === null) throw new Error('useTheme must be used within <ThemeProvider>');
  return ctx;
}
```

**默认值的三种写法与代价**：

| 写法 | 类型层 | 忘记包 Provider 时 | 适用 |
| --- | --- | --- | --- |
| `createContext<Theme \| null>(null)` | 消费端必须判空 | hook 抛可读错误 | ✅ 默认推荐 |
| `createContext<Theme>({} as Theme)` | 消费端永远非空 | 空壳对象，调用方法才炸 | ❌ 类型谎报 |
| `createContext<Theme>(realDefault)` | 非空，有真实默认值 | 静默用默认值，可能不是想要的 | 确有合理默认（如 `'light'` 主题） |

**边界与代价**：

- **`value={undefined}` 不会回退默认值**。官方明确：只要上方存在 Provider，consumer 读到的就是它的 value，包括 `undefined`。「包了 Provider 但忘了传值」是静默 bug 的高发区，`T | null` 的建模能把这类错误变成显式判空。
- **每次渲染新建对象 → 全量重渲染**。`<Ctx value={{ user, setUser }}>` 每次都是新引用，`Object.is` 永不相等；必须 `useMemo` 包 value、`useCallback` 包函数（机制与拆分手法见 [组件设计与通信模式](../react/component-patterns.md) §4.2）。
- **泛型 Context 的封装会隐藏 Provider**。`createStoreContext<T>()` 返回 `[Ctx, useStore]`，调用方拿到的是元组；可读性略降，但换来「类型参数只写一次」，适合多个同构 Context（cart、auth、settings）。

**实践/追问**：追问「Context 默认值该写 `undefined` 还是 `null`」，答：两者在类型上等价（都要 `T | null` 或 `T | undefined` 收窄），`null` 更明确表达「没有值」；真正重要的是**默认值不能伪装成可用对象**。再补一句：Context 是广播不是订阅，高频数据不要放进来。

---

## 8. ref 与 React 19（H9）

### 8.1 React 18 及以前：ref 是保留属性，必须 `forwardRef`

**结论**：18 及以前，`ref` 不是普通 prop——JSX 在创建元素时把它单独抽出，类组件拿到实例、DOM 元素拿到节点，而函数组件默认拿不到。要让函数组件把 ref 透传给内部 DOM，只能用 `forwardRef` 包一层。

```tsx
import { forwardRef, useRef } from 'react';

const MyInput = forwardRef<HTMLInputElement, { placeholder?: string }>(
  function MyInput(props, ref) {
    return <input {...props} ref={ref} />;
  },
);

function Parent() {
  const ref = useRef<HTMLInputElement>(null);
  return <MyInput ref={ref} placeholder="邮箱" />;
}
```

**机制**：`forwardRef<T, P>(render)` 的类型是 `ForwardRefExoticComponent<PropsWithoutRef<P> & RefAttributes<T>>`——它把 `ref` 从 `P` 里剥离（`PropsWithoutRef`），再用 `RefAttributes<T>` 单独声明，最后以 `(props, ref)` 两个参数调用 render。`ForwardedRef<T>` 的定义是 `((instance: T | null) => void) | RefObject<T | null> | null`（18 里是 `MutableRefObject<T | null>`）。也就是说：**forwardRef 的全部工作，就是在类型与运行时上模拟「ref 是第二个参数」**。

**边界与代价**：`forwardRef` 包出来的组件在 DevTools 里显示为 `ForwardRef`，`displayName` 要手动设；泛型无法参数化（`forwardRef` 的类型参数在定义处固定）；`memo(forwardRef(...))` 嵌套顺序敏感；一个组件库如果每层都转发 ref，就会出现四层包装。

### 8.2 React 19：ref 是普通 prop

**结论**：React 19 起，函数组件可以直接把 `ref` 当普通 prop 接收、解构、再传给内部元素；`forwardRef` 不再必要。两处官方措辞要分开看：**参考页**给 `forwardRef` 加了 Deprecated 徽标，写的是「will be deprecated in a future release」（未来版本将弃用）；**React 19 博客**的原话更重——「In future versions we will deprecate and remove `forwardRef`」（弃用并移除）。**19.0 尚未移除**，存量代码照常运行。

```tsx
import { useRef, type Ref } from 'react';

// React 19：ref 就是 props 里的一个字段
function MyInput({ placeholder, ref }: { placeholder?: string; ref?: Ref<HTMLInputElement> }) {
  return <input placeholder={placeholder} ref={ref} />;
}

function Form() {
  const ref = useRef<HTMLInputElement>(null);
  return <MyInput ref={ref} placeholder="邮箱" />;
}
```

**机制**：19 把「ref 从 props 中剥离」这一步取消了——函数组件收到的 props 里就包含 `ref`，React 只在最终把 ref 挂到宿主元素时执行赋值。类型侧对应的变化是：JSX 对函数组件的 `ref` 属性直接按 `P['ref']` 检查，所以声明 `ref?: Ref<HTMLInputElement>` 即可。注意 `ComponentProps<'input'>` 从 18 起就带 `ref`（18 为 `LegacyRef<T>`，19 收窄为 `Ref<T>`），所以「原生元素 props 里有 ref」并不是 19 的新鲜事，19 的新鲜事是「函数组件的 props 里可以直接写 ref」。

```mermaid
flowchart TB
    subgraph R18["React 18 及以前"]
        A1["父组件传 ref"] --> A2["JSX 把 ref 从 props 剥离<br/>存到 element.ref"]
        A2 --> A3["函数组件默认拿不到 ref"]
        A3 --> A4["forwardRef 包装<br/>render(props, ref)"]
        A4 --> A5["内部宿主元素 ref={ref}"]
    end
    subgraph R19["React 19"]
        B1["父组件传 ref"] --> B2["ref 进入 props"]
        B2 --> B3["function Input 收到 ref prop"]
        B3 --> B4["内部宿主元素 ref={ref}"]
    end
```

| 维度 | React 18 | React 19 |
| --- | --- | --- |
| 函数组件接收 ref | 必须 `forwardRef` | 直接 `ref` prop |
| ref prop 类型 | `RefAttributes<T>['ref']`（由 forwardRef 生成） | 自己声明 `ref?: Ref<T>` |
| 类型工具 | `ForwardedRef<T>` | `Ref<T>` |
| 访问元素上的 ref | `element.ref` | `element.props.ref`（`element.ref` 已弃用） |
| 类组件 | ref 指向实例，不进 props | 不变 |
| 回调 ref 清理 | 卸载时回调 `null` | 可返回 cleanup 函数，卸载不再传 `null`（未来弃用 `null` 调用） |

**边界与代价**：19 的 `ref` 进 props 后，`{...rest}` 透传会把 ref 一并传下去——如果目标不是 DOM 元素或不转发 ref 的组件，ref 会被静默丢弃（类型上却完全合法）。包装组件要么显式声明并转发 `ref`，要么在 `ComponentPropsWithoutRef` 上明确「本组件不支持 ref」。

**追问**：类组件也要改成 ref prop 吗？不用。类组件的 ref 仍指向实例、不进 props（官方在 19 博客里专门注明），ref as prop 只改变函数组件；`forwardRef` 的弃用也只影响函数组件这一条路径。类组件自身的类型（`Component<P, S>` 泛型、生命周期、`defaultProps` 保留）见 [类、装饰器与运行时](classes-decorators-and-runtime.md)。

### 8.3 `useImperativeHandle`：定制暴露面

**结论**：`useImperativeHandle(ref, () => handle, deps?)` 让组件决定父组件通过 ref 拿到什么——不是 DOM 节点，而是一个白名单方法对象。19 下直接配合 `ref` prop 使用，不再需要 forwardRef。

```tsx
import { useImperativeHandle, useRef, type Ref } from 'react';

type PlayerHandle = { play: () => void; pause: () => void };

function VideoPlayer({ src, ref }: { src: string; ref?: Ref<PlayerHandle> }) {
  const videoRef = useRef<HTMLVideoElement>(null);
  useImperativeHandle(ref, () => ({
    play: () => videoRef.current?.play(),
    pause: () => videoRef.current?.pause(),
  }), []);
  return <video src={src} ref={videoRef} />;
}
```

**机制**：签名是 `useImperativeHandle<T, R extends T>(ref: Ref<T> | undefined, init: () => R, deps?)`——`ref` 允许 `undefined`，所以「可选 ref prop」能直接传进来；`init` 在 commit 阶段执行，返回值赋给 ref。deps 语义与 `useEffect` 相同。

**边界与代价**：暴露面越宽，维护成本越高——handle 里的每个方法都是长期 API 承诺。能用 prop 表达的（`isOpen`、`active`、`src`）不要用 ref；适合 ref 的只有 props 表达不了的命令式动作：focus、scrollIntoView、play/pause、触发动画。官方 pitfall 原话是「不要过度使用 ref」。

**追问**：`useImperativeHandle` 的 deps 传什么？传 handle 里用到的响应式值；传 `[]` 表示 handle 只创建一次、闭包里只应使用 ref 或稳定函数。deps 漏写会让父组件拿到旧闭包里的方法——这与 `useEffect` 的 stale closure 是同一个问题。

### 8.4 回调 ref 与 cleanup（19 新语义）

**结论**：19 起回调 ref 可以返回清理函数，卸载时 React 调用它、不再调用 `ref(null)`；TS 会拒绝「隐式返回非清理函数」的写法。

```tsx
function ScrollSpy() {
  return (
    <div
      ref={(node) => {
        if (!node) return;                          // 19 的 cleanup 语义下，null 分支仍可能出现（StrictMode/替换节点）
        const onScroll = () => console.log(node.scrollTop);
        node.addEventListener('scroll', onScroll);
        return () => node.removeEventListener('scroll', onScroll);   // ✅ 清理函数
      }}
    />
  );
}
```

**机制**：`RefCallback<T>` 的返回类型在 19 里是 `void | (() => void)`（`@types/react` 用 bivariance hack 保留参数双变）。升级指南明确：返回其他值会被 TS 拒绝，因为编译器无法区分「cleanup」与「不小心返回了节点」。典型迁移是把单表达式箭头改成块体：

```diff
- <div ref={current => (instance = current)} />
+ <div ref={current => { instance = current; }} />
```

**边界**：① `forwardRef` 组件里 render 的第二个参数类型是 `ForwardedRef<T>`，回调签名是 `(instance: T | null) => void`——**类型上没有 cleanup 的概念**。由于「返回 `void` 的函数可以返回任意值」这条规则，写 `return () => {}` 不会报错，但也得不到任何类型提示；新代码走 `ref` prop 的 `Ref<T>`，其 `RefCallback` 明确声明了 `void | (() => void)`。② StrictMode 开发期会在初次挂载时双调用 ref 回调（模拟卸载/重挂），cleanup 必须与挂载严格对称。③ `ref(null)` 的调用未来会被弃用，但当前仍可能出现，回调里保留 `if (!node)` 分支更稳。

### 8.5 `RefObject` 可变性与迁移对照

**结论**：19 的类型重写把 `RefObject<T>` 从「只读的 `T | null`」改成「可写的 `T`」，`MutableRefObject` 退场。迁移时三件事：零参 `useRef` 补参数、`RefObject<T>` 的类型参数显式包含 `null`、第三方库的 RefObject 声明要跟着升级。

```tsx
// 分别用 @types/react 18 与 19 编译同一段代码
function useNode18() {
  const r18 = useRef<HTMLDivElement>(null);   // 18：RefObject<HTMLDivElement>，current: HTMLDivElement | null（只读）
  r18.current = null;                          // ❌ TS2540: Cannot assign to 'current' because it is a read-only property
  return r18;
}

function useNode19() {
  const r19 = useRef<HTMLDivElement>(null);   // 19：RefObject<HTMLDivElement | null>，current 可写
  r19.current = null;                          // ✅
  return r19;
}
```

| 类型/API | `@types/react` 18.3.12 | `@types/react` 19.3.3 |
| --- | --- | --- |
| `RefObject<T>` | `readonly current: T \| null` | `current: T` |
| `MutableRefObject<T>` | `current: T` | 保留但 `@deprecated` |
| `useRef<T>()` | 合法（`T \| undefined`） | **TS2554**，必须传参 |
| `useRef<T>(null)` | `RefObject<T>` | `RefObject<T \| null>` |
| 零参 / undefined 初值 | 零参合法，返回 `MutableRefObject<T \| undefined>` | 零参 TS2554；显式 `useRef<T \| undefined>(undefined)` → `RefObject<T \| undefined>` |
| `ForwardedRef<T>` | `((i: T \| null) => void) \| MutableRefObject<T \| null> \| null` | `((i: T \| null) => void) \| RefObject<T \| null> \| null` |

**迁移对照示例**（同一组件，18 → 19）：

```tsx
// ── React 18 + @types/react 18 ──────────────────────────────
import { forwardRef, useRef } from 'react';
const Input18 = forwardRef<HTMLInputElement, { label: string }>(({ label }, ref) => (
  <label>{label}<input ref={ref} /></label>
));

function useAutoFocus18() {
  const ref = useRef<HTMLInputElement>();      // 18 允许零参
  return ref;                                   // RefObject<HTMLInputElement>（current 只读）
}

// ── React 19 + @types/react 19 ──────────────────────────────
import { useRef, type Ref } from 'react';
function Input19({ label, ref }: { label: string; ref?: Ref<HTMLInputElement> }) {
  return <label>{label}<input ref={ref} /></label>;
}

function useAutoFocus19() {
  const ref = useRef<HTMLInputElement>(null);   // 19 必须传参
  return ref;                                    // RefObject<HTMLInputElement | null>
}
```

**边界与代价**：`RefObject` 语义变化会让**第三方库的类型**在升级时集中报错——库若把 props 声明为 `RefObject<HTMLDivElement>`（旧语义「可能为 null」），你传入的 `RefObject<HTMLDivElement | null>` 不再兼容；这不是你的代码错，而是库需要发新版。升级顺序应是：先升 `@types/react`/`@types/react-dom` 到同一代，再跑 `npx types-react-codemod@latest preset-19`，最后逐个修库的类型不兼容。

**追问**：为什么 19 要让所有 ref 都可变？因为「用 `null` 初始化就只读」是类型系统对运行时语义的错误编码——`ref.current` 本来就是可写的普通属性，只读约束只带来「先 `useRef<T | null>(null)` 再断言」这类噪音。把 `null` 交给类型参数表达，`RefObject<T>` 才能同时服务「DOM 引用」与「可变盒子」两种用途。

### 8.6 H9 一句话总结

**ref 从「特殊属性 + 包装函数」变成「普通 prop + 显式 `Ref<T>`」**：19 前靠 `forwardRef` 模拟第二参数，19 后靠 props 类型声明；`useRef` 从「可零参、可能只读」变成「必须传实参、永远可写」；回调 ref 从「`null` 表示卸载」变成「返回 cleanup」。面试里能把这三条讲成一条演化线，比背 API 清单有说服力。

---

## 9. React 19 新增 API 的类型面

### 9.1 `useActionState`

**结论**：`const [state, submit, isPending] = useActionState(action, initialState)`；`action` 的返回值成为新 state，第二个类型参数是 `submit` 的入参。`@types/react` 19 提供「无 payload」与「有 payload」两个重载。

```tsx
import { useActionState } from 'react';

type FormState = { error: string | null };

async function saveName(_prev: FormState, formData: FormData): Promise<FormState> {
  const name = formData.get('name');
  return typeof name === 'string' && name ? { error: null } : { error: 'required' };
}

function NameForm() {
  const [state, submit, isPending] = useActionState<FormState, FormData>(saveName, { error: null });
  return (
    <form action={submit}>
      <input name="name" />
      <button disabled={isPending}>save</button>
      {state.error && <p>{state.error}</p>}
    </form>
  );
}
```

**机制**：签名是 `action: (state: Awaited<State>, payload: Payload) => State | Promise<State>`，返回 `[Awaited<State>, (payload: Payload) => void, boolean]`。`State` 允许是 Promise 类型，实际暴露的 state 是 `Awaited<State>`——这让 `async` action 的返回值不需要手动解包。

**边界**：`submit` 的参数类型由 `Payload` 决定：表单场景写 `FormData`，普通按钮场景写具体载荷；不写第二个类型参数时是 `() => void`（无载荷重载）。`isPending` 是 `boolean` 而不是可选的，别写 `isPending?: boolean` 的本地包装。

**追问**：为什么 state 类型是 `Awaited<State>`？因为 action 允许返回 `Promise<State>`，而调用方拿到的必须是已解包的值；`Awaited` 让「async action 返回 Promise」与「sync action 返回值」共用同一个类型参数，不用写两套签名。

### 9.2 `useFormStatus`

**结论**：`useFormStatus()` 返回 `FormStatus`——`pending` 为判别字段的联合：`{ pending: true; data: FormData; method: string; action: ... } | { pending: false; data: null; method: null; action: null }`。必须在 `<form>` 内部的后代组件里调用。

```tsx
import { useFormStatus } from 'react-dom';

function SubmitButton() {
  const { pending, data } = useFormStatus();
  return (
    <button type="submit" disabled={pending}>
      {pending ? `提交中…（${String(data.get('name') ?? '')}）` : '提交'}
    </button>
  );
}
```

**机制**：`FormStatus` 是判别联合，`pending` 为 `true` 时 `data` 是 `FormData`，为 `false` 时 `data` 是 `null`。解构后 TS 仍保留相关性——在 `pending ? ... : ...` 的 false 分支里 `data` 就是 `null`；如果在这个分支里再写「二次判空」`data ? data.get(...) : ''`（即 `pending === false` 之后还判断 `data`），true 分支会被收窄成 `never`，报 `Property 'get' does not exist on type 'never'`（实测）。直接用 `pending` 判别、在 true 分支里取 `data`，类型才顺。

**边界**：它读的是最近的父级 `<form>` 的 status context，渲染 `<form>` 的那个组件自己调用拿不到；只在函数 action 的提交流程中生效，非 action 表单永远 `pending: false`。

**追问**：为什么不能把 `pending` 提到表单组件里再传下去？可以，但那就退回了 props 透传；`useFormStatus` 的价值是「按钮组件挪到任何表单里都自动可用」，代价是必须渲染在 `<form>` 内部——这也是它最常见的排查点。

### 9.3 `useOptimistic`

**结论**：`const [optimistic, setOptimistic] = useOptimistic(value, reducer?)`；不传 reducer 时 `setOptimistic` 直接替换，传 reducer 时 `setOptimistic(action)` 的入参类型是 `Action`。乐观值只在包住它的 Transition/Action 期间存在。

```tsx
import { useOptimistic } from 'react';

function Cart({ items }: { items: string[] }) {
  const [optimistic, addOptimistic] = useOptimistic<string[], string>(
    items,
    (current, next) => [...current, next],
  );

  async function action(formData: FormData) {
    addOptimistic(String(formData.get('name')));   // 立即上屏
    await Promise.resolve();                       // 真实提交
  }

  return (
    <form action={action}>
      <ul>{optimistic.map((i) => <li key={i}>{i}</li>)}</ul>
      <input name="name" />
    </form>
  );
}
```

**边界**：类型只能保证「你传的 action 与 reducer 的 `Action` 一致」，**不能保证 `setOptimistic` 在 Transition 内调用**——在 render 期间或普通事件里调用，运行时会警告并回滚。这是「类型覆盖不到的语义约束」的典型例子。

**追问**：失败回滚是在 promise reject 那一刻发生的吗？不是。乐观值的存活期是包住它的 Transition：请求失败后 Transition 收尾，乐观值随之消失、显示真实 `value`。所以回滚语义属于「Transition 生命周期」，不是「promise 状态」。

### 9.4 `use()`

**结论**：`use<T>(usable: Usable<T>): T`，`Usable<T>` 是 `Promise<T> | Context<T>`。读 Promise 未就绪时挂起给最近的 Suspense；读 Context 等价于 `useContext`，但**可以在条件/循环里调用**。

```tsx
import { use } from 'react';

function Comments({ commentsPromise }: { commentsPromise: Promise<string[]> }) {
  const comments = use(commentsPromise);     // 返回 string[]，不是 Promise<string[]>
  return <ul>{comments.map((c) => <li key={c}>{c}</li>)}</ul>;
}
```

**机制**：类型上是「同步返回 `T`」，运行时通过 throw Promise 与 Suspense 集成。`use(Context)` 的类型参数与 `useContext` 一致，但不受 Hooks 调用顺序约束，因为 `use` 不占 Hook 链表的槽位（机制见 [Hooks 原理](../react/hooks-mechanics.md) §5.1）。

**边界**：`use` 不能放在 `try/catch` 里（会吞掉 Suspense 的控制流异常）；Promise 必须来自可缓存来源（模块级缓存、框架 loader、Server Component 传入），render 里现场 `new Promise` 会无限挂起。类型系统对这两点都无能为力。

**追问**：`use(promise)` 和 `.then + setState` 的本质区别？前者把「数据未就绪」表达成渲染状态（挂起交给 Suspense），后者表达成组件状态（loading），要自己维护每处的加载与竞态；但 `use` 要求 promise 已在渲染之外创建好，不能替代所有请求逻辑。

### 9.5 Server Components、Server Actions 与 `Awaited`

**结论**：async 组件的类型就是「返回 `Promise<ReactNode>` 的函数」；`'use server'` 函数在类型层只是一个普通 async 函数，**序列化边界不在类型系统里**。用 `Awaited<ReturnType<typeof loader>>` 把服务端数据形状带到客户端 props。

```tsx
import type { JSX } from 'react';

// Server Component：async 函数，返回 Promise<JSX.Element>
async function Page(): Promise<JSX.Element> {
  const data = await getData();
  return <DataView data={data} />;
}

async function getData() {
  return { list: [] as string[] };
}

// 用 Awaited 复用 loader 的返回类型，避免手写两份
type LoaderData = Awaited<ReturnType<typeof getData>>;
function DataView({ data }: { data: LoaderData }) {
  return <span>{data.list.length}</span>;
}
```

**机制**：React 19 的 `FunctionComponent` 返回类型放宽到 `ReactNode | Promise<ReactNode>`，因此 `async function` 组件在类型上被接受；但客户端组件在运行时不能 async（并发渲染要求可中断、可重放），只有 RSC 环境能 await。也就是说，**类型比运行时宽**：

```tsx
'use client';
import type { JSX } from 'react';

// 类型检查通过（实测无报错），运行时 React 会拒绝：客户端组件不能是 async
async function BadClient(): Promise<JSX.Element> {
  return <div />;
}
```

**Server Actions 的类型边界**：

| 检查项 | 类型系统 | 实际约束 |
| --- | --- | --- |
| 参数/返回值形状 | ✅ 函数签名 | 必须可序列化（函数、类实例、Symbol 不行） |
| `'use server'` 指令 | ❌ 字符串字面量，无类型含义 | 打包器据此生成 RPC 端点 |
| Server → Client 传函数 | ✅ 类型允许（函数类型合法） | 只有 Server Action 能传，普通函数报错 |
| Cookie/headers 等请求上下文 | ❌ | 只能在服务端调用 |
| 客户端组件里 `await` | ❌ 类型不报错 | 运行时报错 |

**实践**：把「序列化约束」写在 props 类型的注释与校验层里，别指望 TS——这正是 [运行时边界与校验](runtime-boundary-and-validation.md) 的主题：类型只描述「你期望的形状」，不验证「跨进程序列化后的形状」。服务端/客户端边界的工程细节见 [SSR 与 Server Components](../react/ssr-and-server-components.md)。

---

## 10. 样式与静态资源

### 10.1 CSS Modules 的类型声明

**结论**：`*.module.css` 需要环境声明，否则 `import styles from './x.module.css'` 报「Cannot find module」。Vite 由 `vite/client` 提供；Next.js 内置；自建构建要自己写。

```ts
// env.d.ts
declare module '*.module.css' {
  const classes: { readonly [key: string]: string };
  export default classes;
}
```

**边界与代价**：索引签名的代价是**拼错类名不报错**——`styles.buton` 是 `string`，运行时是 `undefined`，className 变成 `"undefined"`。要真正类型安全需用 `typed-css-modules` 或 CSS Modules 的 `.d.ts` 生成器，把每个类名生成为字面量键。

**追问**：为什么社区大多接受「类名不检查」？因为构建工具无法在运行时校验 CSS 类是否存在，而生成 `.d.ts` 需要额外的构建步骤；多数团队用「CSS 变量 + Tailwind」绕开了这个问题。类型在这里的性价比取决于样式规模。

### 10.2 `clsx` 与 `tailwind-merge`

```tsx
import clsx, { type ClassValue } from 'clsx';
import { twMerge } from 'tailwind-merge';

// 两个库的入参类型都是 ClassValue（string | number | null | undefined | false | ClassValue[] | Record<string, boolean>）
export function cn(...inputs: ClassValue[]): string {
  return twMerge(clsx(inputs));
}
```

**机制**：`clsx` 负责「条件拼接」，`twMerge` 负责「同族 Tailwind 类去重（后者胜）」。类型上二者都接受 `ClassValue`，所以 `cn('p-2', isActive && 'bg-blue-500', { 'opacity-50': disabled })` 全部合法。

**边界**：`twMerge` 只认识 Tailwind 的类名语法，自定义 CSS 类冲突它不处理；`cn` 每次调用都返回新字符串，但 `className` 按值比较，不会像对象/函数那样让 `memo` 失效。

**追问**：`cn` 应该放在组件内还是模块级？它不依赖组件状态，放模块级导出的工具文件里即可；组件内每次渲染调用只是拼字符串，成本可忽略，但不要把它塞进 `useMemo` 制造无谓的依赖。

### 10.3 `styled-components` 的泛型与 transient props

```tsx
import styled from 'styled-components';

// v6：泛型写在 factory 上；$ 前缀的 transient props 不落到 DOM
const Button = styled.button<{ $tone?: 'primary' | 'danger' }>`
  background: ${(p) => (p.$tone === 'danger' ? '#d33' : '#06c')};
  color: #fff;
`;

const el = <Button $tone="danger">删除</Button>;
```

**机制**：`styled.button<Props>` 把 `Props` 合并进 `ComponentProps<'button'>`；`$` 前缀是 styled-components 的约定，用于「只给样式用、不透传 DOM」的属性，避免 React 的 unknown prop 警告。

**边界**：泛型参数是「额外 props」，不是「替换原生 props」；`as` 多态（`styled.button<Props>` 渲染成 `a`）需要额外泛型参数，类型会变复杂；RSC 环境下 styled-components 需要 registry 配合 SSR，类型层无感知。

**追问**：`$` 前缀是类型魔法吗？不是——它是 styled-components 的运行时约定（transient props），类型层只是允许它出现在 props 里；真正的价值是避免把这些属性 spread 到 DOM 上触发 React 的 unknown prop 警告。

### 10.4 SVG 组件与图片导入

```ts
// SVG 作为 React 组件（vite-plugin-svgr 约定；Next.js 用 @svgr/webpack 配置）
declare module '*.svg?react' {
  import type { FunctionComponent, SVGProps } from 'react';
  const ReactComponent: FunctionComponent<SVGProps<SVGSVGElement>>;
  export default ReactComponent;
}

// 图片作为 URL 字符串
declare module '*.png' {
  const src: string;
  export default src;
}
```

**机制**：`SVGProps<SVGSVGElement>` 包含 `className`、`fill`、`stroke`、`aria-*` 等，`currentColor` 通过 `fill="currentColor"` 继承文字颜色。Next.js 的静态图片导入返回 `StaticImageData`（含 `src`/`width`/`height`/`blurDataURL`），不是 `string`，`next/image` 的 `src` 接受两者——这是「同一个 import，两种类型」的高频混淆点。

| 资源 | 默认类型 | 备注 |
| --- | --- | --- |
| `*.module.css` | `{ readonly [k: string]: string }` | 拼错类名不报错 |
| `*.css` | 副作用导入 | TS 6.0/7.0 默认 `noUncheckedSideEffectImports: true`，需声明 |
| `*.svg?react` | `FunctionComponent<SVGProps<SVGSVGElement>>` | 需插件支持 |
| `*.png`（Vite） | `string` | URL |
| `*.png`（Next） | `StaticImageData` | 含尺寸与模糊占位 |
| `?url` / `?raw` | `string` | Vite 后缀查询，需对应声明 |

**追问**：为什么 `next/image` 的 `src` 既接 `string` 又接 `StaticImageData`？`string` 支持远程/动态 URL（但必须给 `width`/`height` 或 `fill`），`StaticImageData` 携带构建期尺寸与模糊占位，能自动推断宽高；两者的类型分支就是「静态导入 vs 远程地址」的边界。

---

## 11. 常见坑清单

### 11.1 全局 `JSX` 命名空间不存在了

**症状**：升级 `@types/react` 19 后，满屏 `Cannot find namespace 'JSX'`（实测 TS2503）。

**根因**：19 把 JSX 命名空间收进 `React.JSX`，同时删除全局声明；`jsx: react-jsx` 下由 `react/jsx-runtime` 提供类型，不再有全局 `JSX`。

**修复**：`JSX.Element` → `React.JSX.Element`（或更常用的 `ReactElement`）；`JSX.IntrinsicElements` → `React.JSX.IntrinsicElements`。这是纯机械替换，官方 codemod `types-react-codemod` 的 `scoped-jsx` 可处理。

### 11.2 `React` 未导入报错与 `jsx: react-jsx`

**症状**：`React refers to a UMD global, but the current file is a module` 或 `Cannot find name 'React'`。

**根因**：`jsx: react-jsx` 下 JSX 编译为 `jsx()`/`jsxs()`，运行时不需要 `React` 在作用域；但**类型位置**写 `React.ReactNode`、`React.FC` 仍需要导入。`jsx: preserve`/`react` 则要求运行时 `React` 在作用域。

**修复**：`import type * as React from 'react'`（仅类型）或按需 `import type { ReactNode } from 'react'`；开了 `verbatimModuleSyntax` 时必须写 `import type`，否则会被保留成运行时导入。

### 11.3 `@types/react` 与 `@types/react-dom` 版本必须同代

**症状**：`Type 'Element' is not assignable to type 'ReactNode'`、JSX 元素类型不匹配、`useFormStatus` 找不到。

**根因**：`react-dom` 的类型依赖 `@types/react` 的内部类型（`ReactElement`、`JSX` 命名空间、`Ref`）；两包跨大版本（18 的 dom + 19 的 react）时，同名类型是**两个不同声明**，结构不兼容。monorepo 里出现两份 `@types/react` 也会这样。

**修复**：`@types/react` 与 `@types/react-dom` 同时升级、锁同一主版本；用 `npm ls @types/react` / `pnpm why @types/react` 查重复；`resolutions`/`overrides` 强制单例。

### 11.4 `key` 不是 prop

**症状**：组件里 `props.key` 永远是 `undefined`，但类型不报错。

**根因**：React 在创建元素时把 `key` 抽出存在 element 上，不传给组件；而 `@types/react` **从 18 起**就把 `key?: Key | null` 放在 `React.Attributes` 上（`JSX.IntrinsicAttributes extends React.Attributes`），**所有** JSX 元素都接受——这不是 19 新增，于是长期存在「类型允许、运行时没有」的缝隙。

**修复**：不要声明 `key` 为 props；需要「身份」时用显式 `id` prop；读 key 用 `element.key`（不是 `props.key`）。

```tsx
declare const items: { id: string }[];

function Item({ id }: { id: string }) {   // ✅ 业务 id 显式传
  return <li>{id}</li>;
}
const list = items.map((it) => <Item key={it.id} id={it.id} />);
```

### 11.5 组件返回类型：`ReactNode` 已经合法，但 `JSX.Element` 更窄

**症状**：把返回类型标成 `React.JSX.Element` 后，组件不能返回字符串/数组/`null`；反过来标成 `ReactNode` 又让「必须渲染一个元素」的约束消失。

**根因**：返回类型的宽窄随版本变化——`@types/react` 17 的 `FC` 返回 `ReactElement | null`，18.3 起已是 `ReactNode`（实测 `const C: React.FC = () => 'text'` 通过），19 再加 `Promise<ReactNode>`。`React.JSX.Element` 是 `ReactElement<any, any>` 的别名，只能表示**单个元素**，表达不了字符串、数组、`undefined`。所以「组件不能返回 ReactNode」是过时说法，真正的问题是**你选哪种返回类型表达意图**。

**修复**：需要「必须是一个元素」时标 `ReactElement`/`React.JSX.Element`；需要多根、字符串、条件返回 `null` 时不标返回类型，让推断处理；`async` 只写在 Server Component 文件里——19 的类型会放行客户端 async 组件，运行时不会。

### 11.6 `children` 误用

| 误用 | 报错 | 修复 |
| --- | --- | --- |
| `children: ReactNode` 却当函数调用 | This expression is not callable | 类型改 `(x: T) => ReactNode` |
| `children: string` 却传 `<b>` | Type 'Element' is not assignable to type 'string' | 改 `ReactNode` |
| `children: ReactElement` 却传数组 | 不接受 `ReactNode[]` | 改 `ReactNode` 或 `ReactElement \| ReactElement[]` |
| 读 `child.props.x` | `props` 是 `unknown`（19） | `ReactElement<{ x: T }>` 或 `isValidElement` 收窄 |
| `Children.map` 后类型丢失 | 返回 `ReactNode[]` | 用显式数组渲染，或接受类型退化 |

### 11.7 `any` 传染

`ComponentProps<any>`、`React.FC<any>`、事件参数写 `any`，都会让整条推断链失效：`any` 与任何类型运算的结果还是 `any`，错误被推迟到运行时。检查手段：`noImplicitAny`（`strict` 已含）+ `@typescript-eslint/no-explicit-any` + 禁止在 props 边界写 `any`。需要「任意 props」时用 `unknown` + 收窄，或泛型约束 `<P extends object>`。

### 11.8 Hooks 规则与类型无关

**结论**：类型系统**不检查** Hook 的调用顺序、条件调用、依赖数组完整性。`if (cond) { useState() }` 完全能通过编译，运行时靠 Hook 链表的顺序断言兜底（开发期报错、生产期状态错乱）。

**修复**：`eslint-plugin-react-hooks` 的 `rules-of-hooks` 与 `exhaustive-deps` 是唯一前置防线；CI 里作为 error 级别；`use()` 是唯一允许条件调用的例外（它不占槽位）。

### 11.9 泛型组件在 `memo` 中类型丢失

**症状**：`const MemoList = memo(List)` 后，`render={(u) => u.name}` 报 `'u' is of type 'unknown'`（实测 TS18046）。

**根因**：`memo<P extends object>(Component: FunctionComponent<P>)` 先把泛型函数**实例化**成 `FunctionComponent<ListProps<unknown>>`，`T` 在这一步被固定为 `unknown`；`memo` 的第二个重载 `memo<T extends ComponentType<any>>(Component: T)` 也救不了，因为传入的已经是实例化后的函数。

**修复**：断言回原类型（最简单）或包一层非泛型组件：

```tsx
const MemoList = memo(List) as typeof List;      // ✅ 保留泛型签名
// 或者：把泛型收在内部，外层组件只接受具体类型
```

同样的丢失发生在 `forwardRef`（19 前）与 HOC 包装：任何「把组件当值传递」的 API 都会实例化泛型。

### 11.10 受控组件的 `value` 类型

`<input value={n} />` 的 `value` 是 `string | number | readonly string[]`，传数字合法，但 `onChange` 里 `e.currentTarget.value` 是 string；`Number('')` 得 `0`，`parseInt('')` 得 `NaN`。类型不区分「数字输入框」与「文本输入框」——需要数字时在 onChange 里做空串判断，或用 `valueAsNumber`（仅部分场景）。

### 11.11 `useRef<T>()` 与 `RefObject` 迁移

19 升级三大症状：`useRef<T>()` 报 TS2554、`ref.current = x` 在 18 类型上报只读、第三方库 `RefObject<T>` 不兼容。修复顺序见 8.5：先统一 `@types` 版本，再跑 codemod，最后修库。

### 11.12 `ReactElement` 的 props 默认 `unknown`

19 把 `ReactElement<P = unknown>` 的默认 `P` 从 `any` 改为 `unknown`（升级指南明确）。旧代码 `React.Children.map(children, (c) => c.props.className)` 会从「静默 any」变成报错。修复：显式 `ReactElement<{ className?: string }>`，或 `isValidElement<{ className?: string }>(c)` 收窄。

---

## 12. 测试与类型

**结论**：Testing Library 的查询返回 `HTMLElement`（不是 `Element`），`jest-dom` 的匹配器需要在测试入口导入类型扩展；组件 props 复用 `ComponentProps<typeof Component>`；类型测试用 `@ts-expect-error` 与 `expectTypeOf`/`tsd`。

**机制**：`@testing-library/react` 的 `render` 返回 `RenderResult`，`screen.getByRole('button')` 返回 `HTMLElement`；`getByRole` 的 role 参数类型是 `ByRoleMatcher = ARIARole | (string & {})`——已知 ARIA 角色有补全，但**类型接受任意字符串**，角色名拼错不会编译报错，只会在运行时找不到元素。`jest-dom` 通过扩展断言接口（jest 的 `Matchers` / vitest 的 `Assertion`）补充匹配器类型，不导入入口就只有运行时方法、没有类型。

```tsx
import { render, screen } from '@testing-library/react';
import '@testing-library/jest-dom/vitest';    // Vitest 入口；Jest 用 '@testing-library/jest-dom'
import { expect, test } from 'vitest';

import { Button } from './Button';

test('渲染按钮文案', () => {
  render(<Button onPress={() => {}}>提交</Button>);
  const btn = screen.getByRole('button', { name: '提交' });   // HTMLElement
  expect(btn).toBeInTheDocument();                             // 依赖 jest-dom 类型
  expect(btn).toBeEnabled();
});
```

**复用 props 类型**：

```tsx
import type { ComponentProps } from 'react';
import { Button } from './Button';

type ButtonProps = ComponentProps<typeof Button>;      // 测试工厂、Storybook、文档示例共用
const defaultProps: ButtonProps = { onPress: () => {}, children: 'ok' };
```

**类型测试预告**：`// @ts-expect-error` 放在「预期编译失败」的行上，若该行不报错则测试失败——这是最轻量的类型回归测试；`vitest` 的 `expectTypeOf` 做类型断言；`tsd`/`dtslint` 面向库的 `.d.ts` 发布测试。注意 TS 7.0 不提供 compiler API（计划 7.1），依赖 compiler API 的类型测试工具在 7.x 生态里需要过渡方案（详见 [TypeScript 7 原生编译器与迁移](typescript-7-native-and-migration.md)）。

**边界**：Testing Library 的类型只保证「查询到的元素是 HTMLElement」，不保证「查询一定命中」——`getBy*` 失败是运行时抛错；`queryBy*` 返回 `HTMLElement | null`，用之前要判空，这也是类型在测试里最常被忽略的一处。

---

## 13. 高频追问集

**Q1：`React.FC` 到底好不好？**
期望答案：现在不建议用。历史上它提供隐式 `children` 与统一签名，但 `@types/react` 18 删掉了隐式 children（`<FC>text</FC>` 报 TS2559），19 又删了 `defaultProps` 字段、把返回类型放宽到 `ReactNode | Promise<ReactNode>`。剩下三个问题：泛型组件无法参数化、返回类型约束与运行时 async 限制错位、多一层无收益的间接。团队规范是「显式 props + 函数声明」，需要 ref 用 `ref?: Ref<T>`。

**Q2：`children` 类型怎么定？**
期望答案：默认 `ReactNode`（接受文本、元素、数组、条件值、Portal）；要保证单元素或注入 props 用 `ReactElement` / `ReactElement<Props>`；要交出渲染权用 `(data: T) => ReactNode`；纯文本才用 `string`。19 的两个变化：`ReactNode` 包含 Promise、全局 `JSX` 命名空间移除（改用 `React.JSX.Element`）。`ReactNode` 的代价是组件内部不能假设它是元素。

**Q3：`useRef` 的两种类型是什么？**
期望答案：18 是 `MutableRefObject<T>`（`current: T`，可写）与 `RefObject<T>`（`readonly current: T | null`），由重载决定。19 合并为单一 `RefObject<T> { current: T }`，`MutableRefObject` 标 deprecated；`useRef<T>(null)` 返回 `RefObject<T | null>`，`useRef<T | undefined>(undefined)` 返回 `RefObject<T | undefined>`；零参 `useRef<T>()` 报 TS2554。语义上仍是两种用途：DOM 引用与可变盒子。

**Q4：`forwardRef` 的原理是什么？19 改了什么？**
期望答案：18 及以前 `ref` 是保留属性，JSX 创建元素时把它从 props 剥离；函数组件拿不到，`forwardRef` 用 `(props, ref)` 两个参数模拟第二参数，类型上是 `ForwardRefExoticComponent<PropsWithoutRef<P> & RefAttributes<T>>`。19 起 `ref` 直接进 props，函数组件声明 `ref?: Ref<T>` 即可。弃用措辞分两处：参考页写的是 future release 将弃用（Deprecated 徽标），19 博客才说未来会 deprecate and remove；19.0 未移除。同时回调 ref 可返回 cleanup、卸载不再调 `ref(null)`、`element.ref` 改用 `element.props.ref`。迁移注意：隐式返回（如返回节点）会被 TS 拒绝，单表达式箭头要改块体；`ForwardedRef` 的类型仍以 `void` 签名表达，不体现 cleanup——想拿到 cleanup 的类型约束，用 `ref` prop 的 `Ref<T>`。

**Q5：怎么写泛型组件？**
期望答案：`function List<T>({ items, render }: ListProps<T>)`，`T` 从 `items` 推断，`render` 参数自动得到 `T`；`.tsx` 里泛型箭头函数要写 `<T,>` 或 `<T extends unknown>` 消除 JSX 歧义；默认值 `<T = string>` 给「最常见场景」兜底；泛型 Context/Hook 同理。两个边界：泛型无法从 `children` 推断（要显式 `<List<User>>` 或 render prop）；`memo`/`forwardRef` 包装会实例化泛型，`T` 退化为 `unknown`（实测 TS18046），需要 `as typeof List` 断言。

**Q6：事件类型怎么选？**
期望答案：看「事件名 + 元素」：`ChangeEvent<HTMLInputElement>`、`MouseEvent<HTMLButtonElement>`、`FormEvent<HTMLFormElement>`、`KeyboardEvent<T>`、`FocusEvent<T>`；处理器用 `ChangeEventHandler<T>` 等别名。读值优先 `e.currentTarget`（`EventTarget & T`）；`ChangeEvent<T>` 是特例，它把 `target` 也覆写成 `EventTarget & T`，所以 input 场景 `e.target.value` 合法；通用 `SyntheticEvent`、事件委托/冒泡场景下 `target` 可能不是绑定元素，必须用 `currentTarget`。异步里要先把值取出来再进回调。不要用全局 DOM 的同名事件类型，显式从 `react` 导入 type。

**Q7：Context 默认值怎么写？**
期望答案：`createContext<T | null>(null)` + 自定义 Hook 判空抛错；不要 `{} as T`（类型谎报，错误推迟到调用方法）。默认值只在无 Provider 时兜底、永不更新；`value={undefined}` 不会回退默认值。value 要用 `useMemo` 稳定引用，否则所有消费者每次重渲染（`memo` 拦不住 Context 传播）。

**Q8：`@types/react` 版本不匹配会怎样？**
期望答案：`@types/react-dom` 的类型引用 `@types/react` 的内部类型，两者跨大版本时同名类型是两份声明，报「Element 不能赋给 ReactNode」「JSX 元素类型不匹配」等结构错误；monorepo 出现两份 `@types/react` 同理（两个 `JSX` 命名空间）。治理：同代升级、锁版本、`overrides` 去重、`npm ls @types/react` 检查。

**Q9：类型能保证 React 运行时安全吗？**
期望答案：不能。类型在编译后擦除，且 React 有几处「类型比运行时宽」：`ReactNode` 19 含 Promise（客户端 async 组件过编译但运行时拒绝）、`key` 可写进 props 但运行时被剥离、`useOptimistic` 的 set 必须在 Transition 内但类型不检查、Server Action 的参数必须可序列化但类型不验证。工程上要配运行时校验（zod 等）与 lint（Hooks 规则）。

**Q10：为什么 `key` 不是 prop？**
期望答案：`key` 是 React 的协调提示，不是组件输入——React 在创建元素时把它抽到 element 上用于 diff，组件不该依赖它。类型侧从 `@types/react` 18 起就把 `key?: Key | null` 放在 `React.Attributes`（`IntrinsicAttributes` 继承它），所有 JSX 元素都接受，于是「类型允许、props 里没有」；这不是 19 的新变化。需要身份就用显式 `id`。

**Q11：`ReactNode`、`ReactElement`、`JSX.Element` 什么关系？**
期望答案：`ReactElement` 是对象结构（`type`/`props`/`key`）；`React.JSX.Element` 是 `ReactElement<any, any>` 的别名，专指 JSX 产物；`ReactNode` 是「可渲染值的并集」，包含 `ReactElement`、`string`、`number`、`bigint`、`Iterable<ReactNode>`、`ReactPortal`、`boolean`、`null`、`undefined`、`Promise<AwaitedReactNode>`（19）。`ReactNode` ⊃ `ReactElement`；`JSX.Element` 已被收进 `React.JSX`，全局不可用。

---

## 14. 参考资料

**React 官方**

- `useRef` 参考（`current` 可变、不在渲染期读写）：<https://react.dev/reference/react/useRef>
- React 19 升级指南（`useRef` 必须带参、`RefObject` 可变、`MutableRefObject` 弃用、ref cleanup、`element.ref`、`ReactElement` props 默认 `unknown`、`JSX` 移入 `React.JSX`）：<https://react.dev/blog/2024/04/25/react-19-upgrade-guide>
- React 19 发布博客（ref as prop、Actions、`use`）：<https://react.dev/blog/2024/12/05/react-19>
- `forwardRef`（已标 Deprecated，19.0 未移除）：<https://react.dev/reference/react/forwardRef>
- `useImperativeHandle`：<https://react.dev/reference/react/useImperativeHandle>
- `createContext` / `useContext`（默认值语义、memo 拦不住传播）：<https://react.dev/reference/react/createContext>、<https://react.dev/reference/react/useContext>
- `useActionState`：<https://react.dev/reference/react/useActionState>
- `useFormStatus`：<https://react.dev/reference/react-dom/hooks/useFormStatus>
- `useOptimistic`：<https://react.dev/reference/react/useOptimistic>
- `use`：<https://react.dev/reference/react/use>
- `<form>` 与 Server Functions：<https://react.dev/reference/react-dom/components/form>

**类型声明锚点**（`@types/react@19.3.3` / `@types/react-dom@19.x`）

- `RefObject`、`Ref`、`RefCallback`、`ForwardedRef`：`index.d.ts` 中 `interface RefObject`、`type Ref`、`type RefCallback`、`type ForwardedRef`
- `FunctionComponent` / `FC`：`(props: P) => ReactNode | Promise<ReactNode>`，含 `displayName`，无 `defaultProps`
- `ReactNode`：含 `bigint`、`Iterable<ReactNode>`、`Promise<AwaitedReactNode>`
- `ReactElement<P = unknown, T = ...>`：19 起 `P` 默认 `unknown`
- `ComponentProps` / `ComponentPropsWithRef` / `ComponentPropsWithoutRef` / `PropsWithoutRef` / `PropsWithChildren`
- `useRef` 三个重载、`useReducer` 的 `ActionDispatch`、`useActionState` 两个重载、`useOptimistic` 两个重载、`use<T>(usable: Usable<T>)`
- `FormStatus = FormStatusPending | FormStatusNotPending`（`@types/react-dom`）

**TypeScript**

- TS Handbook · JSX：<https://www.typescriptlang.org/docs/handbook/jsx.html>
- TS 7.0 发布说明（基线版本与生态影响）：<https://devblogs.microsoft.com/typescript/>
- `exactOptionalPropertyTypes`（TS 4.4）：<https://www.typescriptlang.org/tsconfig#exactOptionalPropertyTypes>

**测试**

- Testing Library · React：<https://testing-library.com/docs/react-testing-library/intro/>
- jest-dom 匹配器：<https://github.com/testing-library/jest-dom>
- Vitest `expectTypeOf`：<https://vitest.dev/api/expect-typeof>

**兄弟专题**：[TypeScript 常见面试题总结](summary.md)、[泛型与类型推断](generics-and-inference.md)、[类、装饰器与运行时](classes-decorators-and-runtime.md)、[运行时边界与校验](runtime-boundary-and-validation.md)、[React 常见面试题总结](../react/summary.md)、[组件设计与通信模式](../react/component-patterns.md)、[Hooks 原理](../react/hooks-mechanics.md)、[React 19 与并发特性](../react/react19-and-concurrency.md)、[SSR 与 Server Components](../react/ssr-and-server-components.md)

---

## 附：一页速记

**props 层**
1. props 用 `type`；需要声明合并/主题增强才用 `interface`。
2. 默认值用解构默认参数，`defaultProps` 在 React 19 已移除（类型上也删了）。
3. 包装原生元素用 `ComponentProps<'button'>`；冲突属性先 `Omit` 再交叉。
4. `React.FC` 不用：18 起无隐式 children，泛型不可参数化，19 返回类型放宽到 `ReactNode | Promise<ReactNode>`。

**children 层**
5. 默认 `ReactNode`；单元素用 `ReactElement`；注入 props 用 `ReactElement<P>`；渲染权用函数类型。
6. 19：`ReactNode` 含 Promise；全局 `JSX` 命名空间移除，写 `React.JSX.Element`；`ReactElement` 的 props 默认 `unknown`。

**泛型层**
7. `function List<T>({ items, render }: ListProps<T>)`；`.tsx` 泛型箭头写 `<T,>`；默认值 `<T = string>`。
8. 泛型推不出 children；`memo`/`forwardRef` 会实例化泛型，`T` 退化为 `unknown`。

**事件层**
9. `ChangeEvent<HTMLInputElement>` 等 = 事件名 + 元素；处理器用 `ChangeEventHandler<T>`。
10. `currentTarget` 有元素类型，`target` 只是 `EventTarget`；异步里先取值。

**Hooks 层**
11. `useState([])` 是 `never[]`，空数组/联合/null 必须显式 `T`；函数值 state 要 `useState<() => void>(() => handler)`。
12. `useReducer` 用判别联合 + `never` 穷尽检查；三参 `init` 做惰性初始化。
13. 19 的 `useRef` 必须带参，`RefObject<T>` 的 `current` 可写，`MutableRefObject` 弃用。
14. `useCallback`/`useMemo` 类型靠推断，依赖数组不被类型检查——靠 `exhaustive-deps`。

**Context 层**
15. `createContext<T | null>(null)` + 自定义 Hook 判空；默认值只是无 Provider 兜底。
16. value 用 `useMemo`，函数用 `useCallback`；Context 变化唤醒全部消费者，memo 拦不住。

**ref 与 19（H9）**
17. 18：ref 是保留属性，函数组件必须 `forwardRef`；19：ref 是普通 prop，`function C({ ref }: { ref?: Ref<T> })`。
18. 19 回调 ref 可返回 cleanup，隐式返回被 TS 拒绝；`element.ref` → `element.props.ref`。
19. `useImperativeHandle` 暴露白名单方法；能用 prop 表达就别用 ref。

**19 新 API**
20. `useActionState<State, Payload>` 返回 `[state, submit, isPending]`；`useFormStatus` 是 `pending` 判别联合；`useOptimistic` 的 set 必须在 Transition 内。
21. `use<T>(usable)` 同步返回 `T`，可条件调用；promise 必须可缓存、不能 try/catch。
22. RSC 的 async 组件在类型上合法，客户端运行时不允许；`'use server'` 的序列化边界类型不检查。

**坑与治理**
23. `@types/react` 与 `@types/react-dom` 同代升级、单例；`key` 不是 prop（类型允许、运行时剥离）。
24. Hooks 规则、依赖数组、`useOptimistic` 的调用时机、Server Action 序列化——类型都管不了，靠 lint + 运行时校验。

> React + TS 的全部功力，最终落在两个判断上：**这个类型是在描述契约，还是在掩盖运行时？** 以及**这处类型放宽（`ReactNode` 含 Promise、`key` 可写、async 组件合法）是便利，还是把错误推迟到了线上？**

# 类、装饰器与运行时产物：类型擦除的另一面

> 一句话概括：TypeScript 的类型在编译后被整体擦除，但 `class` 语法、`enum`、`namespace`、参数属性与装饰器元数据会留下**真实的运行时产物**；分不清「哪些是纯类型、哪些会发射代码」，就会在构建链、包体积、反射与私有性上同时踩坑。

预计阅读时间：大约 100 分钟

所属主题：[TypeScript 常见面试题总结](summary.md)

本文以 **TypeScript 7.0.2** 为基线（2026-07-08 GA，编译器与语言服务的 Go 原生移植），**TS 6.0**（2026-03-23，最后一个 JS 代码库版本）作迁移对照，5.x 行为差异单独标注。6.0/7.0 默认 `strict: true`、`module: esnext`、`target` 为当前最新稳定 ES（6.0 为 `es2025`，官方称浮动目标），因此 **`useDefineForClassFields` 默认为 `true`**（`target ≥ ES2022` 时的既有规则），`types` 默认为 `[]`。编译器锚点用 TypeScript 5.x/6.0 的 `src/compiler/*.ts` 路径（如 `transformers/ts.ts`、`transformers/legacyDecorators.ts`、`transformers/esDecorators.ts`、`checker.ts`）；7.0 是 Go 实现，只说明对应模块职责，**不编造 Go 文件路径**。TypeScript 没有 ECMAScript 式的正式语言规范，规范锚点使用官方 Handbook/Release Notes 与 TC39 提案原文。

---

## 0. 阅读路线与目录

| 读者 | 建议章节 | 关注点 |
| --- | --- | --- |
| 初级（1 年内） | 1.1~1.2、1.5~1.7、2.1~2.2、4.1~4.2、11 | 类成员怎么写、`private` 与 `#` 的区别、enum 怎么用 |
| 中级（1~3 年） | 1.3~1.8、2.3~2.5、3、4.3~4.6、5、6 | 参数属性、访问器、`useDefineForClassFields`、enum/namespace 的产物 |
| 高级（3 年+） | 2.4、3.2~3.5、4.5、6.2、7、8、10 | 字段初始化语义、`erasableSyntaxOnly`、装饰器元数据与求值顺序 |
| 选型/架构 | 7.4~7.5、9、10，重点看每节「边界/代价」 | 两种装饰器的迁移成本、class vs 组合、包体积与 tree-shaking |

目录：

1. 类的类型面：成员、构造器、继承与静态块
2. 可见性：编译期的 `private` 与运行时的 `#`
3. 类字段初始化语义：`[[Define]]` 与 `[[Set]]` 的分水岭
4. `enum`：唯一「类型与值同名」的语法
5. `namespace`：IIFE 时代的遗留物
6. 类型擦除全景：哪些语法会留下代码
7. 装饰器两条路线：legacy 与标准 ES decorators
8. 装饰器原理：运行时函数、元数据与求值时机
9. 设计取舍：class、继承、私有与拦截
10. 边界与代价：包体积、旧代码与虚假安全感
11. 高频追问集

---

## 1. 类的类型面：成员、构造器、继承与静态块

**结论**：TypeScript 的 `class` 是「JS class + 一层编译期契约」。成员类型、`implements`、`abstract`、`override`、`readonly` 全部在类型层，编译后不产生任何检查；只有字段、方法、访问器、静态块这些 JS 本身就有的东西会进入运行时。**参数属性是例外**——它是 TS 专有语法，会发射赋值语句。

### 1.1 成员类型与构造器签名

```ts
// tsconfig: strict: true, target: ES2022
class User {
  id: string;
  email?: string;                 // 可选成员
  readonly createdAt: Date;       // 只读成员
  static count = 0;               // 静态成员
  #token: string;                 // ES2022 真私有（见第 2 节）

  constructor(id: string, token: string) {
    this.id = id;
    this.#token = token;
    this.createdAt = new Date();
    User.count++;
  }
}
```

类型层有两套「构造器签名」，面试常混：

| 写法 | 含义 | 典型用途 |
| --- | --- | --- |
| `typeof User` | 类的**静态侧**类型：构造签名 + 静态成员 | 传类本身、读静态属性 |
| `new (...args: any[]) => User` | 只保留构造签名 | 工厂、依赖注入 token |
| `abstract new (...args: any[]) => User` | 抽象构造签名，允许传抽象类 | 抽象工厂、基类注册表 |
| `InstanceType<typeof User>` | 实例侧类型 | 从类反推实例类型 |

`private` / `protected constructor` 是**构造器可见性**，不属于构造器签名类型：它不改变实例侧类型，但会让 `typeof User` 不能赋给公开的 `new (...) => T`，常用于单例与强制工厂。

```ts
abstract class Base { abstract kind: string; }
type Ctor<T> = abstract new (...args: any[]) => T;

function create<T>(ctor: Ctor<T>, ...args: any[]): T {
  // 抽象构造签名不能直接 new，需要断言成具体构造签名
  return new (ctor as new (...args: any[]) => T)(...args);
}
```

**边界**：`typeof User` 包含静态成员，所以「只想要构造器」的函数参数应写 `new (...) => T`；`InstanceType` 只对「有构造签名」的类型有效，对接口无效。

### 1.2 `implements` vs `extends`

**结论**：`implements` 是**纯编译期契约**，不建立任何运行时链接，不继承实现，也不影响 `instanceof`；`extends` 同时建立**实例原型链**和**构造器静态链**，是真正的运行时继承。

```ts
interface Serializable { toJSON(): unknown; }

class Base {
  constructor(public id: string) {}
  describe() { return `#${this.id}`; }
}

class User extends Base implements Serializable {
  constructor(id: string, public email: string) {
    super(id);
  }
  toJSON() { return { id: this.id, email: this.email }; }
}

const u = new User('u1', 'a@b.c');
u instanceof Base;                 // true —— extends 接了原型链
u instanceof User;                 // true
const s: Serializable = u;         // OK —— implements 只是结构检查
```

| 维度 | `implements` | `extends` |
| --- | --- | --- |
| 运行时产物 | 无 | 原型链 + 静态链 |
| 继承实现 | 否，必须自己实现每个成员 | 是，可 `super` 复用 |
| 数量 | 可 implements 多个接口 | 只能 extends 一个类 |
| `instanceof` | 不影响 | 影响 |
| 检查方式 | 结构化（见 [类型系统基础](type-system-foundations.md)） | 声明式，且受私有/保护成员的同源约束 |
| 抽象成员 | 必须实现 | 可继续声明为 abstract |

**边界**：`implements` 检查的是**实例侧**，不检查构造器；接口里有 `private`/`protected` 成员时，别的类无法靠结构兼容「实现」它（同源规则，见 2.5）。`implements` 也不会把接口的 JSDoc 或默认值带进来。

### 1.3 `abstract`

**结论**：`abstract` 是编译期约束——抽象类不能 `new`，抽象成员必须在具体子类实现。**运行时没有任何检查**：抽象类就是普通 class，`as any` 之后照样能实例化，抽象方法只是「原型上不存在的属性」。

```ts
abstract class Shape {
  abstract area(): number;
  describe() { return `area=${this.area()}`; }
}

class Circle extends Shape {
  constructor(private r: number) { super(); }
  area() { return Math.PI * this.r ** 2; }
}

new Shape();                          // TS2511: Cannot create an instance of an abstract class
new (Shape as any)().describe();      // 编译通过，运行时 TypeError: this.area is not a function
```

**边界**：抽象类无法阻止反射式实例化，也不能当作「接口」跨包发布而不带实现（它会发射真实 class）。只需要契约、不需要共享实现时，用 `interface` 更轻。

### 1.4 `override` 与 `noImplicitOverride`

**结论**：`override`（TS 4.3）显式标记「这是在覆盖基类成员」，编译器会校验基类确实存在同名成员；开启 `noImplicitOverride` 后，漏写 `override` 直接报错。它**不是** `strict` 家族成员，需要单独打开。

```ts
class Animal {
  speak(): string { return '...'; }
  get name(): string { return 'animal'; }
}

class Dog extends Animal {
  override speak(): string { return 'woof'; }
  override get name(): string { return 'dog'; }
  // 若写成 override bark()，报 TS4113：基类没有 bark
}
```

**边界**：实现接口成员**不需要** `override`（接口不是基类）；`noImplicitOverride` 只约束「覆盖基类成员」这一种情况。它的价值在于基类改名/删成员时，子类会立刻报错，而不是悄悄变成新方法。

### 1.5 `readonly` 字段

**结论**：`readonly` 只禁止**重新绑定**，不提供深不可变。它允许在声明处或构造器内赋值，编译后完全消失。

```ts
class Config {
  readonly endpoints: readonly string[] = ['/a'];
  constructor(readonly baseUrl: string) {}

  mutate() {
    // this.baseUrl = 'https://x';        // TS2540: 只读属性
    // this.endpoints.push('/b');          // TS2339: readonly string[] 没有 push
    (this.endpoints as string[]).push('/b'); // 绕过：运行时就是普通数组
  }
}
```

**边界**：`readonly` 是类型层修饰，运行时可写；`Object.freeze` 是运行时浅冻结（见 [对象属性与深浅拷贝](../javascript/objects-properties-and-copy.md)）。要真正不可变，靠 `as const`、`Object.freeze` 或不可变数据结构，而不是 `readonly`。

### 1.6 参数属性

**结论**：`constructor(private readonly x: number)` 是 TS 专有语法糖：声明一个成员 + 在构造器里赋值。它**有运行时产物**（构造器体内的 `this.x = x`，以及可能的字段声明），因此被 `erasableSyntaxOnly` 和 Node 的 strip-types 模式禁用。

```ts
// tsconfig: target ES2022, useDefineForClassFields: true
class User {
  constructor(
    public readonly id: string,
    private name: string,
    protected age?: number,
  ) {}
}
```

编译产物（TS 5.8，`target: es2022`，实测）：

```js
class User {
  id;
  name;
  age;
  constructor(id, name, age) {
    this.id = id;
    this.name = name;
    this.age = age;
  }
}
```

`useDefineForClassFields: true` 时，参数属性会**同时**发射字段声明和构造器赋值：字段声明让属性在字段初始化阶段就以 `undefined` 存在，赋值在构造器体里才发生。`useDefineForClassFields: false` 时只发射赋值语句：

```js
class User {
  constructor(id, name, age) {
    this.id = id;
    this.name = name;
    this.age = age;
  }
}
```

四个高频坑：

| 坑 | 说明 |
| --- | --- |
| 发射形态随字段语义变化 | define 语义下是「字段声明 + 构造器赋值」，assignment 语义下只有赋值；两种产物在 `in`/展开/`Object.keys` 上行为不同 |
| 字段初始化器读不到 | 构造器赋值晚于字段初始化；直接写 `this.x` 会被 TS2729（used before initialization）拦住，但通过方法调用可以绕过（见 3.5） |
| 不能解构 | `constructor({ id }: { id: string })` 不能加 `public/private` |
| 不能与 `declare` 组合 | 参数属性本身就是声明 + 赋值，没有「只声明不发射」的形态 |
| 破坏可擦除性 | `erasableSyntaxOnly`、Node `--experimental-strip-types` 都不接受 |

**追问：参数属性和显式声明 + 赋值有区别吗？** 类型上几乎等价；差异在发射形态（参数属性是构造器赋值）与工具链兼容性。库代码要兼容 Node 直接跑 TS 时，应显式声明字段并在构造器赋值。

### 1.7 访问器 getter / setter

**结论**：访问器编译到原型上（`Object.defineProperty` 或 class 访问器语法），是**运行时真实存在的属性描述符**；TS 4.3 起允许 getter 与 setter 使用不同的写类型（getter 类型必须可赋给 setter 类型）。

```ts
class Temperature {
  #celsius = 0;

  get celsius(): number { return this.#celsius; }
  set celsius(v: number) {
    if (v < -273.15) throw new RangeError('below absolute zero');
    this.#celsius = v;
  }

  get fahrenheit(): number { return this.#celsius * 9 / 5 + 32; }
  set fahrenheit(v: number) { this.celsius = (v - 32) * 5 / 9; }
}
```

只有 getter 时属性自动只读；`useDefineForClassFields: true` 下，**派生类同名字段会覆盖基类访问器**（第 3 节详述）。访问器与 `#` 字段组合是「受控写入」的标准写法；只想做只读视图时用 `get`，不要用 `readonly` 字段冒充。

### 1.8 静态成员与 static block

**结论**：静态成员挂在**构造器对象**上，通过 `extends` 的静态链继承；`static {}`（ES2022）在类定义时执行一次，`this` 是类本身，可访问 `#private static`，可写 `try/catch`。

```ts
class Registry {
  static readonly map = new Map<string, Registry>();
  static #count = 0;
  static {
    // 静态块按声明顺序与静态字段交错执行
    try {
      Registry.#count = 0;
    } catch {
      // 初始化失败可在这里兜底，而不是让整个模块加载失败
    }
  }
  static get count() { return Registry.#count; }
}

class SubRegistry extends Registry {}
SubRegistry.map === Registry.map;  // true —— 静态成员沿静态链继承
```

**边界**：静态成员不能引用类的类型参数（静态侧没有 `T`）；静态块里 `this` 指向类，但**不要**用 `this` 做可被继承改写的初始化——子类定义时会再次执行父类静态块吗？不会，静态块只在**声明该块的类**定义时执行一次。

### 1.9 类初始化顺序

**结论**：类定义阶段先执行静态字段/静态块（按源码顺序交错），再进入实例化；实例化阶段是 `super()` → 基类实例字段 → 基类构造器体 → 派生类实例字段 → 派生类构造器体。**派生类字段在 `super()` 返回之后才初始化**，这正是「基类构造器调用被子类覆盖的方法会读到未初始化字段」的根源。

```ts
// tsconfig: target ES2022, useDefineForClassFields: true
const log: string[] = [];
class Base {
  static tag = log.push('Base.static');
  static { log.push('Base.staticBlock'); }
  baseField = log.push('Base.field');
  constructor() { log.push('Base.ctor'); }
}
class Derived extends Base {
  static tag2 = log.push('Derived.static');
  derivedField = log.push('Derived.field');
  constructor() { super(); log.push('Derived.ctor'); }
}

new Derived();
log; // ['Base.static','Base.staticBlock','Derived.static','Base.field','Base.ctor','Derived.field','Derived.ctor']
```

```mermaid
flowchart TD
    A["定义 Base 类"] --> B["Base 静态字段（按声明顺序）"]
    B --> C["Base static block"]
    C --> D["定义 Derived 类：先求值 extends 表达式"]
    D --> E["Derived 静态字段 / static block"]
    E --> F["new Derived()"]
    F --> G["Derived 构造器执行 super()"]
    G --> H["Base 实例字段按声明顺序初始化"]
    H --> I["Base 构造器体（含参数属性赋值）"]
    I --> J["Derived 实例字段按声明顺序初始化"]
    J --> K["Derived 构造器体 super() 之后的语句"]
```

**经典坑**：

```ts
class Base {
  constructor() { this.init(); }   // 基类构造器调用可覆盖方法
  init() {}
}
class Derived extends Base {
  data = 'loaded';
  override init() { console.log(this.data); } // undefined —— 字段还没初始化
}
new Derived(); // 输出 undefined，不是 'loaded'
```

**实践**：构造器只做「赋值 + 不依赖子类状态的初始化」；需要子类参与的逻辑放到显式 `init()` 或工厂函数里。React 类组件的 `componentDidMount`、NestJS 的 `onModuleInit` 都是这个思路的产物。

---

## 2. 可见性：编译期的 `private` 与运行时的 `#`

**结论**：`public`/`protected`/`private` 是**纯类型层**修饰，编译后全部消失，运行时就是普通属性；`#field`（ES2022）是**语言级真私有**，靠内部槽与 brand check 实现，外部访问是语法错误或 TypeError。

### 2.1 三种修饰符都是编译期的

```ts
class Account {
  public owner: string;
  protected balance: number;
  private pin: string;

  constructor(owner: string) {
    this.owner = owner;
    this.balance = 0;
    this.pin = '0000';
  }
}
```

编译后：

```js
class Account {
  constructor(owner) {
    this.owner = owner;
    this.balance = 0;
    this.pin = '0000';
  }
}
```

`balance` 和 `pin` 与 `owner` 一样是**自有可枚举属性**：`Object.keys` 能看到，`JSON.stringify` 会序列化，`{ ...account }` 会复制。`private` 只是「编译器不让你在类外写 `account.pin`」。

### 2.2 `#field`：运行时真私有

```ts
class Account {
  #pin = '0000';
  #balance = 0;

  verify(pin: string) { return pin === this.#pin; }
  get balance() { return this.#balance; }

  static isAccount(x: unknown): boolean {
    return #balance in (x as object);   // brand check（ES2022）
  }
}

const a = new Account();
a.verify('0000');            // true
Account.isAccount(a);        // true
Account.isAccount({});       // false
// a.#pin;                   // SyntaxError：类外访问私有名称
// (a as any).#pin;          // 仍然 SyntaxError —— 类型断言救不了语法
```

关键差异：

| 维度 | `private x` | `#x` |
| --- | --- | --- |
| 是否存在运行时 | 否，普通属性 | 是，私有槽 |
| 外部访问 | 编译报错，运行时可行 | 语法错误（类外）/ TypeError（brand 不符） |
| `as any` 绕过 | **可以** | 不可以（语法层拒绝） |
| 反射可见性 | `Object.keys`/`JSON`/展开都可见 | 不可见，也不可枚举 |
| 继承 | 子类可通过 `as any` 碰 | 子类不能访问基类 `#x`；同名 `#x` 是不同槽 |
| 序列化 | 会被 `JSON.stringify` 带出 | 默认丢失，需显式 `toJSON` |

### 2.3 `private` 的虚假安全感

```ts
class Wallet {
  private secret = 's3cr3t';
}

const w = new Wallet();
(w as any).secret;             // 's3cr3t' —— 编译期私有，运行时裸奔
Object.keys(w);                // ['secret']
JSON.stringify(w);             // '{"secret":"s3cr3t"}'
```

**结论**：`private` 挡的是「手滑」，不是「恶意」。需要防止序列化泄露、防止外部篡改、或需要可靠的实例身份判断时，用 `#`。但 `#` 也不是万能：见 2.4 的反射/序列化/代理边界。

### 2.4 `#` 在继承、反射、序列化中的行为

```ts
class Base {
  #secret = 1;
  reveal() { return this.#secret; }
}
class Derived extends Base {
  #secret = 2;                       // 合法：与基类槽位不同
  peek() { return this.#secret; }
}

const d = new Derived();
d.reveal();                          // 1 —— 基类方法读基类槽位
d.peek();                            // 2 —— 派生类方法读派生类槽位
d instanceof Base;                   // true
```

三个边界必须知道：

1. **反射不可见**：`Object.keys`、`Object.getOwnPropertyNames`、`Reflect.ownKeys` 都拿不到 `#x`；它不是字符串键属性，也不是 Symbol 键属性。DevTools 能显示，但那是调试器特权。
2. **序列化丢失**：`JSON.stringify(instance)` 只序列化自有可枚举字符串键，`#x` 全部丢失；`structuredClone(instance)` 会丢原型、丢私有槽，得到一个普通对象。
3. **Proxy 会破坏 brand**：

```ts
class Counter {
  #n = 0;
  inc() { this.#n++; return this.#n; }
}
const p = new Proxy(new Counter(), {});
p.inc(); // TypeError: Cannot read private member #n from an object whose class did not declare it
```

因为方法里的 `this` 是 Proxy，而 Proxy 没有 `#n` 的品牌槽。Vue 3 的 `reactive(classInstance)` 也会遇到同类问题，常见做法是把方法 `bind` 到原始实例，或在 `get` trap 里对函数做绑定。

**追问：`#x in obj` 能替代 `instanceof` 吗？** 它是更可靠的 brand check——`Object.create(C.prototype)` 能骗过 `instanceof`，但骗不过 `#x in obj`。代价是只能判断「这个类（或声明该私有名的类）构造过」，不能表达接口层面的类型。

### 2.5 `protected` 的结构类型兼容

**结论**：带 `private`/`protected` 成员的类，**不再纯结构化**——两个类型要兼容，成员必须来自**同一声明**（或存在继承关系）。这让 `protected` 比 `public` 更「名义化」。

```ts
class A { protected x = 1; }
class B { protected x = 1; }
let a: A = new B();   // TS2322：B 的 protected x 与 A 的不同源

class C { x = 1; }
class D { x = 1; }
let c: C = new D();   // OK：public 成员走结构兼容
```

| 成员可见性 | 结构兼容规则 |
| --- | --- |
| `public` | 纯结构：形状一致即可 |
| `protected` | 必须同源（同一基类声明）或存在继承关系 |
| `private` | 必须同源，且子类也不能互相赋值 |
| `#private` | 类型系统完全不暴露，无法用于兼容判断 |

**边界**：`protected` 常用于「模板方法」基类；一旦把它放进公开 API 的类型里，消费者就无法用结构相同的类替换它，等于把 API 锁死在你的类层次上。跨包发布时优先用 `interface` + `public` 成员。

---

## 3. 类字段初始化语义：`[[Define]]` 与 `[[Set]]` 的分水岭

**结论**：`useDefineForClassFields`（TS 3.7 引入）决定字段初始化是走 `Object.defineProperty`（`[[Define]]`，ES2022 标准语义）还是普通赋值（`[[Set]]`，TS 早期语义）。`target ≥ ES2022` 时默认为 `true`；TS 6.0/7.0 的浮动 target 让**新项目默认就是 define 语义**，老项目升级时最容易在这里炸。

### 3.1 两种语义的差别

```ts
// tsconfig: target ES2022 → useDefineForClassFields 默认 true
class Point {
  x = 0;
  y: number;   // 注意：声明但未初始化
}
```

define 语义下等价于：

```js
class Point {
  x = 0;
  y;           // 仍然会定义一个值为 undefined 的自有属性
}
```

而 assignment 语义（`useDefineForClassFields: false`）等价于：

```js
class Point {
  constructor() {
    this.x = 0;
    // y 完全不出现
  }
}
```

两个可观察差异：

| 差异 | define（true） | assignment（false） |
| --- | --- | --- |
| 描述符 | 自有、可枚举、可写、可配置 | 走 `[[Set]]`，可能触发原型 setter |
| 未初始化字段 | 定义为 `undefined` 的自有属性 | 不创建属性 |
| `'y' in p` | `true` | `false` |
| `{ ...p }` / `Object.keys` | 含 `y` | 不含 `y` |
| 基类 setter | **被覆盖，不触发** | 触发 |

### 3.2 派生类字段覆盖基类 setter 的坑

这是升级时最常见的线上事故。注意：**同一声明层次里「基类访问器 + 派生类字段」会被 TypeScript 直接拦住**（TS2610：`'data' is defined as an accessor in class 'Base', but is overridden here in 'Derived' as an instance property`）。真正危险的是编译器看不见的访问器——由运行时补丁、mixin 或无类型 JS 库装在原型上的 setter：

```ts
// tsconfig: target ES2022, useDefineForClassFields: true
class Base {}
Object.defineProperty(Base.prototype, 'data', {
  set(v: string) { console.log('base setter:', v); },
  configurable: true,
});

class Derived extends Base {
  data = 'x';   // Base 的类型上没有 data，编译器无法拦截
}

new Derived();
// define 语义（默认）：无输出，实例上直接定义 data 自有属性
// assignment 语义（false）：输出 'base setter: x'，且不创建自有属性
```

**机制**：define 语义直接 `CreateDataPropertyOrThrow(this, "data", "x")`，绕开原型链上的 `[[Set]]`；assignment 语义执行 `this.data = 'x'`，按 `OrdinarySetWithOwnDescriptor` 找到原型 setter 并调用（规则见 [原型链与继承演进](../javascript/prototype-chain-and-inheritance.md) 2.2）。

**实测差异**：

| 语义 | 输出 | `Object.hasOwn(instance, 'data')` |
| --- | --- | --- |
| `useDefineForClassFields: true` | 无 | `true`（自有数据属性） |
| `useDefineForClassFields: false` | `base setter: x` | `false`（写入被 setter 接管） |

**修复**：把初始化挪进构造器体（`constructor() { this.data = 'x'; }`），或显式设 `useDefineForClassFields: false`。前者更符合标准语义，后者只是兼容旧行为。

### 3.3 `declare` 字段

**结论**：`declare` 告诉编译器「这个成员运行时已经存在，只做类型声明，不发射任何代码」。它主要用于**派生类收窄字段类型**，以及 **define 语义下避免重复定义**。

```ts
interface Animal { animalStuff: unknown; }
interface Dog extends Animal { dogStuff: unknown; }

class AnimalHouse {
  resident: Animal;
  constructor(animal: Animal) { this.resident = animal; }
}
class DogHouse extends AnimalHouse {
  declare resident: Dog;   // 只收窄类型，不发射、不覆盖基类赋值
  constructor(dog: Dog) { super(dog); }
}
```

对比：

| 写法 | 发射（define / assignment） | define 语义下的效果 |
| --- | --- | --- |
| `resident: Dog;` | `resident;` / 不发射 | 在实例上定义 `resident = undefined`，**覆盖**基类构造器赋的值 |
| `declare resident: Dog;` | 不发射 / 不发射 | 保留基类赋的值，仅类型收窄 |
| `resident!: Dog;` | `resident;` / 不发射 | 同第一行；`!` 只影响检查，不改变发射 |

**边界**：`declare` 字段不能有初始化器；它假设运行时真的存在该属性，写错了编译器不会救你。

### 3.4 `strictPropertyInitialization` 与 `!`

**结论**：`strictPropertyInitialization`（`strict` 家族成员，依赖 `strictNullChecks`）要求「非可选、非 `declare`、非 `!`」的字段必须在声明处或构造器内初始化。`!`（definite assignment assertion）是**向编译器承诺**，不产生运行时检查。

```ts
class UserService {
  name: string;                 // TS2564: 没有初始化，也没有在构造器赋值
  private client!: HttpClient;  // 承诺由框架注入
}
```

修正后不再报错：`name` 在构造器内赋值，`client` 用 `!` 承诺由框架注入。

```ts
class UserService {
  name: string;
  private client!: HttpClient;

  constructor(name: string) {
    this.name = name;
  }
}
```

**边界**：编译器只做「构造器内是否赋值」的保守分析，不做跨方法分析：

```ts
class Lazy {
  value!: string;
  init() { this.value = 'x'; }   // 编译器不认为这算初始化
}
new Lazy().value.toUpperCase();  // 运行时 TypeError: Cannot read properties of undefined
```

`!` 的代价就是把这类错误从编译期推迟到运行期。框架注入场景可以用 `declare` + `!`？不行，`declare` 已经表示「运行时存在」，两者语义重叠但 `declare` 更明确。

### 3.5 参数属性的赋值时机

`useDefineForClassFields: true` 时，参数属性会发射为「字段声明 + 构造器体赋值」，字段初始化阶段早于赋值：

```ts
// tsconfig: target ES2022, useDefineForClassFields: true
class QuarterlyReport {
  title = this.build();
  constructor(private prefix: string) {}
  build() { return this.prefix + 'report'; }   // 字段初始化时 prefix 还是 undefined
}
new QuarterlyReport('Q3-').title; // 'undefinedreport'（TS 5.8 实测）
```

编译产物（实测）：

```js
class QuarterlyReport {
  prefix;
  title = this.build();
  constructor(prefix) {
    this.prefix = prefix;   // 晚于 title 的初始化
  }
  build() { return this.prefix + 'report'; }
}
```

如果直接在字段初始化器里写 `this.prefix`，编译器会报 TS2729（Property 'prefix' is used before its initialization）；但通过 `this.build()` 这类间接调用，编译器不做跨方法分析，错误就漏到运行时。

**实践**：不要在字段初始化器里引用参数属性或其他构造器体才赋值的成员。要么显式声明字段并在构造器里按顺序赋值，要么把依赖参数属性的初始化放进构造器体。同理，参数属性在 `useDefineForClassFields: false` 下只有赋值语句，不会创建「未初始化即存在」的自有属性——这也是两种字段语义在 `in`/展开/`Object.keys` 上的差异来源。

### 3.6 与 Babel / SWC / esbuild 的差异

| 工具 | 字段语义 | 注意事项 |
| --- | --- | --- |
| `tsc` | 按 `useDefineForClassFields` 与 target 决定 | 6.0/7.0 默认 target 高，默认 define |
| esbuild | 读 tsconfig 的 `useDefineForClassFields` | 与 tsc 对齐较好 |
| SWC | 读 tsconfig，也支持 `jsc.parser.decorators` | legacy 装饰器 + 字段组合需确认版本行为 |
| Babel | `@babel/plugin-transform-class-properties` 有 spec/loose 两套 | loose 模式历史上是赋值语义，与 tsc 默认不一致 |

**结论**：同一个类，在不同工具链下可能生成不同的字段语义，尤其是「legacy 装饰器 + class fields」组合——legacy 装饰器的属性装饰器只能观察声明、不能改初始化器，而字段语义又决定初始化走 define 还是 set，两者叠加时最容易出现「本地 tsc 正常、Babel 构建后 setter 不触发」的问题。统一做法：显式写 `useDefineForClassFields`，并让所有工具读同一份 tsconfig。工具链细节见 [tsconfig、构建与类型性能](tsconfig-build-and-type-performance.md)。

---

## 4. `enum`：唯一「类型与值同名」的语法

**结论**：`enum` 是 TypeScript 里少数**同时存在于类型空间和值空间**的声明。非 `const` 的 enum 会发射一个真实对象；数字枚举还有反向映射，使产物体积翻倍。它是「类型擦除」叙事里最大的例外，也是团队规范里最常被禁用的一项。

### 4.1 数字枚举与反向映射

```ts
enum Direction { Up, Down, Left, Right }

Direction.Up;        // 0
Direction[0];        // 'Up' —— 反向映射
Object.keys(Direction);
// ['0','1','2','3','Up','Down','Left','Right']
```

编译产物：

```js
var Direction;
(function (Direction) {
    Direction[Direction["Up"] = 0] = "Up";
    Direction[Direction["Down"] = 1] = "Down";
    Direction[Direction["Left"] = 2] = "Left";
    Direction[Direction["Right"] = 3] = "Right";
})(Direction || (Direction = {}));
```

一个 4 成员的数字枚举在运行时是 **8 个属性**的对象，且是一个 IIFE 的副作用。数字枚举的「合法值」在类型层是 `Direction`，但运行时任何 number 都能赋进去（`const d: Direction = 99` 在旧版本允许，TS 5.0 起对字面量有更严格检查，但仍不是完整校验）。

### 4.2 字符串枚举与异构枚举

```ts
enum Status { Active = 'ACTIVE', Disabled = 'DISABLED' }

Status.Active;        // 'ACTIVE'
Status['ACTIVE'];     // undefined —— 字符串枚举没有反向映射
Object.keys(Status);  // ['Active', 'Disabled']
```

异构枚举（数字 + 字符串混用）语法允许，但不推荐：

```ts
enum Mixed { No = 0, Yes = 'YES' }
```

**边界**：字符串枚举的成员必须显式初始化（不能像数字成员那样自动递增），异构枚举则让「能否反向映射」取决于成员类型，消费方很难写出统一逻辑。

### 4.3 `const enum`：内联与工具链限制

```ts
const enum LogLevel { Debug, Info, Error }

const level = LogLevel.Info;
```

编译产物：

```js
const level = 1 /* LogLevel.Info */;
```

默认情况下，`const enum` 不发射运行时对象，所有引用被**内联**成字面量；一旦跨文件信息不可用（`isolatedModules`、单文件转译），就退化为普通 enum。代价是：

| 限制 | 说明 |
| --- | --- |
| `isolatedModules` | 访问 **ambient** const enum 成员报 TS2748；**非 ambient** const enum 合法，但 `isolatedModules: true` 下 tsc 会把它发射成真实 enum 对象、引用处不再内联（实测产物为 IIFE + `E.A`）；`verbatimModuleSyntax` 隐含 `isolatedModules` |
| Babel / esbuild / SWC | 单文件转译器无法跨文件内联，按普通 enum 发射或直接报错（视工具与配置） |
| `preserveConstEnums` | 仍发射对象，但引用处尽量内联；用于兼容运行时反射 |
| API 稳定性 | 发布 `.d.ts` 后改值，消费方已内联的旧值不会更新，属于 breaking change |

**追问：`const enum` 真的更快吗？** 运行时没有对象查找，确实少一次属性访问；但差异通常在纳秒级，真正的收益是**没有运行时对象**、利于 tree-shaking。代价是工具链兼容性与跨包版本耦合，这也是很多团队直接禁用的原因。

### 4.4 环境枚举（ambient enum）

```ts
declare enum Env { Dev, Prod }
```

`declare enum` 不发射代码，假设运行时已有同名对象（比如由其他脚本注入）。在 `isolatedModules` 下访问 **ambient** const enum 成员会报 TS2748；普通 `declare enum` 可以访问，但值来自运行时，编译器无法内联。

### 4.5 `erasableSyntaxOnly`（TS 5.8）：为什么禁 enum

Node 23.6 / 22.18 起默认支持直接运行 `.ts`（type stripping），24.12 起稳定，但只能处理「可擦除」语法。TS 5.8 增加 `--erasableSyntaxOnly`，在编译期提前报出那些「Node 跑不了」的语法：

```jsonc
// tsconfig.json
{
  "compilerOptions": {
    "erasableSyntaxOnly": true,
    "verbatimModuleSyntax": true
  }
}
```

被禁用的清单：

| 语法 | 原因 |
| --- | --- |
| `enum`（含 `const enum`） | 需要生成对象/内联，不是纯擦除 |
| 有运行时代码的 `namespace` / `module` | 需要生成 IIFE |
| 参数属性 `constructor(public x: number)` | 需要生成赋值语句 |
| `import x = require(...)` / `export =` | 非 ECMAScript 模块语法，需要转换 |

注意：**装饰器不在清单里**——装饰器是 ECMAScript 提案语法，不是 TS 专有；但 Node 的 strip-types 同样不能执行它，仍需预编译或 `--experimental-transform-types`。`accessor` 关键字同理。类型擦除与运行时的完整边界见第 6 节。

### 4.6 tree-shaking 与包体积

- 普通 enum 是一个**整体对象**，打包器很难只保留用到的成员；即使只用一个成员，整个 IIFE 和双向映射都会进包。
- 数字枚举的反向映射让对象属性数翻倍；字符串枚举没有反向映射，体积小一半。
- `const enum` 在常规编译下没有运行时对象，但 `isolatedModules`/单文件转译下会退化为普通 enum，且受 4.3 的工具链限制。
- 装饰器元数据（第 8 节）会额外引入 `reflect-metadata` 与 `design:*` 元数据，体积远大于 enum。

### 4.7 团队禁用 enum 的替代方案

**方案 A：`as const` 对象 + 联合类型**（保留运行时枚举能力）

```ts
export const LogLevel = {
  Debug: 0,
  Info: 1,
  Error: 2,
} as const;

export type LogLevel = (typeof LogLevel)[keyof typeof LogLevel]; // 0 | 1 | 2
```

**方案 B：字符串联合 + 常量数组**（零运行时枚举对象）

```ts
export const STATUSES = ['active', 'disabled'] as const;
export type Status = (typeof STATUSES)[number]; // 'active' | 'disabled'
```

| 方案 | 运行时对象 | 反向映射 | tree-shaking | 类型收窄 | 适用 |
| --- | --- | --- | --- | --- | --- |
| 数字 enum | 有，双倍键 | 有 | 差 | 弱（number 可混入） | 遗留代码 |
| 字符串 enum | 有 | 无 | 一般 | 强 | 遗留代码 |
| `const enum` | 通常无（内联） | 无 | 好 | 强 | 同包内、工具链可控 |
| `as const` 对象 | 有（普通对象） | 手写 | 较好 | 强 | 需要遍历/反射的配置表 |
| 字符串联合 | 无 | 无 | 最好 | 强 | 纯类型、DTO、API 契约 |

**结论**：对外 API、跨包类型、需要 `erasableSyntaxOnly` 的项目，优先「字符串联合」或「`as const` 对象 + 联合」；enum 只适合「已有代码 + 工具链确定支持」的场景。

---

## 5. `namespace`：IIFE 时代的遗留物

**结论**：`namespace` 是 TS 早期为「没有 ES 模块时的模块化」设计的语法，编译成 IIFE。今天它的合理用途只剩两类：**`declare namespace` 描述全局/环境类型**，以及**极少数需要声明合并的场景**。新代码不应使用带运行时代码的 `namespace`。

### 5.1 运行时 IIFE 产物

```ts
namespace Validation {
  export function isEmail(s: string) { return /@/.test(s); }
  export const MAX = 254;
}
```

编译产物：

```js
var Validation;
(function (Validation) {
    function isEmail(s) { return /@/.test(s); }
    Validation.isEmail = isEmail;
    Validation.MAX = 254;
})(Validation || (Validation = {}));
```

嵌套 namespace 会生成嵌套 IIFE；`export` 的成员挂到外层对象上。它和 ES 模块的静态分析完全不兼容：打包器看到的是一个 IIFE 副作用，无法可靠 tree-shake。

### 5.2 `declare namespace`

```ts
// global.d.ts
declare namespace JSX {
  interface IntrinsicElements {
    div: { id?: string };
  }
}
```

`declare namespace` **不发射代码**，只描述运行时已存在的全局对象或类型命名空间。它仍是声明文件里的重要工具：`JSX` 命名空间、`NodeJS` 全局、老库的 `namespace` 类型都需要它。声明文件与发布细节见 [模块、声明与发布](modules-declarations-and-publishing.md)。

### 5.3 与 ES 模块的分工

| 需求 | 用什么 |
| --- | --- |
| 组织代码、跨文件复用 | ES 模块 `import`/`export` |
| 描述全局变量/环境类型 | `declare namespace` / `declare global` |
| 给已有全局对象加类型 | `declare namespace` + 接口合并 |
| 运行时命名空间对象 | 普通对象 + `as const`，不要 `namespace` |
| 类型与值同名合并 | `namespace` + `class`/`function` 合并（遗留模式） |

### 5.4 `module Foo {}` 在 TS 6/7 已禁用

TS 6.0 弃用、7.0 变为硬错误：`module Foo {}` 这种「用 `module` 关键字声明命名空间」的写法不再允许，必须写 `namespace Foo {}`。这是语法清理，不影响 `declare module 'x'`（模块声明）。

### 5.5 为什么新代码不推荐

1. **不是标准 JS**：需要转换，破坏 `erasableSyntaxOnly` 与 Node 直接运行 TS。
2. **tree-shaking 不友好**：IIFE 是整体副作用，成员无法按需删除。
3. **与模块系统重复**：ES 模块已经解决了作用域与依赖管理。
4. **类型与值耦合**：`namespace` 同时产生类型和值，容易让「类型层」与「运行时层」混在一起，违背类型擦除的心智模型。

**追问：`declare namespace` 也该禁吗？** 不该。它是纯声明、无产物，仍是描述全局类型的标准手段；要禁的是**带运行时代码的 `namespace`**。

---

## 6. 类型擦除全景：哪些语法会留下代码

**结论**：TS 的默认承诺是「类型不进入运行时」，但这条承诺有明确的例外清单。判断一个语法是否有运行时产物，看它是否**改变了 JS 的运行时结构**：类型注解、接口、泛型、断言、`satisfies` 都不改变；enum、namespace、参数属性、装饰器元数据会改变。

### 6.1 有产物 vs 纯编译期

| 语法 | 运行时产物 | 说明 |
| --- | --- | --- |
| 类型注解 `: T` | 无 | 整体擦除 |
| `interface` / `type` | 无 | 类型空间独有 |
| 泛型 `<T>` / 约束 / 默认值 | 无 | 实例化后擦除 |
| `as` / `satisfies` / `!` | 无 | 只影响检查 |
| `readonly` / `private` / `protected` / `public` | 无 | 修饰符擦除 |
| `abstract` / `implements` / `override` | 无 | 契约擦除 |
| `declare` 成员 | 无 | 明确不发射 |
| `import type` / `export type` | 无 | 整句删除 |
| 重载签名 | 无 | 只保留实现签名 |
| **`enum`（非 const/declare）** | **有** | IIFE 对象 + 反向映射 |
| **`const enum`** | 通常无对象；**内联改变调用点**，单文件转译/`isolatedModules` 下退化为普通 enum | 需要跨文件信息 |
| **`namespace`（有运行时代码）** | **有** | IIFE |
| **参数属性** | **有** | 构造器赋值 |
| **装饰器** | **有** | 装饰器函数调用 + 可能的元数据 |
| **`accessor` 自动访问器** | **有** | 编译器生成 get/set + 私有存储 |
| `import x = require()` / `export =` | **有**（CJS 互操作） | 非 ESM 语法 |

### 6.2 擦除的后果：运行时无法判断类型

```ts
interface User { id: string; role: 'admin' | 'user'; }

function isUser(x: unknown): x is User {
  return typeof x === 'object' && x !== null && 'id' in x && 'role' in x;
}
```

`x is User` 是**编译期契约**，函数体必须手写；编译器不会因为类型谓词就生成校验。同理：

```ts
function parse<T>(json: string): T {
  return JSON.parse(json) as T;   // 完全信任输入
}
```

`T` 在运行时不存在，`as T` 只是让编译器闭嘴。所有来自网络、存储、`postMessage`、环境变量的数据都必须在**边界**做运行时校验（zod、valibot、手写 guard），类型系统只能约束边界之内。完整方案见 [运行时边界与校验](runtime-boundary-and-validation.md)。

### 6.3 `import type` 与 `verbatimModuleSyntax`

```ts
import type { User } from './types.js';   // 整句删除，不产生 import
import { createUser } from './user.js';   // 值导入，保留
```

`verbatimModuleSyntax`（TS 5.0）要求「类型导入必须写 `import type`，值导入原样保留」，避免编译器做 import elision 时误删有副作用的模块。它与 `isolatedModules` 一起，是 Babel/esbuild/SWC 单文件转译的前提。细节见 [模块、声明与发布](modules-declarations-and-publishing.md)。

### 6.4 擦除与 Node 直接运行 TS

Node 22.6 引入 `--experimental-strip-types`，23.6 / 22.18 起默认开启，24.12 起稳定：它把类型注解替换为**等长空白**，不做类型检查，也不读 tsconfig。因此：

- 可运行：类型注解、interface、type、泛型、`as`、`satisfies`、`import type`。
- 不可运行（需 `--experimental-transform-types` 或预编译）：enum、namespace、参数属性、装饰器、`accessor`。
- `erasableSyntaxOnly` 的作用就是把「不可运行」提前到 `tsc --noEmit` 阶段报出来。

**结论**：Node 直接跑 TS 解决的是「启动」，不是「类型安全」；CI 仍要 `tsc --noEmit`。语言运行时视角见 [JavaScript 基础总结](../javascript/summary.md) 1.4。

---

## 7. 装饰器两条路线：legacy 与标准 ES decorators

**结论**：TypeScript 同时支持两套**不兼容**的装饰器：legacy（`experimentalDecorators`，2015 年草案，NestJS/Angular/TypeORM 依赖）与标准 ES decorators（TS 5.0 实现 TC39 提案，无需 flag）。二者签名、返回值语义、能否用于参数、能否发射元数据都不同，**同一编译单元只能选一种**。

### 7.1 legacy：`experimentalDecorators` + `emitDecoratorMetadata`

```jsonc
// tsconfig.json（NestJS / TypeORM 典型配置）
{
  "compilerOptions": {
    "target": "ES2022",
    "experimentalDecorators": true,
    "emitDecoratorMetadata": true,
    "useDefineForClassFields": false
  }
}
```

> `useDefineForClassFields: false` 不是语法要求，而是历史兼容：legacy 装饰器 + 属性装饰器的很多写法依赖赋值语义；新项目用 legacy 时是否关闭要按框架文档确认。

五类签名：

| 装饰器 | 参数 | 返回值 |
| --- | --- | --- |
| 类 | `(constructor: Function)` | 可返回新构造器替换类 |
| 方法 | `(target, propertyKey, descriptor)` | 可返回新 descriptor |
| 访问器 | 同方法 | 可返回新 descriptor；同一成员的 get/set 只能装饰第一个 |
| 属性 | `(target, propertyKey)` | **忽略**；拿不到初始化器 |
| 参数 | `(target, propertyKey, parameterIndex)` | **忽略**；只能观察 |

```ts
// tsconfig: experimentalDecorators: true, emitDecoratorMetadata: true
import 'reflect-metadata';

function Injectable(): ClassDecorator {
  return (target) => {
    Reflect.defineMetadata('injectable', true, target);
  };
}

function Inject(token: string): ParameterDecorator {
  return (target, key, index) => {
    // 构造器参数的 key 是 undefined，TS 5.0 起类型也收紧为 string | symbol | undefined
    const k = key ?? 'constructor';
    const params: unknown[] = Reflect.getOwnMetadata('inject:params', target, k) ?? [];
    params[index] = token;
    Reflect.defineMetadata('inject:params', params, target, k);
  };
}

@Injectable()
class UserService {
  constructor(@Inject('HTTP') private http: { get(url: string): Promise<unknown> }) {}
}
```

**执行顺序**（官方 Handbook 原文）：

1. 对每个**实例成员**：先参数装饰器，再方法/访问器/属性装饰器；
2. 对每个**静态成员**：先参数装饰器，再成员装饰器；
3. 构造器参数装饰器；
4. 类装饰器。

同一元素有多个装饰器时：**表达式自上而下求值，函数自下而上调用**。

```ts
function first() {
  console.log('first eval');
  return (_target: Function) => console.log('first call');
}
function second() {
  console.log('second eval');
  return (_target: Function) => console.log('second call');
}

@first()
@second()
class Demo {}
// first eval → second eval → second call → first call
```

**生态依赖**：NestJS 的 `@Controller`/`@Injectable`/`@Inject`、TypeORM 的 `@Entity`/`@Column`、InversifyJS 的 `@injectable` 都建立在「参数装饰器 + `design:paramtypes`」上，这也是它们迟迟不能切标准装饰器的根因（标准装饰器不能用于参数，也没有 `emitDecoratorMetadata`）。

### 7.2 标准 ES decorators（TS 5.0 实现的 TC39 提案）

```jsonc
// tsconfig.json：不要设置 experimentalDecorators
{
  "compilerOptions": {
    "target": "ES2022"
  }
}
```

标准装饰器的 `context`、`ClassMethodDecoratorContext` 等类型由 TS 默认 lib（`lib.decorators.d.ts`）提供，无需额外 `lib` 项；若要使用 `Symbol.metadata`（TS 5.2），需按所用版本确认是否需要 `esnext.decorators` lib（待核）。

支持的位置：类、方法、getter/setter、字段、`accessor` 自动访问器。**不支持参数装饰器**，也**不支持** `emitDecoratorMetadata`。

```ts
function logged<This, Args extends unknown[], R>(
  value: (this: This, ...args: Args) => R,
  context: ClassMethodDecoratorContext<This, (this: This, ...args: Args) => R>,
) {
  const name = String(context.name);
  return function (this: This, ...args: Args): R {
    console.log(`-> ${name}`, args);
    return value.apply(this, args);
  };
}

class Greeter {
  @logged
  greet(name: string) { return `hi ${name}`; }
}
```

`context` 对象：

| 字段 | 含义 |
| --- | --- |
| `kind` | `'class' \| 'method' \| 'getter' \| 'setter' \| 'field' \| 'accessor'` |
| `name` | 成员名（`#private` 为 `#x` 字符串） |
| `static` | 是否静态 |
| `private` | 是否 `#private` |
| `access` | `{ get, set, has }`，用于访问私有成员 |
| `addInitializer(fn)` | 注册初始化钩子 |
| `metadata`（TS 5.2） | 整个类共享的元数据对象，最终挂到 `Class[Symbol.metadata]` |

返回值语义按 `kind` 不同：

| kind | 返回值含义 |
| --- | --- |
| method / getter / setter | 返回新函数，**替换**原成员 |
| field | 返回初始化器函数 `(initialValue) => value` |
| accessor | 返回 `{ get?, set?, init? }` |
| class | 返回新类，**替换**原类 |

```ts
// 字段装饰器：把 undefined 变成默认值
function withDefault<T>(fallback: T) {
  return function (_value: undefined, _context: ClassFieldDecoratorContext) {
    return function (this: unknown, initial: T | undefined): T {
      return initial ?? fallback;
    };
  };
}

class Settings {
  @withDefault('production')
  env: string | undefined;
}
```

```ts
// 自动访问器：装饰器可以拦截 get/set，并拿到初始化钩子
function loggedAccessor<This, V>(
  target: ClassAccessorDecoratorTarget<This, V>,
  context: ClassAccessorDecoratorContext<This, V>,
): ClassAccessorDecoratorResult<This, V> {
  const name = String(context.name);
  return {
    get(this: This) {
      const v = target.get.call(this);
      console.log(`get ${name}`, v);
      return v;
    },
    set(this: This, v: V) {
      console.log(`set ${name}`, v);
      target.set.call(this, v);
    },
  };
}

class Point {
  @loggedAccessor accessor x: number;
  constructor(x: number) { this.x = x; }
}
```

`addInitializer` 的时机（TC39 提案原文）：

| 装饰器类型 | 执行时机 |
| --- | --- |
| 类装饰器 | 类完全定义、**静态字段赋值之后** |
| 静态方法/访问器 | 类定义期间，静态方法赋值后、**静态字段初始化前** |
| 静态字段/accessor | 类定义期间，该字段初始化**之后立即** |
| 实例方法/访问器 | 构造期间，**任何实例字段初始化之前** |
| 实例字段/accessor | 构造期间，该字段初始化**之后立即** |

这与 legacy 的「统一在类定义时调用、属性装饰器拿不到初始化器」形成鲜明对比，也是标准装饰器能做 `@bound`、`@withDefault` 这类「改变初始化行为」的基础。

**不能混用**：`experimentalDecorators: true` 会把整个项目切到 legacy 解析；此时写 `(value, context)` 签名的装饰器会报签名不匹配。反过来，legacy 装饰器在标准模式下同样报错。迁移必须整包切换。

### 7.3 装饰器求值顺序对比

legacy：

```mermaid
flowchart TD
    A["求值装饰器表达式（自上而下）"] --> B["实例成员：参数装饰器 → 方法/访问器/属性装饰器"]
    B --> C["静态成员：参数装饰器 → 成员装饰器"]
    C --> D["构造器参数装饰器"]
    D --> E["类装饰器"]
    E --> F["同一元素多个装饰器：调用自下而上"]
```

标准：

```mermaid
flowchart TD
    A["求值 @ 表达式（与计算属性名交错，自上而下）"] --> B["调用各元素装饰器（按源码顺序；同一元素自下而上）"]
    B --> C["应用替换：方法/访问器换函数，字段换初始化器，类换类"]
    C --> D["类定义完成：静态字段初始化"]
    D --> E["静态元素 addInitializer → 类装饰器 addInitializer"]
    E --> F["实例化：super() 之后"]
    F --> G["实例方法 addInitializer（字段初始化前）"]
    G --> H["实例字段逐个初始化，字段 addInitializer 紧随"]
    H --> I["构造器体"]
```

一个可观察差异：legacy 是「所有实例装饰器先于所有静态装饰器」，标准提案则**按源码顺序**交错处理静态与实例元素（TC39 README 明确指出这一点）。依赖执行顺序的副作用（注册表、日志）在迁移时会暴露。

### 7.4 编译配置与迁移成本

| 维度 | legacy | 标准 |
| --- | --- | --- |
| 开启方式 | `experimentalDecorators: true` | 不设该 flag |
| 元数据 | `emitDecoratorMetadata` + `reflect-metadata` | `context.metadata` / `Symbol.metadata`（TS 5.2） |
| 参数装饰器 | 支持 | **不支持** |
| 属性初始化器 | 拿不到 | 字段装饰器可返回初始化器 |
| `#private` 成员 | 不能装饰 | 可以装饰 |
| 编译产物 | `__decorate` / `__metadata` / `__param` | `__esDecorate` / `__runInitializers` |
| 类型检查 | 弱（`any` 多） | 强（`ClassMethodDecoratorContext` 等） |

迁移成本集中在三处：

1. **参数装饰器**：NestJS 的 `@Inject`、`@Body`、`@Param` 无法直接迁移，需要改成 token 注入、pipe 或函数式 API。
2. **元数据**：`design:paramtypes` 没有等价物，DI 容器要么显式注册 token，要么改用 `context.metadata` 手工记录。
3. **第三方库**：只要依赖链上有一个库用 legacy，整个项目就得保留 `experimentalDecorators`，无法局部混用。

### 7.5 生态现状（2026 年末，含不确定处）

| 框架/库 | 状态 | 依据与不确定处 |
| --- | --- | --- |
| NestJS | 仍用 legacy + `emitDecoratorMetadata` | v12 迁移指南主打 ESM、Standard Schema、可观测性，未提标准装饰器；有报道称「对齐 Stage 3 的大版本」原计划 2026-05，但截至 v12 未落地，需以官方 changelog 为准 |
| Angular | `@Component` 等仍是装饰器语法，但输入输出/DI 转向 `input()`/`output()`/`inject()` 函数式 API | Angular 官方迁移文档称 `inject()` 对标准装饰器兼容更好；是否仍需 `experimentalDecorators` 取决于版本与模板 tsconfig，未逐一核实 |
| TypeORM / InversifyJS | legacy + 元数据 | 依赖 `design:paramtypes`；部分新版本宣称支持标准装饰器，未逐一核实 |
| 新独立库 | 标准装饰器更合适 | 只要不需要参数装饰器/元数据，标准装饰器的类型安全与初始化能力更好 |
| TC39 提案本身 | 仓库头部标 **Stage 2.7**，FAQ 仍写 Stage 3 | 多家 2026 年报道称 2026-05 从 Stage 3 退回 2.7（元数据提案同步）；若属实则语法细节仍可能变，以 `tc39/proposal-decorators` README 与会议记录为准 |
| 引擎原生支持 | **无** | 没有 JS 引擎原生执行装饰器，必须经 tsc/Babel/SWC/esbuild 转译 |

**结论**：2026 年做技术选型，**新项目、无框架约束**可以选标准装饰器；**NestJS/TypeORM 项目**继续 legacy，不要为了「用新语法」去混写；**Angular** 跟随官方函数式 API 的迁移节奏，而不是自己切装饰器模式。

---

## 8. 装饰器原理：运行时函数、元数据与求值时机

**结论**：装饰器不是「注解」，而是**编译器在类定义处插入的函数调用**。类型系统只校验装饰器函数的签名；装饰器对类做的任何修改都发生在运行时，类型层面看到的仍是原类。

### 8.1 装饰器是运行时函数

```ts
function sealed(target: Function) {
  Object.seal(target);
  Object.seal(target.prototype);
}

@sealed
class Config {}
```

大致等价于：

```js
let Config = class Config {};
Config = sealed(Config) ?? Config;
```

`@sealed` 只是语法，`sealed` 是普通函数；它接收构造器，返回 `void` 或新构造器。编译器的职责是：求值表达式、按顺序调用、把返回值接回去。

### 8.2 `emitDecoratorMetadata` 的原理

打开 `emitDecoratorMetadata` 后，编译器会为**有装饰器的声明**额外发射 `design:type`、`design:paramtypes`、`design:returntype` 元数据：

```ts
// tsconfig: experimentalDecorators: true, emitDecoratorMetadata: true
import 'reflect-metadata';

class HttpClient {}
@Injectable()
class UserService {
  constructor(private http: HttpClient) {}
}
```

产物（简化）：

```js
__decorate([
    Injectable(),
    __metadata("design:paramtypes", [HttpClient])
], UserService);
```

`__metadata` 是 tslib/tsc 的 helper，内部调用 `Reflect.metadata(key, value)`；`Reflect.metadata` 来自 `reflect-metadata` polyfill，必须在**任何被装饰类加载之前** import 一次。

类型到运行时构造器的映射：

| TS 类型 | `design:type` |
| --- | --- |
| `string` / `number` / `boolean` | `String` / `Number` / `Boolean` |
| 类 `HttpClient` | `HttpClient` 构造器 |
| 数组 `T[]` | `Array` |
| 函数类型 | `Function` |
| `interface`、`type`、联合、泛型、对象字面量 | `Object` |

这张表就是 DI 容器的工作基础：`design:paramtypes` 给出构造器参数对应的**类构造器**，容器据此递归解析依赖。也解释了为什么 NestJS 代码里**不能用 `import type` 导入被注入的类**——类型被擦除后，元数据只能写成 `Object`，容器就找不到 token。

**循环依赖**：如果 `A` 的元数据引用 `B`，而 `B` 又引用 `A`，模块求值时其中一个构造器还是 `undefined`，元数据里就是 `undefined`。NestJS 的 `forwardRef(() => B)` 就是把这个引用推迟到运行时再求值。

### 8.3 求值时机

装饰器在**类定义时**执行，即模块求值阶段，而不是实例化时：

```ts
function tag(name: string) {
  console.log('decorate', name);
  return (target: Function) => console.log('apply', name);
}

@tag('A')
class A {}
@tag('B')
class B {}

new A(); new B(); // 输出顺序在两次 new 之前就已确定
```

推论：

- 装饰器的副作用发生在 **import 时**，会阻止 tree-shaking（打包器不能确定删除是否安全）。
- 装饰器执行顺序依赖模块导入顺序；循环导入会让「被依赖类的装饰器」晚于「使用它的装饰器」执行。
- 装饰器里抛错会导致**整个模块加载失败**，而不是某个实例构造失败。

### 8.4 装饰器不能改变类型

```ts
function tagged<T extends new (...args: any[]) => any>(
  value: T,
  _context: ClassDecoratorContext<T>,
) {
  return class extends value {
    readonly __tag = 'tagged';
  };
}

@tagged
class Service {}
new Service().__tag; // TS2339：类型上不存在 __tag
```

运行时实例确实有 `__tag`，但类型系统仍按 `Service` 的声明检查。legacy 的 `ClassDecorator` 返回类型是 `void | Function`，同样不改变类型。**装饰器可以改变运行时形状，但不能改变类型形状**；需要类型层面的变化，得靠声明合并、接口或显式泛型。

### 8.5 编译产物与 helper

| 模式 | helper | 说明 |
| --- | --- | --- |
| legacy | `__decorate`、`__param`、`__metadata` | 可用 `importHelpers: true` 从 tslib 引入 |
| 标准 | `__esDecorate`、`__runInitializers` | TS 5.0+ 生成，逻辑更复杂 |

**边界**：`emitDecoratorMetadata` 只能与 legacy 一起用——未开 `experimentalDecorators` 时单独配置会报 **TS5052**（`Option 'emitDecoratorMetadata' cannot be specified without specifying option 'experimentalDecorators'`），不会静默生效；即使配置通过，标准装饰器也不会生成 `design:*` 元数据。TS 5.0 起，legacy 的构造器参数装饰器 `key` 类型收紧为 `string | symbol | undefined`，老代码可能需要改签名。

---

## 9. 设计取舍：class、继承、私有与拦截

**结论**：class 不是「更高级的写法」，而是「需要原型共享、实例身份、继承或框架约定」时的工具。多数业务对象用「普通对象 + 函数」更轻；需要跨切面能力时，装饰器、高阶函数、Proxy 各有适用边界。

### 9.1 class vs 函数/闭包/对象

| 维度 | class | 工厂函数 + 闭包 | 普通对象 + 函数 |
| --- | --- | --- | --- |
| 方法存储 | 原型共享，每实例一份引用 | 每实例一份闭包（除非提到外部） | 共享函数 |
| 私有性 | `#` 真私有 / `private` 编译期 | 闭包真私有 | 无 |
| `instanceof` | 支持 | 不支持（除非手写） | 不支持 |
| 继承 | 原生 | 组合/混入 | 组合 |
| tree-shaking | 类名/方法名可能被保留 | 较好 | 最好 |
| 适合 | 有身份、有状态机、框架要求类 | 单例、模块、需要真正封装 | DTO、配置、纯数据 |

```ts
// 闭包私有：外部完全拿不到，连类方法也拿不到（除非导出访问器）
function createCounter() {
  let n = 0;
  return {
    inc: () => ++n,
    get value() { return n; },
  };
}
```

### 9.2 继承 vs 组合

| 维度 | 继承 | 组合 |
| --- | --- | --- |
| 复用方式 | 沿原型链复用实现 | 持有对象并委托 |
| 耦合 | 子类依赖基类实现细节 | 只依赖接口 |
| 变化影响 | 基类改动波及所有子类 | 局部替换 |
| 典型问题 | 深层继承、菱形、构造器顺序 | 委托样板代码 |
| 适合 | 「is-a」且行为稳定 | 「has-a」、策略可替换 |

**实践**：优先「组合 + 接口」；继承只用于「模板方法」或框架强制（如 `extends Error`、`extends React.Component`）。深层继承还会放大 1.9 的初始化顺序问题。

### 9.3 `#` 私有 vs 闭包私有

| 维度 | `#field` | 闭包私有 |
| --- | --- | --- |
| 作用域 | 整个类（含静态方法） | 创建它的函数 |
| 每实例成本 | 一个私有槽 | 一个闭包环境 |
| 反射/序列化 | 不可见、丢失 | 不可见、丢失 |
| Proxy 兼容 | 会被 brand check 拒绝 | 不受影响（闭包不依赖 this） |
| 继承 | 子类不能访问基类 `#x` | 子类完全拿不到 |
| 适合 | 类内部封装、brand check | 模块级状态、工厂返回的对象 |

### 9.4 装饰器 vs 高阶函数 vs Proxy

| 手段 | 时机 | 能力 | 边界 |
| --- | --- | --- | --- |
| 装饰器 | 类定义时 | 改方法/字段/类、注册元数据 | 需要编译支持；不能用于参数（标准）；难 tree-shake |
| 高阶函数 | 调用时/定义时 | 包装函数、组合行为 | 需要显式调用；对类内部成员无能为力 |
| Proxy | 运行时 | 拦截任意属性/调用 | 性能开销、invariant 约束、破坏 `#` brand |

**结论**：跨切面且**声明式**（日志、校验、注册、DI）用装饰器；**显式**包装、需要组合与类型推断用高阶函数；需要**动态**拦截任意对象（响应式、mock、ORM 懒加载）才用 Proxy。三者不是替代关系。

---

## 10. 边界与代价：包体积、旧代码与虚假安全感

### 10.1 装饰器与 tree-shaking / 压缩

- 装饰器是**模块求值时的副作用**，打包器默认不能删除被装饰的类；`sideEffects: false` 可能误删有注册副作用的模块。
- legacy 的 `design:paramtypes` 会把 DI 类「钉」在产物里，即使业务代码没直接引用。
- 属性名压缩（property mangling）会破坏依赖 `propertyKey`/`context.name` 的反射逻辑；默认 Terser 不压缩属性名，但开启后要白名单。

### 10.2 元数据体积

| 项 | 体积来源 |
| --- | --- |
| `reflect-metadata` | 完整 polyfill，需在入口 import |
| `design:paramtypes` | 每个被装饰构造器/方法的参数类型数组 |
| `__decorate`/`__metadata` helper | 每个文件重复，`importHelpers` 可收敛到 tslib |
| `Symbol.metadata` | 标准装饰器的元数据对象，按类创建 |

**结论**：装饰器不是「零成本抽象」；NestJS 应用的启动体积里有相当一部分来自元数据与 helper，这也是 serverless 冷启动优化的常见目标。

### 10.3 `useDefineForClassFields` 破坏旧代码

三类高危代码：

1. 基类 setter + 派生类同名字段（3.2）；
2. 声明但未初始化的字段被当作「不存在」（`in`、`Object.keys`、展开、`JSON`）；
3. 依赖「构造器赋值顺序」的代码（参数属性、字段初始化器互相引用）。

升级路径：先显式设 `useDefineForClassFields: false` 止血，再逐个类改造；不要依赖默认值随 target 变化。

### 10.4 enum 的运行时开销

- 每个 enum 一个 IIFE + 一个对象；数字枚举双倍键。
- 打包器难以按成员 tree-shake。
- 跨包发布时，enum 的值是运行时契约，改值/改成员是 breaking change。
- `const enum` 规避运行时，但引入跨包内联与工具链耦合。

### 10.5 `private` 的虚假安全感

`private` 只防手滑，不防 `as any`、`JSON.stringify`、`Object.keys`、序列化框架、日志打印。把敏感数据放进 `private` 字段并假设「不会被带出去」是常见安全事故来源；用 `#` 或在 `toJSON` 里显式裁剪。

### 10.6 标准装饰器生态未完全就绪

- 没有引擎原生支持，必须编译。
- TC39 阶段在 2026 年出现回退争议（见 7.5），语法细节仍有变数。
- 框架（NestJS/TypeORM）依赖参数装饰器与元数据，短期无法迁移。
- 工具链支持参差：Babel 需要 `@babel/plugin-proposal-decorators` 的 `version: "2023-11"`，esbuild 0.21+ 支持标准装饰器，SWC/tsx 需按版本确认。

---

## 11. 高频追问集

**Q1：`private` 和 `#` 有什么区别？**
期望答案：`private` 是编译期修饰符，编译后就是普通自有属性，`as any`、`Object.keys`、`JSON.stringify` 都能碰到；`#` 是 ES2022 语言级私有，靠私有槽与 brand check，类外访问是语法错误，反射不可见、序列化丢失，子类不能访问基类 `#x`（同名 `#x` 是不同槽）。`private` 防手滑，`#` 防访问；但 `#` 会被 Proxy 破坏、被 `structuredClone` 丢弃。

**Q2：enum 有什么坑？**
期望答案：数字枚举有反向映射，运行时对象双倍键、体积翻倍；字符串枚举没有反向映射；异构枚举让行为不一致；`const enum` 的内联依赖跨文件信息，Babel/esbuild/SWC 等单文件转译器与 `isolatedModules` 下会退化为普通 enum（ambient const enum 成员访问报 TS2748），发布后改值是 breaking change；普通 enum 是 IIFE 副作用，tree-shaking 差；`erasableSyntaxOnly` 和 Node strip-types 直接禁用。替代方案是 `as const` 对象 + 联合，或纯字符串联合。

**Q3：为什么 TypeScript 要擦除类型？**
期望答案：TS 的设计目标之一是「JS 的超集 + 零运行时开销」：类型只服务于编译期检查，不进入产物，因此可以和 Babel/SWC/esbuild 等单文件转译器协作，也不改变 JS 语义。代价是运行时拿不到类型信息：不能 `instanceof interface`、不能反射泛型、不能自动校验 JSON，必须在边界手写 guard 或 schema 校验。

**Q4：legacy 和标准装饰器有什么区别？**
期望答案：legacy 用 `experimentalDecorators`，签名是 `(target, key, descriptor)`，支持参数装饰器，可配 `emitDecoratorMetadata` + `reflect-metadata`，NestJS/TypeORM 依赖；标准装饰器是 TS 5.0 实现的 TC39 提案，签名 `(value, context)`，支持类/方法/字段/访问器/`accessor`，可返回替换值、可 `addInitializer`、可用 `context.metadata`，但**不支持参数装饰器**、不支持 `emitDecoratorMetadata`。两者不能在同一编译单元混用。

**Q5：装饰器的执行顺序是怎样的？**
期望答案：legacy：实例成员（参数装饰器 → 成员装饰器）→ 静态成员 → 构造器参数 → 类装饰器；同一元素多个装饰器，表达式自上而下求值、函数自下而上调用。标准：表达式自上而下求值，元素装饰器按源码顺序调用（同一元素自下而上），类装饰器最后；`addInitializer` 中实例方法在字段初始化前、字段在自身初始化后、类装饰器在静态字段之后。legacy 是「实例全部先于静态」，标准按源码顺序交错。

**Q6：`emitDecoratorMetadata` 的原理？**
期望答案：编译器为有装饰器的声明发射 `__metadata("design:type", Ctor)` / `design:paramtypes` / `design:returntype`，helper 调用 `Reflect.metadata`，需要 `reflect-metadata` polyfill 在任何被装饰类之前 import。类型到构造器的映射：类 → 类构造器，`string` → `String`，数组 → `Array`，接口/联合/泛型 → `Object`。DI 容器靠 `design:paramtypes` 解析依赖；用 `import type` 导入注入类会让元数据退化成 `Object`；循环依赖会让元数据里出现 `undefined`，需要 `forwardRef`。

**Q7：`useDefineForClassFields` 有什么影响？**
期望答案：`true` 走 ES2022 `[[Define]]`，字段用 `Object.defineProperty` 语义定义，声明未初始化的字段也会变成 `undefined` 自有属性，派生类字段会**覆盖**基类 setter 而不触发；`false` 走赋值 `[[Set]]`，会触发原型 setter，未初始化字段不创建属性。`target ≥ ES2022` 默认 `true`，TS 6.0/7.0 浮动 target 让新项目默认 define。升级时要检查「基类访问器 + 派生字段」「`in`/展开/JSON 依赖字段存在性」两类代码。

**Q8：参数属性是什么？有什么坑？**
期望答案：`constructor(private readonly x: number)` 是 TS 语法糖，声明成员并在构造器赋值；`useDefineForClassFields: true` 下产物是「字段声明 + 构造器赋值」，`false` 下只有赋值。坑：不能解构、不能与 `declare` 组合、被 `erasableSyntaxOnly`/Node strip-types 禁用、字段初始化器读不到它（define 语义下字段先于构造器体执行），且它创建的是可枚举自有属性。

**Q9：装饰器能改变类型吗？**
期望答案：不能。装饰器是运行时函数，类型系统只校验它的签名；类装饰器返回子类、方法装饰器返回新函数，都不会改变声明处的类型。要改变类型得用声明合并、接口或显式泛型；标准装饰器的泛型签名可以更精确地表达「替换后的签名」，但不会自动改写被装饰类的类型。

**Q10：为什么新代码不推荐 enum 和 namespace？**
期望答案：两者都违背「类型擦除」模型：enum 发射 IIFE 对象、数字枚举双倍键、tree-shaking 差、`erasableSyntaxOnly` 禁用；namespace 发射 IIFE、与 ES 模块重复、同样被禁。替代：enum 用 `as const` 对象 + 联合或字符串联合；namespace 用 ES 模块，只有 `declare namespace` 描述环境类型时仍必要。

**Q11：类的字段初始化顺序是怎样的？**
期望答案：类定义时静态字段/静态块按源码顺序执行；实例化时 `super()` → 基类实例字段 → 基类构造器体 → 派生类实例字段 → 派生类构造器体。派生类字段在 `super()` 返回后才初始化，所以基类构造器调用被子类覆盖的方法会读到 `undefined`。参数属性是构造器体赋值，晚于字段初始化。

**Q12：`#` 私有在继承和代理下有什么边界？**
期望答案：子类不能访问基类 `#x`，同名 `#x` 是不同槽；基类方法访问 `this.#x` 时，若 `this` 是 Proxy 会 brand check 失败抛 TypeError（Vue `reactive` 类实例的常见坑）；`structuredClone` 会丢原型和私有槽；`JSON.stringify` 不输出私有字段；`#x in obj` 是比 `instanceof` 更可靠的 brand check。

---

## 参考资料

**TypeScript 官方文档**

- Classes：<https://www.typescriptlang.org/docs/handbook/2/classes.html>
- Enums：<https://www.typescriptlang.org/docs/handbook/enums.html>
- Namespaces：<https://www.typescriptlang.org/docs/handbook/namespaces.html>
- Decorators（legacy）：<https://www.typescriptlang.org/docs/handbook/decorators.html>
- TS 5.0 Release Notes — Decorators：<https://www.typescriptlang.org/docs/handbook/release-notes/typescript-5-0.html#decorators>
- TS 5.2 Release Notes — Decorator Metadata：<https://www.typescriptlang.org/docs/handbook/release-notes/typescript-5-2.html#decorator-metadata>
- TS 3.7 Release Notes — `useDefineForClassFields` 与 `declare`：<https://www.typescriptlang.org/docs/handbook/release-notes/typescript-3-7.html#the-usedefineforclassfields-flag-and-the-declare-property-modifier>
- TS 5.8 Release Notes — `--erasableSyntaxOnly`：<https://www.typescriptlang.org/docs/handbook/release-notes/typescript-5-8.html#the---erasablesyntaxonly-option>
- tsconfig 选项：<https://www.typescriptlang.org/tsconfig#useDefineForClassFields>、<https://www.typescriptlang.org/tsconfig#experimentalDecorators>、<https://www.typescriptlang.org/tsconfig#emitDecoratorMetadata>、<https://www.typescriptlang.org/tsconfig#isolatedModules>、<https://www.typescriptlang.org/tsconfig#verbatimModuleSyntax>、<https://www.typescriptlang.org/tsconfig#erasableSyntaxOnly>
- TypeScript Blog（6.0/7.0 发布公告入口）：<https://devblogs.microsoft.com/typescript/>

**TC39 提案**

- Decorators：<https://github.com/tc39/proposal-decorators>
- Decorator Metadata：<https://github.com/tc39/proposal-decorator-metadata>
- TC39 Process（Stage 2.7 定义）：<https://tc39.es/process-document/>

**MDN / Node.js**

- Private elements：<https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Classes/Private_elements>
- Static initialization blocks：<https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Classes/Static_initialization_blocks>
- Public class fields：<https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Classes/Public_class_fields>
- Node.js TypeScript 支持（type stripping）：<https://nodejs.org/api/typescript.html>

**编译器源码锚点（5.x/6.0 路径）**

- `src/compiler/transformers/ts.ts`：enum、namespace、参数属性等 TS 专有语法的转换
- `src/compiler/transformers/legacyDecorators.ts`：legacy 装饰器与 `design:*` 元数据发射
- `src/compiler/transformers/esDecorators.ts`：标准装饰器转换（TS 5.0+）
- `src/compiler/transformers/classFields.ts`：`useDefineForClassFields` 的字段初始化转换
- `src/compiler/checker.ts`：可见性、`override`、`strictPropertyInitialization` 检查

> 7.0 为 Go 原生实现（Corsa），对应模块职责相同，但**未逐行核实 Go 文件路径**，故不列具体文件。

**生态**

- NestJS 迁移指南（v12）：<https://docs.nestjs.com/migration-guide>
- Angular 迁移指南（inject/input/output）：<https://angular.dev/reference/migrations>

**兄弟专题**

- [TypeScript 常见面试题总结](summary.md)
- [类型系统基础](type-system-foundations.md)（结构化类型、`implements` 的结构检查）
- [模块、声明与发布](modules-declarations-and-publishing.md)（`declare namespace`、`verbatimModuleSyntax`、`.d.ts`）
- [tsconfig、构建与类型性能](tsconfig-build-and-type-performance.md)（Babel/SWC/esbuild 差异、`isolatedModules`）
- [运行时边界与校验](runtime-boundary-and-validation.md)（擦除后的运行时校验）
- [原型链与继承演进](../javascript/prototype-chain-and-inheritance.md)（class 的运行时本质、`super`、`[[Set]]`）
- [ES6+ 与现代 JavaScript](../javascript/es6-plus-and-modern-js.md)（class fields、static block、`#` 的 ES2022 脉络）
- [对象属性与深浅拷贝](../javascript/objects-properties-and-copy.md)（属性描述符、`Object.freeze`）

---

## 附：一页速记

**类的类型面**

1. `implements` 是纯编译期契约，不接原型链；`extends` 同时接实例链与静态链。
2. `abstract` 运行时无检查，`as any` 可实例化；`override` 需 `noImplicitOverride` 才强制。
3. `readonly` 只锁绑定不锁内容；参数属性是构造器赋值（define 语义下另有字段声明）。
4. 初始化顺序：静态字段/块（类定义时）→ `super()` → 基类字段 → 基类构造器体 → 派生字段 → 派生构造器体。

**可见性**

5. `public/protected/private` 编译后消失，`as any`、`JSON`、`Object.keys` 都能绕过。
6. `#x` 是 ES2022 真私有：语法级拒绝、反射不可见、序列化丢失、brand check 可靠。
7. `protected`/`private` 让类型「同源」，破坏纯结构兼容；`#` 完全不参与类型兼容。
8. Proxy 会让 `#` 方法 brand check 失败；`structuredClone` 丢原型与私有槽。

**字段语义**

9. `useDefineForClassFields: true`（target ≥ ES2022 默认）走 `[[Define]]`：派生字段覆盖基类 setter、未初始化字段变成 `undefined` 自有属性。
10. `declare` 字段不发射，用于类型收窄；`!` 只影响检查，仍发射字段。
11. `strictPropertyInitialization` 只做构造器内保守分析；参数属性晚于字段初始化。

**enum / namespace**

12. 数字 enum 有反向映射、对象双倍键；字符串 enum 没有；`const enum` 常规下内联，`isolatedModules`/单文件转译下退化为普通 enum。
13. `erasableSyntaxOnly` 禁 enum、运行时 namespace、参数属性、`import =`/`export =`；装饰器不在清单但同样不可 strip。
14. namespace 发射 IIFE，新代码不用；`declare namespace` 仍用于环境类型；`module Foo {}` 在 6/7 已禁。

**擦除**

15. 有产物：enum、namespace、参数属性、装饰器、`accessor`、`import =`；纯编译期：注解、interface、type、泛型、`as`、`satisfies`、`import type`。
16. 擦除的代价：运行时无法判断类型，边界必须手写 guard/schema。

**装饰器**

17. legacy：`experimentalDecorators` + `emitDecoratorMetadata`，签名 `(target, key, descriptor)`，支持参数装饰器；顺序：实例 → 静态 → 构造器参数 → 类。
18. 标准：TS 5.0+，签名 `(value, context)`，支持字段/`accessor`/`addInitializer`，**不支持参数装饰器与 `emitDecoratorMetadata`**；类装饰器最后。
19. 装饰器是类定义时的运行时函数调用，不能改变类型；`design:paramtypes` 靠 `reflect-metadata`，接口/联合/泛型都退化为 `Object`。
20. 2026 年 NestJS/TypeORM 仍 legacy，Angular 转向函数式 API，标准装饰器生态未完全就绪；新独立库可用标准装饰器。

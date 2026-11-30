# 代码补全工程：FIM、上下文拼接与低延迟

> 一句话概括：代码补全不是「把聊天模型塞进编辑器」，而是 **FIM 训练 + 上下文拼接 + 低延迟服务** 三件事的工程合体——它只负责在光标处给出一小段可 Tab 接受的候选，正确性由人（以及后续的验证闭环）兜底。

预计阅读时间：大约 55 分钟

所属主题：[AI Coding（AI 辅助编程）常见面试题总结](summary.md)

版本基线段：事实以 2026 年 11 月为准，产品能力经官方文档核实；快速变化内容单列「时效提示」；锚点用 `文件名#符号名` 或 `规范 §章节`。

> 时效提示（2026-11）：补全模型能力、缓存计价与产品默认值按月变化

---

## 0. 阅读路线

| 读者 | 建议阅读 | 关注点 |
| --- | --- | --- |
| 初级（1 年内） | 1、2.1、3.2、4.1、6.1 | 补全是什么、FIM 长什么样、上下文从哪来、接受率怎么算 |
| 中级（1~3 年） | 2、3、4、5.2~5.4 | 请求生命周期、竞态与取消、FIM 样本构造、token 预算、缓存 |
| 高级（3 年+） | 4.2~4.5、5.5、6.3、7 | 截断策略、尾延迟、离线回放、失败模式排查 |
| 选型/架构 | 1.1、5.6、8 | 四层能力边界、模型大小、自建 vs 采购 |

目录：

1. 定位：补全在四层能力模型里做什么
2. 端到端链路：一次按键的完整生命周期
3. FIM：让模型学会「往中间插」
4. 上下文拼接：token 预算里的取舍
5. 低延迟工程
6. 质量指标与离线评估
7. 边界与失败
8. 选型与实践清单
9. 高频追问集（Q1~Q8）
10. 参考资料
11. 附：一页速记

---

## 1. 定位：补全在四层能力模型里做什么

### 1.1 四层能力模型

全库统一把「AI 写代码」分成四层。**本文只讨论第①层**；后面凡是提到「AI 写代码」，都先说明层级。

| 层级 | 交互形态 | 输入 | 输出 | 验证 | 延迟目标 | 典型产品 |
| --- | --- | --- | --- | --- | --- | --- |
| ① 代码补全 | 键入即出现 ghost text，Tab 接受 | 光标前后局部代码 + 少量上下文 | 几行到一个小块 | **无自动验证**，人眼审 | TTFT 100~300ms；P95 < 700ms | GitHub Copilot inline、Cursor Tab |
| ② 对话式改写 | 选中代码 + 自然语言指令 | 选区 + 指令 + 对话历史 | diff / 新版本 | 人工审阅 | 秒级 | Copilot Chat、Cursor Chat |
| ③ Coding Agent（编码智能体） | 给任务，自主多步执行 | 仓库 + 工具 + 任务描述 | 多文件修改 + 命令输出 | 编译/测试/ lint 闭环 | 分钟级 | Copilot coding agent、Cursor Agent、Claude Code |
| ④ 流水线级（事件触发 + 队列 + 编排 + 门禁） | 事件触发（issue/PR/CI） | 工单、仓库、流水线上下文 | 端到端交付物 | 自动验证 + 人工门禁 | 分钟到小时 | CI 自动修复、批量迁移机器人 |

**结论**：补全 = **FIM 训练 + 上下文拼接 + 低延迟服务**。它不调用工具、不执行代码、不做多步规划；它的「验证器」是开发者按不按 Tab。

**边界**：GitHub Copilot 的 Next Edit Suggestions（NES，2025 年上线）会在补全基础上预测「下一个该改哪里、改成什么」，Cursor Tab 的 Fusion 模型也同时预测编辑与光标跳转（截至 2026-11 的公开资料：GitHub Blog 2025-11-25、Cursor Blog 2025-01-13）。它们仍是第①层的演进形态：**内联、单步、无工具调用、无验证闭环**，不要和 Coding Agent 混为一谈。

### 1.2 补全的三个本质约束

| 约束 | 含义 | 工程推论 |
| --- | --- | --- |
| **单点** | 一次只服务一个光标位置、一次只产出一段候选 | 不做跨文件编辑计划；跨文件能力靠「检索片段」而不是「全局改」 |
| **低延迟** | 人还在打字，候选必须跟上 | 模型要小、上下文要短、prefill 要能命中缓存、输出要限长 |
| **无验证** | 不运行编译器/测试，不查文档，不调工具 | 只适合「肉眼可校验、低风险」的代码；逻辑正确性必须走验证闭环 |

这三条不是产品选择，而是交互形态决定的。把它们反过来读，就是「什么任务不该交给补全」。

### 1.3 什么任务不该交给补全

| 任务 | 为什么不适合补全 | 应该交给 |
| --- | --- | --- |
| 跨文件重命名 / 大规模重构 | 补全只看局部窗口，无法保证所有调用点都改到 | NES（逐个引导）+ Coding Agent（仓库级检索 + 验证） |
| 需要运行才能确认的逻辑（并发、边界、算法） | 补全不执行、不测试，生成的是「看起来对」 | 对话式改写 + 测试闭环；Coding Agent |
| 依赖最新 API / 私有 SDK | 训练截止时间 + 上下文里没有签名，容易编方法名 | 仓库级检索 + 文档检索 + 类型检查 |
| 大段删除 / 整段重写 | 补全的强项是「插入」，删除和重排是编辑预测/Agent 的活 | NES、Coding Agent |
| 安全敏感代码（认证、加密、注入拼接） | 接受率不等于正确率，且错误代价高 | 人工编写 + 安全评审 + SAST |
| 需求澄清、架构取舍 | 没有足够的业务上下文，也不是「补一段代码」的问题 | 人；对话式工具只做辅助 |

**一句话**：补全负责「省打字」，不负责「保证对」。把它用在需要正确性证明的任务上，是把风险从工具转移给了 reviewer。

---

## 2. 端到端链路：一次按键的完整生命周期

### 2.1 链路总览

```mermaid
sequenceDiagram
    autonumber
    participant U as 开发者
    participant E as IDE 扩展
    participant C as 上下文收集器
    participant G as 网关 / 调度
    participant M as 推理服务
    participant R as ghost text 渲染

    U->>E: 键入字符（docVersion=41）
    E->>E: debounce 80~150ms；记录 requestId=41
    E->>C: collect(prefix, suffix, imports, symbols)
    C-->>E: 上下文（示例约 2.8k token）
    E->>G: complete(reqId=41, docVersion=41, cursor=812)
    Note over E,U: 用户继续键入 → docVersion=42
    E->>G: cancel(reqId=41) + complete(reqId=42)
    G-->>M: 取消信号（尽力而为）
    M-->>G: 41 的响应（可能已无法取消）
    G-->>E: 41 的迟到响应
    E->>E: 丢弃：reqId 非最新 或 docVersion/cursor 已变
    M-->>G: 42 的首 token
    G-->>E: 42 流式 token（SSE / chunk）
    E->>R: 渲染（仅当光标仍在原位）
    U->>R: Tab 接受
    R->>E: apply edit → docVersion=43
    E->>E: 作废全部在途请求，触发下一次补全 / NES
```

链路上每一段都有独立的失败模式（键入、debounce、上下文、请求/取消、推理、流式、渲染、接受），症状与修复见 7.2 的排查表。

### 2.2 debounce、取消与竞态

补全的请求频率和键入频率同阶。一次 60 WPM 的打字约每秒 5 个字符，如果不做合并，就是每秒 5 次推理请求；再加上光标移动、删除、粘贴，QPS 会更高。所以客户端必须先 debounce，再用「latest-wins」丢弃过期结果。

```ts
// 客户端伪代码：debounce + 取消 + 双重版本校验
let seq = 0;
let latest = 0;
let timer: ReturnType<typeof setTimeout> | undefined;
const inflight = new Map<number, AbortController>();

function onDidChangeTextDocument(e: TextDocumentChangeEvent) {
  const version = e.document.version;
  clearTimeout(timer);
  timer = setTimeout(() => request(version), 120); // 120ms 是起点，按语言/网络调
}

async function request(docVersion: number) {
  const id = ++seq;
  latest = id;
  inflight.get(id - 1)?.abort(); // 取消上一条，尽力而为

  const ac = new AbortController();
  inflight.set(id, ac);

  try {
    const stream = client.complete({
      id,
      docVersion,
      cursorOffset: editor.selection.active,
      signal: ac.signal,
    });

    for await (const chunk of stream) {
      // 关键：即使服务端没取消成功，客户端也必须丢弃过期结果
      if (id !== latest) return;
      if (editor.document.version !== docVersion) return;
      if (editor.selection.active !== chunk.cursorOffset) return;
      renderGhostText(chunk.text);
    }
  } catch (err) {
    if (!ac.signal.aborted) report(err); // 主动取消不算错误
  } finally {
    inflight.delete(id);
  }
}
```

三个细节决定这段代码在真实 IDE 里是否可靠：

1. **`requestId` 单调递增，`docVersion` 单调递增，`cursorOffset` 每次请求快照。** 只校验其中一个都不够：用户可能没改文档但移动了光标（`docVersion` 不变、cursor 变了），也可能改了文档但版本号被宿主重置。
2. **取消是尽力而为，不是保证。** 请求可能已经在 GPU 上排队或开始 prefill，服务端收到 cancel 时只能停止后续 decode；客户端不能假设「取消 = 不会收到响应」。
3. **接受编辑后要作废所有在途请求。** Tab 之后文档版本跳变，任何基于旧版本的候选都不再可信，包括正在流式返回的那一条。

**多请求竞态的典型事故**：请求 A 基于旧 prefix（光标在第 10 行），请求 B 基于新 prefix（光标在第 12 行）。B 先返回、A 后返回，如果没有版本校验，A 的 ghost text 会渲染到第 12 行，内容却是按第 10 行生成的——表现为「补全了一段完全对不上的代码」。排查时先看客户端有没有 `latest` + `docVersion` + `cursorOffset` 三重校验，再看服务端 cancel 是否真的减少了计算。

### 2.3 渲染、接受与下一次请求

- **ghost text 渲染**：以 inline decoration 显示，不进入文档缓冲区；光标移动、Esc、失焦都要清除。
- **接受**：Tab 应用整段；部分产品支持逐词接受（Ctrl+→ / Cmd+→），此时质量指标要按字符级统计。
- **下一次请求**：接受后文档变了，立刻触发一次新请求；现代产品还会触发 NES，预测「下一个要改的位置」。这就是 Tab-Tab-Tab 的连续编辑循环。
- **拒绝信号**：Esc、继续打字、撤销、接受后立刻删除，都是训练和评估的反馈，但含义不同（见 6.2、Q3）。

---

## 3. FIM：让模型学会「往中间插」

### 3.1 普通自回归为什么在中间插入失效

自回归模型训练时只做一件事：给定左边的 token，预测下一个 token。推理时如果只把光标前的代码（prefix）喂给它，它自然会「接着往下写」，而不是「在中间补一段，并且接上后面已有的代码」。

```python
def total(items):
    subtotal = sum(i.price for i in items)
    # ← 光标在这里
    return subtotal * 1.08
```

只给 prefix 的模型看不到 `return subtotal * 1.08`，常见输出是：

```python
    return subtotal          # 重复了下面已有的 return
}                            # 又多写了一个右括号
```

三类典型错误：

| 错误 | 原因 |
| --- | --- |
| 重复 prefix 末尾 | 模型把「光标前最后一行」当成需要复述的上下文 |
| 忽略 suffix / 覆盖后面的代码 | 训练分布里生成点永远在文档末尾，模型没见过「后面还有 token」 |
| 括号/缩进不匹配 | 模型不知道后面已经有 `}`、`)`、`end`，只能按局部模式补全 |

FIM 的思路不是改模型结构，而是**改训练数据的排列**：把文档随机切成 prefix / middle / suffix 三段，把 middle 挪到末尾，用特殊 token 标记三段，让模型在「读过 suffix」之后再去生成 middle。对模型来说仍然是 next-token prediction，只是生成点从「文档末尾」变成了「文档中间」。这就是 Bavarian et al. 2022（OpenAI，arXiv:2207.14255）的核心贡献；模型能力层面的背景见 [大模型如何写代码](llm-fundamentals-for-coding.md)。

### 3.2 特殊 token 与两种排列

不同模型家族的特殊 token 名称不同，**必须与权重训练时完全一致**，否则模型只把它们当普通文本，FIM 能力直接失效。下表 token 形态按截至 2026-11 的公开 checkpoint/tokenizer 整理；DeepSeek 的 `▁` 是 U+2581（LOWER ONE EIGHTH BLOCK），不是下划线，具体形态以 checkpoint 附带的 tokenizer 为准。

| 模型家族 | prefix token | suffix token | middle token | 常见排列 |
| --- | --- | --- | --- | --- |
| StarCoder / StarCoder2 | `<fim_prefix>` | `<fim_suffix>` | `<fim_middle>` | PSM |
| Code Llama | `<PRE>` | `<SUF>` | `<MID>` | PSM |
| Qwen2.5-Coder | `<\|fim_prefix\|>` | `<\|fim_suffix\|>` | `<\|fim_middle\|>` | PSM |
| DeepSeek-Coder-V2 | `<｜fim▁begin｜>` | `<｜fim▁hole｜>` | `<｜fim▁end｜>` | PSM（论文口径） |

两种排列：

| 排列 | 序列 | 生成起点 | 优点 | 代价 |
| --- | --- | --- | --- | --- |
| **PSM**（prefix-suffix-middle） | `<prefix> P <suffix> S <middle>` | middle 前 | 最自然，和大多数文档顺序一致；多数开源模型默认 | prefix 与生成点之间隔着 suffix，注意力要跨更远 |
| **SPM**（suffix-prefix-middle） | `<suffix> S <prefix> P <middle>` | middle 前 | prefix 紧挨生成点；用户往 prefix 末尾追加字符时，suffix 的 KV 缓存不失效 | 排列不自然，必须专门训练 |

**结论**：PSM 和 SPM 都能工作，关键是「训练用什么排列，推理就用什么排列」。Bavarian et al. 2022 的实验里，联合训练 PSM + SPM（约 50/50）效果最好；论文也指出 SPM 在流式补全场景有一个部署优势——**往 prefix 追加 token 不会让 suffix 已算好的 KV 失效**（来源：论文）。这正好对应补全的高频操作：用户一直在 prefix 末尾打字。

**边界**：不能把 `<fim_prefix>` 当普通字符串拼进去就完事。要确认 tokenizer 把它编码成**单个 special token id**；有的实现需要显式允许 special token，有的需要直接传 token id 而不是字符串。用错 token 的典型表现是：模型把 `<fim_prefix>` 原样复述出来，或者完全忽略 suffix。

### 3.3 训练样本怎么造

最小可运行的构造逻辑（Python 伪代码）：

```python
import random

PREFIX, SUFFIX, MIDDLE, EOT = (
    "<fim_prefix>", "<fim_suffix>", "<fim_middle>", "<|endoftext|>"
)

def make_fim_sample(doc: str, rng: random.Random,
                    fim_rate: float = 0.5,
                    spm_prob: float = 0.5) -> str:
    # 一半样本保持普通自回归，保证「FIM-for-free」：左到右能力不退化
    if rng.random() >= fim_rate:
        return doc + EOT

    # 字符级随机切两刀，而不是按行切：
    # 只按行训练的模型，在随机区间填空基准上会明显退化（论文消融实验）
    n = len(doc)
    a, b = sorted(rng.sample(range(n + 1), 2))   # 允许空 prefix / 空 suffix
    prefix, middle, suffix = doc[:a], doc[a:b], doc[b:]

    if rng.random() < spm_prob:
        # SPM：suffix 在前，prefix 紧挨 middle
        return f"{SUFFIX}{suffix}{PREFIX}{prefix}{MIDDLE}{middle}{EOT}"
    # PSM：最常见的推理格式
    return f"{PREFIX}{prefix}{SUFFIX}{suffix}{MIDDLE}{middle}{EOT}"
```

几个来自论文的默认值，直接决定样本质量：

| 超参数 | 推荐 | 原因 |
| --- | --- | --- |
| FIM rate | 0.5（50%~90% 都合理） | 50% 不伤左到右能力；90% 仍不退化；100% 会退化 |
| 切分粒度 | **字符级**随机 span | 行级训练在随机区间填空上「几乎完全失败」 |
| FIM 发生阶段 | **context-level** 优于 document-level | 在打包后的训练上下文里切，样本更贴近真实长度分布 |
| 排列 | PSM + SPM 联合，约 50/50 | 两种格式互相迁移，推理格式可任选 |
| loss / 结束符 | prefix / middle / suffix 全部保留；保留 `<EOT>` | 只算 middle 会破坏 FIM-for-free；模型用 EOT 表示已接上 suffix |

工程上还要处理：按 tokenizer 的 token 边界切（字符级切分可能切在 token 中间，产生 sub-token）；去重；长文档打包；不同语言的采样比例。真实训练不会用上面这段朴素代码，但**「随机切、字符级、保留 AR 样本、EOT 收尾」**这四个点是 FIM 数据管线的骨架。

### 3.4 推理怎么拼、怎么停

```python
prompt = f"{PREFIX}{prefix}{SUFFIX}{suffix}{MIDDLE}"
# 采样参数：温度 0~0.2，top_p 0.9~1.0，max_tokens 按行数上限设
# stop：EOT、FIM 特殊 token、以及可选的 "\n\n"（单行补全时）
```

停止条件分三层：`EOT` / `<|endoftext|>` 与任意 FIM 特殊 token 必须进 stop（前者表示已接上 suffix，后者防止模型自问自答）；`max_tokens` 是保护尾延迟的硬上限；`\n\n`、右括号/右引号启发式用于单行补全和后处理裁剪。后处理同样重要：按当前缩进对齐、去掉与 suffix 重复的尾部、丢弃语法上明显不完整的候选（能用 tree-sitter 解析就解析，不能就做括号配平）。**补全的「最后一公里」往往不是模型，而是这些确定性规则。**

### 3.5 边界：FIM 不是结构感知

FIM 只改变了 token 的排列和条件分布，模型仍然不懂 AST、类型和作用域。它会：

- 生成语法正确但类型错误的代码（比如把 `string` 传给 `number` 参数）；
- 在缩进敏感语言（Python、YAML）里对齐错；
- 在光标位于标识符中间时，把半个标识符当成完整 token 续写；
- 在 suffix 以字符串字面量中间开始时，破坏引号配对。

所以 FIM 的产出必须经过「轻量结构校验 + 人眼」两道关；需要类型级正确性的场景，应该让补全只负责草稿，后面接类型检查/测试，也就是验证闭环。

---

## 4. 上下文拼接：token 预算里的取舍

### 4.1 上下文来源与预算

补全的上下文拼接是上下文工程在补全场景的落地：不是「越多越好」，而是「在延迟预算内，放最相关的几段」。下表是 8k 窗口的示例预算：各项是候选上限、不是同时全取，实际按相关性和 tokenizer 计数裁剪到约 7.7k，留出输出空间（数字仅作量级参考，按模型和场景调）：

| 来源 | 取什么 | 示例预算 | 失效模式 |
| --- | --- | --- | --- |
| system / 规范 | 语言、框架、代码风格、禁止事项 | 200~400 | 太长挤占代码；写死版本过期 |
| imports / 类型定义 | 当前文件 import、被引用类型的定义 | 600~1000 | 截断导致模型编造方法名 |
| prefix | 当前函数/类到光标 | 2500~3500 | 只取最近 N 行会丢声明 |
| suffix | 光标到当前块结束 | 800~1200 | 丢闭合括号，模型重复补全 |
| 同文件符号 / 编辑历史 | 函数签名、字段、常量；最近几次修改 | 500~900 | 同名符号歧义；历史噪声 |
| 跨文件片段 | 符号定义、测试、最近编辑文件 | 800~1500 | 检索到过期/无关代码 |
| 输出预留 | 给生成留空间 | 300~600 | 不留会导致生成被硬截断 |

**原则**：先保证「能编译的最小上下文」（imports + 类型 + 当前函数），再按相关性加检索片段；不要把窗口塞满，长上下文 ≠ 长程可靠，噪声会稀释注意力。

### 4.2 prefix：最近 N 行还是语法边界

| 策略 | 做法 | 优点 | 缺点 |
| --- | --- | --- | --- |
| 最近 N 行 | 从光标往上取固定行数/ token 数 | 实现最简单、延迟最低 | 容易切断函数签名、类头、import |
| 语法边界 | 用 tree-sitter / LSP 找当前函数/块，取完整块 | 语义完整，模型知道作用域 | 每次键入解析有成本；代码不完整时解析失败 |
| 头 + 尾 | 文件头（imports、类型、类签名）+ 光标前最近一段 | 兼顾声明与局部流程，成本低 | 中间代码丢失，跨段引用可能断 |

**实践推荐**：头 + 尾 + 语法边界兜底。

1. 先取文件头：imports、模块级常量、类型别名、当前类/结构体声明。这些是模型「知道有哪些 API」的关键。
2. 再取光标所在的语法块：优先 tree-sitter 查询 `function_definition` / `method_declaration` / `class_body`；解析失败（用户正写到一半）就退回缩进启发式，再退回最近 N 行。
3. 最后按 token 预算裁剪：从离光标最远的行开始丢，保留函数签名和最近 20~40 行。

只取「最近 N 行」最典型的翻车场景：函数开头有 `const cache = new Map<string, User>()`，光标在 120 行之后，N=80 时声明被截掉，模型开始用 `cache.get()` 但不知道类型，甚至编一个 `cache.findUser()`。这类错误看起来「语法对」，但类型检查必挂。

### 4.3 suffix 与 delimiters

suffix 的作用是告诉模型「后面已经有什么」，避免重复和覆盖。取法：

- 从光标取到**当前语法块结束**（包含 `}`、`)`、`end`、`dedent`），上限 40~80 行；
- 如果光标在行中间，补全当前行剩余部分，但不要从字符串/注释中间切断；
- suffix 很长时，优先保留**最近的闭合结构**，而不是文件末尾的无关代码；
- 如果 suffix 为空（文件末尾），退化为纯 prefix 续写，此时要明确告诉模型「这是 append，不是 insert」，或者干脆用普通 AR 格式。

**边界**：suffix 不是越长越好。suffix 里如果有大量与当前编辑无关的代码，会分散注意力；更常见的是 suffix 里包含**旧变量名**（用户刚重命名了 prefix 里的变量），模型会跟着旧名写，产生「看起来对但引用不一致」的代码。

### 4.4 跨文件上下文与仓库级检索的分工

补全的跨文件能力是「检索几个片段塞进 prompt」，不是「理解整个仓库」。两者分工要分清：

| 维度 | 补全的跨文件上下文 | 仓库级检索（RAG） |
| --- | --- | --- |
| 时机 | 每次键入，毫秒级 | 建索引时 + 查询时，秒级 |
| 范围 | 1~3 个片段，每段 200~400 token | 多路召回、重排、多跳 |
| 手段 | 符号定义、import 关系、最近编辑、测试文件 | embedding + BM25 + AST 切分 + rerank |
| 目标 | 让当前这一行「知道 API 长什么样」 | 让对话/Agent「知道仓库里有什么」 |
| 失败代价 | 一次补全变差，用户重打 | 整个任务方向错 |

**结论**：检索/上下文决定「喂什么」，窗口只决定「一次能喂多少」。补全不应该自己做重型 RAG；它消费检索层给出的**短名单**，或者用本地轻量索引做一次 top-k。索引、切分、重排、多跳的细节见 [仓库级检索与代码 RAG](repo-retrieval-and-rag.md)。

跨文件片段的优先级（从高到低）：

1. 光标下标识符的**定义**（go-to-definition 的结果，截签名 + 文档注释 + 少量实现）；
2. 当前文件 import 的模块里被用到的导出；
3. 同一目录/同一包的兄弟实现（风格与命名一致）；
4. 对应的测试文件（告诉模型预期行为）；
5. 最近编辑过的文件（用户当前的心智上下文）。

每条片段都要**去重、截断、标注来源**；不要把整个文件贴进去，也不要把检索结果按任意顺序拼——顺序不稳定会破坏缓存（见 4.5）。

### 4.5 拼接顺序与缓存稳定性

一个兼顾 FIM 语义和 prefix cache 的模板：

```text
[稳定 preamble：语言/框架/风格规范]        ← 很少变，可缓存
[imports / 类型定义 / 仓库约定]            ← 较稳定，可缓存
[跨文件检索片段，按固定规则排序]           ← 半稳定
<fim_suffix> [suffix] <fim_prefix> [prefix] <fim_middle>
```

这里用 SPM 排列：suffix 在前、prefix 在后。用户持续在 prefix 末尾打字时，suffix 和前面的稳定段都不变，KV 缓存可以复用；只有 prefix 尾部需要重新 prefill。如果模型只支持 PSM，则 prefix 在 suffix 前面，用户每敲一个字符都会让 suffix 之后的所有 KV 失效——这时更要靠「稳定 preamble + 短 suffix」来保住部分缓存。

**三条硬规则**：

1. **稳定内容放最前，易变内容放最后。** prefix cache 只匹配「从第 0 个 token 开始的最长公共前缀」，中间插一个时间戳就会让后面全部失效。
2. **检索结果排序必须确定。** 同一组片段每次按相同顺序拼，否则缓存键不稳定，命中率会莫名其妙地掉。
3. **不要在 prompt 里放 requestId、当前时间、随机数。** 这些字段放到请求元数据里，不要进模型输入。

**边界**：缓存命中不等于结果正确。文件被外部修改（git checkout、格式化、另一个窗口编辑）后，缓存的 KV 仍然对应旧内容；必须以 `docVersion` / 文件内容哈希做失效，不能只依赖服务端 TTL。

---

## 5. 低延迟工程

### 5.1 延迟预算拆解

补全的总延迟可以拆成七段。下面是一组**示例预算**（不是厂商 SLA），用来做倒推：

| 阶段 | 示例耗时（TTFT 构成） | 主要成本 | 优化手段 |
| --- | --- | --- | --- |
| 客户端 debounce | 80~150ms | 合并按键 | 按语言/用户调；光标移动可立即触发 |
| 网络 RTT | 20~80ms | 物理距离、TLS、代理 | 区域部署、长连接、HTTP/2 多路复用 |
| 网关排队 | 5~30ms | 并发、限流、路由 | 优先级队列、就近路由、过载保护 |
| prompt 构建 + tokenize | 5~15ms | 上下文拼装、分词 | 缓存 tokenization、增量更新 |
| **prefill** | 20~80ms | prompt 长度 × 模型大小 | prefix cache、缩短上下文、小模型 |
| **decode** | 5~15ms/token × 10~30 token | 输出长度、模型大小 | 限长、投机解码、量化 |
| 渲染 | < 16ms | diff、DOM/编辑器装饰 | 增量渲染、虚拟化 |

量级参照：Cursor 公布的 Fusion 模型**服务端 p50 为 260ms**（2025-01-13；截至 2026-11 的公开数据，来源：Cursor Blog），比上一代 475ms 降了约 45%。这是「服务端」数字，客户端总延迟还要加上网络与渲染。TTFT 目标 100~300ms，200~300ms 可接受，超过 500ms 会明显打断心流——所以补全的 SLO 盯 **TTFT 100~300ms、P95 < 700ms**，而不是平均值。

**倒推示例**：目标 TTFT 300ms，网络 50ms、debounce 100ms、渲染 10ms，则服务端只剩 140ms；其中 prefill 要压到 50ms 以内、decode 60ms 以内（约 10 个 token）。这就是为什么补全模型必须小、输出必须短、上下文必须能命中缓存。

### 5.2 缓存：命中条件与失效

Prefix caching（prompt caching）复用「相同前缀」已经算好的 KV，跳过重复 prefill。它的命中条件比很多人想的苛刻：

| 系统 | 最小长度 | 匹配粒度 | 失效规则 | 计价/收益（截至 2026-11） |
| --- | --- | --- | --- | --- |
| vLLM APC | 一个 block | 按 block 哈希，哈希覆盖该 block 之前的全部 token | 只缓存完整 block；一个 token 不同，该 block 及其后全部重算 | 自建，无额外计价；只省 prefill，不省 decode |
| OpenAI | 1,024 token（GPT-5.6+，截至 2026-11） | 从第 0 个 token 起的最长公共前缀 | 渲染后的 prefix 必须完全一致；按机器缓存，不跨组织/区域 | 读约 0.05×~0.1×、写约 1.25×~2×（按模型/TTL）；官方称可显著降低首 token 时间 |
| Anthropic | 512~4,096（按模型，截至 2026-11） | 显式 `cache_control` 断点，最多 4 个 | 前缀顺序 tools → system → messages；改动某层会使该层及之后失效 | 读约 0.05×~0.1×；写约 1.25×~2×（按模型/TTL） |

（来源：vLLM Automatic Prefix Caching 文档；OpenAI Prompt Caching 文档；Anthropic Prompt Caching 文档。具体倍率与最小长度随模型代际变化，接入前查当期文档。）

对补全的含义：

- **能缓存的是「稳定段」**：system prompt、仓库规范、imports、类型定义、固定的检索片段。用户正在编辑的 prefix 尾部天然不稳定。
- **SPM 的布局优势**：suffix 在前、prefix 在后，用户追加 prefix 不会让 suffix 的 KV 失效；PSM 则相反。这是 3.2 里那个「部署优势」的工程价值。
- **缓存亲和性**：很多服务的缓存是 per-machine 的，负载均衡把同一用户的连续请求打到不同副本，命中率会骤降。自建时按 session/用户做一致性哈希；用 API 时尽量保持同一 key、同一区域、稳定前缀。
- **失效要主动**：文件变更、分支切换、格式化之后，旧缓存对应的代码已经不存在；用内容哈希而不是时间做失效。

### 5.3 投机解码、量化与蒸馏

| 技术 | 机制 | 收益 | 代价 / 边界 |
| --- | --- | --- | --- |
| 投机解码（speculative decoding） | 小 draft 模型先猜 k 个 token，大模型一次前向并行验证 | 输出分布不变的前提下 2~3× 加速（Leviathan et al. 2023, ICML，T5-XXL 实测） | 需要多余算力；draft 命中率低时反而更慢；compute-bound 场景无收益 |
| n-gram 投机 | 用代码里的重复片段/ngram 做 draft，不额外训练模型 | 对样板代码、重复结构几乎零成本 | 新颖逻辑命中率低；需要好的匹配索引 |
| 量化 | FP8/INT8 权重、KV cache 量化（AWQ/GPTQ 等） | 显存降、吞吐升、decode 更快 | 质量下降要用**接受率/编译率**评估，不能只看 perplexity |
| 蒸馏 | 大模型/真实接受编辑训小模型 | 小模型接近大模型风格，延迟低 | 需要数据管线与持续更新；蒸馏目标错会放大坏习惯 |

投机解码的关键前提：**draft 的接受率决定加速比**。补全场景里，样板代码（import、getter、测试骨架）接受率高，新颖算法接受率低；所以生产系统常按语言/场景切换 draft 策略，而不是全局开。另一点：严格意义的投机采样保持输出分布不变；如果实现成「贪心验证」，输出会变，必须重新评估质量。

### 5.4 级联与路由

「小模型草稿 + 大模型校验」有两种完全不同的东西：**投机解码**是小模型猜、大模型并行验，输出与大模型一致（或近似），目的是提速；**级联（cascade）**是小模型先出，置信度低或用户要求更多时再调大模型，输出可能是两个不同答案，目的是质量/成本权衡。级联的工程代价是两套模型部署、路由阈值、缓存不能共享、升级请求尾延迟更高；适合「大多数补全简单、少数多行/跨文件补全难」的分布，如果难例比例高，直接上中模型更划算。

### 5.5 批处理、调度与尾延迟

推理服务不是「一个请求一个 GPU」，而是 continuous batching：新请求可以在任意 decode step 加入，和正在生成的请求一起算。这提高了吞吐，也带来了尾延迟问题：

- **长 prefill 会阻塞 decode**：一个 8k token 的 prefill 可能让同批其他请求多等几十到几百毫秒；chunked prefill 把长 prompt 切片，和 decode 交错执行，能显著压低 P95。
- **补全流量是突发的**：用户停顿时没有请求，一恢复打字就是一串。debounce + trigger/filter 模型是第一道限流；GitHub 也公开介绍过用客户端轻量模型抑制干扰性建议，JetBrains 的 control model 研究报告可省约 20% 的推理请求（Control Models for In-IDE Code Completion, arXiv:2601.20223, 2026）。
- **隔离池**：交互式补全和离线批处理不要共用同一个池；补全的 SLO 是 P95，批处理要的是吞吐，混在一起两边都做不好。
- **缓存亲和 vs 负载均衡**：按用户做亲和能提高 prefix cache 命中，但会造成热点；折中是「会话级亲和 + 过载时降级到无缓存副本」。

### 5.6 为什么补全模型通常更小

原因有五条：**任务窄**（只做局部 FIM + 少量上下文，不需要通用推理/长文写作）；**延迟**（decode 成本随参数量上升，70B 很难做到 200ms 级首 token + 一行输出）；**成本**（补全请求量通常远高于对话，且随键入频率放大；Cursor 称 Tab 每天生成超 10 亿字符、请求量较首发增长约 100×，2025-01，来源：Cursor Blog）；**批处理**（小模型单卡能塞更多并发）；**可专门训练**（FIM 数据、真实接受编辑、RL 奖励都可以围绕「补全是否有用」定制）。

GitHub 2025-10-23 的博客把这条讲得很直白：前沿大模型质量好但太慢，小模型快但质量不够，所以最终选择**自研中等规模、专门做 FIM 的模型**，并给出 3× token/s、35% 延迟下降、12% 接受率提升、20% 更多「被接受且保留」字符的结果（来源：GitHub Blog 2025-10-23）。同一篇还指出：通用 chat 模型直接做补全会出现**光标错位插入、复述 prefix、覆盖 suffix**——这正是 3.1 的问题，靠 prompt 修不干净，必须专门训练。

---

## 6. 质量指标与离线评估

### 6.1 指标口径

| 指标 | 定义 | 回答的问题 | 陷阱 |
| --- | --- | --- | --- |
| show rate | 展示给用户的建议 / 生成的建议 | 过滤器是否太激进/太宽松 | 只降 show rate 就能「提高」接受率 |
| acceptance rate | Tab 接受 / 展示 | 建议是否被采纳 | 不等于正确率；短建议更容易被接受 |
| character acceptance | 被接受字符 / 建议字符 | 多行建议的实际利用率 | 部分接受的产品才有意义 |
| retention | 接受后 N 分钟/ N 次编辑仍保留的字符比例 | 是否「接受了又删」 | 统计窗口要固定 |
| latency P50/P95（TTFT / 端到端） | 端到端/服务端分位 | 是否打断心流 | 只看均值会掩盖尾延迟 |
| cancel / cache hit | 被取消/丢弃的请求比例；命中 prefix cache 的 token 比例 | debounce、竞态、成本与 prefill 延迟 | 高取消不一定坏；命中≠正确 |
| undo rate | 接受后立即撤销的比例 | 误报成本 | 与语言/任务相关 |

公开数据给一个量级：GitHub 2023 年对约 93 万用户的分析显示平均接受率接近 30%（来源：GitHub Blog 2023-06-27）；Ziegler et al. 2022 报告 27.5%；ZoomInfo 的企业部署报告建议接受率 33%、行接受率 20%（arXiv:2501.13282, 2025）；JetBrains 的补全产品约 30% accept-per-show（arXiv:2601.20223, 2026）。**30% 上下是行业常态，不是模型差**——三分之二的建议被拒绝是正常的，因为用户很多时候只是在思考，或者建议来得不是时候。

### 6.2 接受率的陷阱

接受率是「展示后的条件概率」，可以被三种方式人为抬高：

1. **少展示**：只在高置信度时出建议，接受率上升，但用户得到的帮助变少。
2. **出短建议**：一行 import 比十行函数更容易被 Tab，字符级价值却更低。
3. **迎合式扩写**：模型学会多写注释、多补样板，看起来「有用」，实际增加审阅负担。GitHub 2025 博客明确提到早期 RL 版本因「更长补全」出现 reward hacking，后来加了 comment guardrail（来源：GitHub Blog 2025-10-23）。

所以评估要成对看：**acceptance × character acceptance × retention × latency**。GitHub 2025 的模型更新同时报「12% 接受率提升」和「20% 更多被接受且保留的字符」，就是在避免单指标误导。博客里还有一句值得背下来的话：**过度盯着接受率，会做出「纸面上好看、开发者并不开心」的体验。**

### 6.3 离线回放与线上 A/B

离线回放的做法：

1. **记录完整请求快照**：文档内容哈希、光标、prefix/suffix、context item ids、模型版本、采样参数、返回文本、是否展示/接受/接受后修改、延迟。
2. **重建 prompt**：用快照里的上下文 id 重新拼（不要用「当前仓库」重拼，否则分布漂移）。
3. **跑候选模型**：对同一批 prompt 生成，计算 exact match、edit distance、编译通过率、单测通过率、长度分布。
4. **分层看**：按语言、文件类型、prefix 长度、是否跨文件、单行/多行分组，避免平均值掩盖长尾。

**边界**：离线回放能回答「模型在相同 prompt 上是否更好」，不能回答「用户是否更愿意用」。用户不按 Tab 可能因为没看见、在思考、建议太慢，而不是建议错。因果结论要靠线上 A/B：按用户/会话随机分流，盯 acceptance、retention、undo、next-edit time、latency 等 guardrail 指标，并注意新奇效应（新模型前两周的数据通常偏高）。

---

## 7. 边界与失败

### 7.1 五类典型失败

| 失败 | 典型症状 | 根因 | 处理 |
| --- | --- | --- | --- |
| 跨文件重构 | 改了函数签名，调用点没全改 | 补全只看局部；没有全局编辑计划 | 交给 NES 逐个引导，或 Coding Agent 做仓库级修改 + 验证 |
| 需要运行验证的逻辑 | 代码「看起来对」，边界/并发错 | 补全不执行、不测试 | 生成后必须走验证闭环（编译、单测、lint） |
| 依赖最新 API | 编造不存在的方法/参数 | 训练截止 + 上下文没有签名 | 检索官方文档/类型定义；类型检查兜底；依赖走锁文件与白名单 |
| 上下文截断 | 引用不存在的变量/类型 | prefix 截掉了声明；suffix 里是旧变量名 | 头+尾+语法边界；符号表；接受前做 scope 校验 |
| 多光标 / 大段删除 | 建议应用到错误光标；删掉的代码又被补回 | 请求没带 cursor id；删除后 suffix 看起来像「缺口」 | 多光标时禁用/串行；大段删除后抑制一次补全；用编辑历史判断意图 |

**「看起来对但引用了不存在的变量」**值得单独说：它不是模型「幻觉」那么简单，常见有三种来源——prefix 截断把 `const user = ...` 截掉了；检索片段来自另一个分支/旧版本；suffix 里用户已经把 `user` 改名成 `account`，模型跟着 suffix 的旧名写。定位时先看请求快照里的 prefix 是否包含声明，再看检索片段的 commit/版本，最后看 suffix 与 prefix 的命名是否一致。

### 7.2 排查表

| 症状 | 第一怀疑 | 证据 | 修复 |
| --- | --- | --- | --- |
| 建议重复 prefix 最后一行 | 模型没做 FIM / FIM token 错 | 请求里的排列、tokenizer 输出 | 换 FIM 模型；核对 special token；加 EOT stop |
| 建议覆盖/重复 suffix | suffix 没传或截断 | prompt 快照 | 补 suffix；保留闭合符；后处理去重 |
| 缩进/括号错乱 | 光标在行中；后处理缺失 | 光标位置、语言 | 对齐缩进；括号配平；解析失败则丢弃 |
| 旧建议突然闪现 | 竞态，无版本校验 | 客户端日志 requestId/docVersion | latest-wins + docVersion + cursor 三重校验 |
| 建议太频繁、打断心流 | show rate 过高 | 展示/接受/隐藏比例 | trigger/filter 模型；置信度阈值；用户开关 |
| 延迟 P95 飙高 | 长 prefill / 排队 / 缓存未命中 | 分段延迟、cache hit | chunked prefill；缩短上下文；缓存亲和；隔离池 |
| 跨文件改不全 | 补全能力边界 | 修改范围 | 升级到 NES/Agent；不要指望单次补全 |

### 7.3 与 NES / Agent 的交接

- **NES（Next Edit Suggestions）**：仍然是内联、单步，但输入多了「最近的编辑轨迹」，输出是「下一个编辑位置 + 内容」。它适合「改一处、连带改几处」的局部重构，仍不执行验证。
- **Coding Agent**：观察 → 思考 → 调用工具 → 再观察，带终止条件、权限沙箱和验证闭环；适合跨文件、需要跑测试、需要查最新 API 的任务。原理与工程边界见 [Coding Agent 原理](coding-agents.md)。

**判断规则**：如果任务需要「知道整个仓库」「跑一次才知道对不对」「改多个文件」，就不该塞给补全。补全的交互是「人按 Tab」，Agent 的交互是「人给目标、Agent 自己循环」——两者的延迟预算、验证方式、权限模型都不同。

---

## 8. 选型与实践清单

### 8.1 自建、采购与微调

| 方式 | 优点 | 代价 | 适合 |
| --- | --- | --- | --- |
| 直接用厂商 API（Copilot / Cursor 等） | 开箱即用、模型持续更新、IDE 集成成熟 | 代码出境/合规、按量计费、延迟不可控、不可定制 FIM 格式 | 大多数团队的第一选择 |
| 自建开源 FIM 模型（StarCoder2、Qwen2.5-Coder、DeepSeek-Coder 等，截至 2026-11） | 数据不出域、可控制缓存与调度、可微调 | GPU 运维、模型选型、推理优化、效果调优 | 代码敏感、量大、需要深度定制 |
| 微调/蒸馏专用补全模型 | 贴合团队框架与风格；可针对语言优化 | 数据管线、评估集、持续训练；过拟合风险 | 有稳定代码风格与足够日志的团队 |

选型时先问三个问题：**代码能不能出域？补全量级多大？延迟 SLO 是多少？** 三个答案基本决定了 API / 自建 / 混合。

### 8.2 上线 checklist

1. **客户端**：debounce 80~150ms；`requestId` + `docVersion` + `cursorOffset` 三重校验；接受后作废在途请求；多光标/大段删除时抑制。
2. **FIM**：使用与权重匹配的 special token；确认 tokenizer 编码为单个 id；PSM/SPM 与训练一致；`stop` 包含 EOT 与 FIM token。
3. **上下文**：prefix 用「头 + 尾 + 语法边界」；suffix 保留闭合符；imports/类型/同文件符号必带；跨文件 top-k 有硬上限。
4. **预算**：用模型 tokenizer 计数；给输出留 300~600 token；不要塞满窗口；稳定内容在前、易变内容在后。
5. **延迟**：prefill 目标控制在 TTFT 预算内（示例 < 80ms）；输出限长；prefix cache 布局；按 session 做缓存亲和；交互池与批处理池隔离。
6. **后处理**：缩进对齐、括号配平、去重 suffix、丢弃明显不完整候选；能 parse 就 parse。
7. **过滤**：trigger/filter 模型控制 show rate；低置信度宁可不展示；提供用户开关。
8. **指标**：show/accept/character acceptance/retention/latency/cancel/undo 全套埋点；按语言与场景分层。
9. **评估**：离线回放做回归；线上 A/B 做因果；guardrail 包含延迟、撤销率、隐藏率。
10. **安全与降级**：代码上下文、检索片段、仓库文件（以及同一管线里的工具描述）都按不可信输入处理（注释/README 可能含注入）；密钥脱敏；公开代码匹配过滤；依赖走锁文件与白名单；模型超时/限流时静默不展示，「没有建议」优于「坏建议」。

---

## 9. 高频追问集

**Q1：补全为什么不做 agent loop？**
补全的交互是「人还在打字，等一个候选」，agent loop 的每一步都要观察、调工具、再推理，延迟是秒级到分钟级，和键入节奏不匹配。补全也不执行、不验证，没有「工具返回」可观察；它的循环是**人在循环**——Tab 接受、继续打字、Esc 拒绝。需要多步时应该升级到第③层 Coding Agent，而不是把 loop 塞进补全。

**Q2：补全模型为什么要单独训练，不直接复用聊天模型？**
聊天模型是 instruction-tuned 的长文生成器，直接做 FIM 会出现光标错位插入、复述 prefix、覆盖 suffix；它没有在「中间有 suffix」的分布上训练过。GitHub 2025 的博客明确说通用 chat 模型在 FIM 补全上表现不佳，必须用 span infilling、docstring/function 对、真实接受编辑去专门训练。再加上延迟与成本：补全请求量是对话的几十倍，必须用更小、更专的模型。

**Q3：用户不按 Tab 的样本能不能当负样本？**
不能直接当硬负样本。用户没按 Tab 可能是没看见、在思考、建议来得太慢、或者只是想自己写；把它一律标成「坏建议」会让模型变得保守、少出建议。合理做法是把它当**弱负样本**，并加入特征：展示时长、光标是否移动、之后输入了什么、是否按了 Esc、同一位置是否再次请求。GitHub 的客户端轻量模型就用「上一条是否被接受」这类上下文来抑制干扰性建议（GitHub 曾公开介绍），说明信号要用对，而不是简单二值化。

**Q4：FIM 的 PSM 和 SPM 怎么选？**
先看模型权重训练时用什么：训练 PSM 就用 PSM，训练 SPM 就用 SPM，混用会显著掉点。若两者都训练过（论文建议 50/50 联合训练），按场景选：PSM 更自然、生态默认多；SPM 让 prefix 紧挨生成点，且用户往 prefix 追加字符时 suffix 的 KV 缓存不失效，适合「持续在光标处打字」的补全。代价是 SPM 需要专门训练，且不是所有开源权重都支持。

**Q5：为什么 prefix 截断会导致「引用不存在的变量」？**
模型只能根据 prompt 里的内容推断作用域。声明被截掉后，它看到 `user.name` 但不知道 `user` 是什么，就会按训练分布编一个最可能的类型/来源；如果 suffix 里还有旧变量名，它会跟着旧名写。修复不是「让模型更聪明」，而是把声明、imports、类型定义放进上下文，并在接受前用语言服务/类型检查做一次 scope 校验。

**Q6：补全的延迟预算怎么拆？哪一段最值得优化？**
拆成 debounce、网络、排队、prefill、decode、渲染。最值得先优化的是 **prefill**：它随上下文长度增长，且补全的上下文经常是 2k~8k token；prefix cache、头+尾截断、减少检索片段通常能立刻降 30%~50%。其次是 **decode**：限制输出长度、用投机解码/量化。网络靠区域部署，排队靠隔离池与限流；debounce 是产品体验参数，不是越短越好。

**Q7：接受率越高越好吗？**
不是。接受率是「展示后」的条件概率，可以通过少展示、出短建议、迎合式扩写来抬高，但不代表开发者更高效。要成对看字符级接受率、retention、undo rate、latency 和下游任务时间；GitHub 2025 的博客也提醒，过度优化接受率会做出「纸面好看、开发者不开心」的体验。正确目标是「在可接受的打断成本下，最大化被接受且被保留的代码量」。

**Q8：跨文件补全和仓库级检索是什么关系？**
检索决定「喂什么」，窗口决定「一次能喂多少」。补全只消费 1~3 个高相关片段（符号定义、import、测试、最近编辑），有严格的 token 上限和毫秒级延迟要求；仓库级检索负责建索引、切分、召回、重排、多跳，服务对话和 Agent。补全不应该自己做重型 RAG，但应该复用检索层的短名单和符号索引。

---

## 10. 参考资料

- Bavarian, M., Jun, H., Tezak, N., Schulman, J., McLeavey, C., Tworek, J., Chen, M. (2022). *Efficient Training of Language Models to Fill in the Middle.* arXiv:2207.14255. <https://arxiv.org/abs/2207.14255>
- Leviathan, Y., Kalman, M., Matias, Y. (2023). *Fast Inference from Transformers via Speculative Decoding.* ICML 2023, PMLR 202. arXiv:2211.17192. <https://arxiv.org/abs/2211.17192>
- Kwon, W., Li, Z., Zhuang, S., Sheng, Y., Zheng, L., Yu, C. H., Gonzalez, J. E., Zhang, H., Stoica, I. (2023). *Efficient Memory Management for Large Language Model Serving with PagedAttention.* SOSP 2023. arXiv:2309.06180.
- GitHub Blog (2023-05-17). *How GitHub Copilot is getting better at understanding your code.*（FIM 带来约 10% 相对接受率提升；neighboring tabs 约 5%；靠缓存做到不增加延迟）<https://github.blog/2023-05-17-how-github-copilot-is-getting-better-at-understanding-your-code/>
- GitHub Blog (2023-06-27). *The economic impact of the AI-powered developer lifecycle and lessons from GitHub Copilot.*（约 93 万用户，平均接受率接近 30%）<https://github.blog/2023-06-27-the-economic-impact-of-the-ai-powered-developer-lifecycle-and-lessons-from-github-copilot/>
- GitHub Blog (2025-10-23). *The road to better completions: Building a faster, smarter GitHub Copilot with a new custom model.*（3× token/s、35% 延迟下降、12% 接受率提升、20% 更多被接受且保留字符；chat 模型 FIM 的四类问题）<https://github.blog/ai-and-ml/github-copilot/the-road-to-better-completions-building-a-faster-smarter-github-copilot-with-a-new-custom-model/>
- GitHub Blog (2025-11-25). *Evolving GitHub Copilot's next edit suggestions through custom model training.*（NES 的 shown/acceptance/hide 指标；缩短 prompt、增加 token caching）<https://github.blog/ai-and-ml/github-copilot/evolving-github-copilots-next-edit-suggestions-through-custom-model-training/>
- Cursor Blog (2025-01-13). *A New Tab Model.*（Fusion：服务端 p50 475ms → 260ms；上下文 5,500 → 13,000 token；每天 10 亿+ 编辑字符）<https://cursor.com/blog/tab-update>
- OpenAI (2024-10-01). *Prompt Caching in the API.* <https://openai.com/index/api-prompt-caching/>；OpenAI Cookbook, *Prompt Caching 101*（>10k token 的长 prompt 延迟最多降约 80%）<https://cookbook.openai.com/examples/prompt_caching101>
- OpenAI Developers Docs. *Prompt Caching.*（1,024 token 最小长度、前缀精确匹配、缓存按机器隔离）<https://developers.openai.com/api/docs/guides/prompt-caching>
- Anthropic Docs. *Prompt Caching.*（按模型 512~4,096 token 最小长度，截至 2026-11；读约 0.05×~0.1×、写约 1.25×~2×，按模型/TTL；最多 4 个断点）<https://platform.claude.com/docs/en/build-with-claude/prompt-caching>
- vLLM Docs. *Automatic Prefix Caching.*（按 block 哈希，哈希覆盖前缀全部 token；只缓存完整 block）<https://docs.vllm.ai/en/latest/features/automatic_prefix_caching/>
- Ziegler, A., Kalliamvakou, E., Li, X. A., Rice, A., Rifkin, D., Simister, S., Sittampalam, G., Tworek, J. (2022). *Productivity Assessment of Neural Code Completion.* MAPS 2022；*Control Models for In-IDE Code Completion.* arXiv:2601.20223 (2026)。（后者：trigger/filter 可省约 20% 推理请求）
- 兄弟专题：[大模型如何写代码](llm-fundamentals-for-coding.md)、[仓库级检索与代码 RAG](repo-retrieval-and-rag.md)、[Coding Agent 原理](coding-agents.md)

> 说明：产品数字均来自上述官方博客/文档，标注了发布日期；模型代际更新很快，OpenAI/Anthropic 的缓存最小长度与计价倍率以接入当天文档为准。论文结论以 arXiv/ICML 原文为准；未给出处的内容为工程经验，不应当作厂商承诺。

---

## 11. 附：一页速记

**定位**
1. 四层：①代码补全 ②对话式改写 ③编码智能体 ④流水线级（事件触发 + 队列 + 编排 + 门禁）；补全只做第①层，单点、低延迟、无验证。
2. 补全 = FIM 训练 + 上下文拼接 + 低延迟服务；它的验证器是人按不按 Tab。
3. 跨文件重构、需要运行验证、最新 API、大段删除、安全敏感代码，都不该只靠补全。

**链路**
4. 键入 → debounce → 上下文 → 推理 → 流式 → ghost text → Tab → 下一次请求。
5. 竞态靠三重校验：`requestId` + `docVersion` + `cursorOffset`；取消是尽力而为，客户端必须丢弃过期结果。
6. 接受后文档版本跳变，作废所有在途请求；多光标/大段删除要抑制。

**FIM**
7. 普通 AR 只续写 prefix，会重复 prefix、覆盖 suffix；FIM 把文档切成 prefix/suffix/middle，让模型先读 suffix 再生成 middle。
8. PSM = prefix→suffix→middle；SPM = suffix→prefix→middle。训练什么排列，推理就用什么排列。
9. 样本：FIM rate 0.5（50%~90% 可）、字符级随机切、context-level、PSM+SPM 联合、保留 AR 样本、EOT 收尾、三段都算 loss。
10. 推理：`<fim_prefix>P<fim_suffix>S<fim_middle>`；stop 要含 EOT 与 FIM token；低温度、限长、后处理对齐缩进。

**上下文**
11. 先保证「能编译的最小上下文」：imports、类型、当前函数；再按相关性加检索。
12. prefix 用「头 + 尾 + 语法边界」；suffix 保留闭合符；跨文件只取 1~3 段、每段 200~400 token。
13. 检索决定喂什么，窗口只决定一次能喂多少；长上下文 ≠ 长程可靠。
14. 稳定内容在前、易变内容在后；检索排序确定；prompt 里不放时间戳/requestId。

**延迟**
15. 预算：debounce + 网络 + 排队 + prefill + decode + 渲染；补全盯 TTFT 100~300ms、P95 < 700ms。
16. prefix cache 只匹配从头开始的最长公共前缀；vLLM 按 block 哈希，一个 token 不同后面全重算；OpenAI 最小 1,024 token；Anthropic 用显式断点。
17. 提速手段：小模型、限长、prefix cache、投机解码（2~3×，Leviathan 2023）、量化、蒸馏、级联。
18. 尾延迟靠 chunked prefill、隔离池、限流/trigger 模型、缓存亲和；补全模型小是延迟/成本/批量共同决定的。

**质量**
19. 指标成对看：acceptance × character acceptance × retention × latency；30% 接受率是常态。
20. 接受率可以被「少展示、出短建议、迎合扩写」抬高；过度优化会做出纸面好看、开发者不开心的体验。
21. 离线回放测「同 prompt 是否更好」，线上 A/B 测「用户是否更愿意用」；用户不按 Tab 是弱负样本，不是硬负样本。

**一句话**
> 补全工程的所有取舍，最终都落到同一句话：**在几百毫秒内，用模型真正见过的 FIM 格式，把最相关的一小段上下文喂进去，并且在用户下一次按键时果断丢弃过期答案。**

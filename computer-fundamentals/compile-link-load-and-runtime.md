# 编译、链接与装载：从源码到进程地址空间

> 一句话概括：一条 `gcc hello.c && ./a.out` 背后是四份彼此独立的契约——**编译期**把源码变成带符号引用的可重定位目标文件，**链接期**把符号引用与定义配对并改写地址，**装载期**由内核与动态链接器把段映射进地址空间、补上最后的地址，**运行期**才由调用约定在栈上完成真正的函数调用；把这四段的分界想清楚，`undefined reference`、`duplicate symbol`、`version 'GLIBC_2.xx' not found` 这些"玄学"就都能落到具体环节。

预计阅读时间：大约 85 分钟

所属主题：[计算机基础常见面试题总结](summary.md)

本文以 **GCC 14 / Clang 18、glibc 2.39+、ELF gABI、System V AMD64 ABI、Linux 6.x** 为基线，示例面向 x86-64 Linux；macOS 的 Mach-O/ld64 与本文概念同构但格式不同，只在必要处标注。类加载、模块加载等运行时话题只做对比，不重复已有专题。

---

## 0. 阅读路线

| 读者 | 建议章节 | 关注点 |
| --- | --- | --- |
| 初级 / 刚学 C/C++ | 1、2.1~2.4、5.1、6.1 | 一条命令里发生了什么、`.o` 里有什么、程序怎么跑起来 |
| 中级 / 日常开发 | 2.5~2.7、3、4.1~4.4、8 | 链接错误怎么定位、`-fPIC` 为什么必须、库找不到怎么办 |
| 高级 / 准备面试 | 3.1、4.2~4.7、5.3~5.5、6.2~6.5 | 重定位与 GOT/PLT、装载时序、ASLR 与栈帧 |
| 资深 / 做架构与选型 | 4.8、7、9 | 静态 vs 动态、musl/Alpine、ABI 与供应链边界 |

| # | 章节 | # | 章节 |
| --- | --- | --- | --- |
| 1 | 工具链全景 | 7 | 语言运行时对比 |
| 2 | 目标文件与 ELF | 8 | 排查与实践 |
| 3 | 静态链接 | 9 | 边界 |
| 4 | 动态链接 | 10 | 高频追问集 |
| 5 | 装载与运行 | 11 | 参考资料 |
| 6 | 函数调用与栈帧 | 附 | 一页速记 |

---

## 1. 工具链全景：四段流水线与三个时间点

### 1.1 一条 `gcc` 命令里的五个程序

**结论**：`gcc` 只是**驱动器（driver）**，它按后缀与选项依次调用预处理器、编译器、汇编器和链接器；理解四个阶段的输入输出，是后面所有排错的地图。

```mermaid
flowchart LR
    A["hello.c"] --> B["cpp / clang -E<br/>预处理"]
    B --> C["hello.i"]
    C --> D["cc1 / clang -cc1<br/>编译：IR + 优化"]
    D --> E["hello.s"]
    E --> F["as / 集成汇编器<br/>汇编"]
    F --> G["hello.o<br/>ET_REL"]
    G --> H["ld / lld / collect2<br/>链接"]
    C1["crt1.o crti.o crtbegin.o<br/>libc.so / libgcc"] --> H
    C2["libfoo.a<br/>按需抽取成员"] --> H
    H --> I["a.out<br/>ET_EXEC 或 ET_DYN"]
```

```text
$ gcc -v hello.c
 /usr/lib/gcc/x86_64-linux-gnu/14/cc1 -quiet hello.c -o /tmp/ccX1.i ...
 as -v --64 -o /tmp/ccY2.o /tmp/ccX1.s
 /usr/lib/gcc/x86_64-linux-gnu/14/collect2 -plugin liblto_plugin.so \
   -dynamic-linker /lib64/ld-linux-x86-64.so.2 ... -lc ...
```

| 阶段 | 输入 → 输出 | 实际程序 | 常见错误 |
| --- | --- | --- | --- |
| 预处理 | `.c` → `.i` | `cc1 -E`（Clang 同） | 头文件找不到、宏展开不符预期 |
| 编译 | `.i` → `.s` | `cc1` / `-cc1` | 语法/类型错误、模板实例化失败 |
| 汇编 | `.s` → `.o` | `as`（Clang 默认内置） | 内联汇编约束错误、非法指令 |
| 链接 | `.o` + 库 → 可执行文件 | `collect2` → `ld` / `lld` | undefined reference、duplicate symbol |

`-E`/`-S`/`-c` 就是在这条链上"截断"。交叉编译只换驱动器前缀（`aarch64-linux-gnu-gcc`），流水线形状不变，但产物 `e_machine` 变了。

### 1.2 预处理：文本替换，不理解类型

预处理器只做四类事：`#include` 递归展开、宏替换（对象宏/函数宏）、条件编译（`#if/#ifdef`）、少量指令（`#pragma`、`#line`、`#error`）。它不认识 C 语法，也不做类型检查。

```bash
gcc -E -P demo.c | wc -l     # 展开后行数（-P 去掉行号标记）
gcc -H -c demo.c 2>&1 | head # 打印头文件包含树
gcc -M demo.c                # 生成 make 依赖规则
```

易踩的点：`#include "x.h"` 先在当前目录找再走 `-I`，`<>` 直接走 `-I` 与系统目录；宏是文本替换，`#define SQR(x) ((x)*(x))` 遇到 `SQR(i++)` 会自增两次；头文件保护用 `#ifndef/#define/#endif` 或 `#pragma once`；`__FILE__`/`__LINE__`/`__DATE__` 在预处理期确定，`__func__` 则是编译器生成的静态字符串。**边界**：预处理是"复制粘贴"，头文件越大编译越慢；前置声明、PCH、C++20 Modules 都在解决这个问题，但 modules 会改变构建模型，不是无痛替换。

### 1.3 编译：IR、优化级别与 SSA

**结论**：编译器先把源码降成**与机器无关的 IR**，在 IR 上做大部分优化，再降成机器码。GCC 走 `GENERIC → GIMPLE(SSA) → RTL`，Clang 走 `AST → LLVM IR(SSA) → SelectionDAG/MIR`。

**SSA（静态单赋值）**：每个变量只赋值一次，多次赋值拆成新版本，控制流汇合处用 `phi` 合并。好处是 def-use 链显式，常量传播、死代码消除、公共子表达式消除、寄存器分配都变成图上的局部运算；代价是 IR 变大，出 SSA 要插 φ 和重命名。

```c
int f(int x) { int y = 1; if (x > 0) y = 2; return x + y; }
// SSA: y.1 = 1; if (x>0) y.2 = 2 else y.3 = y.1; y.4 = phi(y.2, y.3); return x + y.4
```

| 选项 | 大致内容 | 适用 |
| --- | --- | --- |
| `-O0`/`-Og` | 不优化或只做不损害调试的优化 | 开发期定位逻辑 |
| `-O1` | DCE、常量折叠、简单内联 | 编译速度敏感 |
| `-O2` | 指令调度、循环优化、向量化（GCC 12+ 含 `-ftree-vectorize`） | **生产默认** |
| `-O3` | 更激进展开、跨函数优化、更多向量化 | 计算密集、可接受膨胀 |
| `-Os`/`-Oz` | 以体积为目标，关闭膨胀型优化 | 嵌入式、冷启动敏感 |
| `-Ofast` | `-O3` + `-ffast-math`（放松 IEEE） | 数值模拟，**不可用于严格浮点** |

**边界**：优化会暴露未定义行为——有符号溢出、越界、空指针在 `-O0` 下"看着正常"，`-O2` 下可能被折叠成任意结果。另一个坑是调试：`-O2 -g` 下变量常显示 `<optimized out>`，因为值只在寄存器里甚至已被常量替换。

### 1.4 汇编与链接：从文本到可重定位

汇编器把助记符翻译成机器码，同时**保留符号与重定位信息**：遇到 `call printf` 时它不知道填什么地址（`printf` 在别的目标文件/共享库里），于是生成一条 `R_X86_64_PLT32` 记录，位置留 0，等链接器填。这就是 `.o` 与最终产物的本质区别：`.o` 里到处是"待填的坑"。链接由 `collect2` 调 `ld` 完成，核心只有两个动作：**符号解析**（每个未定义符号找到唯一合法定义）与**重定位**（按重定位表把坑填上）。第 3 章展开。

### 1.5 GCC 与 Clang/LLVM

| 维度 | GCC | Clang/LLVM |
| --- | --- | --- |
| 架构 | 前端共享 GIMPLE，后端按目标 | 统一 LLVM IR，前端 Clang，优化/后端复用 |
| IR | GIMPLE（SSA）+ RTL | LLVM IR（SSA，typed） |
| 汇编器/链接器 | 外挂 `as`；`ld`/`gold`/`mold` | 集成汇编器；常用 `lld`（`-fuse-ld=lld`） |
| LTO | `-flto` + `liblto_plugin`，GIMPLE 字节码 | `-flto`（full）/`-flto=thin`，LLVM bitcode |
| 生态 | GNU 工具链、内核、发行版默认 | Apple 平台、Android NDK、静态分析工具 |

LLVM 的三段式让**同一份 IR 被不同前端产出、被不同后端消费**，这是 `clang -emit-llvm`、跨语言 LTO、IR 级工具（`opt`、`llc`、sanitizer）的基础。**边界**：两者产出的 ELF 与 ABI 相同，可以混合链接；但 LTO 的 IR 格式不兼容，GCC 的 `-flto` 产物不能交给 Clang。C++ 的异常/RTTI/标准库也有差异（见第 9 章）。

### 1.6 编译期 / 链接期 / 运行期

| 事情 | 发生在 | 说明 |
| --- | --- | --- |
| 宏展开、`#include` | 编译期（预处理） | 纯文本 |
| `sizeof`、`constexpr`、模板实例化 | 编译期 | 类型系统内求值 |
| `inline` 是否被采纳 | 编译期（同 TU）/ 链接期（LTO） | 只是建议 |
| 符号解析、重定位 | 链接期 | 静态链接在此完成 |
| 动态库符号绑定 | 运行期（装载或首次调用） | 懒绑定见 4.3 |
| `dlopen`/`dlsym`、JIT | 运行期 | 链接器不参与 |
| IFUNC 解析 | 装载期 | glibc 的 `memcpy` 按 CPU 选实现 |

典型追问："`inline` 在哪个阶段展开？"——**语义上由编译器决定，`inline` 只是提示**；同 TU 内由编译器展开，跨 TU 需要 LTO 或头文件里给定义（`static inline`），否则链接期只看到一个普通符号。

---

## 2. 目标文件与 ELF：链接器与装载器看到的两套视图

### 2.1 三类目标文件

**结论**：ELF 用 `e_type` 区分"半成品""成品""可共享的成品"，区别不在内容格式，而在**地址是否已确定、是否可被其他模块引用**。

| 类型 | `e_type` | 谁产生 | 地址 | 能否直接运行 | 典型后缀 |
| --- | --- | --- | --- | --- | --- |
| 可重定位目标 | `ET_REL` | 编译器/汇编器 | 段内偏移从 0 开始，未定 | 否 | `.o` |
| 可执行目标 | `ET_EXEC` | 静态链接器 | **绝对虚拟地址已定**（如 `0x400000`） | 是 | `a.out` |
| 共享目标 | `ET_DYN` | `-shared` / `-pie` | 位置无关，装载时加基址 | `.so` 否；PIE 是 | `.so`、PIE |
| 核心转储 | `ET_CORE` | 内核 | — | 否 | `core` |

**PIE 的本质**：现代发行版默认的"可执行文件"其实是 `ET_DYN`——和 `.so` 一样位置无关，只是多了 `PT_INTERP` 指向动态链接器并有入口点。`readelf -h` 的关键行：

```text
  Class:                             ELF64
  Data:                              2's complement, little endian
  Type:                              DYN (Position-Independent Executable file)
  Machine:                           Advanced Micro Devices X86-64
  Entry point address:               0x1060
  Number of program headers:         13
```

括号里的 "Position-Independent Executable file" 是判断 PIE 最快的标志。

### 2.2 两套视图：section 与 segment

**结论**：**链接器按 section 工作，装载器按 segment 工作**。section 是"按内容分类"的逻辑单位（代码、只读数据、符号表、重定位表），segment 是"按权限与映射"的物理单位（一个 `PT_LOAD` 可含多个 section）。两者由 section header 与 program header 分别描述，不一一对应。

```mermaid
flowchart TB
    subgraph F["磁盘上的 ELF 文件"]
        EH["ELF header<br/>e_type / e_entry / e_phoff / e_shoff"]
        PH["Program header table<br/>装载视图：PT_LOAD / PT_INTERP / PT_DYNAMIC"]
        S1[".text 可执行指令"]
        S2[".rodata 只读常量"]
        S3[".data 已初始化可写数据"]
        S4[".bss 未初始化数据<br/>SHT_NOBITS，不占文件空间"]
        S5[".symtab / .strtab<br/>不参与装载"]
        S6[".rela.text / .rela.dyn<br/>链接期或装载期消费"]
        SH["Section header table<br/>链接视图"]
    end
    subgraph M["进程地址空间"]
        M1["r-xp 代码段"]
        M2["r--p 只读段"]
        M3["rw-p 数据段（含 .bss 零页）"]
    end
    PH -->|"p_offset / p_vaddr 映射"| M1
    S1 -.-> M1
    S2 -.-> M2
    S3 -.-> M3
    S4 -.-> M3
    S5 -.->|"strip 后消失"| X["不映射"]
    S6 -.->|"动态链接时由 ld.so 消费"| M3
```

| Section | 类型 | 内容 | 运行时 |
| --- | --- | --- | --- |
| `.text` | `PROGBITS` + `AX` | 机器指令 | `r-xp`，多进程共享 |
| `.rodata` | `PROGBITS` + `A` | 字符串字面量、`const` 全局、跳转表 | `r--p` |
| `.data` | `PROGBITS` + `WA` | 已初始化的非零全局/静态变量 | `rw-p`，私有（COW） |
| `.bss` | `NOBITS` + `WA` | 未初始化/零初始化全局变量 | 只占内存不占文件，映射零页 |
| `.symtab`/`.strtab` | `SYMTAB`/`STRTAB` | 全量符号表与字符串表 | **不装载**，可 strip |
| `.dynsym`/`.dynstr` | `DYNSYM`/`STRTAB` | 动态链接所需符号 | `ld.so` 读取 |
| `.rela.text`/`.rela.dyn` | `RELA` | 重定位记录（带显式 addend） | 链接期/装载期消费 |
| `.dynamic` | `DYNAMIC` | `DT_NEEDED`、`DT_SONAME`、`DT_RUNPATH` | `ld.so` 的配置清单 |
| `.plt`/`.got`/`.got.plt` | `PROGBITS` | 跳转桩与全局偏移表 | 见第 4 章 |
| `.init_array`/`.fini_array` | `INIT_ARRAY` | 构造函数/析构函数指针数组 | `ld.so` 与 libc 调用 |

`readelf -SW` 的关键行（PIE + 默认安全选项）：

```text
  [Nr] Name              Type            Address          Off    Size   ES Flg
  [ 1] .interp           PROGBITS        0000000000000318 000318 00001c 00   A
  [11] .rela.plt         RELA            0000000000000608 000608 000018 18  AI
  [15] .plt.sec          PROGBITS        0000000000001050 001050 000010 10  AX
  [16] .text             PROGBITS        0000000000001060 001060 000185 00  AX
  [23] .dynamic          DYNAMIC         0000000000003dc8 002dc8 0001f0 10  WA
  [27] .bss              NOBITS          0000000000004010 003010 000008 00  WA
```

三个细节：`.bss` 的 `Type=NOBITS`，不占文件字节（`Off` 列只是 section header 记录的位置，没有对应数据），装载时由内核给零页，所以"一万个未初始化全局变量不会让二进制变大"；`.symtab` 的 `Address=0` 且不参与装载，`strip` 删掉后程序照跑但 `nm`/`gdb` 没有静态符号；`.plt.sec` 是 CET/IBT 的产物，`-fcf-protection` 默认开启后 PLT 被拆成跳板 + 带 `endbr64` 的真正入口。

### 2.3 程序头：装载器的说明书

**结论**：内核与 `ld.so` 只看 program header。`PT_LOAD` 决定映射哪段、什么权限，`PT_INTERP` 决定谁来接着干活，`PT_DYNAMIC` 指向动态链接元数据。

```text
  Type           Offset   VirtAddr           PhysAddr           FileSiz  MemSiz   Flg Align
  INTERP         0x000318 0x0000000000000318 0x0000000000000318 0x00001c 0x00001c R   0x1
      [Requesting program interpreter: /lib64/ld-linux-x86-64.so.2]
  LOAD           0x000000 0x0000000000000000 0x0000000000000000 0x000628 0x000628 R   0x1000
  LOAD           0x001000 0x0000000000001000 0x0000000000001000 0x0001f5 0x0001f5 R E 0x1000
  LOAD           0x002000 0x0000000000002000 0x0000000000002000 0x0000f4 0x0000f4 R   0x1000
  LOAD           0x002db8 0x0000000000003db8 0x0000000000003db8 0x000258 0x000260 RW  0x1000
  GNU_STACK      0x000000 0x0000000000000000 0x0000000000000000 0x000000 0x000000 RW  0x10
  GNU_RELRO      0x002db8 0x0000000000003db8 0x0000000000003db8 0x000248 0x000248 R   0x1
```

| 段 | 作用 | 注意点 |
| --- | --- | --- |
| `PT_INTERP` | 动态链接器路径 | 静态可执行文件没有这一项 |
| `PT_LOAD` | 需要映射的段 | 只读头、代码 `R E`、只读数据 `R`、可写数据 `RW` |
| `PT_DYNAMIC` | `.dynamic` 的位置 | 里面是 `DT_*` 数组 |
| `PT_NOTE`/`PT_GNU_PROPERTY` | 构建 ID、CET 属性 | `build-id` 用于符号服务器；决定影子栈 |
| `PT_GNU_EH_FRAME` | 异常展开表 | C++ 异常、`backtrace` 用 |
| `PT_GNU_STACK` | 栈是否可执行 | `RW` 即 NX 生效 |
| `PT_GNU_RELRO` | 重定位后只读区域 | `-z relro` 的落点 |

**边界**：`p_align` 必须是页大小整数倍，`p_vaddr` 与 `p_offset` 必须模 `p_align` 同余，否则内核无法按页映射；链接器默认满足，手写链接脚本时容易破坏。

### 2.4 符号表：链接的"地址簿"

**结论**：符号表把"名字"映射到"section 内偏移/地址 + 类型 + 绑定 + 可见性"。链接器的全部工作可以概括为：**给每个未定义符号找一个定义，并按重定位表改写引用点**。

| 字段 | 含义 |
| --- | --- |
| `st_name` | 名字在 `.strtab`/`.dynstr` 中的偏移 |
| `st_info` | 高 4 位 binding（LOCAL/GLOBAL/WEAK），低 4 位 type（NOTYPE/OBJECT/FUNC/SECTION/GNU_IFUNC） |
| `st_other` | 可见性（DEFAULT/HIDDEN/PROTECTED/INTERNAL） |
| `st_shndx` | 所在 section；`SHN_UNDEF`=未定义，`SHN_ABS`=绝对，`SHN_COMMON`=公共块 |
| `st_value` | `.o` 里是段内偏移；可执行文件里是虚拟地址 |

```text
$ nm demo.o
0000000000000000 T add
0000000000000010 t helper          # static，局部符号
0000000000000020 W weak_fn         # 弱符号
0000000000000000 B counter         # .bss 内偏移，与 .text 各自从 0 起
                 U printf          # 未定义，等链接器
```

（节选；偏移是各符号在其 section 内的偏移，`.text` 与 `.bss` 各自从 0 起算，因此 `add` 与 `counter` 同为 0 并不冲突。）

| 字母 | 含义 | 字母 | 含义 |
| --- | --- | --- | --- |
| `T`/`t` | 全局/局部代码（.text） | `U` | 未定义 |
| `D`/`d` | 已初始化数据（.data） | `W`/`w` | 弱符号 |
| `B`/`b` | 未初始化数据（.bss） | `V`/`v` | 弱对象 |

`.symtab` 与 `.dynsym` 的分工：前者服务静态链接器与调试器，含全部符号（local/FILE/SECTION），不装载、可 strip；后者服务 `ld.so`，只含跨模块解析所需符号，位于只读段，**不能 strip**。`nm` 里 `R`/`r` 是只读数据，`C` 是 COMMON；`readelf -sW` 还能看到版本后缀，如 `printf@GLIBC_2.2.5`。

### 2.5 强弱符号、COMMON 与 `static`

| 场景 | 链接器行为 |
| --- | --- |
| 一个强定义 + 任意多个弱定义 | 选强定义，弱的被忽略 |
| 多个强定义 | **duplicate symbol**（`--allow-multiple-definition` 不建议） |
| 只有弱定义 | 选其中一个（通常先遇到的） |
| 只有弱声明（`weak` + `U`） | 解析为地址 0，**调用前必须判空** |
| 无定义（普通 `U`） | undefined reference |

```c
__attribute__((weak)) int vendor_feature(void);   // 可选功能：没实现就退化
if (vendor_feature) vendor_feature();
```

**COMMON 的历史坑**：C 的暂定定义（`int x;` 无初值）早期进 `SHN_COMMON`，链接器把多个合并成一块。GCC 10 起默认 `-fno-common`，这类定义直接进 `.bss` 且成为强符号，于是"两个 `.c` 都写 `int x;`"从静默合并变成 duplicate symbol——老项目升级编译器时最常见的链接错误之一。

**`static` 的链接属性**：把符号降为 `STB_LOCAL`，只在本目标文件可见。两个 `.c` 各写一个 `static void helper()` 不冲突；头文件里的 `static` 函数每个 TU 一份副本（代码膨胀，但内联友好）。**边界**：弱符号 + 静态库有经典陷阱——**未定义的弱引用不触发归档成员抽取**，因为弱引用允许解析为 0；需要 `-Wl,--undefined=foo` 或把该 `.o` 直接列在命令行上。

### 2.6 C++ name mangling 与 `extern "C"`

**结论**：C++ 允许重载、命名空间、模板，符号名必须编码参数类型才能唯一；这套编码叫 **mangling**，Linux/macOS 用 Itanium C++ ABI，MSVC 用另一套。

```bash
$ nm -C demo.o
0000000000000000 T math::add(int, int)
$ nm demo.o
0000000000000000 T _ZN4math3addEii
```

`_ZN4math3addEii` 的读法：`_Z` 前缀 → `N` 嵌套名 → `4math` → `3add` → `E` 结束 → `i`/`i` 两个 `int`。`_Z3fooi` 就是 `foo(int)`，`c++filt` 或 `nm -C` 可还原。

`extern "C"` 的作用**只是关闭 mangling**，让 C 代码按 `foo` 找到符号；它不改变调用约定（x86-64 上 C 与 C++ 本来一致），也不改变类型系统：

```cpp
#ifdef __cplusplus
extern "C" {
#endif
int api_init(const char *cfg);   // 导出为 api_init，而不是 _Z8api_initPKc
#ifdef __cplusplus
}
#endif
```

**边界**：`extern "C"` 的函数不能重载；`dlsym` 只能按 mangled 名查找；不同编译器 mangling 不同（MSVC 的 `?add@math@@YAHHH@Z`），跨编译器只能走扁平 C ABI；模板/`std::string` 进入签名后名字很长，且与标准库 ABI 绑定（见 9.1）。

### 2.7 `inline`、LTO 与跨 TU 优化

**结论**：`inline` 有两个互不相干的含义——**优化建议**（"尽量展开"）和**链接属性**（允许多个 TU 出现同一定义而不违反 ODR）。编译器可以无视前者，但必须遵守后者。`inline` 头文件中是弱/COMDAT、多份定义合并；`static inline` 是内部链接、每 TU 一份；`always_inline` 强制展开但仍受链接属性约束。`-O0` 下 `inline` 基本不展开（便于调试），`-O2` 下由成本模型决定。

**LTO** 把优化推迟到链接期，让链接器看到所有 TU 的 IR，从而跨文件内联、常量传播、死代码消除：

```bash
gcc -O2 -flto=auto -ffat-lto-objects -c a.c b.c
gcc -O2 -flto=auto a.o b.o -o app
```

GCC 的 LTO 产物是 GIMPLE 字节码（`.gnu.lto_*`），链接时由 `liblto_plugin` 重新编译；Clang 分 full LTO 与 ThinLTO（`-flto=thin`），后者按模块摘要并行优化，适合大项目。**边界**：LTO 增加链接时间与内存；编译器之间 IR 不兼容；混合 `-flto` 与普通 `.o` 会退化为部分 LTO。另一个隐蔽点是**语义介入**：默认共享库内的全局函数调用可被外部同名符号覆盖，编译器因此不敢内联，`-fno-semantic-interposition` 放开这一点但会破坏 `LD_PRELOAD` 预期（见 4.6）。

---

## 3. 静态链接：符号解析、重定位与归档抽取

### 3.1 两件事：符号解析与重定位

**结论**：静态链接 = 把多个 `ET_REL` 的 section 拼成 `ET_EXEC`/`ET_DYN`，同时**给每个符号分配最终地址**、**按重定位表改写引用点**。`Elf64_Rela` 有三个字段：`r_offset`（要改的位置）、`r_info`（符号索引 + 类型）、`r_addend`（加数）。

| 类型 | 含义 | 典型来源 |
| --- | --- | --- |
| `R_X86_64_64` | 绝对 64 位地址 | `long p = &x;`（非 PIC） |
| `R_X86_64_PC32` | 相对当前指令的 32 位偏移 | 访问全局变量、`lea` 取地址 |
| `R_X86_64_PLT32` | 相对 PLT 的 32 位偏移 | `call func`（默认走 PLT） |
| `R_X86_64_GOTPCREL` | 相对 GOT 项的偏移 | `-fPIC` 下访问全局 |
| `R_X86_64_GLOB_DAT` | 动态：填 GOT 项 | 动态链接 |
| `R_X86_64_JUMP_SLOT` | 动态：填 PLT 的 GOT 项 | 懒绑定 |
| `R_X86_64_RELATIVE` | 动态：基址 + addend | PIE/`.so` 内的指针 |
| `R_X86_64_IRELATIVE` | 动态：调用 resolver | IFUNC |

```text
$ readelf -rW demo.o
  Offset          Info           Type           Sym. Value    Sym. Name + Addend
0000000000000015  000c00000004 R_X86_64_PLT32    0000000000000000 puts - 4
000000000000002a  000a00000002 R_X86_64_PC32     0000000000000000 .rodata - 4
```

为什么 `PLT32` 的 addend 是 `-4`？x86 的相对跳转从**下一条指令**算起，而重定位基准是**当前字段的地址**；`call` 的 rel32 字段后面还有 4 字节，补 `-4` 抵消。这是读反汇编时最常见的困惑。**边界**：重定位只能改指令里的立即数/偏移，不能改变指令长度；函数地址超出 ±2GB 时 `PC32`/`PLT32` 溢出，需要 `-mcmodel=medium/large` 或 `-fPIC`，`R_X86_64_32` 在地址超过 4GB 时报 `relocation truncated to fit`。

### 3.2 `.a`：一堆 `.o` 的归档

静态库是 `ar` 格式的归档（多个 `.o` + 符号索引），链接器**不会**把整个库塞进产物，而是按需抽取：

```bash
ar rcs libmath.a add.o mul.o   # r 插入、c 创建、s 写索引
ar t libmath.a                 # 列出成员
nm -s libmath.a                # 打印归档符号索引
```

抽取算法：维护"未定义符号集合 `U`"；从左到右扫描命令行；遇到 `.o` 无条件加入并更新 `U`；遇到 `.a` **反复扫描成员**，只要某成员的定义能填充 `U` 就拉进来，直到一轮没有新成员；扫描结束 `U` 非空 → undefined reference。**关键性质**：抽取是**单向、不可回退**的，一个成员一旦被跳过，后面再出现对它的引用也不会回头拉它——这就是链接顺序问题的根源。

### 3.3 链接顺序陷阱与 `--start-group`

**结论**：库的排列必须满足"**使用者在前，被使用者在后**"。链接器从左到右处理，后面的库无法回头满足前面已经处理完的未定义符号。

```bash
# liba.a 里的 a.o 调用 libb.a 里的 b()
gcc main.o -la -lb     # ✅ -la 引入对 b 的未定义，-lb 时满足
gcc main.o -lb -la     # ❌ -lb 时无人引用 b，成员不被抽取；到 -la 时 b 已错过
```

典型报错 `undefined reference to 'b'`，但 `nm libb.a | grep b` 明明有 `T b`。三种解法：调整顺序（依赖图复杂时难维护）、`-Wl,--start-group -la -lb -lc -Wl,--end-group`（组内反复扫描，链接变慢）、合并库（产物变大、符号冲突）。`--whole-archive` 是另一类需求：**强制拉入全部成员**，用于"靠静态初始化注册"的库（插件注册表、测试框架、`__attribute__((constructor))`）：

```bash
gcc main.o -Wl,--whole-archive -lregistry -Wl,--no-whole-archive -o app
```

**边界**：`--start-group` 只解决组内循环，组外的库仍需正确排序；`--whole-archive` 会拉入未使用的目标文件，可能引入重复符号与无用初始化。

### 3.4 静态链接的代价

**体积**：hello world 动态约 16 KB，静态（glibc）约 700 KB~1 MB，因为要带上 libc 用到的部分、crt 启动代码与 libgcc；`-ffunction-sections -fdata-sections -Wl,--gc-sections` 能回收未引用函数，但对 libc 效果有限。

**glibc 静态化的功能缺陷**：NSS（`getpwnam`、`getaddrinfo`）依赖运行时 `dlopen` 加载 `libnss_*.so`，静态链接后无法 `dlopen`，行为退化为内置子集；`dlopen` 本身要求所加载 `.so` 与静态 libc 严格匹配；locale/iconv 依赖外部数据。GCC 会直接警告：

```text
warning: Using 'getaddrinfo' in statically linked applications requires at runtime
the shared libraries from the glibc version used for linking
```

**许可证**：glibc 是 LGPL-2.1，静态链接属于"结合工作"，分发二进制时需提供**可重新链接的目标文件**（LGPL 第 6 条）；musl 是 MIT，没有这个约束。**安全更新**：静态二进制把 libc 漏洞版本冻结在产物里，CVE 爆发必须重新编译分发。**结论**：静态链接适合"单文件分发、无 NSS 依赖、可控构建"（CLI、`FROM scratch`、Go/Rust），不适合依赖系统认证/DNS/locale 的通用服务。

---

## 4. 动态链接：PIC、GOT/PLT、版本与查找路径

### 4.1 `.so` 与 PIC：为什么代码段能共享

**结论**：多个进程共享同一个 `.so` 的**代码页**，前提是代码里没有"装载时才确定"的绝对地址。PIC 用 **RIP 相对寻址 + GOT 间接**把绝对地址挪进可写数据段，代码段只读、可共享。

```asm
# 非 PIC：绝对地址，装载时改写代码页 → 无法共享
    mov  $0x404020, %edi
    call 0x401030
# PIC：RIP 相对 + GOT
    mov  counter@GOTPCREL(%rip), %rax
    call puts@PLT
```

| 选项 | 含义 | 用途 |
| --- | --- | --- |
| `-fpic` | 小模式 PIC，GOT 大小受限 | 一般共享库 |
| `-fPIC` | 大模式 PIC，无 GOT 限制 | **共享库标准选择** |
| `-fPIE`/`-pie` | 位置无关可执行文件 | 发行版默认 |
| `-fno-pic` | 绝对地址 | 内核、固件、固定地址场景 |

**代价**：每次访问全局变量/函数多一次间接；GOT 是每进程私有可写页；非 PIC 的 `.so` 需要 `TEXTREL`（装载时 `mprotect` 成可写再改回），既慢又无法共享，现代工具链默认拒绝（`-z text`）。**边界**：PIC 会阻止某些地址优化，但对性能极致敏感的内核/嵌入式仍用非 PIC + 固定地址。

### 4.2 GOT 与 PLT

**机制**：**GOT** 是数据段里的指针表，每项存一个外部符号的最终地址；**PLT** 是代码段里的跳转桩，`call foo@plt` 先到桩，桩再 `jmp *GOT[n]`。

```text
0000000000001030 <puts@plt>:
    1030: ff 25 e2 2f 00 00   jmp    *0x2fe2(%rip)   # GOT[puts]
    1036: 68 00 00 00 00      push   $0x0            # 重定位索引
    103b: e9 e0 ff ff ff      jmp    1020 <PLT0>     # 去解析器
0000000000001020 <PLT0>:
    1020: ff 35 ca 2f 00 00   push   GOT+8(%rip)     # link_map
    1026: ff 25 cc 2f 00 00   jmp    *GOT+16(%rip)   # _dl_runtime_resolve
```

`GOT[0]` 是 `.dynamic` 地址，`GOT[1]` 是 `link_map`，`GOT[2]` 是 `_dl_runtime_resolve`——ABI 约定的三个保留项。

**为什么需要 PLT 而不是直接 `jmp *GOT[n]`**：首次调用前 GOT 里没有真实地址，需要一个"带参数的回调"触发解析；`push $index` 告诉解析器"要解析哪个符号"。解析完 GOT 写成真实地址，后续就是一次间接跳转。**边界**：PLT 让每次调用多一次跳转（现代 CPU 上开销很小），但让控制流完整性变复杂——ROP 常打 GOT/PLT 的主意，这也是 RELRO/CET 的动机。

### 4.3 懒绑定、`BIND_NOW` 与 RELRO

**结论**：默认"懒绑定"把符号解析推迟到**第一次调用**，换来启动快；代价是首次调用有解析开销、GOT 长期可写。

```mermaid
flowchart TD
    A["call puts@plt"] --> B{"GOT[n] 已是真实地址？"}
    B -- 否 --> C["push 重定位索引<br/>jmp PLT0"]
    C --> D["PLT0：push GOT[1]（link_map）<br/>jmp *GOT[2]"]
    D --> E["_dl_runtime_resolve<br/>保存参数寄存器 → _dl_fixup"]
    E --> F["按 scope 查 .dynsym 与依赖链<br/>找到 puts 的定义"]
    F --> G["写 GOT[n] = 真实地址"]
    G --> H["跳转 puts"]
    B -- 是 --> I["jmp *GOT[n] 直达 puts"]
```

| 模式 | 开关 | 启动 | 首次调用 | GOT |
| --- | --- | --- | --- | --- |
| 懒绑定（默认） | — | 快 | 慢（解析） | 长期可写 |
| 立即绑定 | `-Wl,-z,now`、`LD_BIND_NOW=1` | 慢（全部解析） | 快 | 重定位后只读 |
| 部分 RELRO | `-Wl,-z,relro`（多数发行版默认） | — | — | `.got` 只读，`.got.plt` 可写 |
| 完整 RELRO | `-Wl,-z,relro,-z,now` | 慢 | 快 | **全部** GOT 只读 |

`readelf -dW ./app | grep -E 'BIND_NOW|FLAGS'` 应能看到 `BIND_NOW` 与 `Flags: NOW PIE`。**代价**：`-z now` 把解析成本从"按需"变成"启动时一次性"，大型程序会慢几十毫秒；但换来 GOT 不可写，直接消灭"覆写 GOT 劫持控制流"这一类攻击，现代服务端基本都开完整 RELRO。

### 4.4 运行期去哪儿找 `.so`

**结论**：`ld.so` 的搜索顺序是固定的，且 `RPATH` 与 `RUNPATH` 语义不同——这是"设了 rpath 却还是加载系统库"的根源。

| 顺序 | 来源 | 说明 |
| --- | --- | --- |
| 1 | `DT_RPATH` | **仅当没有 `DT_RUNPATH` 时生效**；沿整棵依赖树继承 |
| 2 | `LD_LIBRARY_PATH` | 安全执行模式（setuid）下被忽略 |
| 3 | `DT_RUNPATH` | **只对直接依赖生效**，不传给子依赖 |
| 4 | `/etc/ld.so.cache` | `ldconfig` 维护；`-z nodefaultlib` 时跳过默认目录 |
| 5 | `/lib`、`/usr/lib`（64 位可能是 `/lib64`） | 兜底 |

```bash
# 推荐：RUNPATH + $ORIGIN，随安装目录移动
gcc main.o -L. -lfoo -Wl,-rpath,'$ORIGIN/../lib' -Wl,--enable-new-dtags -o app
# 老式 RPATH（会传染给整棵依赖树）
gcc main.o -L. -lfoo -Wl,-rpath,/opt/foo/lib -Wl,--disable-new-dtags -o app
```

几个坑：`$ORIGIN` 需要 `DF_ORIGIN` 标志；GNU ld 在 rpath 含 `$ORIGIN` 时通常自动置位，必要时显式加 `-Wl,-z,origin`；`LD_LIBRARY_PATH` 能覆盖 RUNPATH 但**不能覆盖** RPATH（RPATH 优先级更高）；`ldconfig` 只认 `/etc/ld.so.conf` 与标准目录，`-L` 的目录必须靠 rpath 或环境变量；setuid 程序下 `LD_LIBRARY_PATH`/`LD_PRELOAD` 被剥离，这是安全设计。验证用 `LD_DEBUG=libs ./app` 看搜索路径，`LD_DEBUG=bindings` 看符号绑定，`readelf -dW` 看 `RPATH`/`RUNPATH`/`NEEDED`；`ldd ./app` 则打印形如 `linux-vdso.so.1 (0x…)`、`libc.so.6 => /lib/x86_64-linux-gnu/libc.so.6 (0x…)`、`/lib64/ld-linux-x86-64.so.2 (0x…)` 的三行解析结果。

### 4.5 soname 与符号版本

**soname** 是共享库的"运行时身份"：链接时 `-Wl,-soname,libfoo.so.1` 写入 `DT_SONAME`，可执行文件的 `DT_NEEDED` 记录 soname 而不是文件名。

```bash
gcc -shared -fPIC -Wl,-soname,libfoo.so.1 -o libfoo.so.1.2.3 foo.c
ln -s libfoo.so.1.2.3 libfoo.so.1     # 运行时链接名
ln -s libfoo.so.1     libfoo.so       # 开发时链接名（-lfoo 找它）
```

`libfoo.so` 供 `-lfoo` 使用；`libfoo.so.1`（soname）被 `DT_NEEDED` 与 `ld.so` 使用，**ABI 不兼容时**才升主版本；`libfoo.so.1.2.3` 是实际文件。**符号版本**让同一符号多版本共存，glibc 的 `GLIBC_2.2.5`、`GLIBC_2.34` 就是这么来的，`libfoo.map` 内容：

```text
FOO_1.0 { global: foo; bar; local: *; };
FOO_2.0 { global: baz; } FOO_1.0;
```

运行时引用带后缀：`foo@FOO_1.0`（非默认）或 `foo@@FOO_1.0`（默认）。`pthread_create` 在 glibc 2.34 从 `libpthread.so.0` 合并进 `libc.so.6`，同时保留旧版本符号，所以老二进制仍能跑。**边界**：版本脚本是"承诺"不是"检查"，完全可以给不兼容的 ABI 打同一个 soname 然后运行期崩溃；`abidiff`/`abi-compliance-checker` 才能验证。

### 4.6 符号可见性与 `LD_PRELOAD`

**默认行为**：`.so` 里所有非 `static` 符号都进 `.dynsym`，都可被外部解析，也都可被**介入（interposition）**——包括库内部对自己的调用。用 `-fvisibility=hidden` 只导出白名单：

```bash
gcc -shared -fPIC -fvisibility=hidden -fvisibility-inlines-hidden \
    -Wl,--version-script=export.map -o libfoo.so foo.cc
```

收益：`.dynsym` 变小、装载更快；避免符号污染与意外冲突；允许更激进的内联；减少攻击面。例外是 `__attribute__((visibility("default")))` 显式导出，或 version script 的 `global:`。

**`LD_PRELOAD`** 在依赖之前加载指定 `.so`，其符号优先被解析，从而"替换"库函数：

```bash
LD_PRELOAD=/usr/lib/x86_64-linux-gnu/libjemalloc.so.2 ./app   # 换分配器
LD_PRELOAD=./mock_open.so ./test                              # 打桩
```

**边界**：只对**动态链接**的调用生效；静态链接、`-Bsymbolic`、`protected` 可见性、`-fno-semantic-interposition` 都会让内部调用绕过；setuid 下含 `/` 的 preload 被忽略，且只能预加载标准目录中带 setuid 位的库——基本等于禁用。`LD_PRELOAD` 是双刃剑：能换分配器，也能被恶意利用，生产环境要控制环境变量来源。

### 4.7 glibc 版本兼容

**结论**：glibc **向前兼容**（旧二进制能在新 glibc 跑），**不向后兼容**（新二进制在旧 glibc 跑不了）：

```text
./app: /lib/x86_64-linux-gnu/libc.so.6: version `GLIBC_2.38' not found (required by ./app)
```

原因：链接时用了新 glibc 才有的符号版本（如 `__isoc23_strtol@GLIBC_2.38`），目标机 libc 太旧。定位：

```bash
objdump -T ./app | grep -o 'GLIBC_[0-9.]*' | sort -Vu | tail -3
readelf --version-info ./app | grep -A2 'Name: GLIBC'
ldd --version | head -1
```

| 方案 | 做法 | 代价 |
| --- | --- | --- |
| 在旧基础镜像里构建 | CI 用 `manylinux`/`debian:oldstable` | 工具链旧，需维护构建镜像 |
| 静态链接 musl | `musl-gcc -static` | 行为差异（DNS、locale、NSS） |
| 静态链接 glibc | `-static` | 体积、NSS 缺陷、LGPL |
| 避免新符号 | 用旧 API | 功能受限 |
| `patchelf` 改解释器/依赖 | 不解决符号版本 | 治标不治本 |

**边界**：容器里"构建镜像 = 运行镜像"最省事；多阶段构建时运行镜像的基础发行版**不能比构建镜像旧**。

### 4.8 静态 vs 动态：选型表

| 维度 | 静态链接 | 动态链接 |
| --- | --- | --- |
| 启动 | 快（无 `ld.so`、无重定位） | 慢一点（装载 + 重定位） |
| 体积/内存 | 大（每产物一份 libc）；每进程一份 | 小；代码页跨进程共享 |
| 安全更新 | 必须重新编译分发 | 升级系统库即可 |
| 依赖管理 | 无运行时依赖（"单文件"） | `DT_NEEDED` + 搜索路径 |
| 插件/`dlopen` | 受限 | 天然支持 |
| NSS/DNS/locale | 退化 | 完整 |
| 许可证 | glibc LGPL 有 relink 义务 | 无额外义务 |
| 典型场景 | CLI、`FROM scratch`、Go/Rust、嵌入式 | 发行版软件、服务、需要热更新 |

**容器现实**：`FROM scratch`/`distroless` 需要静态二进制（Go 默认、Rust musl target、C `-static`）；Alpine 用 musl，体积小但 glibc 编译的 `.so` 不能直接跑，DNS/`getaddrinfo` 行为与 glibc 有差异，部分 JVM/Node 原生模块需要 `gcompat`；动态链接 + `debian-slim` 是折中。

---

## 5. 装载与运行：execve 到 main 的全过程

### 5.1 `execve`：内核眼里的 ELF

**结论**：`execve` 不"运行程序"，它**替换当前进程的地址空间**：校验 ELF、映射 `PT_LOAD`、读 `PT_INTERP`、布置栈与 `auxv`，最后把 `rip` 设为入口、`rsp` 设为新栈，返回用户态。

整体时序：shell `fork` → `execve` → 内核 `load_elf_binary` 映射段并读 `PT_INTERP` → `start_thread` 进 `ld.so` → 自举、重定位、跑 DSO 构造器 → 跳到 `AT_ENTRY`（`_start`）→ `__libc_start_main` → `main`。

`load_elf_binary`（`fs/binfmt_elf.c`）的关键步骤：从 `bprm->buf` 取 ELF 头并校验魔数/`e_type`/`e_machine`；遍历 program header，`PT_INTERP` 记解释器路径，`PT_LOAD` 用 `elf_map`/`vm_mmap` 按 `p_flags` 映射并记录 `load_bias`，`PT_GNU_STACK` 决定栈是否可执行；有解释器则 `load_elf_interp` 把 `ld.so` 映射到随机基址并返回其入口，否则入口是 `load_bias + e_entry`；`set_brk` 为 `.bss` 扩零页；`setup_arg_pages` 把 `argv`/`envp` 放到栈顶；`create_elf_tables` 写 `argc`/`argv`/`envp`/`auxv`；`start_thread` 设 `rip`/`rsp` 后返回用户态。

**PIE 的基址选择**：`arch/x86/include/asm/elf.h` 的 `ELF_ET_DYN_BASE` 注释写明这是 "base location for PIE (ET_DYN with INTERP) loads"，64 位上放在 4GB 之上，给 32 位指针留出低地址空间；实际基址由 `arch_mmap_rnd()` 加随机偏移。**边界**：`execve` 成功不返回；失败返回 -1 并保留原映像，`E2BIG`/`ENOEXEC`/`ELIBBAD` 是常见错误；内建的 `binfmt_elf`/`binfmt_script` 只认 ELF 与 `#!`，其他格式需加载对应 binfmt 模块或经 `binfmt_misc` 注册。

### 5.2 `ld.so` 自举与重定位

`ld.so` 自己也是 ELF，也需要重定位——靠**自举（bootstrap）**解决"谁来重定位重定位器"：`_dl_start` 用位置无关方式算出自身基址（读 `_DYNAMIC`），先处理自己的重定位；读主程序 `DT_NEEDED`，按**广度优先**建依赖图并 `mmap` 各共享库；`_dl_relocate_object` 处理 `RELATIVE`/`GLOB_DAT`/`COPY`，`JUMP_SLOT` 留给懒绑定；按**被依赖者先初始化**的顺序执行各 DSO 的 `.init_array`；`_dl_start_user` 跳到 `AT_ENTRY`。主程序自己的 `.init_array` 由 libc 的 `call_init` 执行（`csu/libc-start.c`），所以"共享库构造器先于 main 的构造器"成立，但同一层库之间的顺序由依赖图决定，不要依赖命令行顺序。

**边界**：`LD_BIND_NOW`/`-z now` 把 `JUMP_SLOT` 也提前处理；`dlopen` 在运行期重复这套流程，失败返回 `NULL`，原因用 `dlerror()` 取。

### 5.3 `_start` → `__libc_start_main` → `main`

glibc 2.39 的 `sysdeps/x86_64/start.S`（节选，已核对）：

```asm
ENTRY (_start)
	xorl %ebp, %ebp              /* 标记最外层栈帧 */
	mov %RDX_LP, %R9_LP          /* rtld_fini */
	popq %rsi                    /* argc */
	mov %RSP_LP, %RDX_LP         /* argv */
	and  $~15, %RSP_LP           /* 16 字节对齐 */
	pushq %rax                   /* 占位，保持对齐 */
	pushq %rsp                   /* stack_end */
	xorl %r8d, %r8d              /* fini = NULL */
	xorl %ecx, %ecx              /* init = NULL */
	mov main@GOTPCREL(%rip), %RDI_LP
	call *__libc_start_main@GOTPCREL(%rip)
	hlt
```

| 参数 | 寄存器 | 值 |
| --- | --- | --- |
| `main` | `%rdi` | 主函数地址（PIC 下经 GOT 取） |
| `argc` | `%rsi` | 从栈上弹出 |
| `argv` | `%rdx` | 当前栈顶 |
| `init` | `%rcx` | **glibc 2.34 起恒为 NULL** |
| `fini` | `%r8` | 恒为 NULL |
| `rtld_fini` | `%r9` | 动态链接器传入 |
| `stack_end` | 栈 | 最高栈地址 |

`__libc_start_main` 设置线程/安全上下文、注册 `rtld_fini`、调 `call_init` 执行主程序 `.init_array`、再调 `__libc_start_call_main`（2.34+ 引入）→ `main` → `exit`。`exit` 跑 `atexit` 回调、`call_fini` 执行 `.fini_array`、刷新 stdio。**为什么 `_start` 要用汇编**：此时还没有可用的 C 运行环境（栈帧、TLS、libc 初始化都没完成），只能用最原始的寄存器操作把内核布置的栈"翻译"成 C 函数调用。

### 5.4 进程地址空间

**结论**：Linux x86-64 的用户态地址空间是"低地址放程序映像、高地址放栈、中间放 mmap 区"的布局，具体边界随 ASLR 浮动。

```text
高地址  0x00007fffffffffff
        ┌────────────────────────────┐
        │ 用户栈（向下增长）           │  argv/envp/auxv 在栈顶
        ├────────────────────────────┤
        │ mmap 区：.so、大块 malloc、vDSO │
        ├────────────────────────────┤
        │ 堆（brk，向上增长）          │  小对象 malloc
        ├────────────────────────────┤
        │ .bss（零页） / .data / .rodata / .text │  PIE 基址随机
        └────────────────────────────┘
低地址  0x0000000000000000            未映射（空指针保护区）
```

`/proc/self/maps` 的片段：

```text
55d3a2c1d000-55d3a2c1e000 r--p 00000000 08:01 1234567  /app/demo
55d3a2c1e000-55d3a2c1f000 r-xp 00001000 08:01 1234567  /app/demo
55d3a2c21000-55d3a2c22000 rw-p 00003000 08:01 1234567  /app/demo
55d3a3a00000-55d3a3a21000 rw-p 00000000 00:00 0        [heap]
7f1a2c428000-7f1a2c5bd000 r-xp 00028000 08:01 2345678  /usr/lib/x86_64-linux-gnu/libc.so.6
7ffd2b7d8000-7ffd2b7f9000 rw-p 00000000 00:00 0        [stack]
7ffd2b7fe000-7ffd2b800000 r-xp 00000000 00:00 0        [vdso]
```

同一文件出现多段，是因为不同 `PT_LOAD` 权限不同（`r--`/`r-x`/`rw-`）；`.bss` 是 `SHT_NOBITS`，不占文件字节（section header 仍保留 offset），运行时由匿名零页填充；`[heap]` 通常从数据段末尾附近开始，但 ASLR 下 `brk` 起点可能带随机偏移，不保证紧挨 `.bss`。

**vDSO**：内核把一小段用户态可执行代码映射进每个进程，导出 `__vdso_clock_gettime`、`__vdso_gettimeofday`、`__vdso_time`、`__vdso_getcpu`；glibc 的 `clock_gettime` 优先走 vDSO，避免 `syscall` 陷入内核。`auxv` 的 `AT_SYSINFO_EHDR` 指向它的 ELF 头，`ldd` 显示为 `linux-vdso.so.1`。**auxv** 是内核在栈上传递的启动参数键值对，`LD_SHOW_AUXV=1 ./demo` 可打印 `AT_PHDR`（主程序程序头）、`AT_BASE`（解释器基址）、`AT_ENTRY`（主程序入口）、`AT_RANDOM`（16 字节，栈 canary 种子）、`AT_SECURE`（setuid 时非零，`ld.so` 据此剥离危险环境变量）、`AT_EXECFN`、`AT_PLATFORM` 等。

### 5.5 ASLR 与 PIE

ASLR 由内核在 `mmap`/`execve` 时给关键区域加随机偏移，开关是 `/proc/sys/kernel/randomize_va_space`：`0` 关闭；`1` 随机化 mmap 基址、栈、vDSO（共享库）；`2` 再加上堆（`brk`）。

| 区域 | 是否随机 | 依赖 |
| --- | --- | --- |
| PIE 可执行文件基址 | 是 | `-pie`/`-fPIE`，`ET_DYN` |
| 非 PIE 可执行文件 | **否**（固定 `0x400000`） | `-no-pie` |
| 共享库 | 是 | `mmap` 基址随机 |
| 栈 | 是 | 栈顶随机偏移 |
| 堆 | 是（`randomize_va_space=2`） | `brk` 起点 |

x86-64 上 mmap 随机位数由 `vm.mmap_rnd_bits` 控制（常见默认 28 位）。**边界**：ASLR 只提高"猜地址"的成本，不阻止信息泄露后的精确定位；`/proc/self/maps` 可读、格式化字符串泄露、越界读都能拿到基址。所以必须与 NX、RELRO、canary 组合（6.5）。验证：`for i in 1 2 3; do ./demo & sleep 0.1; grep stack /proc/$!/maps; kill $!; done`；调试时用 `setarch $(uname -m) -R ./demo` 关闭 ASLR。

### 5.6 `fork`/`exec` 与 shell 执行流程

**结论**：Unix 的"启动一个程序"是**两步**：`fork` 复制进程（COW），`execve` 替换映像。shell 对每条外部命令都这么做（内置命令除外）：`fork` → 子进程 `execve("/usr/bin/ls", argv, environ)` → 父进程 `wait4()` 拿退出码。

细节：`$PATH` 是 shell 的事，`execve` 不搜索 `PATH`；`#!` 由内核 `binfmt_script` 处理，`argv` 会被重排；没有 shebang 的文本文件触发 `ENOEXEC`，shell 回退到 `/bin/sh`；文件描述符默认跨 `exec` 保留，除非设了 `FD_CLOEXEC`——这是"子进程意外持有父进程 socket"的根源；`posix_spawn` 内部可能用 `vfork`/`clone(CLONE_VM|CLONE_VFORK)` 避免复制页表；bash 执行最后一条简单命令时可能直接 `exec` 替换自己，省一次 fork。观察：`strace -f -e trace=process bash -c 'ls -l'`。

---

## 6. 函数调用与栈帧：ABI 与四层防护

### 6.1 System V AMD64 调用约定

**结论**：前 6 个整型/指针参数走寄存器，浮点走 XMM，超出部分压栈；返回值在 RAX/RDX；`call` 前 16 字节对齐；`rsp` 以下 128 字节是红区。

| 类别 | 寄存器 | 说明 |
| --- | --- | --- |
| 整型/指针参数 1~6 | `rdi`、`rsi`、`rdx`、`rcx`、`r8`、`r9` | 超出压栈（从右向左） |
| 浮点参数 1~8 | `xmm0`~`xmm7` | 与整型独立计数 |
| 返回值 | `rax`（+`rdx` 第二返回值） | 大结构体用隐藏指针（`rdi` 传入，`rax` 返回） |
| 可变参数 | `al` = 使用的向量寄存器个数 | `printf` 家族依赖 |
| 调用者保存 | `rax`、`rcx`、`rdx`、`rsi`、`rdi`、`r8`~`r11`、`xmm0`~`xmm15` | 被调用者可随意改 |
| 被调用者保存 | `rbx`、`rbp`、`r12`~`r15`、`rsp` | 必须恢复原值；`fs`（TLS 基址）、`mxcsr` 控制位同样跨调用保持 |

**栈对齐**：ABI 要求 `call` 前 `rsp % 16 == 0`；`call` 压入 8 字节返回地址后，**函数入口 `rsp % 16 == 8`**。所以序言 `push %rbp` 后 `rsp % 16 == 0`，正好给 `movaps` 这类要求 16 字节对齐的 SSE 指令用。**红区**是 `rsp` 以下 128 字节的保留区，信号/中断处理不得覆盖，叶子函数可以不动 `rsp` 直接用。

### 6.2 栈帧布局

```text
高地址
        ┌──────────────────────────┐
        │ caller 的栈帧 / 第 7+ 个参数 │
        ├──────────────────────────┤
        │ 返回地址                  │  call 压入；入口 rsp 指向它
        ├──────────────────────────┤
        │ 保存的 rbp                │  push %rbp; mov %rsp,%rbp
        ├──────────────────────────┤
        │ canary（若启用）          │  mov %fs:0x28, %rax
        ├──────────────────────────┤
        │ 局部变量 / 临时 / 对齐填充 │
        └──────────────────────────┘ ← rsp
低地址
```

序言 `push %rbp; mov %rsp,%rbp; sub $N,%rsp`，再按需保存 callee-saved 寄存器；尾声 `leave` 或 `add $N,%rsp; pop %rbp`，然后 `ret`。`-O2` 默认 `-fomit-frame-pointer`，用 `rsp` 相对寻址；调试/`perf` 回溯时加 `-fno-omit-frame-pointer`。即使没有 `rbp` 链，`.eh_frame`/`.eh_frame_hdr`（DWARF CFI）仍能描述"每条指令处如何恢复上一帧"，C++ 异常与 `backtrace()` 依赖它。**边界**：`rbp` 链最便宜，但会被内联、尾调用、省略帧指针破坏；DWARF 更准确但要解析 `.eh_frame`，内联帧还得查 `.debug_info`。

### 6.3 一段反汇编

```c
long add(long a, long b) { long s = a + b; return s; }
int main(void) { return (int)add(1, 2); }
```

`-O0`（带 `endbr64`，Ubuntu 默认 `-fcf-protection`）：

```text
0000000000001129 <add>:
    1129: f3 0f 1e fa          endbr64
    112d: 55                   push   %rbp
    112e: 48 89 e5             mov    %rsp,%rbp
    1131: 48 89 7d e8          mov    %rdi,-0x18(%rbp)   # a 落栈
    1135: 48 89 75 e0          mov    %rsi,-0x20(%rbp)   # b 落栈
    1139: 48 8b 55 e8          mov    -0x18(%rbp),%rdx
    113d: 48 8b 45 e0          mov    -0x20(%rbp),%rax
    1141: 48 01 d0             add    %rdx,%rax
    1144: 48 89 45 f8          mov    %rax,-0x8(%rbp)    # s 落栈
    1148: 48 8b 45 f8          mov    -0x8(%rbp),%rax
    114c: 5d                   pop    %rbp
    114d: c3                   ret
```

`-O2` 下只剩 `endbr64; lea (%rdi,%rsi,1),%rax; ret`：没有栈帧，没有落栈，`lea` 不写标志位且能一次做"基址+变址"。`-O0` 之所以"啰嗦"，是因为每个变量都要有确定的内存位置，便于调试；入口的 `endbr64` 则是 CET/IBT 的合法间接跳转标记。

### 6.4 尾调用与内联

**尾调用**：函数最后一步是 `return f(x)` 且返回值直接透传时，编译器可以把 `call f; ret` 改成 `jmp f`，复用当前栈帧，深层递归可变成循环（尾递归优化）。

```c
int sum(int n, int acc) {
    if (n == 0) return acc;
    return sum(n - 1, acc + n);   // -O2 下变成循环
}
```

条件苛刻：调用必须是最后一条有效操作、返回值不能转换、参数要匹配、不能有需要清理的局部对象（C++ 析构会阻止 TCO）。`-foptimize-sibling-calls` 在 `-O2` 默认开启。**内联**把函数体展开到调用点，消除 `call`/`ret`、暴露常量传播；代价是代码膨胀、指令缓存压力、调试信息复杂化。**边界**：尾调用会"吞掉"栈帧，`backtrace()` 看不到被调函数；内联让 `perf` 的符号归属变成调用者。

### 6.5 缓冲区溢出与四层防护

```c
void vuln(const char *s) { char buf[64]; strcpy(buf, s); }   // 不检查长度
```

栈上的 `buf` 溢出后会覆盖 canary、保存的 `rbp`、返回地址。攻击者可以改写返回地址跳 shellcode、ROP 到现有 gadget、覆写 GOT 劫持函数指针，或改局部变量改变逻辑。现代防护是**组合拳**，单层都能被绕过：

| 防护 | 选项 | 机制 | 绕过条件 |
| --- | --- | --- | --- |
| 栈 canary | `-fstack-protector-strong`（发行版默认） | 入口把 `%fs:0x28` 存栈，返回前比对，失败调 `__stack_chk_fail` | 泄露 canary（`AT_RANDOM` 派生） |
| NX/DEP | `-z noexecstack`（默认） | 栈/堆不可执行，`PT_GNU_STACK` 为 `RW` | ROP/JOP 复用现有代码 |
| RELRO | `-z relro`（部分）、`-z relro -z now`（完整） | 重定位后 GOT 只读 | 完整 RELRO 下 GOT 不可写 |
| ASLR + PIE | `-fPIE -pie`（默认） | 基址随机化 | 信息泄露后精确定位 |
| CET/IBT + SHSTK | `-fcf-protection=full` | 间接跳转须落在 `endbr64`；影子栈校验返回地址 | 硬件/内核支持不全时退化 |
| FORTIFY | `-D_FORTIFY_SOURCE=3`（需 `-O1`+） | 编译期检查 `memcpy`/`strcpy` 边界 | 只覆盖已知函数 |
| 栈冲突保护 | `-fstack-clash-protection` | 大栈分配逐页探测 | 不防溢出本身 |

```bash
readelf -lW ./demo | grep -E 'GNU_STACK|GNU_RELRO'  # RW + RELRO
readelf -dW ./demo | grep BIND_NOW                  # 完整 RELRO
readelf -sW ./demo | grep stack_chk                 # canary
readelf -n ./demo | grep -A2 'x86 feature'          # IBT/SHSTK
```

**边界**：canary 只保护"返回地址之前"的连续溢出；堆溢出、整数溢出、UAF、格式化字符串都不在防护范围。**追问**：`__stack_chk_fail` 会打印 `*** stack smashing detected ***` 并 `abort()`，产生 `SIGABRT`，容器里通常表现为退出码 134；看到它先怀疑栈溢出或 `strcpy` 类调用。

---

## 7. 语言运行时对比：JVM、JS、Go

| 维度 | C/C++ 原生 | JVM | Node.js | Go |
| --- | --- | --- | --- | --- |
| 交付单位 | ELF 可执行 / `.so` | `.class`/`.jar` | `.js`/`.mjs`/包 | 单个 ELF |
| "链接"时机 | 编译/链接期、装载期 | **首次主动使用**时解析 | `require`/`import` 时 | 编译期静态链接 |
| 符号解析 | 链接器 + `ld.so` | 双亲委派 + 运行时常量池 | 模块解析算法 | 编译器 |
| 代码共享 | `.so` 代码页跨进程共享 | CDS/AppCDS 归档 | 无（V8 每进程一份） | 无 |
| 动态加载 | `dlopen` | `Class.forName`/自定义 ClassLoader | 动态 `import()` | `plugin`（受限） |

**JVM** 的"链接"是运行期的：加载 → 验证 → 准备（静态变量零值）→ 解析（符号引用转直接引用，可延迟）→ 初始化（`<clinit>`）。类加载器层次为 Bootstrap → Platform → App → 自定义，默认**父优先**。ELF 在链接期把符号钉死，JVM 把"钉死"推迟到首次使用，因此支持热部署、OSGi、以及 Spring Boot 的嵌套 jar 隔离；Boot 如何在"父加载器看不见 `BOOT-INF`"的前提下复用双亲委派，见 [Spring Boot 的 JAR 为什么可以直接运行？](../backend/java/spring/boot-executable-jar.md) 的 3.3 节。

**JS 模块**：CommonJS 的 `require` 是同步调用，首次加载执行模块体并缓存 `module.exports`，循环依赖拿到"半成品"；ESM 分**构造（解析依赖图）→ 实例化（连接 live binding）→ 求值**三阶段，导入是只读活绑定；循环依赖本身合法，循环中引用到缺失绑定或无法解析的导出时，才在实例化阶段报错。细节见 [模块系统：CommonJS 与 ESM](../frontend/javascript/modules-commonjs-and-esm.md)。类比：CJS 更像运行时 `dlopen` + 符号表，ESM 更像链接期符号解析 + 只读重定位。

**Go** 默认把 runtime、GC、调度器、标准库全部编进一个静态 ELF（`CGO_ENABLED=0` 时无 libc 依赖），`FROM scratch` 直接能跑：`CGO_ENABLED=0 go build -ldflags="-s -w" -o app .`，`file app` 显示 statically linked。打开 cgo 会引入 libc 依赖；`-buildmode=pie` 生成 PIE，`-buildmode=c-shared` 生成 `.so` 供 C 调用。**边界**：Go 的静态链接绕过 glibc NSS，DNS 解析走纯 Go 实现，行为与 `getaddrinfo` 有差异（`nsswitch.conf`、`search` 域、`ndots`）；需要与系统一致时开 cgo 或 `GODEBUG=netdns=cgo`。

---

## 8. 排查与实践：报错定位与工具速查

### 8.1 三类典型报错

**① `undefined reference to 'foo'`**：先 `nm -A libfoo.a | grep ' T foo'` 找定义。找到在 `.a` 里，多半是链接顺序/归档未抽取（调整顺序或 `--start-group`）；找到在 `.so` 里，检查 `-l` 是否缺失、`-L` 路径、符号是否被 `-fvisibility=hidden` 隐藏；找不到就检查是否真的没编译、C/C++ 名字不匹配（缺 `extern "C"`）、架构/ABI 不符。让链接器打印解析过程：`gcc ... -Wl,--trace-symbol=foo`。

**② `duplicate symbol`**：两个强定义。常见来源：头文件里的非 `inline` 函数/全局变量、`-fno-common` 下的暂定定义、两个库同名符号（尤其 `--whole-archive`）、模板显式实例化重复。用 `nm -A *.o | grep ' T foo'` 找定义点，改 `static`/`inline`、移到单一 `.c`、用匿名命名空间，或去掉重复的 `--whole-archive`。**不要**用 `--allow-multiple-definition` 糊过去。

**③ `version 'GLIBC_2.xx' not found`**：见 4.7，先确认"最高需求版本"与"目标机 glibc 版本"，再决定降级构建环境还是改静态链接。

### 8.2 工具速查

| 工具 | 用途 | 常用写法 |
| --- | --- | --- |
| `readelf` | 读 ELF 结构（不依赖 BFD） | `-h` 头、`-l` 段、`-S` 节、`-s` 符号、`-r` 重定位、`-d` 动态、`--version-info` |
| `objdump` | 反汇编、看段/符号 | `-d` 反汇编、`-R` 动态重定位、`-T` 动态符号、`-p` 动态段 |
| `nm` | 符号表 | `-C` demangle、`-D` 动态符号、`-u` 未定义、`-A` 带文件名 |
| `ldd` | 看运行时依赖 | `ldd ./app`；**对不可信二进制不要用**（它会加载依赖，可能触发 IFUNC 解析或依赖中的构造代码） |
| `strings` | 提取可打印字符串 | `strings -a app`，再配合 grep 找 `GLIBC_` |
| `strace` | 跟踪系统调用 | `-f -e trace=execve,openat,mmap` |
| `addr2line` | 地址转源码行 | `addr2line -e app -f -C 0x1149` |
| `LD_DEBUG` | 动态链接器调试 | `LD_DEBUG=libs,bindings,reloc` |

`ldd` 的安全替代（只读依赖清单）：`objdump -p ./app | grep NEEDED`，或 `readelf -d ./app | grep NEEDED`。`LD_TRACE_LOADED_OBJECTS=1` 加 `ld.so`/程序本身的写法**不是**安全替代——它仍会走一遍装载、加载全部依赖，可能触发 IFUNC 解析与构造代码，只可用于可信二进制。

### 8.3 编译选项与线上符号化

```bash
gcc -O2 -g -fno-omit-frame-pointer -fstack-protector-strong \
    -D_FORTIFY_SOURCE=3 -fcf-protection=full \
    -Wl,-z,relro,-z,now -Wl,--build-id=sha1 \
    -ffile-prefix-map=$PWD=/build -o app src/*.c
```

| 选项 | 作用 | 代价 |
| --- | --- | --- |
| `-g`/`-g1` | 生成 DWARF（`-g1` 只保留行号与函数名） | 体积增大（可分离） |
| `-fno-omit-frame-pointer` | 保留 `rbp` 链 | 少一个通用寄存器，性能略降 |
| `-fno-optimize-sibling-calls` | 禁用尾调用优化 | 保留完整调用栈，便于 profiling |
| `--build-id` | 写入唯一构建 ID | 无 |
| `-ffile-prefix-map` | 去掉构建机绝对路径 | 可复现构建、避免泄露路径 |

分离调试信息：`objcopy --only-keep-debug app app.debug`、`objcopy --strip-debug app`、`objcopy --add-gnu-debuglink=app.debug app`，线上崩溃后用 `addr2line -e app.debug -f -C 0x1149`。`--build-id` 让 `debuginfod`、`perf`、`gdb` 能按 ID 自动找到对应调试文件；没有它，版本一多就无法匹配。符号化流水线是"崩溃/采样地址 → build-id → app.debug → addr2line/llvm-symbolizer → 源码行"。`perf` 采样需要 `-fno-omit-frame-pointer` 或 DWARF 展开，容器里还要注意 `perf_event_paranoid` 与内核符号可见性。

---

## 9. 边界：ABI、许可证、镜像与攻击面

### 9.1 ABI 不兼容

| 变化 | 后果 |
| --- | --- |
| 结构体字段增删/重排 | 偏移错位，读到错误数据 |
| 枚举底层类型变化 | 大小/符号性变化 |
| 函数参数/返回值类型变化 | 寄存器解释错误 |
| `long double` 表示差异 | x86-64 是 80 位扩展精度，AArch64 是 128 位 |
| C++ 标准库 ABI | `_GLIBCXX_USE_CXX11_ABI=0/1` 的 `std::string` 布局不兼容 |
| 异常/RTTI 实现 | GCC libstdc++ 与 Clang libc++ 不互通 |
| 32 位 `time_t` | `-D_TIME_BITS=64` 改变 `struct stat` 等布局（Y2038） |

**结论**：跨编译单元/跨库边界只传 C ABI 的 POD 类型最安全；C++ 接口要么同编译器同标准库，要么用 `extern "C"` 包一层。C++ 跨编译器的额外障碍是：name mangling 不同（Itanium vs MSVC）、标准库不同（libstdc++ vs libc++，`std::string`/`std::vector` 布局与 ABI 标签不同）、异常跨库传播需要相同 unwinder、RTTI 的 `type_info` 名字与比较语义不同。可行方案：纯 C 接口 + 不透明指针（PIMPL）、同一工具链构建所有 C++ 组件、或用 `abidiff` 在 CI 里做 ABI 兼容检查。

### 9.2 静态链接的许可证与安全更新

LGPL（glibc）静态链接需提供 relink 手段（目标文件或源码），否则分发违规；OpenSSL 3.0 起 Apache-2.0，旧版带广告条款。安全更新是最大反面：静态二进制必须重新构建，动态链接只需升级系统库。静态产物里的库版本难以从外部识别，需要构建时生成 SBOM（`syft`、`cyclonedx`）。

### 9.3 容器镜像：体积与攻击面

| 基础镜像 | libc | 体积 | 适用 | 风险 |
| --- | --- | --- | --- | --- |
| `scratch` | 无 | 最小 | 静态 Go/Rust/C | 无 shell/调试工具，排障难 |
| `distroless` | glibc/musl | 小 | 静态或动态（带 libc） | 无包管理器 |
| `alpine` | musl | 小 | 通用 | glibc 兼容性、DNS 行为差异 |
| `debian-slim` | glibc | 中 | 通用 | 攻击面较大，但工具齐全 |

**结论**：镜像体积与攻击面正相关，但"越小越安全"不绝对——没有 shell 的镜像让应急响应更困难，要在"最小化"与"可运维"之间取平衡。其他边界：`dlopen` 的版本地狱（插件与主程序共享 libc/编译器版本，否则符号冲突或崩溃）；`LD_PRELOAD` 的不可控性（多租户环境要禁用或白名单）；`/proc` 与 `ptrace`（容器里默认可读 `/proc/self/maps`，ASLR 的信息泄露面仍在）；`-static-pie` 产物没有 `PT_INTERP`，启动时由 `_dl_relocate_static_pie` 自己重定位，调试时容易困惑。

---

## 10. 高频追问集

**Q1：`gcc hello.c` 一条命令里发生了什么？** 驱动依次调用 `cc1 -E`（预处理）→ `cc1`（编译成汇编）→ `as`（汇编成 `.o`）→ `collect2`/`ld`（链接 crt、libc、libgcc），产物是 PIE 可执行文件（`ET_DYN` + `PT_INTERP`）。

**Q2：`.o`、`.so`、可执行文件的本质区别？** `.o` 是 `ET_REL`，地址未定、带重定位表；`.so` 是 `ET_DYN`，位置无关、可被多进程共享；可执行文件是 `ET_EXEC`（固定地址）或 `ET_DYN`（PIE，随机基址）。三者格式相同，差别在"地址是否确定"与"是否可被引用"。

**Q3：为什么共享库要 `-fPIC`？** 代码段要被多个进程共享，就不能在装载时改写指令里的绝对地址。PIC 用 RIP 相对寻址 + GOT 间接，把需要重定位的地址放进可写数据段。非 PIC 的 `.so` 需要 `TEXTREL`，既不能共享也不安全。

**Q4：GOT 和 PLT 分别是什么？为什么需要两个？** GOT 是数据段里的地址表，PLT 是代码段里的跳转桩。PLT 解决"首次调用前 GOT 还没有真实地址"的问题：桩把符号索引压栈并跳到解析器，解析完写回 GOT，后续直接间接跳转。

**Q5：懒绑定和立即绑定的取舍？** 懒绑定启动快、首次调用慢、GOT 长期可写；`-z now` 启动时全部解析，换来 GOT 只读（完整 RELRO），消除 GOT 劫持。服务端通常选后者。

**Q6：`DT_RPATH` 和 `DT_RUNPATH` 有什么区别？** RPATH 优先级高于 `LD_LIBRARY_PATH`，且沿整棵依赖树继承；RUNPATH 在 `LD_LIBRARY_PATH` 之后，只对直接依赖生效。现代工具链多用 RUNPATH（`--enable-new-dtags`），避免"库的 rpath 污染主程序"。

**Q7：`undefined reference` 的常见原因？** 没链接库、库顺序错（使用者在前）、归档成员未被抽取（弱引用/顺序）、符号被隐藏（`-fvisibility=hidden`）、C/C++ 名字不匹配（缺 `extern "C"`）、架构/ABI 不符。

**Q8：`duplicate symbol` 怎么产生？** 两个强定义：头文件里的非 inline 函数/变量、`-fno-common` 下的暂定定义、两个库同名符号、模板重复实例化。用 `nm -A` 找定义点，改 `static`/`inline` 或移到单一 TU。

**Q9：`version 'GLIBC_2.38' not found` 怎么办？** 在新 glibc 上链接、在旧 glibc 上运行。用 `objdump -T | grep GLIBC_` 看最高需求，改在旧镜像构建、静态链接 musl、或避免新符号。`patchelf` 不解决符号版本。

**Q10：程序从 `execve` 到 `main` 经历了什么？** 内核 `load_elf_binary` 校验并映射 `PT_LOAD`、读 `PT_INTERP` 映射 `ld.so`、布置栈与 `auxv`，`start_thread` 跳到 `ld.so` 入口；`ld.so` 自举、按依赖顺序映射与重定位、跑各 DSO 构造器，跳到 `AT_ENTRY`；`_start` 调 `__libc_start_main`，后者跑主程序 `.init_array` 再调 `main`。

**Q11：`_start` 为什么是汇编？** 此时 C 运行环境还没建立（栈帧、TLS、libc 初始化都没好），只能用寄存器操作把内核布置的栈翻译成 `__libc_start_main` 的参数。

**Q12：栈对齐为什么是 16 字节？** ABI 要求 `call` 前 `rsp % 16 == 0`，保证 `xmm` 的 `movaps` 等指令不会因未对齐而崩溃；入口处 `rsp % 16 == 8`（返回地址占 8 字节）。

**Q13：canary 怎么工作？能被绕过吗？** 函数入口把 `%fs:0x28`（由 `AT_RANDOM` 派生）存到栈上，返回前比对，失败调 `__stack_chk_fail`。能被信息泄露绕过（打印/越界读拿到 canary），也能被"不覆盖 canary 的堆溢出/UAF"绕过。

**Q14：静态链接一定更安全/更快吗？** 不一定。启动略快、无依赖，但安全更新要重新构建、glibc 静态化丢失 NSS、体积大、LGPL 有 relink 义务。安全取决于更新流程，不是链接方式。补一个常考项：`LD_PRELOAD` 不生效，通常是因为目标调用不是动态链接、不经 PLT/GOT，或被 `-Bsymbolic`、`protected` 可见性、`-fno-semantic-interposition` 绕过；setuid 程序还会剥离 `LD_PRELOAD`。

---

## 11. 参考资料

- **System V AMD64 ABI**：x86-64 psABI（寄存器、栈对齐、红区、参数传递）<https://gitlab.com/x86-psABIs/x86-64-ABI>
- **ELF gABI**：*System V Application Binary Interface — ELF*，section/program header、符号表、重定位 <https://refspecs.linuxfoundation.org/elf/gabi4+/contents.html>
- **man7**：`elf(5)`（文件格式与 section 定义）、`ld.so(8)`（搜索顺序、`LD_*` 变量、secure-execution）、`execve(2)`、`ldd(1)`
- **GCC 14 手册**：*Options That Control Optimization*（`-O` 级别、`-flto`、`-fvisibility`）、*Link Options*（`-static`、`-pie`、`-rdynamic`）
- **Clang/LLVM**：*Clang Command Line Reference*、*LLVM Language Reference*（IR、SSA）、ThinLTO 文档
- **Linux 源码**：`fs/binfmt_elf.c` 的 `load_elf_binary`（`PT_LOAD`/`PT_INTERP` 处理、`create_elf_tables`、`start_thread`）；`arch/x86/include/asm/elf.h` 的 `ELF_ET_DYN_BASE`；`arch/x86/kernel/process_64.c` 的 `start_thread`
- **glibc 源码**：`sysdeps/x86_64/start.S`（`_start`）、`csu/libc-start.c`（`__libc_start_main`、`call_init`）、`elf/dl-reloc.c`（`_dl_relocate_object`）、`elf/dl-runtime.c`（`_dl_fixup`）
- **GNU ld 文档**：`--start-group`、`--whole-archive`、`-z relro/now`、`--enable-new-dtags`、version script
- **延伸阅读**：*Linkers and Loaders*（John R. Levine）、*Computer Systems: A Programmer's Perspective*（CSAPP）第 7 章、*Learning Linux Binary Analysis*

---

## 附：一页速记

1. **四段流水线**：预处理（文本）→ 编译（IR/优化）→ 汇编（机器码 + 重定位）→ 链接（符号解析 + 填坑）。`gcc` 只是驱动器。
2. **两套视图**：链接器看 section（`.text`/`.data`/`.bss`/`.symtab`/`.rela.*`），装载器看 segment（`PT_LOAD`/`PT_INTERP`/`PT_DYNAMIC`/`PT_GNU_RELRO`）。
3. **三类目标文件**：`ET_REL`（未定地址）、`ET_EXEC`（固定地址）、`ET_DYN`（PIC，`.so` 与 PIE）。
4. **静态链接两件事**：每个未定义符号找到唯一定义；按重定位表改写引用点。`.a` 按需抽取，顺序"使用者在前"。
5. **PIC 的意义**：代码段不含绝对地址，可跨进程共享；代价是 GOT 间接与一次跳转。
6. **GOT/PLT**：PLT 桩首次触发解析并写 GOT，之后一次间接跳转；`-z now` 改为装载时全部绑定，配合 `-z relro` 得到只读 GOT。
7. **查找顺序**：RPATH（无 RUNPATH 时）→ `LD_LIBRARY_PATH` → RUNPATH（仅直接依赖）→ `ld.so.cache` → 默认目录。
8. **装载**：`execve` → `load_elf_binary` 映射段、读 `PT_INTERP` → `ld.so` 自举/重定位/构造器 → `_start` → `__libc_start_main` → `main`。
9. **调用约定**：`rdi/rsi/rdx/rcx/r8/r9` 传参，`rax` 返回，`rbx/rbp/r12-r15` 被调用者保存，`call` 前 16 字节对齐，128 字节红区。
10. **防护组合**：canary + NX + RELRO + ASLR/PIE + CET，单层都可绕过，必须组合；`readelf -l/-d/-n` 可自查。
11. **排错三板斧**：`nm -A` 找定义、`readelf -r/-s` 看引用、`LD_DEBUG=libs,bindings` 看运行期绑定。
12. **一句话**：编译决定"代码长什么样"，链接决定"符号指向哪"，装载决定"代码住在哪"，运行期才决定"调用怎么发生"。

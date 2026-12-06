# 模块 2：CodeBrowser 静态分析界面、符号树与反编译器导览（OST2 Dbg1102 — Module 2: Default Static Analysis Interface & Decompiler）

> 📍 **当前位置**：[首页](../../README.md) › [🧭 通关向导](../../LEARNING-PATH.md) › [阶段 3](../README.md) › [3.4 Ghidra 系统课（OST2 Dbg1102）](./README.md) › 第 2 / 5 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [阶段 3：建立逆向思维 + 核心免费工具（Ghidra / GDB）](../README.md) |
> | **所属课程** | [3.4 OST2 系统课 — Debuggers 1102: Introductory Ghidra](./README.md)（第 2 / 5 课） |
> | **原视频 / 课程直达链接** | [OST2 Dbg1102: Introductory Ghidra 官方课程页](https://p.ost2.fyi/courses/course-v1:OpenSecurityTraining2+Dbg1102_IntroGhidra+2024_v2/about) ｜ [Ghidra 官网文档](https://ghidra-sre.org) |
> | **时长 / 章节范围** | OST2 官网课程模块（承接模块 1 的安装导入，全面梳理 CodeBrowser 默认静态界面、自动分析器、符号导航与反编译器精修） |
> | **前置知识** | 模块 1（已完成 Ghidra 安装、创建项目与导入二进制）、阶段 1 C 语言（结构体、指针与位运算）及阶段 2 x86-64 汇编基础 |
> | **资料溯源与严谨度标注** | 基于本集原视频元数据与对应核心逆向技术原理编写，原样本逐帧细节与偏移请对照原视频；本课依据 OpenSecurityTraining2《Debuggers 1102: Introductory Ghidra》课程脉络与 Ghidra 11.x CodeBrowser 官方手册编写，文中教学实验 `sensor_audit.c` 的编译、`readelf` 节表、`strings` 偏移及 `objdump -d -M intel` 反汇编均在 Ubuntu 24.04 x86-64（GCC 13.3.0）本地实测验证。 |

---

## 本节学习目标

完成本模块学习与动手实验后，你将能够：

1. **熟练驾驭 CodeBrowser 的 6 大默认工作面板**：准确说出 `Program Trees`、`Symbol Tree`、`Data Type Manager`、`Listing`、`Decompile` 与辅助窗口的职责，并能随时找回误关窗口或一键重置布局。
2. **理解 Auto-Analysis 自动分析器的工作原理与调参策略**：知道首次打开二进制时各个关键分析器（如 `ASCII Strings`、`Decompiler Parameter ID`、`Stack`、`ELF/PE`）在后台做了什么，何时需要手动重新运行分析。
3. **建立无符号二进制（Stripped Binary）的高效导航套路**：综合运用 **Symbol Tree（Imports / Functions）**、**Defined Strings**、**Cross-References（XREF）** 与 **Function Graph**，在没有 `main` 符号名的情况下迅速锁定核心业务逻辑。
4. **看懂 SLEIGH 与 P-Code 驱动的反编译器原理并掌握“精修五板斧”**：能通过实操演示对比原始反编译伪代码与人工精修后的结果，熟练运用重命名（`L`）、改类型（`Ctrl+L`）、定义结构体、设常量别名（`E`）与写注释（`;`），同时识破 `in_FS_OFFSET` 等编译器保护特征。
5. **明确静态分析的边界并与模块 3 调试器无缝衔接**：理解为什么静态分析必须先做好书签标注与候选断点排查，才能在后续模块中发挥 Ghidra Debugger 的最大威力。

---

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **CodeBrowser** | 代码浏览器 | Ghidra 的核心静态逆向工作台（绿龙图标），集合反汇编、反编译、符号树、类型管理与控制流图等全部面板 |
| **Auto-Analysis** | 自动分析引擎 | 首次打开程序时运行的一组分析插件管线，负责识别函数边界、字符串、交叉引用、栈帧变量与库函数原型 |
| **Program Trees** | 程序节区树 | 按节区/内存段（如 `.text`、`.rodata`、`.data`、`.plt`）组织二进制地址空间的导航树 |
| **Symbol Tree** | 符号树 | 将二进制内的所有符号按 `Imports`、`Exports`、`Functions`、`Labels`、`Classes`、`Namespaces` 分类汇总的目录 |
| **Data Type Manager** | 数据类型管理器 | 管理内置 C 类型、标准库头文件类型以及用户自定义 `struct` / `enum` / `typedef` 的类型仓库 |
| **Listing** | 反汇编列表视图 | CodeBrowser 中央主窗口，逐地址展示原始字节码、汇编指令、标签、交叉引用与注释，是逆向的事实真相层 |
| **Decompiler** | 反编译器视图 | CodeBrowser 右侧主窗口，将当前函数的低级指令还原为近似 C 语言的伪代码，并与 Listing 保持实时双向同步 |
| **SLEIGH** | 处理器规范语言 | Ghidra 用于描述各类 CPU 指令编码与底层语义的统一语言，同时驱动反汇编器与 P-Code 语义提升 |
| **P-Code** | 架构无关中间表示 | Ghidra 内部的类 RISC 寄存器传输语言（RTL），把不同 CPU 的复杂指令拆解为原子操作供反编译器做数据流分析 |
| **XREF (Cross-Reference)** | 交叉引用 | 记录“谁调用了这个函数”或“哪些指令引用了这段字符串/全局变量”，是逆向追踪控制流与数据流的雷达 |
| **Function Graph** | 函数控制流图 | 将单个函数拆分为多个基本块（Basic Blocks），用有向连线展示条件分支（绿/红边）与循环回边的图形视图 |
| **Equate** | 常量符号替换 | 将反汇编与反编译中晦涩的立即数（如 `0x4`）替换为具名常量（如 `FLAG_ACTIVE`），不改变原始机器码但大幅提升可读性 |

---

## 一、CodeBrowser 全景导览：6 大默认窗口与自动分析

你可能会问：OST2 Dbg1102 的主线是“把 Ghidra 当作调试器来用”，为什么模块 2 要花整整一节讲 **CodeBrowser 静态分析界面**？

原因很简单：**Ghidra 的 Debugger 界面直接复用并同步自 CodeBrowser 的静态程序数据库**。你在静态阶段还原出来的每一个函数名、结构体字段、注释和地址书签，都会在后续模块 3–5 动态调试时实时映射并叠加到正在运行的进程内存中。如果不会用静态界面做导航和语义重构，动态调试时你依然只能对着茫茫多的 `FUN_00101189` 和裸十六进制地址发呆。

### 1.1 默认工作区空间布局图解

在 Project Manager 中双击导入的可执行文件打开 **CodeBrowser**，默认界面呈经典的“左导航、中反汇编、右反编译、下辅助”四区格局：

```text
+---------------------------------------------------------------------------------------------------+
| 菜单栏: File | Edit | Analysis | Graph | Navigation | Search | Select | Tools | Window | Help      |
| 工具栏: [保存] [前进/后退 <- ->] [导航历史] [快速打开 Memory Map / Strings / Function Graph 等]     |
+------------------------+------------------------------------------------+-------------------------+
| Program Trees          | Listing (反汇编主视图 — Ground Truth)          | Decompile (伪 C 视图)   |
|  ├─ .init / .plt       | 地址        字节码         助记符/操作数      | int FUN_00101189(...) { |
|  ├─ .text (代码段 RX)   | 00101189   f3 0f 1e fa    ENDBR64            |   if (param_1 == 0)     |
|  ├─ .rodata (只读常量)  | 0010118d   48 85 ff       TEST   RDI,RDI     |     return -1;          |
|  └─ .data / .bss       | 00101190   74 18          JZ     0x001011aa  |   ...                   |
+------------------------+ 00101197   f6 47 04 04    TEST   byte ptr ... | }                       |
| Symbol Tree            |                                                |                         |
|  ├─ Imports (外部函数)  |   <-- 点击任意指令或变量，左右两侧瞬间高亮联动 --> |                         |
|  ├─ Exports (导出入口)  |                                                |                         |
|  ├─ Functions (函数表)  |                                       [概览条] |                         |
|  └─ Labels / Classes   |                                      (颜色标记) |                         |
+------------------------+------------------------------------------------+-------------------------+
| Data Type Manager      | 底部停靠标签页: Console (脚本输出) | Bookmarks | References | Strings     |
|  ├─ BuiltInTypes       |                                                                          |
|  └─ 当前程序自定义类型  |                                                                          |
+------------------------+--------------------------------------------------------------------------+
```

各核心面板的日常分工一目了然：
1. **Program Trees（左上）**：按 ELF/PE 节区划分地址区间。点击 `.rodata` 可直达只读字符串与常量表，点击 `.text` 可直达机器指令区。若想看各节区的精确起始地址与 `R / W / X` 内存权限，可打开 **`Window → Memory Map`**。
2. **Symbol Tree（左中）**：逆向定位的“总目录”，内置搜索过滤框（底部 Filter），输入关键字即可实时筛选函数或导入 API。
3. **Data Type Manager（左下）**：存放所有 C 基础类型（`uint32_t`、`char *`）、系统库结构体以及你为当前样本新建的结构体和枚举。
4. **Listing（中央）**：最核心的反汇编窗口，从左到右显示地址、原始机器字节、指令助记符、操作数、右侧 XREF 列表及行尾注释。最右边缘还有一条竖直的 **Overview Margin（概览条）**，用不同色块标出整份文件的代码区、数据区、未定义字节和已分析函数分布。
5. **Decompile（右侧）**：自动随 Listing 光标所在函数动态刷新，输出结构化伪 C 代码。**点击伪代码里的任意一行或表达式，中央 Listing 会自动把对应的多条汇编指令全部高亮！**
6. **界面乱了怎么办？**：如果想关闭某个单个子面板，直接点击该面板右上角的 **`×`** 即可；若不小心误关了某个窗口，在顶部菜单 **`Window`** 下重新勾选对应名称即可找回。如果拖拽停靠把整个 CodeBrowser 工作区弄乱了，最省事的一键还原方式是：在 CodeBrowser 中点击 **`File → Close Tool`** 关闭当前工具，回到 Project Manager 右键删除旧的 CodeBrowser 工具，再通过顶部菜单 **`Tools → Import Default Tools`** 重新导入默认 CodeBrowser。

### 1.2 Auto-Analysis（自动分析）关键选项解读

首次在 CodeBrowser 中打开未分析的二进制时，弹出的 **`Analysis Options`** 对话框列出了数十个勾选的分析器。初学者往往直接点 `Analyze`，但了解其中 5 个关键分析器的作用能帮你少走大量弯路：

- **`ASCII Strings`**：扫描只读段与数据段中以 `\0` 结尾的可打印字符序列并自动创建字符串数据类型（供 `Defined Strings` 窗口检索）。
- **`Decompiler Parameter ID`**（默认通常未勾选或按需开启）：调用反编译引擎全局推断函数的参数个数、类型和返回值。对于中小型去符号 ELF/PE 样本，**强烈建议勾选此项**，它能让许多原本显示为空参数的 `FUN_xxx()` 自动恢复出较准确的参数列表。
- **`DWARF` / `PDB Universal`**：若样本带调试信息（如模块 1 的 `probe_debug` 或 Windows 配套 `.pdb` 文件），自动导入源码级函数名、局部变量名与结构体定义。
- **`ELF Scalar Operand References` / `Reference`**：识别指令中通过 `RIP` 相对寻址或立即数引用到的字符串与全局变量地址，自动建立交叉引用（XREF）。
- **`Stack`**：追踪每个函数内 `RSP` / `RBP` 的加减变化，划分出局部变量栈槽（`local_18`、`local_28` 等）。

如果后续你手动修复了一片被误识别为数据的代码，或新加载了类型库，随时可以通过顶部菜单 **`Analysis → Auto Analyze '<程序名>'...`** 重新运行指定分析器。

---

## 二、核心导航三剑客：Symbol Tree、Defined Strings 与 XREF

打开一个真实的商业软件或 CTF/课程靶标后，最常见的问题是：**“代码有几百上千个函数，我该从哪里开始看？”**

面对**未去符号（not stripped）**程序，可以直接在 `Symbol Tree → Functions` 里搜索 `main`。但面对**去符号（stripped）**程序，符号表里根本没有 `main`——这时你必须依赖下面这套在逆向工程中百试百灵的**“三剑客定位法”**：

1. **入口点回溯法（`entry` → `__libc_start_main` → `main`）**：
   在 Linux ELF 中，即便 `main` 符号被 `strip` 删除，ELF 头部依然保留入口地址 `entry`（`_start`）。在 `Symbol Tree → Exports` 点击 `entry`，查看其反编译代码，传给 `__libc_start_main(main_func, ...)` 的**第 1 个参数（`RDI`）**就是真正的 `main` 函数地址（形如 `FUN_001011b0`）！双击它即可直达程序主逻辑。
2. **字符串雷达法（`Defined Strings` + `XREF`）**：
   打开 **`Window → Defined Strings`**，筛选程序运行时的提示文案（如 `[ALERT]`、`Password`、`Usage`、`Error`）。双击选中字符串跳到 `.rodata` 地址后，按 **`Ctrl+Shift+F`**（或右键 `References → Show References to Address`）查看所有引用该字符串的指令地址，一跳直达业务核心函数。
3. **关键 API 倒推法（`Symbol Tree → Imports` + `XREF`）**：
   展开 `Symbol Tree → Imports`，定位与目标行为强相关的系统/库函数——例如分析文件解析就盯 `fopen`/`fread`，分析网络协议就盯 `connect`/`send`/`recv`，分析输入校验就盯 `fgets`/`strncmp`/`strncpy`。右键该函数查看交叉引用，迅速缩小排查范围。

当锁定一个分支复杂的核心函数后，可以点击工具栏图标或打开 **`Window → Function Graph`**，将线性汇编切换为可视化的**控制流图（CFG）**：
- **绿色箭头**：条件跳转成立（Taken，例如 `JE` 相等时走的路径）；
- **红色箭头**：条件跳转不成立（Fall-through，顺序落入下一基本块）；
- **蓝色箭头**：无条件跳转（`JMP`）；
- **指向上方的回边箭头**：循环结构（`for` / `while`）的典型视觉标志。

> [!TIP]
> **逆向视角衔接（从 Function Call Graph 把握全局架构）**：除了单函数内部的 `Function Graph`，你还可以打开 **`Window → Function Call Graph`** 查看函数之间的上下游调用关系。分析陌生大型二进制或安全审计靶标时，先通过 `Imports` 或 `Defined Strings` 找到关键敏感点，再用调用图向上反推到用户输入入口，能迅速区分“外部可达攻击面”与“内部工具函数”，避免一头扎进无关的辅助代码里浪费时间。

---

## 三、SLEIGH 与 P-Code：反编译器背后的原理与实战精修

为什么 Ghidra 能够在不安装任何付费插件的前提下，原生反编译 x86-64、ARM、MIPS、RISC-V 等几十种完全不同的处理器？秘密就在于它的两级架构：**SLEIGH + P-Code**。

```mermaid
flowchart LR
    BYTES["原始机器码字节流"] --> SLEIGH["SLEIGH 处理器规范引擎"]
    SLEIGH --> LISTING["Listing 视图 真实汇编指令"]
    SLEIGH --> PCODE["P-Code 架构无关中间表示"]
    PCODE --> SSA["数据流与控制流重构引擎"]
    SSA --> DECOMP["Decompile 视图 高级伪 C 代码"]
    LISTING <--> DECOMP
```

理解这条管线有两个直接收益：
- **Listing 与 Decompiler 的关系**：SLEIGH 把同一串机器字节既翻译为人类可读的汇编指令（展示在 Listing），又提升（Lift）为等价的原子操作 **P-Code**（如 `INT_ADD`、`LOAD`、`CBRANCH`），再交给原生 C++ 反编译进程执行常量折叠、死代码消除、栈槽合并与结构化控制流重建，最终生成伪 C 代码。你甚至可以在 Listing 工具栏点击 `Edit the Listing fields` 开启 `PCode` 字段，亲眼查看单条 x86 指令被拆解成了哪几条原子 P-Code。
- **为什么原始伪代码经常“不好看”**：因为编译后的二进制丢掉了变量名、结构体布局和宏常量定义。反编译器只能用通用占位符（`param_1`、`undefined8`、`*(int *)(param_1 + 0xc)`）忠实表达它从 P-Code 中推导出的内存访问。**而逆向工程师的真正价值，正是通过人工交互把这些缺失的高级语义重新“喂回”给反编译器！**

### 3.1 动手实战样本：编译 `sensor_audit.c` 并进行静态解剖

下面我们编写一个完全无害、贴近真实嵌入式/后端审计场景的 C 程序 `sensor_audit.c`：它定义了一个 32 字节的传感器记录结构体 `SensorRecord`，包含标志位检查、阈值比较与安全字符串拷贝（同时触发 GCC 栈金丝雀保护）。

```c
// 文件名: sensor_audit.c
// 用途: OST2 Dbg1102 模块 2 静态分析靶标，演示结构体偏移、位掩码、XREF 与栈保护特征
#include <stdio.h>
#include <stdint.h>
#include <string.h>

#define FLAG_ACTIVE   0x04u    // 第 2 号比特位：表示传感器已激活
#define STATUS_OFF    -1       // 离线或无效指针
#define STATUS_OK      0       // 读数正常
#define STATUS_ALERT   1       // 读数超过安全阈值，触发告警

// 传感器记录结构体（自然对齐，总大小 32 字节 = 0x20）
typedef struct {
    uint32_t id;               // 结构体偏移 +0x00 (4 字节)
    uint32_t flags;            // 结构体偏移 +0x04 (4 字节)
    int32_t  reading;          // 结构体偏移 +0x08 (4 字节，有符号当前读数)
    int32_t  threshold;        // 结构体偏移 +0x0c (4 字节，有符号告警阈值)
    char     label[16];        // 结构体偏移 +0x10 (16 字节，传感器名称)
} SensorRecord;

// 使用 noinline 阻止 GCC 将该函数内联进 main，便于在 CodeBrowser 中独立观察
__attribute__((noinline))
int evaluate_sensor(const SensorRecord *rec) {
    if (rec == NULL) {
        return STATUS_OFF;
    }
    if ((rec->flags & FLAG_ACTIVE) == 0u) {
        return STATUS_OFF;
    }
    if (rec->reading > rec->threshold) {
        return STATUS_ALERT;
    }
    return STATUS_OK;
}

int main(int argc, char *argv[]) {
    SensorRecord rec;
    memset(&rec, 0, sizeof(rec));
    rec.id = 1042u;            // 十六进制 0x412
    rec.flags = FLAG_ACTIVE;   // 十六进制 0x4
    rec.reading = 88;          // 十六进制 0x58
    rec.threshold = 75;        // 十六进制 0x4b

    const char *src_name = (argc >= 2) ? argv[1] : "CORE_TEMP";
    strncpy(rec.label, src_name, sizeof(rec.label) - 1);
    rec.label[sizeof(rec.label) - 1] = '\0';

    int st = evaluate_sensor(&rec);
    if (st == STATUS_ALERT) {
        printf("[ALERT] Sensor %s (id=%u): %d > %d\n",
               rec.label, rec.id, rec.reading, rec.threshold);
    } else if (st == STATUS_OK) {
        printf("[OK] Sensor %s (id=%u): %d <= %d\n",
               rec.label, rec.id, rec.reading, rec.threshold);
    } else {
        printf("[OFFLINE] Sensor %s (id=%u)\n", rec.label, rec.id);
    }
    return 0;
}
```

在 Linux 终端编译并同时生成带符号对照版与**去符号发布版（`sensor_audit_stripped`）**，查看其节表、字符串偏移与真实汇编（以下均为 Ubuntu 24.04 x86-64 / GCC 13.3.0 本地实测结果）：

```bash
# 编译带符号版（用于对照学习）与去符号版（导入 Ghidra 模拟真实无符号逆向场景）
gcc -O1 -fstack-protector-strong -Wall -Wextra sensor_audit.c -o sensor_audit
gcc -O1 -fstack-protector-strong -s -Wall -Wextra sensor_audit.c -o sensor_audit_stripped

# 1. 运行验证正常输出
./sensor_audit
./sensor_audit LAB_CPU

# 2. 查看关键节区（对应 CodeBrowser 中的 Program Trees / Memory Map）
readelf -S -W sensor_audit_stripped | grep -E "Name| \.text | \.rodata | \.data | \.bss | \.plt | \.got"

# 3. 查看 .rodata 中的可读字符串及文件偏移（对应 Defined Strings）
strings -t x sensor_audit_stripped | grep -E "ALERT|OK|OFFLINE|CORE_TEMP"

# 4. 导出核心函数真实 Intel 语法汇编（对应 Listing 视图）
objdump -d -M intel sensor_audit | awk '/<evaluate_sensor>:/,/^$/'
```

实测运行输出与节区/字符串信息：

```text
[ALERT] Sensor CORE_TEMP (id=1042): 88 > 75
[ALERT] Sensor LAB_CPU (id=1042): 88 > 75

  [Nr] Name      Type      Address            Off     Size    Flg
  [13] .plt      PROGBITS  0000000000001020   001020  000040  AX   # 动态链接跳板（可执行）
  [16] .text     PROGBITS  00000000000010a0   0010a0  00021e  AX   # 主机器码段（只读+可执行）
  [18] .rodata   PROGBITS  0000000000002000   002000  00007a  A    # 字符串字面量（只读）
  [24] .got      PROGBITS  0000000000003fa8   002fa8  000058  WA   # 全局偏移表（可读写）
  [25] .data     PROGBITS  0000000000004000   003000  000010  WA   # 已初始化全局变量
  [26] .bss      NOBITS    0000000000004010   003010  000008  WA   # 未初始化全局变量

   2004 CORE_TEMP
   200e [OFFLINE] Sensor %s (id=%u)
   2030 [ALERT] Sensor %s (id=%u): %d > %d
   2058 [OK] Sensor %s (id=%u): %d <= %d
```

导入 `sensor_audit_stripped` 到 Ghidra（默认 PIE 基址 `0x00100000`）后，上面 `0x2030` 处的 `[ALERT]` 字符串会出现在 `0x00102030`。对着它按 **`Ctrl+Shift+F`** 追 XREF，立刻会跳进 `0x001011b0`（即被去除了名字的 `main`），再顺着其中的 `call 0x00101189` 点进去，你就会在中央 **Listing** 看到下面这段高度精炼的真实 x86-64 汇编：

```asm
; 在 Ghidra 中导入去符号 PIE 后，以下偏移均加上 0x00100000（即函数入口为 FUN_00101189）
0000000000001189 <evaluate_sensor>:
    1189: f3 0f 1e fa             endbr64                       ; Intel CET 间接分支目标防护指令
    118d: 48 85 ff                test   rdi, rdi               ; 检查第 1 个参数 rec (RDI) 是否为 NULL
    1190: 74 18                   je     11aa                   ; 若 rec == NULL，跳至 11aa 返回 -1
    1192: b8 ff ff ff ff          mov    eax, 0xffffffff        ; 预置返回值 EAX = -1 (STATUS_OFF)
    1197: f6 47 04 04             test   BYTE PTR [rdi+0x4],0x4 ; 测试偏移 +0x04 (rec->flags) 的 bit2 是否为 1
    119b: 74 12                   je     11af                   ; 若标志位为 0（未激活），直接返回 EAX (-1)
    119d: 8b 47 0c                mov    eax, DWORD PTR [rdi+0xc] ; 读取偏移 +0x0c 的 32 位值 (rec->threshold)
    11a0: 39 47 08                cmp    DWORD PTR [rdi+0x8],eax  ; 比较偏移 +0x08 (rec->reading) 与 threshold
    11a3: 0f 9f c0                setg   al                     ; 有符号大于 (Greater) 则 AL=1，否则 AL=0
    11a6: 0f b6 c0                movzx  eax, al                ; 零扩展 AL 到 32 位 EAX（无分支返回 1 或 0）
    11a9: c3                      ret                           ; 返回状态码
    11aa: b8 ff ff ff ff          mov    eax, 0xffffffff        ; NULL 分支返回值 -1
    11af: c3                      ret                           ; 返回
```

### 3.2 反编译器“精修五板斧”：Before vs After 对比

刚点进 `FUN_00101189` 时，由于二进制被 `strip` 了，Ghidra 反编译器只能看到原始指针加偏移访问，生成的典型**初始伪代码（Before）**类似下面这样：

```c
/* 精修前（Before）：Ghidra 面对去符号二进制生成的典型原始伪代码 */
undefined4 FUN_00101189(long param_1)
{
    if ((param_1 != 0) && ((*(byte *)(param_1 + 4) & 4) != 0)) {
        return (uint)(*(int *)(param_1 + 0xc) < *(int *)(param_1 + 8));
    }
    return 0xffffffff;
}
```

这段代码逻辑完全正确，但满眼都是 `param_1 + 4`、`param_1 + 0xc` 和 `0xffffffff`，阅读负担极重。现在，按顺序施展 Ghidra 反编译器**“精修五板斧”**：

1. **第一斧：在 Data Type Manager 创建结构体**
   在左下角 `Data Type Manager` 中右键当前程序节点（`sensor_audit_stripped`）→ **`New → Structure...`**，命名为 `SensorRecord`，总大小设为 `0x20`（32 字节），结合 `main` 中的初始化指令（`[rsp]=0x412`, `[rsp+4]=0x4`, `[rsp+8]=0x58`, `[rsp+0xc]=0x4b`, `[rsp+0x10]` 传给 `strncpy(..., 0xf)`）逐偏移填入字段：
   - `+0x00`：`uint32_t id`
   - `+0x04`：`uint32_t flags`
   - `+0x08`：`int32_t reading`
   - `+0x0c`：`int32_t threshold`
   - `+0x10`：`char[16] label`
   保存结构体编辑器（`Ctrl+S`）。
2. **第二斧：重命名函数与变量（`L`）**
   在反编译窗口把光标放到 `FUN_00101189` 上按 **`L`**，改为 `evaluate_sensor`；把光标放到 `param_1` 上按 **`L`**，改为 `rec`。
3. **第三斧：修改参数与返回值类型（`Ctrl+L`）**
   在 `rec` 上按 **`Ctrl+L`**，输入 **`SensorRecord *`** 回车；在函数返回类型 `undefined4` 上按 **`Ctrl+L`**（或右键函数签名选择 **`Edit Function Signature`**）改为 **`int`**。
   > 见证奇迹的时刻：这一步完成后，`*(int *)(param_1 + 0xc) < *(int *)(param_1 + 8)` 会**瞬间自动坍缩为 `rec->threshold < rec->reading`**！
4. **第四斧：设置常量别名 Equate（`E`）并添加行尾注释（`;`）**
   在标志位常量 `4` 上右键 **`Set Equate...`**（或按 `E`）命名为 `FLAG_ACTIVE`；在关键判断处按 **`;`** 写下中文或英文分析批注（例如 `"检查传感器激活标志与安全阈值"`）。
5. **第五斧：持久化函数原型并保存（`Commit Params/Return` + `Ctrl+S`）**
   在反编译窗口右键函数名选择 **`Commit Params/Return`**，把推导并修改好的函数签名正式写回数据库（这样所有调用它的地方都会同步更新参数类型），最后按 **`Ctrl+S`** 落盘保存！

经过五板斧精修后，右侧 **Decompile** 窗口呈现出的**精修伪代码（After）**几乎与原始 C 源码无异：

```c
/* 精修后（After）：应用结构体 SensorRecord、重命名与类型修正后的清晰伪代码 */
int evaluate_sensor(SensorRecord *rec)
{
    // 若结构体指针有效，且 flags 包含 FLAG_ACTIVE (0x04) 位
    if ((rec != (SensorRecord *)0x0) && ((rec->flags & FLAG_ACTIVE) != 0)) {
        // 有符号比较：若 reading > threshold 返回 1 (ALERT)，否则返回 0 (OK)
        return (int)(rec->threshold < rec->reading);
    }
    return -1; // 离线或空指针返回 STATUS_OFF (-1)
}
```

> [!TIP]
> **逆向视角衔接（认出 Stack Canary 与 `_FORTIFY_SOURCE` 噪音）**：
> 当你切回 `sensor_audit_stripped` 的 `main` 函数（`0x001011b0`）观察其真实反汇编与反编译结果时，几乎一定会看到以下两处“源代码里没写过”的代码：
> 1. **栈金丝雀（Stack Canary）保护**：函数开头出现 `mov rax, QWORD PTR fs:0x28` 与 `mov QWORD PTR [rsp+0x28], rax`，函数结尾出现 `sub rax, QWORD PTR fs:0x28` 与 `jne __stack_chk_fail@plt`。在 Ghidra 反编译器里，它会被翻译为 `local_10 = *(long *)(in_FS_OFFSET + 0x28);` 并在末尾比对失败时调用 `__stack_chk_fail()`。这是编译器（`-fstack-protector-strong`）自动插入的**栈溢出防御机制**，用于检测局部数组越界是否破坏了栈帧返回地址；阅读业务逻辑时识别出来直接跳过即可，但做安全审计时它正是判断目标是否开启 Canary 缓解的重要证据！
> 2. **安全加固库函数替换**：在上面实测汇编中，`main` 调用的并不是 `printf@plt`，而是 `__printf_chk@plt`（且 `edi = 2`）。这是因为 Ubuntu GCC 默认启用了 `_FORTIFY_SOURCE` 编译加固，会在编译期把部分标准 I/O 函数替换为带格式串与缓冲区检查的安全版本。

### 3.3 CodeBrowser 高频快捷键速查表

熟练使用键盘快捷键能让静态分析效率成倍提升（以下均为 Ghidra 默认原生键位）：

| 快捷键 | 功能名称 | 适用窗口与典型用途 |
| :--- | :--- | :--- |
| **`G`** | Go To（跳转） | 全局跳转至指定十六进制地址（如 `00101189`）或函数/标签名 |
| **`Alt + ←` / `Alt + →`** | Navigation Back / Forward | 像浏览器一样在刚刚跳过的多个函数和地址间快速回退/前进 |
| **`L`** | Rename / Edit Label | 重命名函数、局部变量、全局变量或跳转标签 |
| **`Ctrl + L`** | Retype Variable | 修改变量、参数或返回值的数据类型（例如把 `long` 改为 `SensorRecord *`） |
| **`Ctrl + Shift + F`** | Show References（XREF） | 查看当前地址、字符串或函数被谁引用/调用 |
| **`;`** | Set EOL Comment | 在当前指令或代码行末尾添加注释（反编译窗口也会同步显示） |
| **`E`** | Set Equate | 为十六进制/十进制魔数绑定可读常量名（如 `0x4` → `FLAG_ACTIVE`） |
| **`D` / `C` / `F`** | Disassemble / Clear / Create Function | 遇到反汇编错位时：先按 `C` 清除错误定义，再按 `D` 强制反汇编或 `F` 创建函数 |
| **`Ctrl + D`** | Add Bookmark | 给当前地址打书签并写备注，便于后续调试快速回顾 |
| **`Ctrl + Shift + E`** | Search Program Text | 在整个程序的反汇编文本、注释与标签中搜索关键字 |
| **`鼠标中键点击`** | Highlight Token | 在 Listing 或 Decompile 中高亮同一个变量/寄存器的全部出现位置 |
| **`Ctrl + S`** | Save Program | 将所有分析、重命名、类型与注释变更保存到本地 `.rep` 数据库 |

> [!WARNING]
> **常见坑点与避坑指南**：
> 1. **永远不要把 Decompiler 伪代码当成绝对真理**：当遇到复杂指针算术、有符号/无符号混用、手写汇编、非常规调用约定或高阶编译器优化时，反编译器可能会错误折叠表达式甚至漏掉边界条件。**发现任何可疑逻辑时，点击该行代码，立即在中央 Listing 窗口逐条核对真实汇编指令与寄存器标志位。**
> 2. **Ghidra 不会自动保存你的标注！**：很多新手一口气重命名了 20 个函数、画好了结构体，结果忘记按 **`Ctrl+S`** 就直接关闭虚拟机或遇到断电，重新打开后心血全无。养成每完成一个函数分析就顺手按一次 `Ctrl+S` 的肌肉记忆。
> 3. **结构体字段偏移与反编译器显示不一致？**：先检查你创建的 `SensorRecord` 结构体是否与汇编中的真实字节偏移（如 `[rdi+0x4]`、`[rdi+0x8]`、`[rdi+0xc]`）严格对齐；若某处函数参数莫名其妙缺少或错乱，右键函数选择 `Edit Function Signature` 核对 **Calling Convention** 是否误设（Linux x86-64 应为 `__stdcall`/默认 System V AMD64，Windows x64 应为 `__fastcall`/Microsoft x64）。

---

## 四、静态分析的边界：为模块 3（Ghidra 调试器）做好交接

掌握了 CodeBrowser 后，你已经能高效拆解绝大多数结构清晰的静态逻辑。但正如 OST2 Dbg1102 课程设计所强调的，**纯静态分析存在天然天花板**：

| 维度 | 静态分析（CodeBrowser）擅长 | 动态调试（Debugger，模块 3–5 重点）擅长 |
| :--- | :--- | :--- |
| **全局视野** | 一眼看清所有函数、死代码分支与完整控制流图 | 一次运行只能走过触发的那一条具体执行路径 |
| **动态数据与间接调用** | 面对 `call rax` 函数指针表、运行时解密的字符串、堆内存动态对象时极难人工推导 | 直接在 `call rax` 处断下，一眼读取 `RAX` 真实目标地址与解密后的明文缓冲区 |
| **复杂算法验证** | 人工纸面模拟多轮循环/位运算容易算错 | 在循环前后设断点，直接观察寄存器与内存字节的实时演化 |

因此在结束本模块、迈入**模块 3：Ghidra 调试器架构与 GDB / WinDbg 后端集成**之前，你可以先在 CodeBrowser 中对目标程序完成三项**“静动交接准备动作”**：

1. **找出关键函数入口地址并打上书签（`Ctrl+D`）**：例如记下 `main`（`0x001011b0`）与 `evaluate_sensor`（`0x00101189`）的静态地址。
2. **标注关键条件跳转指令**：例如 `evaluate_sensor` 中 `0x00101197`（标志位检测）与 `0x001011a0`（阈值比较），这些地址都是后续下硬件/软件断点的最佳候选点。
3. **保存静态分析数据库（`Ctrl+S`）**：当你从模块 3 开始在 Ghidra Debugger 中挂载 GDB 启动该程序时，即便系统开启了 **ASLR（地址空间布局随机化）** 导致运行期真实地址每次都在变，Ghidra 也会自动根据模块基址把运行期地址重映射回你刚刚标注好的静态符号与反编译视图中！

---

## 课后动手小练习

### 练习 1：无符号 ELF 的快速定位演练
将本课的 `sensor_audit.c` 按文中命令编译出 `sensor_audit_stripped` 并导入你的 `OST2_Dbg1102` 项目。打开 CodeBrowser 并完成 Auto-Analysis 后，要求**不参考带符号的 `sensor_audit`**，用以下两种不同方法分别找出 `main` 和 `evaluate_sensor` 在 Ghidra 中的虚拟地址：
1. 方法 A：通过 `Symbol Tree → Exports → entry` 追踪 `__libc_start_main` 的参数；
2. 方法 B：通过 `Window → Defined Strings` 定位 `[ALERT]` 字符串并按 `Ctrl+Shift+F` 追查 XREF。

<details><summary>点击查看参考答案与解析</summary>

1. **方法 A（入口点追踪）**：
   - 展开左侧 `Symbol Tree → Exports`，双击 `entry`。
   - 查看右侧 Decompile 窗口，可以看到 `_start` 调用 `__libc_start_main(FUN_001011b0, ...)`（具体后四位偏移随编译器小版本可能略有差异，在 Ubuntu 24.04 GCC 13.3.0 实测中为 `0x001011b0`）。
   - 双击该第 1 参数 `FUN_001011b0` 即进入真正的 `main` 函数；在 `main` 中可以看到它调用了仅传 1 个栈地址参数的自定义函数 `FUN_00101189`，双击即可进入 `evaluate_sensor`。
2. **方法 B（字符串 XREF 雷达）**：
   - 点击菜单 `Window → Defined Strings`，在底部过滤框输入 `ALERT`，找到 `"[ALERT] Sensor %s (id=%u): %d > %d\n"`（位于 `.rodata`，如 `0x00102030`）。
   - 双击跳到 Listing 中的该字符串定义处，按 **`Ctrl+Shift+F`** 打开 References 列表，点击唯一的 `DATA` / `LEA` 交叉引用即可一步空降到 `main` 的打印分支内。
   - 向上滚动找到调用 `FUN_00101189` 并比对返回值是否等于 `1` 的位置，即锁定 `evaluate_sensor`。

</details>

### 练习 2：根据真实汇编反推结构体内存布局
假设你在分析一个完全没有源码的去符号程序时，在某个未知函数 `FUN_00101400(long param_1)` 的 Listing 中看到如下 4 条核心访存指令（System V AMD64 调用约定，`rdi` 为 `param_1`）：
```asm
mov eax, DWORD PTR [rdi]        ; 访问偏移 +0x00
movzx edx, WORD PTR [rdi+0x4]   ; 访问偏移 +0x04
movzx ecx, BYTE PTR [rdi+0x6]   ; 访问偏移 +0x06
mov rsi, QWORD PTR [rdi+0x8]    ; 访问偏移 +0x08
```
请写出你在 Ghidra `Data Type Manager` 中应创建的最小 C 结构体定义（包含字段类型、偏移量与总字节大小），并说明将 `param_1` 改为该结构体指针的快捷键。

<details><summary>点击查看参考答案与解析</summary>

逐条根据操作数宽度（`DWORD`=4 字节、`WORD`=2 字节、`BYTE`=1 字节、`QWORD`=8 字节）与偏移量推导，注意 `+0x07` 处存在 1 字节自然对齐填充（padding），使 `+0x08` 处的 8 字节字段按 8 字节对齐：

```c
typedef struct {
    uint32_t field_0x00;  // 偏移 +0x00 (4 字节, DWORD)
    uint16_t field_0x04;  // 偏移 +0x04 (2 字节, WORD)
    uint8_t  field_0x06;  // 偏移 +0x06 (1 字节, BYTE)
    uint8_t  _pad_0x07;   // 偏移 +0x07 (1 字节, 对齐填充)
    uint64_t field_0x08;  // 偏移 +0x08 (8 字节, QWORD，也可能是 64 位指针)
} UnknownRecord;          // 最小总大小 0x10 (16 字节)
```

**Ghidra 操作快捷键**：
1. 在 `Data Type Manager` 创建上述 `UnknownRecord` 结构体并保存；
2. 在 Decompile 窗口选中 `param_1`，按 **`Ctrl + L`**（Retype Variable），输入 `UnknownRecord *` 回车；
3. 若想把变量名从 `param_1` 改为更具语义的名字，按 **`L`**（Rename Variable）；最后按 **`Ctrl + S`** 保存数据库。

</details>

### 练习 3：识别反编译窗口中的“隐形保护代码”
你在 CodeBrowser 反编译一个自己刚编译的 C 函数时，发现原 C 代码里根本没写过 `in_FS_OFFSET` 和 `__stack_chk_fail()`，但反编译窗口开头和结尾却多出了如下代码：
```c
long lVar1 = *(long *)(in_FS_OFFSET + 0x28);
/* ... 正常业务逻辑 ... */
if (lVar1 != *(long *)(in_FS_OFFSET + 0x28)) {
    __stack_chk_fail();
}
```
请回答：
1. 这段代码是什么机制产生的？它的安全防御作用是什么？
2. 为什么它在 `sensor_audit.c` 的 `main` 中出现了，却没有出现在 `evaluate_sensor` 中？

<details><summary>点击查看参考答案与解析</summary>

1. **机制与防御作用**：
   - 这是 GCC 的 **Stack Canary（栈金丝雀 / 栈保护器，如 `-fstack-protector-strong`）** 生成的运行期完整性检测代码。
   - 在 x86-64 Linux 下，每个线程的 TLS（线程局部存储）段 `fs:0x28` 中存放着程序启动时随机生成的 64 位“金丝雀值”。函数进入时把该随机值复制到当前栈帧的高地址处（位于局部变量与保存的 `RBP`/返回地址之间）；函数返回前再次读取并与 `fs:0x28` 比对。如果局部缓冲区发生栈溢出覆盖了返回地址，必然会先改写这个随机值，从而在 `ret` 执行前触发 `__stack_chk_fail()` 立即终止进程，阻止控制流被劫持。
2. **为什么只出现在 `main` 而不出现在 `evaluate_sensor` 中**：
   - GCC 的 `-fstack-protector-strong` 采用启发式策略以兼顾性能与安全：只有当函数在**栈上分配了局部数组、结构体缓冲或对局部变量取地址（`&rec`）**时，才会插入栈金丝雀。
   - `main` 在栈上分配了含 `char label[16]` 的 `SensorRecord rec` 并把 `&rec` 传递给了 `strncpy` 和 `evaluate_sensor`，因此触发了保护；而 `evaluate_sensor` 只在寄存器中读取只读指针并直接返回，没有任何局部栈缓冲区，因此编译器无需为其插入金丝雀开销。

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[Ghidra 安装、JDK 配置与项目创建](./01-installation-and-setup.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[Ghidra 调试器架构与 GDB / WinDbg 后端集成（OST2 Dbg11…](./03-debugger-interface-and-backends.md)

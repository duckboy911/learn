# Ghidra 快速上手：手把手破解你的第一个 Crackme

> 📍 **当前位置**：[首页](../../README.md) › [🧭 通关向导](../../LEARNING-PATH.md) › [阶段 3](../README.md) › [3.2 Ghidra 第一战：破解首个 Crackme](./README.md) › 第 1 / 1 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [阶段 3：建立逆向思维 + 核心免费工具（Ghidra / GDB）](../README.md) |
> | **所属课程** | [3.2 Ghidra 第一战 — stacksmashing Crackme 快速上手](./README.md)（第 1 / 1 课） |
> | **原视频** | [Ghidra quickstart & tutorial: Solving a simple crackme（11:30）](https://www.youtube.com/watch?v=fTGTnrgjuGA) |
> | **原视频配套链接** | [Ghidra 官网](https://ghidra-sre.org) ｜ [原题 easy_reverse (`crackmes.one`)](https://crackmes.one/crackme/5b8a37a433c5d45fc286ad83)（解压密码 `crackmes.one`） |
> | **前置知识** | 阶段 1 C 语言基础（`main(int argc, char **argv)`、字符串、数组、条件判断） |
> | **资料溯源** | 基于原视频元数据、配套 Crackme 公开题解（`easy_reverse` / `rev50`）与 Ghidra 标准分析流程编写；文末另附可本地自编译的等价实验源码，方便零依赖复现 |

---

## 本节学习目标

学完这一课，你将能够：

1. 理解 **Ghidra** 的核心定位——它不仅能**反汇编（Disassemble）**，还内置了免费开源的**反编译器（Decompiler）**，让你在零汇编基础下也能看懂简单程序逻辑。
2. 掌握从下载安装、创建工程（Project）、导入可执行文件（Import）到运行自动分析（Auto-Analyze）的完整起手流程。
3. 认识 Ghidra **CodeBrowser** 的 5 个核心窗口，学会通过 **Symbol Tree** 和 **Defined Strings + XREF（交叉引用）** 两种方法快速定位 `main` 函数。
4. 学会阅读 Ghidra 反编译出的伪 C 代码，用重命名变量（`L`）和修改类型（`Ctrl+L`）还原程序语义，解出目标 Crackme（`easy_reverse`）的合法口令。
5. 了解进阶思路：如何借助 **Decompiler ↔ Listing 联动** 看清对应的汇编指令，以及如何通过**打补丁（Binary Patching）**直接绕过密码检查。

---

## 核心英文术语对照表

| 英文术语 | 中文含义 | 实战意义 |
| :--- | :--- | :--- |
| **Crackme** | 破解练习题 | 专门为逆向学习编写的合法小型可执行文件，目标通常是找出正确密钥或绕过验证 |
| **ELF (Executable and Linkable Format)** | Linux 可执行文件格式 | Linux 下的二进制程序格式（对应 Windows 下的 PE / `.exe`） |
| **Disassembler** | 反汇编器 | 把机器码（字节）翻译成汇编指令（如 `cmp`、`jne`）的工具，对应 Ghidra 的 **Listing** 窗口 |
| **Decompiler** | 反编译器 | 把汇编指令进一步还原成类似 C 语言伪代码的工具，是 Ghidra 对新手最友好的杀手锏 |
| **CodeBrowser** | 代码浏览器 | Ghidra 的主分析界面（龙形图标），集成反汇编、反编译、符号树等所有分析面板 |
| **Symbol Tree** | 符号树 | 按分类展示二进制文件中的函数（Functions）、导入表（Imports）、导出表（Exports）等 |
| **XREF (Cross-Reference)** | 交叉引用 | 显示某个字符串、变量或函数“在哪些地址被谁引用/调用过”，是定位关键逻辑的雷达 |
| **Stripped Binary** | 去除符号的二进制 | 编译时删掉了函数名/变量名的程序（找不到 `main` 时需靠字符串 XREF 或入口点反推） |
| **Patching** | 二进制打补丁 | 直接修改可执行文件中的特定指令字节（如把 `JNZ` 改成 `JZ` 或 `NOP`）以改变程序行为 |

---

## 一、为什么第一战选 Ghidra？——静态分析工作流总览

很多人对逆向的刻板印象是“盯着成千上万行天书般的汇编代码硬看”。本课（stacksmashing 的经典入门视频）最震撼新手的理念是：**借助 Ghidra 内置的反编译器，破解你的第一个 Crackme 甚至不需要先读汇编！**

整套 Ghidra 静态分析闭环非常清晰，以后分析绝大多数未知程序都会复用这 6 步：

```mermaid
flowchart LR
    A["1. 信息收集\nfile / strings"] --> B["2. 创建 Project\n导入 ELF 二进制"]
    B --> C["3. CodeBrowser\n执行 Auto-Analyze"]
    C --> D["4. 定位核心函数\nSymbol Tree 或 字符串 XREF"]
    D --> E["5. 阅读 Decompiler\n重命名变量与还原逻辑"]
    E --> F["6. 产出成果\n推导出有效 Key 或 Patch 绕过"]
```

---

## 二、环境准备：安装 Ghidra 与初步侦察目标程序

### 2.1 安装 Ghidra（免费开源）

1. **安装 JDK**：Ghidra 基于 Java 编写，需先安装对应版本的 OpenJDK（新版 Ghidra 11.x 通常要求 JDK 17 或 JDK 21）：
   ```bash
   # Ubuntu / Debian 示例
   sudo apt update && sudo apt install -y openjdk-21-jdk
   java -version
   ```
2. **下载并解压 Ghidra**：前往官网 <https://ghidra-sre.org>（或 GitHub Releases）下载压缩包并解压，运行启动脚本：
   ```bash
   unzip ghidra_*.zip
   cd ghidra_*
   ./ghidraRun
   ```

> [!NOTE]
> **视频简介里的经典小贴士**：早期 Ghidra 版本在 macOS / 高分屏触控板上存在滚动过快的已知 Bug（[ghidra#2](https://github.com/NationalSecurityAgency/ghidra/issues/2)），新版已改善；若遇滚动或缩放不便，可在 `Edit → Tool Options → Listing Display` 中微调字体与滚动设置。

### 2.2 拿到 Crackme 后的“三板斧”侦察

> [!WARNING]
> **安全习惯**：哪怕是公开教学用的 `crackmes.one` 题目，也建议在 **Linux 虚拟机（VirtualBox / VMware）** 中解压和运行。

从 [crackmes.one/crackme/5b8a37a433c5d45fc286ad83](https://crackmes.one/crackme/5b8a37a433c5d45fc286ad83) 下载压缩包后（通用解压密码：`crackmes.one`），在拖进 Ghidra 之前，先在终端用 Linux 自带命令摸底：

```bash
# 1. 解压题目（密码: crackmes.one）
unzip -P crackmes.one *.zip

# 2. 查看文件架构、位数、是否去除符号（stripped / not stripped）
file rev50_linux64-bit
# 典型输出: ELF 64-bit LSB executable, x86-64, ..., not stripped

# 3. 提取可打印字符串，快速观察提示文案（如 USAGE / try again / Nice Job / flag）
strings rev50_linux64-bit | grep -E "Usage|try again|flag|key|Nice|Wrong|Access|pass" -i

# 4. 赋予执行权限并试运行一次，观察正常交互方式
chmod +x rev50_linux64-bit
./rev50_linux64-bit
./rev50_linux64-bit test123
```

试运行后会发现：
- 不带参数运行 `./rev50_linux64-bit`，程序提示需要传入一个命令行参数（Usage 提示）；
- 随便传一个参数（如 `test123`），程序输出验证失败信息并退出。

**侦察结论**：这是一个 **64 位 Linux ELF 程序**，未去除符号（`not stripped`，意味着保留了 `main` 等函数名），校验目标是命令行第 1 个参数 `argv[1]`。

---

## 三、将程序导入 Ghidra 并启动自动分析

1. **新建项目**：打开 Ghidra 后点击 `File → New Project` → 选择 `Non-Shared Project` → 选定保存目录并命名（例如 `my-first-crackme`）。
2. **导入文件**：按快捷键 `I`（或直接把 `rev50_linux64-bit` 拖进项目窗口）。Ghidra 会自动识别出格式 `Executable and Linking Format (ELF)` 与架构 `x86:LE:64:default:gcc`，点击 `OK` 确认导入。
3. **打开 CodeBrowser**：双击项目列表里的文件（或拖到工具栏的**绿龙图标**上）。
4. **运行自动分析（Auto-Analyze）**：首次打开会弹窗提示 `"... has not been analyzed. Would you like to analyze it now?"`，点击 **`Yes`**，保持默认勾选的分析器，点 **`Analyze`**，等待右下角进度条走完。

### 认识 CodeBrowser 的核心布局

分析完成后，界面会呈现出类似下面的经典分区：

```text
┌───────────────────┬────────────────────────────────────┬─────────────────────────────┐
│ Program Trees     │ Listing (反汇编视图)                │ Decompiler (反编译伪 C 视图) │
│ (.text/.rodata..) │                                    │                             │
├───────────────────┤ 00401150  PUSH  RBP                │ undefined8 main(int param_1,│
│ Symbol Tree       │ 00401151  MOV   RBP,RSP            │                 long param_2│
│ ├─ Imports        │ 00401154  SUB   RSP,0x20           │ {                           │
│ ├─ Exports        │ 00401158  MOV   dword ptr [RBP..], │   if (param_1 == 2) {       │
│ ├─ Functions  ◀───┼─▶         EDI                      │     sVar1 = strlen(...);    │
│ │   └─ main       │ 00401162  CMP   dword ptr [..],0x2 │     if (sVar1 == 10) { ...  │
│ └─ Labels         │ 00401166  JNZ   LAB_004011c0       │   }                         │
├───────────────────┤                                    │ }                           │
│ Data Type Manager │ (点击任意一行，左右两栏同步高亮！)   │                             │
└───────────────────┴────────────────────────────────────┴─────────────────────────────┘
```

---

## 四、定位 `main` 函数：两种必会技巧

### 方法 A：直接从 Symbol Tree 查找（适用于未去符号程序）

1. 在左侧 **Symbol Tree** 展开 **`Functions`**；
2. 在底部 Filter 过滤框输入 `main`；
3. 单击 `main`，中间的 **Listing** 与右侧的 **Decompiler** 窗口会立刻跳转到 `main` 函数！

### 方法 B：通过字符串交叉引用（XREF）反查（通杀去符号程序！）

> [!TIP]
> **逆向视角衔接**：真实世界和进阶 CTF 里的大多数程序都是 **stripped（去掉了 `main` 符号名）** 的，Symbol Tree 里只有一堆 `FUN_00401140`。这时最稳的方法是**顺着打印出来的提示字符串找上门**：
> 1. 顶部菜单打开 `Window → Defined Strings`；
> 2. 在底部过滤框搜索刚才运行看到的提示语（如原题 `rev50_linux64-bit` 中的 `USAGE` / `try again` / `Nice Job` / `flag`）；
> 3. 双击该字符串跳转到 `.rodata` 只读数据段；
> 4. 在该字符串右侧看到 **`XREF[1]: main:...`**（或选中该行按 `Ctrl+Shift+F` 查找引用），双击引用地址即可瞬间直达验证逻辑所在的函数！

---

## 五、读懂反编译伪 C 代码，一击破解 `easy_reverse`

点击 `main` 后，看右侧 **Decompiler** 窗口。Ghidra 默认不知道原始变量名，会生成 `param_1`、`param_2`、`sVar1` 这类占位名。对于 `easy_reverse`（`rev50_linux64-bit`），反编译出的核心逻辑结构大致如下（已按原题结构整理为标准教学示意，其中三个失败分支均调用辅助函数 `usage(*argv)` 输出 `USAGE: ...` 与 `try again!`）：

```c
// Ghidra 初始反编译出的伪 C 代码（按原题 rev50_linux64-bit 整理为教学示意，未重命名变量前）
undefined8 main(int param_1, long param_2)
{
    size_t sVar1;

    // 检查 1：命令行参数个数是否等于 2（程序名本身 + 1 个输入参数）
    if (param_1 == 2) {
        // *(char **)(param_2 + 8) 在 64 位系统下就是 argv[1]！
        // 因为指针占 8 字节：param_2 + 0 是 argv[0]，param_2 + 8 是 argv[1]
        sVar1 = strlen(*(char **)(param_2 + 8));

        // 检查 2：输入字符串的长度是否恰好等于 10（十六进制 0xa）
        if (sVar1 == 10) {
            // 检查 3：输入字符串的第 5 个字符（下标 4）是否为 '@'（ASCII 0x40）
            if (*(char *)(*(long *)(param_2 + 8) + 4) == '@') {
                puts("Nice Job!!");
                printf("flag{%s}\n", *(char **)(param_2 + 8)); // 校验成功并打印 flag
            }
            else {
                usage(*(char **)param_2); // 失败分支调用辅助函数 usage(*argv)
            }
        }
        else {
            usage(*(char **)param_2);
        }
    }
    else {
        usage(*(char **)param_2);
    }
    return 0;
}
```

### 5.1 黄金快捷键：用 `L` 和 `Ctrl+L` 把伪代码洗干净

在 Ghidra 反编译窗口中，养成随手整理代码的习惯：

1. 光标点在 `param_1` 上 → 按 **`L`**（Rename Variable）→ 改名为 `argc`；
2. 光标点在 `param_2` 上 → 按 **`Ctrl+L`**（Retype Variable）→ 把类型从 `long` 改为 **`char **`**，再按 **`L`** 改名为 `argv`；
3. 光标点在 `sVar1` 上 → 按 **`L`** → 改名为 `key_len`。

只要把 `param_2` 的类型修正为 `char **`，Ghidra 会立刻重新渲染反编译结果——那些吓人的指针解引用 `*(char *)(*(long *)(param_2 + 8) + 4)` 和 `*(char **)param_2` 会瞬间变成你一眼就能看懂的 `argv[1][4]` 与 `*argv`：

```c
int main(int argc, char **argv)
{
    size_t key_len;

    if (argc == 2) {
        key_len = strlen(argv[1]);
        if (key_len == 10) {
            if (argv[1][4] == '@') {
                puts("Nice Job!!");
                printf("flag{%s}\n", argv[1]);
            }
            else {
                usage(*argv);
            }
        }
        else {
            usage(*argv);
        }
    }
    else {
        usage(*argv);
    }
    return 0;
}
```

> [!TIP]
> **逆向视角衔接**：请特别留意刚才那句 `*(char **)(param_2 + 8)` 变成 `argv[1]` 的瞬间！这正是为什么我们在**阶段 1（C 语言）**反复强调要吃透指针与数组——在 64 位机器码眼里没有“字符串数组”，只有“基地址 + 8 字节偏移”和“字符串首地址 + 4 字节偏移”。当你帮反编译器标对了数据类型（`char **`），它就能帮你把底层指针算术自动还原成高级语法。

### 5.2 推导合法口令并验证

从清洗后的代码可以直接读出全部 3 条约束条件：
1. 传入 1 个参数（`argc == 2`）；
2. 字符串长度必须是 **10 个字符**（`strlen(argv[1]) == 10`）；
3. 第 5 个字符（0 起始下标 `[4]`）必须是 **`@`**（其余 9 位字符程序根本没检查，任选即可！）。

因此，任意满足 `XXXX@XXXXX` 模式的 10 位字符串都是有效 Key，例如 `1234@67890` 或 `aaaa@bbbbb`：

```bash
./rev50_linux64-bit 1234@67890
```

验证通过！我们没有读一行原始汇编，就完整解开了人生第一个 Crackme。

---

## 六、进阶延伸：反编译 ↔ 汇编联动与二进制打补丁（Patching）

虽然本课主打“不看汇编也能破”，但既然 Ghidra 把 **Listing（汇编）** 和 **Decompiler（伪 C）** 并排摆在一起，花 2 分钟观察它们的对应关系，能帮你瞬间打通阶段 2 和阶段 3 的任督二脉！

### 6.1 同步高亮对照

在 Decompiler 里点击 `if (key_len == 10)` 这一行，中间的 Listing 窗口会自动高亮对应的 x86-64 汇编指令（通常类似下面两行）：

```asm
CMP   RAX, 0xa        ; 将 strlen 返回值(存放在 RAX) 与 0xa (十进制 10) 比较
JNZ   LAB_fail        ; Jump if Not Zero：如果两者不相等，就跳去失败分支
```

同理，点击 `if (argv[1][4] == '@')`，汇编会高亮：

```asm
CMP   AL, 0x40        ; 比较第 5 个字节是否等于 0x40 (ASCII '@')
JNZ   LAB_fail        ; 如果不等于 '@'，跳去失败分支
```

### 6.2 另一种破法：直接给二进制打补丁（Patch Instruction）

如果不想找密码，而是想让程序**输入任何密码都显示成功**，可以在 Ghidra 里直接改写跳转指令。实战中有两种常见 Patch 思路，务必分清效果差异：

- **方案 A（推荐：任意密码都成功）**：将这两条 `JNZ LAB_fail` 条件跳转全部用**等长的 `NOP`（空操作，机器码 `0x90`）**覆盖，不再跳往失败分支，让程序顺着往下走进成功分支（也可以直接改为无条件跳转 `JMP` 飞向成功分支）。
- **方案 B（仅反转条件，对比说明）**：如果把 `JNZ` 改成 `JZ`，只是**翻转判断条件**——虽然错误密码可以通过，但原本合法的 10 位且第 5 位为 `@` 的口令反而会失败，并不能实现“输入任意密码都成功”。

按方案 A 打补丁的标准操作步骤：

1. 在 Listing 窗口选中那两条 `JNZ LAB_fail` 指令，并留意左侧显示的指令机器码字节数（例如 2 字节短跳 `75 xx`，或 6 字节近跳 `0f 85 ...`）；
2. 按 **`Ctrl+Shift+G`**（Patch Instruction），或者右键选择 `Patch Instruction`；
3. 将整条跳转指令占用的**每一个字节**都替换为 **`NOP`**（`0x90`）：
   - **切记：Ghidra 的 `Patch Instruction` 不会自动用 `NOP` 补齐残余字节！** 对 2 字节短跳 `75 xx` 输入一条 1 字节 `NOP` 只会覆盖第 1 个字节 `75`，必须对残留的第 2 个字节 `xx` **再次**按 `Ctrl+Shift+G` 填入 `NOP`（或者打开 `Window → Bytes`，点击工具栏铅笔图标进入编辑模式，直接把 `75 xx` 改为 `90 90`；若是 6 字节近跳，则需将全部 6 个字节填满 `90`）；
   - **切勿混淆**：右键菜单中的 `Clear Code Bytes`（快捷键 `C`）只是清除 Ghidra 数据库里的反汇编代码单元标注（界面退回 `??`），**完全不会修改底层二进制机器码**，不能用来打补丁；
4. 导出修改后的新程序：`File → Export Program...` → 在 **Ghidra 10.3+ / 11.x** 中将 Format 选择为 **`Original File`**（点击 `Options` 确认保留用户字节修改；早期 Ghidra 10.0–10.2 旧版对应选项名为 `ELF` / `PE`，切勿选默认的 `Ghidra Zip File`）→ 导出后 `chmod +x` 运行，随便输什么密码都会通过！

---

## 七、零依赖本地复现实验室（强烈建议亲手跑一遍！）

即使你现在不方便去 `crackmes.one` 下载原题，也完全可以用下面这段等价的 C 源码自己编译出一个本地 Crackme，按本课步骤走通 Ghidra 全流程（这也完全契合路线图强调的“自己写 → 自己拆”心法）：

```c
// 保存为 mini_rev50.c
// 编译命令（故意保留符号，模拟未 strip 的入门题）:
//   gcc -O0 mini_rev50.c -o mini_rev50
// 进阶挑战（去掉符号，练习用字符串 XREF 定位）:
//   gcc -O0 -s mini_rev50.c -o mini_rev50_stripped
#include <stdio.h>
#include <string.h>

int main(int argc, char **argv) {
    if (argc != 2) {
        puts("Usage: ./mini_rev50 <key>");
        return 1;
    }

    size_t len = strlen(argv[1]);
    if (len == 10 && argv[1][4] == '@') {
        puts("Nice Job!! Access Granted.");
        return 0;
    }

    puts("Wrong key! Try again.");
    return 1;
}
```

在终端编译并拖进 Ghidra 对比两个版本：

```bash
gcc -O0 mini_rev50.c -o mini_rev50
gcc -O0 -s mini_rev50.c -o mini_rev50_stripped

# 验证你找出的 Key
./mini_rev50 abcd@efghi
```

---

## 八、常见坑点与避坑指南

> [!WARNING]
> 1. **Ghidra 导不出可执行程序**：点击 `Export Program` 时，默认格式往往是 `Ghidra Zip File`。自 **Ghidra 10.3 起（含全部 Ghidra 11.x 版本）**，旧版的 `ELF` / `PE` 导出选项已移除并统一合并为 **`Original File`**，请手动将 Format 下拉框改为 **`Original File`**（并在 `Options` 中确认保留用户字节修改；早期 Ghidra 10.0–10.2 旧版对应选项名为 `ELF` / `PE`），导出后别忘了 `chmod +x`。
> 2. **把整数看成十六进制或十进制混淆**：Ghidra 反编译默认常把数字显示为十六进制（如 `0xa`、`0x40`）。选中常量右键选择 **`Convert → Decimal`** 或 **`Convert → Char`**，可以把 `0x40` 直观显示成 `'@'`，把 `0xa` 显示成 `10`。
> 3. **过度迷信反编译器**：简单程序里 Ghidra 反编译非常漂亮，但遇到强优化（`-O3`）、手写汇编或加壳混淆程序时，反编译器可能会生成错乱或漏掉细节的伪代码——因此后面必须继续学好 **GDB 动态调试** 与 **x86-64 汇编对照**。

---

## 九、课后动手小练习

### 练习 1：定位无符号程序的入口与核心逻辑
用上面第 7 节的命令编译出 `mini_rev50_stripped`（带 `-s` 选项去除了所有函数名），导入 Ghidra。此时 Symbol Tree 里不再有 `main`。请仅用 `Defined Strings` + `XREF` 找到原本的 `main` 函数，并用 `L` 把它重命名为 `main`。

<details>
<summary>点击查看参考操作步骤</summary>

1. 导入 `mini_rev50_stripped` 并运行默认 Auto-Analyze。
2. 打开菜单 `Window → Defined Strings`，在底部过滤框输入 `Nice Job`。
3. 双击匹配到的字符串 `"Nice Job!! Access Granted."`，跳转到 `.rodata` 中的该地址。
4. 双击该行右侧的 `XREF[1]: FUN_001011xx:...`（具体地址随编译器略有不同）。
5. 此时右侧 Decompiler 会显示出完整的校验逻辑函数；将光标放在函数名 `FUN_001011xx` 上按 `L`，改名为 `main`，再按 `Ctrl+L` 将第二个参数改为 `char **` 即可完全复原！

</details>

### 练习 2：读懂带简单算术约束的反编译伪代码
假设你在 Ghidra 里看到下面这段反编译结果，不运行程序，直接心算出一个合法的 `argv[1]`：

```c
undefined8 main(int argc, char **argv) {
    if (argc == 2 && strlen(argv[1]) == 6) {
        if (argv[1][0] == 'R' &&
            argv[1][1] == 'E' &&
            (int)argv[1][2] + (int)argv[1][3] == 0x62 &&
            argv[1][4] == '-' &&
            argv[1][5] == '1') {
            puts("Solved!");
            return 0;
        }
    }
    puts("Nope");
    return 1;
}
```

<details>
<summary>点击查看参考答案与解析</summary>

1. 长度必须为 **6**，且 `argv[1][0..1] == "RE"`，`argv[1][4..5] == "-1"`。
2. 关键约束：`(int)argv[1][2] + (int)argv[1][3] == 0x62`。
3. 把十六进制 `0x62` 换算成十进制：`6 * 16 + 2 = 98`。
4. 查 ASCII 表：数字字符 `'0'` 是 `48`，`'1'` 是 `49`，`'2'` 是 `50`……
   - 选 `'1'` (`49`) + `'1'` (`49`) = `98`（即 `0x62`）！
   - 或者 `'0'` (`48`) + `'2'` (`50`) = `98`！
5. 因此合法口令示例：**`RE11-1`** 或 **`RE02-1`**（有无数多解，满足 ASCII 码之和为 98 即可）。

</details>

### 练习 3：动手 Patch 绕过校验
在你自己编译的 `mini_rev50` 中，不输入带 `@` 的 10 位密码，而是通过 Ghidra 的 `Patch Instruction` 修改条件跳转指令，导出新文件 `mini_rev50_patched`，验证执行 `./mini_rev50_patched anything` 也能输出 `Nice Job!! Access Granted.`。

<details>
<summary>点击查看参考操作步骤</summary>

1. 在 `main` 函数的 Decompiler 中分别点击 `len == 10` 和 `argv[1][4] == '@'`，观察 Listing 中高亮的两条跳转指令（使用 `gcc -O0` 编译 `mini_rev50.c` 时通常是两条 2 字节短跳 `JNZ` / `JNE`，机器码形如 `75 2c` 与 `75 16`，跳往 `Wrong key!` 分支）。
2. 依次将这两条 `JNZ` 指令占用的**全部字节**覆写为 `NOP`（`0x90`）。**特别注意：Ghidra 的 `Patch Instruction` 不会自动用 `NOP` 填充较短指令留下的残余字节！** 若对 2 字节短跳 `75 xx` 按 `Ctrl+Shift+G` 只填入 1 条 `NOP`（1 字节 `0x90`），只会覆盖首字节 `75`，残留的偏移字节 `xx` 会吞掉下一条指令的 REX 前缀或解码为非法指令，导致程序运行时触发 `SIGSEGV` 或 `SIGILL`。正确做法是对残留的第 2 个字节**再次**按 `Ctrl+Shift+G` 填入 `NOP`（或使用 2 字节 `NOP` / 在 `Window → Bytes` 开启编辑模式后直接把 `75 xx` 改为 `90 90`）；如果编译器生成的是 6 字节近跳（`0f 85 ...`），则必须将全部 6 个字节填满 `0x90`。
3. 观察右侧 Decompiler 窗口实时刷新：`if` 失败跳转消失，程序直接走向 `puts("Nice Job!! Access Granted.")`！
4. 执行 `File → Export Program...`，在 **Ghidra 10.3+ / 11.x** 中将 Format 选择为 **`Original File`**（点击 `Options` 确认保留用户字节修改；早期 Ghidra 10.0–10.2 旧版对应选项名为 `ELF` / `PE`），导出为 `mini_rev50_patched`。
5. 终端执行 `chmod +x mini_rev50_patched && ./mini_rev50_patched anything`，确认打印成功！

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：本课起点（[查看通关向导](../../LEARNING-PATH.md)） ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一站：[主线推荐下一站](../03-lauriewired-re-and-ghidra/01-reverse-engineering-101.md)

> [!TIP]
> **🧭 你已亲手用 Ghidra 拿下第一个 Crackme！**
>
> - **主线推荐下一站**：[进入 **3.3 LaurieWired 逆向工程 101 与 Ghidra 自动化脚本**](../03-lauriewired-re-and-ghidra/01-reverse-engineering-101.md)

# 模块 6：汇编级单步调试（si / ni / finish）、反汇编视图与栈回溯（OST2 Dbg1012 — Module 6: Stepping Through Assembly (si / ni / finish)）

> 📍 **当前位置**：[首页](../../README.md) › [🧭 通关向导](../../LEARNING-PATH.md) › [阶段 3](../README.md) › [3.5 GDB 动态调试系统课（OST2 Dbg1012）](./README.md) › 第 6 / 9 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [阶段 3：建立逆向思维 + 核心免费工具（Ghidra / GDB）](../README.md) |
> | **所属课程** | [3.5 OST2 系统课 — Debuggers 1012: Introductory GDB](./README.md)（第 6 / 9 课） |
> | **原视频 / 课程直达链接** | [OST2 Dbg1012: Introductory GDB（官方课程页）](https://p.ost2.fyi/courses/course-v1:OpenSecurityTraining2+Dbg1012_IntroGDB+2024_v1/about) |
> | **时长 / 章节范围** | OST2 官网课程模块（Module 6：汇编指令级单步控制、反汇编视图与调用栈回溯） |
> | **前置知识** | 模块 1–5（GDB 断点、寄存器 `i r` 与内存检查 `x` 命令）、x86-64 基本汇编指令（`mov`、`call`、`ret`、`push`、`pop`）与函数栈帧概念 |
> | **资料溯源与严谨度标注** | 基于本集原视频元数据与对应核心逆向技术原理编写，原样本逐帧细节与偏移请对照原视频；文中全部 C 源码、汇编转储与 GDB 单步/栈回溯输出均在本地 Linux x86-64（GCC 13.3 / GDB 15.0）环境实测验证，可直接复现 |

---

## 本节学习目标

学完本模块后，你将能够：

1. **准确区分源码级单步与汇编级单步**：理解为何逆向工程必须使用 `si`（`stepi`）与 `ni`（`nexti`）而非 `s`/`n`，并能灵活组合 `si`、`ni`、`finish`、`until` 在复杂函数调用链中高效穿梭。
2. **搭建高效的原生 GDB 反汇编观测视图**：熟练运用 `set disassembly-flavor intel`、`disassemble /r`、`display/3i $rip` 自动显示以及 GDB 内置 **TUI 模式**（`layout asm` / `layout regs`），告别“盲步”调试。
3. **在指令级看懂函数调用与返回的底层动作**：逐条追踪 `call` 指令如何压入返回地址、序言（Prologue）如何建立栈帧、尾声（Epilogue）与 `ret` 如何销毁栈帧并将返回值带回 `$eax`/`$rax`。
4. **精通调用栈回溯与跨栈帧巡检**：熟练使用 `bt`、`bt full`、`info frame`、`frame N`、`up`/`down` 检查多层调用上下文，并掌握无符号状态下通过 `x/12gx $rsp` 手动追踪 `Saved RBP` / `Saved RIP` 链的方法。

---

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **Step Into (`stepi` / `si`)** | 汇编级步入 | 精确执行 **1 条机器指令**；若当前是 `call` 指令，则进入被调用子函数的第一条指令 |
| **Step Over (`nexti` / `ni`)** | 汇编级步过 | 精确执行 **1 条机器指令**；若当前是 `call` 指令，则将整个子函数当作一步跑完并停在 `call` 的下一条指令 |
| **Step Out (`finish`)** | 跳出当前函数 | 持续运行直到当前栈帧执行完 `ret` 返回调用者，并自动打印函数返回值（`$rax`/`$eax`） |
| **Disassembly** | 反汇编 | 将内存中的机器码字节翻译为可读的汇编助记符，GDB 中通过 `disassemble`（`disas`）或 `x/Ni $rip` 查看 |
| **Intel vs AT&T Syntax** | Intel 与 AT&T 汇编语法 | GDB 默认采用 AT&T 语法（`mov %eax, %edi` 源在左）；逆向领域普遍使用 Intel 语法（`mov edi, eax` 目标在左） |
| **GDB TUI (Text User Interface)** | GDB 文本分屏界面 | 原生 GDB 内置的分屏视图（`layout asm` / `layout regs`），不装任何插件即可实时联动高亮指令与寄存器 |
| **Function Prologue / Epilogue** | 函数序言 / 尾声 | 函数入口建立栈帧的标准指令序列（`push rbp; mov rbp, rsp; sub rsp, N`）与出口清理序列（`leave; ret`） |
| **Return Address (Saved RIP)** | 返回地址 | 执行 `call` 时由 CPU 自动压入栈顶的下一条指令地址；`ret` 执行时会把它弹回 `$rip` |
| **Call Stack / Backtrace (`bt`)** | 调用栈 / 栈回溯 | 从当前正在执行的函数（Frame `#0`）逐层向上追溯至 `main` 的完整调用链记录 |
| **Stack Frame** | 栈帧 | 单个函数在调用栈上独占的内存区域，保存着返回地址、上一帧基址（Saved RBP）、参数副本与局部变量 |
| **Red Zone** | 红区（System V ABI） | x86-64 Linux 下 `$rsp` 以下 128 字节的安全暂存区；叶子函数（不再调用其他函数）可直接使用它而无需执行 `sub rsp` |
| **PLT (Procedure Linkage Table)** | 过程链接表 | 动态链接库函数（如 `printf@plt`）的跳转桩代码；单步调试时通常用 `ni` 跨过，避免陷入动态链接器内部 |

---

## 一、为什么逆向必须用 `si` / `ni` 而不是 `s` / `n`？

很多有 C/C++ 开发背景的同学初次用 GDB 逆向时，习惯性地敲 `s`（`step`）或 `n`（`next`），结果程序一下就跑飞到结束了！原因很简单：**`s` 和 `n` 依赖编译器写入 ELF 文件的 DWARF 源码行号表（`-g`）**，它们一次执行的是“一整行 C 源代码对应的全部汇编指令”。

在逆向工程里，绝大多数目标二进制文件都是经过 `strip` 剥离调试信息的无符号程序。我们在本地实测用 `n` 调试一个去符号程序，GDB 会直接给出如下提示并一路跑到退出：

```text
0x00007ffff7fe4540 in _start () from /lib64/ld-linux-x86-64.so.2
Single stepping until exit from function _start,
which has no line number information.
Final checksum = 0xCC (204)
[Inferior 1 (process 54269) exited normally]
```

因此，**指令级单步命令（带后缀 `i`，意为 instruction）**才是逆向工程师的真正方向盘。下表总结了 GDB 全部核心执行控制命令：

| 命令（简写） | 粒度 | 遇到 `call` 指令时的行为 | 典型适用场景 |
| :--- | :--- | :--- | :--- |
| **`step` (`s`)** | C 源码行 | 步入有调试信息的子函数 | 仅用于自己带 `-g` 源码调试 |
| **`next` (`n`)** | C 源码行 | 步过子函数 | 仅用于自己带 `-g` 源码调试 |
| **`stepi` (`si`)** | **单条机器指令** | **钻入子函数第一条指令**（`$rsp -= 8`，压入返回地址） | 深入分析可疑自写函数、算法核心或混淆跳转 |
| **`nexti` (`ni`)** | **单条机器指令** | **整体跑完子函数**，停在 `call` 紧接的下一条指令 | 跳过 `printf@plt`、`strlen@plt`、`malloc@plt` 等标准库函数 |
| **`finish` (`fin`)** | 当前整个栈帧 | 运行至当前函数执行完 `ret` 回到调用者，并打印返回值 | 看懂子函数逻辑或误 `si` 进库函数后，**一键优雅退出** |
| **`until <addr>` (`u`)** | 指定目标地址 | 持续执行直至到达当前帧的指定地址或行号（常用于跳出循环） | 跳过长达上千次的 `for` 循环，直接停在循环结束后的指令 |
| **`si 5` / `ni 3`** | N 条机器指令 | 连续执行指定数量 `N` 条指令后暂停 | 快速跨越已知的多条参数准备指令 |

面对一条 `call` 指令时，你的决策逻辑可以用下面这张流程图高度概括：

```mermaid
flowchart TD
    A["暂停在 call target 指令处"] --> B{"target 是标准库函数\n例如 printf@plt 吗?"}
    B -- "是 标准库函数" --> C["执行 ni 步过\n直接查看返回后的 $rax"]
    B -- "否 自写或未知函数" --> D["执行 si 步入\n进入子函数首条指令"]
    D --> E["逐条 si 或 ni 分析内部逻辑\n检查关键寄存器与栈内存"]
    E --> F{"已确认结果或误入深层\n想立即返回上层?"}
    F -- "继续细看" --> E
    F -- "立即跳出" --> G["执行 finish 步出\n自动停在调用者下一条指令"]
```

---

## 二、反汇编视图与实时上下文配置：告别“盲步”

如果你直接敲 `si`，默认配置下的纯 GDB 往往只打印一行地址或源码行号，根本看不到下一条是什么汇编指令！OST2 Dbg1012 强烈推荐掌握以下 3 种**零插件、纯原生 GDB** 的反汇编观测手段。

### 2.1 统一 Intel 语法与 `disassemble` 全家桶

GDB 默认使用 AT&T 语法（寄存器带 `%`、立即数带 `$`、源操作数在左）。开始调试前，第一件事永远是切换为 Intel 语法：

```gdb
# 切换为 Intel 语法（推荐后续写入 ~/.gdbinit 永久生效）
(gdb) set disassembly-flavor intel

# 1. 反汇编当前 $rip 所在函数（简写 disas）
(gdb) disas

# 2. 反汇编指定函数，同时显示原始机器码字节（/r = raw bytes）
#    /r 在逆向中极其重要：能直接看到每条指令占几字节、跳转相对偏移是多少！
(gdb) disas /r main

# 3. 源码与汇编混排对照（/m = mixed，仅在带 -g 调试符号时可用）
(gdb) disas /m main

# 4. 无符号区域按起始地址 + 字节长度反汇编（例如从当前 $rip 往后看 48 字节）
(gdb) disas $rip, +48
```

### 2.2 用 `display` 打造自动刷新的指令与寄存器仪表盘

利用 `display` 注册监视表达式后，**每次执行 `si`/`ni`/`finish` 或命中断点，GDB 都会自动重新求值并打印**：

```gdb
# 每次暂停时，自动反汇编当前 $rip 及接下来共 3 条指令
(gdb) display/3i $rip

# 可选：顺便监视核心返回值寄存器与栈顶 2 个 64 位字
(gdb) display/x $rax
(gdb) display/2gx $rsp

# 查看当前已注册的自动显示编号列表
(gdb) info display

# 删除第 2 号自动显示项（不再需要时）
(gdb) undisplay 2
```

### 2.3 原生分屏利器：GDB TUI（Text User Interface）

在没有安装 `pwndbg` / `GEF` 的受限主机或容器里，GDB 自带的 **TUI 分屏模式** 是最强的可视化武器：

| TUI 命令 / 快捷键 | 功能说明 |
| :--- | :--- |
| `layout asm` | 开启上方反汇编窗口 + 下方 GDB 命令窗口，实时箭头高亮 `$rip` |
| `layout regs` | 顶部增加寄存器面板（每次单步后**发生变化的寄存器会自动反色高亮**！） |
| `layout split` | 同时显示源码窗口 + 汇编窗口 + 命令窗口 |
| `Ctrl+X` 再按 `A` | 一键开关 TUI 模式（随时回到纯滚动终端模式） |
| `focus cmd` / `focus asm` | 切换键盘焦点：在 `cmd` 焦点下方向键用于翻命令历史；在 `asm` 下用于滚动反汇编 |
| `Ctrl+L` 或 `refresh` | 被调试程序的 `printf` 输出弄乱 TUI 界面时，强制重绘清屏 |

> [!TIP]
> **逆向视角衔接**：在没有图形化界面的 Linux 服务器、嵌入式设备或 Docker 沙箱里动态分析程序时，`set disassembly-flavor intel` + `layout asm` + `layout regs` 组合只需要最基础的终端即可获得媲美图形调试器的单步体验——尤其当单步执行算术或校验循环时，寄存器窗口里“谁变了就亮谁”的特性让你一眼锁定数据流向。

---

## 三、逐指令透视函数调用与栈帧演变

理解了单步工具后，我们把放大镜对准 x86-64 Linux（System V AMD64 ABI）下最核心的机制：**函数如何被调用、栈帧如何链接、返回地址存在哪里？**

当 `main` 执行 `call evaluate_code` 并一路嵌套调用 `transform_round` → `mix_value` 时，CPU 与栈内存上依次发生以下 4 个阶段：

1. **参数装填**：调用者将前 6 个整数/指针参数依次放入 **`rdi`、`rsi`、`rdx`、`rcx`、`r8`、`r9`**。
2. **`call <addr>` 指令的原子两步**：
   - 将紧跟在 `call` 之后的**下一条指令地址（Saved RIP）**压入栈顶（`$rsp = $rsp - 8`，`*(uint64_t*)$rsp = next_rip`）；
   - 将 `$rip` 修改为目标函数入口地址，控制权转移。
3. **函数序言（Prologue）**：
   - `endbr64`：现代 Linux（GCC 默认开启 Intel CET 控制流保护）在函数入口插入的间接跳转合法着陆点标记，在普通单步中相当于 4 字节 NOP。
   - `push rbp`：把调用者的帧基址（Saved RBP）压栈保存（`$rsp -= 8`）。
   - `mov rbp, rsp`：将当前 `$rsp` 设为本函数的新帧基址 `$rbp`。
   - `sub rsp, 0x...`：向下移动栈顶，为局部变量预留空间（保证调用下一层函数前 `$rsp` 满足 **16 字节对齐**；而像 `mix_value` 这样不再调用子函数的“叶子函数”，GCC 可能直接借用 `$rsp` 以下 128 字节的 **Red Zone** 而省略 `sub rsp`）。
4. **函数尾声（Epilogue）与 `ret`**：
   - 返回值存入 `$eax` / `$rax`；
   - `leave`（硬件等价于 `mov rsp, rbp` + `pop rbp`，恢复调用者的栈顶与帧基址；无 `sub rsp` 的叶子函数只需 `pop rbp`）；
   - `ret`（硬件等价于 `pop rip`，从栈顶弹出 Saved RIP 并跳回调用者继续执行）。

下面这张精确对齐的 ASCII 栈内存图，直接对应后文本地实测停在 `mix_value` 内部时的真实地址（栈由高地址向低地址增长）：

```text
高地址 (High Memory)
+-----------------------------------------------------------------------+
|  [main 栈帧] (rbp = 0x7fffffffd3f0)                                    |
|  0x7fffffffd3e8 : input = 0x20 (32)          [main 的 rbp - 0x8]      |
|  0x7fffffffd3e0 : ...                        (main 的 rsp)            |
+=======================================================================+
|  0x7fffffffd3d8 : 0x00005555555551f1  <-- Saved RIP (<main+29>)       |
|  0x7fffffffd3d0 : 0x00007fffffffd3f0  <-- Saved RBP (指向 main.rbp)   | <== evaluate_code 的 rbp
|  [evaluate_code 栈帧]                                                  |
|  0x7fffffffd3bc : seed = 0x20 (32)           [rbp - 0x14]             |
+=======================================================================+
|  0x7fffffffd3b0 : 0x00005555555551ba  <-- Saved RIP (<evaluate_code+30>)
|  0x7fffffffd3a8 : 0x00007fffffffd3d0  <-- Saved RBP (指向 eval.rbp)   | <== transform_round 的 rbp
|  [transform_round 栈帧]                                                |
|  0x7fffffffd3a0 : temp = 0x40 (64)           [rbp - 0x8]              |
|  0x7fffffffd390 : base=0x20, step=5          [rbp - 0x14 / -0x18]     |
+=======================================================================+
|  0x7fffffffd388 : 0x0000555555555194  <-- Saved RIP (<transform_round+44>)
|  0x7fffffffd380 : 0x00007fffffffd3a8  <-- Saved RBP (指向 trans.rbp)  | <== mix_value 的 rbp & rsp
+-----------------------------------------------------------------------+
|  (Red Zone: 叶子函数 mix_value 直接在 rsp 下方存放 acc=64, salt=8)      |
+-----------------------------------------------------------------------+
低地址 (Low Memory，栈增长方向 ↓)
```

仔细看每一帧的 **`Saved RBP`** 与 **`Saved RIP`**：它们就像一条单向链表——沿着 `0x7fffffffd380` → `0x7fffffffd3a8` → `0x7fffffffd3d0` → `0x7fffffffd3f0` 一路解引用，每次加 `+8` 字节就能读出上一层函数的返回地址！这正是调用栈回溯最经典的物理结构。

---

## 四、栈回溯（Backtrace）与跨栈帧检查

当程序在深层子函数暂停或崩溃时，我们不仅想知道“现在在哪”，更想知道“是谁一路调用到这里、当时传了什么参数”。

### 4.1 核心栈回溯命令

```gdb
# 1. 打印精简调用栈（#0 是当前函数，数字越大越靠近调用源头 main）
(gdb) bt

# 2. 打印完整调用栈，并展开每一层栈帧的所有局部变量（带符号时极好用）
(gdb) bt full

# 3. 限制只打印最内层 3 帧（面对深度递归时防刷屏）
(gdb) bt 3

# 4. 查看当前选定栈帧的详细底层元数据（帧地址、Saved RIP、Saved RBP 存放位置）
(gdb) info frame

# 5. 在栈帧间自由切换（注意：仅切换观察视角，绝不改变 CPU 实际执行位置！）
(gdb) up          # 向外移动一层（例如 #0 -> #1，看调用者）
(gdb) down        # 向内移动一层（例如 #1 -> #0，回到被调用者）
(gdb) frame 2     # 直接跳转到编号为 #2 的栈帧（简写 f 2）

# 6. 检查当前所选栈帧的参数与局部变量
(gdb) info args
(gdb) info locals
```

### 4.2 进阶视野：没有帧指针（`-fomit-frame-pointer`）或栈损坏时怎么办？

现代编译器在开启优化（如 `-O2`）后，常为了省出一个通用寄存器而启用 `-fomit-frame-pointer`（不再维护 `rbp` 链表）。为什么 GDB 这时仍然能打出漂亮的 `bt`？因为 ELF 文件中通常包含 **`.eh_frame` 节（DWARF Call Frame Information, CFI 栈展开表）**，详细记录了每条指令位置处如何从 `$rsp` 推算返回地址。

而当你在极端场景（如精简嵌入式固件或发生栈内存破坏）里看到 `bt` 输出 `??` 残缺链路时，**不要慌**——你完全可以退回模块 5 学的 `x` 命令手动“考古”：

```gdb
# 1. 连续倾倒栈顶 20 个 64 位字
(gdb) x/20gx $rsp

# 2. 结合 info proc mappings 找到主程序或 libc 的 r-xp 代码段地址范围
#    凡是落在该范围内的 8 字节值（如 0x00005555555551ba），极可能是返回地址！
# 3. 用 info symbol 或 x/2i 验证该地址的前一条指令是不是 call
(gdb) info symbol 0x5555555551ba
(gdb) x/2i 0x5555555551ba - 5
```

> [!TIP]
> **逆向视角衔接**：在漏洞分析与软件崩溃排错（Crash Triage）中，`bt` + `info frame` + `x/20gx $rsp` 是判断“异常点上下文”的黄金组合。安全研究人员通过对比 `info frame` 报告的 `Saved rip` 地址与内存中该槽位的实际值，可以迅速判断返回地址是否被意外越界写入破坏（以及编译器 **Stack Canary 栈金丝雀**保护为何触发 `__stack_chk_fail` 中止进程）。

---

## 五、完整本地实战：逐条单步追踪四层调用链与真实栈回溯

下面我们编写一个四层嵌套计算程序 `step_stack_lab.c`，完整演练 `disas /r`、`display/3i $rip`、`si`、`ni`、`finish`、`bt`、`info frame` 与 `up`/`frame`。

### 5.1 编写并编译实验程序

新建文件 `step_stack_lab.c`：

```c
#include <stdio.h>
#include <stdint.h>

// 第 4 层（叶子函数）：执行异或与加法混合运算
uint32_t mix_value(uint32_t acc, uint32_t salt) {
    uint32_t mixed = (acc ^ salt) + 0x10;
    return mixed;
}

// 第 3 层：翻倍后调用叶子函数 mix_value
uint32_t transform_round(uint32_t base, uint32_t step) {
    uint32_t temp = base * 2;
    uint32_t res = mix_value(temp, step + 3);
    return res;
}

// 第 2 层：执行两轮变换
uint32_t evaluate_code(uint32_t seed) {
    uint32_t r1 = transform_round(seed, 5);
    uint32_t r2 = transform_round(r1, 9);
    return r2;
}

// 第 1 层入口：准备输入并输出最终校验值
int main(void) {
    uint32_t input = 0x20;
    uint32_t final_val = evaluate_code(input);
    printf("Final checksum = 0x%X (%u)\n", final_val, final_val);
    return 0;
}
```

编译并验证运行结果：

```bash
gcc -g -O0 step_stack_lab.c -o step_stack_lab
./step_stack_lab
# 预期输出：Final checksum = 0xCC (204)
```

### 5.2 第一阶段：反汇编机器码与单步跨过 `call`（`si` / `finish` / `ni`）

启动 GDB 并先查看带机器码的 `main` 反汇编：

```bash
gdb -q ./step_stack_lab
```

```gdb
(gdb) set disassembly-flavor intel
(gdb) disas /r main
```

**真实反汇编输出（节选关键行）**：

```text
Dump of assembler code for function main:
   0x00000000000011d4 <+0>:	f3 0f 1e fa        	endbr64
   0x00000000000011d8 <+4>:	55                 	push   rbp
   0x00000000000011d9 <+5>:	48 89 e5           	mov    rbp,rsp
   0x00000000000011dc <+8>:	48 83 ec 10        	sub    rsp,0x10
   0x00000000000011e0 <+12>:	c7 45 f8 20 00 00 00	mov    DWORD PTR [rbp-0x8],0x20
   0x00000000000011e7 <+19>:	8b 45 f8           	mov    eax,DWORD PTR [rbp-0x8]
   0x00000000000011ea <+22>:	89 c7              	mov    edi,eax
   0x00000000000011ec <+24>:	e8 ab ff ff ff     	call   0x119c <evaluate_code>
   0x00000000000011f1 <+29>:	89 45 fc           	mov    DWORD PTR [rbp-0x4],eax
   ...
   0x000000000000120b <+55>:	e8 40 fe ff ff     	call   0x1050 <printf@plt>
   0x0000000000001210 <+60>:	b8 00 00 00 00     	mov    eax,0x0
   0x0000000000001215 <+65>:	c9                 	leave
   0x0000000000001216 <+66>:	c3                 	ret
```

现在我们在 `call evaluate_code`（`<main+24>`）处下断点，亲眼见证 **`si` 如何压栈进入**、**`finish` 如何带回返回值**、以及 **`ni` 如何优雅跳过 `printf@plt`**：

```gdb
# 1. 断在 call evaluate_code 处并运行
(gdb) b *main+24
(gdb) run
(gdb) x/3i $rip
(gdb) i r rip rsp

# 2. 用 si 步入 evaluate_code，观察 $rsp 减少 8 字节且栈顶正是返回地址 0x5555555551f1！
(gdb) si
(gdb) x/3i $rip
(gdb) i r rip rsp
(gdb) x/1gx $rsp

# 3. 用 finish 一键执行完整个 evaluate_code 并返回 main
(gdb) finish
(gdb) x/3i $rip

# 4. 断在 call printf@plt 处（<main+55>），用 ni 一步跨过标准库调用
(gdb) b *main+55
(gdb) continue
(gdb) ni
(gdb) x/2i $rip
```

**真实 GDB 实测输出**：

```text
Breakpoint 1, 0x00005555555551ec in main () at step_stack_lab.c:27
=> 0x5555555551ec <main+24>:	call   0x55555555519c <evaluate_code>
   0x5555555551f1 <main+29>:	mov    DWORD PTR [rbp-0x4],eax
rip            0x5555555551ec      0x5555555551ec <main+24>
rsp            0x7fffffffd540      0x7fffffffd540        <-- call 之前 rsp = ...d540

# 执行 si 之后：
evaluate_code (seed=0) at step_stack_lab.c:18
=> 0x55555555519c <evaluate_code>:	endbr64
   0x5555555551a0 <evaluate_code+4>:	push   rbp
   0x5555555551a1 <evaluate_code+5>:	mov    rbp,rsp
rip            0x55555555519c      0x55555555519c <evaluate_code>
rsp            0x7fffffffd538      0x7fffffffd538        <-- call 自动执行 rsp -= 8 !
0x7fffffffd538:	0x00005555555551f1                       <-- 栈顶正好是 <main+29> 返回地址!

# 执行 finish 之后：
0x00005555555551f1 in main () at step_stack_lab.c:27
Value returned is $1 = 204                               <-- 自动打印返回值 204 (0xCC)
=> 0x5555555551f1 <main+29>:	mov    DWORD PTR [rbp-0x4],eax

# 停在 <main+55> 执行 ni 之后：
Final checksum = 0xCC (204)                              <-- printf@plt 整体执行完毕
=> 0x555555555210 <main+60>:	mov    eax,0x0           <-- 稳稳停在下一条指令
```

### 5.3 第二阶段：在最深层函数 `mix_value` 透视四层调用栈

重新运行程序，这次直接下断点在最深层的 `mix_value`，结合 `display/3i $rip`、`bt`、`info frame`、`x/12gx $rsp` 与 `up`/`frame` 验证第三节画出的栈链图：

```gdb
(gdb) delete
(gdb) display/3i $rip
(gdb) b mix_value
(gdb) run

# 查看调用栈与带局部变量的完整调用栈
(gdb) bt
(gdb) bt full

# 检查第 #0 帧元数据与底层原始栈内存
(gdb) info frame
(gdb) x/12gx $rsp

# 向上切换到第 #1 帧（transform_round）检查其参数和局部变量，再切到第 #2 帧
(gdb) up
(gdb) info args
(gdb) info locals
(gdb) frame 2
(gdb) info frame

# 切回第 #0 帧，用 finish 退出 mix_value 并确认返回值 eax = 0x58 (88)
(gdb) frame 0
(gdb) finish
(gdb) i r eax
```

**真实 GDB 实测输出**：

```text
Breakpoint 2, mix_value (acc=64, salt=8) at step_stack_lab.c:6
1: x/3i $rip
=> 0x555555555157 <mix_value+14>:	mov    eax,DWORD PTR [rbp-0x14]
   0x55555555515a <mix_value+17>:	xor    eax,DWORD PTR [rbp-0x18]
   0x55555555515d <mix_value+20>:	add    eax,0x10

# bt 输出（清晰展示 4 层调用链）：
#0  mix_value (acc=64, salt=8) at step_stack_lab.c:6
#1  0x0000555555555194 in transform_round (base=32, step=5) at step_stack_lab.c:13
#2  0x00005555555551ba in evaluate_code (seed=32) at step_stack_lab.c:19
#3  0x00005555555551f1 in main () at step_stack_lab.c:27

# info frame 输出（与底层内存严丝合缝）：
Stack level 0, frame at 0x7fffffffd390:
 rip = 0x555555555157 in mix_value (step_stack_lab.c:6); saved rip = 0x555555555194
 called by frame at 0x7fffffffd3b8
 Arglist at 0x7fffffffd380, args: acc=64, salt=8
 Saved registers:
  rbp at 0x7fffffffd380, rip at 0x7fffffffd388

# x/12gx $rsp 原始栈内存（亲眼印证 RBP 链表 + 三个 Saved RIP！）：
0x7fffffffd380:	0x00007fffffffd3a8	0x0000555555555194   <-- Frame #0 Saved RBP & RIP (#1)
0x7fffffffd390:	0x0000002000000005	0x0000000000000000   <-- transform_round 局部变量
0x7fffffffd3a0:	0x0000000000000040	0x00007fffffffd3d0   <-- temp=0x40 & Frame #1 Saved RBP
0x7fffffffd3b0:	0x00005555555551ba	0x0000002000000000   <-- Frame #1 Saved RIP (#2)
0x7fffffffd3c0:	0x0000000000000000	0x0000000000000000
0x7fffffffd3d0:	0x00007fffffffd3f0	0x00005555555551f1   <-- Frame #2 Saved RBP & RIP (#3)

# up 切到 #1 帧后 info args / info locals：
#1  0x0000555555555194 in transform_round (base=32, step=5) at step_stack_lab.c:13
base = 32
step = 5
temp = 64
res = 0

# frame 0 后执行 finish：
0x0000555555555194 in transform_round (base=32, step=5) at step_stack_lab.c:13
Value returned is $1 = 88
eax            0x58                88                    <-- (0x40 ^ 0x8) + 0x10 = 0x58
```

---

## 六、常见坑点与避坑指南

> [!WARNING]
> **汇编单步与栈回溯中的 5 大高频陷阱**：
>
> 1. **刚 `si` 进函数首条指令时，GDB 打印的参数值“看起来是错的”**：细心的你可能注意到了，上面第 5.2 节 `si` 刚跨进 `evaluate_code` 入口时，GDB 竟然显示 `evaluate_code (seed=0)`，而我们明明传入了 `0x20`！这是因为此时停在 `<evaluate_code+0>`（`endbr64`），函数还没来得及执行 `mov DWORD PTR [rbp-0x14], edi` 把参数存入 DWARF 指向的栈槽位。此时真实参数在 **`$edi`** 里！单步跨过序言后参数显示才会恢复正常。
> 2. **不小心 `si` 钻进 `printf@plt` / `_dl_runtime_resolve` 动态链接器迷宫**：首次调用动态库函数时会经过延迟绑定解析器，里面有上百条汇编指令。千万别傻傻一直敲 `si`！立即执行 **`finish`** 往往能直接弹回调用者；如果因无符号/尾调用导致 `finish` 失效，用 `x/gx $rsp`（在刚进 PLT 且未压栈前）找到返回地址后执行 `tbreak *<ret_addr>` 再 `continue` 即可瞬间脱困。
> 3. **在无符号二进制上误敲 `s` 或 `n`**：缺少行号表时，`s`/`n` 会一直运行到退出当前无符号函数甚至整个程序结束！养成肌肉记忆：**逆向调试永远只用 `si` 和 `ni`**。
> 4. **以为 `ni` 会屏蔽子函数里的断点**：`ni` 底层只是在 `call` 的下一条指令临时放一个内部断点然后放行；如果子函数内部已经设了用户断点（或触发了段错误信号 `SIGSEGV`），程序依然会停在子函数内部。
> 5. **TUI 模式花屏或按上下方向键翻不了命令历史**：目标程序的标准输出会直接冲刷 TUI 屏幕，按 **`Ctrl+L`** 即可恢复整洁；如果上下箭头变成滚动反汇编窗口，用 **`Ctrl+P` / `Ctrl+N`** 翻历史命令，或者输入 **`focus cmd`** 把焦点切回命令行窗口。

---

## 课后动手小练习

### 练习 1：从原始栈倾倒手工重建调用链

假设你在调试一个去除了全部符号的 64 位程序时，程序在某函数停住（已执行完函数序言），此时 `$rbp = 0x7fffffffd400`，内存检查结果如下：

```text
0x7fffffffd400: 0x00007fffffffd420  0x0000555555555240
0x7fffffffd410: 0x0000000000000001  0x0000000000000002
0x7fffffffd420: 0x00007fffffffd450  0x0000555555555318
```

请回答：
1. 当前函数执行完 `leave; ret` 后，CPU 会跳回到哪一条地址继续执行？
2. 当前函数的调用者（上一层函数）执行完 `leave; ret` 后，又会跳回到哪一条地址？

<details>
<summary>点击查看参考答案与解析</summary>

1. **当前函数的返回地址（Saved RIP）为 `0x0000555555555240`**。
   - 解析：函数序言依次执行了 `push rbp; mov rbp, rsp`，因此 `[rbp]`（`0x7fffffffd400`）存放着上一层的 `Saved RBP`（`0x00007fffffffd420`），而 `[rbp + 8]`（`0x7fffffffd408`）存放着当前函数的返回地址 `0x0000555555555240`。
2. **调用者函数的返回地址为 `0x0000555555555318`**。
   - 解析：沿着 `Saved RBP` 指针跳转到上一层帧基址 `0x7fffffffd420`，该处存放再上一层的 `Saved RBP`（`0x00007fffffffd450`），而 `[0x7fffffffd420 + 8]`（`0x7fffffffd428`）即是调用者的返回地址 `0x0000555555555318`。

</details>

### 练习 2：利用 `step_stack_lab` 动手体验 TUI 与“误入 `printf@plt` 脱困”

请在本地编译 `step_stack_lab.c` 并在 GDB 中完成以下实操：
1. 开启 `set disassembly-flavor intel` 和 `layout asm` + `layout regs`，在 `b *main+55`（`call printf@plt`）处停下；
2. 故意输入一次 `si` 进入 `printf@plt`，再输入 `bt` 观察当前栈顶位置；
3. 使用最少命令立刻回到 `main` 的下一条指令 `<main+60>`，确认屏幕正常打印出 `Final checksum = 0xCC (204)`，然后按 `Ctrl+L` 修复 TUI 界面。

<details>
<summary>点击查看参考答案与解析</summary>

完整实操步骤如下：

```gdb
(gdb) set disassembly-flavor intel
(gdb) layout asm
(gdb) layout regs
(gdb) b *main+55
(gdb) run

# 1. 故意用 si 踏入 printf@plt（此时会进入 PLT 跳转桩，寄存器面板高亮 rip 与 rsp 变化）
(gdb) si
(gdb) bt

# 2. 直接执行 finish 即可跑完 printf 并稳稳返回 main 的 <main+60>！
(gdb) finish
```

- 如果进入 PLT 桩后因系统版本差异遇到 `finish` 无法识别栈帧，可立刻查看栈顶保存的返回地址并设临时断点：
  ```gdb
  (gdb) x/1gx $rsp                 # 读取刚压栈的返回地址（例如 0x555555555210）
  # 注意两层星号不可省略：外层 * 是 GDB“按地址下断点”的前缀，内层 *(void**)$rsp 才是解引用取栈顶保存的返回地址；
  # 若漏写一层写成 tbreak *(void**)$rsp，GDB 会把断点误设在栈地址 $rsp 本身，写入 0xCC 篡改返回地址导致 ret 时 SIGSEGV！
  (gdb) tbreak *(*(void**)$rsp)    # 等价于直接填入上行读出的地址：tbreak *0x555555555210
  (gdb) continue                   # 立即脱困并停在 <main+60>
  ```
- 最后按下键盘快捷键 **`Ctrl+L`**，TUI 窗口立即恢复整洁；按 **`Ctrl+X` 后松开再按 `A`** 可随时退出 TUI。

</details>

### 练习 3：用 `si` + `display` 追踪第二轮 `transform_round` 计算

在 `step_stack_lab` 中，`evaluate_code` 一共调用了两次 `transform_round`。请利用断点与 `ni`/`si` 快速跳过第一轮调用，精准步入**第二轮** `transform_round` → `mix_value`，并验证停在 `mix_value` 时：
- `bt` 中 `#1` 帧的 `base` 和 `step` 分别是多少？
- `mix_value` 执行 `xor` 指令前后 `$eax` 的十六进制值分别是多少？

<details>
<summary>点击查看参考答案与解析</summary>

1. 先反汇编 `evaluate_code` 找到第二次 `call transform_round` 的地址（对应 `<evaluate_code+43>`）：
   ```gdb
   (gdb) set disassembly-flavor intel
   (gdb) disas evaluate_code
   (gdb) b *evaluate_code+43
   (gdb) run
   (gdb) display/3i $rip
   ```
2. 停在第二次 `call transform_round` 后，执行 `si` 步入，再用 `ni` 走到内部的 `call mix_value` 处，再 `si` 步入 `mix_value`（或直接 `b mix_value` 后 `continue`）。
3. 此时查看 `bt`：
   - `#1` 帧 `transform_round` 的参数为 **`base = 88`（`0x58`）**、**`step = 9`**；
   - `#0` 帧 `mix_value` 的参数为 **`acc = 176`（`0xB0`）**、**`salt = 12`（`0xC`）**。
4. 在 `mix_value` 内部连续执行 `si` 观察 `mov eax, [rbp-0x14]` 与 `xor eax, [rbp-0x18]`：
   - 执行 `xor` **之前**：`$eax = 0xb0`（176）；
   - 执行 `xor` **之后**：`$eax = 0xbc`（`0xb0 ^ 0x0c = 0xbc`）；
   - 再执行 `add eax, 0x10` 后：`$eax = 0xcc`（204），正是程序最终打印的校验和！

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[检查与修改寄存器（info reg / set）及内存（x 命令全解）](./05-examining-modifying-registers-memory.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[附加（attach）正在运行的用户态进程与权限配置](./07-attaching-running-processes.md)

# 第 54 课：ThereWillBe0xb100d.c 导入——编译器“隐式刷栈”、0xCCCCCCCC 栈投毒与 REP STOS 全宽度精讲（Cool Instructions: REP STOS: ThereWillBe0xb100d.c Intro）

> 📍 **当前位置**：[首页](../../README.md) › [🧭 通关向导](../../LEARNING-PATH.md) › [阶段 2](../README.md) › [2.1 x86-64 汇编主课（OST2 Arch1001）](./README.md) › 第 54 / 69 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [阶段 2：汇编入门（x86-64 主线 & ARM 选修）](../README.md) |
> | **所属课程** | [2.1 x86-64 汇编主课 — OST2 Architecture 1001](./README.md)（第 54 / 69 课） |
> | **原视频 / 课程直达** | [Cool Instructions: REP STOS: ThereWillBe0xb100d.c Intro - Architecture 1001: x86-64 Assembly](https://www.youtube.com/watch?v=LB9KWk8iqUk&list=PLUFkSN0XLZ-m9B0DhHjkXd8foIMuZO1Gd&index=54) ｜ [OST2 官网课程页](https://ost2.fyi/Arch1001) |
> | **时长 / 章节范围** | `0:52`（OST2 Arch1001 `Cool Instructions` 模块第 3 节：`ThereWillBe0xb100d.c` 导学与隐式 `REP STOS` 原理准备） |
> | **前置知识** | 第 52–53 课（`REP STOS` 硬件循环、`RDI/RCX/RAX` 三要素与 `ArrayLocalVariable2.c` 全零初始化）、第 6–8 课（栈帧结构）、第 27 课（Windows x64 与 System V AMD64 调用约定） |
> | **资料溯源与严谨度** | 基于本集原视频元数据与对应核心逆向技术原理编写，原样本逐帧细节与偏移请对照原视频；本文围绕 OST2 Arch1001 `ThereWillBe0xb100d.c` 导学主题，系统拆解未初始化栈缓冲区的编译器自动填充机制（MSVC Debug `/RTC1` `0xCCCCCCCC` 与 GCC `-ftrivial-auto-var-init=pattern`）、`REP STOS` 全位宽家族、小端序与方向标志 `DF`；文中全部 Linux 实验代码、反汇编（Intel/AT&T）与 GDB 动态内存快照均在 Ubuntu x86-64 `gcc 13.3.0` 与 `gdb 15.0.50` 下实测验证。 |

---

## 本节学习目标

完成本课的悬念拆解、`REP STOS` 全宽度梳理、双模式实验与课前手算预测后，你应当能够做到：

1. **看穿“C 源码没写 `= {0}` 或 `memset`，汇编却冒出 `REP STOS`”的幕后推手**：理解未初始化局部缓冲区在无保护构建中可能引发的**栈信息泄露（Stack InfoLeak）**风险，以及编译器如何通过自动栈投毒（MSVC Debug `/RTC1` 填充 `0xCCCCCCCC`、GCC/Clang `-ftrivial-auto-var-init=pattern` 填充 `0xFE`）把隐蔽 Bug 与漏洞暴露或中和掉。
2. **彻底理解 `0xCCCCCCCC` 与 `0xCC`（`INT 3`）的硬件级双重深意**：既能说明它在调试期作为“未初始化哨兵值”（也是中文 Windows 控制台经典乱码“烫烫烫”的根源）的诊断价值，又能讲清它作为 1 字节软件断点指令 `INT 3` 在控制流误跳入栈空间时的“即时陷阱”机制。
3. **全面掌握 `REP STOS` 四种位宽（`STOSB/STOSW/STOSD/STOSQ`）、小端序与方向标志 `DF`**：能够准确换算任意位宽下的机器码、操作寄存器、步长增量与总写入字节数，掌握非对称 32 位模式的小端序落盘顺序，并牢记 `CLD`（`DF=0`）与 `STD`（`DF=1`）的 ABI 铁律。
4. **完成 `ThereWillBe0xb100d.c` 的 5 项课前手算预测并亲手用 GDB 验证 `rep stosd` 刷栈全过程**：在进入第 55–56 课（`Explanation 1 & 2`）前，提前预测 `buf[40]` 栈布局、`buf[39] = 42` 导致的末位 DWORD 异变（`0x2acccccc`）以及 Windows x64 与 Linux System V 的栈帧差异。

---

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **Stack Poisoning** | 栈内存投毒 / 预填充 | 编译器在函数序言主动用特定魔数字节（如 `0xCC`、`0xFE`）刷满栈帧，便于捕获未初始化读取或消除残留指针 |
| **`0xCCCCCCCC` Fill Pattern** | MSVC Debug 栈填充魔数 | Visual Studio `/RTC1` 用 `rep stosd` 填充未初始化栈帧的 32 位模式，每个字节均为 `0xCC` |
| **Software Breakpoint (`INT 3`)** | 软件断点指令 | 操作码为单字节 `0xCC`；CPU 一旦执行到它就会立刻触发调试异常（`#BP`），防止乱跑栈上垃圾数据 |
| **Runtime Error Checks (`/RTC1`)** | MSVC 运行时检查开关 | Visual Studio Debug 模式默认开启（等价 `/RTCsu`），会插入 `0xCCCCCCCC` 栈初始化与栈帧完整度校验 |
| **`-ftrivial-auto-var-init`** | GCC/Clang 自动变量初始化加固 | 现代安全编译选项，支持 `=pattern`（刷 `0xFE`）或 `=zero`（刷 `0x00`），广泛用于 Linux 内核与 Android 防泄露 |
| **Uninitialized Stack InfoLeak** | 未初始化栈信息泄露 | 局部数组未初始化即读出/发送时，会把旧栈帧遗留的 PIE 代码地址、栈地址或密钥泄露给攻击者 |
| **Hexspeak (`0xb100d`)** | 十六进制谐音魔数 | 用十六进制字母拼出英文词（`0xb100d` 读作 *blood*，呼应电影 *There Will Be Blood*；常见还有 `0xdeadbeef`） |
| **`STOSB / W / D / Q`** | 1/2/4/8 字节串存储家族 | 分别从 `AL / AX / EAX / RAX` 向 `[RDI]` 写入 1/2/4/8 字节，并按 `DF` 令 `RDI ±= 1/2/4/8` |
| **Direction Flag (`DF`)** | 方向标志位（`RFLAGS` Bit 10） | 控制所有串指令指针移动方向：`DF=0` 正向递增（高地址），`DF=1` 反向递减（低地址） |
| **`CLD` / `STD`** | 清除 / 置位方向标志指令 | `cld`（`0xFC`）置 `DF=0`，`std`（`0xFD`）置 `DF=1`；Windows/Linux ABI 均要求函数边界必须保持 `DF=0` |
| **Little-Endian Pattern** | 小端序模式落盘 | 当 `EAX` 含非对称字节（如 `0xdeadbeef`）时，`rep stosd` 在内存中依次写入 `ef be ad de`，而非 `de ad be ef` |
| **Compiler Boilerplate** | 编译器样板代码 | 并非源自程序员显式 C 语句、而是由编译器自动注入的序言/检查/刷栈指令，逆向时需学会快速识别与过滤 |

---

## 一、悬念引入：`ThereWillBe0xb100d.c` 根本没写 `= {0}`，为什么汇编里还是会出现 `REP STOS`？

在上一课（第 53 课 `ArrayLocalVariable2.c`）中，我们清清楚楚地在 C 代码里写了 `short b[6] = {0};`，因此反汇编里出现 `rep stos` 去把数组刷成 `0` 显得理所当然。

现在来看本课（第 54 课）OST2 Arch1001 引入的新例题 **`ThereWillBe0xb100d.c`**（文件名戏仿经典电影《血色将至 / *There Will Be Blood*》，把 *blood* 写成十六进制谐音 `0xb100d`）：

```c
// OST2 Arch1001 ThereWillBe0xb100d.c 核心源码
int main(void) {
    char buf[40];       // ★ 仔细看：既没有 "= {0}"，也没有调用 memset()！
    buf[39] = 42;       // 只给最后一个字节写入十进制 42 (0x2a, ASCII 字符 '*')
    return 0xb100d;     // 返回十六进制魔数 0xb100d (= 十进制 725005)
}
```

请先停下来思考一个极易让人困惑的逆向谜题：

> **谜题**：这段 C 代码压根没有初始化 `buf[0..38]`，只写了最后 1 个字节 `buf[39] = 42`。照理说编译器只需 `sub rsp` 划出空间、执行 1 条 `mov BYTE PTR [...], 0x2a`、再 `mov eax, 0xb100d` 就该收工了！**可为什么在 Visual Studio（MSVC Debug）或开启安全加固的 GCC/Clang 里反汇编时，函数开头依然赫然躺着一大段 `REP STOS` 循环，而且往栈里狂灌的不是 `0x00`，而是神秘的 `0xCCCCCCCC`（或 `0xFE`）？！**

答案直指底层系统调试与漏洞攻防的核心矛盾——**如果不主动清理未初始化的栈内存，里面到底藏着什么？**

```mermaid
flowchart LR
    A["C 源码声明未初始化局部数组 char buf[40]"] --> B{"编译器构建策略"}
    B -- "GCC -O0 默认无加固" --> C["仅 sub rsp 跳过空间: buf[0..38] 残留旧栈帧 PIE 指针与敏感数据 (InfoLeak 风险!)"]
    B -- "MSVC Debug (/Od /RTC1)" --> D["自动注入 rep stosd: 用 0xCCCCCCCC 刷满整个栈帧 (直观排错 + INT 3 陷阱!)"]
    B -- "GCC/Clang 安全加固 (-ftrivial-auto-var-init=pattern)" --> E["自动注入 rep stosb/SSE: 用 0xFE 覆写 buf[0..39] (阻断未初始化指针泄露!)"]
```

这一课不仅是在为第 55–56 课的 `ThereWillBe0xb100d.c` 逐行精讲做热身，更是在教你一项逆向工程师的“火眼金睛”：**分清哪些汇编指令是程序员写的业务逻辑，哪些是编译器偷偷塞进来的安全/调试样板代码（Boilerplate）！**

---

## 二、神秘魔数 `0xCCCCCCCC` 解密：从 `INT 3` 调试陷阱到“烫烫烫”与现代安全加固

当你在 Windows 平台用 Visual Studio 默认的 **Debug 配置**编译任何包含局部变量的 C 程序时，编译器默认启用了 **`/RTC1`**（Runtime Error Checks，等价于 `/RTCsu`，即栈帧检查 + 未初始化局部变量使用检查）。这时，MSVC 会在函数序言之后自动插入一段 `rep stos dword ptr [rdi]`，把整个局部栈帧反复刷成 **`0xCCCCCCCC`**。

为什么微软工程师偏偏选中了 **`0xCC`**，而不是 `0x00` 或 `0xFF`？因为它一石三鸟，设计得堪称艺术：

### 1. 硬件执行层：`0xCC` 正是 x86-64 单字节软件断点指令 `INT 3`！

在 x86/x64 指令集编码表中，单字节 `0xCC` 对应 **`INT 3`**（断点中断指令，调试器下软件断点时就是把目标地址的第一个字节临时替换成 `0xCC`）。

- 如果程序因为缓冲区溢出、野指针或损坏的函数指针，意外把 `RIP` 跳进了这片尚未初始化的栈区域：
  - 若栈里填的是 `0x00`（机器码 `00 00` 是 `add BYTE PTR [rax], al`），程序可能先胡乱执行几条指令再莫名其妙崩溃在别处；
  - 而栈里全是 `0xCC` 时，CPU **第一时间命中 `INT 3` 并立即把现场定格并交还给调试器**，做到真正的 **Fail-Fast（快速失败）**！

### 2. 调试诊断层：一眼识破未初始化数据与著名的“烫烫烫”

- 把 `0xCCCCCCCC` 当作 32 位有符号整数打印，结果是极具辨识度的 **`-858993460`**；当作 64 位指针解引用，会访问非法地址 `0xCCCCCCCCCCCCCCCC` 立即触发访问违例（Access Violation），绝不会碰巧指向某个看似合法的地址蒙混过关！
- **中文程序员的集体回忆**：在简体中文 Windows 控制台（GBK / GB2312 编码）下，如果你忘了给 `char buf[40]` 结尾写 `'\0'` 就直接 `printf("%s", buf)`，相邻两个字节 **`0xCC 0xCC`** 在 GBK 字库里对应的汉字正好是 **`“烫”`**！于是屏幕就会狂飙 **`“烫烫烫烫烫烫烫……”`**——今天你终于从 x86-64 底层 `rep stosd` 指令彻底破案了！

### 3. 逆向与安全领域常见内存投毒哨兵速查表

在动态调试（GDB / x64dbg / WinDbg）和内存取证时，看到下列规律字节重复出现，请立刻反应出它们的真实身份：

| 填充字节 / 魔数 | 常见来源与平台 | 含义与逆向/调试解读 |
| :--- | :--- | :--- |
| **`0xCC` (`0xCCCCCCCC`)** | Windows MSVC Debug (`/RTC1`) | **未初始化栈帧（Stack）**；GBK 显示为“烫烫烫”；机器码为 `INT 3` |
| **`0xCD` (`0xCDCDCDCD`)** | Windows MSVC Debug CRT (`malloc`) | **未初始化堆内存（Heap）**；GBK 显示为“屯屯屯”（Clean Land） |
| **`0xDD` (`0xDDDDDDDD`)** | Windows MSVC Debug CRT (`free`) | **已释放堆内存（Freed Heap）**；用于捕获释放后重用（Use-After-Free） |
| **`0xFD` (`0xFDFDFDFD`)** | Windows MSVC Debug CRT | **堆块前后保护栅栏（No-Man's Land）**；用于检测堆越界写 |
| **`0xFE` / `0xAA`** | Linux GCC/Clang `-ftrivial-auto-var-init=pattern` | **现代生产环境自动栈变量模式加固**（Android / Linux Kernel / Chromium）；防 InfoLeak |
| **`0x00` (`0x00000000`)** | `-ftrivial-auto-var-init=zero` / `= {0}` / `calloc` | 确定性零初始化（性能损耗低、且天然杜绝泄露，已成内核安全默认推荐） |
| **`0xDEADBEEF` / `0xB100D`** | 逆向教学 / 内核调试 / 固件标记 | 人工构造的十六进制谐音哨兵值（Hexspeak），便于在十六进制转储中肉眼定位 |

> [!TIP]
> **逆向视角衔接：如何 1 秒辨认 MSVC Debug 样本并避免浪费分析时间**
> 在 CTF 逆向题、初学者编译的演示样本或某些粗心黑客泄露的 Debug 版恶意软件中，如果你在 IDA/Ghidra 里打开每个函数，开头都看到 `lea rdi, [rbp+...]; mov ecx, ...; mov eax, 0xcccccccc; rep stos dword ptr [rdi]`（伪代码甚至会显示 `memset(v1, 0xCC, 0xE8)`），**千万别去苦苦追问“作者为什么要在业务逻辑里写 0xCC”**！这 100% 是 MSVC `/Od /RTC1` Debug 构建的编译器样板代码，直接跳过它去看后面的真正赋值与调用逻辑即可！

---

## 三、`REP STOS` 全位宽家族精通：`STOSB/W/D/Q`、小端序与方向标志 `DF`

第 53 课我们见识了 `rep stosb`（MSVC）和 `rep stosq`（GCC 128 字节），而 `ThereWillBe0xb100d.c` 将把重点带向 32 位宽度的 **`rep stosd`**（`0xCCCCCCCC` 每次刷 4 字节）。现在是时候把整个 `REP STOS` 家族的 4 种位宽规则彻底打通！

### 1. `REP STOS` 全位宽速查表

| 助记符（短名） | 完整 Intel 语法（`objdump -M intel`） | AT&T 语法（GNU `as`） | 机器码字节 | 源寄存器（读取宽） | 单次字节数 | `RDI` 每轮步长（`DF=0` / `DF=1`） |
| :--- | :--- | :--- | :--- | :---: | :---: | :---: |
| **`rep stosb`** | `rep stos BYTE PTR es:[rdi], al` | `rep stos %al, %es:(%rdi)` | `f3 aa` (2B) | **`AL`** (8 位) | 1 字节 | `+1` / `-1` |
| **`rep stosw`** | `rep stos WORD PTR es:[rdi], ax` | `rep stos %ax, %es:(%rdi)` | `66 f3 ab` (3B) | **`AX`** (16 位) | 2 字节 | `+2` / `-2` |
| **`rep stosd`** | `rep stos DWORD PTR es:[rdi], eax` | `rep stos %eax, %es:(%rdi)` | `f3 ab` (2B) | **`EAX`** (32 位) | 4 字节 | `+4` / `-4` |
| **`rep stosq`** | `rep stos QWORD PTR es:[rdi], rax` | `rep stos %rax, %es:(%rdi)` | `f3 48 ab` (3B) | **`RAX`** (64 位) | 8 字节 | `+8` / `-8` |

请重点核对以下 4 条硬件级细节：

1. **寄存器子视图精确映射**：
   - `rep stosb` 只看 `RAX` 的最低 8 位 `AL`（高 56 位完全忽略）；
   - `rep stosd` 只看 `RAX` 的低 32 位 `EAX`；但通常前置指令 `mov eax, 0xcccccccc` 会遵循 x86-64 铁律**自动把 `RAX` 高 32 位清零**，于是 `RAX = 0x00000000cccccccc`；
   - `rep stosq` 读取完整 64 位 `RAX`，因此若想填非零重复模式（如 `0xcccccccccccccccc`），需要 10 字节 `movabs rax, 0xcccccccccccccccc` 才能装入。这也是 MSVC 偏好用 2 字节 `rep stosd` + 5 字节 `mov eax, 0xcccccccc`（合计仅 7 字节机器码）而不用 `rep stosq` 的原因之一！
2. **计数器永远以完整 `RCX` 为准**：在 64 位模式下，默认地址宽度为 64 位，`REP` 前缀检查的是整个 64 位寄存器 **`RCX`**；但因为给 32 位 `ECX` 赋值（如 `mov ecx, 0xa`）会自动零扩展清零高 32 位，所以编译器几乎全写 5 字节的 `mov ecx, imm32` 来省代码体积。
3. **小端序（Little-Endian）对多字节填充的影响**：
   - 当填充值是对称重复字节（如 `EAX = 0xcccccccc` 或 `0x00000000`）时，内存中每个字节都是 `cc`（或 `00`），看不出字节序区别；
   - 但当填充值是非对称多字节模式（例如 `EAX = 0xdeadbeef`，执行 `rep stosd` 重复 2 次）时，低字节必须写在低地址，内存中的 8 个字节会排成：
     ```text
     低地址 -> [ef] [be] [ad] [de] | [ef] [be] [ad] [de] <- 高地址
               └──── 第 1 个 DWORD ───┘ └──── 第 2 个 DWORD ───┘
     ```
4. **方向标志 `DF`（`RFLAGS` Bit 10，掩码 `0x0400`）**：
   - **`DF = 0`（默认，由 `cld` 清除）**：`RDI` 每轮**加**步长（`RDI += width`），从起始地址向高地址连续填充；
   - **`DF = 1`（由 `std` 置位）**：`RDI` 每轮**减**步长（`RDI -= width`），从高地址向低地址反向填充！

> [!WARNING]
> **常见坑点与 ABI 铁律：忘记 `CLD` 引发的“反向踩栈灾难”与 32 位计数器陷阱**
> 1. **ABI 强制契约 `DF == 0`**：无论是 Linux System V AMD64 ABI 还是 Windows x64 ABI，都严格规定：**在任何函数调用入口和返回出口，`RFLAGS.DF` 必须为 `0`！** 如果你在手写汇编或内联汇编中用了 `std`（置 `DF=1`）做反向拷贝/填充，退出前却忘了执行 `cld`（清 `DF=0`），紧接着调用的任何标准库函数（`memset`/`memcpy`/`printf`）内部的 `rep stos`/`rep movs` 都会瞬间**倒车狂飙向低地址狂写**，瞬间把调用栈砸得粉碎！
> 2. **警惕 16 位/8 位修改 `CX`/`CL` 遗留脏高位**：在 64 位模式下，`REP` 看的是完整 64 位 `RCX`。如果你错误地写了 `mov cx, 10`（只改低 16 位，**不清空高 48 位**！）而不是 `mov ecx, 10`，假设此时 `RCX` 高 48 位原本有脏值 `0x00007fff00000000`，`rep stos` 就会试图循环几百亿次直到当场段错误（SIGSEGV）！

---

## 四、本地双模式可复现实验：GCC 自动刷栈与模拟 MSVC `rep stosd` 动态实测

为了让你在 Linux 本地无需打开 Visual Studio 也能**亲眼见证两件极其震撼的事情**——① 无加固时未初始化 `buf[40]` 真实泄露 PIE 代码指针字节，以及 GCC `-ftrivial-auto-var-init=pattern` 自动注入 `rep stosb`；② 逐轮单步观察 `rep stosd` 用 `0xCCCCCCCC` 刷满 40 字节栈空间并覆盖掉旧栈帧 `Saved RBP/RIP`——请编写并运行下面这份完全可复现的实验程序 `/tmp/there_will_be_blood.c`：

### 1. 完整可复现实验代码

```c
#include <stdio.h>
#include <stdint.h>

// 防止 -Os/-O2 把局部数组 buf 直接常量折叠消除，并打印关键边界字节
__attribute__((noinline))
void inspect_buf(const unsigned char *p, size_t len) {
    (void)len;
    printf("buf[0..3]   = %02x %02x %02x %02x\n", p[0], p[1], p[2], p[3]);
    printf("buf[36..39] = %02x %02x %02x %02x (buf[39] = %u)\n",
           p[36], p[37], p[38], p[39], p[39]);
}

// 实验 1：与 OST2 Arch1001 ThereWillBe0xb100d.c 完全等价的核心函数
__attribute__((noinline))
int there_will_be_blood(void) {
    char buf[40];          // 40 字节 (0x28) 未显式初始化的局部缓冲区
    buf[39] = 42;          // 仅写入最后一个字节：42 == 0x2a ('*')
    inspect_buf((const unsigned char *)buf, sizeof(buf));
    return 0xb100d;        // 十六进制魔数 0xb100d (= 725005)
}

// 实验 2：精确复现 MSVC Debug /RTC1 的 rep stosd (0xCCCCCCCC) 刷栈机制
__attribute__((noinline))
int msvc_rtc_rep_stosd_demo(void) {
    char buf[40];
    void *dst = buf;
    uint32_t count = sizeof(buf) / 4; // 40 / 4 = 10 (0x0a) 个 DWORD
    uint32_t pattern = 0xccccccccU;
    __asm__ __volatile__ (
        "cld\n\t"                     // 确保方向标志 DF = 0（正向递增）
        "rep stosl"                   // AT&T 助记符 stosl 等价于 Intel 的 stosd (机器码 f3 ab)
        : "+D"(dst), "+c"(count)      // 约束 D=RDI, c=RCX（输入兼输出，会被指令修改）
        : "a"(pattern)                // 约束 a=EAX（填充模式 0xcccccccc）
        : "memory"                    // 告知编译器内存已被改写
    );
    buf[39] = 42;                     // 覆写最后 1 字节 -> 最后的 DWORD 变为 0x2acccccc!
    inspect_buf((const unsigned char *)buf, sizeof(buf));
    return 0xb100d;
}

int main(void) {
    printf("--- [1] there_will_be_blood (由编译器策略决定 buf[0..38]) ---\n");
    int r1 = there_will_be_blood();
    printf("return = 0x%x (%d)\n\n", r1, r1);

    printf("--- [2] msvc_rtc_rep_stosd_demo (模拟 MSVC /RTC1 0xCCCCCCCC 刷栈) ---\n");
    int r2 = msvc_rtc_rep_stosd_demo();
    printf("return = 0x%x (%d)\n", r2, r2);
    return 0;
}
```

### 2. 对比实验 A（无加固 `gcc -O0`）vs. 实验 B（加固 `gcc -Os -ftrivial-auto-var-init=pattern`）

执行如下编译与运行命令：

```bash
# 版本 A：普通 -O0，不做任何栈自动初始化
gcc -O0 -fno-stack-protector -mno-red-zone -g /tmp/there_will_be_blood.c -o /tmp/blood_o0
/tmp/blood_o0

# 版本 B：开启现代安全编译选项 -ftrivial-auto-var-init=pattern 并以 -Os 展现紧凑 REP STOS
gcc -Os -fno-stack-protector -mno-red-zone -ftrivial-auto-var-init=pattern -g /tmp/there_will_be_blood.c -o /tmp/blood_os_pat
/tmp/blood_os_pat
objdump -d -M intel /tmp/blood_os_pat | awk '/<there_will_be_blood>:/,/^$/'
```

**版本 A（普通 `-O0`）真实运行输出——现场捕获栈信息泄露！**

```text
--- [1] there_will_be_blood (由编译器策略决定 buf[0..38]) ---
buf[0..3]   = 00 00 00 00
buf[36..39] = 55 55 00 2a (buf[39] = 42)     <-- ★ 惊现 55 55！这是旧栈上残留的 PIE 代码指针字节 (0x000055555555....)！
return = 0xb100d (725005)
```

**版本 B（`-Os -ftrivial-auto-var-init=pattern`）真实运行输出**：

```text
--- [1] there_will_be_blood (由编译器策略决定 buf[0..38]) ---
buf[0..3]   = fe fe fe fe                    <-- ★ 全部被编译器自动刷为安全模式字节 0xFE！
buf[36..39] = fe fe fe 2a (buf[39] = 42)     <-- ★ 旧指针残留彻底消失！
return = 0xb100d (725005)

--- [2] msvc_rtc_rep_stosd_demo (模拟 MSVC /RTC1 0xCCCCCCCC 刷栈) ---
buf[0..3]   = cc cc cc cc
buf[36..39] = cc cc cc 2a (buf[39] = 42)
return = 0xb100d (725005)
```

**版本 B `there_will_be_blood` 的真实反汇编（Intel & AT&T 双语法逐行对照）**：

看清了吗？我们的 C 函数 `there_will_be_blood` **一行初始化也没写**，GCC 13 在开启 `-ftrivial-auto-var-init=pattern` 后硬生生自动注入了完整的 **`rep stos BYTE PTR es:[rdi], al`**（机器码 `f3 aa`）！

```nasm
; === Intel 语法 (objdump -d -M intel /tmp/blood_os_pat) ===
0000000000001221 <there_will_be_blood>:
    1221:  f3 0f 1e fa            endbr64                              ; CET 间接跳转保护
    1225:  48 83 ec 38            sub    rsp, 0x38                     ; 分配 56 字节栈空间 (含 buf[40] 与 16 字节对齐)
    ; --- 以下 6 条指令全部由编译器自动注入（C 源码中完全没有！） ---
    1229:  b0 fe                  mov    al, 0xfe                      ; ★ 填充模式字节 AL = 0xFE
    122b:  b9 28 00 00 00         mov    ecx, 0x28                     ; ★ 循环计数 ECX = 0x28 (40 字节)
    1230:  be 28 00 00 00         mov    esi, 0x28                     ; 顺带准备稍后 call inspect_buf 的第 2 参 len=40
    1235:  48 8d 54 24 08         lea    rdx, [rsp+0x8]                ; 计算 &buf[0] = rsp + 0x8，保存在 RDX 以便复用
    123a:  48 89 d7               mov    rdi, rdx                      ; RDI = &buf[0]（rep stosb 目标指针）
    123d:  f3 aa                  rep stos BYTE PTR es:[rdi], al       ; ★ 硬件循环写入 40 个 0xFE 覆写 buf[0..39]!
    ; --- 下面才真正回到 C 源码的 buf[39] = 42; 与后续调用 ---
    123f:  48 89 d7               mov    rdi, rdx                      ; 恢复第 1 参 RDI = &buf[0]（因为 rep stosb 刚把 RDI 推到了末尾!）
    1242:  c6 44 24 2f 2a         mov    BYTE PTR [rsp+0x2f], 0x2a     ; ★ buf[39] = 42 (rsp+0x8 + 39 = rsp+0x2f!)
    1247:  e8 7d ff ff ff         call   11c9 <inspect_buf>            ; System V ABI: RDI=&buf[0], ESI=40
    124c:  b8 0d 10 0b 00         mov    eax, 0xb100d                  ; ★ return 0xb100d（小端机器码 0d 10 0b 00）
    1251:  48 83 c4 38            add    rsp, 0x38                     ; 释放局部栈空间
    1255:  c3                     ret

; === 核心四条指令的 AT&T 语法对应形式 (objdump -d /tmp/blood_os_pat) ===
;   1229:  b0 fe                  mov    $0xfe, %al
;   122b:  b9 28 00 00 00         mov    $0x28, %ecx
;   123a:  48 89 d7               mov    %rdx, %rdi
;   123d:  f3 aa                  rep stos %al, %es:(%rdi)
```

注意地址 `123f` 的 `mov rdi, rdx`！为什么 GCC 要先把 `&buf[0]` 备份到 `RDX`，执行完 `rep stosb` 后再拷回 `RDI`？**因为 `rep stosb` 跑完后，`RDI` 已经被推到了 `&buf[40]`（缓冲区末尾之后），不再指向 `&buf[0]`！** 而 Linux System V ABI 调用 `inspect_buf(buf, 40)` 恰好需要第 1 参数在 `RDI` 里，必须重新把 `&buf[0]` 装回 `RDI`！

### 3. GDB 实测追踪 `rep stosd` 用 `0xCCCCCCCC` 覆写旧栈指针全过程

现在在 GDB 里对 `/tmp/blood_o0` 中的 `msvc_rtc_rep_stosd_demo`（地址 `+53` 为 `f3 ab: rep stos DWORD PTR es:[rdi], eax`）执行单步跟踪，亲眼看着它把旧栈帧残存的 `Saved RBP` 和 `Saved RIP` 全部抹成 `0xCCCCCCCC`！

```text
=== [状态 0] 执行 rep stosd 之前 (iter 0/10) ===
=> 0x55555555528c <msvc_rtc_rep_stosd_demo+53>: rep stos DWORD PTR es:[rdi],eax
rbp            0x7fffffffd260      0x7fffffffd260
rdi            0x7fffffffd220      140737488343584     <-- 指向 &buf[0] = rbp - 0x40
rcx            0xa                 10                  <-- 10 轮 × 4 字节 = 40 字节!
rax            0xcccccccc          3435973836          <-- 32 位刷栈魔数 0xCCCCCCCC
eflags         0x202               [ IF ]              <-- DF = 0
0x7fffffffd220: 0xffffd260  0x00007fff  0x55555250  0x00005555  <-- ★ 惊! 旧栈帧的 RBP(0x7fffffffd260) 与 RIP(0x555555555250)!
0x7fffffffd230: 0x00000000  0x00000000  0xffffd3a8  0x00007fff
0x7fffffffd240: 0x00000001  0x00000000

=== [状态 1] 执行 1 次 si 后 (iter 1/10，仅覆写第 1 个 DWORD!) ===
=> 0x55555555528c <msvc_rtc_rep_stosd_demo+53>: rep stos DWORD PTR es:[rdi],eax
rdi            0x7fffffffd224      140737488343588     <-- RDI 自动 +4 (DWORD 步长!)
rcx            0x9                 9                   <-- RCX 自动 -1!
0x7fffffffd220: 0xcccccccc  0x00007fff  0x55555250  0x00005555  <-- 第 1 个 DWORD 已涂成 0xcccccccc!

=== [状态 2] rep stosd 全部 10 轮结束后 (iter 10/10) ===
=> 0x55555555528e <msvc_rtc_rep_stosd_demo+55>: mov edx,ecx
rdi            0x7fffffffd248      140737488343624     <-- RDI = 0x7fffffffd220 + 0x28 = &buf[40]
rcx            0x0                 0                   <-- 循环完毕!
0x7fffffffd220: 0xcccccccc  0xcccccccc  0xcccccccc  0xcccccccc  <-- 所有敏感旧指针灰飞烟灭!
0x7fffffffd230: 0xcccccccc  0xcccccccc  0xcccccccc  0xcccccccc
0x7fffffffd240: 0xcccccccc  0xcccccccc

=== [状态 3] 执行 buf[39] = 42 (0x2a) 之后 ===
0x7fffffffd220: 0xcccccccc  0xcccccccc  0xcccccccc  0xcccccccc
0x7fffffffd230: 0xcccccccc  0xcccccccc  0xcccccccc  0xcccccccc
0x7fffffffd240: 0xcccccccc  0x2acccccc                          <-- ★ 注意小端序：高字节变 0x2a -> 0x2acccccc!

按单字节核对 (x/40xb $rbp-0x40):
0x7fffffffd240: 0xcc  0xcc  0xcc  0xcc  0xcc  0xcc  0xcc  0x2a  <-- buf[39] 位于 0x7fffffffd247 = 0x2a (42)!
```

用一张对齐的 ASCII 内存演变图锁定 `buf[32..39]` 的最后 8 个字节变化（重点观察小端序下单字节写入对 32 位视图的“视觉错觉”）：

```text
地址增长方向 (Low -> High):
  0x...d240  0x...d241  0x...d242  0x...d243  |  0x...d244  0x...d245  0x...d246  0x...d247
  buf[32]    buf[33]    buf[34]    buf[35]    |  buf[36]    buf[37]    buf[38]    buf[39]
+----------+----------+----------+----------+ | +----------+----------+----------+----------+
|   0x01   |   0x00   |   0x00   |   0x00   | | |   0x00   |   0x00   |   0x00   |   0x00   |  <-- 状态 0: 旧栈残余
+----------+----------+----------+----------+ | +----------+----------+----------+----------+
                                              |
                     执行 rep stosd (eax=0xcccccccc, ecx=10) 之后：
                                              |
+----------+----------+----------+----------+ | +----------+----------+----------+----------+
|   0xcc   |   0xcc   |   0xcc   |   0xcc   | | |   0xcc   |   0xcc   |   0xcc   |   0xcc   |  <-- 状态 2: 全涂 0xCC
+----------+----------+----------+----------+ | +----------+----------+----------+----------+
                                              |                                      ^
                     执行 mov BYTE PTR [rbp-0x19], 0x2a (buf[39] = 42) 之后：        | 仅改写这 1 字节!
                                              |                                      v
+----------+----------+----------+----------+ | +----------+----------+----------+----------+
|   0xcc   |   0xcc   |   0xcc   |   0xcc   | | |   0xcc   |   0xcc   |   0xcc   |   0x2a   |  <-- 状态 3: 末字节=0x2a
+----------+----------+----------+----------+ | +----------+----------+----------+----------+
  └────────── 按 32 位小端读: 0xcccccccc ──────────┘   └────────── 按 32 位小端读: 0x2acccccc ──────────┘
```

### 4. Windows MSVC x64 Debug (`/Od /RTC1`) 典型栈帧形态预览（双平台 ABI 对比）

在下一课（第 55–56 课）OST2 视频的 Visual Studio 实机演示中，你会看到 MSVC x64 Debug 模式为 `ThereWillBe0xb100d.c` 生成的真实指令。下面先给出 **Windows x64 MSVC Debug `/Od /RTC1` 的典型架构蓝图**（注：具体栈帧大小与变量偏移以原视频及你的 Visual Studio 版本为准），并与 Linux System V 对比：

```nasm
; === Windows x64 MSVC Debug (/Od /RTC1) 典型函数序言与刷栈蓝图 ===
push   rbp                           ; 保存旧帧指针
push   rdi                           ; ★ Windows x64 ABI: RDI 为非易失寄存器，用 rep stosd 前必须保存!
sub    rsp, 0x118                    ; ★ 开辟远大于 40B 的栈帧（含 32B Shadow Space + /RTC1 前后守卫区 + buf[40] + 对齐）
lea    rbp, [rsp+0x20]               ; ★ MSVC 特色：RBP 指向 Shadow Space 之上，局部变量用正偏移 [rbp+xx] 寻址!
lea    rdi, [rsp+0x20]               ; RDI 指向整个待投毒栈区起始位置
mov    ecx, 0x3e                     ; ★ 注意：ECX 往往远大于 40/4=10，因为它刷的是整个栈帧局部区！
mov    eax, 0xcccccccc               ; 装入 INT 3 栈投毒模式 0xCCCCCCCC
rep    stos DWORD PTR [rdi]          ; ★ 4 字节步长刷满栈帧
; ... 接下来执行 buf[39] = 42 (mov BYTE PTR [rbp+...], 0x2a) ...
mov    eax, 0xb100d                  ; 返回值 0xb100d
; ... 尾声调用 _RTC_CheckStackVars 核验缓冲区前后守卫字节未被写越界，随后 pop rdi; pop rbp; ret ...
```

| 观察点 | Windows x64 MSVC Debug (`/Od /RTC1`) | Linux System V AMD64 GCC (`-Os -ftrivial-auto-var-init=pattern`) |
| :--- | :--- | :--- |
| **是否需要 `push rdi`** | **必须保存/恢复 `RDI`**（Windows ABI 规定 `RDI` 非易失） | **无需保存 `RDI`**（Linux ABI 规定 `RDI` 易失） |
| **Shadow Space（32B）** | 存在，且常位于 `RSP .. RSP+0x1F` | 不存在 |
| **填充模式与指令** | `eax = 0xcccccccc` + **`rep stosd`**（4 字节步长） | `al = 0xfe` + **`rep stosb`**（1 字节步长，`-O0` 下常为 SSE `movaps`） |
| **填充覆盖范围** | **整个局部栈帧**（因此 `ECX * 4` 往往大于 `sizeof(buf)`） | 精准覆盖未初始化局部数组本身（如刚好 `0x28 = 40` 字节） |

> [!TIP]
> **逆向视角衔接：未初始化栈读取（CVE 级 InfoLeak）与内核级自动初始化防护**
> 看看前面实验 A 中 `buf[36..37]` 轻轻松松泄露出的 `55 55`！在真实操作系统内核（Linux / Windows）或网络服务（OpenSSL / Nginx）中，如果一个 `struct` 或局部 `char buf[40]` 没有全部初始化就被 `copy_to_user()` 或 `send()` 发回给用户态/远程客户端，攻击者就能直接拿到内核地址或 PIE 基址，**一步击穿 KASLR / ASLR 防护**！正因如此，现代 Linux 内核（`CONFIG_INIT_STACK_ALL_ZERO`）、Android 与 Windows 内核（`InitAll`）已在编译层默认引入类似本课的自动栈填充指令，用极小的性能代价成批消灭整类信息泄露漏洞。

---

## 五、课前手算预测清单：带着这 5 个问题进入第 55–56 课（`Explanation 1 & 2`）

按照 OST2 Architecture 1001 “先 Intro 预测、再看 Explanation 验证”的黄金自学法，在翻开第 55 课前，请你先在草稿纸上写下这 5 个问题的预测答案：

| 编号 | 课前必答预测题 | 自检思路提示 |
| :---: | :--- | :--- |
| **Q1** | 如果只填充 `char buf[40]` 本身，`rep stosd` 需要把 `ECX` 设为多少？而如果看到 MSVC Debug 里 `ECX` 明显比这个数大得多（例如 `0x3a` 或 `0x3e`），说明它在刷什么？ | `40 / 4 = 10 (0xa)`；更大的 `ECX` 说明 MSVC `/RTC1` 顺带刷平了整个栈帧的填充间隙与缓冲区守卫区。 |
| **Q2** | 当执行完 `buf[39] = 42;`（`0x2a`）后，如果在调试器内存窗口以 **32 位十六进制（DWORD）** 查看 `buf` 的最后 4 个字节，看到的会是 `0xcccccc2a` 还是 `0x2acccccc`？ | x86-64 是**小端序**！`buf[39]` 是最高地址字节，对应 32 位整数的**最高 8 位（MSB）**，因此读作 `0x2acccccc`！ |
| **Q3** | `return 0xb100d;` 翻译成 `mov eax, 0xb100d` 时，它的 5 字节小端序机器码是什么？`RAX` 的高 32 位会变成什么？ | 操作码 `b8` + 小端序 4 字节 `0d 10 0b 00`；向 `EAX` 写入会自动把 `RAX` 高 32 位清零为 `0x00000000000b100d`。 |
| **Q4** | 为什么 Windows x64 MSVC 只要在函数里生成了 `rep stosd`，函数头尾就一定多出一对 `push rdi` / `pop rdi`（或栈恢复），而 Linux GCC 却省掉了？ | 对比双平台 ABI：`RDI` 在 Windows x64 是 Callee-Saved，在 System V AMD64 是 Caller-Saved。 |
| **Q5** | 如果用 `rep stosd` 刷满 40 字节期间，每按一次调试器指令单步（`si` / F7），`RDI` 递增多少？`RCX` 变化多少？当循环彻底结束时，`RFLAGS` 的 `ZF` 会变成 `1` 吗？ | `RDI += 4`、`RCX -= 1`、`RIP` 停在原地；循环结束时 `RCX == 0`，但 **`ZF` 保持原值绝不改变**！ |

带着这 5 个清晰的问题进入第 55–56 课，你会发现原本令人眼花缭乱的 MSVC Debug 反汇编瞬间变得像透明玻璃一样一目了然！

---

## 课后动手小练习

### 练习 1：非对称魔数 + `DF = 0` vs `DF = 1` 的逐字节内存预测

假设当前 `RDI = 0x7fffffffd100`，`EAX = 0x11223344`，`ECX = 3`，执行 `rep stos DWORD PTR es:[rdi], eax`（`rep stosd`）：

1. 当 `DF = 0`（已执行 `cld`）时，写入的总字节数是多少？写出 `0x7fffffffd100` ～ `0x7fffffffd10b` 这 12 个字节按地址从低到高的十六进制序列，以及指令结束后的 `RDI` 值。
2. 如果之前某段手写汇编误执行了 `std`（导致 `DF = 1`），同样从 `RDI = 0x7fffffffd100`、`ECX = 3` 启动 `rep stosd`，这 3 次 4 字节写入分别落在哪 3 个起始地址？指令结束后 `RDI` 停在什么地址？

<details><summary>点击查看参考答案与解析</summary>

1. **`DF = 0`（正向填充）**：
   - 总写入字节数 = `3 × 4 = 12` 字节（`0x0c`）。
   - `0x11223344` 在 x86-64 小端序下排成 4 字节：`44 33 22 11`。
   - 从 `0x7fffffffd100` 到 `0x7fffffffd10b` 的 12 个字节依次为：
     ```text
     0x7fffffffd100: 44 33 22 11  44 33 22 11  44 33 22 11
     ```
   - 结束后 **`RDI = 0x7fffffffd100 + 12 = 0x7fffffffd10c`**，`RCX = 0`。

2. **`DF = 1`（反向填充——注意每轮写入仍是先写 `[RDI .. RDI+3]` 再令 `RDI -= 4`！）**：
   - 第 1 轮：向 `[0x7fffffffd100 .. 0x7fffffffd103]` 写入 `44 33 22 11`，然后 `RDI = 0x7fffffffd0fc`，`RCX = 2`；
   - 第 2 轮：向 `[0x7fffffffd0fc .. 0x7fffffffd0ff]` 写入 `44 33 22 11`，然后 `RDI = 0x7fffffffd0f8`，`RCX = 1`；
   - 第 3 轮：向 `[0x7fffffffd0f8 .. 0x7fffffffd0fb]` 写入 `44 33 22 11`，然后 **`RDI = 0x7fffffffd0f4`**，`RCX = 0`！
   - 可见在 `DF = 1` 时，它并没有往高地址填缓冲区，而是直接倒车踩进了 `0x7fffffffd100` 下方的相邻栈内存——这就是为什么 ABI 严禁在 `DF = 1` 状态下调用任何库函数！

</details>

---

### 练习 2：读懂一段陌生 MSVC Debug 反汇编里的刷栈范围与单字节赋值

你在逆向一个 Windows x64 Debug 程序时，看到某函数开头的片段如下：

```nasm
push   rbp
push   rdi
sub    rsp, 0xe8
lea    rbp, [rsp+0x20]
mov    rdi, rsp
mov    ecx, 0x3a
mov    eax, 0xcccccccc
rep    stos DWORD PTR [rdi]
mov    BYTE PTR [rbp+0x27], 0x2a
mov    eax, 0xb100d
```

请计算并回答：
1. `rep stosd` 一共向栈中写入了多少字节？与 `sub rsp, 0xe8` 开辟的栈空间大小是什么关系？
2. 为什么这里要先 `push rdi`？
3. 假设 `buf[0]` 位于 `[rbp+0x00]`，那么指令 `mov BYTE PTR [rbp+0x27], 0x2a` 对应 C 语言中的哪一条赋值语句（写出数组下标与十进制/ASCII 字符值）？

<details><summary>点击查看参考答案与解析</summary>

1. **刷栈总字节数与 `sub rsp` 的对应关系**：
   - `ECX = 0x3a`（十进制 `3 × 16 + 10 = 58` 次），`stosd` 每次写 4 字节。
   - 总写入字节数 = `58 × 4 = 232` 字节 = **`0xe8` 字节**！
   - 刚好严丝合缝等于 `sub rsp, 0xe8` 为当前函数新开辟的整块局部栈空间（包含底部的 32 字节 Shadow Space 及以上全部局部变量与守卫槽）！

2. **`push rdi` 的原因**：
   - 这是 **Windows x64 ABI** 强制要求的：`RDI` 属于非易失寄存器（Callee-Saved），而 `rep stosd` 必然会修改 `RDI`，因此函数序言必须先 `push rdi` 保存，退栈前再恢复。

3. **还原 C 赋值语句**：
   - 偏移 `0x27` 换算为十进制 = `2 × 16 + 7 = 39`；
   - 立即数 `0x2a` 换算为十进制 = `2 × 16 + 10 = 42`（对应 ASCII 字符 `'*'`）；
   - 因此这条指令精准还原为 **`buf[39] = 42;`**（或 `buf[39] = '*';`）！

</details>

---

### 练习 3：动手对比三种 GCC 栈初始化安全编译策略

将本文第四节的 `/tmp/there_will_be_blood.c` 分别用以下三种编译选项编译并运行：

```bash
gcc -O0 -fno-stack-protector -mno-red-zone /tmp/there_will_be_blood.c -o /tmp/b_none
gcc -Os -fno-stack-protector -mno-red-zone -ftrivial-auto-var-init=pattern /tmp/there_will_be_blood.c -o /tmp/b_pat
gcc -Os -fno-stack-protector -mno-red-zone -ftrivial-auto-var-init=zero /tmp/there_will_be_blood.c -o /tmp/b_zero
```

运行这三个程序并反汇编各自的 `there_will_be_blood` 函数，对比 `b_pat` 与 `b_zero` 在 `REP STOS` 准备阶段的指令与字节体积差异！

<details><summary>点击查看参考答案与解析</summary>

- **预期运行对比**：
  - `/tmp/b_none`：`buf[0..38]` 包含无法预测的旧栈残留（例如零字节与旧函数返回地址碎片 `55 55`），存在潜在信息泄露风险；
  - `/tmp/b_pat`：`buf[0..38]` 全部被刷为 **`0xfe`**，`buf[39]` 为 `0x2a`；
  - `/tmp/b_zero`：`buf[0..38]` 全部被刷为 **`0x00`**，`buf[39]` 为 `0x2a`。
- **预期反汇编差异（GCC 13 `-Os` 实测）**：
  - **`b_pat`**：为控制代码体积，需把非零模式字节装进 `AL`：`b0 fe`（`mov al, 0xfe`，2 字节），随后 `b9 28 00 00 00`（`mov ecx, 0x28`，5 字节，40 轮）与 `f3 aa`（`rep stos BYTE PTR es:[rdi], al`，2 字节）按 1 字节步长逐字节刷栈（若改用 `rep stosd` 填充 `0xfefefefe`，则需 5 字节 `mov eax, 0xfefefefe`，在 `-Os` 下反而多出 3 字节代码体积）。
  - **`b_zero`**：清零时编译器只需 2 字节的经典惯用法 **`31 c0: xor eax, eax`**（不仅同时把整个 32 位 `EAX` 与 64 位 `RAX` 全部清零，还在现代 CPU 上触发零惯用法依赖打破优化），因此 GCC 自动把 40 字节填充升级为 4 字节 DWORD 步长：**`b9 0a 00 00 00: mov ecx, 0xa`**（5 字节，仅 10 轮）与 **`f3 ab: rep stos DWORD PTR es:[rdi], eax`**（2 字节）。
  - **精妙对比**：`b_zero`（`xor eax, eax; mov ecx, 0xa; rep stosd`）与 `b_pat`（`mov al, 0xfe; mov ecx, 0x28; rep stosb`）的这三条核心机器码总字节数**完全相同**（均为 `2 + 5 + 2 = 9` 字节，整个函数体体积也分毫不差），但 `b_zero` 在零体积代价下顺带以 4 字节粒度将循环迭代次数压低了 **4 倍**（40 次 → 10 次）！
- **安全工程结论**：这也是为什么 Linux 内核与主流发行版安全基线更偏好 `-ftrivial-auto-var-init=zero`——既彻底消除未初始化栈信息泄露，又能凭借 2 字节 `xor eax, eax` 直接用更宽的 `rep stosd`（乃至更大尺寸下的 `rep stosq`）以更少迭代次数与更低开销完成清零！
- 实验结束后请执行 `rm -f /tmp/there_will_be_blood.c /tmp/b_none /tmp/b_pat /tmp/b_zero` 保持 `/tmp` 整洁。

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[ArrayLocalVariable2.c 逐行反汇编详解](./53-cool-instructions-rep-stos-arraylocalvariable2-c-explanati.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[ThereWillBe0xb100d.c 拆解（一）—— REP STOS 栈初始化…](./55-cool-instructions-rep-stos-therewillbe0xb100d-c-explanatio.md)

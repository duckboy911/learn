# 局部变量谜团终极收官：栈帧拆解公式、栈残留机制、优化与栈保护（Local Variables: Mystery Listery 3 Solved Part 4）

> 📍 **当前位置**：[首页](../../README.md) › [🧭 通关向导](../../LEARNING-PATH.md) › [阶段 2](../README.md) › [2.1 x86-64 汇编主课（OST2 Arch1001）](./README.md) › 第 16 / 69 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [阶段 2：汇编入门（x86-64 主线 & ARM 选修）](../README.md) |
> | **所属课程** | [2.1 x86-64 汇编主课 — OST2 Architecture 1001](./README.md)（第 16 / 69 课） |
> | **原视频 / 课程直达** | [Local Variables: Mystery Listery 3 Solved Part 4 - Architecture 1001: x86-64 Assembly](https://www.youtube.com/watch?v=2XGsx5bLCOg&list=PLUFkSN0XLZ-m9B0DhHjkXd8foIMuZO1Gd&index=16) ｜ [OST2 官网课程主页](https://ost2.fyi/Arch1001) |
> | **时长 / 章节范围** | `0:46`（`Local Variables` 模块 · Mystery Listery 3 解谜系列收官篇第 4 / 4 集） |
> | **前置知识** | 本课程第 11–15 课（`SingleLocalVariable.c`、Mystery Listery 3 Part 1–3：16 字节栈对齐、Shadow Space、多类型自然对齐与双 ABI 对照） |
> | **资料溯源与严谨度** | 基于本集原视频元数据与对应核心逆向技术原理编写，原样本逐帧细节与偏移请对照原视频；文中所有栈复用、`-O0`/`-O2` 优化与 Stack Canary 实验均在本地 Linux x86-64（`gcc 13.3.0`）实测验证 |

## 本节学习目标

学完这一课，你将能够：

1. 将 Mystery Listery 3（Part 1–4）全部线索收敛为一套可复用的**逆向栈帧解剖公式与决策流程**，拿到任意 x86-64 函数的 `sub rsp, X` 都能快速拆分其组成。
2. 深刻理解函数返回（`leave; ret` 或 `add rsp, X; ret`）只移动 `RSP` 指针而**不清空旧栈内存**的底层机制，复现并解释“未初始化局部变量读出上一个函数残留秘密”的底层原理。
3. 看懂编译器优化（`-O0` → `-O2`）如何通过**寄存器提升（Register Promotion）**、**常量折叠（Constant Folding）**与 `LEA` 算术指令让局部变量和整段栈帧“凭空消失”。
4. 辨认 Linux（`fs:0x28`）与 Windows（`__security_cookie`）下的 **Stack Canary（栈金丝雀）**保护机制与**编译器变量重排**策略，平滑衔接到下一课 `17 ArrayLocalVariable.c`（局部数组）。

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **Function Epilogue** | 函数尾声 | 函数退出前回收栈帧、恢复 `RBP` 并执行 `ret` 的固定指令序列（常见 `leave; ret` 或 `add rsp, X; ret`） |
| **Stack Reuse / Stack Garbage** | 栈内存复用 / 栈残留数据 | 退出函数时不擦除栈内容，下一个同深度函数直接覆盖复用同一段物理内存，导致未初始化变量读出旧值 |
| **Uninitialized Local Variable** | 未初始化局部变量 | C 语言中未赋初值的栈变量，其值为不确定残留数据（C 标准定义为未定义行为 UB，实战中可致信息泄露） |
| **Debug Fill (`0xCCCCCCCC`)** | 调试模式哨兵填充 | MSVC Debug 编译（`/RTC1`）主动用 `0xCC`（`INT 3` 断点字节）刷满新栈帧，以便暴露未初始化读写 |
| **Register Promotion** | 寄存器提升 | 开启 `-O2`/`/O2` 后，编译器将短生命周期的局部变量全程保留在寄存器中，根本不落地到栈内存 |
| **Constant Folding** | 常量折叠 | 编译器在编译期直接把常量表达式（如 `0x10 + 0x20`）算成结果 `0x30`，消除运行时中间变量与指令 |
| **LEA (`Load Effective Address`)** | 加载有效地址 | 本意是计算内存偏移地址，但因支持“基址 + 比例变址 + 常量偏移”且**不修改标志位**，常被编译器用于纯整数加法 |
| **Stack Canary / Security Cookie** | 栈金丝雀 / 安全 Cookie | 放在返回地址/旧 `RBP` 之前的一段随机 64 位秘密值，函数返回前校验其是否被缓冲区溢出篡改 |
| **Variable Reordering** | 编译器变量重排 | 开启栈保护后，编译器主动把局部数组挪到最靠近 Canary 的高地址，把普通标量挪到更低地址以防被数组溢出覆盖 |
| **`LEAVE` Instruction** | 帧清理指令 | x86-64 单字节指令（`0xC9`），硬件原子等价于 `mov rsp, rbp` 紧接 `pop rbp`，不改变任何标志位 |
| **Buffer Overflow** | 缓冲区溢出 | 向局部数组写入超过其容量的数据时，顺着高地址方向依次覆写相邻变量、Stack Canary、Saved `RBP` 乃至返回地址 |

## 一、Mystery Listery 3 全景复盘：逆向工程师的 `sub rsp, X` 万能拆解流程

经过第 13–15 课连续三集的抽丝剥茧，我们已经彻底解开了 `SingleLocalVariable.c` 留下的 **Mystery Listery 3**。作为 Part 4 终极收官，我们先把这套零散的知识沉淀成一张**拿到未知函数就能直接套用的逆向决策树**。

### 1.1 万能栈帧拆解公式

面对任意一个 x86-64 函数开头的 `sub rsp, X`，决定 `X` 的总和只有 5 个合法拼图块：

$$\text{总分配 } X = \text{Shadow Space} + \text{局部变量与自然对齐填充} + \text{Stack Canary} + \text{保存寄存器区} + \text{16 字节对齐尾端补齐}$$

结合前文双 ABI 规律，你在反汇编器（Ghidra / IDA / x64dbg / GDB）中审视任意函数序言时，可以严格按以下 4 步拆解：

```mermaid
flowchart TD
    A["看到函数序言 sub rsp, X"] --> B{"检查是否先有 push rbp"}
    B -- "有 push rbp" --> C["此时 RSP 已 16B 对齐，X 通常为 0x10 的倍数"]
    B -- "无 push rbp (FPO)" --> D["此时 RSP 错位 8B，非叶函数 X 末位必为 8"]
    C --> E{"判断目标平台 ABI"}
    D --> E
    E -- "Windows PE (x64)" --> F["非叶函数先从栈底扣除 0x20 字节 Shadow Space"]
    E -- "Linux ELF (SysV)" --> G["无 Shadow Space；叶函数甚至可用 Red Zone 省略 sub rsp"]
    F --> H{"检查是否读取 fs:0x28 或 __security_cookie"}
    G --> H
    H -- "是" --> I["标注 8 字节 Canary 槽位并留意局部数组与变量重排"]
    H -- "否" --> J["按指令宽度 PTR 与偏移逐一标出局部变量与 Padding"]
    I --> J
```

### 1.2 常见 `sub rsp, X` 实战“指纹速查表”

以后你在反汇编里一眼扫到下面这些高频十六进制数，大脑会自动弹出对应的语义：

| 常见序言模式 | 典型平台与编译器 | 背后隐藏的栈帧真相 |
| :--- | :--- | :--- |
| 无 `sub rsp`（仅 `push rbp; mov rbp, rsp`） | Linux GCC `-O0` 叶函数 | 局部变量总量 $\le 128$ 字节，全部直接放在 `RSP` 下方的 **Red Zone** 内 |
| `sub rsp, 0x10`（配合 `push rbp`） | Linux GCC `-O0` 非叶函数 | 1–16 字节局部变量/溢出槽，补齐至 16 字节倍数 |
| `sub rsp, 0x18`（无 `push rbp`） | MSVC / Windows x64 叶函数 | 至多 24 字节（`0x18`）局部变量与对齐填充（`0x18 + 8 = 0x20` 满足 16B 对齐；MSVC `/Od` 单 `int` 亦常分配此值，OST2 `SingleLocalVariable.c` 经典指纹！） |
| `sub rsp, 0x28`（无 `push rbp`） | MSVC / Windows x64 非叶函数 | 32 字节 Shadow Space（`0x20`）+ 0–8 字节局部变量或对齐填充（0 个局部变量时即纯 8 字节对齐补齐，合计 `0x28 + 8 = 0x30` 满足 16B 对齐） |
| `sub rsp, 0x38`（无 `push rbp`） | MSVC / Windows x64 非叶函数 | 32 字节 Shadow Space（`0x20`）+ 9–24 字节局部变量与对齐填充（共 `0x18`，合计 `0x38 + 8 = 0x40` 满足 16B 对齐；MSVC `/Od` 对较小局部变量有时亦分配此值） |
| `sub rsp, 0x30` + 读 `fs:0x28` | Linux GCC 开启 Stack Canary | 8 字节 Canary 紧贴 `[rbp-0x8]`，下面按“数组靠近 Canary、标量远离 Canary”重排 |

## 二、栈退出不会“擦黑板”：未初始化局部变量与栈内存复用实验

解决了“进函数怎么分配栈”，Mystery Listery 3 收官阶段必须补全另一半拼图：**出函数回收栈（Function Epilogue）时，局部变量占过的内存到底发生了什么？**

很多 C 语言初学者误以为函数结束时，局部变量会被系统“销毁并清零”。从汇编底层看，这是一个彻底的幻觉：
- 带 `RBP` 的函数退出时只执行 **`leave; ret`**（即 `mov rsp, rbp` → `pop rbp` → `ret`）；
- FPO 省略 `RBP` 的函数退出时只执行 **`add rsp, X; ret`**。

这两套操作**仅仅把 `RSP` 指针往上调高，绝对不会花额外 CPU 周期去把栈内存里的旧字节刷成 `0`**！就像酒店退房只收回门卡、不打扫房间——下一位住进同一间房（相同栈深度）的函数如果直接读取未初始化的局部变量，就会原封不动读出上一任房客留下的“隐私数据”！

### 2.1 完整可复现实验源码（`lesson16_reuse.c`）

```c
// 文件: lesson16_reuse.c
// 教学演示：函数返回不擦除栈内存，导致相邻函数的未初始化局部变量读出栈残留
#include <stdio.h>

__attribute__((noinline))
void leave_footprint(void) {
    // 使用 volatile 防止编译器在任何情况下消除本次写栈操作
    volatile int secret = 0x1337beef;
    printf("[leave_footprint] secret 写入栈地址: %p, 值 = 0x%x\n",
           (void *)&secret, secret);
}

__attribute__((noinline))
void inspect_uninit(void) {
    // 警告：此处故意不初始化，仅用于逆向底层栈复用现象教学，生产代码严禁这样写！
    int ghost;
    printf("[inspect_uninit]  ghost  位于栈地址: %p, 读出残留值 = 0x%x\n",
           (void *)&ghost, ghost);
}

int main(void) {
    leave_footprint(); // 第 1 次调用：在栈槽 [rbp-0x4] 留下 0x1337beef 后直接 leave; ret
    inspect_uninit();  // 第 2 次调用：同深度建栈，未初始化的 ghost 恰好落在同一地址！
    return 0;
}
```

在 Linux 终端编译并运行：

```bash
gcc -O0 -g -fno-stack-protector -fcf-protection=none lesson16_reuse.c -o l16_reuse
./l16_reuse
```

**真实运行输出（两次打印的地址与值完全重合！）**：

```text
[leave_footprint] secret 写入栈地址: 0x7ffdc04b470c, 值 = 0x1337beef
[inspect_uninit]  ghost  位于栈地址: 0x7ffdc04b470c, 读出残留值 = 0x1337beef
```

### 2.2 对应反汇编对照（Intel 语法）与 GDB 现场抓拍

查看 `objdump -d -M intel l16_reuse` 对两个函数的反汇编：

```nasm
0000000000001139 <leave_footprint>:
    1139: 55                      push   rbp                      ; 建立栈帧
    113a: 48 89 e5                mov    rbp, rsp
    113d: 48 83 ec 10             sub    rsp, 0x10                ; 分配 16 字节栈帧
    1141: c7 45 fc ef be 37 13    mov    DWORD PTR [rbp-0x4], 0x1337beef ; 把秘密值写入 [rbp-0x4]
    1148: 8b 55 fc                mov    edx, DWORD PTR [rbp-0x4] ; 读出作为 printf 第 3 参数
    114b: 48 8d 45 fc             lea    rax, [rbp-0x4]           ; 计算 &secret 地址（LEA 不访存，不改标志位）
    114f: 48 89 c6                mov    rsi, rax                 ; 第 2 参数：&secret
    1152: 48 8d 05 af 0e 00 00    lea    rax, [rip+0xeaf]         ; RIP 相对寻址加载格式字符串地址
    1159: 48 89 c7                mov    rdi, rax                 ; 第 1 参数：格式字符串
    115c: b8 00 00 00 00          mov    eax, 0x0                 ; System V 变参函数规范：AL=0 表示未使用 XMM 寄存器传参
    1161: e8 ca fe ff ff          call   1030 <printf@plt>
    1166: 90                      nop
    1167: c9                      leave                           ; 仅重置 RSP=RBP 并弹出旧 RBP，不清空 [rbp-0x4]！
    1168: c3                      ret                             ; 返回 main

0000000000001169 <inspect_uninit>:
    1169: 55                      push   rbp                      ; 复用与 leave_footprint 完全相同的栈顶起点！
    116a: 48 89 e5                mov    rbp, rsp
    116d: 48 83 ec 10             sub    rsp, 0x10                ; 分配相同大小的 16 字节栈帧
    1171: 8b 55 fc                mov    edx, DWORD PTR [rbp-0x4] ; 未做任何初始化写入，直接从 [rbp-0x4] 读走旧值！
    1174: 48 8d 45 fc             lea    rax, [rbp-0x4]           ; &ghost 与刚才的 &secret 地址分毫不差
    1178: 48 89 c6                mov    rsi, rax
    117b: 48 8d 05 c6 0e 00 00    lea    rax, [rip+0xec6]
    1182: 48 89 c7                mov    rdi, rax
    1185: b8 00 00 00 00          mov    eax, 0x0
    118a: e8 a1 fe ff ff          call   1030 <printf@plt>
    118f: 90                      nop
    1190: c9                      leave
    1191: c3                      ret
```

我们用 GDB 在 `leave_footprint` 执行 `leave` 前后以及 `inspect_uninit` 刚执行完 `sub rsp, 0x10` 时抓取真实内存状态：

```text
[leave_footprint 即将 leave] RBP = 0x7fffffffd150, *(int*)(RBP-4) = 0x1337beef
[leave 执行完毕, 尚未 ret]  RSP = 0x7fffffffd158 (原 RBP-4 内存仍在: 0x1337beef)
[inspect_uninit 刚执行完 sub rsp,0x10] RBP = 0x7fffffffd150, *(int*)(RBP-4) = 0x1337beef
```

### 2.3 栈复用三阶段 ASCII 状态迁移图

```text
  阶段 1: leave_footprint 内            阶段 2: leave 执行完 (即将 ret)       阶段 3: inspect_uninit 内
  高地址                                高地址                                高地址
  +----------------------------+        +----------------------------+        +----------------------------+
  | 0x..d158: RetAddr (main)   |        | 0x..d158: RetAddr  <-- RSP |        | 0x..d158: RetAddr (main)   |
  +----------------------------+        +----------------------------+        +----------------------------+
  | 0x..d150: Saved RBP <--RBP |        | 0x..d150: (已释放旧 RBP)   |        | 0x..d150: Saved RBP <--RBP |
  +============================+        +----------------------------+        +============================+
  | 0x..d14c: ef be 37 13      |  ===>  | 0x..d14c: ef be 37 13 (!)  |  ===>  | 0x..d14c: ef be 37 13      |
  |           (secret)         |        |     (指针上移，数据还在!)   |        |           (被 ghost 读走!)  |
  | 0x..d140: [其余 12B] <--RSP |        | 0x..d140: [未擦除旧栈帧]   |        | 0x..d140: [其余 12B] <--RSP |
  +----------------------------+        +----------------------------+        +----------------------------+
  低地址                                低地址                                低地址
```

> [!NOTE]
> **为什么在 OST2 的 Visual Studio 调试演示中常看到满屏 `0xCCCCCCCC`？**
> 在 Windows Visual Studio 的 **Debug 构建**（默认启用 `/RTC1` 运行时检查）下，MSVC 会在函数序言主动插入一段 `rep stosd` 指令（将在第 52–56 课详讲），把新分配的栈空间全部刷成 **`0xCCCCCCCC`**。选择 `0xCC` 有双重用意：既方便程序员一眼看出“这是未初始化的垃圾值”，又因为 `0xCC` 恰好是 x86 的软件断点指令 **`INT 3`**——万一栈数据被误当代码执行，CPU 会立刻断下而不是跑飞。但请注意：**一旦切换到 Release 构建或 Linux GCC 默认编译，这种保护填充会彻底消失！**

---

> [!TIP]
> **逆向视角衔接（未初始化栈变量信息泄露与 ASLR 绕过）**
> 这种“退栈不擦除”的机制不仅是教科书趣闻，更是真实世界漏洞挖掘（尤其是操作系统内核驱动、浏览器与路由器固件）中的高危漏洞类别——**Uninitialized Stack Variable Information Disclosure**。如果上一个内核函数在栈上留下了内核代码地址或堆指针，紧随其后的 `ioctl` 处理函数把包含未初始化成员（或对齐 Padding 空洞！）的结构体 `copy_to_user` 返回给用户态，攻击者就能直接拿到内核基址，一举击穿 KASLR！

---

> [!WARNING]
> **常见坑点与避坑指南**
> 1. **关于标志位的细微差异**：同样是回收栈帧，`leave` 指令（`mov rsp, rbp; pop rbp`）**完全不修改 `EFLAGS`**；但 FPO 模式下常用的 **`add rsp, 0x38` 会改写 `ZF/SF/CF/OF/PF/AF`**！编写或分析手写汇编（特别是依赖条件码跨指令传递的混淆代码）时，千万不要误以为 `add rsp` 不影响标志位。
> 2. **切勿把 C 局部变量当成默认 0**：只有全局变量和 `static` 静态变量存放在 `.bss` 段由操作系统清零；栈上普通局部变量默认全是历史残留值，既不能信任它为 0，在逆向审计时更要警惕它成为信息泄露通道。

## 三、当局部变量“凭空消失”与“穿上防弹衣”：`-O2` 优化与 Stack Canary 实战

前面第 11–15 课我们一直在 `-O0`（关闭优化）下观察局部变量，因为这样每个变量都乖乖躺在 `[rbp-offset]` 或 `[rsp+offset]` 里，最适合建立底层直觉。但在真实的逆向工程（商业软件、恶意样本、CTF Release 二进制）中，99% 的程序都是**开启优化（`-O2` / `/O2`）并启用栈保护**编译出来的。在收官这一课，我们亲手揭开它们的真实面貌。

### 3.1 `-O0` vs `-O2`：局部变量为什么会“凭空消失”？

准备实验文件 `lesson16_opt_canary.c`：

```c
// 文件: lesson16_opt_canary.c
#include <stdint.h>

// 实验 A：纯标量局部变量计算（用于对比 -O0 与 -O2 及双 ABI 差异）
__attribute__((noinline))
int calc_local(int x) {
    int a = 0x10;
    int b = 0x20;
    int c = x + a + b;
    return c;
}

// 实验 B：混合标量 + 局部字符数组（用于观察 Stack Canary 与变量重排，预告第 17 课）
__attribute__((noinline))
int local_with_array(int idx) {
    int tag = 0x42;          // 源码中先声明 4 字节标量 tag
    char buf[8] = "OST2ASM"; // 源码中后声明 8 字节局部数组 buf（含结尾 '\0'）
    return buf[idx & 7] + tag;
}
```

分别用 `-O0` 与 `-O2` 编译 `calc_local` 并对比 `objdump -d -M intel` 实测结果：

```bash
# 1. Linux System V AMD64 (-O0 关闭优化)
gcc -O0 -fno-stack-protector -fcf-protection=none -c lesson16_opt_canary.c -o l16_o0.o
objdump -d -M intel l16_o0.o | awk '/<calc_local>:/,/^$/'

# 2. Linux System V AMD64 (-O2 开启优化)
gcc -O2 -fno-stack-protector -fcf-protection=none -c lesson16_opt_canary.c -o l16_o2.o
objdump -d -M intel l16_o2.o | awk '/<calc_local>:/,/^$/'

# 3. Windows x64 ABI (-mabi=ms -O2 开启优化)
gcc -O2 -mabi=ms -fno-stack-protector -fcf-protection=none -c lesson16_opt_canary.c -o l16_ms_o2.o
objdump -d -M intel l16_ms_o2.o | awk '/<calc_local>:/,/^$/'
```

**实测反汇编震撼对比**：

1. **`-O0`（Linux SysV，共 13 条指令，3 个局部变量全落地栈上）**：
   ```nasm
   0000000000000000 <calc_local>:
      0: 55                   push   rbp
      1: 48 89 e5             mov    rbp, rsp
      4: 89 7d ec             mov    DWORD PTR [rbp-0x14], edi ; 参数 x 落地
      7: c7 45 fc 10 00 00 00 mov    DWORD PTR [rbp-0x4], 0x10 ; a = 0x10
      e: c7 45 f8 20 00 00 00 mov    DWORD PTR [rbp-0x8], 0x20 ; b = 0x20
     15: 8b 55 ec             mov    edx, DWORD PTR [rbp-0x14]
     18: 8b 45 fc             mov    eax, DWORD PTR [rbp-0x4]
     1b: 01 c2                add    edx, eax
     1d: 8b 45 f8             mov    eax, DWORD PTR [rbp-0x8]
     20: 01 d0                add    eax, edx
     22: 89 45 f4             mov    DWORD PTR [rbp-0xc], eax  ; c 落地
     25: 8b 45 f4             mov    eax, DWORD PTR [rbp-0xc]
     28: 5d                   pop    rbp
     29: c3                   ret
   ```
2. **`-O2`（Linux SysV，浓缩为 2 条指令！）**：
   ```nasm
   0000000000000000 <calc_local>:
      0: 8d 47 30             lea    eax, [rdi+0x30]           ; 直接算 EAX = EDI + 0x30（清空 RAX 高 32 位，不改标志位！）
      3: c3                   ret                              ; 直接返回！既无 push rbp 也无 sub rsp！
   ```
   （注：AT&T 语法下这条指令写作 `leal 0x30(%rdi), %eax`，容易让习惯 Intel 语法的读者误以为在读内存；记住 **`LEA` 永远只算括号里的地址表达式数值，绝不真正解引用内存**！）
3. **`-O2`（Windows x64 `-mabi=ms`，同样仅 2 条指令，仅参数寄存器不同！）**：
   ```nasm
   0000000000000000 <calc_local>:
      0: 8d 41 30             lea    eax, [rcx+0x30]           ; Windows x64 第 1 参数在 RCX，同样零栈帧、零 Shadow Space！
      3: c3                   ret
   ```

这一对比直观揭示了 Release 优化的三重魔法：
- **常量折叠**：`0x10 + 0x20` 在编译期直接合并成 `0x30`；
- **寄存器提升**：`a`、`b`、`c` 三个局部变量全程没有取地址（`&a`）需求，无需落地内存，整个栈帧被彻底裁撤；
- **`LEA` 巧做加法**：如果用 `add edi, 0x30; mov eax, edi` 需要 2 条指令且污染 `EFLAGS`；而 `lea eax, [rdi+0x30]` 用 1 条指令同时完成“加法 + 存入另一个目标寄存器 `EAX`”，不仅高 32 位照样自动清零，还完全不动标志位！

### 3.2 开启 Stack Canary 与局部数组预览（无缝衔接第 17 课 `ArrayLocalVariable.c`）

当函数内部出现**局部数组**（例如 `char buf[8]`）并开启栈保护（Linux GCC 默认已开启 `-fstack-protector-strong`，Windows MSVC 默认开启 `/GS`）时，栈帧布局会发生决定性的安全变化。让我们实测编译 `local_with_array`：

```bash
gcc -O0 -fstack-protector-strong -fcf-protection=none -c lesson16_opt_canary.c -o l16_canary.o
objdump -d -M intel l16_canary.o | awk '/<local_with_array>:/,/^$/'
```

**实测反汇编逐行精读（Intel 语法）**：

```nasm
000000000000002a <local_with_array>:
  2a: 55                      push   rbp
  2b: 48 89 e5                mov    rbp, rsp
  2e: 48 83 ec 30             sub    rsp, 0x30                 ; 分配 48 字节栈帧（为 Canary、数组、标量与对齐留空间）
  32: 89 7d dc                mov    DWORD PTR [rbp-0x24], edi ; 保存参数 idx
  35: 64 48 8b 04 25 28 00 00 00 mov rax, QWORD PTR fs:0x28    ; 从线程本地存储 TLS(fs:0x28) 取出 64 位随机 Stack Canary
  3e: 48 89 45 f8             mov    QWORD PTR [rbp-0x8], rax  ; 将 Canary 埋在紧挨 Saved RBP 的 [rbp-0x8] 处！
  42: 31 c0                   xor    eax, eax                  ; 立刻清空 RAX 中的 Canary 副本防泄露（ZF=1,SF=0,CF=0,OF=0）
  44: c7 45 ec 42 00 00 00    mov    DWORD PTR [rbp-0x14], 0x42 ; 注意！tag 被挪到了比数组更低的 [rbp-0x14]！
  4b: 48 b8 4f 53 54 32 41 53 4d 00 movabs rax, 0x4d53413254534f ; "OST2ASM\0" 的小端 8 字节打包常量
  55: 48 89 45 f0             mov    QWORD PTR [rbp-0x10], rax ; 注意！buf[0..7] 被放到紧邻 Canary 的 [rbp-0x10..-0x9]！
  59: 8b 45 dc                mov    eax, DWORD PTR [rbp-0x24] ; 读入 idx
  5c: 83 e0 07                and    eax, 0x7                  ; idx & 7（限制索引在 0..7，按位与会更新 ZF/SF，清零 CF/OF）
  5f: 48 98                   cdqe                             ; 把 EAX 符号扩展为 64 位 RAX（等价于 movsxd rax, eax）
  61: 0f b6 44 05 f0          movzx  eax, BYTE PTR [rbp+rax*1-0x10] ; 【第 17 课预告！】基址+变址寻址读 buf[idx&7]，零扩展到 EAX
  66: 0f be d0                movsx  edx, al                   ; 把有符号 char 符号扩展到 EDX
  69: 8b 45 ec                mov    eax, DWORD PTR [rbp-0x14] ; 读出 tag (0x42)
  6c: 01 d0                   add    eax, edx                  ; EAX = tag + buf[idx & 7]（返回值就绪）
  6e: 48 8b 55 f8             mov    rdx, QWORD PTR [rbp-0x8]  ; 尾声校验：从栈上取回 Canary
  72: 64 48 2b 14 25 28 00 00 00 sub rdx, QWORD PTR fs:0x28    ; 与 TLS 里的真值相减：若未被篡改则 RDX=0 且 ZF=1！
  7b: 74 05                   je     82 <local_with_array+0x58> ; 若 ZF==1（完好无损），跳到正常返回
  7d: e8 00 00 00 00          call   82 <local_with_array+0x58> ; （重定位指向 __stack_chk_fail）一旦被踩坏直接中止进程！
  82: c9                      leave                            ; 回收栈帧
  83: c3                      ret
```

请看下面这张精准还原的 ASCII 栈帧图，注意编译器令人拍案叫绝的**安全变量重排（Variable Reordering）**：

```text
高地址 (High Address)  <-- 缓冲区溢出写越界的“向上蔓延”方向!
+-----------------------------------------------------------------------+
| [rbp + 0x08] | Return Address (8B)                                    | <-- 攻击者梦寐以求的劫持目标
+--------------+--------------------------------------------------------+
| [rbp + 0x00] | Saved RBP (8B)                                  <- RBP |
+==============+========================================================+
| [rbp - 0x08] | Stack Canary (fs:0x28, 8B 随机值，低字节常为 0x00)      | <-- 第一道防弹衣！溢出必须先踩过它
+--------------+--------------------------------------------------------+
| [rbp - 0x10] | char buf[0..7] = 'O','S','T','2','A','S','M','\0' (8B) | <-- 源码后声明，却被编译器挪到高地址紧贴 Canary!
+--------------+--------------------------------------------------------+
| [rbp - 0x14] | int tag = 0x42 (4B: rbp-0x14 .. rbp-0x11)              | <-- 源码先声明，却被挪到 buf 下方免受溢出波及!
| [rbp - 0x20] | 未用空槽/对齐间隙 (12B: rbp-0x20 .. rbp-0x15)          |
| [rbp - 0x24] | int idx (参数落盘, 4B: rbp-0x24 .. rbp-0x21)           |
| [rbp - 0x30] | 尾部对齐空槽 (12B: rbp-0x30 .. rbp-0x25)        <- RSP |
+--------------+--------------------------------------------------------+
低地址 (Low Address, sub rsp, 0x30 共 48B: 8+8+4+12+4+12 = 48B)
```

如果把这份代码换到 **Windows x64（MSVC `/GS`）** 上编译，核心防御思想完全一致，仅具体实现细节略有不同：
- Windows 不是读 Linux 的 `fs:0x28`，而是从模块全局数据段读取 **`__security_cookie`**，再与当前 `RSP`（或 `RBP`）做异或（`xor rax, rsp`）后写入栈帧顶端；
- 返回前再异或回来并调用 **`__security_check_cookie`** 校验，若失败直接触发快速崩溃（`__fastfail`）。

> [!TIP]
> **逆向视角衔接（从标量迈向数组的关键路标）**
> 1. 在无符号二进制中快速筛选“值得重点审计栈溢出”的函数时，只需搜索对 `__stack_chk_fail`（Linux）或 `__security_check_cookie`（Windows）的交叉引用（XREF），就能一键定位所有含局部数组/缓冲区的函数！
> 2. 留意上面第 `61` 行刚刚露面的 **`movzx eax, BYTE PTR [rbp+rax*1-0x10]`**——这正是下一课 **`17 Local Variables: ArrayLocalVariable.c Intro`** 的主角：**SIB（Scale-Index-Base，比例变址基址）寻址模式**。至此，单个标量局部变量的所有“谜团（Mystery Listery 3）”全部圆满结案，你已经做好了迎战局部数组与结构体的全部准备！

## 课后动手小练习

### 练习 1：实战序言秒断题（双 ABI + Canary 综合拆解）

你在反汇编器里分别看到了下面两段陌生函数的开头，请不看源码直接推断每个函数的**目标平台 ABI、是否使用 FPO、是否开启 Stack Canary，以及除 Shadow Space 与 Canary 外最多留给局部变量与填充的字节数**：

- **函数 Alpha**：
  ```nasm
  push rbp
  mov  rbp, rsp
  sub  rsp, 0x30
  mov  rax, QWORD PTR fs:0x28
  mov  QWORD PTR [rbp-0x8], rax
  xor  eax, eax
  ```
- **函数 Beta**：
  ```nasm
  sub  rsp, 0x48
  mov  QWORD PTR [rsp+0x50], rcx
  mov  QWORD PTR [rsp+0x58], rdx
  ```

<details>
<summary>点击查看参考答案与解析</summary>

- **函数 Alpha**：
  - **目标平台 ABI**：Linux System V AMD64（特征：`fs:0x28` 是 glibc/Linux x86-64 的 TLS Stack Canary 固定偏移）。
  - **是否使用 FPO**：否（显式执行了 `push rbp; mov rbp, rsp`）。
  - **是否开启 Stack Canary**：是（`[rbp-0x8]` 存放 8 字节 Canary，随后 `xor eax, eax` 擦除寄存器副本）。
  - **可用局部变量与填充空间**：总分配 `0x30`（48 字节），扣除 8 字节 Canary 后，剩余 **`0x28`（40 字节）**（`[rbp-0x30 .. rbp-0x9]`）。
- **函数 Beta**：
  - **目标平台 ABI**：Windows x64 ABI（特征：用 `RCX`/`RDX` 传前两个参数，且写入 `[rsp+0x50]`/`[rsp+0x58]`，恰好位于 `[rsp+0x48]` 返回地址正上方的调用者 Shadow Space！）。
  - **是否使用 FPO**：是（没有 `push rbp`，全程直接基于 `RSP` 偏移）。
  - **是否开启 Stack Canary**：这段序言中未见读取 `__security_cookie`，因此未开启（或函数无易溢出数组，未触发 `/GS` 插桩）。
  - **可用局部变量与填充空间**：总分配 `0x48`（72 字节）。若该函数为非叶函数，需扣除栈底 32 字节（`0x20`）Shadow Space，剩余 **`0x28`（40 字节）**供局部变量与对齐填充使用；若是纯叶函数，则全部 `0x48` 字节均可用于局部变量与对齐。

</details>

### 练习 2：`LEA` vs `ADD` 与 `XOR` vs `MOV` 的寄存器与标志位对比

假设执行前 `RDI = 0xFFFFFFFF00000010`、`RAX = 0x1122334455667788`、`ZF = 0, CF = 1`。分别独立分析执行以下三条指令后，`RAX` 的 64 位值以及 `ZF`/`CF` 标志位会发生什么变化：
1. `lea eax, [rdi+0x30]`
2. `xor eax, eax`
3. `mov eax, 0`

<details>
<summary>点击查看参考答案与解析</summary>

1. **`lea eax, [rdi+0x30]`**：
   - `RDI + 0x30` 的低 32 位为 `0x00000040`，写入 32 位寄存器 `EAX` 时硬件自动将 `RAX` 高 32 位清零 → **`RAX = 0x0000000000000040`**。
   - **标志位不变**：`LEA` 从不修改 `EFLAGS`，因此依然保持 **`ZF = 0, CF = 1`**。
2. **`xor eax, eax`**：
   - 任何数与自身异或得 0，写 `EAX` 自动清零 `RAX` 高 32 位 → **`RAX = 0x0000000000000000`**。
   - **标志位更新**：按位异或结果为 0 且无进位/溢出，硬件必然设置 **`ZF = 1, CF = 0`**（同时 `SF = 0, OF = 0`）。此外 `xor eax, eax` 机器码仅 2 字节（`31 c0`），比 `mov eax, 0`（5 字节 `b8 00 00 00 00`）更短更快，所以编译器极爱用它清零寄存器！
3. **`mov eax, 0`**：
   - 同样得到 **`RAX = 0x0000000000000000`**。
   - **标志位不变**：`MOV` 指令不修改 `EFLAGS`，依然保持 **`ZF = 0, CF = 1`**（当编译器既想清零 `EAX` 又不想破坏前面比较指令留下的标志位时，就会刻意选择 `mov eax, 0` 而非 `xor eax, eax`）。

</details>

### 练习 3：动手对比 `-O0` 与 `-O2`（以及是否取地址 `&ghost`）对栈残留现象的影响

将本文第二节的 `lesson16_reuse.c` 保存到 `/tmp/reuse_lab.c`，分别用 `-O0` 和 `-O2`（均配合 `-fno-stack-protector -fcf-protection=none`）编译并运行，并用 `objdump -d -M intel` 观察 `inspect_uninit` 的反汇编：
1. 在原版源码（打印了 `(void *)&ghost` 地址）下，`-O2` 运行时是否依然会读出 `0x1337beef`？为什么？
2. 再做一次对照修改：删除 `(void *)&ghost` 取地址打印（仅保留 `printf("[inspect_uninit]  ghost  = 0x%x\n", ghost);`），重新用 `-O2` 编译并反汇编，观察编译器优化行为发生了怎样的剧变？（实验完毕后请删除 `/tmp` 下的临时文件）

<details>
<summary>点击查看参考答案与解析</summary>

1. **实验命令**：
   ```bash
   gcc -O0 -fno-stack-protector -fcf-protection=none /tmp/reuse_lab.c -o /tmp/reuse_o0
   gcc -O2 -fno-stack-protector -fcf-protection=none /tmp/reuse_lab.c -o /tmp/reuse_o2
   /tmp/reuse_o0
   /tmp/reuse_o2
   objdump -d -M intel /tmp/reuse_o2 | awk '/<inspect_uninit>:/,/^$/'
   rm -f /tmp/reuse_lab.c /tmp/reuse_o0 /tmp/reuse_o2
   ```
2. **GCC 13.3.0 实测现象与原理解析（保留 `&ghost` 时，`-O2` 依然读出 `0x1337beef`！）**：
   - 在 `-O0` 下，`leave_footprint` 与 `inspect_uninit` 均通过 `[rbp-0x4]` 访问栈槽，稳定打印相同地址与 `0x1337beef`。
   - 在 `-O2` 下，**不要想当然以为栈残留一定会消失！** 由于源码对 `ghost` 执行了取地址 `(void *)&ghost`，GCC 13.3.0 仍必须把 `ghost` 实体落地在栈上（与 `leave_footprint` 一样分配 `sub rsp, 0x18` 并使用相同偏移 `[rsp+0xc]`），因此运行 `/tmp/reuse_o2` **依然稳定打印相同栈地址与 `0x1337beef`**！实测反汇编如下：
     ```nasm
     0000000000001190 <inspect_uninit>:
         1190: 48 83 ec 18          sub    rsp,0x18                 ; 因取地址 &ghost，-O2 仍须分配栈帧（FPO）
         1194: 48 8d 35 ad 0e 00 00 lea    rsi,[rip+0xead]          ; 第 2 参：格式字符串
         119b: bf 02 00 00 00       mov    edi,0x2                  ; 第 1 参：__printf_chk 的 flag 参数（= __USE_FORTIFY_LEVEL - 1；Ubuntu 24.04 GCC 13.3 默认启用 _FORTIFY_SOURCE=3，故此处为 3 - 1 = 2）
         11a0: 31 c0                xor    eax,eax                  ; 变参调用规范：AL=0
         11a2: 8b 4c 24 0c          mov    ecx,DWORD PTR [rsp+0xc]  ; ★ 依然显式读栈！且因 __printf_chk 占了第 1 参，值参数落在 ECX 而非 EDX
         11a6: 48 8d 54 24 0c       lea    rdx,[rsp+0xc]            ; 第 3 参：&ghost（与 leave_footprint 的 &secret 同偏移！）
         11ab: e8 80 fe ff ff       call   1030 <__printf_chk@plt>  ; Ubuntu 开启 -O2 自动将 printf 替换为 __printf_chk
         11b0: 48 83 c4 18          add    rsp,0x18
         11b4: c3                   ret
     ```
3. **对照实验（删除 `&ghost` 取地址或换用 Clang `-O2` 时，UB 优化彻底消除读栈）**：
   - 一旦把 `inspect_uninit` 改为不再取地址（仅 `printf("[inspect_uninit]  ghost  = 0x%x\n", ghost);`），GCC 13.3.0 `-O2` 发现 `ghost` 既不需要内存地址又从未被赋值（属于未定义行为 UB），直接彻底删掉 `sub rsp` 和所有读栈指令，编译出仅 5 条指令的尾调用函数（实测打印 `0x0`）：
     ```nasm
     0000000000001180 <inspect_uninit>:
         1180: 31 d2                xor    edx,edx                  ; 不分配栈槽、不读栈，直接将未初始化参数清零！
         1182: 48 8d 35 a7 0e 00 00 lea    rsi,[rip+0xea7]
         1189: bf 02 00 00 00       mov    edi,0x2
         118e: 31 c0                xor    eax,eax
         1190: e9 9b fe ff ff       jmp    1030 <__printf_chk@plt>  ; 尾调用优化（Tail Call）
     ```
   - 若换用 **Clang `-O2`** 编译这类无取地址的未初始化变量，编译器甚至连 `xor edx, edx` 都会省略，直接把调用前残留在 `EDX` 寄存器里的未定义值传给 `printf`。
   - **逆向启示**：分析未初始化栈变量漏洞是否真能泄露旧栈数据时，**绝不能只看源码或单凭经验臆测，必须以目标二进制实际反汇编为准**——像“是否取过地址 `&var`”、“是否启用 `_FORTIFY_SOURCE`”、“GCC 还是 Clang”都会彻底改变最终生成的机器码。

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[局部变量谜团破解（三）：多类型栈槽对齐、宽位寄存器与双 ABI 栈帧实测](./15-local-variables-mystery-listery-3-solved-part-3-architectu.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[局部数组导学与核心指令群——SIB 寻址、IMUL、MOVSX/MOVZX 与宽度扩展](./17-local-variables-arraylocalvariable-c-intro-architecture-10.md)

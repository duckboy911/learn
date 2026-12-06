# 第 42 课：ForLoopNoRet.c 逐行反汇编拆解、GDB 迭代追踪与双平台循环对比（Boolean Logic: ForLoopNoRet.c Explanation）

> 📍 **当前位置**：[首页](../../README.md) › [🧭 通关向导](../../LEARNING-PATH.md) › [阶段 2](../README.md) › [2.1 x86-64 汇编主课（OST2 Arch1001）](./README.md) › 第 42 / 69 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [阶段 2：汇编入门（x86-64 主线 & ARM 选修）](../README.md) |
> | **所属课程** | [2.1 x86-64 汇编主课 — OST2 Architecture 1001](./README.md)（第 42 / 69 课） |
> | **原视频 / 课程直达** | [YouTube 第 42 课原视频](https://www.youtube.com/watch?v=M8lHe-8aX28&list=PLUFkSN0XLZ-m9B0DhHjkXd8foIMuZO1Gd&index=42) ｜ [OST2 官网课程主页](https://ost2.fyi/Arch1001) |
> | **时长 / 章节范围** | `1:17`（Boolean Logic 布尔逻辑模块 — `ForLoopNoRet.c` 精讲、反汇编与优化剖析篇） |
> | **前置知识** | 第 41 课（`INC`/`DEC` 指令与 `CF` 保留规则、`for` 循环双骨架、`main()` 隐式返回 0 与 `ForLoopNoRet.c` 静态预测）、第 40 课（`xor eax, eax` 惯用法）、第 27 课（x86-64 调用约定） |
> | **资料溯源与严谨度** | 基于本集原视频元数据与对应核心逆向技术原理编写，原样本逐帧细节与偏移请对照原视频；本文所有反汇编指令、机器码字节、GDB 寄存器/栈内存/`eflags` 快照，以及 `-O0`/`-O2`/`-Os`、非 `main` 漏写 `return` 与 `ms_abi` 对照实验均基于第 41 课等价教学代码在本地 Linux x86-64 GCC 13.3.0 + `objdump` 2.42 + GDB 15.0 实测采集，并同步解析 Windows x64 MSVC 差异。 |

---

## 本节学习目标

完成本课的逐行反汇编核对、GDB 动态单步追踪与多维度对照实验后，你应当能够做到：

1. **逐条读懂 `ForLoopNoRet.c` 在 `-O0` 下的完整 Intel 与 AT&T 反汇编**：精准映射 `for` 循环的初始化、入口 `jmp`、循环体、`printf` 变参调用、步进更新、边界改写（`i < 5` → `cmp ..., 0x4; jle`）以及隐式 `return 0` 的底层指令与机器码字节。
2. **用 GDB 动态验证循环边界翻转与“脏 `EAX` 覆盖”瞬间**：能够在条件跳转指令处精确读取 `RFLAGS`（`ZF/SF/OF`）核对 `jle` 决策逻辑，并亲眼观测最后一轮 `printf` 留下的 `EAX = 0x10`（16 字节）如何在 `leave; ret` 之前被编译器强行归零。
3. **打通 `-O0` / `-O2` / `-Os` 三档优化的底层演进逻辑**：看懂编译器如何把隐式 `return 0` 进化为 2 字节 **`xor eax, eax`**（呼应布尔逻辑模块主题），如何借寄存器提升与循环倒置（Loop Inversion）消除栈访问与入口 `jmp`，以及为何 `-O2` 选用 3 字节 `add ebx, 0x1` 而 `-Os` 选用 2 字节 **`inc ebx`** / **`dec ebx`**。
4. **一眼区分循环中的 Linux System V AMD64 与 Windows x64 调用约定**：通过实测对比 `loop_sysv` 与 `loop_win64`（`ms_abi`）反汇编，不仅能分辨传参寄存器（`EDI/ESI` vs `ECX/EDX`）与 32 字节 Shadow Space，更能掌握 **`RDI/RSI` 在 Windows x64 属于被调用者保存（Non-Volatile）而在 Linux 属于调用者保存（Volatile）** 的高频逆向特征。
5. **实证普通函数漏写 `return` 的危险汇编后果，掌握逆向定位循环的“三步法”**：通过对比 `bad_no_ret()` 在 `-O0` 与 `-O2` 下的反汇编差异，强化漏洞审计意识。

---

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **Loop Inversion** | 循环倒置优化 | `-O2`/`-Os` 消除入口 `jmp`，先用守卫检查（`test + jle`）或编译期证明跳过首检，将 `for` 变为紧凑 `do-while` |
| **Register Promotion** | 寄存器提升 | 优化器将高频读写的局部栈变量 `i`、`sum` 直接常驻通用寄存器（如 `EBX`、`EBP`），彻底消除栈内存读写 |
| **Callee-Saved (Non-Volatile)** | 被调用者保存寄存器 | 跨 `call` 指令调用后值必须保持不变的寄存器；跨函数调用存活的循环变量（如 `i`、`sum`）必被放入此类寄存器 |
| **Caller-Saved (Volatile)** | 调用者保存寄存器 | 被调用函数可随意覆写的寄存器（如 `RAX/RCX/RDX` 等）；若把循环变量放这里，一次 `call printf` 就会被破坏 |
| **Variadic Function ABI (`AL`)** | 变参函数向量计数约定 | Linux System V AMD64 规定：调用 `printf` 等变参函数前必须把所用 XMM 寄存器数写入 `AL`（无浮点则 `xor eax, eax`） |
| **Shadow Space (Home Space)** | 影子空间（32 字节） | Windows x64 ABI 强制要求调用者在 `call` 前预留 `sub rsp, 0x20` 的 32 字节栈槽，供被调用者溢出前 4 个寄存器参数 |
| **RIP-Relative Addressing** | 指令指针相对寻址 | x86-64 位置无关代码（PIE）加载字符串常量的标准形式，如 `lea rax, [rip+0xe8a]` 定位格式串地址 |
| **PLT (`printf@plt`)** | 过程链接表桩函数 | 动态链接可执行文件调用 `libc` 库函数的跳板入口，`call 1050 <printf@plt>` 经由 GOT 解析真实 `printf` 地址 |
| **Signed Relative Offset** | 有符号相对偏移 | 短跳转 `jle 1165` 的机器码 `7e d4` 中，`0xd4` 是 8 位补码 `-44`（即从下一条指令 `0x1191 - 44 = 0x1165`） |
| **Guard Check (`TEST + JCC`)** | 入口守卫检测 | 当循环上界 `limit` 在编译期未知时，循环倒置前先执行 `test edi, edi; jle exit` 拦截 `limit <= 0` 的零次执行情况 |
| **Dead Code Elimination (DCE)** | 死代码消除 | 当普通函数漏写 `return` 且无外部副作用时，`-O2` 利用 UB 规则将整个循环体彻底裁撤成单条 `ret` |
| **Epilogue (`LEAVE / RET`)** | 函数尾声 | 恢复调用者栈帧并返回的收尾序列；`leave` 等价于 `mov rsp, rbp; pop rbp`，随后 `ret` 弹出返回地址给 `RIP` |

---

## 一、`ForLoopNoRet.c` 完整 `-O0` 反汇编逐行拆解（Intel & AT&T 双语法）

回顾第 41 课准备好的等价可复现教学代码 `ForLoopNoRet.c`：

```c
// ForLoopNoRet.c — 等价可复现教学示例
#include <stdio.h>

int main(void) {
    int i;                                     // 栈槽 [rbp-0x4]
    int sum = 0;                               // 栈槽 [rbp-0x8]

    for (i = 0; i < 5; i++) {
        sum += i;
        printf("i = %d, sum = %d\n", i, sum);
    }
    /* 无显式 return 语句 */
}
```

对第 41 课编译好的未优化可执行文件 `forloop_o0` 执行反汇编：

```bash
objdump -d -M intel forloop_o0 | sed -n '/<main>:/,/^$/p'
```

### 1. Intel 语法完整反汇编（含真实机器码字节与逐行中文注释）

```asm
0000000000001149 <main>:
    ; === 函数序言：建立栈帧并开辟 16 字节局部空间（保证 call 前 RSP 16 字节对齐） ===
    1149:   f3 0f 1e fa             endbr64                                 ; Intel CET 间接分支保护
    114d:   55                      push   rbp                              ; 保存调用者帧指针（RSP -= 8）
    114e:   48 89 e5                mov    rbp, rsp                         ; 设置当前栈帧基址 RBP = RSP
    1151:   48 83 ec 10             sub    rsp, 0x10                        ; 开辟 16 字节栈槽（i 和 sum 各占 4B + 8B 对齐空槽）

    ; === 初始化：sum = 0; i = 0; ===
    1155:   c7 45 f8 00 00 00 00    mov    DWORD PTR [rbp-0x8], 0x0         ; sum = 0（位于 [rbp-0x8]）
    115c:   c7 45 fc 00 00 00 00    mov    DWORD PTR [rbp-0x4], 0x0         ; i   = 0（位于 [rbp-0x4]）

    ; === 骨架 A（底部判定型）核心特征：入口无条件跳转至底部条件块 ===
    1163:   eb 26                   jmp    118b <main+0x42>                 ; ★ 首次进入先跳过循环体，直奔 0x118b 做边界检测

    ; === 循环体（Body）：0x1165 ~ 0x1186 ===
    1165:   8b 45 fc                mov    eax, DWORD PTR [rbp-0x4]         ; EAX = i（因禁止 mem-to-mem，需借道 EAX）
    1168:   01 45 f8                add    DWORD PTR [rbp-0x8], eax         ; sum += i（原地 RMW 累加进栈槽 [rbp-0x8]）

    ; --- 按 Linux System V AMD64 调用约定准备 printf("i = %d, sum = %d\n", i, sum) 的 3 个参数 ---
    116b:   8b 55 f8                mov    edx, DWORD PTR [rbp-0x8]         ; 第 3 参 EDX = sum
    116e:   8b 45 fc                mov    eax, DWORD PTR [rbp-0x4]         ; 临时中转 EAX = i
    1171:   89 c6                   mov    esi, eax                         ; 第 2 参 ESI = i
    1173:   48 8d 05 8a 0e 00 00    lea    rax, [rip+0xe8a]                 ; 计算只读区格式串地址 0x2004（0x117a + 0xe8a）
    117a:   48 89 c7                mov    rdi, rax                         ; 第 1 参 RDI = "i = %d, sum = %d\n"
    117d:   b8 00 00 00 00          mov    eax, 0x0                         ; ★ 变参函数约定：AL = 0（未使用 XMM 浮点参数）
    1182:   e8 c9 fe ff ff          call   1050 <printf@plt>                ; 调用 printf（返回后 EAX 被改写为打印字符数！）

    ; === 步进区（Step）：i++ ===
    1187:   83 45 fc 01             add    DWORD PTR [rbp-0x4], 0x1         ; ★ i += 1（-O0 直接对栈槽执行 RMW 加 1）

    ; === 条件判定区（Cond）：i < 5 被编译器等价改写为 i <= 4 ===
    118b:   83 7d fc 04             cmp    DWORD PTR [rbp-0x4], 0x4         ; 计算 i - 4 并更新 RFLAGS（丢弃差值）
    118f:   7e d4                   jle    1165 <main+0x1c>                 ; ★ 回边 Back-Edge！若 i <= 4 则向后跳 -44B 回 0x1165

    ; === NoRet 隐式 return 0 与函数尾声 ===
    1191:   b8 00 00 00 00          mov    eax, 0x0                         ; ★ 源码没写 return！编译器强行将 EAX 清零覆盖 printf 脏值
    1196:   c9                      leave                                   ; mov rsp, rbp; pop rbp
    1197:   c3                      ret                                     ; 弹出返回地址返回给 __libc_start_main
```

对照一下你第 41 课的静态预测，几乎 **100% 命中**！其中还有两个极易在初学阶段被忽略、但在实战逆向中价值连城的细节：

1. **为什么源码写的是 `i < 5`，反汇编却是 `cmp DWORD PTR [rbp-0x4], 0x4` 配 `jle`？**
   - 对整数 `i` 而言，`i < 5` 与 `i <= 4` 在数学上严格等价。GCC 在未优化前端生成 RTL 时就习惯将“严格小于常量 `N`”标准化为“小于等于 `N-1`”。你在反汇编里看到 `cmp ..., 0x4; jle` 时，大脑里应该自动浮现两种等价还原：`i <= 4` 或 `i < 5`！
2. **机器码 `7e d4` 如何精确跳回 `0x1165`？**
   - `7e` 是 `jle rel8`（短条件跳转）的操作码；`d4` 是 8 位有符号补码，数值等于 `0xd4 - 0x100 = -44`（`-0x2c`）。
   - 执行 `jle` 时，`RIP` 已经指向**下一条指令** `0x1191`：`0x1191 + (-0x2c) = 0x1165`！凡是看到 `rel8` 最高位为 `1`（即 `0x80`–`0xff` 的负数偏移），不用算也知道这是一条**往低地址跳的循环回边**！

### 2. AT&T 语法核心片段速查对照

若你在 GDB 默认设置或未加 `-M intel` 的 `objdump` 中查看同一个二进制，最关键的循环与返回指令写法差异如下：

```asm
; AT&T 语法（注意：操作数顺序为 源, 目标；立即数带 $；寄存器带 %；后缀 l 表示 32 位）
    1155:   movl   $0x0, -0x8(%rbp)         ; Intel: mov DWORD PTR [rbp-0x8], 0x0
    115c:   movl   $0x0, -0x4(%rbp)         ; Intel: mov DWORD PTR [rbp-0x4], 0x0
    1163:   jmp    118b <main+0x42>
    1165:   mov    -0x4(%rbp), %eax         ; Intel: mov eax, DWORD PTR [rbp-0x4]
    1168:   add    %eax, -0x8(%rbp)         ; Intel: add DWORD PTR [rbp-0x8], eax
    ...
    1187:   addl   $0x1, -0x4(%rbp)         ; Intel: add DWORD PTR [rbp-0x4], 0x1
    118b:   cmpl   $0x4, -0x4(%rbp)         ; ★ AT&T 极易看反！实际计算仍是 [rbp-0x4] - 4（右减左）
    118f:   jle    1165 <main+0x1c>
    1191:   mov    $0x0, %eax               ; Intel: mov eax, 0x0
```

> [!WARNING]
> **常见坑点与避坑指南：AT&T 语法下 `cmpl $0x4, -0x4(%rbp)` 的相减方向！**
> Intel 语法的 `cmp dst, src` 计算的是 **`dst - src`**（左减右，即 `i - 4`）；而 AT&T 语法把两个操作数顺序反过来了，写作 `cmpl $0x4, -0x4(%rbp)`，但它计算的**依然是第二操作数减第一操作数**（右减左，即 `i - 4`），**绝不是 `4 - i`**！读错方向会把 `jle`（`<=`）彻底误判成 `>=`。强烈建议在 GDB 中第一时间执行 `set disassembly-flavor intel` 统一使用 Intel 语法。

### 3. `forloop_o0` 控制流图（Mermaid）

```mermaid
flowchart TD
    P["0x1149 序言与初始化: sum=0, i=0"] --> J["0x1163 jmp 0x118b (跳过首次循环体)"]
    J --> C["0x118b 条件块: cmp DWORD [rbp-0x4], 0x4"]
    C -- "0x118f jle 0x1165 (i <= 4, 回边 Back-Edge)" --> B["0x1165 循环体: sum += i 并 call printf"]
    B --> S["0x1187 步进块: add DWORD [rbp-0x4], 0x1 (i++)"]
    S --> C
    C -- "条件不成立 (i == 5, 顺序落出)" --> R["0x1191 隐式 return 0: mov eax, 0x0"]
    R --> E["0x1196 leave 与 ret 正常退出"]
```

---

## 二、GDB 动态调试实证：逐轮监控栈帧、`RFLAGS` 与循环退出瞬间

光看静态汇编还不够过瘾，我们在本地用 GDB 在 **条件跳转指令 `jle`（`main+0x46`）** 和 **隐式归零指令 `mov eax, 0x0`（`main+0x48`）** 处各埋一个断点，亲眼见证 `i=0`、`i=4`、`i=5` 三个关键边界点的内存、寄存器与 `eflags` 实时快照！

### 1. 可复现 GDB 调试命令序列

```bash
gdb -q ./forloop_o0
```

在 GDB 交互提示符下依次输入（开启 PIE 后加载基址在 GDB 中默认固定为 `0x555555554000`，因此 `main` 位于 `0x555555555149`）：

```gdb
(gdb) set disassembly-flavor intel
(gdb) b *main
(gdb) run
(gdb) b *(&main+0x46)     # 断在 0x55555555518f: jle 1165（刚执行完 cmp i, 4）
(gdb) b *(&main+0x48)     # 断在 0x555555555191: mov eax, 0x0（刚退出循环）
(gdb) c                   # 第 1 次停在 jle（i = 0）
(gdb) printf "sum=%d, i=%d, eax=0x%x\n", *(int*)($rbp-8), *(int*)($rbp-4), $eax
(gdb) info reg eflags
```

### 2. 本地实测 GDB 输出节选（三处黄金边界 + 退出瞬间）

```text
Breakpoint 2, 0x000055555555518f in main () at ForLoopNoRet.c:7
[1] i=0 (刚执行完 cmp 0, 4，停在 jle 0x55555555518f):
    sum=0, i=0, eax=0x55555149
eflags         0x297               [ CF PF AF SF IF ]
i = 0, sum = 0
...（中间略去 i=1, 2, 3 三轮输出）...

Breakpoint 2, 0x000055555555518f in main () at ForLoopNoRet.c:7
[5] i=4 (刚执行完 cmp 4, 4，停在 jle 0x55555555518f):
    sum=6, i=4, eax=0xf (上一轮 printf("i = 3, sum = 6\n") 返回的 15 字节！)
eflags         0x246               [ PF ZF IF ]
i = 4, sum = 10

Breakpoint 2, 0x000055555555518f in main () at ForLoopNoRet.c:7
[6] i=5 (刚执行完 cmp 5, 4，停在 jle 0x55555555518f):
    sum=10, i=5, eax=0x10 (最后一轮 printf("i = 4, sum = 10\n") 返回的 16 字节！)
eflags         0x202               [ IF ]

Breakpoint 3, 0x0000555555555191 in main () at ForLoopNoRet.c:7
[EXIT-1] 刚落出循环，停在 mov eax, 0x0 (0x555555555191):
eax            0x10                16
rbp            0x7fffffffd180      0x7fffffffd180
rsp            0x7fffffffd170      0x7fffffffd170
rip            0x555555555191      0x555555555191 <main+72>

(gdb) si
[EXIT-2] 执行完 mov eax, 0x0，停在 leave (0x555555555196):
eax            0x0                 0
rip            0x555555555196      0x555555555196 <main+77>
```

### 3. 逐帧解码：`jle` 判定公式与栈帧 ASCII 演化图

回顾有符号小于等于跳转指令 **`jle`** 的硬件判定公式：**`(ZF == 1) || (SF != OF)`**。把 GDB 抓到的三组真实 `eflags` 代入验算，严丝合缝：

| 检查点 | `cmp i, 4` 算术差值 | GDB 实测 `eflags` | `ZF` / `SF` / `OF` | `jle` 条件 `(ZF==1)\|\|(SF!=OF)` | 控制流去向 |
| :--- | :--- | :--- | :---: | :---: | :--- |
| `[1]` `i=0` | `0 - 4 = -4` (`0xfffffffc`) | `0x297 [CF PF AF SF IF]` | `0 / 1 / 0` | `0 \|\| (1 != 0)` → **真** | 跳回 `0x1165` 进入第 1 轮 |
| `[5]` `i=4` | `4 - 4 = 0` (`0x00000000`) | `0x246 [PF ZF IF]` | `1 / 0 / 0` | `1 \|\| (0 != 0)` → **真** | 跳回 `0x1165` 进入最后 1 轮 |
| `[6]` `i=5` | `5 - 4 = +1` (`0x00000001`) | `0x202 [IF]` | `0 / 0 / 0` | `0 \|\| (0 != 0)` → **假** | **顺序落出**至 `0x1191` 结束循环！ |

下面用对齐的 ASCII 栈帧与寄存器图，定格 `[EXIT-1]` 到 `[EXIT-2]` 这一决定程序退出码的瞬间：

```text
高地址
  +-----------------------------------+-----------------------+
  |  调用者返回地址 (Return Address)   | [rbp + 0x08] (8 B)    |
  +-----------------------------------+-----------------------+
  |  保存的旧 RBP (Saved RBP)         | [rbp + 0x00] (8 B)    | <-- RBP = 0x7fffffffd180
  +-----------------------------------+-----------------------+
  |  i   = 0x00000005  (十进制 5)     | [rbp - 0x04] (4 B)    |
  +-----------------------------------+-----------------------+
  |  sum = 0x0000000a  (十进制 10)    | [rbp - 0x08] (4 B)    |
  +-----------------------------------+-----------------------+
  |  8 字节栈对齐填充空槽 (未使用)      | [rbp - 0x10..-0x09]   | <-- RSP = 0x7fffffffd170
  +-----------------------------------+-----------------------+
低地址

  执行 0x1191 (mov eax, 0x0) 之前:  RAX = 0x00000000_00000010 (16, 最后一次 printf 返回值!)
                                          │
                                          ▼  执行隐式 return 0 清零指令
  执行 0x1191 (mov eax, 0x0) 之后:  RAX = 0x00000000_00000000 (0, 进程退出码 $? = 0!)
```

看到这里你一定恍然大悟：**如果没有 C99/C11 强制编译器在 `main()` 末尾补上的这条清零指令，程序退出码就会被 `printf` 返回的 `16` 污染！**

---

## 三、`-O0` vs `-O2` vs `-Os` 终极对照：揭晓 `xor eax, eax`、`inc` 与 `dec` 现身时刻

细心的读者在刚才的 `-O0` 反汇编里可能会纳闷：“说好的 **`xor eax, eax`** 和 **`inc`/`dec`** 呢？怎么 `-O0` 里全都是 `mov eax, 0x0` 和 `add DWORD PTR [rbp-0x4], 0x1`？”

答案就在**编译器的代码生成策略与优化等级**里！在 OST2 原视频使用的 MSVC x64（以及开启优化的 GCC/Clang）下，只要把优化开关拉到 **`-O2`**（速度优先）和 **`-Os`**（体积优先），刚才预测的主角们就会全部闪亮登场！

### 1. 实测 `-O2` 反汇编（`forloop_o2`）：三大 `xor` 清零 + 循环倒置 + 寄存器提升

```asm
0000000000001060 <main>:
    1060:   f3 0f 1e fa             endbr64
    1064:   41 54                   push   r12                          ; 保存被调用者保存寄存器 R12（放格式串地址）
    1066:   4c 8d 25 97 0f 00 00    lea    r12, [rip+0xf97]             ; 循环外只算 1 次格式串指针！(循环不变代码外提)
    106d:   55                      push   rbp                          ; 保存 RBP（不作帧指针，直接当普通寄存器存 sum！）
    106e:   31 ed                   xor    ebp, ebp                     ; ★ 2B 布尔异或清零：sum = 0
    1070:   53                      push   rbx                          ; 保存 RBX（跨 printf 存放循环计数器 i！）
    1071:   31 db                   xor    ebx, ebx                     ; ★ 2B 布尔异或清零：i = 0（栈上 0 字节局部变量！）
    1073:   0f 1f 44 00 00          nop    DWORD PTR [rax+rax*1+0x0]    ; 5B 多字节 NOP，把循环入口对齐到 8B 边界 0x1078（因距下一 16B 边界 0x1080 需 13B 超过 GCC 默认 max-skip，回退对齐至 8B 边界）

    ; === 倒置后的紧凑循环体（0x1078 ~ 0x108e）：入口 jmp 被彻底消灭！ ===
    1078:   01 dd                   add    ebp, ebx                     ; sum += i（纯寄存器运算！）
    107a:   89 de                   mov    esi, ebx                     ; 第 2 参 ESI = i
    107c:   4c 89 e7                mov    rdi, r12                     ; 第 1 参 RDI = 格式串指针
    107f:   31 c0                   xor    eax, eax                     ; ★ 2B 布尔异或清零：变参 printf 无 XMM 参数 (AL=0)
    1081:   89 ea                   mov    edx, ebp                     ; 第 3 参 EDX = sum
    1083:   83 c3 01                add    ebx, 0x1                     ; ★ 3B add ebx, 1（-O2 避开 Partial Flag Stall！）
    1086:   e8 c5 ff ff ff          call   1050 <printf@plt>            ; 调用 printf（不破坏 R12/RBP/RBX！）
    108b:   83 fb 05                cmp    ebx, 0x5                     ; 判定是否达到终止上界 5
    108e:   75 e8                   jne    1078 <main+0x18>             ; ★ 只需判断是否 != 5 即可回跳！

    ; === 函数尾声与 NoRet 隐式 return 0 ===
    1090:   5b                      pop    rbx                          ; 恢复 RBX
    1091:   31 c0                   xor    eax, eax                     ; ★ 终极彩蛋：NoRet 隐式 return 0 变为 2B xor eax, eax！
    1093:   5d                      pop    rbp                          ; 恢复 RBP
    1094:   41 5c                   pop    r12                          ; 恢复 R12
    1096:   c3                      ret                                 ; 3 个 push（24B）+ 返回地址（8B）= 32B，完美满足 16B 对齐！
```

### 2. 实测 `-Os` 反汇编（`forloop_os`）：2 字节 **`inc ebx`** 正式登场！

现在看开启代码体积优化 `-Os` 后的 `main`：

```asm
0000000000001060 <main>:
    1060:   f3 0f 1e fa             endbr64
    1064:   41 54                   push   r12
    1066:   4c 8d 25 97 0f 00 00    lea    r12, [rip+0xf97]
    106d:   55                      push   rbp
    106e:   31 ed                   xor    ebp, ebp                     ; sum = 0
    1070:   53                      push   rbx
    1071:   31 db                   xor    ebx, ebx                     ; i = 0（注意：-Os 去掉了 5B 对齐 NOP！）
    1073:   01 dd                   add    ebp, ebx                     ; sum += i
    1075:   89 de                   mov    esi, ebx                     ; 第 2 参 ESI = i
    1077:   4c 89 e7                mov    rdi, r12                     ; 第 1 参 RDI = fmt
    107a:   31 c0                   xor    eax, eax                     ; 变参 AL = 0
    107c:   89 ea                   mov    edx, ebp                     ; 第 3 参 EDX = sum
    107e:   ff c3                   inc    ebx                          ; ★★★ 2 字节 ff c3：INC EBX！（比 add 省 1 字节！）
    1080:   e8 cb ff ff ff          call   1050 <printf@plt>
    1085:   83 fb 05                cmp    ebx, 0x5
    1088:   75 e9                   jne    1073 <main+0x13>
    108a:   5b                      pop    rbx
    108b:   31 c0                   xor    eax, eax                     ; ★★★ 2 字节 31 c0：隐式 return 0！
    108d:   5d                      pop    rbp
    108e:   41 5c                   pop    r12
    1090:   c3                      ret
```

顺便把第 41 课介绍的另一半主角 **`dec`** 也用真实倒计数循环代码（`for (int i = n; i > 0; i--) printf("T-%d\n", i);`）在 `-Os` 下编译出来一饱眼福：

```asm
0000000000001169 <countdown>:
    1169:   f3 0f 1e fa             endbr64
    116d:   55                      push   rbp
    116e:   48 8d 2d 8f 0e 00 00    lea    rbp, [rip+0xe8f]             ; RBP = "T-%d\n"
    1175:   53                      push   rbx
    1176:   89 fb                   mov    ebx, edi                     ; EBX = n（跨 printf 保存倒计数器）
    1178:   52                      push   rdx                          ; ★ 体积巧技：用 1B push rdx 代替 4B sub rsp, 0x8 对齐栈！
    1179:   85 db                   test   ebx, ebx                     ; ★ 非破坏性按位与：检测 n 的符号与是否为 0
    117b:   7e 10                   jle    118d <countdown+0x24>        ; 若 i <= 0 则跳出（顶部判定骨架 B）
    117d:   89 de                   mov    esi, ebx                     ; 第 2 参 ESI = i
    117f:   48 89 ef                mov    rdi, rbp                     ; 第 1 参 RDI = "T-%d\n"
    1182:   31 c0                   xor    eax, eax                     ; 变参 AL = 0
    1184:   ff cb                   dec    ebx                          ; ★★★ 2 字节 ff cb：DEC EBX（i--）！
    1186:   e8 c5 fe ff ff          call   1050 <printf@plt>
    118b:   eb ec                   jmp    1179 <countdown+0x10>        ; 无条件回边跳回顶部 test ebx, ebx
    118d:   58                      pop    rax                          ; 与 1178 的 push rdx 配对回收 8 字节对齐槽
    118e:   5b                      pop    rbx
    118f:   5d                      pop    rbp
    1190:   c3                      ret
```

### 3. 三档优化横评总表

| 观察维度 | GCC `-O0`（调试未优化） | GCC `-O2`（速度优化） | GCC `-Os`（体积优化） |
| :--- | :--- | :--- | :--- |
| **`i` 与 `sum` 存放位置** | 栈帧 `[rbp-0x4]` / `[rbp-0x8]` | 被调用者保存寄存器 `EBX` / `EBP` | 被调用者保存寄存器 `EBX` / `EBP` |
| **循环骨架形态** | 骨架 A：入口 `jmp` 到底部检测 | Loop Inversion：无入口 `jmp` | Loop Inversion：无入口 `jmp` |
| **步进 `i++` 指令** | `add DWORD PTR [rbp-0x4], 0x1` (4B) | `add ebx, 0x1` (3B，避 Stall) | **`inc ebx`** (2B `ff c3`) |
| **终止条件指令** | `cmp [rbp-0x4], 0x4` + `jle` | `cmp ebx, 0x5` + `jne` | `cmp ebx, 0x5` + `jne` |
| **隐式 `return 0` 指令** | `mov eax, 0x0` (5B `b8 00 00 00 00`) | **`xor eax, eax`** (2B `31 c0`) | **`xor eax, eax`** (2B `31 c0`) |
| **`main` 函数总字节数** | `79` 字节（`0x1149..0x1197`） | `55` 字节（含 5B 循环对齐 NOP） | **`49` 字节**（极致精简！） |

> [!TIP]
> **逆向视角衔接（看懂 `-O2` 里的“指令重排”：为何 `add ebx, 1` 跑到了 `call printf` 之前？）**：
> 盯紧 `forloop_o2` 的 `0x107a`~`0x1086`：先用 `mov esi, ebx` 把**旧 `i`** 拷贝进参数寄存器 `ESI`，然后不等调用 `printf`，在 `0x1083` 就提前把 `ebx` 加了 1！初学者常会以为源码把 `i++` 写在了 `printf` 前面。其实只要不改变 `ESI` 传出去的旧值，提前执行 `add ebx, 1` 就能利用现代 CPU 的指令级并行度（ILP），同时让 `call printf` 返回后立刻就能 `cmp ebx, 5; jne`，无缝衔接！在逆向读优化汇编时，**绝不要假设指令顺序严格等于源码行号顺序，要盯紧数据流依赖（谁在何时被复制给了参数寄存器）**。

---

## 四、双平台调用约定实战对照：Linux System V AMD64 vs Windows x64 循环

OST2 Architecture 1001 强调双平台通吃。当循环体内部需要调用另一个带参函数（如 `report(i, sum)`）时，**Linux System V AMD64** 与 **Windows x64** 不仅传参寄存器不同、Shadow Space 不同，连**编译器挑哪些寄存器来存循环变量**都会发生惊人反转！

我们用同一份 C 源码，在 GCC 13 下借助 `__attribute__((ms_abi))` 编译出两个完全等价的循环函数 `loop_sysv(int limit)` 与 `loop_win64(int limit)` 进行 `-O2` 实测对照：

```c
// 仅展示核心对比逻辑（两函数源码结构完全一致，仅 ABI 不同）
void loop_sysv(int limit) {
    int sum = 0;
    for (int i = 0; i < limit; i++) {
        sum += i;
        report_sysv(i, sum);
    }
}

__attribute__((ms_abi))
void loop_win64(int limit) {
    int sum = 0;
    for (int i = 0; i < limit; i++) {
        sum += i;
        report_win64(i, sum);
    }
}
```

### 1. 左 Linux System V vs 右 Windows x64 实测反汇编对照

**Linux System V AMD64 (`loop_sysv`)：**

```asm
00000000000012c0 <loop_sysv>:
    12c0:   endbr64
    12c4:   test   edi, edi                 ; ★ 第 1 参 limit 在 EDI！守卫检测 limit <= 0
    12c6:   jle    12f0 <loop_sysv+0x30>    ; 若 limit <= 0，零次循环直接跳到 ret！
    12c8:   push   r12                      ; SysV 下 RDI/RSI 易失，只能改用 R12/RBP/RBX 存循环变量
    12ca:   mov    r12d, edi                ; R12D = limit
    12cd:   push   rbp
    12ce:   xor    ebp, ebp                 ; EBP = sum = 0
    12d0:   push   rbx
    12d1:   xor    ebx, ebx                 ; EBX = i = 0（★ 无需 sub rsp, 0x20！）
    12d3:   nop    DWORD PTR [rax+rax*1+0x0]
    12d8:   add    ebp, ebx                 ; sum += i
    12da:   mov    edi, ebx                 ; ★ 第 1 参 EDI = i
    12dc:   add    ebx, 0x1                 ; i++
    12df:   mov    esi, ebp                 ; ★ 第 2 参 ESI = sum
    12e1:   call   11b0 <report_sysv>       ; 调用辅助函数（无 Shadow Space）
    12e6:   cmp    r12d, ebx                ; 比较 limit 与 i
    12e9:   jne    12d8 <loop_sysv+0x18>    ; 回边
    12eb:   pop    rbx
    12ec:   pop    rbp
    12ed:   pop    r12
    12ef:   ret
    12f0:   ret
```

**Windows x64 ABI (`loop_win64`)：**

```asm
0000000000001280 <loop_win64>:
    1280:   endbr64
    1284:   test   ecx, ecx                 ; ★ 第 1 参 limit 在 ECX！守卫检测 limit <= 0
    1286:   jle    12b8 <loop_win64+0x38>   ; 若 limit <= 0 直接返回
    1288:   push   rdi                      ; ★ Windows x64 下 RDI/RSI 是被调用者保存（非易失）！
    1289:   mov    edi, ecx                 ; 直接把 limit 存入 EDI！
    128b:   push   rsi
    128c:   xor    esi, esi                 ; 直接把 sum 存入 ESI = 0！
    128e:   push   rbx
    128f:   xor    ebx, ebx                 ; EBX = i = 0
    1291:   sub    rsp, 0x20                ; ★★★ Windows x64 强制预留 32 字节 Shadow Space！
    1295:   nop    DWORD PTR [rax]
    1298:   add    esi, ebx                 ; sum += i
    129a:   mov    ecx, ebx                 ; ★ 第 1 参 ECX = i
    129c:   add    ebx, 0x1                 ; i++
    129f:   mov    edx, esi                 ; ★ 第 2 参 EDX = sum
    12a1:   call   11d0 <report_win64>      ; 调用辅助函数（使用上方 0x20 Shadow Space）
    12a6:   cmp    edi, ebx                 ; 比较 limit 与 i
    12a8:   jne    1298 <loop_win64+0x18>   ; 回边
    12aa:   add    rsp, 0x20                ; ★ 回收 32 字节 Shadow Space
    12ae:   pop    rbx
    12af:   pop    rsi
    12b0:   pop    rdi
    12b1:   ret
    12b8:   ret
```

### 2. 一张表吃透双平台循环反汇编指纹

| 逆向识别特征 | Linux System V AMD64（ELF） | Windows x64（PE / MSVC） |
| :--- | :--- | :--- |
| **前 4 个整型参数寄存器** | `RDI, RSI, RDX, RCX`（第 5/6 参 `R8, R9`） | `RCX, RDX, R8, R9`（第 5 参起走栈） |
| **调用前 `sub rsp, 0x20`** | **不需要**（仅维护 16 字节对齐） | **强制必需**（32 字节 Shadow Space） |
| **`RDI` / `RSI` 的身份** | **易失（Caller-Saved）**，常作传参，不能跨 `call` 存循环变量 | **非易失（Callee-Saved）**，频繁被 `push rdi; push rsi` 拿来长期存 `i`/`limit`/`sum`！ |
| **变参函数 `printf` 调用** | 必须用 `xor eax, eax` / `mov eax, 0` 告知 `AL` 向量参数个数 | **无需**给 `AL` 赋值 |
| **动态边界入口守卫** | `test edi, edi; jle exit` | `test ecx, ecx; jle exit` |

---

## 五、实战延伸：实证非 `main` 漏写 `return`（NoRet 漏洞）与循环逆向三步法

### 1. 实测对比：普通函数 `bad_no_ret(int n)` 漏写 `return` 的惨烈下场

为了和 `ForLoopNoRet.c` 中合法的 `main()` 形成鲜明对照，我们编译如下故意漏写 `return` 的普通函数：

```c
__attribute__((noinline))
int bad_no_ret(int n) {
    int sum = 0;
    for (int i = 0; i < n; i++) {
        sum += i;
    }
    /* 故意遗漏 return sum; —— 编译器报 -Wreturn-type 警告但仍成功生成可执行文件！ */
}
```

看看 GCC 13 在 **`-O0`** 和 **`-O2`** 下分别生成了怎样的反汇编：

```asm
; === bad_no_ret (-O0)：末尾没有清零 EAX！把 cmp 残留的 i=5 泄露成了返回值！ ===
0000000000001149 <bad_no_ret>:
    1149:   endbr64
    114d:   push   rbp
    114e:   mov    rbp, rsp
    1151:   sub    rsp, 0x18
    1155:   mov    DWORD PTR [rbp-0x14], edi    ; 参数 n = 5
    1158:   mov    DWORD PTR [rbp-0x4], 0x0     ; sum = 0
    115f:   mov    DWORD PTR [rbp-0x8], 0x0     ; i   = 0
    1166:   jmp    1172 <bad_no_ret+0x29>
    1168:   mov    eax, DWORD PTR [rbp-0x8]
    116b:   add    DWORD PTR [rbp-0x4], eax     ; sum += i
    116e:   add    DWORD PTR [rbp-0x8], 0x1     ; i++
    1172:   mov    eax, DWORD PTR [rbp-0x8]     ; ★ 退出循环前把 i=5 装进了 EAX！
    1175:   cmp    eax, DWORD PTR [rbp-0x14]    ; cmp 5, 5 -> 退出循环
    1178:   jl     1168 <bad_no_ret+0x1f>
    117a:   nop                                 ; ★ 无 mov eax, 0！EAX 仍残留着 5！
    117b:   leave
    117c:   ret                                 ; 实测调用 bad_no_ret(5) 竟返回了 5（而非 10 或 0）！

; === bad_no_ret (-O2)：优化器利用 UB 把整个循环体直接蒸发！ ===
00000000000011a0 <bad_no_ret>:
    11a0:   endbr64
    11a4:   c3                      ret         ; ★★★ 整个函数只剩两条指令，返回调用者残留的随机垃圾！
```

这个实测结果极具震撼力：同样的“无 `return`”，写在 `main()` 里会规规矩矩生成 `xor eax, eax` 安全返回 `0`；写在普通函数 `bad_no_ret()` 里，`-O0` 悄悄泄露了循环计数器终值 `5`，`-O2` 更是直接把整段循环体化为乌有！

### 2. 逆向工程师识别 `for` 循环的“三步定位心法”

今后在 IDA Pro / Ghidra / x64dbg / GDB 中分析任何陌生恶意样本或 CTF 逆向题，只要怀疑存在循环，按以下三步走就能迅速还原出原始 C 循环头：

1. **第一步：先找回边（Back-Edge）定边界**
   - 寻找目标地址低于当前地址的 `jcc`（如 `jne`/`jle`/`jl`/`jb`）或无条件 `jmp`。回边跳转目标就是**循环体起点**，回边指令所在处就是**循环尾部**。
2. **第二步：锁定感应变量（Induction Variable）与步长**
   - 在回边之前向上倒推 1–5 条指令，找到被 `inc`/`dec`/`add reg, k`/`sub reg, k` 修改、且紧接着被 `cmp`/`test` 拿去比较的那个寄存器或栈槽——它就是循环计数器 `i`！再往循环入口上方找对该寄存器/栈槽的首次赋值（如 `xor ebx, ebx` 或 `mov [rbp-0x4], 0`），就拿到了初始化表达式。
3. **第三步：用条件跳转助记符反推“有符号 vs 无符号”类型**
   - 看到 **`jl`/`jle`/`jg`/`jge`** → 感应变量是**有符号整型**（`int`/`long`）；
   - 看到 **`jb`/`jbe`/`ja`/`jae`** → 感应变量是**无符号整型**（`unsigned int`/`size_t`）；
   - 看到 **`jne`/`je`**（常见于 `-O2` 优化后的 `cmp ebx, 5; jne`）→ 需结合入口守卫指令（例如 `test edi, edi; jle` 暴露了有符号 `int limit`，而 `test edi, edi; je` 则指向无符号 `size_t`）综合判断！

> [!TIP]
> **逆向视角衔接（从 `ForLoopNoRet.c` 迈向第 43 课 `BitmaskExample.c`）**：
> 到本课为止，你已经不仅掌握了 `AND/OR/XOR/NOT` 与 `INC/DEC`，还在真实反汇编里亲眼见到了 **`test reg, reg`**（非破坏性 `AND`）充当循环入口守卫、`xor reg, reg` 充当变量清零与 `main` 隐式返回。下一课（第 43–44 课 `BitmaskExample.c`）将把布尔逻辑彻底拉进实战最核心的应用场景——**用位掩码（Bitmask）与 `AND`/`OR`/`TEST` 精准提取和操控单个比特标志位**！

---

## 课后动手小练习

### 练习 1：从优化反汇编完整还原 C 源码与目标平台

下面是一段在开启 `-O2` 的未知二进制中截取的完整函数反汇编（Intel 语法）：

```asm
mystery_loop:
    test   ecx, ecx
    jle    .L_ret_zero
    xor    eax, eax
    xor    edx, edx
.L_body:
    add    eax, edx
    inc    edx
    cmp    edx, ecx
    jne    .L_body
    ret
.L_ret_zero:
    xor    eax, eax
    ret
```

请回答以下 4 个问题：
1. 该二进制大概率是为 **Windows x64** 还是 **Linux System V AMD64** 编译的？判断依据是什么？
2. 为什么函数体全程既没有 `push rbx`/`push rdi`，也没有 `sub rsp, 0x20`？
3. 还原该函数的等价 C 语言源码（含精确参数类型、返回值类型及循环逻辑）。
4. 若调用 `mystery_loop(6)` 和 `mystery_loop(-3)`，返回值 `EAX` 分别是多少？

<details><summary>点击查看参考答案与解析</summary>

1. **目标平台判断**：
   - **Windows x64**！判断依据：函数入口直接用 **`ECX`** 作为第 1 个整型参数（`test ecx, ecx`），且未触碰 `EDI`；Linux System V AMD64 的第 1 参寄存器应当是 `EDI`。

2. **为何没有 `push` 任何非易失寄存器，也没有 `sub rsp, 0x20`？**
   - 这是一个 **叶函数（Leaf Function）**——函数内部没有调用任何其他子函数（没有任何 `call` 指令）！
   - 因为不需要调用子函数，所以不需要为被调用者准备 32 字节 Shadow Space（`sub rsp, 0x20`），也无需把局部变量存入非易失寄存器；全程只用到三个易失（Caller-Saved）寄存器 `ECX`（`n`）、`EAX`（`sum`）、`EDX`（`i`），因此零栈帧开销即可直接 `ret`！

3. **还原等价 C 语言源码**：
   - 注意入口守卫用的是有符号跳转 **`jle`**（`n <= 0` 返回 `0`），说明参数 `n` 是**有符号 `int`**；`eax` 初始清零累加 `edx`（从 `0` 递增到 `n - 1`）：
   ```c
   int mystery_loop(int n) {
       int sum = 0;
       for (int i = 0; i < n; i++) {
           sum += i;
       }
       return sum;
   }
   ```

4. **计算返回值**：
   - `mystery_loop(6)`：`0 + 1 + 2 + 3 + 4 + 5 = 15`（`EAX = 0x0f`）。
   - `mystery_loop(-3)`：`test ecx, ecx` 得 `SF=1, OF=0, ZF=0`，`jle .L_ret_zero` 跳转生效，`xor eax, eax` 返回 **`0`**。

</details>

---

### 练习 2：为什么把倒计数循环改成无符号跳转 `jae` 会导致无限死循环？

回头看本课 `forloop_o0` 的倒数第 4 行：

```asm
    1187:   add    DWORD PTR [rbp-0x4], 0x1
    118b:   cmp    DWORD PTR [rbp-0x4], 0x4
    118f:   jle    1165 <main+0x1c>
```

现在假设我们把原循环改成倒计数：`for (int i = 4; i >= 0; i--)`，且编译器在 `0x118b` 生成了：

```asm
    sub    DWORD PTR [rbp-0x4], 0x1     ; i--
    cmp    DWORD PTR [rbp-0x4], 0x0     ; 比较 i 与 0
    jge    .L_body                      ; 有符号 >= 0 继续循环
```

如果某位逆向新手不小心把源码里的 `int i = 4` 改成了 **`unsigned int i = 4`**（此时编译器会把 `jge` 换成无符号跳转 **`jae`** 或直接优化掉退出分支），会发生什么现象？请从二进制补码与标志位 `CF` 的角度解释原因！

<details><summary>点击查看参考答案与解析</summary>

1. **直接后果**：**程序陷入无限死循环（Infinite Loop）！**
2. **底层二进制与标志位原理解析**：
   - 当 `i` 从 `4 -> 3 -> 2 -> 1 -> 0` 执行完 `i = 0` 那一轮后，执行 `sub DWORD PTR [rbp-0x4], 0x1`（或 `dec`），`0x00000000 - 1` 发生无符号下溢回绕，变成了 **`0xffffffff`**（无符号十进制 **`4,294,967,295`**）！
   - 接着执行 `cmp 0xffffffff, 0x0`：计算 `0xffffffff - 0 = 0xffffffff`，**没有产生无符号借位，因此 `CF = 0`**！
   - 无符号大于等于跳转 **`jae`**（Jump if Above or Equal）的硬件条件恰恰是 **`CF == 0`**——任何 32 位无符号数与 `0` 相比都永远满足 `>= 0`（`CF` 恒为 `0`）！
   - 因此 `jae` 永远成立，循环永不终止（在 `-O2` 下编译器甚至会直接把 `cmp + jae` 优化成一条无条件死循环 `jmp .L_body`）。这也是 C 语言逆向审计中极著名的 **Unsigned Underflow（无符号整数下溢）** 经典 Bug！

</details>

---

### 练习 3：手算验证短跳转回边的机器码字节

在 `forloop_o2` 的反汇编中，循环末尾的两条指令及其地址与机器码如下：

```asm
    108b:   83 fb 05                cmp    ebx, 0x5
    108e:   75 e8                   jne    1078 <main+0x18>
    1090:   5b                      pop    rbx
```

请手算验证：为什么 `jne` 指令的操作数字节是 **`0xe8`**，它如何精确算出目标地址 **`0x1078`**？（提示：先算下一条指令地址，再用目标地址减去下一条指令地址，并转为 8 位二进制补码！）

<details><summary>点击查看参考答案与解析</summary>

1. **确认基准地址（执行 `jne` 时的 `RIP`）**：
   - `jne 1078` 位于 `0x108e`，指令长度为 `2` 字节（`75 e8`），因此执行该跳转时 `RIP` 指向紧随其后的下一条指令 **`0x1090`**（`pop rbx`）。
2. **计算有符号相对偏移 `rel8`**：
   - `rel8 = Target - Next_RIP = 0x1078 - 0x1090 = -0x18`（十进制 **`-24`** 字节）。
3. **将 `-24` 转换为 8 位补码十六进制**：
   - `256 - 24 = 232` → `232 = 14 × 16 + 8` → **`0xe8`**！（或者按位取反加 1：`0x18 = 0001_1000` → 取反 `1110_0111` → 加 1 得 `1110_1000 = 0xe8`。）
4. **验证机器码**：`75`（`jne rel8` 操作码）+ `e8`（`-24` 补码）= **`75 e8`**，精确命中循环入口 `0x1078`！在手工 Binary Patching 修改跳转目标时，这个公式 `rel8 = Target - Next_RIP` 是必备基本功。

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[ForLoopNoRet.c 导学、INC/DEC 指令与 for 循环汇编范式](./41-boolean-logic-forloopnoret-c-intro-architecture-1001-x86-6.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[位掩码原理与 TEST 指令导学](./43-boolean-logic-bitmaskexample-c-intro-architecture-1001-x86.md)

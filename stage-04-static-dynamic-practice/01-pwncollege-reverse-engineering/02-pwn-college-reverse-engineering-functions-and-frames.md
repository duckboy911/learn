# 函数调用约定与栈帧结构深度剖析（pwn.college - Reverse Engineering - Functions and Frames）

> 📍 **当前位置**：[首页](../../README.md) › [🧭 通关向导](../../LEARNING-PATH.md) › [阶段 4](../README.md) › [4.1 系统化逆向分析（pwn.college RE）](./README.md) › 第 2 / 6 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [阶段 4：系统化静态/动态分析 + Windows PE/x64dbg 过渡 + 刷题通关](../README.md) |
> | **所属课程** | [4.1 pwn.college — Module 7 Reverse Engineering](./README.md)（第 2 / 6 课） |
> | **原视频 / 课程直达** | [YouTube 原视频（18:13）](https://www.youtube.com/watch?v=3IdeyjrMBA4&list=PL-ymxv0nOtqrGVyPIpJeostmi7zW5JS5l&index=2) ｜ [pwn.college 模块主页](https://pwn.college/modules/reversing) |
> | **时长 / 范围** | 18:13（Module 7 第 2 讲：Functions and Frames） |
> | **前置知识** | 本课程第 1 课（ELF 基础与初筛）、阶段 2 x86-64 寄存器与栈操作（`push`/`pop`/`call`/`ret`）、GDB 基础调试命令 |
> | **资料溯源与严谨度标注** | 基于本集原视频元数据与对应核心逆向技术原理编写，原样本逐帧细节与偏移请对照原视频；文中所有 C 源码、反汇编清单与 GDB 栈帧内存快照均在 Ubuntu 24.04 x86-64（GCC 13.3 + GDB 15）下基于本地自编译等价教学示例实测验证 |

---

## 本节学习目标

学完本课后，你将能够：

1. 准确掌握 Linux x86-64 **System V AMD64 ABI** 调用约定：前 6 个整型/指针参数的传递寄存器（`RDI`、`RSI`、`RDX`、`RCX`、`R8`、`R9`）、第 7 个及以上参数的栈传递规则、返回值寄存器（`RAX`/`RDX`）以及 Caller-saved 与 Callee-saved 寄存器分工。
2. 清晰描述 `call` 与 `ret` 指令在底层对 `RSP`、`RIP` 与栈内存执行的原子动作，理解**返回地址（Saved RIP）**与**帧指针链（Saved RBP）**如何共同支撑嵌套调用与调用栈回溯（`bt`）。
3. 熟练手绘并精确计算函数**栈帧（Stack Frame）**从高地址到低地址的完整布局，快速辨认**函数序言（Prologue）**、**函数尾声（Epilogue）**、`[rbp - N]` 局部变量与 `[rbp + N]` 超额参数。
4. 能够在真实反汇编和 GDB 调试会话中识别三大进阶机制：**16 字节栈对齐（Stack Alignment）**、**128 字节红区（Red Zone）**与**帧指针省略（`-fomit-frame-pointer`）**。
5. 从软件安全与防御视角理解栈帧内存排布与编译器自动插入的 **Stack Canary（栈金丝雀）**保护机制之间的对应关系，读懂反汇编中的 `fs:0x28` 与 `__stack_chk_fail` 校验代码。

---

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **Stack Frame (Activation Record)** | 栈帧（活动记录） | 函数被调用时在运行栈上划分的独立工作区，用于保存局部变量、返回地址、旧帧指针与溢出寄存器 |
| **Calling Convention (ABI)** | 调用约定（应用二进制接口） | 调用者与被调用者共同遵守的底层协议，规定参数放哪里、返回值放哪里、谁负责保存寄存器和清理栈空间 |
| **Function Prologue** | 函数序言 | 函数入口处建立新栈帧的指令序列，经典形态为 `push rbp; mov rbp, rsp; sub rsp, N` |
| **Function Epilogue** | 函数尾声 | 函数返回前销毁当前栈帧并交还控制权的指令序列，经典形态为 `leave; ret`（或 `pop rbp; ret`） |
| **Return Address (Saved RIP)** | 返回地址 | 执行 `call` 时由 CPU 自动压入栈中的下一条指令地址，位于经典栈帧的 `[rbp + 0x08]` 处 |
| **Saved Frame Pointer (Saved RBP)** | 保存的旧帧指针 | 被调用函数入口处通过 `push rbp` 保存的调用者 `RBP`，位于 `[rbp + 0x00]`，将各层栈帧串成链表 |
| **Caller-saved / Callee-saved** | 调用者保存 / 被调用者保存 | 决定某寄存器跨越函数调用后能否保持原值：`R12–R15`、`RBX`、`RBP` 必须由被调用函数保护还原 |
| **Stack Alignment (16-byte)** | 16 字节栈对齐 | System V AMD64 规定执行 `call` 前 `RSP` 必须为 16 的倍数，确保 SSE/SIMD 对齐访存指令不会触发异常 |
| **Leaf Function** | 叶子函数 | 函数体内不再调用任何其他函数的末梢函数，编译器常为其启用 Red Zone 优化以省去 `sub rsp` |
| **Red Zone (128 bytes)** | 红区 | System V AMD64 ABI 允许叶子函数在不移动 `RSP` 的前提下直接使用的 `RSP` 下方 128 字节安全暂存区 |
| **Frame Pointer Omission** | 帧指针省略 | `-O2` 优化下常见的编译选项（`-fomit-frame-pointer`），放弃使用 `RBP` 锚定栈帧，改用 `[rsp + N]` 直接寻址 |
| **Stack Canary (`fs:0x28`)** | 栈金丝雀保护 | 编译器在局部数组与保存的 `RBP`/返回地址之间插入的运行时随机校验值，一旦遭篡改即触发 `__stack_chk_fail` |

---

## 一、为什么“函数与栈帧”是逆向分析的骨架？

编译后的 `.text` 代码节本质上只是一整段连续排布的字节流，里面既没有 C 语言的花括号 `{}`，也没有形参列表 `(int a, int b)`。逆向工程师打开一个未知程序时，最先做的结构化工作就是**划分函数边界、识别每个函数接收了几个参数、用了哪些局部变量、最后返回了什么**。

这一切之所以能够在没有源码的情况下被精确推导，完全得益于操作系统与编译器严格遵守的两套底层契约：**调用约定（Calling Convention）**与**栈帧管理（Stack Frame Management）**。下面用一张流程图先建立嵌套函数调用与栈帧演化的完整全局观：

```mermaid
flowchart TD
    S1["1. 调用者准备参数\n前 6 参入 rdi..r9，第 8、7 参逆序 push 入栈"] --> S2["2. 执行 call weighted_sum\n自动压入返回地址 Saved RIP 并跳转"]
    S2 --> S3["3. 函数序言 Prologue\npush rbp / mov rbp, rsp / sub rsp, 0x50"]
    S3 --> S4["4. 函数体执行\n用 rbp-N 读写局部变量，用 rbp+0x10/+0x18 读栈参"]
    S4 --> S5["5. 函数尾声 Epilogue\n返回值写入 rax，执行 leave 回收栈帧并恢复旧 rbp"]
    S5 --> S6["6. 执行 ret 与调用者善后\n弹出 Saved RIP 回到 main，再 add rsp, 0x10 清理栈参"]
```

---

## 二、System V AMD64 ABI：Linux x86-64 的“函数握手协议”

在 Linux、macOS 和 BSD 的 64 位 x86-64 平台上，几乎所有 C/C++ 程序都遵循 **System V AMD64 ABI**。背熟下面这张寄存器职责表，读汇编时的信息解析速度会直接翻倍：

| 寄存器分类 | 具体寄存器 | 逆向分析核心解读 |
| :--- | :--- | :--- |
| **第 1–6 个整型/指针参数** | `rdi`、`rsi`、`rdx`、`rcx`、`r8`、`r9` | 看到 `call func` 之前对这 6 个寄存器赋值，就能直接还原函数的形参顺序与实参来源 |
| **第 7 个及以上参数** | 通过调用栈传递（从右向左依次 `push`） | 在被调用函数内，若保留标准帧指针，第 7 参位于 `[rbp+0x10]`，第 8 参位于 `[rbp+0x18]` |
| **浮点/向量参数** | `xmm0` – `xmm7`（最多 8 个） | 若函数为可变参数（如 `printf`/`snprintf`），`al` 必须指明传入的向量寄存器数量（无浮点时 `mov eax, 0`） |
| **返回值寄存器** | `rax`（128 位返回值高 64 位在 `rdx`；浮点在 `xmm0`） | 看到 `call` 之后紧跟 `mov [rbp-0x10], rax`，就说明把返回值存进了某个局部变量 |
| **Caller-saved（易失）** | `rax`, `rcx`, `rdx`, `rsi`, `rdi`, `r8`, `r9`, `r10`, `r11` | 被调用函数可以随意覆盖这些寄存器，无需恢复；调用者若后续还要用，必须在 `call` 前自己备份 |
| **Callee-saved（非易失）** | `rbx`, `rbp`, `r12`, `r13`, `r14`, `r15`（及 `rsp`） | 被调用函数若想借用它们，必须在序言先 `push` 保存、尾声再 `pop` 还原；逆向时常见于跨 `call` 存活的循环变量 |

> [!TIP]
> **逆向视角衔接（跨平台对比预告）**：千万不要把不同平台的调用约定混为一谈！本课讲的是 **Linux x86-64（System V ABI）**，用 6 个寄存器（`rdi, rsi, rdx, rcx, r8, r9`）传参；而在本阶段后面 **4.4 OST 2013（32 位 x86 `cdecl`）**中，所有参数都压在栈上；到了 **4.5 Windows x64 过渡专题**，前 4 个参数则会换成 `rcx, rdx, r8, r9` 外加 32 字节 Shadow Space。先吃透 System V，后续迁移只需对比差异即可。

---

## 三、拆解 `call` / `ret` 与完整栈帧内存布局

理解栈帧最核心的一条铁律是：**x86-64 的栈向低地址方向增长**。也就是说，每 `push` 一个 8 字节的 64 位值，`RSP` 会**减小 8**；每 `pop` 一次，`RSP` 会**增大 8**。

### 1. `call`、`ret` 与 `leave` 的原子语义

- **`call target`** 等价于两步动作：先把紧随 `call` 之后的下一条指令地址（返回地址）压栈（`sub rsp, 8; mov [rsp], next_rip`），再把目标函数地址装入 `RIP`（`jmp target`）。
- **标准函数序言（Prologue）**：
  1. `push rbp`：把调用者的栈帧基址压栈保存，避免返回后调用者找不到自己的局部变量；
  2. `mov rbp, rsp`：将当前栈顶固定为本函数的帧基址锚点 `RBP`；
  3. `sub rsp, N`：将栈顶向低地址下移 `N` 字节，为本函数的局部变量与寄存器溢出槽腾出空间。
- **标准函数尾声（Epilogue）**：
  1. `leave` 是一条单字节复合指令，严格等价于 **`mov rsp, rbp`**（一键回收本函数全部局部栈空间）紧接 **`pop rbp`**（恢复调用者的旧帧基址）；
  2. **`ret`** 严格等价于 **`pop rip`**（弹出栈顶的返回地址，跳回调用者继续执行）。

### 2. 一图看懂 8 参数函数的经典栈帧内存布局

假设 `main` 调用 `weighted_sum(a1, a2, a3, a4, a5, a6, a7, a8)`，且进入 `weighted_sum` 执行完 `push rbp; mov rbp, rsp; sub rsp, 0x50` 后，内存从高地址到低地址的精确布局如下：

```text
  高地址 (High Address)
+---------------------------------------------------------------+
|  调用者 main() 的栈帧区域                                       |
+---------------------------------------------------------------+
|  [rbp + 0x18] : 第 8 个参数 a8 = 0x0000000000000008 (8 字节)   |  <-- main 中先 push 0x8
+---------------------------------------------------------------+
|  [rbp + 0x10] : 第 7 个参数 a7 = 0x0000000000000007 (8 字节)   |  <-- main 中后 push 0x7
+---------------------------------------------------------------+
|  [rbp + 0x08] : 返回地址 Saved RIP = 0x55555555532c (8 字节)   |  <-- call 指令自动压栈
+===============================================================+
|  [rbp + 0x00] : 保存的旧帧指针 Saved RBP = main 的 RBP (8 字节) |  <-- RBP 指向这里 (16 字节对齐)
+===============================================================+
|  [rbp - 0x08] : 局部变量 mixed (leaf_mix 的返回值)              |
|  [rbp - 0x10] : 局部变量 local_stack                           |
|  [rbp - 0x18] : 局部变量 local_mid                             |
|  [rbp - 0x20] : 局部变量 local_front                           |
+---------------------------------------------------------------+
|  [rbp - 0x28] : 参数 a1 (rdi 备份)                             |
|  [rbp - 0x30] : 参数 a2 (rsi 备份)                             |  -O0 未优化时 GCC 将前 6 个
|  [rbp - 0x38] : 参数 a3 (rdx 备份)                             |  寄存器参数落盘到栈槽，方便
|  [rbp - 0x40] : 参数 a4 (rcx 备份)                             |  调试器随时查看变量值
|  [rbp - 0x48] : 参数 a5 (r8  备份)                             |
|  [rbp - 0x50] : 参数 a6 (r9  备份)                             |  <-- RSP 指向这里 (rbp - 0x50)
+---------------------------------------------------------------+
  低地址 (Low Address，栈继续向下增长；再调用 leaf_mix 时在其下方开新帧)
```

### 3. 16 字节栈对齐的算术秘密

System V AMD64 ABI 强制规定：**执行 `call` 指令的瞬间，`RSP` 必须是 16 的整数倍（十六进制末尾为 `0`）**。因为 `call` 会压入 8 字节返回地址，所以刚踏入被调用函数第一条指令时，`RSP` 末尾一定是 `8`（模 16 余 8）；紧接着序言执行 `push rbp`（又减 8），`RSP` 恰好重新对齐到 16 的倍数！此后 `sub rsp, N` 分配的 `N`（例如本例的 `0x50 = 80`）也必然是 16 的倍数，从而保证在函数体内再次发起嵌套 `call` 时依然严格满足对齐要求。

---

## 四、动手实操：编译 8 参数函数并在 `objdump` 与 GDB 中“解剖”栈帧

现在我们用一份简洁、自洽的教学程序 `frames_lab.c`，一次性验证：8 参数传递、嵌套栈帧链、叶子函数的 **Red Zone**、`-O2` 下的**帧指针省略**，以及编译器自动插入的 **Stack Canary**。

### 1. 编写并编译对照样本

创建工作目录（如 `~/pwn_re_frames`），保存以下源码为 `frames_lab.c`：

```c
#include <stdio.h>
#include <stdint.h>
#include <string.h>

/* 叶子函数（Leaf Function）：不再调用其他函数，用于观察 Red Zone */
__attribute__((noinline))
long leaf_mix(long x, long y) {
    long temp = (x << 1) + y;
    return temp + 7;
}

/* 8 参数函数：展示前 6 个寄存器参数 + 第 7/8 个栈参数 + 局部变量 + 嵌套调用 */
__attribute__((noinline))
long weighted_sum(long a1, long a2, long a3, long a4,
                  long a5, long a6, long a7, long a8) {
    long local_front = a1 + a2 + a3;
    long local_mid   = a4 + a5 + a6;
    long local_stack = a7 * 10 + a8 * 100;
    long mixed       = leaf_mix(local_front, local_mid);
    return mixed + local_stack;
}

/* 含栈数组的安全演示函数：用于观察 GCC 默认插入的 Stack Canary 防御指令 */
__attribute__((noinline))
size_t format_tag(const char *name) {
    char tag_buf[32];
    int written = snprintf(tag_buf, sizeof(tag_buf), "ID:%s", name);
    if (written < 0) {
        return 0;
    }
    return strlen(tag_buf);
}

int main(void) {
    long total = weighted_sum(1, 2, 3, 4, 5, 6, 7, 8);
    size_t len = format_tag("pwncollege");
    printf("total = %ld, tag_len = %zu\n", total, len);
    return 0;
}
```

分别编译带调试符号的标准栈帧版（`-O0`）、开启优化的帧指针省略版（`-O2`）以及关闭红区的对照版（`-mno-red-zone`）：

```bash
# 1. 带调试符号与标准帧指针版本（用于 objdump 逐行对照与 GDB 解剖）
gcc -g -O0 -fno-omit-frame-pointer -o frames_lab frames_lab.c

# 2. 开启 -O2 优化版本（用于观察帧指针省略 -fomit-frame-pointer）
gcc -O2 -o frames_lab_opt frames_lab.c

# 3. 显式禁用 Red Zone 的版本（用于与默认 leaf_mix 对比）
gcc -g -O0 -mno-red-zone -o frames_lab_nrz frames_lab.c

# 4. 运行验证结果：leaf_mix(6, 15) = 27+7 = 34，加上 7*10 + 8*100 = 870，总计 904
./frames_lab
```

实测运行输出：

```text
total = 904, tag_len = 13
```

### 2. 用 `objdump` 逐行验证调用方与被调用方的寄存器/栈协作

先看 `main` 如何准备 8 个参数并调用 `weighted_sum`：

```bash
objdump -d -M intel --disassemble=main frames_lab
```

关键反汇编片段与逐行注释（本地实测）：

```nasm
00000000000012f7 <main>:
    12f7:  endbr64
    12fb:  push   rbp
    12fc:  mov    rbp,rsp
    12ff:  sub    rsp,0x10                      ; 为局部变量 total/len 留 16 字节，保持 16 字节对齐
    1303:  push   0x8                           ; 第 8 个参数 a8=8 先压栈（从右向左！）
    1305:  push   0x7                           ; 第 7 个参数 a7=7 后压栈（两个 8 字节共 16 字节，仍 16 字节对齐）
    1307:  mov    r9d,0x6                       ; 第 6 个参数 a6=6（写 32 位寄存器自动将高 32 位清零）
    130d:  mov    r8d,0x5                       ; 第 5 个参数 a5=5
    1313:  mov    ecx,0x4                       ; 第 4 个参数 a4=4
    1318:  mov    edx,0x3                       ; 第 3 个参数 a3=3
    131d:  mov    esi,0x2                       ; 第 2 个参数 a2=2
    1322:  mov    edi,0x1                       ; 第 1 个参数 a1=1
    1327:  call   11d6 <weighted_sum>           ; 压入返回地址 0x132c 并跳转
    132c:  add    rsp,0x10                      ; 由调用者 main 清理刚才压栈的 16 字节参数！
    1330:  mov    QWORD PTR [rbp-0x10],rax      ; 将返回值 rax 存入局部变量 total
```

再看 `weighted_sum` 内部的关键汇编段落（`objdump -d -M intel --disassemble=weighted_sum frames_lab`）：

```nasm
00000000000011d6 <weighted_sum>:
    11d6:  endbr64
    11da:  push   rbp                           ; [序言 1] 保存 main 的 rbp
    11db:  mov    rbp,rsp                       ; [序言 2] 建立当前栈帧基址
    11de:  sub    rsp,0x50                      ; [序言 3] 分配 80 字节局部栈空间（16 字节对齐）
    11e2:  mov    QWORD PTR [rbp-0x28],rdi      ; 将寄存器参数 a1..a6 依次落盘至 [rbp-0x28]..[rbp-0x50]
    ...
    11f6:  mov    QWORD PTR [rbp-0x50],r9
    ...
    1226:  mov    rdx,QWORD PTR [rbp+0x10]      ; 精准读取第 7 个参数 a7（跨过 Saved RBP 和 Saved RIP！）
    ...
    123a:  mov    rdx,QWORD PTR [rbp+0x18]      ; 精准读取第 8 个参数 a8
    ...
    1266:  mov    rsi,rdx                       ; 为 leaf_mix 准备第 2 参数 y (local_mid)
    1269:  mov    rdi,rax                       ; 为 leaf_mix 准备第 1 参数 x (local_front)
    126c:  call   11a9 <leaf_mix>               ; 嵌套调用叶子函数，压入返回地址 0x1271
    1271:  mov    QWORD PTR [rbp-0x8],rax       ; 接收返回值存入 mixed
    1275:  mov    rdx,QWORD PTR [rbp-0x8]
    1279:  mov    rax,QWORD PTR [rbp-0x10]
    127d:  add    rax,rdx                       ; 返回值 mixed + local_stack 留在 rax
    1280:  leave                                ; [尾声 1] mov rsp, rbp; pop rbp
    1281:  ret                                  ; [尾声 2] pop rip 返回 main 的 0x132c
```

### 3. 在 GDB 中实时验证栈帧与 `RBP` 链表

现在启动 GDB，分别在 `weighted_sum` 和 `leaf_mix` 中断下，亲眼核对内存里的每一个 8 字节槽位：

```bash
# 使用 GDB 批处理模式打印寄存器、RBP 附近栈内存以及调用栈回溯
gdb -batch \
  -ex "b weighted_sum" -ex "run" \
  -ex "info registers rdi rsi rdx rcx r8 r9 rbp rsp rip" \
  -ex "x/4gx \$rbp" -ex "bt" \
  -ex "b leaf_mix" -ex "continue" \
  -ex "info registers rdi rsi rbp rsp rip" \
  -ex "x/2gx \$rbp" -ex "bt" \
  ./frames_lab
```

本地实测 GDB 输出如下（注意地址会随环境变量略有浮动，相对偏移完全一致）：

```text
Breakpoint 1, weighted_sum (a1=1, a2=2, a3=3, a4=4, a5=5, a6=6, a7=7, a8=8) at frames_lab.c:16
rdi            0x1                 1
rsi            0x2                 2
rdx            0x3                 3
rcx            0x4                 4
r8             0x5                 5
r9             0x6                 6
rbp            0x7fffffffd410      0x7fffffffd410
rsp            0x7fffffffd3c0      0x7fffffffd3c0       <-- rbp - rsp = 0x50 !
rip            0x5555555551fa      <weighted_sum+36>
0x7fffffffd410: 0x00007fffffffd440  0x000055555555532c  <-- [rbp+0x00]=Saved RBP, [rbp+0x08]=Saved RIP
0x7fffffffd420: 0x0000000000000007  0x0000000000000008  <-- [rbp+0x10]=a7(7),     [rbp+0x18]=a8(8)
#0  weighted_sum (...) at frames_lab.c:16
#1  0x000055555555532c in main () at frames_lab.c:35

Breakpoint 2, leaf_mix (x=6, y=15) at frames_lab.c:8
rdi            0x6                 6
rsi            0xf                 15
rbp            0x7fffffffd3b0      0x7fffffffd3b0
rsp            0x7fffffffd3b0      0x7fffffffd3b0       <-- 注意！leaf_mix 里 rbp == rsp ！
0x7fffffffd3b0: 0x00007fffffffd410  0x0000555555555271  <-- [rbp+0x00] 正好指回 weighted_sum 的 rbp !
#0  leaf_mix (x=6, y=15) at frames_lab.c:8
#1  0x0000555555555271 in weighted_sum (...) at frames_lab.c:19
#2  0x000055555555532c in main () at frames_lab.c:35
```

### 4. 进阶现象实战验证：Red Zone 与帧指针省略（`-O2`）

细心的读者一定注意到了上面 GDB 输出里一个惊人的现象：在 `leaf_mix` 中，**`rbp` 和 `rsp` 居然相等（都是 `0x7fffffffd3b0`）**！它既没有执行 `sub rsp`，却依然安全使用了 `[rbp-0x18]`、`[rbp-0x20]`、`[rbp-0x8]`！

我们把默认编译的 `leaf_mix` 与启用 `-O2` 的 `weighted_sum` 拿出来对比观察：

```bash
# 查看默认 -O0 下叶子函数 leaf_mix 如何利用 128 字节 Red Zone
objdump -d -M intel --disassemble=leaf_mix frames_lab

# 查看 -O2 优化下 weighted_sum 如何省略帧指针（-fomit-frame-pointer）
objdump -d -M intel --disassemble=weighted_sum frames_lab_opt
```

实测核心对比如下：

```nasm
; 【观察 1：Red Zone 实战】frames_lab 中的 leaf_mix (-O0)
00000000000011a9 <leaf_mix>:
    11a9:  endbr64
    11ad:  push   rbp
    11ae:  mov    rbp,rsp                       ; 没有 sub rsp！因为是叶子函数，直接使用 RSP 下方 128 字节红区
    11b1:  mov    QWORD PTR [rbp-0x18],rdi      ; 直接写入比 RSP 更低的地址（安全合法，信号处理器不会破坏红区）
    11b5:  mov    QWORD PTR [rbp-0x20],rsi
    ...
    11d4:  pop    rbp                           ; 也没必要用 leave，直接 pop rbp + ret
    11d5:  ret

; 【观察 2：帧指针省略实战】frames_lab_opt 中的 weighted_sum (-O2)
0000000000001220 <weighted_sum>:
    1220:  endbr64
    1224:  mov    rax,QWORD PTR [rsp+0x10]      ; 没有 push rbp！所以栈顶 [rsp+0x0] 是返回地址，
    1229:  mov    r11,rsi                       ; 第 7 参就在 [rsp+0x8]，第 8 参就在 [rsp+0x10]！
    122c:  mov    r10,rdx
    122f:  mov    rdx,QWORD PTR [rsp+0x8]
    ...
    1255:  call   1210 <leaf_mix>
    125a:  add    rax,rdx
    125d:  ret
```

> [!TIP]
> **逆向视角衔接**：在真实发布版软件（几乎都是 `-O2`/`-O3` 编译）中，你很难再看到教科书式的 `push rbp; mov rbp, rsp`。编译器会默认开启 `-fomit-frame-pointer`，把 `RBP` 解放出来当作普通通用寄存器，并用 `[rsp + offset]` 直接访问局部变量与超额参数。只要你时刻心里盯着“当前 `RSP` 距离函数入口处偏移了多少字节”，没有 `RBP` 也照样能精准还原每一个变量槽！

---

## 五、防御视角：栈帧布局与编译器缓解机制（Stack Canary）

回到第三节的栈帧布局图，站在软件安全工程师的视角审视一下它的内存顺序：**局部变量位于低地址，而决定程序控制流命运的 `Saved RBP`（`[rbp+0x00]`）和 `Saved RIP`（`[rbp+0x08]`）恰好紧挨在局部变量的高地址上方！**

如果程序向局部栈缓冲区写入数据时缺乏长度边界检查（例如误用不安全的旧式拷贝函数），超出缓冲区边界的字节就会向高地址覆盖相邻内存，进而破坏 `Saved RBP` 与返回地址，导致程序崩溃或控制流劫持。

现代操作系统与编译器为此建立了多层纵深防御（如使用 `snprintf` 这类显式限制长度的安全 API、启用 NX 不可执行栈与 ASLR），其中与栈帧结构结合最紧密的编译期防御就是 **Stack Canary（栈金丝雀，Ubuntu GCC 默认启用 `-fstack-protector-strong`）**。

来看看本课安全函数 `format_tag`（因为内部定义了 `char tag_buf[32]`）被 GCC 自动注入的保护代码：

```bash
objdump -d -M intel --disassemble=format_tag frames_lab
```

实测关键片段：

```nasm
0000000000001282 <format_tag>:
    1282:  endbr64
    1286:  push   rbp
    1287:  mov    rbp,rsp
    128a:  sub    rsp,0x50
    128e:  mov    QWORD PTR [rbp-0x48],rdi      ; 保存参数 name
    1292:  mov    rax,QWORD PTR fs:0x28         ; [防御 1] 从线程局部存储 TLS 读取运行时随机 Canary 值
    129b:  mov    QWORD PTR [rbp-0x8],rax       ; [防御 2] 安放在局部数组与 Saved RBP 之间的 [rbp-0x8]
    129f:  xor    eax,eax                       ; 立即清空 rax，避免泄露 Canary
    ...                                         ; 执行 snprintf(tag_buf, 32, "ID:%s", name) 与 strlen
    12e1:  mov    rdx,QWORD PTR [rbp-0x8]       ; [防御 3] 返回前取出栈槽里的 Canary 值
    12e5:  sub    rdx,QWORD PTR fs:0x28         ; [防御 4] 与 TLS 中的原始随机值比对（也常见 xor）
    12ee:  je     12f5 <format_tag+0x73>        ; 一致则安全跳过，正常执行 leave; ret
    12f0:  call   1090 <__stack_chk_fail@plt>   ; 一旦发现栈破坏，立即终止进程并报告 stack smashing detected！
    12f5:  leave
    12f6:  ret
```

> [!TIP]
> **逆向视角衔接**：以后在 Ghidra 或 `objdump` 里，只要看到函数开头出现 `mov rax, QWORD PTR fs:0x28; mov [rbp-0x8], rax` 且结尾配套 `call __stack_chk_fail`，立刻就能得出两个高质量结论：第一，这段指令是编译器生成的**防越界安全护栏**，不是业务逻辑，读代码时可以直接忽略；第二，该函数栈帧内几乎必然声明了**局部数组（如 `char buf[]`）或取过地址的局部变量**，帮你瞬间定位核心数据结构的位置！

---

> [!WARNING]
> **常见坑点与避坑指南**
>
> 1. **把栈增长方向记反**：栈向**低地址**增长！所以 `sub rsp, 0x50` 是**分配** 80 字节空间，`add rsp, 0x10` 是**释放** 16 字节空间；不要把 `sub` 误解为“缩小栈”。
> 2. **把第 7 个参数错算在 `[rbp + 0x08]`**：牢记标准栈帧的正偏移三件套——`[rbp + 0x00]` 是旧帧指针 `Saved RBP`，`[rbp + 0x08]` 是返回地址 `Saved RIP`，**`[rbp + 0x10]` 才是第 7 个参数**；而在省略帧指针（无 `push rbp`）的优化函数入口处，第 7 个参数位于 `[rsp + 0x08]`。
> 3. **忽略 32 位寄存器写入的自动零扩展特性**：在 `main` 调用 `weighted_sum` 时，虽然形参是 64 位 `long`，编译器却生成了 `mov edi, 0x1` 而非 `mov rdi, 0x1`。这是因为 x86-64 规定**向任意 32 位寄存器（`eax`/`edi`/`r8d` 等）写入时，CPU 会自动把对应 64 位寄存器的高 32 位清零**，且机器码更短；但写入 16 位（`di`）或 8 位（`dil`）时**不会**清零高位！
> 4. **在开发与安全测试中盲目关闭栈保护**：理解 `-fno-stack-protector` 等编译开关仅用于教学实验对比；任何生产软件都应保留 Stack Canary、PIE、NX、RELRO，并在 C/C++ 代码层面坚持使用带长度上限的安全接口（如 `snprintf`）。

---

## 课后动手小练习

### 练习 1：在 GDB 中手工沿着 `RBP` 链表还原 `bt` 调用栈

在 `frames_lab` 的 `leaf_mix` 处下断点并运行，不输入 `bt` 命令，仅通过连续对当前 `$rbp` 与解引用出的旧 `RBP` 执行 `x/2gx`，手工追踪 `leaf_mix` → `weighted_sum` → `main` 三层栈帧的 `Saved RBP` 与返回地址，最后再用 `bt` 核对是否完全一致。

<details>
<summary>点击查看参考答案与解析</summary>

1. **GDB 实操命令**：
   ```gdb
   b leaf_mix
   run
   # 第一步：查看 leaf_mix 的 [rbp+0x00](旧 RBP) 和 [rbp+0x08](返回至 weighted_sum 的地址)
   x/2gx $rbp
   # 第二步：把上一步输出的第一个 8 字节地址（记作 PREV_RBP）再次解引用
   x/2gx *(void**)$rbp
   # 第三步：再向上回溯一层至 main 的帧头，并用 bt 验证每层返回地址
   x/2gx **(void***)$rbp
   bt
   ```
2. **原理解析**：
   - 每一层标准栈帧都在 `[rbp + 0x00]` 保存着上一层的 `RBP`，形成一条从栈顶指向栈底的单向链表；而紧邻其后的 `[rbp + 0x08]` 就是返回到上一层的指令地址。
   - 在没有 DWARF 调试信息时，调试器与性能剖析工具（如 `perf`）正是沿着这条 `RBP` 帧指针链逐级回溯出完整调用栈的（这也是为什么在需要低开销线上性能剖析的场景里，工程师常常会显式开启 `-fno-omit-frame-pointer`）。

</details>

### 练习 2：根据纯汇编反推 C 函数签名与计算逻辑

下面是一段在 Linux x86-64 下编译出的简化汇编片段（遵循 System V AMD64 ABI），请推断它的参数个数、返回值含义以及等价的 C 函数写法：

```nasm
mystery_calc:
    push   rbp
    mov    rbp, rsp
    mov    QWORD PTR [rbp-0x18], rdi
    mov    QWORD PTR [rbp-0x20], rsi
    mov    DWORD PTR [rbp-0x24], edx
    mov    rax, QWORD PTR [rbp-0x18]
    add    rax, QWORD PTR [rbp-0x20]
    movsxd rdx, DWORD PTR [rbp-0x24]
    sub    rax, rdx
    pop    rbp
    ret
```

<details>
<summary>点击查看参考答案与解析</summary>

1. **逐条分析**：
   - 函数入口仅读取了 `rdi`（64 位 `QWORD`）、`rsi`（64 位 `QWORD`）和 `edx`（32 位 `DWORD`，随后用带符号扩展指令 `movsxd` 转为 64 位），说明它接收 **3 个参数**：前两个为 64 位整型（`long`），第 3 个为 32 位有符号整型（`int`）。
   - 函数体内没有 `sub rsp` 且没有 `call` 指令，说明它是一个利用了 **Red Zone** 的**叶子函数**。
   - 运算逻辑为 `rax = arg1 + arg2 - (long)arg3`，结果留在 64 位 `rax` 中返回。
2. **等价 C 函数原型与实现**：
   ```c
   long mystery_calc(long a, long b, int c) {
       return (a + b) - (long)c;
   }
   ```

</details>

### 练习 3：对比 `frames_lab` 与 `frames_lab_nrz` 中的 `leaf_mix`，理解 Red Zone 的适用边界

分别执行 `objdump -d -M intel --disassemble=leaf_mix frames_lab` 与 `objdump -d -M intel --disassemble=leaf_mix frames_lab_nrz`，观察禁用 Red Zone（`-mno-red-zone`）后序言和尾声发生了哪两处具体变化，并思考为什么操作系统内核代码编译时必须加上 `-mno-red-zone`。

<details>
<summary>点击查看参考答案与解析</summary>

1. **实测两处直观变化**：
   - **序言变化**：默认版本只有 `push rbp; mov rbp, rsp`；加上 `-mno-red-zone` 后，编译器在序言额外插入了 `sub rsp, 0x20`，明确将 `RSP` 下移 32 字节来保护栈槽 `[rbp-0x20]..[rbp-0x8]`。
   - **尾声变化**：因为修改了 `RSP`，尾声不再能只用 `pop rbp; ret`，而是自动换成了 **`leave; ret`**（先 `mov rsp, rbp` 恢复 `RSP`，再 `pop rbp`）。
2. **为什么内核必须禁用 Red Zone？**：
   - 在用户态下，Linux 内核在向进程投递信号（Signal）时，会特意避开当前 `RSP` 下方的 128 字节红区，因此叶子函数在红区里暂存数据是安全的。
   - 但在操作系统内核态下，硬件中断或 CPU 异常发生时，CPU 硬件会直接从当前 `RSP` 处开始压入中断上下文帧，**硬件本身并不知道 Red Zone 的存在**；若内核函数把局部变量放在 `RSP` 下方，一次异步中断就会把这些数据瞬间覆盖损坏！因此 Linux 内核编译选项始终强制指定 `-mno-red-zone`。

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[逆向工程导论与 ELF 二进制全貌](./01-pwn-college-reverse-engineering-introduction.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[内存中的数据寻址与结构还原](./03-pwn-college-reverse-engineering-data-access.md)

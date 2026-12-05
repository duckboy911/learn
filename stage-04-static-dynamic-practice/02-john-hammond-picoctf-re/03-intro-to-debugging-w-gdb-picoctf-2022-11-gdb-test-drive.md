# GDB 动态调试实战入门：用断点与跳转改写程序控制流（Intro to Debugging w/ GDB — PicoCTF 2022 #11 'gdb-test-drive'）

> 📍 **当前位置**：[首页](../../README.md) › [🧭 通关向导](../../LEARNING-PATH.md) › [阶段 4](../README.md) › [4.2 CTF 逆向实战入门（PicoCTF RE）](./README.md) › 第 3 / 10 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [阶段 4：系统化静态/动态分析 + Windows PE/x64dbg 过渡 + 刷题通关](../README.md) |
> | **所属课程** | [4.2 John Hammond — PicoCTF 2022 Reverse Engineering](./README.md)（第 3 / 10 课） |
> | **原视频 / 课程直达** | [Intro to Debugging w/ GDB (PicoCTF 2022 #11 'gdb-test-drive')](https://www.youtube.com/watch?v=Tmdnsre9z7s&list=PL1H1sBF1VAKUp9mElvX079qK3UNI2b3ek&index=3)（YouTube · John Hammond） |
> | **时长 / 章节范围** | 11:03（第 3 集：GDB 调试器初体验与控制流改写） |
> | **前置知识** | Linux 命令行基础、阶段 2 x86-64 汇编基础（`RIP`/`RDI` 寄存器与函数调用约定）、阶段 3 GDB 基础命令 |
> | **资料溯源与严谨度标注** | 基于本集原视频元数据、PicoCTF 2022 `gdb-test-drive` 公开教学主题与对应核心逆向技术原理编写，原样本逐帧细节、具体指令偏移与原题 Flag 请对照原视频或在 PicoCTF 官方靶场验证；文中所有源码、反汇编与 GDB 会话输出均由本地自编译等价教学实验程序（Ubuntu 24.04 x86-64，GCC 13.3 + GDB 15）实测采集，可直接 100% 复现 |

---

## 本节学习目标

学完本课后，你将能够：

1. 建立面对未知 ELF 可执行文件时的标准前导流程：先用 `file`、`strings`、`objdump` 完成**静态侦察**，再带着明确假设进入 **GDB** 动态调试，避免盲目运行陌生程序。
2. 熟练配置 GDB 的 **Intel 汇编语法**（`set disassembly-flavor intel`）与 **TUI 汇编视图**（`layout asm`），能够通过 `disassemble main` 快速识别程序中的长时间休眠（`sleep`）等阻断逻辑。
3. 掌握 GDB 动态干预执行流的**三种核心技术**——`jump *(main+偏移)`、直接修改指令指针 `set $rip = ...`、以及篡改参数寄存器 `set $edi = 0`，并能说清三者的底层区别与适用边界。
4. 理解为何盲目跨指令跳转可能因跳过函数序言（Function Prologue）或局部变量初始化而引发段错误（`SIGSEGV`），养成检查栈帧与寄存器上下文的严谨调试习惯。
5. 衔接上一课的自动化脚本思维，学会使用 `gdb -q -batch -ex ...` 将交互式动态调试过程固化为可重复执行的自动化命令行脚本。

---

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **Dynamic Analysis** | 动态分析 | 在受控环境中实际运行目标程序，借助调试器观察其寄存器、内存与执行路径变化 |
| **GDB (GNU Debugger)** | GNU 调试器 | Linux 平台最核心的开源底层调试器，支持在汇编指令级暂停、检查与修改进程状态 |
| **Disassembly Flavor** | 反汇编语法风格 | 常见为 `AT&T`（GDB 默认，源操作数在前）与 `Intel`（目标操作数在前，逆向界主流） |
| **TUI (Text User Interface)** | 终端文本图形界面 | GDB 内置的分屏模式（如 `layout asm`），可在上半屏实时跟踪汇编指令，下半屏输入命令 |
| **Breakpoint** | 断点 | 在目标地址插入软件中断指令（x86-64 上为 `0xCC` / `int3`），使 CPU 执行到此处时暂停并将控制权交给调试器 |
| **RIP (Instruction Pointer)** | 64 位指令指针寄存器 | 保存 CPU 下一条即将读取并执行的机器指令的虚拟内存地址，改写它即可改变控制流 |
| **Control Flow** | 控制流 | 程序指令按顺序、条件分支或函数调用推进的执行轨迹；逆向分析中常通过断点与跳转加以干预 |
| **PIE (Position-Independent Executable)** | 位置无关可执行文件 | 开启后程序加载基址会随 ASLR 变化，因此在 GDB 中使用相对符号偏移 `*(main+N)` 比硬编码绝对地址更通用 |
| **PLT (Procedure Linkage Table)** | 过程链接表 | 动态链接 ELF 调用外部共享库函数（如 `sleep@plt`、`puts@plt`）时经过的跳转桩表 |
| **Calling Convention (System V AMD64)** | 函数调用约定 | Linux x86-64 下前 6 个整型参数依次通过 `RDI`、`RSI`、`RDX`、`RCX`、`R8`、`R9` 传递，`sleep(sec)` 的秒数即放在 `EDI`/`RDI` |
| **Function Prologue** | 函数序言 | 函数入口处保存旧栈底并开辟栈帧的固定指令序列（`push rbp; mov rbp, rsp; sub rsp, N`），跳过它极易导致崩溃 |
| **Delayed Execution / Anti-Sandbox** | 延迟执行 / 反沙箱休眠 | 真实恶意样本常借用超长 `sleep()` 耗尽自动化沙箱的超时时间，本课的 `sleep` 绕过正是对抗该机制的最小教学模型 |

---

## 一、为什么需要动态调试：从“盲跑二进制”到“掌控指令指针”

在前两课中，我们学习了在终端里运行程序、传递命令行参数以及用 Bash 脚本自动化解题。然而在真正的逆向工程与 CTF 挑战中，**很多程序并不是直接运行就能吐出答案的**：

- 有些程序为了隐藏敏感文本，会把明文编码或加密后存放在栈或数据段里，因此直接跑 `strings` 看不到任何可读结果；
- 有些程序会在进入核心逻辑之前设置一道“路障”——例如调用超长时间的 `sleep()` 休眠、等待特定环境变量、或检查本地调试标志；
- 如果只是静态读汇编，你当然可以花时间把加密算法全部手工翻译成 Python 逆推一遍；但**动态调试（Dynamic Analysis）**提供了一条极其高效的捷径：**让程序自己帮你完成初始化与解密，我们只需要在 GDB 里把挡路的那条指令“跨过去”！**

这正是 PicoCTF 2022 经典入门题 **`gdb-test-drive`** 以及本集 John Hammond 实战演示的核心思想：带你第一次握住 GDB 的方向盘，精准操控 CPU 的**指令指针寄存器（`$rip`）**与**函数参数寄存器（`$rdi`/`$edi`）**。

整个实战分析与决策流程如下图所示：

```mermaid
flowchart TD
    A["获取未知 ELF 二进制文件"] --> B["静态侦察: file / strings / objdump"]
    B --> C{"strings 是否直接暴露明文?"}
    C -- "是" --> D["直接提取并验证结果"]
    C -- "否: 数据已编码且存在 sleep 阻塞" --> E["启动 GDB 并切换 Intel 语法"]
    E --> F["disassemble main 定位 sleep 与后续解码函数"]
    F --> G["在 sleep 调用前下断点并执行 run"]
    G --> H{"选择动态绕过策略"}
    H --> I["策略 A: jump *(main+目标偏移) 跳过休眠并继续"]
    H --> J["策略 B: set $rip = $rip + 5 精细步过 call"]
    H --> K["策略 C: set $edi = 0 篡改休眠参数为 0 秒"]
    I --> L["程序自动执行解码函数并输出明文"]
    J --> L
    K --> L
```

---

## 二、构建本地等价教学靶场与前置静态侦察

为了让你无需依赖外部网络、在任意一台 Linux x86-64 机器上都能逐字节 100% 复现本课全流程，我们先编写一个**与 `gdb-test-drive` 核心机理等价的本地教学实验程序** `gdb_drive_lab.c`。

### 2.1 编写并编译等价教学程序

该程序故意设置了两道“逆向关卡”：
1. 目标提示令牌经过逐字节异或（`0x5A`）编码，直接用 `strings` 搜不到明文；
2. 在调用解码函数 `decode_banner()` 之前，程序调用了 `sleep(100000)`（约 27.7 小时），直接运行会在终端里无限“卡死”。

请打开终端，在独立的实验目录（如 `/tmp/gdb_drive_lab`）中创建并编译它：

```c
// 文件名：gdb_drive_lab.c
// 编译命令：gcc -O0 -o gdb_drive_lab gdb_drive_lab.c
// 说明：不加 -g（模拟常见无源码调试信息但保留符号表的 ELF 样本），-O0 保留清晰逻辑

#include <stdio.h>
#include <string.h>
#include <unistd.h>

/*
 * 简单的单字节异或解码函数（用于模拟运行时动态解密）
 * 参数 buf：指向密文缓冲区的指针（通过 RDI 传入）
 * 参数 len：待解码字节长度（通过 RSI 传入）
 */
static void decode_banner(char *buf, size_t len) {
    for (size_t i = 0; i < len; i++) {
        buf[i] ^= 0x5A; // 异或具备自反性：再次与 0x5A 异或即可还原明文
    }
}

int main(void) {
    /*
     * 明文 "LAB_OK{gdb_jump_bypass_sleep}" 与 0x5A 逐字节异或后的密文数组
     * 末尾 0x00 作为 C 字符串终止符，不参与异或
     */
    unsigned char encoded[] = {
        0x16, 0x1b, 0x18, 0x05, 0x15, 0x11, 0x21, 0x3d,
        0x3e, 0x38, 0x05, 0x30, 0x2f, 0x37, 0x2a, 0x05,
        0x38, 0x23, 0x2a, 0x3b, 0x29, 0x29, 0x05, 0x29,
        0x36, 0x3f, 0x3f, 0x2a, 0x27, 0x00
    };
    size_t len = sizeof(encoded) - 1; // 不含末尾 '\0' 的有效密文长度（29 字节 = 0x1d）

    puts("[*] Initializing GDB Test Drive Lab...");
    puts("[*] Entering long sleep (100000 seconds)...");

    /* 模拟长时间休眠陷阱（0x186a0 秒 ≈ 27.78 小时） */
    sleep(100000);

    /* 只有越过 sleep 后才会执行的解码与输出逻辑 */
    decode_banner((char *)encoded, len);
    printf("[+] Result: %s\n", (char *)encoded);
    return 0;
}
```

使用以下命令编译并执行前置静态侦察：

```bash
# 1. 创建独立实验目录并编译（默认生成 64 位 PIE 可执行文件，保留 .symtab 符号表）
mkdir -p /tmp/gdb_drive_lab && cd /tmp/gdb_drive_lab
gcc -O0 -o gdb_drive_lab gdb_drive_lab.c

# 2. 检查文件类型、架构、PIE 状态以及是否被 strip 剥离符号
file gdb_drive_lab

# 3. 尝试用 strings 侦察可读文本与敏感 API 名称
strings gdb_drive_lab | grep -E "LAB_OK|Initializing|sleep"
```

### 2.2 实测侦察输出解读

在 Ubuntu 24.04 x86-64（GCC 13.3）下实测输出如下：

```text
gdb_drive_lab: ELF 64-bit LSB pie executable, x86-64, version 1 (SYSV), dynamically linked, interpreter /lib64/ld-linux-x86-64.so.2, BuildID[sha1]=c2d789ac4ea4a2e5dd13e4dc526d1dede4f2b885, for GNU/Linux 3.2.0, not stripped

sleep
[*] Initializing GDB Test Drive Lab...
[*] Entering long sleep (100000 seconds)...
sleep@GLIBC_2.2.5
```

从短短 5 行输出中，一名合格的逆向工程师已经读出了 4 条高价值情报：
1. **`ELF 64-bit LSB ... x86-64`**：64 位小端序 Linux 可执行文件，适用 System V AMD64 调用约定。
2. **`pie executable`**：启用了位置无关可执行文件（PIE），静态偏移（如 `0x11f4`）在运行时会被加上加载基址（在 GDB 默认关闭 ASLR 时通常为 `0x0000555555554000`）。
3. **`not stripped`**：保留了静态符号表（`.symtab`），因此 GDB 里可以直接识别 `main`、`decode_banner` 等函数名！
4. **`strings` 线索**：找不到 `LAB_OK`，但发现了外部库函数 **`sleep@GLIBC_2.2.5`** 与提示语 `Entering long sleep (100000 seconds)...`——若此时直接运行 `./gdb_drive_lab`，终端会卡在休眠状态，必须按 `Ctrl+C` 强行终止。

> [!TIP]
> **逆向视角衔接：为什么永远先跑 `file` 和 `strings`，再决定是否开调试器？**
> 在 CTF 实战（如 John Hammond 展示的解题节奏）以及真实恶意软件分析中，**不要拿到未知文件就急着 `./binary` 双击运行**。`file` 告诉你架构与工具链选型（ELF 用 GDB，Windows PE 用 x64dbg），`strings` 则能在 1 秒内暴露关键 API（`sleep`、`ptrace`、`strcmp`、`VirtualAlloc`）与提示字符串，帮你瞬间锁定进入 GDB 后第一眼该看的函数。

---

## 三、进入 GDB：配置 Intel 语法、查看汇编与定位时间阻塞

拿到线索后，我们正式用 GDB 加载目标程序。

### 3.1 启动 GDB 与推荐基础配置

在终端运行：

```bash
# -q（quiet）跳过冗长的版权欢迎信息，界面更清爽
gdb -q ./gdb_drive_lab
```

进入 `(gdb)` 提示符后，强烈建议先切换为 **Intel 汇编语法**（目标操作数在左、源操作数在右，没有繁琐的 `%` 和 `$` 符号，与 Ghidra、IDA、x64dbg 保持完全一致）：

```gdb
# 将当前会话的反汇编输出切换为 Intel 语法
(gdb) set disassembly-flavor intel

# （可选）开启 TUI 分屏汇编视图：上半屏显示汇编与当前指令箭头，下半屏保留交互命令行
(gdb) layout asm
```

> 提示：如果希望每次打开 GDB 自动使用 Intel 语法，可以在终端执行 `echo "set disassembly-flavor intel" >> ~/.gdbinit` 永久生效。若在 TUI 模式下终端画面被程序输出打乱，按 `Ctrl+L` 即可瞬间重绘刷新，输入 `tui disable` 可退出分屏模式回到纯命令行。

### 3.2 反汇编 `main` 并逐段精读汇编

在 GDB 中输入 `disassemble main`（可简写为 `disass main`）：

```gdb
(gdb) disassemble main
```

以下是实测采集到的 `main` 函数核心后半段反汇编输出（重点观察地址右侧 `<+十进制偏移>` 栏）：

```text
   0x0000000000001247 <+83>:    mov    QWORD PTR [rbp-0x38],0x1d        ; len = 29 (0x1d)
   0x000000000000124f <+91>:    lea    rax,[rip+0xdb2]                  ; 加载字符串 1 地址
   0x0000000000001256 <+98>:    mov    rdi,rax                          ; 第 1 参数 -> RDI
   0x0000000000001259 <+101>:   call   0x1080 <puts@plt>                ; puts("Initializing...")
   0x000000000000125e <+106>:   lea    rax,[rip+0xdcb]                  ; 加载字符串 2 地址
   0x0000000000001265 <+113>:   mov    rdi,rax
   0x0000000000001268 <+116>:   call   0x1080 <puts@plt>                ; puts("Entering long sleep...")
   0x000000000000126d <+121>:   mov    edi,0x186a0                      ; 0x186a0 = 100000 秒 -> 第 1 参数 EDI
   0x0000000000001272 <+126>:   call   0x10b0 <sleep@plt>               ; <--- 阻塞点！调用 sleep(100000)
   0x0000000000001277 <+131>:   mov    rdx,QWORD PTR [rbp-0x38]         ; <--- 目标落脚点！取出 len
   0x000000000000127b <+135>:   lea    rax,[rbp-0x30]                   ; 取出 encoded 数组首地址
   0x000000000000127f <+139>:   mov    rsi,rdx                          ; 第 2 参数 len -> RSI
   0x0000000000001282 <+142>:   mov    rdi,rax                          ; 第 1 参数 buf -> RDI
   0x0000000000001285 <+145>:   call   0x11a9 <decode_banner>           ; 调用解码函数
   0x000000000000128a <+150>:   lea    rax,[rbp-0x30]                   ; 取出解码后的字符串指针
   0x000000000000128e <+154>:   mov    rsi,rax                          ; 第 2 参数 -> RSI
   0x0000000000001291 <+157>:   lea    rax,[rip+0xdc4]                  ; 加载 "[+] Result: %s\n"
   0x0000000000001298 <+164>:   mov    rdi,rax                          ; 第 1 参数 -> RDI
   0x000000000000129b <+167>:   mov    eax,0x0                          ; 变参函数 printf 清零向量寄存器计数
   0x00000000000012a0 <+172>:   call   0x10a0 <printf@plt>              ; 打印最终解码结果！
   0x00000000000012a5 <+177>:   mov    eax,0x0
   0x00000000000012aa <+182>:   mov    rdx,QWORD PTR [rbp-0x8]          ; 栈金丝雀 Stack Canary 校验
   0x00000000000012ae <+186>:   sub    rdx,QWORD PTR fs:0x28
   0x00000000000012b7 <+195>:   je     0x12be <main+202>
   0x00000000000012b9 <+197>:   call   0x1090 <__stack_chk_fail@plt>
   0x00000000000012be <+202>:   leave
   0x00000000000012bf <+203>:   ret
```

### 3.3 控制流与指令偏移 ASCII 图解

把 `<main+121>` 到 `<main+145>` 这一关键片段画成内存/指令流图，就能一眼看清“绕过”的几何本质：

```text
虚拟地址(相对偏移)   机器码字节(长度)        汇编指令                       执行流方向
──────────────────   ─────────────────       ───────────────────────────   ─────────────────────
...
0x1268 <main+116>    e8 13 fe ff ff (5B)     call   puts@plt                    │ 正常顺序执行
                                                                                ▼
0x126d <main+121>    bf a0 86 01 00 (5B)     mov    edi, 0x186a0         ◀── [断点位置 1] 准备休眠秒数
                                                                                │
0x1272 <main+126>    e8 39 fe ff ff (5B)     call   sleep@plt            ◀── [断点位置 2] 阻塞点 (5 字节)
                                                │                               │
                     ┌──── 绕过路径 ────────────┘  (方法 A: jump / 方法 B: set $rip)
                     │                             (方法 C: 改 $edi=0 后照常执行 call)
                     ▼
0x1277 <main+131>    48 8b 55 c8    (4B)     mov    rdx, [rbp-0x38]      ◀── [目标落脚点] 完美跳过休眠!
0x127b <main+135>    48 8d 45 d0    (4B)     lea    rax, [rbp-0x30]             │
...                                                                             ▼
0x1285 <main+145>    e8 1f ff ff ff (5B)     call   decode_banner         ──▶ 解码并随后 printf 输出!
```

请注意 `<main+126>` 与 `<main+131>` 之间的地址差：`131 - 126 = 5` 字节（恰好等于 `e8 39 fe ff ff` 这条 32 位相对调用指令 `call rel32` 的机器码长度）。

> [!TIP]
> **逆向视角衔接：恶意软件中的反沙箱延迟（Delayed Execution）**
> 现实世界中的许多木马或勒索软件加载器（Loader）会在启动初期调用 `sleep()`、`NtDelayExecution()` 或执行数亿次无意义空循环，专门用来拖垮自动化恶意软件沙箱（通常每样本只运行 60–180 秒）。蓝队与逆向分析师在调试器（Linux GDB / Windows x64dbg）中识破这种手法的标准动作，与今天这堂入门课完全一致：**在休眠 API 处下断点，直接跳过调用或把休眠时间参数改为 `0`！**

---

## 四、实战核心：三种动态绕过阻塞点的方法与底层对比

在 GDB 中停到 `sleep` 之前后，有**三种经典方法**可以优雅地绕过阻塞点。掌握全部三种，你就能根据不同场景选出最稳健的招式。

### 方法 A：经典 `jump` 指令直接跨过休眠（对应 `gdb-test-drive` 标准套路）

`jump` 命令会同时做两件事：**将 `$rip` 修改为目标地址，并立即恢复程序继续执行（等价于 `set $rip` + `continue`）**。

在 GDB 交互界面依次输入：

```gdb
# 1. 在给 sleep 传参的指令 <main+121> 处设置软件断点（星号 * 表示后面是精确地址表达式）
(gdb) break *(main+121)

# 2. 启动程序，它将打印两条提示语后精准停在 <main+121>
(gdb) run

# 3. 检查当前 $rip 指向的接下来 3 条汇编指令，二次确认没有下错位置
(gdb) x/3i $rip

# 4. 直接跳转到 sleep 之后的 <main+131> 并继续执行到程序结束
(gdb) jump *(main+131)
```

实测完整输出如下：

```text
Breakpoint 1 at 0x126d
[*] Initializing GDB Test Drive Lab...
[*] Entering long sleep (100000 seconds)...

Breakpoint 1, 0x000055555555526d in main ()
=> 0x55555555526d <main+121>:	mov    edi,0x186a0
   0x555555555272 <main+126>:	call   0x5555555550b0 <sleep@plt>
   0x555555555277 <main+131>:	mov    rdx,QWORD PTR [rbp-0x38]
[+] Result: LAB_OK{gdb_jump_bypass_sleep}
[Inferior 1 (process 55653) exited normally]
```

一毫秒都不用等，`decode_banner` 与 `printf` 顺利执行，解码后的实验令牌立刻打印在屏幕上！

### 方法 B：用 `set $rip` 精准步过指令（不立即放行，方便继续单步）

`jump` 虽然顺手，但它有一个特点：**一敲回车程序就直接跑飞了**（除非你在目标处也设了断点）。如果你想跳过 `sleep` 后**停在下一条指令继续单步调试（`ni`/`si`）观察解码过程**，直接修改 `$rip` 寄存器是最精准的做法：

```gdb
# 1. 把断点下在 call sleep@plt 指令本身（<main+126>）
(gdb) break *(main+126)
(gdb) run

# 2. 确认当前指令是 5 字节的 call sleep@plt
(gdb) x/2i $rip

# 3. 将指令指针向后推移 5 字节（或直接设为 (unsigned long)&main + 131）
(gdb) set $rip = $rip + 5

# 4. 验证 $rip 已停在 <main+131>，此时程序仍处于暂停态，可随时单步或检查内存
(gdb) x/2i $rip

# 5. 确认无误后手动恢复运行
(gdb) continue
```

实测输出：

```text
Breakpoint 1, 0x0000555555555272 in main ()
=> 0x555555555272 <main+126>:	call   0x5555555550b0 <sleep@plt>
   0x555555555277 <main+131>:	mov    rdx,QWORD PTR [rbp-0x38]
=> 0x555555555277 <main+131>:	mov    rdx,QWORD PTR [rbp-0x38]
   0x55555555527b <main+135>:	lea    rax,[rbp-0x30]
[+] Result: LAB_OK{gdb_jump_bypass_sleep}
[Inferior 1 (process 55720) exited normally]
```

### 方法 C：用 `set $edi = 0` 篡改函数参数（零风险的数据流干预）

其实，我们根本不需要跳过 `call sleep@plt`！既然 `sleep(unsigned int seconds)` 严格遵循 Linux x86-64 调用约定、从 **`EDI`（`RDI` 低 32 位）** 读取休眠秒数，我们只需在执行 `call sleep@plt` 的瞬间把 `$edi` 改成 `0`，让程序自己去执行 `sleep(0)` 并瞬间返回！

```gdb
# 1. 停在 mov edi, 0x186a0 之后、call sleep@plt 之前（即 <main+126>）
(gdb) break *(main+126)
(gdb) run

# 2. 查看此时 EDI 寄存器的值（预期为 0x186a0 = 100000）
(gdb) info registers edi

# 3. 将第 1 参数篡改为 0 秒
(gdb) set $edi = 0

# 4. 正常放行，程序会调用 sleep(0) 并立刻返回执行后续解码逻辑
(gdb) continue
```

实测输出：

```text
Breakpoint 1, 0x0000555555555272 in main ()
edi            0x186a0             100000
[+] Result: LAB_OK{gdb_jump_bypass_sleep}
[Inferior 1 (process 55679) exited normally]
```

### 三种动态绕过策略横向对比

| 绕过策略 | 核心命令 | 执行后状态 | 优点 | 潜在风险与适用场景 |
| :--- | :--- | :--- | :--- | :--- |
| **方法 A：`jump`** | `jump *(main+131)` | 改 `$rip` 并立刻 `continue` | 一步到位，CTF 快速跳过大片代码块最顺手 | 若目标后未设断点会直接跑完；跨过初始化代码易崩 |
| **方法 B：改 `$rip`** | `set $rip = $rip + 5` | 改 `$rip` 但**保持暂停** | 可先用 `x/i $rip` 核对落脚点，再决定单步或继续 | 须准确计算指令字节长度或目标偏移 |
| **方法 C：改参数寄存器** | `set $edi = 0` | 改参数后照常调用原函数 | **最安全**：不打乱任何指令流、返回值与栈平衡 | 仅适用于通过参数控制行为的函数（如 `sleep`、计数循环） |

> [!WARNING]
> **常见坑点与避坑指南：为什么不能在 `main` 刚入口就随便 `jump`？**
> 很多初学者学完 `jump` 后，会直接 `break *main` 停在函数第 1 条指令 `<main+0>`，然后立刻执行 `jump *(main+131)` 试图一步飞到解码逻辑。让我们看一次真实的崩溃现场：
> ```text
> Breakpoint 1, 0x00005555555551f4 in main ()
> (gdb) jump *(main+131)
> Program received signal SIGSEGV, Segmentation fault.
> 0x00005555555551ce in decode_banner ()
> ```
> **崩溃原因拆解**：
> 1. 跳过了函数序言（`push rbp; mov rbp, rsp; sub rsp, 0x40`），导致 `rbp` 根本没有指向有效的新栈帧；
> 2. 跳过了 `<main+27>` 到 `<main+83>` 对栈上密文数组 `encoded` 与长度变量 `len`（`[rbp-0x38]`）的赋值，因此 `decode_banner` 拿到了一个垃圾指针和巨大的垃圾长度，瞬间越界触发 `SIGSEGV`！
> 3. **此外还需注意两条语法细节**：
>    - `break *(main+121)` 中的 `*` 是 GDB 的地址表达式前缀，表示“精确按计算出的内存地址下断点”，且采用相对 `main` 的偏移写法可以**自动兼容 PIE 基址变化**；
>    - 当执行 `jump *(main+131)` 且目标地址不在同一函数或跨过未初始化的栈空间时，极易同时破坏栈金丝雀（Stack Canary，`fs:0x28`），在函数返回前触发 `__stack_chk_fail` 异常中止。
> **黄金法则**：用 `jump` 或 `set $rip` 跳过指令时，**只跳过真正不需要的那几条指令，并且确保所有被后续代码依赖的栈变量、寄存器与栈平衡（`RSP`）都已就绪**。

---

## 五、进阶联动：将 GDB 调试流程自动化为一行命令

在上一课（`02 WRITE BASH SCRIPTS`）中，John Hammond 强调了将解题过程沉淀为可复现脚本的好习惯。其实，GDB 不仅支持交互式调试，还提供了 **`-batch`**（批处理模式）与 **`-ex`**（按顺序自动执行单条 GDB 命令）参数，可以无缝融入 Bash 自动化脚本！

下面是一份带完整注释的自动化调试脚本 `solve_gdb_lab.sh`：

```bash
#!/usr/bin/env bash
# 文件名：solve_gdb_lab.sh
# 用途：以非交互批处理方式自动在 GDB 中绕过 sleep(100000) 并提取解码结果
set -euo pipefail

TARGET="./gdb_drive_lab"

# 1. 基础校验：确认目标文件存在且可执行
if [[ ! -x "$TARGET" ]]; then
    echo "[-] Target binary not found or not executable: $TARGET"
    exit 1
fi

# 2. 使用 gdb -q -batch 依次自动执行：
#    - 切换 Intel 语法
#    - 在 call sleep@plt (<main+126>) 下断点
#    - 启动程序并命中断点
#    - 将传给 sleep 的第 1 参数 EDI 改写为 0 秒
#    - 继续运行至结束，并用 grep 过滤出目标输出行
gdb -q -batch \
    -ex "set disassembly-flavor intel" \
    -ex "break *(main+126)" \
    -ex "run" \
    -ex "set \$edi = 0" \
    -ex "continue" \
    "$TARGET" | grep --color=never "^\[+\]"
```

运行效果：

```bash
chmod +x solve_gdb_lab.sh
./solve_gdb_lab.sh
# 实测输出：
# [+] Result: LAB_OK{gdb_jump_bypass_sleep}
```

> [!TIP]
> **逆向视角衔接：从动态绕过到软件安全防御启示**
> 1. **临时绕过 vs. 永久修改**：GDB 中的 `jump` / `set $rip` / `set $edi` 只改变**当前内存中的进程镜像**，磁盘上的原 ELF 文件毫发无损；如果你想让程序“以后每次直接双击都不再休眠”，下一阶段我们会学习用 Ghidra 或二进制补丁把这 5 个字节 `e8 39 fe ff ff` 永久覆写成 5 个 `0x90`（`NOP` 空指令）。
> 2. **软件安全与防御启示**：本课亲手验证了一个最基本的软件安全公理——**运行在用户可控主机上的本地控制流（休眠、倒计时、本地密码校验、授权开关）绝不能作为安全信任边界**。因为只要攻击者或分析者能附加调试器，就可以任意改写 `$rip` 与参数寄存器。因此，关键权限判断与敏感密钥管理必须托管在受信任的服务端，客户端二进制代码只应视为“完全透明的公开代码”。

---

## 课后动手小练习

### 练习 1：用 `x/s` 在解码函数返回瞬间直接检查栈内存

在 `gdb_drive_lab` 中，如果把断点设在 `call decode_banner` **之后**的那条指令 `<main+150>`（即 `lea rax, [rbp-0x30]`），请在绕过 `sleep` 并命中该断点后，不让程序继续调用 `printf`，直接用 GDB 内存查看命令打印出解码后的字符串内容。

<details>
<summary>点击查看参考答案与解析</summary>

1. **完整 GDB 交互命令**：
   ```gdb
   (gdb) set disassembly-flavor intel
   (gdb) break *(main+126)
   (gdb) break *(main+150)
   (gdb) run
   (gdb) set $edi = 0
   (gdb) continue
   # 此时停在 <main+150>，encoded 缓冲区已由 decode_banner 就地解码完毕
   (gdb) x/s $rbp-0x30
   ```
2. **原理解析**：
   - `x/s 地址` 是 GDB 中按 C 空字符结尾字符串格式（String）读取内存的常用命令；
   - 由 `disassemble main` 可知，局部变量数组 `encoded` 位于栈帧偏移 `[rbp-0x30]` 处，当 `<main+145>` 处的 `call decode_banner` 返回后，这片栈内存已被就地异或还原为明文，因此 `x/s $rbp-0x30` 会直接显示 `"LAB_OK{gdb_jump_bypass_sleep}"`。
   - 这种**“在解密函数返回后直接 dump 内存”**的手法，在真实恶意软件配置提取与脱壳分析中极其常用！

</details>

### 练习 2：理解 `set $rip` 中的寄存器表达式与 `nexti` / `stepi` 的区别

在停在 `<main+126>`（`call sleep@plt`）时，思考以下两个问题并上机验证：
1. 如果此刻直接输入 `nexti`（单步步过）而不是 `set $rip = $rip + 5`，程序会跳过 `sleep(100000)` 吗？为什么？
2. 如果你停在 `<main+145>`（`call decode_banner`），想钻进 `decode_banner` 内部逐条看它如何做异或循环，应该用 `nexti`（`ni`）还是 `stepi`（`si`）？

<details>
<summary>点击查看参考答案与解析</summary>

1. **关于 `nexti` 与 `call sleep@plt`**：
   - **不会跳过执行，程序依然会卡死 100000 秒！**
   - 因为 `nexti`（步过 / Step Over）的本质是在 `call` 的下一条指令 `<main+131>` 处默默插一个临时断点，然后**照常放行让 CPU 真正执行完 `sleep(100000)`**，等它返回后再暂停。它只是“不进函数内部单步”，而不是“不执行这个函数”。只有 `jump`、`set $rip` 或改 `$edi=0` 才会真正绕过耗时等待。
2. **关于进入 `decode_banner` 内部**：
   - 应使用 **`stepi`（简写 `si`，单步步入 / Step Into）**，它会跟随 `call` 指令进入 `decode_banner` 的第 1 条指令；
   - 进入后如果想提前结束观察并回到 `main` 中的 `<main+150>`，可以执行 **`finish`** 命令（运行至当前函数返回并打印返回值）。

</details>

### 练习 3：将本课方法迁移回 PicoCTF 2022 官方靶场 `gdb-test-drive`

登录 [picoCTF](https://play.picoctf.org/) 练习场搜索 `GDB Test Drive`，下载官方题目二进制文件 `gdbme`，严格按照本课学到的“静态侦察 → `set disassembly-flavor intel` → `disassemble main` → 找 `sleep` 偏移 → `break` + `run` + `jump`（或 `set $edi = 0`）”独立走通一遍，并对比官方二进制与本课本地实验在函数名、偏移数值及 `sleep` 参数上的异同。

<details>
<summary>点击查看参考答案与解析</summary>

1. **标准独立复现核对清单**：
   - 先用 `chmod +x gdbme && file gdbme` 确认架构与权限，切勿直接运行；
   - 进入 `gdb -q ./gdbme` 后先执行 `set disassembly-flavor intel` 与 `disassemble main`；
   - 在 `main` 的汇编列表中定位 `call <sleep@plt>` 所在的 `<main+偏移A>` 与紧随其后的下一条指令 `<main+偏移B>`（注意：不同编译器与不同程序的偏移数字完全不同，**绝对不要死记本课的 `+121`/`+131`，必须以你亲眼看到的反汇编偏移为准**）；
   - 执行 `break *(main+偏移A)` → `run` → `jump *(main+偏移B)`（或 `set $edi = 0` 后 `continue`），即可看到程序自动调用其内部解密函数并打印官方 Flag。

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[为逆向与 CTF 分析编写工程化 Bash 脚本](./02-write-bash-scripts-for-ctf-solutions-picoctf-08-file-run1.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[Python 源码逆向与打补丁实战：拆解 XOR 解密与跳过验证逻辑](./04-modifying-python-code-picoctf-2022-18-patchme-py.md)

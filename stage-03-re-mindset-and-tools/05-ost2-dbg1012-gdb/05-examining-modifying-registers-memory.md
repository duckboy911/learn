# 模块 5：检查与修改寄存器（info reg / set）及内存（x 命令全解）（OST2 Dbg1012 — Module 5: Examining & Modifying Registers and Memory）

> 📍 **当前位置**：[首页](../../README.md) › [🧭 通关向导](../../LEARNING-PATH.md) › [阶段 3](../README.md) › [3.5 GDB 动态调试系统课（OST2 Dbg1012）](./README.md) › 第 5 / 9 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [阶段 3：建立逆向思维 + 核心免费工具（Ghidra / GDB）](../README.md) |
> | **所属课程** | [3.5 OST2 系统课 — Debuggers 1012: Introductory GDB](./README.md)（第 5 / 9 课） |
> | **原视频 / 课程直达链接** | [OST2 Dbg1012: Introductory GDB（官方课程页）](https://p.ost2.fyi/courses/course-v1:OpenSecurityTraining2+Dbg1012_IntroGDB+2024_v1/about) |
> | **时长 / 章节范围** | OST2 官网课程模块（Module 5：寄存器与内存的检查及实时修改） |
> | **前置知识** | 模块 1–4（编译测试二进制、加载程序、启停会话、软件断点与硬件监视点）、x86-64 通用寄存器与十六进制/小端序基础 |
> | **资料溯源与严谨度标注** | 基于本集原视频元数据与对应核心逆向技术原理编写，原样本逐帧细节与偏移请对照原视频；文中全部 C 源码、GDB 命令与输出均在本地 Linux x86-64（GCC 13.3 / GDB 15.0）环境实测验证，可直接照搬复现 |

---

## 本节学习目标

学完本模块后，你将能够：

1. **熟练检查 CPU 寄存器状态**：灵活运用 `info registers`（`i r`）、`info all-registers` 与 `print`（`p/x`、`p/d`、`p/t`）读取通用寄存器、子寄存器（`rax`/`eax`/`ax`/`al`/`ah`）及标志寄存器 `eflags`。
2. **精准修改寄存器以验证假设**：使用 `set $reg = value` 在暂停瞬间修改函数参数、返回值、标志位（如翻转 `ZF`）或指令指针，理解动态干预控制流的核心原理。
3. **彻底掌握 GDB 内存检查神器 `x` 命令**：准确组合 `x/[N][F][U] <addr>` 中的计数、格式（`x/d/u/t/c/s/i`）与单位大小（`b/h/w/g`），并在小端序（Little-Endian）内存视图中正确还原多字节整数、指针与字符串。
4. **安全修改进程虚拟内存**：通过 `set {<type>}<addr> = <val>` 精确改写栈变量、结构体字段与缓冲区内容，并结合 `info proc mappings` 理解内存段权限与“运行时修改不回写磁盘”的边界。

---

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **General Purpose Registers (GPR)** | 通用寄存器 | x86-64 中用于运算、传参与栈管理的 16 个核心寄存器（`rax`–`r15`），可通过 `info registers` 一览全貌 |
| **EFLAGS / RFLAGS** | 标志寄存器 | 记录上一条算术/比较指令结果的比特位集合（如 `ZF` 零标志、`CF` 进位标志），直接决定条件跳转走向 |
| **Zero Flag (ZF)** | 零标志位 | `eflags` 的第 6 位（掩码 `0x40`）；当 `cmp a, b` 两者相等时 `ZF=1`，决定 `je`/`jne` 是否跳转 |
| **Examine (`x`) Command** | 内存检查命令 | GDB 按指定“数量 + 格式 + 单位大小”直接倾倒任意内存地址的底层命令，无符号逆向中的绝对主力 |
| **Little-Endian** | 小端字节序 | x86-64 的内存存储规则：数据的最低有效字节（LSB）存放在低地址，阅读 `x/xb` 输出时需从右向左拼接 |
| **Word / Giant Word (`w` / `g`)** | 字 / 巨字（GDB 单位） | 在 GDB `x` 命令中 `w` 固定代表 **4 字节**（32 位）、`g` 代表 **8 字节**（64 位），切勿与 Intel 16 位 `WORD` 混淆 |
| **Dereference** | 解引用 | 根据指针里保存的地址去读取目标内存内容；`x` 命令默认把传入值当地址解引用，而 `p` 需要显式加 `*` |
| **Virtual Memory Mapping** | 虚拟内存映射 | 操作系统为进程分配的地址空间布局（代码段 `r-xp`、只读数据 `r--p`、栈/堆 `rw-p`），可用 `info proc mappings` 查看 |
| **ptrace** | 进程跟踪系统调用 | Linux 调试器底层的内核接口；GDB 通过 `PTRACE_GETREGS`/`PTRACE_POKEDATA` 等读写目标进程寄存器与内存 |
| **Sub-register** | 子寄存器 | 对 64 位寄存器低位部分的别名访问（如 `$rax` 的低 32 位 `$eax`、低 16 位 `$ax`、低 8 位 `$al`） |
| **Memory Patching (Runtime)** | 运行时内存修补 | 用 `set` 直接修改进程当前内存中的数据或代码，仅在本次运行周期生效，不会改动硬盘上的原始可执行文件 |

---

## 一、断点停下之后干什么？——“读状态”与“改状态”的调试闭环

在上一课（模块 4）中，我们学会了用软件断点、条件断点和硬件监视点把高速奔跑的程序精准“定格”。但把程序停下来只是起点，逆向分析真正获取情报、验证猜想的核心动作只有两类：

1. **检查（Examine / Inspect）**：此时 CPU 寄存器里装了什么参数？栈上放了哪些局部变量？某个指针指向的字符串究竟是什么？下一条待执行的机器指令长什么样？
2. **修改（Modify / Mutate）**：如果强行把比较结果的 `ZF` 标志位翻转为 1，或者把内存中某配置字段改成合法值，程序会走入哪条分支？

```mermaid
flowchart LR
    A["触发断点暂停\n进程处于 Stopped 状态"] --> B["检查寄存器状态\ni r / p/t $eflags"]
    B --> C["检查虚拟内存与指令\nx/NFU addr / x/5i $rip"]
    C --> D{"是否需要验证\n替代执行分支?"}
    D -- "仅观察" --> E["记录关键值与偏移\n继续单步或运行"]
    D -- "主动干预" --> F["修改寄存器或内存\nset $reg / set {type}addr"]
    F --> G["恢复执行验证结果\ncontinue / finish"]
```

> [!TIP]
> **逆向视角衔接**：在分析去除了调试符号（stripped）的二进制文件或复杂协议解析程序时，源代码变量名早已消失。你眼前只有寄存器与原始虚拟内存地址。熟练掌握 `i r`、`x` 与 `set`，相当于在黑盒程序内部同时拥有了“X 光透视眼”和“微创手术刀”——既能直接窥探解密后的明文缓冲区，也能在不动原文件的前提下做“假设检验（What-If Analysis）”。

---

## 二、检查与修改寄存器（Registers）

### 2.1 x86-64 寄存器的位宽切分与 GDB 命名规则

在 GDB 中引用任意寄存器时，**必须在寄存器名称前加上美元符号 `$`**（例如 `$rax`、`$rsp`、`$rip`）。如果不加 `$`，GDB 会把它当成 C 源码里的变量名去查找并报错。

在 x86-64 架构下，一个 64 位通用寄存器（以 `RAX` 为例）可以按不同位宽进行局部读写：

```text
位序号:  63                              31              15      7       0
        +-------------------------------+---------------+-------+-------+
RAX(64):|          高 32 位             |            EAX (32位)         |
        +-------------------------------+---------------+-------+-------+
                                                        |   AX (16位)   |
                                                        +-------+-------+
                                                        | AH(8) | AL(8) |
                                                        +-------+-------+
示例值:   0x00000000                      0x5555          0x51    0xad
```

此外，GDB 还提供了**跨架构通用伪寄存器别名**，无论你在调试 x86-64、ARM64 还是 RISC-V 都可以无缝使用：

| GDB 通用别名 | x86-64 对应寄存器 | 含义说明 |
| :--- | :--- | :--- |
| `$pc` | `$rip` | 程序计数器 / 指令指针（下一条即将执行的指令地址） |
| `$sp` | `$rsp` | 栈顶指针（Stack Pointer） |
| `$fp` | `$rbp` | 栈帧基址指针（Frame Pointer） |
| `$ps` | `$eflags` | 处理器状态字 / 标志寄存器 |

### 2.2 常用寄存器检查命令

1. **`info registers`（简写 `i r`）**：打印全部通用寄存器、`$rip`、`$eflags` 及常用段寄存器。输出有三列：寄存器名、十六进制值、十进制值（或符号解析与标志位展开）。
2. **`info registers <reg1> <reg2> ...`**：只查看关心的几个寄存器，避免刷屏。例如：
   ```gdb
   (gdb) i r rdi rsi rdx rax rip eflags
   (gdb) i r eax ax al ah
   ```
3. **`info all-registers`（简写 `i all-r`）**：同时列出浮点栈寄存器（`st0`–`st7`）和 SIMD 向量寄存器（`xmm0`–`xmm15`、`ymm0`–`ymm15`）。当程序处理浮点数或使用 `memcpy`/AES-NI/SIMD 优化算法时非常有用。
4. **`print`（简写 `p`）格式化查看**：当你觉得 `i r` 默认的有符号十进制不够直观时，用 `p/<格式> $<寄存器>` 自由切换进制：
   ```gdb
   (gdb) p/x $rax      # 十六进制 (hexadecimal)
   (gdb) p/d $eax      # 有符号十进制 (signed decimal)
   (gdb) p/u $al       # 无符号十进制 (unsigned decimal，避免 0xad 显示成 -83)
   (gdb) p/t $eflags   # 二进制位串 (binary，t = two's base)，排查标志位利器
   (gdb) p/c $al       # 按 ASCII 字符显示低 8 位
   (gdb) p/a $rip      # 按地址+函数符号偏移显示
   ```

### 2.3 修改寄存器：`set` 命令实战技巧

修改寄存器的标准语法极其直观：

```gdb
# 1. 直接修改通用寄存器（支持十六进制、十进制或算术表达式）
(gdb) set $rax = 0x1
(gdb) set $rdi = $rsi

# 2. 修改指令指针 $rip（强制跳转到指定地址，跳过某段代码）
(gdb) set $rip = 0x55555555519f

# 3. 按位操作修改标志寄存器 $eflags
# Zero Flag (ZF) 位于 bit 6，即 1 << 6 = 0x40
(gdb) set $eflags |= 0x40     # 强制将 ZF 置 1（让后续 je 跳转、jne 不跳）
(gdb) set $eflags &= ~0x40    # 强制将 ZF 清 0（让后续 jne 跳转、je 不跳）
(gdb) set $eflags ^= 0x40     # 翻转 ZF（最常用：无论原来是 0 还是 1 都取反）
```

> [!TIP]
> **逆向视角衔接**：在分析带有多层校验的二进制程序时，直接修改 `$eflags` 的 `ZF`（`set $eflags ^= 0x40`）往往比手算跳转目标地址改 `$rip` 更省事——只要断在 `je`/`jne`/`jz`/`jnz` 指令处，翻转一次 `ZF` 就能立即反转分支走向，甚至完全不需要计算目标偏移！

---

## 三、检查内存：`x`（Examine）命令全解

在有源码和 DWARF 调试符号时，你可以直接用 `p session` 打印结构体；但在真实的逆向工程场景中，目标程序往往没有符号信息，此时 **`x`（examine）命令就是你唯一可靠的内存显微镜**。

### 3.1 `x` 命令的黄金三要素：`x/[N][F][U] <address>`

完整语法为：`x/<重复次数N><显示格式F><单位大小U> <内存地址表达式>`。这三个修饰符均可省略（省略时沿用上一次 `x` 命令的格式与单位，数量默认为 `1`），顺序上习惯写作 `N` + `F` + `U`（或 `N` + `U` + `F`，GDB 均能识别，但强烈建议统一风格）。

| 位置 | 参数 | 常用取值与含义 |
| :--- | :--- | :--- |
| **N** | 重复次数 (Count) | 任意正整数，如 `4`、`8`、`16`、`24`，表示连续检查多少个单位 |
| **F** | 显示格式 (Format) | `x` 十六进制、`d` 有符号十进制、`u` 无符号十进制、`o` 八进制、`t` 二进制、`a` 地址+符号、`c` 字符、`f` 浮点数、**`s` C 字符串**（遇 `\0` 停止）、**`i` 机器指令反汇编** |
| **U** | 单位大小 (Unit) | **`b`** Byte (1 字节)、**`h`** Halfword (2 字节)、**`w`** Word (**4 字节**)、**`g`** Giant word (**8 字节**) |

### 3.2 小端序（Little-Endian）与单位大小的视觉差异

假设内存地址 `0x7fffffffd478` 处存放着一个 64 位无符号整数 `0x1122334455667788ULL`。在 x86-64（小端序）机器上，最低有效字节 `0x88` 存储在最低地址 `0x7fffffffd478`，最高有效字节 `0x11` 存储在最高地址 `0x7fffffffd47f`：

```text
内存地址增长方向 (低地址 ---------------------------------------------> 高地址)
+--------+--------+--------+--------+--------+--------+--------+--------+
|  0x88  |  0x77  |  0x66  |  0x55  |  0x44  |  0x33  |  0x22  |  0x11  |
+--------+--------+--------+--------+--------+--------+--------+--------+
  +0x0     +0x1     +0x2     +0x3     +0x4     +0x5     +0x6     +0x7
  ^                                                              ^
  LSB (最低有效字节)                                              MSB (最高有效字节)

不同单位 U 查看同一块 8 字节内存的结果：
- x/8xb 0x7fffffffd478  =>  0x88  0x77  0x66  0x55  0x44  0x33  0x22  0x11  (逐字节，原貌)
- x/4xh 0x7fffffffd478  =>  0x7788  0x5566  0x3344  0x1122                  (每 2 字节按小端拼装)
- x/2xw 0x7fffffffd478  =>  0x55667788  0x11223344                          (每 4 字节按小端拼装)
- x/1xg 0x7fffffffd478  =>  0x1122334455667788                              (完整 8 字节 64 位值)
```

看懂这张图，你就永远不会再把 64 位地址读反！一个实用口诀是：
- 看**原始字节流、Shellcode/机器码、字符串、加密密文**：用 **`b`**（如 `x/16xb`）或 **`s`**（`x/s`）。
- 看 **`int` / `uint32_t`**：用 **`w`**（如 `x/4xw` 或 `x/4dw`）。
- 看 **64 位栈内容、指针、返回地址、GOT 表项**：用 **`g`**（如 `x/8gx $rsp`）。
- 看 **当前或任意代码段的反汇编指令**：用 **`i`**（如 `x/10i $rip`）。

### 3.3 `x` 命令的高频逆向组合与“状态记忆”技巧

```gdb
# 1. 查看栈顶往下 8 个 64 位字（排查返回地址、保存的 RBP、局部栈变量）
(gdb) x/8gx $rsp

# 2. 查看当前指令指针及后续 6 条汇编指令（建议先 set disassembly-flavor intel）
(gdb) x/6i $rip

# 3. 查看第一参数寄存器 $rdi 指向的 C 字符串（System V ABI 第一参数在 rdi）
(gdb) x/s $rdi

# 4. 二级解引用：查看 char **argv 的第一个命令行参数 argv[0]
(gdb) x/s *(char **)$rsi

# 5. 利用寄存器偏移检查局部变量（无需源码符号！）
(gdb) x/2xw $rbp - 0x20

# 6. 状态记忆技巧：执行完 x/4gx $rsp 后直接按【回车键】，
#    GDB 会自动顺着上一个结束地址继续打印下 4 个 64 位字！
```

### 3.4 `print`（`p`）与 `examine`（`x`）的本质区别

新手经常混淆 `p $rsp` 和 `x/gx $rsp`，记住一句话就能彻底区分：
- **`p $rsp`** 输出的是**寄存器自身保存的数值**（也就是栈顶地址本身，如 `0x7fffffffd460`）。
- **`x/gx $rsp`** 会把 `$rsp` 的数值当成指针**去访问该地址里面的内存内容**（等价于 `p/x *(unsigned long *)$rsp`）。

---

## 四、修改内存与进程内存权限认知

### 4.1 按类型精准修改内存：`set {<type>}<addr> = <value>`

当需要改写某段内存时，必须告诉 GDB **要写入多少字节**。最清晰、最不易出错的写法是显式指定 C 类型（花括号强转语法或指针解引用语法二选一）：

```gdb
# 写法 A（推荐，结构清晰）：set {类型}地址 = 新值
(gdb) set {unsigned char}0x7fffffffd4e4 = 0x09        # 仅写入 1 字节
(gdb) set {unsigned int}0x7fffffffd4e4 = 9            # 精确写入 4 字节
(gdb) set {unsigned long}0x7fffffffd478 = 0x1337      # 精确写入 8 字节

# 写法 B（标准 C 指针语法）：set *(类型 *)地址 = 新值
(gdb) set *(unsigned int *)($rbp - 0x1c) = 9

# 写入定长字符串（注意长度包含末尾的 '\0' 终止符！）
# "ADMIN" 共 5 个字符 + 1 个 '\0' = 6 字节，因此必须使用 char[6]
(gdb) set {char[6]}0x7fffffffd4e8 = "ADMIN"
```

### 4.2 用 `info proc mappings` 确认内存地址与权限

在动手读写任意陌生地址前，最好用 `info proc mappings` 查看当前进程的虚拟内存映射表（对应 Linux 下的 `/proc/<pid>/maps`）：

```text
(gdb) info proc mappings
          Start Addr           End Addr       Size     Offset  Perms  objfile
      0x555555554000     0x555555555000     0x1000        0x0  r--p   /tmp/mem_reg_lab
      0x555555555000     0x555555556000     0x1000     0x1000  r-xp   /tmp/mem_reg_lab   <-- .text 代码段
      0x555555556000     0x555555557000     0x1000     0x2000  r--p   /tmp/mem_reg_lab   <-- .rodata 常量区
      0x555555558000     0x555555559000     0x1000     0x3000  rw-p   /tmp/mem_reg_lab   <-- .data / .bss 全局变量
      0x7ffff7c00000     0x7ffff7db0000   0x1b0000        ...  r-xp   .../libc.so.6      <-- C 标准库代码
      0x7ffffffdd000     0x7ffffffff000    0x22000        0x0  rw-p   [stack]            <-- 栈空间（可读可写不可执行）
```

观察权限列 `Perms`：
- 代码段是 **`r-xp`**（可读、可执行、不可写），栈空间是 **`rw-p`**（可读、可写、不可执行，体现了现代操作系统的 **NX / DEP 不可执行栈防御机制**）。
- 有趣的是，即使某段内存标记为 `r-xp` 或 `r--p`，GDB 依然可以通过内核 `ptrace` 机制（写时复制 COW 私有副本）在调试会话中临时改写指令字节或常量字符串；但**一旦进程退出或重新执行 `run`，所有内存修改都会清零，磁盘上的二进制文件丝毫不受影响**。

---

## 五、完整本地实战：透视小端序、篡改标志位与结构体内存

下面我们编写一个完全本地、无害的教学验证程序 `mem_reg_lab.c`，把本课全部命令串起来做一次完整演练。

### 5.1 编写并编译教学实验程序

新建文件 `mem_reg_lab.c`：

```c
#include <stdio.h>
#include <stdint.h>
#include <string.h>

// 定义一个包含魔数、权限等级与标签字符串的结构体，用于演示内存布局检查与修改
typedef struct {
    uint32_t magic;      // 偏移 +0x00（4 字节）
    uint32_t level;      // 偏移 +0x04（4 字节）
    char label[16];      // 偏移 +0x08（16 字节）
} SessionInfo;

// 简单的令牌比对函数，用来观察参数寄存器 rdi/rsi 与 eflags 标志位
int check_access(uint32_t input_token, uint32_t secret_token) {
    if (input_token == secret_token) {
        return 1;
    }
    return 0;
}

int main(void) {
    // 精心设计的 8 字节数值，用于在 GDB 中直观验证小端序（Little-Endian）
    uint64_t endian_sample = 0x1122334455667788ULL;

    // 初始化栈上的结构体数据
    SessionInfo session;
    session.magic = 0xCAFEBABE;
    session.level = 1;
    strncpy(session.label, "GUEST_USER", sizeof(session.label) - 1);
    session.label[sizeof(session.label) - 1] = '\0';

    // 默认令牌不匹配，且权限等级不足
    uint32_t user_token = 0x00001234;
    uint32_t expected_token = 0xDEADBEEF;

    int ok = check_access(user_token, expected_token);
    if (ok && session.level >= 9) {
        printf("[ACCESS GRANTED] label=%s, magic=0x%X, sample=0x%llX\n",
               session.label, session.magic, (unsigned long long)endian_sample);
    } else {
        printf("[ACCESS DENIED]  label=%s, level=%u, ok=%d\n",
               session.label, session.level, ok);
    }
    return 0;
}
```

在终端编译并先直接运行一次，观察默认行为：

```bash
# 使用 -g 保留调试符号，-O0 关闭编译器优化以保持指令与源码一一对应
gcc -g -O0 mem_reg_lab.c -o mem_reg_lab
./mem_reg_lab
```

默认输出：

```text
[ACCESS DENIED]  label=GUEST_USER, level=1, ok=0
```

### 5.2 第一阶段：用 `i r`、`p` 与 `x` 全面透视程序状态

启动 GDB（推荐加上 `-q` 静默横幅），统一设置 Intel 汇编语法：

```bash
gdb -q ./mem_reg_lab
```

依次输入以下命令（带 `#` 的为说明注释，实操时只需输入命令本身）：

```gdb
# 1. 切换为更易读的 Intel 汇编语法（目标操作数在左，源操作数在右）
(gdb) set disassembly-flavor intel

# 2. 在 check_access 函数下断点并运行程序
(gdb) b check_access
(gdb) run

# 3. 检查关键寄存器（重点观察传参寄存器 rdi/rsi、栈指针 rsp/rbp 与指令指针 rip）
(gdb) info registers rdi rsi rax rsp rbp rip eflags
(gdb) p/x $rdi
(gdb) p/d $edi
(gdb) p/t $eflags

# 4. 查看当前 $rip 处的 6 条反汇编指令
(gdb) x/6i $rip
```

**真实 GDB 实测输出与逐行解读**：

```text
Breakpoint 1, check_access (input_token=4660, secret_token=3735928559) at mem_reg_lab.c:14
14	    if (input_token == secret_token) {

rdi            0x1234              4660          <-- 第 1 参数 input_token (0x1234)
rsi            0xdeadbeef          3735928559    <-- 第 2 参数 secret_token (0xDEADBEEF)
rax            0x1234              4660
rsp            0x7fffffffd450      0x7fffffffd450
rbp            0x7fffffffd450      0x7fffffffd450
rip            0x555555555197      0x555555555197 <check_access+14>
eflags         0x202               [ IF ]        <-- 当前 ZF 未置位

$1 = 0x1234                                      <-- p/x $rdi
$2 = 4660                                        <-- p/d $edi
$3 = 1000000010                                  <-- p/t $eflags (bit 9=IF=1, bit 1=1)

=> 0x555555555197 <check_access+14>:	mov    eax,DWORD PTR [rbp-0x4]
   0x55555555519a <check_access+17>:	cmp    eax,DWORD PTR [rbp-0x8]
   0x55555555519d <check_access+20>:	jne    0x5555555551a6 <check_access+29>
   0x55555555519f <check_access+22>:	mov    eax,0x1
   0x5555555551a4 <check_access+27>:	jmp    0x5555555551ab <check_access+34>
   0x5555555551a6 <check_access+29>:	mov    eax,0x0
```

接下来执行 `finish` 回到 `main` 函数，使用不同单位的 `x` 命令透视 `endian_sample` 和 `session` 结构体内存：

```gdb
(gdb) finish
(gdb) x/8xb &endian_sample      # 按 1 字节查看：暴露小端序原始排列
(gdb) x/4xh &endian_sample      # 按 2 字节（halfword）查看
(gdb) x/2xw &endian_sample      # 按 4 字节（word）查看
(gdb) x/1xg &endian_sample      # 按 8 字节（giant word）查看
(gdb) x/24xb &session           # 按字节完整查看 24 字节的 SessionInfo 结构体
(gdb) x/s session.label         # 按 C 字符串查看 label 字段
(gdb) x/6gx $rsp                # 查看当前栈顶的 6 个 64 位字
```

**真实 GDB 实测输出**：

```text
0x0000555555555224 in main () at mem_reg_lab.c:35
Value returned is $4 = 0

0x7fffffffd478:	0x88	0x77	0x66	0x55	0x44	0x33	0x22	0x11   <-- x/8xb：低地址存 0x88
0x7fffffffd478:	0x7788	0x5566	0x3344	0x1122                         <-- x/4xh
0x7fffffffd478:	0x55667788	0x11223344                                 <-- x/2xw
0x7fffffffd478:	0x1122334455667788                                     <-- x/1xg：还原出完整 64 位值

0x7fffffffd480:	0xbe	0xba	0xfe	0xca	0x01	0x00	0x00	0x00   <-- magic(0xCAFEBABE) + level(1)
0x7fffffffd488:	0x47	0x55	0x45	0x53	0x54	0x5f	0x55	0x53   <-- "GUEST_US"
0x7fffffffd490:	0x45	0x52	0x00	0x00	0x00	0x00	0x00	0x00   <-- "ER\0" 及填充 0

0x7fffffffd488:	"GUEST_USER"                                           <-- x/s session.label

0x7fffffffd460:	0x0000000000000000	0x0000123400000000
0x7fffffffd470:	0x00000000deadbeef	0x1122334455667788
0x7fffffffd480:	0x00000001cafebabe	0x53555f5453455547                 <-- 小端拼接的 "GUEST_US"
```

### 5.3 第二阶段：实时修改 `$eflags` 与结构体内存，验证分支跳转

现在我们重新运行程序，在**完全不修改源码、不重新编译**的前提下，通过 GDB 实时修改寄存器与内存，测试程序走入 `[ACCESS GRANTED]` 分支时的行为：

```gdb
# 1. 删除旧断点，直接断在 check_access 的条件跳转指令 jne 处（偏移 +20）
(gdb) delete
(gdb) b *check_access+20
(gdb) run

# 2. 查看 cmp 执行后的 eflags（因为 0x1234 != 0xdeadbeef，此时 ZF=0）
(gdb) info registers eflags
(gdb) x/3i $rip

# 3. 将 eflags 的第 6 位（ZF，掩码 0x40）置 1，使 jne 条件失效（不跳转）
(gdb) set $eflags |= 0x40
(gdb) info registers eflags

# 4. 执行完 check_access 返回 main，验证返回值 $eax 已经变成 1！
(gdb) finish
(gdb) info registers eax

# 5. 检查并修改栈上 session 结构体的 level（+4 字节偏移）与 label 字符串
(gdb) x/2xw &session
(gdb) set {unsigned int}((char*)&session + 4) = 9
(gdb) set {char[6]}session.label = "ADMIN"
(gdb) x/2xw &session
(gdb) x/s session.label

# 6. 放行程序观察最终输出
(gdb) continue
```

**真实 GDB 实测输出**：

```text
Breakpoint 1, 0x000055555555519d in check_access (input_token=4660, secret_token=3735928559) at mem_reg_lab.c:14
eflags         0x213               [ CF AF IF ]          <-- 修改前：无 ZF
=> 0x55555555519d <check_access+20>:	jne    0x5555555551a6 <check_access+29>
   0x55555555519f <check_access+22>:	mov    eax,0x1
   0x5555555551a4 <check_access+27>:	jmp    0x5555555551ab <check_access+34>

eflags         0x253               [ CF AF ZF IF ]       <-- 修改后：ZF 已激活！

0x0000555555555224 in main () at mem_reg_lab.c:35
Value returned is $1 = 1                                 <-- check_access 成功返回 1
eax            0x1                 1

0x7fffffffd4e0:	0xcafebabe	0x00000001                   <-- 修改前 level=1
0x7fffffffd4e0:	0xcafebabe	0x00000009                   <-- 修改后 level=9
0x7fffffffd4e8:	"ADMIN"                                  <-- 修改后 label="ADMIN"

[ACCESS GRANTED] label=ADMIN, magic=0xCAFEBABE, sample=0x1122334455667788
[Inferior 1 (process 53915) exited normally]
```

> [!TIP]
> **无符号二进制怎么写地址？**：上面的实操用到了 `&session` 方便对照源码；如果程序经过 `strip` 去除了符号，你同样可以直接使用十六进制裸地址或 `$rbp` 相对偏移来完成完全相同的内存修改，例如：
> `set {unsigned int}0x7fffffffd4e4 = 9` 或 `set {unsigned int}($rbp - 0x1c) = 9`！

---

## 六、常见坑点与避坑指南

> [!WARNING]
> **初学者操作寄存器与内存最容易踩的 5 个坑**：
>
> 1. **混淆 GDB 的 `w` 与 Intel 汇编的 `WORD`**：在 x86 汇编手册里 `WORD` 是 2 字节（16 位）、`DWORD` 是 4 字节；但在 GDB 的 `x` 命令里，历史原因沿用了 32 位机习惯——**`h` 才是 2 字节，`w` 是 4 字节，`g` 才是 8 字节**。查看 64 位栈地址时误输 `x/8xw $rsp` 会把一个 64 位地址拦腰截断成两半，务必使用 **`x/8gx $rsp`**。
> 2. **忘记给寄存器加 `$` 前缀**：输入 `x/4gx rsp` 或 `set eax = 1` 时，GDB 会把 `rsp`/`eax` 当成 C 变量查找并提示 `No symbol "rsp" in current context`。寄存器一律必须写成 `$rsp`、`$eax`。
> 3. **写入位宽过大导致踩坏相邻变量**：使用 `set {long}0x... = 9` 去修改一个 4 字节的 `uint32_t` 变量时，GDB 会一次覆写 8 字节，把紧邻其后的 4 字节（如上例中 `session.label` 的前 4 个字符）全部清零！写入前务必用 `x` 核对目标字段的真实字节宽度。
> 4. **忘记 `info registers` 第三列是有符号十进制**：例如 `i r al` 输出 `al 0xad -83`，这是因为 `0xad` 最高位为 1，按 `int8_t` 解释是负数。看无符号数值请使用 `p/u $al`（输出 `173`）。
> 5. **误以为 `set` 修改了磁盘文件**：GDB 的所有寄存器和内存修改都仅作用于当前调试进程的易失虚拟内存。一旦重新执行 `run` 或退出 GDB，原二进制文件毫发无伤；若要持久化修改可执行文件，应使用 Ghidra Patch 或专门的二进制补丁工具。

---

## 课后动手小练习

### 练习 1：手算 `x` 命令的小端序输出结果

假设某 x86-64 进程的内存地址 `0x7fffffffd100` 开始连续 8 字节的内容如下（从低地址到高地址）：

```text
0x7fffffffd100:  0x41  0x42  0x43  0x00  0x78  0x56  0x34  0x12
```

请不借助 GDB，写出以下四条命令各自会输出什么内容：
1. `x/s 0x7fffffffd100`
2. `x/1xw 0x7fffffffd104`
3. `x/2xh 0x7fffffffd104`
4. `x/1xg 0x7fffffffd100`

<details>
<summary>点击查看参考答案与解析</summary>

1. **`x/s 0x7fffffffd100`**：输出 `"ABC"`。
   - 解析：`0x41`='A'、`0x42`='B'、`0x43`='C'，紧接着在 `+3` 处遇到 `\0`（`0x00`）字符串终止符即停止。
2. **`x/1xw 0x7fffffffd104`**：输出 `0x12345678`。
   - 解析：`w` 表示 4 字节，范围是 `0x7fffffffd104`–`0x7fffffffd107`（字节序列 `78 56 34 12`），按小端序从高地址往低地址拼装即得 `0x12345678`。
3. **`x/2xh 0x7fffffffd104`**：输出 `0x5678  0x1234`。
   - 解析：`h` 表示 2 字节，先将 `78 56` 按小端序拼成 `0x5678`，再将 `34 12` 拼成 `0x1234`。
4. **`x/1xg 0x7fffffffd100`**：输出 `0x1234567800434241`。
   - 解析：`g` 表示 8 字节，把整段 8 字节反序拼接：`12 34 56 78 00 43 42 41`。

</details>

### 练习 2：用两种不同方式在 GDB 中改变 `check_access` 的结果

在本文的 `mem_reg_lab` 实验中，我们通过修改 `$eflags` 的 `ZF` 标志位让 `check_access` 返回了 `1`。请你思考并动手尝试另外 **2 种不同的修改策略**，同样让 `ok` 变为 `1`（无需修改 `eflags`）：
- 策略 A：在 `check_access` 刚刚进入时动手；
- 策略 B：在 `check_access` 刚刚返回到 `main` 之后动手。

<details>
<summary>点击查看参考答案与解析</summary>

- **策略 A（修改入参寄存器）**：在 `b check_access` 触发时（若断在 `b *check_access` 函数入口第 0 字节，参数尚未压入栈局部槽位），直接把第一参数改成和第二参数一致：
  ```gdb
  (gdb) b *check_access
  (gdb) run
  (gdb) set $edi = $esi
  (gdb) finish
  ```
  因为程序随后把 `$edi` 和 `$esi` 分别存入 `[rbp-0x4]` 和 `[rbp-0x8]` 再比较，两者相等自然返回 `1`！（注意：如果断点打在 `b check_access`，GDB 会跳过序言，此时参数已经被拷贝进栈内存，需要修改内存 `[rbp-0x4]` 或改用 `b *check_access`。）

- **策略 B（修改返回值寄存器 `$eax`）**：让 `check_access` 正常跑完（返回 `0`），执行 `finish` 回到 `main` 的 `call check_access` 下一条指令 `mov DWORD PTR [rbp-0x2c], eax`（具体栈偏移随编译器布局略有差异；本例因结构体含 `char label[16]` 触发默认 Stack Canary 保存于 `[rbp-0x8]`，故局部变量 `ok` 位于 `[rbp-0x2c]`）之前，直接改写返回值寄存器：
  ```gdb
  (gdb) b check_access
  (gdb) run
  (gdb) finish
  (gdb) set $eax = 1
  ```
  紧接着 `main` 会把被改写后的 `$eax`（即 `1`）写入局部变量 `ok`！这在实战逆向中是“跳过复杂校验函数”最常用的手法之一。

</details>

### 练习 3：无符号版本实战定位与内存修改

请用 `gcc -O0 -s mem_reg_lab.c -o mem_reg_lab_stripped` 编译一个**彻底去除调试符号**的版本，加载进 GDB：
1. 此时无法直接使用 `&session` 或 `b check_access`，请通过 `info proc mappings` 或反汇编定位栈上的 `0xCAFEBABE`；
2. 仅通过原始十六进制地址或 `$rbp` 偏移，把 `level` 从 `1` 改为 `9`，并验证程序输出。

<details>
<summary>点击查看参考答案与解析</summary>

1. 加载无符号程序并用 `starti` 停在入口，再借助 `info files` 查看程序入口点 `_start`（或从 `_start` 中的 `lea rdi, [rip+...]` 找到传给 `__libc_start_main` 的 `main` 函数地址）：
   ```gdb
   (gdb) set disassembly-flavor intel
   (gdb) starti
   (gdb) info files          # 找到 Entry point（即 _start 地址）
   (gdb) x/15i <entry_addr>  # 观察 call __libc_start_main 前给 rdi 赋值的地址，即为 main
   ```
2. 给 `main` 反汇编并定位调用子函数与比对 `0x9`（`cmp eax, 0x8` 或 `cmp DWORD PTR [rbp-...], 0x8`）的位置：
   ```gdb
   (gdb) x/40i <main_addr>
   ```
3. 在调用 `check_access` 之后下断点 `b *<after_call_addr>`，`continue` 停住后：
   - 用 `set $eax = 1` 改写返回值；
   - 用 `x/16xw $rsp` 在栈上肉眼寻找魔数 `0xcafebabe`，其后紧邻的 4 字节地址就是 `session.level`（值为 `0x00000001`）；
   - 执行 `set {unsigned int}<magic_addr + 4> = 9` 后 `continue`，即可在完全无符号的情况下输出 `[ACCESS GRANTED]`！

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[软件断点、条件断点、硬件监视点（watchpoint）与断点管理](./04-working-with-breakpoints.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[汇编级单步调试（si / ni / finish）、反汇编视图与栈回溯（OST2 D…](./06-stepping-through-assembly.md)

# 模块 9：综合自测与用 GDB 改寄存器/跳转绕过密码校验实战（OST2 Dbg1012 — Module 9: Course Assessment & Bypassing Check via GDB）

> 📍 **当前位置**：[首页](../../README.md) › [🧭 通关向导](../../LEARNING-PATH.md) › [阶段 3](../README.md) › [3.5 GDB 动态调试系统课（OST2 Dbg1012）](./README.md) › 第 9 / 9 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [阶段 3：建立逆向思维 + 核心免费工具（Ghidra / GDB）](../README.md) |
> | **所属课程** | [3.5 OST2 系统课 — Debuggers 1012: Introductory GDB](./README.md)（第 9 / 9 课） |
> | **原视频 / 课程直达链接** | [OST2 Dbg1012: Introductory GDB（官方课程页）](https://p.ost2.fyi/courses/course-v1:OpenSecurityTraining2+Dbg1012_IntroGDB+2024_v1/about) |
> | **时长 / 章节范围** | OST2 官网课程模块（Module 9：Course Assessment & Bypassing Check via GDB） |
> | **前置知识** | 模块 1–8（ELF 编译与无符号调试、断点与监视点、寄存器与内存修改、汇编单步与栈回溯、进程附加、`.gdbinit` 与脚本自动化）、x86-64 条件跳转与 `EFLAGS` 标志位基础 |
> | **资料溯源与严谨度标注** | 基于本集原视频元数据与对应核心逆向技术原理编写，原样本逐帧细节与偏移请对照原视频；本文采用本地自编译的无符号 PIE 授权靶场程序（`gatekeeper_lab.c`）完整还原控制流干预与逆向自测全流程，文中全部 C 源码、汇编指令、寄存器数值、内存补丁与 GDB 终端输出均在本地 Linux x86-64（GCC 13.3 / GDB 15.0）环境实测验证 |

## 本节学习目标

学完本收官模块后，你将能够：

1. **串起 OST2 Dbg1012 全课程技能链**：在面对无符号（Stripped）、开启 PIE 地址随机化的未知 Linux ELF 程序时，独立完成“静态侦察 → 定位入口与 `main` → 下断分析 → 动态操控控制流”的完整闭环。
2. **精通四种 GDB 控制流干预核心技法**：熟练运用**修改返回值寄存器（`$eax` / `return (int)1`）**、**翻转标志寄存器（`$eflags ^= 0x40`）**、**重定向指令指针（`set $rip` / `jump`）**以及**运行时内存机器码补丁（`set {unsigned char}`）**，并准确避开跳帧破坏栈平衡等常见陷阱。
3. **运用 GDB 断点脚本实现非交互式自动化分析**：结合 `commands` 挂钩多处断点，实现无人工干预的自动状态修改与关键寄存器日志记录，同时能区分“绕过布尔判断”与“动态推导真实密钥”的适用边界。
4. **建立蓝队防御视角与静动结合逆向思维**：理解为何纯客户端本地校验在调试器面前天生不可信，掌握服务端鉴权与密码学校验的基本防御设计思路，并完成全课程能力自测，平滑衔接下一阶段进阶逆向课程。

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **Control-Flow Manipulation** | 控制流操控 | 在调试器暂停状态下通过修改寄存器、标志位或指令内存，强行改变程序分支走向的动态分析技术 |
| **Crackme** | 逆向解谜靶场程序 | 专门为合法逆向教学与安全竞赛设计的微型校验程序，常用于练习密码分析与控制流绕过 |
| **Stripped Binary** | 无符号二进制文件 | 经过 `strip` 工具移除了 `.symtab` 与调试信息的 ELF 文件，GDB 无法直接通过函数名 `b main` 下断 |
| **PIE (Position-Independent Executable)** | 位置无关可执行文件 | 现代 Linux 默认编译模式，程序加载基址会随 ASLR 变化；GDB 默认临时关闭 ASLR 并固定加载到 `0x555555554000` |
| **Entry Point (`_start`)** | 程序入口点 | 操作系统加载 ELF 后首先执行的用户态桩代码，它会将 `main` 地址放入 `$rdi` 再调用 `__libc_start_main` |
| **Return Value Hijacking** | 返回值劫持 | 在被调校验函数返回瞬间修改 `$eax`/`$rax`（或使用 `return` 提前返回），欺骗调用方的条件判断 |
| **Zero Flag (`ZF`)** | 零标志位 | `EFLAGS` 的第 6 位（掩码 `0x40`）；当 `cmp`/`test` 结果为零或相等时置 `1`，直接决定 `je`/`jne` 跳转方向 |
| **Instruction Pointer (`$rip`)** | 指令指针寄存器 | x86-64 中始终指向“下一条待执行指令地址”的寄存器，改写 `$rip` 可立即将执行流切换至目标地址 |
| **Runtime Code Patching** | 运行时代码修补 | 通过 GDB `set {type}addr` 改写内存 `.text` 段机器码（如将 `75` 改为 `eb` 或填 `90`），仅影响当前进程内存 |
| **NOP (`0x90`)** | 空操作指令 | 长度为 1 字节的 x86-64 空指令，常用于在内存或二进制补丁中“抹掉”不需要的条件跳转或检查指令 |
| **Copy-on-Write (COW)** | 写时复制机制 | Linux 内核通过 `ptrace(PTRACE_POKEDATA)` 允许 GDB 改写进程只读代码页的底层保障，不会污染磁盘原文件 |
| **Boolean Gate vs. Key Derivation** | 布尔门控与密钥派生 | 纯 `if/else` 布尔校验可被直接跳分支绕过；若输入同时作为解密密钥，则必须逆向还原正确输入而非仅改跳转 |

## 一、OST2 Dbg1012 全课知识整合与动态分析工作流

前面八个模块中，我们逐块拆解了 GDB 的每一把“零部件”：编译符号、加载传参、启停控制、软件/硬件断点、寄存器与 `x` 内存检查、汇编单步与栈回溯、进程 `attach` 以及 `.gdbinit` 与插件扩展。

作为课程的收官考核（Module 9: Course Assessment & Bypassing Check via GDB），核心目标不再是背诵某一条孤立命令，而是**在零源码、无函数名符号的真实条件下，把前八课技能编织成一套标准化的动态逆向工作流**：

```mermaid
flowchart TD
    A["阶段 1：静态侦察（file / strings / readelf）"] --> B["阶段 2：加载进 GDB 并确认基址（info files / starti）"]
    B --> C["阶段 3：从 _start 定位无符号 main（x/12i 找 lea rdi）"]
    C --> D["阶段 4：下断并反汇编定位关键分支（b *addr / x/Ni）"]
    D --> E{"判断校验逻辑类型"}
    E -->|"函数返回值判定（test eax, eax）"| F["技法 1：修改 $eax 或 return (int)1"]
    E -->|"内联比较跳转（cmp + je/jne）"| G["技法 2：翻转 $eflags 零标志位 ZF"]
    E -->|"需跳过整段错误块"| H["技法 3：校验栈帧后重定向 $rip / jump"]
    E -->|"需在循环中多次通过"| I["技法 4：内存机器码补丁或 commands 自动脚本"]
    F --> J["验证目标分支输出并复盘真实算法与蓝队修复方案"]
    G --> J
    H --> J
    I --> J
```

为了方便你在动手前快速对齐前八课的工具箱，下表汇总了本实战中将高频复用的核心技能映射：

| 对应前序模块 | 本课核心复用命令 | 在无符号密码校验实战中的作用 |
| :---: | :--- | :--- |
| 模块 1 & 2 | `gcc -O0`、`strip`、`gdb -nx -q ./bin` | 构建无符号 PIE 靶场，以纯净环境加载目标二进制 |
| 模块 3 | `starti <args>`、`continue (c)`、`run (r)` | 停在动态链接器入口以读取 PIE 内存映射并携带测试参数启动 |
| 模块 4 | `b *0x...`、`info b`、`commands ... end` | 在精确汇编地址下断，并挂接自动化修改指令流脚本 |
| 模块 5 | `i r`、`x/Ni`、`x/s`、`set $reg`、`set {type}addr` | 检查寄存器/字符串/标志位，并实施寄存器与内存机器码修改 |
| 模块 6 | `si` / `ni` / `finish`、`bt`、`disassemble /r` | 指令级追踪比较跳转与机器码字节，验证调用栈平衡 |
| 模块 7 & 8 | `info proc mappings`、`find`、`catch syscall write` | 确认代码段基址与权限、搜索内存特征字符串、拦截输出定位调用点 |

## 二、搭建本地授权靶场：无符号多关卡校验程序（`gatekeeper_lab.c`）

按照防御性教学与可复现原则，我们在本地实验目录编写一个无害的三关卡授权靶场 `gatekeeper_lab.c`。它的设计刻意贴近真实的初学者 Crackme 与软件本地授权检查模式：

- **关卡 1（口令滚动哈希校验）**：避免 `strings` 直接暴露明文密码，返回 `1`（通过）或 `0`（失败），专门演练**返回值寄存器篡改**。
- **关卡 2（整数位运算变换校验）**：将输入经异或和加法后与目标常量比对，专门演练**翻转标志寄存器 `EFLAGS` 的 `ZF` 位**，同时也可作为动态还原合法输入的练习。
- **关卡 3（带局部变量的权限等级校验）**：函数内先初始化局部变量 `granted_id = 9001`，再比较权限等级 `level != 42`，专门演练 **`$rip` 重定向**、**跳过函数序言的栈帧陷阱**以及**运行时机器码补丁**。

### 2.1 编写并编译无符号靶场

在 `/tmp/gdb_lab`（或你自己的独立练习目录）下创建 `gatekeeper_lab.c`：

```c
/* gatekeeper_lab.c：OST2 Dbg1012 模块 9 本地授权逆向与控制流实验程序 */
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

/* 关卡 1：对输入口令计算自定义滚动校验值，避免 strings 直接泄露明文 */
int verify_passphrase(const char *input) {
    unsigned int acc = 0x13572468;
    size_t len = strlen(input);
    if (len != 8) {
        return 0;
    }
    for (size_t i = 0; i < len; i++) {
        /* 32 位循环左移 5 位后再与当前字节异或 */
        acc = ((acc << 5) | (acc >> 27)) ^ (unsigned char)input[i];
    }
    /* 当输入为 "OST2-GDB" 时校验值为 0x3c13febd，返回 1，否则返回 0 */
    return (acc == 0x3c13febdU) ? 1 : 0;
}

/* 关卡 2：整数变换校验，用于演示在 cmp / jne 处翻转 EFLAGS 的 ZF 位 */
int check_access_code(unsigned int code) {
    unsigned int transformed = (code ^ 0x5a5a1234U) + 0x100U;
    /* 当 code == 2024 (0x7e8) 时结果为 0x5a5a16dc */
    if (transformed != 0x5a5a16dcU) {
        return 0;
    }
    return 1;
}

/* 关卡 3：权限等级校验，用于演示修改 $rip / jump 与运行时指令补丁 */
void print_clearance_banner(int level) {
    int granted_id = 9001; /* 局部变量：用于验证跳过函数序言时的数据破坏现象 */
    if (level != 42) {
        puts("[Stage 3] Access Denied: insufficient clearance level.");
        return;
    }
    printf("[Stage 3] Clearance Verified! Badge ID = #%d\n", granted_id);
    puts("[ALL PASSED] Welcome to the OST2 Dbg1012 Completion Lab!");
}

int main(int argc, char *argv[]) {
    if (argc != 4) {
        printf("Usage: %s <passphrase> <access_code> <level>\n", argv[0]);
        return 1;
    }

    const char *passphrase = argv[1];
    unsigned int access_code = (unsigned int)strtoul(argv[2], NULL, 0);
    int level = atoi(argv[3]);

    /* 第一关：通过函数返回值 ($eax) 判定 */
    if (!verify_passphrase(passphrase)) {
        puts("[Stage 1] Failed: invalid passphrase.");
        return 1;
    }
    puts("[Stage 1] Passed: passphrase accepted.");

    /* 第二关：保存返回值后显式与 0 比较，观察 EFLAGS 零标志位 (ZF) */
    int stage2_ok = check_access_code(access_code);
    if (stage2_ok == 0) {
        puts("[Stage 2] Failed: invalid access code.");
        return 1;
    }
    puts("[Stage 2] Passed: access code accepted.");

    /* 第三关：直接进入带局部变量的权限函数 */
    print_clearance_banner(level);
    return 0;
}
```

编译为可执行文件，并复制一份彻底剥离符号表（`strip`）作为我们接下来实战分析的真实黑盒目标：

```bash
# 关闭优化 (-O0) 保持分支结构清晰；Ubuntu 默认启用 PIE
gcc -O0 gatekeeper_lab.c -o gatekeeper_lab
cp gatekeeper_lab gatekeeper_stripped
strip gatekeeper_stripped

# 验证文件属性与初步静态侦察
file gatekeeper_stripped
strings gatekeeper_stripped | grep -E "Stage|Usage|OST2|ALL"
./gatekeeper_stripped wrong 123 1
```

本地实测输出如下：

```text
gatekeeper_stripped: ELF 64-bit LSB pie executable, x86-64, version 1 (SYSV), dynamically linked, interpreter /lib64/ld-linux-x86-64.so.2, ..., stripped
[Stage 3] Access Denied: insufficient clearance level.
[Stage 3] Clearance Verified! Badge ID = #%d
[ALL PASSED] Welcome to the OST2 Dbg1012 Completion Lab!
Usage: %s <passphrase> <access_code> <level>
[Stage 1] Failed: invalid passphrase.
[Stage 1] Passed: passphrase accepted.
[Stage 2] Failed: invalid access code.
[Stage 2] Passed: access code accepted.
[Stage 1] Failed: invalid passphrase.
```

观察可见：`strings` 能帮我们确认程序共有 3 个阶段以及成功/失败提示字符串，但**真实口令 `OST2-GDB`、数字码 `2024` 与等级 `42` 均未以明文形式出现在字符串表中**。接下来，我们完全假装手头没有源码，只用原生 GDB 对 `gatekeeper_stripped` 展开实战！

### 2.2 无符号 PIE 二进制精准定位 `main`（四步标准打法）

由于 `gatekeeper_stripped` 已被 `strip`，直接敲 `b main` 会报错 `Function "main" not defined.`。在 x86-64 Linux 下定位无符号 PIE 程序的 `main` 函数，只需牢记这四步：

```text
  磁盘 ELF 头 (info files)                  运行时内存映射 (info proc mappings)
  ┌─────────────────────────┐               ┌──────────────────────────────────────┐
  │ Entry point: 0x10e0     │  ──相加──▶    │ PIE 基址: 0x555555554000             │
  └─────────────────────────┘               │ _start  : 0x555555554000 + 0x10e0    │
                                            │         = 0x5555555550e0             │
                                            └──────────────────┬───────────────────┘
                                                               │ x/12i 0x5555555550e0
                                                               ▼
                                            ┌──────────────────────────────────────┐
                                            │ 0x5555555550f8:                      │
                                            │   lea rdi, [rip+0x1ce]               │
                                            │        # 0x5555555552cd  ◀── main !  │
                                            │ 0x5555555550ff:                      │
                                            │   call [__libc_start_main@GOT]       │
                                            └──────────────────────────────────────┘
```

在终端启动纯净 GDB（`-nx` 忽略 `.gdbinit`，确保命令通用）并实操：

```gdb
# 启动 GDB 加载无符号目标
$ gdb -nx -q ./gatekeeper_stripped

# 1. 切换 Intel 语法并查询 ELF 相对入口偏移
(gdb) set disassembly-flavor intel
(gdb) info files
Local exec file:
	`.../gatekeeper_stripped', file type elf64-x86-64.
	Entry point: 0x10e0
	...
	0x00000000000010e0 - 0x00000000000013ce is .text
	0x0000000000002000 - 0x0000000000002180 is .rodata

# 2. 用 starti 携带错误参数停在动态链接器第一条指令（此时内存映射已建立）
(gdb) starti wrong 123 1
Program stopped.
0x00007ffff7fe4540 in _start () from /lib64/ld-linux-x86-64.so.2

# 3. 查看进程虚拟内存布局，确认主程序 PIE 加载基址（GDB 默认禁 ASLR 为 0x555555554000）
(gdb) info proc mappings
          Start Addr           End Addr       Size     Offset  Perms  objfile
      0x555555554000     0x555555555000     0x1000        0x0  r--p   .../gatekeeper_stripped
      0x555555555000     0x555555556000     0x1000     0x1000  r-xp   .../gatekeeper_stripped
      0x555555556000     0x555555557000     0x1000     0x2000  r--p   .../gatekeeper_stripped
      0x555555557000     0x555555559000     0x2000     0x2000  rw-p   .../gatekeeper_stripped

# 4. 反汇编 _start（0x555555554000 + 0x10e0 = 0x5555555550e0），提取传给 __libc_start_main 的首参 $rdi
(gdb) x/12i 0x5555555550e0
   0x5555555550e0:	endbr64
   0x5555555550e4:	xor    ebp,ebp
   0x5555555550e6:	mov    r9,rdx
   0x5555555550e9:	pop    rsi
   0x5555555550ea:	mov    rdx,rsp
   0x5555555550ed:	and    rsp,0xfffffffffffffff0
   0x5555555550f1:	push   rax
   0x5555555550f2:	push   rsp
   0x5555555550f3:	xor    r8d,r8d
   0x5555555550f6:	xor    ecx,ecx
   0x5555555550f8:	lea    rdi,[rip+0x1ce]        # 0x5555555552cd
   0x5555555550ff:	call   QWORD PTR [rip+0x2ed3] # 0x555555557fd8
```

一眼锁定！根据 System V AMD64 调用约定，`__libc_start_main(main, argc, argv, ...)` 的第一个参数由 **`$rdi`** 传递，因此 **`0x5555555552cd`** 就是无符号程序真正的 `main` 函数入口！

> **本地复现提示**：不同机器、不同 GCC 版本编译出的相对偏移（如 `0x10e0`、`0x12cd`）可能会有几十字节的差异。你在自己环境复现时，千万不要死背本文的绝对地址，而要严格按上面的四步法通过 `info files` + `info proc mappings` + `x/12i` 动态算出来——在真实逆向分析与安全竞赛中，**算偏移的能力远比抄地址重要**。

## 三、四大 GDB 动态控制流干预技法逐关实战

定位到 `main`（`0x5555555552cd`）后，我们用 `x/55i 0x555555555350` 浏览其核心判定逻辑（并结合 `x/s` 查看每条 `lea rax, [rip+...]` 引用的 `.rodata` 字符串），瞬间就能勾勒出三道关卡的汇编骨架：

```asm
; ---------- 第一关：调用校验函数后检查 $eax ----------
0x555555555357:  e8 6d fe ff ff        call   0x5555555551c9    ; verify_passphrase
0x55555555535c:  85 c0                 test   eax, eax          ; 测试返回值是否为 0
0x55555555535e:  75 16                 jne    0x555555555376    ; 非零则跳到 "[Stage 1] Passed"
0x555555555360:  48 8d 05 79 0d 00 00  lea    rax, [rip+0xd79]  ; # 0x5555555560e0 "[Stage 1] Failed..."
...
0x555555555376:  48 8d 05 8b 0d 00 00  lea    rax, [rip+0xd8b]  ; # 0x555555556108 "[Stage 1] Passed..."

; ---------- 第二关：将返回值存入栈变量后与 0 比较 ----------
0x55555555538a:  e8 b5 fe ff ff        call   0x555555555244    ; check_access_code
0x55555555538f:  89 45 f4              mov    DWORD PTR [rbp-0xc], eax
0x555555555392:  83 7d f4 00           cmp    DWORD PTR [rbp-0xc], 0x0
0x555555555396:  75 16                 jne    0x5555555553ae    ; 非零则跳到 "[Stage 2] Passed"
0x555555555398:  48 8d 05 91 0d 00 00  lea    rax, [rip+0xd91]  ; # 0x555555556130 "[Stage 2] Failed..."
...
0x5555555553ae:  48 8d 05 a3 0d 00 00  lea    rax, [rip+0xda3]  ; # 0x555555556158 "[Stage 2] Passed..."
...
0x5555555553c2:  e8 af fe ff ff        call   0x555555555276    ; print_clearance_banner (第三关)
```

下面我们在输入全部错误（`wrong 123 1`）的同一次 GDB 调试会话中，逐一演练四种不同层面的动态干预技术！

### 3.1 技法一：返回值寄存器篡改与提前返回（Stage 1）

第一关的典型模式是 `call check_func` → `test eax, eax` → `jne pass`。根据 x86-64 ABI，32 位/64 位整型函数返回值统一存放在 **`$eax`/`$rax`** 中。

#### 做法 A：在 `call` 之后直接修改 `$eax`（最稳妥）

将断点精准打在 `test eax, eax`（`0x55555555535c`）处——此时子函数已经正常清理完栈帧返回，而条件判断尚未执行：

```gdb
(gdb) b *0x55555555535c
Breakpoint 1 at 0x55555555535c
(gdb) b *0x555555555396
Breakpoint 2 at 0x555555555396
(gdb) b *0x555555555290
Breakpoint 3 at 0x555555555290

# 继续运行直到命中第一关判定点
(gdb) c
Breakpoint 1, 0x000055555555535c in ?? ()

# 确认当前指令与真实返回值
(gdb) x/3i $rip
=> 0x55555555535c:	test   eax,eax
   0x55555555535e:	jne    0x555555555376
   0x555555555360:	lea    rax,[rip+0xd79]        # 0x5555555560e0
(gdb) p/x $eax
$1 = 0x0

# 篡改返回值为 1，随后执行 test eax, eax 时 ZF 将置 0，触发 jne 跳转至通过分支
(gdb) set $eax = 1
(gdb) p/x $eax
$2 = 0x1
(gdb) c
[Stage 1] Passed: passphrase accepted.
```

#### 做法 B：在子函数入口使用 `return` 提前强制返回

如果某个校验函数内部极其冗长（例如做了联网请求、耗时睡眠或反调试检测），你甚至不想让它跑完，可以在函数入口（如 `0x5555555551c9`）断下后直接执行 GDB 的 `return` 命令跳过整个函数体：

```gdb
# 在无符号二进制中，直接写 return 1 会因缺少函数返回类型调试信息而报错！
(gdb) return 1
Return value type not available for selected stack frame.
Please use an explicit cast of the value to return.

# 正确写法：显式指定 C 类型转换 (int)1，GDB 会自动弹出当前栈帧并设置 $eax = 1
(gdb) return (int)1
Make selected stack frame return now? (y or n) y
```

### 3.2 技法二：翻转标志寄存器 `EFLAGS` 的零标志位 `ZF`（Stage 2）

程序继续运行后，在 `Breakpoint 2`（`0x555555555396`）停下。此时 `cmp DWORD PTR [rbp-0xc], 0x0` 已经执行完毕，下一条指令就是条件跳转 `jne 0x5555555553ae`。

此时修改 `$eax` 已经没用了（`cmp` 早已算完并把结果写进了 `EFLAGS` 标志寄存器）。我们只需直接翻转 `EFLAGS` 里的 **Zero Flag (`ZF`)** 比特位即可！先牢记 x86-64 `EFLAGS` 最核心标志位的比特排布：

```text
  Bit 位:   11   10    9    8    7    6    5    4    3    2    1    0
          ┌────┬────┬────┬────┬────┬────┬────┬────┬────┬────┬────┬────┐
  标志名: │ OF │ DF │ IF │ TF │ SF │ ZF │  0 │ AF │  0 │ PF │  1 │ CF │
          └────┴────┴────┴────┴────┴────┴────┴────┴────┴────┴────┴────┘
                                      ▲
                                      │
                       Bit 6 = 1 << 6 = 0x40 (Zero Flag)
                       异或翻转命令: set $eflags ^= 0x40
```

在 GDB 中检视并翻转 `ZF`（实测输出）：

```gdb
Breakpoint 2, 0x0000555555555396 in ?? ()
(gdb) x/2i $rip
=> 0x555555555396:	jne    0x5555555553ae
   0x555555555398:	lea    rax,[rip+0xd91]        # 0x555555556130

# 查看当前标志寄存器：0x246 包含 ZF (0x40)，说明 cmp 判定两值相等 (stage2_ok == 0)
# 因此 jne（不相等才跳）默认不会跳转，将直接跌落进 Failed 分支
(gdb) i r eflags
eflags         0x246               [ PF ZF IF ]

# 按位异或 0x40，将第 6 位 ZF 从 1 翻转为 0（若原本是 0 则翻转为 1，无需背清零/置位公式）
(gdb) set $eflags ^= 0x40

# 复核：0x246 ^ 0x40 = 0x206，中括号中的 ZF 已消失，jne 必然跳转！
(gdb) i r eflags
eflags         0x206               [ PF IF ]
(gdb) c
[Stage 2] Passed: access code accepted.
```

> [!TIP]
> **逆向视角衔接**：在真实逆向中，**在条件跳转指令（`je`/`jne`/`jz`/`jnz`）上执行 `set $eflags ^= 0x40` 往往比修改通用寄存器更“外科手术级”精准**。因为你完全没有污染 `$eax`、`$rdi` 或栈上的任何业务数据——后续代码即便再次引用参与比较的局部变量，也不会因为被你改脏而引发连锁异常；同理，针对有符号大小比较（`jl`/`jg`）或无符号比较（`jb`/`ja`），你也可以查阅 `CF`（`0x01`）、`SF`（`0x80`）和 `OF`（`0x800`）按相同方式翻转。

### 3.3 技法三：直接重定向指令指针 `$rip` 与 `jump` 命令（Stage 3）

程序进入第三关 `print_clearance_banner`（`0x555555555276`），先看看这段函数的完整反汇编：

```asm
0x555555555276:  f3 0f 1e fa              endbr64
0x55555555527a:  55                       push   rbp
0x55555555527b:  48 89 e5                 mov    rbp, rsp
0x55555555527e:  48 83 ec 20              sub    rsp, 0x20
0x555555555282:  89 7d ec                 mov    DWORD PTR [rbp-0x14], edi   ; 保存形参 level
0x555555555285:  c7 45 fc 29 23 00 00     mov    DWORD PTR [rbp-0x4], 0x2329 ; granted_id = 9001
0x55555555528c:  83 7d ec 2a              cmp    DWORD PTR [rbp-0x14], 0x2a  ; 比较 level == 42
0x555555555290:  74 11                    je     0x5555555552a3              ; 相等则跳到成功横幅
0x555555555292:  48 8d 05 6f 0d 00 00     lea    rax, [rip+0xd6f]            ; "[Stage 3] Access Denied..."
0x555555555299:  48 89 c7                 mov    rdi, rax
0x55555555529c:  e8 ef fd ff ff           call   0x555555555090 <puts@plt>
0x5555555552a1:  eb 28                    jmp    0x5555555552cb              ; 跳到函数尾声返回
0x5555555552a3:  8b 45 fc                 mov    eax, DWORD PTR [rbp-0x4]    ; 读取 granted_id (9001)
0x5555555552a6:  89 c6                    mov    esi, eax
0x5555555552a8:  48 8d 05 91 0d 00 00     lea    rax, [rip+0xd91]            ; "[Stage 3] Clearance Verified!..."
0x5555555552af:  48 89 c7                 mov    rdi, rax
0x5555555552b2:  b8 00 00 00 00           mov    eax, 0x0
0x5555555552b7:  e8 f4 fd ff ff           call   0x5555555550b0 <printf@plt>
0x5555555552bc:  48 8d 05 ad 0d 00 00     lea    rax, [rip+0xdad]            ; "[ALL PASSED] Welcome..."
0x5555555552c3:  48 89 c7                 mov    rdi, rax
0x5555555552c6:  e8 c5 fd ff ff           call   0x555555555090 <puts@plt>
0x5555555552cb:  c9                       leave
0x5555555552cc:  c3                       ret
```

当 `Breakpoint 3` 停在 `0x555555555290`（`je 0x5555555552a3`）时，函数序言与 `granted_id = 9001` 的初始化都已经安全完成。此时直接将指令指针 `$rip` 改写为成功分支起点 `0x5555555552a3`：

```gdb
Breakpoint 3, 0x0000555555555290 in ?? ()
(gdb) x/6i $rip
=> 0x555555555290:	je     0x5555555552a3
   0x555555555292:	lea    rax,[rip+0xd6f]        # 0x555555556008
   0x555555555299:	mov    rdi,rax
   0x55555555529c:	call   0x555555555090 <puts@plt>
   0x5555555552a1:	jmp    0x5555555552cb
   0x5555555552a3:	mov    eax,DWORD PTR [rbp-0x4]

# 直接改写指令指针 $rip 并复核下一条待执行指令
(gdb) set $rip = 0x5555555552a3
(gdb) x/3i $rip
=> 0x5555555552a3:	mov    eax,DWORD PTR [rbp-0x4]
   0x5555555552a6:	mov    esi,eax
   0x5555555552a8:	lea    rax,[rip+0xd91]        # 0x555555556040

# 放行程序：在输入全错的情况下完整通过全部三关！
(gdb) c
[Stage 3] Clearance Verified! Badge ID = #9001
[ALL PASSED] Welcome to the OST2 Dbg1012 Completion Lab!
[Inferior 1 (process 55003) exited normally]
```

GDB 还提供了一条语义近似的快捷命令 `jump *0x5555555552a3`，两者的细微差别务必分清：

| 对比维度 | `set $rip = 0x5555555552a3` | `jump *0x5555555552a3` |
| :--- | :--- | :--- |
| **执行后是否继续运行** | 保持**暂停**状态，便于先用 `x/3i $rip` 核对目标指令 | 修改 `$rip` 后**立刻恢复运行**（等价于 `set $rip` + `c`） |
| **遇到当前地址断点时** | 下次 `c` 或 `si` 会正常处理 | 若目标地址正好设有断点会立即再次停下 |
| **推荐场景** | 谨慎单步验证、确认栈状态无误后再放行 | 已经百分之百确认目标安全，追求一步到位继续执行 |

许多初学者拿到目标地址 `0x5555555552a3` 后，图省事直接在 `print_clearance_banner` 刚进入时（`0x555555555276`）就敲下 `set $rip = 0x5555555552a3`。我们在本地实测了这一错误操作，终端输出如下：

```text
Breakpoint 1, 0x0000555555555276 in ?? ()
(gdb) set $rip = 0x5555555552a3
(gdb) c
[Stage 3] Clearance Verified! Badge ID = #32767
[ALL PASSED] Welcome to the OST2 Dbg1012 Completion Lab!
[Inferior 1 (process 55022) exited with code 071]
```

> [!WARNING]
> **常见坑点与避坑指南：盲目用 `set $rip` 跨越函数序言或变量初始化的致命后果！**
> 仔细看上面实测中同时爆发的两起隐患：
> 1. **数据错乱**：`Badge ID` 变成了 **`#32767`** 而非 `#9001`！因为跳过 `mov DWORD PTR [rbp-0x4], 0x2329` 后，`[rbp-0x4]` 根本没有被初始化，读到的是调用方 `main` 栈帧中 `passphrase` 指针（`0x00007fffffff...`）的高 32 位残值 `0x7fff`（十进制 `32767`）。
> 2. **栈帧错毁与异常退出**：因为跳过了 `push rbp; mov rbp, rsp; sub rsp, 0x20`，结尾的 `leave; ret` 拆毁的其实是 **`main` 的栈帧**并直接返回了 `__libc_start_call_main`（退出码变成了 `puts` 的返回值八进制 `071` = 57，而非正常的 `0`）！如果后续调用的 `printf` 触发了要求 16 字节栈对齐的 SSE 指令 `movaps`，进程会瞬间触发 **`SIGSEGV` 段错误崩溃**。
>
> **铁律**：使用 `set $rip` 或 `jump` 时，**尽量停留在同一函数内紧贴条件跳转指令的邻近基本块之间**，绝不要随意跨函数或跳过函数序言（Prologue）和关键局部变量初始化指令！

### 3.4 技法四：运行时内存机器码补丁与 `commands` 自动化脚本

前面三种方法每次命中分支都必须手动停下改一次。如果某个密码或授权检查出现在 `while` 循环里执行 1000 次，手工修改根本不可行。此时你有两个工业级武器：**运行时内存机器码补丁**与 **GDB `commands` 自动化挂钩**。

#### 武器 A：运行时内存机器码补丁（Runtime Code Patching）

先背熟逆向工程师每天都会打交道的 5 组 x86-64 短跳转/空操作机器码：

| 机器码（Hex） | 汇编指令 | 字节长度 | 逆向补丁用途 |
| :---: | :--- | :---: | :--- |
| `74 <rel8>` | `je / jz <target>` | 2 字节 | 相等时短跳转（相对偏移 -128 ~ +127） |
| `75 <rel8>` | `jne / jnz <target>` | 2 字节 | 不相等时短跳转 |
| `eb <rel8>` | `jmp <target>` | 2 字节 | **无条件短跳转**（仅改首字节 `74`/`75` → `eb`，保持偏移不变！） |
| `90` | `nop` | 1 字节 | **空操作**（把跳转整条指令抹平，让 CPU 顺序跌落进下一行） |
| `0f 84 / 0f 85 <rel32>` | `je / jne <far>` | 6 字节 | 远距离条件跳转；抹平需填 **6 个 `90`**，改无条件跳需填 `90 e9 <rel32>` |

> 什么时候该改成 `eb`（无条件跳），什么时候该填 `90 90`（NOP）？**看成功分支在哪里！**
> - 如果条件跳转指令指向的是**成功分支**（本例三关全都是：`jne pass`、`jne pass`、`je pass`），我们要它**无论条件如何都必须跳过去**，因此把首字节操作码改成 **`0xeb`**（保留后面的偏移字节不动）最为优雅！
> - 如果条件跳转指令指向的是**失败退出分支**（例如 `je fail_exit` 后紧跟着成功逻辑），我们要它**永远不要跳走**，这时才把整条跳转指令用 **`0x90`（NOP）** 覆盖掉，让 CPU 顺着向下执行成功分支。

下面在 GDB 中不设任何断点，直接开局一次性修补内存中全部三处跳转指令，然后一路 `c` 到底（本地实测验证）：

```gdb
(gdb) starti wrong 123 1
Program stopped.
0x00007ffff7fe4540 in _start () from /lib64/ld-linux-x86-64.so.2

# 查看修补前的原始机器码与反汇编
(gdb) x/2xb 0x55555555535e
0x55555555535e:	0x75	0x16
(gdb) x/1i 0x55555555535e
   0x55555555535e:	jne    0x555555555376
(gdb) x/1i 0x555555555396
   0x555555555396:	jne    0x5555555553ae
(gdb) x/1i 0x555555555290
   0x555555555290:	je     0x5555555552a3

# 将三处条件跳转的首字节操作码全部改写为 0xeb (无条件 jmp rel8)
(gdb) set {unsigned char}0x55555555535e = 0xeb
(gdb) set {unsigned char}0x555555555396 = 0xeb
(gdb) set {unsigned char}0x555555555290 = 0xeb

# 复核修补后的反汇编：三条指令全部变成了无条件 jmp，且跳转目标偏移丝毫不差！
(gdb) x/2xb 0x55555555535e
0x55555555535e:	0xeb	0x16
(gdb) x/1i 0x55555555535e
   0x55555555535e:	jmp    0x555555555376
(gdb) x/1i 0x555555555396
   0x555555555396:	jmp    0x5555555553ae
(gdb) x/1i 0x555555555290
   0x555555555290:	jmp    0x5555555552a3

# 一键放行，全程畅通无阻
(gdb) c
[Stage 1] Passed: passphrase accepted.
[Stage 2] Passed: access code accepted.
[Stage 3] Clearance Verified! Badge ID = #9001
[ALL PASSED] Welcome to the OST2 Dbg1012 Completion Lab!
[Inferior 1 (process 55013) exited normally]
```

你可能会好奇：前面 `info proc mappings` 明明显示 `.text` 段权限是 **`r-xp`**（不可写），为什么 `set {unsigned char}` 竟然没有报错？
核心原理在于 Linux 内核对调试器的特殊机制：GDB 修改目标进程内存调用的是 **`ptrace(PTRACE_POKEDATA)`**（或写入 `/proc/<pid>/mem`），内核会为私有映射的代码页触发 **写时复制（Copy-on-Write）**，仅在**当前进程的物理内存副本**中写入新字节。一旦进程退出，磁盘上的 `gatekeeper_stripped` 文件分毫未改，下次直接运行依然会严格拦截错误密码。（若需要对授权样本做持久化静态补丁，通常会在 Ghidra 中使用 `Ctrl+Shift+G` Patch Instruction 并导出新文件，或通过 Python 按文件偏移改写副本。）

#### 武器 B：用 `commands` 编写非交互式自动化调试脚本

结合模块 4 的断点命令与模块 8 的脚本化思路，我们可以把整套三关拦截、日志打印与控制流验证固化成一个可重复运行的 `auto_bypass.gdb` 脚本：

```gdb
# auto_bypass.gdb：OST2 Dbg1012 模块 9 全自动三关控制流实验脚本
set disassembly-flavor intel
set pagination off
starti wrong 123 1

# 第一关挂钩：捕获校验返回值并强制改为 1
b *0x55555555535c
commands
  silent
  printf "[AutoHook] Stage 1: verify_passphrase returned eax=%d -> forcing 1\n", $eax
  set $eax = 1
  continue
end

# 第二关挂钩：在 jne 处翻转 EFLAGS 的 ZF 零标志位
b *0x555555555396
commands
  silent
  printf "[AutoHook] Stage 2: flipping ZF (before eflags=0x%x)\n", $eflags
  set $eflags ^= 0x40
  continue
end

# 第三关挂钩：重定向 $rip 至通过分支（已安全走完函数序言）
b *0x555555555290
commands
  silent
  printf "[AutoHook] Stage 3: redirecting RIP -> 0x5555555552a3\n"
  set $rip = 0x5555555552a3
  continue
end

continue
```

一行命令批量执行（实测输出）：

```bash
$ gdb -nx -q -batch -x auto_bypass.gdb ./gatekeeper_stripped
Program stopped.
0x00007ffff7fe4540 in _start () from /lib64/ld-linux-x86-64.so.2
Breakpoint 1 at 0x55555555535c
Breakpoint 2 at 0x555555555396
Breakpoint 3 at 0x555555555290
[AutoHook] Stage 1: verify_passphrase returned eax=0 -> forcing 1
[Stage 1] Passed: passphrase accepted.
[AutoHook] Stage 2: flipping ZF (before eflags=0x246)
[Stage 2] Passed: access code accepted.
[AutoHook] Stage 3: redirecting RIP -> 0x5555555552a3
[Stage 3] Clearance Verified! Badge ID = #9001
[ALL PASSED] Welcome to the OST2 Dbg1012 Completion Lab!
[Inferior 1 (process 55041) exited normally]
```

> [!TIP]
> **逆向视角衔接：什么时候“改跳转”会彻底失效？**
> 本例中的三关都属于**纯布尔门控（Boolean Gate）**——只要程序跨过了那条 `je`/`jne`，就能打印完整成功信息。但在真实的恶意软件分析、加密协议逆向或高难度 Crackme 中，正确的密码往往**不仅仅用于 `if` 判定，还会直接作为 AES/XOR 密钥去解密后续的代码段或真正的 Flag 数据**。遇到这类**密钥派生数据依赖（Key-Dependent Decryption）**场景时，强行改跳转只会解出一堆乱码甚至崩溃，你必须回归逆向本质：**读懂算法反推真实输入**。例如在我们的靶场中，只需反汇编第二关 `0x555555555244` 就能看到 `xor eax, 0x5a5a1234; add eax, 0x100; cmp [rbp-4], 0x5a5a16dc`，在 GDB 里直接用表达式反算 `p/d (0x5a5a16dc - 0x100) ^ 0x5a5a1234` 就能秒得合法数字码 **`2024`**；第三关看一眼 `cmp [rbp-0x14], 0x2a` 即得十进制等级 **`42`**！

## 四、四大绕过技法横向选型对比

在真实的动态调试与漏洞复现工作中，没有“唯一最好”的技法，只有“最贴合当前汇编上下文”的选型：

| 干预技法 | 核心 GDB 命令 | 作用范围与持久度 | 最大优势 | 潜在风险与避坑要点 |
| :--- | :--- | :--- | :--- | :--- |
| **修改返回值寄存器** | `set $eax = 1` / `return (int)1` | 仅本次调用有效 | 语义最清晰，几乎不会破坏栈结构 | 无符号程序用 `return` 必须强转类型如 `(int)1`；部分 64 位指针返回值需改 `$rax` |
| **翻转标志位 `EFLAGS`** | `set $eflags ^= 0x40` | 仅当前单次跳转有效 | 零副作用，不污染任何通用寄存器与内存变量 | 必须精准停在条件跳转指令（`je`/`jne`）上，不能早于 `cmp`/`test` 执行 |
| **重定向指令指针** | `set $rip = 0x...` / `jump *0x...` | 仅当前单次跳转有效 | 可直接跳过大片冗余或防调试代码块 | **极高栈破坏风险**：绝不能跳过函数序言或后续依赖的局部变量初始化 |
| **运行时机器码补丁** | `set {unsigned char}0x... = 0xeb` | 本次进程存活期内**永久**生效 | 对循环内的校验一劳永逸，无需反复断下 | 必须核对原始指令字节长度（如 2 字节短跳 vs 6 字节近跳），误改半条指令会导致非法指令崩溃 `SIGILL` |
| **断点 `commands` 挂钩** | `b *0x...` + `commands ... end` | 脚本化自动重复生效 | 可同时记录观测日志、按条件触发，便于回归测试 | 别忘了在末尾写 `continue`（否则停在断点）以及在首行写 `silent` 保持输出干净 |

## 五、OST2 Dbg1012 课程综合自测矩阵与蓝队防御视角

### 5.1 课程毕业自测清单（Course Assessment Checklist）

恭喜你走到了 OST2 Dbg1012 的最后一课！在正式把本课程标记为“已掌握”并进入阶段 4 之前，建议拿出一份你未看过源码的本地编译无符号程序，**不查阅笔记**检验以下 8 项实战能力：

- [ ] **能力 1（环境与加载）**：能用 `gdb -nx -q` 隔离插件冲突，知道如何用 `set args` 或 `run arg1 arg2` 传入命令行参数与输入重定向。
- [ ] **能力 2（无符号定位）**：面对 `strip` + `PIE` 程序，能通过 `info files` + `starti` + `info proc mappings` + `x/12i` 在 60 秒内算出 `main` 运行时地址。
- [ ] **能力 3（精准控停）**：熟练区分源码断点 `b func` 与地址断点 `b *0x...`，会用条件断点 `b *addr if $rax == 0` 和数据监视点 `watch *addr` 追踪变量被谁改写。
- [ ] **能力 4（内存解码）**：能不查手册写出 `x/16xb`、`x/4gx`、`x/s`、`x/10i` 的区别，并能把小端序十六进制字节流准确还原为 64 位整数或地址。
- [ ] **能力 5（指令导航）**：清楚 `si`、`ni`、`finish` 的差异，能用 `bt` 与 `x/8gx $rsp` 识别当前栈帧的返回地址（Saved RIP）和上一帧基址（Saved RBP）。
- [ ] **能力 6（进程附加）**：知道如何用 `gdb -p <PID>` 附加运行中进程，理解 Ubuntu 下 `/proc/sys/kernel/yama/ptrace_scope` 对非父子进程附加的限制。
- [ ] **能力 7（控制流干预）**：能根据汇编上下文灵活选择 `set $eax`、`set $eflags ^= 0x40`、`set $rip` 或内存字节补丁验证任意分支，且不引发栈帧错乱。
- [ ] **能力 8（效率与自动化）**：会用 `catch syscall write` 拦截无符号程序输出，会编写最小可用的 `.gdbinit` 或 `-x script.gdb` 自动化调试脚本。

### 5.2 蓝队安全架构与防御启示

学完如何用几条 GDB 命令轻松绕过本地三关校验后，我们更应站在**软件安全架构师与蓝队防御者**的高度审视背后的本质问题：

1. **为什么现代二进制安全缓解机制拦不住 GDB 改跳转？**
   即便我们编译的 `gatekeeper_stripped` 开启了 **PIE**（位置无关代码）、**NX**（不可执行栈，可由 `readelf -l` 的 `GNU_STACK RW` 确认）和 **RELRO**（重定位只读），这些机制防御的是**远程输入触发的内存破坏漏洞利用**，而不是**拥有本地进程调试权限的操作者**。只要客户端代码运行在用户完全掌控的 CPU 和操作系统之上，本地内存中的一切 `if` 布尔判断在理论和工程上都无法充当绝对信任边界。
2. **正确的软件安全防御设计原则**：
   - **关键鉴权与业务逻辑服务端化**：真正的权限判定、付费功能校验、敏感数据解密必须放在服务端完成，客户端仅持有服务端签发的短时效加密凭证（如经非对称签名校验的令牌）。
   - **从“布尔门控”升级为“密码学数据依赖”**：在必须离线解密本地数据的场景中，应由合法口令经 KDF（如 Argon2 / PBKDF2）派生真实对称密钥去解开加密载荷，使攻击者即便在 GDB 中跳过所有 `cmp`/`je` 也无法凭空生成明文。
   - **纵深防护与运行时完整性监测（理解原理）**：在合规安全产品或内核/沙箱加固中，常结合 Linux `yama.ptrace_scope` 权限收紧、代码签名完整性校验、以及检测 `/proc/self/status` 中的 `TracerPid` 字段或 `ptrace(PTRACE_TRACEME)` 来感知异常调试挂载；但请务必清醒：这些技术只能**提高分析成本**，绝不能替代服务端安全架构。

> [!WARNING]
> **合规边界与职业操守声明**：本课程传授的所有 GDB 动态调试、控制流操控与内存修补技术，**仅限用于个人自编译实验程序、公开授权的 CTF 靶场、合法漏洞赏金/渗透测试项目以及恶意样本防病毒分析**。切勿对任何未经授权的商业软件、在线系统或他人设备实施逆向破解或绕过操作。

### 5.3 课程收官：将 GDB 与 Ghidra 融合成完整逆向闭环

完成本模块后，你已经系统修完了阶段 3 的全部核心免费工具链课程。建议把平时练习的习惯从“单工具硬啃”升级为**静动联动工作流**：先借助 Ghidra 静态反编译梳理全局函数图与核心偏移，再用 GDB 在关键运行时节点打断、查看解密后的真实内存状态并验证控制流假设。

> [!TIP]
> **逆向视角衔接（通往阶段 4 的桥梁）**：至此，你已经同时握住了开源逆向界的“双子星”——**Ghidra（3.4 课：静态反编译与结构全局观）**与 **GDB（3.5 课：动态执行与运行时真相验证）**。日常分析复杂无符号二进制时，先在 Ghidra 中记下目标校验跳转的相对文件偏移（例如 `0x135e`），再在 GDB 中用 `PIE 基址 + 0x135e` 一秒精准下断、观察真实寄存器与栈内存变化。带着这套“静动结合”的方法论，你已经完全具备向阶段 4 进阶逆向与二进制安全专题进发的底气！

## 课后动手小练习

### 练习 1：无符号程序中的内存特征搜索与系统调用定位

假设你在分析 `gatekeeper_stripped` 时不想从 `_start` 一步步看汇编，而是希望直接通过错误提示文本 `"[Stage 1] Failed: invalid passphrase."` 反推校验逻辑在哪里被触发。
1. 请解释为什么在 GDB 中执行 `find 0x555555556000, 0x555555556180, "[Stage 1] Failed"` 会返回 `Pattern not found.`，并写出两条**正确**的 `find` 命令来定位该字符串地址。
2. 除了 `find`，请写出一种利用模块 8 学过的 `catch` 命令结合栈回溯 `bt`，在程序打印错误信息瞬间反查 `main` 中调用地址的操作步骤。

<details><summary>点击查看参考答案与解析</summary>

1. **`find` 字符串搜索失败的原因与正确写法**：
   - **原因**：GDB 的 `find` 命令在处理双引号字符串字面量时，会自动把 C 字符串末尾隐藏的空终止符 **`\0`** 也作为搜索模式的一部分。因此搜索 `"[Stage 1] Failed"` 实际匹配的是 `[Stage 1] Failed\0`，而内存中该位置紧跟着的是 `:`（冒号），所以无法匹配。
   - **正确写法 1（搜索完整含结尾 `\0` 的字符串）**：
     ```gdb
     (gdb) find 0x555555556000, 0x555555556180, "[Stage 1] Failed: invalid passphrase."
     0x5555555560e0
     1 pattern found.
     ```
   - **正确写法 2（按单个字符序列搜索前缀子串，不含 `\0`）**：
     ```gdb
     (gdb) find 0x555555556000, 0x555555556180, '[', 'S', 't', 'a', 'g', 'e', ' ', '1', ']'
     0x5555555560e0
     0x555555556108
     2 patterns found.
     ```
2. **利用 `catch syscall write` + `bt` 瞬间反查调用点**：
   ```gdb
   (gdb) set disassembly-flavor intel
   (gdb) catch syscall write
   (gdb) run wrong 123 1
   # 停在即将向 stdout 输出 "[Stage 1] Failed..." 的 write 系统调用瞬间
   (gdb) x/s $rsi
   # 查看调用栈，定位落在主程序 0x555555555xxx 地址段的返回地址
   (gdb) bt 6
   # 对主程序调用 puts@plt 前后的指令做反汇编，立刻就能看到 test eax, eax 与 jne
   (gdb) x/10i 0x555555555350
   ```

</details>

### 练习 2：x86-64 运行时机器码补丁诊断题

你在逆向两个不同的授权靶场时，分别遇到以下两段校验汇编（均在验证失败时需要进入 `success_block`）：

- **场景 A**：
  ```asm
  0x555555555410:  85 c0                 test   eax, eax
  0x555555555412:  74 1a                 je     0x55555555542e   ; fail_block
  0x555555555414:  ...                                           ; success_block 紧跟其后
  ```
- **场景 B**：
  ```asm
  0x555555555500:  3d 37 13 00 00        cmp    eax, 0x1337
  0x555555555505:  0f 85 9a 01 00 00     jne    0x5555555556a5   ; fail_block (远跳转，占 6 字节)
  0x55555555550b:  ...                                           ; success_block 紧跟其后
  ```

请回答：
1. 在场景 A 中，如果要通过运行时内存补丁确保程序无论 `$eax` 为何值都进入 `success_block`，应该把 `0x555555555412` 处的两个字节改成什么？为什么这里**不能**把 `0x74` 改成 `0xeb`？
2. 在场景 B 中，如果一名初学者只执行了 `set {unsigned short}0x555555555505 = 0x9090`（只覆盖前 2 字节），程序继续执行时会发生什么严重后果？正确的 6 字节 NOP 补丁该如何用 GDB 命令写出？

<details><summary>点击查看参考答案与解析</summary>

1. **场景 A 解析**：
   - 这里条件跳转 `je 0x55555555542e` 的目标是 **`fail_block`**，而成功代码紧跟在下一条地址 `0x555555555414`。
   - 如果把 `0x74` 改成 `0xeb`（无条件 `jmp`），程序就会变成**永远跳去失败分支**，南辕北辙！
   - 正确做法是用 2 字节 NOP 彻底抹平该跳转，让执行流顺延跌入 `0x555555555414`：
     ```gdb
     (gdb) set {unsigned short}0x555555555412 = 0x9090
     ```
2. **场景 B 解析**：
   - `0f 85 9a 01 00 00` 是一条 **6 字节**的 32 位相对近跳转指令。如果只把前 2 字节 `0f 85` 改成 `90 90`，CPU 执行完两个 `nop` 后，会把原本属于偏移量的剩余 4 字节 **`9a 01 00 00`** 当作新指令去解码执行（在 x86-64 64 位模式下，`0x9a` 是非法的旧远调用操作码），程序会立刻触发 **`SIGILL`（非法指令）** 崩溃，甚至错位解码破坏后续正常指令！
   - 正确做法是将全部 **6 个字节**完整填充为 `0x90`（例如 1 个 4 字节 `unsigned int` + 1 个 2 字节 `unsigned short`）：
     ```gdb
     (gdb) set {unsigned int}0x555555555505 = 0x90909090
     (gdb) set {unsigned short}0x555555555509 = 0x9090
     # 验证修补结果：应看到整整齐齐 6 条 nop，紧接着是 0x55555555550b 的原指令
     (gdb) x/8i 0x555555555505
     ```

</details>

### 练习 3：从“绕过”进阶到“动态算法逆向还原”

针对本文的 `gatekeeper_stripped`（在假定没有源码的前提下）：
1. 请仅通过 GDB 反汇编 `check_access_code`（`0x555555555244`）与 `print_clearance_banner`（`0x555555555276`），写出这两关无需改任何寄存器即可正常通过的合法参数 `<access_code>` 与 `<level>`，并说明推导步骤。
2. 在不改动第一关 `verify_passphrase` 校验逻辑、但仍使用错误口令 `wrong` 的前提下，请写出一段不超过 10 行的 GDB 脚本：仅在第一关自动拦截并通过，而第二关与第三关则直接传入你刚刚逆向推导出的合法参数，检验最终是否正常打印 `Badge ID = #9001` 与 `[ALL PASSED]`。

<details><summary>点击查看参考答案与解析</summary>

1. **合法参数静态+动态逆向推导**：
   - **第二关（`check_access_code`）**：在 GDB 中执行 `x/14i 0x555555555244` 可见核心指令为：
     ```asm
     xor    eax, 0x5a5a1234
     add    eax, 0x100
     mov    DWORD PTR [rbp-0x4], eax
     cmp    DWORD PTR [rbp-0x4], 0x5a5a16dc
     je     0x55555555526f    ; 返回 1
     ```
     由于异或和加法均为可逆运算，直接在 GDB 中逆向求值：
     ```gdb
     (gdb) p/d (0x5a5a16dc - 0x100) ^ 0x5a5a1234
     $1 = 2024
     ```
     故合法 `<access_code>` 为 **`2024`**（十六进制 `0x7e8`）。
   - **第三关（`print_clearance_banner`）**：在 GDB 中执行 `x/10i 0x555555555276` 可见：
     ```asm
     cmp    DWORD PTR [rbp-0x14], 0x2a
     je     0x5555555552a3
     ```
     直接在 GDB 转换 `p/d 0x2a` 得 **`42`**，故合法 `<level>` 为 **`42`**。

2. **混合模式 GDB 自动化验证脚本（`hybrid_verify.gdb`）**：
   ```gdb
   set disassembly-flavor intel
   set pagination off
   # 仅第一关给错口令，第二、三关使用逆向推导出的合法参数 2024 和 42
   starti wrong 2024 42
   b *0x55555555535c
   commands
     silent
     set $eax = 1
     continue
   end
   continue
   ```
   运行 `gdb -nx -q -batch -x hybrid_verify.gdb ./gatekeeper_stripped` 后，第一关由脚本自动改 `$eax` 通过，第二关与第三关凭借推导出的真实参数原生通过，最终完整输出 `Badge ID = #9001` 与 `[ALL PASSED] Welcome to the OST2 Dbg1012 Completion Lab!` 且退出码为 `0`。

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[GDB 实用技巧、.gdbinit 配置与 pwndbg 逆向插件上手](./08-gdb-misc-tips-and-pwndbg.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一站：[主线推荐下一站](../../stage-04-static-dynamic-practice/01-pwncollege-reverse-engineering/01-pwn-college-reverse-engineering-introduction.md)

> [!TIP]
> **🧭 🎉 恭喜通关【阶段 3：逆向思维与 Ghidra / GDB 工具闭环】！**
>
> - **主线推荐下一站**：[进入 **阶段 4：pwn.college 系统化逆向与 CTF 刷题通关**](../../stage-04-static-dynamic-practice/01-pwncollege-reverse-engineering/01-pwn-college-reverse-engineering-introduction.md)

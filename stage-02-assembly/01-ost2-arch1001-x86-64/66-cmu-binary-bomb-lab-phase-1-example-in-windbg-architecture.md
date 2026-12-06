# 第 66 课：WinDbg 实战拆解第一关——Phase 1 汇编精读、内存提密与控制流劫持（CMU Binary Bomb Lab: Phase 1 Example in WinDbg - Architecture 1001: x86-64 Assembly）

> 📍 **当前位置**：[首页](../../README.md) › [🧭 通关向导](../../LEARNING-PATH.md) › [阶段 2](../README.md) › [2.1 x86-64 汇编主课（OST2 Arch1001）](./README.md) › 第 66 / 69 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [阶段 2：汇编入门（x86-64 主线 & ARM 选修）](../README.md) |
> | **所属课程** | [2.1 x86-64 汇编主课 — OST2 Architecture 1001](./README.md)（第 66 / 69 课） |
> | **原视频 / 课程直达** | [YouTube 第 66 课原视频](https://www.youtube.com/watch?v=9FeZENeg3GE&list=PLUFkSN0XLZ-m9B0DhHjkXd8foIMuZO1Gd&index=66) ｜ [OST2 官网免费课程页（无广告+实验指导）](https://ost2.fyi/Arch1001) |
> | **时长 / 章节范围** | `17:30`（手把手 WinDbg 实战演练：加载 Binary Bomb、定位 `phase_1`、反汇编追踪 `strings_not_equal`、用 `da` 读取只读内存口令，并完成双策略拆弹验证） |
> | **前置知识** | 第 65 课 Binary Bomb Lab 导引与双平台 ABI 差异、第 03–59 课核心指令（`LEA`、`SUB`/`ADD RSP`、`CALL`/`RET`、`TEST`/`CMP`/`JNE`、`MOVZX` 与 `RFLAGS`） |
> | **资料溯源与严谨度标注** | 基于本集原视频元数据与对应核心逆向技术原理编写，原样本逐帧细节与偏移请对照原视频；为严守“不编造原视频私有偏移与伪造截图”原则，本课采用 100% 等价可复现的教学靶场 `phase1_winabi_lab.c`，借助 GCC `__attribute__((ms_abi))` 在 Linux x86-64（GCC 13.3 + GNU Binutils 2.42 + GDB 15）环境下实测还原纯正 Windows x64 ABI 汇编与运行轨迹，并同步给出对应的完整 WinDbg 命令流与操作规范，确保 Windows（WinDbg）与 Linux（GDB）读者都能逐行复现。 |

## 本节学习目标

完成本课学习与实操复现后，你应当能够独立做到以下 5 点：

1. **熟练驾驭 WinDbg 拆弹核心命令集**：独立完成加载目标程序、用 `lm`/`x` 检索模块与符号、用 `bp`/`bl` 设置防爆与目标断点、用 `uf` 反汇编函数、用 `t`/`p` 精准控制单步粒度，以及用 `da`/`du`/`db` 读取内存中的字符串与原始字节。
2. **完整破译 Windows x64 版 `phase_1` 的每一行汇编**：精确解释 `sub rsp, 0x28`（32 字节 Shadow Space + 8 字节 16 字节对齐填充）、`lea rdx, [rip+disp32]`（`RIP` 相对寻址）、`RCX`/`RDX` 双参传递、`test eax, eax` 与 `jne` 分支跳转的底层语义。
3. **追踪深入子函数 `strings_not_equal` 与 `string_length`**：理解为什么在真实逆向中不能只看明文字符串就草率下结论，亲手验证 Windows x64 下非易失寄存器 `RDI`/`RSI`/`RBX` 的压栈保存、长度预检与逐字节 `CMP` 标志位演化。
4. **掌握“数据提取”与“控制流劫持”双拆弹策略**：既能通过 `da @rdx`（GDB 中为 `x/s $rdx` 或 `x/s $rsi`）提取出真实明文口令正道通关，又能通过在 `jne` 前翻转标志位 `ZF`（WinDbg：`r zf=1`；GDB：`set $eflags |= (1 << 6)`）临时绕过引爆分支。
5. **彻底避开 WinDbg 新手四大经典暗坑**：准确区分 `da @rdx` 与 `da poi(rdx)`、牢记 WinDbg 默认十六进制基数（`10` 等于 `0x10`）、区分 `da`（ASCII）与 `du`（UTF-16LE Unicode），以及把握修改 `ZF` 的精确时机（绝不能在 `TEST` 之前改！）。

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **WinDbg (Windows Debugger)** | 微软官方底层调试器 | Windows 用户态与内核态逆向、驱动调试、崩溃转储分析的行业标准工具，原生采用 Intel 汇编语法 |
| **`uf` (Unassemble Function)** | 反汇编整个函数 | WinDbg 核心命令（如 `uf bomb!phase_1`），按控制流把一个完整函数的全部汇编指令一次性打印出来 |
| **`x` (Examine Symbols)** | 检索符号表 | WinDbg 符号搜索命令，支持通配符（如 `x bomb!*phase*`），用于快速定位函数与全局变量地址 |
| **`bp` / `bl` / `bc`** | 下断点 / 列断点 / 清断点 | WinDbg 断点三件套：`bp bomb!explode_bomb` 部署防爆网，`bl` 核查状态，`bc *` 清除全部断点 |
| **`t` (Trace) vs `p` (Step Over)** | 单步步入 vs 单步步过 | 逆向调试节奏控制的核心：`p` 直接跨过系统库函数（如 `puts`/`fgets`），`t` 钻进自写关键函数（如 `strings_not_equal`） |
| **`da` / `du` / `db` / `dq`** | 显示 ASCII / Unicode / 字节 / 四字内存 | WinDbg 内存转储命令家族：`da @rdx` 把 `RDX` 指向的地址按以 `\0` 结尾的 ASCII 字符串打印出来 |
| **RIP-Relative Addressing** | `RIP` 相对寻址 | x86-64 位置无关代码标配寻址方式：`有效地址 = 下一条指令的 RIP + 32 位有符号偏移`，完美兼容 ASLR |
| **ASLR (Address Space Layout Randomization)** | 地址空间布局随机化 | 操作系统每次启动进程时随机化模块基址的安全机制；因此逆向笔记应记录“模块基址+偏移”而非绝对地址 |
| **`TEST EAX, EAX`** | 寄存器按位与自测指令 | 计算 `EAX & EAX` 且不改写 `EAX`，仅 2 字节（`85 c0`）：当且仅当 `EAX == 0` 时置 `ZF = 1`，同时强制清零 `CF` 与 `OF` |
| **Zero-Extension (32-bit Write)** | 32 位写入自动零扩展 | x86-64 硬件规则：任何向 32 位寄存器（如 `EAX`、`ECX`、`EDX`）写入值的操作都会自动把对应 64 位寄存器的高 32 位清零 |
| **MASM Expression Syntax** | WinDbg 默认表达式语法 | WinDbg 默认数值按**十六进制**解析，用 `@` 前缀（如 `@rdx`）声明寄存器以避免耗时符号解析，用 `poi(addr)` 解引用指针 |
| **Flag Flipping / Control-Flow Hijacking** | 标志位翻转 / 控制流劫持 | 在条件跳转指令执行前，通过调试器强行改写 `ZF` 或 `RIP` 从而改变程序走向的动态逆向技术 |

---

## 一、WinDbg 拆弹驾驶舱：15 条黄金命令与 GDB 对照速查

在上一课（第 65 课）中，我们鸟瞰了 CMU Binary Bomb Lab 的全局规则与双平台调用约定。从本课开始，正式坐进 **WinDbg 驾驶舱**，手把手拆掉你的第一颗二进制炸弹关卡：**`phase_1`**！

### 1. WinDbg 实战拆解 Phase 1 的完整交互时序

先看清你在 WinDbg 里从“启动 `bomb.exe`”到“拿到口令/截停引爆”的完整人机交互时序流：

```mermaid
sequenceDiagram
    participant RE as "逆向工程师 WinDbg"
    participant Main as "bomb!main"
    participant P1 as "bomb!phase_1"
    participant SNE as "bomb!strings_not_equal"
    participant Boom as "bomb!explode_bomb"

    RE->>Main: "加载可执行文件并在初始断点停下"
    RE->>Boom: "下防爆断点 bp bomb!explode_bomb"
    RE->>P1: "下目标断点 bp bomb!phase_1 并执行 g 运行"
    Main->>Main: "调用 read_line 读入测试口令"
    Main->>P1: "传入 RCX=输入指针 并 CALL phase_1"
    P1-->>RE: "命中 phase_1 断点 暂停执行"
    RE->>P1: "执行 uf 反汇编并用 p 单步至 CALL strings_not_equal"
    RE->>P1: "执行 da @rcx 和 da @rdx 读取用户输入与目标密文"
    P1->>SNE: "传入 RCX=输入指针 RDX=目标密文指针"
    RE->>SNE: "可选: 用 t 步入验证确为纯逐字节相等比对"
    SNE-->>P1: "返回 EAX=1 (不等) 或 EAX=0 (相等)"
    P1->>P1: "执行 test eax, eax 与 jne 分支判断"
    alt "输入错误且未改标志位"
        P1->>Boom: "跳转执行 call explode_bomb"
        Boom-->>RE: "命中防爆断点 现场被安全截停"
    else "输入正确口令 或 在 jne 前执行 r zf=1"
        P1-->>Main: "执行 add rsp, 0x28 与 ret 拆弹成功"
    end
```

### 2. WinDbg 与 GDB 拆弹高频命令“罗塞塔石碑”对照表

无论你在 Windows 上使用 **WinDbg（微软应用商店新版 WinDbg / 传统 WinDbg）**，还是在 Linux/WSL 上使用 **GDB**，逆向调试的思维完全相通。收藏下面这张对照表，两种环境随时无缝切换：

| 调试动作 | WinDbg 命令（Windows x64） | GDB 等价命令（Linux x86-64） | 本课实战用途说明 |
| :--- | :--- | :--- | :--- |
| **列出已加载模块** | `lm` 或 `lm m bomb*` | `info proc mappings` / `info files` | 确认 `bomb` 基址与符号（PDB）是否加载成功 |
| **按通配符搜函数符号** | `x bomb!*phase*` | `info functions phase` | 秒找 `phase_1..6`、`explode_bomb`、`strings_not_equal` |
| **下软件断点** | `bp bomb!explode_bomb` | `b explode_bomb` | 拆弹第一铁律：封死引爆入口 |
| **在指定地址下断** | `bp 0000000000401319` | `b *0x401319` | 在 `call strings_not_equal` 或 `jne` 处精确驻停 |
| **查看 / 清除断点** | `bl` / `bc 0` / `bc *` | `info b` / `d 1` / `delete` | 运行前确认防爆断点已生效 |
| **继续运行（Go）** | `g`（快捷键 `F5`） | `c`（首次启动为 `r` / `run`） | 放行程序直到撞上下一个断点 |
| **单步步过（Step Over）** | `p`（快捷键 `F10`） | `ni`（汇编级）/ `n`（源码级） | 跨过 `CALL`（如 `puts`/`fgets`），不钻进库函数内部 |
| **单步步入（Step Into）** | `t`（快捷键 `F11`） | `si`（汇编级）/ `s`（源码级） | 钻进 `CALL` 目标函数（如 `strings_not_equal`）细看 |
| **运行至当前函数返回** | `gu`（Go Up，返回调用方，严格等价于 `finish`）；`pt`（运行并停在当前函数 `RET` 指令处） | `finish` | 验证完子函数后一键返回调用点（或用 `pt` 停在 `RET` 前核对返回值） |
| **反汇编整个函数** | `uf bomb!phase_1` | `disas phase_1` | 一次性看清关卡完整控制流 |
| **反汇编当前 `RIP` 附近** | `u @rip L10` | `x/10i $rip` | 查看接下来即将执行的 16 条（WinDbg `L10`=16！）或 10 条指令 |
| **查看全部通用寄存器与标志位** | `r`（查看单个：`r rcx, rdx, rax, zf`） | `info reg`（单个：`i r rcx rdx rax eflags`） | 核对参数寄存器、返回值与 `ZF` 状态 |
| **以 ASCII 字符串查看内存** | `da @rdx` / `da 0x402048` | `x/s $rdx` / `x/s 0x402048` | **Phase 1 绝杀命令！**直接把指针指向的密文印成明文 |
| **以十六进制字节查看内存** | `db @rcx L20` | `x/32xb $rcx` | 排查隐藏不可见字符（如末尾 `\r` = `0x0d` 或多余空格 `0x20`） |
| **查看函数调用栈回溯** | `k` 或 `kn` | `bt` | 命中 `explode_bomb` 时一眼看清是从哪条分支跳进来的 |
| **动态修改寄存器 / 标志位** | `r zf=1` / `r eax=0` / `r rip=...` | `set $eflags \|= (1<<6)` / `set $eax=0` | 动态劫持控制流、临时绕过校验或反调试分支 |

---

## 二、搭建 Windows x64 ABI 等价靶场：`phase1_winabi_lab.c`

为了保证本课所有汇编字节、寄存器编号、栈帧偏移、内存转储与单步结果 **100% 真实可复现且不编造原视频私有偏移**，我们构建一个结构与经典 CMU Bomb Phase 1 完全一致的教学靶场 `phase1_winabi_lab.c`——包含 `phase_1`、`strings_not_equal`、`string_length` 与 `explode_bomb` 四个核心函数。

**最妙的一招在这里**：我们在 GCC 中给核心拆弹函数加上了 `__attribute__((ms_abi, noinline))` 属性！这意味着即使你手头只有一台 Linux 机器，GCC 也会为这几个函数生成**如假包换的 Windows x64 ABI 机器码**（`RCX/RDX` 传参 + 32 字节 Shadow Space + 非易失 `RDI`/`RSI` 压栈保存），让你既能直接对照 WinDbg 里的 Windows `bomb.exe`，又能用本机 GDB 逐条指令单步验证！

### 完整可复现实验源码

将以下代码保存到 `/tmp/phase1_winabi_lab.c`（实验结束后删除 `/tmp` 临时文件）：

```c
// 文件名: phase1_winabi_lab.c
// 目的: 严格复现 Windows x64 ABI (RCX/RDX + Shadow Space) 下的 Binary Bomb Phase 1 经典结构
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

// 使用 GCC 的 ms_abi 属性强制生成纯正 Windows x64 调用约定机器码，noinline 防止编译器内联折叠
#define WIN64_ABI __attribute__((ms_abi, noinline))

WIN64_ABI void explode_bomb(void) {
    printf("\nBOOM!!!\n");
    printf("The bomb has blown up.\n");
    exit(8);
}

// 经典 CMU Bomb 的 strings_not_equal 内部会先调用独立的 string_length 计算两串长度
WIN64_ABI int string_length(const char *s) {
    int len = 0;
    while (s[len] != '\0') {
        len++;
    }
    return len;
}

// 返回 0 表示两字符串完全相等；返回 1 表示长度不等或出现任意字节不同
WIN64_ABI int strings_not_equal(const char *s1, const char *s2) {
    if (string_length(s1) != string_length(s2)) {
        return 1;
    }
    while (*s1 != '\0') {
        if (*s1 != *s2) {
            return 1;
        }
        s1++;
        s2++;
    }
    return 0;
}

WIN64_ABI void phase_1(const char *input) {
    // 教学专用原创密文（不剧透原版 CMU 作业答案），长度 43 字节（不含末尾 '\0'）
    if (strings_not_equal(input, "WinDbg makes x86-64 assembly crystal clear.")) {
        explode_bomb();
    }
}

int main(int argc, char *argv[]) {
    char buf[128];
    printf("Welcome to Phase 1 Lab (Windows x64 ms_abi demo).\n");

    if (argc == 2) {
        FILE *fp = fopen(argv[1], "r");
        if (!fp) {
            perror("fopen");
            return 1;
        }
        if (!fgets(buf, sizeof(buf), fp)) {
            fclose(fp);
            return 1;
        }
        fclose(fp);
    } else {
        if (!fgets(buf, sizeof(buf), stdin)) {
            return 1;
        }
    }

    size_t n = strlen(buf);
    if (n > 0 && buf[n - 1] == '\n') {
        buf[n - 1] = '\0';
    }

    phase_1(buf);
    printf("Phase 1 defused! Great job!\n");
    return 0;
}
```

编译命令（在 Windows 下用 Visual Studio / `cl /O1` 编译去掉 `ms_abi` 宏即可得到几乎完全一致的 MSVC x64 汇编）：

```bash
gcc -O1 -fno-asynchronous-unwind-tables -no-pie -o /tmp/phase1_winabi /tmp/phase1_winabi_lab.c
```

---

## 三、逐行精读 `phase_1` 汇编：RIP 相对寻址、Shadow Space 与 `TEST EAX, EAX` 的底层真相

在 WinDbg 中对目标关卡下断并命中后，第一步永远是执行 `uf bomb!phase_1`（本实验对应 `objdump -d -M intel --disassemble=phase_1 /tmp/phase1_winabi`）。请逐行精读下面这份**实测生成的纯正 Windows x64 ABI 反汇编**！

### 1. 调用点（`main` → `phase_1`）与 `phase_1` 完整反汇编（Intel 语法）

```asm
; ==================== 调用方 main 准备调用 phase_1(buf) ====================
  401397: 48 89 e1                mov    rcx, rsp                  ; 第 1 参数放到 RCX = buf 地址（Windows x64 ABI！）
  40139a: 48 83 ec 20             sub    rsp, 0x20                 ; 调用方必须先预留 32 字节 Shadow Space (0x20)！
  40139e: e8 67 ff ff ff          call   40130a <phase_1>          ; 压入 8 字节返回地址 0x4013a3 并跳转到 phase_1
  4013a3: 48 83 c4 20             add    rsp, 0x20                 ; 返回后回收 32 字节 Shadow Space

; ==================== 被调用方 phase_1 完整汇编 ====================
000000000040130a <phase_1>:
  40130a: f3 0f 1e fa             endbr64                          ; Intel CET 间接跳转着陆标记（纯 Windows MSVC 中无此条）
  40130e: 48 83 ec 28             sub    rsp, 0x28                 ; 分配 40 字节栈空间 = 32B Shadow Space + 8B 16字节对齐填充！
  401312: 48 8d 15 2f 0d 00 00    lea    rdx, [rip+0xd2f]          ; 【核心！】RIP 相对寻址计算密文串地址 -> 存入第 2 参数 RDX！
                                                                   ; 注意：第 1 参数 RCX 沿用 main 传入的用户输入指针，无需挪动！
  401319: e8 89 ff ff ff          call   4012a7 <strings_not_equal>; 调用 strings_not_equal(RCX=input, RDX=0x402048)
  40131e: 85 c0                   test   eax, eax                  ; 对 32 位返回值 EAX 做按位与自测，更新 ZF/SF，清零 CF/OF
  401320: 75 05                   jne    401327 <phase_1+0x1d>     ; 若 ZF == 0 (即 EAX != 0，字符串不等)，跳到 0x401327 引爆！
  401322: 48 83 c4 28             add    rsp, 0x28                 ; 若 ZF == 1 (EAX == 0，完全匹配)，恢复 RSP 释放栈帧
  401326: c3                      ret                              ; 弹出返回地址 0x4013a3，拆弹成功返回 main！
  401327: e8 ea fe ff ff          call   401216 <explode_bomb>     ; 引爆炸弹！（不返回）
```

> **AT&T 语法差异速览**：若你在未配置 Intel 语法的 Linux GDB/objdump 下看 `0x401312` 和 `0x40131e`，它们会写作 `lea 0xd2f(%rip), %rdx` 和 `test %eax, %eax`——操作数顺序正好与 Intel（`目的, 源`）相反！

这短短 9 行汇编，浓缩了 x86-64 逆向中最核心的 **3 个硬核知识点**，我们逐个拆解到比特级！

### 2. 硬核拆解①：`lea rdx, [rip+0xd2f]` 是怎么算出密文地址 `0x402048` 的？

仔细观察机器码 `48 8d 15 2f 0d 00 00`：
- 该指令起始地址是 `0x401312`，指令总长度是 **7 字节**；
- **铁律**：CPU 在执行 `RIP` 相对寻址时，基准 `RIP` 永远是**下一条指令的地址**（即 `0x401312 + 7 = 0x401319`），而不是当前指令地址！
- 指令末尾 4 字节 `2f 0d 00 00` 按小端序（Little-Endian）读出 32 位有符号偏移为 **`+0x00000d2f`**；
- **手算有效地址（Effective Address）**：
  $$\text{RDX} = \text{Next RIP} + \text{disp32} = \text{0x401319} + \text{0x00000d2f} = \mathbf{0x402048}$$
- 特别注意指令助记符是 **`LEA`（Load Effective Address）** 而不是 `MOV`！
  - `LEA` **绝不访问内存**，它只把算出来的地址 `0x402048` 直接装进 `RDX`（相当于 C 语言的取地址 `&secret[0]`），且**不影响任何 `RFLAGS` 标志位**；
  - 如果是 `mov rdx, QWORD PTR [rip+0xd2f]`，那就会去把地址 `0x402048` 里的前 8 个 ASCII 字符（`"WinDbg m"`）当作整数读进 `RDX`——那就完全搞错了！

用 `objdump -s -j .rodata /tmp/phase1_winabi` 检查地址 `0x402048` 处的真实只读数据段字节，分毫不差：

```text
 402040 6174206a 6f622100 57696e44 6267206d  at job!.WinDbg m
 402050 616b6573 20783836 2d363420 61737365  akes x86-64 asse
 402060 6d626c79 20637279 7374616c 20636c65  mbly crystal cle
 402070 61722e00 00000000 57656c63 6f6d6520  ar......Welcome
```

看偏移 `0x402048`（`402040` 那一行第 9 个字节 `57 69 6e 44 ...`）：正是 `'W' 'i' 'n' 'D' ... '.' '\0'`！

### 3. 硬核拆解②：`phase_1` 为何 `sub rsp, 0x28`，而 `strings_not_equal` 却只 `sub rsp, 0x20`？

先预告一下下一节 `strings_not_equal` 的序言：它压入了 3 个非易失寄存器（`push rdi; push rsi; push rbx`），然后竟然只执行了 `sub rsp, 0x20`！为什么两者的栈偏移差了 8 字节？一张对齐的 **ASCII 栈帧演化图**瞬间让你彻底悟透 Windows x64 ABI 的栈对齐数学！

假设 `main` 在执行 `0x40139a: sub rsp, 0x20` 之前，`RSP = 0x7FFFFFFFCEE0`（末位为 `0`，已完成 16 字节对齐；为了清晰演算，我们直接使用后文实测 GDB 快照中的精确栈顶地址逆推：`call strings_not_equal` 时 `RSP = 0x7FFFFFFFCE90`！）：

```text
==================== Windows x64 ABI 栈帧精确演化图 (实测 RSP 坐标) ====================
高地址
+------------------------------------------------------+  0x7FFFFFFFCF60  <-- buf[128] 上边界 (0x7FFFFFFFCEE0 + 0x80)
|  main 栈上的局部缓冲区 buf[128]                       |  (用户输入 "wrong guess")
|  [0x7FFFFFFFCEE0 .. 0x7FFFFFFFCF5F]  (共 0x80 字节)   |
+------------------------------------------------------+  0x7FFFFFFFCEE0  <-- buf[0] 起始地址，RCX 正指向这里!
|  main 为 phase_1 预留的 32B Shadow Space              |  (由 40139a: sub rsp, 0x20 划出)
|  [0x7FFFFFFFCEC0 .. 0x7FFFFFFFCEDF]  (共 0x20 字节)   |  <-- CALL phase_1 前 RSP = 0x...CEC0 (末位 0, 16B对齐!)
+------------------------------------------------------+  0x7FFFFFFFCEC0
|  返回地址 #1: 0x00000000004013a3 (main+0x77)          |  <-- CALL phase_1 压栈 8B! 进入 phase_1 时:
|  [0x7FFFFFFFCEB8 .. 0x7FFFFFFFCEBF]  (8 字节)         |      RSP = 0x...CEB8 (末位 8, 未对齐!)
+------------------------------------------------------+  0x7FFFFFFFCEB8
|  8 字节对齐填充 (Alignment Padding)                   |  <--+
|  [0x7FFFFFFFCEB0 .. 0x7FFFFFFFCEB7]  (8 字节)         |     | phase_1 序言执行:
+------------------------------------------------------+     |   sub rsp, 0x28 (40 字节)
|  phase_1 为 strings_not_equal 预留的 32B Shadow Space |     |   0x...CEB8 - 0x28 = 0x...CE90 (末位 0, 重新16B对齐!)
|  [0x7FFFFFFFCE90 .. 0x7FFFFFFFCEAF]  (0x20 字节)      |  <--+
+------------------------------------------------------+  0x7FFFFFFFCE90  <-- CALL strings_not_equal 前实测 RSP!
|  返回地址 #2: 0x000000000040131e (phase_1+0x14)       |  <-- CALL strings_not_equal 压栈 8B! 入口 RSP = 0x...CE88 (末位 8)
+------------------------------------------------------+  0x7FFFFFFFCE88
|  push rdi  (保存 Windows 非易失寄存器 RDI, 8 字节)     |  --> RSP = 0x...CE80 (末位 0)
|  push rsi  (保存 Windows 非易失寄存器 RSI, 8 字节)     |  --> RSP = 0x...CE78 (末位 8)
|  push rbx  (保存 Windows 非易失寄存器 RBX, 8 字节)     |  --> RSP = 0x...CE70 (末位 0, 刚好 16B 对齐!!)
+------------------------------------------------------+  0x7FFFFFFFCE70
|  strings_not_equal 为 string_length 预留的 32B Shadow |  <-- 因为已经 16B 对齐, 所以只需 sub rsp, 0x20 (不需 +8)!
|  [0x7FFFFFFFCE50 .. 0x7FFFFFFFCE6F]  (0x20 字节)      |  --> RSP = 0x...CE50 (末位 0, 依然完美 16B 对齐!)
+------------------------------------------------------+  0x7FFFFFFFCE50
低地址
==========================================================================================
```

记住这个黄金奇偶公式：
- 进入任意函数时，`CALL` 已经压入了 **1 个** 8 字节返回地址（奇数个 8 字节 → 未对齐）；
- 如果函数序言压入了 **偶数个** 64 位寄存器（如 `phase_1` 压了 **0 个**），则需要额外 `+8` 字节对齐，因此 `sub rsp, 0x28`（`0x20 + 0x08`）；
- 如果函数序言压入了 **奇数个** 64 位寄存器（如 `strings_not_equal` 压了 **3 个**：`rdi/rsi/rbx`），总共 `1 + 3 = 4` 个 8 字节已经自动对齐，因此只需 **`sub rsp, 0x20`**！

### 4. 硬核拆解③：`test eax, eax` 与 `jne` 的寄存器与标志位微观解剖

当 `strings_not_equal` 返回到 `0x40131e` 时，它的 C 返回类型是 32 位 `int`（存放在 **`EAX`**，注意：根据 x86-64 硬件规范，在子函数里执行 `mov eax, 1` 或 `mov eax, 0` 时，CPU **自动把 `RAX` 的高 32 位清零**，绝不会残留垃圾高位！）。

接下来 `phase_1` 执行判断：
```asm
  40131e: 85 c0    test   eax, eax    ; 仅 2 字节！等价于“计算 EAX & EAX，丢弃结果，只改标志位”
  401320: 75 05    jne    401327      ; JNE (Jump if Not Equal) 机器码 0x75 就是 JNZ (Jump if ZF == 0)！
```

为什么几乎所有现代编译器（MSVC、GCC、Clang）检查 `eax == 0` 时都偏爱 `test eax, eax` 而不是 `cmp eax, 0`？
1. **机器码更短**：`test eax, eax` 只需 **2 字节**（`85 c0`），而 `cmp eax, 0` 需要 **3 字节**（`83 f8 00`），能节省指令缓存（I-Cache）；
2. **精确标志位行为**：

| `EAX` 返回值 | `EAX & EAX` 内部运算结果 | `ZF` (Zero Flag, bit 6) | `SF` (Sign Flag, bit 7) | `CF` (bit 0) | `OF` (bit 11) | `jne 0x401327` 是否跳转？ |
| :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **`0x00000000`**（两串完全相等） | `0x00000000` | **`1`** | `0` | 强制清 `0` | 强制清 `0` | **不跳转** → 执行 `add rsp, 0x28; ret`（**拆弹成功！**） |
| **`0x00000001`**（两串不等） | `0x00000001` | **`0`** | `0` | 强制清 `0` | 强制清 `0` | **跳转至 `0x401327`** → `call explode_bomb`（**引爆！**） |
| `0xFFFFFFFF`（例如 `-1`） | `0xFFFFFFFF` | **`0`** | **`1`** | 强制清 `0` | 强制清 `0` | **跳转至 `0x401327`**（任何非零值都导致 `ZF=0`！） |

> [!TIP]
> **逆向视角衔接：条件跳转 `JNE` 与 `JNZ`、`JE` 与 `JZ` 其实是同一条机器码！**
> 在 WinDbg 和 `objdump` 中，`0x75` 常反汇编为 `jne`，在 IDA 或某些调试器里可能显示为 `jnz`。不要迷惑——它们的操作码**完全相同（短跳转 `0x75` / 近跳转 `0x0F 0x85`）**，CPU 硬件只认一件事：**检查 `RFLAGS` 的第 6 位 `ZF` 是否为 `0`**！看到“某个函数调用 → 紧跟 `test eax, eax` → 紧跟 `je`/`jne`”，十有八九是 C 语言的 `if (check_func(...) != 0)` 校验模式，这在 CrackMe 注册机验证和恶意软件反沙箱检测中每天都会见到上百次！

---

## 四、不留盲区：步入（`t`）`strings_not_equal` 与 `string_length` 验证纯文本比对逻辑

很多新手拆 Phase 1 时，刚在 `phase_1` 里看到 `lea rdx, [rip+...]` 指向一串英文句子，就直接关掉调试器拿去输入了。在 Phase 1 这么做碰巧能对，但**作为严谨的逆向工程师，你绝不能仅靠函数名字盲信它的行为**！万一坏蛋作者把一个函数命名为 `strings_not_equal`，里面却藏着 XOR 解密、凯撒移位或大小写翻转呢？

在 WinDbg 中停在 `call strings_not_equal` 时，按一下 **`t`（Step Into）** 钻进去，只需 1 分钟就能 100% 证实它的真实逻辑！

### 1. 实测 Windows x64 ABI `string_length` 与 `strings_not_equal` 完整反汇编

```asm
; ==================== string_length(RCX = s) ====================
0000000000401284 <string_length>:
  401284: f3 0f 1e fa             endbr64
  401288: 80 39 00                cmp    BYTE PTR [rcx], 0x0       ; 读 s[0] 的 1 字节并与 '\0' (0x00) 比较
  40128b: 74 14                   je     4012a1 <string_length+0x1d>; 若首字节即为 '\0' (ZF=1)，直接跳去返回 0
  40128d: ba 01 00 00 00          mov    edx, 0x1                  ; 否则初始化索引 EDX = 1（高 32 位自动清零 -> RDX = 1）
  ; --- 扫描循环开始 ---
  401292: 48 89 d0                mov    rax, rdx                  ; 把当前长度值暂存入返回值 RAX
  401295: 48 83 c2 01             add    rdx, 0x1                  ; RDX 递增 1
  401299: 80 7c 11 ff 00          cmp    BYTE PTR [rcx+rdx*1-0x1], 0x0 ; SIB 寻址检查 s[new_rdx - 1] 是否为 '\0'
  40129e: 75 f2                   jne    401292 <string_length+0xe>; 只要不是 '\0' (ZF=0)，跳回 0x401292 继续计数！
  4012a0: c3                      ret                              ; 遇到 '\0'，此时 RAX/EAX 正是字符串长度，直接返回！
  4012a1: b8 00 00 00 00          mov    eax, 0x0                  ; 空串分支：EAX = 0
  4012a6: c3                      ret                              ; 返回 0

; ==================== strings_not_equal(RCX = s1, RDX = s2) ====================
00000000004012a7 <strings_not_equal>:
  4012a7: f3 0f 1e fa             endbr64
  4012ab: 57                      push   rdi                       ; 【Windows x64 特征！】RDI 在 Windows 是非易失寄存器，必须先压栈保存！
  4012ac: 56                      push   rsi                       ; 【Windows x64 特征！】RSI 同样是非易失寄存器，压栈保存！
  4012ad: 53                      push   rbx                       ; RBX 是双平台通用的非易失寄存器，压栈保存！
  4012ae: 48 83 ec 20             sub    rsp, 0x20                 ; 3 次 push + 1 次 return addr 已 16B 对齐，故只需 0x20 Shadow Space！
  4012b2: 48 89 cb                mov    rbx, rcx                  ; 把第 1 参数 s1 (RCX) 备份到非易失 RBX，避免跨 CALL 被破坏
  4012b5: 48 89 d6                mov    rsi, rdx                  ; 把第 2 参数 s2 (RDX) 备份到非易失 RSI
  4012b8: e8 c7 ff ff ff          call   401284 <string_length>    ; 调用 string_length(RCX = s1)，长度返回到 EAX
  4012bd: 89 c7                   mov    edi, eax                  ; 把 len(s1) 备份到非易失 EDI（自动清零 RDI 高 32 位）
  4012bf: 48 89 f1                mov    rcx, rsi                  ; 把 s2 (RSI) 装入第 1 参数 RCX
  4012c2: e8 bd ff ff ff          call   401284 <string_length>    ; 调用 string_length(RCX = s2)，长度返回到 EAX
  4012c7: 89 c2                   mov    edx, eax                  ; EDX = len(s2)
  4012c9: b8 01 00 00 00          mov    eax, 0x1                  ; 预先把返回值 EAX 设为 1（默认“不相等”）
  4012ce: 39 d7                   cmp    edi, edx                  ; 【第一道关卡】比较 len(s1) 与 len(s2)！
  4012d0: 75 30                   jne    401302 <strings_not_equal+0x5b> ; 只要长度不等 (ZF=0)，立刻跳去结尾返回 EAX=1！
  ; --- 长度相同，进入第二道关卡：逐字节精确比对 ---
  4012d2: 0f b6 0b                movzx  ecx, BYTE PTR [rbx]       ; 读取 s1[0] 并零扩展到 32 位 ECX（低 8 位即 CL）
  4012d5: 84 c9                   test   cl, cl                    ; 检测 8 位 CL 是否为 '\0'（空串特判）
  4012d7: 74 1d                   je     4012f6 <strings_not_equal+0x4f> ; 若均为空串，跳去返回 0
  4012d9: b8 00 00 00 00          mov    eax, 0x0                  ; 复用 RAX 作为字节下标 i = 0！
  ; --- 逐字节比对循环 ---
  4012de: 38 0c 06                cmp    BYTE PTR [rsi+rax*1], cl  ; 对比 s2[i] 与 s1[i] (CL)，计算 s2[i] - s1[i] 更新标志位！
  4012e1: 75 1a                   jne    4012fd <strings_not_equal+0x56> ; 只要某字节不等 (ZF=0)，跳到 0x4012fd 返回 1！
  4012e3: 48 83 c0 01             add    rax, 0x1                  ; i++
  4012e7: 0f b6 0c 03             movzx  ecx, BYTE PTR [rbx+rax*1] ; 取出下一个字符 s1[i] 到 CL（零扩展至 ECX）
  4012eb: 84 c9                   test   cl, cl                    ; 是否到达字符串末尾 '\0'？
  4012ed: 75 ef                   jne    4012de <strings_not_equal+0x37> ; 未到末尾 (ZF=0)，跳回 0x4012de 比对下一字节！
  4012ef: b8 00 00 00 00          mov    eax, 0x0                  ; 全部字节一致且到达 '\0' -> 设置返回值 EAX = 0（相等！）
  4012f4: eb 0c                   jmp    401302 <strings_not_equal+0x5b> ; 跳到收尾退栈
  4012f6: b8 00 00 00 00          mov    eax, 0x0                  ; 空串相等出口：EAX = 0
  4012fb: eb 05                   jmp    401302 <strings_not_equal+0x5b>
  4012fd: b8 01 00 00 00          mov    eax, 0x1                  ; 字节不匹配出口：EAX = 1
  ; --- 函数尾声 (Epilogue) ---
  401302: 48 83 c4 20             add    rsp, 0x20                 ; 释放 32 字节 Shadow Space
  401306: 5b                      pop    rbx                       ; 严格按逆序恢复非易失寄存器 RBX
  401307: 5e                      pop    rsi                       ; 恢复 RSI
  401308: 5f                      pop    rdi                       ; 恢复 RDI
  401309: c3                      ret                              ; 返回到 phase_1 的 0x40131e！
```

### 2. 微观寄存器与标志位演化实测：当第 4 个字符拼错时发生了什么？

假设你输入的测试字符串长度恰好也是 43 字节，但把第 4 个字母 `'D'` 误敲成了 `'X'`（`"WinXbg makes x86-64 assembly crystal clear."`）。我们用实测单步跟踪，看 `strings_not_equal` 如何在 `0x4012ce` 放行长度检查、又如何在 `0x4012de` 瞬间抓出这个拼写错误：

```text
[长度初检 0x4012ce: cmp edi, edx]
  EDI = 43 (0x2b), EDX = 43 (0x2b)  -->  43 - 43 = 0  -->  ZF=1, CF=0, SF=0, OF=0
  jne 0x401302 不跳转! 进入逐字节比对循环:

下标 RAX | s1[RAX] (CL) | s2[RAX] ([RSI+RAX]) | cmp [rsi+rax], cl 运算 (8位)     | ZF | CF | SF | OF | 动作
---------+--------------+---------------------+----------------------------------+----+----+----+----+---------------------
   0     | 0x57 ('W')   | 0x57 ('W')          | 0x57 - 0x57 = 0x00               | 1  | 0  | 0  | 0  | 继续循环 (i -> 1)
   1     | 0x69 ('i')   | 0x69 ('i')          | 0x69 - 0x69 = 0x00               | 1  | 0  | 0  | 0  | 继续循环 (i -> 2)
   2     | 0x6e ('n')   | 0x6e ('n')          | 0x6e - 0x6e = 0x00               | 1  | 0  | 0  | 0  | 继续循环 (i -> 3)
   3     | 0x58 ('X')   | 0x44 ('D')          | 0x44 - 0x58 = 0xEC (-20, 借位!)  | 0  | 1  | 1  | 0  | jne 0x4012fd 命中!!

[失配出口 0x4012fd: mov eax, 0x1]
  RAX 从循环下标 0x3 被覆写为 0x00000000_00000001 (EAX = 1) -> 退栈返回 phase_1 -> 触发 explode_bomb!
```

看懂这个表格，你会发现两个极其精细的底层细节：
1. **指令 `movzx ecx, BYTE PTR [rbx+rax*1]` 的安全意义**：为什么编译器用 `MOVZX`（Move with Zero-Extend）而不是 `mov cl, BYTE PTR [rbx+rax*1]`？因为只写低 8 位 `CL` 不会清空 `ECX` 的高 24 位，会造成现代 CPU 的部分寄存器写依赖停顿（Partial Register Stall）；而 `movzx ecx, ...` 一次性零扩展写入整个 32 位 `ECX`（并自动清零 `RCX` 高 32 位），既快又干净！
2. **叶函数优化**：仔细看 `string_length`——它不调用任何子函数（是叶函数 Leaf Function），也没有使用非易失寄存器，所以它连 `sub rsp, 0x20` 都没有，直接复用调用者 `strings_not_equal` 给它准备好的栈环境，算完长度一个 `ret` 光速返回！

> [!TIP]
> **逆向视角衔接：`t`（步入）与 `p`（步过）的节奏艺术**
> 在 WinDbg 实战中，如果对每一条 `CALL` 都傻傻地按 `t`（步入），遇到 `printf` / `fgets` / `fopen` 时你瞬间就会迷失在微软 UCRT / `ntdll.dll` 的几千层内部汇编里！黄金法则是：**先看 `CALL` 后面的符号前缀——模块名属于 `bomb!*`（目标程序自写函数）才值得按 `t` 进去核实；属于 `ucrtbase!*`、`VCRUNTIME140!*`、`KERNEL32!*` 的标准库或系统 API，核对好参数寄存器直接按 `p`（步过）看返回值 `RAX` 即可！** 如果不小心按错 `t` 钻进了系统函数，立刻输入 **`gu`（Go Up，执行完当前函数并返回到调用点，GDB 中为 `finish`）** 一秒逃生！

---

## 五、双策略通关实战：正道读内存提密 vs 动态修改标志位（`ZF`）劫持控制流

在 WinDbg 演示 Phase 1 时，你不仅能用**正道数据提取法**解出通关密文，还可以顺便体验逆向工程师的看家本领之一——**动态控制流劫持（不输入正确口令，直接在调试器里改写 `ZF` 或 `EAX` 骗过分支检查）**！

### 策略 A：正道拆弹——在 `call strings_not_equal` 前提取明文密文

#### 1. 在 Windows WinDbg 中的标准操作流

在 WinDbg 中通过 `File -> Launch executable` 启动 `bomb.exe`（可附带命令行参数 `wrong.txt`），程序会先停在系统初始加载断点（`ntdll!LdrpDoDebuggerBreak`）。此时在底部 Command 窗口依次敲入：

```text
0:000> x bomb!*phase_1*               ; 1. 确认 phase_1 符号完整名称
0:000> bp bomb!explode_bomb            ; 2. 【防爆铁律】封死 explode_bomb！
0:000> bp bomb!phase_1                 ; 3. 在 phase_1 入口下断点
0:000> bl                              ; 4. 核查两个断点均处于 'e' (enabled) 启用状态
0:000> g                               ; 5. 放行运行！输入任意测试串（如 "wrong guess"）后命中 phase_1
0:000> uf bomb!phase_1                 ; 6. 反汇编整个 phase_1，找到 lea rdx 和 call strings_not_equal
0:000> p                               ; 7. 单步步过 sub rsp, 0x28
0:000> p                               ; 8. 单步步过 lea rdx, [...]，此时 RDX 已装载密文地址！
0:000> da @rcx                         ; 9. 打印第 1 参数 RCX（确认是我们的用户输入 "wrong guess"）
0:000> da @rdx                         ; 10. 【绝杀！】打印第 2 参数 RDX（直接读出目标明文口令！）
```

#### 2. Linux GDB 对同一 `ms_abi` 靶场的实测输出验证

下面是对我们刚编译的 `/tmp/phase1_winabi`（采用同样 Windows `ms_abi`：`RCX`/`RDX` 传参）执行的真实 GDB 单步实测记录：

```bash
echo "wrong guess" > /tmp/wrong.txt
echo "WinDbg makes x86-64 assembly crystal clear." > /tmp/sol_66.txt
```

```text
(gdb) set disassembly-flavor intel
(gdb) b explode_bomb
Breakpoint 1 at 0x401216
(gdb) b *0x401319                      # 直接停在 call strings_not_equal 瞬间（等价于 WinDbg 单步过 lea rdx 后）
Breakpoint 2 at 0x401319
(gdb) b *0x40131e                      # 停在 strings_not_equal 返回后的 test eax, eax
Breakpoint 3 at 0x40131e
(gdb) run /tmp/wrong.txt
Welcome to Phase 1 Lab (Windows x64 ms_abi demo).

Breakpoint 2, 0x0000000000401319 in phase_1 ()
(gdb) info reg rcx rdx rsp rip
rcx            0x7fffffffcee0      140737488342752
rdx            0x402048            4202568
rsp            0x7fffffffce90      0x7fffffffce90
rip            0x401319            0x401319 <phase_1+15>
(gdb) x/s $rcx                         # 对应 WinDbg: da @rcx
0x7fffffffcee0: "wrong guess"
(gdb) x/s $rdx                         # 对应 WinDbg: da @rdx
0x402048:       "WinDbg makes x86-64 assembly crystal clear."
(gdb) c

Breakpoint 3, 0x000000000040131e in phase_1 ()
(gdb) info reg rax eax eflags
rax            0x1                 1
eax            0x1                 1
eflags         0x202               [ IF ]        # 注意：尚未执行 test，且返回值 EAX=1
(gdb) si                                         # 执行 0x40131e: test eax, eax
0x0000000000401320 in phase_1 ()
(gdb) info reg rip eax eflags
rip            0x401320            0x401320 <phase_1+22>
eax            0x1                 1
eflags         0x202               [ IF ]        # EAX=1 非零 -> ZF=0（列表中无 ZF 标志）！
(gdb) x/3i $rip
=> 0x401320 <phase_1+22>:       jne    0x401327 <phase_1+29>
   0x401322 <phase_1+24>:       add    rsp,0x28
   0x401326 <phase_1+28>:       ret
(gdb) c                                          # 放行 jne，因 ZF=0 跳转进入 explode_bomb

Breakpoint 1, 0x0000000000401216 in explode_bomb ()
(gdb) bt                                         # 对应 WinDbg: k（防爆断点完美救场！）
#0  0x0000000000401216 in explode_bomb ()
#1  0x000000000040132c in phase_1 ()
```

现在把从 `RDX` 提取出来的明文放进 `/tmp/sol_66.txt` 直接运行目标程序验证：

```bash
/tmp/phase1_winabi /tmp/sol_66.txt
```

实测输出：

```text
Welcome to Phase 1 Lab (Windows x64 ms_abi demo).
Phase 1 defused! Great job!
```

### 策略 B：动态控制流劫持——用 `r zf=1` 强行“爆破”绕过校验

如果这并不是一道求答案的题目，而是你在分析一个恶意软件样本——它在开头调用 `IsDebuggerPresent()`，紧跟着 `test eax, eax; jne self_destruct`（检测到调试器就自毁），此时你不想找什么口令，而是想**当场把判断结果反过来，强迫程序走安全分支**！

怎么做？就在程序停在 `0x401320: jne 0x401327`（**务必在 `test eax, eax` 执行完毕之后、`jne` 执行之前！**）的瞬间，把 `RFLAGS` 的第 6 位（`ZF`，即 `1 << 6 = 0x40`）强行置为 **`1`**！

- **WinDbg 只需一句话**：
  ```text
  0:000> r zf=1          ; 把零标志位 ZF 强行改为 1（也可在 call 返回后直接 r eax=0，或在 jne 处 r rip=0x401322）
  0:000> g               ; 放行！jne 看到 ZF==1 放弃跳转，直接执行 add rsp, 0x28; ret！
  ```
- **GDB 实测验证（喂的依然是错误文件 `/tmp/wrong.txt`！）**：
  ```text
  (gdb) b *0x401320                    # 精确停在 jne 指令之前（test eax, eax 刚执行完）
  Breakpoint 1 at 0x401320
  (gdb) run /tmp/wrong.txt
  Welcome to Phase 1 Lab (Windows x64 ms_abi demo).

  Breakpoint 1, 0x0000000000401320 in phase_1 ()
  (gdb) info reg eax eflags
  eax            0x1                 1
  eflags         0x202               [ IF ]          # 原本 ZF=0 (0x202 的 bit 6 为 0)
  (gdb) set $eflags |= (1 << 6)                      # 强行将 bit 6 (ZF) 置 1 (0x202 | 0x40 = 0x242)！
  (gdb) info reg eflags
  eflags         0x242               [ ZF IF ]       # 看！ZF 已经被点亮！
  (gdb) c
  Phase 1 defused! Great job!                        # 输入的是 "wrong guess"，却直接通关！
  [Inferior 1 (process 37345) exited normally]
  ```

> [!TIP]
> **逆向视角衔接：ASLR 与相对偏移意识**
> 在我们的本地教学实验里，为了方便核对地址特意加了 `-no-pie`，所以 `phase_1` 每次都在 `0x40130a`。但在真实的 Windows 10/11 和现代 Linux（默认开启 PIE + ASLR）上，每次重启程序时 `bomb.exe` 的加载基址都会随机变化（例如本次在 `0x00007ff7_a1b20000`，下次可能在 `0x00007ff6_48100000`）。这就是为什么：
> 1. x86-64 广泛使用 `lea rdx, [rip+disp32]` 这种**相对寻址**——无论模块被 ASLR 搬到哪里，代码段和 `.rdata` 之间的相对距离 `disp32` 永远不变！
> 2. 在 WinDbg 里记笔记、写断点时，永远优先用 **符号名**（`bp bomb!phase_1`）或 **模块基址 + 偏移**（`bp bomb+0x1319`），千万不要硬记绝对虚拟地址！

---

> [!WARNING]
> **常见坑点与避坑指南：WinDbg 新手最容易踩中的 4 个隐形地雷**
> 1. **地雷一：`da @rdx` vs `da poi(rdx)` 双重解引用陷阱！** `da @rdx` 表示“把 `RDX` 里的数值当成内存地址，打印该地址处的 ASCII 字符串”。如果你错写成了 `da poi(rdx)`，`poi(rdx)` 会先把 `RDX` 指向的前 8 字节字符（如 `"WinDbg m"` = `0x6d206762446e6957`）当成一个新指针再去解引用，结果必然报错 `Memory access error`！只有当寄存器存放的是“指向指针的指针（`char **`，例如 `argv`）”时，才需要用 `poi()` 解一层引用（如 `da poi(@rdx+8)` 查看 `argv[1]`）。
> 2. **地雷二：WinDbg 默认采用十六进制（Hex）！** 在 WinDbg 里输入 `u @rip L10`，打印的是 **`0x10` = 16 条**指令而不是 10 条！如果你想输入十进制数字，必须在前面显式加上 `0n` 前缀（例如 `0n10` 表示十进制 10；`? 0x28` 可快速做进制换算，输出 `Evaluate expression: 40 = 00000000'00000028`）。
> 3. **地雷三：`da`（ASCII）vs `du`（Unicode UTF-16LE）！** C 标准库 `char *` 字符串（如 Bomb Lab）每个字符占 1 字节，用 `da` 查看；而 Windows 原生宽字符 API（`wchar_t *` / `LPWSTR`，如 `MessageBoxW`、`CreateFileW`）每个英文字母占 2 字节（如 `'W'` 存为 `57 00`），如果误用 `da` 会只看到首字母 `"W"` 就被 `0x00` 截断，必须改用 **`du`**！
> 4. **地雷四：在 `test eax, eax` 之前手快改了 `r zf=1`！** 如果程序停在 `test eax, eax`（尚未执行它）时你就改了 `r zf=1`，下一拍 CPU 执行 `test eax, eax` 时会**立刻根据 `EAX=1` 重新把 `ZF` 刷回 `0`**，你的修改瞬间作废！正确做法只有两种：要么在 `test` **之前**改 `r eax=0`，要么单步过 `test` 停在 `jne` 处再改 `r zf=1`。

---

## 课后动手小练习

### 练习 1：手算 `RIP` 相对寻址目标地址，并写出对应 WinDbg 检查命令

假设你在 WinDbg 中反汇编一个开启了 ASLR 的 Windows x64 版 `bomb.exe` 的 `phase_1`，看到如下机器码与汇编片段：

```asm
00007ff6`92001450 48 83 ec 28          sub     rsp, 28h
00007ff6`92001454 48 8d 15 a5 2b 00 00 lea     rdx, [bomb+0x4000]
00007ff6`9200145b e8 30 ff ff ff       call    bomb!strings_not_equal
00007ff6`92001460 85 c0                test    eax, eax
00007ff6`92001462 74 05                je      00007ff6`92001469
00007ff6`92001464 e8 a7 02 00 00       call    bomb!explode_bomb
00007ff6`92001469 48 83 c4 28          add     rsp, 28h
00007ff6`9200146d c3                   ret
```

请回答以下 3 个问题：
1. 根据机器码 `48 8d 15 a5 2b 00 00` 手算验证：`lea` 指令算出的 `RDX` 完整 64 位虚拟地址究竟是多少？这同时也反推出 `bomb` 模块本次的加载基址是多少？
2. 当程序刚好停在 ``00007ff6`9200145b``（`call bomb!strings_not_equal`）时，用哪两条 WinDbg 命令可以分别打印出“用户输入字符串”与“目标正确口令”？
3. 对比本课正文的 `phase_1`，这里用的是 ``je 00007ff6`92001469`` 而不是 `jne`——请说明当 `strings_not_equal` 返回 `0`（匹配成功）时，`je` 是跳转还是顺落（fall-through）？

<details><summary>点击查看参考答案与解析</summary>

1. **手算 `RIP` 相对有效地址与模块基址**：
   - `lea` 指令起始地址为 `0x00007ff6_92001454`，长度为 **7 字节**，因此基准 `Next RIP` 为下一条指令地址 **`0x00007ff6_9200145b`**；
   - 末尾 4 字节 `a5 2b 00 00` 按小端序解析为 32 位有符号偏移 **`+0x00002ba5`**；
   - 相加得有效地址：
     $$\text{RDX} = \text{0x00007ff6\_9200145b} + \text{0x2ba5} = \mathbf{0x00007ff6\_92004000}$$
   - 又因为反汇编注释写着 `[bomb+0x4000]`，因此反推出本次 ASLR 赋予 `bomb` 模块的加载基址为 **`0x00007ff6_92000000`**！
2. **两条 WinDbg 打印命令**：
   - 打印第 1 参数（用户输入字符串）：**`da @rcx`**
   - 打印第 2 参数（目标正确口令）：**`da @rdx`**（或直接 **``da 00007ff6`92004000``** / **`da bomb+0x4000`**）
3. **`je` 的分支方向**：
   - 当两串相等时，`strings_not_equal` 返回 `EAX = 0`；
   - `test eax, eax` 把 **`ZF` 置 `1`**；
   - **`je`（Jump if Equal / `ZF == 1`）条件成立，直接跳转到 ``00007ff6`92001469``**，完美跨过 ``00007ff6`92001464`` 的 `call bomb!explode_bomb`，执行 `add rsp, 28h; ret` 拆弹成功！反之若返回非零，则 `ZF = 0`，`je` 不跳，顺落（fall-through）执行 `call bomb!explode_bomb`。

</details>

---

### 练习 2：标志位与时机陷阱排查——为什么他的 `r zf=1` 失败了？

一位同学在 WinDbg 调试下面三行指令时，想绕过引爆分支。当前 `EAX = 0xFFFFFFFF`（非零失败返回值），`RAX` 高 32 位原本为 `0x11223344`。他**停在地址 `0x40131e`（即将执行 `test eax, eax`）** 时，敲下：

```text
0:000> r zf=1
0:000> g
```

指令片段如下：
```asm
  40131e: 85 c0    test   eax, eax
  401320: 75 05    jne    401327       ; 跳往 explode_bomb
  401322: 48 83 c4 28  add rsp, 0x28
```

请回答：
1. 敲完 `g` 后，炸弹会爆炸吗？请精确写出执行完 `0x40131e: test eax, eax` 后 `ZF`、`SF`、`CF`、`OF` 的值以及 `RAX` 是否发生变化！
2. 给出 **3 种不同的正确 WinDbg 绕过操作**（说明每种操作该停在哪一条指令、输入哪一条命令）。

<details><summary>点击查看参考答案与解析</summary>

1. **会直接爆炸！**
   - 因为他停在 `0x40131e` 时 `test eax, eax` **还没有执行**！虽然他手动把 `ZF` 改成了 `1`，但敲 `g` 后的第一条指令就是 `test eax, eax`；
   - `test eax, eax` 计算 `0xFFFFFFFF & 0xFFFFFFFF = 0xFFFFFFFF`（非零，且最高位 bit 31 为 `1`），立刻刷新所有相关标志位：
     - **`ZF = 0`**（刚设的 `1` 被无情覆写回 `0`！）
     - **`SF = 1`**（32 位结果的最高位为 1）
     - **`CF = 0`**（`TEST` 强制清零 `CF`）
     - **`OF = 0`**（`TEST` 强制清零 `OF`）
   - 注意 **`RAX` 的值完全不变**（仍是 `0x11223344_FFFFFFFF`），因为 `TEST` 只更新标志位，**绝不写入目的操作数**（所以既不改 `EAX`，也不会触发 32 位写零扩展清空 `RAX` 高 32 位！）。
   - 随后 `0x401320: jne 0x401327` 检测到 `ZF == 0`，果断跳向 `explode_bomb`！
2. **3 种正确的 WinDbg 绕过操作**：
   - **方法 1（停在 `0x40131e` 改返回值）**：执行 **`r eax=0`** 再 `g`（`test eax, eax` 算出 `0 & 0 = 0` → `ZF=1` → `jne` 不跳；顺带一提 `r eax=0` 会把 `RAX` 变为 `0`）；
   - **方法 2（单步过 `test`，停在 `0x401320` 改标志位）**：先执行 **`p`** 走过 `test eax, eax`，再执行 **`r zf=1`**，然后 `g`；
   - **方法 3（停在 `0x401320` 直接劫持指令指针 `RIP`）**：执行 **`r rip=0x401322`**，直接把 `RIP` 指向安全路径 `add rsp, 0x28`，跳过整个 `jne` 分支再 `g`！

</details>

---

### 练习 3：双平台实操迁移——把 5 步 WinDbg 拆弹流完整翻译成 Linux GDB 命令

如果你在 Linux 下拿到了原版 System V AMD64 编译的 ELF 文件 `./bomb`，请把以下 5 步 Windows x64 WinDbg 操作精确翻译成对应的 Linux GDB 命令（**特别注意参数寄存器的 ABI 切换与语法切换！**）：

1. 启动后确认使用 Intel 语法；
2. 同时给 `explode_bomb` 和 `phase_1` 下断点；
3. 反汇编整个 `phase_1` 函数；
4. 停在 `call strings_not_equal` 处，分别打印第 1 参数（用户输入）和第 2 参数（目标口令）的 ASCII 字符串；
5. 命中 `explode_bomb` 断点时打印调用栈回溯。

<details><summary>点击查看参考答案与解析</summary>

对应的 Linux System V AMD64 GDB 完整命令如下（注意第 4 步寄存器的本质区别！）：

1. **切换 Intel 语法**：
   ```gdb
   set disassembly-flavor intel
   ```
2. **部署防爆与目标断点**：
   ```gdb
   b explode_bomb
   b phase_1
   ```
3. **反汇编整个 `phase_1`**：
   ```gdb
   disas phase_1
   ```
4. **打印第 1 参数与第 2 参数 ASCII 字符串（核心 ABI 切换！）**：
   - Windows x64（WinDbg）用 `RCX`（第 1 参）和 `RDX`（第 2 参）：`da @rcx` 与 `da @rdx`；
   - Linux System V AMD64（GDB）用 **`RDI`（第 1 参）**和 **`RSI`（第 2 参）**：
   ```gdb
   x/s $rdi
   x/s $rsi
   ```
5. **查看调用栈回溯**：
   ```gdb
   bt
   ```

掌握这套“WinDbg ↔ GDB 思维与 ABI 双语切换”，以后无论是 Windows PE 还是 Linux ELF，你都能如鱼得水、无缝切换！

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[逆向终极试炼场——CMU Binary Bomb Lab 拆弹实验室全览与实战导引](./65-cmu-binary-bomb-lab-intro-architecture-1001-x86-64-assembl.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[CMU 二进制炸弹实验复盘——六阶段拆弹通法与双平台实战总结](./67-cmu-binary-bomb-lab-outro-architecture-1001-x86-64-assembl.md)

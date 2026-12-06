# 函数参数栈传递机制、GDB 动态调试与 Python 测试脚本架构（Pwntools & GDB for Buffer Overflow w/ Arguments - PicoCTF 2022 #43 'buffer-overflow2'）

> 📍 **当前位置**：[首页](../../README.md) › [🧭 通关向导](../../LEARNING-PATH.md) › [阶段 4](../README.md) › [4.3 二进制安全实战（PicoCTF BinExp）](./README.md) › 第 7 / 10 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [阶段 4：系统化静态/动态分析 + Windows PE/x64dbg 过渡 + 刷题通关](../README.md) |
> | **所属课程** | [4.3 John Hammond — PicoCTF 2022 Binary Exploitation](./README.md)（第 7 / 10 课） |
> | **原视频直达** | [Pwntools & GDB for Buffer Overflow w/ Arguments (PicoCTF 2022 #43 'buffer-overflow2')](https://www.youtube.com/watch?v=26mEa1Ojux8&list=PL1H1sBF1VAKUBfdObXv_MeS4s3n8qwgeU&index=7) |
> | **时长 / 章节范围** | 50:19 |
> | **前置知识** | 32 位 x86 与 64 位 x86-64 函数调用约定基础、栈帧布局、GDB 基础断点命令与 Python 3 基础语法 |
> | **资料溯源与严谨度** | 基于本集原视频元数据与对应核心逆向技术原理编写，原样本逐帧细节与偏移请对照原视频；本文全部实验均采用无害的本地自编译安全代码，演示 32 位与 64 位参数传递汇编对照、GDB 只读帧核查、Python 进程交互测试框架原理与现代控制流防护，不含任何利用载荷、崩溃输入或题目 Flag |

---

## 本节学习目标

学完这一课，你将能够：

1. 准确区分 **32 位 x86 `cdecl`**（参数经由栈自右向左传递）与 **64 位 x86-64 System V AMD64 ABI**（前六个整型参数经由寄存器传递）在栈帧结构与反汇编指令上的本质差异。
2. 从底层内存模型理解带参数函数调用中，保存返回地址（Saved EIP）与调用者参数槽位在栈上紧密相邻的结构特征，并把握其对应的**内存安全（Memory Safety）**与**控制流完整性（Control-Flow Integrity）**风险边界。
3. 使用 `gcc -m32 -c`、`objdump` 与 `gdb -batch` 在本机静态对比并动态核查函数入口处的参数寄存器、栈帧指针与返回地址。
4. 理解安全工程测试框架（如 `pwntools`）底层依赖的字节序打包（`struct`）、进程管道通信（`subprocess`）与 ELF 属性审计原理，并能用纯 Python 标准库编写可复用的合规测试脚本。

---

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **ABI (Application Binary Interface)** | 应用二进制接口 | 约束函数传参顺序、寄存器归属、栈对齐与返回值位置的底层二进制契约 |
| **cdecl Calling Convention** | 32 位 C 调用约定 | x86 Linux 默认约定：参数自右向左压栈，由调用者负责恢复 `ESP` 栈平衡 |
| **System V AMD64 ABI** | Linux x86-64 调用约定 | 64 位 Linux 标准约定：前 6 个整型参数依次使用 `RDI/RSI/RDX/RCX/R8/R9` 传递 |
| **Callee / Caller** | 被调用者 / 调用者 | 发起 `call` 的函数称为调用者，接收参数并执行目标逻辑的函数称为被调用者 |
| **Saved Return Address** | 保存的返回地址 | 执行 `call` 指令时自动压入栈顶的下一条指令地址，`ret` 执行时将其弹出恢复控制流 |
| **Endianness (Little-Endian)** | 字节序（小端序） | x86/x86-64 的多字节整数存储方式：低有效字节存放在内存低地址端 |
| **Byte Packing (`p32` / `struct.pack`)** | 字节序列打包 | 将整数按指定宽度与字节序转换为原始字节流（如 `struct.pack("<I", val)`） |
| **IPC (Inter-Process Communication)** | 进程间通信 | 测试脚本通过标准输入/输出管道（`stdin`/`stdout`）与待测程序自动交互的底层机制 |
| **Control-Flow Integrity (CFI)** | 控制流完整性保护 | 通过编译器与硬件指令（如 Intel CET `endbr64`）约束间接跳转与函数返回目标的防御体系 |
| **GDB Batch Mode** | GDB 批处理调试模式 | 使用 `gdb -q -batch -ex ...` 以非交互方式自动执行断点检查与寄存器采样 |

---

## 一、课程核心概念：带参数函数的栈帧布局与架构演进

在上一课了解 64 位无参函数返回流的基础上，本课（PicoCTF 2022 `buffer-overflow2`）将关注点聚焦到一个关键的底层结构问题：**当目标函数不仅被调用，还要求校验特定传入参数时，参数在内存中究竟存放在哪里？**

从高层内存安全机理概括：在采用 `cdecl` 约定的 32 位 x86 程序中，函数参数位于保存返回地址（Saved EIP）正上方的高地址栈区；一旦栈上存在无边界写入缺陷且未启用现代栈保护，越界数据在影响控制流的同时，也会同步破坏或覆盖相邻栈帧中预期读取的参数槽位。在软件安全领域，这类问题集中体现了**内存安全（Memory Safety）**与**控制流完整性（Control-Flow Integrity）**两大核心防线的重要性。

观察 32 位 `cdecl` 调用一个双参数函数 `verify_tags(tag_a, tag_b)` 时形成的标准栈帧布局：

```text
高地址 (High Memory Address)
+--------------------------------------------------+
| 参数 2: tag_b (4 字节，先压栈)                    |  [EBP + 0x0c]
+--------------------------------------------------+
| 参数 1: tag_a (4 字节，后压栈)                    |  [EBP + 0x08]
+--------------------------------------------------+
| 保存的返回地址 (Saved EIP，由 call 指令自动压栈)   |  [EBP + 0x04]  <-- 函数返回后的下一条指令
+--------------------------------------------------+
| 保存的调用者帧基址 (Saved EBP，由 push ebp 压栈)  |  [EBP + 0x00]  <-- 当前 EBP 指向此处
+--------------------------------------------------+
| 局部变量区域 (如字符缓冲区、临时变量)              |  [EBP - 0x04] .. [ESP]
|   缓冲区写入方向：从低地址向高地址增长  ↑         |
+--------------------------------------------------+  <-- 当前 ESP 指向栈顶
低地址 (Low Memory Address，栈帧整体向下分配 ↓)
```

对照上图的栈内存索引，即可看出 32 位 `cdecl` 与 64 位 System V AMD64 ABI 的显著差异：

| 对比维度 | 32 位 x86 (`cdecl`) | 64 位 x86-64 (System V AMD64 ABI) |
| :--- | :--- | :--- |
| **前 2 个整型参数传递方式** | 经由栈内存：`[EBP+0x08]`、`[EBP+0x0c]` | 经由寄存器：`RDI`（`EDI`）、`RSI`（`ESI`） |
| **压栈 / 传参顺序** | 从右向左依次 `push` | 前 6 个用 `RDI/RSI/RDX/RCX/R8/R9`，超出才入栈 |
| **返回地址宽度** | 4 字节（`Saved EIP`） | 8 字节（`Saved RIP`） |
| **栈空间清理职责** | 调用者执行 `add esp, N` | 寄存器传参无需清理；栈参数由调用者平衡 |
| **现代硬件间接跳转防护** | 传统样本通常无 CET 插桩 | 现代 Ubuntu GCC 默认生成 `endbr64` 入口标记 |

> [!TIP]
> **逆向视角衔接：在反汇编与反编译中秒辨“参数”与“局部变量”**
> 阅读 32 位 x86 汇编时，以 `EBP` 为基准的正偏移（`[ebp+0x8]`、`[ebp+0xc]`）几乎总是**函数传入参数**，而负偏移（`[ebp-0x4]`、`[ebp-0x20]`）几乎总是**局部栈变量**。切换到 64 位 x86-64 时，如果在函数序言后立即看到 `mov [rbp-0x4], edi` 与 `mov [rbp-0x8], esi`，那并不是局部变量初始化，而是未开启优化（`-O0`）的编译器把寄存器参数暂存到栈槽以便调试器观察。

---

## 二、静态反汇编实验：对照 32 位与 64 位双参数汇编

为了在不依赖外部题目样本的前提下直观验证上述 ABI 规律，我们在本地编写一段完全安全、只执行常量比对的 C 代码 `args_abi_lab.c`，分别编译为 **32 位 `elf32-i386` 目标文件** 与 **64 位 `elf64-x86-64` 目标文件** 并使用 `objdump` 反汇编对照。

创建 `args_abi_lab.c`：

```c
/* 无害本地 ABI 教学样本：演示双参数函数的 32 位与 64 位调用约定差异 */
unsigned int verify_tags(unsigned int tag_a, unsigned int tag_b) {
    /* 仅执行无害算术组合校验，便于在反汇编中追踪两个参数的来源位置 */
    if (tag_a == 0x11223344U && tag_b == 0x55667788U) {
        return 1U;
    }
    return 0U;
}

unsigned int run_audit(void) {
    unsigned int status = verify_tags(0x11223344U, 0x55667788U);
    return status;
}
```

### 1. 编译 32 位目标文件并查看 `cdecl` 汇编

```bash
gcc -m32 -c -O0 -fno-pie -fno-stack-protector args_abi_lab.c -o args32.o
objdump -d -M intel args32.o
```

实测反汇编输出（附逐行解析）：

```nasm
00000000 <verify_tags>:
   0:   55                      push   ebp                         ; 保存调用者栈基址
   1:   89 e5                   mov    ebp,esp                     ; 建立当前函数栈基址
   3:   81 7d 08 44 33 22 11    cmp    DWORD PTR [ebp+0x8],0x11223344 ; 读取参数 1 (tag_a)，注意机器码小端序 44 33 22 11
   a:   75 10                   jne    1c <verify_tags+0x1c>       ; 不等则跳转返回 0
   c:   81 7d 0c 88 77 66 55    cmp    DWORD PTR [ebp+0xc],0x55667788 ; 读取参数 2 (tag_b)，位于 [ebp+0xc]
  13:   75 07                   jne    1c <verify_tags+0x1c>
  15:   b8 01 00 00 00          mov    eax,0x1                     ; 返回值通过 EAX 传回
  1a:   eb 05                   jmp    21 <verify_tags+0x21>
  1c:   b8 00 00 00 00          mov    eax,0x0
  21:   5d                      pop    ebp
  22:   c3                      ret                                ; 弹出 [ebp+0x4] 返回地址至 EIP

00000023 <run_audit>:
  23:   55                      push   ebp
  24:   89 e5                   mov    ebp,esp
  26:   83 ec 10                sub    esp,0x10
  29:   68 88 77 66 55          push   0x55667788                  ; cdecl 自右向左：先压入参数 2
  2e:   68 44 33 22 11          push   0x11223344                  ; 再压入参数 1
  33:   e8 fc ff ff ff          call   34 <run_audit+0x11>         ; 压入返回地址并调用 verify_tags
  38:   83 c4 08                add    esp,0x8                     ; 调用者回收 2 个 4 字节参数槽 (8 字节)
  3b:   89 45 fc                mov    DWORD PTR [ebp-0x4],eax
  3e:   8b 45 fc                mov    eax,DWORD PTR [ebp-0x4]
  41:   c9                      leave
  42:   c3                      ret
```

### 2. 编译 64 位目标文件并查看寄存器传参与 `endbr64`

```bash
gcc -c -O0 -fstack-protector-strong args_abi_lab.c -o args64.o
objdump -d -M intel args64.o
```

实测反汇编输出：

```nasm
0000000000000000 <verify_tags>:
   0:   f3 0f 1e fa             endbr64                            ; Intel CET 间接分支目标标记 (现代 CFI)
   4:   55                      push   rbp
   5:   48 89 e5                mov    rbp,rsp
   8:   89 7d fc                mov    DWORD PTR [rbp-0x4],edi     ; 将寄存器参数 1 (EDI) 暂存到局部栈槽
   b:   89 75 f8                mov    DWORD PTR [rbp-0x8],esi     ; 将寄存器参数 2 (ESI) 暂存到局部栈槽
   e:   81 7d fc 44 33 22 11    cmp    DWORD PTR [rbp-0x4],0x11223344
  15:   75 10                   jne    27 <verify_tags+0x27>
  17:   81 7d f8 88 77 66 55    cmp    DWORD PTR [rbp-0x8],0x55667788
  1e:   75 07                   jne    27 <verify_tags+0x27>
  20:   b8 01 00 00 00          mov    eax,0x1
  25:   eb 05                   jmp    2c <verify_tags+0x2c>
  27:   b8 00 00 00 00          mov    eax,0x0
  2c:   5d                      pop    rbp
  2d:   c3                      ret

000000000000002e <run_audit>:
  2e:   f3 0f 1e fa             endbr64
  32:   55                      push   rbp
  33:   48 89 e5                mov    rbp,rsp
  36:   48 83 ec 10             sub    rsp,0x10
  3a:   be 88 77 66 55          mov    esi,0x55667788              ; 参数 2 直接装入 ESI，不压栈
  3f:   bf 44 33 22 11          mov    edi,0x11223344              ; 参数 1 直接装入 EDI，不压栈
  44:   e8 00 00 00 00          call   49 <run_audit+0x1b>
  49:   89 45 fc                mov    DWORD PTR [rbp-0x4],eax
  4c:   8b 45 fc                mov    eax,DWORD PTR [rbp-0x4]
  4f:   c9                      leave
  50:   c3                      ret
```

这两段真实反汇编把架构差异展露无遗：32 位 `verify_tags` 直接从 `[ebp+0x8]` 与 `[ebp+0xc]`（返回地址上方）读取参数；而 64 位 `verify_tags` 从寄存器 `edi`/`esi` 接收参数，并且现代 GCC 自动在函数入口插入了 `endbr64` 作为间接跳转校验锚点。

---

## 三、GDB 只读动态调试与 Python 自动化测试框架原理

在二进制审计与软件质量保证实践中，规范的分析验证通常遵循“静态先行、动态核验、自动化回归”四步闭环：

```mermaid
flowchart LR
    A["源码边界与接口审查"] --> B["ELF 防护属性与反汇编核查"]
    B --> C["GDB 只读断点验证寄存器与栈帧"]
    C --> D["Python 自动化回归与合规测试"]
```

原视频中还介绍了 `pwntools` 与 GDB 的联合使用方式。从软件工程视角看，`pwntools` 本质上是把二进制解析、字节序序列化、进程/网络 I/O 以及调试器拉起封装成了统一的 Python API。看清其核心模块与 Python 标准库及系统 CLI 的对应关系，就能彻底打破工具黑盒：

| `pwntools` 核心模块 / API | 对应 Python 标准库或系统 CLI | 核心工程职责与底层原理 |
| :--- | :--- | :--- |
| `ELF("./target")` / `checksec` | `readelf -h/-l/-d/-s`、`nm -D -u`、`objdump` | 解析 ELF 架构、符号地址、节偏移以及 PIE/RELRO/Canary/NX 防护属性 |
| `p32(val)` / `u32(data)`（及 `p64`/`u64`） | `struct.pack("<I", val)` / `struct.unpack("<I", data)[0]` | 按目标架构位宽与字节序（小端/大端）执行整数与原始字节流互转 |
| `process(["./target"])` / `remote(host, port)` | `subprocess.Popen` / `socket.create_connection` | 通过管道或 TCP 套接字与待测程序收发字节流，实现自动化交互测试 |
| `gdb.attach(proc, gdbscript=...)` / `gdb.debug(...)` | `gdb -p <PID>` / `gdb -q -batch -ex ... ./target` | 自动附加或启动 GDB 并注入断点脚本，实现可复现的动态状态采样 |
| `context.arch` / `context.endian` | 显式传入架构参数或 `struct` 格式前缀（`<`/`>`） | 统一管理当前目标的字长、字节序与日志级别，避免 32/64 位混用出错 |

下面我们先用本地安全程序在 GDB 中分别完成 64 位寄存器传参与 **32 位 `cdecl` 栈帧布局**的只读动态核查，再用纯 Python 标准库（`struct`、`subprocess` 搭配 `readelf`/`nm`）实现一套透明可复用的合规测试与防护审计脚本。

### 1. 构建带边界保护的本地安全程序 `safe_service.c`

```c
#include <stdio.h>
#include <stdint.h>
#include <string.h>

/* 双参数校验函数：演示带边界与格式化解析的安全审计入口 */
static int check_audit_tags(uint32_t tag_a, uint32_t tag_b) {
    if (tag_a == 0x11223344U && tag_b == 0x55667788U) {
        printf("STATUS=PASS tag_a=0x%08x tag_b=0x%08x\n", tag_a, tag_b);
        return 0;
    }
    printf("STATUS=MISMATCH tag_a=0x%08x tag_b=0x%08x\n", tag_a, tag_b);
    return 1;
}

int main(void) {
    char line[64];
    uint32_t a = 0, b = 0;

    printf("请输入两个十六进制标签 (例如 11223344 55667788): ");
    fflush(stdout);
    /* 严格限定最大读取字节数为 sizeof(line)，杜绝栈缓冲区越界 */
    if (fgets(line, sizeof(line), stdin) == NULL) {
        fprintf(stderr, "未读取到输入\n");
        return 2;
    }
    if (sscanf(line, "%x %x", &a, &b) != 2) {
        fprintf(stderr, "输入格式无效，应为两个十六进制无符号整数\n");
        return 3;
    }
    return check_audit_tags(a, b);
}
```

使用全套现代安全选项编译：

```bash
gcc -O0 -g -Wall -Wextra \
    -fstack-protector-strong -fPIE -pie -Wl,-z,relro,-z,now \
    safe_service.c -o safe_service
```

### 2. 使用 GDB 批处理模式只读核查参数与栈帧

```bash
printf "11223344 55667788\n" > valid_input.txt
gdb -q -batch \
    -ex "break check_audit_tags" \
    -ex "run < valid_input.txt" \
    -ex "info registers edi esi rip rbp rsp" \
    -ex "info frame" \
    -ex "continue" \
    ./safe_service
```

实测输出：

```text
Breakpoint 1, check_audit_tags (tag_a=287454020, tag_b=1432778632) at safe_service.c:7
7	    if (tag_a == 0x11223344U && tag_b == 0x55667788U) {
edi            0x11223344          287454020
esi            0x55667788          1432778632
rip            0x5555555551fb      0x5555555551fb <check_audit_tags+18>
rbp            0x7fffffffd020      0x7fffffffd020
rsp            0x7fffffffd010      0x7fffffffd010
Stack level 0, frame at 0x7fffffffd030:
 rip = 0x5555555551fb in check_audit_tags (safe_service.c:7); saved rip = 0x555555555344
 called by frame at 0x7fffffffd0a0
 Saved registers:
  rbp at 0x7fffffffd020, rip at 0x7fffffffd028
STATUS=PASS tag_a=0x11223344 tag_b=0x55667788
[Inferior 1 (process 57004) exited normally]
```

从输出可以清晰印证：在进入 `check_audit_tags` 时，`edi` 准确承载 `0x11223344`，`esi` 准确承载 `0x55667788`，且 `saved rip`（`0x555555555344`）安全保存在 `rbp + 0x8`（`0x7fffffffd028`）处。

#### 对照实测：32 位 `cdecl` 栈帧与双参数槽只读核查（`x/4wx $ebp`）

回到原视频 `buffer-overflow2` 所处的 **32 位 x86 `cdecl`** 环境，我们还可以用 GDB 的 `x/4wx $ebp` 直接透视“Saved EBP → Saved EIP → 参数 1 → 参数 2”四个连续 4 字节栈槽在真实内存中的相邻排布。为了让纯 64 位 Linux（即便未安装 32 位 `libc`/`gcc-multilib`）也能零依赖一键复现，下面构建一个最小 32 位独立样本 `args32_gdb_lab.c`（通过 Linux 32 位 `sys_exit` 系统调用安全退出）：

```c
/* 无害 32 位 cdecl 本地调试样本（无需 32 位 libc，纯 64 位 Linux 可直接编译运行） */
unsigned int verify_tags(unsigned int tag_a, unsigned int tag_b) {
    if (tag_a == 0x11223344U && tag_b == 0x55667788U) {
        return 1U;
    }
    return 0U;
}

void _start(void) {
    unsigned int ok = verify_tags(0x11223344U, 0x55667788U);
    unsigned int code = ok ? 0U : 1U;
    __asm__ volatile ("mov $1, %%eax; mov %0, %%ebx; int $0x80" : : "r"(code) : "eax", "ebx");
    __builtin_unreachable();
}
```

编译为 32 位 ELF 并用 GDB 批处理模式只读检查 `$ebp` 起始的 4 个 32 位字（若本机已安装 `gcc-multilib`，也可按常规方式用 `gcc -m32 -O0 -g` 编译含 `main` 的 32 位程序进行同样检查）：

```bash
gcc -m32 -nostdlib -no-pie -O0 -g -fno-stack-protector args32_gdb_lab.c -o args32_gdb_lab
gdb -q -batch \
    -ex "break verify_tags" \
    -ex "run" \
    -ex "info registers ebp esp eip" \
    -ex "x/4wx \$ebp" \
    -ex "info frame" \
    -ex "continue" \
    ./args32_gdb_lab
```

实测输出：

```text
Breakpoint 1, verify_tags (tag_a=287454020, tag_b=1432778632) at args32_gdb_lab.c:3
3	    if (tag_a == 0x11223344U && tag_b == 0x55667788U) {
ebp            0xffffbda8          0xffffbda8
esp            0xffffbda8          0xffffbda8
eip            0x804900d           0x804900d <verify_tags+13>
0xffffbda8:	0xffffbdcc	0x0804904d	0x11223344	0x55667788
Stack level 0, frame at 0xffffbdb0:
 eip = 0x804900d in verify_tags (args32_gdb_lab.c:3); saved eip = 0x804904d
 Saved registers:
  ebp at 0xffffbda8, eip at 0xffffbdac
[Inferior 1 (process 104392) exited normally]
```

对照 `x/4wx $ebp` 连续打印出的 4 个 4 字节双字，第一节的理论栈帧图在真实内存中分毫不差地呈现出来：
- `0xffffbda8`（`[ebp+0x00]`）：`0xffffbdcc` → 保存的调用者帧基址（Saved EBP）；
- `0xffffbdac`（`[ebp+0x04]`）：`0x0804904d` → 保存的返回地址（Saved EIP，与 `info frame` 一致）；
- `0xffffbdb0`（`[ebp+0x08]`）：`0x11223344` → 第 1 个函数参数 `tag_a`；
- `0xffffbdb4`（`[ebp+0x0c]`）：`0x55667788` → 第 2 个函数参数 `tag_b`。

### 3. 纯 Python 标准库自动化测试与防护审计脚本 `audit_harness.py`

下面脚本完全使用 Python 3 标准库实现字节序验证、进程交互测试与 ELF 防护巡检，帮助理解 `pwntools` 等工具底层的工程原理：

```python
#!/usr/bin/env python3
"""安全自动化测试与字节序序列化演示脚本（纯 Python 标准库，无害回归测试）"""
import struct
import subprocess
import sys


def demo_endian_packing(value: int) -> None:
    """演示 32 位整数的小端序与大端序字节表示（对应 pwntools 中 p32 的底层逻辑）"""
    le_bytes = struct.pack("<I", value)  # '<I' 表示小端序 4 字节无符号整数
    be_bytes = struct.pack(">I", value)  # '>I' 表示大端序 4 字节无符号整数
    unpacked = struct.unpack("<I", le_bytes)[0]
    print(
        f"[字节序核查] 原值=0x{value:08x} | Little-Endian={le_bytes.hex(' ')} "
        f"| Big-Endian={be_bytes.hex(' ')} | 解包还原=0x{unpacked:08x}"
    )


def run_functional_test(binary: str, test_input: str) -> None:
    """通过 subprocess 与本地安全程序交互，验证正常输入与异常输入的边界行为"""
    proc = subprocess.run(
        [binary],
        input=test_input,
        text=True,
        capture_output=True,
        timeout=5,
        check=False,
    )
    print(f"[交互测试] 输入={test_input.strip()!r} -> 退出码={proc.returncode} | stdout={proc.stdout.strip()}")


def audit_elf_hardening(binary: str) -> None:
    """调用 readelf 与 nm -D 对可执行文件执行基础安全防护审计（兼容 stripped ELF）"""
    hdr = subprocess.run(["readelf", "-h", binary], text=True, capture_output=True, check=True).stdout
    phdr = subprocess.run(["readelf", "-l", binary], text=True, capture_output=True, check=True).stdout
    dyn = subprocess.run(["readelf", "-d", binary], text=True, capture_output=True, check=True).stdout
    syms = subprocess.run(["nm", "-D", "-u", binary], text=True, capture_output=True, check=True).stdout

    is_pie = "Type:" in hdr and "DYN" in hdr
    has_relro = "GNU_RELRO" in phdr
    has_bind_now = "BIND_NOW" in dyn
    if has_relro and has_bind_now:
        relro_mode = "Full"
    elif has_relro:
        relro_mode = "Partial"
    else:
        relro_mode = "None"
    has_canary = "__stack_chk_fail" in syms
    print(f"[防护审计] PIE={is_pie} | RELRO={relro_mode} | StackCanary={has_canary}")


if __name__ == "__main__":
    target = sys.argv[1] if len(sys.argv) > 1 else "./safe_service"
    demo_endian_packing(0x11223344)
    run_functional_test(target, "11223344 55667788\n")
    run_functional_test(target, "00000001 00000002\n")
    audit_elf_hardening(target)
```

运行该脚本：

```bash
python3 audit_harness.py ./safe_service
```

实测输出（对经过 `strip --strip-all` 剥离本地符号后的发布版同样有效）：

```text
[字节序核查] 原值=0x11223344 | Little-Endian=44 33 22 11 | Big-Endian=11 22 33 44 | 解包还原=0x11223344
[交互测试] 输入='11223344 55667788' -> 退出码=0 | stdout=请输入两个十六进制标签 (例如 11223344 55667788): STATUS=PASS tag_a=0x11223344 tag_b=0x55667788
[交互测试] 输入='00000001 00000002' -> 退出码=1 | stdout=请输入两个十六进制标签 (例如 11223344 55667788): STATUS=MISMATCH tag_a=0x00000001 tag_b=0x00000002
[防护审计] PIE=True | RELRO=Full | StackCanary=True
```

脚本中两处关键工程细节值得记住：第一，使用 `nm -D -u` 读取动态符号表 `.dynsym` 而非默认 `.symtab`，可避免审计已 `strip` 的生产二进制时触发 `nm: no symbols` 错误；第二，仅有程序头 `GNU_RELRO` 只能确认启用了 **Partial RELRO**，必须同时在动态节 `readelf -d` 中检测到 `BIND_NOW` 标志（对应编译选项 `-Wl,-z,relro,-z,now`），才能确认已启用 **Full RELRO**（完整只读重定位，彻底锁死 GOT 表）。

> [!TIP]
> **逆向视角衔接：用 GDB 批处理与 Python 测试套提升分析复现效率**
> 在日常二进制逆向、补丁验证或崩溃分诊中，手工逐条在 GDB 里敲命令极易漏步骤。把高频检查写成 `gdb -batch -ex ...` 脚本并配合 Python `subprocess` 收集结构化日志，可以快速复现函数入口状态、比对补丁前后的寄存器变化，且天然适合接入持续集成（CI）安全门禁。

---

> [!WARNING]
> **常见坑点与安全开发警示**
> 1. **切勿混淆 32 位与 64 位字节宽度与 ABI**：在分析 ELF 或编写二进制序列化解析代码时，必须先用 `file` 确认目标架构（`ELF 32-bit` 还是 `ELF 64-bit`）和字节序（`LSB` 还是 `MSB`），避免把 `<I`（4 字节）与 `<Q`（8 字节）混用，或把栈传参逻辑套用到寄存器传参环境。
> 2. **警惕输入缓冲未刷新导致的交互挂起**：在 C 程序通过管道与自动化测试脚本通信时，若 `printf` 后未调用 `fflush(stdout)`，标准输出可能处于全缓冲模式导致测试脚本超时卡死。
> 3. **严守授权与防御研究边界**：GDB 调试与 Python 自动化进程测试仅限用于本地自编译样本、自有工程回归测试或官方授权教学靶场。

---

## 四、针对控制流劫持与参数破坏的现代纵深防御体系

现代操作系统与编译器围绕“杜绝越界写入 + 保护返回地址与控制流 + 降低地址可预测性”构建了多层协同防线：

| 防护层级 | 核心技术 / 编译选项 | 防御机理说明 |
| :--- | :--- | :--- |
| **安全输入与类型校验** | `fgets` / `snprintf` + 返回值核验 | 在源码入口处显式限定字节上限，并校验解析个数与边界范围 |
| **栈完整性保护** | `-fstack-protector-strong` | 在局部缓冲区与返回地址之间插入高熵随机金丝雀，返回前强制校验 |
| **控制流完整性（CFI / CET）** | `-fcf-protection=full`（`endbr64` + Shadow Stack） | 借助硬件影子栈单独保存返回地址备份，并限制间接跳转只能落入合法入口 |
| **地址布局随机化** | `-fPIE -pie` + 内核 ASLR | 每次启动进程随机化代码段、栈区与动态库加载基址 |
| **内存与未定义行为检测** | `-fsanitize=address,undefined` | 在研发测试期自动捕获栈越界、整数溢出与非法指针解引用 |

---

## 课后动手小练习

### 练习 1：解析 32 位 `cdecl` 的 `[ebp+0x8]` 偏移由来

回顾第二节 `args32.o` 的反汇编结果：`run_audit` 先压入参数 2，再压入参数 1，随后执行 `call`。请结合栈帧结构说明，为什么在进入 `verify_tags` 并执行 `push ebp; mov ebp, esp` 后，第一个参数恰好位于 `[ebp+0x8]` 而不是 `[ebp+0x4]`？

<details>
<summary>点击查看参考答案与解析</summary>

在 32 位 x86 架构中，每个栈槽宽度为 4 字节。进入函数并建立栈基址后，`[ebp+0x0]` 存放的是 `push ebp` 保存的调用者旧帧指针，`[ebp+0x4]` 存放的是 `call` 指令自动压栈的 4 字节返回地址（Saved EIP）；因此紧邻其上的第一个函数参数自然落在 `[ebp+0x8]`，第二个参数落在 `[ebp+0xc]`。

</details>

---

### 练习 2：为什么 64 位编译输出中出现了 `endbr64`？

在第二节 64 位反汇编输出 `args64.o` 中，`verify_tags` 与 `run_audit` 的第一条指令均为 `endbr64`。请思考这条指令在支持 Intel CET 的处理器与不支持 CET 的旧处理器上分别会如何表现？

<details>
<summary>点击查看参考答案与解析</summary>

`endbr64`（End Branch 64-bit）是 Intel CET 间接分支追踪（IBT）机制的合法跳转目标标记。在启用 CET 的现代处理器上，任何间接跳转或间接调用必须落到 `endbr64` 指令上，否则触发异常拦截；而在不支持 CET 的旧处理器上，该指令编码被解码为无副作用的 `NOP`（空操作），从而实现了向后兼容。

</details>

---

### 练习 3：完善 `audit_harness.py` 的边界输入回归测试

在第三节 `audit_harness.py` 中，我们只测试了正常格式输入。请思考在针对 `safe_service` 编写完整安全回归用例时，还应当补充哪两类边界测试用例（如空输入、超长合法字符流或格式错误输入），并预期程序返回什么退出码？

<details>
<summary>点击查看参考答案与解析</summary>

至少应补充两类边界回归测试：
1. **格式错误或缺失字段输入**（例如 `"invalid_input\n"` 或空输入 `""`）：验证 `sscanf` 返回值校验生效，程序安全退出并返回预期非零错误码（`3` 或 `2`），不发生未初始化变量使用。
2. **超出缓冲区长度的正常字符输入**（例如长度超过 64 字节的纯文本行）：验证 `fgets(line, sizeof(line), stdin)` 严格截断读取且不触发崩溃或栈破坏，程序仍按既定逻辑返回有效状态码。

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[64 位 x86-64 栈帧布局、栈对齐与控制流防护](./06-x64-ret2win-linux-buffer-overflow-picoctf-2022-41-x-sixty.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[栈金丝雀（Stack Canary）实现机理、静态缺陷模型与现代随机化防御](./08-pwn-bruteforcing-stack-canaries-picoctf-2022-44-buffer-ove.md)

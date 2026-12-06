# 32 位 x86 Linux 栈缓冲区溢出原理与防御（32-bit x86 LINUX BUFFER OVERFLOW - PicoCTF 2022 #31 'buffer-overflow1'）

> 📍 **当前位置**：[首页](../../README.md) › [🧭 通关向导](../../LEARNING-PATH.md) › [阶段 4](../README.md) › [4.3 二进制安全实战（PicoCTF BinExp）](./README.md) › 第 4 / 10 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [阶段 4：系统化静态/动态分析 + Windows PE/x64dbg 过渡 + 刷题通关](../README.md) |
> | **所属课程** | [4.3 John Hammond — PicoCTF 2022 Binary Exploitation](./README.md)（第 4 / 10 课） |
> | **原视频直达** | [32-bit x86 LINUX  BUFFER OVERFLOW (PicoCTF 2022 #31 'buffer-overflow1')](https://www.youtube.com/watch?v=k4hqdVo3cqk&list=PL1H1sBF1VAKUBfdObXv_MeS4s3n8qwgeU&index=4) |
> | **时长 / 章节范围** | 44:26 |
> | **前置知识** | C 语言函数调用与字符数组、x86 汇编寄存器基础、Linux ELF 文件结构与 GDB 基础操作 |
> | **资料溯源与严谨度** | 基于本集原视频元数据与对应核心逆向技术原理编写，原样本逐帧细节与偏移请对照原视频；本文全部实验采用无害的本地自编译代码演示 32 位栈帧结构、静态反汇编与安全防护校验，不含任何利用载荷、崩溃输入或题目 Flag |

---

## 本节学习目标

学完这一课，你将能够：

1. 准确绘制 **32 位 x86 Linux（`elf32-i386`）** 进程的函数栈帧布局，理解 `ESP`、`EBP`、`EIP`、局部变量缓冲区与保存返回地址（Saved Return Address）之间的内存相邻关系。
2. 从底层原理理解无边界输入函数引发**栈缓冲区溢出（Stack Buffer Overflow）**与控制流破坏的根本成因，以及 x86 **小端序（Little-Endian）**的字节存放规律。
3. 使用 `gcc -m32 -c` 与 `objdump` 在本机亲手反汇编 32 位函数，对比未开启保护与开启 **Stack Canary** 后的汇编指令差异。
4. 运用 `fgets` 安全重写输入逻辑，并借助 `readelf`、`nm` 与 `gdb` 验证现代二进制程序的核心防护属性（Canary、PIE、NX、RELRO）。

---

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **Stack Frame** | 函数栈帧 | 每次函数调用在进程栈区分配的独立内存区域，保存参数、返回地址、旧帧指针与局部变量 |
| **Return Address** | 返回地址 | 执行 `call` 指令时自动压栈的下一条指令地址，`ret` 指令会将其弹出并恢复到 `EIP` |
| **EIP / ESP / EBP** | 指令指针 / 栈顶 / 栈基址 | 32 位 x86 控制执行流与管理当前栈帧的三个核心寄存器（64 位对应为 `RIP/RSP/RBP`） |
| **cdecl Calling Convention** | 32 位 C 调用约定 | x86 Linux 常用约定：参数自右向左压栈传递，函数返回后由调用者平衡栈指针 |
| **Stack Buffer Overflow** | 栈缓冲区溢出 | 向栈上固定长度数组写入超长数据并越界覆盖相邻控制元数据的一类典型内存安全缺陷 |
| **Little-Endian** | 小端字节序 | x86/x86-64 采用的多字节存储顺序：数值的最低有效字节存放在内存的低地址处 |
| **Stack Canary** | 栈金丝雀（栈保护哨兵） | 编译器插桩在局部变量与返回地址之间的随机校验值，函数返回前若发现被篡改则立即中止进程 |
| **PIE (Position-Independent Executable)** | 位置无关可执行文件 | 允许操作系统在每次加载可执行文件时随机化代码段基址，配合 ASLR 提升内存布局不可预测性 |
| **NX / DEP** | 栈不可执行保护 | 将栈区和数据段标记为仅可读写、不可执行（`RW`），阻断在数据区直接执行指令 |
| **RELRO (Relocation Read-Only)** | 重定位表只读保护 | 在程序动态链接解析完成后将全局偏移表（GOT）设为只读，防止运行时篡改函数指针表 |

---

## 一、课程背景与 32 位 x86 栈帧布局

在上一课了解安全隐患与 CVE 情报背景后，本课（PicoCTF 2022 `buffer-overflow1`）回到经典的二进制内存安全模型：**32 位 x86 Linux 可执行程序中的栈帧结构、偏移测定与返回地址保护**。与第 2 课 `buffer-overflow0`“仅因越界写入触发程序崩溃”不同，`buffer-overflow1` 进一步引入了**返回地址控制流重定向（即经典的 32 位 `ret2win` 概念模型——理解越界覆盖 `Saved EIP` 如何使 `ret` 转向程序内的特定目标函数）**，从而帮助学习者从本质上掌握为什么控制流元数据必须受到严格防护。

相比现代 64 位系统默认开启全套缓解机制，入门安全课程常用简化后的 32 位 x86 模型教学，原因是其栈结构高度直观：指针与寄存器统一为 **4 字节（32 位）**，且 `cdecl` 调用约定下函数参数、返回地址与局部缓冲区清晰地排列在同一片连续栈内存上。

观察下图所示的经典 32 位 x86 栈帧布局：

```text
高地址 (High Memory Address)
+-------------------------------------------+
| 调用者传入的参数 (arg1, arg2, ...)        |  [EBP + 0x08], [EBP + 0x0c] ...
+-------------------------------------------+
| 保存的返回地址 (Saved EIP / Return Addr)  |  [EBP + 0x04]  <-- ret 指令读取的目标
+-------------------------------------------+
| 保存的旧栈基址 (Saved EBP)                |  [EBP + 0x00]  <-- 当前 EBP 指向此处
+-------------------------------------------+
| [可选] 栈金丝雀 (Stack Canary, 开启保护时) |  位于缓冲区与 Saved EBP 之间
+-------------------------------------------+
| 局部字符缓冲区 (例如 char local_buf[32])   |  [EBP - 0x20] .. [EBP - 0x01]
|   数据写入方向：从低地址向高地址增长  ↑    |
+-------------------------------------------+  <-- 当前 ESP 指向栈顶
低地址 (Low Memory Address，栈帧整体向下分配 ↓)
```

从底层内存安全机理概括：x86 栈帧按高地址向低地址方向分配空间，而数组拷贝或输入函数按低地址向高地址方向顺序写入字节；当程序调用 `gets` 等不校验目标容量的接口时，超长输入可能越过局部缓冲区上界并覆盖相邻的 `Saved EBP` 与 `Saved EIP`，在缺乏现代防护机制的情况下破坏正常返回控制流。在高层安全分类中，这类缺陷归属于**内存安全（Memory Safety）**与**缓冲区边界校验缺失（Buffer Boundary Validation）**两大核心问题。

此外，在阅读内存转储时需牢记 x86 采用**小端序（Little-Endian）**：例如 32 位数值 `0x08049120` 存放在连续 4 字节内存中时，低地址到高地址依次保存 `20 91 04 08`。理解小端序是准确解读 GDB 内存视图与反汇编常量的基本功。

> [!TIP]
> **逆向视角衔接：在 Ghidra 与 `objdump` 中一眼识别栈缓冲区位置**
> 分析 32 位 x86 函数时，看到开头的 `push ebp; mov ebp, esp; sub esp, N` 就知道进入了标准函数序言（Prologue）；随后出现的 `lea eax, [ebp-0x20]` 等指令通常表示正在取一个局部栈缓冲区的首地址准备传给读写函数，这正是安全代码审计重点核查边界参数的切入点。

---

## 二、静态反汇编实验：观察 32 位 x86 栈帧与金丝雀保护

为了在不依赖外部题目文件的前提下直观验证 32 位 x86 栈帧与编译器防护，我们在本地编写一个完全安全、带长度上限检查的纯 C 文件 `stack_frame_lab.c`。即便宿主机是 64 位 Ubuntu 且未安装 32 位运行库（`gcc-multilib`），使用 `gcc -m32 -c` 依然可以直接生成真实的 **32 位 ELF 目标文件（`elf32-i386`）** 供 `objdump` 静态研究。

新建 `stack_frame_lab.c`：

```c
/* 安全拷贝函数：显式接收缓冲区容量 limit，保证绝不越界写入 */
int safe_copy(const char *src, char *dst, int limit) {
    int i = 0;
    /* 最多拷贝 limit - 1 个有效字节，为结尾空字符 '\0' 预留空间 */
    while (i < limit - 1 && src[i] != 0) {
        dst[i] = src[i];
        i++;
    }
    dst[i] = 0;
    return i;
}

/* 调用者函数：在栈上声明 32 字节局部数组并调用 safe_copy */
int caller(void) {
    char local_buf[32];
    return safe_copy("hi", local_buf, 32);
}
```

### 实验 A：编译无栈保护的 32 位目标文件并反汇编

```bash
gcc -m32 -c -O0 -fno-pie -fno-stack-protector stack_frame_lab.c -o no_prot.o
objdump -d -M intel no_prot.o
```

提取 `caller` 函数的实测反汇编输出（附逐行解析）：

```nasm
00000052 <caller>:
  52:   55                      push   ebp              ; 保存调用者的旧 EBP
  53:   89 e5                   mov    ebp,esp          ; 建立当前函数栈基址
  55:   83 ec 20                sub    esp,0x20         ; 分配 32 字节 (0x20) 局部栈空间
  58:   6a 20                   push   0x20             ; cdecl 从右向左压栈：参数 3 (limit=32)
  5a:   8d 45 e0                lea    eax,[ebp-0x20]   ; 计算局部数组 local_buf 首地址
  5d:   50                      push   eax              ; 参数 2 (dst = local_buf)
  5e:   68 00 00 00 00          push   0x0              ; 参数 1 (src，链接前重定位占位)
  63:   e8 fc ff ff ff          call   64 <caller+0x12> ; 调用 safe_copy（压入返回地址）
  68:   83 c4 0c                add    esp,0xc          ; 调用者清理 3 个 4 字节参数 (12 字节)
  6b:   c9                      leave                   ; 等价于 mov esp, ebp; pop ebp
  6c:   c3                      ret                     ; 从栈顶弹出返回地址写入 EIP
```

可以看到：在这个极简的无防护 `caller` 函数中，`local_buf` 起始于 `[ebp-0x20]`，其正上方紧邻保存的旧 `EBP`（`[ebp]`）与返回地址（`[ebp+0x4]`），距 `Saved EIP` 恰好是 `0x20 + 4 = 36` 字节。

> [!NOTE]
> **逆向偏移核查提醒：切勿盲算 `sizeof(buf) + 4`**
> 在真实 32 位 ELF（包括 `buffer-overflow1` 等常见编译产物）的逆向审计中，由于编译器插入的**栈对齐填充**、其余局部变量的排布以及函数序言压栈的**被调保存寄存器**（如 `ebx`/`esi`/`edi`）等因素，局部缓冲区首地址到 `Saved EIP`（`[ebp+0x4]`）的实际字节距离**往往大于 `sizeof(buf) + 4`**。分析 32 位栈帧布局或理解 `ret2win` 控制流模型时，务必以反汇编中的 `[ebp - offset]` 或调试器实测地址差为准，切忌仅凭 C 源码的数组声明长度心算偏移。

### 实验 B：开启 `-fstack-protector-strong` 观察金丝雀插桩

使用现代默认防护选项重新编译同一份源码：

```bash
gcc -m32 -c -O0 -fstack-protector-strong stack_frame_lab.c -o with_canary.o
objdump -d -M intel with_canary.o
```

实测反汇编输出中 `caller` 发生了显著变化：

```nasm
0000005c <caller>:
  5c:   55                      push   ebp
  5d:   89 e5                   mov    ebp,esp
  5f:   83 ec 38                sub    esp,0x38         ; 栈空间增大，为 Canary 预留位置
  62:   e8 fc ff ff ff          call   63 <caller+0x7>  ; 调用 __x86.get_pc_thunk.ax (PIE 基址)
  67:   05 01 00 00 00          add    eax,0x1
  6c:   65 8b 15 14 00 00 00    mov    edx,DWORD PTR gs:0x14 ; 从线程局部存储读取随机 Canary
  73:   89 55 f4                mov    DWORD PTR [ebp-0xc],edx ; 将 Canary 放在局部数组与 EBP 之间
  76:   31 d2                   xor    edx,edx          ; 清空临时寄存器，避免泄露 Canary
  78:   6a 20                   push   0x20
  7a:   8d 55 d4                lea    edx,[ebp-0x2c]   ; local_buf 下移至 [ebp-0x2c]
  7d:   52                      push   edx
  7e:   8d 80 00 00 00 00       lea    eax,[eax+0x0]
  84:   50                      push   eax
  85:   e8 fc ff ff ff          call   86 <caller+0x2a> ; 调用 safe_copy
  8a:   83 c4 0c                add    esp,0xc
  8d:   8b 55 f4                mov    edx,DWORD PTR [ebp-0xc] ; 返回前取出栈上保存的 Canary
  90:   65 2b 15 14 00 00 00    sub    edx,DWORD PTR gs:0x14   ; 与原始随机值比对
  97:   74 05                   je     9e <caller+0x42>        ; 相等则正常执行 leave; ret
  99:   e8 fc ff ff ff          call   9a <caller+0x3e>        ; 不等则触发 __stack_chk_fail 中止
  9e:   c9                      leave
  9f:   c3                      ret
```

短短几行编译器插桩指令，就清晰展示了 **Stack Canary** 如何在 `ret` 之前拦截任何越界写入，将潜在控制流破坏转化为安全中止。

---

## 三、动态安全验证与 ELF 防护属性审计

在实际工程中，防范缓冲区溢出需要贯穿编码、编译与二进制审计全流程：

```mermaid
flowchart LR
    A["源码安全审查与边界约束"] --> B["开启编译器全套安全选项"]
    B --> C["ELF 防护属性静态审计"]
    C --> D["GDB 正常调用栈核查与回归测试"]
```

下面编写一个可直接在本机 Linux 编译运行的安全输入示例 `safe_input.c`，使用 `fgets` 替代不安全的 `gets`，并通过 `readelf`、`nm` 与 `gdb` 验证其防护配置与正常调用栈状态：

```c
#include <stdio.h>
#include <string.h>

/* 使用带长度上限的 fgets 安全读取一行用户输入 */
static void read_user_note(void) {
    char note[32];
    printf("请输入备注（最多 31 字节）: ");
    if (fgets(note, sizeof(note), stdin) != NULL) {
        /* 去除末尾可能存在的换行符，保持字符串整洁 */
        note[strcspn(note, "\n")] = '\0';
        printf("安全接收 (%zu 字节): %s\n", strlen(note), note);
    }
}

int main(void) {
    read_user_note();
    return 0;
}
```

### 1. 使用加固编译参数构建并运行

```bash
gcc -O0 -g -Wall -Wextra \
    -fstack-protector-strong -fPIE -pie -Wl,-z,relro,-z,now \
    safe_input.c -o safe_input

echo "hello_security" | ./safe_input
```

实测运行输出：

```text
请输入备注（最多 31 字节）: 安全接收 (14 字节): hello_security
```

### 2. 使用 `readelf` 与 `nm` 审计 ELF 防护属性

```bash
readelf -h safe_input | grep -E "Class:|Type:"
readelf -lW safe_input | grep -E "GNU_STACK|GNU_RELRO"
readelf -d safe_input | grep -E "BIND_NOW|FLAGS"
nm -u safe_input | grep stack_chk
```

实测审计输出：

```text
  Class:                             ELF64
  Type:                              DYN (Position-Independent Executable file)
  GNU_STACK      0x000000 0x0000000000000000 0x0000000000000000 0x000000 0x000000 RW  0x10
  GNU_RELRO      0x002d98 0x0000000000003d98 0x0000000000003d98 0x000268 0x000268 R   0x1
 0x000000000000001e (FLAGS)              BIND_NOW
 0x000000006ffffffb (FLAGS_1)            Flags: NOW PIE
                 U __stack_chk_fail@GLIBC_2.4
```

上述输出说明该程序已同时具备四项核心防护：
- **PIE**：ELF 头为 `Type: DYN (Position-Independent Executable file)`（与动态段 `FLAGS_1` 中的 `PIE` 对应）；
- **NX**：`readelf -lW` 宽输出显示 `GNU_STACK` 权限标志为 `RW`（不含 `E` 执行位，表明栈区不可执行；注意必须加 `-W`，否则 ELF64 默认折行输出会导致 `grep` 丢弃权限列）；
- **Full RELRO**：同时存在 `GNU_RELRO` 段与动态段 `BIND_NOW` / `FLAGS_1: NOW`（仅出现 `GNU_RELRO` 只能证明 Partial RELRO，须核验 `BIND_NOW` 才能确认 Full RELRO）；
- **Stack Canary**：动态符号表导入了 `__stack_chk_fail`。

### 3. 在 GDB 中只读观察正常调用栈帧

使用正常合法输入在 GDB 中查看函数入口处的栈帧信息（注：本机为 64 位环境，故寄存器显示为 `rbp`/`rip`；在 32 位可执行文件中对应 `ebp`/`eip`）：

```bash
printf "hello_security\n" > input.txt
gdb -q -batch \
    -ex "break read_user_note" \
    -ex "run < input.txt" \
    -ex "backtrace" \
    -ex "info frame" \
    -ex "continue" \
    ./safe_input
```

实测输出片段：

```text
Breakpoint 1, read_user_note () at safe_input.c:5
5	static void read_user_note(void) {
#0  read_user_note () at safe_input.c:5
#1  0x0000555555555281 in main () at safe_input.c:16
Stack level 0, frame at 0x7fffffffd180:
 rip = 0x5555555551d5 in read_user_note (safe_input.c:5); saved rip = 0x555555555281
 called by frame at 0x7fffffffd190
 Saved registers:
  rbp at 0x7fffffffd170, rip at 0x7fffffffd178
请输入备注（最多 31 字节）: 安全接收 (14 字节): hello_security
[Inferior 1 (process 99107) exited normally]
```

从 `info frame` 可以直接核验：`saved rip` 指向 `main` 函数的返回位置，且与 `saved rbp` 在栈内存中紧密相邻，程序执行完毕后安全退出。

> [!TIP]
> **逆向视角衔接：教学靶场与生产环境的防护差异**
> 许多入门级二进制靶场会刻意关闭 Canary、PIE 或 NX 以便初学者集中理解单点原理；而在现代 Linux 发行版（如 Ubuntu）的默认编译器配置下，上述保护均处于默认启用状态。拿到任何二进制样本时，第一步就应通过 `file`、`readelf` 或 `checksec` 盘点架构与保护开关。

---

> [!WARNING]
> **常见坑点与安全开发警示**
> 1. **切勿继续使用 `gets`**：C11 标准已彻底移除 `gets()`，任何新代码与旧代码重构都必须替换为明确传入缓冲区上限的 `fgets(buf, sizeof(buf), stdin)`。
> 2. **警惕 32 位与 64 位寄存器混用**：分析 ELF 前务必先用 `file` 确认是 `ELF 32-bit` 还是 `ELF 64-bit`，避免把 32 位的栈传参约定（`cdecl`）套用到 64 位的寄存器传参约定（System V AMD64 ABI）上。
> 3. **严守合规边界**：二进制调试与内存安全实验必须仅在本地自编译程序或官方授权教学靶场中开展。

---

## 四、现代内存安全缓解机制与加固清单

在现代软件工程中，防御栈缓冲区溢出依赖“安全编码 + 编译器加固 + 操作系统缓解”的多层纵深体系：

| 防护机制 | 所在层级 | 核心防御原理 |
| :--- | :--- | :--- |
| **边界受控 API（如 `fgets`/`snprintf`）** | 源码层 | 从根源显式限定写入字节上限，消除越界写入可能 |
| **Stack Canary（`-fstack-protector-strong`）** | 编译器层 | 在局部数组与返回地址之间插入随机哨兵值，返回前校验完整性 |
| **NX / DEP** | 编译器 + 操作系统 | 禁止栈与堆数据页具备可执行权限，阻止直接执行数据区代码 |
| **PIE + ASLR** | 编译器 + 操作系统 | 每次运行随机化程序代码段、共享库与栈基址，消除固定地址依赖 |
| **Full RELRO（`-Wl,-z,relro,-z,now`）** | 链接器 + 操作系统 | 启动时完成符号绑定并将 GOT 置为只读，保护函数跳转表完整 |
| **AddressSanitizer（`-fsanitize=address`）** | 测试阶段插桩 | 在单元测试与模糊测试期间实时捕获越界读写缺陷，上线前清零 |

---

## 课后动手小练习

### 练习 1：读懂 32 位函数序言中的栈偏移

回顾第二节实验 A 的 `caller` 反汇编片段：`sub esp, 0x20` 后紧跟 `lea eax, [ebp-0x20]`。请结合栈帧结构图思考：在开启实验 B 的 `-fstack-protector-strong` 后，为什么 `local_buf` 的地址从 `[ebp-0x20]` 移动到了 `[ebp-0x2c]`？

<details>
<summary>点击查看参考答案与解析</summary>

开启栈保护后，编译器需要在局部缓冲区与保存的旧 `EBP` 之间插入 4 字节随机金丝雀值（以及必要的栈对齐填充），因此将金丝雀安放在 `[ebp-0xc]`，并把局部缓冲区整体向更低地址下移到 `[ebp-0x2c]`。这样任何向高地址方向的越界写入都必须先触及金丝雀，从而在函数返回前被拦截。

</details>

---

### 练习 2：审视 `fgets` 的边界细节

在第三节 `safe_input.c` 中，数组定义为 `char note[32]`，而提示语写的是“最多 31 字节”。请说明为什么不能存储 32 个有效字符，以及如果用户一次输入了超过 31 个字符，`fgets` 会如何安全处理剩余字符？

<details>
<summary>点击查看参考答案与解析</summary>

C 语言字符串必须以 1 字节空终止符 `'\0'` 结尾，因此 32 字节数组最多只能容纳 31 个可见字符加 1 个 `'\0'`。当输入超长时，`fgets` 会严格只读取前 31 字节并自动补零，绝不越界写入，超出部分会留在 `stdin` 输入流中等待后续读取或主动清空。

</details>

---

### 练习 3：利用 AddressSanitizer 进行测试期内存体检

查阅 GCC 文档了解 `-fsanitize=address -g` 编译选项的作用。思考在研发测试流水线（CI）中引入 AddressSanitizer 与在生产发布版本中启用 Stack Canary / PIE / RELRO 分别承担什么角色？

<details>
<summary>点击查看参考答案与解析</summary>

AddressSanitizer 侧重于开发与测试阶段的缺陷发现，它通过影子内存与红区检测精确报告微小的越界读写位置，但会带来一定内存与性能开销；而 Stack Canary、PIE 与 RELRO 属于低开销的生产环境运行期缓解措施，二者结合能够兼顾“上线前排雷”与“上线后纵深防护”。

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[PrintNightmare 漏洞与 CVE 情报检索入门](./03-printnightmare-cve-picoctf-2022-06.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[C 语言 strstr 子串匹配逻辑缺陷与安全校验](./05-exploiting-c-strstr-function-picoctf-2022-37-rps.md)

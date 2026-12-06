# 内存中的数据寻址与结构还原（pwn.college - Reverse Engineering - Data Access）

> 📍 **当前位置**：[首页](../../README.md) › [🧭 通关向导](../../LEARNING-PATH.md) › [阶段 4](../README.md) › [4.1 系统化逆向分析（pwn.college RE）](./README.md) › 第 3 / 6 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [阶段 4：系统化静态/动态分析 + Windows PE/x64dbg 过渡 + 刷题通关](../README.md) |
> | **所属课程** | [4.1 pwn.college — Module 7 Reverse Engineering](./README.md)（第 3 / 6 课） |
> | **原视频 / 课程直达链接** | [pwn.college - Reverse Engineering - Data Access（YouTube 原视频）](https://www.youtube.com/watch?v=AtVprTb5xBs&list=PL-ymxv0nOtqrGVyPIpJeostmi7zW5JS5l&index=3) ｜ [pwn.college 官方模块页](https://pwn.college/modules/reversing) |
> | **时长 / 章节范围** | 6:56（Module 7 第 3 课：栈/堆/全局/只读数据寻址与数组、结构体内存布局） |
> | **前置知识** | 第 1–2 课（ELF 基础、函数调用约定、栈帧 `rbp`/`rsp`）、C 语言指针/数组/结构体、x86-64 基础汇编与小端序 |
> | **资料溯源与严谨度标注** | 基于本集原视频元数据与对应核心逆向技术原理编写，原样本逐帧细节与偏移请对照原视频；文中全部等价教学 C 源码、汇编与节表输出均在本地 Linux x86-64（GCC 13.3 / GNU Binutils 2.42）实测验证，可直接复现 |

---

## 本节学习目标

学完本课后，你将能够：

1. **一眼辨识五类核心数据存放位置**：看到一条 x86-64 内存读写指令后，能根据寻址形态迅速判断它访问的是栈局部变量（Stack）、堆动态内存（Heap）、已初始化全局变量（`.data`）、未初始化全局变量（`.bss`）还是只读常量（`.rodata`）。
2. **彻底吃透 x86-64 寻址公式与 RIP 相对寻址**：准确计算 `RIP-Relative Addressing`（`[rip + disp]`）指向的实际静态地址，理解它与现代 Linux PIE/ASLR 安全机制的因果联系，并熟练解读完整 SIB 寻址 `[Base + Index * Scale + Disp]`。
3. **准确区分 `mov` 与 `lea` 的本质差异**：不再把编译器用于地址计算和快速算术优化的 `lea` 误读成内存解引用，并能区分零扩展（`movzx`）与符号扩展（`movsx`/`movsxd`）。
4. **从裸汇编反向还原数组与结构体定义**：通过比例因子（`Scale`）反推数组元素宽度，通过连续指针偏移与“神秘空洞”推导 C 结构体的成员类型、内存对齐（Alignment）与填充字节（Padding）。

---

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **Stack** | 栈内存 | 随函数调用自动分配与回收的高速内存区，存放局部变量与局部数组，常见 `[rbp - 0x...]` 或 `[rsp + 0x...]` 寻址 |
| **Heap** | 堆内存 | 运行时由 `malloc`/`calloc` 动态申请的可变生命周期内存区，没有固定编译期地址，只能通过返回的指针寄存器间接访问 |
| **`.data` Section** | 已初始化数据节 | ELF 文件中存放带非零初值的全局变量与静态变量的可读写节（`rw-`），其初始字节直接保存在磁盘二进制内 |
| **`.bss` Section** | 未初始化数据节 | 存放未初始化或初值为 0 的全局/静态变量（类型 `NOBITS`）；不占用磁盘体积，程序加载时由内核统一清零 |
| **`.rodata` Section** | 只读数据节 | 存放字符串字面量、`const` 常量表与跳转表等不可修改数据（`r--`），是逆向定位关键逻辑的黄金路标 |
| **RIP-Relative Addressing** | 指令指针相对寻址 | x86-64 标志性寻址模式 `[rip + offset]`，以“下一条指令地址”为基准计算全局/常量地址，是 PIE 的核心支撑 |
| **PIE (Position-Independent Executable)** | 位置无关可执行文件 | 现代 Linux 默认安全编译特性，配合 ASLR 让整个可执行映像在每次运行时随机化基址加载 |
| **SIB Addressing** | 基址-变址-比例寻址 | x86-64 通用内存寻址形式 `[Base + Index * Scale + Disp]`（Scale 仅限 1/2/4/8），天然映射数组索引与结构体数组 |
| **Effective Address (`lea`)** | 有效地址加载指令 | `Load Effective Address` 只做地址表达式算术求值并写入目标寄存器，**绝不读取内存**；常用于 `&var` 与整数乘加优化 |
| **Pointer Dereference** | 指针解引用 | 汇编中带方括号的 `mov reg, [ptr]` 动作，表示把 `ptr` 的数值当作内存地址去取出该处存储的实际字节 |
| **Memory Alignment** | 内存对齐 | CPU 与 ABI 要求宽类型数据放在其大小整数倍的地址上（如 `int` 对齐 4 字节、`uint64_t` 对齐 8 字节）以提升访存效率 |
| **Struct Padding** | 结构体填充字节 | 编译器为满足成员内存对齐要求，在结构体字段之间或末尾自动插入的“隐形空白字节”，会导致汇编偏移出现跳跃 |

---

## 一、程序的五大内存数据区域全景

上一课（第 2 课：Functions and Frames）我们理清了“代码怎么跳、函数怎么传参、栈帧怎么搭”。但程序不只是控制流——程序的本质是**指令对数据的变换**。在逆向一个没有源代码的二进制文件时，你很快就会面对满屏的 `[rbp-0x18]`、`[rip+0x2e5a]`、`[rdi+0x8]`、`[rsi+rax*4]`。

如果你分不清这些地址各自落在内存的哪块地盘，就很难看懂数据是谁写入的、生命周期有多长、能不能被其他函数共享。从 C 语言源码到 Linux 进程虚拟地址空间，程序数据主要分布在 **5 大区域**：

```mermaid
flowchart LR
    C1["局部变量与局部数组"] --> S1["Stack 栈帧区域"]
    C2["malloc 动态申请对象"] --> S2["Heap 堆区域"]
    C3["带初值的全局变量"] --> S3[".data 可读写数据节"]
    C4["未初始化的全局变量"] --> S4[".bss 零初始化节"]
    C5["字符串字面量与常量表"] --> S5[".rodata 只读数据节"]

    S1 --> A1["典型汇编: rbp-offset 或 rsp+offset"]
    S2 --> A2["典型汇编: 指针寄存器+offset 如 rax+0x8"]
    S3 --> A3["典型汇编: rip+offset 落入 .data"]
    S4 --> A4["典型汇编: rip+offset 落入 .bss"]
    S5 --> A5["典型汇编: lea reg, rip+offset 落入 .rodata"]
```

在 64 位 Linux 进程的虚拟地址空间中，这五个区域连同代码段 `.text` 从高地址到低地址排布如下（启用 ASLR 后各段基址会随机偏移，但相对层次关系保持不变）：

```text
高地址 (0x00007fff_ffff_ffff 附近)
+---------------------------------------------------------------+
|  Stack (栈)         权限: rw-p   向低地址增长 (sub rsp, ...)  |
|  存放: 返回地址、保存的 rbp、当前函数的局部变量与局部数组     |
|        ↓ 向下生长                                             |
+---------------------------------------------------------------+
|        ...  动态链接共享库 (libc.so 等 mmap 区域) ...         |
+---------------------------------------------------------------+
|        ↑ 向上生长                                             |
|  Heap (堆)          权限: rw-p   由 malloc / brk / mmap 管理  |
|  存放: 跨函数存活、大小运行期决定的结构体与缓冲区             |
+---------------------------------------------------------------+
|  .bss               权限: rw-p   未初始化全局/静态变量(全0)   |
|  .data              权限: rw-p   已初始化全局/静态变量        |
|  .rodata            权限: r--p   字符串常量、只读查找表       |
|  .text              权限: r-xp   可执行机器指令               |
+---------------------------------------------------------------+
低地址 (PIE 随机基址，非 PIE 常见 0x00000000_00400000 起步)
```

为了方便你在看汇编时快速查表定位，下表汇总了五类数据区域的核心逆向特征：

| 数据区域 | 对应 C 语法示例 | 内存权限 | 生命周期 | 典型 x86-64 汇编指纹 |
| :--- | :--- | :---: | :--- | :--- |
| **Stack** | `int x = 10; int a[4];` | `rw-p` | 随当前函数返回即失效 | `mov DWORD PTR [rbp-0x4], 0xa` |
| **Heap** | `struct S *p = malloc(32);` | `rw-p` | `malloc` 到 `free` 之间 | 先 `call malloc@plt`，后通过 `[rax+0x4]` 访问 |
| **`.data`** | `int g_ver = 0x1337;` | `rw-p` | 整个进程生命周期 | `mov eax, DWORD PTR [rip+0x2df6]`（指向 `.data`） |
| **`.bss`** | `int g_cnt;` 或 `static char buf[64];` | `rw-p` | 整个进程生命周期 | `add DWORD PTR [rip+0x2db9], 0x1`（指向 `.bss`） |
| **`.rodata`** | `"RE_LAB_OK"` / `static const uint8_t T[]` | `r--p` | 整个进程生命周期（不可写） | `lea rax, [rip+0xd1f]`（指向 `.rodata`） |

> [!TIP]
> **逆向视角衔接**：当你在一个去除了符号（stripped）的二进制中发现多个函数都在通过 `[rip + ...]` 读写同一个 `.bss` 地址时，立刻就能推断出这是一个**全局状态变量**（如登录标记、全局计数器或全局配置结构体指针）；而只在单个函数里出现的 `[rbp - ...]` 则是局部临时变量，不需要跨函数追踪它的去向。

---

## 二、x86-64 寻址模式精讲：从单变量到 SIB 公式

汇编语言里真正让人眼花缭乱的不是指令助记符（80% 都是 `mov`、`lea`、`add`、`cmp`），而是方括号 `[ ... ]` 里面的内存操作数表达式。好消息是，x86-64 的所有通用内存寻址都归结为两条极其工整的规律。

### 2.1 RIP 相对寻址（RIP-Relative Addressing）与 PIE 安全机制

在早年的 32 位 x86 非 PIE 程序里，访问全局变量直接把绝对地址硬编码进机器码（例如 `mov eax, DWORD PTR [0x0804a010]`）。但现代 Linux 默认开启 **PIE（位置无关可执行文件）** + **ASLR（地址空间布局随机化）**：每次运行程序，内核都会把整个二进制加载到一个随机基址上。如果机器码里写死了绝对地址，程序一换加载位置就会崩溃。

x86-64 硬件原生引入了 **RIP 相对寻址** 完美解决这个问题：指令里只编码“**目标数据相对于下一条指令地址（`RIP`）的固定距离**”。无论整个 ELF 映像被 ASLR 搬到内存哪个位置，代码节 `.text` 与数据节 `.rodata`/`.data`/`.bss` 之间的相对距离永远不变！

计算 RIP 相对地址的黄金公式非常关键：

$$\text{目标虚拟地址} = \text{下一条指令的地址（即执行当前指令时的 } \text{RIP}\text{）} + \text{有符号偏移量（Displacement）}$$

举一个真实的反汇编实例（取自下文实测程序）：

```nasm
; 当前指令地址 0x11c4，长度 6 字节（8b 05 5a 2e 00 00），因此下一条指令地址为 0x11ca
11c4:  8b 05 5a 2e 00 00    mov    eax, DWORD PTR [rip+0x2e5a]   ; # 4024 <g_counter>
11ca:  83 c0 01             add    eax, 0x1
```

验证一下公式：`0x11ca + 0x2e5a = 0x4024`，正好精准命中 `.bss` 节中 `g_counter` 的地址！注意不是用当前指令地址 `0x11c4` 相加，而是用**下一条指令地址 `0x11ca`**，因为 CPU 在取指阶段已经将 `RIP` 推进到了下一条指令。

### 2.2 完整 SIB 寻址公式：`[Base + Index * Scale + Displacement]`

当程序访问结构体成员、一维数组或结构体数组时，x86-64 使用 **SIB（Scale-Index-Base）寻址模式**，其最完整形式为：

```text
[ Base  +  Index * Scale  +  Displacement ]
    │        │       │             │
    │        │       │             └─ 可选常数偏移（8位或32位有符号整数，如 -0x20、+0x10）
    │        │       └─────────────── 比例因子：硬件只允许 1、2、4、8 四个值！
    │        └─────────────────────── 变址寄存器（任意通用寄存器，不能是 rsp）
    └──────────────────────────────── 基址寄存器（任意通用寄存器，如 rbp、rdi、rsi）
```

理解了这条公式，许多常见汇编写法瞬间就“翻译”成了 C 语言语义：

| 汇编操作数写法 | 对应组件拆解 | 常见 C 语言含义 |
| :--- | :--- | :--- |
| `[rbp - 0x18]` | `Base=rbp`, `Disp=-0x18` | 栈上的单个局部变量 |
| `[rdi + 0x8]` | `Base=rdi`, `Disp=+0x8` | 结构体指针 `s` 偏移 8 字节处的成员（`s->token`） |
| `[rsi + rax*4]` | `Base=rsi`, `Index=rax`, `Scale=4` | `int`（4 字节）数组元素 `scores[idx]` |
| `[rbp + rax*8 - 0x40]` | `Base=rbp`, `Index=rax`, `Scale=8`, `Disp=-0x40` | 位于栈上 `[rbp-0x40]` 的 64 位指针/长整型数组 `arr[i]` |
| `[rdi + rcx*4 + 0x10]` | `Base=rdi`, `Index=rcx`, `Scale=4`, `Disp=+0x10` | 结构体中偏移 `+0x10` 处的 `int` 数组成员 `s->items[i]` |

### 2.3 必分清楚的两组指令：`mov` vs `lea`、零扩展 vs 符号扩展

1. **`mov` 与 `lea` 的本质分水岭**：
   - `mov rax, QWORD PTR [rdx + 0x10]`：**解引用内存**——先算出地址 `rdx + 0x10`，再去内存里把该地址存放的 8 字节**读出来**交给 `rax`（相当于 C 的 `rax = *(uint64_t *)((char *)rdx + 0x10)`）。
   - `lea rcx, [rdx + 0x10]`：**只算地址不访存**——算出 `rdx + 0x10` 这个数值本身，直接交给 `rcx`（相当于 C 的 `rcx = &s->name[0]`）。即便 `rdx + 0x10` 根本不是合法可读地址，`lea` 也不会触发段错误（SIGSEGV）！
   - 更妙的是，编译器酷爱用 `lea` 做**单指令算术运算**：例如 `lea eax, [rcx + rax*1 + 0xa]` 实际上只是在算 `eax = ecx + eax + 10`，跟内存指针毫无关系！

2. **窄数据读入宽寄存器时的扩展规则**：
   - **`movzx`（Move with Zero-Extend）**：高位补 0，对应 C 的**无符号**窄类型（如 `uint8_t` / `unsigned char` / `uint16_t`）。例如 `movzx eax, BYTE PTR [rdi]` 把 1 字节零扩展到 32 位 `eax`（同时 x86-64 写入 32 位寄存器会自动清零 `rax` 的高 32 位）。
   - **`movsx` / `movsxd` / `cdqe`（Sign-Extend）**：按最高符号位补 0 或补 1，对应 C 的**有符号**整数（如 `int` / `int8_t` 提升到 `int64_t`）。例如 `movsxd rdx, DWORD PTR [rdi+0x4]` 立刻暴露了偏移 `+0x4` 的字段是有符号 32 位整型 `int`。

> [!WARNING]
> **常见坑点与避坑指南**：初学逆向最容易犯两个错误：第一，看到 `lea rax, [rdi + rdi*2]` 就到处找哪个内存地址存放了数组，其实这只是编译器用 `lea` 算 `rdi * 3`（比 `imul` 更快）；第二，忽略操作数尺寸修饰符（`BYTE PTR` = 1B、`WORD PTR` = 2B、`DWORD PTR` = 4B、`QWORD PTR` = 8B），把 1 字节的 `char` 或 4 字节的 `int` 当成 8 字节读取，直接导致后续结构体字段偏移全盘算错。

---

## 三、局部、全局、常量与堆数据的真实汇编对照实验

纸上得来终觉浅。下面我们编写一个完整的本地教学实验程序 `data_access_demo.c`，把 **`.data`、`.bss`、`.rodata`、Stack、Heap、数组、结构体** 七种数据访问形态一次性装进同一个程序里，再用 GCC 编译并用 `nm`、`readelf`、`objdump` 实地解剖。

### 3.1 完整教学实验源码（`data_access_demo.c`）

```c
#include <stdio.h>
#include <stdint.h>
#include <stdlib.h>
#include <string.h>

/* 1. 已初始化的全局变量 -> 存放在 ELF 的 .data 节 */
int g_version = 0x1337;

/* 2. 未初始化的全局变量 -> 存放在 ELF 的 .bss 节（加载时自动清零） */
int g_counter;

/* 3. 全局指针变量存放在 .data，它指向的字符串字面量存放在 .rodata */
const char *g_banner = "RE_LAB_OK";

/* 结构体：专门用于观察成员偏移、内存对齐（Alignment）与填充字节（Padding） */
struct Session {
    char     role;      /* 偏移 0x00，占 1 字节；后面自动插入 3 字节填充 */
    int      uid;       /* 偏移 0x04，占 4 字节（要求 4 字节对齐） */
    uint64_t token;     /* 偏移 0x08，占 8 字节（要求 8 字节对齐） */
    char     name[16];  /* 偏移 0x10，占 16 字节 */
};                      /* 总大小 = 0x20 (32 字节) */

/* 禁止内联，便于单独查看数组索引与结构体成员的汇编寻址模式 */
__attribute__((noinline))
uint64_t inspect_data(struct Session *s, int *scores, size_t idx) {
    /* 栈上局部变量与 .bss 全局变量 */
    int local_bias = 10;
    g_counter += 1;

    /* 通过指针 + 偏移依次读取堆上结构体的各个成员 */
    uint64_t acc = (uint64_t)(unsigned char)s->role;
    acc += (uint64_t)s->uid;
    acc ^= s->token;

    /* 访问栈传入的数组元素 + 局部变量 + .data 全局变量 */
    acc += (uint64_t)(scores[idx] + local_bias + g_version);
    return acc;
}

int main(void) {
    /* 4. 栈上的局部数组 -> 位于 main 栈帧的 [rbp - 0x20 .. rbp - 0x11] */
    int local_scores[4] = {100, 200, 300, 400};

    /* 5. 堆上动态分配的结构体 -> malloc 返回的指针保存在局部变量中 */
    struct Session *sess = (struct Session *)malloc(sizeof(struct Session));
    if (!sess) {
        return 1;
    }

    sess->role  = 'A';
    sess->uid   = 1001;
    sess->token = 0x1122334455667788ULL;
    strncpy(sess->name, g_banner, sizeof(sess->name) - 1);
    sess->name[sizeof(sess->name) - 1] = '\0';

    uint64_t res = inspect_data(sess, local_scores, 2);
    printf("banner=%s sizeof(Session)=%zu counter=%d result=0x%lx\n",
           sess->name, sizeof(struct Session), g_counter, res);

    free(sess);
    return 0;
}
```

### 3.2 编译、运行与符号/节表定位

在 Linux 终端编译并检查程序运行结果、关键 ELF 节地址以及全局变量符号落点（为保持反汇编干净，此处加上 `-fno-stack-protector` 暂时关闭栈金丝雀指令干扰）：

```bash
# 编译未优化版本（-O0）与优化版本（-O2），默认开启 PIE
gcc -O0 -fno-stack-protector data_access_demo.c -o data_access_pie
gcc -O2 -fno-stack-protector data_access_demo.c -o data_access_o2

# 运行程序验证输出
./data_access_pie

# 查看核心节的虚拟地址范围
readelf -S data_access_pie | grep -E "Name|\.text|\.rodata|\.data|\.bss"

# 查看全局符号落在哪个节（D=.data, B=.bss, T=.text）
nm data_access_pie | grep -E " g_version| g_counter| g_banner| inspect_data| main$"

# 直接转储 .rodata 与 .data 的原始十六进制字节
objdump -s -j .rodata -j .data data_access_pie
```

实测输出如下（本地 Ubuntu 24.04 x86-64 / GCC 13.3）：

```text
banner=RE_LAB_OK sizeof(Session)=32 counter=1 result=0x112233445566880f

  [Nr] Name              Type             Address           Offset
  [16] .text             PROGBITS         00000000000010c0  000010c0
  [18] .rodata           PROGBITS         0000000000002000  00002000
  [25] .data             PROGBITS         0000000000004000  00003000
  [26] .bss              NOBITS           0000000000004020  00003020

0000000000004018 D g_banner
0000000000004024 B g_counter
0000000000004010 D g_version
00000000000011a9 T inspect_data
0000000000001228 T main

Contents of section .rodata:
 2000 01000200 00000000 52455f4c 41425f4f  ........RE_LAB_O
 2010 4b000000 00000000 62616e6e 65723d25  K.......banner=%
 2020 73207369 7a656f66 28536573 73696f6e  s sizeof(Session
 2030 293d257a 7520636f 756e7465 723d2564  )=%zu counter=%d
 2040 20726573 756c743d 3078256c 780a00     result=0x%lx.. 

Contents of section .data:
 4000 00000000 00000000 08400000 00000000  .........@......
 4010 37130000 00000000 08200000 00000000  7........ ......
```

请仔细端详 `.data` 节最后一行——这里藏着一个非常经典的逆向细节：
- 地址 `0x4010` 存放 `37 13 00 00`，按小端序拼接正是 `0x00001337`（即 `g_version`）。
- 地址 `0x4018` 存放 `08 20 00 00 00 00 00 00`，按小端序拼接是 `0x0000000000002008`！因为 `const char *g_banner = "RE_LAB_OK";` 声明的是一个**可修改的指针变量**，所以指针本身存在 `.data`（`0x4018`），而它里面保存的地址恰好指向 `.rodata` 里 `0x2008` 处的字符串 `"RE_LAB_OK\0"`！
- 而 `g_counter` 位于 `.bss` 的 `0x4024`（注意 `.bss` 的 Type 是 `NOBITS`，所以 `objdump -s` 甚至不需要在磁盘里为它保存内容）。

### 3.3 `main` 函数汇编逐行拆解：栈数组、堆分配与字符串引用

执行 `objdump -d -M intel --disassemble=main data_access_pie`，截取核心初始化与调用片段逐行解读：

```nasm
0000000000001228 <main>:
    1228: f3 0f 1e fa             endbr64                              ; Intel CET 间接跳转保护指令
    122c: 55                      push   rbp                           ; 保存调用者帧指针
    122d: 48 89 e5                mov    rbp, rsp                      ; 建立当前栈帧基址
    1230: 48 83 ec 20             sub    rsp, 0x20                     ; 在栈上开辟 32 字节局部变量空间

    ; --- 1. 栈上局部数组 local_scores[4] = {100, 200, 300, 400} ---
    1234: c7 45 e0 64 00 00 00    mov    DWORD PTR [rbp-0x20], 0x64    ; local_scores[0] = 100 (0x64)
    123b: c7 45 e4 c8 00 00 00    mov    DWORD PTR [rbp-0x1c], 0xc8    ; local_scores[1] = 200 (0xc8)
    1242: c7 45 e8 2c 01 00 00    mov    DWORD PTR [rbp-0x18], 0x12c   ; local_scores[2] = 300 (0x12c)
    1249: c7 45 ec 90 01 00 00    mov    DWORD PTR [rbp-0x14], 0x190   ; local_scores[3] = 400 (0x190)

    ; --- 2. 在堆上分配 struct Session (32 字节 = 0x20) ---
    1250: bf 20 00 00 00          mov    edi, 0x20                     ; 第 1 参数 size = 0x20 (32)
    1255: e8 56 fe ff ff          call   10b0 <malloc@plt>             ; 调用 malloc，堆地址返回在 rax
    125a: 48 89 45 f8             mov    QWORD PTR [rbp-0x8], rax      ; 把堆指针 sess 存到栈槽 [rbp-0x8]
    125e: 48 83 7d f8 00          cmp    QWORD PTR [rbp-0x8], 0x0      ; 检查 sess == NULL
    1263: 75 0a                   jne    126f <main+0x47>              ; 非空则继续初始化

    ; --- 3. 写入堆上结构体成员：注意偏移跳变 0x0 -> 0x4 -> 0x8 -> 0x10 ---
    126f: 48 8b 45 f8             mov    rax, QWORD PTR [rbp-0x8]      ; 取出堆指针 sess
    1273: c6 00 41                mov    BYTE PTR [rax], 0x41          ; sess->role = 'A' (偏移 +0x0，1字节)
    1276: 48 8b 45 f8             mov    rax, QWORD PTR [rbp-0x8]
    127a: c7 40 04 e9 03 00 00    mov    DWORD PTR [rax+0x4], 0x3e9    ; sess->uid = 1001 (偏移 +0x4，4字节)
    1281: 48 8b 45 f8             mov    rax, QWORD PTR [rbp-0x8]
    1285: 48 b9 88 77 66 55 44    movabs rcx, 0x1122334455667788       ; 64 位立即数装入 rcx
          33 22 11
    128f: 48 89 48 08             mov    QWORD PTR [rax+0x8], rcx      ; sess->token = ... (偏移 +0x8，8字节)

    ; --- 4. 通过 RIP 相对寻址读出 .data 中的指针 g_banner，再用 lea 算出 &sess->name[0] ---
    1293: 48 8b 05 7e 2d 00 00    mov    rax, QWORD PTR [rip+0x2d7e]   ; 读 0x4018 <g_banner> 里的字符串地址
    129a: 48 8b 55 f8             mov    rdx, QWORD PTR [rbp-0x8]      ; rdx = sess
    129e: 48 8d 4a 10             lea    rcx, [rdx+0x10]               ; rcx = &sess->name[0] (偏移 +0x10)
    12a2: ba 0f 00 00 00          mov    edx, 0xf                      ; 第 3 参数 n = 15
    12a7: 48 89 c6                mov    rsi, rax                      ; 第 2 参数 src = "RE_LAB_OK"
    12aa: 48 89 cf                mov    rdi, rcx                      ; 第 1 参数 dst = sess->name
    12ad: e8 de fd ff ff          call   1090 <strncpy@plt>
    12b2: 48 8b 45 f8             mov    rax, QWORD PTR [rbp-0x8]
    12b6: c6 40 1f 00             mov    BYTE PTR [rax+0x1f], 0x0      ; sess->name[15] = '\0' (偏移 +0x1f)

    ; --- 5. 用 lea 取得栈数组首地址，调用 inspect_data(sess, local_scores, 2) ---
    12ba: 48 8d 4d e0             lea    rcx, [rbp-0x20]               ; rcx = &local_scores[0]
    12be: 48 8b 45 f8             mov    rax, QWORD PTR [rbp-0x8]      ; rax = sess
    12c2: ba 02 00 00 00          mov    edx, 0x2                      ; 第 3 参数 idx = 2
    12c7: 48 89 ce                mov    rsi, rcx                      ; 第 2 参数 scores
    12ca: 48 89 c7                mov    rdi, rax                      ; 第 1 参数 s
    12cd: e8 d7 fe ff ff          call   11a9 <inspect_data>

    ; --- 6. 通过 lea + RIP 相对寻址直接加载 .rodata 中的 printf 格式串 ---
    12f2: 48 8d 05 1f 0d 00 00    lea    rax, [rip+0xd1f]              ; 0x12f9 + 0xd1f = 0x2018 (.rodata)
    12f9: 48 89 c7                mov    rdi, rax                      ; 第 1 参数 fmt = "banner=%s ..."
```

注意 `1293` 与 `12f2` 这两条指令的精妙对比：
- `1293` 用的是 **`mov`** `rax, QWORD PTR [rip+0x2d7e]`：因为 `g_banner` 是 `.data` 里存放的**指针变量**，必须先解引用取出指针值。
- `12f2` 用的是 **`lea`** `rax, [rip+0xd1f]`：因为 `"banner=%s ..."` 本身就位于 `.rodata` 的 `0x2018`，只需要把它的**地址**传给 `printf`，无需解引用！

---

## 四、数组、指针与结构体（Struct）的逆向还原实战

### 4.1 为什么结构体里会出现“凭空跳过”的字节偏移？

观察刚才 `main` 函数向 `malloc(0x20)` 堆块写入的四个偏移：`+0x0`（1 字节）、`+0x4`（4 字节）、`+0x8`（8 字节）、`+0x10`（16 字节，末尾到 `+0x1f`）。

为什么偏移 `+0x1`、`+0x2`、`+0x3` 从头到尾没人碰过？答案就是 **内存对齐（Alignment）与填充字节（Padding）**。在 System V AMD64 ABI 下，基本类型要求其地址是自身大小的整数倍：`int`（4 字节）必须放在 4 的倍数地址上，因此编译器在 1 字节的 `role` 后面悄悄塞了 3 个无意义的填充字节：

```text
struct Session 堆内存精确布局（总长 0x20 = 32 字节，低地址在左）

偏移:  0x00  0x01  0x02  0x03 | 0x04  0x05  0x06  0x07 | 0x08        ...        0x0f
      +-----+-----------------+------------------------+----------------------------+
字段: |role |  [3B Padding]   |       uid (int)        |       token (uint64_t)     |
值:   | 'A' |  未初始化垃圾   |      0x000003e9        |     0x1122334455667788     |
      +-----+-----------------+------------------------+----------------------------+

偏移:  0x10  0x11  0x12  0x13  0x14  0x15  0x16  0x17  0x18  0x19  ...  0x1e  0x1f
      +-----------------------------------------------------------------------------+
字段: |                            name[16] (char[16])                              |
值:   | 'R'   'E'   '_'   'L'   'A'   'B'   '_'   'O'   'K'   '\0'  ...  ...   '\0' |
      +-----------------------------------------------------------------------------+
```

### 4.2 对比 `-O0` 与 `-O2`：看清数组 SIB 寻址与编译器优化

现在对比 `inspect_data` 在 `-O0` 与 `-O2` 下的真实反汇编。先看清晰易读的 `-O2` 版本（`objdump -d -M intel --disassemble=inspect_data data_access_o2`）：

```nasm
0000000000001260 <inspect_data>:
    ; 进入函数时按 System V ABI：rdi = s (struct Session*), rsi = scores (int*), rdx = idx
    1260: f3 0f 1e fa             endbr64
    1264: 83 05 b9 2d 00 00 01    add    DWORD PTR [rip+0x2db9], 0x1  ; g_counter++ (.bss @ 0x4024)
    126b: 48 89 d0                mov    rax, rdx                     ; rax = idx（腾出 rdx 做累加器）
    126e: 0f b6 0f                movzx  ecx, BYTE PTR [rdi]          ; ecx = (uint8_t)s->role (偏移 +0x0)
    1271: 48 63 57 04             movsxd rdx, DWORD PTR [rdi+0x4]     ; rdx = (int64_t)s->uid  (偏移 +0x4，有符号!)
    1275: 48 01 ca                add    rdx, rcx                     ; rdx = s->uid + s->role
    1278: 8b 0c 86                mov    ecx, DWORD PTR [rsi+rax*4]   ; ecx = scores[idx] (典型 SIB: Scale=4!)
    127b: 8b 05 8f 2d 00 00       mov    eax, DWORD PTR [rip+0x2d8f]  ; eax = g_version (.data @ 0x4010)
    1281: 48 33 57 08             xor    rdx, QWORD PTR [rdi+0x8]     ; rdx ^= s->token (偏移 +0x8，8字节)
    1285: 8d 44 01 0a             lea    eax, [rcx+rax*1+0xa]         ; lea 纯算术技巧: eax = scores[idx] + g_version + 10
    1289: 48 98                   cdqe                                ; 将 32 位有符号 eax 符号扩展为 64 位 rax
    128b: 48 01 d0                add    rax, rdx                     ; 返回值 rax = 最终累加结果
    128e: c3                      ret
```

短短 13 条指令，把本课全部精华展现得淋漓尽致：
1. **反推数组类型**：看到 `1278: mov ecx, DWORD PTR [rsi+rax*4]`，基址是参数 `rsi`，索引是 `rax`，比例因子是 `*4` 且取 `DWORD PTR`，100% 确定 `scores` 是 **4 字节元素数组**（`int *` 或 `uint32_t *`）。
2. **反推结构体定义（三步法）**：
   - **第一步：锁定总大小**：在调用点看到 `malloc(0x20)`（或栈上分配 `0x20` 字节），知道结构体总大小为 32 字节。
   - **第二步：汇总所有偏移与宽度**：收集同一基址指针 `rdi` 的所有读写——`+0x0`（`BYTE` + `movzx` -> `unsigned char`/`char`）、`+0x4`（`DWORD` + `movsxd` -> `int`）、`+0x8`（`QWORD` -> `uint64_t`）、`+0x10`（传入 `strncpy(..., 0xf)` 且 `+0x1f` 写 `\0` -> `char[16]`）。
   - **第三步：用对齐规则解释空隙**：`+0x1..+0x3` 没有被访问且紧接在 4 字节对齐的 `+0x4` 前，确认它们是编译器自动填充的 Padding，而不是遗漏的隐藏字段！
3. **识破 `lea` 算术伪装**：`1285: lea eax, [rcx+rax*1+0xa]` 根本不是在访问数组，而是把 `scores[idx] + g_version + local_bias(10)` 合并成了一条高效加法指令。

> [!TIP]
> **逆向视角衔接**：在下一课使用 Ghidra 或 Binary Ninja 等反编译器时，未还原结构体之前，反编译窗口里往往会充斥着丑陋的 `*(int *)((long)param_1 + 4)` 和 `*(ulong *)((long)param_1 + 8)`。只要你用上述三步法在 Ghidra 的 **Data Type Manager** 里建出 `struct Session` 并把 `param_1` 的类型设为 `Session *`，整段伪代码会瞬间蜕变成赏心悦目的 `s->uid`、`s->token` 与 `s->name`！

---

> [!WARNING]
> **常见坑点与避坑指南**：仔细看上面的 `-O2` 汇编——整个 `inspect_data` 函数竟然连 `push rbp; mov rbp, rsp` 都没有！开启优化（`-O2` 或 `-fomit-frame-pointer`）后，编译器常会彻底省略 `rbp` 帧指针，局部变量要么直接“住进”寄存器（如 `local_bias = 10` 直接变成立即数 `0xa` 蒸发掉了），要么改用 `[rsp + offset]` 寻址。千万不要以为“没有 `rbp` 就没有局部变量”。

---

## 五、连接 pwn.college 实战：逆向数据流的标准四步法

在前往 [pwn.college Reverse Engineering 模块](https://pwn.college/modules/reversing) 刷题时，无论是文件格式解析题还是虚拟机/校验器题，梳理清楚**数据访问路径**都能帮你事半功倍。建议按以下四步建立分析习惯：

1. **找入口数据落点**：看 `read`、`fgets`、`scanf` 或 `argv` 把用户输入写进了哪里——是栈缓冲区（`[rbp - ...]`）、全局缓冲区（`.bss`）还是堆块（`malloc` 返回值）？
2. **找比对目标与常量表**：沿着 `lea reg, [rip + ...]` 追踪 `.rodata` 或 `.data` 中的固定字节数组、密钥表、魔数（Magic Bytes）与错误提示字符串。
3. **判结构与数组形态**：遇到 `[base + idx*scale + disp]` 时，优先记下 `scale`（元素步长）与各 `disp` 偏移，在草稿纸上画出类似本文 4.1 节的内存方块图。
4. **验证内存边界与安全含义**：从防御与安全审计视角看，明确每个数组长度（例如栈数组仅占 `0x10` 字节）和结构体总大小（例如 `malloc(0x20)`），就能第一时间识别是否存在越界读写（Out-of-Bounds Read/Write）或未初始化填充字节信息泄露等隐患。

下一课我们将把这些底层知识装进专业武器库——正式进入 **第 4 课：Static Tools（静态逆向工具链）**，学习如何用 `file`、`strings`、`readelf`、`objdump` 以及 Ghidra / Binary Ninja / IDA 高效拆解真实的无符号二进制程序。

---

## 课后动手小练习

### 练习 1：徒手解读 SIB 寻址与 `lea` 计算

假设进入某函数时寄存器值为：`rdi = 0x7fffffffe000`、`rsi = 3`，内存 `0x7fffffffe000` 处存放着一个 `int`（32 位有符号整数，小端序）数组 `{10, 20, 30, 40, 50}`。请分析下面三条指令执行完毕后，`eax` 和 `rcx` 的值分别是多少？哪一条指令真正访问了内存？

```nasm
mov  eax, DWORD PTR [rdi + rsi*4]
lea  rcx, [rdi + rsi*4 + 0x4]
lea  edx, [rax + rax*2 + 0x5]
```

<details>
<summary>点击查看参考答案与解析</summary>

1. **哪条指令访问了内存**：只有第 1 条 `mov` 访问了内存；第 2 条和第 3 条都是 `lea`，仅计算有效地址/数值，完全不读取内存。
2. **`eax` 的值**：`rdi + rsi*4 = 0x7fffffffe000 + 3 * 4 = 0x7fffffffe00c`，即 `arr[3]`。因为数组为 `{10, 20, 30, 40, 50}`（下标从 0 开始），所以 `eax = 40`（`0x28`）。
3. **`rcx` 的值**：`0x7fffffffe000 + 3 * 4 + 4 = 0x7fffffffe010`（等价于 `&arr[4]` 的地址，而不是 `50`！）。
4. **附加验证 `edx` 的值**：第 3 条是经典的 `lea` 算术优化，`edx = eax + eax*2 + 5 = 40 * 3 + 5 = 125`（`0x7d`）。

</details>

---

### 练习 2：根据裸汇编还原 C 结构体与填充字节

你在逆向一个无符号程序时，看到调用者先执行了 `mov edi, 0x18; call malloc@plt`，随后将返回的指针通过 `rdi` 传入某函数，函数内部对该指针有以下 4 处访问：

```nasm
movzx eax, WORD PTR [rdi]
mov   ecx, DWORD PTR [rdi + 0x4]
mov   rdx, QWORD PTR [rdi + 0x8]
movzx esi, BYTE PTR [rdi + 0x10]
```

请写出最符合这段汇编特征的 C 语言 `struct` 定义，并说明结构体内部有哪些对齐填充（Padding）字节，为何总大小是 `0x18`（24 字节）？

<details>
<summary>点击查看参考答案与解析</summary>

```c
#include <stdint.h>

struct MysteryObj {
    uint16_t field_0;   /* 偏移 0x00，2 字节（WORD + movzx -> 无符号 16 位） */
                        /* 隐藏 2 字节 Padding（0x02..0x03），让下一个 4 字节成员对齐 */
    int32_t  field_4;   /* 偏移 0x04，4 字节（DWORD -> 32 位整数，无符号或有符号需看后续指令） */
    uint64_t field_8;   /* 偏移 0x08，8 字节（QWORD -> 64 位整数或指针） */
    uint8_t  field_10;  /* 偏移 0x10，1 字节（BYTE + movzx -> 无符号 8 位） */
                        /* 末尾隐藏 7 字节 Tail Padding（0x11..0x17） */
};                      /* sizeof(struct MysteryObj) == 0x18 (24 字节) */
```

**关键解析**：
- 结构体整体对齐要求等于其**最大基本成员的对齐值**（此处 `uint64_t` 为 8 字节），因此结构体总大小必须是 8 的整数倍。
- 有效字段排到 `0x10`（占用 `0x10` 这 1 个字节，累计 17 字节），向上取整到 8 的倍数即 `24`（`0x18`），所以末尾还有 **7 字节尾部填充（Tail Padding）**，保证该结构体组成数组时每个元素都满足 8 字节对齐。

</details>

---

### 练习 3：动手对比 PIE 与非 PIE 下的 RIP 相对地址计算

将本文 3.1 节的 `data_access_demo.c` 保存到本地（如 `/tmp/data_access_demo.c`），分别用 `gcc -O0 data_access_demo.c -o demo_pie` 与 `gcc -O0 -no-pie data_access_demo.c -o demo_nopie` 编译。使用 `objdump -d -M intel --disassemble=inspect_data` 对比两个可执行文件中读写 `g_counter` 的指令，手工核算“下一条指令地址 + 偏移量”是否等于 `nm` 查到的 `g_counter` 地址。

<details>
<summary>点击查看参考答案与解析</summary>

1. 运行命令：
   ```bash
   gcc -O0 data_access_demo.c -o /tmp/demo_pie
   gcc -O0 -no-pie data_access_demo.c -o /tmp/demo_nopie
   nm /tmp/demo_pie /tmp/demo_nopie | grep g_counter
   objdump -d -M intel --disassemble=inspect_data /tmp/demo_pie | grep g_counter
   objdump -d -M intel --disassemble=inspect_data /tmp/demo_nopie | grep g_counter
   ```
2. **你会观察到的重要现象**：
   - 在 **x86-64** 架构下，即使关闭 PIE（`-no-pie`），现代 GCC 默认依然偏好使用 `[rip + offset]` 访问全局变量（因为 32 位相对偏移编码比 64 位绝对地址更短、执行更高效）！
   - 两者真正显著的区别在于**基准虚拟地址**：PIE 版本的静态地址从 `0x0000...` 相对偏移起步（如代码在 `0x11a9`、`g_counter` 在 `0x4024`，运行期由内核加上随机基址）；非 PIE 版本则固定从 `0x400000` 起步（如代码在 `0x401196`、`g_counter` 在 `0x404044`）。
   - 用两者各自的“下一条指令地址 + `[rip+disp]`”相加，结果都将精确等于对应二进制的 `g_counter` 地址。

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[函数调用约定与栈帧结构深度剖析](./02-pwn-college-reverse-engineering-functions-and-frames.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[静态逆向工具链全景与实战](./04-pwn-college-reverse-engineering-static-tools.md)

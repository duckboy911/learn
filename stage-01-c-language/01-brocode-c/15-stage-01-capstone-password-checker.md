# 第 15 课：阶段 1 过关实战——编写 C 语言密码/异或校验程序并初探 GCC 编译产物（Stage 1 Capstone: C Password / XOR Checker + GCC Disassembly Preview）

> 📍 **当前位置**：[首页](../../README.md) › [🧭 通关向导](../../LEARNING-PATH.md) › [阶段 1](../README.md) › [1.1 C 语言指针、堆内存与过关实战](./README.md) › 第 15 / 15 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [阶段 1：C 语言基础（指针与内存）](../README.md) |
> | **所属课程** | [1.1 C 语言完整入门与过关实战 — Bro Code C Programming](./README.md)（第 15 / 15 课） |
> | **原视频 / 课程直达链接** | [Bro Code — C Programming Full Course for free（全课程回溯入口）](https://www.youtube.com/watch?v=87SH2Cn0s9A) |
> | **时长 / 章节范围** | 自测实战（综合串联 `00:00:00–04:05:19` 全课程核心知识点，衔接阶段 2 汇编与阶段 3 Ghidra） |
> | **前置知识** | 本课程第 1–14 课全部内容（重点：第 6 课字符串与循环、第 9 课结构体、第 11 课位运算 XOR、第 12 课指针与内存布局） |
> | **资料溯源与严谨度标注** | 本课为路线图自研过关实战（`roadmap_capstone`），承接第 14 课井字棋实战并紧扣《Stage 1 Capstone: C Password / XOR Checker + GCC Disassembly Preview》主题编写；文中所有 C11 源码、Python 脚本、GCC 编译指令及 `file` / `strings` / `readelf` / `nm` / `objdump` 输出均在 Ubuntu 24.04 x86-64（GCC 13.3.0，GNU Binutils 2.42）本地实测复现，不同编译器或系统版本下的具体地址偏移可能略有差异。 |

**本课综合运用的 Bro Code C 原视频精确时间戳小节回溯列表：**
- `00:12:36` — `compile and run a C program with cmd 🏗️`（命令行编译、运行与检查退出状态码）
- `01:45:57` — `string functions 🔠` & `01:51:44` — `for loops 🔁`（字符串长度测量、安全比较与逐字节遍历）
- `02:38:47` — `structs 🏠` & `02:42:37` — `typedef 📛`（使用结构体封装校验上下文对象）
- `03:14:09` — `bitwise operators 🔣`（`^` 按位异或加密原理与自反解密特性）
- `03:20:55` — `memory addresses 📬` & `03:25:15` — `pointers 👉`（指针传参、`const uint8_t *` 内存遍历与结构体偏移观察）
- `03:44:51–04:05:19` — `Tic Tac Toe game ⭕`（承接上一课模块化工程拆分思维，完成阶段 1 过关演练）

---

## 本节学习目标

完成本课的编码、编译与逆向分析闭环后，你将能够独立做到以下 5 点：

1. **融会贯通阶段 1 核心语法**：综合运用 `stdint.h` 定宽整数、`typedef struct` 结构体、`const` 指针、`fgets`/`strcspn` 安全输入与 `^` 异或运算，写出零警告（`-Wall -Wextra -Werror`）的密码校验程序（Crackme）。
2. **直观区分明文硬编码与异或密文存储**：通过对比 `crackme_plain` 与 `crackme_xor` 的编译产物，亲眼验证为什么直接写明文字符串会被 `strings` 秒杀，而 XOR 字节数组可以避开基础字符串扫描。
3. **建立 C 源码与 ELF 二进制段的映射意识**：能够使用 `file`、`readelf -S`、`nm` 与 `objdump -s -j .rodata` 辨认 `.text`、`.rodata`、`.symtab` 等核心区段，并在十六进制转储中定位密文字节。
4. **完成第一次反汇编读码与密码还原闭环**：使用 `objdump -d -M intel` 在反汇编中识别结构体成员偏移（`+0x0`、`+0x8`、`+0x10`）、长度判断（`strlen` + `cmp`）与核心异或指令（`xor`），提取密文并用 Python 还原明文通过校验。
5. **理解符号剥离（`strip`）与编译优化（`-O2`）的影响**：看清无符号优化二进制的阅读难点，明确接下来进入**阶段 2（x86-64 汇编）**与**阶段 3（Ghidra 静态反编译）**各自要解决什么问题。

---

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **Crackme** | 破解练习程序 | 专门为逆向工程学习者编写的小型校验程序，目标是在不看源码的前提下找出正确密码或绕过验证 |
| **Plaintext** | 明文 | 人类直接可读的原始密码或数据（如 `"FLAG{C_PTR_XOR_OK}"`） |
| **Ciphertext** | 密文 | 经过加密或混淆变换后的字节序列，在未解密前不具备可读语义 |
| **XOR Key** | 异或密钥 | 与明文执行按位异或（`^`）运算的字节或字节序列，利用自反性可用同一密钥直接解密 |
| **Hardcoded Secret** | 硬编码密钥/口令 | 直接写死在源代码及编译后二进制文件中的数据，是静态逆向分析的重点提取目标 |
| **Static Analysis** | 静态分析 | 不运行目标程序，仅通过工具检查二进制文件结构、字符串、区段数据与反汇编代码的分析方式 |
| **ELF Section** | ELF 区段 | Linux 可执行文件内部按用途划分的数据块，如存放机器码的 `.text` 与存放常量的 `.rodata` |
| **`.text` Section** | 代码段 | 具备可执行权限（`AX`）的区段，存放编译器生成的 CPU 机器指令 |
| **`.rodata` Section** | 只读数据段 | 具备只读权限（`A`）的区段，存放字符串字面量与 `static const` 常量数组（如异或密文） |
| **Disassembly** | 反汇编 | 将二进制机器码按指令集架构规则一对一翻译回人类可读汇编助记符的过程（如 `objdump -d`） |
| **Intel Syntax** | Intel 汇编语法 | 目的操作数在左、源操作数在右的汇编书写风格（如 `mov eax, 0x1`），与 Ghidra/IDA 默认视图一致 |
| **Symbol Table (`.symtab`)** | 符号表 | 记录函数名、全局变量名与内存地址映射关系的元数据；发布软件通常会将其剥离 |
| **Stripped Binary** | 剥离符号的二进制文件 | 经过 `strip` 或 `gcc -s` 删除符号表后的程序，函数名全部丢失，只能靠地址、特征与反编译工具分析 |

---

## 一、过关实战全景图：从“写 C 程序”切换到“拆二进制”

在前 14 课里，我们站在**开发者视角**逐一攻克了 C 语言的数据类型、数组、字符串、函数、结构体、位运算、指针与内存模型。但是请始终记住阶段 1 的根本目标：**不是为了刷算法题，而是为了在面对陌生二进制程序时，能通过反汇编和反编译伪代码看穿它的底层逻辑。**

本课的过关实战将带你亲手走完逆向工程师的**第一个完整闭环**：先自己扮演“软件作者”，用 C 语言写出两个版本的密码校验器（明文版对照组 `crackme_plain.c` 与异或密文版 `crackme_xor.c`）；再立刻切换为“逆向分析者”，假装手头没有源码，只用 Linux 自带的 GNU 二进制工具链（`file`、`strings`、`readelf`、`nm`、`objdump`）把隐藏的密码完完整整挖出来！

```mermaid
flowchart LR
    A["编写 C 校验程序"] --> B["GCC 编译为 ELF"]
    B --> C["侦察 file 与 strings"]
    C --> D["反汇编 objdump 找逻辑"]
    D --> E["定位 Key 与 rodata 密文"]
    E --> F["Python 异或还原明文"]
    F --> G["输入程序验证通过"]
```

请先在终端建立本课专属实验目录，后续所有代码都在该目录中编译与分析：

```bash
mkdir -p ~/c-lab/lesson15_capstone && cd ~/c-lab/lesson15_capstone
```

---

## 二、对照组实验：为什么明文密码校验在逆向面前“形同虚设”？

很多初学者写登录或授权校验时，第一反应是把密码直接写成字符串常量，再用 `strcmp` 比对。我们先亲手编写并编译这个“明文对照版”，看看编译器会把它变成什么样子。

### 2.1 编写明文密码校验器：`crackme_plain.c`

将下面的代码保存为 `crackme_plain.c`：

```c
#include <stdio.h>
#include <string.h>

#define MAX_INPUT 64  // 限制用户输入缓冲区上限，防止栈溢出

int main(void) {
    char input[MAX_INPUT];               // 栈上分配 64 字节输入缓冲区
    const char *secret = "REV_STAGE1_PASS";  // 明文硬编码密码，存于 .rodata 段

    printf("=== Stage 1 Crackme (Plaintext Version) ===\n");
    printf("Enter password: ");

    // 使用 fgets 替代危险的 gets/scanf("%s")，确保不会越界写入
    if (fgets(input, sizeof(input), stdin) == NULL) {
        return 1;
    }

    // 查找并清除末尾的 '\r' 或 '\n'，将其替换为字符串终止符 '\0'
    input[strcspn(input, "\r\n")] = '\0';

    // strcmp 返回 0 代表两个以 '\0' 结尾的字符串内容完全一致
    if (strcmp(input, secret) == 0) {
        printf("[+] Access Granted! Welcome to Reverse Engineering.\n");
        return 0;  // 约定返回 0 表示校验通过
    } else {
        printf("[-] Access Denied! Wrong password.\n");
        return 1;  // 非 0 退出码表示校验失败
    }
}
```

### 2.2 编译、运行与 `strings` 一秒秒杀

我们使用 C11 标准、开启严格警告并关闭优化（`-O0`）进行编译，随后分别测试错误密码和正确密码：

```bash
# 编译明文对照版
gcc -std=c11 -Wall -Wextra -Werror -O0 crackme_plain.c -o crackme_plain

# 测试错误密码并查看退出码 $?
echo "wrong_pass" | ./crackme_plain
echo "退出码: $?"

# 测试正确密码并查看退出码 $?
echo "REV_STAGE1_PASS" | ./crackme_plain
echo "退出码: $?"
```

Ubuntu 24.04 x86-64（GCC 13.3.0）实测输出：

```text
=== Stage 1 Crackme (Plaintext Version) ===
Enter password: [-] Access Denied! Wrong password.
退出码: 1
=== Stage 1 Crackme (Plaintext Version) ===
Enter password: [+] Access Granted! Welcome to Reverse Engineering.
退出码: 0
```

现在假装你完全不知道源码，只拿到了 `./crackme_plain` 可执行文件。运行 `strings`（提取二进制中长度不小于 6 的连续可打印 ASCII 字符）并用 `objdump -s -j .rodata` 查看只读数据段：

```bash
# 扫描程序中的可打印字符串
strings -n 6 crackme_plain | grep -E "Stage 1|Enter|REV_|Access"

# 查看 .rodata 区的原始十六进制与右侧 ASCII 对照
objdump -s -j .rodata crackme_plain
```

实测输出如下：

```text
REV_STAGE1_PASS
=== Stage 1 Crackme (Plaintext Version) ===
Enter password: 
[+] Access Granted! Welcome to Reverse Engineering.
[-] Access Denied! Wrong password.
```

```text
crackme_plain:     file format elf64-x86-64

Contents of section .rodata:
 2000 01000200 00000000 5245565f 53544147  ........REV_STAG
 2010 45315f50 41535300 3d3d3d20 53746167  E1_PASS.=== Stag
 2020 65203120 43726163 6b6d6520 28506c61  e 1 Crackme (Pla
 2030 696e7465 78742056 65727369 6f6e2920  intext Version) 
 2040 3d3d3d00 456e7465 72207061 7373776f  ===.Enter passwo
 2050 72643a20 000d0a00 5b2b5d20 41636365  rd: ....[+] Acce
 2060 73732047 72616e74 65642120 57656c63  ss Granted! Welc
 2070 6f6d6520 746f2052 65766572 73652045  ome to Reverse E
 2080 6e67696e 65657269 6e672e00 00000000  ngineering......
 2090 5b2d5d20 41636365 73732044 656e6965  [-] Access Denie
 20a0 64212057 726f6e67 20706173 73776f72  d! Wrong passwor
 20b0 642e00                               d..             
```

一眼就能看到：在偏移 `0x2008` 到 `0x2017` 处，`52 45 56 5f ... 53 53 00` 赫然躺着明文 `REV_STAGE1_PASS` 及其末尾空字符 `0x00`！不需要读懂一行汇编，3 秒钟就被彻底破解。

> [!TIP]
> **逆向视角衔接：为什么老手拿到未知样本，第一条命令几乎总是 `file` + `strings`？**
> 在真实 CTF 逆向题、IoT 固件分析或恶意软件初筛中，`strings` 往往能直接暴露调试日志、硬编码 API 密钥、C2 域名、错误提示语（如 `"Access Granted"` / `"Access Denied"`）。即使真正的密码经过了加密，这些提示字符串也将在阶段 3（Ghidra）中成为最宝贵的**交叉引用（XREF）路标**——顺着提示语被哪条指令引用，瞬间就能定位到核心校验函数。

---

## 三、阶段 1 过关核心项目：结构体 + 指针 + XOR 字节校验器

为了不让明文密码赤裸裸暴露在 `.rodata` 中，现实中的简单保护壳、恶意软件配置混淆以及入门级 Crackme 最常用的基础手法就是**按位异或（XOR）混淆**。

### 3.1 XOR 加密与自反解密原理

回顾第 11 课学过的按位异或运算符 `^`，它拥有逆向工程中最重要的三条代数性质：

1. **归零律**：任意字节与自身异或结果为 `0`（$A \oplus A = 0$）。
2. **恒等律**：任意字节与 `0` 异或值不变（$A \oplus 0 = A$）。
3. **结合律与自反性**：$(P \oplus K) \oplus K = P \oplus (K \oplus K) = P \oplus 0 = P$。

也就是说，只要把明文 `P` 的每一个字节与密钥 `K` 异或得到密文 `C`，将来既可以**把用户输入异或 `K` 后与 `C` 比对**（无需在内存中解密出明文！），逆向分析者也可以**把提取出的密文 `C` 再异或一次 `K` 直接还原明文 `P`**。

本课的目标明文为 18 字节字符串 `FLAG{C_PTR_XOR_OK}`，选用单字节密钥 `0x5A`（二进制 `0101 1010`）。来看前 6 个字节的逐比特异或过程：

```text
字符   ASCII(十六进制)   二进制        XOR 密钥(0x5A)   密文(十六进制)   是否可打印 ASCII
----------------------------------------------------------------------------------------
'F'    0x46            0100 0110  ^  0101 1010     =  0x1C            否 (控制字符)
'L'    0x4C            0100 1100  ^  0101 1010     =  0x16            否 (控制字符)
'A'    0x41            0100 0001  ^  0101 1010     =  0x1B            否 (控制字符)
'G'    0x47            0100 0111  ^  0101 1010     =  0x1D            否 (控制字符)
'{'    0x7B            0111 1011  ^  0101 1010     =  0x21            是 ('!')
'C'    0x43            0100 0011  ^  0101 1010     =  0x19            否 (控制字符)
```

由于大写字母 `'A'`–`'Z'` 的 ASCII 范围是 `0x41`–`0x5A`，它们的高四位与 `0x5A` 几乎相同，异或后高四位大多变成 `0x0` 或 `0x1`，落入了不可打印的 ASCII 控制字符区！这样一来，整段 18 字节密文就会在 `strings` 眼里彻底“隐身”。

### 3.2 完整可编译源码：`crackme_xor.c`

下面的程序刻意将阶段 1 学过的**定宽无符号类型、只读全局字节数组、结构体封装、`const` 指针传参、长度预校验与逐字节异或循环**全部融为一体。请将其保存为 `crackme_xor.c`：

```c
#include <stdbool.h>  // 提供 bool、true、false
#include <stdint.h>   // 提供 uint8_t 等精确宽度整数类型
#include <stdio.h>    // 提供 printf、fgets、fprintf
#include <string.h>   // 提供 strlen、strcspn

#define MAX_INPUT 64    // 用户输入缓冲区最大字节数
#define XOR_KEY   0x5A  // 单字节异或密钥（十进制 90）

// 经 0x5A 异或加密后的 18 字节密文，编译后存入只读数据段 (.rodata)
static const uint8_t SECRET_CIPHER[] = {
    0x1C, 0x16, 0x1B, 0x1D, 0x21, 0x19,
    0x05, 0x0A, 0x0E, 0x08, 0x05, 0x02,
    0x15, 0x08, 0x05, 0x15, 0x11, 0x27
};

// 用结构体封装校验上下文，模拟真实程序中的对象/配置结构体
typedef struct {
    const uint8_t *cipher;  // 指向密文数组首元素的只读指针（8 字节）
    size_t length;          // 期望的密码字节长度（8 字节）
    uint8_t key;            // 单字节异或密钥（1 字节 + 7 字节末尾对齐填充）
} VaultConfig;

// 核心校验函数：通过 const 指针只读访问输入与配置结构体
bool verify_password(const char *input, const VaultConfig *cfg) {
    // 1. 空指针防御，避免非法解引用导致段错误 (SIGSEGV)
    if (input == NULL || cfg == NULL || cfg->cipher == NULL) {
        return false;
    }

    // 2. 第 1 关：长度校验（反汇编中非常经典的“先比长度”指纹）
    if (strlen(input) != cfg->length) {
        return false;
    }

    // 3. 第 2 关：逐字节异或，并与 .rodata 中的期望密文逐一比对
    for (size_t i = 0; i < cfg->length; i++) {
        uint8_t encoded = (uint8_t)input[i] ^ cfg->key;
        if (encoded != cfg->cipher[i]) {
            return false;  // 只要有一个字节不匹配立即失败返回
        }
    }

    return true;  // 全部 18 个字节均通过校验
}

int main(void) {
    char input[MAX_INPUT];  // 栈上的 64 字节字符数组

    // 使用 C99/C11 指定初始化器构建栈上结构体实例
    VaultConfig config = {
        .cipher = SECRET_CIPHER,
        .length = sizeof(SECRET_CIPHER) / sizeof(SECRET_CIPHER[0]),
        .key    = XOR_KEY
    };

    printf("=== Stage 1 Capstone: XOR Password Checker ===\n");
    printf("Enter secret key: ");

    // 读取标准输入，若遇到 EOF 或读取错误则向 stderr 报错
    if (fgets(input, sizeof(input), stdin) == NULL) {
        fprintf(stderr, "[!] Failed to read input.\n");
        return 1;
    }

    // 剥离末尾回车换行符 '\r' / '\n'
    input[strcspn(input, "\r\n")] = '\0';

    // 传入数组首地址与 config 结构体指针进行校验
    if (verify_password(input, &config)) {
        printf("[+] Access Granted! Stage 1 Cleared!\n");
        return 0;
    } else {
        printf("[-] Access Denied! Try analyzing the binary.\n");
        return 1;
    }
}
```

### 3.3 先算清内存账：`VaultConfig` 结构体在 64 位栈上的字节布局

在急着反汇编之前，我们先用第 9 课与第 12 课学到的知识，提前画出 `VaultConfig` 在 Linux x86-64（64 位小端序）内存中的精确布局。等会儿看 `objdump` 时，你会发现每条汇编指令访问的偏移量与下图**丝毫不差**！

```text
VaultConfig 结构体总大小 = 24 字节 (0x18 字节)，按 8 字节自然对齐

偏移量 (Offset)   大小      成员名 & 类型             本程序写入的实际值
--------------------------------------------------------------------------------
+0x00 .. +0x07   8 字节    const uint8_t *cipher     指向 .rodata 中 SECRET_CIPHER 的地址
+0x08 .. +0x0F   8 字节    size_t length             0x0000000000000012 (十进制 18)
+0x10            1 字节    uint8_t key               0x5A (十进制 90)
+0x11 .. +0x17   7 字节    (编译器自动补齐 Padding)    未定义填充字节，凑足 8 的倍数
--------------------------------------------------------------------------------
```

记住这三个关键偏移：`+0x00` 是密文指针，`+0x08` 是长度，`+0x10` 是异或密钥！

### 3.4 编译两个版本并验证运行行为

为了后面对比“带符号未优化版”与“真实发布版（优化 + 剥离符号）”，我们一次编译出两个可执行文件：

```bash
# 版本 A：关闭优化 (-O0)，保留完整符号表，适合对照学习反汇编
gcc -std=c11 -Wall -Wextra -Werror -O0 crackme_xor.c -o crackme_xor

# 版本 B：开启 -O2 优化并剥离符号表 (-s)，模拟真实软件发布产物
gcc -std=c11 -Wall -Wextra -Werror -O2 -s crackme_xor.c -o crackme_xor_stripped

# 分别测试错误口令与正确口令
echo "hello123" | ./crackme_xor
echo "退出码: $?"

echo "FLAG{C_PTR_XOR_OK}" | ./crackme_xor
echo "退出码: $?"
```

实测输出：

```text
=== Stage 1 Capstone: XOR Password Checker ===
Enter secret key: [-] Access Denied! Try analyzing the binary.
退出码: 1
=== Stage 1 Capstone: XOR Password Checker ===
Enter secret key: [+] Access Granted! Stage 1 Cleared!
退出码: 0
```

> [!WARNING]
> **常见坑点与避坑指南（XOR 校验程序三大经典 Bug）**
> 1. **忽略 `(uint8_t)` 强制转换引发的符号扩展**：在 x86-64 Linux 的 GCC 中，裸写 `char` 默认是**有符号**的（范围 `-128 ~ 127`）。如果输入包含高位为 `1` 的字节（`0x80`–`0xFF`），直接做位运算或与 `int` 比较时会触发符号扩展变成 `0xFFFFFFxx`，造成难以排查的比对失败。凡是涉及字节级加密、哈希或协议解析，一律显式转为 `uint8_t`！
> 2. **把 XOR 密文错当成 C 字符串使用 `strlen`/`strcmp`**：如果明文中某个字符恰好等于单字节密钥（例如密钥 `0x5A` 遇到明文字母 `'Z'`，其 ASCII 也是 `0x5A`），异或结果就是 `0x00`！C 字符串函数一碰到 `0x00` 就会立刻停止扫描，导致后半段校验彻底失效。因此加密字节流必须像本程序一样采用 `uint8_t[]` 数组配合显式 `size_t length` 长度管理。
> 3. **忘记剥离 `fgets` 读入的换行符 `'\n'`**：用户输入 `FLAG{C_PTR_XOR_OK}` 后按下回车，`fgets` 会把 `'\n'` 一并写入缓冲区，使 `strlen(input)` 变成 `19` 而不是 `18`，永远无法通过长度检查。务必用 `input[strcspn(input, "\r\n")] = '\0';` 做清理。

---

## 四、初探 GCC 编译产物：用 `file`、`readelf`、`strings` 与 `objdump` 完成逆向闭环

现在彻底忘掉 `crackme_xor.c` 源码！假设你只收到了编译好的二进制文件 `crackme_xor`，让我们严格按照逆向分析标准工作流，一步步还原密码。

### 4.1 第 1 步：基础静态侦察（`file`、`strings`、`readelf`）

执行以下三条命令，查看文件架构、字符串表与 ELF 核心区段：

```bash
# 1. 识别架构、链接方式与是否剥离符号
file crackme_plain crackme_xor crackme_xor_stripped

# 2. 尝试直接搜索可读字符串（观察密文是否已隐身）
strings -n 6 crackme_xor | grep -E "Stage 1|Enter|FLAG|Access"

# 3. 查看 ELF 核心区段布局与权限标志
readelf -S -W crackme_xor | grep -E "Nr| \.text | \.rodata | \.data | \.bss | \.symtab "
```

Ubuntu 24.04 x86-64 实测输出：

```text
crackme_plain:        ELF 64-bit LSB pie executable, x86-64, version 1 (SYSV), dynamically linked, interpreter /lib64/ld-linux-x86-64.so.2, BuildID[sha1]=44bda1bcb90af30255b2dae18f50ab2b65b5a623, for GNU/Linux 3.2.0, not stripped
crackme_xor:          ELF 64-bit LSB pie executable, x86-64, version 1 (SYSV), dynamically linked, interpreter /lib64/ld-linux-x86-64.so.2, BuildID[sha1]=a3e8483a696c496f5c1849b2c14933c90d6300ba, for GNU/Linux 3.2.0, not stripped
crackme_xor_stripped: ELF 64-bit LSB pie executable, x86-64, version 1 (SYSV), dynamically linked, interpreter /lib64/ld-linux-x86-64.so.2, BuildID[sha1]=577bb3b960d36dbc70e2ca03a9433178b8aeec8e, for GNU/Linux 3.2.0, stripped
```

```text
=== Stage 1 Capstone: XOR Password Checker ===
Enter secret key: 
[+] Access Granted! Stage 1 Cleared!
[-] Access Denied! Try analyzing the binary.
```

```text
  [Nr] Name              Type            Address          Off    Size   ES Flg Lk Inf Al
  [16] .text             PROGBITS        0000000000001120 001120 0002ad 00  AX  0   0 16
  [18] .rodata           PROGBITS        0000000000002000 002000 0000dd 00   A  0   0 16
  [25] .data             PROGBITS        0000000000004000 003000 000010 00  WA  0   0  8
  [26] .bss              NOBITS          0000000000004020 003010 000030 00  WA  0   0 32
  [28] .symtab           SYMTAB          0000000000000000 003040 000450 18     29  19  8
```

从这三组输出里，我们瞬间获得 4 条高价值情报：
1. **架构与字节序**：`ELF 64-bit LSB ... x86-64`，说明它是 64 位小端序（LSB = Least Significant Byte first）Linux 可执行文件。
2. **`strings` 失效**：`crackme_xor` 的字符串列表里只有提示语，完全搜不到任何 `FLAG` 字样，说明密码必然经过了编码或动态计算。
3. **ELF 区段地图**：机器指令在 `.text`（起始地址 `0x1120`，权限 `AX` = 可分配且可执行），只读常量在 `.rodata`（起始地址 `0x2000`，权限 `A` = 只读）。
4. **符号表状态**：`crackme_xor` 标注为 `not stripped` 且存在 `.symtab` 区段，意味着可以直接按函数名反汇编；而 `crackme_xor_stripped` 标注为 `stripped`，后续会用来体验无符号分析。

### 4.2 第 2 步：反汇编 `main` 函数，捕获结构体参数三大线索

先用 `nm` 快速列出我们关心的符号，再用 `objdump -d -M intel` 以直观的 Intel 语法反汇编 `main`：

```bash
# 查看符号表中的自定义函数与只读常量
nm crackme_xor | grep -E "verify_password|main|SECRET_CIPHER"

# 反汇编 main 函数（-M intel 指定 Intel 语法，更贴近 Ghidra/IDA）
objdump -d -M intel --disassemble=main crackme_xor
```

`nm` 实测输出（`T` 表示在 `.text` 代码段中的全局函数，`r` 表示在 `.rodata` 只读数据段中的局部常量）：

```text
00000000000012bf T main
0000000000002010 r SECRET_CIPHER
0000000000001209 T verify_password
```

下面摘录 `main` 中最关键的两段真实反汇编（已添加逐行中文注释，你目前不需要背诵每条汇编助记符，只需顺着注释感受它与 C 源码的对应关系！）：

```asm
00000000000012bf <main>:
    12bf:  endbr64                              ; Intel CET 间接跳转安全着陆指令
    12c3:  push   rbp                           ; 保存调用者栈底指针
    12c4:  mov    rbp,rsp                       ; 建立当前函数栈帧
    12c7:  sub    rsp,0x70                      ; 在栈上开辟 112 字节局部变量空间
    12cb:  mov    rax,QWORD PTR fs:0x28         ; 读取线程栈保护金丝雀 (Stack Canary)
    12d4:  mov    QWORD PTR [rbp-0x8],rax       ; 将金丝雀存放在栈帧高地址端（紧邻旧 rbp 与返回地址下方，防止缓冲区向上溢出篡改返回地址）
    12d8:  xor    eax,eax                       ; eax 清零（经典优化：比 mov eax, 0 更短）

    ; --- 重点 1：在栈上 [rbp-0x70] 处初始化 VaultConfig 结构体！ ---
    12da:  lea    rax,[rip+0xd2f]               ; # 2010 <SECRET_CIPHER> 计算密文地址
    12e1:  mov    QWORD PTR [rbp-0x70],rax      ; config.cipher (+0x00) = 0x2010
    12e5:  mov    QWORD PTR [rbp-0x68],0x12     ; config.length (+0x08) = 0x12 (即 18)
    12ed:  mov    BYTE PTR [rbp-0x60],0x5a      ; config.key    (+0x10) = 0x5A (密钥!)
    ; ...（中间为 puts/printf/fgets/strcspn 读取用户输入到 [rbp-0x50]）...

    ; --- 重点 2：调用 verify_password(input, &config) 并判断真假 ---
    1376:  lea    rdx,[rbp-0x70]                ; 取出 &config 结构体地址
    137a:  lea    rax,[rbp-0x50]                ; 取出 input 缓冲区首地址
    137e:  mov    rsi,rdx                       ; 第 2 个参数 rsi = &config
    1381:  mov    rdi,rax                       ; 第 1 个参数 rdi = input
    1384:  call   1209 <verify_password>        ; 调用核心校验函数，bool 返回值在 al
    1389:  test   al,al                         ; 测试返回值 al 是否为 0 (false)
    138b:  je     13a3 <main+0xe4>              ; 若等于 0，则跳转到 0x13a3 打印 Access Denied!
    138d:  lea    rax,[rip+0xcf4]               ; # 2088 "[+] Access Granted! Stage 1 Cleared!"
    1394:  mov    rdi,rax
    1397:  call   10b0 <puts@plt>               ; 打印通过提示
    139c:  mov    eax,0x0                       ; return 0
    13a1:  jmp    13b7 <main+0xf8>              ; 跳转到函数收尾与栈金丝雀检查
```

太震撼了！请停下来欣赏 `12da`–`12ed` 这四条指令：
- `config.cipher`（位于 `rbp-0x70`）直接指向了 `0x2010 <SECRET_CIPHER>`；
- `config.length`（位于 `rbp-0x68`，正好是 `-0x70 + 0x08`）被直接赋值为立即数 `0x12`（十六进制 `0x12` = 十进制 `18`）；
- `config.key`（位于 `rbp-0x60`，正好是 `-0x70 + 0x10`）被直接赋值为立即数 `0x5a`！

我们前一小节手绘的结构体偏移图，就这样原封不动地出现在了真实机器码里！

> [!TIP]
> **逆向视角衔接：编译器悄悄帮我们做的两件“意料之外”的事**
> 细心的同学可能会在上面的 `main` 反汇编里发现两个细节：
> 1. **源码里写的是 `printf("[+] Access Granted!...\n")`，为什么反汇编调用的是 `puts@plt`？** 因为 GCC 识别到该 `printf` 没有 `%d`/`%s` 等格式化占位符且以 `\n` 结尾，自动将其替换为更轻快的 `puts` 函数（并且 `.rodata` 中的字符串末尾不再包含 `\n`）。以后在 Ghidra 里看到大量 `puts(...)`，不要惊讶，原代码很可能只是 `printf("...\n")`。
> 2. **源码里没写过 `fs:0x28`，为什么函数开头和结尾多了它？** 这是 GCC 默认启用的栈溢出保护机制 **Stack Canary（栈金丝雀）**。函数入口把一个随机值从 `fs:0x28` 拷贝到 `[rbp-0x8]`，返回前再次比对；若栈缓冲区溢出覆盖了这个值，程序就会调用 `__stack_chk_fail@plt` 立即终止，防止攻击者劫持返回地址。

### 4.3 第 3 步：反汇编 `verify_password`，确认核心加密算法

只看 `main` 我们已经猜到密文在 `0x2010`、长度 `18`、常量是 `0x5a`，但必须进入 `verify_password` 确认它到底执行的是 `XOR`、`ADD` 还是更复杂的算法！运行：

```bash
objdump -d -M intel --disassemble=verify_password crackme_xor
```

下面是 `verify_password` 的完整实测反汇编（重点指令已加注释）：

```asm
0000000000001209 <verify_password>:
    1209:  endbr64
    120d:  push   rbp
    120e:  mov    rbp,rsp
    1211:  sub    rsp,0x20
    1215:  mov    QWORD PTR [rbp-0x18],rdi      ; 保存第 1 个参数 input 到 [rbp-0x18]
    1219:  mov    QWORD PTR [rbp-0x20],rsi      ; 保存第 2 个参数 cfg   到 [rbp-0x20]

    ; --- 空指针检查：input == NULL || cfg == NULL || cfg->cipher == NULL ---
    121d:  cmp    QWORD PTR [rbp-0x18],0x0
    1222:  je     1237 <verify_password+0x2e>
    1224:  cmp    QWORD PTR [rbp-0x20],0x0
    1229:  je     1237 <verify_password+0x2e>
    122b:  mov    rax,QWORD PTR [rbp-0x20]      ; rax = cfg
    122f:  mov    rax,QWORD PTR [rax]           ; rax = cfg->cipher (偏移 +0x00)
    1232:  test   rax,rax
    1235:  jne    123e <verify_password+0x35>
    1237:  mov    eax,0x0                       ; 任一为空则返回 false (0)
    123c:  jmp    12bd <verify_password+0xb4>

    ; --- 第 1 关：长度检查 strlen(input) == cfg->length ---
    123e:  mov    rax,QWORD PTR [rbp-0x18]      ; 取出 input
    1242:  mov    rdi,rax
    1245:  call   10c0 <strlen@plt>             ; 调用 strlen(input)，长度存入 rax
    124a:  mov    rdx,rax                       ; rdx = strlen(input)
    124d:  mov    rax,QWORD PTR [rbp-0x20]      ; rax = cfg
    1251:  mov    rax,QWORD PTR [rax+0x8]       ; rax = cfg->length (偏移 +0x08 -> 18)
    1255:  cmp    rdx,rax                       ; 比较实际长度与期望长度
    1258:  je     1261 <verify_password+0x58>   ; 相等则进入循环
    125a:  mov    eax,0x0                       ; 长度不符返回 false
    125f:  jmp    12bd <verify_password+0xb4>

    ; --- 第 2 关：for (size_t i = 0; i < cfg->length; i++) ---
    1261:  mov    QWORD PTR [rbp-0x8],0x0       ; 循环变量 i = 0 (存放于 [rbp-0x8])
    1269:  jmp    12aa <verify_password+0xa1>   ; 先跳到循环条件判断处

    ; --- 循环体核心：encoded = (uint8_t)input[i] ^ cfg->key ---
    126b:  mov    rdx,QWORD PTR [rbp-0x18]      ; rdx = input
    126f:  mov    rax,QWORD PTR [rbp-0x8]       ; rax = i
    1273:  add    rax,rdx                       ; rax = &input[i]
    1276:  movzx  eax,BYTE PTR [rax]            ; 零扩展读取无符号字节 (uint8_t)input[i]
    1279:  mov    edx,eax                       ; edx = input[i]
    127b:  mov    rax,QWORD PTR [rbp-0x20]      ; rax = cfg
    127f:  movzx  eax,BYTE PTR [rax+0x10]       ; 读取 cfg->key (偏移 +0x10 -> 0x5A)
    1283:  xor    eax,edx                       ; ★ 核心加密指令：eax = key ^ input[i]
    1285:  mov    BYTE PTR [rbp-0x9],al         ; 将低 8 位结果存入局部变量 encoded

    ; --- 与期望密文比对：if (encoded != cfg->cipher[i]) return false ---
    1288:  mov    rax,QWORD PTR [rbp-0x20]      ; rax = cfg
    128c:  mov    rdx,QWORD PTR [rax]           ; rdx = cfg->cipher (偏移 +0x00)
    128f:  mov    rax,QWORD PTR [rbp-0x8]       ; rax = i
    1293:  add    rax,rdx                       ; rax = &cfg->cipher[i]
    1296:  movzx  eax,BYTE PTR [rax]            ; 读取 cfg->cipher[i]
    1299:  cmp    BYTE PTR [rbp-0x9],al         ; 比较 encoded 与 cfg->cipher[i]
    129c:  je     12a5 <verify_password+0x9c>   ; 相等则继续下一字节
    129e:  mov    eax,0x0                       ; 不相等则立即返回 false
    12a3:  jmp    12bd <verify_password+0xb4>

    ; --- 循环步进与边界判断 ---
    12a5:  add    QWORD PTR [rbp-0x8],0x1       ; i++
    12aa:  mov    rax,QWORD PTR [rbp-0x20]      ; rax = cfg
    12ae:  mov    rax,QWORD PTR [rax+0x8]       ; rax = cfg->length
    12b2:  cmp    QWORD PTR [rbp-0x8],rax       ; 比较 i 与 cfg->length
    12b6:  jb     126b <verify_password+0x62>   ; 无符号小于 (Jump if Below) 则继续循环
    12b8:  mov    eax,0x1                       ; 循环全部通过，返回 true (1)
    12bd:  leave                                ; 销毁栈帧 (等价于 mov rsp, rbp; pop rbp)
    12be:  ret                                  ; 返回调用者 main
```

把上面密密麻麻的汇编浓缩成一张 **C 源码 ↔ 汇编特征速查表**，你会发现反汇编其实一点也不可怕：

| C 语言语句 | 对应汇编关键指纹（Intel 语法） | 逆向判读要点 |
| :--- | :--- | :--- |
| `strlen(input) != cfg->length` | `call <strlen@plt>` + `mov rax,[rax+0x8]` + `cmp rdx,rax` | 看到调用 `strlen` 后紧跟 `cmp`，十有八九在检查密码长度 |
| `(uint8_t)input[i]` | `movzx eax, BYTE PTR [rax]` | `movzx`（零扩展移动）证明源码处理的是**无符号单字节** |
| `cfg->key` | `movzx eax, BYTE PTR [rax+0x10]` | 通过结构体指针 + 固定偏移 `+0x10` 取成员 |
| `input[i] ^ cfg->key` | `xor eax, edx` | 实锤算法为单字节异或运算 |
| `i < cfg->length`（`size_t`） | `cmp [rbp-0x8], rax` + `jb 126b` | `jb`（无符号小于跳转）而不是 `jl`（有符号），直接暴露 `i` 是无符号 `size_t` |

### 4.4 第 4 步：从 `.rodata` 提取密文并用 Python 还原明文

所有拼图已经齐备：算法是单字节 `XOR`，密钥是 `0x5A`，长度是 `18` 字节，密文存放在 `.rodata` 地址 `0x2010`。立刻用 `objdump -s -j .rodata` 导出数据：

```bash
objdump -s -j .rodata crackme_xor
```

实测输出：

```text
crackme_xor:     file format elf64-x86-64

Contents of section .rodata:
 2000 01000200 00000000 00000000 00000000  ................
 2010 1c161b1d 2119050a 0e080502 15080515  ....!...........
 2020 11270000 00000000 3d3d3d20 53746167  .'......=== Stag
 2030 65203120 43617073 746f6e65 3a20584f  e 1 Capstone: XO
 2040 52205061 7373776f 72642043 6865636b  R Password Check
 2050 6572203d 3d3d0045 6e746572 20736563  er ===.Enter sec
 2060 72657420 6b65793a 20005b21 5d204661  ret key: .[!] Fa
 2070 696c6564 20746f20 72656164 20696e70  iled to read inp
 2080 75742e0a 000d0a00 5b2b5d20 41636365  ut......[+] Acce
 2090 73732047 72616e74 65642120 53746167  ss Granted! Stag
 20a0 65203120 436c6561 72656421 00000000  e 1 Cleared!....
 20b0 5b2d5d20 41636365 73732044 656e6965  [-] Access Denie
 20c0 64212054 72792061 6e616c79 7a696e67  d! Try analyzing
 20d0 20746865 2062696e 6172792e 00         the binary..   
```

看 `2010` 和 `2020` 两行！从地址 `0x2010` 开始精确截取 **18 个字节**（注意字节数组按地址从低到高顺序排列，单字节不存在小端字节序反转问题）：

```text
0x2010 行（16 字节）：1c 16 1b 1d 21 19 05 0a 0e 08 05 02 15 08 05 15
0x2020 行（前 2 字节）：11 27
```

右侧 ASCII 预览区显示的只是 `....!...........'`，怪不得 `strings` 完全抓不到它！

现在编写一个简短的 Python 脚本 `decode_flag.py` 还原明文，并直接通过管道输入 `./crackme_xor` 完成验真：

```python
# decode_flag.py：从 .rodata 提取的 18 字节密文还原明文
cipher = bytes.fromhex("1c161b1d2119050a0e080502150805151127")
xor_key = 0x5A  # 从反汇编 config.key (+0x10) 中发现的单字节密钥

# 利用 XOR 自反性：(P ^ K) ^ K == P 逐字节解码
plaintext = bytes(b ^ xor_key for b in cipher)

print(f"密文长度: {len(cipher)} 字节")
print(f"还原明文: {plaintext.decode('ascii')}")
```

运行解密脚本并回灌校验程序：

```bash
python3 decode_flag.py
python3 -c 'print(bytes(b ^ 0x5A for b in bytes.fromhex("1c161b1d2119050a0e080502150805151127")).decode())' | ./crackme_xor
```

实测输出：

```text
密文长度: 18 字节
还原明文: FLAG{C_PTR_XOR_OK}
=== Stage 1 Capstone: XOR Password Checker ===
Enter secret key: [+] Access Granted! Stage 1 Cleared!
```

恭喜你！你已经不依赖任何高级图形化工具，仅凭阶段 1 的 C 语言基础和命令行工具，完整打通了**明文 vs 密文对比 → 反汇编定位算法 → 提取 `.rodata` 密文 → 脚本解码 → 验证通关**的逆向工程全闭环！

---

## 五、进阶对比与下一阶段衔接：当二进制被 `-O2 -s` 优化并剥离符号之后

刚才我们分析的是未剥离符号的 `-O0` 版本，所以 `nm` 和 `objdump` 能贴心地标出 `<main>`、`<verify_password>` 和 `<SECRET_CIPHER>`。但现实世界里的商业软件、游戏客户端和恶意样本几乎都会开启优化（`-O2`）并剥离符号表（`strip` / `-s`）。

让我们看看同样一份源码编译出的 `crackme_xor_stripped` 长什么样：

```bash
# 尝试读取剥离版的符号表
nm crackme_xor_stripped

# 查看 .text 段开头反汇编片段
objdump -d -M intel -j .text crackme_xor_stripped | head -n 30
```

实测输出：

```text
nm: crackme_xor_stripped: no symbols
```

```asm
0000000000001100 <.text>:
    1100:  endbr64
    1104:  push   rbx
    1105:  lea    rsi,[rip+0xefc]               # 2008 <__fprintf_chk@plt+0xf18>
    110c:  mov    edi,0x2
    1111:  sub    rsp,0x70
    1115:  mov    rax,QWORD PTR fs:0x28
    111e:  mov    QWORD PTR [rsp+0x68],rax
    1123:  lea    rax,[rip+0xf96]               # 20c0 <__fprintf_chk@plt+0xfd0>
    112a:  mov    BYTE PTR [rsp+0x10],0x5a
    112f:  lea    rbx,[rsp+0x20]
    1134:  mov    QWORD PTR [rsp+0x8],0x12
    113d:  mov    QWORD PTR [rsp],rax
    1141:  xor    eax,eax
    1143:  call   10e0 <__printf_chk@plt>
```

对比两个版本，立刻就能明白**阶段 2 与阶段 3 存在的意义**：
- 函数名 `main`、`verify_password` 和数组名 `SECRET_CIPHER` **全部消失**，`objdump` 甚至把 `.rodata` 地址错标成 `<__fprintf_chk@plt+0xfd0>`；
- 编译器为了提速去掉了 `rbp` 栈帧指针，直接通过 `[rsp+0x10]` 访问栈变量，还把 `printf` 换成了带安全检查的 `__printf_chk@plt`；
- 但核心逻辑从未真正消失——你依然能一眼认出 `mov BYTE PTR [rsp+0x10], 0x5a` 与 `mov QWORD PTR [rsp+0x8], 0x12`！

下表总结了本阶段与后续两大核心阶段的完美衔接路线：

| 学习阶段 | 你将掌握的核心能力 | 解决本课中遇到的哪个痛点 |
| :--- | :--- | :--- |
| **阶段 1：C 语言基础（已完成）** | 指针、数组、结构体偏移、位运算、栈/堆内存与小端序 | 看懂反编译器还原出来的类 C 逻辑与内存访问语义 |
| **阶段 2：x86-64 汇编与底层原理** | 通用寄存器、System V AMD64 调用约定（`rdi`/`rsi`/`rdx`）、标志位与跳转指令（`je`/`jne`/`jb`）、栈帧与编译器优化模式 | 彻底读懂 `objdump` / 调试器中的每一行原生指令，不再害怕 `-O2` 优化代码 |
| **阶段 3：Ghidra 静态反编译** | 自动化寻找无符号程序的 `main`、字符串交叉引用（XREF）、重命名函数/重构结构体、直接阅读伪 C 代码 | 面对 `stripped` 剥离版大型程序，效率比纯看 `objdump` 提升十倍以上 |

> [!TIP]
> **阶段 1 自测过关清单（迈向阶段 2 前请逐条自检）**
> 1. 我能不看参考答案，独立解释为什么 `VaultConfig` 三个字段的偏移分别是 `+0x00`、`+0x08`、`+0x10`，且结构体总大小是 `24` 字节而不是 `17` 字节。
> 2. 我能独立写出一份带 `fgets`、`strcspn` 与逐字节 XOR 校验的 C11 程序，并通过 `gcc -std=c11 -Wall -Wextra -Werror` 零警告编译。
> 3. 我能使用 `strings`、`objdump -s -j .rodata` 和 `objdump -d -M intel` 找到 `.rodata` 里的硬编码密文与密钥。
> 4. 我理解为什么明文字符串容易暴露、单字节 XOR 存在 `0x00` 截断风险以及为什么加密处理必须使用 `uint8_t`。

---

## 课后动手小练习

### 练习 1：升级为“滚动异或密钥（Rolling XOR）”校验器

**题目要求**：
单字节固定密钥 `0x5A` 有个明显弱点：只要明文中出现重复字符（比如两个 `'_'`），密文对应位置也会完全相同（上面密文中多次出现 `0x05`）。请你升级校验逻辑：让每个位置的密钥随下标动态变化，规则为 `dynamic_key = (uint8_t)(0x33 + i)`。

已知目标明文 `"ASM_IS_NEXT!"`（12 字节）经该规则加密后的密文数组如下：

```c
static const uint8_t ROLLING_CIPHER[] = {
    0x72, 0x67, 0x78, 0x69, 0x7E, 0x6B,
    0x66, 0x74, 0x7E, 0x64, 0x69, 0x1F
};
```

请编写完整的 C11 程序 `ex1_rolling_xor.c`，实现 `bool verify_rolling(const char *input)`，在 `main` 中分别测试 `"ASM_IS_NEXT!"` 与 `"ASM_IS_HARD!"`，并使用 `-Wall -Wextra -Werror` 编译验证。

<details>
<summary>点击查看参考答案与解析</summary>

完整参考代码 `ex1_rolling_xor.c`：

```c
#include <stdbool.h>
#include <stdint.h>
#include <stdio.h>
#include <string.h>

#define BASE_KEY 0x33  // 初始基础密钥

// 明文 "ASM_IS_NEXT!" 经 plain[i] ^ (uint8_t)(0x33 + i) 加密后的密文
static const uint8_t ROLLING_CIPHER[] = {
    0x72, 0x67, 0x78, 0x69, 0x7E, 0x6B,
    0x66, 0x74, 0x7E, 0x64, 0x69, 0x1F
};

bool verify_rolling(const char *input) {
    size_t expected_len = sizeof(ROLLING_CIPHER) / sizeof(ROLLING_CIPHER[0]);
    if (input == NULL || strlen(input) != expected_len) {
        return false;
    }

    for (size_t i = 0; i < expected_len; i++) {
        // 显式截断为 uint8_t，防止 i 增大后溢出为高位非零整数
        uint8_t dynamic_key = (uint8_t)(BASE_KEY + i);
        if (((uint8_t)input[i] ^ dynamic_key) != ROLLING_CIPHER[i]) {
            return false;
        }
    }
    return true;
}

int main(void) {
    const char *test_ok = "ASM_IS_NEXT!";
    const char *test_bad = "ASM_IS_HARD!";

    printf("测试 \"%s\" -> %s\n", test_ok, verify_rolling(test_ok) ? "PASS" : "FAIL");
    printf("测试 \"%s\" -> %s\n", test_bad, verify_rolling(test_bad) ? "PASS" : "FAIL");
    return 0;
}
```

编译运行与实测输出：

```bash
gcc -std=c11 -Wall -Wextra -Werror ex1_rolling_xor.c -o ex1_rolling_xor && ./ex1_rolling_xor
```

```text
测试 "ASM_IS_NEXT!" -> PASS
测试 "ASM_IS_HARD!" -> FAIL
```

**解析**：观察原字符串里的两个 `'_'`（下标 `3` 和下标 `6`），在固定密钥下密文相同，而在滚动密钥下分别变成了 `0x5F ^ 0x36 = 0x69` 与 `0x5F ^ 0x39 = 0x66`，有效消除了相同明文字符的频率特征。

</details>

---

### 练习 2：安全防御思维——用位运算消除“提前返回”计时侧信道

**题目要求**：
回头看 `crackme_xor.c` 里的循环：

```c
if (encoded != cfg->cipher[i]) {
    return false;  // 提前退出！
}
```

在密码学与真实安全审计中，这种“错一个字节就立刻 `return`”的写法存在**计时侧信道攻击（Timing Side-Channel Attack）**隐患——如果攻击者可以高精度测量函数耗时，猜对第 1 个字节时的耗时就会略长于猜错第 1 个字节，从而逐字节爆破出整条密钥。

请你用按位或赋值 `|=` 与按位异或 `^`，把上述校验循环改写为**常量时间比较（Constant-Time Comparison）**函数 `verify_constant_time`，无论第几个字节出错都必须跑完整个循环。

<details>
<summary>点击查看参考答案与解析</summary>

完整参考代码 `ex2_const_time.c`：

```c
#include <stdbool.h>
#include <stdint.h>
#include <stdio.h>
#include <string.h>

static const uint8_t SECRET_CIPHER[] = {
    0x1C, 0x16, 0x1B, 0x1D, 0x21, 0x19,
    0x05, 0x0A, 0x0E, 0x08, 0x05, 0x02,
    0x15, 0x08, 0x05, 0x15, 0x11, 0x27
};

bool verify_constant_time(const char *input, const uint8_t *cipher, size_t len, uint8_t key) {
    if (input == NULL || cipher == NULL || strlen(input) != len) {
        return false;
    }

    uint8_t diff = 0;  // 差异累加器：初始化为 0
    for (size_t i = 0; i < len; i++) {
        uint8_t encoded = (uint8_t)input[i] ^ key;
        // 若 encoded == cipher[i]，异或结果为 0；只要有任意一位不等，diff 就会永远保持非 0
        diff |= (uint8_t)(encoded ^ cipher[i]);
    }

    // 只有所有字节完全一致时，diff 才为 0
    return diff == 0;
}

int main(void) {
    size_t n = sizeof(SECRET_CIPHER);
    printf("正确密码: %s\n", verify_constant_time("FLAG{C_PTR_XOR_OK}", SECRET_CIPHER, n, 0x5A) ? "true" : "false");
    printf("错 1 字节: %s\n", verify_constant_time("FLAG{C_PTR_XOR_NO}", SECRET_CIPHER, n, 0x5A) ? "true" : "false");
    return 0;
}
```

编译运行与实测输出：

```bash
gcc -std=c11 -Wall -Wextra -Werror ex2_const_time.c -o ex2_const_time && ./ex2_const_time
```

```text
正确密码: true
错 1 字节: false
```

**解析**：在逆向 OpenSSL、SSH 或嵌入式安全芯片固件时，你会频繁看到 `diff |= a[i] ^ b[i]; return diff == 0;` 这种写法——它正是工业级常量时间内存比较（如 `CRYPTO_memcmp`）的核心模式。记住这个指纹，今后在反编译窗口里一眼就能认出“这里在做安全令牌/摘要校验”。

</details>

---

### 练习 3：阶段 3 Ghidra 预热挑战——逆向一段反编译伪代码并还原明文

**题目要求**：
下面是一段模仿 Ghidra 反编译**无符号二进制**生成的伪 C 代码（函数名与变量名已被替换为自动编号）：

```c
// 只读数据段 DAT_00102020 中的 9 字节常量数组：
// { 0x20, 0x15, 0x16, 0x21, 0x0B, 0x1E, 0x08, 0x20, 0x18 }

int FUN_00101240(char *param_1) {
    size_t sVar1;
    size_t uVar2;

    sVar1 = strlen(param_1);
    if (sVar1 != 9) {
        return 0;
    }
    uVar2 = 0;
    while (uVar2 < 9) {
        if ((unsigned char)(((unsigned char)param_1[uVar2] ^ 0x5a) + 3) != DAT_00102020[uVar2]) {
            return 0;
        }
        uVar2 = uVar2 + 1;
    }
    return 1;
}
```

请回答以下 3 个问题：
1. 输入的正确密码长度是多少？每个字符经历了怎样的两步加密变换？
2. 还原明文时，应该先减 `3` 再异或 `0x5A`，还是先异或 `0x5A` 再减 `3`？为什么？
3. 写出 Python 一行或脚本代码，还原出能让 `FUN_00101240` 返回 `1` 的正确明文字符串！

<details>
<summary>点击查看参考答案与解析</summary>

1. **长度与正向变换**：
   - 正确密码长度必须是 **`9` 字节**（由 `if (sVar1 != 9) return 0;` 确定）。
   - 每个明文字节 $P$ 经历的两步正向变换为：第 1 步先与 `0x5A` 按位异或，第 2 步再加 `3`（并按无符号单字节对 256 取模），即 $C = ((P \oplus \text{0x5A}) + 3) \bmod 256$。
2. **逆运算顺序（极其重要）**：
   - 必须遵循**“后做的先撤销（穿袜子再穿鞋 → 脱鞋再脱袜子）”**原则！
   - 正向是先 `^ 0x5A` 再 `+ 3`，因此逆向还原时必须**先减 `3`（并 `& 0xFF` 模拟无符号单字节回绕），再异或 `0x5A`**，即 $P = ((C - 3) \mathbin{\&} \text{0xFF}) \oplus \text{0x5A}$。由于异或与加法不满足交换律，若先异或再减 3 会算出完全错误的乱码。
3. **Python 还原脚本与实测结果**：

```python
dat = [0x20, 0x15, 0x16, 0x21, 0x0B, 0x1E, 0x08, 0x20, 0x18]
# 逆向顺序：先减去 3 并保持在 0~255 单字节范围内，再异或 0x5A
flag = bytes(((c - 3) & 0xFF) ^ 0x5A for c in dat).decode("ascii")
print("还原明文:", flag)
```

实测输出：

```text
还原明文: GHIDRA_GO
```

验证首字节 `'G'`（`0x47`）：`(0x47 ^ 0x5A) + 3 = 0x1D + 3 = 0x20`，与 `DAT_00102020[0]` 完全吻合！

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[综合实战（井字棋）与 C 语言内存视角总结](./14-capstone-tic-tac-toe-and-review.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一站：[主线推荐下一站](../../stage-02-assembly/01-ost2-arch1001-x86-64/01-why-learn-assembly-architecture-1001-x86-64-assembly.md)

> [!TIP]
> **🧭 🎉 恭喜完成【阶段 1：C 语言基础与 XOR 密码校验实战】！**
>
> - **主线推荐下一站**：[进入 **阶段 2：OST2 x86-64 汇编主课**，把你刚写过的 C 代码对应到真实机器指令](../../stage-02-assembly/01-ost2-arch1001-x86-64/01-why-learn-assembly-architecture-1001-x86-64-assembly.md)

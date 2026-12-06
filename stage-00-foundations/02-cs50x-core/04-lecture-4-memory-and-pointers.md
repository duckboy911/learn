# Lecture 4：十六进制、内存地址、指针、malloc/free 与栈堆布局

> 📍 **当前位置**：[首页](../../README.md) › [🧭 通关向导](../../LEARNING-PATH.md) › [阶段 0](../README.md) › [0.2 计算机底层通识（CS50x 核心 4 讲）](./README.md) › 第 4 / 4 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [阶段 0：通用打底——Python、计算机通识与 Linux](../README.md) |
> | **所属课程** | [0.2 计算机底层通识 — Harvard CS50x（核心前 4 讲）](./README.md)（第 4 / 4 课） |
> | **原视频 / 课程链接** | [Lecture 4 - Memory（08:37:55–11:03:17）](https://www.youtube.com/watch?v=8mAITcNt710&t=31075s) |
> | **官方参考资料** | [CS50x 2021 Lecture 4 Notes](https://cs50.harvard.edu/x/2021/notes/4/) ｜ [CS50x 官网](https://cs50.harvard.edu/x/) |
> | **前置知识** | 已学完 CS50x Lecture 0–2（二进制与 ASCII、C 基础语法、编译四阶段、数组、字符串与命令行参数） |
> | **资料溯源** | 基于 Harvard CS50x 2021 Lecture 4 官方讲义（Memory）系统编写，全部 C 示例均在 Linux `gcc` 环境下实测验证 |

---

## 本节学习目标

学完这一课，你将能够：

1. 熟练进行**二进制、十进制与十六进制（Hexadecimal）**之间的心算与换算，理解为什么 2 位十六进制恰好等价于 1 个字节（8 bit），并能读懂 RGB 颜色码与 `0x` 开头的内存地址。
2. 彻底掌握 C 语言中**取地址运算符 `&`**、**解引用运算符 `*`** 与**指针（Pointer）**的核心概念，看穿 CS50 中 `string` 类型的底层本质（`typedef char *string;`），并理解 `s[i]` 与 `*(s + i)` 的等价关系。
3. 分清**浅拷贝**与**深拷贝**的差异，能够规范使用 `malloc()`、`strcpy()` 与 `free()` 在堆上申请和归还动态内存，并能借助 **Valgrind** 或 **AddressSanitizer（ASan）** 定位越界写入与内存泄漏。
4. 理解函数调用中的**值传递**与**地址传递**（`swap` 案例），准确画出进程虚拟内存的经典布局（机器码区、全局区、堆与栈及其生长方向），看懂**栈溢出**、**堆溢出**与**缓冲区溢出**的底层成因。
5. 掌握 C 语言标准输入 `scanf()` 的底层机制与溢出风险，并能使用文件指针 `FILE *`（`fopen` / `fprintf` / `fread` / `fclose`）读写文本文件与探测二进制文件魔数（如 JPEG 图像文件头）。

---

## 核心英文术语对照表

> [!NOTE]
> 本课是整个阶段 0 与后续汇编语言、GDB 调试、IDA/Ghidra 反编译衔接最紧密的一课。下面这些英文术语几乎会出现在每一份反编译报告和漏洞分析文章里，务必结合内存模型彻底吃透。

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **Hexadecimal (Hex)** | 十六进制 | 逢 16 进 1 的计数系统（`0–9`、`A–F`），前缀为 `0x`，2 位十六进制正好表示 1 个字节 |
| **Memory Address** | 内存地址 | 内存中每一个字节唯一的编号（门牌号），在 64 位系统下通常显示为 `0x7fff...` 等形式 |
| **Pointer** | 指针 | 专门用来存放“另一个变量内存地址”的变量；在 64 位系统上，指针本身占 **8 字节** |
| **Dereference** | 解引用 | 对指针使用 `*` 运算符，顺着地址“走过去”读取或修改该地址里实际存放的数据 |
| **Pointer Arithmetic** | 指针算术 | 对指针做加减运算（如 `p + 1`），实际地址偏移会自动乘以所指类型的字节大小 |
| **NUL Terminator (`\0`)** | 空字符终止符 | 数值为 `0x00` 的单字节标记，C 字符串靠它标明“读到这里就结束了” |
| **Dynamic Memory Allocation** | 动态内存分配 | 程序运行时按需向操作系统申请（`malloc`）并在用完后归还（`free`）内存的机制 |
| **Heap** | 堆区 | 存放 `malloc` 动态分配数据的内存区域，从低地址向高地址生长，需程序员手动释放 |
| **Stack** | 栈区 | 存放函数调用栈帧、参数与局部变量的内存区域，从高地址向低地址生长，函数返回时自动回收 |
| **Memory Leak** | 内存泄漏 | 用 `malloc` 申请了堆内存却忘记 `free`，导致进程持续霸占内存无法回收的缺陷 |
| **Garbage Value** | 垃圾值 | 未经初始化的变量或新申请的内存块里残留的上一次使用遗留下来的随机旧数据 |
| **Segmentation Fault (Segfault)** | 段错误 | 程序试图访问不属于自己的非法内存地址（如空指针 `NULL` 或严重越界）时，被操作系统强行终止 |
| **Buffer Overflow** | 缓冲区溢出 | 写入缓冲区（数组/堆块）的数据超过了它分配的边界，覆盖了相邻内存数据甚至函数返回地址 |
| **File Pointer (`FILE *`)** | 文件指针 | `fopen()` 返回的指向文件流结构体的指针，C 程序通过它进行磁盘文件读写与定位 |

---

## 一、十六进制（Hexadecimal）：程序员如何高效阅读字节与内存地址

在 Lecture 2 中我们知道，计算机内存（RAM）就像一排拥有几十亿个格子的巨大储物柜，每一个格子占 **1 字节（Byte = 8 bit）**，并且拥有一个独一无二的编号——这就是**内存地址（Memory Address）**。

如果直接用二进制写一个 64 位内存地址，你会看到一串长得让人眼花的 64 个 `0` 和 `1`；如果用十进制写，数字又很难一眼对应到具体的二进制位（bit）。于是，计算机科学界约定俗成地采用 **十六进制（Hexadecimal，简称 Hex，基数为 16）** 来书写字节数据和内存地址。

### 1.1 十六进制的计数规则与位权

十进制有 10 个数字（`0–9`），逢 10 进 1；十六进制则有 **16 个数字**：用 `0–9` 表示 0 到 9，用字母 `A–F`（大小写等价）分别表示 10 到 15：

| 十六进制 | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | A | B | C | D | E | F |
| :---: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: |
| **十进制** | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 | 13 | 14 | 15 |
| **4 位二进制** | `0000` | `0001` | `0010` | `0011` | `0100` | `0101` | `0110` | `0111` | `1000` | `1001` | `1010` | `1011` | `1100` | `1101` | `1110` | `1111` |

仔细看上表最后一行，这就是十六进制风靡底层世界的**终极秘密**：

- **1 位十六进制**有 16 种取值（`0` 到 `F`），**精确对应 4 位二进制（半字节，Nibble）**；
- **2 位十六进制**（`00` 到 `FF`）精确对应 **8 位二进制 = 1 个字节（Byte）**！

让我们以两位十六进制数为例看它的位权（`16^1` 和 `16^0`）：

```text
位权:    16^1 (=16)    16^0 (=1)
数字:         0             A       -> 0 * 16 + 10 * 1 = 10（十进制）
数字:         0             F       -> 0 * 16 + 15 * 1 = 15（十进制）
进位:         1             0       -> 1 * 16 +  0 * 1 = 16（十进制）
最大:         F             F       -> 15 * 16 + 15 * 1 = 240 + 15 = 255（十进制）
```

为了防止十六进制的 `10`（即十进制 16）和十进制的 `10` 混淆，C 语言、Python、汇编器以及绝大多数调试器统一在十六进制数前面加上 **`0x`** 前缀：

- `0x0A` = 十进制 `10`
- `0x10` = 十进制 `16`
- `0xFF` = 二进制 `11111111` = 十进制 `255`

### 1.2 生活中的十六进制：RGB 颜色编码

你可能早就见过十六进制了——网页设计与图像软件中的 **RGB 颜色码** 正是用 6 位十六进制（3 个字节，依次代表红 R、绿 G、蓝 B 的强度，每个通道 `0x00`–`0xFF`，即 0–255）来描述颜色的：

- `000000`：红=0、绿=0、蓝=0 → 纯黑色
- `FF0000`：红=255、绿=0、蓝=0 → 最亮的纯红色
- `00FF00`：红=0、绿=255、蓝=0 → 最亮的纯绿色
- `FFFFFF`：红=255、绿=255、蓝=255 → 最亮的纯白色

只要改变这 3 个字节（24 位）的不同组合，计算机就能表示 256 × 256 × 256 = 16,777,216 种颜色。而在本课的后半段，我们还会看到内存地址与图像文件头也全部以十六进制呈现。

> [!TIP]
> **逆向视角衔接：十六进制是二进制世界的“通用母语”**
> 当你未来打开 Hex 编辑器（如 `xxd`、`ImHex`）、反汇编器（如 `objdump`、IDA Pro、Ghidra）或调试器（如 GDB）时，映入眼帘的全部是密密麻麻的十六进制：左列是 `0x401000` 这样的内存地址，中间是 `7F 45 4C 46` 或 `55 48 89 E5` 这样的原始字节（机器码）。熟练做到“看到 `0x41` 立刻反应出是十进制 `65`（ASCII 字符 `'A'`），看到 `0x10` 立刻知道偏移了 16 字节”，能帮你节省大量查表时间。

---

## 二、内存地址与指针（Addresses & Pointers）：揭开 `&` 与 `*` 的双面孔

### 2.1 用 `&` 查看变量的内存地址

在 C 语言中，当我们写下 `int n = 50;` 时，计算机会在内存中找到 **4 个连续的字节**，把十进制 `50`（十六进制 `0x00000032`）的二进制形式写进去，并把这块空间的起点标记为变量 `n`。

那么，这 4 个字节究竟住在内存的哪个门牌号？C 语言提供了两个核心运算符来操作地址：

- **`&`（取地址运算符，Address-of Operator）**：放在变量前面，表示“获取这个变量在内存中的起始地址”。
- **`*`（解引用运算符，Dereference Operator）**：放在地址（指针）前面，表示“顺着这个地址走过去，取出里面存的值”。

在 `printf` 中，打印内存地址专用格式占位符是 **`%p`**（Pointer 的首字母）。让我们写一个完整的纯标准 C 程序亲自观察：

```c
// address.c：观察变量的值、内存地址以及 *& 组合操作
#include <stdio.h>

int main(void)
{
    // 在栈上分配一个 4 字节整数变量 n，并赋值为 50
    int n = 50;

    // 1. 直接打印变量 n 的值
    printf("n value   : %d\n", n);

    // 2. 用 &n 获取 n 的首字节内存地址，用 %p 以十六进制打印
    //    (void *) 是标准 C 规范要求的 %p 参数类型转换，能消除 gcc -Wall 警告
    printf("n address : %p\n", (void *)&n);

    // 3. *&n 表示“先拿到 n 的地址，再立刻顺着地址走进去取值”，结果仍为 50
    printf("*&n value : %d\n", *&n);

    return 0;
}
```

编译并运行：

```bash
gcc -Wall -Wextra address.c -o address
./address
```

典型终端输出（你机器上的具体地址会不同，每次运行也会略有变化）：

```text
n value   : 50
n address : 0x7ffee04d85ec
*&n value : 50
```

地址本身具体是 `0x7ffee04d85ec` 还是 `0x7ffd80792f7c` 并不重要——它只是操作系统这次恰好分配给 `n` 的房间号。真正重要的是：**既然地址是一个数字，我们就可以把它存进另一个变量里，留着以后使用！**

### 2.2 什么是指针（Pointer）？

**指针（Pointer）本质上就是一个用来存放“内存地址”的变量。**

为了把 `n` 的地址存起来，我们声明一个指针变量 `p`：

```c
// pointer.c：声明指针变量、解引用取值并查看指针字节大小
#include <stdio.h>

int main(void)
{
    int n = 50;

    // 声明一个指向 int 类型的指针变量 p，并把 n 的地址存入 p
    // 注意：这里的 "*" 紧跟在类型声明里，意思是“p 是一个指针”
    int *p = &n;

    printf("n value  : %d\n", n);
    printf("n address: %p\n", (void *)&n);
    printf("p value  : %p\n", (void *)p);   // p 里面存的正是 n 的地址

    // 注意：这里的 "*" 是解引用运算符，意思是“顺着 p 存的地址找过去取值”
    printf("*p value : %d\n", *p);

    // 打印 int 与 int* 在 64 位系统下的字节宽度
    printf("sizeof(int)  = %zu bytes\n", sizeof(int));
    printf("sizeof(int*) = %zu bytes\n", sizeof(int *));

    return 0;
}
```

编译运行：

```bash
gcc -Wall -Wextra pointer.c -o pointer
./pointer
```

实测输出：

```text
n value  : 50
n address: 0x7ffee04d85ec
p value  : 0x7ffee04d85ec
*p value : 50
sizeof(int)  = 4 bytes
sizeof(int*) = 8 bytes
```

请重点体会最后两行输出：**现代主流操作系统和 CPU 都是 64 位的**，意味着寻址空间使用 64 个二进制位，因此**任何类型的指针（`int *`、`char *`、`double *`）本身都占用 8 字节**，是普通 `int`（4 字节）的两倍大！

我们可以用 CS50 经典的“**邮箱（Mailbox）类比**”和 ASCII 内存图来彻底看懂 `n` 与 `p` 的关系：

```text
      变量 p (占 8 字节，自身也有地址，例如 0x7ffee04d85e0)
      +--------------------------+
      |     0x7ffee04d85ec       |  <-- 邮箱 p 里装的不是 50，而是另一张写着地址的纸条
      +------------+-------------+
                   |
                   |  解引用 *p（按纸条上的门牌号找过去）
                   v
      变量 n (占 4 字节，位于地址 0x7ffee04d85ec)
      +--------------------------+
      |            50            |  <-- 邮箱 n 里装的才是真正的整数 50
      +--------------------------+
```

只要我们记住“指针 `p` 指向 `n`”，在画逻辑图时甚至可以忽略具体的 `0x7ffee...` 数字，直接用一个箭头 `p ---> [ 50 ]` 来抽象表示！

> [!WARNING]
> **避坑指南：C 语言中星号 `*` 的“精神分裂”写法**
> 初学 C 语言最容易晕的地方，就是 `*` 在两个地方意思完全不同：
> 1. **在变量声明语句中**（前面带类型名，如 `int *p = &n;`）：`*` 只是类型的一部分，用来告诉编译器“**`p` 是一个指向 `int` 的指针变量**”，此时赋值号右边给的是地址 `&n`（千万不要误以为是给 `*p` 赋值）。
> 2. **在普通表达式语句中**（前面没有类型名，如 `printf("%d", *p);` 或 `*p = 99;`）：`*` 是**解引用运算符**，意思是“**顺着 `p` 里的地址跳过去，读写目标内存**”。
>
> 另外，如果你在同一行声明多个指针，例如 `int *p, q;`——这里只有 `p` 是 `int *` 指针，`q` 只是普通的 `int`！最稳妥的工程习惯是**每行只声明一个指针变量**。

---

## 三、字符串的真相与指针算术（Strings & Pointer Arithmetic）

### 3.1 揭开 CS50 `string` 的面纱：C 语言里根本没有原生 `string` 类型！

在 CS50x 前三讲里，我们一直用 `<cs50.h>` 里的 `string s = "HI!";` 来存放字符串。这一讲终于要揭开“魔术的秘密”了：**标准 C 语言本身根本不存在 `string` 这个关键字！**

回忆一下 `"HI!"` 在内存中是怎么排布的——它由 4 个紧挨着的单字节字符构成，末尾藏着一个不可见的空字符终止符 **`\0`（数值 0）**：

```text
内存地址:   0x6244c046d008   0x6244c046d009   0x6244c046d00a   0x6244c046d00b
          +----------------+----------------+----------------+----------------+
内存内容:  |      'H'       |      'I'       |      '!'       |      '\0'      |
          +----------------+----------------+----------------+----------------+
数组下标:        s[0]             s[1]             s[2]             s[3]
                  ^
                  |
指针变量 s: [ 0x6244c046d008 ]  <-- s 只保存了第一个字符 'H' 的地址！
```

因为后续字符全部背靠背连续排列在内存中，所以变量 `s` **不需要**保存整个字符串，它**只需要保存首字符 `'H'` 的地址**（也就是 `&s[0]`）！当 `printf("%s\n", s)` 执行时，它就从 `s` 记录的首地址出发，一个字节一个字节地往后读并打印，直到撞见 `\0` 为止。

事实上，CS50 官方头文件 `<cs50.h>` 里的秘密，仅仅是下面这一行 `typedef` 类型别名定义：

```c
typedef char *string;
```

没错！`string s = "HI!";` 在编译器眼里，**完完全全等价于**标准 C 写法：

```c
char *s = "HI!";
```

从这一刻起，你再也不需要依赖 `<cs50.h>` 拐杖了——你可以直接用纯标准 C 的 `char *` 在任何一台 Linux、macOS 或 Windows 电脑上驾驭字符串！

### 3.2 指针算术（Pointer Arithmetic）与 `s[i]` 的本质

既然 `s` 里存的只是一个地址，既然下一个字符就紧挨着它，那我们能不能直接对地址做加法，跳过中括号 `[]` 直接读取内存呢？答案是肯定的！这种对指针地址进行加减的运算叫做 **指针算术（Pointer Arithmetic）**。

让我们通过下面这个程序，同时观察 `char *` 和 `int *` 做指针加法时的惊人现象：

```c
// ptr_arith.c：验证指针算术、数组下标等价性与步长（Stride）缩放
#include <stdio.h>

int main(void)
{
    // 1. char * 字符串指针（每个元素占 1 字节）
    char *s = "HI!";
    printf("s = %p\n", (void *)s);

    // *s 等价于 s[0]，*(s + 1) 等价于 s[1]
    printf("*(s + 0) = %c  (address: %p)\n", *s, (void *)s);
    printf("*(s + 1) = %c  (address: %p)\n", *(s + 1), (void *)(s + 1));
    printf("*(s + 2) = %c  (address: %p)\n", *(s + 2), (void *)(s + 2));
    printf("*(s + 3) = %d  (NUL terminator, address: %p)\n", *(s + 3), (void *)(s + 3));

    // 2. int 数组（在表达式中数组名会自动退化为指向首元素的 int * 指针，每个元素占 4 字节）
    int numbers[] = {4, 6, 8, 2};
    printf("\nnumbers[0] = %d (address: %p)\n", *numbers, (void *)numbers);
    printf("numbers[1] = %d (address: %p)\n", *(numbers + 1), (void *)(numbers + 1));
    printf("numbers[2] = %d (address: %p)\n", *(numbers + 2), (void *)(numbers + 2));

    return 0;
}
```

编译运行：

```bash
gcc -Wall -Wextra ptr_arith.c -o ptr_arith
./ptr_arith
```

实测输出：

```text
s = 0x6244c046d008
*(s + 0) = H  (address: 0x6244c046d008)
*(s + 1) = I  (address: 0x6244c046d009)
*(s + 2) = !  (address: 0x6244c046d00a)
*(s + 3) = 0  (NUL terminator, address: 0x6244c046d00b)

numbers[0] = 4 (address: 0x7ffc610c1650)
numbers[1] = 6 (address: 0x7ffc610c1654)
numbers[2] = 8 (address: 0x7ffc610c1658)
```

请停下来仔细端详上面两组地址的变化规律——这是你理解底层内存的**顿悟时刻**：

1. **`s[i]` 仅仅是 `*(s + i)` 的语法糖（Syntactic Sugar）**：编译器在把 C 代码翻译成机器码时，根本不在乎你写的是 `s[2]` 还是 `*(s + 2)`，它们会被编译成完全相同的寻址指令！
2. **指针加 1，并不是盲目把地址数字加 1，而是加上 `sizeof(所指类型)` 字节！**
   - `s` 是 `char *`，每个 `char` 占 1 字节，所以 `s + 1` 让地址从 `...d008` 变成 `...d009`（`+1` 字节）。
   - `numbers` 是 `int` 数组（退化为 `int *`），每个 `int` 占 4 字节，所以 `numbers + 1` 让地址从 `...1650` 直接跳到 `...1654`（`+4` 字节），`numbers + 2` 跳到 `...1658`（`+8` 字节）！这也是为什么声明指针时必须指明它是 `int *` 还是 `char *`。
3. **禁止越界访问**：如果你手痒去打印 `*(s + 10000)`，指针就会跨越当前程序合法的内存页，操作系统会毫不留情地杀死进程并报错 **`Segmentation fault (core dumped)`**（段错误）。

> [!TIP]
> **逆向视角衔接：反编译代码里满屏的 `*(ptr + 4)` 从哪来？**
> 当你用 Ghidra 或 IDA Pro 反编译一个剥离了符号的二进制程序时，经常会看到类似 `*(int *)(param_1 + 0x8)` 或 `*(char *)(rax + rcx)` 这样的表达式，看起来很吓人。学完本节后你一眼就能还原它的真实含义：它就是原 C 代码里按偏移访问数组元素（如 `arr[2]`，因为 `2 * 4 = 0x8`）或访问结构体成员的底层写法！

---

## 四、字符串比较、深浅拷贝与动态内存管理（Compare, Copy, `malloc` & `free`）

一旦看清了“字符串变量本质上是指针”，Lecture 2 里曾经让你一头雾水的两个经典坑点立刻就迎刃而解了。

### 4.1 为什么不能用 `==` 比较两个字符串？

看看下面这段初学者最常踩坑的逻辑：

```c
// compare_demo.c：对比“比较指针地址”与“比较字符串内容”
#include <stdio.h>
#include <string.h>

int main(void)
{
    // 定义两个各自独立的字符数组，虽然内容都是 "HI!"，但住在内存的两个不同房间
    char s[] = "HI!";
    char t[] = "HI!";

    printf("s address: %p\n", (void *)s);
    printf("t address: %p\n", (void *)t);

    // 错误示范：s == t 比较的是两个数组首地址是否相等，结果永远是 Different！
    if (s == t)
    {
        printf("Using ==      : Same\n");
    }
    else
    {
        printf("Using ==      : Different (because addresses differ!)\n");
    }

    // 正确做法：使用 <string.h> 提供的 strcmp() 逐字节比对内容，完全一致返回 0
    if (strcmp(s, t) == 0)
    {
        printf("Using strcmp(): Same\n");
    }
    else
    {
        printf("Using strcmp(): Different\n");
    }

    return 0;
}
```

用 `==` 比较两个 `char *` 时，C 语言只会拿两个 `0x7fff...` 地址数字做比对；因为 `s` 和 `t` 住在不同的内存区域，地址必然不等！只有调用 `strcmp(s, t)`，它才会用循环同时顺着 `s` 和 `t` 两个指针逐字符比对，直到遇到不同字符或同时遇到 `\0` 返回 `0`。

### 4.2 浅拷贝的灾难：为什么 `char *t = s;` 改一个会动俩？

假设我们有一个可修改的字符串 `char s[] = "hi!";`，想把它复制一份到 `t`，然后把 `t` 的首字母改成大写 `'H'`，同时**保持 `s` 不变**。如果你这样写：

```c
char s[] = "hi!";
char *t = s;          // 灾难！这里只复制了地址，没有复制字符！
t[0] = toupper(t[0]); // 修改 t[0]，其实改的就是 s[0] 所在的同一块内存！
```

内存里实际发生的情况如下：

```text
s ---+
     |---> [ 'H' | 'i' | '!' | '\0' ]   <-- s 和 t 指向同一块内存！改 t[0] 就连累了 s[0]！
t ---+
```

这种只复制指针地址、共用同一份底层数据的行为，称为**浅拷贝（Shallow Copy）**。

### 4.3 真正的深拷贝：`malloc`、`strcpy` 与 `free`

要想让 `t` 拥有一块属于自己的独立空间（**深拷贝，Deep Copy**），我们需要向操作系统动态申请一块足够大的新内存，把字符逐个搬过去，并在用完后归还操作系统：

- **`malloc(size_t size)`**（Memory Allocation，声明在 `<stdlib.h>`）：在**堆（Heap）**上申请 `size` 个连续字节的内存，成功时返回这块内存的首地址；如果系统内存耗尽导致申请失败，则返回空指针 **`NULL`**（本质上是地址 `0x0`）。
- **`strcpy(dest, src)`**（声明在 `<string.h>`）：把 `src` 指向的字符串（包括结尾的 `\0`）逐字节复制到 `dest`。
- **`free(void *ptr)`**（声明在 `<stdlib.h>`）：把之前 `malloc` 申请的堆内存归还给系统，防止**内存泄漏（Memory Leak）**。

请仔细阅读下面这份标准、无警告、生产级规范的 `copy.c`：

```c
// copy.c：使用 malloc、strcpy 与 free 实现安全的字符串深拷贝
#include <ctype.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

int main(void)
{
    char s[] = "hi!";

    // 1. 计算所需字节数：strlen(s) 不包含结尾的 '\0'，所以必须 + 1！
    char *t = malloc(strlen(s) + 1);

    // 2. 防御性编程：永远检查 malloc 是否返回 NULL（内存不足时解引用 NULL 会崩溃）
    if (t == NULL)
    {
        return 1;
    }

    // 3. 将 s 的全部字符连同 '\0' 逐字节复制到新分配的堆内存 t 中
    //    等价于手写循环：for (size_t i = 0, n = strlen(s); i <= n; i++) t[i] = s[i];
    strcpy(t, s);

    // 4. 仅修改 t 的首字母为大写（强转 unsigned char 避免 toupper 在负 char 时的未定义行为）
    if (strlen(t) > 0)
    {
        t[0] = (char)toupper((unsigned char)t[0]);
    }

    // 5. 观察两者的内容和地址：内容独立，且 s 在栈上，t 在堆上
    printf("s: %s (at %p)\n", s, (void *)s);
    printf("t: %s (at %p)\n", t, (void *)t);

    // 6. 黄金法则：有借有还！每一次成功的 malloc，最终都必须对应一次 free
    free(t);
    return 0;
}
```

编译运行：

```bash
gcc -Wall -Wextra copy.c -o copy
./copy
```

实测输出：

```text
s: hi! (at 0x7ffe2ff8ed54)
t: Hi! (at 0x64bb622322a0)
```

太棒了！`s` 依然保持 `"hi!"`，而 `t` 变成了 `"Hi!"`，并且从地址也能看出它们分别位于两块完全独立的内存空间。

> [!WARNING]
> **避坑指南：绝对不要试图修改字符串字面量（String Literal）！**
> 你可能注意到，上面的 `copy.c` 写的是 `char s[] = "hi!";`（在栈上创建一份可修改的字符数组副本），而不是 `char *s = "hi!";`。
> 为什么？因为双引号包裹的字符串字面量 `"hi!"` 通常被编译器存放在只读数据段（**`.rodata`**）中。如果你写 `char *s = "hi!";` 然后试图执行 `s[0] = 'H';`，操作系统会因为你试图改写只读内存页而直接触发 **Segmentation fault**！这也是 CS50 的 `get_string()` 能修改内容（它内部用了 `malloc` 在堆上分配）而裸写 `char *s = "hi!";` 却不能原地修改的根本原因。

---

## 五、内存体检与常见陷阱：`valgrind`、AddressSanitizer 与垃圾值（Garbage Values）

C 语言把操控内存的超级权力交给了程序员，却几乎不做任何“安全护栏”检查。很多极其致命的内存 Bug，在普通运行时竟然**不会立刻崩溃**，而是潜伏在程序里随时爆炸。

### 5.1 经典的 `memory.c` 双重 Bug 案例

看看 CS50 Lecture 4 讲义中这段著名的“看似无害、实则剧毒”的代码：

```c
// memory_bug.c：同时包含“堆缓冲区越界写”与“内存泄漏”两个经典 Bug
#include <stdio.h>
#include <stdlib.h>

int main(void)
{
    // 申请存放 3 个 int 的堆内存（共 3 * 4 = 12 字节），合法下标只有 0、1、2！
    int *x = malloc(3 * sizeof(int));
    if (x == NULL)
    {
        return 1;
    }

    // Bug 1：忘记从 0 开始，x[3] 写到了第 4 个 int 的位置，越界 4 字节（Heap Buffer Overflow）！
    x[1] = 72;
    x[2] = 73;
    x[3] = 33;

    // Bug 2：程序结束前忘记调用 free(x);，造成 12 字节内存泄漏（Memory Leak）！
    return 0;
}
```

如果你直接用普通命令 `gcc memory_bug.c -o memory_bug && ./memory_bug` 运行，大概率什么都不会报错，程序安静地退出——**而这正是最可怕的地方**！

### 5.2 用 `valgrind` 与 AddressSanitizer（ASan）照出隐形 Bug

为了揪出这些潜伏的内存错误，CS50 介绍了 Linux 下久负盛名的内存体检工具 **`valgrind`**。使用方式非常简单（编译时记得加 **`-g`** 保留源码行号调试信息）：

```bash
gcc -g memory_bug.c -o memory_bug
valgrind ./memory_bug
```

如果系统安装了 `valgrind`（Ubuntu/Debian 可通过 `sudo apt install valgrind` 安装），它会清晰地报告两项罪状：
1. **`Invalid write of size 4`**（对应 `memory_bug.c` 中 `x[3] = 33;` 这一行，明确指出 `Address ... is 0 bytes after a block of size 12 alloc'd`——你在 12 字节堆块末尾越界写了 4 字节！）；
2. **`12 bytes in 1 blocks are definitely lost`**（在 `LEAK SUMMARY` 中指出 `malloc` 申请的 12 字节在退出时未释放）。

除了 `valgrind`，现代 GCC 和 Clang 编译器还直接内置了更快的检测器——**AddressSanitizer（ASan）与 LeakSanitizer（LSan）**，无需额外装软件，只需在编译时加上 **`-fsanitize=address`** 参数：

```bash
gcc -g -fsanitize=address memory_bug.c -o memory_bug
./memory_bug
```

下面是在真实 Linux 终端中抓到的实测报错输出（已节选核心行）：

```text
=================================================================
==20558==ERROR: AddressSanitizer: heap-buffer-overflow on address 0x50200000001c ...
WRITE of size 4 at 0x50200000001c thread T0
    #0 0x5ee2050dd29c in main memory_bug.c:17

0x50200000001c is located 0 bytes after 12-byte region [0x502000000010,0x50200000001c)
allocated by thread T0 here:
    #0 0x7fac158fd9c7 in malloc ...
    #1 0x5ee2050dd1be in main memory_bug.c:8

SUMMARY: AddressSanitizer: heap-buffer-overflow memory_bug.c:17 in main
```

如果把下标改成 `x[0]`, `x[1]`, `x[2]` 却依然忘记 `free(x)`，再运行带 `-fsanitize=address` 的程序，内置的 LeakSanitizer 就会立刻抓到内存泄漏：

```text
=================================================================
==20568==ERROR: LeakSanitizer: detected memory leaks

Direct leak of 12 byte(s) in 1 object(s) allocated from:
    #0 0x7d324d2fd9c7 in malloc ...
    #1 0x62fd35e1b1be in main leak.c:5

SUMMARY: AddressSanitizer: 12 byte(s) leaked in 1 allocation(s).
```

直到我们把下标改为 `x[0]..x[2]` **并且**在 `return 0;` 之前加上 `free(x);`，无论是 `valgrind` 还是 ASan 才会给出“零错误、零泄漏”的体检合格报告！

### 5.3 垃圾值（Garbage Values）与野指针的危害

在 Python 里，你无法使用一个还没赋值的变量；但在 C 语言里，**出于极致性能考虑，声明局部变量或 `malloc` 申请的内存并不会自动清零**！那块内存里残留着上一次程序或函数留下的旧二进制位，被称为 **垃圾值（Garbage Values）**：

```c
// garbage.c：演示未初始化数组中的残留垃圾值（请勿在生产代码中效仿）
#include <stdio.h>

int main(void)
{
    // 只声明、不初始化：数组里的 3 个整数是栈上残留的随机旧值
    int scores[3];
    for (int i = 0; i < 3; i++)
    {
        printf("%d\n", scores[i]);
    }
    return 0;
}
```

对于普通 `int`，读到垃圾值顶多算出离谱的数字（甚至在某些安全场景下导致**敏感信息泄露**，比如读出上一个函数遗留在栈上的密码或密钥！）。而如果是**未初始化的指针（野指针，Wild Pointer）**，后果会直接演变成灾难：

```c
int *p;      // p 没有初始化，里面存着一个完全随机的垃圾地址！
*p = 42;     // 灾难！试图往一个随机地址写入 42 -> 立即触发 Segmentation fault，或暗中破坏其他变量！
```

养成好习惯：**声明指针时，如果暂时还没指向合法对象，一律初始化为 `NULL`**（如 `int *p = NULL;`），并且 `free(p);` 之后立即置空 `p = NULL;`，彻底杜绝野指针和悬垂指针（Dangling Pointer）。

> [!TIP]
> **逆向视角衔接：从 `malloc`/`free` 到二进制漏洞利用（Pwn）**
> 本节看似简单的几个内存错误，正是现代软件安全漏洞榜单的常客：
> - **`memory_bug.c` 的越界写入** → **堆溢出（Heap Buffer Overflow）**，可破坏堆管理器元数据或篡改相邻对象的函数指针；
> - **`free(p)` 之后忘记置 `NULL` 并继续读写 `*p`** → 臭名昭著的 **释放后重用（Use-After-Free，UAF）**；
> - **对同一指针调用两次 `free(p)`** → **双重释放（Double Free）**；
> - **读未初始化的栈/堆内存** → **信息泄露（Info Leak）**，攻击者借此绕过地址随机化（ASLR）。
>
> 在后续进入 Linux 调试与漏洞分析阶段时，你会反复回想起今天写过的这几行 C 代码。

---

## 六、值传递 vs 地址传递（Swap）与进程内存布局（Memory Layout）

### 6.1 为什么普通 `swap(x, y)` 换不动两个数？

假设我们要写一个函数 `swap`，把 `main` 函数里 `x = 1` 和 `y = 2` 的值互换。直觉写法如下：

```c
void swap_wrong(int a, int b)
{
    int tmp = a;
    a = b;
    b = tmp;
}
```

结果在 `main` 里调用 `swap_wrong(x, y);` 之后，`x` 还是 `1`，`y` 还是 `2`！原因只有一个：**C 语言的函数参数默认采用“值传递（Pass by Value）”**。调用 `swap_wrong(x, y)` 时，系统会在栈上为 `swap_wrong` 开辟一块独立的**栈帧（Stack Frame）**，把 `x` 和 `y` 的值**复印**一份放进参数 `a` 和 `b`。`swap_wrong` 忙活半天，换的只是自己的复印件；函数一返回，它的栈帧就被回收了，`main` 里的原件纹丝不动！

要真正修改调用者栈帧里的变量，必须改用**地址传递（Pass by Reference / Pointer）**：把 `&x` 和 `&y` 传进去，让 `swap_right` 顺着指针 `*a`、`*b` 直接把手伸进 `main` 的房间去交换原件！

```c
// swap.c：对比值传递（失败）与指针传递（成功）
#include <stdio.h>

// 错误版本：只交换了局部变量副本 a 和 b
void swap_wrong(int a, int b)
{
    int tmp = a;
    a = b;
    b = tmp;
}

// 正确版本：接收两个 int 指针，通过解引用直接修改调用者的原始变量
void swap_right(int *a, int *b)
{
    int tmp = *a;  // 取出 a 指向的地址里的值（即 main 中的 x）
    *a = *b;       // 把 b 指向的值（y）写入 a 指向的位置（x）
    *b = tmp;      // 把暂存的原 x 写入 b 指向的位置（y）
}

int main(void)
{
    int x = 1;
    int y = 2;

    printf("Before swap : x is %d, y is %d\n", x, y);

    swap_wrong(x, y);
    printf("swap_wrong  : x is %d, y is %d\n", x, y);

    // 传入 x 和 y 的内存地址
    swap_right(&x, &y);
    printf("swap_right  : x is %d, y is %d\n", x, y);

    return 0;
}
```

编译运行并观察实测输出：

```bash
gcc -Wall -Wextra swap.c -o swap
./swap
```

```text
Before swap : x is 1, y is 2
swap_wrong  : x is 1, y is 2
swap_right  : x is 2, y is 1
```

### 6.2 进程虚拟内存布局（Memory Layout）全景图

刚才我们不断提到“代码段”、“全局变量”、“堆（Heap）”和“栈（Stack）”。当一个编译好的 C 程序在 Linux 上启动运行时，操作系统会为这个进程分配一整块井然有序的**虚拟内存空间**。

下面这张图完整描绘了 CS50 Lecture 4 讲义中最核心的**内存布局模型**（图中由上到下为**低地址 → 高地址**，与 CS50 课堂板书顺序保持一致）：

```mermaid
flowchart TD
    subgraph VM["进程虚拟内存布局 (低地址 -> 高地址)"]
        direction TB
        TEXT["1. Machine Code / .text 代码段 (只读可执行, 存放编译后的机器指令)"]
        DATA["2. Globals / .rodata & .data 全局区 (存放字符串字面量与全局变量)"]
        HEAP["3. Heap 堆区 (malloc 动态分配, 向高地址方向向下生长)"]
        FREE["未分配的自由虚拟地址空间 (堆与栈相向生长的缓冲地带)"]
        STACK["4. Stack 栈区 (函数栈帧与局部变量, 向低地址方向向上生长)"]

        TEXT --> DATA
        DATA --> HEAP
        HEAP ---|"↓ malloc() 向高地址扩张"| FREE
        FREE ---|"↑ 函数调用压栈向低地址扩张"| STACK
    end
```

再对照看一眼函数调用时栈区内部（以 `main` 调用 `swap_right` 为例）的细粒度 ASCII 布局：

```text
低地址 (例如 0x5555...)
+-------------------------------------------------------+
|  Machine Code (.text)      : main(), swap_right() 指令 |
+-------------------------------------------------------+
|  Globals (.rodata / .data) : 全局变量、字符串常量 "HI!"  |
+-------------------------------------------------------+
|  Heap (堆)                 : malloc() 分配的数据        |
|        |  向高地址生长                                  |
|        v                                              |
|                                                       |
|               ... 大片未分配自由空间 ...                 |
|                                                       |
|        ^                                              |
|        |  向低地址生长                                  |
|  +-------------------------------------------------+  |
|  | swap_right 栈帧: tmp, a (&x), b (&y)            |  |
|  +-------------------------------------------------+  |
|  | main 栈帧      : x = 1, y = 2                   |  |
|  +-------------------------------------------------+  |
|  Stack (栈)                                           |
+-------------------------------------------------------+
高地址 (例如 0x7fff...)
```

光看图还不够过瘾——让我们直接写一个 20 行 C 程序，把这几个区域在真实 Linux 进程中的十六进制内存地址全部打印出来亲眼验证！

```c
// layout.c：打印程序五大内存区域的真实虚拟地址，直观验证内存布局
#include <stdio.h>
#include <stdlib.h>

// 定义一个已初始化的全局变量（存放在 .data 全局区）
int global_var = 42;

int main(void)
{
    // 局部变量（存放在 Stack 栈区）
    int local_var = 10;

    // 动态分配变量（存放在 Heap 堆区）
    int *heap_var = malloc(sizeof(int));
    if (heap_var == NULL)
    {
        return 1;
    }
    *heap_var = 99;

    // 从低地址到高地址依次打印各区域地址
    printf("Machine Code (main)  : %p\n", (void *)main);
    printf("String Literal       : %p\n", (void *)"HI!");
    printf("Global (.data)       : %p\n", (void *)&global_var);
    printf("Heap (malloc)        : %p\n", (void *)heap_var);
    printf("Stack (local_var)    : %p\n", (void *)&local_var);

    free(heap_var);
    return 0;
}
```

编译运行：

```bash
gcc -Wall -Wextra layout.c -o layout
./layout
```

实测输出：

```text
Machine Code (main)  : 0x58ce3fb691a9
String Literal       : 0x58ce3fb6a03a
Global (.data)       : 0x58ce3fb6c010
Heap (malloc)        : 0x58ce60c892a0
Stack (local_var)    : 0x7fff998047bc
```

看看这组从真实 Linux 内核跑出来的地址，从小到大排列得严丝合缝：
`0x58ce3fb691a9`（代码） `<` `0x58ce3fb6a03a`（只读字符串） `<` `0x58ce3fb6c010`（全局变量） `<` `0x58ce60c892a0`（堆） `<<` `0x7fff998047bc`（栈）！

### 6.3 理解三大溢出：栈溢出、堆溢出与缓冲区溢出

有了上面这张全景图，CS50 讲义里提到的三个安全高频词瞬间就变得无比直观：

- **堆溢出（Heap Overflow）**：两种常见情形——一是不断 `malloc` 却不 `free`，把堆空间撑爆（甚至威胁到其他区域）；二是像前面 `memory_bug.c` 那样，往堆上某个数组写入数据超出了它申请的字节范围，覆盖了后面相邻堆块的内容。
- **栈溢出（Stack Overflow）**：两种常见情形——一是写出没有终止条件的无限递归函数，每次调用都压入一个新栈帧，瞬间耗尽几 MB 的默认栈上限导致崩溃；二是栈上的局部数组发生越界写，把同一栈帧里紧挨着保存的**函数返回地址**给覆写掉了！
- **缓冲区溢出（Buffer Overflow）**：上述越界写入的统称。只要一块定长内存区（Buffer，无论在栈上还是堆上）没有检查输入长度就往里灌数据，就会溢出污染相邻内存。

> [!TIP]
> **逆向视角衔接：为什么每次运行 `./layout` 地址都会变？（初识 ASLR）**
> 如果你连续运行两次 `./layout`，会发现 `0x58ce...` 和 `0x7fff...` 每次都在变化！这是现代 Linux 默认开启的安全防御机制——**ASLR（Address Space Layout Randomization，地址空间布局随机化）**。操作系统故意把代码段、堆、栈的起始基址随机打乱，增加攻击者猜测内存地址的难度。不过你可以注意到：**无论基址怎么变，代码段 → 全局区 → 堆 → 栈的相对大小顺序永远不变**，且每个地址末 3 位十六进制（页内偏移，如 `...1a9`）依然保持固定——这在后续逆向调试（GDB）与 ELF 动态分析中极其有用！

---

## 七、底层输入与安全隐患：`scanf` 为什么危险？

在前几讲我们用 CS50 的 `get_int()` 和 `get_string()` 读取用户输入。脱离 CS50 库之后，C 语言标准库 `<stdio.h>` 提供了底层输入函数 **`scanf()`**。

### 7.1 读取整数：为什么必须传 `&x`？

```c
// scanf_int.c：使用 scanf 读取用户输入的整数
#include <stdio.h>

int main(void)
{
    int x = 0;
    printf("x: ");

    // 必须传 &x（地址传递）！否则 scanf 只能拿到 x 的副本，无法修改 main 里的 x
    // 同时检查 scanf 返回值：成功解析 1 个整数时应返回 1
    if (scanf("%d", &x) == 1)
    {
        printf("You entered x: %d\n", x);
    }
    else
    {
        printf("Invalid integer input!\n");
    }
    return 0;
}
```

这一步和 `swap_right(&x, &y)` 的原理完全一致：`scanf` 是一个外部函数，它要想把键盘输入的数字写回 `main` 栈帧中的 `x`，就必须知道 `x` 的内存地址 `&x`。

### 7.2 读取字符串：`scanf("%s", s)` 的两颗超级地雷

当你想用 `scanf` 读取字符串时，会遇到两个极其经典的深坑：

- **地雷 1：未分配空间的裸指针**
  ```c
  char *s = NULL;     // 或者根本未初始化 char *s;
  scanf("%s", s);     // 立刻段错误！根本没有给字符准备落脚的房间！
  ```
- **地雷 2：定长数组不限长度输入（经典栈缓冲区溢出漏洞！）**
  ```c
  char s[4];          // 栈上只分配了 4 字节（最多放 3 个字符 + 1 个 '\0'）
  printf("s: ");
  scanf("%s", s);     // 注意：数组名 s 本身就是首地址，不用写 &s
  ```
  如果用户乖乖输入 `cat`（3 字节 + `\0` = 4 字节），程序正常运行；可一旦用户多敲了几个字母，比如输入 `aaaaaaaaaaaaaaa`，`scanf("%s", s)` **完全不知道 `s` 只有 4 字节大**，它会一股脑把后面的字节全部覆盖到栈上的其他内存里，直接引发栈缓冲区溢出（在启用保护的现代 GCC 下可能会触发 `*** stack smashing detected ***: terminated`）。

**正确的安全写法**：永远明确限制最大读取长度！可以用带宽度限制的 `scanf("%3s", s)`（给 `\0` 留 1 字节），或者在工程中优先使用 **`fgets()`**：

```c
// safe_input.c：使用 fgets 安全读取包含空格的一行字符串，杜绝缓冲区溢出
#include <stdio.h>
#include <string.h>

int main(void)
{
    char s[16];
    printf("Enter a string (max 15 chars): ");

    // fgets 最多读取 sizeof(s) - 1 个字符，并自动在末尾补 '\0'
    if (fgets(s, sizeof(s), stdin) != NULL)
    {
        // 去掉 fgets 可能一并读入的末尾换行符 '\n'
        s[strcspn(s, "\n")] = '\0';
        printf("Safe output: %s\n", s);
    }
    return 0;
}
```

> [!WARNING]
> **避坑指南：C 语言中的危险函数黑名单**
> 在阅读老旧 C 代码或做逆向审计时，只要看到 **`gets()`**（已被 C11 标准彻底废除）、不带宽度限制的 **`scanf("%s", buf)`**、以及不做长度检查的 **`strcpy()`** / **`strcat()`**，请立刻拉响红色警报！它们全部不会检查目标缓冲区边界，是 CTF Pwn 题和真实世界 CVE 缓冲区溢出漏洞最常出现的“头号嫌疑人”。

---

## 八、文件指针与二进制字节解析（Files & Graphics）

内存（RAM）是易失的，程序一关数据就没了。C 语言通过指针的理念，把磁盘上的文件也抽象成了一种指针类型——**`FILE *`**，让我们既可以保存人类可读的文本文件，也能逐字节剖开图片、可执行程序等任意二进制文件！

### 8.1 操作文本文件：`fopen`、`fprintf` 与 `fclose`

对照 CS50 Lecture 4 的 `phonebook.c` 案例，下面用纯标准 C 实现将姓名与电话号码追加写入 `phonebook.csv`：

```c
// phonebook.c：使用 FILE * 指针向 CSV 文件追加联系人记录
#include <stdio.h>
#include <string.h>

int main(void)
{
    // 1. 以追加模式 ("a" = append) 打开文件；若文件不存在会自动创建
    //    常用模式还有："r"(只读)、"w"(清空重写)、"rb"/"wb"(二进制读写)
    FILE *file = fopen("phonebook.csv", "a");
    if (file == NULL)
    {
        printf("Could not open phonebook.csv\n");
        return 1;
    }

    char name[64];
    char number[32];

    printf("Name  : ");
    if (fgets(name, sizeof(name), stdin) == NULL)
    {
        fclose(file);
        return 1;
    }
    name[strcspn(name, "\n")] = '\0';

    printf("Number: ");
    if (fgets(number, sizeof(number), stdin) == NULL)
    {
        fclose(file);
        return 1;
    }
    number[strcspn(number, "\n")] = '\0';

    // 2. fprintf 和 printf 用法几乎一样，只是第一个参数指定写入哪个文件指针
    fprintf(file, "%s,%s\n", name, number);

    // 3. 像 free 一样，打开的文件用完必须关闭，确保缓冲区数据刷入磁盘
    fclose(file);
    printf("Saved to phonebook.csv!\n");
    return 0;
}
```

### 8.2 图像与二进制文件魔数：`fread` 检测 JPEG 文件头

CS50 Lecture 4 的最后一章将**图形学（Graphics）**、**十六进制**与**文件 I/O**完美串联了起来：

- 无论是你手机拍的 `.jpg` 照片，还是电影画面里的每一帧，在磁盘上本质上都是一连串**二进制字节**（比如未压缩位图里每 3 个字节就是一个像素的 RGB 十六进制值，如 `FF 00 00` 代表红色像素）。
- 操作系统和看图软件怎么知道一个文件是不是 JPEG 图片？靠的绝不仅仅是 `.jpg` 后缀名，而是文件最开头的**文件签名 / 魔数（Magic Bytes）**！根据 JPEG 标准，所有标准 JPEG 文件的前三个字节固定是十六进制 **`0xFF 0xD8 0xFF`**（第四字节通常在 `0xE0`–`0xEF` 之间）。

使用 `<stdint.h>` 中的无符号单字节类型 **`uint8_t`**（正好 1 字节，取值 `0`–`255`，即 `0x00`–`0xFF`）配合 **`fread()`**，我们可以用不到 40 行 C 代码写出自己的二进制文件头探测器 `jpeg.c`：

```c
#include <stdint.h>
#include <stdio.h>

// jpeg.c：用 fread 逐字节读取任意文件前 3 个字节，判断是否为 JPEG 图像
int main(int argc, char *argv[])
{
    // 1. 检查命令行参数个数
    if (argc != 2)
    {
        printf("Usage: ./jpeg <filename>\n");
        return 1;
    }

    // 2. 使用二进制只读模式 "rb" 打开文件
    FILE *file = fopen(argv[1], "rb");
    if (file == NULL)
    {
        printf("Could not open %s\n", argv[1]);
        return 1;
    }

    // 3. 准备 3 字节无符号缓冲区，调用 fread(目标地址, 单元素字节数, 元素个数, 文件指针)
    uint8_t bytes[3];
    if (fread(bytes, sizeof(uint8_t), 3, file) < 3)
    {
        printf("File is smaller than 3 bytes.\n");
        fclose(file);
        return 1;
    }

    // 4. 以两位十六进制 (%02x) 打印读到的原始字节
    printf("First 3 bytes: 0x%02x 0x%02x 0x%02x\n", bytes[0], bytes[1], bytes[2]);

    // 5. 比对 JPEG 魔数：0xff 0xd8 0xff
    if (bytes[0] == 0xff && bytes[1] == 0xd8 && bytes[2] == 0xff)
    {
        printf("Maybe a JPEG image!\n");
    }
    else
    {
        printf("Not a JPEG.\n");
    }

    // 6. 关闭文件句柄
    fclose(file);
    return 0;
}
```

让我们在终端构造一个带 JPEG 文件头的测试样本，分别对它和源代码文件 `jpeg.c` 实测一下：

```bash
gcc -Wall -Wextra jpeg.c -o jpeg
printf '\xff\xd8\xff\xe0hello' > sample.jpg
./jpeg sample.jpg
./jpeg jpeg.c
```

实测终端输出：

```text
First 3 bytes: 0xff 0xd8 0xff
Maybe a JPEG image!
First 3 bytes: 0x23 0x69 0x6e
Not a JPEG.
```

仔细看第二组输出：`0x23 0x69 0x6e` 查一下 ASCII 表，正好对应 `#`（35）、`i`（105）、`n`（110）——也就是 `jpeg.c` 文件开头 `#include` 的前三个字符！同样地，配合 `fwrite(buffer, sizeof(uint8_t), 1, dst)`，你甚至可以用 C 写出按字节复制任意图片或可执行文件的 `cp` 程序——这正是 CS50 Problem Set 4 经典取证题 *Recover*（从损坏的存储卡镜像中恢复被删除的 JPEG 照片）的核心思想。

---

## 课后动手小练习

### 练习 1：纸笔推演——十六进制换算、指针步长与内存字节观察

假设在一台 **64 位 Linux（x86-64）** 机器上，有如下代码片段：

```c
int arr[4] = {10, 20, 30, 40};
char *msg = "FLAG";
```

已知运行时 `&arr[0]` 的地址是 `0x7fff00001000`，`msg` 的值是 `0x555555556004`。请不借助计算器，手工推演并回答下列问题：

1. 将十进制 `42` 和 `255` 转为带 `0x` 前缀的十六进制；将 `0x1F` 和 `0x20` 转为十进制。
2. 指针表达式 `arr + 2` 和 `&arr[3]` 对应的十六进制内存地址分别是多少？
3. 表达式 `*(msg + 3)` 和 `*(msg + 4)` 分别得到什么值（字符或整数）？
4. 思考加分题：`sizeof(arr)` 和 `sizeof(msg)` 在 64 位系统下分别是多少字节？为什么不一样？

<details>
<summary>点击查看参考答案与解析</summary>

1. **进制换算**：
   - 十进制 `42` = 2 × 16 + 10 = **`0x2A`**；十进制 `255` = 15 × 16 + 15 = **`0xFF`**。
   - 十六进制 `0x1F` = 1 × 16 + 15 = **`31`**；十六进制 `0x20` = 2 × 16 + 0 = **`32`**。

2. **指针步长推演**：
   - `arr` 的元素类型为 `int`（占 4 字节），所以每加 1 地址前进 `0x4` 字节。
   - `arr + 2` = `0x7fff00001000 + 2 * 4` = **`0x7fff00001008`**。
   - `&arr[3]` 等价于 `arr + 3` = `0x7fff00001000 + 3 * 4` = `0x7fff00001000 + 12` = **`0x7fff0000100c`**（注意十进制 12 在十六进制里是 `c`！）。

3. **字符串指针解引用**：
   - `"FLAG"` 在内存中依次存放 `'F'`(`+0`)、`'L'`(`+1`)、`'A'`(`+2`)、`'G'`(`+3`)、`'\0'`(`+4`)。
   - `*(msg + 3)` 是字符 **`'G'`**（ASCII 十进制 `71`，十六进制 `0x47`）。
   - `*(msg + 4)` 是空字符终止符 **`'\0'`**（整数值 **`0`**）。

4. **`sizeof` 差异解析**：
   - `sizeof(arr)` = **`16` 字节**（`arr` 是一个包含 4 个 `int` 的数组，在 `sizeof` 运算符中数组名**不会**退化为指针，因此是 `4 * 4 = 16` 字节）。
   - `sizeof(msg)` = **`8` 字节**（`msg` 是一个 `char *` 指针变量；在 64 位系统下，无论它指向的字符串多长，指针变量本身永远占 8 字节）。

</details>

### 练习 2：排错实战——找出 4 处内存 Bug 并用 AddressSanitizer 验收

下面这段程序本意是把 `"cs50"` 深拷贝到堆内存、校验两份字符串内容是否相同、将副本首字母改为大写后打印并清理资源，但它暗藏了 **4 处本课讲过的典型 Bug**。请全部找出来，写出修复后的完整代码，并用 `gcc -Wall -Wextra -g -fsanitize=address` 验证零警告、零报错运行。

```c
// buggy_copy.c（包含 4 处 Bug，请修复）
#include <ctype.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

int main(void)
{
    char origin[] = "cs50";
    char *copy = malloc(strlen(origin));
    strcpy(copy, origin);

    if (origin == copy)
    {
        printf("Same content!\n");
    }

    copy[0] = toupper(copy[0]);
    printf("origin: %s, copy: %s\n", origin, copy);
    return 0;
}
```

<details>
<summary>点击查看参考答案与解析</summary>

**4 处 Bug 清单**：
1. **堆缓冲区溢出（差一错误，Off-by-one）**：`malloc(strlen(origin))` 只申请了 4 字节，漏掉了结尾 `'\0'` 所需的第 5 字节；后续 `strcpy` 会越界写入 1 字节的 `'\0'`。必须改为 `malloc(strlen(origin) + 1)`。
2. **未检查 `NULL` 返回值**：没有判断 `if (copy == NULL)`，一旦内存分配失败会解引用空指针崩溃。
3. **错误使用 `==` 比较字符串**：`origin == copy` 比较的是栈地址与堆地址，永远为假；必须改用 `strcmp(origin, copy) == 0`。
4. **内存泄漏**：程序退出前忘记调用 `free(copy);`。

**修复后的完整代码（`fixed_copy.c`）**：

```c
// fixed_copy.c：修复全部 4 处内存与指针缺陷
#include <ctype.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

int main(void)
{
    char origin[] = "cs50";

    // 修复 1：为结尾的 NUL 终止符 '\0' 多分配 1 字节
    char *copy = malloc(strlen(origin) + 1);
    // 修复 2：检查 malloc 是否成功返回有效地址
    if (copy == NULL)
    {
        return 1;
    }

    strcpy(copy, origin);

    // 修复 3：使用 strcmp() 比较字符串内容
    if (strcmp(origin, copy) == 0)
    {
        printf("Same content! (origin=%p, copy=%p)\n", (void *)origin, (void *)copy);
    }

    copy[0] = (char)toupper((unsigned char)copy[0]);
    printf("origin: %s, copy: %s\n", origin, copy);

    // 修复 4：归还堆内存，防止内存泄漏
    free(copy);
    return 0;
}
```

**编译并用 ASan 验证**：

```bash
gcc -Wall -Wextra -g -fsanitize=address fixed_copy.c -o fixed_copy
./fixed_copy
```

实测输出（无任何 ASan / LeakSanitizer 报警）：

```text
Same content! (origin=0x7818c0a09020, copy=0x502000000010)
origin: cs50, copy: Cs50
```

</details>

### 练习 3：逆向热身——用纯 C 手写迷你十六进制查看器与 ELF/JPEG 探测器

在逆向工程里，拿到一个陌生二进制文件后的第一动作就是看它的十六进制头部（类似 `xxd` 与 `file` 命令）。请编写一个 C 程序 `hexdump.c`，实现以下功能：

1. 通过命令行参数 `argv[1]` 接收任意文件路径，以 `"rb"` 二进制只读模式打开。
2. 使用 `fread` 读取文件前 16 个字节到 `uint8_t buf[16]` 数组中（注意：文件可能不足 16 字节，需用 `fread` 返回的实际读取字节数控制循环）。
3. 第一行以大写两位十六进制（`%02X`）打印所有读到的字节；第二行打印对应的 ASCII 视图（可用 `<ctype.h>` 中的 `isprint(buf[i])` 判断是否为可打印字符，不可打印字符用点号 `.` 代替）。
4. 根据魔数自动识别并输出文件类型：
   - 前 4 字节为 `0x7F 0x45 0x4C 0x46` → `Linux ELF Executable`
   - 前 3 字节为 `0xFF 0xD8 0xFF` → `JPEG Image`
   - 其他 → `Other / Unknown`

试着用你亲手写的 C 工具去扫描系统里的 `/bin/ls`！

<details>
<summary>点击查看参考答案与解析</summary>

```c
// hexdump.c：迷你十六进制头部查看器与 ELF/JPEG 魔数识别器
#include <ctype.h>
#include <stdint.h>
#include <stdio.h>

int main(int argc, char *argv[])
{
    if (argc != 2)
    {
        printf("Usage: ./hexdump <filepath>\n");
        return 1;
    }

    // 二进制只读模式打开目标文件
    FILE *fp = fopen(argv[1], "rb");
    if (fp == NULL)
    {
        printf("Error: Cannot open %s\n", argv[1]);
        return 1;
    }

    // 读取最多 16 字节，返回值 n 表示实际成功读取的字节数
    uint8_t buf[16];
    size_t n = fread(buf, sizeof(uint8_t), 16, fp);
    fclose(fp);

    // 打印 Hex 行
    printf("Offset 0x0000 (%zu bytes):\nHex  : ", n);
    for (size_t i = 0; i < n; i++)
    {
        printf("%02X ", buf[i]);
    }

    // 打印 ASCII 可视化行（不可打印控制字符统一显示为 '.'）
    printf("\nASCII: ");
    for (size_t i = 0; i < n; i++)
    {
        printf("%c", isprint(buf[i]) ? buf[i] : '.');
    }
    printf("\n");

    // 按魔数识别常见二进制文件格式（注意先判断 n 足够长，防止读取未初始化元素！）
    if (n >= 4 && buf[0] == 0x7f && buf[1] == 0x45 && buf[2] == 0x4c && buf[3] == 0x46)
    {
        printf("Type : Linux ELF Executable\n");
    }
    else if (n >= 3 && buf[0] == 0xff && buf[1] == 0xd8 && buf[2] == 0xff)
    {
        printf("Type : JPEG Image\n");
    }
    else
    {
        printf("Type : Other / Unknown\n");
    }

    return 0;
}
```

**编译并在 Linux 上实测 `/bin/ls`**：

```bash
gcc -Wall -Wextra hexdump.c -o hexdump
./hexdump /bin/ls
```

**实测输出**：

```text
Offset 0x0000 (16 bytes):
Hex  : 7F 45 4C 46 02 01 01 00 00 00 00 00 00 00 00 00 
ASCII: .ELF............
Type : Linux ELF Executable
```

**要点解析**：
- 注意我们在比对魔数前先写了 `n >= 4` 和 `n >= 3`。如果目标文件是空的或只有 2 字节，直接访问 `buf[3]` 就会读到栈上未初始化的**垃圾值**——这正是把本课的防御性内存思维落到了实处！
- 至此，你已经走完了 Harvard CS50x 最核心的 4 讲，从二进制 `0` 和 `1` 一路穿透到了指针、堆、栈与 ELF 二进制文件头！接下来进入 Linux 命令行实操（0.3 课程）与后续汇编、逆向阶段时，今天建立的内存世界观将成为你最坚固的地基。

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[编译四阶段、调试、数组、字符串与命令行参数](./03-lecture-2-arrays-and-compiling.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一站：[主线推荐下一站](../03-linux-luminarium/01-video-linux-luminarium-1-the-command-line.md)

> [!TIP]
> **🧭 恭喜通关 0.2 计算机底层通识（CS50x 核心 4 讲）！**
>
> - **主线推荐下一站**：[进入 **0.3 Linux 命令行实操（Linux Luminarium）**，练熟终端与权限操作](../03-linux-luminarium/01-video-linux-luminarium-1-the-command-line.md)

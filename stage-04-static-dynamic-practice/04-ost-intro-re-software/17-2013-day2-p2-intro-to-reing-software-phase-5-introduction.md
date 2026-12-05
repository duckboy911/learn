# Bomb Lab 第五关前导：字符数组、位掩码查表与内存寻址模式（2013 Day2 P2: Intro to REing Software - Phase 5 Introduction）

> 📍 **当前位置**：[首页](../../README.md) › [🧭 通关向导](../../LEARNING-PATH.md) › [阶段 4](../README.md) › [4.4 经典软件逆向方法论（OST 2013）](./README.md) › 第 17 / 24 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [阶段 4：系统化静态/动态分析 + Windows PE/x64dbg 过渡 + 刷题通关](../README.md) |
> | **所属课程** | [4.4 OST — Intro Reverse Engineering Software](./README.md)（第 17 / 24 课） |
> | **原视频 / 课程直达链接** | [2013 Day2 P2: Intro to REing Software - Phase 5 Introduction（YouTube 原视频，11:21）](https://www.youtube.com/watch?v=ob6ZC64JIE4&list=PLUFkSN0XLZ-nXcDG89jS9iqKBnNHmz7Qw&index=17) ｜ [OST 课程播放列表](http://bit.ly/1bkY6T4) |
> | **时长 / 章节范围** | 11:21（Day 2 第 2 部分：Bomb Lab Phase 5 背景导入、位掩码与只读查找表寻址特征） |
> | **前置知识** | Intel x86/x86-64 基础汇编与栈帧结构、ASCII 编码、第 14 课动态调试基础与第 16 课《Day 1 Review 2》 |
> | **资料溯源与严谨度标注** | 基于本集原视频元数据与对应核心逆向技术原理编写，原样本逐帧细节与偏移请对照原视频；文中实操代码为本地自编译的等价教学示例 `lut_idiom_demo.c`，其 32 位 x86（`gcc -m32 -c`）与 64 位 x86-64 反汇编及 `.rodata` 十六进制转储均在 Ubuntu 24.04（GCC 13.3 + GNU Binutils `objdump`）环境下实测验证 |

> [!NOTE]
> **经典 32 位与现代 64 位对照提示**：OpenSecurityTraining 2013 原课基于 **32 位 x86**（`EAX/ESP/EBP`、`cdecl`/`stdcall`、绝对地址访问 `.rodata`/`.rdata`）与经典 IDA Pro 界面引导 Phase 5 逆向思路。本教材在忠实还原原课数据逆向方法论的同时，补充现代 **64 位 x86-64（RIP 相对寻址、System V AMD64）** 与 **Ghidra / GDB** 对照视角，帮助你在进入下一课《Phase 5 Walkthrough》前彻底打通“数据查表类”关卡的思维脉络。

## 本节学习目标

学完本课后，你将能够：

1. 清晰分辨 **Bomb Lab Phase 5** 与前四关在逆向重心上的跃迁——从纯粹的**控制流识别**（循环、`switch`、递归）转向**数据流变换与查表映射**（字节提取、低位掩码、常量数组索引与栈缓冲拼接）。
2. 在 32 位 x86 与 64 位 x86-64 反汇编中，一眼识破 Phase 5 的**四大核心汇编指纹**：单字节零扩展加载（`movzx`）、低 4 位掩码（`and reg, 0xf`）、SIB 变址寻址（`[base + index*scale + disp]`）以及 `.rodata`/`.rdata` 只读常量表引用。
3. 掌握 Bomb Lab Phase 5 的**两大经典数据原型**（6 字符低 4 位查表映射型与 16 元整数数组指针跳跃累加型），理解“多对一映射（Many-to-One）”为何让第五关拥有成千上万个合法通行口令。
4. 熟练运用**“Phase 5 五步勘察法”**，在静态反汇编与动态调试器（IDA Pro / Ghidra / GDB / x64dbg）之间无缝切换，为独立拆解第五关并在下一课对照复盘做好充分准备。

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **Lookup Table (LUT)** | 查找表 / 映射表 | 预先存放在 `.rodata`/`.rdata` 中的静态常量数组，运行时用输入值作为下标直接换取结果 |
| **Bitmasking** | 位掩码操作 | 借助按位与指令（如 `and eax, 0xf`）屏蔽高位比特、仅保留指定低位比特的经典位运算技巧 |
| **Low Nibble** | 低半字节（低 4 位） | 一个字节（8 位）中的最低 4 个比特（bit 0–3），取值范围恒为 `0x0` 到 `0xf`（0–15） |
| **SIB Addressing** | 比例-变址-基址寻址 | x86/x86-64 强大的内存寻址模式 `[base + index*scale + disp]`，其中 `scale` 可取 `1/2/4/8` |
| **Zero Extension (`movzx`)** | 零扩展传送 | 将 8 位或 16 位无符号数据读取到 32/64 位寄存器并把高位全部填 0，避免负数符号污染数组下标 |
| **Sign Extension (`movsx` / `movsxd`)** | 符号扩展传送 | 按最高有效位（符号位）向高位填充 0 或 1；若直接拿有符号字符做数组下标而未做掩码保护，极易越界 |
| **`.rodata` / `.rdata` Section** | 只读数据节 | ELF 的 `.rodata` 与 Windows PE 的 `.rdata`，用于存放字符串字面量、跳转表与静态查表数组 |
| **Local Stack Buffer** | 本地栈缓冲区 | 在函数栈帧内开辟的临时字符数组（如 `char out[8]`），用于逐字节组装变换后的字符串 |
| **Null Terminator (`'\0'`)** | 空字符终结符 | C 语言字符串的结束标志（字节 `0x00`）；逐字节构造完输出串后必须显式补写，否则比对函数会越界读取 |
| **Many-to-One Mapping** | 多对一映射 | 多个不同输入字节因共享相同低 4 位而映射到同一查表字符（如 `'a'`/`'q'`/`'1'` 低 4 位皆为 `0x1`） |
| **Scaled-Index Addressing** | 比例变址寻址 | 当数组元素大于 1 字节时（如 4 字节 `int`），CPU 在单条指令中自动乘以比例因子（`[base + reg*4]`） |
| **Substitution Cipher** | 单表替换密码 | 按固定字符映射表将明文逐字符替换为密文的经典变换思想，Phase 5 本质上就是它的极简汇编版 |

## 一、从“控制流谜题”迈向“数据变换谜题”：Phase 5 的逆向定位

完成 Day 1 的复习之后，OST 课程正式进入 Day 2 的进阶攻坚。如果把整个 Bomb Lab 六大关卡看作一套循序渐进的编译器逆向训练体系，你会发现 **Phase 5 是一道极其关键的分水岭**：

- **Phase 1–4 的主旋律是“控制流（Control Flow）”**：`phase_1` 训练基础函数调用与字符串比较，`phase_2` 训练 `for` 循环与整型数组遍历，`phase_3` 训练 `switch-case` 跳转表分发，`phase_4` 训练递归栈帧与递推抽象。在这些关卡里，输入数据大多直接参与算术运算或条件分支判断。
- **Phase 5 的主旋律转向“数据流与静态表映射（Data Transformation & Table Lookup）”**：代码本身的控制流反而非常朴素（往往只是一个固定执行 6 次或若干次的简单循环），真正的秘密隐藏在**数据如何被拆分（位掩码）、如何作为地址偏移去索引只读数据节中的常量表、以及如何在栈上重新拼装成待比对结果**。

下面这张流程图概括了经典 Phase 5 程序的标准数据管道，以及逆向工程师拆解它时的“逆向推演方向”：

```mermaid
flowchart TD
    A["输入字符串 input"] --> B["前置长度校验 string_length 等于 6"]
    B -->|"不等于 6"| BOOM["跳转至 explode_bomb 失败退出"]
    B -->|"等于 6"| C["循环遍历 i 从 0 到 5"]
    C --> D["读取单字节 input[i] 并做零扩展 movzx"]
    D --> E["位掩码截取低 4 位: idx = byte & 0x0f"]
    E --> F["查只读常量表: mapped[i] = LUT[idx]"]
    F -->|"i 小于 6 继续循环"| C
    F -->|"循环结束"| G["在栈缓冲区末尾写入终结符 0x00"]
    G --> H["调用 strings_not_equal 比对目标常量串"]
    H -->|"不相等"| BOOM
    H -->|"相等"| OK["Phase 5 校验通过"]
```

请特别留意图中最核心的逆向思维转换：**不要正向乱试输入，而要逆着管道往回走！**
只要你在静态反汇编中找到了**目标常量串**（例如 6 字符的目标单词）和 **16 字节查找表（LUT）**，就能立刻反查出每个位置所需的 4 位索引 `0x0`–`0xf`，再把任何低 4 位匹配的可见 ASCII 字符拼起来即可瞬间破关。

> [!TIP]
> **逆向视角衔接**：Phase 5 所训练的“位掩码 + 静态查找表”模式，在真实世界软件与恶意代码分析中出现频率极高！例如：标准与魔改 **Base64 编码表**（`& 0x3f` 索引 64 字节表）、**十六进制转 ASCII 查表**（`& 0x0f` 与 `>> 4` 索引 `"0123456789abcdef"`）、**CRC32 校验表**（256 项 `uint32_t` 查表）、**AES 加密 S-Box 字节代换**，以及恶意样本中常见的**自定义单表字符串混淆**。学会识别 Phase 5 的汇编形态，相当于拿到了识别绝大多数编码/混淆例程的通用雷达。

## 二、读懂字节级数组与查表核心汇编指纹（32 位 x86 vs. 64 位 x86-64 实测）

为了让你在打开 IDA Pro 或 Ghidra 的前 10 秒内就精准锁定 Phase 5 的关键指令，我们先构造一个极简、完全透明的本地等价教学文件 `lut_idiom_demo.c`，同时演示**单字节字符查表（`scale = 1`）**和**四字节整型数组查表（`scale = 4`）**，并用同一台机器编译出 **32 位 x86** 与 **64 位 x86-64** 两份目标文件进行逐行对照。

### 1. 本地等价教学源码（`lut_idiom_demo.c`）

```c
/* lut_idiom_demo.c: 演示字节提取、低 4 位掩码与 16 字节查表的最小教学示例 */

static const char LUT_TABLE[16] = "qwbhcpnriatfmeok";

/* 将输入字符的低 4 位映射为查表结果（对应 Phase 5 循环核心单步） */
char map_low_nibble(const char *buf, int idx) {
    unsigned char ch = (unsigned char)buf[idx]; /* 读取 1 字节字符 */
    unsigned int slot = ch & 0x0f;              /* 截取低 4 位作为 0..15 索引 */
    return LUT_TABLE[slot];                     /* 查表取出映射字符 */
}

/* 对比原型 B：4 字节 int 数组的比例变址跳跃（构成 0->...->15 的 16 元单环） */
static const int HOP_ARRAY[16] = {
    2, 10, 6, 1, 12, 13, 9, 3, 4, 7, 14, 5, 11, 15, 8, 0
};

int hop_once(int idx) {
    return HOP_ARRAY[idx & 0x0f];               /* 观察 [base + reg*4] 寻址 */
}
```

### 2. 双架构编译与反汇编命令

在 Linux x86-64 终端执行以下命令（使用 `-c` 仅生成可重定位目标文件，即使系统未安装 32 位完整 libc 运行库也能实测 `-m32` 汇编生成；加上 `objdump -dr` 可同时查看 `.rodata` 重定位符号）：

```bash
# 编译 32 位经典 x86 目标文件（保留栈帧指针、关闭 PIC，贴近 OST 2013 原课风格）
gcc -m32 -O1 -fno-pic -fno-stack-protector -fno-omit-frame-pointer -c lut_idiom_demo.c -o lut_idiom_32.o

# 编译 64 位现代 x86-64 目标文件（默认开启 PIE 风格的 RIP 相对寻址）
gcc -O1 -fno-stack-protector -fno-omit-frame-pointer -c lut_idiom_demo.c -o lut_idiom_64.o

# 提取 Intel 语法反汇编、重定位记录以及 .rodata 只读节原始字节
objdump -dr -M intel lut_idiom_32.o
objdump -dr -M intel lut_idiom_64.o
objdump -s -j .rodata lut_idiom_32.o
```

### 3. 实测 32 位 x86 反汇编与 `.rodata` 逐行拆解

```asm
00000000 <map_low_nibble>:
   0: 55                    push   ebp                      ; 保存旧帧指针
   1: 89 e5                 mov    ebp,esp                  ; 建立当前 32 位栈帧
   3: 8b 55 08              mov    edx,DWORD PTR [ebp+0x8]  ; 读取第 1 参数 buf (cdecl 栈传参)
   6: 8b 45 0c              mov    eax,DWORD PTR [ebp+0xc]  ; 读取第 2 参数 idx
   9: 0f b6 04 02           movzx  eax,BYTE PTR [edx+eax*1] ; [指纹1] 取 buf[idx] 单字节并零扩展到 eax
   d: 83 e0 0f              and    eax,0xf                  ; [指纹2] 仅保留低 4 位，范围强制锁定 0..15
  10: 0f b6 80 40 00 00 00  movzx  eax,BYTE PTR [eax+0x40]  ; [指纹3] 查表: .rodata+0x40 即 LUT_TABLE 首址
                            13: R_386_32 .rodata            ; 重定位项：链接后替换为 LUT_TABLE 绝对虚拟地址
  17: 5d                    pop    ebp                      ; 恢复旧帧指针
  18: c3                    ret                             ; 结果经 EAX (AL) 返回

00000019 <hop_once>:
  19: 55                    push   ebp
  1a: 89 e5                 mov    ebp,esp
  1c: 8b 45 08              mov    eax,DWORD PTR [ebp+0x8]  ; 读取第 1 参数 idx
  1f: 83 e0 0f              and    eax,0xf                  ; 低 4 位掩码，确保下标不越界
  22: 8b 04 85 00 00 00 00  mov    eax,DWORD PTR [eax*4+0x0]; [指纹4] 比例因子 *4！说明是 4 字节 int 数组
                            25: R_386_32 .rodata            ; 重定位项：指向 .rodata+0x0 的 HOP_ARRAY
  29: 5d                    pop    ebp
  2a: c3                    ret
```

再对照 `.rodata` 节区的实测十六进制转储，你可以亲眼看到两张静态表如何紧挨着躺在只读数据区里：

```text
Contents of section .rodata:
 0000 02000000 0a000000 06000000 01000000  ................   <-- HOP_ARRAY[0..3]: 2, 10, 6, 1 (小端序 4 字节 int)
 0010 0c000000 0d000000 09000000 03000000  ................   <-- HOP_ARRAY[4..7]: 12, 13, 9, 3
 0020 04000000 07000000 0e000000 05000000  ................   <-- HOP_ARRAY[8..11]: 4, 7, 14, 5
 0030 0b000000 0f000000 08000000 00000000  ................   <-- HOP_ARRAY[12..15]: 11, 15, 8, 0
 0040 71776268 63706e72 69617466 6d656f6b  qwbhcpnriatfmeok   <-- LUT_TABLE[0..15]: 16 字节纯字符表（无末尾 '\0'）
```

### 4. 现代 64 位 x86-64 对照实测

```asm
0000000000000000 <map_low_nibble>:
   0: f3 0f 1e fa           endbr64                         ; Intel CET 间接跳转着陆点标记
   4: 48 63 f6              movsxd rsi,esi                  ; 将 32 位有符号 idx 符号扩展为 64 位偏移
   7: 0f b6 04 37           movzx  eax,BYTE PTR [rdi+rsi*1] ; RDI=buf, RSI=idx，单字节零扩展读取
   b: 83 e0 0f              and    eax,0xf                  ; 低 4 位掩码（同时自动将 RAX 高 32 位清零）
   e: 48 8d 15 00 00 00 00  lea    rdx,[rip+0x0]            ; 64 位 PIE：通过 RIP 相对寻址计算 LUT_TABLE 基址
                            11: R_X86_64_PC32 .rodata+0x3c  ; 链接后解析为 .rodata+0x40（0x3c 补偿 4 字节位移）
  15: 0f b6 04 02           movzx  eax,BYTE PTR [rdx+rax*1] ; 基址 RDX + 索引 RAX*1 查表
  19: c3                    ret                             ; 叶子函数在 -O1 下省略栈帧建立

000000000000001a <hop_once>:
  1a: f3 0f 1e fa           endbr64
  1e: 83 e7 0f              and    edi,0xf                  ; RDI 携带第 1 参数 idx，按位与 0xf
  21: 48 8d 05 00 00 00 00  lea    rax,[rip+0x0]            ; RIP 相对寻址拿到 HOP_ARRAY 首址
                            24: R_X86_64_PC32 .rodata-0x4
  28: 8b 04 b8              mov    eax,DWORD PTR [rax+rdi*4]; 同样是 *4 比例变址读取 4 字节整型
  2b: c3                    ret
```

把 32 位与 64 位摆在一起，规律一目了然：
- **相同点**：核心逻辑 `movzx` → `and reg, 0xf` → `[base + index*scale]` 跨架构几乎一字不差！并且只要看到内存操作数里的 `*1` 与 `BYTE PTR`，就知道是 **`char`/`uint8_t` 字节表**；只要看到 `*4` 与 `DWORD PTR`，就知道是 **`int`/`uint32_t` 整型表**（`*8` 与 `QWORD PTR` 则是 64 位指针或 `uint64_t` 表）。
- **差异点**：32 位非 PIC 程序可以直接把 `.rodata` 的 32 位绝对地址硬编码进 `[eax + 0x0804xxxx]` 里一步查表；而现代 64 位 PIE 程序无法把 64 位绝对地址直接塞进位移字段，因此会先用一条 **`lea rdx, [rip + offset]`** 算出表的基址，再用 `[rdx + rax*1]` 完成查表。

### 5. 图解低 4 位掩码与“多对一映射（Many-to-One）”本质

为什么 `and eax, 0xf` 会让 Phase 5 的合法输入远不止一个？看下面这张 ASCII 比特位拆解图就彻底通透了：

```text
任意输入字符 ch 的 8 位二进制表示:
  bit7 bit6 bit5 bit4 | bit3 bit2 bit1 bit0
  [    高 4 位 (丢弃)   ] [   低 4 位 (保留)   ]

以目标索引 slot = 0x1 (二进制 0001) 为例，查表 LUT_TABLE[1] == 'w':
  字符 '1'  = 0x31 = 0011_0001  ──┐
  字符 'A'  = 0x41 = 0100_0001  ──┼──▶  & 0x0f (0000_1111)  ──▶  0x01  ──▶  LUT_TABLE[1] = 'w'
  字符 'Q'  = 0x51 = 0101_0001  ──┤
  字符 'a'  = 0x61 = 0110_0001  ──┤
  字符 'q'  = 0x71 = 0111_0001  ──┘

结论：高位字节可以是 0x2_, 0x3_, 0x4_, 0x5_, 0x6_, 0x7_ 中的任意可打印区间！
每 1 个目标字符至少对应 5~6 个不同的可打印 ASCII 输入字符！
```

这意味着，在 6 字符的 Phase 5 关卡里，如果某张查找表的 16 个字符互不重复，仅可打印 ASCII 合法解的数量往往就达到 $5^6 \sim 6^6$（约 **15,000 至 46,656 个**）！所以在同学之间看到截然不同的通关字符串都能拆弹成功，丝毫不必惊讶——它们在低 4 位上是完全等价的。

## 三、认清 Bomb Lab Phase 5 的两大经典数据原型

在 CMU CS:APP 原始 Bomb Lab 及其衍生教学版本（包含 OST 课程体系）中，**Phase 5** 主要演化出两大经典原型。虽然它们的外观不同，但底层都紧扣**“位掩码 `& 0x0f` + 16 元素只读数组查表”**这一核心考纲：

| 对比维度 | 原型 A：字符低 4 位查表映射型（OST 经典主线） | 原型 B：整型数组链式跳跃累加型（常见衍生变体） |
| :--- | :--- | :--- |
| **输入格式** | 长度为 6 的单字符串（`string_length(input) == 6`） | 两个十进制整数（`sscanf(input, "%d %d", &a, &b) == 2`） |
| **只读表结构** | `const char lut[16]`（16 字节，元素占 1 字节） | `const int arr[16]`（64 字节，元素占 4 字节） |
| **关键寻址特征** | `movzx edx, BYTE PTR [base + reg*1]` | `mov eax, DWORD PTR [base + eax*4]` |
| **循环更新逻辑** | 逐字符查表写入栈缓冲：`out[i] = lut[in[i] & 0xf]` | 用当前值做下次下标：`idx = arr[idx]; sum += idx; cnt++` |
| **终态通关条件** | `strings_not_equal(out, target) == 0` | 跳到哨兵值（如 `idx == 15`）且步数 `cnt` 与累加和 `sum == b` 同时达标 |
| **逆向求解策略** | 从目标串逐字符反查表索引，挑选满足低 4 位的 ASCII 字符 | 从终点哨兵 `15` 沿数组反向倒推指定步数，算出起点 `a` 与路径和 `b` |

例如，针对上节 `lut_idiom_demo.c` 中的原型 B 数组 `HOP_ARRAY = {2, 10, 6, 1, 12, 13, 9, 3, 4, 7, 14, 5, 11, 15, 8, 0}`，如果我们从终点 `15` 往前倒推 15 步，就会得到一条覆盖全部 16 个槽位的唯一路径：

```text
0 -> 2 -> 6 -> 9 -> 7 -> 3 -> 1 -> 10 -> 14 -> 8 -> 4 -> 12 -> 11 -> 5 -> 13 -> 15
共经历 15 步跳跃，路径累加和 = 2+6+9+7+3+1+10+14+8+4+12+11+5+13+15 = 120
```

这种“把数组元素的值当作下一个元素的下标（`idx = arr[idx]`）”的写法，本质上是用连续数组模拟了一条**隐式单向链表**——也恰恰为紧随其后的 **Phase 6（显式结构体链表与指针重排）** 埋下了绝佳的伏笔！

> [!WARNING]
> **常见坑点与安全防御避坑指南**：
> 1. **警惕“符号扩展”与“越界查表（OOB Read）”**：在 C 语言中，`char` 在 x86 Linux/Windows 上默认是**有符号类型**（`-128` 到 `127`）。如果某段待审计代码把 `char` 直接经 `movsx` 符号扩展成 `int` 去查 16 字节或 256 字节表，却**忘记**加 `and reg, 0xf` 或强制转换为 `unsigned char`，一旦输入包含最高位为 1 的字节（`0x80`–`0xff`），下标就会变成负数，引发严重的**数组越界读（Out-of-Bounds Read）**甚至信息泄露。你在逆向审计真实软件时，看到 `movsx` 紧跟数组寻址却缺少掩码或无符号上界检查，就是极高价值的漏洞线索！
> 2. **千万不要把 16 字节查表误当作普通 `\0` 结尾字符串**：在 `.rodata` 中，16 字节常量表后面可能紧挨着别的只读常量，中间未必立刻跟着 `0x00` 字节。在 GDB 中查看查找表时，务必使用定长格式 **`x/16cb <addr>`**（查看 16 个字符）或 **`x/16xb <addr>`**（查看 16 个十六进制字节），而不要无脑用 `x/s`，以免多读出后面其他字符串而导致下标错位！
> 3. **切忌暴力穷举**：哪怕只考虑可打印字符，盲目暴力尝试 $95^6 \approx 7.35 \times 10^{11}$ 次组合也是荒谬的；而利用静态提取出的查找表逆向映射，只需不到 1 毫秒即可求得全部解。

## 四、Phase 5 自主拆解“五步勘察法”（进入 Walkthrough 前的预热清单）

OST 原课将 Phase 5 拆成“Introduction（11 分钟）”和“Walkthrough（22 分钟）”两集，正是希望学员在听完前导概念后，先自己动手打开反汇编器与调试器试着独立拆解第五关。下面这份**五步勘察清单**可以直接当作你的桌面操作卡片：

1. **第一步：先判入口守卫（确认原型与输入格式）**
   - 检查 `phase_5` 开头是调用了 `string_length` 后 `cmp eax, 6`（锁定**原型 A**），还是调用了 `sscanf(..., "%d %d", ...)`（锁定**原型 B**）。
2. **第二步：在循环体内定位 `and reg, 0xf` 锚点**
   - 直接在控制流图（CFG）中寻找唯一的回边循环基本块，找到 `and ..., 0xf` 指令，确认被掩码的寄存器来自哪里（输入字节还是第一个整数），以及掩码后送入了哪条内存读取指令。
3. **第三步：追踪只读数据交叉引用（Xref），提取 16 元常量表**
   - 在 **IDA Pro** 中双击表地址跳转至 `.rodata`/`.rdata`，选中首字节后按快捷键 `*`（Array）将其格式化为 16 个 `char` 或 16 个 `dword` 数组；
   - 在 **Ghidra** 中右键表地址选择 `Data -> Create Array...`，输入元素个数 `16`，立刻就能让反编译窗口把凌乱的字节引用还原为清晰的 `DAT_xxxx[idx]`；
   - 在 **GDB** 中直接运行 `x/16cb <addr>`（原型 A）或 `x/16dw <addr>`（原型 B）；在 **WinDbg** 中则使用 `db <addr> L10` 或 `dd <addr> L10`。
4. **第四步：锁定循环后置比对条件（提取目标值）**
   - 对于原型 A：先看循环结束后是否有一条 `mov BYTE PTR [ebp-xx], 0`（补写字符串结束符 `'\0'`），再看传给 `strings_not_equal` 的另一个常量字符串参数（即目标单词）。
   - 对于原型 B：确认循环终止条件（`cmp reg, 0xf`）、步数比对常量与累加和比对对象。
5. **第五步：逆推候选口令并先挂断点验证**
   - 用纸笔或几行 Python 写出反向索引，把候选答案追加到你的 `answers.txt` 答案文件第 5 行；启动调试器时**永远先对 `explode_bomb` 下断点**，再把断点下在 `strings_not_equal` 入口，亲眼确认两个待比对字符串完全一致后放行通关！

> [!TIP]
> **逆向视角衔接**：在 IDA Pro 或 Ghidra 中养成**“先建数组、再重命名”**的好习惯（例如把栈缓冲重命名为 `mapped_buf`、把常量表定义为 `char lut_16[16]` 并重命名为 `lut_table`），不仅能让你在 5 秒内看懂 Phase 5，更是在分析大型商业固件或恶意载荷时对抗认知过载的核心工程习惯。

## 课后动手小练习

### 练习 1：快速识别寻址模式与数据类型

假设你在 32 位 x86 反汇编窗口中看到下面三条连续指令，请回答：
1. 常量表 `0x0804a120` 中每个元素占多少字节？它更可能是 `char[]` 还是 `int[]`？
2. 执行完第 2 条指令后，`ecx` 的可能取值范围是多少？
3. 如果将指令 3 改为 `mov eax, DWORD PTR [ecx*4 + 0x0804a120]`，数据类型又变成了什么？

```asm
movzx ecx, BYTE PTR [esi + edx]
and   ecx, 0xf
movzx eax, BYTE PTR [ecx + 0x0804a120]
```

<details><summary>点击查看参考答案与解析</summary>

1. **元素大小与类型**：第 3 条指令使用了 `BYTE PTR` 与 `movzx` 且没有乘以比例因子（隐含 `scale = 1`），因此 `0x0804a120` 处的每个元素占 **1 字节**，属于 **`char`（或 `unsigned char`）字节查找表**。
2. **`ecx` 的取值范围**：第 2 条 `and ecx, 0xf` 屏蔽了高 28 位，仅保留最低 4 位，因此 `ecx` 的取值严格落在 **`0` 到 `15`（`0x0`–`0xf`）** 之间，共 16 种可能，从指令层面保证查表不会越界。
3. **改为 `DWORD PTR [ecx*4 + ...]` 后**：`DWORD PTR` 表示一次读取 **4 字节**，比例因子 `*4` 说明每次索引递增都会前进 4 字节，对应 C 语言中的 **32 位整型数组（`int[]` 或 `uint32_t[]`）**（或 32 位程序中的指针数组）。

</details>

### 练习 2：手算低 4 位“多对一映射”

已知某 16 字节查找表为 `LUT = "qwbhcpnriatfmeok"`（下标 `0` 到 `15` 依次对应 `'q'` 到 `'k'`）。现在希望单字符映射结果为 `'e'`：
1. `'e'` 在 `LUT` 中的下标是多少（请写出十进制与十六进制）？
2. 请写出 **3 个不同类别**的可打印 ASCII 字符（例如 1 个小写字母、1 个大写字母、1 个标点符号），使得它们执行 `LUT[ch & 0x0f]` 后都精确得到 `'e'`。

<details><summary>点击查看参考答案与解析</summary>

1. **查找下标**：逐个数 `LUT = "qwbhcpnriatfmeok"`：
   - `0:q, 1:w, 2:b, 3:h, 4:c, 5:p, 6:n, 7:r, 8:i, 9:a, 10:t, 11:f, 12:m, 13:e, 14:o, 15:k`。
   - `'e'` 位于下标 **13（即十六进制 `0xd`）**。
2. **寻找低 4 位为 `0xd` 的 ASCII 字符**（十六进制末位为 `d`）：
   - **小写字母**：`'m'` 的 ASCII 码为 `0x6d`（`0x6d & 0x0f == 0xd`）；
   - **大写字母**：`'M'` 的 ASCII 码为 `0x4d`（`0x4d & 0x0f == 0xd`）；
   - **标点符号**：`'-'`（`0x2d`）、`'='`（`0x3d`）、`']'`（`0x5d`）、`'}'`（`0x7d`）的低 4 位全都是 `0xd`！
   - 可见任意上述字符输入后，经 `and reg, 0xf` 都会命中 `LUT[13] == 'e'`。

</details>

### 练习 3：从防御视角审视查表代码漏洞

下面是一段简化后的文本分类函数，试图根据输入字符查表返回类别编号。请从**逆向与软件安全审计视角**指出它在 x86 平台（默认有符号 `char`）上存在什么隐患，并给出修复代码：

```c
static const int CLASS_TABLE[16] = {
    1, 1, 2, 2, 3, 3, 4, 4, 5, 5, 6, 6, 7, 7, 8, 8
};

int classify_char(char c) {
    /* 隐患：既未强制无符号，也未做低位掩码或边界校验 */
    return CLASS_TABLE[c];
}
```

<details><summary>点击查看参考答案与解析</summary>

- **隐患分析**：
  1. **正方向越界读（OOB Read）**：普通可见 ASCII 字符（如 `'A' = 65`）远大于数组长度 `16`，直接 `CLASS_TABLE[c]` 会读取 `.rodata` 后续无关内存甚至触发段错误（Segfault）。
  2. **负方向越界读（Signed Char Underflow）**：当输入非 ASCII 字节（如 `0x80`–`0xff`）时，在有符号 `char` 平台会被编译器通过 `movsx` 符号扩展为 `-128` 到 `-1`，导致 CPU 访问 `CLASS_TABLE` 首地址**之前**的低地址内存！
- **安全修复方式**（二选一，取决于业务意图）：
  - 若业务语义本就是按低 4 位分桶（类似 Phase 5），应显式转为 `unsigned char` 并使用位掩码硬截断：

```c
int classify_char_safe(char c) {
    unsigned int idx = (unsigned char)c & 0x0fu; /* 严格限制在 0..15 */
    return CLASS_TABLE[idx];
}
```

  - 若业务只允许合法索引 `0..15`，则应进行无符号上界检查并拒绝越界输入：

```c
int classify_index_safe(unsigned int idx) {
    if (idx >= 16u) {
        return -1; /* 显式错误码，杜绝越界访问 */
    }
    return CLASS_TABLE[idx];
}
```

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[Day 2 晨间热身与进阶复盘：编译器产物陷阱、优化汇编冷读与数据结构过渡](./16-2013-day2-p1-intro-to-reing-software-day-1-review-2.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[Bomb Lab 第五关完整复盘：查表加密逆推、栈缓冲区剖析与动静联合验证](./18-2013-day2-p3-intro-to-reing-software-phase-5-walkthrough.md)

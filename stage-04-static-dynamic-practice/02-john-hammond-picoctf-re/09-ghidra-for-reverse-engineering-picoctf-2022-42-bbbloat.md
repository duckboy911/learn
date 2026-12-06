# 使用 Ghidra 逆向分析冗余混淆二进制（GHIDRA for Reverse Engineering - PicoCTF 2022 #42 'bbbloat'）

> 📍 **当前位置**：[首页](../../README.md) › [🧭 通关向导](../../LEARNING-PATH.md) › [阶段 4](../README.md) › [4.2 CTF 逆向实战入门（PicoCTF RE）](./README.md) › 第 9 / 10 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [阶段 4：系统化静态/动态分析 + Windows PE/x64dbg 过渡 + 刷题通关](../README.md) |
> | **所属课程** | [4.2 John Hammond — PicoCTF 2022 Reverse Engineering](./README.md)（第 9 / 10 课） |
> | **原视频直达** | [GHIDRA for Reverse Engineering (PicoCTF 2022 #42 'bbbloat')](https://www.youtube.com/watch?v=oTD_ki86c9I&list=PL1H1sBF1VAKUp9mElvX079qK3UNI2b3ek&index=9)（作者：John Hammond） |
> | **时长 / 章节范围** | 17:44（原生 ELF 初筛、Ghidra 导入与自动分析、剥离符号入口定位、反编译清理与逻辑化简） |
> | **前置知识** | 熟悉 Linux 命令行基础、C 语言函数控制流，已掌握本系列 01–08 课及阶段 3 Ghidra 基础 |
> | **资料溯源与严谨度标注** | 基于本集原视频元数据与对应核心逆向技术原理编写，原样本逐帧细节与偏移请对照原视频；文内教学样本与运行输出均在本地 Linux 环境自编译实测，不编造原题偏移或答案 |

---

## 本节学习目标

学完本课，你将能够：

1. 理解**代码膨胀（Code Bloat）**与**符号剥离（Stripped Binary）**在原生 Linux ELF 逆向中的常见表现及分析策略。
2. 熟练执行标准的 **Ghidra 静态分析工作流**：终端初筛 → 导入 ELF 并自动分析 → 定位真实 `main` → 重构伪代码。
3. 掌握在无符号 ELF 中定位核心逻辑的两大路径：**入口链追踪（`_start` → `__libc_start_main`）**与**字符串交叉引用（Defined Strings + XREF）**。
4. 运用 Ghidra 重命名（`L`）、改类型（`Ctrl+L`）与常量进制转换剔除干扰分支，并编写 Python 脚本快速验证静态推导结论。

---

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **Ghidra** | 开源逆向工程框架 | NSA 开源的跨平台静态分析工具，内置反汇编器与 P-Code 反编译器，支持主流 CPU 架构 |
| **Decompiler** | 反编译器 | 将机器码与汇编指令还原为类 C 伪代码的引擎，大幅降低阅读大型混淆函数的认知负担 |
| **Code Bloat** | 代码膨胀 | 引入大量无关变量、无效分支或冗长计算以拉长代码体积、干扰人工阅读的混淆手法 |
| **Stripped Binary** | 剥离符号二进制 | 经 `strip` 移除了本地符号表（`.symtab`）的可执行文件，函数与变量名均不可见 |
| **Entry Point (`_start`)** | 程序入口点 | 操作系统加载器执行的起点，属于 C 运行时初始化代码，而非用户编写的 `main` |
| **`__libc_start_main`** | C 运行时启动函数 | 由 `_start` 调用的 glibc 引导函数，其第 1 参数（x86-64 下在 `RDI`）指向真实 `main` |
| **Cross-Reference (XREF)** | 交叉引用 | 记录某数据、字符串或函数被哪些指令地址引用的双向索引，是定位核心代码的枢纽 |
| **Defined Strings** | 已定义字符串视图 | Ghidra 提取出的可见文本列表，常作为静态逆向的“第一锚点” |
| **Control Flow Graph (CFG)** | 控制流图 | 按基本块与跳转边绘制的函数结构图，便于一眼识别死分支与关键判定路径 |
| **Dead Code** | 死代码 | 永不执行或结果不影响核心输出的冗余代码，常见于膨胀型逆向样本 |
| **Symbol Renaming** | 符号重命名 | 将 `FUN_004011e4`、`local_14` 等默认标签改写为语义名称的核心整理动作 |

---

## 一、从脚本字节码到原生 ELF：为何必须请出 Ghidra？

在前两课（`07 bloat.py` 与 `08 fresh-java`）中，我们面对的是 Python 脚本与保留丰富类元数据的 Java 字节码。进入本课 `bbbloat` 所代表的**原生编译型 ELF 二进制**后，分析环境发生了根本变化：

1. **源码结构被拍扁**：变量退化为栈偏移（如 `[rbp - 0x14]`），字符串常以字节数组或简单编码隐藏。
2. **符号表被剥离（Stripped）**：执行 `strip` 后，`main` 与辅助函数名消失，只剩 `FUN_00401xxx` 地址编号。
3. **刻意制造代码膨胀（Code Bloat）**：核心校验周围往往包裹着成百上千行无关分支与冗余运算。单靠 `objdump` 硬啃汇编极易迷失，而 **Ghidra** 的反编译器能将机器码还原为结构化伪 C 代码，配合交互式重命名与 XREF 快速剥离噪音。

```mermaid
flowchart TD
    S1["1. 终端静态初筛 (file / nm / strings)"] --> S2["2. 导入 Ghidra 并启用 Auto Analysis"]
    S2 --> S3["3. 寻找锚点 (Defined Strings 或 entry 入口)"]
    S3 --> S4["4. 追踪 XREF 或 _start 参数定位真实 main"]
    S4 --> S5["5. 反编译重构 (L 重命名 / Ctrl+L 改类型)"]
    S5 --> S6["6. 剪除无关分支并提取核心逻辑"]
    S6 --> S7["7. 编写本地 Python 脚本验证结论"]
```

---

## 二、第一步永远不是盲开 Ghidra：终端静态初筛实战

启动 Ghidra 之前，先花 30 秒用终端工具摸清目标的架构、链接方式、符号状态与可见字符串，是逆向分析的标准前置动作。

为了让你在本机就能完整复现整套流程，我们编写一个**本地等价的无害教学程序** `demo_bloat.c`，它包含干扰计算函数 `decoy_compute()`、两条不可达死分支、十六进制校验常量以及异或编码的提示信息：

```c
/* 文件名: /tmp/demo_bloat.c （无害本地教学实验程序） */
#include <stdio.h>
#include <stdint.h>

/* 干扰函数：模拟代码膨胀中不影响核心校验的冗余计算 */
static int decoy_compute(int seed) {
    int acc = seed * 3 + 7;
    for (int i = 0; i < 5; i++) {
        acc = (acc ^ (i * 11)) + (i & 1);
    }
    return acc;
}

/* 核心解码函数：通过简单异或还原无害提示，避免明文直接暴露在 strings 中 */
static void decode_banner(uint8_t key) {
    /* 对应明文 "Demo Verified!" 逐字节异或 0x5A 后的编码数组 */
    uint8_t encoded[] = {
        0x1E, 0x3F, 0x37, 0x35, 0x7A, 0x0C, 0x3F,
        0x28, 0x33, 0x3C, 0x33, 0x3F, 0x3E, 0x7B, 0x00
    };
    char out[sizeof(encoded)];
    size_t i = 0;
    while (encoded[i] != 0x00) {
        out[i] = (char)(encoded[i] ^ key);
        i++;
    }
    out[i] = '\0';
    printf("[OK] %s\n", out);
}

int main(void) {
    int user_pin = 0;
    int noise = decoy_compute(42);

    printf("Enter local demo PIN: ");
    if (scanf("%d", &user_pin) != 1) {
        puts("Invalid input.");
        return 1;
    }

    /* 冗余分支：模拟膨胀代码对阅读的干扰 */
    if (noise == -99999) {
        puts("Unreachable diagnostic branch A.");
    } else if (noise < -50000) {
        puts("Unreachable diagnostic branch B.");
    }

    /* 真实核心判定：目标值在十六进制下为 0x521（十进制 1313） */
    if (user_pin == 0x521) {
        decode_banner(0x5A);
    } else {
        puts("Incorrect PIN. Try inspecting the binary statically.");
    }

    return 0;
}
```

在 `/tmp` 编译该样本并制作 `strip` 版本，随后执行静态初筛：

```bash
# 1. 编译教学样本并生成剥离符号的副本
gcc -O0 -no-pie /tmp/demo_bloat.c -o /tmp/demo_bloat
cp /tmp/demo_bloat /tmp/demo_bloat_stripped
strip /tmp/demo_bloat_stripped

# 2. 检查架构、链接方式、符号表与可见字符串
file /tmp/demo_bloat /tmp/demo_bloat_stripped
nm /tmp/demo_bloat_stripped
strings /tmp/demo_bloat_stripped | grep -E "Enter|Invalid|Incorrect|Unreachable|Demo"
```

本地 Linux 环境实测输出如下：

```text
/tmp/demo_bloat:          ELF 64-bit LSB executable, x86-64, version 1 (SYSV), dynamically linked, interpreter /lib64/ld-linux-x86-64.so.2, BuildID[sha1]=6d1ffbb9208f722151694b444245115e738164e6, for GNU/Linux 3.2.0, not stripped
/tmp/demo_bloat_stripped: ELF 64-bit LSB executable, x86-64, version 1 (SYSV), dynamically linked, interpreter /lib64/ld-linux-x86-64.so.2, BuildID[sha1]=6d1ffbb9208f722151694b444245115e738164e6, for GNU/Linux 3.2.0, stripped

nm: /tmp/demo_bloat_stripped: no symbols

Enter local demo PIN: 
Invalid input.
Unreachable diagnostic branch A.
Unreachable diagnostic branch B.
Incorrect PIN. Try inspecting the binary statically.
```

初筛结论非常明确：目标是未加壳的 64 位动态链接 ELF，但已被 `stripped`（`nm: no symbols`）；交互提示可读，而编码后的 `Demo Verified!` 未出现在 `strings` 中，必须进入 Ghidra 分析逻辑。

> [!TIP]
> **逆向视角衔接**：即便本地符号表 `.symtab` 被彻底剥离，动态链接程序调用 `printf`、`puts`、`scanf` 所需的**动态符号表（`.dynsym`）与 PLT/GOT** 仍会保留。在 Ghidra 中追踪外部 I/O 库函数的交叉引用，同样能快速锁定业务逻辑入口。

---

## 三、Ghidra 核心工作流：在无符号 ELF 中精确定位 `main`

启动 Ghidra（`ghidraRun`），新建 `Non-Shared Project`，拖入目标 ELF 并双击打开 **CodeBrowser**，确认执行 **Auto Analysis**。面对左侧满屏 `FUN_00401xxx`，可通过以下两条高速路径精准定位 `main`：

### 3.1 路径一：自顶向下追踪 `_start` → `__libc_start_main`

操作系统总是从 ELF 入口点 `entry`（即 `_start`）启动。在标准 x86-64 Linux 动态链接 ELF 中，`_start` 会把真实 `main` 的地址装入第 1 参数寄存器 **`RDI`**，然后调用 `__libc_start_main`：

```text
操作系统加载 ELF
       │
       ▼
┌──────────────────────────────────────────────────────────┐
│  entry / _start  (本机样本入口地址: 0x004010b0)           │
│                                                          │
│    4010b9:  pop    rsi                ; rsi = argc       │
│    4010ba:  mov    rdx, rsp           ; rdx = argv       │
│    4010c8:  mov    rdi, 0x4012a1  ───► 第 1 参数: main!  │
│    4010cf:  call   __libc_start_main                     │
└──────────────────────────────────────────────────────────┘
       │
       ▼
跳转到真实 main 函数 (FUN_004012a1)
```

用 `readelf -h` 和 `objdump` 核验本机 `demo_bloat_stripped` 的真实机器码：

```bash
readelf -h /tmp/demo_bloat_stripped | grep "Entry point"
objdump -d -M intel -j .text /tmp/demo_bloat_stripped | head -n 22
```

本机实测输出如下（`0x4010c8` 处清晰可见 `mov rdi, 0x4012a1`）：

```text
  Entry point address:               0x4010b0

00000000004010b0 <.text>:
  4010b0:	f3 0f 1e fa          	endbr64
  4010b4:	31 ed                	xor    ebp,ebp
  4010b6:	49 89 d1             	mov    r9,rdx
  4010b9:	5e                   	pop    rsi
  4010ba:	48 89 e2             	mov    rdx,rsp
  4010bd:	48 83 e4 f0          	and    rsp,0xfffffffffffffff0
  4010c1:	50                   	push   rax
  4010c2:	54                   	push   rsp
  4010c3:	45 31 c0             	xor    r8d,r8d
  4010c6:	31 c9                	xor    ecx,ecx
  4010c8:	48 c7 c7 a1 12 40 00 	mov    rdi,0x4012a1
  4010cf:	ff 15 03 2f 00 00    	call   QWORD PTR [rip+0x2f03]
```

在 Ghidra 的 **Decompile** 窗口中打开 Symbol Tree -> `Exports` -> `entry`，双击 `__libc_start_main` 的第一个参数 `FUN_004012a1` 即可直达 `main`，顺手按 **`L`** 将其重命名为 `main`。

### 3.2 路径二：自底向上追踪 Defined Strings + XREF

遇到函数层级很深的程序时，直接顺着提示字符串反查更快：

1. 打开菜单 **`Window -> Defined Strings`**，筛选运行时的可见文本（如 `Enter local demo PIN`）。
2. 点击命中项跳至 `.rodata` 地址，按 **`Ctrl + Shift + F`** 查看交叉引用（XREF）。
3. 双击引用条目，右侧 Decompile 窗口立刻定位到调用该提示语的核心函数。

> [!TIP]
> **Ghidra 高频提效快捷键**：`L` 重命名函数或变量；`Ctrl + L` 修改数据类型；`Ctrl + Shift + F` 查找交叉引用（XREF）；`;` 添加行尾注释；`G` 按地址跳转；`Alt + 左/右方向键` 在浏览历史间往返。

---

## 四、驯服“膨胀代码”：反编译视图重构与脚本验证

拿到核心函数后，切忌从第一行逐行死磕，而是采用**“先做减法、再做聚焦”**的四步重构法。以无符号 `demo_bloat_stripped` 的原始伪代码为例：

```c
/* 重构前的典型 Ghidra 原始伪代码风格
 * 注：为突出核心逻辑，此处略去了 GCC 默认插入的栈金丝雀（Stack Canary，读取自 fs:0x28）校验变量，
 * 实际含金丝雀栈帧中各局部变量的栈偏移命名会顺延。 */
undefined8 FUN_004012a1(void)
{
  int iVar1;
  int local_10;      /* 未识别的干扰变量 */
  int local_14;      /* 未识别的用户输入 */

  local_14 = 0;
  local_10 = FUN_00401196(0x2a);
  printf("Enter local demo PIN: ");
  iVar1 = __isoc99_scanf("%d", &local_14);  /* 位于 .rodata 实测地址 0x402028 */
  if (iVar1 == 1) {
    if (local_10 == -99999) {
      puts("Unreachable diagnostic branch A.");
    }
    else if (local_10 < -50000) {
      puts("Unreachable diagnostic branch B.");
    }
    if (local_14 == 0x521) {
      FUN_004011e4(0x5a);
    }
    else {
      puts("Incorrect PIN. Try inspecting the binary statically.");
    }
    return 0;
  }
  puts("Invalid input.");
  return 1;
}
```

### 4.1 四步“去膨胀”清洗策略

1. **锚定 I/O 边界**：看到 `__isoc99_scanf("%d", &local_14)`，立刻按 `L` 将 `local_14` 改名为 `user_pin`。
2. **反向数据流剪枝**：观察通向成功路径的条件 `if (user_pin == 0x521)`，它**完全不依赖 `local_10`**！因此无论 `FUN_00401196` 内部多么冗长复杂，都属于无关噪音，**直接跳过**。
3. **常量进制转换**：右键 `0x521` 选择 **`Convert -> Unsigned Decimal`** 即可直接显示为十进制 `1313`（比对字符时选 `Convert -> Char`）。
4. **钻取关键子函数**：双击 `FUN_004011e4(0x5a)`，确认它是单字节异或解码循环后重命名为 `decode_banner`，整个调用图立刻清晰可读。

### 4.2 用 Python 脚本快速验证静态推导

提取反编译中的字节数组后，用简短的 Python 脚本验证解码结果，避免纯人工心算出错：

```python
#!/usr/bin/env python3
"""本地教学验证脚本：复现静态分析还原的异或解码逻辑"""


def decode_banner(encoded_bytes: bytes, key: int) -> str:
    # 逐字节异或密钥，还原 ASCII 文本
    return bytes(b ^ key for b in encoded_bytes).decode("ascii")


if __name__ == "__main__":
    # 本地教学样本中的编码数组（不含结尾 0x00）
    encoded = bytes([
        0x1E, 0x3F, 0x37, 0x35, 0x7A, 0x0C, 0x3F,
        0x28, 0x33, 0x3C, 0x33, 0x3F, 0x3E, 0x7B
    ])
    xor_key = 0x5A
    target_pin_hex = 0x521

    print(f"[+] 目标 PIN（十六进制 -> 十进制）: {hex(target_pin_hex)} -> {target_pin_hex}")
    print(f"[+] 静态还原的提示信息: {decode_banner(encoded, xor_key)}")
```

运行验证脚本并与本地样本实测对照：

```bash
python3 /tmp/verify_decode.py
echo "1234" | /tmp/demo_bloat_stripped
echo "1313" | /tmp/demo_bloat_stripped
```

实测输出完全一致：

```text
[+] 目标 PIN（十六进制 -> 十进制）: 0x521 -> 1313
[+] 静态还原的提示信息: Demo Verified!
Enter local demo PIN: Incorrect PIN. Try inspecting the binary statically.
Enter local demo PIN: [OK] Demo Verified!
```

> [!WARNING]
> **常见坑点与避坑指南**：
> 1. **不要 100% 盲信反编译伪代码**：Ghidra 在有符号/无符号整数推断或栈数组边界识别上偶尔会出错，遇到存疑条件务必对照左侧 **Listing 汇编视图** 核查真实跳转指令（如 `jg` 与 `ja`）。
> 2. **留意 PIE 基址偏差**：现代 Linux 默认启用 PIE，Ghidra 默认基址常为 `0x00100000`，而 GDB 调试基址常为 `0x555555554000`。静态与动态联动定位时需按页内偏移或基址差换算。

---

## 五、动静协同与安全工程防御视角

实际逆向中，**Ghidra（静态看全局）**与 **GDB（动态验状态）**相辅相成：静态视图能暴露正常执行永不触发的隐藏分支，而动态调试则能在隔离环境中快速检验复杂算术表达式的运行时结果。

> [!TIP]
> **蓝队与安全架构视角**：本课演示的“代码膨胀 + 剥离符号 + 轻量编码”属于隐匿手段而非真正的安全边界——客户端硬编码秘密迟早会被静态还原，敏感校验必须放在受控服务端。同时，正常编译器开启 `-O2` 后会自动触发**死代码消除（DCE）**；如果在发布版样本中观察到大量反常保留的无用计算，往往是人为混淆与分析对抗（高层次防御规避特征）的明确信号。

---

## 课后动手小练习

### 练习 1：观察 `-O2` 优化如何消除死代码（本地实操）

分别用 `gcc -O0 -no-pie /tmp/demo_bloat.c -o /tmp/demo_o0` 和 `gcc -O2 -no-pie /tmp/demo_bloat.c -o /tmp/demo_o2` 编译样本，再用 `strings` 搜索 `Unreachable`，对比两次结果并解释原因。

<details><summary>点击查看参考答案与解析</summary>

1. **实验现象**：`-O0` 版本保留了两条 `Unreachable diagnostic branch` 字符串，而 `-O2` 版本中它们彻底消失。
2. **底层原因**：开启 `-O2` 后，GCC 对 `decoy_compute(42)` 进行了常量传播与折叠，在编译期即确定 `noise` 永不满足那两个条件，从而触发**死代码消除（DCE）**，把不可达分支连同只被其引用的只读字符串一并裁除。

</details>

### 练习 2：当 `strings` 找不到任何明文提示时，如何在 Ghidra 中破局？

假设某剥离符号的 ELF 将所有提示语都做了编码处理，导致 **Defined Strings** 中几乎没有有用线索。请写出 2 种在 Ghidra 中定位核心业务逻辑的可靠方法。

<details><summary>点击查看参考答案与解析</summary>

1. **从入口点 `_start` 顺藤摸瓜**：在 Symbol Tree -> `Exports` 打开 `entry`，找到 `__libc_start_main` 的第 1 参数（`RDI`），双击直达 `main` 并逐层梳理调用树。
2. **从外部 I/O 导入函数反查 XREF**：即便本地符号与字符串都被隐藏，程序读写输入输出仍需调用 `scanf`/`fgets`/`read`/`puts` 等动态库函数；在 `Imports` 中选中它们并按 `Ctrl + Shift + F` 查看交叉引用，即可直达输入处理与输出位置。

</details>

### 练习 3：为什么变量重命名（`L`）与类型修正（`Ctrl+L`）不只是表面整理？

请结合 Ghidra 反编译器机制，简述坚持重命名和修正数据类型带来的 2 个核心好处。

<details><summary>点击查看参考答案与解析</summary>

1. **跨函数语义自动传播**：将底层函数重命名为 `decode_banner` 后，所有调用它的上层函数视图都会自动同步更新，大幅降低多函数跳转时的心智负担。
2. **直接优化反编译代码质量**：通过 `Ctrl + L` 将零散栈变量修正为数组（如 `char[16]`）或结构体指针后，Decompiler 会重新推导内存访问，将晦涩的指针算术还原为清晰的 `buf[i]` 形式，显著减少误判。

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[Java 字节码反编译原理与分析方法](./08-decompiling-java-bytecode-picoctf-2022-34-fresh-java.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[UPX 加壳二进制识别与脱壳实战](./10-unpacking-upx-binaries-picoctf-2022-51-unpackme.md)

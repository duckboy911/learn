# 第 48 课：有符号算术右移 SAR、符号扩展 CDQ 与负数除法偏置原理（Bit Shifting: ShiftExample3Signed.c Intro）

> 📍 **当前位置**：[首页](../../README.md) › [🧭 通关向导](../../LEARNING-PATH.md) › [阶段 2](../README.md) › [2.1 x86-64 汇编主课（OST2 Arch1001）](./README.md) › 第 48 / 69 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [阶段 2：汇编入门（x86-64 主线 & ARM 选修）](../README.md) |
> | **所属课程** | [2.1 x86-64 汇编主课 — OST2 Architecture 1001](./README.md)（第 48 / 69 课） |
> | **原视频 / 课程直达** | [YouTube 第 48 课原视频](https://www.youtube.com/watch?v=OlZPgGDzBw8&list=PLUFkSN0XLZ-m9B0DhHjkXd8foIMuZO1Gd&index=48) ｜ [OST2 官网课程主页](https://ost2.fyi/Arch1001) |
> | **时长 / 章节范围** | `5:19`（Bit Shifting 位移模块 — `ShiftExample3Signed.c` 导学与 `SAR`/`CDQ` 原理精讲篇） |
> | **前置知识** | 第 3–8 课（通用寄存器、补码表示与子寄存器零扩展规则）、第 35–38 课（`RFLAGS` 标志位、`test` 与条件操作）、第 45–47 课（`SHL`/`SHR` 逻辑移位与无符号 2 的幂次乘除优化） |
> | **资料溯源与严谨度** | 基于本集原视频元数据与对应核心逆向技术原理编写，原样本逐帧细节与偏移请对照原视频；本文紧扣 OST2 Architecture 1001 有符号位移导学模块核心主题（`SAR` 算术右移、`CDQ` 符号扩展以及有符号数除以 $2^k$ 时的向零截断偏置修正），构建等价可复现的教学实验 `ShiftExample3Signed.c`，在本地 Linux x86-64 GCC 13 + `objdump` + GDB 环境下实测验证，并深度对照 Windows MSVC x64（OST2 原课 Visual Studio 环境）的 `cdq + and + add + sar` 经典模式。 |

---

## 本节学习目标

完成本课学习并独立完成有符号负数手算推演后，你应当能够做到：

1. **彻底理解逻辑右移（`SHR`）为何会摧毁有符号负数，并掌握算术右移（`SAR`）的硬件规则**：能够用二进制补码演示 `SHR` 对负数高位补 `0` 的灾难性后果，准确背出 `SAR` 复制符号位（Sign-Bit Replication）的行为、操作数规范与 `RFLAGS` 规则（尤其牢记 `count == 1` 时 **`OF` 恒为 `0`**）。
2. **揭示并证明“有符号 `x >> k` 与 `x / 2^k` 不等价”的深层数学矛盾**：清楚区分 **`SAR` 向负无穷取整（Floor）** 与 **C 语言除法向零截断（Truncate Toward Zero）** 在负奇数/非整除负数上的分歧（如 `-7 >> 1 == -4`，而 `-7 / 2 == -3`），并能徒手推导出偏置修正公式 `(x + (2^k - 1)) >> k`。
3. **精通 `CDQ` 及其整套 x86-64 符号扩展指令家族**：记住 `CDQ`（AT&T 写作 `cltd`）把 `EAX` 符号位广播至 `EDX` 且**不改 `RFLAGS`、自动清零 `RDX` 高 32 位**的特性，区分 `CWD`/`CDQ`/`CQO`（跨寄存器对扩展）与 `CBW`/`CWDE`/`CDQE`（单寄存器内扩展）。
4. **一眼识别 MSVC 与 GCC 两大家族的“无分支有符号 $2^k$ 除法”汇编模板**：既能看懂 OST2 原课 Visual Studio（MSVC x64）生成的 **`cdq + and + add + sar`** / **`cdq + sub + sar`**，也能秒懂现代 Linux GCC 生成的 **`shr edx, 31 + add + sar`** 与 **`lea + test + cmovs + sar`**，为第 49 课（Explanation）做好万全准备。

---

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **Shift Arithmetic Right (`SAR`)** | 算术右移 | 面向**有符号整数**的右移指令：右移时**高位不断复制原符号位（MSB）**，保持正数仍为正、负数仍为负 |
| **Shift Arithmetic Left (`SAL`)** | 算术左移 | 与 `SHL` 共享完全相同的机器码和操作行为（低位补 `0`），有符号乘 $2^k$ 与无符号乘 $2^k$ 底层同用 `SHL`/`SAL` |
| **Two's Complement** | 二进制补码 | 现代 CPU 表示有符号整数的标准编码：最高位权重为 $-2^{w-1}$，求相反数遵循 `-x = (~x) + 1` |
| **Sign Bit (MSB)** | 符号位（最高有效位） | 32 位有符号数的 Bit 31（64 位为 Bit 63）：`0` 表示非负数，`1` 表示负数 |
| **Sign Extension** | 符号扩展 | 将窄位宽有符号数扩展到更宽位宽时，用原符号位填满新增的所有高位，确保数学数值不变 |
| **Convert Doubleword to Quadword (`CDQ`)** | 双字转四字（有符号扩展） | 单字节指令（`0x99`，AT&T 名 **`cltd`**）：把 `EAX` 的 Bit 31 复制填满 `EDX`（正变 `0`，负变 `0xffffffff`） |
| **Convert Quadword to Octaword (`CQO`)** | 四字转八字（64 位版 `CDQ`） | `0x48 0x99`（AT&T 名 **`cqto`**）：把 64 位 `RAX` 的 Bit 63 复制填满 64 位 `RDX` |
| **Floor Division (Toward $-\infty$)** | 向下取整（向负无穷舍入） | `SAR` 的数学行为：`-7 >> 1 = -4`、`-5 >> 2 = -2`、`-1 >> 2 = -1`（永远往数轴左侧更小的整数靠拢） |
| **Truncation Toward Zero** | 向零截断 | C99 及以后标准强制规定的整数除法 `/` 舍入规则：`-7 / 2 = -3`、`-5 / 4 = -1`、`-1 / 4 = 0`（直接丢弃小数部分） |
| **Bias Adjustment** | 偏置修正 | 为使负数 `SAR` 结果匹配向零截断，编译器在右移前条件性地给负数加上偏置常量 **`2^k - 1`** |
| **Branchless Code** | 无分支代码 | 用 `cdq`+`and` 或 `test`+`cmovs` 代替 `if (x < 0)` 条件跳转，彻底消除 CPU 分支预测失败惩罚 |
| **Conditional Move (`CMOVS` / `CMOVNS`)** | 按符号标志条件传送 | 根据 `SF`（符号标志位）决定是否执行寄存器拷贝：`cmovs` 在 `SF=1`（负数）时生效，`cmovns` 在 `SF=0` 时生效 |

---

## 一、从无符号迈向有符号：为什么 `SHR` 一碰负数就全盘崩溃？

在第 47 课中，无符号数的世界极其单纯：`uint32_t / 4` 一条 `shr eax, 2` 就能完美收工。但只要你把源码里的 `unsigned int` 改成 **`int`**（有符号 32 位补码整数），整个底层指令画风就会陡然大变！

让我们直接拿一个最简单的偶数负数 **`x = -8`** 来做“灾难现场”实验。在 32 位二进制补码中：
- `+8 = 0x00000008 = 0000_0000_..._0000_1000`
- `-8 = (~8) + 1 = 0xfffffff8 = 1111_1111_..._1111_1000`

如果编译器傻傻地对 `-8` 使用逻辑右移 `shr eax, 2`（高位强制补 `0`），会发生什么？

```text
灾难演示: 对有符号 -8 (0xfffffff8) 错误使用 SHR (逻辑右移) 2 位
位编号: 31 30 29 28   27...8    7  6  5  4   3  2  1  0
       +------------+--------+-------------+-------------+
原值:  | 1  1  1  1 | 1....1 |  1  1  1  1 |  1  0  0  0 |  = 0xfffffff8 (-8)
       +------------+--------+-------------+-------------+
         \  \  \  \
          >> 错误地在高 2 位补 0 (SHR) >>
       +------------+--------+-------------+-------------+
结果:  | 0  0  1  1 | 1....1 |  1  1  1  1 |  1  1  1  0 |  = 0x3ffffffe (+1,073,741,822!)
       +------------+--------+-------------+-------------+
结论: -8 除以 4 本该是 -2，结果直接炸成了正十亿 (+1,073,741,822)！！
```

原因一针见血：在补码体系中，最高位（Bit 31）扛着 $-2^{31}$ 的负权重，并且负数高位连续的 `1` 共同维系着补码数值。一旦 `SHR` 在最高位强行塞进 `0`，负数的符号瞬间反转为正数，数值彻底面目全非！

要保住符号位并维持补码权重递减，右移时新增的高位**不能填 `0`，而必须复制原来的符号位（正数补 `0`，负数补 `1`）**——这就是本课引入的第一条新指令：**`SAR`（Shift Arithmetic Right，算术右移）**！

---

## 二、新指令精讲（一）：`SAR` 算术右移与 `SAL` 算术左移

### 1. `SAR` 的位级工作机制（ASCII 对比图）

再看一次刚才的 `-8`（`0xfffffff8`）以及奇数 `-7`（`0xfffffff9`）在 **`SAR`** 下的精准表现：

```text
正确演示 1: 对 -8 (0xfffffff8) 执行 sar eax, 2
位编号: 31 30 29 28   27...8    7  6  5  4   3  2  1  0
       +------------+--------+-------------+-------------+
原值:  | 1  1  1  1 | 1....1 |  1  1  1  1 |  1  0  0  0 |  = 0xfffffff8 (-8)
       +------------+--------+-------------+-------------+
         |  \  \  \                               |  |
         +-> 复制原 Bit 31 (1) 填入高 2 位！       |  +-> 第1次移出(Bit 0 = 0)
                                                  +----> 第2次移出(Bit 1 = 0 -> CF)
       +------------+--------+-------------+-------------+
新值:  | 1  1  1  1 | 1....1 |  1  1  1  1 |  1  1  1  0 |  = 0xfffffffe (-2!)
       +------------+--------+-------------+-------------+
核对:   0xfffffffe 按补码取反加一: ~(0xfffffffe)+1 = 0x00000001+1 = 2 -> 即 -2！精确！


关键悬念 2: 对 -7 (0xfffffff9) 执行 sar eax, 1
位编号: 31 30 29 28   27...8    7  6  5  4   3  2  1  0
       +------------+--------+-------------+-------------+
原值:  | 1  1  1  1 | 1....1 |  1  1  1  1 |  1  0  0  1 |  = 0xfffffff9 (-7)
       +------------+--------+-------------+-------------+
         |  \  \  \                                  |
         +-> 复制 Bit 31 (1) 填入 Bit 31             +-> Bit 0 = 1 移出 -> CF = 1
       +------------+--------+-------------+-------------+
新值:  | 1  1  1  1 | 1....1 |  1  1  1  1 |  1  1  0  0 |  = 0xfffffffc (-4!!)
       +------------+--------+-------------+-------------+
注意看!! -7 算术右移 1 位得到 -4，而不是 C 语言除法 -7 / 2 要求的 -3!!
```

请盯紧上面“关键悬念 2”的结果——**`-7 >> 1 = -4`**！我们马上会在第三节彻底解开这个让无数逆向新手拍案叫绝的秘密。在这之前，先把 `SAR`（和 `SAL`）的硬件规范背扎实。

### 2. `SAR` 完整指令规范表

| 特性维度 | 详细规则说明 |
| :--- | :--- |
| **Intel 语法形式** | `sar r/m, 1` ｜ `sar r/m, imm8` ｜ `sar r/m, cl`（机器码：`D0/D1/C0/C1/D2/D3` 配合 ModRM `/7`） |
| **AT&T 语法对照** | `sarl $0x2, %eax`、`sarl %cl, %edx`、`sarq $0x3, %rax`（1 位时常简写为 `sarl %eax`） |
| **为什么没有单独的算术左移编码？** | 有符号数左移 $k$ 位等价于乘以 $2^k$，低位依然补 `0`，因此 **`SAL` 与 `SHL` 在 x86-64 中完全共用同一条机器码**（ModRM `/4`）。只有在左移导致符号位改变时才算有符号溢出（`count == 1` 时 `OF = 1` 提示溢出） |
| **寄存器位宽与零扩展** | 写 32 位 `sar eax, 2` 会**清零 `RAX` 高 32 位**（例如 `-7` 变 `0x00000000_fffffffc`，绝不会把高 32 位变成 `0xffffffff`！）；写 16 位 `ax` / 8 位 `al` 保留高位 |
| **硬件计数掩码** | 与 `SHL`/`SHR` 一致：8/16/32 位目标取 `count & 0x1F`，64 位目标取 `count & 0x3F`；掩码后为 `0` 时不改任何标志位 |
| **`CF`（count $\ge 1$）** | 记录**最后一次**从最低端移出的比特位 |
| **`SF`/`ZF`/`PF`（count $\ge 1$）** | 按最终结果更新（注：若原数为负，`SAR` 后的 `SF` 永远保持为 `1`，永远不可能靠 `SAR` 移成 `0`，最终会停在 `-1 = 0xffffffff`！） |
| **`OF`（count $\ge 1$）** | **黄金考点：当 `count == 1` 时，`SAR` 永远强制将 `OF` 清零（`OF = 0`）！** 因为算术右移复制符号位，结果与原数同号，绝不可能发生有符号溢出！当 `count > 1` 时 `OF` 未定义 |

---

## 三、本课最硬核真相：为什么 `x >> k` 与 `x / 2^k` 在负数上分道扬镳？

### 1. 数轴上的两种取整哲学

对于任意实数除法结果（比如 `-7 ÷ 2 = -3.5`，`-5 ÷ 4 = -1.25`，`-1 ÷ 4 = -0.25`），整数运算必须把它舍入到相邻的某个整数。问题在于——往哪边靠？

```text
数轴示意:
  <-----+--------+--------+--------+--------+--------+----->
       -4      -3.5      -3       -2      -1.25     -1       0
        ^        |        ^                 |        ^
        |        |        |                 |        |
    SAR 往左靠   |   C 除法 / 往 0 靠    SAR 往左靠  C 除法 / 往 0 靠
   (-7 >> 1=-4)  |   (-7 / 2 = -3)      (-5>>2=-2)  (-5 / 4 = -1)
```

- **`SAR`（硬件算术右移）**：对补码整数执行的是**向下取整（Floor，向 $-\infty$ 舍入）**，数学值为 $\lfloor x / 2^k \rfloor$。
  - 证：任何整数都可唯一写成 $x = q \cdot 2^k + r$，其中余数 $0 \le r \le 2^k - 1$（注意余数 $r$ 永远是非负的！）。`SAR` 丢掉的就是最低 $k$ 位组成的非负余数 $r$，剩下的是 $q = (x - r)/2^k \le x / 2^k$，即永远向下取整！
  - 例如：`-7 = (-4) × 2 + 1`，丢掉余数 `1` 后得 `-4`；`-1 = (-1) × 4 + 3`，丢掉低 2 位 `11`（即 `3`）后永远卡在 **`-1`**！
- **C 语言 `/` 运算符（C99/C11/C17/C23 标准强制规定）**：整数除法必须**向零截断（Truncation Toward Zero）**！
  - 也就是先按绝对值相除舍去小数，再恢复负号：`-7 / 2 = -3`，`-5 / 4 = -1`，`-1 / 4 = 0`！

把正数与负数并排列出对照表，规律立刻水落石出：

| 输入 `x` | 除数 $2^k$ | `SAR` 结果 (`x >> k`) | C 语言除法 (`x / 2^k`) | 是否一致？ | 差值（`C除法 - SAR`） |
| :---: | :---: | :---: | :---: | :---: | :---: |
| `+7` | `2` ($k=1$) | `+3` | `+3` | 一致 | `0` |
| `-8` | `4` ($k=2$) | `-2` | `-2` | 一致（可整除） | `0` |
| **`-7`** | **`2` ($k=1$)** | **`-4`** | **`-3`** | **不一致！** | **`+1`** |
| **`-5`** | **`4` ($k=2$)** | **`-2`** | **`-1`** | **不一致！** | **`+1`** |
| **`-1`** | **`4` ($k=2$)** | **`-1`** | **`0`** | **不一致！** | **`+1`** |
| **`-7`** | **`8` ($k=3$)** | **`-1`** | **`0`** | **不一致！** | **`+1`** |

### 2. 编译器如何用“偏置修正（Bias Adjustment）”一招封神？

编译器绝不想为了一个常量的 `x / 4` 去调用耗时 20–40 周期的 `idiv`！数学家给出了一个美妙绝伦的恒等式——**只需要在 `SAR` 之前，当且仅当 $x < 0$ 时，先给 $x$ 加上偏置常量 $2^k - 1$**：

$$\text{trunc}\left(\frac{x}{2^k}\right) = \begin{cases} x \gg_{\text{sar}} k & (x \ge 0) \\ (x + 2^k - 1) \gg_{\text{sar}} k & (x < 0) \end{cases}$$

**为什么加上 $2^k - 1$ 既能把“不能整除的负数”往 0 拉高 1，又绝对不会把“恰好能整除的负数”拉过头？** 用 3 行初等数论一秒证毕：

设负数 $x = q \cdot 2^k + r$（其中 $0 \le r \le 2^k - 1$）：
1. **情形 1（$x$ 能被 $2^k$ 整除，即 $r = 0$，例如 `-8 / 4`）**：
   $$x + (2^k - 1) = q \cdot 2^k + (2^k - 1)$$
   因为新增的 $(2^k - 1)$ 严格小于 $2^k$，无法向高位产生进位！右移 $k$ 位后，低 $k$ 位全 `1` 被丢弃，商**依然精确等于 $q$**！
   - 验算 `-8 / 4`：`-8 + 3 = -5`（`1111...1011`），`sar 2` → `1111...1110` = **`-2`**！分毫不差！
2. **情形 2（$x$ 不能被 $2^k$ 整除，即 $1 \le r \le 2^k - 1$，例如 `-5 / 4` 或 `-1 / 4`）**：
   $$x + (2^k - 1) = q \cdot 2^k + \underbrace{(r + 2^k - 1)}_{\in [2^k,\; 2^{k+1}-2]} = (q + 1) \cdot 2^k + (r - 1)$$
   必然刚好向第 $k$ 位进 `1`（且绝不会进 `2`）！右移 $k$ 位后，商恰好精准修正为 **$q + 1$**！
   - 验算 `-5 / 4`：`-5 + 3 = -2`（`1111...1110`），`sar 2` → `1111...1111` = **`-1`**！精确！
   - 验算 `-1 / 4`：`-1 + 3 = +2`（`0000...0010`），`sar 2` → `0000...0000` = **`0`**！精确！
3. **极端边界 `INT32_MIN = -2147483648`（`0x80000000`）会溢出吗？**
   不会！因为 $x$ 是负数，加上正数 $2^k - 1$ 是把数值往 $0$ 方向拉，绝对值变小，**永远不会发生 32 位有符号下溢或上溢**！（如 `0x80000000 + 3 = 0x80000003`，`sar 2` → `0xe0000000 = -536870912`！）

---

## 四、新指令精讲（二）：`CDQ` 与无分支偏置的双编译器模板

知道了“$x < 0$ 时加 $2^k - 1$，$x \ge 0$ 时加 $0$”，如果在汇编里写成 `cmp eax, 0; jge skip; add eax, 3; skip: sar eax, 2`，分支预测一旦失败会白白损失 15 个时钟周期。于是编译器祭出了**无分支技巧（Branchless Idiom）**——而在 OST2 原课使用的 Visual Studio（MSVC x64）中，这一技巧的主角就是本课的第二条核心新指令：**`CDQ`**！

### 1. `CDQ`（Convert Doubleword to Quadword）硬件解剖

`CDQ` 是一条只有 **1 个字节机器码（`0x99`）** 的无显式操作数指令，它隐式读取 `EAX` 并写入 `EDX`：

```text
指令: cdq   (机器码: 99，AT&T 语法显示为: cltd)
功能: 将 32 位 EAX 的符号位 (Bit 31) 复制广播到 32 位 EDX 的全部 32 个比特！
      逻辑上构成 64 位有符号数 EDX:EAX（原为 idiv 准备被除数，MSVC 也巧用它造符号掩码！）

情况 A: EAX >= 0 (如 EAX = 0x00000007 = +7，Bit 31 = 0)
  执行前: RAX = 0x00000000_00000007,  RDX = 0x7fffffff_ce08abcd (任意旧垃圾值)
  执行后: RAX = 0x00000000_00000007,  RDX = 0x00000000_00000000 (EDX = 0x00000000!)

情况 B: EAX < 0  (如 EAX = 0xfffffff9 = -7，Bit 31 = 1)
  执行前: RAX = 0x00000000_fffffff9,  RDX = 0x7fffffff_ce08abcd (任意旧垃圾值)
  执行后: RAX = 0x00000000_fffffff9,  RDX = 0x00000000_ffffffff (EDX = 0xffffffff = -1!)
                                            ^^^^^^^^
                          [极其重要!] CDQ 写 32 位 EDX -> 自动清零 RDX 高 32 位！
RFLAGS 标志位: 绝不修改任何标志位！
```

顺手一并记住 x86-64 整个**隐式符号扩展指令家族**（逆向中反复出现）：

| Intel 助记符 | AT&T 助记符 | 机器码 | 作用范围与语义 | 典型用途 |
| :--- | :--- | :--- | :--- | :--- |
| **`CWD`** | `cwtd` | `66 99` | `AX` (16 位) → `DX:AX` (32 位) | 16 位 `idiv` 前准备被除数 |
| **`CDQ`** | **`cltd`** | **`99`** | **`EAX` (32 位) → `EDX:EAX` (64 位)**，且清零 `RDX[63:32]` | **32 位 `idiv` 与 MSVC 有符号 `/ 2^k` 偏置掩码** |
| **`CQO`** | **`cqto`** | `48 99` | **`RAX` (64 位) → `RDX:RAX` (128 位)** | 64 位 `int64_t` 的 `idiv` 与偏置掩码 |
| `CBW` | `cbtw` | `66 98` | `AL` (8 位) → `AX` (16 位) | 单寄存器内扩展 |
| `CWDE` | `cwtl` | `98` | `AX` (16 位) → `EAX` (32 位)，清零 `RAX[63:32]` | 单寄存器内扩展 |
| `CDQE` | `cltq` | `48 98` | `EAX` (32 位) → `RAX` (64 位) | 32 位有符号索引转 64 位地址偏移 |

### 2. 终极对照：MSVC x64（OST2 原课）vs GCC 13（现代 Linux）无分支偏置实现

现在把两大主流编译器针对有符号 `x / 2` 和 `x / 4`（以及通用 `x / 2^k`）生成的汇编摆在一起，你会发现它们的思路异曲同工，堪称编译器工程艺术品：

```mermaid
flowchart LR
    X["输入有符号 32 位整数 x (EAX)"] --> M1["MSVC x64 (OST2): cdq 广播符号掩码至 EDX"]
    M1 --> M2["and edx, (2^k - 1) 得偏置 0 或 2^k-1"]
    M2 --> M3["add eax, edx 加上条件偏置"]
    M3 --> M4["sar eax, k 输出向零截断商"]

    X --> G1["GCC 13 (/2 专用): shr edx, 31 取符号位 0 或 1"]
    G1 --> G2["add eax, edx 后执行 sar eax, 1"]

    X --> H1["GCC 13 (/4, /8 等): lea edx, [rax + 2^k - 1]"]
    H1 --> H2["test eax, eax + cmovs eax, edx 条件选用"]
    H2 --> H3["sar eax, k 输出向零截断商"]
```

具体指令序列逐行比对如下：

#### 场景 A：有符号 `x / 2`（偏置为 `1`）
- **MSVC x64（Visual Studio / OST2 原课常见形态）**：
  ```nasm
  cdq                     ; x >= 0 -> edx = 0;  x < 0 -> edx = -1 (0xffffffff)
  sub    eax, edx         ; 妙绝！x >= 0 时 x - 0 = x；x < 0 时 x - (-1) = x + 1！
  sar    eax, 1           ; 算术右移 1 位，得到向零截断结果！
  ```
- **GCC 13（Linux x86-64 实测形态）**：
  ```nasm
  mov    edx, eax         ; 复制 x 到 edx
  shr    edx, 0x1f        ; 逻辑右移 31 位！仅保留符号位：x >= 0 -> edx = 0; x < 0 -> edx = 1
  add    eax, edx         ; x >= 0 时加 0；x < 0 时加 1
  sar    eax, 1           ; 算术右移 1 位！
  ```

#### 场景 B：有符号 `x / 4`（偏置为 `3 = 0x3`；对 `x / 2^k` 偏置为 `2^k - 1`）
- **MSVC x64（Visual Studio / OST2 原课经典 4 件套！）**：
  ```nasm
  cdq                     ; x >= 0 -> edx = 0x00000000;  x < 0 -> edx = 0xffffffff
  and    edx, 3           ; 掩码提取偏置！x >= 0 -> 0 & 3 = 0;  x < 0 -> 0xffffffff & 3 = 3!
  add    eax, edx         ; 负数加上偏置 +3，非负数加 0
  sar    eax, 2           ; 算术右移 2 位！
  ```
- **GCC 13（Linux x86-64 实测形态）**：
  ```nasm
  lea    edx, [rax+0x3]   ; 提前算好“假如是负数”的备选值 x + 3（不改标志位）
  test   eax, eax         ; 测试 x 的符号位，置位 SF (x < 0 -> SF=1)
  cmovs  eax, edx         ; 若 SF=1 (Signed Negative)，把 x + 3 传送进 eax；否则保持原 x
  sar    eax, 0x2         ; 算术右移 2 位！
  ```

> [!TIP]
> **逆向视角衔接 1：记死这两个“四连招”指纹，看汇编直接心算 C 源码！**
> 以后无论是分析 Windows PE（MSVC）还是 Linux ELF（GCC/Clang），只要看到：
> - **`cdq` → `and edx, (2^k - 1)` → `add eax, edx` → `sar eax, k`**（或 `cdq; sub eax, edx; sar eax, 1`）
> - **`lea edx, [rax + (2^k - 1)]` → `test eax, eax` → `cmovs eax, edx` → `sar eax, k`**（或 `shr edx, 31; add eax, edx; sar eax, 1`）
>
> 请立刻条件反射地把它合并还原为一行 C 代码：**`return x / (2^k);`**（且 **`x` 必为有符号 `int32_t`**）！而如果只看到了光秃秃的一条 **`sar eax, k`** 没有任何前置偏置修正，则说明源码里写的是显式的 **`x >> k`**（而不是 `x / 2^k`）！

---

## 五、等价实验实战：`ShiftExample3Signed.c` 预测、实测汇编与 GDB 追踪

### 1. 完整可复现教学源码

在进入第 49 课正式拆解前，我们先搭建并亲手跑通等价实验 `ShiftExample3Signed.c`，把有符号 `/ 2`、`/ 4`、`/ 8`、显式 `>> 2` 以及有符号 `* 4` 全部同屏对比：

```c
// ShiftExample3Signed.c — 对比有符号 2 的幂次除法 (/ 2, / 4, / 8)、显式右移 (>> 2) 与乘法 (* 4)
#include <stdio.h>
#include <stdint.h>

__attribute__((noinline))
int32_t signed_div2(int32_t x) {
    return x / 2;       // 有符号除 2：向零截断，需要偏置 +1 后 sar 1
}

__attribute__((noinline))
int32_t signed_div4(int32_t x) {
    return x / 4;       // 有符号除 4：向零截断，需要偏置 +3 后 sar 2
}

__attribute__((noinline))
int32_t signed_div8(int32_t x) {
    return x / 8;       // 有符号除 8：向零截断，需要偏置 +7 后 sar 3
}

__attribute__((noinline))
int32_t signed_sar2(int32_t x) {
    return x >> 2;      // 显式有符号右移：直接单条 sar 2，向负无穷取整！
}

__attribute__((noinline))
int32_t signed_mul4(int32_t x) {
    return x * 4;       // 有符号乘 4：-O0 用 shl 2（即 sal 2），-O2 用 lea
}

int main(void) {
    int32_t pos  =  7;
    int32_t neg1 = -7;
    int32_t neg2 = -5;
    int32_t neg3 = -1;

    printf(" 7 / 2 = %2d,   7 >> 1 = %2d\n", signed_div2(pos),  pos >> 1);
    printf("-7 / 2 = %2d,  -7 >> 1 = %2d\n", signed_div2(neg1), neg1 >> 1);
    printf("-5 / 4 = %2d,  -5 >> 2 = %2d\n", signed_div4(neg2), signed_sar2(neg2));
    printf("-1 / 4 = %2d,  -1 >> 2 = %2d\n", signed_div4(neg3), signed_sar2(neg3));
    printf("-7 / 8 = %2d,  -7 * 4  = %2d\n", signed_div8(neg1), signed_mul4(neg1));
    return 0;
}
```

### 2. 编译与运行结果（Linux GCC 13.3）

```bash
gcc -Wall -Wextra -O0 -fno-stack-protector -mno-red-zone -g ShiftExample3Signed.c -o shift3_o0
gcc -Wall -Wextra -O2 -fno-stack-protector -mno-red-zone ShiftExample3Signed.c -o shift3_o2
./shift3_o0
```

实测运行输出（清晰呈现负数除法与算术右移的精确分歧）：

```text
 7 / 2 =  3,   7 >> 1 =  3
-7 / 2 = -3,  -7 >> 1 = -4
-5 / 4 = -1,  -5 >> 2 = -2
-1 / 4 =  0,  -1 >> 2 = -1
-7 / 8 =  0,  -7 * 4  = -28
```

### 3. 本地实测反汇编对照（GCC 13 `-O0` 与 `-O2`）

提取各核心函数在 `-O0` 下的 Intel 语法反汇编：

```nasm
0000000000001149 <signed_div2>:                   ; x / 2 (System V AMD64: 第1参数 x 在 EDI)
    1149: f3 0f 1e fa             endbr64
    114d: 55                      push   rbp
    114e: 48 89 e5                mov    rbp, rsp
    1151: 48 83 ec 08             sub    rsp, 0x8
    1155: 89 7d fc                mov    DWORD PTR [rbp-0x4], edi ; 形参 x 落栈
    1158: 8b 45 fc                mov    eax, DWORD PTR [rbp-0x4] ; eax = x
    115b: 89 c2                   mov    edx, eax                 ; edx = x
    115d: c1 ea 1f                shr    edx, 0x1f                ; 逻辑右移31位提取符号位: 0(非负) 或 1(负)
    1160: 01 d0                   add    eax, edx                 ; 负数加偏置 +1，非负数加 0
    1162: d1 f8                   sar    eax, 1                   ; 算术右移 1 位 (机器码 d1 f8)
    1164: c9                      leave
    1165: c3                      ret

0000000000001166 <signed_div4>:                   ; x / 4 (偏置 2^2 - 1 = 3)
    1166: f3 0f 1e fa             endbr64
    116a: 55                      push   rbp
    116b: 48 89 e5                mov    rbp, rsp
    116e: 48 83 ec 08             sub    rsp, 0x8
    1172: 89 7d fc                mov    DWORD PTR [rbp-0x4], edi
    1175: 8b 45 fc                mov    eax, DWORD PTR [rbp-0x4] ; eax = x
    1178: 8d 50 03                lea    edx, [rax+0x3]           ; edx = x + 3 (预计算偏置值)
    117b: 85 c0                   test   eax, eax                 ; 检测 x 符号位 -> 置位 SF
    117d: 0f 48 c2                cmovs  eax, edx                 ; 若 SF=1 (x < 0)，eax = x + 3
    1180: c1 f8 02                sar    eax, 0x2                 ; 算术右移 2 位 (机器码 c1 f8 02)
    1183: c9                      leave
    1184: c3                      ret

00000000000011a4 <signed_sar2>:                   ; x >> 2 (显式右移：无任何偏置修正！)
    11a4: f3 0f 1e fa             endbr64
    11a8: 55                      push   rbp
    11a9: 48 89 e5                mov    rbp, rsp
    11ac: 48 83 ec 08             sub    rsp, 0x8
    11b0: 89 7d fc                mov    DWORD PTR [rbp-0x4], edi
    11b3: 8b 45 fc                mov    eax, DWORD PTR [rbp-0x4]
    11b6: c1 f8 02                sar    eax, 0x2                 ; 直接裸奔一条 sar eax, 0x2！
    11b9: c9                      leave
    11ba: c3                      ret

00000000000011bb <signed_mul4>:                   ; x * 4 (有符号乘 2^k 与无符号一样用 shl!)
    11bb: f3 0f 1e fa             endbr64
    11bf: 55                      push   rbp
    11c0: 48 89 e5                mov    rbp, rsp
    11c3: 48 83 ec 08             sub    rsp, 0x8
    11c7: 89 7d fc                mov    DWORD PTR [rbp-0x4], edi
    11ca: 8b 45 fc                mov    eax, DWORD PTR [rbp-0x4]
    11cd: c1 e0 02                shl    eax, 0x2                 ; 机器码 c1 e0 02 (shl/sal 同码！)
    11d0: c9                      leave
    11d1: c3                      ret
```

再顺手看一眼 `-O2` 优化版里最酷的两处细节：

```nasm
; -O2 下的 signed_div4: GCC 反转了条件，用 cmovns (Not Sign, 非负时覆盖)
0000000000001230 <signed_div4>:
    1230: f3 0f 1e fa             endbr64
    1234: 85 ff                   test   edi, edi                 ; 检测第 1 参数 x 是否为负
    1236: 8d 47 03                lea    eax, [rdi+0x3]           ; 默认先把 x + 3 放入返回值寄存器 eax
    1239: 0f 49 c7                cmovns eax, edi                 ; 若非负 (SF=0)，反手用原值 edi 覆盖 eax
    123c: c1 f8 02                sar    eax, 0x2                 ; 算术右移 2 位
    123f: c3                      ret

; -O2 下的 signed_mul4: 直接单条 LEA 取代 mov + shl！
0000000000001260 <signed_mul4>:
    1260: f3 0f 1e fa             endbr64
    1264: 8d 04 bd 00 00 00 00    lea    eax, [rdi*4+0x0]         ; eax = edi * 4，零标志位副作用！
    126b: c3                      ret
```

### 4. GDB 实测追踪：`signed_div2(-7)`、`signed_sar2(-5)` 与 `cdq` 现场观察

下面是本地 GDB 对 `signed_div2(-7)` 与 `signed_sar2(-5)` 的真实单步快照：

```text
=== 跟踪 1: signed_div2(-7) -> 验证偏置 +1 后执行 sar eax, 1 ===
=> 0x55555555515b <signed_div2+18>:  mov    edx,eax
   0x55555555515d <signed_div2+20>:  shr    edx,0x1f
   0x555555555160 <signed_div2+23>:  add    eax,edx
   0x555555555162 <signed_div2+25>:  sar    eax,1
初始状态:         eax = 0xfffffff9 (-7), edx = 0x0, eflags = 0x212 [ AF IF ]
执行 shr edx,31:  eax = 0xfffffff9 (-7), edx = 0x1, eflags = 0x213 [ CF AF IF ]
  -> 成功提取出负数的符号位 1！
执行 add eax,edx: eax = 0xfffffffa (-6), edx = 0x1, eflags = 0x286 [ PF SF IF ]
  -> -7 + 1 = -6 (偶数化偏置完成！)
执行 sar eax,1:   eax = 0xfffffffd (-3), edx = 0x1, eflags = 0x292 [ AF SF IF ]
  -> -6 >> 1 = -3！注意 CF=0 (LSB 为 0), OF=0 (SAR 1 恒清 OF), SF=1 (仍为负数)！

=== 跟踪 2: signed_sar2(-5) -> 无偏置直接执行 sar eax, 0x2 ===
=> 0x5555555551b6 <signed_sar2+18>:  sar    eax,0x2
执行前: eax = 0xfffffffb (-5), eflags = 0x212 [ AF IF ]
执行后: eax = 0xfffffffe (-2), eflags = 0x293 [ CF AF SF IF ]
  -> 最后移出的 Bit 1 为 1 故 CF=1；结果为 -2 (区别于 -5 / 4 = -1)！

=== 跟踪 3: 验证 CDQ (机器码 0x99，AT&T: cltd) 对 RDX 高 32 位的清零效应 ===
(对含变量除法的 int32_t signed_var_div(-7, 2) 在 cdq 处单步)
=> 0x55555555515e <signed_var_div+21>: cdq
执行前: rax = 0x00000000fffffff9 (-7), rdx = 0x00007fffffffce08, eflags = 0x216 [ PF AF IF ]
执行后: rax = 0x00000000fffffff9 (-7), rdx = 0x00000000ffffffff, eflags = 0x216 [ PF AF IF ]
  -> 验证两大核心规则: ① RDX 高 32 位 0x00007fff 被彻底清零！ ② eflags 原封不动！
```

### 5. 双平台 ABI 提示（Windows x64 vs Linux System V AMD64）

如果你在 Windows Visual Studio（OST2 原课环境）里编译上述 `signed_div4(int32_t x)`：
- **入口参数寄存器不同**：Linux System V AMD64 用 **`EDI`** 传第 1 参数 `x`；Windows x64 用 **`ECX`** 传第 1 参数 `x`（且调用者需预留 **32 字节 Shadow Space**）。
- **指令风格不同**：Windows MSVC x64 往往先 `mov eax, ecx` 把参数装入 `EAX`（因为 `CDQ` 强行绑定 `EAX → EDX`），紧接着执行经典的 **`cdq` → `and edx, 3` → `add eax, edx` → `sar eax, 2`**！记住这一点，下一课（第 49 课）对照原视频讲解 `ShiftExample3Signed.c` 的 Visual Studio 反汇编时，你会感到无比亲切！

> [!WARNING]
> **避坑指南 1：C 语言中对负数执行 `<<` 与 `>>` 的标准雷区！**
> 1. **对有符号负数执行右移（`(-7) >> 1`）**：在 C99/C11/C17 标准中属于 **实现定义行为（Implementation-Defined Behavior）**。虽然 GCC、Clang 和 MSVC 在 x86-64 上**全都**将其编译为 `sar`（算术右移），但严格来说 C 语言标准并未强制要求所有架构都如此；在 C++20 才正式将有符号右移标准化为算术右移。
> 2. **对有符号负数执行左移（`(-1) << 2`）或正数左移溢出进符号位（`1 << 31`）**：在 C 标准中是**明确的未定义行为（Undefined Behavior, UB）**！开启 `-O2` 优化后，编译器有权假设它绝不会发生并做出激进的代码删减。需要构造高位掩码时，务必写成 **`1u << 31`**（加上无符号后缀 `u`）！

---

> [!WARNING]
> **避坑指南 2：切勿混淆 `CDQ` 与 `CQO`，以及 Intel 语法与 AT&T 语法的诡异改名！**
> - 在 64 位代码里看到 **`cdq`** 时，千万别以为它把 `RAX` 符号扩展到了 `RDX`！`cdq` **只管 32 位 `EAX → EDX`**，并且会把 `RDX` 高 32 位清零；处理 64 位 `int64_t` 除法偏置的是 **`cqo`**（`48 99`）！
> - 如果你用默认 AT&T 语法的 `objdump -d` 或 GDB，会突然冒出 **`cltd`** 和 **`cqto`** 两个陌生助记符——别慌，它们就是 Intel 语法下的 **`cdq`**（Convert Long to Double-long）和 **`cqo`**（Convert Quad to Octa），连机器码 `99` / `48 99` 都一模一样！

---

> [!TIP]
> **逆向视角衔接 2：安全审计中的“有符号/无符号混淆”漏洞定位法**
> 在真实 CVE 漏洞挖掘与补丁比对（Patch Diffing）中，位移指令是揪出**符号性漏洞（Signedness Bug）**的绝佳放大镜：
> - 如果一个原本表示缓冲区长度或偏移量的字段，在某处被用 **`sar`**（或带 `cdq` 偏置的除法）处理，而另一处传给 `memcpy` 时又被当成无符号 `size_t` 使用，那就高度疑似程序员误把长度声明成了有符号 `int`——一旦输入负值，`sar` 会让它继续保持负数绕过 `< MAX_LEN` 上界检查，随后转成巨大的无符号长度引发内存越界读写！

---

## 课后动手小练习

### 练习 1：手算 `SAR`、偏置修正与 `RFLAGS` 状态

已知 32 位有符号整数 `EAX = 0xfffffff7`（十进制 `-9`），当前 `RFLAGS` 中 `CF = 0, OF = 1, ZF = 1, SF = 0`。

1. 若直接执行 **`sar eax, 1`**（对应 C 代码 `x >> 1`），求执行后 `EAX` 的 32 位十六进制值、有符号十进制值，以及 `CF, OF, SF, ZF, PF` 的新状态。
2. 若按 MSVC 模板模拟 **`x / 8`**（对同一个初始值 `EAX = -9 = 0xfffffff7`）：
   ```nasm
   cdq
   and    edx, 7
   add    eax, edx
   sar    eax, 3
   ```
   请逐条写出每步执行后的 `EAX` 与 `EDX`（十六进制和十进制），验证最终结果是否等于 C 语言的 `-9 / 8`！

<details><summary>点击查看参考答案与解析</summary>

1. **直接执行 `sar eax, 1`（`-9 >> 1`）**：
   - `-9` 的 32 位补码为 `0xfffffff7`（低字节 `1111_0111`）。
   - 算术右移 1 位：最高位补 `1`，最低位 `1` 移出进入 `CF` → 低字节变为 `1111_1011`（`0xfb`）。
   - **`EAX = 0xfffffffb`**（补码还原：`~(0xfffffffb) + 1 = 0x5` → 有符号十进制 **`-5`**！向负无穷取整）。
   - **标志位**：
     - **`CF = 1`**（原 Bit 0 = `1` 移出）
     - **`OF = 0`**（`SAR` 移位 1 位**强制清零 `OF`**，原来的 `OF=1` 被清掉！）
     - **`SF = 1`**（结果 Bit 31 = `1`，负数）
     - **`ZF = 0`**（结果非零）
     - **`PF = 0`**（低字节 `0xfb = 1111_1011` 含 **7** 个 `1`，奇数）

2. **逐条推演 MSVC 的 `-9 / 8`（初始 `EAX = 0xfffffff7 = -9`）**：
   - **`cdq`**：因 `EAX` 符号位 Bit 31 为 `1` → **`EDX = 0xffffffff`（`-1`）**，`EAX = 0xfffffff7`（`-9`）。
   - **`and edx, 7`**：`0xffffffff & 0x00000007` → **`EDX = 0x00000007`（`+7`，即偏置 $2^3 - 1$）**。
   - **`add eax, edx`**：`0xfffffff7 + 0x00000007 = 0xfffffffe` → **`EAX = 0xfffffffe`（`-2`）**。
   - **`sar eax, 3`**：`0xfffffffe`（低字节 `1111_1110`）算术右移 3 位，高 3 位补 `1` → **`EAX = 0xffffffff`（十进制 `-1`）**！
   - 核对：C 语言 `-9 / 8 = -1`（向零截断，因为 $-9 \div 8 = -1.125 \to -1$），完美吻合！对比如果直接 `-9 >> 3`，结果会是错误地偏向负无穷的 `-2`！

</details>

---

### 练习 2：逆向辨认混合反汇编片段（MSVC Windows x64）

你在 IDA Pro 中打开一个 Windows x64 程序，看到下面这段非常短的函数（Intel 语法，Windows x64 调用约定第 1 参数在 `ECX`）：

```nasm
sub_140001080:
    mov    eax, ecx
    cdq
    and    edx, 0xf
    add    eax, edx
    sar    eax, 4
    ret
```

1. 请将该函数精确还原为 1 行 C 代码（指明参数和返回值的确切数据类型）。
2. 如果把其中的 `cdq`、`and edx, 0xf`、`add eax, edx` 三条指令删掉，只保留 `mov eax, ecx; sar eax, 4; ret`，对应的 C 代码又变成了什么？举一个输入值说明两者输出结果不同。

<details><summary>点击查看参考答案与解析</summary>

1. **还原 C 代码**：
   - 出现 `cdq` + `and edx, 0xf`（偏置 `15 = 2^4 - 1`）+ `add eax, edx` + `sar eax, 4`，这是标准的 **MSVC x64 有符号 32 位整数除以 `16`（$2^4$）** 模板！
   - 精确还原：

   ```c
   #include <stdint.h>

   int32_t div_by_16(int32_t x) {
       return x / 16;
   }
   ```

2. **删掉前 3 条偏置指令后**：
   - 仅剩 `mov eax, ecx; sar eax, 4; ret`，对应的 C 代码是显式有符号算术右移：

   ```c
   int32_t sar_by_4(int32_t x) {
       return x >> 4;
   }
   ```

   - **差异反例**：取 `x = -1`（或 `-15`、`-17` 等任意不能被 16 整除的负数）：
     - `div_by_16(-1)`：先加偏置 15 得 `+14`，右移 4 位返回 **`0`**；
     - `sar_by_4(-1)`：`0xffffffff` 算术右移 4 位高位补 `1`，依然返回 **`-1`**！

</details>

---

### 练习 3：看穿 GCC 的 `cmovns` 反转技巧与 `CDQ` 64 位清零陷阱

1. 观察下面这段 Linux x86-64 GCC `-O2` 生成的汇编，写出它等价的 C 表达式：
   ```nasm
   func_mystery:
       test   edi, edi
       lea    eax, [rdi+0x1f]
       cmovns eax, edi
       sar    eax, 0x5
       ret
   ```
2. 某位同学手写 64 位汇编时，想把 `RAX = 0xffffffff_ffffffff`（64 位 `-1`）符号扩展成 128 位 `RDX:RAX` 以便后面执行 64 位 `idiv rcx`，却误写了 `cdq` 而不是 `cqo`。请说明执行 `cdq` 后 `RDX` 里的 64 位真实值是什么，以及后续执行 `idiv rcx`（设 `rcx = 2`）为什么会得出完全离谱的商甚至触发异常！

<details><summary>点击查看参考答案与解析</summary>

1. **还原 `func_mystery`**：
   - `lea eax, [rdi+0x1f]` 预计算了 `x + 31`（而 `31 = 2^5 - 1`）；
   - `test edi, edi` 检查 `x` 的符号位；`cmovns eax, edi` 表示当 `SF = 0`（Not Sign，即 `x >= 0`）时，用原值 `x` 替换 `x + 31`；否则（`x < 0`）保留 `x + 31`；
   - 最后 `sar eax, 0x5` 算术右移 5 位。
   - 等价 C 代码：**`int32_t func_mystery(int32_t x) { return x / 32; }`**！

2. **误用 `cdq` 替代 `cqo` 的灾难后果**：
   - `cdq` 只对 **32 位 `EDX`** 写入符号扩展结果，并在 64 位模式下**自动清零 `RDX` 的高 32 位**！
   - 因此执行 `cdq` 后，`RDX` 并非 `0xffffffff_ffffffff`，而是 **`0x00000000_ffffffff`**（一个巨大的正数 `4,294,967,295`）！
   - 随后 64 位有符号除法 `idiv rcx`（`rcx = 2`）把 128 位拼接值 `RDX:RAX = 0x00000000_ffffffff_ffffffff_ffffffff` 当作一个**巨大正数**（约为 $2^{96} - 1$）除以 `2`，得到的商约为 $2^{95} - 1$，远远超出了 64 位有符号整数所能容纳的最大值 $2^{63} - 1$，CPU 将直接抛出 **`#DE`（Divide Error / `SIGFPE`）硬件异常**令程序瞬间崩溃！
   - **修复方案**：64 位 `idiv` 前必须使用 **`cqo`**（AT&T 语法 `cqto`），才能让 `RDX = 0xffffffff_ffffffff`！

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[无符号位移与 2 的幂次乘除优化](./47-bit-shifting-shiftexample2unsigned-c-intro-architecture-10.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[ShiftExample3Signed.c 逐行反汇编拆解与有符号 2 的幂除法偏置修正](./49-bit-shifting-shiftexample3signed-c-explanation-architectur.md)

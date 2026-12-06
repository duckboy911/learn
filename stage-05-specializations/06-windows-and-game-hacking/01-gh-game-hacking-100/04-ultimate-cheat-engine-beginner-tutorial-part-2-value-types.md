# Cheat Engine 入门实战（下）：内存数据类型与 Memory Viewer 定位连续数据结构（Ultimate Cheat Engine Beginner Tutorial Part 2 - Value Types / GH103）

> 📍 **当前位置**：[首页](../../../README.md) › [🧭 通关向导](../../../LEARNING-PATH.md) › [阶段 5](../../README.md) › [方向目录](../README.md) › [5.6.1 游戏内存分析入门（GH 100）](./README.md) › 第 4 / 9 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [阶段 5：细分方向进阶（6 大方向全深度展开）](../../README.md) |
> | **所属课程** | [5.6.1 Guided Hacking — Game Hacking 100 入门主线](./README.md)（第 4 / 9 课） |
> | **原视频 / 课程直达** | [YouTube: Ultimate Cheat Engine Beginner Tutorial Part 2 - Value Types \| GH103](https://www.youtube.com/watch?v=cJLbFh_74wg&list=PLt9cUwGw6CYHfDY-vj1AFxfWCd5r9bPd4&index=4) ｜ [Guided Hacking 配套讨论帖 GH103](https://guidedhacking.com/threads/ultimate-cheat-engine-beginner-tutorial-part-2-value-types-gh103.17966/) |
> | **时长 / 章节范围** | 6:19（Game Hacking 100 入门主线 — GH103 内存数据类型与 Memory Viewer 实战） |
> | **前置知识** | 第 3 课 Cheat Engine 基础精确扫描（GH102）、十六进制与二进制转换、C 语言基础数据类型（`char`/`short`/`int`/`float`/`double`）与结构体数组基础 |
> | **资料溯源与严谨度标注** | 基于本集原视频元数据与对应核心逆向技术原理编写，原样本逐帧细节与偏移请对照原视频；文中用于演示小端序各类型字节编码、IEEE 754 浮点扫描匹配差异及背包结构体内存转储的 C/Python 本地教学程序均在本地 Linux x86-64（GCC 13.3 + Python 3.12）实测验证 |

## 本节学习目标

学完本课后，你将能够：

1. 深刻理解为何默认 `4 Bytes` 扫描经常返回“零结果”，全面掌握 Cheat Engine 中 `Byte`、`2 Bytes`、`4 Bytes`、`8 Bytes`、`Float`、`Double`、`String` 与 `All` 等核心 **Value Types（数据类型）** 的字节宽度、取值范围与典型应用场景。
2. 掌握 x86/x86-64 架构下的 **小端序（Little-Endian）** 整数存储规律与 **IEEE 754 单/双精度浮点数** 的内存编码本质，理解扫描浮点数时 `Rounded (default)` 与 `Truncated` 两种匹配策略的关键差异。
3. 掌握 **All 多类型联合扫描** 与 **Memory Viewer（内存浏览器）** 的实战方法：利用结构体与数组在内存中 **连续排布（Contiguous Memory）** 的底层规律，在找到某一个物品数量后几秒内定位整个背包/物品栏。
4. 理解结构体内存对齐与填充字节（Alignment & Padding）对十六进制内存阅读的影响，并从软件工程与安全审计视角认识无边界检查引发的 **整数溢出回绕（Integer Overflow / Wraparound）** 风险及加固策略。

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **Value Type** | 数据类型 / 值类型 | 告诉内存扫描器应当以多少字节宽度、以及按整数还是浮点编码规则来解释一段原始二进制内存 |
| **Byte / 2 Bytes / 4 Bytes / 8 Bytes** | 1 / 2 / 4 / 8 字节整型 | 分别对应 C/C++ 中的 `uint8`/`int8`、`uint16`/`int16`、`uint32`/`int32` 与 `uint64`/`int64` 整型变量 |
| **Signed vs. Unsigned Integer** | 有符号与无符号整数 | 同样 1 个字节（8 位），无符号范围为 `0 ~ 255`，有符号（补码）范围为 `-128 ~ 127` |
| **Float / Double** | 单精度 / 双精度浮点数 | 遵循 IEEE 754 标准存储带小数实数的 4 字节（`float`）与 8 字节（`double`）编码格式 |
| **IEEE 754 Standard** | IEEE 754 浮点标准 | 将实数拆分为符号位（Sign）、指数位（Exponent）和尾数位（Mantissa）编码的工业界通用标准 |
| **Little-Endian** | 小端字节序 | x86/x86-64 处理器采用的字节存放顺序：数据的最低有效字节（LSB）存放在较低的内存地址中 |
| **All Scan Type** | 联合全类型扫描 | Cheat Engine 一次同时按多种常见数值类型（默认含 4 Bytes、Float、Double，可自定义）执行扫描的快捷模式 |
| **Rounded (Default) / Truncated** | 四舍五入 / 截断匹配 | 扫描浮点数时因界面只显示整数部分而引入的容差策略：前者匹配 `±0.5`，后者匹配 `[N, N+1)` |
| **Memory Viewer** | 内存浏览器 | 集反汇编视图与底部十六进制原始内存转储（Hex Dump）于一体的核心分析窗口 |
| **Browse this Memory Region** | 浏览此内存区域 | 在地址列表中右键某条目后直接跳转至 Memory Viewer 对应地址的操作，用于观察周边相邻字段 |
| **Contiguous Memory** | 连续内存排布 | 结构体成员与数组元素在虚拟内存中紧邻存放的物理特征，是逆向中“以点带面”发现整组数据的根基 |
| **Struct Alignment & Padding** | 结构体对齐与填充 | 编译器为提高 CPU 访存效率，在较窄字段后自动插入的空白对齐字节（常见为 `0x00`），阅读 Hex Dump 时必须识别 |

---

## 一、为什么你的扫描总是“零结果”？重新认识 Value Types

在上一课（GH102）中，我们全程保持 Cheat Engine 默认的 `4 Bytes` 就顺利找到了单机 RPG 里的金币与 HP。可一旦换一个目标——比如去扫描角色背包里上限 99 的治疗药水数量、或者某款 3D 游戏里平滑扣除的血条——许多学习者立刻会撞上一堵墙：**明明屏幕上清清楚楚写着 `15`，反复输入 `15` → `14` → `13` 却扫出 0 个结果！**

正如原视频 GH103 开篇一针见血指出的原因：**Chances are, you're scanning for the wrong value type!（十有八九是你选错了数据类型！）**

计算机内存本身没有任何“类型概念”，它本质上只是一长串连续的 `0` 和 `1`（按字节编址的原始十六进制数）。到底把连续的几个字节解读成一个整数、一个小数、还是一串英文字符，完全取决于编译该程序时程序员声明的**数据类型（Value Type）**。为了节约内存或满足引擎计算需求，开发者不会把所有变量都粗暴地塞进 `4 Bytes` 整数里：

| Cheat Engine 类型 | 对应 C/C++ 类型 | 占用字节 | 典型取值范围（无符号 / 有符号） | 游戏与桌面程序中的常见用途 |
| :--- | :--- | :---: | :--- | :--- |
| **Byte** | `uint8_t` / `int8_t` | 1 Byte | `0 ~ 255` / `-128 ~ 127` | 背包道具数量（上限 99）、布尔开关（0/1）、角色等级（1~99）、状态标志位 |
| **2 Bytes** | `uint16_t` / `int16_t` | 2 Bytes | `0 ~ 65,535` / `-32,768 ~ 32,767` | RPG 道具 ID、基础属性（力量/敏捷/防御）、中小型 HP/MP（上限 9999） |
| **4 Bytes** | `uint32_t` / `int32_t` | 4 Bytes | `0 ~ 42.9 亿` / `-21.4 亿 ~ +21.4 亿` | 金币、经验值、得分、常规弹药、大多数桌面程序的默认 `int` 计数器 |
| **8 Bytes** | `uint64_t` / `int64_t` | 8 Bytes | 最大约 $1.84 \times 10^{19}$ | 64 位内存指针、超大数值经济系统、高精度时间戳（纳秒/毫秒） |
| **Float** | `float`（IEEE 754 单精度） | 4 Bytes | 有效精度约 6~7 位十进制数 | 3D 坐标（X/Y/Z）、移速/重力、冷却倒计时、现代引擎（Unity/Unreal）常见血量与体力 |
| **Double** | `double`（IEEE 754 双精度） | 8 Bytes | 有效精度约 15~17 位十进制数 | 大世界高精度坐标、部分脚本语言运行时（如 JavaScript/Lua/GameMaker 所有数字默认皆为 Double） |
| **String** | `char[]` / `wchar_t[]` | 变长 | ASCII / UTF-8 / UTF-16 字符序列 | 角色姓名、道具名称、对话文本、配置路径 |
| **All** | 多类型组合 | 混合 | 同时扫描多种内置类型 | **不确定目标类型时的首选兜底方案**（默认涵盖 4 Bytes + Float + Double，可在设置中勾选加入 Byte 与 2 Bytes） |

面对一个陌生目标数值时，你可以按下面的决策树快速选定初始扫描策略：

```mermaid
flowchart LR
    A["观察界面上的目标数值特征"] --> B{"数值是否带有小数 或平滑连续变化"}
    B -- "是 例如计时器 坐标 体力条" --> C["优先选择 Float 若为脚本引擎则选 Double"]
    B -- "否 为离散整数" --> D{"数值上限是否明显较小"}
    D -- "最大不超过 99 或 255" --> E["尝试 Byte 或直接切换 All 包含 1 和 2 Bytes"]
    D -- "最大不超过 9999 或 65535" --> F["尝试 2 Bytes 或 4 Bytes"]
    D -- "可能超过数万 甚至上百万" --> G["优先使用默认 4 Bytes"]
    E --> H["执行 First Scan 与 Next Scan 收敛"]
    F --> H
    G --> H
    C --> H
    H --> I{"是否成功收敛出候选地址"}
    I -- "否 零结果" --> J["切换 Value Type 为 All 并勾选所有常见类型重扫"]
    I -- "是" --> K["加入地址列表并右键 Browse this memory region"]
```

---

## 二、字节级透视：小端序与 IEEE 754 浮点数编码的真相

为什么用 `4 Bytes` 去扫一个 `1 Byte` 存着的药水数量，或者去扫一个 `Float` 存着的血量，会彻底一无所获？把内存放大到**原始十六进制字节（Raw Hex Bytes）**层面，谜底立刻揭晓。

### 1. 小端序（Little-Endian）与紧邻字段的“串联干扰”

在主流 x86 / x86-64（Intel/AMD）计算机上，所有多字节数值都采用 **小端序（Little-Endian）** 存放——低位字节在前（低地址），高位字节在后（高地址）。例如十六进制数 `0x000030D4`（十进制 `12500`）在 4 个连续内存字节里是倒着放的：`D4 30 00 00`。

现在设想某个 RPG 角色结构体在内存中把两个紧挨着的字段放在一起：
- `+0x00`（`1 Byte`）：治疗药水数量 = `99`（十六进制 `0x63`）
- `+0x01`（`1 Byte`）：编译器对齐填充字节 = `0x00`
- `+0x02`（`2 Bytes`）：角色等级 = `99`（十六进制 `0x0063`，小端序 `63 00`）

这段 4 字节内存的原始内容是：`63 00 63 00`。如果你坚持用默认的 `4 Bytes` 去扫描十进制 `99`（即寻找 `63 00 00 00`），扫描器把这 4 个字节拼在一起读成了 `0x00630063`（十进制 `6,488,163`），与 `99` 差了十万八千里，自然直接漏掉！更常见的是相邻字节根本不是 `00`，而是下一个道具的 ID 或其他状态值，导致 4 字节读取结果完全面目全非。

### 2. 整数 `100` vs 浮点数 `100.0f`：完全不同的二进制世界

再对比整数 `100` 与单精度浮点数 `100.0f` 在内存中的真实字节：
- **4 Bytes 整数 `100`**：十六进制为 `0x00000064`，小端序字节流为 **`64 00 00 00`**。
- **Float 浮点数 `100.0f`**：按照 IEEE 754 单精度格式（1 位符号位 + 8 位阶码偏移 127 + 23 位尾数），$100 = 1.5625 \times 2^6$，符号位 `0`，阶码 `127 + 6 = 133 = 0x85`，尾数小数部分编码后合并为 `0x42C80000`，小端序字节流为 **`00 00 C8 42`**！

你会发现 `00 00 C8 42` 里连半个 `64` 的影子都没有——若把它当 `4 Bytes` 整数读，它等于 `1,120,403,456`！这就是为什么一旦某款游戏引擎把血量存成 `float`，你用默认 `4 Bytes` 扫到天荒地老也找不到它。

### 3. 浮点扫描的隐藏开关：`Rounded (default)` vs `Truncated`

很多游戏在内存里用 `float` 精确计算血量（比如 `99.80f`），但在 UI 血条旁为了美观只显示整数 `99`。当你在 Cheat Engine 中把 `Value Type` 切换为 `Float` 或 `Double` 时，界面上会出现三个关键单选按钮：
- **`Rounded (default)`（默认四舍五入匹配）**：当你输入 `99` 时，Cheat Engine 实际搜索的是落在区间 `[98.5, 99.5)` 内的浮点数。因此它能命中 `99.45f`，但会**漏掉** `99.80f`（因为 `99.80` 四舍五入后是 `100`）！
- **`Truncated`（截断小数匹配）**：对应程序中直接强转 `(int)hp` 或 `floor(hp)` 的常见 UI 渲染做法。当你输入 `99` 时，搜索区间为 `[99.0, 100.0)`，于是无论是 `99.45f` 还是 `99.80f` 都能一次命中。
- **`Rounded (extreme)`**：放宽容差至 `[98.0, 100.0)`，适合 UI 存在特殊向上/向下取整时兜底。

### 4. 配置并使用 `All` 多类型同时扫描

原视频 GH103 重点演示了如何把下拉框中的 `Value Type` 改为 **`All`** 来同时扫描多种类型。需要注意一个非常实用的配置细节：打开 Cheat Engine 顶部菜单 **`Edit → Settings → Scan Settings`**，在底部可以勾选 **`"All" type includes`** 所涵盖的子类型。默认安装下 `All` 可能只包含 `4 Bytes`、`Float` 和 `Double`；如果你正在分析老式 RPG 或紧凑背包结构，务必把 **`1 Byte`** 和 **`2 Bytes`** 也勾选进去（同时保持 `Fast Scan` 开启以平衡速度）。

> [!TIP]
> **逆向视角衔接**：当你从动态内存扫描进阶到静态反汇编（IDA Pro / Ghidra）或动态调试（x64dbg）时，汇编指令本身就会直接“招供”目标变量的真实 Value Type：
> - 看到 `movzx eax, byte ptr [rbx+2]`（零扩展读取 1 字节）或 `dec byte ptr [rcx]`，立刻确定该字段是 **`1 Byte`**；
> - 看到 `movzx eax, word ptr [rbx]`（读取 2 字节），确定它是 **`2 Bytes`**；
> - 看到 `movss xmm0, dword ptr [rsi+10h]` / `subss xmm0, xmm1`（SSE 标量单精度浮点指令），说明目标百分百是 **`Float`**；若是 `movsd` / `subsd`，则是 **`Double`**。

---

## 三、Memory Viewer 实战思维：十秒定位整个物品栏的底层秘密

原视频 GH103 中最具启发性的技巧，莫过于演示“**如何不靠再次扫描，十秒内把背包里的所有道具全部找出来**”。背后的计算机科学原理极其朴素，却堪称逆向工程师的“透视眼”——**数据局部性与连续内存排布（Contiguous Memory Layout）**。

在 C/C++ 编写的游戏或桌面程序中，开发者绝不会把背包里的 64 种道具零散地 `malloc` 到 64 个天南地北的内存地址里，而是会定义一个结构体数组或平行数组：
- **结构体数组（Array of Structs, AoS）**：例如 `struct ItemSlot bag[64]`，每个槽位紧挨着存放 `{ item_id, quantity }`；
- **平行数组（Struct of Arrays, SoA）**：例如 `uint16_t item_ids[64]` 紧接着 `uint8_t item_counts[64]`。

无论采用哪种排布，只要你通过一次扫描精准定位到了**第 1 个道具（比如治疗药水）的内存地址**，在 Cheat Engine 的地址列表中右键该条目，选择 **`Browse this memory region`**（快捷键 `Ctrl+B`），就会打开 **Memory Viewer（内存浏览器）**。窗口上半部分是反汇编区，**下半部分正是以该地址为起点的实时十六进制内存视图（Hex Dump）**！

下面这张精确对齐的 Memory Viewer 底部视图模拟了连续排布的 4 个 RPG 背包槽位（每个槽位 4 字节：`2 Bytes item_id` + `1 Byte quantity` + `1 Byte padding`）：

```text
Memory Viewer 底部十六进制视图（模拟 16 字节/行，右键可切换 Display Type）
==================================================================================
地址偏移   |  00 01 02 03   04 05 06 07    08 09 0A 0B   0C 0D 0E 0F  | ASCII 预览
-----------+----------------------------------------------------------+-----------
+0x0000    | [01 00][0F]00 [02 00][08]00  [05 00][03]00 [09 00][14]00 | ............
              ^^^^^  ^^     ^^^^^  ^^      ^^^^^  ^^     ^^^^^  ^^
              槽位0  数量   槽位1  数量    槽位2  数量   槽位3  数量
              ID=1   =15    ID=2   =8      ID=5   =3     ID=9   =20
              (药水)        (魔药)         (羽毛)        (解毒剂)
==================================================================================
观察规律（步长 Stride = 4 字节）：
  - 在游戏中使用 1 瓶魔力药水，地址 +0x06 处的字节会瞬间变红闪烁，从 08 变成 07！
  - 其余数十个道具槽位沿着 +0x10、+0x14、+0x18 ... 整齐排列，无需再做任何扫描！
```

### 在 Memory Viewer 中的三个高效技巧

1. **实时变红高亮（Live Change Highlighting）**：打开 Memory Viewer 后不要关闭它，切回本地测试程序触发一次道具消耗或属性变化，Memory Viewer 中**刚刚被改写的字节会自动标红高亮**，让你像看实时心电图一样锁定目标字段偏移。
2. **切换显示格式（Display Type）**：在底部十六进制区域右键 → **`Display Type`**，你可以把默认的 `Byte hex` 一键切换为 `2 Byte decimal`、`4 Byte decimal` 或 `Float`。如果你怀疑附近存的是浮点数坐标或 2 字节属性，切换后数字瞬间变得清晰可读。
3. **直接双击或键入修改，或一键加入地址列表**：在底部选中某一个字节直接输入新值（注意输入的是**十六进制**），或者右键该字节选择 **`Add this address to the list`**，即可将其精准归档到主界面的 Address List 中。

> [!WARNING]
> **常见坑点与避坑指南**：
> 1. **Hex（十六进制）与 Dec（十进制）混淆事故**：在 Memory Viewer 底部默认视图下直接敲键盘改字节，输入的永远是**十六进制**！如果你想把药水数量改成十进制 `99`，应该输入 **`63`**（$6 \times 16 + 3 = 99$）；如果误输入了 `99`，实际写入的是十进制 `153`，超出界面上限可能导致渲染异常或逻辑报错。
> 2. **切勿随意涂抹不明邻近字节（踩坏指针会瞬间崩溃）**：结构体中常常在普通整数旁边紧挨着 4/8 字节的对象指针（Pointer）或虚函数表指针（vtable）。如果你没看清边界就随手把未知字节改成 `FF`，程序下一帧解引用该野指针会立刻触发访问违规崩溃（Access Violation / Segmentation Fault）。
> 3. **小端序多字节修改切记字节反转**：想把一个 2 字节字段改成十进制 `999`（十六进制 `0x03E7`），在 Memory Viewer 的按字节视图中必须依次写入低字节 `E7` 和高字节 `03`（即 `E7 03`）；如果写成 `03 E7`，实际代表的数值会变成 `0xE703 = 59,139`！更稳妥的做法是右键将其加入 Address List，再用十进制安全修改。

---

## 四、本地可复现教学实验：多类型编码验证与连续背包 Dump

下面我们用两段完全无害、零外部依赖的本地教学程序（C + Python），亲手在终端验证小端序字节排布、IEEE 754 编码、结构体对齐 Padding、整数溢出回绕以及 `4 Bytes` vs `All`（`Rounded` / `Truncated`）扫描差异。

### 实验 1：C 语言观察多类型原始字节、结构体对齐与 1 字节回绕

```c
// 文件名：value_types_lab.c（本地内存数据类型与结构体排布教学程序）
#include <stdio.h>
#include <stdint.h>
#include <stddef.h>
#include <string.h>

/* 以十六进制形式按字节打印任意内存块（低地址到高地址） */
static void dump_bytes(const char *label, const void *ptr, size_t size) {
    const uint8_t *b = (const uint8_t *)ptr;
    printf("  %-18s (%zu 字节): ", label, size);
    for (size_t i = 0; i < size; i++) {
        printf("%02X ", b[i]);
    }
    printf("\n");
}

/* 模拟 RPG 背包中的单个道具槽位结构体 */
typedef struct {
    uint16_t item_id;   /* 2 字节：道具编号（如 0x0001 = 治疗药水） */
    uint8_t  quantity;  /* 1 字节：持有数量（0~255，RPG 常见上限 99） */
    /* 注意：编译器会在末尾自动插入 1 字节对齐填充（Padding），使结构体总大小为 4 字节 */
} InventorySlot;

int main(void) {
    /* 1. 同一逻辑数字 100 在不同 Value Type 下的原始字节编码对比 */
    uint8_t  v_u8   = 100;
    uint16_t v_u16  = 100;
    int32_t  v_i32  = 100;
    int64_t  v_i64  = 100;
    float    v_f32  = 100.0f;
    double   v_f64  = 100.0;
    float    v_hp   = 99.45f; /* 界面取整显示为 99，但实际内存是浮点数 */

    printf("=== [1] 数值 100 在小端序（Little-Endian）内存中的原始字节 ===\n");
    dump_bytes("1 Byte (uint8)",   &v_u8,  sizeof(v_u8));
    dump_bytes("2 Bytes (uint16)", &v_u16, sizeof(v_u16));
    dump_bytes("4 Bytes (int32)",  &v_i32, sizeof(v_i32));
    dump_bytes("8 Bytes (int64)",  &v_i64, sizeof(v_i64));
    dump_bytes("Float (100.0f)",   &v_f32, sizeof(v_f32));
    dump_bytes("Double (100.0)",   &v_f64, sizeof(v_f64));
    dump_bytes("Float (99.45f)",   &v_hp,  sizeof(v_hp));

    /* 2. 模拟连续排布的 RPG 背包数组（Memory Viewer 视角） */
    InventorySlot bag[4] = {0}; /* 先全清零，避免 Padding 字节出现未初始化垃圾值 */
    bag[0].item_id = 0x0001; bag[0].quantity = 15;  /* 0x0F: 治疗药水 x15 */
    bag[1].item_id = 0x0002; bag[1].quantity = 8;   /* 0x08: 魔力药水 x8  */
    bag[2].item_id = 0x0005; bag[2].quantity = 3;   /* 0x03: 凤凰羽毛 x3  */
    bag[3].item_id = 0x0009; bag[3].quantity = 20;  /* 0x14: 解毒剂   x20 */

    printf("\n=== [2] 结构体对齐与背包数组 Memory Viewer 风格转储 ===\n");
    printf("  sizeof(InventorySlot)   = %zu 字节\n", sizeof(InventorySlot));
    printf("  offsetof(item_id)       = %zu 字节\n", offsetof(InventorySlot, item_id));
    printf("  offsetof(quantity)      = %zu 字节\n", offsetof(InventorySlot, quantity));

    const uint8_t *raw = (const uint8_t *)bag;
    printf("\n  Offset  | 00 01 02 03 04 05 06 07  08 09 0A 0B 0C 0D 0E 0F\n");
    printf("  --------+-------------------------------------------------\n");
    printf("  +0x0000 | ");
    for (size_t i = 0; i < sizeof(bag); i++) {
        printf("%02X ", raw[i]);
        if (i == 7) {
            printf(" ");
        }
    }
    printf("\n");

    /* 3. 演示 uint8_t 整数溢出回绕风险（安全边界教训） */
    uint8_t potion_cnt = 255;
    uint8_t after_pickup = (uint8_t)(potion_cnt + 1);
    printf("\n=== [3] 无边界校验导致的 1 字节无符号整数回绕 ===\n");
    printf("  拾取前 uint8_t 数量: %u (0x%02X) -> +1 后回绕为: %u (0x%02X)\n",
           potion_cnt, potion_cnt, after_pickup, after_pickup);
    return 0;
}
```

编译并运行：

```bash
gcc -Wall -Wextra -O0 value_types_lab.c -o value_types_lab && ./value_types_lab
```

本地实测输出如下：

```text
=== [1] 数值 100 在小端序（Little-Endian）内存中的原始字节 ===
  1 Byte (uint8)     (1 字节): 64 
  2 Bytes (uint16)   (2 字节): 64 00 
  4 Bytes (int32)    (4 字节): 64 00 00 00 
  8 Bytes (int64)    (8 字节): 64 00 00 00 00 00 00 00 
  Float (100.0f)     (4 字节): 00 00 C8 42 
  Double (100.0)     (8 字节): 00 00 00 00 00 00 59 40 
  Float (99.45f)     (4 字节): 66 E6 C6 42 

=== [2] 结构体对齐与背包数组 Memory Viewer 风格转储 ===
  sizeof(InventorySlot)   = 4 字节
  offsetof(item_id)       = 0 字节
  offsetof(quantity)      = 2 字节

  Offset  | 00 01 02 03 04 05 06 07  08 09 0A 0B 0C 0D 0E 0F
  --------+-------------------------------------------------
  +0x0000 | 01 00 0F 00 02 00 08 00  05 00 03 00 09 00 14 00 

=== [3] 无边界校验导致的 1 字节无符号整数回绕 ===
  拾取前 uint8_t 数量: 255 (0xFF) -> +1 后回绕为: 0 (0x00)
```

请注意第 `[2]` 部分的输出：`InventorySlot` 明明只定义了 `2 + 1 = 3` 字节字段，但 `sizeof(InventorySlot)` 却是 **`4` 字节**！因为 `item_id` 要求 2 字节自然对齐，编译器在每个槽位末尾悄悄补了 1 字节 `00`（`+0x03`、`+0x07`、`+0x0B`、`+0x0F`）。在 Memory Viewer 中看结构体数组时，能一眼认出规律性的 Padding 字节，是区分入门者与资深逆向工程师的分水岭。

### 实验 2：Python 复现 `4 Bytes` 漏检、`All` 联合扫描与浮点 `Rounded` vs `Truncated`

```python
# 文件名：type_scanner_demo.py（演示多数据类型联合扫描与浮点匹配策略差异）
import math
import struct

# 构造一段 32 字节的模拟角色状态内存区（小端序），混用不同数据类型：
#   +0x00 (1 Byte)  : 药水数量 = 99 (uint8)
#   +0x01 (1 Byte)  : 填充字节 = 0
#   +0x02 (2 Bytes) : 角色等级 = 99 (uint16)
#   +0x04 (4 Bytes) : 金币余额 = 12500 (int32)
#   +0x08 (4 Bytes) : 平滑血量 = 99.45f (float，界面取整显示为 99)
#   +0x0C (4 Bytes) : 暴击进度 = 99.80f (float，界面截断显示为 99，但四舍五入为 100)
#   +0x10 (8 Bytes) : 计时器   = 99.0 (double)
#   +0x18 (8 Bytes) : 保留零填充
mem = bytearray(32)
struct.pack_into("<BBHi", mem, 0x00, 99, 0, 99, 12500)
struct.pack_into("<ff",   mem, 0x08, 99.45, 99.80)
struct.pack_into("<d",    mem, 0x10, 99.0)

def scan_exact_4bytes(buf: bytes, target: int) -> list[int]:
    """仅以默认的 4 Bytes (int32) 对齐扫描"""
    hits = []
    for off in range(0, len(buf) - 3, 4):
        if struct.unpack_from("<i", buf, off)[0] == target:
            hits.append(off)
    return hits

def scan_all_types(buf: bytes, target: int, float_mode: str = "rounded") -> list[tuple[str, str, str]]:
    """
    模拟 Cheat Engine 的 Value Type = All 多类型联合扫描：
    同时检测 1/2/4 Bytes 整数、Float（支持 rounded/truncated）和 Double。
    """
    results = []

    # 1. Byte (1 字节步长)
    for off in range(0, len(buf)):
        if buf[off] == target:
            results.append((f"+0x{off:02X}", "1 Byte (uint8)", str(buf[off])))

    # 2. 2 Bytes (2 字节对齐步长)
    for off in range(0, len(buf) - 1, 2):
        val = struct.unpack_from("<H", buf, off)[0]
        if val == target:
            results.append((f"+0x{off:02X}", "2 Bytes (uint16)", str(val)))

    # 3. 4 Bytes (4 字节对齐步长)
    for off in range(0, len(buf) - 3, 4):
        val = struct.unpack_from("<i", buf, off)[0]
        if val == target:
            results.append((f"+0x{off:02X}", "4 Bytes (int32)", str(val)))

    # 4. Float (4 字节对齐，模拟 CE 的 Rounded vs Truncated 选项)
    for off in range(0, len(buf) - 3, 4):
        val = struct.unpack_from("<f", buf, off)[0]
        if math.isnan(val) or math.isinf(val):
            continue
        if float_mode == "rounded":
            # Rounded (default): 目标值 target 匹配 [target - 0.5, target + 0.5)
            matched = (target - 0.5 <= val < target + 0.5)
        else:
            # Truncated: 截断小数后等于 target，即匹配 [target, target + 1.0)
            matched = (target <= val < target + 1.0)
        if matched:
            results.append((f"+0x{off:02X}", f"Float ({float_mode})", f"{val:.2f}"))

    # 5. Double (4 字节对齐扫描，兼容常见 32/64 位结构体布局)
    for off in range(0, len(buf) - 7, 4):
        val = struct.unpack_from("<d", buf, off)[0]
        if math.isnan(val) or math.isinf(val):
            continue
        if abs(val - target) < 0.5:
            results.append((f"+0x{off:02X}", "Double", f"{val:.2f}"))

    return results

print("原始 32 字节内存 (Hex):", " ".join(f"{b:02X}" for b in mem))
print("\n[1] 仅用默认 4 Bytes 扫描 target=99:")
print("    命中结果:", scan_exact_4bytes(mem, 99))

print("\n[2] 使用 All 扫描 target=99 (Float=Rounded 默认模式):")
for row in scan_all_types(mem, 99, float_mode="rounded"):
    print("   ", row)

print("\n[3] 使用 All 扫描 target=99 (Float=Truncated 截断模式):")
for row in scan_all_types(mem, 99, float_mode="truncated"):
    print("   ", row)
```

运行 `python3 type_scanner_demo.py` 的本地实测输出如下：

```text
原始 32 字节内存 (Hex): 63 00 63 00 D4 30 00 00 66 E6 C6 42 9A 99 C7 42 00 00 00 00 00 C0 58 40 00 00 00 00 00 00 00 00

[1] 仅用默认 4 Bytes 扫描 target=99:
    命中结果: []

[2] 使用 All 扫描 target=99 (Float=Rounded 默认模式):
    ('+0x00', '1 Byte (uint8)', '99')
    ('+0x02', '1 Byte (uint8)', '99')
    ('+0x00', '2 Bytes (uint16)', '99')
    ('+0x02', '2 Bytes (uint16)', '99')
    ('+0x08', 'Float (rounded)', '99.45')
    ('+0x10', 'Double', '99.00')

[3] 使用 All 扫描 target=99 (Float=Truncated 截断模式):
    ('+0x00', '1 Byte (uint8)', '99')
    ('+0x02', '1 Byte (uint8)', '99')
    ('+0x00', '2 Bytes (uint16)', '99')
    ('+0x02', '2 Bytes (uint16)', '99')
    ('+0x08', 'Float (truncated)', '99.45')
    ('+0x0C', 'Float (truncated)', '99.80')
    ('+0x10', 'Double', '99.00')
```

从输出中可以一口气看透三个在真实操作 Cheat Engine 时最常困惑的现象：
1. **为什么默认 `4 Bytes` 扫出空列表 `[]`**：内存中明明放了五个值为 `99`（或 `99.x`）的变量，但没有一个是 `4 Bytes` 整数，且前两个短整型拼成的 `63 00 63 00` 在 4 字节视角下变成了 `6488163`。
2. **为什么 `All` 扫描会在同一个地址 `+0x00` 同时报出 `1 Byte` 和 `2 Bytes`**：因为 `+0x00` 处的两字节是 `63 00`，单看首字节是 `99`，当小端序两字节读依然是 `99`！遇到这种重叠命中，只需继续观察数值超过 `255` 时的变化，或打开 Memory Viewer 确认下一字节究竟是高位字节还是 Padding 即可判定真实宽度。
3. **为什么 `Truncated` 模式多命中的 `+0x0C`（`99.80`）在 `Rounded` 模式下隐身了**：当你扫描带有隐藏小数的 UI 数值且 `Rounded` 扫不到时，切到 `Truncated` 或下一课的“区间扫描（Value between）”往往立竿见影。

---

## 五、软件安全与防御视角：类型边界、溢出漏洞与结构体审计

从软件安全工程与蓝队审计视角回看本课知识，数据类型误用与缺乏边界保护不仅是游戏逻辑 Bug 的温床，更是现实世界软件漏洞的重要成因：

1. **整数溢出与符号混用缺陷（Integer Overflow & Signedness Bug）**：
   - 如实验 1 第 `[3]` 部分所示，若程序用 `uint8_t` 记录道具数量却未做上限钳制（Clamping，如 `if (cnt < MAX_STACK) cnt++`），当数量达到 `255` 再拾取 1 个时就会直接回绕（Wraparound）归零；
   - 更危险的是**有符号/无符号混用**：若物品数量是 `int16_t` 且校验仅写了 `if (qty <= 99)` 而漏掉了 `qty >= 0`，一旦数值在异常情况下变成负数（例如写入 `0xFFFF = -1`），扣除逻辑 `total_cost = price * qty` 反而可能计算出负费用，进而演变成严重的业务逻辑漏洞！因此服务端和客户端均应显式检查上下界 `[MIN, MAX]` 并采用饱和算术（Saturating Arithmetic）。
2. **连续结构体布局的防御与审计意义**：
   - 正因为连续内存排布让相邻数据很容易被“一锅端”，安全敏感的客户端或反作弊模块会对关键状态结构体实施**结构完整性校验（如 CRC32 / HMAC 摘要校验）**，并把敏感逻辑字段与高频刷新字段分离到不同的堆对象中，或在联机场景下将背包增减与道具 ID 合法性完全收归服务端校验。

> [!TIP]
> **逆向视角衔接**：今天你在 Memory Viewer 中凭肉眼找出的“每 4 字节重复一次 `[item_id(2B)][quantity(1B)][pad(1B)]`”，正是未来使用 **ReClass.NET**、**Cheat Engine Dissect Data/Structures** 与 **Ghidra Struct Editor** 还原大型 C++ 引擎类对象（如 `PlayerEntity`、`InventoryManager`）的底层核心思维——**先锚定一个已知字段，再按对齐步长向高低地址双向推演相邻成员的数据类型与含义**。

---

## 课后动手小练习

### 练习 1：手动解码小端序与识别结构体步长
假设你在某个本地单机测试程序的 Memory Viewer 中看到以下 16 字节连续内存（已知它是一个 2 元素结构体数组，每个结构体包含 1 个 2 字节 ID、1 个 2 字节数量和 1 个 4 字节单价）：

```text
+0x0000: 0A 00 63 00 F4 01 00 00  0B 00 05 00 E8 03 00 00
```

请不借助代码，手动计算两个元素的 `item_id`、`quantity` 和 `price` 各自的十进制数值，并指出结构体的步长（Stride）是多少字节。

<details>
<summary>点击查看参考答案与解析</summary>

每个结构体占 `2 + 2 + 4 = 8` 字节，因此步长 **Stride = 8 字节**：

- **元素 0（`+0x0000 ~ +0x0007`）**：
  - `item_id`（`0A 00`）→ 小端序还原为 `0x000A` = **`10`**
  - `quantity`（`63 00`）→ 小端序还原为 `0x0063` = **`99`**
  - `price`（`F4 01 00 00`）→ 小端序还原为 `0x000001F4` = $1 \times 256 + 15 \times 16 + 4 =$ **`500`**
- **元素 1（`+0x0008 ~ +0x000F`）**：
  - `item_id`（`0B 00`）→ 小端序还原为 `0x000B` = **`11`**
  - `quantity`（`05 00`）→ 小端序还原为 `0x0005` = **`5`**
  - `price`（`E8 03 00 00`）→ 小端序还原为 `0x000003E8` = $3 \times 256 + 14 \times 16 + 8 =$ **`1000`**

</details>

### 练习 2：理解 `All` 扫描里的浮点失配问题
假设某单机靶标的角色耐力值在内存中以 `Float` 存储，当前精确值为 `42.90f`，但游戏 UI 通过 `(int)stamina` 截断后在屏幕上显示为 `42`。如果你在 Cheat Engine 中选择 `Value Type = Float`、保持默认 `Rounded (default)` 并输入 `42` 扫描，能扫到它吗？为什么？应该如何调整扫描选项？

<details>
<summary>点击查看参考答案与解析</summary>

**不能扫到。**

- **原因**：`Rounded (default)` 模式按四舍五入规则匹配，输入 `42` 时实际扫描区间为 `[41.5, 42.5)`；而 `42.90f` 四舍五入后等于 `43`，落在了匹配区间之外。
- **正确做法（任选其一）**：
  1. 在 Float 扫描设置中将单选框切换为 **`Truncated`（截断）**，此时输入 `42` 会匹配 `[42.0, 43.0)`，即可精准命中 `42.90f`；
  2. 将 `Scan Type` 改为 **`Value between...`（区间扫描）**，直接搜索 `42` 到 `43` 之间的浮点数（这一思路将在下一课 GH104 深入展开）。

</details>

### 练习 3：修改 `value_types_lab.c` 观察结构体字段顺序对内存大小的影响
在本文实验 1 的 `value_types_lab.c` 中，新建一个仅包含 `quantity`、`price` 和 `is_locked` 三个字段的测试结构体，对比以下两种成员定义顺序在 `sizeof` 上分别占用多少字节，并说明为什么在逆向还原结构体时要注意字段对齐：
- 方案 A：`uint8_t quantity; uint32_t price; uint8_t is_locked;`
- 方案 B：`uint32_t price; uint8_t quantity; uint8_t is_locked;`

<details>
<summary>点击查看参考答案与解析</summary>

在标准的 x86-64 GCC/MSVC 默认对齐规则（4 字节成员按 4 字节对齐，结构体总大小为最大成员对齐值的整数倍）下：

- **方案 A 占 `12` 字节**：
  - `quantity` 占偏移 `0`（1 字节），为了令 `price` 落在 4 的倍数偏移上，编译器在偏移 `1~3` 插入 **3 字节 Padding**；
  - `price` 占偏移 `4~7`（4 字节）；
  - `is_locked` 占偏移 `8`（1 字节），为保证结构体数组连续对齐，末尾在偏移 `9~11` 再补 **3 字节 Padding**。
- **方案 B 仅占 `8` 字节**：
  - `price` 占偏移 `0~3`（4 字节）；
  - `quantity` 占偏移 `4`（1 字节），`is_locked` 紧接在偏移 `5`（1 字节）；
  - 末尾仅补 **2 字节 Padding**（偏移 `6~7`）。

**逆向启示**：在 Memory Viewer 中观察连续字节时，看到 `00 00 00` 并不一定意味着“那里存着三个值为 0 的布尔变量”，极有可能是为了对齐后面的 4 字节 `int`/`float` 而产生的编译器填充洞（Padding Hole）。

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[Cheat Engine 101：首个进程内存扫描与数值锁定实战](./03-cheat-engine-101-hack-your-first-game-in-minutes.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[扫描“不可见”与难以捉摸的数值](./05-ultimate-cheat-engine-tutorial-scanning-for-elusive-values.md)

# 拆解《宝可梦红》Game Boy 存档：银行切换、自定义编码与校验和逆向（Dissecting Pokémon Red Savegame）

> 📍 **当前位置**：[首页](../../../README.md) › [🧭 通关向导](../../../LEARNING-PATH.md) › [阶段 5](../../README.md) › [方向目录](../README.md) › [5.5.2 Game Boy 底层 ROM 与硬件机制（8 集）](./README.md) › 第 2 / 8 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [阶段 5：细分方向进阶（6 大方向全深度展开）](../../README.md) |
> | **所属课程** | [5.5.2 stacksmashing — Game Boy Hacking](./README.md)（第 2 / 8 课） |
> | **原视频直达** | [Dissecting Pokemon Red Savegame](https://www.youtube.com/watch?v=VVbRe7wr3G4&list=PLniOzp3l9V82onKsktyyKlIenAAUj45Mk&index=2)（作者：LiveOverflow，收录于 stacksmashing Game Boy Hacking 系列） |
> | **时长 / 章节范围** | 12:56（完整涵盖 `00:00 Exploring the Pokémon Red save data` 至 `11:13 Enabling and disabling external cartridge RAM` 共 12 个章节） |
> | **前置知识** | 第 1 课 Game Boy 地址/数据总线基础，掌握十六进制、位运算与基础 Python 字节操作 |
> | **资料溯源与严谨度标注** | 基于本集原视频元数据与对应核心逆向技术原理编写，原样本逐帧细节与偏移请对照原视频；MBC3 控制器寄存器与第一世代存档结构参照 GBDev（Pan Docs）及 Bulbapedia 公开技术资料，文内教学存档合成、差分分析与校验和修复脚本均已在本地复现 |

---

## 本节学习目标

学完本课，你将能够：

1. 清晰描绘 Game Boy 的 **64 KiB 统一地址空间地图**，精准定位 `0xA000–0xBFFF` 外部卡带 RAM 窗口在硬件与模拟器（如 **SameBoy**）中的映射位置。
2. 透彻理解 **电池供电 SRAM（Battery-Backed RAM）** 与 **MBC 内存银行切换（Bank Switching）** 机制，能熟练在 `.sav` 线性文件偏移与 `(RAM Bank, CPU 地址)` 之间进行双向换算。
3. 掌握逆向未知二进制数据格式的通用王牌方法——**单变量差分分析（Differential Analysis）**，并能借助 `xxd + diff` 或 Python 脚本快速锁定关键状态字段。
4. 识别老式嵌入式与游戏固件中的两大常见编码陷阱：**自定义非 ASCII 字符集（以 `0x50` 为终止符）** 与 **压缩 BCD 十进制数值编码**。
5. 完整推演并编写 Python 脚本验证和修复《宝可梦红》主存档区的 **8 位按位取反累加校验和（`0x3523`）**，同时理解 **MBC3 SRAM 开关锁（`0x0A` / `0x00`）** 的硬件保护设计以及“错误检测 vs 防篡改认证”的现代安全界限。

---

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **Memory Map** | 内存地址映射图 | CPU 将 16 位地址空间（`0x0000–0xFFFF`）划分给 ROM、VRAM、外部 RAM、WRAM 与 I/O 寄存器的固定规划 |
| **SameBoy** | 高精度 Game Boy 开源模拟器 | 具备硬件级精确时序与强大内置调试器的模拟器，非常适合在动态分析时查看实时内存与导出 `.sav` 文件 |
| **Battery-Backed SRAM** | 电池供电静态随机存储器 | 焊接在卡带 PCB 上、由 3V 纽扣电池持续供电的 32 KiB SRAM 芯片，用于在主机断电后持久保存游戏进度 |
| **MBC (Memory Bank Controller)** | 内存银行控制器 | 位于卡带上的专用硬件映射芯片（《宝可梦红》使用 **MBC3**），拦截对 ROM 地址空间的写操作来切换 ROM/RAM Bank |
| **Bank Switching** | 内存银行切换（分页映射） | 将大容量外部 ROM 或 32 KiB SRAM 切分为固定大小的“页（Bank）”，按需动态映射进 CPU 有限的地址窗口中 |
| **`.sav` File** | 存档镜像文件 | 模拟器或烧录器对卡带 32 KiB 电池供电 SRAM 的原始线性转储（Raw Dump），共 `0x8000`（32,768）字节 |
| **Differential Analysis** | 差分分析 | 仅改变单一操作变量并抓取前后两份二进制快照做逐字节比对，从而零源码锁定未知数据结构偏移的通用逆向技术 |
| **Custom Character Encoding** | 自定义字符编码 | 脱离标准 ASCII 的专用字库映射表；宝可梦第一世代将 `'A'` 映射为 `0x80`、空格为 `0x7F`、字符串结束符为 `0x50` |
| **BCD (Binary-Coded Decimal)** | 二进制编码十进制 | 用每 4 比特（一个十六进制数字）直接表示 1 位十进制数字（0–9），如十进制 `3000` 存为 `0x00 0x30 0x00` |
| **Bitmask** | 位掩码 | 用单个字节中的 8 个独立比特分别表示 8 个开关状态，如 `0x2602` 用 1 字节完整记录 8 枚道馆徽章的获取情况 |
| **One's Complement Checksum** | 按位取反校验和 | 将指定区间内所有字节无符号累加后取低 8 位再按位取反（`~sum & 0xFF`），用于检测电池掉电或数据损坏 |
| **RAM Enable Register** | 外部 RAM 使能锁寄存器 | MBC 映射在 `0x0000–0x1FFF` 的写控制区，仅写入 `0x0A` 才解锁 SRAM 读写，写入 `0x00` 立刻上锁防止掉电误写 |

---

## 一、Game Boy 64 KiB 内存地图与 SameBoy 视角（00:00 – 01:46）

上一课我们搞懂了 Game Boy 开机如何校验卡带 ROM 的头部；本课由著名安全研究者 **LiveOverflow** 带队，将镜头转向另一个迷人的硬件与二进制数据结构逆向课题：**卡带里持久化的游戏存档（`.sav`）到底是怎么工作的？**

要读懂一份 `.sav` 文件，第一步永远是先看目标架构的 **Memory Map（内存映射图）**。Game Boy 的 Sharp LR35902 处理器拥有 **16 位地址总线**，这意味着 CPU 同一时刻最多只能直接寻址 $2^{16} = 65,536$ 字节（`64 KiB`，地址范围 `0x0000–0xFFFF`）。这 64 KiB 被硬性切分为以下功能区：

```text
CPU 地址范围      容量       区域名称                  物理所在位置与用途
----------------------------------------------------------------------------------------
0x0000 - 0x3FFF   16 KiB    ROM Bank 00 (固定区)       卡带 ROM 芯片（不可切走的核心代码）
0x4000 - 0x7FFF   16 KiB    ROM Bank 01..NN (可切换)   卡带 ROM 芯片（由 MBC 动态映射）
0x8000 - 0x9FFF    8 KiB    VRAM (显存)                主机内部（图块与背景映射）
0xA000 - 0xBFFF    8 KiB    External RAM (外部卡带RAM) ★ 卡带 SRAM 芯片（电池供电存档窗口！）
0xC000 - 0xDFFF    8 KiB    WRAM (主机工作内存)        主机内部（运行时变量，断电即清空）
0xE000 - 0xFDFF    7.5 KiB  Echo RAM                   WRAM 镜像（硬件保留，禁止使用）
0xFE00 - 0xFE9F  160 B      OAM (精灵属性表)           主机内部（活动角色坐标与图块号）
0xFF00 - 0xFF7F  128 B      Hardware I/O Registers     按键、LCD、音频、定时器与 0xFF50 寄存器
0xFF80 - 0xFFFE  127 B      HRAM (高速栈/临时内存)     主机 CPU 内部高速 RAM
0xFFFF             1 B      IE (中断使能寄存器)        控制 VBlank/串口等硬件中断开关
----------------------------------------------------------------------------------------
```

在 `00:46` 章节中，原视频展示了在开源高精度模拟器 **SameBoy** 中打开内存监视器（Memory Viewer）的过程：你可以清楚看到主机内部 `0xC000–0xDFFF`（WRAM）存放着游戏运行时的动态状态（角色坐标、战斗血量等），但只要一关机，主机里的 WRAM 和 VRAM 就会瞬间灰飞烟灭——因为 **Game Boy 主机本身没有任何硬盘、Flash 或 EEPROM 永久存储介质**！

---

## 二、电池供电 SRAM 与 MBC 内存银行切换原理（01:46 – 06:41）

### 2.1 为什么卡带里必须焊一颗纽扣电池？

既然主机断电就会失忆，为了保存《宝可梦红》长达数十小时的冒险进度，任天堂在卡带电路板上额外焊了一颗 **32 KiB 静态随机存储器（SRAM）芯片**，再配上一颗 **CR2025 3V 锂锰纽扣电池** 为这颗极低功耗 SRAM 24 小时不间断供电（这就是老玩家常说“卡带电池没电导致存档消失”的物理根源）。

### 2.2 空间矛盾：窗口只有 8 KiB，如何存取 32 KiB 存档？

盯着上面的内存地图仔细看：`0xA000–0xBFFF` 留给外部卡带 RAM 的地址窗口只有 **`8 KiB`（`0x2000` 字节）**，而《宝可梦红》卡带里的 SRAM 芯片却足足有 **`32 KiB`（`0x8000` 字节）**——整整大了 4 倍！

如何在有限的 16 位地址窗口里塞进远超 64 KiB 的海量 ROM（1 MiB）和 32 KiB SRAM？硬件工程师发明了 **内存银行控制器（MBC，Memory Bank Controller）**。《宝可梦红》卡带内部搭载的是 **MBC3** 芯片。

它的核心巧思极其精妙：**ROM 本身是只读的，正常情况下 CPU 根本不会向 `0x0000–0x7FFF` 发起写操作；于是 MBC 芯片干脆劫持所有发往 `0x0000–0x7FFF` 的写指令（`/WR` 有效），把它们当成给 MBC 下达的配置命令！**

```mermaid
flowchart LR
    CPU["Game Boy CPU (Sharp LR35902)"] -->|"写 0x0000-0x1FFF 数值 0x0A"| LOCK["MBC3 写保护门控：解锁外部 SRAM"]
    CPU -->|"写 0x4000-0x5FFF 数值 0x00..0x03"| SEL["MBC3 RAM Bank 选择寄存器"]
    LOCK --> MUX["MBC3 地址高位多路译码器"]
    SEL --> MUX
    CPU -->|"读写 0xA000-0xBFFF（8 KiB 窗口）"| MUX
    MUX -->|"Bank 0 (sav 0x0000-0x1FFF)"| B0["SRAM Bank 0：精灵解压缓冲与名人堂"]
    MUX -->|"Bank 1 (sav 0x2000-0x3FFF)"| B1["SRAM Bank 1：主存档区（姓名/金钱/徽章/校验和）"]
    MUX -->|"Bank 2 (sav 0x4000-0x5FFF)"| B2["SRAM Bank 2：电脑宝可梦盒子 1-6"]
    MUX -->|"Bank 3 (sav 0x6000-0x7FFF)"| B3["SRAM Bank 3：电脑宝可梦盒子 7-12"]
```

### 2.3 `.sav` 镜像文件与 CPU 地址的精确换算公式（05:39）

当模拟器（如 SameBoy）保存进度或硬件读卡器把卡带 SRAM 导出到电脑硬盘时，得到的 `.sav` 文件其实没有任何封装头，就是把 **Bank 0、Bank 1、Bank 2、Bank 3 首尾相接拼成的一份 `32,768` 字节（`0x8000`）纯二进制转储**！

因此，当我们在静态十六进制编辑器里分析 `.sav` 文件，与在模拟器调试器里观察运行时 CPU 地址 `0xA000–0xBFFF` 之间切换时，只需牢记这组双向换算公式：

$$\text{FileOffset} = \text{Bank} \times \text{0x2000} + (\text{CPUAddr} - \text{0xA000})$$

$$\text{Bank} = \lfloor \text{FileOffset} \div \text{0x2000} \rfloor, \quad \text{CPUAddr} = \text{0xA000} + (\text{FileOffset} \bmod \text{0x2000})$$

举个例子：英文版《宝可梦红》的主存档位于 **RAM Bank 1**，游戏代码在运行时访问主角名字的 CPU 内存地址是 `0xA598`。代入公式：
- $\text{FileOffset} = 1 \times \text{0x2000} + (\text{0xA598} - \text{0xA000}) = \text{0x2598}$！

同理，Bank 1 末尾的主存档校验和在 CPU 地址上是 `0xB523`，对应 `.sav` 文件里的偏移就是 `1 * 0x2000 + (0xB523 - 0xA000) = 0x3523`。

> [!TIP]
> **逆向视角衔接：Bank Switching（分页映射）是嵌入式逆向的通用心法**
> 不要把 Bank Switching 当成复古游戏机的冷门知识！当你未来分析 **8051 单片机固件、老旧网卡/硬盘主控 ROM、甚至带 Flash 映射切换的 ARM MCU** 时，都会反复遇到“多个逻辑 Bank 共享同一段 CPU 虚拟地址区间”的情况。在 Ghidra 或 IDA 中加载这类镜像时，一定要先查芯片手册搞清哪些控制寄存器负责切页，再为每个 Bank 建立独立的 Memory Overlay（内存覆盖段），否则反汇编交叉引用会全部错乱。

---

## 三、差分分析与两大反直觉编码陷阱（06:41 – 08:27 & 10:46）

拿到一份 32 KiB、没有任何字段名标注的 `.sav` 原始二进制文件，逆向工程师在完全不看 Wiki 文档的情况下，是怎么一点点摸清每个字节含义的？

### 3.1 王牌方法：控制单变量的差分分析（Diffing Two Savegames）

正如 LiveOverflow 在 `06:41` 和 `10:46` 章节演示的，面对陌生数据结构最锋利的武器就是 **差分分析（Differential Analysis）**：
1. 在游戏里保存一次状态，复制导出为快照 `before.sav`；
2. 回到游戏**只做一个微小且明确的操作**（例如花掉 200 元买一颗精灵球、赢得第 1 枚道馆徽章，或者只改变主角名字再存档），复制导出为 `after.sav`；
3. 对两份文件做逐字节对比（如命令行 `diff -u <(xxd before.sav) <(xxd after.sav)` 或使用 `vbindiff` / Python 脚本），所有未动过的 32,760 多个字节全部静音，**真正与你的操作相关的偏移会瞬间高亮浮现！**

下面是在本地用合规自合成的两份教学存档（主角 `"RED"`、劲敌 `"BLUE"`，金钱从 `3000` 变为 `2800`、同时点亮第 1 枚道馆徽章位）执行真实 `xxd` 差分的结果：

```bash
diff -u <(xxd /tmp/before.sav) <(xxd /tmp/after.sav)
```

真实终端输出：

```text
--- /dev/fd/63
+++ /dev/fd/62
@@ -605,8 +605,8 @@
 000025c0: 0000 0000 0000 0000 0000 0000 0000 0000  ................
 000025d0: 0000 0000 0000 0000 0000 0000 0000 0000  ................
 000025e0: 0000 0000 0000 0000 0000 0000 0000 0000  ................
-000025f0: 0000 0000 3000 818b 9484 5050 5050 5050  ....0.....PPPPPP
-00002600: 5000 0000 0000 0000 0000 0000 0000 0000  P...............
+000025f0: 0000 0000 2800 818b 9484 5050 5050 5050  ....(.....PPPPPP
+00002600: 5000 0100 0000 0000 0000 0000 0000 0000  P...............
@@ -848,7 +848,7 @@
 00003500: 0000 0000 0000 0000 0000 0000 0000 0000  ................
 00003510: 0000 0000 0000 0000 0000 0000 0000 0000  ................
-00003520: 0000 0063 0000 0000 0000 0000 0000 0000  ...c............
+00003520: 0000 006a 0000 0000 0000 0000 0000 0000  ...j............
```

请仔细端详上面这短短几行输出——**逆向的醍醐味全藏在细节里**：
1. `0x25F3..0x25F5` 从 `00 30 00` 变成了 `00 28 00`；
2. `0x2602` 从 `0x00` 变成了 `0x01`（徽章位掩码 bit 0 置 1）；
3. `0x3523` 从 `0x63` 变成了 `0x6A`（即使你从未刻意改过它，只要主存档区变了，这个孤零零的单字节每次都跟着跳动——这就是**校验和字节**的铁证！）；
4. 最诡异的是 `0x25F6` 紧跟在金钱后面的那一串字节 `81 8b 94 84 50 50 50 50 50 50 50`——在右侧 ASCII 预览区显示为 `....PPPPPPP`！为什么劲敌的名字 `"BLUE"` 根本没显示成可读字母？

### 3.2 陷阱一：自定义字符编码（为什么 `strings` 搜不到主角名？）

在 1996 年内存寸土寸金的 Game Boy 上，游戏为了直接把字符编码当成显存字库图块（Font Tile）索引，压根没有采用标准 ASCII，而是定义了一套自己的字符表（依据 Bulbapedia 公开的第一世代编码文档）：

| 字符类别 | ASCII 十六进制范围 | 《宝可梦红》Gen I 编码范围 | 偏移换算关系与说明 |
| :--- | :---: | :---: | :--- |
| 大写字母 `A`–`Z` | `0x41`–`0x5A` | **`0x80`–`0x99`** | 相比 ASCII 固定平移 `+0x3F`（如 `'B'` = `0x42 + 0x3F = 0x81`） |
| 常用标点 `( ) : ; [ ]` | 分散编码 | **`0x9A`–`0x9F`** | 紧接在大写字母之后的 6 个常用界面标点 |
| 小写字母 `a`–`z` | `0x61`–`0x7A` | **`0xA0`–`0xB9`** | 相比 ASCII 同样固定平移 `+0x3F` |
| 空格 `' '` | `0x20` | **`0x7F`** | 位于 `'A'` 之前一格 |
| 数字 `'0'`–`'9'` | `0x30`–`0x39` | **`0xF6`–`0xFF`** | 位于字符表尾部 |
| **字符串终止符** | `0x00` (`'\0'`) | **`0x50`** | 在 ASCII 中恰好是字母 `'P'`，故在 hex dump 中呈现醒目的 **`PPPPPP`** 填充特征！ |

回过头再解码刚才的 `81 8b 94 84 50...`：
- `0x81 - 0x80 = 1` → `'B'`
- `0x8B - 0x80 = 11` → `'L'`
- `0x94 - 0x80 = 20` → `'U'`
- `0x84 - 0x80 = 4` → `'E'`
- `0x50` → 字符串终止！合起来正是 `"BLUE"`！

### 3.3 陷阱二：压缩 BCD 编码（为什么 3000 不是 `0x0BB8`？）

许多初学者在逆向老游戏金钱、分数或工业仪表读数时，习惯把 `3000` 换算成十六进制 `0x0BB8` 去文件里搜 `B8 0B` 或 `0B B8`，结果一无所获。原因在于 Sharp LR35902（以及 Intel 8080/Z80/6502 等经典 8 位处理器）没有硬件除法指令，把二进制整数转成十进制数字显示在屏幕上耗时极高；而硬件内置了专门的 **DAA（Decimal Adjust Accumulator，十进制调整指令）**，直接支持 **BCD（Binary-Coded Decimal）** 运算（注：x86 自初代 Intel 8086 起便具备 `DIV`/`IDIV` 硬件除法指令，但也为兼容 Intel 8080 沿袭了 `DAA` 等 BCD 调整指令）！

在 3 字节压缩 BCD 中，每个十六进制数字直接代表 1 位十进制数，范围 `000000` ~ `999999`：
- `3000` → 补齐 6 位十进制 `003000` → 三个字节原样存为 **`0x00 0x30 0x00`**！
- `2800` → 补齐 6 位十进制 `002800` → 三个字节原样存为 **`0x00 0x28 0x00`**！

一眼就能在十六进制视图里直接读出十进制数值，既省去了昂贵的模 10 除法，也让差分分析结果直观无比。

---

## 四、拆解 8 位校验和与 Python 自动化修复实战（08:27 – 10:46）

当你信心满满地在十六进制编辑器里把偏移 `0x2598` 处的主角名字从 `"RED"`（`91 84 83`）改成 `"ASH"`（`80 92 87`），然后重新加载 `.sav` 时，游戏画面无情地弹出一句报错：

> **`The file data is destroyed!`**（存档数据已损坏！）

原因正如我们在上一节差分分析中提前捕捉到的那个神秘字节 **`0x3523`**：游戏在读取 Bank 1 主存档时，会对 **`0x2598` 到 `0x3522`（含首尾，共 3,979 字节）** 执行一次完整性核验，并与 `0x3523` 中保存的参考值比对。只要修改了区间内的任意 1 比特而未同步更新 `0x3523`，游戏就判定电池欠压导致数据腐败，拒绝加载。

### 4.1 8 位按位取反累加校验和算法

《宝可梦红/蓝》第一世代主存档区（英文版）采用的校验算法简洁到了极致：
1. 将偏移 `0x2598` 至 `0x3522`（包含 `0x3522`）范围内的所有字节无符号相加，只保留最低 8 位（即模 `256`）；
2. 对该 8 位累加和执行**按位取反（One's Complement）**——在 Game Boy 汇编中对应单字节指令 **`cpl`**（等价于 `^ 0xFF` 或 `255 - sum`）：

$$\text{Checksum} = \left(\sim \sum_{i=\text{0x2598}}^{\text{0x3522}} \text{sav}[i]\right) \mathbin{\&} \text{0xFF}$$

等价地，也可以逐字节从 `0xFF` 连续相减：`(0xFF - sum) & 0xFF`。细算一下把 `"RED"` 改成 `"ASH"` 时的字节和变化：
- `"RED"`：`0x91 + 0x84 + 0x83 = 0x198`
- `"ASH"`：`0x80 + 0x92 + 0x87 = 0x199`（总和恰好增加了 `+1`）
- 因此按位取反后的校验和必然精确减少 `-1`（例如从 `0x63` 变为 `0x62`）！

### 4.2 完整可复现实验：Python 存档构造、差分与校验和修复工具

为了让你无需寻找商业游戏 ROM 也能 100% 动手复现本课的全部操作，下面的 `gb_sav_lab.py` 会按公开规范合成两份干净的 32 KiB 教学 `.sav` 样本，完整演练 **Bank/CPU 映射差分 → 自定义编码解析 → 触发校验和失败 → Python 自动重算修复** 全流程：

```python
#!/usr/bin/env python3
"""
Game Boy 宝可梦红（Gen I）32 KiB 电池供电 SRAM 存档（.sav）逆向教学实验脚本
依据 Pan Docs (MBC3) 与 Bulbapedia (Save data structure in Generation I) 公开结构编写。
"""

from pathlib import Path

SAV_SIZE = 0x8000          # 32 KiB = 4 Banks × 8 KiB
BANK_SIZE = 0x2000         # 每个外部 RAM Bank 固定为 8 KiB，映射至 CPU 0xA000..0xBFFF

# Bank 1 主存档区关键偏移（英文版 Gen I 公开结构）
OFF_PLAYER_NAME = 0x2598   # 11 字节，0x50 结尾
OFF_MONEY       = 0x25F3   # 3 字节 BCD 编码金钱
OFF_RIVAL_NAME  = 0x25F6   # 11 字节，0x50 结尾
OFF_BADGES      = 0x2602   # 1 字节位掩码（8 枚道馆徽章）
CSUM_START      = 0x2598   # 校验和覆盖起始偏移（含）
CSUM_END        = 0x3522   # 校验和覆盖结束偏移（含）
OFF_CHECKSUM    = 0x3523   # 1 字节主存档校验和


def encode_gen1_text(text: str, max_len: int = 11) -> bytes:
    """将 ASCII 字符串编码为宝可梦第一世代自定义字符集（以 0x50 结尾）。"""
    out = bytearray()
    for ch in text:
        if "A" <= ch <= "Z":
            out.append(0x80 + (ord(ch) - ord("A")))      # 'A'..'Z' -> 0x80..0x99
        elif "a" <= ch <= "z":
            out.append(0xA0 + (ord(ch) - ord("a")))      # 'a'..'z' -> 0xA0..0xB9
        elif "0" <= ch <= "9":
            out.append(0xF6 + (ord(ch) - ord("0")))      # '0'..'9' -> 0xF6..0xFF
        elif ch == " ":
            out.append(0x7F)                             # 空格 -> 0x7F
        else:
            raise ValueError(f"暂不支持字符: {ch!r}")
    out.append(0x50)                                     # Gen I 字符串终止符（非 0x00！）
    return bytes(out.ljust(max_len, b"\x50")[:max_len])


def decode_gen1_text(raw: bytes) -> str:
    """将宝可梦第一世代编码字节流解码为可读字符串，遇到 0x50 终止。"""
    chars = []
    for b in raw:
        if b == 0x50:
            break
        elif 0x80 <= b <= 0x99:
            chars.append(chr(ord("A") + (b - 0x80)))
        elif 0xA0 <= b <= 0xB9:
            chars.append(chr(ord("a") + (b - 0xA0)))
        elif 0xF6 <= b <= 0xFF:
            chars.append(chr(ord("0") + (b - 0xF6)))
        elif b == 0x7F:
            chars.append(" ")
        else:
            chars.append(f"<{b:02X}>")
    return "".join(chars)


def encode_bcd3(amount: int) -> bytes:
    """将 0..999999 的十进制金额编码为 3 字节压缩 BCD（大端字节序）。"""
    assert 0 <= amount <= 999999
    s = f"{amount:06d}"
    return bytes(int(s[i : i + 2], 16) for i in (0, 2, 4))


def decode_bcd3(raw: bytes) -> int:
    """将 3 字节压缩 BCD 还原为十进制金额。"""
    assert len(raw) == 3
    return int("".join(f"{b:02X}" for b in raw))


def calc_gen1_checksum(sav: bytes | bytearray) -> int:
    """计算 0x2598..0x3522 的 8 位按位取反累加校验和：(~sum) & 0xFF。"""
    # 注意 Python 切片右开区间：CSUM_END + 1 即 0x3523，确保覆盖到 0x3522
    total = sum(sav[CSUM_START : CSUM_END + 1]) & 0xFF
    return (~total) & 0xFF


def file_offset_to_bank_cpu(offset: int) -> tuple[int, int]:
    """将 .sav 文件线性偏移反推为 (MBC3 RAM Bank 号, CPU 0xA000..0xBFFF 映射地址)。"""
    bank = offset // BANK_SIZE
    cpu_addr = 0xA000 + (offset % BANK_SIZE)
    return bank, cpu_addr


def build_synthetic_sav(player: str, rival: str, money: int, badges: int) -> bytearray:
    """构造一份合规的 32 KiB 教学测试存档（不依赖任何版权 ROM）。"""
    buf = bytearray(SAV_SIZE)
    buf[OFF_PLAYER_NAME : OFF_PLAYER_NAME + 11] = encode_gen1_text(player)
    buf[OFF_MONEY : OFF_MONEY + 3] = encode_bcd3(money)
    buf[OFF_RIVAL_NAME : OFF_RIVAL_NAME + 11] = encode_gen1_text(rival)
    buf[OFF_BADGES] = badges & 0xFF
    buf[OFF_CHECKSUM] = calc_gen1_checksum(buf)
    return buf


def diff_saves(sav_a: bytes, sav_b: bytes) -> None:
    """对两份 32 KiB 存档执行逐字节差分，并映射回 RAM Bank 与 CPU 地址。"""
    print("[差分分析] 文件偏移 -> (RAM Bank, CPU地址) : 旧值 -> 新值")
    diff_count = 0
    for off, (ba, bb) in enumerate(zip(sav_a, sav_b)):
        if ba != bb:
            bank, cpu_addr = file_offset_to_bank_cpu(off)
            print(f"  0x{off:04X} -> (Bank {bank}, 0x{cpu_addr:04X}) : 0x{ba:02X} -> 0x{bb:02X}")
            diff_count += 1
    print(f"共检测到 {diff_count} 处字节变化。\n")


def inspect_save(label: str, sav: bytes | bytearray) -> None:
    """解析存档关键字段并模拟游戏启动时的校验和检查。"""
    player = decode_gen1_text(sav[OFF_PLAYER_NAME : OFF_PLAYER_NAME + 11])
    rival = decode_gen1_text(sav[OFF_RIVAL_NAME : OFF_RIVAL_NAME + 11])
    money = decode_bcd3(sav[OFF_MONEY : OFF_MONEY + 3])
    badges = sav[OFF_BADGES]
    stored_csum = sav[OFF_CHECKSUM]
    expected_csum = calc_gen1_checksum(sav)
    status = "VALID (存档正常加载)" if stored_csum == expected_csum else "CORRUPT (The file data is destroyed!)"
    print(f"=== {label} ===")
    print(f"  主角名称 (0x2598): {player!r}  原始 Hex: {sav[OFF_PLAYER_NAME:OFF_PLAYER_NAME+6].hex(' ')}")
    print(f"  劲敌名称 (0x25F6): {rival!r}")
    print(f"  持有金钱 (0x25F3): {money}  (BCD Hex: {sav[OFF_MONEY:OFF_MONEY+3].hex(' ')})")
    print(f"  道馆徽章 (0x2602): 0b{badges:08b} (共 {bin(badges).count('1')} 枚)")
    print(f"  校验和   (0x3523): 存档值=0x{stored_csum:02X}, 计算值=0x{expected_csum:02X} -> {status}\n")


if __name__ == "__main__":
    # 1. 生成两份教学对比存档：金钱从 3000 变为 2800，获得第 1 枚徽章（bit 0 置 1）
    sav_before = build_synthetic_sav("RED", "BLUE", money=3000, badges=0b00000000)
    sav_after = build_synthetic_sav("RED", "BLUE", money=2800, badges=0b00000001)
    Path("/tmp/before.sav").write_bytes(sav_before)
    Path("/tmp/after.sav").write_bytes(sav_after)

    # 2. 演示差分分析定位未知游戏状态偏移
    diff_saves(sav_before, sav_after)

    # 3. 演示直接篡改主角名导致校验和失败（未更新 0x3523）
    sav_patched = bytearray(sav_before)
    sav_patched[OFF_PLAYER_NAME : OFF_PLAYER_NAME + 11] = encode_gen1_text("ASH")
    inspect_save("实验 A：仅修改主角名为 ASH（未修复校验和）", sav_patched)

    # 4. 修复 0x3523 校验和并验证通过
    sav_patched[OFF_CHECKSUM] = calc_gen1_checksum(sav_patched)
    inspect_save("实验 B：重新计算并回写 0x3523 校验和", sav_patched)
```

本地运行输出示例：

```text
[差分分析] 文件偏移 -> (RAM Bank, CPU地址) : 旧值 -> 新值
  0x25F4 -> (Bank 1, 0xA5F4) : 0x30 -> 0x28
  0x2602 -> (Bank 1, 0xA602) : 0x00 -> 0x01
  0x3523 -> (Bank 1, 0xB523) : 0x63 -> 0x6A
共检测到 3 处字节变化。

=== 实验 A：仅修改主角名为 ASH（未修复校验和） ===
  主角名称 (0x2598): 'ASH'  原始 Hex: 80 92 87 50 50 50
  劲敌名称 (0x25F6): 'BLUE'
  持有金钱 (0x25F3): 3000  (BCD Hex: 00 30 00)
  道馆徽章 (0x2602): 0b00000000 (共 0 枚)
  校验和   (0x3523): 存档值=0x63, 计算值=0x62 -> CORRUPT (The file data is destroyed!)

=== 实验 B：重新计算并回写 0x3523 校验和 ===
  主角名称 (0x2598): 'ASH'  原始 Hex: 80 92 87 50 50 50
  劲敌名称 (0x25F6): 'BLUE'
  持有金钱 (0x25F3): 3000  (BCD Hex: 00 30 00)
  道馆徽章 (0x2602): 0b00000000 (共 0 枚)
  校验和   (0x3523): 存档值=0x62, 计算值=0x62 -> VALID (存档正常加载)
```

> [!WARNING]
> **存档逆向与调试常见坑点与避坑指南**
> 1. **Python 切片“差一错误（Off-by-One）”**：《宝可梦红》校验和覆盖范围是闭区间 `[0x2598, 0x3522]`。写成 `sav[0x2598:0x3522]` 会漏掉最后一个字节 `0x3522`，写成 `sav[0x2598:0x3524]` 则会把校验和自身 `0x3523` 算进去！正确写法务必是 `sav[0x2598:0x3523]`。
> 2. **不同语种版本的偏移差异**：日文版《宝可梦红/绿》与英文版《宝可梦红/蓝》在姓名长度（日文假名仅 6 字节 vs 英文 11 字节）及后续字段偏移上存在差异（日版校验和位于 `0x3594` 而非 `0x3523`），分析陌生版本时切忌死背偏移，务必先跑差分验证！
> 3. **模拟器热覆盖被回写覆盖**：许多模拟器会在退出或自动存档时把当前内存里的旧 SRAM 重新刷回磁盘 `.sav` 文件。手动修改 `.sav` 前请先彻底关闭或重置模拟器，避免改完的磁盘文件瞬间被内存缓存覆盖。

---

## 五、SRAM 开关锁机制与现代数据完整性安全视角（11:13 – 12:56）

### 5.1 为什么访问外部 SRAM 前后必须“开锁”与“关锁”？

视频最后一章（`11:13 Enabling and disabling external cartridge RAM`）揭示了一个极其精彩的硬件可靠性细节：在 SameBoy 调试器里，如果你在游戏平时走动时直接查看 `0xA000–0xBFFF`，会发现读出来的全是 **`0xFF`**！并不是存档丢了，而是 **MBC3 把外部 SRAM 锁上了**！

为什么要多此一举设计一个开关锁？
- 当玩家拨动 Game Boy 电源开关关机时，5V 供电电压并不会瞬间跌到 0V，而是在几毫秒内缓慢下降。在电压处于 2.5V~4V 的“欠压失控区”时，CPU 晶体管可能发出随机的乱序地址与写脉冲（`/WR`）；
- 如果电池供电的 SRAM 始终处于可写状态，这一瞬间飞来的野指针写操作就可能直接覆盖掉玩家的珍贵存档！
- 因此，MBC 硬件规定：**默认关闭外部 SRAM（任何读写均被屏蔽，读出全 `0xFF`）**；只有当游戏真正需要读取或保存进度时，软件才按照标准协议短暂解锁，操作结束立刻重新上锁：

```asm
; Sharp LR35902（Game Boy CPU）访问 MBC3 外部电池供电 SRAM 的标准硬件交互序列
; 仅用于展示硬件控制寄存器时序与防误写设计原理

    ld   a, $0A         ; 准备解锁魔数 0x0A（仅低 4 位为 0b1010 时生效）
    ld   [$0000], a     ; 写入 MBC3 RAM Enable 寄存器区间 (0x0000-0x1FFF) -> 解锁 SRAM

    ld   a, $01         ; 选择 RAM Bank 1（对应 .sav 偏移 0x2000-0x3FFF 主存档区）
    ld   [$4000], a     ; 写入 MBC3 RAM Bank Select 寄存器区间 (0x4000-0x5FFF)

    ld   hl, $A598      ; HL 指向 Bank 1 中的主角名称起始地址（对应 .sav 0x2598）
    ld   a, [hl]        ; 安全读取主角名称首字节（例如 0x91 = 'R'）

    xor  a              ; 将累加器 A 清零（A = 0x00，任何非 0x0A 数值均可关闭）
    ld   [$0000], a     ; 立刻重新锁定外部 SRAM -> 防范断电或异常跑飞破坏存档
```

### 5.2 蓝队与软件安全工程视角：校验和（Checksum）绝不等于防篡改

站在现代计算机安全课程与软件架构设计的角度看，《宝可梦红》的 8 位校验和给了我们一次绝佳的反面教材对照：

| 防护目标 | 适用机制 | 安全性评估 | 典型应用场景 |
| :--- | :--- | :--- | :--- |
| **偶发错误检测（Error Detection）** | 8 位累加取反校验和、CRC32 | 仅能发现电池欠压、传输噪声造成的随机字节损坏；碰撞率高（8 位校验和随机碰撞概率达 `1/256 ≈ 0.39%`），**完全不防主动修改** | 复古单机卡带存档、嵌入式传感器帧校验、文件传输完整性初检 |
| **抗篡改完整性认证（Integrity & Authenticity）** | **HMAC-SHA256**（依赖保密密钥）或 **非对称数字签名（Ed25519 / RSA）** | 无私钥时无法伪造合法签名；但若把对称密钥硬编码在本地客户端内，仍会被静态逆向提取 | 固件 OTA 升级包验证、数字证书、可信硬件密钥库签发令牌 |
| **防作弊业务安全（Authoritative Security）** | **服务端权威校验（Server-Side Authority）** | 客户端本地数据一律视为“不可信用户输入”，关键经济与状态流转只在受控服务端结算 | 现代多人在线游戏、金融交易与云端 SaaS 系统 |

> [!TIP]
> **逆向视角衔接：一套通杀“未知私有二进制格式”的三板斧**
> 本课看似在研究一款 1996 年的掌机游戏，但你刚刚练成的 **“差分定位偏移 → 辨识非标准编码（字符集/BCD/大小端/位掩码）→ 识别并还原尾部校验和”** 这套组合拳，在今天的真实安全研究与固件逆向中依然天天都在用：无论是拆解家用路由器的 `.bin` 配置文件、工控 PLC 的专有串口协议帧，还是审计物联网设备的本地加密配置区，都可以按完全相同的流水线快速破局（请始终严格限定在本地自有文件、教学实验与合法授权审计范围内实践）。

---

## 课后动手小练习

### 练习 1：双向地址换算与 Bank 边界推演

已知某份 32 KiB 的《宝可梦红》`.sav` 文件中，PC 电脑存储盒子的某条记录位于文件偏移 **`0x4120`**，而另一条名人堂数据在游戏运行时被 CPU 通过地址 **`0xA7F0`**（当前选中 **Bank 0**）访问。请计算：
1. 文件偏移 `0x4120` 属于第几个 RAM Bank？映射到 CPU 的哪个地址？
2. Bank 0 中的 CPU 地址 `0xA7F0` 对应 `.sav` 文件里的哪个偏移？

<details>
<summary>点击查看参考答案与解析</summary>

套用本课双向换算公式（每个 Bank 大小为 `0x2000` 字节，CPU 外部 RAM 基址为 `0xA000`）：

1. **文件偏移 `0x4120` → `(Bank, CPU Addr)`**：
   - `Bank = 0x4120 // 0x2000 = 2`（即 **RAM Bank 2**，PC 盒子 1–6 所在区域）
   - `CPU Addr = 0xA000 + (0x4120 % 0x2000) = 0xA000 + 0x0120 = 0xA120`
2. **`(Bank 0, CPU 0xA7F0)` → 文件偏移**：
   - `File Offset = 0 * 0x2000 + (0xA7F0 - 0xA000) = 0x07F0`

</details>

### 练习 2：为什么 8 位累加取反校验和对“交换两字节位置”完全免疫？

假设有人把 `0x2598` 处的主角名称 `"RED"`（`0x91 0x84 0x83`）改成 `"DER"`（`0x83 0x84 0x91`），完全不去改动 `0x3523` 的校验和。请问游戏加载存档时会提示损坏吗？这暴露了简单累加校验和相比 CRC32 / SHA-256 的什么根本数学缺陷？

<details>
<summary>点击查看参考答案与解析</summary>

1. **实验结论**：**不会提示损坏，存档会直接验证通过！**
2. **数学原因**：
   - 整数模 256 加法满足**交换律（Commutativity）**，即 `0x91 + 0x84 + 0x83 == 0x83 + 0x84 + 0x91`。
   - 只要各字节总和不变（例如互换任意两个字节的位置，或者把一个字节 `+1` 同时把另一个字节 `-1`），最终累加和与取反后的 `0x3523` 校验和都分毫不差！
3. **工程对比**：
   - **CRC32** 通过多项式除法引入位置权重，能够立即发现字节换序与突发位错误；
   - **SHA-256 / HMAC-SHA256** 具备严格的雪崩效应与抗碰撞性，任意 1 比特或顺序变化都会令摘要彻底面目全非。

</details>

### 练习 3：扩展 `gb_sav_lab.py` 解码 8 枚道馆徽章名称并验证 BCD 非法值

修改本课的 `gb_sav_lab.py`：
1. 编写函数 `decode_badges(mask: int) -> list[str]`，按 bit 0 至 bit 7 依次输出已点亮的道馆徽章编号（如 `Badge #1` ~ `Badge #8`），测试 `badges = 0b10100101` 的输出；
2. 思考：如果在 `0x25F3` 处写入非法的 BCD 字节 `0x00 0xAB 0x00`（包含十六进制字母 `A–F`），在 `decode_bcd3()` 以及真实游戏画面中分别会发生什么？

<details>
<summary>点击查看参考答案与解析</summary>

1. **徽章位掩码解码函数实现**：

   ```python
   def decode_badges(mask: int) -> list[str]:
       # 逐位检查 bit 0..7 是否为 1
       return [f"Badge #{i + 1}" for i in range(8) if (mask >> i) & 1]

   print(decode_badges(0b10100101))
   # 输出：['Badge #1', 'Badge #3', 'Badge #6', 'Badge #8']
   ```

2. **非法 BCD 字节 `0xAB` 的后果**：
   - 在 Python 的 `decode_bcd3()` 中，`int("00AB00")` 会立即抛出 `ValueError: invalid literal for int() with base 10: '00AB00'`；
   - 而在真实 Game Boy 硬件上，游戏渲染金额时直接把每个 4-bit 半字节加上数字 `'0'` 的字库起始索引（`0xF6`）画到屏幕上：`0xA` 会索引到 `0xF6 + 0x0A = 0x100`（回绕到 `0x00` 处的非数字图块！），导致屏幕上直接显示出花屏乱码符号——这类由非法内存状态引发的渲染异常，正是我们在后续第 4–6 课深入研究《宝可梦》经典 Glitch（如 MissingNo.）时的重要敲门砖！

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[拆解 Game Boy 卡带防伪启动保护与 FPGA 硬件仿真原理](./01-hacking-the-game-boy-cartridge-protection.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[用 Ghidra 逆向分析并给 Game Boy ROM 打补丁](./03-how-to-reverse-engineer-and-patch-a-game-boy-rom.md)

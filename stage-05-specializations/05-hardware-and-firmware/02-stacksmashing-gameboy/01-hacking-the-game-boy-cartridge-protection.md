# 拆解 Game Boy 卡带防伪启动保护与 FPGA 硬件仿真原理（Hacking the Game Boy Cartridge Protection）

> 📍 **当前位置**：[首页](../../../README.md) › [🧭 通关向导](../../../LEARNING-PATH.md) › [阶段 5](../../README.md) › [方向目录](../README.md) › [5.5.2 Game Boy 底层 ROM 与硬件机制（8 集）](./README.md) › 第 1 / 8 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [阶段 5：细分方向进阶（6 大方向全深度展开）](../../README.md) |
> | **所属课程** | [5.5.2 stacksmashing — Game Boy Hacking](./README.md)（第 1 / 8 课） |
> | **原视频直达** | [Hacking the Game Boy cartridge protection](https://www.youtube.com/watch?v=ix5yZm4fwFQ&list=PLniOzp3l9V82onKsktyyKlIenAAUj45Mk&index=1)（作者：stacksmashing） |
> | **时长 / 章节范围** | 10:01（涵盖 CIC 历史背景、DMG 256B Boot ROM 校验机理、FPGA 电平转换硬件接口与双读取 TOCTOU 原理） |
> | **前置知识** | 阶段 1–3 基础（理解二进制/十六进制、内存地址映射与基本 Python 语法；无需提前掌握 FPGA 开发） |
> | **资料溯源与严谨度标注** | 基于本集原视频元数据与对应核心逆向技术原理编写，原样本逐帧细节与偏移请对照原视频；硬件寄存器与卡带头规范参照 Pan Docs（GBDev Wiki）公开文档，文内 Python 仿真脚本已在本地实测验证 |

---

## 本节学习目标

学完本课，你将能够：

1. 理解初代 Game Boy（DMG-01）为何舍弃独立的 **CIC 认证芯片**，转而采用 **256 字节片上 Boot ROM + 商标位图比对 + 8 位头部校验和** 的低成本软硬结合防伪体系。
2. 掌握 Game Boy 卡带头部 `0x0100–0x014F` 的精确内存布局，能够手工推演并编程解码 **`0x0104–0x0133` 的 48×8 1bpp Logo 位图** 及 **`0x014D` 头部校验和**。
3. 从硬件安全视角彻底看懂 DMG Boot ROM 存在的经典 **TOCTOU（Time-of-Check to Time-of-Use，检查时与使用时不一致）双读取缺陷**。
4. 了解使用 **Digilent Arty A7 FPGA** 与 **TXS0108E 电平转换器** 模拟主动式 Game Boy 卡带的底层电气安全、总线时序与状态机（FSM）原理。
5. 通过本地可运行的 Python 仿真实验，同时复现 **双读取机制** 与 **现代 Secure Boot（单次读入内部可信缓冲区再验签）** 的防御加固方案。

---

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **CIC (Checking Integrated Circuit)** | 主机防伪认证芯片 | NES / SNES 时代置于主机与卡带中的专用加密微控制器，通过握手协议阻止未授权卡带启动 |
| **Boot ROM** | 片上启动只读存储器 | 固化在 Game Boy CPU（Sharp LR35902）内部硅片上的 256 字节引导代码，上电时映射在 `0x0000–0x00FF` |
| **Sharp LR35902** | Game Boy 主控 SoC / CPU | 融合 Intel 8080 与 Zilog Z80 特征的 8 位定制处理器，主频约 4.194 MHz，拥有 16 位地址总线与 8 位数据总线 |
| **Cartridge Header** | 卡带头部元数据 | 位于卡带 ROM `0x0100–0x014F` 的固定结构区，包含入口点、Logo 位图、游戏标题、MBC 类型与校验和 |
| **Header Checksum** | 卡带头部校验和 | 位于 `0x014D` 的 1 字节校验值，覆盖 `0x0134–0x014C` 共 25 字节，Boot ROM 校验不通过则会停机锁死 |
| **VRAM (Video RAM)** | 视频显存 | 位于 `0x8000–0x9FFF` 的 8 KiB 内存，存放 8×8 像素图块（Tile）数据与屏幕背景映射表 |
| **TOCTOU** | 检查时与使用时不一致 | 经典竞态/双读取安全缺陷：系统在“使用数据”和“校验数据”时分两次访问同一不可信外部源，导致两者内容不同 |
| **FPGA (Field-Programmable Gate Array)** | 现场可编程门阵列 | 可通过硬件描述语言（如 Verilog）重构内部数字逻辑电路的芯片，能以纳秒级延迟响应外部并行总线 |
| **Level Shifter** | 电平转换芯片 | 如 `TXS0108E`，用于在 5V 逻辑电平（老式 Game Boy 总线）与 3.3V 逻辑电平（现代 FPGA I/O）之间安全转换信号 |
| **FSM (Finite State Machine)** | 有限状态机 | 数字电路中的核心控制模型，FPGA 借此统计特定地址（如 `0x0133`）被读取的次数并动态切换输出数据源 |
| **Tri-state Bus** | 三态总线 | 允许引脚呈现高电平（1）、低电平（0）或高阻态（High-Z / 断开），防止多设备同时驱动数据线造成短路 |
| **Secure Boot** | 安全启动 | 现代嵌入式设备的信任链根基，通过“单次读取至片上 SRAM + 非对称密码学验签”从根源阻断总线篡改与 TOCTOU |

---

## 一、从独立认证芯片到“Boot ROM + 商标法”：Game Boy 的防伪哲学

在研究硬件逆向与嵌入式安全时，首先要问的问题永远不是“怎么绕过”，而是**“原始设计者在当年的成本、功耗与法律约束下，为什么会这样设计？”**

在 1980 年代的红白机海外版（NES）和超任（SNES）上，任天堂为了阻止未经授权的第三方卡带进入生态，在主机和每一张正版卡带内部都焊接了一颗名为 **CIC（Checking Integrated Circuit，防伪锁芯片）** 的专用 4 位微控制器（原视频简介中特别推荐了 ModernVintageGamer 对 CIC 芯片历史的专题剖析）。开机时，主机 CIC 与卡带 CIC 会持续进行同步密钥握手；一旦握手失败，主机就会反复复位，拒绝运行游戏。

然而到了 1989 年设计掌机 **Game Boy（型号 DMG-01）** 时，工程约束发生了巨变：
- **极致的体积与成本限制**：掌机卡带空间狭小且强调低廉售价，在每张卡带上额外放置一颗独立认证芯片会大幅推高 BOM 成本。
- **电池续航压力**：额外的有源认证芯片会持续消耗 4 节 AA 电池的电量。

于是任天堂工程师想出了一个极具巧思的**技术与法律组合拳**：
1. **去掉卡带端的认证芯片**，把全部启动检查收拢进 Game Boy 主芯片（Sharp LR35902 SoC）内部的一段 **256 字节硅片固化 Boot ROM** 中。
2. 开机时，CPU 从 `0x0000` 执行片上 Boot ROM：读取卡带固定地址 `0x0104–0x0133` 的 48 字节图形数据，将其显示并从屏幕顶部缓缓滚落，同时响起经典的“叮咚（ba-ding）”提示音；紧接着将这 48 字节与 Boot ROM 内部硬编码的官方 **Nintendo® 商标位图** 逐字节比对，并核验 `0x014D` 头部校验和。
3. **法律护城河**：如果第三方未授权厂商想让自己的卡带在 Game Boy 上启动，就必须在 ROM 里原封不动地填入“Nintendo®”商标图形。如此一来，任天堂即便没有复杂的加密芯片，也能直接依据**商标法**起诉未授权卡带侵权（历史上著名的 *Sega v. Accolade* 与 *Atari Games v. Nintendo* 判例均围绕此类机制展开了激烈法理博弈）。
4. 校验通过后，Boot ROM 向内存映射 I/O 寄存器 `0xFF50` 写入非零值（`0x01`），硬件随即**永久隐藏（Unmap）片上 Boot ROM**，将 `0x0000–0x00FF` 的地址空间重新还给外部卡带，并让程序计数器（PC）平滑滑入 `0x0100` 开始执行游戏代码。

> [!TIP]
> **逆向视角衔接：为什么硬件逆向工程师极其痴迷于提取 Boot ROM？**
> 无论是 1989 年的 Game Boy，还是今天的手机 SoC（高通 PBL、苹果 SecureROM）与物联网 MCU，**片上 Boot ROM 都是整个设备信任链的起点（Root of Trust）**。它出厂即刻录在硅片掩膜中，永无法通过 OTA 打补丁。一旦逆向出 Boot ROM 的启动顺序、校验窗口或外设初始化逻辑，哪怕只找到一个微小的时序或状态机缺陷，都可能影响该芯片的全生命周期。在 Game Boy 上，历史研究者正是通过芯片开盖（Decapping）在显微镜下肉眼读取 ROM 单元位图，才彻底还原了这 256 字节的完整汇编代码。

---

## 二、卡带头部结构与 48×8 Logo 编码真相（附原视频勘误）

要理解 stacksmashing 在视频中构建自定义卡带的过程，必须先看清 Game Boy 卡带头部 `0x0100–0x014F` 的字节布局（依据 GBDev Wiki / Pan Docs 公开规范）：

```text
地址范围          长度      字段名称                Boot ROM 是否校验
--------------------------------------------------------------------------
0x0100 - 0x0103   4 字节    Entry Point (入口跳转)   否（校验通过后从此处执行，通常为 nop; jp 0x0150）
0x0104 - 0x0133  48 字节    Nintendo Logo 位图       ★ 是！（逐字节与片上 Boot ROM 副本比对）
0x0134 - 0x0143  16 字节    Game Title (游戏标题)    ┐
0x0144 - 0x0145   2 字节    New Licensee Code        │
0x0146            1 字节    SGB Flag                 │  共同参与 0x014D 头部校验和
0x0147            1 字节    Cartridge Type (MBC类型)  ├─ 覆盖范围：0x0134 .. 0x014C（共 25 字节）
0x0148            1 字节    ROM Size                 │
0x0149            1 字节    RAM Size                 │
0x014A - 0x014C   3 字节    区域码/旧授权商/版本号    ┘
0x014D            1 字节    Header Checksum          ★ 是！（sum(0x0134..0x014D) + 0x19 == 0 mod 256）
0x014E - 0x014F   2 字节    Global Checksum          否（DMG 硬件启动时不校验）
--------------------------------------------------------------------------
```

### 2.1 原视频勘误解析：为什么原始 Logo 是 `48×8` 像素，屏幕却显示 `96×16`？

细心的同学在阅读原视频简介时会看到作者专门留下一条勘误（Errata）：
> *"I messed up the resolution - the logo is 48px by 8px, not 96px by 16px!"*

为什么连资深硬件黑客都容易把这两个数字搞混？背后藏着一段极精妙的 8 位机显存压缩技巧：
- **卡带 ROM 里的原始数据**：总共只有 `48` 字节 = `384` 比特。按 1 比特代表 1 个黑白像素（1bpp）计算，它正好是一幅 **`48` 像素宽 × `8` 像素高** 的单色点阵图。
- **奇特的 4×4 半字节分块排布**：这 48 字节并不是按常规“从左到右扫描一整行”存放的，而是分为**上半部分（前 24 字节，第 0–3 行）**与**下半部分（后 24 字节，第 4–7 行）**；每一半又从左到右切成 **12 个 `4×4` 像素小块**，每块占 **2 字节**（高半字节→第 0 行、低半字节→第 1 行、次字节高半字节→第 2 行、次字节低半字节→第 3 行）。
- **Boot ROM 的实时 2×2 像素放大**：Game Boy 的 PPU 图块（Tile）规格固定为 `8×8` 像素。Boot ROM 在读取这 48 字节写入显存（VRAM）时，每拿到 1 个 4 比特半字节（4 像素），就通过位移指令把**每个比特横向复制成 2 比特**（4 像素 → 8 像素），再把同一行字节**纵向连写两遍**进 VRAM！于是：
  - 1 个 `4×4` 原始块（2 字节 ROM）恰好展开成 **1 个 `8×8` VRAM 图块**；
  - 横向 12 块 × 纵向 2 块，最终呈现在 160×144 液晶屏上的视觉尺寸正是 **`96 × 16` 像素**！

### 2.2 头部校验和（`0x014D`）的数学等价形式

除了 48 字节 Logo，DMG Boot ROM 还会校验 `0x0134` 到 `0x014D` 的完整性。Pan Docs 给出的标准计算公式是：

```text
x = 0
for addr in 0x0134 .. 0x014C:   # 共 25 (= 0x19) 个字节
    x = (x - ROM[addr] - 1) mod 256
ROM[0x014D] = x
```

而在真实的 256 字节 DMG Boot ROM 汇编代码中，为了省下珍贵的指令字节，它把校验写得极其紧凑：从初始值 `0x19`（十进制 25）开始，把 `0x0134` 到 `0x014D` 这 26 个字节全部无符号累加（模 256），只需检查最终累加器 `A` 是否等于 `0` 即可！从代数学角度验证，因为 `0x0134..0x014C` 一共减去了 25 次 `1`，移项后必然满足：

$$\left( \sum_{i=\text{0x0134}}^{\text{0x014D}} \text{ROM}[i] + 25 \right) \equiv 0 \pmod{256}$$

如果校验结果不为 0，Boot ROM 同样会跳入死循环锁死机器。

---

## 三、硬件级 TOCTOU：DMG Boot ROM 的双读取缺陷全景

现在，本课最核心的逆向洞察来了：**为什么不需要修改 Game Boy 主机，就能在开机滚动画面上显示自定义图案，同时又顺利通过官方 Logo 校验？**

答案隐藏在 DMG Boot ROM 极其节俭的 256 字节代码结构里。在 256 字节的严苛空间内，工程师把“读取并显示 Logo”和“校验 Logo”拆成了**两个完全独立的阶段**，并且**分两次通过外部卡带总线读取 `0x0104–0x0133`**：

1. **第一次读取（使用时 / Time-of-Use）**：Boot ROM 刚上电时，从外部卡带地址 `0x0104–0x0133` 顺序读出 48 字节，边读边 2×2 放大写入内部显存（VRAM），随后播放滚落动画和“叮咚”音效。
2. **第二次读取（检查时 / Time-of-Check）**：动画播放完成后，Boot ROM **没有**去检查自己刚才已经放进 VRAM 的数据，而是**再次向外部卡带总线发起 `0x0104–0x0133` 的顺序读取**，并与自身内部硬编码的官方 Logo 逐字节比对！

普通正版卡带内部只是一颗被动的掩膜只读存储器（Mask ROM）：你给它同一个地址，它永远吐出相同的字节。因此任天堂在设计时隐含了一个**致命的信任假设**：*“外部卡带总线上的同一个只读地址，在两次读取之间永远返回相同的值。”*

可一旦把被动的 ROM 芯片替换成一个**带状态机的主动数字电路（如 FPGA）**，这个假设瞬间崩塌：

```mermaid
flowchart TD
    S0["Game Boy 上电：PC=0x0000 执行片上 Boot ROM"] --> S1["第 1 次读取总线 0x0104-0x0133（准备渲染画面）"]
    S1 --> F1["FPGA 监测到轮次计数器 pass == 0"]
    F1 --> D1["FPGA 在数据总线 D0-D7 输出：自定义教学 Logo"]
    D1 --> V1["Boot ROM 将自定义 Logo 放大写入 VRAM 并滚落显示"]
    V1 --> F2["地址抵达 0x0133 完成：FPGA 将状态切换为 pass = 1"]
    F2 --> S2["第 2 次读取总线 0x0104-0x0133（准备防伪比对）"]
    S2 --> F3["FPGA 监测到轮次计数器 pass == 1"]
    F3 --> D2["FPGA 在数据总线 D0-D7 输出：Boot ROM 期望的参考 Logo"]
    D2 --> CHK{"Boot ROM 逐字节比对与 0x014D 校验和检查"}
    CHK -->|"校验通过"| OK["写 0xFF50=0x01 卸载 Boot ROM 并跳转 0x0100 启动"]
    CHK -->|"校验失败"| HALT["进入死循环锁死主机"]
```

这种“先用后查、且两次均从不可信外部接口拉取数据”的模式，正是计算机安全教材中最经典的 **TOCTOU（Time-of-Check to Time-of-Use）** 缺陷——更准确地说是硬件层面的 **Double-Fetch（双读取）** 漏洞。历史上 1990 年代的部分非授权卡带厂商（如 Datel 等）就曾用几颗廉价的数字计数逻辑芯片利用这一行为；而在本课视频中，stacksmashing 用一块现代 **FPGA 开发板** 将这一原理直观地重构并可视化了出来。

> [!TIP]
> **逆向视角衔接：从 1989 年掌机到现代内核与固件 Double-Fetch 漏洞**
> 千万不要以为这种双读取缺陷只存在于古董掌机上！在现代操作系统内核（如 Windows/Linux 系统调用处理用户态指针）以及嵌入式 Secure Boot（如外部 SPI Flash 启动芯片）中，同样频繁出现 **Double-Fetch** 漏洞：
> - **内核态**：驱动先从用户态内存读取一次结构体检查长度合法性，随后再从用户态内存读取一次拷贝内容——攻击线程在两次读取的间隙修改用户态内存即可突破检查。
> - **物联网固件**：某 MCU 的 Bootloader 先从外部 SPI Flash 读取固件计算签名，验签通过后又从同一块 SPI Flash 重新读取代码加载运行——硬件测试人员只需在 SPI 总线上串联一块 FPGA 中间人设备，就能在第 2 次读取时替换固件内容。

---

## 四、用 FPGA 构建主动式卡带：电气接口、时序与 Verilog 模型

原视频简介列出了 stacksmashing 搭建这套硬件实验平台的核心器件：
- **FPGA 开发板**：Digilent Arty A7（搭载 Xilinx Artix-7 FPGA，工作主频可达 100 MHz，I/O 电平 **3.3V**）
- **电平转换器**：**TXS0108E**（8 通道双向自动方向感应电平转换芯片，负责衔接 5V 与 3.3V）
- **目标主机**：初代 Game Boy（DMG-01，总线工作电平 **5V TTL/CMOS**）

### 4.1 32 针卡带总线与电平隔离架构

Game Boy 卡带金手指共有 32 个引脚，与 ROM 读取最直接相关的信号包含 16 条地址线（`A0–A15`）、8 条双向数据线（`D0–D7`）以及关键控制线（`/RD` 读使能、`/WR` 写使能、`/CS` 外部 RAM 片选、`CLK` 约 1.048 MHz 时钟、`/RST` 复位）。连接 FPGA 时的电气拓扑如下：

```text
+-----------------------+       5V 逻辑信号        +----------------------+      3.3V 逻辑信号      +------------------------+
|   Game Boy (DMG-01)   |                         |   TXS0108E × 4 片    |                         |   Digilent Arty A7     |
|   Sharp LR35902 CPU   |                         |  (5V <-> 3.3V 转换)  |                         |   Artix-7 FPGA (100MHz)|
|                       |                         |                      |                         |                        |
|  A0  .. A15  (16线) --+========================>| B-Side        A-Side +========================>| addr[15:0]  (Input)    |
|  /RD, /WR, /CS, CLK --+========================>| B-Side        A-Side +========================>| ctrl_sigs   (Input)    |
|  D0  .. D7    (8线) <-+========================>| B-Side  <-->  A-Side +<=======================>| data[7:0]   (InOut)    |
|  VCC (+5V) / GND   ---+---> 接转换器 VccB / GND | VccB=5V      VccA=3.3V <--- 接 FPGA 3.3V / GND |                        |
+-----------------------+                         +----------------------+                         +------------------------+
```

为什么用 FPGA 能轻松“骗过”Game Boy，而普通低速单片机往往力不从心？算一笔**硬件时序账**就一目了然：
- Game Boy 的主时钟为 `4.194304 MHz`，每条总线读写周期（1 个 M-Cycle = 4 个时钟周期）耗时约 **`954 ns`**，有效读窗口大约在 **`250 ns ~ 450 ns`** 量级。
- Artix-7 FPGA 运行在 **`100 MHz`**，单个时钟周期仅 **`10 ns`**！这意味着在 Game Boy 仅仅完成一次地址稳定的瞬间，FPGA 内部已经可以走完 20~40 个时钟周期——足够完成跨时钟域同步、地址译码、状态机计数、片上 Block RAM（BRAM）查表并将数据稳定送上 `D0–D7` 总线。

> [!WARNING]
> **硬件实验常见坑点与避坑指南（必读）**
> 1. **严禁 5V 直连 3.3V FPGA 引脚**：初代 Game Boy（DMG）与 Game Boy Pocket/Color 的卡带总线均工作在 **5V** 电平，而 Xilinx Artix-7 等现代 FPGA 的 I/O 绝对最大耐压通常仅为 **3.6V**。省略 `TXS0108E` 等电平转换器直接飞线，极易在通电瞬间永久击穿 FPGA 芯片引脚！
> 2. **三态总线冲突（Bus Contention）**：当 Game Boy 访问内部 VRAM（`0x8000–0x9FFF`）、WRAM（`0xC000–0xDFFF`）或片上 Boot ROM（`0x0000–0x00FF`）时，外部卡带 **绝对不能** 驱动 `D0–D7` 数据线，必须将其置为高阻态（`8'hZZ`）！只有当 `/RD == 0` 且 `A15 == 0`（即地址落在卡带 ROM 区间 `0x0000–0x7FFF`，且避开 Boot ROM 激活期冲突，实际上 DMG 硬件会在 Boot ROM 激活时屏蔽外部 ROM 输出，但在自制卡带上仍需严格按 `rd_n == 0` 控制三态输出使能）时才输出数据，否则会造成总线电平打架、发热甚至死机。
> 3. **跨时钟域亚稳态（Metastability）**：Game Boy 的 `/RD` 和 `A0–A15` 与 FPGA 本地 100 MHz 晶振完全异步，工程实现中必须用两级触发器（2-FF Synchronizer）对 `/RD` 做边沿同步检测，否则可能把同一次 `0x0133` 读取误计数为多次，导致状态机提前翻转！

### 4.2 FPGA 核心状态机教学版 Verilog 模型

下面是一段与本课原理对应的教学简化版 Verilog HDL 核心模块（参考 stacksmashing 公开的 `gameboy-fpga-cartridge` 设计思路重构为可读教学模型），展示 FPGA 如何用简短的同步硬件逻辑实现“第一轮给自定义 Logo、第二轮给校验参考 Logo”：

```verilog
// 教学概念模型：Game Boy FPGA 主动式卡带状态机核心（Verilog-2001）
// 仅用于硬件总线时序与 TOCTOU 原理教学，实际板级工程需补充完整 BRAM 与引脚约束
module gb_cart_fsm (
    input  wire        clk_100m,    // FPGA 100 MHz 本地系统时钟
    input  wire        gb_rst_n,    // Game Boy 复位信号（低电平有效）
    input  wire        gb_rd_n,     // Game Boy 读使能信号 /RD（低电平有效）
    input  wire [15:0] gb_addr,     // Game Boy 16 位地址总线 A15..A0
    inout  wire [7:0]  gb_data      // Game Boy 8 位双向数据总线 D7..D0
);

    // 1. 对异步 /RD 与地址总线同步打拍对齐，防止跨时钟域亚稳态与多比特偏斜，并检测 /RD 上升沿
    reg [2:0]  rd_sync;
    reg [15:0] addr_sync0;
    reg [15:0] addr_sync1;
    reg [15:0] addr_latched;
    always @(posedge clk_100m or negedge gb_rst_n) begin
        if (!gb_rst_n) begin
            rd_sync      <= 3'b111;
            addr_sync0   <= 16'h0000;
            addr_sync1   <= 16'h0000;
            addr_latched <= 16'h0000;
        end else begin
            rd_sync    <= {rd_sync[1:0], gb_rd_n};
            addr_sync0 <= gb_addr;
            addr_sync1 <= addr_sync0;
            // 在 /RD 有效期间锁存已同步稳定的地址，避免 /RD 拉高后外部地址立刻跳变导致误判
            if (rd_sync[1] == 1'b0)
                addr_latched <= addr_sync1;
        end
    end
    wire rd_active  = (rd_sync[1] == 1'b0);                       // 当前处于有效读周期
    wire rd_posedge = (rd_sync[2] == 1'b0 && rd_sync[1] == 1'b1); // 读周期刚结束

    // 2. 状态标志位：记录 0x0104..0x0133 的第 1 轮读取是否已完成
    reg logo_first_pass_done;
    always @(posedge clk_100m or negedge gb_rst_n) begin
        if (!gb_rst_n) begin
            logo_first_pass_done <= 1'b0;                   // 上电复位后回到第 1 轮状态
        end else if (rd_posedge && addr_latched == 16'h0133) begin
            // 当 CPU 读完 Logo 最后一个字节 0x0133 时，依据锁存地址翻转为第 2 轮状态
            logo_first_pass_done <= 1'b1;
        end
    end

    // 3. 根据同步后的地址与状态位选择输出字节（占位常量代表片上 BRAM 查表）
    wire in_rom_range  = (addr_sync1[15] == 1'b0);          // 0x0000..0x7FFF 属于卡带 ROM
    wire in_logo_range = (addr_sync1 >= 16'h0104) && (addr_sync1 <= 16'h0133);

    wire [7:0] custom_logo_byte = 8'hAA;                    // 实际工程接入自定义 Logo BRAM
    wire [7:0] ref_logo_byte    = 8'h55;                    // 实际工程接入参考校验 Logo BRAM
    wire [7:0] game_rom_byte    = 8'h00;                    // 实际工程接入主程序 ROM BRAM

    reg [7:0] out_byte;
    always @(*) begin
        if (in_logo_range)
            out_byte = logo_first_pass_done ? ref_logo_byte : custom_logo_byte;
        else
            out_byte = game_rom_byte;
    end

    // 4. 三态总线控制：仅在有效读卡带 ROM 区间时驱动数据线，其余时刻高阻态断开
    assign gb_data = (rd_active && in_rom_range) ? out_byte : 8'hZZ;

endmodule
```

请重点品味第 1、2 段 `always` 块中的核心逻辑：先把异步的 `/RD` 与 `gb_addr` 同步打拍对齐，并在读周期有效期间将稳定地址锁存到 `addr_latched`；**只要监测到 `/RD` 上升沿且锁存地址 `addr_latched` 为 Logo 末尾 `0x0133`，`logo_first_pass_done` 便立刻置为 `1`**（不受 `/RD` 拉高后外部地址总线迅速切往下一周期的干扰）。于是几秒后当 Boot ROM 播完动画、重新回头读取 `0x0104–0x0133` 做校验时，多路选择器已经悄无声息地把输出切换到了参考 Logo！

---

## 五、零硬件本地复现：Python 启动仿真与现代 Secure Boot 防御加固

即便手头没有 Digilent Arty A7 FPGA 和老式 Game Boy，我们也能用纯 Python 精准复现今天学到的全部底层细节：
1. 严格按照 Game Boy 真实的 **`4×4` 半字节分块规范**，把 `48×8` 自定义教学图案编码为 48 字节并还原解码；
2. 完整实现 `0x014D` 头部校验和的生成与 Boot ROM `sum + 0x19 == 0 (mod 256)` 核验；
3. 对比 **原始 DMG 双读取 Boot ROM（存在 TOCTOU）** 与 **现代加固版 Boot ROM（单次读入片上缓冲区后对同一副本校验）** 面对同一张 FPGA 状态机卡带时的截然不同结果！

将下面代码保存为 `gb_boot_sim.py` 并直接用 `python3 gb_boot_sim.py` 运行（所有点阵均为原创教学文字 `GB-BOOT` 与 `FPGA LAB`，不涉及任何受版权保护的商业 ROM 数据）：

```python
#!/usr/bin/env python3
"""
Game Boy (DMG-01) Boot ROM 启动校验与双读取 TOCTOU 机制教学仿真器
完全遵循 Pan Docs 公开的 48x8 1bpp Logo 编码与 0x014D 头部校验和规范。
"""

# 48x8 像素点阵：8 行 × 48 列（'#'=1, '.'=0）
REF_LOGO_ART = [
    ".###..####........####...###...###..#####.......",
    "#.....#...#.......#...#.#...#.#...#...#.........",
    "#..##.####..#####.####..#...#.#...#...#.........",
    "#...#.#...#.......#...#.#...#.#...#...#.........",
    ".###..####........####...###...###....#.........",
    "................................................",
    "................................................",
    "................................................",
]

CUSTOM_LOGO_ART = [
    "#####.####...###...###....#......###..####......",
    "#.....#...#.#.....#...#...#.....#...#.#...#.....",
    "####..####..#..##.#####...#.....#####.####......",
    "#.....#.....#...#.#...#...#.....#...#.#...#.....",
    "#.....#......###..#...#...#####.#...#.####......",
    "................................................",
    "################################################",
    "................................................",
]


def encode_gb_logo(art_rows: list[str]) -> bytes:
    """将 48x8 点阵编码为 Game Boy 0x0104-0x0133 的 48 字节 4x4 半字节块格式。"""
    assert len(art_rows) == 8 and all(len(r) == 48 for r in art_rows)
    out = bytearray()
    # 上半部分（行 0..3）占前 24 字节，下半部分（行 4..7）占后 24 字节
    for y_base in (0, 4):
        # 每半部分横向分为 12 个 4x4 像素块，每块占 2 字节（4 个半字节）
        for chunk in range(12):
            x_base = chunk * 4
            nibbles = []
            for dy in range(4):
                val = 0
                for dx in range(4):
                    bit = 1 if art_rows[y_base + dy][x_base + dx] == "#" else 0
                    val = (val << 1) | bit
                nibbles.append(val)
            # 第 0、1 行拼成第 1 字节；第 2、3 行拼成第 2 字节
            out.append((nibbles[0] << 4) | nibbles[1])
            out.append((nibbles[2] << 4) | nibbles[3])
    return bytes(out)


def decode_gb_logo(logo_bytes: bytes) -> list[str]:
    """将 48 字节 Game Boy 卡带 Logo 解码还原为 48x8 点阵字符画。"""
    assert len(logo_bytes) == 48
    grid = [["." for _ in range(48)] for _ in range(8)]
    for half_idx, y_base in enumerate((0, 4)):
        base_off = half_idx * 24
        for chunk in range(12):
            b0 = logo_bytes[base_off + chunk * 2]
            b1 = logo_bytes[base_off + chunk * 2 + 1]
            rows_nibble = [(b0 >> 4) & 0xF, b0 & 0xF, (b1 >> 4) & 0xF, b1 & 0xF]
            for dy, nib in enumerate(rows_nibble):
                for dx in range(4):
                    if (nib >> (3 - dx)) & 1:
                        grid[y_base + dy][chunk * 4 + dx] = "#"
    return ["".join(row) for row in grid]


def calc_header_checksum(header_0134_to_014c: bytes) -> int:
    """计算 Game Boy 卡带头 0x014D 校验和（覆盖 0x0134..0x014C 共 25 字节）。"""
    assert len(header_0134_to_014c) == 25
    checksum = 0
    for b in header_0134_to_014c:
        checksum = (checksum - b - 1) & 0xFF
    return checksum


def verify_header_checksum(header_0134_to_014d: bytes) -> bool:
    """复现 DMG Boot ROM 的真实校验逻辑：sum(0x0134..0x014D) + 0x19 == 0 (mod 256)。"""
    assert len(header_0134_to_014d) == 26
    return ((sum(header_0134_to_014d) + 0x19) & 0xFF) == 0


class SmartFPGACartridge:
    """模拟具备总线读取计数状态机的 FPGA 卡带（演示 TOCTOU 机理）。"""

    def __init__(self, first_logo: bytes, second_logo: bytes, title: bytes):
        self.first_logo = first_logo
        self.second_logo = second_logo
        self.logo_read_pass = 0  # 记录 0x0104..0x0133 完成读取的轮次
        # 构造 0x0134..0x014C（25 字节标题与配置区）并自动计算 0x014D 校验和
        meta = title.ljust(25, b"\x00")[:25]
        self.meta_and_csum = meta + bytes([calc_header_checksum(meta)])

    def read_byte(self, addr: int) -> int:
        if 0x0104 <= addr <= 0x0133:
            idx = addr - 0x0104
            # 第 1 轮返回自定义显示 Logo，第 2 轮及以后切换为 Boot ROM 期望的参考 Logo
            data = self.first_logo if self.logo_read_pass == 0 else self.second_logo
            val = data[idx]
            if addr == 0x0133:
                self.logo_read_pass += 1
            return val
        if 0x0134 <= addr <= 0x014D:
            return self.meta_and_csum[addr - 0x0134]
        return 0xFF


def run_boot_rom(cart: SmartFPGACartridge, expected_logo: bytes, hardened: bool = False):
    """仿真 DMG Boot ROM 启动流程；hardened=True 启用“单次读取+内部缓冲校验”防御。"""
    mode = "加固版 Boot ROM（单次读取内部缓冲）" if hardened else "原始 DMG Boot ROM（两次总线读取 TOCTOU）"
    print(f"=== {mode} ===")

    # 步骤 1：首次从外部卡带总线读取 0x0104..0x0133 并拷贝至内部 VRAM 显示
    vram_logo = bytes(cart.read_byte(a) for a in range(0x0104, 0x0134))
    print("[Pass 1] 屏幕滚动显示的 Logo（来自本次总线读取）：")
    for line in decode_gb_logo(vram_logo)[:7]:
        print("  " + line)

    # 步骤 2：校验 Logo
    if hardened:
        # 防御做法：直接校验已经读入可信内部缓冲区的副本，绝不二次信任外部总线
        checked_logo = vram_logo
    else:
        # 原始 DMG 行为：动画结束后再次通过外部总线读取 0x0104..0x0133 进行比对
        checked_logo = bytes(cart.read_byte(a) for a in range(0x0104, 0x0134))

    logo_ok = (checked_logo == expected_logo)
    header_slice = bytes(cart.read_byte(a) for a in range(0x0134, 0x014E))
    csum_ok = verify_header_checksum(header_slice)

    print(f"[Check] Logo 字节比对: {'PASS' if logo_ok else 'FAIL'} | 0x014D 头部校验和: {'PASS' if csum_ok else 'FAIL'}")
    if logo_ok and csum_ok:
        print("[Result] 写入 0xFF50=0x01 卸载 Boot ROM -> 跳转 0x0100 启动卡带程序！\n")
    else:
        print("[Result] 校验失败 -> 进入死循环锁死（CPU 停机）！\n")


if __name__ == "__main__":
    ref_logo = encode_gb_logo(REF_LOGO_ART)
    custom_logo = encode_gb_logo(CUSTOM_LOGO_ART)
    print(f"编码后参考 Logo 长度: {len(ref_logo)} 字节，前 8 字节 Hex: {ref_logo[:8].hex(' ')}\n")

    # 实验 1：原始 DMG 双读取流程遇到状态机 FPGA 卡带
    cart1 = SmartFPGACartridge(custom_logo, ref_logo, b"FPGA_LAB")
    run_boot_rom(cart1, expected_logo=ref_logo, hardened=False)

    # 实验 2：加固版单次读取 Boot ROM 拦截同一张状态机卡带
    cart2 = SmartFPGACartridge(custom_logo, ref_logo, b"FPGA_LAB")
    run_boot_rom(cart2, expected_logo=ref_logo, hardened=True)
```

本地运行输出示例：

```text
编码后参考 Logo 长度: 48 字节，前 8 字节 Hex: 78 98 32 ba c2 c2 00 f0

=== 原始 DMG Boot ROM（两次总线读取 TOCTOU） ===
[Pass 1] 屏幕滚动显示的 Logo（来自本次总线读取）：
  #####.####...###...###....#......###..####......
  #.....#...#.#.....#...#...#.....#...#.#...#.....
  ####..####..#..##.#####...#.....#####.####......
  #.....#.....#...#.#...#...#.....#...#.#...#.....
  #.....#......###..#...#...#####.#...#.####......
  ................................................
  ################################################
[Check] Logo 字节比对: PASS | 0x014D 头部校验和: PASS
[Result] 写入 0xFF50=0x01 卸载 Boot ROM -> 跳转 0x0100 启动卡带程序！

=== 加固版 Boot ROM（单次读取内部缓冲） ===
[Pass 1] 屏幕滚动显示的 Logo（来自本次总线读取）：
  #####.####...###...###....#......###..####......
  #.....#...#.#.....#...#...#.....#...#.#...#.....
  ####..####..#..##.#####...#.....#####.####......
  #.....#.....#...#.#...#...#.....#...#.#...#.....
  #.....#......###..#...#...#####.#...#.####......
  ................................................
  ################################################
[Check] Logo 字节比对: FAIL | 0x014D 头部校验和: PASS
[Result] 校验失败 -> 进入死循环锁死（CPU 停机）！
```

### 5.1 防御与工程启示：现代 Secure Boot 如何根治总线级 TOCTOU？

从蓝队与固件安全设计视角看，Game Boy 的案例为我们留下了三条写进现代芯片安全手册的铁律：

1. **单次读取到片上可信存储（Read-Once into Internal SRAM）**：绝不要把外部总线（SPI Flash、SD 卡、外部并行卡带）当作不可变的静态内存。正确的 Bootloader 必须**先将外部镜像一次性完整搬运到片上内部 SRAM**，随后**只校验内部 SRAM 中的副本**，验签通过后也**只执行该内部副本**。
2. **用非对称密码学签名替代静态魔数与弱校验和**：固定魔数和 8 位累加校验和只能防止“接触不良引起的随机位翻转”（就像当年吹一吹卡带金手指才能开机一样），根本无法抵御主动篡改；现代安全启动统一使用固化在芯片 OTP/eFuse 中的公钥哈希配合 RSA-PSS / ECDSA / Ed25519 验证整个启动镜像。
3. **启动后及时锁定敏感区域（借鉴 `0xFF50` 的超前思维）**：有趣的是，Game Boy 写 `0xFF50` 卸载片上 Boot ROM 的机制其实非常具有前瞻性——现代芯片在离开 Boot ROM 进入下一阶段固件前，同样会通过写一次锁定寄存器（Write-Once Lock）关闭片上密钥槽或调试接口，防止后续不可信代码读取机密。

> [!TIP]
> **逆向视角衔接：在 Ghidra 中审查嵌入式 Bootloader 的实战技巧**
> 当你日后逆向一台物联网设备或路由器固件的 Bootloader 时，可以专门盯住对外部存储（如 `spi_flash_read()`、`emmc_read()`）的调用交叉引用（XREF）：如果发现同一段固件偏移在 `verify_signature()` 之前被读了一次、在 `load_and_boot()` 时又被重新从外设读了一次，请立即停下来检查——你很可能正面对一个真实硬件世界里的“Game Boy 式 Double-Fetch”高危安全缺陷！

---

## 课后动手小练习

### 练习 1：手工验证 `0x014D` 头部校验和的数学性质

假设某张教学用 Game Boy 自制 ROM 的头部区域 `0x0134–0x014C`（共 25 字节）全部填充为 `0x00`。请不借助脚本，心算或笔算出 `0x014D` 字节应填入什么十六进制数值，才能让 DMG Boot ROM 校验通过，并用 Python 验证。

<details>
<summary>点击查看参考答案与解析</summary>

1. **公式推导**：
   - `0x0134` 到 `0x014C` 共有 `0x014C - 0x0134 + 1 = 25`（即 `0x19`）个字节。
   - 按 `x = (x - b - 1) & 0xFF` 循环 25 次，当所有 `b = 0` 时，相当于连续减 25 次 1：
     $$x = (0 - 25) \bmod 256 = 231 = \text{0xE7}$$
2. **反向代入 Boot ROM 校验式验证**：
   - `sum(0x0134..0x014D) + 0x19 = (0 + 0xE7) + 0x19 = 0x100`
   - `0x100 & 0xFF == 0x00` → 校验通过！
3. **Python 一行验证**：
   ```bash
   python3 -c 'h=bytes(25); c=0; exec("for b in h: c=(c-b-1)&0xFF"); print(hex(c), (sum(h)+c+0x19)&0xFF)'
   # 输出：0xe7 0
   ```

</details>

### 练习 2：为什么 FPGA 只需要监测 `0x0133` 而无需单独为 `0x0104–0x0132` 设 48 个计数器？

在我们的 Verilog 状态机中，切换条件写的是 `rd_posedge && addr_latched == 16'h0133`。请思考：如果某次开机时 Boot ROM 读取顺序被修改成“从 `0x0133` 倒序读到 `0x0104`”，或者程序在启动后某处又顺手读了一次 `0x0104`，这个简单状态机会发生什么？你会如何改进它以提高鲁棒性？

<details>
<summary>点击查看参考答案与解析</summary>

1. **倒序读取的风险**：
   - 若 Boot ROM 从 `0x0133` 倒序读取，那么刚读完第 1 个字节 `0x0133`，`logo_first_pass_done` 就立刻被置为 `1`，导致剩余的 47 个字节（`0x0132..0x0104`）全都在第一轮就提前切成了参考 Logo，屏幕上会显示出拼接错乱的图案！
2. **改进思路（字节计数器法）**：
   - 改为使用一个 6 位计数器 `logo_read_cnt`（范围 0..63），每当 `rd_posedge && (addr_latched >= 16'h0104 && addr_latched <= 16'h0133)` 时执行 `logo_read_cnt <= logo_read_cnt + 1`。
   - 当且仅当累计读取次数达到 **48 次**（`logo_read_cnt == 6'd48`）后才将 `logo_first_pass_done` 锁存为 `1`（且达到 48 后停止累加防止溢出回绕）。这样无论 Boot ROM 是正序、倒序还是乱序读取这 48 字节，状态机都会精准在第 1 轮完整结束后再切换，同时游戏进入主循环后也不会因额外读取导致溢出翻转。

</details>

### 练习 3：修改仿真脚本验证“篡改标题后忘记重算校验和”的故障现象

在 `gb_boot_sim.py` 中，尝试将 `SmartFPGACartridge` 里的 `self.meta_and_csum` 构造完毕后，手动把第 0 个字节（游戏标题首字母 `0x0134`）加 1 而不更新末尾的 `0x014D` 校验和，重新运行脚本观察结果，并思考为何老式卡带金手指氧化接触不良时经常卡死在乱码 Logo 画面。

<details>
<summary>点击查看参考答案与解析</summary>

1. **实验现象**：
   - 即使 `Logo 字节比对` 显示 `PASS`，`0x014D 头部校验和` 也会立即变为 `FAIL`，Boot ROM 依然会进入死循环停机。
2. **与真实硬件现象的对应**：
   - 当 Game Boy 卡带金手指氧化或插槽松动导致某根数据线（如 `D2`）虚焊悬空时，CPU 在第一次读取 `0x0104–0x0133` 时读出的是错乱位图（屏幕滚下一块“黑方块/马赛克”），随后在第二次校验比对和 `0x014D` 校验和检查时必然不匹配，于是主机忠实地停在那个“马赛克方块”画面一动不动——这正是无数玩家童年“把卡带拔出来吹口气再插回去”的底层硬件真相！

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：本课起点（[查看通关向导](../../../LEARNING-PATH.md)） ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[拆解《宝可梦红》Game Boy 存档：银行切换、自定义编码与校验和逆向](./02-dissecting-pokemon-red-savegame.md)

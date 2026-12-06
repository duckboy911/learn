# 为 Game & Watch 构建自制固件与开发生态：备份、解锁与裸机移植工程（Bringing homebrew to the Game & Watch）

> 📍 **当前位置**：[首页](../../../README.md) › [🧭 通关向导](../../../LEARNING-PATH.md) › [阶段 5](../../README.md) › [方向目录](../README.md) › [5.5.3 Game & Watch 芯片固件提取（5 集）](./README.md) › 第 3 / 5 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [阶段 5：细分方向进阶（6 大方向全深度展开）](../../README.md) |
> | **所属课程** | [5.5.3 stacksmashing — Game & Watch Hacking](./README.md)（第 3 / 5 课） |
> | **原视频 / 课程直达** | [YouTube: Bringing homebrew to the Game & Watch](https://www.youtube.com/watch?v=-MzmoEFs0bQ&list=PLniOzp3l9V83WFWeg_FJHy-_tKdDhnUX8&index=3) ｜ [game-and-watch-backup](https://github.com/ghidraninja/game-and-watch-backup) ｜ [game-and-watch-base](https://github.com/ghidraninja/game-and-watch-base) ｜ [game-and-watch-retro-go](https://github.com/kbeckmann/game-and-watch-retro-go) |
> | **时长 / 章节范围** | 6:13（原厂固件备份与 RDP 解锁工作流、OpenOCD + SWD 烧录链、`game-and-watch-base` 裸机 SDK 架构、STM32H7B0 异构内存分区与 `Retro-Go` 模拟器移植工程） |
> | **前置知识** | 第 1–2 课 Game & Watch 硬件拆解与 DOOM 移植背景、ARM Cortex-M 裸机固件基础、SWD 调试口基本概念、C 语言指针与 Python 3 基础 |
> | **资料溯源与严谨度标注** | 基于本集原视频元数据与对应核心逆向技术原理编写，原样本逐帧细节与偏移请对照原视频；文中 STM32H7B0VBT6 内存映射、RDP 读写保护行为与 OCTOSPI 地址空间均严格依据 ST 官方参考手册 RM0455 核对，本地 VMA/LMA 内存布局审计与备份还原仿真脚本已在 Linux（Python 3.12）实测复现 |

## 本节学习目标

学完本课后，你将能够：

1. 完整梳理将一台封闭消费级嵌入式掌机（Nintendo Game & Watch: Super Mario Bros.）转化为**可重复烧录、可安全回滚的开源裸机开发平台**所需的端到端工程流水线（备份 → 解锁 → 基础板级驱动 → 应用移植 → 原厂还原）。
2. 深刻理解 **STM32H7 读出保护（RDP Level 0 / 1 / 2）** 的硬件状态机机制，讲清楚为什么从 **RDP Level 1 降级到 Level 0 会强制触发片上内部 Flash 整片擦除（Mass Erase）**，以及为何原厂镜像校验必须在解锁前完成。
3. 读懂 **STM32H7B0VBT6（ARM Cortex-M7）** 的异构存储架构（`ITCM`、`DTCM`、`128 KB 内部 Flash`、`1 MB AXI SRAM`、`OCTOSPI 外部 Flash`），熟练编写带 **VMA / LMA 分离** 的 GNU LD 链接脚本以攻克 128 KB 内部 Flash 瓶颈。
4. 掌握在紧凑嵌入式硬件上移植多平台模拟器（如 Konrad Beckmann 的 **`game-and-watch-retro-go`**）的核心系统优化策略：RGB565 双缓冲显存布局、Cortex-M7 数据缓存（D-Cache）与 LTDC/DMA 一致性管理，以及热路径代码进驻零等待 ITCM。

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **Homebrew** | 自制程序 / 自制固件 | 社区开发者在自有商业硬件上自行编译并运行的开源软件、工具或模拟器，强调开放学习与硬件复用 |
| **SWD (Serial Wire Debug)** | 串行线调试接口 | ARM Cortex-M 标准两线调试协议（`SWDIO` + `SWCLK` + `GND`），通过调试探针连接 OpenOCD 实现在线调试与烧录 |
| **OpenOCD** | 开源片上调试器 | 开源硬件调试桥接工具，将 GDB / 烧录脚本命令翻译为 ST-Link、Raspberry Pi GPIO 或 CMSIS-DAP 探针的底层 SWD 时序 |
| **RDP (Read-Out Protection)** | 读出保护 | STM32 芯片选项字节（Option Bytes）中的硬件防读取锁：Level 0 无保护、Level 1 禁止调试口读内部 Flash、Level 2 永久锁死不可逆 |
| **Mass Erase** | 整片擦除 | 将 Flash 存储器全部扇区一次性抹除为全 `0xFF` 的硬件操作；STM32 从 RDP1 降级为 RDP0 时由硬件强制执行以防止固件泄密 |
| **BSP (Board Support Package)** | 板级支持包 | 封装特定电路板外设初始化的底层驱动集合（如 `game-and-watch-base` 里的时钟、LCD、音频、按键与外部 Flash 驱动） |
| **ITCM / DTCM** | 指令 / 数据紧耦合内存 | ARM Cortex-M7 独占的零等待超高速片上 SRAM（STM32H7B0 为 64 KB ITCM @ `0x00000000` 与 128 KB DTCM @ `0x20000000`） |
| **AXI SRAM** | AXI 总线系统静态内存 | STM32H7B0 位于 `0x24000000` 的 1 MB 大容量片上 SRAM，支持 DMA 与 LTDC 显示控制器直接访问，常用于存放液晶双缓冲显存 |
| **OCTOSPI / XIP** | 八线 SPI / 片内就地执行 | STM32H7 高速外部 Flash 控制器，开启内存映射模式后将外部 SPI Flash 挂载至 `0x90000000`，允许 CPU 像读本地内存一样直接取指执行（Execute-In-Place） |
| **LTDC (LCD-TFT Display Controller)** | 液晶显示控制器 | STM32H7 内置硬件显示外设，通过专用 DMA 通道周期性从 AXI SRAM 帧缓冲区搬运像素流刷新 320×240 RGB 屏幕 |
| **VMA vs. LMA** | 运行地址 vs. 加载地址 | 链接脚本核心概念：段在程序**运行时**所在的内存地址叫 VMA（如 ITCM/DTCM），而断电保存时烧录在 Flash 中的地址叫 LMA（开机由启动代码搬运） |
| **Cache Coherency** | 缓存一致性 | Cortex-M7 开启 D-Cache 后，CPU 写入缓存的像素或音频数据可能尚未刷回 AXI SRAM，导致 DMA/LTDC 读到旧数据，必须显式维护缓存刷新 |

---

## 一、从“单次技术演示”到“可复现自制生态”：工程化的三大支柱

在前面两课中，stacksmashing 已经完成了两件惊艳硬件安全圈的事：拆解 2020 年任天堂 35 周年纪念版 **Game & Watch: Super Mario Bros.**，识别出主控 **STM32H7B0VBT6** 与外挂 **1 MB SPI Flash（MX25U8035F）**，并成功让经典游戏 DOOM 跑在了这块 2.36 英寸的小屏幕上。

然而，在真实硬件逆向与嵌入式研发领域，**“研究者自己手工跑通一次 Demo”** 与 **“让成千上万开发者安全、可逆地编译并运行自制软件（Homebrew）”** 之间，横亘着巨大的工程鸿沟。本课原视频（`Bringing homebrew to the Game & Watch`）展示的正是社区跨过这道鸿沟的三大开源基石：

1. **安全备份与解锁工具链（`ghidraninja/game-and-watch-backup`）**：将复杂的调试探针接线、原始固件保全、RDP 保护解锁与一键还原流程封装为自动化脚本，确保设备**可逆回滚**、不因误操作变砖。
2. **裸机板级基础工程（`ghidraninja/game-and-watch-base`）**：将 STM32H7B0 的时钟树、LTDC 屏幕刷新、SAI 音频输出、按键扫描与外部 Flash 驱动抽象成干净的 C 语言裸机模板，让开发者无需从零手搓寄存器。
3. **上层应用与模拟器生态（`kbeckmann/game-and-watch-retro-go`）**：以 Konrad Beckmann 移植的 **Retro-Go**（初期支持 NES，后续扩展至多款经典主机）为代表，证明了在这颗仅有 **128 KB 内部 Flash** 的芯片上，也能跑起完整、流畅、带图形菜单的复古游戏系统。

整个自制固件工程的生命周期可以用下面的标准流程图概括：

```mermaid
flowchart LR
    A["硬件接线: 连接 SWDIO SWCLK GND 至调试探针"] --> B["连通性自检: OpenOCD 识别 STM32H7B0 内核"]
    B --> C["双端固件备份: 转储外部 SPI Flash 与内部 128 KB Flash"]
    C --> D["摘要校验: 核对 SHA-256 确认备份镜像完好"]
    D --> E["解锁芯片: 降级 RDP1 至 RDP0 触发片上整片擦除"]
    E --> F["编译裸机工程: 基于 game-and-watch-base 构建 ELF 与 BIN"]
    F --> G["烧录运行: 写入内部与外部 Flash 运行 Retro-Go 等自制软件"]
    G --> H["安全回滚: 必要时通过备份镜像完整恢复原厂固件"]
```

---

## 二、原厂固件保全与 STM32 RDP 解锁生命周期（`game-and-watch-backup`）

### 2.1 为什么必须“先备份、后解锁”？——读懂 STM32H7 的三级 RDP 状态机

初学者接触 STM32 嵌入式逆向时，最容易踩的坑就是不理解 **读出保护（Read-Out Protection, RDP）** 的状态转移规则。在 ST 官方手册 **RM0455** 中，STM32H7B0 通过非易失的 **选项字节（Option Bytes）** 提供三个保护等级：

| RDP 等级 | 选项字节值 | SWD 调试口访问内部 Flash | 降级行为与硬件安全后果 | 逆向与开发定位 |
| :---: | :---: | :--- | :--- | :--- |
| **Level 0** | `0xAA` | **完全开放**（可自由读写擦除） | 已是最低等级 | **自制固件开发态**：可自由烧录、单步调试自制程序 |
| **Level 1** | 非 `0xAA` 且非 `0xCC` | **禁止直接读取**（保护原厂内部固件） | **允许降级回 Level 0，但硬件会强制触发内部 Flash 整片擦除（Mass Erase）！** | **商业出厂默认态**：Game & Watch 出厂即处于 RDP1 |
| **Level 2** | `0xCC` | **永久物理熔断禁用**（不可连接 SWD） | **完全不可逆！** 无法通过任何软件方式降级回 Level 1/0 | **高安防产线终态**：一旦误写，整颗 MCU 永久失去调试与重刷能力 |

这里藏着一个极其关键的因果关系：
- 如果你直接拿 OpenOCD 把 Game & Watch 从出厂的 **RDP Level 1** 解锁成 **RDP Level 0**，STM32H7B0 内部硬件安全逻辑会**自动将 128 KB 内部 Flash 全片清零擦除（全变 `0xFF`）**，从而彻底毁掉原厂启动与固件代码。
- 因此，`game-and-watch-backup` 将整个流程严格划分为 **5 个有序脚本阶段**：
  1. `1_sanity_check.sh`：检测主机工具链（`openocd`、`arm-none-eabi-gcc`、Python 依赖）与物理调试探针（ST-Link v2、Raspberry Pi GPIO 或 CMSIS-DAP）的 SWD 握手是否正常。
  2. `2_backup_flash.sh`：备份主板上外挂的 **1 MB 外部 SPI Flash（MX25U8035F）** 原始加密镜像（`flash_backup.bin`）。
  3. `3_backup_internal_flash.sh`：在**尚未触发 Mass Erase** 之前，将片上受 RDP1 保护的 **128 KB 内部 Flash** 安全转储为 `internal_flash_backup.bin`（本步背后的精妙密码学与 ITCM 内存机理，我们将在下一课第 4 课《How we dumped the firmware》中彻底展开剖析）。
  4. `4_unlock_device.sh`：校验前两步生成的备份文件大小与完整性无误后，修改选项字节将芯片从 **RDP1 降级为 RDP0**。此时片上内部 Flash 触发 Mass Erase，芯片彻底解锁为开放的 STM32H7 开发板。
  5. `5_restore.sh`：当开发者希望把设备还原回原厂状态时，按原样回写内部与外部 Flash 备份镜像。

### 2.2 调试探针接线与 OpenOCD 配置解剖

在 Game & Watch 主板背面，任天堂保留了一组未焊接排针的调试测试点（包含 `SWDIO`、`SWCLK`、`GND` 以及复位线 `NRST`）。硬件开发者通常使用 **ST-Link v2**、**CMSIS-DAP / Picoprobe** 或 **树莓派（Raspberry Pi）原生 GPIO** 通过杜邦线或弹簧测试针（Pogo Pins）免焊接触测试点，再用 **OpenOCD** 建立宿主机与 Cortex-M7 内核之间的通信隧道。

下面是一份高度精简、逐行注释的 **教学用 OpenOCD STM32H7 SWD 连接与烧录配置范本**（适用于授权测试的 STM32H7B0 开发板或已解锁硬件）：

```tcl
# 文件名：stm32h7b0_homebrew.cfg
# 用途：通过 OpenOCD 使用 ST-Link 探针经 SWD 接口连接 STM32H7B0 并执行只读校验或烧录

# 1. 指定调试探针驱动（若使用树莓派 GPIO 可替换为 bcm2835gpio / sysfsgpio）
source [find interface/stlink.cfg]

# 2. 显式选择两线制 SWD 传输协议（Game & Watch 主板未引出完整 5 线 JTAG）
transport select hla_swd

# 3. 设定工作区 SRAM 大小（OpenOCD 会在目标片上 RAM 中驻留高速 Flash 烧录算法）
set WORKAREASIZE 0x20000

# 4. 加载 OpenOCD 官方内置的 STM32H7 系列目标芯片定义
source [find target/stm32h7x.cfg]

# 5. 降低 SWD 时钟频率至 1000 kHz，提高飞线/弹簧针接触时的信号完整性与抗干扰能力
adapter speed 1000

# 6. 配置复位策略：若未接硬件 NRST 引脚，可使用软件内核复位（none separate）
reset_config none separate
```

当配置就绪后，开发者在宿主机终端通过 OpenOCD 命令行即可执行**非破坏性内核探测**或**解锁后的自制固件烧录与校验**：

```bash
# 示例 A：仅初始化并探测芯片 IDCODE 与当前暂停状态（不修改任何 Flash 数据）
openocd -f stm32h7b0_homebrew.cfg \
  -c "init" \
  -c "halt" \
  -c "reg pc" \
  -c "reg sp" \
  -c "shutdown"

# 示例 B：设备处于 RDP Level 0（已解锁状态）时，烧录裸机 ELF/BIN 并逐字节回读校验
openocd -f stm32h7b0_homebrew.cfg \
  -c "init" \
  -c "reset halt" \
  -c "flash write_image erase build/homebrew_demo.bin 0x08000000" \
  -c "verify_image build/homebrew_demo.bin 0x08000000" \
  -c "reset run" \
  -c "shutdown"
```

> [!WARNING]
> **硬件调试与解锁四大高危避坑指南**：
> 1. **严禁触碰 RDP Level 2（`0xCC`）**：手动修改 STM32 选项字节时务必反复核对掩码与数值。RDP Level 2 是不可逆熔断态，一旦写入，SWD 接口将被永久物理封锁，芯片无法再调试或重刷。
> 2. **警惕供电冲突与逻辑电平**：调试探针供电（通常为 3.3V）绝对不能与板载锂电池及 USB-C 供电形成反灌冲突！实战中通常**断开内部电池排线**、仅使用 USB-C 稳定供电，且调试探针**只连 `SWDIO`、`SWCLK`、`GND`**（不接探针的 `3V3` 电源线，仅在探针需要电压参考 `VREF` 时连接参考端）。
> 3. **解锁前必须校验备份文件**：在执行 `4_unlock_device.sh` 前，务必确认备份出的内部 Flash 精确为 **131,072 字节（128 KB）**、外部 Flash 为 **1,048,576 字节（1 MB）**，且使用 `xxd` / `sha256sum` 检查并非全 `0x00` 或全 `0xFF` 的无效空转储，并将备份异地留存。
> 4. **避免过度热风与焊盘剥离**：主板 SWD 测试点面积极小，若无精细焊接经验，强烈建议使用 3D 打印夹具配合弹簧针（Pogo Pin），避免反复补焊扯断主板铜箔。

---

## 三、裸机 SDK 架构与 STM32H7B0 异构内存艺术（`game-and-watch-base`）

当芯片解锁进入 RDP Level 0 后，它本质上就是一块**自带彩色 IPS 液晶屏、扬声器、十字键和锂电池的高颜值 ARM Cortex-M7 开发板**。但要让自定义 C 代码跑起来，开发者必须直面 STM32H7B0VBT6 这颗“高主频、大内存、超小内部 Flash”奇特芯片的底层架构。

### 3.1 STM32H7B0VBT6 内存全景图：为什么 128 KB 是最大的紧箍咒？

意法半导体的 **STM32H7B0** 属于 H7 家族中的 **Value Line（超值线）**——ST 故意砍掉了昂贵的片上大容量 Flash（仅保留 **128 KB**），却完整保留了 **280 MHz ARM Cortex-M7 双发射超标量内核**、**1.4 MB 各类高速 SRAM** 以及带片上解密能力的 **OCTOSPI 外部存储总线**。

```text
+=================================================================================+
|           STM32H7B0VBT6 (ARM Cortex-M7 @ 280 MHz) 关键地址空间分布图            |
+---------------------------------------------------------------------------------+
| 物理地址区间               | 区域名称      | 容量     | 总线特性与自制固件用途   |
+----------------------------+---------------+----------+-------------------------+
| 0x0000_0000 - 0x0000_FFFF  | ITCMRAM       |   64 KB  | 零等待指令直连内核总线  |
|                            |               |          | -> 放模拟器/渲染热循环! |
+----------------------------+---------------+----------+-------------------------+
| 0x0800_0000 - 0x0801_FFFF  | INT_FLASH     |  128 KB  | 片上内部非易失 Flash    |
|                            |               |          | -> 中断向量表+核心驱动  |
+----------------------------+---------------+----------+-------------------------+
| 0x2000_0000 - 0x2001_FFFF  | DTCMRAM       |  128 KB  | 零等待数据直连内核总线  |
|                            |               |          | -> 主栈 MSP、.data/.bss |
+----------------------------+---------------+----------+-------------------------+
| 0x2400_0000 - 0x240F_FFFF  | AXI_SRAM      | 1024 KB  | 64-bit AXI 总线大内存   |
|                            | (SRAM1+2+3)   |  (1 MB)  | -> LTDC 320x240 双显存  |
|                            |               |          |    与 SAI 音频 DMA 缓冲 |
+----------------------------+---------------+----------+-------------------------+
| 0x4000_0000 - 0x5FFF_FFFF  | MMIO 外设区   |   外设   | RCC/GPIO/LTDC/SAI/OSPI  |
+----------------------------+---------------+----------+-------------------------+
| 0x9000_0000 - 0x900F_FFFF  | OCTOSPI1 映射 |  1 MB    | 外部 SPI Flash (XIP)    |
| (升级16MB后至0x90FF_FFFF)  | (EXT_FLASH)   | (原厂)   | -> 大型字库、游戏 ROM   |
+=================================================================================+
```

> [!TIP]
> **逆向视角衔接**：理解这张内存地图不仅能写自制程序，更是逆向分析所有 STM32H7 商业固件的“透视镜”！以后你在 Ghidra 里分析 STM32H7 固件时：
> - 看到 `Reset_Handler` 把一大段机器码从 `0x0800xxxx` 或 `0x9000xxxx` 拷贝到 `0x00000000` 并跳转过去，立刻就能认出那是 **ITCM 热点代码加载**；
> - 看到大量针对 `0x24000000` 的连续 `uint16_t` 像素写操作，基本就是 **LTDC RGB565 帧缓冲（Framebuffer）渲染逻辑**；
> - 看到初始化 `OCTOSPI` 进入 **Memory-Mapped Mode（内存映射模式）** 后直接读取 `0x90000000`，就是在访问外部 SPI Flash 里的资源或 XIP 代码！

### 3.2 `game-and-watch-base` 裸机板级驱动模块拆解

在 `ghidraninja/game-and-watch-base` 中，裸机启动后依次完成五大硬件子系统的初始化（完全不依赖 Linux 或 RTOS）：

1. **电源与时钟树（`PWR` + `RCC`）**：配置内部 LDO 电压等级（VOS0）与 PLL 倍频，将 Cortex-M7 主频拉升至 **280 MHz**，同时开启 `I-Cache`（16 KB）与 `D-Cache`（16 KB）以充分发挥性能。
2. **显示子系统（`SPI` 初始化屏幕控制器 + `LTDC` 刷屏）**：Game & Watch 的 2.36 寸 320×240 IPS 液晶屏需要两阶段驱动——开机先通过普通 SPI 命令序列发送面板寄存器配置唤醒屏幕，再开启 STM32 内置的 **LTDC（LCD-TFT Display Controller）**，以 60 Hz 垂直同步节拍持续从 `AXI_SRAM` 帧缓冲区拉取 RGB565 像素数据并驱动 RGB 并行接口。
3. **音频子系统（`SAI` + `DMA`）**：通过 **SAI（Serial Audio Interface）** 配合循环 DMA（Circular DMA）向板载小型扬声器输出 PWM/音频采样流，CPU 仅需在半传输中断（Half-Transfer）与全传输中断（Transfer-Complete）时填充下一帧 PCM 样本。
4. **按键与输入矩阵（`GPIO`）**：直接读取方向键（上下左右）、`A`/`B`、`GAME`/`TIME`/`PAUSE/SET` 和电源键对应的 GPIO 引脚状态，实现毫秒级低延迟轮询去抖。
5. **外部 Flash 内存映射（`OCTOSPI`）**：配置 Quad-SPI 4 线高速读取模式并切换为 **Memory-Mapped Mode**，使 `0x90000000` 起的整个外部 SPI Flash 对 CPU 透明可读甚至可直接执行代码（XIP）。

### 3.3 攻克 128 KB 瓶颈的核心武器：GNU LD 链接脚本（VMA 与 LMA 分离）

由于片上内部 Flash 仅有 128 KB，如果把所有代码、字库和模拟器 ROM 都默认塞进 `.text` / `.rodata`，链接器立刻就会报 `region 'FLASH' overflowed` 错误。

在 `game-and-watch-base` 和 `Retro-Go` 中，开发者通过定制 **GNU LD 链接脚本（`.ld`）** 与 **GCC 段属性（`__attribute__((section(...)))`）** 实现了精细的多区内存调度。请仔细阅读下面这份带完整注释的教学版链接脚本：

```ld
/* 文件名：STM32H7B0VB_homebrew.ld */
/* 用途：演示 STM32H7B0 异构内存分区与 ITCM/DTCM 的 VMA/LMA 分离技术 */

ENTRY(Reset_Handler)

/* 1. 声明物理存储区域边界（严格对应 RM0455） */
MEMORY
{
    ITCMRAM   (xrw) : ORIGIN = 0x00000000, LENGTH = 64K
    FLASH     (rx)  : ORIGIN = 0x08000000, LENGTH = 128K
    DTCMRAM   (xrw) : ORIGIN = 0x20000000, LENGTH = 128K
    AXISRAM   (xrw) : ORIGIN = 0x24000000, LENGTH = 1024K
    EXTFLASH  (rx)  : ORIGIN = 0x90000000, LENGTH = 1024K  /* 升级16MB芯片后改为 16384K */
}

/* 初始主栈顶设在 128 KB DTCM 最高端（向下生长，零等待栈访问） */
_estack = ORIGIN(DTCMRAM) + LENGTH(DTCMRAM);

SECTIONS
{
    /* 2. 中断向量表必须紧贴片上内部 Flash 起始地址 0x08000000 */
    .isr_vector :
    {
        . = ALIGN(4);
        KEEP(*(.isr_vector))
        . = ALIGN(4);
    } > FLASH

    /* 3. 核心驱动与启动代码放入 128 KB 内部 Flash */
    .text :
    {
        . = ALIGN(4);
        *(.text)
        *(.text*)
        *(.rodata)
        *(.rodata*)
        . = ALIGN(4);
    } > FLASH

    /* 4. 关键技巧：高频热循环运行在 ITCMRAM (VMA)，但断电镜像保存在 FLASH (LMA) */
    _siitcm = LOADADDR(.itcm_text);   /* 记录 LMA 源地址，供启动汇编拷贝 */
    .itcm_text :
    {
        . = ALIGN(4);
        _sitcm = .;                   /* ITCM 目标起始地址 0x00000000 */
        *(.itcm_text)
        *(.itcm_text*)
        . = ALIGN(4);
        _eitcm = .;                   /* ITCM 目标结束地址 */
    } > ITCMRAM AT > FLASH            /* 运行在 ITCMRAM，烧录在 FLASH！ */

    /* 5. 已初始化全局变量：运行在 DTCMRAM (VMA)，初始值存于 FLASH (LMA) */
    _sidata = LOADADDR(.data);
    .data :
    {
        . = ALIGN(4);
        _sdata = .;
        *(.data*)
        . = ALIGN(4);
        _edata = .;
    } > DTCMRAM AT > FLASH

    /* 6. 未初始化全局变量 (.bss)：不占 Flash 空间，开机清零即可 */
    .bss (NOLOAD) :
    {
        . = ALIGN(4);
        _sbss = .;
        *(.bss*)
        *(COMMON)
        . = ALIGN(4);
        _ebss = .;
    } > DTCMRAM

    /* 7. 大容量显存与 DMA 缓冲区放进 1 MB AXI SRAM（绝不能放 DTCM，DMA 无法直接高效共享） */
    .axi_fb (NOLOAD) :
    {
        . = ALIGN(32);                /* 32 字节对齐，严格匹配 Cortex-M7 D-Cache 缓存行大小! */
        *(.axi_fb*)
        . = ALIGN(32);
    } > AXISRAM

    /* 8. 大体积只读资源（模拟器 ROM、UI 位图、音频采样）全部卸荷到外部 SPI Flash */
    .extflash_rodata :
    {
        . = ALIGN(4);
        *(.extflash_rodata*)
        *(.extflash_text*)
        . = ALIGN(4);
    } > EXTFLASH
}
```

配套的 C 代码中，只需用简洁的宏标记函数和数组，就能把每一字节精准摆到最优物理存储区：

```c
#include <stdint.h>

/* 宏定义：精准控制代码与数据落入的链接段 */
#define ITCM_HOT_FUNC     __attribute__((section(".itcm_text"), noinline))
#define AXI_DMA_BUFFER    __attribute__((section(".axi_fb"), aligned(32)))
#define EXTFLASH_ASSET    __attribute__((section(".extflash_rodata")))

/* 1. 320x240 RGB565 双缓冲显存：单帧 153,600 B，双帧 307,200 B -> 放进 1 MB AXI SRAM */
AXI_DMA_BUFFER static uint16_t g_framebuffer[2][240 * 320];

/* 2. 大体积游戏/菜单位图资源 -> 放进 0x90000000 外部 SPI Flash，不占片上 128 KB Flash */
EXTFLASH_ASSET static const uint8_t g_ui_font_rom[16384] = { /* ... */ };

/* 3. 模拟器 CPU 译码核心循环 -> 放进 0x00000000 零等待 ITCM RAM，全速 280 MHz 执行 */
ITCM_HOT_FUNC void emu_cpu_step_frame(uint16_t *back_fb, uint32_t pixels)
{
    /* 演示填充一帧测试条纹；真实 Retro-Go 中此处为 6502/LR35902 PPU 逐行渲染 */
    for (uint32_t i = 0; i < pixels; ++i) {
        back_fb[i] = (uint16_t)((i & 0x1F) << 11);  /* RGB565 红色渐变 */
    }
    /*
     * 关键防御细节：Cortex-M7 开启 D-Cache 后，CPU 写入的显存数据可能仍滞留在
     * 16 KB 数据缓存中。在通知 LTDC 切换缓冲指针前，必须刷新缓存行写回 AXI SRAM！
     * 真实 CMSIS 调用：SCB_CleanDCache_by_Addr((uint32_t *)back_fb, pixels * sizeof(uint16_t));
     */
}
```

---

## 四、模拟器移植优化实战：`Retro-Go` 在极限资源下的性能密码

在本课视频后半段，stacksmashing 重点演示了社区核心贡献者 **Konrad Beckmann** 开发的 **`game-and-watch-retro-go`**（初期率先实现了满帧 NES 模拟，随后迅速扩展至 Game Boy / GBC / SMS / Game Gear 等平台）。在原厂仅 **1 MB 外部 Flash** 的严苛条件下，想要做到 **60 FPS 满帧、音频无爆音、菜单可即时存档（Save States）**，离不开四项经典嵌入式优化技术：

1. **RGB565 双缓冲与垂直同步（VSync Tear-Free Rendering）**：
   - 屏幕分辨率为 `320 × 240`，若使用 24 位 RGB888，单帧需要 `230,400 字节（225 KB）`；改用 **16 位 RGB565**（5 位红 + 6 位绿 + 5 位蓝）后，单帧降至 **`320 × 240 × 2 = 153,600 字节（150 KB）`**。
   - 在 1 MB 的 `AXI_SRAM` 中开辟前后两块缓冲（共 `300 KB`）：LTDC 硬件持续扫描前台缓冲，CPU 在后台缓冲完成当前帧渲染并调用 `SCB_CleanDCache_by_Addr()` 冲刷缓存后，在垂直消隐中断（Line/VSync IRQ）瞬间原子切换显存基址寄存器，彻底杜绝画面撕裂。
2. **D-Cache 缓存行对齐（32-Byte Alignment）防踩内存**：
   - ARM Cortex-M7 的数据缓存行（Cache Line）固定为 **32 字节**。如果一个 DMA 接收缓冲区没有按 32 字节对齐，调用 `SCB_InvalidateDCache_by_Addr()` 作废缓存行时，会连带把紧邻的普通变量一并清掉，造成极其隐蔽的“幽灵内存损坏”Bug！这就是前面链接脚本里刻意写 `ALIGN(32)` 的原因。
3. **ROM 压缩与即时解压**：
   - 原厂外部 Flash 仅有 1 MB（除去固件、UI 和菜单后，留给游戏 ROM 的空间只有几百 KB）。社区在 `Retro-Go` 中引入了 **LZ4 / LZMA** 等轻量高解压比算法：ROM 静态压缩存在外部 Flash 中，选中游戏时直接解压到剩余的 `AXI_SRAM` 中全速运行，无需等待慢速外部总线随机读取。
4. **时钟与低功耗休眠设计**：
   - 掌机依赖小容量内置锂电池供电。按下电源键时，`game-and-watch-base` 将当前存档快照写入非易失 Flash 保留区，关闭 LCD 背光与外设时钟并让 STM32H7 进入深度低功耗模式，保证待机续航。

> [!TIP]
> **逆向视角衔接（性能剖析反推架构）**：当你在逆向一款未知嵌入式图形/音视频设备固件时，一旦在反编译代码中看到 `0xE000EF6C`（`SCB->DCCMVAC`，按地址清理 D-Cache）或 `0xE000EF5C`（`SCB->DCIMVAC`，按地址作废 D-Cache）寄存器写入，周围 100% 存在 **DMA 缓冲区、显存刷新或高速外设数据搬运逻辑**，顺着传给它们的地址参数就能直奔核心数据流！

---

## 五、本地可复现实验：STM32H7B0 异构内存审计与 RDP 备份仿真器

即使你手头没有 Game & Watch 实物或 ST-Link 探针，也可以直接在 Linux/macOS/Windows 本地用 Python 3 完整复现本课的三大底层验证环节：
1. 校验 **ARM Cortex-M7 中断向量表**（Initial MSP 合法性、8 字节对齐与 Thumb 状态位 `LSB=1`）；
2. 以 **VMA（运行地址）+ LMA（烧录地址）双口径** 精确审计自制固件各段在 `ITCM` / `INT_FLASH` / `DTCM` / `AXI_SRAM` / `EXT_FLASH` 中的占用率，提前捕捉新手最常犯的 128 KB 内部 Flash 溢出陷阱；
3. 仿真 **RDP1 降级触发 Mass Erase → SHA-256 备份回写校验** 的全流程。

将以下完整脚本保存为 `gw_mem_planner.py` 并运行：

```python
#!/usr/bin/env python3
"""
STM32H7B0VBT6（Game & Watch 主控）自制固件 VMA/LMA 内存审计与备份还原仿真工具
用途：
1. 校验 ARM Cortex-M7 中断向量表（Initial MSP 与 Thumb Reset_Handler）
2. 精确区分 VMA（运行地址）与 LMA（加载/烧录地址），审计各异构存储区容量上限
3. 模拟解锁（RDP Level 1 -> Level 0 触发 Mass Erase）前后的 SHA-256 备份完整性校验
"""

import hashlib
import struct
from dataclasses import dataclass
from typing import Dict, List, Optional, Tuple

# STM32H7B0VBT6 官方内存映射表（依据 ST RM0455 参考手册）
# 格式: 区域名 -> (起始物理地址, 容量字节数, 用途说明)
STM32H7B0_REGIONS: Dict[str, Tuple[int, int, str]] = {
    "ITCMRAM":   (0x00000000,   64 * 1024, "零等待指令紧耦合内存（高频热循环）"),
    "INT_FLASH": (0x08000000,  128 * 1024, "片上内部 Flash（IVT、启动与外设驱动）"),
    "DTCMRAM":   (0x20000000,  128 * 1024, "零等待数据紧耦合内存（栈、.data/.bss）"),
    "AXI_SRAM":  (0x24000000, 1024 * 1024, "1 MB 大容量 SRAM（LTDC 双缓冲显存/DMA）"),
    "EXT_FLASH": (0x90000000, 1024 * 1024, "外部 OCTOSPI Flash（原厂 MX25U8035F 1 MB）"),
}


@dataclass
class SectionSpec:
    name: str                    # 链接段名称
    vma_region: str              # 运行期所在区域（VMA: Virtual/Run Memory Address）
    size: int                    # 段大小（字节）
    desc: str                    # 工程用途
    lma_region: Optional[str] = None  # 若 VMA 在易失 RAM 中且需开机拷贝，指定其非易失存储区（LMA）


def verify_cortex_m7_ivt(ivt_bytes: bytes) -> bool:
    """校验 ARM Cortex-M7 中断向量表前 4 个 32 位小端字。"""
    if len(ivt_bytes) < 16:
        raise ValueError("向量表长度不足 16 字节")

    # 按小端序解包：Initial_SP, Reset_Handler, NMI_Handler, HardFault_Handler
    sp, reset_vec, nmi_vec, hf_vec = struct.unpack("<4I", ivt_bytes[:16])

    dtcm_start, dtcm_size, _ = STM32H7B0_REGIONS["DTCMRAM"]
    axi_start, axi_size, _ = STM32H7B0_REGIONS["AXI_SRAM"]
    flash_start, flash_size, _ = STM32H7B0_REGIONS["INT_FLASH"]

    # 1) 检查栈顶指针是否落在合法 SRAM（DTCM 或 AXI SRAM）内且满足 AAPCS 8 字节对齐
    sp_in_dtcm = dtcm_start < sp <= (dtcm_start + dtcm_size)
    sp_in_axi = axi_start < sp <= (axi_start + axi_size)
    sp_ok = (sp_in_dtcm or sp_in_axi) and (sp % 8 == 0)

    # 2) 检查 Reset_Handler 是否带 Thumb 状态位 (LSB == 1) 且真实入口在片上 Flash 内
    thumb_ok = (reset_vec & 1) == 1
    reset_entry = reset_vec & ~1
    entry_ok = flash_start <= reset_entry < (flash_start + flash_size)

    print("=== [步骤 1] ARM Cortex-M7 中断向量表 (IVT) 合法性审计 ===")
    print(f"  Initial_SP    = 0x{sp:08X} -> {'[PASS] 合法 SRAM 栈顶 (8B 对齐)' if sp_ok else '[FAIL] 非法栈指针'}")
    print(f"  Reset_Handler = 0x{reset_vec:08X} -> 实际入口 0x{reset_entry:08X} "
          f"({'[PASS] Thumb=1 且位于内部 Flash' if (thumb_ok and entry_ok) else '[FAIL] 入口异常'})")
    print(f"  NMI / HardFlt = 0x{nmi_vec:08X} / 0x{hf_vec:08X}")
    return sp_ok and thumb_ok and entry_ok


def audit_memory_layout(title: str, sections: List[SectionSpec]) -> bool:
    """按 VMA 与 LMA 双口径检查各链接段是否超出 STM32H7B0VBT6 物理容量上限。"""
    print(f"\n=== [步骤 2] 内存分区容量审计（含 VMA/LMA 双计）：{title} ===")
    usage: Dict[str, int] = {k: 0 for k in STM32H7B0_REGIONS}
    all_ok = True

    for sec in sections:
        # 任何段必然占用其 VMA 运行区空间
        usage[sec.vma_region] += sec.size
        # 若该段是开机从非易失 Flash 搬运到 RAM 的镜像（如 .itcm_text、.data），还必须计入其 LMA 区域！
        if sec.lma_region is not None and sec.lma_region != sec.vma_region:
            usage[sec.lma_region] += sec.size

    for region, (base, limit, _) in STM32H7B0_REGIONS.items():
        used = usage[region]
        pct = (used / limit) * 100.0
        status = "OK" if used <= limit else "OVERFLOW!"
        if used > limit:
            all_ok = False
        filled = min(20, int(round(pct / 5.0)))
        bar = "#" * filled + "-" * (20 - filled)
        print(f"  {region:<10} @ 0x{base:08X} | {used:>7,} / {limit:>9,} B "
              f"({pct:5.1f}%) [{bar}] {status}")
    return all_ok


def simulate_backup_unlock_restore() -> None:
    """仿真 game-and-watch-backup 流程：备份校验 -> RDP1 降级触发整片擦除 -> 还原验证。"""
    print("\n=== [步骤 3] RDP1 解锁 Mass Erase 风险与 SHA-256 备份还原仿真 ===")
    # 构造 128 KB 模拟原厂内部 Flash（纯教学无害占位数据）
    factory_internal_flash = bytearray(b"\xAA" * (128 * 1024))
    factory_internal_flash[0:16] = struct.pack("<4I", 0x20020000, 0x08000181, 0x080001A1, 0x080001A5)

    # 1) 解锁前先保存完整镜像并记录 SHA-256 指纹
    backup_blob = bytes(factory_internal_flash)
    backup_sha256 = hashlib.sha256(backup_blob).hexdigest()
    print(f"  [备份完成] internal_flash_backup.bin (131,072 B)")
    print(f"             SHA-256 = {backup_sha256}")

    # 2) 执行 RDP Level 1 -> Level 0 解锁：STM32 硬件强制将内部 Flash 整片擦除为 0xFF
    chip_internal_flash = bytearray(b"\xFF" * (128 * 1024))
    wiped_sha256 = hashlib.sha256(chip_internal_flash).hexdigest()
    print(f"  [RDP 解锁] RDP1 -> RDP0 已触发硬件 Mass Erase（全片变为 0xFF）")
    print(f"             擦除后片上 SHA-256 = {wiped_sha256[:24]}...")

    # 3) 通过 OpenOCD 回写备份镜像并二次比对摘要
    chip_internal_flash[:] = backup_blob
    restored_sha256 = hashlib.sha256(chip_internal_flash).hexdigest()
    matched = (restored_sha256 == backup_sha256)
    print(f"  [原厂还原] 回写校验结果 = {'[PASS] 字节级完全一致' if matched else '[FAIL] 校验不一致'}")


if __name__ == "__main__":
    # 构造合法 Cortex-M7 中断向量表：栈顶 0x20020000 (DTCM 顶)，Reset_Handler 0x08000181
    sample_ivt = struct.pack("<4I", 0x20020000, 0x08000181, 0x080001A1, 0x080001A5)
    verify_cortex_m7_ivt(sample_ivt)

    # 场景 A：规范 VMA/LMA 分区（ITCM 热循环与 .data 均从 Flash 搬运，ROM 资源入外部 Flash）
    good_layout = [
        SectionSpec(".isr_vector",     "INT_FLASH",    512, "中断向量表"),
        SectionSpec(".text_drivers",   "INT_FLASH",  73728, "启动代码 + LTDC/SAI/OCTOSPI 驱动"),
        SectionSpec(".itcm_emu_core",  "ITCMRAM",    40960, "模拟器核心译码热循环", lma_region="INT_FLASH"),
        SectionSpec(".data_init",      "DTCMRAM",     8192, "已初始化全局变量",     lma_region="INT_FLASH"),
        SectionSpec(".bss_and_stack",  "DTCMRAM",    90112, "零初始化区与主栈（不占 Flash）"),
        SectionSpec(".ltdc_fb_double", "AXI_SRAM",  307200, "320x240 RGB565 双缓冲显存 (2x150KB)"),
        SectionSpec(".audio_dma_buf",  "AXI_SRAM",   16384, "SAI 音频 DMA 环形缓冲"),
        SectionSpec(".extflash_roms",  "EXT_FLASH", 786432, "自制游戏 ROM 与 UI 字体资源 (768 KB)"),
    ]
    audit_memory_layout("场景 A：Retro-Go 风格规范内存布局", good_layout)

    # 场景 B：常见新手错误——忘记指定 .extflash 段，将 160 KB 游戏资源塞入 128 KB 内部 Flash
    bad_layout = [
        SectionSpec(".isr_vector",     "INT_FLASH",    512, "中断向量表"),
        SectionSpec(".text_drivers",   "INT_FLASH",  73728, "驱动与主程序"),
        SectionSpec(".rodata_rom_err", "INT_FLASH", 163840, "误放进内部 Flash 的 160 KB ROM 数组!"),
    ]
    audit_memory_layout("场景 B：未分离外部段导致 128 KB 内部 Flash 溢出", bad_layout)

    simulate_backup_unlock_restore()
```

### 本地实测运行输出

```text
$ python3 gw_mem_planner.py
=== [步骤 1] ARM Cortex-M7 中断向量表 (IVT) 合法性审计 ===
  Initial_SP    = 0x20020000 -> [PASS] 合法 SRAM 栈顶 (8B 对齐)
  Reset_Handler = 0x08000181 -> 实际入口 0x08000180 ([PASS] Thumb=1 且位于内部 Flash)
  NMI / HardFlt = 0x080001A1 / 0x080001A5

=== [步骤 2] 内存分区容量审计（含 VMA/LMA 双计）：场景 A：Retro-Go 风格规范内存布局 ===
  ITCMRAM    @ 0x00000000 |  40,960 /    65,536 B ( 62.5%) [############--------] OK
  INT_FLASH  @ 0x08000000 | 123,392 /   131,072 B ( 94.1%) [###################-] OK
  DTCMRAM    @ 0x20000000 |  98,304 /   131,072 B ( 75.0%) [###############-----] OK
  AXI_SRAM   @ 0x24000000 | 323,584 / 1,048,576 B ( 30.9%) [######--------------] OK
  EXT_FLASH  @ 0x90000000 | 786,432 / 1,048,576 B ( 75.0%) [###############-----] OK

=== [步骤 2] 内存分区容量审计（含 VMA/LMA 双计）：场景 B：未分离外部段导致 128 KB 内部 Flash 溢出 ===
  ITCMRAM    @ 0x00000000 |       0 /    65,536 B (  0.0%) [--------------------] OK
  INT_FLASH  @ 0x08000000 | 238,080 /   131,072 B (181.6%) [####################] OVERFLOW!
  DTCMRAM    @ 0x20000000 |       0 /   131,072 B (  0.0%) [--------------------] OK
  AXI_SRAM   @ 0x24000000 |       0 / 1,048,576 B (  0.0%) [--------------------] OK
  EXT_FLASH  @ 0x90000000 |       0 / 1,048,576 B (  0.0%) [--------------------] OK

=== [步骤 3] RDP1 解锁 Mass Erase 风险与 SHA-256 备份还原仿真 ===
  [备份完成] internal_flash_backup.bin (131,072 B)
             SHA-256 = dc7f4492c5a81224b56716bb7308c7dd3c356a69305c734beb84bd465ac7570a
  [RDP 解锁] RDP1 -> RDP0 已触发硬件 Mass Erase（全片变为 0xFF）
             擦除后片上 SHA-256 = b5a41c3758763bbec72769fa...
  [原厂还原] 回写校验结果 = [PASS] 字节级完全一致
```

请特别留意**场景 A** 中的 `INT_FLASH` 占用量：`512 + 73,728 = 74,240 B` 看起来只用了 56.6%，但把开机需从内部 Flash 搬运到 `ITCMRAM` 的 `40,960 B` 与搬运到 `DTCMRAM` 的 `8,192 B`（即 **LMA 镜像占用**）计入后，实际内部 Flash 占用瞬间飙升到 **`123,392 B (94.1%)`**！如果把 `.itcm_emu_core` 的 LMA 进一步迁移到 `EXT_FLASH`（由内部 Bootloader 初始化 OCTOSPI 后再拷贝至 ITCM），还能为片上内部 Flash 瞬间释放出 40 KB 宝贵空间——这正是大型社区工程 `Retro-Go` 演进的核心架构技巧之一。

---

## 课后动手小练习

### 练习 1：剖析 STM32 RDP 降级擦除机制的设计哲学
为什么意法半导体在 STM32H7 硬件中规定“从 RDP Level 1 降级到 RDP Level 0 必须强制执行内部 Flash 整片擦除（Mass Erase）”，而不能像普通开关一样直接关闭保护位？此外，为什么硬件玩家把误设 **RDP Level 2** 称为“永久变砖”？

<details><summary>点击查看参考答案与解析</summary>

1. **RDP1 → RDP0 强制整片擦除的安全目的**：
   - 读出保护（RDP1）的核心防线是保护厂商烧录在内部 Flash 中的知识产权代码与机密密钥。如果允许攻击者直接通过 SWD 改写选项字节降回 RDP0 且保留 Flash 原内容，那么 RDP1 将形同虚设——任何拿到设备的人只需一条 OpenOCD 指令就能关锁并直接转储明文固件。
   - 强制整片擦除（Mass Erase）在安全与可复用性之间取得了平衡：芯片本身仍可被回收或重新开发（变成白片重新刷写），但原有的受保护固件数据会被硬件彻底销毁。
2. **为何 RDP Level 2 不可逆**：
   - 在 RDP Level 2（选项字节 `0xCC`）下，STM32 硬件会在上电复位阶段永久禁用调试接口（SWD/JTAG）以及从 SRAM/System Memory 启动的能力，且禁止任何对 RDP 选项字节的再次改写。
   - 即使原厂开发者本人，一旦烧录了 RDP Level 2 且固件自身不带合法的 OTA 升级通道，也无法再通过物理探针连接这颗芯片，相当于永久封死芯片生命周期。

</details>

### 练习 2：显存容量估算与 Cortex-M7 缓存一致性排查
假设你在 Game & Watch（屏幕分辨率 `320 × 240`）上编写一款自制像素游戏：
1. 若采用 **RGB565 双缓冲**（每个像素 2 字节），一共需要多少字节显存？为什么无法把它放进零等待的 **DTCMRAM（`0x20000000`，128 KB）**？
2. 某天你开启了 Cortex-M7 的 `D-Cache` 优化帧率，却发现屏幕上出现了规律性的横条纹噪点（旧帧残影），请定位最可能的硬件根因并给出修复方案。

<details><summary>点击查看参考答案与解析</summary>

1. **显存容量计算与存储区选型**：
   - 单帧 RGB565 显存 = `320 × 240 × 2 = 153,600 字节`（`150 KB`），双缓冲总计 **`307,200 字节`（`300 KB`）**。
   - **无法放入 DTCMRAM 的两大原因**：第一，STM32H7B0 的 DTCMRAM 总容量只有 **128 KB**，连单帧（150 KB）都装不下；第二，DTCM 挂载在内核私有紧耦合总线上，**LTDC 显示控制器走的是 AXI 总线，根本无法直接高速 DMA 访问 DTCM**！因此显存必须放置在 **1 MB 的 `AXI_SRAM`（`0x24000000`）** 中。
2. **横条纹噪点根因与修复**：
   - **根因（Cache Coherency 缺失）**：Cortex-M7 默认对 AXI SRAM 启用 Write-Back（写回）策略的 D-Cache。CPU 往显存数组写入的新像素先停留在 16 KB 片上 D-Cache 缓存行（每行 32 字节）中，尚未真正刷回物理 `AXI_SRAM`；而 LTDC 硬件 DMA 直接绕过 CPU 缓存读取 `AXI_SRAM`，于是读到了新旧混杂的残缺像素条纹。
   - **修复方案**（二选一）：
     - 方案 A（高性能推荐）：确保帧缓冲地址与大小均按 **32 字节对齐**，每帧绘制结束后调用 CMSIS 函数 `SCB_CleanDCache_by_Addr()` 将脏缓存行显式刷回 AXI SRAM，再切换 LTDC 缓冲区指针；
     - 方案 B（最简稳妥）：通过 **MPU（内存保护单元）** 将显存所在的 AXI SRAM 区域配置为 `Non-Cacheable`（或 `Write-Through`）属性，省去手动维护缓存的负担。

</details>

### 练习 3：动手改造本地仿真脚本，规划 16 MB 外部 Flash 扩容方案
在上面提供的 `gw_mem_planner.py` 中，如果我们将外部 Flash 从原厂的 1 MB（`MX25U8035F`）升级为下一课将重点介绍的 16 MB（`MX25U12835F`），同时把 `.itcm_emu_core`（40 KB）的 **LMA** 从 `INT_FLASH` 转移到 `EXT_FLASH`，请计算：
1. `INT_FLASH` 的占用率会从 `94.1%` 下降到多少？
2. 这种迁移对开机启动流程（Boot Sequence）提出了什么额外的前置顺序要求？

<details><summary>点击查看参考答案与解析</summary>

1. **内部 Flash 占用率变化**：
   - 原本 `INT_FLASH` 占用 = `512 (IVT) + 73,728 (.text) + 40,960 (.itcm LMA) + 8,192 (.data LMA) = 123,392 B (94.1%)`。
   - 将 `.itcm_emu_core` 的 LMA 迁往 `EXT_FLASH` 后，`INT_FLASH` 占用降为 `123,392 - 40,960 = 82,432 B`，占用率降至 **`82,432 / 131,072 = 62.9%`**，立即释放出 40 KB 宝贵的片上内部 Flash 空间！
2. **启动时序前置要求**：
   - 传统裸机启动代码（`startup_stm32h7b0.s`）会在进入 `main()` 之前直接用循环把 `.data` / `.itcm_text` 从 `0x0800xxxx` 拷贝进 RAM。
   - 但芯片刚上电复位时，**OCTOSPI 外设尚未初始化，`0x90000000` 地址空间不可读（直接读会触发 `BusFault` / `HardFault`）**！
   - 因此，当把 `.itcm_text` 的 LMA 迁往 `EXT_FLASH` 时，必须在拷贝 ITCM 代码**之前**，先由位于内部 Flash 的代码完成 `RCC` 时钟配置与 `OCTOSPI` 内存映射模式（Memory-Mapped Mode）初始化，之后再将 `0x9000xxxx` 处的函数镜像搬运到 `0x00000000`（ITCM）并执行指令缓存/流水线同步屏障（`__DSB(); __ISB();`）。

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[在 Game & Watch 上移植 DOOM：STM32H7B0 裸机内存工程与…](./02-doom-on-the-game-and-watch.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[深入剖析 Game & Watch 固件转储原理与社区硬件演进](./04-game-and-watch-how-we-dumped-the-firmware-and-community-up.md)

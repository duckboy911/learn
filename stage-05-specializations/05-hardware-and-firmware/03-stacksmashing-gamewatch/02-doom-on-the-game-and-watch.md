# 在 Game & Watch 上移植 DOOM：STM32H7B0 裸机内存工程与 WAD 结构压缩（DOOM on the Game and Watch）

> 📍 **当前位置**：[首页](../../../README.md) › [🧭 通关向导](../../../LEARNING-PATH.md) › [阶段 5](../../README.md) › [方向目录](../README.md) › [5.5.3 Game & Watch 芯片固件提取（5 集）](./README.md) › 第 2 / 5 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [阶段 5：细分方向进阶（6 大方向全深度展开）](../../README.md) |
> | **所属课程** | [5.5.3 stacksmashing — Game & Watch Hacking](./README.md)（第 2 / 5 课） |
> | **原视频 / 课程直达** | [YouTube: DOOM on the Game and Watch](https://www.youtube.com/watch?v=sNg_S9UM5ps&list=PLniOzp3l9V83WFWeg_FJHy-_tKdDhnUX8&index=2) |
> | **时长 / 章节范围** | 6:00（STM32H7B0 裸机移植、外设驱动与时钟优化、1.1 MB 极限 Flash 空间裁剪与 wadptr/miniwad 原理） |
> | **前置知识** | 本课程第 1 课（STM32H7B0 与 SWD/RDP 基础）、C 语言指针与结构体内存对齐、嵌入式链接脚本基础、Python 3 基础 |
> | **资料溯源与严谨度标注** | 基于本集原视频元数据与对应核心逆向技术原理编写，原样本逐帧细节与偏移请对照原视频；STM32H7B0 异构内存映射与 LTDC 寄存器格式依据 STMicroelectronics 官方 RM0455 手册核验，WAD 二进制规范与 `wadptr`/`miniwad` 优化原理依据 id Software 官方格式及公开文档整理，文中 C 与 Python 教学代码均已在本地 GCC 13 与 Python 3.12 环境实测通过 |

## 本节学习目标

学完本课后，你将能够：

1. 准确量化将 1993 年经典 3D 游戏引擎 **DOOM** 移植到任天堂 Game & Watch（STM32H7B0VBT6）所面临的四大核心资源瓶颈：**1.1 MB 总 Flash 容量限制**、**1.4 MB 非连续异构 SRAM 布局**、**无操作系统/文件系统的裸机环境**与**时钟/缓存性能调优**。
2. 掌握 ARM Cortex-M7 裸机工程的关键内存控制技术：编写针对 STM32H7B0 的 **GNU 链接脚本（`.ld`）**、配置 **Octo-SPI 内存映射模式（XIP, `0x90000000`）** 实现零拷贝资产读取，以及利用 **LTDC 8 位硬件调色板（CLUT）** 将 320×240 帧缓冲 SRAM 占用直接减半。
3. 彻底理解经典 **DOOM WAD（`IWAD`/`PWAD`）二进制格式**的 12 字节文件头与 16 字节目录表结构，并阐明 **`wadptr`** 如何通过 **Lump 指针合并、Sidedef 打包、列图像压扁（Graphic Squashing）与 Blockmap 堆叠** 实现“零运行时解压开销”的高比率结构压缩。
4. 独立编译运行本地 C 显存/XIP 仿真程序与 Python WAD 二进制解析压缩工具，实测验证 WAD 目录项偏移共享对嵌入式 Flash 空间的压缩收益。

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **Bare-Metal Porting** | 裸机移植 | 在没有任何操作系统（无 Linux/RTOS/文件系统）的微控制器上，直接操作硬件寄存器运行完整应用程序 |
| **Heterogeneous SRAM** | 异构片上静态内存 | STM32H7B0 的 ~1.4 MB SRAM 并非一整块连续地址，而是拆分为 ITCM、DTCM、AXI SRAM 与 AHB SRAM 多个独立总线域 |
| **Linker Script (`.ld`)** | 链接器脚本 | 精确规定代码段（`.text`）、只读大资产（`.wad`）与帧缓冲（`.fb`）分别落入哪一块物理 Flash 或 SRAM 的配置文件 |
| **Octo-SPI XIP (Memory-Mapped)** | 外置闪存内存映射模式 | 将外部 1 MB SPI Flash 透明映射到 CPU 地址空间 `0x90000000`，让程序能像读普通指针一样直接读取 WAD 字节 |
| **LTDC (LCD-TFT Display Controller)** | 硬件液晶显示控制器 | STM32H7 内置的并行 RGB 屏幕驱动外设，可通过 DMA 后台自动把 SRAM 帧缓冲刷新到 320×240 液晶屏 |
| **CLUT (Color Look-Up Table)** | 硬件色彩查找表 | LTDC 支持的 8 位索引色硬件查表机制：显存每像素仅存 1 字节索引，由硬件实时映射为 24 位 RGB 输出，完美匹配 DOOM 的 `PLAYPAL` |
| **I-Cache / D-Cache** | 指令缓存 / 数据缓存 | ARM Cortex-M7 释放 280 MHz 真实性能的生命线；未开启缓存时，外部 SPI Flash 取指/读数据会引发极严重的总线等待 |
| **IWAD / PWAD** | 内部 / 补丁 WAD 归档 | DOOM 引擎的核心二进制资源包格式（“Where's All the Data?”），`IWAD` 为主游戏数据包，`PWAD` 为扩展补丁包 |
| **Lump** | 资源块条目 | WAD 文件内部的最小逻辑资源单元（如调色板 `PLAYPAL`、贴图、地图几何数据、音效），名称固定为 8 字节 ASCII |
| **wadptr** | WAD 结构压缩工具 | Simon Howard（fragglet）开发的经典工具，通过合并重复指针与列偏移压缩 WAD 体积，且压缩后仍可被原版引擎直接读取 |
| **miniwad** | 极简 DOOM IWAD 项目 | 通过精简调色板、纹理与精灵并结合 `wadptr` 生成的超小体积可玩 IWAD，是突破 1.1 MB Flash 限制的关键拼图 |

---

## 一、从“替换 ROM”到“裸机移植 DOOM”：解锁硬件与四大资源瓶颈

在第 1 课中，我们保留了 STM32H7B0 内部受 RDP Level 1 保护的原厂 128 KB 固件，仅通过分析外部 SPI Flash 的 AES-CTR 特性实现自定义 NES ROM 替换。然而原厂固件里的模拟器只认 NES 字节码，想要让 Game & Watch 运行黑客界的“终极测试基准”——1993 年的 3D 射击游戏 **DOOM**，就必须彻底跳出原厂模拟器，转而在 STM32H7B0 上**直接运行自己编译的 ARM Cortex-M7 原生裸机程序**。

在硬件层面，这一跨越依赖于将 STM32H7B0 的 RDP 选项字节从 **Level 1 降级为 Level 0**（硬件会自动触发全片擦除，清空受保护的原厂 128 KB 内部 Flash），从而把这台掌机变成一块完全开放的 280 MHz ARM Cortex-M7 裸机开发板。随后，正如原视频作者 stacksmashing（Thomas Roth）与核心合作者 Konrad Beckmann 在 `game-and-watch-doom` 仓库中所经历的，真正的硬核挑战才刚刚开始——把当年需要一台完整 PC 才能运行的 DOOM，塞进一块几乎寸土寸金的嵌入式微控制器：

| 对比维度 | 1993 年 PC 版 DOOM 最低需求 | 任天堂 Game & Watch (2020) 硬件实况 | 工程矛盾与破解思路 |
| :--- | :--- | :--- | :--- |
| **CPU 算力** | Intel 80386DX / 486 (33–66 MHz) | ARM Cortex-M7 最高 **280 MHz** | 算力完全充裕，但必须正确配置 PLL 倍频与 I/D Cache |
| **非易失存储 (Flash)** | 约 4 MB（共享版 IWAD）至 12 MB（完整版）+ 可执行程序 | **128 KB 内部 Flash + 1 MB 外部 SPI Flash $\approx$ 1.1 MB 总计** | **最严酷瓶颈！** 引擎代码 + 完整游戏资源必须压缩至 1.1 MB 以内 |
| **运行内存 (RAM)** | **4 MB 连续平坦 RAM**（Zone 内存管理器） | 约 **1.4 MB 分段异构片上 SRAM**（无外挂 SDRAM） | 必须精细规划 `.ld` 链接脚本，禁止把 WAD 整包拷入 RAM |
| **显示输出** | VGA 320×200 8-bit 调色板模式 | 320×240 彩色 LCD（需 SPI 初始化 + LTDC 并行刷新） | 借助 LTDC 硬件 8-bit CLUT 直出 DOOM 调色板，显存减半 |
| **操作系统与存储** | MS-DOS + FAT 文件系统 (`fopen`/`fread`) | **无 OS、无文件系统** | 将外部 Flash 映射为只读内存指针（XIP），重写 WAD I/O 层 |

### 看懂 STM32H7B0 的异构物理地址空间

与桌面电脑上“一整块连续平坦内存”截然不同，根据 ST 官方参考手册（RM0455），STM32H7B0VBT6 内部的 128 KB Flash、~1.4 MB SRAM 以及外部 1 MB SPI Flash 分布在完全不同的物理地址段上：

```text
物理地址范围                 容量        存储区域名              裸机移植 DOOM 中的推荐用途
---------------------------------------------------------------------------------------------
0x0000_0000 - 0x0000_FFFF    64 KB      ITCM RAM               热点渲染函数（如列绘制 R_DrawColumn，零等待）
0x0800_0000 - 0x0801_FFFF   128 KB      内部 Flash (Internal)   中断向量表、启动引导、HAL/LTDC 驱动与核心代码
0x2000_0000 - 0x2001_FFFF   128 KB      DTCM RAM               主调用栈 (Stack)、高频访问的游戏状态与全局变量
0x2400_0000 - 0x240F_FFFF  1024 KB      AXI SRAM (1 MB 主池)   LTDC LCD 双帧缓冲 + DOOM Zone 动态内存池 (Z_Init)
0x3000_0000 - 0x3001_FFFF   128 KB      AHB SRAM1 / SRAM2      音频 DMA 缓冲、按钮输入状态与辅助缓存池
0x3800_0000 - 0x3800_7FFF    32 KB      SRD SRAM               低功耗外设与保留数据
0x9000_0000 - 0x900F_FFFF  1024 KB      Octo-SPI 外部 Flash    XIP 只读映射：存放精简压缩后的 DOOM IWAD 与大只读表
```

> [!WARNING]
> **裸机移植中的两大高频致命坑点**：
> 1. **未备份原厂固件切勿贸然降级 RDP**：通过 OpenOCD 将 RDP 从 Level 1 降级为 Level 0 会触发不可逆的 **Mass Erase**，彻底擦除原厂 128 KB 内部固件！如果你希望将来还能恢复原厂《超级马力欧兄弟》与时钟功能，务必先学习本系列第 4 课的“无损固件备份方案”后再解锁芯片。
> 2. **忘记配置 PLL 280 MHz 与 Cortex-M7 Cache 会导致“幻灯片帧率”**：STM32H7B0 上电复位后默认仅以 **64 MHz 内部 RC 振荡器（HSI）** 运行，且 **I-Cache 与 D-Cache 默认关闭**！在未开缓存、外部 SPI 又跑在低速单线模式时，每渲染一帧 DOOM 可能需要长达数秒；一旦开启 280 MHz 主频、使能 `SCB_EnableICache()` / `SCB_EnableDCache()` 并将 Octo-SPI 切入高速 Quad-SPI 内存映射模式（如原视频中 Konrad Beckmann 所协助攻克的优化），游戏立刻飙升至丝滑流畅的可玩帧率！

---

## 二、裸机外设逆向与极限内存工程：链接脚本、LTDC CLUT 与 XIP 零拷贝

在没有原厂原理图与 SDK 的消费级硬件上做裸机移植，**硬件外设逆向（Hardware Peripheral Bring-up）**往往比移植 C 游戏逻辑更耗时。开发者必须借助万用表通断档、逻辑分析仪（抓包屏幕开机瞬间的 SPI 初始化指令序列）以及芯片手册，逐一还原：
- 哪几个 GPIO 引脚连接了方向键、`A`/`B`/`GAME`/`TIME`/`PAUSE` 按钮矩阵（低电平有效还是上拉输入）；
- 液晶屏面板控制器在启动时需要先通过哪几根 SPI 线发送何种寄存器初始化序列，然后再切入 **LTDC** RGB 并行视频流输出；
- 外部 MX25U8035F 闪存接在 `OCTOSPI1` 的哪组复用引脚（Alternate Function）上，以及如何配置其进入 **Memory-Mapped（XIP）模式** 映射到 `0x90000000`。

完成底层外设初始化后，整个裸机 DOOM 的数据流与渲染管线可以清晰地规划为如下架构：

```mermaid
flowchart LR
    A["外部 1 MB SPI Flash 0x90000000"] -->|"Octo-SPI XIP 零拷贝只读"| B["Cortex-M7 280MHz 与 I/D Cache"]
    C["内部 128 KB Flash 0x08000000"] -->|"执行核心引擎与外设驱动"| B
    D["GPIO 按键矩阵轮询"] -->|"输入事件队列"| B
    B -->|"3D 射线投射渲染至 8-bit 索引缓冲"| E["AXI SRAM 帧缓冲 320x240x1B"]
    E -->|"DMA 自动扫描读取"| F["STM32 LTDC 硬件 8-bit CLUT 查表"]
    F -->|"24-bit RGB 同步视频流"| G["320x240 彩色 LCD 面板"]
```

### 1. 用 GNU 链接脚本精确切分异构内存（`.ld` 教学示例）

为了让 GCC 交叉编译器（`arm-none-eabi-gcc`）把 DOOM 的代码、静态压缩 WAD 数据与双帧缓冲严格放进对应的物理区域，裸机工程必须定制链接脚本。以下是一份面向 STM32H7B0 的精简教学链接脚本（展示核心内存分区策略）：

```ld
/* 教学版 STM32H7B0 裸机 DOOM 内存布局链接脚本 (stm32h7b0_doom_lab.ld) */
MEMORY
{
    ITCMRAM  (xrw) : ORIGIN = 0x00000000, LENGTH = 64K     /* 零等待热点代码 RAM */
    FLASH    (rx)  : ORIGIN = 0x08000000, LENGTH = 128K    /* 内部 Flash：启动与核心引擎 */
    DTCMRAM  (xrw) : ORIGIN = 0x20000000, LENGTH = 128K    /* 高速栈与核心状态变量 */
    AXIRAM   (xrw) : ORIGIN = 0x24000000, LENGTH = 1024K   /* 主 SRAM：帧缓冲 + DOOM Zone 池 */
    EXTFLASH (rx)  : ORIGIN = 0x90000000, LENGTH = 1024K   /* Octo-SPI XIP 外部 Flash：存放 WAD */
}

SECTIONS
{
    /* 体积最大的只读 WAD 镜像段强制映射至外部 1 MB Octo-SPI Flash
     * 注意：GNU ld 按先到先得（first-match-wins）规则匹配输入段，必须将本段置于 .text 之前
     * （并优先使用独立段名 .extflash_wad*），防止 .rodata.doom_wad 被 .text 中的 *(.rodata*) 吞并进 128 KB 内部 FLASH */
    .extflash_wad :
    {
        . = ALIGN(4);
        _wad_start = .;
        KEEP(*(.extflash_wad*))
        KEEP(*(.rodata.doom_wad))
        _wad_end = .;
    } > EXTFLASH

    /* 中断向量表与核心启动/外设代码放入 128 KB 内部 Flash */
    .text :
    {
        KEEP(*(.isr_vector))
        *(.text*)
        *(.rodata*)
    } > FLASH

    /* LTDC 显存与 DOOM Zone 内存池划入 1 MB AXI SRAM */
    .axi_buffers (NOLOAD) :
    {
        . = ALIGN(32);                 /* 按 Cortex-M7 Cache Line 32 字节对齐，便于 DMA 一致性维护 */
        *(.framebuffer*)
        *(.doom_zone_heap*)
    } > AXIRAM
}
```

### 2. 动手验证：8 位硬件 CLUT 显存减半与 XIP 零拷贝 WAD 读取（C 语言实验）

DOOM 原版渲染引擎输出的是 **8 位调色板索引像素**（每像素 1 字节，取值 `0–255`，实际 RGB 颜色查自 WAD 里的 `PLAYPAL` 调色板）。如果我们天真地为 320×240 屏幕分配传统的 **RGB565（16 位色）双缓冲**，仅显存就会吃掉 `320 × 240 × 2 × 2 = 307,200` 字节（300 KB），而且 CPU 每帧还得逐像素做 76,800 次调色板软件查表转换！

而 STM32H7B0 的 **LTDC 外设天生支持 `L8`（8-bit Luminance / Indexed）+ 256 项硬件 CLUT**！我们只需把 `PLAYPAL` 加载进 LTDC 的 `LTDC_LxCLUTWR` 寄存器，帧缓冲立刻缩水 50% 变成 **150 KB 双缓冲**，还完全省去了软件色彩转换开销。

将下面的 `doom_clut_mem_sim.c` 保存并编译运行（可在任意 x86/ARM Linux 宿主机的 GCC 下直接验证内存预算、LTDC 寄存器位打包与零拷贝结构体解析）：

```c
/*
 * 教学实验：模拟 STM32H7B0 裸机移植 DOOM 的两大核心优化
 * 1) 8 位硬件 CLUT 调色板帧缓冲 vs RGB565 帧缓冲的 SRAM 开销对比
 * 2) Octo-SPI 内存映射模式 (XIP, 0x90000000) 下零拷贝读取 WAD 目录项
 */
#include <stdint.h>
#include <stdio.h>
#include <string.h>

#define LCD_WIDTH   320u
#define LCD_HEIGHT  240u

/* 严格按 1 字节对齐映射 WAD 二进制结构，与磁盘/外部 Flash 物理布局一致 */
#pragma pack(push, 1)
typedef struct {
    char     identification[4]; /* "IWAD" 或 "PWAD" */
    int32_t  numlumps;          /* Lump 总条目数 */
    int32_t  infotableofs;      /* 目录表相对 WAD 起始处的字节偏移 */
} wad_header_t;

typedef struct {
    int32_t  filepos;           /* Lump 载荷在外部 Flash 中的字节偏移 */
    int32_t  size;              /* Lump 大小（字节） */
    char     name[8];           /* 8 字节 ASCII 名称（不足补 0） */
} wad_lump_t;
#pragma pack(pop)

/* 将 DOOM 原生 8-bit PLAYPAL (R,G,B 各 8 bit) 打包为 STM32 LTDC 硬件 CLUT 寄存器格式 */
static uint32_t pack_ltdc_clut_entry(uint8_t index, uint8_t r, uint8_t g, uint8_t b) {
    /* STM32H7 LTDC_LxCLUTWR 格式: [31:24]=CLUT地址索引, [23:16]=R, [15:8]=G, [7:0]=B */
    return ((uint32_t)index << 24) | ((uint32_t)r << 16) | ((uint32_t)g << 8) | (uint32_t)b;
}

int main(void) {
    /* 1. 显存预算对比（双缓冲以消除画面撕裂） */
    const uint32_t fb_rgb565_single = LCD_WIDTH * LCD_HEIGHT * 2u;
    const uint32_t fb_rgb565_double = fb_rgb565_single * 2u;
    const uint32_t fb_l8_single     = LCD_WIDTH * LCD_HEIGHT * 1u;
    const uint32_t fb_l8_double     = fb_l8_single * 2u;
    const uint32_t clut_table_bytes = 256u * sizeof(uint32_t);

    printf("=== 1. STM32H7B0 (320x240 LCD) 帧缓冲 SRAM 预算对比 ===\n");
    printf("  RGB565 (16-bit) 单缓冲: %7u 字节 | 双缓冲: %7u 字节 (~%.1f KB)\n",
           fb_rgb565_single, fb_rgb565_double, fb_rgb565_double / 1024.0);
    printf("  L8 CLUT (8-bit) 单缓冲: %7u 字节 | 双缓冲: %7u 字节 (~%.1f KB) + CLUT %u B\n",
           fb_l8_single, fb_l8_double, fb_l8_double / 1024.0, clut_table_bytes);
    printf("  节省 AXI SRAM: %u 字节 (~%.1f KB)，同时省去每帧 76,800 像素的软件 RGB 查表转换！\n\n",
           fb_rgb565_double - fb_l8_double, (fb_rgb565_double - fb_l8_double) / 1024.0);

    /* 2. 模拟 LTDC 硬件 CLUT 调色板寄存器编码示例 */
    uint32_t reg_val = pack_ltdc_clut_entry(0xB0, 0xE7, 0x00, 0x00); /* 典型 DOOM 红色索引 */
    printf("=== 2. STM32 LTDC 硬件 CLUT 写入字示例 ===\n");
    printf("  索引 0xB0 (R=0xE7, G=0x00, B=0x00) -> LTDC_L1CLUTWR = 0x%08X\n\n", reg_val);

    /* 3. 模拟外部 Octo-SPI Flash (0x90000000) 内存映射零拷贝访问 */
    /* 在真实 STM32H7B0 上：const uint8_t *ext_flash_base = (const uint8_t *)0x90000000u; */
    uint8_t mock_ext_flash[64];
    memset(mock_ext_flash, 0, sizeof(mock_ext_flash));

    wad_header_t *hdr_init = (wad_header_t *)mock_ext_flash;
    memcpy(hdr_init->identification, "IWAD", 4);
    hdr_init->numlumps = 1;
    hdr_init->infotableofs = 32; /* 目录表位于偏移 32 */

    /* 在偏移 12 处写入模拟载荷 */
    const char sample_payload[] = "DOOM_LUMP_OK";
    memcpy(mock_ext_flash + 12, sample_payload, 12);

    /* 在偏移 32 处写入目录项 */
    wad_lump_t *lump_init = (wad_lump_t *)(mock_ext_flash + 32);
    lump_init->filepos = 12;
    lump_init->size = 12;
    memcpy(lump_init->name, "PLAYPAL\0", 8);

    /* 零拷贝只读解析：仅做指针偏移，不调用 malloc，不把整个 WAD 搬进 SRAM */
    const uint8_t      *xip_base = mock_ext_flash;
    const wad_header_t *wad      = (const wad_header_t *)xip_base;
    const wad_lump_t   *dir      = (const wad_lump_t *)(xip_base + wad->infotableofs);
    const char         *lump_ptr = (const char *)(xip_base + dir[0].filepos);

    printf("=== 3. Octo-SPI XIP 零拷贝 WAD 访问模拟 ===\n");
    printf("  WAD 标识: %.4s | Lump 数量: %d | 目录偏移: 0x%X\n",
           wad->identification, wad->numlumps, wad->infotableofs);
    printf("  Lump[0]: 名称=%.8s | Flash偏移=0x%X | 大小=%d B | 直读内容=%.12s\n",
           dir[0].name, dir[0].filepos, dir[0].size, lump_ptr);

    return 0;
}
```

编译并运行命令：

```bash
gcc -Wall -Wextra -std=c11 doom_clut_mem_sim.c -o doom_clut_mem_sim && ./doom_clut_mem_sim
```

实测终端输出如下：

```text
=== 1. STM32H7B0 (320x240 LCD) 帧缓冲 SRAM 预算对比 ===
  RGB565 (16-bit) 单缓冲:  153600 字节 | 双缓冲:  307200 字节 (~300.0 KB)
  L8 CLUT (8-bit) 单缓冲:   76800 字节 | 双缓冲:  153600 字节 (~150.0 KB) + CLUT 1024 B
  节省 AXI SRAM: 153600 字节 (~150.0 KB)，同时省去每帧 76,800 像素的软件 RGB 查表转换！

=== 2. STM32 LTDC 硬件 CLUT 写入字示例 ===
  索引 0xB0 (R=0xE7, G=0x00, B=0x00) -> LTDC_L1CLUTWR = 0xB0E70000

=== 3. Octo-SPI XIP 零拷贝 WAD 访问模拟 ===
  WAD 标识: IWAD | Lump 数量: 1 | 目录偏移: 0x20
  Lump[0]: 名称=PLAYPAL | Flash偏移=0xC | 大小=12 B | 直读内容=DOOM_LUMP_OK
```

> [!TIP]
> **逆向视角衔接（硬件 Wiki 与外设逆向复用的威力）**：你在原视频简介中看到的 `game-and-watch-hacking/wiki`，正是硬件逆向社区协作的精髓所在——一旦先驱者用逻辑分析仪抓取并公开了 LCD 的 SPI 初始化序列、GPIO 按键引脚表与 Octo-SPI 接线定义，后续移植 DOOM、NES/GB 模拟器乃至自制系统（第 3 课 `Bringing homebrew to the Game & Watch`）就再也不必重复“盲测电路板”，而是站在同一套硬件抽象层（BSP）上高速迭代！

---

## 三、突破 1.1 MB Flash 天花板：DOOM WAD 二进制格式与 `wadptr` / `miniwad` 结构压缩

即便代码和显存都优化到了极致，最后一个看似无解的硬指标依然挡在面前：**标准共享版 `DOOM1.WAD` 超过 4 MB，完整版 `DOOM.WAD` 超过 12 MB，而 Game & Watch 的总 Flash 只有 `128 KB + 1024 KB = 1,152 KB`（约 1.1 MB）！**

为什么不能简单地用 `gzip` / `zlib` 把 WAD 压缩成 `.wad.gz` 存进外部 Flash？
答案回到上一节的内存约束：DOOM 的渲染管线在每一帧中都需要**随机、高频地访问数百个纹理、精灵与关卡几何 Lump**。如果把整个 WAD 整体压缩，开机时根本没有 4 MB 的 SRAM 去解压它；而如果按块实时解压，高频随机访问又会拖垮帧率。

这时，原视频简介重点列出的两个经典开源宝藏工具——**`miniwad`** 与 **`wadptr`**——完美破解了困局！要理解它们的魔力，先看懂 DOOM WAD 文件的精确二进制布局：

```text
+-----------------------------------------------------------------------+
|  WAD Header (固定 12 字节, 小端序 Little-Endian)                       |
|  [0x00..0x03] identification : 4B ASCII ("IWAD" 或 "PWAD")            |
|  [0x04..0x07] numlumps       : 4B int32 (资源块总数 N)                 |
|  [0x08..0x0B] infotableofs   : 4B int32 (目录表起始文件偏移)            |
+-----------------------------------------------------------------------+
|  Raw Lump Data Payload (紧随文件头之后的原始资源数据区)                 |
|  [0x000C ...] PLAYPAL (单组 768 B，原版 14 组 10,752 B)               |
|               | COLORMAP (8704 B) | 贴图 | 地图 | 音效                |
+-----------------------------------------------------------------------+
|  Directory / Info Table (位于 infotableofs, 共 N 项, 每项固定 16 字节) |
|  Item 0 : [filepos (4B)] [size (4B)] [name (8B ASCII, 不足补 0x00)]   |
|  Item 1 : [filepos (4B)] [size (4B)] [name (8B ASCII, 不足补 0x00)]   |
|  ...                                                                  |
|  Item N-1: [filepos (4B)] [size (4B)] [name (8B ASCII, 不足补 0x00)]  |
+-----------------------------------------------------------------------+
```

注意这个结构里隐藏着一个绝妙的二进制特性：**目录表（Directory）里每一项通过独立的 `filepos` 偏移指针指向数据区，而 DOOM 引擎从不要求不同目录项指向互不重叠的物理区间！**

基于这一格式特性，`wadptr`（由 Simon Howard / fragglet 编写）创造性地实现了**四项完全不需要修改游戏引擎、零运行时解压开销的结构压缩策略**：

| `wadptr` 压缩技术 | 作用的 DOOM 数据结构 | 核心指针复用原理 | 运行时解压开销 |
| :--- | :--- | :--- | :---: |
| **1. Lump Merging（资源块合并）** | WAD 全局目录表 | 对内容完全一致的多个 Lump（例如精简版 WAD 中复用相同纹理、地板或占位音效），数据区仅存 1 份，让所有同名/同内容目录项的 `filepos` 指向同一偏移 | **零开销** |
| **2. Sidedef Packing（侧边定义打包）** | 关卡 `LINEDEFS` / `SIDEDEFS` | 地图中大量墙壁共享完全相同的贴图名、偏移与所属扇区；合并相同 Sidedef 结构体，让多条线段索引同一个 Sidedef 编号 | **零开销** |
| **3. Graphic Squashing（图像列压扁）** | DOOM 补丁图 / 精灵（Patch） | DOOM 图像按“垂直像素列 + 列偏移表”存储；合并图像内部完全相同的垂直像素列，重写列偏移表共享列数据 | **零开销** |
| **4. Blockmap Stacking（碰撞网格堆叠）** | 关卡 `BLOCKMAP` | 将 128×128 碰撞检测网格中所有空单元格或包含相同墙体列表的单元格指针折叠指向同一块列表数据 | **零开销** |

配合 **`miniwad`** 对原版资源的极致精简（例如裁减海量不常用纹理、复用精简音效波形、精简地图数量，使合并与压扁的命中率最大化），整个可运行的 DOOM 资源包体积可以被极限压榨到仅数百 KB！再结合 STM32H7B0 的 **Octo-SPI XIP（`0x90000000`）** 零拷贝直读，`引擎代码（~100–200 KB） + 压缩 IWAD（几百 KB）` 稳稳装进了 `1.1 MB` 的原厂 Flash 天花板之内。

> [!TIP]
> **逆向视角衔接（二进制容器中的“指针别名共享”思想）**：`wadptr` 的 Lump Merging 在逆向工程与文件格式分析领域并不孤立。你在分析加密游戏资源包、ELF 共享节、甚至复古卡带 ROM 的图块表（Tilemap）时，都会频繁遇到“**多索引指向同一物理偏移**”的去重优化；反之，在撰写固件解包或静态补丁脚本时，也千万不能盲目假设目录表中的偏移是单调递增且互不重叠的——否则修补某一个条目时，会意外覆盖所有共享同一物理地址的其他资源！

---

## 四、动手复现：编写 WAD 二进制解析器与 `wadptr` 风格无损 Lump 合并压缩器

下面我们用纯标准库 Python 3 编写一个完整的教学工具 `wad_dedup_lab.py`。它严格遵循 id Software 官方 WAD 规范，亲手构建一个包含调色板、光照表、地图、重复地板贴图与精简复用音效的模拟 `miniwad` 文件，完整实现 **`wadptr` 核心策略之一：Lump Merging（同内容 Lump 指针合并）**，并做 100% 字节级读取等价性验证！

将以下代码保存为 `wad_dedup_lab.py` 并运行：

```python
#!/usr/bin/env python3
"""
教学实验：DOOM WAD 二进制结构解析与 wadptr 风格无损结构压缩（Lump Merging）
严格遵循 id Software 官方 WAD 规范：
- 12 字节文件头: identification(4B) + numlumps(4B LE) + infotableofs(4B LE)
- 紧随其后的原始 Lump 数据区
- 目录表 (Directory): 每项 16 字节 = filepos(4B LE) + size(4B LE) + name(8B ASCII 零填充)
"""

import hashlib
import struct


def encode_lump_name(name: str) -> bytes:
    """将最多 8 字符的 Lump 名称转为大写并用 \x00 填充至 8 字节"""
    raw = name.upper().encode("ascii")[:8]
    return raw.ljust(8, b"\x00")


def pack_wad(wad_type: bytes, lumps: list[tuple[str, bytes]]) -> bytes:
    """按未压缩的线性布局打包标准 WAD 二进制文件"""
    assert wad_type in (b"IWAD", b"PWAD")
    payload = bytearray()
    directory = bytearray()

    # 原始数据紧跟在 12 字节文件头之后
    current_offset = 12
    for name, data in lumps:
        size = len(data)
        filepos = current_offset if size > 0 else 0
        payload.extend(data)
        directory.extend(struct.pack("<ii8s", filepos, size, encode_lump_name(name)))
        current_offset += size

    infotableofs = 12 + len(payload)
    header = struct.pack("<4sii", wad_type, len(lumps), infotableofs)
    return header + bytes(payload) + bytes(directory)


def parse_wad(raw: bytes) -> tuple[str, list[tuple[str, int, int, bytes]]]:
    """解析标准 WAD 文件，返回 (类型, [(名称, 文件偏移, 大小, 数据内容), ...])"""
    wad_type, numlumps, infotableofs = struct.unpack_from("<4sii", raw, 0)
    entries = []
    for i in range(numlumps):
        entry_ofs = infotableofs + i * 16
        filepos, size, raw_name = struct.unpack_from("<ii8s", raw, entry_ofs)
        name = raw_name.rstrip(b"\x00").decode("ascii")
        data = raw[filepos : filepos + size] if size > 0 else b""
        entries.append((name, filepos, size, data))
    return wad_type.decode("ascii"), entries


def wadptr_lump_merge(raw: bytes) -> bytes:
    """
    实现 wadptr 的核心策略之一：Lump Merging（同内容 Lump 指针合并去重）
    无需任何运行时解压算法：只需让多个目录项的 filepos 指向同一份物理字节载荷！
    """
    wad_type_str, entries = parse_wad(raw)
    wad_type = wad_type_str.encode("ascii")

    # 内容哈希 -> 首次写入的数据区偏移
    seen_hash_to_offset: dict[bytes, int] = {}
    merged_payload = bytearray()
    merged_directory = bytearray()

    for name, _old_pos, size, data in entries:
        if size == 0:
            # 标记型 Lump（如 E1M1 / F_START / F_END）不含数据，filepos 置 0
            filepos = 0
        else:
            digest = hashlib.sha256(data).digest()
            if digest in seen_hash_to_offset:
                # 命中重复载荷：直接复用已存在的物理偏移，零字节增量！
                filepos = seen_hash_to_offset[digest]
            else:
                filepos = 12 + len(merged_payload)
                seen_hash_to_offset[digest] = filepos
                merged_payload.extend(data)

        merged_directory.extend(struct.pack("<ii8s", filepos, size, encode_lump_name(name)))

    infotableofs = 12 + len(merged_payload)
    header = struct.pack("<4sii", wad_type, len(entries), infotableofs)
    return header + bytes(merged_payload) + bytes(merged_directory)


def build_demo_mini_iwad() -> bytes:
    """构造一个模拟 miniwad 裁剪前后的教学用 IWAD（含调色板、地图、重复贴图与音效）"""
    # PLAYPAL: 单组 256 色 RGB 调色板 (768 B；原版 DOOM 含 14 组共 10,752 B)
    playpal = bytes((i * 3 + c) & 0xFF for i in range(256) for c in range(3))
    # COLORMAP: 34 级光照查找表 (34 * 256 = 8704 B)
    colormap = bytes((i + lvl) & 0xFF for lvl in range(34) for i in range(256))
    # 模拟 64x64 地板贴图 (Flat, 每张 4096 B) 与复用的占位贴图
    flat_stone = bytes(((x ^ y) & 0x1F) + 0x50 for y in range(64) for x in range(64))
    flat_ceil = bytes(((x + y) & 0x0F) + 0x60 for y in range(64) for x in range(64))
    # 模拟多组复用相同静音/极简波形的 PCM 音效（每段 8192 B）
    sfx_beep = bytes(128 + (32 if (i // 16) % 2 == 0 else -32) for i in range(8192))
    sfx_thud = bytes(128 + (24 if (i // 32) % 2 == 0 else -24) for i in range(8192))

    lumps = [
        ("PLAYPAL", playpal),
        ("COLORMAP", colormap),
        ("E1M1", b""),              # 关卡标记 Lump（0 字节）
        ("VERTEXES", b"\x00\x00\x00\x00\x40\x00\x00\x00" * 16),
        ("LINEDEFS", b"\x00\x00\x01\x00\x01\x00\x00\x00\x00\x00\x00\x00\xff\xff" * 16),
        ("F_START", b""),
        ("FLOOR0_1", flat_stone),
        ("FLOOR0_2", flat_stone),   # 与 FLOOR0_1 内容完全相同
        ("FLOOR0_3", flat_stone),   # 与 FLOOR0_1 内容完全相同
        ("FLOOR0_4", flat_stone),   # 与 FLOOR0_1 内容完全相同
        ("CEIL1_1", flat_ceil),
        ("CEIL1_2", flat_ceil),     # 与 CEIL1_1 内容完全相同
        ("CEIL1_3", flat_ceil),     # 与 CEIL1_1 内容完全相同
        ("F_END", b""),
        ("DSPISTOL", sfx_beep),
        ("DSSHOTGN", sfx_beep),     # 精简版复用相同音效波形
        ("DSPLASMA", sfx_beep),     # 精简版复用相同音效波形
        ("DSBGSIT1", sfx_thud),
        ("DSBGSIT2", sfx_thud),     # 精简版复用相同音效波形
        ("DSPODTH1", sfx_thud),     # 精简版复用相同音效波形
    ]
    return pack_wad(b"IWAD", lumps)


def main() -> None:
    raw_wad = build_demo_mini_iwad()
    compressed_wad = wadptr_lump_merge(raw_wad)

    orig_type, orig_entries = parse_wad(raw_wad)
    comp_type, comp_entries = parse_wad(compressed_wad)

    print(f"=== 原始 WAD ({orig_type}) 目录摘要 | 总大小: {len(raw_wad):,} 字节 ===")
    print(f"{'Lump 名称':<10} | {'原始偏移':>10} | {'合并后偏移':>10} | {'大小 (B)':>8} | {'状态'}")
    print("-" * 64)
    seen_offsets = set()
    for (n1, p1, s1, d1), (n2, p2, s2, d2) in zip(orig_entries, comp_entries):
        # 严格校验合并前后每个 Lump 逻辑读取结果 100% 字节一致
        assert n1 == n2 and s1 == s2 and d1 == d2, f"Lump {n1} 校验不一致！"
        if s2 == 0:
            status = "空标记"
        elif p2 in seen_offsets:
            status = f"共享偏移 0x{p2:06X}"
        else:
            seen_offsets.add(p2)
            status = "独立存储"
        print(f"{n1:<10} | 0x{p1:08X} | 0x{p2:08X} | {s2:>8} | {status}")

    saved = len(raw_wad) - len(compressed_wad)
    ratio = saved / len(raw_wad) * 100.0
    print("-" * 64)
    print(f"原始大小: {len(raw_wad):,} 字节 -> 合并后大小: {len(compressed_wad):,} 字节")
    print(f"节省空间: {saved:,} 字节（压缩率 {ratio:.2f}%），且全部 {len(comp_entries)} 个 Lump 零解压开销验证通过！")


if __name__ == "__main__":
    main()
```

### 运行输出与验证

执行 `python3 wad_dedup_lab.py`，得到如下实测结果：

```text
=== 原始 WAD (IWAD) 目录摘要 | 总大小: 87,980 字节 ===
Lump 名称    |       原始偏移 |      合并后偏移 |   大小 (B) | 状态
----------------------------------------------------------------
PLAYPAL    | 0x0000000C | 0x0000000C |      768 | 独立存储
COLORMAP   | 0x0000030C | 0x0000030C |     8704 | 独立存储
E1M1       | 0x00000000 | 0x00000000 |        0 | 空标记
VERTEXES   | 0x0000250C | 0x0000250C |      128 | 独立存储
LINEDEFS   | 0x0000258C | 0x0000258C |      224 | 独立存储
F_START    | 0x00000000 | 0x00000000 |        0 | 空标记
FLOOR0_1   | 0x0000266C | 0x0000266C |     4096 | 独立存储
FLOOR0_2   | 0x0000366C | 0x0000266C |     4096 | 共享偏移 0x00266C
FLOOR0_3   | 0x0000466C | 0x0000266C |     4096 | 共享偏移 0x00266C
FLOOR0_4   | 0x0000566C | 0x0000266C |     4096 | 共享偏移 0x00266C
CEIL1_1    | 0x0000666C | 0x0000366C |     4096 | 独立存储
CEIL1_2    | 0x0000766C | 0x0000366C |     4096 | 共享偏移 0x00366C
CEIL1_3    | 0x0000866C | 0x0000366C |     4096 | 共享偏移 0x00366C
F_END      | 0x00000000 | 0x00000000 |        0 | 空标记
DSPISTOL   | 0x0000966C | 0x0000466C |     8192 | 独立存储
DSSHOTGN   | 0x0000B66C | 0x0000466C |     8192 | 共享偏移 0x00466C
DSPLASMA   | 0x0000D66C | 0x0000466C |     8192 | 共享偏移 0x00466C
DSBGSIT1   | 0x0000F66C | 0x0000666C |     8192 | 独立存储
DSBGSIT2   | 0x0001166C | 0x0000666C |     8192 | 共享偏移 0x00666C
DSPODTH1   | 0x0001366C | 0x0000666C |     8192 | 共享偏移 0x00666C
----------------------------------------------------------------
原始大小: 87,980 字节 -> 合并后大小: 34,732 字节
节省空间: 53,248 字节（压缩率 60.52%），且全部 20 个 Lump 零解压开销验证通过！
```

观察目录表可以直观地看到：`FLOOR0_1` 至 `FLOOR0_4` 全部指向 `0x00266C`，`DSPISTOL` 至 `DSPLASMA` 全部指向 `0x00466C`——仅凭这一个零开销技巧就削减了 **60.52%** 的 Flash 占用，且无需修改 DOOM 引擎哪怕一行资源读取代码！

> [!TIP]
> **逆向视角衔接（展望下一课：从单款游戏到通用自制软件生态）**：本课中我们为了跑起 DOOM，经历了“解锁芯片 $\rightarrow$ 写外设驱动 $\rightarrow$ 压榨 1.1 MB Flash”的全流程。但每次只刷入一个硬编码的 DOOM 镜像还远远不够——下一课《03 Bringing homebrew to the Game & Watch》将带你进一步探索如何构建完整的自制软件引导加载器（Flashloader / Homebrew 框架），甚至为未来拆焊升级 16 MB 外部 Flash 铺平道路！

---

## 课后动手小练习

### 练习 1：STM32H7B0 帧缓冲与 DMA Cache 一致性思考
在本课的链接脚本示例里，我们特意在 `.axi_buffers` 段加入了 `. = ALIGN(32);`（32 字节对齐）。请结合 ARM Cortex-M7 的 **D-Cache（数据缓存，Cache Line 为 32 字节）** 与 **LTDC DMA 引擎** 的协作关系思考：
如果 CPU 开启了 Write-Back 模式的 D-Cache，向 AXI SRAM 中的帧缓冲写入新渲染的 DOOM 画面后，直接让 LTDC DMA 去扫描输出，屏幕可能会出现什么视觉现象？工程上有哪些标准解决办法？

<details><summary>点击查看参考答案与解析</summary>

1. **可能出现的视觉异常**：
   - 画面上会出现一条条 32 像素宽的“残影条纹”或局部闪烁（撕裂/陈旧数据）。
   - 原因在于：开启 Write-Back D-Cache 后，CPU 写入的新像素暂时停留在 Cortex-M7 内核私有 D-Cache 中，尚未刷回物理 AXI SRAM；而 **LTDC 的 DMA 控制器绕过 CPU Cache 直接读取物理 AXI SRAM**，因此读到的是尚未更新的旧画面。

2. **两种标准嵌入式解决方案**：
   - **方案 A（Cache Clean）**：在每帧渲染结束、准备切换前后缓冲前，调用 CMSIS 函数 `SCB_CleanDCache_by_Addr(fb_ptr, fb_size)`，强制把帧缓冲对应的脏 Cache Line 写回物理 AXI SRAM（这就是为什么帧缓冲起始地址与长度必须按 **32 字节 Cache Line 对齐**，避免误刷相邻变量）。
   - **方案 B（MPU 配置 Non-Cacheable / Write-Through）**：通过 ARM Cortex-M7 的内存保护单元（MPU），将显存所在的 AXI SRAM 区域配置为 **Write-Through（写透）** 或 **Non-Cacheable** 属性，从硬件总线层彻底消除 CPU 与 LTDC DMA 之间的缓存不一致。

</details>

### 练习 2：为什么不能把 WAD 直接存放在 DTCM RAM？
观察本课第一节的 STM32H7B0 内存映射表，DTCM RAM 只有 128 KB 且访问速度最快（单周期零等待）。有同学问：“那我能不能把 LTDC 显存（150 KB 双缓冲）或者高频访问的 WAD 贴图缓存放进 DTCM RAM 里呢？”请从容量和总线可达性两个维度给出判断。

<details><summary>点击查看参考答案与解析</summary>

1. **容量维度**：DTCM RAM 总容量仅 **128 KB**，单是 320×240 的 8 位双缓冲显存就需要 `150 KB`（单缓冲 75 KB），根本装不下双缓冲；且 DTCM 通常要优先留给最热的主栈（Stack）与引擎核心状态全局变量。
2. **硬件总线可达性维度（核心考点）**：在 STM32H7B0 架构中，**LTDC 外设的内部 DMA 位于 AXI 总线矩阵上，根本无法直接访问 CPU 私有紧密耦合的 DTCM RAM！** 若强行把 LTDC 帧缓冲指针 `LTDC_LxCFBAR` 指向 `0x20000000`（DTCM），LTDC 将读不到有效画面（黑屏或总线错误）。因此 LTDC 帧缓冲必须存放在 **AXI SRAM (`0x24000000`)** 等 AXI 主控可达的内存域中。

</details>

### 练习 3：扩展 `wad_dedup_lab.py`，实现子串重叠合并（Sub-Lump Packing）
在真实 `wadptr` 思想的进一步延伸中，不仅“完全相等”的两个 Lump 可以共享 `filepos`，如果较小的 Lump B 的全部字节恰好是较大 Lump A 字节流的**连续子串**（例如 `data_B in data_A`），Lump B 甚至可以直接把 `filepos` 指向 `offset_A + data_A.find(data_B)`！
请尝试在 `wad_dedup_lab.py` 中补充一段逻辑：先按数据长度**从大到小排序**写入物理载荷区，再对每个新 Lump 用 `merged_payload.find(data)` 检查是否已作为子串存在，从而测试能否进一步压榨存储空间。

<details><summary>点击查看参考答案与解析</summary>

核心改造代码如下（可直接替换 `wadptr_lump_merge` 函数进行本地验证）：

```python
def wadptr_substring_merge(raw: bytes) -> bytes:
    """进阶版：按长度降序布局，支持“完全去重 + 子串包含复用”双重指针共享"""
    wad_type_str, entries = parse_wad(raw)
    wad_type = wad_type_str.encode("ascii")

    # 1. 提取所有非空唯一载荷，按长度从大到小排序，最大化子串复用命中率
    unique_datas = sorted({data for _, _, size, data in entries if size > 0}, key=len, reverse=True)
    merged_payload = bytearray()
    data_to_offset: dict[bytes, int] = {}

    for data in unique_datas:
        pos = merged_payload.find(data)
        if pos != -1:
            # 命中已有载荷中的连续子串！零字节增量直接复用子偏移
            data_to_offset[data] = 12 + pos
        else:
            data_to_offset[data] = 12 + len(merged_payload)
            merged_payload.extend(data)

    # 2. 按原始目录顺序重建目录表，保证关卡标记 (E1M1/F_START/F_END) 顺序丝毫不变！
    merged_directory = bytearray()
    for name, _old_pos, size, data in entries:
        filepos = 0 if size == 0 else data_to_offset[data]
        merged_directory.extend(struct.pack("<ii8s", filepos, size, encode_lump_name(name)))

    infotableofs = 12 + len(merged_payload)
    header = struct.pack("<4sii", wad_type, len(entries), infotableofs)
    return header + bytes(merged_payload) + bytes(merged_directory)
```

**关键注意点**：在 DOOM WAD 规范中，目录表条目的**逻辑先后顺序具有语义**（例如 `E1M1` 之后紧跟该关卡的 `THINGS`/`LINEDEFS`/`VERTEXES`，`F_START` 与 `F_END` 之间夹着所有地板贴图），因此物理载荷区可以任意重排去重，但**目录表（Directory）的条目排列顺序必须 100% 保持原样**！

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[拆解与逆向任天堂 Game & Watch：STM32H7B0 架构、SPI Fla…](./01-hacking-the-nintendo-game-and-watch.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[为 Game & Watch 构建自制固件与开发生态：备份、解锁与裸机移植工程](./03-bringing-homebrew-to-the-game-and-watch.md)

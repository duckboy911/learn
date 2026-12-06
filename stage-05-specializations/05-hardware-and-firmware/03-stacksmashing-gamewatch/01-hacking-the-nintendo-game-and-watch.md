# 拆解与逆向任天堂 Game & Watch：STM32H7B0 架构、SPI Flash 与 AES-CTR 剖析（Hacking the Nintendo Game and Watch）

> 📍 **当前位置**：[首页](../../../README.md) › [🧭 通关向导](../../../LEARNING-PATH.md) › [阶段 5](../../README.md) › [方向目录](../README.md) › [5.5.3 Game & Watch 芯片固件提取（5 集）](./README.md) › 第 1 / 5 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [阶段 5：细分方向进阶（6 大方向全深度展开）](../../README.md) |
> | **所属课程** | [5.5.3 stacksmashing — Game & Watch Hacking](./README.md)（第 1 / 5 课） |
> | **原视频 / 课程直达** | [YouTube: Hacking the Nintendo Game and Watch](https://www.youtube.com/watch?v=Rsi8p5gbaps&list=PLniOzp3l9V83WFWeg_FJHy-_tKdDhnUX8&index=1) |
> | **时长 / 章节范围** | 9:57（硬件拆解、调试口探测、外部 SPI Flash 加密机制分析与自定义 ROM 思路） |
> | **前置知识** | 嵌入式硬件基础（MCU、SPI 总线、SWD 调试口）、十六进制与异或运算、对称加密分组模式基础、Python 3 基础语法 |
> | **资料溯源与严谨度标注** | 基于本集原视频元数据与对应核心逆向技术原理编写，原样本逐帧细节与偏移请对照原视频；STM32H7B0 芯片参数与 RDP 保护机制依据 STMicroelectronics 官方参考手册（RM0455 / DM00463927）整理，文中本地教学实验脚本已在 Python 3.12 环境下完整实测通过 |

## 本节学习目标

学完本课后，你将能够：

1. 建立标准消费级嵌入式设备硬件逆向侦察流程：从拆机芯片识读出发，理清 2020 版任天堂 Game & Watch（Super Mario Bros.）以 **STM32H7B0VBT6** 与外部 **1.8V 1 MB SPI Flash（MX25U8035F）** 为核心的硬件架构。
2. 深入理解 ARM Cortex-M 微控制器 **SWD 调试接口** 与 STM32 **读出保护（RDP Level 0 / 1 / 2）** 的硬件隔离边界，明确为什么读出保护会触发全片擦除（Mass Erase）以及如何规避硬件级 1.8V 电平损坏风险。
3. 从数学本质上掌握 **AES-CTR（计数器模式）** 的流密码异或结构与 **可塑性（Malleability）** 弱点，理解在缺乏完整性校验时，为什么攻击者无需获取芯片内部密钥即可通过已知明文提取密钥流或实施差分密文修改。
4. 独立运行并改造本地 Python 教学实验：完成外部 SPI Flash 镜像的分块香农熵扫描、CTR 密钥流提取、差分密文构造，以及蓝队 **Encrypt-then-MAC** 完整性校验加固对比。

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **Teardown** | 硬件拆解 | 嵌入式逆向的第一步：拆开外壳、识别 PCB 上的主控 MCU、存储芯片、供电轨与预留调试焊盘 |
| **STM32H7B0VBT6** | 意法半导体 H7 超值系列主控 | Game & Watch 核心处理器，搭载 280 MHz ARM Cortex-M7 内核，特点是内部 Flash 仅 128 KB 而内部 SRAM 高达约 1.4 MB |
| **SPI / Octo-SPI Flash** | 串行 / 八线制外部闪存 | 焊接在主板上的非易失性存储芯片（本机标配 Macronix MX25U8035F，8 Mbit = 1 MB），用于存放大型游戏 ROM 与图形资源 |
| **1.8V Logic Level** | 1.8 伏低压逻辑电平 | 现代低功耗外部闪存常用的工作电压；若误接入 3.3V 编程器且未做电平转换，极易烧毁芯片 |
| **SWD (Serial Wire Debug)** | 串行线调试接口 | ARM 架构标准两线制片上调试接口（`SWDIO` + `SWCLK` + `GND`），用于访问内核寄存器、SRAM 与烧录内部 Flash |
| **RDP (Readout Protection)** | 读出保护机制 | STM32 用于防止外部调试器直接读取内部 Flash 固件的硬件熔丝/选项字节机制，分为 Level 0、Level 1 与 Level 2 |
| **Mass Erase** | 全片擦除 | 当用户将 STM32 的 RDP 从 Level 1 降级回 Level 0 时由硬件强制触发的安全机制，清空全部内部 Flash 以防固件泄露 |
| **Shannon Entropy** | 香农信息熵 | 衡量数据随机性的统计指标（0–8 bits/byte）；逆向人员常借此快速区分 Flash 中的空白区、明文代码与加密载荷 |
| **AES-CTR (Counter Mode)** | 高级加密标准计数器模式 | 将分组密码 AES 转化为流密码的工作模式：用密钥加密递增计数器生成密钥流，再与明文按位异或得到密文 |
| **Malleability** | 密文可塑性 | 无认证流密码的固有缺陷：修改密文的某一位会确定性地翻转对应明文的同一位，使无密钥篡改成为可能 |
| **AEAD / Encrypt-then-MAC** | 认证加密 / 先加密后认证 | 蓝队防御裸 CTR 篡改的标准工程方案（如 AES-GCM 或 AES-CTR + HMAC-SHA256），同时提供保密性与完整性保护 |

---

## 一、硬件拆解与系统级侦察：看懂现代 Game & Watch 主板

2020 年底，任天堂为纪念《超级马力欧兄弟》35 周年推出了现代复刻版 **Game & Watch: Super Mario Bros.**。与 1980 年代采用定制掩膜 4 位微控制器的初代掌机不同，这台售价约 50 美元的现代掌机本质上是一块高度集成的 **ARM Cortex-M7 嵌入式开发板**。

在硬件逆向工程中，拿到目标设备的首要任务永远不是盲目刷机，而是**系统级侦察（Hardware Reconnaissance）**：拧开外壳螺丝（任天堂惯用 Y 型防拆螺丝 Tri-wing），在显微镜或放大镜下抄录主板上每一颗关键芯片的丝印型号，查阅对应数据手册（Datasheet / Reference Manual），并画出完整的系统框图：

```text
+-----------------------------------------------------------------------------+
|             Nintendo Game & Watch (Super Mario Bros., 2020) PCB             |
|                                                                             |
|   +---------------------------------------+      Octo-SPI / QSPI 总线       |
|   |        STMicroelectronics             |      (1.8V 低压域, 4/8线高速)   |
|   |        STM32H7B0VBT6 (MCU)            |<===============================>+
|   |  - ARM Cortex-M7 @ 280 MHz            |                                 |
|   |  - 内部 Flash: 128 KB (受 RDP 保护)   |       +----------------------+  |
|   |  - 内部 SRAM : ~1.4 MB                |       | Macronix MX25U8035F  |  |
|   |    (ITCM 64K + DTCM 128K + AXI 1M +..) |       | 外部 SPI Flash (1MB) |  |
|   |  - 内置硬件加密与 OTFDEC 解密引擎     |       | (存放加密 ROM/资源)  |  |
|   +--+----------------+----------------+--+       +----------------------+  |
|      |                |                |                                    |
|      | LTDC + SPI     | GPIO 矩阵      | 主板预留裸露测试点 (SWD Debug)     |
|      v                v                v                                    |
|  +-----------+   +------------+   +--------------------------------------+  |
|  | 320x240   |   | 十字键/A/B |   | SWDIO | SWCLK | GND (NRST 可选)      |  |
|  | 彩色 LCD  |   | TIME/GAME  |   | (可直接飞线或弹簧针接入 ST-Link/Pi)  |  |
|  +-----------+   +------------+   +--------------------------------------+  |
+-----------------------------------------------------------------------------+
```

从 STMicroelectronics 官方《STM32H7A3/7B3 与 STM32H7B0 参考手册》（DM00463927 / RM0455）可以立刻提取出这颗主控最引人注目的“反常”设计：

| 存储 / 硬件模块 | 规格参数 | 逆向工程视角的直接推论 |
| :--- | :--- | :--- |
| **MCU 核心** | ARM Cortex-M7，最高 280 MHz，带 FPU 与 I/D Cache | 算力远超原版 1.79 MHz NES，足以流畅模拟 NES 甚至运行 3D 引擎（下课 DOOM 的硬件前提） |
| **内部 Flash** | 仅 **128 KB**（地址 `0x08000000`） | 属于 STM32H7“超值线（Value Line）”典型特征——容量太小，**不可能**塞下全部游戏 ROM、图标与时钟动画资源 |
| **内部 SRAM** | 约 **1.4 MB**（跨 ITCM / DTCM / AXI / AHB SRAM） | 容量大到足以缓存显存帧缓冲、模拟器状态与从外部 Flash 解密载入的运行数据 |
| **外部 SPI Flash** | Macronix **MX25U8035F**（8 Mbit = **1 MB**，1.8V） | 大容量资产与游戏 ROM（如《超级马力欧兄弟》与《失落的关卡》）必然存放在这颗外部芯片中 |
| **调试测试点** | PCB 表面清晰暴露 `SWDIO`、`SWCLK`、`GND` 焊盘 | 工厂生产测试与烧录通道未做物理熔断或树脂灌封，可直接接入 SWD 调试器探测安全状态 |

> [!TIP]
> **逆向视角衔接（从芯片选型反推固件架构）**：看到“**超小内部 Flash（128 KB）+ 超大内部 SRAM（1.4 MB）+ 外部 SPI Flash（1 MB）**”的组合，经验丰富的固件分析师在通电前就能做出精准预判：128 KB 内部 Flash 一定只放引导程序（Bootloader）、核心硬件驱动、解密例程和精简版模拟器内核；而游戏 ROM 与多媒体资源一定在外部 SPI Flash 中。因此，整个设备的攻击面天然一分为二——**受芯片硬件锁保护的内部 Flash**，以及**暴露在主板走线上的外部 SPI Flash**。

---

## 二、STM32H7B0 调试接口（SWD）与读出保护（RDP）安全模型

定位到主板上的 `SWDIO`、`SWCLK` 与 `GND` 测试点后，下一步就是使用标准调试探针（如 ST-Link、J-Link、CMSIS-DAP 或配置了 OpenOCD 的树莓派）尝试握手连接，查明厂商启用了哪一级别的硬件安全防护。

STM32 系列微控制器提供了三个层级的 **读出保护（Readout Protection, RDP）** 选项字节（Option Bytes），决定了调试器接入后的行为边界：

| RDP 等级 | 选项字节值 | 调试器（SWD）访问权限 | 内部 Flash 可读性 | 解除方式与后果 |
| :--- | :---: | :--- | :--- | :--- |
| **Level 0（无保护）** | `0xAA` | 完全开放，可读写寄存器、SRAM 与内部 Flash | 完全可读可写 | 无需解除（开发板出厂默认态） |
| **Level 1（读出保护）** | 除 `0xAA`/`0xCC` 外任意值 | 允许连接调试器，但禁止从调试口或非内部 Flash 启动模式读取内部 Flash | **禁止通过调试口读取**，访问返回错误或全零 | 允许降级回 Level 0，但硬件会**强制执行全片擦除（Mass Erase）** 清空内部 128 KB Flash |
| **Level 2（永久锁定）** | `0xCC` | **彻底永久禁用 SWD/JTAG 调试接口**与系统 Bootloader | 完全无法通过调试口访问 | **不可逆转**（芯片生命周期内永久锁死） |

在 Game & Watch 上，任天堂配置的是 **RDP Level 1**（而非永久封死调试口的 Level 2）。这意味着当分析人员连接 OpenOCD 探测目标时，会遇到如下典型的硬件安全状态分支：

```mermaid
flowchart TD
    A["连接 SWD 探针到主板测试点"] --> B["OpenOCD 读取 STM32H7B0 选项字节"]
    B --> C{"当前 RDP 防护等级"}
    C -->|"Level 0 无保护"| D["直接转储 128 KB 内部 Flash"]
    C -->|"Level 2 永久锁定"| E["SWD 接口物理不可用并中止"]
    C -->|"Level 1 读出保护"| F["内部 Flash 禁止直接读出"]
    F --> G{"分析目标路线选择"}
    G -->|"路线 1: 保留原厂固件与模拟器"| H["暂不降级 RDP 转向外部 1 MB SPI Flash 探测"]
    G -->|"路线 2: 彻底接管裸机运行自制系统"| I["降级 RDP 至 Level 0 并触发 Mass Erase"]
    H --> J["使用 1.8V 编程器转储 MX25U8035F 密文"]
    I --> K["擦空 128 KB 内部 Flash 获得开放开发板"]
```

这一分支精准地解释了本系列视频的演进逻辑：
- 在**本课（第 1 集）**中，为了**保留原厂内部 Flash 固件**不被擦毁，同时研究原厂系统如何从外部存储加载游戏 ROM，分析重心迅速转向**路线 1**：直接从主板上的外部 SPI Flash（MX25U8035F）下手，先获取那 1 MB 外部数据！
- 而在**下一课（第 2 集：移植 DOOM）**及后续剧集中，则会进一步展示如何通过 **路线 2** 解锁 STM32 跑起完全自研的裸机代码，以及社区后续如何在不破坏原厂固件的情况下安全备份内部 128 KB 固件（第 4 集专题）。

> [!WARNING]
> **硬件实操常见坑点与烧毁风险预警**：
> 1. **切勿直接用 3.3V SPI 编程器夹读 MX25U8035F**：型号中的字母 `U` 代表 **1.8V 低压供电系列**（工作范围通常仅 1.65V–2.0V）。若直接套上廉价 3.3V CH341A 编程器夹子，过压会瞬间击穿外部 Flash 甚至倒灌损坏 STM32H7B0 的 I/O 组（I/O Bank）！必须使用支持 1.8V 电平转换（Level Shifter）的读取工具，或先将芯片从主板热风枪拆焊后置于专用 1.8V 烧录座中。
> 2. **切勿将调试器的 3.3V `VDD` 供电线接到主板供电轨**：仅连接 `SWDIO`、`SWCLK` 与 `GND`（使用设备自带 USB-C 或电池稳定供电），避免不同电源域倒灌（Backfeed）烧坏主板 LDO 与 1.8V 外部闪存。
> 3. **切勿误触发 RDP Level 1 → Level 0 降级**：在尚未做好原厂固件完整备份之前，任何写入 `RDP = 0xAA` 选项字节的操作都会让芯片硬件**永久抹除**内部 128 KB 原厂固件。

---

## 三、外部 SPI Flash 提取与密码学弱点：为什么裸 AES-CTR 无法防止篡改

当成功通过 1.8V 电平安全读出 MX25U8035F 的 1 MB 镜像后，常规固件分析的“三板斧”通常是：`strings` 搜明文字符串、`binwalk` 扫文件魔数头、以及**熵分析（Entropy Analysis）**。

然而面对 Game & Watch 的外部 Flash 转储，常规扫描立刻撞上了第一道加密墙：镜像的绝大部分区域呈现接近 `8.0 bits/byte` 的高信息熵，看不到任何标准 NES ROM 文件头（`NES\x1a`）或明文 ASCII 字符串——任天堂对外部 Flash 进行了加密，而且解密密钥安全地锁在受 RDP Level 1 保护的 STM32H7B0 芯片内部。

就在此时，原视频简介中特别致谢了著名任天堂安全研究员 **SciresM** 提供的一条决定性线索：任天堂在其消费电子与游戏主机生态中，几乎排他性地偏爱 **AES-CTR（Counter Mode，计数器模式）** 来加密只读存储与游戏资产！

为什么“使用 AES-CTR”这一条情报，在密码学逆向眼中价值连城？我们拆解 AES-CTR 的数学定义即可一目了然。

### 1. AES-CTR 的工作原理：把分组密码变成“异或流密码”

在 AES-CTR 模式下，加密引擎并不会直接用 AES 去加密明文数据 $P$，而是将固定随机数 **Nonce（或 IV）** 与随块地址递增的 **Counter（计数器）** 拼接后送入 AES 加密函数，产生一串伪随机字节流——称为**密钥流（Keystream, $KS$）**，随后直接将密钥流与明文按位异或（XOR）：

```text
  [ Nonce | Counter = 0 ]     [ Nonce | Counter = 1 ]     [ Nonce | Counter = 2 ]
            |                           |                           |
            v                           v                           v
      +-----------+               +-----------+               +-----------+
      | AES_Encrypt| <--- Key     | AES_Encrypt| <--- Key     | AES_Encrypt| <--- Key
      +-----------+               +-----------+               +-----------+
            |                           |                           |
            v                           v                           v
      密钥流块 KS_0               密钥流块 KS_1               密钥流块 KS_2
            |                           |                           |
   P_0 ---> (+) <--- 明文        P_1 ---> (+) <--- 明文        P_2 ---> (+) <--- 明文
            |                           |                           |
            v                           v                           v
       密文块 C_0                  密文块 C_1                  密文块 C_2
```

硬件设计师极度偏爱 AES-CTR（尤其是搭配 STM32H7B0 支持的片上实时解密硬件机制），是因为它具备两大嵌入式工程优势：
- **支持任意地址随机读取（Random Access）**：CPU 想要读取外部 Flash 偏移 `0x4020` 处的 16 字节贴图，只需把计数器直接设为对应块号即可瞬间算出 $KS_i$ 并解密，不需要像 AES-CBC 那样从文件头串联解密；
- **加解密电路完全一致**：解密与加密只需要同一个 AES 加密核心（甚至不需要实现 AES 逆变换电路），节省硅片面积且方便硬件流水线预取。

### 2. 致命的密码学边界：保密性不等于完整性

但是，如果嵌入式设备**仅使用裸 AES-CTR 加密外部 Flash**，而没有在加载前校验密文的数字签名（RSA/ECDSA）或消息认证码（HMAC / AES-GCM Tag），就会暴露流密码最经典的密码学弱点——**密文可塑性（Malleability）与已知明文密钥流恢复**：

设外部 Flash 某段地址范围中存储着原厂加密后的游戏 ROM，其明文为 $P_{\text{orig}}$，读出的密文为 $C_{\text{orig}}$，芯片内部密钥与该偏移对应的密钥流为 $KS$。根据异或运算的**自反性**（$A \oplus A = 0$，$A \oplus 0 = A$）：

1. **加密过程**：
   $$C_{\text{orig}} = P_{\text{orig}} \oplus KS$$
2. **已知明文提取密钥流**（无需知道芯片内部 AES 密钥 $K$！）：
   只要分析者手中已经拥有原版明文 ROM $P_{\text{orig}}$（例如广为人知的经典 NES《超级马力欧兄弟》ROM，或者从运行态内存观测到的明文数据），并准确定位了它在外部 Flash 中的起始偏移，只需把转储密文与已知明文按字节异或，即可**完整还原该地址区间对应的密钥流 $KS$**：
   $$KS = C_{\text{orig}} \oplus P_{\text{orig}}$$
3. **无密钥重加密任意等长自定义 ROM**：
   一旦拿到了该地址区间的 $KS$，分析者就可以把任意修改过的新明文 ROM $P_{\text{custom}}$（例如篡改标题文字、替换关卡、甚至换入同尺寸的自制 NES ROM）与 $KS$ 异或，生成“合法密文” $C_{\text{custom}}$ 写回外部 SPI Flash：
   $$C_{\text{custom}} = P_{\text{custom}} \oplus KS = C_{\text{orig}} \oplus (P_{\text{orig}} \oplus P_{\text{custom}})$$
4. **欺骗锁定态 MCU 正常启动**：
   当 Game & Watch 重新上电时，受 RDP 保护的 STM32H7B0 依然使用自己内部保密的密钥 $K$ 与相同的计数器重新算出**一模一样的 $KS$**，并执行解密：
   $$C_{\text{custom}} \oplus KS = (P_{\text{custom}} \oplus KS) \oplus KS = P_{\text{custom}}$$
   芯片丝毫没有察觉外部 Flash 已被掉包，乖乖将自定义 ROM 解密并交给官方模拟器运行！

> [!TIP]
> **逆向视角衔接（如何在黑盒下验证密文是不是流密码 / 定位偏移）**：实战中即使不知道具体加密算法，硬件分析师也常采用**单字节位翻转测试（Bit-Flip Probe）**来快速定性：将外部 Flash 某 1 字节密文与 `0x01` 异或后写回开机观察。如果设备直接卡死/校验失败，说明存在完整性校验（CRC/Hash/签名）；如果屏幕只出现 1 个像素块异常或文字错乱 1 个字符，说明大概率是**无认证的流密码（如 AES-CTR 或 XOR 混淆）**——因为像 AES-CBC/ECB 这样的分组模式翻转 1 比特会导致整个 16 字节分组雪崩式乱码！

---

## 四、动手复现：外部 SPI Flash 熵扫描、CTR 密钥流分析与蓝队 MAC 加固实验

为了避免依赖任何受版权保护的原厂 ROM 文件，同时让你亲手验证从 **SPI Flash 熵扫描 → 已知明文提取 CTR 密钥流 → 无密钥差分重加密 → 蓝队 Encrypt-then-MAC 完整性防御** 的完整技术闭环，下面编写一段零第三方依赖的 Python 3 本地教学实验代码。

将以下脚本保存为 `spi_flash_ctr_lab.py` 并运行：

```python
#!/usr/bin/env python3
"""
教学实验：外部 SPI Flash 熵扫描、CTR 模式已知明文密钥流提取与 Encrypt-then-MAC 防御验证
说明：为保证在标准 Python 3 环境下零依赖直接运行，本实验使用标准库 HMAC-SHA256
构造 CTR 模式计数器密钥流（与硬件 AES-CTR 在明密文异或可塑性上数学性质完全等价）。
"""

import hashlib
import hmac
import math
import struct

# 模拟芯片内部不可直接读出（受 STM32 RDP 保护）的机密密钥与计数器 Nonce
_MCU_SECRET_KEY = b"STM32H7B0_INTERNAL_OTP_KEY_DEMO!"
_MCU_NONCE = b"GW2020_EXTFLASH_"


def ctr_keystream(key: bytes, nonce: bytes, start_offset: int, length: int) -> bytes:
    """按 16 字节分组生成 CTR 密钥流，支持任意字节偏移随机访问（与 AES-CTR 行为一致）"""
    block_size = 16
    first_block = start_offset // block_size
    last_block = (start_offset + length - 1) // block_size
    stream = bytearray()

    for counter in range(first_block, last_block + 1):
        # 将 Nonce 与 64 位小端计数器拼接后通过 PRF 生成 16 字节密钥流块
        counter_block = nonce + struct.pack("<Q", counter)
        ks_block = hmac.new(key, counter_block, hashlib.sha256).digest()[:block_size]
        stream.extend(ks_block)

    # 裁剪对齐到精确的起始字节与长度
    trim_start = start_offset % block_size
    return bytes(stream[trim_start : trim_start + length])


def xor_bytes(a: bytes, b: bytes) -> bytes:
    """按字节执行异或运算"""
    assert len(a) == len(b), "参与异或的字节串长度必须一致"
    return bytes(x ^ y for x, y in zip(a, b))


def shannon_entropy(data: bytes) -> float:
    """计算字节序列的香农熵（单位：bits/byte，范围 0.0 ~ 8.0）"""
    if not data:
        return 0.0
    freq = [0] * 256
    for byte in data:
        freq[byte] += 1
    total = len(data)
    entropy = 0.0
    for count in freq:
        if count > 0:
            p = count / total
            entropy -= p * math.log2(p)
    return entropy


def build_mock_spi_flash() -> tuple[bytes, bytes, int, bytes]:
    """
    构造 64 KB 教学版外部 SPI Flash 镜像：
    - 0x0000 ~ 0x3FFF: 未加密的明文资源与空白擦除区 (0xFF)
    - 0x4000 ~ 0xBFFF: 32 KB 经 CTR 模式加密的模拟教学 ROM
    - 0xC000 ~ 0xFFFF: 空白擦除区 (0xFF)
    """
    flash = bytearray(b"\xff" * 65536)

    # 0x0000 放置明文固件元信息头（低熵区）
    header = b"GW_LAB_FLASH_HEADER_V1\x00" + b"\x00" * 4073
    flash[0x0000:0x1000] = header

    # 构造 32 KB 已知教学 ROM（模拟 8 位主机 PRG/CHR 静态结构）
    rom_size = 32768
    orig_rom = bytearray(b"\xea" * rom_size)  # 模拟 NOP 填充区
    title_offset_in_rom = 0x0020
    orig_title = b"SUPER DEMO BROS 1985"
    orig_rom[title_offset_in_rom : title_offset_in_rom + len(orig_title)] = orig_title
    # 写入一段模拟重置向量表与固定调色板
    orig_rom[0x0100:0x0120] = bytes(range(32))
    orig_rom = bytes(orig_rom)

    # 使用芯片内部密钥对 ROM 区域执行 CTR 加密，写入偏移 0x4000
    rom_flash_offset = 0x4000
    ks = ctr_keystream(_MCU_SECRET_KEY, _MCU_NONCE, rom_flash_offset, rom_size)
    encrypted_rom = xor_bytes(orig_rom, ks)
    flash[rom_flash_offset : rom_flash_offset + rom_size] = encrypted_rom

    # 同时为蓝队加固实验计算该密文区域的 Encrypt-then-MAC 认证标签
    auth_tag = hmac.new(_MCU_SECRET_KEY, encrypted_rom, hashlib.sha256).digest()
    return bytes(flash), orig_rom, rom_flash_offset, auth_tag


def mcu_boot_loader(flash_img: bytes, rom_offset: int, rom_size: int, expected_tag: bytes | None = None) -> None:
    """模拟锁定状态的 MCU 启动加载器：从外部 Flash 读取密文并解密运行"""
    ciphertext = flash_img[rom_offset : rom_offset + rom_size]

    # 若启用蓝队 Encrypt-then-MAC 校验，则在解密前先验证完整性
    if expected_tag is not None:
        actual_tag = hmac.new(_MCU_SECRET_KEY, ciphertext, hashlib.sha256).digest()
        if not hmac.compare_digest(actual_tag, expected_tag):
            print("[MCU 安全启动] 检测到外部 Flash 密文 MAC 校验失败，拒绝解密与执行！")
            return

    ks = ctr_keystream(_MCU_SECRET_KEY, _MCU_NONCE, rom_offset, rom_size)
    plaintext = xor_bytes(ciphertext, ks)
    title = plaintext[0x0020 : 0x0020 + 20].decode("ascii", errors="replace")
    print(f"[MCU 启动成功] 解密后 ROM 标题: {title!r}")


def main() -> None:
    flash_dump, known_orig_rom, rom_offset, valid_mac = build_mock_spi_flash()
    rom_size = len(known_orig_rom)

    print("=== 阶段 1：对 64 KB 外部 SPI Flash 转储执行 4 KB 分块香农熵扫描 ===")
    for addr in range(0, len(flash_dump), 0x1000):
        chunk = flash_dump[addr : addr + 0x1000]
        ent = shannon_entropy(chunk)
        if ent > 7.5:
            label = "高熵区（疑似加密/压缩载荷）"
        elif ent == 0.0:
            label = "空白区（擦除态 0xFF）"
        else:
            label = "低熵区（明文结构/头信息）"
        print(f"  0x{addr:04X} - 0x{addr + 0x0FFF:04X} | 熵值: {ent:.4f} bits/byte | {label}")

    print("\n=== 阶段 2：在未知芯片私钥前提下，利用已知明文提取 CTR 密钥流 ===")
    # 1. 读取加密区密文 C
    ciphertext = flash_dump[rom_offset : rom_offset + rom_size]
    # 2. 利用已知明文 P_orig 还原等长密钥流: KS = C XOR P_orig
    recovered_ks = xor_bytes(ciphertext, known_orig_rom)
    print(f"  已成功提取 {len(recovered_ks)} 字节密钥流，前 16 字节: {recovered_ks[:16].hex()}")

    # 3. 构造自定义修改版教学 ROM（替换标题字符串）
    custom_rom = bytearray(known_orig_rom)
    new_title = b"HELLO RETRO LAB 2026"
    custom_rom[0x0020 : 0x0020 + len(new_title)] = new_title

    # 4. 使用提取的密钥流加密自定义 ROM: C' = P_custom XOR KS
    patched_ciphertext = xor_bytes(bytes(custom_rom), recovered_ks)
    patched_flash = bytearray(flash_dump)
    patched_flash[rom_offset : rom_offset + rom_size] = patched_ciphertext
    patched_flash = bytes(patched_flash)

    # 验证无需密钥流全量提取的等价差分修改公式: C' == C XOR (P_orig XOR P_custom)
    diff_mask = xor_bytes(known_orig_rom, bytes(custom_rom))
    assert patched_ciphertext == xor_bytes(ciphertext, diff_mask)
    print("  差分异或等价性校验通过: C' == C XOR (P_orig XOR P_custom)")

    print("\n=== 阶段 3：对比“无认证 CTR”与“Encrypt-then-MAC 加固”加载结果 ===")
    print("  [场景 A] 原始未修改 Flash 启动：")
    mcu_boot_loader(flash_dump, rom_offset, rom_size, expected_tag=None)
    print("  [场景 B] 无完整性校验（裸 CTR）加载修改后 Flash：")
    mcu_boot_loader(patched_flash, rom_offset, rom_size, expected_tag=None)
    print("  [场景 C] 启用 HMAC-SHA256 完整性校验后加载修改后 Flash：")
    mcu_boot_loader(patched_flash, rom_offset, rom_size, expected_tag=valid_mac)


if __name__ == "__main__":
    main()
```

### 运行输出与分析

执行 `python3 spi_flash_ctr_lab.py` 后，终端输出如下：

```text
=== 阶段 1：对 64 KB 外部 SPI Flash 转储执行 4 KB 分块香农熵扫描 ===
  0x0000 - 0x0FFF | 熵值: 0.0676 bits/byte | 低熵区（明文结构/头信息）
  0x1000 - 0x1FFF | 熵值: 0.0000 bits/byte | 空白区（擦除态 0xFF）
  0x2000 - 0x2FFF | 熵值: 0.0000 bits/byte | 空白区（擦除态 0xFF）
  0x3000 - 0x3FFF | 熵值: 0.0000 bits/byte | 空白区（擦除态 0xFF）
  0x4000 - 0x4FFF | 熵值: 7.9488 bits/byte | 高熵区（疑似加密/压缩载荷）
  0x5000 - 0x5FFF | 熵值: 7.9540 bits/byte | 高熵区（疑似加密/压缩载荷）
  0x6000 - 0x6FFF | 熵值: 7.9532 bits/byte | 高熵区（疑似加密/压缩载荷）
  0x7000 - 0x7FFF | 熵值: 7.9550 bits/byte | 高熵区（疑似加密/压缩载荷）
  0x8000 - 0x8FFF | 熵值: 7.9526 bits/byte | 高熵区（疑似加密/压缩载荷）
  0x9000 - 0x9FFF | 熵值: 7.9564 bits/byte | 高熵区（疑似加密/压缩载荷）
  0xA000 - 0xAFFF | 熵值: 7.9547 bits/byte | 高熵区（疑似加密/压缩载荷）
  0xB000 - 0xBFFF | 熵值: 7.9479 bits/byte | 高熵区（疑似加密/压缩载荷）
  0xC000 - 0xCFFF | 熵值: 0.0000 bits/byte | 空白区（擦除态 0xFF）
  0xD000 - 0xDFFF | 熵值: 0.0000 bits/byte | 空白区（擦除态 0xFF）
  0xE000 - 0xEFFF | 熵值: 0.0000 bits/byte | 空白区（擦除态 0xFF）
  0xF000 - 0xFFFF | 熵值: 0.0000 bits/byte | 空白区（擦除态 0xFF）

=== 阶段 2：在未知芯片私钥前提下，利用已知明文提取 CTR 密钥流 ===
  已成功提取 32768 字节密钥流，前 16 字节: 35969c97c045fe3720cbdbe6247f8df7
  差分异或等价性校验通过: C' == C XOR (P_orig XOR P_custom)

=== 阶段 3：对比“无认证 CTR”与“Encrypt-then-MAC 加固”加载结果 ===
  [场景 A] 原始未修改 Flash 启动：
[MCU 启动成功] 解密后 ROM 标题: 'SUPER DEMO BROS 1985'
  [场景 B] 无完整性校验（裸 CTR）加载修改后 Flash：
[MCU 启动成功] 解密后 ROM 标题: 'HELLO RETRO LAB 2026'
  [场景 C] 启用 HMAC-SHA256 完整性校验后加载修改后 Flash：
[MCU 安全启动] 检测到外部 Flash 密文 MAC 校验失败，拒绝解密与执行！
```

### 从蓝队与嵌入式安全架构视角总结加固策略

通过上面的对比实验，可以清晰地提炼出物联网与消费电子设备在设计“**内部受保护 MCU + 外部非易失性 Flash**”架构时必须遵循的四条核心防御基线：

1. **绝不裸用流密码或无认证分组模式保护代码/资产**：即使使用了强算法 AES-128/256，只要采用裸 CTR 模式而缺少完整性校验，外部 Flash 的任何字节都可以被离线已知明文替换。工程上应当使用 **AEAD 认证加密模式（如 AES-GCM）** 或 **Encrypt-then-MAC（AES-CTR + HMAC-SHA256）**，并在解密加载前使用常数时间比较函数校验认证标签。
2. **建立片上信任根（Root of Trust）的签名验证**：如果外部 Flash 仅需防篡改（而非保密），甚至应优先对外部镜像做 **非对称数字签名校验（ECDSA / Ed25519 / RSA-PSS）**，将公钥固化在芯片内部受保护 Flash 中，确保只有经过厂商签名的镜像能被加载。
3. **量产环境评估 RDP Level 2 或分层锁闭策略**：RDP Level 1 虽然阻止了直接读出内部 Flash，但仍暴露了调试接口状态与降级能力；对于涉及金融支付或敏感密钥的量产 IoT 芯片，通常在产线测试结束后烧录至 **RDP Level 2** 彻底关闭调试口（同时权衡售后返修成本）。
4. **防范外置总线侧信道与重放攻击**：对于支持高速片上实时解密（OTFDEC）的外部 Flash，如果采用按块独立校验的机制，还应结合版本计数器与地址绑定（Nonce 中混入块物理地址），防止攻击者把合法密文块搬运（Relocation）或回滚（Rollback）到旧版本。

> [!TIP]
> **逆向视角衔接（从外部 Flash 补丁走向原生自制代码）**：本课展示的 CTR 密钥流替换本质上是“**借壳生蛋**”——依然依赖任天堂内部 128 KB Flash 里的原厂模拟器去运行自定义 ROM，无法突破原厂模拟器的功能边界。如果你想在 Game & Watch 的 280 MHz Cortex-M7 上运行《毁灭战士（DOOM）》这类完全脱离原厂模拟器的原生 3D 程序，就必须跨入下一课的核心战场：解锁 STM32H7B0 裸机执行环境，并在 1.1 MB 极限 Flash 空间内重塑整个游戏引擎！

---

> [!WARNING]
> **合规与版权研究边界**：注意原视频作者在简介第一行就注明了因版权申诉不得不对部分游戏画面打码。在学习硬件安全与嵌入式逆向时，务必仅针对**个人合法购买并拥有的实体硬件**进行离线安全研究，绝不传播、分发受版权保护的原厂固件镜像或游戏 ROM 文件，本系列全部实验均使用自构造无害教学样本复现原理。

---

## 课后动手小练习

### 练习 1：流密码差分篡改的手工推演
假设某嵌入式教学设备使用裸 AES-CTR（无 MAC 校验）加密外部 SPI Flash。你在离线转储的密文偏移 `0x4020` 处读到 4 字节十六进制密文为 `A3 1F 7C 09`，且已知该位置对应的原始明文 ASCII 字符串为 `"DEMO"`（十六进制 `44 45 4D 4F`）。
请不借助脚本、仅通过手工位运算求出：
1. 该 4 字节对应的 CTR 密钥流 $KS$ 是多少？
2. 若想在不获取芯片 AES 密钥的前提下，让设备重启解密后在此处读到 `"TEST"`（十六进制 `54 45 53 54`），应当向外部 Flash 偏移 `0x4020` 处写入哪 4 个十六进制字节？

<details><summary>点击查看参考答案与解析</summary>

1. **提取 4 字节密钥流 $KS = C_{\text{orig}} \oplus P_{\text{orig}}$**：
   - 字节 0：`0xA3 ^ 0x44 = 0xE7`
   - 字节 1：`0x1F ^ 0x45 = 0x5A`
   - 字节 2：`0x7C ^ 0x4D = 0x31`
   - 字节 3：`0x09 ^ 0x4F = 0x46`
   - 因此 4 字节密钥流为：`E7 5A 31 46`。

2. **计算篡改后的目标密文 $C_{\text{new}} = P_{\text{new}} \oplus KS$**：
   - 字节 0：`0x54 ^ 0xE7 = 0xB3`
   - 字节 1：`0x45 ^ 0x5A = 0x1F`（注意：原字符 `'E'` 与新字符 `'E'` 相同，对应密文字节保持 `0x1F` 不变！）
   - 字节 2：`0x53 ^ 0x31 = 0x62`
   - 字节 3：`0x54 ^ 0x46 = 0x12`
   - 因此应写回外部 Flash 的 4 字节密文为：`B3 1F 62 12`。

3. **交叉验证**：也可直接使用差分异或 $C_{\text{new}} = C_{\text{orig}} \oplus (P_{\text{orig}} \oplus P_{\text{new}})$，例如字节 0：`0xA3 ^ (0x44 ^ 0x54) = 0xA3 ^ 0x10 = 0xB3`，完全一致。

</details>

### 练习 2：为什么“已知明文 + AES-CTR 密钥流提取”无法反推出 AES 密钥？
有初学者误以为：“既然我都提取出整整 32 KB 的密钥流 $KS$ 了，那我不就可以把这 32 KB 的 AES 密文块反解出芯片内部的 128 位 AES 密钥 $K$ 吗？”
请结合分组密码的安全性定义，解释为什么这一想法行不通，并说明提取出的 $KS$ 有什么局限性。

<details><summary>点击查看参考答案与解析</summary>

1. **为什么无法反推出 AES 密钥 $K$**：
   - 在 AES-CTR 中，每一个 16 字节密钥流块满足 $KS_i = \text{AES}_K(\text{Nonce} \parallel i)$。
   - 即使攻击者同时知道输入（计数器块 $\text{Nonce} \parallel i$）和输出（密钥流块 $KS_i$），反推密钥 $K$ 等价于对标准 AES-128 实施**已知明文密钥恢复攻击（Key-Recovery Attack）**。在当前公开密码学水平下，AES 抵抗此类攻击的计算复杂度仍接近穷举 $2^{128}$，实际上完全不可行。

2. **仅持有密钥流 $KS$ 的工程局限性**：
   - **区间绑定**：提取出的 $KS$ 仅对**同一台设备**（若每台设备芯片密钥唯一）且**完全相同的 Flash 地址区间**有效。如果某个外部 Flash 区域你完全没有对应的已知明文，你就无法还原那一段地址的密钥流；
   - **长度受限**：你无法用 32 KB 的已知密钥流去加密一段 64 KB 的自定义 ROM，超出的 32 KB 因为没有对应计数器生成的密钥流而无法正确解密。

</details>

### 练习 3：改造本地实验，模拟“计数器未绑定物理地址导致的密钥流重用（Two-Time Pad）”失效与修复
请修改本课的 `spi_flash_ctr_lab.py`：
1. 思考如果在 `ctr_keystream` 中**错误地把同一段 Nonce + 从 0 开始的计数器**用于两块不同的外部 Flash 分区（例如分区 A 在 `0x4000`，分区 B 在 `0x8000`，都从 `counter = 0` 开始加密），会导致什么经典密码学灾难（Two-Time Pad）？
2. 在脚本中写出验证逻辑，证明当两个分区复用相同密钥流时，直接计算 $C_A \oplus C_B$ 会完全消去密钥流，直接暴露明文异或值 $P_A \oplus P_B$。

<details><summary>点击查看参考答案与解析</summary>

1. **Two-Time Pad（密钥流重用）灾难原理**：
   当两段不同明文 $P_A$ 与 $P_B$ 使用了**完全相同的密钥与计数器起始值**生成同一份密钥流 $KS$ 时：
   $$C_A \oplus C_B = (P_A \oplus KS) \oplus (P_B \oplus KS) = P_A \oplus P_B$$
   密文异或后密钥流彻底抵消！如果 $P_A$ 中存在已知头部或大量零字节（如结构体填充区 `0x00`），$P_B$ 对应位置的明文就会直接裸露出来。（此外，同一设计缺陷还会附带引发**加密块重定位 / Block Relocation** 风险：直接把分区 A 的密文块 $C_A$ 搬运至分区 B，由于计数器未绑定物理地址，芯片在分区 B 仍会按 `counter = 0` 将其原样解密为 $P_A$。）

2. **Python 验证代码片段**：

```python
# 假设分区 A 与分区 B 错误地复用了同一个起始计数器 (start_offset=0)
ks_reused = ctr_keystream(_MCU_SECRET_KEY, _MCU_NONCE, start_offset=0, length=20)
p_a = b"SUPER DEMO BROS 1985"
p_b = b"SECRET_FLAG_DATA_999"

c_a = xor_bytes(p_a, ks_reused)
c_b = xor_bytes(p_b, ks_reused)

# 攻击者无需密钥即可消去密钥流：c_a XOR c_b == p_a XOR p_b
leaked_xor = xor_bytes(c_a, c_b)
assert leaked_xor == xor_bytes(p_a, p_b)
# 若已知 p_a，则瞬间恢复未知密文对应的明文 p_b
recovered_p_b = xor_bytes(leaked_xor, p_a)
print("密钥流重用导致直接恢复分区 B 明文:", recovered_p_b)
```

3. **蓝队修复原则**：在基于外部 Flash 的 CTR 加密设计中，计数器必须与**全局绝对物理地址块号**（如 `offset // 16`）强绑定，且每次重刷固件若更换镜像应同步轮换 Nonce，并叠加独立认证标签（AEAD）。

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：本课起点（[查看通关向导](../../../LEARNING-PATH.md)） ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[在 Game & Watch 上移植 DOOM：STM32H7B0 裸机内存工程与…](./02-doom-on-the-game-and-watch.md)

# 用 YouTube 银牌触发硬件故障注入：Game Boy Boot ROM 提取史与抗毛刺防御解析（Hacking the Game Boy with a Silver Play Button）

> 📍 **当前位置**：[首页](../../../README.md) › [🧭 通关向导](../../../LEARNING-PATH.md) › [阶段 5](../../README.md) › [方向目录](../README.md) › [5.5.2 Game Boy 底层 ROM 与硬件机制（8 集）](./README.md) › 第 8 / 8 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [阶段 5：细分方向进阶（6 大方向全深度展开）](../../README.md) |
> | **所属课程** | [5.5.2 stacksmashing — Game Boy Hacking](./README.md)（第 8 / 8 课） |
> | **原视频直达** | [Hacking the Game Boy with a Silver Play Button](https://www.youtube.com/watch?v=64FgfhfvJ4s&list=PLniOzp3l9V82onKsktyyKlIenAAUj45Mk&index=8)（作者：stacksmashing） |
> | **时长 / 章节范围** | 4:41（10 万订阅纪念特辑：回顾 Game Boy 片上 Boot ROM 提取技术演进，使用自定义 `gb-bootrom-dumper` 卡带与金属银牌触发时钟故障注入绕过 `0xFF50` 锁定） |
> | **前置知识** | 本课程第 1 课（Game Boy Boot ROM 与内存映射基础）、数字逻辑时钟与触发器基本概念、基础汇编与 Python 语法 |
> | **资料溯源与严谨度标注** | 基于本集原视频元数据与对应核心逆向技术原理编写，原样本逐帧细节与偏移请对照原视频；历史研究脉络参照原视频简介所列公开文献（Gekkio Disobey 2018、BennVenn MGB、Costis SGB、Decapped ROM Extraction 及 `stacksmashing/gb-bootrom-dumper`），DMG Boot ROM 末尾指令与寄存器行为参照 Pan Docs 公开规范，文内 Python 仿真脚本已在本地实测验证 |

---

## 本节学习目标

学完本课，你将能够：

1. 准确理解初代 Game Boy（DMG）片上 **256 字节 Boot ROM** 在 `0x00FC–0x00FF` 处通过向 **`0xFF50`** 写入非零值实现“自毁式解除映射（Unmapping）”的硬件地址译码原理。
2. 系统梳理硬件逆向领域提取受保护片上 Boot ROM 的三大经典技术流派——**侵入式开盖显微提取（Chip Decapping）**、**超频与时钟故障注入（Clock Glitching）** 及 **供电电压毛刺（Voltage Glitching）**，理解原视频致敬的多项历史里程碑工作。
3. 从数字电路底层（建立时间 $t_{su}$ / 保持时间 $t_h$ 违例）看懂“为什么短暂干扰晶振时钟会导致 CPU 跳过指令或 PC 偏离”，并掌握自定义转储卡带中 **NOP Sled（空指令滑板）** 的容错放大机理。
4. 通过本地可运行的 Python 仿真实验，对比 **1989 年单点锁存架构的脆弱性** 与 **现代芯片抗毛刺安全启动（Glitch Sensor + 双轨冗余锁定 + CFI 控制流校验 + 硬件执行隔离）** 的蓝队加固设计。
5. 完成整个 **5.5.2 Game Boy Hacking** 课程的知识闭环，能够将本系列学到的卡带防伪、ROM 逆向、内存越界、串口协议与硬件故障注入思维迁移到现代嵌入式与 IoT 设备安全评估中。

---

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **Boot ROM (Mask ROM)** | 片上启动掩膜只读存储器 | 固化在 Sharp LR35902 硅片内部的 256 字节引导代码，出厂不可改写，开机时覆盖映射在 `0x0000–0x00FF` |
| **Memory Unmapping** | 内存解除映射 | 启动结束时通过写硬件控制寄存器隐藏片上 Boot ROM，使 `0x0000–0x00FF` 恢复指向外部卡带 ROM 的机制 |
| **`0xFF50` (`BOOT` / `BANK`)** | Boot ROM 禁用控制寄存器 | 硬件单向锁存寄存器：一旦写入非零值即永久禁用片上 Boot ROM，直到下一次硬件复位前无法恢复 |
| **Fault Injection (FI)** | 故障注入 | 一种物理层硬件安全分析技术，通过瞬时扰动时钟、电源电压或电磁场，诱使处理器发生指令跳过或位翻转 |
| **Clock Glitching** | 时钟毛刺注入 | 在正常时钟信号上叠加极窄脉冲或瞬时短接晶振回路，破坏触发器建立/保持时间约束，从而干扰指令执行 |
| **Voltage Glitching** | 电压毛刺注入 | 通过高速开关（如 MOSFET Crowbar）极短暂拉低芯片供电轨 $V_{CC}$，导致组合逻辑传播延迟超标而产生计算异常 |
| **Chip Decapping** | 芯片开盖（物理剥离） | 利用化学试剂或机械研磨去除芯片环氧树脂封装，裸露硅片裸晶（Die）以在显微镜下直接读出掩膜 ROM 数据 |
| **Setup / Hold Time** | 建立时间与保持时间 | 数字触发器在时钟有效沿前后要求输入信号必须保持稳定的最小时间窗口，违例将导致采样到错误状态 |
| **NOP Sled** | 空指令滑板 | 在卡带 ROM 中连续填充大片 `0x00`（`NOP`）指令的区域，使故障后意外跳入任意位置的 PC 都能平滑滑向转储代码 |
| **Crystal Oscillator** | 石英晶体振荡器 | 为 Game Boy CPU 提供稳定 `4.194304 MHz` 主时钟节拍的外部振荡元件，是时钟毛刺实验的典型物理作用点 |
| **Glitch Detector** | 毛刺检测传感器 | 现代安全芯片内置的模拟/数字监控电路，可即时感知异常时钟脉宽或供电跌落并强制触发芯片安全复位 |
| **Redundant Execution** | 冗余执行 / 双轨校验 | 现代安全启动软件对抗单点指令跳过的方法：将关键锁定与鉴权指令多次重复并引入控制流完整性校验（CFI） |

---

## 一、最后一道防线：`0xFF50` 硬件自毁式映射与 256 字节的秘密

在本课程第 1 课中，我们剖析了 Game Boy 如何利用片上 256 字节 Boot ROM 完成 Nintendo Logo 滚动与头部校验和检查。那么一个自然而然的逆向问题就出现了：**如果我把自己的自定义程序烧录到一张普通卡带上，开机后直接去读 `0x0000–0x00FF`，能把这 256 字节神秘的 Boot ROM 读出来吗？**

答案是：**在正常启动流程下，绝对读不到！**

依据 Pan Docs 公开的 DMG Boot ROM 反汇编结果，片上 Boot ROM 在确认卡带 Logo 与校验和全部合法之后，于自身最末尾的 4 个字节（`0x00FC–0x00FF`）执行了两条极其精炼的 Sharp LR35902 机器指令：

```assembly
; 初代 Game Boy (DMG) 片上 Boot ROM 最末尾的 4 字节（公开已知指令）
0x00FC:  3E 01      LD   A, $01       ; 将非零值 0x01 载入累加器 A
0x00FE:  E0 50      LDH  ($50), A     ; 向内存映射 I/O 寄存器 0xFF50 ($FF00 + $50) 写入 0x01
; ---> 执行完 0x00FE 的瞬间，硬件锁存器永久切断片上 Boot ROM 映射！
; ---> 程序计数器 PC 自然递增到 0x0100，开始执行外部卡带 ROM 的第一条指令！
```

我们可以用内存地址译码视图直观看到 `0x00FE` 执行前后一刹那的巨变：

```text
执行 0x00FE (LDH ($50), A) 之前              执行 0x00FE (LDH ($50), A) 之后
[硬件锁存器 BOOT_DISABLE = 0]               [硬件锁存器 BOOT_DISABLE = 1 (复位前不可逆)]

+-------------------------------+           +-------------------------------+
| 0x0000 - 0x00FF (256 Bytes)   |           | 0x0000 - 0x00FF (256 Bytes)   |
|  ★ 片上内部 Boot ROM (可见!)   |   ====>   |  外部卡带 ROM 头部中断向量区   |
+-------------------------------+           +-------------------------------+
| 0x0100 - 0x7FFF               |           | 0x0100 - 0x7FFF               |
|  外部卡带 ROM (含 Logo/游戏)   |           |  外部卡带 ROM (PC 从 0x0100 起)|
+-------------------------------+           +-------------------------------+
       ▲                                           ▲
 只有 Boot ROM 自己能在此阶段运行             卡带代码获得控制权时，Boot ROM 已彻底“隐身”
```

这段设计的精妙之处在于：
1. **单向硬件锁存（One-Way Latch）**：向 `0xFF50` 写入非零值后，芯片内部的组合译码电路就会永久拉低片上 Mask ROM 的片选使能信号，把 `0x0000–0x00FF` 的读取请求全部导向外部卡带槽。哪怕卡带程序之后再往 `0xFF50` 写 `0x00`，硬件也不会理睬——唯一能重新映射 Boot ROM 的正常途径就是彻底断电或硬件复位，而一旦复位，CPU 又回到了由 Boot ROM 独占控制权的起点。
2. **纯软件无解**：在没有软件漏洞（例如 Boot ROM 本身不执行任何来自卡带的代码、也没有缓冲区溢出）的前提下，外部卡带上的任何普通程序在 `0x0100` 启动时面对的都是“人去楼空”的 `0x0000–0x00FF`。

> [!TIP]
> **逆向视角衔接：现代 SoC 普遍沿用的“启动后关锁（Latch-and-Lock）”信任根模型**
> 1989 年任天堂在 8 位掌机上实现的 `0xFF50` 机制，实际上正是现代高安全芯片的经典雏形。无论是智能手机 SoC（如高通 PBL、Apple SecureROM）在完成一级引导后关闭片上 ROM/熔丝密钥读权限，还是工业 MCU（如 STM32 / NXP / ESP32）在启动后锁定 OTP 密钥区，其核心思想都是**“用硬件单向锁存器把信任根（Root of Trust）锁死在更高特权的启动窗口内”**。因此，理解 `0xFF50` 的脆弱面与加固思路，等于推开了现代嵌入式安全审计的大门。

---

## 二、Game Boy Boot ROM 提取技术演进图谱（原视频五大参考资料全解）

在原视频简介中，stacksmashing 满怀敬意地列出了 Game Boy 硬件逆向史上几座里程碑式的参考资料。把它们串成一条时间线，正好构成了一张完整的**硬件逆向提取技术分类图谱**：

| 时期 / 研究者 | 技术类别 | 核心原理与历史意义 | 优点与局限 |
| :--- | :--- | :--- | :--- |
| **neviksti / dot-matrix-game** (`Decapped ROM extraction`) | **侵入式物理提取**（Chip Decapping） | 使用强酸等化学方法剥离 Game Boy 主芯片封装露出硅片裸晶，在金相显微镜下拍摄 Mask ROM 单元阵列，通过肉眼与图像识别逐位读取晶体管连接状态，首次还原完整 DMG Boot ROM | 100% 确定性还原，不依赖逻辑漏洞；但会永久破坏目标芯片，且需危险化学试剂与昂贵显微设备 |
| **Costis Sideris** (`sgb_hack`, 2009) | **非侵入式时钟异常**（超频 / 时钟干扰） | 针对 Super Game Boy（SGB）与 Game Boy Color，利用时钟操纵与超频异常诱使处理器跳出预期锁定流程，不破坏芯片即导出内部 Boot ROM | 无需开盖破坏硬件，开启了复古掌机非侵入式故障注入的先河 |
| **BennVenn** (`MGB.htm`, 2014–2015) | **极简时钟毛刺**（晶振瞬间短接） | 在 Game Boy Pocket（MGB）上发现：只需用一根普通导线瞬间短接主晶振引脚扰乱时钟，配合自定义卡带即可让 CPU 失步跳过 Boot ROM 关闭流程并读出内部 ROM | 几乎零硬件成本，证明了单点软件锁存面对粗粒度物理时钟扰动的脆弱性 |
| **Gekkio** (`Disobey 2018` 演讲) | **精细硬件逆向与时序表征** | 在黑客大会 Disobey 2018 系统讲授如何逆向 Game Boy 的精确周期级（T-cycle / M-cycle）微架构行为、测试不同主板修订版的 Boot ROM 变体，推动了高精度模拟器 *Mooneye-GB* 的诞生 | 为整个社区建立了严谨的硬件测量、逻辑分析与验证标准 |
| **stacksmashing** (`gb-bootrom-dumper` + Silver Play Button) | **趣味故障注入 + 自定义转储卡带** | 为庆祝 YouTube 频道达成 10 万订阅，用导电金属材质的 **YouTube 银牌（Silver Play Button）** 作为极简物理干扰工具轻触主板晶振/时钟相关回路制造时钟毛刺，配合开源自定义转储卡带 `gb-bootrom-dumper` 捕获跳过 `0xFF50` 锁存的瞬间并转储 256 字节 Boot ROM | 极具极客幽默感，直观揭示“哪怕一块纪念奖牌，只要能引入满足时序违例的物理毛刺，就能撼动缺乏硬件防护的信任根” |

下面这张 Mermaid 流程图清晰对比了 **正常启动流程** 与 **故障注入绕过 `0xFF50` 进入卡带转储器** 的两条执行路径：

```mermaid
flowchart TD
    A["上电复位: PC = 0x0000, BOOT_DISABLE = 0"] --> B["执行片上 Boot ROM: 滚动 Logo 与头部校验"]
    B --> C{"执行到 0x00FC-0x00FE (写 0xFF50 关闭映射)"}
    C -->|"正常稳定时钟"| D["LDH ($50), A 生效: BOOT_DISABLE 置 1"]
    D --> E["PC 滑入 0x0100: 执行外部卡带代码"]
    E --> F["读取 0x0000-0x00FF 仅见卡带自身数据 (Boot ROM 已隐藏)"]

    C -->|"物理时钟毛刺命中关键窗口"| G["建立时间违例: 0x00FE 写操作被跳过 或 PC 异常跃迁"]
    G --> H["BOOT_DISABLE 依然保持为 0 (Boot ROM 未解除映射!)"]
    H --> I["PC 落入自定义卡带的大片 NOP Sled (0x0100+)"]
    I --> J["滑入 gb-bootrom-dumper 例程: 逐字节读取 0x0000-0x00FF"]
    J --> K["成功提取并输出完整 256 字节片上 Boot ROM"]
```

---

## 三、故障注入（Fault Injection）的数字电路底层机理

很多初学者看视频时都会惊叹：“为什么拿银牌或导线碰一下晶振引脚，就能让 CPU 恰好不执行 `LDH ($50), A`？这难道不是玄学吗？”

其实背后没有任何玄学，全都是教科书级别的数字集成电路物理定律。

### 3.1 建立时间（$t_{su}$）违例与指令跳过

CPU 内部由成千上万个 **组合逻辑门**（加法器、指令译码器、地址比较器）和 **时序触发器（Flip-Flop）** 构成。在两个相邻的时钟上升沿之间，电信号必须完成从上一级触发器出发、穿过组合逻辑电路计算、最终到达下一级触发器输入端并保持稳定的全过程：
- **传播延迟（$t_{pd}$）**：电信号穿过组合逻辑门所需的时间；
- **建立时间（Setup Time, $t_{su}$）**：在下一个时钟沿到来之前，数据信号必须提前稳定下来的最小时间；
- **时钟周期约束**：正常工作必须满足 $T_{clk} \ge t_{cq} + t_{pd} + t_{su}$。

当物理干扰（如短接晶振制造极窄毛刺脉冲，或瞬时拉低供电电压 $V_{CC}$ 使晶体管充放电变慢导致 $t_{pd}$ 剧增）打破了这个不等式时，下一级触发器会在信号尚未稳定时提前采样！

```text
正常 4.194 MHz 时钟周期 (周期足够长，满足 T_clk >= t_pd + t_su)：
CLK   :  ___|‾‾‾‾‾‾|______|‾‾‾‾‾‾|______|‾‾‾‾‾‾|______
指令  :     [ 取指 0x00FE ] [ 译码/写 0xFF50 稳定生效 ]

注入时钟毛刺 (在关键写周期内突然插入一个极窄异常沿)：
CLK   :  ___|‾‾‾‾‾‾|__|‾|_|‾‾‾‾‾‾|______|‾‾‾‾‾‾|______
                       ▲
                 [异常窄脉冲!]
                 组合逻辑尚未把“写使能信号 + 0xFF50 地址”送达锁存器，
                 触发器已被迫提前采样旧状态 -> 写 0xFF50 失效，PC 却已前进到 0x0100！
```

结果在宏观的指令集架构（ISA）层面上，就表现为以下三种经典故障效应之一：
1. **指令跳过（Instruction Skip）**：关键指令（例如 `0x00FE` 的 `LDH ($50), A` 或条件跳转检查）等效于被替换成了 `NOP`，写使能未触发而 `PC` 继续推进；
2. **总线数据位翻转（Data/Opcode Corruption）**：从 ROM 读出的操作码或寄存器值出现位错误；
3. **程序计数器（PC）跑飞**：PC 跳到非预期地址——如果此时卡带里铺满了大片 `NOP`（空指令滑板），即便 PC 随机跑飞到 `0x0100–0x7EFF` 之间的任意地址，CPU 也会一路平稳滑行，最终精准落入我们布置在卡带后部的 Dumper 例程！

### 3.2 自定义转储卡带（`gb-bootrom-dumper` 原理）的教学汇编解析

为了最大化捕获那转瞬即逝的故障窗口，硬件逆向工程师在编写转储卡带 ROM 时通常采用一套非常精巧的“**宽着陆区 + 特征自检 + 安全转存**”结构。下面是一段符合 Sharp LR35902（RGBDS 语法风格）的完整教学汇编框架，配合逐行中文注释展示其工作原理：

```assembly
; ============================================================================
; 教学示例：Game Boy 片上 Boot ROM 检测与安全转存卡带结构 (RGBDS 语法)
; 目的：展示 NOP Sled 容错放大机理、0x0000 特征识别与 256B 转存至 WRAM 流程
; 注意：仅用于理解 1989 年 DMG 历史架构原理，需先通过合法头部校验布局
; ============================================================================

SECTION "Entry", ROM0[$0100]
    ; 0x0100 - 0x0103：标准卡带入口点
    ; 若故障恰好跳过 0x00FE (LDH ($50), A)，PC 将平滑进入此处
    nop
    jp   DumperMain               ; 立即跳转至转储检测主程序

; 0x0104 - 0x014F：合法卡带头部（需包含标准 48B Nintendo Logo 与正确 0x014D 校验和，
;                  确保 Boot ROM 能够正常跑完滚动动画并抵达 0x00FE 附近窗口）

SECTION "NopSled", ROM0[$0150]
    ; 大面积 NOP 滑板（例如铺满 0x0150 至 0x3EFF，全为操作码 0x00）：
    ; 即使时钟毛刺导致 PC 随机跃迁至卡带前 16 KiB 的任意地址，
    ; CPU 都会一路安全执行 NOP，最终滑落到下方的 DumperMain！
    ds   $3DB0, $00               ; 定义连续 0x3DB0 个 0x00 (NOP) 字节

SECTION "Dumper", ROM0[$3F00]
DumperMain:
    di                            ; 1. 立即关闭全部中断，防止未初始化的外部中断干扰转存
    ld   sp, $DFFF                ; 2. 在内部工作内存 WRAM 顶部建立安全栈指针

    ; 3. 快速检测 Boot ROM 是否仍然映射在 0x0000：
    ;    已知 DMG 官方 Boot ROM 地址 0x0000 的第一条指令为 LD SP, $FFFE (操作码 0x31)
    ;    而我们可以在自己卡带的 0x0000 处故意放置 0x00 (或其他非 0x31 哨兵值)
    ld   a, [$0000]               ; 读取当前映射在 0x0000 的首字节
    cp   $31                      ; 与 DMG Boot ROM 首字节 0x31 比对
    jr   nz, .bootrom_hidden      ; 若不相等，说明 0xFF50 已正常关闭映射，本轮故障未命中

.bootrom_exposed:
    ; 4. 命中成功！立即将 0x0000 - 0x00FF 全部 256 字节拷贝至 WRAM (0xC000 - 0xC0FF)
    ld   hl, $0000                ; 源地址：片上 Boot ROM 起始处
    ld   de, $C000                ; 目的地址：WRAM 缓冲区
    ld   b, $00                   ; 循环计数：B = 0 在 dec b / jr nz 中恰好循环 256 次

.copy_loop:
    ld   a, [hl+]                 ; 读取 [HL] 并自增 HL (LR35902 特色指令 LDI A, (HL))
    ld   [de], a                  ; 存入 WRAM 目标缓冲区
    inc  de                       ; 目的指针前进 1 字节
    dec  b                        ; 计数器减 1
    jr   nz, .copy_loop           ; 未满 256 字节则继续拷贝

    ; 5. 此时 256 字节副本已安全保存在 WRAM 0xC000，后续可将其渲染为十六进制字模
    ;    输出到 Game Boy LCD 屏幕，或通过上一课学到的 Link Cable 串口发往 PC 校验
    call RenderHexDumpToScreen    ; (教学占位函数：将 0xC000-0xC0FF 渲染至 VRAM 显示)

.halt_forever:
    halt                          ; 转储完成后进入低功耗停机，保持屏幕展示结果
    jr   .halt_forever

.bootrom_hidden:
    ; 本轮未捕获故障（正常启动路径），在屏幕提示 "LOCKED" 等待下次复位重试
    call RenderLockedNotice
    jr   .halt_forever
```

> [!WARNING]
> **常见坑点与避坑指南：硬件故障注入实验的安全红线与工程现实**
> 1. **严防短路与烧毁风险**：物理短接主板元件具有真实电气风险！绝对不可随意用金属物体接触电池正负极、稳压器输出端或未查明原理图的未知电容/引脚，否则可能引发电源短路、芯片过热冒烟或永久静电击穿（ESD）。所有硬件实验必须**仅在自有且明确理解电路原理图的低压实验板（如自购复古机或专设安全教学开发板）**上进行，并做好限流保护。
> 2. **手工毛刺具有高度概率随机性**：像视频中那样用银牌或导线手工触发时钟故障，无法像专业 FPGA 脉冲注入设备（如 ChipWhisperer）那样精确到纳秒级延迟，往往需要多次复位尝试才能“撞中” `0x00FE` 那个仅有几个微秒的窗口；同时，大多数毛刺只会导致 CPU 直接死机白屏，而不会恰好命中目标指令。
> 3. **严格坚守安全合规与研究边界**：故障注入技术是硬件安全评估、芯片抗攻击测试（如汽车电子、智能卡、安全元件认证评测）的核心工具，必须仅用于**本人合法拥有或获得书面授权的测试目标**，严禁用于破解他人设备或绕过未授权商业版权保护。

---

## 四、本地 Python 仿真实验：故障注入机理与现代抗毛刺（Glitch-Resistant）防御设计

在大学计算机硬件安全课程中，理解攻击机理的最终目的，是为了设计出**连硬件故障注入都攻不破的蓝队防御体系**。下面我们通过一段零外部依赖、已在本地实测验证的 Python 3 教学仿真程序，把两面同时讲透：

1. **前半部分（复古硬件漏洞复现）**：精确模拟 DMG 地址译码器、单向锁存器 `0xFF50`、卡带 `NOP Sled + Dumper`，对比“正常启动”与“在 `PC=0x00FE` 触发时钟毛刺跳过写锁存”的截然不同结果；
2. **后半部分（蓝队现代抗毛刺加固）**：演示现代安全启动（Secure Boot）如何通过 **双轨冗余锁定（Double Lock）+ 回读验证 + 非平凡魔数控制流完整性（CFI State Check）** 抵御单点故障注入。

将以下代码保存为 `gb_bootrom_glitch_sim.py` 并运行 `python3 gb_bootrom_glitch_sim.py`：

```python
#!/usr/bin/env python3
"""
Game Boy 片上 Boot ROM (0x0000-0x00FF) 取消映射机理、时钟毛刺故障注入仿真
及现代安全启动抗故障注入（Glitch-Resistant Secure Boot）蓝队防御对照。
说明：仅基于 1989 年 DMG 公开内存映射原理构建本地纯软件教学仿真，不涉及任何真实受保护商业设备攻击载荷。
"""
from dataclasses import dataclass
from typing import List, Optional


# 教学用微型 DMG Boot ROM 字节片段（真实 DMG Boot ROM 首条为 31 FE FF = LD SP, $FFFE，
# 末尾 4 字节 0x00FC-0x00FF 真实指令为 3E 01 E0 50，即 LD A, $01; LDH ($50), A）
def build_demo_bootrom() -> bytearray:
    rom = bytearray(b"\x00" * 256)
    # 0x0000: LD SP, $FFFE (DMG Boot ROM 经典开场特征字节 0x31, 0xFE, 0xFF)
    rom[0x00:0x03] = bytes([0x31, 0xFE, 0xFF])
    # 0x0003-0x0012: 放入可见 ASCII 教学水印，便于肉眼验证是否真的读到了 Boot ROM
    watermark = b"DMG_BOOTROM_DEMO"
    rom[0x03:0x03 + len(watermark)] = watermark
    # 0x00FC: LD A, $01  (机器码 3E 01)
    rom[0xFC:0xFE] = bytes([0x3E, 0x01])
    # 0x00FE: LDH ($50), A (机器码 E0 50) -> 写入 0xFF50 永久解除片上 Boot ROM 映射
    rom[0xFE:0x100] = bytes([0xE0, 0x50])
    return rom


def build_dumper_cartridge() -> bytearray:
    """
    构建教学用自定义卡带 ROM (0x0000-0x01FF)：
    - 0x0000-0x00FF: 卡带自身向量区（Boot ROM 取消映射后才可见）
    - 0x0100-0x013F: 大片 NOP Sled (0x00)，扩大故障注入后的着陆窗口
    - 0x0140: 伪指令 0xDD 表示“执行转储例程：读取 0x0000-0x0012 并输出”
    """
    cart = bytearray(b"\x00" * 0x200)
    cart[0x00:0x13] = b"CART_ROM_HEADER_000"
    cart[0x140] = 0xDD  # 教学仿真器约定：触发 Boot ROM 读取转储
    return cart


@dataclass
class MiniGameBoyBus:
    bootrom: bytearray
    cartridge: bytearray
    bootrom_disabled: bool = False  # 硬件锁存器：对应 0xFF50，一旦置 True 直到复位前不可清零

    def read8(self, addr: int) -> int:
        addr &= 0xFFFF
        # 地址译码器核心逻辑：仅当 0x0000-0x00FF 且硬件锁存器为 False 时，选中片上 Boot ROM
        if addr < 0x0100 and not self.bootrom_disabled:
            return self.bootrom[addr]
        return self.cartridge[addr]

    def write_io(self, io_offset: int, value: int) -> None:
        if io_offset == 0x50 and value != 0:
            # 不可逆硬件锁存（Latch）：写入非零值后永久隐藏片上 Boot ROM
            self.bootrom_disabled = True


def run_dmglike_boot(glitch_at_pc: Optional[int] = None) -> None:
    bus = MiniGameBoyBus(build_demo_bootrom(), build_dumper_cartridge())
    pc = 0x00FC  # 直接从 Boot ROM 结尾前两步（Logo 校验已完成）开始单步推演
    reg_a = 0x00
    dumped: List[int] = []

    mode = "正常启动" if glitch_at_pc is None else f"在 PC=0x{glitch_at_pc:04X} 注入时钟毛刺（指令跳过）"
    print(f"=== 场景：{mode} ===")

    for _ in range(80):
        # 模拟时钟毛刺导致当前取指/写使能建立时间违例：CPU 将该指令当作 NOP 跳过！
        if glitch_at_pc is not None and pc == glitch_at_pc:
            skipped_op = bus.read8(pc)
            print(f"  [!] 时钟毛刺命中 PC=0x{pc:04X} (原操作码 0x{skipped_op:02X}) -> 指令被跳过，PC 前进 2 字节！")
            pc += 2
            continue

        opcode = bus.read8(pc)
        if opcode == 0x3E:      # LD A, d8
            reg_a = bus.read8(pc + 1)
            print(f"  PC=0x{pc:04X}: LD A, 0x{reg_a:02X}")
            pc += 2
        elif opcode == 0xE0:    # LDH (a8), A
            io_off = bus.read8(pc + 1)
            bus.write_io(io_off, reg_a)
            print(f"  PC=0x{pc:04X}: LDH ($FF{io_off:02X}), A  --> 硬件锁存 bootrom_disabled={bus.bootrom_disabled}")
            pc += 2
        elif opcode == 0x00:    # NOP (包括卡带 0x0100-0x013F 的 NOP Sled)
            pc += 1
        elif opcode == 0xDD:    # 教学转储例程入口 (0x0140)
            dumped = [bus.read8(i) for i in range(0x13)]
            hex_str = " ".join(f"{b:02X}" for b in dumped[:8])
            ascii_preview = "".join(chr(b) if 32 <= b < 127 else "." for b in dumped)
            print(f"  PC=0x{pc:04X}: [卡带 Dumper 执行] 读取 0x0000-0x0012:")
            print(f"    前 8 字节 HEX  : {hex_str}")
            print(f"    可读片段预览    : {ascii_preview}")
            print(f"    结论           : {'[成功泄露片上 Boot ROM!]' if dumped[0] == 0x31 else '[仅读到外部卡带数据，Boot ROM 已隐藏]'}")
            break
        else:
            break


def run_hardened_secure_boot(glitch_at_step: Optional[int] = None) -> None:
    """
    蓝队安全设计对照：展示现代安全启动如何防御单点故障注入。
    核心机制：
    1. 硬件故障传感器（Glitch Sensor）检测脉宽异常 -> 直接硬复位；
    2. 软件双轨冗余锁定 + 回读确认（Double Lock & Readback Verify）+ 状态机单调校验。
    """
    print(f"\n=== 蓝队加固场景：现代抗毛刺 Secure Boot (单点指令跳过目标步骤={glitch_at_step}) ===")
    bootrom_disabled = False
    cfi_state = 0xA5A5  # 控制流完整性魔数（避免使用 0x00/0x01 等易被全 0 翻转伪造的布尔值）

    steps = [
        ("LOCK_1", "首次写硬件关闭寄存器 0xFF50"),
        ("LOCK_2", "冗余二次写硬件关闭寄存器 0xFF50"),
        ("VERIFY", "硬件回读验证锁存器状态，若未关闭则触发安全熔断/死循环"),
        ("HANDOFF", "验证 CFI 状态无误后，才将控制权移交外部代码"),
    ]

    for idx, (tag, desc) in enumerate(steps, start=1):
        if glitch_at_step == idx:
            print(f"  [!] 故障注入尝试跳过步骤 {idx} ({tag})...")
            continue

        if tag in ("LOCK_1", "LOCK_2"):
            bootrom_disabled = True
            cfi_state ^= 0x5A0F if tag == "LOCK_1" else 0x0F5A
            print(f"  步骤 {idx} ({tag}): {desc} -> disabled={bootrom_disabled}, cfi=0x{cfi_state:04X}")
        elif tag == "VERIFY":
            if not bootrom_disabled:
                print(f"  步骤 {idx} ({tag}): [安全告警] 检测到锁存器未置位！触发硬件 Panic 停机，阻断泄露！")
                return
            print(f"  步骤 {idx} ({tag}): 回读确认 Boot ROM 已永久隐藏。")
        elif tag == "HANDOFF":
            # 期望 LOCK_1 与 LOCK_2 均完整执行，最终 cfi_state == 0xA5A5 ^ 0x5A0F ^ 0x0F5A == 0xF0F0
            if not bootrom_disabled or cfi_state != 0xF0F0:
                print(f"  步骤 {idx} ({tag}): [CFI 告警] 控制流校验失败 (cfi=0x{cfi_state:04X} != 0xF0F0)，拒绝移交控制权！")
                return
            print(f"  步骤 {idx} ({tag}): 安全移交外部固件执行（Boot ROM 不可访问）。")


if __name__ == "__main__":
    run_dmglike_boot(glitch_at_pc=None)
    print()
    run_dmglike_boot(glitch_at_pc=0x00FE)
    run_hardened_secure_boot(glitch_at_step=1)
    run_hardened_secure_boot(glitch_at_step=3)
```

### 实测运行输出

```text
=== 场景：正常启动 ===
  PC=0x00FC: LD A, 0x01
  PC=0x00FE: LDH ($FF50), A  --> 硬件锁存 bootrom_disabled=True
  PC=0x0140: [卡带 Dumper 执行] 读取 0x0000-0x0012:
    前 8 字节 HEX  : 43 41 52 54 5F 52 4F 4D
    可读片段预览    : CART_ROM_HEADER_000
    结论           : [仅读到外部卡带数据，Boot ROM 已隐藏]

=== 场景：在 PC=0x00FE 注入时钟毛刺（指令跳过） ===
  PC=0x00FC: LD A, 0x01
  [!] 时钟毛刺命中 PC=0x00FE (原操作码 0xE0) -> 指令被跳过，PC 前进 2 字节！
  PC=0x0140: [卡带 Dumper 执行] 读取 0x0000-0x0012:
    前 8 字节 HEX  : 31 FE FF 44 4D 47 5F 42
    可读片段预览    : 1..DMG_BOOTROM_DEMO
    结论           : [成功泄露片上 Boot ROM!]

=== 蓝队加固场景：现代抗毛刺 Secure Boot (单点指令跳过目标步骤=1) ===
  [!] 故障注入尝试跳过步骤 1 (LOCK_1)...
  步骤 2 (LOCK_2): 冗余二次写硬件关闭寄存器 0xFF50 -> disabled=True, cfi=0xAAFF
  步骤 3 (VERIFY): 回读确认 Boot ROM 已永久隐藏。
  步骤 4 (HANDOFF): [CFI 告警] 控制流校验失败 (cfi=0xAAFF != 0xF0F0)，拒绝移交控制权！

=== 蓝队加固场景：现代抗毛刺 Secure Boot (单点指令跳过目标步骤=3) ===
  步骤 1 (LOCK_1): 首次写硬件关闭寄存器 0xFF50 -> disabled=True, cfi=0xFFAA
  步骤 2 (LOCK_2): 冗余二次写硬件关闭寄存器 0xFF50 -> disabled=True, cfi=0xF0F0
  [!] 故障注入尝试跳过步骤 3 (VERIFY)...
  步骤 4 (HANDOFF): 安全移交外部固件执行（Boot ROM 不可访问）。
```

### 现代芯片如何从“物理硅片层”根治此类缺陷？

在更高安全等级的金融安全芯片（Secure Element）、TPM 2.0 模块和现代汽车/手机 SoC 中，工程师绝不会只依赖软件层的单条 `LDH ($50), A`，而是采取**四层纵深硬件防御**：
1. **硬件执行域硬绑定（Hardware Execution Gating）**：直接在地址总线译码器中规定——只要 `BOOT_DISABLE == 0`，外部存储器区域（如卡带 ROM `0x0100+`）压根不允许取指（硬件屏蔽外部总线取指路径，或由地址边界自动在硬件级触发 `BOOT_DISABLE` 锁存），让“未锁闭 Boot ROM 却跑起外部代码”从电路拓扑上变得不可能；
2. **时钟/电压毛刺传感器（Clock & Voltage Glitch Sensors）**：内置模拟高频比较器与欠压检测器（BOD），一旦检测到时钟频率突跳或供电轨瞬态跌落，微秒内切断电源并清空片上敏感 SRAM；
3. **双核锁步执行（Dual-Core Lockstep）**：关键安全核采用两颗物理 CPU 错开若干周期并行运行同一指令流，硬件比较器逐拍核对两者输出——任何局部毛刺都会导致两核结果不一致并立即触发安全熔断；
4. **随机延时与汉明距离魔数（Random Jitter & High Hamming Distance Constants）**：在关键校验前后插入真随机数（TRNG）驱动的抖动延时，破坏攻击者的确定性时序触发窗口，并用类似 `0xA5A5` / `0xF0F0` 这样汉明距离极大（需同时翻转 8 个以上比特）的编码取代脆弱的 `0` / `1` 布尔标志。

> [!TIP]
> **全课收官串联：从 1989 年 Game Boy 通往现代硬件与固件安全研究**
> 恭喜你完成了 **5.5.2 stacksmashing — Game Boy Hacking** 全部 8 课！回头俯瞰这 8 课的完整路径，你会发现一台 35 年前的 8 位掌机几乎浓缩了现代底层逆向工程的全部核心武器库：
> - **第 1 课**：启动防伪、校验和、TOCTOU 双读取缺陷与 FPGA 总线仿真；
> - **第 2–3 课**：二进制文件格式逆向（存档校验）、ROM 反汇编与指令级二进制修补（Patching）；
> - **第 4–6 课**：越界查表、未初始化内存与状态机污染（MissingNo / Mew / 道具复制——本质就是游戏世界里的内存破坏漏洞挖掘）；
> - **第 7 课**：同步串行外设协议逆向、MCU 硬件桥接、WebUSB 与云端语义代理；
> - **第 8 课**：片上信任根（Boot ROM）、侵入式开盖 vs 非侵入式故障注入，以及现代芯片的抗毛刺防御工程。
>
> 带着这套极度透明、毫无黑盒包袱的底层直觉，接下来无论你去分析 **Nintendo Game & Watch（ARM Cortex-M + 外部 SPI Flash 加密）**，还是审计现代 **IoT 路由器 / 汽车 ECU / 工业控制器固件**，都会有豁然开朗、触类旁通的畅快感！

---

## 课后动手小练习

### 练习 1：为什么卡带在 `0x0150–0x3EFF` 铺设大片 `NOP` 会大幅提高手工故障注入的成功率？
假设我们不铺设 `NOP Sled`，而只在 `0x0100` 放一条 `JP DumperMain`，其余区域留空（默认 Flash 擦除态全为 `0xFF`，在 Sharp LR35902 架构中 `0xFF` 对应指令 `RST $38`）。请分析两种布局在面对随机时钟毛刺时的本质差异。

<details><summary>点击查看参考答案与解析</summary>

1. **只依赖 `0x0100` 入口的局限**：
   - 如果只在 `0x0100` 放跳转指令，故障注入必须精准跳过 `0x00FE` 的 `LDH ($50), A`（仅有几微秒的极窄时间窗口），同时又不能让 `PC` 跑偏超过 `0x0100`。
   - 一旦时钟毛刺发生在更早的循环（如 Logo 校验或音频等待期间）导致 `PC` 异常跃迁到卡带空白区域，CPU 读到 `0xFF` 会反复执行 `RST $38`——不断把返回地址压栈并跳转回 `0x0038`（仍在 Boot ROM 内），最终很快导致栈溢出崩溃或重新触发正常退出流程。
2. **铺设 `NOP Sled (0x00)` 的放大效应**：
   - 在 `0x0150–0x3EFF` 填充上万个连续的 `0x00`（`NOP`）后，不仅精准跳过 `0x00FE` 可以经由 `0x0100` 进入 `DumperMain`，而且**只要任何一次故障把 PC 意外抛进了这 15 KiB 宽的卡带地址范围内**（同时 `0xFF50` 尚未被写入），CPU 就会安稳地滑过所有 `NOP` 并最终执行 `DumperMain`，从而把成功窗口放大了数个数量级！

</details>

### 练习 2：为什么硬件防御不能仅仅在软件里把 `LDH ($50), A` 连续写两遍？
假设工程师试图在原版 DMG Boot ROM 里简单加上一条重复写指令：
```assembly
0x00FC: LD  A, $01
0x00FE: LDH ($50), A
0x0100: LDH ($50), A   ; 假设 Boot ROM 扩充 2 字节，再写一次
```
请从攻击者（红队故障评估）视角思考：面对这种单纯的“双写锁存”，哪两种攻击方式仍然可能绕过它？应当如何补足？

<details><summary>点击查看参考答案与解析</summary>

单纯在相邻指令处连续写两次 `0xFF50` 依然存在两个明显弱点：
1. **双脉冲毛刺或宽时钟干扰**：如果攻击者注入一个稍宽的脉冲（或连续两次精准定时的毛刺），可能一次性影响相邻两条紧密排列的 `LDH ($50), A` 指令；更简单地，攻击者只需直接毛刺掉前面那条 **`LD A, $01`**（让 `A` 保持为 `0x00`），那么后面哪怕连写十遍 `LDH ($50), A`，写入的都是 `0x00`，锁存器依然不会被置位！
2. **早期 PC 越界跃迁**：如果在执行到 `0x00FC` 之前，毛刺就直接导致 `PC` 提前跳进了卡带的 `NOP Sled`，后面的两条锁定指令压根没机会被执行。

**真正牢固的硬件级防御方案**：
- 如第四节所述，最根本的解法是 **硬件地址边界自动锁存 / 硬件执行域隔离**：在硅片地址译码电路中直接用逻辑门实现“一旦取指地址 `PC >= 0x0100`，硬件立刻无条件锁死片上 Boot ROM，且在 `BOOT_DISABLE == 0` 期间物理禁止从外部总线取指”。这样一来，即便软件指令全被跳过或 PC 跑飞，物理电路依然彻底封死泄露路径。

</details>

### 练习 3：修改第四节 Python 仿真脚本，测试“故障跳过 `LD A, 0x01`”的连锁效应
在第四节的 `gb_bootrom_glitch_sim.py` 中，如果把调用参数从 `run_dmglike_boot(glitch_at_pc=0x00FE)` 改为 `run_dmglike_boot(glitch_at_pc=0x00FC)`（即不去跳过 `LDH ($50), A`，而是跳过它前面一条 `LD A, $01`），结果会发生什么？为什么？

<details><summary>点击查看参考答案与解析</summary>

结果同样会**成功泄露片上 Boot ROM**！原因如下：
- 跳过 `0x00FC` 的 `LD A, $01` 后，累加器 `reg_a` 保持初始值 `0x00`；
- 紧接着 CPU 正常执行 `0x00FE` 的 `LDH ($FF50), A`，但此时向 `0xFF50` 写入的值是 `0x00` 而非非零值 `0x01`；
- 在 `MiniGameBoyBus.write_io()`（以及真实 DMG 硬件）中，只有写入**非零值**（或特定位为 1）才会置位 `bootrom_disabled` 锁存器，因此写入 `0x00` 不会解除 Boot ROM 映射！
- 随后 PC 依然滑入 `0x0100` 的卡带 `NOP Sled` 并抵达 `0x0140` 的转储例程，读出完整的 `31 FE FF ... DMG_BOOTROM_DEMO`。

**防御启示**：这正是为什么硬件安全规范强调——安全锁存触发寄存器不应依赖通用寄存器中的易变值，更不应让全零默认值构成“未锁定”绕过条件；在真实抗故障设计中，安全关键状态切换应配合**硬件自检回读 + 控制流完整性校验（CFI）**。

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[将 1989 年 Game Boy 俄罗斯方块接入互联网：串行联机协议逆向与 Web…](./07-online-multiplayer-on-the-game-boy.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一站：[推荐下一站](../03-stacksmashing-gamewatch/01-hacking-the-nintendo-game-and-watch.md)

> [!TIP]
> **🧭 Game Boy 架构实战完成！**
>
> - **推荐下一站**：[进入 **5.5.3 Game & Watch 芯片与固件提取实战（5 课）**](../03-stacksmashing-gamewatch/01-hacking-the-nintendo-game-and-watch.md)

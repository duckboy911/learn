# GBA 如何识别自己正在运行 Game Boy 游戏：双架构向下兼容逆向剖析（How the Game Boy Advance knew it was running a Game Boy Game | MVG）

> 📍 **当前位置**：[首页](../../../README.md) › [🧭 通关向导](../../../LEARNING-PATH.md) › [阶段 5](../../README.md) › [方向目录](../README.md) › [5.5.1 嵌入式与 IoT 固件逆向（6 集）](./README.md) › 第 5 / 6 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [阶段 5：细分方向进阶（6 大方向全深度展开）](../../README.md) |
> | **所属课程** | [5.5.1 stacksmashing — Embedded & IoT Hacking（已去重）](./README.md)（第 5 / 6 课） |
> | **原视频 / 课程直达** | [YouTube: How the Game Boy Advance knew it was running a Game Boy Game \| MVG](https://www.youtube.com/watch?v=_Qqg4VCZ0k8&list=PLniOzp3l9V80YBUmIEOG4HYxEbkixOB7T&index=6) |
> | **时长 / 章节范围** | 12:27（Modern Vintage Gamer 特邀联动专题，致谢 stacksmashing） |
> | **前置知识** | 嵌入式系统硬件基础、8 位/32 位 CPU 架构常识、十六进制与位运算基础、Python 基础语法 |
> | **资料溯源与严谨度标注** | 基于本集原视频元数据与对应核心逆向技术原理编写，原样本逐帧细节与偏移请对照原视频；文中硬件寄存器与启动规范依据公开的 Game Boy / GBA 技术文档（Pan Docs / GBATEK）整理，教学 Python 与 SM83 字节码验证脚本均已在本地 Python 3 环境下实测通过 |

## 本节学习目标

学完本课后，你将能够：

1. 解释为什么 Game Boy Advance（GBA）无法通过纯软件模拟实现初代 Game Boy（DMG）与 Game Boy Color（GBC）向下兼容，以及任天堂如何通过 **双架构 SoC 集成** 解决该工程难题。
2. 清晰描绘从卡带插入到处理器移交控制权的完整硬件触发链：包括 **卡槽机械检测开关**、**3.3V / 5V 供电电压切换** 与 **单向硬件模式锁存机制**。
3. 掌握 GBC 游戏在启动阶段识别自己正运行于 GBA 硬件上的核心软件技巧——通过读取 Boot ROM 留下的 **CPU 寄存器初始签名（`A = 0x11` 且 `B` 寄存器第 0 位为 `1`）** 实现“GBA 增强模式”。
4. 编写可复现的 Python 静态分析与 SM83 字节码验证脚本，定位 GBC ROM 中的硬件检测特征指令（`cp 0x11` 与 `bit 0, b`）并理解 GBA 屏幕调色板伽马提亮原理。

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **Backward Compatibility** | 向下兼容 | 新一代硬件能够原生或模拟运行上一代软硬件生态的能力，常需在电路与固件层做深度协同设计 |
| **ARM7TDMI** | 32 位 ARM 处理器核 | GBA 主控芯片的核心处理器，16.78 MHz，支持 ARM（32 位）与 Thumb（16 位）指令集 |
| **Sharp LR35902 / SM83** | 8 位 Game Boy 处理器核 | 初代 GB / GBC 使用的 8 位混合架构（类 Z80/8080）CPU，被任天堂以硅片级方式直接集成进 GBA SoC |
| **SoC (System on a Chip)** | 片上系统 | 将双 CPU 核、PPU 图形管线、音频与内存控制器整合在同一颗封装芯片（`CPU AGB`）内的高度集成方案 |
| **Cartridge Detection Switch** | 卡槽物理检测开关 | GBA 卡槽内部的微型机械开关，通过识别卡带外壳边角是否有缺口来物理区分 GB/GBC 与 GBA 卡带 |
| **Voltage Rail Switching** | 供电轨电压切换 | 根据检测开关状态自动切换卡槽供电：GBA 卡带使用 3.3V，而老式 GB/GBC 卡带必须提供 5V 电压 |
| **Boot ROM** | 引导只读存储器 | 固化在主机硅片内部的上电初始化固件，负责校徽校验、硬件初始化并在跳转至游戏前写入特定寄存器状态 |
| **Hardware Mode Latch** | 硬件模式锁存器 | 一旦 GBA 切入 CGB 兼容模式便锁死 ARM7TDMI 访问的硬件状态机构，防止运行期间非法切换架构 |
| **GBA Enhanced Mode** | GBA 增强模式 | 部分 GBC 游戏检测到自己运行在 GBA 上后自动开启的特性（如提亮调色板、隐藏商店或额外关卡） |
| **RGB555 Palette** | 15 位真彩色调色板 | GBC 与 GBA 共用的色彩编码格式，红、绿、蓝各占 5 bit（取值 `0–31`），每像素色块占 2 字节 |

---

## 一、跨越架构代沟：GBA 双核向下兼容的硬件根基

在游戏主机硬件逆向史中，Game Boy Advance（2001 年）对初代 Game Boy（DMG，1989 年）和 Game Boy Color（GBC，1998 年）的向下兼容堪称嵌入式协同设计的经典教科书。两代主机在指令集、总线位宽与电气特性上几乎完全割裂：

| 对比维度 | Game Boy / Game Boy Color (DMG / CGB) | Game Boy Advance (AGB) |
| :--- | :--- | :--- |
| **处理器架构** | 8 位 Sharp LR35902（SM83 内核） | 32 位 ARM7TDMI（RISC 架构） |
| **主频** | 4.19 MHz（CGB 双倍速为 8.38 MHz） | 16.78 MHz |
| **卡槽总线特征** | 16 位地址总线 + 8 位数据总线（非复用） | 24 位地址与 16 位数据复用总线 |
| **卡带逻辑电平** | **5.0V**（传统 TTL/CMOS 工艺） | **3.3V**（低压低功耗工艺） |
| **屏幕分辨率** | `160 × 144` 像素 | `240 × 160` 像素（兼容模式居中显示） |

在 2001 年的移动算力条件下，仅靠一颗 16.78 MHz 的 ARM7TDMI 用纯软件去周期精确地模拟 8.38 MHz 的 GBC CPU、像素渲染管线（PPU）以及 4 通道音频硬件几乎是不可能完成的任务。任天堂因此采取了最稳妥也最硬核的硬件方案——**硅片级双核共存**：在 GBA 的定制主控芯片（`CPU AGB`）内部，直接并排集成了 **ARM7TDMI** 与 **Sharp LR35902（SM83）** 两套处理器内核及对应的图形/音频兼容电路。

然而，把两套硬件放进同一颗芯片只是第一步，更关键的问题在于：**GBA 通电那一刻，如何在没有任何软件先执行之前，就安全地判断插入卡槽的究竟是 3.3V 的 GBA 卡带，还是 5V 的 GB/GBC 卡带？**

---

## 二、物理与固件协同：卡槽机械开关、供电切换与模式锁存

任天堂没有采用高风险的“先上电试探总线通信”方案（如果误给 3.3V 芯片施加 5V 电压，极易瞬间击穿卡带引脚），而是把检测机制下沉到了**最原始却最可靠的物理外壳结构**上。

### 1. 卡带外壳缺口与微型检测开关

观察实体卡带背面底部的左右两角，可以立刻发现任天堂埋下的机械密码：

```text
  [ GB / GBC 卡带底部外壳 ]                 [ GBA 卡带底部外壳 ]
  ┌────────────────────────┐               ┌────────────────────────┐
  │                        │               │                        │
  │    实心平直底角（无缺口）  │               │   两侧有内凹避让缺口      │
  └────────────────────────┘               └──┐                  ┌──┘
  ▲                        ▲                  └──────────────────┘
  │ 物理压下卡槽内部机械开关   │               ▲ 缺口恰好避开开关（开关弹起）
  ▼                        ▼               ▼
  触发状态：闭合 -> 5.0V / SM83 模式         触发状态：断开 -> 3.3V / ARM7TDMI 模式
```

当玩家插入不同卡带时，硬件层按如下确定性流程完成架构切换：

```mermaid
flowchart TD
    A["插入卡带并开启 GBA 电源"] --> B["卡槽物理机械开关状态采样"]
    B -->|"开关被实心边角压下（GB/GBC）"| C["电源管理电路切换至 5.0V 供电"]
    B -->|"开关落入缺口未触发（GBA）"| D["电源管理电路维持 3.3V 供电"]
    C --> E["硬件锁存器激活 CGB 兼容模式"]
    E --> F["移交总线控制权给 SM83 8 位内核"]
    F --> G["执行内置 AGB-CGB Boot ROM"]
    G --> H["校验 Logo 与头部校验和后设置寄存器 A=0x11 B=0x01"]
    H --> I["跳转至卡带入口 0x0100 运行 GBC 游戏"]
    D --> J["ARM7TDMI 执行 16KB GBA BIOS"]
    J --> K["校验头部并启动原生 32 位 GBA 游戏"]
```

### 2. 硬件锁存与“单行道”安全边界

在硬件与固件交互层面，这个切换过程具备极强的**单向锁定（One-Way Latch）**特征：

1. **上电接管（电源硬件层与 BIOS 协同）**：插入卡带且通电瞬间，卡槽机械开关首先在纯硬件电源层确定卡槽供电轨（5.0V 或 3.3V），同时将该开关状态输出至 CPU 引脚（反映在硬件显示控制寄存器 `DISPCNT` 中只读的 CGB 模式标志位）；GBA 的 ARM7TDMI BIOS 在开机极早期读取该标志确认为 GB/GBC 卡带后，随即触发硬件模式锁存，交出主总线控制权并唤醒内置的 SM83 内核。
2. **不可逆切换**：切入 CGB 兼容模式后，ARM7TDMI 会被硬件级休眠/隔离。即便在运行过程中通过物理改造松开卡槽机械开关，或者尝试在 SM83 代码中操作 I/O 端口，也无法直接跳回 32 位 ARM7TDMI 模式——必须彻底断电重启才能重置状态锁存器。
3. **屏幕与按键桥接**：在兼容模式下，GBA 的 `L` 与 `R` 肩键仍由底层硬件桥接电路监控，玩家可随时在 `160 × 144` 原比例居中显示与横向拉伸全屏显示之间切换，而这一切对正在运行的 GBC 游戏软件完全透明。

> [!TIP]
> **逆向视角衔接（嵌入式硬件边界分析）**：在分析任何支持多模式或向后兼容的嵌入式设备（如游戏机、路由器双引导分区、工业 PLC 模块）时，不要只盯着软件固件代码。物理 GPIO 拨码、上拉/下拉检测电阻、机械微动开关以及电源轨控制电路，往往决定了系统上电前 1 毫秒内最终加载哪一份 Boot ROM 与哪一套指令集。

---

## 三、软件层的反探测秘技：GBC 游戏如何知道自己在 GBA 上运行？

理清了“GBA 如何识别 GB/GBC 卡带”之后，原视频进一步揭示了一个令许多玩家与逆向学习者拍案叫绝的反向问题：**既然 GBC 游戏运行在 GBA 的纯兼容 SM83 内核中，为什么《塞尔达传说：不可思议的果实》《桑塔（Shantae）》等游戏能精准识别出自己插在了一台 GBA 上，并解锁专属的“GBA 增强内容”与明亮配色？**

### 1. Boot ROM 留下的“上电寄存器暗号”

Game Boy 系列主机并没有给软件提供专门的“查询当前硬件型号”的外设寄存器，也没有在 GBC 卡带头部（`0x0100–0x014F`）预留 GBA 专属标志位（字节 `0x0143` 的 CGB 标志位仅区分 `0x80` 兼容增强与 `0xC0` 仅限 GBC）。

任天堂工程师采用了一个极其优雅、零额外硬件成本的方案——**利用 Boot ROM 跳转到卡带入口 `0x0100` 瞬间的 CPU 寄存器初始值作为硬件指纹**：

| 运行主机环境 | 跳转 `0x0100` 时的 `A` 寄存器 | 跳转 `0x0100` 时的 `B` 寄存器 | 软件判定逻辑 |
| :--- | :---: | :---: | :--- |
| **初代 Game Boy (DMG)** | `0x01` | `0x00` | `A != 0x11` -> 按黑白 DMG 模式初始化 |
| **Game Boy Color (CGB)** | `0x11` | `0x00`（Bit 0 = `0`） | `A == 0x11` 且 `(B & 1) == 0` -> 标准 GBC 模式 |
| **GBA 兼容模式 (AGB-CGB)** | `0x11` | `0x01`（Bit 0 = `1`） | `A == 0x11` 且 `(B & 1) == 1` -> **启用 GBA 增强模式** |

> **关键细节**：由于游戏启动后只要执行几条普通指令就可能覆盖 `A` 和 `B` 寄存器，所有支持硬件识别的 GBC 游戏都必须在入口 `0x0100` 跳转后的**最开头几条指令内**立即检查 `A` 与 `B`，并将判定结果保存到内部工作内存（WRAM）的某个全局标志字节中，供后续渲染和关卡逻辑随时读取。

### 2. 为什么要专门做“GBA 增强模式”？

最核心的工程动因其实是为了弥补**初代 GBA（AGB-001）无背光反射式 TFT 屏幕的显色缺陷**。初代 GBA 屏幕在室内光线下比 GBC 更暗、伽马响应偏沉，如果直接按 GBC 原始 RGB555 调色板输出，许多暗部场景几乎糊成一团。因此，开发者在检测到 `B` 寄存器第 0 位为 `1` 后，通常会做两件事：

1. **切换提亮调色板**：加载一套经过伽马提亮补偿的 RGB555 色彩表，使画面在 GBA 反射屏上保持清晰通透。
2. **解锁营销彩蛋内容**：如在《塞尔达传说：不可思议的果实》中开放位于主城角落的 **Advance Shop（GBA 专属商店）**，或在《Shantae》中解锁额外变换形态与更丰富的帧动画配色。

> [!WARNING]
> **常见坑点与避坑指南**：
> 1. **切勿直接改写寄存器而忽略硬件差异**：在模拟器或烧录卡调试中，如果仅把初始 `B` 寄存器强行改为 `0x01` 来触发“GBA 增强模式”，游戏会加载高亮度调色板，但并不会真正解锁 ARM7TDMI 算力或高分辨率——因为此时系统仍然完全运行在 8 位 SM83 架构与 `160 × 144` 渲染管线之内。
> 2. **切勿物理短接真机检测开关测试电压**：绝对不要尝试在插着 3.3V GBA 卡带的情况下人为压下卡槽微动开关，否则 5V 供电会直接加载到 3.3V 卡带芯片引脚上，造成不可逆的硬件烧毁！

---

## 四、动手复现：构造教学 GBC ROM 并逆向提取 GBA 检测特征

在真实逆向工程中，当我们拿到一份 GBC ROM 镜像，如何在 Ghidra、SameBoy/BGB 调试器或自写脚本中快速判断“这款游戏是否包含 GBA 增强隐藏分支”？答案就是**静态追踪 `0x0100` 入口并搜索 `cp 0x11`（`FE 11`）紧邻 `bit 0, b`（`CB 40`）的经典指令模式**。

下面我们编写一个完全自包含的本地教学 Python 脚本 `gba_compat_lab.py`，它完成三件事：
1. 按官方硬件规范构造一份最小化 512 字节 GBC ROM（含有效 `0x0143` CGB 标志、`0x014D` 头部校验和，以及真实可执行的 SM83 检测机器码）；
2. 通过静态扫描器识别 ROM 头部与 `cp 0x11` / `bit 0, b` 字节特征；
3. 内置一个极简 SM83 字节码执行器直接运行该机器码，验证三种主机启动寄存器下的真实跳转结果，并演示 RGB555 调色板的伽马提亮计算。

```python
#!/usr/bin/env python3
"""
教学演示：Game Boy Color ROM 头部构造、校验和计算、
SM83 GBA 硬件检测字节码静态识别，以及 RGB555 屏幕伽马提亮模拟
"""
import struct


def calc_header_checksum(rom: bytes) -> int:
    """按 Game Boy 官方硬件规范计算 0x0134-0x014C 的头部校验和"""
    checksum = 0
    for addr in range(0x0134, 0x014D):
        # 硬件规范公式：逐字节累减 rom[addr] 与 1，并截断至 8 位无符号整数
        checksum = (checksum - rom[addr] - 1) & 0xFF
    return checksum


def build_demo_gbc_rom() -> bytearray:
    """构造一个最小化教学用 GBC ROM 镜像（512 字节）"""
    rom = bytearray(0x200)

    # 1. 入口点 0x0100: nop (0x00); jp 0x0150 (0xC3 0x50 0x01, 小端序)
    rom[0x0100:0x0104] = bytes([0x00, 0xC3, 0x50, 0x01])

    # 2. 写入游戏标题（0x0134-0x0142）与 CGB 兼容标志位（0x0143）
    title = b"GBA_DETECT_DEMO"
    rom[0x0134:0x0134 + len(title)] = title
    rom[0x0143] = 0x80  # 0x80 表示支持 GBC 增强模式并兼容初代 GB

    # 3. 计算并写入头部校验和至 0x014D（Boot ROM 启动前必须验证通过）
    rom[0x014D] = calc_header_checksum(rom)

    # 4. 在 0x0150 写入经典的 GBC/GBA 硬件检测 SM83 机器码片段
    #   0x0150: FE 11  -> cp 0x11      ; 比较 A 与 0x11（区分 DMG 与 CGB/GBA）
    #   0x0152: 20 0C  -> jr nz, +12   ; 非 0x11 跳转至 0x0160（DMG 分支）
    #   0x0154: CB 40  -> bit 0, b     ; 测试 B 寄存器第 0 位（GBA 独有标识）
    #   0x0156: 20 04  -> jr nz, +4    ; 第 0 位为 1 跳转至 0x015C（GBA 增强分支）
    #   0x0158: 3E 01  -> ld a, 0x01   ; 写入模式码 1 = 原生 GBC
    #   0x015A: 18 06  -> jr +6        ; 跳转至 0x0162 结束
    #   0x015C: 3E 02  -> ld a, 0x02   ; 写入模式码 2 = GBA 增强模式
    #   0x015E: 18 02  -> jr +2        ; 跳转至 0x0162 结束
    #   0x0160: 3E 00  -> ld a, 0x00   ; 写入模式码 0 = 初代 DMG
    #   0x0162: 76     -> halt         ; 教学演示停机
    stub = bytes([
        0xFE, 0x11,
        0x20, 0x0C,
        0xCB, 0x40,
        0x20, 0x04,
        0x3E, 0x01,
        0x18, 0x06,
        0x3E, 0x02,
        0x18, 0x02,
        0x3E, 0x00,
        0x76,
    ])
    rom[0x0150:0x0150 + len(stub)] = stub
    return rom


def run_mini_sm83(rom: bytes, init_a: int, init_b: int) -> int:
    """极简 SM83 指令执行器：直接执行字节码以验证跳转偏移正确性"""
    pc, reg_a, reg_b, z_flag = 0x0100, init_a, init_b, False
    for _ in range(32):
        op = rom[pc]
        if op == 0x00:  # nop
            pc += 1
        elif op == 0xC3:  # jp nn（16 位小端绝对跳转）
            pc = struct.unpack_from("<H", rom, pc + 1)[0]
        elif op == 0xFE:  # cp n（若 A == n 则置 Z 标志位为 True）
            z_flag = (reg_a == rom[pc + 1])
            pc += 2
        elif op == 0xCB and rom[pc + 1] == 0x40:  # bit 0, b（若第 0 位为 0 则置 Z=True）
            z_flag = ((reg_b & 0x01) == 0)
            pc += 2
        elif op == 0x20:  # jr nz, e8（Z 为 False 时按有符号 8 位偏移相对跳转）
            offset = struct.unpack_from("<b", rom, pc + 1)[0]
            pc = (pc + 2 + offset) if not z_flag else (pc + 2)
        elif op == 0x18:  # jr e8（无条件相对跳转）
            offset = struct.unpack_from("<b", rom, pc + 1)[0]
            pc = pc + 2 + offset
        elif op == 0x3E:  # ld a, n（加载立即数到 A）
            reg_a = rom[pc + 1]
            pc += 2
        elif op == 0x76:  # halt（返回最终模式码）
            return reg_a
        else:
            raise ValueError(f"未实现的教学指令: 0x{op:02X} @ 0x{pc:04X}")
    raise RuntimeError("超过最大指令步数")


def scan_gba_detection_signature(rom: bytes) -> None:
    """静态分析 ROM：解析头部元数据并检索 GBA 寄存器检测特征序列"""
    title = rom[0x0134:0x0143].rstrip(b"\x00").decode("ascii", errors="replace")
    cgb_flag = rom[0x0143]
    stored_chk = rom[0x014D]
    actual_chk = calc_header_checksum(rom)
    entry_opcode, entry_target = struct.unpack_from("<BH", rom, 0x0101)

    print(f"[ROM 头部解析] 标题: {title}")
    print(f"[ROM 头部解析] CGB 标志位 (0x0143): 0x{cgb_flag:02X} "
          f"({'CGB 兼容增强' if cgb_flag == 0x80 else '其他'})")
    print(f"[ROM 头部解析] 头部校验和 (0x014D): 存储值=0x{stored_chk:02X}, "
          f"计算值=0x{actual_chk:02X} ({'通过' if stored_chk == actual_chk else '失败'})")
    if entry_opcode == 0xC3:
        print(f"[入口点分析]   0x0101 处发现无条件跳转: jp 0x{entry_target:04X}")

    # 检索核心指令特征：cp 0x11 (FE 11) 后紧邻 bit 0, b (CB 40)
    idx_cp = rom.find(b"\xFE\x11", 0x0100)
    idx_bit = rom.find(b"\xCB\x40", idx_cp if idx_cp != -1 else 0x0100)
    if idx_cp != -1 and idx_bit != -1 and (idx_bit - idx_cp) <= 16:
        print(f"[特征命中]     0x{idx_cp:04X}: cp 0x11  (检测 CGB/GBA 家族)")
        print(f"[特征命中]     0x{idx_bit:04X}: bit 0, b (精准区分 GBA 与原生 GBC)")


def gba_gamma_brighten(r5: int, g5: int, b5: int, gamma: float = 0.65) -> tuple:
    """演示 GBA 增强游戏对 15-bit RGB555 调色板的伽马提亮补偿（0..31）"""
    def lift(ch: int) -> int:
        # 归一化后执行幂次提亮（gamma < 1 抬高暗部灰度），补偿无背光屏幕偏暗
        return min(31, round(((ch / 31.0) ** gamma) * 31))
    return lift(r5), lift(g5), lift(b5)


if __name__ == "__main__":
    demo_rom = build_demo_gbc_rom()
    scan_gba_detection_signature(demo_rom)

    mode_names = {0: "DMG 原生黑白模式", 1: "GBC 标准彩色模式", 2: "GBA 增强模式"}
    print("\n--- 直接执行 SM83 字节码验证三种硬件判定分支 ---")
    for name, a_val, b_val in [
        ("Game Boy", 0x01, 0x00),
        ("GB Color", 0x11, 0x00),
        ("GB Advance", 0x11, 0x01),
    ]:
        code = run_mini_sm83(demo_rom, a_val, b_val)
        print(f"{name:<12} | 初始 A=0x{a_val:02X}, B=0x{b_val:02X} -> 返回模式 {code}: {mode_names[code]}")

    orig = (8, 12, 16)
    boosted = gba_gamma_brighten(*orig)
    print(f"\n[调色板补偿示例] GBC 原始 RGB555={orig} -> GBA 提亮后 RGB555={boosted}")
```

运行 `python3 gba_compat_lab.py` 后的本地实测输出如下：

```text
[ROM 头部解析] 标题: GBA_DETECT_DEMO
[ROM 头部解析] CGB 标志位 (0x0143): 0x80 (CGB 兼容增强)
[ROM 头部解析] 头部校验和 (0x014D): 存储值=0x01, 计算值=0x01 (通过)
[入口点分析]   0x0101 处发现无条件跳转: jp 0x0150
[特征命中]     0x0150: cp 0x11  (检测 CGB/GBA 家族)
[特征命中]     0x0154: bit 0, b (精准区分 GBA 与原生 GBC)

--- 直接执行 SM83 字节码验证三种硬件判定分支 ---
Game Boy     | 初始 A=0x01, B=0x00 -> 返回模式 0: DMG 原生黑白模式
GB Color     | 初始 A=0x11, B=0x00 -> 返回模式 1: GBC 标准彩色模式
GB Advance   | 初始 A=0x11, B=0x01 -> 返回模式 2: GBA 增强模式

[调色板补偿示例] GBC 原始 RGB555=(8, 12, 16) -> GBA 提亮后 RGB555=(13, 17, 20)
```

> [!TIP]
> **逆向视角衔接（快速定位隐藏特性分支）**：在分析任意掌机或嵌入式 ROM 时，“启动入口处保存的硬件环境指纹字节”是最有价值的交叉引用（Cross-Reference）锚点之一。只要在 Ghidra 或 BGB 调试器中对保存该 GBA 标志位的 WRAM 地址设置**内存读断点（Read Watchpoint）**，即可瞬间顺藤摸瓜找到全部隐藏商店、专属调色板表与条件分支代码。

---

## 课后动手小练习

### 练习 1：硬件层与软件层识别的职责划分
请对比说明“GBA 识别 GB/GBC 卡带”与“GBC 游戏识别 GBA 主机”分别发生在哪一个抽象层、依赖什么信号，以及为什么两者都不能用对方的机制替代？

<details><summary>点击查看参考答案与解析</summary>

1. **GBA 识别 GB/GBC 卡带（物理层 + 电源/硬件锁存层）**：依赖卡带外壳边角对卡槽微型机械开关的物理按压。必须在任何卡带电路通电前确定供电电压（3.3V vs 5.0V）并选定主控 CPU 内核（ARM7TDMI vs SM83），因此无法用软件读取协议替代——若先错加 5V 电压就会损坏 3.3V 卡带。
2. **GBC 游戏识别 GBA 主机（固件层 + CPU 寄存器状态层）**：发生在主机已进入 CGB 兼容模式、Boot ROM 跳转至 `0x0100` 之后，依赖 `A = 0x11` 且 `B` 寄存器第 0 位为 `1` 的初始寄存器约定。软件无法直接感知卡槽机械开关本身，只能通过 Boot ROM 留下的软件可见状态完成分支切换。

</details>

### 练习 2：为什么 `bit 0, b` 必须在入口早期执行？
如果一款 GBC 游戏先调用了清零全部内存的初始化循环（使用 `ld b, 0xFF` 作为循环计数器），再去检测 `B` 寄存器第 0 位，会发生什么严重错误？逆向工程师在阅读入口汇编时应关注哪种常见写法？

<details><summary>点击查看参考答案与解析</summary>

1. **寄存器覆盖后果**：一旦初始化循环修改了 `B` 寄存器（例如 `ld b, 0xFF` 后循环递减至 `0x00`），Boot ROM 留下的硬件指纹 `B = 0x01` 就会被彻底破坏，导致在 GBA 上误判为原生 GBC（或随机误判）。
2. **标准逆向识别模式**：正规 GBC 游戏通常会在 `0x0100 -> jp start` 后的前 10 条指令内，立即将 `A` 与 `B` 的值保存到 WRAM 变量或压栈保护（如 `push af` / `push bc`），或者先执行 `cp 0x11` + `bit 0, b` 将布尔结果写入固定的 WRAM 标志字节（例如 `ld (0xC000), a`），之后才执行清屏与内存清零。

</details>

### 练习 3：扩展检测脚本识别替代指令
除了 `bit 0, b`（机器码 `CB 40`）之外，SM83 汇编开发者还可能用 `ld a, b`（`78`）配合 `and 0x01`（`E6 01`）或 `rrca`（`0F`）来检测 `B` 的第 0 位。请思考如何改进上文 `scan_gba_detection_signature` 函数以减少漏报？

<details><summary>点击查看参考答案与解析</summary>

仅靠固定字节串 `b"\xCB\x40"` 匹配容易因编译器或手写汇编习惯不同而漏报。更健壮的静态分析做法是：
1. 先解析 `0x0100` 处的入口跳转目标地址（例如 `0x0150`），限定分析窗口为入口起前 64–128 字节；
2. 同时匹配多种等价位测试模式：
   - `CB 40`（`bit 0, b`）
   - `78 E6 01`（`ld a, b; and 0x01`）
   - `78 0F`（`ld a, b; rrca`，将 bit 0 移入进位标志位 `C`）
   - `CB 18`（`rr b`）、`CB 08`（`rrc b`）或 `CB 38`（`srl b`，直接右移将 `B` 寄存器第 0 位移入进位标志位 `C`）
3. 更进一步可借助小型符号模拟或数据流跟踪，直接观察入口基本块内哪些条件跳转指令的数据依赖回溯到了初始寄存器 `A` 与 `B`。

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[硬件故障注入原理与防御：剖析 Apple AirTag 固件安全研究](./04-how-the-apple-airtags-were-hacked.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[TPM 总线信任边界与 BitLocker 磁盘加密防御原理](./06-breaking-bitlocker-bypassing-the-windows-disk-encryption.md)

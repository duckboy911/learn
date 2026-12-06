# 将 1989 年 Game Boy 俄罗斯方块接入互联网：串行联机协议逆向与 WebUSB 架构实战（Online Multiplayer on the Game Boy）

> 📍 **当前位置**：[首页](../../../README.md) › [🧭 通关向导](../../../LEARNING-PATH.md) › [阶段 5](../../README.md) › [方向目录](../README.md) › [5.5.2 Game Boy 底层 ROM 与硬件机制（8 集）](./README.md) › 第 7 / 8 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [阶段 5：细分方向进阶（6 大方向全深度展开）](../../README.md) |
> | **所属课程** | [5.5.2 stacksmashing — Game Boy Hacking](./README.md)（第 7 / 8 课） |
> | **原视频直达** | [Online Multiplayer on the Game Boy](https://www.youtube.com/watch?v=KtHu693wE9o&list=PLniOzp3l9V82onKsktyyKlIenAAUj45Mk&index=7)（作者：stacksmashing） |
> | **时长 / 章节范围** | 8:12（`00:00` Intro / `01:13` Link Cable 协议 / `01:57` 系统架构 / `02:39` 硬件搭建 / `03:59` WebUSB / `04:42` 前端 / `05:27` 服务端 / `06:20` 与 LiveOverflow 对战 / `07:19` 3 人混战） |
> | **前置知识** | 阶段 1–4 基础（熟悉二进制位运算、寄存器内存映射、基础 C/JS/Python 语法与 WebSocket 概念） |
> | **资料溯源与严谨度标注** | 基于本集原视频元数据与对应核心逆向技术原理编写，原样本逐帧细节与偏移请对照原视频；Game Boy 串行寄存器规范参照 Pan Docs（GBDev Wiki）公开文档，参考仓库为作者开源的 `gb-link-firmware`、`gb-tetris-web` 与 `gb-tetris-server`，文内仿真代码已在本地实测验证 |

---

## 本节学习目标

学完本课，你将能够：

1. 彻底理解 Game Boy 物理 **Game Link Cable（联机线）** 的同步串行移位寄存器机制，熟练掌握 **`SB (0xFF01)`**、**`SC (0xFF02)`** 与 **串行中断 (`0x0058`)** 的位域含义及主从时钟（Master/Slave Clock）配合规则。
2. 解释为什么不能把 TCP/IP 字节流直接透明灌入 1989 年的联机线，理解**应用层协议逆向 + 本地时序终结 + 云端语义代理（Semantic Proxy）**的核心工程思路。
3. 掌握从 **5V 老式硬件接口 → 电平转换与微控制器固件（Raspberry Pi Pico / RP2040）→ 浏览器 WebUSB 零驱动桥接 → 云端 WebSocket 多人协调服务器** 的端到端全栈硬件逆向改造架构。
4. 看懂如何在**不修改原版 Game Boy 主机和原版《俄罗斯方块》卡带 ROM 任何一字节**的前提下，通过伪装本地“虚拟对手”突破原生 2 人对战上限，实现 3 人及以上的互联网混战。
5. 通过本地可运行的 Python 仿真实验，亲自复现双机串行移位交换、主从时钟冲突死锁，以及带协议边界校验的 3 人虚拟代理服务端逻辑。

---

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **Game Link Cable** | Game Boy 联机线 | 连接两台掌机 EXT 扩展口的 6 针物理交叉串口线，将一端的 `SOUT` 连向另一端的 `SIN` 并共享时钟线 `SCK` |
| **Shift Register** | 移位寄存器 | Game Boy 串口硬件核心，在 8 个时钟脉冲内逐位将本地字节移出，同时把对方字节移入同一寄存器 |
| **SB (`0xFF01`)** | 串行传输数据寄存器 | Serial Transfer Data，存放待发送字节；8 次移位结束后自动保存接收到的对方字节 |
| **SC (`0xFF02`)** | 串行传输控制寄存器 | Serial Transfer Control，Bit 7 启动传输，Bit 0 选择内部时钟（Master）或外部时钟（Slave） |
| **Serial Interrupt (`0x0058`)** | 串行传输完成中断 | 8 位交换结束时由硬件触发的中断向量（对应 `IE`/`IF` Bit 3），通知游戏 ROM 读取新到达的字节 |
| **Master / Slave Clock** | 主机/从机时钟 | 同步串行通信中必须恰好由一方驱动 `SCK` 时钟线（Master，原版 DMG 默认 8192 Hz），另一方被动跟随（Slave） |
| **Level Shifter** | 逻辑电平转换器 | 衔接 5V 老式 Game Boy 总线与 3.3V 现代微控制器（如 RP2040）I/O 引脚的保护电路，避免过压烧毁芯片 |
| **Raspberry Pi Pico (RP2040)** | 树莓派微控制器开发板 | 作者硬件适配器核心 MCU，低成本且内置可编程状态机（PIO），适合精确模拟复古串行时序 |
| **PIO (Programmable I/O)** | 可编程输入输出状态机 | RP2040 芯片特色硬件外设，可在不占用主 CPU 的情况下以周期级精度处理自定义串行协议时序 |
| **WebUSB** | 浏览器 USB 通信接口 | 现代浏览器提供的安全 API，允许网页在用户显式授权后直接与 USB 硬件通信，免除跨平台安装本地驱动的烦恼 |
| **WebSocket** | 全双工长连接协议 | 浏览器前端与云端 `gb-tetris-server` 之间维持低延迟双向实时消息推送的网络通道 |
| **Semantic Proxy** | 应用层语义代理 | 不透传底层物理脉冲，而是解析协议含义（握手、方块序列、垃圾行），在云端按新规则重新编排并合成对端响应 |

---

## 一、穿越 30 年的工程挑战：为什么不能直接把 TCP/IP 灌进联机线？

在原视频开头（`00:00 Intro`），stacksmashing 提出了一个既浪漫又极具硬核逆向含金量的目标：**拿两台（甚至三台）1989 年出厂的未改装初代 Game Boy，插上原版《俄罗斯方块（Tetris）》卡带，不修改一字节 ROM，让身处不同城市的玩家（比如他和知名安全博主 LiveOverflow）通过互联网实时对战。**

很多初学者听到这个点子时，第一反应往往是做一个“透明串口隧道（Transparent Serial Tunnel）”——把 A 机的串口脉冲原样打包发到互联网，再在 B 机那边重放出来。然而只要算一笔底层硬件时序账，就会发现透明透传几乎行不通：

1. **严格的同步时钟耦合**：Game Boy 联机口不是现代异步串口（UART），而是类似 SPI 的**同步移位串口**。一旦 Master 端向 `SC (0xFF02)` 写入 `0x81`，它会在约 **8192 Hz**（每字节不到 1 毫秒）的频率下立刻发出 8 个时钟脉冲，强制与对端互换 1 字节。如果对端远在互联网另一头、网络往返延迟（RTT）高达 60–150 毫秒，根本不可能在微秒级时钟边沿上实时应答。
2. **原版 ROM 缺乏网络容错与超时机制**：1989 年的任天堂工程师只假设联机线是 1 米长的铜线，从来没考虑过丢包、抖动或断线重连。原版《俄罗斯方块》联机例程在等待对方响应或时钟脉冲时往往采用紧密轮询/中断等待，一旦出现时序错乱或字节丢失，游戏画面就会直接死等卡死，甚至把噪声误读成满屏垃圾行。
3. **原生协议硬编码为“一对一”**：原版游戏只认识“玩家 1（马力欧）”和“玩家 2（路易吉）”，根本不存在房间号、大厅匹配或 3 人以上混战的数据结构。

因此，真正优雅的硬件逆向工程解法不是硬扛物理层延迟，而是**穿透协议栈，做“本地时序终结 + 云端语义代理”**：
- **先逆向原版《俄罗斯方块》的联机字节协议**（知道哪几个字节负责握手、开局、传递随机方块和发送垃圾行）；
- **在本地用微控制器充当“贴身虚拟对手”**，以毫秒/微秒级硬件精度实时满足 Game Boy 苛刻的同步时钟要求；
- **再把抽象后的高层游戏事件（准备就绪、当前堆高、消行数量、胜负状态）通过浏览器与服务器发往全球**，最后由对方本地的微控制器把云端事件重新翻译成原版 Game Boy 听得懂的联机字节流。

> [!TIP]
> **逆向视角衔接：旧式工控/物联网设备的协议桥接（Protocol Bridging）方法论**
> 你在工业安全审计、汽车 CAN 总线网关或旧式医疗/门禁硬件联网改造中，遇到的本质问题与本课完全一致：老旧封闭硬件对物理层时序要求极死、协议文档缺失且没有加密认证。标准的逆向工作流总是分三步：**（1）逻辑分析仪抓包 + ROM/固件静态反汇编**还原状态机；**（2）本地嵌入式网关终结底层实时性要求**；**（3）上层网络通道承担路由、鉴权、输入校验与多节点扩展**。

---

## 二、解剖 Game Boy Link Cable 硬件接口与串行寄存器协议（`01:13`）

### 2.1 物理 6 针接口与 8 位环形移位寄存器

初代 Game Boy（DMG）机侧的 `EXT.` 联机口拥有 6 个引脚，其中真正参与数据通信的核心引脚只有 4 根（另外两根中 `+5V` 仅供特殊外设供电，普通联机线通常悬空不连，避免两台电池供电设备互相倒灌电流）：

```text
   Game Boy A (Master / 提供时钟)              Game Boy B (Slave / 跟随时钟)
  +-----------------------------+            +-----------------------------+
  |  SB (0xFF01): [b7..b0]      |            |      [b7..b0] :SB (0xFF01)  |
  |                             |            |                             |
  |  Pin 2: SOUT (串行输出) ----+----\  /----+----> Pin 3: SIN  (串行输入)  |
  |  Pin 3: SIN  (串行输入) <---+----/  \----+----- Pin 2: SOUT (串行输出)  |
  |  Pin 5: SCK  (同步时钟) ----+------------+----> Pin 5: SCK  (同步时钟)  |
  |  Pin 6: GND  (公共参考地) ---+------------+----- Pin 6: GND  (公共参考地)|
  +-----------------------------+            +-----------------------------+
         ▲                                                  ▲
   SC (0xFF02) = 0x81                                 SC (0xFF02) = 0x80
   (Bit7=1 启动, Bit0=1 内部时钟)                     (Bit7=1 就绪, Bit0=0 外部时钟)
```

把两台主机的 `SB (0xFF01)` 寄存器合在一起看，它们通过交叉的 `SOUT`/`SIN` 线构成了一个 **16 位首尾相连的环形移位寄存器**：
- 每当 Master 端在 `SCK` 引脚输出 1 个时钟脉冲（DMG 内部时钟固定为 **8192 Hz**，即每秒约 1 KiB）：
  - Game Boy A 把自己 `SB` 的最高位（Bit 7 / MSB）从 `SOUT` 推出，送进 Game Boy B 的 `SIN` 并移入 B 的最低位（Bit 0）；
  - **在同一拍时钟内**，Game Boy B 也把自己 `SB` 的最高位从 `SOUT` 推出，送进 Game Boy A 的 `SIN` 并移入 A 的最低位。
- 经过恰好 **8 个时钟脉冲** 后，A 和 B 完成了**全双工 1 字节互换**。硬件自动把两边的 `SC` Bit 7 清零（表示空闲），并各自触发 **Serial Interrupt（串行中断，向量地址 `0x0058`，对应 `IE`/`IF` Bit 3）**。
- 如果线缆未插入或对端未上电，`SIN` 引脚因上拉电阻始终读到高电平 `1`，8 个脉冲后主机在 `SB` 中收到的就是 `0xFF`——这正是绝大多数 Game Boy 游戏判断是否“已插好联机线”的底层依据。

### 2.2 精确串行寄存器位域（Pan Docs 规范）

```text
寄存器 0xFF01 — SB (Serial Transfer Data)
+----+----+----+----+----+----+----+----+
| b7 | b6 | b5 | b4 | b3 | b2 | b1 | b0 |  读写：传输前写入待发字节；传输后读出对方字节
+----+----+----+----+----+----+----+----+

寄存器 0xFF02 — SC (Serial Transfer Control)
+-------+---+---+---+---+---+---+-------+
| Bit 7 | 6 | 5 | 4 | 3 | 2 | 1 | Bit 0 |
+-------+---+---+---+---+---+---+-------+
    |                               |
    |                               +--> Clock Select: 0 = 外部时钟(Slave), 1 = 内部时钟(Master)
    +----------------------------------> Transfer Enable: 写 1 启动/就绪; 8 位完成后硬件自动清 0
（注：DMG 上 Bit 1~6 未使用读回为 1；Game Boy Color 额外使用 Bit 1 控制高速时钟模式）
```

### 2.3 原版《俄罗斯方块》（1989）双人联机协议状态机解析

通过逻辑分析仪抓包与反汇编原版卡带 ROM 可以发现，Game Boy《俄罗斯方块》的双人联机协议并不复杂，却极具“硬件年代特征”：

1. **角色仲裁与握手（Mario vs Luigi）**：
   - 进入 2-Player 模式前，两台机器默认都处于监听状态；率先按下确认键的主机切为主时钟端（Master，画面对应马力欧 / Player 1），另一台成为从时钟端（Slave，路易吉 / Player 2）。
   - 握手阶段双方反复交换约定的标志字节（如主端发出 **`0x29`**、从端回应 **`0x55`**），确认物理链路连通且双方均处于联机菜单。
2. **选项与开局同步**：
   - 双方确认音乐类型、初始垃圾行高度（Handicap）等配置后，主端发送开局控制字节（如 **`0x60`**）触发对局初始化，随后由主端把预先生成的随机方块序列（Tetromino 队列）与初始行数据通过串口逐字节同步给从端，确保双方落下的方块顺序完全公平。
3. **对局中的实时状态与垃圾行交换**：
   - 对局开始后，双方周期性交换状态字节：包含各自当前的**堆叠高度**（用于驱动对手屏幕右侧的进度条显示）、**消行惩罚（Garbage Lines）**（当一方一次性消去 2/3/4 行时，按特定编码向对端推送对应数量的底部垃圾行），以及**触顶失败 / 胜利结算标志**。

下面的 Mermaid 时序图展示了原版双人协议如何被本地 Pico 适配器与云端服务器“拆开并重新拼接”：

```mermaid
sequenceDiagram
    participant GB1 as "Game Boy 1 (原机)"
    participant P1 as "Pico 1 + 浏览器 WebUSB"
    participant SRV as "云端 gb-tetris-server"
    participant P2 as "Pico 2 + 浏览器 WebUSB"
    participant GB2 as "Game Boy 2 (远端原机)"

    GB1->>P1: "SCK 时钟 + 握手字节 0x29"
    P1-->>GB1: "本地立即回复 0x55 (维持硬件时序)"
    P1->>SRV: "WebSocket: 玩家 1 加入房间并就绪"
    GB2->>P2: "SCK 时钟 + 握手字节 0x29"
    P2-->>GB2: "本地立即回复 0x55"
    P2->>SRV: "WebSocket: 玩家 2 加入房间并就绪"

    SRV->>P1: "广播统一随机方块序列 + 开局指令"
    SRV->>P2: "广播统一随机方块序列 + 开局指令"
    P1->>GB1: "串口注入同步开局字 0x60 与方块序列"
    P2->>GB2: "串口注入同步开局字 0x60 与方块序列"

    GB1->>P1: "对局中上报: 消去 4 行 (Tetris)"
    P1->>SRV: "WebSocket: line_clear(lines=4)"
    SRV->>P2: "WebSocket: send_garbage(lines=4)"
    P2->>GB2: "串口注入垃圾行控制字节"
```

---

## 三、全栈系统架构拆解：从 5V 总线到跨国 3 人混战（`01:57` – `07:19`）

在原视频的 `01:57` 至 `07:19` 中，stacksmashing 逐步展示了整个系统的四层架构（对应开源仓库 `gb-link-firmware`、`gb-tetris-web` 与 `gb-tetris-server`）。我们可以用架构图全局鸟瞰：

```mermaid
flowchart LR
    GB["1989 Game Boy 原机 (5V 串行口)"] -->|"SOUT / SIN / SCK / GND"| LS["电平转换电路 (5V 与 3.3V 双向转换)"]
    LS -->|"3.3V GPIO / PIO"| PICO["Raspberry Pi Pico (gb-link-firmware)"]
    PICO -->|"USB 线缆 (WebUSB Vendor 接口)"| WEB["浏览器前端 (gb-tetris-web)"]
    WEB -->|"HTTPS / WSS 长连接"| SRV["云端 Python 服务器 (gb-tetris-server)"]
    SRV -->|"状态广播与垃圾行路由"| P2["远端玩家 2 (例如 LiveOverflow)"]
    SRV -->|"状态广播与垃圾行路由"| P3["远端玩家 3 (突破 2 人上限)"]
```

### 3.1 硬件层与电平安全（`02:39 Hardware setup`）

在硬件逆向改造中，**电气兼容性永远排在写代码之前**：
- **电压鸿沟**：初代 Game Boy（DMG）、Game Boy Pocket（MGB）与 Game Boy Color（GBC）内部均通过 DC-DC 升压提供 5V 系统电源，其联机口数据与时钟线统一工作在 **5V 逻辑电平**（直到后续的 Game Boy Advance / GBA 才改为 3.3V 逻辑电平）；而 Raspberry Pi Pico 搭载的 **RP2040** 微控制器 GPIO 标称工作电压为 **3.3V（非 5V 容忍）**。如果直接用杜邦线把 DMG/MGB/GBC 的 `SOUT`/`SCK` 接到 Pico 引脚，过压极易击穿 MCU 内部保护二极管，因此必须加装电平转换电路。
- **电平转换（Level Shifting）**：作者在定制 PCB 适配器上加入了双向/定向电平转换电路（如专用 Level Shifter 芯片或保护分压网络），把 Game Boy 侧的 5V 信号安全降至 3.3V 送给 RP2040，同时把 RP2040 输出的 3.3V 信号拉升回 Game Boy 可稳定识别的高电平阈值。
- **物理接口适配**：DMG-01 的第一代大号联机口与 GBP/GBC/GBA 的第二代小号联机口形状不同，但底层 4 根核心串口信号完全兼容，因此转接板可以同时提供兼容不同机型的焊盘/插座。

### 3.2 微控制器固件层（`gb-link-firmware`：C 语言核心逻辑拆解）

运行在 Raspberry Pi Pico 上的 `gb-link-firmware` 承担最关键的“硬实时翻译”任务。凭借 RP2040 的 **PIO（可编程 I/O）** 或精准 GPIO 中断/位操作，固件可以在微秒级响应 `SCK` 边沿，完成 8 位同步移位，再通过 **TinyUSB** 协议栈将抽象后的字节/事件包发往电脑。

下面是一段完整的教学级 C 语言核心逻辑示例，清晰展示了微控制器如何作为 Slave（监听 Game Boy 时钟）或 Master（主动驱动 8192 Hz 时钟）完成一字节全双工交换，并与 USB 主机协同：

```c
/*
 * 教学示例：RP2040 / MCU 侧 Game Boy 同步串行字节交换核心逻辑（等价原理实现）
 * 说明：展示 Master(驱动 SCK) 与 Slave(监听 SCK) 两种模式的精确位级时序；
 *       实际生产固件（如 gb-link-firmware）可将此逻辑卸载至 RP2040 PIO 状态机以获得零抖动时序。
 */
#include <stdint.h>
#include <stdbool.h>

/* 假设已通过电平转换器映射好的 3 个 GPIO 引脚编号 */
#define PIN_GB_SCK   2   /* 同步时钟线 (Clock) */
#define PIN_GB_SIN   3   /* 接 Game Boy 的 SOUT（MCU 侧作为输入读取） */
#define PIN_GB_SOUT  4   /* 接 Game Boy 的 SIN （MCU 侧作为输出写入） */

/* 以下 4 个函数代表具体 MCU SDK（如 Pico SDK）的底层 GPIO 与微秒延时原语 */
extern void gpio_write(uint32_t pin, bool high);
extern bool gpio_read(uint32_t pin);
extern void busy_wait_us(uint32_t us);
extern uint32_t time_us_32(void);

/*
 * 模式 A：MCU 作为 Master，主动产生 8192 Hz 时钟（每周期约 122 us，半周期 ~61 us）
 * 用于向处于等待外部时钟状态 (SC=0x80) 的 Game Boy 主动推送控制字或数据。
 */
uint8_t gb_serial_transfer_master(uint8_t tx_byte) {
    uint8_t rx_byte = 0;

    for (int bit = 7; bit >= 0; --bit) {
        /* 1. 在时钟下降沿之前，先将当前最高位 (MSB) 放到输出线上 */
        gpio_write(PIN_GB_SOUT, (tx_byte >> bit) & 0x01);

        /* 2. 拉低时钟 SCK：Game Boy 在下降沿准备/输出数据 */
        gpio_write(PIN_GB_SCK, false);
        busy_wait_us(61);

        /* 3. 拉高时钟 SCK：双方在上升沿采样对方引脚上的电平 */
        gpio_write(PIN_GB_SCK, true);
        rx_byte = (uint8_t)((rx_byte << 1) | (gpio_read(PIN_GB_SIN) ? 1 : 0));
        busy_wait_us(61);
    }
    return rx_byte;
}

/*
 * 模式 B：MCU 作为 Slave，被动跟随 Game Boy 驱动的外部时钟，附带超时保护防死锁
 * timeout_us 用于防止网线拔出或主机关机时 MCU 陷入永久死循环。
 */
bool gb_serial_transfer_slave(uint8_t tx_byte, uint8_t *out_rx_byte, uint32_t timeout_us) {
    uint8_t rx_byte = 0;
    uint32_t deadline = time_us_32() + timeout_us;

    for (int bit = 7; bit >= 0; --bit) {
        /* 等待 SCK 下降沿（SPI Mode 3：CPOL=1, CPHA=1，时钟空闲为高） */
        while (gpio_read(PIN_GB_SCK)) {
            if ((int32_t)(time_us_32() - deadline) >= 0) return false;
        }
        /* 在 SCK 下降沿之后更新待发送位，既满足上一位上升沿保持时间，又确保本位在上升沿前稳定 */
        gpio_write(PIN_GB_SOUT, (tx_byte >> bit) & 0x01);

        /* 等待 SCK 上升沿，在上升沿瞬间读取 Game Boy 发出的位 */
        while (!gpio_read(PIN_GB_SCK)) {
            if ((int32_t)(time_us_32() - deadline) >= 0) return false;
        }
        rx_byte = (uint8_t)((rx_byte << 1) | (gpio_read(PIN_GB_SIN) ? 1 : 0));
    }

    *out_rx_byte = rx_byte;
    return true;
}
```

### 3.3 浏览器前端层（`03:59 WebUSB!` & `04:42 The Frontend`）

在传统硬件项目中，用户想把自制 USB 转接器连到电脑，往往需要忍受折磨人的跨平台驱动安装（Windows Zadig/WinUSB、macOS 权限、Linux udev 规则）并下载独立桌面客户端。

stacksmashing 在本课中祭出了现代硬件极客的杀手锏——**WebUSB**（配合开源前端 `gb-tetris-web`）：
- **零安装即开即玩**：用户只需打开基于 HTTPS 的网页，点击“Connect Game Boy”按钮，浏览器弹出原生 USB 设备授权框，选中 Raspberry Pi Pico 即可直接读写 USB Bulk 端点。
- **内置安全沙箱**：WebUSB 强制要求 HTTPS 安全上下文，必须由用户的真实点击手势（User Gesture）触发授权，且会拦截高危标准类别（如键盘 HID / 大容量存储 Mass Storage），只允许访问声明为自定义 Vendor Class 的合法端点。

下面是一段清晰可复现的浏览器端 **WebUSB + WebSocket 双向桥接脚本**（教学示例，演示前端如何充当本地硬件与云端服务器的粘合剂）：

```javascript
/**
 * 教学示例：浏览器前端 WebUSB <-> WebSocket 双向桥接核心代码
 * 运行前提：支持 WebUSB 的 Chromium 内核浏览器 + HTTPS (或 localhost) 环境
 */
const USB_VENDOR_ID = 0x2E8A;   // Raspberry Pi 官方 USB Vendor ID (教学示例)
const USB_INTERFACE = 0;        // TinyUSB 自定义 Vendor 接口号
const EP_IN = 1;                // 设备 -> 浏览器 (Bulk IN 端点)
const EP_OUT = 1;               // 浏览器 -> 设备 (Bulk OUT 端点)

class GameBoyWebBridge {
  constructor(wsUrl) {
    this.wsUrl = wsUrl;
    this.device = null;
    this.ws = null;
    this.running = false;
  }

  /** 1. 必须在用户点击按钮的回调中调用，触发浏览器安全授权弹窗 */
  async connectHardware() {
    this.device = await navigator.usb.requestDevice({
      filters: [{ vendorId: USB_VENDOR_ID }],
    });
    await this.device.open();
    if (this.device.configuration === null) {
      await this.device.selectConfiguration(1);
    }
    await this.device.claimInterface(USB_INTERFACE);
    console.log(`[WebUSB] 已连接适配器: ${this.device.productName}`);
  }

  /** 2. 建立到云端 gb-tetris-server 的 WebSocket 连接并启动双向转发 */
  connectServer(roomId) {
    this.ws = new WebSocket(`${this.wsUrl}?room=${encodeURIComponent(roomId)}`);
    this.ws.binaryType = "arraybuffer";

    this.ws.onopen = () => {
      console.log(`[WS] 已加入联机房间: ${roomId}`);
      this.running = true;
      this.pollUsbLoop(); // 启动异步循环读取来自 Game Boy 的事件字节
    };

    // 收到云端服务器下发的状态（如同步开局、远端对手发来的垃圾行）-> 写入 USB 发给 Pico
    this.ws.onmessage = async (event) => {
      const payload = new Uint8Array(event.data);
      if (this.device && payload.byteLength > 0) {
        await this.device.transferOut(EP_OUT, payload);
      }
    };

    this.ws.onclose = () => {
      this.running = false;
      console.warn("[WS] 服务器连接已关闭，停止硬件转发");
    };
  }

  /** 3. 持续从 Pico 读取 Game Boy 上报的串口事件字节并转发给云端服务器 */
  async pollUsbLoop() {
    while (this.running && this.device) {
      try {
        const result = await this.device.transferIn(EP_IN, 64);
        if (result.status === "ok" && result.data && result.data.byteLength > 0) {
          const chunk = new Uint8Array(result.data.buffer);
          if (this.ws && this.ws.readyState === WebSocket.OPEN) {
            this.ws.send(chunk);
          }
        }
      } catch (err) {
        console.error("[WebUSB] 读取中断或设备已拔出:", err);
        this.running = false;
        break;
      }
    }
  }
}

// 用法示例：绑定到网页“连接并开始”按钮
// document.getElementById("btn-connect").addEventListener("click", async () => {
//   const bridge = new GameBoyWebBridge("wss://tetris.example.com/ws");
//   await bridge.connectHardware();
//   bridge.connectServer("room-1989");
// });
```

### 3.4 云端协调与“突破 2 人上限”的魔法（`05:27` – `07:19`）

原视频最后两节（`06:20 A wild LiveOverflow appears!` 和 `07:19 3 Players!`）是整期节目最令人拍案叫绝的高潮：原版 1989 年的 Game Boy《俄罗斯方块》ROM 里压根没有“3 人模式”的代码，它是怎么和 LiveOverflow 以及第 3 位玩家同台竞技、甚至演进成“Game Boy 版 Tetris 99”的呢？

答案就藏在 **云端服务器（`gb-tetris-server`）的“星型多路复用（Star Multiplexer）”设计** 中：

1. **视觉与协议欺骗（每台机器都以为自己在打 1v1）**：
   - 对于房间里的每一台真实 Game Boy 来说，它通过联机口面对的永远只有自己身边的那块 Raspberry Pi Pico；
   - 服务器把每一台 Game Boy 都当作独立会话，统一为整个房间生成同一份随机方块序列并同时下发开局信号，从而保证所有人的开局与方块完全同步。
2. **垃圾行多对多路由（N-Player Multiplexing）**：
   - 当玩家 A 消去 4 行时，本地 Pico 捕获到串口上的垃圾行指令并经浏览器发给云端 `gb-tetris-server`；
   - 服务器不再局限于把它发给“唯一对手”，而是可以按照大厅规则——**广播给房间内其他所有存活玩家**，或按策略随机挑选一名目标对手——再把对应的垃圾行控制字节推送给目标玩家的本地 Pico；
   - 目标玩家的 Pico 在下一次常规串口轮询中将该垃圾行字节注入目标 Game Boy。目标 Game Boy 毫不知情，忠实地在屏幕底部顶起 4 行垃圾块！
3. **全局状态渲染在网页端**：
   - 原本 Game Boy 窄小的黑白点阵屏只能显示 1 个对手的堆叠高度条，如今借助浏览器前端 `gb-tetris-web`，网页界面可以同时实时展示房间里 3 名乃至几十名玩家的存活状态、堆叠高度与淘汰排名，把 1989 年的经典硬件自然无缝地融入了现代 Web 体验。

> [!WARNING]
> **常见坑点与避坑指南：硬件接口与协议代理的三大高频翻车点**
> 1. **切勿忽略电平转换**：初代 DMG Game Boy 的信号线为 **5V 逻辑电平**，直接接入 3.3V 芯片（如 Raspberry Pi Pico / ESP32）不仅会导致通信误码，还可能永久损坏 MCU 引脚；务必使用双向电平转换器并确保两地共地（`GND` 必须可靠连通）。
> 2. **警惕主从时钟冲突与“双从死锁”**：同步串口中如果两端同时配置 `SC = 0x81`（都主动推挽输出 `SCK` 时钟），会引发引脚电平竞争甚至过流；如果两端同时配置 `SC = 0x80`（都在等对方给时钟），程序将永远停在等待串行中断的状态。固件必须实现清晰的角色状态机与硬件超时机制。
> 3. **严防云端盲目透传畸形字节**：在公开互联网环境下，WebSocket 客户端是不可信输入源！如果服务端不校验上报字节的语义范围（例如有人伪造了越界的垃圾行数或非法状态字），直接注入远端 Game Boy 的串口极易触发原版 ROM 未防御的状态机卡死。务必在服务端实施严格的**协议白名单校验与速率限制**。

---

## 四、动手实验：本地 Python 复现“双端串口移位寄存器 + 3 人虚拟代理服务器”

手头没有 Game Boy 实体机和 Pico 也没关系——我们可以用纯 Python 3 在本地完整仿真：
1. Game Boy 硬件层的 `SB (0xFF01)` / `SC (0xFF02)` 8 位逐位环形移位寄存器与主从时钟冲突检测；
2. 云端 `TetrisMultiplayerServer` 如何把 3 台原本只能 1v1 的 Game Boy 纳入同一个房间，同步开局并路由垃圾行；
3. 蓝队视角下的服务端协议边界校验，拦截伪造/噪声引发的非法垃圾行数据包。

将以下代码保存为 `gb_link_sim.py` 并用 `python3 gb_link_sim.py` 直接运行：

```python
#!/usr/bin/env python3
"""
Game Boy 串行联机寄存器 (SB/SC) 与多人俄罗斯方块虚拟代理服务器教学仿真
说明：仅用于演示同步移位寄存器交换机理与“双人协议扩展为多人联机”的代理架构。
"""
from dataclasses import dataclass
from typing import Dict, Tuple


# 教学演示用协议常量（对应原版双人联机中的典型握手、开局与垃圾行事件建模）
BYTE_MASTER_READY = 0x29   # 主机侧握手信号
BYTE_SLAVE_READY = 0x55    # 从机侧握手信号
BYTE_MATCH_START = 0x60    # 对局开始触发信号
BYTE_GARBAGE_BASE = 0x80   # 垃圾行指令前缀（低 4 位承载待发送的垃圾行数，教学建模）
MAX_LEGAL_GARBAGE = 4      # 俄罗斯方块单次最多消 4 行（Tetris）


@dataclass
class GameBoySerialPort:
    """模拟 Game Boy 硬件串行端口寄存器：SB (0xFF01) 与 SC (0xFF02)"""
    name: str
    sb: int = 0x00            # 0xFF01: Serial Transfer Data (8-bit 移位寄存器)
    sc: int = 0x00            # 0xFF02: Bit 7 = Start(0x80), Bit 0 = Internal Clock(0x01)
    irq_serial: bool = False  # 对应 IF (0xFF0F) Bit 3，触发 0x0058 串行中断

    def load_transfer(self, data: int, internal_clock: bool) -> None:
        """写入 SB 与 SC 启动一次 8 位串行传输"""
        self.sb = data & 0xFF
        # Bit 7 置 1 表示传输启动；Bit 0 置 1 表示内部时钟(Master)，0 表示外部时钟(Slave)
        self.sc = 0x80 | (0x01 if internal_clock else 0x00)
        self.irq_serial = False

    def is_master(self) -> bool:
        return bool(self.sc & 0x80) and bool(self.sc & 0x01)

    def is_slave_ready(self) -> bool:
        return bool(self.sc & 0x80) and not bool(self.sc & 0x01)


def simulate_link_cable_exchange(dev_a: GameBoySerialPort, dev_b: GameBoySerialPort) -> Tuple[bool, str]:
    """
    模拟物理 Game Link Cable 的 8 次时钟脉冲全双工位移交换。
    必须一端提供内部时钟(Master)，另一端监听外部时钟(Slave)，否则会发生总线冲突或死锁。
    """
    a_master, b_master = dev_a.is_master(), dev_b.is_master()
    if a_master and b_master:
        return False, "[总线冲突] 两端同时启用内部时钟 (SC=0x81)，时钟线竞争导致通信失败！"
    if not a_master and not b_master:
        return False, "[同步死锁] 两端均等待外部时钟 (SC=0x80)，无时钟脉冲，双方永久挂起！"

    # 模拟 8 个 SCK 脉冲：每个周期最高位 (MSB) 通过 SOUT 移出，同时对端 MSB 从 SIN 移入最低位
    tx_a, tx_b = dev_a.sb, dev_b.sb
    rx_a, rx_b = 0, 0
    for bit_idx in range(8):
        out_a = (tx_a >> (7 - bit_idx)) & 0x01
        out_b = (tx_b >> (7 - bit_idx)) & 0x01
        rx_a = ((rx_a << 1) | out_b) & 0xFF
        rx_b = ((rx_b << 1) | out_a) & 0xFF

    # 8 位交换完成后，更新两端 SB，硬件自动清除 SC 的 Bit 7，并拉高串行中断标志 (0x0058)
    dev_a.sb, dev_b.sb = rx_a, rx_b
    dev_a.sc &= 0x7F
    dev_b.sc &= 0x7F
    dev_a.irq_serial = True
    dev_b.irq_serial = True
    return True, (
        f"[交换完成] {dev_a.name} 发出 0x{tx_a:02X} -> 收到 0x{rx_a:02X} | "
        f"{dev_b.name} 发出 0x{tx_b:02X} -> 收到 0x{rx_b:02X}"
    )


@dataclass
class VirtualOpponentAdapter:
    """模拟本地 Raspberry Pi Pico + 浏览器 WebUSB 桥接适配器"""
    player_id: str
    gb: GameBoySerialPort
    pico_port: GameBoySerialPort
    pending_garbage: int = 0
    height: int = 0


class TetrisMultiplayerServer:
    """
    模拟云端 gb-tetris-server：
    对每台真实 Game Boy 伪装成“标准 2 人模式的对端”，从而将双人联机协议无损扩展到 N 人混战。
    """
    def __init__(self, shared_seed: int = 0x1989) -> None:
        self.shared_seed = shared_seed
        self.adapters: Dict[str, VirtualOpponentAdapter] = {}
        # 统一生成固定序列的方块编号 (I, O, T, S, Z, J, L)，确保全房间公平性
        self.piece_bag = [(shared_seed * (i + 7) + 13) % 7 for i in range(8)]

    def join_room(self, player_id: str) -> VirtualOpponentAdapter:
        gb = GameBoySerialPort(name=f"GB({player_id})")
        pico = GameBoySerialPort(name=f"Pico({player_id})")
        adapter = VirtualOpponentAdapter(player_id=player_id, gb=gb, pico_port=pico)
        self.adapters[player_id] = adapter
        return adapter

    def run_handshake_and_start(self) -> None:
        print(f"=== 阶段 1：云端房间初始化 (人数={len(self.adapters)}, 同步方块序列={self.piece_bag}) ===")
        for pid, adp in self.adapters.items():
            # 每台 Game Boy 在本地充当 Master 发送 0x29，Pico 充当 Slave 回复 0x55
            adp.gb.load_transfer(BYTE_MASTER_READY, internal_clock=True)
            adp.pico_port.load_transfer(BYTE_SLAVE_READY, internal_clock=False)
            ok, msg = simulate_link_cable_exchange(adp.gb, adp.pico_port)
            print(f"  [握手] {pid}: {msg}")
            assert ok and adp.gb.sb == BYTE_SLAVE_READY

            # 服务器统筹所有人就绪后，向每台主机推送同步开局信号 0x60
            adp.gb.load_transfer(BYTE_MATCH_START, internal_clock=False)
            adp.pico_port.load_transfer(BYTE_MATCH_START, internal_clock=True)
            ok, msg = simulate_link_cable_exchange(adp.gb, adp.pico_port)
            print(f"  [开局] {pid}: {msg}")

    def relay_line_clear(self, sender_id: str, raw_byte: int) -> None:
        """
        接收某位玩家上报的联机状态字节，进行协议合法性校验，
        并将垃圾行广播给房间内其他所有对手（突破 2 人上限的核心机制）。
        """
        if (raw_byte & 0xF0) != BYTE_GARBAGE_BASE:
            return
        lines = raw_byte & 0x0F
        # 协议安全加固：过滤伪造或噪声导致的非法垃圾行数，防止对端溢出卡死
        if not (1 <= lines <= MAX_LEGAL_GARBAGE):
            print(f"  [安全拦截] 丢弃来自 {sender_id} 的异常垃圾行字节 0x{raw_byte:02X} (行数={lines} 越界)")
            return

        print(f"\n=== 阶段 2：{sender_id} 触发消行事件 (上传字节 0x{raw_byte:02X}，有效攻击={lines} 行) ===")
        for pid, adp in self.adapters.items():
            if pid == sender_id:
                continue
            adp.pending_garbage += lines
            # Pico 代理端把服务器下发的垃圾行重新封装为原版 Tetris 串口字节注入目标 Game Boy
            inject_byte = BYTE_GARBAGE_BASE | (lines & 0x0F)
            adp.gb.load_transfer(adp.height & 0x1F, internal_clock=True)
            adp.pico_port.load_transfer(inject_byte, internal_clock=False)
            ok, msg = simulate_link_cable_exchange(adp.gb, adp.pico_port)
            print(f"  [下行注入 -> {pid}] {msg} (累计待涨垃圾行={adp.pending_garbage})")


if __name__ == "__main__":
    # 1) 先演示一次“双主冲突”与“双从死锁”的硬件级异常
    print("=== 预热：验证 Game Boy 串行时钟配置错误 ===")
    gb_x = GameBoySerialPort("GB-A")
    gb_y = GameBoySerialPort("GB-B")
    gb_x.load_transfer(0x29, internal_clock=True)
    gb_y.load_transfer(0x29, internal_clock=True)
    print(" ", simulate_link_cable_exchange(gb_x, gb_y)[1])

    gb_x.load_transfer(0x29, internal_clock=False)
    gb_y.load_transfer(0x55, internal_clock=False)
    print(" ", simulate_link_cable_exchange(gb_x, gb_y)[1], "\n")

    # 2) 模拟 3 人联网混战（stacksmashing / LiveOverflow / Player3）
    server = TetrisMultiplayerServer(shared_seed=0x1989)
    for name in ("stacksmashing", "LiveOverflow", "Player3"):
        server.join_room(name)

    server.run_handshake_and_start()
    # 模拟 stacksmashing 打出 4 行消行 (Tetris -> 0x84)
    server.relay_line_clear("stacksmashing", 0x84)
    # 模拟异常客户端/线路噪声注入非法垃圾行字节 (0x8F -> 15 行)，验证服务端校验拦截
    server.relay_line_clear("Player3", 0x8F)
```

### 实测运行输出

```text
=== 预热：验证 Game Boy 串行时钟配置错误 ===
  [总线冲突] 两端同时启用内部时钟 (SC=0x81)，时钟线竞争导致通信失败！
  [同步死锁] 两端均等待外部时钟 (SC=0x80)，无时钟脉冲，双方永久挂起！

=== 阶段 1：云端房间初始化 (人数=3, 同步方块序列=[6, 5, 4, 3, 2, 1, 0, 6]) ===
  [握手] stacksmashing: [交换完成] GB(stacksmashing) 发出 0x29 -> 收到 0x55 | Pico(stacksmashing) 发出 0x55 -> 收到 0x29
  [开局] stacksmashing: [交换完成] GB(stacksmashing) 发出 0x60 -> 收到 0x60 | Pico(stacksmashing) 发出 0x60 -> 收到 0x60
  [握手] LiveOverflow: [交换完成] GB(LiveOverflow) 发出 0x29 -> 收到 0x55 | Pico(LiveOverflow) 发出 0x55 -> 收到 0x29
  [开局] LiveOverflow: [交换完成] GB(LiveOverflow) 发出 0x60 -> 收到 0x60 | Pico(LiveOverflow) 发出 0x60 -> 收到 0x60
  [握手] Player3: [交换完成] GB(Player3) 发出 0x29 -> 收到 0x55 | Pico(Player3) 发出 0x55 -> 收到 0x29
  [开局] Player3: [交换完成] GB(Player3) 发出 0x60 -> 收到 0x60 | Pico(Player3) 发出 0x60 -> 收到 0x60

=== 阶段 2：stacksmashing 触发消行事件 (上传字节 0x84，有效攻击=4 行) ===
  [下行注入 -> LiveOverflow] [交换完成] GB(LiveOverflow) 发出 0x00 -> 收到 0x84 | Pico(LiveOverflow) 发出 0x84 -> 收到 0x00 (累计待涨垃圾行=4)
  [下行注入 -> Player3] [交换完成] GB(Player3) 发出 0x00 -> 收到 0x84 | Pico(Player3) 发出 0x84 -> 收到 0x00 (累计待涨垃圾行=4)
  [安全拦截] 丢弃来自 Player3 的异常垃圾行字节 0x8F (行数=15 越界)
```

> [!TIP]
> **逆向视角衔接：如何用逻辑分析仪还原一个从未见过的同步串行协议？**
> 拿到两台能够正常联机的复古设备或工业控制器时，只需要一块百元级的 USB 逻辑分析仪（搭配开源软件 **PulseView / sigrok**），同时夹住 `SCK`、`SOUT`、`SIN` 和 `GND` 四根线：
> 1. 在 PulseView 中添加 **SPI 协议解码器**（设置 CPOL=1、CPHA=1，MSB First，因为 Game Boy 串口空载时 `SCK` 默认高电平、上升沿采样）；
> 2. 分别录制“进入联机界面”“选择音乐”“按下开始”“消去 2/3/4 行”“游戏结束”五个独立动作的字节流日志；
> 3. 对两段差异日志做 Diff 比对，几分钟就能准确锁定握手魔数、状态掩码与垃圾行控制字段，再回到 Ghidra / BGB 调试器在 `0x0058` 串行中断入口下断点交叉印证，即可做到 100% 吃透协议！

---

## 课后动手小练习

### 练习 1：手工推演空载联机口与位级交换
假设 Game Boy A 未插任何联机线（其 `SIN` 引脚通过内部上拉电阻固定保持高电平 `1`），此时游戏向 `SB (0xFF01)` 写入 `0x29`（二进制 `0010_1001`），并向 `SC (0xFF02)` 写入 `0x81`。请问：
1. 传输耗时大约是多少毫秒（按 DMG 8192 Hz 内部时钟计算）？
2. 8 个时钟脉冲结束后，`SB (0xFF01)` 和 `SC (0xFF02)` 的值分别是多少？游戏据此能得出什么结论？

<details><summary>点击查看参考答案与解析</summary>

1. **传输耗时计算**：
   - DMG 内部串行时钟频率为 `8192 Hz`，单个位周期约为 `1 / 8192 ≈ 0.122 ms`（122 微秒）。
   - 完整交换 1 字节需要 8 个脉冲，耗时约 `8 / 8192 ≈ 0.977 ms`（接近 1 毫秒）。
2. **传输结束后寄存器状态**：
   - 由于 `SIN` 始终为高电平 `1`，每经过 1 个时钟脉冲，移入 `SB` 最低位（Bit 0）的都是 `1`。经过 8 次左移后，`0x29` 的 8 个原始位已全部从 `SOUT` 移出，`SB (0xFF01)` 变为 **`0xFF`**（`1111_1111`）。
   - 硬件在 8 位传输结束后会自动清除 `SC` 的 Bit 7（传输忙标志），同时保留 Bit 0（时钟选择位 `1`），且 DMG 未用位 Bit 1–6 读回为 `1`，因此 `SC (0xFF02)` 变为 **`0x7F`**（或在仅关注有效位时 Bit 7 = `0`、Bit 0 = `1`）。
3. **逆向与软件逻辑结论**：
   - 游戏读回 `SB == 0xFF` 即可可靠判定“对端未连接或未准备好”，因此不会误以为对方响应了握手。这也是为什么所有合法 Game Boy 联机协议都会尽量避免把 `0xFF` 当作正常的“确认就绪”字节。

</details>

### 练习 2：为什么不能在网页端用 `setInterval` 直接驱动 Game Boy 串口时钟？
有同学提出：“既然浏览器已经支持 WebUSB，那我直接把 Pico 当成傻瓜 USB-to-GPIO 转换器，在 JavaScript 里每 61 微秒发一次 USB 请求翻转 `SCK` 引脚，岂不是省掉了写复杂 MCU 固件的工作？”请从操作系统调度与 USB 帧时序角度指出该方案的致命缺陷。

<details><summary>点击查看参考答案与解析</summary>

这个思路在实际工程中完全不可行，原因有三层：
1. **USB 轮询帧粒度太粗**：USB Full-Speed（12 Mbps，RP2040 所用标准）的帧周期（Frame）为 **1 毫秒（1000 us）**，单次 USB 事务往返开销本身就接近或超过整个 Game Boy 单字节 977 us 的传输时间，根本无法以 61 us 的精度去翻转单个比特电平。
2. **浏览器与非实时操作系统抖动（Jitter）**：JavaScript 运行在单线程事件循环中，浏览器出于节能与安全考虑对 `setTimeout`/`setInterval` 施加了数毫秒级的最小节流限制，加之操作系统线程调度不可预测，会产生几十毫秒的随机抖动。
3. **无法实时响应从机外部时钟**：当 Game Boy 作为 Master 驱动 `SCK` 时，脉冲间隔仅 122 us，上位机根本来不及轮询引脚变化并回写对应比特。

**正确分层原则**：硬实时（微秒级位时序与串口状态机）必须下沉到 **MCU 固件 / RP2040 PIO**；浏览器 WebUSB 只传递**字节级或高层事件级消息**。

</details>

### 练习 3：扩展仿真脚本，实现“轮询定向攻击 + 淘汰广播”机制
基于第四节的 `gb_link_sim.py`，请思考并编写扩展思路：如果房间里有 4 名玩家，如何在 `TetrisMultiplayerServer` 中实现类似 *Tetris 99* 的“随机挑选 1 名存活对手发送垃圾行（而非全员广播）”以及“某玩家触顶出局（Game Over）后不再接收垃圾行，仅剩 1 人时向胜者发送胜利信号”？

<details><summary>点击查看参考答案与解析</summary>

只需在 `VirtualOpponentAdapter` 与 `TetrisMultiplayerServer` 中增加存活标志与路由策略即可：

```python
import random

# 1. 在 VirtualOpponentAdapter 中新增 alive: bool = True 字段
# 2. 在 TetrisMultiplayerServer 中新增定向路由与淘汰检查方法：
def route_garbage_single_target(self, sender_id: str, lines: int) -> None:
    if not (1 <= lines <= 4):
        return
    # 仅筛选“不是自己且依然存活”的候选目标
    candidates = [
        adp for pid, adp in self.adapters.items()
        if pid != sender_id and adp.alive
    ]
    if not candidates:
        return
    target = random.choice(candidates)
    target.pending_garbage += lines
    print(f"[定向攻击] {sender_id} -> {target.player_id} (+{lines} 行垃圾行)")

def mark_player_eliminated(self, player_id: str) -> None:
    self.adapters[player_id].alive = False
    survivors = [pid for pid, adp in self.adapters.items() if adp.alive]
    if len(survivors) == 1:
        winner = survivors[0]
        print(f"[对局结算] 仅剩 {winner} 存活！向其 Pico 注入原版 2P 胜利结算字节。")
```

这个简单扩展再次体现了**应用层语义代理**的强大威力：底层 Game Boy 始终以为自己只连着一台普通对手，而云端服务器却能自由演化出排位赛、观战、回放与百人吃鸡模式。

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[为什么 MissingNo. 会让第 6 格物品翻倍？动态观察点、GhidraBoy…](./06-why-missingno-multiplies-items.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[用 YouTube 银牌触发硬件故障注入：Game Boy Boot ROM 提取史…](./08-hacking-the-game-boy-with-a-silver-play-button.md)

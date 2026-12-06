# 深入拆解《宝可梦》梦幻 Bug：状态机竞态、WRAM 复用与类型混淆逆向（Exploring the Mew Glitch）

> 📍 **当前位置**：[首页](../../../README.md) › [🧭 通关向导](../../../LEARNING-PATH.md) › [阶段 5](../../README.md) › [方向目录](../README.md) › [5.5.2 Game Boy 底层 ROM 与硬件机制（8 集）](./README.md) › 第 5 / 8 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [阶段 5：细分方向进阶（6 大方向全深度展开）](../../README.md) |
> | **所属课程** | [5.5.2 stacksmashing — Game Boy Hacking](./README.md)（第 5 / 8 课） |
> | **原视频直达** | [Exploring the Mew Glitch](https://www.youtube.com/watch?v=U8fWTDUdWGA&list=PLniOzp3l9V82onKsktyyKlIenAAUj45Mk&index=5)（作者：stacksmashing） |
> | **时长 / 章节范围** | 10:31（完整拆解《宝可梦红/蓝》长距离训练家漏洞 / 梦幻 Bug 的触发路径、WRAM 联合体内存重叠与 `DisplayEnemyTrainerTextAndStartBattle` 类型分流逻辑） |
> | **前置知识** | 第 2–4 课 Game Boy 64 KiB 内存地图（WRAM `0xC000–0xDFFF`）、SameBoy 调试器基础，以及 C 语言联合体（`union`）、大端字节序（Big-Endian）与状态机概念 |
> | **资料溯源与严谨度标注** | 基于本集原视频元数据与对应核心逆向技术原理编写，原样本逐帧细节与偏移请对照原视频；本课涉及的 WRAM 符号与地址（`wEnemyMonUnmodifiedSpecial`、`wEngagedTrainerClass`、`DisplayEnemyTrainerTextAndStartBattle`、`OPP_ID_OFFSET = 200`）核对自 `pret/pokered` 开源反汇编仓库及原视频简介勘误说明，文内教学模拟代码与输出均已在本地完整运行验证 |

---

## 本节学习目标

学完本课，你将能够：

1. 用安全漏洞分析的语言，完整拆解游戏史上最著名的 **梦幻 Bug（Mew Glitch / Long-Range Trainer Glitch）** 背后由 **状态机中断残留 → WRAM 联合体内存复用 → 单字节阈值类型混淆** 构成的完整三段式漏洞链。
2. 理解 Game Boy 仅有 `8 KiB` 工作内存（WRAM）的硬件约束如何迫使开发者大量使用无标签联合体（`UNION`），并能精确画出 **`0xCD2C–0xCD2D`** 在战斗模式（16 位大端序 `wEnemyMonUnmodifiedSpecial`）与大世界模式（8 位 `wEngagedTrainerClass`）下的双重视角内存布局。
3. 解释为什么 17 级呆呆兽的特攻/特防值 `21`（`0x0015`）会恰好召唤出图鉴号为 `#151` 的梦幻，厘清第一世代 **内部物种索引号（Internal Index Number）** 与 **全国图鉴编号（Pokédex Number）** 的本质区别。
4. 掌握 `DisplayEnemyTrainerTextAndStartBattle` 利用分界魔数 **`200`（`0xC8`）** 区分训练家战斗与野生宝可梦遭遇战的分支逻辑，并能编写本地 Python 模拟器复现与修改遇敌结果。
5. 将本课经典案例抽象迁移至现代软件安全工程，识别并防范无标签联合体别名、跨场景脏状态残留与魔数重载导致的类型混淆漏洞。

---

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **Long-Range Trainer Glitch** | 长距离训练家漏洞 | 梦幻 Bug 的学名（又称 Trainer-Fly Glitch）：利用训练家刚滚入屏幕边缘的瞬间打开 Start 菜单飞翔逃逸，打断正常战斗状态机 |
| **State Machine Race** | 状态机竞态 / 时序打断 | 玩家按键输入（Start 菜单）与大世界 NPC 视线检测在同帧调度时序上的偏差，导致脚本状态停留在“半触发”悬空态 |
| **Pending Map Script** | 挂起的地图脚本 | 8 号道路的地图脚本指针停留在“准备触发训练家遭遇战”阶段，且在玩家飞翔切换地图时未被清空 |
| **Memory Aliasing (UNION)** | 内存别名 / 联合体复用 | 在 `8 KiB` WRAM 极限空间下，互不同时运行的模块共享同一段物理内存地址（如同 C 语言的 `union`） |
| **`wEnemyMonUnmodifiedSpecial`** | 敌方宝可梦未修正特殊值 | 战斗中存储敌方 Special 能力值的 16 位大端序变量，占用美版 WRAM 地址 `0xCD2C`（高字节）与 `0xCD2D`（低字节） |
| **`wEngagedTrainerClass`** | 已接敌训练家类别 | 大世界遭遇训练家时存储对手类别 ID 的 1 字节变量，物理地址恰好与上述 Special 值的低字节重叠在 **`0xCD2D`** |
| **Big-Endian (16-bit)** | 16 位大端字节序 | 高位字节存低地址、低位字节存高地址；因此十进制 `21`（`0x0015`）存为 `0xCD2C = 0x00`、`0xCD2D = 0x15` |
| **Type Confusion** | 类型混淆 | 同一块内存由上下文 A 按“能力值整数”写入，却被上下文 B 按“训练家/宝可梦 ID”读取并执行截然不同的分支逻辑 |
| **Sentinel Threshold (`200`)** | 魔数分界阈值 | 遇敌分发逻辑将单个字节按 `>= 200`（`0xC8`）划分为训练家、`< 200` 划分为野生宝可梦的设计约定 |
| **Internal Index Number** | 内部物种索引号 | 第一世代宝可梦引擎底层使用的开发期编号（梦幻为 `0x15 = 21`），与面向玩家的全国图鉴号（梦幻为 `#151`）并不相同 |
| **`pret/pokered`** | 《宝可梦红》开源反汇编项目 | 社区将美版《宝可梦红/蓝》完整逆向还原为可逐字节重新编译的 RGBDS 汇编源码仓库，是白盒对照研究的权威参考 |
| **Vulnerability Chaining** | 漏洞串联 / 复合利用链 | 将多个单独看似无害的微小缺陷首尾拼接，最终触发完全超出开发者预期的强力非预期行为 |

---

## 一、从童年都市传说到漏洞链模型：梦幻 Bug 究竟是什么？

在 1996 年发售的 Game Boy《宝可梦红/蓝》中，**梦幻（Mew，图鉴 `#151`）** 原本是一只无法通过正常通关流程获得的隐藏幻之宝可梦——当年玩家只能通过任天堂线下活动用特殊卡带分发获取。这催生了无数“推开圣安奴号旁边卡车就能抓梦幻”的童年谣言。

直到多年以后，玩家社区与逆向工程师在没有任何官方源码的情况下，真正在原版卡带上发现了一条**不借助任何金手指、纯靠游戏内操作即可捕获正版梦幻**的神奇路径——这就是著名的 **长距离训练家漏洞（Long-Range Trainer Glitch）**，也就是本课由 **stacksmashing** 带队拆解的 **Mew Glitch（梦幻 Bug）**。

> [!NOTE]
> **关于本集选择的 8 号道路路线**
> 原视频作者 stacksmashing 在视频简介中特别说明：游戏中其实存在更早到达、更省时的触发点（例如华蓝市北侧金珠桥西边的训练家）；本集刻意选用 **8 号道路（Route 8）** 地下通道出口处的赌徒（Gambler）训练家，是因为据社区历史考证，这是人类最早发现并公开的原始版梦幻 Bug 触发路线。两者底层内存机理**完全一致**。

站在安全研究员与逆向工程师的视角看，梦幻 Bug 之所以堪称教科书级经典，是因为它**不是单一的编码失误**，而是一条严丝合缝的 **三环漏洞串联（3-Stage Vulnerability Chain）**：

```mermaid
flowchart TD
    S0["正常游戏：来到 8 号道路地下通道出口"] --> S1["第一环：状态机时序打断"]
    S1 --> D1["迈出一步让长距离赌徒刚进视口，同帧按 Start 并飞翔离开"]
    D1 --> E1["残留状态：8 号道路地图脚本挂起，且 Start 菜单被临时锁死"]
    E1 --> S2["第二环：WRAM 联合体内存污染"]
    S2 --> D2["前往 25 号道路对战短裤小子，其 17 级呆呆兽 Special 为 21 (0x0015)"]
    D2 --> E2["16位大端写入 0xCD2C..0xCD2D，低字节 0x15 覆写 wEngagedTrainerClass，并解锁菜单"]
    E2 --> S3["第三环：单字节阈值类型混淆"]
    S3 --> D3["飞回紫苑镇并步行重返 8 号道路，挂起脚本立刻执行"]
    D3 --> E3["读取 0xCD2D = 0x15 (21 < 200)，按野生宝可梦内部索引 0x15 刷出 7 级梦幻"]
```

如果把这三个环节拆开单独看，每一个似乎都不是致命故障；但当玩家像拼装多米诺骨牌一样把它们串成闭环时，整个遇敌引擎就会把敌方呆呆兽的“属性数值”当成“野生宝可梦编号”直接执行！接下来我们逐环深入底层状态机与 WRAM 内存细节。

---

## 二、第一环：视口边缘竞态与“未清理的状态机”

### 2.1 为什么只有“长距离训练家”能让你抢按出 Start 菜单？

在正常游玩时，只要你走进任何训练家的视线范围，画面会瞬间卡住、训练家头顶弹出感叹号 `!`、伴随音乐向你走来并强制进入对战——你根本来不及按下 `Start` 键打开菜单。那为什么 8 号道路地下通道下方那位赌徒（或者金珠桥西边的训练家）例外呢？

秘密藏在 Game Boy **`160 × 144` 像素屏幕视口** 与 **大世界主循环（Overworld Loop）的帧调度顺序** 里：

1. **普通近距离训练家**：早已在你的屏幕可视区域内，其精灵对象（Sprite）处于活跃状态；当你走入其视野格子的那一刻，引擎立刻执行视线判定并直接接管输入控制权。
2. **长距离训练家（恰好位于视口最边缘的视野格子）**：
   - 在你迈出那关键一步之前，该训练家还**在屏幕之外**（处于屏幕下方边缘外侧，尚未进入当前视口渲染区）；
   - 当你向下迈出一步并停下的那一帧，地图滚动刚刚把该训练家拉入屏幕最底行，同时你刚好站进了他最长视距的末端格子；
   - 在这一特定帧的执行流水线中，游戏主循环**先处理了玩家的 `Start` 按键输入检测**（弹出主菜单），而把新入屏 NPC 的视线检测延后到了菜单关闭之后的下一帧！

### 2.2 飞翔逃逸：制造“悬空的地图脚本状态”

抢开 `Start` 菜单只是开胃菜，真正的“状态机撕裂”发生在你从菜单里选择 **飞翔（Fly）**（或瞬间移动 Teleport）飞往华蓝市的那一瞬间：

```mermaid
stateDiagram-v2
    [*] --> OverworldIdle: 正常大世界移动
    OverworldIdle --> MenuOpened: 视口边缘同帧抢按 Start
    MenuOpened --> FlyQueued: 选择飞翔(Fly)并关闭菜单
    FlyQueued --> PendingEncounter: 飞翔前瞬间训练家感叹号触发，写挂起脚本与菜单锁
    PendingEncounter --> WarpedAway: 飞翔动画强行切图至华蓝市，但未重置原地图挂起状态
    WarpedAway --> MenuUnlocked: 击败任意另一名走过来的训练家，恢复菜单锁
    MenuUnlocked --> TriggeredOnReturn: 步入 8 号道路，立刻执行残留的挂起脚本
    TriggeredOnReturn --> [*]: 消费挂起脚本并进入异常遭遇战
```

仔细品味 `PendingEncounter --> WarpedAway` 这一步——在软件安全与并发系统分析中，这是一个极为经典的 **未完成状态转换残留（Interrupted / Dirty State Transition）**：

- 菜单刚收起、飞翔传送尚未正式切离 8 号道路的极短间隙，赌徒训练家头顶依然冒出了感叹号 `!`！
- 此时引擎已经把 **8 号道路的地图脚本状态** 推进到了待触发训练家对话与开战的步骤（对应 `pret/pokered` 中的 **`DisplayEnemyTrainerTextAndStartBattle`** 调用链），并且置位了“正在触发训练家交互”的辅助标志（因此当你飞到华蓝市后，会惊奇地发现 `Start` 键失灵、菜单彻底打不开了，甚至按键交互都处于半锁死状态）。
- **致命遗漏**：飞翔（Fly）的切图逻辑没有预料到“玩家竟然能在训练家触发流程中间切走地图”，于是它**没有清空 8 号道路已挂起的遇敌脚本状态**！
- 为了让 `Start` 键恢复正常（否则你连飞回紫苑镇都做不到），玩家必须在外面先正常打完**另一场训练家战斗**——让那场正常战斗的“战后收尾函数”顺手把全局输入/菜单锁清零。

> [!WARNING]
> **避坑指南：第二场训练家战斗绝对不能“贴脸直接对话”！**
> 许多复现梦幻 Bug 的初学者在飞到华蓝市、北上 25 号道路找短裤小子时，习惯直接走到他正前方紧贴着按 A 键对话，结果游戏画面直接**彻底卡死（Soft-Lock）**！
> 原因在于：前一次逃逸留下的 NPC 移动/交互脚本期待对方训练家至少向前走 **1 步** 来走完“视线发现 → 走近玩家 → 对话开战 → 战后解锁”的完整状态机。如果玩家紧贴着他导致步数为 0，NPC 寻路步进状态机将陷入死循环！因此必须站在离短裤小子至少隔 1 格的视线范围内，让他主动走过来触发战斗。

---

## 三、第二环：8 KiB WRAM 极限压缩下的 `UNION` 内存复用

现在问题来了：就算我们重返 8 号道路时会触发之前挂起的 `DisplayEnemyTrainerTextAndStartBattle`，那里面记录的难道不应该是当初那个赌徒训练家吗？怎么会凭空变成一只野生的梦幻？

答案正是本课最精彩的硬件与底层内存逆向知识点：**Game Boy 的极限内存复用（WRAM `UNION` Aliasing）**！

### 3.1 硬件倒逼设计：8 KiB 装下整个世界的代价

回忆第 2 课学过的 Game Boy 内存地图：主机内部可供程序自由读写的 **WRAM（工作内存，地址 `0xC000–0xDFFF`）总共只有 `8,192` 字节（8 KiB）**——还不如今天网页上随便一张表情包大！

为了在这区区 8 KiB 里同时塞进地图瓦片缓冲、背包物品、六只队伍宝可梦、NPC 坐标、音频驱动以及复杂的回合制战斗计算器，第一世代程序员采用了嵌入式开发中最激进的省内存手段——**跨子系统内存重叠（Overlay / Union）**：

> 设计师心想：“玩家不可能**同时**在大世界走路又**同时**在战斗界面打架吧？那干脆让大世界专用的临时变量，和战斗专用的临时变量，共用同一段 WRAM 物理地址！”

在社区开源反汇编仓库 `pret/pokered` 的 `ram/wram.asm` 中，这种共享布局直接用 RGBDS 汇编器的 **`UNION` / `NEXTU` / `ENDU`** 伪指令显式表达出来。用我们熟悉的 C 语言翻译，它的底层数据结构等价于下面这个 **无标签联合体（Untagged Union）**：

```c
#include <stdint.h>

/* 等价 C 语言模型：展示《宝可梦红》WRAM 0xCD2C - 0xCD2E 的无标签联合体复用 */
typedef union {
    /* 视角 A：战斗模式（Battle Context）下的敌方宝可梦未修正 Special 能力值 */
    struct {
        uint8_t special_hi;  /* 位于 0xCD2C：16 位大端序的高字节（0x00） */
        uint8_t special_lo;  /* 位于 0xCD2D：16 位大端序的低字节（0x15 = 21） */
        uint8_t _unused_pad; /* 位于 0xCD2E */
    } battle_enemy_special;

    /* 视角 B：大世界/训练家触发模式（Overworld Context）下的接敌信息 */
    struct {
        uint8_t _prev_byte;            /* 位于 0xCD2C */
        uint8_t engaged_trainer_class; /* 位于 0xCD2D：wEngagedTrainerClass（共享同一字节！） */
        uint8_t engaged_trainer_set;   /* 位于 0xCD2E：wEngagedTrainerSet（训练家队伍编号） */
    } overworld_trainer;
} WramCD2CUnion;
```

### 3.2 精确到字节的 WRAM 碰撞解剖图（`0xCD2C–0xCD2E`）

请盯紧下面这张 ASCII 内存解剖图——原视频作者 stacksmashing 在视频简介中专门对视频 **`7:55`** 处的画面做了极其清晰的补充勘误，说的正是这 2 个字节的关系：

```text
WRAM 物理地址      |    0xCD2C     |    0xCD2D     |    0xCD2E     |
-------------------+---------------+---------------+---------------+
【阶段 1：逃逸后】  |     0x00      |  0xD9 (217)   |     0x01      |
大世界视角解读：    |   (其它变量)   | 赌徒(200+17)  |  赌徒队伍 #1   |
-------------------+---------------+---------------+---------------+
【阶段 2：战呆呆兽】|     0x00      |  0x15 (21)    |   (战斗写入)   |
战斗视角写入：      | <--- wEnemyMonUnmodifiedSpecial (u16 BE) ---> |
                    |  高字节 = 0x00 |  低字节 = 0x15  (十进制 = 21) |
-------------------+---------------+---------------+---------------+
【阶段 3：回 8 号路】|     0x00      |  0x15 (21)    |   (残留数值)   |
大世界视角误读：    |   (忽略)      | wEngagedTrainerClass = 0x15!  |
                    |               | ★ 21 < 200 -> 野生宝可梦 0x15! |
-------------------+---------------+---------------+---------------+
```

看清这出“狸猫换太子”的好戏了吗？

1. 玩家在 25 号道路挑战那名带着 **17 级呆呆兽（Slowpoke）** 的短裤小子（Youngster）；
2. 战斗加载敌方呆呆兽面板时，引擎计算出这只 17 级呆呆兽的 **Special（特殊）能力值恰好是十进制 `21`**，即 16 位十六进制 **`0x0015`**；
3. Game Boy 的《宝可梦红》以 **大端字节序（Big-Endian）** 保存 16 位能力值，因此：
   - 高字节 `0x00` 写入 **`0xCD2C`**；
   - 低字节 **`0x15`** 写入 **`0xCD2D`**！
4. 当战斗结束、玩家胜利返回大世界时，系统把 `Start` 菜单锁清除了，**却根本没有去清理（或恢复）`0xCD2D` 这个被战斗数据覆盖掉的共享字节**！于是 `0xCD2D` 里静静躺着的，不再是 8 号道路赌徒的编号，而是刚刚那只呆呆兽 Special 能力值的低字节 **`0x15`**！

> [!TIP]
> **逆向视角衔接：从 Game Boy `UNION` 看懂现代 C/C++ 的类型混淆与 UAF**
> 别小看这 1 个字节的重叠——它和现代浏览器（V8/SpiderMonkey）、操作系统内核里价值数十万美元的 **Type Confusion（类型混淆）** 和 **Use-After-Free（释放后重用）** 漏洞在底层数学模型上是**完全同构**的：
> - **UAF / 堆块复用**：对象 A（大世界训练家结构）逻辑上失效却被挂起的指针（8 号道路残留脚本）继续持有，期间同一块内存被分配给对象 B（敌方宝可梦属性结构）写入了攻击者可控的数据（Special 数值），最后旧指针重新解引用把 B 的数据当 A 解析；
> - 在逆向大型闭源固件或协议栈时，如果你发现某块全局静态缓冲在静态反编译（IDA / Ghidra）里被多个不相关函数按不同结构体读写，一定要立刻高亮检查——**跨状态机的生命周期隔离失效**往往是高危逻辑漏洞的温床！

---

## 四、第三环：单字节阈值分发（`200`）与第一世代内部索引表

### 4.1 `DisplayEnemyTrainerTextAndStartBattle` 的单字节多态分流

击败短裤小子后，菜单锁已经解除。玩家从华蓝市飞回紫苑镇（Lavender Town），往西一步踏入 **8 号道路**。

刚一过图，8 号道路一直挂起未执行的地图脚本瞬间激活，首先弹出一个暂停的 Start 菜单（按 B 键关闭后），引擎立即跳进 **`DisplayEnemyTrainerTextAndStartBattle`** 例程。它从 **`0xCD2D`（`wEngagedTrainerClass`）** 取出字节 `0x15`（十进制 `21`），并将其交给遇敌类型分发逻辑（对应 `pret/pokered` 中以 `OPP_ID_OFFSET = 200` 为界限的经典判断）。

下面这段符合 Game Boy **Sharp LR35902 (SM83)** 语法的教学重构汇编，清晰展示了这条单字节分支判断（注：真实 ROM 的精确偏移与跨 Bank 封装细节因版本而异，具体请对照原视频与 `pret/pokered`）：

```asm
; =============================================================================
; 教学重构：Game Boy SM83 汇编 —— 单字节阈值分流（OPP_ID_OFFSET = 200）
; 演示 DisplayEnemyTrainerTextAndStartBattle 之后遇敌分发器的核心逻辑
; =============================================================================
DEF OPP_ID_OFFSET EQU 200               ; 分界魔数：十进制 200（十六进制 0xC8）

DispatchPendingEncounter:
    ld   a, [$CD2D]                     ; 从 WRAM 0xCD2D 读取 wEngagedTrainerClass 到寄存器 A
                                        ; 正常赌徒为 217 (0xD9)；被呆呆兽覆盖后为 21 (0x15)
    ld   [wCurOpponent], a              ; 将该值写入当前对手槽位变量 wCurOpponent
    cp   OPP_ID_OFFSET                  ; 计算 A - 200（仅影响标志位，不修改 A）
                                        ; 若 A >= 200，无借位 -> Carry Flag (C) = 0
                                        ; 若 A <  200，产生借位 -> Carry Flag (C) = 1
    jr   nc, .startTrainerBattle        ; 若 C == 0（即 A >= 200），跳转启动训练家战斗

.startWildPokemonBattle:                ; 否则 A < 200：直接走野生宝可梦遭遇分支！
    ld   [wCurPartySpecies], a          ; 把 A（0x15）直接当作野生宝可梦“内部索引号”
    ; 注：野生宝可梦等级读取自敌方攻击力阶段修饰寄存器（默认阶段 7 -> 7 级梦幻）
    call InitWildBattle                 ; 启动野生宝可梦战斗 -> 画面闪黑，7 级梦幻现身！
    ret

.startTrainerBattle:                    ; A >= 200 分支：启动训练家战斗
    sub  OPP_ID_OFFSET                  ; A = A - 200，还原真实训练家类别索引（如 217-200=17 赌徒）
    ld   [wTrainerClass], a             ; 保存训练家类别号并加载对应训练家队伍
    call InitTrainerBattle              ; 启动训练家对战
    ret
```

这就是原视频作者简介里一针见血指出的核心规则：
- 若 `0xCD2D` 处的值 **`>= 200`（`0xC8`）**：引擎判定遭遇**训练家**；
- 若 `0xCD2D` 处的值 **`< 200`（`0xC8`）**：引擎判定遭遇**野生宝可梦**，且直接将该字节当作宝可梦的 **内部物种 ID**！

### 4.2 为什么 `0x15`（21）是梦幻，而不是全国图鉴 `#151`？

很多初学者第一次看这里都会疑惑：“梦幻不是关都图鉴最后一只 **`#151`** 吗？为什么 `21`（`0x15`）会刷出梦幻？”

这涉及第一世代 ROM 逆向中一个极容易踩坑的常识：**内部物种索引号（Internal Index Number） ≠ 全国图鉴号（Pokédex Number）**！

在 1990–1996 年漫长的开发周期中，Game Freak 是一边设计新宝可梦一边往内部数组里填坑的（第一只被写进游戏的是 `0x01` 钻角犀兽 Rhydon，中间还删掉了很多废案留下了 39 个被称为 **MissingNo.** 的空槽位！）。直到游戏快发售前，为了方便玩家浏览图鉴，程序才额外建了一张查表数组 **`PokedexOrder`**，把杂乱的内部索引重新映射成整齐的 `#001` 妙蛙种子到 `#151` 梦幻。

而传说中程序员森本茂树在游戏发片前最后一刻，把 **梦幻（Mew）** 悄悄塞进了原本空着的内部索引 **`0x15`（十进制 `21`）** 槽位里！看看下面几只代表宝可梦的对照表就能一目了然：

| 宝可梦名称 | 内部物种索引（十进制 / 十六进制） | 全国图鉴号（Pokédex #） | 逆向/历史备注 |
| :--- | :---: | :---: | :--- |
| **钻角犀兽（Rhydon）** | `1` / `0x01` | `#112` | 第一世代最早设计并写入引擎的宝可梦 |
| **梦幻（Mew）** | **`21` / `0x15`** | **`#151`** | 临近发售插入的隐藏槽位，正好对应呆呆兽 Special = `21` |
| **皮卡丘（Pikachu）** | `84` / `0x54` | `#025` | 若让敌方 Special 为 `84`，即可召唤野生皮卡丘 |
| **妙蛙种子（Bulbasaur）** | `153` / `0x99` | `#001` | 图鉴排第 1，但内部编号却排到了 `0x99` |
| **MissingNo.（典型槽位）** | `31` / `0x1F` 等 39 个空位 | **`#000`** | 图鉴号映射为 `0`，正是下一课“物品翻倍越界写”的罪魁祸首！ |

### 4.3 在 SameBoy 调试器中亲眼捕获 `0xCD2C–0xCD2D` 覆写瞬间

如果你拥有自己从合法正版卡带备份的《宝可梦红》ROM，想用 **SameBoy** 模拟器亲手复现原视频里 stacksmashing 的动态内存观察（原视频还提到了辅助存档补丁工具 `ghidraninja/pokemon-stuff` 用来快速跳到对应进度），在 SameBoy 调试器控制台中只需以下几条简洁命令：

```text
# 1. 查看逃离 8 号道路赌徒后 0xCD2C..0xCD2E 的初始字节
examine/4 0xCD2C
# 预期看到 0xCD2D 存着赌徒对应的训练家编码（>= 0xC8）

# 2. 在 0xCD2D 下硬件写入观察点（Write Watchpoint），捕捉谁改写了它！
watch/w 0xCD2D

# 3. 正常继续运行，进入 25 号道路短裤小子战斗 -> 呆呆兽出场瞬间断点立刻触发！
# 此时查看 0xCD2C..0xCD2D：
examine/2 0xCD2C
# 观察到大端序 16 位值：00 15（即十进制 21，低字节 0x15 精准覆盖 0xCD2D！）

# 4. 取消 1 号观察点（不带参数直接执行 unwatch 可清空全部）并改为读取观察点，飞回紫苑镇步入 8 号道路验证 DisplayEnemyTrainerTextAndStartBattle 读取 0xCD2D
unwatch 1
watch/r 0xCD2D
```

> [!WARNING]
> **常见坑点排查清单（字节序与跨 256 截断陷阱）**
> 1. **误把大端序当成小端序**：x86/ARM 玩家习惯了小端序（Little-Endian），容易误以为 `0x0015` 会把 `0x15` 存在低地址 `0xCD2C`、把 `0x00` 存在 `0xCD2D`——注意 Game Boy 的 SM83 CPU 虽然指令立即数采用小端序，但《宝可梦红》的宝可梦 16 位能力值表在软件层面**显式采用了大端序存储**，因此低字节 `0x15` 才落在 `0xCD2D`！
> 2. **如果对手宝可梦的 Special 超过 `255`（例如 `277 = 0x0115`）会怎样？** 因为 `wEngagedTrainerClass` 只读取 **`0xCD2D` 这 1 个低字节**，高字节 `0xCD2C` 中的 `0x01` 会被完全忽略！因此 `Special = 277`（`256 + 21`）取模 256 后低字节依然是 `0x15`，同样会召唤出梦幻！
> 3. **为什么还可以把梦幻压成 1 级？** 野生遇敌读取的等级来源于战斗中敌方攻击力阶段（初始为 `7` 级，对应无升降状态）；若在对战呆呆兽时对其使用 6 次“叫声（Growl）”将其攻击阶段降到最低档 `1`，重返 8 号道路就会刷出 **1 级梦幻**（甚至还能借此触发经验值下溢瞬间升至 100 级——又是一个经典的无符号整数下溢连锁反应！）。

---

## 五、动手复现与安全工程反思：本地 Python 模拟器与漏洞修复

为了让你无需准备游戏卡带也能亲手验证整条三环漏洞链，下面给出一个完整可运行的独立 Python 教学模拟器 `mew_glitch_sim.py`。它完整构建了 `8 KiB` WRAM 数组、`0xCD2C–0xCD2D` 联合体重叠写入以及 `OPP_ID_OFFSET = 200` 分流逻辑。

### 5.1 完整可运行代码（`mew_glitch_sim.py`）

```python
#!/usr/bin/env python3
"""
Game Boy《宝可梦红》梦幻 Bug（Long-Range Trainer / Mew Glitch）教学模拟器
演示：状态机中断残留 + WRAM 联合体内存复用（0xCD2C-0xCD2D）+ 魔数阈值类型混淆
"""

from dataclasses import dataclass

# 第一世代 WRAM 关键地址（基于 pret/pokered 美版红蓝典型布局）
WRAM_BASE = 0xC000
WRAM_SIZE = 0x2000  # 8 KiB (0xC000 - 0xDFFF)

ADDR_ENEMY_SPECIAL_HI = 0xCD2C  # wEnemyMonUnmodifiedSpecial 高字节（16位大端序）
ADDR_ENEMY_SPECIAL_LO = 0xCD2D  # wEnemyMonUnmodifiedSpecial 低字节 <== 与下方复用同一物理字节！
ADDR_ENGAGED_TRAINER  = 0xCD2D  # wEngagedTrainerClass（大世界接敌训练家类别）
ADDR_ENGAGED_SET      = 0xCD2E  # wEngagedTrainerSet（训练家队伍索引）

# 遇敌类型分界魔数（OPP_ID_OFFSET = 200）
OPP_ID_OFFSET = 200

# 节选第一世代“内部物种索引号（Internal Index）”映射表（注意：不同于全国图鉴号！）
INTERNAL_SPECIES_TABLE = {
    0x15: "Mew (梦幻, 图鉴 #151)",
    0x54: "Pikachu (皮卡丘, 图鉴 #025)",
    0x99: "Bulbasaur (妙蛙种子, 图鉴 #001)",
    0xB0: "Charmander (小火龙, 图鉴 #004)",
}

# 节选训练家类别表（实际存储值 = 200 + 类别号）
TRAINER_CLASS_TABLE = {
    1:  "Youngster (短裤小子)",
    17: "Gambler (赌徒)",
}


@dataclass
class MapScriptState:
    cur_map: str = "Route 8"
    # 记录各张地图的脚本状态：0=正常探索，1=挂起待触发 DisplayEnemyTrainerTextAndStartBattle
    route8_script: int = 0
    start_menu_locked: bool = False


class GameBoyMewLab:
    def __init__(self) -> None:
        # 分配 8 KiB WRAM 并清零
        self.wram = bytearray(WRAM_SIZE)
        self.state = MapScriptState()

    def write_u8(self, addr: int, val: int) -> None:
        self.wram[addr - WRAM_BASE] = val & 0xFF

    def read_u8(self, addr: int) -> int:
        return self.wram[addr - WRAM_BASE]

    def write_be16(self, addr: int, val: int) -> None:
        # 大端序写入 16 位整数：高字节放低地址，低字节放高地址
        self.write_u8(addr, (val >> 8) & 0xFF)
        self.write_u8(addr + 1, val & 0xFF)

    def read_be16(self, addr: int) -> int:
        return (self.read_u8(addr) << 8) | self.read_u8(addr + 1)

    def dump_union_bytes(self, label: str) -> None:
        hi = self.read_u8(ADDR_ENEMY_SPECIAL_HI)
        lo = self.read_u8(ADDR_ENEMY_SPECIAL_LO)
        be16 = self.read_be16(ADDR_ENEMY_SPECIAL_HI)
        print(
            f"[WRAM 快照 | {label}] "
            f"0xCD2C=0x{hi:02X}, 0xCD2D=0x{lo:02X} | "
            f"按 Special(u16 BE) 解读 = {be16} (0x{be16:04X}) | "
            f"按 wEngagedTrainerClass(u8) 解读 = {lo} (0x{lo:02X})"
        )

    def step1_escape_long_range_trainer(self) -> None:
        print("\n=== 阶段 1：8 号道路长距离赌徒视线触发 + Start 菜单飞翔逃逸 ===")
        # 玩家按下 Start 的同一帧，赌徒进入视口；飞翔动画前引擎将赌徒信息与挂起脚本写入状态
        gambler_raw_id = OPP_ID_OFFSET + 17  # 200 + 17 = 217 (0xD9)
        self.write_u8(ADDR_ENGAGED_TRAINER, gambler_raw_id)
        self.write_u8(ADDR_ENGAGED_SET, 1)
        self.state.route8_script = 1          # 挂起：DisplayEnemyTrainerTextAndStartBattle
        self.state.start_menu_locked = True   # 未走完战后清理，Start 菜单暂时锁死
        self.state.cur_map = "Cerulean City"  # 飞翔离开 8 号道路，但未清空 route8_script！
        print("-> 主角飞往华蓝市！但 route8_script 仍残留为 1，start_menu_locked = True")
        self.dump_union_bytes("飞翔逃逸后")

    def step2_fight_youngster_slowpoke(self, enemy_special: int) -> None:
        print(f"\n=== 阶段 2：在 25 号道路对战短裤小子（呆呆兽 Special = {enemy_special}）===")
        # 战斗初始化：将敌方宝可梦 16 位大端序 Special 写入 0xCD2C..0xCD2D
        # 这直接覆盖了同一物理地址 0xCD2D 上的 wEngagedTrainerClass！
        self.write_be16(ADDR_ENEMY_SPECIAL_HI, enemy_special)
        # 战斗正常结束：训练家战后流程解除了 Start 菜单锁
        self.state.start_menu_locked = False
        print("-> 击败短裤小子！Start 菜单锁已解除，可以再次使用飞翔。")
        self.dump_union_bytes("击败呆呆兽后")

    def step3_return_to_route8_and_dispatch(self) -> None:
        print("\n=== 阶段 3：重返 8 号道路，挂起脚本触发 DisplayEnemyTrainerTextAndStartBattle ===")
        self.state.cur_map = "Route 8"
        if self.state.route8_script != 1:
            print("-> 当前地图无挂起脚本，正常探索。")
            return

        # 漏洞核心：直接读取 0xCD2D，误以为里面仍是当年赌徒的类别号！
        raw_id = self.read_u8(ADDR_ENGAGED_TRAINER)
        self.state.route8_script = 0  # 执行后消费该挂起脚本
        print(f"-> DisplayEnemyTrainerTextAndStartBattle() 读取 WRAM[0xCD2D] = {raw_id} (0x{raw_id:02X})")

        # 单字节魔数分流：>= 200 为训练家，< 200 为野生宝可梦！
        if raw_id >= OPP_ID_OFFSET:
            trainer_cls = raw_id - OPP_ID_OFFSET
            name = TRAINER_CLASS_TABLE.get(trainer_cls, f"未知训练家类别 #{trainer_cls}")
            print(f"[分发结果] {raw_id} >= 200 -> 启动训练家战斗：{name}")
        else:
            species = INTERNAL_SPECIES_TABLE.get(raw_id, f"内部索引 0x{raw_id:02X} 对应宝可梦/Glitch")
            print(f"[分发结果] {raw_id} <  200 -> 触发野生遭遇战：{species}！")


if __name__ == "__main__":
    print(">>> 实验 A：完整复现梦幻（Mew）遭遇链（Special = 21 = 0x0015）")
    lab = GameBoyMewLab()
    lab.step1_escape_long_range_trainer()
    lab.step2_fight_youngster_slowpoke(enemy_special=21)
    lab.step3_return_to_route8_and_dispatch()

    print("\n>>> 实验 B：如果敌方 Special >= 200（例如 201 = 0x00C9），会怎样？")
    lab2 = GameBoyMewLab()
    lab2.step1_escape_long_range_trainer()
    lab2.step2_fight_youngster_slowpoke(enemy_special=201)
    lab2.step3_return_to_route8_and_dispatch()
```

### 5.2 本地运行输出验证

在终端执行 `python3 mew_glitch_sim.py`，观察实验 A（`Special = 21` 召唤野生梦幻）与实验 B（`Special = 201 >= 200` 触发训练家战斗）的清晰对照输出：

```text
>>> 实验 A：完整复现梦幻（Mew）遭遇链（Special = 21 = 0x0015）

=== 阶段 1：8 号道路长距离赌徒视线触发 + Start 菜单飞翔逃逸 ===
-> 主角飞往华蓝市！但 route8_script 仍残留为 1，start_menu_locked = True
[WRAM 快照 | 飞翔逃逸后] 0xCD2C=0x00, 0xCD2D=0xD9 | 按 Special(u16 BE) 解读 = 217 (0x00D9) | 按 wEngagedTrainerClass(u8) 解读 = 217 (0xD9)

=== 阶段 2：在 25 号道路对战短裤小子（呆呆兽 Special = 21）===
-> 击败短裤小子！Start 菜单锁已解除，可以再次使用飞翔。
[WRAM 快照 | 击败呆呆兽后] 0xCD2C=0x00, 0xCD2D=0x15 | 按 Special(u16 BE) 解读 = 21 (0x0015) | 按 wEngagedTrainerClass(u8) 解读 = 21 (0x15)

=== 阶段 3：重返 8 号道路，挂起脚本触发 DisplayEnemyTrainerTextAndStartBattle ===
-> DisplayEnemyTrainerTextAndStartBattle() 读取 WRAM[0xCD2D] = 21 (0x15)
[分发结果] 21 <  200 -> 触发野生遭遇战：Mew (梦幻, 图鉴 #151)！

>>> 实验 B：如果敌方 Special >= 200（例如 201 = 0x00C9），会怎样？

=== 阶段 1：8 号道路长距离赌徒视线触发 + Start 菜单飞翔逃逸 ===
-> 主角飞往华蓝市！但 route8_script 仍残留为 1，start_menu_locked = True
[WRAM 快照 | 飞翔逃逸后] 0xCD2C=0x00, 0xCD2D=0xD9 | 按 Special(u16 BE) 解读 = 217 (0x00D9) | 按 wEngagedTrainerClass(u8) 解读 = 217 (0xD9)

=== 阶段 2：在 25 号道路对战短裤小子（呆呆兽 Special = 201）===
-> 击败短裤小子！Start 菜单锁已解除，可以再次使用飞翔。
[WRAM 快照 | 击败呆呆兽后] 0xCD2C=0x00, 0xCD2D=0xC9 | 按 Special(u16 BE) 解读 = 201 (0x00C9) | 按 wEngagedTrainerClass(u8) 解读 = 201 (0xC9)

=== 阶段 3：重返 8 号道路，挂起脚本触发 DisplayEnemyTrainerTextAndStartBattle ===
-> DisplayEnemyTrainerTextAndStartBattle() 读取 WRAM[0xCD2D] = 201 (0xC9)
[分发结果] 201 >= 200 -> 启动训练家战斗：Youngster (短裤小子)
```

### 5.3 安全软件工程与蓝队防御视角：如何彻底根除这类 Bug？

站在大学计算机安全课程与现代嵌入式/服务端工程加固的视角审视，梦幻 Bug 给我们留下了三条极其珍贵的架构防线：

| 漏洞环节 | 本课底层根因 | 现代安全等价缺陷 | 工程加固与安全修复方案 |
| :--- | :--- | :--- | :--- |
| **第一环：状态机竞态** | 飞翔切图未清空原地图挂起脚本与输入锁 | 状态机跨阶段残留（Dirty State / Auth Bypass） | 在任何场景切换入口（Warp/Fly/Reconnect）强制执行统一 **`ResetTransientState()`** 清理不变量，并确保交互锁定与检测在同一原子帧完成 |
| **第二环：内存别名复用** | 无标签 `UNION` 让战斗与大世界盲写 `0xCD2D` | **CWE-843（类型混淆）** / 无标签联合体误读 | 内存极度受限时使用 **带判别标签的联合体（Tagged Union，如 Rust `enum`）**，并在每次切换上下文时显式清零（Zeroize）共享缓冲区 |
| **第三环：魔数阈值重载** | 单字节用 `>= 200` / `< 200` 混装两种完全不同的实体 ID | 魔数重载导致隐式类型降级 | 严禁把“实体类型”和“实体编号”硬编码塞进单一整数区间；拆分为独立的 `(EncounterKind, EntityId)` 强类型字段，且在 `DisplayEnemyTrainerTextAndStartBattle` 入口断言 `EncounterKind == TRAINER` |

> [!TIP]
> **逆向视角衔接：学会识别“漏洞链思维（Vulnerability Chaining）”**
> 在真实软件代码审计与蓝队威胁建模中，不要轻易对低危缺陷说“这只是个无害小问题”。在梦幻 Bug 里：
> 1. “飞翔不清空原地图挂起脚本”单独看顶多是个状态小毛病；
> 2. “WRAM 复用 `0xCD2D`”在正常游玩下完全合法且省下了宝贵 RAM；
> 3. “用 `< 200` 分流野生与训练家”本身也是当年常见的省字节技巧。
>
> 但**三个看似“合理或低危”的设计碰到一起，就构成了从用户输入（挑选对手 Special 值）直达底层任意物种生成（Arbitrary Encounter）的完整控制链**！下一课我们将跟随 LiveOverflow，继续用同样的硬核动态调试与 GhidraBoy 静态反汇编组合拳，把 MissingNo. 翻倍背包第 6 格物品的越界写入链也查个水落石出！

---

## 课后动手小练习

### 练习 1：定向定制任意宝可梦与高数值回绕推演

假设在完成 8 号道路赌徒飞翔逃逸后，你在第二场战斗中面对的不是呆呆兽，而是两只不同特攻面板的敌方宝可梦：
1. 宝可梦甲的 Special 能力值为十进制 **`84`**；
2. 宝可梦乙的 Special 能力值为十进制 **`277`**（注意大于 255！）。

请分别写出写入 `0xCD2C` 与 `0xCD2D` 的十六进制字节值，并预测重返 8 号道路时会触发什么遭遇结果？（提示：参考本课内部物种索引表：`0x15` = 梦幻、`0x54` = 皮卡丘）。

<details>
<summary>点击查看参考答案与解析</summary>

由于 `wEnemyMonUnmodifiedSpecial` 采用 **16 位大端字节序**存储在 `0xCD2C`（高字节）与 `0xCD2D`（低字节），而 `wEngagedTrainerClass` 只读取 **`0xCD2D`** 处的低字节：

1. **宝可梦甲（Special = `84`）**：
   - `84` 的 16 位十六进制表示为 `0x0054`；
   - 写入内存：`0xCD2C = 0x00`，`0xCD2D = 0x54`（十进制 `84`）；
   - 重返 8 号道路时：`84 < 200`，引擎将其识别为野生宝可梦内部索引 `0x54` → **遭遇野生皮卡丘（Pikachu）**！
2. **宝可梦乙（Special = `277`）**：
   - `277 = 256 + 21`，其 16 位十六进制表示为 `0x0115`；
   - 写入内存：`0xCD2C = 0x01`，`0xCD2D = 0x15`（十进制 `21`）；
   - 重返 8 号道路时：`wEngagedTrainerClass` 仅读取 `0xCD2D` 的 1 个字节，高字节 `0x01` 被截断丢弃！`21 < 200` → **依然会遭遇野生梦幻（Mew）**！

</details>

### 练习 2：为什么同样是“类型混淆”，Special = `200` 与 `199` 的后果截然不同？

查看本课第 4.1 节的 SM83 分支指令 `cp 200` 与 `jr nc, .startTrainerBattle`。请问：
1. 当 `A = 199`（`0xC7`）时，减法 `A - 200` 会让进位标志位 `C`（Carry Flag）置为 `0` 还是 `1`？程序会跳进哪个分支？
2. 当 `A = 200`（`0xC8`）时，进位标志位 `C` 是 `0` 还是 `1`？如果真的把 `200` 传进 `.startTrainerBattle` 并执行 `sub 200`，得到的 `wTrainerClass` 是多少？这在游戏里可能会引发什么异常？

<details>
<summary>点击查看参考答案与解析</summary>

1. **当 `A = 199`（`0xC7`）时**：
   - 无符号计算 `199 - 200` 需要借位，因此 SM83 处理器将进位/借位标志 **`C = 1`**；
   - `jr nc`（Jump Relative if Not Carry，无借位才跳转）**不满足条件**，继续顺序执行 `.startWildPokemonBattle`，触发内部索引 `0xC7` 的野生遭遇（在第一世代中属于空槽位/Glitch 宝可梦区域）。
2. **当 `A = 200`（`0xC8`）时**：
   - 无符号计算 `200 - 200 = 0`，没有产生借位，因此 **`C = 0`**（同时零标志 `Z = 1`）；
   - `jr nc` **条件成立**，跳转到 `.startTrainerBattle`，接着 `sub 200` 得到 **`wTrainerClass = 0`**；
   - 第一世代合法的训练家类别是从 `1`（Youngster）开始编号的！`0` 是一个无效的训练家类别索引，游戏在查训练家名称表与队伍表时会读到越界垃圾数据（俗称“Glitch Trainer”），轻则花屏错乱，重则直接卡死！

</details>

### 练习 3：为 `mew_glitch_sim.py` 打上安全加固补丁

请修改本课的 `mew_glitch_sim.py`，同时实施两项安全修复（提示：只需增加不到 15 行代码）：
1. 在飞翔切图动作中调用一个 `reset_map_transient_state()` 方法，彻底清空残留的挂起脚本与菜单锁；
2. 用显式的强类型结构（如 `encounter_kind` 枚举 + `entity_id`）替代 `0xCD2D` 联合体共享与 `>= 200` 魔数判断，并验证重返 8 号道路时不再刷出异常梦幻。

<details>
<summary>点击查看参考答案与解析</summary>

参考加固补丁（核心增量代码）：

```python
from enum import Enum

class EncounterKind(Enum):
    NONE = 0
    TRAINER = 1
    WILD_POKEMON = 2

class SafeGameBoyEngine:
    def __init__(self) -> None:
        # 修复 1：将战斗属性与大世界训练家状态彻底隔离，不再共享同一物理偏移
        self.enemy_special: int = 0
        self.pending_kind: EncounterKind = EncounterKind.NONE
        self.pending_entity_id: int = 0
        self.route8_script: int = 0
        self.start_menu_locked: bool = False

    def reset_map_transient_state(self) -> None:
        """修复 2：切图/飞翔时强制清理所有挂起的瞬态脚本与交互锁"""
        self.route8_script = 0
        self.pending_kind = EncounterKind.NONE
        self.pending_entity_id = 0
        self.start_menu_locked = False

    def fly_to(self, destination: str) -> None:
        self.reset_map_transient_state()
        print(f"[安全切图] 已飞往 {destination}，并清空所有跨地图挂起脚本与输入锁。")

    def dispatch_route8_trainer_script(self) -> None:
        if self.route8_script != 1:
            print("[安全检查] 无挂起脚本，正常探索 8 号道路。")
            return
        # 即使脚本激活，也强制断言类型必须是 TRAINER，杜绝魔数类型混淆
        assert self.pending_kind == EncounterKind.TRAINER, "非法遇敌类型！"
```

可以看到，只要在**状态机清理**与**强类型隔离**两道防线中任意做好一道，整条三环漏洞链就会立刻断裂；而工业级安全设计遵循 **纵深防御（Defense in Depth）** 原则，应当把三道防线同时补齐。

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[逆向追踪《宝可梦》MissingNo. 故障：魔改 SameBoy 内存轨迹交集差分法](./04-researching-missingno-glitch-in-pokemon.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[为什么 MissingNo. 会让第 6 格物品翻倍？动态观察点、GhidraBoy…](./06-why-missingno-multiplies-items.md)

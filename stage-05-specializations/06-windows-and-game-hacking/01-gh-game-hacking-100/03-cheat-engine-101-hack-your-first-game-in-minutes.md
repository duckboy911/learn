# Cheat Engine 101：首个进程内存扫描与数值锁定实战（Cheat Engine 101: Hack Your First Game in Minutes / GH102）

> 📍 **当前位置**：[首页](../../../README.md) › [🧭 通关向导](../../../LEARNING-PATH.md) › [阶段 5](../../README.md) › [方向目录](../README.md) › [5.6.1 游戏内存分析入门（GH 100）](./README.md) › 第 3 / 9 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [阶段 5：细分方向进阶（6 大方向全深度展开）](../../README.md) |
> | **所属课程** | [5.6.1 Guided Hacking — Game Hacking 100 入门主线](./README.md)（第 3 / 9 课） |
> | **原视频 / 课程直达** | [YouTube: Cheat Engine 101: Hack Your First Game in Minutes](https://www.youtube.com/watch?v=_THZIUELKrw&list=PLt9cUwGw6CYHfDY-vj1AFxfWCd5r9bPd4&index=3) ｜ [Guided Hacking 配套讨论帖 GH102](https://guidedhacking.com/threads/ultimate-cheat-engine-beginner-tutorial-part-1-gh102.17946/) |
> | **时长 / 章节范围** | 7:07（Game Hacking 100 入门主线 — GH102 首次扫描、地址管理与数值冻结） |
> | **前置知识** | 第 2 课 Cheat Engine 安全安装（GH101）、十进制与十六进制基础、C 语言 32 位整型变量（`int32_t`）与进程虚拟内存基本概念 |
> | **资料溯源与严谨度标注** | 基于本集原视频元数据与对应核心逆向技术原理编写，原样本逐帧细节与偏移请对照原视频；文中用于演示内存扫描收敛机制、真实值与 UI 显示副本差异及定时冻结原理的本地自编译 C 靶标与 Python 模拟器均在本地 Linux x86-64（GCC 13.3 + Python 3.12）实测验证，并结合 Windows 底层进程接口与安全架构展开分析 |

## 本节学习目标

学完本课后，你将能够：

1. 理解 Cheat Engine 附加（Attach）到目标进程时操作系统执行的权限校验与虚拟地址空间隔离机制，能够准确区分“应用窗口列表”与“进程列表”并定位正确的目标进程。
2. 掌握 **首次扫描（First Scan）→ 改变状态 → 再次扫描（Next Scan）** 的集合交集收敛原理，明白为何默认 `4 Bytes` + `Exact Value` 设置能快速定位界面直显的整型数据（如单机 RPG 中的金币与生命值）。
3. 掌握地址列表（Address List）的工程化管理方式（规范填写 Description 备注、修改 Value），并从底层理解 **数值冻结（Freeze / Active）** 与 **仅允许增加（Allow Increase）** 背后的高频定时写回机制。
4. 能够在本地无害单机教学靶标上亲手复现“真实数据 vs UI 显示缓存”现象，并从防御工程与反作弊视角理解为何客户端本地内存天然不可信，以及 **服务端权威架构（Server-Authoritative Architecture）** 的核心防护逻辑。

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **Process / PID** | 进程 / 进程标识符 | 操作系统分配独立虚拟地址空间与资源的执行实例，每个运行中的进程由唯一整数 PID 标识 |
| **Virtual Address Space (VAS)** | 虚拟地址空间 | 操作系统为每个进程抽象出的独立连续内存视图，不同进程的相同虚拟地址映射到不同的物理页 |
| **Process Attach** | 附加进程 | 分析工具向操作系统申请目标进程句柄并建立跨进程读写连接的操作（Windows 底层依托 `OpenProcess`） |
| **First Scan / Next Scan** | 首次扫描 / 再次扫描 | 内存搜索的两大核心步骤：前者遍历全部可读写内存页建立候选集，后者仅在候选集内取交集快速收敛 |
| **Exact Value** | 精确值扫描 | 已知目标在界面上的确切数字时采用的等值比对模式，是最直接、收敛速度最快的扫描方式 |
| **4-Byte Integer (`int32_t`)** | 4 字节整型 | Cheat Engine 默认扫描的数据宽度，也是 C/C++ 中 `int` 在主流桌面平台的标准尺寸，范围约 ±21.47 亿 |
| **Address List** | 地址列表 | Cheat Engine 主界面下方的工作区，用于保存已定位的目标地址、自定义描述、修改数值或启用冻结 |
| **Description** | 条目描述 / 备注 | 为地址列表中的内存地址添加人类可读的语义标签（如 `Player_HP`、`Gold`），避免逆向笔记混乱 |
| **Freeze (Active Checkbox)** | 数值冻结 / 锁定 | 勾选地址前的 `Active` 复选框后，工具通过后台定时器周期性将设定值写回该内存地址以维持数值不变 |
| **Allow Increase / Allow Decrease** | 允许增加 / 允许减少 | 冻结模式的高级变体：允许数值朝单一方向合法变化并刷新基准值，仅在反向变动时将其写回原基准 |
| **Display Value vs. True Value** | 显示缓存值与真实逻辑值 | 许多程序会将核心数值拷贝一份给 UI 渲染层显示；只修改 UI 缓存会导致界面短暂变假数但逻辑毫无变化 |
| **Server-Authoritative Architecture** | 服务端权威架构 | 现代多人在线系统的核心安全设计：一切关键状态结算与持久化以服务端为准，客户端内存仅作表现层缓存 |

---

## 一、从屏幕数字到进程内存：GH102 核心工作流总览

当你运行一个单机程序（例如原视频 GH102 中用来教学演示的单机 RPG《Final Fantasy X》，或推荐用于合法本地练习的开源免费单机靶标 AssaultCube、Cube 2: Sauerbraten）时，屏幕上展示的每一个动态数字——无论是角色当前的生命值（HP）还是持有的金币数量（Money/Gil）——本质上都不是“画在屏幕上的死图片”，而是**程序在进程虚拟内存中维护的变量**。游戏主循环（Game Loop）每一帧读取这些内存变量，交由图形引擎绘制到屏幕上；当玩家消费金币或受到攻击时，游戏逻辑代码修改这些变量的值，下一帧屏幕显示随之更新。

原视频 GH102（7 分钟）正是围绕这一核心原理，完整示范了内存动态分析最经典的五步闭环：

1. **附加目标进程（Attach to Process）**：让 Cheat Engine 获取目标单机进程的读写句柄。
2. **多轮扫描定位地址（First Scan → Next Scan）**：保持默认的 `4 Bytes`（4 字节整型）与 `Exact Value`（精确值），通过反复改变游戏内金币/HP 数值并执行再次扫描，从海量内存中筛选出真正的控制地址。
3. **加入地址列表并改写数值（Address List & Value Modification）**：将最终收敛出的地址添加到下方工作区，验证修改后游戏内数值是否真正生效。
4. **规范整理条目（Organize Descriptions）**：双击 `Description` 列为地址命名，建立清晰的逆向工程工作台。
5. **数值冻结与单向锁定（Freeze & Allow Increase）**：启用 `Active` 复选框锁定 HP，并区分“彻底定死”与“仅允许增加（如允许回血但防止扣血）”的行为差异。

```mermaid
flowchart TD
    A["启动本地测试程序或单机靶标"] --> B["附加目标进程 OpenProcess"]
    B --> C["读取当前界面数值 例如 HP=520"]
    C --> D["执行 First Scan 4 Bytes Exact Value"]
    D --> E{"候选地址数量是否已收敛"}
    E -- "否 仍有成百上千个候选" --> F["在程序中触发一次状态变化 例如受击 HP=485"]
    F --> G["输入新数值并执行 Next Scan 取交集"]
    G --> E
    E -- "是 仅剩 1 至数个候选" --> H["双击加入底部 Address List 并填写 Description"]
    H --> I["尝试修改 Value 验证真实逻辑地址 vs UI 副本"]
    I --> J["按需配置 Freeze 或 Allow Increase 观察行为"]
```

很多初学者第一次扫描时会有一种直觉误解：“屏幕上只显示了一个 HP，为什么内存中会有好几个地址都存着相同的数字？”下面这张进程虚拟内存切片示意图能帮你一眼看透真相：

```text
目标进程虚拟地址空间（简化示意，低地址 -> 高地址）
+-----------------------------------------------------------------------+
| 0x00400000  [.text 代码段]      只读/可执行 (PAGE_EXECUTE_READ)         |
|             存放受击扣血、消费金币等机器指令                              |
+-----------------------------------------------------------------------+
| 0x00800000  [.data / .bss 段]   可读写 (PAGE_READWRITE)                |
|             存放全局静态变量、引擎单例指针等                              |
+-----------------------------------------------------------------------+
| 0x03A10000  [Heap 私有堆区]     可读写 (PAGE_READWRITE)  <-- 重点扫描区 |
|   ...                                                                 |
|   0x03A11020 : [ 08 02 00 00 ]  -> int32 = 520  (真实 Player->hp)     |
|   0x03A11024 : [ 08 02 00 00 ]  -> int32 = 520  (Player->max_hp)      |
|   0x03A11028 : [ DC 05 00 00 ]  -> int32 = 1500 (真实 Player->gold)   |
|   ...                                                                 |
|   0x03A14080 : [ 08 02 00 00 ]  -> int32 = 520  (UI 渲染层缓存副本)     |
|   0x03A19F14 : [ 08 02 00 00 ]  -> int32 = 520  (无关音频/物理临时值)   |
+-----------------------------------------------------------------------+
```

可以看到，在进程内存中同时存在三类“碰巧等于 `520`”的数据：
- **无关偶合值**：其他子系统（音频缓冲、动画帧计数、纹理尺寸等）刚好存了 `520`，但在角色掉血时它们不会跟着变成 `485`，因此会在第一次 `Next Scan` 中被彻底淘汰。
- **同源关联值**：如 `max_hp` 初始也等于 `520`，但角色掉血后 `hp` 变为 `485` 而 `max_hp` 保持 `520`，同样会被 `Next Scan` 淘汰。
- **UI 显示缓存（Display Copy）**：它会在每次逻辑刷新时复制一份 `hp` 的值，所以跟着一起从 `520` 变成 `485`！下一节我们会讲如何区分并验证它们。

---

## 二、附加进程与内存扫描的底层 Windows 机制剖析

点击 Cheat Engine 左上角闪动边框的“电脑与放大镜”图标（**Select a process to open**）时，弹出的窗口通常包含 **Applications（应用程序）** 和 **Processes（进程）** 两个核心标签页：
- **Applications 标签页**列出了当前拥有可见顶层 GUI 窗口的程序，适合快速找到正在运行的单机游戏主窗口；
- **Processes 标签页**列出系统所有进程及其十六进制 PID，当目标程序是无边框窗口、控制台程序，或启动器（Launcher）与主程序分离时，务必在 Processes 中确认真正承载游戏主逻辑的 `.exe` 进程（切勿错误附加到仅负责更新的 Launcher 进程）。

### 1. 附加与扫描背后的 Windows API 边界

从 Windows 操作系统底层视角看，一个普通用户态进程默认无法直接触碰另一个进程的私有内存，这就是现代操作系统的**内存隔离（Memory Isolation）**保护。Cheat Engine 这类调试/分析工具之所以能合法读写你本地运行的无保护单机测试程序，是因为它按标准流程调用了 Windows 提供的进程调试接口：

1. **权限申请（`OpenProcess`）**：向内核对象管理器请求目标进程的访问句柄（Handle），通常需要 `PROCESS_VM_READ`（读虚拟内存）、`PROCESS_VM_WRITE`（写虚拟内存）与 `PROCESS_QUERY_INFORMATION`（查询内存区信息）权限。若目标进程运行在更高的完整性级别（如管理员权限）或受内核级保护进程（PPL）防护，低权限调用将被操作系统直接拒绝（`ERROR_ACCESS_DENIED`）。
2. **区域枚举（`VirtualQueryEx`）**：64 位 Windows 进程的用户态虚拟地址空间高达 128 TB，逐字节蛮力读取既不可能也不合法（未映射页会直接报错）。扫描器先循环调用 `VirtualQueryEx`，过滤出状态为 `MEM_COMMIT`（已提交物理/页文件存储）且保护属性可写（如 `PAGE_READWRITE`）的内存区（默认勾选 Cheat Engine 的 `Writable` 选项），跳过只读代码段和未分配空洞，大幅缩小扫描体积。
3. **分页批量读取（`ReadProcessMemory`）**：将筛选出的有效内存区域成块读取到扫描器自身缓冲区中进行数值比对，并在结果超过阈值时将海量候选地址暂存到临时索引文件中。

### 2. 集合交集收敛：为何 2~3 轮扫描就能精准锁定？

设一个中型单机进程已提交的可写内存大小为 $256\text{ MB}$。默认采用 **Fast Scan（4 字节对齐）** 时，整个内存空间共有：

$$\frac{256 \times 1024 \times 1024}{4} = 67,108,864 \text{ 个候选整型槽位}$$

- **第 1 轮（First Scan）**：假设金币是 `1500`，全内存随机或巧合等于 `1500` 的槽位可能有几百到上千个；如果是较小的数字（例如 `0` 或 `1`），候选集甚至可达数百万个。此时切忌盲目修改，必须先改变游戏内状态。
- **第 2 轮（Next Scan）**：在商店买一瓶药水，金币变为 `1450`。扫描器**不再扫全内存**，而是仅重新读取上一轮留下的候选地址集合 $S_1$，保留其中当前值等于 `1450` 的子集 $S_2$。由于无关内存恰好同步从 `1500` 精准跳变到 `1450` 的概率极低，候选集往往一步从数千个骤降到 `1~5` 个！
- **第 3 轮（Next Scan 复核）**：再触发一次变化（例如卖出物品变为 `1475`），几乎总能收敛到唯一真实地址（或其伴随的 UI 副本）。

> [!TIP]
> **逆向视角衔接**：在真实软件逆向与动态调试（x64dbg / GDB / WinDbg）中，当你用 `Next Scan` 收敛到 2～3 个完全同步变化的地址时，如何迅速分辨哪个是 **True Value（逻辑数据源）**、哪个是 **Display Copy（UI 显示缓存）**？
> 1. **改写测试法**：先只修改其中一个地址，再触发一次正常业务操作（如再扣 10 点血）。如果数值立刻跳回“旧值 - 10”，说明你改到的只是 UI 缓存；如果基于你改后的新值扣减 10，那它就是逻辑源头。
> 2. **硬件写入断点法（进阶预热）**：后续阶段使用 Cheat Engine 的 *Find out what writes to this address*（本质是设置 CPU 调试寄存器 DR0–DR3 硬件数据断点），UI 缓存通常每帧都会被一条 `mov` 指令高频覆写，而真实逻辑变量只会在受击/回血事件发生的那一瞬间被 `sub` / `add` 指令改写。

---

## 三、地址列表管理与“冻结（Freeze）”机制的本质

当你将收敛出的地址双击（或选中后点击红色斜箭头）添加到下方的 **Address List（地址列表）** 后，才真正进入规范的逆向记录与交互阶段。原视频 GH102 特别强调了三个极易被新手忽视、却直接决定效率的实操习惯：

### 1. 善用 Description 整理工作台

地址列表中默认的 `Description` 都是 `No description`。在一个复杂的单机测试中，你很快会找到 HP、MP、金币、坐标、弹药等十几个地址。如果不及时双击 `Description` 列重命名为 `Hero_HP`、`Party_Gold` 等清晰标签，五分钟后面对一排 `03A11020`、`03A11028` 根本分不清谁是谁。这与在 IDA Pro 或 Ghidra 中随时按 `N` 键给函数和全局变量重命名（Renaming）遵循完全相同的逆向工程纪律。

### 2. 拆解 Freeze（冻结）：并非“硬件锁死内存”

点击地址最左侧的 **Active** 复选框（出现红色 `X`），即可启用 **Freeze（冻结）**。许多初学者以为 Freeze 是把那块内存属性改成了只读，让游戏代码改不动它——**这是一个典型误解！**

实际上，如果真把游戏对象所在的整个 4KB 内存页改成了只读，游戏代码只要尝试修改同一页上的任何变量（哪怕是隔壁的坐标或动画计时器），CPU 就会立刻抛出 `0xC0000005`（Access Violation）异常导致程序瞬间崩溃！

Cheat Engine 的 **Freeze 本质是一个后台定时轮询写回线程**：
- 在 Cheat Engine 的 `Settings → General Settings` 中，有一个 **Freeze interval（冻结间隔）**，默认通常为 `100 ms`（即每秒写回 10 次，可自行调整）。
- 当你勾选 `Active` 后，Cheat Engine 记住该地址的目标值 $V_{\text{target}}$，每隔固定毫秒调用一次 `WriteProcessMemory` 强行把 $V_{\text{target}}$ 写回该地址。
- 这也解释了为什么冻结状态下，有时你在单机游戏里受到攻击的瞬间，血条会极短暂地闪一下掉血，下一百毫秒又瞬间弹回满血——因为两次轮询之间存在时间窗（Race Window）！

### 3. 单向冻结：Allow Increase 与 Allow Decrease

在勾选 `Active` 复选框启用冻结后，Cheat Engine 的地址列表右键菜单中并不直接提供单独的 `Allow increase / Allow decrease` 菜单项；实际切换操作是**点击 `Active` 复选框右侧微小的状态图标区域**循环切换（或在选中该条目后直接按小键盘 `+` / `-` 键），即可在普通冻结（精确锁定）、**Allow Increase**（绿色向上箭头，仅允许增加）与 **Allow Decrease**（红色向下箭头，仅允许减少）之间切换；也可以在右键打开 `Set/Change hotkeys` 后，为条目绑定 `Toggle freeze and allow increase` 或 `Toggle freeze and allow decrease` 热键动作。三种模式的后台轮询逻辑如下：

| 冻结模式 | 后台轮询逻辑（设基准值为 `B`，当前读取内存值为 `C`） | 典型单机调试场景 |
| :--- | :--- | :--- |
| **普通 Freeze（精确锁定）** | 无论 `C` 变成什么，每周期强制写入 `B` | 保持计时器静止、锁定当前测试状态 |
| **Allow Increase（仅允许增加）** | 若 `C > B` 则更新 `B = C`；若 `C < B` 则强制写回 `B` | 允许角色吃药回血或升级增长 HP，但防止受击扣血 |
| **Allow Decrease（仅允许减少）** | 若 `C < B` 则更新 `B = C`；若 `C > B` 则强制写回 `B` | 防止异常状态计时或负面 debuff 槽位继续累积升高 |

> [!WARNING]
> **常见坑点与避坑指南**：
> 1. **重启程序后地址必定失效**：你在 GH102 扫到的 `03A11020` 绝大多数属于**动态内存地址（Dynamic Address）**。由于操作系统启用了 **ASLR（地址空间布局随机化）** 且堆内存按需分配，只要关闭再重新启动目标程序，同一个 HP 就会落到全新的地址上。如何稳定跨重启追踪它，是第 6 课（GH105 指针扫描）的核心主题。
> 2. **竞态条件导致的“瞬杀”现象**：由于 Freeze 是定时轮询而非拦截游戏指令，若单次攻击伤害大于当前总血量，游戏逻辑在两次轮询间隙中先把 `hp` 扣到了 `<= 0` 并立刻触发死亡判定，就算 50 毫秒后轮询把 `hp` 写回 520，角色依然已经判定死亡。
> 3. **严格遵守安全边界与授权规范**：仅在你**自己编写的测试程序**或**本地离线单机靶标**上进行内存实验。切勿将 Cheat Engine 附加到在线多人游戏或任何未授权的第三方商业软件上——现代内核级反作弊系统（如 Vanguard、EAC、BattlEye）会对进程句柄打开、异常内存扫描与调试器特征进行实时审计，未授权操作不仅违反用户协议，还可能直接触发账号封禁。

---

## 四、本地可复现教学实验：自建单机靶标与内存扫描收敛模拟

由于原视频演示依赖特定的商业单机游戏环境，且屏幕上的具体动态地址在每台机器上都各不相同，本节为你提供两段**零依赖、跨平台、完全无害**的本地教学代码，让你不用安装任何大型游戏，也能在终端里把本课所有底层概念彻底跑通。

### 实验 1：C 语言单机角色状态靶标（验证真实值 vs UI 副本与内存偏移）

下面这段 C 程序模拟了一个极简的本地 RPG 状态结构，故意将 `hp` 与 `ui_hp_copy` 放在同一进程内存中，演示“为什么只改 UI 缓存会被下一次游戏逻辑瞬间打回原形”。

```c
// 文件名：rpg_sandbox.c（本地教学靶标，仅用于理解进程内存布局）
#include <stdio.h>
#include <stdint.h>

/* 模拟单机 RPG 角色状态的教学结构体 */
typedef struct {
    int32_t hp;           /* 真实生命值（4 字节有符号整型） */
    int32_t max_hp;       /* 最大生命值 */
    int32_t gold;         /* 真实金币数量 */
    int32_t ui_hp_copy;   /* 模拟 UI 渲染层缓存的生命值副本（非数据源） */
} PlayerState;

/* 打印当前状态与各字段在进程虚拟内存中的地址（十六进制） */
static void print_state(const PlayerState *p, const char *stage) {
    printf("\n=== [%s] ===\n", stage);
    printf("  真实 HP   (addr=%p) : %d\n", (const void *)&p->hp, p->hp);
    printf("  真实金币  (addr=%p) : %d\n", (const void *)&p->gold, p->gold);
    printf("  UI HP副本 (addr=%p) : %d\n", (const void *)&p->ui_hp_copy, p->ui_hp_copy);
}

/* 模拟角色受伤：逻辑只扣减真实 hp，随后将结果同步刷新到 UI 副本 */
static void take_damage(PlayerState *p, int32_t dmg) {
    p->hp -= dmg;
    if (p->hp < 0) {
        p->hp = 0;
    }
    p->ui_hp_copy = p->hp; /* 刷新界面显示缓存 */
}

int main(void) {
    /* 初始化角色状态 */
    PlayerState hero = {
        .hp = 520,
        .max_hp = 520,
        .gold = 1500,
        .ui_hp_copy = 520
    };

    print_state(&hero, "初始状态");

    /* 演示 1：若仅改写 UI 缓存，下一次逻辑刷新时立刻被真实值覆盖 */
    hero.ui_hp_copy = 9999;
    print_state(&hero, "仅修改 UI 副本后（假数值）");

    take_damage(&hero, 35);
    print_state(&hero, "受到 35 点伤害后（真实值扣减并覆写 UI 副本）");

    /* 演示 2：展示各字段之间的相对字节偏移 */
    printf("\n[内存偏移观察]\n");
    printf("  offset(hp)         = %zu 字节\n", (size_t)((const uint8_t *)&hero.hp - (const uint8_t *)&hero));
    printf("  offset(max_hp)     = %zu 字节\n", (size_t)((const uint8_t *)&hero.max_hp - (const uint8_t *)&hero));
    printf("  offset(gold)       = %zu 字节\n", (size_t)((const uint8_t *)&hero.gold - (const uint8_t *)&hero));
    printf("  offset(ui_hp_copy) = %zu 字节\n", (size_t)((const uint8_t *)&hero.ui_hp_copy - (const uint8_t *)&hero));
    return 0;
}
```

在终端中编译并运行（Windows 下可用 MinGW/MSVC 编译；Linux 下用 GCC 编译）：

```bash
gcc -Wall -Wextra -O0 rpg_sandbox.c -o rpg_sandbox && ./rpg_sandbox
```

本地实测输出示例（注意：由于 ASLR 保护，你每次运行时看到的栈地址 `0x7ffe...` 都会变化，但字段间的相对偏移始终固定为 `0 / 4 / 8 / 12` 字节）：

```text
=== [初始状态] ===
  真实 HP   (addr=0x7ffee7046480) : 520
  真实金币  (addr=0x7ffee7046488) : 1500
  UI HP副本 (addr=0x7ffee704648c) : 520

=== [仅修改 UI 副本后（假数值）] ===
  真实 HP   (addr=0x7ffee7046480) : 520
  真实金币  (addr=0x7ffee7046488) : 1500
  UI HP副本 (addr=0x7ffee704648c) : 9999

=== [受到 35 点伤害后（真实值扣减并覆写 UI 副本）] ===
  真实 HP   (addr=0x7ffee7046480) : 485
  真实金币  (addr=0x7ffee7046488) : 1500
  UI HP副本 (addr=0x7ffee704648c) : 485

[内存偏移观察]
  offset(hp)         = 0 字节
  offset(max_hp)     = 4 字节
  offset(gold)       = 8 字节
  offset(ui_hp_copy) = 12 字节
```

### 实验 2：Python 实现内存扫描收敛器与 Allow Increase 轮询原理

下面用不到 70 行纯标准库 Python 代码，在一段 64 KB 的模拟进程内存中复现 Cheat Engine 的 `First Scan`、`Next Scan` 集合交集筛选，以及 `Allow Increase` 定时轮询器的真实逻辑：

```python
# 文件名：scan_simulator.py（纯本地算法教学演示，不访问任何外部进程）
import random
import struct

# 固定随机种子，确保学习者在任何机器上都能复现完全一致的实验输出
random.seed(2026)

MEM_SIZE = 64 * 1024  # 模拟 64 KB 的进程私有读写内存区
mem = bytearray(MEM_SIZE)

# 1. 填充无关的背景内存数据（含大量随机 int32，模拟真实进程中的噪点）
for offset in range(0, MEM_SIZE, 4):
    # 故意制造较多 500~530 之间的干扰值，直观演示 First Scan 的海量候选结果
    val = random.randint(500, 530) if random.random() < 0.08 else random.randint(0, 100000)
    struct.pack_into("<i", mem, offset, val)

# 2. 在固定偏移处放置真实 HP（0x1020）和 UI 显示缓存（0x4080）
TRUE_HP_OFF = 0x1020
UI_HP_OFF = 0x4080

def write_i32(buf: bytearray, off: int, val: int) -> None:
    """以小端序写入 4 字节有符号整数（int32）"""
    struct.pack_into("<i", buf, off, val)

def read_i32(buf: bytearray, off: int) -> int:
    """以小端序读取 4 字节有符号整数（int32）"""
    return struct.unpack_from("<i", buf, off)[0]

def first_scan_i32(buf: bytearray, target: int) -> list[int]:
    """首次扫描（First Scan）：按 4 字节对齐全区搜索精确匹配值"""
    return [off for off in range(0, len(buf), 4) if read_i32(buf, off) == target]

def next_scan_i32(buf: bytearray, candidates: list[int], target: int) -> list[int]:
    """再次扫描（Next Scan）：仅在上一轮候选地址集合中做交集过滤"""
    return [off for off in candidates if read_i32(buf, off) == target]

# 初始化游戏状态：HP = 520
write_i32(mem, TRUE_HP_OFF, 520)
write_i32(mem, UI_HP_OFF, 520)

# --- 第 1 轮：First Scan (Exact Value = 520) ---
hits = first_scan_i32(mem, 520)
print(f"[First Scan = 520] 命中候选地址数: {len(hits)}")

# 模拟游戏运行：角色受到 35 点伤害，HP 变为 485（真实值与 UI 副本同步更新）
write_i32(mem, TRUE_HP_OFF, 485)
write_i32(mem, UI_HP_OFF, 485)
# 背景中另有极少数随机变量恰巧也在变动
write_i32(mem, 0x0000, 999)

# --- 第 2 轮：Next Scan (Exact Value = 485) ---
hits = next_scan_i32(mem, hits, 485)
print(f"[Next Scan  = 485] 命中候选地址数: {len(hits)} -> {[hex(a) for a in hits]}")

# 模拟角色再次受击，HP 变为 450
write_i32(mem, TRUE_HP_OFF, 450)
write_i32(mem, UI_HP_OFF, 450)
hits = next_scan_i32(mem, hits, 450)
print(f"[Next Scan  = 450] 命中候选地址数: {len(hits)} -> {[hex(a) for a in hits]}")

# --- 演示 Freeze（固定值轮询）与 Allow Increase（仅允许增加）逻辑 ---
print("\n[模拟 Freeze 与 Allow Increase 轮询器行为]")
locked_val = 450

def poll_allow_increase(buf: bytearray, off: int, baseline: int) -> int:
    """模拟勾选 Allow Increase 后的单次定时轮询"""
    current = read_i32(buf, off)
    if current > baseline:
        baseline = current             # 数值增大（如喝药回血），允许并更新基准值
    elif current < baseline:
        write_i32(buf, off, baseline)  # 数值减小（如受击扣血），立即写回基准值
    return baseline

# 场景 A：角色喝药水，HP 从 450 升至 500
write_i32(mem, TRUE_HP_OFF, 500)
locked_val = poll_allow_increase(mem, TRUE_HP_OFF, locked_val)
print(f"  喝药回血至 500 -> 轮询后内存值: {read_i32(mem, TRUE_HP_OFF)}, 新基准值: {locked_val}")

# 场景 B：角色受击掉血至 420，Allow Increase 轮询将其恢复为 500
write_i32(mem, TRUE_HP_OFF, 420)
locked_val = poll_allow_increase(mem, TRUE_HP_OFF, locked_val)
print(f"  受击掉血至 420 -> 轮询后内存值: {read_i32(mem, TRUE_HP_OFF)}, 基准值保持: {locked_val}")
```

运行 `python3 scan_simulator.py` 的本地实测输出如下：

```text
[First Scan = 520] 命中候选地址数: 49
[Next Scan  = 485] 命中候选地址数: 2 -> ['0x1020', '0x4080']
[Next Scan  = 450] 命中候选地址数: 2 -> ['0x1020', '0x4080']

[模拟 Freeze 与 Allow Increase 轮询器行为]
  喝药回血至 500 -> 轮询后内存值: 500, 新基准值: 500
  受击掉血至 420 -> 轮询后内存值: 500, 基准值保持: 500
```

观察输出结果可以清晰印证理论：在 64 KB 内存里，首轮扫描出 49 个值为 `520` 的地址；仅仅变化一次数值后，`Next Scan` 立刻筛掉 47 个干扰项，只留下真实 HP（`0x1020`）与 UI 副本（`0x4080`）。

---

## 五、防御视角：为什么客户端内存天然不可信？

理解了 GH102 的内存扫描原理后，站在软件安全工程师与蓝队架构师的角度，会立刻得出一条计算机安全领域的黄金定律：**Never Trust the Client（永远不要信任客户端）**。因为只要程序运行在用户完全掌控的本地操作系统上，进程内存中的明文整数就天然暴露在合法的系统调试接口之下。

工程界针对这一问题演化出了两层核心防御体系：

### 1. 联机系统根治方案：服务端权威架构（Server-Authoritative Architecture）

在任何严肃的网络游戏、金融客户端或 SaaS 桌面应用中，本地内存中的 `gold` 和 `hp` **本质上全都是上面实验里的 `ui_hp_copy`**：
- 客户端点击“购买道具”时，**不会**向服务端发送“请把我的金币改成 99999”，而只是发送一个意图请求（Intent）：`BUY_ITEM(item_id=101, count=1)`。
- 服务端在受控机房数据库中查验该玩家的真实余额是否足够，若合法则在服务端扣除金币、发放道具，再把最新的权威状态同步回客户端刷新 UI。
- 因此，即便有人在本地修改了客户端显示的金币数，一旦发起交易或重新拉取状态，服务端会直接拒绝非法请求并用真实余额覆写客户端。

### 2. 单机与客户端纵深防御：内存混淆与完整性校验

对于单机软件或需要抵御初级内存篡改的客户端逻辑，开发者通常会采用以下加固手段提升分析门槛：
- **异或/仿射掩码存储（Value Obfuscation）**：内存中不存明文 `520`，而是存入 `520 ^ random_key`（或在逻辑值上乘以系数并加上偏移），仅在参与运算的一瞬间解密。这会让本课学习的 `Exact Value` 精确扫描直接失效。
- **影子校验（Shadow Variable / Checksum）**：在内存中分离保存一份加密摘要或校验和，每次扣血或消费前比对 `actual_val` 与 `shadow_hash`，一旦发现被外部静默篡改即触发告警或异常重置。
- **操作系统级句柄审计与访问保护**：在 Windows 平台上，蓝队安全产品（EDR）与合法内核级保护驱动可以通过 `ObRegisterCallbacks` 监控并剥离非授权进程向受保护目标申请 `PROCESS_VM_READ` / `PROCESS_VM_WRITE` 的句柄权限。

> [!TIP]
> **逆向视角衔接**：如果你在分析某个合法测试程序时，反复确认自己输入的数字没错，但默认 `4 Bytes` + `Exact Value` 扫描却始终返回 `0` 个结果，不要急着怀疑软件出了故障——通常只有三种原因：
> 1. **内存数据类型不对**（例如实际存成了 `1 Byte`、`2 Bytes` 或 `Float`），这正是下一课 **GH103** 要彻底攻克的主题；
> 2. **数值经过了缩放或掩码混淆**（例如内存中存 `实际值 × 10` 或异或密文），需要第 5 课 **GH104** 的“未知初始值 + 增减扫描”技巧；
> 3. **数值是纯服务端权威存储**，本地只存了一个临时渲染副本。

---

## 课后动手小练习

### 练习 1：快速区分真实值与 UI 缓存
假设你在本地单机靶标中对金币做完两轮 `Next Scan` 后，最终剩下 3 个完全同步变化的地址：`A`、`B`、`C`，当前值均为 `1000`。在不借助调试器断点的前提下，请设计一套最少的验证步骤，找出哪一个是真正的逻辑地址。

<details>
<summary>点击查看参考答案与解析</summary>

1. 将 `A`、`B`、`C` 全部添加到下方 `Address List`，并分别在 `Description` 中标记为 `Cand_A`、`Cand_B`、`Cand_C`。
2. **控制变量逐一修改**：先把 `Cand_A` 改成一个极具辨识度的测试数（例如 `1234`），观察游戏内界面是否立即变化；接着在游戏里执行一次正常交易（例如花掉 `100` 金币）。
3. **判定依据**：
   - 若交易后三个地址全部变成 `900`（原值 `1000 - 100`），说明 `Cand_A` 只是 **UI 缓存或只读镜像**，你的修改被逻辑源头覆写了，直接将其从列表删除。
   - 若交易后三个地址全部变成 `1134`（新值 `1234 - 100`），说明 `Cand_A` 就是 **真实逻辑值（True Value）**，其余同步更新的地址皆为派生显示副本。
4. 若 `Cand_A` 被排除，再依次对 `Cand_B` 重复上述步骤即可在最多 2 次测试内锁定唯一真相。

</details>

### 练习 2：改造 `scan_simulator.py` 验证“纯 Freeze”与“瞬杀竞态”
基于本文实验 2 的 `scan_simulator.py`，尝试在本地编写一个 `poll_strict_freeze` 函数，模拟“两次轮询间隔内角色连续受到两次致命伤害导致 `hp <= 0` 触发死亡标志”的过程，并解释为什么普通冻结无法百分百防止瞬间暴毙。

<details>
<summary>点击查看参考答案与解析</summary>

核心演示代码如下（可直接追加到 `scan_simulator.py` 末尾运行）：

```python
def poll_strict_freeze(buf: bytearray, off: int, target: int) -> None:
    """模拟勾选普通 Freeze 后的单次定时轮询：无论当前值如何，强制写回 target"""
    write_i32(buf, off, target)

# 演示普通 Freeze 的竞态窗口（Race Window）
is_dead = False
freeze_target = 500
write_i32(mem, TRUE_HP_OFF, freeze_target)

# 假设两次 100ms 轮询间隙内，角色连续受到两次 300 点伤害
for hit_idx in (1, 2):
    new_hp = read_i32(mem, TRUE_HP_OFF) - 300
    write_i32(mem, TRUE_HP_OFF, new_hp)
    print(f"第 {hit_idx} 次受击 (-300) 后内存 HP={read_i32(mem, TRUE_HP_OFF)}")
    if read_i32(mem, TRUE_HP_OFF) <= 0:
        is_dead = True  # 游戏立即执行死亡判定

# 轮询定时器随后醒来，调用 poll_strict_freeze 把内存强行写回 500
poll_strict_freeze(mem, TRUE_HP_OFF, freeze_target)
print(f"轮询写回后内存 HP={read_i32(mem, TRUE_HP_OFF)}, 但角色死亡状态 is_dead={is_dead}")
```

**原理解析**：
- Cheat Engine 的 Freeze 是**异步轮询覆盖**，它并未阻止游戏代码执行 `sub` 扣血指令，也未拦截 `if (hp <= 0)` 的状态机跳转。
- 一旦单次伤害超过当前最大血量（或在极短间隔内连续结算多段伤害，如本例两次 `-300` 伤害在轮询间隙内先后落地），游戏线程会在轮询间隙中先把 `hp` 减至 `<= 0` 并置位死亡状态；后续 `poll_strict_freeze` 再把血量写回 `500` 也无法逆转已触发的死亡事件。要从根本上改变逻辑分支，需要后续进阶课程中的代码分析与指令级调试知识。

</details>

### 练习 3：从安全架构师视角审视本地单机代码
回到本文实验 1 的 `rpg_sandbox.c`，如果我们正在开发一款需要防止初级内存扫描篡改的离线小游戏，在不引入复杂加密库的情况下，如何用最少 10 行 C 代码对 `gold` 实现基础的“异或掩码 + 影子校验”保护？

<details>
<summary>点击查看参考答案与解析</summary>

可以引入一个运行期随机生成的掩码 `xor_key`，只存储 `gold ^ xor_key`，同时保存一份按位取反的影子副本 `shadow_gold = ~(gold ^ xor_key)`：

```c
#include <stdint.h>
#include <stdbool.h>

typedef struct {
    uint32_t xor_key;     /* 每次启动程序时用随机数初始化 */
    uint32_t enc_gold;    /* 存储 gold ^ xor_key，内存中看不到明文 */
    uint32_t shadow_gold; /* 存储 ~enc_gold，用于检测异常单点篡改 */
} ProtectedGold;

static void set_gold(ProtectedGold *g, uint32_t val) {
    g->enc_gold = val ^ g->xor_key;
    g->shadow_gold = ~g->enc_gold;
}

static bool get_gold(const ProtectedGold *g, uint32_t *out_val) {
    /* 若两份副本不再互为按位取反，说明内存遭到外部异常改写 */
    if ((g->enc_gold ^ g->shadow_gold) != 0xFFFFFFFFu) {
        return false; /* 检测到完整性异常 */
    }
    *out_val = g->enc_gold ^ g->xor_key;
    return true;
}
```

**安全局限性思考**：这种客户端防护可以有效抵御新手的 `Exact Value` 直接搜索，但对于会逆向反汇编代码（分析 `get_gold`/`set_gold` 指令逻辑）的进阶分析者仍可被读懂。因此涉及真金白银或公平竞技的在线系统，最终仍必须依赖 **服务端权威架构**。

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[安全安装与工程化配置 Cheat Engine：规避捆绑软件、权限原理与工作流调优](./02-install-cheat-engine-avoid-viruses-and-adware-gh101.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[Cheat Engine 入门实战（下）：内存数据类型与 Memory Viewer…](./04-ultimate-cheat-engine-beginner-tutorial-part-2-value-types.md)

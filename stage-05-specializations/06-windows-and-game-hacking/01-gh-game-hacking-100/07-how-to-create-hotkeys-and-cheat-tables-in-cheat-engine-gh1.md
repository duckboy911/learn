# 在 Cheat Engine 中构建热键与修改表：持久化调试工作流（How to Create Hotkeys & Cheat Tables In Cheat Engine | GH106）

> 📍 **当前位置**：[首页](../../../README.md) › [🧭 通关向导](../../../LEARNING-PATH.md) › [阶段 5](../../README.md) › [方向目录](../README.md) › [5.6.1 游戏内存分析入门（GH 100）](./README.md) › 第 7 / 9 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [阶段 5：细分方向进阶（6 大方向全深度展开）](../../README.md) |
> | **所属课程** | [5.6.1 Guided Hacking — Game Hacking 100 入门主线](./README.md)（第 7 / 9 课） |
> | **原视频 / 课程直达** | [YouTube: How to Create Hotkeys & Cheat Tables In Cheat Engine \| GH106](https://www.youtube.com/watch?v=XPcpUweh5Es&list=PLt9cUwGw6CYHfDY-vj1AFxfWCd5r9bPd4&index=7) ｜ [GH 课程讨论帖](https://guidedhacking.com/threads/how-to-create-cheat-engine-hotkeys-cheat-tables-gh106.18616/) |
> | **时长 / 章节范围** | 6:07（`0:00` 构建无敌模式 → `1:41` 组织地址列表 → `3:15` 创建即时热键 → `5:09` 实战测试与保存） |
> | **前置知识** | Cheat Engine 基础数值扫描（GH103/104）、多级指针链与指针扫描原理（GH105）、进程虚拟内存与 ASLR 基础 |
> | **资料溯源与严谨度标注** | 基于本集原视频元数据与对应核心逆向技术原理编写，原样本逐帧细节与偏移请对照原视频；原课以单机动作游戏《仁王（Nioh）》演示工作流，本文绝不编造商业游戏偏移，所有地址布局、`.CT` XML 结构解析与冻结竞态实验均基于本地自编译无害 C 单机靶标与 Python 3.12（Linux GCC 13.3）实测复现 |

## 本节学习目标

学完本课后，你将能够：

1. 理解 **Cheat Table（`.CT` 修改表）** 如何与上一课的 **多级指针链（Pointer Chain）** 衔接，构建跨重启复用的结构化内存分析档案，并掌握分组标题（Group Header）、色彩编码与联动激活选项的工程规范。
2. 深刻掌握 Cheat Engine **数值冻结（Value Freezing / God Mode）** 与 **全局热键（Hotkey）** 的底层操作系统机理，能够区分 `Toggle Activation`、`Toggle freeze and allow increase`、`Set Value`、`Increase/Decrease Value` 等动作的适用场景，并解释定时写回的**竞态失效窗口（Race Condition）**。
3. 读懂并手工审计 `.CT` 文件的纯文本 **XML 内部结构**（包括自底向上存储的 `<Offsets>`、BGR 颜色编码、Windows 虚拟键码 `<Key>` 及高危 `<LuaScript>` 节点），养成安全审查第三方修改表的习惯。
4. 从游戏安全架构与蓝队防御视角，清晰说明为何本地数值冻结在单机程序中可行，而在 **服务端权威架构（Server-Authoritative Architecture）** 与现代客户端反作弊体系下会被彻底阻断或检测。

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **Cheat Table (`.CT`)** | 修改表文件 | Cheat Engine 的持久化工程配置文件，本质是纯文本 XML，保存地址/指针链、树状分组、热键规则与脚本 |
| **Address List** | 地址列表 | Cheat Engine 主界面底部面板，用于集中管理已定位的内存条目、实时监控数值并执行冻结与热键绑定 |
| **Group Header** | 分组标题 | 不对应具体内存地址的逻辑文件夹节点，用于折叠归类子条目并支持“一键联动激活”整个功能组 |
| **Value Freezing (Active)** | 数值冻结（激活锁定） | 勾选条目左侧复选框后，CE 后台定时器周期性调用内存写接口将目标地址重置为锁定值的机制 |
| **Freeze Interval** | 冻结写回间隔 | CE 后台写回线程的轮询周期（默认 `100ms`），决定冻结响应速度及是否可能发生致命伤害竞态漏写 |
| **Hotkey** | 快捷键 / 热键 | 绑定到特定键盘按键组合的触发器，让你在全屏测试目标程序时无需切屏即可一键启停冻结或修改指定数值 |
| **Toggle Activation** | 切换激活状态 | 常见热键动作之一：按一次开启冻结（如开启无敌测试模式），再按一次关闭冻结恢复正常逻辑 |
| **Allow Increase / Decrease** | 允许增大 / 允许减小 | 高级冻结策略：例如“冻结 HP 但允许增大”可阻止掉血，同时不阻碍喝药回血或升级提升上限 |
| **Virtual-Key Code (`VK_*`)** | Windows 虚拟键码 | Windows 标识物理按键的整数编码（如 `F1 = 0x70 = 112`、`F2 = 113`），CE 将其以十进制写入 `.CT` XML |
| **WriteProcessMemory** | 跨进程内存写入 API | Windows 核心调试 API，CE 冻结线程与 `Set Value` 热键均依赖它向目标进程虚拟地址写入新字节 |
| **Race Condition** | 竞态条件 | 当目标程序的单次高额扣血判定发生在 CE 两次 `Freeze Interval` 写回之间时，冻结来不及救回即触发死亡 |
| **Server-Authoritative** | 服务端权威架构 | 联机游戏的核心反作弊设计原则：HP、金币等关键状态由服务器裁决，客户端内存仅作展示副本，本地修改无效 |

---

## 一、从“单次扫描”到“持久化工作流”：GH106 的工程价值

在上一课 **GH105（Pointer Scanning）** 中，我们攻克了游戏与软件逆向的第一道大关——**对抗 ASLR 与堆动态分配**：你学会了不再依赖每次重启都会失效的动态堆地址，而是通过指针扫描找到一条从静态模块基址出发的稳定指针链（如 `"target.exe"+BaseOffset -> +0x08 -> +0x04`）。

但当你把一个单机项目的生命值、精力值、体力、金币、经验值等十几个字段全部找出来后，紧接着就会遇到三个极其现实的工程痛点：
1. **管理混乱**：底部地址列表塞满几十条未命名的 `No description` 条目，过两天连自己都分不清哪条是血量、哪条是耐力；
2. **操作割裂**：每次测试关卡机制（例如验证 Boss 连招判定框时想临时开启无敌模式 God Mode，或者临时把资源调到 `9999` 测试商店边界条件），都要频繁 `Alt+Tab` 切出游戏窗口、手动双击改数字、再切回游戏，不仅打断测试节奏，还容易导致全屏渲染设备丢失（Device Lost）或进程暂停；
3. **成果流失**：一旦关闭 Cheat Engine，辛苦定位并验证好的指针链与测试预设就会烟消云散。

**GH106** 的四段内容（`0:00` 搭建无敌模式 → `1:41` 整理地址列表 → `3:15` 配置强力热键 → `5:09` 实机测试与保存 `.CT`）正是为了打通逆向测试的“最后一公里”。整个工作流的数据流向如下图所示：

```mermaid
flowchart LR
    A["GH105 多级指针链"] --> B["Address List 树状分组与着色"]
    B --> C["配置 Freeze 与 Hotkey 规则"]
    C --> D["保存为持久化 XML 文件 (.CT)"]
    D --> E["下次启动目标进程并加载 .CT"]
    E --> F["CE 自动重算静态基址偏移"]
    F --> G["全屏一键热键触发测试动作"]
```

> [!TIP]
> **逆向视角衔接**：不要把 `.CT` 文件仅仅看成“游戏修改器”。在专业的软件逆向与游戏引擎分析中，一份维护良好的 `.CT` 其实就是**动态内存符号表（Live Memory Symbol Table）**——因为它是纯文本 XML，你甚至可以把它纳入 Git 版本控制，将其中不断确认的结构体基址、字段偏移与数据类型直接同步回 IDA Pro、Ghidra 或 ReClass.NET 的结构体定义中。

---

## 二、地址列表（Address List）的工程化组织规范

对应原视频 `1:41 Organizing Your Cheat Engine Address List`，当地址列表中的条目超过 5 个时，就应当立即建立清晰的层次结构，而不是平铺堆砌。

### 1. 创建分组标题（Group Header）与嵌套拖拽
在 Cheat Engine 底部地址列表空白处右键，选择 **Create Header**（或在菜单点击 `Add Address Manually` 后不填真实地址、将其转为头部节点），即可创建一个纯逻辑分组节点。接着，直接用鼠标选中各个具体属性条目，**拖拽叠加到该分组标题上方**，它们就会自动缩进成为子节点，形成可折叠的树状目录：

```text
[-] [Group] 玩家生存与资源调试 (Mini RPG)    <-- Group Header (橙色, 支持一键折叠/展开)
     ├── [ ] HP (当前生命值 - God Mode)       <-- 4 Bytes | 指针链 | 红色 | [F1] 切换冻结
     ├── [ ] Stamina (当前精力值)             <-- 4 Bytes | 指针链 | 蓝色 | [F4] 锁定且允许增大
     └── [ ] Gold (金币资源)                  <-- 4 Bytes | 指针链 | 绿色 | [F2]=9999, [F3]+500
```

### 2. 分组联动选项（Group Config）的妙用
右键点击分组标题，打开 **Group config**，最实用且新手常忽略的联动勾选开关有三项：
- **Hide children when deactivated（未激活时隐藏子项）**（对应 XML 属性 `moHideChildren="1"`）：勾选后，只有当你点开（激活）该分组时才会展开下面的具体内存条目，适合条目上百个的大型项目，保持界面整洁；
- **Activating this entry activates children（激活父项时联动激活所有子项）**（`moActivateChildrenAsWell="1"`）与 **Deactivating this entry deactivates children（取消激活父项时联动取消激活所有子项）**（`moDeactivateChildrenAsWell="1"`）：**这两个选项在 Cheat Engine 中是相互独立的开关**！如果你要把“锁血 + 锁精力 + 锁道具”打包挂在 `God Mode Bundle` 分组下，并希望给父分组绑定一个热键实现“按一次全开、再按一次全关”，务必将两者**同时勾选**——若仅开启前者，再次按热键关闭父分组时，子项仍会保持冻结状态。

### 3. 色彩编码与命名约定
右键任意条目选择 **Change Color** 即可自定义前景色。推荐在个人所有分析项目中坚持统一的色彩语义，降低视觉识别成本：
- **红色**：生命值、护盾、无敌状态等生存类核心字段；
- **蓝色 / 青色**：精力、法力、冷却时间等消耗类字段；
- **绿色**：金币、点数、材料数量等资源类字段；
- **灰色**：只读观测字段（如当前帧号、区域 ID、调试指针），提醒自己切勿误勾选冻结导致逻辑异常。

---

## 三、深度原理：数值冻结（God Mode）与热键的底层机制

原视频开篇 `0:00` 演示了搭建“自定义无敌模式（God Mode）”，并在 `3:15` 演示了如何为条目创建多种类型的热键。作为逆向学习者，我们不能只停留在“右键点 `Set/Change hotkeys`”，必须看清操作系统层面到底发生了什么。

### 1. 勾选“冻结（Active）”到底做了什么？
在 Cheat Engine 中，对一个数值型条目（例如 `HP = 100`）勾选左侧复选框，**并没有修改目标程序的汇编指令（`.text` 代码段分毫未动）**！它启动的是一个**用户态定时轮询写回循环**：

```mermaid
sequenceDiagram
    participant Game as 目标游戏进程
    participant CE as Cheat Engine 冻结线程
    participant OS as Windows 内核

    Game->>Game: 角色受击，HP 从 100 扣减为 70
    Note over CE: 等待 Freeze Interval，默认 100ms
    CE->>OS: ReadProcessMemory 逐级解引用指针链
    OS-->>CE: 返回最终 HP 虚拟地址
    CE->>OS: WriteProcessMemory 写入锁定值 100
    OS->>Game: 覆盖目标进程堆内存中的 HP 为 100
```

这种纯内存冻结方案有显著优缺点：
- **优点**：实现成本几乎为零，无需反汇编代码段，也不会触发简单的代码段只读校验；
- **核心缺陷（竞态条件 Race Condition）**：如果目标程序在两次 `Freeze Interval`（默认 `100ms`，可在 CE 的 `Edit -> Settings -> General Settings -> Freeze interval` 中调小至 `10ms`–`50ms`）之间，执行了一次 **单次扣血 ≥ 当前最大血量** 的秒杀判定（例如 `100 HP` 遭到 `120` 点伤害变成 `-20`，游戏引擎立刻在当前帧判定 `hp <= 0` 并切换至死亡状态机），即便几毫秒后 CE 又把内存改回 `100`，角色依然已经死了！
- **进阶预告**：要彻底根治“一击必杀”，就需要进阶阶段的 **代码注入（Code Injection / Auto Assembler）**——直接通过 `Find out what writes to this address` 定位扣血指令（如 `sub [rax+04], edx`），将其改写为条件保护逻辑，从源头上拦截掉血。

### 2. 四种最常用的热键动作与实战技巧
在地址列表中选中条目，按下 **`Ctrl + H`**（或右键 `Set/Change hotkeys`）进入热键管理器，点击 **Create hotkey** 后，你可以为**同一个条目绑定多个不同热键**。最实用的四种 Action 如下：

1. **`Toggle freeze`（在 XML 中记录为 `Toggle Activation`）**
   - 作用：开关式切换冻结状态（关 → 开 → 关）。最适合绑定 `F1` 或小键盘 `Numpad 1` 实现一键无敌模式；
   - 实战技巧：强烈建议在下方勾选 **Play sound on activate/deactivate** 或配置 **Text to Speech（语音播报，如 "God mode enabled"）**，这样在全屏游戏里不需要切屏，靠声音就能确认热键已生效。
2. **`Toggle freeze and allow increase` / `allow decrease`**
   - 作用：极其实用的“单向阀门冻结”！
   - 场景：如果你开启了普通的 `Toggle freeze` 锁定 `HP = 100`，当你角色升级后上限涨到 `150` 或喝药回血时，CE 反而会把你的血量强制压回 `100`！改用 **`Toggle freeze and allow increase`** 后，CE 每次写回前先读取当前值 `curr`，仅当 `curr < locked_val` 时才写回，若 `curr > locked_val` 则自动把锁定阈值同步抬高为 `curr`。
3. **`Set value to:`（写入自定义数值）**
   - 作用：不持续冻结，仅在按下热键那一瞬间向内存执行一次 `WriteProcessMemory`，将属性改成任意指定值（例如按 `F2` 将金币或精力瞬间设为 `9999`）。这正是原视频在热键配置环节强调的核心能力——将任意游戏属性快速设为指定测试值，也是单机测试数值上限、商店溢出边界最安全的做法。
4. **`Increase value with:` / `Decrease value with:`（步进增减）**
   - 作用：每按一次键，先读取当前值，加上或减去固定步长后再写回（例如 `F3` 每次 `+500` 金币，或调节浮点移动速度每次 `+0.5`），非常适合调试物理参数与经验值阈值。

> [!TIP]
> **逆向视角衔接**：Cheat Engine 在 Windows 下监听全局热键主要结合了轮询按键状态（`GetAsyncKeyState`）与热键分发机制，因此尽量避免使用游戏高频占用的字母键（如 `W/A/S/D/E/R`）。推荐优先使用 **`F1`–`F12`**、**数字小键盘（`Numpad 0`–`9`）** 或组合键（如 **`Ctrl + F1`**），避免按键透传进游戏触发意外操作（例如在测试时按 `F5` 误触发了游戏的快速存档）。

---

## 四、解剖 `.CT` 文件本质：纯文本 XML 透视与安全审计

当你点击 Cheat Engine 左上角 **`File -> Save`**（快捷键 `Ctrl + S`）保存修改表时，生成的 `.CT` 文件并不是神秘的二进制专有格式，而是一个结构清晰的标准 **UTF-8 XML 文档**。用任何文本编辑器（VS Code、Notepad++、Vim）都能直接打开阅读和编辑。

下面是一个针对我们本地教学单机靶标 `mini_rpg_target.exe` 编写的完整 `.CT` 文件示例（对应 CE 7.x 的 `CheatEngineTableVersion="45"`）：

```xml
<?xml version="1.0" encoding="utf-8"?>
<CheatTable CheatEngineTableVersion="45">
  <CheatEntries>
    <!-- 顶层分组标题：开启/折叠时可统一管理子项 -->
    <CheatEntry>
      <ID>0</ID>
      <Description>"[Group] 玩家生存与资源调试 (Mini RPG)"</Description>
      <!-- moHideChildren=1: 未激活时隐藏子项; moActivateChildrenAsWell / moDeactivateChildrenAsWell: 联动开启与关闭子项 -->
      <Options moHideChildren="1" moActivateChildrenAsWell="1" moDeactivateChildrenAsWell="1"/>
      <!-- 注意：CE 使用 Delphi/Windows 的 BGR 字节序，0080FF 表示橙色 (R=FF, G=80, B=00) -->
      <Color>0080FF</Color>
      <GroupHeader>1</GroupHeader>
      <CheatEntries>
        <!-- 子项 1：生命值（多级指针 + F1 切换冻结即 God Mode） -->
        <CheatEntry>
          <ID>1</ID>
          <Description>"HP (当前生命值 - God Mode)"</Description>
          <Color>0000FF</Color>
          <VariableType>4 Bytes</VariableType>
          <Address>"mini_rpg_target.exe"+00004018</Address>
          <!-- 极其关键：CE XML 中 <Offsets> 按由内向外（最后一级偏移在最上面）排列 -->
          <Offsets>
            <Offset>4</Offset>
            <Offset>8</Offset>
          </Offsets>
          <Hotkeys>
            <Hotkey>
              <Action>Toggle Activation</Action>
              <Keys>
                <!-- 112 (0x70) 是 Windows Virtual-Key 键码 VK_F1 -->
                <Key>112</Key>
              </Keys>
              <ID>0</ID>
              <ActivateSound>Activate</ActivateSound>
              <DeactivateSound>Deactivate</DeactivateSound>
            </Hotkey>
          </Hotkeys>
        </CheatEntry>
        <!-- 子项 2：金币（多级指针 + F2 设为 9999 + F3 递增 500） -->
        <CheatEntry>
          <ID>2</ID>
          <Description>"Gold (金币资源)"</Description>
          <Color>008000</Color>
          <VariableType>4 Bytes</VariableType>
          <Address>"mini_rpg_target.exe"+00004018</Address>
          <Offsets>
            <Offset>C</Offset>
            <Offset>8</Offset>
          </Offsets>
          <Hotkeys>
            <Hotkey>
              <Action>Set Value</Action>
              <Keys>
                <!-- 113 (0x71) = VK_F2 -->
                <Key>113</Key>
              </Keys>
              <Value>9999</Value>
              <ID>0</ID>
            </Hotkey>
            <Hotkey>
              <Action>Increase Value</Action>
              <Keys>
                <!-- 114 (0x72) = VK_F3 -->
                <Key>114</Key>
              </Keys>
              <Value>500</Value>
              <ID>1</ID>
            </Hotkey>
          </Hotkeys>
        </CheatEntry>
      </CheatEntries>
    </CheatEntry>
  </CheatEntries>
  <UserdefinedSymbols/>
</CheatTable>
```

细读这份 XML，有三个极易踩坑的底层细节必须牢记：
1. **`<Offsets>` 列表是倒序存储的**：上面 HP 条目里 `<Offset>4</Offset>` 写在 `<Offset>8</Offset>` 上方，但实际解引用顺序是**自底向上**：先读 `"mini_rpg_target.exe"+0x4018` 得到 `WorldManager*`，再加 `+0x8` 读出 `PlayerStats*`，最后加 `+0x4` 才指向 `hp`！
2. **`<Color>` 采用 BGR 而非网页常见的 RGB**：因为 Cheat Engine 使用 Free Pascal / Lazarus（源自 Delphi `TColor`）开发，`<Color>0000FF</Color>` 在网页 CSS 里是纯蓝，但在 CE 里却是**纯红**（`BB=00, GG=00, RR=FF`）。
3. **跨重启生效的唯一前提**：`<Address>` 必须是模块相对静态入口（如 `"mini_rpg_target.exe"+00004018`）配合 `<Offsets>`；如果你不小心把一个裸十六进制堆地址（如 `1F8A42C0`）直接存进 `.CT`，下次重开游戏因 ASLR 和堆分配变化，该条目只会显示 `??` 或指向垃圾数据。

> [!WARNING]
> **安全与避坑指南（极其重要！）**：
> 1. **切勿盲目加载来路不明的 `.CT` 文件！** `.CT` 支持内嵌 `<LuaScript>` 标签，而 Cheat Engine 内置的 Lua 引擎拥有调用 `os.execute()`、`shellExecute()` 等系统命令的能力。如果从不信任的论坛下载了夹带恶意 `<LuaScript>` 的修改表且直接放行运行，等同于在本机执行任意代码！务必在 CE 设置中开启 `Ask before executing table Lua scripts`，并在打开第三方 `.CT` 前先用文本编辑器或下方 Python 脚本检查是否存在 `<LuaScript>`。
> 2. **及时保存且备份多版本**：在调整热键和复杂分组时养成随时 `Ctrl + S` 的习惯，并在游戏更新版本导致偏移变动前保留旧表，方便后续通过特征码（AOB）或结构体偏移对照快速迁移。

---

## 五、本地可复现实战：单机靶标、`.CT` 审计与冻结竞态实验

为了让你在不依赖任何商业游戏的情况下把本课底层原理彻底动手验证一遍，我们在本地构造两个无害教学实验：
1. **`mini_rpg_target.c`**：模拟带有二级指针链（`&g_world -> WorldManager -> PlayerStats`）的单机 RPG 内存模型，直观展示为什么 `.CT` 需要保存“模块静态入口 + 偏移链”；
2. **`ct_hotkey_lab.py`**：编写一个 `.CT` XML 静态安全审计解析器，并在同一脚本中用精确时间步进复现 Cheat Engine **定时冻结（100ms）面对持续小伤害 vs 单次秒杀伤害的竞态条件**。

### 实验 1：本地单机 RPG 多级指针靶标（`mini_rpg_target.c`）

```c
#include <stdio.h>
#include <stdlib.h>
#include <stdint.h>

/* 玩家属性结构体（模拟单机动作 RPG 堆上对象） */
typedef struct {
    int32_t max_hp;     /* +0x00: 最大生命值 */
    int32_t hp;         /* +0x04: 当前生命值（核心观察目标） */
    int32_t stamina;    /* +0x08: 精力值 */
    int32_t gold;       /* +0x0C: 金币（Amrita / 资源示例） */
} PlayerStats;

/* 世界管理器结构体（模拟多级指针中间层） */
typedef struct {
    uint32_t zone_id;       /* +0x00: 当前区域编号 */
    uint32_t reserved;      /* +0x04: 对齐填充 */
    PlayerStats *player;    /* +0x08: 指向堆上 PlayerStats 的指针 */
} WorldManager;

/* 全局静态指针（相当于 CE 中的模块静态基址 "mini_rpg_target"+BaseOffset） */
WorldManager *g_world = NULL;

int main(void) {
    /* 1. 在堆上动态分配世界管理器与玩家对象（每次运行地址因 ASLR 而变） */
    g_world = (WorldManager *)malloc(sizeof(WorldManager));
    if (!g_world) return 1;

    g_world->zone_id = 101;
    g_world->reserved = 0;
    g_world->player = (PlayerStats *)malloc(sizeof(PlayerStats));
    if (!g_world->player) return 1;

    /* 初始化角色属性 */
    g_world->player->max_hp  = 100;
    g_world->player->hp      = 100;
    g_world->player->stamina = 80;
    g_world->player->gold    = 500;

    /* 打印静态指针链结构与当前各字段虚拟地址，便于对照 Cheat Table 理解 */
    printf("=== Mini RPG 本地单机教学靶标 ===\n");
    printf("[静态入口] &g_world              = %p\n", (void *)&g_world);
    printf("[一级解引] g_world               = %p\n", (void *)g_world);
    printf("[二级解引] g_world->player       = %p (偏移 +0x08)\n", (void *)g_world->player);
    printf("  ├─ hp      地址 = %p (偏移 +0x04) | 初值 = %d\n",
           (void *)&g_world->player->hp, g_world->player->hp);
    printf("  ├─ stamina 地址 = %p (偏移 +0x08) | 初值 = %d\n",
           (void *)&g_world->player->stamina, g_world->player->stamina);
    printf("  └─ gold    地址 = %p (偏移 +0x0C) | 初值 = %d\n",
           (void *)&g_world->player->gold, g_world->player->gold);

    /* 模拟战斗中受到一次 25 点伤害并拾取 120 金币 */
    g_world->player->hp   -= 25;
    g_world->player->gold += 120;
    printf("\n[事件更新] 受击 -25 HP, 拾取 +120 Gold\n");
    printf("  当前状态: HP=%d/%d, Stamina=%d, Gold=%d\n",
           g_world->player->hp, g_world->player->max_hp,
           g_world->player->stamina, g_world->player->gold);

    free(g_world->player);
    free(g_world);
    return 0;
}
```

编译并在本地运行（GCC 13.3，Linux x86-64 实测输出；Windows MinGW/MSVC 同理）：

```bash
gcc -Wall -Wextra -O0 -g mini_rpg_target.c -o mini_rpg_target
./mini_rpg_target
```

实测运行输出：

```text
=== Mini RPG 本地单机教学靶标 ===
[静态入口] &g_world              = 0x581cdbe2e018
[一级解引] g_world               = 0x581d1adf72a0
[二级解引] g_world->player       = 0x581d1adf72c0 (偏移 +0x08)
  ├─ hp      地址 = 0x581d1adf72c4 (偏移 +0x04) | 初值 = 100
  ├─ stamina 地址 = 0x581d1adf72c8 (偏移 +0x08) | 初值 = 80
  └─ gold    地址 = 0x581d1adf72cc (偏移 +0x0C) | 初值 = 500

[事件更新] 受击 -25 HP, 拾取 +120 Gold
  当前状态: HP=75/100, Stamina=80, Gold=620
```

观察输出结果：`&g_world` 落在程序自身的 `.bss` 静态数据段（相对模块基址偏移恒定），而 `g_world` 与 `g_world->player` 位于动态堆上。无论你重启程序多少次，只要 `.CT` 保存的是 `模块基址+静态偏移 -> +0x8 -> +0x4`，Cheat Engine 就能在加载表的瞬间自动还原出 `hp` 的最新地址。

### 实验 2：`.CT` 静态审计工具与冻结竞态模拟器（`ct_hotkey_lab.py`）

将第四节的 XML 保存为 `mini_rpg_demo.CT`，然后运行以下 Python 3 脚本：

```python
#!/usr/bin/env python3
"""
Cheat Table (.CT) XML 安全审计解析器 + 数值冻结竞态条件（Race Condition）教学模拟器
用途：无需打开商业游戏，在本地验证 .CT 结构解析、安全脚本检测与定时冻结的底层局限。
"""
import xml.etree.ElementTree as ET

# 常用 Windows Virtual-Key (VK) 键码映射表（与 CE XML 中的 <Key> 十进制值一致）
VK_MAP = {
    17: "Ctrl", 16: "Shift", 18: "Alt",
    96: "Numpad 0", 97: "Numpad 1", 98: "Numpad 2",
    112: "F1", 113: "F2", 114: "F3", 115: "F4",
}


def audit_cheat_table(ct_path: str) -> None:
    """解析并静态审计 .CT 文件：打印层级、指针链、热键与潜在 Lua 脚本风险。"""
    tree = ET.parse(ct_path)
    root = tree.getroot()
    ver = root.attrib.get("CheatEngineTableVersion", "unknown")
    print(f"=== Cheat Table 静态解析报告 (CE Table Version: {ver}) ===")

    # 1. 安全检查：是否存在打开时可能自动执行的 <LuaScript>
    lua_node = root.find("LuaScript")
    if lua_node is not None and (lua_node.text or "").strip():
        print("[!] 警告：检测到内嵌 <LuaScript> 代码块，运行前请务必人工逐行审查！")
    else:
        print("[+] 安全检查通过：未包含内嵌 <LuaScript> 代码块。")

    # 2. 递归遍历 CheatEntries 树状结构
    def walk_entries(parent, depth=0):
        entries = parent.find("CheatEntries")
        if entries is None:
            return
        indent = "  " * depth
        for entry in entries.findall("CheatEntry"):
            desc = (entry.findtext("Description") or "").strip('"')
            is_group = entry.findtext("GroupHeader") == "1"
            color = entry.findtext("Color") or "默认"

            if is_group:
                opts = entry.find("Options")
                opt_str = ", ".join(
                    f"{k}={v}" for k, v in (opts.attrib.items() if opts is not None else [])
                )
                print(f"{indent}[分组] {desc} | 颜色(BGR)=#{color} | 选项: {opt_str}")
            else:
                addr = entry.findtext("Address") or "N/A"
                vtype = entry.findtext("VariableType") or "N/A"
                # 注意：CE XML 中 <Offsets> 由内向外存储，展示解引用顺序时需 reversed()
                offsets = [o.text for o in entry.findall("Offsets/Offset")]
                chain = f"{addr}" + "".join(f" -> +0x{off}" for off in reversed(offsets))
                print(f"{indent}[条目] {desc} | 类型={vtype} | 颜色(BGR)=#{color}")
                print(f"{indent}       指针链: {chain}")

                # 解析该条目的所有热键配置
                for hk in entry.findall("Hotkeys/Hotkey"):
                    action = hk.findtext("Action")
                    val = hk.findtext("Value")
                    keys = [VK_MAP.get(int(k.text), f"VK_{k.text}") for k in hk.findall("Keys/Key")]
                    val_info = f" -> 目标值={val}" if val else ""
                    print(f"{indent}       热键: [{' + '.join(keys)}] 动作={action}{val_info}")

            walk_entries(entry, depth + 1)

    walk_entries(root)


def simulate_freeze_race(max_hp: int, freeze_interval_ms: int,
                         hit_interval_ms: int, hit_damage: int, total_ms: int) -> None:
    """
    模拟 Cheat Engine 的定时冻结（Timer Write-back）与游戏伤害结算之间的竞态条件。
    每隔 freeze_interval_ms 将 HP 写回 max_hp；每隔 hit_interval_ms 扣除一次 hit_damage。
    """
    hp = max_hp
    alive = True
    print(f"\n--- 场景模拟: MaxHP={max_hp}, Freeze={freeze_interval_ms}ms, "
          f"受击={hit_damage} dmg / 每 {hit_interval_ms}ms ---")
    for t in range(1, total_ms + 1):
        # 1. 游戏逻辑结算伤害
        if t % hit_interval_ms == 0:
            hp -= hit_damage
            print(f"  t={t:3d}ms [游戏伤害] -{hit_damage} -> 当前 HP={hp}")
            if hp <= 0:
                print(f"  t={t:3d}ms [角色阵亡] HP <= 0 触发死亡状态！（在下次冻结写回前已被秒杀）")
                alive = False
                break
        # 2. Cheat Engine 冻结定时器写回（WriteProcessMemory）
        if t % freeze_interval_ms == 0:
            hp = max_hp
            print(f"  t={t:3d}ms [CE 冻结写回] WriteProcessMemory -> HP 恢复为 {hp}")
    if alive:
        print(f"  ==> 结论：在 {total_ms}ms 测试窗口内，冻结成功保住角色存活（最终 HP={hp}）。")


if __name__ == "__main__":
    audit_cheat_table("mini_rpg_demo.CT")
    # 场景 A：持续小伤害（每次 30 点，每 60ms 一次），100ms 冻结足以覆盖
    simulate_freeze_race(max_hp=100, freeze_interval_ms=100, hit_interval_ms=60, hit_damage=30, total_ms=250)
    # 场景 B：单次致死高伤害（单发 120 点 > MaxHP 100），定时冻结发生竞态失效
    simulate_freeze_race(max_hp=100, freeze_interval_ms=100, hit_interval_ms=70, hit_damage=120, total_ms=250)
```

实测运行输出（Python 3.12.3）：

```text
=== Cheat Table 静态解析报告 (CE Table Version: 45) ===
[+] 安全检查通过：未包含内嵌 <LuaScript> 代码块。
[分组] [Group] 玩家生存与资源调试 (Mini RPG) | 颜色(BGR)=#0080FF | 选项: moHideChildren=1, moActivateChildrenAsWell=1, moDeactivateChildrenAsWell=1
  [条目] HP (当前生命值 - God Mode) | 类型=4 Bytes | 颜色(BGR)=#0000FF
         指针链: "mini_rpg_target.exe"+00004018 -> +0x8 -> +0x4
         热键: [F1] 动作=Toggle Activation
  [条目] Gold (金币资源) | 类型=4 Bytes | 颜色(BGR)=#008000
         指针链: "mini_rpg_target.exe"+00004018 -> +0x8 -> +0xC
         热键: [F2] 动作=Set Value -> 目标值=9999
         热键: [F3] 动作=Increase Value -> 目标值=500

--- 场景模拟: MaxHP=100, Freeze=100ms, 受击=30 dmg / 每 60ms ---
  t= 60ms [游戏伤害] -30 -> 当前 HP=70
  t=100ms [CE 冻结写回] WriteProcessMemory -> HP 恢复为 100
  t=120ms [游戏伤害] -30 -> 当前 HP=70
  t=180ms [游戏伤害] -30 -> 当前 HP=40
  t=200ms [CE 冻结写回] WriteProcessMemory -> HP 恢复为 100
  t=240ms [游戏伤害] -30 -> 当前 HP=70
  ==> 结论：在 250ms 测试窗口内，冻结成功保住角色存活（最终 HP=70）。

--- 场景模拟: MaxHP=100, Freeze=100ms, 受击=120 dmg / 每 70ms ---
  t= 70ms [游戏伤害] -120 -> 当前 HP=-20
  t= 70ms [角色阵亡] HP <= 0 触发死亡状态！（在下次冻结写回前已被秒杀）
```

这段输出非常清晰地验证了两个关键认知：第一，我们的 XML 审计器成功按逆向解引用顺序还原了指针链并核查了脚本安全性；第二，在 `t=70ms` 遭到单发 `120` 点致死伤害时，角色立刻死亡，根本撑不到 `t=100ms` 的下一次冻结写回！

---

## 六、蓝队与反作弊防御视角：如何防御内存冻结与数值篡改

站在游戏安全工程师与系统软件防御者的角度，理解了上述 `.CT` 冻结与热键修改机制后，如何构建可靠的防御防线？工程实践通常分为**服务端架构防御**与**客户端纵深检测**两个层面：

1. **根本防线：服务端权威架构（Server-Authoritative Architecture）**
   - 在任何联机多人游戏（MMORPG、竞技 FPS、MOBA）或涉及经济/排行榜的业务系统中，有一条铁律：**永远不要信任客户端内存（Never Trust the Client）**。
   - 真实的生命值扣除、金币增减、冷却计时全部由服务端维护与计算；客户端内存里的 `hp` 和 `gold` 只是用来驱动血条和 UI 文字的**只读展示副本（Display Copy）**。
   - 即使某人在客户端强行将 `hp` 冻结为 `9999`，结果也只是屏幕上出现“满血却突然倒地”的视觉不同步（Desync），对真实战局和服务器经济毫无影响。
2. **客户端纵深加固：内存权限收紧与数据完整性校验**
   - **内核句柄权限过滤**：现代合规反作弊驱动（如 EAC、BattlEye）常通过 Windows 内核回调 `ObRegisterCallbacks` 拦截外部未授权进程对游戏进程调用 `OpenProcess`，剥离 `PROCESS_VM_WRITE` 与 `PROCESS_VM_READ` 权限，使常规用户态 `WriteProcessMemory` 直接返回 `ACCESS_DENIED (0x5)`；
   - **XOR 加密与影子副本校验（Obfuscated + Shadow Value）**：对于需要防护篡改的关键本地状态，程序可不直接存储明文 `hp`，而是每帧轮换随机密钥存储 `enc_hp = hp ^ key`，同时维护一份校验副本 `shadow_hp`。每次逻辑更新必须通过唯一受控接口 `ApplyDamage()` 同步刷新两者与签名哈希；一旦外部工具直接用 `WriteProcessMemory` 篡改某块内存，下次读取发现校验失配，即可立刻触发异常上报或回滚。

---

## 课后动手小练习

### 练习 1：给一份“坏掉的” `.CT` XML 找茬
某学习者保存了一份单机靶标的 `.CT` 文件，但重启游戏后发现两条记录都出了问题：条目 A 显示 `??`，条目 B 按下 `F2` 却毫无反应，而且点击父分组时无法联动激活两个子项。请阅读下方 XML 片段，找出全部 **3 处缺陷**并给出修正方法：

```xml
<CheatEntry>
  <ID>0</ID>
  <Description>"玩家调试组"</Description>
  <Options moHideChildren="1"/>
  <GroupHeader>1</GroupHeader>
  <CheatEntries>
    <CheatEntry>
      <ID>1</ID>
      <Description>"HP"</Description>
      <VariableType>4 Bytes</VariableType>
      <Address>1E4B90C4</Address>
    </CheatEntry>
    <CheatEntry>
      <ID>2</ID>
      <Description>"Gold"</Description>
      <VariableType>4 Bytes</VariableType>
      <Address>"mini_rpg_target.exe"+00004018</Address>
      <Offsets><Offset>C</Offset><Offset>8</Offset></Offsets>
      <Hotkeys>
        <Hotkey>
          <Action>Set Value</Action>
          <Keys><Key>112</Key></Keys>
          <Value>9999</Value>
        </Hotkey>
      </Hotkeys>
    </CheatEntry>
  </CheatEntries>
</CheatEntry>
```

<details><summary>点击查看参考答案与解析</summary>

1. **缺陷 1（父分组无法联动激活子项）**：父节点的 `<Options moHideChildren="1"/>` 缺少属性 **`moActivateChildrenAsWell="1"`**。补齐为 `<Options moHideChildren="1" moActivateChildrenAsWell="1" moDeactivateChildrenAsWell="1"/>`（同时加上 `moDeactivateChildrenAsWell="1"` 才能在关闭父分组时一并取消子项冻结），即可实现父分组对全部子项的双向一键联动。
2. **缺陷 2（条目 A 重启后显示 `??`）**：`<Address>1E4B90C4</Address>` 保存的是上一局游戏运行时的**动态堆虚拟地址**而非多级指针链！重启后因 ASLR 与堆分配变化，该地址已失效甚至未映射。应替换为通过 GH105 指针扫描得到的模块静态入口与偏移链（如 `"mini_rpg_target.exe"+00004018` 配合 `<Offsets><Offset>4</Offset><Offset>8</Offset></Offsets>`）。
3. **缺陷 3（条目 B 按 `F2` 无反应）**：`<Key>112</Key>` 对应的 Windows Virtual-Key 键码是 **`VK_F1`（`0x70 = 112`）**，而不是 `F2`！将 `<Key>` 改为 **`113`（`0x71 = VK_F2`）** 即可响应 `F2` 键。

</details>

### 练习 2：冻结间隔与高频多段伤害的竞态推演
假设某单机靶标中，角色 `MaxHP = 100`，Cheat Engine 的 `Freeze Interval` 设置为默认的 **`100ms`**，开启普通的 `Toggle Activation` 锁定 `HP = 100`。现在 Boss 释放一段高频多段激光，**每 `30ms` 造成 `40` 点伤害**（即 `t = 30ms, 60ms, 90ms, 120ms...` 各扣 `40` 点）。
请问：
1. 角色会不会死？如果会，死在准确的第几毫秒？
2. 在不修改游戏代码的前提下，仅通过调整 Cheat Engine 的 `Freeze Interval`，至少需要将其调小到什么范围以内，才能保证在这个高频激光下不触发死亡？
3. 为什么说从工程可靠性角度，面对未知高爆发伤害最终仍需要学习进阶阶段的“代码注入（Code Injection）”？

<details><summary>点击查看参考答案与解析</summary>

1. **角色会死，且死在 `t = 90ms`！** 逐时间点推演：
   - `t = 30ms`：受击 `-40` → `HP = 60`（存活）
   - `t = 60ms`：受击 `-40` → `HP = 20`（存活）
   - `t = 90ms`：受击 `-40` → `HP = -20 <= 0`（**触发死亡判定！**）
   - CE 的第一次冻结写回发生在 `t = 100ms`，此时晚了 `10ms`，已经无法挽回死亡状态。
2. **调整 `Freeze Interval` 的条件**：必须保证在连续累计伤害达到或超过 `100`（也就是连续承受 3 次 `40` 伤害，耗时 `90ms`）之前，至少执行一次冻结回满！也就是说，只要相邻两次冻结写回之间最多承受 2 次伤害（累计 `80 < 100`），角色就能存活。在最坏相位对齐下，要求 `Freeze Interval < 60ms`（例如设为 `50ms` 或 `25ms`），即可确保每次血量最多掉到 `20` 就被写回 `100`。
3. **代码注入的不可替代性**：无论把 `Freeze Interval` 调到多小（哪怕 `1ms`），定时轮询都只能缩短竞态窗口而无法消除它——只要游戏出现**单次扣血 ≥ MaxHP** 的秒杀机制，或者高负载导致线程调度延迟，定时写回就会失效；而通过定位并修改扣血指令本身，可以从逻辑执行流内部彻底杜绝竞态。

</details>

### 练习 3：设计一套防内存篡改的最小客户端影子校验模型
假设你正在开发一款单机/弱联网独立游戏，希望防止普通用户用简单内存扫描器随意将本地内存里的 `gold` 字段直接改写为 `999999`。请用伪代码或 C/Python 设计一个包含 **动态异或掩码（XOR Mask） + 镜像校验和（Shadow Checksum）** 的受控属性封装结构，并简要说明它如何检测未经合法接口的外部 `WriteProcessMemory` 篡改。

<details><summary>点击查看参考答案与解析</summary>

一种经典轻量级防篡改封装（Python 演示，C/C++ 可直接内联实现）：

```python
import secrets


class ProtectedInt:
    """使用动态 XOR 掩码与影子哈希防范明文扫描与直接内存改写"""
    def __init__(self, initial: int):
        self._mask = secrets.randbits(32)
        self._enc_val = initial ^ self._mask
        # 影子校验值：将掩码与真实值混合计算，独立于单一明文字段
        self._shadow = (initial * 0x9E3779B1 + self._mask) & 0xFFFFFFFF

    def get(self) -> int:
        val = self._enc_val ^ self._mask
        expected_shadow = (val * 0x9E3779B1 + self._mask) & 0xFFFFFFFF
        if expected_shadow != self._shadow:
            raise RuntimeError("[Anti-Tamper] 检测到未经授权的内存数值篡改！")
        return val

    def add(self, delta: int) -> None:
        current = self.get()  # 修改前先校验当前值完整性
        updated = current + delta
        # 每次合法写入都轮换全新随机掩码，令基于静态密文的扫描失效
        self._mask = secrets.randbits(32)
        self._enc_val = updated ^ self._mask
        self._shadow = (updated * 0x9E3779B1 + self._mask) & 0xFFFFFFFF
```

- **防御机理**：
  1. 内存中根本不出现 `gold` 的明文数字，普通的 `Exact Value` 扫描无法直接命中有意义的数值；
  2. 即使攻击者通过 `Changed Value` 扫描找到 `_enc_val` 并用 `Set Value` 或 `Freeze` 强行覆写，由于 `_shadow` 未通过合法的 `add()` 接口同步重算，下一次调用 `get()` 就会立刻触发校验失败告警；
  3. **安全边界提醒**：客户端本地混淆只能提高逆向分析成本（对抗脚本小子与初级扫描），**无法替代服务端权威校验**——在联机核心经济系统中，最终裁决权仍必须牢牢掌握在服务端手中。

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[指针扫描与多级指针链定位实战](./06-cheat-engine-pointer-scanning-tutorial-gh105.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[定位三维空间坐标：未知初始值扫描与浮点数内存结构](./08-how-to-find-cheat-engine-coordinates-ghs107.md)

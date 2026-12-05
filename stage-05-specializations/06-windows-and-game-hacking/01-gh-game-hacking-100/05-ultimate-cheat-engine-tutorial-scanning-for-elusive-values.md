# 扫描“不可见”与难以捉摸的数值（Ultimate Cheat Engine Tutorial – Scanning for Elusive Values Part 1 | GH104）

> 📍 **当前位置**：[首页](../../../README.md) › [🧭 通关向导](../../../LEARNING-PATH.md) › [阶段 5](../../README.md) › [方向目录](../README.md) › [5.6.1 游戏内存分析入门（GH 100）](./README.md) › 第 5 / 9 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [阶段 5：细分方向进阶（6 大方向全深度展开）](../../README.md) |
> | **所属课程** | [5.6.1 Guided Hacking — Game Hacking 100 入门主线](./README.md)（第 5 / 9 课） |
> | **原视频 / 课程直达** | [YouTube: Ultimate Cheat Engine Tutorial – Scanning for Elusive Values Part 1 \| GH104](https://www.youtube.com/watch?v=NaGJXChkwGc&list=PLt9cUwGw6CYHfDY-vj1AFxfWCd5r9bPd4&index=5) ｜ [Guided Hacking 讨论帖](https://guidedhacking.com/threads/ultimate-cheat-engine-tutorial-scanning-for-elusive-values-part-1-gh104.18000/) |
> | **时长 / 章节范围** | 6:07（GH100 系列第 5 集 / GH104：未知初始值差分扫描、快捷键暂停进程与冻结失效根因） |
> | **前置知识** | 第 4 课（常见内存数据类型：`int32` / `float` / `double` 与字节序）、进程虚拟内存基础、Cheat Engine 精确值扫描流程 |
> | **资料溯源与严谨度标注** | 基于本集原视频元数据与对应核心逆向技术原理编写，原样本逐帧细节与偏移请对照原视频；原视频以单机游戏《仁王》（Nioh）的纯图形血条为教学案例，本文聚焦无数值 UI 状态的差分内存扫描原理、快捷键与线程挂起机制、冻结失效（UI 显示副本与轮询竞态）分析及防篡改架构视角，文内 C/Python 实验代码与输出均在本地 Linux 环境编译实测验证 |

## 本节学习目标

学完本课后，你将能够：

1. 解释为什么大量程序状态（纯进度条、蓄力槽、隐藏冷却或反向计数）无法通过 `Exact Value` 定位，并熟练运用 **未知初始值（Unknown Initial Value）+ 差分过滤（Unchanged / Decreased / Increased / Changed）** 的收敛策略。
2. 理解 Cheat Engine **快捷键（Hotkeys）** 与 **即时暂停进程（Pause Process）** 在处理高频动态变化内存时的必要性，以及底层操作系统线程挂起（Suspend）的工作机理与风险边界。
3. 从内存架构与主循环时序层面，彻底说清为什么在地址列表中勾选“冻结（Freeze）”后角色仍可能死亡，区分 **UI 显示副本（Display Copy）与核心逻辑值（Authoritative Value）** 以及 **轮询写入竞态窗口（Polling Race Window）**。
4. 通过本地自编译无害 C 模拟程序与 Python 差分扫描脚本，独立复现“去噪 -> 定位 -> 区分真实值与插值副本”的完整实验流程，并理解网络游戏 **服务端权威校验（Server-Authoritative Architecture）** 的防御意义。

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **Elusive Value** | 难以捉摸的数值 / 隐蔽值 | 在界面上没有明确数字显示（仅以图形进度条呈现），或底层采用归一化、缩放、反转编码存储的内存状态 |
| **Scan Type** | 扫描类型（过滤谓词） | 定义前后两次内存快照之间如何比较候选地址的规则（如精确、未知、未变化、增大、减小），与数据类型（Value Type）正交 |
| **Unknown Initial Value** | 未知初始值扫描 | 首次扫描不做数值筛选，而是将目标进程可读可写内存区域完整拍照生成基线快照（Baseline Snapshot） |
| **Unchanged Value Scan** | 未变化值扫描 | 对比当前内存与上一次快照，仅保留值完全相等的地址；是在静止状态下剔除帧率、计时器等动态噪声的最强工具 |
| **Increased / Decreased Value** | 增大值 / 减小值扫描 | 根据目标状态发生的单调方向（如受击扣血或回复加血）过滤候选集合，快速将百万级地址收敛至个位数 |
| **Changed Value Scan** | 变化值扫描 | 只要求新旧值不等而不预设增减方向；用于应对底层采用“已受伤害值”等反向存储逻辑的隐蔽变量 |
| **Process Pause / Suspend** | 进程暂停 / 线程挂起 | 通过操作系统内核接口挂起目标进程内全部业务线程，使程序主循环瞬间静止，避免快照采样期间出现数值撕裂或自动回复 |
| **Hotkey Binding** | 快捷键绑定 | 在 Cheat Engine 设置中为暂停与各类差分扫描绑定全局热键，无需切换窗口（Alt-Tab）即可在游戏画面内触发精确采样 |
| **Value Freezing (Polling)** | 数值冻结（轮询覆写） | Cheat Engine 后台定时器按固定毫秒周期反复将指定值写回目标地址的机制，并非真正拦截写入该地址的游戏指令 |
| **Display Copy / UI Shadow** | UI 显示副本 / 渲染影子值 | 引擎专门为界面平滑动画维护的派生变量（如血条缓动插值），修改它仅影响画面渲染，不改变底层死亡或战斗逻辑 |
| **Server-Authoritative Architecture** | 服务端权威架构 | 现代多人在线系统的核心安全模型：所有关键数值运算和生死裁决都在服务端完成，客户端内存仅作为表现层只读视图 |

---

## 一、为什么“精确值扫描”经常失效？隐藏数值的常见内存形态

在上一课（GH103）中，我们了解了整数与浮点数的底层字节编码：只要界面上清楚写着“生命值 `100`”或“弹药 `30`”，就能直接用 `Exact Value`（精确值扫描）在两三次操作内锁定地址。但在大量单机游戏与图形软件中，开发者往往出于沉浸感设计或引擎抽象，根本不会把原始数字印在屏幕上——例如本课原视频中提到的《仁王》（Nioh）血条，屏幕上只有一条随受击缩短、随服药变长的彩色进度条。

即便把界面上看到的进度条目测成“大约 70%”，直接搜 `70` 也几乎注定失败，原因在于程序内部对同一个视觉状态可能采用完全不同的**内存表示策略（Internal Representation）**：

1. **归一化浮点数（Normalized Float）**：引擎把满血记作 `1.0f`（IEEE-754 编码为 `0x3F800000`），半血记作 `0.5f`，甚至为了 Shader 渲染直接存成 `[0.0, 1.0]` 区间比例。
2. **自定义上限或定点数缩放（Scaled Integer）**：外观只有一小段血条，内部最大生命值可能是 `1250`、`3840` 或者放大 100 倍存储的 `10000`（防止整数除法丢失小数精度）。
3. **反向累加模型（Inverted Counter）**：部分引擎并不记录“剩余血量”，而是记录“累计已受伤害 `damage_taken`”（满血为 `0`，受伤时数值**增大**，达到 `max_hp` 触发死亡）。
4. **逻辑与表现分离（Split State）**：角色实体持有真实逻辑血量 `real_hp`，而 HUD 渲染模块额外持有一个带平滑插值动画的 `ui_bar_hp`。

> [!TIP]
> **逆向视角衔接**：在二进制逆向工程中，数据结构的“语义”永远由**读写它的机器指令**决定，而不是由 UI 界面决定。遇到没有数字的进度条、隐藏蓄力槽、AI 仇恨值或耐力条时，正确的思路不是去猜初始数字，而是转向**时间维度上的差分变化特征**——这就是 **Scan Type（扫描类型）** 的威力所在。

---

## 二、差分内存扫描原理：Unknown / Unchanged / Increased / Decreased 闭环

在 Cheat Engine 中，**Value Type（数据类型）** 决定了“按多少字节、用整数还是浮点去解释内存”，而 **Scan Type（扫描类型）** 决定了“如何比对第 $t$ 次快照与第 $t-1$ 次快照”。两者相互正交。面对完全未知初始数值的进度条，标准收敛流程由四大扫描谓词构成：

```mermaid
flowchart TD
    A["1. 选择候选数据类型: Float 或 4 Bytes / All"] --> B["2. 首次扫描: Unknown Initial Value 建立全量基线快照"]
    B --> C["3. 保持角色静止数秒, 不触发目标状态变化"]
    C --> D["4. 执行 Unchanged Value 扫描, 剔除帧计数/动画/时钟噪声"]
    D --> E{"候选地址数量是否仍过于庞大?"}
    E -- "是: 移动视角或等待更多帧后再去噪" --> C
    E -- "否: 主动触发目标状态变化" --> F["5. 触发掉血后扫描 Decreased Value"]
    F --> G["6. 再次静止并执行 Unchanged Value 排除短暂特效变量"]
    G --> H["7. 触发回血后扫描 Increased Value"]
    H --> I{"候选集合是否收敛到 10 个以内?"}
    I -- "否: 重复静止/掉血/回血循环" --> F
    I -- "是: 结合行为观察区分真实值与 UI 显示副本" --> J["8. 定位真实逻辑地址并记录特征"]
```

### 2.1 四大核心扫描谓词的工程分工

- **`Unknown Initial Value`（未知初始值）**：首次扫描会遍历目标进程所有具备可读可写权限（Windows 下通常为 `PAGE_READWRITE`）的虚拟内存页，将整片原始字节拷贝进 Cheat Engine 的临时缓冲区（可能高达数百 MB 到数 GB）。因此它仅执行一次，作为后续一切差分运算的起点。
- **`Unchanged Value`（未变化值）**：这是新手最容易忽略、却最关键的“降噪核武器”。现代游戏每一帧都会更新成千上万个内存单元：帧编号、经过时间（Delta Time）、粒子坐标、音频缓冲、光照矩阵。只要你在**血量不变**的情况下，原地旋转镜头、走动几步（注意不要耗尽体力或受伤）然后连续执行 2–3 次 `Unchanged Value`，就可以在完全不掉血的前提下把 80% 以上的动态噪声瞬间淘汰！
- **`Decreased Value`（减小值）与 `Increased Value`（增大值）**：当你让角色受到一次伤害时扫描 `Decreased Value`，再使用回复道具或回到存档点满血后扫描 `Increased Value`。将“增”与“减”交替组合，比单向连续扫描 `Decreased` 的收敛速度快几个数量级——因为大量单调递减的倒计时器会在你执行 `Increased Value` 时被一网打尽。
- **`Changed Value`（变化值）的妙用**：如果你执行了两轮 `Decreased` 后候选列表瞬间清零，除了检查数据类型（比如误把 `Float` 当成 `2 Bytes`）之外，极有可能是该游戏采用了**反向存储**（扣血时数值增大）。此时先用 `Changed Value` 捕获一切发生跳变的地址，再观察它们的数值走向即可真相大白。

> [!WARNING]
> **避坑指南：不要盲目在首次扫描就用 `All` 且不做对齐过滤**。
> 在 64 位大型程序中，以未对齐步长对所有数据类型执行 `Unknown Initial Value` 会消耗巨量内存与磁盘 I/O（Cheat Engine 需在硬盘写入巨大的 `.TMP` 快照缓存）。推荐策略是：优先勾选 `Fast Scan`（默认 4 字节对齐），先针对最常见的 **`Float`**（3D 引擎中血量/体力/坐标的首选类型）或 **`4 Bytes`** 单独扫描；若无果再扩展到 `Double` 或 `All`。此外，**在单次掉血后若屏幕血条带有缓慢滑动动画，切勿在动画尚未停稳时立刻扫描 `Unchanged Value`**，否则会把带缓动延迟的变量误删。

---

## 三、快捷键（Hotkeys）与即时暂停进程：攻克瞬态数值

原视频 GH104 重点强调了两个极大提升分析效率的实战技巧：**快捷键绑定** 与 **即时暂停进程（Pause Process）**。为什么鼠标点击 Cheat Engine 界面有时根本来不及？

假设你要分析一个快速自动恢复的精力条（Stamina）、翻滚无敌帧计时器，或者正在被敌人追击时的血条：
1. 你按下 `Alt+Tab` 切出游戏窗口的 0.5 秒内，精力条已经回满了，或者游戏自动弹出暂停菜单，导致内存中的 UI 状态与角色坐标剧烈变动；
2. 即使双显示器运行，在你移动鼠标去点 `Next Scan` 的瞬间，自动回血或持续掉血（中毒/流血 Debuff）已经让内存值越过了预期状态。

### 3.1 Cheat Engine 热键与暂停的正确配置思路

在 Cheat Engine 主界面进入 `Edit -> Settings -> Hotkeys`（设置 -> 快捷键），可以为高频操作绑定不会与目标程序冲突的组合键（例如小键盘按键或 `Ctrl+Alt+...`）：
- **Pause the selected process（暂停/恢复目标进程）**：一键冻结程序全部线程；
- **Unknown initial value / Unchanged value / Increased value / Decreased value**：无需切出窗口，直接通过热键完成扫描，甚至可配合声音提示（Play sound on scan）确认扫描已完成。

此外，在 `Settings -> Scan Settings` 中还可以勾选 `Pause the game while scanning`（扫描期间自动暂停游戏），保证内存快照采样期间画面静止。

### 3.2 底层原理：操作系统如何“瞬间暂停”一个进程？

从 Windows 系统底层（`ntdll.dll` / `kernel32.dll`）来看，进程本身只是一个资源容器，真正被 CPU 调度执行的是进程内的**线程（Threads）**。当 Cheat Engine 触发进程暂停时，其底层机制本质上是：
1. 枚举目标进程下的所有线程，调用挂起接口（如 `SuspendThread` 或更底层的 `NtSuspendProcess`），将目标进程每个线程的内核挂起计数（Suspend Count）加 1；
2. Windows 内核调度器随即不再向这些线程分配 CPU 时间片，目标程序的游戏主循环（Render Loop & Physics Tick）瞬间停留在当前指令处；
3. 此时目标进程虚拟地址空间内不再有并发写入，内存扫描器可以读取到**时间一致（Consistent）的干净快照**，彻底消除多字节数值读写撕裂（Torn Read）或快速自恢复问题；
4. 恢复运行时调用 `ResumeThread` / `NtResumeProcess` 将挂起计数减 1，程序从断点处无缝继续。

> [!WARNING]
> **系统稳定性与安全边界提醒**：
> 1. **切勿暂停系统关键进程**（如 `csrss.exe`、`lsass.exe`、`dwm.exe`），否则会导致桌面卡死或系统崩溃；
> 2. **切勿对联网游戏或受反作弊保护的程序执行挂起操作**：在线客户端通常具备心跳包（Heartbeat）与看门狗线程（Watchdog），挂起进程数秒就会触发服务端断线踢出，甚至被反作弊驱动标记为异常调试/注入行为。所有内存分析实验必须严格限制在**本地单机程序或自行编译的测试靶标**中进行。

---

## 四、为什么“冻结血量”后依然会死？两种经典根因拆解

在 GH104 的后半段，讲师专门提到了一个令无数初学者困惑的现象：明明已经扫到了血条地址，把它添加到下方地址栏并勾选了最左侧的冻结复选框（`Active`），可挨了一记重击后角色还是当场倒地了！这背后通常藏着两大计算机系统原理层面的原因：

### 4.1 根因一：只找到了 UI 显示副本（Display Copy），而非真实逻辑值

许多游戏采用 **MVC（模型-视图-控制器）** 或缓动插值设计：每当玩家受伤，游戏逻辑层瞬间扣减 `real_hp`，而渲染层每帧按比例把 `ui_bar_hp` 往 `real_hp` 靠拢，制造出“血条丝滑回落（红白双色残影）”的视觉效果。
如果你不小心只锁定并冻结了 `ui_bar_hp`，你会看到屏幕上的血条永远满格，但只要真实逻辑层的 `real_hp` 扣减到 `<= 0`，判定模块依然会立刻触发 `OnPlayerDeath()`！

### 4.2 根因二：Cheat Engine 冻结本质上是“定时轮询覆写”，存在竞态窗口

很多人误以为在 Cheat Engine 里勾选 `Freeze` 就像给内存加了“写保护锁”。事实上，标准冻结机制只是 Cheat Engine 启动了一个后台计时器（默认间隔约 `100ms`，可在 `Settings -> General Settings -> Freeze interval` 查看），每隔固定时间把设定值再写回目标地址一次。看下面的时序对比图就能秒懂致命漏洞所在：

```text
时间轴 (ms)      0ms         16ms         33ms         50ms                    100ms
                 |            |            |            |                       |
[游戏主循环 60Hz]  |-- Frame 1 -|-- Frame 2 -|-- Frame 3 -|-----------------------|
                 |  real_hp   |  遭受重击!  | 死亡判定检查  |                       |
                 |  = 100.0   |  hp -= 120 | if (hp<=0) |                       |
                 |            |  hp = -20  |  -> DIE()! |                       |
                 v            v            v            |                       v
[CE 冻结定时器]   [写入 100.0] ........................(竞态空窗期: 未触发)....... [写入 100.0 -> 太晚了!]
```

从时序图可以看到：
- **小额持续伤害**：每次掉血 `20`，只要在连续掉 5 次之前（约 80ms 内）CE 轮询写入一次 `100.0`，角色看似“死不了”；
- **单次致死伤害（One-Shot）或高频连击**：单帧内扣血量超过当前上限（如 `100 - 120 = -20`），在同一帧紧接着执行的 `if (real_hp <= 0) die();` 判定分支就已经成立，根本等不到下一个 100ms 周期的轮询写回！

因此，原视频指出：想理解并分析“真正的（Real）”无敌/防扣血机制，不能只停留在静态数据地址的轮询覆写上，而需要更进一步——**分析访问/修改该内存地址的代码指令（Code Analysis）**，找出真正执行减法与死亡判定的逻辑分支（或把上限/当前值调整到远超单次伤害，并在后续课程中通过反汇编追踪代码）。

> [!TIP]
> **逆向视角衔接**：如何快速分辨候选列表里剩下的两个相似地址，哪个是真实逻辑值 `real_hp`，哪个只是界面缓存 `ui_bar_hp`？最稳妥的方法是观察它们在**受击后紧接着静止的 1~2 秒内**的数值变化：`real_hp` 会在受击那一帧立刻一步跌到位，之后纹丝不动；而带缓动动画的 `ui_bar_hp` 往往在受击后还会连续微调十几帧才趋于稳定。更进一步，在调试器中查看“谁读取/写入了该地址”，被渲染函数（HUD/Draw）单独读取的通常是显示副本，而被战斗伤害与死亡检测函数共同访问的才是核心状态！

---

## 五、本地无害实操实验：手写单机角色模型与 Python 差分扫描引擎

为了在不依赖任何第三方商业游戏、不触碰任何线上受保护进程的前提下把 GH104 的核心机制彻底吃透，我们在本地搭建一个完全透明、100% 可复现的双文件实验：
1. `elusive_lab.c`：模拟一款单机游戏的角色状态结构体，内部同时包含**每帧抖动的噪声字段**、**0.0~1.0 归一化隐藏血量 `real_hp`**、**带平滑插值的显示副本 `ui_bar_hp`** 以及**反向累加受伤值 `damage_taken`**，并在关键时间点导出内存镜像；
2. `diff_scanner.py`：用纯 Python 实现 Cheat Engine 的核心差分扫描算法（`Unknown -> Unchanged -> Decreased -> Increased / Changed`），亲眼见证候选集如何一步步收敛，以及为什么 `int32` 扫描有时会意外命中正浮点数！

### 5.1 编写并编译本地模拟靶标（`elusive_lab.c`）

```c
#include <stdio.h>
#include <stdint.h>
#include <string.h>

/* 模拟一款单机动作游戏的角色状态结构体（存在多种“不可见”数值表达方式） */
typedef struct {
    uint32_t frame_tick;    /* 噪声 1：每帧自增的帧计数器 */
    float    camera_yaw;    /* 噪声 2：微幅抖动的摄像机朝向 */
    float    real_hp;       /* 隐藏真实血量：内部以 0.0~1.0 归一化浮点存储 */
    float    ui_bar_hp;     /* 血条显示副本：延迟追随 real_hp（用于演示冻结失效） */
    int32_t  damage_taken;  /* 反向累计受伤值：掉血时反而增大（0 -> 100） */
    uint32_t is_alive;      /* 存活标志位：real_hp <= 0.0f 时置为 0 */
} PlayerState;

/* 将结构体当前内存镜像保存为二进制快照，模拟内存扫描器抓取进程页面 */
static void dump_snapshot(const char *path, const PlayerState *st) {
    FILE *fp = fopen(path, "wb");
    if (!fp) return;
    fwrite(st, sizeof(PlayerState), 1, fp);
    fclose(fp);
}

/* 模拟游戏主循环的一帧更新（含 UI 插值与噪声变化） */
static void tick_frame(PlayerState *st, float cam_delta) {
    st->frame_tick += 1;
    st->camera_yaw += cam_delta;
    /* UI 血条以 50% 速率平滑追随真实血量 */
    st->ui_bar_hp += (st->real_hp - st->ui_bar_hp) * 0.5f;
    if (st->real_hp <= 0.0f) {
        st->real_hp = 0.0f;
        st->is_alive = 0;
    }
}

int main(void) {
    PlayerState p = {
        .frame_tick   = 1000,
        .camera_yaw   = 45.0f,
        .real_hp      = 1.00f,   /* 满血 = 1.00（UI 上只画血条，不显示数字） */
        .ui_bar_hp    = 1.00f,
        .damage_taken = 0,
        .is_alive     = 1
    };

    /* 阶段 0：初始满血（对应 Unknown Initial Value 建立基线） */
    dump_snapshot("/tmp/snap_0_init.bin", &p);

    /* 阶段 1：角色原地静止 3 帧（对应 Unchanged Value 去噪扫描） */
    tick_frame(&p, 0.25f);
    tick_frame(&p, -0.10f);
    tick_frame(&p, 0.15f);
    dump_snapshot("/tmp/snap_1_idle.bin", &p);

    /* 阶段 2：受到一次攻击，扣 30% 血量（对应 Decreased Value 扫描） */
    p.real_hp -= 0.30f;
    p.damage_taken += 30;
    tick_frame(&p, 0.40f);
    dump_snapshot("/tmp/snap_2_hit.bin", &p);

    /* 阶段 3：使用回复道具，回血 20%（对应 Increased Value 扫描） */
    p.real_hp += 0.20f;
    p.damage_taken -= 20;
    tick_frame(&p, -0.20f);
    dump_snapshot("/tmp/snap_3_heal.bin", &p);

    printf("结构体总大小: %zu 字节\n", sizeof(PlayerState));
    printf("各字段偏移: frame_tick=+0x%02zx, camera_yaw=+0x%02zx, real_hp=+0x%02zx, "
           "ui_bar_hp=+0x%02zx, damage_taken=+0x%02zx, is_alive=+0x%02zx\n",
           (size_t)((uint8_t *)&p.frame_tick   - (uint8_t *)&p),
           (size_t)((uint8_t *)&p.camera_yaw   - (uint8_t *)&p),
           (size_t)((uint8_t *)&p.real_hp      - (uint8_t *)&p),
           (size_t)((uint8_t *)&p.ui_bar_hp    - (uint8_t *)&p),
           (size_t)((uint8_t *)&p.damage_taken - (uint8_t *)&p),
           (size_t)((uint8_t *)&p.is_alive     - (uint8_t *)&p));

    /* 复现“只冻结 UI 显示副本，未锁定真实血量”导致依然死亡的现象 */
    printf("演示“仅冻结 UI 副本仍会死亡”场景:\n");
    p.real_hp -= 0.95f;       /* 单次重击导致真实血量低于 0 */
    p.ui_bar_hp = 1.00f;      /* 模拟只把 ui_bar_hp 强行写回满血 */
    tick_frame(&p, 0.0f);
    printf("  -> real_hp=%.2f, ui_bar_hp=%.2f, is_alive=%u (角色依然判定死亡!)\n",
           p.real_hp, p.ui_bar_hp, p.is_alive);
    return 0;
}
```

### 5.2 编写 Python 差分扫描模拟器（`diff_scanner.py`）

```python
import struct
from pathlib import Path

def read_values(blob: bytes, fmt: str, step: int = 4) -> dict[int, float | int]:
    """按指定数据类型（'<f' 为小端 float32，'<i' 为小端 int32）读取 4 字节对齐的所有槽位"""
    size = struct.calcsize(fmt)
    return {
        off: struct.unpack_from(fmt, blob, off)[0]
        for off in range(0, len(blob) - size + 1, step)
    }

def filter_candidates(prev: dict, curr: dict, candidates: set, mode: str) -> set:
    """实现 Cheat Engine 差分扫描的核心过滤谓词"""
    next_cands = set()
    for off in candidates:
        a, b = prev[off], curr[off]
        if mode == "unchanged" and b == a:
            next_cands.add(off)
        elif mode == "decreased" and b < a:
            next_cands.add(off)
        elif mode == "increased" and b > a:
            next_cands.add(off)
        elif mode == "changed" and b != a:
            next_cands.add(off)
    return next_cands

# 加载 4 个阶段的内存快照
snaps = [
    Path("/tmp/snap_0_init.bin").read_bytes(),  # 初始满血
    Path("/tmp/snap_1_idle.bin").read_bytes(),  # 静止 3 帧
    Path("/tmp/snap_2_hit.bin").read_bytes(),   # 受伤扣血
    Path("/tmp/snap_3_heal.bin").read_bytes(),  # 道具回血
]

# 实验 A：标准浮点差分扫描（Unknown -> Unchanged -> Decreased -> Increased）
print("=== 实验 A：按 Float32 扫描正向隐藏血量 ===")
vals_f = [read_values(s, "<f") for s in snaps]
cands = set(vals_f[0].keys())
print(f"[Step 0 - Unknown Initial] 候选偏移数: {len(cands)} -> {[hex(x) for x in sorted(cands)]}")

cands = filter_candidates(vals_f[0], vals_f[1], cands, "unchanged")
print(f"[Step 1 - Unchanged]       排除帧噪声后: {[hex(x) for x in sorted(cands)]}")

cands = filter_candidates(vals_f[1], vals_f[2], cands, "decreased")
print(f"[Step 2 - Decreased]       受伤掉血后:   {[hex(x) for x in sorted(cands)]}")

cands = filter_candidates(vals_f[2], vals_f[3], cands, "increased")
print(f"[Step 3 - Increased]       道具回血后:   {[hex(x) for x in sorted(cands)]}")
for off in sorted(cands):
    trace = [round(v[off], 3) for v in vals_f]
    print(f"  命中偏移 +0x{off:02x} (float32): 轨迹 {trace}")

# 实验 B：采用 Changed 谓词捕获反向计数（同时观察浮点在 int32 下的映射现象）
print("\n=== 实验 B：按 Int32 + Changed 扫描发现反向字段 ===")
vals_i = [read_values(s, "<i") for s in snaps]
cands_i = set(vals_i[0].keys())
cands_i = filter_candidates(vals_i[0], vals_i[1], cands_i, "unchanged")
cands_i = filter_candidates(vals_i[1], vals_i[2], cands_i, "changed")
cands_i = filter_candidates(vals_i[2], vals_i[3], cands_i, "changed")
for off in sorted(cands_i):
    trace = [v[off] for v in vals_i]
    print(f"  命中偏移 +0x{off:02x} (int32):   轨迹 {trace}")
```

### 5.3 本地编译与实测输出

在终端（`/tmp` 目录）编译运行上述两个程序：

```bash
gcc -Wall -Wextra -O0 /tmp/elusive_lab.c -o /tmp/elusive_lab && /tmp/elusive_lab
python3 /tmp/diff_scanner.py
```

真实运行输出如下：

```text
结构体总大小: 24 字节
各字段偏移: frame_tick=+0x00, camera_yaw=+0x04, real_hp=+0x08, ui_bar_hp=+0x0c, damage_taken=+0x10, is_alive=+0x14
演示“仅冻结 UI 副本仍会死亡”场景:
  -> real_hp=0.00, ui_bar_hp=0.48, is_alive=0 (角色依然判定死亡!)
=== 实验 A：按 Float32 扫描正向隐藏血量 ===
[Step 0 - Unknown Initial] 候选偏移数: 6 -> ['0x0', '0x4', '0x8', '0xc', '0x10', '0x14']
[Step 1 - Unchanged]       排除帧噪声后: ['0x8', '0xc', '0x10', '0x14']
[Step 2 - Decreased]       受伤掉血后:   ['0x8', '0xc']
[Step 3 - Increased]       道具回血后:   ['0x8', '0xc']
  命中偏移 +0x08 (float32): 轨迹 [1.0, 1.0, 0.7, 0.9]
  命中偏移 +0x0c (float32): 轨迹 [1.0, 1.0, 0.85, 0.875]

=== 实验 B：按 Int32 + Changed 扫描发现反向字段 ===
  命中偏移 +0x08 (int32):   轨迹 [1065353216, 1065353216, 1060320051, 1063675494]
  命中偏移 +0x0c (int32):   轨迹 [1065353216, 1065353216, 1062836634, 1063256064]
  命中偏移 +0x10 (int32):   轨迹 [0, 0, 30, 10]
```

**实验结果深度解读（三个极其珍贵的实战现象）**：
1. **`Unchanged` 的精准去噪**：Step 1 直接淘汰了 `+0x00`（`frame_tick`）和 `+0x04`（`camera_yaw`）；
2. **真实值与 UI 副本并存**：Step 3 结束后同时留下 `+0x08`（`[1.0, 1.0, 0.7, 0.9]`，步进干净整齐）与 `+0x0c`（`[1.0, 1.0, 0.85, 0.875]`，存在滞后插值尾数），正如真实游戏里经常出现“两三个看起来都在跟着掉血/回血的地址”；
3. **IEEE-754 正浮点数的整数单调性彩蛋**：在实验 B 中，尽管我们按 `int32` 扫描，但 `+0x08` 依然跳了出来，呈现为 `1065353216 -> 1060320051 -> 1063675494`！这是因为 IEEE-754 标准故意把**符号位放在最高位、阶码（偏置编码）放在次高位、尾数放在低位**，使得任意两个正浮点数满足“按无符号/有符号 32 位整数解释时大小顺序完全一致”（`1.0f == 0x3F800000 == 1065353216`）。在逆向实战中，如果你用 `4 Bytes` 扫出一堆 `1065353216`、`1120403456`（`100.0f`）左右的十亿级整数，立刻把该地址的显示类型切换成 `Float`，往往能直接命中真正的浮点变量！

---

## 六、防御与反作弊架构视角：为什么客户端内存本质上不可信？

站在游戏安全工程师与蓝队防御的立场上，本课所展示的差分内存扫描技术恰恰证明了一个铁律：**只要关键游戏状态以明文、单调变化的方式存放在客户端本地内存中，即便界面上完全不显示具体数字，也无法阻止本地扫描器将其定位。**

现代软件与在线游戏主要从以下两个层级构筑防御体系：

1. **架构层根本防御 —— 服务端权威模型（Server-Authoritative Architecture）**
   - 客户端只向服务端发送“操作意图”（例如“玩家按下跳跃/释放技能”），由服务端独立计算碰撞、伤害公式、血量扣减与死亡状态，再把结果同步回客户端用于绘制血条；
   - 此时客户端本地的 `real_hp` 实质上已经退化成了**纯粹的 UI 显示副本**。即便本地将其强行锁死在满血，服务端依然会在血量归零时判定角色死亡并强制同步状态，从根源上杜绝客户端数值篡改。
2. **客户端纵深加固 —— 内存混淆与完整性自检（单机防作弊 / 商业保护常见思路）**
   - **异或/动态盐值掩码（XOR / Salted Storage）**：内存里不直接存 `hp`，而是存 `encoded_hp = raw_bits ^ dynamic_salt`，每次写入后更换随机 `salt`。这直接破坏了内存值与真实语义之间的**单调增减关系**，使 `Increased` / `Decreased` 差分扫描失效（不过仍可能被 `Changed` 或静态反编译追踪到加解密函数）；
   - **多副本交叉校验（Shadow Checksum）**：维护主值与加密校验和（如 `hash(hp, secret_key)`），在伤害结算或主循环关键节点比对一致性，一旦发现非游戏代码路径引发的外部静默篡改即触发安全响应。

> [!TIP]
> **逆向视角衔接**：当你作为安全研究员审计一款带基础混淆的单机程序，发现 `Increased` / `Decreased` 全部失效时，优先改用 **`Unchanged` + `Changed`** 组合缩小范围——因为即便经过 XOR 掩码加密，只要状态没变（且未每帧主动重加密），内存字节仍保持不变；状态一变，密文字节必然跳变！

---

## 课后动手小练习

### 练习 1：选择最优的差分扫描序列
某单机游戏中有一条隐藏的“毒素累积槽”：平时完全隐藏不显示，只有中招后才会出现进度条，且不解毒时会随时间**自动缓慢衰减**。你想定位该数值在内存中的位置，但发现切出窗口点鼠标的功夫毒素就掉光了。请设计一套完整的扫描策略（包含快捷键、暂停时机与 Scan Type 组合）。

<details><summary>点击查看参考答案与解析</summary>

1. **前期准备**：在 Cheat Engine 的 `Settings -> Hotkeys` 中绑定 `Pause the selected process`（如 `Num 0`）、`Unknown initial value`（`Num 1`）、`Unchanged value`（`Num 2`）、`Decreased value`（`Num 3`）和 `Increased value`（`Num 4`）。
2. **建立基线并去噪**：在**未中毒的安全状态**（毒素值恒为 0），按下热键执行 `Unknown Initial Value`（优先选 `Float`）；保持角色走动几步（不要中毒），连续按 2–3 次 `Unchanged Value` 热键，剔除坐标、帧数、计时器噪声。
3. **捕获瞬态升高**：让角色触发一次中毒，在毒素槽刚跳出来的瞬间立刻按 **`Pause` 热键暂停进程**，确保数值不会继续自动衰减，随后按 **`Increased Value`**（如果不确定正向还是反向，优先按 **`Changed Value`**）完成采样。
4. **验证衰减收敛**：取消暂停让游戏运行 1 秒使毒素自然下降一点，再次按下 **`Pause` + `Decreased Value`**；重复 2–3 轮“再次中毒暂停扫 `Increased` -> 放行衰减暂停扫 `Decreased`”，即可稳定收敛到目标地址。

</details>

### 练习 2：解读“十亿级整数”异常候选值
你在某本地单机测试程序中按 `4 Bytes`（32 位有符号整数）执行 `Unknown -> Unchanged -> Decreased` 扫描，最终得到一个地址，其在满状态、半状态和四分之一状态下的十进制读数依次为：`1120403456`、`1112014848`、`1103626240`。请判断它最可能是什么真实数据类型，并换算出对应的三个实际数值。

<details><summary>点击查看参考答案与解析</summary>

该地址真实存储的是 **32 位 IEEE-754 单精度浮点数（`float`）**，由于正浮点数的位模式与 32 位整数保持严格单调序，因此被 `4 Bytes` 差分扫描一并捕获。

将三个十进制整数转换为十六进制并按 IEEE-754 浮点解码（可用 Python `struct.unpack('<f', struct.pack('<I', val))[0]` 验证）：
- `1120403456` = `0x42C80000` -> **`100.0f`**（满状态）
- `1112014848` = `0x42480000` -> **`50.0f`**（半状态）
- `1103626240` = `0x41C80000` -> **`25.0f`**（四分之一状态）

**实战经验**：遇到 `1065353216`（`1.0f`）到 `1148846080`（`1000.0f`）区间内规律跳动的 4 字节整数，第一时间右键将其类型切换为 `Float`！

</details>

### 练习 3：改造本地 C 实验，理解“轮询冻结失效”
回到第 5 节的 `elusive_lab.c`，假设我们不仅找到了 `real_hp`（`+0x08`），还编写了一个模拟定时器的外部逻辑，每经过 5 帧就把 `real_hp` 重置为 `1.0f`。请思考：
1. 若敌人每帧造成 `0.15f` 持续伤害，角色会在第 5 帧前死亡吗？
2. 若敌人发动一次伤害为 `1.20f` 的单帧必杀技，角色会死亡吗？为什么？
3. 从游戏开发者角度看，如果你在设计一款多人联机动作游戏，应当如何防止客户端篡改 `real_hp`？

<details><summary>点击查看参考答案与解析</summary>

1. **不会死亡**：每帧扣血 `0.15f`，经过 4 帧总共扣 `0.60f`，剩余 `real_hp = 0.40f > 0.0f`，第 5 帧定时器将其重置回 `1.0f`，轮询覆写掩盖了伤害累积。
2. **会立刻死亡**：单帧必杀技在同一帧内将 `real_hp` 变为 `1.00f - 1.20f = -0.20f`，紧接着本帧主循环执行 `if (st->real_hp <= 0.0f) st->is_alive = 0;` 直接触发死亡状态；等到第 5 帧定时器再次写回 `1.0f` 时，`is_alive` 早已归零且死亡事件已分发。这正是 Cheat Engine 轮询冻结面对大额单次伤害失效的本质原因。
3. **多人游戏防御原则**：必须采用 **服务端权威架构（Server-Authoritative）**。所有攻击命中判定、伤害减免公式、血量扣除与死亡状态切换均只在服务端执行；客户端收到的血量数据仅用于驱动本地 UI 血条与受击动画，即便本地内存被修改也无法影响服务端对玩家存活状态的权威判定。

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[Cheat Engine 入门实战（下）：内存数据类型与 Memory Viewer…](./04-ultimate-cheat-engine-beginner-tutorial-part-2-value-types.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[指针扫描与多级指针链定位实战](./06-cheat-engine-pointer-scanning-tutorial-gh105.md)

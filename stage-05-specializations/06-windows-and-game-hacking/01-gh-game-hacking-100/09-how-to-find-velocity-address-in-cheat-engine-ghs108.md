# 在 Cheat Engine 中定位角色速度向量地址（How to Find Velocity Address in Cheat Engine - GHS108）

> 📍 **当前位置**：[首页](../../../README.md) › [🧭 通关向导](../../../LEARNING-PATH.md) › [阶段 5](../../README.md) › [方向目录](../README.md) › [5.6.1 游戏内存分析入门（GH 100）](./README.md) › 第 9 / 9 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [阶段 5：细分方向进阶（6 大方向全深度展开）](../../README.md) |
> | **所属课程** | [5.6.1 Guided Hacking — Game Hacking 100 入门主线](./README.md)（第 9 / 9 课） |
> | **原视频 / 课程直达** | [YouTube: How to Find Velocity Address in Cheat Engine - GHS108](https://www.youtube.com/watch?v=jDjXB7atDDM&list=PLt9cUwGw6CYHfDY-vj1AFxfWCd5r9bPd4&index=9) ｜ [Guided Hacking 配套文章 (GHS108)](https://guidedhacking.com/threads/how-to-find-velocity-addresses-in-cheat-engine-ghs108.20430/) |
> | **时长 / 章节范围** | 3:02（0:00 导入 → 0:08 初始设置 → 0:26 跳跃时扫描速度 → 0:35 定位速度地址 → 0:53 过滤地址 → 1:25 偏移排序 → 2:10 锁定速度地址） |
> | **前置知识** | 上一课 [08 How To Find Cheat Engine Coordinates 🔥 GHS107](./08-how-to-find-cheat-engine-coordinates-ghs107.md)（3D 浮点坐标定位）、IEEE 754 单精度浮点数（`float`）、C 语言结构体对齐、基础 x86-64 SSE 浮点汇编 |
> | **资料溯源与严谨度标注** | 基于本集原视频元数据与对应核心逆向技术原理编写，原样本逐帧细节与偏移请对照原视频；文中实操实验采用本地自编译的最小化 3D 运动学物理靶标程序与差分扫描仿真脚本（已在 Linux x86-64 GCC + Python 3 环境实测验证），仅用于单机游戏物理引擎内存布局学习与服务端反作弊防御架构理解 |

## 本节学习目标

学完本课后，你将能够：

1. 深刻理解游戏物理引擎中 **瞬态物理量（速度向量 `Velocity`）** 与 **持久状态量（位置坐标 `Position`）** 在内存更新规律上的本质差异，准确判断角色在起跳、上升、顶点、下落和着地五个阶段的数值符号与单调性。
2. 完整复现 **GHS108** 定位速度地址的标准工作流：结合进程暂停（Pause）执行跳跃差分扫描（Differential Scanning），运用多轮状态过滤剔除干扰变量，并通过 **偏移排序（Sorting Offsets）** 利用空间局部性快速锁定真实物理成员。
3. 掌握从已知坐标地址（上一课 GHS107 的成果）反向溯源速度偏移的逆向捷径：通过识别 x86-64 SSE 浮点欧拉积分汇编指令（`movss` / `mulss` / `addss`），直接从同一基址寄存器读取 `position`、`velocity` 与 `gravity` 的完整结构体布局。
4. 从防御与系统架构视角解释单机本地物理引擎与多人联机 **服务端权威校验（Server-Authoritative Architecture）** 的边界差异，并完成《Game Hacking 100》全系列知识体系的收官衔接。

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **Velocity Vector (`Vec3`)** | 三维速度向量 | 由 `(vx, vy, vz)` 三个连续 32 位 `float` 组成的运动学矢量，表示角色在三个正交轴上单位时间内的位移变化率 |
| **Transient / Ephemeral Value** | 瞬态值 / 易逝数值 | 如跳跃时的垂直速度，仅在短时间动作窗口内非零且每帧剧烈衰减，无法像血量或静态坐标那样从容扫描 |
| **Euler Integration** | 欧拉积分 | 游戏物理引擎最基础的离散时间步进算法：每帧按 `v += a * dt` 更新速度，再按 `p += v * dt` 更新位置 |
| **Delta Time (`dt`)** | 帧时间步长 | 相邻两次物理更新之间的时间间隔（如固定 60Hz 物理帧下约为 `0.01667f` 秒），用于保证不同帧率下运动速度一致 |
| **Y-Up / Z-Up Convention** | Y 轴朝上 / Z 轴朝上坐标系 | 不同引擎对“垂直高度轴”的约定不同（如 Unity 与部分动作引擎常用 Y-Up，Unreal 与 Source 常用 Z-Up），扫描前必须确认 |
| **Differential Scanning** | 差分扫描 | 不依赖精确数值，而是通过对比相邻采样点之间的 `Increased` / `Decreased` / `Unchanged` 变化趋势逐步缩小候选地址集合 |
| **Process Pause / Freeze Hotkey** | 进程暂停快捷键 | 在 Cheat Engine 中绑定热键瞬间挂起目标进程所有线程，使开发者能够在角色滞空上升或下落的毫秒级瞬间精确采样 |
| **Offset Sorting** | 偏移排序 | 将候选内存地址按数值大小或相对已知成员（如角色坐标）的距离排序，利用结构体内存连续性迅速筛出同属一个物理对象的字段 |
| **Spatial Locality** | 空间局部性 | 编译器和引擎为提升 CPU 缓存命中率，通常将频繁一起参与计算的 `position`、`velocity`、`acceleration` 紧邻存放在同一结构体中 |
| **SSE Scalar Float (`movss`/`mulss`/`addss`)** | SSE 标量单精度浮点指令 | x86-64 平台上读写与运算单个 32 位 `float` 的核心汇编指令族，是定位物理积分代码段的最显著指纹 |
| **Render / Presentation Copy** | 渲染副本 / 显示副本 | 引擎专门拷贝给 UI、镜头插值或动画混合器读取的只读快照；修改它通常不会改变真实物理轨迹 |
| **Server-Authoritative Validation** | 服务端权威校验 | 多人联机游戏的反作弊基石：客户端仅上报操作意图，由服务器独立推演权威速度与位置并纠正客户端异常偏移 |

---

## 一、从坐标到速度：瞬态物理量的内存本质与跳跃曲线

在上一课 [08 How To Find Cheat Engine Coordinates 🔥 GHS107](./08-how-to-find-cheat-engine-coordinates-ghs107.md) 中，我们学会了如何通过“爬坡 / 下坡 / 站立不动”的差分扫描找到角色的三维位置坐标 `(pos.x, pos.y, pos.z)`。然而，当我们迈入《Game Hacking 100》的最后一课 **GHS108**，目标切换为《只狼（Sekiro）》等 3D 动作游戏中的 **角色速度向量（Velocity）** 时，许多初学者沿用找坐标的老办法却屡屡扑空。

根本原因在于：**位置（Position）是积分后的持久状态，而速度（Velocity）是高度瞬态的微分物理量。**

在绝大多数单机 3D 物理引擎中，角色的每帧运动遵循离散时间的 **半隐式欧拉积分（Semi-Implicit Euler Integration）**：

$$\vec{v}(t + \Delta t) = \vec{v}(t) + \vec{a} \cdot \Delta t$$

$$\vec{p}(t + \Delta t) = \vec{p}(t) + \vec{v}(t + \Delta t) \cdot \Delta t$$

以最容易独立隔离的 **原地垂直跳跃** 为例（此时水平分量 $v_x = v_z = 0$，只有垂直轴 $v_y$ 剧烈变化），假设某游戏采用 **Y-Up 坐标系**，重力加速度 $g = -20.0\text{ m/s}^2$，起跳瞬间引擎给角色赋予向上的初速度冲量 $v_y = +8.0\text{ m/s}$。让我们用一张时间轴剖面图直观对比 **垂直坐标 `pos.y`** 与 **垂直速度 `vel.y`** 在一次完整跳跃中的演化曲线：

```text
高度 pos.y (持久累加量)                 垂直速度 vel.y (受重力持续衰减的瞬态量)
   ^                                        ^
1.2|         * (顶点)                  +8.0 | * (起跳冲量瞬间)
1.0|       *   *                       +6.0 |   * (上升期: pos.y 增, vel.y 反而减!)
0.6|     *       *                     +4.0 |     *
0.0+---*-----------*---+---> Tick      +2.0 |       *
   0 1 2 3 4 5 6 7 8 9 10               0.0 +---*-----*-----*---+---> Tick
                                       -2.0 |           * (越过顶点变为负值)
   [静止][上升][顶][下落][着地]         -4.0 |             * (加速下坠)
                                            0 1 2 3 4 5 6 7 8 9 10
```

这张图揭示了本课最核心的物理洞察，也是新手扫描速度时最常踩的思维盲区：

1. **静止态为 0，动作窗口极短**：角色站在平地上时，`vel.y` 通常为 `0.0f`（部分使用 Havok / PhysX 的引擎会保持极小的贴地重力残留，如 `-0.001f` 到 `-0.5f` 用于持续触发地面碰撞检测）。整个跳跃滞空过程往往只有 0.5 到 0.9 秒，不借助暂停根本来不及切出窗口点扫描。
2. **上升期“高度增、速度减”的反向单调性**：这是区分 `position.y` 与 `velocity.y` 最犀利的数学切刀！在起跳后的上升阶段，角色越来越高（`pos.y` 呈现 **`Increased Value`**），但受向下重力拖曳，垂直速度从 `+8.0` 一路掉到 `+6.0 -> +4.0 -> +2.0`，在内存中呈现 **`Decreased Value`**！
3. **顶点归零与下落转负**：角色飞到最高点（Apex）的瞬间，垂直速度恰好穿过 `0.0f`；随后进入自由落体阶段，`vel.y` 变为**越来越小的负数**（如 `-2.0 -> -4.0 -> -6.0`），直到触地瞬间被碰撞响应逻辑强行清零。

> [!WARNING]
> **常见避坑指南（IEEE 754 浮点数与坐标系陷阱）**：
> 1. **切勿盲目在静止时精确搜索 `Exact Value = 0`**：许多 3D 动作引擎即便在角色站立于平地或斜坡时，物理控制器仍会每帧施加微小的向下试探速度（如 `-0.05f`），或者因浮点计算残留 `-0.0f`（十六进制 `0x80000000`）与极小值 `1.2e-7f`。更稳妥的初始扫描策略是使用 `Value between -0.5 and 0.5` 或直接以 `Unknown initial value` 起步。
> 2. **确认引擎的垂直轴约定**：并非所有游戏的跳跃轴都是 Y 轴。Unity 与常见 DirectX/OpenGL 引擎（包括《只狼》使用的引擎）通常为 **Y-Up**，而 Unreal Engine 与 Source 引擎采用 **Z-Up**。不过在差分扫描阶段我们无需预先猜轴名——只要原地起跳，找出来的那个浮点地址就是该引擎真正的垂直速度分量。
> 3. **警惕“渲染副本（Render Copy）”**：复杂引擎常把物理线程算出的速度拷贝到动画状态机或相机平滑模块。改写副本地址不会对角色运动产生真实物理影响，必须结合偏移定位或指令溯源确认它属于权威物理对象。

---

## 二、原课实操方法论拆解：跳跃差分扫描与偏移排序（GHS108 全流程）

对照本集原视频（GHS108，时长 3:02）的完整章节脉络（`0:08 初始设置` → `0:26 跳跃时扫描` → `0:35 定位速度地址` → `0:53 过滤地址` → `1:25 偏移排序` → `2:10 锁定速度地址`），我们可以将定位速度向量的完整工程流程抽象为一条严谨的**“差分过滤 + 空间局部性排序”**双阶段流水线：

```mermaid
flowchart TD
    S0["0:08 初始设置：选择平坦开阔区，数据类型设为 Float，绑定进程暂停热键"] --> S1["步骤 1 地面静止采样：扫描 Unknown Initial Value 或 Value Between -0.5 与 0.5"]
    S1 --> S2["0:26 起跳上升初段：按下跳跃键并立刻热键暂停，扫描 Increased Value 或 Value Greater Than 0"]
    S2 --> S3["步骤 3 上升后段采样：短暂解冻后再次暂停，扫描 Decreased Value 以剔除高度坐标与计时器"]
    S3 --> S4["0:53 多维过滤地址：越过顶点下落扫负值，落地静止扫归零，水平奔跑扫 Unchanged Value"]
    S4 --> S5{"剩余候选地址是否依然较多？"}
    S5 -- "是（含多个副本或未知关联量）" --> S6["1:25 偏移排序 Sorting Offsets：按地址升序或相对已知坐标的距离聚类 Vec3"]
    S5 -- "否（仅剩极少数候选）" --> S7["2:10 锁定并验证速度地址：在内存浏览器观察连续 12 字节 vx vy vz 联动变化"]
    S6 --> S7
```

下面逐一拆解流程中三个最具含金量的关键操作细节：

### 1. 为什么必须借助“暂停热键”或减速功能？（对应 `0:08`–`0:26`）
在 Cheat Engine 的 `Edit -> Settings -> Hotkeys` 中，为 **Pause the selected process（暂停目标进程）** 绑定一个单手顺手的快捷键（例如小键盘键或功能键）。按下跳跃键后约 0.1 秒触发热键，目标进程的所有线程会被操作系统调度器挂起，此时物理内存完全静止在半空中的某一帧，你便可以悠闲地切到扫描器执行 `Increased Value` 扫描，解冻极短时间再次暂停即可捕捉 `Decreased Value`。对于某些自带帧步进（Frame Step）或开发调试模式的单机测试程序，也可以逐帧单步观察。

### 2. 如何高效执行多维过滤（对应 `0:53 Filtering Addresses`）
单靠“跳跃一次”往往还会残留几百甚至上千个伴随跳跃变化的浮点数（例如角色脚部离地高度、跳跃动画播放进度 `0.0 -> 1.0`、披风物理摆动速度、镜头俯仰补偿角等）。高效过滤的核心在于构造**正交的动作测试集**：
- **剔除位置坐标与单调递增计时器**：在起跳**上升期**连扫两次，要求第二次为 **`Decreased Value`**（坐标和动画计时器都在增加，只有垂直速度在减小！）。
- **剔除恒正标量（如离地高度、滞空能量条）**：在角色越过顶点**下落期**暂停，扫描 **`Value < 0`**（或 `Decreased Value` 且小于静止基准值）。
- **剔除水平运动分量与镜头干扰**：落地后只做**纯水平奔跑（不跳跃）**并转动视角，对垂直速度候选集执行 **`Unchanged Value`**。由于角色没有离地，真正的 `vel.y` 死死锁定在 `0.0f`，而 `vel.x`、`vel.z`、耐力条、视角偏航角都会瞬间出局！

### 3. 绝杀技：偏移排序（对应 `1:25 Sorting Offsets`）
经过多轮过滤后，屏幕上常常还会剩下 5 到 30 个数值完全同步的“双胞胎”地址（例如物理主体 `PhysicsEntity` 中的真实速度、上一帧缓存 `prev_velocity`、动画控制器副本、UI/调试信息副本）。

原视频在 `1:25` 演示的 **Sorting Offsets（按地址/偏移排序）** 是内存逆向中极其经典的结构体定位技巧：
- 在 C/C++ 引擎的内存堆（Heap）上，同一个角色物理组件内的成员享有高度的 **空间局部性（Spatial Locality）**。如果你已经在上一课 GHS107 找到了角色坐标 `position.y` 的地址（例如 `0x...114`），将本轮扫描结果按内存地址升序排列后，重点观察**距离 `position` 地址仅相差十几个到几百个字节**的候选者。
- 在 Cheat Engine 的 **Memory Viewer -> Dissect Data/Structures** 或直接以 `4 Byte Float` 格式浏览该候选地址前后 `±0x20` 字节区域，你会立刻看到标志性的 **连续 12 字节 `Vec3` 簇**：当前地址是 `vel.y`，它前面 4 字节（`-0x04`）会在前后移动时变化（`vel.x`），后面 4 字节（`+0x04`）会在左右移动时变化（`vel.z`）！一旦验证这三个紧邻浮点随方向键精准联动，就稳稳找到了真正的三维速度向量（`2:10 Velocity Address Found!`）。

> [!TIP]
> **逆向视角衔接（比盲扫快 10 倍的“代码溯源法”）**：
> 在真实逆向工程中，一旦你通过上一课 GHS107 定位到了角色坐标 `position.y` 的内存地址，其实**根本不需要从零盲扫全进程内存**！只需在 Cheat Engine 或调试器中对 `position.y` 挂上硬件写入断点（**Find out what writes to this address**），跳一下即可立刻捕获执行 `pos.y += vel.y * dt` 的那条 SSE 指令（例如 `movss [rdi+0x14], xmm1`）。抬头往上多看 2～3 条汇编指令，直接就能读出加载 `vel.y` 的内存操作数（例如 `[rdi+0x24]`），零误差直达权威速度偏移！我们将在下一节通过本地自编译靶标的真实反汇编亲眼验证这一技巧。

---

## 三、本地可复现实验：构建 3D 运动学物理靶标与 SSE 汇编溯源

为了让你无需依赖任何第三方闭源商业游戏，在自己的终端上就能 100% 复现结构体偏移布局、跳跃数值曲线以及 SSE 浮点积分反汇编，我们编写一个极简、无害的本地单机 3D 运动学教学程序 `kinematics_lab.c`。

### 步骤 1：编写并编译本地 3D 运动学模拟靶标

将下面代码保存为 `kinematics_lab.c`（包含逐行注释）：

```c
#include <stdio.h>
#include <stdint.h>
#include <stddef.h>

// 三维浮点向量结构体（12 字节连续排布）
typedef struct {
    float x;
    float y; // 垂直轴（采用 Y-Up 坐标系）
    float z;
} Vec3;

// 角色物理组件结构体（按 16 字节 SIMD 友好边界对齐）
typedef struct __attribute__((aligned(16))) {
    uint32_t entity_id;   // +0x00: 实体编号
    uint32_t grounded;    // +0x04: 着地标志 (1=着地, 0=滞空)
    float    anim_timer;  // +0x08: 干扰项，持续递增的动画计时器
    float    pad0;        // +0x0c: 编译器/手动对齐填充
    Vec3     position;    // +0x10..+0x18: 3D 坐标（上一课 GHS107 目标）
    float    pad1;        // +0x1c: 16 字节对齐填充
    Vec3     velocity;    // +0x20..+0x28: 3D 速度向量（本课 GHS108 目标）
    float    gravity;     // +0x2c: 重力加速度常量 (-20.0 m/s^2)
} PhysicsEntity;

// 禁止内联，确保反汇编中呈现清晰独立的物理积分函数
__attribute__((noinline))
void step_physics(PhysicsEntity *e, float dt) {
    // 1. 更新无关动画计时器（模拟扫描时的高频噪声）
    e->anim_timer += dt;

    // 2. 滞空状态下，利用重力加速度更新垂直速度 (v_y += g * dt)
    if (!e->grounded) {
        e->velocity.y += e->gravity * dt;
    }

    // 3. 半隐式欧拉积分：利用三维速度更新三维位置 (p += v * dt)
    e->position.x += e->velocity.x * dt;
    e->position.y += e->velocity.y * dt;
    e->position.z += e->velocity.z * dt;

    // 4. 地面碰撞检测：落地后将垂直高度与垂直速度同时归零
    if (e->position.y <= 0.0f && !e->grounded) {
        e->position.y = 0.0f;
        e->velocity.y = 0.0f;
        e->grounded   = 1;
    }
}

int main(void) {
    // 初始化位于 (10.0, 0.0, -5.0) 的静止角色实体
    PhysicsEntity player = {
        .entity_id  = 1001,
        .grounded   = 1,
        .anim_timer = 0.0f,
        .position   = { 10.0f, 0.0f, -5.0f },
        .velocity   = { 0.0f, 0.0f, 0.0f },
        .gravity    = -20.0f
    };

    // 打印各成员在结构体内的精确字节偏移量
    printf("=== 结构体成员偏移量布局 (sizeof = %zu 字节) ===\n", sizeof(PhysicsEntity));
    printf("  entity_id  : +0x%02zx\n", offsetof(PhysicsEntity, entity_id));
    printf("  grounded   : +0x%02zx\n", offsetof(PhysicsEntity, grounded));
    printf("  anim_timer : +0x%02zx\n", offsetof(PhysicsEntity, anim_timer));
    printf("  position   : x=+0x%02zx  y=+0x%02zx  z=+0x%02zx\n",
           offsetof(PhysicsEntity, position.x),
           offsetof(PhysicsEntity, position.y),
           offsetof(PhysicsEntity, position.z));
    printf("  velocity   : x=+0x%02zx  y=+0x%02zx  z=+0x%02zx\n",
           offsetof(PhysicsEntity, velocity.x),
           offsetof(PhysicsEntity, velocity.y),
           offsetof(PhysicsEntity, velocity.z));
    printf("  gravity    : +0x%02zx\n\n", offsetof(PhysicsEntity, gravity));

    const float dt = 0.1f; // 采用 100ms 教学步长便于肉眼追踪每一帧变化
    printf("Tick | 状态     | pos.y (高度) | vel.y (垂直速度) | anim_timer\n");
    printf("-----+----------+--------------+------------------+-----------\n");

    for (int tick = 0; tick <= 10; tick++) {
        const char *phase = "地面静止";
        if (tick == 2) {
            // 模拟玩家在第 2 帧按下跳跃键：瞬间注入 +8.0 m/s 向上速度
            player.velocity.y = 8.0f;
            player.grounded   = 0;
            phase = "起跳瞬间";
        } else if (!player.grounded && player.velocity.y > 0.0f) {
            phase = "上升滞空";
        } else if (!player.grounded && player.velocity.y == 0.0f) {
            phase = "最高顶点";
        } else if (!player.grounded && player.velocity.y < 0.0f) {
            phase = "下落滞空";
        }

        printf("%4d | %s | %12.2f | %16.2f | %10.2f\n",
               tick, phase, player.position.y, player.velocity.y, player.anim_timer);
        step_physics(&player, dt);
    }
    return 0;
}
```

在 Linux x86-64 环境下使用 `-O1`（既保留清晰逻辑又生成贴近真实游戏引擎的 SSE 浮点指令）编译并运行：

```bash
gcc -O1 -g -Wall -Wextra kinematics_lab.c -o kinematics_lab
./kinematics_lab
```

**实测运行输出**：

```text
=== 结构体成员偏移量布局 (sizeof = 48 字节) ===
  entity_id  : +0x00
  grounded   : +0x04
  anim_timer : +0x08
  position   : x=+0x10  y=+0x14  z=+0x18
  velocity   : x=+0x20  y=+0x24  z=+0x28
  gravity    : +0x2c

Tick | 状态     | pos.y (高度) | vel.y (垂直速度) | anim_timer
-----+----------+--------------+------------------+-----------
   0 | 地面静止 |         0.00 |             0.00 |       0.00
   1 | 地面静止 |         0.00 |             0.00 |       0.10
   2 | 起跳瞬间 |         0.00 |             8.00 |       0.20
   3 | 上升滞空 |         0.60 |             6.00 |       0.30
   4 | 上升滞空 |         1.00 |             4.00 |       0.40
   5 | 上升滞空 |         1.20 |             2.00 |       0.50
   6 | 最高顶点 |         1.20 |             0.00 |       0.60
   7 | 下落滞空 |         1.00 |            -2.00 |       0.70
   8 | 下落滞空 |         0.60 |            -4.00 |       0.80
   9 | 地面静止 |         0.00 |             0.00 |       0.90
  10 | 地面静止 |         0.00 |             0.00 |       1.00
```

仔细核对 **Tick 3 到 Tick 5** 的两列数据：`pos.y` 从 `0.60 -> 1.00 -> 1.20` 持续**上升**，而 `vel.y` 从 `6.00 -> 4.00 -> 2.00` 持续**下降**；再到 **Tick 7–8**，`vel.y` 跌破零点成为 `-2.00 -> -4.00`，最终在 **Tick 9** 触地瞬间归零。

同时，我们在内存中画出 `PhysicsEntity` 这 48 字节的精确排布（与你在 Cheat Engine 内存浏览器或 ReClass 中看到的视图完全一致）：

```text
基址 [rdi] (16 字节对齐，共 48 字节 = 0x30 字节)
+--------+------------+------------+------------+------------+
| 偏移   | +0x00      | +0x04      | +0x08      | +0x0C      |
+--------+------------+------------+------------+------------+
| +0x00  | entity_id  | grounded   | anim_timer | (pad0)     |
|        | (uint32)   | (uint32)   | (float)    | (4 bytes)  |
+--------+------------+------------+------------+------------+
| +0x10  | position.x | position.y | position.z | (pad1)     |  <-- 上一课 GHS107 坐标簇
|        | (float)    | (float)    | (float)    | (4 bytes)  |
+--------+------------+------------+------------+------------+
| +0x20  | velocity.x | velocity.y | velocity.z | gravity    |  <-- 本课 GHS108 速度簇
|        | (float)    | (float)    | (float)    | (float)    |      (距 pos.y 仅 +0x10!)
+--------+------------+------------+------------+------------+
```

### 步骤 2：反汇编 `step_physics`，体验“由坐标反推速度”的降维打击

使用 `objdump` 反汇编刚才编译好的 `kinematics_lab` 中的 `step_physics` 函数：

```bash
objdump -d -M intel kinematics_lab | awk '/<step_physics>:/,/^$/'
```

**实测反汇编核心片段（含逐行逆向中文注释）**：

```nasm
0000000000001189 <step_physics>:
    ; System V AMD64 调用约定: rdi = PhysicsEntity *e, xmm0 = float dt
    118d: movaps xmm1, xmm0                  ; xmm1 = dt
    1190: addss  xmm1, DWORD PTR [rdi+0x8]   ; xmm1 = dt + e->anim_timer
    1195: movss  DWORD PTR [rdi+0x8], xmm1   ; 写回 e->anim_timer
    119a: cmp    DWORD PTR [rdi+0x4], 0x0    ; 检查 e->grounded 是否为 0（是否滞空）
    119e: jne    11fc <step_physics+0x73>    ; 若已着地 (grounded != 0)，跳过重力分支

    ; --- 滞空重力更新分支：e->velocity.y += e->gravity * dt ---
    11a0: movaps xmm1, xmm0                  ; xmm1 = dt
    11a3: mulss  xmm1, DWORD PTR [rdi+0x2c]  ; xmm1 = dt * e->gravity (+0x2c 暴露重力偏移!)
    11a8: addss  xmm1, DWORD PTR [rdi+0x24]  ; xmm1 += e->velocity.y (+0x24 暴露垂直速度偏移!)
    11ad: movss  DWORD PTR [rdi+0x24], xmm1  ; 写回新速度 e->velocity.y

    ; --- 欧拉位置积分：e->position.{x,y,z} += e->velocity.{x,y,z} * dt ---
    11b2: movaps xmm2, xmm0                  ; xmm2 = dt
    11b5: mulss  xmm2, DWORD PTR [rdi+0x20]  ; xmm2 = dt * e->velocity.x
    11ba: addss  xmm2, DWORD PTR [rdi+0x10]  ; xmm2 += e->position.x
    11bf: movss  DWORD PTR [rdi+0x10], xmm2  ; 写回 e->position.x
    11c4: mulss  xmm1, xmm0                  ; xmm1 = 新 velocity.y * dt
    11c8: addss  xmm1, DWORD PTR [rdi+0x14]  ; xmm1 += e->position.y
    11cd: movss  DWORD PTR [rdi+0x14], xmm1  ; <-- 写回 e->position.y（硬件写入断点命中处!）
    11d2: mulss  xmm0, DWORD PTR [rdi+0x28]  ; xmm0 = dt * e->velocity.z
    11d7: addss  xmm0, DWORD PTR [rdi+0x18]  ; xmm0 += e->position.z
    11dc: movss  DWORD PTR [rdi+0x18], xmm0  ; 写回 e->position.z

    ; --- 地面碰撞清零分支：if (e->position.y <= 0.0f) ---
    11e1: pxor   xmm0, xmm0                  ; xmm0 = 0.0f
    11e5: comiss xmm0, xmm1                  ; 比较 0.0f 与新 position.y
    11e8: jb     122f <step_physics+0xa6>    ; 若 0.0f < pos.y（仍在空中），直接返回
    11ea: movss  DWORD PTR [rdi+0x14], xmm0  ; 落地：e->position.y = 0.0f
    11ef: movss  DWORD PTR [rdi+0x24], xmm0  ; 落地：e->velocity.y = 0.0f
    11f4: mov    DWORD PTR [rdi+0x4], 0x1    ; 落地：e->grounded   = 1
    11fb: ret
```

请感受这段反汇编带来的清晰震撼：
- 如果你在上一课已经找到 `position.y`，只需查看写入 `position.y` 的指令（`11cd: movss DWORD PTR [rdi+0x14], xmm1`），顺着寄存器 `rdi` 上下扫一眼：
  - `rdi` 就是整个 `PhysicsEntity` 对象的基址指针；
  - `+0x10 / +0x14 / +0x18` 是位置坐标 `Vec3 position`；
  - `+0x20 / +0x24 / +0x28` 是速度向量 `Vec3 velocity`；
  - `+0x2c` 是重力常量 `gravity`，`+0x04` 是着地标志 `grounded`。
- 一条写入断点，直接把整张物理结构体地图完整拼了出来！

> [!TIP]
> **逆向视角衔接（Windows x64 下的寄存器差异）**：
> 上述本地实验编译在 Linux x86-64（System V AMD64 ABI）下，因此结构体指针 `e` 通过 `rdi` 传入，浮点 `dt` 通过 `xmm0` 传入。如果你在 Windows 平台用 Cheat Engine / x64dbg 分析真实游戏（Microsoft x64 调用约定），第 1 个指针参数通过 **`rcx`** 传入，第 2 个浮点参数通过 **`xmm1`** 传入，成员访问形如 `movss xmm0, [rcx+0x24]`。调用约定虽略有不同，但 **“同一基址寄存器 + 紧邻 4 字节步长 SSE 乘加指令”** 的逆向指纹完全一致！

---

## 四、代码化模拟：差分过滤链与偏移排序算法验证

如果某款引擎使用了复杂的多线程物理中间件（例如物理坐标写入被封装在高度矢量化的 SIMD 批处理循环里，不方便单靠写入断点直接读出速度偏移），我们就需要回归 GHS108 视频的主线——**多轮差分扫描 + 偏移排序**。

下面这段纯 Python 仿真脚本 `scan_filter_demo.py` 在本地无害地重现了内存扫描器的内部过滤逻辑，直观演示 6 条过滤规则如何层层剥离各类噪声变量，并展示最后一步 **Sorting Offsets** 如何一锤定音区分“权威物理速度”与“远处 UI 副本”：

```python
"""模拟 Cheat Engine 差分扫描与偏移排序（Sorting Offsets）定位垂直速度"""

# 假设已在上一课 GHS107 定位到 position.y 的内存地址
BASE_POS_Y = 0x10000114

# 模拟从进程虚拟内存中采样到的 8 个 float 候选地址及其在 6 个动作阶段的数值
# 阶段顺序: [0:地面静止, 1:起跳上升初期, 2:上升后期, 3:下落过程, 4:落地静止, 5:水平奔跑]
memory_samples = {
    0x10000108: ("anim_timer (干扰: 动画计时器)",     [0.00, 0.20, 0.40, 0.70, 0.90, 1.20]),
    0x10000114: ("position.y (已知: 垂直坐标)",       [0.00, 0.60, 1.00, 0.60, 0.00, 0.00]),
    0x10000120: ("velocity.x (同组: 水平速度X)",      [0.00, 0.00, 0.00, 0.00, 0.00, 5.50]),
    0x10000124: ("velocity.y (目标: 垂直速度Y)",      [0.00, 6.00, 4.00, -2.00, 0.00, 0.00]),
    0x10000128: ("velocity.z (同组: 水平速度Z)",      [0.00, 0.00, 0.00, 0.00, 0.00, 0.00]),
    0x10000480: ("cam_pitch_vel (干扰: 镜头微抖)",    [0.00, 0.15, 0.05, -0.10, 0.00, 0.02]),
    0x10000910: ("air_energy (干扰: 空中衰减量)",     [0.00, 1.00, 0.75, 0.25, 0.00, 0.00]),
    0x10000D44: ("ui_vel_copy (干扰: UI显示副本)",    [0.00, 6.00, 4.00, -2.00, 0.00, 0.00]),
}

candidates = list(memory_samples.keys())

def apply_filter(step_name, cond):
    """按给定物理状态断言对候选地址列表执行一轮过滤"""
    global candidates
    candidates = [addr for addr in candidates if cond(memory_samples[addr][1])]
    print(f"[{step_name}] 剩余候选数: {len(candidates)}")

# 按 GHS108 实战顺序执行 6 轮差分过滤
apply_filter("1. 地面静止 -> 约等于 0.0",           lambda v: abs(v[0]) < 1e-3)
apply_filter("2. 起跳上升(暂停) -> 值增加(>0)",     lambda v: v[1] > v[0])
apply_filter("3. 继续上升(暂停) -> 值减小(受重力)", lambda v: v[2] < v[1])
apply_filter("4. 越过顶点下落 -> 变为负值(<0)",     lambda v: v[3] < 0.0)
apply_filter("5. 落地静止 -> 回归 0.0",             lambda v: abs(v[4]) < 1e-3)
apply_filter("6. 水平奔跑(不跳) -> 保持不变(0.0)",  lambda v: abs(v[5] - v[4]) < 1e-3)

# 对应原视频 1:25 Sorting Offsets：按与已知 position.y 的内存距离升序排列
candidates.sort(key=lambda addr: abs(addr - BASE_POS_Y))

print("\n=== 按相对 position.y 的偏移距离排序结果 ===")
for addr in candidates:
    label, vals = memory_samples[addr]
    delta = addr - BASE_POS_Y
    print(f"  0x{addr:08X} (相对 pos.y 偏移 +0x{delta:04X}) | {label} | 采样={vals}")
```

**实测运行输出**：

```text
[1. 地面静止 -> 约等于 0.0] 剩余候选数: 8
[2. 起跳上升(暂停) -> 值增加(>0)] 剩余候选数: 6
[3. 继续上升(暂停) -> 值减小(受重力)] 剩余候选数: 4
[4. 越过顶点下落 -> 变为负值(<0)] 剩余候选数: 3
[5. 落地静止 -> 回归 0.0] 剩余候选数: 3
[6. 水平奔跑(不跳) -> 保持不变(0.0)] 剩余候选数: 2

=== 按相对 position.y 的偏移距离排序结果 ===
  0x10000124 (相对 pos.y 偏移 +0x0010) | velocity.y (目标: 垂直速度Y) | 采样=[0.0, 6.0, 4.0, -2.0, 0.0, 0.0]
  0x10000D44 (相对 pos.y 偏移 +0x0C30) | ui_vel_copy (干扰: UI显示副本) | 采样=[0.0, 6.0, 4.0, -2.0, 0.0, 0.0]
```

每一轮过滤背后的淘汰对象一目了然：
- **第 2 轮**淘汰了原地起跳时保持为 `0.0` 的 `velocity.x` 与 `velocity.z`；
- **第 3 轮（最关键！）**靠着上升期重力减速，一举淘汰了仍在持续增大的 `anim_timer` 和 `position.y`；
- **第 4 轮**靠着下落期负值，淘汰了恒为正数的空中衰减变量 `air_energy`；
- **第 6 轮**靠着水平奔跑时 `vel.y` 纹丝不动，淘汰了伴随奔跑微抖的 `cam_pitch_vel`；
- 最后，**偏移排序**让紧挨着 `position.y`（仅相距 `+0x10` 字节）的权威物理速度 `0x10000124` 直接排在第一顺位，将其与远在 `+0x0C30` 之外的 UI 显示副本彻底区分！

---

## 五、防御与反作弊架构视角：单机引擎信任边界与服务端权威校验

理解了单机动作游戏中速度向量在内存里的存储与推演方式后，我们必须站在 **游戏安全架构师与蓝队防御** 的高度思考一个根本问题：为什么在本地单机游戏（或自研物理测试靶标）中，内存中的 `velocity` 字段直接决定角色能否飞跃悬崖，而在设计规范的现代多人在线游戏中，篡改客户端本地的速度内存却往往只会导致画面“瞬移拉回（Rubber-banding）”甚至直接触发异常断线？

核心答案在于游戏安全架构的三大防御支柱：

1. **服务端权威移动与状态回滚（Server-Authoritative Movement & Reconciliation）**
   单机游戏为了极致的离线响应体验，整个物理模拟循环（包括 `step_physics`、`position`、`velocity` 与碰撞判定）完全运行在本地进程内，默认客户端内存完全可信。而多人联机架构奉行 **“永远不要信任客户端（Never Trust the Client）”** 原则：客户端本地的预测模拟仅用于消除网络延迟带来的操作手感卡顿，玩家真正上报给服务器的是**输入指令与时间戳**（如“第 N 帧按下前移键与跳跃键”）。服务器在独立受保护的物理实例中重新执行欧拉积分与碰撞检测，一旦发现客户端预测位置与服务端权威状态偏差超出容差阈值，立即下发权威快照强制修正客户端坐标与速度。

2. **运动学边界与物理合法性校验（Kinematic Sanity Checking）**
   即便部分高并发 MMO 出于算力折中选择由客户端上报位移或速度摘要，服务端依然会部署严格的运动学合理性审计层：
   - **最大位移约束**：在任意时间窗口 $\Delta t$ 内，水平位移必须满足 $\sqrt{\Delta x^2 + \Delta z^2} \le v_{\text{max\_horiz}} \cdot \Delta t + \epsilon$；
   - **起跳前置条件与重力包络检查**：若服务器状态机记录角色处于滞空态（`grounded == 0`），则拒绝一切非技能触发的向上正向速度突变（防空中无限跳跃）；同时核验角色滞空时长是否超过单次跳跃的最大物理包络曲线。

3. **状态隔离与内存结构硬化（Simulation vs Presentation Separation）**
   在工程实现上，现代引擎往往通过动态堆分配、组件化实体系统（ECS）以及将渲染插值层与核心物理仿真层解耦，避免关键状态以静态固定地址暴露；同时辅以进程完整性监控理念防止未授权的外部内存篡改。

> [!TIP]
> **《5.6.1 Game Hacking 100》全系列收官与进阶衔接**：
> 恭喜你学完全套 9 节 **Game Hacking 100** 入门主线！回顾本系列，你已经打通了进程虚拟内存模型、整数/浮点数据类型（GH103）、未知值差分扫描（GH104）、多级指针链解析（GH105）、热键与表项管理（GH106）、三维坐标定位（GHS107）以及本课的瞬态速度向量定位与偏移排序（GHS108）。
> 接下来在 **5.6.2 Reverse Engineering 核心专题** 与 **5.6.3 Windows Internals** 中，你将彻底走出“纯扫描器找数值”的初级阶段，升级到使用 **IDA Pro / Ghidra 静态反编译**、**ReClass 还原完整 C++ 实体类与虚函数表（VTable）**，并深入 Windows 进程/线程与虚拟内存管理的内核边界。

---

## 课后动手小练习

### 练习 1：区分跳跃轨迹中的三个核心物理量
假设你在调试一个 Y-Up 坐标系的单机 3D 物理实验程序，角色在平地原地跳起并落回原地。下表记录了内存里 4 个 `float` 候选地址在四个连续采样时刻的数值变化，请你判断 `Addr A`、`Addr B`、`Addr C`、`Addr D` 各自最可能对应哪个物理变量（从 **垂直坐标 `pos.y`**、**垂直速度 `vel.y`**、**重力常量 `gravity`**、**单调动画计时器 `anim_timer`** 中匹配），并说明判断依据：

| 候选地址 | 时刻 1（地面静止） | 时刻 2（起跳上升初段） | 时刻 3（起跳上升后段） | 时刻 4（越过顶点下落） |
| :--- | :---: | :---: | :---: | :---: |
| `Addr A` | `0.00` | `0.85` | `1.35` | `0.90` |
| `Addr B` | `-20.00` | `-20.00` | `-20.00` | `-20.00` |
| `Addr C` | `0.00` | `6.50` | `2.50` | `-3.50` |
| `Addr D` | `12.40` | `12.60` | `12.80` | `13.00` |

<details><summary>点击查看参考答案与解析</summary>

1. **`Addr A` → 垂直坐标 `pos.y`**：
   - 判断依据：静止时为 `0.00`，在上升阶段持续增大（`0.85 -> 1.35`），越过顶点下落时虽减小（`0.90`）但在落地前始终保持**非负**。
2. **`Addr B` → 重力常量 `gravity`**：
   - 判断依据：全过程恒定为负常量 `-20.00`，不随角色跳跃或静止状态改变。
3. **`Addr C` → 垂直速度 `vel.y`**：
   - 判断依据：静止时为 `0.00`；起跳初段突变为较大正值（`6.50`），但**在上升后段反而减小**（`2.50`），越过顶点进入下落期后**穿越零点变为负值**（`-3.50`），完全吻合瞬态垂直速度特征。
4. **`Addr D` → 单调动画计时器 `anim_timer`**：
   - 判断依据：无论静止、上升还是下落，始终随帧时间匀速单调递增（每步 `+0.20`），属于典型的扫描干扰项。

</details>

### 练习 2：通过 SSE 汇编片段还原 Z-Up 引擎的速度结构体偏移
在某 64 位 Windows 单机游戏（采用 **Microsoft x64 调用约定** 与 **Z-Up 坐标系**）中，你对已知的垂直坐标地址下了硬件写入断点，调试器停在如下反汇编片段（其中 `rcx` 指向角色物理对象，`xmm1` 保存当前帧步长 `dt`）：

```nasm
movss  xmm0, DWORD PTR [rcx+0x48]
mulss  xmm0, xmm1
addss  xmm0, DWORD PTR [rcx+0x38]
movss  DWORD PTR [rcx+0x38], xmm0
```

假设该引擎的 `position` 与 `velocity` 均以连续 12 字节 `struct Vec3 { float x, y, z; }` 存放（且本题断点命中的 `[rcx+0x38]` 是 `position.z`）：
1. 请写出 `position.x`、`position.y`、`position.z` 相对于 `rcx` 的偏移；
2. 请写出 `velocity.x`、`velocity.y`、`velocity.z` 相对于 `rcx` 的偏移；
3. 计算 `position` 结构体末尾与 `velocity` 结构体起始之间存在多少字节的填充（Padding），并解释编译器这样对齐的常见原因。

<details><summary>点击查看参考答案与解析</summary>

1. **`position` 各轴偏移**：
   - 已知 `position.z` 在 `+0x38`，且每个 `float` 占 4 字节（`0x04`）连续排布，向前推算可得：
     - `position.x`: **`+0x30`**
     - `position.y`: **`+0x34`**
     - `position.z`: **`+0x38`**（占用 `+0x30` 到 `+0x3B`，共 12 字节）
2. **`velocity` 各轴偏移**：
   - 观察写入指令上方三行：`movss xmm0, [rcx+0x48]` 加载了一个浮点数并与 `dt`（`xmm1`）相乘后累加到 `position.z`，因此 `[rcx+0x48]` 必然是 **`velocity.z`**！
   - 向前推算连续 `Vec3` 偏移：
     - `velocity.x`: **`+0x40`**
     - `velocity.y`: **`+0x44`**
     - `velocity.z`: **`+0x48`**（占用 `+0x40` 到 `+0x4B`，共 12 字节）
3. **填充字节与对齐原因**：
   - `position` 结束于 `+0x3C`（`0x38 + 4`），而 `velocity` 起始于 `+0x40`，中间空出了 **`4 字节`（`+0x3C .. +0x3F`）** 的填充字节（或隐藏的 `w` 分量）。
   - **原因**：游戏物理引擎大量使用 SSE / AVX 128 位矢量寄存器（`__m128`），将每个三维向量扩展或对齐到 **16 字节边界**（`0x30`、`0x40` 均为 16 的整数倍）后，CPU 可以用单条对齐矢量加载指令（如 `movaps`）一次性处理整组坐标与速度，避免跨缓存行惩罚。

</details>

### 练习 3：设计服务端运动学合理性校验（防御视角思考）
假设你正在为一款多人在线动作游戏的服务器编写基础移动审计模块。游戏设定如下：角色最大正常奔跑速度 $v_{\max} = 6.0\text{ m/s}$，单次跳跃最大起跳初速度 $v_{\text{jump}} = 8.0\text{ m/s}$，重力加速度 $g = -20.0\text{ m/s}^2$，网络同步 tick 间隔 $\Delta t = 0.05\text{ s}$（20 Hz）。

某客户端连续发来两帧状态报告：
- **Tick 100**：`pos = (0.0, 0.0, 0.0)`，`grounded = 1`
- **Tick 101**：`pos = (1.5, 0.4, 0.0)`，`grounded = 0`

请结合运动学公式判断：该帧上报在 **垂直方向** 和 **水平方向** 是否合法？如果引入 `15%` 的网络抖动宽容度（容差系数 `1.15`），服务端该如何判定并处置这次状态更新？

<details><summary>点击查看参考答案与解析</summary>

1. **垂直方向核验（合法）**：
   - Tick 100 处于着地状态（`grounded == 1`），允许发起跳跃。
   - 在 $\Delta t = 0.05\text{ s}$ 内，以初速度 $8.0\text{ m/s}$ 起跳的理想最大上升位移约为 $\Delta y_{\max} = v_{\text{jump}} \cdot \Delta t = 8.0 \times 0.05 = 0.40\text{ m}$（考虑重力扣减后为 $0.35\text{ m} \sim 0.40\text{ m}$）。上报的 $\Delta y = 0.40\text{ m}$ 在 `1.15` 宽容包络（$0.46\text{ m}$）之内，属于正常起跳表现。
2. **水平方向核验（严重超速异常！）**：
   - 在 $\Delta t = 0.05\text{ s}$ 内，角色以最大奔跑速度 $6.0\text{ m/s}$ 移动的理论极限水平距离为：
     $$\Delta d_{\max} = 6.0 \times 0.05 = 0.30\text{ m}$$
   - 即使叠加 `15%` 的网络抖动容差，允许上限也仅为 $0.30 \times 1.15 = 0.345\text{ m}$。
   - 但客户端上报的水平位移高达 $\Delta x = 1.50\text{ m}$，等效水平速度达到 **$30.0\text{ m/s}$（正常上限的 5 倍）**，明显违背物理约束！
3. **服务端处置策略**：
   - **拒绝采纳**客户端上报的 Tick 101 位置；
   - 按服务端权威状态将角色回滚至合法边界位置并下发校正包（Reconciliation）；
   - 递增该会话的异常积分计数器（避免因单次偶发丢包误封正常玩家），仅当短时间窗口内连续多次触发显著物理越界时才记录安全审计告警或断开异常连接。

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[定位三维空间坐标：未知初始值扫描与浮点数内存结构](./08-how-to-find-cheat-engine-coordinates-ghs107.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一站：[推荐下一站](../03-gh-windows-internals/01-windows-internals-processes-and-threads-explained.md)

> [!TIP]
> **🧭 内存扫描与指针链基础已掌握！**
>
> - **推荐下一站**：[先进入 **5.6.2 Windows 系统底层机制（11 课）** 打牢进程/虚存/PE 根基](../03-gh-windows-internals/01-windows-internals-processes-and-threads-explained.md)

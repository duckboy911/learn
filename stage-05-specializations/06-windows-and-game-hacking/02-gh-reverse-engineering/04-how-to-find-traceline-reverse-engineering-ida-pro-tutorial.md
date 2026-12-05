# 3D 引擎射线检测函数的静态逆向定位：IDA Pro 逆推 TraceLine 实战（How to Find Traceline Reverse Engineering IDA Pro Tutorial）

> 📍 **当前位置**：[首页](../../../README.md) › [🧭 通关向导](../../../LEARNING-PATH.md) › [阶段 5](../../README.md) › [方向目录](../README.md) › [5.6.3 引擎与网络封包逆向（GH RE）](./README.md) › 第 4 / 10 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [阶段 5：细分方向进阶（6 大方向全深度展开）](../../README.md) |
> | **所属课程** | [5.6.2 Guided Hacking — Reverse Engineering 核心专题（已去重）](./README.md)（第 4 / 10 课） |
> | **原视频 / 课程直达** | [YouTube 原视频：How to Find Traceline Reverse Engineering IDA Pro Tutorial](https://www.youtube.com/watch?v=paWftS5yhKU&list=PLGEEAO6lKluw&index=4) |
> | **时长 / 章节范围** | 22:35（以开源 FPS 引擎 AssaultCube 为例，讲解在 IDA Pro 中利用双路径交叉引用与调用图交集定位 3D 射线检测函数 `TraceLine`） |
> | **前置知识** | C/C++ 结构体与浮点向量基础、IDA Pro 字符串与交叉引用（Xrefs）基本操作、基础三维解析几何（线段与射线参数方程） |
> | **资料溯源与严谨度** | 基于本集原视频元数据（Guided Hacking 讲授）与对应核心逆向技术原理编写，原样本逐帧细节与偏移请对照原视频；本文采用 3D 引擎静态分析与多人联机安全防御教学视角，所有代码、无符号二进制交叉引用实验与 SSE 反汇编输出均来自本地 `g++ 13.3.0` 与 `objdump`/Python 真实编译验证的等价程序 |

## 本节学习目标

1. **理解 3D 引擎中 `TraceLine`（射线检测）的数学与工程本质**：掌握射线参数方程、步进检测/包围盒求交（DDA / Ray-AABB）逻辑，以及 `Vec3` 向量与 `TraceResult` 碰撞结果结构体的典型内存布局。
2. **掌握“从已知推未知（From Knowns to Unknowns）”的 IDA Pro 静态逆向思维**：学会站在引擎设计师的角度，通过 HUD 准星目标名称显示与武器射击命中判定两条独立业务路径，运用字符串交叉引用（Xrefs）与**调用图交集（Common Callee Intersection）**高效收敛出底层共用核心函数。
3. **能够从剥离符号（Stripped）的汇编中一眼认出 3D 浮点几何函数**：识别连续 12 字节 `Vec3` 字段访问（`+0x0` / `+0x4` / `+0x8`）、IEEE 754 关键浮点常量（如 `0x3F800000` 代表 `1.0f`）以及 SSE/x87 浮点运算指令特征，准确区分“外层封装函数”“核心 `TraceLine`”与“叶子数学辅助函数”。
4. **建立多人联机引擎的安全架构防御视角**：理解客户端本地可见性判定与全图实体同步带来的安全风险，掌握服务端权威射线检测、延迟补偿与服务端可见性剔除（PVS / Fog-of-War）等现代反作弊与游戏安全设计原理。

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **TraceLine / Raycast** | 射线检测 / 视线追踪 | 在 3D 空间中从起点向终点发射虚拟射线，检测沿途是否与静态墙体或动态实体发生碰撞的底层引擎核心函数 |
| **Line of Sight (LoS)** | 视线可见性 | 判断观察者摄像机（眼睛坐标）与目标实体之间是否存在障碍物遮挡的布尔查询，通常由 `IsVisible` 封装 `TraceLine` 实现 |
| **Hitscan** | 即时射线命中判定 | 传统 FPS 武器模拟子弹瞬时到达的机制，开火瞬间直接调用 `TraceLine` 判断弹道先命中墙体还是目标 |
| **From Knowns to Unknowns** | 从已知推未知 | 逆向工程核心方法论：先定位容易识别的表层特征（UI 字符串、渲染调用、弹药递减），再顺着调用链反推无符号底层函数 |
| **Cross-Reference (Xref)** | 交叉引用 | IDA Pro（快捷键 `X`）追踪某字符串、全局变量或函数被哪些指令引用/调用的核心检索机制 |
| **Call Graph Intersection** | 调用图交集 | 分别展开两个不同业务入口（如 HUD 与射击）的下级被调函数集合，取其交集以快速锁定共同依赖的底层核心函数 |
| **AABB (Axis-Aligned Bounding Box)** | 轴对齐包围盒 | 由最小点 `min(x,y,z)` 与最大点 `max(x,y,z)` 定义的长方体碰撞体，广泛用于快速射线相交检测（Slab 算法） |
| **DDA (Digital Differential Analyzer)** | 数字微分分析步进法 | Cube 引擎（如 AssaultCube）及体素地图中沿射线按网格单元步进检测实心方块的经典算法 |
| **`traceresult_s` / `TraceResult`** | 射线检测输出结构体 | 由调用方分配并传指针进入 `TraceLine` 的输出结构，常包含碰撞交点 `end`、命中比例 `fraction` 与碰撞标志 `collided` |
| **Scalar SSE (`movss`/`subss`)** | 标量单精度浮点指令 | 现代 x86/x86-64 编译器生成的单精度 `float` 运算指令族，3D 引擎几何算法反汇编中最醒目的特征之一 |
| **IEEE 754 `0x3F800000`** | 单精度浮点 `1.0f` | 十六进制 `0x3F800000` 是单精度浮点数 `1.0f` 的二进制编码，在 `TraceLine` 初始化默认无碰撞比例 `fraction = 1.0f` 时频繁出现 |
| **PVS (Potentially Visible Set)** | 潜在可见集剔除 | 服务端依据地图遮挡关系裁剪网络同步数据的防御技术，从根源上避免向客户端下发墙体后方不可见实体的坐标 |

---

## 一、什么是 `TraceLine`（射线检测）？从游戏设计师视角理解 3D 碰撞查询

要逆向一个大型 3D 引擎二进制文件，最重要的能力不是背诵几百条汇编助记符，而是原视频反复强调的一句话：**“像游戏设计师一样思考（Think logically like the game designer）”**。

假设你正在从零编写一款 3D 第一人称射击游戏（例如原视频选用的开源引擎 **AssaultCube**）。你在开发过程中立刻会遇到两个非常直观的功能需求：

1. **准星目标名提示（HUD Crosshair Name）**：当玩家准星对准队友或对手（例如原视频中的角色 `Timber`）时，屏幕左下角会显示对方的名字；一旦两人之间隔了一堵墙，名字必须立刻消失。
2. **开枪命中判定（Shoot / Hitscan）**：当玩家扣动扳机时，引擎必须判断子弹飞向准星方向时，究竟是先打中了面前的砖墙（产生弹孔火花），还是无遮挡地命中了远处的目标角色。

这两种看似完全不同的业务功能（一个是 UI 渲染，一个是武器物理），在 3D 几何层面其实在问**完全相同的数学问题**：

> **给定三维空间中的起点 $O = (x_1, y_1, z_1)$ 与终点 $T = (x_2, y_2, z_2)$，连接两点的线段 $P(t) = O + t \cdot (T - O)\ (0 \le t \le 1)$ 在到达终点之前，是否与场景中的墙体或实体发生了碰撞？如果碰撞了，首次碰撞发生在哪里？**

负责回答这个问题的底层公共引擎函数，就是 **`TraceLine`**（在 Quake、Source、Cube/AssaultCube 等经典引擎中均沿用类似命名，现代 Unity/Unreal 中常称为 `Physics.Raycast` / `LineTraceSingle`）。

```text
3D 射线检测（TraceLine）示意图：

场景 A（存在墙体遮挡）：
  观察者眼睛 O(0, 0, 1.7)                   静态墙体 [x: 4..6]               目标 Timber(10, 0, 1.7)
          o --------------------------------> |########| . . . (被遮挡) . . . . . . . [X]
                                           命中点 end(4.0, 0, 1.7)
                                           fraction t = 0.40, collided = true
  ==> HUD 隐藏名字；武器开火在墙面产生弹痕

场景 B（视野开阔无遮挡）：
  观察者眼睛 O(0, 0, 1.7)                                                   目标 Bob(2, 3, 1.7)
          o ------------------------------------------------------------------------> [O]
                                                                            end(2.0, 3.0, 1.7)
                                                                            fraction t = 1.00, collided = false
  ==> HUD 显示名字 "Bob"；武器开火判定直接命中
```

在不同的 3D 引擎实现中，`TraceLine` 的内部算法略有差异，但外部接口高度相似：
- **网格步进法（DDA / Cube 引擎风格）**：沿着射线方向以固定微步长或网格单元边界递增检测当前体素是否为实心墙体；
- **包围盒/空间划分树求交（Ray-AABB / BSP / BVH）**：使用 Slab 算法或层次包围盒树快速计算射线与几何体的交点参数 $t$。

无论底层怎么算，函数签名几乎都逃不开四个核心要素：**起点向量 `from`**、**终点向量 `to`**、**结果输出结构体指针 `TraceResult*`** 以及**碰撞过滤标志（如是否检测静态墙体、是否忽略发射者自身实体指针）**。

---

## 二、“从已知推未知”：IDA Pro 双路径交叉引用与调用图交集定位法

在没有源码或已剥离函数符号（Stripped）的二进制中，函数名早就变成了 `sub_48A310` 这样的匿名地址，整个程序可能有上万个函数。如何大海捞针找到 `TraceLine`？

原视频演示了逆向工程中最经典、迁移性最强的静态分析策略——**双路径交叉引用收敛法（Dual-Path Xref Convergence）**。其核心思想如下图所示：

```mermaid
flowchart TD
    S1["已知锚点 1：HUD 绘制目标名逻辑 (字符串 / 字体渲染 Xref)"] --> F1["HUD 名称渲染函数 (如 draw_hud_name)"]
    F1 --> W1["可见性封装函数 (如 IsVisible)"]
    W1 --> TL["共同底层目标：TraceLine(from, to, out_res, flags)"]

    S2["已知锚点 2：武器射击与弹药逻辑 (射击字符串 / 弹药减 1 Xref)"] --> F2["开火命中判定函数 (如 shoot / fire_weapon)"]
    F2 --> TL

    TL --> M1["低层叶子数学函数 (fabsf / sqrtf)"]
```

### 路径一：从 HUD 目标名显示切入（UI 字符串 / 渲染函数 Xref）

1. **寻找可见表征对应的字符串或 UI 渲染调用**：打开 IDA Pro 的 **Strings 窗口（`Shift+F12`）**，检索与目标状态提示、队伍颜色、HUD 文本格式化相关的字面量（如格式化模板 `%s` 或界面标签）；若无明显字符串，也可通过 `glBegin` / `draw_text` 等已知文本绘制函数的交叉引用定位 HUD 渲染函数。
2. **定位条件跳转分支**：在 HUD 渲染函数反编译（`F5`）中，寻找控制“是否绘制目标名称”的 `if (sub_XXXXXX(local_player, target))` 分支。按 `X` 键查看调用关系，确认该判断仅在目标未被遮挡时返回真——这就是**可见性封装函数（`IsVisible`）**。
3. **再向下一层追踪**：双击进入 `IsVisible`，往往能看到一段极其简短的代码：在栈上声明一个 16~24 字节的局部结构体（`TraceResult`），取出两个实体的头部/眼睛坐标（`entity + eye_pos_offset`），然后调用更底层的函数——它就是 `TraceLine` 的头号候选！

### 路径二：从射击/命中判定切入，求调用图交集（Common Callee Intersection）

如果只看路径一，HUD 函数内部可能调用了 5~10 个子函数（获取实体、坐标投影 `WorldToScreen`、距离计算、可见性检查、颜色设置等），挨个点进去看仍然耗时。此时引入**第二条独立业务路径——武器开火函数（`Shoot`）**：

1. 通过开火音效字符串、弹药变量写入点（动态调试查“什么改写了弹药”）或后坐力函数，定位武器射击入口函数 `fn_shoot`。
2. 分别提取 `fn_hud` 与 `fn_shoot` 向下 2–3 层可达的所有内部被调函数集合 $C(\text{HUD})$ 与 $C(\text{Shoot})$。
3. 计算两者的交集 $C(\text{HUD}) \cap C(\text{Shoot})$：UI 渲染函数不需要扣减弹药、不播放枪声；射击函数不需要把 3D 坐标投影到 2D 屏幕、也不绘制文字——**两条毫不相干的业务路径在底层同时依赖的几何函数，除了 `TraceLine` 之外几乎没有其他候选！**

> [!TIP]
> **逆向视角衔接：用 IDAPython 自动求双路径调用交集**
> 当面对包含数万函数的大型二进制（如现代商业引擎或大型安全软件）时，不必靠肉眼逐层翻看调用图。可以直接在 IDA Pro 的 Python 控制台运行下面的 20 行脚本，瞬间筛出两个独立业务入口的共同底层依赖。

```python
import idaapi, idautils, idc

def collect_callees(start_ea, max_depth=3):
    """广度优先收集函数向下最多 max_depth 层的所有内部被调函数地址"""
    visited, frontier = set(), {start_ea}
    for _ in range(max_depth):
        nxt = set()
        for fea in frontier:
            func = idaapi.get_func(fea)
            if not func:
                continue
            for head in idautils.Heads(func.start_ea, func.end_ea):
                if idaapi.is_call_insn(head):
                    for xref in idautils.XrefsFrom(head, idaapi.XREF_FAR):
                        callee = idaapi.get_func(xref.to)
                        if callee and callee.start_ea not in visited:
                            visited.add(callee.start_ea)
                            nxt.add(callee.start_ea)
        frontier = nxt
    return visited

# 将以下两个地址替换为你在 IDA 中定位到的 HUD 与 Shoot 函数首地址
hud_ea, shoot_ea = 0x1424, 0x146E
common = collect_callees(hud_ea, 3) & collect_callees(shoot_ea, 3)
for ea in sorted(common):
    print(f"Common callee: {hex(ea)} ({idc.get_func_name(ea)})")
```

---

## 三、在剥离符号的汇编中识别 3D 向量与射线数学特征

交集结果通常只剩 1–3 个候选函数（往往包含真正的 `TraceLine` 以及它内部调用的 `fabsf`/`sqrtf` 等叶子数学函数）。如何一眼在反汇编视图里验明正身并还原其原型？牢记以下四大汇编指纹：

### 指纹 1：连续 12 字节 `Vec3` 坐标读取（`+0x0`、`+0x4`、`+0x8`）

3D 坐标几乎全部采用三个连续单精度浮点数 `struct Vec3 { float x, y, z; }`。在函数入口处如果看到对同一对基址寄存器（如 `RDI` 与 `RSI`，或 32 位下的两个栈指针参数）成对读取偏移 `0x0`、`0x4`、`0x8` 的单精度浮点，且紧接着相减计算方向向量 $\vec{D} = T - O$，那几乎就是 3D 几何函数无疑：

```assembly
movss   xmm5, DWORD PTR [rsi]       ; to.x
movss   xmm4, DWORD PTR [rdi]       ; from.x
movss   xmm3, DWORD PTR [rsi+0x4]   ; to.y
movss   xmm2, DWORD PTR [rdi+0x4]   ; from.y
movss   xmm1, DWORD PTR [rsi+0x8]   ; to.z
movss   xmm0, DWORD PTR [rdi+0x8]   ; from.z
...
subss   xmm5, xmm4                  ; dir.x = to.x - from.x
subss   xmm3, xmm2                  ; dir.y = to.y - from.y
subss   xmm1, xmm0                  ; dir.z = to.z - from.z
```

### 指纹 2：输出结构体初始化中的 IEEE 754 魔数 `0x3F800000`（`1.0f`）

`TraceLine` 在正式检测碰撞前，通常会先给调用者传入的 `TraceResult*` 写入默认值：“假设未撞墙，终点即目标点，命中比例为 `1.0f`，碰撞标志为 `false`”。于是你会在函数前半段看到极具辨识度的结构体初始化序列：

```assembly
mov     rdx, QWORD PTR [rsi]            ; 拷贝 to.x 与 to.y (8 字节)
mov     QWORD PTR [rbx], rdx            ; out_res->end.x / y
mov     eax, DWORD PTR [rsi+0x8]        ; 拷贝 to.z (4 字节)
mov     DWORD PTR [rbx+0x8], eax        ; out_res->end.z
mov     DWORD PTR [rbx+0xc], 0x3f800000 ; out_res->fraction = 1.0f (IEEE 754!)
mov     BYTE PTR [rbx+0x10], 0x0        ; out_res->collided = false
```

仅仅这 6 条指令，我们就已经**无符号完整还原了 `TraceResult` 结构体的全部 17 字节字段布局**：
- `+0x00 .. +0x0B`：`Vec3 end`（12 字节）
- `+0x0C .. +0x0F`：`float fraction`（4 字节，初值 `1.0f`）
- `+0x10`：`bool collided`（1 字节，初值 `0`）

### 指纹 3：新旧浮点指令集对照（x87 FPU vs Scalar SSE）

不同年代的编译器在 32 位与 64 位下会生成不同风格的浮点指令（例如早期 32 位编译的 AssaultCube 常出现 x87 FPU 指令，而现代 MSVC/GCC 几乎全面使用 SSE 标量指令）：

| 数学语义 | 传统 32 位 x87 FPU 指令 | 现代 x86/x64 Scalar SSE 指令 |
| :--- | :--- | :--- |
| 加载 `float` 到寄存器 | `fld dword ptr [esi+4]` | `movss xmm0, dword ptr [rsi+4]` |
| 浮点加 / 减 / 乘 / 除 | `fadd` / `fsub` / `fmul` / `fdiv` | `addss` / `subss` / `mulss` / `divss` |
| 浮点比较与分支 | `fcomip st, st(1)` + `ja`/`jb` | `comiss` / `ucomiss` + `ja`/`jb` |
| 取最大 / 最小值（Slab 区间裁剪） | 条件跳转 + `fcmovb` | `maxss` / `minss` |
| 求浮点绝对值 `fabsf` | `fabs` | `andps xmm0, [mask_7fffffff]` |

### 指纹 4：剔除过小的“叶子数学函数”与过薄的“外层封装”

- **太小（仅 2–10 条指令）**：如 `andps xmm0, [0x7fffffff]; ret`，这是 `fabsf`、`floorf` 等通用基础数学辅助函数，必然被任何几何代码共享，需要从交集中排除。
- **只有一次 `call` + 一次 `xor eax, 1`**：这是类似 `IsVisible` 的语义封装层（把“是否被遮挡 `blocked`”取反为“是否可见 `!blocked`”），真正的 `TraceLine` 在它调用的下一层。

> [!WARNING]
> **常见坑点：把 `Vec3` 值传递误判为指针传递，或忽略自定义编译优化约定**
> 在 32 位 Windows 引擎（如 MSVC `/O2` 或 `/GL` 全程序优化）中，逆向分析 `TraceLine` 时有两大高频陷阱：
> 1. **结构体传值 vs 传引用**：如果源码写的是 `void TraceLine(Vec3 from, Vec3 to, ...)`（按值传递），在 32 位栈上会连续压入 **6 个 `float`（24 字节）** 而非 2 个指针（8 字节）；在 x86-64 System V ABI 下，12 字节的 `Vec3` 甚至会被拆成两个 `XMM` 寄存器传递（`xmm0` 打包 `x, y`，`xmm1` 存 `z`）！
> 2. **内联与非标准寄存器传递（`__usercall`）**：开启 LTCG 链接时优化后，编译器对非导出内部函数可能不遵守标准 `__cdecl`/`__thiscall`，直接把 `TraceResult*` 塞进 `EDI` 或 `ESI`（在 IDA 中显示为 `__usercall`）。务必以**调用点现场汇编**为准，在 IDA 中按 `Y` 手动核对每个参数所占寄存器/栈槽，切忌盲信默认猜测。

---

## 四、本地可复现实验：在无符号 3D 引擎靶标中自动定位 `TraceLine` 并还原原型

为了把上述全部 IDA Pro 静态分析理论变成你亲手可复现的硬技能，我们在本地编写一个完全无害、单文件自包含的 3D 射线检测教学靶标 `traceline_demo.cpp`（模拟 AssaultCube 风格的两个业务调用点：HUD 名称显示与武器射击命中检测），然后执行 `strip --strip-all` **彻底剥离全部函数符号**，再用真实工具链走完从零定位 `TraceLine` 的全过程。

### 1. 编写 3D 射线检测教学靶标 `traceline_demo.cpp`

```cpp
#include <cmath>
#include <cstdint>
#include <cstdio>

// 三维浮点向量：3D 引擎中最基础的 12 字节连续结构体
struct Vec3 {
    float x;  // +0x00
    float y;  // +0x04
    float z;  // +0x08
};

// 轴对齐包围盒（AABB）：用于模拟 3D 场景中的静态墙体障碍
struct AABB {
    Vec3 min_pt;  // +0x00
    Vec3 max_pt;  // +0x0C
};

// 射线检测结果结构体（类比 AssaultCube 中的 traceresult_s）
struct TraceResult {
    Vec3  end;       // +0x00: 射线终止点（撞墙时为碰撞点，否则为目标终点）
    float fraction;  // +0x0C: 命中比例 t ∈ [0.0, 1.0]，1.0 表示全程无遮挡
    bool  collided;  // +0x10: true 表示路径被墙体遮挡
};

// 场景中的角色实体模型
struct Entity {
    int         id;       // +0x00
    const char* name;     // +0x08 (8 字节对齐)
    Vec3        eye_pos;  // +0x10 (视角/眼睛 3D 坐标)
    int         hp;       // +0x1C
};

// 静态世界几何体：在 x ∈ [4.0, 6.0], y ∈ [-5.0, 5.0], z ∈ [0.0, 4.0] 处放置一堵墙
static const AABB g_world_walls[] = {
    { { 4.0f, -5.0f, 0.0f }, { 6.0f, 5.0f, 4.0f } }
};
static constexpr int g_wall_count = 1;

// 核心底层引擎函数：TraceLine（Slab Ray-AABB 碰撞检测算法）
// 返回值：true 表示途中发生碰撞（有遮挡）；false 表示视线/弹道通畅
__attribute__((noinline))
bool trace_line(const Vec3& from, const Vec3& to, TraceResult* out_res, bool check_walls) {
    Vec3 dir{ to.x - from.x, to.y - from.y, to.z - from.z };
    out_res->end = to;
    out_res->fraction = 1.0f;
    out_res->collided = false;

    if (!check_walls) {
        return false;
    }

    float best_t = 1.0f;
    bool hit = false;

    for (int i = 0; i < g_wall_count; ++i) {
        const AABB& box = g_world_walls[i];
        float tmin = 0.0f;
        float tmax = best_t;

        const float origins[3] = { from.x, from.y, from.z };
        const float dirs[3]    = { dir.x,  dir.y,  dir.z  };
        const float bmin[3]    = { box.min_pt.x, box.min_pt.y, box.min_pt.z };
        const float bmax[3]    = { box.max_pt.x, box.max_pt.y, box.max_pt.z };

        bool slab_ok = true;
        for (int axis = 0; axis < 3; ++axis) {
            if (std::fabs(dirs[axis]) < 1e-6f) {
                // 射线平行于当前轴平面：若起点不在盒体范围内则必定不相交
                if (origins[axis] < bmin[axis] || origins[axis] > bmax[axis]) {
                    slab_ok = false;
                    break;
                }
            } else {
                float inv_d = 1.0f / dirs[axis];
                float t1 = (bmin[axis] - origins[axis]) * inv_d;
                float t2 = (bmax[axis] - origins[axis]) * inv_d;
                if (t1 > t2) {
                    float tmp = t1;
                    t1 = t2;
                    t2 = tmp;
                }
                if (t1 > tmin) tmin = t1;
                if (t2 < tmax) tmax = t2;
                if (tmin > tmax) {
                    slab_ok = false;
                    break;
                }
            }
        }

        if (slab_ok && tmin >= 0.0f && tmin < best_t) {
            best_t = tmin;
            hit = true;
        }
    }

    if (hit) {
        out_res->collided = true;
        out_res->fraction = best_t;
        out_res->end = {
            from.x + dir.x * best_t,
            from.y + dir.y * best_t,
            from.z + dir.z * best_t
        };
    }
    return hit;
}

// 业务封装函数：判断观察者到目标之间视线是否通畅（类比 IsVisible）
__attribute__((noinline))
bool is_entity_visible(const Entity* viewer, const Entity* target) {
    TraceResult tr{};
    bool blocked = trace_line(viewer->eye_pos, target->eye_pos, &tr, true);
    return !blocked;
}

// 路径 1（HUD 渲染入口）：仅在目标可见时显示名称，被墙遮挡时隐藏
__attribute__((noinline))
void render_hud_target_name(const Entity* viewer, const Entity* target) {
    if (is_entity_visible(viewer, target)) {
        std::printf("[HUD_NAME] Target visible: %s (HP=%d)\n", target->name, target->hp);
    } else {
        std::printf("[HUD_NAME] Target occluded by wall (name hidden)\n");
    }
}

// 路径 2（武器射击判定入口）：调用同一底层 trace_line 检测弹道是否撞墙
__attribute__((noinline))
void fire_hitscan_weapon(const Entity* shooter, const Entity* target) {
    TraceResult tr{};
    if (trace_line(shooter->eye_pos, target->eye_pos, &tr, true)) {
        std::printf("[SHOOT] Impact wall at (%.2f, %.2f, %.2f), t=%.2f\n",
                    tr.end.x, tr.end.y, tr.end.z, tr.fraction);
    } else {
        std::printf("[SHOOT] Direct hit on %s at (%.2f, %.2f, %.2f)\n",
                    target->name, tr.end.x, tr.end.y, tr.end.z);
    }
}

int main() {
    Entity local_player{ 1, "Alice", { 0.0f, 0.0f, 1.7f }, 100 };
    Entity target_behind_wall{ 2, "Timber", { 10.0f, 0.0f, 1.7f }, 100 };
    Entity target_open_field{ 3, "Bob", { 2.0f, 3.0f, 1.7f }, 85 };

    std::printf("--- 场景 A：目标 Timber 位于墙体后方 ---\n");
    render_hud_target_name(&local_player, &target_behind_wall);
    fire_hitscan_weapon(&local_player, &target_behind_wall);

    std::printf("--- 场景 B：目标 Bob 位于空旷视野内 ---\n");
    render_hud_target_name(&local_player, &target_open_field);
    fire_hitscan_weapon(&local_player, &target_open_field);
    return 0;
}
```

### 2. 编译运行并制造“完全剥离符号”的逆向样本

```bash
g++ -O1 -fno-inline -fno-omit-frame-pointer -Wall -Wextra \
    traceline_demo.cpp -o traceline_demo
./traceline_demo

# 复制一份并彻底剥离符号表，模拟商业闭源无符号二进制
cp traceline_demo traceline_stripped
strip --strip-all traceline_stripped

# 步骤 1：等价于 IDA 的 Strings (Shift+F12)，搜索 HUD 与射击字符串偏移
strings -t x traceline_stripped | grep -E "HUD_NAME|SHOOT"
```

真实运行与字符串检索输出：

```text
--- 场景 A：目标 Timber 位于墙体后方 ---
[HUD_NAME] Target occluded by wall (name hidden)
[SHOOT] Impact wall at (4.00, 0.00, 1.70), t=0.40
--- 场景 B：目标 Bob 位于空旷视野内 ---
[HUD_NAME] Target visible: Bob (HP=85)
[SHOOT] Direct hit on Bob at (2.00, 3.00, 1.70)

   2018 [HUD_NAME] Target visible: %s (HP=%d)
   2048 [HUD_NAME] Target occluded by wall (name hidden)
   2080 [SHOOT] Impact wall at (%.2f, %.2f, %.2f), t=%.2f
   20b8 [SHOOT] Direct hit on %s at (%.2f, %.2f, %.2f)
```

### 3. 用 Python 脚本在无符号二进制中复现“双路径调用图交集”

如果没有安装 IDA Pro，也能在 Linux 终端用 50 行 Python 解析 `objdump -d -M intel` 的反汇编结果，完整复现 IDA 的字符串交叉引用与调用图交集算法（`find_common_callee.py`）：

```python
#!/usr/bin/env python3
"""
在剥离符号 (stripped) 的 ELF 二进制中，复现 IDA Pro 的
“双路径调用图交集定位法 (HUD 字符串 Xref ∩ 射击字符串 Xref -> TraceLine)”。
"""
import re
import subprocess
import sys
from collections import defaultdict

def disassemble(binary_path: str) -> list[str]:
    out = subprocess.check_output(
        ["objdump", "-d", "-M", "intel", binary_path],
        text=True,
    )
    return out.splitlines()

def parse_functions_and_calls(lines: list[str]):
    funcs, cur_func = [], None
    calls = defaultdict(set)
    rip_refs = defaultdict(set)

    insn_re = re.compile(r"^\s*([0-9a-f]+):\s+[0-9a-f ]+\t(.*)$")
    call_re = re.compile(r"\bcall\s+([0-9a-f]+)")
    rip_comment_re = re.compile(r"#\s*([0-9a-f]+)")

    for line in lines:
        m = insn_re.match(line)
        if not m:
            continue
        addr, asm = int(m.group(1), 16), m.group(2).strip()
        if asm.startswith("endbr64") and addr >= 0x1100:
            cur_func = addr
            funcs.append(cur_func)
        if cur_func is None:
            continue
        cm = call_re.search(asm)
        if cm and int(cm.group(1), 16) >= 0x1100:  # 排除 PLT 外部库桩函数
            calls[cur_func].add(int(cm.group(1), 16))
        if "rip" in asm:
            rm = rip_comment_re.search(asm)
            if rm:
                rip_refs[cur_func].add(int(rm.group(1), 16))
    return funcs, calls, rip_refs

def reachable_callees(start: int, calls: dict[int, set[int]], max_depth: int = 3) -> set[int]:
    visited, frontier = set(), {start}
    for _ in range(max_depth):
        nxt = set()
        for fn in frontier:
            for callee in calls.get(fn, set()):
                if callee not in visited:
                    visited.add(callee)
                    nxt.add(callee)
        frontier = nxt
    return visited

def main():
    lines = disassemble(sys.argv[1])
    funcs, calls, rip_refs = parse_functions_and_calls(lines)

    hud_str_addr, shoot_str_addr = 0x2018, 0x2080
    hud_fn   = next(f for f in funcs if hud_str_addr in rip_refs[f])
    shoot_fn = next(f for f in funcs if shoot_str_addr in rip_refs[f])

    hud_callees   = reachable_callees(hud_fn, calls)
    shoot_callees = reachable_callees(shoot_fn, calls)
    common        = hud_callees & shoot_callees

    print(f"[+] 通过 HUD 字符串 (0x{hud_str_addr:x}) 定位 HUD 函数   : 0x{hud_fn:x}")
    print(f"[+] 通过 SHOOT 字符串 (0x{shoot_str_addr:x}) 定位射击函数 : 0x{shoot_fn:x}")
    print(f"[+] HUD 路径向下可达内部子函数   : {[hex(x) for x in sorted(hud_callees)]}")
    print(f"[+] SHOOT 路径向下可达内部子函数 : {[hex(x) for x in sorted(shoot_callees)]}")
    print(f"[*] 双路径调用图交集 (TraceLine 候选): {[hex(x) for x in sorted(common)]}")

if __name__ == "__main__":
    main()
```

对无符号文件 `traceline_stripped` 执行该脚本，得到真实输出：

```text
[+] 通过 HUD 字符串 (0x2018) 定位 HUD 函数   : 0x1424
[+] 通过 SHOOT 字符串 (0x2080) 定位射击函数 : 0x146e
[+] HUD 路径向下可达内部子函数   : ['0x1189', '0x13da', '0x165d']
[+] SHOOT 路径向下可达内部子函数 : ['0x1189', '0x165d']
[*] 双路径调用图交集 (TraceLine 候选): ['0x1189', '0x165d']
```

### 4. 人工终审两个交集候选：秒杀锁定 `0x1189`

交集立刻将所有候选缩小到了两个地址：`0x1189` 与 `0x165d`。查看它们的反汇编，瞬间水落石出：

#### （1）候选 `0x165d`（排除：叶子数学函数 `std::fabs(float)`）

```assembly
165d:  endbr64
1661:  andps  xmm0, XMMWORD PTR [rip+0xb08]  ; 清除 IEEE 754 符号位即取绝对值
1668:  ret
```

#### （2）候选 `0x1189`（确认：核心 `trace_line` 函数）

查看它在 Slab 区间求交循环中的真实 SSE 汇编片段（截取自本地编译结果）：

```assembly
12ac:  movss  xmm2, DWORD PTR [rip+0xd50]    ; 加载 1.0f
12b9:  divss  xmm2, xmm4                     ; inv_d = 1.0f / dirs[axis]
12bd:  movss  xmm3, DWORD PTR [rbp+r13-0x68] ; origins[axis]
12c4:  movss  xmm0, DWORD PTR [rbp+r13-0x50] ; bmin[axis]
12cb:  subss  xmm0, xmm3                     ; bmin[axis] - origins[axis]
12cf:  mulss  xmm0, xmm2                     ; t1 = (bmin - origin) * inv_d
12d3:  movss  xmm1, DWORD PTR [rbp+r13-0x44] ; bmax[axis]
12da:  subss  xmm1, xmm3                     ; bmax[axis] - origins[axis]
12de:  mulss  xmm1, xmm2                     ; t2 = (bmax - origin) * inv_d
12e2:  comiss xmm0, xmm1                     ; 比较 t1 与 t2 并确保 t1 <= t2
...
12f3:  maxss  xmm7, DWORD PTR [rbp-0x74]     ; tmin = max(t1, tmin)
12fd:  minss  xmm0, DWORD PTR [rbp-0x78]     ; tmax = min(t2, tmax)
1307:  comiss xmm7, xmm0                     ; 若 tmin > tmax 则射线未穿过盒体
130a:  ja     13ca                           ; 跳出循环返回不相交
```

#### （3）顺带还原 HUD 路径中间封装 `0x13da`（即 `is_entity_visible`）

```assembly
13f5:  lea    rdx, [rbp-0x20]   ; 参数 3: 栈上局部变量 TraceResult*
13f9:  add    rsi, 0x10         ; 参数 2: &target->eye_pos  (揭示 Entity 偏移 +0x10!)
13fd:  add    rdi, 0x10         ; 参数 1: &viewer->eye_pos
1401:  mov    ecx, 0x1          ; 参数 4: check_walls = true
1406:  call   1189              ; 调用核心 trace_line
140b:  xor    eax, 0x1          ; 返回 !blocked（视线是否通畅）
```

短短几步，我们不仅在完全剥离符号的二进制中精准定位了 `trace_line`（`0x1189`）与 `is_entity_visible`（`0x13da`），还一举反推出了 `Entity::eye_pos` 偏移 `+0x10`、`TraceResult` 的 17 字节字段布局与 `trace_line` 完整的 4 参数函数原型！

---

## 五、蓝队与多人联机安全架构视角：为什么可见性与命中检测必须上移至服务端？

站在游戏安全架构师与蓝队工程师的角度，定位 `TraceLine` 的过程恰恰暴露了传统轻量级 FPS 架构（尤其是早期开源引擎与客户端信任模型）的两大根本性安全缺陷：

1. **客户端权威命中风险**：如果由客户端本地执行 `TraceLine` 后直接向服务端汇报“我击中了实体 #2 的头部”，不可信客户端完全可以篡改逻辑或绕过碰撞检测，导致严重的穿墙命中与异常击杀。
2. **全图实体坐标泄露风险**：之所以客户端能够对墙体后方的目标执行本地 `TraceLine`（判断墙后有没有人），前提是**服务端把墙体另一侧原本不可见的敌人坐标也实时发给了客户端**。一旦数据到达客户端内存，无论本地 HUD 怎么隐藏名字，信息在物理层面就已经泄露。

因此，现代竞技 FPS 与高安全联机引擎（如 Valve Source / CS2、Valorant、Overwatch 等）均从架构层面重构了射线检测与可见性管线：

| 架构安全机制 | 解决的核心痛点 | 工程实现原理 |
| :--- | :--- | :--- |
| **服务端权威射线检测 + 延迟补偿（Server-Side Lag Compensation）** | 防止伪造命中与穿墙击杀 | 客户端仅上报开火时刻的视角朝向与逻辑帧号（Tick）；服务端将世界实体包围盒**回滚（Rewind）**至玩家开火瞬间（扣除网络 RTT 延迟）后，在服务端亲自执行权威 `TraceLine` 判定是否命中 |
| **服务端可见性剔除（PVS / Anti-Wallhack Culling / Fog-of-War）** | 防止墙后实体坐标泄露 | 服务端根据地图预计算潜在可见集（PVS）与动态遮挡射线，**仅向客户端同步当前可见或即将转角遭遇的实体网络包**；对被多层墙体完全遮挡的远端玩家，根本不下发其精确坐标 |
| **服务端几何一致性与统计风控** | 识别异常准星预瞄与非人类行为 | 服务端持续审计玩家瞄准角速度曲线、隔墙预瞄停留时长分布与命中率异常离群度，将高风险对局交由服务端反作弊裁决，而非完全依赖客户端本地校验 |

> [!TIP]
> **逆向视角衔接：静态分析是发现架构信任边界缺陷的显微镜**
> 当你作为安全工程师审计一款 3D 联机客户端或工业仿真软件时，定位 `TraceLine`、`IsVisible` 与网络发包函数之间的调用关系，能够迅速回答一个决定性的安全架构问题：**“本地 `TraceLine` 的计算结果只是用于渲染视觉特效（如墙面弹孔与准星提示），还是被直接打包发给了服务端当作权威判定？”**——如果是后者，这就是必须立即修复的高危架构缺陷。

---

## 课后动手小练习

### 练习 1：从汇编现场反推未知引擎的 `TraceLine` 函数原型

在 IDA Pro 分析某个 64 位 Linux 3D 引擎时，你在某个可见性检查函数中看到如下调用片段：

```assembly
lea     rdx, [rbp-0x30]         ; 栈上预留了 0x20 字节缓冲区
lea     rsi, [r12+0x18]         ; r12 为目标 Entity*
lea     rdi, [rbx+0x18]         ; rbx 为观察者 Entity*
mov     ecx, 0x1
mov     r8, rbx                 ; 传入观察者自身指针
call    sub_4051A0
test    al, al
jz      loc_4058F0
```

进入 `sub_4051A0` 头部后看到：

```assembly
mov     DWORD PTR [rdx+0x0c], 0x3f800000
mov     BYTE PTR  [rdx+0x10], 0x0
```

请回答：
1. 根据 System V AMD64 调用约定（前 6 个整型/指针参数依次为 `RDI`、`RSI`、`RDX`、`RCX`、`R8`、`R9`），还原 `sub_4051A0` 的 5 个参数分别代表什么语义？
2. `Entity` 结构体中眼睛坐标（`eye_pos`）位于什么偏移？为什么要把第 5 个参数 `rbx` 传进去？

<details><summary>点击查看参考答案与解析</summary>

1. **`sub_4051A0` 的 5 个参数语义与 C++ 原型还原**：
   - `RDI`：`const Vec3* from`（观察者起点坐标指针）
   - `RSI`：`const Vec3* to`（目标终点坐标指针）
   - `RDX`：`TraceResult* out_res`（输出结构体指针，函数内部在 `+0x0C` 写入 `1.0f` 即 `0x3f800000`，在 `+0x10` 写入 `false`）
   - `RCX`：`bool check_walls` 或 `uint32_t mask`（碰撞过滤标志，此处传入 `1`）
   - `R8`：`const Entity* ignore_entity`（要忽略的实体指针，传入观察者 `rbx`）
   - 返回值通过 `test al, al` 检测，为 `bool`。

```cpp
bool TraceLine(const Vec3* from, const Vec3* to, TraceResult* out_res,
               uint32_t mask, const Entity* ignore_entity);
```

2. **`Entity` 偏移与第 5 参数的工程原因**：
   - `Entity::eye_pos` 位于偏移 **`+0x18`**（`lea rdi, [rbx+0x18]` 与 `lea rsi, [r12+0x18]`）。
   - 传入 `ignore_entity = rbx` 是 3D 引擎中极经典的设计：**射线起点就在观察者自己身体包围盒内部**，如果不告知 `TraceLine` 跳过发射者自身，射线走出的第一步就会立刻与玩家自己的碰撞盒相交，导致误判“开枪打中了自己”。

</details>

### 练习 2：为什么双路径交集法中需要排除 `fabsf` 一类的叶子函数？

在本文第 4 节的 `traceline_stripped` 实验中，HUD 与射击两条路径的调用交集输出了 `['0x1189', '0x165d']`。如果面对一个真实的大型引擎，交集里可能出现十几个公共函数（如 `memcpy`、`operator new`、`Vec3::operator-`、`fabsf`、`sqrtf`）。请你设计两条自动化过滤启发式规则（Heuristic），升级 `find_common_callee.py` 使其自动按“最像 `TraceLine`”的概率从高到低排序。

<details><summary>点击查看参考答案与解析</summary>

在静态逆向自动化脚本中，可以组合以下高区分度的启发式评分规则：

1. **拓扑支配过滤（排除交集内被其他交集元素调用的子函数）**：
   - 若交集中的函数 $B$（如 `0x165d` `fabsf`）被同在交集中的函数 $A$（如 `0x1189` `trace_line`）直接调用，说明 $B$ 只是 $A$ 的底层数学辅助依赖，直接降低 $B$ 的优先级，保留最高层的公共交集节点 $A$。
2. **指令规模与 SSE/FPU 浮点指令密度打分**：
   - 剔除指令条数 `< 15` 的极短叶子工具函数（如向量加减、绝对值）；
   - 统计每个候选函数内的单精度浮点指令占比（`movss`/`subss`/`mulss`/`divss`/`comiss`/`minss`/`maxss` 或 x87 `fld`/`fsub`/`fmul`）以及是否出现 `0x3f800000`（`1.0f`）常量——真正的 `TraceLine` 几乎总在这两项指标上排名第一。

</details>

### 练习 3：动手实践——向教学靶标新增第二堵墙并验证最近交点选择

请修改第 4 节的 `traceline_demo.cpp`，在 `g_world_walls[]` 中增加第二堵更靠近观察者的薄墙 `{ { 2.0f, -5.0f, 0.0f }, { 2.5f, 5.0f, 4.0f } }`，同步更新 `g_wall_count = 2`。重新编译运行，观察场景 A 与场景 B 的碰撞点 `end` 和 `fraction` 发生了什么变化，并思考为什么 `trace_line` 内部必须维护 `best_t`（最近命中比例）而不是遇到第一个相交墙体就 `break`？

<details><summary>点击查看参考答案与解析</summary>

- **场景 A（目标 `Timber` 在 `(10, 0, 1.7)`）**：射线同时穿过 `x ∈ [2.0, 2.5]`（$t = 0.20$）与 `x ∈ [4.0, 6.0]`（$t = 0.40$）两堵墙；由于维护了 `best_t`，最终命中较近的新墙，输出 `Impact wall at (2.00, 0.00, 1.70), t=0.20`。
- **场景 B（目标 `Bob` 在 `(2.0, 3.0, 1.7)`）**：射线在终点 `x = 2.0` 处恰好抵达新墙边界（$t = 1.0$），因判断条件为 `tmin < best_t`（严格小于 `1.0f`），在边界外仍视为未提前遮挡；若将 Bob 移至 `(3.0, 3.0, 1.7)`，则会撞在 `x = 2.0` 处（$t = 0.67$）。
- **为什么不能遇到第一堵相交墙体就 `break`**：`g_world_walls[]` 数组中的墙体存储顺序通常与玩家当前的实时位置和朝向无关（远处的墙体完全可能排在数组第 0 项）。如果遇到第一个相交的远处墙体就立即返回，就会发生“子弹穿过近处掩体打到远处背景墙”的严重物理 Bug。因此真实引擎要么像本例一样持续缩紧 `tmax = best_t` 遍历所有候选体，要么通过 BVH / Octree 按距离由近到远遍历剪枝。

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[封包组包与发送函数的动态逆向分析：x64dbg 调用栈回溯与调用约定还原](./03-reverse-engineering-tibia-packet-function-x64dbg-tutorial.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[逆向 KeyGenMe 算法并编写 Python 算号器](./05-ziggy-s-keygenme-0-reverse-engineering-tutorial.md)

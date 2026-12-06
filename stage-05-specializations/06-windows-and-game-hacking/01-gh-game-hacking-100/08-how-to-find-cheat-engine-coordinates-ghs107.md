# 定位三维空间坐标：未知初始值扫描与浮点数内存结构（How To Find Cheat Engine Coordinates | GHS107）

> 📍 **当前位置**：[首页](../../../README.md) › [🧭 通关向导](../../../LEARNING-PATH.md) › [阶段 5](../../README.md) › [方向目录](../README.md) › [5.6.1 游戏内存分析入门（GH 100）](./README.md) › 第 8 / 9 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [阶段 5：细分方向进阶（6 大方向全深度展开）](../../README.md) |
> | **所属课程** | [5.6.1 Guided Hacking — Game Hacking 100 入门主线](./README.md)（第 8 / 9 课） |
> | **原视频 / 课程直达** | [YouTube: How To Find Cheat Engine Coordinates 🔥 GHS107](https://www.youtube.com/watch?v=Ym921qmVJ4s&list=PLt9cUwGw6CYHfDY-vj1AFxfWCd5r9bPd4&index=8) ｜ [GH 配套文字教程](https://guidedhacking.com/threads/gh107-how-to-find-coordinates-with-cheat-engine.20400/) |
> | **时长 / 章节范围** | 1:31（GHS107 精讲：三维坐标 `(X, Y, Z)` 浮点表示、`Unknown Initial Value` 差分扫描定位角色位置全流程） |
> | **前置知识** | Cheat Engine 基础数据类型（GH103）、未知初始值与变动值扫描（GH104）、Cheat Table 保存与热键管理（GH106） |
> | **资料溯源与严谨度标注** | 基于本集原视频元数据与对应核心逆向技术原理编写，原样本逐帧细节与偏移请对照原视频；本文使用本地自编译的无害 3D 实体内存模拟程序（C 语言，GCC 13.3）与 Python 3.12 浮点数内存差分扫描器完整复现原课定位逻辑、邻域结构体还原及服务端防作弊位移校验原理 |

## 本节学习目标

学完本课后，你将能够：

1. 深刻理解 3D 游戏引擎中角色空间坐标 **`Vec3 (X, Y, Z)`** 的内存连续布局、**IEEE 754 单/双精度浮点数（`Float` / `Double`）** 字节表示，以及主流引擎 **Z-Up** 与 **Y-Up** 坐标系约定差异。
2. 熟练掌握 **未知初始值（Unknown Initial Value）→ 高度单轴升降（Increased / Decreased）→ 静止过滤（Unchanged）→ 相邻偏移（`±0x04 / ±0x08`）还原三轴** 的标准化坐标定位流水线。
3. 能够利用安全微调测试与写入指令溯源（`Find out what writes to this address`），精准区分内存中的 **权威物理坐标** 与 **渲染网格副本 / 相机坐标 / 历史插值坐标**。
4. 从游戏安全与反作弊防御架构视角，解释为什么联机游戏绝不能采信客户端上报坐标，并能够编写服务端水平/垂直位移合法性校验逻辑以防御瞬移与飞天漏洞。

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **3D Coordinates (`X, Y, Z`)** | 三维世界坐标 | 描述游戏对象在三维虚拟世界空间位置的三个实数分量，是空间分析、地图调试与物理引擎的核心状态 |
| **Vector3 (`Vec3`)** | 三维向量结构体 | 引擎中保存坐标的标准数据结构，通常为 3 个连续排列的 32 位 `float`（共占 12 字节，偏移依次为 `+0x00/+0x04/+0x08`） |
| **IEEE 754 Float / Double** | 单/双精度浮点数 | 计算机表示带小数实数的国际标准；大多数 3D 游戏用 4 字节 `Float`，超大世界（如 UE5 LWC / 太空模拟）会用 8 字节 `Double` |
| **Unknown Initial Value** | 未知初始值扫描 | 当界面不显示角色精确坐标数字时，在首轮扫描记录整个可读写内存快照，用于后续增量/变动对比的扫描模式 |
| **Changed / Unchanged Value** | 变动值 / 未变动值 | 核心双向过滤算子：移动后搜 `Changed`，原地不动时反复搜 `Unchanged` 可瞬间剔除计时器、动画、粒子等噪声变量 |
| **Z-Up vs Y-Up** | Z 轴朝上 / Y 轴朝上 | 两大引擎坐标轴约定：Unreal / Source 以 `Z` 为高度轴，Unity / OpenGL / Direct3D 常见以 `Y` 为高度轴 |
| **Fast Scan (Alignment)** | 内存对齐快速扫描 | Cheat Engine 默认开启按 4 字节对齐扫描，能提速 4 倍且精准命中 C/C++ 结构体中的标准对齐 `float` 字段 |
| **Browse Memory Region** | 浏览内存区域 | CE 内存查看器功能（快捷键 `Ctrl + B`）；找到单轴（如高度 `Z`）后直接向前后偏移 `±4`/`±8` 字节即可收齐其余两轴 |
| **Camera Position** | 相机坐标 | 内存中最常与角色坐标混淆的“双胞胎副本”，高度通常比角色脚底坐标高出一个固定眼高偏移（如 `+1.70m`） |
| **Physics / Transform Component** | 物理 / 变换组件 | 引擎实体对象中真正持有权威空间坐标的核心子对象，往往同时紧邻存储着速度向量（下一课 GHS108）与旋转角 |
| **Client-Side Prediction** | 客户端预测 | 联机游戏为了零延迟手感允许客户端先本地算位移，但最终位置必须接受服务端回算与纠偏（Rubber-banding） |
| **Teleport / Fly Hack Validation** | 瞬移与飞天校验 | 服务端依据单帧最大移动速度、重力加速度及射线碰撞检测，拦截异常位移篡改的核心反作弊机制 |

---

## 一、三维坐标在内存里长什么样？`Vec3`、IEEE 754 与坐标系约定

在前面几课中，你扫描的血量、金币大多是直接印在屏幕 HUD 上的整数（`4 Bytes`）。但角色当前站在世界里的精确位置 `(X, Y, Z)`，绝大多数游戏既不会显示在屏幕上，也不是整数——因为角色在 3D 空间中的移动是平滑连续的，每帧可能只前进 `0.08312` 米。

### 1. 连续的 `Vec3` 结构体与 IEEE 754 浮点编码
在 C/C++ 编写的游戏引擎（Unreal、Source、Unity Native 层、自研引擎）中，空间位置几乎总是封装成一个紧凑的 `Vec3` 结构体，并嵌入在 `Player` 或 `Entity` 对象的内存块里：

```text
GameWorldBlock / Entity 结构体典型内存布局（Z-Up 约定，小端字节序 x86-64）
偏移量       字段名             类型        示例数值       小端原始内存字节 (Hex)
-----------------------------------------------------------------------------------
+0x00       entity_id         uint32_t    0x00001001    01 10 00 00
+0x04       hp                int32_t     100           64 00 00 00
+0x08       frame_timer       float       100.000f      00 00 C8 42   <-- 每帧自增干扰项
+0x0C       wind_phase        float       0.250f        00 00 80 3E   <-- 环境波动干扰项
+0x10  ┌──  pos.x             float       12.500f       00 00 48 41   ┐
+0x14  ├──  pos.y             float       -4.250f       00 00 88 C0   ├─ 连续 12 字节 Vec3!
+0x18  └──  pos.z (高度轴)     float       10.000f       00 00 20 41   ┘
+0x1C       prev_pos (Vec3)   float[3]    上一帧历史坐标（12 字节）
+0x28       velocity (Vec3)   float[3]    速度向量 (vx, vy, vz) <-- 下一课 GHS108 主角！
+0x34       camera_pos (Vec3) float[3]    相机坐标 (12.50, -4.25, 11.70) <-- 眼高 +1.70m
```

理解这张内存图能给你带来两个巨大的逆向红利：
- **为什么首选 `Float`（32 位，4 字节）？** 因为现代 CPU 的 SSE/AVX 向量寄存器（`xmm0`–`xmm15`）与显卡着色器天然以 32 位单精度浮点为核心吞吐单位。只有少数超大尺度地图游戏（例如开启了 Large World Coordinates 的 Unreal Engine 5、Minecraft、太空模拟游戏）为避免远离原点后的浮点精度抖动，才会采用 **8 字节 `Double`**；
- **为什么找到一个轴就等于找到全部三个轴？** 因为 `x`、`y`、`z` 在内存里**紧挨着存放，步长恰好是 `sizeof(float) = 4` 字节**（若为 `Double` 则是 `8` 字节）！你根本不需要傻傻地做三遍完整扫描。

### 2. 必须提前知道的引擎差异：Z-Up vs Y-Up
不同 3D 引擎对“哪根轴代表高度（垂直朝上）”存在两种历史流派，扫描前务必心中有数：

| 坐标系约定 | 高度轴（跳跃时增大） | 水平地面平面 | 常见代表引擎 / 图形 API | 找到高度轴后，其余两轴偏移 |
| :--- | :---: | :---: | :--- | :--- |
| **Z-Up** | **`Z`** | `X, Y` 平面 | Unreal Engine、Source Engine（CS/HL）、CryEngine、Blender | `X = addr - 0x08`, `Y = addr - 0x04` |
| **Y-Up** | **`Y`** | `X, Z` 平面 | Unity、Godot、OpenGL、Direct3D 常见框架 | `X = addr - 0x04`, `Z = addr + 0x04` |

---

## 二、标准定位流水线：Unknown Initial Value + 垂直轴突破法

原视频核心强调了利用 **Unknown Initial Value（未知初始值）** 与 **Changed Value（变动值）** 逐步缩小坐标候选集的思路。但在真实 3D 游戏中，如果在平地上随便乱跑再搜 `Increased` / `Decreased`，新手经常把候选集扫空（`0 results`）——为什么？

原因很简单：**你在平地上按 `W` 键向前走时，前进方向取决于当前视角朝向（Yaw 角），可能沿世界坐标的 `-X` 或 `-Y` 方向移动，坐标值其实是变小而不是变大！** 甚至斜着走时 `X` 增大而 `Y` 减小，你根本无法凭肉眼判断应该点 `Increased` 还是 `Decreased`。

因此，实战中最稳、最快的破局点永远是 **“垂直轴（高度）突破法”**：只要游戏里能**跳起来、上楼梯、爬斜坡或乘电梯**，向上时高度坐标必然严格 **Increased**，落地或下坡时必然严格 **Decreased**，完全不受相机朝向干扰！完整决策流程如下：

```mermaid
flowchart TD
    S1["1. 设置 Value Type = Float 并扫描 Unknown Initial Value"] --> S2["2. 角色原地跳跃或走上台阶改变高度"]
    S2 --> S3["3. 立即搜索 Increased Value 或 Changed Value"]
    S3 --> S4["4. 停在高处平台或落地后完全静止不动"]
    S4 --> S5["5. 连续执行 2-3 次 Unchanged Value 过滤噪声"]
    S5 --> S6["6. 从高处跳下或走下台阶并搜索 Decreased Value"]
    S6 --> S7{"7. 候选地址是否少于 30 个?"}
    S7 -- "否，继续循环高低移动与静止过滤" --> S2
    S7 -- "是，拖入地址列表逐一安全微调测试" --> S8["8. 选中真高度地址按 Ctrl+B 浏览相邻 +-4 字节收齐 X Y Z"]
```

### 扫描操作中的三个核心微操技巧
1. **善用 `Unchanged Value`（静止过滤）杀掉 99% 的垃圾噪声**：游戏内存里每秒钟有成千上万个浮点数在自动跳动——帧计时器、粒子特效、水流动画、草木风吹相位、角色呼吸摇摆。只要你在平地上站稳不动（不要晃鼠标！），每隔 1 秒连续点几次 **`Unchanged Value`**，这些与角色位移无关的动态噪声会被成片清除！
2. **跳跃瞬间如何卡点？使用 Cheat Engine 的暂停进程热键**：如果游戏里没有楼梯、只能原地跳跃（空中停留不到 0.5 秒），手速来不及切到 CE 点扫描怎么办？打开 CE 的 `Edit -> Settings -> Hotkeys`，给 **Pause the selected process** 绑定一个快捷键（如 `Pause` 或 `Ctrl + P`）。在角色跳到最高点的瞬间按暂停热键冻结整个游戏进程，从容切出 CE 扫描 **`Increased Value`**，再解除暂停让角色落地，扫描 **`Decreased Value`**，一击命中！
3. **扫不到 `Float` 时的备选检查清单**：
   - 检查是否误用了平地单向增减（先退回到仅使用 `Changed Value` + `Unchanged Value` 组合验证）；
   - 将 `Value Type` 切换为 **`Double`**（针对 UE5 大世界、Minecraft 等 64 位坐标引擎）；
   - 极少数纯 2D 像素游戏或早期固定小数点（Fixed-Point）引擎可能使用 **`4 Bytes` 整数**存储像素坐标，此时可把类型改为 `All` 进行兜底探测。

> [!TIP]
> **逆向视角衔接**：在逆向工程中，定位到 `pos` 三维坐标的意义远远超过“查看角色在哪里”——它是打开整个 **`Player / Entity` 核心 C++ 类对象** 的万能钥匙！拿到 `pos.z` 的真实地址后，立即在 Cheat Engine 中对其右键使用 **`Browse this memory region (Ctrl + B)`** 并将显示格式切为 `Display Type -> Float`，或者用 **`Tools -> Dissect data/structures`** 从 `addr - 0x40` 展开观察：你会发现紧挨着坐标周围，往往就躺着 **速度向量 `velocity`（下一课 GHS108！）**、**视角俯仰/偏航角 `pitch/yaw`**、**着地标志位 `isGrounded`** 甚至 **生命值 `hp`**！

---

## 三、进阶排错：如何分辨“真物理坐标”与“假视觉/相机副本”

很多初学者严格按上面的步骤扫完，最后列表里剩下 6–15 个一模一样跳动的浮点数，满怀期待地把第一个改成更大的数字，结果却遇到两种诡异现象：
- **现象 A（瞬间弹回）**：刚把 `10.0` 改成 `15.0`，不到 0.1 秒它自己又跳回 `10.0`，角色纹丝不动；
- **现象 B（只有画面/相机动）**：改完后屏幕镜头突然蹿到天花板，或者角色影子漂浮起来，但角色实体还在原地卡着！

这并不是扫描失败，而是现代 3D 游戏引擎的**多模块数据同步架构**导致的必然结果。内存中同时存在四类随角色移动而变化的高度浮点数：

| 内存副本类型 | 数值特征 | 修改它后会发生什么 | 底层写入指令特征（`Find out what writes`） |
| :--- | :--- | :--- | :--- |
| **1. 权威物理坐标（真目标）** | 角色脚底/质心的真实世界坐标 | 将高度 **`+2.0`** 后角色真实浮空并受重力自然下落 | 常由物理积分器写入（包含 `addss` / `addps` 累加 `pos += vel * dt`） |
| **2. 渲染网格 / 骨骼副本** | 与真实坐标几乎相等 | 每帧立即被权威坐标覆盖弹回，或仅模型瞬闪一帧 | 通常仅被一条简单的复制指令（`movss` / `movaps`）每帧覆写 |
| **3. 相机坐标（Camera Pos）** | 常比角色脚底高出固定眼高（如 `+1.70`）或带后撤偏移 | 镜头视角瞬间拉高/穿模，但物理碰撞体未移动 | 由相机跟随更新函数写入，且**转动鼠标视角**时往往会变动 |
| **4. 历史 / 插值坐标（PrevPos）** | 与当前坐标相差 1 帧的微小滞后量 | 修改后可能引起轻微画面抖动，随即被新一帧覆盖 | 在物理步进前用于备份旧坐标，供引擎计算瞬时速度 |

### 实操鉴别“两步法”
1. **第一步：原地转鼠标 + 安全小幅微调**：
   - 先保持角色原地不动，只**大幅度旋转鼠标视角**，然后搜一次 `Unchanged Value`——第三人称相机坐标（会绕着角色公转）会立刻被精准筛掉！
   - 对剩余的几个候选地址，**千万不要直接填入 `9999`**！每次只对单个候选地址的垂直值做 **`+2.0`（或 `+3.0`）** 的温和微调（相当于原地小跳一下）：真正能让角色实体腾空随后受重力落回地面的那一个，才是权威物理坐标；
2. **第二步：查看写入指令溯源**：
   - 若直接修改后被瞬间回弹，说明你摸到的可能是只读渲染副本，也可能是游戏内部有一套外层物理引擎（如 PhysX / Havok）在同步位置。此时对候选地址右键 **`Find out what accesses / writes to this address`**，沿着汇编里的源寄存器（如 `mov eax, [rsi+10]` 中的 `rsi+10`）向上游反推一层，就能顺藤摸瓜找到真正的源头物理对象。

> [!WARNING]
> **常见坑点与避坑指南**：
> 1. **切勿向坐标地址写入极端大数或非法值**：随意输入 `99999`、`1e20` 或误把整型字节写成浮点 `NaN`，极易导致角色掉出地图碰撞边界（Out of Bounds）触发虚空致死、物理引擎除零崩溃，甚至损坏单机自动存档！单机调试务必先备份存档，且采用 `+1.0` ~ `+5.0` 的小增量测试。
> 2. **注意“呼吸/待机微动”引起的 `Unchanged Value` 误杀**：部分写实动作游戏在角色站立待机时，骨骼或相机有微弱的呼吸上下起伏（幅度 `0.001`–`0.02`）。如果你在连续点 `Unchanged Value` 后突然发现所有地址归零，不要慌——可改用 **`Value between`**（限定合理范围，如 `-10000` 到 `10000`）或利用 CE 设置里的 **`Rounded (default)` / 近似容差**，避免把微小浮点抖动误判为变动。

---

## 四、本地可复现实战：自编译 3D 世界靶标与 Python 浮点数差分扫描器

为了把上述“未知初始值 → 上升 → 静止去噪 → 下降 → 静止确认 → 识别相机眼高差 → 偏移还原完整 `Vec3`”的全流程彻底具象化，我们在本地构建一套完全透明、可逐字节核对的 C + Python 实验。

### 实验 1：自编译 3D 实体内存模拟器（`mini_3d_world.c`）

程序构造了一块 64 字节的连续结构体内存，同时包含真实物理坐标 `pos`（Z-Up）、上一帧坐标 `prev_pos`、速度向量 `velocity`、带 `+1.70m` 眼高偏移的相机坐标 `camera_pos`，以及两个每帧跳动的噪声浮点变量 `frame_timer` 与 `wind_phase`，并按 5 个典型动作导出原始二进制内存快照：

```c
#include <stdio.h>
#include <stdint.h>
#include <stddef.h>
#include <string.h>

/* 三维向量结构体（常见 Z-Up 引擎布局：连续 12 字节 IEEE 754 Float） */
typedef struct {
    float x;    /* +0x00: 东西向水平坐标 */
    float y;    /* +0x04: 南北向水平坐标 */
    float z;    /* +0x08: 垂直高度坐标（Z-Up 约定） */
} Vec3;

/* 模拟游戏引擎的连续内存区块（包含实体核心数据 + 相机 + 干扰变量） */
typedef struct {
    uint32_t entity_id;     /* +0x00: 实体唯一 ID */
    int32_t  hp;            /* +0x04: 当前生命值 */
    float    frame_timer;   /* +0x08: 每帧自增计时器（干扰项：静止时也会变） */
    float    wind_phase;    /* +0x0C: 环境风噪相位（干扰项：每帧波动） */
    Vec3     pos;           /* +0x10: 真实物理坐标 (x=+0x10, y=+0x14, z=+0x18) */
    Vec3     prev_pos;      /* +0x1C: 上一帧历史坐标（用于速度与插值计算） */
    Vec3     velocity;      /* +0x28: 三维速度向量（为下一课 GHS108 埋下伏笔） */
    Vec3     camera_pos;    /* +0x34: 第一人称相机坐标（pos.z + 1.70m 眼高） */
} GameWorldBlock;

/* 将内存快照写入文件，供后续 Python 扫描器模拟 Cheat Engine 差值过滤 */
static void save_snapshot(const char *path, const GameWorldBlock *blk) {
    FILE *fp = fopen(path, "wb");
    if (!fp) return;
    fwrite(blk, sizeof(GameWorldBlock), 1, fp);
    fclose(fp);
}

/* 同步相机位置（模拟引擎渲染管线：相机高度 = 角色脚底 Z + 1.70 眼高） */
static void sync_camera(GameWorldBlock *blk) {
    blk->camera_pos.x = blk->pos.x;
    blk->camera_pos.y = blk->pos.y;
    blk->camera_pos.z = blk->pos.z + 1.70f;
}

/* 以小端字节序打印一个 float 的 IEEE 754 十六进制内存字节 */
static void print_float_bytes(const char *label, float val) {
    uint8_t b[4];
    memcpy(b, &val, 4);
    printf("  %-14s = %8.3f | 小端内存字节: %02X %02X %02X %02X\n",
           label, val, b[0], b[1], b[2], b[3]);
}

int main(void) {
    GameWorldBlock world;
    memset(&world, 0, sizeof(world));

    /* 初始化实体：位于 (12.50, -4.25, 10.00) 平台，静止站立 */
    world.entity_id   = 0x00001001;
    world.hp          = 100;
    world.frame_timer = 100.00f;
    world.wind_phase  = 0.25f;
    world.pos         = (Vec3){ 12.50f, -4.25f, 10.00f };
    world.prev_pos    = world.pos;
    world.velocity    = (Vec3){ 0.00f, 0.00f, 0.00f };
    sync_camera(&world);

    printf("=== Mini 3D World 结构体偏移与 IEEE 754 内存视图 ===\n");
    printf("结构体总大小: %zu 字节\n", sizeof(GameWorldBlock));
    printf("  +0x%02zX frame_timer | +0x%02zX wind_phase\n",
           offsetof(GameWorldBlock, frame_timer), offsetof(GameWorldBlock, wind_phase));
    printf("  +0x%02zX pos.x       | +0x%02zX pos.y       | +0x%02zX pos.z\n",
           offsetof(GameWorldBlock, pos.x), offsetof(GameWorldBlock, pos.y),
           offsetof(GameWorldBlock, pos.z));
    printf("  +0x%02zX prev_pos.x  | +0x%02zX velocity.x  | +0x%02zX camera_pos.z\n",
           offsetof(GameWorldBlock, prev_pos.x), offsetof(GameWorldBlock, velocity.x),
           offsetof(GameWorldBlock, camera_pos.z));

    printf("\n[初始 pos 的 IEEE 754 单精度浮点数内存表示]\n");
    print_float_bytes("pos.x (+0x10)", world.pos.x);
    print_float_bytes("pos.y (+0x14)", world.pos.y);
    print_float_bytes("pos.z (+0x18)", world.pos.z);

    /* 快照 0：初始站立 -> 对应 CE "Unknown Initial Value" */
    save_snapshot("snap0_init.bin", &world);

    /* 快照 1：角色跳上高台（Z 增大 +2.50）-> 对应 CE "Increased Value" */
    world.frame_timer += 0.10f;
    world.wind_phase  += 0.07f;
    world.prev_pos     = world.pos;
    world.pos.z       += 2.50f;          /* 10.00 -> 12.50 */
    world.velocity.z   = 5.20f;
    sync_camera(&world);                 /* camera_pos.z: 11.70 -> 14.20 */
    save_snapshot("snap1_jump_up.bin", &world);

    /* 快照 2：角色站上 12.50 高台保持不动 -> 对应 CE "Unchanged Value" */
    world.frame_timer += 0.10f;
    world.wind_phase  -= 0.03f;
    world.prev_pos     = world.pos;      /* 历史坐标追平为 12.50 */
    world.velocity.z   = 0.00f;          /* 速度归零 */
    sync_camera(&world);
    save_snapshot("snap2_stand_high.bin", &world);

    /* 快照 3：从高台走回 10.00 地面（Z 减小）-> 对应 CE "Decreased Value" */
    world.frame_timer += 0.10f;
    world.wind_phase  += 0.05f;
    world.prev_pos     = world.pos;
    world.pos.z       -= 2.50f;          /* 12.50 -> 10.00 */
    world.velocity.z   = -4.00f;
    sync_camera(&world);                 /* camera_pos.z: 14.20 -> 11.70 */
    save_snapshot("snap3_drop_down.bin", &world);

    /* 快照 4：落地后继续静止站立 -> 对应 CE "Unchanged Value" */
    world.frame_timer += 0.10f;
    world.wind_phase  += 0.04f;
    world.prev_pos     = world.pos;      /* 此时 prev_pos.z 再次变化，会被过滤！ */
    world.velocity.z   = 0.00f;
    sync_camera(&world);
    save_snapshot("snap4_stand_ground.bin", &world);

    printf("\n[+] 已生成 5 帧内存快照 (snap0 ~ snap4)，共 %zu 字节/帧。\n",
           sizeof(GameWorldBlock));
    return 0;
}
```

编译运行（GCC 13.3 实测）：

```bash
gcc -Wall -Wextra -O0 -g mini_3d_world.c -o mini_3d_world
./mini_3d_world
```

实测输出：

```text
=== Mini 3D World 结构体偏移与 IEEE 754 内存视图 ===
结构体总大小: 64 字节
  +0x08 frame_timer | +0x0C wind_phase
  +0x10 pos.x       | +0x14 pos.y       | +0x18 pos.z
  +0x1C prev_pos.x  | +0x28 velocity.x  | +0x3C camera_pos.z

[初始 pos 的 IEEE 754 单精度浮点数内存表示]
  pos.x (+0x10)  =   12.500 | 小端内存字节: 00 00 48 41
  pos.y (+0x14)  =   -4.250 | 小端内存字节: 00 00 88 C0
  pos.z (+0x18)  =   10.000 | 小端内存字节: 00 00 20 41

[+] 已生成 5 帧内存快照 (snap0 ~ snap4)，共 64 字节/帧。
```

### 实验 2：复现 Cheat Engine 未知初始值浮点扫描算法（`coord_scanner_lab.py`）

现在编写 Python 扫描脚本，在不事先知晓任何结构体偏移的前提下，纯粹通过 Cheat Engine 的 5 轮标准扫描指令从原始二进制内存块里自动挖出 `Vec3` 坐标：

```python
#!/usr/bin/env python3
"""
Cheat Engine 未知初始值浮点数扫描器（教学复现脚本）
演示：Unknown Initial Value -> Increased -> Unchanged -> Decreased -> Unchanged
以及：利用结构体内相邻偏移 (-0x08 / -0x04) 直接还原完整的 (X, Y, Z) 三维坐标。
"""
import math
import struct


def read_floats_4byte_aligned(path: str) -> dict[int, float]:
    """按 4 字节对齐（模拟 CE 的 Fast Scan=4）将原始内存块解析为 {偏移: float值}。"""
    with open(path, "rb") as fp:
        raw = fp.read()
    result = {}
    for off in range(0, len(raw), 4):
        val = struct.unpack_from("<f", raw, off)[0]
        # 过滤掉 NaN / Inf 等非法浮点模式
        if math.isfinite(val):
            result[off] = val
    return result


def run_ce_coordinate_scan() -> None:
    s0 = read_floats_4byte_aligned("snap0_init.bin")
    s1 = read_floats_4byte_aligned("snap1_jump_up.bin")
    s2 = read_floats_4byte_aligned("snap2_stand_high.bin")
    s3 = read_floats_4byte_aligned("snap3_drop_down.bin")
    s4 = read_floats_4byte_aligned("snap4_stand_ground.bin")

    # 第 1 步：Unknown Initial Value（全部 4 字节对齐候选地址纳入池子）
    candidates = set(s0.keys())
    print(f"[Scan 1] Unknown Initial Value (Float)     -> 候选数量: {len(candidates)}")

    # 第 2 步：角色跳上高台 -> Increased Value (curr > prev)
    candidates = {o for o in candidates if s1[o] > s0[o] + 1e-5}
    print(f"[Scan 2] 跳上高台 -> Increased Value        -> 候选数量: {len(candidates)} "
          f"| 偏移: {[hex(o) for o in sorted(candidates)]}")

    # 第 3 步：站在高台不动 -> Unchanged Value (curr == prev)
    # 关键观察：frame_timer(+0x08)、wind_phase(+0x0C) 和 velocity.z(+0x30) 将在此步全部被淘汰！
    candidates = {o for o in candidates if abs(s2[o] - s1[o]) < 1e-5}
    print(f"[Scan 3] 高台静止 -> Unchanged Value        -> 候选数量: {len(candidates)} "
          f"| 偏移: {[hex(o) for o in sorted(candidates)]}")

    # 第 4 步：走回地面 -> Decreased Value (curr < prev)
    candidates = {o for o in candidates if s3[o] < s2[o] - 1e-5}
    print(f"[Scan 4] 走回地面 -> Decreased Value        -> 候选数量: {len(candidates)} "
          f"| 偏移: {[hex(o) for o in sorted(candidates)]}")

    # 第 5 步：落地保持静止 -> Unchanged Value
    candidates = {o for o in candidates if abs(s4[o] - s3[o]) < 1e-5}
    print(f"[Scan 5] 落地静止 -> Unchanged Value        -> 候选数量: {len(candidates)} "
          f"| 偏移: {[hex(o) for o in sorted(candidates)]}")

    print("\n=== 最终锁定候选垂直坐标 & 相邻内存结构体探查 (模拟 Browse Memory Region) ===")
    for z_off in sorted(candidates):
        x_val = s4.get(z_off - 8, float("nan"))
        y_val = s4.get(z_off - 4, float("nan"))
        z_val = s4[z_off]
        print(f"候选 Z 偏移 +0x{z_off:02X}: 推测完整 Vec3 = "
              f"(X@+0x{z_off-8:02X}={x_val:.2f}, Y@+0x{z_off-4:02X}={y_val:.2f}, Z@+0x{z_off:02X}={z_val:.2f})")

    # 验证两个候选地址差值（+0x3C 与 +0x18 永远相差 1.70m 眼高）
    offs = sorted(candidates)
    if len(offs) == 2:
        diff = s4[offs[1]] - s4[offs[0]]
        print(f"\n[逆向辨析] +0x{offs[1]:02X} 与 +0x{offs[0]:02X} 恒差 +{diff:.2f}m，"
              "分别对应 相机坐标(camera_pos.z) 与 真实角色脚底坐标(pos.z)！")


if __name__ == "__main__":
    run_ce_coordinate_scan()
```

实测运行输出（Python 3.12.3）：

```text
[Scan 1] Unknown Initial Value (Float)     -> 候选数量: 16
[Scan 2] 跳上高台 -> Increased Value        -> 候选数量: 5 | 偏移: ['0x8', '0xc', '0x18', '0x30', '0x3c']
[Scan 3] 高台静止 -> Unchanged Value        -> 候选数量: 2 | 偏移: ['0x18', '0x3c']
[Scan 4] 走回地面 -> Decreased Value        -> 候选数量: 2 | 偏移: ['0x18', '0x3c']
[Scan 5] 落地静止 -> Unchanged Value        -> 候选数量: 2 | 偏移: ['0x18', '0x3c']

=== 最终锁定候选垂直坐标 & 相邻内存结构体探查 (模拟 Browse Memory Region) ===
候选 Z 偏移 +0x18: 推测完整 Vec3 = (X@+0x10=12.50, Y@+0x14=-4.25, Z@+0x18=10.00)
候选 Z 偏移 +0x3C: 推测完整 Vec3 = (X@+0x34=12.50, Y@+0x38=-4.25, Z@+0x3C=11.70)

[逆向辨析] +0x3C 与 +0x18 恒差 +1.70m，分别对应 相机坐标(camera_pos.z) 与 真实角色脚底坐标(pos.z)！
```

请注意 **[Scan 2] 到 [Scan 3]** 的精彩细节：
- 在 `[Scan 2]`（跳上高台 → `Increased`）时，共有 5 个地址命中：计时器 `0x8`、风噪 `0xC`、真实高度 `0x18`、**垂直速度 `velocity.z` (`0x30`)**（因为跳跃时速度从 `0` 瞬间涨到 `+5.20`！）、以及相机高度 `0x3C`；
- 到了 `[Scan 3]`（站稳高台 → `Unchanged`），计时器与风噪继续变化被淘汰，**垂直速度因为站稳归零（`5.20 -> 0.00`）也被瞬间淘汰！** 最终干干净净地只剩下真实物理坐标 `0x18` 与相机坐标 `0x3C`！
- 顺带一提：你在 `[Scan 2]` 里亲眼看到了 `velocity.z` 与 `pos.z` 如何在同一块内存里相距仅 `0x18` 字节——这正是下一课 **GHS108（How to Find Velocity Address）** 的完美前奏！

---

## 五、防作弊与安全架构视角：服务端如何防御坐标篡改与瞬移

在本地单机调试中，定位 `Vec3` 坐标并配合上一课的 `.CT` 热键，你可以轻松搭建“单机检查点坐标记录器”或地图碰撞测试工具。但在**在线多人游戏**中，坐标数据直接关乎竞技公平与反作弊核心边界——一旦服务端盲目信任客户端发来的 `(X, Y, Z)` 坐标包，修改客户端内存就会直接演变为瞬移（Teleport）、穿墙（Noclip）、飞天（Fly Hack）与加速（Speed Hack）。

现代安全网游架构通过以下三层防线彻底终结客户端坐标篡改：

1. **输入驱动的服务端权威移动（Server-Authoritative Movement）**
   - 客户端根本**不向服务端发送绝对坐标**，只发送紧凑的玩家操作输入包（`InputCmd`: 按键掩码 `WASD/Jump`、视角 `Yaw/Pitch`、帧时间 `deltaTime`、序号 `seq`）；
   - 为了消除网络延迟带来的操作滞后感，客户端在本地先行跑一遍物理步进（**客户端预测 Client-Side Prediction**）；
   - 与此同时，服务端利用同一套物理参数与服务器侧地图碰撞网格独立演算权威坐标，并将结果回传客户端。如果发现本地坐标与服务端权威值偏差超限（例如本地被外部工具强行改大了 `pos.z`），服务端直接强制下发权威位置将角色拉回（即玩家常说的**“橡皮筋回拉 / Rubber-banding”**）。
2. **服务端启发式位移与运动学合法性审计（Movement Sanity Validation）**
   - 对于部分为了降低服务器 CPU 压力而允许客户端上报关键帧坐标的弱权威架构，服务端必须在每次收到新坐标 $\mathbf{p}_{t}$ 时执行严格的运动学边界校验：
     - **水平位移上限校验**：$\sqrt{(x_t - x_{t-1})^2 + (y_t - y_{t-1})^2} \le v_{\text{horiz\_max}} \cdot \Delta t + \varepsilon$（其中 $\varepsilon$ 为容忍网络抖动的微小宽限值），拦截加速与瞬间传送；
     - **垂直上升与滞空时间校验**：$\Delta z \le v_{\text{jump\_max}} \cdot \Delta t + \varepsilon$，且持续离地时间（Air-time）不得超过自由落体物理上限，彻底封杀冻结 `pos.z` 实现的“滞空飞天”。
3. **服务端几何碰撞与穿墙校验（Raycast / Swept Capsule Collision Audit）**
   - 仅靠速率上限还不足以阻挡小步幅穿墙（Noclip）：服务端还需在服务器侧权威地图碰撞网格上，沿上一帧合法位置 $\mathbf{p}_{t-1}$ 到新坐标 $\mathbf{p}_{t}$ 发射碰撞射线或执行角色胶囊体扫掠检测（Swept Capsule）；
   - 一旦位移路径穿透不可通行的墙体、楼板或空气墙，即使单帧位移长度完全符合最大速度限制，服务端也会直接判定为非法穿墙，拒绝本次位移并强制回滚到上一合法坐标。

下面是一段简洁可复现的服务端位移校验原型（Python 3.12 实测验证）：

```python
import math


def validate_movement(prev_pos: tuple[float, float, float],
                      new_pos: tuple[float, float, float],
                      dt: float,
                      max_horiz_speed: float = 7.5,
                      max_jump_speed: float = 9.0,
                      epsilon: float = 0.35) -> tuple[bool, str]:
    """服务端基础位移合法性审计：拦截水平加速/瞬移与垂直飞天篡改。"""
    dx = new_pos[0] - prev_pos[0]
    dy = new_pos[1] - prev_pos[1]
    dz = new_pos[2] - prev_pos[2]

    horiz_dist = math.hypot(dx, dy)
    max_horiz = max_horiz_speed * dt + epsilon
    max_vert_up = max_jump_speed * dt + epsilon

    if horiz_dist > max_horiz:
        return False, f"疑似水平加速/瞬移: dist={horiz_dist:.2f}m > 允许上限 {max_horiz:.2f}m"
    if dz > max_vert_up:
        return False, f"疑似垂直飞天/穿顶: dz=+{dz:.2f}m > 允许上限 {max_vert_up:.2f}m"
    return True, f"合法移动: horiz={horiz_dist:.2f}m, dz={dz:+.2f}m"


# 实测 3 组典型上报数据（帧间隔 dt = 0.1 秒）
print(validate_movement((10.0, 5.0, 2.0), (10.6, 5.4, 2.5), dt=0.1))  # 正常跑跳
print(validate_movement((10.0, 5.0, 2.0), (25.0, 5.0, 2.0), dt=0.1))  # 水平瞬移篡改
print(validate_movement((10.0, 5.0, 2.0), (10.2, 5.1, 8.0), dt=0.1))  # 垂直拉高飞天
```

实测运行输出：

```text
(True, '合法移动: horiz=0.72m, dz=+0.50m')
(False, '疑似水平加速/瞬移: dist=15.00m > 允许上限 1.10m')
(False, '疑似垂直飞天/穿顶: dz=+6.00m > 允许上限 1.25m')
```

---

## 课后动手小练习

### 练习 1：手工解码 `Vec3` 相邻内存与判断引擎坐标系约定
你在某款 3D 单机游戏里通过反复“跳起 → 落地”锁定了角色垂直高度坐标地址 **`0x140020108`**。随后你按下 `Ctrl + B` 打开 Memory Viewer，看到从 `0x140020100` 开始的 12 个连续小端字节如下：

```text
0x140020100:  00 00 80 C1  00 00 C4 41  00 00 70 40
```

请完成以下分析：
1. 分别将 `0x140020100`、`0x140020104`、`0x140020108` 这三个 4 字节小端十六进制数转换为对应的 IEEE 754 `float` 十进制数值（可手算或用 Python `struct.unpack` 验证）；
2. 已知角色向地面正东/正北走动时改变的是前两个地址，而跳跃时改变的是第三个地址 `0x140020108`。请问该引擎采用的是 **Z-Up** 还是 **Y-Up** 坐标系约定？

<details><summary>点击查看参考答案与解析</summary>

1. **IEEE 754 小端浮点解码**（先按小端逆序还原 32 位十六进制表示）：
   - `0x140020100`：`00 00 80 C1` → `0xC1800000`
     - 符号位 `S = 1`（负数）；指数 `E = 0x83 = 131`（真实指数 `131 - 127 = 4`）；尾数 `1.0` → $-1.0 \times 2^4 =$ **`-16.0f`**；
   - `0x140020104`：`00 00 C4 41` → `0x41C40000`
     - 符号位 `S = 0`（正数）；指数 `E = 0x83 = 131`（真实指数 `4`）；尾数 `1.53125`（$1 + \frac{1}{2} + \frac{1}{32}$）→ $1.53125 \times 16 =$ **`24.5f`**；
   - `0x140020108`：`00 00 70 40` → `0x40700000`
     - 符号位 `S = 0`（正数）；指数 `E = 0x80 = 128`（真实指数 `1`）；尾数 `1.875`（$1 + \frac{1}{2} + \frac{1}{4} + \frac{1}{8}$）→ $1.875 \times 2 =$ **`3.75f`**。
   - 快速 Python 验证命令：
     ```python
     import struct
     raw = bytes.fromhex("000080C1 0000C441 00007040")
     print(struct.unpack("<3f", raw))  # 输出: (-16.0, 24.5, 3.75)
     ```
2. **坐标系约定判定**：三个连续分量按 `(X, Y, Z)` 排列时，垂直高度位于第三个分量（`+0x08` 即 `Z`），因此该引擎采用的是 **Z-Up 坐标系**（典型如 Unreal Engine 或 Source Engine）。

</details>

### 练习 2：诊断一次“归零失败”的坐标扫描
某同学在一款大型开放世界 3D 游戏中寻找坐标，他的操作流程是：
1. 选择 `Value Type = Float`，执行 `Unknown Initial Value`；
2. 站在平坦草地上按住 `W` 键往前跑了 5 秒，搜索 `Increased Value`；
3. 继续按住 `W` 键再往前跑 5 秒，再次搜索 `Increased Value`；
4. 接着原地站着不动，搜索 `Unchanged Value` —— 结果候选列表竟然变成了 **`0 results`**！

请指出导致这次扫描彻底归零的 **三种最常见原因**，并给出最稳妥的排查修正方案。

<details><summary>点击查看参考答案与解析</summary>

导致扫描归零的三大典型原因与对应解法：
1. **原因一：朝世界坐标负轴方向移动却盲目搜 `Increased Value`**
   - 按 `W` 前进只是沿“相机面朝方向”前进，若此时面朝西南方向（`-X` 且 `-Y`），则水平坐标两轴都在**减小**，搜 `Increased Value` 会瞬间把真正的 `X` 和 `Y` 全部筛掉！
   - **修正**：优先利用**跳跃 / 爬楼梯 / 上坡**去定位方向绝对确定的垂直高度轴；若只能平地行走，应先只用 **`Changed Value`**（移动时）搭配 **`Unchanged Value`**（静止时），绝不瞎猜增减方向！
2. **原因二：开放世界引擎使用 8 字节 `Double` 而非 4 字节 `Float`**
   - 像 UE5 Large World Coordinates、Minecraft、部分大型开放世界或模拟飞行游戏，为防止远离原点时精度丢失，使用 64 位 `Double` 存储世界坐标。若固定用 `Float` 搜索，高 32 位和低 32 位被拆开误读，极易在增减判断中丢失目标。
   - **修正**：在 `Float` 无果时，立刻将 `Value Type` 切换为 **`Double`** 重新扫描。
3. **原因三：角色待机呼吸微动或浮点抖动触发 `Unchanged Value` 误杀**
   - 某些物理引擎即使角色站立不动，位置浮点数末位也可能在 `10.000001` 与 `9.999999` 之间轻微抖动（或角色处于轻微斜坡缓慢滑移）。
   - **修正**：务必确保角色站在完全水平的硬质地面上静止不动；若仍怀疑微小抖动，可用 **`Value between`** 或减少过度激进的连续 `Unchanged` 过滤，改用“明显移动 → `Changed`”配合观察剩余候选集。

</details>

### 练习 3：完善服务端反作弊校验——如何拦截“缓速滞空飞天（Slow Fly Hack）”？
回顾第五节的 `validate_movement()` 函数：如果攻击者在本地把 `pos.z` 冻结在半空（或者以很慢的速度每秒只上升 `0.5m`），使得单帧 $\Delta z = 0.05\text{m}$ 远小于最大跳跃上升阈值 `max_vert_up = 1.25m`，我们的单帧位移速率校验就会放行！
请思考并说明：**作为游戏安全工程师，你应该在服务端追加哪两项状态校验，才能彻底封堵这种“慢速飞天 / 空中悬停冻结”？**

<details><summary>点击查看参考答案与解析</summary>

仅看相邻两帧的瞬时位移量（一阶导数）无法识别“缓慢持续悬停”，必须在服务端引入**跨帧时间窗口与地图几何状态校验**：

1. **服务端着地检测 + 最大合法滞空时长（Server-Side Ground Check & Max Air-Time）**：
   - 服务端不能信任客户端发来的 `isGrounded` 布尔值，而应自行在服务端碰撞网格上从角色脚底向下发射一根极短的射线（如向下 `0.2m`）判定角色是否真实踩在合法地面/梯子/水域上；
   - 一旦角色离开地面，服务端开启连续滞空计时器 `air_time += dt`。在常规重力加速度 $g$ 与最大起跳初速度 $v_0$ 下，一次跳跃的物理最大滞空时长严格有界（如正常跳跃不超过 `1.5s`，若无滑翔伞/技能增益，连续滞空超过阈值且未做自由落体加速下落，即判定为非法滞空）。
2. **垂直重力加速度（二阶导数）一致性校验**：
   - 当角色处于无支撑空中状态且未触发飞行技能时，服务端连续采样三帧高度 $z_{t-2}, z_{t-1}, z_t$，检验其垂直速度变化是否满足重力加速度规律（$v_{z,t} \approx v_{z,t-1} - g \cdot \Delta t$）。
   - 冻结 `pos.z` 会表现出“空中无支撑却 $v_z \equiv 0$”，慢速上升则会表现出“无推力却持续 $v_z > 0$ 且无向下加速度”，在重力一致性校验下会立刻原形毕露，服务端随即触发强制下坠校正或安全告警。

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[在 Cheat Engine 中构建热键与修改表：持久化调试工作流](./07-how-to-create-hotkeys-and-cheat-tables-in-cheat-engine-gh1.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[在 Cheat Engine 中定位角色速度向量地址](./09-how-to-find-velocity-address-in-cheat-engine-ghs108.md)

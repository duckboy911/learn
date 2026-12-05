# 深入理解内存偏移、实体地址与多级指针链（How To Find Offsets, Entity Addresses & Pointers）

> 📍 **当前位置**：[首页](../../../README.md) › [🧭 通关向导](../../../LEARNING-PATH.md) › [阶段 5](../../README.md) › [方向目录](../README.md) › [5.6.3 引擎与网络封包逆向（GH RE）](./README.md) › 第 6 / 10 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [阶段 5：细分方向进阶（6 大方向全深度展开）](../../README.md) |
> | **所属课程** | [5.6.2 Guided Hacking — Reverse Engineering 核心专题（已去重）](./README.md)（第 6 / 10 课） |
> | **原视频 / 课程直达** | [YouTube: How To Find Offsets, Entity Addresses & Pointers](https://www.youtube.com/watch?v=YaFlh2pIKAg&list=PLGEEAO6lKluw&index=6) ｜ [Guided Hacking 配套文字教程](https://guidedhacking.com/threads/how-to-hack-any-game-cheat-engine.7194/) |
> | **时长 / 章节范围** | 22:46（全面覆盖模块基址、结构体偏移、本地玩家、实体数组与指针扫描核心原理） |
> | **前置知识** | C/C++ 结构体与多级指针、虚拟内存分段（`.data` / `.bss` / 堆 / 栈）、x86-64 基础寻址模式、Cheat Engine 或 GDB 基础调试能力 |
> | **资料溯源与严谨度标注** | 基于本集原视频元数据（Guided Hacking 出品）与对应核心逆向技术原理编写，原样本逐帧细节与偏移请对照原视频；文中的本地自研单机教学靶标 `entity_lab`、两次 PIE/ASLR 运行地址对比、GDB 硬件观察点反汇编与 Python 3 简易指针扫描器均在本地 Linux x86-64（GCC 13.3 + Python 3.12 + GDB）下实测复现，严格用于单机内存机制研究与反作弊防御分析 |

## 本节学习目标

学完本课后，你将能够：

1. 清晰分辨 **模块基址（Module Base Address）**、**静态偏移（Static RVA）**、**结构体成员偏移（Member Offset）** 与 **动态堆地址（Dynamic Address）** 的本质差异，理解为什么重启程序后堆地址会彻底改变，而多级指针链却依然稳定有效。
2. 掌握从单一已知动态数值（例如生命值 `health`）出发，结合调试器硬件访问/写入断点（对应 Cheat Engine 的 *"Find what accesses/writes to this address"*）反向定位 **本地玩家（Local Player）** 对象基址与字段偏移的标准流程。
3. 理解游戏引擎中 **实体列表（Entity List）** 的常见底层内存布局（指针数组、连续结构体数组与链表），能够从汇编 SIB 寻址指令中准确提取数组基址偏移与元素步长（Stride）。
4. 彻底吃透 Cheat Engine **指针扫描（Pointer Scan）** 的底层算法逻辑（反向广度优先搜索 + 跨重启快照交集过滤），并亲手用 Python 3 实现一个极简 Pointer Scanner 复现去伪存真的筛选过程。
5. 从游戏安全架构与蓝队反作弊视角，理解**服务端权威架构（Server-Authoritative Architecture）**、服务端视野裁剪、指针混淆加密与内核句柄保护的防御原理。

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **Module Base Address** | 模块加载基址 | 可执行文件（如 `game.exe`）或 DLL 被操作系统加载到进程虚拟内存空间中的起始地址，开启 ASLR/PIE 后每次启动都会随机化 |
| **Static Address (Green Address)** | 静态地址（绿址） | 位于可执行映像 `.data`/`.bss` 段的全局符号地址，表达为 `ModuleBase + StaticRVA`，在 Cheat Engine 中显示为绿色 |
| **RVA (Relative Virtual Address)** | 相对虚拟地址 | 某全局变量或函数相对于所属模块加载基址的固定偏移量，只要程序未重新编译更新，RVA 始终恒定不变 |
| **Struct / Member Offset** | 结构体成员偏移 | 对象内部某一字段距离该对象起始地址的字节距离（如 `health` 位于 `Entity + 0x20`），由编译器在编译期固定下来 |
| **DMA (Dynamic Memory Allocation)** | 动态内存分配 | 程序运行时通过 `malloc`/`new` 在堆（Heap）上按需分配对象内存的机制，导致重启游戏或切换地图后对象地址发生变化 |
| **Multi-Level Pointer Chain** | 多级指针链 | 从静态根地址出发、经过逐层解引用并累加偏移最终定位动态字段的寻址路径，记作 `[[Module+RVA]+Off1]+Off2` |
| **Local Player** | 本地玩家实体 | 游戏中代表当前玩家自身角色的对象实例，通常由全局指针或场景管理器直接持有，内部包含生命、弹药、坐标与视角等字段 |
| **Entity List** | 实体列表 / 实体数组 | 游戏引擎集中管理场景内所有角色、NPC、载具或投射物对象的数据结构，常见实现为指针数组或连续结构体数组 |
| **Stride** | 数组步长 | 连续遍历实体列表时相邻两个元素起始地址之间的字节间隔（指针数组通常为 4 或 8 字节，结构体数组等于 `sizeof(Entity)`） |
| **Hardware Watchpoint** | 硬件内存观察点 | 依托 CPU 调试寄存器（x86 的 `DR0`–`DR3`）监视特定内存读写事件，是 *"Find what writes to this address"* 的底层硬件基础 |
| **Pointer Scan / Pointermap** | 指针扫描 / 指针快照 | 自动化反向枚举所有可从静态地址通往目标动态地址的指针链，并通过多次重启的快照交集剔除偶然伪链的技术 |
| **Server-Authoritative Architecture** | 服务端权威架构 | 联机游戏将核心状态判定（血量、伤害、位置、视野）完全置于服务器计算、客户端仅做渲染预测的根本反作弊设计 |

---

## 一、为什么“搜到的内存地址重启就失效”？动态内存与静态指针链原理

初次接触内存调试工具（例如 Cheat Engine 或 GDB）的学习者几乎都会遇到同一个困惑：明明刚刚通过“精确数值 → 数值减少 → 再次扫描”找到了角色的生命值地址（例如 `0x5F09C2635300`），可一旦关闭并重新启动程序，再去读取 `0x5F09C2635300`，要么是一堆乱码，要么直接触发非法内存访问崩溃。

造成地址漂移的底层原因来自操作系统与运行时的**双重动态机制**：

1. **ASLR / PIE 随机化（Address Space Layout Randomization）**：现代 Windows 与 Linux 内核每次启动进程时，都会为可执行模块（`game.exe`）、动态库（DLL / `.so`）以及堆、栈随机挑选新的虚拟基址，防止攻击者预测固定地址。
2. **动态堆分配（Dynamic Memory Allocation）**：游戏场景中的玩家、怪物、道具都是在进入关卡后通过 `new` / `malloc` / 自定义内存池动态创建在堆上的。哪怕关闭 ASLR，只要加载顺序、网络数据包到达时序或切换地图造成对象释放与重分配，同一个玩家对象在堆上的具体地址依然会漂移。

既然绝对虚拟地址每次都在变，程序自身的代码又是如何准确找到玩家血量的呢？答案就是：**虽然绝对地址在变，但“相对结构关系”在编译完成后就凝固不变了！**

- 全局根指针（例如 `GameWorld *g_world`）存放在可执行映像的 `.data` 或 `.bss` 段中，它距离 `ModuleBase` 的偏移（**Static RVA**）是编译期锁死的；
- 结构体内部的成员布局（例如 `GameWorld->local_player` 在 `+0x08`、`Entity->health` 在 `+0x20`）同样是编译期锁死的。

因此，只要从**进程当前运行时查询到的 `ModuleBase`** 出发，顺着固定的偏移链逐级解引用（Dereference），无论系统把模块和堆搬到内存的哪个角落，最终都能 100% 精准命中目标字段：

```mermaid
flowchart LR
    M["ModuleBase + 0x4018 (静态绿址 g_world)"] -->|"第 1 次解引用"| W["GameWorld 对象 (堆地址)"]
    W -->|"加偏移 +0x08 并解引用"| LP["LocalPlayer 实体 (堆地址)"]
    LP -->|"加最终偏移 +0x20 (不解引用)"| HP["LocalPlayer.health (int32)"]
    W -->|"加偏移 +0x10 + i*8 并解引用"| ENT["Entity[i] 实体 (堆地址)"]
    ENT -->|"加最终偏移 +0x14 (不解引用)"| POS["Entity[i].pos.x (float)"]
```

把这条路径写成标准的多级指针链表达式，就是：
- 本地玩家生命值地址：`*(*(ModuleBase + 0x4018) + 0x08) + 0x20`
- 第 `i` 个实体的 X 坐标地址：`*(*(ModuleBase + 0x4018) + 0x10 + i * 8) + 0x14`

---

## 二、亲手搭建本地单机教学靶标：实测 ASLR 下的“变与不变”

为了在安全、合法、完全可控的环境中亲眼观察模块基址、结构体偏移、本地玩家指针与实体列表的内存排布，下面我们编写一个极简的单机控制台模拟靶标 `entity_lab.c`，并开启 `-fPIE -pie` 让操作系统在每次运行时真实触发地址随机化。

### 1. 编写并编译 `entity_lab.c`

```c
// entity_lab.c — 本地单机实体与多级指针链教学靶标
#include <stdio.h>
#include <stdlib.h>
#include <stdint.h>
#include <string.h>

/* 实体结构体（模拟游戏中的玩家与 NPC 对象） */
typedef struct {
    uint32_t id;          /* 偏移 +0x00 (4 字节) */
    char     name[16];    /* 偏移 +0x04 (16 字节) */
    float    pos[3];      /* 偏移 +0x14 (12 字节: x, y, z) */
    int32_t  health;      /* 偏移 +0x20 (4 字节) */
    int32_t  ammo;        /* 偏移 +0x24 (4 字节) */
    uint8_t  is_alive;    /* 偏移 +0x28 (1 字节 + 3 字节尾部对齐填充) */
} Entity;

/* 游戏世界管理器（集中持有本地玩家指针与实体指针数组） */
typedef struct {
    uint32_t tick;            /* 偏移 +0x00 */
    uint32_t entity_count;    /* 偏移 +0x04 */
    Entity  *local_player;    /* 偏移 +0x08 (64 位指针占 8 字节) */
    Entity  *entity_list[4];  /* 偏移 +0x10 (指针数组，每项步长 stride = 8 字节) */
} GameWorld;

/* 静态全局根指针：位于映像 .bss 段，相对模块基址偏移固定 */
GameWorld *g_world = NULL;

__attribute__((noinline))
void apply_damage(Entity *target, int32_t dmg) {
    if (!target || !target->is_alive) return;
    target->health -= dmg;
    if (target->health <= 0) {
        target->health = 0;
        target->is_alive = 0;
    }
}

__attribute__((noinline))
void tick_entities(GameWorld *w) {
    for (uint32_t i = 0; i < w->entity_count; i++) {
        Entity *e = w->entity_list[i];
        if (e && e->is_alive) {
            e->pos[0] += 1.5f;   // 模拟每帧移动更新实体 X 坐标
        }
    }
    w->tick++;
}

static Entity *spawn_entity(uint32_t id, const char *name, int32_t hp, int32_t ammo) {
    Entity *e = (Entity *)calloc(1, sizeof(Entity));
    e->id = id;
    strncpy(e->name, name, sizeof(e->name) - 1);
    e->pos[0] = (float)(id * 10);
    e->pos[1] = 0.0f;
    e->pos[2] = 5.0f;
    e->health = hp;
    e->ammo = ammo;
    e->is_alive = 1;
    return e;
}

int main(void) {
    g_world = (GameWorld *)calloc(1, sizeof(GameWorld));
    g_world->entity_count = 3;
    g_world->entity_list[0] = spawn_entity(0, "LocalPlayer", 100, 30);
    g_world->entity_list[1] = spawn_entity(1, "Bot_Alpha",    80, 20);
    g_world->entity_list[2] = spawn_entity(2, "Bot_Bravo",    60, 15);
    g_world->local_player   = g_world->entity_list[0];

    printf("[Init] &g_world (static) = %p\n", (void *)&g_world);
    printf("[Init]  g_world (heap)   = %p\n", (void *)g_world);
    printf("[Init]  local_player     = %p (HP=%d @ %p)\n",
           (void *)g_world->local_player,
           g_world->local_player->health,
           (void *)&g_world->local_player->health);

    apply_damage(g_world->local_player, 25);
    tick_entities(g_world);

    printf("[After] local_player HP  = %d, pos.x = %.1f\n",
           g_world->local_player->health,
           g_world->local_player->pos[0]);

    for (uint32_t i = 0; i < g_world->entity_count; i++) {
        free(g_world->entity_list[i]);
    }
    free(g_world);
    return 0;
}
```

编译为开启 PIE 的可执行文件，连续运行两次，并查询全局符号 `g_world` 的静态 RVA：

```bash
gcc -O1 -g -fPIE -pie entity_lab.c -o entity_lab
./entity_lab
./entity_lab
readelf -s entity_lab | grep g_world
```

实测输出如下：

```text
=== Run 1 ===
[Init] &g_world (static) = 0x5f09859d3018
[Init]  g_world (heap)   = 0x5f09c26352a0
[Init]  local_player     = 0x5f09c26352e0 (HP=100 @ 0x5f09c2635300)
[After] local_player HP  = 75, pos.x = 1.5

=== Run 2 ===
[Init] &g_world (static) = 0x5f1751859018
[Init]  g_world (heap)   = 0x5f1755a272a0
[Init]  local_player     = 0x5f1755a272e0 (HP=100 @ 0x5f1755a27300)
[After] local_player HP  = 75, pos.x = 1.5

=== Symbol offset of g_world (static RVA) ===
    38: 0000000000004018     8 OBJECT  GLOBAL DEFAULT   26 g_world
```

把两次运行结果并排对比，就能极其直观地看到内存世界里的**变与不变**：

| 观测对象 | Run 1 虚拟地址 | Run 2 虚拟地址 | 是否每次变化 | 对应的不变关系（偏移量） |
| :--- | :--- | :--- | :---: | :--- |
| 模块基址 `ModuleBase` | `0x5F09859CF000` | `0x5F1751855000` | 是（ASLR 随机） | 运行时通过进程模块枚举获取 |
| 静态根指针 `&g_world` | `0x5F09859D3018` | `0x5F1751859018` | 是（随模块平移） | 恒等于 `ModuleBase + 0x4018` |
| 堆对象 `g_world` | `0x5F09C26352A0` | `0x5F1755A272A0` | 是（堆随机） | 存放在 `*(ModuleBase + 0x4018)` 中 |
| 堆对象 `local_player` | `0x5F09C26352E0` | `0x5F1755A272E0` | 是（堆随机） | 存放在 `*(g_world + 0x08)` 中 |
| `local_player->health` | `0x5F09C2635300` | `0x5F1755A27300` | 是（随对象平移） | 恒等于 `local_player + 0x20` |

### 2. ASCII 结构体内存布局全景图

借助 ASCII 内存盒图，对照上表观察 `GameWorld` 与 `Entity` 在堆上的真实字节排布：

```text
GameWorld (例如 0x5555555592a0)               Entity: LocalPlayer (例如 0x5555555592e0)
+-------+-----------------------------+       +-------+-------------------------------+
| +0x00 | tick         (uint32, 4B)   |       | +0x00 | id            (uint32, 4B)    |
| +0x04 | entity_count (uint32, 4B)   |       | +0x04 | name[16]      (char[16], 16B) |
| +0x08 | local_player (Entity*, 8B)  |──────►| +0x14 | pos[0..2]     (float[3], 12B) |
| +0x10 | entity_list[0] (Entity*,8B) |──┐    | +0x20 | health        (int32, 4B)     |
| +0x18 | entity_list[1] (Entity*,8B) |──┼──► | +0x24 | ammo          (int32, 4B)     |
| +0x20 | entity_list[2] (Entity*,8B) |  │    | +0x28 | is_alive (1B) + pad (3B)      |
| +0x28 | entity_list[3] (Entity*,8B) |  │    +-------+-------------------------------+
+-------+-----------------------------+  │
                                         └──► 同指向 LocalPlayer (0x5555555592e0)
                                              Entity[1] = Bot_Alpha (0x555555559320)
```

---

## 三、逆向定位实战：从已知数值反推 Local Player 与 Entity List

在实际逆向无源码程序时，我们手里并没有上面的结构体定义。Guided Hacking 原视频展示的核心套路是**自底向上（Bottom-Up）逆向追溯法**：

### 1. 定位 Local Player：硬件写入断点（*"Find what writes to this address"*）

步骤拆解如下：
1. **搜索动态字段地址**：在 Cheat Engine 中按 `4 Bytes`（`int32`）扫描初始生命值 `100`，受到一次伤害变为 `75` 后执行 *Next Scan*，很快就能锁定唯一的动态地址（本例中 GDB 会话里是 `0x555555559300`）。
2. **挂硬件写入断点**：在 Cheat Engine 中右键该地址选择 **"Find what writes to this address"**（底层即在 CPU 调试寄存器 `DR0` 设置 4 字节写入观察点）；在 Linux GDB 中等价命令是 `watch -l *(int*)0x555555559300`。
3. **触发事件并读取汇编指令**：让角色再次扣血，调试器瞬间命中并给出写入该内存的机器码！

下面在 GDB 中实测整个链路（同时演示手工按多级指针链解析 `LocalPlayer` 与 `Entity[1]`）：

```bash
gdb -batch \
  -ex "set disassembly-flavor intel" \
  -ex "b apply_damage" \
  -ex "run" \
  -ex 'set $mod_base = (unsigned long)&g_world - 0x4018' \
  -ex 'printf "Module Base (PIE)    = 0x%lx\n", $mod_base' \
  -ex 'set $world = *(unsigned long*)($mod_base + 0x4018)' \
  -ex 'set $lp    = *(unsigned long*)($world + 0x08)' \
  -ex 'printf "Chain -> LocalPlayer = 0x%lx, HP = %d\n", $lp, *(int*)($lp + 0x20)' \
  -ex 'set $bot1  = *(unsigned long*)($world + 0x10 + 1*8)' \
  -ex 'printf "Chain -> Entity[1]   = 0x%lx, Name = %s, HP = %d\n", $bot1, (char*)($bot1 + 0x04), *(int*)($bot1 + 0x20)' \
  -ex 'watch -l *(int*)($lp + 0x20)' \
  -ex "continue" \
  -ex "disassemble apply_damage" \
  ./entity_lab
```

真实调试输出节选如下：

```text
Module Base (PIE)    = 0x555555554000
Chain -> LocalPlayer = 0x5555555592e0, HP = 100
Chain -> Entity[1]   = 0x555555559320, Name = Bot_Alpha, HP = 80
Hardware watchpoint 2: -location *(int*)($lp + 0x20)

Old value = 100
New value = 75
0x0000555555555237 in apply_damage (target=0x5555555592e0, dmg=dmg@entry=25) at entity_lab.c:28
Dump of assembler code for function apply_damage:
   0x0000555555555225 <+9>:  cmp    BYTE PTR [rdi+0x28],0x0  ; 顺带发现 +0x28 是存活标志 is_alive!
   0x0000555555555229 <+13>: je     0x555555555243
   0x000055555555522b <+15>: mov    eax,DWORD PTR [rdi+0x20] ; 读取 target->health
   0x000055555555522e <+18>: sub    eax,esi                  ; eax = health - dmg
   0x0000555555555230 <+20>: test   eax,eax
   0x0000555555555232 <+22>: jle    0x555555555238
   0x0000555555555234 <+24>: mov    DWORD PTR [rdi+0x20],eax ; ★真正触发观察点的写入指令!
=> 0x0000555555555237 <+27>: ret                             ; 硬件观察点为 Trap 异常，RIP 停在下一条指令
```

从这短短 8 行汇编中，逆向分析者瞬间收获了**三项关键结构情报**：
- 寄存器 `RDI`（在 32 位游戏里常见 `ECX`/`ESI`/`EAX`）保存的值 `0x5555555592E0` 就是 **Local Player 对象基址**！
- 方括号里的 `+0x20` 就是 **`health` 成员偏移**！
- 甚至顺手白捡了前面一句 `cmp BYTE PTR [rdi+0x28], 0x0`——直接暴露了 **`is_alive` 布尔标志位于 `+0x28`**！

### 2. 定位 Entity List：识别 SIB 寻址与三大引擎布局

找到 `LocalPlayer` 之后，如何进一步找到场景中所有其他实体（`Bot_Alpha`、`Bot_Bravo` 等）？看一眼 `objdump -d -M intel --disassemble=tick_entities entity_lab` 的真实反汇编输出：

```nasm
0000000000001244 <tick_entities>:
    1248: cmp    DWORD PTR [rdi+0x4],0x0       ; rdi = GameWorld*, +0x04 = entity_count
    124c: je     1286 <tick_entities+0x42>
    124e: mov    eax,0x0                       ; eax = 循环下标 i = 0
    ...
    1265: mov    edx,eax
    1267: mov    rdx,QWORD PTR [rdi+rdx*8+0x10] ; ★经典 SIB 寻址：entity_list[i]!
    126c: test   rdx,rdx                       ; 空指针检查 (e != NULL)
    126f: je     125d
    1271: cmp    BYTE PTR [rdx+0x28],0x0       ; 检查 e->is_alive
    1275: je     125d
    1277: movaps xmm0,xmm1                     ; xmm1 = 1.5f
    127a: addss  xmm0,DWORD PTR [rdx+0x14]     ; 取出 e->pos[0] (偏移 +0x14) 并加 1.5f
    127f: movss  DWORD PTR [rdx+0x14],xmm0     ; 写回 e->pos[0]
```

盯紧偏移 `1267` 那条标志性的 **SIB（Scale-Index-Base）** 内存访问指令：

```nasm
mov rdx, QWORD PTR [rdi + rdx*8 + 0x10]
```

它几乎把整个实体列表的数据结构直接“交代”了出来：`rdi` 是 `GameWorld*`，`+0x10` 是 `entity_list` 数组起始偏移，`rdx` 是循环下标 `i`，乘数 `*8` 就是 **步长（Stride = 8 字节）**。

在现实世界的各类游戏引擎中，实体列表主要有以下三种典型内存组织形式：

| 实体列表类型 | C/C++ 定义原型 | 汇编寻址特征 | 典型步长（Stride） |
| :--- | :--- | :--- | :--- |
| **指针数组（Pointer Array）** | `Entity *list[MAX];` | `mov rax, [base + idx*8 + off]`（32 位为 `*4`） | 4 字节（x86）/ 8 字节（x64） |
| **连续结构体数组（Contiguous Array）** | `Entity list[MAX];` 或 `EntSlot list[MAX];` | `imul reg, idx, stride; lea rax, [base + reg + off]` | `sizeof(Entity)` 或封装槽位大小（如 `0x10`、`0x38`） |
| **链表 / 动态容器（Linked List / Vector）** | `struct Node { Entity *e; Node *next; };` | 循环内不断执行 `mov rbx, [rbx + next_off]` | 非固定步长，需沿 `next` 指针遍历 |

> [!TIP]
> **逆向视角衔接**：在 Cheat Engine 中有一个极具威力的联动技巧——当你对 `LocalPlayer->pos.x` 挂 *"Find what writes to this address"* 命中共用移动函数（例如上面的 `tick_entities` 中的 `movss [rdx+0x14], xmm0`）后，右键该条指令选择 **"Find out what addresses this instruction accesses"**。因为全图所有存活实体每帧都会经过这同一条汇编指令，工具会瞬间列出一排实体地址（`LocalPlayer`、`Bot_Alpha`、`Bot_Bravo`……）；接着直接搜这些实体地址本身，就能迅速定位存放它们的 `EntityList` 数组首地址！

---

## 四、Pointer Scan（指针扫描）的底层原理与 Python 实测实现

现在我们已经拿到了动态的 `LocalPlayer` 基址（如 `0x5555555592E0`），怎么顺藤摸瓜一路回溯到最顶端的静态绿址 `entity_lab + 0x4018` 呢？通常有两条路：

1. **手工逐级回溯（Manual Pointer Tracing）**：
   - 在内存里按 8 字节（或 4 字节）搜索 `0x5555555592E0`，或对 `0x5555555592E0` 挂读断点，找到读取它的上一级指令 `mov rcx, [rax + 0x08]`；
   - 发现上一级对象是 `rax`（`GameWorld`），偏移 `+0x08`；
   - 再对 `GameWorld` 地址执行同样操作，直到看到某条指令直接从静态全局地址加载它（如 `mov rax, QWORD PTR [rip + ...]` 或 Cheat Engine 中高亮绿色的 `game.exe + 0x4018`），链路宣告闭合！
2. **自动化指针扫描（Cheat Engine Pointer Scan）**：
   当指针层级达到 4~6 层时，手工回溯耗时费力，这时就需要用到原视频重点介绍的 **Pointer Scanner**。

许多学习者只知道在 Cheat Engine 里点 *"Pointer scan for this address"*，却不知道它背后其实是一个非常优美的**图搜索 + 集合求交算法**：

1. **反向广度优先搜索（Reverse BFS）**：先扫描整个进程的可读内存页，提取出所有形如“合法指针”的数值；从目标地址 `target_addr` 倒推，凡是某个地址 `holder` 里存的值 `ptr` 满足 `0 <= target_addr - ptr <= max_offset`（例如 `0x400` 或 `0x1000`），就记录一条边 `(holder, offset = target_addr - ptr)`。如果 `holder` 落在某模块的静态段内，则记录为一条候选链 `(Module+RVA, off_1, ..., off_k)`；否则继续把 `holder` 压入队列向上追溯直到达到最大深度 `max_depth`。
2. **跨重启交集过滤（Pointermap Rescan）**：单次扫描往往会撞出成千上万条“碰巧指向附近”的临时堆/UI 缓存伪指针链。因此需要**重启程序 2~3 次**，在每次重启后重新定位目标新地址并执行 *Rescan memory*——真正的结构指针链在每次重启后依然能精确解引用到新地址，而偶然巧合的伪链在第一次重启后就会被瞬间淘汰！

下面用不到 75 行纯净的 Python 3 代码，亲手实现这个简化版 Pointer Scanner 并在本地运行验证：

```python
#!/usr/bin/env python3
"""
教学级简易 Pointer Scanner 原理演示：
1. 反向广度优先搜索（Reverse BFS）：从目标动态地址反推至静态模块地址（module_base + RVA）；
2. 跨重启快照交集过滤（Multi-Restart Rescan）：剔除偶然巧合的伪指针链，保留真正稳定的指针链。
"""
from collections import deque
from dataclasses import dataclass
from typing import Dict, List, Set, Tuple

@dataclass
class MemorySnapshot:
    module_base: int
    static_slots: Dict[int, int]             # 静态段地址 -> 存放的指针值
    heap_objects: Dict[int, Dict[int, int]]  # 堆对象基址 -> {字段偏移: 存放的指针值}

def reverse_pointer_scan(
    snap: MemorySnapshot,
    target_addr: int,
    max_depth: int = 3,
    max_offset: int = 0x40,
) -> Set[Tuple[int, ...]]:
    """返回所有可达静态根的候选链：(static_rva, off_1, off_2, ..., final_off)"""
    # 收集当前快照中所有“持有指针的槽位”：(槽位地址, 指向的值, 是否为静态绿址)
    ptr_refs: List[Tuple[int, int, bool]] = []
    for s_addr, val in snap.static_slots.items():
        ptr_refs.append((s_addr, val, True))
    for obj_base, fields in snap.heap_objects.items():
        for off, val in fields.items():
            ptr_refs.append((obj_base + off, val, False))

    found_chains: Set[Tuple[int, ...]] = set()
    # BFS 队列元素：(当前待溯源地址, 已累积的偏移元组, 当前深度)
    queue = deque([(target_addr, (), 0)])

    while queue:
        cur_addr, offsets, depth = queue.popleft()
        if depth >= max_depth:
            continue
        for holder_addr, pointed_val, is_static in ptr_refs:
            diff = cur_addr - pointed_val
            if 0 <= diff <= max_offset:          # 目标地址落在 pointed_val 的合法正向偏移范围内
                new_offsets = (diff,) + offsets
                if is_static:
                    static_rva = holder_addr - snap.module_base
                    found_chains.add((static_rva,) + new_offsets)
                else:
                    queue.append((holder_addr, new_offsets, depth + 1))
    return found_chains

def build_run_snapshot(mod_base: int, heap_base: int, decoy_offset: int) -> Tuple[MemorySnapshot, int]:
    """构造一次进程运行时的内存快照（含真实指针链 + 偶然巧合的临时伪链）"""
    world_addr = heap_base + 0x02A0
    lp_addr    = heap_base + 0x02E0
    decoy_addr = heap_base + decoy_offset
    hp_addr    = lp_addr + 0x20  # 目标：LocalPlayer->health

    snap = MemorySnapshot(
        module_base=mod_base,
        static_slots={
            mod_base + 0x4018: world_addr,   # 真实静态根指针 g_world
            mod_base + 0x4080: decoy_addr,   # 临时 UI 缓存指针（不稳定）
        },
        heap_objects={
            world_addr: {0x08: lp_addr, 0x10: lp_addr},  # local_player 与 entity_list[0]
            decoy_addr: {0x04: lp_addr},                 # 仅在 Run 1 碰巧指向 lp_addr 的伪指针
        },
    )
    return snap, hp_addr

if __name__ == "__main__":
    # 模拟第 1 次启动进程（ASLR 随机模块基址 + 随机堆基址）
    snap1, hp1 = build_run_snapshot(0x5F09859CF000, 0x5F09C2635000, decoy_offset=0x0600)
    chains_run1 = reverse_pointer_scan(snap1, hp1, max_depth=3, max_offset=0x40)

    # 模拟第 2 次重启进程：decoy 临时缓存已指向其他无关对象
    snap2, hp2 = build_run_snapshot(0x5F1751855000, 0x5F1755A27000, decoy_offset=0x0900)
    snap2.heap_objects[0x5F1755A27900] = {0x04: 0x5F1755A27800}  # 伪指针失效
    chains_run2 = reverse_pointer_scan(snap2, hp2, max_depth=3, max_offset=0x40)

    stable_chains = sorted(chains_run1 & chains_run2)

    print(f"[Run 1] 扫描命中候选指针链数量: {len(chains_run1)}")
    for c in sorted(chains_run1):
        print("  -> [game+0x%X]" % c[0] + "".join(f" -> +0x{o:X}" for o in c[1:]))

    print(f"\n[Run 2 重启交集过滤后] 稳定指针链数量: {len(stable_chains)}")
    for c in stable_chains:
        print("  ✔ [game+0x%X]" % c[0] + "".join(f" -> +0x{o:X}" for o in c[1:]))
```

运行 `python3 mini_pointer_scan.py`，实测结果一目了然：

```text
[Run 1] 扫描命中候选指针链数量: 3
  -> [game+0x4018] -> +0x8 -> +0x20
  -> [game+0x4018] -> +0x10 -> +0x20
  -> [game+0x4080] -> +0x4 -> +0x20

[Run 2 重启交集过滤后] 稳定指针链数量: 2
  ✔ [game+0x4018] -> +0x8 -> +0x20
  ✔ [game+0x4018] -> +0x10 -> +0x20
```

注意这个结果里藏着一个极其贴近真实逆向体验的细节：即便经过重启过滤，仍然留下了 **2 条稳定链**——第一条经由 `g_world->local_player`（`+0x08`），第二条经由 `g_world->entity_list[0]`（`+0x10`）。这正说明了为什么实际做指针扫描时，除了重启游戏，还往往需要**切换关卡、切换角色或重新进入对局**再过滤一次，以便挑选出语义最稳定、深度最短的那一条主链！

> [!WARNING]
> **常见坑点与避坑指南（偏移与指针链三大高频翻车点）**：
> 1. **把“解引用”和“加偏移”的先后顺序搞反**：计算多级指针链 `[Module+0x4018] -> +0x08 -> +0x20` 时，绝对不是 `*(Module + 0x4018 + 0x08 + 0x20)`！正确步骤永远是：**先读出根指针的值 `p1 = *(Module + 0x4018)`，再加下一级偏移并解引用 `p2 = *(p1 + 0x08)`，最后一级只加偏移得到目标地址 `addr = p2 + 0x20`（不要对最后一级再做指针解引用，除非目标字段本身就是指针）**。
> 2. **盲信 `entity_list[0]` 永远等于 `local_player`**：在许多网络引擎中，索引 `0` 往往保留给世界对象（World Entity）或按加入房间先后动态分配槽位；单机练习时玩家碰巧在 0 号位，到了多场景测试就会指向别的实体。应当优先确认独立的 `local_player` 指针。
> 3. **忽视结构体对齐填充（Padding）与 32/64 位指针宽度差异**：在 C/C++ 中，8 字节指针成员往往强制 8 字节对齐，导致前一个 `uint8_t` 或 `int32_t` 后面存在编译器自动插入的隐形填充字节。**永远以反汇编指令和调试器实测偏移为准**，切勿仅凭目测成员大小手算偏移。

---

## 五、游戏安全与反作弊防御架构：如何保护运行期内存状态？

理解了单机环境下进程虚拟内存与多级指针链的透明性之后，站在**游戏安全工程师与蓝队反作弊架构师**的视角，我们可以清楚地看懂现代联机游戏是如何从根本上化解客户端内存篡改风险的：

1. **第一铁律：服务端权威架构（Server-Authoritative Architecture）**
   - 在合规设计的现代网络游戏中，生命值、弹药余量、技能冷却、受击判定与移动合法性**全部由游戏服务器作为唯一权威源（Single Source of Truth）维护**；
   - 客户端内存中保存的 `LocalPlayer->health` 与 `pos` 仅仅是服务端下发的“显示副本”与客户端本地预测缓冲。即使单机层面的本地内存数值被修改，服务端完全不会采信客户端上报的血量，只会在下一个状态同步包里把客户端强行纠正回真实数值。
2. **服务端视野裁剪（Server-Side Visibility Culling / Fog of War）**
   - 即便无法通过改本地内存“锁血”，如果服务端把地图上所有不可见敌人的坐标都无脑同步给客户端，客户端的 `EntityList` 依然会暴露不该出现的位置信息；
   - 因此成熟的竞技游戏服务端会实施 **PVS（Potentially Visible Set）空间可见性裁剪**：只向客户端同步玩家视野或听觉范围内的实体信息，从源头上让不可见目标压根不出现在客户端内存的 `EntityList` 中。
3. **运行期深度纵深防御（Anti-Tamper & Kernel Protection）**
   - **指针加密与受保护内存区（Pointer Encryption / Guarded Regions）**：现代反作弊与引擎会在存储核心指针前将其与运行时随机密钥进行 XOR/位旋转变换，使用时才瞬时解密，大幅提升常规 Pointer Scan 的分析门槛；
   - **内核对象回调保护（Windows `ObRegisterCallbacks`）**：合法的内核级反作弊驱动可拦截非授权进程对游戏进程发起的 `OpenProcess` 请求，剥离 `PROCESS_VM_READ` 与 `PROCESS_VM_WRITE` 访问权限，防止外部内存读取工具直接附加；
   - **调试状态与完整性监控**：结合线程上下文检测硬件调试寄存器（`DR0`–`DR3`）异常及代码段哈希校验，识别针对关键函数的非法断点与补丁。

通过同时掌握**底层内存结构逆向分析能力**与**服务端权威/纵深防御设计原则**，无论是进行合法的软件调试、崩溃转储（Crash Dump）取证，还是构建高安全性的服务端与反作弊系统，你都将具备真正透彻的系统级视野。

---

## 课后动手小练习

### 练习 1：手工模拟多级指针链解析（含实体数组下标计算）
假设某 64 位单机演示程序某次运行时的模块基址为 `ModuleBase = 0x7FF600000000`，部分内存状态如下表所示（均为 64 位小端序读取后的十六进制值）：

| 内存虚拟地址 | 该地址处存放的内容 |
| :--- | :--- |
| `0x7FF600004018` | `0x000001A000001000`（`GameWorld*`） |
| `0x000001A000001010` | `0x000001A000002000`（`entity_list[0]`） |
| `0x000001A000001018` | `0x000001A000002100`（`entity_list[1]`） |
| `0x000001A000001020` | `0x000001A000002200`（`entity_list[2]`） |
| `0x000001A000002224` | `0x0000000F`（十进制 `15`，4 字节 `int32`） |

已知 `GameWorld` 中 `entity_list` 偏移为 `+0x10`（64 位指针数组），`Entity` 中 `ammo` 字段偏移为 `+0x24`。请分步写出读取 **`entity_list[2]->ammo`** 的指针链计算过程，并给出最终地址和数值。

<details><summary>点击查看参考答案与解析</summary>

按“先加偏移、前几级解引用、最后一级不解引用”的标准步骤逐层推导：

1. **计算静态根地址**：
   `root_addr = ModuleBase + 0x4018 = 0x7FF600000000 + 0x4018 = 0x7FF600004018`
2. **第 1 次解引用，获取 `GameWorld` 堆基址**：
   `world_ptr = *(uint64_t *)(0x7FF600004018) = 0x000001A000001000`
3. **计算 `entity_list[2]` 槽位地址（64 位指针步长为 8 字节）**：
   `slot_addr = world_ptr + 0x10 + (2 * 8) = 0x000001A000001000 + 0x20 = 0x000001A000001020`
4. **第 2 次解引用，获取第 3 个实体 `Entity[2]` 基址**：
   `ent2_ptr = *(uint64_t *)(0x000001A000001020) = 0x000001A000002200`
5. **加上最终成员偏移 `+0x24`（不解引用为指针，而是按 `int32` 读取数值）**：
   `ammo_addr = ent2_ptr + 0x24 = 0x000001A000002224`
   `ammo_val  = *(int32_t *)(0x000001A000002224) = 0x0000000F = 15`

因此，`entity_list[2]->ammo` 位于 `0x000001A000002224`，当前弹药数为 **15**。

</details>

### 练习 2：从汇编指令判断实体列表的底层存储类型与步长
在逆向两个不同的游戏引擎时，你在循环遍历实体的函数中分别看到了以下两段 x86-64 汇编代码（假设 `rbx` 指向 `World` 基址，`rdx` 是从 `0` 开始递增的循环下标 `i`）：

```nasm
; 片段 A
mov     rax, QWORD PTR [rbx + rdx*8 + 0x20]
mov     ecx, DWORD PTR [rax + 0x34]

; 片段 B
imul    rax, rdx, 0x48
mov     ecx, DWORD PTR [rbx + rax + 0x50]
```

请分别分析片段 A 与片段 B 对应的数据结构类型（指针数组还是连续结构体数组）、数组在 `World` 中的起始偏移、数组步长（Stride），以及片段 B 中读取的成员字段大致代表什么含义？

<details><summary>点击查看参考答案与解析</summary>

- **片段 A**：
  - **结构类型**：**64 位指针数组**（`Entity *list[N]`），因为第一条指令通过 `mov rax, QWORD PTR [...]` 从数组槽位里先**解引用取出了一个指针**存入 `rax`，第二条指令再以 `rax` 为对象基址读取 `+0x34` 处的 `int32` 字段。
  - **数组偏移与步长**：数组起始位于 `World + 0x20`，步长（Stride）为 **8 字节**（`rdx * 8`）。
- **片段 B**：
  - **结构类型**：**连续结构体数组**（`Entity list[N]` 直接内嵌在 `World` 内部），因为 `imul rax, rdx, 0x48` 计算的是 `i * sizeof(Entity)`，随后直接通过 `[rbx + rax + 0x50]` 一步读出 `DWORD`，中间没有二次指针解引用。
  - **数组偏移与步长**：步长（即单个结构体元素大小 `sizeof(Entity)`）为 **`0x48`（72 字节）**；而 `+0x50` 是“数组在 `World` 中的起始偏移 `array_off`”与“目标字段在 `Entity` 内部的偏移 `field_off`”两者**编译期常量折叠相加的结果**（`array_off + field_off == 0x50`），具体拆分需结合同循环内访问其他字段（例如 `[rbx + rax + 0x30]`）的最小偏移共同确定。

</details>

### 练习 3：反作弊架构思辨——为什么客户端内存只读也是安全威胁？
某联机 FPS 游戏已经全面实现了“服务端权威血量与伤害结算”，因此客户端哪怕把内存里的 `LocalPlayer->health` 改成 `9999`，角色依然会在服务端判定死亡。然而研发团队仍反馈存在严重破坏公平性的问题。请结合本课第五节的架构原理，解释：
1. 在“服务端权威血量”下，**只读**客户端内存（不修改任何字节）还能获取什么高敏感信息？
2. 服务端应引入哪项核心机制从架构层面缓解该问题？

<details><summary>点击查看参考答案与解析</summary>

1. **只读内存导致的信息泄露风险**：
   即使客户端完全无法篡改血量、伤害或弹药，只要客户端进程内存中存有完整的 `EntityList`（包含敌方实体的实时 3D 坐标 `pos[3]`、血量与朝向），外部工具只需读取进程内存就能在画面上绘制出墙后敌人的位置（即信息透视类作弊），因为渲染引擎本身需要这些坐标。
2. **服务端核心架构缓解机制**：
   必须在服务端引入 **服务端视野裁剪（Server-Side Visibility Culling / PVS & Anti-Wallhack Raycast）**——服务端结合地图几何遮挡关系与玩家视角/距离，仅把当前“可能可见或可听见”的敌方实体坐标同步给客户端；对于远在多层墙壁或战争迷雾之后的敌人，服务端根本不下发其实时坐标数据包。这样客户端内存中的 `EntityList` 压根不存在未曝光敌人的准确位置，从信息源头上显著缩小了只读内存泄露的攻击面。

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[逆向 KeyGenMe 算法并编写 Python 算号器](./05-ziggy-s-keygenme-0-reverse-engineering-tutorial.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[ClassInformer 插件实战：用 IDA Pro 解析 C++ RTTI 还…](./07-classinformer-tutorial-ida-pro-plugin-for-rtti-in-ccpp.md)

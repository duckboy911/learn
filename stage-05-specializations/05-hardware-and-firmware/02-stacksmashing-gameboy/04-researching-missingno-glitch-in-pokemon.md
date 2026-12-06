# 逆向追踪《宝可梦》MissingNo. 故障：魔改 SameBoy 内存轨迹交集差分法（Researching MissingNo Glitch in Pokémon）

> 📍 **当前位置**：[首页](../../../README.md) › [🧭 通关向导](../../../LEARNING-PATH.md) › [阶段 5](../../README.md) › [方向目录](../README.md) › [5.5.2 Game Boy 底层 ROM 与硬件机制（8 集）](./README.md) › 第 4 / 8 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [阶段 5：细分方向进阶（6 大方向全深度展开）](../../README.md) |
> | **所属课程** | [5.5.2 stacksmashing — Game Boy Hacking](./README.md)（第 4 / 8 课） |
> | **原视频直达** | [Researching MissingNo Glitch in Pokemon](https://www.youtube.com/watch?v=p8OBktd42GI&list=PLniOzp3l9V82onKsktyyKlIenAAUj45Mk&index=4)（作者：LiveOverflow，收录于 stacksmashing Game Boy Hacking 系列） |
> | **时长 / 章节范围** | 17:56（完整涵盖 `00:00 The MissingNo ritual and item glitch` 至 `17:11 The item multiplication mystery remains` 共 14 个章节） |
> | **前置知识** | 第 2 课 Game Boy 64 KiB 内存映射与 Gen 1 自定义字符编码（`'A'=0x80`、结束符 `=0x50`）；第 3 课 SM83 逆向基础与基本 C/Python 语法 |
> | **资料溯源与严谨度标注** | 基于本集原视频元数据与对应核心逆向技术原理编写，原样本逐帧细节与偏移请对照原视频；本课完整覆盖原视频 14 个章节时间戳，WRAM 符号地址与 `UNION` 内存复用布局参照 `pret/pokered` 及 Bulbapedia 公开技术资料，文内 SameBoy 内存追踪交集实验脚本均已在本地运行验证 |

---

## 本节学习目标

学完本课，你将能够：

1. 摆脱“直接翻答案”的思维惰性，掌握面对未知程序异常时的**黑盒控制变量观测法**，将神秘的 MissingNo. 仪式拆解为“跨事件内存读写因果假设”。
2. 理解为何动态逆向时常常需要**定制插桩模拟器（如给开源模拟器 SameBoy 新增内存读写 Trace 命令）**，并熟练运用核心降噪公式 $(W_{\text{trigger}} \cap R_{\text{effect}}) \setminus (R_{\text{bg}} \cup W_{\text{bg}})$ 从海量高频内存噪音中秒级锁定罪魁祸首地址。
3. 清晰绘制《宝可梦红》WRAM 中 `wGrassRate` / `wGrassMons`（`0xD887–0xD89B`）、`wLinkEnemyTrainerName` 与 `wWaterRate` / `wWaterMons`（`0xD8A4–0xD8B8`）的内存重叠与分区布局。
4. 从底层彻底讲清 MissingNo. 诞生的**三重叠加工程根因**：`UNION` 内存复用类型混淆、未清零的残留缓冲区（Stale Data），以及红莲镇东岸海岸线瓦片错读陆地遇敌表的边界缺陷。
5. 将这一 1996 年掌机故障抽象为现代计算机安全中的通用漏洞模型（Type Confusion、CWE-226 残留敏感状态、状态机边界错位），并掌握对应的安全编码与防御加固思路。

---

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **MissingNo.** | 空缺编号故障宝可梦（Missing Number） | 《宝可梦》第一世代内部 190 个索引槽位中 39 个未分配空缺槽的默认占位条目（如内部编号 `0x87`），正常流程中绝不应被遇到 |
| **Memory Trace** | 内存访问轨迹追踪 | 通过模拟器或插桩引擎记录某段执行窗口内 CPU 访问过的所有内存读地址集合（$R$）与写地址集合（$W$） |
| **Set Intersection** | 集合交集运算 | 将“触发事件写入地址集 $W$”与“结果事件读取地址集 $R$”取交集（$W \cap R$），筛选出构成因果桥梁的内存单元 |
| **Background Noise Filtering** | 背景活动噪音过滤 | 采集程序正常闲置/基础循环时反复读写的地址集（VBlank 计数、按键轮询、OAM 刷新）并做集合差集扣除，避免淹没关键线索 |
| **Instrumentation** | 动态插桩 / 代码注入监测 | 在模拟器底层读写函数（如 SameBoy 内存总线分发处）插入轻量级记录逻辑，在不破坏原程序执行流的前提下获取完整运行时观测数据 |
| **Watchpoint** | 内存监视点（数据断点） | 调试器在指定内存地址发生读或写操作时暂停或打印变化的机制，用于精确定位修改/读取目标字节的汇编指令 |
| **WRAM (Work RAM)** | 主机工作内存 | 位于 Game Boy CPU 地址 `0xC000–0xDFFF` 的 8 KiB 主内存；容量极小是开发团队大量使用 `UNION` 复用的历史诱因 |
| **Memory UNION / Aliasing** | 内存联合体复用（别名重叠） | 多个不同语义的变量共享同一段物理内存地址区间（如 `wGrassRate`/`wGrassMons` 与 `wLinkEnemyTrainerName` 共用 `0xD887–0xD891`） |
| **Stale Data** | 残留脏数据（过期状态） | 先前操作写入缓冲区后，在生命周期结束或上下文切换时未被显式清零，随后被其他逻辑误当作有效数据读取的内存内容 |
| **Type Confusion** | 类型混淆 | 同一片内存字节被写入方按类型 A（自定义文本姓名 `"ASH"`）写入，却被读取方按类型 B（遇敌等级与物种编号对）解释执行 |
| **Wild Encounter Table** | 野生宝可梦遇敌表 | 存放当前地图 10 个遇敌槽位的 20 字节定长数组，每槽占 2 字节 `[Level, SpeciesID]`；陆地（`wGrassMons`）与水面（`wWaterMons`）各自独立 |
| **Internal Index Number** | 内部开发索引编号 | 第一世代游戏内部标识宝可梦物种的 1 字节编号，**并非**按全国图鉴顺序排列，中间夹杂了 39 个 MissingNo. 填充槽位 |

---

## 一、从“都市传说仪式”到黑盒科学假设（00:00 – 05:25）

在电子游戏逆向史上，1996 年《宝可梦红/蓝》英文版的 **MissingNo.（空缺编号）** 堪称知名度最高的经典软件缺陷。在互联网尚未普及的年代，校园里口耳相传着一套仿佛黑魔法般的固定“召唤仪式”（`00:00`）：

1. 来到 **常磐市（Viridian City）**，与街边的 **老爷爷（Old Man）** 对话并观看一遍“如何抓捕独角虫”的新手教学；
2. 立刻使用技能 **飞翔（Fly）** 传送到 **红莲镇（Cinnabar Island）**；
3. 沿着红莲镇最右侧的 **东岸海岸线** 紧贴陆地边缘上下冲浪（Surf）；
4. 很快就会遭遇诡异的超百级野生宝可梦，或是呈现为乱码像素块的故障宝可梦 **MissingNo.**，与此同时**背包第 6 格道具的数量还会莫名其妙暴增 `+128`**！

### 1.1 不看源码，如何用第一性原理还原漏洞链？（01:32 – 04:48）

在本课中，**LiveOverflow** 并没有直接打开社区反汇编仓库 `pret/pokered` 照本宣科念答案，而是提出了一个极具教学价值的逆向思维问题（`01:32`）：**“如果回到没有源码的纯黑盒环境，一名逆向工程师该如何一步步缩小怀疑范围，自己亲手把它的底层机理挖出来？”**

第一步是**拆分仪式、做单变量控制实验**：

- **实验 A（剥离老人教学，`02:57`）**：根本不去找常磐市老人，而是先在任意一片普通草地（比如 1 号道路或狩猎地带）走几步，然后直接飞往红莲镇并在东岸海岸线上下冲浪。结果令人震惊——**明明红莲镇没有任何草地，你却在东岸海面上遇到了刚才那个区域的陆地草地怪！**
  - **关键推论 1**：红莲镇东岸这条海岸线瓦片存在异常，它会去读取**上一次留下的陆地遇敌表（Stale Encounter Data）**！
- **实验 B（引入老人教学，`04:48`）**：一旦加上“先看常磐市老人教学再直飞红莲镇东岸”这一步骤，原本正常的上一区域草地怪立刻变异成了 MissingNo. 与超百级怪！
  - **关键推论 2**：老人教学过程本身肯定**顺手修改了某段原本用来存放遇敌数据的内存**！

### 1.2 建立核心因果假设（05:25）

把上面两条黑盒观测翻译成计算机底层语言，整个问题瞬间变得无比清晰、可被严格数学化验证：

> **核心假设**：在 Game Boy 的 `8 KiB` 工作内存（WRAM，`0xC000–0xDFFF`）中，必然存在一小片共享内存地址区间 $S$——**常磐市老人教学执行期间向 $S$ 发起过写操作（Write），而红莲镇东岸触发野生遇敌时又从 $S$ 发起了读操作（Read）！**

只要我们能拿到这两段操作期间全部的读写地址列表，真相就会立刻浮出水面。

---

## 二、魔改开源模拟器 SameBoy：动态内存读写追踪与集合交差降噪（06:06 – 10:36）

### 2.1 为什么普通调试器不够用？直接给模拟器加功能！（06:06）

面对 8,192 字节的 WRAM，难道要靠肉眼一页页盯着内存监视器找变化吗？Game Boy 每秒刷新 60 帧，期间图形渲染、音乐播放、定时器、按键扫描和帧计数器每一帧都在疯狂改写上百个内存字节，肉眼几乎不可能从满屏闪烁的十六进制数字里捞出那几个字节。

既然我们使用的 **SameBoy** 是完全开源的 C 语言高精度模拟器，LiveOverflow 展示了逆向高手最硬核的习惯——**直接修改模拟器源码，为内置调试器新增自定义的 `trace` 内存追踪命令！**

在模拟器层面实现全量读写地址记录其实非常轻巧，只需在 CPU 访问总线的核心分发函数（如 SameBoy 内存读/写回调入口）挂入极简的位图标记钩子即可（以下为等价教学模型 C 片段，展示核心插桩思路）：

```c
/* SameBoy 风格模拟器内存读写追踪钩子（教学等价核心模型） */
#include <stdbool.h>
#include <stdint.h>
#include <stdio.h>
#include <string.h>

static bool g_trace_enabled = false;
static uint8_t g_read_bitmap[0x10000];   /* 记录 0x0000..0xFFFF 是否被读过 */
static uint8_t g_write_bitmap[0x10000];  /* 记录 0x0000..0xFFFF 是否被写过 */

/* 调试器命令：清空统计并开启新一轮轨迹捕获 */
void cmd_trace_start(void) {
    memset(g_read_bitmap, 0, sizeof(g_read_bitmap));
    memset(g_write_bitmap, 0, sizeof(g_write_bitmap));
    g_trace_enabled = true;
    printf("[trace] Memory read/write tracing started.\n");
}

/* 挂入模拟器的字节读取总线入口（例如 GB_read_memory） */
void hook_on_memory_read(uint16_t addr) {
    if (g_trace_enabled) {
        g_read_bitmap[addr] = 1;
    }
}

/* 挂入模拟器的字节写入总线入口（例如 GB_write_memory） */
void hook_on_memory_write(uint16_t addr, uint8_t value) {
    (void)value;
    if (g_trace_enabled) {
        g_write_bitmap[addr] = 1;
    }
}

/* 调试器命令：停止捕获并将 WRAM (0xC000..0xDFFF) 读写日志导出为文本 */
void cmd_trace_dump(const char *path, bool dump_writes) {
    g_trace_enabled = false;
    FILE *fp = fopen(path, "w");
    if (!fp) return;
    const uint8_t *bm = dump_writes ? g_write_bitmap : g_read_bitmap;
    for (uint32_t addr = 0xC000; addr <= 0xDFFF; ++addr) {
        if (bm[addr]) {
            fprintf(fp, "0x%04X\n", addr);
        }
    }
    fclose(fp);
}
```

### 2.2 捕获轨迹与集合代数降噪（07:15 – 10:36）

有了自定义 `trace` 命令，接下来只需采集三组极其干净的动态运行快照，再做一个中学数学级别的集合运算：

1. **采集背景噪音集 $R_{\text{bg}}, W_{\text{bg}}$**：在正常待机、四处走动但不触发特殊剧情时录制几秒钟，把所有常规引擎心跳（帧计数、音频状态、动画计时器、手柄轮询、OAM 缓冲）一网打尽；
2. **采集触发写入集 $W_{\text{oldman}}$（`07:15`）**：在常磐市与老人对话前开启追踪，看完抓捕独角虫教学后立刻停止并导出所有写入地址；
3. **采集结果读取集 $R_{\text{shore}}$（`07:15`）**：飞往红莲镇并在东岸冲浪前开启追踪，遭遇野生 MissingNo. 瞬间停止并导出所有读取地址；
4. **交集锁因果、差集去噪音（`08:50`）**：

$$\text{Candidates} = (W_{\text{oldman}} \cap R_{\text{shore}}) \setminus (R_{\text{bg}} \cup W_{\text{bg}})$$

整个自动化排查漏斗的流程如下图所示：

```mermaid
flowchart TD
    S1["步骤 1：正常走路发呆 -> 捕获高频背景噪音集 BG = R_bg U W_bg"] --> ALG
    S2["步骤 2：常磐市触发老人教学 -> 捕获全量 WRAM 写入集 W_oldman"] --> ALG
    S3["步骤 3：红莲镇东岸冲浪遇敌 -> 捕获全量 WRAM 读取集 R_shore"] --> ALG
    ALG["步骤 4：执行集合交差运算 (W_oldman ∩ R_shore) - BG"] --> CAND["步骤 5：候选地址从数千个骤降至极少数精准单元"]
    CAND --> WATCH["步骤 6：在 SameBoy 调试器中 watch 候选区间变化"]
    WATCH --> ROOT["步骤 7：发现主角名 ASH 字节覆写草地遇敌表 0xD887-0xD89B"]
```

通过这一轮干净利落的集合交差过滤，原本成百上千个眼花缭乱的 WRAM 变动地址瞬间被压缩到**屈指可数的几个连续候选地址（`10:36`）**！

> [!TIP]
> **逆向视角衔接：差分内存轨迹交集（Differential Memory Trace Intersection）是通用漏洞分析神技**
> 千万别以为这套方法只能用来研究复古掌机游戏！在现代大型闭源软件、内核驱动或物联网固件审计中，每当你遇到“操作 A 诡异地影响了毫无关联的模块 B”这类跨状态 Bug 或 UAF / 类型混淆漏洞时，完全可以用 **QEMU TCG 插件、Intel Pin、DynamoRIO 或 Frida Stalker** 复刻一模一样的“操作 A 写集合 $\cap$ 操作 B 读集合 $\setminus$ 背景噪音”分析流水线，几分钟就能跨过数十万行代码直击共享内存根因！

---

## 三、解密候选内存：主角姓名 `ASH`、UNION 复用与三重叠加根因（12:00 – 16:10）

### 3.1 监视候选区：看见主角名字 `"ASH"` 的震撼瞬间（12:00）

把最终筛出的候选地址挂进 SameBoy 的内存监视窗口后，神奇的一幕出现了：
- 每当你从城镇踏入一片有草地的道路（例如 1 号道路），这段连续的 WRAM 区间（依据 `pret/pokered` 公开符号位于 **`0xD887–0xD89B`**）立刻整体刷新成一组组规律整齐的小数字——正是当前区域的野生遇敌率与 10 组宝可梦配置！
- 而当你回到常磐市触发老爷爷的抓捕演示时，因为演示战斗画面里要把训练家名字临时显示成 `"OLD MAN"`，游戏必须找个地方暂时备份玩家原本的名字（视频中角色名为 **`ASH`**）。紧接着，你亲眼看到 `0xD887–0xD891` 突然被写入了一串熟悉的十六进制字节：

```text
0xD887:  80  92  87  50  50  50  50  50  50  50  50
         |   |   |   |____________________________|
        'A' 'S' 'H'   0x50 = Gen 1 字符串结束符/填充
```

还记得我们在第 2 课亲手推导过的 **第一世代自定义字符编码表** 吗？`'A' = 0x80`、`'H' = 0x80 + 7 = 0x87`、`'S' = 0x80 + 18 = 0x92`、`结束符 = 0x50`！这 11 个字节分毫不差正是玩家的名字 **`"ASH"`**！

### 3.2 WRAM `UNION` 内存布局全景与陆/水双遇敌表结构（13:45 – 16:10）

对照开源反汇编仓库 `pret/pokered` 中的 `ram/wram.asm`，当年 Game Freak 程序员面对 Game Boy 仅有 **8 KiB WRAM** 的极限内存压力，用了一个在嵌入式汇编中极其常见却危机四伏的省内存技巧——**`UNION`（联合体内存复用）**：

```text
WRAM 地址范围       视图 A：地图野生遇敌结构（常态使用）             视图 B：联机/老人教学临时名（UNION 复用）
=============================================================================================================
0xD887 (1 B)       wGrassRate  （陆地/草地遇敌概率）                 wLinkEnemyTrainerName[0]  -> 'A' (0x80)
0xD888 (1 B)       wGrassMons[0].Level   （槽位 0 等级）             wLinkEnemyTrainerName[1]  -> 'S' (0x92 = 146)
0xD889 (1 B)       wGrassMons[0].Species （槽位 0 物种 ID）          wLinkEnemyTrainerName[2]  -> 'H' (0x87 = MissingNo.)
0xD88A (1 B)       wGrassMons[1].Level   （槽位 1 等级）             wLinkEnemyTrainerName[3]  -> <END> (0x50 = 80)
0xD88B (1 B)       wGrassMons[1].Species （槽位 1 物种 ID）          wLinkEnemyTrainerName[4]  -> <END> (0x50 = MissingNo.)
0xD88C - 0xD891    wGrassMons[2..4]      （槽位 2..4，共 6 B）       wLinkEnemyTrainerName[5..10]（剩余 6 字节）
-------------------------------------------------------------------------------------------------------------
0xD892 - 0xD89B    wGrassMons[5..9]      （槽位 5..9，共 10 B）      （未被 11 字节姓名覆盖，仍残留上一个草地区域的怪！）
0xD89C - 0xD8A3    （8 字节间隔 / 其他复用结构字段）
-------------------------------------------------------------------------------------------------------------
0xD8A4 (1 B)       wWaterRate  （水面冲浪遇敌概率 —— 独立！）
0xD8A5 - 0xD8B8    wWaterMons[0..9]      （水面遇敌表 20 B —— 独立！）
=============================================================================================================
```

把上面的内存布局图和章节 `13:45`、`15:14`、`16:10` 的逆向结论串起来，历史上最著名的 MissingNo. 故障竟然是由**三道独立缺陷像瑞士奶酪一样精准对齐**才共同引爆的：

1. **第一重缺陷——内存复用导致跨语义类型混淆（Union Aliasing & Type Confusion）**：
   开发者的原始假设是：“联机对战或常磐市老人演示时玩家肯定不在草丛里遇敌，所以把玩家 11 字节名字临时备份在 `0xD887`（`wGrassRate`/`wGrassMons`）里很安全。”演示结束后，游戏把 `0xD887` 里的名字拷回主角结构体，却**没有把这 11 字节临时备份清零**。
2. **第二重缺陷——无草地地图跳过覆写，遗留残留数据（Stale Buffer）**：
   当你离开常磐市，若步行踏进任何普通草地道路，地图加载函数（`LoadWildData`）会立刻用新路线的合法草地遇敌表覆盖 `0xD887–0xD89B`，风险就此化解。**但如果你使用“飞翔”直达红莲镇**，城镇与纯水域路线没有草地遇敌表（遇敌率为 `0`，汇编中执行类似 `jr z, .NoGrassData` 提前跳过），于是 `0xD888–0xD89B` 里残留的玩家名字字节完好无损地存活了下来！
3. **第三重缺陷——陆/水遇敌表分离下的红莲镇东岸瓦片判定缺陷（`16:10`）**：
   游戏原本将 **陆地遇敌表（`wGrassMons`，`0xD888–0xD89B`）** 与 **水面遇敌表（`wWaterMons`，`0xD8A5–0xD8B8`）** 清楚分开。在正常大片海域（纯水瓦片 `0x14`）冲浪时，引擎读取 `wWaterMons`，只会刷出正常的玛瑙水母等水系宝可梦；但**红莲镇最东侧那列“半陆半水”海岸线瓦片**存在地图边界判定瑕疵，当角色沿着这列海岸线冲浪触发遇敌判定时，引擎竟错误地去索引了**陆地遇敌表 `wGrassMons`**！

于是，原本代表主角姓名 `"ASH"` 的自定义字符编码字节，被遇敌引擎按 **2 字节定长结构 `[Level, SpeciesID]`**（`15:14`）原样解析：

| 槽位 | WRAM 地址 | 写入原意（主角名 `"ASH"` 字节） | 被误解为遇敌表字段 | 最终刷出的异常野生宝可梦 |
| :---: | :---: | :--- | :--- | :--- |
| 头部 | `0xD887` | `'A'` = `0x80`（128） | `wGrassRate`（进无草地图后被置 `0`） | 不直接作为槽位物种（故第 1 个字母不影响刷怪物种） |
| **Slot 0** | `0xD888` / `0xD889` | `'S'` = `0x92` / `'H'` = `0x87` | `Level = 146` / `Species = 0x87` | **Lv.146 MissingNo.**（`0x87` 恰为空缺编号槽！） |
| **Slot 1** | `0xD88A` / `0xD88B` | `0x50`（结束符）/ `0x50`（填充） | `Level = 80` / `Species = 0x50` | **Lv.80 MissingNo.**（`0x50` 同样是空缺编号槽 `#0x50`，或依据尾部残留字节变化） |
| Slot 2–4 | `0xD88C`–`0xD891` | 主角名第 6–11 字节 | `[Level, Species]` 对 | 对应姓名字符映射的野生或故障宝可梦 |
| Slot 5–9 | `0xD892`–`0xD89B` | 未被 11 字节覆盖 | 保留上一草地区域旧数据 | 若之前去过狩猎地带，甚至能刷出原本的狩猎地带怪！ |

这也瞬间解开了另一个流传几十年的玩家秘技：**为什么玩家只要故意给自己起特定字母组合的名字（刻意挑选第 3、5、7 个字母的 Gen 1 十六进制编码），就能在红莲镇东岸精准“点菜”刷出超梦、梦幻或各种超百级宝可梦！**

> [!WARNING]
> **常见坑点与避坑指南（动态追踪与 Gen 1 数据分析必防）**
> 1. **Trace 采样窗口切忌过大或污染背景集**：用差分集合公式 $(W \cap R) \setminus \text{BG}$ 排查问题时，有两个极易翻车的坑：第一，如果采集 `BG` 背景噪音时不小心顺手触发了目标功能，差集运算会把真正的核心地址一并减去（假阴性）；第二，如果在 `R_shore` 窗口里混入了打开菜单或切换地图，就会引入大量无关 UI 共享缓冲（假阳性）。**务必让每次 Trace 紧贴单一动作的起止瞬间！**
> 2. **切勿把 Gen 1 内部编号（Internal Index）等同于全国图鉴编号（Pokédex ID）**：第一世代 ROM 中的物种 ID 按早期开发顺序排布，例如 `0x87`（十进制 135）不是图鉴 135 号雷伊布、`0x50`（十进制 80）也不是图鉴 80 号呆壳兽，两者均属于 39 个未分配空缺槽位中的 **MissingNo.**（而真正的豪力 `MACHOKE` 内部编号为 `0x29`，哥达鸭 `GOLDUCK` 为 `0x80`）。分析复古 ROM 数据表前务必先核对 `pret/pokered`（`constants/pokemon_constants.asm`）中的真实内部索引映射表。

---

## 四、本地可复现实战：用 Python 复刻 SameBoy 读写轨迹交集定位实验

为了让你亲手体验 LiveOverflow 在 `06:06–16:10` 中“加 Trace → 采三份日志 → 交差降噪 → 双视角解码”的完整爽感，我们编写了零依赖本地实验脚本 `missingno_trace_lab.py`。它忠实还原了 `pokered` 的 WRAM 布局、高频背景噪音、老人教学写入与红莲镇东岸错读分支。

将其保存为 `missingno_trace_lab.py` 并执行 `python3 missingno_trace_lab.py`：

```python
"""
教学实验：复现 LiveOverflow 魔改 SameBoy 的“内存读写轨迹交集差分法”
定位《宝可梦红》MissingNo. 故障的三重内存根因（对照 pokered 公开 WRAM 结构）
"""

# Gen 1 自定义字符编码（衔接第 2 课）
GEN1_ENCODE = {chr(ord("A") + i): 0x80 + i for i in range(26)}
GEN1_ENCODE[" "] = 0x7F
GEN1_DECODE = {v: k for k, v in GEN1_ENCODE.items()}
GEN1_DECODE[0x50] = "<END>"

# 部分 Gen 1 内部编号 -> 物种名称对照（依据 pret/pokered constants/pokemon_constants.asm）
GEN1_SPECIES = {
    0x24: "Pidgey (波波)",
    0xA5: "Rattata (小拉达)",
    0x18: "Tentacool (玛瑙水母)",
    0x87: "MissingNo. (空缺编号故障怪 #0x87)",
    0x50: "MissingNo. (空缺编号故障怪 #0x50)",
    0x80: "Golduck (哥达鸭)",
    0x92: "MissingNo. (空缺编号故障怪 #0x92)",
}

# 关键 WRAM 符号地址（依据 pret/pokered ram/wram.asm）
WRAM_BASE = 0xC000
W_FRAME_COUNTER = 0xC0A0   # 背景噪音：每帧 VBlank 递增
W_JOYPAD_STATE  = 0xC0B0   # 背景噪音：每帧按键轮询
W_ANIM_TIMER    = 0xC0C0   # 背景噪音：水面/地图动画计时器
W_PLAYER_NAME   = 0xD158   # 主角姓名缓冲区（11 字节，NAME_LENGTH = 11）
W_GRASS_RATE    = 0xD887   # ★ UNION 起点：wGrassRate 与 wLinkEnemyTrainerName 重叠
W_GRASS_MONS    = 0xD888   # 草地遇敌表：10 组 × 2 字节 [Level, SpeciesID] (0xD888..0xD89B)
W_WATER_RATE    = 0xD8A4   # 水面遇敌率（独立于草地遇敌表）
W_WATER_MONS    = 0xD8A5   # 水面遇敌表：10 组 × 2 字节 [Level, SpeciesID] (0xD8A5..0xD8B8)
NAME_LENGTH     = 11


def encode_name(name: str) -> bytes:
    """编码主角姓名并用 0x50 填满 11 字节定长缓冲区。"""
    raw = [GEN1_ENCODE[ch] for ch in name] + [0x50]
    while len(raw) < NAME_LENGTH:
        raw.append(0x50)
    return bytes(raw[:NAME_LENGTH])


class TracedGameBoyWRAM:
    """模拟新增了内存读写 trace 命令的 SameBoy 调试器 WRAM (0xC000..0xDFFF)。"""

    def __init__(self):
        self.mem = bytearray(0x2000)
        self.tracing = False
        self.read_set: set[int] = set()
        self.write_set: set[int] = set()

    def start_trace(self):
        self.read_set.clear()
        self.write_set.clear()
        self.tracing = True

    def stop_trace(self) -> tuple[set[int], set[int]]:
        self.tracing = False
        return set(self.read_set), set(self.write_set)

    def read8(self, addr: int) -> int:
        if self.tracing:
            self.read_set.add(addr)
        return self.mem[addr - WRAM_BASE]

    def write8(self, addr: int, val: int):
        if self.tracing:
            self.write_set.add(addr)
        self.mem[addr - WRAM_BASE] = val & 0xFF

    def write_block(self, addr: int, data: bytes):
        for i, b in enumerate(data):
            self.write8(addr + i, b)

    def read_block(self, addr: int, length: int) -> bytes:
        return bytes(self.read8(addr + i) for i in range(length))


def tick_background_frame(wram: TracedGameBoyWRAM):
    """模拟每帧都会发生的背景读写噪音（VBlank 计数、按键轮询、OAM 镜像刷新）。"""
    wram.write8(W_FRAME_COUNTER, (wram.read8(W_FRAME_COUNTER) + 1) & 0xFF)
    _ = wram.read8(W_JOYPAD_STATE)
    wram.write8(W_JOYPAD_STATE, 0x00)
    wram.write8(W_ANIM_TIMER, (wram.read8(W_ANIM_TIMER) + 1) & 0x0F)
    for oam_off in range(0xC300, 0xC308):
        wram.write8(oam_off, wram.read8(oam_off) ^ 0x01)


def load_map_wild_data(
    wram: TracedGameBoyWRAM,
    grass_rate: int,
    grass_mons: list[tuple[int, int]],
    water_rate: int,
    water_mons: list[tuple[int, int]],
):
    """还原地图切换时的 LoadWildData：若遇敌率为 0 则提前跳过列表覆写（遗留旧数据！）。"""
    wram.write8(W_GRASS_RATE, grass_rate)
    if grass_rate != 0:  # 对应汇编 jr z, .NoGrassData
        for idx, (lvl, species) in enumerate(grass_mons):
            wram.write8(W_GRASS_MONS + idx * 2, lvl)
            wram.write8(W_GRASS_MONS + idx * 2 + 1, species)

    wram.write8(W_WATER_RATE, water_rate)
    if water_rate != 0:
        for idx, (lvl, species) in enumerate(water_mons):
            wram.write8(W_WATER_MONS + idx * 2, lvl)
            wram.write8(W_WATER_MONS + idx * 2 + 1, species)


def run_old_man_tutorial(wram: TracedGameBoyWRAM):
    """还原常磐市老人教学：把玩家姓名暂存到 0xD887 (wGrassRate/wGrassMons)，结束后未清空。"""
    tick_background_frame(wram)
    saved = wram.read_block(W_PLAYER_NAME, NAME_LENGTH)
    wram.write_block(W_GRASS_RATE, saved)
    wram.write_block(W_PLAYER_NAME, encode_name("OLD MAN"))
    tick_background_frame(wram)
    restored = wram.read_block(W_GRASS_RATE, NAME_LENGTH)
    wram.write_block(W_PLAYER_NAME, restored)


def trigger_cinnabar_east_shore_encounter(
    wram: TracedGameBoyWRAM, slot_index: int
) -> tuple[int, int]:
    """还原红莲镇东岸缺陷海岸瓦片：判定水面遇敌触发后，却错读了陆地遇敌表 wGrassMons！"""
    tick_background_frame(wram)
    rate = wram.read8(W_WATER_RATE)
    assert rate > 0, "需要非零遇敌率以进入遇敌槽位抽样"
    lvl = wram.read8(W_GRASS_MONS + slot_index * 2)
    species = wram.read8(W_GRASS_MONS + slot_index * 2 + 1)
    return lvl, species


if __name__ == "__main__":
    wram = TracedGameBoyWRAM()
    wram.write_block(W_PLAYER_NAME, encode_name("ASH"))

    # 先造访 1 号道路（写入正常草地遇敌表：Lv.3 波波、Lv.4 小拉达）
    route1_grass = [(3, 0x24), (4, 0xA5)] * 5
    load_map_wild_data(wram, grass_rate=25, grass_mons=route1_grass, water_rate=0, water_mons=[])

    # [阶段 A] 采集正常闲置背景噪音集合 (bg_reads, bg_writes)
    wram.start_trace()
    for _ in range(3):
        tick_background_frame(wram)
    bg_reads, bg_writes = wram.stop_trace()

    # [阶段 B] 在常磐市触发老人教学，记录全部写入地址 W_oldman
    wram.start_trace()
    run_old_man_tutorial(wram)
    _, oldman_writes = wram.stop_trace()

    # 立刻观察 0xD887..0xD891：此时刚被老人教学写入完整玩家姓名 "ASH"
    snap_after_oldman = wram.read_block(W_GRASS_RATE, NAME_LENGTH)
    print("[常磐市老人教学后 0xD887..0xD891 转储]", " ".join(f"{b:02X}" for b in snap_after_oldman))
    print("[按 Gen 1 自定义文本解码]             ", "".join(GEN1_DECODE.get(b, "?") for b in snap_after_oldman[:5]))

    # [阶段 C] 飞往红莲镇东岸（毗邻 20 号水路：grass_rate=0 -> 跳过覆写 wGrassMons；water_rate=5）
    cinnabar_water = [(30, 0x18)] * 10
    load_map_wild_data(wram, grass_rate=0, grass_mons=[], water_rate=5, water_mons=cinnabar_water)

    # 在东岸缺陷海岸瓦片冲浪触发遇敌（模拟抽中槽位 0 与槽位 1），记录读取地址 R_shore
    wram.start_trace()
    enc0 = trigger_cinnabar_east_shore_encounter(wram, slot_index=0)
    enc1 = trigger_cinnabar_east_shore_encounter(wram, slot_index=1)
    shore_reads, _ = wram.stop_trace()

    # [阶段 D] 集合交差运算：Candidates = (W_oldman ∩ R_shore) \ (R_bg ∪ W_bg)
    raw_intersection = oldman_writes & shore_reads
    candidates = sorted(raw_intersection - (bg_reads | bg_writes))

    print(f"\n老人教学写入地址总数 |W_oldman|   = {len(oldman_writes)}")
    print(f"东岸遇敌读取地址总数 |R_shore|    = {len(shore_reads)}")
    print(f"原始交集大小 |W ∩ R|             = {len(raw_intersection)}")
    print(f"滤除背景噪音后的精确候选地址数    = {len(candidates)}")
    print("精确候选地址列表:", [f"0x{a:04X}" for a in candidates])

    print("\n[视角切换：将残留姓名缓冲 0xD888..0xD88B 强行解释为 wGrassMons 遇敌表]")
    for slot_i, (lvl, sp) in enumerate([enc0, enc1]):
        sp_name = GEN1_SPECIES.get(sp, f"Unknown(0x{sp:02X})")
        print(f"  Slot {slot_i}: Level = 0x{lvl:02X} (Lv.{lvl}), Species = 0x{sp:02X} -> {sp_name}")
```

实测运行输出如下：

```text
[常磐市老人教学后 0xD887..0xD891 转储] 80 92 87 50 50 50 50 50 50 50 50
[按 Gen 1 自定义文本解码]              ASH<END><END>

老人教学写入地址总数 |W_oldman|   = 33
东岸遇敌读取地址总数 |R_shore|    = 16
原始交集大小 |W ∩ R|             = 15
滤除背景噪音后的精确候选地址数    = 4
精确候选地址列表: ['0xD888', '0xD889', '0xD88A', '0xD88B']

[视角切换：将残留姓名缓冲 0xD888..0xD88B 强行解释为 wGrassMons 遇敌表]
  Slot 0: Level = 0x92 (Lv.146), Species = 0x87 -> MissingNo. (空缺编号故障怪 #0x87)
  Slot 1: Level = 0x50 (Lv.80), Species = 0x50 -> MissingNo. (空缺编号故障怪 #0x50)
```

---

## 五、悬念衔接与软件安全工程启示（17:11）

在视频结尾（`17:11 - The item multiplication mystery remains`），LiveOverflow 刻意留下了一个诱人的悬念：我们已经通过动态内存轨迹交集彻底破译了 **MissingNo. 为什么会出现**，但最初那条都市传说的后半句——**为什么遇见 MissingNo. 还会导致背包第 6 格道具的数量瞬间增加 `128`（即二进制 `0x80` 最高位被置 `1`）？**——目前依然是个谜！这背后的图鉴标记位越界与精灵解码机理，将在后续第 6 课（*Why MissingNo Multiplies Items!*）彻底揭晓。

站在现代计算机安全课程与安全开发的蓝队防御视角，MissingNo. 绝不仅是一段怀旧趣闻，它几乎是一本浓缩版的**底层内存安全教科书**：

| 1996 年 MissingNo. 缺陷环节 | 现代软件安全对应漏洞类别 | 安全开发与蓝队加固方案 |
| :--- | :--- | :--- |
| `wGrassMons` 与 `wLinkEnemyTrainerName` 共享无标签 `UNION` | **类型混淆（Type Confusion / CWE-843）** | 避免无标签联合体跨生命周期复用；使用带判别标签（Tagged Union / Rust `enum`）的结构体，并在访问前强制校验当前状态标签 |
| 老人演示结束不清空备份区、进入城镇跳过覆写草地表 | **残留状态未清零（Stale Data / CWE-226 / CWE-908）** | 临时缓冲区使用完毕后立即显式清零（安全场景采用 `explicit_bzero` / `memset_s`）；切换上下文时始终重置全部状态字段而非依赖提前返回跳过 |
| 红莲镇东岸瓦片判定落在陆/水边界缝隙 | **状态机边界错位 / 越界查表（Boundary Mismatch）** | 对瓦片类型与查表索引执行**白名单显式枚举 + 默认安全兜底（Default Deny / Return None）**，并在遇到非法物种 ID 或越界等级时触发断言或安全回退 |

> [!TIP]
> **逆向视角衔接：把“自己改造工具”纳入你的常备兵器库**
> 本课最宝贵的经验甚至超越了宝可梦本身：**当现成调试器给的信息太吵或太慢时，不要死磕手工单步，而是花 15 分钟给开源模拟器/分析框架写一段专属的自动化追踪与过滤钩子！** 这种“用少量代码换取百倍信息信噪比”的思维，正是区分普通工具使用者与资深安全研究者的分水岭。

---

## 课后动手小练习

### 练习 1：预测任意主角姓名会在红莲镇东岸刷出什么宝可梦

假设某位玩家没有起名 `"ASH"`，而是起名 **`"RED"`**（缓冲区按 11 字节填充 `0x50`）。已知 Gen 1 编码中 `'A' = 0x80`（字母按 A–Z 连续递增），且在第一世代内部物种索引表中 `0x83`（十进制 131）对应 **超梦（Mewtwo）**。请推算出 `0xD887–0xD88B` 的 5 个十六进制字节值，并指出 **Slot 0 的等级（十进制）** 与 **遭遇物种**。

<details>
<summary>点击查看参考答案与解析</summary>

1. 先将 `"RED"` 编码为 Gen 1 字节序列（`'A' = 0x80`）：
   - `'R'` 是第 18 个字母（索引 17）：`0x80 + 17 = 0x91`
   - `'E'` 是第 5 个字母（索引 4）：`0x80 + 4 = 0x84`
   - `'D'` 是第 4 个字母（索引 3）：`0x80 + 3 = 0x83`
   - 尾部补齐终止符 `0x50`
2. 写入 `0xD887–0xD88B` 后的字节排布：
   - `0xD887`（`wGrassRate`）：`0x91`（进入无草地图后被重置）
   - `0xD888`（**Slot 0 Level**）：`0x84` → 十进制 **132 级（Lv.132）**
   - `0xD889`（**Slot 0 Species ID**）：**`0x83` → 超梦（Mewtwo）**！因此起名 `"RED"` 的玩家在红莲镇东岸可以直接遭遇 **Lv.132 的野生超梦**！
   - `0xD88A`（Slot 1 Level）：`0x50` → **Lv.80**
   - `0xD88B`（Slot 1 Species ID）：`0x50` → **MissingNo.（空缺编号故障怪 `#0x50`）**

</details>

### 练习 2：验证为什么“只在常磐市做完老人教学后去 1 号道路踩草地再飞红莲镇”无法触发 MissingNo.

结合 `missingno_trace_lab.py` 的代码逻辑思考：如果玩家做完老人教学后，**先步行走到 1 号道路（有草地，`grass_rate = 25`）**，随后再飞往红莲镇东岸冲浪，最终在东岸会遇到什么？为什么？

<details>
<summary>点击查看参考答案与解析</summary>

1. **实验结果**：在红莲镇东岸只会遇到 **1 号道路的普通野生宝可梦（Lv.3 波波、Lv.4 小拉达）**，完全不会出现 MissingNo.！
2. **代码根因**：
   - 踏入 1 号道路会触发 `load_map_wild_data(..., grass_rate=25, grass_mons=route1_grass)`；
   - 由于 `grass_rate != 0`，程序**不会**走 `jr z, .NoGrassData` 跳过分支，而是老老实实用 1 号道路的 20 字节合法遇敌表彻底覆写了 `0xD888–0xD89B`，把之前老人教学残留在内存里的 `"ASH"` 字节清洗得一干二净；
   - 随后直飞红莲镇虽然仍会因海岸线瓦片缺陷错读 `wGrassMons`，但此时里面存的已经是合法的 1 号道路数据。这也正是原视频 `02:57` 章节所展示的“红莲镇东岸会复用上一个有草地区域的遇敌表”现象！

</details>

### 练习 3：从防御性编码视角亲手修复 `missingno_trace_lab.py` 中的缺陷

在 `missingno_trace_lab.py` 中，至少存在两处独立可修复的安全缺陷（老人教学的 `UNION` 复用未清零 + `load_map_wild_data` 遇敌率为 0 时未清空旧表）。请写出最稳妥的**纵深防御（Defense in Depth）**修复补丁代码，使得即使东岸海岸线地图数据一时来不及修改，也不会发生玩家姓名泄露为故障怪的类型混淆。

<details>
<summary>点击查看参考答案与解析</summary>

在软件工程安全实践中，应当采用**多层独立防御**，不把所有希望押在单一检查点上：

```python
# 修复 1：为老人教学分配独立临时缓冲（消除 UNION 类型混淆），并在恢复后显式清零
W_OLDMAN_BACKUP = 0xD900  # 独立隔离地址，与 wGrassMons 彻底解耦

def run_old_man_tutorial_safe(wram: TracedGameBoyWRAM):
    saved = wram.read_block(W_PLAYER_NAME, NAME_LENGTH)
    wram.write_block(W_OLDMAN_BACKUP, saved)
    wram.write_block(W_PLAYER_NAME, encode_name("OLD MAN"))
    restored = wram.read_block(W_OLDMAN_BACKUP, NAME_LENGTH)
    wram.write_block(W_PLAYER_NAME, restored)
    # 关键：生命周期结束后立即清零临时缓冲区，杜绝残留状态 (CWE-226)
    wram.write_block(W_OLDMAN_BACKUP, bytes(NAME_LENGTH))


# 修复 2：进入无草地地图 (grass_rate == 0) 时强制清空 wGrassMons，杜绝 Stale Data
def load_map_wild_data_safe(wram, grass_rate, grass_mons, water_rate, water_mons):
    wram.write8(W_GRASS_RATE, grass_rate)
    if grass_rate == 0:
        wram.write_block(W_GRASS_MONS, bytes(20))  # 显式归零 10 组槽位！
    else:
        for idx, (lvl, species) in enumerate(grass_mons):
            wram.write8(W_GRASS_MONS + idx * 2, lvl)
            wram.write8(W_GRASS_MONS + idx * 2 + 1, species)
```

此外，在 `trigger_cinnabar_east_shore_encounter` 中还应额外检查：遇到 `species == 0x00` 或非法索引槽位、或者 `wGrassRate == 0` 时直接返回无遇敌，形成完整的三道纵深防线。

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[用 Ghidra 逆向分析并给 Game Boy ROM 打补丁](./03-how-to-reverse-engineer-and-patch-a-game-boy-rom.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[深入拆解《宝可梦》梦幻 Bug：状态机竞态、WRAM 复用与类型混淆逆向](./05-exploring-the-mew-glitch.md)

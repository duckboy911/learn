# 硬件逆向的法律边界、Content ID 机制与洁净室合规发布（Hacking the ████████® ████ & █████™）

> 📍 **当前位置**：[首页](../../../README.md) › [🧭 通关向导](../../../LEARNING-PATH.md) › [阶段 5](../../README.md) › [方向目录](../README.md) › [5.5.3 Game & Watch 芯片固件提取（5 集）](./README.md) › 第 5 / 5 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [阶段 5：细分方向进阶（6 大方向全深度展开）](../../README.md) |
> | **所属课程** | [5.5.3 stacksmashing — Game & Watch Hacking](./README.md)（第 5 / 5 课 · 课程收官） |
> | **原视频 / 课程直达** | [YouTube: Hacking the ████████® ████ & █████™](https://www.youtube.com/watch?v=sVkFGajsnW8&list=PLniOzp3l9V83WFWeg_FJHy-_tKdDhnUX8&index=5)（作者：stacksmashing） |
> | **时长 / 章节范围** | 2:08（系列收官说明：回顾任天堂版权主张争议、视频通过合理使用申诉恢复上线，以及 EFF《Unfiltered》报告与 Gizmodo 报道延伸阅读） |
> | **前置知识** | 本课程第 1–4 课（STM32H7B0 硬件拆解、SWD 调试、开源自制固件与本地备份流程）及基础 Python 3 语法 |
> | **资料溯源与严谨度标注** | 基于本集原视频元数据、简介引用文献（Gizmodo 报道与 EFF《Unfiltered》报告）与对应核心逆向合规技术原理编写，原样本逐帧细节与偏移请对照原视频；本文采用大学计算机安全教育与蓝队合规研发视角，不提供任何受版权保护固件、游戏 ROM 或未授权绕过工具，文中本地 Python 实验均已实测验证 |

## 本节学习目标

学完本课后，你将能够：

1. 准确理解硬件逆向研究成果公开发布时面临的知识产权与平台治理风险，复盘本课“黑条标题”事件背后**人工版权主张（Manual Copyright Claim）**、**Content ID** 与 **合理使用（Fair Use）** 的核心博弈。
2. 从算法原理层面区分**加密哈希（SHA-256）**与**感知指纹（dHash / 视听指纹）**的本质差异，用 Python 亲手复现感知指纹匹配实验，看懂自动化版权识别系统为何无法理解教育与研究语境。
3. 掌握**洁净室逆向工程（Clean-Room Reverse Engineering）**的标准隔离流程，能够区分合法硬件互操作研究与非法分发受版权保护固件/ROM/密钥之间的红线。
4. 能够独立编写并运行**发布前合规审计脚本**（二进制后缀拦截 + 香农熵检测 + 敏感标记扫描）以及**零版权资产差分补丁（Delta Patch）**工具，建立安全的开源硬件逆向发布习惯。

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **Content ID** | YouTube 自动化内容版权识别系统 | 依靠音视频指纹数据库自动扫描上传视频并执行拦截、分成或跟踪的系统，但缺乏对法律语境的语义判断能力 |
| **Manual Copyright Claim** | 人工版权主张 | 版权方工作人员手动定位视频时间戳并发起的版权投诉，常见于厂商针对特定敏感技术视频的定向施压 |
| **Fair Use** | 合理使用 | 美国版权法（17 U.S.C. §107）中的重要抗辩原则，允许在教育、评论、新闻报道与学术研究等转换性用途中有限引用受保护作品 |
| **Chilling Effect** | 寒蝉效应 | EFF 报告反复强调的现象：高昂的申诉风险与自动封禁机制会迫使独立研究者自我审查，放弃本属合法的科普与披露 |
| **DMCA §1201** | 美国《数字千年版权法》反规避条款 | 原则上禁止规避技术保护措施（TPM），但同时包含面向互操作性（§1201(f)）与善意安全测试（§1201(j)）的法定豁免 |
| **Interoperability** | 互操作性 | 让用户独立开发的开源软件（如自制固件 Homebrew）能够在用户合法购买的硬件平台上协同运行的技术目标 |
| **Clean-Room Reverse Engineering** | 洁净室逆向工程 | 将“逆向分析并撰写纯技术规格书”与“零接触原代码独立编码实现”拆分为两道隔离团队的合规研发范式 |
| **Perceptual Hashing (dHash / pHash)** | 感知哈希 / 视觉指纹 | 提取图像亮度梯度或频域结构特征的紧凑指纹，对缩放、压缩与轻微调色具备鲁棒性，用于相似媒体检索 |
| **Cryptographic Hash (SHA-256)** | 密码学加密哈希 | 具备强雪崩效应与抗碰撞性的摘要算法，哪怕输入翻转 1 比特也会导致输出完全剧变，常用于固件完整性校验 |
| **Hamming Distance** | 汉明距离 | 两个等长二进制串在对应位置上比特值不同的个数，是衡量感知指纹相似度的核心数值指标 |
| **Delta Patch (Binary Diff)** | 差分补丁 / 二进制差异包 | 仅记录目标文件相对于基础文件的修改偏移与新字节，不包含原厂受保护主体内容，是开源社区合规分发修改的标准方式 |
| **Shannon Entropy** | 香农熵 | 衡量字节流信息随机度的指标（0–8 bits/byte），在发布前合规审计中可快速揪出误提交的高熵加密固件或密钥块 |

---

## 一、为什么标题被涂满黑条？从“Game & Watch 版权申诉事件”看逆向发表风险

在学完本系列前四课（硬件拆解与 SWD 接入、在 STM32H7B0 上移植 DOOM、构建开源自制软件生态、安全备份片上与外置 Flash 固件）后，许多初学者都会惊讶地发现：整个播放列表的收官第 5 课不仅只有短短 **2 分 08 秒**，而且视频标题竟然变成了满屏黑色马赛克——`Hacking the ████████® ████ & █████™`。

这并不是视频编码故障，而是硬件逆向社区历史上一次极具代表性的**“逆向科普 vs 版权主张”真实案例**。根据原视频元数据以及简介中引用的权威媒体报道（Gizmodo 专题报道）与电子前哨基金会（EFF）研究报告，事件脉络非常清晰：

1. **起因**：2020 年底至 2021 年初，作者 `stacksmashing`（Thomas Roth）陆续发布了拆解并研究 35 周年纪念版 Game & Watch 掌机的系列技术视频。他在整个研究过程中相当克制——专注于硬件电路、MCU 调试接口、开源自制系统移植与技术原理科普，并未分发原厂固件或盗版游戏 ROM。
2. **定向版权主张**：然而在 2021 年 1 月，任天堂针对其频道中多支 Game & Watch 硬件改造视频发起了**人工版权主张（Manual Copyright Claim）**。耐人寻味的是，版权主张指向的并非“拆机教程”或“STM32 逆向代码”本身，而是视频里一闪而过的**原厂内置游戏演示画面**（尽管全网无数常规开箱与评测视频都在展示完全相同的游戏画面，却未遭同等对待）。
3. **讽刺抗议与申诉胜利**：作者用黑色方块遮挡标题以讽刺这种针对技术研究者的选择性版权施压，同时在视频简介中推荐了 EFF 的重量级报告 *《Unfiltered: How YouTube's Content ID Discourages Fair Use and Dictates What We See Online》* 以及相关深度剖析视频（原简介所附 YouTube 链接 `AKtaFU2ky9E`）。随后作者依据**合理使用（Fair Use）**原则发起正式申诉，最终在简介开头写下振奋人心的更新：
   > *"The dispute was successful and the videos are back! Awesome!"*（申诉成功，视频都回来了！）

整个事件折射出硬件与固件逆向工程师从“实验室研究”走向“公开发表”时必须跨越的真实治理流程：

```mermaid
flowchart TD
    A["硬件逆向研究与开源成果整理"] --> B["发布前合规脱敏自检"]
    B --> C{"是否包含受版权保护素材或原厂固件？"}
    C -- "是：含原厂画面、ROM 或密钥" --> D["剥离原厂资产：改用原创图案与洁净差分补丁"]
    D --> B
    C -- "否：纯原创代码与技术科普" --> E["公开发布至 GitHub 与技术视频平台"]
    E --> F{"是否遭遇 Content ID 或人工版权主张？"}
    F -- "否" --> G["正常公开传播与社区协作"]
    F -- "是：误伤教育与研究内容" --> H["留存创作记录并基于合理使用 Fair Use 提起申诉"]
    H --> I{"申诉与平台复核结果"}
    I -- "申诉成功" --> G
    I -- "仍存争议" --> J["二次脱敏替换争议画面或寻求专业法律援助"]
```

> [!TIP]
> **逆向视角衔接：为什么厂商常常绕开“逆向技术本身”，转而用版权/商标画面发起投诉？**
> 在欧美等主要司法辖区的判例与法规框架下，购买合法实体硬件后对其开展互操作性研究（如分析 PCB、读取自己设备的总线信号、编写完全原创的开源固件）往往拥有较强的法律抗辩空间。相比之下，**视频中顺手录进去的几秒钟官方游戏画面、背景音乐、角色精灵图或商标 Logo** 却属于板上钉钉的受版权/商标保护视听作品，且能瞬间接入 YouTube Content ID 这类低成本自动化执法管道。对逆向工程师而言，理解这种“技术归技术、视听/二进制资产归版权”的边界，是避免无妄之灾的第一堂必修课。

---

## 二、算法透视：Content ID 背后的感知指纹与 SHA-256 的本质差异

原视频简介特意附上了 EFF 的 *《Unfiltered》* 报告，核心矛头直指 YouTube **Content ID** 等自动化版权过滤系统。作为逆向工程师，我们不能停留在情绪化的讨论上，而要从计算机科学底层问一句：

**“为什么我只是用相机对着掌机屏幕斜拍了 3 秒画面、叠加了示波器窗口并经过 H.264 有损压制，自动化系统依然能精准识别出它是某款经典游戏？而与此同时，系统为何彻底看不懂这是一堂技术科普课？”**

答案就藏在**密码学哈希（Cryptographic Hash）**与**感知指纹（Perceptual Fingerprint / Perceptual Hash）**的根本算法分歧中：

| 对比维度 | 密码学哈希（如 SHA-256） | 感知哈希 / 音视频指纹（如 dHash / pHash / 声学指纹） |
| :--- | :--- | :--- |
| **核心设计目标** | 检测哪怕 **1 比特** 的微小篡改（强抗碰撞与雪崩效应） | 忽略压制、缩放、亮度变化、轻微裁剪，捕获“人眼/人耳觉得像”的宏观特征 |
| **单像素改动影响** | 输出 256 比特中约 50% 发生随机翻转，完全面目全非 | 绝大多数相邻亮度梯度或频域主成分保持不变，指纹几乎一致 |
| **匹配判定方式** | 严格相等（`hash_a == hash_b`） | 计算**汉明距离（Hamming Distance）**或向量相似度，低于阈值即告警 |
| **语境理解能力** | 无（仅验证字节一致性） | **无**（只能算几何/声学距离，无法分辨“教学评论 Fair Use”与“整片盗版搬运”） |
| **逆向工程常见用途** | 第 4 课中校验本地备份固件是否完整无损 | 除版权识别外，同类模糊哈希（`ssdeep`、`TLSH`）广泛用于**恶意样本聚类**与**固件开源组件同源检测** |

### 本地可复现实验 1：用 Python 直观对比 SHA-256 与 64 位感知指纹（dHash）

为了让你从代码层面吃透自动化内容识别的“能与不能”，下面我们用纯 Python 3 标准库构造一个极简、完全无害的 `8×9` 灰度帧实验：对比**原始参考画面**、**模拟翻拍压制后的画面（整体亮度偏移 + 单像素噪点）**以及**完全独立的开源自制软件画面**。

将以下代码保存为 `/tmp/perceptual_vs_crypto_hash.py` 运行（实验完毕请删除临时文件）：

```python
import hashlib


def render_ascii(grid):
    """将 8x9 灰度矩阵以简易字符画打印，便于直观观察图像内容"""
    palette = " .:-=+*#%@"
    lines = []
    for row in grid:
        line = "".join(
            palette[min(val * len(palette) // 256, len(palette) - 1)] for val in row
        )
        lines.append("  " + line)
    return "\n".join(lines)


def compute_dhash(grid):
    """
    计算 64 位简化差异感知哈希 (dHash)：
    对 8 行 x 9 列灰度图，逐行比较相邻像素 brightness[x] > brightness[x+1]，
    生成 8 * 8 = 64 比特指纹，对整体亮度偏移与轻微压缩噪声具有强鲁棒性。
    """
    bits = 0
    for row in grid:
        for col in range(8):
            bits <<= 1
            if row[col] > row[col + 1]:
                bits |= 1
    return bits


def hamming_distance(a, b):
    """计算两个整数二进制表示之间的汉明距离（不同比特位数）"""
    return (a ^ b).bit_count()


def sha256_grid(grid):
    """计算矩阵原始字节流的 SHA-256 加密哈希"""
    raw = bytes(val for row in grid for val in row)
    return hashlib.sha256(raw).hexdigest()


# 1. 原始参考画面（无害自绘 8x9 教学斜向渐变菱形图案）
frame_ref = [
    [ 20,  40,  70, 120, 210, 120,  70,  40,  20],
    [ 30,  60, 110, 180, 230, 180, 110,  60,  30],
    [ 50, 100, 170, 220, 240, 220, 170, 100,  50],
    [ 80, 150, 210, 240, 250, 240, 210, 150,  80],
    [ 80, 150, 210, 240, 250, 240, 210, 150,  80],
    [ 50, 100, 170, 220, 240, 220, 170, 100,  50],
    [ 30,  60, 110, 180, 230, 180, 110,  60,  30],
    [ 20,  40,  70, 120, 210, 120,  70,  40,  20],
]

# 2. 模拟手机翻拍/视频压制后的画面：整体亮度 -12 且局部 1 像素轻微扰动
frame_captured = [[max(0, val - 12) for val in row] for row in frame_ref]
frame_captured[0][0] = 35  # 仅扰动左上角单像素

# 3. 完全独立的原创自制软件画面（横向条纹与阶梯）
frame_homebrew = [
    [220, 200, 180, 160, 140, 120, 100,  80,  60],
    [ 40,  60,  80, 100, 120, 140, 160, 180, 200],
    [220, 200, 180, 160, 140, 120, 100,  80,  60],
    [ 40,  60,  80, 100, 120, 140, 160, 180, 200],
    [220, 200, 180, 160, 140, 120, 100,  80,  60],
    [ 40,  60,  80, 100, 120, 140, 160, 180, 200],
    [220, 200, 180, 160, 140, 120, 100,  80,  60],
    [ 40,  60,  80, 100, 120, 140, 160, 180, 200],
]

ref_sha = sha256_grid(frame_ref)
ref_dhash = compute_dhash(frame_ref)

print("=== 原始参考画面 (8x9 字符预览) ===")
print(render_ascii(frame_ref))
print(f"SHA-256 : {ref_sha[:24]}...")
print(f"dHash   : 0x{ref_dhash:016x}\n")

THRESHOLD = 5  # 典型感知匹配阈值：64 位中不超过 5 位差异即判定命中
for label, grid in [
    ("翻拍/压缩画中画样本", frame_captured),
    ("独立原创自制界面样本", frame_homebrew),
]:
    cur_sha = sha256_grid(grid)
    cur_dhash = compute_dhash(grid)
    dist = hamming_distance(ref_dhash, cur_dhash)
    verdict = (
        "TRIGGER_MATCH (自动命中，无法区分 Fair Use 语境!)"
        if dist <= THRESHOLD
        else "NO_MATCH (判定为独立视觉内容)"
    )
    print(f"--- 对比对象: {label} ---")
    print(f"  SHA-256 完全一致? : {cur_sha == ref_sha} ({cur_sha[:24]}...)")
    print(f"  dHash 值          : 0x{cur_dhash:016x}")
    print(f"  dHash 汉明距离    : {dist} / 64 位 (阈值 <= {THRESHOLD})")
    print(f"  自动化系统判定    : {verdict}\n")
```

本地 Python 3 实测输出如下：

```text
=== 原始参考画面 (8x9 字符预览) ===
   .:=%=:. 
  .:=#%#=:.
  .-*%@%*-.
  -+%@@@%+-
  -+%@@@%+-
  .-*%@%*-.
  .:=#%#=:.
   .:=%=:. 
SHA-256 : 1c1880f4da9ada25dcedcdad...
dHash   : 0x0f0f0f0f0f0f0f0f

--- 对比对象: 翻拍/压缩画中画样本 ---
  SHA-256 完全一致? : False (ccd6e96fa9f32f067e4c384d...)
  dHash 值          : 0x8f0f0f0f0f0f0f0f
  dHash 汉明距离    : 1 / 64 位 (阈值 <= 5)
  自动化系统判定    : TRIGGER_MATCH (自动命中，无法区分 Fair Use 语境!)

--- 对比对象: 独立原创自制界面样本 ---
  SHA-256 完全一致? : False (d841515f9605a877bf32d080...)
  dHash 值          : 0xff00ff00ff00ff00
  dHash 汉明距离    : 32 / 64 位 (阈值 <= 5)
  自动化系统判定    : NO_MATCH (判定为独立视觉内容)
```

这组实测结果把 EFF《Unfiltered》报告的核心论点揭示得淋漓尽致：
- 当原始画面经过整体亮度下降和单像素扰动后，**SHA-256 彻底改变**，但 **dHash 的 64 比特中仅仅翻转了 1 比特**（`0x0f0f...` → `0x8f0f...`，汉明距离为 `1`），立刻触发自动匹配。
- 更关键的是，判定规则只是一行冷冰冰的 `dist <= THRESHOLD`。无论这段画面是在做盗版直播，还是硬件工程师在解说 STM32 显存刷新时序（典型的转换性教育用途），指纹引擎给出的结果都是同一个冰冷的 `TRIGGER_MATCH`！而一旦换成完全原创的自制图形界面，汉明距离立刻跃升至 `32 / 64`（随机无关水平），天然免受指纹误伤。

> [!TIP]
> **逆向视角衔接：模糊哈希在蓝队固件分析中的正向复用**
> 感知指纹的核心思想——“忽略细微扰动，捕获结构相似度”——在二进制安全领域同样大放异彩。例如在海量 IoT 固件漏洞排查中，厂商稍微升级编译器版本或修改两行日志，就会让固件二进制的 SHA-256 彻底变化；蓝队分析人员正是借助 `TLSH`、`ssdeep` 以及控制流图（CFG）同构比对（如 BinDiff），才能在数千款路由器固件中瞬间锁定仍包含旧版漏洞函数或第三方库的同源目标。

---

## 三、洁净室逆向工程（Clean-Room RE）与合规开源发布架构

除了视频展示的画面版权问题，硬件与固件逆向工程师在 GitHub 上公开代码仓库时，还面临一道更致命的法律红线：**二进制资产与专有代码污染**。

> 注：本节为计算机安全工程合规科普，不构成任何司法辖区的正式法律意见；从事商业或公开漏洞披露前请结合当地法规（如中国《著作权法》《网络安全法》及美国 DMCA 等）进行专业评估。

### 1. 洁净室（Clean-Room / Chinese Wall）隔离工程模型

历史上从 Compaq 合法兼容 IBM PC BIOS，到现代众多开源硬件驱动、模拟器与掌机自制固件（如 Game & Watch 社区的 `retro-go` 生态），业界公认最稳妥的合规研发范式就是**洁净室逆向工程**：

```text
+----------------------------------+        +-----------------------------------+
|      分析组 (Dirty / Spec Team)   |        |     实现组 (Clean / Dev Team)      |
|----------------------------------|        |-----------------------------------|
| 1. 对合法购买的设备开展静态/动态分析 |        | 1. 严禁接触任何原厂固件/反编译伪代码 |
| 2. 梳理引脚定义、外设寄存器与通信协议 |        | 2. 仅依据脱敏后的技术规格书独立编码   |
| 3. 产出纯文字/时序图《接口规格说明书》|        | 3. 编写完全原创的开源驱动与自制固件   |
+----------------+-----------------+        +-----------------+-----------------+
                 |                                            ^
                 v                                            |
        +-----------------------------------------------------+--------+
        |           合规审计网关 (Compliance & Sanitization Gate)        |
        |  - 审查规格书不含原厂反汇编代码、专有字符串、密钥或二进制数据块   |
        |  - 审查 Git 提交不含 .bin/.rom 转储镜像与受版权保护媒体素材      |
        +--------------------------------------------------------------+
```

对照 Game & Watch 开源社区的实际运作，你会立刻看懂前四课中所有社区工具为何都如此克制且巧妙：
1. **固件备份只留在用户本地**：第 4 课介绍的社区备份工具仅包含开源 OpenOCD 脚本与操作指引，由合法拥有机器的用户在自己电脑上执行本地备份，**社区仓库绝不托管任何 `.bin` 官方固件转储**。
2. **代码仓库零原厂资产**：无论是 `retro-go` 还是自制引导程序，全部由开源贡献者基于公开的 STM32H7B0 官方数据手册（Reference Manual）与洁净硬件接口说明从零编写，图形菜单、图标与字体均采用开源或原创素材。
3. **如需对既有镜像打补丁，只分发“差分补丁（Delta Patch）”**：只记录修改位置的偏移、新字节以及本地基础文件的 SHA-256 校验值，补丁文件本身不包含原厂受保护代码主体。

### 本地可复现实验 2：开源逆向仓库发布前合规扫描与洁净差分补丁

在把自己的硬件逆向学习笔记或开源工具 `git push` 到 GitHub 之前，养成运行自动化合规检查的习惯能帮你规避 99% 的意外泄露事故。下面这份纯 Python 3 脚本模拟了一套轻量级**发布前合规审计器 + 洁净差分补丁工作流**：
- **实验 A（发布前合规审计）**：自动扫描目录中误混入的受限二进制后缀（`.bin`/`.rom`/`.elf` 等）、香农熵超过 `7.2 bits/byte` 的高熵加密/压缩固件块，以及残留的疑似专有密钥文本；
- **实验 B（洁净差分补丁）**：用一段 64 字节无害合成教学镜像演示如何仅分发 **1 字节** 的洁净 JSON 差分补丁（零包含原始未修改内容），并在终端本地完成双 SHA-256 校验还原。

将以下代码保存为 `/tmp/clean_room_audit_and_patch.py` 运行（运行后请及时清理 `/tmp`）：

```python
import hashlib
import json
import math
import os
import tempfile
from collections import Counter

# 常见容易误传的固件/ROM 后缀黑名单
BLOCKED_EXTENSIONS = {".bin", ".rom", ".nes", ".gb", ".gbc", ".gba", ".elf", ".hex", ".key"}
# 模拟需要阻断的敏感字段关键字（仅用于本地教学扫描示范）
FORBIDDEN_MARKERS = [b"BEGIN PRIVATE KEY", b"PROPRIETARY_AES_KEY"]
ENTROPY_THRESHOLD = 7.2  # bits/byte，加密或压缩固件镜像通常接近 7.5~8.0


def shannon_entropy(data: bytes) -> float:
    """计算字节流香农熵（范围 0.0 ~ 8.0 bits/byte）"""
    if not data:
        return 0.0
    counts = Counter(data)
    total = len(data)
    return -sum((c / total) * math.log2(c / total) for c in counts.values())


def audit_release_directory(root_dir: str) -> list[dict]:
    """扫描待发布开源仓库目录，识别误提交的固件镜像、高熵密文与疑似密钥"""
    findings = []
    for dirpath, _, filenames in os.walk(root_dir):
        for name in sorted(filenames):
            full_path = os.path.join(dirpath, name)
            rel_path = os.path.relpath(full_path, root_dir)
            _, ext = os.path.splitext(name.lower())
            with open(full_path, "rb") as f:
                data = f.read()

            reasons = []
            # 规则 1：检查敏感二进制后缀
            if ext in BLOCKED_EXTENSIONS:
                reasons.append(f"受限二进制/密钥后缀 ({ext})")

            # 规则 2：计算香农熵，捕获未声明的加密/压缩原始转储块
            ent = shannon_entropy(data)
            if len(data) >= 256 and ent >= ENTROPY_THRESHOLD:
                reasons.append(f"高熵二进制载荷 (H={ent:.2f} >= {ENTROPY_THRESHOLD})")

            # 规则 3：检查敏感明文标记
            for marker in FORBIDDEN_MARKERS:
                if marker in data:
                    reasons.append(f"命中敏感关键字 ({marker.decode('ascii')})")

            findings.append(
                {
                    "file": rel_path,
                    "size": len(data),
                    "entropy": round(ent, 2),
                    "status": "BLOCK" if reasons else "PASS",
                    "reasons": reasons,
                }
            )
    return findings


def create_clean_patch(base_data: bytes, target_data: bytes) -> dict:
    """
    生成洁净差分补丁：仅记录与原镜像存在差异的偏移与新字节，
    绝不包含未修改的原厂受版权保护字节内容。
    """
    assert len(base_data) == len(target_data), "教学示例要求镜像等长"
    hunks = []
    i = 0
    while i < len(base_data):
        if base_data[i] != target_data[i]:
            start = i
            while i < len(base_data) and base_data[i] != target_data[i]:
                i += 1
            hunks.append(
                {
                    "offset": f"0x{start:04x}",
                    "length": i - start,
                    "new_hex": target_data[start:i].hex(),
                }
            )
        else:
            i += 1

    return {
        "format": "clean-room-delta-v1",
        "base_sha256": hashlib.sha256(base_data).hexdigest(),
        "target_sha256": hashlib.sha256(target_data).hexdigest(),
        "hunks": hunks,
    }


def apply_clean_patch(local_base: bytes, patch: dict) -> bytes:
    """设备所有者在本地对合法备份应用补丁，并执行前后双哈希完整性校验"""
    actual_base_hash = hashlib.sha256(local_base).hexdigest()
    if actual_base_hash != patch["base_sha256"]:
        raise ValueError("本地基础镜像哈希不匹配，拒绝应用补丁！")

    buf = bytearray(local_base)
    for h in patch["hunks"]:
        off = int(h["offset"], 16)
        new_bytes = bytes.fromhex(h["new_hex"])
        buf[off : off + h["length"]] = new_bytes

    result = bytes(buf)
    if hashlib.sha256(result).hexdigest() != patch["target_sha256"]:
        raise ValueError("补丁后输出镜像校验失败！")
    return result


with tempfile.TemporaryDirectory() as tmpdir:
    # 构造模拟仓库：2 个合规开源文件 + 2 个误提交的违规文件
    with open(os.path.join(tmpdir, "README.md"), "w", encoding="utf-8") as f:
        f.write("# Open-Source Hardware Backup Guide\nClean-room docs only.\n")
    with open(os.path.join(tmpdir, "backup_tool.py"), "w", encoding="utf-8") as f:
        f.write("print('User-side local backup helper')\n")
    # 模拟误提交的高熵加密固件转储（用确定性伪随机字节模拟，无任何真实专有数据）
    high_entropy_blob = bytes((i * 131 + 17) & 0xFF for i in range(512))
    with open(os.path.join(tmpdir, "stock_flash_dump.bin"), "wb") as f:
        f.write(high_entropy_blob)
    with open(os.path.join(tmpdir, "debug_notes.txt"), "wb") as f:
        f.write(b"Temporary note: PROPRIETARY_AES_KEY=0011223344556677\n")

    print("=== [实验 A] 发布前合规审计结果 ===")
    for item in audit_release_directory(tmpdir):
        reason_str = " ; ".join(item["reasons"]) if item["reasons"] else "合规，可公开提交"
        print(
            f"[{item['status']:5s}] {item['file']:22s} | "
            f"{item['size']:4d}B | H={item['entropy']:4.2f} | {reason_str}"
        )

    print("\n=== [实验 B] 洁净室差分补丁分发示范 ===")
    # 合成无害教学“本地基础镜像”（64 字节）
    local_backup = b"DEMO_BOOT_HEADER_v1.0_PADDING_0000000000000000000000000000000000"
    # 仅修改版本号区域（v1.0 -> v2.0）模拟启用开源自制菜单配置
    desired_target = b"DEMO_BOOT_HEADER_v2.0_PADDING_0000000000000000000000000000000000"

    patch_doc = create_clean_patch(local_backup, desired_target)
    print("可公开分发的洁净补丁 JSON（零包含原始镜像主体）：")
    print(json.dumps(patch_doc, indent=2))

    # 模拟终端用户在本地使用自己备份的基础镜像还原目标文件
    rebuilt = apply_clean_patch(local_backup, patch_doc)
    print(f"本地补丁还原与双哈希校验成功? : {rebuilt == desired_target}")
    print(
        f"原镜像长度: {len(local_backup)}B | "
        f"补丁有效载荷仅含: {sum(h['length'] for h in patch_doc['hunks'])}B"
    )
```

本地 Python 3 实测输出如下：

```text
=== [实验 A] 发布前合规审计结果 ===
[PASS ] README.md              |   58B | H=4.45 | 合规，可公开提交
[PASS ] backup_tool.py         |   39B | H=4.34 | 合规，可公开提交
[BLOCK] debug_notes.txt        |   53B | H=4.91 | 命中敏感关键字 (PROPRIETARY_AES_KEY)
[BLOCK] stock_flash_dump.bin   |  512B | H=8.00 | 受限二进制/密钥后缀 (.bin) ; 高熵二进制载荷 (H=8.00 >= 7.2)

=== [实验 B] 洁净室差分补丁分发示范 ===
可公开分发的洁净补丁 JSON（零包含原始镜像主体）：
{
  "format": "clean-room-delta-v1",
  "base_sha256": "e6d9051027a5901118cc71ac5989067557f2d0c5c14ff3586cb49ba212a4ee41",
  "target_sha256": "810cab827862da4abec8cf352d263a58da338a935a01fba15011ff6a18511030",
  "hunks": [
    {
      "offset": "0x0012",
      "length": 1,
      "new_hex": "32"
    }
  ]
}
本地补丁还原与双哈希校验成功? : True
原镜像长度: 64B | 补丁有效载荷仅含: 1B
```

> [!WARNING]
> **常见坑点与合规红线：初学者最容易踩中的三大“版权/泄露暗礁”**
> 1. **误把备份固件推上公开仓库再“删文件补救”**：在 Git 中执行 `git rm stock_flash_dump.bin && git commit` **并不会删除历史提交里的二进制对象**，任何人仍可通过 `git log -p` 或旧 commit hash 完整还原！一旦误推送，必须立即重写历史（如 `git filter-repo`）并在必要时联系平台清理缓存，更治本的做法是在项目初始化第一天就配置严格的 `.gitignore` 与 `pre-commit` 钩子。
> 2. **在演示视频/技术博客里无意收录原厂游戏画面与 BGM**：即便你的核心内容是纯硬核的硬件分析，顺手播放 10 秒官方配乐或过场动画也极易被 Content ID 或人工巡查精准命中。最佳实践是始终使用**原创开源测试画面**（如彩条测试图、棋盘格、自制 Homebrew 菜单或无版权开源游戏如 Freedoom）。
> 3. **混淆“合法安全研究”与“公开售卖/分发盗版绕过工具”**：在自己合法拥有的硬件上学习嵌入式安全、协助披露漏洞或编写开源互操作自制软件，与批量制作传播以盗版营利为目的的破解芯片/密钥包有着本质的法律界限，务必严守研究伦理与当地法律法规。

---

## 四、课程收官复盘：5.5.3 Game & Watch 硬件逆向全链路知识地图

走到这里，你已经完整学完了 `5.5.3 stacksmashing — Game & Watch Hacking` 的全部 5 课！回头俯瞰整套系列，你会发现这 5 集恰好构成了一套从**物理硬件层 → 嵌入式系统层 → 自制生态层 → 安全备份层 → 法律合规层**的完美闭环：

```text
+-------------------------------------------------------------------------+
| 第 5 课：法律边界与洁净室合规（Content ID / Fair Use / 零版权发布审计）      |
+-------------------------------------------------------------------------+
| 第 4 课：本地固件备份与社区协作（安全转储内部/外部 Flash、完整性校验）       |
+-------------------------------------------------------------------------+
| 第 3 课：开源自制生态构建（Homebrew Loader、双系统与外置存储管理）          |
+-------------------------------------------------------------------------+
| 第 2 课：受限资源嵌入式移植（DOOM 裁剪、压缩资产与 LCD 显存管线优化）        |
+-------------------------------------------------------------------------+
| 第 1 课：硬件拆解与调试接口定位（STM32H7B0 MCU、QSPI Flash、SWD 接入）      |
+-------------------------------------------------------------------------+
```

| 课节 | 核心工程问题 | 本系列沉淀的可迁移逆向能力 |
| :---: | :--- | :--- |
| **01** | 如何认识一款全新闭源掌机的硬件平台？ | PCB 芯片识读、公开数据手册检索、SWD 两线调试探针接入与内存映射建立 |
| **02** | 如何在极小 Flash 与 SRAM 下跑起复杂程序？ | 嵌入式内存预算规划、静态资源压缩与帧缓冲（Framebuffer）外设驱动分析 |
| **03** | 如何让单次实验演进为可持续的自制软件平台？ | 引导加载（Bootloader）设计、文件系统与开源工具链（ARM GCC / OpenOCD）整合 |
| **04** | 如何在不损坏原厂状态的前提下备份受保护固件？ | MCU 读取保护机制认知、安全本地备份流程与哈希完整性验证 |
| **05** | 如何合法、体面且安全地向全球分享逆向成果？ | 感知指纹与版权机制理解、Fair Use 意识、洁净室规范与发布前自动化脱敏审计 |

> [!TIP]
> **下一步进阶建议**：完成本课程后，你已经具备了现代 ARM Cortex-M 嵌入式硬件逆向与合规研究的完整视野。接下来可以前往下一专题 [5.5.4 stacksmashing — WannaCry 蓝队逆向分析](../04-stacksmashing-wannacry/README.md)，或者回顾 [5.5.1 Embedded & IoT Hacking](../01-stacksmashing-embedded-iot/README.md) 巩固 Ghidra 裸机固件静态分析与故障注入防御知识！

---

## 课后动手小练习

### 练习 1：手工推演感知哈希（dHash）为何对整体调暗“免疫”

在实验 1 的 `compute_dhash` 函数中，我们将整幅参考图 `frame_ref` 的每个像素统一减去 `12`（模拟屏幕变暗或视频重新压制），并只把左上角 `frame_captured[0][0]` 从 `8` 改成了 `35`。请结合代码中的比较表达式 `row[col] > row[col + 1]`，解释为什么其余 **63 个比特位完全没有翻转**，而唯独最高位（bit 63）发生了翻转？

<details>
<summary>点击查看参考答案与解析</summary>

1. **整体平移不变性**：
   - 原图任意相邻两像素若满足 $a > b$，在所有像素未触发下界截断（`max(0, val - 12)` 均大于 0）的前提下，同时减去常数 $12$ 后必然仍满足 $(a - 12) > (b - 12)$。
   - 因此，全局亮度衰减或轻微对比度缩放不会改变相邻像素的**相对大小方向（亮度梯度符号）**，其余 63 次比较的布尔结果全部与原图一致。
2. **唯一翻转位的定位**：
   - 在原图第 0 行前两列中，`frame_ref[0][0] = 20`、`frame_ref[0][1] = 40`，满足 `20 > 40` 为 `False`，写入最高位 `0`。
   - 扰动后，`frame_captured[0][0] = 35`、`frame_captured[0][1] = 40 - 12 = 28`，此时 `35 > 28` 变为 `True`，最高位从 `0` 翻转为 `1`，于是十六进制表示恰好从 `0x0f0f0f0f0f0f0f0f` 变为 `0x8f0f0f0f0f0f0f0f`（汉明距离恰好为 `1`）。

</details>

### 练习 2：增强发布前合规审计脚本的实战鲁棒性

假设某位同学想“绕过”实验 2 中的后缀黑名单，不小心把 128 KB 的原厂固件转储文件 `dump.bin` 重命名为 `notes.txt` 放进仓库，或者在仓库的 `.git` 历史中曾经提交过一次密钥文件。请回答：
1. 实验 2 的 `audit_release_directory` 脚本能否拦截伪装成 `notes.txt` 的加密固件？依据是哪一条规则？
2. 如果某个未加密、全明文字符串为主的 `.txt` 文件里隐藏了一段 64 字节十六进制格式的专有密钥（不含 `PROPRIETARY_AES_KEY` 字样），应如何改进脚本？

<details>
<summary>点击查看参考答案与解析</summary>

1. **能否拦截伪装后缀的高熵固件**：
   - **可以拦截！** 虽然规则 1（后缀黑名单）被 `.txt` 绕过，但规则 2（香农熵检测）会直接对文件内容逐字节计算熵值；只要该固件经过加密或高比率压缩（熵值通常在 `7.5 ~ 8.0 bits/byte` 之间，高于阈值 `7.2`），依然会被标记为 `BLOCK`。
2. **检测隐藏密钥与强化 Git 防线的改进方向**：
   - **正则 + 局部滑窗高熵扫描**：对文本文件按行或按 token（如匹配 `[0-9a-fA-F]{32,128}` 或 Base64 长串）单独计算**子串香农熵**，即可精准揪出混藏在低熵普通文档里的密钥（这正是工业界工具 `gitleaks`、`truffleHog` 的核心原理）。
   - **配合 `pre-commit` 与 `.gitignore`**：在仓库根目录将 `*.bin`、`*.rom`、`*.elf`、`backups/` 写入 `.gitignore`，并将合规脚本接入 Git `pre-commit` 钩子，防止敏感文件进入任何一次历史提交对象。

</details>

### 练习 3：为什么洁净差分补丁必须强制校验 `base_sha256`？

在实验 2 的 `apply_clean_patch` 函数中，程序在修改任何字节之前，先强制核验 `hashlib.sha256(local_base).hexdigest() == patch["base_sha256"]`。如果去掉这行前置校验，直接按 `offset` 写入 `new_hex`，在嵌入式固件补丁场景下可能引发什么严重后果？

<details>
<summary>点击查看参考答案与解析</summary>

1. **版本错位导致指令/数据破坏**：
   - 硬件产品往往存在多个地区版本（如美版/日版/欧版）或修订版固件，同一函数或配置字段在不同版本里的字节偏移完全不同。
   - 若跳过 `base_sha256` 校验直接按固定偏移覆写字节，极可能把补丁字节写进毫无关系的 ARM Thumb 指令中部、中断向量表或 Flash 配置字段中。
2. **嵌入式设备“变砖”风险**：
   - 轻则导致校验和失败、程序上电即触发 `HardFault` 死机；重则如果错误覆写了关键启动引导区或选项字节（Option Bytes），甚至可能锁定调试接口，增加恢复原厂备份的难度。因此“打补丁前验源哈希、打补丁后验目标哈希”是所有正规差分补丁工具（如 BPS / xdelta3）的铁律。

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[深入剖析 Game & Watch 固件转储原理与社区硬件演进](./04-game-and-watch-how-we-dumped-the-firmware-and-community-up.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一站：[拓展案例](../04-stacksmashing-wannacry/01-reversing-wannacry-part-1-finding-the-killswitch-and-unpac.md)

> [!TIP]
> **🧭 芯片与固件提取实战完成！**
>
> - **拓展案例**：[可选看 **5.5.4 Ghidra 完整拆解 WannaCry（3 课）**](../04-stacksmashing-wannacry/01-reversing-wannacry-part-1-finding-the-killswitch-and-unpac.md)
> - **返回阶段 5 方向总览**：[探索其他细分方向](../../README.md)

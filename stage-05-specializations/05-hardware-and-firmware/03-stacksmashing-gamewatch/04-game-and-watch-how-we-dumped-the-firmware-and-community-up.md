# 深入剖析 Game & Watch 固件转储原理与社区硬件演进（Game & Watch: How we dumped the firmware & community-updates）

> 📍 **当前位置**：[首页](../../../README.md) › [🧭 通关向导](../../../LEARNING-PATH.md) › [阶段 5](../../README.md) › [方向目录](../README.md) › [5.5.3 Game & Watch 芯片固件提取（5 集）](./README.md) › 第 4 / 5 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [阶段 5：细分方向进阶（6 大方向全深度展开）](../../README.md) |
> | **所属课程** | [5.5.3 stacksmashing — Game & Watch Hacking](./README.md)（第 4 / 5 课） |
> | **原视频 / 课程直达** | [YouTube: Game & Watch: How we dumped the firmware & community-updates](https://www.youtube.com/watch?v=9M2QogUE-R8&list=PLniOzp3l9V83WFWeg_FJHy-_tKdDhnUX8&index=4) ｜ [Upcycle-Electronics 硬件逆向仓库](https://github.com/Upcycle-Electronics/game-and-watch-hardware) ｜ [芯片手册汇总 Wiki](https://github.com/ghidraninja/game-and-watch-hacking/wiki/Datasheets) ｜ [Chaos Computer Club rC3](https://rc3.world) |
> | **时长 / 章节范围** | 8:06（`00:00:00 Hardware Community Update` / `00:02:28 Software Community Hardware` / `00:04:20 How we dumped the firmware`） |
> | **前置知识** | 第 3 课 STM32H7B0 内存映射与 RDP 保护基础、对称加密与异或运算基础、SPI 总线读写常识、Python 3 基础 |
> | **资料溯源与严谨度标注** | 基于本集原视频元数据、章节时间戳与对应核心逆向技术原理编写，原样本逐帧细节与偏移请对照原视频；文中 Macronix SPI Flash（`MX25U8035F` / `MX25U12835F` / `MX25U25645G` / `MX25L12835F`）的 JEDEC ID 与电压规范均核对官方 Datasheet，固件转储原理解析采用大学硬件安全与蓝队密码学审计视角，不提供任何商业固件或专有密钥，本地 Python 3.12 实验均已实测复现 |

## 本节学习目标

学完本课后，你将能够：

1. 理解现代硬件安全社区进行**非破坏性 PCB 逆向与硬件扩展**的典型方法：包括利用 **X 光透视（X-Ray Imaging）** 追踪多层板内层走线、查阅芯片数据手册（Datasheet）以及进行引脚兼容的大容量外部 **SPI NOR Flash 扩容（`MX25U8035F` 1 MB → `MX25U12835F` 16 MB）**。
2. 掌握通过 **SPI `RDID`（`0x9F`）** 命令解码 **3 字节 JEDEC ID** 的标准方法，准确识别存储芯片的厂商、供电电压档位（**1.8V vs. 3.3V**）以及 **24 位（3 字节）与 32 位（4 字节）SPI 寻址边界（16 MB 门槛）**。
3. 从密码学与微控制器信任边界两个维度，彻底看透本集 `00:04:20` 的核心谜题：**当 STM32H7B0 同时开启内部 Flash RDP Level 1 读保护与外部 Flash AES-CTR 流加密时，为何“无完整性认证（No MAC/Signature）+ RDP1 允许读片上 ITCM SRAM”的组合仍会导致内部信任链失守**。
4. 掌握蓝队嵌入式安全加固的黄金准则：**加密绝不等于认证（Encryption ≠ Authentication）**，能够设计基于 **Encrypt-then-MAC（AEAD / HMAC-SHA256）+ 非对称安全启动签名 + ARM MPU `XN` + RDP Level 2** 的纵深防御方案，并在本地用 Python 仿真定量验证其阻断效果。

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **X-Ray PCB Inspection** | 电路板 X 光无损透视 | 无需打磨拆层（Delayering）即可看清多层印刷电路板内部隐藏铜线、过孔（Via）及 BGA 焊球连接关系的硬件逆向技术 |
| **SPI NOR Flash** | 串行外设接口 NOR 闪存 | 支持按字节随机读取与就地执行（XIP）的外挂非易失存储芯片；Game & Watch 原厂为 1 MB `MX25U8035F`，社区常升级为 16 MB `MX25U12835F` |
| **JEDEC ID (`RDID 0x9F`)** | JEDEC 厂商与型号标识 | 向 SPI Flash 发送指令 `0x9F` 后返回的 3 字节硬件指纹（厂商 ID + 存储类型/电压代号 + 容量代码），用于驱动自动识别芯片 |
| **3-Byte vs. 4-Byte Addressing** | 3 字节 / 4 字节 SPI 寻址 | 经典 24 位（3 字节）SPI 地址最大仅能寻址 $2^{24} = 16\text{ MB}$；超过 16 MB（如 32 MB）必须发送 `EN4B (0xB7)` 切换为 32 位寻址 |
| **OTFDEC (On-The-Fly Decryption)** | 硬件实时透明解密引擎 | STM32H7B0 内置硬件模块，在 CPU 通过 OCTOSPI 读取外部 Flash 密文时按需使用 **AES-128-CTR** 实时解密，几乎零额外软件延迟 |
| **AES-CTR (Counter Mode)** | AES 计数器流加密模式 | 将分组密码 AES 转化为流密码的工作模式：用密钥与递增计数器生成伪随机密钥流，再与明文做逐字节异或（$C = P \oplus KS$） |
| **Ciphertext Malleability** | 密文可塑性 | 无认证流密码的致命弱点：攻击者无需知晓密钥，仅通过翻转密文比特就能精确、可预测地翻转解密后的对应明文比特 |
| **Known-Plaintext Keystream Recovery** | 已知明文密钥流恢复 | 在无认证 CTR 模式下，只要同时观测到同一地址块的密文 $C$ 与明文 $P$，即可直接由 $KS = C \oplus P$ 算出该段完整密钥流 |
| **Encrypt-then-MAC (EtM)** | 先加密后认证 | 密码学工程最佳实践：先对数据加密得到密文，再对“Nonce + 加载地址 + 密文”整体计算消息认证码（MAC），解密前必须先验签 |
| **AEAD** | 带关联数据的认证加密 | 同时保证机密性与完整性的现代密码算法家族（如 **AES-GCM**、**ChaCha20-Poly1305**），彻底消除流密码可塑性漏洞 |
| **Constant-Time Comparison** | 恒定时间比对 | 校验 MAC 或签名时必须使用不随首个不同字节提前退出的比对函数（如 `hmac.compare_digest`），防止时序侧信道泄露 |
| **ARM MPU (`XN` Bit)** | 内存保护单元与不可执行位 | Cortex-M7 硬件内存权限控制组件，可将纯数据 RAM 区标记为 `XN`（Execute-Never），阻断非授权内存代码执行 |

---

## 一、硬件逆向与社区改造进展（对应 `00:00:00 Hardware Community Update`）

在上一课社区发布 `game-and-watch-backup`、`game-and-watch-base` 和早期 `Retro-Go` 之后的短短几周内，全球硬件爱好者爆发了惊人的协作能量。本课开篇（`00:00:00` – `00:02:28`）集中盘点了硬件逆向与物理改造层面的多项里程碑突破：

### 1.1 多层 PCB 无损逆向：X 光透视与原理图重建

当安全研究者拿到一块商业四层或六层 PCB 主板时，表层走线只是冰山一角，大量供电平面、音频模拟线以及 STM32H7B0 到液晶屏/SPI Flash 的关键信号线都埋在内层铜箔中。传统破坏性方法需要用砂纸逐层打磨（Delayering），代价是永久毁掉主板。

本集中展示的 **Daniel Padilla** 与 **Daniel Cuthbert** 贡献的 **工业级高分辨率 X 光透视图（X-Rays）**，配合 **Upcycle-Electronics** 维护的 `game-and-watch-hardware` 开源仓库与 `Datasheets` Wiki，让社区得以在不损毁硬件的前提下：
- 精准追踪 STM32H7B0 每个引脚的扇出走线、背光升压电路与按键上拉电阻网络；
- 绘制出接近原厂级别的 PCB 原理图与位号图，大幅降低了后续驱动开发的试错成本；
- 衍生出 **3D 打印开窗背盖（带调试接口直出窗）** 以及由 PCB 设计师 **Mathis** 设计的定制外围扩展板，让玩家无需每次拆机即可连接 SWD 调试器。

### 1.2 突破 1 MB 魔咒：外部 SPI NOR Flash 扩容工程（`MX25U12835F`）

在第 3 课我们看到，Game & Watch 原厂外挂的外部 SPI Flash 芯片 **Macronix MX25U8035F** 仅有 **8 Mbit（1 MB）**，装完自制系统菜单后连几款大型经典游戏都捉襟见肘。

本集视频简介中特别点名了一颗成为社区标配的升级芯片——**Macronix `MX25U12835F`（128 Mbit = 16 MB）**。为什么硬件工程师在挑替换 Flash 芯片时不能随便买一颗 8 脚贴片芯片焊上去？这里涉及嵌入式硬件选型的**四大生死红线**：

| 审计维度 | 原厂芯片 `MX25U8035F` | 推荐升级 `MX25U12835F` | 超大芯片 `MX25U25645G` | 常见误买 `MX25L12835F` |
| :--- | :---: | :---: | :---: | :---: |
| **物理封装** | SOP-8 / WSON-8 | SOP-8（引脚完全兼容） | SOP-8 / WSON-8 | SOP-8（外形长得一模一样！） |
| **JEDEC ID (`0x9F`)** | `C2 25 34` | **`C2 25 38`** | `C2 25 39` | `C2 20 18` |
| **容量大小** | 8 Mbit（**1 MB**） | 128 Mbit（**16 MB**） | 256 Mbit（**32 MB**） | 128 Mbit（16 MB） |
| **核心供电电压** | **1.8V**（`1.65V–2.0V`） | **1.8V**（完美匹配！） | **1.8V**（匹配） | **3.3V**（`2.7V–3.6V` ❌） |
| **SPI 地址宽度** | 24 位（3 字节寻址） | **24 位（3 字节寻址上限！）** | 必须切换 **32 位（4 字节寻址）** | 24 位 |
| **硬件/驱动评估** | 原厂配置 | **即插即用黄金扩容方案** | 需驱动发 `EN4B (0xB7)` 指令 | **严禁焊接！电压不匹配无法启动** |

> [!WARNING]
> **硬件选型头号天坑——`MX25U`（1.8V）与 `MX25L`（3.3V）的一字之差**：
> 旺宏（Macronix）命名规则中，字母 **`U`** 代表 **1.8V 低压系列**（JEDEC 类型字节 `0x25`），字母 **`L`** 代表 **3.3V 标准系列**（JEDEC 类型字节 `0x20`）。Game & Watch 主板给外部 Flash 的供电轨是 **1.8V**！如果采购时少看一个字母买了廉价的 `MX25L12835F` 焊到 1.8V 主板上，芯片达不到最低工作电压阈值（2.7V），轻则读写全乱码无法启动，重则烧坏周边电平电路。同样地，当容量突破 **16 MB（`0x0100_0000`）** 达到 32 MB/64 MB 时，传统 3 字节 SPI 读命令（`0x03` / `0xEB`）的 24 位地址空间耗尽，必须确保引导与驱动支持 **4 字节寻址模式（`EN4B 0xB7` 或专用 4B 指令集）**！

---

## 二、开源软件社区演进与负责任技术交流（对应 `00:02:28 Software Community Updates`）

硬件底座打通之后，软件生态也呈现出“两条腿走路”的繁荣局面（原视频 `00:02:28` – `00:04:20`）：

1. **双路线并行演进**：
   - **路线 A — 原厂固件定向补丁（Cyanic's Patch）**：与彻底擦除原厂系统、重刷整套开源固件的路线不同，开发者 **Cyanic（`@GMMan_BZFlag`）** 等人深入逆向了转储出的原厂固件二进制逻辑，通过精准补丁（Binary Patching）在保留任天堂原生精巧时钟界面、原厂体验与压缩机制的同时，实现自定义扩展（后来更是演化出了支持“原厂系统 + Retro-Go 双启动”的社区方案）。
   - **路线 B — 全开源多机种模拟器框架（Konrad Beckmann's `Retro-Go` 等）**：持续推进音频质量、多平台模拟器核心、16 MB/64 MB 扩容 Flash 映射及即时存档管理；同时社区成员编写了面向零基础入门者的详尽文字指南（`A novice guide to hacking the Game & Watch`）。
2. **学术与极客社区的开放分享文化（Chaos Computer Club `rC3`）**：
   - 视频中也预告了将在欧洲知名信息安全大会 **Chaos Computer Club（CCC）线上大会 `rC3`** 上公开完整技术细节。在现代硬件安全研究中，研究者普遍遵循“**披露底层安全架构原理与防御教训，绝不分发受版权保护的原厂专有 ROM/固件镜像**”的合规底线，这也正是我们编写本教材所恪守的原则。

---

## 三、核心深度剖析：锁定芯片的内部固件究竟是如何被转储的？（对应 `00:04:20 How we dumped the firmware`）

现在进入整套 Game & Watch 系列课程中**技术含金量最高、最令安全工程师拍案叫绝**的篇章！

先回顾一下摆在研究者面前的“**双重铜墙铁壁**”：
- **第一重锁（片上内部 128 KB Flash，`0x08000000`）**：开启了 **STM32H7 RDP Level 1**。通过 SWD 连接调试探针后，任何直接读取 `0x08000000` 的指令都会被硬件无情拒绝；如果强行降级为 RDP0，片上 Flash 会瞬间触发 Mass Erase 灰飞烟灭。
- **第二重锁（外部 1 MB SPI Flash，`0x90000000`）**：虽然可以用树莓派或外部编程器轻松读出原始 1 MB 字节流，但用 `binwalk` 和信息熵（Entropy）一分析——**整片内容接近 8.0 bit/byte 的完美随机熵，完全被加密了！**（实际采用了 STM32H7B0 硬件 **OTFDEC / AES-CTR** 流加密模式，解密密钥被死死锁在第一重锁的内部 128 KB Flash 里！）

这听起来像一个死锁循环：**想解开外部 Flash 需要内部 Flash 里的密钥；想看内部 Flash 又被 RDP1 锁死！** 那么，stacksmashing 与社区究竟是如何从逻辑上打穿这道“看似闭环”的防线的？答案不是靠暴力破解 AES-128（那在物理上不可行），也不是靠电压毛刺故障注入，而是靠**精准洞察嵌入式系统中三个看似独立、实则串联崩塌的架构信任缝隙**！

### 3.1 信任缝隙一：STM32 RDP Level 1 只锁内部 Flash，却未锁死片上 SRAM / ITCM！

仔细查阅 ST 官方参考手册 **RM0455** 中关于 **RDP Level 1** 的访问权限矩阵，会发现一个极其微妙的硬件边界：
- 当芯片从内部 Flash 正常冷启动后，若外部调试器通过 SWD 接入芯片：
  - 硬件会**立即阻断**调试器访问片上内部 Flash（`0x08000000`）；
  - **但硬件仍然允许调试器读取片上 SRAM 区域**——包括 **`0x24000000`（AXI SRAM）**、**`0x20000000`（DTCM）**，以及最关键的 **`0x00000000`（64 KB ITCM 指令紧耦合内存）**！

### 3.2 信任缝隙二：启动代码将外部密文解密搬运到 ITCM 执行，却缺失完整性认证（No MAC / No Signature）

研究者在设备正常运行后连上 SWD 转储片上 **ITCM（`0x00000000`）**，发现了决定胜负的线索：
- 因为内部 Flash 只有区区 128 KB，原厂系统把大量核心代码存放在加密的外部 SPI Flash 中；
- 芯片启动时，位于受保护内部 Flash 里的原厂引导代码配置好 AES-CTR 密钥，**将外部 SPI Flash 里的密文块解密成明文 ARM Thumb-2 机器码，直接拷贝进零等待的 `ITCM`（`0x00000000`）并跳转执行**；
- 致命疏漏在于：**这套加载过程只做了“机密性解密（AES-CTR）”，却没有对外部密文或解密后的明文做任何加密完整性校验（例如 HMAC-SHA256、AES-GCM 认证标签或 ECDSA/Ed25519 数字签名）！**

### 3.3 信任缝隙三：无认证 AES-CTR 模式的数学“阿喀琉斯之踵”——已知明文密钥流恢复

在大学现代密码学课程中，教授一定会反复强调：**绝不要单独使用不带认证（MAC）的 CTR / OFB / RC4 流密码保护需要防篡改的代码或协议数据！** Game & Watch 固件转储堪称这一密码学铁律在真实工业界最经典的教材级案例。

在 **CTR（Counter）计数器模式**下，块密码 AES 并不直接加密明文本身，而是用机密密钥 $K$ 加密不断递增的计数器块 $(\text{Nonce} \parallel \text{Counter})$ 生成一串伪随机字节流——**密钥流（Keystream, $KS$）**，然后只需一次简单的按位异或（$\oplus$）就完成加解密：

```text
+=================================================================================+
|           无认证 AES-CTR 模式的“已知明文可塑性”数学推导（无需破解 AES 密钥！）    |
+---------------------------------------------------------------------------------+
|                                                                                 |
|  [1] 原厂加密过程（在外部 SPI Flash 中观测到的密文 C）:                           |
|          C  =  P  XOR  KS       (其中 KS = AES_K(Nonce || Counter))             |
|                                                                                 |
|  [2] 运行时观测（RDP1 下经 SWD 从片上 ITCM 读出的同一段解密明文 P）:              |
|          我们同时拥有了 外部密文 C  和  对应地址的 ITCM 明文 P !                  |
|                                                                                 |
|  [3] 利用异或自反律 (A XOR A = 0)，直接剥离出该地址区间的完整密钥流 KS :          |
|          C XOR P  =  (P XOR KS) XOR P  =  KS                                    |
|          (全程完全不需要知道 AES 密钥 K，O(n) 异或一步算出！)                     |
|                                                                                 |
|  [4] 任意内容构造（将目标明文 P' 伪装成“合法密文” C' 写回外部 SPI Flash）:         |
|          C' =  P' XOR KS  =  P' XOR C XOR P                                     |
|                                                                                 |
|  [5] 下次脱机冷启动时，受信任的内部 Bootloader 忠实地用机密密钥 K 解密 C' :        |
|          Dec(C') =  C' XOR KS                                                   |
|                  =  (P' XOR KS) XOR KS                                          |
|                  =  P'  (原封不动进入 ITCM 并获得正常冷启动 CPU 总线执行权限！)   |
+=================================================================================+
```

### 3.4 闭环收网：无调试器冷启动时的内部 Flash 访问权限差

最后一块拼图同样极具嵌入式架构美感：
- 当你连着 SWD 调试器去读内部 Flash 时，STM32H7 硬件检测到了“调试器介入”，立刻锁死内部 Flash 读取；
- 但是，如果把按上述原理构造的外部 Flash 镜像烧录回去，**断开/暂停调试器介入，对设备执行一次正常的独立冷启动（Power-Cycle）**——这正是你在第 3 课 `3_backup_internal_flash.sh` 中看到脚本提示“按住电源键重新上电”的根本原因！
- 芯片在**无调试器干扰的正常 User Flash 启动态**下启动：内部 Bootloader 毫无防备地把外部密文解密进 ITCM 并跳转执行；此时运行在 ITCM 里的代码是以**合法芯片内部 CPU 核心身份**执行的，而非外部调试器访问，因此它拥有读取本芯片内部 128 KB Flash（`0x08000000`–`0x0801FFFF`）的总线权限，可以把内部 Flash 搬运到片上 RAM 缓冲区（或暂存区），待流程结束后再经 SWD 导出，从而在**不触发 RDP1 降级 Mass Erase** 的情况下拿到了 100% 完整的原厂内部固件备份！

下面这张架构对比图清晰展示了**原脆弱链路（左侧）**与**蓝队安全启动加固链路（右侧）**的本质差异：

```mermaid
flowchart TD
    subgraph VULN["脆弱设计: 无认证 AES-CTR + RDP1 可读 ITCM"]
        V1["外部 SPI Flash 存放无签名 AES-CTR 密文 C"] --> V2["内部 Bootloader 解密并拷贝明文 P 至 ITCM"]
        V2 --> V3["RDP1 下通过 SWD 读取 ITCM 获得已知明文 P"]
        V3 --> V4["异或推导密钥流 KS = C XOR P 并构造新密文 C2"]
        V4 --> V5["冷启动时 Bootloader 静默解密 C2 为 P2 并跳转执行"]
        V5 --> V6["信任边界彻底瓦解: 内部 Flash 被非预期访问"]
    end

    subgraph SAFE["蓝队加固: Encrypt-then-MAC / AEAD + 安全启动"]
        S1["外部 SPI Flash 存放密文 C 与 HMAC 或 Ed25519 签名"] --> S2["Bootloader 先在内部 RAM 恒定时间校验签名与 MAC"]
        S2 --> S3{"完整性与来源校验是否通过?"}
        S3 -- "校验失败" --> S4["Fail-Closed 立即停机: 绝不解密也不写入 ITCM"]
        S3 -- "校验通过" --> S5["解密入受 MPU 保护的只读执行区 并封锁量产 RDP2"]
    end
```

> [!TIP]
> **逆向视角衔接（加密固件的通用审计思维）**：今后在分析任何嵌入式设备（路由器、汽车 ECU、工业网关、智能门锁）时，即使 `binwalk` 告诉你外部 Flash 已被 AES 全盘加密、熵值高达 `7.99`，也**千万不要立刻放弃**！你应当像本课一样，按三步法做系统级信任边界审计：
> 1. 芯片启动后，外部密文是在片外 XIP 直接运行，还是会**解密搬运到片上 RAM/DDR**？
> 2. 调试口（SWD/JTAG/串口）在保护态下，能否读取到片上 RAM 的哪怕一小块明文（形成 **Known-Plaintext**）？
> 3. 固件头部是否存在覆盖整块密文与加载地址的**非对称数字签名或 AEAD 认证标签**？只要缺了完整性校验，任何流加密（CTR / OFB / CFB）乃至无认证 CBC 都会面临严重的密文可塑性风险！

---

## 四、本地可复现安全实验：CTR 可塑性防御验证与 SPI Flash JEDEC 审计

为了让你亲手触摸这两个核心原理（**无认证 CTR 的数学可塑性 vs. Encrypt-then-MAC 阻断机制**，以及 **SPI NOR Flash JEDEC ID 电压/寻址审计**），我们在本地用纯 Python 3 标准库（零第三方依赖、完全无害教学模型）构建了一套综合仿真审计工具 `gw_crypto_flash_audit.py`。

> 注：STM32H7B0 硬件 OTFDEC 底层使用 AES-128-CTR 生成密钥流；本教学脚本使用标准库 `HMAC-SHA256` 构造同构的 CTR 伪随机密钥流函数，二者在流密码代数性质 $C = P \oplus KS$ 上完全等价，可直接在任何装有 Python 3 的环境零依赖运行。

将以下代码保存为 `gw_crypto_flash_audit.py` 并运行：

```python
#!/usr/bin/env python3
"""
Game & Watch 固件安全教学仿真器：
实验 A：无认证 CTR 流加密（OTFDEC 概念模型）的已知明文可塑性分析 vs. Encrypt-then-MAC 纵深防御
实验 B：外部 SPI NOR Flash（MX25U8035F / MX25U12835F / MX25U25645G / MX25L12835F）JEDEC ID 电压与寻址审计
注：纯教学无害本地密码学模型，不含任何真实厂商密钥或专有固件。
"""

import hashlib
import hmac
import struct
from typing import Dict, Tuple


def xor_bytes(a: bytes, b: bytes) -> bytes:
    """逐字节异或运算。"""
    if len(a) != len(b):
        raise ValueError("异或两端字节长度必须一致")
    return bytes(x ^ y for x, y in zip(a, b))


def ctr_keystream(secret_key: bytes, nonce: bytes, length: int) -> bytes:
    """
    教学用 CTR 模式密钥流生成器（使用标准库 HMAC-SHA256 作为块 PRF）。
    说明：STM32H7B0 硬件 OTFDEC 使用 AES-128-CTR，二者在代数层同属 CTR 流密码：
          Ciphertext = Plaintext XOR Keystream(Key, Nonce, Counter)
    """
    out = bytearray()
    counter = 0
    while len(out) < length:
        # 将 12 字节 Nonce 与 4 字节大端块计数器拼接，生成伪随机密钥流块
        block_input = nonce + struct.pack(">I", counter)
        block = hmac.new(secret_key, block_input, hashlib.sha256).digest()
        out.extend(block)
        counter += 1
    return bytes(out[:length])


def ctr_crypt(secret_key: bytes, nonce: bytes, data: bytes) -> bytes:
    """CTR 模式加解密函数（加密与解密完全对称）。"""
    ks = ctr_keystream(secret_key, nonce, len(data))
    return xor_bytes(data, ks)


def experiment_a_ctr_vs_etm() -> None:
    """实验 A：演示已知明文下无认证 CTR 的密钥流恢复，以及 Encrypt-then-MAC 的阻断效果。"""
    print("=== [实验 A] 无认证 CTR 已知明文可塑性 vs. Encrypt-then-MAC 防御 ===")

    # 模拟芯片内部 Flash 封存的机密密钥（外部审计者完全不知道这两个密钥！）
    k_enc = hashlib.sha256(b"DEMO_DEVICE_OTFDEC_ENC_KEY_ONLY").digest()
    k_mac = hashlib.sha256(b"DEMO_DEVICE_BOOT_AUTH_MAC_KEY_ONLY").digest()
    nonce = b"\x11\x22\x33\x44\x55\x66\x77\x88\x00\x00\x00\x00"
    itcm_load_addr = 0x00000000  # STM32H7B0 ITCM 起始地址

    # 原始合法外部代码段（无害 32 字节教学数据：模拟原厂解密后载入 ITCM 的明文）
    p_orig = b"ORIGINAL_BOOT_ROUTINE_V1_000000!"
    # 芯片出厂时将密文烧录在外部 SPI Flash，并为加固版额外保存认证标签
    c_orig = ctr_crypt(k_enc, nonce, p_orig)
    valid_tag = hmac.new(
        k_mac, nonce + struct.pack("<I", itcm_load_addr) + c_orig, hashlib.sha256
    ).digest()

    print(f"  [1] 外部 SPI Flash 密文 C_orig (前 16B): {c_orig[:16].hex()}")
    print(f"  [2] RDP1 下通过 SWD 读取 ITCM 明文 P_orig: {p_orig.decode('ascii')}")

    # ---- 安全审计者视角（不知晓 k_enc 与 k_mac，仅持有 C_orig 和 P_orig）----
    # 数学核心：KS = C_orig XOR P_orig
    recovered_ks = xor_bytes(c_orig, p_orig)
    # 构造一段无害审计验证数据，测试能否绕过解密校验进入 ITCM
    p_audit = b"AUDIT_SANITY_CHECK_PASSED_NO_KEY"
    # 无需 AES 密钥，直接构造新密文：C_forged = P_audit XOR KS
    c_forged = xor_bytes(p_audit, recovered_ks)
    print(f"  [3] 无需密钥推导出的密钥流 KS (前 16B) : {recovered_ks[:16].hex()}")
    print(f"  [4] 构造的篡改密文 C_forged   (前 16B) : {c_forged[:16].hex()}")

    # ---- 场景 1：脆弱 Bootloader（仅做 CTR 解密，未校验 MAC / 签名）----
    itcm_v1 = ctr_crypt(k_enc, nonce, c_forged)
    print("\n  --> 测试对象 1：未做完整性认证的 Bootloader（仅 CTR 解密入 ITCM）")
    print(f"      ITCM 解密结果 = {itcm_v1.decode('ascii')}")
    if itcm_v1 == p_audit:
        print("      [VULN] 篡改密文被静默解密并载入 ITCM！原厂机密加密密钥形同虚设！")

    # ---- 场景 2：加固 Bootloader（Encrypt-then-MAC：先恒定时间验签，通过才解密）----
    print("\n  --> 测试对象 2：加固版 Bootloader（Encrypt-then-MAC + 恒定时间比较）")
    recomputed_tag = hmac.new(
        k_mac, nonce + struct.pack("<I", itcm_load_addr) + c_forged, hashlib.sha256
    ).digest()
    if hmac.compare_digest(valid_tag, recomputed_tag):
        itcm_v2 = ctr_crypt(k_enc, nonce, c_forged)
        print(f"      [PASS] 校验通过，载入 ITCM: {itcm_v2!r}")
    else:
        print("      [BLOCK] HMAC-SHA256 完整性校验失败！拒绝解密入 ITCM，触发 Fail-Closed 停机！")


def experiment_b_spi_jedec_audit() -> None:
    """实验 B：解析 Macronix SPI NOR Flash 的 RDID (0x9F) 3 字节 JEDEC ID 并审计升级兼容性。"""
    print("\n=== [实验 B] 外部 SPI NOR Flash JEDEC ID (0x9F) 电压与寻址兼容性审计 ===")

    # 依据 Macronix 官方数据手册核对的典型芯片 JEDEC 3 字节 ID
    samples: Dict[str, Tuple[int, int, int]] = {
        "MX25U8035F  (原厂 1 MB 芯片)":  (0xC2, 0x25, 0x34),
        "MX25U12835F (经典 16 MB 升级)": (0xC2, 0x25, 0x38),
        "MX25U25645G (超大 32 MB 芯片)": (0xC2, 0x25, 0x39),
        "MX25L12835F (3.3V 误选芯片!)":  (0xC2, 0x20, 0x18),
    }

    board_vcc = 1.8  # Game & Watch 外部 Flash 供电轨为 1.8V

    for label, (mfr, mem_type, density) in samples.items():
        mfr_name = "Macronix" if mfr == 0xC2 else f"Unknown(0x{mfr:02X})"
        if mem_type == 0x25:
            chip_vcc = 1.8
            cap_bytes = 1 << (density - 0x20)  # 1.8V MX25U 系列容量编码：2^(density - 0x20)
        elif mem_type == 0x20:
            chip_vcc = 3.3
            cap_bytes = 1 << density           # 3.3V MX25L 系列容量编码：2^density
        else:
            chip_vcc = 0.0
            cap_bytes = 0

        cap_mb = cap_bytes // (1024 * 1024)
        addr_bytes = 3 if cap_bytes <= (16 * 1024 * 1024) else 4

        # 兼容性判定：电压必须匹配 1.8V，且记录是否需要 4 字节寻址驱动支持
        if chip_vcc != board_vcc:
            verdict = "[DANGER] 电压不匹配(3.3V vs 1.8V)！严禁焊接！"
        elif addr_bytes == 4:
            verdict = "[WARN]   需启用 4 字节寻址 (EN4B 0xB7)，超 16 MB 原厂 3B 驱动无法寻址高区"
        else:
            verdict = "[OK]     1.8V 匹配 + 标准 24 位 (3 字节) SPI 寻址完全兼容"

        print(f"  {label} | JEDEC={mfr:02X} {mem_type:02X} {density:02X} ({mfr_name}) | "
              f"{chip_vcc:.1f}V | {cap_mb:>2} MB | {addr_bytes}B 寻址 -> {verdict}")


if __name__ == "__main__":
    experiment_a_ctr_vs_etm()
    experiment_b_spi_jedec_audit()
```

### 本地实测运行输出

```text
$ python3 gw_crypto_flash_audit.py
=== [实验 A] 无认证 CTR 已知明文可塑性 vs. Encrypt-then-MAC 防御 ===
  [1] 外部 SPI Flash 密文 C_orig (前 16B): 8080080bb20e0b27e43b9f21d56fdd05
  [2] RDP1 下通过 SWD 读取 ITCM 明文 P_orig: ORIGINAL_BOOT_ROUTINE_V1_000000!
  [3] 无需密钥推导出的密钥流 KS (前 16B) : cfd2414cfb404a6bbb79d06e81308f4a
  [4] 构造的篡改密文 C_forged   (前 16B) : 8e870505af1f192af5308437de73c70f

  --> 测试对象 1：未做完整性认证的 Bootloader（仅 CTR 解密入 ITCM）
      ITCM 解密结果 = AUDIT_SANITY_CHECK_PASSED_NO_KEY
      [VULN] 篡改密文被静默解密并载入 ITCM！原厂机密加密密钥形同虚设！

  --> 测试对象 2：加固版 Bootloader（Encrypt-then-MAC + 恒定时间比较）
      [BLOCK] HMAC-SHA256 完整性校验失败！拒绝解密入 ITCM，触发 Fail-Closed 停机！

=== [实验 B] 外部 SPI NOR Flash JEDEC ID (0x9F) 电压与寻址兼容性审计 ===
  MX25U8035F  (原厂 1 MB 芯片) | JEDEC=C2 25 34 (Macronix) | 1.8V |  1 MB | 3B 寻址 -> [OK]     1.8V 匹配 + 标准 24 位 (3 字节) SPI 寻址完全兼容
  MX25U12835F (经典 16 MB 升级) | JEDEC=C2 25 38 (Macronix) | 1.8V | 16 MB | 3B 寻址 -> [OK]     1.8V 匹配 + 标准 24 位 (3 字节) SPI 寻址完全兼容
  MX25U25645G (超大 32 MB 芯片) | JEDEC=C2 25 39 (Macronix) | 1.8V | 32 MB | 4B 寻址 -> [WARN]   需启用 4 字节寻址 (EN4B 0xB7)，超 16 MB 原厂 3B 驱动无法寻址高区
  MX25L12835F (3.3V 误选芯片!) | JEDEC=C2 20 18 (Macronix) | 3.3V | 16 MB | 3B 寻址 -> [DANGER] 电压不匹配(3.3V vs 1.8V)！严禁焊接！
```

---

## 五、蓝队嵌入式安全架构纵深加固清单

Game & Watch 的固件转储研究不仅造福了复古开源自制社区，更为全球嵌入式芯片厂商与物联网安全架构师敲响了极具价值的警钟。如果你是某款工业控制器、医疗设备或智能汽车网关的蓝队安全工程师，必须从本案提炼出以下四条**不可妥协的架构加固清单**：

| 安全层 | 本案暴露的薄弱点 | 蓝队工业级加固方案 | 核心防御原理 |
| :--- | :--- | :--- | :--- |
| **密码学与完整性层** | 仅使用 AES-CTR/OTFDEC 加密外部代码，未验证完整性和来源 | 采用 **AEAD（AES-GCM / ChaCha20-Poly1305）** 或 **Encrypt-then-MAC**，并对外部代码镜像执行 **非对称数字签名校验（ECDSA P-256 / Ed25519）** | 彻底终结已知明文密钥流篡改；即便外部密文与明文全部公开，攻击者没有厂商私钥也无法伪造任何可通过验签的代码块 |
| **调试口与保护等级层** | 出厂仅使用 **RDP Level 1**，导致片上 SRAM/ITCM 仍可通过 SWD 被读取 | 量产设备启用 **RDP Level 2** 永久封锁调试接口；若售后 RMA 确需保留调试能力，应使用带 **安全调试认证（Authenticated Debug / Challenge-Response）** 的新一代 MCU | 切断攻击者获取运行时明文（Known-Plaintext）以及提取内存机密密钥的旁路窗口 |
| **片上内存隔离层** | 解密后的外部代码与受保护内部 Flash 处于同一特权域，无权限隔离 | 启用 **ARM Cortex-M MPU（内存保护单元）** 强制实施 **W^X**（可写区一律置 `XN` 不可执行），或选用支持 **ARM TrustZone-M** / STM32 **RSS（Root Security Services）** 的安全隔离芯片 | 即使外围非安全世界代码遭篡改，硬件总线也会拦截其读取安全区内部 Flash 与密钥存储区 |
| **密钥与版本管理层** | 静态加密区域复用相同密钥流，缺乏绑定元数据的版本防回滚机制 | 在签名/MAC 计算的关联数据（AAD）中强制绑定 **目标加载地址、固件版本号与设备唯一 UID**，并配合片上单调递增计数器（OTP Fuse）防止旧版固件回滚 | 杜绝跨地址块重放替换，防止攻击者刷回存在已知漏洞的历史版本签名固件 |

> [!TIP]
> **从技术防御走向合规发布**：学好这四层加固模型，你不仅能看懂硬件安全研究报告，更能亲手审出企业级 IoT 固件架构中的深层逻辑缺陷。在下一课第 5 课（系列收官篇）中，我们还将跳出纯攻防技术视角，聚焦硬件逆向成果公开发布时如何应对版权主张与 Content ID 机制，并依托合理使用（Fair Use）与洁净室（Clean-Room）规范安全、合规地开展开源技术分享。

---

## 课后动手小练习

### 练习 1：手算 AES-CTR 已知明文篡改与认证防御原理
假设在一次授权教学实验中，某未做完整性校验的嵌入式设备在外部 Flash 偏移 `0x0000` 处存有 4 字节 AES-CTR 密文 `C = 9A 3C 71 E4`；通过调试口观察到它在片上 ITCM 解密后的原始明文为 `P = 00 BF 00 BF`（两条 ARM Thumb-16 `NOP` 指令，小端机器码 `0xBF00`）。
1. 请手动计算出该 4 字节区间对应的密钥流 `KS`（十六进制）；
2. 若审计测试希望让设备在不修改内部密钥的情况下，将该处解密为 4 字节目标明文 `P' = 70 47 00 BF`（`BX LR` 返回指令 + `NOP`），应向外部 Flash 写入哪 4 个字节的密文 `C'`？
3. 如果设备升级为 **Encrypt-then-MAC**，且上述 `P` 与 `C` 仍然完全被测试者获取，测试者还能成功篡改吗？为什么？

<details><summary>点击查看参考答案与解析</summary>

1. **计算密钥流 `KS = C XOR P`**（逐字节按位异或）：
   - `0x9A ^ 0x00 = 0x9A`
   - `0x3C ^ 0xBF = 0x83`（二进制 `0011_1100 ^ 1011_1111 = 1000_0011`）
   - `0x71 ^ 0x00 = 0x71`
   - `0xE4 ^ 0xBF = 0x5B`（二进制 `1110_0100 ^ 1011_1111 = 0101_1011`）
   - 因此，**`KS = 9A 83 71 5B`**。
2. **计算构造密文 `C' = P' XOR KS`**：
   - `0x70 ^ 0x9A = 0xEA`（`0111_0000 ^ 1001_1010 = 1110_1010`）
   - `0x47 ^ 0x83 = 0xC4`（`0100_0111 ^ 1000_0011 = 1100_0100`）
   - `0x00 ^ 0x71 = 0x71`
   - `0xBF ^ 0x5B = 0xE4`
   - 因此，应写入 **`C' = EA C4 71 E4`**（验证：`EA C4 71 E4 XOR 9A 83 71 5B = 70 47 00 BF`，精确命中！）。
3. **Encrypt-then-MAC 为何彻底免疫**：
   - 即使攻击者完全知道 `P`、`C` 甚至 `KS`，他依然**不知道认证密钥 `K_mac`（或签名私钥）**。
   - 只要篡改密文中的哪怕 1 个比特（把 `C` 改成 `C'`），Bootloader 在解密前重新计算的 `HMAC-SHA256(K_mac, Nonce || Addr || C')` 与原始标签彻底不同，芯片会在调用 CTR 解密之前直接触发 Fail-Closed 停机，任何篡改字节都无法进入 ITCM！

</details>

### 练习 2：外部 SPI NOR Flash 升级避坑实战判断
某开发者想把一块 1.8V 供电的 STM32H7B0 掌机外挂 Flash 从 1 MB 扩容。电商平台上有三款 8 脚 SOP-8 芯片在售，发送 `RDID (0x9F)` 后返回的 JEDEC ID 分别为：
- 候选 A：`C2 25 38`
- 候选 B：`C2 20 18`
- 候选 C：`C2 25 3A`（提示：Macronix 1.8V `0x25` 系列容量公式为 $2^{\text{density} - \text{0x20}}$ 字节）

请逐一解析三颗芯片的供电电压、物理容量，并给出明确的采购/驱动适配建议。

<details><summary>点击查看参考答案与解析</summary>

1. **候选 A（`C2 25 38`）**：
   - `C2` = Macronix，`25` = **1.8V 系列**，`38` → $2^{0x38 - 0x20} = 2^{24} = 16,777,216\text{ B} =$ **16 MB**（对应 **`MX25U12835F`**）。
   - **结论**：**最佳即插即用推荐！** 1.8V 电压完全匹配，且 16 MB 刚好处于经典 3 字节（24 位）SPI 寻址上限内，无需改写 4 字节寻址驱动。
2. **候选 B（`C2 20 18`）**：
   - `C2` = Macronix，`20` = **3.3V 系列**，`18` → $2^{24} =$ **16 MB**（对应 **`MX25L12835F`**）。
   - **结论**：**严禁采购焊接！** 它是 3.3V 芯片，焊到 1.8V 供电主板上会因严重欠压导致通信失败甚至电路故障。
3. **候选 C（`C2 25 3A`）**：
   - `C2` = Macronix，`25` = **1.8V 系列**，`3A` → $2^{0x3A - 0x20} = 2^{26} = 67,108,864\text{ B} =$ **64 MB**（对应 **`MX25U51245G`**）。
   - **结论**：**电气上安全可用，但软件驱动必须适配！** 1.8V 电压完全兼容，但因 64 MB 远超 24 位寻址的 16 MB 上限，OCTOSPI 控制器和烧录脚本必须启用 **4 字节寻址模式（`EN4B 0xB7` 或 4B 专用读/擦/写命令）** 才能访问 16 MB 以上的高地址空间。

</details>

### 练习 3：蓝队架构设计——保留 RDP Level 1 时如何守住内部 Flash？
假设你服务的工业传感器厂商因产线售后故障排查（RMA）需求，**不得不**在出厂固件中保留 STM32H7 的 **RDP Level 1**（而非直接熔断 RDP Level 2），同时受限于内部 128 KB Flash 必须把业务算法存放在外部 QSPI Flash 中。请结合本课所学，设计一套最小可行的安全启动方案，彻底堵死“借助外部 Flash + ITCM 转储内部 Flash”的攻击链路。

<details><summary>点击查看参考答案与解析</summary>

最小可行安全启动加固方案包含以下 4 个核心环扣：

1. **不可篡改的验签信任根（Root of Trust）**：在受 RDP1 保护的片上内部 128 KB Flash 中固化厂商的 **Ed25519（或 ECDSA P-256）验签公钥** 与精简验证代码（绝不存私钥）。
2. **先验签、后拷贝执行（Verify-Before-Load）**：每次冷启动时，内部 Bootloader 先将外部 QSPI Flash 镜像读入缓冲区（或边解密边计算 SHA-256 摘要，且**解密期间绝不跳转执行**），利用固化公钥严格验证整个镜像头部（含版本号、加载地址、长度与完整密文/明文）的数字签名。只要签名校验失败，立刻进入无限死循环停机（Fail-Closed）并清零已读入 RAM 的临时数据。
3. **强制运行期内存保护（W^X via MPU）**：验签通过并将代码拷贝到 ITCM 后，立即通过 **ARM Cortex-M7 MPU** 将 ITCM 设为**只读可执行（Read-Only + Executable）**，同时把 DTCM / AXI SRAM 等所有数据内存全部标记为 **`XN`（Execute-Never）**，防止通过调试口向数据 RAM 注入代码。
4. **防调试器窗口的硬件锁死检查**：在执行任何敏感密钥操作或内部 Flash 自检前，读取 Cortex-M7 核心调试状态寄存器 **`DHCSR`（`0xE000EDF0`）的 `C_DEBUGEN` 位（Bit 0）**；一旦检测到外部 SWD 调试器已连接，立刻擦除 RAM 中残留的会话密钥并拒绝继续引导敏感业务。

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[为 Game & Watch 构建自制固件与开发生态：备份、解锁与裸机移植工程](./03-bringing-homebrew-to-the-game-and-watch.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[硬件逆向的法律边界、Content ID 机制与洁净室合规发布](./05-hacking-the-and.md)

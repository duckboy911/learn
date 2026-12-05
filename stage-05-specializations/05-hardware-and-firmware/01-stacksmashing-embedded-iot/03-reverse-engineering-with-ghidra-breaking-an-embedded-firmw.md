# 使用 Ghidra 逆向分析嵌入式固件加密方案（Reverse engineering with #Ghidra: Breaking an embedded firmware encryption scheme）

> 📍 **当前位置**：[首页](../../../README.md) › [🧭 通关向导](../../../LEARNING-PATH.md) › [阶段 5](../../README.md) › [方向目录](../README.md) › [5.5.1 嵌入式与 IoT 固件逆向（6 集）](./README.md) › 第 3 / 6 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [阶段 5：细分方向进阶（6 大方向全深度展开）](../../README.md) |
> | **所属课程** | [5.5.1 stacksmashing — Embedded & IoT Hacking（已去重）](./README.md)（第 3 / 6 课） |
> | **原视频 / 课程直达** | [YouTube: Reverse engineering with #Ghidra: Breaking an embedded firmware encryption scheme](https://www.youtube.com/watch?v=4urMITJKQQs&list=PLniOzp3l9V80YBUmIEOG4HYxEbkixOB7T&index=4) |
> | **时长 / 章节范围** | 13:29（工业网关嵌入式固件加密分析与 Ghidra 静态逆向专题） |
> | **前置知识** | 第 2 课裸机 ARM 固件 Ghidra 基础、十六进制与字节序（Endianness）阅读、对称分组密码基础、Python 3 与 C 语言基础 |
> | **资料溯源与严谨度标注** | 基于本集原视频元数据与对应核心逆向技术原理编写，原样本逐帧细节与偏移请对照原视频；文中用于演示原理的模拟嵌入式固件、AES-128-ECB/CBC 审计脚本及无符号 C 二进制特征定位实验均在本地 Linux x86-64（GCC 13.3 + Python 3.12）实测复现，遵循蓝队固件安全审计视角 |

## 本节学习目标

学完本课后，你将能够：

1. 建立嵌入式固件加密审计的系统思维，理解为何工业网关和 IoT 设备即使对升级包启用了 AES 加密，仍可能因**分组模式误用、硬编码密钥或缺少完整性校验**而失效。
2. 掌握从密文固件中识别 **AES-ECB（电子密码本）模式**的定量方法：结合**香农熵（Shannon Entropy）**与**滑动偏移 16 字节重复密文块检测**，在不掌握密钥的前提下洞察固件头部边界与内部零填充结构。
3. 熟练运用 **Ghidra** 在无调试符号（stripped）的 Bootloader 或固件升级工具中快速定位密码学函数：通过 **AES S-Box 字节常量搜索**、**交叉引用（XREF）回溯**以及反编译代码中的 **`+ 0x10` 无链式循环形态**识别密钥与加密模式。
4. 能够从蓝队防御与安全架构师视角，提出完整的嵌入式固件加密与安全启动（Secure Boot）加固方案（AEAD + 非对称数字签名 + 硬件密钥槽 + 防回滚计数）。

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **Firmware Image** | 固件镜像 | 烧录到嵌入式设备 Flash 存储器或用于 OTA/本地升级的完整二进制包，通常包含头部元数据、内核/代码段与文件系统 |
| **Block Cipher** | 分组密码 | 将明文按固定长度（AES 固定为 128 位 / 16 字节）切分成块并逐块变换的对称加密算法 |
| **AES (Advanced Encryption Standard)** | 高级加密标准 | 工业界最常用的分组密码（FIPS-197），支持 128/192/256 位密钥，核心非线性层依赖 256 字节 S-Box 查找表 |
| **ECB Mode (Electronic Codebook)** | 电子密码本模式 | 最简单但不安全的分组工作模式：每个明文块独立使用同一密钥加密，相同明文块永远产生相同密文块 |
| **CBC / CTR / GCM Mode** | 密文分组链接 / 计数器 / 伽罗瓦计数器模式 | 引入初始化向量（IV/Nonce）消除明文结构泄漏的现代分组工作模式；其中 GCM 同时提供机密性与完整性认证 |
| **Substitution Box (S-Box)** | 替换盒（查找表） | 对称密码中实现非线性字节替换的固定常量表；AES 正向 S-Box 以 `63 7c 77 7b` 开头，是 Ghidra 定位加密代码的黄金指纹 |
| **Shannon Entropy** | 香农熵 | 衡量一段二进制数据随机程度的指标（0.0–8.0 bits/byte），常用于快速区分明文代码、零填充区与压缩/加密段 |
| **Bootloader** | 引导加载程序 | 嵌入式设备上电后最先运行的底层代码，负责硬件初始化、验证/解密升级固件并跳转到主程序执行 |
| **Hardcoded Key** | 硬编码密钥 | 直接以静态常量数组形式写入 Bootloader、旧版固件或 PC 升级客户端中的密钥，可被静态逆向直接提取 |
| **Ciphertext Malleability** | 密文可延展性 | 在缺乏消息认证码或数字签名时，篡改或调换密文块仍能通过解密流程（例如 ECB 块重排）的安全缺陷 |
| **Authenticated Encryption (AEAD)** | 关联数据认证加密 | 同时保证机密性（防窃听）与完整性（防篡改）的现代加密原语，如 AES-GCM 与 ChaCha20-Poly1305 |
| **Secure Boot** | 安全启动 | 依托芯片不可变只读存储器（Boot ROM）中的公钥哈希，逐级验证固件数字签名，拒绝执行未授权代码的防御机制 |

---

## 一、为什么“加密固件”并不等于“固件安全”？——工业网关固件逆向全景

在上一课（第 2 课）中，我们学习了如何把未加密的裸机 ARM 固件导入 Ghidra，并借助 SVD-Loader 还原外设寄存器名。但当你真正下载某款工业串口服务器、无线网关（例如本课原视频所讨论的 Moxa NPort W2150A/W2250A 系列工业无线串口网关）或家用路由器的官方升级包时，往往会在第一步就撞上一堵“高熵墙”：`strings` 命令看不到可读字符串，`binwalk` 也扫描不出熟悉的文件系统魔数——厂商对固件升级镜像进行了**加密**。

许多初学者看到“AES 加密”四个字就会产生误解：既然 AES-128 拥有 $2^{128}$ 的密钥空间，人类在宇宙毁灭前都暴力破解不了，那加密固件是不是就绝对不可逆向了？

**答案是否定的。** 在嵌入式安全审计领域，研究者几乎从不试图从数学上强攻 AES 算法本身，而是审查**整个固件加密方案（Firmware Encryption Scheme）的工程实现缺陷**。任何需要在设备端完成离线解密的固件升级系统，都天然面临一个经典悖论：

> **“设备自己必须拥有解密密钥，才能把新固件解开并写入 Flash。”**

如果硬件平台没有使用受保护的芯片级密钥槽（Hardware Key Slot / Secure Element），那么解密逻辑与密钥必然栖身在以下三个“薄弱入口”之一：
1. **未加密的历史版本固件**：许多设备在早期版本中发布过明文固件，直到后续版本才引入固件加密——而升级逻辑为了兼容老设备，往往把解密算法与密钥原样保留在旧版升级模块中。
2. **芯片 Flash 物理读取或 Bootloader 镜像**：通过硬件接口（如 SPI Flash 读出或未锁定的调试口）获取 Bootloader 后，解密函数本身就是明文机器码。
3. **官方 PC 端升级工具或 SDK**：部分工业设备附带的桌面升级软件内置了固件打包/解包校验逻辑。

下图完整展示了安全审计人员在面对加密嵌入式固件时的标准逆向分析工作流：

```mermaid
flowchart LR
    A["获取目标加密固件升级包"] --> B["黑盒结构初探: 头部字段/香农熵/ECB重复块扫描"]
    B --> C{"是否存在明文头或ECB块重复?"}
    C -- "是: 暴露块边界与对齐偏移" --> D["寻找解密侧载体: 旧版明文固件 / Bootloader / 升级工具"]
    C -- "否: 排查压缩或CBC/AEAD模式" --> D
    D --> E["导入 Ghidra 执行静态分析"]
    E --> F["字节特征搜索 AES S-Box 与 Rcon 常量"]
    F --> G["沿 XREF 交叉引用定位解密循环与密钥来源"]
    G --> H["验证方案缺陷并输出蓝队加固建议"]
```

> [!TIP]
> **逆向视角衔接**：在真实固件审计中，**黑盒结构分析（步骤 B）与白盒反编译（步骤 E–G）必须相互印证**。如果你在黑盒阶段已经发现加密固件按 16 字节对齐且存在大量重复密文块，就能在打开 Ghidra 之前提前锁定方向——你接下来要找的极大概率是一个分组大小为 16 字节（如 AES）、且工作在 ECB 模式的对称加密例程，而不是流密码（RC4/ChaCha20）或带随机 IV 的 CBC/GCM 模式。

---

## 二、AES-ECB 模式的结构性缺陷：从香农熵到 16 字节重复块指纹

为什么原视频在简介中专门附上了 **AES ECB（Electronic Codebook，电子密码本）** 的维基百科词条？因为 **ECB 是嵌入式厂商最常误用、同时也是逆向分析中最容易“自我暴露”的分组密码模式**。

### 1. ECB 与 CBC 的底层差异图解

AES 每次固定处理 **128 位（16 字节）** 的数据块。如果一份嵌入式固件有 2 MB，程序必须把这 2 MB 拆成十几万个 16 字节明文块 $P_0, P_1, P_2, \dots$，再决定如何把它们串联起来加密：

```text
【不安全】AES-ECB（电子密码本模式）：各块完全独立，缺乏扩散关联
   明文块 P0 (0x00*16)         明文块 P1 (0x00*16)         明文块 P2 (0xFF*16)
           │                           │                           │
           ▼                           ▼                           ▼
   ┌───────────────┐           ┌───────────────┐           ┌───────────────┐
   │  AES_Enc(K)   │           │  AES_Enc(K)   │           │  AES_Enc(K)   │
   └───────────────┘           └───────────────┘           └───────────────┘
           │                           │                           │
           ▼                           ▼                           ▼
   密文块 C0 = 0e00e96f...     密文块 C1 = 0e00e96f...     密文块 C2 = 856e3cb8...
   (注意：P0 == P1 必然导致 C0 == C1，固件内部的零填充与分区边界一览无余！)

------------------------------------------------------------------------------

【安全对照】AES-CBC（密文分组链接模式）：引入随机 IV 并与前一块密文链式异或
   随机 IV ──┐                 ┌── 密文块 C0 ──┐           ┌── 密文块 C1 ──┐
             ▼                 │               ▼           │               ▼
   P0 ────►(XOR)               │   P1 ───────►(XOR)        │   P2 ───────►(XOR)
             │                 │               │           │               │
             ▼                 │               ▼           │               ▼
     ┌───────────────┐         │       ┌───────────────┐   │       ┌───────────────┐
     │  AES_Enc(K)   │         │       │  AES_Enc(K)   │   │       │  AES_Enc(K)   │
     └───────────────┘         │       └───────────────┘   │       └───────────────┘
             │                 │               │           │               │
             └────► C0 ────────┘               └───► C1 ───┘               └──► C2
   (即使 P0 == P1，只要 IV 随机且不可预测，C0 与 C1 也呈现完全不同的伪随机字节流)
```

### 2. 为什么嵌入式固件在 ECB 模式下比普通文档更“透明”？

在计算机密码学教材中，讲到 ECB 模式缺陷时最著名的例子是“ECB 企鹅图”（用 AES-ECB 加密 Linux 企鹅位图后，企鹅轮廓依然清晰可见）。而在**嵌入式固件**中，这种结构泄漏往往比图片更剧烈，原因在于嵌入式 Flash 镜像天然充斥着大量高度重复的 16 字节块：

- **段对齐零填充（Zero Padding）**：编译器为了满足页对齐（如 4 KB / 64 KB）或 `.bss` 节初始化，会在代码段和数据段之间插入成百上千个连续的全 `0x00` 字节。
- **未编程 NOR Flash 擦除区**：NOR Flash 擦除后的默认比特态是全 `1`（即 `0xFF`），很多打包脚本会直接将空闲扇区以 `0xFF` 填满至固定镜像大小。
- **重复结构体数组与向量表**：例如空的中断向量表项、填充的配置文件模板或重复的表项默认值。

当这些固件镜像经过 AES-ECB 加密后，在十六进制编辑器或 `hexdump` 中观察时，原本“随机无序”的密文里会突然出现大片**每 16 字节精确循环一次的相同密文块**。即便分析者一丁点密钥都不知道，也能立刻推断出：
1. **加密算法分组长度**：重复周期为 16 字节指向 AES / Camellia / SM4，若为 8 字节则指向 DES / 3DES / Blowfish。
2. **明文头部精确长度**：重复的 16 字节块从文件哪个偏移开始整齐对齐（例如偏移 `0x0c` 或 `0x20`），前面的字节往往就是**未加密的固件头部**（包含 Magic 魔数、版本号、校验和或载荷长度）。
3. **缺少完整性保护时的篡改风险（密文可延展性）**：如果固件只有 ECB 加密而没有覆盖全文的签名或 MAC，任意删除、复制或调换 16 字节密文块位置都不会被 AES 解密器本身报错，设备仍会照常解出混乱但“语法合法”的数据。

---

## 三、在 Ghidra 中快速定位密码学函数与固件解密逻辑

在黑盒阶段确认了加密固件采用分组密码（疑似 AES-ECB）之后，下一步便是拿到负责解密的二进制主体（例如 Bootloader 转储、未加密的历史固件镜像或官方升级程序），导入 **Ghidra** 进行白盒逆向分析。

面对几百 KB 到数 MB、且已经被 `strip` 抹除全部函数名的固件二进制，如何在几分钟内精准找到加密/解密函数？实战中有三条最高效的定位路径：

### 路径一：搜索密码学魔数常量（Crypto Constants）

只要固件使用的是软件实现的标准密码算法（而非芯片专用硬件加密外设），内存中就几乎必然存在无法伪装的**数学常量表**。在 Ghidra 菜单栏点击 **`Search -> For Bytes...`**（或安装社区插件 FindCrypt-Ghidra），搜索以下十六进制字节序列：

| 目标算法 / 组件 | 核心特征字节（Hex，前 16 字节） | 逆向定位价值 |
| :--- | :--- | :--- |
| **AES 正向 S-Box** | `63 7c 77 7b f2 6b 6f c5 30 01 67 2b fe d7 ab 76` | 命中标准 AES 加密（或密钥扩展 KeyExpansion）表 |
| **AES 逆向 S-Box** | `52 09 6a d5 30 36 a5 38 bf 40 a3 9e 81 f3 d7 fb` | 命中标准 AES 解密函数（ECB/CBC 解密侧必用） |
| **AES Rcon（轮常量）** | `01 02 04 08 10 20 40 80 1b 36` | 命中 AES 密钥调度函数，沿其调用者可直接找到**明文密钥输入参数** |
| **SHA-256 初始向量** | `67 e6 09 6a 85 ae 67 bb`（小端序 `0x6a09e667`） | 命中固件完整性哈希校验或密钥派生（KDF）函数 |

找到常量表地址后，选中该标签按下快捷键 **`Ctrl + Shift + F`**（Show References to Address）查看 **交叉引用（XREF）**，一步就能跳转到引用这张 S-Box 表的底层汇编函数！

### 路径二：从升级报错字符串与固件头魔数向上回溯

很多工业网关固件的 Bootloader 或 Web 升级 CGI 程序为了方便现场排错，会保留大量英文日志字符串，例如：
- `"Invalid firmware header"` / `"Firmware checksum error"` / `"Decryption failed"`
- 固件头部 4 字节魔数（例如在文件偏移 `0x00` 观察到的 ASCII 标志）

在 Ghidra 中打开 **`Window -> Defined Strings`** 过滤 `firmware`、`upgrade`、`decrypt`、`aes`、`header` 等关键词，查看字符串的 XREF，往往能直接落入整个固件升级处理函数的主干流程。

### 路径三：在反编译伪代码中识别“ECB 块循环指纹”

当你沿着 S-Box 的 XREF 向上追溯一层，看到调用底层块变换函数的外层循环时，观察 Ghidra Decompiler 生成的伪代码，就能一眼区分工作模式：

- **典型 ECB 解密循环特征**：
  ```c
  for (offset = 0; offset + 0x10 <= payload_len; offset += 0x10) {
      aes_decrypt_block(fw_buf + offset, round_keys); // 仅依赖当前 16 字节块和轮密钥，无 IV/链式异或！
  }
  ```
- **典型 CBC 解密循环特征**：每次调用 `aes_decrypt_block` 后，必有一段 16 字节逐字节（或 4 个 `uint32_t`）与**前一个密文块（或初始 IV）**做 `^`（XOR）运算的代码。

> [!TIP]
> **逆向视角衔接（衔接第 2 课 SVD-Loader）**：如果你在固件中搜不到任何 AES S-Box，但黑盒分析又高度怀疑是 AES 加密，先别急着认为算法是自研的！在现代 ARM Cortex-M / SoC 芯片上，厂商可能调用了**片上硬件 AES 外设（Hardware Crypto Engine）**，或是把查表优化成了 **4 张 1024 字节的 T-Table**。此时只要按第 2 课学过的 SVD-Loader 方法，查看外设 MMIO 地址空间中是否引用了 `CRYP` / `AES` 控制寄存器，同样能迅速锁定硬件加解密调用点。

---

## 四、本地可复现实战：构建教学固件、ECB 指纹检测与静态密码学特征定位

为了让你无需真实工业网关硬件也能把本课的核心分析流程从头到尾亲手走一遍，我们在本地 Linux 环境中构建两个**完全无害、零第三方依赖**的教学实验：
1. **实验 A（黑盒密文审计）**：用纯 Python 3 实现符合 FIPS-197 标准的 AES-128 加密器，构造一份带 **12 字节非对齐明文头 + 代码区 + `0x00` 填充区 + `0xFF` 擦除区** 的模拟嵌入式固件，对比 ECB 与 CBC 加密后的香农熵与滑动对齐重复块检测结果。
2. **实验 B（白盒无符号静态定位）**：编写并编译一个抹除全部符号表（`gcc -O1 -s`）的 C 语言固件升级校验模拟程序，复现 Ghidra 的字节常量扫描与 XREF 回溯流程，从 stripped 二进制的 `.rodata` 与反汇编指令中精准还原 S-Box 引用、ECB 步长循环及硬编码教学密钥位置。

### 实验 A：AES-128-ECB 与 CBC 固件密文结构对比审计

将下方脚本保存为 `fw_ecb_audit.py` 并运行：

```python
#!/usr/bin/env python3
"""
教学演示脚本：构造无害模拟嵌入式固件，对比 AES-128-ECB 与 AES-128-CBC 加密后的
香农熵分布与 16 字节重复密文块（ECB 模式结构泄漏）检测。
零第三方依赖，基于 FIPS-197 标准实现核心 AES-128 单块加密。
"""
import math
import struct
from collections import Counter

# FIPS-197 标准 AES 正向 S-Box（256 字节）
SBOX = [
    0x63,0x7c,0x77,0x7b,0xf2,0x6b,0x6f,0xc5,0x30,0x01,0x67,0x2b,0xfe,0xd7,0xab,0x76,
    0xca,0x82,0xc9,0x7d,0xfa,0x59,0x47,0xf0,0xad,0xd4,0xa2,0xaf,0x9c,0xa4,0x72,0xc0,
    0xb7,0xfd,0x93,0x26,0x36,0x3f,0xf7,0xcc,0x34,0xa5,0xe5,0xf1,0x71,0xd8,0x31,0x15,
    0x04,0xc7,0x23,0xc3,0x18,0x96,0x05,0x9a,0x07,0x12,0x80,0xe2,0xeb,0x27,0xb2,0x75,
    0x09,0x83,0x2c,0x1a,0x1b,0x6e,0x5a,0xa0,0x52,0x3b,0xd6,0xb3,0x29,0xe3,0x2f,0x84,
    0x53,0xd1,0x00,0xed,0x20,0xfc,0xb1,0x5b,0x6a,0xcb,0xbe,0x39,0x4a,0x4c,0x58,0xcf,
    0xd0,0xef,0xaa,0xfb,0x43,0x4d,0x33,0x85,0x45,0xf9,0x02,0x7f,0x50,0x3c,0x9f,0xa8,
    0x51,0xa3,0x40,0x8f,0x92,0x9d,0x38,0xf5,0xbc,0xb6,0xda,0x21,0x10,0xff,0xf3,0xd2,
    0xcd,0x0c,0x13,0xec,0x5f,0x97,0x44,0x17,0xc4,0xa7,0x7e,0x3d,0x64,0x5d,0x19,0x73,
    0x60,0x81,0x4f,0xdc,0x22,0x2a,0x90,0x88,0x46,0xee,0xb8,0x14,0xde,0x5e,0x0b,0xdb,
    0xe0,0x32,0x3a,0x0a,0x49,0x06,0x24,0x5c,0xc2,0xd3,0xac,0x62,0x91,0x95,0xe4,0x79,
    0xe7,0xc8,0x37,0x6d,0x8d,0xd5,0x4e,0xa9,0x6c,0x56,0xf4,0xea,0x65,0x7a,0xae,0x08,
    0xba,0x78,0x25,0x2e,0x1c,0xa6,0xb4,0xc6,0xe8,0xdd,0x74,0x1f,0x4b,0xbd,0x8b,0x8a,
    0x70,0x3e,0xb5,0x66,0x48,0x03,0xf6,0x0e,0x61,0x35,0x57,0xb9,0x86,0xc1,0x1d,0x9e,
    0xe1,0xf8,0x98,0x11,0x69,0xd9,0x8e,0x94,0x9b,0x1e,0x87,0xe9,0xce,0x55,0x28,0xdf,
    0x8c,0xa1,0x89,0x0d,0xbf,0xe6,0x42,0x68,0x41,0x99,0x2d,0x0f,0xb0,0x54,0xbb,0x16,
]
RCON = [0x01, 0x02, 0x04, 0x08, 0x10, 0x20, 0x40, 0x80, 0x1b, 0x36]

def xtime(a: int) -> int:
    """GF(2^8) 有限域乘以 x（不可约多项式 0x11b）。"""
    return ((a << 1) ^ 0x1b) & 0xff if (a & 0x80) else (a << 1)

def expand_key_128(key: bytes) -> list[list[int]]:
    """AES-128 密钥扩展：生成 11 组 16 字节轮密钥。"""
    w = [list(key[i:i+4]) for i in range(0, 16, 4)]
    for i in range(4, 44):
        temp = w[i - 1][:]
        if i % 4 == 0:
            temp = [SBOX[b] for b in temp[1:] + temp[:1]]  # RotWord + SubWord
            temp[0] ^= RCON[i // 4 - 1]                     # 异或轮常量 Rcon
        w.append([w[i - 4][j] ^ temp[j] for j in range(4)])
    return [[b for word in w[r:r+4] for b in word] for r in range(0, 44, 4)]

def aes128_encrypt_block(block: bytes, round_keys: list[list[int]]) -> bytes:
    """对单个 16 字节明文块执行标准 10 轮 AES-128 加密。"""
    s = [block[i] ^ round_keys[0][i] for i in range(16)]    # 初始轮密钥加
    for r in range(1, 11):
        s = [SBOX[b] for b in s]                            # SubBytes 字节替换
        # ShiftRows 行移位（AES 状态矩阵采用列主序存储）
        s = [
            s[0], s[5], s[10], s[15],
            s[4], s[9], s[14], s[3],
            s[8], s[13], s[2], s[7],
            s[12], s[1], s[6], s[11],
        ]
        if r < 10:
            # MixColumns 列混合（最后一轮跳过）
            for c in range(0, 16, 4):
                a0, a1, a2, a3 = s[c:c+4]
                t = a0 ^ a1 ^ a2 ^ a3
                s[c]   ^= t ^ xtime(a0 ^ a1)
                s[c+1] ^= t ^ xtime(a1 ^ a2)
                s[c+2] ^= t ^ xtime(a2 ^ a3)
                s[c+3] ^= t ^ xtime(a3 ^ a0)
        rk = round_keys[r]
        s = [s[i] ^ rk[i] for i in range(16)]               # AddRoundKey
    return bytes(s)

def encrypt_ecb(payload: bytes, rks: list[list[int]]) -> bytes:
    """不安全的 ECB 模式：每 16 字节独立加密，无链式关联。"""
    return b"".join(aes128_encrypt_block(payload[i:i+16], rks) for i in range(0, len(payload), 16))

def encrypt_cbc(payload: bytes, rks: list[list[int]], iv: bytes) -> bytes:
    """CBC 模式对照：当前明文块先与前一个密文块异或后再加密。"""
    out, prev = bytearray(), iv
    for i in range(0, len(payload), 16):
        xored = bytes(payload[i+j] ^ prev[j] for j in range(16))
        ct = aes128_encrypt_block(xored, rks)
        out.extend(ct)
        prev = ct
    return bytes(out)

def shannon_entropy(data: bytes) -> float:
    """计算字节序列的香农熵（理论范围 0.0 ~ 8.0 bits/byte）。"""
    counts = Counter(data)
    total = len(data)
    return -sum((c / total) * math.log2(c / total) for c in counts.values())

def audit_image(label: str, blob: bytes, block_size: int = 16) -> None:
    """滑动枚举对齐偏移 0..15，检测 16 字节重复密文块指纹。"""
    best_off, best_dups, best_cnt = 0, 0, Counter()
    for off in range(block_size):
        blocks = [blob[i:i+block_size] for i in range(off, len(blob) - block_size + 1, block_size)]
        cnt = Counter(blocks)
        dups = sum(c - 1 for c in cnt.values() if c > 1)
        if dups > best_dups:
            best_off, best_dups, best_cnt = off, dups, cnt
    print(f"=== {label} ===")
    print(f"  总长度: {len(blob)} 字节 | 整体香农熵: {shannon_entropy(blob):.4f} bits/byte")
    print(f"  代码区熵(0x0c..0xdc): {shannon_entropy(blob[12:220]):.4f} bits/byte")
    print(f"  最佳对齐偏移: 0x{best_off:02x} | 重复 16 字节块总数: {best_dups}")
    for blk, c in best_cnt.most_common(2):
        if c > 1:
            print(f"    重复密文块 {blk.hex()} -> 出现 {c} 次")

if __name__ == "__main__":
    # 1. 使用 FIPS-197 官方标准测试向量校验实现无误
    tv_ct = aes128_encrypt_block(
        bytes.fromhex("00112233445566778899aabbccddeeff"),
        expand_key_128(bytes.fromhex("000102030405060708090a0b0c0d0e0f")),
    )
    assert tv_ct.hex() == "69c4e0d86a7b0430d8cdb78070b4c55a"
    print("[+] AES-128 FIPS-197 官方测试向量校验通过!\n")

    # 2. 构造无害模拟固件：未加密 12 字节头 + 代码区 + 40 块 0x00 填充 + 24 块 0xFF 擦除区
    plain_code = b"DEMO_GW_BOOT_v1.0|INIT_UART0|INIT_ETH0|READY\x00" + bytes(range(16, 176))
    plain_code += b"\x00" * ((16 - len(plain_code) % 16) % 16)
    payload = plain_code + (b"\x00" * 16 * 40) + (b"\xff" * 16 * 24)

    rks = expand_key_128(b"LAB_TEACHING_KEY")
    header = struct.pack("<4sII", b"FWHD", 0x00010002, len(payload))
    iv = bytes.fromhex("a1b2c3d4e5f60718293a4b5c6d7e8f90")

    audit_image("AES-128-ECB 加密固件", header + encrypt_ecb(payload, rks))
    print()
    audit_image("AES-128-CBC 加密固件（安全模式对照）", header + encrypt_cbc(payload, rks, iv))
```

在本地终端运行 `python3 fw_ecb_audit.py`，得到如下实测输出：

```text
[+] AES-128 FIPS-197 官方测试向量校验通过!

=== AES-128-ECB 加密固件 ===
  总长度: 1244 字节 | 整体香农熵: 5.7838 bits/byte
  代码区熵(0x0c..0xdc): 7.0776 bits/byte
  最佳对齐偏移: 0x0c | 重复 16 字节块总数: 62
    重复密文块 0e00e96f881702f4c5fae878135f357e -> 出现 40 次
    重复密文块 856e3cb8a60b83d50b730e077fb9dadb -> 出现 24 次

=== AES-128-CBC 加密固件（安全模式对照） ===
  总长度: 1244 字节 | 整体香农熵: 7.8487 bits/byte
  代码区熵(0x0c..0xdc): 6.9827 bits/byte
  最佳对齐偏移: 0x00 | 重复 16 字节块总数: 0
```

请注意输出中两个极富价值的逆向洞察：
1. **滑动偏移精准锁出了未加密固件头长度**：由于我们在密文前故意放了一个 12 字节（`0x0c`）的明文头，如果只从偏移 `0x00` 机械地按 16 字节切分，就会完全错位；但滑动枚举 `0..15` 后，程序瞬间在 **`0x0c`** 捕获了全部 62 个重复密文块，直接暴露出“前 12 字节是未加密头部，加密载荷从 `0x0c` 开始”！
2. **ECB 拉低了整体香农熵并彻底暴露内部结构**：同一份 1244 字节固件，CBC 加密后整体熵高达 `7.8487` 且零重复块；而 ECB 加密后不仅整体熵骤降至 `5.7838`，更精确泄露了固件内部存在 `40` 块全零填充区与 `24` 块全 `0xFF` 擦除扇区。

### 实验 B：无符号（Stripped）二进制中的 S-Box 搜索与 XREF 逆向定位

接下来我们模拟在 Ghidra 中打开一个**已剥离所有函数名与调试符号**的固件升级校验程序 `fw_updater_stub.c`：

```c
/*
 * 本地教学模拟程序：模拟无符号表（stripped）的嵌入式固件升级校验模块
 * 仅演示 Ghidra / 静态特征扫描如何识别 AES S-Box 常量与 ECB 块处理循环。
 */
#include <stdint.h>
#include <stdio.h>
#include <string.h>

/* FIPS-197 标准 AES 正向 S-Box（静态逆向中极易被特征扫描捕获的 .rodata 常量表） */
static const uint8_t AES_SBOX[256] = {
    0x63,0x7c,0x77,0x7b,0xf2,0x6b,0x6f,0xc5,0x30,0x01,0x67,0x2b,0xfe,0xd7,0xab,0x76,
    0xca,0x82,0xc9,0x7d,0xfa,0x59,0x47,0xf0,0xad,0xd4,0xa2,0xaf,0x9c,0xa4,0x72,0xc0,
    0xb7,0xfd,0x93,0x26,0x36,0x3f,0xf7,0xcc,0x34,0xa5,0xe5,0xf1,0x71,0xd8,0x31,0x15,
    0x04,0xc7,0x23,0xc3,0x18,0x96,0x05,0x9a,0x07,0x12,0x80,0xe2,0xeb,0x27,0xb2,0x75,
    0x09,0x83,0x2c,0x1a,0x1b,0x6e,0x5a,0xa0,0x52,0x3b,0xd6,0xb3,0x29,0xe3,0x2f,0x84,
    0x53,0xd1,0x00,0xed,0x20,0xfc,0xb1,0x5b,0x6a,0xcb,0xbe,0x39,0x4a,0x4c,0x58,0xcf,
    0xd0,0xef,0xaa,0xfb,0x43,0x4d,0x33,0x85,0x45,0xf9,0x02,0x7f,0x50,0x3c,0x9f,0xa8,
    0x51,0xa3,0x40,0x8f,0x92,0x9d,0x38,0xf5,0xbc,0xb6,0xda,0x21,0x10,0xff,0xf3,0xd2,
    0xcd,0x0c,0x13,0xec,0x5f,0x97,0x44,0x17,0xc4,0xa7,0x7e,0x3d,0x64,0x5d,0x19,0x73,
    0x60,0x81,0x4f,0xdc,0x22,0x2a,0x90,0x88,0x46,0xee,0xb8,0x14,0xde,0x5e,0x0b,0xdb,
    0xe0,0x32,0x3a,0x0a,0x49,0x06,0x24,0x5c,0xc2,0xd3,0xac,0x62,0x91,0x95,0xe4,0x79,
    0xe7,0xc8,0x37,0x6d,0x8d,0xd5,0x4e,0xa9,0x6c,0x56,0xf4,0xea,0x65,0x7a,0xae,0x08,
    0xba,0x78,0x25,0x2e,0x1c,0xa6,0xb4,0xc6,0xe8,0xdd,0x74,0x1f,0x4b,0xbd,0x8b,0x8a,
    0x70,0x3e,0xb5,0x66,0x48,0x03,0xf6,0x0e,0x61,0x35,0x57,0xb9,0x86,0xc1,0x1d,0x9e,
    0xe1,0xf8,0x98,0x11,0x69,0xd9,0x8e,0x94,0x9b,0x1e,0x87,0xe9,0xce,0x55,0x28,0xdf,
    0x8c,0xa1,0x89,0x0d,0xbf,0xe6,0x42,0x68,0x41,0x99,0x2d,0x0f,0xb0,0x54,0xbb,0x16
};

/* 反面教材：硬编码在二进制 .rodata 节中的静态教学密钥 */
static const uint8_t HARDCODED_DEMO_KEY[16] = "LAB_TEACHING_KEY";

/* 模拟单块 16 字节变换函数（真实固件此处对应完整 AES 单块加/解密例程） */
__attribute__((noinline))
static void transform_block_16(uint8_t *blk, const uint8_t *key) {
    for (int i = 0; i < 16; i++) {
        blk[i] = AES_SBOX[(uint8_t)(blk[i] ^ key[i])];
    }
}

/* 典型的 ECB 模式循环：每次步进固定 0x10 字节，块间无任何 IV/密文链式依赖 */
__attribute__((noinline))
static void process_firmware_ecb(uint8_t *buf, size_t len) {
    for (size_t off = 0; off + 16 <= len; off += 16) {
        transform_block_16(buf + off, HARDCODED_DEMO_KEY);
    }
}

int main(void) {
    uint8_t sample_fw[32] = "DEMO_FW_BLOCK_01DEMO_FW_BLOCK_01";
    process_firmware_ecb(sample_fw, sizeof(sample_fw));
    printf("[FW-Audit] Block0 == Block1 ? %s\n",
           memcmp(sample_fw, sample_fw + 16, 16) == 0 ? "YES (ECB Pattern!)" : "NO");
    return 0;
}
```

使用 `-O1 -s` 编译并抹除全部符号表，然后运行与 Ghidra `Search -> For Bytes` 等价的常量特征扫描脚本 `find_crypto_sig.py`：

```bash
gcc -O1 -s -o fw_updater_stub fw_updater_stub.c
./fw_updater_stub
```

```python
#!/usr/bin/env python3
"""模拟 Ghidra Search -> For Bytes / FindCrypt 对无符号二进制的密码学常量扫描。"""
from pathlib import Path

SIGNATURES = {
    "AES Forward S-Box (前16字节)": bytes.fromhex("637c777bf26b6fc53001672bfed7ab76"),
    "AES Inverse S-Box (前16字节)": bytes.fromhex("52096ad53036a538bf40a39e81f3d7fb"),
    "AES Rcon (10轮常量)":          bytes.fromhex("01020408102040801b36"),
}

data = Path("fw_updater_stub").read_bytes()
print(f"[*] 正在扫描目标二进制 ({len(data)} 字节, stripped ELF)...")
for name, sig in SIGNATURES.items():
    idx = data.find(sig)
    if idx != -1:
        print(f"[+] 命中特征: {name} -> 文件偏移 0x{idx:x}")
```

实测终端输出与随后用 `objdump -d` / `objdump -s -j .rodata` 复现的 Ghidra XREF 回溯链如下：

```text
[FW-Audit] Block0 == Block1 ? YES (ECB Pattern!)
[*] 正在扫描目标二进制 (14472 字节, stripped ELF)...
[+] 命中特征: AES Forward S-Box (前16字节) -> 文件偏移 0x2080
```

拿到 `0x2080` 后，在 Ghidra 中对其按 `Ctrl + Shift + F` 查看交叉引用（或在终端执行 `objdump -d fw_updater_stub | grep -A 35 2080`），立刻看到如下清晰的三级逆向证据链：

```asm
; 第一步：命中引用 0x2080 (AES_SBOX) 的底层单块变换函数（起始于 0x1189）
118e: lea    0xeeb(%rip),%rcx        # 加载 0x2080 -> AES_SBOX 基址
1195: movzbl (%rdi,%rax,1),%edx      # 读取输入块第 i 字节
1199: xor    (%rsi,%rax,1),%dl       # 与第 2 个参数 (key) 异或
119f: movzbl (%rcx,%rdx,1),%edx      # 查表 AES_SBOX[...]
...
11aa: cmp    $0x10,%rax              # 循环 16 次 -> 确认为 16 字节分组处理

; 第二步：沿 0x1189 的调用者 XREF 向上追溯一层，命中外层固件循环（起始于 0x11b1）
11c8: lea    0xe91(%rip),%r13        # 加载 0x2060 -> 固定常量地址（高度疑似密钥！）
11cf: lea    -0x10(%r12,%rbx,1),%rdi # 第 1 参数：指向当前 16 字节固件块
11d4: mov    %r13,%rsi               # 第 2 参数：传入 0x2060 常量指针
11d7: call   1189                    # 调用单块处理函数
11dc: add    $0x10,%rbx              # 每次步进 0x10 字节，无任何 IV 或密文链式异或 -> 确认为 ECB 模式！
```

最后查看 `.rodata` 的 `0x2060` 偏移（对应 Ghidra 的 Listing 视图跳转到 `0x2060`）：

```text
 2060 4c41425f 54454143 48494e47 5f4b4559  LAB_TEACHING_KEY
 2080 637c777b f26b6fc5 3001672b fed7ab76  c|w{.ko.0.g+...v
```

即使原始可执行文件已经彻底剥离符号表，我们依然只用了不到 1 分钟，就通过 **`S-Box 常量 -> XREF 单块函数 -> 调用者 ECB 循环 -> 硬编码密钥指针`** 完整还原了整套固件加密逻辑！

> [!WARNING]
> **常见坑点与避坑指南**：
> 1. **误把高熵压缩数据当成加密固件**：`gzip`、`LZMA`、`xz`、`SquashFS` 压缩后的二进制同样具有 `7.9+ bits/byte` 的高香农熵。逆向的第一步务必先用 `binwalk` 扫描常见压缩魔数并检查头部字节，避免对着一段普通 LZMA 压缩包苦找 AES 密钥。
> 2. **忽略固件头部偏移导致 ECB 扫描漏报**：真实工业设备固件几乎都在密文前拼接了 4–256 字节不等的明文头部（Magic、CRC32、型号 ID、长度等）。若头部长度不是 16 的整数倍（如本实验的 12 字节），直接从偏移 `0` 按 16 字节切分会出现 0 个重复块——一定要像实验 A 那样对 `0..15` 全部对齐偏移执行滑动扫描。
> 3. **把“自定义密钥派生”错认为“明文硬编码密钥”**：部分稍规范的固件不会直接把最终 AES 密钥明文写在 `.rodata` 里，而是先对一段种子字符串、MAC 地址或固定盐值做 SHA-256 / MD5 / PBKDF2 运算再送入 `AES_set_decrypt_key`。在 Ghidra 里务必追到真正传入 `KeyExpansion` 的那段内存缓冲区来源。

---

## 五、蓝队防御与安全固件架构加固指南

从大学计算机安全课程与嵌入式产品安全研发视角看，拆解一套脆弱的固件加密方案，最终目的是为了**不再重蹈覆辙**。针对本课暴露出的三大经典反模式，蓝队与嵌入式安全工程师应当按以下四层防御标准重构固件更新体系：

| 脆弱反模式（本课剖析） | 安全风险本质 | 蓝队标准加固方案 |
| :--- | :--- | :--- |
| **使用 AES-ECB 模式加密固件** | 泄漏零填充与分区结构；密文可被按块重排或截断而不触发加密层报错 | 全面改用 **AEAD（认证加密）** 算法，如 **AES-256-GCM** 或 **ChaCha20-Poly1305**，每次固件构建生成唯一随机 Nonce/IV |
| **仅加密、不校验数字签名** | 混淆了“机密性（Confidentiality）”与“完整性/真实性（Integrity/Authenticity）”；密钥一旦泄露即可伪造任意固件 | 实施 **Secure Boot（安全启动）**：先用固化在 Boot ROM/OTP 中的厂商公钥验证固件包的 **非对称数字签名（ECDSA P-256 / Ed25519 / RSA-PSS）**，验签通过后再解密和写入 Flash |
| **密钥硬编码在 Bootloader 或旧固件中** | 任何获取 Flash 转储或历史明文固件的分析者均可静态提取全产品线通用密钥 | 将解密主密钥烧录至芯片 **OTP eFuse / 硬件加密引擎密钥槽 / TrustZone / 安全元件（SE）**，配置硬件熔丝禁止 CPU 直接读出密钥明文，只允许调用硬件外设加解密 |
| **允许任意刷回历史旧版固件** | 即使新版修复了固件加密缺陷，设备仍可能被降级刷回存在已知漏洞或明文逻辑的旧版本 | 引入 **防回滚计数器（Anti-Rollback Counter）**：在芯片一次性可编程熔丝（OTP）中维护单调递增的安全版本号，Bootloader 拒绝加载低于当前安全版本的任何镜像 |

> [!TIP]
> **逆向与防御的终极共识**：对于绝大多数商业和工业嵌入式设备而言，**阻止未授权固件运行（签名验证 / Secure Boot）比隐藏固件内容（固件加密）更基础、也更可靠**。因为签名验证只需要在设备里存放“公开也不怕泄露”的**公钥**，而私钥永远安全地锁在厂商离线 HSM 签名服务器中！

---

## 课后动手小练习

### 练习 1：手动追踪自定义头部长度下的 ECB 块对齐
假设你在一次授权固件安全审计中拿到一份 `encrypted_fw.bin`，前 20 字节是未加密头部（包含 4 字节魔数 + 16 字节设备型号字符串），从偏移 `0x14` 开始采用 AES-128-ECB 加密。如果你直接使用简单的 `chunks = [data[i:i+16] for i in range(0, len(data), 16)]` 去统计重复块，为什么可能会漏检或统计失真？应当如何修改切片起始位置？

<details><summary>点击查看参考答案与解析</summary>

1. **漏检原因**：偏移 `0x14`（十进制 `20`）除以 `16` 余数为 **`4`**。如果从偏移 `0` 开始按 16 字节切块，切出来的窗口边界是 `[0..16), [16..32), [32..48)...`，而真实密文块的边界是 `[20..36), [36..52), [52..68)...`。每个切片都会横跨两个相邻密文块（前 4 字节属于上一块，后 12 字节属于下一块）。虽然连续全零填充区内部仍然可能出现周期性重复，但只要相同明文块**不连续相邻**（例如分散在不同节区末尾的对齐填充块），错位切片就会因为拼接了不同的相邻前导字节而彻底漏检！
2. **正确做法**：像实验 A 中的 `audit_image()` 一样，循环枚举全部 16 种模 16 剩余类偏移 `off in range(16)`，找出使重复 16 字节块数量达到峰值的 `best_off`（本例为 `best_off = 4`，即头部长度满足 `header_len % 16 == 4`），再结合前部十六进制结构确认精确头部长度为 `0x14`（20 字节）。

</details>

### 练习 2：扩展实验 A——亲手验证 AES-ECB 的“密文块调换（Cut-and-Paste）”风险
在实验 A 的 `fw_ecb_audit.py` 中，如果我们给纯加密固件（没有 MAC 或数字签名保护）写一个解密函数，并把 AES-128-ECB 密文载荷的第 0 块（前 16 字节）与第 1 块（第 16–31 字节）互换位置后再解密，会发生什么现象？如果在 AES-128-CBC 模式下做同样的两块互换，解密结果又会如何不同？请先推导原理，再写出验证思路。

<details><summary>点击查看参考答案与解析</summary>

1. **AES-ECB 下的结果**：
   - 由于 ECB 各块完全独立，$P'_0 = D_K(C_1) = P_1$，$P'_1 = D_K(C_0) = P_0$，后续所有块 $P_2, P_3, \dots$ **丝毫不受影响**！
   - 这意味着攻击者无需知道密钥 $K$，就可以精准地把固件里已有的某些 16 字节密文块复制到其他偏移（例如用已知为全零或 `NOP` 指令的密文块覆盖某些数据块），而纯 ECB 解密器完全察觉不到异常。
2. **AES-CBC 下的结果**：
   - CBC 解密公式为 $P_i = D_K(C_i) \oplus C_{i-1}$（其中 $C_{-1} = IV$）。
   - 互换 $C_0$ 和 $C_1$ 后，$P'_0 = D_K(C_1) \oplus IV$（乱码）、$P'_1 = D_K(C_0) \oplus C_1$（乱码）、$P'_2 = D_K(C_2) \oplus C_0$（原本应异或 $C_1$，导致明文按比特被 $C_0 \oplus C_1$ 翻转破坏），从 $P_3$ 起恢复正常。
   - **重要安全提醒**：虽然 CBC 破坏了互换块内容，但**CBC 本身依然不提供完整性认证**（经典 Padding Oracle 或针对 $IV$ 的比特翻转依然可以定向修改 $P_0$）！因此工程实践必须使用 **AEAD（如 AES-GCM）或“先验签再解密”**。

</details>

### 练习 3：识别 Ghidra 中的 AES-CBC 与 AES-ECB 反编译差异
在 Ghidra 反编译一个未知嵌入式固件的解密函数时，你看到了下面这段简化伪代码。请判断它更接近 **ECB** 还是 **CBC** 模式，并指出哪两行代码是决定性证据：

```c
void sub_8004120(uint8_t *buf, uint32_t len, const uint8_t *key, const uint8_t *iv) {
    uint8_t prev[16];
    uint8_t saved[16];
    uint32_t rkeys[44];
    aes128_key_expand(key, rkeys);
    memcpy(prev, iv, 16);
    for (uint32_t off = 0; off + 16 <= len; off += 16) {
        memcpy(saved, buf + off, 16);
        aes128_inv_cipher(buf + off, rkeys);
        for (int j = 0; j < 16; j++) {
            buf[off + j] ^= prev[j];
        }
        memcpy(prev, saved, 16);
    }
}
```

<details><summary>点击查看参考答案与解析</summary>

这段代码是标准的 **AES-128-CBC 解密函数**（不是 ECB）。决定性证据有三处：
1. **初始向量初始化**：函数接收 16 字节 `iv` 并拷贝到状态变量 `prev[16]` 中。
2. **保存当前密文块**：在原地调用 `aes128_inv_cipher` 覆盖 `buf + off` 之前，先用 `memcpy(saved, buf + off, 16)` 备份了当前密文块 $C_i$。
3. **解密后链式异或与状态滚动**：单块解密完成后立刻执行 `buf[off + j] ^= prev[j]`（即计算 $D_K(C_i) \oplus C_{i-1}$），再将 `saved` 拷贝进 `prev` 供下一轮使用。

在逆向实战中，遇到此类 CBC 解密函数时，除了提取 `key` 之外，务必顺着 `sub_8004120` 的调用方 XREF 追查第 4 个参数 `iv` 的来源——它究竟是存储在固件头部的随机 16 字节，还是被开发商偷懒硬编码成了全零或静态常量字符串。

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[裸机 ARM 固件逆向实战：Ghidra 与 SVD-Loader 外设符号恢复](./02-bare-metal-arm-firmware-reverse-engineering-with-ghidra-an.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[硬件故障注入原理与防御：剖析 Apple AirTag 固件安全研究](./04-how-the-apple-airtags-were-hacked.md)

# 物联网固件逆向与未签名升级风险剖析（IoT Security: Backdooring a smart camera by creating a malicious firmware upgrade）

> 📍 **当前位置**：[首页](../../../README.md) › [🧭 通关向导](../../../LEARNING-PATH.md) › [阶段 5](../../README.md) › [方向目录](../README.md) › [5.5.1 嵌入式与 IoT 固件逆向（6 集）](./README.md) › 第 1 / 6 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [阶段 5：细分方向进阶（6 大方向全深度展开）](../../README.md) |
> | **所属课程** | [5.5.1 stacksmashing — Embedded & IoT Hacking（已去重）](./README.md)（第 1 / 6 课） |
> | **原视频 / 课程直达** | [YouTube: IoT Security: Backdooring a smart camera by creating a malicious firmware upgrade](https://www.youtube.com/watch?v=hV8W4o-Mu2o&list=PLniOzp3l9V80YBUmIEOG4HYxEbkixOB7T&index=1) ｜ [配套脚本仓库 wyze_scripts](https://github.com/ghidraninja/wyze_scripts/tree/master) ｜ [硬件社区资料 Xiaomi-Dafang-Hacks](https://github.com/EliasKotlyar/Xiaomi-Dafang-Hacks) |
> | **时长 / 章节范围** | 13:08（嵌入式 Linux 摄像头固件封装格式解析、只读文件系统解包、未签名刷机风险分析与安全加固） |
> | **前置知识** | Linux 命令行与启动脚本常识、十六进制与大小端序基础、Python 3 `struct`/`zlib` 基础用法 |
> | **资料溯源与严谨度标注** | 基于本集原视频元数据与对应核心逆向技术原理编写，原样本逐帧细节与偏移请对照原视频；本教材采用大学计算机安全课程与蓝队防御/审计视角编写，实操环节使用本地自建无害模拟固件（在 Linux 下通过 Python 3.12 + `mksquashfs`/`unsquashfs` 实测验证），绝不提供任何针对真实设备的远程控制载荷或恶意后门代码 |

## 本节学习目标

学完本课后，你将能够：

1. 清晰描绘典型嵌入式 Linux 物联网设备（以 Wyze Cam v2 / 君正 Ingenic MIPS 架构智能摄像头家族为代表）的 **Flash 存储分区布局** 与 **上电启动链路**（U-Boot → Linux Kernel → SquashFS 根文件系统 → 用户态初始化脚本）。
2. 独立识别并手工解析 **U-Boot Legacy `uImage` 64 字节头部结构** 与 **SquashFS 只读文件系统魔数**，理解如何使用 `binwalk`、十六进制查看器与 Python 脚本对复合固件镜像进行切片与提取。
3. 从密码学原理层面区分 **完整性校验（CRC32）** 与 **来源真实性验证（数字签名 / MAC）** 的本质鸿沟，能够准确解释“未签名固件升级包”为何会成为物联网设备的致命安全隐患，并掌握在蓝队审计中快速定位启动持久化入口（如 `/etc/init.d/rcS`）的方法。
4. 掌握现代物联网设备防范固件篡改的 **纵深防御架构**，包括硬件信任根（RoT）、安全启动链（Secure Boot）、U-Boot FIT 签名镜像、运行时只读校验（`dm-verity`）与防回滚（Anti-Rollback）机制。

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **Firmware Image** | 固件镜像 | 烧录到嵌入式设备非易失存储器（如 SPI NOR Flash）或用于 OTA/SD 卡升级的完整二进制包，通常由头部元数据与多个分区拼接而成 |
| **Bootloader (U-Boot)** | 引导加载程序 | 设备上电后最先运行的基础代码，负责初始化硬件内存/外设、检测强制升级按键或 SD 卡升级包，并将操作系统内核加载到 RAM 执行 |
| **uImage (Legacy Image)** | U-Boot 传统镜像格式 | 在原始内核或复合分区数据前附加固定 64 字节大端序头部（魔数 `0x27051956`）的封装格式，包含加载地址、入口点与双 CRC32 校验和 |
| **SquashFS** | 只读压缩文件系统 | 嵌入式 Linux 最常用的只读根文件系统（常见小端魔数 `hsqs`），体积紧凑且挂载后不可直接写入修改，常需解包重打包才能变更内容 |
| **JFFS2 / UBIFS** | 闪存日志文件系统 | 专为原始 NOR/NAND Flash 设计的**可读写**文件系统，通常用来保存摄像头的 Wi-Fi 配置、设备证书与运行日志 |
| **SPI NOR Flash** | 串行外设接口或非闪存 | 消费级智能摄像头主板上常见的 8 引脚存储芯片（容量常见 8MB/16MB），按固定块大小（如 4KB/64KB）划分多个 MTD 分区 |
| **MTD (Memory Technology Device)** | 内存技术设备子系统 | Linux 内核用于抽象管理原始 Flash 存储分区的子系统，在设备内常见 `/dev/mtd0`（bootloader）、`/dev/mtd1`（kernel）等节点 |
| **Entropy Analysis** | 熵分析 | 计算固件不同偏移区间字节随机度的静态技术：高熵区（接近 1.0）多为压缩数据或加密密文，中低熵区多为明文代码、字符串或填充字节 |
| **CRC32 Checksum** | 循环冗余校验和 | 一种线性、无密钥的差错检测算法，仅能防范存储或传输过程中的随机比特翻转，**绝不能**防止具备修改能力的攻击者重新计算并伪造合法校验值 |
| **Secure Boot / Chain of Trust** | 安全启动 / 信任链 | 从芯片只读掩膜 ROM（BootROM）和熔丝公钥哈希出发，逐级对 Bootloader、内核与文件系统进行非对称数字签名校验的防御体系 |
| **FIT Image (Flattened Image Tree)** | 扁平镜像树格式 | U-Boot 推出的新一代基于设备树语法（`.its`/`.itb`）的固件容器，原生支持 SHA-256 哈希与 RSA/ECDSA 数字签名验证 |
| **dm-verity** | 设备映射器只读完整性校验 | Linux 内核机制，通过构建哈希树（Merkle Tree）在块设备读取时实时校验只读根文件系统是否被篡改，防止离线修改 Flash 内容 |

---

## 一、嵌入式 Linux 物联网设备启动链与固件镜像全景

在前面几个阶段里，我们分析的大多是运行在桌面操作系统（Windows / Linux / macOS）上的独立应用程序（PE 或 ELF 可执行文件）。当你跨入 **硬件与嵌入式固件逆向（Hardware & Embedded Firmware Reverse Engineering）** 领域时，研究对象从“单个进程”扩展成了“**一整台微型计算机的系统镜像**”。

本课对应著名硬件安全研究员 **stacksmashing**（Thomas Roth）的经典入门视频 *IoT Security: Backdooring a smart camera by creating a malicious firmware upgrade*。原视频以市面上广泛流通、基于嵌入式 Linux 的消费级智能摄像头 **Wyze Cam v2**（与小米大方 / 小方摄像头共享相近的君正 Ingenic MIPS 硬件方案，社区长期维护开源文档 `Xiaomi-Dafang-Hacks`）作为研究对象，展示了硬件安全研究员在拿到一个官方固件升级包后，如何一步步拆解其内部封装格式、识别其仅依赖无密钥校验和的安全设计缺陷，并论证未签名固件升级机制所带来的严重供应链与物理接入风险。

在动手拆解任何一款嵌入式 Linux 物联网设备固件之前，你必须在脑中建立清晰的 **Flash 分区与启动链模型**。一块 16MB 的 SPI NOR Flash 芯片上，通常不是一整块杂乱无章的字节，而是按严格边界线性排布的多个功能分区：

```text
+===========================================================================+
|              典型嵌入式 Linux 摄像头 SPI NOR Flash 分区示意                |
+---------------------------------------------------------------------------+
| 分区 (MTD)   | 典型内容                 | 属性  | 启动链中的角色           |
+--------------+--------------------------+-------+-------------------------+
| mtd0 (boot)  | U-Boot Bootloader        | 只读  | 上电初始化 RAM/外设；    |
|              |                          |       | 检测复位键 + SD卡升级包  |
+--------------+--------------------------+-------+-------------------------+
| mtd1 (kernel)| 压缩 Linux 内核 (uImage) | 只读  | 解压并接管 CPU，加载驱动 |
+--------------+--------------------------+-------+-------------------------+
| mtd2 (rootfs)| 只读根文件系统(SquashFS) | 只读  | 存放 /bin /lib /etc/init |
+--------------+--------------------------+-------+-------------------------+
| mtd3 (driver)| 专有传感器/Wi-Fi驱动分区 | 只读  | 摄像头 ISP / 无线网卡驱动|
+--------------+--------------------------+-------+-------------------------+
| mtd4 (appfs) | 厂商业务程序 (SquashFS)  | 只读  | 视频推流、云端通信守护进程|
+--------------+--------------------------+-------+-------------------------+
| mtd5 (config)| 持久化配置分区 (JFFS2)   | 读写  | Wi-Fi密码、设备ID、证书  |
+===========================================================================+
```

许多廉价物联网设备为了方便售后救砖或离线升级，会在 U-Boot 引导阶段内置一种 **物理介质强制刷机机制**：例如，当用户按住机身底部的 Setup/Reset 按键再接通电源时，U-Boot 会检测 microSD 卡根目录是否存在特定文件名的升级镜像（在 Wyze Cam v2 家族中，该机制常对应根目录的 `demo.bin` 文件；具体设备型号的分区大小与偏移请以原视频及 `Xiaomi-Dafang-Hacks` 硬件文档为准）。一旦检测到该升级包且通过头部检查，U-Boot 便会直接擦除并覆写对应的 Flash 分区，随后重启进入新固件。

> [!TIP]
> **逆向视角衔接：拿到固件后的“三板斧”侦察流程**
> 在硬件安全审计中，获取固件通常有三条合法途径：从厂商官网直接下载官方升级包（最简单、零破坏）、拦截授权测试设备的 OTA 更新流量（需合法拥有设备并处于受控实验网）、或使用编程器/夹具从自有主板的 SPI Flash / UART 调试口读出镜像。拿到 `.bin` 文件后的标准侦察顺序永远是：
> 1. `file firmware.bin` 与 `xxd -l 128 firmware.bin` —— 看前 128 字节是否存在标准容器头（如 U-Boot `27 05 19 56`、TRX、TP-Link 自定义头）；
> 2. `binwalk -E firmware.bin` —— 绘制信息熵曲线，瞬间判断固件是否整体加密（若整条曲线紧贴 `1.0` 且无任何魔数，通常意味着固件已加密或高强度压缩，需要转入下一课及第 3 课的解密分析）；
> 3. `binwalk firmware.bin` —— 扫描内部嵌套的文件系统、压缩流与内核魔数，绘制完整的偏移地图。

---

## 二、固件格式逆向拆解：从 Binwalk 扫描到 U-Boot Legacy `uImage` 头部

当你对一个未加密的嵌入式 Linux 升级包执行结构分析时，最常迎面撞上的第一个老朋友就是 **U-Boot Legacy `uImage` 头部**。原视频中分析的摄像头升级包正是利用 U-Boot 镜像头将外层镜像或内部内核/多分区内容包装起来（配套仓库 `wyze_scripts` 的核心工作之一，就是按头部的偏移与长度完成拆包与校验和重算）。

### 2.1 U-Boot Legacy `uImage` 64 字节头部精解

根据 U-Boot 开源代码 `include/image.h` 中的权威定义，`image_header_t` 结构体固定占用 **64 字节（`0x40` 字节）**，并且所有多字节整数字段**强制采用大端序（Big-Endian，即网络字节序）**存储——哪怕底层 CPU 是小端序的 ARM 或 MIPS 芯片，头部依然严格保持大端序。

下表完整列出了全部 12 个字段的精确偏移与逆向分析意义：

| 偏移 (Hex) | 大小 (字节) | 字段名 (`image_header_t`) | 字节序 | 逆向含义与关键取值 |
| :---: | :---: | :--- | :---: | :--- |
| `0x00` | 4 | `ih_magic` | Big-Endian | 固定魔数 `0x27051956`（十六进制字节 `27 05 19 56`，`binwalk` 识别 uImage 的铁证） |
| `0x04` | 4 | `ih_hcrc` | Big-Endian | **头部 CRC32 校验和**（计算前必须先将此 4 字节清零，再对整个 64 字节头做 CRC32） |
| `0x08` | 4 | `ih_time` | Big-Endian | 镜像编译创建时的 UNIX 时间戳（可辅助判断固件版本与编译环境年代） |
| `0x0C` | 4 | `ih_size` | Big-Endian | **紧随 64 字节头之后的载荷字节总长度**（决定切片终点 `0x40 + ih_size`） |
| `0x10` | 4 | `ih_load` | Big-Endian | 内核或镜像加载到物理 RAM 的目标基址（如 MIPS 常见的 `0x80010000`） |
| `0x14` | 4 | `ih_ep` | Big-Endian | 镜像解压/加载后的 CPU 执行入口地址（Entry Point） |
| `0x18` | 4 | `ih_dcrc` | Big-Endian | **数据载荷区 CRC32 校验和**（对偏移 `0x40` 起、长度 `ih_size` 的全部字节计算） |
| `0x1C` | 1 | `ih_os` | — | 操作系统类型枚举（例如 `5` 代表 Linux） |
| `0x1D` | 1 | `ih_arch` | — | 目标 CPU 架构枚举（例如 `2`=ARM、`5`=MIPS、`22`=ARM64） |
| `0x1E` | 1 | `ih_type` | — | 镜像类型枚举（例如 `2`=Kernel、`3`=RAMDisk、`4`=Multi-File Image） |
| `0x1F` | 1 | `ih_comp` | — | 压缩算法枚举（`0`=未压缩、`1`=gzip、`2`=bzip2、`3`=lzma） |
| `0x20` | 32 | `ih_name` | ASCII | 以 `\x00` 填充结尾的 32 字节可读镜像名称（如固件代号或内核版本字符串） |

把这 64 字节头部与后续的复合多分区载荷按字节对齐画出来，就能一目了然地看懂一个典型物联网摄像头升级镜像的物理布局：

```text
Offset (Hex)
0x00000000  +---------------------------------------------------------------+
            | 27 05 19 56 |   ih_hcrc   |   ih_time   |       ih_size       |  <- uImage Header
0x00000010  |   ih_load   |    ih_ep    |   ih_dcrc   | OS |Arch|Type|Comp |     (固定 64 字节,
0x00000020  |                 ih_name (32 bytes ASCII string)               |      大端序)
            +===============================================================+
0x00000040  |                                                               |
            |   分区 1: Linux Kernel 镜像 (可能自身也带有内层 uImage/LZMA头) |  <- 载荷起点 (ih_dcrc
            |   [尾部 0x00 或 0xFF 对齐填充至分区擦除块边界]                 |     覆盖范围开始)
            +---------------------------------------------------------------+
0x00xxxxxx  | 'h' 's' 'q' 's' (0x73717368) | SquashFS Superblock + 数据块   |
            |   分区 2: 只读根文件系统 RootFS (/bin, /sbin, /etc/init.d/rcS) |
            |   [尾部 0xFF 填充至 Flash 分区固定大小]                        |
            +---------------------------------------------------------------+
0x00yyyyyy  |   分区 3: 应用分区 / 驱动分区 (SquashFS 或 JFFS2 魔数 0x1985) |  <- 载荷终点
            +===============================================================+     (0x40 + ih_size)
```

### 2.2 拆解只读文件系统 SquashFS 与初始化入口

在成功剥离外层 64 字节 `uImage` 头部并依据魔数切出根文件系统分区后，我们面对的核心目标通常是 **SquashFS**。SquashFS 是一种高度压缩的**只读**文件系统，在嵌入式 Linux 中几乎是标配：
- **魔数识别**：小端序 SquashFS 的前 4 字节为 ASCII 字符串 `hsqs`（十六进制 `68 73 71 73`）；大端序则为 `sqsh`（`73 71 73 68`）。部分厂商为了规避通用脚本识别，有时会魔改这 4 个魔数字节或改用非标 LZMA 压缩参数，但标准 SquashFS 4.0 可以直接用 `unsquashfs` 完整还原目录树。
- **关键审计目录**：解包根文件系统后，安全研究员与蓝队审计人员通常会优先排查以下高价值位置：
  1. **`/etc/init.d/rcS` 与 `/etc/inittab`**：嵌入式 BusyBox Linux 系统的开机引导核心脚本，决定了设备启动后挂载哪些分区、开启哪些后台守护进程、是否意外遗留了调试用的 `telnetd` 或串口 Shell。
  2. **`/etc/shadow` 与 `/etc/passwd`**：检查是否存在硬编码默认 root 密码哈希或空口令账户。
  3. **厂商自定义业务目录（如 `/system/bin`、`/app`、`/usr/bin`）**：寻找处理云端通信、音视频流、本地升级检验的核心 ELF 可执行文件，导入 Ghidra 进一步分析其逻辑。

> [!WARNING]
> **常见坑点与避坑指南：手写 uImage 解析与重打包时的三大高频翻车点**
> 1. **忘记先清零 `ih_hcrc` 就计算头部校验和**：很多初学者直接对前 64 字节调用 `zlib.crc32(hdr)`，结果永远对不上头部自带的 `ih_hcrc`。请牢记规范：**必须先把偏移 `0x04..0x07` 这 4 个字节替换为 `\x00\x00\x00\x00` 后，再对 64 字节整体求 CRC32**！
> 2. **忽略分区固定大小与 `0xFF` 填充对齐**：许多嵌入式设备的 Bootloader（或烧录脚本）在将多分区复合包刷入 SPI Flash 时，是按**硬编码的固定分区偏移和长度**直接拷贝的（而非动态解析每个子分区边界）。在实验重打包中，如果压缩后的 SquashFS 体积超出了原始分区配额，会直接踩坏下一个分区；如果体积变小却没有按原始分区长度用 `0xFF`（NOR Flash 擦除后的默认电平状态）补齐，则后续分区偏移会整体错位，导致真实设备直接无法启动（俗称“变砖”）。
> 3. **SquashFS 压缩算法与块大小不匹配**：目标设备内核往往只编译了特定压缩算法支持（例如仅支持 `xz` 或 `gzip`，不支持较新的 `zstd`）和特定块大小（如 `-b 131072`）。分析阶段应先用 `unsquashfs -s rootfs.sqfs` 查看原始镜像的压缩算法、主次版本号与块大小参数。

---

## 三、为什么“仅校验 CRC32”形同虚设：未签名升级链的风险机理

理解了 `uImage` 的双 CRC32 校验后，一个极具启发性的安全架构问题浮出水面：**既然固件镜像里既有 Header CRC32 又有 Data CRC32，为什么原视频还能清晰演示“篡改后的升级包会被摄像头顺利接受”？**

答案直击计算机安全中最常被工程团队混淆的一对基础概念——**错误检测（Error Detection / Integrity against Accidental Corruption）** 与 **密码学认证（Cryptographic Authentication / Integrity against Malicious Tampering）**。

- **CRC32 是一把没有锁的公开尺子**：CRC32 算法完全公开，不涉及任何秘密密钥。它的设计初衷仅仅是检测“SD 卡接触不良”或“网络丢包”造成的偶然比特翻转。只要拿到固件的人修改了 `/etc/init.d/rcS` 并重新打包 SquashFS，他同样可以在不到 1 毫秒的时间内用 Python 算出新的 `ih_dcrc` 和 `ih_hcrc` 填回 64 字节头部——在 U-Boot 眼里，这份被篡改过的固件“校验完全合法”！
- **缺乏信任链校验的后果**：原视频演示的场景正是利用了这种设计缺陷：当设备允许通过未签名的 `demo.bin` 升级机制覆写根文件系统时，攻击者在获得短暂物理接触（插入恶意准备的 microSD 卡并按键通电）或能够劫持未加密的 OTA 更新通道的情况下，就能把持久化改动写入开机启动脚本（例如启动未授权网络服务），即便设备重启依然持续生效。

我们可以通过下面这张流程图，直观对比 **脆弱的“仅 CRC32 校验”升级链** 与 **安全的“非对称数字签名”验证链** 在 Bootloader 阶段的决策分水岭：

```mermaid
flowchart TD
    A["设备上电进入 U-Boot 并检测到固件升级包"] --> B{"检查外层魔数与 CRC32"}
    B -- "CRC32 不匹配" --> C["判定文件损坏并中止刷写"]
    B -- "CRC32 合法" --> D{"是否具备硬件信任根与非对称验签"}
    D -- "否（脆弱设计：仅依赖 CRC32）" --> E["任何人均可重算合法 CRC32"]
    E --> F["直接擦写 Flash 并执行被篡改的启动脚本"]
    D -- "是（安全设计：Secure Boot / FIT 验签）" --> G["读取芯片 OTP 熔丝中只读公钥哈希"]
    G --> H{"用厂商公钥校验固件 SHA-256 数字签名"}
    H -- "验签失败（无厂商私钥无法伪造）" --> I["拒绝刷写并记录安全审计告警"]
    H -- "验签通过且版本号未回滚" --> J["安全写入 Flash 并正常启动系统"]
```

> [!TIP]
> **逆向视角衔接：在审计真实固件时如何快速定位“验签逻辑是否存在”？**
> 当你把一款设备的 U-Boot 二进制或用户态升级守护进程（如 `ota_updater`、`fwupgrade`）拖入 Ghidra 审查时，重点追踪以下线索即可快速定性其安全水位：
> - **搜索关键字符串**：如 `Bad Magic Number`、`Bad Header Checksum`、`Bad Data CRC`（标准 U-Boot Legacy 校验提示）对比 `Verifying Hash Integrity`、`RSA`、`sha256,rsa2048`、`signature`（U-Boot FIT 验签提示）；
> - **检查升级脚本**：很多嵌入式 Linux 设备的 OTA 逻辑竟然直接写在 Shell 脚本（如 `/bin/upgrade.sh`）里，仅仅调用 `md5sum -c` 比对随包下发的 `.md5` 文件，甚至没有任何证书验证——这在蓝队固件安全评估报告中属于典型的 **高危（High/Critical）未签名固件升级漏洞（CWE-494: Download of Code Without Integrity Check）**。

---

## 四、本地无害实操：构建、拆包、审计与重打包模拟摄像头固件

为了让你不用购买真实摄像头、也不会触碰任何真实设备的安全边界，就能把 **U-Boot `uImage` 封装解析 → SquashFS 魔数扫描与切片 → 只读文件系统解包与启动脚本审计 → CRC32 校验失效复现 → 密码学验签与蓝队静态检测** 整套流程亲手跑通，我们编写了一套完全自包含、100% 无害的本地教学实验脚本。

### 4.1 准备环境

在任意 Linux 环境下（Ubuntu / Debian / WSL2），仅需 Python 3 与标准的 `squashfs-tools` 工具包（包含 `mksquashfs` 与 `unsquashfs`）：

```bash
# 如尚未安装 squashfs-tools，可通过包管理器安装（可选，顺便安装 binwalk 方便扩展练习）
sudo apt update && sudo apt install -y squashfs-tools binwalk
```

### 4.2 完整可复现 Python 教学脚本（带逐行中文注释）

将以下代码保存为 `sim_iot_firmware_lab.py` 并运行。脚本会在系统临时目录中自动构建一个结构逼真的多分区模拟摄像头固件，完成逆向拆包、无害审计标记注入测试（**零网络连接、零后门逻辑**），并直观演示脆弱设备（仅查 CRC32）与安全设备（密码学认证）的截然不同结局：

```python
#!/usr/bin/env python3
"""
IoT 固件镜像（类 U-Boot uImage + SquashFS 多分区）教学构造、拆包、蓝队审计与安全验签实验
仅用于本地无害教学：演示 CRC32 完整性校验与密码学数字签名的安全边界差异。
"""
import hashlib
import hmac
import os
import struct
import subprocess
import tempfile
import zlib

# U-Boot Legacy uImage 魔数（大端序 0x27051956）
UIMAGE_MAGIC = 0x27051956
# SquashFS Little-Endian 超级块魔数（ASCII "hsqs"）
SQUASHFS_MAGIC = b"hsqs"
# uImage 头部固定 64 字节：7 个大端 uint32 + 4 个 uint8 + 32 字节名称
UIMAGE_HDR_FMT = ">7I4B32s"
UIMAGE_HDR_SIZE = struct.calcsize(UIMAGE_HDR_FMT)  # 64 字节


def build_uimage(payload: bytes, name: str, load_addr: int = 0x80010000,
                 entry_addr: int = 0x80010000, ih_os: int = 5,
                 ih_arch: int = 5, ih_type: int = 2, ih_comp: int = 0) -> bytes:
    """
    构造符合 U-Boot 规范的 64 字节 Legacy uImage 头部并拼接数据载荷。
    默认元数据：ih_os=5(Linux), ih_arch=5(MIPS), ih_type=2(Kernel), ih_comp=0(None)
    """
    data_size = len(payload)
    # 第 1 步：计算数据区 CRC32（屏蔽为无符号 32 位整数）
    data_crc = zlib.crc32(payload) & 0xFFFFFFFF
    timestamp = 0x65000000  # 固定时间戳以便本地复现输出一致
    name_bytes = name.encode("ascii")[:32].ljust(32, b"\x00")

    # 第 2 步：将 Header CRC32 字段（ih_hcrc）置 0，打包临时 64 字节头部
    hdr_zero_crc = struct.pack(
        UIMAGE_HDR_FMT,
        UIMAGE_MAGIC, 0, timestamp, data_size,
        load_addr, entry_addr, data_crc,
        ih_os, ih_arch, ih_type, ih_comp, name_bytes
    )
    # 第 3 步：对置零后的 64 字节头部计算 Header CRC32
    hdr_crc = zlib.crc32(hdr_zero_crc) & 0xFFFFFFFF

    # 第 4 步：回填真实 Header CRC32 并拼接载荷
    hdr_final = struct.pack(
        UIMAGE_HDR_FMT,
        UIMAGE_MAGIC, hdr_crc, timestamp, data_size,
        load_addr, entry_addr, data_crc,
        ih_os, ih_arch, ih_type, ih_comp, name_bytes
    )
    return hdr_final + payload


def parse_and_verify_uimage(blob: bytes, offset: int = 0) -> dict:
    """解析并验证指定偏移处的 Legacy uImage 头部与数据双 CRC32。"""
    raw_hdr = blob[offset:offset + UIMAGE_HDR_SIZE]
    fields = struct.unpack(UIMAGE_HDR_FMT, raw_hdr)
    magic, hcrc, ts, dsize, load, ep, dcrc, os_id, arch, itype, comp, name = fields

    if magic != UIMAGE_MAGIC:
        raise ValueError(f"非法的 uImage 魔数: 0x{magic:08x}")

    # 验证 Header CRC32：先清零第 4..8 字节的 ih_hcrc
    zeroed_hdr = raw_hdr[:4] + b"\x00\x00\x00\x00" + raw_hdr[8:]
    calc_hcrc = zlib.crc32(zeroed_hdr) & 0xFFFFFFFF

    # 提取载荷并验证 Data CRC32
    payload = blob[offset + UIMAGE_HDR_SIZE:offset + UIMAGE_HDR_SIZE + dsize]
    calc_dcrc = zlib.crc32(payload) & 0xFFFFFFFF

    return {
        "name": name.rstrip(b"\x00").decode("ascii", errors="replace"),
        "data_size": dsize,
        "load_addr": load,
        "entry_addr": ep,
        "hcrc": hcrc,
        "dcrc": dcrc,
        "hcrc_ok": (hcrc == calc_hcrc),
        "dcrc_ok": (dcrc == calc_dcrc),
        "payload": payload,
    }


def create_squashfs_rootfs(workdir: str, extra_audit_line: str = "") -> bytes:
    """调用系统 mksquashfs 生成真实的嵌入式只读 SquashFS 根文件系统镜像。"""
    rootfs_dir = os.path.join(workdir, "rootfs_src")
    init_dir = os.path.join(rootfs_dir, "etc", "init.d")
    os.makedirs(init_dir, exist_ok=True)

    # 构造模拟的嵌入式 Linux 启动脚本 /etc/init.d/rcS（纯本地无害教学示例）
    rcs_content = (
        "#!/bin/sh\n"
        "echo '[BOOT] Mounting proc and sysfs...'\n"
        "echo '[BOOT] Starting camera_daemon (local lab simulation)'\n"
    )
    if extra_audit_line:
        rcs_content += extra_audit_line + "\n"

    rcs_path = os.path.join(init_dir, "rcS")
    with open(rcs_path, "w", encoding="utf-8") as f:
        f.write(rcs_content)
    os.chmod(rcs_path, 0o755)

    sqfs_path = os.path.join(workdir, "rootfs.sqfs")
    subprocess.run(
        ["mksquashfs", rootfs_dir, sqfs_path, "-comp", "gzip",
         "-noappend", "-no-progress", "-quiet"],
        check=True
    )
    with open(sqfs_path, "rb") as f:
        return f.read()


def audit_init_scripts(unpacked_dir: str) -> list:
    """蓝队静态固件审计示例：检查启动脚本中的可疑高危模式或未登记改动。"""
    findings = []
    # 常见可疑持久化关键词（如明文远程调试服务、外部下载、自定义审计标记等）
    suspicious_tokens = ("telnetd", "nc ", "wget ", "curl ", "AUDIT-DEMO")
    init_dir = os.path.join(unpacked_dir, "etc", "init.d")
    if os.path.isdir(init_dir):
        for fname in sorted(os.listdir(init_dir)):
            fpath = os.path.join(init_dir, fname)
            if os.path.isfile(fpath):
                with open(fpath, "r", encoding="utf-8", errors="ignore") as f:
                    for lineno, line in enumerate(f, 1):
                        for tok in suspicious_tokens:
                            if tok in line:
                                findings.append(
                                    f"/etc/init.d/{fname}:{lineno} 命中规则 '{tok}' -> {line.strip()}"
                                )
    return findings


def main():
    with tempfile.TemporaryDirectory(prefix="iot_fw_lab_") as tmp:
        # 阶段 1：构造模拟的“官方多分区固件包” (外层 uImage 头 + 内核占位分区 + SquashFS 根文件系统)
        fake_kernel = b"LINUX_KERNEL_MIPS_STUB_V3.10" + b"\x00" * (4096 - 28)
        orig_sqfs = create_squashfs_rootfs(tmp)
        pad_len = (4096 - (len(orig_sqfs) % 4096)) % 4096
        orig_body = fake_kernel + orig_sqfs + (b"\xff" * pad_len)
        orig_fw = build_uimage(orig_body, name="SimCam-v2-Official-FW")

        print("=== [1] 模拟固件结构扫描与双 CRC32 校验 ===")
        print(f"固件总大小       : {len(orig_fw)} 字节")
        info = parse_and_verify_uimage(orig_fw)
        print(f"外层 uImage 名称 : {info['name']}")
        print(f"载荷长度         : {info['data_size']} 字节")
        print(f"Header CRC32     : 0x{info['hcrc']:08x} (校验通过={info['hcrc_ok']})")
        print(f"Data   CRC32     : 0x{info['dcrc']:08x} (校验通过={info['dcrc_ok']})")

        # 模拟 binwalk 的魔数扫描：在载荷中定位 SquashFS 超级块魔数
        sqfs_off = info["payload"].find(SQUASHFS_MAGIC)
        print(
            f"在载荷偏移 0x{sqfs_off:04x} 发现 SquashFS 魔数 'hsqs' "
            f"(文件绝对偏移 0x{UIMAGE_HDR_SIZE + sqfs_off:04x})"
        )

        # 阶段 2：拆包 SquashFS 并查看原始 /etc/init.d/rcS
        extracted_sqfs = os.path.join(tmp, "orig.sqfs")
        with open(extracted_sqfs, "wb") as f:
            f.write(info["payload"][sqfs_off:])
        unpack_orig = os.path.join(tmp, "unpacked_orig")
        subprocess.run(
            ["unsquashfs", "-d", unpack_orig, "-no-progress", "-q", extracted_sqfs],
            check=True
        )
        with open(os.path.join(unpack_orig, "etc", "init.d", "rcS"), "r", encoding="utf-8") as f:
            print("\n=== [2] 拆包提取到的原始 /etc/init.d/rcS ===")
            print(f.read().strip())

        # 阶段 3：演示仅靠 CRC32 校验的安全缺陷（加入无害审计标记并重打包）
        tmp2 = os.path.join(tmp, "repack_work")
        os.makedirs(tmp2, exist_ok=True)
        mod_sqfs = create_squashfs_rootfs(
            tmp2,
            extra_audit_line="echo '[AUDIT-DEMO] Unsigned firmware modification check!'"
        )
        mod_pad = (4096 - (len(mod_sqfs) % 4096)) % 4096
        mod_body = fake_kernel + mod_sqfs + (b"\xff" * mod_pad)
        # 无需任何厂商私钥，任何人都能重算出完全合法的 uImage 双 CRC32
        repacked_fw = build_uimage(mod_body, name="SimCam-v2-Official-FW")

        print("\n=== [3] 重打包固件检验对比（仅 CRC32 vs 密码学验签） ===")
        repack_info = parse_and_verify_uimage(repacked_fw)
        print(
            f"[脆弱设备 - 仅查 CRC32] Header={repack_info['hcrc_ok']}, "
            f"Data={repack_info['dcrc_ok']} -> 篡改镜像竟被接受!"
        )

        # 蓝队防御示意：使用受保护的认证密钥校验（生产环境应采用非对称 RSA-PSS / Ed25519 + 硬件信任根）
        vendor_key = b"OEM_OTP_FUSE_KEY_DEMO_ONLY"
        official_tag = hmac.new(vendor_key, orig_fw, hashlib.sha256).hexdigest()
        repacked_tag = hmac.new(vendor_key, repacked_fw, hashlib.sha256).hexdigest()
        sig_valid = hmac.compare_digest(official_tag, repacked_tag)
        print(f"[安全设备 - 密码学验签] 合法摘要前16位={official_tag[:16]}...")
        print(f"[安全设备 - 密码学验签] 验签结果={sig_valid} -> 拒绝刷写并触发安全告警!")

        # 阶段 4：蓝队自动拆包审计重打包后的镜像
        mod_sqfs_file = os.path.join(tmp, "mod.sqfs")
        with open(mod_sqfs_file, "wb") as f:
            f.write(repack_info["payload"][repack_info["payload"].find(SQUASHFS_MAGIC):])
        unpack_mod = os.path.join(tmp, "unpacked_mod")
        subprocess.run(
            ["unsquashfs", "-d", unpack_mod, "-no-progress", "-q", mod_sqfs_file],
            check=True
        )
        print("\n=== [4] 蓝队静态启动脚本审计告警 ===")
        for hit in audit_init_scripts(unpack_mod):
            print(f"[ALERT] {hit}")


if __name__ == "__main__":
    main()
```

### 4.3 本地运行输出示例

在 Ubuntu Linux（Python 3.12.3 + `squashfs-tools`）下执行 `python3 sim_iot_firmware_lab.py`，实际输出如下：

```text
=== [1] 模拟固件结构扫描与双 CRC32 校验 ===
固件总大小       : 8256 字节
外层 uImage 名称 : SimCam-v2-Official-FW
载荷长度         : 8192 字节
Header CRC32     : 0x5fc4432c (校验通过=True)
Data   CRC32     : 0xd9ec4901 (校验通过=True)
在载荷偏移 0x1000 发现 SquashFS 魔数 'hsqs' (文件绝对偏移 0x1040)

=== [2] 拆包提取到的原始 /etc/init.d/rcS ===
#!/bin/sh
echo '[BOOT] Mounting proc and sysfs...'
echo '[BOOT] Starting camera_daemon (local lab simulation)'

=== [3] 重打包固件检验对比（仅 CRC32 vs 密码学验签） ===
[脆弱设备 - 仅查 CRC32] Header=True, Data=True -> 篡改镜像竟被接受!
[安全设备 - 密码学验签] 合法摘要前16位=45d15da5978dece3...
[安全设备 - 密码学验签] 验签结果=False -> 拒绝刷写并触发安全告警!

=== [4] 蓝队静态启动脚本审计告警 ===
[ALERT] /etc/init.d/rcS:4 命中规则 'AUDIT-DEMO' -> echo '[AUDIT-DEMO] Unsigned firmware modification check!'
```

观察输出结果，整个技术闭环一目了然：
1. 原始固件总大小为 `8256 = 64 (uImage Header) + 4096 (Kernel Stub) + 4096 (对齐后的 SquashFS)`；
2. 我们在偏移 `0x1040`（即 `0x40 + 0x1000`）精准命中 SquashFS 超级块魔数 `hsqs`，将其切出后使用 `unsquashfs` 完整还原了只读根文件系统；
3. 当文件系统被修改并重打包后，由于 CRC32 算法公开无密钥，`build_uimage` 轻而易举地生成了合法的双 CRC32，脆弱设备完全无法察觉异样；而引入基于秘密密钥的密码学认证（以及生产环境中的非对称数字签名）后，哪怕仅改动了 1 个字节也会立刻触发验签失败；
4. 蓝队自动化固件扫描器在 CI/CD 供应链安全关卡或设备应急响应中，能够通过自动拆包检查 `/etc/init.d/` 启动脚本，第一时间捕获异常持久化条目。

---

## 五、蓝队防御与物联网固件升级安全加固体系

理解了智能摄像头固件被篡改的底层原理后，站在物联网安全架构师与蓝队防御工程师的视角，该如何系统性地根治这类“未签名固件升级”缺陷？单点修补远远不够，必须建立 **从芯片熔丝到用户态运行时的端到端纵深防御**：

1. **硬件信任根（Hardware Root of Trust）与安全启动（Secure Boot）**：
   - 仅仅在 U-Boot 里写一行验签代码是不够的——如果攻击者可以用编程器夹具直接改写 SPI Flash 中的 U-Boot 分区，就能把验签分支直接 NOP 掉。
   - 正确的做法是依赖 SoC 内部不可修改的 **BootROM** 与一次性可编程熔丝 **OTP / eFuse**：量产烧录时将厂商签名公钥的 SHA-256 哈希熔断进芯片 OTP，上电后由 BootROM 校验 U-Boot 签名，U-Boot 再校验内核与设备树签名，形成环环相扣的 **信任链（Chain of Trust）**。
2. **用非对称签名（RSA-PSS / ECDSA / Ed25519）彻底取代“CRC32 或硬编码对称密钥”**：
   - 在本文的精简教学脚本中我们用 HMAC 示意了“密钥不可伪造”的概念，但在**真实物联网产品中切忌把对称签名密钥（如 HMAC Key）直接存放在固件里**！因为一旦攻击者拆解出一台设备的 Flash 并逆向出对称密钥，就能为全球所有同款设备伪造签名。
   - 生产环境必须采用 **非对称密码学**：厂商将**私钥**严格隔离在离线硬件安全模块（HSM）中用于签发固件；设备端仅保存**公钥**（或公钥哈希）用于验证。U-Boot 官方已原生提供 **FIT（Flattened Image Tree）签名镜像** 方案（通过 `mkimage -f sign.its -k keys/ -r image.fit` 签发），可直接替代老旧的 Legacy `uImage`。
3. **只读根文件系统运行时校验（`dm-verity`）与防回滚（Anti-Rollback）**：
   - 配合 Linux 内核 `dm-verity` 将 SquashFS 的 Merkle 根哈希签入内核命令行，确保即便离线修改了 Flash 上的 SquashFS 块，系统读取时也会因哈希树校验失败而拒绝执行；
   - 在芯片熔丝或安全元件（SE）中维护单调递增的 **安全版本号计数器（Anti-Rollback Counter）**，防止攻击者把官方历史上存在已知漏洞的“合法旧签名固件”重新刷回设备（降级攻击）。
4. **量产固件攻击面收敛**：
   - 关闭生产环境不必要的物理 microSD 卡无鉴权强制刷机后门，或强制要求 SD 卡离线升级包必须经过同一套非对称公钥签名校验；
   - 禁用或物理移除量产主板上的 UART Root Shell、关闭 JTAG/SWD 调试端口、移除根文件系统里多余的 `telnetd`/`nc`/`gdbserver` 调试工具。

> [!WARNING]
> **合规边界与硬件实验安全提示**
> 1. **法律与授权边界**：任何固件提取、拆包分析与动态测试，均**仅限在你本人合法拥有所有权或取得明确书面授权的设备与实验环境**中进行，严禁针对他人摄像头或未授权网络设备实施固件篡改、抓包或控制。
> 2. **硬件变砖防护**：在自有开发板或实验设备上研究 Flash 刷写机制时，动手修改前务必先使用 SPI 编程器（或 U-Boot `sf read` / `tftpput`）完整备份整片 Flash 的原始只读镜像（Full Flash Dump），以便启动失败时能够无损恢复。

---

## 课后动手小练习

### 练习 1：手工计算并验证 `uImage` 头部字节布局

假设你在分析某款老旧无线路由器的固件 `router_fw.bin` 时，用 `xxd -l 32 router_fw.bin` 看到前 32 字节如下（十六进制）：

```text
00000000: 2705 1956 a1b2 c3d4 6500 0000 001a 4000
00000010: 8001 0000 8001 0000 1122 3344 0505 0203
```

请不借助工具，直接根据 U-Boot Legacy `uImage` 头部定义回答：
1. 该镜像是否符合 `uImage` 格式？载荷数据大小是多少字节（给出十六进制与十进制）？
2. 载荷数据在文件中的起始偏移与结束偏移（不含）分别是多少？
3. 偏移 `0x1C`–`0x1F` 的 `05 05 02 03` 分别表示什么操作系统、CPU 架构、镜像类型与压缩算法？

<details>
<summary>点击查看参考答案与解析</summary>

1. **格式与载荷大小**：
   - 偏移 `0x00..0x03` 为 `27 05 19 56`，恰好等于 U-Boot Legacy `uImage` 大端序魔数 `0x27051956`，因此符合标准 `uImage` 格式。
   - 偏移 `0x0C..0x0F` 为 `ih_size = 0x001a4000`（大端序），换算为十进制是 `1,720,320` 字节（约 1.64 MiB）。
2. **载荷起止偏移**：
   - `uImage` 头部固定为 64 字节（`0x40`），因此载荷起始偏移为 `0x00000040`；
   - 载荷结束偏移（不含）为 `0x40 + 0x1a4000 = 0x001a4040`。
3. **四字节属性枚举（`05 05 02 03`）**：
   - `ih_os = 0x05`：Linux；
   - `ih_arch = 0x05`：MIPS；
   - `ih_type = 0x02`：OS Kernel Image（操作系统内核镜像）；
   - `ih_comp = 0x03`：LZMA 压缩（这意味着切出 `0x40..0x1a4040` 后，通常可以用 `lzma -d` 或 `binwalk` 进一步解压出未压缩的内核二进制）。

</details>

---

### 练习 2：为什么生产环境固件不能使用“内置对称密钥的 HMAC”做验签？

在本课第 4 节的本地教学脚本中，我们为了演示“无密钥 CRC32”与“带密钥认证”的本质差异，使用了 `hmac.new(vendor_key, fw, hashlib.sha256)`。请思考：如果某智能摄像头厂商真的把这种 HMAC-SHA256 方案直接部署到百万台量产设备上，并把 `vendor_key` 写死在 Bootloader 里，会存在什么致命安全风险？应该如何改进？

<details>
<summary>点击查看参考答案与解析</summary>

1. **致命风险（“攻破一台，沦陷全系”）**：
   - 对称认证（HMAC）的“生成签名”与“验证签名”使用**同一把密钥**。
   - 攻击者只需合法购买一台零售摄像头，拆开外壳用编程器读出 SPI Flash 中的 U-Boot 二进制，通过逆向工程提取出硬编码的 `vendor_key`（即便代码经过混淆，也终究挡不住静态/动态分析）。
   - 一旦拿到这把全局对称密钥，攻击者就可以为全球所有同型号设备签发任意伪造固件，整套验签机制瞬间彻底崩溃。
2. **标准安全改进方案**：
   - 改用**非对称数字签名**（如 RSA-2048/4096 PSS、ECDSA P-256 或 Ed25519）；
   - **私钥**永远留在厂商离线 HSM 服务器中，绝不出现在任何设备里；
   - 设备仅在只读 **OTP / eFuse**（或其哈希链保护的 Bootloader）中保存**公钥**。即便攻击者完全拆解并读出整片 Flash，他看到的也只是公开的公钥，无法在数学上反推出签名私钥，因而无法伪造任何合法升级包。

</details>

---

### 练习 3：扩展你的本地蓝队固件审计脚本

基于本课第 4.2 节的 `sim_iot_firmware_lab.py`，尝试动手扩展以下两个蓝队实用功能并在本地验证：
1. 在 `parse_and_verify_uimage` 之外，编写一个函数 `scan_all_magics(blob: bytes)`，自动扫描固件镜像中所有出现的 `uImage`（`b"\x27\x05\x19\x56"`）、小端 SquashFS（`b"hsqs"`）与大端 SquashFS（`b"sqsh"`）偏移，模拟简化版 `binwalk`；
2. 扩展 `audit_init_scripts`，使其除了检查 `/etc/init.d/`，还能递归检查解包后的 `/etc/shadow` 是否存在空密码或常见弱口令配置风险。

<details>
<summary>点击查看参考答案与解析</summary>

参考实现核心代码片段如下，可直接集成到 `sim_iot_firmware_lab.py` 中运行验证：

```python
def scan_all_magics(blob: bytes) -> list:
    """简化版 binwalk 魔数扫描器：列出镜像中全部已知固件容器与文件系统偏移。"""
    signatures = {
        b"\x27\x05\x19\x56": "U-Boot Legacy uImage Header",
        b"hsqs": "SquashFS Filesystem (Little-Endian)",
        b"sqsh": "SquashFS Filesystem (Big-Endian)",
        b"\x1f\x8b\x08": "gzip Compressed Data",
    }
    hits = []
    for sig, desc in signatures.items():
        start = 0
        while True:
            idx = blob.find(sig, start)
            if idx == -1:
                break
            hits.append((idx, desc))
            start = idx + 1
    # 按物理文件偏移从小到大排序输出
    return sorted(hits, key=lambda x: x[0])


def audit_shadow_file(unpacked_dir: str) -> list:
    """检查解包后的 /etc/shadow 是否存在空密码或无哈希弱配置。"""
    alerts = []
    shadow_path = os.path.join(unpacked_dir, "etc", "shadow")
    if os.path.isfile(shadow_path):
        with open(shadow_path, "r", encoding="utf-8", errors="ignore") as f:
            for line in f:
                parts = line.strip().split(":")
                if len(parts) >= 2:
                    user, pwd_hash = parts[0], parts[1]
                    # 空字段表示无密码即可登录；仅含 DES 13 字符哈希属于过时弱加密
                    if pwd_hash == "":
                        alerts.append(f"[HIGH] 账户 '{user}' 在 /etc/shadow 中为空密码!")
                    elif not pwd_hash.startswith(("!", "*", "$")):
                        alerts.append(f"[MEDIUM] 账户 '{user}' 使用了过时的弱口令哈希格式!")
    return alerts
```

通过组合魔数偏移扫描与自动化文件系统安全审计，你就能在批量评估物联网固件时，迅速定位镜像结构异常与常见高危配置缺陷。

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：本课起点（[查看通关向导](../../../LEARNING-PATH.md)） ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[裸机 ARM 固件逆向实战：Ghidra 与 SVD-Loader 外设符号恢复](./02-bare-metal-arm-firmware-reverse-engineering-with-ghidra-an.md)

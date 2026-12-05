# Windows 特殊进程类型深度解析：PP/PPL、Minimal、Pico 与 Trustlet（Windows Internals - Special Process Types Explained）

> 📍 **当前位置**：[首页](../../../README.md) › [🧭 通关向导](../../../LEARNING-PATH.md) › [阶段 5](../../README.md) › [方向目录](../README.md) › [5.6.2 Windows 系统底层机制（Windows Internals）](./README.md) › 第 2 / 11 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [阶段 5：细分方向进阶（6 大方向全深度展开）](../../README.md) |
> | **所属课程** | [5.6.3 Guided Hacking — Rexir's Windows Internals](./README.md)（第 2 / 11 课） |
> | **原视频 / 课程直达** | [YouTube: Windows Internals - Special Process Types Explained](https://www.youtube.com/watch?v=GhG6Fc__HEE&list=PLt9cUwGw6CYF6Kj19mBZpfhQPsRIC5vGl&index=2)（配套图文：[Guided Hacking Thread #20342](https://guidedhacking.com/threads/windows-internals-special-process-types.20342/)） |
> | **时长 / 章节范围** | 4:23（受保护进程 PP 与轻量受保护进程 PPL、最小进程 Minimal Process、微进程 Pico Process 与 WSL 1、基于 VBS/VTL 1 的隔离用户态进程 Trustlet） |
> | **前置知识** | 已学习上一课 Windows 进程/线程与句柄模型（`EPROCESS`、`PEB`、`Access Token`、`syscall`），了解内核态与用户态边界及基础硬件虚拟化概念 |
> | **资料溯源与严谨度标注** | 基于本集原视频元数据与对应核心逆向技术原理编写，原样本逐帧细节与偏移请对照原视频；本文结合《Windows Internals, 7th Edition》第 3 章与微软公开安全架构文档整理，文中的 `PS_PROTECTION` 离线解码与支配校验脚本已在本地实测验证，Win32 C++ 只读查询与 PowerShell 命令仅用于合法系统审计 |

## 本节学习目标

学完本课后，你将能够：

1. 打破“只要拥有本地管理员（`Administrator`）或 `SYSTEM` 权限，就能任意读写和终止任何用户态进程”的传统误区，建立现代 Windows 多层安全边界认知。
2. 准确解析内核结构体 `EPROCESS.Protection`（`PS_PROTECTION`）的位域编码，说清楚 **受保护进程（PP）** 与 **轻量受保护进程（PPL）** 的签名者层级（Signer Level）、非对称支配规则以及句柄权限剥离机制。
3. 理解 **最小进程（Minimal Process）** 与 **微进程（Pico Process）** 在内存结构上的独特之处（无 `PEB`、无 `ntdll.dll`），能够解释 `MemCompression` 的工作机制以及 WSL 1 如何通过 Pico Provider 拦截并翻译 Linux 系统调用。
4. 掌握 **信任小程序（Trustlet / Isolated User Mode）** 如何借助 **VBS**、**Hyper-V 监控程序**与 **VTL 0 / VTL 1** 硬件虚拟化隔离边界，即使在普通内核（Ring 0）遭遇破坏的情况下仍能守护系统凭据（如 Credential Guard 的 `LsaIso.exe`）。
5. 能够运用只读 Win32 API、Python 位域解析脚本与 PowerShell 命令，在合法防御视角下审计本机进程的保护等级与 VBS 安全状态。

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **Protected Process (PP)** | 受保护进程 | 最早自 Windows Vista 为 DRM 媒体保护引入的强保护进程，拒绝非受保护进程（含管理员）对其内存读写或注入 |
| **Protected Process Light (PPL)** | 轻量级受保护进程 | Windows 8.1 引入的分级保护模型，将保护能力扩展至核心系统服务、LSASS 与经微软认证的反恶意软件进程 |
| **PS_PROTECTION** | 内核进程保护位域 | 位于 `EPROCESS.Protection` 的 1 字节内核结构体，按 `Type`（3 位）、`Audit`（1 位）与 `Signer`（4 位）编码保护级别 |
| **Signer Level** | 签名者层级 | 标识受保护进程可执行文件数字签名信任来源的等级（如 `WinSystem`、`WinTcb`、`Lsa`、`Antimalware` 等） |
| **ELAM (Early Launch Anti-Malware)** | 早期启动反恶意软件驱动 | 在系统启动早期加载并受微软特定证书签名的安全驱动，是第三方杀毒/EDR 服务获得 `Antimalware-Light` 保护的前提 |
| **Minimal Process** | 最小进程 | 仅拥有内核 `EPROCESS` 与虚拟地址空间、却没有用户态可执行映像、`PEB`、`ntdll.dll` 与用户线程的极简进程容器 |
| **Pico Process** | 微进程 | 构建在最小进程之上、配对专属内核提供程序的轻量进程，运行非 Win32 二进制（如 WSL 1 中的原生 Linux ELF 程序） |
| **Pico Provider** | 微进程内核提供程序 | 向 Windows 内核注册回调（如 `lxcore.sys`）的驱动程序，负责接管并翻译 Pico 进程触发的系统调用与异常 |
| **Trustlet / IUM** | 信任小程序 / 隔离用户态 | 运行在 **VTL 1** 隔离用户态的高安全极简进程（如 `LsaIso.exe`），其私有内存页对普通内核完全不可见 |
| **VBS (Virtualization-Based Security)** | 基于虚拟化的安全性 | 利用 Hyper-V 硬件虚拟化能力在内存中划出独立安全世界（VTL 1）的现代 Windows 核心防御体系 |
| **VTL (Virtual Trust Level)** | 虚拟信任级别 | VBS 定义的信任隔离层级：常规 Windows 用户态与内核态位于 **VTL 0**，安全内核与 Trustlet 位于更高信任的 **VTL 1** |
| **SLAT (EPT / NPT)** | 二级地址转换 | CPU 硬件虚拟化扩展（Intel EPT / AMD NPT），由 Hypervisor 控制物理内存页权限，从硬件层面阻断 VTL 0 窥探 VTL 1 内存 |

---

## 一、为什么“并非所有进程生而平等”：特殊进程架构全景

在上一课中，我们以标准 Win32 进程为蓝本，剖析了 `PEB`/`TEB`、`EPROCESS`/`ETHREAD` 与句柄访问控制。但如果把这套标准模型套用到现代 Windows 10/11 系统中，很快就会碰到四个令人困惑的真实“反常现象”：

1. 明明已经以本地管理员（`Administrator`）甚至 `SYSTEM` 身份启动调试器，尝试附加到 `csrss.exe`、开启保护的 `lsass.exe` 或 Windows Defender（`MsMpEng.exe`）时，却依然收到 `ERROR_ACCESS_DENIED (5)`；
2. 打开任务管理器，看到 `MemCompression` 进程占用了几百 MB 甚至数 GB 内存，却既查不到它的 `.exe` 磁盘路径，也枚举不到任何已加载的 `.dll`；
3. 在 WSL 1 环境中运行 `/bin/bash`，它作为 Windows 任务管理器里的一个真实进程存在，内部加载的却是 Linux ELF 文件而非 Windows PE 文件，甚至没有 `ntdll.dll`；
4. 即使在极端攻击场景下普通内核态（Ring 0）出现漏洞，开启 Credential Guard 的系统仍能守住 `LsaIso.exe` 内部保存的域凭据哈希。

原因正如本课主题所言：**Windows 中的进程并非生而平等（Not all processes are created equally）**。微软为了解决**高权限篡改防御**、**无 Win32 包袱的内核存储/跨系统兼容**以及**抵御 Ring 0 内核沦陷**三大工程挑战，在标准进程之外演化出了五类关键特殊进程。

下表从底层结构与安全边界维度，横向对比 Windows 中的六大进程形态：

| 进程类型 | 是否拥有 `PEB` 与 `ntdll.dll` | 所处特权与信任层 | 典型系统实例 | 核心设计目标 |
| :--- | :--- | :--- | :--- | :--- |
| **标准进程（Standard）** | 有完整 `PEB` 与 Win32 子系统 DLL | VTL 0 / Ring 3 | `notepad.exe`、浏览器、游戏 | 运行常规 Windows 应用程序 |
| **受保护进程（PP）** | 有（仅允许特定高信任签名 DLL） | VTL 0 / Ring 3 | `mfpmp.exe`（媒体保护路径）、`System` | Vista 引入的强保护容器，防本地管理员窃取 DRM 内容 |
| **轻量受保护进程（PPL）** | 有（仅允许同级或更高级签名 DLL） | VTL 0 / Ring 3 | `csrss.exe`、`services.exe`、`lsass.exe`、`MsMpEng.exe` | 分级保护核心系统服务、凭据管理与安全软件防被强杀/注入 |
| **最小进程（Minimal）** | **无**（无 `.exe`、无 `PEB`、无用户线程） | VTL 0 / 仅借用私有地址空间 | `System` (PID 4)、`Registry`、`MemCompression`、`Secure System` | 为内核子系统提供独立的私有虚拟内存容器 |
| **微进程（Pico）** | **无**（加载 ELF 等非 Win32 映像） | VTL 0 / Ring 3 + Pico Provider | WSL 1 下的 `/init`、`/bin/bash` | 绕过 Win32 子系统，由内核驱动直接翻译异构系统调用 |
| **信任小程序（Trustlet / IUM）** | 极简隔离环境（`iumdll.dll`，非完整 Win32） | **VTL 1** / 隔离用户态 | `LsaIso.exe`、`BioIso.exe`、`NgcIso.exe` | 借助 Hyper-V 与硬件 SLAT，连 VTL 0 内核都无法读取其内存 |

下面用架构图直观呈现这几类特殊进程在 **VTL 0**、**VTL 1** 与 **Hypervisor（Ring -1）** 中的层次分布：

```mermaid
flowchart TB
    subgraph VTL0["VTL 0 常规世界 (Normal World)"]
        subgraph V0U["VTL 0 用户态 (Ring 3)"]
            STD["标准进程 (notepad / 普通软件)"]
            PPL["受保护进程 PP / PPL (csrss / lsass / Defender)"]
            PICO["微进程 Pico Process (WSL 1 Linux ELF)"]
            MIN["最小进程 Minimal (MemCompression / Registry 无用户线程)"]
        end
        subgraph V0K["VTL 0 内核态 (Ring 0)"]
            NTOS["ntoskrnl.exe (PS_PROTECTION 校验与调度)"]
            LXC["Pico Provider 驱动 (如 lxcore.sys)"]
        end
        STD -->|"Win32 / ntdll syscall"| NTOS
        PPL -->|"受限句柄与代码完整性校验"| NTOS
        PICO -->|"拦截 Linux syscall 转发"| LXC
        MIN -.->|"仅供内核管理私有虚拟地址空间"| NTOS
    end

    subgraph VTL1["VTL 1 安全世界 (Secure World)"]
        subgraph V1U["隔离用户态 IUM"]
            TR["Trustlet 信任小程序 (LsaIso / BioIso / NgcIso)"]
        end
        subgraph V1K["安全内核态"]
            SK["securekernel.exe 安全内核"]
        end
        TR -->|"极简 IUM 系统调用"| SK
    end

    HV["Hyper-V Hypervisor (Ring -1) 与硬件 SLAT / EPT 内存权限强制隔离"]

    NTOS -->|"发起安全调用 VSMCALL"| SK
    SK -->|"返回受控结果"| NTOS
    VTL0 --> HV
    VTL1 --> HV
```

---

## 二、受保护进程（PP）与轻量受保护进程（PPL）：打破“管理员即上帝”的旧规则

### 1. 从 DRM 到全系统防御的演进

在早期 Windows（XP 及之前）的安全模型中，只要一个进程拥有管理员令牌并启用 `SeDebugPrivilege` 特权，就可以调用 `OpenProcess(PROCESS_ALL_ACCESS, ...)` 打开任意其他用户态进程，读取其内存、挂起线程或强行终止它。

- **Windows Vista 引入 Protected Processes (PP)**：最初是为了满足蓝光/高清数字版权管理（DRM / Protected Media Path）的合规需求——即使电脑的主人是管理员，也不能从播放进程（如 `mfpmp.exe`）内存中直接拖出解密后的影音密钥。但传统 PP 只有“受保护 / 不受保护”两档，且必须使用微软独家的 Windows Media 证书签名，无法开放给一般系统组件或安全厂商。
- **Windows 8.1 引入 Protected Processes Light (PPL)**：微软将保护模型升级为**“类型（Type）+ 签名者层级（Signer）”**的二维矩阵，并将其全面推广到系统最关键的守护进程：
  - 系统核心信任基座：`smss.exe`、`csrss.exe`、`wininit.exe`、`services.exe`（`WinTcb-Light`）；
  - 凭据管理核心：`lsass.exe` 开启 LSA 保护（`RunAsPPL=1`）后运行于 `Lsa-Light`；
  - 第三方杀毒软件与 EDR：通过微软认证的 **ELAM（Early Launch Anti-Malware）** 驱动登记其用户态服务签名证书后，即可让安全代理运行于 `Antimalware-Light`，防止恶意软件拿到管理员权限后直接调用 `TerminateProcess` 杀掉安全客户端。

### 2. 内核底层表示：`EPROCESS.Protection`（`PS_PROTECTION`）位域解析

Windows 内核在每个进程的 `EPROCESS` 结构体中保存了一个仅占 **1 个字节（8 bit）** 的字段 `Protection`（类型为 `PS_PROTECTION`）。正是这 1 个字节，决定了跨进程句柄申请时的生死大权：

```text
  EPROCESS.Protection (1 Byte = 8 Bits, 结构体 _PS_PROTECTION)

  Bit:    7     6     5     4   |   3   |   2     1     0
        +-----------------------+-------+-------------------+
        |     Signer (4 bits)   | Audit |   Type (3 bits)   |
        +-----------------------+-------+-------------------+
         高 4 位：签名者信任等级   审计位    低 3 位：保护大类

  计算公式: RawByte = (Signer << 4) | (Audit << 3) | Type

  [Type (低 3 位)]                         [Signer (高 4 位)]
    0 = PsProtectedTypeNone (无保护)         0 = None            5 = Windows
    1 = PsProtectedTypeProtectedLight (PPL)  1 = Authenticode    6 = WinTcb
    2 = PsProtectedTypeProtected (PP)        2 = CodeGen         7 = WinSystem
                                             3 = Antimalware     8 = App
                                             4 = Lsa
```

例如：
- `csrss.exe` / `services.exe` 的内核保护字节为 **`0x61`** = `(6 << 4) | 1` = `WinTcb-Light`；
- 开启 `RunAsPPL` 后的 `lsass.exe` 为 **`0x41`** = `(4 << 4) | 1` = `Lsa-Light`；
- Windows Defender（`MsMpEng.exe`）为 **`0x31`** = `(3 << 4) | 1` = `Antimalware-Light`；
- 经典 DRM 进程 `mfpmp.exe` 为 **`0x52`** = `(5 << 4) | 2` = `Windows-Protected (PP)`；
- `System` 进程为 **`0x72`** = `(7 << 4) | 2` = `WinSystem-Protected (PP)`。

### 3. 极易踩坑的非对称支配规则与句柄权限剥离

当进程 A 尝试打开受保护进程 B 的句柄时，内核会调用 `PsTestProtectedProcessIncompatibility` 查询内部支配矩阵（`RtlProtectedAccess`）。请务必牢记两条**非常反直觉的核心规则**：

1. **类型大类硬边界（PP > PPL > None）**：任何 **PPL（`Type=1`）都绝对无法支配完整的 PP（`Type=2`）**——哪怕调用方是极高权限的 `WinTcb-Light (0x61)`，也无法对 `Windows-Protected (0x52)` 获取完全访问权限。
2. **签名者并非简单按数字比大小**：最经典的例子是 **`Lsa (4)` 与 `Antimalware (3)` 相互隔离**！虽然数值上 `4 > 3`，但微软在设计上刻意让 `Antimalware-Light (0x31)` **不能**支配 `Lsa-Light (0x41)`（防止第三方杀毒软件或被劫持的杀软进程直接读取 LSASS 内存中的用户密码哈希），反之 `Lsa-Light` 也不能支配 `Antimalware-Light`。只有更高层的 `WinTcb (6)` 和 `WinSystem (7)` 才能向下支配它们。

当调用方**不满足支配条件**时，内核并不会让所有查询都瘫痪，而是会**强制剥离危险访问权限**：
- **严厉禁止**：`PROCESS_VM_READ`、`PROCESS_VM_WRITE`、`PROCESS_VM_OPERATION`、`PROCESS_CREATE_THREAD`、`PROCESS_TERMINATE`、`PROCESS_DUP_HANDLE` 全部拒绝（返回 `ERROR_ACCESS_DENIED`）；
- **仅放行极简只读权限**：通常仅允许 `PROCESS_QUERY_LIMITED_INFORMATION`（查进程名、退出码、保护级别等基本元数据）与 `SYNCHRONIZE`（等待进程退出）；
- **代码完整性联动**：受保护进程加载任何 DLL 时，内核代码完整性模块（`CI.dll`）都会强制校验该 DLL 的数字签名是否达到对应级别，彻底阻断未签名 DLL 通过常规方式加载进受保护进程。

### 4. 本地实测实验：Python `PS_PROTECTION` 字节解码与支配矩阵校验器

在离线分析 WinDbg 内存转储或编写安全审计工具时，手动换算 `0x61`、`0x41`、`0x52` 等十六进制字节极易出错。下面这段跨平台 Python 3 脚本可直接在本地运行，准确解码任意 `PS_PROTECTION` 字节并模拟内核支配判定：

```python
#!/usr/bin/env python3
"""
文件名：ps_protection_decoder.py
用途：Windows 内核 EPROCESS.Protection (PS_PROTECTION) 字节解码与保护支配关系验证器
运行方式：python3 ps_protection_decoder.py
"""

# 保护大类（低 3 位: Bits 0..2）
PROTECTED_TYPES = {
    0: "None (非受保护)",
    1: "ProtectedLight (PPL)",
    2: "Protected (PP)",
}

# 签名者等级（高 4 位: Bits 4..7）
PROTECTED_SIGNERS = {
    0: "None",
    1: "Authenticode",
    2: "CodeGen",
    3: "Antimalware",
    4: "Lsa",
    5: "Windows",
    6: "WinTcb",
    7: "WinSystem",
    8: "App",
}

# 依据 Windows Internals (RtlProtectedAccess 规则) 构建的 Signer 支配集合
# 注意：Lsa(4) 与 Antimalware(3) 相互隔离，且 Windows(5) 不支配 Lsa(4)
SIGNER_DOMINANCE = {
    0: set(),
    1: {1},
    2: {2},
    3: {3},
    4: {4},
    5: {1, 2, 3, 5},
    6: {1, 2, 3, 4, 5, 6, 8},
    7: {1, 2, 3, 4, 5, 6, 7, 8},
    8: {8},
}


def decode_ps_protection(raw_byte: int) -> dict:
    """按位域解析 1 字节的 PS_PROTECTION 原始值"""
    p_type = raw_byte & 0x07          # 掩码 0b0000_0111 提取 Type
    audit  = (raw_byte >> 3) & 0x01   # 右移 3 位提取 Audit 审计标志
    signer = (raw_byte >> 4) & 0x0F   # 右移 4 位提取 Signer 签名者等级
    return {
        "raw": raw_byte,
        "type": p_type,
        "type_name": PROTECTED_TYPES.get(p_type, f"Unknown({p_type})"),
        "audit": audit,
        "signer": signer,
        "signer_name": PROTECTED_SIGNERS.get(signer, f"Unknown({signer})"),
    }


def can_dominate(caller_byte: int, target_byte: int) -> bool:
    """判断 Caller 进程在保护等级上是否可支配 Target 进程"""
    c = decode_ps_protection(caller_byte)
    t = decode_ps_protection(target_byte)

    if t["type"] == 0:
        return True                   # 目标未受保护，不触发 PP/PPL 拦截
    if c["type"] == 0:
        return False                  # 普通进程（含管理员）无法支配任何受保护进程
    if c["type"] < t["type"]:
        return False                  # PPL(1) 永远无法支配完整 PP(2)
    return t["signer"] in SIGNER_DOMINANCE.get(c["signer"], set())


if __name__ == "__main__":
    samples = [
        ("notepad.exe (标准进程)", 0x00),
        ("MsMpEng.exe (Defender)", 0x31),
        ("lsass.exe (RunAsPPL=1)", 0x41),
        ("csrss.exe / services.exe", 0x61),
        ("mfpmp.exe (DRM 媒体保护)", 0x52),
        ("System / MemCompression", 0x72),
    ]

    print("=== 1. PS_PROTECTION 位域解码 ===")
    for name, val in samples:
        info = decode_ps_protection(val)
        print(
            f"0x{val:02X} | {name:<26} | "
            f"Type={info['type']} ({info['type_name']}) | "
            f"Audit={info['audit']} | "
            f"Signer={info['signer']} ({info['signer_name']})"
        )

    print("\n=== 2. 跨进程全权限访问支配关系校验 ===")
    pairs = [
        ("标准管理员进程", 0x00, "lsass.exe (Lsa-Light)", 0x41),
        ("AV/EDR (Antimalware-Light)", 0x31, "lsass.exe (Lsa-Light)", 0x41),
        ("lsass.exe (Lsa-Light)", 0x41, "AV/EDR (Antimalware-Light)", 0x31),
        ("services.exe (WinTcb-Light)", 0x61, "lsass.exe (Lsa-Light)", 0x41),
        ("services.exe (WinTcb-Light)", 0x61, "mfpmp.exe (Windows-PP)", 0x52),
        ("System (WinSystem-PP)", 0x72, "services.exe (WinTcb-Light)", 0x61),
    ]
    for c_name, c_val, t_name, t_val in pairs:
        allowed = can_dominate(c_val, t_val)
        verdict = "允许支配 (ALLOWED)" if allowed else "权限剥离/拒绝 (BLOCKED)"
        print(f"{c_name} [0x{c_val:02X}] -> {t_name} [0x{t_val:02X}] : {verdict}")
```

上述脚本本地实测运行输出如下：

```text
=== 1. PS_PROTECTION 位域解码 ===
0x00 | notepad.exe (标准进程)         | Type=0 (None (非受保护)) | Audit=0 | Signer=0 (None)
0x31 | MsMpEng.exe (Defender)     | Type=1 (ProtectedLight (PPL)) | Audit=0 | Signer=3 (Antimalware)
0x41 | lsass.exe (RunAsPPL=1)     | Type=1 (ProtectedLight (PPL)) | Audit=0 | Signer=4 (Lsa)
0x61 | csrss.exe / services.exe   | Type=1 (ProtectedLight (PPL)) | Audit=0 | Signer=6 (WinTcb)
0x52 | mfpmp.exe (DRM 媒体保护)       | Type=2 (Protected (PP)) | Audit=0 | Signer=5 (Windows)
0x72 | System / MemCompression    | Type=2 (Protected (PP)) | Audit=0 | Signer=7 (WinSystem)

=== 2. 跨进程全权限访问支配关系校验 ===
标准管理员进程 [0x00] -> lsass.exe (Lsa-Light) [0x41] : 权限剥离/拒绝 (BLOCKED)
AV/EDR (Antimalware-Light) [0x31] -> lsass.exe (Lsa-Light) [0x41] : 权限剥离/拒绝 (BLOCKED)
lsass.exe (Lsa-Light) [0x41] -> AV/EDR (Antimalware-Light) [0x31] : 权限剥离/拒绝 (BLOCKED)
services.exe (WinTcb-Light) [0x61] -> lsass.exe (Lsa-Light) [0x41] : 允许支配 (ALLOWED)
services.exe (WinTcb-Light) [0x61] -> mfpmp.exe (Windows-PP) [0x52] : 权限剥离/拒绝 (BLOCKED)
System (WinSystem-PP) [0x72] -> services.exe (WinTcb-Light) [0x61] : 允许支配 (ALLOWED)
```

### 5. Win32 API 只读审计示例：合法查询目标进程的保护等级

在 Windows 8.1 及更高版本上，微软公开了标准只读接口 `GetProcessInformation(..., ProcessProtectionLevelInfo, ...)`，仅凭最低权限句柄 `PROCESS_QUERY_LIMITED_INFORMATION` 即可安全查询本机任意进程的保护级别（注意：Win32 返回的 `PROTECTION_LEVEL_*` 枚举常量与内核态原始 `PS_PROTECTION` 字节值编码不同，不要混为一谈）：

```c
// 文件名：query_ppl_info.c
// 编译命令（Windows MSVC）：
//   cl /W4 query_ppl_info.c /link kernel32.lib
#include <windows.h>
#include <stdio.h>
#include <stdlib.h>

// 将 Win32 PROTECTION_LEVEL_* 枚举常量转换为可读名称
static const char* ProtectionLevelToStr(DWORD level) {
    switch (level) {
        case PROTECTION_LEVEL_WINTCB_LIGHT:      return "WinTcb-Light (PPL)";
        case PROTECTION_LEVEL_WINDOWS:           return "Windows (PP)";
        case PROTECTION_LEVEL_WINDOWS_LIGHT:     return "Windows-Light (PPL)";
        case PROTECTION_LEVEL_ANTIMALWARE_LIGHT: return "Antimalware-Light (PPL)";
        case PROTECTION_LEVEL_LSA_LIGHT:         return "Lsa-Light (PPL)";
        case PROTECTION_LEVEL_WINTCB:            return "WinTcb (PP)";
        case PROTECTION_LEVEL_CODEGEN_LIGHT:     return "CodeGen-Light (PPL)";
        case PROTECTION_LEVEL_AUTHENTICODE:      return "Authenticode (PP)";
        case PROTECTION_LEVEL_PPL_APP:           return "App-Light (PPL)";
        case PROTECTION_LEVEL_NONE:              return "None (标准未保护进程)";
        default:                                 return "Unknown / Newer OS Level";
    }
}

int main(int argc, char* argv[]) {
    if (argc < 2) {
        printf("Usage: %s <PID>\n", argv[0]);
        return 1;
    }

    DWORD targetPid = (DWORD)strtoul(argv[1], NULL, 10);

    // 仅请求 PROCESS_QUERY_LIMITED_INFORMATION：即使目标是 PPL 进程也会合法放行
    HANDLE hProc = OpenProcess(PROCESS_QUERY_LIMITED_INFORMATION, FALSE, targetPid);
    if (hProc == NULL) {
        printf("[!] OpenProcess(%lu) failed, LastError = %lu\n", targetPid, GetLastError());
        return 1;
    }

    PROCESS_PROTECTION_LEVEL_INFORMATION ppli = { 0 };
    if (GetProcessInformation(hProc, ProcessProtectionLevelInfo, &ppli, sizeof(ppli))) {
        printf("[+] PID %lu ProtectionLevel = 0x%08lX (%s)\n",
               targetPid, ppli.ProtectionLevel, ProtectionLevelToStr(ppli.ProtectionLevel));
    } else {
        printf("[!] GetProcessInformation failed, LastError = %lu\n", GetLastError());
    }

    CloseHandle(hProc);
    return 0;
}
```

Windows 环境针对典型系统 PID 查询的预期输出示例：

```text
C:\lab> query_ppl_info.exe 712
[+] PID 712 ProtectionLevel = 0x00000004 (Lsa-Light (PPL))

C:\lab> query_ppl_info.exe 548
[+] PID 548 ProtectionLevel = 0x00000000 (WinTcb-Light (PPL))

C:\lab> query_ppl_info.exe 9420
[+] PID 9420 ProtectionLevel = 0xFFFFFFFE (None (标准未保护进程))
```

> [!TIP]
> **逆向与蓝队攻防视角：为什么蓝队高度警惕 BYOVD（自带易受攻击驱动）？**
> PPL 成功堵死了纯用户态管理员对 `lsass.exe` 与 EDR 进程的篡改路径。然而，`EPROCESS.Protection` 字节本身存放在 **VTL 0 的内核态内存**中。因此，近年来高阶恶意软件转而采用 **BYOVD（Bring Your Own Vulnerable Driver）** 战术——释放一个拥有合法旧数字签名、却包含任意内核读写漏洞的第三方驱动，试图从 Ring 0 篡改内核状态。微软应对这一结构性威胁的终极答案，就是后文第四节的 **VBS / HVCI 与 VTL 1 Trustlet** 以及 **易受攻击驱动程序阻止列表**。

---

## 三、最小进程（Minimal Process）与微进程（Pico Process）：没有 `ntdll.dll` 的“无壳容器”

### 1. 最小进程（Minimal Process）：只借用虚拟地址空间的内核专属容器

常规进程在创建时会挂载 `.exe` 映像、构建 `PEB`、映射 `ntdll.dll` 并初始化 Win32 子系统。但对于某些纯内核子系统来说，这些用户态基础设施不仅毫无用处，反而白白消耗内存与安全攻击面。

为此，Windows 内核内部实现了 `PsCreateMinimalProcess`，用来创建**最小进程（Minimal Process）**：
- **它保留了什么**：一个标准的内核 `EPROCESS` 对象、一条全局唯一的 PID 以及一套独立的私有虚拟地址空间（页表 `CR3` 与 VAD 树）。
- **它砍掉了什么**：**没有用户态可执行映像（`.exe`）、没有 `PEB`（`EPROCESS.Peb == NULL`）、没有 `ntdll.dll`、没有用户态线程**。

你在现代 Windows 10/11 任务管理器或 Process Explorer 中看到的几个“神秘系统进程”，本质上都是最小进程：
- **`System`（PID 4）**：所有纯内核系统线程（System Threads）与内核驱动的宿主进程；
- **`MemCompression`（Windows 10+）**：Windows 内存压缩存储容器。当物理内存吃紧时，内核内存管理器（Store Manager）将不活跃的物理页实时压缩后，直接塞进 `MemCompression` 的私有用户态虚拟地址空间里管理，比换出到硬盘页面文件（`pagefile.sys`）快上百倍；
- **`Registry`（Windows 10 1803+）**：专门用来映射和承载系统注册表配置单元（Registry Hives），减少内核分页池碎片与压力；
- **`Secure System`**：VTL 1 安全内核在 VTL 0 侧对应的代理占位进程。

### 2. 微进程（Pico Process）与 WSL 1：让原生 Linux ELF 跑在 Windows 内核上

**微进程（Pico Process）** 是最小进程的“进化版”：它同样没有 `PEB` 和 `ntdll.dll`，但允许创建**用户态线程**并加载异构操作系统的可执行文件（如 Linux ELF），同时在内核侧绑定一个通过 `PsRegisterPicoProvider` 注册的驱动——**Pico Provider（微进程提供程序）**。

历史上最著名的 Pico 实战案例便是 **WSL 1（Windows Subsystem for Linux 第一代）**：

```text
  [路径 A：标准 Win32 进程]                       [路径 B：WSL 1 Pico 进程 (无 PEB/ntdll)]
  +----------------------------+                 +-----------------------------------+
  |  app.exe (PE 格式)          |                 |  /bin/bash (原生 Linux ELF 格式)   |
  |  -> kernel32 -> ntdll.dll  |                 |  -> glibc (直接触发 Linux syscall) |
  +-------------+--------------+                 +-----------------+-----------------+
                | Windows syscall (NT SSN)                         | Linux syscall (如 rax=1 write)
  ==============+============== CPU Ring 3 -> Ring 0 ==============+==================
                v                                                  v
  +----------------------------+                 +-----------------------------------+
  |  KiSystemCall64            |                 |  KiSystemCall64 检测到 PicoContext |
  |  -> 查 Windows SSDT 表      |                 |  -> 绕过 SSDT，直接回调 Pico 驱动  |
  |  -> ntoskrnl.exe 原生服务   |                 |  -> lxcore.sys 翻译为 NT 内核操作  |
  +----------------------------+                 +-----------------------------------+
```

当 WSL 1 里的 `/bin/bash` 执行一条原汁原味的 Linux 系统调用（如 `rax=1` 表示 Linux `sys_write`）时，CPU 陷入 Windows 内核入口 `KiSystemCall64`。内核检查当前线程是否存在 `PicoContext`，发现这是一个 Pico 线程后，便**跳过 Windows SSDT 分发**，直接把寄存器现场交给 `lxcore.sys` 注册的回调函数，由 `lxcore.sys` 将 POSIX 文件/进程语义实时翻译为 Windows NT 内核原语执行。

> 补充说明：从 **WSL 2** 开始，微软为了获得 100% 原生 Linux 系统调用兼容性与更高的文件系统 I/O 性能，架构已迁移至基于 Hyper-V 的轻量级虚拟机运行完整 Linux 内核；但 Pico Process 仍是理解 Windows 内核可扩展性与系统调用分发机制的教科书级设计。

> [!WARNING]
> **逆向与排障避坑指南：不要对 Minimal / Pico 进程套用 Win32 工具惯性**
> 1. **误报“空模块进程”**：如果你自己编写进程遍历工具或使用老旧静态检测脚本读取目标进程的 `PEB->Ldr` 来列出已加载模块，遇到 `MemCompression`、`Registry` 或 WSL 1 Pico 进程时会直接拿到 `PEB == NULL` 或空模块列表，切勿将其误判为恶意软件“进程镂空（Process Hollowing）”或工具 Bug。
> 2. **警惕用户态 API Hook 盲区**：传统仅靠向进程注入监控 DLL 并挂钩 `ntdll.dll` 的旧式防护产品，对压根不加载 `ntdll.dll` 的 Pico 进程完全失明——因此现代安全架构必须在内核层结合 ETW 与内核回调实施观测。

---

## 四、隔离用户态（IUM）与信任小程序（Trustlet）：用硬件虚拟化锁死内核边界

前面我们看到：PPL 解决了“用户态高权限篡改”问题，但它本身依赖 VTL 0 内核来执法。如果把操作系统比作一座金库，传统内核态（Ring 0）就是金库管理员——一旦管理员本身被内核漏洞或恶意驱动攻破，整个金库就会彻底失守。

为了把最核心的密钥与凭据从“单点信任 Ring 0”的困境中解救出来，Windows 10/11 引入了基于硬件虚拟化的 **VBS（Virtualization-Based Security）** 架构，将系统在逻辑上垂直劈成两个信任世界：

- **VTL 0（常规世界）**：包含传统 Windows 内核（`ntoskrnl.exe`）、全部第三方硬件驱动以及所有标准/PP/PPL 进程。
- **VTL 1（安全世界）**：由位于 **Ring -1** 的 **Hyper-V 监控程序（Hypervisor）** 与 CPU **SLAT（Intel EPT / AMD NPT）** 硬件页表强力护卫，只运行微软极精简的 **安全内核（`securekernel.exe`）** 和被称为 **信任小程序（Trustlet）** 的隔离用户态进程（Isolated User Mode, IUM）。

### Trustlet 的四大核心运行机制

1. **硬件级物理内存隐身**：Hypervisor 通过硬件 SLAT 页表，直接撤销了 VTL 0 对所有 VTL 1 物理内存页的读/写/执行权限。即便 VTL 0 的 Ring 0 内核代码（包括具备任意内核读写能力的恶意驱动）试图窥探某个 Trustlet 的私有内存，CPU 硬件会立即触发 **VM-Exit** 交由 Hypervisor 拦截拒绝。
2. **VTL 0 侧的“影子代理”**：为了复用现有复杂的 Windows 线程调度器，每个 Trustlet 都在 VTL 0 保留一个极简的代理 `EPROCESS`（任务管理器里能看到 `LsaIso.exe`，但无法读取其内存、也无法挂载调试器），而其真实代码、栈、堆和机密数据全部驻留在 VTL 1 内存中。
3. **极小攻击面与严格签名策略**：Trustlet 不能调用庞杂的 Win32 GUI/GDI 或常规文件 API，只能通过极简的 `iumdll.dll` / `iumbase.dll` 发起少量安全系统调用，且必须经由专门的微软 IUM 证书签名，其 PE 文件中包含特殊的 `.tPolicy` 节区用于向安全内核声明身份策略。
4. **典型真实应用**：
   - **`LsaIso.exe`（Windows Defender Credential Guard）**：将域登录后的 NTLM 密码哈希与 Kerberos TGT 票据移出 VTL 0 的 `lsass.exe`，锁进 VTL 1 的 `LsaIso.exe` 中。VTL 0 的 `lsass.exe` 仅通过受控的 RPC/ALPC 通道请求 `LsaIso.exe` 代为完成认证签名，即使有人在 VTL 0 完整转储 `lsass.exe` 内存，也拿不到可重放的明文凭据或有效哈希；
   - **`BioIso.exe` 与 `NgcIso.exe`**：分别负责隔离 Windows Hello 生物识别模板与下一代加密密钥材料。

> [!TIP]
> **逆向分析与蓝队纵深防御衔接**
> 在企业红蓝对抗演练与终端安全加固中，记住这三层递进防线就能彻底看懂现代 Windows 凭据防护的演进逻辑：
> - **第一层（LSA 保护 / `RunAsPPL`）**：将 `lsass.exe` 提升为 `Lsa-Light (0x41)`，从内核句柄层阻断用户态管理员直接转储内存；
> - **第二层（HVCI 内存完整性 + 易受攻击驱动阻止列表）**：借助 VTL 1 校验内核代码页完整性，阻止未授权或已知漏洞驱动（BYOVD）污染 Ring 0；
> - **第三层（Credential Guard / `LsaIso.exe`）**：将核心凭据隔离到 VTL 1 Trustlet，即使 VTL 0 彻底沦陷仍能守住凭据底线。

---

## 五、防御审计速查：PowerShell 巡检与 WinDbg 内核观察命令

在合法维护本机或搭建 Windows 内核分析实验环境时，可以使用以下只读命令验证本课介绍的各类特殊进程与硬件隔离状态。

### 1. PowerShell 只读巡检脚本（检查 VBS、Credential Guard 与关键特殊进程）

```powershell
# 文件名：audit_special_processes.ps1
# 需在 Windows PowerShell 中运行（仅执行只读查询，不修改任何系统配置）

Write-Host "=== 1. 检查 VBS / HVCI / Credential Guard (VTL 1) 运行状态 ===" -ForegroundColor Cyan
$dg = Get-CimInstance -ClassName Win32_DeviceGuard -Namespace root\Microsoft\Windows\DeviceGuard -ErrorAction SilentlyContinue
if ($dg) {
    # VirtualizationBasedSecurityStatus: 0=未启用, 1=已启用未运行, 2=正在运行
    Write-Host "VBS Status (2=Running)      : $($dg.VirtualizationBasedSecurityStatus)"
    # SecurityServicesRunning: 1=Credential Guard, 2=HVCI (内存完整性)
    Write-Host "Running VBS Services        : $($dg.SecurityServicesRunning -join ', ')"
} else {
    Write-Host "无法读取 Win32_DeviceGuard（可能需要管理员权限或系统版本不支持）"
}

Write-Host "`n=== 2. 检查 LSASS RunAsPPL 注册表配置 ===" -ForegroundColor Cyan
$lsaKey = Get-ItemProperty -Path "HKLM:\SYSTEM\CurrentControlSet\Control\Lsa" -Name "RunAsPPL" -ErrorAction SilentlyContinue
Write-Host "LSA RunAsPPL Value          : $(if ($null -ne $lsaKey.RunAsPPL) { $lsaKey.RunAsPPL } else { '未显式设置 (默认可能依赖 UEFI 锁定)' })"

Write-Host "`n=== 3. 检索典型特殊进程（Minimal / Trustlet / PPL） ===" -ForegroundColor Cyan
$targets = @("System", "Registry", "MemCompression", "Secure System", "LsaIso", "lsass", "csrss", "MsMpEng")
Get-Process -ErrorAction SilentlyContinue |
    Where-Object { $targets -contains $_.ProcessName } |
    Select-Object Id, ProcessName, @{Name="WorkingSetMB"; Expression={[math]::Round($_.WorkingSet64 / 1MB, 1)}} |
    Sort-Object Id |
    Format-Table -AutoSize
```

### 2. WinDbg 本地内核调试概念指令（观察 `EPROCESS.Protection`）

如果你在测试虚拟机中配置了 WinDbg 内核调试（Kernel Debugging）并加载了微软官方公开符号（PDB），可以通过如下标准只读命令直接查看内核结构体定义与进程保护字节（注意：不同 Windows 版本的具体字段偏移会变化，务必始终以符号解析结果为准）：

```text
# 1. 查看 _PS_PROTECTION 位域结构定义（验证 Type / Audit / Signer 位宽）
kd> dt nt!_PS_PROTECTION

# 2. 查看 _EPROCESS 结构体中 Protection 与 Minimal/Pico 相关标志位所在偏移
kd> dt nt!_EPROCESS Protection Flags3

# 3. 定位指定进程（如 lsass.exe）的 EPROCESS 对象地址（此处 <EPROCESS_ADDR> 以实际输出为准）
kd> !process 0 0 lsass.exe

# 4. 读取该 EPROCESS 对应的 Protection 字段与具体位域值
kd> dt nt!_EPROCESS <EPROCESS_ADDR> Protection.
```

结合我们在第二节编写的 `ps_protection_decoder.py`，把 WinDbg 输出的 `Level` 十六进制字节代入解码器，就能立刻确认目标进程的精确保护大类与签名者层级。

---

## 课后动手小练习

### 练习 1：手算解码 `PS_PROTECTION` 字节与支配关系判断
假设你在 WinDbg 分析一份 Windows 内核转储时，观察到四个进程的 `EPROCESS.Protection.Level` 原始字节分别为：
- 进程 A：`0x61`
- 进程 B：`0x41`
- 进程 C：`0x31`
- 进程 D：`0x52`

请不借助脚本手算回答：
1. 这四个字节分别对应怎样的 `Type`（保护大类）、`Audit` 与 `Signer`（签名者层级）？
2. 进程 A 能否支配进程 D？进程 B 能否支配进程 C？请给出底层原因。

<details><summary>点击查看参考答案与解析</summary>

1. **逐字节位域拆解（公式：`高4位 = Signer`，`Bit 3 = Audit`，`低3位 = Type`）**：
   - **进程 A (`0x61` = `0110_0001b`)**：`Signer = 6 (WinTcb)`，`Audit = 0`，`Type = 1 (ProtectedLight / PPL)` → **`WinTcb-Light`**（如 `services.exe`、`csrss.exe`）。
   - **进程 B (`0x41` = `0100_0001b`)**：`Signer = 4 (Lsa)`，`Audit = 0`，`Type = 1 (ProtectedLight / PPL)` → **`Lsa-Light`**（如开启保护的 `lsass.exe`）。
   - **进程 C (`0x31` = `0011_0001b`)**：`Signer = 3 (Antimalware)`，`Audit = 0`，`Type = 1 (ProtectedLight / PPL)` → **`Antimalware-Light`**（如 Windows Defender / EDR）。
   - **进程 D (`0x52` = `0101_0010b`)**：`Signer = 5 (Windows)`，`Audit = 0`，`Type = 2 (Protected / PP)` → **`Windows-Protected`**（完整受保护进程）。

2. **支配关系判定**：
   - **进程 A (`0x61`) 不能支配进程 D (`0x52`)**：尽管 `WinTcb (6)` 的签名者编号大于 `Windows (5)`，但进程 A 属于 `ProtectedLight (Type=1)`，而进程 D 属于完整的 `Protected (Type=2)`。根据内核保护规则，任何 PPL 都不能支配完整 PP。
   - **进程 B (`0x41`) 不能支配进程 C (`0x31`)**：`Signer` 支配矩阵并非按数值线性比较，`Lsa (4)` 与 `Antimalware (3)` 被刻意设计为相互隔离的对等域，既防止反病毒服务读取 LSASS 凭据，也防止两者越界互相操控。

</details>

### 练习 2：`MemCompression` 与 WSL 1 Pico 进程的底层特征辨析
一名刚接触 Windows 逆向的同学提出了两个困惑：
1. “我的任务管理器里 `MemCompression` 占了 800 MB 内存，但我用工具查它的 `PEB` 和加载的 DLL 列表全是空的，是不是中了隐藏模块的木马？”
2. “WSL 1 里的 Linux 程序也是跑在 Windows 上，为什么不需要 `ntdll.dll` 就能调用 `write()` 打印文字？”

请用本课所学底层机制逐一解答。

<details><summary>点击查看参考答案与解析</summary>

1. **关于 `MemCompression`**：
   - 这是 Windows 10 及以上版本内置的合法**最小进程（Minimal Process）**，并非木马。Windows 内存管理器利用它的私有虚拟地址空间来集中存放压缩后的内存页面，以大幅减少磁盘页面文件读写。
   - 最小进程在内核创建时被刻意剥离了用户态映像、`PEB`、`ntdll.dll` 和用户线程，因此工具查不到 `PEB` 和 DLL 属于完全正常的架构特征。
2. **关于 WSL 1 的 `write()` 系统调用**：
   - WSL 1 中的 Linux 进程本质上是**微进程（Pico Process）**，直接装载原生 Linux ELF 二进制文件，不依赖 Win32 子系统或 `ntdll.dll`。
   - 当 ELF 内的代码直接执行 Linux `syscall` 指令（如 x86-64 下 `rax=1` 表示 `sys_write`）进入 Ring 0 后，Windows 内核的 `KiSystemCall64` 检测到该线程关联了 `PicoContext`，不会去查常规 Windows SSDT，而是把系统调用直接路由给注册的 **Pico Provider 内核驱动（`lxcore.sys`）**，由驱动将其实时翻译为 Windows NT 底层 I/O 操作完成输出。

</details>

### 练习 3：企业纵深防御架构推演——`RunAsPPL` 与 Credential Guard (`LsaIso.exe`) 的边界差异
某企业安全团队已经在所有终端上通过注册表为 `lsass.exe` 开启了 `RunAsPPL=1`。团队里有人认为：“既然管理员都打不开 `lsass.exe` 的内存读取权限了，就没必要再折腾硬件虚拟化去开启 Credential Guard 了。”请从威胁模型和内核信任边界角度指出这种观点的局限性。

<details><summary>点击查看参考答案与解析</summary>

- **`RunAsPPL` 的防护边界停留在 VTL 0（Ring 0）内部**：
  - `RunAsPPL` 确实能有效阻断所有纯用户态（包括本地 `Administrator` 和 `SYSTEM`）进程通过 `OpenProcess(PROCESS_VM_READ)` 读取 `lsass.exe` 内存。
  - 但 `EPROCESS.Protection` 字节与 `lsass.exe` 的内存页依然位于 **VTL 0**。如果攻击者利用内核 0-day 漏洞，或者在缺乏驱动拦截的系统上加载带有任意内核读写漏洞的合法签名旧驱动（BYOVD），一旦获得 VTL 0 Ring 0 权限，仍然可以直接绕过用户态句柄检查，从内核态访问 `lsass.exe` 内存。
- **Credential Guard (`LsaIso.exe`) 将信任根下沉至硬件与 Hypervisor（Ring -1 / VTL 1）**：
  - 开启 Credential Guard 后，核心 NTLM 哈希与 Kerberos TGT 凭据被迁移至运行在 **VTL 1 隔离用户态**的 Trustlet（`LsaIso.exe`）内部。
  - Hyper-V 通过 CPU 硬件 **SLAT（EPT/NPT）** 从物理内存层面对 VTL 0 完全屏蔽 VTL 1 内存页——即便 VTL 0 的 Ring 0 内核完全沦陷，也无法读取 `LsaIso.exe` 中的敏感凭据。
- **最佳实践**：两者并非互相替代，而是互补的纵深防御——在终端同时启用 `RunAsPPL` + **HVCI（内存完整性）** + **易受攻击驱动阻止列表** + **Credential Guard**，才能构建从用户态到硬件虚拟化层的闭环防护。

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[Windows 底层进程与线程机制精讲](./01-windows-internals-processes-and-threads-explained.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[Windows 虚拟内存原理解析](./03-windows-virtual-memory-explained-windows-internals.md)

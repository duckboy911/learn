# 安全安装与工程化配置 Cheat Engine：规避捆绑软件、权限原理与工作流调优（Install Cheat Engine - Avoid Viruses and Adware! | GH101）

> 📍 **当前位置**：[首页](../../../README.md) › [🧭 通关向导](../../../LEARNING-PATH.md) › [阶段 5](../../README.md) › [方向目录](../README.md) › [5.6.1 游戏内存分析入门（GH 100）](./README.md) › 第 2 / 9 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [阶段 5：细分方向进阶（6 大方向全深度展开）](../../README.md) |
> | **所属课程** | [5.6.1 Guided Hacking — Game Hacking 100 入门主线](./README.md)（第 2 / 9 课） |
> | **原视频 / 课程直达** | [YouTube: Install Cheat Engine - Avoid Viruses and Adware! \| GH101](https://www.youtube.com/watch?v=bj7kmxyCPp8&list=PLt9cUwGw6CYHfDY-vj1AFxfWCd5r9bPd4&index=2) |
> | **时长 / 章节范围** | 4:30（GH101：安全获取与安装 Cheat Engine、Windows 安全拦截排错、管理员权限与全局热键配置） |
> | **前置知识** | Windows 基础操作与 UAC 权限弹窗概念、文件哈希校验基础（SHA-256）、理解病毒木马与潜在不受欢迎程序（PUP）的区别 |
> | **资料溯源与严谨度标注** | 基于本集原视频元数据与对应核心逆向技术原理编写，原样本逐帧细节与偏移请对照原视频；本课中的供应链校验脚本与 Speedhack 墙钟审计模型均在本地环境运行验证，Windows 权限 API 演示基于公开 Win32 官方文档编写 |

## 本节学习目标

学完本课后，你将能够：

1. 准确区分获取 Cheat Engine 时的两类安全威胁——**搜索引擎假冒钓鱼站（Malvertising / 窃密木马）**与**官方免费安装器中的推广捆绑组件（PUP / Adware）**，并掌握官方校验、虚拟机隔离与源码编译三种安全部署路线。
2. 理解 Windows Defender 等安全软件将 Cheat Engine 标记为 `PUA` 或 `HackTool` 的底层原因，学会在独立虚拟机中以**最小权限目录白名单**排错，拒绝在主力物理机上盲目关闭杀毒软件。
3. 从 Windows 安全架构出发，讲清 GH101 推荐勾选 **“以管理员身份运行”** 的底层原因（UAC 拆分令牌、完整性级别、`OpenProcess` 访问检查与 `SeDebugPrivilege`）。
4. 完整掌握 GH101 推荐的工程化界面与热键配置（任务栏多窗口展开、进程暂停、变速调节、增减扫描热键），并理解**进程挂起（Process Suspension）**与**时间源缩放（Speedhack）**背后的操作系统 API 机理与服务端防御方法。

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **PUP / PUA** | 潜在不受欢迎程序 / 应用 | 虽然通常不是破坏性木马，但会在安装时静默或诱导捆绑广告软件、浏览器插件的商业推广组件 |
| **Malvertising** | 恶意广告投毒 | 攻击者购买搜索引擎竞价广告，将高仿官方下载页排在顶部以分发窃密木马（Infostealer）的常见手法 |
| **HackTool** | 双重用途安全工具分类 | 杀毒软件对内存扫描器、调试器、内核检查器等具备跨进程读写能力工具的风险标签，并不等同于病毒 |
| **SHA-256 Checksum** | SHA-256 完整性摘要 | 256 位密码学哈希值，用于验证下载的安装包是否与官方发布文件逐比特一致、未被中途篡改 |
| **Authenticode Signature** | Windows 代码数字签名 | 微软 PE 可执行文件的数字签名体系，可验证发行者身份以及二进制文件在签名后是否遭到修改 |
| **UAC (User Account Control)** | 用户账户控制 | Windows 权限隔离机制，默认让管理员账号的程序以受限的“中等完整性”令牌运行，需提权确认才能获得高权限 |
| **Integrity Level (IL)** | 完整性级别 | Windows 强制完整性控制（MIC）的核心标签，低/中完整性进程无法向高完整性进程写入内存或注入代码 |
| **`SeDebugPrivilege`** | 调试特权 | 允许高权限安全调试工具绕过常规对象 DACL 限制打开目标进程句柄（受 PPL 保护的系统关键进程除外） |
| **Virtual Machine Snapshot** | 虚拟机快照 | 在实验虚拟机的干净状态下保存磁盘与内存状态，方便在安装调试工具前后随时一键回滚 |
| **Process Suspension** | 进程挂起 | 通过暂停目标进程内所有线程执行来“冻结”程序实时状态，便于精准捕获瞬时内存值 |
| **Speedhack** | 时间源倍率缩放 | 通过 Hook 进程内的系统时钟 API（如 `QueryPerformanceCounter`）放大或缩小游戏循环感知的时间增量 $\Delta t$ |
| **Global Hotkey** | 全局快捷键 | 即使焦点停留在目标程序窗口内也能直接向分析工具发送指令的系统级按键绑定 |

---

## 一、供应链安全第一课：为什么安装 Cheat Engine 容易“中招”？

在逆向工程学习中，**“如何安全地获得干净工具”**本身就是第一堂实战安全课。GH101 专门用一集提醒初学者规避病毒和广告软件，是因为搜索下载 Cheat Engine 时存在**两层截然不同的风险**：

1. **高危真实恶意软件风险（非官方下载源 / SEO 投毒）**：
   - 搜索引擎结果页顶部经常混杂伪装成官网的广告链接，或所谓的“中文绿色破解版 / 高速下载器”。这些安装包往往捆绑了窃密木马（Infostealer）、浏览器 Cookie 窃取器甚至远控后门。
   - **铁律**：Cheat Engine 本身是免费开源软件，**绝对不需要**任何“破解版”或第三方高速下载器。
2. **官方免费安装器内的推广捆绑风险（PUP / Adware）**：
   - 官方免费提供的 Windows 安装包长期内置了第三方商业推广安装向导（常被安全引擎识别为 `OfferCore` 类 PUA）。如果用户习惯性一路闭眼点 `Next -> Accept`，系统就会被顺带装上莫名其妙的杀软试用版、浏览器工具栏或广告插件。

安全获取与部署 Cheat Engine 的规范决策流程如下：

```mermaid
flowchart TD
    A["确认合法学习目标：仅限本地靶标或内置 Tutorial"] --> B["选择干净隔离环境：推荐使用独立实验虚拟机 VM"]
    B --> C["创建安装前干净快照 Snapshot"]
    C --> D{"选择官方获取路线"}
    D --> E["路线一：官方站点 cheatengine.org 下载安装器"]
    D --> F["路线二：GitHub 官方仓库 cheat-engine/cheat-engine 源码编译"]
    E --> G["校验 SHA-256 哈希与数字签名"]
    G --> H["安装全程逐页阅读，对所有第三方推广点 Decline 拒绝"]
    F --> I["使用 Lazarus 自行构建零广告二进制"]
    H --> J["仅对专用实验目录配置受控白名单并验证无多余自启项"]
    I --> J
    J --> K["完成 GH101 权限与热键配置，拍摄就绪快照"]
```

在 Windows 上安装任何逆向工具之前，都应当先通过 PowerShell 执行**两步校验（哈希 + 数字签名）**：

```powershell
# 1. 计算安装包的 SHA-256 摘要，并与官方发布页或可信威胁情报平台（如 VirusTotal）核对
Get-FileHash -Path "C:\Downloads\CheatEngineSetup.exe" -Algorithm SHA256

# 2. 检查 PE 文件的 Authenticode 数字签名状态与签署者（SignerCertificate）
Get-AuthenticodeSignature -FilePath "C:\Downloads\CheatEngineSetup.exe" | Format-List Status, SignerCertificate, TimeStamperCertificate
```

如果你希望使用跨平台、可自动化的方式对下载到的安装包或工具二进制做初步格式与完整性核验，可以编写如下 Python 校验脚本 `verify_artifact.py`：

```python
"""安装器/工具二进制供应链自检脚本：校验文件格式魔数与 SHA-256 摘要"""

import hashlib
import struct
import sys
from pathlib import Path


def detect_binary_format(data: bytes) -> str:
    """快速识别文件头部魔数（Windows PE / Linux ELF / 未知格式）"""
    if len(data) >= 0x40 and data[:2] == b"MZ":
        # 读取 DOS 头偏移 0x3C 处的 e_lfanew，验证是否指向合法的 PE\0\0 头部签名
        pe_offset = struct.unpack_from("<I", data, 0x3C)[0]
        if pe_offset + 4 <= len(data) and data[pe_offset : pe_offset + 4] == b"PE\x00\x00":
            return f"Windows PE Executable (PE Header @ 0x{pe_offset:X})"
        return "DOS/MZ Binary (未找到标准 PE 签名)"
    if data[:4] == b"\x7fELF":
        return "Linux ELF Executable"
    return "Unknown / Non-Executable Format"


def audit_file(file_path: Path, expected_sha256: str | None = None) -> None:
    """流式计算大文件 SHA-256，并与预期官方摘要逐字符比对"""
    sha256 = hashlib.sha256()

    with file_path.open("rb") as f:
        header = f.read(4096)
        sha256.update(header)
        while chunk := f.read(65536):
            sha256.update(chunk)

    digest = sha256.hexdigest()
    size_bytes = file_path.stat().st_size

    print(f"文件名称   : {file_path.name}")
    print(f"文件大小   : {size_bytes} bytes")
    print(f"二进制格式 : {detect_binary_format(header)}")
    print(f"SHA-256    : {digest}")

    if expected_sha256:
        matched = digest.lower() == expected_sha256.strip().lower()
        status = "PASS（与官方摘要完全一致）" if matched else "FAIL（哈希不匹配，切勿运行！）"
        print(f"完整性核验 : {status}")


if __name__ == "__main__":
    if len(sys.argv) < 2:
        print("用法: python3 verify_artifact.py <文件路径> [预期SHA256]")
        sys.exit(1)
    target = Path(sys.argv[1])
    expected = sys.argv[2] if len(sys.argv) >= 3 else None
    audit_file(target, expected)
```

在本地使用一个最小化的无害模拟 PE 测试样本（`sample_installer.bin`）测试哈希一致与篡改告警两种场景，实测输出如下：

```text
文件名称   : sample_installer.bin
文件大小   : 256 bytes
二进制格式 : Windows PE Executable (PE Header @ 0x80)
SHA-256    : eef52d1656582cb18a4f2deba3aed5256f754e45998dc718845b013bccb44186
完整性核验 : PASS（与官方摘要完全一致）
--- 模拟下载源被篡改导致哈希不匹配 ---
文件名称   : sample_installer.bin
文件大小   : 256 bytes
二进制格式 : Windows PE Executable (PE Header @ 0x80)
SHA-256    : eef52d1656582cb18a4f2deba3aed5256f754e45998dc718845b013bccb44186
完整性核验 : FAIL（哈希不匹配，切勿运行！）
```

---

## 二、为什么杀毒软件会拦截 Cheat Engine？如何安全排错而不“裸奔”

很多学习者在严格从官网下载并拒绝所有推广项后，仍然会遇到 Windows Defender 弹窗拦截，甚至刚装好执行文件就被隔离。理解其背后的安全引擎判定机制，是避免误操作的关键：

1. **安装器封装触发 `PUA` 标签**：即便你在界面里点了拒绝，官方免费安装器外层的商业推广框架本身就带有推广特征，常触发 `PUA:Win32/OfferCore` 或 `PUA:Win32/CheatEngine`。
2. **工具核心能力触发 `HackTool` 启发式规则**：Cheat Engine 的合法功能就包含枚举系统进程、跨进程读写虚拟内存（`ReadProcessMemory` / `WriteProcessMemory`）、附加调试器、注入 Speedhack 辅助 DLL 等，这些行为在安全引擎视角下属于**双重用途工具（Dual-Use Tool）**，与 Frida、Process Hacker、WinDbg 插件一样容易收到风险提示。
3. **可选内核驱动与 Windows 11 内存完整性（HVCI）冲突**：Cheat Engine 高级设置中的 **DBK（Dark Byte Kernel）** 内核驱动会与内核内存交互，在启用了核心隔离（Core Isolation / Memory Integrity）与微软脆弱驱动拦截列表的现代 Windows 11 系统上会被直接拒绝加载。**初学者在 GH100 阶段完全不需要启用任何内核驱动**，纯用户态模式即可完成所有单机靶标实验。

**正确的安全排错姿势 vs. 危险的错误操作**：

| 对比维度 | ❌ 危险做法（强烈反对） | ✅ 安全工程做法（推荐标准） |
| :--- | :--- | :--- |
| **运行环境** | 直接安装在主力办公/日常游戏物理机上 | 安装在独立的 **VMware / VirtualBox / Hyper-V 实验虚拟机**中 |
| **杀软策略** | 永久关闭 Windows Defender 实时保护 | 保持实时保护开启，**仅对实验工具专用目录**（如 `C:\RETools\CheatEngine\`）添加目录级排除项 |
| **样本校验** | 忽略杀软告警，连非官方来源也一律放行 | 必须先确认来源为官网或 GitHub 源码自编译、且 SHA-256 正常后才放行 |
| **内核驱动** | 盲目关闭 HVCI 并安装第三方内核驱动 | GH100 阶段保持纯用户态默认设置，绝不触碰内核驱动选项 |

> [!WARNING]
> **高危避坑警告：永远不要在主力物理机关闭杀毒软件，也不要混用日常游戏环境！**
> 1. 关闭主力机实时防护会让你在浏览网页或解压练习素材时彻底暴露于真实勒索软件与窃密木马之下；
> 2. 如果你平时在物理机上游玩带有内核反作弊（Vanguard / EAC / BattlEye）的联机游戏，切勿在同一套 Windows 系统中安装调试工具驱动或让 Cheat Engine 驻留后台，使用虚拟机隔离是最稳妥的工程习惯。

---

## 三、底层原理解密：为什么要“以管理员身份运行”？（Windows 权限与 UAC 模型）

在 GH101 的推荐配置清单中，**第 1 条设置**就是：
> 右键点击 Cheat Engine 桌面快捷方式 -> **属性（Properties）** -> **兼容性（Compatibility）** -> 勾选 **“以管理员身份运行此程序（Run this program as an administrator）”**。

为什么必须这样做？仅仅背诵操作步骤远远不够，我们必须看清背后的 **Windows UAC 与强制完整性控制（Mandatory Integrity Control, MIC）** 模型：

```text
+-------------------------------------------------------------------+
|  场景 A：普通双击启动 Cheat Engine（即使当前账号是 Administrators）|
|  [UAC 拆分令牌 Split Token] -> Cheat Engine 令牌: Medium IL       |
|        |                                                          |
|        |  调用 OpenProcess(PROCESS_VM_READ | PROCESS_VM_WRITE)     |
|        v                                                          |
|  Windows 内核对象管理器 (ObOpenObjectByPointer / SeAccessCheck)   |
|        |-- 若目标进程为 High IL（管理员启动的靶标/调试器）         |
|        |--> 拒绝访问！返回 NULL，GetLastError() == 5 (ACCESS_DENIED)|
+-------------------------------------------------------------------+

+-------------------------------------------------------------------+
|  场景 B：勾选“以管理员身份运行”并确认 UAC 弹窗                     |
|  [提升后的完整令牌 Elevated Token] -> Cheat Engine 令牌: High IL   |
|  + 可按需启用 SeDebugPrivilege（调试特权）                         |
|        |                                                          |
|        |  调用 OpenProcess(PROCESS_VM_READ | PROCESS_VM_WRITE)     |
|        v                                                          |
|  Windows 内核权限校验通过（对非 PPL 保护的本地普通/管理员实验进程） |
|        |--> 返回有效进程句柄 HANDLE，允许正常扫描与单步调试        |
+-------------------------------------------------------------------+
```

下面这段精简、无害的 C 语言 Windows API 原理示例程序，清晰展示了内存扫描器在打开一个本地目标进程句柄时，操作系统权限校验是如何返回并触发 `ERROR_ACCESS_DENIED (5)` 的（本示例仅尝试以只读查询方式打开指定 PID 并打印权限诊断信息，不做任何内存修改）：

```c
/* 文件名: win_openprocess_check.c（Windows 平台 API 权限诊断演示）
 * 用途: 演示 OpenProcess 权限检查与 UAC 完整性级别导致的 ERROR_ACCESS_DENIED (5)
 * 编译 (MSVC): cl /W4 win_openprocess_check.c
 * 编译 (MinGW): x86_64-w64-mingw32-gcc -Wall win_openprocess_check.c -o check_access.exe
 */
#ifdef _WIN32
#include <windows.h>
#include <stdio.h>
#include <stdlib.h>

int main(int argc, char *argv[]) {
    if (argc < 2) {
        printf("用法: %s <本地测试目标PID>\n", argv[0]);
        return 1;
    }

    DWORD target_pid = (DWORD)strtoul(argv[1], NULL, 10);

    /* 申请最小化的内存读取与信息查询掩码（Cheat Engine 扫描内存时的基础权限） */
    DWORD desired_access = PROCESS_VM_READ | PROCESS_QUERY_INFORMATION;

    /* 向 Windows 内核申请目标进程句柄 */
    HANDLE hProcess = OpenProcess(desired_access, FALSE, target_pid);
    if (hProcess == NULL) {
        DWORD err = GetLastError();
        printf("[-] OpenProcess(PID=%lu) 失败，错误码: %lu\n", target_pid, err);
        if (err == ERROR_ACCESS_DENIED) {
            printf("    -> 诊断: ERROR_ACCESS_DENIED (5)。常见原因：\n");
            printf("       1) 当前工具为 Medium IL，而目标进程以 High IL（管理员）运行；\n");
            printf("       2) 未勾选“以管理员身份运行”以获取 SeDebugPrivilege；\n");
            printf("       3) 目标进程启用了内核级保护（如 PPL / Protected Process）。\n");
        }
        return 1;
    }

    printf("[+] 成功获取本地目标进程 (PID=%lu) 的只读查询句柄: 0x%p\n", target_pid, hProcess);
    CloseHandle(hProcess);
    return 0;
}
#else
#include <stdio.h>
int main(void) {
    printf("本示例演示 Windows Win32 OpenProcess API，请在 Windows 实验虚拟机中编译运行。\n");
    return 0;
}
#endif
```

如果在一台 Windows 实验机上，用普通权限命令行打开一个以管理员身份启动的本地靶标进程 PID，上述程序就会精准复现你在使用工具时最常碰到的错误码 `5`（`ERROR_ACCESS_DENIED`）；而切换为管理员终端重新运行后，句柄获取即刻成功。

> [!TIP]
> **逆向视角衔接：不仅仅是 Cheat Engine，x64dbg / WinDbg / Frida 排错同理**
> 当你在 Windows 逆向中遇到任何调试器提示“无法附加进程（Cannot attach to process）”或“内存区域全显示 `??`”时，第一时间按三步排查：① 对比调试器与目标进程的 **Integrity Level**（可用 Sysinternals Process Explorer 查看）；② 检查当前进程令牌是否已启用 **`SeDebugPrivilege`**（终端执行 `whoami /priv`）；③ 确认目标是否属于系统保护进程（**PPL, Protected Process Light**）。而在 Linux 上，等价的保护机制是 `kernel.yama.ptrace_scope` 与 `CAP_SYS_PTRACE`。

---

## 四、GH101 推荐界面与全局热键配置：背后的效率与底层机制

完成管理员权限设置后，打开 Cheat Engine，进入顶部菜单 **`Edit` -> `Settings`**。GH101 重点推荐了两项极大提升逆向分析效率的初始化配置：

### 1. 任务栏多窗口显示（防止子窗口沉底“失踪”）
- **路径**：`Edit` -> `Settings` -> `General Settings` -> 勾选 **`Show all windows in the taskbar`**。
- **为什么重要**：随着你进入 GH103–GH105 以及后续的反汇编分析阶段，屏幕里往往同时打开 4 到 5 个 Cheat Engine 子窗口——主扫描界面、内存查看与反汇编器（Memory Viewer）、结构体剖析器（Dissect Data/Structures）、指针扫描器（Pointer Scanner）以及 Lua 引擎。如果不勾选此项，一旦点回目标靶标窗口，这些子窗口往往会被压到底层且无法通过 `Alt+Tab` 或任务栏缩略图直接切换回来；勾选后，悬停在任务栏图标上就能一览所有子窗口并秒切。

### 2. 全局扫描与控制热键（不切窗完成动态捕获）
- **路径**：`Edit` -> `Settings` -> `Hotkeys`。
- **GH101 核心避坑提示**：千万不要把热键设成目标程序本身常用的键位（例如 `W/A/S/D`、`Space`、`Shift`、`E`、`F`、`Esc`），推荐使用**右侧小键盘（Numpad）**或**组合修饰键（`Ctrl + Alt + ...`）**。

下表汇总了 GH101 推荐配置的核心热键、建议键位方案及其底层系统原理：

| Hotkey 功能名称 | 建议无冲突键位示例 | 实战分析痛点与用途 | 底层 Windows 实现机制 |
| :--- | :--- | :--- | :--- |
| **`Pause the selected process`** | `Numpad 0` 或 `Ctrl+Alt+P` | 冻结倒计时、空中跳跃坐标、高频衰减条，让内存值静止以便精准扫描 | 调用未文档化原生 API `NtSuspendProcess`（或枚举并 `SuspendThread`）挂起目标所有线程 |
| **`Speedhack speed +`** | `Numpad +` 或 `Ctrl+Alt+Up` | 本地单机测试时加速跳过冗长过场动画，或快速累积随时间增长的数值 | 向目标进程注入辅助 DLL，Inline Hook 时间源 API 放大返回的时间差 $\Delta t$ |
| **`Speedhack speed -`** | `Numpad -` 或 `Ctrl+Alt+Down` | 慢动作（如 `0.25x` / `0.5x`）运行物理循环，轻松捕捉瞬态动画或弹道坐标 | 同上，将时间缩放倍率系数设为 `< 1.0`，减缓主循环推进节奏 |
| **`Next Scan - Increased Value`** | `Numpad 8` 或 `Ctrl+Alt+I` | 无需 `Alt+Tab` 切屏（某些程序切屏会自动暂停或丢失焦点），数值增大后立刻触发下一轮筛选 | 通过全局快捷键/键盘钩子在后台直接触发内存扫描器的增量比对任务 |
| **`Next Scan - Decreased Value`** | `Numpad 2` 或 `Ctrl+Alt+D` | 受伤、耗蓝或消耗资源后不切窗直接执行减量筛选，几秒内快速收敛地址 | 同上，对比上一次快照仅保留新值小于旧值的候选地址 |

*(注：在后续 GH104 模糊数值扫描中，通常还会顺手为 `Next Scan - Unchanged Value` 和 `Next Scan - Changed Value` 绑定相邻热键，如 `Numpad 5` 与 `Numpad 6`，形成完整的“不切屏四向扫描”工作流。)*

### 3. 深入原理：Speedhack 如何缩放本地时间？服务端又如何检测它？

很多初学者觉得 `Speedhack` 很神奇：“Cheat Engine 又没改游戏引擎源码，怎么就能让几乎所有单机程序整体加速或慢放？”

核心原因在于绝大多数游戏主循环（Game Loop）都遵循 **基于帧间隔 $\Delta t$ 的时间积分模型**：

```text
每一帧执行：
  now = QueryPerformanceCounter()   // 或 GetTickCount64() / timeGetTime()
  dt  = (now - prev_time) / freq
  player.x += player.velocity * dt
  cooldown -= dt
```

当启用 Speedhack（例如设置倍率为 `2.5x` 或 `0.5x`）时，分析工具会拦截上述 Windows 时间读取 API，让它们返回的“经过时间”按倍率缩放：真实世界过了 `0.1` 秒，游戏进程以为过了 `0.25` 秒，于是所有动画、位移、冷却都会平滑加速到 `2.5` 倍！

那么从**蓝队与游戏服务端防御**视角看，如何防止联机客户端通过篡改本地时钟获得非法加速？答案非常优雅：**服务端绝对不信任客户端的时间流速，而是使用服务器自己的单调墙钟（Monotonic Wall-Clock）审计客户端的位移与动作频率**。

下面用 `speedhack_audit_sim.py` 在本地完整复现这一攻防对称机理：

```python
"""教学模拟：Speedhack 时间源倍率缩放原理与服务端墙钟审计（Wall-Clock Audit）"""


class SimulatedClock:
    """模拟进程调用 QueryPerformanceCounter / GetTickCount64 读取时间增量"""

    def __init__(self, speed_multiplier: float = 1.0) -> None:
        self.real_time = 0.0
        self.perceived_time = 0.0
        self.speed_multiplier = speed_multiplier

    def advance_real_seconds(self, real_dt: float) -> float:
        """真实物理时间推进 real_dt，被 Hook 缩放后的时间源返回 real_dt * multiplier"""
        self.real_time += real_dt
        scaled_dt = real_dt * self.speed_multiplier
        self.perceived_time += scaled_dt
        return scaled_dt


def run_simulation(speed_multiplier: float, duration_sec: float = 5.0) -> None:
    clock = SimulatedClock(speed_multiplier=speed_multiplier)
    player_x = 0.0
    base_speed = 10.0            # 角色合法基础移速：10.0 单位/秒
    server_max_tolerance = 1.15  # 服务端容忍的网络抖动与微小晶振漂移上限（+15%）

    # 以每秒 10 帧（real_dt = 0.1s）模拟推进 5 秒真实物理时间
    steps = int(duration_sec / 0.1)
    for _ in range(steps):
        client_dt = clock.advance_real_seconds(0.1)
        player_x += base_speed * client_dt

    # 服务端仅依据自身单调墙钟（real_time）计算 5 秒内的物理位移上限
    max_legal_distance = base_speed * clock.real_time * server_max_tolerance
    ratio = clock.perceived_time / clock.real_time
    flagged = player_x > max_legal_distance

    print(
        f"[倍率 {speed_multiplier:.2f}x] 真实耗时={clock.real_time:.1f}s | "
        f"客户端感知耗时={clock.perceived_time:.1f}s (比值 {ratio:.2f}x) | "
        f"位移={player_x:.1f} / 合法上限={max_legal_distance:.1f} | "
        f"服务端审计={'⚠️ 触发时间膨胀告警' if flagged else '✅ 正常'}"
    )


if __name__ == "__main__":
    run_simulation(1.00)  # 正常速度
    run_simulation(0.50)  # Speedhack speed -（慢动作分析模式）
    run_simulation(2.50)  # Speedhack speed +（加速模式）
```

本地运行 `python3 speedhack_audit_sim.py` 的真实输出：

```text
[倍率 1.00x] 真实耗时=5.0s | 客户端感知耗时=5.0s (比值 1.00x) | 位移=50.0 / 合法上限=57.5 | 服务端审计=✅ 正常
[倍率 0.50x] 真实耗时=5.0s | 客户端感知耗时=2.5s (比值 0.50x) | 位移=25.0 / 合法上限=57.5 | 服务端审计=✅ 正常
[倍率 2.50x] 真实耗时=5.0s | 客户端感知耗时=12.5s (比值 2.50x) | 位移=125.0 / 合法上限=57.5 | 服务端审计=⚠️ 触发时间膨胀告警
```

由此可见，Speedhack 在**离线单机自研靶标分析**中是极佳的“时间显微镜”（慢放观察单帧物理状态、快进跳过重复前置流程），而在设计良好的服务端墙钟校验架构面前，任何超出合理物理上限的时间膨胀都会被瞬间捕获并回滚位置。

> [!TIP]
> **逆向视角衔接：进程挂起与时间控制在通用逆向中的妙用**
> 即使你将来研究的是恶意软件脱壳或桌面软件协议分析，“挂起目标进程”与“控制时间 API”同样是高频技巧：恶意软件常使用 `Sleep(600000)` 或 `GetTickCount64` 差值检测沙箱超时，沙箱分析平台（如 Cuckoo / CAPE / ANY.RUN）正是通过加速时间 API 跳过休眠等待，其底层 Hook 思路与 Speedhack 如出一辙！

---

## 五、本地安全实验自检清单

在正式进入下一课（GH102 首次内存扫描实战）之前，请对照以下清单确认你的实验环境已准备就绪且符合安全合规规范：

1. **环境隔离到位**：已在独立 Windows 实验虚拟机中完成部署，并拍摄了“工具已就绪”的干净快照；
2. **无广告捆绑残留**：安装过程已拒绝全部第三方推广项，任务管理器与自启动项中无不明软件；
3. **权限与界面就绪**：已勾选 `Run this program as an administrator` 与 `Show all windows in the taskbar`，避免后续遇到 `ERROR_ACCESS_DENIED` 或子窗口丢失；
4. **热键已映射且无冲突**：已配置暂停、加速/减速与增减扫描热键，避开常规字母控制键；
5. **实验靶标合法合规**：下一课仅针对 Cheat Engine 自带教学程序（`Help -> Cheat Engine Tutorial`）或上一课自编译的本地无害单机程序开展实验。

---

## 课后动手小练习

### 练习 1：软件供应链风险研判与处置
假设某同学想下载 Cheat Engine，在网上找到了两个下载文件：
- **文件 A**：从 `cheatengine.org` 官方链接下载，SHA-256 与官方发布说明一致，但在 Windows Defender 中触发了 `PUA:Win32/CheatEngine` 提示；
- **文件 B**：从搜索引擎顶部赞助广告链接下载的 `CheatEngine_Chinese_FastDownloader.exe`，文件大小仅 1.2 MB（明显小于常规安装器），无有效数字签名，运行时试图从未知域名静默拉取附加程序。

请分析这两个文件各自的风险性质，并写出最安全的验证与安装方案。

<details><summary>点击查看参考答案与解析</summary>

1. **风险定性对比**：
   - **文件 A** 属于**已知官方来源触发的 PUA / 双重用途工具告警**。原因在于官方免费安装器自带推广封装且工具本身具备内存读写能力。只要确认哈希一致、在虚拟机安装时对所有第三方推广项点击 **Decline**（或直接从官方 GitHub 仓库自行编译），就是可控且安全的学习工具。
   - **文件 B** 是极高危的 **Malvertising / 假冒下载器木马**。特征非常典型：搜索引擎广告位引流、体积异常偏小（外层只是 Downloader 载荷）、缺失有效数字签名并试图静默联网下载未知程序，**必须立即删除，绝对不可运行**。
2. **推荐安全部署流程**：
   - 在独立虚拟机中拍摄干净快照；
   - 通过 `Get-FileHash` 与 `Get-AuthenticodeSignature` 核验文件 A（或使用 GitHub 官方源码自编译）；
   - 安装全程仔细核对每一步，拒绝全部推广组件；
   - 仅将专用工具目录加入实验虚拟机的 Defender 目录白名单，切勿全局关闭安全防护。

</details>

### 练习 2：Windows `ERROR_ACCESS_DENIED` 排错推理
小李在 Windows 11 实验机上编写了一个测试靶标并右键选择“以管理员身份运行”，随后普通双击打开了 Cheat Engine 准备扫描靶标内存，却发现虽然能在进程列表里看到该靶标，但附加后无法读取内存数据。请结合 Windows 安全机制解释故障原因，并指出对应的 GH101 解决步骤。

<details><summary>点击查看参考答案与解析</summary>

1. **底层故障原因**：
   - 虽然小李的 Windows 账户属于 Administrators 组，但由于 **UAC（用户账户控制）** 默认使用拆分令牌（Split Token），普通双击启动的 Cheat Engine 运行在 **Medium Integrity Level（中等完整性级别）**，且未启用 **`SeDebugPrivilege`**；
   - 而目标靶标是以管理员身份启动的，运行在 **High Integrity Level（高完整性级别）**；
   - 根据 Windows 强制完整性控制（MIC）规则，低/中完整性进程调用 `OpenProcess(PROCESS_VM_READ | ...)` 打开高完整性进程句柄时，会被内核拒绝并返回 **`ERROR_ACCESS_DENIED (错误码 5)`**。
2. **解决办法（GH101 第 1 项推荐设置）**：
   - 关闭当前 Cheat Engine，右键快捷方式进入 **属性（Properties）-> 兼容性（Compatibility）**，勾选 **“以管理员身份运行此程序”** 并保存；重新启动通过 UAC 确认后，Cheat Engine 获得 High IL 令牌并可启用调试特权，即可正常访问该本地测试靶标进程。

</details>

### 练习 3：热键设计与 Speedhack 蓝队检测思考
1. 为什么 GH101 特别提醒不要把扫描热键设置为普通程序常用键？请给出你为本机设计的一套无冲突 5 键热键映射表。
2. 思考一下：在本课的 `speedhack_audit_sim.py` 中，为什么倍率 `0.50x`（减速）没有触发“最大位移上限告警”？如果在一款竞速或动作联机游戏中，攻击者故意把本地时间放慢到 `0.50x` 来获得“慢动作反应优势（Bullet Time）”，服务端可以增加什么审计指标来检测这种**反向时间缩放**？

<details><summary>点击查看参考答案与解析</summary>

1. **避开热键冲突的原因与设计**：
   - 若将 `Pause` 或 `Next Scan` 绑定到 `Space`、`Shift`、`E` 等常见交互键，在正常操作测试程序时就会误触发内存扫描或进程冻结，轻则破坏候选地址列表，重则导致目标程序卡死无响应。
   - **推荐映射方案（以小键盘或组合键为例）**：
     - `Pause the selected process`：`Ctrl + Alt + P`（或 `Numpad 0`）
     - `Speedhack speed +`：`Ctrl + Alt + Up`（或 `Numpad +`）
     - `Speedhack speed -`：`Ctrl + Alt + Down`（或 `Numpad -`）
     - `Next Scan - Increased Value`：`Ctrl + Alt + I`（或 `Numpad 8`）
     - `Next Scan - Decreased Value`：`Ctrl + Alt + D`（或 `Numpad 2`）
2. **检测“反向减速（0.50x）”的服务端审计指标**：
   - 单纯检查“位移是否超过上限（Upper Bound）”只能捕获加速（`> 1.0x`），无法发现减速（`< 1.0x`）；
   - 蓝队服务端可以通过**双向心跳时钟漂移审计（Bidirectional Clock-Drift / Tick-Rate Audit）**同时检测加速与减速：客户端在固定逻辑帧（如每 60 个客户端 Tick）发送带单调序号的心跳包，服务端比对自身墙钟经过时间 `server_dt` 与预期逻辑耗时 `expected_dt`。若 `client_ticks / server_dt` 持续偏离合理区间（例如低于 `0.85x` 或高于 `1.15x`），即可识别异常的慢动作时间操纵并触发服务端同步强制矫正。

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[游戏内存逆向入门导论：GH100 与 GH200 体系全景与安全实验框架](./01-game-hacking-100-tutorial-series-introduction.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[Cheat Engine 101：首个进程内存扫描与数值锁定实战](./03-cheat-engine-101-hack-your-first-game-in-minutes.md)

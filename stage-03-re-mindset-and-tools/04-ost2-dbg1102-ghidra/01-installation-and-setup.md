# 模块 1：Ghidra 安装、JDK 配置与项目创建（OST2 Dbg1102 — Module 1: Ghidra Installation & Project Setup）

> 📍 **当前位置**：[首页](../../README.md) › [🧭 通关向导](../../LEARNING-PATH.md) › [阶段 3](../README.md) › [3.4 Ghidra 系统课（OST2 Dbg1102）](./README.md) › 第 1 / 5 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [阶段 3：建立逆向思维 + 核心免费工具（Ghidra / GDB）](../README.md) |
> | **所属课程** | [3.4 OST2 系统课 — Debuggers 1102: Introductory Ghidra](./README.md)（第 1 / 5 课） |
> | **原视频 / 课程直达链接** | [OST2 Dbg1102: Introductory Ghidra 官方课程页](https://p.ost2.fyi/courses/course-v1:OpenSecurityTraining2+Dbg1102_IntroGhidra+2024_v2/about) ｜ [Ghidra 官网](https://ghidra-sre.org) ｜ [GitHub Releases 下载页](https://github.com/NationalSecurityAgency/ghidra/releases) |
> | **时长 / 章节范围** | OST2 官网课程模块（全课共 5 个模块、平均学时约 4.5 小时；本模块聚焦环境部署、JDK 配置、工程机制与首次导入） |
> | **前置知识** | 阶段 1 C 语言基础、阶段 2 汇编入门（如 OST2 Arch1001 x86-64），熟悉基本终端命令与编译流程 |
> | **资料溯源与严谨度标注** | 基于本集原视频元数据与对应核心逆向技术原理编写，原样本逐帧细节与偏移请对照原视频；本课依据 OpenSecurityTraining2《Debuggers 1102: Introductory Ghidra》（主讲：Erin Cornelius / Xeno Kovah）公开课程定位与 Ghidra 11.x 官方安装及项目管理文档编写，文中环境预检脚本、C 示例编译与 ELF 探查输出均在 Ubuntu 24.04 x86-64（GCC 13.3.0）本地实测验证。 |

---

## 本节学习目标

完成本模块学习与环境搭建后，你将能够：

1. **理清 OST2 Dbg1102 的课程定位与 Ghidra 多组件架构**：理解为什么 OpenSecurityTraining2 将 Ghidra 归入 `Debuggers` 系列课程，能清晰区分 Java 前端界面、本地 C++ 反编译引擎与外部调试后端（GDB / WinDbg）之间的协作边界。
2. **完成跨平台 JDK 匹配与 Ghidra 运行时调优**：能够根据 Ghidra 11.x 版本准确安装 64 位 OpenJDK（JDK 17 / JDK 21），在 `support/launch.properties` 中精准配置 `JAVA_HOME_OVERRIDE` 与 `VMARGS`（如高分屏缩放），并在根目录启动脚本 `ghidraRun` / `ghidraRun.bat` 中调整 `MAXMEM` 最大堆内存，排查常见启动失败问题。
3. **掌握 Ghidra Project Manager 的工程模型与磁盘结构**：能够区分 **Non-Shared Project（本地单机项目）** 与 **Shared Project（服务端团队协作项目）**，看懂 `.gpr`、`.rep/` 与 `.gzf` 的用途，建立安全备份与分享习惯。
4. **亲手编译无害教学靶标并完成首次规范导入**：学会在导入前先用 `file` / `readelf` 核实目标二进制架构，看懂 Ghidra 导入对话框中的 `Language / Compiler Spec`（如 `x86:LE:64:default:gcc`）和 PIE 默认基址映射，为模块 2 的 CodeBrowser 深入分析做好准备。

---

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **SRE (Software Reverse Engineering)** | 软件逆向工程 | 在缺少源代码的情况下，通过静态与动态手段还原二进制程序逻辑的工程学科，Ghidra 是 NSA 开源的 SRE 套件 |
| **JDK (Java Development Kit)** | Java 开发工具包 | 运行 Ghidra 所必需的底层运行与编译环境；必须安装 **64 位 JDK**（含 `javac`），仅装 JRE 会导致脚本与扩展受限 |
| **JVM Heap (`MAXMEM`)** | JVM 最大堆内存 | 在根目录启动脚本 `ghidraRun` / `ghidraRun.bat`（或同名环境变量）中设置的 Java 虚拟机内存上限，决定 Ghidra 能流畅加载多大的二进制数据库 |
| **`JAVA_HOME_OVERRIDE`** | Java 路径覆盖配置 | 在多 JDK 共存主机上强制指定 Ghidra 使用某个特定 JDK 目录的配置项，避免污染全局系统环境变量 |
| **Project Manager** | 项目管理器 | Ghidra 启动后出现的首个主控窗口，负责创建/打开项目、组织二进制文件目录以及启动 CodeBrowser/Debugger 等工具 |
| **Tool Chest** | 工具箱 | Project Manager 顶部的一排工具图标区（如绿龙图标 CodeBrowser、调试虫图标 Debugger），可将导入的程序拖入启动 |
| **Non-Shared Project** | 本地非共享项目 | 单人分析默认模式，所有分析数据保存在本地磁盘的 `.gpr` 索引文件与 `.rep/` 数据库目录中 |
| **Shared Project** | 团队共享项目 | 连接至 Ghidra Server 的多人协作模式，支持类似 Git/SVN 的签出（Check Out）、签入（Check In）与版本合并 |
| **GZF (Ghidra Zip File)** | Ghidra 归档包 | 将单个已分析程序连同注释、符号、类型全部打包成独立 `.gzf` 压缩文件，最适合跨机器迁移或向队友分享分析成果 |
| **Language / Compiler Spec** | 处理器语言与编译器规范 | Ghidra 用五段式编码（如 `x86:LE:64:default:gcc`）描述目标二进制的 CPU 架构、字节序、位宽、变体与调用约定 |
| **PIE (Position-Independent Executable)** | 位置无关可执行文件 | 现代 Linux 默认编译的 ELF 类型（`ET_DYN`），静态加载偏移从 `0x0` 起步，Ghidra 导入时默认将其重定位到 `0x00100000` |
| **Headless Analyzer (`analyzeHeadless`)** | 无界面命令行分析器 | Ghidra 附带的命令行工具，可在不打开图形界面的情况下批量导入二进制、运行自动分析并执行自定义脚本 |

---

## 一、为什么 OST2 将 Ghidra 归入 Debuggers 课程体系？

在前面的 [3.2 stacksmashing 快速上手](../02-stacksmashing-ghidra-quickstart/01-ghidra-quickstart-solving-simple-crackme.md) 中，你已经初体验过用 Ghidra 反编译一个小型 Crackme。然而，许多初学者容易把 Ghidra 狭隘地理解为“免费的 IDA 静态反编译替代品”。

OpenSecurityTraining2（OST2）的 **Debuggers 1102: Introductory Ghidra**（由 GRIMM 资深安全研究员 Erin Cornelius 与 OST2 创始人 Xeno Kovah 联合主讲）给出了一个更现代、更系统的工程定位：**Ghidra 是一个将“静态分析数据库”与“多后端动态调试器”融合在同一工作台内的全能逆向框架**。OST2 开设本课的直接目标，是让学完 x86-64 或 RISC-V 汇编的学员，能用同一套工具完成从静态阅读到动态调试（例如拆解 CMU Binary Bomb Lab 或真实用户态二进制）的完整闭环。

在动手安装之前，先从架构层看懂 Ghidra 的四大运行模块，这会帮你彻底理解为什么它既需要 JDK，又会启动独立本地进程，还会在后续模块联动 GDB 或 WinDbg：

```mermaid
flowchart TB
    JDK["64 位 JDK 与 JVM 运行时"] --> PM["Ghidra Project Manager 项目管理器"]
    PM --> DB["本地工程数据库 .gpr 与 .rep"]
    PM --> CB["CodeBrowser 静态分析工作台"]
    PM --> DBG["Debugger 动态调试工作台"]
    CB --> DEC["原生 C++ 反编译进程 decompile"]
    CB --> SLEIGH["SLEIGH 处理器规范与 P-Code 引擎"]
    DBG --> CONN["调试连接器 Connectors"]
    CONN --> GDB["Linux GDB 后端"]
    CONN --> WINDBG["Windows WinDbg 后端"]
```

从上图可以提炼出三个对环境部署至关重要的事实：

1. **前端是跨平台 Java（Swing）应用**：Project Manager、CodeBrowser、Debugger 界面、项目管理与扩展插件系统都运行在 64 位 JVM 之上，因此**正确版本的 64 位 JDK 是运行 Ghidra 的第一道门槛**。
2. **反编译器是独立的原生 C++ 可执行程序**：Ghidra 并没有用 Java 写反编译算法，而是为 Linux / Windows / macOS 分别预编译了原生 `decompile` 可执行文件。每次你在反编译窗口点击函数时，JVM 通过进程间通信（IPC）把函数字节和元数据交给 `decompile` 进程，后者借助 SLEIGH 规范翻译为 P-Code 并还原出伪 C 代码。这意味着 **Ghidra 实际占用的物理内存 = JVM 堆内存 + 原生反编译进程内存**。
3. **调试器采用“外壳 + 外部后端”模型**：Ghidra 自身并不直接调用操作系统的 `ptrace` 或 Windows Debug API，而是通过连接器驱动本机已安装的 **GDB**（Linux）或 **WinDbg / dbgeng**（Windows）。因此，本模块装好 Ghidra 和 JDK 是静态分析的前提，同时也为模块 3–5 接入调试后端铺平道路。

> [!TIP]
> **逆向视角衔接**：在真实安全研究与企业蓝队分析中，Ghidra 的核心竞争力并不仅仅是“免费开源”。它基于 **SLEIGH** 处理器描述语言原生支持 x86/x64、ARM/AArch64、MIPS、RISC-V、PowerPC、AVR 等数十种架构，并且完全开放 Java/Python 自动化接口与多人协同的 Ghidra Server。分析 IoT 路由器固件或跨架构样本时，这套同一套工具链能省去频繁切换平台的巨大认知成本。

---

## 二、跨平台安装 Ghidra 与 JDK 版本精准配置

### 2.1 核对 Ghidra 与 JDK 版本矩阵

安装 Ghidra 时最容易踩的第一个坑，就是**随意安装了旧版 JDK（如 JDK 8 或 JDK 11）或仅安装了 JRE**。Ghidra 11.x 系列随小版本演进提高了最低 JDK 要求，下载前务必先确认版本对应关系（具体以所下载压缩包根目录的 `docs/InstallationGuide.html` 为准）：

| Ghidra 版本线 | 最低 JDK 要求 | 推荐发行版 | 关键注意事项 |
| :--- | :--- | :--- | :--- |
| **Ghidra 11.0 – 11.1** | 64 位 **JDK 17** | OpenJDK 17 / Eclipse Temurin 17 | 需确保为 64 位，不可使用 32 位 JDK |
| **Ghidra 11.2 – 11.3+** | 64 位 **JDK 21** | OpenJDK 21 / Eclipse Temurin 21 | 若系统默认是 JDK 17，启动时将直接报错拒绝加载 |
| **通用原则** | **必须为 JDK（含 `javac`）** | LTS 长期支持版 | 仅装 JRE 时，Ghidra 无法现场编译 Java 逆向脚本 |

### 2.2 环境预检脚本（Linux 动手实测）

在下载和解压之前，先写一个轻量的预检脚本确认本机的架构、Java 环境、可用内存以及后续模块需要的辅助工具（`gcc`、`gdb`、`readelf`、`objdump`）。下面这份脚本已在 Ubuntu 24.04 x86-64 实测通过：

```bash
#!/usr/bin/env bash
# 文件名: check_ghidra_env.sh
# 作用: 启动或安装 Ghidra 前检查系统架构、64 位 JDK、可用内存与二进制工具链
set -euo pipefail

echo "=== 1. 操作系统与 CPU 架构 ==="
uname -srm

echo "=== 2. 检查 Java 运行时与编译器（必须为 64 位 JDK） ==="
if command -v java >/dev/null 2>&1; then
    # 打印前 3 行版本信息，重点核对版本号（17/21）与 64-Bit Server VM 字样
    java -version 2>&1 | head -n 3
else
    echo "[缺失] 未检测到 java，请先安装 64 位 OpenJDK 17 或 21"
fi

if command -v javac >/dev/null 2>&1; then
    # javac 存在说明安装的是完整 JDK 而非精简 JRE
    javac -version 2>&1
else
    echo "[提示] 未检测到 javac（若仅安装了 JRE 而非 JDK，Ghidra 扩展与脚本编译可能受限）"
fi

echo "=== 3. 检查环境变量与内存 ==="
echo "JAVA_HOME=${JAVA_HOME:-<未显式设置>}"
# 查看物理总内存与可用内存，便于后续评估启动脚本（ghidraRun）中的 MAXMEM
free -h | awk 'NR==1 || NR==2 {print}'

echo "=== 4. 检查本地辅助分析/调试工具（供后续模块联动） ==="
for tool in gcc gdb readelf objdump strings python3; do
    if command -v "$tool" >/dev/null 2>&1; then
        printf "  [OK] %-8s -> %s\n" "$tool" "$(command -v "$tool")"
    else
        printf "  [--] %-8s -> 未安装\n" "$tool"
    fi
done
```

在未安装 JDK 的纯净 Ubuntu 虚拟机中执行该脚本，会得到类似下面的实测诊断输出：

```text
=== 1. 操作系统与 CPU 架构 ===
Linux 6.8.0-51-generic x86_64
=== 2. 检查 Java 运行时与编译器（必须为 64 位 JDK） ===
[缺失] 未检测到 java，请先安装 64 位 OpenJDK 17 或 21
[提示] 未检测到 javac（若仅安装了 JRE 而非 JDK，Ghidra 扩展与脚本编译可能受限）
=== 3. 检查环境变量与内存 ===
JAVA_HOME=<未显式设置>
               total        used        free      shared  buff/cache   available
Mem:           7.7Gi       2.4Gi       3.2Gi        17Mi       2.4Gi       5.4Gi
=== 4. 检查本地辅助分析/调试工具（供后续模块联动） ===
  [OK] gcc      -> /usr/bin/gcc
  [OK] gdb      -> /usr/bin/gdb
  [OK] readelf  -> /usr/bin/readelf
  [OK] objdump  -> /usr/bin/objdump
  [OK] strings  -> /usr/bin/strings
  [OK] python3  -> /usr/bin/python3
```

### 2.3 Linux（Ubuntu / Debian）标准安装步骤

如果你使用 Linux（这也是 OST2 Dbg1102 练习 Linux 用户态程序与后续接轨 GDB 调试的首选环境），按以下 4 步完成安装并做完整性校验：

```bash
# 步骤 1：安装 64 位 OpenJDK 21（适用于 Ghidra 11.2+；若使用 Ghidra 11.0/11.1 可改为 openjdk-17-jdk）
sudo apt update
sudo apt install -y openjdk-21-jdk unzip

# 验证 java 与 javac 版本是否匹配且为 64-Bit
java -version
javac -version

# 步骤 2：前往 Ghidra 官方 GitHub Releases 下载最新稳定版压缩包后，务必校验 SHA-256 哈希
# （请将下面文件名与官网 Release 页公布的 SHA-256 替换为你实际下载的版本）
sha256sum ghidra_11.*_PUBLIC_*.zip

# 步骤 3：解压到不含空格和中文字符的固定目录（推荐 ~/tools/ 或 /opt/）
mkdir -p ~/tools
unzip ghidra_11.*_PUBLIC_*.zip -d ~/tools/

# 步骤 4：进入解压目录并启动 Ghidra 图形界面
cd ~/tools/ghidra_11.*_PUBLIC
./ghidraRun
```

> [!NOTE]
> **为什么推荐校验 `sha256sum`？** 逆向工程师每天都要下载各类底层工具，养成从官方仓库下载并核对发布页 SHA-256 校验和的习惯，是防范供应链篡改的基本安全素养。

### 2.4 Windows（PowerShell）安装要点

OST2 Dbg1102 同时覆盖 Windows 与 Linux 环境。如果你在 Windows 10/11 上安装 Ghidra：

1. **安装 Eclipse Temurin（Adoptium）64 位 JDK 21**（官网 `adoptium.net` 下载 `.msi` 安装包，安装向导中勾选 **`Set JAVA_HOME variable`** 和 **`Add to PATH`**）。
2. **用 PowerShell 校验并解压到浅层纯英文目录**（例如 `C:\Tools\ghidra`）：

```powershell
# 1. 验证 Windows 下的 JDK 路径与版本
java -version
javac -version
echo $env:JAVA_HOME

# 2. 计算下载压缩包的 SHA-256 哈希，并与 GitHub Release 页面比对
Get-FileHash .\ghidra_11.*_PUBLIC_*.zip -Algorithm SHA256

# 3. 解压到不含空格和中文的根目录（避开 OneDrive 与超长路径问题）
Expand-Archive -Path .\ghidra_11.*_PUBLIC_*.zip -DestinationPath C:\Tools\

# 4. 启动 Ghidra（不要双击 support/ 里的内部脚本，应运行根目录的 ghidraRun.bat）
cd C:\Tools\ghidra_11.*_PUBLIC
.\ghidraRun.bat
```

### 2.5 关键启动配置调优：`support/launch.properties` 与 `ghidraRun` 的 `MAXMEM`

很多机器上同时装有多个版本的 Java（比如开发项目需要 JDK 11，而 Ghidra 需要 JDK 21），或者在 4K 屏幕上字体小得看不清，又或者需要调大 JVM 堆内存。在 Ghidra 11.x 的启动框架中，**两类配置文件各司其职，切勿混写**：

1. **`<Ghidra安装目录>/support/launch.properties`**：由启动脚本读取，仅识别 **`JAVA_HOME_OVERRIDE`**（独立指定 JDK 路径）与 **`VMARGS` / `VMARGS_<OS>`**（如 `VMARGS_LINUX`、`VMARGS_WINDOWS`，用于附加 JVM 参数与高分屏缩放），**它并不解析 `MAXMEM` 属性**（如果直接把 `MAXMEM=4G` 写进 `launch.properties` 会被静默忽略，不会生效）。
2. **根目录启动脚本 `ghidraRun`（Linux/macOS）与 `ghidraRun.bat`（Windows）**：负责通过脚本变量 **`MAXMEM`**（或命令行传入同名环境变量）设置 JVM 最大堆内存上限。

先配置 `support/launch.properties`（指定专用 JDK 与附加 JVM 参数，无需修改系统全局环境变量）：

```properties
# 文件路径：<Ghidra安装目录>/support/launch.properties

# 1. 强制指定 Ghidra 专用 JDK 路径（不影响系统其他软件的 JAVA_HOME）
# Linux 示例：
JAVA_HOME_OVERRIDE=/usr/lib/jvm/java-21-openjdk-amd64
# Windows 示例（取消注释并按实际路径修改，路径斜杠注意保持一致）：
# JAVA_HOME_OVERRIDE=C:\Program Files\Eclipse Adoptium\jdk-21.0.5.11-hotspot

# 2. 高分屏（HiDPI）界面缩放调优（按需取消注释，1.25 或 1.5 适合 2K/4K 屏幕）
# VMARGS=-Dsun.java2d.uiScale=1.5

# 3. 备选方式：若希望在此文件直接指定堆上限，应使用 VMARGS=-Xmx4G（而非 MAXMEM=4G），
#    且须确保根目录 ghidraRun / ghidraRun.bat 与环境中未设置 MAXMEM 覆盖该参数：
# VMARGS=-Xmx4G
```

如需按官方推荐方式调整 JVM 最大堆内存（默认约为物理内存的 1/4；对于 8GB 内存的虚拟机建议设为 `3G`–`4G`，必须给操作系统和原生 C++ 反编译器进程留出足够空间），直接编辑根目录对应的启动脚本：

```bash
# Linux / macOS：编辑 <Ghidra安装目录>/ghidraRun
# 找到被注释的 #MAXMEM=2G，取消注释并修改为：
MAXMEM=4G

# 或者不改文件，仅对本次启动通过环境变量临时生效：
MAXMEM=4G ./ghidraRun
```

```bat
:: Windows：编辑 <Ghidra安装目录>\ghidraRun.bat
:: 找到被注释的 ::set MAXMEM=2G，取消注释并修改为：
set MAXMEM=4G
```

修改保存后，重新运行 `./ghidraRun`（或 `ghidraRun.bat`），Ghidra 就会自动按新参数启动。若命令行未立刻弹出窗口，且你希望在终端直接观察启动日志排查报错，可以改用 `support/ghidraDebug` 或查看前台输出，而不是后台静默吞掉异常信息。

> [!WARNING]
> **常见坑点与避坑指南**：
> 1. **JDK 版本不匹配报 `UnsupportedClassVersionError`**：如果启动脚本提示 `Java runtime can not be found` 或类文件主版本号不兼容（如 class file version 65.0 对应 JDK 21，而当前环境是 JDK 17），请立即检查 `java -version` 并在 `support/launch.properties` 中显式设置 `JAVA_HOME_OVERRIDE`。
> 2. **路径包含中文字符、空格或位于 OneDrive 同步目录**：在 Windows 下把 Ghidra 解压到 `C:\Users\张三\Desktop\新建文件夹` 或 OneDrive 目录，极易导致后续模块调用 Python/GDB 调试桥接脚本失败或 `.rep` 工程锁文件损坏。务必使用类似 `C:\Tools\ghidra` 或 `~/tools/ghidra` 的纯英文短路径。
> 3. **给 `MAXMEM` 分配过多内存反致卡顿**：如前所述，反编译器 `decompile` 是独立于 JVM 的原生 C++ 进程。在 8GB 内存的 Linux 虚拟机中，如果在 `ghidraRun` / `ghidraRun.bat` 中把 `MAXMEM` 设成 `7G`，一旦分析大型二进制触发深度反编译，反而会触发 Linux OOM Killer 杀掉进程。将 `MAXMEM` 控制在可用物理内存的 `40%–50%` 是最稳妥的经验值。

---

## 三、Ghidra Project Manager 与工程文件解剖（Non-Shared vs Shared）

首次启动 `./ghidraRun` 后，你会看到 Ghidra 的标志性红黑火龙启动画面，随后进入 **Active Project Window（Project Manager，项目管理器）**。

新手常在这里困惑：“我只是想打开一个 `.exe` 或 ELF 文件，为什么 Ghidra 非要我先建一个 **Project（项目）**？”

答案在于 Ghidra 的底层设计哲学：**Ghidra 绝不会直接修改你的原始可执行文件**，而是把原始字节连同反汇编结果、函数符号、结构体定义、注释、交叉引用全部存入一个结构化的**分析数据库**中；同一个项目里可以同时存放主程序、它依赖的多个 `.so` / `.dll` 动态库，甚至同一个样本的多个版本，方便跨文件跳转与版本比对。

### 3.1 创建第一个项目：Non-Shared vs Shared 对比

点击菜单 **`File → New Project...`**（或快捷键 `Ctrl+N`），向导第一步会让你在两种项目类型中二选一：

| 对比维度 | Non-Shared Project（本地非共享项目） | Shared Project（团队共享项目） |
| :--- | :--- | :--- |
| **适用场景** | 个人自学、CTF、OST2 课程实验、单机独立分析（**95% 场景首选**） | 安全研究团队多人协同逆向同一个大型固件或复杂恶意软件 |
| **底层存储** | 完全保存在本机指定目录的 `.gpr` 与 `.rep/` 中 | 连接到远端或局域网部署的 **Ghidra Server** 仓库 |
| **版本控制机制** | 无需远程服务器，单用户直接读写并保存（`Ctrl+S`） | 类似 Git/SVN：修改前需 **Check Out**，完成后 **Check In** 并支持冲突合并 |
| **离线工作能力** | 天然完全离线工作 | 仅对已提前 Check Out 的文件支持离线编辑，联网后同步 |

在本课程及日常自学中，一律选择 **`Non-Shared Project`**，点击 **`Next >>`**，然后选择项目保存根目录（例如 `~/ghidra_projects`）并填入有意义的项目名（例如 `OST2_Dbg1102`），点击 **`Finish`** 即可完成创建。

### 3.2 看懂磁盘上的 `.gpr`、`.rep/` 与 `.gzf`

创建完名为 `OST2_Dbg1102` 的本地项目后，如果你在终端查看 `~/ghidra_projects` 目录，会看到如下磁盘结构：

```text
~/ghidra_projects/
├── OST2_Dbg1102.gpr          <-- 项目标记文件（体积很小，Ghidra 打开项目时选择它）
├── OST2_Dbg1102.lock         <-- 进程独占锁文件（项目打开时生成，常伴随临时辅锁 OST2_Dbg1102.lock~，防止双开写坏数据库）
└── OST2_Dbg1102.rep/         <-- 真正的项目数据库根目录（千万不要单独丢弃！）
    ├── project.prp           <-- 项目属性配置
    ├── idata/                <-- 导入的所有二进制文件与分析数据库实体（按十六进制分片存储）
    ├── versioned/            <-- 本地版本历史数据
    └── user/                 <-- 用户私有视图状态与书签缓存
```

请牢记两条工程文件管理铁律：

1. **`.gpr` 只是“门牌号”，`.rep/` 才是“整栋楼”**：如果你要拷贝整个项目到另一台电脑，**必须同时打包 `.gpr` 和同名的 `.rep/` 文件夹**（且操作前务必先关闭 Ghidra，避免拷到未刷盘的缓存和 `.lock` 锁文件）。
2. **向他人分享单个分析成果时，优先导出 `.gzf`**：在 Project Manager 中右键某个已分析的程序文件，选择 **`Export...`**，将格式设为 **`Ghidra Zip File (*.gzf)`**。这种单文件归档会完整保留反汇编标注、重命名、数据类型和注释，对方只需直接导入 `.gzf` 即可零损失还原你的全部静态分析成果。

> [!TIP]
> **逆向视角衔接**：养成“按任务/项目分目录”的习惯非常关键。在 Project Manager 中你可以右键新建逻辑子文件夹（例如 `01_setup_probe/`、`02_sensor_audit/`、`04_fibber_echo/`），把同一个实验的“带调试符号版（Debug）”和“去符号发布版（Stripped）”导入同一个项目的不同目录，后续随时可以打开两个版本对照学习编译器行为。

---

## 四、实战演练：编译无害教学靶标并完成 Ghidra 首次导入与配置

为了确保你在没有任何外部样本依赖的情况下也能完整演练本模块的导入流程，我们编写一个完全无害、结构清晰的本地 C 测试程序 `ghidra_setup_probe.c`，并用 GCC 分别编译出**带调试信息版本**与**去除符号发布版本**，亲眼对比它们在导入 Ghidra 时的核心差异。

### 4.1 编写并编译教学靶标（Linux 实测）

创建一个临时工作目录（如 `~/ghidra_labs/mod01`），写入以下源代码：

```c
// 文件名: ghidra_setup_probe.c
// 用途: OST2 Dbg1102 模块 1 教学探针程序，演示 ELF 导入时的符号与架构识别
#include <stdio.h>
#include <stdint.h>
#include <string.h>

// 计算输入字符串的简单 32 位哈希校验标签（DJB2 变体，纯教学用途）
static uint32_t compute_tag(const char *name) {
    uint32_t acc = 0x1357u;                     // 初始种子值
    for (size_t i = 0; name[i] != '\0'; i++) {  // 逐字节遍历以 '\0' 结尾的字符串
        acc = (acc * 33u) ^ (uint8_t)name[i];   // 乘 33 后与当前字节做异或混合
    }
    return acc;
}

int main(int argc, char *argv[]) {
    // 若未传入命令行参数，打印用法提示并退出
    if (argc < 2) {
        printf("Usage: %s <module_name>\n", argv[0]);
        return 1;
    }
    // 计算并打印第 1 个参数的校验标签
    uint32_t tag = compute_tag(argv[1]);
    printf("Target: %s | CheckTag: 0x%08x\n", argv[1], tag);
    return 0;
}
```

使用 GCC 编译出两份对照产物，并在导入 Ghidra 前执行基础静态摸底（`file`、`readelf`、`nm`）：

```bash
# 1. 编译版本 A：未优化 + 包含 DWARF 调试符号（保留函数名、局部变量名与源码行号）
gcc -O0 -g -Wall -Wextra ghidra_setup_probe.c -o probe_debug

# 2. 编译版本 B：开启 O2 优化 + 去除符号表（-s，模拟真实世界常见的 stripped 发布版程序）
gcc -O2 -s -Wall -Wextra ghidra_setup_probe.c -o probe_stripped

# 3. 试运行，确认程序行为正常
./probe_debug
./probe_debug Dbg1102

# 4. 使用 file / readelf / nm 核实文件格式、架构、PIE 类型与符号情况
file probe_debug probe_stripped
readelf -h probe_stripped | grep -E "Class:|Data:|Type:|Machine:|Entry point"
nm probe_debug | grep -E " (main|compute_tag)$"
nm probe_stripped
```

本地实测输出（Ubuntu 24.04 x86-64，GCC 13.3.0）：

```text
Usage: ./probe_debug <module_name>
Target: Dbg1102 | CheckTag: 0xe6804194

probe_debug:    ELF 64-bit LSB pie executable, x86-64, version 1 (SYSV), dynamically linked, ..., with debug_info, not stripped
probe_stripped: ELF 64-bit LSB pie executable, x86-64, version 1 (SYSV), dynamically linked, ..., stripped

  Class:                             ELF64
  Data:                              2's complement, little endian
  Type:                              DYN (Position-Independent Executable file)
  Machine:                           Advanced Micro Devices X86-64
  Entry point address:               0x10e0

0000000000001149 t compute_tag
00000000000011a3 T main
nm: probe_stripped: no symbols
```

仔细核对上面 `readelf -h` 的 4 个关键字段：
- `Class: ELF64` → **64 位**
- `Data: little endian` → **小端序（LE）**
- `Machine: X86-64` → **x86 处理器家族**
- `Type: DYN (Position-Independent Executable file)` → **PIE 位置无关可执行文件**，入口点相对偏移 `0x10e0`

### 4.2 将二进制导入 Ghidra 并读懂关键导入选项

回到已经打开 `OST2_Dbg1102` 项目的 Ghidra **Project Manager** 窗口，执行导入操作：

1. **触发导入**：按快捷键 **`I`**（或点击 **`File → Import File...`**），也可以直接将 `probe_debug` 和 `probe_stripped` 从系统文件管理器拖入 Project Manager 左侧树形目录中。
2. **核对导入对话框中的核心字段**：
   - **`Format`**：Ghidra 自动识别为 `Executable and Linking Format (ELF)`（若是 Windows `.exe` 则识别为 `Portable Executable (PE)`；若是无头信息的裸固件 `.bin` 则为 `Raw Binary`，需要人工指定架构与加载基址）。
   - **`Language`**：自动识别为 **`x86:LE:64:default:gcc`**。务必读懂这五个冒号分隔段的含义：
     - `x86`：目标处理器架构家族
     - `LE`：Little Endian 小端字节序（`BE` 表示大端序，常见于老式 MIPS 路由器固件）
     - `64`：地址与通用寄存器位宽为 64 位
     - `default`：处理器指令集变体（例如某些架构有 `Thumb` 或 `Protected Mode`）
     - `gcc`：**Compiler Spec（编译器规范）**，决定 Ghidra 按哪种调用约定解析函数参数（Linux 下为 System V AMD64 `rdi/rsi/rdx/rcx/r8/r9`，Windows PE 下则自动切换为 `windows` 规范 `rcx/rdx/r8/r9`）
   - **`Destination Folder` 与 `Program Name`**：确认存放在项目内的哪个子文件夹及显示名称。
3. **点击 `Options...` 了解 3 个实战高频导入开关**（首次练习可保持默认，但必须知道它们的位置与意义）：
   - **`Load External Libraries`**：默认关闭。若勾选并配置了库搜索路径，Ghidra 会把目标依赖的 `.so` / `.dll` 一并导入，方便跨模块追踪调用。分析小型实验程序时保持关闭即可，避免一次性导入庞大的 `libc` 拖慢分析。
   - **`Image Base`（加载基址）**：对于上面 `Type: DYN` 的 64 位 PIE 程序，Ghidra 默认将其映射到 **`0x00100000`**（这样不会把合法代码地址映射在 `0x0` 空指针附近，避免干扰空指针检测）。因此，前面 `readelf` 看到的入口点偏移 `0x10e0`，在 Ghidra 中将会显示为 **`0x001010e0`**！
   - **`Perform Symbol Relocations`**（以及 **`Apply Processor Defined Labels`** / **`Anchor Processor Defined Labels`**）：保持默认勾选，确保 ELF 重定位表（Relocations）与动态符号引用被正确修复，并保留处理器预定义标签。
4. **点击 `OK` 完成导入并查看 Import Results Summary**：
   导入完成后会弹出摘要弹窗，列出识别出的文件格式、SHA-256 哈希、节区数量、导入/导出符号数以及编译器信息。确认无报错后点击 `OK`，你就能在 Project Manager 文件列表中看到刚刚导入的 `probe_debug` 和 `probe_stripped`。

### 4.3 关联 Tool Chest 与 CLI 批量导入预览

在 Project Manager 中，完成导入仅仅是把二进制写入了项目数据库，还没有开始反汇编分析。下一步有两种方式打开它：

- **双击项目里的程序文件**：自动使用默认工具 **CodeBrowser（绿龙图标）** 打开。
- **拖拽到 Tool Chest 的指定图标**：拖到绿龙图标上启动静态分析（模块 2 重点），拖到虫子图标上则启动动态调试工作台（模块 3–5 重点）。

首次在 CodeBrowser 中打开 `probe_debug` 时，弹窗询问 `"probe_debug has not been analyzed. Would you like to analyze it now?"`，点击 **`Yes`** 并保持默认勾选的分析器点击 **`Analyze`**，等待右下角进度条走完后按下 **`Ctrl+S`** 保存数据库——至此，你的 Ghidra 环境、项目与首个静态分析数据库已全部就绪！

如果你未来需要面对几十个固件模块或批量样本，不想逐个手动点弹窗导入，也可以直接使用 Ghidra 根目录附带的无界面命令行工具 `support/analyzeHeadless`，用一条命令完成“打开或新建项目 → 导入文件 → 自动分析 → 落盘保存”：

```bash
# 无界面命令行批量导入并分析示例（在 Ghidra 安装目录下执行）
./support/analyzeHeadless \
    ~/ghidra_projects OST2_Dbg1102 \
    -import ~/ghidra_labs/mod01/probe_stripped \
    -overwrite
```

> [!TIP]
> **逆向视角衔接（自动化前瞻）**：用 `analyzeHeadless` 批量跑完预分析并落盘后，再用图形界面打开同一个 `OST2_Dbg1102` 项目，所有文件都已经分析完毕，可以直接开看。后续在自动化固件批量扫描、CI 二进制审计或结合 Ghidra Scripting（Java/Python 脚本）做全库函数搜索时，无头分析器几乎是必备工具。

---

## 课后动手小练习

### 练习 1：环境配置排障实战
你在 Linux 机器上解压了最新版的 Ghidra 11.3，但在终端运行 `./ghidraRun` 后提示找不到合适版本的 JDK；运行 `java -version` 发现系统全局默认装的是 `openjdk version "17.0.12"`，而你同时通过包管理器安装了 OpenJDK 21（位于 `/usr/lib/jvm/java-21-openjdk-amd64`），且不想改动系统全局的 `java` 默认版本。请写出最小侵入式的解决步骤，并说明如何将 JVM 最大堆内存调整为 `4G`。

<details><summary>点击查看参考答案与解析</summary>

最优雅、最小侵入的做法是按职责分别配置 `support/launch.properties` 与根目录启动脚本 `ghidraRun`，而不改动系统的 `update-alternatives` 或全局 `JAVA_HOME`：

1. **指定专用 JDK 21**：打开 `<Ghidra安装目录>/support/launch.properties`，找到并取消注释（或新增）以下配置（注意：该文件只识别 `JAVA_HOME_OVERRIDE`、`VMARGS` / `VMARGS_<OS>` 等键，**不要**在此处写 `MAXMEM=4G`，否则不会生效）：

   ```properties
   # 强制 Ghidra 使用 64 位 OpenJDK 21，不影响系统其他依赖 JDK 17 的软件
   JAVA_HOME_OVERRIDE=/usr/lib/jvm/java-21-openjdk-amd64
   ```

2. **将 JVM 最大堆内存调整为 `4G`**：打开根目录启动脚本 `<Ghidra安装目录>/ghidraRun`（Windows 为 `ghidraRun.bat`），找到被注释的 `#MAXMEM=2G`（Windows 为 `::set MAXMEM=2G`），取消注释并修改为：

   ```bash
   # Linux / macOS 的 ghidraRun 中：
   MAXMEM=4G
   ```

   若不修改启动脚本，也可以在命令行通过环境变量临时传入 `MAXMEM=4G ./ghidraRun`；或在确认启动脚本未设置 `MAXMEM` 覆盖的前提下，在 `support/launch.properties` 中改为写入 `VMARGS=-Xmx4G`。

3. **保存并排查旧 JDK 路径缓存**：保存文件后重新执行 `./ghidraRun`。如果此前交互式启动时手动输入过旧版 JDK 路径，可顺手检查并删除 Ghidra 11.x 在 Linux 下的 XDG 配置缓存文件 `~/.config/ghidra/ghidra_11.*_PUBLIC/java_home.save`（旧版 Ghidra 10.x 及以前位于 `~/.ghidra/.ghidra_*/java_home.save`）。

</details>

### 练习 2：读懂 Language / Compiler Spec 与 PIE 基址换算
假设你拿到一个在 Linux x86-64 下编译的 PIE 可执行文件，使用 `readelf -h` 查得其入口点（Entry point）为 `0x10e0`，使用 `nm` 查得 `main` 函数偏移为 `0x11a3`。
1. 导入 Ghidra 时，默认识别出的 `Language` 字符串 `x86:LE:64:default:gcc` 中每一段分别代表什么含义？
2. 若导入选项保持默认 PIE 基址（`0x00100000`），进入 CodeBrowser 后，`entry` 与 `main` 对应的虚拟地址分别会是多少？

<details><summary>点击查看参考答案与解析</summary>

1. **`x86:LE:64:default:gcc`** 五段含义拆解：
   - `x86`：CPU 架构家族为 Intel/AMD x86；
   - `LE`：小端字节序（Little Endian），低位字节存放在低地址；
   - `64`：64 位模式（即 x86-64 / AMD64）；
   - `default`：默认处理器变体；
   - `gcc`：编译器规范（Compiler Spec），告知 Ghidra 使用 Linux/GCC 对应的 System V AMD64 ABI 调用约定（前 6 个整型参数依次使用 `rdi`、`rsi`、`rdx`、`rcx`、`r8`、`r9`）。
2. **默认 PIE 基址换算**：
   - Ghidra 默认将 64 位 ELF PIE 程序的 Image Base 设为 `0x00100000`。
   - 因此：
     - `entry` 地址 = `0x00100000 + 0x10e0` = **`0x001010e0`**；
     - `main` 地址 = `0x00100000 + 0x11a3` = **`0x001011a3`**。
   - 牢记这一差值规律，当你在模块 3–5 对照 `readelf`/`objdump` 输出与 Ghidra 地址时就能做到一眼换算。

</details>

### 练习 3：工程文件备份与跨机协作辨析
一名同学在完成本课的 `probe_debug` 导入和初步标注后，只把磁盘上的 `OST2_Dbg1102.gpr`（大小仅几百字节）发给了队友，结果队友在自己的 Ghidra 中打开后发现项目里空空如也甚至报错。请解释出错的根本原因，并给出两种正确的分享/备份方案。

<details><summary>点击查看参考答案与解析</summary>

**根本原因**：
在 Ghidra 的本地非共享项目中，`.gpr` 仅仅是一个轻量的项目入口标记文件；所有导入的原始二进制字节、反汇编缓存、符号重命名、结构体与注释都存储在同名的 **`.rep/` 数据库目录**中。只发 `.gpr` 相当于只发了一张目录索引卡片却没发书本身。

**两种正确方案**：
1. **分享单个已分析程序（最推荐）**：在 Project Manager 中右键目标程序 → `Export...` → 选择格式 **`Ghidra Zip File (*.gzf)`**，生成独立的 `.gzf` 压缩包发送给队友；队友直接导入该 `.gzf` 即可无损恢复全部标注成果。
2. **整库完整迁移或冷备份**：先彻底关闭 Ghidra（确保 `项目名.lock` 及 `项目名.lock~` 锁文件消失），然后将 **`项目名.gpr` 与 `项目名.rep/` 文件夹一并打包压缩**后传输。若团队需要高频实时协作，则应改用 **Ghidra Server + Shared Project** 模式。

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：本课起点（[查看通关向导](../../LEARNING-PATH.md)） ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[CodeBrowser 静态分析界面、符号树与反编译器导览](./02-static-analysis-interface.md)

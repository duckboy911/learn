# 逆向分析 WannaCry（上）：定位 Kill-Switch 与 Ghidra 静态解包（Reversing WannaCry Part 1 - Finding the killswitch and unpacking the malware in #Ghidra）

> 📍 **当前位置**：[首页](../../../README.md) › [🧭 通关向导](../../../LEARNING-PATH.md) › [阶段 5](../../README.md) › [方向目录](../README.md) › [5.5.4 Ghidra 完整拆解 WannaCry（3 集）](./README.md) › 第 1 / 3 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [阶段 5：细分方向进阶（6 大方向全深度展开）](../../README.md) |
> | **所属课程** | [5.5.4 stacksmashing — Reversing WannaCry](./README.md)（第 1 / 3 课） |
> | **原视频 / 课程直达** | [YouTube: Reversing WannaCry Part 1 - Finding the killswitch and unpacking the malware in #Ghidra](https://www.youtube.com/watch?v=Sv8yu12y5zM&list=PLniOzp3l9V83Yf52IXJTvW9rjstdqkduP&index=1) |
> | **时长 / 章节范围** | 22:31（Kill-Switch 静态定位、多阶段资源节结构与安全静态解包入门） |
> | **前置知识** | Windows PE 文件基础（节表与 `.rsrc`）、Ghidra 反编译与交叉引用基础、x86 汇编与 Python 3 基础 |
> | **资料溯源与严谨度标注** | 基于本集原视频元数据与对应核心逆向技术原理编写，原样本逐帧细节与偏移请对照原视频；文内无害静态扫描示例在本地 Linux（Python 3.12.3）实测验证，全程遵循蓝队防御与恶意软件逆向分析视角 |

## 本节学习目标

学完本课后，你将能够：

1. 建立面对高危 Windows 样本时的**纯静态分析优先原则**，理解如何在不执行样本的前提下利用 Ghidra 从入口点与导入表快速定位核心逻辑。
2. 阐明 WannaCry 著名的 **Kill-Switch（终止开关）**机制及其反向条件分支，理解恶意软件反沙箱检测与蓝队 **DNS Sinkhole（域名沉洞）**应急遏制之间的攻防关系。
3. 掌握多阶段 PE 样本利用**资源节（`.rsrc`）**嵌套下一阶段载荷的组织方式，并能通过魔数扫描与香农熵评估实施只读静态提取。
4. 从蓝队防御视角归纳第一阶段样本的高层行为归类与核心加固思路。

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **PE (Portable Executable)** | Windows 可移植可执行文件 | Windows 平台 `.exe` / `.dll` 的标准二进制格式，以 `MZ` 头开头并划分 `.text`、`.rdata`、`.rsrc` 等节 |
| **Kill-Switch** | 终止开关 | 样本启动前执行的特定条件检查；一旦满足终止条件，程序立即退出而不执行后续核心流程 |
| **WinINet API** | Windows 互联网应用接口 | 系统库 `wininet.dll` 提供的 HTTP/FTP 客户端接口（如 `InternetOpenA`、`InternetOpenUrlA`） |
| **DNS Sinkhole** | 域名沉洞 | 蓝队将特定恶意或检测域名解析至受控安全服务器，以阻断传播或观测受感染主机来源的防御手段 |
| **Anti-Sandbox Check** | 反沙箱检测 | 样本探测自身是否处于自动分析环境（例如模拟一切 HTTP 响应的假网络）的行为特征 |
| **Dropper** | 释放器 / 投递器 | 充当外层容器的第一阶段程序，主要负责环境检查并从内部提取真正的核心组件 |
| **Resource Section (`.rsrc`)** | PE 资源节 | 原本用于存放图标、对话框或本地化字符串的 PE 节区，也常被恶意样本用来嵌入完整二级二进制文件 |
| **Cross-Reference (XREF)** | 交叉引用 | 反汇编器记录的代码或数据引用关系，用于从已知导入 API 或字符串快速回溯调用函数 |
| **Magic Bytes** | 文件魔数 | 位于文件或嵌套数据块头部的固定特征字节（如 PE 的 `4D 5A` 即 `MZ`），用于静态识别文件类型 |
| **Static Unpacking** | 静态解包 | 无需运行样本，直接解析外层文件结构并提取内部嵌套载荷的安全分析方法 |

---

## 一、WannaCry 第一阶段架构与 Ghidra 静态分析起点

2017 年爆发的 WannaCry 是一起经典的跨网络勒索蠕虫事件。在逆向分析此类高危害样本时，蓝队分析师的首要原则是**静态优先（Static First）**：先在不运行目标二进制的前提下，将其导入 Ghidra，梳理程序控制流与组件边界。

WannaCry 第一阶段是一个 32 位 Windows PE（`PE32`）可执行文件，其设计并非把全部功能平铺在 `.text` 代码段中，而是采用**外层释放器（Dropper）+ 内嵌二级载荷**的分层架构：

```mermaid
flowchart TD
    A["导入 32 位 PE 样本至 Ghidra"] --> B["跳过 CRT 启动代码定位 WinMain"]
    B --> C["追踪 WinINet 导入函数调用"]
    C --> D{"硬编码域名能否连通?"}
    D -- "可连通: 返回非空句柄" --> E["关闭句柄并立即退出 (Kill-Switch 触发)"]
    D -- "不可连通: 返回 NULL" --> F["进入主业务分支"]
    F --> G["解析 .rsrc 资源节定位内嵌 PE"]
    G --> H["只读静态提取第二阶段样本供后续分析"]
```

当二进制加载进 Ghidra 后，自动分析器会将入口定位在编译器生成的 C 运行时（CRT）初始化例程。在反编译窗口中，分析师不必逐行阅读 CRT 模板代码，而是可以沿着两条捷径快速锁定核心函数：

- **导入表回溯（Imports -> XREF）**：在 Symbol Tree 中展开 `Imports`，关注网络接口（`wininet.dll`）与资源管理接口（`kernel32.dll`）。
- **字符串定位（Defined Strings）**：检索异常的长域名或资源标识符，并通过交叉引用直接跳转到引用该字符串的 `WinMain` 主函数。

> [!TIP]
> **逆向视角衔接**：真实样本的 CRT 启动代码往往占据数十个辅助函数。在 Ghidra 中直接搜索高辨识度系统 API（如 `InternetOpenUrlA`、`FindResourceA`）的交叉引用，通常能在几分钟内直达决定程序命运的核心分支，大幅压缩初筛耗时。

---

## 二、Kill-Switch 机制剖析：WinINet 分支与 DNS Sinkhole 防御

本课的核心看点之一，是还原安全研究员 MalwareTech（Marcus Hutchins）当年发现并利用的 **Kill-Switch** 逻辑。从反编译结果可以看到，程序刚进入主流程便构造了一个看似随机生成的硬编码未注册 URL，并依次调用 Windows 的 WinINet 接口发起探测：

1. 调用 `InternetOpenA` 初始化网络会话句柄；
2. 调用 `InternetOpenUrlA` 尝试向该硬编码域名发送 HTTP 请求；
3. 检查返回的句柄指针 `hUrl`：
   - **若 `hUrl != NULL`（连接成功）**：依次关闭句柄并直接返回，**中止全部后续操作**；
   - **若 `hUrl == NULL`（解析或连接失败）**：继续执行后续的释放与核心模块流程。

这一“连得通就退出、连不通才运行”的反向判断，本质上是一种典型的**反沙箱环境探测（Anti-Sandbox Check）**：许多自动化恶意软件分析沙箱为了诱捕命令控制流量，会配置伪造 DNS 与 HTTP 服务，对**任何**不存在的域名都统一回复 `200 OK`。样本借此区分真实互联网与伪造沙箱——只要收到正常响应，就判定自己身处分析环境而主动静默退出。

从安全行为分类视角看，这一阶段主要对应两个高层战术类别：

- **防御规避（Defense Evasion）**：通过环境探测分支躲避自动化沙箱，并借助多层打包隐藏核心载荷。
- **执行（Execution）**：在探测未命中终止条件后，进入内部模块解包与后续组件拉起流程。

MalwareTech 在静态分析中识别出该未注册域名后，迅速将其注册并指向蓝队可控的 **DNS Sinkhole（域名沉洞）**服务器。全球范围内尚未触发的核心执行分支因此统一收到了有效 HTTP 响应，Kill-Switch 被动全局激活，从而在应急响应黄金窗口期内有效遏制了该变种的进一步扩散。

---

## 三、PE 资源节（`.rsrc`）静态解包与无害本地验证

跳过 Kill-Switch 分支后，第一阶段样本的核心职责是从自身提取真正执行主体逻辑的第二阶段可执行文件。它并未采用复杂的自定义加壳算法，而是直接复用 Windows PE 标准的**资源节（`.rsrc`）**来承载内嵌二进制数据。

### 1. 外层 PE 与内嵌资源结构示意

在运行态，Windows 程序通常按固定链路 `FindResourceA` -> `LoadResource` -> `LockResource` -> `SizeofResource` 读取资源块；但在蓝队静态分析中，我们完全无需执行样本，只需直接检查 `.rsrc` 节区的字节布局：

```text
+-------------------------------------------------------------------+
| 外层 PE 文件（第一阶段释放器，32-bit x86）                           |
+-------------------------------------------------------------------+
| DOS Header ("MZ") + PE Header + Section Table                     |
+-------------------------------------------------------------------+
| .text   | WinMain: Kill-Switch 检查 -> 资源定位逻辑                 |
+-------------------------------------------------------------------+
| .rdata  | 导入表 (wininet.dll / kernel32.dll) 与常量字符串          |
+-------------------------------------------------------------------+
| .rsrc   | 资源目录树 -> 自定义资源项 (如特定类型/编号)                |
|         |   +---------------------------------------------------+ |
|         |   | 内嵌二级 PE 载荷: 以 "MZ" (4D 5A) 开头              | |
|         |   | （静态导出后即可作为第 2 课的独立分析目标）          | |
|         |   +---------------------------------------------------+ |
+-------------------------------------------------------------------+
```

### 2. Ghidra 只读脚本：批量定位关键 API 交叉引用

在 Ghidra Script Manager 中，分析师可编写极简的只读 Python（Jython）脚本，自动枚举目标样本中与网络探测及资源读取相关的函数引用点，辅助快速绘制第一阶段控制流边界：

```python
# -*- coding: utf-8 -*-
# 文件用途：Ghidra 只读辅助脚本，枚举指定系统 API 的所有交叉引用位置
# 注意：本脚本仅在 Ghidra 静态数据库中查询符号与引用，不执行任何目标代码

TARGET_APIS = ("InternetOpenUrlA", "FindResourceA", "LoadResource")

symbol_table = currentProgram.getSymbolTable()
ref_manager = currentProgram.getReferenceManager()

for api_name in TARGET_APIS:
    # 按名称检索外部导入符号
    symbols = symbol_table.getSymbols(api_name)
    for sym in symbols:
        addr = sym.getAddress()
        print("[*] 目标导入符号: {} @ {}".format(api_name, addr))
        # 遍历指向该导入表项的所有静态交叉引用
        for ref in ref_manager.getReferencesTo(addr):
            caller_addr = ref.getFromAddress()
            caller_func = getFunctionContaining(caller_addr)
            func_name = caller_func.getName() if caller_func else "UNKNOWN"
            print("    -> 被调用位置: {} (所属函数: {})".format(caller_addr, func_name))
```

在 Ghidra 控制台运行后，脚本会输出类似如下的交叉引用清单（具体地址随目标二进制基址变化）：

```text
[*] 目标导入符号: InternetOpenUrlA @ EXTERNAL:00000012
    -> 被调用位置: 0040xxxx (所属函数: WinMain)
[*] 目标导入符号: FindResourceA @ EXTERNAL:00000024
    -> 被调用位置: 0040yyyy (所属函数: unpack_resource_stage)
```

### 3. 无害本地复现：只读内嵌载荷扫描与熵值检查

为了在不接触真实恶意样本的情况下掌握静态解包原理，下面使用 Python 3 构造一个**完全无害的模拟二进制容器**，演示如何通过只读扫描定位内嵌 `MZ` 魔数、记录偏移并评估香农熵（区分未加密结构与压缩/加密块）：

```python
import math
import struct

def shannon_entropy(data: bytes) -> float:
    """计算字节序列的香农熵（0.0 ~ 8.0 bits/byte）"""
    if not data:
        return 0.0
    counts = [0] * 256
    for b in data:
        counts[b] += 1
    total = len(data)
    return -sum((c / total) * math.log2(c / total) for c in counts if c)

def build_demo_container() -> bytes:
    """构造无害教学用模拟二进制容器（模拟外层文件 + 内嵌只读资源块）"""
    outer_header = b"DEMO_OUTER_PE\x00\x00\x00" + b"\x00" * 48  # 64 字节模拟外层头
    embedded_stub = b"MZ\x90\x00" + b"BENIGN_STAGE2_METADATA_ONLY_" * 4  # 模拟内嵌子结构
    # 使用固定前缀标明资源段位置与长度（小端 32 位无符号整数）
    rsrc_meta = struct.pack("<4sI", b"RSRC", len(embedded_stub))
    return outer_header + rsrc_meta + embedded_stub

def static_scan_embedded(blob: bytes, magic: bytes = b"MZ\x90\x00") -> None:
    """纯只读静态扫描：不执行目标文件，仅定位内嵌魔数、偏移与熵值"""
    print(f"[*] 容器总大小: {len(blob)} 字节 | 全局熵值: {shannon_entropy(blob):.2f} bits/byte")
    offset = 0
    while True:
        idx = blob.find(magic, offset)
        if idx == -1:
            break
        # 仅读取前 32 字节预览，避免盲目信任头部声明的长度字段
        preview = blob[idx:idx + 32]
        print(f"[+] 发现内嵌特征 {magic!r} @ 偏移 0x{idx:04x}")
        print(f"    预览字节: {preview[:20]!r}")
        print(f"    局部熵值: {shannon_entropy(blob[idx:]):.2f} bits/byte")
        offset = idx + 1

if __name__ == "__main__":
    sample = build_demo_container()
    static_scan_embedded(sample)
```

在本地 Linux（Python 3.12.3）终端实测运行结果如下：

```text
[*] 容器总大小: 188 字节 | 全局熵值: 3.67 bits/byte
[+] 发现内嵌特征 b'MZ\x90\x00' @ 偏移 0x0048
    预览字节: b'MZ\x90\x00BENIGN_STAGE2_ME'
    局部熵值: 3.78 bits/byte
```

> [!WARNING]
> **安全分析避坑指南**：切勿在宿主机或连通生产网络的环境中双击或动态调试未知恶意样本；同时，在静态解析 PE 资源表时，不可盲目信任文件头声称的节大小或偏移，务必结合文件总长度做边界校验，防止畸形头部误导解析工具。

---

## 四、蓝队防御视角与下节衔接

回顾 WannaCry 第一阶段的整体设计，我们可以清晰提炼出蓝队在纵深防御中的关键抓手：

- **消除底层暴露面**：虽然 Kill-Switch 提供了意外的全局制动阀，但根治此类蠕虫传播的根本仍是及时修补高危系统漏洞并关闭非必要网络共享服务。
- **出口流量治理与沉洞响应**：合理的 DNS 监控与出站白名单不仅能及时发现异常随机域名探测，也使蓝队在应急响应时具备快速阻断与定向引流的能力。
- **静态分层拆解**：通过本课的 `.rsrc` 静态提取流程，我们已经在零执行风险下剥离出真正的核心第二阶段二进制文件。

> [!TIP]
> **向第 2 课衔接**：拿到静态提取出的第二阶段 PE 后，你会发现其内部包含更复杂的 C++ 对象逻辑与加密组件。下一课将介绍如何借助 Ghidra 与 CMU SEI 的 **OOAnalyzer** 工具自动恢复 C++ 类结构与虚函数表，让晦涩的指针运算瞬间清晰可读。

---

## 课后动手小练习

### 练习 1：Kill-Switch 反向逻辑思考
为什么 WannaCry 在能够正常访问硬编码域名时反而选择立即退出，而无法访问时却继续运行？如果在隔离实验室中进行动态行为复现，沙箱的网络模拟策略会如何影响观测结果？

<details><summary>点击查看参考答案与解析</summary>

这一反向分支利用了自动化沙箱普遍伪造全量 DNS/HTTP 响应的行为特征，属于典型的反分析环境探测机制。当沙箱返回伪造的连通响应时，样本误判自身处于监控环境并提前退出，从而隐蔽真实核心逻辑；因此蓝队在分析前需结合静态反编译确认分支条件，再合理规划隔离实验的网络响应策略。

</details>

### 练习 2：静态资源解包与熵值判别
在检查一个未知 Windows PE 文件的 `.rsrc` 节区时，如果某项自定义资源的头部呈现 `4D 5A`（`MZ`）且整体香农熵约为 `6.2 bits/byte`，而另一项资源的头部无明显明文魔数且香农熵接近 `7.95 bits/byte`，从逆向分析角度应分别作何初步判断？

<details><summary>点击查看参考答案与解析</summary>

`4D 5A` 头部配合中等偏高熵值（常规编译代码与数据的混合分布）强烈暗示该资源是一个未加密的内嵌 PE 可执行文件，可直接静态提取并导入 Ghidra 继续分析。接近 `8.0 bits/byte` 的极高熵值则表明字节分布高度随机，大概率对应压缩归档或加密数据块，需要回到外层或二级代码的交叉引用中寻找对应的解压或解密例程。

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：本课起点（[查看通关向导](../../../LEARNING-PATH.md)） ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[逆向分析 WannaCry（中）：深入 Ghidra 剖析与 OOAnalyzer…](./02-reversing-wannacry-part-2-diving-into-the-malware-with-ghi.md)

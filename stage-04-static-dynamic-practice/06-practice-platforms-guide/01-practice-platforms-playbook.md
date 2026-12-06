# 合法靶场通关手册：picoCTF、pwn.college 与 crackmes.one 刷题路线（Hands-On Practice Playbook: picoCTF, pwn.college & crackmes.one）

> 📍 **当前位置**：[首页](../../README.md) › [🧭 通关向导](../../LEARNING-PATH.md) › [阶段 4](../README.md) › [4.6 合法公开靶场刷题手册](./README.md) › 第 1 / 1 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [阶段 4：系统化静态/动态分析 + Windows PE/x64dbg 过渡 + 刷题通关](../README.md) |
> | **所属课程** | [4.6 合法公开靶场刷题指南（picoCTF / pwn.college / crackmes.one）](./README.md)（第 1 / 1 课） |
> | **原视频 / 课程直达** | [picoCTF 官网](https://picoctf.org) ｜ [pwn.college 官网](https://pwn.college) ｜ [crackmes.one 官网](https://crackmes.one) |
> | **时长 / 范围** | 实战导学（三大公开合法靶场分难度刷题路线、沙箱隔离规范与标准化复盘体系） |
> | **前置知识** | 阶段 4 前序全部内容（4.1 pwn.college RE、4.2/4.3 picoCTF 基础、4.4 OST x86 方法论、4.5 Windows PE 与 x64dbg 过渡）、Linux 命令行与虚拟机操作基础 |
> | **资料溯源与严谨度标注** | 基于 picoCTF、pwn.college、crackmes.one 三大公开合法教学靶场的官方公开模块架构与标准逆向工程方法论编写；平台具体题目更新与题干细节请以各官网实时页面为准。文中实操初筛脚本、无害教学靶标 C 源码、反汇编/GDB 调试记录及 Python 求解脚本均在 Ubuntu 24.04 x86-64（GCC 13.3、Python 3.12）下实测验证 |

---

## 本节学习目标

学完本课后，你将能够：

1. 准确区分 **picoCTF**、**pwn.college** 与 **crackmes.one** 三大合法公开靶场的教学定位、架构覆盖与难度梯度，为自己制定可落地的 4 周阶梯刷题计划。
2. 独立搭建符合安全合规标准的**隔离分析虚拟机环境**（Host-Only / 断网快照机制），养成“先查哈希与文件指纹、后在隔离沙箱内执行”的职业逆向习惯。
3. 熟练运用**“单题 60 分钟破局 SOP”**，将自动化初筛脚本、静态反汇编/反编译（`objdump` / Ghidra）、动态调试（GDB / x64dbg）与 Python 自动化求解串联为闭环工作流。
4. 清晰区分破解/通关的三个能力层级——**二进制修补（Patching）**、**动态提取密钥（Serial Fishing）**与**完整算法还原与注册机编写（Keygenning）**，并理解它们与软件安全防御设计的对应关系。
5. 建立可持续积累的**标准逆向 Writeup 复盘卡片体系**，并在完成阶段 4 验收自检后平滑过渡到阶段 5（恶意软件静态/动态分析与 Windows 进阶逆向）。

---

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **Capture The Flag (CTF)** | 夺旗赛 / 靶场挑战 | 以合法公开靶标为核心的信息安全竞赛与训练形式，通常通过逆向分析还原指定格式的通关凭证（Flag） |
| **picoGym** | picoCTF 常驻练习题库 | picoCTF 官方开放的全年在线练习库，汇总历届入门到中阶题目，支持按 Reverse Engineering、Binary Exploitation 等分类检索 |
| **Dojo / Belt System** | 道场与带级体系 | pwn.college 独创的模块化渐进式实战体系，学习者通过系统化攻克各模块关卡逐步晋升白、橙、黄、绿、蓝带（White → Orange → Yellow → Green → Blue） |
| **Crackme / Keygenme** | 逆向解谜靶标 / 注册机挑战 | 社区开发者专门编写的合法小型可执行程序，内置口令或序列号校验逻辑，供学习者演练静态与动态逆向分析 |
| **Triage** | 样本初筛 / 快速分诊 | 接触未知二进制文件后的前 5 分钟标准化侦察动作，用于确认文件格式、架构、保护机制、导入表与字符串线索 |
| **Sandbox / Snapshot Isolation** | 沙箱与快照隔离 | 在独立虚拟机中关闭外网并配合干净快照运行未知样本的安全规范，防止样本异常行为影响宿主机 |
| **Binary Patching** | 二进制补丁修补 | 直接修改可执行文件中的特定指令字节（如反转条件跳转 `jne` 为 `je` 或填充 `nop`）以改变程序控制流的方法 |
| **Serial Fishing** | 序列号垂钓 / 动态提取 | 在调试器中对关键比较指令或内存地址下断，直接读取程序运行时在内存中生成的明文期望值的方法 |
| **Keygenning** | 注册机编写 / 完整算法还原 | 彻底弄清校验函数的数学或逻辑变换并推导出逆运算，编写独立脚本（通常为 Python）按规则生成合法输入的能力 |
| **Writeup** | 解题复盘报告 | 完整记录样本信息、分析思路、关键转折点、算法还原与自动化脚本的技术文档，是沉淀逆向经验的核心载体 |
| **Static-Dynamic Loop** | 静动结合闭环 | 静态分析提出假设（看清全局结构），动态调试快速核验（确认寄存器与内存实值），循环逼近程序真实逻辑的方法论 |
| **Authorized Practice Target** | 合法授权练习靶标 | 明确开放给公众用于学习与安全研究的开源或平台托管样本，是逆向初学者唯一应当操作的对象边界 |

---

## 一、为什么刷题是逆向入门的“分水岭”？三大合法靶场全景定位

很多逆向初学者在学完汇编语法、Ghidra 基础操作和 GDB 常用命令后，会陷入一种典型的**“教程幻觉（Tutorial Hell）”**：跟着老师一步步点击反编译窗口、看别人流畅地敲出调试命令时觉得“我都懂了”，但一旦独自面对一个全新的陌生二进制文件，打开终端后往往不知从何下手。

造成这种断层的根本原因在于：**逆向工程本质上不是记忆工具菜单，而是信息不完整条件下的工程推理能力**。只有当你亲自经历“看到一团无符号汇编 → 提出错误假设 → 调试推翻假设 → 重新识别数据结构 → 写出脚本一次通过”的完整挣扎与突破，前面四个阶段学过的 ELF/PE 格式、调用约定、栈帧布局与工具链才会真正融会贯通。

在公开、合法、免费的逆向学习生态中，**picoCTF**、**pwn.college** 与 **crackmes.one** 恰好构成了互补性极强的“铁三角”：

| 对比维度 | picoCTF（picoGym） | pwn.college | crackmes.one |
| :--- | :--- | :--- | :--- |
| **官方入口** | [picoctf.org](https://picoctf.org) | [pwn.college](https://pwn.college) | [crackmes.one](https://crackmes.one) |
| **核心教学定位** | 零基础友好的阶梯式入门靶场 | 亚利桑那州立大学（ASU）体系化学院派实战道场 | 全球逆向社区驱动的真实感跨平台 Crackme 题库 |
| **运行与实验环境** | 提供官方浏览器 Webshell，也可下载附件本地虚拟机分析 | 浏览器直连专属 Linux 容器（内置 VS Code、GDB、Ghidra、桌面环境与 `/challenge` 只读靶标） | 下载加密压缩包（默认解压密码通常为 `crackmes.one`），必须在本地隔离虚拟机中自行配置环境 |
| **架构与平台覆盖** | 以 Linux ELF（x86-64/x86）和 Python/Java 字节码为主，少量 ARM/WASM | 聚焦 Linux ELF（x86-64 深度体系），涵盖汇编、逆向、二进制安全、微架构等 | 覆盖最广：Linux ELF、Windows PE（32/64 位）、C/C++、Go、Rust、纯汇编、加壳/反调试样本 |
| **难度曲线特点** | 极度平滑，有官方 Hint（提示）与清晰难度标签（Easy / Medium / Hard） | 高度递进：同一模块内 `level1` 到 `levelN` 逐步叠加复杂度，逼迫写出自动化脚本 | 社区打分制（Difficulty 1.0–6.0，Quality 1.0–5.0），样本风格极其贴近真实闭源软件 |
| **最适合训练的能力** | 克服陌生恐惧、快速初筛、常见编码与基础反编译逻辑识别 | 系统化逆向工程、剥离符号分析、自研协议/自定义虚拟机（Custom VM）解析与脚本化攻坚 | 脱离平台辅助的独立侦察、Windows PE + x64dbg 实操、反调试识别与 Keygenning 完整算法还原 |

为了避免“东做一题、西卡一关”，建议严格按照下面这张**四阶段螺旋进阶路线图**来组织三大平台的刷题节奏：

```mermaid
flowchart TD
    S0["阶段 4 前序就绪：ELF/PE 基础 + Ghidra + GDB/x64dbg"] --> S1["第 1 阶段：picoCTF Easy 10-15 题（建立初筛与反编译手感）"]
    S1 --> S2["第 2 阶段：pwn.college RE 模块主线（攻克无符号分析与复杂数据结构）"]
    S2 --> S3["第 3 阶段：crackmes.one 难度 1.0-2.5（Linux/Windows 独立写 Keygen）"]
    S3 --> S4["第 4 阶段：picoCTF Medium + Windows PE/x64dbg（反调试与防御视角复盘）"]
    S4 --> S5["顺利迈入阶段 5：恶意软件静动态分析与 Windows 进阶逆向"]
```

> [!TIP]
> **逆向视角衔接：为什么合法靶场是真实安全工作的“微缩沙盘”？**
> 很多学习者误以为刷 CTF 或 Crackme 只是“解谜游戏”，和真实蓝队恶意样本分析或软件安全审计无关。恰恰相反：你在 picoCTF 中识别 XOR 编码表的动作，对应恶意软件中提取混淆 C2（命令与控制）服务器配置的过程；你在 pwn.college 中逆向自定义文件格式和自定义指令集的动作，直接对应真实工业协议解析与虚拟机加壳样本剖析；而在 `crackmes.one` 中处理 Windows PE 导入表和 `IsDebuggerPresent` 检查，正是进入阶段 5 恶意软件分析前的标准热身训练。

---

## 二、分难度阶梯刷题清单：picoCTF、pwn.college 与 crackmes.one 实战路线

下面结合三大平台的真实模块与题库结构，给出可直接照单执行的分难度刷题指南。请注意：在线平台的题目编号、分值与上下架状态会随赛季动态调整，具体题干与附件请以各官网实时页面为准；本清单聚焦**能力阶梯与筛题方法**，确保无论平台如何更新都长期有效。

### 2.1 picoCTF（picoGym）：快速建立“一眼定位主逻辑”的手感

登录 [play.picoctf.org](https://play.picoctf.org) 进入 **picoGym**，按分类筛选 **Reverse Engineering**（核心主线）与少量 **Binary Exploitation**（理解内存保护与防御机理），按以下三阶推进：

| 训练阶梯 | 推荐筛选条件（picoGym） | 目标题量 | 核心攻克技能点 | 验收标准（做到才算过关） |
| :--- | :--- | :---: | :--- | :--- |
| **Tier 1：初筛与脚本入门** | `Reverse Engineering` + `Easy` | 8–10 题 | `file`/`strings` 侦察、Python/Java 字节码反编译、明文或简单 Base64/Hex 编码提取、基本可执行权限与 Linux 命令行运行 | 能在 10 分钟内独立定位入口函数，不依赖外部 Writeup 提取出全部有效线索 |
| **Tier 2：C 编译产物与 Ghidra 反编译** | `Reverse Engineering` + `Easy / Medium` | 8–10 题 | Ghidra 函数重命名与变量类型修复、数组/查表变换（Lookup Table）、逐字节异或与位移还原、编写 Python 逆向脚本 | 面对 100 行以内反编译伪代码，能够准确还原算法并写出可复现的 Python 解码器 |
| **Tier 3：动静结合与内存安全认知** | `Reverse Engineering` + `Medium` 及 `Binary Exploitation` + `Easy` | 6–8 题 | GDB 断点验证动态生成的校验值、ELF 安全缓解检查（Canary / NX / PIE / RELRO）、从防御视角理解缓冲区越界与格式化字符串成因 | 能说出每道题中程序的漏洞或校验缺陷，并从软件工程角度给出正确的安全修复方案 |

### 2.2 pwn.college：用“模块化道场”锤炼硬核工程化逆向

访问 [pwn.college](https://pwn.college) 后，最值得阶段 4 学习者深度投入的是官方公开的 **Computing 101**、**Intro to Cybersecurity（含 Reverse Engineering 核心模块）** 与 **Program Security** 三个道场（Dojo）。pwn.college 的设计哲学与碎片化刷题截然不同：

1. **只读靶标与严格验证机制**：你在浏览器打开专属容器终端后，当前关卡的二进制位于 `/challenge/` 目录下，而真实通关凭证 `/flag` 只有特权进程才能读取。你无法投机取巧，必须真正理解二进制行为才能拿到合法反馈。
2. **高度渐进的关卡设计（Level 1 → Level N）**：
   - **前段关卡（文件格式与基础校验）**：训练快速分析自定义文件头（Magic Header）、校验和（Checksum）、字符串比对与字节序（Endianness）。
   - **中段关卡（混淆逻辑与算法变换）**：引入多层数据变换、压缩/编码块、去符号（Stripped）二进制，强迫你脱离肉眼心算，开始用 Ghidra 重建自定义 `struct` 结构体并编写 Python 解析脚本。
   - **后段关卡（自定义架构与微型虚拟机 Custom VM）**：这是 pwn.college Reverse Engineering 模块最具含金量的训练——二进制内部实现了一个小型解释器（包含自定义寄存器数组、指令指针、操作码分发 `switch-case`）。一旦你能静下心来把一个 Custom VM 的指令集表整理出来并写出反汇编器（Disassembler），你的逆向能力就真正跨过了初级门槛！

> **刷题建议**：在 pwn.college 遇到中后段关卡时，**绝对不要试图在终端里手工拼十六进制输入**。从第一天就养成习惯：用 Python 的 `struct.pack()` 构造结构化二进制输入，用 `subprocess` 自动化喂给目标程序测试。

### 2.3 crackmes.one：从“实验室温室”走向跨平台真实二进制

当你已经习惯 picoCTF 与 pwn.college 的 Linux ELF 环境后，必须通过 [crackmes.one](https://crackmes.one) 补齐最后一块拼图——**真实社区编译的多样化二进制与 Windows PE + x64dbg 实战**。

#### 科学筛题四步法（避开低质量/无意义混淆废题）

进入 `crackmes.one` 搜索页面时，建议严格按照下表设置过滤条件，由浅入深建立你的私人题单：

| 刷题阶段 | Platform（平台） | Arch（架构） | Language（语言） | Difficulty（难度） | Quality（质量） | 推荐题量与重点目标 |
| :--- | :--- | :--- | :--- | :---: | :---: | :--- |
| **第 1 批：Linux 独立脱离辅助** | `Unix/linux etc.` | `x86-64` | `C/C++` | `1.0 – 2.0` | `>= 3.0` | 5–6 题：无平台提示下独立完成静态反编译 + GDB 验证 + Python Keygen |
| **第 2 批：Windows PE / x64dbg 过渡实战** | `Windows` | `x86` / `x86-64` | `C/C++` | `1.0 – 2.0` | `>= 3.0` | 5–6 题：衔接 4.5 课内容！使用 PE-bear + Ghidra + x64dbg 演练 WinAPI 断点（如 `MessageBoxA`、`GetDlgItemTextA`、`lstrcmpA`） |
| **第 3 批：算法进阶与反调试初体验** | `Unix/linux` 与 `Windows` 交替 | `x86-64` | `C/C++` 或 `Assembler` | `2.0 – 3.0` | `>= 3.5` | 4–6 题：接触基础反调试检查（Linux `ptrace(PTRACE_TRACEME)`、Windows `IsDebuggerPresent`）、多阶段序列号生成算法 |

#### 通关 crackmes.one 的三重境界

在 `crackmes.one` 每一道题的说明栏（Description）中，作者通常会写明期望的通关方式。作为系统化学习者，请务必区分这三个层级，**不要满足于最低层级**：

1. **Level A：Binary Patching（修补控制流）**：在调试器或十六进制编辑器中将关键判断处的 `jne` 改为 `je`，使任意输入都输出成功提示。这只验证了你找到了分支点，**并未真正理解校验算法**。
2. **Level B：Serial Fishing（动态提取序列号）**：当程序根据用户名在内存中动态算出合法序列号再调用 `strcmp` 比对时，在比对前下断点直接把内存里的正确序列号抄出来。这锻炼了动态调试定位能力，但仍只解决了单个输入。
3. **Level C：Keygenning（完整还原算法并编写注册机）**：彻底分析出 `f(username) -> serial` 的完整数学或字符变换逻辑，用 Python 写出能够为任意合法用户名生成有效序列号的独立脚本。**这才是真正证明你完全吃透该样本的金标准！**

> [!WARNING]
> **高危避坑警告：严禁在宿主机直接运行来自 `crackmes.one` 或任何第三方社区的可执行文件！**
> 虽然 `crackmes.one` 设有人工审核流程，但其样本本质上全部由全球匿名用户上传、经密码保护压缩包分发的未知二进制程序。历史上任何开源或社区样本站都存在被投毒、夹带破坏性逻辑（例如误写删文件逻辑的劣质练习题，甚至恶意伪装样本）的潜在风险。**无论题目难度多低、评分多高，必须坚持 100% 在断网隔离的虚拟机快照内解压与分析，绝不在主力工作机/宿主机双击运行！**

---

## 三、靶场安全隔离与沙箱环境搭建规范（绝不裸奔原则）

把隔离规范放在阶段 4 就彻底落实，不仅是为了刷题安全，更是为了让你无缝衔接到阶段 5 的恶意软件分析（Malware Analysis）。一名专业的逆向工程师永远假设“任何未知二进制都可能产生不可预期的副作用”。

### 3.1 双虚拟机隔离拓扑架构

推荐在宿主机上使用 VirtualBox、VMware Workstation/Player 或 KVM/QEMU 维护两套轻量分析虚拟机：一套 **Linux RE VM**（Ubuntu 24.04 LTS + Ghidra + GDB + Python3 + Binutils），一套 **Windows RE VM**（Windows 10/11 评估镜像 + PE-bear + Detect It Easy + x64dbg + Ghidra）。两台虚拟机遵循如下隔离边界：

```text
+------------------------------------------------------------------------------+
|                       宿主机 (Host OS - 日常主力工作机)                      |
|  * 仅用于查阅文档、登录 picoCTF/pwn.college 网页、整理 Markdown 复盘笔记     |
|  * 严禁解压或双击运行任何第三方 Crackme 样本                                 |
+--------------------------------------+---------------------------------------+
                                       |
         [ 单向受控投递：只读共享目录或 ISO 挂载，导入后立刻卸载 ]
                                       |
            +--------------------------+--------------------------+
            |                                                     |
            v                                                     v
+------------------------------------+  +------------------------------------+
|     Linux RE 隔离虚拟机 (Guest)    |  |    Windows RE 隔离虚拟机 (Guest)   |
| - 网络模式：断网 / Host-Only       |  | - 网络模式：断网 / Host-Only       |
| - 共享剪贴板与拖拽：默认关闭       |  | - 共享剪贴板与拖拽：默认关闭       |
| - 核心工具：file/readelf/objdump   |  | - 核心工具：PE-bear/DIE/x64dbg     |
|             Ghidra/GDB/Python3     |  |             Ghidra/Procmon         |
| - 基准快照：[Clean_LinuxRE_Snap]   |  | - 基准快照：[Clean_WinRE_Snap]     |
+------------------------------------+  +------------------------------------+
            |                                                     |
            +--------------------------+--------------------------+
                                       |
                   [ 单题完毕 -> 仅导出纯文本笔记与 Python 脚本 ]
                   [ 立即 Revert 回滚至干净基准快照 (Clean Snap) ]
```

### 3.2 四条不可逾越的日常安全与合规铁律

1. **快照先行（Snapshot Before Run）**：每次配置好工具链后，在未导入任何样本前拍下基准快照（`Clean_Base_Snap`）。分析一批 Crackme 后，只保留纯文本的分析笔记与你自己写的 Python 求解脚本，随后将虚拟机回滚到干净快照。
2. **默认断网（Offline by Default）**：除下载系统工具更新外，分析本地二进制样本时一律断开虚拟机网卡（或设为无路由的 Host-Only 模式），并关闭宿主机与虚拟机之间的双向共享文件夹与文件拖拽，消除任何意外外联或宿主机目录误修改的风险。
3. **先静态指纹、后动态执行**：拿到任何未知样本，第一时间计算 `SHA-256` 哈希、执行 `file` 与字符串/导入表检查；在未确认它确实是目标架构的正常练习程序且不含危险系统调用（如递归删除目录、修改注册表启动项、异常网络外联）前，绝不直接 `./sample` 运行。
4. **严格遵守合法授权边界**：本手册及全套教材所涵盖的全部技术，**仅限用于** picoCTF、pwn.college、crackmes.one 等明确授权的公开教育靶场，或你自己编写编译的本地程序，以及经书面授权的蓝队安全研究项目。切勿对任何未授权的商业闭源软件、网络服务或他人系统实施逆向破解或测试。

### 3.3 实操工具：靶场 ELF 样本 60 秒自动化初筛脚本

每次拿到一个新的 Linux ELF 靶标时，反复手工敲五六个命令既容易遗漏保护机制，又不利于记录到复盘笔记中。下面编写一个纯原生 Binutils、零外部依赖的自动化初筛脚本 `triage_target.sh`（已在 Ubuntu 24.04 x86-64 本地实测通过）：

```bash
#!/usr/bin/env bash
# 文件名：triage_target.sh
# 用途：合法靶场 ELF 样本 60 秒自动化初筛脚本（纯原生 Binutils，无外部依赖）
set -euo pipefail

# 参数校验：确保传入且仅传入一个目标二进制路径
if [[ $# -ne 1 ]]; then
    echo "用法: $0 <target_binary>" >&2
    exit 1
fi

TARGET="$1"
if [[ ! -f "$TARGET" ]]; then
    echo "[!] 错误: 找不到目标文件 $TARGET" >&2
    exit 1
fi

echo "============================================================"
echo "[1] 基础指纹与哈希校验（写入复盘笔记必备）"
echo "============================================================"
# 计算 SHA-256 指纹，用于唯一标识样本版本，避免笔记与文件错配
sha256sum "$TARGET"
# 查看位数、架构、字节序、动态/静态链接方式以及是否被 strip 去除符号
file "$TARGET"

echo ""
echo "============================================================"
echo "[2] 二进制安全缓解机制速查（PIE / NX / RELRO / Canary）"
echo "============================================================"
# 1. 判断 PIE：ELF Header Type 为 DYN 通常表示开启位置无关可执行文件（PIE）
ELF_TYPE=$(readelf -h "$TARGET" 2>/dev/null | awk '/Type:/ {print $2}')
if [[ "$ELF_TYPE" == "DYN" ]]; then
    echo "  PIE    : Enabled (ELF Type = DYN)"
else
    echo "  PIE    : Disabled (ELF Type = ${ELF_TYPE:-UNKNOWN})"
fi

# 2. 判断 NX：检查 GNU_STACK 段权限标志是否不含可执行权限 'E'
STACK_FLAGS=$(readelf -lW "$TARGET" 2>/dev/null | awk '/GNU_STACK/ {print $7}')
if [[ -z "$STACK_FLAGS" ]]; then
    echo "  NX     : Unknown (No GNU_STACK header)"
elif [[ "$STACK_FLAGS" == *"E"* ]]; then
    echo "  NX     : Disabled (GNU_STACK = $STACK_FLAGS)"
else
    echo "  NX     : Enabled (GNU_STACK = $STACK_FLAGS)"
fi

# 3. 判断 RELRO：同时具备 GNU_RELRO 段与 BIND_NOW 标志则为 Full RELRO
HAS_RELRO=$(readelf -lW "$TARGET" 2>/dev/null | grep -c "GNU_RELRO" || true)
HAS_BIND_NOW=$(readelf -d "$TARGET" 2>/dev/null | grep -Ec "BIND_NOW|Flags:.*NOW" || true)
if [[ "$HAS_RELRO" -gt 0 && "$HAS_BIND_NOW" -gt 0 ]]; then
    echo "  RELRO  : Full RELRO"
elif [[ "$HAS_RELRO" -gt 0 ]]; then
    echo "  RELRO  : Partial RELRO"
else
    echo "  RELRO  : No RELRO"
fi

# 4. 判断 Stack Canary：查看符号表是否引入栈金丝雀失败钩子函数（完整读取管道，避免 pipefail 下 SIGPIPE 误判）
if readelf -sW "$TARGET" 2>/dev/null | grep -F "__stack_chk_fail" >/dev/null; then
    echo "  Canary : Enabled (__stack_chk_fail found)"
else
    echo "  Canary : Disabled"
fi

echo ""
echo "============================================================"
echo "[3] 动态导入函数线索（前 15 条外部库函数符号）"
echo "============================================================"
# 筛选类型为 FUNC 且位于未定义节（UND）的外部导入函数（awk 内部计数限流，避免 head 截断管道触发 SIGPIPE）
readelf --dyn-syms -W "$TARGET" 2>/dev/null \
    | awk '$4 == "FUNC" && $7 == "UND" { if (++n <= 15) print "  - " $8 }'

echo ""
echo "============================================================"
echo "[4] 关键可读字符串预览（过滤常见交互提示词）"
echo "============================================================"
# 提取长度 >= 6 的 ASCII 字符串，优先筛选交互提示，方便后续在 Ghidra 中做交叉引用
strings -n 6 "$TARGET" \
    | grep -E "Enter|Access|Denied|Granted|flag|token|pass|Local" \
    | head -n 15 || true
```

---

## 四、标准化“单题 60 分钟破局 SOP”与等价本地教学靶标实战演练

刷题效率之所以天差地别，核心在于是否有一套**防止死磕、也防止过早放弃的标准化解题时间盒（Time-Boxing SOP）**。

### 4.1 单题 60 分钟破局与卡壳脱困状态机

面对任何一道新题，请严格按下面的状态流转推进，并用番茄钟或计时器约束自己：

```mermaid
stateDiagram-v2
    [*] --> Triage
    state "0-5 min 静态初筛：运行 triage 脚本确认架构、保护与字符串" as Triage
    state "5-20 min 主干定位：交叉引用锚点字符串定位核心校验函数" as Locate
    state "20-40 min 静动闭环：重命名变量 + 推导算法 + GDB 核验" as Analyze
    state "40-55 min 脚本通关：编写 Python 求解脚本并实测验收" as Solve
    state "55-60 min 复盘沉淀：填写 Writeup 卡片提炼通用模式" as Review
    state "受控求助机制：仅看 1 条官方 Hint 或首段思路提示" as Unblock

    Triage --> Locate : 已锁定入口与字符串
    Locate --> Analyze : 已找到核心判断分支
    Locate --> Unblock : 20 分钟仍找不到主逻辑
    Analyze --> Solve : 公式已通过动态调试验证
    Analyze --> Unblock : 40 分钟仍卡在某段混淆或算法
    Unblock --> Analyze : 获得方向后立即关闭题解继续独立推导
    Solve --> Review : 脚本成功通过靶标验证
    Review --> [*]
```

这条状态机里最关键的一环是 **`Unblock`（受控求助机制）**：
- **不要在前 20 分钟就搜答案**：大脑还没有建立起对二进制结构的问题意识，直接看答案只会变成“看电影”，第二天遇到同类题依然不会。
- **也不要在同一卡点死磕超过 40–60 分钟**：如果卡在某个你从未见过的知识点（例如不认识 CRC32 常量表或某个特定系统调用），合理看一眼官方 Hint 或 Writeup 的**第一步方向提示**，然后立刻合上页面，独立完成剩余的推导与脚本编写！

### 4.2 完整可复现教学实验：本地等价 L2 靶标端到端演练

为了让你不依赖外部网络也能立刻把整套 SOP 走通，我们构造一个高度还原 picoCTF Medium / `crackmes.one` 难度 1.5–2.0 风格的**无害本地教学靶标** `practice_crackme.c`。它具备三大典型特征：经过 `strip` 剥离所有自定义函数名、启用 PIE 随机化、核心口令并不以明文形式出现在字符串表里（而是经过逐字节动态掩码异或与加法变换后存入 `.rodata`）。

#### 第一步：编译与模拟 Stripped 靶标（在本地安全练习目录执行）

```c
/* 文件名：practice_crackme.c（本地无害教学靶标，模拟 L2 级逆向校验题） */
#include <stdint.h>
#include <stdio.h>
#include <string.h>

/* 经逐字节变换后的密文常量表（对应 14 字节本地教学口令） */
static const uint8_t kExpected[14] = {
    0x6a, 0x84, 0x67, 0x15, 0x14, 0x0c, 0x15,
    0x13, 0x05, 0x22, 0x23, 0x0c, 0x70, 0x6f
};

/* 核心校验函数：先校验输入长度，再逐字节执行 XOR + 加法变换并与常量表比对 */
static int verify_token(const char *input) {
    size_t len = strlen(input);
    if (len != sizeof(kExpected)) {
        return 0;
    }

    for (size_t i = 0; i < sizeof(kExpected); i++) {
        uint8_t mask = (uint8_t)(0x37 + i * 3);
        uint8_t transformed = (uint8_t)(((uint8_t)input[i] ^ mask) + 5);
        if (transformed != kExpected[i]) {
            return 0;
        }
    }
    return 1;
}

int main(void) {
    char buf[64] = {0};

    printf("=== Local RE Practice Target (L2 Demo) ===\n");
    printf("Enter access token: ");
    if (fgets(buf, sizeof(buf), stdin) == NULL) {
        return 1;
    }

    /* 去除 fgets 读入的末尾换行符 */
    buf[strcspn(buf, "\r\n")] = '\0';

    if (verify_token(buf)) {
        puts("[+] Access Granted! Practice target solved.");
        return 0;
    } else {
        puts("[-] Access Denied. Keep analyzing!");
        return 1;
    }
}
```

编译为标准可执行文件并复制一份执行 `strip`，模拟真实靶场中常见的无符号样本：

```bash
# 编译带符号对照版与去符号实战版
gcc -O0 -Wall -Wextra -o practice_crackme practice_crackme.c
cp practice_crackme practice_crackme_stripped
strip practice_crackme_stripped
```

#### 第二步：执行 0–5 分钟自动化初筛（`triage_target.sh` 实测输出）

运行前面编写的 `triage_target.sh`，在 Ubuntu 24.04 x86-64 下获得如下真实输出：

```text
$ ./triage_target.sh ./practice_crackme_stripped
============================================================
[1] 基础指纹与哈希校验（写入复盘笔记必备）
============================================================
a98f44224f73e55b475c1e82a22f081779738f0448057cb4ac1e56729a64e869  ./practice_crackme_stripped
./practice_crackme_stripped: ELF 64-bit LSB pie executable, x86-64, version 1 (SYSV), dynamically linked, interpreter /lib64/ld-linux-x86-64.so.2, BuildID[sha1]=99af5b33e94583301605030499b5672c40b1145c, for GNU/Linux 3.2.0, stripped

============================================================
[2] 二进制安全缓解机制速查（PIE / NX / RELRO / Canary）
============================================================
  PIE    : Enabled (ELF Type = DYN)
  NX     : Enabled (GNU_STACK = RW)
  RELRO  : Full RELRO
  Canary : Enabled (__stack_chk_fail found)

============================================================
[3] 动态导入函数线索（前 15 条外部库函数符号）
============================================================
  - __libc_start_main@GLIBC_2.34
  - puts@GLIBC_2.2.5
  - strlen@GLIBC_2.2.5
  - __stack_chk_fail@GLIBC_2.4
  - printf@GLIBC_2.2.5
  - strcspn@GLIBC_2.2.5
  - fgets@GLIBC_2.2.5
  - __cxa_finalize@GLIBC_2.2.5

============================================================
[4] 关键可读字符串预览（过滤常见交互提示词）
============================================================
=== Local RE Practice Target (L2 Demo) ===
Enter access token: 
[+] Access Granted! Practice target solved.
[-] Access Denied. Keep analyzing!
```

短短 3 秒内，我们已经拿到四条极具价值的情报：
1. 目标为 **64 位 x86-64 PIE 动态链接 ELF，且已 `stripped`**（意味着在 GDB 下断点要结合 PIE 基址偏移，在 Ghidra 中需通过 `__libc_start_main` 的第一参数或字符串交叉引用定位 `main`）。
2. 安全保护全部拉满（PIE + NX + Full RELRO + Canary），说明它是一个纯逻辑逆向题而非内存破坏题。
3. 导入表出现 `fgets` + `strcspn` + `strlen`，但**没有 `strcmp` / `memcmp`**——这意味着程序大概率在自定义循环里逐字节做某种运算后再比对！
4. 发现了 `[+] Access Granted!` 与 `[-] Access Denied.` 两个锚点字符串，可以直接作为 Ghidra / `objdump` 的交叉引用入口。

#### 第三步：静态定位核心校验逻辑与提取 `.rodata` 常量表

在 Ghidra 中对 `[+] Access Granted!` 做交叉引用（XREF），就能立刻跳回 `main`，进而追踪到紧邻其前的校验函数（未去符号对照版中名为 `verify_token`，位于文件相对偏移 `0x11e9`）。我们用 `objdump -d -M intel` 查看这段核心汇编（附逐行中文解析）：

```nasm
00000000000011e9 <verify_token>:
    11e9: endbr64
    11ed: push   rbp
    11ee: mov    rbp, rsp
    11f1: sub    rsp, 0x30
    11f5: mov    QWORD PTR [rbp-0x28], rdi     ; 保存第 1 参数 input 指针到局部变量
    11f9: mov    rax, QWORD PTR [rbp-0x28]
    11fd: mov    rdi, rax
    1200: call   10b0 <strlen@plt>             ; 调用 strlen(input)
    1205: mov    QWORD PTR [rbp-0x8], rax      ; 保存字符串长度 len
    1209: cmp    QWORD PTR [rbp-0x8], 0xe      ; 关键线索 1：长度必须严格等于 0xe (14 字节)!
    120e: je     1217                          ; 长度相等则进入循环，否则返回 0
    1210: mov    eax, 0x0
    1215: jmp    1278

    1217: mov    QWORD PTR [rbp-0x10], 0x0     ; 初始化循环索引 i = 0
    121f: jmp    126c                          ; 跳至循环条件检查

    ; --- 循环体开始（0x1221） ---
    1221: mov    rax, QWORD PTR [rbp-0x10]     ; 取出当前索引 i
    1225: mov    edx, eax                      ; edx = i
    1227: mov    eax, edx                      ; eax = i
    1229: add    eax, eax                      ; eax = 2 * i
    122b: add    eax, edx                      ; eax = 3 * i（编译器用加法替代 imul 的强度削弱!）
    122d: add    eax, 0x37                     ; eax = 3 * i + 0x37
    1230: mov    BYTE PTR [rbp-0x12], al       ; 保存动态掩码 mask = (uint8_t)(0x37 + i * 3)

    1233: mov    rdx, QWORD PTR [rbp-0x28]     ; rdx = input 基址
    1237: mov    rax, QWORD PTR [rbp-0x10]     ; rax = i
    123b: add    rax, rdx                      ; rax = &input[i]
    123e: movzx  eax, BYTE PTR [rax]           ; 读取无符号字节 input[i]
    1241: xor    al, BYTE PTR [rbp-0x12]       ; 关键变换 1：input[i] ^ mask
    1244: add    eax, 0x5                      ; 关键变换 2：结果再加 5
    1247: mov    BYTE PTR [rbp-0x11], al       ; 保存 transformed（截取低 8 位）

    124a: lea    rdx, [rip+0xdb7]              ; 关键线索 2：RIP 相对寻址指向 0x2008 (.rodata 密文表!)
    1251: mov    rax, QWORD PTR [rbp-0x10]     ; rax = i
    1255: add    rax, rdx                      ; rax = &kExpected[i]
    1258: movzx  eax, BYTE PTR [rax]           ; 读出期望密文字节 al = kExpected[i]
    125b: cmp    BYTE PTR [rbp-0x11], al       ; 核心比对：transformed == kExpected[i] ?
    125e: je     1267                          ; 匹配则继续下一字节，否则立即返回 0
    1260: mov    eax, 0x0
    1265: jmp    1278

    1267: add    QWORD PTR [rbp-0x10], 0x1     ; i++
    126c: cmp    QWORD PTR [rbp-0x10], 0xd     ; 检查 i <= 0xd (即 0..13 共 14 字节)
    1271: jbe    1221
    1273: mov    eax, 0x1                      ; 全部 14 字节匹配，返回 1!
    1278: leave
    1279: ret
```

紧接着，利用 `readelf -x .rodata practice_crackme_stripped` 直接查看偏移 `0x2008` 处的 14 字节原始密文：

```text
$ readelf -x .rodata practice_crackme_stripped

Hex dump of section '.rodata':
  0x00002000 01000200 00000000 6a846715 140c1513 ........j.g.....
  0x00002010 0522230c 706f0000 3d3d3d20 4c6f6361 ."#.po..=== Loca
```

从偏移 `0x2008` 起连续数出 14 个字节，正是：
`6a 84 67 15 14 0c 15 13 05 22 23 0c 70 6f`！

#### 第四步：GDB 动态快速核验（确认静态假设零偏差）

在真实刷题中，遇到复杂位移或带符号扩展时，静态肉眼推导偶尔容易算错一位。用 GDB 在核心比对指令 `0x125b`（GDB 默认关闭 ASLR 时 PIE 基址为 `0x555555554000`，故运行时地址为 `0x555555554000 + 0x125b = 0x55555555525b`）下断点，喂入 14 个 `'A'`（`0x41`）进行动态验证：

```bash
# 构造长度满足 14 字节的探针输入
printf "AAAAAAAAAAAAAA\n" > test_in.txt

# 批处理方式启动 GDB，在核心比对指令 0x125b 处打印索引、变换值与期望值
gdb -q -batch \
  -ex "set disassembly-flavor intel" \
  -ex "starti < test_in.txt" \
  -ex "b *(0x555555554000 + 0x125b)" \
  -ex "c" \
  -ex "x/1i \$rip" \
  -ex "printf \"i = %llu, transformed = 0x%02x, expected(al) = 0x%02x\n\", *(unsigned long long*)(\$rbp-0x10), *(unsigned char*)(\$rbp-0x11), (\$rax & 0xff)" \
  ./practice_crackme_stripped
```

本地实测输出：

```text
Program stopped.
0x00007ffff7fe4540 in _start () from /lib64/ld-linux-x86-64.so.2
Breakpoint 1 at 0x55555555525b
=== Local RE Practice Target (L2 Demo) ===

Breakpoint 1, 0x000055555555525b in ?? ()
=> 0x55555555525b:	cmp    BYTE PTR [rbp-0x11],al
i = 0, transformed = 0x7b, expected(al) = 0x6a
```

手工核对：`((0x41 ^ 0x37) + 5) = (0x76 + 5) = 0x7b`，与 GDB 打印的 `transformed = 0x7b` 以及 `expected(al) = 0x6a` 完全一致！静态公式假设得到 100% 证实。

#### 第五步：编写 Python 3 逆向求解脚本（Keygen / Solver）并验收

正向变换是先异或掩码、再加 `5`（8 位无符号截断），因此逆向求解必须**严格反序撤销操作**：先减 `5` 并做 `& 0xFF` 掩码截断，再与同一掩码异或。下面是完整、带逐行注释的 Python 3 求解脚本：

```python
#!/usr/bin/env python3
"""
文件名：solve_practice_crackme.py
用途：本地教学靶标 practice_crackme 逆向求解脚本（Keygen / Solver 示范）
正向公式：transformed = ((input[i] ^ (0x37 + i * 3)) + 5) & 0xFF
逆向公式：input[i]    = ((expected[i] - 5) & 0xFF) ^ ((0x37 + i * 3) & 0xFF)
"""

import subprocess
import sys
from pathlib import Path

# 从静态分析 .rodata 偏移 0x2008 处提取的 14 字节密文常量表
EXPECTED_BYTES = [
    0x6A, 0x84, 0x67, 0x15, 0x14, 0x0C, 0x15,
    0x13, 0x05, 0x22, 0x23, 0x0C, 0x70, 0x6F,
]


def recover_token(expected: list[int]) -> str:
    """严格按正向变换的逆序（先减 5，再异或动态掩码）还原明文口令"""
    recovered = bytearray()
    for idx, target_byte in enumerate(expected):
        # 第一步逆运算：撤销正向最后一步的 "+ 5"（& 0xFF 正确处理无符号借位回绕）
        before_add = (target_byte - 5) & 0xFF
        # 第二步逆运算：计算当前索引对应的动态掩码 (0x37 + idx * 3)
        mask = (0x37 + idx * 3) & 0xFF
        # 异或运算具有自反性：x ^ mask ^ mask == x
        plain_byte = before_add ^ mask
        recovered.append(plain_byte)
    return recovered.decode("ascii")


def main() -> None:
    token = recover_token(EXPECTED_BYTES)
    print(f"[*] 还原出的口令 ({len(token)} 字节): {token}")

    # 若命令行传入目标二进制路径，则自动喂入输入并检验程序退出码
    if len(sys.argv) == 2:
        # 使用 resolve() 转为绝对路径，避免 Path("./bin") 规范化剥离前导 "./" 后在 $PATH 中触发 FileNotFoundError
        binary_path = Path(sys.argv[1]).resolve()
        if not binary_path.is_file():
            print(f"[!] 错误: 找不到目标文件 {binary_path}", file=sys.stderr)
            sys.exit(1)
        proc = subprocess.run(
            [str(binary_path)],
            input=f"{token}\n",
            text=True,
            capture_output=True,
            check=False,
        )
        print("[*] 目标程序标准输出:")
        print(proc.stdout.strip())
        print(f"[*] 退出码: {proc.returncode}")


if __name__ == "__main__":
    main()
```

运行求解脚本并直接喂给去符号版本的 `practice_crackme_stripped` 验收：

```text
$ python3 solve_practice_crackme.py ./practice_crackme_stripped
[*] 还原出的口令 (14 字节): RE_PLAYBOOK_04
[*] 目标程序标准输出:
=== Local RE Practice Target (L2 Demo) ===
Enter access token: [+] Access Granted! Practice target solved.
[*] 退出码: 0
```

> [!TIP]
> **逆向视角衔接：为什么一定要写 Python 求解脚本，而不是手算得出答案就收工？**
> 1. 当校验表从 14 字节变成 512 字节，或者换成多轮 Feistel / RC4 / 自定义流密码时，手算彻底失效；
> 2. 在阶段 5 的蓝队恶意软件分析工作中，分析师经常需要批量从数十个变种样本里自动提取并解密配置块（Malware Config Extractor）——你今天在刷题时用 Python 写 `recover_token()` 与 `struct.unpack()` 练出来的肌肉记忆，明天直接就是生产级蓝队分析工具的编写能力。

---

## 五、高效复盘体系与标准逆向 Writeup 笔记模板

逆向刷题领域有一句极其真实的经验之谈：**“盲目刷 100 道题只抄答案，不如精刷 30 道题每题写完复盘卡片。”** 原因很简单：人的工作记忆很快会忘掉具体某道题的偏移量，但复盘卡片会把“编译器优化模式”、“加密常量特征”和“卡壳归因”沉淀成你自己的个人逆向模式库。

### 5.1 可直接复制使用的标准逆向复盘卡片模板

建议在自己的本地笔记库（Obsidian / Git 私有或学习仓库）中，为每一道攻克的题目建立一篇如下格式的 Markdown 复盘卡片（为避免嵌套代码围栏冲突，下方以缩进引用块展示模板结构，复制时将模板内注释行替换为真实代码即可）：

> **# [平台名] 题目名称 — 逆向复盘卡片**
>
> - **来源平台**：picoCTF / pwn.college / crackmes.one（附官网题单链接）
> - **目标文件与指纹**：`sample_name` ｜ `SHA-256: <粘贴 sha256sum 结果>`
> - **二进制画像**：架构（x86-64 / x86）｜ 格式（ELF / PE）｜ Stripped（是/否）｜ 保护（PIE/NX/RELRO/Canary）
> - **耗时与通关等级**：实际用时 `XX 分钟` ｜ 通关方式（Patching / Serial Fishing / Keygenning）
>
> **1. 黄金初筛线索**
> - 关键导入函数：（如 `fgets`、`ptrace`、`IsDebuggerPresent`、`CryptDecrypt`）
> - 关键字符串与锚点偏移：（记录用于定位主逻辑的 XREF 起点）
>
> **2. 核心分析转折点（静态 + 动态）**
> - 静态阶段发现了什么控制流/数据结构？（附关键函数重命名对照表，如 `FUN_001011e9 -> verify_token`）
> - 动态调试在哪条指令下了断点？验证了哪项寄存器或内存假设？
>
> **3. 核心算法公式与自动化求解脚本**
> - 正向逻辑摘要：（用 2–3 行数学或伪代码总结）
> - 逆向脚本位置：`./solvers/solve_<target>.py`（确保三个月后重新运行仍能 100% 复现）
>
> **4. 卡点归因与同类型模式沉淀（最重要！）**
> - 本题最耗时的卡点是什么？（例如：未认出 `add eax, eax; add eax, edx` 是 `* 3`，或忘记无符号减法加 `& 0xFF`）
> - 以后遇到同类特征的第一反应是什么？
> - 安全工程视角反思：如果这是真实线上软件，该校验机制或内存操作存在什么安全隐患？应如何修复？

### 5.2 阶段 4 结业冲刺：4 周实战刷题节奏表

为了把整个阶段 4 的 55 篇知识真正转化为动手能力，建议用四周业余时间（每天 60–90 分钟）完成下面这份冲刺打卡计划：

| 周期 | 核心主线平台 | 建议任务量 | 重点训练与产出验收 |
| :--- | :--- | :--- | :--- |
| **第 1 周** | **picoCTF（picoGym）** | 10 道 Easy RE + 2 道 Easy Binary Exploitation | 跑通 `triage_target.sh`；熟练 Ghidra 变量重命名与交叉引用；产出 5 篇简明复盘卡片 |
| **第 2 周** | **pwn.college** | Reverse Engineering 模块前中段关卡 | 彻底告别肉眼硬算，全部改用 Python 脚本构造结构化输入并解析自定义数据格式 |
| **第 3 周** | **pwn.college + crackmes.one (Linux)** | 挑战 1 个自定义 VM/协议关卡 + 4 道 Linux 难度 1.0–2.0 Crackme | 至少独立完成 3 个完整的 **Keygen（注册机）** 脚本；熟练处理 Stripped PIE 样本下的 GDB 偏移断点 |
| **第 4 周** | **crackmes.one (Windows PE) + 综合收尾** | 4 道 Windows PE 难度 1.0–2.5 Crackme + 2 道 picoCTF Medium | 在隔离 Windows VM 中用 PE-bear + Ghidra + x64dbg 综合通关，打通 WinAPI 断点与基础反调试识别 |

> [!WARNING]
> **刷题期两大高频陷阱（请随时自查！）**
> 1. **警惕“Writeup 依赖症”**：刚打开 Ghidra 看到一堆 `param_1`、`uVar2` 觉得眼花，5 分钟就去搜现成题解。记住：**看不懂反编译伪代码时的第一动作永远是“重命名变量 + 修复类型 + 查常数含义”**，把 5 个变量名字改清楚，80% 的陌生感会瞬间消失。
> 2. **警惕“盲信反编译伪代码”**：Ghidra / IDA 的反编译器在面对非常规调用约定、手写汇编、结构体对齐或位段操作时，可能生成有偏差的伪代码。当你写的 Python 解密脚本总是差几个字节对不上时，**务必切回真实汇编指令窗口并用 GDB/x64dbg 单步核对寄存器实值**——机器执行的是汇编字节码，而不是反编译器猜出来的 C 代码！

### 5.3 迈入阶段 5（恶意软件分析与进阶专题）前的通关自检清单

当你能够自信勾选下面全部 5 项时，说明你已经圆满完成阶段 4 的全部能力跃迁，可以正式迈向阶段 5：

- [ ] 面对任意陌生的 Linux ELF 或 Windows PE，能够在 5 分钟内完成文件指纹、安全保护、导入函数与入口点初筛。
- [ ] 能够在剥离符号（Stripped）且开启 PIE 的二进制中，独立通过 `__libc_start_main` 或字符串交叉引用定位核心业务逻辑，并在 GDB / x64dbg 中准确下断。
- [ ] 能够看懂编译器常见的优化模式（如 `lea` / 加法乘法强度削弱、除常数转魔数乘法、循环展开），并借助 Ghidra 还原清晰的控制流与数据结构。
- [ ] 已经独立在 picoCTF、pwn.college 与 `crackmes.one` 上攻克至少 20 道合法靶场题，且亲手编写过至少 5 个不依赖手工修补的 Python 自动化求解 / Keygen 脚本。
- [ ] 已经养成严格的隔离虚拟机 + 快照回滚分析习惯，并沉淀了属于自己的结构化逆向 Writeup 笔记库。

---

## 课后动手小练习

### 练习 1：搭建并实测你的首个隔离初筛工作流

在你的 Linux 练习虚拟机中（建议在临时目录如 `/tmp/re_lab1` 内操作，练习完成后清理）：
1. 保存本文第三节的 `triage_target.sh` 并赋予可执行权限；
2. 将第四节的 `practice_crackme.c` 分别用 `-O0`（无优化）与 `-O2`（二级优化）编译并 `strip`，得到 `demo_o0` 和 `demo_o2`；
3. 对两个二进制分别运行 `triage_target.sh` 和 `objdump -d -M intel`，观察 `-O2` 优化是否把 `verify_token` 内联进了 `main` 函数，以及 `triage_target.sh` 能否同样准确识别两者的保护机制与导入函数。

<details>
<summary>点击查看参考答案与解析</summary>

1. **编译与对比命令**：
   ```bash
   mkdir -p /tmp/re_lab1 && cd /tmp/re_lab1
   # 假设已在此目录准备好 practice_crackme.c 与 triage_target.sh
   chmod +x triage_target.sh
   gcc -O0 -o demo_o0 practice_crackme.c && strip demo_o0
   gcc -O2 -o demo_o2 practice_crackme.c && strip demo_o2
   ./triage_target.sh ./demo_o0
   ./triage_target.sh ./demo_o2
   ```
2. **核心观察结论**：
   - **安全保护与基础导入线索保持一致**：两者的 PIE、NX、Full RELRO、Canary 与关键提示字符串均完全可被 `triage_target.sh` 捕获；
   - **关键函数内联（Inlining）现象**：因为 `verify_token` 被声明为 `static` 且仅被 `main` 调用一次，在 `-O2` 下 GCC 通常会直接将其**内联展开到 `main` 中**（不再出现 `call verify_token`），同时将 `0x37 + i * 3` 与循环计数合并为更紧凑的寄存器递增指令。
   - **实战启示**：在刷 `crackmes.one` 的 Release 编译样本时，经常会发现“找不到独立的 check 函数”，别慌张——它大概率被编译器内联进了 `main` 或消息处理回调里，直接从成功/失败提示字符串反向追踪基本块即可定位！

</details>

---

### 练习 2：链式状态机校验算法逆向与 Python Keygen 编写

假设你在分析一道 L2 难度的合法 Crackme 时，通过 Ghidra 反编译与 GDB 动态核验，将核心校验函数还原为如下 C 伪代码（输入为 8 字节 ASCII 口令）：

```c
// 从 .rodata 提取的 8 字节密文表
static const uint8_t target[8] = {
    0x16, 0x75, 0xc7, 0x9b, 0xe7, 0xb5, 0x83, 0xb5
};

int check_serial(const char *input) {
    if (strlen(input) != 8) return 0;
    uint8_t state = 0x55;
    for (int i = 0; i < 8; i++) {
        uint8_t enc = (uint8_t)input[i] ^ state;
        if (enc != target[i]) return 0;
        // 注意：状态递推使用的是本轮密文字节 enc！
        state = (uint8_t)((enc + 0x11) & 0xFF);
    }
    return 1;
}
```

请思考：
1. 这种“下一字节加密依赖上一字节结果”的链式结构（类似简化版 CFB/CBC 反馈思想）该如何逆推明文？
2. 请编写一段完整的 Python 3 脚本还原这 8 字节明文口令，并写出运行结果。

<details>
<summary>点击查看参考答案与解析</summary>

1. **逆向推导关键点**：
   - 在第 `i` 轮校验通过的条件下，必然满足 `enc == target[i]`；
   - 因此第 `i` 轮的明文字节就是 `plain[i] = target[i] ^ state`（异或自反）；
   - **易错避坑点**：一定要在算出当前 `plain[i]` **之后**，再用本轮的**密文字节 `target[i]`**（而不是明文 `plain[i]`）去更新下一轮状态 `state = (target[i] + 0x11) & 0xFF`！

2. **完整 Python 3 求解脚本**：
   ```python
   #!/usr/bin/env python3
   """练习 2：链式状态机校验逆向求解脚本"""

   TARGET = [0x16, 0x75, 0xC7, 0x9B, 0xE7, 0xB5, 0x83, 0xB5]


   def solve_chain(target_bytes: list[int]) -> str:
       state = 0x55
       recovered = bytearray()
       for enc_byte in target_bytes:
           # 用当前状态解出本轮明文字节
           plain_byte = enc_byte ^ state
           recovered.append(plain_byte)
           # 按正向完全相同的递推规则，用本轮密文字节更新状态
           state = (enc_byte + 0x11) & 0xFF
       return recovered.decode("ascii")


   if __name__ == "__main__":
       result = solve_chain(TARGET)
       print(f"[+] 还原出的 8 字节口令: {result}")
   ```

3. **实测运行输出**：
   ```text
   [+] 还原出的 8 字节口令: CRACKME!
   ```

</details>

---

### 练习 3：从逆向视角反思软件安全工程（客户端校验 vs. 服务端鉴权）

在 `crackmes.one` 练习中，即便作者把本地校验函数写得再复杂（多层异或、自定义虚拟机、甚至加上反调试检查），逆向分析者最终依然能通过 Patching、Serial Fishing 或 Keygenning 还原逻辑。请结合软件安全与蓝队防御视角回答：
1. 为什么把授权/权限判断完全放在客户端本地二进制中在架构上存在本质局限？
2. 如果你是一名负责设计正规商业软件授权系统或游戏核心逻辑的安全架构师，应当采取哪些纵深防御与架构原则来保障核心资产安全？

<details>
<summary>点击查看参考答案与解析</summary>

1. **客户端完全受控于终端用户的本质规律**：
   - 一旦二进制程序被分发到用户本地设备上执行，攻击者或分析者就拥有对本地 CPU、内存、操作系统内核和网络栈的完全控制权。只要客户端本地决定“是否放行”，无论是复杂算法、混淆还是反调试，本质上都只是**提高逆向的时间与人力成本（Defense-in-Depth / 延缓分析）**，而无法提供密码学意义上的绝对信任。
2. **正规软件安全架构的纵深防御原则**：
   - **信任边界移至服务端（Server-Side Authority）**：所有涉及计费、权限判定、敏感数据访问与核心状态结算的逻辑，必须由受控后端服务器校验并签发短期有效令牌（如非对称签名 JWT / 服务端会话），客户端仅作为展示与输入采集层。
   - **非对称密码验证替代对称硬编码**：对于确需离线核验的授权证书（License），应采用公钥验签机制（如 Ed25519 / RSA 签名校验），客户端只存放公钥、绝不包含私钥——即便逆向者完全读懂校验代码，也无法脱离私钥凭空伪造合法签名（即从密码学上阻断 Keygenning）。
   - **默认启用现代编译器与系统缓解措施**：开启 PIE/ASLR、NX/DEP、Stack Canary、Full RELRO 与 CFI（控制流完整性），并配合最小权限运行、代码签名与异常行为监控，防止二进制内存破坏与供应链篡改。

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：本课起点（[查看通关向导](../../LEARNING-PATH.md)） ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一站：[5.1 恶意软件分析 & 脱壳](../../stage-05-specializations/01-malware-analysis/01-oalabs-setup-and-ida/01-reverse-engineering-lab-setup.md)

> [!TIP]
> **🧭 🏆 恭喜完成前 4 阶段全部主线！现在请按兴趣从【阶段 5 六大细分方向】中择一深挖（切忌贪多全开）：**
>
> - **5.1 恶意软件分析 & 脱壳**：[从搭建隔离分析室与 IDA Free 入门开始](../../stage-05-specializations/01-malware-analysis/01-oalabs-setup-and-ida/01-reverse-engineering-lab-setup.md)
> - **5.2 多平台现代样本（Linux/Android/Frida）**：[从 BPFDoor Linux 样本与 Android Banker 起步](../../stage-05-specializations/02-multiplatform-malware/01-lauriewired-linux-malware/01-linux-backdoor-deep-dive-part-1.md)
> - **5.3 现代 C++ 逆向与 Z3/angr 符号执行**：[从 C++ 对象布局与虚表识别起步](../../stage-05-specializations/03-cpp-and-symbolic/01-ost2-re3011-cpp/01-re3011-00-01-about-the-class.md)
> - **5.4 二进制漏洞挖掘（Pwn）**：[从 pwn.college Program Security 起步（可搭配回看 LiveOverflow #21–#59）](../../stage-05-specializations/04-binary-exploitation-pwn/01-pwncollege-program-security/01-video-program-security-memory-corruption-tips.md)
> - **5.5 硬件与嵌入式固件逆向**：[从嵌入式串口/固件提取与 Game Boy 起步](../../stage-05-specializations/05-hardware-and-firmware/01-stacksmashing-embedded-iot/01-iot-security-backdooring-a-smart-camera-by-creating-a-mali.md)
> - **5.6 Windows 底层与游戏逆向**：[从内存扫描入门与 Windows Internals 起步](../../stage-05-specializations/06-windows-and-game-hacking/01-gh-game-hacking-100/01-game-hacking-100-tutorial-series-introduction.md)

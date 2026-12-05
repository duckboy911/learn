# 英文逆向工程（Reverse Engineering）中文自学教材库

> 面向零基础学习者的英文逆向工程系统化中文教材库，专为 **GitHub 直接阅读** 排版优化。
> 覆盖 **阶段 0 – 阶段 5 全主线**（含 ARM 汇编选修与阶段 5 全部 6 个细分方向）以及 **Web / JavaScript 逆向补充支线**，共计 **602 篇** 独立教材课节。

> [!TIP]
> **全库编写进度**：**602 / 602** 篇已完成（点击下方任意阶段进入课表；完整逐课检索请查看 [全量课表总索引 `SYLLABUS.md`](./SYLLABUS.md)）。
>
> **精选代表课快速直达**：
> - 阶段 0（Python / 内存基础）：[CS50P Lecture 0：函数与变量](./stage-00-foundations/01-cs50p/02-cs50p-lecture-0-functions-variables.md) ｜ [CS50x Lecture 4：内存与指针](./stage-00-foundations/02-cs50x-core/04-lecture-4-memory-and-pointers.md)
> - 阶段 1–2（C 与汇编核心）：[C 指针、堆内存与大小端](./stage-01-c-language/01-brocode-c/12-memory-addresses-and-pointers.md) ｜ [OST2 x86-64 寄存器约定](./stage-02-assembly/01-ost2-arch1001-x86-64/04-register-conventions-architecture-1001-x86-64-assembly.md)
> - 阶段 3–4（工具闭环与 Windows 过渡）：[Ghidra 破解第一个 Crackme](./stage-03-re-mindset-and-tools/02-stacksmashing-ghidra-quickstart/01-ghidra-quickstart-solving-simple-crackme.md) ｜ [Windows PE 文件格式与 IAT](./stage-04-static-dynamic-practice/05-windows-pe-and-x64dbg-bridge/01-pe-file-format-headers-sections-iat.md)
> - 阶段 5 & Web 支线：[IDA Free EXE 逐步分析](./stage-05-specializations/01-malware-analysis/01-oalabs-setup-and-ida/02-ida-free-step-by-step-exe-analysis.md) ｜ [Chrome DevTools Sources 断点与追参](./branch-web-js-re/02-chrome-devtools-debugging/02-sources-panel-breakpoints-and-callstack.md)

---

## 学习路线总览

```mermaid
flowchart TD
    S0["阶段 0：Python + CS通识 + Linux (CS50P / CS50x / Linux Luminarium)"]
    S1["阶段 1：C 语言指针与内存 (Bro Code C)"]
    S2["阶段 2：汇编入门 (OST2 x86-64 + LaurieWired ARM)"]
    S3["阶段 3：逆向思维 + 核心工具 (LiveOverflow / Ghidra / GDB)"]
    S4["阶段 4：静态/动态分析 + 刷题 (pwn.college RE / PicoCTF / OST)"]
    S5["阶段 5：六大细分方向进阶 (恶意软件 / 多平台 / C++与符号执行 / Pwn / 硬件 / 游戏)"]
    WEB["补充支线：Web / JS 逆向 (Bro Code JS / DevTools / PortSwigger / 混淆JS)"]

    S0 --> S1 --> S2 --> S3 --> S4 --> S5
    S0 --> WEB
```

---

## 全阶段进度与导航

| 状态 | 阶段目录 | 建议周期 | 包含课程 | 完成进度 |
| :---: | :--- | :---: | :---: | :---: |
| ✅ | [阶段 0：通用打底——Python、计算机通识与 Linux](./stage-00-foundations/README.md) | 第 1–8 周 | 3 门 | **35 / 35** |
| ✅ | [阶段 1：C 语言基础（指针与内存）](./stage-01-c-language/README.md) | 第 9–12 周 | 1 门 | **15 / 15** |
| ✅ | [阶段 2：汇编入门（x86-64 主线 & ARM 选修）](./stage-02-assembly/README.md) | 第 13–18 周 | 2 门 | **80 / 80** |
| ✅ | [阶段 3：建立逆向思维 + 核心免费工具（Ghidra / GDB）](./stage-03-re-mindset-and-tools/README.md) | 第 19–24 周 | 5 门 | **78 / 78** |
| ✅ | [阶段 4：系统化静态/动态分析 + Windows PE/x64dbg 过渡 + 刷题通关](./stage-04-static-dynamic-practice/README.md) | 第 7–9 个月 | 6 门 | **55 / 55** |
| ✅ | [阶段 5：细分方向进阶（6 大方向全深度展开）](./stage-05-specializations/README.md) | 第 9 个月以后 | 22 门 | **278 / 278** |
| ✅ | [补充支线：Web / JavaScript 逆向方向](./branch-web-js-re/README.md) | 完成阶段 0 后随时切入 | 5 门 | **61 / 61** |
| **合计** | **[查看全量 602 篇逐课索引 (`SYLLABUS.md`)](./SYLLABUS.md)** | — | **44 门** | **602 / 602** |

---

## 教材编写约定与阅读指南

1. **自学教材级详稿**：每篇文档设计为“即使不硬啃原版英文视频，也能直接读懂并动手复现”，包含核心原理、ASCII/Mermaid 图解、逐行中文注释的代码/汇编/命令示例，以及折叠答案的课后小练习。
2. **中英术语并重**：中文讲解为主，所有逆向与底层核心术语均保留英文原词并在每课提供**英文术语对照表**，方便无缝衔接 Ghidra、GDB、x64dbg 与原版文档。
3. **逆向视角衔接**：即便在阶段 0（Python）和阶段 1（C 语言），每课也会通过 `> [!TIP]` 点明该知识点在后续反编译与二进制分析中的真实呈现形式。
4. **严谨度与溯源原则**：
   - 所有播放列表与单集均严格对齐真实视频标题、时长、直达链接与官方讲义；
   - 对于无公开逐帧文字稿的个别实战分析单集，会在文首诚实标注，并围绕该集真实主题与核心技术使用**可复现等价示例**写透，绝不编造虚假地址或屏幕输出。
5. **命名规范**：所有文件夹与 `.md` 文件采用 URL 友好的英文编号路径（避免 GitHub 链接出现中文百分号编码），每一级目录均配有全中文 `README.md` 导航页。

---

## 合法边界与安全声明

> [!WARNING]
> 本教材库仅用于合法的计算机科学教育、二进制程序理解与授权安全研究。请仅在**自己编写的程序、开源软件、公开教学样本及授权靶场**（如 picoCTF、pwn.college、crackmes.one、PortSwigger Web Security Academy）中进行实操；分析恶意软件样本时务必在断网隔离的虚拟机（VirtualBox / VMware）环境中操作。

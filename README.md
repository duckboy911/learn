# 英文逆向工程（Reverse Engineering）中文自学教材库

> 面向零基础学习者的英文逆向工程系统化中文教材库，覆盖 **阶段 0 – 阶段 5 全主线**（含 ARM 汇编与 6 大专精方向）及 **Web / JavaScript 逆向支线**，共计 **44 门课、602 篇**自学教材级详稿（已全部完稿）。

> [!TIP]
> **不知道从哪里开始？直接按下面 3 个入口走：**
> 1. 🚀 **零基础立刻开读第 1 课**：[阶段 0 · 第 1 课：Python 入门导论与环境搭建](./stage-00-foundations/01-cs50p/01-cs50p-introduction.md)
> 2. 🧭 **先看“看完这个再看这个”通关向导**：[LEARNING-PATH.md（完整 Step 1 → Step 16 顺序与分叉路标）](./LEARNING-PATH.md)
> 3. 🌐 **在线电子书模式阅读（强烈推荐）**：[打开 Docsify 阅读站](https://duckboy911.github.io/learn/)（自带固定左侧折叠中文顺序目录、全文搜索与一键翻页）

---

## 一眼看懂学习路线（先走主线 0 → 4，再 6 选 1）

```mermaid
flowchart TD
    S0["阶段 0：Python + CS通识 + Linux (35 课)"]
    S1["阶段 1：C 语言指针与堆内存 (15 课)"]
    S2["阶段 2：x86-64 主线 & ARM 选修汇编 (80 课)"]
    S3["阶段 3：逆向思维 + Ghidra / GDB 工具闭环 (78 课)"]
    S4["阶段 4：静动态分析 + Windows PE / x64dbg 过渡 (55 课)"]
    S5["阶段 5：六大细分方向中心 (按兴趣 6 选 1)"]
    WEB["补充支线：Web / JS 逆向方向 (61 课)"]

    S0 --> S1 --> S2 --> S3 --> S4 --> S5
    S0 --> WEB
```

---

## 按阶段进入（推荐顺序：阶段 0 → 1 → 2 → 3 → 4 → 5）

| 顺序 | 阶段目录 | 建议周期 | 课数 | 一句话目标 | 直接从第 1 课开读 |
| :---: | :--- | :---: | :---: | :--- | :---: |
| **0** | [阶段 0：通用打底（Python / CS 通识 / Linux）](./stage-00-foundations/README.md) | 第 1–8 周 | 35 篇 | 写基础脚本、懂二进制内存、熟 Linux 终端 | [🚀 第 1 课](./stage-00-foundations/01-cs50p/01-cs50p-introduction.md) |
| **1** | [阶段 1：C 语言基础（指针与堆内存）](./stage-01-c-language/README.md) | 第 9–12 周 | 15 篇 | 吃透指针、结构体、位运算与堆/栈布局 | [🚀 第 1 课](./stage-01-c-language/01-brocode-c/01-env-setup-and-compilation.md) |
| **2** | [阶段 2：汇编入门（x86-64 主线 & ARM 选修）](./stage-02-assembly/README.md) | 第 13–18 周 | 80 篇 | 看得懂反汇编指令、栈帧与函数传参 | [🚀 第 1 课](./stage-02-assembly/01-ost2-arch1001-x86-64/01-why-learn-assembly-architecture-1001-x86-64-assembly.md) |
| **3** | [阶段 3：逆向思维 + Ghidra / GDB 工具闭环](./stage-03-re-mindset-and-tools/README.md) | 第 19–24 周 | 78 篇 | 独立用 Ghidra 反编译并用 GDB 动态绕过 | [🚀 第 1 课](./stage-03-re-mindset-and-tools/01-liveoverflow-binary-exploitation/01-liveoverflow-channel-introduction-and-backstory-bin-0x00.md) |
| **4** | [阶段 4：系统化分析 + Windows PE/x64dbg 过渡](./stage-04-static-dynamic-practice/README.md) | 第 7–9 个月 | 55 篇 | 跨向独立解 CTF 题并补齐 Windows PE/x64dbg | [🚀 第 1 课](./stage-04-static-dynamic-practice/01-pwncollege-reverse-engineering/01-pwn-college-reverse-engineering-introduction.md) |
| **5** | [阶段 5：六大细分方向中心（按兴趣 6 选 1）](./stage-05-specializations/README.md) | 第 9 个月起 | 278 篇 | 恶意软件 / 多平台 / C++ / Pwn / 硬件 / 游戏 | [🧭 选方向](./stage-05-specializations/README.md) |
| **支线** | [补充支线：Web / JavaScript 逆向方向](./track-web-js-re/README.md) | 阶段 0 后切入 | 61 篇 | JS 基础 → F12 抓包断点 → 混淆 JS → PortSwigger | [🚀 第 1 课](./track-web-js-re/01-brocode-javascript/01-js-basics-variables-and-types.md) |

> 📋 需要按关键词 `Ctrl+F` 检索全库 602 篇？请打开 [全量课表总索引 `SYLLABUS.md`](./SYLLABUS.md)。

---

## 本教材库的阅读设计

1. **无缝“看完再看”导航**：每篇顶部有面包屑定位条，底部有全中文“上一课 / 下一课”按钮；每学完一门课或遇到分叉路口，文末自动给出 **🧭 下一步看什么** 路标卡片，不用自己猜下一篇该点哪。
2. **防劝退编排**：阶段 3 明确将 LiveOverflow 拆为 **01–20 启蒙必修** 与 **21–59 阶段 4 后拓展**；阶段 5.1 先学基础与脱壳技巧再进大型样本库；Web 支线先拆混淆 JS 再按“客户端/接口 vs 服务端渗透”分层刷 PortSwigger。
3. **自学教材级详稿**：每课均含学习目标、中英术语对照表、Mermaid/ASCII 图解、逐行注释可运行代码、`[!TIP]` 逆向视角衔接、`[!WARNING]` 避坑指南与 `<details>` 折叠答案练习。

---

## 合法边界与安全声明

> [!WARNING]
> 本教材库仅用于合法的计算机科学教育、二进制程序理解与授权安全研究。请仅在**自己编写的程序、开源软件、公开教学样本及授权靶场**（如 picoCTF、pwn.college、crackmes.one、PortSwigger Web Security Academy）中进行实操；分析恶意软件样本时务必在断网隔离的虚拟机（VirtualBox / VMware）环境中操作。

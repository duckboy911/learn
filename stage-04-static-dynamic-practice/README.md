# 阶段 4：系统化静态/动态分析 + Windows PE/x64dbg 过渡 + 刷题通关

> 📍 [返回首页](../README.md) ｜ [🧭 通关向导](../LEARNING-PATH.md) ｜ **建议周期**：第 7–9 个月 ｜ **共 55 篇**

> [!NOTE]
> **本阶段目标**：从“跟着视频看懂”真正跨越到“独立分析陌生二进制程序”，并补齐 Windows PE 格式、WinAPI 与 x64dbg 动态调试，平滑衔接阶段 5。

## 推荐学习顺序（按编号从上到下学）

| 顺序 | 标签 | 课程目录 | 篇数 | 核心收获 | 看完去哪？ | 入口 |
| :---: | :---: | :--- | :---: | :--- | :--- | :---: |
| 1 | `必修` | [4.1 系统化逆向分析（pwn.college RE）](./01-pwncollege-reverse-engineering/README.md) | 6 课 | 从“看懂视频”跨向“独立拆陌生 ELF” | → 学完进入 4.2 PicoCTF RE | [开读](./01-pwncollege-reverse-engineering/01-pwn-college-reverse-engineering-introduction.md) |
| 2 | `必修` | [4.2 CTF 逆向实战入门（PicoCTF RE）](./02-john-hammond-picoctf-re/README.md) | 10 课 | 10 道新手友好真题建立解题手感 | → 学完进入 4.3 PicoCTF BinExp | [开读](./02-john-hammond-picoctf-re/01-punctuation-on-the-command-line-picoctf-2022-09-file-run2.md) |
| 3 | `必修` | [4.3 二进制安全实战（PicoCTF BinExp）](./03-john-hammond-picoctf-binexp/README.md) | 10 课 | 10 道内存安全真题打通静动态联动 | → 优先去 4.5 Windows PE/x64dbg（可选补 4.4 OST 2013） | [开读](./03-john-hammond-picoctf-binexp/01-picoctf-2022-01-welcome-and-basic-file-exploit.md) |
| 4 | `补充` | [4.4 经典软件逆向方法论（OST 2013）](./04-ost-intro-re-software/README.md) | 24 课 | 32 位 x86 经典拆解思维补充 | → 可选补充后进入 4.5 Windows PE/x64dbg | [开读](./04-ost-intro-re-software/01-2013-day1-p1-intro-to-reing-software-what-is-reverse-engin.md) |
| 5 | `必修` | [4.5 Windows PE / WinAPI / x64dbg 过渡](./05-windows-pe-and-x64dbg-bridge/README.md) | 4 课 | 衔接阶段 5 恶意软件与游戏逆向的必经桥梁 | → 学完看 4.6 靶场刷题手册，随后进入阶段 5 | [开读](./05-windows-pe-and-x64dbg-bridge/01-pe-file-format-headers-sections-iat.md) |
| 6 | `指南` | [4.6 合法公开靶场刷题手册](./06-practice-platforms-guide/README.md) | 1 课 | picoCTF / pwn.college / crackmes.one 闯关攻略 | → 主线 0–4 通关！前往阶段 5 六选一 | [开读](./06-practice-platforms-guide/01-practice-platforms-playbook.md) |

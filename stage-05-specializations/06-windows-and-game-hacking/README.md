# 5.6 Windows 底层与游戏逆向

> 📍 [返回首页](../../README.md) ｜ [🧭 通关向导](../../LEARNING-PATH.md) ｜ [阶段 5 六大方向](../README.md) ｜ **共 51 篇**

> [!NOTE]
> **本方向聚焦**：内存扫描入门 → Windows 内核机制 → 引擎逆向 → 模块加载与检测

## 推荐学习顺序（按编号由浅入深）

| 顺序 | 标签 | 专题课程 | 篇数 | 核心收获 | 看完去哪？ | 入口 |
| :---: | :---: | :--- | :---: | :--- | :--- | :---: |
| 1 | `5.6 必修` | [5.6.1 游戏内存分析入门（GH 100）](./01-gh-game-hacking-100/README.md) | 9 课 | 内存扫描、数值类型与多级指针链 | → 先去 5.6.2 补 Windows 底层机制 | [开读](./01-gh-game-hacking-100/01-game-hacking-100-tutorial-series-introduction.md) |
| 2 | `5.6 必修` | [5.6.2 Windows 系统底层机制（Windows Internals）](./03-gh-windows-internals/README.md) | 11 课 | 进程/线程、虚存页表、PE 与调用约定 | → 进入 5.6.3 引擎与封包逆向 | [开读](./03-gh-windows-internals/01-windows-internals-processes-and-threads-explained.md) |
| 3 | `5.6 必修` | [5.6.3 引擎与网络封包逆向（GH RE）](./02-gh-reverse-engineering/README.md) | 10 课 | IDA/ReClass/RTTI 与封包函数定位 | → 进入 5.6.4 模块加载与注入检测 | [开读](./02-gh-reverse-engineering/01-ida-pro-and-reclass-tutorial-reverse-engineering-no-recoil.md) |
| 4 | `5.6 进阶` | [5.6.4 Windows 模块加载、注入与检测机制](./04-gh-dll-injection/README.md) | 10 课 | Loader/Manual Map/Hook 与 EDR/反作弊检测 | → 进入 5.6.5 Windows 漏洞与缓解 | [开读](./04-gh-dll-injection/01-dll-injection-methods-explained.md) |
| 5 | `5.6 进阶` | [5.6.5 Windows 二进制漏洞与缓解机制](./05-gh-binary-exploit-dev/README.md) | 11 课 | SEH、DEP/ASLR/CFG 与内存安全防护 | → 方向通关！ | [开读](./05-gh-binary-exploit-dev/01-binary-exploit-development-tutorial-simple-buffer-overflow.md) |

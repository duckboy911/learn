# 阶段 3：建立逆向思维 + 核心免费工具（Ghidra / GDB）

> 📍 [返回首页](../README.md) ｜ [🧭 通关向导](../LEARNING-PATH.md) ｜ **建议周期**：第 19–24 周 ｜ **共 78 篇**

> [!NOTE]
> **本阶段目标**：学会从零分析陌生可执行文件，打通静态反编译（Ghidra）与动态调试（GDB）的完整分析闭环。

> [!IMPORTANT]
> **阶段 3 防劝退学习顺序**：请先看 **LiveOverflow 第 01–20 课**建立二进制直觉，然后立刻跳到 **3.2 Ghidra 第一战 → 3.3 LaurieWired → 3.4 OST2 Ghidra → 3.5 OST2 GDB**；LiveOverflow 的 **第 21–59 课**涉及堆利用与内核越狱，请留到学完阶段 4 后再回来拓展！

## 推荐学习顺序（按编号从上到下学）

| 顺序 | 标签 | 课程目录 | 篇数 | 核心收获 | 看完去哪？ | 入口 |
| :---: | :---: | :--- | :---: | :--- | :--- | :---: |
| 1 | `必修+进阶` | [3.1 逆向思维启蒙与进阶（LiveOverflow）](./01-liveoverflow-binary-exploitation/README.md) | 59 课 | 第 01–20 课必修启蒙；第 21–59 课阶段 4 后拓展 | ⚠️ **先看第 01–20 课**，然后立即跳去 3.2 Ghidra；第 21–59 课留到阶段 4 后拓展 | [开读](./01-liveoverflow-binary-exploitation/01-liveoverflow-channel-introduction-and-backstory-bin-0x00.md) |
| 2 | `必修` | [3.2 Ghidra 第一战：破解首个 Crackme](./02-stacksmashing-ghidra-quickstart/README.md) | 1 课 | 零汇编压力上手反编译器与 Patch | → 学完进入 3.3 LaurieWired | [开读](./02-stacksmashing-ghidra-quickstart/01-ghidra-quickstart-solving-simple-crackme.md) |
| 3 | `必修` | [3.3 逆向方法论与 Ghidra 脚本（LaurieWired）](./03-lauriewired-re-and-ghidra/README.md) | 4 课 | 建立跨平台逆向框架与脚本提速 | → 学完进入 3.4 OST2 Ghidra | [开读](./03-lauriewired-re-and-ghidra/01-reverse-engineering-101.md) |
| 4 | `必修` | [3.4 Ghidra 系统课（OST2 Dbg1102）](./04-ost2-dbg1102-ghidra/README.md) | 5 课 | 系统掌握静态反编译与图形调试联动 | → 学完进入 3.5 OST2 GDB | [开读](./04-ost2-dbg1102-ghidra/01-installation-and-setup.md) |
| 5 | `必修` | [3.5 GDB 动态调试系统课（OST2 Dbg1012）](./05-ost2-dbg1012-gdb/README.md) | 9 课 | 打通 Linux 断点、内存修改与 pwndbg | → 阶段 3 毕业，进入阶段 4 | [开读](./05-ost2-dbg1012-gdb/01-create-test-executable.md) |

# 3.5 OST2 系统课 — Debuggers 1012: Introductory GDB

> 所属阶段：[阶段 3：建立逆向思维 + 核心免费工具（Ghidra / GDB）](../README.md) ｜ [返回仓库总览](../../README.md)

- **原视频/课程入口**：<https://p.ost2.fyi/courses/course-v1:OpenSecurityTraining2+Dbg1012_IntroGDB+2024_v1/about>
- **当前编写进度**：**9 / 9** 篇已完成

## 课节目录

| # | 课节标题 | 时长/范围 | 文档状态 | 原课程直达 |
| :---: | :--- | :---: | :--- | :---: |
| 01 | 模块 1：编译带调试符号与无符号测试可执行文件<br><sub>OST2 Dbg1012 — Module 1: Create Test Executable</sub> | OST2 官网课程模块 | ✅ [阅读正文](./01-create-test-executable.md) | [原课程/视频](https://p.ost2.fyi/courses/course-v1:OpenSecurityTraining2+Dbg1012_IntroGDB+2024_v1/about) |
| 02 | 模块 2：将二进制文件加载进 GDB 与基础启动参数<br><sub>OST2 Dbg1012 — Module 2: Loading Binaries into GDB</sub> | OST2 官网课程模块 | ✅ [阅读正文](./02-loading-binaries.md) | [原课程/视频](https://p.ost2.fyi/courses/course-v1:OpenSecurityTraining2+Dbg1012_IntroGDB+2024_v1/about) |
| 03 | 模块 3：启动（run/start）、暂停、继续与重启调试会话<br><sub>OST2 Dbg1012 — Module 3: Starting, Stopping, Restarting Binaries</sub> | OST2 官网课程模块 | ✅ [阅读正文](./03-starting-stopping-restarting.md) | [原课程/视频](https://p.ost2.fyi/courses/course-v1:OpenSecurityTraining2+Dbg1012_IntroGDB+2024_v1/about) |
| 04 | 模块 4：软件断点、条件断点、硬件监视点（watchpoint）与断点管理<br><sub>OST2 Dbg1012 — Module 4: Working with Breakpoints & Watchpoints</sub> | OST2 官网课程模块 | ✅ [阅读正文](./04-working-with-breakpoints.md) | [原课程/视频](https://p.ost2.fyi/courses/course-v1:OpenSecurityTraining2+Dbg1012_IntroGDB+2024_v1/about) |
| 05 | 模块 5：检查与修改寄存器（info reg / set）及内存（x 命令全解）<br><sub>OST2 Dbg1012 — Module 5: Examining & Modifying Registers and Memory</sub> | OST2 官网课程模块 | ✅ [阅读正文](./05-examining-modifying-registers-memory.md) | [原课程/视频](https://p.ost2.fyi/courses/course-v1:OpenSecurityTraining2+Dbg1012_IntroGDB+2024_v1/about) |
| 06 | 模块 6：汇编级单步调试（si / ni / finish）、反汇编视图与栈回溯<br><sub>OST2 Dbg1012 — Module 6: Stepping Through Assembly (si / ni / finish)</sub> | OST2 官网课程模块 | ✅ [阅读正文](./06-stepping-through-assembly.md) | [原课程/视频](https://p.ost2.fyi/courses/course-v1:OpenSecurityTraining2+Dbg1012_IntroGDB+2024_v1/about) |
| 07 | 模块 7：附加（attach）正在运行的用户态进程与权限配置<br><sub>OST2 Dbg1012 — Module 7: Attaching to Running Userspace Processes</sub> | OST2 官网课程模块 | ✅ [阅读正文](./07-attaching-running-processes.md) | [原课程/视频](https://p.ost2.fyi/courses/course-v1:OpenSecurityTraining2+Dbg1012_IntroGDB+2024_v1/about) |
| 08 | 模块 8：GDB 实用技巧、.gdbinit 配置与 pwndbg 逆向插件上手<br><sub>OST2 Dbg1012 — Module 8: GDB Misc, .gdbinit & pwndbg Enhancement</sub> | OST2 官网课程模块 | ✅ [阅读正文](./08-gdb-misc-tips-and-pwndbg.md) | [原课程/视频](https://p.ost2.fyi/courses/course-v1:OpenSecurityTraining2+Dbg1012_IntroGDB+2024_v1/about) |
| 09 | 模块 9：综合自测与用 GDB 改寄存器/跳转绕过密码校验实战<br><sub>OST2 Dbg1012 — Module 9: Course Assessment & Bypassing Check via GDB</sub> | OST2 官网课程模块 | ✅ [阅读正文](./09-course-assessment-and-crackme-lab.md) | [原课程/视频](https://p.ost2.fyi/courses/course-v1:OpenSecurityTraining2+Dbg1012_IntroGDB+2024_v1/about) |

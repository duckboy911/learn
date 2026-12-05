# 5.3.2 符号执行与自动化逆向（Z3 / angr）

> 📍 [返回首页](../../../README.md) ｜ [🧭 通关向导](../../../LEARNING-PATH.md) ｜ [所属阶段](../../README.md) ｜ 标签：`5.3 必修` ｜ **共 22 课**

- **本课定位**：用 SAT/SMT 与符号执行自动解复杂约束
- **原视频/课程入口**：<https://www.youtube.com/playlist?list=PLUFkSN0XLZ-mNJiNoZJfw2_-83lhwi5rK>

## 课节目录（共 22 课，按顺序阅读）

| # | 课节（点击直接阅读） | 时长/范围 | 原课程直达 |
| :---: | :--- | :---: | :---: |
| 01 | [课程导论：符号执行与自动化逆向全景入门](./01-re3201-01-intro.md) | 2:43 | [原课程](https://www.youtube.com/watch?v=yeRJ1WLHrd0&list=PLUFkSN0XLZ-mNJiNoZJfw2_-83lhwi5rK&index=1) |
| 02 | [约束编程与布尔可满足性基础：从条件分支到 SAT 建模](./02-re3201-02-sat-01-constraint.md) | 9:58 | [原课程](https://www.youtube.com/watch?v=oG8UsTAVq7g&list=PLUFkSN0XLZ-mNJiNoZJfw2_-83lhwi5rK&index=2) |
| 03 | [从 SAT 到 SMT：可满足性模理论与逆向分析中的背景理论](./03-re3201-02-sat-02-theory.md) | 2:08 | [原课程](https://www.youtube.com/watch?v=9r7riSwG2sA&list=PLUFkSN0XLZ-mNJiNoZJfw2_-83lhwi5rK&index=3) |
| 04 | [SMT-LIB 2 语言实战：用 `.smt2` 脚本手写逆向约束并驱动求解器](./04-re3201-02-sat-03-smt2.md) | 18:33 | [原课程](https://www.youtube.com/watch?v=YRTaoX4a53o&list=PLUFkSN0XLZ-mNJiNoZJfw2_-83lhwi5rK&index=4) |
| 05 | [使用 Z3Py 编写自动化约束求解脚本](./05-re3201-02-sat-04-z3py.md) | 17:31 | [原课程](https://www.youtube.com/watch?v=89yjbwSkWbk&list=PLUFkSN0XLZ-mNJiNoZJfw2_-83lhwi5rK&index=5) |
| 06 | [互异约束与多解枚举实战：Distinct 与阻塞子句深度解析](./06-re3201-02-sat-05-distinct.md) | 2:10 | [原课程](https://www.youtube.com/watch?v=n9CZJkvNamQ&list=PLUFkSN0XLZ-mNJiNoZJfw2_-83lhwi5rK&index=6) |
| 07 | [从抽象语法树到符号表达式：理解 angr 与 Claripy 的 AST 机制](./07-re3201-03-angr-01-ast.md) | 4:56 | [原课程](https://www.youtube.com/watch?v=jQ_s1CIh8ik&list=PLUFkSN0XLZ-mNJiNoZJfw2_-83lhwi5rK&index=7) |
| 08 | [初识 angr 二进制分析框架：架构全景与首次符号执行实战](./08-re3201-03-angr-02-intro.md) | 2:31 | [原课程](https://www.youtube.com/watch?v=VNvBC4WKsNY&list=PLUFkSN0XLZ-mNJiNoZJfw2_-83lhwi5rK&index=8) |
| 09 | [angr 首次实战：端到端二进制符号执行求解全流程](./09-re3201-03-angr-03-ex07.md) | 14:30 | [原课程](https://www.youtube.com/watch?v=2u_vECnPZzk&list=PLUFkSN0XLZ-mNJiNoZJfw2_-83lhwi5rK&index=9) |
| 10 | [angr 进阶实战：命令行参数符号化、多解提取与状态调试](./10-re3201-03-angr-04-ex08.md) | 3:54 | [原课程](https://www.youtube.com/watch?v=e-3cCnKuio0&list=PLUFkSN0XLZ-mNJiNoZJfw2_-83lhwi5rK&index=10) |
| 11 | [angr 控制流图自动恢复与静态分析实战：CFGFast、CFGEmulated 与…](./11-re3201-03-angr-05-cfg.md) | 10:02 | [原课程](https://www.youtube.com/watch?v=gYjmtJQLxjs&list=PLUFkSN0XLZ-mNJiNoZJfw2_-83lhwi5rK&index=11) |
| 12 | [“零手动逆向”的符号求解范式：无硬编码地址探索、标准输出谓词与黑盒边界](./12-re3201-03-angr-06-no-rev.md) | 5:52 | [原课程](https://www.youtube.com/watch?v=3SvhT1LeLBo&list=PLUFkSN0XLZ-mNJiNoZJfw2_-83lhwi5rK&index=12) |
| 13 | [符号内存核心原理导论：从寄存器建模到 SimMemory 与具象化策略](./13-re3201-04-symmem-01-intro.md) | 5:52 | [原课程](https://www.youtube.com/watch?v=5QANDbEAeCk&list=PLUFkSN0XLZ-mNJiNoZJfw2_-83lhwi5rK&index=13) |
| 14 | [符号内存实战拆解：复杂二进制校验与状态注入全流程](./14-re3201-04-symmem-02-moon.md) | 24:22 | [原课程](https://www.youtube.com/watch?v=hmrAnKyvicg&list=PLUFkSN0XLZ-mNJiNoZJfw2_-83lhwi5rK&index=14) |
| 15 | [angr Hook 机制与 SimProcedure 深度解析：拦截、跳过与自定义函…](./15-re3201-04-symmem-03-hooks.md) | 3:17 | [原课程](https://www.youtube.com/watch?v=NTusnaYx0iM&list=PLUFkSN0XLZ-mNJiNoZJfw2_-83lhwi5rK&index=15) |
| 16 | [Binary Bomb 实战（一）：用 angr blank_state 自动化拆解…](./16-re3201-05-bomb-01-phase01.md) | 9:06 | [原课程](https://www.youtube.com/watch?v=3_qft_DeNFM&list=PLUFkSN0XLZ-mNJiNoZJfw2_-83lhwi5rK&index=16) |
| 17 | [拆弹实战 02：符号化整数数组与跳过格式化解析](./17-re3201-05-bomb-02-phase02.md) | 13:56 | [原课程](https://www.youtube.com/watch?v=YgAHYLy6GS8&list=PLUFkSN0XLZ-mNJiNoZJfw2_-83lhwi5rK&index=17) |
| 18 | [拆弹实战 03：Switch 跳转表、多路径分叉与多解枚举](./18-re3201-05-bomb-03-phase03.md) | 8:12 | [原课程](https://www.youtube.com/watch?v=-zpsmss4NhU&list=PLUFkSN0XLZ-mNJiNoZJfw2_-83lhwi5rK&index=18) |
| 19 | [拆弹实战 04：递归函数求解、路径爆炸边界与调用深度控制](./19-re3201-05-bomb-04-phase04.md) | 8:20 | [原课程](https://www.youtube.com/watch?v=aPO-24jSCZk&list=PLUFkSN0XLZ-mNJiNoZJfw2_-83lhwi5rK&index=19) |
| 20 | [拆弹实战 05：查表变换、符号内存读与可打印字符约束](./20-re3201-05-bomb-05-phase05.md) | 9:15 | [原课程](https://www.youtube.com/watch?v=_y5bAAse71o&list=PLUFkSN0XLZ-mNJiNoZJfw2_-83lhwi5rK&index=20) |
| 21 | [拆弹实战 06：全排列约束、单向链表原地重排与符号指针求解](./21-re3201-05-bomb-06-phase06.md) | 11:45 | [原课程](https://www.youtube.com/watch?v=HMymv3fnsTo&list=PLUFkSN0XLZ-mNJiNoZJfw2_-83lhwi5rK&index=21) |
| 22 | [课程收官与工程进阶：符号执行全景复盘、选型决策框架与实战路线图](./22-re3201-06-congratz.md) | 1:55 | [原课程](https://www.youtube.com/watch?v=iAFUCDJrxp4&list=PLUFkSN0XLZ-mNJiNoZJfw2_-83lhwi5rK&index=22) |

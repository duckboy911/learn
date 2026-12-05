# 5.3.2 OST2 — RE3201: 符号执行与自动化逆向（Z3 / angr）

> 所属阶段：[阶段 5：细分方向进阶（6 大方向全深度展开）](../../README.md) ｜ [返回仓库总览](../../../README.md)

- **原视频/课程入口**：<https://www.youtube.com/playlist?list=PLUFkSN0XLZ-mNJiNoZJfw2_-83lhwi5rK>
- **当前编写进度**：**0 / 22** 篇已完成

## 课节目录

| # | 课节标题 | 时长/范围 | 文档状态 | 原课程直达 |
| :---: | :--- | :---: | :--- | :---: |
| 01 | RE3201 01 Intro | 2:43 | ⏳ 待撰写 (`01-re3201-01-intro.md`) | [原课程/视频](https://www.youtube.com/watch?v=yeRJ1WLHrd0&list=PLUFkSN0XLZ-mNJiNoZJfw2_-83lhwi5rK&index=1) |
| 02 | RE3201 02 SAT 01 Constraint | 9:58 | ⏳ 待撰写 (`02-re3201-02-sat-01-constraint.md`) | [原课程/视频](https://www.youtube.com/watch?v=oG8UsTAVq7g&list=PLUFkSN0XLZ-mNJiNoZJfw2_-83lhwi5rK&index=2) |
| 03 | RE3201 02 SAT 02 Theory | 2:08 | ⏳ 待撰写 (`03-re3201-02-sat-02-theory.md`) | [原课程/视频](https://www.youtube.com/watch?v=9r7riSwG2sA&list=PLUFkSN0XLZ-mNJiNoZJfw2_-83lhwi5rK&index=3) |
| 04 | RE3201 02 SAT 03 SMT2 | 18:33 | ⏳ 待撰写 (`04-re3201-02-sat-03-smt2.md`) | [原课程/视频](https://www.youtube.com/watch?v=YRTaoX4a53o&list=PLUFkSN0XLZ-mNJiNoZJfw2_-83lhwi5rK&index=4) |
| 05 | RE3201 02 SAT 04 z3Py | 17:31 | ⏳ 待撰写 (`05-re3201-02-sat-04-z3py.md`) | [原课程/视频](https://www.youtube.com/watch?v=89yjbwSkWbk&list=PLUFkSN0XLZ-mNJiNoZJfw2_-83lhwi5rK&index=5) |
| 06 | RE3201 02 SAT 05 Distinct | 2:10 | ⏳ 待撰写 (`06-re3201-02-sat-05-distinct.md`) | [原课程/视频](https://www.youtube.com/watch?v=n9CZJkvNamQ&list=PLUFkSN0XLZ-mNJiNoZJfw2_-83lhwi5rK&index=6) |
| 07 | RE3201 03 angr 01 AST | 4:56 | ⏳ 待撰写 (`07-re3201-03-angr-01-ast.md`) | [原课程/视频](https://www.youtube.com/watch?v=jQ_s1CIh8ik&list=PLUFkSN0XLZ-mNJiNoZJfw2_-83lhwi5rK&index=7) |
| 08 | RE3201 03 angr 02 intro | 2:31 | ⏳ 待撰写 (`08-re3201-03-angr-02-intro.md`) | [原课程/视频](https://www.youtube.com/watch?v=VNvBC4WKsNY&list=PLUFkSN0XLZ-mNJiNoZJfw2_-83lhwi5rK&index=8) |
| 09 | RE3201 03 angr 03 EX07 | 14:30 | ⏳ 待撰写 (`09-re3201-03-angr-03-ex07.md`) | [原课程/视频](https://www.youtube.com/watch?v=2u_vECnPZzk&list=PLUFkSN0XLZ-mNJiNoZJfw2_-83lhwi5rK&index=9) |
| 10 | RE3201 03 angr 04 EX08 | 3:54 | ⏳ 待撰写 (`10-re3201-03-angr-04-ex08.md`) | [原课程/视频](https://www.youtube.com/watch?v=e-3cCnKuio0&list=PLUFkSN0XLZ-mNJiNoZJfw2_-83lhwi5rK&index=10) |
| 11 | RE3201 03 angr 05 CFG | 10:02 | ⏳ 待撰写 (`11-re3201-03-angr-05-cfg.md`) | [原课程/视频](https://www.youtube.com/watch?v=gYjmtJQLxjs&list=PLUFkSN0XLZ-mNJiNoZJfw2_-83lhwi5rK&index=11) |
| 12 | RE3201 03 angr 06 No Rev | 5:52 | ⏳ 待撰写 (`12-re3201-03-angr-06-no-rev.md`) | [原课程/视频](https://www.youtube.com/watch?v=3SvhT1LeLBo&list=PLUFkSN0XLZ-mNJiNoZJfw2_-83lhwi5rK&index=12) |
| 13 | RE3201 04 SymMem 01 intro | 5:52 | ⏳ 待撰写 (`13-re3201-04-symmem-01-intro.md`) | [原课程/视频](https://www.youtube.com/watch?v=5QANDbEAeCk&list=PLUFkSN0XLZ-mNJiNoZJfw2_-83lhwi5rK&index=13) |
| 14 | RE3201 04 SymMem 02 moon | 24:22 | ⏳ 待撰写 (`14-re3201-04-symmem-02-moon.md`) | [原课程/视频](https://www.youtube.com/watch?v=hmrAnKyvicg&list=PLUFkSN0XLZ-mNJiNoZJfw2_-83lhwi5rK&index=14) |
| 15 | RE3201 04 SymMem 03 hooks | 3:17 | ⏳ 待撰写 (`15-re3201-04-symmem-03-hooks.md`) | [原课程/视频](https://www.youtube.com/watch?v=NTusnaYx0iM&list=PLUFkSN0XLZ-mNJiNoZJfw2_-83lhwi5rK&index=15) |
| 16 | RE3201 05 bomb 01 phase01 | 9:06 | ⏳ 待撰写 (`16-re3201-05-bomb-01-phase01.md`) | [原课程/视频](https://www.youtube.com/watch?v=3_qft_DeNFM&list=PLUFkSN0XLZ-mNJiNoZJfw2_-83lhwi5rK&index=16) |
| 17 | RE3201 05 bomb 02 phase02 | 13:56 | ⏳ 待撰写 (`17-re3201-05-bomb-02-phase02.md`) | [原课程/视频](https://www.youtube.com/watch?v=YgAHYLy6GS8&list=PLUFkSN0XLZ-mNJiNoZJfw2_-83lhwi5rK&index=17) |
| 18 | RE3201 05 bomb 03 phase03 | 8:12 | ⏳ 待撰写 (`18-re3201-05-bomb-03-phase03.md`) | [原课程/视频](https://www.youtube.com/watch?v=-zpsmss4NhU&list=PLUFkSN0XLZ-mNJiNoZJfw2_-83lhwi5rK&index=18) |
| 19 | RE3201 05 bomb 04 phase04 | 8:20 | ⏳ 待撰写 (`19-re3201-05-bomb-04-phase04.md`) | [原课程/视频](https://www.youtube.com/watch?v=aPO-24jSCZk&list=PLUFkSN0XLZ-mNJiNoZJfw2_-83lhwi5rK&index=19) |
| 20 | RE3201 05 bomb 05 phase05 | 9:15 | ⏳ 待撰写 (`20-re3201-05-bomb-05-phase05.md`) | [原课程/视频](https://www.youtube.com/watch?v=_y5bAAse71o&list=PLUFkSN0XLZ-mNJiNoZJfw2_-83lhwi5rK&index=20) |
| 21 | RE3201 05 bomb 06 phase06 | 11:45 | ⏳ 待撰写 (`21-re3201-05-bomb-06-phase06.md`) | [原课程/视频](https://www.youtube.com/watch?v=HMymv3fnsTo&list=PLUFkSN0XLZ-mNJiNoZJfw2_-83lhwi5rK&index=21) |
| 22 | RE3201 06 Congratz | 1:55 | ⏳ 待撰写 (`22-re3201-06-congratz.md`) | [原课程/视频](https://www.youtube.com/watch?v=iAFUCDJrxp4&list=PLUFkSN0XLZ-mNJiNoZJfw2_-83lhwi5rK&index=22) |

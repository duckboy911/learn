# 2.1 x86-64 汇编主课（OST2 Arch1001）

> 📍 [返回首页](../../README.md) ｜ [🧭 通关向导](../../LEARNING-PATH.md) ｜ [所属阶段](../README.md) ｜ 标签：`必修` ｜ **共 69 课**

- **本课定位**：看懂 Intel 汇编、寄存器、栈帧与调用约定
- **原视频/课程入口**：<https://www.youtube.com/playlist?list=PLUFkSN0XLZ-m9B0DhHjkXd8foIMuZO1Gd>
- **官网/配套资源**：<https://ost2.fyi/Arch1001>

## 课节目录（共 69 课，按顺序阅读）

| # | 课节（点击直接阅读） | 时长/范围 | 原课程直达 |
| :---: | :--- | :---: | :---: |
| 01 | [为什么要学习汇编语言？](./01-why-learn-assembly-architecture-1001-x86-64-assembly.md) | 5:48 | [原课程](https://www.youtube.com/watch?v=9r169a3bun0&list=PLUFkSN0XLZ-m9B0DhHjkXd8foIMuZO1Gd&index=1) |
| 02 | [课程导论——架构基础、字节序、语法流派与双平台学习指南](./02-class-introduction-architecture-1001-x86-64-assembly.md) | 11:27 | [原课程](https://www.youtube.com/watch?v=11KJYHCwcrE&list=PLUFkSN0XLZ-m9B0DhHjkXd8foIMuZO1Gd&index=2) |
| 03 | [x86-64 通用寄存器详解](./03-x86-64-general-purpose-registers-architecture-1001-x86-64.md) | 6:24 | [原课程](https://www.youtube.com/watch?v=XvJzR3eb0b4&list=PLUFkSN0XLZ-m9B0DhHjkXd8foIMuZO1Gd&index=3) |
| 04 | [寄存器使用约定与 ABI 契约](./04-register-conventions-architecture-1001-x86-64-assembly.md) | 1:56 | [原课程](https://www.youtube.com/watch?v=iZbPmQJXqL8&list=PLUFkSN0XLZ-m9B0DhHjkXd8foIMuZO1Gd&index=4) |
| 05 | [你的第一条汇编指令](./05-your-first-assembly-instruction-no-operation-nop-architect.md) | 2:55 | [原课程](https://www.youtube.com/watch?v=MSW_GP-lcKA&list=PLUFkSN0XLZ-m9B0DhHjkXd8foIMuZO1Gd&index=5) |
| 06 | [程序运行的骨架——栈（The Stack）](./06-the-stack-architecture-1001-x86-64-assembly.md) | 5:19 | [原课程](https://www.youtube.com/watch?v=uklonOb49DA&list=PLUFkSN0XLZ-m9B0DhHjkXd8foIMuZO1Gd&index=6) |
| 07 | [新指令解析：PUSH 与 POP 入栈出栈机制](./07-new-instructions-push-and-pop-architecture-1001-x86-64-ass.md) | 10:45 | [原课程](https://www.youtube.com/watch?v=Ii2RT19ljI4&list=PLUFkSN0XLZ-m9B0DhHjkXd8foIMuZO1Gd&index=7) |
| 08 | [新指令解析：MOV、ADD、SUB 与函数调用 CALL、RET](./08-new-instructions-add-sub-call-ret-mov-architecture-1001-x8.md) | 7:44 | [原课程](https://www.youtube.com/watch?v=ZoK_-b-njRU&list=PLUFkSN0XLZ-m9B0DhHjkXd8foIMuZO1Gd&index=8) |
| 09 | [在幻灯片中逐指令单步推演代码](./09-single-stepping-through-the-code-in-slides-architecture-10.md) | 9:20 | [原课程](https://www.youtube.com/watch?v=L6WixCEGpqM&list=PLUFkSN0XLZ-m9B0DhHjkXd8foIMuZO1Gd&index=9) |
| 10 | [在 Visual Studio 中单步调试汇编代码](./10-stepping-through-the-code-in-visual-studio-architecture-10.md) | 5:15 | [原课程](https://www.youtube.com/watch?v=9HVMHILirus&list=PLUFkSN0XLZ-m9B0DhHjkXd8foIMuZO1Gd&index=10) |
| 11 | [局部变量导学与 `SingleLocalVariable.c` 实操任务](./11-local-variables-singlelocalvariable-c-intro-architecture-1.md) | 1:22 | [原课程](https://www.youtube.com/watch?v=I4esp6c9ZIo&list=PLUFkSN0XLZ-m9B0DhHjkXd8foIMuZO1Gd&index=11) |
| 12 | [`SingleLocalVariable.c` 逐行精讲与栈帧生命周期剖析](./12-local-variables-singlelocalvariable-c-explanation-architec.md) | 5:21 | [原课程](https://www.youtube.com/watch?v=-3rqzNP1QjQ&list=PLUFkSN0XLZ-m9B0DhHjkXd8foIMuZO1Gd&index=12) |
| 13 | [局部变量悬疑清单 #3 揭秘（上）：为什么 4 字节 `int` 要分配 24 字节…](./13-local-variables-mystery-listery-3-solved-part-1-architectu.md) | 2:43 | [原课程](https://www.youtube.com/watch?v=02Z0RFl-4x8&list=PLUFkSN0XLZ-m9B0DhHjkXd8foIMuZO1Gd&index=13) |
| 14 | [局部变量悬疑清单 #3 揭秘（下）：混合类型自然对齐、栈空洞与多变量栈帧布局](./14-local-variables-mystery-listery-3-solved-part-2-architectu.md) | 4:55 | [原课程](https://www.youtube.com/watch?v=DFZESrn-Ftw&list=PLUFkSN0XLZ-m9B0DhHjkXd8foIMuZO1Gd&index=14) |
| 15 | [局部变量谜团破解（三）：多类型栈槽对齐、宽位寄存器与双 ABI 栈帧实测](./15-local-variables-mystery-listery-3-solved-part-3-architectu.md) | 1:21 | [原课程](https://www.youtube.com/watch?v=qQveKauUblM&list=PLUFkSN0XLZ-m9B0DhHjkXd8foIMuZO1Gd&index=15) |
| 16 | [局部变量谜团终极收官：栈帧拆解公式、栈残留机制、优化与栈保护](./16-local-variables-mystery-listery-3-solved-part-4-architectu.md) | 0:46 | [原课程](https://www.youtube.com/watch?v=2XGsx5bLCOg&list=PLUFkSN0XLZ-m9B0DhHjkXd8foIMuZO1Gd&index=16) |
| 17 | [局部数组导学与核心指令群——SIB 寻址、IMUL、MOVSX/MOVZX 与宽度扩展](./17-local-variables-arraylocalvariable-c-intro-architecture-10.md) | 23:13 | [原课程](https://www.youtube.com/watch?v=94KXS3RkGQU&list=PLUFkSN0XLZ-m9B0DhHjkXd8foIMuZO1Gd&index=17) |
| 18 | [ArrayLocalVariable.c 逐行反汇编详解](./18-local-variables-arraylocalvariable-c-explanation-architect.md) | 4:31 | [原课程](https://www.youtube.com/watch?v=aB91YCzR6AY&list=PLUFkSN0XLZ-m9B0DhHjkXd8foIMuZO1Gd&index=18) |
| 19 | [结构体局部变量导入与内存布局预测](./19-local-variables-structlocalvariable-c-intro-architecture-1.md) | 0:48 | [原课程](https://www.youtube.com/watch?v=pUKOXw98v1g&list=PLUFkSN0XLZ-m9B0DhHjkXd8foIMuZO1Gd&index=19) |
| 20 | [结构体局部变量的汇编逐行拆解与栈帧演变](./20-local-variables-structlocalvariable-c-explanation-architec.md) | 1:03 | [原课程](https://www.youtube.com/watch?v=VUxdpbBZo8M&list=PLUFkSN0XLZ-m9B0DhHjkXd8foIMuZO1Gd&index=20) |
| 21 | [结构体局部变量的进阶拆解——栈重排禁忌、编译器优化差异与按值返回](./21-local-variables-structlocalvariable-c-explanation-2-archit.md) | 2:05 | [原课程](https://www.youtube.com/watch?v=WNm82kO_P3E&list=PLUFkSN0XLZ-m9B0DhHjkXd8foIMuZO1Gd&index=21) |
| 22 | [函数参数传递入门与双平台 ABI 预演](./22-function-parameters-pass1parameter-c-intro-architecture-10.md) | 0:23 | [原课程](https://www.youtube.com/watch?v=I5vp9Y1MzNY&list=PLUFkSN0XLZ-m9B0DhHjkXd8foIMuZO1Gd&index=22) |
| 23 | [单参数函数调用的汇编逐行拆解与双 ABI 对照](./23-function-parameters-pass1parameter-c-explanation-architect.md) | 1:22 | [原课程](https://www.youtube.com/watch?v=E8-XRHgyhAk&list=PLUFkSN0XLZ-m9B0DhHjkXd8foIMuZO1Gd&index=23) |
| 24 | [多参数溢出导入与双 ABI 栈传参预测](./24-function-parameters-toomanyparameters-c-intro-architecture.md) | 0:20 | [原课程](https://www.youtube.com/watch?v=2rlbSf2SmEw&list=PLUFkSN0XLZ-m9B0DhHjkXd8foIMuZO1Gd&index=24) |
| 25 | [TooManyParameters.c 逐行反汇编详解](./25-function-parameters-toomanyparameters-c-explanation-archit.md) | 3:00 | [原课程](https://www.youtube.com/watch?v=tp9ZQDJ-raw&list=PLUFkSN0XLZ-m9B0DhHjkXd8foIMuZO1Gd&index=25) |
| 26 | [函数参数悬疑清单 #2 终极破案](./26-function-parameters-mystery-listery-2-solved-architecture.md) | 1:24 | [原课程](https://www.youtube.com/watch?v=hUpUf1dsue0&list=PLUFkSN0XLZ-m9B0DhHjkXd8foIMuZO1Gd&index=26) |
| 27 | [函数调用约定全景剖析](./27-function-parameters-callingconventions-architecture-1001-x.md) | 8:58 | [原课程](https://www.youtube.com/watch?v=A-Djy0TLI9c&list=PLUFkSN0XLZ-m9B0DhHjkXd8foIMuZO1Gd&index=27) |
| 28 | [32 位 x86 调用约定（上）——栈传参机制、`cdecl` 与 `stdcall…](./28-function-parameters-32-bit-calling-conventions-part-1-arch.md) | 2:59 | [原课程](https://www.youtube.com/watch?v=6Ej_iYigaXk&list=PLUFkSN0XLZ-m9B0DhHjkXd8foIMuZO1Gd&index=28) |
| 29 | [32 位调用约定深度解析（下）：`stdcall`、`fastcall`、`this…](./29-function-parameters-32-bit-calling-conventions-part-2-arch.md) | 11:17 | [原课程](https://www.youtube.com/watch?v=ExyTGPNwtb8&list=PLUFkSN0XLZ-m9B0DhHjkXd8foIMuZO1Gd&index=29) |
| 30 | [悬疑清单 #1 终极揭秘：为什么空 `main()` 也要 `sub rsp, 28…](./30-function-parameters-mystery-listery-1-solved-architecture.md) | 5:50 | [原课程](https://www.youtube.com/watch?v=CNRlNjCP2Qk&list=PLUFkSN0XLZ-m9B0DhHjkXd8foIMuZO1Gd&index=30) |
| 31 | [函数参数实战与 `LEA` “特殊算术”导入](./31-function-parameters-specialmaths-c-intro-architecture-1001.md) | 4:38 | [原课程](https://www.youtube.com/watch?v=c-9zsYNbQew&list=PLUFkSN0XLZ-m9B0DhHjkXd8foIMuZO1Gd&index=31) |
| 32 | [`SpecialMaths.c` 逐行汇编拆解与 `LEA` 硬件行为实证](./32-function-parameters-specialmaths-c-explanation-architectur.md) | 4:23 | [原课程](https://www.youtube.com/watch?v=ONS92qTEKa8&list=PLUFkSN0XLZ-m9B0DhHjkXd8foIMuZO1Gd&index=32) |
| 33 | [控制流与无条件跳转导入](./33-control-flow-gotoexample-c-intro-architecture-1001-x86-64.md) | 4:06 | [原课程](https://www.youtube.com/watch?v=vs79zD6YonQ&list=PLUFkSN0XLZ-m9B0DhHjkXd8foIMuZO1Gd&index=33) |
| 34 | [无条件跳转汇编逐行拆解与机器码精讲](./34-control-flow-gotoexample-c-explanation-architecture-1001-x.md) | 0:32 | [原课程](https://www.youtube.com/watch?v=Awx5sf1msTY&list=PLUFkSN0XLZ-m9B0DhHjkXd8foIMuZO1Gd&index=34) |
| 35 | [条件控制流入门——`RFLAGS`、`CMP`、`Jcc` 与 `IfExample…](./35-control-flow-ifexample-c-intro-architecture-1001-x86-64-as.md) | 10:32 | [原课程](https://www.youtube.com/watch?v=ilcIdRxjArM&list=PLUFkSN0XLZ-m9B0DhHjkXd8foIMuZO1Gd&index=35) |
| 36 | [`IfExample.c` 逐行精讲——条件反转、CFG 控制流图与分支劫持实战](./36-control-flow-ifexample-c-explanation-architecture-1001-x86.md) | 1:58 | [原课程](https://www.youtube.com/watch?v=mqepQ7t1zLw&list=PLUFkSN0XLZ-m9B0DhHjkXd8foIMuZO1Gd&index=36) |
| 37 | [无符号条件分支与有符号/无符号跳转指令辨析](./37-control-flow-ifexample2-c-architecture-1001-x86-64-assembl.md) | 2:43 | [原课程](https://www.youtube.com/watch?v=4LXI0xmTuv4&list=PLUFkSN0XLZ-m9B0DhHjkXd8foIMuZO1Gd&index=37) |
| 38 | [Switch 多路分支、命令行传参与编译器跳转表机制](./38-control-flow-switchexample-c-architecture-1001-x86-64-asse.md) | 0:52 | [原课程](https://www.youtube.com/watch?v=iVYRKrTXg54&list=PLUFkSN0XLZ-m9B0DhHjkXd8foIMuZO1Gd&index=38) |
| 39 | [布尔逻辑模块导入与 AND/OR/XOR/NOT 核心指令](./39-boolean-logic-booleanbecause-c-intro-architecture-1001-x86.md) | 4:17 | [原课程](https://www.youtube.com/watch?v=G9FW9jsY7Lw&list=PLUFkSN0XLZ-m9B0DhHjkXd8foIMuZO1Gd&index=39) |
| 40 | [BooleanBecause.c 逐行反汇编拆解与编译器布尔惯用法](./40-boolean-logic-booleanbecause-c-explanation-architecture-10.md) | 0:45 | [原课程](https://www.youtube.com/watch?v=s1tsLtNv3D8&list=PLUFkSN0XLZ-m9B0DhHjkXd8foIMuZO1Gd&index=40) |
| 41 | [ForLoopNoRet.c 导学、INC/DEC 指令与 for 循环汇编范式](./41-boolean-logic-forloopnoret-c-intro-architecture-1001-x86-6.md) | 2:11 | [原课程](https://www.youtube.com/watch?v=bmJ9kd4HBEU&list=PLUFkSN0XLZ-m9B0DhHjkXd8foIMuZO1Gd&index=41) |
| 42 | [ForLoopNoRet.c 逐行反汇编拆解、GDB 迭代追踪与双平台循环对比](./42-boolean-logic-forloopnoret-c-explanation-architecture-1001.md) | 1:17 | [原课程](https://www.youtube.com/watch?v=M8lHe-8aX28&list=PLUFkSN0XLZ-m9B0DhHjkXd8foIMuZO1Gd&index=42) |
| 43 | [位掩码原理与 TEST 指令导学](./43-boolean-logic-bitmaskexample-c-intro-architecture-1001-x86.md) | 1:42 | [原课程](https://www.youtube.com/watch?v=GdPGDaTuPaE&list=PLUFkSN0XLZ-m9B0DhHjkXd8foIMuZO1Gd&index=43) |
| 44 | [BitmaskExample.c 逐行反汇编拆解与 TEST 实战惯用法](./44-boolean-logic-bitmaskexample-c-explanation-architecture-10.md) | 2:40 | [原课程](https://www.youtube.com/watch?v=J7o_KUn1XFI&list=PLUFkSN0XLZ-m9B0DhHjkXd8foIMuZO1Gd&index=44) |
| 45 | [位移模块导入与 SHL/SHR 逻辑位移核心指令](./45-bit-shifting-shiftexample1-c-intro-architecture-1001-x86-6.md) | 3:16 | [原课程](https://www.youtube.com/watch?v=sLd4FD-xEH0&list=PLUFkSN0XLZ-m9B0DhHjkXd8foIMuZO1Gd&index=45) |
| 46 | [ShiftExample1.c 逐行反汇编拆解与位移编译器惯用法](./46-bit-shifting-shiftexample1-c-explanation-architecture-1001.md) | 0:24 | [原课程](https://www.youtube.com/watch?v=14w-KbZ10vk&list=PLUFkSN0XLZ-m9B0DhHjkXd8foIMuZO1Gd&index=46) |
| 47 | [无符号位移与 2 的幂次乘除优化](./47-bit-shifting-shiftexample2unsigned-c-intro-architecture-10.md) | 1:26 | [原课程](https://www.youtube.com/watch?v=YGYmmI7f0A0&list=PLUFkSN0XLZ-m9B0DhHjkXd8foIMuZO1Gd&index=47) |
| 48 | [有符号算术右移 SAR、符号扩展 CDQ 与负数除法偏置原理](./48-bit-shifting-shiftexample3signed-c-intro-architecture-1001.md) | 5:19 | [原课程](https://www.youtube.com/watch?v=OlZPgGDzBw8&list=PLUFkSN0XLZ-m9B0DhHjkXd8foIMuZO1Gd&index=48) |
| 49 | [ShiftExample3Signed.c 逐行反汇编拆解与有符号 2 的幂除法偏置修正](./49-bit-shifting-shiftexample3signed-c-explanation-architectur.md) | 1:07 | [原课程](https://www.youtube.com/watch?v=OTfW-VKcrr8&list=PLUFkSN0XLZ-m9B0DhHjkXd8foIMuZO1Gd&index=49) |
| 50 | [乘除法模块导入与 IMUL/MUL/IDIV/DIV 指令全景](./50-multiplication-and-division-muldivexample1-c-intro-archite.md) | 3:57 | [原课程](https://www.youtube.com/watch?v=AAMC5-jk8gg&list=PLUFkSN0XLZ-m9B0DhHjkXd8foIMuZO1Gd&index=50) |
| 51 | [MulDivExample1.c 逐行反汇编详解与乘除优化揭秘](./51-multiplication-and-division-muldivexample1-c-explanation-a.md) | 0:28 | [原课程](https://www.youtube.com/watch?v=dQcdrmMosGo&list=PLUFkSN0XLZ-m9B0DhHjkXd8foIMuZO1Gd&index=51) |
| 52 | [CISC 特色指令之 REP STOS 与 ArrayLocalVariable2.…](./52-cool-instructions-rep-stos-arraylocalvariable2-c-intro-arc.md) | 3:41 | [原课程](https://www.youtube.com/watch?v=W33kNdh9gxY&list=PLUFkSN0XLZ-m9B0DhHjkXd8foIMuZO1Gd&index=52) |
| 53 | [ArrayLocalVariable2.c 逐行反汇编详解](./53-cool-instructions-rep-stos-arraylocalvariable2-c-explanati.md) | 1:57 | [原课程](https://www.youtube.com/watch?v=MMa0XQskDRQ&list=PLUFkSN0XLZ-m9B0DhHjkXd8foIMuZO1Gd&index=53) |
| 54 | [ThereWillBe0xb100d.c 导入——编译器“隐式刷栈”、0xCCCCC…](./54-cool-instructions-rep-stos-therewillbe0xb100d-c-intro-arch.md) | 0:52 | [原课程](https://www.youtube.com/watch?v=LB9KWk8iqUk&list=PLUFkSN0XLZ-m9B0DhHjkXd8foIMuZO1Gd&index=54) |
| 55 | [ThereWillBe0xb100d.c 拆解（一）—— REP STOS 栈初始化…](./55-cool-instructions-rep-stos-therewillbe0xb100d-c-explanatio.md) | 0:25 | [原课程](https://www.youtube.com/watch?v=i8yc1oAphLw&list=PLUFkSN0XLZ-m9B0DhHjkXd8foIMuZO1Gd&index=55) |
| 56 | [ThereWillBe0xb100d.c 拆解（二）—— 栈帧布局、跨 ABI 寄存…](./56-cool-instructions-rep-stos-therewillbe0xb100d-c-explanatio.md) | 1:12 | [原课程](https://www.youtube.com/watch?v=KtErjFkCtp4&list=PLUFkSN0XLZ-m9B0DhHjkXd8foIMuZO1Gd&index=56) |
| 57 | [REP MOVS 串传送指令详解与 Journey2memcpy.c 导学](./57-cool-instructions-rep-movs-journey2memcpy-c-intro-architec.md) | 2:11 | [原课程](https://www.youtube.com/watch?v=a613Ur_o960&list=PLUFkSN0XLZ-m9B0DhHjkXd8foIMuZO1Gd&index=57) |
| 58 | [Journey2memcpy.c 深度拆解（上）：穿越跳板深入 memcpy 追踪…](./58-cool-instructions-rep-movs-journey2memcpy-c-explanation-1.md) | 21:39 | [原课程](https://www.youtube.com/watch?v=nB56398L8X8&list=PLUFkSN0XLZ-m9B0DhHjkXd8foIMuZO1Gd&index=58) |
| 59 | [炫酷指令 `REP MOVS` 深度收束——`Journey2memcpy.c` 进…](./59-cool-instructions-rep-movs-journey2memcpy-c-explanation-2.md) | 8:02 | [原课程](https://www.youtube.com/watch?v=I3Xjb0L-SHA&list=PLUFkSN0XLZ-m9B0DhHjkXd8foIMuZO1Gd&index=59) |
| 60 | [授人以渔——手把手精读 Intel 软件开发者手册（Read The Fun (In…](./60-read-the-fun-intel-software-development-manual-architectur.md) | 36:31 | [原课程](https://www.youtube.com/watch?v=M9nonbu7tHA&list=PLUFkSN0XLZ-m9B0DhHjkXd8foIMuZO1Gd&index=60) |
| 61 | [从“读汇编”迈向“写汇编”——手写 x86-64 汇编导论与工具链全景](./61-writing-assembly-intro-architecture-1001-x86-64-assembly.md) | 4:35 | [原课程](https://www.youtube.com/watch?v=KGlZPLVggq4&list=PLUFkSN0XLZ-m9B0DhHjkXd8foIMuZO1Gd&index=61) |
| 62 | [在 Visual Studio 中编写 x64 汇编（上）](./62-writing-assembly-in-visual-studio-part-1-architecture-1001.md) | 3:39 | [原课程](https://www.youtube.com/watch?v=bLLYgPnds98&list=PLUFkSN0XLZ-m9B0DhHjkXd8foIMuZO1Gd&index=62) |
| 63 | [在 Visual Studio 中手写 x86-64 汇编（中）](./63-writing-assembly-in-visual-studio-part-2-architecture-1001.md) | 2:45 | [原课程](https://www.youtube.com/watch?v=8BuVHnr96sU&list=PLUFkSN0XLZ-m9B0DhHjkXd8foIMuZO1Gd&index=63) |
| 64 | [在 Visual Studio 中手写 x86-64 汇编（下）](./64-writing-assembly-in-visual-studio-part-3-architecture-1001.md) | 1:41 | [原课程](https://www.youtube.com/watch?v=byhL_z0zp74&list=PLUFkSN0XLZ-m9B0DhHjkXd8foIMuZO1Gd&index=64) |
| 65 | [逆向终极试炼场——CMU Binary Bomb Lab 拆弹实验室全览与实战导引](./65-cmu-binary-bomb-lab-intro-architecture-1001-x86-64-assembl.md) | 6:29 | [原课程](https://www.youtube.com/watch?v=AD2Aw9PH_Ik&list=PLUFkSN0XLZ-m9B0DhHjkXd8foIMuZO1Gd&index=65) |
| 66 | [WinDbg 实战拆解第一关——Phase 1 汇编精读、内存提密与控制流劫持](./66-cmu-binary-bomb-lab-phase-1-example-in-windbg-architecture.md) | 17:30 | [原课程](https://www.youtube.com/watch?v=9FeZENeg3GE&list=PLUFkSN0XLZ-m9B0DhHjkXd8foIMuZO1Gd&index=66) |
| 67 | [CMU 二进制炸弹实验复盘——六阶段拆弹通法与双平台实战总结](./67-cmu-binary-bomb-lab-outro-architecture-1001-x86-64-assembl.md) | 3:01 | [原课程](https://www.youtube.com/watch?v=9LphuoZIcPc&list=PLUFkSN0XLZ-m9B0DhHjkXd8foIMuZO1Gd&index=67) |
| 68 | [课程结语与 x86-64 结业总复习手册](./68-class-conclusion-architecture-1001-x86-64-assembly.md) | 0:48 | [原课程](https://www.youtube.com/watch?v=TpTr4LP2jDs&list=PLUFkSN0XLZ-m9B0DhHjkXd8foIMuZO1Gd&index=68) |
| 69 | [CMU Binary Bomb Lab 第一关实战](./69-arch1001-cmu-binary-bomb-lab-phase-1-in-ida-free.md) | 22:36 | [原课程](https://www.youtube.com/watch?v=AeLSSx7sips&list=PLUFkSN0XLZ-m9B0DhHjkXd8foIMuZO1Gd&index=69) |

# 5.6.4 Windows 模块加载、注入与检测机制

> 📍 [返回首页](../../../README.md) ｜ [🧭 通关向导](../../../LEARNING-PATH.md) ｜ [所属阶段](../../README.md) ｜ 标签：`5.6 进阶` ｜ **共 10 课**

- **本课定位**：Loader/Manual Map/Hook 与 EDR/反作弊检测
- **原视频/课程入口**：<https://www.youtube.com/playlist?list=PLImnJ48zGs7M>

## 课节目录（共 10 课，按顺序阅读）

| # | 课节（点击直接阅读） | 时长/范围 | 原课程直达 |
| :---: | :--- | :---: | :---: |
| 01 | [Windows 动态链接库注入原理解析与方法全景](./01-dll-injection-methods-explained.md) | 6:20 | [原课程](https://www.youtube.com/watch?v=jf1al_tCxyA&list=PLImnJ48zGs7M&index=1) |
| 02 | [LoadLibrary 进程加载架构与 Win32 API 底层剖析](./02-simple-ccpp-dll-injector-source-code-tutorial.md) | 12:29 | [原课程](https://www.youtube.com/watch?v=PZLhlWUmMs0&list=PLImnJ48zGs7M&index=2) |
| 03 | [手工映射加载原理与 Windows PE 加载器机制](./03-manual-mapping-dll-injection-tutorial-how-to-manual-map-1o.md) | 17:44 | [原课程](https://www.youtube.com/watch?v=qzZTXcBu3cE&list=PLImnJ48zGs7M&index=3) |
| 04 | [C# 托管代码与 Win32 P/Invoke 互操作机理](./04-c-dll-injector-tutorial-c-how-to-inject-a-dll.md) | 18:49 | [原课程](https://www.youtube.com/watch?v=CAkRsmhO2FI&list=PLImnJ48zGs7M&index=4) |
| 05 | [Windows DLL 侧载与搜索顺序劫持原理解析](./05-dll-sideloading-your-aimbot-into-any-game.md) | 5:05 | [原课程](https://www.youtube.com/watch?v=OcDc_gMALX0&list=PLImnJ48zGs7M&index=5) |
| 06 | [手动映射 DLL 核心机制：基址重定位、导入表解析与内存取证](./06-manual-mapping-dll-injection-tutorial-2of4.md) | 21:54 | [原课程](https://www.youtube.com/watch?v=EXRm7tCOwGg&list=PLImnJ48zGs7M&index=6) |
| 07 | [线程上下文机制与线程劫持原理解析](./07-ccpp-shellcode-tutorial-part-3-thread-hijacking.md) | 27:28 | [原课程](https://www.youtube.com/watch?v=PEMkcbY8U9o&list=PLImnJ48zGs7M&index=7) |
| 08 | [远程线程创建与 Windows Native API 分层解析](./08-ccpp-shellcode-tutorial-part-2-ncreatethreadex-and-creater.md) | 22:00 | [原课程](https://www.youtube.com/watch?v=8Pc-pPeHAoo&list=PLImnJ48zGs7M&index=8) |
| 09 | [Windows 消息钩子机制与回调注入原理剖析](./09-ccpp-shellcode-tutorial-part-4-setwindowshookex.md) | 27:09 | [原课程](https://www.youtube.com/watch?v=onT3ziiz-30&list=PLImnJ48zGs7M&index=9) |
| 10 | [Windows 异步过程调用（APC）机制与队列执行原理剖析](./10-ccpp-shellcode-tutorial-part-5-queueuserapc.md) | 18:22 | [原课程](https://www.youtube.com/watch?v=RQgNtmEPQTo&list=PLImnJ48zGs7M&index=10) |

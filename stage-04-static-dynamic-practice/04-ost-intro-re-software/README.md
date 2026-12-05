# 4.4 OST — Intro Reverse Engineering Software

> 所属阶段：[阶段 4：系统化静态/动态分析 + Windows PE/x64dbg 过渡 + 刷题通关](../README.md) ｜ [返回仓库总览](../../README.md)

- **原视频/课程入口**：<https://www.youtube.com/playlist?list=PLUFkSN0XLZ-nXcDG89jS9iqKBnNHmz7Qw>
- **当前编写进度**：**24 / 24** 篇已完成

## 课节目录

| # | 课节标题 | 时长/范围 | 文档状态 | 原课程直达 |
| :---: | :--- | :---: | :--- | :---: |
| 01 | 2013 Day1 P1: Intro to REing Software - What is reverse engineering and what can it tell me? | 5:25 | ✅ [阅读正文](./01-2013-day1-p1-intro-to-reing-software-what-is-reverse-engin.md) | [原课程/视频](https://www.youtube.com/watch?v=cNbrU10-WB4&list=PLUFkSN0XLZ-nXcDG89jS9iqKBnNHmz7Qw&index=1) |
| 02 | 2013 Day1 P2: Intro to REing Software - Refresher | 30:03 | ✅ [阅读正文](./02-2013-day1-p2-intro-to-reing-software-refresher.md) | [原课程/视频](https://www.youtube.com/watch?v=Q4RPqBh_lfg&list=PLUFkSN0XLZ-nXcDG89jS9iqKBnNHmz7Qw&index=2) |
| 03 | 2013 Day1 P3: Intro to REing Software - Know Your Tools | 34:57 | ✅ [阅读正文](./03-2013-day1-p3-intro-to-reing-software-know-your-tools.md) | [原课程/视频](https://www.youtube.com/watch?v=hqQZ6RR8cB4&list=PLUFkSN0XLZ-nXcDG89jS9iqKBnNHmz7Qw&index=3) |
| 04 | 2013 Day1 P4: Intro to REing Software - A Basic RE Algorithm | 2:23 | ✅ [阅读正文](./04-2013-day1-p4-intro-to-reing-software-a-basic-re-algorithm.md) | [原课程/视频](https://www.youtube.com/watch?v=FDq_ZmFXfgk&list=PLUFkSN0XLZ-nXcDG89jS9iqKBnNHmz7Qw&index=4) |
| 05 | 2013 Day1 P5: Intro to REing Software - Applying the RE Algorithm to the Bomb Lab | 7:14 | ✅ [阅读正文](./05-2013-day1-p5-intro-to-reing-software-applying-the-re-algor.md) | [原课程/视频](https://www.youtube.com/watch?v=kgQrVBcRhts&list=PLUFkSN0XLZ-nXcDG89jS9iqKBnNHmz7Qw&index=5) |
| 06 | 2013 Day1 P6: Intro to REing Software - Lab Outline | 22:29 | ✅ [阅读正文](./06-2013-day1-p6-intro-to-reing-software-lab-outline.md) | [原课程/视频](https://www.youtube.com/watch?v=wW09Jq3lzAY&list=PLUFkSN0XLZ-nXcDG89jS9iqKBnNHmz7Qw&index=6) |
| 07 | 2013 Day1 P7: Intro to REing Software - Creating the Bomb Lab Answers File | 6:33 | ✅ [阅读正文](./07-2013-day1-p7-intro-to-reing-software-creating-the-bomb-lab.md) | [原课程/视频](https://www.youtube.com/watch?v=5PDh6Hclkho&list=PLUFkSN0XLZ-nXcDG89jS9iqKBnNHmz7Qw&index=7) |
| 08 | 2013 Day1 P8: Intro to REing Software - Phase 2 Introduction | 6:41 | ✅ [阅读正文](./08-2013-day1-p8-intro-to-reing-software-phase-2-introduction.md) | [原课程/视频](https://www.youtube.com/watch?v=PnrhTbUAKjc&list=PLUFkSN0XLZ-nXcDG89jS9iqKBnNHmz7Qw&index=8) |
| 09 | 2013 Day1 P9: Intro to REing Software - Phase 2 Walkthrough | 28:23 | ✅ [阅读正文](./09-2013-day1-p9-intro-to-reing-software-phase-2-walkthrough.md) | [原课程/视频](https://www.youtube.com/watch?v=FMQyPKP-_AI&list=PLUFkSN0XLZ-nXcDG89jS9iqKBnNHmz7Qw&index=9) |
| 10 | 2013 Day1 P10: Intro to REing Software - Phase 3 Introduction | 6:54 | ✅ [阅读正文](./10-2013-day1-p10-intro-to-reing-software-phase-3-introduction.md) | [原课程/视频](https://www.youtube.com/watch?v=P17fR0oVvRI&list=PLUFkSN0XLZ-nXcDG89jS9iqKBnNHmz7Qw&index=10) |
| 11 | 2013 Day1 P11: Intro to REing Software - Phase 3 Walkthrough | 22:21 | ✅ [阅读正文](./11-2013-day1-p11-intro-to-reing-software-phase-3-walkthrough.md) | [原课程/视频](https://www.youtube.com/watch?v=mfITPEp4Xew&list=PLUFkSN0XLZ-nXcDG89jS9iqKBnNHmz7Qw&index=11) |
| 12 | 2013 Day1 P12: Intro to REing Software - Phase 4 Introduction | 8:57 | ✅ [阅读正文](./12-2013-day1-p12-intro-to-reing-software-phase-4-introduction.md) | [原课程/视频](https://www.youtube.com/watch?v=k90bw7DPtIY&list=PLUFkSN0XLZ-nXcDG89jS9iqKBnNHmz7Qw&index=12) |
| 13 | 2013 Day1 P13: Intro to REing Software - Phase 4 Walkthrough | 14:08 | ✅ [阅读正文](./13-2013-day1-p13-intro-to-reing-software-phase-4-walkthrough.md) | [原课程/视频](https://www.youtube.com/watch?v=vWPkcu8H-UI&list=PLUFkSN0XLZ-nXcDG89jS9iqKBnNHmz7Qw&index=13) |
| 14 | 2013 Day1 P14: Intro to REing Software - Debugging | 32:40 | ✅ [阅读正文](./14-2013-day1-p14-intro-to-reing-software-debugging.md) | [原课程/视频](https://www.youtube.com/watch?v=p3C8m9I_mDc&list=PLUFkSN0XLZ-nXcDG89jS9iqKBnNHmz7Qw&index=14) |
| 15 | 2013 Day1 P15: Intro to REing Software - Day 1 Review | 3:32 | ✅ [阅读正文](./15-2013-day1-p15-intro-to-reing-software-day-1-review.md) | [原课程/视频](https://www.youtube.com/watch?v=0xyEhgkV9P4&list=PLUFkSN0XLZ-nXcDG89jS9iqKBnNHmz7Qw&index=15) |
| 16 | 2013 Day2 P1: Intro to REing Software - Day 1 Review 2 | 15:12 | ✅ [阅读正文](./16-2013-day2-p1-intro-to-reing-software-day-1-review-2.md) | [原课程/视频](https://www.youtube.com/watch?v=Y09mpKKxklY&list=PLUFkSN0XLZ-nXcDG89jS9iqKBnNHmz7Qw&index=16) |
| 17 | 2013 Day2 P2: Intro to REing Software - Phase 5 Introduction | 11:21 | ✅ [阅读正文](./17-2013-day2-p2-intro-to-reing-software-phase-5-introduction.md) | [原课程/视频](https://www.youtube.com/watch?v=ob6ZC64JIE4&list=PLUFkSN0XLZ-nXcDG89jS9iqKBnNHmz7Qw&index=17) |
| 18 | 2013 Day2 P3: Intro to REing Software - Phase 5 Walkthrough | 22:14 | ✅ [阅读正文](./18-2013-day2-p3-intro-to-reing-software-phase-5-walkthrough.md) | [原课程/视频](https://www.youtube.com/watch?v=rCEDMvWI8Wk&list=PLUFkSN0XLZ-nXcDG89jS9iqKBnNHmz7Qw&index=18) |
| 19 | 2013 Day2 P4: Intro to REing Software - Phase 6 Introduction | 20:50 | ✅ [阅读正文](./19-2013-day2-p4-intro-to-reing-software-phase-6-introduction.md) | [原课程/视频](https://www.youtube.com/watch?v=4D9Key2Txuc&list=PLUFkSN0XLZ-nXcDG89jS9iqKBnNHmz7Qw&index=19) |
| 20 | 2013 Day2 P5: Intro to REing Software - Phase 6 Introduction 2 | 27:47 | ✅ [阅读正文](./20-2013-day2-p5-intro-to-reing-software-phase-6-introduction.md) | [原课程/视频](https://www.youtube.com/watch?v=iRbUmgGE44Y&list=PLUFkSN0XLZ-nXcDG89jS9iqKBnNHmz7Qw&index=20) |
| 21 | 2013 Day2 P6: Intro to REing Software - Phase 6 Walkthrough | 19:25 | ✅ [阅读正文](./21-2013-day2-p6-intro-to-reing-software-phase-6-walkthrough.md) | [原课程/视频](https://www.youtube.com/watch?v=CJw050gEdbk&list=PLUFkSN0XLZ-nXcDG89jS9iqKBnNHmz7Qw&index=21) |
| 22 | 2013 Day2 P7: Intro to REing Software - Phase 6 Walkthrough 2 | 38:30 | ✅ [阅读正文](./22-2013-day2-p7-intro-to-reing-software-phase-6-walkthrough-2.md) | [原课程/视频](https://www.youtube.com/watch?v=Nu8nX3bDlE8&list=PLUFkSN0XLZ-nXcDG89jS9iqKBnNHmz7Qw&index=22) |
| 23 | 2013 Day2 P8: Intro to REing Software - Analyzing C++ | 12:15 | ✅ [阅读正文](./23-2013-day2-p8-intro-to-reing-software-analyzing-ccpp.md) | [原课程/视频](https://www.youtube.com/watch?v=cVFq7U6lBls&list=PLUFkSN0XLZ-nXcDG89jS9iqKBnNHmz7Qw&index=23) |
| 24 | 2013 Day2 P9: Intro to REing Software - Next Class, Other Languages, & Day 2 Review | 7:39 | ✅ [阅读正文](./24-2013-day2-p9-intro-to-reing-software-next-class-other-lang.md) | [原课程/视频](https://www.youtube.com/watch?v=WpmfYcPrmIw&list=PLUFkSN0XLZ-nXcDG89jS9iqKBnNHmz7Qw&index=24) |

# 4.2 John Hammond — PicoCTF 2022 Reverse Engineering

> 所属阶段：[阶段 4：系统化静态/动态分析 + Windows PE/x64dbg 过渡 + 刷题通关](../README.md) ｜ [返回仓库总览](../../README.md)

- **原视频/课程入口**：<https://www.youtube.com/playlist?list=PL1H1sBF1VAKUp9mElvX079qK3UNI2b3ek>
- **当前编写进度**：**10 / 10** 篇已完成

## 课节目录

| # | 课节标题 | 时长/范围 | 文档状态 | 原课程直达 |
| :---: | :--- | :---: | :--- | :---: |
| 01 | Punctuation on the Command-Line! (PicoCTF 2022 #09 file-run2) | 3:59 | ✅ [阅读正文](./01-punctuation-on-the-command-line-picoctf-2022-09-file-run2.md) | [原课程/视频](https://www.youtube.com/watch?v=1OdYAzk5fGE&list=PL1H1sBF1VAKUp9mElvX079qK3UNI2b3ek&index=1) |
| 02 | WRITE BASH SCRIPTS for CTF Solutions (PicoCTF 08 'file-run1') | 17:51 | ✅ [阅读正文](./02-write-bash-scripts-for-ctf-solutions-picoctf-08-file-run1.md) | [原课程/视频](https://www.youtube.com/watch?v=brzMO-Vz5rU&list=PL1H1sBF1VAKUp9mElvX079qK3UNI2b3ek&index=2) |
| 03 | Intro to Debugging w/ GDB (PicoCTF 2022 #11 'gdb-test-drive') | 11:03 | ✅ [阅读正文](./03-intro-to-debugging-w-gdb-picoctf-2022-11-gdb-test-drive.md) | [原课程/视频](https://www.youtube.com/watch?v=Tmdnsre9z7s&list=PL1H1sBF1VAKUp9mElvX079qK3UNI2b3ek&index=3) |
| 04 | Modifying Python Code (PicoCTF 2022 #18 'patchme.py') | 10:36 | ✅ [阅读正文](./04-modifying-python-code-picoctf-2022-18-patchme-py.md) | [原课程/视频](https://www.youtube.com/watch?v=VwJuyVTLmjE&list=PL1H1sBF1VAKUp9mElvX079qK3UNI2b3ek&index=4) |
| 05 | Java Code & Base64 Encoding (PicoCTF 2022 #21 'safe-opener') | 9:44 | ✅ [阅读正文](./05-java-code-and-base64-encoding-picoctf-2022-21-safe-opener.md) | [原课程/视频](https://www.youtube.com/watch?v=zhtc12sZ61U&list=PL1H1sBF1VAKUp9mElvX079qK3UNI2b3ek&index=5) |
| 06 | Decrypting Packed Python Code (PicoCTF 2022 #28 'unpackme.py') | 6:08 | ✅ [阅读正文](./06-decrypting-packed-python-code-picoctf-2022-28-unpackme-py.md) | [原课程/视频](https://www.youtube.com/watch?v=dMAVHIt6ITw&list=PL1H1sBF1VAKUp9mElvX079qK3UNI2b3ek&index=6) |
| 07 | Deobfuscating Python Code (PicoCTF 2022 #30 'bloat.py') | 10:19 | ✅ [阅读正文](./07-deobfuscating-python-code-picoctf-2022-30-bloat-py.md) | [原课程/视频](https://www.youtube.com/watch?v=1Al_Sf3hKHA&list=PL1H1sBF1VAKUp9mElvX079qK3UNI2b3ek&index=7) |
| 08 | Decompiling Java Bytecode (PicoCTF 2022 #34 'fresh-java') | 9:46 | ✅ [阅读正文](./08-decompiling-java-bytecode-picoctf-2022-34-fresh-java.md) | [原课程/视频](https://www.youtube.com/watch?v=TSYFXdrYXdY&list=PL1H1sBF1VAKUp9mElvX079qK3UNI2b3ek&index=8) |
| 09 | GHIDRA for Reverse Engineering (PicoCTF 2022 #42 'bbbloat') | 17:44 | ✅ [阅读正文](./09-ghidra-for-reverse-engineering-picoctf-2022-42-bbbloat.md) | [原课程/视频](https://www.youtube.com/watch?v=oTD_ki86c9I&list=PL1H1sBF1VAKUp9mElvX079qK3UNI2b3ek&index=9) |
| 10 | Unpacking UPX Binaries (PicoCTF 2022 #51 'unpackme') | 8:36 | ✅ [阅读正文](./10-unpacking-upx-binaries-picoctf-2022-51-unpackme.md) | [原课程/视频](https://www.youtube.com/watch?v=0jVikfySiII&list=PL1H1sBF1VAKUp9mElvX079qK3UNI2b3ek&index=10) |

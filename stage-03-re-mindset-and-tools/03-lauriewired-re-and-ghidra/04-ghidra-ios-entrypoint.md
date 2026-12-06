# 在 Ghidra 中定位 iOS 应用的程序入口点（Finding the Entrypoint of iOS Apps in Ghidra）

> 📍 **当前位置**：[首页](../../README.md) › [🧭 通关向导](../../LEARNING-PATH.md) › [阶段 3](../README.md) › [3.3 逆向方法论与 Ghidra 脚本（LaurieWired）](./README.md) › 第 4 / 4 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [阶段 3：建立逆向思维 + 核心免费工具（Ghidra / GDB）](../README.md) |
> | **所属课程** | [3.3 逆向方法论与 Ghidra 精选实战 — LaurieWired](./README.md)（第 4 / 4 课） |
> | **原视频 / 课程直达** | [YouTube 原视频：Finding the Entrypoint of iOS Apps in Ghidra](https://www.youtube.com/watch?v=mLDsIMXafP4) |
> | **时长 / 章节范围** | 8:57（覆盖 00:00–08:57 全 9 个时间戳：获取与安全隔离 IPA 样本、为何切忌全量解压归档、解析 `Info.plist` 锁定主可执行文件与场景配置、识别 Mach-O 二进制格式与加密标记、导入 Ghidra 分析、从 `entry`/`main`/`UIApplicationMain` 追踪至 `AppDelegate` 真正业务入口、借助 Defined Strings 加速定位） |
> | **前置知识** | ZIP 归档基础、可执行文件格式基础（ELF/PE 概念迁移）、Objective-C 方法命名风格（`-[Class method:]`）、Ghidra CodeBrowser 基础操作 |
> | **资料溯源与严谨度标注** | 基于本集原视频元数据（含全部 9 个精确时间戳及样本背景元数据）与 Apple 官方 Mach-O / UIKit 应用生命周期技术规范编写，原视频中 goontact 样本的逐帧画面与具体地址偏移请对照原视频；本文全部 Python IPA 安全巡检脚本、`Info.plist` 样例、Mach-O 头部解析输出与 Objective-C 启动链代码均为本地可复现的无害教学实验实测得出 |

> [!NOTE]
> 本课原视频以安全情报库公开存档的 iOS 间谍木马样本 **goontact**（SHA-256：`712e780afe2f0c4ccd0aa110d57c300d669bff4b5912ef9316b644a4ddbb6183`）为静态分析对象。本文全程采用**大学移动安全与蓝队防御性静态分析视角**编写，聚焦 iOS 应用封装格式、Mach-O 二进制解析与 UIKit 入口追踪方法，所有演示均在本地构造无害教学 `.ipa` 样本完成，切勿在个人日常设备（尤其是已越狱或绑定生产账号的设备）上安装或运行来源不明的 `.ipa` 文件。

## 本节学习目标

1. 掌握 iOS 应用安装包（`.ipa`）的内部目录结构，建立“**先检视列表、再按需提取、绝不盲目全量解压**”的安全样本处置规范。
2. 熟练解析 XML 与二进制格式（`bplist00`）的 **`Info.plist`** 配置文件，精准读取 `CFBundleExecutable`、`CFBundleIdentifier`、`UIMainStoryboardFile`、`UIApplicationSceneManifest` 与隐私权限描述等关键情报。
3. 理解 Apple 专属可执行文件格式 **Mach-O（Mach Object）** 的魔数（`0xFEEDFACF` / `0xCAFEBABE`）、段节布局与关键 Load Commands（`LC_MAIN`、`LC_ENCRYPTION_INFO_64`），能够判断二进制是否支持直接导入 Ghidra 静态分析。
4. 彻底理清 iOS GUI 应用从 `dyld` → `entry` → `main()` → `UIApplicationMain` → **`AppDelegate` / `SceneDelegate`** → `ViewController` 的完整启动链，学会结合 Ghidra 的 Objective-C 分析器与 **Defined Strings** 快速切入核心业务逻辑。

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **IPA (iOS App Store Package)** | iOS 应用安装包 | 本质为标准 ZIP 归档，主程序与资源统一封装在 `Payload/<AppName>.app/` 目录下 |
| **App Bundle (`.app`)** | 应用包目录 | 存放主 Mach-O 可执行文件、`Info.plist`、资源包、签名信息（`_CodeSignature`）及内嵌动态库（`Frameworks/`）的目录 |
| **`Info.plist`** | 属性列表清单 | iOS 应用的“身份证与启动蓝图”（类比 Android 的 `AndroidManifest.xml`），多为二进制 `bplist00` 格式 |
| **`CFBundleExecutable`** | 主可执行文件名 | `Info.plist` 中最关键的字段，明确指出 `.app` 目录下真正的 Mach-O 主程序文件名（切勿仅凭文件夹名猜测） |
| **Mach-O (Mach Object)** | Mach 目标文件格式 | macOS 与 iOS 平台的原生可执行文件与动态库格式，现代 iOS 64 位小端魔数为 `0xFEEDFACF` |
| **Fat / Universal Binary** | 胖二进制 / 通用二进制 | 以 `0xCAFEBABE` 开头，内部打包多种架构切片（如 `armv7` + `arm64`），Ghidra 可作为文件系统容器直接挑选切片 |
| **Load Commands (`LC_MAIN`)** | 加载命令 | 紧跟 Mach-O 头部后的元数据表，`LC_MAIN` 指定 `main` 入口文件偏移，`LC_ENCRYPTION_INFO_64` 标明 FairPlay 加密状态 |
| **FairPlay (`cryptid`)** | 苹果官方加密保护 | App Store 分发的应用默认对 `__TEXT` 代码段加密（`cryptid == 1`）；企业签名/侧载或已合规解密样本为 `0` |
| **`UIApplicationMain`** | UIKit 主循环入口函数 | iOS `main()` 函数中几乎固定调用的框架启动函数，其第 4 个参数决定应用的生命周期代理类（通常为 `AppDelegate`） |
| **`AppDelegate`** | 应用生命周期代理类 | 实现 `application:didFinishLaunchingWithOptions:` 等回调的核心类，是逆向分析 iOS 业务逻辑的首要起点 |
| **`objc_msgSend`** | Objective-C 消息分发函数 | ObjC 方法调用在底层统一编译为向 `objc_msgSend(对象, 选择器SEL, 参数...)` 传参，Ghidra 启用 ObjC 分析器后可自动还原 |
| **Defined Strings** | 已定义字符串视图 | Ghidra 窗口工具，集中列出 `__TEXT,__cstring` 与 `__DATA,__cfstring` 中的明文字符串，配合 XREFs 是快速突破口 |

---

## 一、安全处理 `.ipa`：为什么“不要一下子全盘解压”？（00:00–02:29）

在原视频 **00:33（`Grabbing Sample`）** 展示如何获取 iOS 样本后，紧接着在 **01:41（`Don't Dump the whole thing!`）** 一节中，LaurieWired 强调了一个极具实战价值的分析习惯：**拿到一个 `.ipa` 样本后，绝对不要上来就直接 `unzip sample.ipa` 把所有东西倾倒在当前目录！**

原因有三个：
1. **防御归档类攻击（Zip Slip / Zip Bomb）**：当你在分析未知来源的恶意样本（如本课提到的 goontact）时，攻击者可能在 ZIP 条目名中构造 `../../` 路径穿越或超高压缩率炸弹文件；先用只读列表查看归档结构并检查路径合法性是基本安全素养。
2. **避免海量资源文件干扰视线**：一个真实 iOS 应用的 `.ipa` 解压后往往包含数千个 `.png`、`.car` 资源包、`.lproj` 多语言文件、Storyboards、字体与第三方 Framework，盲目铺满工作目录既浪费磁盘又妨碍检索。
3. **精准按需提取效率最高**：静态分析起步阶段，你真正需要提取的文件往往只有两个——**`Payload/<App>.app/Info.plist`** 以及由它指明的**主 Mach-O 可执行文件**！

先看一个标准 `.ipa` 的典型目录树：

```text
DemoAuditApp.ipa (ZIP 归档)
└── Payload/
    └── DemoAudit.app/
        ├── Info.plist                  # ★ 第 1 步必读：应用清单与主程序文件名
        ├── CoreAuditBin                # ★ 第 2 步提取：真正的 Mach-O 主二进制（名字未必与 .app 相同！）
        ├── Assets.car                  # 编译后的图片与资源集合
        ├── Base.lproj/Main.storyboardc # 编译后的界面布局
        ├── Frameworks/                 # 内嵌的第三方 .framework / .dylib 动态库
        ├── embedded.mobileprovision    # 描述文件（企业签/侧载恶意样本的签名线索常藏于此）
        └── _CodeSignature/CodeResources # 代码签名哈希清单
```

在终端中，推荐先使用只读列表命令检视内容，再按路径精确提取单个文件：

```bash
# 第一步：仅查看归档内容，不解压任何文件到磁盘
unzip -l DemoAuditApp.ipa

# 第二步：仅提取 Info.plist 到隔离工作目录 ./work（-j 可忽略冗长目录层级）
unzip -j DemoAuditApp.ipa "Payload/*.app/Info.plist" -d ./work
```

---

## 二、解剖 `Info.plist` 与 Mach-O 头部：本地可复现安全巡检实验（02:29–04:44）

### 1. 为什么必须先读 `Info.plist`？

很多新手拿到 `DemoAudit.app` 目录后，会凭直觉去寻找名为 `DemoAudit` 的二进制文件——但这在真实软件和恶意样本中经常踩坑！iOS 系统真正加载哪一个可执行文件，完全由 `Info.plist` 里的 **`CFBundleExecutable`** 字段决定。

此外，`Info.plist` 在打包进 `.ipa` 后通常会被 Xcode 编译成 **Binary Property List（二进制属性列表，前 8 字节固定为 `bplist00`）**，用普通文本编辑器打开会是一堆乱码。
- 在 macOS 上可用内置命令 `plutil -p Info.plist` 或 `plutil -convert xml1 Info.plist` 查看；
- 在 **Linux / Windows / macOS 全平台**上，直接使用 Python 3 标准库 **`plistlib`** 即可在内存中零依赖、安全地解析 XML 与 `bplist00` 两种格式！

### 2. Mach-O 格式核心结构与关键魔数（03:40 `Mach-O Binary`）

定位到 `CFBundleExecutable` 指向的主二进制后，我们正式接触 Apple 生态的核心二进制格式——**Mach-O（Mach Object）**。与 Linux 的 ELF、Windows 的 PE 类似，Mach-O 由头部、加载命令表与代码/数据段三部分构成：

```text
+-------------------------------------------------------------------+
| 1. Mach Header (mach_header_64: 32 字节)                          |
|    - magic     : 0xFEEDFACF (64-bit 小端) / 0xFEEDFACE (32-bit)   |
|    - cputype   : 0x0100000C (ARM64) / 0x01000007 (x86_64)         |
|    - filetype  : 0x2 (MH_EXECUTE 主程序) / 0x6 (MH_DYLIB 动态库)  |
|    - ncmds     : Load Commands 条数                               |
+-------------------------------------------------------------------+
| 2. Load Commands (加载命令表，dyld 加载程序的核心指令清单)         |
|    - LC_SEGMENT_64 (__PAGEZERO, __TEXT, __DATA, __LINKEDIT)       |
|    - LC_MAIN (0x80000028)            -> entryoff 指向 main 偏移   |
|    - LC_ENCRYPTION_INFO_64 (0x2C)    -> cryptid (0=未加密, 1=加密)|
|    - LC_LOAD_DYLIB                   -> 依赖的系统框架 (UIKit等)  |
+-------------------------------------------------------------------+
| 3. Segments & Sections (实际代码、字符串与 Objective-C 元数据)     |
|    - __TEXT,__text          : ARM64 机器指令                      |
|    - __TEXT,__cstring       : C 风格明文字符串                    |
|    - __TEXT,__objc_methname : Objective-C 方法名字符串            |
|    - __DATA,__cfstring      : Objective-C @"NSString" 常量结构    |
|    - __DATA,__objc_classlist: 应用定义的所有 Objective-C 类清单   |
|    - __DATA,__mod_init_func : main 之前运行的全局构造函数指针表   |
+-------------------------------------------------------------------+
```

常见 Mach-O 魔数速查（十六进制文件头前 4 字节）：

| 原始文件前 4 字节 | 逻辑常量值 | 含义说明 |
| :--- | :--- | :--- |
| `cf fa ed fe` | `0xFEEDFACF` | **64 位小端 Mach-O**（现代 iOS ARM64 真机最常见） |
| `ce fa ed fe` | `0xFEEDFACE` | 32 位小端 Mach-O（老旧 iOS `armv7` 设备） |
| `ca fe ba be` | `0xCAFEBABE` | **Fat / Universal 通用二进制**（内含多套架构切片，大端存储） |

### 3. 全平台可复现实验：用 Python 构造并安全巡检教学 `.ipa`

即便你手头没有 Mac 或 iPhone，也可以在 Linux/Windows/macOS 上运行下面的无害 Python 脚本：它会先构造一个包含真实 `bplist00` 格式 `Info.plist` 和标准 64 位 ARM64 Mach-O 头部的教学用 `DemoAuditApp.ipa`，然后演示**不落盘全量解压、纯内存安全巡检**的完整蓝队流程：

```python
# inspect_ipa_lab.py：构造并纯内存安全巡检教学用 iOS IPA（无外部依赖）
import plistlib
import struct
import zipfile
from pathlib import Path, PurePosixPath

ipa_path = Path("DemoAuditApp.ipa")

# === 第一部分：生成无害教学 IPA（含 bplist00 与最小 64 位 ARM64 Mach-O 头部） ===
plist_data = {
    "CFBundleIdentifier": "com.example.demoaudit",
    "CFBundleDisplayName": "DemoAudit",
    "CFBundleExecutable": "CoreAuditBin",   # 故意与 .app 目录名不同，演示为何必须查此字段
    "CFBundleVersion": "1.0.3",
    "MinimumOSVersion": "14.0",
    "UIMainStoryboardFile": "Main",
    "NSContactsUsageDescription": "演示权限声明：读取联系人以进行本地演示",
    "UIApplicationSceneManifest": {
        "UIApplicationSupportsMultipleScenes": False,
        "UISceneConfigurations": {
            "UIWindowSceneSessionRoleApplication": [
                {
                    "UISceneConfigurationName": "Default Configuration",
                    "UISceneDelegateClassName": "SceneDelegate",
                }
            ]
        },
    },
}
# 打包为 iOS 常见的二进制属性列表（bplist00）
bplist_bytes = plistlib.dumps(plist_data, fmt=plistlib.FMT_BINARY)

# 构造标准 64-bit ARM64 Mach-O 头部 (32 字节) + LC_MAIN + LC_ENCRYPTION_INFO_64
lc_main = struct.pack("<IIQQ", 0x80000028, 24, 0x00004000, 0)         # entryoff=0x4000
lc_enc  = struct.pack("<IIIIII", 0x2C, 24, 0x4000, 0x8000, 0, 0)      # cryptid=0 (未加密)
cmds = lc_main + lc_enc
mach_header = struct.pack(
    "<IIIIIIII",
    0xFEEDFACF,   # MH_MAGIC_64
    0x0100000C,   # CPU_TYPE_ARM64
    0x00000000,   # CPU_SUBTYPE_ARM64_ALL
    0x00000002,   # MH_EXECUTE
    2,            # ncmds = 2
    len(cmds),    # sizeofcmds = 48
    0x00200000,   # MH_PIE
    0,            # reserved
)
mock_macho = mach_header + cmds + b"\x00" * 64

with zipfile.ZipFile(ipa_path, "w", compression=zipfile.ZIP_DEFLATED) as zf:
    zf.writestr("Payload/DemoAudit.app/Info.plist", bplist_bytes)
    zf.writestr("Payload/DemoAudit.app/CoreAuditBin", mock_macho)
    zf.writestr("Payload/DemoAudit.app/Assets.car", b"DEMO_ASSETS")
    zf.writestr("Payload/DemoAudit.app/Base.lproj/Main.storyboardc", b"DEMO_SB")

# === 第二部分：蓝队安全巡检（不盲目全量解压，防 Zip Slip，内存中直接提取核心元数据） ===
print(f"[*] 正在安全巡检 IPA 归档: {ipa_path.name}")
with zipfile.ZipFile(ipa_path, "r") as zf:
    names = zf.namelist()
    print("[+] 归档内文件列表 (未落盘解压):")
    for n in names:
        # 路径遍历安全校验，拦截 Zip Slip 恶意条目（ZIP 归档内按规范使用 POSIX 正斜杠）
        if ".." in PurePosixPath(n).parts or n.startswith("/") or "\\" in n:
            raise ValueError(f"检测到危险路径条目: {n}")
        print(f"    - {n}")

    # 定位主包顶层的 Payload/<App>.app/Info.plist
    info_entry = [
        n for n in names
        if n.startswith("Payload/") and n.count("/") == 2 and n.endswith("/Info.plist")
    ][0]
    raw_plist = zf.read(info_entry)
    print(f"\n[+] 读取 {info_entry} 前 8 字节魔数: {raw_plist[:8]!r}")
    info = plistlib.loads(raw_plist)

    # 通过 CFBundleExecutable 精确拼出主二进制路径（使用 PurePosixPath 确保 Windows 下仍保持 '/' 分隔符）
    exe_name = info["CFBundleExecutable"]
    macho_entry = f"{PurePosixPath(info_entry).parent}/{exe_name}"
    print(f"[+] Bundle ID         : {info.get('CFBundleIdentifier')}")
    print(f"[+] CFBundleExecutable: {exe_name}  --> 锁定主程序: {macho_entry}")
    print(f"[+] Main Storyboard   : {info.get('UIMainStoryboardFile')}")
    print(f"[+] 敏感权限声明      : NSContactsUsageDescription = {info.get('NSContactsUsageDescription')}")

    # 解析主程序 Mach-O 头部与关键 Load Commands
    bin_data = zf.read(macho_entry)
    magic, cputype, _, _, ncmds, sizeofcmds, _, _ = struct.unpack_from("<IIIIIIII", bin_data, 0)
    print(f"\n[+] Mach-O 头部解析 ({macho_entry}):")
    print(f"    Magic    : 0x{magic:08x} ({'64-bit Mach-O Little-Endian' if magic == 0xFEEDFACF else 'Other'})")
    print(f"    CPU Type : 0x{cputype:08x} ({'ARM64' if cputype == 0x0100000C else 'Other'})")
    print(f"    LoadCmds : {ncmds} 条, 总计 {sizeofcmds} 字节")

    offset = 32  # 跳过 32 字节 mach_header_64
    for i in range(ncmds):
        cmd, cmdsize = struct.unpack_from("<II", bin_data, offset)
        if cmd == 0x80000028:  # LC_MAIN
            entryoff, stacksize = struct.unpack_from("<QQ", bin_data, offset + 8)
            print(f"    [Cmd {i}] LC_MAIN              : entryoff = 0x{entryoff:x}, stacksize = 0x{stacksize:x}")
        elif cmd == 0x2C:      # LC_ENCRYPTION_INFO_64
            _, _, cryptid = struct.unpack_from("<III", bin_data, offset + 8)
            status = "未加密 (可直接导入 Ghidra)" if cryptid == 0 else "已 FairPlay 加密 (需先合规脱壳/解密)"
            print(f"    [Cmd {i}] LC_ENCRYPTION_INFO_64: cryptid = {cryptid} -> {status}")
        offset += cmdsize
```

在终端运行 `python3 inspect_ipa_lab.py` 的真实输出结果：

```text
[*] 正在安全巡检 IPA 归档: DemoAuditApp.ipa
[+] 归档内文件列表 (未落盘解压):
    - Payload/DemoAudit.app/Info.plist
    - Payload/DemoAudit.app/CoreAuditBin
    - Payload/DemoAudit.app/Assets.car
    - Payload/DemoAudit.app/Base.lproj/Main.storyboardc

[+] 读取 Payload/DemoAudit.app/Info.plist 前 8 字节魔数: b'bplist00'
[+] Bundle ID         : com.example.demoaudit
[+] CFBundleExecutable: CoreAuditBin  --> 锁定主程序: Payload/DemoAudit.app/CoreAuditBin
[+] Main Storyboard   : Main
[+] 敏感权限声明      : NSContactsUsageDescription = 演示权限声明：读取联系人以进行本地演示

[+] Mach-O 头部解析 (Payload/DemoAudit.app/CoreAuditBin):
    Magic    : 0xfeedfacf (64-bit Mach-O Little-Endian)
    CPU Type : 0x0100000c (ARM64)
    LoadCmds : 2 条, 总计 48 字节
    [Cmd 0] LC_MAIN              : entryoff = 0x4000, stacksize = 0x0
    [Cmd 1] LC_ENCRYPTION_INFO_64: cryptid = 0 -> 未加密 (可直接导入 Ghidra)
```

> [!TIP]
> **逆向视角衔接（从 `Info.plist` 先拿“行为侧写”）**：在蓝队分析类似 goontact（一种跨 Android/iOS 平台、在 iOS 端通过企业证书侧载并主要窃取通讯录与设备信息的间谍软件；其短信/照片窃取能力仅存在于权限更宽松的 Android 变体中）这样的样本时，还没打开 Ghidra，单凭 `Info.plist` 的 `NSContactsUsageDescription`、`NSPhotoLibraryUsageDescription`、`NSAppTransportSecurity`（是否放宽 `NSAllowsArbitraryLoads` 允许明文 HTTP 通信）以及 `CFBundleURLTypes`，就已经能勾勒出样本的高风险能力轮廓！

---

## 三、将 Mach-O 导入 Ghidra 并启动 Objective-C 分析（04:44–06:53）

仅把确认好的主 Mach-O 可执行文件提取出来后，即可拖入 Ghidra 项目窗口进行静态分析：

1. **处理通用二进制（Fat Binary）**：如果你提取的 Mach-O 文件头是 `0xCAFEBABE`（同时包含 `armv7` 与 `arm64`），Ghidra 会贴心地弹出 **Batch Import / File System Container** 选项。选择 **`Open File System`**，在弹出的文件树中展开并双击 **`ARM64`**（或 `AARCH64`）切片即可导入，无需专门找一台 macOS 机器运行 `lipo -thin`！
2. **确认格式与处理器架构**：导入对话框中应显示：
   - **Format**：`Mac OS X Mach-O`
   - **Language**：`AARCH64:LE:64:v8A:default`（现代 64 位 iOS 应用标准架构）
3. **打开 CodeBrowser 并运行自动分析**：点击 **Yes** 进入 Analysis Options，务必确认与 Objective-C 相关的内置分析器处于勾选状态：
   - `Objective-C 2 Class`（解析 `__DATA,__objc_classlist` 中的类、父类与实例变量）
   - `Objective-C 2 Message` / `Objective-C 2 Decompiler Message`（自动解析 `objc_msgSend` 的 Selector 选择器名称，把晦涩的消息发送还原成直观的方法调用）

> [!WARNING]
> **常见坑点与避坑指南（FairPlay 加密与 Swift 符号混淆）**：
> 1. **导入后反汇编全是乱码或无效指令？先查 `cryptid`！** 直接从 App Store 下载的 `.ipa` 默认开启苹果 FairPlay DRM 加密（`LC_ENCRYPTION_INFO_64` 中的 `cryptid == 1`），`__TEXT` 段在磁盘上是密文，Ghidra 静态反汇编毫无意义。而通过企业证书分发的样本（如许多 iOS 恶意软件）或经授权测试机内存提取的已解密二进制，`cryptid` 才为 `0`。
> 2. **为什么 Ghidra 对某些现代 Swift 应用分析不如 Objective-C 清晰？** Objective-C 的运行时元数据几乎全部明文保存在 `__DATA,__objc_*` 节中，即使 `strip` 也能恢复绝大多数类名和方法名；而纯 Swift 编译产物大量使用名称修饰（Name Mangling，如 `$s...`）与静态派发，建议配合新版 Ghidra（11.x+）的 Swift 元数据支持或命令行 `swift demangle` 辅助还原。

---

## 四、抽丝剥茧：在 Ghidra 中定位真正的 iOS 程序入口点（06:53–07:33）

这是本课最核心的认知转折点！在 Linux CLI C 程序中，找到 `main()` 就等于看到了核心逻辑；但**在 iOS 应用中，`entry` / `main()` 通常只有短短 5 行样板代码**！

iOS 应用启动时遵循一套标准的 UIKit 生命周期接力链路，完整的控制流转如下：

```mermaid
flowchart TD
    A["iOS 动态链接器 dyld 加载 Mach-O"] --> B["执行 main 前初始化: __mod_init_func 与 ObjC +load"]
    B --> C["按 LC_MAIN 偏移跳入 entry / main 函数"]
    C --> D["main 调用 UIApplicationMain 传入 Delegate 类名"]
    D --> E["UIKit 创建主事件循环并实例化 AppDelegate"]
    E --> F["回调 application:didFinishLaunchingWithOptions:"]
    F --> G["传统架构: 加载 Storyboard 或创建 RootViewController"]
    F --> H["iOS 13+ 场景架构: 转入 SceneDelegate::scene:willConnectToSession:"]
    G --> I["进入首页视图控制器 viewDidLoad 开始用户交互"]
    H --> I
```

### 1. 第一站：从 `Symbol Tree` 找到 `entry` / `_main`

在 Ghidra 左侧 **Symbol Tree** 中展开 **`Exports`** 或 **`Functions`**，定位 **`entry`**（对应 Mach-O 的 `LC_MAIN` 偏移）。典型 Objective-C 应用的 `main.m` 源代码长这样：

```objectivec
/* 典型 iOS 应用的 main.m（几乎所有 UIKit 应用都高度雷同） */
#import <UIKit/UIKit.h>
#import "AppDelegate.h"

int main(int argc, char * argv[]) {
    NSString * appDelegateClassName;
    @autoreleasepool {
        /* 获取应用代理类的字符串名（注意：恶意样本常将 AppDelegate 改名伪装！） */
        appDelegateClassName = NSStringFromClass([AppDelegate class]);
    }
    /* 将控制权交给 UIKit 主运行循环，该函数正常情况下永不返回 */
    return UIApplicationMain(argc, argv, nil, appDelegateClassName);
}
```

在 Ghidra 反编译窗口中看到的 `entry` 伪代码（启用 Objective-C 分析器后）通常非常容易辨认：

```c
/* Ghidra 反编译典型 iOS entry / main 函数的等价教学示意 */
undefined8 entry(undefined4 argc, undefined8 argv) {
    undefined8 pool;
    undefined8 cls;
    undefined8 delegateName;
    undefined8 ret;

    /* 对应 @autoreleasepool 块开始 */
    pool = _objc_autoreleasePoolPush();

    /* 关键线索 1：取出作为 Application Delegate 的 Objective-C 类对象 */
    cls = _objc_opt_class(&OBJC_CLASS_$_AppDelegate);
    /* 关键线索 2：转换为 NSString 类名字符串 */
    delegateName = _NSStringFromClass(cls);
    /* 保留返回值以便在自动释放池弹出后继续使用 */
    delegateName = _objc_retainAutoreleasedReturnValue(delegateName);

    /* 对应 @autoreleasepool 块结束 */
    _objc_autoreleasePoolPop(pool);

    /* 关键线索 3：第 4 个参数 (delegateName) 指明了真正的业务入口类！ */
    ret = _UIApplicationMain(argc, argv, 0, delegateName);
    _objc_release(delegateName);
    return ret;
}
```

> [!TIP]
> **逆向视角衔接（盯紧 `UIApplicationMain` 的第 3、4 个参数！）**：永远不要想当然地以为代理类一定叫 `AppDelegate`！在混淆后的商业软件或恶意样本里，代理类名可能叫 `XYZCoreHandler` 或被随机化。同时务必严格区分 `UIApplicationMain(argc, argv, principalClassName, delegateClassName)` 的后两个参数：
> - **第 3 参数 `principalClassName`**：指定 `UIApplication` 或其自定义子类；当它为 `nil`（`0`）时，UIKit 会回退读取 `Info.plist` 中的 **`NSPrincipalClass`**（若未配置则默认使用 `UIApplication`）。
> - **第 4 参数 `delegateClassName`**：指定应用代理类（如 `AppDelegate`）；当它为 `nil`（`0`）时，说明代理对象由主 Nib / Storyboard 负责加载实例化，此时还需结合 `Info.plist` 中的 `UIApplicationSceneManifest`（iOS 13+ 场景代理配置）以及是否通过自定义 `NSPrincipalClass` 子类自行接管代理逻辑来进行排查。顺着这两个参数与 `Info.plist` 交叉追踪，绝不会找错入口！

### 2. 第二站：进入 `AppDelegate` 的生命周期回调

确定代理类名（例如 `AppDelegate`）后，在 Ghidra 左侧 **Symbol Tree → `Classes`** 下展开 `AppDelegate`，重点按以下优先级查阅方法：

1. **`-[AppDelegate application:didFinishLaunchingWithOptions:]`**：**头号必看入口！** 应用刚完成启动加载就会第一时间执行这里——SDK 初始化、网络配置加载、根窗口（`UIWindow` / `rootViewController`）绑定、以及恶意样本的后台通信或数据采集任务往往就在此处或由它间接拉起。
2. **`-[AppDelegate applicationDidBecomeActive:]`** / **`-[AppDelegate applicationDidEnterBackground:]`**：应用切入前台或退入后台时触发的逻辑。
3. **`-[SceneDelegate scene:willConnectToSession:options:]`**：若在 `Info.plist` 中看到了 `UIApplicationSceneManifest`（如本文第二节实验的 `DemoAuditApp`），说明该应用采用了 iOS 13+ 的多场景架构，窗口与首屏控制器初始化逻辑可能从 `AppDelegate` 迁移到了此处。
4. **`-[MainViewController viewDidLoad]`**：顺着 `didFinishLaunchingWithOptions:` 或 `Info.plist` 的 `UIMainStoryboardFile` 找到的首页控制器，点击按钮后的响应函数一般以 `IBAction` 对应的 `onSubmitTapped:`、`loginButtonPressed:` 等方法名出现在同一类下。

### 3. 容易被漏掉的“隐蔽零号入口”（Pre-`main` Execution）

在分析高对抗样本（防调试、加固壳或恶意代码）时，有两类代码会在 **`main()` 执行之前**就由 `dyld` 偷偷运行：
- **`__DATA,__mod_init_func` 节中的 C/C++ 构造函数**（编译时使用 `__attribute__((constructor))` 声明）；
- **Objective-C 类的 `+[ClassName load]` 类方法**（只要类被加载进运行时，无需创建实例就会自动执行）。

在 Ghidra 的 **Program Trees** 面板点击 `__mod_init_func`，或在 Symbol Tree 搜索 `load`，花 10 秒钟排雷，就能避免遗漏反调试或运行时方法交换（Method Swizzling）的隐蔽初始化逻辑！

---

## 五、两条腿走路：结合 Defined Strings 与 XREFs 提速分析（07:33–08:57）

在视频的 **07:33（`Finding Strings`）** 环节，LaurieWired 给出了从另一个维度切入的经典技巧：**不要只盯着代码从头往下硬啃，要同步利用字符串进行“自底向上”定位！**

操作步骤：
1. 在 Ghidra 顶部菜单打开 **`Window → Defined Strings`**；
2. 利用窗口底部的 **Filter（过滤框）** 搜索高价值特征词：
   - 网络与协议特征：`http://`、`https://`、`POST`、`/api/`、`User-Agent`；
   - 敏感系统 API / 权限特征：`CNContactStore`（通讯录）、`Keychain`、`UDID`、`deviceToken`、`CLLocationManager`（定位）；
   - 界面文案特征：登录按钮提示、报错弹窗文字。
3. 选中命中的字符串后，在 Listing 视图查看右侧的 **`XREF[...]`（交叉引用）**，或者选中标签按下快捷键 **`Ctrl + Shift + F`**（Show References to），直接双击跳回引用该字符串的 Objective-C 方法中！

### 本课复盘：iOS `.ipa` 静态逆向标准 6 步工作流（07:49 `Recap`）

结合本课全流程，对照原视频 **07:49（`Recap`）**，我们总结出 **iOS `.ipa` 静态逆向标准 6 步工作流**：

| 步骤 | 核心操作 | 关键产出 / 目标 |
| :--- | :--- | :--- |
| **1. 安全检视** | `unzip -l` 预览归档结构，绝不盲目全量解压 | 排除路径穿越风险，确认 `Payload/*.app/` 路径 |
| **2. 解读清单** | 仅提取并用 `plistlib` / `plutil` 解析 `Info.plist` | 获取 **`CFBundleExecutable`**、权限说明、Scene/Storyboard 配置 |
| **3. 验证二进制** | 提取主程序，检查 Mach-O 魔数与 `LC_ENCRYPTION_INFO_64` | 确认架构（ARM64/Fat）且 `cryptid == 0` 未加密 |
| **4. 导入分析** | 拖入 Ghidra（Fat 文件选 ARM64 切片），启用 ObjC 分析器 | 自动重建 Objective-C 类树与 `objc_msgSend` 调用 |
| **5. 追踪入口链** | `entry` → `UIApplicationMain` 第 4 参 → `AppDelegate` / `SceneDelegate` | 定位 `didFinishLaunchingWithOptions:` 与预加载 `+load` |
| **6. 字符串交叉** | 检索 `Window → Defined Strings` + `XREFs` | 快速直达网络请求、配置解析与敏感数据访问核心方法 |

---

## 课后动手小练习

### 练习 1：从十六进制文件头快速诊断 Mach-O 文件
你在分析三个不同来源提取出的 iOS 二进制文件时，用 `xxd -l 16` 查看它们的文件头魔数字节（前 4–8 字节）分别得到如下结果：
- 样本 A：`cf fa ed fe`
- 样本 B：`ca fe ba be`
- 样本 C：`62 70 6c 69 73 74 30 30`（ASCII 为 `bplist00`）

请分别判断这三个文件的真实格式，以及在导入 Ghidra 时各自应当如何处理？

<details><summary>点击查看参考答案与解析</summary>

1. **样本 A（`cf fa ed fe`）**：
   - 小端序解读为 `0xFEEDFACF`，即标准的 **64 位小端 Mach-O 二进制**（现代 iOS ARM64 主程序）。
   - **Ghidra 处理**：可直接拖入项目窗口导入分析（同时留意检查 `LC_ENCRYPTION_INFO_64` 的 `cryptid` 是否为 `0`）。

2. **样本 B（`ca fe ba be`）**：
   - 大端序解读为 `0xCAFEBABE`，表示 **Fat / Universal 通用二进制**（注意：Java `.class` 文件魔数也是 `0xCAFEBABE`，但在 iOS `.app` 主程序语境下是 Mach-O Fat Header，其第 4–7 字节表示包含的架构切片数量，如 `00 00 00 02` 表示 2 个架构）。
   - **Ghidra 处理**：导入时选择 **Open File System（作为文件系统容器打开）**，从中挑选 `ARM64` 切片单独导入，避免直接当作原始字节加载导致解析失败。

3. **样本 C（`bplist00`）**：
   - 这是 **Apple 二进制属性列表文件（Binary Property List）**，常见于 `Info.plist` 或缓存配置文件，并不是可执行代码！
   - **处理方式**：不需要导入 Ghidra；使用 macOS 的 `plutil -p` 或跨平台 Python `plistlib.loads()` 即可直接还原可读键值内容。

</details>

### 练习 2：为什么找到了 `entry` / `main()` 却还没真正摸到业务代码？
某位初学者把一个未加密的 iOS ARM64 Mach-O 导入 Ghidra 后，在 `entry` 函数里只看到了 `objc_autoreleasePoolPush`、`NSStringFromClass` 和 `UIApplicationMain`，总共不到 15 行反编译代码，他困惑地以为“程序逻辑是不是被加壳隐藏了”。请你向他解释这一正常现象，并列出接下来应当检查的 **3 个真实入口位置**。

<details><summary>点击查看参考答案与解析</summary>

- **原因解释**：
  - iOS GUI 应用基于事件驱动的 UIKit 框架运行，`main()` 函数的职责只是启动自动释放池并调用 `UIApplicationMain(argc, argv, nil, delegateClassName)` 把进程控制权移交给系统事件循环（RunLoop），因此 `main()` 本身几乎不包含业务逻辑，这完全是正常现象，并非加壳。
- **接下来必查的 3 个真实入口位置**：
  1. **应用代理启动回调**：根据 `UIApplicationMain` 第 4 个参数指向的类（常见为 `AppDelegate`），在 Ghidra Symbol Tree 的 `Classes` 中找到 `-[AppDelegate application:didFinishLaunchingWithOptions:]`（以及 iOS 13+ 场景化应用中的 `-[SceneDelegate scene:willConnectToSession:options:]`）。
  2. **主界面视图控制器**：结合 `Info.plist` 的 `UIMainStoryboardFile` 或 `didFinishLaunchingWithOptions:` 中设置的 `rootViewController`，定位对应控制器的 `viewDidLoad` 及交互事件方法。
  3. **`main()` 之前的隐蔽初始化点**：排查 Program Trees 中的 `__DATA,__mod_init_func`（C 构造函数表）与 Symbol Tree 中的 Objective-C `+load` 类方法，确保没有漏掉抢先执行的初始化或反调试逻辑。

</details>

### 练习 3：动手运行并扩展 IPA 安全巡检脚本
请运行本文第二节的 `inspect_ipa_lab.py`，然后尝试在脚本中增加两项实用蓝队检测功能：
1. 若 `Info.plist` 中存在 `UIApplicationSceneManifest`，自动打印出所有注册的 `UISceneDelegateClassName`；
2. 增加对 `LC_LOAD_DYLIB`（命令常量 `0x0C`）或加密状态的告警输出，模拟将 `cryptid` 改为 `1` 时脚本能否准确发出 FairPlay 加密警告。

<details><summary>点击查看参考答案与解析</summary>

1. **提取 `UISceneDelegateClassName` 的核心代码片段**：
   ```python
   scene_manifest = info.get("UIApplicationSceneManifest", {})
   scene_cfgs = scene_manifest.get("UISceneConfigurations", {})
   for role, cfg_list in scene_cfgs.items():
       for cfg in cfg_list:
           delegate_cls = cfg.get("UISceneDelegateClassName")
           if delegate_cls:
               print(f"[+] 发现 SceneDelegate 入口类 ({role}): {delegate_cls}")
   ```
   运行在本文教学样本上会输出：
   `[+] 发现 SceneDelegate 入口类 (UIWindowSceneSessionRoleApplication): SceneDelegate`

2. **验证 FairPlay 加密检测**：
   - 将脚本中构造 `lc_enc` 的第 5 个字段 `cryptid` 从 `0` 改为 `1`：`lc_enc = struct.pack("<IIIIII", 0x2C, 24, 0x4000, 0x8000, 1, 0)`。
   - 重新运行后，输出变为：
     `[Cmd 1] LC_ENCRYPTION_INFO_64: cryptid = 1 -> 已 FairPlay 加密 (需先合规脱壳/解密)`
   - 这样在批量分析多个 `.ipa` 样本时，无需逐个打开 Ghidra 就能在 1 秒内筛选出哪些二进制可以直接进入静态分析流水线。

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[使用 Ghidra 分析 Android Native（JNI / .so）代码](./03-ghidra-android-native.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一站：[主线推荐下一站](../04-ost2-dbg1102-ghidra/01-installation-and-setup.md)

> [!TIP]
> **🧭 你已掌握跨平台逆向方法论与 Ghidra 脚本基础！**
>
> - **主线推荐下一站**：[进入 **3.4 OST2 Ghidra 调试器系统课（5 课）**](../04-ost2-dbg1102-ghidra/01-installation-and-setup.md)

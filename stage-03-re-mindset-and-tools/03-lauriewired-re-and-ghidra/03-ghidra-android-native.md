# 使用 Ghidra 分析 Android Native（JNI / .so）代码（Ghidra Analysis of Android Native Code）

> 📍 **当前位置**：[首页](../../README.md) › [🧭 通关向导](../../LEARNING-PATH.md) › [阶段 3](../README.md) › [3.3 逆向方法论与 Ghidra 脚本（LaurieWired）](./README.md) › 第 3 / 4 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [阶段 3：建立逆向思维 + 核心免费工具（Ghidra / GDB）](../README.md) |
> | **所属课程** | [3.3 逆向方法论与 Ghidra 精选实战 — LaurieWired](./README.md)（第 3 / 4 课） |
> | **原视频 / 课程直达** | [YouTube 原视频：Ghidra Analysis of Android Native Code](https://www.youtube.com/watch?v=ODWBEtZHB6Q) |
> | **时长 / 章节范围** | 13:56（覆盖 00:00–13:56 全 18 个时间戳：APK 解包与 `lib/` 目录结构、Ghidra 创建项目与 ELF 导入分析、JNI 静态命名与 `JNI_OnLoad` 动态注册、`JNIEnv` 函数指针表机制与 Oracle JNI 规范、导入 `jni_all.gdt` 还原反编译可读性） |
> | **前置知识** | Android APK 基本组成与 Java/Kotlin 基础、C 语言结构体与函数指针（`struct` / 双重指针解引用）、ELF 共享库（`.so`）概念、Ghidra CodeBrowser 基础操作 |
> | **资料溯源与严谨度标注** | 基于本集原视频元数据（含全部 18 个精确时间戳、视频简介所列 Oracle JNI 规范与 `Ayrx/JNIAnalyzer` 的 `jni_all.gdt` 链接及示例家族元数据）与 Android NDK/JNI 官方规范编写，原视频中 XLoader 样本的逐帧画面与具体地址偏移请对照原视频；本文全部 C/Java 教学代码、ELF 符号表及反汇编输出均基于本地自建无害教学示例实测验证 |

> [!NOTE]
> 本课是 LaurieWired「Android Native 代码逆向」系列的第 2 集（前导第 1 集聚焦于 Java/DEX 层如何加载并调用 Native 库，本集则深入 `.so` 二进制内部）。原视频以安全分析平台公开存档的 Android 银行木马家族 **XLoader** 样本（SHA-256：`02c08ec2675abe6e09691419dd1a281194879c6e393de1cdfb150b864378d921`）为教学背景。本文全程站在**大学移动安全与蓝队静态恶意软件分析视角**展开，所有实操均使用本地无害教学代码复现原理，切勿在未隔离环境中运行来源不明的真实恶意样本。

## 本节学习目标

1. 理解 Android APK 中 `lib/<ABI>/lib*.so` 的目录架构与 ABI 架构差异，知道为何 Android 原生库本质上就是 Linux **ELF 共享对象**，并能正确将其导入 Ghidra 进行自动分析。
2. 掌握 Java 与 Native C/C++ 之间通过 **JNI（Java Native Interface）** 通信的两种绑定机制：**静态注册（`Java_<包名>_<类名>_<方法名>`）** 与 **动态注册（`JNI_OnLoad` + `RegisterNatives`）**，能够在被 `strip` 裁剪后的 `.so` 中精准定位入口。
3. 彻底理解 `JNIEnv *` 指向 `JNINativeInterface` 函数指针表的双重间接寻址原理，能够看懂反编译窗口中 `(**(code **)(*param_1 + 0x548))(...)` 这类偏移调用背后的真实含义。
4. 熟练掌握在 Ghidra 的 **Data Type Manager** 中导入 `jni_all.gdt` 类型库、对函数首参执行 **Retype Variable**（重设类型为 `JNIEnv *` 或 `JavaVM *`）的标准工作流，瞬间将晦涩的偏移指针还原为清晰的 JNI API 调用，并建立 Java 与 Native 层的双向交叉追踪能力。

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **APK (Android Package)** | Android 安装包 | 本质是 ZIP 归档，内含 `AndroidManifest.xml`、`classes.dex`、`res/` 以及存放原生库的 `lib/` 目录 |
| **ABI (Application Binary Interface)** | 应用二进制接口 | 决定目标 CPU 指令集与调用约定，Android `lib/` 下常见 `arm64-v8a`、`armeabi-v7a`、`x86`、`x86_64` 四个子目录 |
| **Native Library (`.so`)** | 原生共享库 | 由 C/C++（NDK）编译生成的 Linux ELF 共享对象（Shared Object），以 `lib<name>.so` 命名并由 `System.loadLibrary("<name>")` 加载 |
| **ELF (Executable and Linkable Format)** | 可执行与可链接格式 | Linux 与 Android 原生层通用的二进制格式，以魔数 `7f 45 4c 46`（`\x7fELF`）开头 |
| **JNI (Java Native Interface)** | Java 原生接口 | JVM / Android ART 虚拟机提供的标准桥接规范，允许 Java/Kotlin 代码与 C/C++ 原生代码双向互调 |
| **`JNIEnv *`** | JNI 环境指针 | 每个线程独享的 JNI 接口句柄，C 语言中定义为 `const struct JNINativeInterface **`，指向包含 200+ 个标准函数的虚表 |
| **`JavaVM *`** | Java 虚拟机指针 | 进程级全局虚拟机接口句柄，作为 `JNI_OnLoad` 的第一个参数传入，用于调用 `GetEnv` 获取当前线程的 `JNIEnv *` |
| **Static Registration** | JNI 静态注册 | 依靠严格命名规则 `Java_<包名>_<类名>_<方法名>` 导出动态符号，ART 在首次调用时自动按名称解析 |
| **Dynamic Registration (`JNI_OnLoad`)** | JNI 动态注册 | 库加载时由 ART 自动回调 `JNI_OnLoad`，再经 `RegisterNatives` 传入 `JNINativeMethod` 结构体数组完成映射，隐藏导出名 |
| **`JNINativeMethod`** | JNI 原生方法映射结构 | 三元组 `{name, signature, fnPtr}`，将 Java 方法名、类型签名（如 `"(I)I"`）与 C 函数真实地址显式绑定 |
| **GDT (Ghidra Data Type Archive)** | Ghidra 数据类型归档 | 扩展名为 `.gdt` 的预编译 C 结构体/类型库文件；导入 `jni_all.gdt` 可让 Ghidra 识别全部 JNI 结构体与函数表偏移 |
| **Retype Variable (`Ctrl+L`)** | 重设变量类型 | Ghidra 反编译视图核心快捷键，将未识别的 `long * param_1` 改为 `JNIEnv *` 后可自动解析所有表偏移调用 |
| **Dynamic Symbol Table (`.dynsym`)** | 动态符号表 | 供动态链接器与 ART 查找导出函数的最小符号表；即使 `.so` 被 `strip`，`JNI_OnLoad` 与静态 JNI 导出函数仍必留存于此 |

---

## 一、拆解 APK 与 `lib/` 目录：Native 代码藏在哪里？（00:00–03:37）

### 1. 为什么 Android 应用与恶意样本要把核心逻辑放进 Native 层？

大多数 Android 应用使用 Java 或 Kotlin 开发，编译后打包进 APK 中的 `classes.dex`（Dalvik 字节码）。由于字节码保留了完整的类名、方法名与类型信息，使用 JADX 等反编译工具往往能还原出接近原始源码的 Java 代码。

因此，出于**性能优化**（音视频编解码、游戏引擎、加密库）或**安全对抗与逆向防护**目的，许多商业 App 与移动恶意软件（例如本集视频分析背景中的 XLoader 样本）都会将关键校验、密钥派生、协议加解密或核心控制逻辑下沉到 C/C++ 编写的原生动态库（`.so`）中，再通过 **JNI** 与 Java 层交互。

在静态分析中，分析人员必须在 Java 层（JADX）与 Native 层（Ghidra）之间来回穿梭，整体双向映射架构如下：

```mermaid
flowchart LR
    A["APK 安装包 (ZIP 归档)"] --> B["classes.dex (Java/Kotlin 字节码)"]
    A --> C["lib/ABI/lib*.so (Linux ELF 原生库)"]
    B -->|"System.loadLibrary 加载库"| D["ART 虚拟机 JNI 桥接层"]
    B -->|"调用 native 声明的方法"| D
    D -->|"方式 1: 静态按名查找 Java_包_类_方法"| E["Native 导出函数 (.dynsym)"]
    D -->|"方式 2: 触发 JNI_OnLoad 调用 RegisterNatives"| F["Native 隐藏函数 (内部静态符号)"]
    E -->|"通过 JNIEnv* 回调 Java 类/字符串/方法"| B
    F -->|"通过 JNIEnv* 回调 Java 类/字符串/方法"| B
```

### 2. 打开样本、APK 内部结构与 `lib/` 文件夹详解（00:46 / 01:30 / 02:26）

对照原视频 **00:46（`Opening Sample`）** 与 **01:30（`APK Contents`）**，APK 文件本质上是一个标准的 **ZIP 压缩包**。在安全隔离环境中，我们可以先用 `unzip -l` 预览包内目录，而不急着盲目解压所有资源文件：

```bash
# 仅列出 APK 目录结构，筛选出所有 .so 原生库文件（示例命令）
unzip -l sample.apk | grep -E "AndroidManifest|classes.*\.dex|lib/"
```

随后原视频在 **02:26（`What is the Lib folder?`）** 专门介绍了 `lib/` 文件夹的作用——典型包含 Native 代码的 APK 目录布局如下：

```text
sample.apk (ZIP)
├── AndroidManifest.xml          # 应用清单（权限、组件、入口 Activity）
├── classes.dex                  # Java/Kotlin 编译后的 DEX 字节码
├── META-INF/                    # APK 签名与校验元数据
├── res/                         # 布局、图标、字符串资源
└── lib/                         # 存放各 CPU 架构对应的 ELF 原生共享库
    ├── arm64-v8a/               # 64 位 ARM（现代主流真机，AArch64）
    │   └── libnative_demo.so
    ├── armeabi-v7a/             # 32 位 ARM（旧设备或兼容模式）
    │   └── libnative_demo.so
    ├── x86/                     # 32 位 Intel x86（常见于传统安卓模拟器）
    │   └── libnative_demo.so
    └── x86_64/                  # 64 位 Intel/AMD x86-64（现代桌面模拟器）
        └── libnative_demo.so
```

> [!TIP]
> **逆向视角衔接（ABI 选型策略）**：当一个 APK 的 `lib/` 目录下同时提供 `arm64-v8a`、`armeabi-v7a`、`x86` 和 `x86_64` 时，它们通常是由**同一份 C/C++ 源码**针对不同架构交叉编译出来的。静态分析时优先检查哪个？
> 1. 优先用 `file` 命令查看各架构 `.so` 是否被 `strip`（极少数老旧打包流程中可能某个架构漏掉 strip，白送全部调试符号！）；
> 2. 若全部被 strip 且逻辑等价，如果你刚学完阶段 2 的 x86-64 汇编，挑选 **`x86_64`** 或 **`arm64-v8a`**（64 位寄存器规整、反编译质量通常优于 32 位 ARM Thumb 混合指令）会大幅降低入门门槛；但注意在分析高级恶意样本时，仍需确认各 ABI 文件大小与逻辑是否一致，防止个别架构被植入差异化逻辑。

---

## 二、ELF？在我的手机里？——把 `.so` 导入 Ghidra 并启动分析（03:37–06:35）

原视频中有一个极具共鸣的章节标题：**“Elfs? In my computer?”（04:42）**。很多初学移动逆向的同学常感到意外：为什么 Android 应用里的 `.so` 文件，在 `file` 命令和 Ghidra 里会被识别为 **ELF**？

原因非常本质：**Android 操作系统底层运行的就是 Linux 内核**。Google 的 Android NDK（Native Development Kit）使用 Clang/LLVM 工具链将 C/C++ 代码编译为标准 **Linux ELF Shared Object（共享目标文件，`.so`）**，通过 Android 动态链接器 `/system/bin/linker64`（32 位为 `linker`）加载到进程地址空间。

### 1. 构建本地可复现教学 `.so` 样本

由于我们不依赖原视频的恶意样本画面，下面在本地构建一个**完全无害、严格对齐 Oracle JNI 函数表真实偏移**的 C 语言教学库 `libnative_demo.so`，让你用 Linux 下自带的 `gcc` 就能编译并直接导入 Ghidra 复现本课全流程！

先创建精简 JNI 头文件 `mini_jni.h`（保留与真实 Android NDK `jni.h` 一致的结构体槽位偏移）：

```c
/* mini_jni.h：严格对齐 Oracle JNI 规范关键函数表索引的本地教学头文件 */
#ifndef MINI_JNI_H
#define MINI_JNI_H

#include <stdint.h>
#include <stddef.h>

/* JNI 基础跨平台类型定义 */
typedef uint8_t  jboolean;
typedef int32_t  jint;
typedef void*    jobject;
typedef jobject  jclass;
typedef jobject  jstring;

/* JNIEnv 是指向 JNINativeInterface 结构体指针的指针（双重指针） */
struct JNINativeInterface;
typedef const struct JNINativeInterface *JNIEnv;

/* JavaVM 是指向 JNIInvokeInterface 结构体指针的指针 */
struct JNIInvokeInterface;
typedef const struct JNIInvokeInterface *JavaVM;

/* 动态注册所需的 {Java方法名, JNI签名, C函数指针} 结构体 */
typedef struct {
    const char *name;
    const char *signature;
    void       *fnPtr;
} JNINativeMethod;

/* 关键槽位完全对齐官方 jni.h 的索引编号（64位下每槽位占 8 字节） */
struct JNINativeInterface {
    void *reserved_0_5[6];
    /* 索引 6：FindClass -> 64位偏移 6 * 8 = 0x30 */
    jclass (*FindClass)(JNIEnv *env, const char *name);
    void *pad_7_168[162];
    /* 索引 169：GetStringUTFChars -> 64位偏移 169 * 8 = 0x548 */
    const char *(*GetStringUTFChars)(JNIEnv *env, jstring str, jboolean *isCopy);
    /* 索引 170：ReleaseStringUTFChars -> 64位偏移 170 * 8 = 0x550 */
    void (*ReleaseStringUTFChars)(JNIEnv *env, jstring str, const char *chars);
    void *pad_171_214[44];
    /* 索引 215：RegisterNatives -> 64位偏移 215 * 8 = 0x6b8 */
    jint (*RegisterNatives)(JNIEnv *env, jclass clazz, const JNINativeMethod *methods, jint nMethods);
};

struct JNIInvokeInterface {
    void *reserved_0_5[6];
    /* 索引 6：GetEnv -> 64位偏移 6 * 8 = 0x30 */
    jint (*GetEnv)(JavaVM *vm, void **penv, jint version);
};

#define JNI_VERSION_1_6 0x00010006
#define JNI_OK          0
#define JNI_ERR         (-1)
#endif
```

接着编写 `native_demo.c`，同时演示**静态注册函数**与 **`JNI_OnLoad` 动态注册函数**：

```c
/* native_demo.c：演示 JNI 静态注册、JNIEnv 函数表调用与 JNI_OnLoad 动态注册 */
#include "mini_jni.h"
#include <string.h>

/* 1. 静态注册方法：对应 Java 类 com.example.secapp.NativeBridge 的 verifyToken(String) */
jboolean Java_com_example_secapp_NativeBridge_verifyToken(
    JNIEnv *env,         /* 参数 1：始终为当前线程的 JNIEnv 指针 */
    jobject thiz,        /* 参数 2：实例方法为 this 对象，静态方法为 jclass */
    jstring inputToken   /* 参数 3：Java 传入的第一个实际参数 String */
) {
    (void)thiz;
    /* 通过 JNIEnv 函数表将 Java String 转为只读 C 字符串 */
    const char *raw = (*env)->GetStringUTFChars(env, inputToken, NULL);
    if (raw == NULL) {
        return 0;
    }
    /* 模拟无害的本地校验逻辑 */
    int matched = (strcmp(raw, "SAFE-AUDIT-2026") == 0);
    /* 使用完毕必须释放，避免 JVM/ART 内存泄漏 */
    (*env)->ReleaseStringUTFChars(env, inputToken, raw);
    return (jboolean)matched;
}

/* 2. 动态注册的目标函数：使用 static 修饰，被 strip 后完全不出现在符号表中 */
static jint internal_check_flags(JNIEnv *env, jobject thiz, jint flags) {
    (void)env;
    (void)thiz;
    return (flags & 0x0F) == 0x05 ? 1 : 0;
}

/* 注册映射表：将 Java 方法 checkEnvFlags(int) 绑定到 internal_check_flags */
static const JNINativeMethod gMethods[] = {
    { "checkEnvFlags", "(I)I", (void *)internal_check_flags }
};

/* 3. JNI_OnLoad：Java 层执行 System.loadLibrary("native_demo") 时由 ART 自动调用 */
jint JNI_OnLoad(JavaVM *vm, void *reserved) {
    (void)reserved;
    JNIEnv *env = NULL;

    /* 通过 JavaVM 函数表索引 6（GetEnv）获取当前线程 JNIEnv* */
    if ((*vm)->GetEnv(vm, (void **)&env, JNI_VERSION_1_6) != JNI_OK || env == NULL) {
        return JNI_ERR;
    }
    /* 查找目标 Java 类：注意路径分隔符使用 '/' 而非 '.' */
    jclass clazz = (*env)->FindClass(env, "com/example/secapp/NativeBridge");
    if (clazz == NULL) {
        return JNI_ERR;
    }
    /* 批量注册动态原生方法 */
    if ((*env)->RegisterNatives(env, clazz, gMethods, 1) < 0) {
        return JNI_ERR;
    }
    return JNI_VERSION_1_6;
}
```

在终端中编译并模拟发布版执行 `strip`，观察符号变化：

```bash
# 编译为位置无关的 ELF 共享库（与 Android NDK 产物格式一致）
gcc -O1 -shared -fPIC native_demo.c -o libnative_demo.so

# 生成模拟线上发布包的裁剪版本（移除本地调试符号 .symtab）
cp libnative_demo.so libnative_demo_stripped.so
strip --strip-unneeded libnative_demo_stripped.so

# 查看文件类型与导出符号差异
file libnative_demo_stripped.so
readelf -Ws libnative_demo_stripped.so | grep -E "Symbol|Java_|JNI_OnLoad|internal_"
```

实测输出如下：

```text
libnative_demo_stripped.so: ELF 64-bit LSB shared object, x86-64, version 1 (SYSV), dynamically linked, BuildID[sha1]=be4a0dd7a3e2d9d2dea4c4621c12c80bd5fb8f7c, stripped
Symbol table '.dynsym' contains 9 entries:
     7: 00000000000011b3   160 FUNC    GLOBAL DEFAULT   14 JNI_OnLoad
     8: 000000000000114a   105 FUNC    GLOBAL DEFAULT   14 Java_com_example_secapp_NativeBridge_verifyToken
```

请重点观察这个极其关键的现象：**即使执行了 `strip` 删光了 `.symtab`，导致 `internal_check_flags` 彻底“隐身”，但 `.dynsym`（动态符号表）中依然必须保留 `JNI_OnLoad` 与 `Java_com_example_secapp_NativeBridge_verifyToken`**——否则 Android 运行时根本找不到入口！

### 2. 在 Ghidra 中创建项目并导入 `.so`

对照原视频 **04:10–06:35** 的步骤，标准 Ghidra 导入操作非常简洁：

1. **创建项目**：打开 Ghidra，选择 `File → New Project → Non-Shared Project`，指定项目目录与名称（如 `AndroidNativeLab`）。
2. **导入 ELF 文件**：将解压出的 `libnative_demo_stripped.so`（或目标 APK 中对应架构的 `.so`）直接拖入项目窗口，或点击 `File → Import File...`。
3. **核对架构与格式**：在弹出窗口中确认：
   - **Format**：`Executable and Linking Format (ELF)`
   - **Language**：根据实际 `.so` 架构自动识别（例如真机常见 `AARCH64:LE:64:v8A:default` 或 `ARM:LE:32:v8:default`；本机示例为 `x86:LE:64:default:gcc`）。
4. **打开 CodeBrowser 并运行自动分析（05:32 `Analyzing`）**：双击导入的文件启动 CodeBrowser，在提示 *"...has not been analyzed. Would you like to analyze it now?"* 时点击 **Yes**，保持默认分析器勾选（若目标为 ARM/AArch64，确保 ARM/ELF 相关分析器已启用），点击 **Analyze**，等待右下角进度条归零。

---

## 三、定位入口函数：静态命名规范与 `JNI_OnLoad`（06:35–07:54）

自动分析完成后，第一步不是漫无目的地翻看几千个无名 `FUN_xxxx` 函数，而是立刻打开左侧 **Symbol Tree（符号树）** 展开 **`Exports`**（导出表）或 **`Functions`**，使用底部过滤框搜索两个关键词：

### 1. 关键词一：`Java_`（静态注册入口）

在 Java 侧声明的 `native` 方法：

```java
package com.example.secapp;

public class NativeBridge {
    static {
        // 加载 libnative_demo.so（自动去掉前缀 lib 和后缀 .so）
        System.loadLibrary("native_demo");
    }

    // 静态注册方法
    public native boolean verifyToken(String inputToken);

    // 动态注册方法
    public native int checkEnvFlags(int flags);
}
```

当不使用动态注册时，C 函数名必须严格遵循 Oracle JNI 静态命名规范：

```text
Java_<包名(点换下划线)>_<类名>_<方法名>
  │          │             │       │
  ▼          ▼             ▼       ▼
Java_  com_example_secapp_ NativeBridge_ verifyToken
```

> [!TIP]
> **逆向视角衔接（特殊字符转义规则）**：如果 Java 包名、类名或方法名本身就包含下划线 `_`，JNI 规范会将其转义为 **`_1`**（例如方法名 `check_key` 在符号表中会变成 `..._check_1key`）；遇到方法重载（Overloading）时，函数名末尾还会拼接双下划线 `__` 加上参数类型签名编码。在 JADX 中定位到 `native` 声明后，按此规则去 Ghidra 符号树搜索几乎百发百中。

### 2. 关键词二：`JNI_OnLoad`（动态注册入口，07:38 `JNI Onloading`）

如果你在 `Exports` 中搜索 `Java_` 却颗粒无收，或者只看到寥寥几个无关函数，**99% 的情况是开发者或恶意软件作者采用了动态注册**（这正是 XLoader 等现代 Android 恶意软件隐藏核心函数的惯用手法）。

此时立即在 `Exports` 中搜索 **`JNI_OnLoad`**！每当 Java 层调用 `System.loadLibrary()` 时，ART 虚拟机都会优先查找并执行该 `.so` 导出的 `JNI_OnLoad(JavaVM *vm, void *reserved)`。顺着 `JNI_OnLoad` 往下追踪：
- 找到 `GetEnv` 获取 `JNIEnv *`；
- 找到 `FindClass` 获取目标 Java 类名字符串（如 `"com/example/secapp/NativeBridge"`）；
- 找到 `RegisterNatives` 传入的第三个参数（即 `JNINativeMethod` 结构体数组地址 `gMethods`），点击进入该数组内存地址，就能把**所有隐藏的匿名函数（如 `FUN_00101139`，对应源码中的 `internal_check_flags`）与 Java 方法名一一对应起来**！

---

## 四、读懂 JNI 底层：为什么反编译全是晦涩的指针偏移？（07:54–10:11）

在原视频 **08:07（`What is the JNI?`）** 中，LaurieWired 先从整体架构回顾了 JNI 的定位：JNI（Java Native Interface）正是 JVM / Android ART 虚拟机与底层 C/C++ 原生代码之间的标准桥接规范。但打开刚刚在 Ghidra 中找到的 `Java_com_example_secapp_NativeBridge_verifyToken` 或 `JNI_OnLoad` 时，初学者的第一反应往往是“满头问号”。

先看看刚才用 `objdump -d -M intel libnative_demo.so` 实测得到的真实机器指令片段：

```asm
; Java_com_example_secapp_NativeBridge_verifyToken 核心片段
1158:  mov    rbx, rdi                    ; rdi = 参数 1 (JNIEnv *env)，保存到 rbx
115b:  mov    r13, rdx                    ; rdx = 参数 3 (jstring inputToken)
115e:  mov    rax, QWORD PTR [rdi]        ; 解引用一次：rax = *env (JNINativeInterface 函数表首地址)
1161:  mov    edx, 0x0                    ; 第 3 参 isCopy = NULL
1166:  mov    rsi, r13                    ; 第 2 参 str = inputToken
1169:  call   QWORD PTR [rax+0x548]       ; 查表偏移 0x548 (169 * 8) -> 调用 GetStringUTFChars！
...
1189:  mov    rax, QWORD PTR [rbx]        ; 再次取出函数表指针 *env
1195:  call   QWORD PTR [rax+0x550]       ; 查表偏移 0x550 (170 * 8) -> 调用 ReleaseStringUTFChars！
```

同样，在 `JNI_OnLoad` 中你会看到三次连续的间接偏移调用：

```asm
; JNI_OnLoad 核心片段
11d6:  mov    rax, QWORD PTR [rdi]        ; rdi = JavaVM *vm，取 JNIInvokeInterface 表
11d9:  mov    edx, 0x10006                ; JNI_VERSION_1_6
11de:  call   QWORD PTR [rax+0x30]        ; 查表偏移 0x30 (6 * 8) -> (*vm)->GetEnv
...
11ee:  mov    rax, QWORD PTR [rdi]        ; rdi = env，取 JNINativeInterface 表
11f1:  lea    rsi, [rip+0xe30]            ; 指向字符串 "com/example/secapp/NativeBridge"
11f8:  call   QWORD PTR [rax+0x30]        ; 查表偏移 0x30 (6 * 8) -> (*env)->FindClass
...
1207:  mov    rax, QWORD PTR [rdi]        ; 再次取 JNINativeInterface 表
120a:  mov    ecx, 0x1                    ; nMethods = 1
120f:  lea    rdx, [rip+0x2bda]           ; 指向 gMethods 数组 (JNINativeMethod[])
1216:  call   QWORD PTR [rax+0x6b8]       ; 查表偏移 0x6b8 (215 * 8) -> (*env)->RegisterNatives
```

因为默认情况下 Ghidra 并不知道 `param_1` 的类型是 `JNIEnv *`，所以 Ghidra 的 **Decompiler（反编译窗口）** 最初只能将其机械翻译为下面这样极难阅读的伪代码：

```c
/* 导入 JNI 类型库之前，Ghidra 默认反编译出的原始伪代码（难以阅读） */
ulong Java_com_example_secapp_NativeBridge_verifyToken
                (long *param_1, undefined8 param_2, undefined8 param_3) {
    char *__s1;
    int iVar1;
    ulong uVar2;

    /* 满屏都是双重指针与神秘魔数偏移 0x548 / 0x550！ */
    __s1 = (char *)(**(code **)(*param_1 + 0x548))(param_1, param_3, 0);
    if (__s1 == (char *)0x0) {
        uVar2 = 0;
    } else {
        iVar1 = strcmp(__s1, "SAFE-AUDIT-2026");
        (**(code **)(*param_1 + 0x550))(param_1, param_3, __s1);
        uVar2 = (ulong)(iVar1 == 0);
    }
    return uVar2;
}
```

### 彻底看穿 `JNIEnv *` 的双重指针内存模型（08:46 / 09:20）

为什么一定是 `(**(code **)(*param_1 + 0x548))`？对照原视频 **08:46（`Oracle JNI Reference`）** 查阅 [Oracle 官方 JNI Functions Reference](https://docs.oracle.com/javase/7/docs/technotes/guides/jni/spec/functions.html) 规范，并结合 **09:20（`Native Pointer to the JNI Env`）** 对原生 `JNIEnv` 指针的拆解，可以看到 `JNIEnv` 在内存中采用经典的双重间接跳转表（类似 C++ 对象的虚函数表 `vtable`）：

```text
  栈/寄存器中的 param_1
 ┌─────────────────────┐
 │ JNIEnv *env         │  (1) 传入函数的第一个参数（指针的指针）
 └──────────┬──────────┘
            │ 第一次解引用: *env
            ▼
 ┌─────────────────────┐
 │ JNINativeInterface* │  (2) 指向 ART 虚拟机维护的全局 JNI 函数表
 └──────────┬──────────┘
            │ 加上固定偏移: + (Index * sizeof(void*))
            ▼
 ┌─────────────────────────────────────────────────────────────────┐
 │ JNINativeInterface 函数指针表（64 位下每项 8 字节，32 位下 4 字节） │
 ├─────────┬──────────┬──────────┬─────────────────────────────────┤
 │ Index 0 │  +0x000  │  +0x000  │ reserved0                       │
 │  ...    │   ...    │   ...    │ ...                             │
 │ Index 6 │  +0x030  │  +0x018  │ FindClass(env, name)            │
 │ Index 33│  +0x108  │  +0x084  │ GetMethodID(env, cls, name, sig)│
 │ Index167│  +0x538  │  +0x29c  │ NewStringUTF(env, bytes)        │
 │ Index169│  +0x548  │  +0x2a4  │ GetStringUTFChars(env, str, ...)│  ◄── 本例调用
 │ Index170│  +0x550  │  +0x2a8  │ ReleaseStringUTFChars(...)      │  ◄── 本例调用
 │ Index215│  +0x6b8  │  +0x35c  │ RegisterNatives(env, cls, m, n) │  ◄── JNI_OnLoad
 └─────────┴──────────┴──────────┴─────────────────────────────────┘
```

搞懂了这张图，你就拥有了“手算查表”的硬核底层直觉：
- 在 **64 位 `.so`（`arm64-v8a` / `x86_64`）** 中：把汇编或伪代码里的偏移量**除以 8**（例如 `0x6b8 / 8 = 215`），对照 Oracle JNI 规范表即可知道是 `RegisterNatives`；
- 在 **32 位 `.so`（`armeabi-v7a` / `x86`）** 中：把偏移量**除以 4**（例如 `0x35c / 4 = 215`），同样对应 `RegisterNatives`。

当然，真正做大型逆向时绝不可能每次都靠手动拿计算器除以 8——这就是下一节导入 JNI 符号库的威力所在！

---

## 五、一键还原可读性：在 Ghidra 中导入 `jni_all.gdt` 类型库（10:11–13:11）

原视频最精华的效率秘技（10:11 `Importing Symbols`）在于：**借助社区现成的 Ghidra Data Type Archive（`.gdt`）文件，让 Ghidra 自动认识所有 JNI 结构体与函数表偏移**。

### 1. 获取 `jni_all.gdt` 数据类型归档

原视频简介中推荐了安全研究员 Ayrx 维护的开源项目 `JNIAnalyzer` 中的预编译类型库：
- 下载地址：<https://github.com/Ayrx/JNIAnalyzer/blob/master/JNIAnalyzer/data/jni_all.gdt>（在 GitHub 页面点击 **Download raw file** 保存到本地任意固定目录，例如 `~/ghidra_types/jni_all.gdt`）。

> [!WARNING]
> **常见坑点与避坑指南（架构位宽与 GDT 匹配）**：
> 1. **切勿在网页直接右键“链接另存为”保存 GitHub 预览页 HTML**！下载后务必用 `file jni_all.gdt` 确认它是二进制数据文件（或大小约数百 KB）而非 `HTML document`，否则 Ghidra 会报错无法打开归档。
> 2. **区分 32 位与 64 位类型库**：`JNINativeInterface` 中每个成员都是指针，32 位下每槽位占 4 字节，64 位下占 8 字节。如果你加载的 `.gdt` 与当前 `.so` 位宽不匹配（例如把 32 位 GDT 套用到 `arm64-v8a` 64 位 `.so` 上），所有偏移都会错位一半，导致反编译显示出完全错误的 JNI 函数名！`jni_all.gdt` 中通常按类型名或目标架构准备了对应定义；若发现解析出的函数名与参数个数明显对不上（比如 `FindClass` 传了 4 个参数），请立刻检查当前架构位宽并用偏移除以 4/8 抽查一条函数验证（如 `0x6b8` 必须是 `RegisterNatives`）。
> 3. **记得给 `JNI_OnLoad` 的首参设为 `JavaVM *` 而非 `JNIEnv *`**！很多新手把所有函数首参一律改成 `JNIEnv *`，结果 `JNI_OnLoad` 中 `(*vm)->GetEnv`（偏移 `0x30`）会被误显示为 `(*env)->FindClass`（因为巧合的是两张表的索引 6 偏移都是 `0x30`！），这是 Android Native 逆向中最经典的“张冠李戴”陷阱。

### 2. 在 Ghidra 中加载 `.gdt` 并重设函数参数类型

操作仅需四步：

1. **打开类型库归档**：在 Ghidra CodeBrowser 左下角的 **Data Type Manager** 面板右上角，点击下拉小三角菜单 → 选择 **`Open File Archive...`** → 选中你下载好的 `jni_all.gdt`。成功后左侧列表会出现 `jni_all` 节点。
2. **重设常规 JNI 方法参数类型**：回到 Decompiler 窗口，双击或选中 `Java_com_example_secapp_NativeBridge_verifyToken` 的第一个参数 `param_1`，按下快捷键 **`Ctrl + L`**（或右键 → **Retype Variable**），输入 **`JNIEnv *`** 并回车；顺手可将 `param_2` 改为 `jobject`、`param_3` 改为 `jstring`（并按 `L` 重命名为 `env`、`thiz`、`inputToken`）。
3. **重设 `JNI_OnLoad` 参数类型**：跳转到 `JNI_OnLoad`，将 `param_1` 的类型设为 **`JavaVM *`**（重命名为 `vm`），并将接收 `GetEnv` 输出的局部变量设为 **`JNIEnv *`**（重命名为 `env`）。
4. **瞬间见证反编译视图“脱胎换骨”**：

```c
/* 导入 jni_all.gdt 并执行 Retype Variable 后的 Ghidra 反编译效果 */
jboolean Java_com_example_secapp_NativeBridge_verifyToken
                (JNIEnv *env, jobject thiz, jstring inputToken) {
    char *raw;
    int cmp_ret;
    jboolean result;

    /* 0x548 与 0x550 自动还原为精准的 JNI API 名称！ */
    raw = (*(*env)->GetStringUTFChars)(env, inputToken, (jboolean *)0x0);
    if (raw == (char *)0x0) {
        result = 0;
    } else {
        cmp_ret = strcmp(raw, "SAFE-AUDIT-2026");
        (*(*env)->ReleaseStringUTFChars)(env, inputToken, raw);
        result = (jboolean)(cmp_ret == 0);
    }
    return result;
}
```

### 3. 串联 Java 与 Native 的双向追踪与已定义方法定位（11:50–13:11）

还原 JNI 符号后，你会频繁在 Native 代码里看到 Native 反向调用 Java 的经典组合拳：

```c
/* Native 回调 Java 方法的标准四步模式（逆向高频特征） */
jclass    cls = (*env)->FindClass(env, "com/example/secapp/ConfigManager");
jmethodID mid = (*env)->GetStaticMethodID(env, cls, "getEndpoint", "(I)Ljava/lang/String;");
jstring   url = (jstring)(*env)->CallStaticObjectMethod(env, cls, mid, 1);
const char *s = (*env)->GetStringUTFChars(env, url, NULL);
```

对照原视频 **12:25（`Defined Methods`）** 对已定义方法的梳理，顺着这组模式，你可以轻松完成 **Java ↔ Native 双向闭环分析**：
- **Java → Native**：在 JADX 搜索 `System.loadLibrary` 与 `native` 关键字 → 找到对应 `.so` 与方法名 → 到 Ghidra 查 `Java_*` 或 `JNI_OnLoad` 中的 `RegisterNatives` 表。
- **Native → Java**：在 Ghidra 的 **Defined Strings** 中或反编译后的 `FindClass` / `GetMethodID` / `GetFieldID` 调用处，读取字符串参数里的 Java 类路径与方法签名（如 `"(Ljava/lang/String;)Z"` 表示接收 1 个 `String` 并返回 `boolean`）→ 切回 JADX 精准定位被 Native 秘密操控的 Java 方法！

常用 JNI 类型签名速查表（读懂 `JNINativeMethod.signature` 与 `GetMethodID` 必备）：

| JNI 签名符 | 对应 Java 类型 | 示例与含义 |
| :--- | :--- | :--- |
| `Z` / `B` / `I` / `J` | `boolean` / `byte` / `int` / `long` | `(IJ)Z` 表示 `(int, long) -> boolean` |
| `V` | `void` | `()V` 表示无参无返回值 |
| `L包/类;` | 引用类型对象（注意末尾分号） | `Ljava/lang/String;` 表示 `String` |
| `[` | 一维数组前缀 | `[B` 表示 `byte[]`，`[Ljava/lang/String;` 表示 `String[]` |

> [!TIP]
> **逆向视角衔接（恶意软件分析高频关注点）**：在蓝队分析像 XLoader 这样的 Android 恶意样本时，重点审查 `JNI_OnLoad` 注册表、`FindClass("dalvik/system/DexClassLoader")`（Native 层动态加载隐藏 DEX 载荷）、以及围绕 `GetStringUTFChars` / `GetByteArrayElements` 的字符串解密函数——这些往往是脱掉 Java 层壳与提取 C2 配置的核心切入点。

---

## 六、本课完整分析流程速查清单（13:11 Recap）

| 阶段 | 核心动作 | 推荐工具 / 快捷键 |
| :--- | :--- | :--- |
| **1. 解包与筛选** | 预览 APK 内的 `lib/<ABI>/` 目录，识别架构并提取目标 `.so` | `unzip -l`、`file`、`readelf -Ws` |
| **2. 导入分析** | 新建 Ghidra 项目，确认 ELF 格式与 CPU 架构后运行 Auto Analysis | Ghidra CodeBrowser |
| **3. 定位入口** | 在 Symbol Tree → `Exports` 搜索 `Java_`（静态）与 `JNI_OnLoad`（动态） | Symbol Tree 过滤框 |
| **4. 修复 JNI 符号** | 导入 `jni_all.gdt`，对普通函数首参设 `JNIEnv *`，对 `JNI_OnLoad` 首参设 `JavaVM *` | Data Type Manager、`Ctrl+L` |
| **5. 双向交叉印证** | 解析 `RegisterNatives` 的 `JNINativeMethod` 表，并顺着 `FindClass` / `GetMethodID` 回跳 Java 层 | JADX + Ghidra Decompiler |

---

## 课后动手小练习

### 练习 1：解析静态导出符号与 JNI 方法签名
假设你在分析一个 `arm64-v8a` 架构的 Android `.so` 文件时，在 Ghidra 的 `Exports` 中看到了如下导出函数名，并在 `JNI_OnLoad` 的 `JNINativeMethod` 数组中看到了第二条动态注册记录：
1. 导出符号：`Java_org_sec_lab_Auth_1Util_verifyPin`
2. 动态注册三元组：`{ "decryptConfig", "([BLjava/lang/String;)Z", 0x00104a20 }`

请写出：
- 第 1 条对应的完整 Java 包名、类名与方法名；
- 第 2 条对应的 Java `native` 方法声明。

<details><summary>点击查看参考答案与解析</summary>

1. **静态导出符号还原**：
   - 去掉固定前缀 `Java_` 后剩余 `org_sec_lab_Auth_1Util_verifyPin`。
   - 根据 JNI 转义规则，`_1` 代表原始标识符中的下划线 `_`，其余单个 `_` 代表包名/类名/方法名之间的分隔符。
   - 因此还原结果为：
     - **包名**：`org.sec.lab`
     - **类名**：`Auth_Util`
     - **方法名**：`verifyPin`

2. **动态注册 Java 声明还原**：
   - 签名 `([BLjava/lang/String;)Z` 拆解如下：
     - 括号内为参数列表：`[B` 代表 `byte[]`，`Ljava/lang/String;` 代表 `String`。
     - 括号后为返回值：`Z` 代表 `boolean`。
   - 因此对应的 Java 声明为：
     ```java
     public native boolean decryptConfig(byte[] data, String key);
     ```
   - 在 Ghidra 中直接按 `G` 跳转到地址 `0x00104a20`，将函数首参重设为 `JNIEnv *` 即可开始分析其原生解密逻辑。

</details>

### 练习 2：为什么手算偏移能帮你揪出“误用类型”的 Bug？
某位同学在分析一个 **64 位 `arm64-v8a`** 的 `.so` 文件时，在 `JNI_OnLoad` 中看到第一条间接调用的偏移是 `+0x30`，他忘记修改参数类型，误将 `JNI_OnLoad` 的第一个参数 `param_1` 设为了 `JNIEnv *`，结果 Ghidra 将该调用反编译为：
`(*(*env)->FindClass)(env, &local_env, 0x10006);`
请结合本课讲授的指针表原理，解释为什么会出现这个错觉，以及正确的修复步骤是什么？

<details><summary>点击查看参考答案与解析</summary>

- **原因分析**：
  - `JNI_OnLoad` 的标准原型是 `jint JNI_OnLoad(JavaVM *vm, void *reserved)`，其第一个参数实际是 **`JavaVM *`**（指向 `JNIInvokeInterface` 函数表），而不是 `JNIEnv *`。
  - 巧合的是，在 `JNIInvokeInterface` 中，**`GetEnv`** 恰好位于**索引 6**（64 位下偏移 `6 × 8 = 0x30`）；而在 `JNINativeInterface` 中，**`FindClass`** 也恰好位于**索引 6**（64 位下偏移同样为 `0x30`）！
  - 此外，还可以从参数特征一眼识破错误：`FindClass` 只接收 2 个参数（`env` 和字符串指针），而这里传入了 3 个参数且第 3 个参数是 `0x10006`（即 `JNI_VERSION_1_6`），这正是 `GetEnv(vm, &env, JNI_VERSION_1_6)` 的典型签名。
- **正确修复步骤**：
  1. 在 Ghidra 反编译窗口选中 `JNI_OnLoad` 的第一个参数，按 `Ctrl + L` 将其类型更正为 **`JavaVM *`**（并命名为 `vm`）。
  2. 将接收第 2 个参数的栈变量 `local_env` 类型设为 **`JNIEnv *`**。
  3. 之后再对该函数内使用 `local_env` 的地方观察，后续偏移 `0x30` 才会正确解析为 `(*env)->FindClass`，偏移 `0x6b8` 会正确解析为 `(*env)->RegisterNatives`。

</details>

### 练习 3：动手编译并导入 Ghidra 实操复现
请将本文第二节的 `mini_jni.h` 与 `native_demo.c` 复制到本地临时目录，使用 `gcc -O1 -shared -fPIC` 编译出 `libnative_demo.so` 并执行 `strip --strip-unneeded`，随后导入 Ghidra 完成以下任务：
1. 在未导入 `jni_all.gdt` 前，记录 `Java_com_example_secapp_NativeBridge_verifyToken` 中两条间接调用的十六进制偏移值；
2. 导入 `jni_all.gdt` 并对两个导出函数分别执行 `Retype Variable`，验证所有 JNI 函数名是否准确还原；
3. 通过 `JNI_OnLoad` 中 `RegisterNatives` 的第 3 个参数，定位到被 `strip` 隐藏的 `internal_check_flags` 函数并阅读其位运算逻辑。

<details><summary>点击查看参考答案与解析</summary>

1. **导入前偏移验证**：
   - 64 位编译产物中，两条调用偏移分别为 **`0x548`**（`169 × 8`）和 **`0x550`**（`170 × 8`）。
2. **导入后还原验证**：
   - 在 `Data Type Manager` 打开 `jni_all.gdt` 后，对 `verifyToken` 首参设 `JNIEnv *`，两条调用将立即还原为 `GetStringUTFChars` 与 `ReleaseStringUTFChars`。
   - 对 `JNI_OnLoad` 首参设 `JavaVM *`，三条间接调用将依次还原为 `GetEnv`、`FindClass` 与 `RegisterNatives`。
3. **定位被隐藏的动态注册函数**：
   - 双击 `RegisterNatives` 第 3 参对应的全局地址（即源码中的 `gMethods`），在 Listing 视图或按 `Ctrl+L` 将该地址设为 `JNINativeMethod` 结构体，即可看到：
     - `name` 指向字符串 `"checkEnvFlags"`
     - `signature` 指向字符串 `"(I)I"`
     - `fnPtr` 指向一个无名函数（如 `FUN_00101139`）
   - 双击 `fnPtr` 目标地址，反编译视图显示 `return (uint)((param_3 & 0xf) == 5);`，即完整还原了隐藏逻辑！

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[Ghidra 自动化脚本编写：成倍加速逆向分析](./02-ghidra-scripting.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[在 Ghidra 中定位 iOS 应用的程序入口点](./04-ghidra-ios-entrypoint.md)

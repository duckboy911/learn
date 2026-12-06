# 不安全反序列化深度解析与防御实战（Insecure deserialization）

> 📍 **当前位置**：[首页](../../README.md) › [🧭 通关向导](../../LEARNING-PATH.md) › [补充支线](../README.md) › [W.5 PortSwigger Web 安全实验室（32 专题）](./README.md) › 第 24 / 32 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [补充支线：Web / JavaScript 逆向方向](../README.md) |
> | **所属课程** | [W.3 PortSwigger Web Security Academy（全 32 个官网专题）](./README.md)（第 22 / 32 课） |
> | **原课程直达** | [Insecure deserialization — PortSwigger Web Security Academy](https://portswigger.net/web-security/deserialization) |
> | **时长 / 章节范围** | PortSwigger 官网专题（涵盖序列化与反序列化底层原理、跨语言序列化格式特征、不安全反序列化与对象注入成因、属性篡改/类型混淆/魔术方法与 Gadget 链架构机理、工程级防御与 Burp 排查流程） |
> | **前置知识** | 完成 [21 Server-side template injection](./21-server-side-template-injection.md)，了解面向对象编程中的类、对象实例、私有字段与生命周期回调概念，熟悉 HTTP Cookie/Header 抓包与 Base64 编解码基础 |
> | **资料溯源与严谨度标注** | 基于 PortSwigger Web Security Academy 官网 Insecure deserialization 专题正文与大纲编写；文内生命周期回调对比、`pickletools` 静态字节码反汇编与 JSON + HMAC 防篡改实验均在本地 Python 无害教学环境中实测复现，严格采用原理剖析与蓝队防御视角，严禁对未授权目标执行任何测试 |

---

## 本节学习目标

学完本课，你将能够：

1. 准确阐明**序列化（Serialization / Marshalling / Pickling）**与**反序列化（Deserialization）**的底层机制，理解对象私有属性（除非显式声明 `transient`）在字节流中的持久化特征。
2. 在 Chrome DevTools 与 Burp Suite 抓包分析中，快速识别 PHP、Java、Ruby、Python、.NET 等主流语言原生序列化数据的文本或二进制魔数特征。
3. 深入理解不安全反序列化（又称**对象注入 / Object Injection**）的四类核心风险机理：属性篡改、弱类型混淆、任意类实例化触发魔术方法以及第三方依赖中的 **Gadget 链（Gadget Chain）**放大效应，并明白为何“反序列化完成后再校验类型”依然无效。
4. 通过本地无害 Python 实验，掌握用 `pickletools.dis()` 安全静态审视字节码的方法，并亲手对比原生反序列化与 **JSON 纯数据 + Verify-before-parse HMAC 签名**的防篡改效果。
5. 掌握企业级反序列化纵深防御体系：服务端保管状态、全面迁移至语言无关纯数据格式（JSON/Protobuf）、实施加密完整性保护，以及在遗留系统中使用严格类型白名单（如 Java `ObjectInputFilter` / PHP `allowed_classes => false`）。

---

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **Serialization** | 序列化 | 将内存中复杂的对象结构及其全部属性状态扁平化为线性字节流或字符串，便于网络传输、落盘或跨进程共享的过程 |
| **Deserialization** | 反序列化 | 将序列化后的字节流或字符串还原为内存中完整、可用的对象实例（精确恢复序列化时的属性状态）的逆向过程 |
| **Marshalling / Pickling** | 编组 / 封存 | 序列化在不同编程语言生态中的同义术语：Ruby 中常称 Marshalling，Python 中常称 Pickling |
| **Insecure Deserialization** | 不安全反序列化 | 应用程序直接对用户可控、未经完整性校验的外部数据执行原生反序列化，导致攻击者能够操纵对象状态或实例化任意类的高危漏洞 |
| **Object Injection** | 对象注入 | 不安全反序列化的别称，强调攻击者可将预期对象替换为应用运行环境中已加载的**任意其他类**的实例 |
| **Transient Field** | 瞬态（非序列化）字段 | 类声明中显式标记为不参与序列化的字段；未标记该属性的字段（包括 `private` 私有字段）均会被写入序列化流 |
| **Magic Method** | 魔术方法 / 生命周期钩子 | 对象在反序列化重建或销毁过程中由语言运行时自动回调的特殊方法（如 PHP `__wakeup`/`__destruct`、Java `readObject`、Python `__setstate__()` / `__new__()` / `__del__()`；注：Python `__reduce__()` 用于在序列化阶段构造 `REDUCE` 操作码，进而在反序列化执行该操作码时触发指定调用） |
| **Gadget** | 小部件（代码片段） | 应用程序自身或其第三方依赖库中原本合法、但当对象属性可控时可在魔术方法调用链中触发特定动作的既有代码片段 |
| **Gadget Chain** | Gadget 调用链 | 将类路径中多个独立无害的 Gadget 按属性引用关系串联起来，使反序列化自动回调逐级触发高危操作的组合机制 |
| **Type Juggling** | 类型混淆（弱类型比较） | 在 PHP 等弱类型语言中，通过修改反序列化后的字段类型触发松散比较（`==`）逻辑异常的风险模式 |
| **Verify-before-parse** | 先验签再解析 | 对客户端传回的任何结构化令牌，必须在进入反序列化或格式解析器之前先校验服务端 HMAC/数字签名完整性的核心原则 |
| **Look-ahead Deserialization** | 前瞻反序列化白名单 | 在底层反序列化器真正实例化类之前拦截类解析钩子（如 `resolveClass` / `ObjectInputFilter`），仅放行严格白名单内类的加固机制 |

---

## 一、序列化与反序列化的底层原理：对象如何变成字节流？

在面向对象编程（OOP）中，程序运行时的数据通常以树状或网状对象形态驻留在非连续的堆内存中。然而，当应用需要把一个复杂对象写入数据库、存入缓存、通过 HTTP Cookie 发给浏览器，或在微服务 RPC 接口之间传输时，底层通道只能收发**连续的字节序列（Sequential Stream of Bytes）**。

PortSwigger 官网清晰界定了这一对互补过程：
- **序列化（Serialization）**：把复杂数据结构（对象及其字段）转化为“扁平化”的线性字节流或文本格式，同时**完整保留对象的当前状态（所有属性及其赋值）**；
- **反序列化（Deserialization）**：把这份字节流重新还原成内存中与原对象状态完全一致的可用副本。

> **关键细节**：绝大多数语言的原生序列化器会保存对象的**全部属性——包括 `private` 私有字段**！只有当开发者在类定义中显式把某个字段声明为 `transient`（瞬态）或通过自定义排除逻辑过滤时，该字段才不会被写入字节流。

### 1.1 跨过“不可信边界”时会发生什么？

当序列化字节流只在服务端内部安全网络中流转时，它只是一个便捷的数据搬运工具；但一旦应用把序列化对象放进了**客户端可控载体**（如 HTTP Cookie、隐藏表单 `<input type="hidden">`、URL 参数或前端提交的 API 请求体），再在后续请求中直接反序列化，安全边界就瞬间崩塌了：

```mermaid
sequenceDiagram
    participant C as "客户端浏览器（不可信边界）"
    participant S as "后端 Web 应用"
    participant D as "原生反序列化器（运行时引擎）"
    S->>C: "Set-Cookie: session=序列化后的 User 对象"
    Note over C: "客户端可直接解码并篡改字段值，甚至替换为任意其他类"
    C->>S: "Cookie: session=被篡改的序列化字节流"
    S->>D: "直接调用 unserialize / readObject / pickle.loads"
    D-->>D: "按流重建对象并自动触发魔术方法（如 readObject / __setstate__）"
    D->>S: "返回意外类实例（外层类型检查此时才执行，可能已抛出异常）"
    Note over S: "即使业务抛出类型转换异常，魔术方法中的副作用早已完成！"
```

### 1.2 一眼看懂原生序列化格式：以 PHP 文本流为例

与纯二进制的 Java/Python 相比，PHP 的 `serialize()` 输出的是人类可读的文本格式，非常适合初学者直观理解“类型标记 + 长度 + 属性值”的扁平化结构：

```text
PHP 序列化文本:
  O:4:"User":2:{s:4:"name";s:5:"alice";s:7:"isAdmin";b:0;}

逐段拆解结构:
  O:4:"User":2:{ ... }   --> Object(对象)，类名长度 4 ("User")，包含 2 个属性
    ├── s:4:"name"       --> String(字符串)，属性名长度 4 ("name")
    │   s:5:"alice"      --> String(字符串)，属性值长度 5 ("alice")
    └── s:7:"isAdmin"    --> String(字符串)，属性名长度 7 ("isAdmin")
        b:0              --> Boolean(布尔值)，0 表示 false（1 表示 true）
```

观察上面的结构可以立刻发现：如果后端没有做任何完整性签名保护，任何人拿到这串文本后都能清楚读懂其中每一个字段的类型、长度和当前状态，甚至连类名 `"User"` 本身都暴露在客户端的掌控之中。

---

## 二、抓包与逆向视角：如何识别常见语言的序列化数据特征？

在前端 JS 逆向或 Web 接口安全审计中，第一步就是从海量 HTTP 请求头、Cookie 和报文体中快速嗅探出后端正在传输原生序列化对象。不同编程语言的序列化流拥有极具辨识度的**文本特征**或**二进制魔数（Magic Bytes）**：

| 编程语言 / 生态 | 典型序列化 API | 原始格式特征（十六进制魔数 / 文本特征） | 经 Base64 编码后的常见前缀 |
| :--- | :--- | :--- | :--- |
| **PHP** | `serialize()` / `unserialize()` | 人类可读文本：`O:<类名长度>:"<类名>":<属性数>:{...}` | `Tzo`（对应 `O:` 开头的对象流） |
| **Java** | `ObjectOutputStream` / `ObjectInputStream` | 二进制魔数 `AC ED 00 05`（Stream Magic + Version 5） | `rO0AB`（极高辨识度标志！） |
| **Ruby** | `Marshal.dump()` / `Marshal.load()` | 二进制版本头 `04 08`（Major 4, Minor 8） | `BAh` |
| **Python** | `pickle.dumps()` / `pickle.loads()` | 协议头 `\x80\x02` / `\x80\x03` / `\x80\x04` / `\x80\x05` | `gASV`（Protocol 4 常见前缀） / `gAN` |
| **.NET** | `BinaryFormatter`（微软已明确弃用） | 二进制头 `00 01 00 00 00 FF FF FF FF` | `AAEAAAD` |

> [!TIP]
> **Chrome DevTools 与 Burp 抓包速查技巧**：
> 在 Chrome DevTools 的 `Application -> Cookies`、`Network -> Headers` 或请求载荷中，如果遇到看似随机的长字符串，且末尾带有 `=` 或 URL 编码后的 `%3D`，**千万不要直接假设它是加密 Token**！
> 1. 先检查它是否以 `rO0AB`、`Tzo`、`BAh`、`gASV` 或 `AAEAAAD` 等特征开头；
> 2. 也可在 Burp Decoder（或 DevTools Console 中对非二进制文本使用 `atob(decodeURIComponent(val))`）执行一次只读解码；
> 3. 一旦确认接口在客户端和服务端之间直接来回传递未签名的原生对象字节流，就应立即在安全审计报告中将其列为高优先级审查对象。

---

## 三、不安全反序列化的成因与四类核心风险机理

### 3.1 为什么不安全反序列化在真实工程中屡禁不止？

根据 PortSwigger 官网分析，这类漏洞的产生通常源于开发团队对反序列化的两重常见误判：
1. **误把“编码/二进制格式”当成“安全防篡改”**：认为二进制字节流经过 Base64 编码后普通用户看不懂、改不动，因而省略了服务端签名验证；
2. **低估了“对象反序列化”与“纯数据解析”的鸿沟**：许多开发者以为反序列化只是把几个字段填进指定类里，完全没有意识到原生反序列化器会在**整个应用依赖生态（Classpath / 已加载命名空间）**中按流中指定的类名动态构造任意对象。

### 3.2 四类由浅入深的风险机理

从蓝队原理分析角度看，不安全反序列化带来的威胁分为四个递进层次：

1. **对象属性篡改（Modifying Object Attributes）**
   - 这是最直观的风险层。若服务端直接信任从客户端反序列化恢复的会话对象，将其中的角色标识（如 `isAdmin`、`role`）或用户标识（`username`）篡改后重新发送，服务端若未验证完整性签名，就会把普通用户当作管理员处理，直接引发**水平或垂直越权**。
2. **数据类型混淆（Modifying Data Types / Type Juggling）**
   - 在 PHP 等支持弱类型隐式转换的语言中，序列化格式显式携带了每个字段的类型标记（如 `s` 字符串、`i` 整数、`b` 布尔值）。如果后端业务代码在比对口令或校验令牌时错误使用了松散比较符 `==`（而非严格比较符 `===`），被篡改字段类型的反序列化对象可能绕过原本看似严密的认证判断。
3. **任意类实例化与魔术方法自动触发（Object Injection & Magic Methods）**
   - 这是不安全反序列化被称为**对象注入**的根本原因：原生反序列化器**不会只构造业务代码期望的那个类**，而是会照单全收地实例化当前运行环境中加载的**任意类**！
   - 更致命的是，许多语言在对象状态恢复或垃圾回收销毁阶段，会自动调用该类定义的生命周期**魔术方法（Magic Methods）**——例如 PHP 的 `__wakeup()` / `__destruct()`、Java 的 `readObject()`、Python 的 `__setstate__()` / `__new__()` / `__del__()`（注：Python 的 `__reduce__()` 用于在序列化阶段构造 `REDUCE` 操作码，进而在反序列化执行该操作码时触发指定调用）。
   - 因此，**即便业务代码在反序列化之后立刻检查对象类型并抛出类型异常，魔术方法中的敏感逻辑也早已在反序列化尚未结束前执行完毕**。
4. **Gadget 与 Gadget 链（Gadget Chains）的架构放大效应**
   - 现代 Web 项目往往引入数十甚至上百个第三方开源依赖库（如日志框架、集合工具包、模板引擎、ORM 框架）。哪怕业务自身代码写得再干净，只要类路径中存在若干可序列化的类，其中某些方法在特定属性受控时会调用另一对象的方法、进而触发文件操作或动态调用，这些原本无害的既有代码片段就被称为 **Gadget**。
   - 当多个 Gadget 依据属性嵌套关系首尾相连形成 **Gadget Chain（调用链）** 时，单次不安全反序列化操作就可能被级联放大为任意文件删除/读取、拒绝服务乃至服务端远程代码执行（RCE）。

> [!WARNING]
> **必须牢记的三大避坑红线**：
> 1. **“反序列化之后再做 `instanceof` / `isinstance` 类型检查”完全无法防御对象注入！** 因为类型校验位于 `readObject()` / `unserialize()` / `pickle.loads()` 返回之后，此时恶意构造对象的生命周期钩子早已触发。
> 2. **“只靠自定义混淆或 Base64 编码”提供零安全性！** 客户端持有的任何数据都默认可被完整解码与任意重写。
> 3. **分析未知样本时严禁直接执行反序列化！** 在逆向分析可疑的 Python `pickle`、Java 序列化流或 PHP 序列化文本时，必须采用**静态反汇编或结构解析工具**（例如下文演示的 Python 标准库 `pickletools.dis()`）只读查看操作码与类名，绝对不要在宿主机直接调用 `pickle.loads()` 去“看看里面是什么”。

---

## 四、本地无害教学实验：生命周期钩子、静态反汇编与 JSON + HMAC 防护

下面我们用纯 Python 标准库编写一个完全无害、零外部依赖的本地教学脚本 `deserialization_lab.py`，通过两组对比实验直观验证两件最重要的工程事实：

- **实验 A**：用无害的日志演示类 `AuditLifecycleDemo` 展示 `__setstate__` 如何在外层 `isinstance` 校验抛出错误**之前**被自动调用，同时演示如何用 `pickletools.dis()` 对字节流做**安全的静态字节码反汇编分析**；
- **实验 B**：演示如何将状态传输彻底重构为 **纯数据 JSON + Verify-before-parse HMAC-SHA256 签名 + 强类型 Schema 白名单**，并实测拦截客户端对 `role` 字段的篡改。

```python
import base64
import hashlib
import hmac
import json
import pickle
import pickletools


class ExpectedSession:
    """业务代码原本期望反序列化的普通会话类"""

    def __init__(self, username: str, role: str = "user"):
        self.username = username
        self.role = role


class AuditLifecycleDemo:
    """
    完全无害的教学演示类：
    仅在反序列化恢复对象状态时打印一行审计提示，绝不涉及任何系统调用，
    用于直观证明“生命周期魔术方法早于外层类型检查触发”。
    """

    def __init__(self, marker: str):
        self.marker = marker

    def __setstate__(self, state: dict):
        # pickle.loads() 执行 BUILD 操作码恢复对象属性时，会自动回调此魔术方法
        self.__dict__.update(state)
        print(f"  [!] 生命周期钩子 __setstate__ 已自动执行！恢复标记: {self.marker}")


def demo_unsafe_object_injection():
    print("=== 实验 A：为何“反序列化后再校验类型”依然无效 ===\n")

    # 1. 序列化一个与业务期望类完全不同的演示对象
    unexpected_obj = AuditLifecycleDemo(marker="lifecycle_triggered_before_type_check")
    raw_stream = pickle.dumps(unexpected_obj, protocol=4)
    print(f"[1] 序列化字节流 Base64 预览: {base64.b64encode(raw_stream).decode()}")

    # 2. 安全逆向技巧：使用 pickletools.dis() 静态反汇编字节码（只读解析，绝不构造对象！）
    print("\n[2] 使用 pickletools.dis() 静态审视字节流结构（安全只读分析）：")
    pickletools.dis(raw_stream)

    # 3. 模拟脆弱服务端：先调用 pickle.loads()，再通过 isinstance 校验类型
    print("[3] 模拟服务端先 pickle.loads()，后检查 isinstance(..., ExpectedSession)：")
    obj = pickle.loads(raw_stream)
    if not isinstance(obj, ExpectedSession):
        print(f"  [x] 业务类型校验拦截非法类型: 收到 {type(obj).__name__}，抛出 TypeError！")
        print("  [结论] 尽管业务抛出了异常，但上面的 __setstate__ 早已在异常抛出前完成执行！\n")


# ---- 实验 B：安全替代方案（JSON 纯数据 + Verify-before-parse HMAC 签名）----
# 注意：生产环境密钥必须从 KMS/安全环境变量读取，严禁硬编码在源码中
SERVER_SECRET = b"demo_only_rotate_in_kms_32bytes!"
ALLOWED_ROLES = {"user", "editor", "admin"}


def issue_signed_session(username: str, role: str) -> str:
    """签发无状态防篡改令牌：纯 JSON 载荷 + 服务端密钥 HMAC-SHA256 签名"""
    payload_dict = {"username": username, "role": role}
    payload_bytes = json.dumps(payload_dict, separators=(",", ":"), sort_keys=True).encode("utf-8")
    token_body = base64.urlsafe_b64encode(payload_bytes).decode("ascii")
    # 直接对编码后的传输体计算 HMAC，方便接收端做到“先验签、再解码、后解析”
    sig = hmac.new(SERVER_SECRET, token_body.encode("ascii"), hashlib.sha256).hexdigest()
    return f"{token_body}.{sig}"


def verify_and_parse_session(token: str) -> dict:
    """严格遵循 Verify-before-parse：先验签，再解码 JSON，最后强类型 Schema 校验"""
    if "." not in token:
        raise ValueError("令牌格式非法")
    token_body, received_sig = token.split(".", 1)

    # 1. 先验签：使用 hmac.compare_digest 恒定时间比对，阻断篡改与时序侧信道
    expected_sig = hmac.new(SERVER_SECRET, token_body.encode("ascii"), hashlib.sha256).hexdigest()
    if not hmac.compare_digest(expected_sig, received_sig):
        raise ValueError("签名校验失败：检测到数据篡改，拒绝解析！")

    # 2. 再解析纯数据 JSON（绝不实例化任意类，也不存在魔术方法回调）
    raw_json = base64.urlsafe_b64decode(token_body.encode("ascii")).decode("utf-8")
    data = json.loads(raw_json)

    # 3. 强类型 Schema 白名单校验（防止多余字段或意外类型）
    if not isinstance(data, dict) or set(data.keys()) != {"username", "role"}:
        raise ValueError("数据结构不符合 Schema 约束")
    if not isinstance(data["username"], str) or data["role"] not in ALLOWED_ROLES:
        raise ValueError("字段类型或枚举值非法")
    return data


def demo_safe_json_hmac():
    print("=== 实验 B：纯数据 JSON + HMAC 签名防御属性篡改 ===\n")
    valid_token = issue_signed_session("alice", "user")
    print(f"[1] 正常签发令牌: {valid_token}")
    print(f"[2] 正常验签解析: {verify_and_parse_session(valid_token)}")

    # 模拟客户端篡改载荷中的 role 为 admin，但因为没有服务端密钥只能保留原签名
    tampered_body = base64.urlsafe_b64encode(
        json.dumps({"username": "alice", "role": "admin"}, separators=(",", ":"), sort_keys=True).encode("utf-8")
    ).decode("ascii")
    original_sig = valid_token.split(".", 1)[1]
    tampered_token = f"{tampered_body}.{original_sig}"

    print(f"\n[3] 模拟客户端篡改载荷后的令牌: {tampered_token}")
    try:
        verify_and_parse_session(tampered_token)
    except ValueError as err:
        print(f"[4] 服务端防御拦截: {err}")


if __name__ == "__main__":
    demo_unsafe_object_injection()
    demo_safe_json_hmac()
```

### 运行命令与实测输出

在本地执行 `python3 deserialization_lab.py`，得到如下完整输出：

```text
=== 实验 A：为何“反序列化后再校验类型”依然无效 ===

[1] 序列化字节流 Base64 预览: gASVWwAAAAAAAACMCF9fbWFpbl9flIwSQXVkaXRMaWZlY3ljbGVEZW1vlJOUKYGUfZSMBm1hcmtlcpSMJWxpZmVjeWNsZV90cmlnZ2VyZWRfYmVmb3JlX3R5cGVfY2hlY2uUc2Iu

[2] 使用 pickletools.dis() 静态审视字节流结构（安全只读分析）：
    0: \x80 PROTO      4
    2: \x95 FRAME      91
   11: \x8c SHORT_BINUNICODE '__main__'
   21: \x94 MEMOIZE    (as 0)
   22: \x8c SHORT_BINUNICODE 'AuditLifecycleDemo'
   42: \x94 MEMOIZE    (as 1)
   43: \x93 STACK_GLOBAL
   44: \x94 MEMOIZE    (as 2)
   45: )    EMPTY_TUPLE
   46: \x81 NEWOBJ
   47: \x94 MEMOIZE    (as 3)
   48: }    EMPTY_DICT
   49: \x94 MEMOIZE    (as 4)
   50: \x8c SHORT_BINUNICODE 'marker'
   58: \x94 MEMOIZE    (as 5)
   59: \x8c SHORT_BINUNICODE 'lifecycle_triggered_before_type_check'
   98: \x94 MEMOIZE    (as 6)
   99: s    SETITEM
  100: b    BUILD
  101: .    STOP
highest protocol among opcodes = 4
[3] 模拟服务端先 pickle.loads()，后检查 isinstance(..., ExpectedSession)：
  [!] 生命周期钩子 __setstate__ 已自动执行！恢复标记: lifecycle_triggered_before_type_check
  [x] 业务类型校验拦截非法类型: 收到 AuditLifecycleDemo，抛出 TypeError！
  [结论] 尽管业务抛出了异常，但上面的 __setstate__ 早已在异常抛出前完成执行！

=== 实验 B：纯数据 JSON + HMAC 签名防御属性篡改 ===

[1] 正常签发令牌: eyJyb2xlIjoidXNlciIsInVzZXJuYW1lIjoiYWxpY2UifQ==.76bfb7c9b80e615534d44f876ea38d78b92d81c3625e273f1e447f883448d5d6
[2] 正常验签解析: {'role': 'user', 'username': 'alice'}

[3] 模拟客户端篡改载荷后的令牌: eyJyb2xlIjoiYWRtaW4iLCJ1c2VybmFtZSI6ImFsaWNlIn0=.76bfb7c9b80e615534d44f876ea38d78b92d81c3625e273f1e447f883448d5d6
[4] 服务端防御拦截: 签名校验失败：检测到数据篡改，拒绝解析！
```

**从逆向工程视角看 `pickletools.dis()` 输出**：
Python 的 `pickle` 实际上内置了一个小型栈式虚拟机（Stack-based VM）！无需执行任何代码，静态反汇编字节码就能一目了然地看到它先压入模块名 `'__main__'` 与类名 `'AuditLifecycleDemo'`，通过 `STACK_GLOBAL` 查找类，再执行 `NEWOBJ` 实例化对象，最后用 `BUILD` 指令注入属性并回调 `__setstate__`。这也直观解释了为什么反序列化任意字节流本质上等同于**让一台虚拟机去执行对方发来的指令序列**。

---

## 五、不安全反序列化的工程级防御体系与 Burp Suite 审计流程

对应 PortSwigger 官网 `How to prevent insecure deserialization vulnerabilities` 最佳实践，企业应从架构到代码落实以下四层防御策略：

### 5.1 首选架构方案：彻底消除不可信原生反序列化

1. **状态驻留服务端（Server-side Session）**：不要把整个序列化后的用户对象塞进 Cookie 发给客户端！浏览器只需保存一个密码学随机生成的高熵无意义 `SessionID`（设置 `HttpOnly`、`Secure`、`SameSite`），对象状态统一保存在服务端 Redis 或数据库中。
2. **改用语言无关的纯数据序列化格式**：如果接口或跨服务通信确实需要传输结构化数据，全面采用 **JSON**、**Protocol Buffers（Protobuf）** 等纯数据格式（仅序列化基本数据类型与键值结构，绝不包含可执行类信息），并配合严格字段 Schema 校验。
3. **Verify-before-parse 完整性签名**：对于必须托管在客户端的自包含状态令牌，必须使用服务端私密密钥生成 HMAC 或数字签名（或规范实现的签名 JWT/JWE），并在**调用任何解析器之前**先验证签名；严禁接受未签名数据或让客户端指定加密算法。

### 5.2 遗留系统过渡加固：严格白名单与依赖治理

如果某些历史遗留系统（尤其是老旧 Java RMI/JMX 或 PHP 业务）短期内确实无法移除原生反序列化，必须采取**反序列化前拦截（Look-ahead Allowlist）**与**攻击面压缩**：
- **Java（JDK 9+）**：配置全局或流级 `java.io.ObjectInputFilter`（或在旧版重写 `ObjectInputStream.resolveClass()`），采用**默认拒绝（Default Deny）+ 最小业务类白名单**策略，同时限制最大对象图深度与数组长度防止反序列化 DoS；
- **PHP**：调用 `unserialize($data, ['allowed_classes' => false])` 彻底禁用对象实例化（仅允许还原标量与数组），或将 `allowed_classes` 严格限定为不含危险魔术方法的极简数据类；
- **依赖治理（SCA）**：定期审计并移除项目中未使用的第三方依赖包，及时升级存在已知反序列化隐患的历史库版本，最大限度削减类路径中的潜在 Gadget 暴露面。

### 5.3 多语言高危反序列化 Sink 速查与 Burp Suite 排查流程

| 语言 | 危险原生反序列化 Sink | 推荐安全替代方案 |
| :--- | :--- | :--- |
| **Python** | `pickle.loads()`、`shelve`、`yaml.load()`（默认不安全加载器） | `json.loads()`、`yaml.safe_load()` |
| **PHP** | `unserialize($untrusted)`（未禁用 `allowed_classes`） | `json_decode($data, true)`，或强制 `allowed_classes => false` |
| **Java** | `ObjectInputStream.readObject()`、`XMLDecoder`、开启多态默认类型的 JSON 库 | Jackson/Gson 强类型绑定（禁用默认多态类型激活）+ `ObjectInputFilter` |
| **Ruby** | `Marshal.load()`、`YAML.load()`（旧版 Psych） | `JSON.parse()`、`YAML.safe_load()` |
| **.NET** | `BinaryFormatter`、`NetDataContractSerializer`、`TypeNameHandling.All` | `System.Text.Json` 强类型反序列化（微软已正式废弃 `BinaryFormatter`） |

> [!TIP]
> **逆向与静态代码审计联动视角**：在代码评审或审计二进制/反编译产物时，除了搜索上述原生反序列化 Sink，还要格外留意“披着 JSON/XML 外衣的多态反序列化配置”（例如 Java Jackson 的 `enableDefaultTyping`、.NET Newtonsoft.Json 的 `TypeNameHandling.All`）——只要 JSON 解析器允许外部报文通过 `@class` 或 `$type` 字段动态指定实例化类名，它就与原生对象反序列化一样存在对象注入风险。

在授权安全评估中，使用 **Burp Suite** 排查不安全反序列化的规范流程为：
1. **流量筛查（Proxy / HTTP History）**：检查所有 Cookie、隐藏表单、自定义 Header 和异步接口载荷，寻找 Base64/Hex 编码的序列化魔数特征（如 `rO0AB`、`Tzo`、`BAh`、`gASV`）；
2. **只读结构解码（Decoder）**：将可疑字段送入 Burp Decoder 进行 URL/Base64 解码，确认是否携带类名与对象结构；
3. **自动化扫描与代码核验（Burp Scanner + 源码审计）**：在授权范围内运行 Burp Scanner 辅助发现反序列化入口点，随后联动研发团队检查对应反序列化 Sink、确认是否存在签名校验缺失或类白名单缺失，最终通过迁移至 JSON + 签名机制完成根治与回归验证。

---

## 课后动手小练习

### 练习 1：代码审计——指出下述 Java 服务端会话读取代码的核心缺陷

某遗留 Java Web 应用将登录后的 `UserProfile` 对象序列化并 Base64 编码后存入名为 `profile` 的 Cookie。后端读取该 Cookie 时的校验代码如下：

```java
byte[] rawBytes = Base64.getDecoder().decode(cookieValue);
try (ObjectInputStream ois = new ObjectInputStream(new ByteArrayInputStream(rawBytes))) {
    Object obj = ois.readObject();
    if (!(obj instanceof UserProfile)) {
        throw new SecurityException("非法会话对象类型！");
    }
    return (UserProfile) obj;
}
```

开发者认为“已经写了 `if (!(obj instanceof UserProfile))` 拦截非 `UserProfile` 对象，所以绝对安全”。请指出该防御为何形同虚设，并给出两种不同层级的修复思路。

<details>
<summary>点击查看参考答案与解析</summary>

**防御失效的根本原因**：
1. **校验时机过晚（Post-deserialization Check）**：`ois.readObject()` 在返回 `obj` 之前，就已经按照字节流中的类描述完成了目标类的加载、实例化以及自定义 `readObject()` 等魔术方法回调。如果客户端发送了类路径中另一个恶意构造的类对象，其副作用在 `if (!(obj instanceof UserProfile))` 这行代码执行之前就已经触发了。
2. **缺乏完整性校验**：Cookie 本身未做 HMAC/数字签名保护，即便攻击者依然提交合法的 `UserProfile` 类，也可以直接篡改其内部属性（如 `role` 或 `userId`）实施越权。

**两种层级的修复思路**：
1. **根本治本方案（推荐）**：彻底废弃 Java 原生序列化 Cookie，改为**服务端 Session 存储（浏览器仅存随机 SessionID）**；若必须无状态存储，改为 **JSON 纯数据 + 服务端签名（HMAC/JWT）**，并在解析 JSON 前先验证签名。
2. **遗留系统过渡方案**：
   - 先对原始字节流执行 **HMAC 签名校验（Verify-before-parse）**，签名不通过直接丢弃，根本不进入 `ObjectInputStream`；
   - 同时为 `ObjectInputStream` 配置 JDK 9+ 的 **`ObjectInputFilter`**（或重写 `resolveClass`），采用严格白名单仅放行 `com.example.model.UserProfile` 及其必需的基础字段类型，对所有其他类直接返回 `Status.REJECTED`，在类实例化**之前**阻断任意对象注入。

</details>

### 练习 2：协议识别与安全重构——拆解抓包中的编码 Cookie

在一次授权审计中，你在 Chrome DevTools `Application -> Cookies` 中看到如下 Cookie 值：

```text
session=TzoxMToiU2Vzc2lvbkRhdGEiOjI6e3M6NDoidXNlciI7czo1OiJhbGljZSI7czo0OiJyb2xlIjtzOjQ6InVzZXIiO30%3D
```

1. 请依次做 URL 解码与 Base64 解码，说明它属于哪种语言的序列化格式，并解释解码后各字段的含义；
2. 如果要将其重构为安全的无状态客户端令牌，至少应落实哪三项核心设计？

<details>
<summary>点击查看参考答案与解析</summary>

**1. 解码与格式拆解**：
- 先将末尾的 `%3D` 执行 URL 解码得到 `=`，再进行 Base64 解码，还原出原始文本：
  ```text
  O:11:"SessionData":2:{s:4:"user";s:5:"alice";s:4:"role";s:4:"user";}
  ```
- **语言识别**：这是典型的 **PHP 原生序列化对象格式**（前缀 `Tzo` 对应 `O:`）。
- **结构含义**：表示一个名为 `SessionData`（类名长度 11）的对象，包含 2 个属性：字符串属性 `user = "alice"`（长度 5）与字符串属性 `role = "user"`（长度 4）。一旦后端直接对该未签名 Cookie 调用 `unserialize()`，就同时面临属性篡改越权与对象注入风险。

**2. 安全无状态令牌的三项核心设计**：
1. **用纯数据格式替代原生对象序列化**：改用标准 JSON（如 `{"user":"alice","role":"user","exp":1765000000}`），彻底消除类名元信息与 PHP 魔术方法触发面；
2. **强制服务端完整性签名与 Verify-before-parse**：使用服务端安全保管的密钥计算 HMAC-SHA256 签名（或规范校验算法的 JWT），后端收到请求后先恒定时间验签，签名非法立刻拒绝，绝不进入后续解析；
3. **补充时效控制与传输安全属性**：增加过期时间 `exp` 校验与强类型 Schema 检查，并为 Cookie 开启 `HttpOnly`、`Secure` 与 `SameSite` 属性。

</details>

### 练习 3：架构思考题——“自家业务类都很干净，为什么依然危险？”

某研发负责人表示：“我们仔细代码审计了公司自己写的所有业务类，里面没有任何 `__destruct`、`__wakeup` 或危险文件/命令操作。因此即便开放了原生反序列化接口，应该也不存在严重风险吧？” 请结合本课的**类路径（Classpath）**与 **Gadget 链**概念，解释这一观点为什么存在巨大安全盲区。

<details>
<summary>点击查看参考答案与解析</summary>

这一观点忽略了现代软件工程中**“攻击面等于整个运行环境已加载类的并集，而非仅仅是自研业务代码”**这一关键事实：

1. **反序列化器可访问整个运行环境的类路径**：无论 Java 的 Classpath、PHP 的 Composer Autoload 还是 Python 的 `sys.modules`/已安装包，只要第三方框架或开源库位于运行环境中，原生反序列化器就有能力实例化其中的任意可序列化类，完全不受“自研业务类是否干净”的限制。
2. **第三方依赖构成庞大的 Gadget 生态**：现代应用动辄依赖几十上百个第三方库（集合工具、日志组件、Web 框架、模板引擎等）。这些库中单个看似无害的类方法（Gadget）在属性受控时可以被串联成 **Gadget Chain**，在反序列化自动回调阶段逐级触发敏感操作（如文件读写、反射调用、网络请求或资源耗尽）。
3. **正确治理思路**：不能指望通过肉眼排查每个类的魔术方法来获得安全，而应从机制层面**杜绝反序列化不可信输入**——迁移到纯数据格式（JSON/Protobuf）+ 签名验证，并在必须使用原生反序列化的遗留场景中强制启用默认拒绝的类白名单（Allowlist）。

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[服务端模板注入深度解析与防御实战](./21-server-side-template-injection.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[OAuth 2.0 认证机制、典型缺陷剖析与纵深防御](./23-oauth.md)

# HTTP Cookie 机制、客户端状态篡改原理与服务端会话防御（HTTP Cookies — PicoCTF 2022 #35 'power-cookie'）

> 📍 **当前位置**：[首页](../../README.md) › [🧭 通关向导](../../LEARNING-PATH.md) › [补充支线](../README.md) › [W.4 Web 逆向与安全题解入门（PicoCTF Web）](./README.md) › 第 6 / 10 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [补充支线：Web / JavaScript 逆向方向](../README.md) |
> | **所属课程** | [W.5 Web 安全与逆向题解入门 — John Hammond PicoCTF 2022 Web](./README.md)（第 6 / 10 课） |
> | **原视频 / 课程直达** | [HTTP Cookies (PicoCTF 2022 #35 'power-cookie') — John Hammond (YouTube)](https://www.youtube.com/watch?v=XxmyvKCEG48&list=PL1H1sBF1VAKXlstTqPdp9L-CfyGoAu80J&index=6) |
> | **时长 / 章节范围** | 7:54（涵盖 HTTP 无状态协议与 Cookie 生命周期、明文权限 Cookie 信任边界缺陷、浏览器 DevTools 与 JS Hook 追踪、服务端会话与 HMAC 签名防御） |
> | **前置知识** | 完成 [05 Local File Inclusion](./05-local-file-inclusion-picoctf-2022-33-forbidden-paths.md)，熟悉 HTTP 请求与响应头结构、JavaScript 属性描述符基础以及 Chrome DevTools `Network` / `Application` 面板 |
> | **资料溯源与严谨度标注** | 基于本集原视频元数据与对应核心逆向技术原理编写，原样本逐帧细节与偏移请对照原视频；文内 Python 服务端会话/HMAC 签名对比实验、本地 HTTP Cookie 服务以及 Node.js 原型链 Hook 脚本均已在本地实测复现 |

---

## 本节学习目标

学完本课，你将能够：

1. 深刻理解 **HTTP 无状态协议（Stateless Protocol）** 的工作特性，完整掌握浏览器与服务器之间通过 `Set-Cookie` 响应头与 `Cookie` 请求头维持会话状态的协议流转过程。
2. 看穿 **明文客户端权限 Cookie** 架构的本质安全缺陷（Broken Access Control），精准区分 `HttpOnly`、`Secure`、`SameSite` 等浏览器属性各自能防御什么、**以及绝对不能防御什么**。
3. 熟练运用 **Chrome DevTools `Application`、`Network` 面板** 以及 **JavaScript `Document.prototype.cookie` 属性描述符 Hook**，快速判断 Cookie 是由服务端下发还是由前端脚本动态写入，并定位对应的读写代码调用栈。
4. 掌握生产级 Cookie 与会话安全设计：基于高熵随机令牌的 **服务端不透明会话（Opaque Session ID）** 与基于 `hmac.compare_digest` 的 **无状态 HMAC-SHA256 签名 Cookie** 防御实现。

---

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **Stateless Protocol** | 无状态协议 | HTTP 协议本身不记忆历史通信上下文；每次请求在传输层视角都是彼此独立的，因此必须借助 Cookie 或 Token 在往返报文中携带状态标识 |
| **HTTP Cookie** | HTTP 会话小饼干（状态键值对） | 遵循 RFC 6265 规范、由浏览器按域名与路径隔离存储的小型键值对数据，并在匹配后续请求时自动附加到请求头中发送回服务端 |
| **`Set-Cookie` Header** | 服务端下发 Cookie 响应头 | 服务端在 HTTP 响应中通知浏览器新增、更新或删除某个 Cookie，并可同时指定生命周期与安全属性（如 `HttpOnly`、`Secure`、`SameSite`） |
| **`Cookie` Header** | 客户端回传 Cookie 请求头 | 浏览器向匹配域名与路径发包时自动拼接的 `name1=val1; name2=val2` 请求头；与所有 HTTP 请求字段一样，它完全处于客户端可控范围内 |
| **`document.cookie`** | DOM Cookie 读写接口 | 浏览器暴露给页面 JavaScript 的字符串型属性访问器，用于读取或修改当前文档可见的**非 `HttpOnly`** Cookie |
| **`HttpOnly` Attribute** | 禁止脚本访问属性 | 为 Cookie 开启后，前端 JavaScript 无法通过 `document.cookie` 读取或改写该值，主要用于减轻 XSS 场景下的会话令牌窃取风险 |
| **`Secure` Attribute** | 仅限加密通道传输属性 | 指示浏览器仅在 HTTPS（或本地安全上下文）连接中发送该 Cookie，防止明文 HTTP 网络窃听导致会话泄露 |
| **`SameSite` Attribute** | 同站发送策略属性 | 控制跨站请求时浏览器是否自动携带该 Cookie（`Strict` / `Lax` / `None`），是防御跨站请求伪造（CSRF）的核心浏览器机制 |
| **Opaque Session ID** | 不透明随机会话标识 | 由服务端密码学随机数生成器产生的高熵无语义字符串，本身不含任何用户角色信息，仅作为查询服务端受信任会话存储的索引键 |
| **HMAC (Hash-based Message Authentication Code)** | 基于哈希的消息认证码 | 结合服务端私有密钥与加密哈希算法（如 SHA-256）生成完整性校验标签，任何未经密钥授权的字节篡改都会在验签阶段立即失败 |
| **Broken Access Control** | 访问控制失效 | 服务端未基于自身受信任的权威状态执行权限裁决，反而依赖客户端可直接篡改的字段（如明文角色 Cookie、隐藏表单项）导致越权访问 |

---

## 一、为什么 Web 需要 Cookie：HTTP 无状态协议与会话状态流转

HTTP 在设计之初是一种彻底的**无状态协议（Stateless Protocol）**：浏览器向服务器发出第 1 个请求和第 2 个请求之间，协议本身并不会自动记住“这两个请求来自同一个人”或“这个人刚刚已经点击了访客登录”。

为了在无状态协议之上支撑登录态、购物车、主题偏好与会话管理，Web 引入了 **HTTP Cookie（RFC 6265）** 机制。从协议视角看，Cookie 的完整生命周期只需要两个标准 HTTP 头部协同完成：

1. **服务端签发（`Set-Cookie` 响应头）**：服务端在 HTTP 响应中告诉浏览器“请替我保存这组键值对，并遵守这些安全属性”；
2. **浏览器持久化存储（Cookie Jar）**：浏览器按协议、域名与路径将其存入本地 Cookie 存储区；
3. **客户端自动回传（`Cookie` 请求头）**：此后浏览器只要向匹配的域名和路径发包，就会自动把对应键值对拼进 `Cookie` 请求头随包发回。

此外，浏览器还允许前端 JavaScript 在同一文档域下直接通过 `document.cookie` 读写未标记 `HttpOnly` 的 Cookie。下面这张流程图清晰对比了 Cookie 的两条产生路径以及服务端安全裁决的分叉点：

```mermaid
flowchart TD
    A["用户访问 Web 应用并触发会话初始化"] --> B{"Cookie 由谁生成"}
    B -- "路径 1：服务端响应 Set-Cookie 头" --> C["浏览器存入本地 Cookie Jar"]
    B -- "路径 2：前端 JS 赋值 document.cookie" --> C
    C --> D["后续请求自动携带 Cookie 请求头发往服务端"]
    D --> E{"服务端权限裁决架构分叉"}
    E -- "反面模式：直接信任明文角色 Cookie" --> F["客户端可控字段主导授权 导致访问控制失效"]
    E -- "安全模式 A：校验不透明 Session ID" --> G["仅按服务端 Session Store 查询权威角色"]
    E -- "安全模式 B：校验 HMAC 签名 Cookie" --> H["使用服务端密钥常量时间验签 篡改即拒绝"]
```

### Cookie 核心属性与浏览器安全边界速查表

每一条 `Set-Cookie` 响应头都可以携带多个以分号分隔的属性，准确理解它们的作用是 Web 逆向与防御的基本功：

| Cookie 属性 / 前缀 | 示例写法 | 实际作用 | 典型防御目标 |
| :--- | :--- | :--- | :--- |
| **`Expires` / `Max-Age`** | `Max-Age=3600` | 指定有效期（秒）；省略时为浏览器关闭即失效的会话 Cookie | 限制凭据长期滞留本地磁盘的风险窗口 |
| **`Path` / `Domain`** | `Path=/; Domain=example.test` | 限定浏览器在哪些路径与子域下自动附带该 Cookie | 遵循最小暴露面原则，避免向不相关子域泄漏令牌 |
| **`HttpOnly`** | `HttpOnly` | 禁止前端 JS 通过 `document.cookie` 读写该 Cookie | **降低 XSS 窃取会话令牌的危害**（注意：无法防止用户本人修改自己的请求头） |
| **`Secure`** | `Secure` | 仅允许在 HTTPS 加密连接中随请求发送 | 防止明文 HTTP 链路嗅探截获会话 |
| **`SameSite`** | `SameSite=Lax` / `Strict` | 控制跨站导航或第三方表单发起请求时是否携带 Cookie | **缓解跨站请求伪造（CSRF）**与跨站信息泄露 |
| **`__Host-` 前缀** | `__Host-sid=...` | 浏览器强制要求该 Cookie 必须同时具备 `Secure`、`Path=/` 且**不能指定 `Domain`** | 彻底防御同父域下其他受损子域发起的 Cookie 覆盖/投毒 |

---

## 二、明文权限 Cookie 的信任边界缺陷（'power-cookie' 核心安全机理）

对应 John Hammond 本课主题（PicoCTF 2022 `#35 'power-cookie'`），我们来看 Web 安全史上最常被初学者与老旧系统踩中的经典设计缺陷——**把未经完整性保护的权限标识直接交给客户端 Cookie 保管**。

设想一个典型的反面业务设计：页面上有一个“以访客身份继续”按钮，点击后前端 JavaScript（或后端响应）往浏览器里写入一条明文状态标志，例如某种表示角色或管理员开关的键值对（概念上类似 `role=guest` 或布尔型管理员标记）；当浏览器跳转到受限页面时，后端直接读取 `Cookie` 请求头里的这个明文值来决定是否放行特权内容。

站在系统架构与**信任边界（Trust Boundary）**视角审视，这种设计从根源上违反了安全第一公理——**绝不信任任何来自客户端边界之外的未经校验状态**：

```text
+--------------------------------------------------+        +------------------------------------------------+
|             不可信区域（Client Zone）            |        |            受信任区域（Server Zone）           |
|                                                  |        |                                                |
|  - 浏览器 DOM / 前端 JavaScript (document.cookie)|  HTTP  |  - 服务端私有密钥 (SECRET_KEY)                 |
|  - DevTools Application -> Cookies 面板          | =====> |  - 服务端会话存储 (Redis / 内存 Session Store) |
|  - 命令行 HTTP 工具 (curl) / 本地抓包调试器      | 请求头 |  - 权威权限裁决逻辑 (Authorization Engine)     |
|                                                  |        |                                                |
|  [用户完全掌控发往网络的每一个请求字节！]        |        |  [只能根据服务端记录或验签通过的载荷做裁决！]  |
+--------------------------------------------------+        +------------------------------------------------+
```

### 避开两个高频认知误区

在代码评审与自学入门阶段，以下两个误解出现频率最高，务必一次性彻底澄清：

1. **误区一：“给明文角色 Cookie 加上 `HttpOnly` 就安全了吗？”**
   **绝对不是！** `HttpOnly` 限制的是**网页内部运行的 JavaScript 代码**（防止第三方脚本或 XSS 漏洞通过 `document.cookie` 偷走别人的令牌），它**完全无法阻止** HTTP 客户端持有者通过浏览器存储管理器、拦截代理或命令行工具构造自定义 `Cookie` 请求头。只要服务端信任明文角色值，哪怕加上 `HttpOnly` 与 `Secure`，访问控制失效的根因依然存在。
2. **误区二：“把明文角色做一次 Base64 编码或 JSON 序列化放进 Cookie 就安全了吗？”**
   **同样不是！** Base64 是**无密钥的公开编码方式**，既不是加密（Encryption）也不是签名（MAC）。任何观察到该 Cookie 的人都能立刻解码出原始结构并重新编码。真正的防篡改必须依赖**只有服务端掌握密钥的密码学消息认证码（HMAC）或认证加密（AEAD）**，或者干脆把真实状态留在服务端数据库/缓存里，仅向客户端发放无语义的随机 Session ID。

> [!WARNING]
> **工程实践陷阱与合规声明**：
> 1. **永远不要把授权判断依据保存在可被客户端自由伪造的请求头里**（不仅限于 `Cookie`，还包括 `X-User-Role`、`Referer`、隐藏表单字段 `<input type="hidden">` 等一切客户端提交的数据）。
> 2. **合法授权原则**：Cookie 观测、协议分析与会话安全验证仅限在你自己搭建的本地实验服务或获得明确授权的 CTF/安全靶场中开展，切勿对任何未授权真实网站尝试越权测试。

---

## 三、浏览器逆向与流量观测：DevTools 追踪 Cookie 的读写源头

在 JavaScript 逆向与 Web 安全审计中，拿到一个页面后如何快速查清“这个站点有哪些 Cookie、分别是谁在何时写入的”？下面这套 **Chrome DevTools 三步定位法** 非常高效：

### 第 1 步：在 `Application` 面板全景盘点当前 Cookie
打开 DevTools → `Application` → 左侧 `Storage` → `Cookies` → 展开当前源（Origin）。这里以表格形式列出每一条 Cookie 的 `Name`、`Value`、`Domain`、`Path`、`Expires / Max-Age`、`HttpOnly`、`Secure`、`SameSite`。
- 如果发现某个 Cookie 名称直观带有状态语义（如角色、身份标志、步骤进度）且 `HttpOnly` 未勾选，它极可能是前端逻辑参与读写的关键状态。

### 第 2 步：在 `Network` 面板对照 `Set-Cookie` 与 `Cookie` 头部
切换到 `Network` 面板并勾选 `Preserve log`，点击页面交互按钮：
- 选中触发的请求，查看 **Response Headers** 是否包含 `Set-Cookie`，以及后续请求的 **Request Headers** 是否携带了 `Cookie`；
- 还可以直接点击请求详情中的 **`Cookies` 子标签页**，DevTools 会自动把 `Request Cookies` 与 `Response Cookies` 拆成结构化表格展示。

> [!TIP]
> **逆向视角衔接：如何一眼识破“前端 JS 偷偷写入的幽灵 Cookie”？**
> 如果你在 `Network` 面板里发现某次请求的 `Request Headers` 突然多出了一条 Cookie，但翻遍之前所有请求的 `Response Headers` 都找不到对应的 `Set-Cookie` 下发记录，那就几乎 100% 可以断定：**该 Cookie 是由页面里的 JavaScript 代码直接通过 `document.cookie = ...` 动态生成的！** 面对经过压缩或混淆的现代前端代码，最快找到写入位置的办法不是肉眼通读源码，而是直接对 `Document.prototype.cookie` 下原型链 Hook。

### 第 3 步：使用 JavaScript 属性描述符 Hook 精准捕获 `document.cookie` 读写调用栈

因为 `document.cookie` 本质上是定义在 `Document.prototype` 上的 `getter/setter` 访问器属性，逆向工程师可以在浏览器控制台注入下面这段仅十几行的 Hook 模板（先读取原生描述符，再用 `Object.defineProperty` 包裹日志与断点）。

为了让你脱离特定网页也能立即动手复现并看懂原理，下面是一份可直接在本地 **Node.js** 运行的完整教学仿真脚本（真实浏览器 DevTools 控制台只需把目标原型换成 `Document.prototype` 并在 `set` 内加上 `console.trace()` 或 `debugger;` 即可）：

```javascript
// 文件名：cookie_hook_test.js（Node.js 本地仿真验证版）
// 在 Node.js 中用极简原型对象模拟浏览器的 Document.prototype.cookie 访问器
class MockDocument {
  constructor() {
    this._jar = "";
  }
  get cookie() {
    return this._jar;
  }
  set cookie(val) {
    this._jar = this._jar ? `${this._jar}; ${val}` : val;
  }
}

const mockDoc = new MockDocument();

// --- 浏览器逆向中通用的属性描述符 Hook 模板（浏览器内目标为 Document.prototype） ---
function installCookieHook(targetProto) {
  // 1. 提取原生 getter/setter 属性描述符
  const desc = Object.getOwnPropertyDescriptor(targetProto, "cookie");
  if (!desc || !desc.configurable) {
    throw new Error("cookie 属性不可配置，无法安装 Hook");
  }

  // 2. 用带观测日志的新访问器覆盖原属性，并透传原始逻辑以免破坏页面正常功能
  Object.defineProperty(targetProto, "cookie", {
    configurable: true,
    enumerable: desc.enumerable,
    get() {
      const value = desc.get.call(this);
      console.log("[Cookie Hook][READ ]", value);
      return value;
    },
    set(newValue) {
      console.log("[Cookie Hook][WRITE]", newValue);
      // 在 Chrome DevTools 控制台中可在此处添加 console.trace() 或条件 debugger;
      // 从而在混淆脚本写入 Cookie 的瞬间精准断在调用栈源头！
      return desc.set.call(this, newValue);
    },
  });
}

// 在业务代码执行前安装 Hook
installCookieHook(MockDocument.prototype);

// 模拟前端业务脚本在点击按钮时写入并读取 Cookie
function continueAsGuest() {
  mockDoc.cookie = "isAdmin=0; path=/";
}

continueAsGuest();
const current = mockDoc.cookie;
console.log("业务脚本读到的值:", current);
```

本地 Node.js 18 实测输出：

```text
$ node /tmp/cookie_hook_test.js
[Cookie Hook][WRITE] isAdmin=0; path=/
[Cookie Hook][READ ] isAdmin=0; path=/
业务脚本读到的值: isAdmin=0; path=/
```

在真实浏览器的 DevTools Console 中，把上述 `installCookieHook(Document.prototype)` 跑完后再点击页面按钮，就能在控制台瞬间抓到每一条由前端 JS 写入的 Cookie 及其完整调用栈（精确到源码文件名与行号）。

---

## 四、本地可复现教学实验：服务端不透明 Session 与 HMAC 签名 Cookie 防御

理解了为什么不能信任明文客户端 Cookie 之后，我们用 Python 3 标准库构建两个可直接在本地运行的防御实验：第一个实验对比**服务端不透明 Session ID**与**无状态 HMAC-SHA256 签名 Cookie**的防篡改机理；第二个实验启动一台本地 HTTP 服务，方便你用浏览器 DevTools 或 `curl` 实地观测真实 `Set-Cookie` / `Cookie` 报文。

### 实验 1：服务端不透明会话与 HMAC-SHA256 签名验证对比（`cookie_security_lab.py`）

```python
import base64
import hashlib
import hmac
import json
import secrets
from http.cookies import SimpleCookie

# 仅保存在服务端内存/密钥管理系统中的高熵密钥，绝不暴露给前端
SERVER_SECRET_KEY = secrets.token_bytes(32)

# 服务端受信任的会话存储（真实生产环境通常存放在 Redis 或关系型数据库）
SERVER_SESSION_STORE: dict[str, dict[str, str]] = {}


def parse_cookie_header(raw_header: str) -> dict[str, str]:
    """使用 Python 标准库解析客户端 HTTP 请求中的 Cookie 头。"""
    jar = SimpleCookie()
    jar.load(raw_header)
    return {name: morsel.value for name, morsel in jar.items()}


def issue_opaque_session(username: str, role: str) -> str:
    """[防御方案 A] 签发不透明随机 Session ID，权限状态只留在服务端。"""
    # secrets.token_urlsafe(32) 生成 256-bit 密码学安全随机令牌，不可预测、不可枚举
    session_id = secrets.token_urlsafe(32)
    SERVER_SESSION_STORE[session_id] = {"user": username, "role": role}
    # 生产 HTTPS 环境下应同时附加 Secure 属性与 __Host- 前缀
    return f"sid={session_id}; Path=/; HttpOnly; SameSite=Lax; Max-Age=3600"


def verify_opaque_session(raw_cookie_header: str) -> dict[str, str] | None:
    """仅根据随机令牌在服务端查询真实角色，忽略客户端附带的任何伪造角色字段。"""
    cookies = parse_cookie_header(raw_cookie_header)
    sid = cookies.get("sid", "")
    return SERVER_SESSION_STORE.get(sid)


def sign_stateless_cookie(payload: dict[str, str]) -> str:
    """[防御方案 B] 使用 HMAC-SHA256 对状态载荷签名，确保完整性与不可伪造性。"""
    raw_json = json.dumps(payload, separators=(",", ":"), sort_keys=True).encode("utf-8")
    b64_payload = base64.urlsafe_b64encode(raw_json).decode("ascii")
    sig = hmac.new(SERVER_SECRET_KEY, b64_payload.encode("ascii"), hashlib.sha256).hexdigest()
    return f"{b64_payload}.{sig}"


def verify_stateless_cookie(token: str) -> tuple[bool, dict[str, str] | str]:
    """验证签名 Cookie：使用常量时间比较防止时序侧信道泄露。"""
    if "." not in token:
        return False, "格式错误：缺少签名分隔符"
    b64_payload, provided_sig = token.rsplit(".", 1)
    expected_sig = hmac.new(
        SERVER_SECRET_KEY, b64_payload.encode("ascii"), hashlib.sha256
    ).hexdigest()
    # 关键安全细节：必须用 hmac.compare_digest，避免普通 == 的逐字节短路引发时序攻击
    if not hmac.compare_digest(provided_sig, expected_sig):
        return False, "验签失败：Cookie 载荷已被篡改或签名无效"
    try:
        data = json.loads(base64.urlsafe_b64decode(b64_payload.encode("ascii")).decode("utf-8"))
        return True, data
    except Exception:
        return False, "解码失败：载荷格式损坏"


if __name__ == "__main__":
    print("=== 1. 服务端不透明 Session ID 方案演示 ===")
    set_cookie_hdr = issue_opaque_session(username="alice", role="guest")
    print(f"服务端下发 Set-Cookie: {set_cookie_hdr}")
    sid_pair = set_cookie_hdr.split(";", 1)[0]

    # 即使客户端额外附加自定义字段，服务端仍只信任 sid 对应的服务端记录
    client_header = f"{sid_pair}; role=admin"
    session = verify_opaque_session(client_header)
    print(f"客户端发送 Cookie: {client_header}")
    print(f"服务端裁决结果: {session}\n")

    print("=== 2. 无状态 HMAC-SHA256 签名 Cookie 方案演示 ===")
    signed_token = sign_stateless_cookie({"user": "alice", "role": "guest"})
    print(f"签发令牌: {signed_token[:48]}...")
    ok_valid, res_valid = verify_stateless_cookie(signed_token)
    print(f"原始令牌校验: 通过={ok_valid}, 结果={res_valid}")

    # 演示在不知道服务端密钥的情况下篡改载荷（将 guest 替换为 admin 并保留原签名）
    _, orig_sig = signed_token.rsplit(".", 1)
    forged_b64 = base64.urlsafe_b64encode(b'{"role":"admin","user":"alice"}').decode("ascii")
    tampered_token = f"{forged_b64}.{orig_sig}"
    ok_tampered, res_tampered = verify_stateless_cookie(tampered_token)
    print(f"篡改令牌校验: 通过={ok_tampered}, 结果={res_tampered}")
```

运行结果（Python 3.12 本地实测）：

```text
$ python3 /tmp/cookie_security_lab.py
=== 1. 服务端不透明 Session ID 方案演示 ===
服务端下发 Set-Cookie: sid=qCPDJFFAhpz1i6WCHg0cHbM4GQUeKriA7R9thgRXaYc; Path=/; HttpOnly; SameSite=Lax; Max-Age=3600
客户端发送 Cookie: sid=qCPDJFFAhpz1i6WCHg0cHbM4GQUeKriA7R9thgRXaYc; role=admin
服务端裁决结果: {'user': 'alice', 'role': 'guest'}

=== 2. 无状态 HMAC-SHA256 签名 Cookie 方案演示 ===
签发令牌: eyJyb2xlIjoiZ3Vlc3QiLCJ1c2VyIjoiYWxpY2UifQ==.118...
原始令牌校验: 通过=True, 结果={'role': 'guest', 'user': 'alice'}
篡改令牌校验: 通过=False, 结果=验签失败：Cookie 载荷已被篡改或签名无效
```

### 实验 2：启动本地 HTTP Cookie 实验服务并用 `curl` 抓包观察（`local_cookie_server.py`）

将下面代码保存为 `/tmp/local_cookie_server.py` 运行（仅绑定 `127.0.0.1:8086`），你可以在浏览器访问 `http://127.0.0.1:8086/login-guest` 后立刻打开 DevTools `Application → Cookies` 与 `Network` 观察 `HttpOnly` 标记的真实生效效果：

```python
import secrets
from http.cookies import SimpleCookie
from http.server import BaseHTTPRequestHandler, HTTPServer

# 服务端受信任会话表：随机令牌 -> 身份与角色
SESSIONS: dict[str, dict[str, str]] = {}


class CookieLabHandler(BaseHTTPRequestHandler):
    """演示 HttpOnly / SameSite 属性与服务端会话校验的本地实验服务器。"""

    def _send_text(
        self, status: int, body: str, extra_headers: list[tuple[str, str]] | None = None
    ) -> None:
        raw = body.encode("utf-8")
        self.send_response(status)
        self.send_header("Content-Type", "text/plain; charset=utf-8")
        self.send_header("Content-Length", str(len(raw)))
        if extra_headers:
            for k, v in extra_headers:
                self.send_header(k, v)
        self.end_headers()
        self.wfile.write(raw)

    def do_GET(self) -> None:
        if self.path == "/login-guest":
            # 签发高熵随机 Session ID，仅把不透明标识符交给客户端
            sid = secrets.token_urlsafe(24)
            SESSIONS[sid] = {"user": "guest_student", "role": "guest"}
            # 生产 HTTPS 环境下需额外添加 Secure 属性
            cookie_hdr = f"sid={sid}; Path=/; HttpOnly; SameSite=Lax; Max-Age=1800"
            self._send_text(
                200,
                "已为访客签发 HttpOnly 会话 Cookie，请携带该 Cookie 访问 /profile。\n",
                extra_headers=[("Set-Cookie", cookie_hdr)],
            )
            return

        if self.path == "/profile":
            jar = SimpleCookie()
            jar.load(self.headers.get("Cookie", ""))
            sid = jar["sid"].value if "sid" in jar else ""
            session = SESSIONS.get(sid)
            if not session:
                self._send_text(
                    401, "401 Unauthorized: 缺少有效服务端会话，请先访问 /login-guest。\n"
                )
                return
            self._send_text(
                200,
                f"认证成功！当前服务端记录的用户={session['user']}，角色={session['role']}。\n",
            )
            return

        self._send_text(404, "404 Not Found: 可用端点为 /login-guest 与 /profile。\n")


if __name__ == "__main__":
    server = HTTPServer(("127.0.0.1", 8086), CookieLabHandler)
    print("本地 Cookie 实验服务已启动：http://127.0.0.1:8086/login-guest")
    try:
        server.serve_forever()
    except KeyboardInterrupt:
        print("\n服务已停止。")
```

在另一个终端用 `curl` 实测请求与响应观察：

```bash
# 1. 访问 /login-guest，观察服务端下发的 Set-Cookie 响应头
$ curl -i -s http://127.0.0.1:8086/login-guest
HTTP/1.0 200 OK
Content-Type: text/plain; charset=utf-8
Set-Cookie: sid=dJXWUV1XCKSzxxwOVNw7U7-Os6RX04WZ; Path=/; HttpOnly; SameSite=Lax; Max-Age=1800

已为访客签发 HttpOnly 会话 Cookie，请携带该 Cookie 访问 /profile。

# 2. 携带合法 sid 并额外附加未授权角色字段访问 /profile，服务端仅信任权威会话表
$ curl -s -H "Cookie: sid=dJXWUV1XCKSzxxwOVNw7U7-Os6RX04WZ; isAdmin=1" http://127.0.0.1:8086/profile
认证成功！当前服务端记录的用户=guest_student，角色=guest。
```

---

## 五、生产级 Cookie 与会话安全加固清单

在真实 Web 工程架构中，要确保 Cookie 机制既好用又安全，应当严格落实下面六项标准规范：

| 加固维度 | 工程落地规范 | 防御的核心风险 |
| :--- | :--- | :--- |
| **状态权威性** | 权限、余额、身份等敏感状态绝不以明文未签名形式存放在客户端 Cookie；优先使用**服务端不透明 Session Store** | 彻底根除客户端状态篡改与访问控制失效 |
| **令牌随机熵** | Session ID 必须使用密码学安全随机数（CSPRNG，如 Python `secrets`、Node.js `crypto.randomBytes`），熵值不少于 128 bit | 防止暴力枚举或伪随机序列预测他人会话 |
| **传输与脚本隔离** | 会话 Cookie 一律设置 `HttpOnly; Secure; SameSite=Lax`（高敏操作可用 `Strict`），HTTPS 下推荐 `__Host-` 前缀 | 联合缓解 XSS 令牌窃取、网络明文嗅探、CSRF 与子域 Cookie 覆盖 |
| **会话轮换机制** | 用户登录成功、密码修改或权限变更时，必须**销毁旧 Session ID 并签发全新令牌** | 防御会话固定（Session Fixation）攻击 |
| **有效期与主动吊销** | 同时设置合理空闲超时（Idle Timeout）与绝对过期时间（Absolute Timeout），并在退出登录时从服务端立即删除记录 | 降低令牌泄露后的长期驻留危害 |
| **加密验签细节** | 若业务确需无状态签名 Cookie / JWT，必须内嵌过期时间戳 `exp`、使用独立高熵密钥，并通过 `hmac.compare_digest` 常量时间比对 | 防止令牌重放、密钥弱口令离线爆破与时序侧信道泄露 |

> [!TIP]
> **架构选型权衡：服务端不透明 Session 还是无状态签名 Cookie？**
> - **服务端不透明 Session（推荐作为默认方案）**：优点是服务端随时可以一键踢人下线、立即吊销已泄露令牌，且 Cookie 体积小、完全不向前端暴露任何业务字段；代价是集群部署时需要共享 Redis 等轻量级会话存储。
> - **无状态签名 Cookie / JWT**：优点是免查集中会话库、便于跨微服务水平扩展；但请注意，**签名只能防篡改，并不能保密**（Base64 载荷对客户端可见，切勿把敏感隐私直接塞进明文签名载荷），且默认难以在过期前立即吊销单个令牌。

---

## 课后动手小练习

### 练习 1：破除“`HttpOnly` + Base64 = 防篡改”的架构迷思

某初级后端工程师发现系统的登录状态存在明文权限 Cookie 风险（原代码直接读取 Cookie 中的 `role=guest`），于是提交了如下“修复方案”：
1. 把 `role=guest` 做 Base64 编码后写入 `Set-Cookie: role_b64=cm9sZT1ndWVzdA==; Path=/; HttpOnly`；
2. 服务端收到请求后对 `role_b64` 执行 Base64 解码，再解析其中的 `role` 字段判断是否为管理员。

请从**信任边界**、**`HttpOnly` 的真实作用域**以及**编码与签名的本质区别**三个维度，说明为什么这个“修复方案”仍然完全不安全，并给出正确改造方向。

<details>
<summary>点击查看参考答案与解析</summary>

1. **`HttpOnly` 无法阻止客户端本人篡改请求头**：
   `HttpOnly` 只禁止页面内 JavaScript 通过 `document.cookie` 读写 Cookie，用于缓解 XSS 窃取会话，但用户依然可以在浏览器存储面板或使用 `curl`/调试代理自由构造任意 `Cookie` 请求头。
2. **Base64 只是公开编码，不提供任何防篡改能力**：
   Base64 没有任何服务端私密密钥参与，任何人都能无成本解码并重新编码成任意新角色字符串。
3. **正确改造方向**：
   - **方案 A（推荐）**：改用服务端随机生成的不透明 `Session ID`（如 `secrets.token_urlsafe(32)`），将用户真实角色保存在服务端 Session Store（Redis/数据库），服务端只依据 `Session ID` 查表裁决；
   - **方案 B**：若必须无状态存储，需使用服务端私有高熵密钥对包含过期时间 `exp` 的载荷计算 **HMAC-SHA256**（或采用 AEAD 认证加密），服务端严格执行常量时间验签通过后再读取角色。

</details>

### 练习 2：DevTools 逆向定位“凭空出现的 Cookie”

你在分析一个前端打包混淆后的 Web 页面时，打开 Chrome DevTools `Network` 面板并勾选 `Preserve log`，观察到如下现象：
- 初次打开首页 `GET /` 的响应头里**没有任何 `Set-Cookie`**；
- 点击页面中的“游客进入”按钮后，浏览器发出了 `GET /dashboard` 请求，该请求的 `Request Headers` 里竟然多出了一条 `Cookie: guest_mode=1`。

请回答：
1. 这条 `guest_mode=1` 最可能是通过什么机制写入浏览器的？
2. 面对被压缩成单行的前端 JS 代码，如何利用浏览器控制台在 10 秒内精准定位写入它的原始代码位置与调用栈？

<details>
<summary>点击查看参考答案与解析</summary>

1. **写入机制推断**：
   由于此前所有 HTTP 响应头中均不存在 `Set-Cookie`，说明该 Cookie 几乎必然是由**前端 JavaScript 代码**直接执行 `document.cookie = ...` 写入的（且一定不是 `HttpOnly` Cookie）。
2. **10 秒精准定位技巧**：
   在点击“游客进入”按钮之前，打开 DevTools `Console` 面板，对 `Document.prototype.cookie` 安装属性描述符 Hook，并在 `set` 钩子中打印 `console.trace()` 或触发条件 `debugger;`：

```javascript
(() => {
  const desc = Object.getOwnPropertyDescriptor(Document.prototype, "cookie");
  Object.defineProperty(Document.prototype, "cookie", {
    configurable: true,
    enumerable: desc.enumerable,
    get() {
      return desc.get.call(this);
    },
    set(val) {
      if (String(val).includes("guest_mode")) {
        console.trace("[Cookie Write Captured]", val);
        debugger; // 命中目标写入时自动暂停并跳转到 Sources 面板调用栈
      }
      return desc.set.call(this, val);
    },
  });
})();
```

执行后点击页面按钮，Chrome DevTools 会瞬间断在写入 `guest_mode` 的那一行前端代码，直接结合右侧 `Call Stack` 与格式化按钮 `{}` 即可还原完整触发逻辑。

</details>

### 练习 3：审查有瑕疵的 HMAC Cookie 校验代码

观察下面这段用于校验无状态签名 Cookie 的 Python 代码片段，请找出至少 **3 处**安全隐患并写出修复后的实现思路：

```python
import hashlib, hmac

SECRET = b"123456"

def verify_cookie(token: str) -> str | None:
    payload, sig = token.split(".")
    expected = hmac.new(SECRET, payload.encode(), hashlib.sha256).hexdigest()
    if sig == expected:
        return payload
    return None
```

<details>
<summary>点击查看参考答案与解析</summary>

该片段至少存在以下 **4 处**典型安全缺陷：
1. **硬编码弱密钥（`b"123456"`）**：密钥熵值极低且直接写死在源码中，一旦源码泄露或遭遇离线字典爆破，攻击者即可自行伪造任意合法签名。应当通过环境变量/密钥管理服务注入至少 32 字节（256 bit）的密码学高熵随机密钥。
2. **使用普通 `==` 比较签名摘要**：字符串逐字节短路比较可能引入时序侧信道泄露（Timing Side-Channel），应当统一替换为常量时间比较函数 `hmac.compare_digest(sig, expected)`。
3. **缺少输入格式异常处理**：若客户端传入不含 `.` 或包含多个 `.` 的非法 `token`，`token.split(".")` 会直接抛出 `ValueError` 未捕获异常（可能触发 500 错误或泄露堆栈）。应先校验分隔符并使用 `rsplit(".", 1)`。
4. **载荷缺少过期时间戳（`exp`）校验**：即便验签通过，没有有效期约束的令牌一旦泄露就会永久有效，应在签名载荷中强制包含 `exp` 字段并在服务端校验 `time.time() <= exp`。

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[路径遍历与本地文件包含原理、流量观测与防御](./05-local-file-inclusion-picoctf-2022-33-forbidden-paths.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[robots.txt 信息泄露与 Base64 离线解码实战](./07-secrets-in-robots-txt-picoctf-2022-36-roboto-sans.md)

# Web 缓存欺骗的协议机理、路径解析分歧与缓存安全防御（Web cache deception）

> 📍 **当前位置**：[首页](../../README.md) › [🧭 通关向导](../../LEARNING-PATH.md) › [补充支线](../README.md) › [W.5 PortSwigger Web 安全实验室（32 专题）](./README.md) › 第 28 / 32 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [补充支线：Web / JavaScript 逆向方向](../README.md) |
> | **所属课程** | [W.3 PortSwigger Web Security Academy（全 32 个官网专题）](./README.md)（第 27 / 32 课） |
> | **原课程直达** | [Web cache deception — PortSwigger Web Security Academy](https://portswigger.net/web-security/web-cache-deception) |
> | **时长 / 章节范围** | PortSwigger 官网专题（涵盖 Web 缓存规则与缓存键边界、缓存欺骗与投毒辨析、路径映射/分隔符/解码/路径规范化四类核心分歧、本地 Python 对齐实验，以及 Nginx / Express 纵深防御架构） |
> | **前置知识** | 完成 [26 Web cache poisoning](./26-web-cache-poisoning.md)，熟悉 HTTP/1.1 报文、RFC 9111 缓存头、RFC 3986 URI 规范与反向代理架构 |
> | **资料溯源与严谨度标注** | 基于 PortSwigger Web Security Academy 官网 *Web cache deception* 专题大纲与正文（结合 Black Hat USA 2024 研究报告《*Gotta Cache 'em all: bending the rules of web cache exploitation*》脉络）及 RFC 3986 / RFC 9111 规范编写；文中本地 Python 与 Node.js 代码均经本地实测或语法校验，全文采用 Web 架构师与蓝队防御工程视角，严禁对未授权目标实施测试 |

---

## 本节学习目标

学完本课，你将能够：

1. 准确区分共享缓存的**缓存键（Cache Key）**与**缓存规则（Cache Rules）**，掌握静态扩展名、静态目录与特定文件名三类规则的判定边界。
2. 清晰辨析 **Web 缓存欺骗（Web Cache Deception）** 与上一课 **Web 缓存投毒（Web Cache Poisoning）** 在成因、流向与防御重点上的本质差异。
3. 从 RFC 3986 URI 解析标准与代理/后端框架实现差异出发，理解**路径映射、分隔符、分隔符解码**与**路径规范化（Dot-Segment）**四类解析分歧机理。
4. 掌握利用响应头（`Cache-Control`、`Age`、`X-Cache` / `CF-Cache-Status`）与隔离因子（Cache Buster）在授权环境核验缓存行为与规范化一致性的方法。
5. 能在本地运行 Python 缓存对齐对比实验，并在 Nginx 与 Node.js/Express 生产栈中落地动静分离、强制禁存、MIME 校验与规范路径守卫。

---

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **Web Cache Deception** | Web 缓存欺骗 | 缓存层与源站对同一路径解析不一致，使私有动态敏感响应被误判为静态资源写入共享缓存的架构缺陷 |
| **Cache Rules** | 缓存规则 | 决定共享缓存“是否将某条响应落盘”的策略（常见按扩展名、静态目录前缀或特定文件名划分） |
| **Cache Key** | 缓存键 | 共享缓存用于唯一标识并索引已存副本的字段集合（通常为方法、路径、查询串与主机名） |
| **Cache Hit / Miss** | 缓存命中 / 未命中 | 命中时边缘节点直接返回副本；未命中时回源处理，并按缓存规则决定是否保存响应 |
| **Static Extension Rule** | 静态扩展名规则 | 根据路径后缀（如 `.css`、`.js`、`.ico`）判定响应为静态资产并允许缓存落盘的规则 |
| **Static Directory Rule** | 静态目录规则 | 根据路径前缀（如 `/static/`、`/assets/`）判定其下响应均允许缓存的规则 |
| **File Name Rule** | 特定文件名规则 | 针对高频公开固定文件（如 `/robots.txt`、`/favicon.ico`）配置的精确匹配缓存规则 |
| **Path Mapping Discrepancy** | 路径映射分歧 | 缓存按“文件后缀”归类路径，而源站按抽象路由或宽容前缀忽略尾段并回退到动态接口的差异 |
| **Delimiter Discrepancy** | 分隔符分歧 | 缓存与源站对非斜杠路径边界符（如矩阵参数 `;`、格式后缀 `.`）识别范围不同引发的切分错位 |
| **Delimiter Decoding Discrepancy** | 分隔符解码分歧 | 代理在规则匹配、算键与回源转发各阶段对百分比编码（如 `%2f`、`%3b`）解码时序不统一引发的歧义 |
| **Path Normalization** | 路径规范化 | 按 RFC 3986 §5.2.4 折叠路径中的 `.`、`..`（Dot-Segment）及冗余斜杠以获得标准路径的过程 |
| **Cache Buster** | 缓存破坏因子 | 在授权诊断时附加的唯一无害参数，用于将测试请求隔离至独立缓存槽位，避免影响线上用户 |

---

## 一、Web 缓存规则机制与缓存欺骗的核心架构机理

### 1.1 缓存键与缓存规则的分工

在分布式 Web 架构中，CDN 或反向代理位于客户端与源站（Origin Server）之间，处理请求时需依次完成两项决策：

1. **缓存键（Cache Key）负责查重复用**：将请求方法、路径、查询参数与 `Host`（叠加 `Vary` 头）组合为索引键；槽位命中则直接返回 **Cache Hit**，否则触发 **Cache Miss** 并回源。
2. **缓存规则（Cache Rules）负责落盘准入**：源站返回响应后，缓存结合 RFC 9111 响应头（`Cache-Control`）与平台规则决定是否将其存储。

多数 CDN 默认启用三类静态缓存规则：**静态扩展名规则**（匹配 `.css`/`.js`/`.png`/`.ico` 等后缀）、**静态目录规则**（匹配 `/static/`、`/assets/`、`/scripts/` 等前缀）与**特定文件名规则**（匹配 `/robots.txt`、`/favicon.ico` 等根文件）。若共享缓存仅凭 URL 形态命中静态规则，而忽略了响应敏感性、真实 `Content-Type` 与认证凭据，便会引发 **Web 缓存欺骗**。

### 1.2 闭环机理与研究脉络

Web 缓存欺骗最早由 Omer Gil 于 2017 年提出；PortSwigger 在 Black Hat USA 2024《*Gotta Cache 'em all: bending the rules of web cache exploitation*》中进一步揭示了现代 CDN 与后端框架在分隔符、解码和规范化上的系统性分歧。其核心是**边缘与源站的语义错位**：已登录用户携带会话 Cookie 请求某歧义 URL，源站将其映射为私有动态接口并返回敏感数据，而边缘缓存将其误判为静态资源写入公网共享槽位，导致后续未认证请求命中同一缓存键即可读出私有副本。

```mermaid
flowchart LR
    A["已登录用户请求歧义 URL (含会话 Cookie)"] --> B["边缘缓存: 未命中 MISS 并转发源站"]
    B --> C["缺陷源站: 宽容解析并映射至私有动态接口"]
    C -->|"返回 200 OK 且缺失 private/no-store"| D["边缘缓存规则: 误匹配静态后缀或目录规则"]
    D -->|"私有响应落盘至公共槽位"| E["共享缓存副本"]
    F["后续匿名请求访问相同 URL"] --> E
    E -->|"缓存命中 HIT"| G["跨用户私有数据隔离失效"]
```

### 1.3 Web 缓存投毒 vs. Web 缓存欺骗

| 对比维度 | Web 缓存投毒（第 26 课） | Web 缓存欺骗（本课） |
| :--- | :--- | :--- |
| **风险方向** | **写入污染**：向公共缓存注入异常副本并广播给他人 | **读取泄露**：使已登录用户的私有动态响应落入公共缓存 |
| **根本成因** | 源站读取**未入键输入**生成可缓存公共响应 | 缓存与源站对 **URL 路径/分隔符/规范化** 存在解析分歧 |
| **防御重心** | 清洗未入键头、对齐缓存键与转发输入 | 强制 `private, no-store`、统一规范化、校验 MIME 与动静分离 |

> [!TIP]
> **Web 逆向与前端调试视角衔接**：在 Chrome DevTools 的 `Network` 面板排查接口缓存拓扑时，重点核对三类信号：① 边缘状态头（`X-Cache`、`CF-Cache-Status` 的 `HIT`/`MISS`/`DYNAMIC`）；② `Age` 递增与 `Cache-Control` 策略；③ 在授权预发环境中附加唯一 **Cache Buster** 查询参数，对比首次回源与二次请求的耗时及状态头变化，既可准确验证缓存准入行为，又可避免干扰线上共享槽位。

---

## 二、静态扩展名缓存规则引发的三类路径解析分歧

当边缘缓存依赖**静态扩展名规则**判定可缓存性时，只要请求路径同时满足“源站路由到动态接口”与“缓存识别为静态后缀”，就会产生错位落盘。此类分歧主要来自以下三类底层解析差异。

### 2.1 路径映射分歧（Path Mapping Discrepancies）

传统 Web 服务器采用 **URL 到文件系统直映**，路径末段必须对应真实文件；而现代框架普遍使用 **REST 抽象路由**。若遗留网关或宽容路由器（如传统 `PATH_INFO` 或宽泛前缀控制器）在命中有效端点后忽略后续未知路径段，就会与静态后缀规则发生冲突：

```text
请求路径: GET /account/profile/theme.css HTTP/1.1
+----------------------------------------------------------------------+
| [边缘缓存] 末尾命中 ".css" 静态扩展名规则  ---> 判定为公开静态资源    |
| [宽容源站] 前缀命中 "/account/profile"，忽略尾段 "/theme.css"         |
| [错位结果] 200 OK 动态账户 JSON 响应写入公共缓存槽位                  |
+----------------------------------------------------------------------+
```

### 2.2 分隔符分歧（Delimiter Discrepancies）

即便源站关闭了未知尾段回退，若缓存与源站对路径边界符的定义不一致，仍会触发截断错位。RFC 3986 规定路径以 `/` 分段、遇 `?` 或 `#` 终止，但部分运行时引入了特有分隔符：

| 组件 / 框架生态 | 特有分隔语义 | 解析错位机理 |
| :--- | :--- | :--- |
| **Java Spring / Tomcat** | 矩阵参数分隔符 `;` | 后端路由匹配前按 `;` 截断路径，而仅认 `?` 的缓存将 `;` 后段视为路径扩展名 |
| **Ruby on Rails** | 格式协商后缀 `.` | 未设严格格式白名单时，非预期后缀可能回退默认视图，同时被缓存视作静态文件 |
| **部分老旧解析器** | 空字节或特殊控制符 | 一侧提前终止路径解析，另一侧继续扫描直至匹配末尾静态扩展名 |

本质上，**凡被源站视为路径终止符、却被缓存层视为普通路径字符的符号**，都会在动态路由与静态扩展名之间制造语义鸿沟。

### 2.3 分隔符解码分歧（Delimiter Decoding Discrepancies）

在多跳代理链路中，代理对百分比编码（如 `%2f`、`%3b`、`%3f`）在**规则匹配、算键、回源转发**三个阶段的解码时序若不统一，会进一步放大歧义：例如代理按未解码原文匹配静态后缀并算键，却将原始编码串转给会先执行 URL 解码的源站；或多级代理之间发生二次解码（Double Decoding），导致前后端看到的路径完全脱节。

```mermaid
flowchart LR
    REQ["含编码分隔符的原始路径"] --> S1["边缘阶段 1: 规则匹配与算键"]
    S1 -->|"缺陷路径: 保留编码原文"| M["误匹配静态扩展名并允许缓存"]
    S1 -->|"安全路径: 前置规范校验"| G["直接拦截返回 HTTP 400"]
    M --> S2["原样转发至后端源站"]
    S2 --> O["源站路由前执行解码并截断路径"]
    O --> L["动态私有响应误落入共享缓存"]
```

---

## 三、静态目录规则、特定文件规则与路径规范化分歧

即使完全禁用静态扩展名规则，仅对 `/static/`、`/assets/` 等**静态目录前缀**或 `/robots.txt` 等**特定文件名**启用缓存，边缘与源站在**路径规范化（Path Normalization）**上的不对称依然会引发跨目录缓存错配。

### 3.1 RFC 3986 §5.2.4 规范化与两类不对称错位

RFC 3986 Section 5.2.4 定义了 `remove_dot_segments` 算法，用于折叠路径中的 `.` 与 `..`（Dot-Segment）。生产环境中常见两类不对称：

1. **源站规范化，缓存不规范化**：缓存仅按字面路径前缀判定命中 `/static/` 静态目录规则并原样转发；源站则对编码或明文点段执行折叠，最终路由回私有动态接口并返回 `200 OK`，使私有响应落入未规范键槽。
2. **缓存规范化，源站不规范化（或编码差异）**：缓存折叠点段后命中静态目录或特定公开文件名规则，但在回源转发阶段保留了原始形态，使缓存槽位归属与后端实际响应来源不一致。

```text
+------------------------------------------------------------------------------+
| 缺陷模式（缓存不规范化 / 源站解码并规范化）                                   |
| 原始路径: /static/..%2faccount/profile                                       |
|   ├─ 边缘缓存: 保留原文 -> 匹配 "/static/" 目录规则 -> 标记响应允许落盘       |
|   └─ 后端源站: 解码 "%2f" 并折叠 ".." -> 路由至 "/account/profile" 返回私有体 |
+------------------------------------------------------------------------------+
| 加固模式（边缘与源站协同拦截非规范路径）                                      |
| 原始路径: /static/..%2faccount/profile                                       |
|   ├─ 边缘代理: 检出点段/编码分隔符 -> 直接拒绝并返回 HTTP 400（禁止缓存）     |
|   └─ 后端源站: 二次校验拒绝非规范路径，并强制附带 Cache-Control: private, no-store |
+------------------------------------------------------------------------------+
```

### 3.2 授权环境下的缓存一致性审计要点

在预发环境或书面授权评审中，可按以下非破坏性步骤核验边界一致性：

1. **核验响应是否落盘**：对测试路径附加唯一 **Cache Buster** 连续请求两次，观察 `X-Cache`/`CF-Cache-Status` 是否从 `MISS` 转为 `HIT`、`Age` 是否递增，并确认动态接口响应头包含 `private, no-store`。
2. **核验路由严格度与规范化一致性**：检查认证动态接口附加无关尾段时是否严格返回 `404`，检查含点段或编码斜杠的路径是否在边缘与源站统一返回 `400`，而非静默折叠回业务端点。
3. **核验 MIME 与缓存策略绑定**：确认共享缓存绝不存储 `application/json` 或 `text/html` 等动态业务内容类型。

> [!WARNING]
> **常见坑点与避坑指南**：
> 1. **`Cache-Control: no-cache` 不等于禁止缓存**：RFC 9111 中 `no-cache` 仍允许共享缓存落盘（仅复用前需再验证）；彻底禁存必须使用 `Cache-Control: private, no-store, max-age=0`。
> 2. **警惕 CDN 覆盖源站头**：CDN 的 *Ignore Origin Cache-Control* / *Cache Everything* 或 Nginx 的 `proxy_ignore_headers Cache-Control Set-Cookie` 会架空后端禁存策略，应严禁在动态业务域开启。
> 3. **严禁无隔离探测线上路由**：任何缓存审计都必须在预发环境或带唯一隔离参数的授权测试路径进行，避免真实登录态数据意外写入共享缓存。

---

## 四、本地可复现实验：Python 缓存解析分歧与安全对齐对比

下方纯本地、零网络请求的 Python 3 无害仿真脚本对比了**缺陷未对齐架构**与**加固对齐架构**在三类路径解析分歧及正常静态资源上的隔离表现。保存为 `cache_deception_audit_lab.py` 并执行 `python3 cache_deception_audit_lab.py` 即可复现：

```python
"""本地无害仿真：对比缺陷与加固缓存-源站架构在路径解析分歧下的隔离效果"""
import posixpath
from dataclasses import dataclass
from urllib.parse import unquote

SAFE_MIMES = {".css": "text/css", ".js": "application/javascript", ".ico": "image/x-icon"}
SESSIONS = {"sid=alice_demo": '{"user":"alice","account_id":"DEMO-1001"}'}
FORBIDDEN = ("..", "%2e", "%2f", "%5c", ";", "%3b", "%00")


@dataclass
class Resp:
    status: int
    ctype: str
    body: str
    cc: str = ""
    tag: str = "DYNAMIC"


def norm_path(path: str) -> str:
    """按 RFC 3986 语义折叠 '.' 与 '..' 路径段"""
    res = posixpath.normpath(path)
    return res if res.startswith("/") else "/" + res


class MisalignedStack:
    """缺陷架构：宽容源站（前缀回退+矩阵截断+无禁存头）+ 仅看后缀/前缀的边缘缓存"""
    def __init__(self) -> None:
        self.cache = {}

    def _origin(self, raw_path: str, cookie: str) -> Resp:
        clean = norm_path(unquote(raw_path).split(";", 1)[0])
        if clean == "/account/profile" or clean.startswith("/account/profile/"):
            if cookie not in SESSIONS:
                return Resp(401, "application/json", '{"error":"unauthorized"}')
            return Resp(200, "application/json", SESSIONS[cookie])  # 缺陷：缺失 Cache-Control
        if clean == "/static/app.css":
            return Resp(200, "text/css", "body{margin:0}", "public, max-age=3600")
        return Resp(404, "text/plain", "Not Found")

    def request(self, raw_path: str, cookie: str = "") -> Resp:
        if raw_path in self.cache:
            c = self.cache[raw_path]
            return Resp(c.status, c.ctype, c.body, c.cc, "HIT")
        r = self._origin(raw_path, cookie)
        # 缺陷：不校验规范路径、认证态或 MIME，仅匹配静态后缀/前缀即落盘
        is_static_url = raw_path.endswith(tuple(SAFE_MIMES)) or raw_path.startswith("/static/")
        if r.status == 200 and is_static_url:
            self.cache[raw_path] = r
            r.tag = "MISS (STORED)"
        else:
            r.tag = "MISS (BYPASS)"
        return r


class HardenedStack:
    """加固架构：边缘拦截非规范路径 + 尊重源站禁存头 + MIME 强校验 + 源站精确路由"""
    def __init__(self) -> None:
        self.cache = {}

    def _origin(self, raw_path: str, cookie: str) -> Resp:
        if any(t in raw_path.lower() for t in FORBIDDEN):
            return Resp(400, "application/json", '{"error":"bad path"}', "private, no-store, max-age=0")
        if raw_path == "/account/profile":  # 严格精确匹配，拒绝未知尾段
            if cookie not in SESSIONS:
                return Resp(401, "application/json", '{"error":"unauthorized"}', "private, no-store, max-age=0")
            return Resp(200, "application/json", SESSIONS[cookie], "private, no-store, max-age=0")
        if raw_path == "/static/app.css":
            return Resp(200, "text/css", "body{margin:0}", "public, max-age=3600")
        return Resp(404, "text/plain", "Not Found", "private, no-store, max-age=0")

    def _cacheable(self, raw_path: str, cookie: str, r: Resp) -> bool:
        cc = r.cc.lower()
        if cookie or r.status != 200 or "no-store" in cc or "private" in cc or "public" not in cc:
            return False
        return any(raw_path.endswith(ext) and r.ctype == mime for ext, mime in SAFE_MIMES.items())

    def request(self, raw_path: str, cookie: str = "") -> Resp:
        if any(t in raw_path.lower() for t in FORBIDDEN):
            return Resp(400, "text/plain", "Bad Request", "private, no-store", "REJECTED")
        if not cookie and raw_path in self.cache:
            c = self.cache[raw_path]
            return Resp(c.status, c.ctype, c.body, c.cc, "HIT")
        r = self._origin(raw_path, cookie)
        if self._cacheable(raw_path, cookie, r):
            self.cache[raw_path] = r
            r.tag = "MISS (STORED)"
        else:
            r.tag = "MISS (BYPASS)"
        return r


if __name__ == "__main__":
    cases = [
        ("路径映射分歧", "/account/profile/nonexistent.css"),
        ("矩阵分隔符分歧", "/account/profile;v1.css"),
        ("编码点段规范化分歧", "/static/..%2faccount/profile"),
        ("正常公开静态资源", "/static/app.css"),
    ]
    for title, stack in [("实验 A：缺陷未对齐架构", MisalignedStack()), ("实验 B：加固对齐架构", HardenedStack())]:
        print(f"=== {title} ===")
        for label, path in cases:
            auth = stack.request(path, cookie="sid=alice_demo")
            anon = stack.request(path, cookie="")
            verdict = "⚠️ 泄露风险" if "DEMO-1001" in anon.body else "✅ 安全隔离"
            print(f"[{label}] {path}")
            print(f"  登录请求 -> {auth.status} | {auth.tag} | CT={auth.ctype}")
            print(f"  匿名再读 -> {anon.status} | {anon.tag} | 结论={verdict}")
```

### 实测运行输出与架构解读

```text
=== 实验 A：缺陷未对齐架构 ===
[路径映射分歧] /account/profile/nonexistent.css
  登录请求 -> 200 | MISS (STORED) | CT=application/json
  匿名再读 -> 200 | HIT | 结论=⚠️ 泄露风险
[矩阵分隔符分歧] /account/profile;v1.css
  登录请求 -> 200 | MISS (STORED) | CT=application/json
  匿名再读 -> 200 | HIT | 结论=⚠️ 泄露风险
[编码点段规范化分歧] /static/..%2faccount/profile
  登录请求 -> 200 | MISS (STORED) | CT=application/json
  匿名再读 -> 200 | HIT | 结论=⚠️ 泄露风险
[正常公开静态资源] /static/app.css
  登录请求 -> 200 | MISS (STORED) | CT=text/css
  匿名再读 -> 200 | HIT | 结论=✅ 安全隔离
=== 实验 B：加固对齐架构 ===
[路径映射分歧] /account/profile/nonexistent.css
  登录请求 -> 404 | MISS (BYPASS) | CT=text/plain
  匿名再读 -> 404 | MISS (BYPASS) | 结论=✅ 安全隔离
[矩阵分隔符分歧] /account/profile;v1.css
  登录请求 -> 400 | REJECTED | CT=text/plain
  匿名再读 -> 400 | REJECTED | 结论=✅ 安全隔离
[编码点段规范化分歧] /static/..%2faccount/profile
  登录请求 -> 400 | REJECTED | CT=text/plain
  匿名再读 -> 400 | REJECTED | 结论=✅ 安全隔离
[正常公开静态资源] /static/app.css
  登录请求 -> 200 | MISS (BYPASS) | CT=text/css
  匿名再读 -> 200 | MISS (STORED) | 结论=✅ 安全隔离
```

留意实验 B 第 4 组用例的工程启示：已登录用户同域访问 `/static/app.css` 因携带 Cookie 而触发 `BYPASS`，直到匿名请求才落盘。这正解释了生产架构将静态资产迁至**独立无 Cookie 子域名（如 `static.example.test`）**的双重收益——既彻底隔绝会话凭据外溢，又确保高 CDN 命中率。

---

## 五、生产环境纵深防御架构与多栈安全加固

### 5.1 边缘代理层：Nginx 防缓存欺骗加固配置

```nginx
# 1. 上游真实 Content-Type 非静态标记（白名单返回 0 允许缓存，其余默认返回 1 跳过落盘）
# 注意：切勿在 rewrite 阶段的 if/set 中提前读取 $upstream_http_*，应交由 proxy_no_cache 在收到上游响应头后延迟求值
map $upstream_http_content_type $skip_non_static_mime {
    default                                            1;
    "~*^text/css(\s*;|$)"                              0;
    "~*^(text|application)/javascript(\s*;|$)"         0;
    "~*^image/(png|jpeg|webp|x-icon|svg\+xml)(\s*;|$)" 0;
    "~*^font/(woff2|woff)(\s*;|$)"                     0;
}

# 2. 携带会话 Cookie 或 Authorization 头时跳过共享缓存
map "$http_cookie$http_authorization" $has_auth {
    default 1;
    ""      0;
}

proxy_cache_path /var/cache/nginx/static levels=1:2 keys_zone=static_cache:64m max_size=2g inactive=30m use_temp_path=off;

server {
    listen 443 ssl http2;
    server_name app.example.test;

    # 3. 仅校验 '?' 之前的原始路径段，拦截点段遍历、编码斜杠与矩阵分号等歧义 URI（避免误杀查询参数如 ?next=%2Fhome）
    if ($request_uri ~* "^[^?]*(\.\.|%2e|%2f|%5c|;|%3b|%00)") {
        return 400;
    }

    # 4. 动态 API 路由：彻底关闭共享缓存并强制注入禁存头
    location /api/ {
        proxy_pass http://app_backend;
        proxy_no_cache 1;
        proxy_cache_bypass 1;
        add_header Cache-Control "private, no-store, max-age=0" always;
    }

    # 5. 受控静态目录：尊重源站 Cache-Control，叠加认证绕过与 MIME 强校验
    location ^~ /static/ {
        proxy_pass http://static_origin;
        proxy_cache static_cache;
        proxy_cache_key "$scheme://$server_name$uri";
        proxy_cache_valid 200 1h; # 绝不使用 proxy_ignore_headers 忽略 Cache-Control / Set-Cookie

        proxy_cache_bypass $has_auth;
        # proxy_no_cache 在收到上游响应头后延迟求值，任一参数非空且非 0 即跳过落盘
        proxy_no_cache $has_auth $skip_non_static_mime;
        add_header X-Cache-Status $upstream_cache_status always;
    }
}
```

### 5.2 后端应用层：Node.js / Express 严格路由与路径守卫

```javascript
// Node.js / Express 防 Web 缓存欺骗防御中间件与严格路由示例
const express = require("express");

/** 1. 路径规范性前置守卫：拦截未规范点段、编码斜杠与矩阵分隔符 */
function canonicalPathGuard(req, res, next) {
  const rawPath = req.originalUrl.split("?")[0]; // 读取未归一化原始路径
  if (/(\.\.|%2e|%2f|%5c|;|%3b|%23|%00|\\)/i.test(rawPath) || rawPath.includes("//")) {
    res.setHeader("Cache-Control", "private, no-store, max-age=0");
    return res.status(400).json({ error: "Non-canonical request path rejected" });
  }
  return next();
}

/** 2. 动态接口默认强制禁存中间件（RFC 9111） */
function noStoreDynamicResponses(req, res, next) {
  res.setHeader("Cache-Control", "private, no-store, max-age=0");
  res.setHeader("Pragma", "no-cache");
  res.setHeader("X-Content-Type-Options", "nosniff");
  return next();
}

function buildSecureApp() {
  const app = express();
  app.set("strict routing", true);
  app.set("case sensitive routing", true);
  app.use(canonicalPathGuard);

  // 严格精确匹配 /api/v1/account/profile，杜绝未知尾段回退
  const apiRouter = express.Router({ strict: true, caseSensitive: true });
  apiRouter.use(noStoreDynamicResponses);
  apiRouter.get("/account/profile", (req, res) => {
    res.json({ user: "alice", role: "member", note: "private dynamic response" });
  });

  app.use("/api/v1", apiRouter);
  app.use((req, res) => {
    res.setHeader("Cache-Control", "private, no-store, max-age=0");
    res.status(404).json({ error: "Route not found" });
  });
  return app;
}

module.exports = { canonicalPathGuard, noStoreDynamicResponses, buildSecureApp };
```

### 5.3 Web 架构师防缓存欺骗六步加固清单

1. **物理级动静域名分离**：将静态资源托管至独立**无 Cookie 子域名**（`static.example.test`）或对象存储，业务主域原则上关闭共享缓存。
2. **动态响应显式 `private, no-store`**：在全局中间件默认下发禁存头，不依赖缺省隐式行为。
3. **禁止 CDN 覆盖源站禁存头**：定期核查 CDN 策略，清除强制忽略 `Cache-Control` 的后缀缓存规则。
4. **MIME 与扩展名强校验**：落盘前核验上游真实 `Content-Type` 属于静态白名单，阻断 `text/html` 与 `application/json` 入库。
5. **边缘与源站统一规范化及精确路由**：协同拒绝含 `..`、编码分隔符与矩阵分号的路径；未知尾段统一返回 `404`。
6. **纳入 CI 响应头回归测试**：自动化断言核心认证接口含 `no-store` 且非规范路径返回 `400`/`404`。

> [!TIP]
> **逆向与前端工程视角衔接**：抓包分析成熟大型 Web 平台时，常可观察到登录态 Cookie 仅绑定业务主域，而全部静态 JS/CSS 均由独立无 Cookie 域加内容哈希指纹分发。理解这一边界设计，有助于在前端逆向与架构测绘时快速区分公共资产与受鉴权动态数据源。

---

## 课后动手小练习

### 练习 1：CDN 静态目录规则与路径规范化架构审计

某站点将动态接口与静态资源置于同域 `shop.example.test`：CDN 对 `/assets/` 前缀开启“忽略源站 `Cache-Control` 缓存 15 分钟”且转发前不做点段规范化；后端框架则严格按 RFC 3986 对收到的路径执行解码与 `..` 折叠后再交给路由。请分析该架构为何存在私有数据落入共享缓存的风险，并指出修复方向。

<details>
<summary>点击查看参考答案与解析</summary>

成因在于**边缘未规范化、源站先解码折叠**的不对称解析，叠加 CDN 忽略源站 `Cache-Control` 头的危险策略：边缘节点按原始字面静态目录前缀将响应判定为可缓存，而源站折叠点段后实际路由到了需认证的动态接口并返回私有正文。修复上应禁止 CDN 覆盖源站禁存头、由边缘与源站协同拒绝非规范点段及编码斜杠，并将静态资源独立迁移至无 Cookie 子域名。

</details>

### 练习 2：Nginx 反向代理缓存配置排错

请审阅下方 Nginx 片段，指出其中可能诱发 Web 缓存欺骗的关键配置缺陷并给出改进思路：

```nginx
location ~* \.(css|js|png|ico)$ {
    proxy_pass http://dynamic_app_upstream;
    proxy_cache app_cache;
    proxy_ignore_headers Cache-Control Expires Set-Cookie;
    proxy_cache_valid 200 10m;
}
```

<details>
<summary>点击查看参考答案与解析</summary>

核心缺陷包括：静态后缀正则直接反代至动态应用上游、`proxy_ignore_headers` 强行废除了后端的 `Cache-Control` 与 `Set-Cookie` 隔离声明，且未绕过含认证凭据的请求或校验上游真实 `Content-Type`。应移除 `proxy_ignore_headers`、实现静态上游与动态应用解耦，并在写缓存前增加认证态绕过与静态 MIME 白名单校验。

</details>

### 练习 3：响应头与路由边界防御设计

某团队将核心账户接口 `/api/profile` 的响应头设为 `Cache-Control: no-cache`，但后端仍保留宽容前缀匹配（对附加未知尾段的路径返回 `200 OK`）。请简述这两项配置为何仍未形成完备防御。

<details>
<summary>点击查看参考答案与解析</summary>

依据 RFC 9111，`Cache-Control: no-cache` 仅要求复用前再验证，并不禁止共享缓存落盘存储，高敏动态接口必须显式返回 `Cache-Control: private, no-store, max-age=0`。同时，宽容尾段回退会使动态接口在形态上匹配静态扩展名规则，后端应开启严格精确路由并对未知尾段与非规范路径直接返回 `404` 或 `400`。

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[Web 共享缓存机制、缓存键分歧与缓存投毒防御](./26-web-cache-poisoning.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[HTTP 请求走私、帧边界一致性与协议降级防御](./28-request-smuggling.md)

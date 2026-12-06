# Web 共享缓存机制、缓存键分歧与缓存投毒防御（Web cache poisoning）

> 📍 **当前位置**：[首页](../../README.md) › [🧭 通关向导](../../LEARNING-PATH.md) › [补充支线](../README.md) › [W.5 PortSwigger Web 安全实验室（32 专题）](./README.md) › 第 27 / 32 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [补充支线：Web / JavaScript 逆向方向](../README.md) |
> | **所属课程** | [W.3 PortSwigger Web Security Academy（全 32 个官网专题）](./README.md)（第 26 / 32 课） |
> | **原课程直达** | [Web cache poisoning — PortSwigger Web Security Academy](https://portswigger.net/web-security/web-cache-poisoning) |
> | **时长 / 章节范围** | PortSwigger 官网专题（涵盖 RFC 9111 共享缓存原理、缓存键与未入键输入模型、两阶段缓存投毒机理、九类缓存设计与实现分歧、本地 Python 缓存对齐实验，以及 Nginx / Express 纵深加固） |
> | **前置知识** | 完成 [25 HTTP Host header attacks](./25-host-header.md)，熟悉 HTTP/1.1 请求响应报文、CDN/反向代理架构与基本缓存控制响应头 |
> | **资料溯源与严谨度标注** | 基于 PortSwigger Web Security Academy 官网 *Web cache poisoning* 专题正文与大纲（结合 2018《Practical Web Cache Poisoning》与 2020《Web Cache Entanglement》研究脉络）及 RFC 9111 规范编写；文中本地 Python 与 JS 代码均经实测或语法校验，全文采用 Web 架构师与蓝队防御工程视角，严禁对未授权目标实施测试 |

---

## 本节学习目标

学完本课，你将能够：

1. 准确区分**私有缓存（浏览器）**与**共享缓存（CDN / 反向代理）**的作用边界，掌握 `Cache-Control`、`Age`、`Vary` 等 RFC 9111 核心指令的协议语义。
2. 深入理解 **缓存键（Cache Key）** 与 **未入键输入（Unkeyed Input）** 的划分机理，从底层解释为何“源站隐式依赖未入键输入”会破坏共享缓存的隔离契约。
3. 清晰掌握 Web 缓存投毒的两阶段模型（异常响应诱发 + 共享缓存落盘分发），并准确区分本课 **Web 缓存投毒** 与下一课 **Web 缓存欺骗** 的本质差异。
4. 系统识别九类典型缓存设计与实现隐患（覆盖头反射、多头联动、未入键 Cookie、`Vary` 误配、内部片段缓存、被剥离查询参数、参数伪装、Fat GET 与 URL 规范化差异）。
5. 能在本地运行 Python 缓存对齐对比实验，并在 Nginx 与 Node.js/Express 生产栈中落地边缘清洗、缓存键对齐及显式 `Cache-Control` / `Vary` 防御配置。

---

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **Web Cache Poisoning** | Web 缓存投毒 | 缓存键与源站输入边界错配，使异常响应落入共享缓存并批量分发给其他正常用户的架构缺陷 |
| **Shared Cache** | 共享缓存 | 位于客户端与源站之间、跨用户复用响应副本的中间层（如 CDN、Varnish、Nginx `proxy_cache`） |
| **Private Cache** | 私有缓存 | 仅服务于单一终端用户的本地缓存（如浏览器缓存），副本不会跨用户共享 |
| **Cache Key** | 缓存键 | 共享缓存用于判定“两条请求是否等价”的字段集合（通常为方法、路径、查询串与 `Host`） |
| **Unkeyed Input** | 未入键输入 | 未参与计算缓存键、却仍随请求转发给后端源站的字段（如代理覆盖头、部分 Cookie、被剥离参数或 GET 请求体） |
| **Cache Buster** | 缓存破坏因子 | 在授权测试或预发排障时附加的唯一无害参数/头，用于隔离诊断槽位，避免影响正常线上缓存 |
| **`Vary` Header** | 响应变体头 | RFC 9111 响应头，指示共享缓存除基础键外还需按指定请求头（如 `Accept-Encoding`）拆分副本 |
| **`Cache-Control`** | 缓存控制头 | 定义响应能否被共享/私有缓存存储、有效期（`max-age`/`s-maxage`）与再验证策略的核心指令 |
| **Parameter Cloaking** | 参数伪装 | 缓存与源站对查询分隔符（`&` 与 `;`）解析不一致，导致某参数被缓存忽略却被源站独立解析 |
| **Fat GET Request** | 含体 GET 请求 | 携带消息体的非典型 `GET` 请求；缓存层忽略其请求体，但部分后端框架会读取其中参数 |
| **Internal Cache** | 内部片段缓存 | 应用进程或 Redis 内缓存的局部页面片段，其索引键常独立于外层 CDN 缓存键 |
| **Param Miner** | 参数/头发现插件 | PortSwigger 提供的 Burp Suite 扩展，用于在授权安全评估中系统盘点源站隐式接受的未入键头与参数 |

---

## 一、Web 缓存架构基础与 RFC 9111 缓存键机制

### 1.1 共享缓存的价值与 RFC 9111 核心响应头

在高并发 Web 架构中，若全球用户的每次刷新都直接回源（Hit Origin）查库渲染，源站集群会迅速过载且跨地域延迟陡增。因此，现代系统在浏览器**私有缓存（Private Cache）**之外，普遍在入口部署 **CDN（Cloudflare / Fastly / Akamai）** 或自建反向代理（Varnish / Nginx）作为**共享缓存（Shared Cache）**：当首个请求触发回源后，代理将可缓存响应按 TTL 暂存，后续等价请求直接由边缘命中（`HIT`）返回。

HTTP 缓存行为由 **RFC 9111（HTTP Caching）** 规范定义，日常架构排障重点关注以下四个响应头：

- **`Cache-Control`**：`public` 允许共享缓存存储；`private` 仅限浏览器缓存、严禁共享缓存；`no-store` 彻底禁止任何缓存落盘；`no-cache` 允许存储但每次复用前必须回源校验新鲜度；`max-age` / `s-maxage` 分别控制通用与共享缓存的 TTL 秒数。
- **`Vary`**：声明“二级缓存键”，例如 `Vary: Accept-Encoding` 要求 `gzip` 与 `br` 压缩副本分开存放。
- **`Age`**：共享缓存已持有当前副本的秒数，结合 `max-age` 可估算剩余有效期。
- **`X-Cache` / `CF-Cache-Status`**：常见代理观测扩展头（`HIT`、`MISS`、`BYPASS`、`DYNAMIC`），用于确认响应是否由缓存直接代答。

### 1.2 缓存键（Cache Key）与未入键输入（Unkeyed Input）

共享缓存不可能按 HTTP 请求的每一个字节做精确比对（否则不同用户的 `User-Agent`、`Cookie` 会让缓存命中率归零）。它只提取少量核心字段构成 **缓存键（Cache Key）**，其余部分统称 **未入键输入（Unkeyed Input）**：

```text
+-----------------------------------------------------------------------+
| HTTP/1.1 请求报文                       是否进入共享缓存键 (Cache Key) |
+-----------------------------------------------------------------------+
| GET /home?lang=zh HTTP/1.1            [KEYED]   方法 + 路径 + 查询串   |
| Host: portal.example.test             [KEYED]   虚拟主机域名           |
| Accept-Encoding: gzip                 [VARY]    响应声明 Vary 时入键   |
+-----------------------------------------------------------------------+
| X-Forwarded-Host: mirror.test         [UNKEYED] 代理覆盖头 (高频盲区)  |
| X-Forwarded-Scheme: http              [UNKEYED] 协议覆盖头 (高频盲区)  |
| Cookie: fehost=dev-node; sid=...      [UNKEYED] 静态策略常不纳入键     |
| User-Agent: Mozilla/5.0 ...           [UNKEYED] 默认不入键             |
| (可选请求体) override=1                [UNKEYED] GET 请求体被缓存忽略   |
+-----------------------------------------------------------------------+
```

**Web 缓存投毒的本质，是“缓存层假设与源站实现之间的契约破裂”**：缓存默认 `[UNKEYED]` 字段不会改变响应语义；一旦源站代码在生成可缓存响应时，悄悄读取了某个 `[UNKEYED]` 字段（如 `X-Forwarded-Host`）并将其拼入脚本引用、HTML 或 `302 Location`，共享缓存便会把这份异常响应写入合法的 `[KEYED]` 槽位，随后批量广播给所有访问该 URL 的正常用户。

```mermaid
flowchart LR
    P["异常请求: GET /home 携带未入键头 X-Forwarded-Host"] --> C1["共享缓存计算键: GET + portal.example.test + /home"]
    C1 -->|"缓存未命中 MISS"| O["缺陷源站: 误读未入键头拼装页面静态资源 URL"]
    O -->|"返回 200 OK 与 Cache-Control: public"| C2["共享缓存落盘: 异常副本写入 /home 公共槽位"]
    U["普通用户: 正常请求 GET /home"] --> C2
    C2 -->|"缓存命中 HIT"| R["普通用户收到被污染的共享副本"]
```

### 1.3 研究演进与“缓存投毒 vs. 缓存欺骗”辨析

PortSwigger 研究团队（James Kettle）于 2018 年发布《*Practical Web Cache Poisoning*》、2020 年发布《*Web Cache Entanglement*》，系统揭示了代理缓存键、隐藏覆盖头与 URL 规范化在真实生产环境中的普遍错配。学习时务必将本课与下一课（第 27 课）清晰区分：

| 对比维度 | Web 缓存投毒（Web Cache Poisoning，本课） | Web 缓存欺骗（Web Cache Deception，第 27 课） |
| :--- | :--- | :--- |
| **核心方向** | **写入污染**：向公共缓存注入异常副本并广播给他人 | **读取泄露**：诱导已登录用户的私有敏感响应落入公共缓存 |
| **根本成因** | 源站使用**未入键输入**生成可缓存公共响应 | 缓存与源站对 **URL 路径/静态后缀规则** 的解析分歧 |
| **典型影响** | 批量分发异常脚本引用、重定向异常或缓存型拒绝服务 | 泄露用户资料、会话凭据或个人业务接口数据 |

> [!TIP]
> **Web 逆向与前端调试视角衔接**：在 Chrome DevTools 的 `Network` 面板分析大型网站接口或排查前端发版延迟时，重点留意响应头的 `Age`、`Cache-Control`、`Vary` 与 `X-Cache` / `CF-Cache-Status`。只要看到 `Age` 递增且 `X-Cache: HIT`，说明响应由中间 CDN 直接代答而未触达后端——这对定位多级缓存拓扑、分析静态 JS 缓存滞后非常实用。

---

## 二、缓存投毒的两阶段机理与风险评估模型

PortSwigger 将 Web 缓存投毒概括为两个必要阶段：**① 诱发非预期/有害源站响应（Elicit）**，以及 **② 使该响应被共享缓存存储并分发给目标用户（Cache & Serve）**。从蓝队审计与架构评审视角，风险排查可拆为三步闭环：

1. **第一步：盘点未入键输入（Identify & Evaluate Unkeyed Inputs）**
   - **白盒审计**：核查 CDN/Nginx 缓存键规则（是否剥离了 `utm_*`、是否忽略查询串），并在后端代码中检索 `X-Forwarded-*`、`X-Host`、`X-Original-URL`、`req.cookies` 及 `GET` 请求体读取逻辑。
   - **授权环境中的安全隔离（Cache Buster）**：在预发环境或授权实验靶场验证时，**绝不可**直接向公共首页裸发诊断头，必须附加唯一无害的**缓存破坏因子（Cache Buster）**（如独立查询参数 `?audit_cb=20261205`），确保诊断响应只写入隔离槽位而不影响正常流量。在授权渗透场景下，Burp Suite 的 **Param Miner** 扩展可自动附加 Cache Buster 并系统盘点源站隐式接受的隐藏头与参数。
2. **第二步：追踪源站数据流（Analyze Origin Processing）**
   - 检查未入键输入是否流入 `<script src>`、`<link rel="canonical">`、内联 JS、`301/302 Location` 重定向或可缓存的错误页模板，确认输出点是否缺少白名单收敛或严格编码。
3. **第三步：核验缓存准入条件与业务影响面（Verify Cacheability & Impact）**
   - 共享缓存通常会检验 HTTP 状态码（常见缓存 `200`/`301`/`302`/`404`）、`Cache-Control` 策略以及是否含 `Set-Cookie`（带 `Set-Cookie` 常被跳过缓存）。
   - **影响放大效应**：单独看，“修改自己的 `X-Forwarded-Host` 让当前响应反射异常文本”往往难以直接跨用户生效；但一旦叠加共享缓存，它就会转化为**类似存储型的批量分发缺陷**。其最终危害取决于**响应缺陷严重度 × 命中该缓存键的访问热度与 TTL 时长**（例如首页 `/` 或全站公共配置文件 `/config.js` 的影响远大于冷门路径）。

---

## 三、九类典型缓存设计缺陷与实现分歧全景剖析

依据 PortSwigger 课程体系，Web 缓存投毒隐患可分为**缓存设计层缺陷（Design Flaws）**与**缓存实现/解析分歧（Implementation Flaws）**两大类，共九种高频模式：

| 分类 | 隐患模式 | 架构错配根因 | 核心修复方向 |
| :--- | :--- | :--- | :--- |
| **设计层** | **1. 未入键代理覆盖头反射** | 缓存键仅含 `Host`，源站却信任未入键的 `X-Forwarded-Host`/`X-Host`/`X-Original-URL` 生成资源链接或路由 | 边缘网关清空覆盖头；源站改用静态规范源常量 |
| **设计层** | **2. 多未入键头联动重定向** | `X-Forwarded-Scheme: http` 触发源站强制跳转 HTTPS 的 `302`，同时 `X-Forwarded-Host` 控制 `Location` 目标域 | 禁止后端凭未校验头判断协议与域名；HTTPS 跳转由边缘统一完成 |
| **设计层** | **3. 未入键 Cookie 参与渲染** | 公共可缓存页读取未入键的语言/区域/节点 Cookie（如 `fehost`）渲染页面，却仍声明 `public` 缓存 | 依赖 Cookie 变化的内容严禁共享缓存，或改用 URL 路径前缀区分 |
| **设计层** | **4. `Vary` 缺失或误配** | 响应随某请求头（如 `Origin`）动态变化却漏写 `Vary`；或将高基数头（`User-Agent`）写入 `Vary` 造成碎片化与定向风险 | 仅对少量低基数受控头设置 `Vary`（如 `Accept-Encoding`） |
| **设计层** | **5. 应用内部片段缓存污染** | 应用进程/Redis 缓存全站共用 `<head>` 片段时未使用请求域隔离键，导致跨 URL、绕过外层 CDN 独立槽位污染 | 内部片段缓存严禁依赖任何请求上下文变量，只缓存纯静态内容 |
| **实现层** | **6. 未入键查询串 / 剥离 `utm_*`** | CDN 为提命中率将查询串或 `utm_*` 排除出缓存键，却仍原样转发给源站，源站将参数反射进响应 | **坚持“忽略即剥离”**：排除出缓存键的参数必须在回源前同步删除 |
| **实现层** | **7. 参数伪装（Parameter Cloaking）** | CDN 仅按 `&` 切分参数剥离 `utm_*`，但后端同时把 `;` 当作分隔符，拆出隐藏覆盖参数 | 统一边缘与源站解析规范，禁用后端非标准 `;` 查询分隔符 |
| **实现层** | **8. Fat GET 与方法覆盖头** | 缓存按规范忽略 `GET` 请求体及 `X-HTTP-Method-Override`，但后端框架合并读取了请求体参数 | 边缘直接 `400` 拒绝含请求体的 `GET/HEAD`，并清除方法覆盖头 |
| **实现层** | **9. URL 规范化差异** | 缓存算键时对百分号编码或点段自动解码归一化，而源站或浏览器保留原始编码状态，引发键合并错配 | 边缘先执行单一严格的 RFC 3986 规范化，再同步用于算键与回源 |

### 3.1 重点深挖：参数伪装（Parameter Cloaking）与内部片段缓存

**1）参数伪装（Parameter Cloaking）的跨层裂缝**
假设 CDN 为优化广告落地页命中率，配置为“按 `&` 分隔查询串并剔除 `utm_content`”，却未在转发源站前删除该字段。当请求路径如下时：

```text
请求 URI: /api/config?callback=initApp&utm_content=promo;callback=overrideFn

1) CDN 缓存层（仅识别 '&'）：
   - callback = initApp                         -> [纳入缓存键]
   - utm_content = promo;callback=overrideFn    -> 匹配 utm_* 规则 -> [排除出缓存键!]
   => 缓存键等价于: /api/config?callback=initApp

2) 遗留后端框架（如部分旧版 Rails/CGI 解析器同时把 '&' 和 ';' 视为分隔符）：
   - callback = initApp -> utm_content = promo -> callback = overrideFn (后者覆盖前者!)
   => 源站产出 callback=overrideFn 的响应，并被写入正常用户的缓存键!
```

**2）内部片段缓存（Internal Cache）的隐蔽性**
不少 CMS/SSR 系统在应用层或 Redis 内缓存公共页头片段（如 `fragment:header`）。这类内部缓存既不输出 `X-Cache` 响应头，也不感知外层 CDN 的 Cache Buster。只要渲染该片段时读取了未清洗的 `X-Forwarded-Host`，即使外部请求带着随机查询参数，也会把异常脚本地址写入全站共用的 Redis 片段中。

> [!WARNING]
> **架构设计四大高频避坑指南**
> 1. **切勿把 `Cache-Control: no-cache` 当成“禁止缓存”**：按 RFC 9111，`no-cache` 允许缓存落盘，仅要求复用前再验证；真正禁止任何共享与本地存储的写法是 **`private, no-store, max-age=0`**。
> 2. **切勿在 CDN “只排除键、不删回源参数”**：只要排除出缓存键的 `utm_*` 仍转发给源站，就有未入键反射与 Parameter Cloaking 风险。
> 3. **切勿盲目在 Nginx 写 `proxy_cache_valid any 10m`**：缓存 `400`/`404`/`5xx` 等错误状态码，极易被畸形未入键头诱发大面积缓存型拒绝服务（Cache Poisoning DoS）。
> 4. **切勿把动态脚本伪装成的 `.js`/`.json` 误当纯静态文件**：例如动态渲染的 `/config.js` 若读取请求头或查询参数，其风险等同于动态 HTML。

---

## 四、本地防御实验：Python 共享缓存与源站对齐对比模拟器

下面通过一个零外部依赖的本地 Python 标准库脚本，直观复现**未入键输入如何污染共享缓存**，并对比验证**边缘清洗 + 缓存键对齐 + Fat GET 拦截 + 静态规范源 + `private, no-store` 策略**的加固效果。

将以下代码保存为 `cache_alignment_lab.py` 并执行 `python3 cache_alignment_lab.py`：

```python
import time
from urllib.parse import parse_qsl, urlencode, urlsplit

CANONICAL_ORIGIN = "https://portal.example.test"
UNTRUSTED_HEADERS = (
    "x-forwarded-host", "x-host", "x-forwarded-scheme",
    "x-original-url", "x-rewrite-url", "x-http-method-override",
)


class SharedEdgeCache:
    """模拟 CDN/反向代理共享缓存：对比默认错配模式与加固模式"""

    def __init__(self, hardened=False):
        self.hardened = hardened
        self.store = {}  # {cache_key: (status, headers, body, expires_at)}

    def handle(self, method, target, raw_headers, body="", origin_fn=None):
        # 1. 归一化请求头；加固模式下清除客户端可控代理覆盖头
        headers = {k.lower(): v.strip() for k, v in raw_headers.items()}
        if self.hardened:
            for h in UNTRUSTED_HEADERS:
                headers.pop(h, None)
            # 拦截携带请求体的 Fat GET 请求，消除缓存与源站参数解析边界分歧
            if method.upper() == "GET" and body:
                return 400, {"Cache-Control": "no-store", "X-Cache": "BYPASS"}, "Bad Request: Fat GET rejected"

        # 2. 构造共享缓存键（Cache Key）
        parts = urlsplit(target)
        q_pairs = parse_qsl(parts.query, keep_blank_values=True)
        if not self.hardened:
            # 隐患配置：从缓存键剥离 utm_*，却未从回源 URL 中同步删除
            key_q = urlencode([(k, v) for k, v in q_pairs if not k.startswith("utm_")])
            cache_key = (method.upper(), headers.get("host", "").lower(), parts.path, key_q)
        else:
            # 加固配置：完整规范化查询串 + 受控 Vary 维度（Accept-Encoding）
            key_q = urlencode(sorted(q_pairs))
            ae = headers.get("accept-encoding", "identity").lower()
            cache_key = (method.upper(), headers.get("host", "").lower(), parts.path, key_q, ae)

        # 3. 命中缓存直接返回 HIT
        now = time.time()
        if cache_key in self.store and self.store[cache_key][3] > now:
            st, hdrs, resp_body, _ = self.store[cache_key]
            return st, {**hdrs, "X-Cache": "HIT"}, resp_body

        # 4. 未命中则回源，并按 RFC 9111 Cache-Control 决定是否允许共享缓存
        st, hdrs, resp_body = origin_fn(method, target, headers)
        cc = hdrs.get("Cache-Control", "").lower()
        if method.upper() == "GET" and st == 200 and "no-store" not in cc and "private" not in cc and "public" in cc:
            self.store[cache_key] = (st, dict(hdrs), resp_body, now + 300)
        return st, {**hdrs, "X-Cache": "MISS"}, resp_body


def vulnerable_origin(method, target, headers):
    """[反面源站] 读取未入键头 X-Forwarded-Host 与被剥离参数 utm_campaign"""
    host = headers.get("x-forwarded-host") or headers.get("host", "portal.example.test")
    campaign = dict(parse_qsl(urlsplit(target).query)).get("utm_campaign", "default")
    body = f'<!-- campaign={campaign} --> <script src="https://{host}/app.js"></script>'
    return 200, {"Cache-Control": "public, max-age=300"}, body


def hardened_origin(method, target, headers):
    """[加固源站] 私有路由禁用共享缓存；公共页仅用静态规范源并声明 Vary"""
    if urlsplit(target).path == "/api/me":
        return 200, {"Cache-Control": "private, no-store, max-age=0"}, '{"user":"alice"}'
    body = f'<!-- campaign=static --> <script src="{CANONICAL_ORIGIN}/app.js"></script>'
    return 200, {"Cache-Control": "public, max-age=60, s-maxage=300", "Vary": "Accept-Encoding"}, body


def run_case(title, cache, origin_fn):
    print(f"=== {title} ===")
    cases = [
        ("1.异常未入键请求", "/home?utm_campaign=unexpected", {"Host": "portal.example.test", "X-Forwarded-Host": "untrusted.example.invalid", "Accept-Encoding": "gzip"}, ""),
        ("2.普通用户访问  ", "/home", {"Host": "portal.example.test", "Accept-Encoding": "gzip"}, ""),
        ("3.普通用户再访问", "/home", {"Host": "portal.example.test", "Accept-Encoding": "gzip"}, ""),
        ("4.Fat GET 请求  ", "/home", {"Host": "portal.example.test", "Accept-Encoding": "gzip"}, "override=1"),
    ]
    for label, path, hdrs, body in cases:
        st, rh, content = cache.handle("GET", path, hdrs, body=body, origin_fn=origin_fn)
        print(f"[{label}] HTTP {st} | X-Cache={rh['X-Cache']:6s} | {content}")
    if cache.hardened:
        _, h1, _ = cache.handle("GET", "/api/me", {"Host": "portal.example.test"}, origin_fn=origin_fn)
        _, h2, _ = cache.handle("GET", "/api/me", {"Host": "portal.example.test"}, origin_fn=origin_fn)
        print(f"[5.私有接口/api/me] 首次={h1['X-Cache']} | 再次={h2['X-Cache']} | {h2['Cache-Control']}")


if __name__ == "__main__":
    run_case("场景一：存在未入键输入错配的默认缓存", SharedEdgeCache(hardened=False), vulnerable_origin)
    run_case("场景二：边缘清洗 + 键对齐 + 规范源加固", SharedEdgeCache(hardened=True), hardened_origin)
```

本地运行实测输出如下：

```text
=== 场景一：存在未入键输入错配的默认缓存 ===
[1.异常未入键请求] HTTP 200 | X-Cache=MISS   | <!-- campaign=unexpected --> <script src="https://untrusted.example.invalid/app.js"></script>
[2.普通用户访问  ] HTTP 200 | X-Cache=HIT    | <!-- campaign=unexpected --> <script src="https://untrusted.example.invalid/app.js"></script>
[3.普通用户再访问] HTTP 200 | X-Cache=HIT    | <!-- campaign=unexpected --> <script src="https://untrusted.example.invalid/app.js"></script>
[4.Fat GET 请求  ] HTTP 200 | X-Cache=HIT    | <!-- campaign=unexpected --> <script src="https://untrusted.example.invalid/app.js"></script>
=== 场景二：边缘清洗 + 键对齐 + 规范源加固 ===
[1.异常未入键请求] HTTP 200 | X-Cache=MISS   | <!-- campaign=static --> <script src="https://portal.example.test/app.js"></script>
[2.普通用户访问  ] HTTP 200 | X-Cache=MISS   | <!-- campaign=static --> <script src="https://portal.example.test/app.js"></script>
[3.普通用户再访问] HTTP 200 | X-Cache=HIT    | <!-- campaign=static --> <script src="https://portal.example.test/app.js"></script>
[4.Fat GET 请求  ] HTTP 400 | X-Cache=BYPASS | Bad Request: Fat GET rejected
[5.私有接口/api/me] 首次=MISS | 再次=MISS | private, no-store, max-age=0
```

观察对比结果：在**场景一**中，第 2 个干净的普通用户请求直接 `HIT` 命中了被污染的共享副本，拿到了 `untrusted.example.invalid` 脚本源；而在**场景二**中，边缘清洗与静态规范源阻断了输入污染，正常请求（第 2 -> 3 步）仍高效命中共享缓存（`MISS -> HIT`），Fat GET 被边缘以 `400` 直接拒止，私有接口 `/api/me` 则凭借 `private, no-store` 彻底避开共享缓存。

---

## 五、生产环境纵深防御架构与合规审计指南

### 5.1 边缘代理（Nginx）安全缓存与覆盖头清洗配置

```nginx
proxy_cache_path /var/cache/nginx/portal levels=1:2 keys_zone=portal_cache:50m
                 max_size=2g inactive=30m use_temp_path=off;

server {
    listen 443 ssl http2;
    server_name portal.example.test;

    # 1. 拒绝携带非零 Content-Length（含前导零写法）或 Transfer-Encoding 的 Fat GET / HEAD 请求
    set $fat_get "";
    if ($request_method ~* "^(GET|HEAD)$")  { set $fat_get "A"; }
    if ($http_content_length ~ "^0*[1-9]")  { set $fat_get "${fat_get}B"; }
    if ($http_transfer_encoding != "")      { set $fat_get "${fat_get}B"; }
    if ($fat_get ~ "^AB")                   { return 400; }

    # 2. 动态与认证态 API：彻底关闭共享缓存并清洗覆盖头
    location /api/ {
        proxy_pass http://portal_backend;
        proxy_cache off;
        add_header Cache-Control "private, no-store, max-age=0" always;
        proxy_set_header Host $server_name;
        proxy_set_header X-Forwarded-Host "";
        proxy_set_header X-Host "";
        proxy_set_header X-Forwarded-Scheme "";
        proxy_set_header X-Original-URL "";
        proxy_set_header X-Rewrite-URL "";
        proxy_set_header X-HTTP-Method-Override "";
    }

    # 3. 无状态公共静态/落地页路由：显式对齐缓存键与安全过滤
    location /public/ {
        proxy_pass http://portal_backend;
        proxy_cache portal_cache;
        proxy_cache_key "$scheme://$server_name$uri$is_args$args";
        # 仅缓存预期成功响应，杜绝缓存 4xx/5xx/意外重定向
        proxy_cache_valid 200 5m;
        # 含认证头或 Cookie 的请求自动绕过共享缓存
        proxy_cache_bypass $http_authorization $http_cookie;
        proxy_no_cache $http_authorization $http_cookie;

        proxy_set_header Host $server_name;
        proxy_set_header X-Forwarded-Host "";
        proxy_set_header X-Host "";
        proxy_set_header X-Forwarded-Scheme "";
        proxy_set_header X-Original-URL "";
        proxy_set_header X-Rewrite-URL "";
        proxy_set_header X-HTTP-Method-Override "";
        add_header X-Cache-Status $upstream_cache_status always;
    }
}
```

### 5.2 应用层（Node.js / Express）显式缓存策略与边界守卫

```javascript
const CANONICAL_ORIGIN = process.env.APP_CANONICAL_ORIGIN || "https://portal.example.test";
const ALLOWED_LANGS = new Set(["zh-CN", "en-US"]);

// 1. 边界守卫中间件：拦截携带 Content-Length 或 Transfer-Encoding 的 Fat GET/HEAD，并清除代理覆盖头
function cacheBoundaryGuard(req, res, next) {
  const isGetOrHead = req.method === "GET" || req.method === "HEAD";
  const contentLength = Number(req.headers["content-length"] || 0);
  const hasBody =
    Number.isNaN(contentLength) ||
    contentLength !== 0 ||
    Boolean(req.headers["transfer-encoding"]);
  if (isGetOrHead && hasBody) {
    res.set("Cache-Control", "no-store");
    return res.status(400).json({ error: "GET/HEAD body not allowed" });
  }
  for (const h of [
    "x-forwarded-host", "x-host", "x-forwarded-scheme",
    "x-original-url", "x-rewrite-url", "x-http-method-override",
  ]) {
    delete req.headers[h];
  }
  return next();
}

// 2. 路由级缓存策略：强制显式区分私有动态接口与公共静态资源
function setCachePolicy({ scope, maxAge = 0, sMaxAge = 0, vary = [] }) {
  return (req, res, next) => {
    if (scope === "private") {
      res.set("Cache-Control", "private, no-store, max-age=0");
    } else {
      res.set("Cache-Control", `public, max-age=${maxAge}, s-maxage=${sMaxAge}`);
      if (vary.length) res.set("Vary", vary.join(", "));
    }
    return next();
  };
}

// 3. 公共落地页渲染：始终采用静态规范源，仅对白名单语言参数做收敛
function renderLanding(req, res) {
  const lang = ALLOWED_LANGS.has(req.query.lang) ? req.query.lang : "zh-CN";
  res.type("text/html; charset=utf-8").send(
    `<html lang="${lang}"><head><link rel="canonical" href="${CANONICAL_ORIGIN}/">` +
    `<script src="${CANONICAL_ORIGIN}/static/app.js" defer></script></head><body>Welcome</body></html>`
  );
}

module.exports = { cacheBoundaryGuard, setCachePolicy, renderLanding };
```

### 5.3 Web 架构师缓存安全六步加固清单

1. **最小化共享缓存范围**：仅对纯静态、无身份依赖的资源开启共享缓存；所有动态/认证路由统一声明 `Cache-Control: private, no-store, max-age=0`。
2. **彻底清除非标准覆盖头依赖**：在最外层 CDN/代理清空 `X-Forwarded-Host`、`X-Host`、`X-Forwarded-Scheme`、`X-Original-URL`、`X-HTTP-Method-Override`，并在应用框架侧关闭对应的隐式解析开关。
3. **严格执行“忽略即剥离”与解析一致**：凡从缓存键剔除的追踪参数（如 `utm_*`），转发回源前必须先从 URI 删除；统一禁用非标准 `;` 查询分隔符并拒绝 Fat GET。
4. **审慎配置 `Vary` 与内部片段缓存**：仅对少量受控低基数头（如 `Accept-Encoding`）使用 `Vary`；应用内部 Redis/内存片段缓存严禁依赖任意请求头或查询参数。
5. **消除终端输出注入点与部署严格 CSP**：即便边缘配置误配，严格的输出编码、静态 `CANONICAL_ORIGIN` 与限制脚本白名单域的 **Content-Security-Policy** 仍能作为最后一道兜底防线。
6. **在授权预发环境中定期自动化巡检**：结合 DevTools、CI 响应头断言脚本以及授权环境下的 **Burp Suite（Param Miner / Burp Scanner）** 持续审计隐藏覆盖头与缓存策略变更。

> [!TIP]
> **逆向与前后端排障视角**：当线上出现“代码已发布但页面配置仍停留在旧版本”或“同一链接在无痕模式与登录态呈现异常混叠”时，对比带与不带随机查询参数的响应头（`Age`、`ETag`、`Vary`、`X-Cache`），可迅速锁定问题出在浏览器私有缓存、边缘 CDN 共享缓存，还是应用内部片段缓存。

---

## 课后动手小练习

### 练习 1：CDN 营销参数优化配置审计——识别 Parameter Cloaking 隐患

某站点在 CDN 做了如下“提命中率优化”：
- 算键时按 `&` 切分查询串，忽略所有 `utm_*` 参数；
- 缓存未命中时把**客户端原始完整 URL 原样转发**给一款同时支持 `&` 与 `;` 分隔符的遗留后端；
- 后端将 `raw_request_uri` 直接写入 `<link rel="canonical">`，并返回 `Cache-Control: public, max-age=600`。

请指出上述架构中的两处高危缓存投毒隐患，并给出修复方案。

<details>
<summary>点击查看参考答案与解析</summary>

**两处高危隐患**：
1. **未入键参数直接反射进公共缓存**：`utm_*` 被排除出缓存键却仍送达后端并反射入 `public` 缓存的 HTML，任何带异常 `utm_*` 的回源请求都会污染公共缓存槽位达 10 分钟。
2. **分隔符不一致引发参数伪装（Parameter Cloaking）**：面对 `?lang=zh&utm_source=ad;mode=debug`，CDN 仅认 `&` 会把 `utm_source=ad;mode=debug` 整段排除出缓存键，而遗留后端按 `;` 拆出独立参数 `mode=debug` 改变可缓存页面输出。

**修复方案**：
- 边缘层坚持**“忽略即剥离”**：在转发源站前先从请求 URI 彻底移除 `utm_*`（或采用业务查询参数白名单）；
- 后端禁用非标准 `;` 分隔符，且 `<link rel="canonical">` 仅由受控路由表与白名单参数拼接，严禁回显原始 `raw_request_uri`。

</details>

### 练习 2：Nginx 配置代码审阅——定位三处典型共享缓存缺陷

请审查下方 Nginx 配置，指出 **3 处**可能导致缓存投毒或跨用户串数据的缺陷并给出修改建议：

```nginx
location /articles/ {
    proxy_pass http://cms_upstream;
    proxy_cache main_cache;
    proxy_cache_key "$host$uri";
    proxy_cache_valid any 10m;
    proxy_set_header Host $http_host;
    proxy_set_header X-Forwarded-Host $http_x_forwarded_host;
}
```

<details>
<summary>点击查看参考答案与解析</summary>

1. **透传未入键代理覆盖头（`X-Forwarded-Host $http_x_forwarded_host`）**：缓存键只含 `$host$uri`，但客户端可控的覆盖头被原样送入 CMS，极易导致页面资源链接或重定向被污染。应改为 `proxy_set_header Host $server_name;` 并清空 `proxy_set_header X-Forwarded-Host "";`。
2. **缓存全部状态码（`proxy_cache_valid any 10m`）**：`any` 会把 `400`/`404`/`5xx` 错误页也缓存 10 分钟，易被诱发缓存型拒绝服务。应仅显式缓存成功响应，如 `proxy_cache_valid 200 5m;`。
3. **忽略查询串且未绕过认证态流量**：`$host$uri` 缺失 `$is_args$args`，且未配置 `proxy_cache_bypass` / `proxy_no_cache` 跳过含 `Cookie`/`Authorization` 的登录请求，易导致分页错乱或私密内容落入共享缓存。应改为 `proxy_cache_key "$scheme://$server_name$uri$is_args$args";` 并添加 `proxy_cache_bypass` / `proxy_no_cache`。

</details>

### 练习 3：协议设计思考——如何正确选择 `Cache-Control` 与 `Vary`？

后端团队拟为两个接口配置缓存头：
- **接口甲** `/api/v1/account/summary`（当前登录用户余额与资料）：提议设 `Cache-Control: no-cache` + `Vary: Cookie, User-Agent`；
- **接口乙** `/assets/i18n/zh-CN.json`（公共静态文案，按 `Accept-Encoding` 提供 `gzip`/`br`）：提议只设 `Cache-Control: public, max-age=3600` 不设 `Vary`。

请指出两项提议的协议错误，并给出正确配置。

<details>
<summary>点击查看参考答案与解析</summary>

- **接口甲纠偏**：`no-cache` 并非“禁止存储”（它仍允许共享缓存落盘，只是要求再验证），且对高基数 `Cookie`/`User-Agent` 做 `Vary` 既极度浪费缓存内存又不能替代禁存保护。正确做法是直接返回 `Cache-Control: private, no-store, max-age=0`，彻底禁止共享与本地落盘。
- **接口乙纠偏**：该静态 JSON 根据请求头提供不同压缩编码（`gzip`/`br`），若遗漏 `Vary: Accept-Encoding`，共享缓存会把 `br` 压缩体错发给不支持 Brotli 的客户端导致解码失败。正确配置应为：
  ```http
  Cache-Control: public, max-age=300, s-maxage=3600
  Vary: Accept-Encoding
  ```

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[HTTP Host 请求头机制、路由分歧与安全加固](./25-host-header.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[Web 缓存欺骗的协议机理、路径解析分歧与缓存安全防御](./27-web-cache-deception.md)

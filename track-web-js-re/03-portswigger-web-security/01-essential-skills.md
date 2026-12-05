# Web 安全测试核心必备技能（Essential skills）

> 📍 **当前位置**：[首页](../../README.md) › [🧭 通关向导](../../LEARNING-PATH.md) › [补充支线](../README.md) › [W.5 PortSwigger Web 安全实验室（32 专题）](./README.md) › 第 1 / 32 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [补充支线：Web / JavaScript 逆向方向](../README.md) |
> | **所属课程** | [W.3 PortSwigger Web Security Academy（全 32 个官网专题）](./README.md)（第 1 / 32 课） |
> | **原课程直达** | [Essential skills — PortSwigger Web Security Academy](https://portswigger.net/web-security/essential-skills) |
> | **时长 / 章节范围** | PortSwigger 官网专题（完整覆盖 `Obfuscating attacks using encodings`、`Using Burp Scanner during manual testing`、`Learning with Burp AT`、`Identifying unknown vulnerabilities` 与 `Burp Suite essential skills`） |
> | **前置知识** | 熟悉 HTTP/1.1 请求与响应结构（方法、URL、Headers、Body、状态码），完成 Chrome DevTools (F12) 基础抓包，具备基本 HTML / XML / JSON / SQL 阅读能力 |
> | **资料溯源与严谨度标注** | 基于 PortSwigger Web Security Academy 官网专题正文与小节大纲编写；文内编码解析差异实验与响应差分分析脚本均在本地 Python 环境实测复现，授权实战练习请通过官方 Web Security Academy 靶场平台合法进行 |

---

## 本节学习目标

学完本课，你将能够：

1. 建立**超越单一靶场模板的 Web 安全审计思维**：理解为什么直接复制粘贴固定测试语句在真实系统中往往失效，学会围绕系统架构与解析链路分析漏洞根因。
2. 深入掌握**标准编码引发多层解析差异（Handling Discrepancy）**的原理，解释 URL 双重编码、XML 实体编码、JSON Unicode 转义等机制如何导致“先校验、后解码”类防线失效，并掌握架构级规范化防御方案。
3. 熟练构建 **Burp Suite 人机协同测试工作流**：明确 Proxy、Repeater、Inspector、Comparer、Burp Scanner（定向扫描）与 Burp AT（AI 研判助手）在授权评估与接口逆向中的分工配合。
4. 掌握**无提示场景（Mystery Lab / 未知漏洞识别）**下的五步排查方法论：攻击面测绘、输入点全量枚举、上下文流向假设、最小探针响应差分与证据复核。
5. 能在本地运行 Python 实验复现“前置正则过滤与后端 XML 解析器解耦”的机理，并编写具备强类型白名单约束的后端安全代码。

---

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **Web Security Academy (WSA)** | PortSwigger Web 安全学院 | Burp Suite 官方维护的免费交互式 Web 安全课程与合法授权靶场体系 |
| **Burp Suite** | Web 代理与安全测试套件 | 集拦截代理（Proxy）、重放器（Repeater）、编解码面板（Inspector）与扫描器于一体的核心分析工具 |
| **Payload** | 测试载荷 / 探测输入 | 在授权测试中构造并发送给目标接口、用于验证解析行为或边界逻辑的输入数据 |
| **Obfuscation** | 混淆 / 编码变体 | 利用协议合法的标准编码形式改写输入表示，使表面字符串形态发生变化但最终语义保持一致 |
| **Handling Discrepancy** | 处理差异 / 解析不一致 | 请求流经 WAF、反向代理、应用框架与数据库等多层组件时，各层对同一编码的解码时机或规则不同所引发的安全缝隙 |
| **WAF (Web Application Firewall)** | Web 应用防火墙 | 部署在应用前端的流量检测与过滤层，常依赖规则与签名识别异常流量，但不能替代后端代码级安全修复 |
| **XML Entity Encoding** | XML 字符实体编码 | XML 标准支持的字符表示法（如十进制 `&#85;` 或十六进制 `&#x55;` 均表示大写字母 `U`），由标准 XML 解析器自动还原 |
| **Double URL Encoding** | 双重 URL 编码 | 对百分号 `%` 本身再次编码（如 `'` -> `%27` -> `%2527`），常用于检验多层反向代理是否存在多余的二次解码行为 |
| **Canonicalization** | 规范化 / 归一化 | 在实施安全校验之前，将输入彻底解码并还原为唯一标准形态的过程，是防范编码绕过的核心工程原则 |
| **Insertion Point** | 扫描插入点 | HTTP 报文中承载可控输入的具体位置（Query 参数、JSON 字段、XML 标签值、Cookie 或特定请求头） |
| **Attack Surface Mapping** | 攻击面测绘 | 系统化清点应用所有公开与隐藏端点、请求参数、认证边界与外部依赖的前置侦察阶段 |
| **Mystery Lab** | 盲盒靶场 / 未知漏洞实验 | PortSwigger 提供的无类型提示靶场，不提前告知漏洞类别，专门训练独立发现未知缺陷的能力 |
| **Burp AT** | Burp AI 交互式研判助手 | 搭配官方学院靶场使用的辅助学习工具，可用于探讨排查思路、解读意外响应与复核测试证据 |

---

## 一、为什么 `Essential skills` 是整个 Web 安全体系的起跑线？

初学 Web 安全时，很多人容易掉进一个误区：每学完一个漏洞分类，就背下几条固定测试字符串，遇到新页面就机械地逐条粘贴。PortSwigger 在 `Essential skills` 开篇明确指出：**每一个教学靶场只展示了某类漏洞的一种典型变体**；而在真实的生产环境或深度安全审计中，目标站点往往早已历经多轮代码审查、接入了反向代理和 WAF，并叠加了各类临时补丁。

换句话说，真正拉开初学者与资深安全研究员差距的，并不是“背了多少条现成 Payload”，而是能否看透**一份 HTTP 报文从浏览器发出，到最终进入业务代码与数据库之间，究竟穿越了多少个解析器**。

```mermaid
flowchart LR
    C["浏览器 / 前端 JS 构造请求"] --> P["反向代理 / CDN / WAF 边界检查"]
    P --> F["Web 框架路由与协议解析器（URL / JSON / XML）"]
    F --> B["业务逻辑层与权限校验"]
    B --> D["下游解释器（SQL / 模板引擎 / 系统文件）"]
```

从防御与逆向分析的共同视角来看，现代 Web 架构的复杂性主要来自**分层解耦**：
- **前端层**：JavaScript 可能在发包前对参数进行 URL 编码、JSON 序列化、Base64 封装，甚至附加防篡改签名。
- **边界防护层**：CDN、Nginx 反向代理或 WAF 往往工作在原始 HTTP 报文文本层面，追求高吞吐低延迟，难以完整模拟每一种后端框架与数据库的语法细节。
- **应用与下游解释层**：后端解析器严格按照各自标准（RFC 3986、XML 1.0、ECMA-404 等）把编码后的字节流还原为真实数据，再交给 SQL 引擎、模板引擎或文件系统执行。

> [!TIP]
> **逆向视角衔接**：如果你正在做浏览器 JS 逆向或移动 App 抓包分析，这套“分层解析思维”同样适用。很多接口看似传了一堆晦涩的 `%25`、`&#x` 或 `\u00` 字符串，本质上只是不同协议层各自按规范编码的叠加结果。看懂每一层由谁编码、由谁解码，你既能快速还原接口真实数据结构，也能敏锐发现上下游解析不一致带来的安全隐患。

---

## 二、标准编码与“解析差异”原理（Obfuscating attacks using encodings）

PortSwigger 在本专题中将**利用标准编码暴露多层处理差异**作为第一项核心技能，并配套了经典实验 `SQL injection with filter bypass via XML encoding`。理解这一机制的关键，在于分清**“编码本身是合法协议特性”**与**“防线放置位置错误”**之间的因果关系。

### 2.1 Web 常见上下文的标准编码速查

不同数据格式都有官方标准定义的转义/编码语法。当应用架构在错误的位置放置关键词黑名单时，不同协议的合法编码就可能触发前后端认知错位：

| 数据上下文 | 标准编码形式 | 字符 `'` 或 `U` 的等价表示 | 负责还原解码的组件 | 常见架构隐患点 |
| :--- | :--- | :--- | :--- | :--- |
| **URL Query / Path** | 百分号编码（Percent-encoding） | `'` → `%27`；双重编码 → `%2527` | 反向代理、Servlet/ASGI 容器、路由层 | 代理层只解码一次做检查，后端业务代码又手动调用一次 `urldecode` |
| **XML 请求体** | 十进制 / 十六进制字符实体引用 | `U` → `&#85;` 或 `&#x55;` | 后端标准 XML 解析器（SAX / DOM / ElementTree） | 前置过滤器仅对原始 XML 文本做正则匹配，未先完成 XML 解析 |
| **JSON 请求体** | Unicode 十六进制转义序列 | `U` → `\u0055`；`'` → `\u0027` | 后端 JSON 解析器（`json.loads` / Jackson / `JSON.parse`） | 浅层字符串网关不识别 `\uXXXX`，但 JSON 解析器会按 RFC 8259 自动还原 |
| **HTML 属性与内容** | HTML 命名/数字实体 | `'` → `&#39;` / `&apos;`；`<` → `&lt;` | 浏览器 HTML 解析器 | 在错误的 DOM 上下文（如 `<script>` 内或事件属性中）混用解码顺序 |

### 2.2 本地可复现实验：观察“先校验后解码”导致的策略绕过与加固

下面我们用纯本地、无害的 Python 3 代码，还原一个库存查询接口 `<stockCheck><productId>...</productId></stockCheck>` 的两种后端架构对比：
- **脆弱架构（Check-Before-Decode）**：前置过滤函数直接在原始 XML 字符串上用正则拦截 `UNION`、`SELECT` 等关键字，放行后再由 `xml.etree.ElementTree` 解析提取 `productId`。
- **安全架构（Parse-Then-Validate）**：先使用标准 XML 解析器提取规范化后的字段值，再实施**强类型白名单校验**（业务上 `productId` 必须是纯正整数），彻底消除编码差异的影响。

将以下代码保存为 `encoding_discrepancy_demo.py` 并运行：

```python
import re
import xml.etree.ElementTree as ET

# 模拟前置 WAF / 关键词过滤器（在 XML 解析之前直接匹配原始报文文本）
NAIVE_WAF_PATTERN = re.compile(r"\b(UNION|SELECT|DROP|OR)\b", re.IGNORECASE)

def naive_waf_check(raw_xml: str) -> bool:
    """返回 True 表示放行，False 表示被 WAF 拦截"""
    return NAIVE_WAF_PATTERN.search(raw_xml) is None

def vulnerable_backend(raw_xml: str) -> str:
    """反面教材：先做原始文本正则过滤，再交给标准 XML 解析器解码"""
    if not naive_waf_check(raw_xml):
        return "[WAF 拦截] 检测到可疑明文关键字"
    # XML 解析器会自动解码标准字符实体引用（如 &#x55; -> U）
    root = ET.fromstring(raw_xml)
    product_id = root.findtext("productId", default="").strip()
    return f"[WAF 放行 -> 后端解码得到] productId = {product_id!r}"

def secure_backend(raw_xml: str) -> str:
    """正确防御：先通过解析器完成规范化提取，再对最终值做严格白名单校验"""
    root = ET.fromstring(raw_xml)
    product_id = root.findtext("productId", default="").strip()
    # 强类型白名单：业务上 productId 只允许为纯正整数
    if not re.fullmatch(r"[0-9]{1,10}", product_id):
        return f"[后端校验拒绝] 非法 productId 格式: {product_id!r}"
    return f"[后端安全放行] 参数化查询使用整数 productId = {int(product_id)}"

if __name__ == "__main__":
    # 场景 1：正常业务请求
    normal_xml = "<stockCheck><productId>1042</productId><storeId>1</storeId></stockCheck>"
    # 场景 2：明文包含 SQL 关键字的测试报文
    plain_probe_xml = "<stockCheck><productId>1 UNION SELECT 1</productId><storeId>1</storeId></stockCheck>"
    # 场景 3：使用标准 XML 十六进制实体编码对关键字符做变体（&#x55; = 'U', &#x53; = 'S'）
    encoded_probe_xml = (
        "<stockCheck>"
        "<productId>1 &#x55;NION &#x53;ELECT 1</productId>"
        "<storeId>1</storeId>"
        "</stockCheck>"
    )

    for label, payload in [
        ("正常请求", normal_xml),
        ("明文探测", plain_probe_xml),
        ("XML 实体编码变体", encoded_probe_xml),
    ]:
        print(f"=== {label} ===")
        print("  脆弱架构:", vulnerable_backend(payload))
        print("  安全架构:", secure_backend(payload))
```

在终端执行 `python3 encoding_discrepancy_demo.py`，实测输出如下：

```text
=== 正常请求 ===
  脆弱架构: [WAF 放行 -> 后端解码得到] productId = '1042'
  安全架构: [后端安全放行] 参数化查询使用整数 productId = 1042
=== 明文探测 ===
  脆弱架构: [WAF 拦截] 检测到可疑明文关键字
  安全架构: [后端校验拒绝] 非法 productId 格式: '1 UNION SELECT 1'
=== XML 实体编码变体 ===
  脆弱架构: [WAF 放行 -> 后端解码得到] productId = '1 UNION SELECT 1'
  安全架构: [后端校验拒绝] 非法 productId 格式: '1 UNION SELECT 1'
```

仔细对照第三组输出，你能一眼看清问题本质：
1. 在**脆弱架构**中，前置 WAF 看到的是字面字符串 `&#x55;NION`，不包含英文单词 `UNION`，于是判定“无害放行”；随后后端 XML 解析器忠实遵循 XML 规范，把 `&#x55;` 还原成 `U`，把 `&#x53;` 还原成 `S`，如果下游还直接做 SQL 字符串拼接，防御就彻底形同虚设。
2. 在**安全架构**中，我们没有试图用更复杂的黑名单去猜“用户还会怎么编码”，而是**先让最终使用的解析器完成解码规范化**，再断言“业务上 `productId` 只能是 1–10 位数字”，同时配合数据库参数化查询。无论外部采用十进制实体、十六进制实体还是前导零填充（如 `&#x00055;`），在最终语义层都会被一网打尽。

> [!WARNING]
> **避坑指南：永远不要与编码变体打“黑名单军备竞赛”！**
> 许多研发团队遇到 WAF 被编码绕过后，第一反应是往正则里追加 `&#x` 或 `\u00` 拦截规则。这种做法存在两大致命缺陷：一是容易误杀正常业务内容（如多语言文本、富文本符号）；二是协议标准允许的等价变形极多（如十进制/十六进制混用、不固定前导零、嵌套注释），黑名单永远无法穷举。**唯一治本的工程原则是：Canonicalize Before Validate（先由最终解析器规范化，再做白名单校验），并在最终执行层使用参数化接口与上下文输出编码。**

---

## 三、高效人机协同：Burp Suite 核心技能、Scanner 与 Burp AT

在理解底层协议差异之后，工具效率决定了你在有限的授权测试窗口内能发现多少深层问题。PortSwigger 本专题专门拆解了三项工具效率支柱：**Burp Suite essential skills**、**Using Burp Scanner during manual testing** 与 **Learning with Burp AT**。

### 3.1 Burp Suite 核心模块协作闭环

在日常 Web 安全测试与接口逆向中，你最常打交道的是以下四个核心面板的联动：

```mermaid
sequenceDiagram
    participant Browser as "内置浏览器 / Chrome"
    participant Proxy as "Burp Proxy（拦截与历史记录）"
    participant Repeater as "Burp Repeater（手工重放与微调）"
    participant Scanner as "Burp Scanner（定向自动探测）"
    participant Server as "授权靶场服务器"

    Browser->>Proxy: "正常浏览业务功能，触发全部 API"
    Proxy->>Server: "转发请求并完整记录 HTTP History"
    Server-->>Proxy: "返回响应（HTML / JSON / Set-Cookie）"
    Proxy-->>Browser: "正常渲染页面"
    Proxy->>Repeater: "右键 Send to Repeater 分析高价值接口"
    Repeater->>Server: "手工修改单字段并通过 Inspector 编解码"
    Server-->>Repeater: "对比状态码、响应长度与 Comparer 差异"
    Proxy->>Scanner: "针对复杂多参数端点发起定向插入点扫描"
    Scanner->>Server: "系统化检测常见注入与配置问题"
    Server-->>Scanner: "汇总可疑证据交由人工复核"
```

四个容易被新手忽略、却能成倍提效的 Burp 基础习惯（`Burp Suite essential skills`）：
1. **善用右侧 `Inspector` 面板替代来回切 `Decoder`**：在 Repeater 中用鼠标框选任意一段 URL 编码、Base64、HTML/XML 实体或 JWT 片段，右侧 Inspector 会立即显示解码结果；你甚至可以直接在解码框里修改明文，点击 `Apply changes` 自动按原格式重新编码回请求报文，大幅降低手工改包出错率。
2. **用 `Target -> Scope` 与 `Proxy -> HTTP history` 过滤器屏蔽噪声**：真实网站夹杂大量图片、CSS、统计上报和第三方域名。先将授权目标域名加入 Scope，并在 HTTP History 顶部开启 `Show only in-scope items` 并隐藏静态资源（CSS/Image/Font），视野立刻干净十倍。
3. **养成用 `Comparer` 做逐字节/逐词对比的习惯**：不要靠肉眼扫两段 300 行的 HTML 或 JSON！把基准响应和探针响应都发送到 Comparer，点击 `Words` 对比，连隐藏字段里多出一个空格或报错提示词都会立刻高亮。
4. **开启 Repeater 的 `Update Content-Length` 与重定向跟踪开关**：修改 POST 请求体（尤其是 XML / JSON）后，Burp 默认自动重算 `Content-Length`，避免因为报文长度不匹配导致服务器卡死或返回误导性的 `400 Bad Request`。

### 3.2 在人工测试中融入 Burp Scanner（Hybrid Testing）

PortSwigger 在 `Using Burp Scanner during manual testing` 中强调了一个非常务实的工程观点：**纯人工去对网站的每一个 Header、Cookie 和隐藏表单字段逐一手工尝试上百种注入变形既低效又极易遗漏；但完全依赖全站无脑自动扫描又无法理解复杂业务逻辑。**

最佳实践是**人工主导、扫描器补盲（Hybrid Testing）**：

| 审计任务类型 | 推荐主导方式 | 原因与实战做法 |
| :--- | :--- | :--- |
| 常规注入点广度排查（Header、Cookie、深层 JSON/XML 字段） | **Burp Scanner（定向扫描）** | 覆盖面广、不疲倦，擅长自动探测盲注时间差与带外 OAST 信号 |
| 精准锁定可疑参数的深度验证 | **Scan selected insertion point** | 在 Repeater 中仅选中某一个可疑值发起定向扫描（需配合 Scan Manual Insertion Point 扩展或对应功能），减少无关流量噪点 |
| 越权访问、支付篡改、状态机跳步、多步业务链 | **人工逻辑审计** | 自动化工具不理解“普通用户不应查看他人订单”或“优惠券不能重复核销”这类业务语义 |
| 前端 JS 加密签名参数分析 | **Chrome DevTools + 手工脚本** | 需结合浏览器断点还原前端签名生成逻辑后再重放请求 |

> [!TIP]
> **逆向视角衔接：Chrome DevTools 与 Burp Proxy 怎么配合？**
> 很多学习者问“有了 Chrome F12 的 Network 面板，为什么还要学 Burp？”。两者定位互补：
> - **Chrome DevTools 强在客户端运行时**：下 XHR/DOM 断点、看 Call Stack、查明前端 JS 是如何拼接参数或校验响应的；
> - **Burp Suite 强在网络层结构化操作**：批量留存全站历史站点地图、在 Repeater 里自由修改任意底层 HTTP Header（浏览器受安全策略限制无法随意改 `Host`/`Origin`/`Referer`）、对 XML/JSON 做即时 Inspector 编解码，以及利用 Comparer 和 Scanner 进行系统化验证。

### 3.3 善用 Burp AT 进行互动复盘（Learning with Burp AT）

PortSwigger 官网新增了 `Learning with Burp AT` 指南，鼓励学习者在做 Academy 靶场时把 Burp AT（及其 Academy lab mentor 辅助模式）当作“安全导师”而不是“直接抄答案机器”：
- **何时使用**：当你收到一个意料之外的 `403` / `500` 状态码、不确定自己的响应差分假设是否成立，或者想复核当前收集到的 HTTP 证据是否足以证明漏洞存在时，可以向 Burp AT 描述你的观察与推理，获取启发式提示。
- **严谨原则**：在任何安全工程实践中，AI 助手的推断都只是**假设来源**，最终结论必须回归到**可复现的真实 HTTP 请求/响应证据**与底层协议规范本身。

---

## 四、识别未知漏洞的系统化方法论（Identifying unknown vulnerabilities）

在完成分专题靶场时，页面标题已经提前告诉你“这题考 SQL 注入”或“这题考 CORS”。但在真实安全审计或 PortSwigger 的 **Mystery Lab（盲盒靶场）** 里，你面对的只是一个普通的 Web 应用，没有任何标签提示。

如何从零开始、有条理地发现未知漏洞？下面这套**五步黑盒审计清单**是职业安全研究员的通用基本功：

```mermaid
flowchart TD
    S1["第一步：完整业务踩点与攻击面测绘（Site Map + JS 源码）"] --> S2["第二步：全量枚举可控输入点（Query / Body / Header / Cookie / Path）"]
    S2 --> S3["第三步：按输入流向与业务语义建立漏洞假设矩阵"]
    S3 --> S4["第四步：发送最小无害探针并执行响应差分分析（状态码 / 长度 / 耗时 / 内容）"]
    S4 --> S5["第五步：复现验证根因、评估真实影响并输出修复建议"]
```

### 4.1 按数据流向建立“输入特征 → 漏洞假设”映射表

当你把目标应用的所有功能点走完一遍、整理出 Burp Site Map 中的全部接口后，可以根据每个输入参数的语义和响应表现，快速排序排查优先级：

| 观测到的接口/参数特征 | 后端可能的数据流向 | 优先排查的漏洞类别 |
| :--- | :--- | :--- |
| 搜索框、分类筛选、排序字段、登录表单、Cookie 追踪 ID | 参与数据库查询或过滤条件 | SQL 注入 / NoSQL 注入 |
| 参数值被原样或部分回显到 HTML、属性、JS 字符串或报错页面 | 拼接进 HTML / DOM / 服务端模板 | 反射型/存储型/DOM XSS、服务端模板注入（SSTI） |
| 参数形如文件名、路径或模板名（如 `?file=report.pdf`） | 传入文件系统读取接口 | 路径遍历（Path Traversal）、任意文件读取 |
| 参数形如 URL、Webhook 地址、图片拉取链接或内网服务标识 | 由服务端发起 HTTP/TCP 请求 | 服务端请求伪造（SSRF） |
| 请求体为 XML 格式（如 `Content-Type: application/xml`） | 交由服务端 XML 解析器处理 | XXE 外部实体注入、基于 XML 编码的过滤器绕过 |
| 请求包含对象 ID（`userId=1024`）、角色字段、价格或步骤号 | 控制权限边界与状态流转 | 越权访问（IDOR / Access Control）、业务逻辑缺陷 |
| 携带 JWT、`Authorization`、`Origin` 或 OAuth 回调参数 | 身份认证与跨域授权机制 | JWT 校验缺陷、OAuth 逻辑漏洞、CORS 配置不当 |

### 4.2 本地实验：用 Python 模拟 Burp Comparer 响应差分思维

在排查未知接口时，核心动作不是盲目发送复杂攻击载荷，而是做**控制变量对比（Differential Analysis）**：先记录正常请求的基准响应（状态码、字节长度、响应耗时与正文），再逐一发送最小边界探针（如单引号 `'`、闭合逻辑探针），精准定位异常变化。

下面是一个完全运行在本地内存、不产生任何外部流量的差分分析演示脚本 `diff_triage_demo.py`：

```python
import difflib
import time

def mock_app_endpoint(category: str) -> tuple[int, str]:
    """模拟本地授权靶场接口，用于演示响应差分观测（无外部网络调用）"""
    if "'" in category and "--" not in category:
        return 500, "<html><body>Internal Server Error: SQL syntax error near quote</body></html>"
    if "' OR 1=1--" in category:
        return 200, "<html><body>Items: GiftCard, Watch, [UNRELEASED] PrototypePhone</body></html>"
    return 200, "<html><body>Items: GiftCard, Watch</body></html>"

def probe_and_compare(baseline_input: str, probes: list[str]) -> None:
    """对比基准请求与探针响应的状态码、长度、耗时与文本差异"""
    t0 = time.perf_counter()
    base_status, base_body = mock_app_endpoint(baseline_input)
    base_ms = (time.perf_counter() - t0) * 1000
    print(f"[基准响应] input={baseline_input!r} | HTTP {base_status} | len={len(base_body)} | {base_ms:.2f}ms")

    for probe in probes:
        t1 = time.perf_counter()
        status, body = mock_app_endpoint(probe)
        elapsed_ms = (time.perf_counter() - t1) * 1000
        delta_len = len(body) - len(base_body)
        print(f"\n[探针测试] input={probe!r} | HTTP {status} | len={len(body)} ({delta_len:+d}) | {elapsed_ms:.2f}ms")
        if status != base_status or body != base_body:
            diff = difflib.unified_diff(
                base_body.splitlines(),
                body.splitlines(),
                fromfile="baseline",
                tofile="probe",
                lineterm="",
            )
            for line in diff:
                print("   ", line)
        else:
            print("    (与基准响应完全一致)")

if __name__ == "__main__":
    probe_and_compare(
        baseline_input="Gifts",
        probes=["Gifts", "Gifts'", "Gifts' OR 1=1--"],
    )
```

运行 `python3 diff_triage_demo.py` 的真实终端输出：

```text
[基准响应] input='Gifts' | HTTP 200 | len=48 | 0.00ms

[探针测试] input='Gifts' | HTTP 200 | len=48 (+0) | 0.00ms
    (与基准响应完全一致)

[探针测试] input="Gifts'" | HTTP 500 | len=76 (+28) | 0.00ms
    --- baseline
    +++ probe
    @@ -1 +1 @@
    -<html><body>Items: GiftCard, Watch</body></html>
    +<html><body>Internal Server Error: SQL syntax error near quote</body></html>

[探针测试] input="Gifts' OR 1=1--" | HTTP 200 | len=77 (+29) | 0.00ms
    --- baseline
    +++ probe
    @@ -1 +1 @@
    -<html><body>Items: GiftCard, Watch</body></html>
    +<html><body>Items: GiftCard, Watch, [UNRELEASED] PrototypePhone</body></html>
```

从这个极简实验可以提炼出实战中极其宝贵的四个观测维度：
1. **状态码突变**：`200 -> 500` 往往暴露了未捕获的后端解析器异常（如 SQL、XML 或反序列化异常）。
2. **内容长度与文本差分（`delta_len` + unified diff）**：即便状态码都是 `200`，响应长度的变化和正文差分也能立刻暴露数据集合越界或条件分支偏移。
3. **响应耗时（TTFB）**：当状态码和正文完全一致时，如果某个探测触发了显著延迟（例如从 `20ms` 飙升到 `5020ms`），就可能存在时间型盲注或服务端超时请求（SSRF）。
4. **基线稳定性校验**：先重放一次与基准完全相同的输入（本例第一个探针 `"Gifts"`），确认接口本身没有动态随机噪声，再解读后续差异，能极大减少误报。

---

## 五、安全合规边界与纵深防御核心原则

在开启后面 31 个具体漏洞专题之前，请把以下**合规红线与工程防御原则**刻在工作台最显眼的位置：

1. **严格限定合法授权边界**：本课程所有技术方法仅可用于 **PortSwigger Web Security Academy 官方靶场、本地自建实验环境或拥有明确书面授权的安全评估项目**；严禁对任何未授权的线上网站发起探测、扫描或重放测试。
2. **规范化先于校验（Canonicalize Before Validate）**：任何安全检查必须在数据经过最终解析器（URL / XML / JSON）完全解码之后、交付业务与解释器之前执行；坚决杜绝重复解码（例如在框架已自动 URL 解码后再手工二次 `unquote`）。
3. **纵深防御（Defense in Depth）**：WAF 和网关过滤只能作为外围监控告警与缓冲层，真正的安全根基在应用代码内部——数据库使用参数化查询、HTML 输出使用上下文安全转义、文件与排序标识符使用严格白名单、权限校验始终在服务端基于会话态独立完成。

---

## 课后动手小练习

### 练习 1：解析差异代码审计——找出并修复“双重解码”隐患

阅读下面这段简化的 Python 服务端路由伪代码，指出为什么攻击者仍可能用双重 URL 编码绕过前缀检查，并写出修复后的安全实现：

```python
from urllib.parse import unquote

def handle_download(raw_query_param: str):
    # 假设 Web 框架在进入本函数前已经对 URL 参数做了一次标准 URL 解码
    # 开发者误以为还要再解一次码，且先检查 '../' 再解码
    if "../" in raw_query_param:
        return "403 Forbidden: Path traversal blocked"
    filename = unquote(raw_query_param)
    return f"Reading file: /srv/reports/{filename}"
```

<details>
<summary>点击查看参考答案与解析</summary>

**隐患根因（处理差异 / 先校验后解码）**：
1. 当客户端发送 `%252e%252e%252fetc/passwd` 时，Web 框架第一次自动解码后，`raw_query_param` 变为 `%2e%2e%2fetc/passwd`。
2. 此时执行 `if "../" in raw_query_param:` 检查，字符串中并不存在明文 `../`，安全检查被绕过。
3. 紧接着代码多余地调用了第二次 `unquote(raw_query_param)`，将 `%2e%2e%2f` 还原为 `../`，导致最终拼接出 `/srv/reports/../etc/passwd`。

**安全修复方案**：
1. 禁止多余的二次 URL 解码；
2. 采用**规范化路径 + 目录前缀白名单校验**（或直接用文件名白名单 ID 映射）：

```python
from pathlib import Path

BASE_DIR = Path("/srv/reports").resolve()

def handle_download_safe(filename: str) -> str:
    # 拒绝包含路径分隔符的输入，仅接受纯文件名（或者更佳方案：使用文件 ID 查表）
    if "/" in filename or "\\" in filename:
        return "403 Forbidden: Invalid filename"
    target = (BASE_DIR / filename).resolve()
    # 验证规范化后的绝对路径严格位于允许目录之内
    if BASE_DIR not in target.parents:
        return "403 Forbidden: Outside allowed directory"
    return f"Safely reading: {target}"
```

</details>

### 练习 2：动手还原多上下文标准编码

在本地 Python 终端（或 Burp Inspector）中，分别解析下面两段经过标准协议编码的片段，观察解析器还原后的真实内容，并解释为何基于原始字节的关键词黑名单难以应对它们：

1. XML 片段：`<query>&#x73;&#x65;&#x6c;&#x65;&#x63;&#x74;</query>`
2. JSON 片段：`{"filter": "\u0061\u0064\u006d\u0069\u006e"}`

<details>
<summary>点击查看参考答案与解析</summary>

使用 Python 标准库验证：

```python
import json
import xml.etree.ElementTree as ET

xml_val = ET.fromstring("<query>&#x73;&#x65;&#x6c;&#x65;&#x63;&#x74;</query>").text
json_val = json.loads('{"filter": "\\u0061\\u0064\\u006d\\u0069\\u006e"}')["filter"]

print("XML 解码结果:", xml_val)   # 输出: select
print("JSON 解码结果:", json_val) # 输出: admin
```

**原理解析**：
- XML 中的 `&#x73;` 等价于 ASCII `0x73`（字母 `s`），JSON 中的 `\u0061` 等价于 Unicode `U+0061`（字母 `a`）。它们都是完全合法的标准协议写法，解析器在反序列化时会自动透明还原。
- 因此，任何只停留在原始 HTTP 字符串层面扫描 `"select"` 或 `"admin"` 的过滤器都会出现漏检；正确的校验必须放在 `xml_val` / `json_val` 提取完成之后，并结合强类型约束与参数化查询。

</details>

### 练习 3：未知靶场（Mystery Lab）攻击面测绘演练

假设你正在对一个合法授权的演示商城做无提示安全审计，通过 Burp Proxy 浏览全站后，在 HTTP History 中发现了以下 3 个核心端点：
1. `POST /api/stock`（`Content-Type: application/xml`，请求体含 `<productId>` 与 `<storeId>`）
2. `GET /api/invoice?file=2026-01.pdf`（直接下载 PDF 账单）
3. `GET /api/orders/10582`（携带登录 Cookie 返回订单 JSON，包含收货地址与手机号）

请按照本课“四、识别未知漏洞的系统化方法论”，分别列出每个端点你最先建立的 1–2 个安全审计假设，以及对应的防御侧代码自查重点。

<details>
<summary>点击查看参考答案与解析</summary>

1. **`POST /api/stock`（XML 接口）**
   - **优先审计假设**：① **XML 外部实体注入（XXE）**（测试服务端 XML 解析器是否未禁用 DTD / 外部实体）；② **基于 XML 实体编码的注入风险**（检查解码后的 `productId`/`storeId` 是否直接拼接进后端 SQL 或内网查询 URL）。
   - **防御自查重点**：显式禁用 XML 解析器的 DTD 与外部实体解析（如 Python 使用 `defusedxml`）；提取字段后强校验为正整数，后端查询全部参数化。

2. **`GET /api/invoice?file=2026-01.pdf`（文件下载接口）**
   - **优先审计假设**：① **路径遍历（Path Traversal）**（检查服务端是否直接拼接 `file` 参数读取磁盘文件）；② **越权访问**（检查是否允许下载其他用户的账单编号）。
   - **防御自查重点**：不要直接把文件名映射为磁盘路径，改用不可预测的账单 UUID 查数据库获取受控文件路径，并校验当前登录用户是否为该账单所有者。

3. **`GET /api/orders/10582`（REST 资源读取接口）**
   - **优先审计假设**：**对象级越权访问（IDOR / Broken Object Level Authorization）**（将 `10582` 改为同一测试环境下另一测试账号的订单号，观察响应是否未经归属校验就返回他人敏感信息）。
   - **防御自查重点**：在后端查询订单时，必须将当前服务端会话中的 `session.user_id` 作为硬性过滤条件（`WHERE order_id = ? AND owner_id = ?`），绝不能只靠订单 ID 单独查询。

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：本课起点（[查看通关向导](../../LEARNING-PATH.md)） ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[RESTful API 契约审计与服务端接口安全设计（API testing）](./11-api-testing.md)

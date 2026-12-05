# 服务端模板注入深度解析与防御实战（Server-side template injection）

> 📍 **当前位置**：[首页](../../README.md) › [🧭 通关向导](../../LEARNING-PATH.md) › [补充支线](../README.md) › [W.5 PortSwigger Web 安全实验室（32 专题）](./README.md) › 第 23 / 32 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [补充支线：Web / JavaScript 逆向方向](../README.md) |
> | **所属课程** | [W.3 PortSwigger Web Security Academy（全 32 个官网专题）](./README.md)（第 21 / 32 课） |
> | **原课程直达** | [Server-side template injection — PortSwigger Web Security Academy](https://portswigger.net/web-security/server-side-template-injection) |
> | **时长 / 章节范围** | PortSwigger 官网专题（涵盖 SSTI 核心定义、风险影响、拼接成因、Detect / Identify / 架构评估方法论、Plaintext 与 Code 双上下文差异、纵深防御策略与 Burp Suite 审计流程） |
> | **前置知识** | 完成 [20 XML external entity (XXE) injection](./20-xxe.md)，熟悉 HTTP 请求/响应报文基础，了解至少一种后端模板引擎（如 Jinja2、Twig、FreeMarker、ERB、Handlebars）的动态页面渲染流程 |
> | **资料溯源与严谨度标注** | 基于 PortSwigger Web Security Academy 官网 Server-side template injection 专题正文、小节大纲与 2015 年经典研究背景编写；文内所有模板拼接对比实验均在本地 Python 无害教学环境中实测复现，严格采用原理剖析与蓝队防御视角，严禁对未授权目标执行任何测试 |

---

## 本节学习目标

学完本课，你将能够：

1. 从**模板指令（Template Directive）与业务数据（Data）边界失守**的底层编译原理，讲清服务端模板注入（SSTI）的成因及其与客户端模板注入（CSTI）、XSS 的本质差异。
2. 掌握 PortSwigger 提出的系统化审计方法论（**Detect → Identify → Read / Explore → Mitigate**），准确区分**纯文本上下文（Plaintext Context）**与**代码上下文（Code Context）**。
3. 通过本地零依赖 Python 教学实验，直观对比“将用户输入直接拼接进模板源码”与“将用户输入作为上下文变量绑定传入”的执行差异，理解为何单纯的 HTML 转义无法防御 SSTI。
4. 在 Chrome DevTools 与 Burp Suite 抓包分析中，快速识别高风险服务端渲染场景（邮件/PDF 预览、错误提示页、自定义主题编辑器）以及各语言后端代码中的高危 Sink API。
5. 掌握工程级 SSTI 纵深防御体系：严禁拼接用户输入进模板源码、优先采用无逻辑模板引擎（Logic-less Template Engine），并对必须允许自定义模板的场景实施最小权限容器隔离。

---

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **Server-Side Template Injection (SSTI)** | 服务端模板注入 | 用户可控输入被直接拼接进服务端模板源码中，使后端模板引擎将其中的模板语法当作可执行指令求值的安全漏洞 |
| **Template Engine** | 模板引擎 | 将固定页面骨架（模板文件）与动态业务数据结合，在服务端或客户端生成最终 HTML/文本文档的渲染组件 |
| **Template Directive / Expression** | 模板指令 / 表达式 | 模板引擎识别的特殊定界符及内部求值语法（如 `{{...}}`、`${...}`、`<%=...%>`），用于变量插值、循环与条件分支 |
| **Context Variable (Data Binding)** | 上下文变量（数据绑定） | 通过独立数据字典或模型对象传入模板引擎的纯业务数据；只要模板源码静态固定，变量值不会被再次当作模板源码解析 |
| **Plaintext Context** | 纯文本上下文 | 用户输入被直接嵌入模板的普通文本/HTML 区域，需要借助模板定界符才能切入表达式求值模式 |
| **Code Context** | 代码上下文 | 用户输入已经被拼接进既有模板表达式或语句参数内部，输入内容直接影响表达式语法结构而非作为普通文本渲染 |
| **Client-Side Template Injection (CSTI)** | 客户端模板注入 | 模板表达式在用户浏览器端（如前端 SPA 框架）被解析求值，通常引发跨站脚本（XSS），危害局限于客户端会话 |
| **Logic-less Template Engine** | 无逻辑模板引擎 | 刻意移除任意函数调用、复杂运算与宿主语言交互能力的模板引擎（如 Mustache），仅支持基础占位符替换与受限区块渲染 |
| **Template Sandbox** | 模板沙箱 | 模板引擎内置的受限执行环境，尝试通过限制属性访问与可调用对象来隔离危险操作，但复杂沙箱历史上存在被绕过风险 |
| **Object Graph / Introspection** | 对象图 / 反射内省 | 编程语言运行时允许对象遍历其类继承链、全局属性或内部引用关系的能力，是全功能模板引擎风险放大的核心根源 |
| **Defense in Depth** | 纵深防御 | 不依赖单一安全机制（如单靠模板沙箱），而是通过参数化渲染、引擎降权、沙箱与容器级隔离层层加固的工程理念 |

---

## 一、什么是服务端模板注入（SSTI）？与客户端渲染的本质区别

PortSwigger Research 最早在 2015 年的研究论文与演讲 *Server-Side Template Injection: RCE for the Modern Web App* 中系统化定义了这一漏洞类型。要理解 SSTI，首先必须明白模板引擎的设计初衷：

**模板引擎（Template Engine）旨在将“固定不变的页面模板”与“随时变化的业务数据”分离。** 正常情况下，开发者把模板文件保存在服务端磁盘中（只读、可信），用户请求到达时，后端仅把用户名、订单号、商品价格等易变数据放进上下文变量（Context）中，由模板引擎填充到占位符里生成最终 HTML。

### 1.1 代码与数据边界的坍塌

当开发者图省事，**把用户可控的字符串直接拼接（Concatenate）进了模板源码本身，再交给模板引擎去解析编译**时，SSTI 就产生了：

```mermaid
flowchart TD
    U["用户可控输入（例如 URL 参数或表单字段）"] --> A["脆弱路径：直接拼接进模板源码字符串"]
    U --> B["安全路径：作为独立上下文数据参数传入"]
    A --> A1["模板引擎词法分析器扫描整段拼接后的文本"]
    A1 --> A2["输入中的模板定界符被识别为可执行指令"]
    A2 --> A3["服务端解析并求值模板表达式（触发 SSTI）"]
    B --> B1["模板引擎仅编译服务端预定义的静态模板"]
    B1 --> B2["用户输入仅作为纯字符串值填入占位符"]
    B2 --> B3["定界符按普通字符输出，绝不被求值（免疫 SSTI）"]
```

用一张对齐的 ASCII 渲染通道对比图，可以直观看出同样一段文本进入不同通道后的命运：

```text
假设用户输入:  name = "{{ 7 * 7 }}"

[通道 A：脆弱的源码拼接]
  1. 拼接模板源码:  "Hello, " + name              --> "Hello, {{ 7 * 7 }}"
  2. 词法切分结果:  [纯文本 "Hello, "] [表达式节点 7 * 7]
  3. 服务端求值后:  "Hello, 49"                   <-- 后端执行了用户输入的指令！

[通道 B：安全的上下文绑定]
  1. 静态模板源码:  "Hello, {{ user_name }}"
  2. 词法切分结果:  [纯文本 "Hello, "] [变量查找节点 user_name]
  3. 绑定纯数据值:  user_name = "{{ 7 * 7 }}"
  4. 服务端求值后:  "Hello, {{ 7 * 7 }}"          <-- 仅做字面值替换，绝不二次解析！
```

### 1.2 为何 SSTI 往往比 XSS 危害严重得多？

初学者在审查页面时，很容易把 SSTI 误判为普通的反射型 XSS（Cross-Site Scripting）或客户端模板注入（CSTI）。二者在执行位置和影响范围上存在天壤之别：

| 对比维度 | 客户端 XSS / CSTI | 服务端模板注入（SSTI） |
| :--- | :--- | :--- |
| **执行位置** | 访问者的浏览器沙箱内 | 应用程序的**后端服务器**运行环境内 |
| **可触达资产** | 当前用户的 DOM、非 `HttpOnly` Cookie、浏览器会话 | 服务端模板上下文中的配置密钥、敏感对象、服务器文件系统，极端情况下危及底层操作系统 |
| **最严重影响** | 窃取单用户会话或篡改客户端界面 | 敏感信息泄露、任意文件读取、内网横向探测，乃至**远程代码执行（RCE）**接管后端服务 |
| **HTML 转义是否有效** | 正确上下文编码可有效防御 | **完全无效**（模板引擎在输出 HTML 之前就已经完成求值，且 `{{` 等符号并非 HTML 特殊字符） |

> [!TIP]
> **抓包与 JS 逆向视角衔接**：在 Chrome DevTools 的 `Network` 面板审查某次请求时，如果你向一个搜索或提示接口提交了无害的占位文本（例如在本地授权靶场中提交 `{{ 2 + 3 }}`），**直接查看 `Network -> Response` 原始 HTTP 响应体**，而不是只看 `Elements` 渲染后的 DOM！
> - 如果原始 HTTP 响应体里原样写着 `{{ 2 + 3 }}`，只是页面经过前端 Vue/Angular 脚本渲染后在 DOM 里变成了 `5`，这属于前端解析行为（客户端渲染/潜在 CSTI）；
> - 如果后端返回的原始 HTTP 响应体里**已经直接变成了 `5`**，则说明求值发生在**服务端**，后端模板解析流程存在 SSTI 风险。

---

## 二、SSTI 漏洞的两类高发业务成因

在真实的企业级代码审计中，SSTI 通常并非开发者故意写出“危险函数”，而是源自以下两类典型工程误用：

### 2.1 误用动态模板字符串拼接（无意引入）

许多后端框架为了方便开发者做快速原型开发，提供了“直接从字符串渲染模板”的便捷 API（例如 Python Flask 的 `render_template_string()`、PHP Twig 的 `createTemplate()`）。当开发者需要构造一段带有动态内容的页面提示（如自定义 404 错误页、搜索无结果提示、个性化欢迎语）时，如果直接用字符串格式化把用户输入嵌进模板源码，就会无意间打开 SSTI 大门。

例如，一个看似普通的“个性化问候”接口：
- 开发者原本只想把 URL 参数 `?msg=Welcome` 展示在标题栏；
- 但因为使用了字符串拼接再调用模板渲染函数，任何发往 `msg` 参数的模板语法都会被后端引擎完整解析。

### 2.2 开放“用户自定义模板”业务功能（设计失控）

另一类高发场景出现在业务本身就需要支持模板编辑的系统中，例如：
- **CMS 与建站系统**：允许运营或租户编辑自定义主题与页面片段；
- **SaaS 营销与通知平台**：允许企业管理员自定义邮件通知、短信文案、电子发票或 PDF 导出模板；
- **内部 Wiki 与文档系统**：支持在文档中动态引用字段变量。

很多开发团队误以为“只允许管理员或付费租户编辑模板就足够安全”，或者直接把通用全功能模板引擎（如 FreeMarker、Twig、Jinja2）暴露给前端编辑器。一旦租户账号泄露或存在越权，或者攻击者利用引擎自带的高级特性逃逸受限上下文，就会直接导致整个多租户后端集群失守。

---

## 三、PortSwigger 系统化审计方法论：检测、识别与风险评估

PortSwigger 官网将 SSTI 的安全评估抽象为一个结构化闭环：**Detect（检测）→ Identify（识别引擎）→ Read & Explore（查阅文档与上下文审计）→ Mitigate（加固修复）**。掌握这一思维框架，既能帮助你高效完成授权靶场练习，也能在蓝队代码审计中快速定位根因。

### 3.1 检测阶段（Detect）：区分 Plaintext 与 Code 双上下文

在授权评估中，判断一个输入点是否会落入后端模板解析流程，必须区分输入所处的两种上下文：

1. **纯文本上下文（Plaintext Context）**：
   - 用户输入直接嵌入在模板的普通文本区域（例如 `<div>Hello, <用户输入></div>`）。
   - 此时普通文字会原样输出，只有当输入包含对应引擎的**模板定界符**（如 `${...}`、`{{...}}`、`<%=...%>`、`#{...}`）时，引擎才会进入解析状态。
   - **安全验证思路**：在授权靶场中，审计人员常提交一组覆盖主流语法定界符的无害试探序列（如观察孤立定界符是否引发服务端模板语法报错 `500`，或观察简单算术占位表达式是否被服务端求值），并与未加定界符的基准响应做比对。

2. **代码上下文（Code Context）**：
   - 用户输入已经被直接嵌入在一条既有模板语句的**表达式内部**。例如后端代码拼接了 `template = "Hello {{ user." + param + " }}"` 或 `greeting = getQueryParameter('greeting')` 并传入了模板表达式参数位。
   - 此时如果仅提交纯文本上下文的 `{{7*7}}`，由于外层已经处于 `{{ ... }}` 内部，嵌套定界符往往直接报错或被忽略，很容易造成漏报！
   - **安全验证思路**：在代码上下文中，审计重点是观察输入是否直接参与了表达式标识符或语法闭合——例如向原本期望属性名的参数提交合法标识符 vs 非法语法符号（如不成对的括号或闭合符），观察服务端是否返回明确的模板语法解析异常，或者回显出不同上下文属性的内容。

### 3.2 引擎指纹识别（Identify）：主流模板引擎语法与安全特征

确认后端存在服务端模板求值行为后，下一步是识别具体使用的模板引擎，以便查阅该引擎的官方文档、排查已知安全配置缺陷并制定精确修复方案。下表汇总了主流 Web 后端生态中常见的模板引擎及其语法特征：

| 语言生态 | 代表模板引擎 | 常见输出定界符 | 逻辑能力与安全攻击面特征 |
| :--- | :--- | :--- | :--- |
| **Python** | Jinja2 / Mako / Tornado | `{{ ... }}` / `${ ... }` | 全功能表达式引擎；Jinja2 默认受限但需严防模板拼接与上下文对象暴露，Mako 支持原生 Python 代码块 |
| **PHP** | Twig / Smarty | `{{ ... }}` / `{ ... }` | 功能丰富的模板引擎；Twig 提供独立 Sandbox 扩展但须严格配置策略白名单 |
| **Java** | FreeMarker / Velocity / Thymeleaf | `${ ... }` / `#{ ... }` | 企业级 Java 常用；FreeMarker 与 Velocity 若允许用户控制模板且未配置类解析器白名单，风险极高 |
| **Ruby** | ERB / Slim | `<%= ... %>` | ERB 直接内嵌原生 Ruby 语法，**绝对不可**用于渲染任何不可信模板源码 |
| **Node.js** | EJS / Pug / Handlebars | `<%= ... %>` / `{{ ... }}` | EJS 与 Pug 允许内嵌 JS 逻辑；Handlebars 偏向受限逻辑，但在暴露不安全 Helper 或原型链污染时仍有风险 |
| **多语言** | **Mustache** | `{{ ... }}` | **无逻辑模板引擎（Logic-less）**，不支持表达式求值与方法调用，是用户自定义模板场景的首选安全替代品 |

PortSwigger 在研究论文中提出了一套经典的**决策树（Decision Tree）识别思想**：不同引擎对同一类无害表达式的解析差异非常明显。例如，观察服务端对 `${...}`、`{{...}}`、`<%=...%>` 等不同定界符的求值反应，以及对“整数乘法”与“字符串重复乘法”（例如某些引擎中字符串乘以数字会重复字符串，另一些则会进行数值运算或抛出类型异常）的响应行为，配合报错信息中的栈追踪特征，即可在不触发破坏性操作的前提下准确判定模板引擎类别。

### 3.3 蓝队架构评估：为何“只传数据对象”有时仍需警惕上下文暴露？

即便在允许租户自定义模板的受限场景中，审计人员也必须遵循官网提到的 **Read（精读引擎安全文档）** 与 **Explore（盘点模板上下文暴露对象）** 两项原则：

- **查阅引擎安全特性（Read）**：检查框架是否开启了自动转义（Auto-escaping）、是否存在内置调试指令、沙箱策略默认放行了哪些全局函数与过滤器。
- **最小化模板上下文（Explore）**：切勿把整个 HTTP `request` 对象、数据库连接池、`app.config` 全局配置对象或高权限服务实例一股脑塞进模板渲染上下文（Context）中！应当只向模板传递**专门构造的纯数据传输对象（DTO / Plain Dict）**，剥离所有无关的方法与内部对象引用，防止利用语言反射（Introspection）遍历对象图访问到不该暴露的敏感属性。

> [!WARNING]
> **常见坑点与安全合规警示**：
> 1. **误把 XSS 防御当 SSTI 防御**：很多开发团队在发现输入会回显到页面时，顺手调用 `html.escape()` 或前端 DOMPurify 过滤 `<script>` 标签。但 HTML 实体转义只编码 `<`、`>`、`&`、`"`、`'`，对 `{{`、`}}`、`${`、`}` 等模板定界符**丝毫不起作用**——下节本地实验将直接验证这一点！
> 2. **严守测试边界**：所有模板探测与研究均必须在本地搭建的教学环境或 PortSwigger Web Security Academy 等**明确授权的靶场**中进行。切勿对任何未授权的线上站点发送模板语法探针，避免引发异常报错、拒绝服务（如无限循环/内存耗尽）或触犯安全合规红线。

---

## 四、本地无害教学实验：直观对比“模板拼接”与“数据绑定”

为了在不依赖任何第三方高危框架、且完全杜绝安全风险的前提下，让你亲眼看到 SSTI 的词法解析全过程，我们在本地使用纯 Python 标准库编写一个**极简无害的教学模板引擎** `ssti_principle_lab.py`。该引擎仅允许查找上下文变量与计算两数简单算术（不含任何 `eval` 或系统调用），用于精确还原两项核心结论：

1. **源码拼接 vs 数据绑定**在渲染结果上的天壤之别；
2. 为何加上 `html.escape()` 后，XSS 被成功拦截，但 **SSTI 依然会被触发**。

```python
import html
import re
from typing import Optional


class MiniTemplateEngine:
    """
    极简教学模板引擎（纯标准库，仅用于安全原理演示）：
    仅支持查找上下文字典变量与极简整数算术，
    绝不包含任何任意代码执行或系统调用能力，确保本地教学实验 100% 安全无害。
    """

    # 匹配 {{ 表达式 }} 模板定界符
    TOKEN_PATTERN = re.compile(r"\{\{\s*(.+?)\s*\}\}")

    def _eval_safe_expr(self, expr: str, context: dict) -> str:
        # 1. 优先将表达式作为变量名，在模板上下文中查找
        if expr in context:
            return str(context[expr])

        # 2. 仅允许极简教学演示用的 "整数 运算符 整数" 算术求值
        math_match = re.fullmatch(r"(\d+)\s*([+\-*])\s*(\d+)", expr)
        if math_match:
            left = int(math_match.group(1))
            op = math_match.group(2)
            right = int(math_match.group(3))
            if op == "+":
                return str(left + right)
            if op == "-":
                return str(left - right)
            if op == "*":
                return str(left * right)

        # 3. 其余内容均视为语法或未定义变量错误
        raise ValueError(f"TemplateSyntaxError: 无法解析表达式 '{expr}'")

    def render(self, template_source: str, context: Optional[dict] = None) -> str:
        ctx = context or {}

        def replace_match(match: re.Match) -> str:
            expr = match.group(1)
            return self._eval_safe_expr(expr, ctx)

        # 扫描模板源码中的全部 {{ ... }} 指令并替换为求值结果
        return self.TOKEN_PATTERN.sub(replace_match, template_source)


engine = MiniTemplateEngine()


def render_greeting_vuln(user_input: str) -> str:
    """【脆弱写法】将用户输入直接拼接进模板源码字符串后再渲染"""
    # 误区演示：即便提前做了 HTML 转义，也无法阻止 {{ ... }} 模板定界符被解析！
    escaped_html = html.escape(user_input)
    template_src = f"<h1>欢迎回来，{escaped_html}！</h1>"
    # 模拟后端上下文中同时挂载了部分应用配置变量
    return engine.render(
        template_src,
        context={"app_env": "production", "internal_flag": "SECRET_CONFIG_SAMPLE"},
    )


def render_greeting_safe(user_input: str) -> str:
    """【安全写法】模板源码静态固定，用户输入仅作为上下文数据变量绑定传入"""
    static_template = "<h1>欢迎回来，{{ username }}！</h1>"
    # 数据绑定防 SSTI + 输出 HTML 转义防 XSS，双管齐下
    return engine.render(static_template, context={"username": html.escape(user_input)})


if __name__ == "__main__":
    test_inputs = [
        "Alice",
        "{{ 7 * 7 }}",
        "{{ internal_flag }}",
        "<b>Bob</b> & {{ 6 * 7 }}",
    ]

    print("=== 对比实验：模板源码拼接 (SSTI) vs 上下文数据绑定 (Safe) ===\n")
    for sample in test_inputs:
        print(f"[用户输入] {sample}")
        print(f"  -> 脆弱渲染结果: {render_greeting_vuln(sample)}")
        print(f"  -> 安全渲染结果: {render_greeting_safe(sample)}\n")
```

### 运行命令与实测输出

将上述代码保存至本地临时目录运行 `python3 ssti_principle_lab.py`，可以看到如下实测结果：

```text
=== 对比实验：模板源码拼接 (SSTI) vs 上下文数据绑定 (Safe) ===

[用户输入] Alice
  -> 脆弱渲染结果: <h1>欢迎回来，Alice！</h1>
  -> 安全渲染结果: <h1>欢迎回来，Alice！</h1>

[用户输入] {{ 7 * 7 }}
  -> 脆弱渲染结果: <h1>欢迎回来，49！</h1>
  -> 安全渲染结果: <h1>欢迎回来，{{ 7 * 7 }}！</h1>

[用户输入] {{ internal_flag }}
  -> 脆弱渲染结果: <h1>欢迎回来，SECRET_CONFIG_SAMPLE！</h1>
  -> 安全渲染结果: <h1>欢迎回来，{{ internal_flag }}！</h1>

[用户输入] <b>Bob</b> & {{ 6 * 7 }}
  -> 脆弱渲染结果: <h1>欢迎回来，&lt;b&gt;Bob&lt;/b&gt; &amp; 42！</h1>
  -> 安全渲染结果: <h1>欢迎回来，&lt;b&gt;Bob&lt;/b&gt; &amp; {{ 6 * 7 }}！</h1>
```

**实验结果深度拆解**：
- **第 2 组输入 `{{ 7 * 7 }}`**：脆弱版本输出 `49`，说明模板引擎把用户输入当成了指令求值；安全版本原样输出 `{{ 7 * 7 }}`，因为它在词法解析阶段只识别了静态占位符 `{{ username }}`，绝不会对变量值做二次模板解析。
- **第 3 组输入 `{{ internal_flag }}`**：脆弱版本直接泄露了后端上下文中本不该向用户展示的 `internal_flag` 配置值，直观演示了 SSTI 的服务端信息泄露路径。
- **第 4 组输入 `<b>Bob</b> & {{ 6 * 7 }}`**：最值得反复回味——脆弱版本尽管成功把 `<b>` 转义成了 `&lt;b&gt;`（防住了 XSS），但后面的 `{{ 6 * 7 }}` 依然被服务端算成了 `42`！**这彻底证明了“防 XSS 不等于防 SSTI”**。

---

## 五、SSTI 的工程级防御体系与 Burp Suite 排查流程

依据 PortSwigger 官网 `How to prevent server-side template injection vulnerabilities` 指南，企业在开发和审计阶段应构建四层递进的防线：

### 5.1 第一道防线（治本之道）：彻底分离静态模板与动态数据

**绝大多数业务场景根本不需要让用户编辑模板源码。** 无论使用何种后端语言，只要确保模板始终来自受控的静态文件或硬编码常量，而用户数据仅通过上下文参数传入，就能从根源上 100% 消除 SSTI。

下表展示三种主流后端栈的错误写法与安全重构对比：

```python
# --- Python (Flask / Jinja2) ---
# [错误] 把用户输入拼进模板字符串后交给 render_template_string
# return render_template_string(f"<h1>Hello, {username}</h1>")

# [正确] 使用静态模板文件，通过命名参数绑定数据（Jinja2 对 .html 默认开启自动 HTML 转义）
# return render_template("greeting.html", username=username)
```

```javascript
// --- Node.js (EJS) ---
// [错误] 将用户输入拼入模板源码
// const html = ejs.render(`<h1>Hello, ${req.query.name}</h1>`);

// [正确] 模板固定，数据通过第二个参数对象传入，并使用 <%= 自动转义输出
// const html = ejs.render("<h1>Hello, <%= name %></h1>", { name: req.query.name });
```

```java
// --- Java (Spring Boot / Thymeleaf) ---
// [错误] 将用户输入动态拼入视图名或预处理表达式（例如 __${...}__）
// return "user/" + userInput;

// [正确] 返回固定逻辑视图名，仅通过 Model 绑定纯数据属性
// model.addAttribute("username", userInput);
// return "user/profile";
```

### 5.2 第二道防线：用户必须自定义模板时，首选无逻辑模板引擎

当业务确实需要允许用户自定义邮件文案或页面布局时，PortSwigger 首推选用**无逻辑模板引擎（Logic-less Template Engine）**，例如 **Mustache**。
- Mustache 从语法层面彻底剥离了任意函数调用、对象方法执行、算术逻辑和内省能力，仅支持简单变量替换、布尔块显隐和数组遍历。
- 在渲染前只传入扁平化的纯键值 JSON/Map 数据（不包含任何业务服务对象或敏感配置），将攻击面压缩到最小。

### 5.3 第三道防线：受限沙箱 + 容器级进程隔离（纵深防御）

如果由于复杂业务历史原因，不得不允许不可信角色编辑带有逻辑能力的模板，PortSwigger 明确指出：**永远不要把模板引擎内置的 Sandbox 当作唯一安全边界**（因为复杂脚本沙箱随语言版本升级经常暴露绕过缺陷）。必须同时叠加操作系统与基础设施级隔离：
1. 将模板渲染拆分为独立的无状态微服务，运行在**只读根文件系统、禁用外网出站访问（No Egress）、无任何生产数据库/云凭证环境变量**的受限容器（如 rootless Docker / gVisor）中；
2. 对单次渲染施加严格的 CPU 超时与内存上限，防止通过嵌套循环触发服务端拒绝服务（DoS）。

### 5.4 代码审计高危 Sink 与 Burp Suite 排查流程

> [!TIP]
> **蓝队静态代码审计速查清单（高危 Sink API）**：在代码评审或 SAST 规则配置中，凡是看到以下“从动态字符串编译模板”的 API，都必须立刻逆向追溯第一个参数是否受外部输入污染：
> - **Python**：`flask.render_template_string(...)`、`jinja2.Template(user_str).render(...)`、`mako.template.Template(user_str)`
> - **PHP**：`$twig->createTemplate($userStr)`、`Smarty::fetch("string:" . $userStr)`
> - **Java**：`new freemarker.template.Template("name", new StringReader(userStr), cfg)`、`Velocity.evaluate(..., userStr)`
> - **Ruby**：`ERB.new(user_str).result(...)`
> - **Node.js**：`ejs.render(userStr, ...)`、`pug.render(userStr, ...)`、`handlebars.compile(userStr)`

在授权 Web 安全评估中，使用 **Burp Suite** 排查 SSTI 的标准工作流如下：
1. **资产与入口测绘（Proxy / HTTP History）**：浏览目标应用全部功能，重点标记含文本回显、自定义文案、邮件/报表预览与错误提示的 HTTP 请求；
2. **手工差分对比（Repeater）**：将可疑请求发送至 Repeater，先发送正常基准请求，再发送无害定界符试探输入，对比原始响应体、响应长度与状态码变化，区分前端渲染与后端求值；
3. **自动化辅助筛查（Burp Scanner）**：在授权范围内对关键功能点执行主动扫描（Active Scan），借助内置规则快速发现潜在的 Plaintext 与 Code 上下文模板注入，并结合后端源码确认根因、完成参数化重构与回归复测。

---

## 课后动手小练习

### 练习 1：代码审计与安全重构——为何加了 `html.escape` 依然中招？

某开发团队在 Flask 应用中编写了如下“自定义错误提示页”路由，并自信地表示：“我已经用 `html.escape()` 对用户输入做了严格转义，所以不存在任何注入风险。”

```python
import html
from flask import Flask, request, render_template_string

app = Flask(__name__)

@app.route("/notice")
def notice():
    msg = html.escape(request.args.get("msg", "操作完成"))
    template = f"""
    <html>
      <body>
        <h2>系统通知</h2>
        <p>{msg}</p>
      </body>
    </html>
    """
    return render_template_string(template)
```

请指出这段代码存在的核心漏洞根因，并给出安全重构方案。

<details>
<summary>点击查看参考答案与解析</summary>

**漏洞根因分析**：
1. **混淆了模板源码与业务数据边界**：代码将外部可控参数 `msg` 直接用 Python f-string 拼接进 `template` 源码字符串，随后传入 `render_template_string(template)`，使 Jinja2 引擎将用户输入中的 `{{ ... }}` 或 `{% ... %}` 当作模板指令在服务端求值，构成典型的 **Plaintext Context SSTI**。
2. **`html.escape()` 无法防御 SSTI**：`html.escape()` 仅将 `<`、`>`、`&`、`"`、`'` 转换为 HTML 实体字符，对 `{`、`}`、`%` 等 Jinja2 定界符原样放行，因此服务端模板解析阶段依然会被触发。

**安全重构方案**：
将静态模板与数据彻底分离（推荐使用独立的静态 `.html` 模板文件配合 `render_template`，并利用 Jinja2 默认开启的 HTML 自动转义同时防御 XSS 与 SSTI）：

```python
from flask import Flask, request, render_template

app = Flask(__name__)

@app.route("/notice")
def notice():
    # 仅将用户输入作为纯上下文变量传入静态模板文件 templates/notice.html
    # templates/notice.html 内部写固定占位符：<p>{{ msg }}</p>
    msg = request.args.get("msg", "操作完成")
    return render_template("notice.html", msg=msg)
```

若因特殊场景必须使用内存模板字符串，模板字符串本身也必须是**不含任何用户拼接的静态常量**，且开启自动转义：

```python
from flask import Flask, request, render_template_string

app = Flask(__name__)

NOTICE_TEMPLATE = """
<html>
  <body>
    <h2>系统通知</h2>
    <p>{{ msg }}</p>
  </body>
</html>
"""

@app.route("/notice")
def notice():
    msg = request.args.get("msg", "操作完成")
    # 模板源码固定不变，msg 严格通过命名参数作为纯数据传入
    return render_template_string(NOTICE_TEMPLATE, msg=msg)
```

</details>

### 练习 2：架构设计题——安全实现“客户自定义发货通知邮件模板”

某电商 SaaS 平台需要为入驻商家提供一个“自定义发货通知邮件模板”功能，商家可以在后台编辑邮件正文，但业务上仅需支持插入以下 3 个变量占位符：
- 客户姓名 `{{customer_name}}`
- 订单编号 `{{order_id}}`
- 物流单号 `{{tracking_no}}`

请从模板引擎选型、上下文隔离与输入输出约束三个角度，设计一个从架构上免疫 SSTI 的落地方案。

<details>
<summary>点击查看参考答案与解析</summary>

这是一个典型的“业务确需支持用户自定义模板”的架构场景，安全落地应遵循**最小能力原则与纵深防御**：

1. **引擎降权（选用无逻辑模板引擎或极简正则白名单替换）**：
   - 严禁把 Jinja2、FreeMarker、ERB、Twig 等全功能脚本模板引擎直接开放给商家编辑；
   - 方案 A：使用 **Mustache** 这类无逻辑模板引擎（Logic-less），从语法层禁止函数调用与表达式求值；
   - 方案 B（更极简稳健）：既然业务仅需 3 个固定字段，甚至不需要引入通用模板引擎——直接用严格的白名单映射字典执行单遍正则替换（只替换精确匹配的 `{{customer_name}}`、`{{order_id}}`、`{{tracking_no}}`，其余文本一律原样保留，且绝不对替换后的结果做二次扫描）。
2. **上下文最小化（纯 DTO 传参）**：
   - 渲染函数只接收包含上述 3 个纯字符串字段的扁平字典 `{"customer_name": ..., "order_id": ..., "tracking_no": ...}`，绝不传递订单 ORM 实体对象、数据库连接、全局配置或请求对象。
3. **输出与运行环境约束**：
   - 若邮件格式为 HTML，对插入的变量值和商家编辑的富文本执行严格的 HTML 净化（Sanitization），防止邮件客户端 XSS 或钓鱼样式注入；
   - 对模板长度设置上限，并在独立无特权异步 Worker 中执行渲染任务。

</details>

### 练习 3：抓包现象辨析——如何区分 CSTI 与 SSTI？

在一次授权 Web 安全审计中，你在页面输入栏提交了一段无害的测试文本，刷新后发现页面浏览器视觉上呈现出了计算结果。仅凭“页面上显示了计算结果”，能否直接断定后端存在 SSTI？应该通过 Chrome DevTools 的哪些面板进行确证？

<details>
<summary>点击查看参考答案与解析</summary>

**不能仅凭页面最终渲染画面就断定为 SSTI**，因为现代前后端分离应用（如使用 Vue、Angular、Handlebars 前端渲染）可能会在浏览器端解析客户端模板表达式，从而呈现相同的视觉结果（即 **CSTI，客户端模板注入**）。

**通过 Chrome DevTools 确证的三个关键步骤**：
1. **查看 `Network -> Response` 原始 HTTP 响应体**：
   - 如果后端接口返回的原始 HTML 或 JSON 文本中**已经直接是求值后的结果**，则说明表达式在服务端就被解析了，属于 **SSTI**；
   - 如果原始 HTTP 响应体中依然原封不动保留着输入的占位符文本，只是随后被浏览器中的 JavaScript 渲染成计算结果，则属于客户端模板渲染行为（潜在 **CSTI**）。
2. **结合 `Sources` 与 `Initiator` 追踪渲染源头**：
   - 在 `Network` 的 `Initiator` 栏或 `Elements` 的 DOM 变更断点中，检查是哪段前端 JS 代码把原始文本挂载并编译进了 DOM（例如前端框架把服务端返回的未转义文本放进了客户端模板编译区域）。
3. **防御侧重点对比**：
   - **SSTI** 的修复核心在**后端**：彻底停止将用户输入拼接进服务端模板源码，强制数据绑定；
   - **CSTI** 的修复核心在**前后端协同防 XSS 与边界隔离**：禁止将不可信数据放进前端框架的模板编译区域（如 Vue 的 `v-html` / 动态挂载模板），并在服务端输出到客户端模板区域前做好针对性编码或隔离。

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[XML 外部实体处理机制与解析器安全加固](./20-xxe.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[不安全反序列化深度解析与防御实战](./22-deserialization.md)

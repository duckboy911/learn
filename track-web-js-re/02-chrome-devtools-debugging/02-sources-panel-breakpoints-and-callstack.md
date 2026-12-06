# 第 2 课：Sources 面板精讲——XHR 断点、条件断点、Call Stack 追参、Hook 与本地替换（Chrome DevTools Sources Panel: XHR/Conditional Breakpoints, Call Stack & Overrides）

> 📍 **当前位置**：[首页](../../README.md) › [🧭 通关向导](../../LEARNING-PATH.md) › [补充支线](../README.md) › [W.2 Chrome DevTools (F12) 抓包与断点调试](./README.md) › 第 2 / 2 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [补充支线：Web / JavaScript 逆向方向](../README.md) |
> | **所属课程** | [W.2 Chrome DevTools (F12) 抓包与断点调试实战](./README.md)（第 2 / 2 课） |
> | **原视频 / 课程直达链接** | [Chrome DevTools — Debug JavaScript](https://developer.chrome.com/docs/devtools/javascript) |
> | **时长 / 章节范围** | 工具专题（Sources 面板全流程：断点体系 / 步进与 Call Stack 追参 / Scope 与 Watch / 控制台诊断 Hook / Local Overrides 本地替换） |
> | **前置知识** | JavaScript 闭包、原型链与异步函数（W.1）、[第 1 课：Network 面板精讲](./01-network-panel-traffic-analysis.md) |
> | **资料溯源与严谨度标注** | 基于 Chrome DevTools 官方 Sources/JavaScript 调试文档与前端动态分析核心原理编写；本文复用第 1 课的本地 Node.js 演示服务（`http://127.0.0.1:3000`），所有算法复现、诊断插桩代码与验证输出均在本地 Node.js 18 / Python 3.12 环境实测通过 |

## 本节学习目标

学完本课后，你将能够：

1. 熟练驾驭 Sources 面板的四大核心断点：**行断点（配合 Pretty-print 格式化压缩代码）**、**XHR/fetch 断点**、**DOM 断点**、**条件断点与日志点（Logpoint）**。
2. 灵活运用步进快捷键（`F8` / `F10` / `F11` / `Shift+F11`）以及 **Call Stack + Scope（Local / Closure / Global）+ Watch** 组合技，逆向追清任意请求参数的生成过程。
3. 在本地调试环境中，利用 Console 编写轻量级 **运行时诊断 Hook**（包装 `window.fetch`、`XMLHttpRequest.prototype.setRequestHeader` 与 `Object.defineProperty`）快速定位目标字段的写入源头。
4. 熟练配置 **Local Overrides（本地替换）**，在不修改服务端任何文件的前提下，将前端脚本持久化替换为带调试日志或固定时间戳的本地副本。
5. 将 Sources 面板追出的校验算法独立改写为 Python 代码，并与第 1 课的接口联调验证，闭环跑通“抓包发现 403 → 断点追出源码 → 还原算法 → 脚本返回 200”的完整工作流。

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **Sources Panel** | 源代码调试面板 | Chrome DevTools 的核心前端调试器，集资源浏览、断点管理、调用栈与本地替换于一体 |
| **Pretty-print (`{}`)** | 代码格式化 | 将压缩成单行的 `.min.js` 原地缩进展开（Chrome 110+ 支持原地格式化，新版默认自动展开），支持直接在格式化行号上下断点 |
| **XHR/fetch Breakpoint** | 网络请求断点 | 按 URL 子串设置触发条件，只要页面即将发出匹配请求就在发包瞬间自动断下 |
| **DOM Breakpoint** | DOM 变更断点 | 在 Elements 面板挂在具体节点上，子树/属性被任意 JS 修改时自动停在修改语句处 |
| **Conditional Breakpoint** | 条件断点 | 仅当自定义 JS 表达式求值为真时才中断执行，避免高频循环里反复手动按恢复 |
| **Logpoint** | 日志点 | 命中断点行时**不暂停执行**，直接向 Console 打印变量值，适合时序敏感逻辑追踪 |
| **Call Stack** | 调用栈 | 自顶向下展示当前暂停函数及所有外层调用者帧，点击任意帧即可切换上下文查看变量 |
| **Scope (`Local` / `Closure`)** | 作用域视图 | 展示当前栈帧的局部变量（`Local`）、外层闭包捕获的自由变量（`Closure`）与全局对象 |
| **Watch Expressions** | 监视表达式 | 固定追踪指定变量或任意表达式（如 `(h >>> 0).toString(16)`），每次单步后自动重算 |
| **Step Over / Into / Out** | 步过 / 步入 / 步出 | `F10` 越过子函数、`F11` 钻进子函数内部、`Shift+F11` 跳出当前函数返回调用者 |
| **Runtime Hook** | 运行时诊断插桩 | 在本地调试环境重写标准函数或对象存取器（Getter/Setter），捕获调用参数与堆栈 |
| **Local Overrides** | 本地替换 | 将指定 URL 的网络响应映射到本地磁盘文件，刷新页面后依然生效，便于持久化调试 |

---

## 一、Sources 面板全景与本课闭环路线

在第 1 课中，我们在本地演示站（`http://127.0.0.1:3000`）抓包发现了 `POST /api/notes/search` 的自定义请求头 `X-Demo-Token`，并证实一旦修改 `keyword` 而不更新该头，服务端就会返回 `403 checksum_mismatch`。这一课，我们正式切入 **Sources 面板**，一步步把前端计算 `X-Demo-Token` 的完整逻辑挖出来。

先看清 Sources 面板经典的三栏分工：
- **左栏（Navigator 导航树）**：包含 `Page`（站点加载的 HTML/JS/CSS 文件树）、`Overrides`（本地替换目录）、`Snippets`（可重复运行的调试代码片段）。
- **中栏（Editor 源码编辑器）**：展示源码、设置行号断点；遇到压缩成一行的脚本（如本例的 `/utils.min.js`）时，自 Chrome 110 起 DevTools 支持**原地格式化（in-place pretty-printing）**（新版 Chrome 通常会默认自动展开，不再生成单独的 `:formatted` 标签页），点击编辑器左下角的 **`{}`（Pretty-print）** 按钮即可随时在格式化视图与原始压缩视图间切换并保持行号准确映射。快捷导航请牢记：**`Ctrl+P`** 按文件名速开，**`Ctrl+Shift+F`** 在全站已加载源码中全局搜关键词（如搜 `X-Demo-Token`）。
- **右栏（Debugger 调试器侧栏）**：从上到下依次是步进控制栏、`Watch`、`Breakpoints`、`Scope`、`Call Stack`、`XHR/fetch Breakpoints`、`DOM Breakpoints` 与 `Event Listener Breakpoints`。

下面这张流程图串联了第 1 课与第 2 课的完整闭环：

```mermaid
flowchart TD
    A["第 1 课 Network 发现 403 与动态头 X-Demo-Token"] --> B["Sources 添加 XHR/fetch 断点 (/api/notes/search)"]
    B --> C["点击查询按钮触发断点，停在 app.js 第 21 行 fetch"]
    C --> D["查看 Call Stack 与 Scope，回溯至第 15 行 computeIntegrityTag"]
    D --> E["点击 Pretty-print 格式化 utils.min.js 并按 F11 步入"]
    E --> F["在 Scope 检查 Local 循环变量与 Closure 盐值 notes-v1"]
    F --> G["使用 Python 复现算法并发起新关键词请求，验证返回 HTTP 200"]
```

---

## 二、四大高频断点精讲：精准命中，拒绝盲翻源码

面对动辄数万行的前端打包文件，逐行读源码效率极低。逆向分析与前端排障的黄金法则是：**用运行时的“结果事件”倒逼调试器自动停在核心源码行上**。

### 2.1 XHR/fetch Breakpoints（网络发包直达断点）

这是接口参数分析中命中率最高的起点。保持第 1 课的 `node server.mjs` 运行，浏览器打开 `http://127.0.0.1:3000/` 并按 `F12` 切换到 **Sources 面板**：

1. 在右侧调试栏展开 **`XHR/fetch Breakpoints`**，点击右侧 **`+`** 号。
2. 在输入框中填入 URL 特征子串 **`/api/notes/search`** 并回车（不要填带变化查询参数的整条 URL，只需足够唯一的路径片段）。
3. 回到页面点击“**查询笔记**”按钮。浏览器立即变灰并提示 **`Paused in debugger`**，编辑区蓝色高亮精准停在 **`app.js` 第 21 行**的 `fetch(url, { ... })`！

### 2.2 条件断点（Conditional Breakpoint）与日志点（Logpoint）

当你需要追踪循环内部（如逐字符哈希循环 `for (let i = 0; i < r.length; i++)`）或高频触发的事件函数时，普通行断点会让你按 `F8` 按到手软：

- **条件断点（橙色标记）**：右键点击某一行行号 -> 选择 **`Add conditional breakpoint...`**，输入任意合法 JS 布尔表达式（例如 `i === 5` 或 `payload.keyword === "http"`）。只有表达式为真时调试器才暂停。
- **日志点（粉色标记）**：右键行号 -> 选择 **`Add logpoint...`**，输入类似 `"[trace] q=", q, "ts=", t, "tag=", h` 的表达式。代码执行到该行时**不会暂停**，而是自动向 Console 输出日志，非常适合观察循环轨迹、动画帧或带超时检测的异步代码，而且**完全不需要修改源码**。
- **忽略无关库（Ignore List）与跳过噪音行**：若 Call Stack 中夹杂大量第三方框架代码（如 React/Axios 内部封装），可右键对应文件选择 **`Add script to ignore list`**，调试器在单步与调用栈中会自动折叠跳过它们；遇到不想反复停下的某一行，也可右键行号选择 **`Never pause here`**。

### 2.3 DOM Breakpoints 与 Event Listener Breakpoints

除了按“网络请求”下断，还能按“页面视觉变化”或“用户交互”反推代码：

- **DOM 断点**：切换到 **Elements 面板**，找到 `<ul id="result-list"></ul>`，右键该节点 -> **`Break on`** -> 勾选 **`subtree modifications`（子树修改）**（另外还有 `attribute modifications` 属性修改和 `node removal` 节点移除）。此时再点击“查询笔记”，当服务端返回 JSON 并执行到 `app.js` 第 40 行 `box.innerHTML = ...` 修改列表时，调试器会瞬间断下，帮你一眼定位负责渲染数据的函数！
- **事件监听断点（Event Listener Breakpoints）**：在 Sources 右侧展开 `Event Listener Breakpoints` -> 勾选 **`Mouse -> click`**。即使某个按钮的点击事件是通过框架动态委托绑定的、在 HTML 标签上看不到 `onclick`，一点按钮依然立刻停在事件回调入口。

> [!TIP]
> **逆向视角衔接：四种断点选型速查矩阵**
> - **已知目标接口 URL，想追请求头/签名怎么算的** → 首选 **XHR/fetch Breakpoints**；
> - **已知页面某块文字/数字变了，想追渲染逻辑与解密函数** → 首选 **DOM Breakpoints (`subtree modifications`)**；
> - **已知点哪个按钮触发逻辑，但源码里搜不到按钮 ID** → 首选 **Event Listener Breakpoints (`Mouse -> click`)**；
> - **已定位到核心循环或批量处理函数，只想观察特定输入或无感打印中间值** → 首选 **Conditional Breakpoint / Logpoint**。

---

## 三、步进控制与 Call Stack + Scope 追参实战

现在我们回到 2.1 节触发 XHR 断点停在 **`app.js` 第 21 行**的现场，完整走一遍“追出 `X-Demo-Token` 算法”的标准动作。

### 3.1 牢记 5 个步进快捷键

| 按钮图标/名称 | 快捷键（Win / Linux） | 快捷键（macOS） | 核心用途 |
| :--- | :---: | :---: | :--- |
| **Resume script execution**（继续执行） | `F8` | `Cmd+\` | 放行程序继续运行，直到命中下一个断点 |
| **Step over next function call**（步过） | `F10` | `Cmd+'` | 执行当前行，若包含函数调用则直接跑完不钻进去 |
| **Step into next function call**（步入） | `F11` | `Cmd+;` | 钻进当前行调用的子函数内部（追核心算法必按！） |
| **Step out of current function**（步出） | `Shift+F11` | `Shift+Cmd+;` | 跑完当前子函数剩余代码，回到外层调用者 |
| **Deactivate breakpoints**（临时禁用所有断点） | `Ctrl+F8` | `Cmd+F8` | 一键临时关闭全部断点让页面恢复正常运行，不删断点列表 |

### 3.2 回溯 Call Stack，步入 `utils.min.js`

停在 `app.js` 第 21 行 `fetch(url, ...)` 时，看一眼右侧 **`Scope -> Local`**，你会发现 `tag` 已经算好了（例如 `"52b23c93"`）——这说明算法在 `fetch()` **之前**就已经跑完了！往上扫一眼第 15 行，立刻看到它的来源：

```javascript
const tag = window.DemoUtils.computeIntegrityTag(payload.keyword, payload.page, payload.ts);
```

接下来执行 4 步标准追参动作：
1. 在 **`app.js` 第 15 行**左侧行号处左键点击，打上一颗蓝色**行断点**。
2. 按 **`F8`** 放行本次请求，随后再次点击页面的“**查询笔记**”按钮，调试器稳稳停在 **`app.js` 第 15 行**。
3. 此时**不要按 `F10`**（`F10` 会直接越过 `computeIntegrityTag`），而是按下 **`F11`（Step into）**！编辑区自动跳入 `utils.min.js` 内部。
4. 若 `utils.min.js` 仍显示为压缩单行，点击编辑器左下角的 **`{}`（Pretty-print）** 按钮（Chrome 110+ 会直接在原 `utils.min.js` 编辑器内**原地展开格式化**，新版 Chrome 默认通常已自动展开，随时可再次点击 `{}` 切回原始压缩视图）。展开后的清晰代码如下，刚步入时调试器停在函数 `f(q, p, t)` 的第一条语句（第 4 行）上：

```javascript
window.DemoUtils = (function () {                // 第 1 行：经 DevTools 原地 Pretty-print 展开
  const s = "notes-v1";                          // 第 2 行：藏在立即执行函数闭包（Closure）中的盐值！
  function f(q, p, t) {                          // 第 3 行
    const r = q + ":" + p + ":" + t + ":" + s;   // 第 4 行：拼接关键词、页码、时间戳与盐值
    let h = 0x811c9dc5;                          // 第 5 行：FNV-1a 32-bit 初始偏移基值（十进制 2166136261）
    for (let i = 0; i < r.length; i++) {         // 第 6 行：连按两次 F10 后停在此处
      h ^= r.charCodeAt(i);                      // 第 7 行：当前字节码与状态值异或
      h = Math.imul(h, 0x01000193);              // 第 8 行：32 位整型乘法（FNV 质数 16777619）
    }
    return (h >>> 0).toString(16).padStart(8, "0"); // 第 10 行：无符号右移转 8 位小写十六进制
  }
  return { computeIntegrityTag: f };
})();
```

注意：刚停在第 4 行尚未执行初始化语句时，`const r` 与 `let h` 仍处于暂时性死区（TDZ），`Scope` 面板会显示 `<value unavailable>`。按两次 **`F10`** 执行完 `r` 与 `h` 的初始化语句，停在第 6 行的 `for` 循环行，此时观察右侧的 **`Call Stack` 与 `Scope` 面板**，内部运行时状态一览无余：

```text
+----------------------------------+----------------------------------------------+
|           Call Stack             |              Scope (当前选中帧 f)           |
+----------------------------------+----------------------------------------------+
| -> f            (utils.min.js:6) | ▼ Local                                      |
|    sendSearchRequest (app.js:15) |     q: "devtools"                          |
|    onSearchClick     (app.js:49) |     p: 1                                   |
|                                  |     t: 1700000000000                       |
|  (点击任意栈帧可瞬间切换右侧       |     r: "devtools:1:1700000000000:notes-v1" |
|   Scope 与暂停态 Console 的上下文) |     h: 2166136261 (0x811c9dc5)             |
|                                  | ▼ Closure                                    |
|                                  |     s: "notes-v1"  <-- 无需猜，直接读出明文！ |
|                                  | ▶ Global (Window)                            |
+----------------------------------+----------------------------------------------+
```

你还可以同时利用两个利器加速确认：
- **Watch 面板**：点击 `+` 添加表达式 `(h >>> 0).toString(16).padStart(8, "0")`，每按一次 `F10` 单步循环，就能实时看到十六进制中间态的跳变；
- **暂停态 Console 求值**：按 **`Esc`** 在底部拉出 Console 抽屉，此时 Console 自动绑定在当前选中的栈帧作用域中——直接输入 `r` 或 `s` 回车，就能实时打印局部变量与闭包变量，甚至直接调用 `f("http", 1, 1700000005000)` 验证函数输出！

### 3.3 闭环验证：用 Python 完整复现并联调第 1 课接口

拿到了完整算法与闭包盐值 `"notes-v1"`，我们立刻用 Python 3 编写独立验证脚本（保存为 `/tmp/devtools_lab/verify_notes_api.py`），对第 1 课曾返回 `403` 的 `"http"` 和 `"javascript"` 关键词发起全新查询：

```python
# verify_notes_api.py —— 复现 Sources 面板追出的 X-Demo-Token 算法并验证接口
import json
import urllib.request

API_URL = "http://127.0.0.1:3000/api/notes/search?lang=zh&client=web"

def compute_integrity_tag(keyword: str, page: int, ts: int, salt: str = "notes-v1") -> str:
    """等价复现前端 utils.min.js 中的 32 位 FNV-1a 校验标签算法（ASCII/BMP 字符一致）"""
    raw = f"{keyword}:{page}:{ts}:{salt}"  # 与 JS 中 q + ":" + p + ":" + t + ":" + s 完全对齐
    h = 0x811C9DC5  # FNV-1a 初始偏移基值
    for ch in raw:
        h ^= ord(ch)  # 对应 JS 的 h ^= r.charCodeAt(i)
        h = (h * 0x01000193) & 0xFFFFFFFF  # 用 0xFFFFFFFF 掩码模拟 JS Math.imul 的 32 位截断
    return f"{h:08x}"  # 对应 (h >>> 0).toString(16).padStart(8, "0")

def search_notes(keyword: str, page: int = 1, ts: int = 1700000005000) -> None:
    """动态计算 X-Demo-Token 并调用本地笔记搜索 API"""
    token = compute_integrity_tag(keyword, page, ts)  # 实时计算与当前参数绑定的校验头
    payload = json.dumps({"keyword": keyword, "page": page, "ts": ts}).encode("utf-8")
    req = urllib.request.Request(
        API_URL,
        data=payload,
        headers={
            "Content-Type": "application/json",
            "X-Request-Trace": f"trace-{ts}",
            "X-Demo-Token": token,  # 填入动态算出的新 Token
        },
        method="POST",
    )
    with urllib.request.urlopen(req, timeout=5) as resp:
        data = json.loads(resp.read().decode("utf-8"))
        first_title = data["items"][0]["title"] if data["items"] else "(无匹配)"
        print(f"[HTTP {resp.status}] kw={keyword!r} token={token} -> total={data['total']}, first={first_title}")

if __name__ == "__main__":
    # 先核对固定样本（与第 1 课抓包值 52b23c93 比对）
    print("固定样本校验:", compute_integrity_tag("devtools", 1, 1700000000000))
    # 实测动态查询两个全新关键词
    search_notes("http")
    search_notes("javascript")
```

在终端运行 `python3 /tmp/devtools_lab/verify_notes_api.py`，实测输出如下：

```text
固定样本校验: 52b23c93
[HTTP 200] kw='http' token=7f748c4e -> total=1, first=HTTP 状态码与 302 重定向
[HTTP 200] kw='javascript' token=569a886b -> total=1, first=JavaScript 闭包与作用域链
```

固定样本精确输出 `52b23c93`，且两个全新关键词全部一次性返回 **`HTTP 200`**！

> [!WARNING]
> **常见坑点与避坑指南**
> 1. **在暂停态 Console 中求值注意副作用**：在断点暂停时，若你在 Console 调用了会改动全局变量或消耗一次状态的函数（如递增计数器或 `resp.json()`），会导致放行后页面后续逻辑异常。读变量尽量只做纯读取。
> 2. **V8 引擎对未引用闭包变量的优化**：如果外层函数定义了 `const unused = "abc"` 但内层函数体根本没引用它，V8 不会将它打包进 `Closure` 作用域，此时在暂停态 Console 输入 `unused` 会直接报 `ReferenceError`，不要误以为变量不存在。
> 3. **断点停留太久导致时间戳过期**：许多生产级测试接口会校验 `ts` 与服务端当前时间的差值（例如 60 秒窗口）。如果你在断点上分析研究了 5 分钟再放行，本次请求可能因超时失败——只需刷新时间戳重新发一次即可。

---

## 四、控制台运行时诊断 Hook（Console Instrumentation）与 Snippets

在真实的大型前端应用中，一个页面可能引入几十个模块化脚本。如果你只知道“某个地方发出了 `X-Demo-Token` 请求头”或“某个模块修改了配置对象 `window.AppConfig.debugFlag`”，但连文件都还没定位到，可以在 **本地测试页面或授权靶场的 DevTools Console** 中注入几行轻量级**运行时诊断插桩脚本（Hook）**，在关键 API 被调用的瞬间打印参数与完整调用栈（`console.trace()`），甚至自动触发 `debugger;` 断下。

### 4.1 诊断 Hook 1：监听 `window.fetch` 出站请求与指定请求头

在 `http://127.0.0.1:3000/` 的 Console（或保存到 `Sources -> Snippets` 方便一键复用）中运行下面代码：

```javascript
// 诊断脚本：包装本地页面的 window.fetch，观察包含 X-Demo-Token 的请求
(function installFetchMonitor() {
  const originalFetch = window.fetch.bind(window); // 保存原始 fetch 引用，确保可恢复
  window.__restoreFetch = () => {
    window.fetch = originalFetch; // 提供一键卸载恢复函数，避免污染会话
    console.log("[Monitor] 已恢复原始 window.fetch");
  };

  window.fetch = function monitoredFetch(input, init = {}) {
    const url = typeof input === "string" ? input : input.url; // 兼容字符串或 Request 对象
    const headers = init.headers || {}; // 读取请求头配置
    console.log("[Monitor:fetch]", init.method || "GET", url, headers);
    // 当检测到关注的自定义头时，打印调用栈并按需暂停
    if (headers["X-Demo-Token"] || headers["x-demo-token"]) {
      console.trace("[Monitor] 命中 X-Demo-Token 发包栈");
      // debugger; // 取消注释即可在命中时自动切入 Sources 面板暂停
    }
    return originalFetch(input, init); // 透传参数调用原始 fetch，不改变业务行为
  };
  console.log("[Monitor] fetch 诊断监听已安装（执行 window.__restoreFetch() 可卸载）");
})();
```

如果被测页面使用的是较老的 `XMLHttpRequest`（如 jQuery / Axios 默认适配器），同理可以包装 `XMLHttpRequest.prototype.setRequestHeader`：

```javascript
// 诊断脚本：监听 XHR 设置指定请求头的调用位置
(function installXhrHeaderMonitor() {
  const origSetHeader = XMLHttpRequest.prototype.setRequestHeader; // 保存原型原方法
  XMLHttpRequest.prototype.setRequestHeader = function (name, value) {
    if (String(name).toLowerCase() === "x-demo-token") {
      console.log(`[Monitor:XHR] 设置请求头 ${name} = ${value}`);
      console.trace("[Monitor:XHR] 调用栈追踪"); // 精准输出是谁调用了 setRequestHeader
    }
    return origSetHeader.apply(this, arguments); // 保持 this 指向与原参数透传
  };
})();
```

### 4.2 诊断 Hook 2：用 `Object.defineProperty` 监视对象属性读写

有时某个全局配置或缓存对象（如本演示站 `app.js` 第 2 行暴露的 `window.AppConfig.debugFlag`）在不知不觉中被改写。利用第 W.1 阶段学过的 Getter/Setter，我们可以为单个属性安装“读/写监视点”（类似于 GDB 里的硬件 `watchpoint`）：

```javascript
// 诊断脚本：监视 window.AppConfig.debugFlag 的每一次读取与写入
(function watchDebugFlag(targetObj, propName) {
  let currentVal = targetObj[propName]; // 用闭包保存真实属性值
  Object.defineProperty(targetObj, propName, {
    configurable: true, // 允许后续恢复或重新定义
    enumerable: true, // 保持属性可枚举，不影响 Object.keys 等正常逻辑
    get() {
      console.log(`[Hook:get] AppConfig.${propName} =>`, currentVal);
      return currentVal;
    },
    set(newVal) {
      console.log(`[Hook:set] AppConfig.${propName}:`, currentVal, "->", newVal);
      console.trace("[Hook:set] 写入调用栈"); // 立刻暴露是哪一行代码修改了该属性
      currentVal = newVal;
    }
  });
})(window.AppConfig, "debugFlag");
```

在本地执行 `window.AppConfig.debugFlag = true; window.AppConfig.debugFlag;` 后的实测日志输出：

```text
[Hook:set] AppConfig.debugFlag: false -> true
[Hook:set] 写入调用栈
[Hook:get] AppConfig.debugFlag => true
```

> [!TIP]
> **逆向视角衔接：Hook 注入时机（Injection Timing）决定成败**
> 在 Console 手动执行 Hook 有一个天然前提：**只能捕获注入之后才发生的行为**。如果目标逻辑在页面首屏刚加载（例如 `DOMContentLoaded` 里的 `fetch("/api/notes/detail?id=101")`）就已经执行完毕，晚一步注入的 Console Hook 就会完全扑空。解决办法有两个：一是在 `Event Listener Breakpoints -> Script -> Script First Statement` 下断，抢在任何业务脚本执行第一句之前暂停并注入诊断脚本；二是使用下一节的 **Local Overrides** 直接持久化修改脚本头部。同时请始终恪守安全合规边界：此类调试插桩仅用于自有项目排错与授权教学靶场分析。

---

## 五、Local Overrides（本地替换）：不改服务端代码也能持久化改写前端

日常排障或逆向研究时，如果你直接在 Sources 的 `Page` 编辑器里修改 `app.js`，一按 `F5` 刷新浏览器就会从服务端重新拉取原文件，你的所有日志埋点和实验修改瞬间白费。Chrome DevTools 的 **Local Overrides（本地替换）** 专门解决这个痛点——它会在本地磁盘维护一份文件镜像，拦截匹配 URL 的响应并直接喂给浏览器。

### 5.1 五步启用 Local Overrides

1. **绑定本地工作目录**：在 Sources 左栏切换到 **`Overrides`** 页签（若被隐藏，点击右箭头 `>>` 展开）-> 点击 **`+ Select folder for overrides`** -> 选择一个专门的空文件夹（如 `~/devtools-overrides`），并在浏览器顶部横幅点击 **`Allow`（允许）** 授权读写。
2. **创建替换副本**：切回 **`Page`** 页签（或在 Network 面板中右键对应请求），右键 **`app.js`** -> 选择 **`Override content`（替换内容）**。Chrome 会在你选定的目录下自动生成 `127.0.0.1%3a3000/app.js`，并在文件图标左下角显示一个**紫色圆点**标记“已接管”。
3. **编辑并保存本地调试版**：例如为了做确定性回归对比，我们希望把 `app.js` 中 `buildQueryPayload` 的动态时间戳临时固定为 `1700000000000`，同时输出参数日志：

```javascript
// 在 Local Overrides 接管的 app.js 中临时加入调试日志与固定时间戳
function buildQueryPayload(keyword, page) {
  const fixedTs = 1700000000000; // 临时固定时间戳，便于与 Python 脚本输出逐字节核对
  const payload = {
    keyword: keyword.trim(),
    page: Number(page) || 1,
    ts: fixedTs
  };
  console.log("[Local Override] 构造出的固定载荷:", payload); // 打印验证日志
  return payload;
}
```

4. **持久化验证**：按 **`Ctrl+S`** 保存，然后按 **`F5`** 刷新整个页面。此时再去点击“查询笔记”，你会发现 Console 稳定打印 `[Local Override] 构造出的固定载荷`，并且 Network 里发出的 `ts` 固定为 `1700000000000`、`X-Demo-Token` 固定为 `52b23c93`——全程**零修改 `server.mjs`**！
5. **用完务必关闭开关**：调试结束后，在 `Sources -> Overrides` 顶部取消勾选 **`Enable Local Overrides`**（或清空工作目录），避免日后访问同一测试站时误把旧缓存副本误判成服务端最新代码。

> [!TIP]
> **逆向视角衔接：把压缩脚本“永久展开注释”与响应头替换**
> 除了插入日志和固定随机种子，Local Overrides 在分析复杂混淆或单行压缩 JS 时还有一个隐藏杀招：先将单行 `.min.js` 在本地格式化工具中排版好，再覆盖写入 Overrides 对应文件，之后你就能一边在源码上写中文分析注释、一边正常刷新触发断点，彻底告别每次刷新注释丢失的烦恼。此外，新版 Chrome DevTools 在 Network 面板右键请求还支持 **`Override headers`**，可在本地开发阶段无痛模拟响应头调整（如排查 `Access-Control-Allow-Origin` 跨域配置问题）。

---

## 课后动手小练习

### 练习 1：三步追出闭包常量 `SALT`

假设你从未读过 `server.mjs` 的源码，只打开了 `http://127.0.0.1:3000/` 页面。请按顺序写出最少的操作步骤：如何不依赖全局文本搜索，仅通过 **XHR/fetch Breakpoint + Call Stack + Pretty-print + Scope** 四个工具组合，在 1 分钟内定位并确认隐藏在闭包中的常量 `s = "notes-v1"`？

<details><summary>点击查看参考答案与解析</summary>

标准 4 步实操路径如下：
1. **设置网络断点**：在 `Sources -> XHR/fetch Breakpoints` 点击 `+`，填入 `/api/notes/search`；点击页面“查询笔记”，调试器自动停在 `app.js` 第 21 行的 `fetch(url, ...)`。
2. **定位上游计算点**：向上扫一眼第 15 行发现 `tag` 由 `window.DemoUtils.computeIntegrityTag(...)` 返回，于是直接在 `app.js` 第 15 行打上行断点，按 `F8` 放行并再次点击“查询笔记”，停在第 15 行。
3. **步入并格式化压缩源码**：按 **`F11`（Step into）** 钻入 `utils.min.js`，若尚未自动展开则点击编辑器左下角 **`{}`（Pretty-print）** 在原文件内原地格式化为可读多行。
4. **读取 Closure 作用域**：在右侧 **`Scope`** 面板中展开 **`Closure`** 分组，即可直接读取外层 IIFE 捕获的自由变量 `s: "notes-v1"`（也可直接按 `Esc` 在暂停态 Console 中输入 `s` 回车验证）。

</details>

### 练习 2：条件断点 vs Logpoint 的精准选型

在原地格式化后的 `utils.min.js` 循环体内部（`h ^= r.charCodeAt(i);` 这一行），假设字符串 `r` 长度为 1000。现在有两个需求：
1. 你希望代码一路高速跑过前 500 个字符，**只在第 501 个字符（`i === 500`）时停下来**，让你检查此刻的 `h` 和 `r[i]`；
2. 你希望程序**完全不暂停**，但在循环结束时能在 Console 里完整看到每 100 步（或每一步）的 `i` 与无符号十六进制 `h`。

请分别为需求 1 和需求 2 写出最合适的断点类型及具体填入的表达式。

<details><summary>点击查看参考答案与解析</summary>

1. **需求 1（精准中断检查状态）**：使用 **条件断点（Conditional Breakpoint）**。右键 `h ^= r.charCodeAt(i);` 所在行号 -> `Add conditional breakpoint...` -> 输入条件表达式：
   ```javascript
   i === 500
   ```
   这样前 500 次迭代都不会打断你，命中 `i === 500` 时立即暂停供你查看 `Scope` 或单步调试。
2. **需求 2（无停顿采集轨迹）**：
   - **每一步全量输出**：使用 **日志点（Logpoint）**。右键该行号 -> `Add logpoint...` -> 输入日志表达式（多个参数用英文逗号分隔）：
     ```javascript
     "[step]", i, "char=", r[i], "h_hex=", (h >>> 0).toString(16).padStart(8, "0")
     ```
   - **仅每 100 步输出一次且不暂停**：注意 Logpoint **每次命中该行都会调用一次 `console.log(...)`**，无法靠条件跳过打印；若需仅在 `i % 100 === 0` 时输出且不中断执行，应使用**条件断点（Conditional Breakpoint）**，借助逗号运算符输出日志并显式返回 `false`：
     ```javascript
     i % 100 === 0 && (console.log("[step]", i, (h >>> 0).toString(16).padStart(8, "0")), false)
     ```
     由于整个表达式最终恒求值为 `false`，程序不会暂停，且只在满足 `i % 100 === 0` 的迭代打印一条日志，避免其余 99 步刷屏。

</details>

### 练习 3：为什么 Console Hook 漏抓了首屏请求？如何解决？

刷新 `http://127.0.0.1:3000/` 页面后，你在 Console 粘贴运行了本文 4.1 节的 `installFetchMonitor()` 脚本，随后发现点击“查询笔记”时能正常打印 `[Monitor:fetch] POST /api/notes/search`，但页面打开时自动发出的首屏请求 `GET /api/notes/detail?id=101` 却**从未被你的 Hook 捕获过**。请分析根本原因，并给出两种在 Chrome DevTools 内即可解决该“注入时机滞后”问题的方法。

<details><summary>点击查看参考答案与解析</summary>

1. **根本原因（注入时机滞后）**：`GET /api/notes/detail?id=101` 是在 `app.js` 第 59 行的 `DOMContentLoaded` 回调里自动发出的。当你在页面加载完毕后才去 Console 粘贴运行 `installFetchMonitor()` 时，那条首屏 `fetch()` 早就执行结束了，因此后续对 `window.fetch` 的包装无法追溯历史调用。
2. **两种 DevTools 原生解决方案**：
   - **方法一（Script First Statement 抢占断点）**：在 `Sources -> Event Listener Breakpoints -> Script` 中勾选 **`Script First Statement`**，然后按 `F5` 刷新页面。浏览器会在执行任何业务脚本（`utils.min.js` / `app.js`）的第一条语句之前立刻暂停；此时在暂停态 Console 中运行 `installFetchMonitor()`，再按 `F8` 放行，即可稳稳捕获首屏 `GET /api/notes/detail?id=101`！
   - **方法二（Local Overrides 持久化前置注入）**：开启 `Sources -> Overrides`，右键接管首页 HTML 文档或 `app.js`，将 `installFetchMonitor()` 代码片段直接粘贴到 `app.js` 文件最顶部（第 1 行之前）并保存。此后每次按 `F5` 刷新都会在业务代码运行前自动安装监听，无需每次手动在 Console 粘贴。

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[Network 面板精讲——抓包分析、请求参数、Initiator 调用源与重放](./01-network-panel-traffic-analysis.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一站：[Web 支线下一站](../04-lauriewired-obfuscated-js/01-deciphering-obfuscated-javascript-malware.md)

> [!TIP]
> **🧭 F12 抓包与断点追参技能已解锁！**
>
> - **Web 支线下一站**：[进入 **W.3 混淆 JavaScript 样本拆解实战（LaurieWired）**](../04-lauriewired-obfuscated-js/01-deciphering-obfuscated-javascript-malware.md)

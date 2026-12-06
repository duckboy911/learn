# 第 13 课：异步编程初探与异常处理（Asynchronous Code & Error Handling）

> 📍 **当前位置**：[首页](../../README.md) › [🧭 通关向导](../../LEARNING-PATH.md) › [补充支线](../README.md) › [W.1 JavaScript 核心基础（语法 / DOM / 异步）](./README.md) › 第 13 / 16 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [补充支线：Web / JavaScript 逆向方向](../README.md) |
> | **所属课程** | [W.1 JavaScript 核心基础（语法 / DOM / 异步）— Bro Code JS](./README.md)（第 13 / 16 课） |
> | **原视频 / 课程直达链接** | [YouTube 原视频直达（从 07:40:17 开始）](https://www.youtube.com/watch?v=lfmg-EJ8gm4&t=27617s) |
> | **时长 / 章节范围** | `07:40:17–08:09:26`（约 29 分钟，涵盖异步执行模型、`try/catch/finally` 与 `throw` 异常处理，以及网页计算器综合实战） |
> | **前置知识** | 第 5 课（函数与作用域）、第 7 课（回调函数）、第 12 课（闭包、`setTimeout` 与 ES6 模块化） |
> | **资料溯源与严谨度标注** | 基于本集原视频元数据、精确章节时间戳与 ECMAScript / MDN 规范编写，忠实还原 Bro Code 原课的异步回调编排、`try/catch/finally` 异常捕获、`throw new Error` 校验与计算器实战逻辑；文中所有 JavaScript 运行示例均在本地 Node.js v18 实测验证，同时补充安全防御版的无 `eval()` 计算器实现；原视频逐帧演示与具体界面细节请对照上方原视频直达链接。 |

**本课涵盖的 Bro Code JS 原视频精确时间戳小节列表**：
- `07:40:17` — `Asynchronous code 💤`（同步与异步执行模型对比、非阻塞等待概念、使用回调函数保证异步任务与后续逻辑的执行顺序）
- `07:45:04` — `Error handling ⚠`（`Error` 对象的产生原因、`try` / `catch` / `finally` 语句结构、使用 `throw new Error(...)` 主动校验用户输入与除零错误）
- `07:54:06` — `⭐ Calculator program 🖩`（HTML + CSS + JS 网页计算器项目实战：屏幕拼接、清空与求值，用 `try / catch` 优雅捕获非法公式，并深入剖析生产环境替代 `eval()` 的安全写法）

---

## 本节学习目标

完成本课学习与上机练习后，你应当能够独立做到以下 4 点：

1. **看透同步与异步的执行顺序差异**：理解 JavaScript 单线程与事件循环（Event Loop）的基本运作方式，能准确预测同步语句与 `setTimeout` 异步回调的真实输出顺序。
2. **用回调函数控制异步时序**：能够把依赖异步结果的后续逻辑封装为回调函数（Callback），避免数据尚未就绪时后续代码提前执行导致的逻辑错乱。
3. **熟练运用 `try / catch / finally` 与 `throw`**：理解常见内置错误类型（`ReferenceError`、`TypeError`、`SyntaxError`、`RangeError`），能编写健壮的异常捕获与资源清理逻辑，并避开“外层 `try/catch` 无法捕获异步回调异常”的经典大坑。
4. **建立计算器实战与前端逆向/安全双重视角**：独立运行本地网页计算器并实现无 `eval()` 的安全求值器；在浏览器逆向中理解异步调用栈（Async Stack Trace）、`try/catch` 反调试套路以及 `eval()` 动态脚本的特征。

---

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **Synchronous Code** | 同步代码 | 按书写顺序逐行执行，前一行未执行完时后一行必须原地等待 |
| **Asynchronous Code** | 异步代码 | 允许耗时操作在后台推进而不阻塞主线程，完成后再回调通知继续处理 |
| **Blocking / Non-blocking** | 阻塞 / 非阻塞 | 阻塞会冻结整个页面交互；非阻塞让 I/O、定时器和网络请求与界面渲染并行推进 |
| **Call Stack** | 调用栈 | JavaScript 引擎记录当前正在执行的函数调用层级的后进先出（LIFO）数据结构 |
| **Event Loop** | 事件循环 | 持续监视调用栈与任务队列的调度机制：每当调用栈清空，便取出队列头部回调执行 |
| **Task Queue (Callback Queue)** | 任务队列（回调队列） | 存放已到期的定时器回调或已完成 I/O 回调的先进先出（FIFO）队列 |
| **Callback Function** | 回调函数 | 作为参数传入另一个函数、待特定异步操作完成后才被调用的函数 |
| **Error Object** | 错误对象 | 运行时出错或手动抛出时生成的对象，包含 `name`、`message` 和 `stack` 三个核心属性 |
| **`try / catch / finally`** | 异常捕获与清理语句 | `try` 监控风险代码，`catch` 接管异常防止脚本崩溃，`finally` 无论成败必定执行 |
| **`throw` Statement** | 主动抛错语句 | 开发者在检测到非法输入或业务违例时，主动中断当前流程并抛出自定义 `Error` |
| **Stack Trace** | 错误堆栈追踪 | 错误发生时从顶层入口到出错位置的完整函数调用链快照，是排错与逆向定位的关键线索 |
| **Dynamic Evaluation (`eval`)** | 动态代码求值 | 将字符串直接当作 JavaScript 代码解析执行的内置函数，兼具极高安全风险与混淆常见指纹 |

---

## 一、同步 vs 异步：JavaScript 为什么不会“卡死”整个页面？

在浏览器中，JavaScript 引擎的主线程是**单线程（Single-threaded）**的——同一时刻它只能执行一条 JS 语句，并且它通常还与页面的界面渲染（绘制动画、响应点击）紧密协作。

### 1. 同步代码（Synchronous）的直觉与局限

大多数普通代码都是**同步**的：从上到下，一行执行完才轮到下一行。

```javascript
console.log("步骤 1：初始化页面");
console.log("步骤 2：计算本地数据");
console.log("步骤 3：显示欢迎语");
```

这非常直观。但如果“步骤 1”不是本地计算，而是向服务器请求一份需要耗时 3 秒的天气 JSON，或者等待用户 5 秒后点击按钮呢？如果步骤 1 采用**同步阻塞**方式死等 3 秒，整个浏览器标签页就会瞬间冻结——滚动条拉不动、按钮点不了、动画完全静止。

因此，浏览器和 Node.js 运行时把**耗时操作**（如 `setTimeout` 定时器、网络请求 `fetch`、文件读写 I/O、用户事件监听）都交给了底层宿主环境（Web APIs / libuv）异步处理，让主线程先继续跑后面的代码。

### 2. 事件循环（Event Loop）全景流转图

为什么连 `setTimeout(fn, 0)`（延迟设为 0 毫秒）都会在后面的普通 `console.log` 之后才执行？看懂下面这张事件循环流转图就彻底明白了：

```mermaid
flowchart LR
    A["1. Call Stack 主线程调用栈"] -->|"遇到同步语句"| B["直接同步执行并出栈"]
    A -->|"遇到 setTimeout / 网络请求"| C["2. Web APIs 宿主环境后台计时或等待"]
    C -->|"计时到期或请求返回"| D["3. Task Queue 回调任务队列排队"]
    D -->|"4. Event Loop 检查调用栈已空"| A
```

记住一条铁律：**Event Loop 只有在 Call Stack（主线程调用栈）完全清空之后，才会把 Task Queue 里排队的回调函数推入调用栈执行。**

### 3. 动手实测：失控的执行顺序 vs 回调函数编排

先看一段在没有做异步编排时“顺序乱套”的典型代码（对应 Bro Code 原课 `07:40:17` 的 Task 1–4 演示思路）。你可以保存为 `async_demo.js` 并运行 `node async_demo.js`：

```javascript
// ==========================================
// 实验 1：不做异步编排，观察实际执行顺序
// ==========================================
console.log("A: 同步任务开始");

// 即使延迟设为 0ms，回调也必须先进入任务队列排队
setTimeout(() => console.log("B: 0ms 定时器回调"), 0);

// 模拟耗时 100ms 的异步任务（如拉取远程配置）
setTimeout(() => console.log("C: 100ms 异步任务完成"), 100);

console.log("D: 同步任务结束");
```

本地 Node.js v18 实测输出：

```text
A: 同步任务开始
D: 同步任务结束
B: 0ms 定时器回调
C: 100ms 异步任务完成
```

可以看到：`D` 抢在 `B` 和 `C` 之前打印了出来！如果 `D` 依赖 `C` 从服务器拉回来的数据，程序就会拿到 `undefined` 甚至崩溃。

解决办法之一，就是利用我们在第 7 课学过的**回调函数（Callback）**：把必须等 `func1` 完成后再运行的 `func2` 作为参数传进去，在异步任务真正结束的那一刻手动触发 `callback()`：

```javascript
// ==========================================
// 实验 2：使用回调函数强制编排异步先后顺序
// ==========================================

// func1 接收一个回调函数参数 callback
function func1(callback) {
    // 模拟 100ms 的异步操作（例如读取接口数据或倒计时）
    setTimeout(() => {
        console.log("任务 1：异步数据加载完成");
        // 关键：只有在异步操作完成后，才调用传入的回调函数
        callback();
    }, 100);
}

// func2 封装所有必须依赖任务 1 完成后才能执行的后续逻辑
function func2() {
    console.log("任务 2：解析已加载的数据");
    console.log("任务 3：更新页面显示");
    console.log("任务 4：流程全部结束");
}

// 将 func2 的函数引用传入 func1（注意不要写成 func2()，否则会立刻同步调用！）
func1(func2);
```

本地 Node.js v18 实测输出：

```text
任务 1：异步数据加载完成
任务 2：解析已加载的数据
任务 3：更新页面显示
任务 4：流程全部结束
```

> **衔接预告**：用回调函数处理 1~2 层异步非常简洁，但如果连续嵌套 5 层异步回调，代码就会向右疯狂缩进形成难以维护的“回调地狱（Callback Hell）”。在**第 16 课**中，我们将学习现代 JavaScript 解决这个问题的终极方案：`Promise` 与 `async / await`。

> [!TIP]
> **逆向视角衔接 #1：Chrome DevTools 中的 Async Stack Trace（异步调用栈）追踪**
> 在分析真实网站的接口加密或风控逻辑时，经常会遇到一个棘手现象：你在加密函数里断住了，但右侧 `Call Stack` 顶部只看到一个匿名的 `setTimeout` 回调，找不到到底是谁在 500 毫秒前注册了这个定时器！
> 这正是因为旧的同步调用栈早在 `setTimeout` 注册完后就已经清空出栈。好在 Chrome DevTools 的 `Sources` 面板默认开启了 **Async Stack Trace（异步调用栈拼接）**——只要在调用栈面板中向下滚动，看到灰色标注的 `setTimeout (async)` 或 `Promise.then (async)`，就能顺藤摸瓜一路回溯到最初触发该任务的业务按钮或初始化入口函数。

---

## 二、异常处理机制：`try`、`catch`、`finally` 与 `throw`

现实世界的程序充满不可控因素：网络突然断开、服务器返回了残缺的 JSON、用户把字母填进了数字输入框、或者除数输入了 `0`。如果不对这些运行时错误做兜底处理，JavaScript 引擎一旦遇到未捕获异常（Uncaught Error），就会**立刻终止当前执行栈中后续所有代码的运行**。

### 1. 常见内置 `Error` 类型速查

在 JavaScript 中，异常本质上是继承自 `Error` 构造函数的对象，核心属性有三个：
- `error.name`：错误类型名（字符串）
- `error.message`：人类可读的错误说明
- `error.stack`：完整的函数调用堆栈文本

| 内置错误类型 | 常见触发场景 | 典型报错示例 |
| :--- | :--- | :--- |
| **`ReferenceError`** | 访问了未声明或超出作用域的变量 | `notDefinedVar is not defined` |
| **`TypeError`** | 对不合法的类型执行了操作（如读取 `null`/`undefined` 的属性或调用非函数） | `Cannot read properties of undefined` |
| **`SyntaxError`** | 语法解析失败（例如 `JSON.parse("{坏格式")` 或非法代码文本） | `Unexpected token ... in JSON` |
| **`RangeError`** | 数值或栈深度超出允许范围（例如无限递归导致爆栈、数组长度为负数） | `Maximum call stack size exceeded` |
| **`Error`（通用）** | 开发者通过 `new Error("自定义原因")` 手动构造的业务逻辑错误 | `除数不能为 0` |

### 2. `try` / `catch` / `finally` 的协作模型

```javascript
// ==========================================
// 实验 3：try / catch / finally 完整执行流
// ==========================================
try {
    // 1. try 块：放置“可能抛出异常”的高风险代码
    console.log(notDefinedVar); // 故意访问未定义变量，立刻抛出 ReferenceError
    console.log("这行代码不会被执行"); // 上一行已跳出 try 块，此行跳过
} catch (error) {
    // 2. catch 块：仅在 try 块抛出异常时执行，参数 error 接收错误对象
    console.error("捕获到错误类型:", error.name);
    console.error("错误详情:", error.message);
} finally {
    // 3. finally 块（可选）：无论 try 是否出错，甚至 try/catch 内有 return，它都必定执行！
    // 常用于：关闭文件句柄、释放数据库连接、隐藏页面“加载中...”转圈动画
    console.log("finally 块：无论成功还是出错，资源清理逻辑总会执行");
}

console.log("程序没有崩溃，继续向下执行！");
```

本地 Node.js v18 实测输出：

```text
捕获到错误类型: ReferenceError
错误详情: notDefinedVar is not defined
finally 块：无论成功还是出错，资源清理逻辑总会执行
程序没有崩溃，继续向下执行！
```

### 3. 使用 `throw new Error(...)` 主动拦截逻辑错误

JavaScript 是一门相对“宽容”的语言：在 JS 中计算 `10 / 0` **并不会自动报错**，而是静悄悄地返回 `Infinity`；而 `Number("abc")` 也不会抛错，而是返回 `NaN`（Not-a-Number）。这在金融计算、表单校验或安全校验中极易酿成隐蔽 Bug。

因此，Bro Code 原课（`07:45:04` Error handling 小节后半段）专门演示了如何结合 `throw new Error(...)` 主动抛出自定义异常。下面给出一个不依赖浏览器弹窗、直接在 Node.js 就能跑通全部分支的等价教学版本：

```javascript
// ==========================================
// 实验 4：使用 throw new Error() 主动校验非法输入
// ==========================================
function safeDivide(dividendInput, divisorInput) {
    try {
        // 将外部传入的字符串尝试转为数字
        const dividend = Number(dividendInput);
        const divisor = Number(divisorInput);

        // 校验 1：拦截非数字输入（如 "abc" 转出 NaN）
        if (Number.isNaN(dividend) || Number.isNaN(divisor)) {
            throw new Error("输入必须是合法的数字");
        }

        // 校验 2：主动阻止除数为 0（否则 JS 默认算出 Infinity）
        if (divisor === 0) {
            throw new Error("除数不能为 0");
        }

        // 校验通过，执行安全除法
        const result = dividend / divisor;
        console.log(`${dividend} / ${divisor} = ${result}`);
        return result;
    } catch (error) {
        // 统一收口处理所有业务异常与运行时异常
        console.error(`[计算失败] ${error.name}: ${error.message}`);
        return null;
    } finally {
        // 每次校验结束统一打印收尾标记（真实项目中常用于释放锁或关闭连接）
        console.log("--- 本次除法校验流程结束 ---");
    }
}

// 分别测试：正常除法、除零异常、非数字异常
safeDivide("20", "4");
safeDivide("10", "0");
safeDivide("abc", "2");
```

本地 Node.js v18 实测输出：

```text
20 / 4 = 5
--- 本次除法校验流程结束 ---
[计算失败] Error: 除数不能为 0
--- 本次除法校验流程结束 ---
[计算失败] Error: 输入必须是合法的数字
--- 本次除法校验流程结束 ---
```

### 4. 异步场景下的异常捕获边界

学完第 1 节的异步模型和第 2 节的 `try / catch` 后，初学者极容易把两者直接拼在一起，写出下面这种“形同虚设”的代码：

```javascript
// ❌ 错误示范：外层 try/catch 根本拦不住 setTimeout 里的异常！
try {
    setTimeout(() => {
        throw new Error("异步回调内部爆炸了");
    }, 100);
} catch (error) {
    console.log("你永远看不到这行输出:", error.message);
}
```

> [!WARNING]
> **常见坑点：`try / catch` 无法捕获异步回调内部抛出的异常！**
> 上面的 `try` 块仅仅包裹了“向宿主环境注册定时器”这一同步动作。注册瞬间完成，外层 `try / catch` 立刻从调用栈退出。100 毫秒后，回调函数由 Event Loop 作为全新任务推入空调用栈执行，此时早已不在原来的 `try` 保护范围内，导致程序直接因 `Uncaught Error` 崩溃！
>
> **正确避坑方式**：在纯回调时代，必须把 `try / catch` 写进**回调函数内部**；而在现代 JS 中（第 16 课），则统一使用 `Promise.catch()` 或在 `async` 函数中配合 `try { await ... } catch (err)` 来捕获异步异常。

除了日常防崩溃，理解 `try / catch` 的跳转特性也是读懂商业混淆代码与前端风控逻辑的必修课：

> [!TIP]
> **逆向视角衔接 #2：`try / catch` 在混淆脚本与反调试中的常见套路**
> 阅读经过商用保护器混淆的前端 JS 时，你会发现代码里遍布看似莫名其妙的 `try / catch`，它们通常承担三种逆向相关意图：
> 1. **环境检测（Anti-Automation）**：故意访问浏览器特有对象（如 `window.chrome` 或特定 DOM 原型），若在 Node.js 等补环境脚本中触发异常，就进入 `catch` 分支偷偷改变加密盐值（返回假签名，让你误以为代码正常跑完了）。
> 2. **控制流平坦化 / 异常跳转**：把正常的 `if/else` 替换成 `throw key`，把真正的核心算法藏进 `catch (key)` 块里，干扰静态阅读。
> 3. **DevTools 异常断点技巧**：在 Chrome DevTools 的 `Sources` 面板右上角，有两个极其好用的图标开关——**Pause on uncaught exceptions**（仅在未捕获异常处暂停）和 **Pause on caught exceptions**（连被 `try/catch` 吞掉的异常也强制暂停）。如果你怀疑某段脚本在 `catch` 里悄悄吞掉了环境报错，勾选后者就能瞬间抓现行！

---

## 三、综合实战：网页计算器（Calculator Program）与 `eval()` 的安全深度剖析

本课最后一个重头戏（`07:54:06`）是把 HTML 布局、CSS Grid、点击事件和刚刚学到的 `try / catch` 异常处理串联起来，亲手做一个桌面级手感的网页计算器。

### 1. 原课核心交互架构与 `eval()` 的隐藏风险

计算器界面的交互逻辑非常简单，只由三个核心函数驱动：
1. `appendToDisplay(input)`：点击数字或运算符按钮时，把对应字符拼接到只读输入框 `#display` 末尾。
2. `clearDisplay()`：点击 `C` 按钮时，把 `#display.value` 清空为空字符串 `""`。
3. `calculate()`：点击 `=` 按钮时，对 `#display.value` 里的算式求值；如果用户乱按出 `7 + *` 这种非法表达式，则由 `try / catch` 兜底在屏幕上显示 `"Error"`，避免脚本报红中断。

在 Bro Code 原课的入门演示中，`calculate()` 为了用最少代码实现任意四则运算，使用了 JavaScript 内置函数 `eval()`：

```javascript
// 原课入门演示写法（仅限纯离线学习演示，生产环境严禁直接模仿！）
function calculate() {
    try {
        display.value = eval(display.value);
    } catch (error) {
        display.value = "Error";
    }
}
```

> [!WARNING]
> **高危安全警告：为什么真实项目与安全规范中严禁裸用 `eval()`？**
> `eval(str)` 并不是一个“数学计算器函数”，而是**完整的 JavaScript 代码编译器与执行器**！只要有任何不可信的字符串流进了 `eval()`（例如攻击者通过 F12 去掉 `<input readonly>` 属性、从 URL 参数预填公式，或通过第三方接口读取数据），`eval()` 就会以当前页面的全部权限直接执行任意 JavaScript 代码（典型的 **DOM 型 XSS / 任意代码执行风险**），进而读取页面状态、发起伪造请求甚至劫持当前会话。
>
> **安全铁律**：永远不要把用户输入交给 `eval()` 或 `new Function()`。遇到表达式求值需求，应当使用**严格字符白名单 + 专用表达式解析器**。

### 2. 完整可运行实战：防御加固版网页计算器（零 `eval()` 实现）

下面为你提供一份完整、零依赖、单文件可直接用浏览器双击打开的 `calculator.html`。它完整保留了原课的深色高对比 UI、CSS Grid 按键布局与 `try / catch` 报错体验，同时用约 60 行纯手写的**递归下降四则运算解析器（Recursive Descent Parser）**彻底替代了危险的 `eval()`——既能正确处理乘除优先、小数和括号，又能从根源拒绝一切非法代码注入！

将以下完整代码保存为 `calculator.html`，直接用 Chrome / Edge 打开即可体验：

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>安全版网页计算器（无 eval 实现）</title>
    <style>
        body {
            margin: 0;
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
            background-color: #f0f2f5;
            font-family: Arial, sans-serif;
        }
        #calculator {
            background-color: #222222;
            border-radius: 16px;
            max-width: 360px;
            width: 100%;
            overflow: hidden;
            box-shadow: 0 12px 30px rgba(0, 0, 0, 0.25);
        }
        #display {
            width: 100%;
            box-sizing: border-box;
            padding: 20px;
            font-size: 2.6rem;
            text-align: right;
            border: none;
            background-color: #333333;
            color: #ffffff;
        }
        #keys {
            display: grid;
            grid-template-columns: repeat(4, 1fr); /* 4 列等宽网格布局 */
            gap: 10px;
            padding: 20px;
        }
        button {
            height: 68px;
            border-radius: 50%;
            border: none;
            background-color: #4a4a4a;
            color: #ffffff;
            font-size: 1.8rem;
            font-weight: bold;
            cursor: pointer;
            transition: background-color 0.15s ease;
        }
        button:hover { background-color: #626262; }
        button:active { background-color: #7c7c7c; }
        .operator-btn { background-color: #ff9500; }
        .operator-btn:hover { background-color: #ffaa33; }
    </style>
</head>
<body>
    <div id="calculator">
        <!-- readonly 防止普通误输，但真正的安全边界必须在 JS 解析层把关 -->
        <input id="display" readonly placeholder="0">
        <div id="keys">
            <button onclick="appendToDisplay('+')" class="operator-btn">+</button>
            <button onclick="appendToDisplay('7')">7</button>
            <button onclick="appendToDisplay('8')">8</button>
            <button onclick="appendToDisplay('9')">9</button>

            <button onclick="appendToDisplay('-')" class="operator-btn">-</button>
            <button onclick="appendToDisplay('4')">4</button>
            <button onclick="appendToDisplay('5')">5</button>
            <button onclick="appendToDisplay('6')">6</button>

            <button onclick="appendToDisplay('*')" class="operator-btn">*</button>
            <button onclick="appendToDisplay('1')">1</button>
            <button onclick="appendToDisplay('2')">2</button>
            <button onclick="appendToDisplay('3')">3</button>

            <button onclick="appendToDisplay('/')" class="operator-btn">/</button>
            <button onclick="appendToDisplay('0')">0</button>
            <button onclick="appendToDisplay('.')">.</button>
            <button onclick="calculate()">=</button>

            <button onclick="clearDisplay()" class="operator-btn">C</button>
            <button onclick="appendToDisplay('(')" class="operator-btn">(</button>
            <button onclick="appendToDisplay(')')" class="operator-btn">)</button>
            <button onclick="deleteLast()" class="operator-btn">⌫</button>
        </div>
    </div>

    <script>
        const display = document.getElementById("display");

        // 1. 向显示屏追加按键字符（如果上次显示的是 Error，先自动清屏）
        function appendToDisplay(input) {
            if (display.value === "Error") {
                display.value = "";
            }
            display.value += input;
        }

        // 2. 清空显示屏
        function clearDisplay() {
            display.value = "";
        }

        // 3. 退格删除最后一个字符
        function deleteLast() {
            if (display.value === "Error") {
                display.value = "";
                return;
            }
            display.value = display.value.slice(0, -1);
        }

        // 4. 安全算术求值器（白名单校验 + 词法分析 + 递归下降解析，零 eval）
        function safeCalculate(expression) {
            // 第一道防线：去除空白并做严格字符白名单检查
            const cleaned = String(expression).replace(/\s+/g, "");
            if (!cleaned) {
                throw new Error("表达式为空");
            }
            if (!/^[0-9+\-*/().]+$/.test(cleaned)) {
                throw new Error("检测到非法字符，拒绝执行");
            }

            // 第二步：将字符串切分为数字与符号 Token 流
            const tokens = [];
            let i = 0;
            while (i < cleaned.length) {
                const ch = cleaned[i];
                if ((ch >= "0" && ch <= "9") || ch === ".") {
                    let numStr = "";
                    let dotCount = 0;
                    while (i < cleaned.length && ((cleaned[i] >= "0" && cleaned[i] <= "9") || cleaned[i] === ".")) {
                        if (cleaned[i] === ".") dotCount++;
                        if (dotCount > 1) throw new Error("数字包含多个小数点");
                        numStr += cleaned[i++];
                    }
                    if (numStr === ".") throw new Error("孤立的小数点");
                    tokens.push({ type: "NUM", value: parseFloat(numStr) });
                } else {
                    tokens.push({ type: "OP", value: ch });
                    i++;
                }
            }

            // 第三步：按运算符优先级递归下降求值（加减 < 乘除 < 括号/负号/数字）
            let pos = 0;
            const peek = () => tokens[pos];
            const consume = () => tokens[pos++];

            function parseExpression() {
                let left = parseTerm();
                while (peek() && (peek().value === "+" || peek().value === "-")) {
                    const op = consume().value;
                    const right = parseTerm();
                    left = op === "+" ? left + right : left - right;
                }
                return left;
            }

            function parseTerm() {
                let left = parseFactor();
                while (peek() && (peek().value === "*" || peek().value === "/")) {
                    const op = consume().value;
                    const right = parseFactor();
                    if (op === "/") {
                        if (right === 0) throw new Error("除数不能为 0");
                        left = left / right;
                    } else {
                        left = left * right;
                    }
                }
                return left;
            }

            function parseFactor() {
                const token = peek();
                if (!token) throw new Error("表达式不完整");
                // 支持一元负号（例如 -5 + 2）
                if (token.type === "OP" && token.value === "-") {
                    consume();
                    return -parseFactor();
                }
                // 支持括号优先级
                if (token.type === "OP" && token.value === "(") {
                    consume();
                    const val = parseExpression();
                    if (!peek() || peek().value !== ")") {
                        throw new Error("缺少匹配的右括号");
                    }
                    consume();
                    return val;
                }
                if (token.type === "NUM") {
                    return consume().value;
                }
                throw new Error(`意外的符号: ${token.value}`);
            }

            const result = parseExpression();
            if (pos < tokens.length) {
                throw new Error(`存在多余的未解析符号: ${tokens[pos].value}`);
            }
            // 处理 IEEE 754 浮点精度尾差（如 0.1 + 0.2 -> 0.3）
            return Number(result.toFixed(10));
        }

        // 5. 等号按钮入口：用 try / catch 统一兜底所有算式与除零错误
        function calculate() {
            try {
                display.value = safeCalculate(display.value);
            } catch (error) {
                // 在开发者控制台保留具体错误原因，界面给用户展示友好的 Error 提示
                console.warn("[Calculator Error]", error.message);
                display.value = "Error";
            }
        }
    </script>
</body>
</html>
```

在 Node.js v18 中对上述 `safeCalculate()` 进行边界与安全性测试的实测输出如下：

```text
"12 + 3.5 * 2"     => 19
"(10 - 4) / 2"     => 3
"-5 + 2 * (3 + 4)" => 9
"10 / 0"           => Error (除数不能为 0)
"alert(1)"         => Error (检测到非法字符，拒绝执行)
```

> [!TIP]
> **逆向视角衔接 #3：在浏览器逆向中遇到 `eval()` 与 `new Function()` 意味着什么？**
> 在正规业务代码里 `eval()` 是禁忌，但在**混淆/加壳 JavaScript** 中，`eval()` 和 `new Function()` 却是家常便饭：
> - 许多 JS 压缩壳（如经典的 Packer 混淆）会把核心代码编码成一大坨字符串，在运行瞬间调用 `eval(decodedSource)` 释放真身；
> - 还有一些反调试脚本会周期性地执行 `Function("debugger")()`，在 DevTools 的 `Sources` 面板中不断弹出名为 `VM123`、`VM124` 的**虚拟脚本标签页**。
> - **安全分析准则**：面对来历不明的混淆 JS，**绝对不要直接在宿主机 Node.js 或主力浏览器里运行 `eval()`**；应当优先采用离线静态 AST 还原工具分析，或在严格隔离的沙箱环境中对传入 `eval` 的参数先打印、不执行，把解密后的明文逻辑提取出来静态审计。

---

## 课后动手小练习

### 练习 1：预测异步执行顺序并用回调链修复

不运行代码，先在纸上写出下面这段脚本的准确输出顺序；然后将其改写为使用回调函数，确保严格按 **步骤 1 → 步骤 2 → 步骤 3** 的顺序输出：

```javascript
console.log("步骤 0：脚本启动");

setTimeout(() => {
    console.log("步骤 1：请求用户配置（耗时 200ms）");
}, 200);

setTimeout(() => {
    console.log("步骤 2：根据配置拉取权限表（耗时 50ms）");
}, 50);

console.log("步骤 3：渲染控制台菜单");
```

<details><summary>点击查看参考答案与解析</summary>

**1. 原始代码实际输出顺序**：

```text
步骤 0：脚本启动
步骤 3：渲染控制台菜单
步骤 2：根据配置拉取权限表（耗时 50ms）
步骤 1：请求用户配置（耗时 200ms）
```

**原理解析**：同步代码（步骤 0 和步骤 3）最先在 Call Stack 中执行完毕；两个 `setTimeout` 交由定时器模块异步计时，50ms 的任务先到期进入回调队列，200ms 的任务最后才执行。

**2. 回调链修复版本（Node.js 可直接运行）**：

```javascript
console.log("步骤 0：脚本启动");

function loadUserConfig(nextStep) {
    setTimeout(() => {
        console.log("步骤 1：请求用户配置（耗时 200ms）");
        nextStep();
    }, 200);
}

function loadPermissions(nextStep) {
    setTimeout(() => {
        console.log("步骤 2：根据配置拉取权限表（耗时 50ms）");
        nextStep();
    }, 50);
}

function renderMenu() {
    console.log("步骤 3：渲染控制台菜单");
}

// 通过回调链串联执行顺序
loadUserConfig(() => {
    loadPermissions(() => {
        renderMenu();
    });
});
```

</details>

---

### 练习 2：修复失效的异步 `try / catch` 并校验 JSON 字段

下面这段代码试图在异步读取配置后解析 JSON，并检查其中是否包含 `token` 字段，但实际运行时外层 `catch` 根本没捕获到错误，导致进程直接崩溃。请找出问题并写出正确的修复代码：

```javascript
// 模拟一段缺少 token 字段或格式损坏的响应
const rawResponse = '{"user": "alice", broken}';

try {
    setTimeout(() => {
        const data = JSON.parse(rawResponse);
        if (!data.token) {
            throw new Error("响应中缺少必填字段 token");
        }
        console.log("拿到令牌:", data.token);
    }, 100);
} catch (error) {
    console.error("捕获失败:", error.message);
}
```

<details><summary>点击查看参考答案与解析</summary>

**问题定位**：`try / catch` 写在了 `setTimeout` 外面，注册完定时器后 `try` 块就已经退出栈帧。100ms 后回调执行 `JSON.parse()` 抛出 `SyntaxError` 时，没有任何异常处理块包裹它，触发未捕获异常崩溃。

**正确修复代码**：把 `try / catch / finally` 放进异步回调函数内部，同时兼容“格式非法（`SyntaxError`）”和“业务缺字段（自定义 `Error`）”两种情况：

```javascript
function parseAsyncResponse(rawText) {
    setTimeout(() => {
        try {
            const data = JSON.parse(rawText);
            if (!data.token) {
                throw new Error("响应中缺少必填字段 token");
            }
            console.log("拿到令牌:", data.token);
        } catch (error) {
            console.error(`[解析异常] ${error.name}: ${error.message}`);
        } finally {
            console.log("本次异步响应校验结束");
        }
    }, 100);
}

// 测试用例 1：JSON 语法损坏
parseAsyncResponse('{"user": "alice", broken}');
// 测试用例 2：语法合法但缺少 token 字段
parseAsyncResponse('{"user": "alice"}');
// 测试用例 3：正常响应
parseAsyncResponse('{"user": "alice", "token": "demo_ok_123"}');
```

</details>

---

### 练习 3：安全与逆向思考题——如何安全审计带 `eval()` 的未知脚本？

假设你在做本地 Web 安全学习时，拿到了一个包含 `eval(obfuscatedString)` 的教学混淆脚本样本。
1. 为什么**不应该**直接在自己的宿主机终端运行 `node sample.js` 来查看结果？
2. 如果只是想看清 `obfuscatedString` 还原后的明文代码而不真正执行它，最简单的静态安全思路是什么？

<details><summary>点击查看参考答案与解析</summary>

1. **为什么不能在宿主机直接执行 `node sample.js`**：
   Node.js 运行时拥有宿主机当前用户的完整文件系统读写、环境变量读取与子进程执行权限（`fs`、`process.env`、`child_process`）。如果未知混淆字符串里隐藏了恶意逻辑，直接 `eval()` 会瞬间在你的真机上执行，造成敏感凭证泄露或文件被破坏。

2. **安全提取明文的入门思路**：
   - **方法 A（隔离环境替换拦截）**：在严格断网的虚拟机 / 隔离容器内，将脚本最外层的 `eval(...)` 替换为 `console.log(...)`（注意：仅当外层是纯解码表达式且未混杂其他恶意副作用时，并在隔离环境中操作），直接打印出解码后的源码字符串供静态阅读。
   - **方法 B（纯静态 AST 反混淆）**：利用 Babel / Acorn 等 JavaScript 语法树解析器，在不执行任何代码的前提下，通过静态折叠常量字符串和还原数组查表来恢复明文——这正是后续 **W.4 混淆 JS 拆解专题**将系统学习的专业方法。

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[闭包（Closures）、setTimeout 与 ES6 模块化](./12-closures-timers-and-modules.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[DOM 树、元素选择器、节点遍历与动态修改 HTML](./14-dom-tree-selectors-and-manipulation.md)

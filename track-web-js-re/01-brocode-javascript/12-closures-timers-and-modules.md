# 第 12 课：闭包（Closures）、setTimeout 与 ES6 模块化（Closures, Timers & ES6 Modules）

> 📍 **当前位置**：[首页](../../README.md) › [🧭 通关向导](../../LEARNING-PATH.md) › [补充支线](../README.md) › [W.1 JavaScript 核心基础（语法 / DOM / 异步）](./README.md) › 第 12 / 16 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [补充支线：Web / JavaScript 逆向方向](../README.md) |
> | **所属课程** | [W.1 JavaScript 核心基础（语法 / DOM / 异步）— Bro Code JS](./README.md)（第 12 / 16 课） |
> | **原视频 / 课程直达链接** | [YouTube 原视频直达（从 06:48:09 开始）](https://www.youtube.com/watch?v=lfmg-EJ8gm4&t=24489s) |
> | **时长 / 章节范围** | `06:48:09–07:40:17`（约 52 分钟，涵盖闭包、定时器、数字时钟与秒表实战及 ES6 模块化共 5 个小节） |
> | **前置知识** | 第 5 课（函数与变量作用域）、第 7–8 课（回调函数与箭头函数）、第 11 课（`Date` 对象与毫秒时间戳） |
> | **资料溯源与严谨度标注** | 基于 Bro Code《JavaScript Full Course for free》原视频元数据、公开章节时间戳与对应核心 JS / Web 逆向技术原理编写；所有 JavaScript 与 ES6 模块（`.mjs`）示例代码均在 Linux 环境下使用 Node.js v18.19.1 实测运行通过并附真实输出；逆向视角章节（闭包封装签名盐值、定时器反调试机制原理、ES6 模块到打包产物的映射）均使用本地无害教学示例，原视频完整 HTML/CSS 逐帧演示请对照上方直达链接。 |

**本课涵盖的 Bro Code JS 原视频精确时间戳小节列表**：
- `06:48:09` — `Closures 🔒`（闭包核心原理、私有变量封装：`createCounter` 计数器与 `createGame` 积分器）
- `06:59:07` — `setTimeout() ⏰`（延时回调、`clearTimeout()` 取消调度与传参方式）
- `07:05:20` — `⭐ Digital Clock program 🕐`（数字时钟实战：`setInterval` 周期刷新、12/24 小时制转换与 `padStart` 补零）
- `07:16:07` — `⭐ Stopwatch program ⏱`（秒表实战：基于 `Date.now()` 时间戳差值的无漂移计时状态机）
- `07:34:12` — `ES6 Modules 🚢`（`export` / `import` 命名导出与默认导出、模块作用域隔离与运行环境要求）

---

## 本节学习目标

完成本课学习并独立复现所有代码后，你应当能够做到以下 4 点：

1. **吃透闭包（Closure）的底层机制与安全封装价值**：能清晰解释为什么外层函数已经返回、内层函数仍能持续读写外层局部变量，并理解前端打包代码如何利用闭包与 IIFE 隐藏敏感状态（如签名盐值或序列号），以及在 Chrome DevTools 中如何通过 `Scope` 面板观测闭包变量。
2. **正确驾驭 `setTimeout` 与 `setInterval` 定时器**：区分传递函数引用与立即调用的区别，会使用 `clearTimeout` / `clearInterval` 释放定时器句柄，并能彻底解决经典的 `for (var i = ...)` 异步闭包共享陷阱。
3. **掌握“时间戳校准”计时思想与状态机设计**：看懂数字时钟的格式化补零逻辑，理解为何高精度秒表必须用 `Date.now() - startTime` 计算耗时而非依赖定时器回调次数累加，避免定时器漂移（Timer Drift）。
4. **熟练使用 ES6 模块化组织代码并建立逆向映射**：掌握命名导出、默认导出与命名空间导入的语法，避开浏览器 `file://` CORS 限制与只读绑定坑点，并理解现代打包工具（Webpack / Vite）如何把 ES6 模块转换为闭包模块加载器。

---

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **Closure** | 闭包 | 内层函数与其词法环境中所捕获的外层变量的组合体，使外层局部变量在函数返回后仍持久存活 |
| **Lexical Scope** | 词法作用域 | 变量可见性在代码书写（编译/解析）阶段就已静态决定，内层函数天然可访问外层函数作用域 |
| **Private State** | 私有状态 | 被包裹在闭包内部、无法通过对象属性（如 `obj.count`）从外部直接篡改的受保护变量 |
| **IIFE** | 立即调用函数表达式 | 形如 `(() => { ... })()` 的匿名自执行函数，常用来制造独立私有闭包作用域，防止污染全局 `window` |
| **`setTimeout` / `clearTimeout`** | 一次性延时定时器 / 取消器 | 预约在至少指定毫秒后执行一次回调函数，返回整数/对象句柄供提前取消 |
| **`setInterval` / `clearInterval`** | 周期定时器 / 停止器 | 按固定时间间隔反复调度回调函数执行，不用时必须显式清除以防内存泄漏 |
| **Timer Drift** | 定时器漂移 | 因主线程繁忙或浏览器后台节流，定时器的实际触发间隔往往晚于设定值，直接累加次数会产生误差 |
| **Callback Queue** | 回调队列 | 定时器到期后并不会粗暴打断当前正在执行的同步代码，而是先排队等待调用栈清空后再执行 |
| **ES6 Module (ESM)** | ES6 模块 | JavaScript 语言原生的模块化标准，使用 `export` 与 `import` 在文件之间按需共享代码与变量 |
| **Named Export** | 命名导出 | 使用 `export const/function` 导出，一个模块可有多个命名导出，导入时必须用 `{ 相同名称 }` 匹配 |
| **Default Export** | 默认导出 | 使用 `export default` 导出，每个模块最多一个，导入时可自由命名且无需大括号 |
| **Live Binding** | 只读实时绑定 | ESM 导入的变量与导出模块保持动态引用关系（导出端修改时导入端可见），但导入端禁止直接重新赋值 |

---

## 一、闭包（Closures）：JavaScript 隐藏私有状态的核心机制（06:48:09）

在 JavaScript 的日常开发与前端逆向分析中，**闭包（Closure）** 绝对是排名前三的核心概念。用一句话精准定义：**闭包是指一个定义在另一个函数内部的函数，这个内部函数保留了对外层函数词法作用域（Lexical Scope）中变量的访问权限——即便外层函数早已执行完毕并从调用栈弹出。**

### 1.1 为什么既不能用全局变量，也不能用普通局部变量？

设想我们要写一个计数器或游戏积分器：
- **如果把 `count` 放在全局作用域**：页面上任何脚本（或者用户在控制台随手敲一行 `count = 999999`）都能直接篡改它，毫无安全性可言。
- **如果把 `let count = 0` 放在普通函数 `increment()` 内部**：每次调用 `increment()` 都会重新把 `count` 初始化为 `0`，根本记不住上一次的状态。

闭包完美解决了这个两难问题：**外层工厂函数 `createCounter()` 只执行一次，在堆内存中创建一份私有的闭包环境保存 `count`；它把能够操作 `count` 的内层方法打包成对象返回给外部。外部只能通过公开方法间接操作，完全触碰不到 `count` 本身！**

下面用 Mermaid 图直观展示 `createCounter()` 返回后内存中的作用域链关系：

```mermaid
flowchart TD
    G["全局作用域 Global Scope: 变量 counter"] --> OBJ["返回的方法对象: increment 与 getCount"]
    OBJ --> F1["内层函数 increment()"]
    OBJ --> F2["内层函数 getCount()"]
    F1 --> ENV["堆中保留的闭包环境 Closure Scope: count = 0"]
    F2 --> ENV
    OUT["createCounter() 执行栈帧 已弹出销毁"] -.->|"创建并交接给内层函数引用"| ENV
```

下面通过 Bro Code 原课的三个递进案例（`outer/inner`、`createCounter` 与 `createGame`）亲手验证闭包的状态持久化与私有隔离特性：

```javascript
// 文件名：closures_demo.js
// 运行方式：node closures_demo.js

// ===== 示例 1：最简词法作用域与内层函数 =====
function outer() {
    const message = "Hello from lexical scope";

    function inner() {
        // 内层函数直接读取外层作用域中的常量 message
        console.log("inner 访问外层变量:", message);
    }

    inner();
}
outer();

// ===== 示例 2：使用闭包封装私有计数器 =====
function createCounter() {
    let count = 0; // 私有状态：外部代码无法直接读取或改写

    function increment() {
        count++;
        console.log(`当前计数已递增为: ${count}`);
    }

    function getCount() {
        return count;
    }

    // 只向外暴露受控接口（对象属性简写语法）
    return { increment, getCount };
}

const counter = createCounter();
counter.increment();
counter.increment();
counter.increment();
console.log("通过公开方法读取 count:", counter.getCount());
console.log("试图直接读取 counter.count:", counter.count); // undefined！

// ===== 示例 3：使用闭包维护游戏积分状态 =====
function createGame() {
    let score = 0;

    function increaseScore(points) {
        score += points;
        console.log(`+${points} pts`);
    }

    function decreaseScore(points) {
        score -= points;
        console.log(`-${points} pts`);
    }

    function getScore() {
        return score;
    }

    return { increaseScore, decreaseScore, getScore };
}

const game = createGame();
game.increaseScore(5);
game.increaseScore(6);
game.decreaseScore(3);
console.log(`最终得分: ${game.getScore()} pts`);
```

实测输出：

```text
inner 访问外层变量: Hello from lexical scope
当前计数已递增为: 1
当前计数已递增为: 2
当前计数已递增为: 3
通过公开方法读取 count: 3
试图直接读取 counter.count: undefined
+5 pts
+6 pts
-3 pts
最终得分: 8 pts
```

### 1.2 逆向视角实战演示：前端如何用“IIFE + 闭包”隐藏签名盐值？

在真实 Web 前端安全设计与逆向分析中，开发者绝不会把签名盐值直接挂成 `window.SALT = "..."`，而是普遍使用 **IIFE（立即调用函数表达式）+ 闭包** 把敏感常量与自增序列号锁在私有作用域里，只暴露一个 `sign()` 方法。来看下面这段本地无害教学示例：

```javascript
// 文件名：closure_signer_demo.js
// 运行方式：node closure_signer_demo.js

const ApiClient = (() => {
    // 私有盐值与序列号：被封锁在 IIFE 的闭包环境中，不会出现在 window 或 ApiClient 属性上
    const _internalSalt = "DEMO_LOCAL_SALT_2026";
    let _seq = 0;

    // 私有校验和函数（仅做教学演示用的简单多项式哈希）
    function _simpleChecksum(input) {
        let hash = 0;
        for (let i = 0; i < input.length; i++) {
            hash = (hash * 31 + input.charCodeAt(i)) >>> 0; // 无符号右移确保 32 位非负整数
        }
        return hash.toString(16).padStart(8, "0");
    }

    return {
        sign(payload) {
            _seq += 1;
            const raw = `${payload}|seq=${_seq}|${_internalSalt}`;
            return { seq: _seq, sig: _simpleChecksum(raw) };
        },
    };
})();

console.log("第 1 次签名:", ApiClient.sign("uid=1001"));
console.log("第 2 次签名:", ApiClient.sign("uid=1001"));
console.log("外部尝试直接访问 _internalSalt:", ApiClient._internalSalt);
```

实测输出：

```text
第 1 次签名: { seq: 1, sig: '30c26eb3' }
第 2 次签名: { seq: 2, sig: 'b7482952' }
外部尝试直接访问 _internalSalt: undefined
```

> [!TIP]
> **逆向视角衔接：在 Chrome DevTools 中如何“透视”闭包内部变量？**
> 尽管普通 JavaScript 代码无法从外部读取 `ApiClient._internalSalt`，但浏览器调试引擎对闭包一览无余！在后续的 W.2 Chrome DevTools 课程中，你会用到两种标准观测方法：
> 1. **断点观测 `Scope` 面板**：在 `sign(payload)` 函数内部打上断点，触发一次请求使程序暂停，展开右侧的 **Scope → Closure** 折叠项，就能清清楚楚地看到 `_internalSalt`、`_seq` 和 `_simpleChecksum` 的当前值。
> 2. **控制台查看 `[[Scopes]]`**：在浏览器 DevTools Console 输入 `console.dir(ApiClient.sign)`，展开函数对象内部的 `[[Scopes]]` 隐藏属性，同样可以直接展开查看其捕获的 `Closure` 字典（仅限浏览器 DevTools 调试界面，普通 JS 无法通过代码读取 `[[Scopes]]`）。

---

## 二、`setTimeout()` 与 `clearTimeout()`：延时调度机制（06:59:07）

`setTimeout(callback, delayMs, ...args)` 允许我们安排一个回调函数在**至少经过 `delayMs` 毫秒后**执行一次，并返回一个定时器标识符（浏览器中为正整数 ID，Node.js 中为 `Timeout` 对象）。如果任务还没来得及触发就想反悔，只要把该标识符交给 `clearTimeout(timerId)` 即可彻底取消调度。

需要特别建立一条底层认知：**JavaScript 主线程是单线程的**。`setTimeout` 并不是让程序“停在原地干等”，而是把定时任务登记给宿主环境（浏览器 Web API 或 Node.js libuv），当前同步代码会立刻继续往下跑；等同步调用栈全部清空且延时到期后，事件循环（Event Loop）才会把回调函数从回调队列（Callback Queue）取出来执行。

```javascript
// 文件名：settimeout_demo.js
// 运行方式：node settimeout_demo.js

console.log("[0ms] 同步代码开始");

// 1. 注册一个延时任务并立即用 clearTimeout 取消
const cancelledTimer = setTimeout(() => {
    console.log("这条日志永远不会打印，因为已被 clearTimeout 取消");
}, 20);
clearTimeout(cancelledTimer);
console.log("[0ms] 已取消 cancelledTimer");

// 2. 通过第 3 个及以后的参数向回调函数传参（比包一层匿名函数更简洁）
setTimeout((user) => {
    console.log(`[延时回调] Hello, ${user}!`);
}, 30, "Analyst");

// 3. 经典对比：for 循环中的 var 共享陷阱 vs let 块级作用域
for (var i = 0; i < 3; i++) {
    setTimeout(() => console.log("var 陷阱输出:", i), 40);
}
for (let j = 0; j < 3; j++) {
    setTimeout(() => console.log("let 块级作用域输出:", j), 60);
}

console.log("[0ms] 同步代码结束（注意：会先于所有 setTimeout 回调输出！）");
```

实测输出：

```text
[0ms] 同步代码开始
[0ms] 已取消 cancelledTimer
[0ms] 同步代码结束（注意：会先于所有 setTimeout 回调输出！）
[延时回调] Hello, Analyst!
var 陷阱输出: 3
var 陷阱输出: 3
var 陷阱输出: 3
let 块级作用域输出: 0
let 块级作用域输出: 1
let 块级作用域输出: 2
```

> [!WARNING]
> **常见坑点与避坑指南：`setTimeout` 的两大高频失误**
> 1. **误加圆括号导致立即执行**：写 `setTimeout(sayHello(), 3000)` 是大错特错的！加上 `()` 会立刻调用 `sayHello` 并把它的返回值（通常是 `undefined`）交给 `setTimeout`。正确写法是传函数引用 `setTimeout(sayHello, 3000)` 或箭头函数 `setTimeout(() => sayHello("Bob"), 3000)`。
> 2. **`var` + 异步闭包共享同一变量**：上面代码中 `for (var i = 0; i < 3; i++)` 因为 `var` 没有块级作用域，3 个回调函数闭包捕获的是**同一个**外层 `i`。当 40ms 后回调执行时，循环早已跑完，`i` 已经变成 `3`，所以全部输出 `3`！改用 `let` 后，每次循环迭代都会创建独立的词法环境副本，从而正确输出 `0, 1, 2`。

---

## 三、定时器双项目拆解：数字时钟与秒表（07:05:20 – 07:34:12）

Bro Code 用两个非常经典的实战项目串起了 `Date`、`setInterval`、`clearInterval` 与状态管理。为了方便你在终端和浏览器双向复现，我们把核心逻辑从 DOM 操作中抽离出来讲透。

### 3.1 数字时钟（Digital Clock，07:05:20）：补零与 12/24 小时制

数字时钟的核心循环很简单：用 `setInterval(updateClock, 1000)` 每秒刷新一次，读取当前时间并用 `String(n).padStart(2, "0")` 把单位数（如 `5`）补齐为两位（`"05"`）。唯一的细节陷阱是 **12 小时制里的 0 点和 12 点转换**：
- 下午判断：`const meridiem = hours >= 12 ? "PM" : "AM"`；
- 小时换算：`hours = hours % 12 || 12`（非常精妙：`0 % 12` 为 `0` 属于假值，触发 `|| 12` 得到 `12 AM`；`12 % 12` 为 `0`，同样得到 `12 PM`；`14 % 12` 得到 `2 PM`）。

```javascript
// 文件名：digital_clock_core.js
// 运行方式：node digital_clock_core.js

function formatDigitalClock(dateObj, use12Hour = true) {
    // 教学演示使用 UTC 分量保证跨时区输出一致；浏览器本地时钟请改用 getHours/getMinutes/getSeconds
    let hours = dateObj.getUTCHours();
    const minutes = String(dateObj.getUTCMinutes()).padStart(2, "0");
    const seconds = String(dateObj.getUTCSeconds()).padStart(2, "0");

    if (!use12Hour) {
        return `${String(hours).padStart(2, "0")}:${minutes}:${seconds}`;
    }

    const meridiem = hours >= 12 ? "PM" : "AM";
    hours = hours % 12 || 12; // 巧妙处理 0 点（12 AM）与 12 点（12 PM）
    return `${String(hours).padStart(2, "0")}:${minutes}:${seconds} ${meridiem}`;
}

const sampleAfternoon = new Date("2026-06-01T14:05:09Z");
const sampleMidnight = new Date("2026-06-01T00:08:03Z");

console.log("12小时制 (14:05:09 UTC):", formatDigitalClock(sampleAfternoon, true));
console.log("24小时制 (14:05:09 UTC):", formatDigitalClock(sampleAfternoon, false));
console.log("12小时制 (00:08:03 UTC):", formatDigitalClock(sampleMidnight, true));
```

实测输出：

```text
12小时制 (14:05:09 UTC): 02:05:09 PM
24小时制 (14:05:09 UTC): 14:05:09
12小时制 (00:08:03 UTC): 12:08:03 AM
```

在浏览器页面中，只需将该格式化函数绑定到 DOM 元素并启动 `setInterval`，即可实现每秒自动刷新的数字时钟：

```javascript
// 浏览器端 DOM 挂载示例（需配合 <div id="clock"></div> 使用）
function updateClock() {
    document.getElementById("clock").textContent = formatDigitalClock(new Date(), true);
}
updateClock(); // 先立刻渲染一次，避免页面刚打开空白 1 秒
setInterval(updateClock, 1000);
```

### 3.2 秒表（Stopwatch，07:16:07）：无漂移计时架构与状态机

写秒表时，新手最常犯的错误是 `setInterval(() => { elapsedTime += 10; }, 10)`。这样做存在致命缺陷——**定时器漂移（Timer Drift）**：一旦页面卡顿、切换后台标签页（现代浏览器会把后台标签页的定时器降频到 1000ms 一次！）或弹出系统弹窗，`+= 10` 的方式就会严重跑慢。

Bro Code 演示了工业界标准的**时间戳锚点差值法**：
1. **启动/续跑（`start`）**：如果当前未运行，则令 `startTime = Date.now() - elapsedTime`（倒推等效起跑时间点，无缝衔接上次暂停前的累计时长！），然后开启 `setInterval(update, 10)` 仅负责**刷新显示**；
2. **刷新（`update`）**：每次重新计算 `elapsedTime = Date.now() - startTime`，再通过整除与取模拆分为 `时:分:秒:厘秒（百分之一秒）`；
3. **暂停（`stop`）**：先 `clearInterval(timer)`，再定格 `elapsedTime = Date.now() - startTime`，置 `isRunning = false`；
4. **重置（`reset`）**：清除定时器，将 `startTime`、`elapsedTime` 归零，置 `isRunning = false`。

用 Mermaid 状态图可以清晰刻画秒表的 3 种状态与转换条件：

```mermaid
stateDiagram-v2
    state "空闲态 Idle" as Idle
    state "运行态 Running" as Running
    state "暂停态 Paused" as Paused

    [*] --> Idle
    Idle --> Running : start 记录起跑锚点
    Running --> Paused : stop 冻结累计耗时
    Paused --> Running : start 倒推锚点断点续跑
    Running --> Idle : reset 清零并停表
    Paused --> Idle : reset 清零归位
```

将毫秒耗时拆解为 `HH:MM:SS:CC` 的核心换算代码如下（Node.js 实测验证）：

```javascript
// 文件名：stopwatch_format.js
// 运行方式：node stopwatch_format.js

function formatElapsed(elapsedMs) {
    // 1 小时 = 3,600,000 ms；1 分钟 = 60,000 ms；1 秒 = 1,000 ms；1 厘秒 = 10 ms
    const hours = Math.floor(elapsedMs / (1000 * 60 * 60));
    const minutes = Math.floor((elapsedMs / (1000 * 60)) % 60);
    const seconds = Math.floor((elapsedMs / 1000) % 60);
    const centiseconds = Math.floor((elapsedMs % 1000) / 10);

    return [hours, minutes, seconds, centiseconds]
        .map(unit => String(unit).padStart(2, "0"))
        .join(":");
}

// 1 小时 (3600000) + 2 分钟 (120000) + 3 秒 (3000) + 450 毫秒 = 3723450 ms
console.log("3723450 ms ->", formatElapsed(3723450));
```

实测输出：

```text
3723450 ms -> 01:02:03:45
```

配合 `setInterval()` 与 `clearInterval()` 管理周期定时器的完整秒表控制器代码如下（忠实对应原视频 `start` / `stop` / `reset` / `update` 结构，可直接用 Node.js 运行验证）：

```javascript
// 文件名：stopwatch_controller.js
// 运行方式：node stopwatch_controller.js（浏览器中只需在 update/reset 中同步更新 DOM display.textContent）

function formatElapsed(elapsedMs) {
    const hours = Math.floor(elapsedMs / (1000 * 60 * 60));
    const minutes = Math.floor((elapsedMs / (1000 * 60)) % 60);
    const seconds = Math.floor((elapsedMs / 1000) % 60);
    const centiseconds = Math.floor((elapsedMs % 1000) / 10);
    return [hours, minutes, seconds, centiseconds]
        .map(unit => String(unit).padStart(2, "0"))
        .join(":");
}

let timer = null;
let startTime = 0;
let elapsedTime = 0;
let isRunning = false;

function update() {
    elapsedTime = Date.now() - startTime;
    // 浏览器页面中对应：display.textContent = formatElapsed(elapsedTime);
}

function start() {
    if (!isRunning) { // 防重入守卫：避免重复点击 start 创建多个失控的周期定时器
        startTime = Date.now() - elapsedTime;
        timer = setInterval(update, 10);
        isRunning = true;
    }
}

function stop() {
    if (isRunning) {
        clearInterval(timer); // 显式释放定时器句柄，停止周期回调并防止内存泄漏
        timer = null;
        elapsedTime = Date.now() - startTime;
        isRunning = false;
    }
}

function reset() {
    clearInterval(timer); // 无论处于运行态还是暂停态，重置前都先确保清除定时器句柄
    timer = null;
    startTime = 0;
    elapsedTime = 0;
    isRunning = false;
    // 浏览器页面中对应：display.textContent = "00:00:00:00";
}

// 验证完整生命周期：启动（含重复启动保护） -> 运行约 120ms 后暂停 -> 重置归零
start();
start(); // 第 2 次调用会被 !isRunning 拦截，不会泄漏多余定时器
setTimeout(() => {
    stop();
    console.log("暂停时读数 (约 0.12s):", formatElapsed(elapsedTime));
    reset();
    console.log("重置后读数:", formatElapsed(elapsedTime));
}, 120);
```

实测输出（因系统定时器调度存在毫秒级抖动，暂停时厘秒尾数可能略有差异；脚本运行完毕后立即正常退出，也反向验证了 `clearInterval(timer)` 已成功释放周期句柄）：

```text
暂停时读数 (约 0.12s): 00:00:00:12
重置后读数: 00:00:00:00
```

> [!TIP]
> **逆向视角衔接：前端定时器与反调试循环机制分析**
> 许多前端加固脚本会借助本节学到的 `setInterval` 或递归 `setTimeout`，每隔 500ms～2000ms 周期性触发 `debugger` 语句或检查 `Date.now()` 执行耗时差，一旦发现开发者工具打开就不断中断执行流干扰分析。
> 理解定时器的工作原理后，在进行**授权靶场调试或蓝队恶意脚本分析**时，你可以：
> 1. 在 Chrome DevTools `Sources` 面板中看到某行反复停住的 `debugger` 时，右键该行号选择 **Never pause here（永不在此处暂停）**，直接平滑跳过干扰；
> 2. 查看右侧 **Call Stack（调用栈）** 与异步堆栈（`setInterval` / `setTimeout` 注册点），溯源是谁注册了定时检测器，从而理清整套防护逻辑的架构，而不是盲目单步死磕。

---

## 四、ES6 模块化（ES6 Modules：`export` 与 `import`）（07:34:12）

当一个前端项目从几十行增长到几万行，把所有变量和函数全堆在一个 `.js` 文件里很快就会陷入命名冲突与维护灾难。**ES6 模块（ECMAScript Modules，简称 ESM）** 允许我们把独立功能拆分到不同文件中，通过 `export` 对外暴露接口，通过 `import` 按需引入。

ES6 模块提供两种导出方式，可以混用：
- **命名导出（Named Export）**：`export const PI = ...`、`export function getArea() ...`。一个文件可以有任意多个，导入时必须使用 `{ 名称 }` 精确匹配（可用 `as` 改别名）；
- **默认导出（Default Export）**：`export default ...`。一个文件最多只能有一个，导入时不加花括号且可任意命名。

下面创建两个模块文件并在 Node.js 中直接运行（Node.js 中使用 `.mjs` 扩展名，或在 `package.json` 中设置 `"type": "module"` 即可原生启用 ES6 模块）：

```javascript
// 文件名：mathUtil.mjs
// 导出数学常量、几何计算函数（命名导出）与格式化工具（默认导出）

export const PI = 3.14159;

export function getCircumference(radius) {
    return 2 * PI * radius;
}

export function getArea(radius) {
    return PI * radius * radius;
}

export function getVolume(radius) {
    return (4 / 3) * PI * Math.pow(radius, 3);
}

// 默认导出：每个模块最多只能有一个 export default
export default function formatUnit(value, unit) {
    return `${value.toFixed(2)} ${unit}`;
}
```

```javascript
// 文件名：app.mjs
// 运行方式：node app.mjs
// 混合导入默认导出与命名导出（注意相对路径必须带文件扩展名 .mjs / .js）

import formatUnit, { PI, getCircumference, getArea, getVolume } from "./mathUtil.mjs";

const r = 10;
console.log("PI =", PI);
console.log("圆周长:", formatUnit(getCircumference(r), "cm"));
console.log("圆面积:", formatUnit(getArea(r), "cm^2"));
console.log("球体积:", formatUnit(getVolume(r), "cm^3"));
```

在终端执行 `node app.mjs`，实测输出如下：

```text
PI = 3.14159
圆周长: 62.83 cm
圆面积: 314.16 cm^2
球体积: 4188.79 cm^3
```

当一个模块导出项较多、或希望避免与当前文件的局部标识符冲突时，还可以使用**命名空间导入（Namespace Import）**语法 `import * as 别名 from "..."`，将目标模块的全部导出统一挂载到一个只读的模块命名空间对象上（原模块的 `export default` 会挂载在该对象的 `.default` 属性上）：

```javascript
// 文件名：app_namespace.mjs
// 运行方式：node app_namespace.mjs
import * as MathUtil from "./mathUtil.mjs";

console.log("命名空间读取常量 PI:", MathUtil.PI);
console.log("命名空间调用命名导出:", MathUtil.getArea(10).toFixed(2));
console.log("命名空间调用默认导出:", MathUtil.default(MathUtil.getCircumference(10), "cm"));
```

实测输出：

```text
命名空间读取常量 PI: 3.14159
命名空间调用命名导出: 314.16
命名空间调用默认导出: 62.83 cm
```

如果想在浏览器 HTML 中加载 ES6 模块，必须在 `<script>` 标签上显式声明 `type="module"`：

```html
<!-- index.html -->
<script type="module" src="./app.js"></script>
```

> [!WARNING]
> **常见坑点与避坑指南：ES6 模块的 3 个初学者必踩雷区**
> 1. **双击打开 `file://` 触发 CORS 报错**：浏览器出于同源安全策略，禁止通过本地文件协议（`file:///...`）加载 `<script type="module">`，会直接报 `Access to script at 'file://...' has been blocked by CORS policy`。解决方法是在项目目录启动本地静态服务器（例如 `python3 -m http.server 8000` 或 VS Code 的 Live Server 插件），通过 `http://localhost:8000` 访问。
> 2. **模块级隔离作用域 + 默认严格模式**：ES6 模块顶层定义的 `function start()` **不会**自动挂到全局 `window.start` 上！因此如果 HTML 里写了 `<button onclick="start()">`，点击会报 `ReferenceError: start is not defined`。正确做法是在 JS 模块里用 `addEventListener("click", start)` 绑定事件（第 15 课详讲）。
> 3. **导入绑定是只读的（Live Binding）**：在 `app.mjs` 中写 `PI = 3.14` 会直接抛错，即使在导出模块中用 `export let count = 0` 声明，导入方也依然不能直接赋值 `count = 5`，只能调用导出模块提供的方法去修改它。

### 4.1 从 ES6 模块源码到浏览器打包产物

在实际站点中，浏览器下载的往往不是零散的未压缩 `.mjs` 文件，而是经过构建工具打包后的 chunk 脚本。理解两者的映射关系，是连接前端开发与 JS 逆向的关键桥梁。

> [!TIP]
> **逆向视角衔接：源码里的 ES6 模块，到了浏览器打包产物里长什么样？**
> 现代前端工程师写的是干净的 `import { encrypt } from "./crypto.js"`，但当你在 Chrome DevTools `Sources` 面板打开真实网站时，看到的往往不是原始 `.js` 文件，而是经过 **Webpack / Rollup / Vite** 打包合并后的产物：
> - **Webpack 打包模式**：每个原本独立的 ES6 模块文件会被包裹进一个闭包函数 `(module, __webpack_exports__, __webpack_require__) => { ... }`，存入一个大字典或数组里，按模块 ID 调度执行；原始的 `export` 往往会变成 `__webpack_require__.d(__webpack_exports__, { encrypt: () => encrypt })`！
> - **Vite / 现代原生 ESM 产物**：保留了 `export{a as encrypt}` 与 `import{a as e}from"./chunk-xxxx.js"` 压缩片段。
> 一旦你吃透了本课的**闭包**与 **ES6 模块导出绑定**，今后分析大型 Webpack 站点扣取算法模块时，就不会被上万行打包代码吓住——本质上就是在一张“闭包模块映射表”里顺着导出名找函数！

---

## 课后动手小练习

### 练习 1：用闭包实现带限流保护的本地令牌签发器

**题目要求**：
请编写一个工厂函数 `createTokenIssuer(secretPrefix, maxAttempts)`，利用闭包隐藏内部已签发次数 `attempts` 与密钥前缀 `secretPrefix`，返回一个包含以下两个方法的对象：
1. `issue(userId)`：
   - 若当前已签发次数达到或超过 `maxAttempts`，返回 `{ ok: false, error: "RATE_LIMIT_EXCEEDED" }`；
   - 否则将内部 `attempts` 加 `1`，返回 `` { ok: true, attempt: attempts, token: `${secretPrefix}_${userId}_${attempts}` } ``。
2. `getRemaining()`：返回剩余可签发额度 `maxAttempts - attempts`。

请用 `createTokenIssuer("DEMO", 2)` 连续调用 3 次 `issue("u100")` 并打印结果与剩余额度，同时验证外部无法直接篡改 `attempts`。

<details>
<summary>点击查看参考答案与解析</summary>

```javascript
function createTokenIssuer(secretPrefix, maxAttempts) {
    let attempts = 0; // 私有闭包状态，外部无法直接修改

    return {
        issue(userId) {
            if (attempts >= maxAttempts) {
                return { ok: false, error: "RATE_LIMIT_EXCEEDED" };
            }
            attempts += 1;
            return {
                ok: true,
                attempt: attempts,
                token: `${secretPrefix}_${userId}_${attempts}`,
            };
        },
        getRemaining() {
            return maxAttempts - attempts;
        },
    };
}

const issuer = createTokenIssuer("DEMO", 2);
console.log(issuer.issue("u100"));
console.log(issuer.issue("u100"));
console.log(issuer.issue("u100"));
console.log("剩余额度:", issuer.getRemaining());
```

实测运行输出：

```text
{ ok: true, attempt: 1, token: 'DEMO_u100_1' }
{ ok: true, attempt: 2, token: 'DEMO_u100_2' }
{ ok: false, error: 'RATE_LIMIT_EXCEEDED' }
剩余额度: 0
```

**解析**：
- 形参 `secretPrefix`、`maxAttempts` 和局部变量 `attempts` 共同被两个返回的方法捕获进闭包环境中；
- 即使外部恶意执行 `issuer.attempts = 0`，也只是给返回对象平白新增了一个毫无用处的同名属性，闭包内部的私有 `attempts` 丝毫不受影响。

</details>

---

### 练习 2：读码推演——分析一段结合 `setTimeout` 与闭包的异步输出

**题目要求**：
不借助运行环境，先在脑中推演下面这段代码的**精确打印顺序**；然后再说明：如果不能把 `var` 改成 `let`（例如维护古老 ES5 代码），如何仅通过本课所学的 **IIFE 闭包** 或 **`setTimeout` 第三参数** 让它按顺序打印 `0, 1, 2`？

```javascript
console.log("Start");

for (var i = 0; i < 3; i++) {
    setTimeout(function () {
        console.log("Value:", i);
    }, 0);
}

console.log("End");
```

<details>
<summary>点击查看参考答案与解析</summary>

**1. 精确输出顺序**：

```text
Start
End
Value: 3
Value: 3
Value: 3
```

**原理解析**：
- 即使延时写的是 `0` 毫秒，`setTimeout` 回调也必须等待当前全部同步代码执行完毕（即先输出 `Start`、跑完 3 轮 `for` 循环、输出 `End`）后才会进入执行栈；
- 此时使用 `var` 声明的共享变量 `i` 已经递增至 `3`，3 个回调读取的都是同一个 `i`，因此连续打印三次 `Value: 3`。

**2. 不修改 `var` 的两种等价修复方案**：

**方案 A（IIFE 闭包按值捕获每一轮的 `i`）**：

```javascript
for (var i = 0; i < 3; i++) {
    (function (captured) {
        setTimeout(function () {
            console.log("Value:", captured);
        }, 0);
    })(i);
}
```

**方案 B（利用 `setTimeout` 第三个参数透传当轮快照）**：

```javascript
for (var i = 0; i < 3; i++) {
    setTimeout(function (captured) {
        console.log("Value:", captured);
    }, 0, i);
}
```

</details>

---

### 练习 3：模块化重构实战——封装可测试的 ES6 秒表引擎

**题目要求**：
把本课第 3.2 节的秒表逻辑重构为两个 ES6 模块文件：
1. `stopwatchEngine.mjs`：导出 `formatElapsed(ms)` 与工厂函数 `createStopwatch(nowFn = () => Date.now())`。在 `createStopwatch` 内部使用**闭包**封装 `startTime`、`elapsedTime` 与 `isRunning` 三个私有状态，并暴露 `start()`、`stop()`、`reset()`、`getElapsedMs()` 和 `getFormattedTime()` 五个方法；
2. `main.mjs`：导入 `createStopwatch`，通过注入一个**可控的模拟时钟函数 `() => fakeNow`**（无需真实等待数秒！），在终端里瞬间验证“启动跑 1.52 秒 → 暂停等待 5 秒（读数不变） → 恢复再跑 2.48 秒（累计 4.00 秒） → 重置归零”的完整状态机流程。

<details>
<summary>点击查看参考答案与解析</summary>

**模块文件 `stopwatchEngine.mjs`**：

```javascript
// stopwatchEngine.mjs —— 闭包封装状态 + ES6 模块化导出的秒表核心引擎
export function formatElapsed(ms) {
    const hours = Math.floor(ms / (1000 * 60 * 60));
    const minutes = Math.floor((ms / (1000 * 60)) % 60);
    const seconds = Math.floor((ms / 1000) % 60);
    const centiseconds = Math.floor((ms % 1000) / 10);
    return [hours, minutes, seconds, centiseconds]
        .map((n) => String(n).padStart(2, "0"))
        .join(":");
}

export function createStopwatch(nowFn = () => Date.now()) {
    let startTime = 0;
    let elapsedTime = 0;
    let isRunning = false;

    return {
        start() {
            if (!isRunning) {
                // 倒推等效起点，保证暂停后恢复无缝续接
                startTime = nowFn() - elapsedTime;
                isRunning = true;
            }
        },
        stop() {
            if (isRunning) {
                elapsedTime = nowFn() - startTime;
                isRunning = false;
            }
        },
        reset() {
            startTime = 0;
            elapsedTime = 0;
            isRunning = false;
        },
        getElapsedMs() {
            return isRunning ? nowFn() - startTime : elapsedTime;
        },
        getFormattedTime() {
            return formatElapsed(this.getElapsedMs());
        },
    };
}
```

**入口测试文件 `main.mjs`**：

```javascript
// main.mjs —— 运行方式：node main.mjs
import { createStopwatch } from "./stopwatchEngine.mjs";

// 依赖注入模拟时钟：无需真的 sleep，瞬间完成确定性验证
let fakeNow = 10000;
const sw = createStopwatch(() => fakeNow);

sw.start();
fakeNow += 1520; // 经过 1.52 秒
console.log("运行中读数:", sw.getFormattedTime());

sw.stop();
fakeNow += 5000; // 暂停期间经过 5 秒（不应计入耗时）
console.log("暂停后读数:", sw.getFormattedTime());

sw.start();
fakeNow += 2480; // 继续运行 2.48 秒（累计 4.00 秒）
console.log("恢复运行后:", sw.getFormattedTime());

sw.reset();
console.log("重置后读数:", sw.getFormattedTime());
```

实测运行输出：

```text
运行中读数: 00:00:01:52
暂停后读数: 00:00:01:52
恢复运行后: 00:00:04:00
重置后读数: 00:00:00:00
```

**解析**：
- 将时间源抽象为可注入参数 `nowFn = () => Date.now()` 被称为**依赖注入（Dependency Injection）**，既是编写高质量单元测试的工程最佳实践，也是我们在逆向分析依赖时间戳的加密脚本时常用的思路——通过替换或 Hook `Date.now` 固定时间源，让动态算法变成完全可复现的确定性输出！

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[解构赋值、嵌套对象、对象数组排序与 Date](./11-destructuring-nested-objects-and-sorting.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[异步编程初探与异常处理](./13-async-basics-and-error-handling.md)

# 第 5 课：函数定义、变量作用域与温度转换实战（Functions & Variable Scope）

> 📍 **当前位置**：[首页](../../README.md) › [🧭 通关向导](../../LEARNING-PATH.md) › [补充支线](../README.md) › [W.1 JavaScript 核心基础（语法 / DOM / 异步）](./README.md) › 第 5 / 16 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [补充支线：Web / JavaScript 逆向方向](../README.md) |
> | **所属课程** | [W.1 JavaScript 核心基础（语法 / DOM / 异步）— Bro Code JS](./README.md)（第 5 / 16 课） |
> | **原视频 / 课程直达** | [Bro Code — JavaScript Full Course for free 🌐 (02:49:31–03:23:28)](https://www.youtube.com/watch?v=lfmg-EJ8gm4&t=10171s) |
> | **时长 / 章节范围** | `02:49:31–03:23:28`（约 34 分钟） |
> | **前置知识** | 已完成本系列第 1–4 课（变量与常量、类型转换、`if` 分支、`checked` 属性、字符串方法与循环） |
> | **资料溯源与严谨度** | 基于 Bro Code 原视频公开时间戳大纲、ECMAScript (ES6+) 规范与浏览器执行上下文模型编写；所有 Node.js 脚本与计算输出均在本地 Node.js v18.19.1 实测验证，温度转换页面遵循标准 HTML5/ES6，原视频逐帧界面样式细节请对照原视频 |

**本课涵盖的 Bro Code JavaScript 原视频精确时间戳小节：**
- `02:49:31` Functions 📞
- `03:01:44` Variable scope 🏠
- `03:07:10` ⭐ Temperature conversion program 🌡️

---

## 本节学习目标

学完本课后，你将能够：

1. 掌握 JavaScript 函数声明（`function`）、形参（Parameters）、实参（Arguments）、默认值与 `return` 返回值的完整语法和执行流。
2. 解释实参按位置传递、缺参为 `undefined`、无 `return` 返回 `undefined` 以及卫语句提前返回（Early Return）的行为细节。
3. 区分全局作用域（Global Scope）、函数局部作用域（Local / Function Scope）与块级作用域（Block Scope），讲清 `let`/`const` 与历史遗留 `var` 在作用域隔离和变量提升（Hoisting）上的本质差异。
4. 独立完成「摄氏度 ↔ 华氏度」温度转换实战项目（HTML + CSS + JS），将 UI 交互逻辑与纯数学计算函数清晰解耦。
5. 建立 Web / JavaScript 逆向分析视角：看懂 Chrome DevTools 的 `Call Stack`（调用栈）与 `Scope`（作用域）面板，理解网站如何利用局部作用域与 IIFE 隔离密钥变量，以及如何借函数入口定位核心业务代码。

---

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **Function Declaration** | 函数声明 | 使用 `function name(params) { ... }` 定义一段可复用的代码块，声明一次即可多次调用 |
| **Parameter** | 形式参数（形参） | 写在函数定义括号里的占位变量名（如 `username, age`），用于接收调用方传入的数据 |
| **Argument** | 实际参数（实参） | 调用函数时真正传进去的具体值（如 `"BroCode", 25`），严格按照位置顺序匹配形参 |
| **Return Statement** | 返回语句（`return`） | 把函数计算结果交回调用者，同时立即终止当前函数体后续代码的执行 |
| **Call Stack** | 调用栈 | JS 引擎追踪函数“谁调用了谁、执行完该回到哪一行”的后进先出（LIFO）栈结构 |
| **Execution Context** | 执行上下文 | 每次调用函数时引擎为其创建的独立运行环境，保存本次调用的实参、局部变量与返回位置 |
| **Variable Scope** | 变量作用域 | 决定一个变量在代码哪些区域“可见、可访问”的规则边界 |
| **Local Scope** | 局部作用域 | 在函数内部声明的变量只属于当前函数“房间”，函数外无法直接读写，调用结束后销毁 |
| **Global Scope** | 全局作用域 | 在任何函数和代码块之外声明的变量，整个脚本都能访问，容易引发命名冲突与状态污染 |
| **Block Scope** | 块级作用域 | 由 `{ ... }`（如 `if`、`for`）围出的作用域；`let`/`const` 遵守块级作用域，而 `var` 会穿透它 |
| **Scope Chain** | 作用域链 | 访问变量时，JS 引擎从当前作用域逐层向外寻找，直到全局作用域仍找不到才抛 `ReferenceError` |
| **Variable Shadowing** | 变量遮蔽 | 内层作用域声明了与外层同名的变量时，内层优先读写自己的局部副本，暂时“遮住”外层同名变量 |
| **Hoisting** | 变量/函数提升 | 代码执行前 JS 引擎会先扫描声明：`function` 声明可在定义前调用，`var` 提升为 `undefined`，`let`/`const` 存在暂时性死区（TDZ） |

---

## 一、函数定义、参数传递与返回值（Functions — `02:49:31`）

### 1.1 为什么需要函数？

在前 4 课里，我们把代码从上到下平铺写在脚本中。一旦某段逻辑（例如校验邮箱格式、转换温度、拼接加密签名）需要在多个地方重复使用，如果靠“复制粘贴”，不仅代码臃肿，日后修改一处公式还得满世界找所有副本。

**函数（Function）** 就是一段“封装好、起好名字、可反复调用的代码块”。你只需要声明一次，之后无论在脚本哪里，只要写下 `函数名(实参)` 就能触发执行。

### 1.2 形参、实参与 `return` 的执行机制

先看两个核心概念的区别：
- **形参（Parameter）**：函数定义时的“空槽位”，例如 `function add(x, y)` 中的 `x` 和 `y`。
- **实参（Argument）**：函数调用时填入槽位的“真实数据”，例如 `add(2, 3)` 中的 `2` 和 `3`。

JavaScript 传递实参时有三条非常容易踩坑的规则：
1. **严格按顺序对应**：JS 不会根据变量名字自动配对。如果定义是 `(username, age)`，你调用时写成 `happyBirthday(25, "BroCode")`，`username` 就会接到 `25`，`age` 接到 `"BroCode"`。
2. **缺参补 `undefined`，多参默认忽略**：如果定义需要 2 个参数但只传了 1 个，第 2 个形参的值就是 `undefined`（可用 ES6 默认参数如 `name = "Guest"` 兜底）。
3. **不写 `return` 默认返回 `undefined`**：`console.log(...)` 只是把信息打印到控制台给人看，并不会把结果交给调用者；只有 `return` 才能把计算结果送出函数，并且**立即结束函数执行**（写在 `return` 后面的语句永远不会运行）。

下面的流程图展示了调用一个带校验逻辑的函数时，**调用栈（Call Stack）**与返回值是如何流转的：

```mermaid
flowchart TD
    A["全局代码调用 convertTemperature('100', 'F')"] --> B["压入栈帧: convertTemperature"]
    B --> C{"输入是否为合法数字?"}
    C -- "否 (NaN 或空串)" --> D["卫语句提前 return 错误提示"]
    C -- "是 (100)" --> E["调用子函数 celsiusToFahrenheit(100)"]
    E --> F["压入栈帧: celsiusToFahrenheit"]
    F --> G["计算 (100 * 9) / 5 + 32 = 212"]
    G --> H["return 212 并弹出子栈帧"]
    H --> I["格式化为 '212.0°F' 并 return"]
    D --> J["弹出栈帧，回到全局代码继续执行"]
    I --> J
```

### 1.3 完整可运行代码实验（Node.js 实测）

将以下代码保存为 `functions_demo.js` 并运行 `node functions_demo.js`：

```javascript
// ==========================================
// 实验 1：函数声明、参数顺序、默认值与 return
// ==========================================

// 1. 带形参的无返回值函数（经典 Bro Code 示例）
function happyBirthday(username, age) {
    console.log(`Happy birthday to you!`);
    console.log(`Happy birthday dear ${username}!`);
    console.log(`You are ${age} years old!`);
}

// 正确顺序传参
happyBirthday("BroCode", 25);
console.log("---");
// 错误顺序传参：JS 仅按位置匹配，不会检查语义类型
happyBirthday(25, "BroCode");

// 2. 带 return 返回值的纯计算函数
function add(x, y) {
    // 把计算结果返回给调用者，而非仅仅打印
    return x + y;
}

// 3. 返回布尔值的判定函数（表达式本身就是 true/false，可直接 return）
function isEven(number) {
    return number % 2 === 0;
}

function isValidEmail(email) {
    // 简化教学校验：检查字符串是否包含 '@'
    return email.includes("@");
}

// 4. ES6 默认参数：调用方未传参或传入 undefined 时启用默认值
function greet(name = "Guest") {
    return `Welcome, ${name}!`;
}

// 5. 忘记写 return 时的返回值演示
function noReturnDemo(x) {
    const doubled = x * 2;
    // 这里没有 return 语句，函数结束时隐式返回 undefined
}

console.log("add(2, 3) =", add(2, 3));
console.log("isEven(14) =", isEven(14));
console.log("isEven(15) =", isEven(15));
console.log("isValidEmail('alice@example.com') =", isValidEmail("alice@example.com"));
console.log("isValidEmail('invalid-email') =", isValidEmail("invalid-email"));
console.log("greet() =", greet());
console.log("greet('Alice') =", greet("Alice"));
console.log("noReturnDemo(5) =", noReturnDemo(5));
```

本地 Node.js（`v18.19.1`）实测输出：

```text
Happy birthday to you!
Happy birthday dear BroCode!
You are 25 years old!
---
Happy birthday to you!
Happy birthday dear 25!
You are BroCode years old!
add(2, 3) = 5
isEven(14) = true
isEven(15) = false
isValidEmail('alice@example.com') = true
isValidEmail('invalid-email') = false
greet() = Welcome, Guest!
greet('Alice') = Welcome, Alice!
noReturnDemo(5) = undefined
```

> [!TIP]
> **逆向视角衔接：函数是动态调试与 Hook 拦截的天然边界**
> 在浏览器里分析前端加密参数（例如接口请求里的 `sign`、`token` 或加密后的密码）时，你几乎永远是在**找函数**。
> 1. **盯紧 `return` 行下断点**：在 Chrome DevTools 的 `Sources` 面板中，把断点打在疑似加密函数的 `return` 语句那一行，程序停住时，所有中间变量、明文入参与最终密文返回值都已经算好了，直接悬停鼠标就能一览无余。
> 2. **沿着 `Call Stack` 顺藤摸瓜**：如果你在底层网络发包处停下（比如 `fetch`），展开右侧 `Call Stack` 列表，从下往上看谁调用了谁，就能一步步退回到最上层的业务拼装函数。

---

## 二、变量作用域：全局、局部、块级与作用域链（Variable Scope — `03:01:44`）

### 2.1 用“房子与社区”理解作用域

Bro Code 在 `03:01:44` 用了一个非常贴切的生活比喻来解释 **Variable Scope（变量作用域）**：
- 每个函数就像一栋**独立的房子（Local Scope）**。你家客厅里可以放一台叫 `x` 的电视，邻居家客厅里也可以放一台叫 `x` 的电视，两者互不干扰，你也没法直接伸手去关邻居家的电视。
- 写在所有函数之外的变量就像放在**小区广场上的公共设施（Global Scope）**。每栋房子里的人都能推开门看到并使用它；但如果房子里恰好也有一个同名的私有物品 `x`，住户会**优先使用自己屋里的 `x`**——这就是**变量遮蔽（Variable Shadowing）**。

### 2.2 作用域链查找与 `let`/`const` vs `var`

在现代 JavaScript（ES6+）中，一共有三种常见作用域：
1. **全局作用域（Global Scope）**：脚本最外层。在浏览器里，用 `var` 声明的全局变量还会直接挂载到全局对象 `window` 上（例如 `window.myVar`），而 `let`/`const` 不会挂到 `window` 属性上。
2. **函数作用域（Function / Local Scope）**：函数体 `{ ... }` 内部声明的参数和变量，仅在本次函数调用期间存活。
3. **块级作用域（Block Scope）**：`if (...) { ... }`、`for (...) { ... }` 或任意一对花括号 `{ ... }`。**只有 `let` 和 `const` 尊重块级作用域**；老式关键字 `var` 会直接无视 `if`/`for` 的大括号，泄漏到外层函数甚至全局！

下面用 ASCII 图解直观展示嵌套作用域的查找路径（Scope Chain）：

```text
+-----------------------------------------------------------------------+
| 全局作用域 (Global Scope)                                              |
|   let x = 3;                 // 外层公共变量                           |
|   var leakedVar = ...;       // if 块中的 var 泄漏到了这里！           |
|                                                                       |
|   +-------------------------------+   +----------------------------+  |
|   | function1() 局部作用域        |   | function2() 局部作用域     |  |
|   |   let x = 1;  <-- 优先命中！  |   |   (本地没有声明 x)         |  |
|   |   console.log(x); // 输出 1   |   |   console.log(x);          |  |
|   |   (遮蔽了外层的 x = 3)        |   |      |                     |  |
|   +-------------------------------+   |      +--> 沿作用域链向外找  |  |
|                                       |           命中外层 x = 3   |  |
|   +-------------------------------+   +----------------------------+  |
|   | if (true) { 块级作用域 }      |                                   |
|   |   let blockLet = "仅块内";    | <--- 离开大括号后无法访问          |
|   |   var leakedVar = "穿透!";    | ---- 穿透块级边界，外层可见！      |
|   +-------------------------------+                                   |
+-----------------------------------------------------------------------+
```

### 2.3 作用域与 `var` 穿透实验（Node.js 实测）

将以下代码保存为 `scope_demo.js` 并运行 `node scope_demo.js`：

```javascript
// ==========================================
// 实验 2：全局/局部作用域、变量遮蔽与 var/let 对比
// ==========================================

// 脚本顶层变量（在浏览器普通 <script> 中即全局作用域）
let x = 3;

function function1() {
    // 局部作用域：声明同名变量 x，遮蔽（shadow）了外层的 x
    let x = 1;
    console.log("function1 内部的 x =", x);
}

function function2() {
    // 函数内部没有定义 x，JS 引擎沿作用域链向外找到外层的 x = 3
    console.log("function2 读取外层 x =", x);
}

function1();
function2();
// function1 里的局部 x 丝毫不会影响外层的 x
console.log("外层作用域的 x =", x);

// 块级作用域对比：let vs var
if (true) {
    let blockLet = "只在 if 块内可见";
    var leakedVar = "我会穿透 if 代码块！";
    console.log("块内 blockLet =", blockLet);
}

// var 穿透了 if 代码块，在外部依然可读
console.log("块外 leakedVar =", leakedVar);
// 直接访问 blockLet 会抛出 ReferenceError；用 typeof 可安全探测其不存在
console.log("块外 typeof blockLet =", typeof blockLet);
```

本地 Node.js（`v18.19.1`）实测输出：

```text
function1 内部的 x = 1
function2 读取外层 x = 3
外层作用域的 x = 3
块内 blockLet = 只在 if 块内可见
块外 leakedVar = 我会穿透 if 代码块！
块外 typeof blockLet = undefined
```

> [!TIP]
> **逆向视角衔接：为什么你在控制台直接打印网站里的变量总是报 `ReferenceError`？**
> 很多初学者在网页源码里明明看到了 `const secretSalt = "k9#p2";`，于是切到 DevTools 的 `Console` 输入 `secretSalt` 回车，却得到 `Uncaught ReferenceError: secretSalt is not defined`。原因正是**局部作用域隔离**！
> 现代打包工具（Webpack / Vite）和混淆器几乎都会把整段代码包进**立即执行函数表达式（IIFE）**中，形如：
> ```javascript
> (function () {
>     const secretSalt = "k9#p2"; // 锁死在局部作用域里，全局 Console 够不到
>     // 内部加密逻辑...
> })();
> ```
> **正确观察姿势**：不要去全局硬猜，而是在 `Sources` 面板中把断点打在 IIFE 内部使用 `secretSalt` 的那一行。代码触发并暂停在断点处时，当前执行上下文就是这个函数内部——此时无论是看右侧 `Scope -> Local / Closure` 面板，还是在 `Console` 里直接敲 `secretSalt`，都能立刻读到它的真实值！
> 此外，代码压缩器和混淆器极爱利用**变量遮蔽**，在外层和内层同时把不同含义的变量都重命名为 `e`、`t`、`n` 或 `_0x1a2b`，阅读时务必看清每个变量是在哪一对 `{ }` 中声明的。

### 2.4 函数与作用域高频易错点

在日常编写或阅读业务脚本时，以下三个隐蔽问题最容易让人耗费数小时排错：

> [!WARNING]
> **常见坑点与避坑指南**
> 1. **漏写 `let` / `const` 导致隐式全局变量泄漏**：在非严格模式下，如果你在函数内直接写 `result = 42;`（忘了 `let`/`const`），JS 不会报错，而是静默帮你创建一个**全局变量**，极易在大型脚本中造成诡异的数据串改。务必养成写 `const`/`let` 并开启 `"use strict";` 的习惯（ES6 模块默认就是严格模式）。
> 2. **`return` 换行触发自动分号插入（ASI）陷阱**：千万不要把 `return` 单独放一行而把返回值写到下一行！例如：
>    ```javascript
>    function getConfig() {
>        return // JS 引擎会在这里自动补分号 -> return;
>        { unit: "C" }; // 这一行永远不会执行！
>    }
>    ```
>    该函数实际返回的是 `undefined`。正确写法是把 `{` 紧跟在 `return` 同一行：`return { unit: "C" };`。
> 3. **混淆 `convert`（函数引用）与 `convert()`（立即调用）**：在给按钮绑定事件或传递回调函数时，`btn.onclick = convert` 是把函数本身交出去等点击再执行；如果错写成 `btn.onclick = convert()`，页面一加载就会立刻执行一次 `convert()`，并把它的返回值（往往是 `undefined`）赋给 `onclick`，导致点击按钮毫无反应。

---

## 三、综合实战：摄氏度 ↔ 华氏度温度转换器（Temperature Conversion Program — `03:07:10`）

下面我们完整还原并工程化改进 Bro Code 在 `03:07:10` 编写的实战项目——**温度转换程序**。

### 3.1 需求拆解与架构设计

这个小项目要把前 5 课学到的知识串成一条完整链路：
1. **输入层（HTML）**：一个数字输入框 `textBox`、两个互斥单选框 `toFahrenheit` / `toCelsius`（靠相同的 `name="unit"` 实现互斥）、一个提交按钮与一个结果展示段落 `result`。
2. **计算层（纯函数）**：将数学公式抽成两个无副作用的纯函数，方便单独测试和复用：
   - 摄氏度转华氏度：$F = C \times \frac{9}{5} + 32$
   - 华氏度转摄氏度：$C = (F - 32) \times \frac{5}{9}$
3. **控制层（`convert()`）**：读取输入 → 校验空值与 `NaN` → 判断单选框 `.checked` → 调用对应公式函数 → 用 `.toFixed(1)` 保留 1 位小数并渲染到页面。

### 3.2 完整前端页面代码（可直接本地用浏览器打开）

在任意空目录中新建 `index.html`、`style.css` 和 `index.js` 三个文件：

**1. `index.html`（页面结构）**

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>温度转换器 — Temperature Conversion</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>
    <!-- 注意：使用 <form> 时，按钮若不设 type="button" 会触发默认表单提交并刷新页面 -->
    <form id="tempForm">
        <h1>温度转换器</h1>
        <input type="number" id="textBox" value="0" step="any"><br>

        <!-- 两个 radio 必须有相同的 name 属性，浏览器才会保证二者互斥 -->
        <input type="radio" id="toFahrenheit" name="unit">
        <label for="toFahrenheit">摄氏度 ➡ 华氏度 (°C → °F)</label><br>

        <input type="radio" id="toCelsius" name="unit">
        <label for="toCelsius">华氏度 ➡ 摄氏度 (°F → °C)</label><br>

        <button type="button" id="submitBtn" onclick="convert()">开始转换</button>
        <p id="result">请选择目标单位并点击转换</p>
    </form>

    <script src="index.js"></script>
</body>
</html>
```

**2. `style.css`（简洁卡片样式）**

```css
body {
    font-family: Arial, "Microsoft YaHei", sans-serif;
    background-color: #f2f4f8;
    display: flex;
    justify-content: center;
    padding-top: 48px;
}

form {
    background-color: #ffffff;
    text-align: center;
    max-width: 360px;
    width: 100%;
    padding: 28px;
    border-radius: 12px;
    box-shadow: 0 6px 18px rgba(0, 0, 0, 0.12);
}

h1 {
    color: #2563eb;
    margin-top: 0;
}

#textBox {
    width: 60%;
    text-align: center;
    font-size: 1.6rem;
    border: 2px solid #cbd5e1;
    border-radius: 6px;
    margin-bottom: 16px;
    padding: 4px;
}

label {
    font-size: 1.05rem;
    font-weight: bold;
    line-height: 2;
}

button {
    margin-top: 16px;
    background-color: #ef4444;
    color: #ffffff;
    font-size: 1.1rem;
    border: none;
    padding: 10px 22px;
    border-radius: 6px;
    cursor: pointer;
}

button:hover {
    background-color: #dc2626;
}

#result {
    font-size: 1.4rem;
    font-weight: bold;
    margin-top: 18px;
    color: #0f172a;
}
```

**3. `index.js`（核心转换逻辑，UI 与纯函数分离）**

```javascript
// ==========================================
// 温度转换器：DOM 节点缓存与转换函数
// ==========================================

// 顶层获取页面 DOM 元素引用，避免每次点击都重复查询 DOM 树
const textBox = document.getElementById("textBox");
const toFahrenheit = document.getElementById("toFahrenheit");
const toCelsius = document.getElementById("toCelsius");
const result = document.getElementById("result");

// 纯函数 1：摄氏度 -> 华氏度
function celsiusToFahrenheit(celsius) {
    return (celsius * 9) / 5 + 32;
}

// 纯函数 2：华氏度 -> 摄氏度
function fahrenheitToCelsius(fahrenheit) {
    return ((fahrenheit - 32) * 5) / 9;
}

// 事件入口函数：由按钮 onclick="convert()" 触发
function convert() {
    // 1. 读取输入框原始字符串并转为数值（注意使用局部作用域变量，不污染全局）
    const rawValue = textBox.value.trim();
    const temp = Number(rawValue);

    // 2. 卫语句：输入为空或无法解析为有效数字时提前返回
    if (rawValue === "" || Number.isNaN(temp)) {
        result.textContent = "请输入有效的数字温度";
        return;
    }

    // 3. 根据单选框勾选状态分支计算并格式化输出
    if (toFahrenheit.checked) {
        const converted = celsiusToFahrenheit(temp);
        // toFixed(1) 将结果格式化为保留 1 位小数的字符串
        result.textContent = `${converted.toFixed(1)}°F`;
    } else if (toCelsius.checked) {
        const converted = fahrenheitToCelsius(temp);
        result.textContent = `${converted.toFixed(1)}°C`;
    } else {
        result.textContent = "请先选择一个转换单位";
    }
}
```

### 3.3 纯逻辑 Node.js 自动化验证（不依赖浏览器也能测）

把纯业务逻辑抽离出来后，我们可以直接在命令行用 Node.js 批量测试边界用例（如冰点 `0°C`、沸点 `100°C`、摄氏与华氏重合点 `-40°`、人体体温 `98.6°F` 及非法输入）：

```javascript
// 文件名：temp_unit_test.js
function celsiusToFahrenheit(c) {
    return (c * 9) / 5 + 32;
}

function fahrenheitToCelsius(f) {
    return ((f - 32) * 5) / 9;
}

// 把决策与校验也封装为纯函数，便于测试
function convertTemperature(rawInput, targetUnit) {
    const trimmed = String(rawInput).trim();
    const value = Number(trimmed);
    if (trimmed === "" || Number.isNaN(value)) {
        return "错误：请输入有效的数字温度";
    }
    if (targetUnit === "F") {
        return `${celsiusToFahrenheit(value).toFixed(1)}°F`;
    }
    if (targetUnit === "C") {
        return `${fahrenheitToCelsius(value).toFixed(1)}°C`;
    }
    return "请选择目标单位（C 或 F）";
}

console.log("0°C -> F:", convertTemperature("0", "F"));
console.log("100°C -> F:", convertTemperature("100", "F"));
console.log("-40°C -> F:", convertTemperature("-40", "F"));
console.log("98.6°F -> C:", convertTemperature("98.6", "C"));
console.log("纯空格输入:", convertTemperature("   ", "F"));
console.log("非法输入:", convertTemperature("abc", "F"));
console.log("未选单位:", convertTemperature("25", ""));
```

本地 Node.js（`v18.19.1`）实测输出：

```text
0°C -> F: 32.0°F
100°C -> F: 212.0°F
-40°C -> F: -40.0°F
98.6°F -> C: 37.0°C
纯空格输入: 错误：请输入有效的数字温度
非法输入: 错误：请输入有效的数字温度
未选单位: 请选择目标单位（C 或 F）
```

> [!TIP]
> **逆向视角衔接：从点击按钮顺藤摸瓜定位页面核心算法**
> 在我们的温度转换器里，HTML 按钮写了 `onclick="convert()"`。在真实网站里，如果你想知道点击“登录”或“查询”后前端到底执行了哪段加密/签名逻辑：
> 1. 右键点击目标按钮 → 选择**检查（Inspect）**，打开 DevTools `Elements` 面板；
> 2. 切到右侧子标签 **Event Listeners** → 展开 `click`（或表单的 `submit`）事件；
> 3. 点击对应的文件名与行号链接，直接跳转到事件处理函数；
> 4. 下断点并点击按钮，再使用单步进入（Step Into，`F11`）即可像进入 `celsiusToFahrenheit()` 一样，直接步入核心业务函数内部！

---

## 课后动手小练习

### 练习 1：手算作用域链与变量遮蔽输出

先不要运行代码，在纸上推演下面这段脚本在 Node.js 中的 3 行输出结果，并思考如果把最后一行改成 `console.log("D:", blockTag);` 会发生什么？

```javascript
let level = "global";

function testScope(level) {
    if (true) {
        let blockTag = "inside-if";
        var funcTag = "leaked-var";
        console.log("A:", level, blockTag);
    }
    console.log("B:", funcTag);
}

testScope("param");
console.log("C:", level);
```

<details><summary>点击查看参考答案与解析</summary>

**运行输出（已在 Node.js v18.19.1 验证）：**

```text
A: param inside-if
B: leaked-var
C: global
```

**逐行解析：**
1. `A: param inside-if`：函数 `testScope` 的形参 `level` 属于函数局部作用域，遮蔽了外层的 `let level = "global"`；`blockTag` 在同一个 `if` 块内声明，可见。
2. `B: leaked-var`：`funcTag` 是用 `var` 声明的，`var` 不受 `if { ... }` 块级作用域约束，会提升并归属于整个 `testScope` 函数作用域，因此在 `if` 块外依然可读。
3. `C: global`：离开 `testScope` 后，局部形参 `level` 已销毁，全局作用域中的 `level` 从未被修改，依旧是 `"global"`。
4. 如果在 `if` 块外执行 `console.log("D:", blockTag);`，由于 `blockTag` 使用 `let` 声明，离开 `if` 块即不可访问，引擎会抛出 `ReferenceError: blockTag is not defined`。

</details>

### 练习 2：编写带输入校验的端口合法性判定函数

请编写一个纯函数 `validatePort(rawInput)`，要求：
1. 将输入转为数值（注意空字符串 `""` 用 `Number("")` 会变成 `0`，必须提前拦截！）；
2. 检查是否为整数（可用 `Number.isInteger(port)`）；
3. 检查端口范围是否在 `1` 到 `65535` 之间；
4. 若合法则返回 `"合法端口: <端口号>"`（如果端口小于 `1024`（即 `1–1023`），额外标注 `"(特权端口)"`），不合法则使用卫语句提前返回清晰的错误原因。

<details><summary>点击查看参考答案与解析</summary>

```javascript
function validatePort(rawInput) {
    // 将输入统一转成字符串并去首尾空格，防止 "" 被 Number("") 误判为 0
    const trimmed = String(rawInput).trim();
    if (trimmed === "") {
        return "错误：端口不能为空";
    }

    const port = Number(trimmed);
    if (!Number.isInteger(port)) {
        return "错误：端口必须是整数";
    }

    if (port < 1 || port > 65535) {
        return "错误：端口范围必须在 1 到 65535 之间";
    }

    const tag = port < 1024 ? " (特权端口)" : "";
    return `合法端口: ${port}${tag}`;
}

// 快速测试
console.log(validatePort("443"));    // 合法端口: 443 (特权端口)
console.log(validatePort("1024"));   // 合法端口: 1024
console.log(validatePort("8080"));   // 合法端口: 8080
console.log(validatePort(""));       // 错误：端口不能为空
console.log(validatePort("80.5"));   // 错误：端口必须是整数
console.log(validatePort("70000"));  // 错误：端口范围必须在 1 到 65535 之间
```

**设计要点**：使用连续的卫语句（Guard Clauses）提前 `return`，可以避免写出 4 层嵌套的 `if...else`“金字塔代码”，阅读与调试都更直观。

</details>

### 练习 3：逆向思维思考题——透视被 IIFE 隐藏的局部签名函数

假设你在分析一个授权教学靶场的网页脚本，看到如下代码：

```javascript
(function () {
    const internalSalt = "lab-demo-2026";

    function buildCheckCode(userId) {
        return `${userId}_${internalSalt.length}_${internalSalt[0]}`;
    }

    // 只把对外接口挂到全局对象上，不暴露 internalSalt
    globalThis.getUserToken = function (id) {
        return buildCheckCode(id);
    };
})();
```

请回答两个问题：
1. 为什么脚本执行完后，你在浏览器 `Console` 里直接输入 `internalSalt` 或 `buildCheckCode` 会报 `ReferenceError`，而输入 `getUserToken("u100")` 却能正常返回结果？
2. 在不修改原页面源码的前提下，打开 Chrome DevTools 时，你有哪些步骤可以直接看到 `internalSalt` 的完整明文？

<details><summary>点击查看参考答案与解析</summary>

**1. 作用域与闭包隔离原因：**
- `internalSalt` 与 `buildCheckCode` 都声明在最外层的匿名立即执行函数（IIFE）内部，属于**局部作用域**，外部全局环境根本看不到这两个标识符，因此直接访问会抛 `ReferenceError`。
- 而 `globalThis.getUserToken`（在浏览器中即 `window.getUserToken`）被显式挂载到了全局对象上，且它内部引用了 `buildCheckCode`（后者又引用了 `internalSalt`），形成了第 12 课将深入讲解的**闭包（Closure）**，因此外部可以通过公开入口间接触发内部逻辑。

**2. DevTools 观察步骤（无需修改源码）：**
- **方法 A（断点进入）**：在 `Console` 中输入 `getUserToken` 并回车，控制台会输出函数定义，右键该函数选择 **Show function definition**（或点击右侧源码链接）跳到 `Sources` 面板；在 `return buildCheckCode(id);` 处打断点，再在控制台执行 `getUserToken("u100")`，程序停住后按 `F11`（Step Into）进入 `buildCheckCode`，即可在右侧 `Scope -> Closure` 面板直接看到 `internalSalt: "lab-demo-2026"`。
- **方法 B（`debug()` 命令）**：在 DevTools 控制台执行内置辅助命令 `debug(getUserToken)`，下一次调用 `getUserToken(...)` 时会自动停在函数第一行，无需手工翻找文件行号。

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[循环结构（while / for）与猜数字实战](./04-loops-and-control-flow.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[数组、展开运算符（Spread）与剩余参数（Rest）](./06-arrays-spread-and-rest.md)

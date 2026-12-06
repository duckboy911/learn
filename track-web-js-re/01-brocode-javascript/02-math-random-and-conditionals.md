# 第 2 课：Math 对象、随机数与条件分支（Counter Program, Math Object, Random Generator, If / Ternary / Switch）

> 📍 **当前位置**：[首页](../../README.md) › [🧭 通关向导](../../LEARNING-PATH.md) › [补充支线](../README.md) › [W.1 JavaScript 核心基础（语法 / DOM / 异步）](./README.md) › 第 2 / 16 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [补充支线：Web / JavaScript 逆向方向](../README.md) |
> | **所属课程** | [W.1 JavaScript 核心基础（语法 / DOM / 异步）— Bro Code JS](./README.md)（第 2 / 16 课） |
> | **原视频 / 课程直达链接** | [JavaScript Full Course for free（00:52:30–01:55:33）](https://www.youtube.com/watch?v=lfmg-EJ8gm4&t=3150s)（作者：Bro Code） |
> | **时长 / 章节范围** | `00:52:30–01:55:33`（涵盖原视频第 #7–#13 节，约 63 分钟） |
> | **前置知识** | [第 1 课：JavaScript 入门、变量、运算符、类型转换与常量](./01-js-basics-variables-and-types.md) |
> | **资料溯源与严谨度标注** | 基于本集原视频元数据（Bro Code 公开时间戳目录）、ECMAScript (ES2023) 语言规范与 MDN 文档编写；文中所有示例代码与运行输出均经本地 Node.js 与标准浏览器行为核验，原视频逐帧屏幕演示细节请对照原视频 |

**本课涵盖的原视频精确时间戳小节**：

- `00:52:30` ⭐ Counter program 🔢
- `01:01:46` Math object 🧮
- `01:07:23` Random number generator ⁉
- `01:15:59` If statements 🤔
- `01:31:56` Checked property ✅
- `01:42:03` Ternary operator ❓
- `01:48:49` Switches 💡

---

## 本节学习目标

完成本课学习与动手练习后，你应当能够：

1. **编写完整交互式计数器**：综合运用 `const` 缓存 DOM 引用、`let` 维护状态以及 `onclick` 事件处理器，独立完成可增减、可重置的网页计数器（Counter Program）。
2. **熟练调用内置 `Math` 对象**：区分 `Math.round`、`Math.floor`、`Math.ceil`、`Math.trunc` 在正数与负数上的差异，并掌握幂、开方、绝对值、符号与极值等常用数学方法。
3. **推导并安全使用随机数**：熟练推导任意闭区间 `[min, max]` 的随机整数公式 `Math.floor(Math.random() * (max - min + 1)) + min`，理解非密码学伪随机数（PRNG）的安全边界以及调试时 Hook `Math.random` 的价值。
4. **精通全部基础条件分支语法**：掌握 `if / else if / else`、嵌套分支、三元运算符（`? :`）与 `switch-case`（含 `switch (true)` 区间写法和 `break` 穿透机制），并能使用 `.checked` 属性读取复选框与单选框状态。
5. **识别前端控制流混淆雏形**：能够看懂并手动还原混淆器常见的嵌套三元表达式与 `while + switch` 控制流平坦化（Control-Flow Flattening）状态机分发器。

---

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **Event Handler (`onclick`)** | 事件处理器 | 绑定在 DOM 元素上的回调函数，当用户触发点击等交互行为时由浏览器异步调用 |
| **Built-in `Math` Object** | 内置数学对象 | JS 全局自带的静态工具对象（不可 `new`），提供 `PI`、`floor`、`pow` 等数学常量与方法 |
| **Rounding vs Truncation** | 舍入与截断 | `floor` 向负无穷取整，`ceil` 向正无穷取整，`trunc` 直接砍掉小数部分（向零取整） |
| **PRNG (Pseudo-Random Number Generator)** | 伪随机数生成器 | 基于确定性数学递推公式与种子生成随机序列的算法，`Math.random()` 即属此类 |
| **CSPRNG (`crypto.getRandomValues`)** | 密码学安全伪随机数生成器 | 依托操作系统熵源、抗预测的随机数接口，用于生成密钥、Token、Nonce 等安全凭据 |
| **Conditional Branching** | 条件分支 | 根据布尔表达式的真假决定程序执行哪一条代码路径的核心控制结构 |
| **Nested `if` Statement** | 嵌套条件语句 | 在一个 `if` 分支内部继续书写下一层 `if` 校验，用于表达“先满足前提 A，再检查条件 B” |
| **`.checked` Property** | 选中状态布尔属性 | HTML `<input type="checkbox">` 与 `<input type="radio">` 元素的布尔属性，勾选为 `true` |
| **Checkbox vs Radio Button** | 复选框与单选框 | 复选框支持多选独立开关；同 `name` 属性的一组单选框在浏览器层面互斥，最多选中一项 |
| **Ternary Operator (`? :`)** | 三元条件运算符 | 接收“条件 ? 真值表达式 : 假值表达式”并直接返回计算结果的精简表达式语法 |
| **Switch Fall-through** | Switch 穿透现象 | `case` 分支末尾省略 `break` 时，执行流会继续落入下一个 `case` 代码块中 |
| **Control-Flow Flattening (CFF)** | 控制流平坦化 | JS 混淆核心手法之一：将顺序执行代码打散为 `while (true) { switch (state) ... }` 状态机 |

---

## 一、阶段实战：交互式计数器程序（Counter Program，00:52:30）

在进入新语法之前，我们先用第 1 课掌握的 `const`、`let`、自增自减与 `onclick` 搭建一个真实可玩的**网页计数器**。它包含三个按钮（递减、重置、递增）和一个实时刷新数字的大号显示区。

### 1.1 完整可运行代码

在同一目录新建 `counter.html`、`counter.css` 和 `counter.js`，用浏览器打开 `counter.html` 即可体验：

**`counter.html`**：

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
  <meta charset="UTF-8" />
  <title>Counter Program - 计数器</title>
  <link rel="stylesheet" href="counter.css" />
</head>
<body>
  <!-- 数字显示区域 -->
  <label id="countLabel">0</label>

  <!-- 三个操作按钮容器 -->
  <div id="btnContainer">
    <button id="decreaseBtn" class="buttons">减 1 (-)</button>
    <button id="resetBtn" class="buttons">重置 (0)</button>
    <button id="increaseBtn" class="buttons">加 1 (+)</button>
  </div>

  <script src="counter.js"></script>
</body>
</html>
```

**`counter.css`**：

```css
#countLabel {
  display: block;
  text-align: center;
  font-size: 6em;
  font-family: Helvetica, Arial, sans-serif;
  margin-bottom: 20px;
}

#btnContainer {
  text-align: center;
}

.buttons {
  padding: 10px 20px;
  font-size: 1.2em;
  color: #ffffff;
  background-color: #2563eb;
  border: none;
  border-radius: 6px;
  cursor: pointer;
  margin: 0 6px;
}

.buttons:hover {
  background-color: #1d4ed8;
}
```

**`counter.js`**：

```javascript
// 1. 使用 const 缓存页面 DOM 元素引用（节点对象引用本身不会改变）
const decreaseBtn = document.getElementById("decreaseBtn");
const resetBtn = document.getElementById("resetBtn");
const increaseBtn = document.getElementById("increaseBtn");
const countLabel = document.getElementById("countLabel");

// 2. 使用 let 维护随点击动态变化的业务状态变量
let count = 0;

// 3. 绑定“递增”点击事件：状态加 1 -> 同步更新页面视图
increaseBtn.onclick = function () {
  count++;
  countLabel.textContent = count;
};

// 4. 绑定“递减”点击事件：状态减 1 -> 同步更新页面视图
decreaseBtn.onclick = function () {
  count--;
  countLabel.textContent = count;
};

// 5. 绑定“重置”点击事件：归零 -> 同步更新页面视图
resetBtn.onclick = function () {
  count = 0;
  countLabel.textContent = count;
};
```

**核心架构理解**：这个看似简单的 20 行脚本其实体现了前端应用最经典的 **“状态（State）→ 事件（Event）→ 视图更新（DOM Render）”** 单向闭环——内存中的 `count` 才是真实数据源（Single Source of Truth），页面上的 `<label>` 只是它的可视化投影。

> [!TIP]
> **逆向视角衔接（如何在 Chrome DevTools 快速定位按钮对应的 JS 代码）**：
> 当你打开一个陌生网页，想知道点击“登录”或“提交”按钮后到底执行了哪段加密脚本时，只需三步：
> 1. 右键点击该按钮选择 **检查（Inspect）**，在 Elements 面板选中该节点（此时控制台里 `$0` 自动指向该元素）；
> 2. 切到右侧 **Event Listeners（事件监听器）** 子标签展开 `click`，或在 Console 输入 `$0.onclick` / `getEventListeners($0)`；
> 3. 点击输出的函数源码链接，DevTools 会直接跳转到事件处理函数的定义行，助你第一时间下断点！

---

## 二、Math 内置数学对象（Math Object，01:01:46）

JavaScript 内置了一个全局静态对象 **`Math`**，集合了常见的数学常数与运算函数。注意 `Math` **不是构造函数**，不能写成 `new Math()`，直接通过 `Math.方法名()` 调用即可。

### 2.1 高频属性与方法全览（Node.js 实测）

```javascript
// math-demo.js —— 在终端执行: node math-demo.js

// 1. 常用数学常量
console.log("Math.PI:", Math.PI); // 圆周率 π ≈ 3.141592653589793
console.log("Math.E:", Math.E);   // 自然常数 e ≈ 2.718281828459045

let x = 3.21;
let y = 2;
let neg = -3.21;

// 2. 四种取整方式（务必注意负数行为差异！）
console.log("round(3.21):", Math.round(x), "| round(3.5):", Math.round(3.5)); // 四舍五入
console.log("floor(3.21):", Math.floor(x), "| floor(-3.21):", Math.floor(neg)); // 向下取整（趋向 -∞）
console.log("ceil(3.21):", Math.ceil(x), "| ceil(-3.21):", Math.ceil(neg));     // 向上取整（趋向 +∞）
console.log("trunc(3.21):", Math.trunc(x), "| trunc(-3.21):", Math.trunc(neg)); // 直接截断小数（趋向 0）

// 3. 幂运算、开平方、自然对数、绝对值与符号判断
console.log("pow(3, 2):", Math.pow(3, y), "| sqrt(81):", Math.sqrt(81));
console.log("log(Math.E):", Math.log(Math.E), "| abs(-42):", Math.abs(-42));
console.log("sign(-42):", Math.sign(-42), "| sign(0):", Math.sign(0), "| sign(99):", Math.sign(99));

// 4. 三角函数（注意参数单位是弧度 Radians，而非角度 Degrees）
console.log("sin(Math.PI/2):", Math.sin(Math.PI / 2), "| cos(0):", Math.cos(0));

// 5. 多参数最大值与最小值
console.log("max(3, 2, 10):", Math.max(3, 2, 10), "| min(3, 2, 10):", Math.min(3, 2, 10));
```

**Node.js 实际运行输出**：

```text
Math.PI: 3.141592653589793
Math.E: 2.718281828459045
round(3.21): 3 | round(3.5): 4
floor(3.21): 3 | floor(-3.21): -4
ceil(3.21): 4 | ceil(-3.21): -3
trunc(3.21): 3 | trunc(-3.21): -3
pow(3, 2): 9 | sqrt(81): 9
log(Math.E): 1 | abs(-42): 42
sign(-42): -1 | sign(0): 0 | sign(99): 1
sin(Math.PI/2): 1 | cos(0): 1
max(3, 2, 10): 10 | min(3, 2, 10): 2
```

### 2.2 四种取整函数在负数上的关键差异

初学者最容易混淆 `Math.floor()` 与 `Math.trunc()`——处理正数时它们结果相同，但一旦遇到负数就会分道扬镳：

| 输入值 | `Math.floor(x)`（向 $-\infty$） | `Math.ceil(x)`（向 $+\infty$） | `Math.trunc(x)`（向 $0$ 截断） | `Math.round(x)`（四舍五入） |
| :---: | :---: | :---: | :---: | :---: |
| `3.21` | `3` | `4` | `3` | `3` |
| `-3.21` | **`-4`** | **`-3`** | **`-3`** | `-3` |
| `-3.80` | **`-4`** | **`-3`** | **`-3`** | `-4` |

在数轴上记住方向就不会错：`-4` 在 `-3.21` 的左侧（更小），所以 `Math.floor(-3.21)` 得到 `-4`；而直接丢弃小数部分 `.21` 则是 `Math.trunc(-3.21) === -3`。

---

## 三、随机数生成器与安全边界（Random Number Generator，01:07:23）

### 3.1 推导任意闭区间 `[min, max]` 随机整数公式

`Math.random()` 每次调用都会返回一个位于左闭右开区间 **$[0, 1)$** 内的双精度浮点数——它**可以等于 `0`**，但**永远严格小于 `1`**（最大约 `0.9999999999999999`）。

如果我们想生成包含两端点的任意整数区间 $[min, max]$（例如掷 6 面骰子 `[1, 6]`，或生成 `[50, 100]` 之间的数），可以按下面四步严格推导：

```text
第 1 步：Math.random()                        --> 范围 [0, 1)
第 2 步：* (max - min + 1)                    --> 范围 [0, max - min + 1)
第 3 步：Math.floor(...)                      --> 离散整数 {0, 1, 2, ..., max - min}（共 max - min + 1 个值，概率完全均等）
第 4 步：+ min                                --> 平移到目标区间 {min, min + 1, ..., max}
```

将上述四步写成标准可复用的表达式就是：

```javascript
// 生成 [min, max] 闭区间内的均匀随机整数
const randomInt = Math.floor(Math.random() * (max - min + 1)) + min;
```

### 3.2 实战示例：三骰子模拟器（HTML + JS 片段）

对照原视频 `01:07:23` 的掷骰子实战，下面展示核心 JS 逻辑（页面上准备一个按钮 `rollBtn` 和三个 `<label>` 即可直接运行）：

```javascript
// dice-roller.js —— 浏览器端三骰子随机数逻辑
const rollBtn = document.getElementById("rollBtn");
const label1 = document.getElementById("label1");
const label2 = document.getElementById("label2");
const label3 = document.getElementById("label3");

const MIN = 1;
const MAX = 6;

rollBtn.onclick = function () {
  // 每次点击独立生成 3 个 [1, 6] 之间的随机整数
  const dice1 = Math.floor(Math.random() * (MAX - MIN + 1)) + MIN;
  const dice2 = Math.floor(Math.random() * (MAX - MIN + 1)) + MIN;
  const dice3 = Math.floor(Math.random() * (MAX - MIN + 1)) + MIN;

  label1.textContent = dice1;
  label2.textContent = dice2;
  label3.textContent = dice3;
};
```

> [!WARNING]
> **常见坑点与安全红线（`Math.random()` 两大严重误区）**：
> 1. **差一错误与分布不均**：
>    - 漏掉 `+ 1` 写成 `Math.floor(Math.random() * (max - min)) + min` 会导致上限 `max` **永远无法生成**；
>    - 误用 `Math.round(Math.random() * (max - min)) + min` 会导致**概率严重不均**（最小值和最大值出现的概率只有中间值的一半，课后练习 1 将用 6 万次实验亲眼验证）。
> 2. **绝不可将 `Math.random()` 用于安全场景**：
>    - V8 引擎底层使用 **XorShift128+** 实现 `Math.random()`，它追求的是速度而非密码学强度。攻击者只要观测到少量连续输出，就可能通过 SMT 求解器推算出内部状态并预测未来值！
>    - 凡是涉及 **Session ID、CSRF Token、密码重置验证码、加密盐值（Salt）或防重放 Nonce**，必须使用 Web Crypto API 的密码学安全随机数 **`crypto.getRandomValues()`**（见下方代码）。

### 3.3 安全随机数对比与逆向调试固定技巧

在 Node.js 18+ 或现代浏览器中，我们可以同时观察“密码学安全随机数”的标准写法与“本地逆向调试时临时 Hook `Math.random`”的效果：

```javascript
// random-security-and-hook.js —— 在终端执行: node random-security-and-hook.js

function randInt(min, max) {
  return Math.floor(Math.random() * (max - min + 1)) + min;
}

// 1. 逆向调试演示：保存原函数并临时覆盖 Math.random，使随机行为变得完全确定
const origRandom = Math.random;
Math.random = () => 0.5; // 固定返回 0.5

console.log(
  "Hook Math.random = () => 0.5 后，randInt(1, 6):",
  randInt(1, 6),
  "| randInt(50, 100):",
  randInt(50, 100)
);

// 调试完毕后恢复原生实现
Math.random = origRandom;

// 2. 安全开发演示：使用 Web Crypto CSPRNG 生成不可预测的 32 位无符号随机整数
// （浏览器中直接使用全局 crypto.getRandomValues；Node 18 需兼容 node:crypto）
const webcrypto = globalThis.crypto || require("node:crypto").webcrypto;
const buf = new Uint32Array(1);
webcrypto.getRandomValues(buf);
console.log("CSPRNG 示例值 (Uint32):", buf[0]);
```

**Node.js 实际运行输出**（其中 CSPRNG 每次运行不同）：

```text
Hook Math.random = () => 0.5 后，randInt(1, 6): 4 | randInt(50, 100): 75
CSPRNG 示例值 (Uint32): 4050416395
```

> [!TIP]
> **逆向视角衔接（Hook `Math.random` 与 `Date.now` 实现确定性复现）**：
> 当你在本地分析一段复杂的 JS 签名算法或前端加密逻辑时，如果代码内部混入了 `Math.random()`（例如随机生成的请求 `nonce` 或随机混淆填充字节），每次运行算出来的密文都不一样，你很难比对浏览器结果与自己用 Python/Node 复现的结果是否一致。
> 此时只需在 DevTools 控制台（或本地补环境脚本顶部）将 `Math.random = () => 0.5;`、`Date.now = () => 1700000000000;` 固定为常量，就能消除非确定性噪音，逐字节对齐加解密中间变量！

---

## 四、条件分支：`if / else if / else` 与表单 `.checked` 属性（01:15:59–01:42:03）

### 4.1 多分支与嵌套分支的判断顺序

`if` 语句根据条件表达式的真假（`true` / `false`）决定是否执行代码块。面对多个互斥区间时，使用 `if ... else if ... else` 链——JavaScript 会**自上而下依次评估，一旦命中第一个为 `true` 的条件就会执行对应分支并跳过其余所有分支**。

因此，**条件的书写顺序至关重要**！思考一个经典的年龄校验：如果把 `age >= 18` 写在 `age >= 100` 之前，当输入 `105` 时会在第一条就被拦截，永远走不到“年龄超过 100 岁”的分支。

下面的 Mermaid 流程图展示了一个顺序正确的“年龄 + 驾照”嵌套条件判断树：

```mermaid
flowchart TD
    S["开始：读取用户年龄 age 与驾照标志 hasLicense"] --> C1{"age >= 100 ?"}
    C1 -- "是" --> R1["输出：年龄过大，无法进入"]
    C1 -- "否" --> C2{"age == 0 ?"}
    C2 -- "是" --> R2["输出：你刚出生，无法进入"]
    C2 -- "否" --> C3{"age >= 18 ?"}
    C3 -- "是" --> C4{"hasLicense == true ?"}
    C4 -- "是" --> R3["输出：已成年且持有驾照，允许驾驶"]
    C4 -- "否" --> R4["输出：已成年但暂无驾照"]
    C3 -- "否" --> C5{"age < 0 ?"}
    C5 -- "是" --> R5["输出：年龄不能为负数"]
    C5 -- "否" --> R6["输出：未满 18 岁，禁止进入"]
```

对应的 JavaScript 逻辑实现如下：

```javascript
// if-nested-demo.js
let age = 22;
let hasLicense = false;

if (age >= 100) {
  console.log("年龄过大，无法进入");
} else if (age === 0) {
  console.log("你刚出生，无法进入");
} else if (age >= 18) {
  // 嵌套 if：在“已成年”的前提下，进一步检查是否持有驾照
  if (hasLicense) {
    console.log("已成年且持有驾照，允许驾驶");
  } else {
    console.log("已成年但暂无驾照");
  }
} else if (age < 0) {
  console.log("年龄不能为负数");
} else {
  console.log("未满 18 岁，禁止进入");
}
```

### 4.2 读取复选框与单选框状态：`.checked` 属性（01:31:56）

在表单交互中，除了读取文本输入框的 `.value`，更常见的是判断用户是否勾选了**复选框（Checkbox）**或选中了哪一个**单选框（Radio Button）**。这两类元素都拥有一个布尔属性 **`.checked`**（选中时为 `true`，未选中为 `false`）。

注意 HTML 细节：同组的多个单选框必须设置**相同的 `name` 属性**（如 `name="card"`），浏览器才会自动实现“选中一项时取消其他项”的互斥逻辑。

**`checked-demo.html`**：

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
  <meta charset="UTF-8" />
  <title>Checked 属性演示</title>
</head>
<body>
  <!-- 独立复选框 -->
  <input type="checkbox" id="myCheckBox" />
  <label for="myCheckBox">订阅会员通知</label><br /><br />

  <!-- 同名互斥单选框组（全部使用 name="card"） -->
  <input type="radio" id="visaBtn" name="card" />
  <label for="visaBtn">Visa</label><br />
  <input type="radio" id="masterCardBtn" name="card" />
  <label for="masterCardBtn">MasterCard</label><br />
  <input type="radio" id="payPalBtn" name="card" />
  <label for="payPalBtn">PayPal</label><br /><br />

  <button type="button" id="mySubmit">确认提交</button>

  <p id="subResult"></p>
  <p id="paymentResult"></p>

  <script src="checked-demo.js"></script>
</body>
</html>
```

**`checked-demo.js`**：

```javascript
const myCheckBox = document.getElementById("myCheckBox");
const visaBtn = document.getElementById("visaBtn");
const masterCardBtn = document.getElementById("masterCardBtn");
const payPalBtn = document.getElementById("payPalBtn");
const mySubmit = document.getElementById("mySubmit");
const subResult = document.getElementById("subResult");
const paymentResult = document.getElementById("paymentResult");

mySubmit.onclick = function () {
  // 1. 直接判断复选框的 .checked 布尔值（无需多此一举写成 === true）
  if (myCheckBox.checked) {
    subResult.textContent = "你已勾选：订阅会员通知";
  } else {
    subResult.textContent = "你尚未勾选订阅";
  }

  // 2. 用互斥的 if / else if 链检查用户选择了哪种支付方式
  if (visaBtn.checked) {
    paymentResult.textContent = "当前支付方式：Visa";
  } else if (masterCardBtn.checked) {
    paymentResult.textContent = "当前支付方式：MasterCard";
  } else if (payPalBtn.checked) {
    paymentResult.textContent = "当前支付方式：PayPal";
  } else {
    paymentResult.textContent = "请先选择一种支付方式！";
  }
};
```

> [!WARNING]
> **Web 安全警示：永远不要把前端 `if` 校验或 `.checked` / `disabled` 当作安全防线！**
> 在浏览器里，用户对自己的运行环境拥有完全控制权：任何人都可以在 DevTools 控制台输入 `document.getElementById("myCheckBox").checked = true` 或直接绕过前端按钮向后端发送 HTTP 请求。前端条件判断仅用于**优化交互体验**；涉及权限认证、余额扣减、订单状态与协议同意的最终校验，**必须在服务端重新验证**。

---

## 五、三元运算符与 Switch 分支（Ternary & Switches，01:42:03–01:55:33）

### 5.1 三元运算符（Ternary Operator）

当你的逻辑仅仅是“根据一个条件，在两个值之间二选一并赋值”时，写 5 行 `if / else` 显得冗长。**三元运算符**将这一模式浓缩为单行表达式：

```text
condition ? exprIfTrue : exprIfFalse
```

它与 `if` 语句最本质的区别是：三元运算符是一个**表达式（Expression）**，本身会产出返回值，因此可以直接放在赋值右侧或模板字符串 `${...}` 中。

### 5.2 `switch` 语句：精确匹配、区间匹配与 `break` 穿透

当需要拿同一个变量和大量离散枚举值（如星期 1–7、HTTP 状态码、指令操作码）做比对时，`switch` 比一连串 `else if` 更清晰。

牢记 `switch` 的三条核心机制：
1. **底层使用严格相等 `===`**：`case "1":` 不会匹配数字 `1`；
2. **`break` 的必要性**：一旦命中某个 `case`，若未遇到 `break`（或 `return`），控制流会无视下一个 `case` 条件继续往下执行——这叫 **Fall-through（穿透）**。漏写 `break` 是经典 Bug，但**有意省略 `break`** 也常用于把多个条件合并执行同一段代码；
3. **`switch (true)` 区间技巧**：将 `switch` 表达式设为 `true`，在每个 `case` 后写布尔条件（如 `case testScore >= 90:`），即可优雅替代多段成绩评级 `else if`。

下面是完整的 Node.js 验证脚本：

```javascript
// ternary-and-switch.js —— 在终端执行: node ternary-and-switch.js

// 1. 三元运算符基础与折扣计算
let age = 21;
let message = age >= 18 ? "成年人" : "未成年人";

let purchaseAmount = 125;
let discount = purchaseAmount >= 100 ? 10 : 0; // 满 100 打九折（优惠 10%）
console.log(
  `身份: ${message}, 折后应付: $${purchaseAmount - purchaseAmount * (discount / 100)}`
);

// 2. 标准 switch 精确匹配
let day = 3;
let dayName;
switch (day) {
  case 1:
    dayName = "Monday";
    break;
  case 2:
    dayName = "Tuesday";
    break;
  case 3:
    dayName = "Wednesday";
    break;
  default:
    dayName = "Invalid day";
}
console.log(`day=${day} => ${dayName}`);

// 3. switch (true) 区间匹配（成绩等级评定）
let testScore = 87;
let letterGrade;
switch (true) {
  case testScore >= 90:
    letterGrade = "A";
    break;
  case testScore >= 80:
    letterGrade = "B";
    break;
  case testScore >= 70:
    letterGrade = "C";
    break;
  case testScore >= 60:
    letterGrade = "D";
    break;
  default:
    letterGrade = "F";
}
console.log(`score=${testScore} => 等级 ${letterGrade}`);

// 4. 有意利用 Fall-through 合并多个枚举分支
let role = "admin";
switch (role) {
  case "superadmin":
  case "admin": // superadmin 与 admin 共享同一段权限逻辑
    console.log("权限级别: 管理员通道");
    break;
  default:
    console.log("权限级别: 普通用户");
}
```

**Node.js 实际运行输出**：

```text
身份: 成年人, 折后应付: $112.5
day=3 => Wednesday
score=87 => 等级 B
权限级别: 管理员通道
```

### 5.3 控制流混淆初体验：嵌套三元与 `switch` 状态机分发器

掌握 `switch` 与三元运算符后，你已经能看懂真实前端逆向中最常见的代码保护手段之一——**控制流平坦化（Control-Flow Flattening，CFF）**。

正常代码是从上到下顺序执行的：
```javascript
let seed = 10;
seed = seed * 3 + 1;
let token = "SIG_" + seed;
console.log("CFF 还原输出:", token);
```

而商业 JS 混淆器（如 `javascript-obfuscator`）会把这 4 行代码切碎打乱顺序，塞进一个 `while (true) { switch (_order[_idx++]) { ... } break; }` 分发器中，使静态阅读变得极其痛苦：

```javascript
// cff-demo.js —— 教学级控制流平坦化（CFF）结构演示，可在 Node.js 直接运行
const _order = "2|0|3|1".split("|"); // 真实执行顺序隐藏在分发数组中: ["2", "0", "3", "1"]
let _idx = 0;                        // 状态机指令指针（Program Counter）
let token = "";
let seed = 0;

while (true) {
  // 每次循环按 _order 取出下一个要执行的块编号，并递增 _idx
  switch (_order[_idx++]) {
    case "0":
      seed = seed * 3 + 1;           // 第 2 步执行：10 * 3 + 1 = 31
      continue;                      // 跳过循环末尾的 break，进入下一轮分发
    case "1":
      console.log("CFF 还原输出:", token); // 第 4 步执行：打印 "SIG_31"
      continue;
    case "2":
      seed = 10;                     // 第 1 步执行：初始化 seed = 10
      continue;
    case "3":
      token = "SIG_" + seed;         // 第 3 步执行：拼接 "SIG_31"
      continue;
  }
  // 当 _order[_idx++] 越界返回 undefined，不匹配任何 case 时，跳出 switch 并执行 break 结束循环
  break;
}
```

**Node.js 实际运行输出**：

```text
CFF 还原输出: SIG_31
```

> [!TIP]
> **逆向视角衔接（拆解嵌套三元与 `switch` 平坦化的基本功）**：
> 1. **嵌套三元运算符**：前端压缩工具（如 Terser / esbuild）习惯把多层 `if / else if` 压成 `a ? r1 : b ? r2 : c ? r3 : r4`。阅读时只需把每个 `: ` 后面的新条件重新换行缩进，它就瞬间变回普通的 `else if` 链；
> 2. **`switch` 控制流平坦化**：看到 `while (true)` 包裹巨型 `switch` 且每条 `case` 结尾是 `continue`、末尾兜底一个 `break` 时，立刻识别它为 CFF 分发器！在静态分析（或后续编写 AST 自动化反混淆脚本）时，只要提取出顺序数组 `"2|0|3|1".split("|")`，按数组顺序把每个 `case` 体重新拼接起来，就能把“面条代码”完美还原为原始顺序逻辑。

---

## 课后动手小练习

### 练习 1：用统计学实证拆穿 `Math.round` 随机整数陷阱

很多初学者会把掷 6 面骰子（`[1, 6]`）错误地写成 `Math.round(Math.random() * 5) + 1`。请思考为什么这个写法不均匀，并用 Node.js 写一段循环 **60,000 次** 的对比测试，统计 `Math.floor(r * 6) + 1` 与 `Math.round(r * 5) + 1` 各点数出现的频次。

<details>
<summary>点击查看参考答案与解析</summary>

**数学原因解析**：
当 $r \in [0, 1)$ 时，$r \times 5 \in [0, 5)$。经 `Math.round()` 四舍五入后：
- 映射到 `0`（加 1 得点数 `1`）的区间仅为 $[0, 0.5)$，宽度只有 **`0.5`**（概率 $0.5/5 = 10\%$）；
- 映射到 `1, 2, 3, 4`（点数 `2, 3, 4, 5`）的区间分别是 $[0.5, 1.5)$、$[1.5, 2.5)$、$[2.5, 3.5)$、$[3.5, 4.5)$，宽度均为 **`1.0`**（概率 $20\%$）；
- 映射到 `5`（点数 `6`）的区间仅为 $[4.5, 5)$，宽度同样只有 **`0.5`**（概率 $10\%$）。

因此两端点（1 和 6）的概率仅为中间点数的一半！而 `Math.floor(r * 6) + 1` 把 $[0, 6)$ 严格均分为 6 段宽度相等的区间，每个点数概率精确为 $1/6 \approx 16.67\%$。

**Node.js 验证脚本**：

```javascript
const floorCounts = { 1: 0, 2: 0, 3: 0, 4: 0, 5: 0, 6: 0 };
const roundCounts = { 1: 0, 2: 0, 3: 0, 4: 0, 5: 0, 6: 0 };

for (let i = 0; i < 60000; i++) {
  const r = Math.random();
  floorCounts[Math.floor(r * 6) + 1]++;
  roundCounts[Math.round(r * 5) + 1]++;
}

console.log("Math.floor(r * 6) + 1 分布:", floorCounts);
console.log("Math.round(r * 5) + 1 分布:", roundCounts);
```

**实测典型输出**：

```text
Math.floor(r * 6) + 1 分布: { '1': 9941, '2': 9947, '3': 9995, '4': 10052, '5': 10111, '6': 9954 }
Math.round(r * 5) + 1 分布: { '1': 5973, '2': 11911, '3': 11999, '4': 12089, '5': 12084, '6': 5944 }
```

</details>

### 练习 2：修复顺序错乱的成绩评级代码并重构

下面这段评级代码在输入 `score = 95` 时竟然输出了 `"D"`。请找出原因，并用 **`switch (true)`** 重写等级判断，再用**三元运算符**额外计算一行是否及格（`>= 60` 为 `"通过"`，否则 `"补考"`）：

```javascript
let score = 95;
let grade;
if (score >= 60) {
  grade = "D";
} else if (score >= 70) {
  grade = "C";
} else if (score >= 80) {
  grade = "B";
} else if (score >= 90) {
  grade = "A";
} else {
  grade = "F";
}
console.log(grade);
```

<details>
<summary>点击查看参考答案与解析</summary>

**故障原因**：`if / else if` 链条从上到下按首次命中执行。把最宽松的条件 `score >= 60` 放在了最前面，导致 `95` 在第一条就命中 `"D"`，后续 `>= 70 / 80 / 90` 全部变成不可达死代码（Dead Code）。条件必须按**从最严格（高分）到最宽松（低分）**排列。

**重构参考代码**：

```javascript
let score = 95;
let grade;

switch (true) {
  case score >= 90:
    grade = "A";
    break;
  case score >= 80:
    grade = "B";
    break;
  case score >= 70:
    grade = "C";
    break;
  case score >= 60:
    grade = "D";
    break;
  default:
    grade = "F";
}

const status = score >= 60 ? "通过" : "补考";
console.log(`分数: ${score}, 等级: ${grade}, 状态: ${status}`);
// 输出 -> 分数: 95, 等级: A, 状态: 通过
```

</details>

### 练习 3：逆向热身——手工还原 `switch` 控制流平坦化片段

不借助 Node.js 执行，请你先手工追踪下面这段经过控制流平坦化处理的脚本：写出它的**真实顺序执行代码（5 行等价顺序代码）**，并推算出最终控制台输出的字符串；完成后再用 `node` 验证结果。

```javascript
const _flow = "3|1|4|0|2".split("|");
let _pc = 0;
let acc = 0;
let label = "";

while (true) {
  switch (_flow[_pc++]) {
    case "0":
      label = acc >= 20 ? "HIGH" : "LOW";
      continue;
    case "1":
      acc = Math.pow(acc, 2);
      continue;
    case "2":
      console.log(`结果: ${label}-${acc}`);
      continue;
    case "3":
      acc = 5;
      continue;
    case "4":
      acc -= 4;
      continue;
  }
  break;
}
```

<details>
<summary>点击查看参考答案与解析</summary>

1. **提取真实执行序列**：`_flow` 数组为 `["3", "1", "4", "0", "2"]`。
2. **按序号逐步展开还原**：
   - `case "3"`：`acc = 5;`
   - `case "1"`：`acc = Math.pow(acc, 2);` → `5 ** 2 = 25`
   - `case "4"`：`acc -= 4;` → `25 - 4 = 21`
   - `case "0"`：`label = acc >= 20 ? "HIGH" : "LOW";` → 因为 `21 >= 20` 为真，`label = "HIGH"`
   - `case "2"`：``console.log(`结果: ${label}-${acc}`);``
   - 下一轮 `_flow[5]` 为 `undefined`，跳出 `switch` 并执行 `break` 结束循环。
3. **还原后的等价顺序代码**：

```javascript
let acc = 5;
acc = Math.pow(acc, 2);
acc -= 4;
let label = acc >= 20 ? "HIGH" : "LOW";
console.log(`结果: ${label}-${acc}`);
```

4. **最终运行输出**：

```text
结果: HIGH-21
```

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[JavaScript 入门、变量、运算符、类型转换与常量](./01-js-basics-variables-and-types.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[字符串处理、方法链、逻辑运算符与严格相等](./03-strings-logic-and-strict-equality.md)

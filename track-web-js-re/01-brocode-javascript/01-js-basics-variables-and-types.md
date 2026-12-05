# 第 1 课：JavaScript 入门、变量、运算符、类型转换与常量（JavaScript Basics, Variables, Operators, Type Conversion & Constants）

> 📍 **当前位置**：[首页](../../README.md) › [🧭 通关向导](../../LEARNING-PATH.md) › [补充支线](../README.md) › [W.1 JavaScript 核心基础（语法 / DOM / 异步）](./README.md) › 第 1 / 16 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [补充支线：Web / JavaScript 逆向方向](../README.md) |
> | **所属课程** | [W.1 JavaScript 核心基础（语法 / DOM / 异步）— Bro Code JS](./README.md)（第 1 / 16 课） |
> | **原视频 / 课程直达链接** | [JavaScript Full Course for free（00:00:00–00:52:30）](https://www.youtube.com/watch?v=lfmg-EJ8gm4&t=0s)（作者：Bro Code） |
> | **时长 / 章节范围** | `00:00:00–00:52:30`（涵盖原视频第 #1–#6 节，约 52 分钟） |
> | **前置知识** | 零基础可学；具备基础计算机操作经验、了解最基本的 HTML 标签（如 `<h1>`、`<input>`、`<button>`）与 Chrome 浏览器即可 |
> | **资料溯源与严谨度标注** | 基于本集原视频元数据（Bro Code 公开时间戳目录）、ECMAScript (ES2023) 语言规范与 MDN 文档编写；文中所有示例代码与运行输出均经本地 Node.js 与标准浏览器行为核验，原视频逐帧屏幕演示细节请对照原视频 |

**本课涵盖的原视频精确时间戳小节**：

- `00:00:00` JavaScript tutorial for beginners 🌐
- `00:12:32` Variables 📦
- `00:25:20` Arithmetic operators ➕
- `00:33:47` Accept user input 💬
- `00:39:09` Type conversion 💱
- `00:44:48` Constants 🚫

---

## 本节学习目标

完成本课学习与动手练习后，你应当能够：

1. **搭建运行与调试环境**：能够通过“HTML + `<script>` + 浏览器 DevTools 控制台”以及本地 Node.js 两种方式执行 JavaScript，熟练使用 `console.log()` 与 `document.getElementById().textContent` 输出日志或修改页面文本。
2. **掌握变量与动态类型系统**：分清变量声明（Declaration）与赋值（Assignment），理解 JavaScript 的核心原始数据类型（`number`、`string`、`boolean`、`undefined`）以及模板字符串（Template Literals）与 `typeof` 运算符的用法。
3. **精准推演算术表达式**：熟练运用算术运算符（`+ - * / ** %`）、复合赋值运算符（`+=` 等）、前缀/后缀自增自减（`++x` 与 `x++`）及运算符优先级规则。
4. **处理用户输入与类型转换**：掌握 `window.prompt()` 与 HTML `<input>` 表单两种输入方式，彻底理解为什么表单读取结果恒为字符串，并能正确运用 `Number()`、`String()`、`Boolean()` 与 `const` 常量避开类型拼接陷阱。
5. **建立 Web 逆向初阶视角**：识别真实混淆前端脚本中常见的动态类型变化、隐式类型强制转换（如 `+x`、`!!x`）及 `const` 绑定与可变对象属性的差异。

---

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **JavaScript Engine (V8)** | JavaScript 引擎（如 Chrome 的 V8） | 负责解析、编译并执行 JS 代码的底层运行时，浏览器与 Node.js 均基于此类引擎 |
| **DOM (Document Object Model)** | 文档对象模型 | 浏览器将 HTML 文档解析成的内存对象树，JS 通过 `document` 对象读写页面元素 |
| **Variable Declaration** | 变量声明 | 使用 `let` 或 `const` 在当前作用域登记一个标识符名称（如 `let age;`） |
| **Assignment** | 变量赋值 | 使用 `=` 将某个具体值绑定到已声明的变量名上（如 `age = 25;`） |
| **Dynamic Typing** | 动态类型 | 变量本身没有固定类型，类型附着在值上；同一变量在运行期可先后保存数字和字符串 |
| **Primitive Data Type** | 原始数据类型 | 最基础、不可拆分的字面值类型，本课重点涉及 `number`、`string`、`boolean`、`undefined` |
| **Template Literal** | 模板字符串 | 使用反引号 `` ` `` 包裹、通过 `${expr}` 嵌入变量或表达式的字符串写法 |
| **Operator Precedence** | 运算符优先级 | 决定复杂表达式中先算哪一部分的规则（括号 → 幂运算 → 乘除取模 → 加减） |
| **Augmented Assignment** | 复合赋值运算符 | 将算术运算与赋值合二为一的简写，如 `x += 5` 等价于 `x = x + 5` |
| **Type Conversion / Coercion** | 显式类型转换 / 隐式强制转换 | 显式调用 `Number()`/`String()`/`Boolean()` 转换类型，或由运算符触发自动隐式转换 |
| **NaN (Not-a-Number)** | 非数字值 | 数值转换失败或非法数学运算产生的特殊 `number` 值，与任何值（含自身）比较均不相等 |
| **Constant (`const`)** | 常量绑定 | 声明时必须初始化、且后续禁止重新绑定指向的标识符，常用于数学常量与 DOM 元素引用 |

---

## 一、JavaScript 运行环境与第一段可交互代码（00:00:00）

### 1.1 JavaScript 在网页与逆向中的角色

现代网页由三层核心技术协同构成：

- **HTML**：定义页面的结构与内容骨架（标题、输入框、按钮等）；
- **CSS**：定义页面的视觉样式（颜色、字体、布局）；
- **JavaScript（JS）**：赋予页面逻辑与动态行为——响应按钮点击、校验输入、发起网络请求、计算接口签名、动态修改页面内容。

从执行架构看，浏览器加载 HTML 后会自上而下构建 DOM 树；当遇到 `<script src="index.js"></script>` 标签时，浏览器将脚本交由内置 JS 引擎（Chrome/Edge 为 **V8**，Firefox 为 **SpiderMonkey**，Safari 为 **JavaScriptCore**）执行。正因为 `<script>` 需要操作页面中的元素，工程实践中通常将 `<script>` 放在 `<body>` 末尾（或添加 `defer` 属性），确保 DOM 节点已解析完毕。

```mermaid
flowchart LR
    A["HTML 文档加载"] --> B["浏览器构建 DOM 树"]
    B --> C["加载并解析 script 脚本"]
    C --> D["JS 引擎 V8 执行代码"]
    D --> E["输出调试信息到 DevTools Console"]
    D --> F["通过 document API 修改页面 DOM"]
```

### 1.2 第一个完整网页脚本：`console.log`、`alert` 与 DOM 文本写入

在本地任意实验文件夹新建 `index.html` 与 `index.js` 两个文件，即可直接用浏览器打开复现（无需安装复杂脚手架）：

**`index.html`**：

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
  <meta charset="UTF-8" />
  <title>Lesson 01 - JS 入门演示</title>
</head>
<body>
  <!-- 预留两个空标签，等待 JavaScript 动态填充文本 -->
  <h1 id="myH1"></h1>
  <p id="myP"></p>

  <!-- 将 script 放在 body 末尾，确保上方元素已在 DOM 中就绪 -->
  <script src="index.js"></script>
</body>
</html>
```

**`index.js`**：

```javascript
// 单行注释：使用双斜杠，解释单行逻辑或临时屏蔽代码

/*
 * 多行注释：
 * 适用于文件头说明或大段逻辑解释
 */

// 1. 向浏览器开发者工具（F12 -> Console）输出调试日志
console.log("Hello, JavaScript!");
console.log("这是我的第一段逆向基础脚本");

// 2. 弹出模态提示框（学习阶段了解即可，实际开发会阻塞页面渲染）
// window.alert("这是一个弹窗提示！");

// 3. 根据元素的 id 查找 DOM 节点，并修改其纯文本内容（textContent）
document.getElementById("myH1").textContent = "欢迎进入 JavaScript 世界";
document.getElementById("myP").textContent = "本段文字由 JS 在浏览器运行期动态写入。";
```

**运行与观测步骤**：

1. 双击打开 `index.html`，页面上将立刻显示大标题“欢迎进入 JavaScript 世界”和正文段落。
2. 按下快捷键 `F12`（或右键页面选择 **Inspect / 检查**），切换到 **Console（控制台）** 面板，你将看到如下输出：

```text
Hello, JavaScript!
这是我的第一段逆向基础脚本
```

> [!TIP]
> **逆向视角衔接（Console 作为交互式 REPL 与 `textContent` 安全意识）**：
> 在 Web 逆向中，Chrome DevTools 的 **Console 面板**不仅是看日志的地方，更是一个能直接读写当前页面全局变量的交互式命令行（REPL）。你可以直接在控制台输入 `document.getElementById("myH1").textContent` 查看甚至临时改写页面文字。另外注意本例使用的是 `.textContent` 而非 `.innerHTML`——前者始终把赋值当作纯文本渲染，不会解析 HTML 标签，是防范 DOM 型 XSS（跨站脚本）的良好默认习惯。

---

## 二、变量与基础数据类型（Variables，00:12:32）

### 2.1 声明（Declaration）与赋值（Assignment）

可以把**变量（Variable）**想象成内存里带标签的储物盒：你可以先注册标签，再放入数据，也可以一步到位完成初始化。在现代 JavaScript（ES6+）中，可变变量使用关键字 `let` 声明：

```javascript
// 方式一：先声明，后赋值（声明后未赋值时，变量值为 undefined）
let x;
x = 100;

// 方式二：声明并同时初始化（推荐写法）
let age = 25;
```

同一个作用域内，不能用 `let` 重复声明同名变量，但可以随时通过 `=` 重新赋予新值。

### 2.2 核心原始数据类型与模板字符串

JavaScript 是一门**动态弱类型语言**：声明变量时不需要写 `int` 或 `string`，数据的类型由**具体的值**决定，且可以用内置运算符 `typeof` 随时探测。本课首先掌握最常用的四种原始类型：

1. **`number`（数值型）**：在 JavaScript 中，整数（如 `25`）与浮点数（如 `10.99`）底层**统一**采用 IEEE 754 双精度 64 位浮点数存储，它们的 `typeof` 结果都是 `"number"`。
2. **`string`（字符串）**：文本序列，可用单引号 `'...'`、双引号 `"..."` 或反引号 `` `...` `` 包裹。反引号称为**模板字符串（Template Literal）**，支持通过 `${变量或表达式}` 直接插值，可读性远优于传统的 `+` 拼接。
3. **`boolean`（布尔型）**：只有 `true`（真）和 `false`（假）两个字面量，是后续条件判断与开关状态的基石。
4. **`undefined`（未定义）**：变量已声明但尚未赋值时的默认占位值。

下面是可直接在本地终端使用 `node variables.js` 运行的完整实验脚本：

```javascript
// variables.js —— 在终端执行: node variables.js

// 1. number 类型：整数与小数同属 number
let age = 25;
let price = 10.99;
let gpa = 3.85;

// 2. string 类型：支持双引号、单引号与反引号模板字符串
let firstName = "Alice";
let email = "alice@example.com";

// 3. boolean 类型：用于表示开关、登录态、权限标志
let isOnline = true;

// 4. undefined 类型：仅声明未赋值
let notAssigned;

// 使用模板字符串 `${...}` 格式化输出，并用 typeof 检查类型
console.log(`姓名: ${firstName}, 类型: ${typeof firstName}`);
console.log(`年龄: ${age}, 价格: $${price}, GPA: ${gpa}, 类型: ${typeof price}`);
console.log(`在线状态: ${isOnline}, 类型: ${typeof isOnline}`);
console.log(`未赋值变量: ${notAssigned}, 类型: ${typeof notAssigned}`);

// 5. 演示 JavaScript 的动态类型特性：同一变量可切换为不同类型的值
let dynamicVar = 42;
console.log("动态变化前:", dynamicVar, typeof dynamicVar);

dynamicVar = "42"; // 从 number 重新赋值为 string
console.log("动态变化后:", dynamicVar, typeof dynamicVar);
```

**Node.js 实际运行输出**：

```text
姓名: Alice, 类型: string
年龄: 25, 价格: $10.99, GPA: 3.85, 类型: number
在线状态: true, 类型: boolean
未赋值变量: undefined, 类型: undefined
动态变化前: 42 number
动态变化后: 42 string
```

为了更直观地理解 `let` 的可变重新绑定与后续 `const` 的锁定绑定，可以参考下面的内存绑定示意图：

```text
变量标识符（作用域环境记录）          原始值（不可变字面值）
+-------------------------+        +-------------------+
| let dynamicVar          | -----> | 42       (number) |  <-- 初始绑定
|   (允许重新指向新值)     |  ===X  (断开旧绑定)
|                         | -----> | "42"     (string) |  <-- 重新赋值后
+-------------------------+        +-------------------+

+-------------------------+        +-------------------+
| const PI                | =====> | 3.14159  (number) |  <-- 绑定被锁定
|   (禁止重新赋值)         |   X    (尝试 PI = 3.14 将抛出 TypeError)
+-------------------------+        +-------------------+
```

---

## 三、算术运算符、复合赋值与运算符优先级（Arithmetic Operators，00:25:20）

### 3.1 基本算术与复合赋值运算符

算术运算由**操作数（Operands）**与**运算符（Operators）**组成。JavaScript 提供了 6 个核心算术运算符以及对应的复合赋值简写：

| 运算符 | 名称 | 示例 | 复合赋值写法 | 等价展开 |
| :---: | :--- | :--- | :---: | :--- |
| `+` | 加法（或字符串拼接） | `10 + 3` → `13` | `x += 3` | `x = x + 3` |
| `-` | 减法 | `10 - 3` → `7` | `x -= 3` | `x = x - 3` |
| `*` | 乘法 | `10 * 3` → `30` | `x *= 3` | `x = x * 3` |
| `/` | 除法（浮点除） | `10 / 4` → `2.5` | `x /= 4` | `x = x / 4` |
| `**` | 幂运算（指数） | `2 ** 4` → `16` | `x **= 2` | `x = x ** 2` |
| `%` | 取模（求余数） | `10 % 3` → `1` | `x %= 3` | `x = x % 3` |

> **提示**：不同于 C/C++ 或 Java 的整数除法，`10 / 4` 在 JavaScript 中直接得到精确小数 `2.5` 而非截断为 `2`。若需整除取整，将在下一课通过 `Math.floor()` 或 `Math.trunc()` 完成。

### 3.2 自增（`++`）与自减（`--`）：前缀 vs 后缀

对数值加 1 或减 1 时常用 `++` 和 `--`，但它们作为表达式参与赋值时，**写在变量前还是变量后**结果截然不同：

- **后缀 `a++`**：**先返回旧值**参与当前表达式，**再**把 `a` 加 1；
- **前缀 `++b`**：**先把 `b` 加 1**，**再返回新值**参与当前表达式。

### 3.3 运算符优先级（Operator Precedence）

当一条语句混用多种算术运算符时，JS 严格遵循以下由高到低的求值顺序（同优先级按从左到右结合，幂运算 `**` 按从右到左结合）：

1. **圆括号 `()`**（最高优先级，拿不准时务必显式加括号提升可读性）
2. **幂运算 `**`**
3. **乘法 `*`、除法 `/`、取模 `%`**（从左至右）
4. **加法 `+`、减法 `-`**（从左至右）

让我们通过一段完整 Node.js 代码验证以上所有运算与优先级推演：

```javascript
// arithmetic.js —— 在终端执行: node arithmetic.js

// 1. 复合赋值与基础算术
let students = 30;
students += 1;            // 30 + 1 = 31
students -= 2;            // 31 - 2 = 29
students *= 2;            // 29 * 2 = 58
let extraStudents = students % 4; // 58 除以 4 商 14 余 2
let powerResult = 2 ** 4;         // 2 的 4 次方 = 16

// 2. 后缀自增 vs 前缀自增
let a = 5;
let postInc = a++;        // postInc 拿到旧值 5，随后 a 变为 6
let b = 5;
let preInc = ++b;         // b 先变为 6，随后 preInc 拿到新值 6

// 3. 运算符优先级推演
// 先算 4 ** 2 = 16，再算 2 * 3 = 6，最后 1 + 6 + 16 = 23
let result1 = 1 + 2 * 3 + 4 ** 2;

// 先算 12 % 5 = 2 和 8 / 2 = 4，最后 2 + 4 = 6
let result2 = 12 % 5 + 8 / 2;

// 先算括号 (2 + 5) = 7，再算 2 ** 7 = 128，最后 6 / 128 = 0.046875
let result3 = 6 / 2 ** (2 + 5);

console.log({ students, extraStudents, powerResult });
console.log(`后缀 a++: postInc=${postInc}, a=${a}`);
console.log(`前缀 ++b: preInc=${preInc}, b=${b}`);
console.log({ result1, result2, result3 });
```

**Node.js 实际运行输出**：

```text
{ students: 58, extraStudents: 2, powerResult: 16 }
后缀 a++: postInc=5, a=6
前缀 ++b: preInc=6, b=6
{ result1: 23, result2: 6, result3: 0.046875 }
```

> [!TIP]
> **逆向视角衔接（算术运算符在签名算法与混淆数组索引中的常见套路）**：
> 在前端风控脚本或反爬虫签名逻辑中，你几乎每天都会遇到两类算术模式：
> 1. **取模 `%` 与数组循环查表**：如 `table[i % table.length]` 或字符串移位解密，用于防止索引越界或实现循环密钥异或；
> 2. **后缀自增索引 `arr[idx++]`**：压缩/混淆后的状态机和字节码解释器大量使用 `arr[idx++]` 一边读取当前操作码、一边把指令指针向前推进 1 格。分清 `idx++` 与 `++idx` 是在人肉步进（Single-step）还原加密流程时不算错偏移的关键！

---

## 四、获取用户输入：弹窗与 HTML 表单（Accept User Input，00:33:47）

网页程序不能只处理写死的变量，还需要接收来自用户的数据。Bro Code 课程中演示了两种最经典的方式：

### 4.1 简易方式：`window.prompt()`

```javascript
// 弹出带输入框的浏览器原生对话框，阻塞页面直至用户点击“确定”或“取消”
let username = window.prompt("请输入你的用户名：");
console.log("用户输入:", username);
```

- 点击**确定**：返回用户输入的**字符串**（即使什么都不填，也返回空字符串 `""`；即使输入 `123`，返回的也是 `"123"`）；
- 点击**取消**：返回特殊空值 `null`。

`window.prompt()` 适合快速做教学原型，但在真实网站中样式不可定制且会阻塞线程，因此生产环境普遍采用 HTML 表单方式。

### 4.2 工程方式：HTML `<input>` + `<button>` 交互

将 `<input>` 文本框、`<button>` 提交按钮与 JS 事件处理函数连接起来，是目前所有 Web 应用收集输入的基本范式。

**`user-input.html`**：

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
  <meta charset="UTF-8" />
  <title>用户输入演示</title>
</head>
<body>
  <h1 id="welcomeTitle">欢迎访问</h1>

  <!-- label 的 for 属性与 input 的 id 对应，点击文字即可聚焦输入框 -->
  <label for="usernameInput">用户名：</label>
  <input id="usernameInput" type="text" placeholder="例如：Alice" />
  <button id="submitBtn">提交</button>

  <script src="user-input.js"></script>
</body>
</html>
```

**`user-input.js`**：

```javascript
// 提前声明用于保存用户名的变量
let username;

// 为按钮绑定点击事件回调函数（当用户点击 submitBtn 时自动触发）
document.getElementById("submitBtn").onclick = function () {
  // 读取输入框的 .value 属性（注意：表单元素的文本值是 .value，而不是 .textContent）
  username = document.getElementById("usernameInput").value;

  // 在控制台打印捕获到的值及其类型
  console.log("捕获用户名:", username, "类型:", typeof username);

  // 将欢迎语实时更新到页面 <h1> 元素中
  document.getElementById("welcomeTitle").textContent = `你好，${username}！`;
};
```

**浏览器交互观测**：在输入框中键入 `ReverseLearner` 并点击“提交”按钮后，页面标题会瞬间变为 `你好，ReverseLearner！`，同时 DevTools Console 打印 `捕获用户名: ReverseLearner 类型: string`。

---

## 五、类型转换：显式转换与隐式陷阱（Type Conversion，00:39:09）

### 5.1 为什么必须做类型转换？

无论是 `window.prompt()` 还是 HTML `<input>`（哪怕设置了 `type="number"`），JavaScript 从用户输入中读出来的 `.value` **永远是 `string` 类型**！

假设用户输入年龄 `"25"`，如果你直接写 `age += 1`，JavaScript 会把 `+` 解释为**字符串拼接**，结果变成荒谬的 `"251"` 而不是数学上的 `26`！因此，在参与数值计算前必须进行**显式类型转换（Explicit Type Conversion）**。

### 5.2 三大显式转换函数：`Number()`、`String()`、`Boolean()`

下面通过一段完整的 Node.js 脚本，系统测试常见边界值在三种转换函数下的精确表现：

```javascript
// type-conversion.js —— 在终端执行: node type-conversion.js

// 1. 复现经典“字符串拼接”Bug 与修复方式
let userAgeStr = "25"; // 模拟从 prompt() 或 input.value 读取的字符串
console.log("未转换拼接:", userAgeStr + 1, typeof (userAgeStr + 1)); // "251"

let userAgeNum = Number(userAgeStr); // 显式转为 number
console.log("Number转换后:", userAgeNum + 1, typeof (userAgeNum + 1)); // 26

// 2. 系统测试各种边界输入在 Number() / String() / Boolean() 下的转换结果
const samples = ["pizza", "0", "", "3.14", undefined, null, 0, 1];

for (const val of samples) {
  console.log(
    JSON.stringify(val),
    "=> Number:", Number(val),
    "| String:", JSON.stringify(String(val)),
    "| Boolean:", Boolean(val)
  );
}

// 3. 探测 NaN 的怪异特性
console.log(
  "typeof NaN:", typeof NaN,
  "| NaN === NaN:", NaN === NaN,
  "| Number.isNaN(NaN):", Number.isNaN(NaN)
);
```

**Node.js 实际运行输出**：

```text
未转换拼接: 251 string
Number转换后: 26 number
"pizza" => Number: NaN | String: "pizza" | Boolean: true
"0" => Number: 0 | String: "0" | Boolean: true
"" => Number: 0 | String: "" | Boolean: false
"3.14" => Number: 3.14 | String: "3.14" | Boolean: true
undefined => Number: NaN | String: "undefined" | Boolean: false
null => Number: 0 | String: "null" | Boolean: false
0 => Number: 0 | String: "0" | Boolean: false
1 => Number: 1 | String: "1" | Boolean: true
typeof NaN: number | NaN === NaN: false | Number.isNaN(NaN): true
```

把上述关键规律浓缩为一张速查记忆表：

| 原始值 | `Number(x)` | `String(x)` | `Boolean(x)` | 关键规律解读 |
| :--- | :---: | :---: | :---: | :--- |
| `"pizza"` | `NaN` | `"pizza"` | `true` | 非数字文本无法解析为数，但非空字符串为真值（Truthy） |
| `"0"` | `0` | `"0"` | `true` | **重点**：非空字符串 `"0"` 转布尔是 `true`，不是 `false`！ |
| `""`（空串） | `0` | `""` | `false` | 空字符串转数字为 `0`，转布尔为假值（Falsy） |
| `undefined` | `NaN` | `"undefined"` | `false` | 未定义值转数字得 `NaN`，常用于排查未初始化参数 |
| `null` | `0` | `"null"` | `false` | 空对象占位转数字得 `0` |
| `0` | `0` | `"0"` | `false` | 数值 `0`（以及 `-0`、`NaN`）转布尔为 `false`；其余非零数均为 `true` |

> [!WARNING]
> **常见坑点与避坑指南（类型转换三大雷区）**：
> 1. **`+` 与 `-` 的不对称隐式转换**：`"10" + 5` 会拼接成 `"105"`，而 `"10" - 5`、`"10" * 2` 则会隐式把 `"10"` 转为数字算出 `5` 和 `20`。千万不要依赖这种隐式行为，对用户输入一律显式调用 `Number()`。
> 2. **`NaN` 的判断陷阱**：`typeof NaN` 竟然返回 `"number"`，且 `NaN === NaN` 结果为 `false`！永远不要用 `x === NaN` 判断转换是否失败，正确写法是使用 `Number.isNaN(x)`。
> 3. **非空字符串恒为真值**：`Boolean("false")` 与 `Boolean("0")` 全部返回 `true`！在表单校验中，判断用户是否输入了内容可以直接用 `Boolean(inputStr)`（空串 `""` 为 `false`，有文字为 `true`），但判断开关字符串 `"false"` 时必须显式做字符串比对。

### 5.3 隐式类型转换在压缩与混淆脚本中的常见写法

除了显式调用 `Number()`、`String()`、`Boolean()` 外，JavaScript 的一元与二元运算符（`+`、`!`、`-`）同样会触发隐式类型转换。在常规业务开发中我们应尽量避免晦涩的隐式转换，但在阅读线上压缩代码与前端逆向分析时，识别这些简写则是必备技能。

> [!TIP]
> **逆向视角衔接（隐式类型强制转换是 JS 混淆的“瑞士军刀”）**：
> 在阅读经过 Webpack/Terser 压缩或 JSFuck / AAEncode 混淆的脚本时，你会频繁看到大量省略函数名的**隐式转换简写**：
> - `!!x`：等价于 `Boolean(x)`（两次逻辑非强转布尔，压缩器极爱用，省去 7 个字符）；
> - `+x` 或 `x - 0`：等价于 `Number(x)`（一元加号把字符串/布尔/时间戳快速转成数字，如 `+new Date()` 获取毫秒时间戳）；
> - `x + ""`：等价于 `String(x)`；
> - 极端混淆（如 JSFuck）甚至只利用 `[]`、`!`、`+` 的类型转换规则拼出所有数字和字符，例如 `+[]` 得 `0`，`+!+[]` 得 `1`，`(![] + [])` 把 `false` 转成字符串 `"false"` 再按索引取字符！理解本节的类型转换表，你就已经看穿了这类无字母混淆的底层原理。

---

## 六、常量（Constants，00:44:48）与综合实战：圆周长计算器

### 6.1 为什么优先使用 `const`？

在工程开发中，并非所有变量都应该允许被中途修改。例如数学常数 $\pi$、接口根地址、页面固定 DOM 节点的引用，一旦被后续误操作覆盖，就可能导致极难追踪的逻辑 Bug。

使用 **`const`（Constant）** 声明常量具有两个硬性约束：
1. **声明时必须立即赋值**（写成 `const PI;` 会直接报语法错误 `SyntaxError`）；
2. **禁止重新赋值**（运行期尝试 `PI = 3.14;` 会立刻抛出 `TypeError: Assignment to constant variable.`）。

> **命名约定**：对于原始类型的纯常量（如 `PI`、`MAX_RETRY`），社区习惯使用**全大写加下划线**（`UPPER_SNAKE_CASE`）；对于保存 DOM 元素或对象引用的 `const`（如 `const submitBtn = ...`），仍沿用小驼峰命名（`camelCase`）。

### 6.2 `const`、`let` 与历史遗留 `var` 对比

逆向老旧网站或经 Babel 转译的 ES5 脚本时，你还会频繁看到 `var` 关键字。先建立清晰对比，后续课程（第 5 课作用域）会再展开细节：

| 特性 | `const`（现代首选） | `let`（需修改时使用） | `var`（历史遗留 / 转译产物） |
| :--- | :---: | :---: | :---: |
| 是否允许重新赋值 | ❌ 不允许 | ✅ 允许 | ✅ 允许 |
| 是否允许同作用域重复声明 | ❌ 报错 | ❌ 报错 | ✅ 允许（易覆盖原变量） |
| 作用域范围 | 块级作用域 `{ ... }` | 块级作用域 `{ ... }` | 函数作用域 / 全局作用域 |
| 全局声明是否挂到 `window` | ❌ 不会 | ❌ 不会 | ✅ 会成为 `window.xxx` 属性 |

> [!WARNING]
> **避坑：`const` 锁住的是“变量绑定”，不是对象内部属性！**
> 当 `const` 指向一个原始值（如 `const PI = 3.14159`）时，它确实完全不可变；但当 `const` 指向对象或数组（如 `const config = { port: 8080 }`）时，你不能执行 `config = {}` 替换整个对象，却**依然可以修改其内部属性**（`config.port = 9090`）。在做 JS 逆向调试或编写配置模块时务必牢记这一点。

### 6.3 Node.js 验证 `const` 行为与完整圆周长实战

先用 Node.js 验证 `const` 的报错机制与对象属性可变性：

```javascript
// constants-demo.js —— 在终端执行: node constants-demo.js

const PI = 3.14159; // 原始常量采用全大写命名
let radius = 10;
let circumference = 2 * PI * radius;
console.log(`半径为 ${radius} 的圆周长 = ${circumference.toFixed(2)}`);

// 尝试重新给 const 赋值，使用 try/catch 捕获并观察异常信息
try {
  PI = 3.14;
} catch (err) {
  console.log("重赋值 const 捕获异常:", err.name + ":", err.message);
}

// 演示 const 对象引用本身不可重绑，但内部属性允许修改
const config = { host: "127.0.0.1", port: 8080 };
config.port = 9090;
console.log("const 对象属性可变:", config);
```

**Node.js 实际运行输出**：

```text
半径为 10 的圆周长 = 62.83
重赋值 const 捕获异常: TypeError: Assignment to constant variable.
const 对象属性可变: { host: '127.0.0.1', port: 9090 }
```

最后，把本课全部 6 个章节（DOM 交互 + `let` + 算术运算 + `<input>` 获取输入 + `Number()` 类型转换 + `const` 常量）融合为一个完整可运行的网页版**圆周长计算器**（对应原视频 `00:44:48` 实战）：

**`circumference.html`**：

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
  <meta charset="UTF-8" />
  <title>圆周长计算器</title>
</head>
<body>
  <h1>输入圆的半径计算周长</h1>
  <label for="radiusInput">半径 (cm)：</label>
  <input id="radiusInput" type="text" placeholder="例如：10" />
  <button id="calcBtn">计算周长</button>
  <h3 id="resultDisplay">等待输入...</h3>

  <script src="circumference.js"></script>
</body>
</html>
```

**`circumference.js`**：

```javascript
// 定义不可变的数学常量 PI
const PI = 3.14159;

// 缓存高频访问的 DOM 元素引用（引用本身不改变，用 const）
const radiusInput = document.getElementById("radiusInput");
const calcBtn = document.getElementById("calcBtn");
const resultDisplay = document.getElementById("resultDisplay");

// 绑定按钮点击事件
calcBtn.onclick = function () {
  // 1. 读取输入框字符串，并显式转换为 number
  let radius = Number(radiusInput.value);

  // 2. 防御性校验：若用户输入了非数字文本（如 "abc"），Number() 会返回 NaN
  if (Number.isNaN(radius) || radius < 0) {
    resultDisplay.textContent = "请输入有效的非负数字！";
    return;
  }

  // 3. 计算周长 C = 2 * PI * r，保留两位小数并写回页面
  let circumference = 2 * PI * radius;
  resultDisplay.textContent = `圆周长为：${circumference.toFixed(2)} cm`;
};
```

---

## 课后动手小练习

### 练习 1：表达式优先级与类型转换心算挑战

不要先跑代码，请手动写出以下 5 个表达式的**求值结果**以及对应的 `typeof` 类型，随后用 `node` 验证你的答案：

```javascript
1. "10" + 5
2. "10" - 5
3. Boolean("0")
4. 1 + 2 * 3 ** 2 % 5
5. Number("") + true
```

<details>
<summary>点击查看参考答案与解析</summary>

1. `"10" + 5` → **`"105"`**（`string`）：`+` 任一侧为字符串时触发字符串拼接。
2. `"10" - 5` → **`5`**（`number`）：`-` 仅支持数值运算，会隐式将 `"10"` 转为 `10`。
3. `Boolean("0")` → **`true`**（`boolean`）：任何非空字符串（包括 `"0"`、`"false"`、`" "`）都是真值。
4. `1 + 2 * 3 ** 2 % 5` → **`4`**（`number`）：
   - 先算幂运算：`3 ** 2 = 9`
   - 乘除取模同级从左到右：`2 * 9 = 18`，接着 `18 % 5 = 3`
   - 最后加法：`1 + 3 = 4`
5. `Number("") + true` → **`1`**（`number`）：`Number("")` 得 `0`，布尔 `true` 参与数值加法时隐式转为 `1`，故 `0 + 1 = 1`。

验证命令：

```javascript
console.log("10" + 5, typeof ("10" + 5));
console.log("10" - 5, typeof ("10" - 5));
console.log(Boolean("0"), typeof Boolean("0"));
console.log(1 + 2 * 3 ** 2 % 5, typeof (1 + 2 * 3 ** 2 % 5));
console.log(Number("") + true, typeof (Number("") + true));
```

</details>

### 练习 2：排错实战——修复“拼字符串”的含税总价计算器

下面是一段有 3 处典型新手缺陷的代码（点击按钮后把单价 `100` 和运费 `15` 算成了 `10015`，税率也被意外篡改）。请指出所有问题并写出修复后的版本：

```javascript
let TAX_RATE = 0.1;
document.getElementById("payBtn").onclick = function () {
  let price = document.getElementById("priceInput").value;
  let shipping = document.getElementById("shippingInput").value;
  TAX_RATE = 0.5; // 某处误改了税率
  let subtotal = price + shipping;
  let total = subtotal * (1 + TAX_RATE);
  document.getElementById("out").textContent = "总价: " + total;
};
```

<details>
<summary>点击查看参考答案与解析</summary>

**存在的 3 处缺陷**：
1. `TAX_RATE` 属于业务常量，误用 `let` 导致后续代码将其意外修改为 `0.5`；应改用 `const TAX_RATE = 0.1;` 保护。
2. `price` 与 `shipping` 直接来自 `<input>.value`，类型为 `string`，执行 `price + shipping` 时发生了字符串拼接（`"100" + "15" === "10015"`），必须用 `Number()` 显式转换。
3. 缺少 `Number.isNaN()` 输入校验，若输入非数字文本会输出 `总价: NaN`。

**修复后的参考代码**：

```javascript
const TAX_RATE = 0.1;

document.getElementById("payBtn").onclick = function () {
  const price = Number(document.getElementById("priceInput").value);
  const shipping = Number(document.getElementById("shippingInput").value);

  if (Number.isNaN(price) || Number.isNaN(shipping)) {
    document.getElementById("out").textContent = "错误：请输入有效数字";
    return;
  }

  const subtotal = price + shipping;
  const total = subtotal * (1 + TAX_RATE);
  document.getElementById("out").textContent = `总价: ${total.toFixed(2)}`;
};
```

</details>

### 练习 3：逆向热身——手工还原隐式类型转换混淆片段

在分析混淆 JS 代码时，经常会见到仅用符号拼出的常量值。请先根据本课所学的类型转换规律，手工推导下面三个表达式的结果，再打开 Chrome Console 或 Node.js 核对：

```javascript
// 表达式 A
+[+!+[] + !+[]]

// 表达式 B
(![] + [])[+!+[]]

// 表达式 C
!!"false" === !!"true"
```

<details>
<summary>点击查看参考答案与解析</summary>

- **表达式 A**：结果是数字 **`2`**
  - 空数组 `[]` 经一元加号 `+[]` 隐式转数字得 `0`；
  - `!0` 得 `true`；
  - `+true` 得 `1`，因此 `!+[]` 是 `true`，`+!+[]` 是 `1`；
  - `1 + true` 发生数值加法得 `2`，放入单元素数组 `[2]` 后再加一元 `+`，`+[2]` 转为数字 **`2`**。

- **表达式 B**：结果是字符 **`"a"`**
  - 对象/数组均为真值，所以 `![]` 为 `false`；
  - `false + []` 触发字符串拼接（空数组转字符串为 `""`），得到字符串 `"false"`；
  - 索引 `[+!+[]]` 按上题推算为 `[1]`，取 `"false"` 的第 1 号下标字符（从 0 计数），即 **`"a"`**！

- **表达式 C**：结果是 **`true`**
  - `"false"` 与 `"true"` 都是非空字符串，经双重取反 `!!`（等价于 `Boolean()`）后全为 `true`，因此 `true === true` 返回 **`true`**。

> 以后在逆向脚本里再看到类似 `(![]+[])[+!+[]]` 的天书符号，不必惊慌——它本质上只是利用 JS 隐式类型转换拼出来的普通数字或字母，直接在隔离的 Node/Console 沙箱中拆解求值即可秒懂。

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：本课起点（[查看通关向导](../../LEARNING-PATH.md)） ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[Math 对象、随机数与条件分支](./02-math-random-and-conditionals.md)

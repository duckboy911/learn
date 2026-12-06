# 第 6 课：数组、展开运算符（Spread）与剩余参数（Rest）（Arrays, Spread & Rest）

> 📍 **当前位置**：[首页](../../README.md) › [🧭 通关向导](../../LEARNING-PATH.md) › [补充支线](../README.md) › [W.1 JavaScript 核心基础（语法 / DOM / 异步）](./README.md) › 第 6 / 16 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [补充支线：Web / JavaScript 逆向方向](../README.md) |
> | **所属课程** | [W.1 JavaScript 核心基础（语法 / DOM / 异步）— Bro Code JS](./README.md)（第 6 / 16 课） |
> | **原视频 / 课程直达** | [Bro Code — JavaScript Full Course for free 🌐 (03:23:28–04:10:49)](https://www.youtube.com/watch?v=lfmg-EJ8gm4&t=12208s) |
> | **时长 / 章节范围** | `03:23:28–04:10:49`（约 47 分钟） |
> | **前置知识** | 已完成本系列第 1–5 课（循环、`Math.random()`、字符串拼接、函数声明与变量作用域） |
> | **资料溯源与严谨度** | 基于 Bro Code 原视频公开时间戳大纲、ECMAScript (ES6+) 数组与可变参数规范编写；所有数组操作、展开/剩余参数实验、骰子模拟与密码生成器输出均在本地 Node.js v18.19.1 实测验证，浏览器页面渲染遵循标准 HTML5/ES6，原视频逐帧界面素材细节请对照原视频 |

**本课涵盖的 Bro Code JavaScript 原视频精确时间戳小节：**
- `03:23:28` Arrays 🗃
- `03:31:33` Spread operator 📖
- `03:36:27` Rest parameters 🗄
- `03:44:32` ⭐ Dice Roller program 🎲
- `03:58:44` ⭐ Random password generator 🔑

---

## 本节学习目标

学完本课后，你将能够：

1. 熟练运用 JavaScript 数组的索引读写、首尾增删（`push` / `pop` / `unshift` / `shift`）、查找（`indexOf`）、长度属性（`length`）、排序（`sort` / `reverse`）以及 `for` / `for...of` 遍历方式。
2. 彻底分清 `...` 在不同语法位置上的相反作用：**展开运算符（Spread Operator）**将可迭代对象“拆包”，**剩余参数（Rest Parameters）**将多个离散实参“打包”成真数组。
3. 识别数组“引用赋值 vs 浅拷贝”以及 `sort()` 默认按字典序排序这两类高频 Bug，并掌握正确避坑写法。
4. 独立构建「多骰子投掷器（Dice Roller）」与「随机密码生成器（Random Password Generator）」两个实战项目。
5. 从 Web 逆向与安全防御视角出发：快速识别混淆 JS 中的**字符串数组表与旋转逻辑**，用 `...args` 编写通用函数日志 Hook 包装器，并理解教学用 `Math.random()` 与密码学安全随机数（CSPRNG）的本质区别。

---

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **Array** | 数组 | 可在单个变量名下按顺序存储多个值的容器结构（如 `["apple", "orange", "banana"]`） |
| **Zero-based Indexing** | 零基索引 | 数组下标从 `0` 开始编号，最后一个元素的下标是 `arr.length - 1`；越界读取返回 `undefined` |
| **Mutable Method** | 原地修改方法 | 直接改变原数组内容的方法（如 `push`、`pop`、`shift`、`unshift`、`sort`、`reverse`） |
| **Iterable** | 可迭代对象 | 能被 `for...of` 或展开运算符 `...` 逐项拆解的数据结构，常见的有数组（Array）和字符串（String） |
| **Spread Operator (`...`)** | 展开运算符 | 出现在数组字面量或函数调用实参处，把一个数组或字符串“打散”成多个独立元素 |
| **Rest Parameters (`...args`)** | 剩余参数 | 出现在函数定义形参末尾，把调用方传入的任意数量实参“收集”为一个真正的数组 |
| **Reference Type** | 引用类型 | 数组属于对象/引用类型；`const b = a` 只复制内存引用而非内容，改 `b` 会同时改变 `a` |
| **Shallow Copy** | 浅拷贝 | 用 `[...arr]` 复制出一层新数组，顶层元素独立，但如果数组里套了对象/子数组，内层仍共享引用 |
| **Lexicographical Sort** | 字典序排序 | JS `arr.sort()` 的默认行为：先把元素转成字符串再按 UTF-16 编码比较，导致 `"100"` 排在 `"25"` 前面 |
| **PRNG** | 伪随机数生成器 | Pseudo-Random Number Generator，如 `Math.random()`，速度快但内部状态可预测，仅适合游戏或模拟 |
| **CSPRNG** | 密码学安全伪随机数生成器 | Cryptographically Secure PRNG，如 `crypto.getRandomValues()` / `crypto.randomInt()`，用于密钥与真实密码 |
| **String Array Obfuscation** | 字符串数组混淆 | JS 混淆器常见手法：把全篇源码里的关键字符串抽进一个大数组并做移位旋转，调用时按索引取回 |

---

## 一、JavaScript 数组核心操作与遍历（Arrays — `03:23:28`）

### 1.1 数组的读写与首尾增删

数组（Array）用方括号 `[...]` 定义，能够按顺序存放任意数量的值。和 C 语言不同，JavaScript 数组长度是**动态伸缩**的，不需要提前指定容量；访问越界下标（如长度为 3 却读 `fruits[10]`）也不会触发段错误或内存越界读写，而是安全地返回 `undefined`。

四个最核心的原地增删方法可以按“操作位置”成对记忆：

| 操作位置 | 添加元素 | 删除并返回该元素 |
| :--- | :--- | :--- |
| **数组末尾（尾部）** | `arr.push(x)` | `arr.pop()` |
| **数组开头（头部）** | `arr.unshift(x)` | `arr.shift()` |

另外两个高频查询属性/方法：
- `arr.length`：返回当前元素个数。
- `arr.indexOf(target)`：返回 `target` 首次出现的下标；**找不到时返回 `-1`**（常用于判断是否包含某元素）。

### 1.2 遍历与排序实测（Node.js 实测）

将以下代码保存为 `arrays_demo.js` 并运行 `node arrays_demo.js`：

```javascript
// ==========================================
// 实验 1：数组增删改查、遍历与排序陷阱
// ==========================================

let fruits = ["apple", "orange", "banana"];

// 1. 尾部追加与头部插入（都会原地修改 fruits）
fruits.push("coconut");
fruits.unshift("mango");
console.log("添加后:", fruits);

// 2. 尾部弹出与头部移除（返回被移除的元素）
const removedEnd = fruits.pop();
const removedStart = fruits.shift();
console.log("pop 移除:", removedEnd, "| shift 移除:", removedStart);
console.log("当前数组:", fruits, "| 长度:", fruits.length);

// 3. indexOf 查找元素位置（不存在返回 -1）
console.log("banana 索引:", fruits.indexOf("banana"), "| kiwi 索引:", fruits.indexOf("kiwi"));

// 4. 现代遍历写法：for...of 直接取出每个元素值（不需要手写下标 i）
for (const fruit of fruits) {
    console.log("水果:", fruit);
}

// 5. 字符串按字母顺序排序后反转（注意：sort 与 reverse 均原地修改数组）
fruits.sort().reverse();
console.log("倒序排序后:", fruits);

// 6. 经典大坑：直接对数字数组调用 sort() 会按字符串字典序排序！
const nums = [100, 25, 3, 40];
console.log("默认 sort() 的坑:", [...nums].sort());
// 正确写法：传入数值比较函数 (a, b) => a - b
console.log("数值升序 sort():", [...nums].sort((a, b) => a - b));
```

本地 Node.js（`v18.19.1`）实测输出：

```text
添加后: [ 'mango', 'apple', 'orange', 'banana', 'coconut' ]
pop 移除: coconut | shift 移除: mango
当前数组: [ 'apple', 'orange', 'banana' ] | 长度: 3
banana 索引: 2 | kiwi 索引: -1
水果: apple
水果: orange
水果: banana
倒序排序后: [ 'orange', 'banana', 'apple' ]
默认 sort() 的坑: [ 100, 25, 3, 40 ]
数值升序 sort(): [ 3, 25, 40, 100 ]
```

> [!TIP]
> **逆向视角衔接：一眼识破混淆 JS 的“字符串数组大表 + `push(shift())` 旋转”**
> 以后你在真实网页或 CTF 题目里打开混淆过的 `.js` 文件，十有八九第一眼就会看到类似这样的开头：
> ```javascript
> const _0xTable = ["hello", "world", "sign", "token"];
> for (let i = 0; i < 2; i++) {
>     _0xTable.push(_0xTable.shift()); // 从头部取出一个元素，塞到数组尾部 -> 循环左移！
> }
> // 旋转 2 次后：_0xTable 变成 ["sign", "token", "hello", "world"]，_0xTable[0] 就是 "sign"
> ```
> 这正是主流混淆工具（如 `javascript-obfuscator`）最经典的**字符串数组旋转（String Array Rotation）**套路：先用 `shift()` 弹出队首，再用 `push()` 压入队尾，不断打乱原始下标，让静态看代码的分析者无法直接通过源码里的数组字面量对齐索引。学会了 `push` 和 `shift`，你一眼就能认出这是在“转表”，在旋转结束后的下一行下个断点（或在安全沙箱静态求值），就能立刻拿到还原后的明文字符串映射表！

---

## 二、展开运算符（Spread）与剩余参数（Rest）（`03:31:33` & `03:36:27`）

这两个特性都长得一模一样——都是三个点 `...`，但**出现的位置不同，方向截然相反**：
- **展开运算符（Spread Operator）** = **拆包（Unpack）**：把一个“打包好的”数组或字符串，拆成零散的独立元素。常用于**函数调用传参**或**数组字面量拷贝/合并**。
- **剩余参数（Rest Parameters）** = **打包（Pack）**：写在**函数定义的参数列表里**，把调用方传进来的任意多个零散实参，打包成一个真正的数组。

下面的流程图直观对比了 `...` 的“拆包”与“打包”两种方向：

```mermaid
flowchart LR
    subgraph Spread["展开运算符 Spread (拆包)"]
        A1["数组 [1, 2, 3, 4, 5]"] --> A2["...numbers 拆成独立实参"]
        A2 --> A3["Math.max(1, 2, 3, 4, 5) 返回 5"]
    end
    subgraph Rest["剩余参数 Rest (打包)"]
        B1["离散调用 sum(1, 2, 3, 4)"] --> B2["function sum(...numsArg) 打包"]
        B2 --> B3["函数内收到真数组 [1, 2, 3, 4]，sum 返回 10"]
    end
```

### 2.1 Spread 与 Rest 综合代码实验（Node.js 实测）

将以下代码保存为 `spread_rest_demo.js` 并运行 `node spread_rest_demo.js`：

```javascript
// ==========================================
// 实验 2：展开运算符 (Spread) 与剩余参数 (Rest)
// ==========================================

// --- 一、Spread 展开运算符（拆包）---
const numbers = [1, 2, 3, 4, 5];

// Math.max 只接受独立数字参数，直接传数组会得到 NaN
console.log("Math.max(numbers):", Math.max(numbers));
// 用 ...numbers 把数组拆成 Math.max(1, 2, 3, 4, 5)
console.log("Math.max(...numbers):", Math.max(...numbers));
console.log("Math.min(...numbers):", Math.min(...numbers));

// 展开字符串：把每个字符拆进数组，再用 "-" 拼接
const username = "Bro Code";
const letters = [...username].join("-");
console.log('[..."Bro Code"].join("-"):', letters);

// 数组浅拷贝与合并（不修改原数组）
const fruits = ["apple", "orange", "banana"];
const vegetables = ["carrots", "celery", "potatoes"];
const foods = [...fruits, ...vegetables, "eggs", "milk"];
console.log("合并后的 foods:", foods);

// --- 二、Rest 剩余参数（打包）---
// 不管调用方传 2 个还是 100 个数字，...numsArg 都会收集成一个数组
function sum(...numsArg) {
    let total = 0;
    for (const n of numsArg) {
        total += n;
    }
    return total;
}

function getAverage(...numsArg) {
    if (numsArg.length === 0) return 0;
    // 组合技：内部再用 Spread 把数组拆开传给 sum(...)
    return sum(...numsArg) / numsArg.length;
}

function combineStrings(...strings) {
    return strings.join(" ");
}

console.log("sum:", sum(1, 2, 3, 4));
console.log("avg:", getAverage(75, 100, 85, 90, 50));
console.log("combine:", combineStrings("Mr.", "Spongebob", "Squarepants", "III"));
```

本地 Node.js（`v18.19.1`）实测输出：

```text
Math.max(numbers): NaN
Math.max(...numbers): 5
Math.min(...numbers): 1
[..."Bro Code"].join("-"): B-r-o- -C-o-d-e
合并后的 foods: [
  'apple',    'orange',
  'banana',   'carrots',
  'celery',   'potatoes',
  'eggs',     'milk'
]
sum: 10
avg: 80
combine: Mr. Spongebob Squarepants III
```

> [!TIP]
> **逆向视角衔接：用 `...args` 写出万能 JS 函数 Hook 包装器**
> 在浏览器逆向调试中，我们经常想给某个函数（例如 `JSON.stringify`、`window.btoa`、`fetch` 或页面里的签名函数）套一层“日志监听壳”，查看每次调用传入了什么参数、返回了什么结果，但又不想破坏它原本的功能，甚至不清楚它到底接收几个参数。
> **Rest + Spread 的组合正是万能 Hook 模板的核心**：
> ```javascript
> function targetSign(user, ts) {
>     return `${user}:${ts}:v1`;
> }
>
> // 通用的无侵入日志包装器（仅用于本地调试与授权分析）
> function wrapWithLogger(fnName, originalFn) {
>     // 1. 用 Rest (...args) 无差别捕获调用方传入的所有实参
>     return function (...args) {
>         console.log(`[HOOK] 调用 ${fnName}，参数:`, args);
>         // 2. 用 Spread (...args) 原样转发给原始函数执行（若需保留 this，可用 originalFn.apply(this, args)）
>         const result = originalFn(...args);
>         console.log(`[HOOK] ${fnName} 返回:`, result);
>         return result;
>     };
> }
>
> const hookedSign = wrapWithLogger("targetSign", targetSign);
> hookedSign("alice", 1733400000);
> ```
> 实测输出：
> ```text
> [HOOK] 调用 targetSign，参数: [ 'alice', 1733400000 ]
> [HOOK] targetSign 返回: alice:1733400000:v1
> ```
> 掌握这一招后，哪怕原函数在不同地方分别传 1 个、3 个还是 5 个参数，你的监听代码都能纹丝不动地接住并原封不动交回去。

### 2.2 数组、Spread 与 Rest 高频易错点

在进入两个综合实战项目之前，务必牢记以下三个最容易导致隐蔽逻辑错误的坑点：

> [!WARNING]
> **常见坑点与避坑指南**
> 1. **直接写 `const copy = arr` 并不是复制数组**：数组是引用类型，`copy` 和 `arr` 指向堆内存里的**同一份数据**，执行 `copy.push("x")` 会把原数组 `arr` 也改掉！需要独立副本时请用 `const copy = [...arr]`。同时要注意 `[...arr]` 属于**浅拷贝（Shallow Copy）**——如果数组里装着嵌套对象或二维数组（如 `[{ a: 1 }]`），修改内层对象属性仍会影响原数组（深拷贝需使用现代标准 API `structuredClone(arr)`）。
> 2. **把数字数组直接交给 `.sort()`**：`[100, 25, 3, 40].sort()` 不会按大小排，而是逐个转字符串按首字符编码排序，得出 `[100, 25, 3, 40]`，而且还会直接改乱原数组。数字排序务必写 `[...nums].sort((a, b) => a - b)`（升序）或 `(a, b) => b - a`（降序）。
> 3. **剩余参数 `...rest` 必须放在形参列表最后一位**：写成 `function demo(...rest, last)` 会直接触发 `SyntaxError: Rest parameter must be last formal parameter`，因为引擎无法知道前面“打包一切”的 `...rest` 该在何时停下。

---

## 三、实战项目 1：多骰子投掷器（Dice Roller Program — `03:44:32`）

Bro Code 在 `03:44:32` 演示的**骰子投掷器**很好地综合了“循环 + 随机数 + 数组收集 + `.join()` 拼接渲染”四大高频技能。

### 3.1 核心逻辑拆解

1. 用户在数字框输入想投掷的骰子数量 `numOfDice`（增加边界校验，避免用户输入 `0`、负数或 `999999` 卡死页面）。
2. 初始化两个空数组：`values = []`（记录每次掷出的 1–6 点数）与 `images = []`（记录对应的 `<img>` 图片标签或骰子字符）。
3. 循环 `numOfDice` 次：
   - 生成随机整数：`const value = Math.floor(Math.random() * 6) + 1;`
   - `values.push(value);`
   - 将对应渲染片段 `push` 进展示数组。
4. 最后用 `values.join(", ")` 把点数数组拼成可读字符串（如 `5, 1, 4, 4`），用 `images.join("")` 一次性渲染到页面。

### 3.2 浏览器端完整代码（零素材依赖 + 兼容本地图片版）

为了让你不准备额外的 PNG 图片也能直接跑出效果，下面提供基于标准 Unicode 骰子点数（`⚀ ⚁ ⚂ ⚃ ⚄ ⚅`）的完整单页版本，并在注释里保留了原视频 `dice_images/${value}.png` 的替换写法：

**`dice.html`**

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <title>多骰子投掷器 — Dice Roller</title>
    <style>
        #container { font-family: Arial, sans-serif; text-align: center; font-size: 1.5rem; font-weight: bold; }
        button { font-size: 1.2rem; padding: 10px 18px; border-radius: 8px; border: none; background: #2563eb; color: #fff; cursor: pointer; }
        button:hover { background: #1d4ed8; }
        input { font-size: 1.4rem; width: 100px; text-align: center; font-weight: bold; margin: 0 8px; }
        #diceResult { margin: 20px 0 10px; }
        #diceImages { font-size: 4rem; letter-spacing: 12px; }
    </style>
</head>
<body>
    <div id="container">
        <h1>多骰子投掷器</h1>
        <label for="numOfDice">骰子数量（1–20）：</label>
        <input type="number" id="numOfDice" value="3" min="1" max="20">
        <button type="button" onclick="rollDice()">投掷骰子</button>
        <div id="diceResult"></div>
        <div id="diceImages"></div>
    </div>

    <script>
        function rollDice() {
            const numOfDice = Number(document.getElementById("numOfDice").value);
            const diceResult = document.getElementById("diceResult");
            const diceImages = document.getElementById("diceImages");

            // 输入校验：防止非整数或过大数值阻塞浏览器渲染
            if (!Number.isInteger(numOfDice) || numOfDice < 1 || numOfDice > 20) {
                diceResult.textContent = "请输入 1 到 20 之间的整数";
                diceImages.textContent = "";
                return;
            }

            // 利用数组下标 (value - 1) 将点数 1..6 映射到对应骰子图形
            const diceFaces = ["⚀", "⚁", "⚂", "⚃", "⚄", "⚅"];
            const values = [];
            const faces = []; // 若改用本地图片，可将此数组改名为 images（或直接复用 faces）

            for (let i = 0; i < numOfDice; i++) {
                const value = Math.floor(Math.random() * 6) + 1;
                values.push(value);
                faces.push(diceFaces[value - 1]);
                // 若按原视频准备了 dice_images/1.png ~ 6.png，需同步改动以下三处：
                // 1) 将上方数组变量对齐为 const images = []（或直接复用 faces）；
                // 2) 循环内改为 images.push(`<img src="dice_images/${value}.png" alt="Dice ${value}">`);
                // 3) 下方渲染改为 diceImages.innerHTML = images.join("");
                //    （更安全的做法：先 diceImages.replaceChildren()，再在循环中用 document.createElement("img") 逐个挂载节点）
            }

            diceResult.textContent = `投掷点数：${values.join(", ")}`;
            // 使用 textContent 渲染纯文本图形，比拼接 innerHTML 更安全，天然杜绝 HTML 注入风险；
            // 若上面改为 <img> 标签字符串，需把此行改为 diceImages.innerHTML = images.join("")（或用 createElement("img") 挂载节点）
            diceImages.textContent = faces.join(" ");
        }
    </script>
</body>
</html>
```

### 3.3 命令行 Node.js 逻辑实测

你也可以直接把核心函数放进 Node.js 运行测试：

```javascript
function rollDiceCLI(numOfDice) {
    if (!Number.isInteger(numOfDice) || numOfDice < 1 || numOfDice > 20) {
        return "错误：请输入 1 到 20 之间的整数骰子数";
    }
    const diceFaces = ["⚀", "⚁", "⚂", "⚃", "⚄", "⚅"];
    const values = [];
    const faces = [];

    for (let i = 0; i < numOfDice; i++) {
        const value = Math.floor(Math.random() * 6) + 1;
        values.push(value);
        faces.push(diceFaces[value - 1]);
    }
    return `点数: ${values.join(", ")} | 图形: ${faces.join(" ")}`;
}

console.log(rollDiceCLI(4));
console.log(rollDiceCLI(0));
```

本地 Node.js（`v18.19.1`）实测输出（随机点数每次运行不同）：

```text
点数: 5, 1, 4, 4 | 图形: ⚄ ⚀ ⚃ ⚃
错误：请输入 1 到 20 之间的整数骰子数
```

---

## 四、实战项目 2：随机密码生成器与安全视角（Random Password Generator — `03:58:44`）

Bro Code 在 `03:58:44` 编写的随机密码生成器，将**布尔开关拼接字符池 + 防御性卫语句校验 + 循环随机索引抽取**融为一体。

### 4.1 教学版实现（还原原课核心结构）

将以下代码保存为 `password_gen.js` 并运行 `node password_gen.js`：

```javascript
// ==========================================
// 实战 2：可配置随机密码生成器（教学版）
// ==========================================

function generatePassword(
    length,
    includeLowercase,
    includeUppercase,
    includeNumbers,
    includeSymbols
) {
    // 1. 定义四个候选字符池
    const lowercaseChars = "abcdefghijklmnopqrstuvwxyz";
    const uppercaseChars = "ABCDEFGHIJKLMNOPQRSTUVWXYZ";
    const numberChars = "0123456789";
    const symbolChars = "!@#$%^&*()_+-=";

    let allowedChars = "";
    let password = "";

    // 2. 根据布尔开关动态拼装允许使用的字符集
    allowedChars += includeLowercase ? lowercaseChars : "";
    allowedChars += includeUppercase ? uppercaseChars : "";
    allowedChars += includeNumbers ? numberChars : "";
    allowedChars += includeSymbols ? symbolChars : "";

    // 3. 边界校验（卫语句）：长度必须 >= 1，且至少开启一种字符集
    if (length <= 0) {
        return "(password length must be at least 1)";
    }
    if (allowedChars.length === 0) {
        return "(At least 1 set of characters needs to be selected)";
    }

    // 4. 逐位随机抽取字符拼成密码
    for (let i = 0; i < length; i++) {
        const randomIndex = Math.floor(Math.random() * allowedChars.length);
        password += allowedChars[randomIndex];
    }

    return password;
}

console.log("教学版密码(12位):", generatePassword(12, true, true, true, true));
console.log("边界测试(length=0):", generatePassword(0, true, false, false, false));
console.log("边界测试(无字符集):", generatePassword(12, false, false, false, false));
```

本地 Node.js（`v18.19.1`）实测输出（每次运行生成的密码不同）：

```text
教学版密码(12位): GAP!t2sc6VXh
边界测试(length=0): (password length must be at least 1)
边界测试(无字符集): (At least 1 set of characters needs to be selected)
```

> [!TIP]
> **安全与逆向视角衔接：为什么真实项目严禁使用 `Math.random()` 生成密码或 Token？**
> 从安全审计和蓝队防御视角来看，必须明确区分**教学演示代码**和**生产级密码学代码**：
> 1. **底层原理差异**：Chrome 与 Node.js 所用的 V8 引擎中，`Math.random()` 底层采用的是追求速度的非密码学伪随机数算法（`XorShift128+`）。它拿来做骰子游戏、粒子动画完全没问题，但它**不具备密码学不可预测性**——在安全审计中，如果发现一个网站直接用 `Math.random()` 生成密码重置令牌（Reset Token）、会话 ID（Session ID）或加密盐值（Salt），属于经典的**弱随机数安全缺陷（CWE-338）**。
> 2. **生产级加固写法（CSPRNG）**：
>    - **在 Node.js 中**：应使用内置 `crypto` 模块的 `crypto.randomInt(0, charset.length)`，它直接调用操作系统熵源且内部自动处理了取模偏差（Modulo Bias）。
>    - **在浏览器中**：应使用标准 Web Crypto API `window.crypto.getRandomValues(new Uint32Array(1))`（并配合拒绝采样避免取模不均匀）。
>
> 下面是 Node.js 生产级安全随机数替换示例（本地 Node.js v18.19.1 实测通过）：
> ```javascript
> const crypto = require("crypto");
>
> function generateSecurePassword(length, charset) {
>     if (length <= 0 || charset.length === 0) return "";
>     let password = "";
>     for (let i = 0; i < length; i++) {
>         // 使用操作系统级 CSPRNG 安全抽取均匀分布的随机下标
>         const randomIndex = crypto.randomInt(0, charset.length);
>         password += charset[randomIndex];
>     }
>     return password;
> }
>
> console.log(
>     "CSPRNG密码(16位):",
>     generateSecurePassword(16, "abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ0123456789!@#$%")
> );
> // 某次实测输出：CSPRNG密码(16位): 3Fn3VadFd%ktAfCN
> ```

---

## 课后动手小练习

### 练习 1：数组排错——找出排序异常与原数组被污染的 Bug

下面这段代码希望保留原始成绩数组 `originScores` 不变，并得到一份按分数**从高到低**排列的副本 `rankedScores`。请找出其中隐藏的 **2 个 Bug** 并修复它们：

```javascript
const originScores = [100, 25, 3, 40];
const rankedScores = originScores;
rankedScores.sort().reverse();

console.log("原数组:", originScores);
console.log("降序结果:", rankedScores);
```

<details><summary>点击查看参考答案与解析</summary>

**存在的 2 个 Bug：**
1. **引用共享污染原数组**：`const rankedScores = originScores;` 只复制了数组引用，导致后面 `.sort().reverse()` 把 `originScores` 也一起修改了。
2. **默认字典序排序错误**：对数字数组直接调用 `.sort()` 会按字符串排序得到 `[100, 25, 3, 40]`，反转后变成 `[40, 3, 25, 100]`，并不是真正的数值降序。

**修复后的正确写法：**

```javascript
const originScores = [100, 25, 3, 40];
// 1. 先用展开运算符 [...originScores] 创建浅拷贝副本
// 2. 传入数值降序比较函数 (a, b) => b - a
const rankedScores = [...originScores].sort((a, b) => b - a);

console.log("原数组:", originScores);      // [ 100, 25, 3, 40 ]（完好无损）
console.log("降序结果:", rankedScores);    // [ 100, 40, 25, 3 ]
```

</details>

### 练习 2：综合运用 Rest 与 Spread 编写成绩统计函数

请编写一个函数 `analyzeScores(label, ...scores)`：
1. 第 1 个参数 `label` 接收考试名称，后面用剩余参数 `...scores` 接收任意个数字成绩；
2. 若未传入任何成绩（`scores.length === 0`），返回 `{ label, error: "至少需要传入一个分数" }`；
3. 否则返回一个包含 `label`、`max`（最高分）、`min`（最低分）、`average`（保留 2 位小数的平均分）以及 `sorted`（升序排列的新数组）的对象，且要求调用 `analyzeScores("期中测验", ...rawScores)` 时不能改动外部的 `rawScores`。

<details><summary>点击查看参考答案与解析</summary>

```javascript
function analyzeScores(label, ...scores) {
    if (scores.length === 0) {
        return { label, error: "至少需要传入一个分数" };
    }

    // 拷贝一份再按数值升序排序，避免直接改乱参数数组
    const sorted = [...scores].sort((a, b) => a - b);

    let total = 0;
    for (const s of scores) {
        total += s;
    }

    return {
        label,
        // 利用展开运算符把 scores 拆成独立实参交给 Math.max / Math.min
        max: Math.max(...scores),
        min: Math.min(...scores),
        average: Number((total / scores.length).toFixed(2)),
        sorted
    };
}

const rawScores = [88, 100, 64, 92];
console.log("分析结果:", analyzeScores("期中测验", ...rawScores));
console.log("原数组未被修改:", rawScores);
```

**Node.js v18.19.1 实测输出：**

```text
分析结果: {
  label: '期中测验',
  max: 100,
  min: 64,
  average: 86,
  sorted: [ 64, 88, 92, 100 ]
}
原数组未被修改: [ 88, 100, 64, 92 ]
```

</details>

### 练习 3：逆向读码实战——手工还原字符串旋转数组

在离线分析一段教学混淆代码时，你看到了下面几行：

```javascript
const _0xDict = ["api", "login", "POST", "/v1/"];
for (let i = 0; i < 3; i++) {
    _0xDict.push(_0xDict.shift());
}
const method = _0xDict[3];
const endpoint = _0xDict[0] + _0xDict[1] + "/" + _0xDict[2];
```

请在不运行代码的前提下，逐步写出每次循环后的 `_0xDict` 状态，并推算出最终 `method` 和 `endpoint` 的值。

<details><summary>点击查看参考答案与解析</summary>

**逐步旋转过程（每次把下标 `0` 的元素 `shift()` 取出，再用 `push()` 放到末尾）：**
- 初始状态：`["api", "login", "POST", "/v1/"]`
- 第 1 次旋转（`i = 0`）：`["login", "POST", "/v1/", "api"]`
- 第 2 次旋转（`i = 1`）：`["POST", "/v1/", "api", "login"]`
- 第 3 次旋转（`i = 2`）：`["/v1/", "api", "login", "POST"]`

**最终索引映射：**
- `_0xDict[0]` = `"/v1/"`
- `_0xDict[1]` = `"api"`
- `_0xDict[2]` = `"login"`
- `_0xDict[3]` = `"POST"`

因此：
- `method` = `"POST"`
- `endpoint` = `"/v1/api/login"`

**拓展技巧**：对于长度为 $N$ 的数组，循环左移 $K$ 次的结果等价于左移 $K \bmod N$ 次。面对动辄旋转 `0x1f4`（500）次的混淆脚本，既可以用取模口算，也可以直接在断点或离线 Node.js 环境中安全打印最终数组。

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[函数定义、变量作用域与温度转换实战](./05-functions-and-variable-scope.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[回调函数与高阶数组方法](./07-callbacks-and-higher-order-methods.md)

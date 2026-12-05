# 第 4 课：循环结构（while / for）与猜数字实战（While Loops, For Loops & Number Guessing Game）

> 📍 **当前位置**：[首页](../../README.md) › [🧭 通关向导](../../LEARNING-PATH.md) › [补充支线](../README.md) › [W.1 JavaScript 核心基础（语法 / DOM / 异步）](./README.md) › 第 4 / 16 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [补充支线：Web / JavaScript 逆向方向](../README.md) |
> | **所属课程** | [W.1 JavaScript 核心基础（语法 / DOM / 异步）— Bro Code JS](./README.md)（第 4 / 16 课） |
> | **原视频 / 课程直达** | [Bro Code JavaScript Full Course (02:26:41–02:49:31)](https://www.youtube.com/watch?v=lfmg-EJ8gm4&t=8801s) |
> | **时长 / 章节范围** | `02:26:41–02:49:31`（`02:26:41` While loops 🔁；`02:34:53` For loops 🔂；`02:40:37` ⭐ Number guessing game ↕） |
> | **前置知识** | 第 1–3 课（变量与类型转换、`Math.random()` / `Math.floor()`、`if / else / switch`、逻辑运算符与严格相等 `===`） |
> | **资料溯源与严谨度标注** | 基于 Bro Code 原视频公开章节元数据（`02:26:41–02:49:31`）、ECMAScript 规范与浏览器端 JS 逆向调试实践编写；文中所有示例代码与运行输出均经本地 Node.js v18 实测验证；原视频逐帧演示细节请对照原视频链接 |

**本课涵盖 Bro Code 原视频精确时间戳小节：**
- `02:26:41` While loops 🔁 —— `while` 条件循环、`do...while` 至少执行一次循环、输入非空校验与登录重试实战
- `02:34:53` For loops 🔂 —— 计数型 `for` 循环、初始化/条件/步进三要素、倒计时、`continue` 与 `break` 转向控制
- `02:40:37` ⭐ Number guessing game ↕ —— 综合实战：结合随机数、`while` 状态循环、`isNaN()` 与范围判断编写完整猜数字游戏

## 本节学习目标

1. **分清 `while` 与 `do...while` 的执行时序**：理解“前测试循环（先判断、可能 0 次执行）”与“后测试循环（先执行、至少 1 次）”的区别，能够用它们编写输入校验与状态轮询逻辑。
2. **精通 `for` 循环四步执行轨迹与 `continue` / `break`**：准确追踪 `初始化 → 条件检测 → 循环体 → 步进更新` 的流转顺序，熟练运用 `continue` 跳过单次迭代与 `break` 提前跳出循环。
3. **识别并规避死循环（Infinite Loop）与常见边界错误**：能够排查 `while` 中漏更新状态变量、`continue` 跳过步进以及差一错误（Off-by-one）等问题。
4. **独立实现“猜数字游戏”综合实战**：串联前面四课全部核心语法（随机数、类型转换、`Number.isNaN()`、区间逻辑、`while (running)` 状态机），构建健壮的交互式程序。
5. **建立循环控制流的 JS 逆向思维**：理解加密算法中的核心字节遍历循环，认识混淆器经典的**控制流平坦化（`while (true) + switch`）**雏形，并体会“客户端状态可被调试器透视”这一 Web 安全第一原则。

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **Loop / Iteration** | 循环 / 迭代 | 条件为真时反复执行同一段代码的控制流结构；循环体每完整执行一轮称为一次迭代 |
| **`while` Loop** | `while` 循环 | 前测试循环：先评估布尔条件，满足才进入循环体；若初始条件为假则一次也不执行 |
| **`do...while` Loop** | `do...while` 循环 | 后测试循环：先无条件执行一次循环体，末尾再检验条件决定是否进入下一轮 |
| **`for` Loop** | `for` 循环 | 结构化计数循环，将初始化、终止条件和步进更新集中在圆括号内，适合已知次数的遍历 |
| **Loop Counter / Index** | 循环计数器 / 索引 | 控制循环进度和退出时机的变量，按惯例常命名为 `i`、`j`、`k` |
| **Infinite Loop** | 死循环 / 无限循环 | 条件永远无法变为 `false` 的循环；在浏览器单线程主引擎中会直接卡死当前标签页 |
| **`break` Statement** | `break` 语句 | 立即跳出当前所在的最内层循环（或 `switch`），执行循环体之后的语句 |
| **`continue` Statement** | `continue` 语句 | 跳过本轮循环体中剩余语句，直接进入下一次循环判断（`for` 循环会先执行步进表达式） |
| **Flag / Sentinel Variable** | 状态标志 / 哨兵变量 | 用于显式控制循环启停的布尔变量（如 `let running = true;`），常见于游戏与状态机主循环 |
| **Off-by-One Error** | 差一错误 | 循环边界把 `<` 与 `<=` 或起始索引 `0` 与 `1` 混用，导致多跑一轮、少跑一轮或访问越界 |
| **Control Flow Flattening** | 控制流平坦化 | JS 混淆器常见的高强度混淆手法，用 `while (true)` 包裹 `switch` 把线性逻辑打散成状态机 |
| **Anti-Debugging Loop** | 反调试循环 | 前端保护代码利用无限循环或高频定时器触发 `debugger` 干扰分析人员正常单步调试的机制 |

---

## 一、`while` 与 `do...while` 循环（While Loops）

> 对应原视频：`02:26:41 While loops 🔁`

在程序里，我们经常不知道某件事到底需要重复几次——例如“反复弹窗要求用户输入用户名，直到对方填了非空内容为止”，或者“持续重试登录，直到账号密码正确”。这种**次数不固定、只依赖某个条件是否仍然成立**的场景，最适合用 `while` 循环。

### 1. `while` 与 `do...while` 的执行流程对比

```mermaid
flowchart TD
    S1["进入 while 循环"] --> C1{"条件是否为 true?"}
    C1 -- "是 (true)" --> B1["执行循环体代码"]
    B1 --> C1
    C1 -- "否 (false)" --> E1["跳出 while 循环"]

    S2["进入 do...while 循环"] --> B2["先无条件执行一次循环体"]
    B2 --> C2{"条件是否为 true?"}
    C2 -- "是 (true)" --> B2
    C2 -- "否 (false)" --> E2["跳出 do...while 循环"]
```

两者的核心区别一句话就能记住：
- **`while (condition) { ... }`**：**先问再干**。如果一开始 `condition` 就是 `false`，循环体执行 **0 次**。
- **`do { ... } while (condition);`**：**先干再问**。无论条件真假，循环体**至少执行 1 次**（注意末尾分号）。

### 2. 浏览器输入校验与登录重试循环

在 Bro Code 原课中，首先演示了浏览器环境下的用户名非空校验：

```javascript
// 浏览器环境示例（需在页面脚本或 DevTools Console 中运行）
let username = "";

// 只要用户留空("") 或点击了弹窗的"取消"(null)，就持续重新询问
while (username === "" || username === null) {
    username = window.prompt("请输入你的用户名：");
}
console.log(`你好, ${username}`);

// 使用 do...while 改写：无需提前给 username 赋假初始值 ""
let username2;
do {
    username2 = window.prompt("请输入你的用户名：");
} while (username2 === "" || username2 === null);
console.log(`你好, ${username2}`);
```

接着，原课用布尔标志变量 `loggedIn` 编写了一个简易登录重试循环。为了让你在纯 Node.js 终端也能立刻运行并观察每一轮状态变化，下面我们用预设输入队列 `mockInputs` 模拟用户连续三次登录输入：

```javascript
// 模拟用户三次连续输入：第 1 次留空，第 2 次密码错误，第 3 次凭据正确
const mockInputs = [
    { user: "", pass: "" },
    { user: "guest", pass: "123" },
    { user: "myUsername", pass: "myPassword" }
];

let loggedIn = false; // 状态标志变量（哨兵）
let attemptIdx = 0;   // 当前读取的模拟输入下标

// 只要尚未登录成功（!loggedIn）且仍有模拟输入，就继续循环
while (!loggedIn && attemptIdx < mockInputs.length) {
    const { user, pass } = mockInputs[attemptIdx];
    attemptIdx++; // 每次迭代必须推进状态，否则会陷入死循环！

    console.log(`第 ${attemptIdx} 次尝试 -> user=${JSON.stringify(user)}, pass=${JSON.stringify(pass)}`);

    // 使用严格相等 === 与逻辑与 && 校验凭据
    if (user === "myUsername" && pass === "myPassword") {
        loggedIn = true; // 改变哨兵变量，下一轮检查 !loggedIn 将为 false 并退出
        console.log("登录成功！");
    } else {
        console.log("凭据无效，请重试。");
    }
}
```

**实测运行输出（Node.js v18）：**

```text
第 1 次尝试 -> user="", pass=""
凭据无效，请重试。
第 2 次尝试 -> user="guest", pass="123"
凭据无效，请重试。
第 3 次尝试 -> user="myUsername", pass="myPassword"
登录成功！
```

---

## 二、`for` 循环与 `continue` / `break`（For Loops）

> 对应原视频：`02:34:53 For loops 🔂`

当你**明确知道循环要跑多少次**（比如计数 1 到 20、倒计时 10 秒、遍历字符串中每一个字符）时，`for` 循环比 `while` 更清晰安全，因为它把初始化、继续条件和步进更新强制集中到了同一行头部。

### 1. `for` 循环四步生命周期图解

```text
           (1) 初始化           (2) 条件检查      (4) 步进更新
         ┌──────────────┐     ┌───────────┐     ┌──────────┐
    for (│ let i = 1;   │     │  i <= 3;  │     │   i++    │) {
         └──────┬───────┘     └─────┬─────┘     └────▲─────┘
                │ 仅首次执行         │ 每轮前检查      │ 每轮结束后执行
                ▼                   ▼                │
          设置 i = 1 ──────► 条件为 true ──► (3) 执行循环体 ──┘
                                    │
                                    ▼ 条件为 false
                              结束并跳出 for 循环
```

拆解执行顺序（以 `for (let i = 1; i <= 3; i++)` 为例）：
1. **初始化（仅执行 1 次）**：声明局部变量 `let i = 1`；
2. **条件检测**：检查 `i <= 3` 是否为 `true`；为 `false` 则立刻退出循环；
3. **执行循环体**：运行 `{ ... }` 内的代码；
4. **步进更新**：执行 `i++`（也可以是 `i += 2` 每次加 2，或 `i--` 倒计时递减），然后立刻回到第 2 步。

### 2. `continue` vs `break`：跳过本轮 vs 彻底终止

原课通过“数数 1 到 20 遇到 13”的经典例子，鲜明对比了两个循环控制关键字：
- **`continue`（跳过本次）**：放弃本轮循环体里剩下的代码，**立刻跳到步进更新 `i++`**，继续下一轮（`13` 消失，但 `14~20` 照常输出）；
- **`break`（提前终止）**：**立刻砸碎整个循环**，后面的迭代全部作废（数到 `12` 后遇到 `13` 直接结束）。

```javascript
// 1. continue 演示：跳过数字 13，其余 1~20 正常收集
let skipped13 = [];
for (let i = 1; i <= 20; i++) {
    if (i === 13) {
        continue; // 跳过下面的 push，直接执行 i++ 进入 i = 14
    }
    skipped13.push(i);
}
console.log("continue 跳过 13:", skipped13.join(", "));

// 2. break 演示：遇到 13 立即结束整个循环
let stoppedAt13 = [];
for (let i = 1; i <= 20; i++) {
    if (i === 13) {
        break; // 直接跳出 for 循环，13~20 均不再执行
    }
    stoppedAt13.push(i);
}
console.log("break 在 13 终止:", stoppedAt13.join(", "));

// 3. 倒计时演示：初始值大于终止值，步进使用递减 i--
let countdown = [];
for (let i = 5; i > 0; i--) {
    countdown.push(i);
}
console.log(countdown.join(" -> ") + " -> HAPPY NEW YEAR!");
```

**实测运行输出：**

```text
continue 跳过 13: 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 14, 15, 16, 17, 18, 19, 20
break 在 13 终止: 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12
5 -> 4 -> 3 -> 2 -> 1 -> HAPPY NEW YEAR!
```

### 3. 实战扩展：用 `for` 循环实现逐字符 XOR 编解码

结合第 3 课学的 `padStart(2, "0")` 与本课的 `for` 循环，我们可以写出一个前端逆向中非常常见的逐字符异或（XOR）编解码教学示例：

```javascript
const plain = "HELLO";
const key = 0x2A; // 单字节异或密钥 42（十六进制 0x2A）
let hexBytes = [];
let recovered = "";

// 逐个字符遍历：标准写法为 i = 0; i < plain.length; i++
for (let i = 0; i < plain.length; i++) {
    const code = plain.charCodeAt(i);                  // 获取字符编码（如 'H' = 72）
    const enc = code ^ key;                            // 按位异或变换
    hexBytes.push(enc.toString(16).padStart(2, "0"));  // 转为固定两位十六进制串
    recovered += String.fromCharCode(enc ^ key);       // 同一密钥再次异或即可还原
}

console.log("明文:", plain);
console.log("XOR 加密十六进制:", hexBytes.join(" "));
console.log("再次 XOR 还原:", recovered);
```

**实测运行输出：**

```text
明文: HELLO
XOR 加密十六进制: 62 6f 66 66 65
再次 XOR 还原: HELLO
```

> [!TIP]
> **逆向视角衔接：在混淆代码里用 `for` 循环特征快速定位加密与编码逻辑**
> 在前端逆向分析中，请求参数加密、自定义编码（如魔改 Base64、RC4 流密码、XOR 字符串解密）几乎都离不开**逐字符或逐字节遍历的 `for` 循环**。当你在几万行打包 JS 里寻找签名算法核心时，结合关键字 `charCodeAt`、`fromCharCode` 以及固定轮次循环（如 `i < 256`、`i < 64`、`i < 16`）配合位运算（`^`、`<<`、`>>>`），往往能直击算法心脏。

---

## 三、控制流逆向扩展：看懂混淆状态机与反调试循环

学完第 2 课的 `switch` 和本课的 `while`、`continue`、`break`，你其实已经具备看懂真实 JS 混淆器最核心手法之一——**控制流平坦化（Control Flow Flattening）**——的基础能力！

### 1. 混淆器是怎么把线性代码“切碎”的？

原本只有 4 行顺序执行的代码，经过常见 JS 混淆器处理后，往往会被改写成一个由 `while (true)` 包裹 `switch` 的分发状态机，并用一个打乱顺序的字符串数组控制执行次序：

```javascript
// 教学演示：真实混淆器中最常见的控制流平坦化雏形
const flowOrder = "2|0|3|1".split("|"); // 真实的执行顺序藏在这里：2 -> 0 -> 3 -> 1
let pc = 0;                             // 模拟程序计数器（Program Counter）
let tokenParts = [];

while (true) {
    switch (flowOrder[pc++]) {
        case "0":
            tokenParts.push("JS");      // 实际第 2 步执行
            continue;                   // 立刻回到 while 顶部读取下一条指令
        case "1":
            console.log("最终拼接结果:", tokenParts.join("-")); // 实际第 4 步执行
            break;                      // 只跳出 switch，接着执行循环末尾的 break！
        case "2":
            tokenParts.push("WEB");     // 实际第 1 步执行
            continue;
        case "3":
            tokenParts.push("RE");      // 实际第 3 步执行
            continue;
    }
    break; // 只有命中不带 continue 的 case（此处为 "1"），才会落到这里结束 while(true)
}
```

**实测运行输出：**

```text
最终拼接结果: WEB-JS-RE
```

请仔细品味上面 `continue` 与 `break` 的精妙配合：
- 在 `switch` 内部写 **`continue`**，作用对象是外层的 `while (true)`，它会直接跳过 `switch` 后的那个 `break`，立刻开启下一轮状态分发；
- 而在 `case "1"` 里写 **`break`**，只跳出 `switch` 本身，随后自然落到外层的 `break;`，彻底终结 `while (true)`！

### 2. 认识前端反调试循环（Anti-Debugging Loop）

部分商业前端保护脚本还会利用无限循环配合 `debugger` 语句或时间差检测，阻止未受控的单步分析（例如逻辑上类似持续触发 `debugger;` 的循环结构）。在合规审计与授权调试场景下，面对此类干扰不需要硬按几十次“继续执行”，后续在 **W.2 Chrome DevTools 断点调试专题**中，我们会系统学习如何通过 **Never pause here（永不在此处暂停）**、**Deactivate breakpoints（停用断点）** 与 **条件日志点（Logpoint）** 优雅应对。

> [!TIP]
> **逆向视角衔接：三秒拆解 `while + switch` 平坦化状态机**
> 下次在 F12 `Sources` 面板看到 `while (true) { switch (arr[idx++]) { ... } }` 千万别慌：
> 1. 先盯住顶部的**分发数组**（如 `"2|0|3|1".split("|")`）——它就是整个代码块的“剧本目录”；
> 2. 按数组顺序把对应的 `case` 内容从上到下重新拼起来，去掉 `continue`，它瞬间就会退化成几行平平无奇的普通语句！

---

## 四、⭐ 综合实战：猜数字游戏（Number Guessing Game）

> 对应原视频：`02:40:37 ⭐ Number guessing game ↕`

现在我们把前四课的全部积木拼装在一起，完成 Bro Code 课程中的第一个完整小游戏实战：**猜数字游戏**。

### 1. 程序逻辑设计拆解

1. **生成闭区间随机整数**：定义 `minNum = 1`、`maxNum = 100`，使用第 2 课公式 `Math.floor(Math.random() * (maxNum - minNum + 1)) + minNum` 生成 `[1, 100]` 内的秘密答案 `answer`；
2. **初始化状态变量**：`attempts = 0`（仅统计合法数字猜测次数）、`running = true`（主循环哨兵）；
3. **`while (running)` 主循环**：
   - 获取用户输入，并先拦截取消操作（`null`）与纯空白输入；
   - 通过 `Number()` 显式转型，用 `Number.isNaN(guess)` 拦截非数字输入（如 `"abc"`）；
   - 检查是否越界（`guess < minNum || guess > maxNum`）；
   - 合法猜测才执行 `attempts++`，随后比较大小给出 `TOO LOW` / `TOO HIGH` 提示，命中则打印总尝试次数并将 `running = false` 结束游戏。

### 2. 浏览器原版代码（含取消弹窗安全补丁）

下面代码可直接粘贴到任意 HTML 文件的 `<script>` 中或浏览器 DevTools Console 运行（相比原视频额外增加了对 `null` 取消按钮和空字符串的健壮性拦截）：

```javascript
// 浏览器交互版：使用 window.prompt / window.alert
const minNum = 1;
const maxNum = 100;
const answer = Math.floor(Math.random() * (maxNum - minNum + 1)) + minNum;

let attempts = 0;
let running = true;

while (running) {
    const raw = window.prompt(`请猜一个 ${minNum} 到 ${maxNum} 之间的数字（点击取消退出）：`);

    // 关键补丁：用户点击"取消"时 prompt 返回 null，直接退出，避免陷入关不掉的弹窗死循环
    if (raw === null) {
        window.alert("你已主动退出游戏。");
        break;
    }

    const guess = Number(raw);

    // 拦截空字符串（因为 Number("") 会变成 0）与非数字（NaN）
    if (raw.trim() === "" || Number.isNaN(guess)) {
        window.alert("输入无效：请输入一个数字！");
    } else if (guess < minNum || guess > maxNum) {
        window.alert(`超出范围：请输入 ${minNum} 到 ${maxNum} 之间的数字！`);
    } else {
        attempts++; // 只有有效范围内的猜测才计入次数
        if (guess < answer) {
            window.alert("太小了（TOO LOW）！再试一次。");
        } else if (guess > answer) {
            window.alert("太大了（TOO HIGH）！再试一次。");
        } else {
            window.alert(`恭喜猜中！答案正是 ${answer}，你总共用了 ${attempts} 次尝试。`);
            running = false; // 改变哨兵状态，自然退出 while 循环
        }
    }
}
```

### 3. Node.js 终端自动演练版（一键复现全部分支）

为了让你在 Linux / macOS / Windows 终端无需打开浏览器就能直接验证全部异常输入与命中分支，可以保存运行以下 Node.js 脚本（固定演示答案 `67` 与模拟玩家输入序列 `["abc", "150", "50", "75", "67"]`）：

```javascript
const minNum = 1;
const maxNum = 100;
// 教学演示固定答案；正式游玩时替换为 Math.floor(Math.random() * (maxNum - minNum + 1)) + minNum
const answer = 67;
const simulatedGuesses = ["abc", "150", "50", "75", "67"];

let attempts = 0;
let running = true;
let idx = 0;

while (running && idx < simulatedGuesses.length) {
    const raw = simulatedGuesses[idx++];
    const guess = Number(raw);
    console.log(`玩家输入: ${JSON.stringify(raw)}`);

    if (raw.trim() === "" || Number.isNaN(guess)) {
        console.log("  -> 请输入一个有效数字！");
    } else if (guess < minNum || guess > maxNum) {
        console.log(`  -> 请输入 ${minNum} 到 ${maxNum} 之间的数字！`);
    } else {
        attempts++;
        if (guess < answer) {
            console.log("  -> 太小了 (TOO LOW)，再试试！");
        } else if (guess > answer) {
            console.log("  -> 太大了 (TOO HIGH)，再试试！");
        } else {
            console.log(`  -> 恭喜猜中！答案是 ${answer}，共尝试 ${attempts} 次。`);
            running = false;
        }
    }
}
```

**实测运行输出（Node.js v18）：**

```text
玩家输入: "abc"
  -> 请输入一个有效数字！
玩家输入: "150"
  -> 请输入 1 到 100 之间的数字！
玩家输入: "50"
  -> 太小了 (TOO LOW)，再试试！
玩家输入: "75"
  -> 太大了 (TOO HIGH)，再试试！
玩家输入: "67"
  -> 恭喜猜中！答案是 67，共尝试 3 次。
```

注意日志中的尝试次数统计：前两次非法输入 `"abc"` 和 `"150"` 被前面的 `if / else if` 拦截，并没有执行 `attempts++`，因此最终准确记录为 `3` 次有效尝试。

> [!TIP]
> **逆向与 Web 安全视角衔接：为什么永远不能把“答案”放在前端 JS 里？**
> 回头看看上面的猜数字游戏：答案 `answer` 就静静地存放在浏览器本地内存的变量里。如果这是一个在线网页抽奖或答题闯关小游戏，任何懂一点 DevTools 调试的人只需在 `while` 循环内打一个断点，看一眼右侧 **Scope（作用域）** 面板，立刻就能看到 `answer: 67`，一发命中！
> 这引出了 Web 安全与逆向工程的**第一铁律——永远不要信任客户端（Never Trust the Client）**。所有涉及胜负判定、VIP 权限校验、商品价格计算、答题答案校验的核心状态，都必须保存在**服务端**，前端只负责展示与交互。

---

## 五、循环常见坑点与避坑指南

> [!WARNING]
> **常见坑点与避坑指南**
> 1. **`while` 循环配合 `continue` 极易制造死循环**：这是初学者最高发的隐藏 Bug！在 `for (let i = 0; i < 10; i++)` 中，`continue` 会**先执行 `i++`** 再判断条件；但在 `while (i < 10)` 中，如果你把 `i++` 写在循环体末尾，一旦前面触发了 `continue`，`i++` 就会被永久跳过，程序瞬间陷入死循环卡死标签页！
> 2. **在浏览器中不慎写出死循环如何自救**：若标签页卡死无响应，切勿恐慌，按 `Shift + Esc` 打开 Chrome 内置任务管理器，选中对应标签页点击“结束进程”即可恢复；平时写 `while` 前，先第一时间写好**退出条件与状态推进语句**。
> 3. **差一错误（Off-by-one Error）**：遍历长度为 `n` 的字符串时，有效下标是 `0` 到 `n - 1`，循环条件应写成 `i < str.length` 而不是 `i <= str.length`（后者会在最后一轮读到越界索引）。
> 4. **忘记 `Number(null)` 和 `Number("")` 都会变成 `0`**：在 `window.prompt()` 场景里，直接 `guess = Number(prompt(...))` 会导致用户按取消或直接回车时得到 `0`，必须先检查 `raw === null` 与 `raw.trim() === ""`。
> 5. **始终用 `let` 声明循环计数器**：不要照抄过时教程里的 `for (var i = 0; ...)`，`var` 会泄露到循环外部甚至引发后续异步回调闭包 Bug（第 5 课与第 12 课将深入拆解）。

---

## 课后动手小练习

### 练习 1：排查并修复 `while + continue` 死循环 Bug

下面这段代码本意是打印 `1` 到 `10` 之间的所有奇数（`1, 3, 5, 7, 9`），但它存在一个致命的死循环漏洞。请指出原因，并给出正确的修复代码（不要运行错误版本，以免终端卡死！）：

```javascript
// ❌ 有死循环漏洞的代码（请勿直接运行）
let n = 1;
while (n <= 10) {
    if (n % 2 === 0) {
        continue;
    }
    console.log(n);
    n++;
}
```

<details>
<summary>点击查看参考答案与解析</summary>

**死循环原因分析**：
- 第 1 轮 `n = 1`：`1 % 2 !== 0`，打印 `1`，然后 `n++` 变成 `2`；
- 第 2 轮 `n = 2`：`2 % 2 === 0` 成立，执行 `continue` **直接跳过底部的 `n++`** 回到 `while (n <= 10)`；
- 此时 `n` 永远停留在 `2`，无限触发 `continue`，程序彻底卡死！

**修复方案（将状态推进 `n++` 移至 `continue` 之前，或改用 `for` 循环）：**

```javascript
// ✅ 修复方案 A：在条件检查前先递增 n（从 0 起步）
let n = 0;
let odds = [];
while (n < 10) {
    n++;
    if (n % 2 === 0) {
        continue;
    }
    odds.push(n);
}
console.log("奇数列表:", odds.join(", "));
// 输出: 奇数列表: 1, 3, 5, 7, 9
```

</details>

### 练习 2：编写字符串字符分类统计器（`for` 循环综合应用）

给定一个样本字符串 `const sample = "Rev2026_Js!";`，请编写一个 `for` 循环遍历其中每一个字符，分别统计并输出：
- 大写字母个数（`A`–`Z`）
- 小写字母个数（`a`–`z`）
- 数字字符个数（`0`–`9`）
- 其他符号个数（如 `_`、`!`）

<details>
<summary>点击查看参考答案与解析</summary>

```javascript
const sample = "Rev2026_Js!";
let upper = 0;
let lower = 0;
let digit = 0;
let other = 0;

// 严格使用 i < sample.length 避免差一越界
for (let i = 0; i < sample.length; i++) {
    const ch = sample.charAt(i);

    if (ch >= "A" && ch <= "Z") {
        upper++;
    } else if (ch >= "a" && ch <= "z") {
        lower++;
    } else if (ch >= "0" && ch <= "9") {
        digit++;
    } else {
        other++;
    }
}

console.log({ upper, lower, digit, other });
// 输出: { upper: 2, lower: 3, digit: 4, other: 2 }
```

**原理解析**：在 JavaScript 中，单个 ASCII 字符之间用 `>=` / `<=` 比较时，引擎会按它们的 Unicode/ASCII 码点顺序比较（例如 `"A"` 为 65、`"Z"` 为 90；`"0"` 为 48、`"9"` 为 57），因此可以直接用来划分区间。

</details>

### 练习 3：逆向热身——手工还原控制流平坦化状态机

不运行代码，请根据分发数组 `orderEx` 手工单步推演下面代码最终输出的 `acc` 数值，再用 Node.js 验证你的推理：

```javascript
const orderEx = ["3", "1", "4", "0", "2"];
let ptr = 0;
let acc = 10;

while (true) {
    switch (orderEx[ptr++]) {
        case "0":
            acc -= 5;
            continue;
        case "1":
            acc *= 2;
            continue;
        case "2":
            console.log("最终 acc =", acc);
            break;
        case "3":
            acc += 3;
            continue;
        case "4":
            if (acc > 20) {
                acc += 4;
            }
            continue;
    }
    break;
}
```

<details>
<summary>点击查看参考答案与解析</summary>

**逐步还原执行顺序（严格按 `orderEx = ["3", "1", "4", "0", "2"]`）：**
1. 初始状态：`acc = 10`；
2. `case "3"`：`acc += 3` → `acc` 变为 **`13`**，`continue`；
3. `case "1"`：`acc *= 2` → `acc` 变为 **`26`**，`continue`；
4. `case "4"`：判断 `26 > 20` 成立，执行 `acc += 4` → `acc` 变为 **`30`**，`continue`；
5. `case "0"`：`acc -= 5` → `acc` 变为 **`25`**，`continue`；
6. `case "2"`：打印 **`最终 acc = 25`**，执行 `break` 跳出 `switch`，随后命中外层 `break` 结束 `while (true)`。

**等价还原后的线性代码：**
```javascript
let acc = 10;
acc += 3;
acc *= 2;
if (acc > 20) {
    acc += 4;
}
acc -= 5;
console.log("最终 acc =", acc); // 25
```

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[字符串处理、方法链、逻辑运算符与严格相等](./03-strings-logic-and-strict-equality.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[函数定义、变量作用域与温度转换实战](./05-functions-and-variable-scope.md)

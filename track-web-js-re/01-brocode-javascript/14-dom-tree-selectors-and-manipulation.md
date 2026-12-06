# 第 14 课：DOM 树、元素选择器、节点遍历与动态修改 HTML（DOM, Selectors, Navigation & Manipulation）

> 📍 **当前位置**：[首页](../../README.md) › [🧭 通关向导](../../LEARNING-PATH.md) › [补充支线](../README.md) › [W.1 JavaScript 核心基础（语法 / DOM / 异步）](./README.md) › 第 14 / 16 课

> | 项目 | 内容 |
> | :--- | :--- |
> | **所属阶段** | [补充支线：Web / JavaScript 逆向方向](../README.md) |
> | **所属课程** | [W.1 JavaScript 核心基础（语法 / DOM / 异步）— Bro Code JS](./README.md)（第 14 / 16 课） |
> | **原视频 / 课程直达链接** | [YouTube 原视频直达（从 08:09:26 开始）](https://www.youtube.com/watch?v=lfmg-EJ8gm4&t=29366s) |
> | **时长 / 章节范围** | `08:09:26–09:03:03`（约 54 分钟，涵盖 DOM 模型本质、五大元素选择器、DOM 树亲属关系导航以及动态创建/插入/移除 HTML 节点） |
> | **前置知识** | 第 6 课（数组与展开运算符）、第 7 课（`forEach` 回调）、第 9 课（JavaScript 对象属性与方法）、第 13 课（异步编程初探与异常处理） |
> | **资料溯源与严谨度标注** | 基于本集原视频元数据、精确章节时间戳与 WHATWG DOM Living Standard / MDN 规范编写，忠实还原 Bro Code 原课的 DOM 概念、5 种元素选择器对比、6 大亲属节点导航属性与 `createElement`/`append`/`prepend`/`insertBefore`/`removeChild` 四步操作流程；文中所有完整 HTML+JS 实验均遵循标准 DOM API，保存为 `.html` 文件即可在现代浏览器离线复现；原视频逐帧演示与界面配色细节请对照上方原视频直达链接。 |

**本课涵盖的 Bro Code JS 原视频精确时间戳小节列表**：
- `08:09:26` — `What is the DOM? 🌳`（Document Object Model 文档对象模型概念、`document` 全局对象、`console.dir(document)` 查看属性树，以及通过 JS 动态修改标题、背景色与欢迎文字）
- `08:14:26` — `Element selectors 📑`（`getElementById`、`getElementsByClassName`、`getElementsByTagName`、`querySelector`、`querySelectorAll` 五大选择器用法，以及 `HTMLCollection` 与 `NodeList` 的关键差异）
- `08:32:04` — `DOM navigation 🧭`（使用 `firstElementChild`、`lastElementChild`、`nextElementSibling`、`previousElementSibling`、`parentElement`、`children` 在 DOM 树中上下左右导航）
- `08:47:31` — `Add & change HTML 🛠️`（通过 `createElement` 创建元素、配置文本与样式、用 `append` / `prepend` / `insertBefore` 精准插入页面，以及用 `removeChild` / `remove` 移除元素）

---

## 本节学习目标

完成本课学习与浏览器实操后，你应当能够独立做到以下 4 点：

1. **理解 DOM 树的实时内存模型**：分清服务器下发的原始 HTML 文本与浏览器内存中的活体 DOM 树之间的区别，会用 `console.dir(document)` 探索页面对象结构。
2. **精准选用五大元素选择器**：熟练使用 5 种 DOM 查询 API，彻底搞懂 **动态 `HTMLCollection`**（无 `.forEach()`，实时联动页面增删）与 **静态 `NodeList`**（自带 `.forEach()`，查询瞬间的快照）的区别。
3. **熟练在 DOM 树中进行亲属节点导航**：灵活运用 6 大 `Element` 导航属性在父、子、兄弟节点之间游走，并明白为何要优先避开容易踩中空白换行符的 `firstChild` / `nextSibling`。
4. **掌握动态增删改 HTML 与前端安全/逆向视角**：能按标准四步法动态创建、插入和删除节点；守住 `textContent` 与 `innerHTML` 的 DOM-XSS 安全边界；并掌握在 Chrome DevTools 中通过 **DOM 断点**与 **`MutationObserver`** 追踪谁修改了页面的逆向分析技巧。

---

## 核心英文术语对照表

| 英文术语 | 中文含义 | 本课核心理解 |
| :--- | :--- | :--- |
| **DOM (Document Object Model)** | 文档对象模型 | 浏览器解析 HTML 后在内存中构建的树状对象接口，供 JavaScript 动态读写页面结构与样式 |
| **`document` Object** | 文档根对象 | 挂载在 `window.document` 上的全局入口对象，代表当前网页整棵 DOM 树的根节点 |
| **Element Node / Text Node** | 元素节点 / 文本节点 | HTML 标签对应元素节点（如 `<li>`），标签里的文字或缩进换行符对应文本节点（`#text`） |
| **Element Selector** | 元素选择器 | `document` 提供的查询方法，用于按 ID、类名、标签名或 CSS 选择器定位页面中的目标节点 |
| **CSS Selector** | CSS 选择器语法 | `#id`（按 ID）、`.class`（按类名）、`tag`（按标签）等定位表达式，用于 `querySelector` 系列方法 |
| **`HTMLCollection`** | 动态 HTML 元素集合 | `getElementsByClassName` / `getElementsByTagName` / `.children` 返回的类数组对象，随 DOM 变化实时更新，无 `.forEach()` |
| **`NodeList`** | 节点列表（通常为静态快照） | `querySelectorAll` 返回的类数组集合，自带 `.forEach()`，不会随后续 DOM 增删自动变化 |
| **Array-like Object** | 类数组对象 | 拥有 `.length` 和数字下标 `[0]`、`[1]`，但缺少真实数组方法（需通过 `Array.from()` 或展开运算符 `[...x]` 转换） |
| **DOM Navigation / Traversal** | DOM 树导航 / 遍历 | 从一个已知节点出发，通过父、子、兄弟关系指针访问周围节点的操作 |
| **Sibling / Parent / Child** | 兄弟 / 父 / 子节点 | 树结构中的相对层级称谓：同一父节点下并列的元素互为兄弟（Sibling） |
| **`textContent` vs `innerHTML`** | 纯文本内容与 HTML 源码 | `textContent` 严格按纯文本渲染（自动转义尖括号）；`innerHTML` 会触发 HTML 解析器生成新节点 |
| **DOM Breakpoint** | DOM 断点 | Chrome DevTools 提供的调试功能：当指定元素的子树、属性变动或节点被移除时自动暂停 JS 执行 |
| **DOM-based XSS Sink** | DOM 型 XSS 危险汇聚点 | 将不可信字符串直接解析为 HTML 或代码的 DOM 属性/方法（如 `innerHTML`、`outerHTML`、`document.write`） |

---

## 一、什么是 DOM？浏览器如何把 HTML 变成一棵可编程对象树

当浏览器从服务器收到一段 HTML 文本（例如 `<h1>Hello</h1>`）时，它并不是只把文字画在屏幕上就完事了。浏览器内部的 HTML 解析器会把所有嵌套标签、属性和文字，逐层构建成一棵驻留在内存中的 **JavaScript 对象树**——这就是 **DOM（Document Object Model，文档对象模型）**。

```mermaid
flowchart TD
    D["document 根节点"] --> H["html 根元素"]
    H --> HEAD["head 头部信息"]
    H --> BODY["body 页面主体"]
    HEAD --> TITLE["title 标签: 页面标题"]
    BODY --> H1["h1 元素: id='welcome-msg'"]
    BODY --> UL["ul 元素: id='fruits'"]
    H1 --> T1["文本节点: 'Welcome!'"]
    UL --> LI1["li 元素: 'Apple'"]
    UL --> LI2["li 元素: 'Orange'"]
    UL --> LI3["li 元素: 'Banana'"]
```

正因为网页上的每一个标签都映射成了一个活生生的 JavaScript 对象，我们才可以通过修改对象属性来实时驱动页面变化：

```javascript
// ==========================================
// 在浏览器 DevTools Console 中直接体验 document 对象
// ==========================================

// 1. console.log(document) 通常展示为可折叠的 HTML 结构树
console.log(document);

// 2. console.dir(document) 则把它按纯 JavaScript 对象展开，列出全部属性与方法
console.dir(document);

// 3. 动态修改浏览器标签页标题与页面背景色
document.title = "我的 DOM 逆向实验页";
document.body.style.backgroundColor = "hsl(0, 0%, 15%)";
document.body.style.color = "#ffffff";

// 4. 根据当前用户名动态更新标题文案（对应 Bro Code 08:09:26 小节演示思路）
const username = "Alice"; // 尝试改为 ""（空字符串）观察效果
const welcomeMsg = document.getElementById("welcome-msg");
if (welcomeMsg) {
    welcomeMsg.textContent += username === "" ? " Guest" : ` ${username}`;
}
```

> [!TIP]
> **逆向视角衔接 #1：为什么“查看网页源代码”与 F12 `Elements` 面板长得不一样？**
> 刚学 Web 抓包与逆向的新手最常困惑的一件事是：明明浏览器页面上清清楚楚显示着商品价格、表格数据或隐藏表单令牌，为什么用 `curl`、`Python requests` 或者右键 **查看网页源代码（View Page Source）** 时却只看到一个光秃秃的 `<div id="app"></div>`？
> - **View Page Source / `curl`**：看到的是服务器最初下发的**静态原始 HTML 字符串**；
> - **Chrome DevTools `Elements` 面板**：看到的是所有 JavaScript 脚本执行完毕后，浏览器内存中当前的**实时 DOM 树（Live DOM）**！
> 在现代前端框架（React / Vue / Angular）与反爬页面中，真正的数据、防伪 Token 和解密后的文字往往都是由 JS 通过本课的 DOM API 动态写入内存树的。因此，遇到“源码里搜不到，页面上却能看见”的情况，说明它大概率是**前端 JS 动态渲染或解密后挂载到 DOM 的**！

---

## 二、五大元素选择器全对比：`HTMLCollection` 与 `NodeList` 的本质差异

要修改页面上的某个元素，第一步永远是先把它“选中”拿到手。JavaScript 提供了 5 个最常用的元素选择器（对应原课 `08:14:26`）：

| 选择器方法 | 参数格式 | 返回值类型 | 实时动态更新？ | 能否直接 `.forEach()`？ | 找不到时的返回值 |
| :--- | :--- | :--- | :---: | :---: | :--- |
| `document.getElementById("id")` | 纯 ID 名（**不加 `#`**） | 单个 `Element` | — | — | `null` |
| `document.getElementsByClassName("cls")` | 纯类名（**不加 `.`**） | `HTMLCollection` | ✅ 动态实时 | ❌ 无此方法 | 空集合（`length === 0`） |
| `document.getElementsByTagName("tag")` | 标签名（如 `"li"`） | `HTMLCollection` | ✅ 动态实时 | ❌ 无此方法 | 空集合（`length === 0`） |
| `document.querySelector("css")` | 任意 CSS 选择器 | **首个**匹配 `Element` | — | — | `null` |
| `document.querySelectorAll("css")` | 任意 CSS 选择器 | `NodeList` | ❌ 静态快照 | ✅ 原生支持 | 空列表（`length === 0`） |

### 动手实测：五大选择器 + 动态集合与静态快照对比实验

将下面代码保存为 `dom-selectors.html`，用 Chrome 打开并按 `F12` 切换到 `Console` 面板观察输出与页面样式变化：

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <title>DOM 五大元素选择器实测</title>
    <style>
        body { font-family: Arial, sans-serif; padding: 20px; line-height: 1.8; }
        .fruits { padding: 6px 10px; margin: 4px 0; border-radius: 4px; }
    </style>
</head>
<body>
    <h1 id="my-heading">超市生鲜清单</h1>

    <div class="fruits">Apple</div>
    <div class="fruits">Orange</div>
    <div class="fruits">Banana</div>

    <h4>根茎类蔬菜</h4>
    <ul>
        <li>Beets</li>
        <li>Carrots</li>
        <li>Potatoes</li>
    </ul>

    <h4>非根茎类蔬菜</h4>
    <ul>
        <li>Broccoli</li>
        <li>Celery</li>
        <li>Onions</li>
    </ul>

    <script>
        // 1. getElementById：精准选中唯一元素（找不到返回 null）
        const myHeading = document.getElementById("my-heading");
        myHeading.style.backgroundColor = "#ffe066";
        myHeading.style.textAlign = "center";

        // 2. getElementsByClassName：返回动态 HTMLCollection（类数组）
        const liveFruits = document.getElementsByClassName("fruits");
        // 方式 A：使用 for...of 遍历 HTMLCollection
        for (const fruit of liveFruits) {
            fruit.style.backgroundColor = "#d3f9d8";
        }
        // 方式 B：用 Array.from() 转为真数组后再用 .forEach()
        Array.from(liveFruits).forEach((fruit, index) => {
            fruit.textContent = `${index + 1}. ${fruit.textContent}`;
        });

        // 3. getElementsByTagName：按标签名批量选中所有 <h4> 与 <li>
        const h4Elements = document.getElementsByTagName("h4");
        const liElements = document.getElementsByTagName("li");
        for (const h4 of h4Elements) {
            h4.style.backgroundColor = "#ffd8a8";
        }
        Array.from(liElements).forEach((li) => {
            li.style.backgroundColor = "#e7f5ff";
        });

        // 4. querySelector：只返回匹配 CSS 选择器的“第一个”元素
        const firstFruit = document.querySelector(".fruits");
        firstFruit.style.border = "2px solid #2b8a3e";

        // 5. querySelectorAll：返回静态 NodeList，原生自带 .forEach()
        const staticFruits = document.querySelectorAll(".fruits");
        staticFruits.forEach((item) => {
            item.style.fontWeight = "bold";
        });

        // ==========================================
        // 关键实验：对比“动态 HTMLCollection”与“静态 NodeList”
        // ==========================================
        console.log("新增前 -> liveFruits.length:", liveFruits.length);     // 3
        console.log("新增前 -> staticFruits.length:", staticFruits.length); // 3

        // 动态向页面插入一个新的 .fruits 节点
        const extraFruit = document.createElement("div");
        extraFruit.className = "fruits";
        extraFruit.textContent = "4. Mango（动态新增）";
        document.body.append(extraFruit);

        // 无需重新查询，观察两者长度变化！
        console.log("新增后 -> liveFruits.length:", liveFruits.length);     // 自动变为 4！
        console.log("新增后 -> staticFruits.length:", staticFruits.length); // 依然保持 3！
    </script>
</body>
</html>
```

在 Chrome DevTools Console 中看到的输出如下：

```text
新增前 -> liveFruits.length: 3
新增前 -> staticFruits.length: 3
新增后 -> liveFruits.length: 4
新增后 -> staticFruits.length: 3
```

> [!WARNING]
> **两大高频避坑指南（初学者必踩的 DOM 集合陷阱）**
> 1. **在 `HTMLCollection` 上直接写 `fruits.forEach(...)` 会立刻抛 `TypeError: fruits.forEach is not a function`**。因为 `HTMLCollection.prototype` 上没有定义 `forEach`！遇到它时，要么用 `for (const el of fruits)`，要么先用 `Array.from(fruits)` 或展开运算符 `[...fruits]` 转为真数组。
> 2. **切勿直接正序遍历动态 `HTMLCollection` 并逐个删除其中的元素**！例如 `for (let i = 0; i < liveFruits.length; i++) { liveFruits[i].remove(); }` —— 当你删掉下标 `0` 时，原本下标 `1` 的元素会瞬间往前挪补位到 `0`，下一次循环 `i` 变成 `1` 就会把补位上来的元素直接跳过，导致只删掉一半！解决办法：先用 `Array.from(liveFruits)` 拷贝成静态数组再删，或使用 `querySelectorAll` 拿到静态快照。

---

## 三、DOM 树节点导航（DOM Navigation）：在父子与兄弟之间精准游走

当你已经拿到某一个元素（比如通过 ID 定位到列表容器 `ul`，或通过事件触发点 `event.target` 拿到用户点击的按钮），往往不需要再从头调用 `document.querySelector`，而是顺着 DOM 树的亲属关系直接“上下左右”移动（对应原课 `08:32:04`）。

核心的 **6 个元素级导航属性** 如下：
1. `element.firstElementChild`：当前元素的**第一个子元素**
2. `element.lastElementChild`：当前元素的**最后一个子元素**
3. `element.nextElementSibling`：当前元素的**下一个同级兄弟元素**
4. `element.previousElementSibling`：当前元素的**上一个同级兄弟元素**
5. `element.parentElement`：当前元素的**直接父元素**
6. `element.children`：当前元素的**全部直接子元素**（返回动态 `HTMLCollection`）

### 为什么强烈建议带 `Element` 词缀？（`firstChild` vs `firstElementChild`）

HTML 代码为了美观，标签之间通常都有**换行和缩进空格**。在浏览器的 DOM 解析器眼里，这些空白字符也会生成真实的 **`#text` 空白文本节点**！对照下面这张节点排布图就能一眼看清：

```text
HTML 源码：
<ul id="fruits">
    <li id="apple">apple</li>
    <li id="orange">orange</li>
</ul>

内存中的真实子节点序列（childNodes）：
  [0] #text ("\n    ")          <-- ul.firstChild 指向这个看不见的空白文本！
  [1] <li id="apple">apple</li> <-- ul.firstElementChild 精准跳过空白，直接命中它！
  [2] #text ("\n    ")          <-- apple.nextSibling 指向空白！
  [3] <li id="orange">orange</li> <-- apple.nextElementSibling 精准命中 orange！
  [4] #text ("\n")
```

因此，除非你明确需要读取纯文本节点，否则日常操作 HTML 标签时**一律优先使用带 `Element` 的属性**（`firstElementChild`、`lastElementChild`、`nextElementSibling`、`previousElementSibling`、`parentElement`、`children`）。

### 动手实测：三组清单的 DOM 导航完整示例

将以下代码保存为 `dom-navigation.html` 并用浏览器打开（忠实还原 Bro Code 原课的水果/蔬菜/甜点三列表结构）：

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <title>DOM 树节点导航实测</title>
    <style>
        body { font-family: Arial, sans-serif; padding: 20px; }
        ul { border: 1px solid #ced4da; padding: 12px 32px; border-radius: 6px; width: 260px; }
        li { padding: 4px 8px; margin: 4px 0; }
    </style>
</head>
<body>
    <ul id="fruits">
        <li id="apple">apple</li>
        <li id="orange">orange</li>
        <li id="banana">banana</li>
    </ul>

    <ul id="vegetables">
        <li id="carrots">carrots</li>
        <li id="onions">onions</li>
        <li id="potatoes">potatoes</li>
    </ul>

    <ul id="desserts">
        <li id="cake">cake</li>
        <li id="pie">pie</li>
        <li id="ice-cream">ice cream</li>
    </ul>

    <script>
        // 1. firstElementChild：把每个 <ul> 的第一个子元素高亮为浅黄色
        const ulElements = document.querySelectorAll("ul");
        ulElements.forEach((ul) => {
            const firstChild = ul.firstElementChild;
            firstChild.style.backgroundColor = "#fff3bf";
        });

        // 2. lastElementChild：把 #fruits 的最后一个子元素标为浅蓝色
        const fruitsUl = document.getElementById("fruits");
        const lastFruit = fruitsUl.lastElementChild;
        lastFruit.style.backgroundColor = "#d0ebff";
        console.log("fruits 最后一个子元素:", lastFruit.textContent); // "banana"

        // 3. nextElementSibling：从 apple 跳到下一个兄弟 orange；从 #fruits 跳到整个 #vegetables 列表
        const appleEl = document.getElementById("apple");
        const nextOfApple = appleEl.nextElementSibling;
        nextOfApple.style.borderLeft = "4px solid #f76707";
        console.log("apple 的下一个兄弟:", nextOfApple.textContent); // "orange"

        const nextList = fruitsUl.nextElementSibling;
        nextList.style.borderColor = "#2b8a3e";
        console.log("fruits 的下一个兄弟列表 ID:", nextList.id); // "vegetables"

        // 4. previousElementSibling：从 potatoes 往回找它的上一个兄弟 onions
        const potatoesEl = document.getElementById("potatoes");
        const prevOfPotatoes = potatoesEl.previousElementSibling;
        prevOfPotatoes.style.backgroundColor = "#e5dbff";
        console.log("potatoes 的上一个兄弟:", prevOfPotatoes.textContent); // "onions"

        // 5. parentElement：从 #cake 向上找到它所属的整个 <ul id="desserts">
        const cakeEl = document.getElementById("cake");
        const parentUl = cakeEl.parentElement;
        parentUl.style.border = "2px dashed #e64980";
        console.log("cake 的父元素 ID:", parentUl.id); // "desserts"

        // 6. children：获取 #desserts 全部直接子元素（HTMLCollection），转为数组后遍历
        const dessertChildren = parentUl.children;
        console.log("desserts 子元素数量:", dessertChildren.length); // 3
        Array.from(dessertChildren).forEach((child, idx) => {
            child.textContent = `[甜点 ${idx + 1}] ${child.textContent}`;
        });
    </script>
</body>
</html>
```

浏览器 Console 实测输出：

```text
fruits 最后一个子元素: banana
apple 的下一个兄弟: orange
fruits 的下一个兄弟列表 ID: vegetables
potatoes 的上一个兄弟: onions
cake 的父元素 ID: desserts
desserts 子元素数量: 3
```

---

## 四、动态创建、插入与删除 HTML 元素（四步法）及 DOM 安全边界

不仅能读取和修改已有节点，JavaScript 还能凭空创建全新的 HTML 标签、精准插入到 DOM 树的任何位置，或者彻底销毁某个节点（对应原课 `08:47:31`）。

### 1. 标准四步法（Create → Configure → Insert → Remove）

| 步骤 | 核心 API | 作用说明 |
| :--- | :--- | :--- |
| **Step 1 创建** | `document.createElement("tagName")` | 在内存中新建一个孤立的 DOM 元素（此时页面上还看不到它） |
| **Step 2 配置** | `.textContent` / `.id` / `.className` / `.style` / `.setAttribute()` | 为新元素赋予内容、属性与样式 |
| **Step 3 插入** | `parent.append(el)` / `parent.prepend(el)` / `parent.insertBefore(newEl, refEl)` | 将新元素挂载到 DOM 树中：末尾追加、开头前置、或插入到指定兄弟节点之前 |
| **Step 4 移除** | `parent.removeChild(el)` 或现代简写 `el.remove()` | 将指定元素从 DOM 树中摘除 |

### 2. 动手实测：完整增删改综合实验（盒子区 + 有序水果列表）

保存为 `dom-manipulation.html` 并用浏览器打开，按步骤观察每一种插入与删除方法的效果：

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <title>动态增删改 HTML 元素实测</title>
    <style>
        body { font-family: Arial, sans-serif; padding: 20px; }
        .box {
            border: 3px solid #343a40;
            border-radius: 6px;
            padding: 12px;
            margin: 10px 0;
            min-height: 70px;
        }
        #fruits {
            border: 3px solid #2b8a3e;
            padding: 16px 36px;
            font-size: 1.2rem;
            width: 300px;
        }
    </style>
</head>
<body>
    <!-- 实验区 A：4 个独立盒子 -->
    <div id="box1" class="box"><p>Box 1</p></div>
    <div id="box2" class="box"><p>Box 2</p></div>
    <div id="box3" class="box"><p>Box 3</p></div>
    <div id="box4" class="box"><p>Box 4</p></div>

    <!-- 实验区 B：有序水果清单 -->
    <ol id="fruits">
        <li id="apple">apple</li>
        <li id="orange">orange</li>
        <li id="banana">banana</li>
    </ol>

    <!-- 实验区 C：textContent 与 innerHTML 安全对比展示区 -->
    <h3>安全渲染对比（防御 DOM 型 XSS）</h3>
    <p>使用 textContent：<span id="safe-slot"></span></p>
    <p>使用 innerHTML（仅演示渲染差异）：<span id="html-slot"></span></p>

    <script>
        // ==========================================
        // 实验区 A：创建 <h1> 并精准插入指定位置
        // ==========================================
        // Step 1: 在内存中创建元素
        const newH1 = document.createElement("h1");

        // Step 2: 设置文本内容、ID 与行内样式
        newH1.textContent = "我是由 JS 动态创建的标题！";
        newH1.id = "myH1";
        newH1.style.color = "tomato";
        newH1.style.textAlign = "center";

        // Step 3: 选择挂载位置（以下几种方式可逐一取消注释体验）
        // 方式 3a：挂到 <body> 最末尾 -> document.body.append(newH1);
        // 方式 3b：挂到 <body> 最开头 -> document.body.prepend(newH1);
        // 方式 3c：挂到 #box1 内部末尾 -> document.getElementById("box1").append(newH1);

        // 方式 3d：精准插入到 #box1 与 #box2 之间（即插入到 box2 之前）
        const box2 = document.getElementById("box2");
        document.body.insertBefore(newH1, box2);

        // Step 4: 删除元素演示（取消下面任意一行注释即可删除刚才插入的 newH1）
        // document.body.removeChild(newH1); // 传统标准写法（需要知道父节点）
        // newH1.remove();                   // 现代 ES/DOM 简洁写法

        // ==========================================
        // 实验区 B：向有序列表 <ol id="fruits"> 精准插入与删除 <li>
        // ==========================================
        const newListItem = document.createElement("li");
        newListItem.textContent = "coconut（动态插入）";
        newListItem.id = "coconut";
        newListItem.style.fontWeight = "bold";
        newListItem.style.backgroundColor = "#d8f5a2";

        const fruitsList = document.getElementById("fruits");
        // 通过 querySelectorAll 获取所有列表项，即使没有 ID 也能按索引定位！
        const currentItems = document.querySelectorAll("#fruits li");
        // 将 coconut 插入到索引 1（orange）之前，使其成为第 2 项
        fruitsList.insertBefore(newListItem, currentItems[1]);

        // 删除演示：移除原有的 banana 项
        const bananaEl = document.getElementById("banana");
        fruitsList.removeChild(bananaEl);

        console.log("当前水果列表顺序:", Array.from(fruitsList.children).map((el) => el.textContent));

        // ==========================================
        // 实验区 C：textContent vs innerHTML 渲染差异演示
        // ==========================================
        const untrustedLabel = "<b>访客昵称</b>（测试尖括号 <tag>）";
        // 安全：textContent 把所有字符严格当纯文本显示，绝不解析为 HTML 标签
        document.getElementById("safe-slot").textContent = untrustedLabel;
        // 危险汇聚点：innerHTML 会调用 HTML 解析器把 <b> 渲染成粗体标签
        document.getElementById("html-slot").innerHTML = untrustedLabel;
    </script>
</body>
</html>
```

在 Chrome DevTools Console 中的预期输出为：

```text
当前水果列表顺序: (3) ['apple', 'coconut（动态插入）', 'orange']
```

同时观察页面最底部实验区 C：
- `textContent` 原封不动地安全显示出字面文本 `<b>访客昵称</b>（测试尖括号 <tag>）`；
- `innerHTML` 则把 `<b>` 解析成了真正的加粗 DOM 元素，并且把 `<tag>` 当成了未知标签吞掉不可见！

### 3. 前端安全防御：严守 `textContent` 与 `innerHTML` 的边界

在 Web 安全领域，**DOM 型跨站脚本攻击（DOM-based XSS）** 最经典的成因，就是开发者把来自 URL 参数、用户输入、LocalStorage 或接口响应的不可信文本直接塞进了 `element.innerHTML = ...` 这样的**危险汇聚点（Sink）**。

牢记两条防御铁律：
1. **默认使用 `textContent`**：只要展示的是纯数据（用户名、标题、评论、价格），永远使用 `textContent` 配合 `document.createElement()`，浏览器会自动完成字符转义，从根源消灭 HTML 注入。
2. **必须渲染富文本时严禁裸拼接**：仅在确有必要渲染受控富文本时，先经过成熟的白名单消毒库（如 DOMPurify）净化，并配合后端 **CSP（Content-Security-Policy）** 作为纵深防御。

> [!TIP]
> **逆向视角衔接 #2：用 DOM 断点（DOM Breakpoints）精准揪出“到底是谁改了页面”**
> 在分析网页交互、隐藏校验字段或动态渲染内容时，你经常看到页面上某个 `<div>` 的文字、隐藏 `<input>` 的 `value` 或者验证码图片突然刷新了，但在几万行压缩 JS 里根本搜不到关键字。此时只需在 Chrome DevTools 的 `Elements` 面板右键点击那个会变化的元素（或其父容器），选择 **Break on**：
> - **`subtree modifications`**：该元素内部有子节点被 `append` / `insertBefore` / `remove` 时立刻断下；
> - **`attribute modifications`**：该元素的 HTML 特性（Attribute，如 `class`、`src`、`data-*` 或通过 `setAttribute()` 修改的特性）被改写时立刻断下。**注意避坑**：此断点监控的是 **HTML 特性（Attribute）** 而非普通 DOM 属性（Property）——对于常见文本输入框（`<input type="text">` / `<input type="password">`），JS 执行 `el.value = "..."` 仅更新内部值状态而不会改写 HTML `value` 特性，通常**不会**触发此断点（需借助 `Object.defineProperty` Hook `HTMLInputElement.prototype.value` 或事件断点追踪）；而 `<input type="hidden">`（其 `.value` 默认反射至 HTML `value` 特性）或显式调用 `el.setAttribute("value", ...)` 才会触发；
> - **`node removal`**：该节点本身被删除时断下。
>
> 一旦断住，立刻查看右侧 `Call Stack`，你就会精准停在执行 DOM 修改的那一行业务源码上！

### 4. 调试观测实战：`MutationObserver` 与动态节点追踪

如果不希望因为打断点而暂停页面交互，只想在浏览器 Console 中持续记录一段时间内所有的 DOM 增删改明细，可以直接使用浏览器标准内置 API **`MutationObserver`**；而在分析动态加载模块（如 JSONP 或按需插入 `<script>`）时，也可以在本地测试页的控制台里临时对 `document.createElement` 做只读日志包装：

```javascript
// ==========================================
// 观测技巧 A：用 MutationObserver 实时监听 #fruits 的任何子树与属性变动
// ==========================================
const targetNode = document.getElementById("fruits");
const observer = new MutationObserver((mutationsList) => {
    for (const mutation of mutationsList) {
        console.log(
            "[DOM 变动类型]", mutation.type,
            "新增节点:", mutation.addedNodes,
            "移除节点:", mutation.removedNodes
        );
    }
});
// 开启监听：子节点增删、属性变动以及所有后代子树变动
observer.observe(targetNode, { childList: true, attributes: true, subtree: true });
```

```javascript
// ==========================================
// 观测技巧 B：本地学习/授权调试中追踪动态 <script> 标签创建来源
// ==========================================
const rawCreateElement = document.createElement.bind(document);
document.createElement = function (tagName, options) {
    const el = rawCreateElement(tagName, options);
    if (String(tagName).toLowerCase() === "script") {
        console.log("[观测] 代码动态创建了一个 <script> 元素");
        console.trace("触发调用栈");
    }
    return el;
};
```

> [!TIP]
> **逆向视角衔接 #3：什么时候用 DOM 断点，什么时候用 `MutationObserver` / Hook？**
> 当你已经知道目标元素是谁（例如页面上的隐藏 `<input>` 或数据容器）且想立刻定位修改它的源码行号时，**DOM 断点**效率最高；而当目标元素还没创建出来（例如点击按钮后才临时生成 `<script>`、`<canvas>` 或弹窗 DOM）时，用 **`MutationObserver` 监听父容器**或**临时包装 `document.createElement` 打印 `console.trace()`** 就能提前守株待兔，把完整调用栈收入囊中。

---

## 课后动手小练习

### 练习 1：动态集合 vs 静态快照结果预测

假设页面中初始有 2 个 `<p class="note">` 元素。不运行浏览器，请预测下面这段 JavaScript 执行结束后，控制台打印出的 4 个数字分别是多少，并简述原因：

```javascript
const liveNotes = document.getElementsByClassName("note");
const staticNotes = document.querySelectorAll(".note");

console.log("1:", liveNotes.length);
console.log("2:", staticNotes.length);

const extra = document.createElement("p");
extra.className = "note";
extra.textContent = "第三条笔记";
document.body.append(extra);

console.log("3:", liveNotes.length);
console.log("4:", staticNotes.length);
```

<details><summary>点击查看参考答案与解析</summary>

**预期输出**：

```text
1: 2
2: 2
3: 3
4: 2
```

**原理解析**：
- `getElementsByClassName("note")` 返回的是**动态 `HTMLCollection`**，它底层与 DOM 树保持实时联动，因此向 `document.body` 追加第 3 个 `.note` 元素后，`liveNotes.length` 自动增长为 `3`。
- `querySelectorAll(".note")` 返回的是**静态 `NodeList` 快照**，只记录调用那一瞬间的匹配结果，后续 DOM 增删不会改变 `staticNotes.length`（仍为 `2`）。

</details>

---

### 练习 2：将不安全的 `innerHTML` 列表渲染重构为安全 DOM 操作

下面这段留言板渲染函数直接用 `innerHTML += ...` 拼接用户提交的字符串，存在明显的安全隐患与性能重绘问题。请用本课学到的 `document.createElement()`、`textContent`、`append()` 将其改写为**防御 DOM-XSS 的安全版本**，并再写一个 `removeLastComment()` 函数删除最后一条留言（需做好列表为空时的边界判断）：

```javascript
// ❌ 不安全旧代码（待重构）
function addCommentUnsafe(commentText) {
    const list = document.getElementById("comment-list");
    list.innerHTML += "<li>" + commentText + "</li>";
}
```

<details><summary>点击查看参考答案与解析</summary>

```javascript
// ✅ 安全重构版：零 innerHTML 拼接，天然免疫标签注入
function addCommentSafe(commentText) {
    const list = document.getElementById("comment-list");
    if (!list) return;

    // 1. 创建新 <li> 元素
    const li = document.createElement("li");
    // 2. 严格使用 textContent 写入纯文本，所有 < > 字符均自动转义展示
    li.textContent = String(commentText);
    // 3. 仅增量追加新节点，避免 innerHTML += 导致整棵列表反复销毁重建
    list.append(li);
}

// 删除最后一条留言（利用 lastElementChild 并防御空列表）
function removeLastComment() {
    const list = document.getElementById("comment-list");
    if (!list || !list.lastElementChild) {
        console.log("留言列表已经为空，无需删除");
        return;
    }
    list.removeChild(list.lastElementChild);
}
```

**为什么比 `list.innerHTML += ...` 更好？**
1. **安全性**：即便 `commentText` 包含 `<img ...>` 或 `<script>` 文本，也只会作为普通字符显示在页面上，不会被解析为 HTML。
2. **性能与状态保留**：`innerHTML +=` 会把整个 `<ul>` 内所有旧节点序列化成字符串再全部重新解析，导致原有节点上绑定的事件监听器（下一课核心内容）全部丢失；而 `append()` 只增量插入新节点，完全不影响已有元素。

</details>

---

### 练习 3：浏览器调试与逆向追踪实战题

假设你打开了一个本地测试网页，页面中有一个隐藏容器 `<div id="status-box" data-state="init"></div>`。每隔 2 秒，页面里某段混淆过的脚本会偷偷修改它的 `data-state` 属性并在里面插入一个新的 `<span>` 节点。
1. 如果你只想借助 Chrome DevTools 的 **DOM Breakpoints** 直接暂停在那行修改 `data-state` 的 JS 代码上，应该在 `Elements` 面板对该节点勾选哪一个选项？
2. 如果你想不暂停页面，而是在控制台持续打印每次 `data-state` 变更前后的值，请写出一段配置完整的 `MutationObserver` 代码片段。

<details><summary>点击查看参考答案与解析</summary>

1. **应勾选的 DOM 断点类型**：
   在 Chrome DevTools 的 `Elements` 面板右键点击 `<div id="status-box">`，选择 **Break on → `attribute modifications`**（属性修改断点）。当 JS 执行 `el.setAttribute("data-state", ...)` 或 `el.dataset.state = ...` 的瞬间，调试器会立刻暂停，并在右侧 `Call Stack` 显示触发修改的源文件和行号。如果还想同时捕获内部插入 `<span>` 的代码，再勾选 **`subtree modifications`** 即可。

2. **使用 `MutationObserver` 记录属性变更前后的旧值与新值**：

```javascript
const statusBox = document.getElementById("status-box");

const observer = new MutationObserver((mutations) => {
    for (const m of mutations) {
        if (m.type === "attributes" && m.attributeName === "data-state") {
            const newVal = m.target.getAttribute("data-state");
            console.log(`[属性监控] data-state 变更: "${m.oldValue}" -> "${newVal}"`);
        }
    }
});

// 关键配置：attributeOldValue: true 用于保留修改前的旧属性值
observer.observe(statusBox, {
    attributes: true,
    attributeFilter: ["data-state"],
    attributeOldValue: true
});
```

</details>

<!-- NEXT_STEP_NAV_START -->
---

> ⬅️ 上一课：[异步编程初探与异常处理](./13-async-basics-and-error-handling.md) ｜ 📖 [本课目录](./README.md) ｜ ➡️ 下一课：[鼠标/键盘事件、NodeList、classList 与交互实战](./15-dom-events-nodelists-and-classlist.md)

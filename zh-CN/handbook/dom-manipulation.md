---
title: "DOM 操作"
source: https://www.typescriptlang.org/docs/handbook/dom-manipulation.html
translated: true
---

## DOM 操作

### *探索 `HTMLElement` 类型*

在标准化后的 20 多年里，JavaScript 已经走过了漫长的道路。虽然在 2020 年，JavaScript 可以用于服务器、数据科学，甚至物联网设备，但重要的是要记住它最流行的使用场景：Web 浏览器。

网站由 HTML 和/或 XML 文档组成。这些文档是静态的，它们不会改变。*文档对象模型（DOM）*是浏览器实现的一种编程接口，用于让静态网站具备功能性。DOM API 可用于改变文档的结构、样式和内容。该 API 非常强大，以至于围绕它开发了无数的前端框架（jQuery、React、Angular 等），使动态网站的开发变得更加容易。

TypeScript 是 JavaScript 的类型化超集，它附带了 DOM API 的类型定义。这些定义在任何默认的 TypeScript 项目中都可以直接使用。在 *lib.dom.d.ts* 的 20,000 多行定义中，有一个格外突出：`HTMLElement`。这个类型是使用 TypeScript 进行 DOM 操作的支柱。

> 你可以浏览 [DOM 类型定义](https://github.com/microsoft/TypeScript/blob/main/tsc/internal/bundled/libs/lib.dom.d.ts) 的源代码

## 基本示例

给出一个简化的 *index.html* 文件：

```
<!DOCTYPE html>
<html lang="en">
  <head><title>TypeScript Dom Manipulation</title></head>
  <body>
    <div id="app"></div>
    <!-- Assume index.js is the compiled output of index.ts -->
    <script src="index.js"></script>
  </body>
</html>
```

让我们探索一个 TypeScript 脚本，它向 `#app` 元素添加一个 `<p>Hello, World!</p>` 元素。

```
// 1. Select the div element using the id property
const app = document.getElementById("app");

// 2. Create a new <p></p> element programmatically
const p = document.createElement("p");

// 3. Add the text content
p.textContent = "Hello, World!";

// 4. Append the p element to the div element
app?.appendChild(p);
```

编译并运行 *index.html* 页面后，得到的 HTML 将是：

```
<div id="app">
  <p>Hello, World!</p>
</div>
```

## `Document` 接口

TypeScript 代码的第一行使用了一个全局变量 `document`。检查这个变量可以看到它是由 *lib.dom.d.ts* 文件中的 `Document` 接口定义的。这段代码片段包含对两个方法的调用：`getElementById` 和 `createElement`。

### `Document.getElementById`

该方法的定义如下：

```
getElementById(elementId: string): HTMLElement | null;
```

给它传入一个元素 id 字符串，它将返回 `HTMLElement` 或 `null`。这个方法引入了最重要的类型之一：`HTMLElement`。它是其他所有元素接口的基接口。例如，代码示例中的 `p` 变量类型是 `HTMLParagraphElement`。还要注意，这个方法可能返回 `null`。这是因为在运行时之前，该方法无法确定是否真的能找到指定的元素。在代码片段的最后一行，使用了新的*可选链*运算符来调用 `appendChild`。

### `Document.createElement`

这个方法的定义是（我省略了*已废弃*的定义）：

```
createElement<K extends keyof HTMLElementTagNameMap>(tagName: K, options?: ElementCreationOptions): HTMLElementTagNameMap[K];
createElement(tagName: string, options?: ElementCreationOptions): HTMLElement;
```

这是一个重载函数定义。第二个重载最简单，工作方式与 `getElementById` 方法非常相似。传入任意 `string`，它将返回一个标准的 HTMLElement。这个定义使开发者能够创建独特的 HTML 元素标签。

例如，`document.createElement('xyz')` 返回一个 `<xyz></xyz>` 元素，显然这不是 HTML 规范中指定的元素。

> 有兴趣的读者可以使用 `document.getElementsByTagName` 与自定义标签元素交互

对于 `createElement` 的第一个定义，它使用了一些高级泛型模式。最好把它拆开来理解，从泛型表达式开始：`<K extends keyof HTMLElementTagNameMap>`。这个表达式定义了一个泛型参数 `K`，它被*约束*为接口 `HTMLElementTagNameMap` 的键。该映射接口包含每个指定的 HTML 标签名及其对应的类型接口。例如，下面是前 5 个映射值：

```
interface HTMLElementTagNameMap {
    "a": HTMLAnchorElement;
    "abbr": HTMLElement;
    "address": HTMLElement;
    "applet": HTMLAppletElement;
    "area": HTMLAreaElement;
        ...
}
```

有些元素没有表现出独特的属性，因此只返回 `HTMLElement`，但其他类型确实有独特的属性和方法，因此返回它们特定的接口（该接口会扩展或实现 `HTMLElement`）。

现在来看 `createElement` 定义的其余部分：`(tagName: K, options?: ElementCreationOptions): HTMLElementTagNameMap[K]`。第一个参数 `tagName` 被定义为泛型参数 `K`。TypeScript 解释器足够智能，能够从该参数*推断*出泛型参数。这意味着开发者在使用该方法时不必指定泛型参数；传给 `tagName` 参数的任何值都会被推断为 `K`，从而可以在定义的其余部分中使用。事实正是如此：返回值 `HTMLElementTagNameMap[K]` 接受 `tagName` 参数，并用它返回相应的类型。代码片段中的 `p` 变量之所以获得 `HTMLParagraphElement` 类型，正是靠这个定义。如果代码是 `document.createElement('a')`，那么它将是一个 `HTMLAnchorElement` 类型的元素。

## `Node` 接口

`document.getElementById` 函数返回一个 `HTMLElement`。`HTMLElement` 接口扩展自 `Element` 接口，而 `Element` 接口又扩展自 `Node` 接口。这种原型式扩展使所有 `HTMLElement` 都能使用一组标准方法。在代码片段中，我们使用 `Node` 接口上定义的一个属性把新的 `p` 元素追加到网站上。

### `Node.appendChild`

代码片段的最后一行是 `app?.appendChild(p)`。前面 `document.getElementById` 一节详细说明，这里使用*可选链*运算符是因为 `app` 在运行时可能为 null。`appendChild` 方法定义如下：

```
appendChild<T extends Node>(newChild: T): T;
```

这个方法的工作方式与 `createElement` 方法类似，泛型参数 `T` 是从 `newChild` 参数推断出来的。`T` 被*约束*为另一个基接口 `Node`。

## `children` 与 `childNodes` 的区别

前面本文详细说明了 `HTMLElement` 接口扩展自 `Element`，而 `Element` 又扩展自 `Node`。在 DOM API 中有一个*子元素*（children）的概念。例如下面的 HTML 中，`p` 标签是 `div` 元素的子元素：

```
<div>
  <p>Hello, World</p>
  <p>TypeScript!</p>
</div>;

const div = document.getElementsByTagName("div")[0];

div.children;
// HTMLCollection(2) [p, p]

div.childNodes;
// NodeList(2) [p, p]
```

捕获 `div` 元素后，`children` 属性将返回一个包含 `HTMLParagraphElement` 的 `HTMLCollection` 列表。`childNodes` 属性将返回一个类似的 `NodeList` 节点列表。每个 `p` 标签仍然是 `HTMLParagraphElement` 类型，但 `NodeList` 可以包含 `HTMLCollection` 列表所不能包含的其他*HTML 节点*。

修改 HTML，移除其中一个 `p` 标签，但保留文本。

```
<div>
  <p>Hello, World</p>
  TypeScript!
</div>;

const div = document.getElementsByTagName("div")[0];

div.children;
// HTMLCollection(1) [p]

div.childNodes;
// NodeList(2) [p, text]
```

看看这两个列表如何变化。`children` 现在只包含 `<p>Hello, World</p>` 元素，而 `childNodes` 包含一个 `text` 节点而不是两个 `p` 节点。`NodeList` 中的 `text` 部分是包含文本 `TypeScript!` 的字面 `Node`。`children` 列表不包含这个 `Node`，因为它不被视为 `HTMLElement`。

## `querySelector` 和 `querySelectorAll` 方法

这两个方法都是获取符合更独特约束条件的 DOM 元素列表的好工具。它们在 *lib.dom.d.ts* 中的定义如下：

```
/**
 * Returns the first element that is a descendant of node that matches selectors.
 */
querySelector<K extends keyof HTMLElementTagNameMap>(selectors: K): HTMLElementTagNameMap[K] | null;
querySelector<K extends keyof SVGElementTagNameMap>(selectors: K): SVGElementTagNameMap[K] | null;
querySelector<E extends Element = Element>(selectors: string): E | null;

/**
 * Returns all element descendants of node that match selectors.
 */
querySelectorAll<K extends keyof HTMLElementTagNameMap>(selectors: K): NodeListOf<HTMLElementTagNameMap[K]>;
querySelectorAll<K extends keyof SVGElementTagNameMap>(selectors: K): NodeListOf<SVGElementTagNameMap[K]>;
querySelectorAll<E extends Element = Element>(selectors: string): NodeListOf<E>;
```

`querySelectorAll` 的定义与 `getElementsByTagName` 类似，只是它返回一个新类型：`NodeListOf`。这个返回类型本质上是标准 JavaScript 列表元素的一个自定义实现。可以说，把 `NodeListOf<E>` 替换为 `E[]` 会得到非常相似的使用体验。`NodeListOf` 只实现了以下属性和方法：`length`、`item(index)`、`forEach((value, key, parent) => void)` 以及数字索引。此外，这个方法返回的是*元素*列表，而不是*节点*列表，而 `.childNodes` 方法返回的是 `NodeList`。虽然这看起来似乎不一致，但请注意 `Element` 接口扩展自 `Node`。

要查看这些方法的实际效果，请修改现有代码如下：

```
<ul>
  <li>First :)</li>
  <li>Second!</li>
  <li>Third times a charm.</li>
</ul>;

const first = document.querySelector("li"); // returns the first li element
const all = document.querySelectorAll("li"); // returns the list of all li elements
```

## 想了解更多？

*lib.dom.d.ts* 类型定义最棒的一点是，它们反映了 Mozilla Developer Network (MDN) 文档站点中标注的类型。例如，`HTMLElement` 接口在 MDN 上的这个 [HTMLElement 页面](https://developer.mozilla.org/docs/Web/API/HTMLElement)中有文档说明。这些页面列出了所有可用的属性、方法，有时甚至还有示例。这些页面的另一个优点是，它们提供了指向相应标准文档的链接。这是 [W3C 关于 HTMLElement 的推荐标准](https://www.typescriptlang.org/docs/handbook/https:/www.w3.org/TR/html52/dom.html#htmlelement) 的链接。

来源：

* [ECMA-262 标准](https://www.typescriptlang.org/docs/handbook/http:/www.ecma-international.org/ecma-262/10.0/index.html)
* [DOM 简介](https://developer.mozilla.org/docs/Web/API/Document_Object_Model/Introduction)

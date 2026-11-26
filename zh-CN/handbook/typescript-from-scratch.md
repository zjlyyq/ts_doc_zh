---
title: "面向新程序员的 TypeScript"
source: https://www.typescriptlang.org/docs/handbook/typescript-from-scratch.html
translated: true
---

恭喜你选择 TypeScript 作为你的入门语言之一——你已经做出了明智的决定！

你可能已经听说 TypeScript 是 JavaScript 的一种「风味」或「变体」。
TypeScript（TS）与 JavaScript（JS）之间的关系在现代编程语言中相当独特，因此进一步了解这种关系，有助于你理解 TypeScript 是如何在 JavaScript 之上增添内容的。

## 什么是 JavaScript？简要历史

JavaScript（也称 ECMAScript）最初只是作为一种用于浏览器的简单脚本语言而诞生。
在它被发明出来的时候，人们预计它只被用来编写嵌入网页的简短代码片段——写超过几十行代码在当时算是相当不寻常的事。
因此，早期的网页浏览器执行这类代码的速度相当慢。
不过随着时间推移，JS 变得越来越流行，Web 开发者开始用它来创建交互式体验。

浏览器开发者针对 JS 使用量的增长做出了回应：优化执行引擎（动态编译）并扩展它能做的事情（添加 API），这反过来又让 Web 开发者更多地使用它。
在现代网站上，你的浏览器经常要运行跨越数十万行代码的应用程序。
这就是「Web」漫长而渐进的发展过程：从一个由静态页面构成的简单网络，演变为承载各种丰富*应用程序*的平台。

不仅如此，JS 的流行程度已经让它走出了浏览器的范畴，例如使用 node.js 实现 JS 服务器。
JS「随处可运行」的特性使其成为跨平台开发中颇具吸引力的选择。
如今有许多开发者*只*用 JavaScript 就能编写完整个技术栈！

总而言之，我们拥有一门最初为快速用途而设计的语言，后来成长为编写数百万行应用程序的成熟工具。
每种语言都有自己的*怪癖*——古怪之处和意外行为，而 JavaScript 平凡的出身使它拥有*很多*这样的怪癖。例如：

* JavaScript 的相等运算符（`==`）会对其操作数进行*强制转换*，从而导致意外行为：

  ```
  if ("" == 0) {
    // It is! But why??
  }
  if (1 < x < 3) {
    // True for *any* value of x!
  }
  ```
* JavaScript 还允许访问不存在的属性：

  ```
  const obj = { width: 10, height: 15 };
  // Why is this NaN? Spelling is hard!
  const area = obj.width * obj.heigth;
  ```

大多数编程语言在遇到这类错误时会抛出异常，有些语言会在编译期间（也就是在任何代码运行之前）就这样做。
编写小程序时，这些怪癖虽然恼人但尚可应付；而在编写成百上千行代码的应用程序时，这些层出不穷的意外就成了严重的问题。

## TypeScript：静态类型检查器

前面我们说过，有些语言根本不会让那些有 bug 的程序运行起来。
在不运行代码的情况下检测代码中的错误，称为*静态检查*。
根据所操作的值的种类来判断什么算错误、什么不算，这称为静态*类型*检查。

TypeScript 会在执行之前检查程序中的错误，并且依据的是*值的种类*，因此它是一个*静态类型检查器*。
例如，上面最后一个例子之所以有错误，是因为 `obj` 的*类型*。
以下是 TypeScript 发现的错误：

```
const obj = { width: 10, height: 15 };
const area = obj.width * obj.heigth;
```

### JavaScript 的带类型超集

那么，TypeScript 与 JavaScript 究竟是什么关系呢？

#### 语法

TypeScript 是一门作为 JavaScript *超集*的语言：因此 JS 语法在 TS 中都是合法的。
语法指的是我们书写文本以构成程序的方式。
例如，下面这段代码有一个*语法*错误，因为它缺少一个 `)`：

```
let a = (4
```

TypeScript 不会因为语法问题而把任何 JavaScript 代码判为错误。
这意味着你可以把任何可正常工作的 JavaScript 代码放进 TypeScript 文件，而不必担心它具体是怎么写的。

#### 类型

不过，TypeScript 是一个*带类型的*超集，这意味着它增加了关于不同种类的值如何使用的规则。
前面关于 `obj.heigth` 的错误并不是*语法*错误：它是以不正确的方式使用某种值（即某个*类型*）的错误。

再举一个例子，下面这段 JavaScript 代码你可以在浏览器中运行，而且它*会*打印出一个值：

```
console.log(4 / []);
```

这段语法上合法的程序会打印 `Infinity`。
然而 TypeScript 认为用数字除以数组是无意义的操作，因此会报错：

```
console.log(4 / []);
```

你也许真的*就是*想用数字除以数组，可能只是想看看会发生什么，但大多数情况下，这都是一个编程错误。
TypeScript 的类型检查器被设计为既让正确的程序通过，又尽可能多地捕获常见错误。
（稍后我们会学习一些设置，用来配置 TypeScript 检查代码的严格程度。）

如果你把一些代码从 JavaScript 文件移到 TypeScript 文件，根据代码的写法不同，你可能会看到*类型错误*。
这些可能是代码中真正存在的问题，也可能是 TypeScript 过于保守。
在整本指南中，我们会演示如何添加各种 TypeScript 语法来消除这类错误。

#### 运行时行为

TypeScript 同时也是一门保留 JavaScript *运行时行为*的编程语言。
例如，在 JavaScript 中除以零会得到 `Infinity`，而不是抛出运行时异常。
作为一条原则，TypeScript **绝不**改变 JavaScript 代码的运行时行为。

这意味着，如果你把代码从 JavaScript 移到 TypeScript，它**保证**会以相同的方式运行，即使 TypeScript 认为这段代码存在类型错误。

保持与 JavaScript 相同的运行时行为，是 TypeScript 的一项根本承诺，因为它意味着你可以在两种语言之间轻松切换，而不必担心那些可能让程序停止工作的细微差异。

#### 类型被擦除

大体而言，TypeScript 的编译器检查完你的代码之后，会*擦除*类型，生成最终的「编译后」代码。
这意味着代码一旦被编译，得到的纯 JS 代码中就不再含有任何类型信息。

这也意味着 TypeScript 绝不会根据它推断出的类型来改变程序的*行为*。
归根结底，虽然你在编译时可能会看到类型错误，但类型系统本身对程序运行时的工作方式没有任何影响。

最后，TypeScript 不提供任何额外的运行时库。
你的程序将使用与 JavaScript 程序相同的标准库（或外部库），因此没有额外的 TypeScript 专属框架需要学习。

## 学习 JavaScript 和 TypeScript

我们经常看到这样的问题：「我应该学 JavaScript 还是 TypeScript？」

答案是：不学 JavaScript 就学不了 TypeScript！
TypeScript 与 JavaScript 共享语法和运行时行为，因此你学到的任何 JavaScript 知识，同时也都在帮助你学习 TypeScript。

程序员可以学到的 JavaScript 资源非常多；如果你在编写 TypeScript，就*不*应忽视这些资源。
例如，StackOverflow 上标记 `javascript` 的问题数量大约是 `typescript` 的 20 倍，但*所有* `javascript` 问题也同样适用于 TypeScript。

如果你发现自己在搜索类似「如何在 TypeScript 中对列表排序」的问题，请记住：**TypeScript 就是 JavaScript 的运行时加上一个编译时类型检查器**。
在 TypeScript 中对列表排序的方式与在 JavaScript 中完全相同。
如果你找到直接使用 TypeScript 的资源，那当然很好，但不要把自己局限起来，以为日常关于如何完成运行时任务的问题都需要 TypeScript 专属的答案。

## 后续步骤

以上就是对日常 TypeScript 所用语法和工具的简要概述。接下来，你可以：

* 学习一些 JavaScript 基础知识，我们推荐以下任一资源：

  + [Microsoft 的 JavaScript 资源](https://developer.microsoft.com/javascript/) 或
  + [Mozilla Web Docs 上的 JavaScript 指南](https://developer.mozilla.org/docs/Web/JavaScript/Guide)
* 继续阅读[面向 JavaScript 程序员的 TypeScript](typescript-in-5-minutes.md)
* [从头到尾](intro.md)阅读完整手册
* 浏览 [Playground 示例](https://www.typescriptlang.org/play#show-examples)

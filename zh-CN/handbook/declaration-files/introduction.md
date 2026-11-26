---
title: "简介"
source: https://www.typescriptlang.org/docs/handbook/declaration-files/introduction.html
translated: true
---

声明文件这一部分旨在教你如何编写高质量的 TypeScript 声明文件。要开始学习，我们需要假设你对 TypeScript 语言有基本的熟悉程度。

如果你还没有读过，你应该阅读 [TypeScript 手册](../2/basic-types.md))，
以熟悉基本概念，尤其是类型和模块。

学习 .d.ts 文件如何工作的最常见情形是，你正在为一个没有类型的 npm 包编写类型。
在这种情况下，你可以直接跳到[模块 .d.ts](templates/module-d-ts.md)。

声明文件这一部分分为以下几节。

## [声明参考](by-example.md)

我们经常面临这样的情形：只有底层库的示例作为指引，却要编写一个声明文件。
[声明参考](by-example.md)一节展示了很多常见的 API 模式，以及如何为每一种模式编写声明。
本指南面向可能还不熟悉 TypeScript 中每一种语言构造的 TypeScript 新手。

## [库的结构](library-structures.md)

[库的结构](library-structures.md)指南帮助你理解常见的库格式，以及如何为每种格式编写合适的声明文件。
如果你正在编辑一个已有的文件，你可能不需要阅读这一节。
强烈建议新声明文件的作者阅读这一节，以正确理解库的格式如何影响声明文件的编写。

在模板一节中，你会找到一些声明文件，它们可以作为编写新文件时有用的起点。
如果你已经知道自己的结构是什么，请参阅侧边栏中的 d.ts 模板一节。

## [该做与不该做](do-s-and-don-ts.md)

声明文件中的许多常见错误都可以轻松避免。
[该做与不该做](do-s-and-don-ts.md)一节指出了常见错误，
描述了如何检测它们，
以及如何修复它们。
每个人都应该阅读这一节，以帮助自己避免常见错误。

## [深入解析](deep-dive.md)

对于有兴趣了解声明文件工作底层机制的经验丰富的作者，
[深入解析](deep-dive.md)一节解释了许多声明编写中的高级概念，
并展示了如何利用这些概念来创建更清晰、更直观的声明文件。

## [发布到 npm](publishing.md)

[发布](publishing.md)一节解释了如何把你的声明文件发布到一个 npm 包中，并展示了如何管理你的依赖包。

## [查找并安装声明文件](consumption.md)

对于 JavaScript 库的使用者，[消费](consumption.md)一节提供了几个简单的步骤来定位并安装相应的声明文件。

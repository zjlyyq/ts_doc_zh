---
title: "TypeScript 手册"
source: https://www.typescriptlang.org/docs/handbook/intro.html
translated: true
---

## 关于本手册

JavaScript 自被引入编程社区已有 20 多年，如今它已经成为有史以来传播最广的跨平台语言之一。JavaScript 最初只是一种用于为网页添加简单交互的小脚本语言，如今已发展为前端和后端各种规模应用程序的首选语言。虽然用 JavaScript 编写的程序在规模、范围和复杂性上呈指数级增长，但 JavaScript 语言本身表达不同代码单元之间关系的能力却并未随之提升。再加上 JavaScript 相当特殊的运行时语义，语言与程序复杂性之间的这种不匹配，使得 JavaScript 开发在大规模场景中成为一项难以管理的任务。

程序员最常犯的错误可以描述为类型错误：在需要某种类型的值的地方使用了另一种类型的值。这可能是由于简单的拼写错误、未能理解某个库的 API 接口、对运行时行为做出了错误的假设，或其他错误。TypeScript 的目标是成为 JavaScript 程序的静态类型检查器——换句话说，它是一个在你的代码运行之前（静态）运行、并确保程序类型正确（经过类型检查）的工具。

如果你没有 JavaScript 背景就想学习 TypeScript，并打算把 TypeScript 作为你的第一门语言，我们建议你先阅读 [Microsoft Learn JavaScript 教程](https://developer.microsoft.com/javascript/)或[Mozilla Web Docs 上的 JavaScript](https://developer.mozilla.org/docs/Web/JavaScript/Guide)文档。
如果你有其他语言的经验，那么通过阅读本手册，你应该能相当快地掌握 JavaScript 语法。

## 本手册的结构

本手册分为两个部分：

* **手册**

  TypeScript 手册旨在成为一份全面的文档，向日常程序员讲解 TypeScript。你可以按照左侧导航从上到下阅读本手册。

  你应该期望每一章或每一页都能让你对相关概念有扎实的理解。TypeScript 手册并不是一份完整的语言规范，但它旨在成为涵盖该语言所有特性与行为的综合指南。

  完成本教程的读者应该能够：

  + 阅读并理解常用的 TypeScript 语法和模式
  + 解释重要编译器选项的作用
  + 在大多数情况下正确预测类型系统的行为

  为了清晰和简洁，手册的主要内容不会探讨所涵盖特性的每一个边缘细节或细枝末节。你可以在参考文章中找到关于特定概念的更多细节。
* **参考文件**

  导航中位于手册下方的参考部分，旨在让你更深入地理解 TypeScript 的某个特定部分是如何工作的。你可以从上到下阅读它，但每一节都力求对单一概念给出更深入的解释——这意味着它并不追求内容上的连续性。

### 非目标

本手册还力求成为一份简洁的文档，让你可以在几个小时内舒适地读完。为了保持篇幅简短，某些主题将不予涵盖。

具体而言，本手册不会完整介绍 JavaScript 的核心基础知识，如函数、类和闭包。在适当的地方，我们会提供背景阅读的链接，供你了解这些概念。

本手册也不打算取代语言规范。在某些情况下，我们会跳过边缘案例或行为的正式描述，转而采用更高层次、更易于理解的解释。取而代之的是，有一些独立的参考页面更精确、更正式地描述了 TypeScript 行为的许多方面。这些参考页面并不面向不熟悉 TypeScript 的读者，因此它们可能会使用高级术语，或引用你尚未阅读过的主题。

最后，除非必要，本手册不会涵盖 TypeScript 与其他工具的交互。诸如如何配置 TypeScript 与 webpack、rollup、parcel、react、babel、closure、lerna、rush、bazel、preact、vue、angular、svelte、jquery、yarn 或 npm 配合使用等主题均不在讨论范围内——你可以在网络上的其他地方找到这些资源。

## 开始使用

在开始学习[基础知识](2/basic-types.md)之前，我们建议你先阅读以下某个入门页面。这些介绍旨在突出 TypeScript 与你偏爱的编程语言之间的关键异同，并澄清特定于这些语言的常见误解。

* [面向新手程序员的 TypeScript](typescript-from-scratch.md)
* [面向 JavaScript 程序员的 TypeScript](typescript-in-5-minutes.md)
* [面向 Java/C# 程序员的 TypeScript](typescript-in-5-minutes-oop.md)
* [面向函数式程序员的 TypeScript](typescript-in-5-minutes-func.md)

否则，请直接跳转到[基础知识](2/basic-types.md)。

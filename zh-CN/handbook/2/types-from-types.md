---
title: "从类型创建类型"
source: https://www.typescriptlang.org/docs/handbook/2/types-from-types.html
translated: true
---

TypeScript 的类型系统非常强大，因为它允许*根据其他类型来表达类型*。

这种想法最简单的形式就是泛型。此外，我们还有各种各样的*类型运算符*可供使用。
也可以用我们已有的*值*来表达类型。

通过组合各种类型运算符，我们可以用简洁、易于维护的方式表达复杂的操作和值。
在本节中，我们将介绍如何根据已有类型或值来表达新类型。

* [泛型](generics.md)) —— 接受参数的类型
* [keyof 类型运算符](keyof-types.md) —— 使用 `keyof` 运算符创建新类型
* [typeof 类型运算符](typeof-types.md) —— 使用 `typeof` 运算符创建新类型
* [索引访问类型](indexed-access-types.md) —— 使用 `Type['a']` 语法访问类型的一部分
* [条件类型](conditional-types.md) —— 在类型系统中像 if 语句一样工作的类型
* [映射类型](mapped-types.md) —— 通过映射已有类型中的每个属性来创建类型
* [模板字面量类型](template-literal-types.md) —— 通过模板字面量字符串改变属性的映射类型

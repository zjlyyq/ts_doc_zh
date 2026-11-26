---
title: "5 分钟上手 TypeScript 工具"
source: https://www.typescriptlang.org/docs/handbook/typescript-tooling-in-5-minutes.html
translated: true
---

让我们通过用 TypeScript 构建一个简单的 Web 应用程序来开始吧。

## 安装 TypeScript

将 TypeScript 添加到项目中有两种主要方式：

* 通过 npm（Node.js 包管理器）
* 通过安装 TypeScript 的 Visual Studio 插件

Visual Studio 2017 和 Visual Studio 2015 Update 3 默认包含 TypeScript 语言支持，但不包含 TypeScript 编译器 `tsc`。
如果你没有随 Visual Studio 安装 TypeScript，仍然可以[下载它](https://www.typescriptlang.org/download)。

对于 npm 用户：

```
> npm install -g typescript
```

## 构建你的第一个 TypeScript 文件

在你的编辑器中，在 `greeter.ts` 里输入以下 JavaScript 代码：

```
function greeter(person) {
  return "Hello, " + person;
}
 
let user = "Jane User";
 
document.body.textContent = greeter(user);
```

## 编译你的代码

我们使用了 `.ts` 扩展名，但这段代码只是 JavaScript。
你完全可以直接从一个现有的 JavaScript 应用中复制粘贴过来。

在命令行中运行 TypeScript 编译器：

```
tsc greeter.ts
```

结果会生成一个 `greeter.js` 文件，其中包含与你输入的完全相同的 JavaScript。
我们已经启动并运行，在 JavaScript 应用中使用 TypeScript 了！

现在我们可以开始利用 TypeScript 提供的一些新工具了。
按照下面所示，为 person 函数参数添加 `: string` 类型注解：

```
function greeter(person: string) {
  return "Hello, " + person;
}
 
let user = "Jane User";
 
document.body.textContent = greeter(user);
```

## 类型注解

TypeScript 中的类型注解是一种轻量级的方式，用于记录函数或变量所预期的契约。
在本例中，我们希望 greeter 函数接受一个字符串参数来调用。
我们可以尝试改变 greeter 的调用，改为传入一个数组：

```
function greeter(person: string) {
  return "Hello, " + person;
}
 
let user = [0, 1, 2];
 
document.body.textContent = greeter(user);
```

重新编译，你现在会看到一个错误：

```
error TS2345: Argument of type 'number[]' is not assignable to parameter of type 'string'.
```

类似地，试着移除 greeter 调用中的所有参数。
TypeScript 会告诉你，你用不符合预期的参数个数调用了这个函数。
在这两种情况下，TypeScript 都能基于你的代码结构和你提供的类型注解提供静态分析。

注意，尽管出现了错误，`greeter.js` 文件仍然被创建了。
即使代码中有错误，你也可以使用 TypeScript。但在这种情况下，TypeScript 是在警告你，你的代码很可能无法按预期运行。

## 接口

让我们进一步开发示例。这里我们使用一个接口来描述具有 firstName 和 lastName 字段的对象。
在 TypeScript 中，如果两个类型的内部结构兼容，它们就是兼容的。
这使我们只需具备接口所要求的形状即可实现该接口，而无需显式的 `implements` 子句。

```
interface Person {
  firstName: string;
  lastName: string;
}
 
function greeter(person: Person) {
  return "Hello, " + person.firstName + " " + person.lastName;
}
 
let user = { firstName: "Jane", lastName: "User" };
 
document.body.textContent = greeter(user);
```

## 类

最后，让我们用类对这个示例做最后一次扩展。
TypeScript 支持 JavaScript 中的新特性，例如对基于类的面向对象编程的支持。

这里我们将创建一个带有构造函数和几个公共字段的 `Student` 类。
注意，类和接口配合得很好，让程序员可以决定合适的抽象层次。

另外值得注意的是，在构造函数参数上使用 `public` 是一种简写，它使我们能够自动创建具有该名称的属性。

```
class Student {
  fullName: string;
  constructor(
    public firstName: string,
    public middleInitial: string,
    public lastName: string
  ) {
    this.fullName = firstName + " " + middleInitial + " " + lastName;
  }
}
 
interface Person {
  firstName: string;
  lastName: string;
}
 
function greeter(person: Person) {
  return "Hello, " + person.firstName + " " + person.lastName;
}
 
let user = new Student("Jane", "M.", "User");
 
document.body.textContent = greeter(user);
```

重新运行 `tsc greeter.ts`，你会看到生成的 JavaScript 与之前的代码相同。
TypeScript 中的类只是 JavaScript 中常用的基于原型的面向对象写法的简写。

## 运行你的 TypeScript Web 应用

现在在 `greeter.html` 中输入以下内容：

```
<!DOCTYPE html>
<html>
  <head>
    <title>TypeScript Greeter</title>
  </head>
  <body>
    <script src="greeter.js"></script>
  </body>
</html>
```

在浏览器中打开 `greeter.html`，运行你的第一个简单的 TypeScript Web 应用！

可选操作：在 Visual Studio 中打开 `greeter.ts`，或将代码复制到 TypeScript Playground 中。
你可以将鼠标悬停在标识符上查看它们的类型。
注意，在某些情况下，这些类型会自动为你推断出来。
重新输入最后一行，查看基于 DOM 元素类型的补全列表和参数帮助。
将光标放在对 greeter 函数的引用上，按 F12 跳转到它的定义。
还要注意，你可以右键单击某个符号，使用重构功能来重命名它。

所提供的类型信息与这些工具协同工作，使你可以在应用规模上处理 JavaScript。
有关 TypeScript 所能实现的更多示例，请参阅网站上的 Samples（示例）部分。

![Visual Studio 截图](../../images/greet_person.png)

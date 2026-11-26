---
title: "基础"
source: https://www.typescriptlang.org/docs/handbook/2/basic-types.html
translated: true
---

JavaScript 中的每个值都有一组行为，你可以通过运行不同的操作来观察这些行为。
这听起来很抽象，但作为一个简单的例子，考虑一些我们可能对一个名为 `message` 的变量执行的操作。

```
// Accessing the property 'toLowerCase'
// on 'message' and then calling it
message.toLowerCase();

// Calling 'message'
message();
```

如果我们把它拆解开来看，第一行可执行的代码访问了一个名为 `toLowerCase` 的属性，然后调用它。
第二行则试图直接调用 `message`。

但是，假设我们不知道 `message` 的值——这很常见——我们就无法可靠地说出运行这些代码会得到什么结果。
每个操作的行为完全取决于我们最初拥有的是什么值。

* `message` 是可调用的吗？
* 它上面有一个叫 `toLowerCase` 的属性吗？
* 如果有，`toLowerCase` 本身是可调用的吗？
* 如果这两个值都是可调用的，它们会返回什么？

这些问题的答案通常是我们编写 JavaScript 时记在脑子里的东西，而且我们必须希望自己把所有细节都弄对了。

假设 `message` 是按下面的方式定义的。

```
const message = "Hello World!";
```

你大概能猜到，如果我们尝试运行 `message.toLowerCase()`，会得到同样的字符串，只不过是小写的。

那第二行代码呢？
如果你熟悉 JavaScript，就会知道它会抛出一个异常而失败：

```
TypeError: message is not a function
```

如果我们能避免这样的错误，那就太好了。

当我们运行代码时，JavaScript 运行时选择要做什么的方式，是弄清楚值的*类型*——也就是它拥有哪些行为和功能。
这就是那个 `TypeError` 所暗示的一部分——它是在说字符串 `"Hello World!"` 不能作为函数调用。

对于某些值，比如原始类型 `string` 和 `number`，我们可以在运行时用 `typeof` 运算符识别它们的类型。
但对于其他东西，比如函数，并没有相应的运行时机制来识别它们的类型。
例如，考虑这个函数：

```
function fn(x) {
  return x.flip();
}
```

我们可以通过阅读代码*观察*到，这个函数只有在给定一个带有可调用的 `flip` 属性的对象时才会工作，但 JavaScript 并没有以一种我们可以在代码运行时检查的方式把这些信息披露出来。
在纯 JavaScript 中，要知道 `fn` 对某个特定值会做什么，唯一的办法就是调用它，然后看看会发生什么。
这种行为使得我们很难在代码运行之前预测它会做什么，也就意味着在编写代码时更难知道你的代码将要做什么。

从这个角度看，*类型*就是这样一个概念：描述哪些值可以传给 `fn`，哪些会导致崩溃。
JavaScript 只真正提供*动态*类型——通过运行代码来看看会发生什么。

另一种方式是使用*静态*类型系统，在代码运行*之前*就对代码预期的行为做出预测。

## 静态类型检查

回想一下我们之前因为试图把 `string` 当函数调用而得到的那个 `TypeError`。
*大多数人*都不喜欢在运行代码时出现任何错误——那些都被认为是 bug！
而当我们编写新代码时，我们会尽力避免引入新的 bug。

如果我们只加一点点代码，保存文件，重新运行代码，然后立即看到错误，我们也许能快速隔离问题；但情况并非总是如此。
我们可能没有足够彻底地测试这个功能，因此我们可能永远不会真正遇到那个本会抛出的潜在错误！
或者，如果我们足够幸运亲眼看到了错误，我们可能已经做了大规模的重构，添加了大量不同的代码，然后被迫在其中翻找。

理想情况下，我们可以拥有一个工具，在我们的代码运行*之前*就帮助我们发现这些 bug。
这正是像 TypeScript 这样的静态类型检查器所做的。
*静态类型系统*描述的是当我们运行程序时，我们的值将会具有的形状和行为。
像 TypeScript 这样的类型检查器利用这些信息，在事情可能出错时告诉我们。

```
const message = "hello!";
 
message();
```

用 TypeScript 运行上面最后一个示例，会在我们运行代码之前就给出一条错误消息。

## 非异常失败

到目前为止，我们讨论的都是某些类似运行时错误的东西——也就是 JavaScript 运行时告诉我们它认为某件事毫无意义的那些情况。
这些情况之所以出现，是因为 [ECMAScript 规范](https://tc39.github.io/ecma262/)对语言在遇到意外情况时应如何表现有明确的指示。

例如，规范说试图调用不可调用的东西应该抛出错误。
也许这听起来像是「显而易见的行为」，但你可以想象，访问一个对象上不存在的属性也应该抛出错误。
然而，JavaScript 给了我们不同的行为，它返回值 `undefined`：

```
const user = {
  name: "Daniel",
  age: 26,
};

user.location; // returns undefined
```

最终，静态类型系统必须决定哪些代码应该在它的系统中被标记为错误，即使那是「有效的」JavaScript 且不会立即抛出错误。
在 TypeScript 中，下面的代码会产生一个关于 `location` 未定义的错误：

```
const user = {
  name: "Daniel",
  age: 26,
};
 
user.location;
```

虽然有时这意味着你在可表达的内容上需要有所取舍，但其目的是捕捉我们程序中真正的 bug。
而 TypeScript 能捕捉*很多*真正的 bug。

例如：拼写错误，

```
const announcement = "Hello World!";
 
// How quickly can you spot the typos?
announcement.toLocaleLowercase();
announcement.toLocalLowerCase();
 
// We probably meant to write this...
announcement.toLocaleLowerCase();
```

未调用的函数，

```
function flipCoin() {
  // Meant to be Math.random()
  return Math.random < 0.5;
}
```

或者基本的逻辑错误。

```
const value = Math.random() < 0.5 ? "a" : "b";
if (value !== "a") {
  // ...
} else if (value === "b") {
  // Oops, unreachable
}
```

## 用于工具的类型

当我们在代码中犯错时，TypeScript 可以捕捉 bug。
这很棒，但 TypeScript *还*能在一开始就阻止我们犯下这些错误。

类型检查器掌握着相关信息，可以检查诸如我们是否访问了变量上正确的属性之类的事情。
一旦掌握了这些信息，它还能开始*建议*你可能想要使用的属性。

这意味着 TypeScript 也可以被用于编辑代码，核心类型检查器能在编辑器中随着你的输入提供错误消息和代码补全。
这就是人们谈论 TypeScript 中的工具时通常所指的一部分内容。

```
import express from "express";
const app = express();
 
app.get("/", function (req, res) {
  res.sen
});
 
app.listen(3000);
```

TypeScript 对工具非常重视，这不仅仅体现在输入时的补全和错误提示上。
一个支持 TypeScript 的编辑器可以提供「快速修复」来自动修正错误，提供重构功能来轻松重新组织代码，以及有用的导航功能来跳转到变量的定义，或查找对某个给定变量的所有引用。
所有这些都建立在类型检查器之上，并且完全跨平台，因此很可能[你最喜欢的编辑器已经提供了 TypeScript 支持](https://github.com/Microsoft/TypeScript/wiki/TypeScript-Editor-Support)。

## `tsc`，TypeScript 编译器

我们一直在讨论类型检查，但还没有使用我们的类型*检查器*。
让我们来认识一下我们的新朋友 `tsc`，也就是 TypeScript 编译器。
首先我们需要通过 npm 获取它。

```
npm install -g typescript
```

> 这会全局安装 TypeScript 编译器 `tsc`。
> 如果你更希望从本地的 `node_modules` 包中运行 `tsc`，可以使用 `npx` 或类似的工具。

现在让我们移动到一个空文件夹，尝试编写我们的第一个 TypeScript 程序：`hello.ts`：

```
// Greets the world.
console.log("Hello world!");
```

注意这里没有任何多余的东西；这个「hello world」程序看起来和你在 JavaScript 中写的「hello world」程序完全一样。
现在让我们通过运行 `typescript` 包为我们安装的 `tsc` 命令来对它进行类型检查。

```
tsc hello.ts
```

瞧！

等等，究竟「瞧」个什么？
我们运行了 `tsc`，什么也没发生！
嗯，因为没有类型错误，所以我们的控制台没有任何输出，因为没有什么可报告的。

但再检查一下——我们得到了一些*文件*输出。
如果查看当前目录，我们会看到 `hello.ts` 旁边有一个 `hello.js` 文件。
那是在 `tsc` 将 `hello.ts` *编译*或*转换*成普通 JavaScript 文件之后得到的输出。
如果我们检查其内容，就会看到 TypeScript 处理 `.ts` 文件后输出的东西：

```
// Greets the world.
console.log("Hello world!");
```

在这种情况下，TypeScript 几乎没有什么需要转换的，所以它看起来和我们写的一模一样。
编译器会尝试生成干净、可读的代码，看起来像是人会写出来的东西。
虽然这并不总是那么容易，但 TypeScript 会保持一致的缩进，注意代码跨行的情况，并尽量保留注释。

如果我们*确实*引入了一个类型检查错误呢？
让我们重写 `hello.ts`：

```
// This is an industrial-grade general-purpose greeter function:
function greet(person, date) {
  console.log(`Hello ${person}, today is ${date}!`);
}
 
greet("Brendan");
```

如果我们再次运行 `tsc hello.ts`，注意命令行上会报错！

```
Expected 2 arguments, but got 1.
```

TypeScript 告诉我们忘记给 `greet` 函数传一个参数了，它说得没错。
到目前为止，我们只写了标准的 JavaScript，然而类型检查仍然能够发现我们代码中的问题。
谢谢 TypeScript！

## 带错误生成输出

你可能在最后一个示例中没注意到一件事：我们的 `hello.js` 文件又变了。
如果我们打开那个文件，就会看到其内容仍然基本上和输入文件一样。
考虑到 `tsc` 报告了关于我们代码的错误，这可能有点令人惊讶，但这是基于 TypeScript 的核心价值观之一：很多时候，*你*比 TypeScript 更清楚该怎么做。

再重申一下前面说过的，对代码进行类型检查会限制你能运行的程序种类，因此类型检查器认为可接受的东西是有所取舍的。
大多数时候这没问题，但也有一些场景下这些检查会碍事。
例如，想象你正在把 JavaScript 代码迁移到 TypeScript，并引入了类型检查错误。
最终你会腾出手来为类型检查器把事情清理干净，但那些原始的 JavaScript 代码本来就已经能工作了！
为什么把它转成 TypeScript 就要阻止你运行它呢？

所以 TypeScript 不会挡你的路。
当然，随着时间的推移，你可能会希望对错误采取更严格的防范措施，让 TypeScript 的行为更严格一些。
那样的话，你可以使用 [`noEmitOnError`](https://www.typescriptlang.org/tsconfig#noEmitOnError) 编译器选项。
试着修改你的 `hello.ts` 文件，并用那个标志运行 `tsc`：

```
tsc --noEmitOnError hello.ts
```

你会注意到 `hello.js` 再也不会更新了。

## 显式类型

到目前为止，我们还没有告诉 TypeScript `person` 或 `date` 是什么。
让我们编辑代码，告诉 TypeScript `person` 是 `string`，而 `date` 应该是一个 `Date` 对象。
我们还会在 `date` 上使用 `toDateString()` 方法。

```
function greet(person: string, date: Date) {
  console.log(`Hello ${person}, today is ${date.toDateString()}!`);
}
```

我们所做的是在 `person` 和 `date` 上添加*类型注解*，用来描述 `greet` 可以用什么类型的值来调用。
你可以把这个签名读作：「`greet` 接受一个类型为 `string` 的 `person`，以及一个类型为 `Date` 的 `date`」。

有了这些，TypeScript 就能告诉我们 `greet` 可能被错误调用的其他情况。
例如……

```
function greet(person: string, date: Date) {
  console.log(`Hello ${person}, today is ${date.toDateString()}!`);
}
 
greet("Maddison", Date());
```

嗯？
TypeScript 在我们的第二个参数上报告了一个错误，但为什么呢？

也许令人惊讶的是，在 JavaScript 中调用 `Date()` 返回的是一个 `string`。
另一方面，用 `new Date()` 构造一个 `Date` 才会真正得到我们期望的东西。

不管怎样，我们可以快速修正这个错误：

```
function greet(person: string, date: Date) {
  console.log(`Hello ${person}, today is ${date.toDateString()}!`);
}
 
greet("Maddison", new Date());
```

请记住，我们并不总是必须编写显式类型注解。
在很多情况下，即使我们省略了类型，TypeScript 也能为我们*推断*（或者说「弄明白」）出类型。

```
let msg = "hello there!";
```

即使我们没有告诉 TypeScript `msg` 的类型是 `string`，它也能自己弄清楚。
这是一项特性，当类型系统最终会推断出同样的类型时，最好就不要添加注解。

> 注意：前面代码示例中的消息气泡，就是当你在编辑器中把鼠标悬停在那个词上时编辑器会显示的内容。

## 被擦除的类型

让我们看看用 `tsc` 编译上面的 `greet` 函数并输出 JavaScript 时会发生什么：

```
"use strict";
function greet(person, date) {
    console.log("Hello ".concat(person, ", today is ").concat(date.toDateString(), "!"));
}
greet("Maddison", new Date());
 
```

注意这里的两点：

1. 我们的 `person` 和 `date` 参数不再带有类型注解。
2. 我们的「模板字符串」——那个使用反引号（`` ` `` 字符）的字符串——被转换成了带拼接的普通字符串。

关于第二点稍后会详细说明，但现在我们先把注意力放在第一点上。
类型注解不属于 JavaScript（严格说也不属于 ECMAScript），所以实际上没有任何浏览器或其他运行时能够直接运行未经修改的 TypeScript。
这正是 TypeScript 首先需要一个编译器的原因——它需要某种方式来剥离或转换所有 TypeScript 特有的代码，以便你能运行它。
大多数 TypeScript 特有的代码都会被擦除掉，同样地，这里的类型注解也被完全擦除了。

> **请记住**：类型注解永远不会改变程序的运行时行为。

## 降级

上面输出中的另一个不同之处是，我们的模板字符串被从

```
`Hello ${person}, today is ${date.toDateString()}!`;
```

改写成了

```
"Hello ".concat(person, ", today is ").concat(date.toDateString(), "!");
```

为什么会这样呢？

模板字符串是 ECMAScript 一个叫做 ECMAScript 2015 的版本中的特性（也就是 ECMAScript 6、ES2015、ES6 等——*别问*）。
TypeScript 有能力把代码从较新版本的 ECMAScript 重写到较旧的版本，比如 ECMAScript 3 或 ECMAScript 5（也就是 ES5）。
这种从较新或较「高」版本的 ECMAScript 降到较旧或较「低」版本的过程，有时被称为*降级*（downleveling）。

TypeScript 默认以 ES5 为目标，这是一个非常古老的 ECMAScript 版本。
我们本可以通过使用 [`target`](https://www.typescriptlang.org/tsconfig#target) 选项选择一个稍新一点的目标。
用 `--target es2015` 运行会把 TypeScript 的目标改为 ECMAScript 2015，这意味着代码应该能在任何支持 ECMAScript 2015 的地方运行。
所以运行 `tsc --target es2015 hello.ts` 会得到如下输出：

```
function greet(person, date) {
  console.log(`Hello ${person}, today is ${date.toDateString()}!`);
}
greet("Maddison", new Date());
```

> 虽然默认目标是 ES5，但当前绝大多数浏览器都支持 ES2015。
> 因此，除非与某些古老浏览器的兼容性很重要，否则大多数开发者都可以放心地指定 ES2015 或更高版本作为目标。

## 严格性

不同的用户带着不同的需求来到 TypeScript，希望在类型检查器中得到不同的东西。
有些人想要一种更宽松的可选体验，只帮助验证程序的某些部分，同时仍然拥有不错的工具。
这是 TypeScript 的默认体验：类型是可选的，推断采用最宽松的类型，并且不检查潜在的 `null`/`undefined` 值。
就像 `tsc` 面对错误仍会生成输出一样，这些默认设置也是为了不碍你的事。
如果你正在迁移现有的 JavaScript，这可能是一个理想的第一步。

相比之下，很多用户希望 TypeScript 从一开始就尽可能多地进行验证，这也是为什么这门语言还提供了严格性设置。
这些严格性设置把静态类型检查从一个开关（要么检查你的代码，要么不检查）变成了更接近旋钮的东西。
你把这个旋钮拧得越高，TypeScript 就会为你检查得越多。
这可能需要一点额外的工作，但一般来说，从长远来看是值得的，并且能带来更彻底的检查以及更精准的工具。
只要有可能，新的代码库都应该开启这些严格性检查。

TypeScript 有几个可以开启或关闭的类型检查严格性标志，除非另有说明，我们所有的示例都是在全部开启的情况下编写的。
CLI 中的 [`strict`](https://www.typescriptlang.org/tsconfig#strict) 标志，或 [`tsconfig.json`](../tsconfig-json.md) 中的 `"strict": true`，会同时把它们全部打开，但我们也可以单独选择退出其中某些。
你应该了解的两个最重要的标志是 [`noImplicitAny`](https://www.typescriptlang.org/tsconfig#noImplicitAny) 和 [`strictNullChecks`](https://www.typescriptlang.org/tsconfig#strictNullChecks)。

## `noImplicitAny`

回想一下，在某些地方，TypeScript 不会尝试为我们推断类型，而是退回到最宽松的类型：`any`。
这并不是最糟糕的事情——毕竟，退回到 `any` 本来就是纯粹的 JavaScript 体验。

然而，使用 `any` 往往会违背使用 TypeScript 的初衷。
你的程序类型化程度越高，你得到的验证和工具就越多，这意味着你在编码时会遇到更少的 bug。
开启 [`noImplicitAny`](https://www.typescriptlang.org/tsconfig#noImplicitAny) 标志后，任何类型被隐式推断为 `any` 的变量都会引发错误。

## `strictNullChecks`

默认情况下，像 `null` 和 `undefined` 这样的值可以赋值给任何其他类型。
这能让某些代码的编写更容易，但忘记处理 `null` 和 `undefined` 是世界上无数 bug 的根源——有些人认为这是一个[十亿美元的错误](https://www.youtube.com/watch?v=ybrQvs4x0Ps)！
[`strictNullChecks`](https://www.typescriptlang.org/tsconfig#strictNullChecks) 标志让处理 `null` 和 `undefined` 变得更加明确，并*免去*我们担心自己是否*忘记*处理 `null` 和 `undefined`。

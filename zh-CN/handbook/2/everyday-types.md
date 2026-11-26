---
title: "日常类型"
source: https://www.typescriptlang.org/docs/handbook/2/everyday-types.html
translated: true
---

在本章中，我们将介绍你在 JavaScript 代码中最常遇到的一些值的类型，并说明在 TypeScript 中描述这些类型的相应方式。
这并非一份详尽的列表，后续章节会介绍更多命名和使用其他类型的方式。

类型可以出现的*位置*远不止类型注解。
在了解类型本身的同时，我们也会学习可以在哪些地方引用这些类型来构成新的结构。

我们先来回顾一下编写 JavaScript 或 TypeScript 代码时可能遇到的最基本、最常见的类型。
这些类型稍后将构成更复杂类型的核心基石。

## 原始类型：`string`、`number` 和 `boolean`

JavaScript 有三种非常常用的[原始类型](https://developer.mozilla.org/en-US/docs/Glossary/Primitive)：`string`、`number` 和 `boolean`。
每一种在 TypeScript 中都有对应的类型。
正如你所预料的，如果你对这些类型的值使用 JavaScript 的 `typeof` 运算符，得到的名字与这些类型名相同：

* `string` 表示字符串值，例如 `"Hello, world"`
* `number` 用于表示像 `42` 这样的数字。JavaScript 没有专门表示整数的运行时值，因此没有与 `int` 或 `float` 等价的类型——所有数字都只是 `number`
* `boolean` 用于表示 `true` 和 `false` 这两个值

> 类型名 `String`、`Number` 和 `Boolean`（首字母大写）是合法的，但它们指向一些特殊的内置类型，在你的代码中几乎不会出现。类型*始终*应使用 `string`、`number` 或 `boolean`。

## 数组

要指定一个数组（如 `[1, 2, 3]`）的类型，可以使用语法 `number[]`；这种语法适用于任何类型（例如 `string[]` 是字符串数组，以此类推）。
你可能还会看到写成 `Array<number>` 的形式，含义相同。
等我们讲到*泛型*时，会进一步学习 `T<U>` 这种语法。

> 请注意，`[number]` 是另一回事；请参阅[元组](objects.md#tuple-types)一节。

## `any`

TypeScript 还有一个特殊类型 `any`，当你不希望某个特定值引发类型检查错误时，可以使用它。

当一个值的类型为 `any` 时，你可以访问它的任意属性（这些属性本身也会是 `any` 类型）、像调用函数一样调用它、把它赋值给任意类型的值（或从任意类型的值赋值给它），或者做几乎任何在语法上合法的事情：

```
let obj: any = { x: 0 };
// None of the following lines of code will throw compiler errors.
// Using `any` disables all further type checking, and it is assumed
// you know the environment better than TypeScript.
obj.foo();
obj();
obj.bar = 100;
obj = "hello";
const n: number = obj;
```

当你不想为了让 TypeScript 认可某一行代码而写出一长串类型时，`any` 类型就很有用。

### `noImplicitAny`

当你没有指定类型，且 TypeScript 无法从上下文中推断出类型时，编译器通常会默认将其设为 `any`。

不过你通常希望避免这种情况，因为 `any` 不会进行类型检查。
使用编译器选项 [`noImplicitAny`](https://www.typescriptlang.org/tsconfig#noImplicitAny)，可将任何隐式的 `any` 标记为错误。

## 变量的类型注解

使用 `const`、`var` 或 `let` 声明变量时，你可以选择添加类型注解，以显式指定变量的类型：

```
let myName: string = "Alice";
```

> TypeScript 不使用像 `int x = 0;` 这样「类型在左侧」风格的声明。
> 类型注解总是放在被标注对象的*后面*。

不过在大多数情况下，这并非必需。
只要有可能，TypeScript 都会尝试自动*推断*代码中的类型。
例如，变量的类型会根据其初始化值的类型推断：

```
// No type annotation needed -- 'myName' inferred as type 'string'
let myName = "Alice";
```

在很大程度上，你不需要特意学习推断规则。
如果你是初学者，可以尝试比想象中少用一些类型注解——你可能会惊讶地发现，让 TypeScript 完全理解代码所需的注解竟然如此之少。

## 函数

函数是 JavaScript 中传递数据的主要方式。
TypeScript 允许你指定函数输入值和输出值的类型。

### 参数类型注解

声明函数时，你可以在每个参数后添加类型注解，以声明函数接受哪些类型的参数。
参数类型注解位于参数名之后：

```
// Parameter type annotation
function greet(name: string) {
  console.log("Hello, " + name.toUpperCase() + "!!");
}
```

当某个参数带有类型注解时，调用该函数时传给它的实参将被检查：

```
// Would be a runtime error if executed!
greet(42);
```

> 即使参数上没有类型注解，TypeScript 仍然会检查你传入的实参数量是否正确。

### 返回值类型注解

你还可以添加返回值类型注解。
返回值类型注解出现在参数列表之后：

```
function getFavoriteNumber(): number {
  return 26;
}
```

与变量的类型注解非常相似，你通常不需要返回值类型注解，因为 TypeScript 会根据函数中的 `return` 语句推断其返回类型。
上面示例中的类型注解并没有改变任何东西。
有些代码库会出于文档目的、防止意外改动，或仅仅是个人偏好，显式指定返回类型。

#### 返回 Promise 的函数

如果要为一个返回 Promise 的函数标注返回类型，应使用 `Promise` 类型：

```
async function getFavoriteNumber(): Promise<number> {
  return 26;
}
```

### 匿名函数

匿名函数与函数声明略有不同。
当一个函数出现在 TypeScript 能够确定其调用方式的位置时，该函数的参数会被自动赋予类型。

来看一个例子：

```
const names = ["Alice", "Bob", "Eve"];
 
// Contextual typing for function - parameter s inferred to have type string
names.forEach(function (s) {
  console.log(s.toUpperCase());
});
 
// Contextual typing also applies to arrow functions
names.forEach((s) => {
  console.log(s.toUpperCase());
});
```

尽管参数 `s` 没有类型注解，TypeScript 仍利用 `forEach` 函数的类型以及数组的推断类型，确定了 `s` 应具有的类型。

这个过程称为*上下文类型*，因为函数所处的*上下文*决定了它应具有的类型。

与推断规则类似，你不需要特意学习这是如何发生的，但理解它*确实*会发生，有助于你发现何时不需要类型注解。
后面我们会看到更多示例，说明值所处的上下文如何影响其类型。

## 对象类型

除原始类型之外，你会遇到的最常见的类型就是*对象类型*。
它指任何带有属性的 JavaScript 值——而几乎所有值都带有属性！
要定义一个对象类型，只需列出它的属性及其类型。

例如，下面是一个接受类似点的对象的函数：

```
// The parameter's type annotation is an object type
function printCoord(pt: { x: number; y: number }) {
  console.log("The coordinate's x value is " + pt.x);
  console.log("The coordinate's y value is " + pt.y);
}
printCoord({ x: 3, y: 7 });
```

这里，我们用一个包含两个属性 `x` 和 `y` 的类型为参数做了注解，二者都是 `number` 类型。
你可以使用 `,` 或 `;` 来分隔属性，无论采用哪种，最后一个分隔符都是可选的。

每个属性的类型部分也可以省略。
如果不指定类型，就会被假定为 `any`。

### 可选属性

对象类型还可以指定其部分或全部属性是*可选的*。
为此，在属性名后添加 `?`：

```
function printName(obj: { first: string; last?: string }) {
  // ...
}
// Both OK
printName({ first: "Bob" });
printName({ first: "Alice", last: "Alisson" });
```

在 JavaScript 中，如果访问一个不存在的属性，你会得到 `undefined` 值，而不是运行时错误。
因此，当你*读取*一个可选属性时，必须先检查它是否为 `undefined`，然后才能使用。

```
function printName(obj: { first: string; last?: string }) {
  // Error - might crash if 'obj.last' wasn't provided!
  console.log(obj.last.toUpperCase());
  if (obj.last !== undefined) {
    // OK
    console.log(obj.last.toUpperCase());
  }
 
  // A safe alternative using modern JavaScript syntax:
  console.log(obj.last?.toUpperCase());
}
```

## 联合类型

TypeScript 的类型系统允许你使用大量运算符，在现有类型的基础上构建新类型。
既然我们已经知道如何编写一些类型，是时候开始以有趣的方式*组合*它们了。

### 定义联合类型

你可能见到的第一种类型组合方式是*联合*类型。
联合类型是由两个或更多其他类型构成的类型，表示的值可能是这些类型中的*任意一个*。
我们把其中每个类型称为该联合的*成员*。

我们来写一个可以处理字符串或数字的函数：

```
function printId(id: number | string) {
  console.log("Your ID is: " + id);
}
// OK
printId(101);
// OK
printId("202");
// Error
printId({ myID: 22342 });
```

> 联合成员之间的分隔符允许放在第一个元素之前，因此你也可以这样写：
>
> ```
> function printTextOrNumberOrBool(
>   textOrNumberOrBool:
>     | string
>     | number
>     | boolean
> ) {
>   console.log(textOrNumberOrBool);
> }
> ```

### 使用联合类型

*提供*一个匹配联合类型的值很容易——只要提供一个匹配联合中任一成员的类型即可。
但如果你*拿到*了一个联合类型的值，该如何使用它呢？

只有当某个操作对联合中的*每个*成员都有效时，TypeScript 才会允许它。
例如，如果你有联合类型 `string | number`，就不能使用只在 `string` 上才有的方法：

```
function printId(id: number | string) {
  console.log(id.toUpperCase());
}
```

解决办法是用代码对联合进行*收窄*，就像你在没有类型注解的 JavaScript 中所做的那样。
当 TypeScript 能根据代码结构为某个值推断出更具体的类型时，就发生了*收窄*。

例如，TypeScript 知道只有 `string` 值的 `typeof` 结果才会是 `"string"`：

```
function printId(id: number | string) {
  if (typeof id === "string") {
    // In this branch, id is of type 'string'
    console.log(id.toUpperCase());
  } else {
    // Here, id is of type 'number'
    console.log(id);
  }
}
```

另一个例子是使用像 `Array.isArray` 这样的函数：

```
function welcomePeople(x: string[] | string) {
  if (Array.isArray(x)) {
    // Here: 'x' is 'string[]'
    console.log("Hello, " + x.join(" and "));
  } else {
    // Here: 'x' is 'string'
    console.log("Welcome lone traveler " + x);
  }
}
```

注意，在 `else` 分支中我们无需做任何特殊处理——如果 `x` 不是 `string[]`，那它一定是 `string`。

有时你遇到的联合中，所有成员都有某些共同点。
例如，数组和字符串都有 `slice` 方法。
如果联合中的每个成员都有一个共同的属性，你就可以直接使用该属性而无需收窄：

```
// Return type is inferred as number[] | string
function getFirstThree(x: number[] | string) {
  return x.slice(0, 3);
}
```

> 类型的*联合*似乎具有这些类型属性的*交集*，这可能让人感到困惑。
> 这并非偶然——*联合*这个名称来自类型理论。
> *联合* `number | string` 是通过取每个类型*值的并集*构成的。
> 请注意，给定两个集合以及关于每个集合的相应事实，只有这些事实的*交集*才适用于集合本身的*并集*。
> 例如，假设有一个房间里都是戴着帽子的高个子，另一个房间里都是戴着帽子的西班牙语使用者，把这两个房间的人合并之后，我们对*每个人*唯一能确定的是他们一定戴着帽子。

## 类型别名

我们一直在类型注解中直接书写对象类型和联合类型。
这很方便，但很多时候你会希望多次使用同一个类型，并用一个名字来引用它。

*类型别名*正是如此——为任意*类型*起一个*名字*。
类型别名的语法如下：

```
type Point = {
  x: number;
  y: number;
};
 
// Exactly the same as the earlier example
function printCoord(pt: Point) {
  console.log("The coordinate's x value is " + pt.x);
  console.log("The coordinate's y value is " + pt.y);
}
 
printCoord({ x: 100, y: 100 });
```

实际上，你可以用类型别名给任何类型起名字，而不只是对象类型。
例如，类型别名可以命名一个联合类型：

```
type ID = number | string;
```

请注意，别名*只是*别名——你不能用类型别名创建同一类型的不同「版本」。
使用别名时，其效果与直接写出被别名化的类型完全相同。
换句话说，下面的代码*看起来*可能不合法，但在 TypeScript 中是可以的，因为两个类型都是同一个类型的别名：

```
type UserInputSanitizedString = string;
 
function sanitizeInput(str: string): UserInputSanitizedString {
  return sanitize(str);
}
 
// Create a sanitized input
let userInput = sanitizeInput(getInput());
 
// Can still be re-assigned with a string though
userInput = "new input";
```

## 接口

*接口声明*是命名对象类型的另一种方式：

```
interface Point {
  x: number;
  y: number;
}
 
function printCoord(pt: Point) {
  console.log("The coordinate's x value is " + pt.x);
  console.log("The coordinate's y value is " + pt.y);
}
 
printCoord({ x: 100, y: 100 });
```

就像上面使用类型别名时一样，这个例子的效果与直接使用匿名对象类型相同。
TypeScript 只关心我们传给 `printCoord` 的值的*结构*——它只关心该值是否具有预期的属性。
正因为只关注类型的结构和能力，我们才称 TypeScript 是一个*结构化类型*系统。

### 类型别名与接口的区别

类型别名和接口非常相似，很多情况下你可以在二者之间自由选择。
`interface` 的几乎所有特性在 `type` 中都可用，关键区别在于：类型不能重新打开以添加新属性，而接口始终可以扩展。

| `Interface` | `Type` |
| --- | --- |
| 扩展接口 ```` ```
 interface Animal {
   name: string;
 }
 interface Bear extends Animal {
   honey: boolean;
 }
 const bear = getBear();
 bear.name;
 bear.honey;
 ``` ```` | 通过交叉类型扩展类型 ```` ```
 type Animal = {
   name: string;
 }
 type Bear = Animal & { 
   honey: boolean;
 }
 const bear = getBear();
 bear.name;
 bear.honey;
 ``` ```` |
| 向已有接口添加新字段 ```` ```
 interface Window {
   title: string;
 }
 interface Window {
   ts: TypeScriptAPI;
 }
 const src = 'const a = "Hello World"';
 window.ts.transpileModule(src, {});
 ``` ```` | 类型创建后无法更改 ```` ```
 type Window = {
   title: string;
 }
 type Window = {
   ts: TypeScriptAPI;
 }
  // Error: Duplicate identifier 'Window'.
 ``` ```` |

后面的章节会更深入地讲解这些概念，所以如果你还不能立刻理解全部内容，也不必担心。

* 在 TypeScript 4.2 之前，类型别名名称[*可能*出现在错误消息中](https://www.typescriptlang.org/play?#code/PTAEGEHsFsAcEsA2BTATqNrLusgzngIYDm+oA7koqIYuYQJ56gCueyoAUCKAC4AWHAHaFcoSADMaQ0PCG80EwgGNkALk6c5C1EtWgAsqOi1QAb06groEbjWg8vVHOKcAvpokshy3vEgyyMr8kEbQJogAFND2YREAlOaW1soBeJAoAHSIkMTRmbbI8e6aPMiZxJmgACqCGKhY6ABGyDnkFFQ0dIzMbBwCwqIccabcYLyQoKjIEmh8kwN8DLAc5PzwwbLMyAAeK77IACYaQSEjUWZWhfYAjABMAMwALA+gbsVjoADqgjKESytQPxCHghAByXigYgBfr8LAsYj8aQMUASbDQcRSExCeCwFiIQh+AKfAYyBiQFgOPyIaikSGLQo0Zj-aazaY+dSaXjLDgAGXgAC9CKhDqAALxJaw2Ib2RzOISuDycLw+ImBYKQflCkWRRD2LXCw6JCxS1JCdJZHJ5RAFIbFJU8ADKC3WzEcnVZaGYE1ABpFnFOmsFhsil2uoHuzwArO9SmAAEIsSFrZB-GgAjjA5gtVN8VCEc1o1C4Q4AGlR2AwO1EsBQoAAbvB-gJ4HhPgB5aDwem-Ph1TCV3AEEirTp4ELtRbTPD4vwKjOfAuioSQHuDXBcnmgACC+eCONFEs73YAPGGZVT5cRyyhiHh7AAON7lsG3vBggB8XGV3l8-nVISOgghxoLq9i7io-AHsayRWGaFrlFauq2rg9qaIGQHwCBqChtKdgRo8TxRjeyB3o+7xAA)，有时会替代等价的匿名类型出现（这可能合你心意，也可能不合）。接口的名称则始终会出现在错误消息中。
* 类型别名不能[参与声明合并，但接口可以](https://www.typescriptlang.org/play?#code/PTAEEEDtQS0gXApgJwGYEMDGjSfdAIx2UQFoB7AB0UkQBMAoEUfO0Wgd1ADd0AbAK6IAzizp16ALgYM4SNFhwBZdAFtV-UAG8GoPaADmNAcMmhh8ZHAMMAvjLkoM2UCvWad+0ARL0A-GYWVpA29gyY5JAWLJAwGnxmbvGgALzauvpGkCZmAEQAjABMAMwALLkANBl6zABi6DB8okR4Jjg+iPSgABboovDk3jjo5pbW1d6+dGb5djLwAJ7UoABKiJTwjThpnpnGpqPBoTLMAJrkArj4kOTwYmycPOhW6AR8IrDQ8N04wmo4HHQCwYi2Waw2W1S6S8HX8gTGITsQA)。
* 接口只能用于[声明对象的形状，而不能给原始类型重命名](https://www.typescriptlang.org/play?#code/PTAEAkFMCdIcgM6gC4HcD2pIA8CGBbABwBtIl0AzUAKBFAFcEBLAOwHMUBPQs0XFgCahWyGBVwBjMrTDJMAshOhMARpD4tQ6FQCtIE5DWoixk9QEEWAeV37kARlABvaqDegAbrmL1IALlAEZGV2agBfampkbgtrWwMAJlAAXmdXdy8ff0Dg1jZwyLoAVWZ2Lh5QVHUJflAlSFxROsY5fFAWAmk6CnRoLGwmILzQQmV8JmQmDzI-SOiKgGV+CaYAL0gBBdyy1KCQ-Pn1AFFplgA5enw1PtSWS+vCsAAVAAtB4QQWOEMKBuYVUiVCYvYQsUTQcRSBDGMGmKSgAAa-VEgiQe2GLgKQA)。
* 接口名称在错误消息中[*始终*以其原始形式出现](https://www.typescriptlang.org/play?#code/PTAEGEHsFsAcEsA2BTATqNrLusgzngIYDm+oA7koqIYuYQJ56gCueyoAUCKAC4AWHAHaFcoSADMaQ0PCG80EwgGNkALk6c5C1EtWgAsqOi1QAb06groEbjWg8vVHOKcAvpokshy3vEgyyMr8kEbQJogAFND2YREAlOaW1soBeJAoAHSIkMTRmbbI8e6aPMiZxJmgACqCGKhY6ABGyDnkFFQ0dIzMbBwCwqIccabcYLyQoKjIEmh8kwN8DLAc5PzwwbLMyAAeK77IACYaQSEjUWY2Q-YAjABMAMwALA+gbsVjNXW8yxySoAADaAA0CCaZbPh1XYqXgOIY0ZgmcK0AA0nyaLFhhGY8F4AHJmEJILCWsgZId4NNfIgGFdcIcUTVfgBlZTOWC8T7kAJ42G4eT+GS42QyRaYbCgXAEEguTzeXyCjDBSAAQSE8Ai0Xsl0K9kcziExDeiQs1lAqSE6SyOTy0AKQ2KHk4p1V6s1OuuoHuzwArMagA)，但*仅限于*通过名称使用它们时。
* 使用带 `extends` 的接口[对编译器而言通常比带交叉类型的类型别名性能更好](https://github.com/microsoft/TypeScript/wiki/Performance#preferring-interfaces-over-intersections)。

大多数情况下，你可以根据个人偏好来选择，如果 TypeScript 需要你改用另一种声明形式，它会告诉你。
如果你想要一个经验法则：先用 `interface`，直到你需要用到 `type` 的某些特性为止。

## 类型断言

有时你会掌握某个值的类型信息，而 TypeScript 无从得知。

例如，如果你使用 `document.getElementById`，TypeScript 只知道它会返回*某种* `HTMLElement`，但你可能知道你的页面中某个给定的 ID 始终对应一个 `HTMLCanvasElement`。

在这种情况下，你可以使用*类型断言*来指定一个更具体的类型：

```
const myCanvas = document.getElementById("main_canvas") as HTMLCanvasElement;
```

与类型注解一样，类型断言会被编译器移除，不会影响代码的运行时行为。

你也可以使用尖括号语法（代码位于 `.tsx` 文件中时除外），它是等价的：

```
const myCanvas = <HTMLCanvasElement>document.getElementById("main_canvas");
```

> 提醒：由于类型断言在编译时会被移除，因此不存在与类型断言相关的运行时检查。
> 如果类型断言写错了，不会生成异常，也不会产生 `null`。

TypeScript 只允许那些转换为某个类型的*更具体*或*更宽泛*版本的类型断言。
这条规则可以阻止「不可能」的强制转换，例如：

```
const x = "hello" as number;
```

有时这条规则可能过于保守，会禁止一些可能有效的更复杂的强制转换。
遇到这种情况时，你可以使用两次断言：先转换到 `any`（或我们稍后会介绍的 `unknown`），再转换到目标类型：

```
const a = expr as any as T;
```

## 字面量类型

除了通用类型 `string` 和 `number` 之外，我们还可以在类型位置引用*具体的*字符串和数字。

一种理解方式是想想 JavaScript 声明变量的不同方式。
`var` 和 `let` 都允许改变变量中保存的值，而 `const` 不允许。
这一点也体现在 TypeScript 为字面量创建类型的方式上。

```
let changingString = "Hello World";
changingString = "Olá Mundo";
// Because `changingString` can represent any possible string, that
// is how TypeScript describes it in the type system
changingString;
 
const constantString = "Hello World";
// Because `constantString` can only represent 1 possible string, it
// has a literal type representation
constantString;
```

字面量类型本身用处不大：

```
let x: "hello" = "hello";
// OK
x = "hello";
// ...
x = "howdy";
```

一个只能取单一值的变量并没有多大用处！

但通过把字面量*组合*成联合，你可以表达一个实用得多的概念——例如，只接受某一组已知值的函数：

```
function printText(s: string, alignment: "left" | "right" | "center") {
  // ...
}
printText("Hello, world", "left");
printText("G'day, mate", "centre");
```

数字字面量类型的工作方式相同：

```
function compare(a: string, b: string): -1 | 0 | 1 {
  return a === b ? 0 : a > b ? 1 : -1;
}
```

当然，你也可以把它们与非字面量类型组合：

```
interface Options {
  width: number;
}
function configure(x: Options | "auto") {
  // ...
}
configure({ width: 100 });
configure("auto");
configure("automatic");
```

还有一种字面量类型：布尔字面量。
布尔字面量类型只有两种，正如你可能猜到的，就是 `true` 和 `false` 类型。
而 `boolean` 类型实际上只是联合类型 `true | false` 的别名。

### 字面量推断

用对象初始化变量时，TypeScript 会假定该对象的属性以后可能会改变值。
例如，如果你写了这样的代码：

```
const obj = { counter: 0 };
if (someCondition) {
  obj.counter = 1;
}
```

TypeScript 不认为把 `1` 赋给之前值为 `0` 的字段是错误。
换句话说，`obj.counter` 必须是 `number` 类型，而不是 `0`，因为类型既用于确定*读取*行为，也用于确定*写入*行为。

字符串也是如此：

```
declare function handleRequest(url: string, method: "GET" | "POST"): void;
 
const req = { url: "https://example.com", method: "GET" };
handleRequest(req.url, req.method);
```

在上例中，`req.method` 被推断为 `string`，而不是 `"GET"`。
由于在 `req` 的创建与 `handleRequest` 的调用之间可能会执行一些代码，把像 `"GUESS"` 这样的新字符串赋给 `req.method`，因此 TypeScript 认为这段代码有错误。

有两种办法可以解决这个问题。

1. 你可以在任一处添加类型断言来改变推断结果：

   ```
   // Change 1:
   const req = { url: "https://example.com", method: "GET" as "GET" };
   // Change 2
   handleRequest(req.url, req.method as "GET");
   ```

   改动 1 表示「我希望 `req.method` 始终具有*字面量类型* `"GET"`」，从而防止之后把 `"GUESS"` 赋给该字段。
   改动 2 表示「我出于其他原因知道 `req.method` 的值是 `"GET"`」。
2. 你可以使用 `as const` 把整个对象转换为字面量类型：

   ```
   const req = { url: "https://example.com", method: "GET" } as const;
   handleRequest(req.url, req.method);
   ```

`as const` 后缀的作用类似于 `const`，但针对的是类型系统：它确保所有属性都被赋予字面量类型，而不是像 `string` 或 `number` 这样更宽泛的类型。

## `null` 和 `undefined`

JavaScript 有两个原始值，用来表示值缺失或未初始化：`null` 和 `undefined`。

TypeScript 有两个同名的对应*类型*。
这些类型的行为取决于你是否启用了 [`strictNullChecks`](https://www.typescriptlang.org/tsconfig#strictNullChecks) 选项。

### 关闭 `strictNullChecks`

当 [`strictNullChecks`](https://www.typescriptlang.org/tsconfig#strictNullChecks) *关闭*时，可能为 `null` 或 `undefined` 的值仍可正常访问，并且可以把 `null` 和 `undefined` 赋值给任意类型的属性。
这类似于没有空值检查的语言（如 C#、Java）的行为。
缺少对这些值的检查往往是 bug 的主要来源；我们始终建议，只要在你的代码库中可行，就启用 [`strictNullChecks`](https://www.typescriptlang.org/tsconfig#strictNullChecks)。

### 启用 `strictNullChecks`

当 [`strictNullChecks`](https://www.typescriptlang.org/tsconfig#strictNullChecks) *启用*时，如果某个值是 `null` 或 `undefined`，你就需要在使用该值的方法或属性之前先检测这些值。
就像使用可选属性前先检查 `undefined` 一样，我们可以用*收窄*来检查可能为 `null` 的值：

```
function doSomething(x: string | null) {
  if (x === null) {
    // do nothing
  } else {
    console.log("Hello, " + x.toUpperCase());
  }
}
```

### 非空断言运算符（后缀 `!`）

TypeScript 还有一种特殊语法，无需任何显式检查就能从类型中移除 `null` 和 `undefined`。
在任何表达式后写 `!`，实际上就是一个类型断言，声明该值不是 `null` 或 `undefined`：

```
function liveDangerously(x?: number | null) {
  // No error
  console.log(x!.toFixed());
}
```

与其他类型断言一样，这不会改变代码的运行时行为，因此只有在你确信该值*不可能*是 `null` 或 `undefined` 时才应使用 `!`。

## 枚举

枚举是 TypeScript 为 JavaScript 增加的一项特性，它允许描述一个值，该值可以是若干可能的命名常量中的一个。
与大多数 TypeScript 特性不同，它*不是*对 JavaScript 类型层面的补充，而是添加到语言和运行时中的内容。
因此，这项特性你应该知道它的存在，但除非确定需要用，否则不妨暂缓使用。
你可以在[枚举参考页](../enums.md)中阅读更多关于枚举的内容。

## 不太常见的原始类型

值得一提的是 JavaScript 中其余在类型系统里有对应表示的原始类型。
不过我们这里不深入探讨。

### `bigint`

从 ES2020 开始，JavaScript 中有一个用于表示超大整数的原始类型 `BigInt`：

```
// Creating a bigint via the BigInt function
const oneHundred: bigint = BigInt(100);
 
// Creating a BigInt via the literal syntax
const anotherHundred: bigint = 100n;
```

你可以在 [TypeScript 3.2 发布说明](https://www.typescriptlang.org/docs/handbook/2/https:/www.typescriptlang.org/docs/handbook/release-notes/typescript-3-2.html#bigint)中了解更多关于 BigInt 的内容。

### `symbol`

JavaScript 中有一个原始类型，用于通过 `Symbol()` 函数创建全局唯一的引用：

```
const firstName = Symbol("name");
const secondName = Symbol("name");
 
if (firstName === secondName) {
  // Can't ever happen
}
```

你可以在 [Symbols 参考页](../symbols.md)中了解更多关于它们的内容。

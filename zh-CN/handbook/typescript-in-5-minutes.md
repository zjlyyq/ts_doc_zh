---
title: "面向 JavaScript 程序员的 TypeScript"
source: https://www.typescriptlang.org/docs/handbook/typescript-in-5-minutes.html
translated: true
---

TypeScript 与 JavaScript 之间有着一种不同寻常的关系。TypeScript 提供了 JavaScript 的所有特性，并在此基础上额外增加了一层：TypeScript 的类型系统。

例如，JavaScript 提供了 `string` 和 `number` 这样的语言原语，但它不会检查你是否始终一致地为它们赋值。TypeScript 会。

这意味着你现有的可正常工作的 JavaScript 代码也是 TypeScript 代码。TypeScript 的主要好处在于，它可以将代码中意想不到的行为凸显出来，从而降低出现 bug 的几率。

本教程简要概述了 TypeScript，重点介绍其类型系统。

## 通过推断获得类型

TypeScript 了解 JavaScript 语言，并且在许多情况下会为你生成类型。
例如，在创建变量并为其赋一个特定值时，TypeScript 会将该值作为其类型。

```
let helloWorld = "Hello World";
```

通过理解 JavaScript 的工作原理，TypeScript 能够构建出一个既接受 JavaScript 代码又具备类型的类型系统。这提供了一个无需在代码中添加额外字符来显式声明类型的类型系统。这就是 TypeScript 在上面示例中知道 `helloWorld` 是 `string` 的原因。

你可能曾在 Visual Studio Code 中编写 JavaScript，并体验过编辑器的自动补全功能。Visual Studio Code 在底层使用了 TypeScript，使 JavaScript 的编写更加轻松。

## 定义类型

在 JavaScript 中你可以使用各种各样的设计模式。然而，有些设计模式会让类型的自动推断变得困难（例如使用动态编程的模式）。为了覆盖这些情况，TypeScript 支持对 JavaScript 语言的扩展，为你提供可以告诉 TypeScript 类型应该是什么的位置。

例如，要创建一个推断类型包含 `name: string` 和 `id: number` 的对象，你可以这样写：

```
const user = {
  name: "Hayes",
  id: 0,
};
```

你可以使用 `interface` 声明来显式描述这个对象的形状：

```
interface User {
  name: string;
  id: number;
}
```

然后，你可以在变量声明后使用类似 `: TypeName` 的语法，声明一个 JavaScript 对象符合你这个新 `interface` 的形状：

```
const user: User = {
  name: "Hayes",
  id: 0,
};
```

如果你提供的对象与所给的接口不匹配，TypeScript 会向你发出警告：

```
interface User {
  name: string;
  id: number;
}
 
const user: User = {
  username: "Hayes",
  id: 0,
};
```

由于 JavaScript 支持类和面向对象编程，TypeScript 同样支持。你可以在类中使用接口声明：

```
interface User {
  name: string;
  id: number;
}
 
class UserAccount {
  name: string;
  id: number;
 
  constructor(name: string, id: number) {
    this.name = name;
    this.id = id;
  }
}
 
const user: User = new UserAccount("Murphy", 1);
```

你可以使用接口来标注函数的参数和返回值：

```
function deleteUser(user: User) {
  // ...
}
 
function getAdminUser(): User {
  //...
}
```

JavaScript 中已经有一小组可用的原始类型：`boolean`、`bigint`、`null`、`number`、`string`、`symbol` 和 `undefined`，你可以在接口中使用它们。TypeScript 在这个列表上做了一些扩展，例如 `any`（允许任何值）、[`unknown`](https://www.typescriptlang.org/play#example/unknown-and-never)（确保使用此类型的人声明该类型是什么）、[`never`](https://www.typescriptlang.org/play#example/unknown-and-never)（这种类型不可能出现）以及 `void`（返回 `undefined` 或没有返回值的函数）。

你会看到有两种构建类型的语法：[接口与类型](https://www.typescriptlang.org/play/?e=83#example/types-vs-interfaces)。你应该优先使用 `interface`。当需要使用特定功能时再用 `type`。

## 组合类型

借助 TypeScript，你可以通过组合简单类型来创建复杂类型。有两种流行的做法：联合和泛型。

### 联合类型

使用联合类型，你可以声明一个类型可以是多种类型中的一种。例如，你可以将 `boolean` 类型描述为 `true` 或 `false`：

```
type MyBool = true | false;
```

*注意：* 如果你将鼠标悬停在上面的 `MyBool` 上，你会看到它被归类为 `boolean`。这是结构化类型系统的一个特性。下文会详细介绍。

联合类型一个常见的用例是描述一个值所允许的一组 `string` 或 `number` [字面量](2/everyday-types.md#literal-types)：

```
type WindowStates = "open" | "closed" | "minimized";
type LockStates = "locked" | "unlocked";
type PositiveOddNumbersUnderTen = 1 | 3 | 5 | 7 | 9;
```

联合类型也提供了一种处理不同类型的方式。例如，你可能有一个接受 `array` 或 `string` 的函数：

```
function getLength(obj: string | string[]) {
  return obj.length;
}
```

要获知一个变量的类型，可以使用 `typeof`：

| 类型 | 判断条件 |
| --- | --- |
| string | `typeof s === "string"` |
| number | `typeof n === "number"` |
| boolean | `typeof b === "boolean"` |
| undefined | `typeof undefined === "undefined"` |
| function | `typeof f === "function"` |
| array | `Array.isArray(a)` |

例如，你可以让一个函数根据传入的是字符串还是数组而返回不同的值：

```
function wrapInArray(obj: string | string[]) {
  if (typeof obj === "string") {
    return [obj];
  }
  return obj;
}
```

### 泛型

泛型为类型提供了变量。一个常见的例子是数组。没有泛型的数组可以包含任何东西。带泛型的数组可以描述数组所包含的值。

```
type StringArray = Array<string>;
type NumberArray = Array<number>;
type ObjectWithNameArray = Array<{ name: string }>;
```

你可以声明自己使用泛型的类型：

```
interface Backpack<Type> {
  add: (obj: Type) => void;
  get: () => Type;
}
 
// This line is a shortcut to tell TypeScript there is a
// constant called `backpack`, and to not worry about where it came from.
declare const backpack: Backpack<string>;
 
// object is a string, because we declared it above as the variable part of Backpack.
const object = backpack.get();
 
// Since the backpack variable is a string, you can't pass a number to the add function.
backpack.add(23);
```

## 结构化类型系统

TypeScript 的核心原则之一是，类型检查关注的是值所具有的*形状*。这有时被称为"鸭子类型"或"结构化类型"。

在结构化类型系统中，如果两个对象具有相同的形状，它们就被认为是同一类型。

```
interface Point {
  x: number;
  y: number;
}
 
function logPoint(p: Point) {
  console.log(`${p.x}, ${p.y}`);
}
 
// logs "12, 26"
const point = { x: 12, y: 26 };
logPoint(point);
```

`point` 变量从未被声明为 `Point` 类型。然而，在类型检查时，TypeScript 会比较 `point` 的形状和 `Point` 的形状。它们具有相同的形状，所以代码通过了检查。

形状匹配只要求对象字段的一个子集相匹配。

```
const point3 = { x: 12, y: 26, z: 89 };
logPoint(point3); // logs "12, 26"
 
const rect = { x: 33, y: 3, width: 30, height: 80 };
logPoint(rect); // logs "33, 3"
 
const color = { hex: "#187ABF" };
logPoint(color);
```

类和对象符合形状的方式没有区别：

```
class VirtualPoint {
  x: number;
  y: number;
 
  constructor(x: number, y: number) {
    this.x = x;
    this.y = y;
  }
}
 
const newVPoint = new VirtualPoint(13, 56);
logPoint(newVPoint); // logs "13, 56"
```

如果对象或类具有所有必需的属性，TypeScript 就会认为它们匹配，而不管其实现细节如何。

## 下一步

上面简要概述了日常使用 TypeScript 时所涉及的语法和工具。从这里开始，你可以：

* 阅读完整的手册（[从头到尾](intro.md)）
* 浏览 [Playground 示例](https://www.typescriptlang.org/play#show-examples)

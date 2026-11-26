---
title: "类型收窄"
source: https://www.typescriptlang.org/docs/handbook/2/narrowing.html
translated: true
---

假设我们有一个名为 `padLeft` 的函数。

```
function padLeft(padding: number | string, input: string): string {
  throw new Error("Not implemented yet!");
}
```

如果 `padding` 是一个 `number`，我们会把它当作要在 `input` 前面添加的空格数量。
如果 `padding` 是一个 `string`，就应该直接把它拼接到 `input` 前面。
我们先尝试实现 `padLeft` 传入 `number` 作为 `padding` 时的逻辑。

```
function padLeft(padding: number | string, input: string): string {
  return " ".repeat(padding) + input;
}
```

糟糕，`padding` 这里报错了。
TypeScript 警告我们，正在把一个类型为 `number | string` 的值传给只接受 `number` 的 `repeat` 函数，而它是对的。
换句话说，我们没有先显式检查 `padding` 是不是 `number`，也没有处理它是 `string` 的情况，那我们就照做吧。

```
function padLeft(padding: number | string, input: string): string {
  if (typeof padding === "number") {
    return " ".repeat(padding) + input;
  }
  return padding + input;
}
```

如果这段代码看起来没什么特别的，那正是重点所在。
除了我们加上的类型注解之外，这段 TypeScript 代码看起来就是 JavaScript。
TypeScript 的设计理念是：它的类型系统旨在让你尽可能轻松地编写典型的 JavaScript 代码，而不必为了获得类型安全而大费周折。

虽然表面上看起来没什么，但这里实际上在幕后进行着很多工作。
就像 TypeScript 使用静态类型分析运行时值一样，它把类型分析叠加到 JavaScript 的运行时控制流结构之上，比如 `if/else`、条件三元表达式、循环、真值检查等等，这些结构都会影响类型。

在我们的 `if` 检查中，TypeScript 看到 `typeof padding === "number"`，并把它理解为一种特殊形式的代码，称为*类型保护*。
TypeScript 会追踪我们的程序可能采取的执行路径，以分析某个值在给定位置上最具体的可能类型。
它会查看这些特殊的检查（称为*类型保护*）以及赋值，而把类型细化为比声明时更具体的类型的过程，就称为*类型收窄*。
在许多编辑器中，我们可以观察到这些类型在变化，示例中我们也会这么做。

```
function padLeft(padding: number | string, input: string): string {
  if (typeof padding === "number") {
    return " ".repeat(padding) + input;
  }
  return padding + input;
}
```

TypeScript 能够理解多种不同的结构来实现类型收窄。

## `typeof` 类型保护

如我们所见，JavaScript 支持 `typeof` 运算符，它能给出关于运行时所持有值的类型的基本信息。
TypeScript 期望它返回特定的一组字符串：

* `"string"`
* `"number"`
* `"bigint"`
* `"boolean"`
* `"symbol"`
* `"undefined"`
* `"object"`
* `"function"`

正如我们在 `padLeft` 中看到的，这个运算符在许多 JavaScript 库里都很常见，TypeScript 能够理解它，从而在不同的分支中收窄类型。

在 TypeScript 中，针对 `typeof` 返回值的检查就是一种类型保护。
由于 TypeScript 编码了 `typeof` 对不同值的运作方式，它了解该运算符在 JavaScript 中的一些怪异之处。
例如，请注意在上面的列表中，`typeof` 不会返回字符串 `null`。
看看下面这个例子：

```
function printAll(strs: string | string[] | null) {
  if (typeof strs === "object") {
    for (const s of strs) {
      console.log(s);
    }
  } else if (typeof strs === "string") {
    console.log(strs);
  } else {
    // do nothing
  }
}
```

在 `printAll` 函数中，我们尝试检查 `strs` 是否为对象，以判断它是不是数组类型（现在正好可以重申一下：在 JavaScript 中数组是对象类型）。
但事实证明，在 JavaScript 中，`typeof null` 实际上是 `"object"`！
这是历史上那些不幸的意外之一。

经验丰富的用户可能不会感到惊讶，但并不是每个人都在 JavaScript 中遇到过这种情况；幸运的是，TypeScript 会告诉我们，`strs` 只被收窄到了 `string[] | null`，而不只是 `string[]`。

这或许正好可以引出我们所说的“真值”检查。

## 基于真值的收窄

“真值”（Truthiness）也许不是你能在词典里查到的词，但它在 JavaScript 中确实是一个你会经常听到的概念。

在 JavaScript 中，我们可以在条件语句、`&&`、`||`、`if` 语句、布尔取反（`!`）等地方使用任意表达式。
举例来说，`if` 语句并不要求它的条件一定是 `boolean` 类型。

```
function getUsersOnlineMessage(numUsersOnline: number) {
  if (numUsersOnline) {
    return `There are ${numUsersOnline} online now!`;
  }
  return "Nobody's here. :(";
}
```

在 JavaScript 中，像 `if` 这样的结构会先把条件“强制转换”为 `boolean` 以便理解，然后根据结果是 `true` 还是 `false` 来选择分支。
像下面这些值

* `0`
* `NaN`
* `""`（空字符串）
* `0n`（`bigint` 版本的零）
* `null`
* `undefined`

都会被强制转换为 `false`，而其他值则被强制转换为 `true`。
你随时可以通过把值传给 `Boolean` 函数，或者使用更简短的双重布尔取反，来把值强制转换为 `boolean`。（后者的好处是，TypeScript 会推断出窄化的字面量布尔类型 `true`，而前者推断为 `boolean` 类型。）

```
// both of these result in 'true'
Boolean("hello"); // type: boolean, value: true
!!"world"; // type: true,    value: true
```

利用这种行为相当普遍，尤其是用来防范 `null` 或 `undefined` 这样的值。
作为例子，我们试着把它用在 `printAll` 函数上。

```
function printAll(strs: string | string[] | null) {
  if (strs && typeof strs === "object") {
    for (const s of strs) {
      console.log(s);
    }
  } else if (typeof strs === "string") {
    console.log(strs);
  }
}
```

你会发现，通过检查 `strs` 是否为真值，我们消除了上面的错误。
这至少能防止我们在运行代码时遇到可怕的错误，比如：

```
TypeError: null is not iterable
```

不过请记住，对原始类型做真值检查往往容易出错。
举个例子，考虑另一种编写 `printAll` 的尝试：

```
function printAll(strs: string | string[] | null) {
  // !!!!!!!!!!!!!!!!
  //  DON'T DO THIS!
  //   KEEP READING
  // !!!!!!!!!!!!!!!!
  if (strs) {
    if (typeof strs === "object") {
      for (const s of strs) {
        console.log(s);
      }
    } else if (typeof strs === "string") {
      console.log(strs);
    }
  }
}
```

我们把整个函数体都包在了一个真值检查里，但这有一个微妙的缺点：我们可能不再能正确处理空字符串的情况。

TypeScript 在这里完全没有伤害我们，但如果你对 JavaScript 不太熟悉，这种行为值得注意。
TypeScript 通常能帮你及早发现错误，但如果你选择对一个值*什么也不做*，那么在不至于过度干预的前提下，它能做的也就有限了。
如果你愿意，可以用代码检查工具（linter）来确保处理这类情况。

关于基于真值的收窄，最后还要说明一点：用 `!` 做布尔取反会把相应类型从被取反的分支中排除掉。

```
function multiplyAll(
  values: number[] | undefined,
  factor: number
): number[] | undefined {
  if (!values) {
    return values;
  } else {
    return values.map((x) => x * factor);
  }
}
```

## 基于相等性的收窄

TypeScript 还会使用 `switch` 语句以及 `===`、`!==`、`==` 和 `!=` 这样的相等性检查来收窄类型。
例如：

```
function example(x: string | number, y: string | boolean) {
  if (x === y) {
    // We can now call any 'string' method on 'x' or 'y'.
    x.toUpperCase();
    y.toLowerCase();
  } else {
    console.log(x);
    console.log(y);
  }
}
```

在上面的例子中，当我们检查 `x` 和 `y` 相等时，TypeScript 就知道它们的类型也必然相同。
由于 `string` 是 `x` 和 `y` 都可能取的唯一共同类型，TypeScript 就知道在第一个分支里 `x` 和 `y` 一定是 `string`。

针对特定字面量值（而不是变量）的检查同样有效。
在关于基于真值收窄的那一节里，我们写的 `printAll` 函数容易出错，因为它不小心没有正确处理空字符串。
相反，我们本可以做一次针对性检查来排除 `null`，TypeScript 仍然会正确地从 `strs` 的类型中移除 `null`。

```
function printAll(strs: string | string[] | null) {
  if (strs !== null) {
    if (typeof strs === "object") {
      for (const s of strs) {
        console.log(s);
      }
    } else if (typeof strs === "string") {
      console.log(strs);
    }
  }
}
```

JavaScript 中较宽松的相等性检查 `==` 和 `!=` 也能正确收窄。
如果你不熟悉这一点：检查某个值是否 `== null` 实际上不只是检查它是否恰好是 `null` 值——它还会检查它是否可能是 `undefined`。
`== undefined` 也是如此：它检查一个值是 `null` 还是 `undefined`。

```
interface Container {
  value: number | null | undefined;
}
 
function multiplyValue(container: Container, factor: number) {
  // Remove both 'null' and 'undefined' from the type.
  if (container.value != null) {
    console.log(container.value);
 
    // Now we can safely multiply 'container.value'.
    container.value *= factor;
  }
}
```

## `in` 运算符收窄

JavaScript 有一个运算符，用来判断一个对象或其原型链上是否存在某个名称的属性：`in` 运算符。
TypeScript 把它也考虑在内，作为一种收窄可能类型的方式。

例如，对于代码 `"value" in x`，其中 `"value"` 是字符串字面量，`x` 是联合类型。
“true”分支会把 `x` 收窄为那些具有可选或必需属性 `value` 的类型，而“false”分支则收窄为那些具有可选或缺失属性 `value` 的类型。

```
type Fish = { swim: () => void };
type Bird = { fly: () => void };
 
function move(animal: Fish | Bird) {
  if ("swim" in animal) {
    return animal.swim();
  }
 
  return animal.fly();
}
```

再强调一下，可选属性会在收窄的两侧都存在。例如，一个人既能游泳又能飞（只要有合适的装备），因此应该同时出现在 `in` 检查的两个分支中：

```
type Fish = { swim: () => void };
type Bird = { fly: () => void };
type Human = { swim?: () => void; fly?: () => void };
 
function move(animal: Fish | Bird | Human) {
  if ("swim" in animal) {
    animal;
  } else {
    animal;
  }
}
```

## `instanceof` 收窄

JavaScript 有一个运算符，用来检查一个值是否是另一个值的“实例”。
更具体地说，在 JavaScript 中，`x instanceof Foo` 会检查 `x` 的*原型链*是否包含 `Foo.prototype`。
虽然我们这里不深入探讨，等你学到类的时候会看到更多相关内容，但对于大多数可以用 `new` 构造的值来说，它仍然很有用。
你可能已经猜到了，`instanceof` 也是一种类型保护，TypeScript 会在由 `instanceof` 保护的分支中进行收窄。

```
function logValue(x: Date | string) {
  if (x instanceof Date) {
    console.log(x.toUTCString());
  } else {
    console.log(x.toUpperCase());
  }
}
```

## 赋值

正如我们前面提到的，当我们给任意变量赋值时，TypeScript 会查看赋值的右侧，并相应地收窄左侧。

```
let x = Math.random() < 0.5 ? 10 : "hello world!";
x = 1;
 
console.log(x);
x = "goodbye!";
 
console.log(x);
```

请注意，这里每一次赋值都是有效的。
尽管在第一次赋值之后，`x` 的观测类型变成了 `number`，我们仍然能够把一个 `string` 赋给 `x`。
这是因为 `x` 的*声明类型*——也就是 `x` 最初的类型——是 `string | number`，而可赋值性总是针对声明类型来检查的。

如果我们把一个 `boolean` 赋给 `x`，就会看到错误，因为它不属于声明类型的一部分。

```
let x = Math.random() < 0.5 ? 10 : "hello world!";
x = 1;
 
console.log(x);
x = true;
 
console.log(x);
```

## 控制流分析

到目前为止，我们已经看了一些 TypeScript 如何在特定分支中收窄类型的基本示例。
但除了从每个变量一路向上、在 `if`、`while`、条件语句等中寻找类型保护之外，还有更多事情在发生。
例如：

```
function padLeft(padding: number | string, input: string) {
  if (typeof padding === "number") {
    return " ".repeat(padding) + input;
  }
  return padding + input;
}
```

`padLeft` 在它的第一个 `if` 块中就返回了。
TypeScript 能够分析这段代码，发现函数体的其余部分（`return padding + input;`）在 `padding` 是 `number` 的情况下是*不可达的*。
因此，它能够把这个类型中的 `number` 移除（从 `string | number` 收窄为 `string`），用于函数余下的部分。

这种基于可达性对代码进行的分析称为*控制流分析*，TypeScript 使用这种流分析，在遇到类型保护和赋值时收窄类型。
当一个变量被分析时，控制流可以反复分叉再重新汇合，而这个变量在每一个点上都可以被观察到不同的类型。

```
function example() {
  let x: string | number | boolean;
 
  x = Math.random() < 0.5;
 
  console.log(x);
 
  if (Math.random() < 0.5) {
    x = "hello";
    console.log(x);
  } else {
    x = 100;
    console.log(x);
  }
 
  return x;
}
```

## 使用类型谓词

到目前为止，我们都是借助现有的 JavaScript 结构来处理类型收窄，不过有时候你会希望对类型在代码中的变化有更直接的控制。

要定义一个用户自定义的类型保护，我们只需要定义一个返回类型为*类型谓词*的函数：

```
function isFish(pet: Fish | Bird): pet is Fish {
  return (pet as Fish).swim !== undefined;
}
```

在这个例子中，`pet is Fish` 就是我们的类型谓词。
谓词采用 `parameterName is Type` 的形式，其中 `parameterName` 必须是当前函数签名中某个参数的名称。

每当用某个变量调用 `isFish` 时，如果原始类型是兼容的，TypeScript 就会把该变量*收窄*到那个特定类型。

```
// Both calls to 'swim' and 'fly' are now okay.
let pet = getSmallPet();
 
if (isFish(pet)) {
  pet.swim();
} else {
  pet.fly();
}
```

请注意，TypeScript 不仅知道在 `if` 分支中 `pet` 是 `Fish`；
它还知道在 `else` 分支中，你*没有* `Fish`，所以一定是 `Bird`。

你可以使用类型保护 `isFish` 来过滤一个由 `Fish | Bird` 组成的数组，并得到一个由 `Fish` 组成的数组：

```
const zoo: (Fish | Bird)[] = [getSmallPet(), getSmallPet(), getSmallPet()];
const underWater1: Fish[] = zoo.filter(isFish);
// or, equivalently
const underWater2: Fish[] = zoo.filter(isFish) as Fish[];
 
// The predicate may need repeating for more complex examples
const underWater3: Fish[] = zoo.filter((pet): pet is Fish => {
  if (pet.name === "sharkey") return false;
  return isFish(pet);
});
```

此外，类可以[使用 `this is Type`](classes.md#this-based-type-guards) 来收窄自身的类型。

## 断言函数

类型也可以使用[断言函数](https://www.typescriptlang.org/docs/handbook/2/https:/www.typescriptlang.org/docs/handbook/release-notes/typescript-3-7.html#assertion-functions)来收窄。

## 可辨识联合

到目前为止，我们看过的大多数例子都集中在用 `string`、`boolean` 和 `number` 这类简单类型来收窄单个变量。
虽然这很常见，但在 JavaScript 中大多数时候我们要处理的是稍微复杂一些的结构。

为了说明动机，假设我们想对圆形和方形这样的形状进行建模。
圆形记录它们的半径，方形记录它们的边长。
我们用一个名为 `kind` 的字段来表明正在处理的是哪种形状。
下面是定义 `Shape` 的第一次尝试：

```
interface Shape {
  kind: "circle" | "square";
  radius?: number;
  sideLength?: number;
}
```

注意，我们使用的是字符串字面量类型的联合：`"circle"` 和 `"square"`，用来告诉我们分别应该把这个形状当作圆形还是方形。
使用 `"circle" | "square"` 而不是 `string`，可以避免拼写错误的问题。

```
function handleShape(shape: Shape) {
  // oops!
  if (shape.kind === "rect") {
    // ...
  }
}
```

我们可以编写一个 `getArea` 函数，根据处理的是圆形还是方形来应用相应的逻辑。
我们先尝试处理圆形。

```
function getArea(shape: Shape) {
  return Math.PI * shape.radius ** 2;
}
```

在[`strictNullChecks`](https://www.typescriptlang.org/tsconfig#strictNullChecks) 下，这会给我们一个错误——这是合理的，因为 `radius` 可能没有定义。
但如果我们对 `kind` 属性做相应的检查呢？

```
function getArea(shape: Shape) {
  if (shape.kind === "circle") {
    return Math.PI * shape.radius ** 2;
  }
}
```

嗯，TypeScript 在这里仍然不知道该怎么办。
我们遇到了一个这样的情形：我们对值的了解比类型检查器还多。
我们可以尝试使用非空断言（在 `shape.radius` 后面加一个 `!`）来表明 `radius` 一定存在。

```
function getArea(shape: Shape) {
  if (shape.kind === "circle") {
    return Math.PI * shape.radius! ** 2;
  }
}
```

但这并不理想。
我们不得不用那些非空断言（`!`）对类型检查器大喊几声，才能让它相信 `shape.radius` 是有定义的，但如果我们开始移动代码，这些断言很容易出错。
此外，在[`strictNullChecks`](https://www.typescriptlang.org/tsconfig#strictNullChecks) 之外，我们无论如何都可能意外访问这些字段中的任意一个（因为读取可选属性时会被假定为总是存在）。
我们完全可以做得更好。

这种 `Shape` 编码方式的问题在于，类型检查器没有办法根据 `kind` 属性知道 `radius` 或 `sideLength` 是否存在。
我们需要把*我们*知道的信息传达给类型检查器。
有鉴于此，我们再尝试一次定义 `Shape`。

```
interface Circle {
  kind: "circle";
  radius: number;
}
 
interface Square {
  kind: "square";
  sideLength: number;
}
 
type Shape = Circle | Square;
```

在这里，我们正确地把 `Shape` 拆分成了两个类型，它们各自有不同的 `kind` 属性值，而 `radius` 和 `sideLength` 在各自的类型中都被声明为必需属性。

让我们看看，当我们尝试访问 `Shape` 的 `radius` 时会发生什么。

```
function getArea(shape: Shape) {
  return Math.PI * shape.radius ** 2;
}
```

和我们第一次定义 `Shape` 时一样，这仍然是一个错误。
当 `radius` 是可选的时候，我们得到一个错误（启用了[`strictNullChecks`](https://www.typescriptlang.org/tsconfig#strictNullChecks) 时），因为 TypeScript 无法判断该属性是否存在。
现在 `Shape` 是一个联合类型了，TypeScript 是在告诉我们，`shape` 可能是 `Square`，而 `Square` 上并没有定义 `radius`！
两种解释都是正确的，但只有 `Shape` 的联合编码方式才会无论[`strictNullChecks`](https://www.typescriptlang.org/tsconfig#strictNullChecks) 如何配置都引发错误。

但如果我们再次尝试检查 `kind` 属性呢？

```
function getArea(shape: Shape) {
  if (shape.kind === "circle") {
    return Math.PI * shape.radius ** 2;
  }
}
```

这下错误消失了！
当联合中的每个类型都包含一个具有字面量类型的公共属性时，TypeScript 就认为这是一个*可辨识联合*，并且可以排除掉联合中的某些成员。

在这种情况下，`kind` 就是那个公共属性（它被视为 `Shape` 的*判别*属性）。
检查 `kind` 属性是否为 `"circle"`，就把 `Shape` 中所有 `kind` 属性不是 `"circle"` 类型的成员都排除了。
这把 `shape` 收窄成了 `Circle` 类型。

同样的检查方式也适用于 `switch` 语句。
现在我们可以尝试写出完整的 `getArea`，而不需要那些讨厌的 `!` 非空断言了。

```
function getArea(shape: Shape) {
  switch (shape.kind) {
    case "circle":
      return Math.PI * shape.radius ** 2;
    case "square":
      return shape.sideLength ** 2;
  }
}
```

这里重要的是 `Shape` 的编码方式。
把正确的信息传达给 TypeScript——即 `Circle` 和 `Square` 实际上是两个各自带有特定 `kind` 字段的独立类型——是至关重要的。
这样做让我们能够写出类型安全的 TypeScript 代码，而它看起来和本来会写的 JavaScript 代码没什么两样。
在此基础上，类型系统就能够做“正确”的事，弄清楚 `switch` 语句中每个分支的类型。

> 顺便说一下，试着摆弄一下上面的例子，去掉一些 return 关键字。
> 你会看到，当不小心在 `switch` 语句中贯穿到不同子句时，类型检查能帮助避免错误。

可辨识联合的用途不仅仅是讨论圆形和方形。
它们很适合表示 JavaScript 中任何一种消息传递方案，比如通过网络发送消息（客户端/服务器通信），或者在状态管理框架中对变更进行编码。

## `never` 类型

在收窄时，你可以把联合的选项缩减到一个点，在这个点上你已经排除了所有可能性，什么都不剩。
在这些情况下，TypeScript 会使用 `never` 类型来表示一个不应该存在的状态。

## 穷尽性检查

`never` 类型可以赋值给每一种类型；但是，没有任何类型可以赋值给 `never`（除了 `never` 自身）。这意味着你可以利用收窄，并依靠 `never` 的出现，在 `switch` 语句中做穷尽性检查。

例如，在我们的 `getArea` 函数中添加一个 `default` 分支，尝试把这个 shape 赋给 `never`，当所有可能的情况都已处理时，不会引发错误。

```
type Shape = Circle | Square;
 
function getArea(shape: Shape) {
  switch (shape.kind) {
    case "circle":
      return Math.PI * shape.radius ** 2;
    case "square":
      return shape.sideLength ** 2;
    default:
      const _exhaustiveCheck: never = shape;
      return _exhaustiveCheck;
  }
}
```

给 `Shape` 联合添加一个新的成员，将会导致 TypeScript 错误：

```
interface Triangle {
  kind: "triangle";
  sideLength: number;
}
 
type Shape = Circle | Square | Triangle;
 
function getArea(shape: Shape) {
  switch (shape.kind) {
    case "circle":
      return Math.PI * shape.radius ** 2;
    case "square":
      return shape.sideLength ** 2;
    default:
      const _exhaustiveCheck: never = shape;
      return _exhaustiveCheck;
  }
}
```

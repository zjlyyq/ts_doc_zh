---
title: "面向函数式程序员的 TypeScript"
source: https://www.typescriptlang.org/docs/handbook/typescript-in-5-minutes-func.html
translated: true
---

TypeScript 最初诞生时，试图将传统的面向对象类型引入 JavaScript，让微软的程序员能够把传统的面向对象程序带到 Web 上。随着它的发展，TypeScript 的类型系统逐渐演变为对原生 JavaScript 程序员所写代码的建模。最终形成的这套系统强大、有趣，同时也杂乱。

本介绍面向想要学习 TypeScript、且正在使用 Haskell 或 ML 的程序员。它描述了 TypeScript 的类型系统与 Haskell 的类型系统有何不同，也描述了 TypeScript 类型系统中因对 JavaScript 代码建模而产生的独有特性。

本介绍不涉及面向对象编程。在实践中，TypeScript 中的面向对象程序与其他具有面向对象特性的流行语言中的程序相似。

## 前置条件

在本介绍中，我假定你了解以下内容：

* 如何用 JavaScript 编程，即其中好的部分。
* C 系语言的类型语法。

如果你需要学习 JavaScript 中好的部分，请阅读 [JavaScript: The Good Parts](https://shop.oreilly.com/product/9780596517748.do)。
如果你知道如何用一种传值调用、词法作用域、具有大量可变性而其他特性不多的语言编写程序，也许可以跳过这本书。
[R4RS Scheme](https://people.csail.mit.edu/jaffer/r4rs.pdf) 就是一个很好的例子。

[The C++ Programming Language](https://www.typescriptlang.org/docs/handbook/http:/www.stroustrup.com/4th.html) 是学习 C 风格类型语法的好地方。与 C++ 不同，TypeScript 使用后缀类型，例如：`x: string` 而不是 `string x`。

## Haskell 中没有的概念

### 内置类型

JavaScript 定义了 8 种内置类型：

| 类型 | 说明 |
| --- | --- |
| `Number` | 双精度 IEEE 754 浮点数。 |
| `String` | 不可变的 UTF-16 字符串。 |
| `BigInt` | 任意精度格式的整数。 |
| `Boolean` | `true` 和 `false`。 |
| `Symbol` | 唯一值，通常用作键。 |
| `Null` | 等价于单元类型。 |
| `Undefined` | 同样等价于单元类型。 |
| `Object` | 类似于记录。 |

[有关更多细节，请参阅 MDN 页面](https://developer.mozilla.org/docs/Web/JavaScript/Data_structures)。

TypeScript 为这些内置类型提供了相应的原始类型：

* `number`
* `string`
* `bigint`
* `boolean`
* `symbol`
* `null`
* `undefined`
* `object`

#### 其他重要的 TypeScript 类型

| 类型 | 说明 |
| --- | --- |
| `unknown` | 顶层类型。 |
| `never` | 底层类型。 |
| 对象字面量 | 例如 `{ property: Type }` |
| `void` | 用于没有记录返回值的函数 |
| `T[]` | 可变数组，也写作 `Array<T>` |
| `[T, T]` | 元组，长度固定但可变 |
| `(t: T) => U` | 函数 |

说明：

1. 函数语法中包含参数名。这一点相当难适应！

   ```
   let fst: (a: any, b: any) => any = (a, b) => a;

   // or more precisely:

   let fst: <T, U>(a: T, b: U) => T = (a, b) => a;
   ```
2. 对象字面量类型的语法与对象字面量值的语法非常相似：

   ```
   let o: { n: number; xs: object[] } = { n: 1, xs: [] };
   ```
3. `[T, T]` 是 `T[]` 的子类型。这与 Haskell 不同，在 Haskell 中元组与列表没有关联。

#### 包装类型

JavaScript 提供了原始类型的包装形式，其中包含了程序员通常与这些类型相关联的方法。TypeScript 反映了这一点，例如原始类型 `number` 与包装类型 `Number` 之间的区别。包装类型很少需要用到，因为它们的方法返回的是原始值。

```
(1).toExponential();
// equivalent to
Number.prototype.toExponential.call(1);
```

注意，在数值字面量上调用方法需要将其括在括号中，以帮助解析器识别。

### 渐进类型

当 TypeScript 无法判断某个表达式应该是什么类型时，就会使用 `any` 类型。与 `Dynamic` 相比，把 `any` 称为一种类型言过其实；它只是在出现的地方关闭类型检查器。例如，你可以把任何值推入 `any[]`，而无需对该值做任何标记：

```
// with "noImplicitAny": false in tsconfig.json, anys: any[]
const anys = [];
anys.push(1);
anys.push("oh no");
anys.push({ anything: "goes" });
```

而且你可以在任何地方使用 `any` 类型的表达式：

```
anys.map(anys[1]); // oh no, "oh no" is not a function
```

`any` 也具有传染性——如果你用 `any` 类型的表达式初始化一个变量，该变量也会具有 `any` 类型。

```
let sepsis = anys[0] + anys[1]; // this could mean anything
```

若要在 TypeScript 产生 `any` 时得到错误，请在 `tsconfig.json` 中使用 `"noImplicitAny": true` 或 `"strict": true`。

### 结构化类型

对于大多数函数式程序员来说，结构化类型是一个熟悉的概念，尽管 Haskell 和大多数 ML 并不是结构化类型的。它的基本形式相当简单：

```
// @strict: false
let o = { x: "hi", extra: 1 }; // ok
let o2: { x: string } = o; // ok
```

这里，对象字面量 `{ x: "hi", extra: 1 }` 具有与之匹配的字面量类型 `{ x: string, extra: number }`。该类型可赋值给 `{ x: string }`，因为它拥有所有必需的属性，且这些属性的类型是可赋值的。多出的属性并不妨碍赋值，它只是使其成为 `{ x: string }` 的子类型。

具名类型只是给类型起一个名字；就可赋值性而言，下面的类型别名 `One` 与接口类型 `Two` 没有区别。它们都有一个属性 `p: string`。（不过，在递归定义和类型参数方面，类型别名与接口的行为有所不同。）

```
type One = { p: string };
interface Two {
  p: string;
}
class Three {
  p = "Hello";
}
 
let x: One = { p: "hi" };
let two: Two = x;
two = new Three();
```

### 联合类型

在 TypeScript 中，联合类型是无标签的。换句话说，它们不像 Haskell 中的 `data` 那样是可辨识联合。不过，你通常可以使用内置标签或其他属性来区分联合中的类型。

```
function start(
  arg: string | string[] | (() => string) | { s: string }
): string {
  // this is super common in JavaScript
  if (typeof arg === "string") {
    return commonCase(arg);
  } else if (Array.isArray(arg)) {
    return arg.map(commonCase).join(",");
  } else if (typeof arg === "function") {
    return commonCase(arg());
  } else {
    return commonCase(arg.s);
  }
 
  function commonCase(s: string): string {
    // finally, just convert a string to another string
    return s;
  }
}
```

`string`、`Array` 和 `Function` 都有内置的类型谓词，很方便地把对象类型留给 `else` 分支。不过，也可能生成在运行时难以区分的联合。对于新代码，最好只构建可辨识联合。

以下类型具有内置谓词：

| 类型 | 谓词 |
| --- | --- |
| string | `typeof s === "string"` |
| number | `typeof n === "number"` |
| bigint | `typeof m === "bigint"` |
| boolean | `typeof b === "boolean"` |
| symbol | `typeof g === "symbol"` |
| undefined | `typeof undefined === "undefined"` |
| function | `typeof f === "function"` |
| array | `Array.isArray(a)` |
| object | `typeof o === "object"` |

注意，函数和数组在运行时都是对象，但它们有各自的谓词。

#### 交叉类型

除联合类型外，TypeScript 还有交叉类型：

```
type Combined = { a: number } & { b: string };
type Conflicting = { a: number } & { a: string };
```

`Combined` 有两个属性 `a` 和 `b`，就像它们被写成一个对象字面量类型一样。在发生冲突时，交叉和联合会递归处理，因此 `Conflicting.a: number & string`。

### 单元类型

单元类型是原始类型的子类型，只包含一个确切的原始值。例如，字符串 `"foo"` 的类型就是 `"foo"`。由于 JavaScript 没有内置枚举，通常会改用一组众所周知的字符串。字符串字面量类型的联合使 TypeScript 能够为这种模式提供类型：

```
declare function pad(s: string, n: number, direction: "left" | "right"): string;
pad("hi", 10, "left");
```

在需要时，编译器会*拓宽*单元类型——即转换为父类型——将其转为原始类型，例如把 `"foo"` 转成 `string`。这在使用可变性时会发生，可能会妨碍可变变量的某些用法：

```
let s = "right";
pad("hi", 10, s); // error: 'string' is not assignable to '"left" | "right"'
```

错误是这样产生的：

* `"right": "right"`
* `s: string`，因为 `"right"` 在赋值给可变变量时会拓宽为 `string`。
* `string` 不可赋值给 `"left" | "right"`

你可以给 `s` 加上类型注解来解决这个问题，但这又会阻止把不是 `"left" | "right"` 类型的变量赋值给 `s`。

```
let s: "left" | "right" = "right";
pad("hi", 10, s);
```

## 与 Haskell 相似的概念

### 上下文类型

TypeScript 在一些显而易见的地方可以推断类型，例如变量声明：

```
let s = "I'm a string!";
```

但如果你曾使用其他 C 语法的语言，可能不会想到它还会在其他一些地方推断类型：

```
declare function map<T, U>(f: (t: T) => U, ts: T[]): U[];
let sns = map((n) => n.toString(), [1, 2, 3]);
```

这里，尽管 `T` 和 `U` 在调用之前尚未被推断，本例中的 `n: number` 依然被推断出来了。实际上，在利用 `[1,2,3]` 推断出 `T=number` 之后，`n => n.toString()` 的返回类型又被用来推断 `U=string`，从而使 `sns` 具有 `string[]` 类型。

注意，推断可以以任意顺序进行，但智能感知（intellisense）只能从左到右工作，因此 TypeScript 倾向于把数组参数放在 `map` 声明的前面：

```
declare function map<T, U>(ts: T[], f: (t: T) => U): U[];
```

上下文类型也会递归地作用于对象字面量，以及那些本会被推断为 `string` 或 `number` 的单元类型。它还能从上下文中推断返回类型：

```
declare function run<T>(thunk: (t: T) => void): T;
let i: { inference: string } = run((o) => {
  o.inference = "INSERT STATE HERE";
});
```

`o` 的类型被确定为 `{ inference: string }`，原因是

1. 声明的初始化器由声明的类型提供上下文类型：`{ inference: string }`。
2. 调用的返回类型在推断时使用上下文类型，因此编译器推断出 `T={ inference: string }`。
3. 箭头函数使用上下文类型来为其参数提供类型，因此编译器给出 `o: { inference: string }`。

而且它是在你输入的过程中完成的，因此当你输入 `o.` 之后，就会得到属性 `inference` 的补全，以及在真实程序中你会拥有的其他任何属性。总的来说，这一特性会让 TypeScript 的推断看起来有点像一个统一的类型推断引擎，但它并不是。

### 类型别名

类型别名只是别名，就像 Haskell 中的 `type` 一样。编译器会尝试在源代码中任何使用过别名名称的地方沿用该名称，但并不总能成功。

```
type Size = [number, number];
let x: Size = [101.1, 999.9];
```

与 `newtype` 最接近的对应物是*带标签的交叉类型*：

```
type FString = string & { __compileTimeOnly: any };
```

`FString` 与普通字符串完全一样，只是编译器认为它有一个名为 `__compileTimeOnly` 的属性，而该属性实际上并不存在。这意味着 `FString` 仍然可以赋值给 `string`，但反过来不行。

### 可辨识联合

与 `data` 最接近的对应物是带有辨识属性的类型联合，在 TypeScript 中通常称为可辨识联合：

```
type Shape =
  | { kind: "circle"; radius: number }
  | { kind: "square"; x: number }
  | { kind: "triangle"; x: number; y: number };
```

与 Haskell 不同，标签（即辨识属性）只是每个对象类型中的一个属性。每个变体都有一个相同的属性，但具有不同的单元类型。这仍然是一个普通的联合类型；开头的 `|` 是联合类型语法中的可选部分。你可以用普通的 JavaScript 代码来区分联合的成员：

```
type Shape =
  | { kind: "circle"; radius: number }
  | { kind: "square"; x: number }
  | { kind: "triangle"; x: number; y: number };
 
function area(s: Shape) {
  if (s.kind === "circle") {
    return Math.PI * s.radius * s.radius;
  } else if (s.kind === "square") {
    return s.x * s.x;
  } else {
    return (s.x * s.y) / 2;
  }
}
```

注意，`area` 的返回类型被推断为 `number`，因为 TypeScript 知道这个函数是完全的（total）。如果某个变体没有被覆盖，`area` 的返回类型将变成 `number | undefined`。

此外，与 Haskell 不同，公共属性会出现在任意联合中，因此你可以有效地对联合的多个成员进行区分：

```
function height(s: Shape) {
  if (s.kind === "circle") {
    return 2 * s.radius;
  } else {
    // s.kind: "square" | "triangle"
    return s.x;
  }
}
```

### 类型参数

与大多数 C 系语言一样，TypeScript 要求声明类型参数：

```
function liftArray<T>(t: T): Array<T> {
  return [t];
}
```

对大小写没有要求，但类型参数习惯上用单个大写字母。类型参数也可以被约束到某个类型，其行为有点像类型类约束：

```
function firstish<T extends { length: number }>(t1: T, t2: T): T {
  return t1.length > t2.length ? t1 : t2;
}
```

TypeScript 通常可以根据参数的类型从调用中推断出类型实参，因此一般不需要显式写出类型实参。

由于 TypeScript 是结构化类型的，它对类型参数的需求不像名义系统那么多。具体来说，让一个函数具有多态性并不需要类型参数。类型参数只应该用于*传播*类型信息，例如约束多个参数具有相同的类型：

```
function length<T extends ArrayLike<unknown>>(t: T): number {}

function length(t: ArrayLike<unknown>): number {}
```

在第一个 `length` 中，T 是不必要的；注意它只被引用了一次，因此并没有被用来约束返回值或其他参数的类型。

#### 高阶类型

TypeScript 没有高阶类型（higher-kinded types），因此下面写法不合法：

```
function length<T extends ArrayLike<unknown>, U>(m: T<U>) {}
```

#### 无点编程

无点编程（point-free programming）——大量使用柯里化和函数组合——在 JavaScript 中是可行的，但可能很冗长。在 TypeScript 中，类型推断对无点程序常常失效，因此你最终会去指定类型参数，而不是值参数。结果非常冗长，以至于通常最好避免无点编程。

### 模块系统

JavaScript 的现代模块语法有点像 Haskell 的，区别在于任何含有 `import` 或 `export` 的文件都会隐式成为一个模块：

```
import { value, Type } from "npm-package";
import { other, Types } from "./local-package";
import * as prefix from "../lib/third-package";
```

你也可以导入 commonjs 模块——即用 node.js 的模块系统编写的模块：

```
import f = require("single-function-package");
```

你可以用导出列表来导出：

```
export { f };

function f() {
  return g();
}
function g() {} // g is not exported
```

或者通过逐个标记每个导出项：

```
export function f() { return g() }
function g() { }
```

后一种风格更常见，但两种都允许，甚至可以在同一个文件中混用。

### `readonly` 与 `const`

在 JavaScript 中，可变性是默认行为，尽管它允许用 `const` 声明变量，表示*引用*是不可变的。但被引用对象仍然是可变的：

```
const a = [1, 2, 3];
a.push(102); // ):
a[0] = 101; // D:
```

TypeScript 另外还为属性提供了 `readonly` 修饰符。

```
interface Rx {
  readonly x: number;
}
let rx: Rx = { x: 1 };
rx.x = 12; // error
```

它还自带一个映射类型 `Readonly<T>`，可以把所有属性都变成 `readonly`：

```
interface X {
  x: number;
}
let rx: Readonly<X> = { x: 1 };
rx.x = 12; // error
```

此外，它还有一个专门的 `ReadonlyArray<T>` 类型，会移除会产生副作用的方法，并阻止对数组索引的写入，同时为该类型提供了特殊语法：

```
let a: ReadonlyArray<number> = [1, 2, 3];
let b: readonly number[] = [1, 2, 3];
a.push(102); // error
b[0] = 101; // error
```

你还可以使用 const 断言（const-assertion），它作用于数组和对象字面量：

```
let a = [1, 2, 3] as const;
a.push(102); // error
a[0] = 101; // error
```

不过，这些选项都不是默认设置，因此在 TypeScript 代码中并没有被一致地使用。

### 下一步

本文档是对日常代码中会用到的语法和类型的高层次概览。从这里开始，你应该：

* 阅读完整的手册（[从头到尾](intro.md)）
* 浏览 [Playground 示例](https://www.typescriptlang.org/play#show-examples)

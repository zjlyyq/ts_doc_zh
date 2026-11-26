---
title: "枚举"
source: https://www.typescriptlang.org/docs/handbook/enums.html
translated: true
---

枚举是 TypeScript 为数不多的、并非对 JavaScript 进行类型层面扩展的特性之一。

枚举允许开发者定义一组命名常量。使用枚举可以让记录意图或创建一组各不相同的情形变得更容易。TypeScript 同时提供数字枚举和字符串枚举。

## 数字枚举

我们首先从数字枚举开始，如果你来自其他语言，可能对它更熟悉。可以使用 `enum` 关键字定义一个枚举。

```
enum Direction {
  Up = 1,
  Down,
  Left,
  Right,
}
```

上面我们有一个数字枚举，其中 `Up` 被初始化为 `1`。其后所有成员都会从这个值开始自动递增。换句话说，`Direction.Up` 的值是 `1`，`Down` 是 `2`，`Left` 是 `3`，`Right` 是 `4`。

如果愿意，我们完全可以省掉初始化器：

```
enum Direction {
  Up,
  Down,
  Left,
  Right,
}
```

这里，`Up` 的值是 `0`，`Down` 是 `1`，以此类推。这种自动递增的行为适用于这样的场景：我们并不关心成员的值本身，但关心同一枚举中每个值与其他值互不相同。

使用枚举很简单：只需像访问枚举本身的属性一样访问任何成员，并用枚举名称来声明类型：

```
enum UserResponse {
  No = 0,
  Yes = 1,
}
 
function respond(recipient: string, message: UserResponse): void {
  // ...
}
 
respond("Princess Caroline", UserResponse.Yes);
```

数字枚举可以混用[计算成员和常量成员（见下文）](#computed-and-constant-members)。简而言之，没有初始化器的枚举成员要么必须放在最前面，要么必须跟在使用数字常量或其他常量枚举成员初始化的数字枚举成员之后。换句话说，下面这种写法是不允许的：

```
enum E {
  A = getSomeValue(),
  B,
}
```

## 字符串枚举

字符串枚举的概念类似，但如下所述，存在一些微妙的[运行时差异](#enums-at-runtime)。在字符串枚举中，每个成员都必须用字符串字面量或另一个字符串枚举成员进行常量初始化。

```
enum Direction {
  Up = "UP",
  Down = "DOWN",
  Left = "LEFT",
  Right = "RIGHT",
}
```

虽然字符串枚举没有自动递增的行为，但它的优点在于能很好地"序列化"。换句话说，如果你在调试时不得不读取数字枚举的运行时值，这个值通常是不透明的——它本身不传达任何有用的含义（尽管[反向映射](#reverse-mappings)通常能帮上忙）。字符串枚举让你在代码运行时给出一个有意义且可读的值，而不依赖于枚举成员本身的名称。

## 异构枚举

从技术上讲，枚举可以混合字符串成员和数字成员，但很难说清楚你为什么会想要这么做：

```
enum BooleanLikeHeterogeneousEnum {
  No = 0,
  Yes = "YES",
}
```

除非你确实想以一种巧妙的方式利用 JavaScript 的运行时行为，否则建议不要这么做。

## 计算成员和常量成员

每个枚举成员都有一个与之关联的值，这个值可以是*常量*或*计算值*。在以下情况下，枚举成员被视为常量：

* 它是枚举中的第一个成员且没有初始化器，这种情况下它会被赋予值 `0`：

  ```
  // E.X is constant:
  enum E {
    X,
  }
  ```
* 它没有初始化器，且前一个枚举成员是*数字*常量。在这种情况下，当前枚举成员的值将是前一个枚举成员的值加一。

  ```
  // All enum members in 'E1' and 'E2' are constant.
   
  enum E1 {
    X,
    Y,
    Z,
  }
   
  enum E2 {
    A = 1,
    B,
    C,
  }
  ```
* 该成员使用常量枚举表达式进行初始化。常量枚举表达式是 TypeScript 表达式的一个子集，可以在编译时完全求值。满足以下条件的表达式是常量枚举表达式：

  1. 字面量枚举表达式（基本上是字符串字面量或数字字面量）
  2. 对先前定义的常量枚举成员的引用（可以来自不同的枚举）
  3. 带括号的常量枚举表达式
  4. 应用于常量枚举表达式的 `+`、`-`、`~` 一元运算符之一
  5. 以常量枚举表达式作为操作数的 `+`、`-`、`*`、`/`、`%`、`<<`、`>>`、`>>>`、`&`、`|`、`^` 二元运算符

  常量枚举表达式求值为 `NaN` 或 `Infinity` 是编译时错误。

在所有其他情况下，枚举成员被视为计算成员。

```
enum FileAccess {
  // constant members
  None,
  Read = 1 << 1,
  Write = 1 << 2,
  ReadWrite = Read | Write,
  // computed member
  G = "123".length,
}
```

## 联合枚举与枚举成员类型

常量枚举成员中有一个特殊的子集，它们不是计算出来的：字面量枚举成员。字面量枚举成员是指没有初始化值的常量枚举成员，或者其值被初始化为：

* 任意字符串字面量（例如 `"foo"`、`"bar"`、`"baz"`）
* 任意数字字面量（例如 `1`、`100`）
* 应用于任意数字字面量的一元负号（例如 `-1`、`-100`）

当枚举中的所有成员都具有字面量枚举值时，一些特殊的语义就会发挥作用。

首先是枚举成员本身也变成了类型！例如，我们可以说某些属性*只能*具有某个枚举成员的值：

```
enum ShapeKind {
  Circle,
  Square,
}
 
interface Circle {
  kind: ShapeKind.Circle;
  radius: number;
}
 
interface Square {
  kind: ShapeKind.Square;
  sideLength: number;
}
 
let c: Circle = {
  kind: ShapeKind.Square,
  radius: 100,
};
```

另一个变化是，枚举类型本身实际上变成了每个枚举成员组成的*联合*。有了联合枚举，类型系统能够利用它知道枚举中存在的确切值集合这一事实。因此，TypeScript 可以捕获我们可能错误比较值的 bug。例如：

```
enum E {
  Foo,
  Bar,
}
 
function f(x: E) {
  if (x !== E.Foo || x !== E.Bar) {
    //
  }
}
```

在那个例子中，我们首先检查 `x` 是否*不是* `E.Foo`。如果这个检查成功，那么我们的 `||` 会短路，`if` 的主体就会执行。然而，如果检查没有成功，那么 `x` *只能*是 `E.Foo`，所以再检查它是否*不*等于 `E.Bar` 是没有意义的。

## 运行时的枚举

枚举是在运行时真实存在的对象。例如，下面的枚举

```
enum E {
  X,
  Y,
  Z,
}
```

实际上可以传递给函数

```
enum E {
  X,
  Y,
  Z,
}
 
function f(obj: { X: number }) {
  return obj.X;
}
 
// Works, since 'E' has a property named 'X' which is a number.
f(E);
```

## 编译时的枚举

尽管枚举是在运行时真实存在的对象，但 `keyof` 关键字的工作方式与你可能对普通对象的预期不同。应该使用 `keyof typeof` 来获得一个类型，它以字符串形式表示所有枚举键。

```
enum LogLevel {
  ERROR,
  WARN,
  INFO,
  DEBUG,
}
 
/**
 * This is equivalent to:
 * type LogLevelStrings = 'ERROR' | 'WARN' | 'INFO' | 'DEBUG';
 */
type LogLevelStrings = keyof typeof LogLevel;
 
function printImportant(key: LogLevelStrings, message: string) {
  const num = LogLevel[key];
  if (num <= LogLevel.WARN) {
    console.log("Log level key is:", key);
    console.log("Log level value is:", num);
    console.log("Log level message is:", message);
  }
}
printImportant("ERROR", "This is a message");
```

### 反向映射

除了创建一个以成员名作为属性名的对象之外，数字枚举成员还会获得从枚举值到枚举名的*反向映射*。例如，在这个例子中：

```
enum Enum {
  A,
}
 
let a = Enum.A;
let nameOfA = Enum[a]; // "A"
```

TypeScript 会把它编译为以下 JavaScript：

```
"use strict";
var Enum;
(function (Enum) {
    Enum[Enum["A"] = 0] = "A";
})(Enum || (Enum = {}));
let a = Enum.A;
let nameOfA = Enum[a]; // "A"
 
```

在这段生成的代码中，枚举被编译成一个对象，它同时存储正向（`name` -> `value`）和反向（`value` -> `name`）映射。对其他枚举成员的引用总是以属性访问的形式生成，绝不会被内联。

请记住，字符串枚举成员*根本不会*生成反向映射。

### `const` 枚举

在大多数情况下，枚举是一个完全有效的解决方案。但有时要求会更严格。为了避免付出额外生成代码以及在访问枚举值时额外间接寻址的代价，可以使用 `const` 枚举。常量枚举通过在我们枚举上使用 `const` 修饰符来定义：

```
const enum Enum {
  A = 1,
  B = A * 2,
}
```

常量枚举只能使用常量枚举表达式，并且与普通枚举不同，它们在编译期间会被完全移除。常量枚举成员会在使用处内联。这是可能的，因为常量枚举不能有计算成员。

```
const enum Direction {
  Up,
  Down,
  Left,
  Right,
}
 
let directions = [
  Direction.Up,
  Direction.Down,
  Direction.Left,
  Direction.Right,
];
```

在生成的代码中会变成

```
"use strict";
let directions = [
    0 /* Direction.Up */,
    1 /* Direction.Down */,
    2 /* Direction.Left */,
    3 /* Direction.Right */,
];
 
```

#### 常量枚举的陷阱

内联枚举值起初看起来很简单，但会带来一些微妙的影响。这些陷阱仅与*环境*常量枚举（基本上是 `.d.ts` 文件中的常量枚举）以及在项目之间共享它们有关，但如果你发布或消费 `.d.ts` 文件，这些陷阱很可能适用于你，因为 `tsc --declaration` 会把 `.ts` 文件转换为 `.d.ts` 文件。

1. 出于 [`isolatedModules` 文档](https://www.typescriptlang.org/tsconfig#references-to-const-enum-members)中列出的原因，该模式与环境常量枚举从根本上不兼容。这意味着如果你发布环境常量枚举，下游消费者将无法同时使用 [`isolatedModules`](https://www.typescriptlang.org/tsconfig#isolatedModules) 和那些枚举值。
2. 你很容易在编译时内联某个依赖项 A 版本的值，却在运行时导入 B 版本。如果你不够小心，A 版本和 B 版本的枚举可能有不同的值，从而导致[令人惊讶的 bug](https://github.com/microsoft/TypeScript/issues/5219#issue-110947903)，比如执行了 `if` 语句的错误分支。这些 bug 尤其有害，因为自动化测试通常是在项目构建的同时、使用相同依赖版本运行的，这会完全漏掉这些 bug。
3. [`importsNotUsedAsValues: "preserve"`](https://www.typescriptlang.org/tsconfig#importsNotUsedAsValues) 不会为用作值的常量枚举省略 import，但环境常量枚举并不保证运行时 `.js` 文件存在。无法解析的 import 会在运行时导致错误。通常明确省略 import 的方法——[仅类型导入](modules/reference.md#type-only-imports-and-exports)——目前[不允许常量枚举值](https://github.com/microsoft/TypeScript/issues/40344)。

以下是避免这些陷阱的两种方法：

1. 完全不要使用常量枚举。你可以借助 linter 轻松地[禁用常量枚举](https://typescript-eslint.io/linting/troubleshooting#how-can-i-ban-specific-language-feature)。显然，这避免了常量枚举的任何问题，但也阻止了你的项目内联自己的枚举。与内联来自其他项目的枚举不同，内联项目自己的枚举没有问题，而且有性能上的意义。
2. 通过借助 [`preserveConstEnums`](https://www.typescriptlang.org/tsconfig#preserveConstEnums) 去除 const 特性，从而不发布环境常量枚举。这是 [TypeScript 项目本身](https://github.com/microsoft/TypeScript/pull/5422)内部采用的方法。[`preserveConstEnums`](https://www.typescriptlang.org/tsconfig#preserveConstEnums) 为常量枚举生成与普通枚举相同的 JavaScript。然后你可以在[构建步骤](https://github.com/microsoft/TypeScript/blob/1a981d1df1810c868a66b3828497f049a944951c/Gulpfile.js#L144)中安全地从 `.d.ts` 文件中去掉 `const` 修饰符。

   这样，下游消费者就不会内联你项目中的枚举，从而避免上述陷阱，但与完全禁用常量枚举不同，项目仍然可以内联自己的枚举。

## 环境枚举

环境枚举用于描述已经存在的枚举类型的形状。

```
declare enum Enum {
  A = 1,
  B,
  C = 2,
}
```

环境枚举与非环境枚举之间的一个重要区别在于：在普通枚举中，没有初始化器的成员，如果其前一个枚举成员被视为常量，那么它也会被视为常量。相比之下，没有初始化器的环境（且非常量）枚举成员*总是*被视为计算成员。

## 对象与枚举

在现代 TypeScript 中，当一个带有 `as const` 的对象就足够时，你可能不需要枚举：

```
const enum EDirection {
  Up,
  Down,
  Left,
  Right,
}
 
const ODirection = {
  Up: 0,
  Down: 1,
  Left: 2,
  Right: 3,
} as const;
 
EDirection.Up;
 
ODirection.Up;
 
// Using the enum as a parameter
function walk(dir: EDirection) {}
 
// It requires an extra line to pull out the values
type Direction = typeof ODirection[keyof typeof ODirection];
function run(dir: Direction) {}
 
walk(EDirection.Left);
run(ODirection.Right);
```

支持这种格式而非 TypeScript `enum` 的最大理由是，它使你的代码库与 JavaScript 的现状保持一致，并且[如果/当](https://github.com/rbuckton/proposal-enum)枚举被加入 JavaScript 时，你就可以改用新增的语法。

---
title: "深入探究"
source: https://www.typescriptlang.org/docs/handbook/declaration-files/deep-dive.html
translated: true
---

## 声明文件理论：深入探究

组织模块以获得你想要的精确 API 形状可能并非易事。
例如，我们可能想要一个模块，它既可以在带 `new` 也可以在不带 `new` 的情况下调用，从而产生不同的类型，
它分层暴露了多种具名类型，
并且模块对象本身还带有一些属性。

读完本指南，你将掌握编写复杂声明文件的工具，从而暴露出友好的 API 界面。
本指南聚焦于模块（或 UMD）库，因为这类库的可选项更加多样。

## 关键概念

理解了 TypeScript 工作方式的一些关键概念，你就能完全明白如何构造出任意形状的声明。

### 类型

如果你正在阅读本指南，大概已经大致知道 TypeScript 中的类型是什么。
不过更明确地说，一个*类型*可由以下内容引入：

* 类型别名声明（`type sn = number | string;`）
* 接口声明（`interface I { x: number[]; }`）
* 类声明（`class C { }`）
* 枚举声明（`enum E { A, B, C }`）
* 指向某个类型的 `import` 声明

以上每一种声明形式都会创建一个新的类型名称。

### 值

和类型一样，你大概已经理解什么是值。
值是运行时中可以在表达式里引用的名称。
例如 `let x = 5;` 就创建了一个名为 `x` 的值。

同样，明确地说，以下内容会创建值：

* `let`、`const` 和 `var` 声明
* 包含值的 `namespace` 或 `module` 声明
* `enum` 声明
* `class` 声明
* 指向某个值的 `import` 声明
* `function` 声明

### 命名空间

类型可以存在于*命名空间*中。
例如，如果有声明 `let x: A.B.C`，
我们就说类型 `C` 来自 `A.B` 命名空间。

这一区别微妙而重要——在这里，`A.B` 并不一定是一个类型或值。

## 简单组合：一个名称，多种含义

给定一个名称 `A`，我们可能会发现 `A` 最多有三种不同的含义：类型、值或命名空间。
这个名称如何解释，取决于它被使用的上下文。
例如，在声明 `let m: A.A = A;` 中，
`A` 先被当作命名空间使用，然后当作类型名，最后当作值。
这些含义最终可能指向完全不同的声明！

这可能看起来令人困惑，但只要不过度重载，它其实非常方便。
我们来看一看这种组合行为中一些有用的方面。

### 内置组合

细心的读者会注意到，例如 `class` 同时出现在*类型*和*值*两个列表中。
声明 `class C { }` 会创建两样东西：
一个*类型* `C`，指向该类的实例形状；
以及一个*值* `C`，指向该类的构造函数。
枚举声明的行为与此类似。

### 用户自定义组合

假设我们编写了一个模块文件 `foo.d.ts`：

```
export var SomeVar: { a: SomeType };
export interface SomeType {
  count: number;
}
```

然后这样使用它：

```
import * as foo from "./foo";
let x: foo.SomeType = foo.SomeVar.a;
console.log(x.count);
```

这样做已经足够好用，但我们可以设想 `SomeType` 和 `SomeVar` 关系非常紧密，
以至于你希望它们拥有相同的名字。
我们可以利用组合，把这两个不同的对象（值和类型）以同一个名字 `Bar` 呈现出来：

```
export var Bar: { a: Bar };
export interface Bar {
  count: number;
}
```

这为在使用方代码中进行解构提供了很好的机会：

```
import { Bar } from "./foo";
let x: Bar = Bar.a;
console.log(x.count);
```

同样，这里我们把 `Bar` 同时用作类型和值。
注意，我们并不必把 `Bar` 值声明为 `Bar` 类型——它们是相互独立的。

## 高级组合

某些声明可以跨多个声明进行组合。
例如，`class C { }` 和 `interface C { }` 可以共存，并共同为 `C` 类型贡献属性。

只要不产生冲突，这就是合法的。
一条通用的经验法则是：值总是与同名的其他值冲突，除非它们被声明为 `namespace`；
如果用类型别名声明（`type s = string`）来声明类型，那么类型之间会冲突；
而命名空间之间永远不会冲突。

我们来看看它的用法。

### 使用 `interface` 添加成员

我们可以用另一个 `interface` 声明为某个 `interface` 添加额外的成员：

```
interface Foo {
  x: number;
}
// ... elsewhere ...
interface Foo {
  y: number;
}
let a: Foo = ...;
console.log(a.x + a.y); // OK
```

这对类同样适用：

```
class Foo {
  x: number;
}
// ... elsewhere ...
interface Foo {
  y: number;
}
let a: Foo = ...;
console.log(a.x + a.y); // OK
```

注意，我们不能用接口向类型别名（`type s = string;`）添加成员。

### 使用 `namespace` 添加成员

`namespace` 声明可用于以任何不产生冲突的方式添加新的类型、值和命名空间。

例如，我们可以为类添加一个静态成员：

```
class C {}
// ... elsewhere ...
namespace C {
  export let x: number;
}
let y = C.x; // OK
```

注意，在这个例子中，我们给 `C` 的*静态*一侧（它的构造函数）添加了一个值。
这是因为我们添加的是一个*值*，而所有值的容器就是另一个值
（类型由命名空间容纳，命名空间由其他命名空间容纳）。

我们也可以为一个类添加一个带命名空间的类型：

```
class C {}
// ... elsewhere ...
namespace C {
  export interface D {}
}
let y: C.D; // OK
```

在这个例子中，直到我们为它编写 `namespace` 声明之前，并不存在命名空间 `C`。
作为命名空间的含义 `C`，与类所创建的 `C` 的值含义或类型含义并不冲突。

最后，我们可以用 `namespace` 声明执行多种不同的合并。
这个例子并不特别贴近实际，但展示了各种有趣的行为：

```
namespace X {
  export interface Y {}
  export class Z {}
}

// ... elsewhere ...
namespace X {
  export var Y: number;
  export namespace Z {
    export class C {}
  }
}
type X = string;
```

在这个例子中，第一个代码块创建了以下名称含义：

* 一个值 `X`（因为 `namespace` 声明中包含一个值 `Z`）
* 一个命名空间 `X`（因为 `namespace` 声明中包含一个类型 `Y`）
* `X` 命名空间中的一个类型 `Y`
* `X` 命名空间中的一个类型 `Z`（类的实例形状）
* 一个值 `Z`，它是 `X` 值的一个属性（类的构造函数）

第二个代码块创建了以下名称含义：

* 一个值 `Y`（类型为 `number`），它是 `X` 值的一个属性
* 一个命名空间 `Z`
* 一个值 `Z`，它是 `X` 值的一个属性
* `X.Z` 命名空间中的一个类型 `C`
* 一个值 `C`，它是 `X.Z` 值的一个属性
* 一个类型 `X`

---
title: "声明合并"
source: https://www.typescriptlang.org/docs/handbook/declaration-merging.html
translated: true
---

## 简介

TypeScript 中一些独特的概念在类型层面描述了 JavaScript 对象的形状。
其中尤其能体现 TypeScript 独特性的一个例子就是"声明合并"的概念。
理解这个概念将让你在处理现有 JavaScript 代码时占据优势。
它也为更高级的抽象概念打开了大门。

就本文而言，"声明合并"指的是编译器将两个使用相同名称声明的独立声明合并为一个单一的定义。
这个合并后的定义兼具两个原始声明的特性。
任意数量的声明都可以被合并；并不局限于只有两个声明。

## 基本概念

在 TypeScript 中，一个声明至少会在三组实体中的一组里创建实体：命名空间、类型或值。
创建命名空间的声明会创建一个命名空间，其中包含使用点号表示法访问的名称。
创建类型的声明正如其名：它们创建一个以所声明的形状可见、并绑定到给定名称的类型。
最后，创建值的声明会创建在生成的 JavaScript 中可见的值。

| 声明类型 | 命名空间 | 类型 | 值 |
| --- | --- | --- | --- |
| 命名空间 | X |  | X |
| 类 |  | X | X |
| 枚举 |  | X | X |
| 接口 |  | X |  |
| 类型别名 |  | X |  |
| 函数 |  |  | X |
| 变量 |  |  | X |

理解每个声明创建了什么，将帮助你理解在执行声明合并时哪些内容会被合并。

## 合并接口

最简单、也许也是最常见的声明合并类型是接口合并。
在最基础的层面上，合并会以机械的方式将两个声明的成员连接到一个同名的接口中。

```
interface Box {
  height: number;
  width: number;
}

interface Box {
  scale: number;
}

let box: Box = { height: 5, width: 6, scale: 10 };
```

接口中的非函数成员应当是唯一的。
如果它们不唯一，就必须具有相同的类型。
如果两个接口都声明了同名但类型不同的非函数成员，编译器就会报错。

对于函数成员，每个同名的函数成员都被视为描述同一个函数的一个重载。
同样值得注意的是，在接口 `A` 与后面的接口 `A` 合并的情况下，第二个接口的优先级高于第一个。

也就是说，在下面的例子中：

```
interface Cloner {
  clone(animal: Animal): Animal;
}

interface Cloner {
  clone(animal: Sheep): Sheep;
}

interface Cloner {
  clone(animal: Dog): Dog;
  clone(animal: Cat): Cat;
}
```

这三个接口将合并成一个单一的声明，如下所示：

```
interface Cloner {
  clone(animal: Dog): Dog;
  clone(animal: Cat): Cat;
  clone(animal: Sheep): Sheep;
  clone(animal: Animal): Animal;
}
```

注意，每组中的元素保持相同的顺序，但各组本身在合并时，后面的重载集排在前面。

这条规则的一个例外是特殊化签名。
如果一个签名的某个参数的类型是*单个*字符串字面量类型（例如不是字符串字面量的联合类型），那么它会被上浮到合并后重载列表的顶部。

例如，下面的接口会合并在一起：

```
interface Document {
  createElement(tagName: any): Element;
}
interface Document {
  createElement(tagName: "div"): HTMLDivElement;
  createElement(tagName: "span"): HTMLSpanElement;
}
interface Document {
  createElement(tagName: string): HTMLElement;
  createElement(tagName: "canvas"): HTMLCanvasElement;
}
```

合并后得到的 `Document` 声明如下：

```
interface Document {
  createElement(tagName: "canvas"): HTMLCanvasElement;
  createElement(tagName: "div"): HTMLDivElement;
  createElement(tagName: "span"): HTMLSpanElement;
  createElement(tagName: string): HTMLElement;
  createElement(tagName: any): Element;
}
```

## 合并命名空间

与接口类似，同名的命名空间也会合并它们的成员。
由于命名空间既创建了命名空间又创建了值，我们需要理解这两者是如何合并的。

要合并命名空间本身，来自每个命名空间中声明的导出接口的类型定义会被合并，形成一个内部含有合并后接口定义的单一命名空间。
要合并命名空间的值，在每个声明处，如果已经存在具有给定名称的命名空间，就会通过取现有命名空间并把第二个命名空间的导出成员添加到第一个命名空间中来进一步扩展它。

这个例子中 `Animals` 的声明合并：

```
namespace Animals {
  export class Zebra {}
}

namespace Animals {
  export interface Legged {
    numberOfLegs: number;
  }
  export class Dog {}
}
```

等价于：

```
namespace Animals {
  export interface Legged {
    numberOfLegs: number;
  }

  export class Zebra {}
  export class Dog {}
}
```

这种命名空间合并的模型是一个有用的起点，但我们还需要了解非导出成员会发生什么。
非导出成员只在原始（未合并的）命名空间中可见。这意味着合并之后，来自其他声明的合并成员无法看到非导出成员。

我们可以在这个例子中更清楚地看到这一点：

```
namespace Animal {
  let haveMuscles = true;

  export function animalsHaveMuscles() {
    return haveMuscles;
  }
}

namespace Animal {
  export function doAnimalsHaveMuscles() {
    return haveMuscles; // Error, because haveMuscles is not accessible here
  }
}
```

因为 `haveMuscles` 没有被导出，只有共享同一个未合并命名空间的 `animalsHaveMuscles` 函数才能看到这个符号。
`doAnimalsHaveMuscles` 函数即使属于合并后的 `Animal` 命名空间的一部分，也无法看到这个未导出的成员。

## 将命名空间与类、函数和枚举合并

命名空间足够灵活，还可以与其他类型的声明合并。
为此，命名空间声明必须位于它要合并的声明之后。合并后的声明兼具两种声明类型的属性。
TypeScript 利用这种能力来建模 JavaScript 以及其他编程语言中的一些模式。

### 将命名空间与类合并

这为用户提供了一种描述内部类的方式。

```
class Album {
  label: Album.AlbumLabel;
}
namespace Album {
  export class AlbumLabel {}
}
```

合并成员的可见性规则与[合并命名空间](https://www.typescriptlang.org/docs/handbook/declaration-merging.html#merging-namespaces)一节中描述的相同，因此我们必须导出 `AlbumLabel` 类，合并后的类才能看到它。
最终的结果是一个被管理在另一个类内部的类。
你还可以使用命名空间向现有类添加更多静态成员。

除了内部类的模式之外，你可能还熟悉 JavaScript 中这样一种做法：创建一个函数，然后通过给函数添加属性来进一步扩展它。
TypeScript 使用声明合并以类型安全的方式构建这样的定义。

```
function buildLabel(name: string): string {
  return buildLabel.prefix + name + buildLabel.suffix;
}

namespace buildLabel {
  export let suffix = "";
  export let prefix = "Hello, ";
}

console.log(buildLabel("Sam Smith"));
```

类似地，命名空间可以用于用静态成员扩展枚举：

```
enum Color {
  red = 1,
  green = 2,
  blue = 4,
}

namespace Color {
  export function mixColor(colorName: string) {
    if (colorName == "yellow") {
      return Color.red + Color.green;
    } else if (colorName == "white") {
      return Color.red + Color.green + Color.blue;
    } else if (colorName == "magenta") {
      return Color.red + Color.blue;
    } else if (colorName == "cyan") {
      return Color.green + Color.blue;
    }
  }
}
```

## 不允许的合并

并非所有合并都在 TypeScript 中被允许。
目前，类不能与其他类或变量合并。
有关模拟类合并的信息，请参阅 [TypeScript 中的混入](mixins.md)一节。

## 模块增强

虽然 JavaScript 模块不支持合并，但你可以通过导入现有对象然后更新它们来打补丁。
让我们看一个作为示例的 Observable：

```
// observable.ts
export class Observable<T> {
  // ... implementation left as an exercise for the reader ...
}

// map.ts
import { Observable } from "./observable";
Observable.prototype.map = function (f) {
  // ... another exercise for the reader
};
```

这在 TypeScript 中也能正常工作，但编译器并不知道 `Observable.prototype.map`。
你可以使用模块增强来告诉编译器这件事：

```
// observable.ts
export class Observable<T> {
  // ... implementation left as an exercise for the reader ...
}

// map.ts
import { Observable } from "./observable";
declare module "./observable" {
  interface Observable<T> {
    map<U>(f: (x: T) => U): Observable<U>;
  }
}
Observable.prototype.map = function (f) {
  // ... another exercise for the reader
};

// consumer.ts
import { Observable } from "./observable";
import "./map";
let o: Observable<number>;
o.map((x) => x.toFixed());
```

模块名称的解析方式与 `import`/`export` 中的模块说明符相同。
更多信息请参阅[模块](https://www.typescriptlang.org/docs/handbook/https:/www.typescriptlang.org/docs/handbook/modules.html)。
然后，增强中的声明会被合并，就像它们与原始声明在同一个文件中声明一样。

不过，有两个限制需要牢记：

1. 你不能在增强中声明新的顶层声明——只能给现有声明打补丁。
2. 默认导出也不能被增强，只有具名导出可以（因为你需要通过导出的名称来增强一个导出，而 `default` 是保留字——详情请参阅 [#14080](https://github.com/Microsoft/TypeScript/issues/14080)）

### 全局增强

你还可以从模块内部向全局作用域添加声明：

```
// observable.ts
export class Observable<T> {
  // ... still no implementation ...
}

declare global {
  interface Array<T> {
    toObservable(): Observable<T>;
  }
}

Array.prototype.toObservable = function () {
  // ...
};
```

全局增强与模块增强具有相同的行为和限制。

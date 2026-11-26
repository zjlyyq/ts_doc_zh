---
title: "命名空间"
source: https://www.typescriptlang.org/docs/handbook/namespaces.html
translated: true
---

> **关于术语的说明：**
> 需要注意的是，在 TypeScript 1.5 中，命名法发生了变化。
> “内部模块”现在称为“命名空间”。
> “外部模块”现在简称为“模块”，以便与 [ECMAScript 2015](https://www.ecma-international.org/ecma-262/6.0/) 的术语保持一致（即 `module X {` 等同于现在更推荐的 `namespace X {`）。

本文概述了在 TypeScript 中使用命名空间（以前称为“内部模块”）组织代码的各种方式。
正如我们在术语说明中提到的，“内部模块”现在称为“命名空间”。
此外，过去在声明内部模块时使用 `module` 关键字的地方，现在可以且应该使用 `namespace` 关键字。
这可以避免用名称相近的术语让新用户感到困惑。

## 第一步

让我们从本文将贯穿使用的示例程序开始。
我们编写了一小组简单的字符串验证器，就像你可能会写的用来检查网页表单中用户输入、或检查外部提供的数据文件格式的那种。

## 单个文件中的验证器

```
interface StringValidator {
  isAcceptable(s: string): boolean;
}

let lettersRegexp = /^[A-Za-z]+$/;
let numberRegexp = /^[0-9]+$/;

class LettersOnlyValidator implements StringValidator {
  isAcceptable(s: string) {
    return lettersRegexp.test(s);
  }
}

class ZipCodeValidator implements StringValidator {
  isAcceptable(s: string) {
    return s.length === 5 && numberRegexp.test(s);
  }
}

// Some samples to try
let strings = ["Hello", "98052", "101"];

// Validators to use
let validators: { [s: string]: StringValidator } = {};
validators["ZIP code"] = new ZipCodeValidator();
validators["Letters only"] = new LettersOnlyValidator();

// Show whether each string passed each validator
for (let s of strings) {
  for (let name in validators) {
    let isMatch = validators[name].isAcceptable(s);
    console.log(`'${s}' ${isMatch ? "matches" : "does not match"} '${name}'.`);
  }
}
```

## 命名空间化

随着我们添加更多验证器，我们会需要某种组织方案，以便跟踪我们的类型，而不必担心与其他对象发生名称冲突。
与其把大量不同的名称放到全局命名空间中，不如把我们的对象包装到一个命名空间里。

在这个示例中，我们将把所有与验证器相关的实体移到一个名为 `Validation` 的命名空间中。
因为我们希望这里的接口和类在命名空间外部可见，所以给它们加上 `export` 前缀。
相反，变量 `lettersRegexp` 和 `numberRegexp` 属于实现细节，因此不导出，命名空间外部的代码看不到它们。
在文件底部的测试代码中，现在需要在命名空间外使用类型时限定其名称，例如 `Validation.LettersOnlyValidator`。

## 带命名空间的验证器

```
namespace Validation {
  export interface StringValidator {
    isAcceptable(s: string): boolean;
  }

  const lettersRegexp = /^[A-Za-z]+$/;
  const numberRegexp = /^[0-9]+$/;

  export class LettersOnlyValidator implements StringValidator {
    isAcceptable(s: string) {
      return lettersRegexp.test(s);
    }
  }

  export class ZipCodeValidator implements StringValidator {
    isAcceptable(s: string) {
      return s.length === 5 && numberRegexp.test(s);
    }
  }
}

// Some samples to try
let strings = ["Hello", "98052", "101"];

// Validators to use
let validators: { [s: string]: Validation.StringValidator } = {};
validators["ZIP code"] = new Validation.ZipCodeValidator();
validators["Letters only"] = new Validation.LettersOnlyValidator();

// Show whether each string passed each validator
for (let s of strings) {
  for (let name in validators) {
    console.log(
      `"${s}" - ${
        validators[name].isAcceptable(s) ? "matches" : "does not match"
      } ${name}`
    );
  }
}
```

## 拆分到多个文件

随着应用程序变大，我们会希望把代码拆分到多个文件中，以便更容易维护。

## 多文件命名空间

这里，我们将把 `Validation` 命名空间拆分到多个文件中。
即使文件是分开的，它们各自都可以贡献到同一个命名空间，并且可以像定义在一个地方一样使用。
因为文件之间有依赖关系，我们将添加引用标签，告诉编译器文件之间的关系。
我们的测试代码在其他方面保持不变。

### Validation.ts

```
namespace Validation {
  export interface StringValidator {
    isAcceptable(s: string): boolean;
  }
}
```

### LettersOnlyValidator.ts

```
/// <reference path="Validation.ts" />
namespace Validation {
  const lettersRegexp = /^[A-Za-z]+$/;
  export class LettersOnlyValidator implements StringValidator {
    isAcceptable(s: string) {
      return lettersRegexp.test(s);
    }
  }
}
```

### ZipCodeValidator.ts

```
/// <reference path="Validation.ts" />
namespace Validation {
  const numberRegexp = /^[0-9]+$/;
  export class ZipCodeValidator implements StringValidator {
    isAcceptable(s: string) {
      return s.length === 5 && numberRegexp.test(s);
    }
  }
}
```

### Test.ts

```
/// <reference path="Validation.ts" />
/// <reference path="LettersOnlyValidator.ts" />
/// <reference path="ZipCodeValidator.ts" />

// Some samples to try
let strings = ["Hello", "98052", "101"];

// Validators to use
let validators: { [s: string]: Validation.StringValidator } = {};
validators["ZIP code"] = new Validation.ZipCodeValidator();
validators["Letters only"] = new Validation.LettersOnlyValidator();

// Show whether each string passed each validator
for (let s of strings) {
  for (let name in validators) {
    console.log(
      `"${s}" - ${
        validators[name].isAcceptable(s) ? "matches" : "does not match"
      } ${name}`
    );
  }
}
```

一旦涉及多个文件，我们就需要确保所有编译后的代码都被加载。有两种做法。

首先，我们可以使用 [`outFile`](https://www.typescriptlang.org/tsconfig#outFile) 选项生成拼接后的输出，把所有输入文件编译成一个 JavaScript 输出文件：

```
tsc --outFile sample.js Test.ts
```

编译器会根据文件中存在的引用标签自动排序输出文件。你也可以逐个指定文件：

```
tsc --outFile sample.js Validation.ts LettersOnlyValidator.ts ZipCodeValidator.ts Test.ts
```

或者，我们可以使用逐文件编译（默认方式），为每个输入文件生成一个 JavaScript 文件。如果生成了多个 JS 文件，我们就需要在网页上使用 `<script>` 标签，以适当的顺序加载每个生成的文件，例如：

### MyTestPage.html（节选）

```
<script src="Validation.js" type="text/javascript" />
<script src="LettersOnlyValidator.js" type="text/javascript" />
<script src="ZipCodeValidator.js" type="text/javascript" />
<script src="Test.js" type="text/javascript" />
```

## 别名

另一种简化命名空间使用的方法是使用 `import q = x.y.z` 为常用对象创建更短的名称。
不要把它与用于加载模块的 `import x = require("name")` 语法混淆；这个语法只是为指定符号创建别名。
你可以对任何类型的标识符使用这类导入（通常称为别名），包括由模块导入创建的对象。

```
namespace Shapes {
  export namespace Polygons {
    export class Triangle {}
    export class Square {}
  }
}

import polygons = Shapes.Polygons;
let sq = new polygons.Square(); // Same as 'new Shapes.Polygons.Square()'
```

注意，我们没有使用 `require` 关键字；而是直接从要导入的符号的限定名称赋值。
这类似于使用 `var`，但也适用于被导入符号的类型和命名空间含义。
重要的是，对于值，`import` 是对原始符号的独立引用，因此修改带别名的 `var` 不会反映到原始变量中。

## 使用其他 JavaScript 库

要描述并非用 TypeScript 编写的库的结构，我们需要声明该库暴露的 API。
因为大多数 JavaScript 库只暴露少量顶层对象，命名空间是表示它们的好方式。

我们把不定义实现的声明称为“环境声明”（ambient）。
它们通常定义在 `.d.ts` 文件中。
如果你熟悉 C/C++，可以把它们看作 `.h` 文件。
让我们看几个例子。

## 环境命名空间

流行的库 D3 在一个名为 `d3` 的全局对象中定义其功能。
因为这个库是通过 `<script>` 标签（而不是模块加载器）加载的，它的声明使用命名空间来定义其结构。
为了让 TypeScript 编译器看到这个结构，我们使用环境命名空间声明。
例如，我们可以这样开始编写：

### D3.d.ts（简化节选）

```
declare namespace D3 {
  export interface Selectors {
    select: {
      (selector: string): Selection;
      (element: EventTarget): Selection;
    };
  }

  export interface Event {
    x: number;
    y: number;
  }

  export interface Base extends Selectors {
    event: Event;
  }
}

declare var d3: D3.Base;
```

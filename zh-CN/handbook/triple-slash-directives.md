---
title: "三斜线指令"
source: https://www.typescriptlang.org/docs/handbook/triple-slash-directives.html
translated: true
---

三斜线指令是包含单个 XML 标签的单行注释。
注释的内容被用作编译器指令。

三斜线指令**仅**在包含它的文件顶部有效。
三斜线指令之前只能有单行或多行注释，包括其他三斜线指令。
如果它们出现在语句或声明之后，就会被视为普通的单行注释，不具有任何特殊含义。

从 TypeScript 5.5 开始，编译器不再生成引用指令，并且*不会*把手工编写的三斜线指令生成到输出文件中，除非这些指令被标记为 [`preserve="true"`](#preservetrue)。

## `/// <reference path="..." />`

`/// <reference path="..." />` 指令是这一组指令中最常见的。
它用于声明文件之间的*依赖*关系。

三斜线引用指示编译器在编译过程中包含额外的文件。

在使用 [`out`](https://www.typescriptlang.org/tsconfig#out) 或 [`outFile`](https://www.typescriptlang.org/tsconfig#outFile) 时，它们还作为一种方法来安排输出顺序。
文件按照预处理之后输入的相同顺序被生成到输出文件位置。

### 预处理输入文件

编译器会对输入文件执行一遍预处理，以解析所有的三斜线引用指令。
在这个过程中，额外的文件会被加入编译。

这个过程从一组*根文件*开始；
这些是在命令行中指定的文件名，或者是 `tsconfig.json` 文件中 [`files`](https://www.typescriptlang.org/tsconfig#files) 列表里指定的文件名。
这些根文件按照它们被指定的顺序进行预处理。
在一个文件被加入列表之前，其中的所有三斜线引用都会被处理，并把目标文件包含进来。
三斜线引用以深度优先的方式解析，顺序与它们在文件中出现的顺序一致。

如果使用了相对路径，那么三斜线引用路径会相对于包含它的文件进行解析。

### 错误

引用一个不存在的文件是错误的。
一个文件对自己进行三斜线引用也是错误的。

### 使用 `--noResolve`

如果指定了编译器标志 [`noResolve`](https://www.typescriptlang.org/tsconfig#noResolve)，三斜线引用就会被忽略；它们既不会导致添加新文件，也不会改变所提供文件的顺序。

## `/// <reference types="..." />`

与 `/// <reference path="..." />` 指令用于声明*依赖*类似，`/// <reference types="..." />` 指令声明的是对一个包的依赖。

解析这些包名的过程，类似于在 `import` 语句中解析模块名的过程。
一种简单的理解方式是：三斜线引用类型指令就相当于对声明包的一次 `import`。

例如，在声明文件中包含 `/// <reference types="node" />`，就声明了这个文件使用了 `@types/node/index.d.ts` 中声明的名称；
因此，这个包需要与该声明文件一起被包含在编译中。

如果要在 `.ts` 文件中声明对某个 `@types` 包的依赖，请改用命令行或 `tsconfig.json` 中的 [`types`](https://www.typescriptlang.org/tsconfig#types)。
更多细节请参阅[在 `tsconfig.json` 文件中使用 `@types`、`typeRoots` 和 `types`](tsconfig-json.md#types-typeroots-and-types)。

## `/// <reference lib="..." />`

这条指令允许一个文件显式地包含现有的内置 *lib* 文件。

内置 *lib* 文件的引用方式与 *tsconfig.json* 中的 [`lib`](https://www.typescriptlang.org/tsconfig#lib) 编译器选项相同（例如使用 `lib="es2015"`，而不是 `lib="lib.es2015.d.ts"`，等等）。

对于那些依赖内置类型的声明文件作者，例如 DOM API 或像 `Symbol`、`Iterable` 这样的内置 JS 运行时构造器，推荐使用三斜线引用 lib 指令。过去，这些 .d.ts 文件不得不为这类类型添加前置/重复的声明。

例如，在编译的某个文件中添加 `/// <reference lib="es2017.string" />`，等同于使用 `--lib es2017.string` 进行编译。

```
/// <reference lib="es2017.string" />

"foo".padStart(4);
```

## `/// <reference no-default-lib="true"/>`

这条指令把一个文件标记为*默认库*。
你会在 `lib.d.ts` 及其各种变体的顶部看到这条注释。

这条指令指示编译器在编译时*不要*包含默认库（即 `lib.d.ts`）。
其效果类似于在命令行中传入 [`noLib`](https://www.typescriptlang.org/tsconfig#noLib)。

另请注意，当传入 [`skipDefaultLibCheck`](https://www.typescriptlang.org/tsconfig#skipDefaultLibCheck) 时，编译器只会跳过对带有 `/// <reference no-default-lib="true"/>` 的文件的检查。

## `/// <amd-module />`

默认情况下，AMD 模块是匿名生成的。
当其他工具处理生成的模块时，这可能会引发问题，比如打包工具（例如 `r.js`）。

`amd-module` 指令允许向编译器传入一个可选的模块名：

### amdModule.ts

```
/// <amd-module name="NamedModule"/>
export class C {}
```

这会使得在调用 AMD 的 `define` 时，把名称 `NamedModule` 赋给该模块：

### amdModule.js

```
define("NamedModule", ["require", "exports"], function (require, exports) {
  var C = (function () {
    function C() {}
    return C;
  })();
  exports.C = C;
});
```

## `/// <amd-dependency />`

> **注意**：这条指令已被弃用。请改用 `import "moduleName";` 语句。

`/// <amd-dependency path="x" />` 通知编译器，有一个非 TS 模块依赖需要被注入到所生成模块的 require 调用中。

`amd-dependency` 指令还可以有一个可选的 `name` 属性；这允许为某个 amd-dependency 传入可选名称：

```
/// <amd-dependency path="legacy/moduleA" name="moduleA"/>
declare var moduleA: MyType;
moduleA.callStuff();
```

生成的 JS 代码：

```
define(["require", "exports", "legacy/moduleA"], function (
  require,
  exports,
  moduleA
) {
  moduleA.callStuff();
});
```

## `preserve="true"`

三斜线指令可以被标记为 `preserve="true"`，以防止编译器把它们从输出中移除。

例如，这些会在输出中被擦除：

```
/// <reference path="..." />
/// <reference types="..." />
/// <reference lib="..." />
```

但这些会被保留：

```
/// <reference path="..." preserve="true" />
/// <reference types="..." preserve="true" />
/// <reference lib="..." preserve="true" />
```

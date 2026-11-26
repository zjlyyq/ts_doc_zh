---
title: "全局 .d.ts"
source: https://www.typescriptlang.org/docs/handbook/declaration-files/templates/global-d-ts.html
translated: true
---

## 全局库

*全局*库是指可以从全局作用域访问的库（即不需要使用任何形式的 `import`）。
许多库只是公开一个或多个全局变量供使用。
例如，如果你使用 [jQuery](https://jquery.com/)，只需引用 `$` 变量即可使用它：

```
$(() => {
  console.log("hello!");
});
```

你通常会在全局库的文档中看到关于如何在 HTML script 标签中使用该库的说明：

```
<script src="http://a.great.cdn.for/someLib.js"></script>
```

如今，大多数流行的、可全局访问的库实际上都是作为 UMD 库编写的（见下文）。
UMD 库的文档很难与全局库的文档区分开来。
在编写全局声明文件之前，请确保该库实际上不是 UMD 库。

## 从代码识别全局库

全局库的代码通常极其简单。
一个全局的 “Hello, world” 库可能长这样：

```
function createGreeting(s) {
  return "Hello, " + s;
}
```

或者这样：

```
window.createGreeting = function (s) {
  return "Hello, " + s;
};
```

在查看全局库的代码时，你通常会看到：

* 顶层的 `var` 语句或 `function` 声明
* 对 `window.someName` 的一次或多次赋值
* 假定存在 `document` 或 `window` 这类 DOM 原语

你*不会*看到：

* 对 `require` 或 `define` 这类模块加载器的检查或使用
* 形如 `var fs = require("fs");` 的 CommonJS/Node.js 风格导入
* 对 `define(...)` 的调用
* 描述如何 `require` 或导入该库的文档

## 全局库的示例

由于把一个全局库转换成 UMD 库通常很容易，如今仍然以全局风格编写的流行库很少。
不过，那些体积较小且需要 DOM（或*没有*任何依赖）的库可能仍然是全局库。

## 全局库模板

你可以在下面看到一个 DTS 示例：

```
// Type definitions for [~THE LIBRARY NAME~] [~OPTIONAL VERSION NUMBER~]
// Project: [~THE PROJECT NAME~]
// Definitions by: [~YOUR NAME~] <[~A URL FOR YOU~]>

/*~ If this library is callable (e.g. can be invoked as myLib(3)),
 *~ include those call signatures here.
 *~ Otherwise, delete this section.
 */
declare function myLib(a: string): string;
declare function myLib(a: number): number;

/*~ If you want the name of this library to be a valid type name,
 *~ you can do so here.
 *~
 *~ For example, this allows us to write 'var x: myLib';
 *~ Be sure this actually makes sense! If it doesn't, just
 *~ delete this declaration and add types inside the namespace below.
 */
interface myLib {
  name: string;
  length: number;
  extras?: string[];
}

/*~ If your library has properties exposed on a global variable,
 *~ place them here.
 *~ You should also place types (interfaces and type alias) here.
 */
declare namespace myLib {
  //~ We can write 'myLib.timeout = 50;'
  let timeout: number;

  //~ We can access 'myLib.version', but not change it
  const version: string;

  //~ There's some class we can create via 'let c = new myLib.Cat(42)'
  //~ Or reference e.g. 'function f(c: myLib.Cat) { ... }
  class Cat {
    constructor(n: number);

    //~ We can read 'c.age' from a 'Cat' instance
    readonly age: number;

    //~ We can invoke 'c.purr()' from a 'Cat' instance
    purr(): void;
  }

  //~ We can declare a variable as
  //~   'var s: myLib.CatSettings = { weight: 5, name: "Maru" };'
  interface CatSettings {
    weight: number;
    name: string;
    tailLength?: number;
  }

  //~ We can write 'const v: myLib.VetID = 42;'
  //~  or 'const v: myLib.VetID = "bob";'
  type VetID = string | number;

  //~ We can invoke 'myLib.checkCat(c)' or 'myLib.checkCat(c, v);'
  function checkCat(c: Cat, s?: VetID);
}
```

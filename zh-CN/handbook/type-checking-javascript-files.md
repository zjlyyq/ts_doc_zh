---
title: "检查 JavaScript 文件"
source: https://www.typescriptlang.org/docs/handbook/type-checking-javascript-files.html
translated: true
---

下面是 `.js` 文件与 `.ts` 文件在检查方式上的一些显著区别。

## 属性从类体中的赋值推断出来

ES2015 没有在类上声明属性的方法。属性是动态赋值的，就像对象字面量一样。

在 `.js` 文件中，编译器会从类体内部的属性赋值推断出属性。
属性的类型是在构造函数中给出的类型，除非那里没有定义它，或者构造函数中的类型是 undefined 或 null。
在这种情况下，类型是这些赋值中所有右侧值的类型的联合。
在构造函数中定义的属性总是被假定为存在，而只在方法、getter 或 setter 中定义的属性则被认为是可选的。

```
class C {
  constructor() {
    this.constructorOnly = 0;
    this.constructorUnknown = undefined;
  }
  method() {
    this.constructorOnly = false;
    this.constructorUnknown = "plunkbat"; // ok, constructorUnknown is string | undefined
    this.methodOnly = "ok"; // ok, but methodOnly could also be undefined
  }
  method2() {
    this.methodOnly = true; // also, ok, methodOnly's type is string | boolean | undefined
  }
}
```

如果属性从未在类体中被设置，它们会被认为是未知的。
如果你的类有只被读取的属性，可以在构造函数中添加一个声明，并用 JSDoc 注解来指定类型。
你甚至不必给出一个值，只要它稍后会被初始化：

```
class C {
  constructor() {
    /** @type {number | undefined} */
    this.prop = undefined;
    /** @type {number | undefined} */
    this.count;
  }
}
 
let c = new C();
c.prop = 0; // OK
c.count = "string";
```

## 构造函数等同于类

在 ES2015 之前，JavaScript 使用构造函数而不是类。
编译器支持这种模式，并把构造函数理解为等同于 ES2015 类。
上面描述的属性推断规则的工作方式完全相同。

```
function C() {
  this.constructorOnly = 0;
  this.constructorUnknown = undefined;
}
C.prototype.method = function () {
  this.constructorOnly = false;
  this.constructorUnknown = "plunkbat"; // OK, the type is string | undefined
};
```

## 支持 CommonJS 模块

在 `.js` 文件中，TypeScript 理解 CommonJS 模块格式。
对 `exports` 和 `module.exports` 的赋值会被识别为导出声明。
类似地，`require` 函数调用会被识别为模块导入。例如：

```
// same as `import module "fs"`
const fs = require("fs");

// same as `export function readFile`
module.exports.readFile = function (f) {
  return fs.readFileSync(f);
};
```

JavaScript 中的模块支持在语法上比 TypeScript 的模块支持宽松得多。
大多数赋值和声明的组合都受到支持。

## 类、函数和对象字面量都是命名空间

类在 `.js` 文件中就是命名空间。
这可以用来嵌套类，例如：

```
class C {}
C.D = class {};
```

而且，对于 ES2015 之前的代码，它可以用来模拟静态方法：

```
function Outer() {
  this.y = 2;
}
 
Outer.Inner = function () {
  this.yy = 2;
};
 
Outer.Inner();
```

它也可以用来创建简单的命名空间：

```
var ns = {};
ns.C = class {};
ns.func = function () {};
 
ns;
```

其他变体也是允许的：

```
// IIFE
var ns = (function (n) {
  return n || {};
})();
ns.CONST = 1;
 
// defaulting to global
var assign =
  assign ||
  function () {
    // code goes here
  };
assign.extra = 1;
```

## 对象字面量是开放式的

在 `.ts` 文件中，初始化变量声明的对象字面量会把它的类型赋予该声明。
不能添加原始字面量中未指定的新成员。
在 `.js` 文件中，这条规则被放宽了；对象字面量具有开放式的类型（即索引签名），允许添加和查找最初未定义的属性。
例如：

```
var obj = { a: 1 };
obj.b = 2; // Allowed
```

对象字面量的行为就好像它们有一个索引签名 `[x:string]: any`，使它们可以被当作开放的映射，而不是封闭的对象。

和其他特殊的 JS 检查行为一样，这个行为可以通过为变量指定 JSDoc 类型来改变。例如：

```
/** @type {{a: number}} */
var obj = { a: 1 };
obj.b = 2;
```

## null、undefined 和空数组初始化器的类型是 any 或 any[]

任何用 null 或 undefined 初始化的变量、参数或属性，其类型都是 any，即使开启了严格 null 检查也是如此。
任何用 `[]` 初始化的变量、参数或属性，其类型都是 any[]，即使开启了严格 null 检查也是如此。
唯一的例外是上面描述的具有多个初始化器的属性。

```
function Foo(i = null) {
  if (!i) i = 1;
  var j = undefined;
  j = 2;
  this.l = [];
}
 
var foo = new Foo();
foo.l.push(foo.i);
foo.l.push("end");
```

## 函数参数默认是可选的

由于在 ES2015 之前的 JavaScript 中无法指定参数的可选性，`.js` 文件中的所有函数参数都被认为是可选的。
允许用比声明的参数数量更少的实参来调用。

需要注意的是，用过多的实参调用函数是错误的。

例如：

```
function bar(a, b) {
  console.log(a + " " + b);
}
 
bar(1); // OK, second argument considered optional
bar(1, 2);
bar(1, 2, 3); // Error, too many arguments
```

带有 JSDoc 注解的函数不受此规则约束。
使用 JSDoc 可选参数语法（`[` `]`）来表达可选性。例如：

```
/**
 * @param {string} [somebody] - Somebody's name.
 */
function sayHello(somebody) {
  if (!somebody) {
    somebody = "John Doe";
  }
  console.log("Hello " + somebody);
}
 
sayHello();
```

## 根据 `arguments` 的使用推断可变参数声明

如果一个函数的函数体中引用了 `arguments`，它会被隐式地认为具有一个可变参数（即 `(...arg: any[]) => any`）。使用 JSDoc 的可变参数语法可以指定参数的类型。

```
/** @param {...number} args */
function sum(/* numbers */) {
  var total = 0;
  for (var i = 0; i < arguments.length; i++) {
    total += arguments[i];
  }
  return total;
}
```

## 未指定的类型参数默认为 `any`

由于在 JavaScript 中没有用于指定泛型类型参数的自然语法，未指定的类型参数会默认为 `any`。

### 在 extends 子句中

例如，`React.Component` 被定义为有两个类型参数，`Props` 和 `State`。
在 `.js` 文件中，没有合法的方式在 extends 子句中指定这些类型。默认情况下，类型实参将是 `any`：

```
import { Component } from "react";

class MyComponent extends Component {
  render() {
    this.props.b; // Allowed, since this.props is of type any
  }
}
```

使用 JSDoc 的 `@augments` 可以显式指定类型。例如：

```
import { Component } from "react";

/**
 * @augments {Component<{a: number}, State>}
 */
class MyComponent extends Component {
  render() {
    this.props.b; // Error: b does not exist on {a:number}
  }
}
```

### 在 JSDoc 引用中

JSDoc 中未指定的类型实参默认为 any：

```
/** @type{Array} */
var x = [];
 
x.push(1); // OK
x.push("string"); // OK, x is of type Array<any>
 
/** @type{Array.<number>} */
var y = [];
 
y.push(1); // OK
y.push("string"); // Error, string is not assignable to number
```

### 在函数调用中

对泛型函数的调用会使用实参来推断类型参数。有时这个过程无法推断出任何类型，主要是由于缺乏推断来源；在这些情况下，类型参数会默认为 `any`。例如：

```
var p = new Promise((resolve, reject) => {
  reject();
});

p; // Promise<any>;
```

要了解 JSDoc 中可用的所有特性，请参阅[参考文档](jsdoc-supported-types.md)。

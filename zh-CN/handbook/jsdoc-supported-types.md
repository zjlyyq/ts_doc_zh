---
title: "JSDoc 参考"
source: https://www.typescriptlang.org/docs/handbook/jsdoc-supported-types.html
translated: true
---

下面的列表概述了在 JavaScript 文件中使用 JSDoc 注解提供类型信息时，当前支持哪些结构。

注意：

* 任何没有在下面明确列出的标签（例如 `@async`）都还不受支持。
* 在 TypeScript 文件中只支持文档类标签。其余的标签只在 JavaScript 文件中受支持。

## 类型

* [`@type`](#type)
* [`@import`](#import)
* [`@param`](#param-and-returns)（或 [`@arg`](#param-and-returns)、[`@argument`](#param-and-returns)）
* [`@returns`](#param-and-returns)（或 [`@return`](#param-and-returns)）
* [`@typedef`](#typedef-callback-and-param)
* [`@callback`](#typedef-callback-and-param)
* [`@template`](#template)
* [`@satisfies`](#satisfies)

## 类

* [属性修饰符](#property-modifiers) `@public`、`@private`、`@protected`、`@readonly`
* [`@override`](#override)
* [`@extends`](#extends)（或 [`@augments`](#extends)）
* [`@implements`](#implements)
* [`@class`](#constructor)（或 [`@constructor`](#constructor)）
* [`@this`](#this)

## 文档

文档类标签在 TypeScript 和 JavaScript 中都有效。

* [`@deprecated`](#deprecated)
* [`@see`](#see)
* [`@link`](#link)

## 其他

* [`@enum`](#enum)
* [`@author`](#author)
* [其他受支持的模式](#other-supported-patterns)
* [不受支持的模式](#unsupported-patterns)
* [不受支持的标签](#unsupported-tags)

其含义通常与 [jsdoc.app](https://jsdoc.app) 上给出的标签含义相同，或者是其超集。
下面的代码描述了差异，并给出了每个标签的一些用法示例。

**注意：** 你可以使用 [Playground 来探索 JSDoc 支持情况](https://www.typescriptlang.org/play?useJavaScript=truee=4#example/jsdoc-support)。

## 类型

### `@type`

你可以使用 “@type” 标签来引用类型。这个类型可以是：

1. 原始类型，比如 `string` 或 `number`。
2. 在 TypeScript 声明中声明的类型，可以是全局的，也可以是导入的。
3. 在 JSDoc [`@typedef`](#typedef-callback-and-param) 标签中声明的类型。

你可以使用大多数 JSDoc 类型语法以及任意 TypeScript 语法，从[最基础的 `string`](2/basic-types.md) 到[最高级的条件类型](2/conditional-types.md)。

```
/**
 * @type {string}
 */
var s;
 
/** @type {Window} */
var win;
 
/** @type {PromiseLike<string>} */
var promisedString;
 
// You can specify an HTML Element with DOM properties
/** @type {HTMLElement} */
var myElement = document.querySelector(selector);
element.dataset.myData = "";
```

`@type` 可以指定一个联合类型——例如，某个值既可以是字符串，也可以是布尔值。

```
/**
 * @type {string | boolean}
 */
var sb;
```

你可以用多种语法来指定数组类型：

```
/** @type {number[]} */
var ns;
/** @type {Array.<number>} */
var jsdoc;
/** @type {Array<number>} */
var nas;
```

你还可以指定对象字面量类型。
例如，一个具有属性 ‘a’（字符串）和 ‘b’（数字）的对象使用以下语法：

```
/** @type {{ a: string, b: number }} */
var var9;
```

你可以使用字符串索引签名和数字索引签名来指定类似映射（map-like）和类似数组（array-like）的对象，既可以使用标准的 JSDoc 语法，也可以使用 TypeScript 语法。

```
/**
 * A map-like object that maps arbitrary `string` properties to `number`s.
 *
 * @type {Object.<string, number>}
 */
var stringToNumber;
 
/** @type {Object.<number, object>} */
var arrayLike;
```

前面这两种类型等同于 TypeScript 类型 `{ [x: string]: number }` 和 `{ [x: number]: any }`。编译器能理解这两种语法。

你可以使用 TypeScript 或 Google Closure 语法来指定函数类型：

```
/** @type {function(string, boolean): number} Closure syntax */
var sbn;
/** @type {(s: string, b: boolean) => number} TypeScript syntax */
var sbn2;
```

或者你可以直接使用未具体指定的 `Function` 类型：

```
/** @type {Function} */
var fn7;
/** @type {function} */
var fn6;
```

Closure 中的其他类型同样有效：

```
/**
 * @type {*} - can be 'any' type
 */
var star;
/**
 * @type {?} - unknown type (same as 'any')
 */
var question;
```

#### 类型转换

TypeScript 借鉴了 Google Closure 的类型转换（cast）语法。
这让你可以通过在任何带括号的表达式前加上 `@type` 标签，把类型转换为其他类型。

```
/**
 * @type {number | string}
 */
var numberOrString = Math.random() < 0.5 ? "hello" : 100;
var typeAssertedNumber = /** @type {number} */ (numberOrString);
```

你甚至可以像 TypeScript 那样转换为 `const`：

```
let one = /** @type {const} */(1);
```

#### 导入类型

你可以使用导入类型（import types）从其他文件中导入声明。
这种语法是 TypeScript 特有的，与 JSDoc 标准不同：

```
// @filename: types.d.ts
export type Pet = {
  name: string,
};
 
// @filename: main.js
/**
 * @param {import("./types").Pet} p
 */
function walk(p) {
  console.log(`Walking ${p.name}...`);
}
```

如果你不知道某个值的类型，或者它的类型很大、写起来很麻烦，可以用导入类型从模块中获取该值的类型：

```
/**
 * @type {typeof import("./accounts").userAccount}
 */
var x = require("./accounts").userAccount;
```

### `@import`

`@import` 标签可以让我们引用其他文件导出的内容。

```
/**
 * @import {Pet} from "./types"
 */
 
/**
 * @type {Pet}
 */
var myPet;
myPet.name;
```

这些标签实际上并不会在运行时导入文件，它们带入作用域的符号只能在 JSDoc 注释中用于类型检查。

```
// @filename: dog.js
export class Dog {
  woof() {
    console.log("Woof!");
  }
}
 
// @filename: main.js
/** @import { Dog } from "./dog.js" */
 
const d = new Dog(); // error!
```

### `@param` 和 `@returns`

`@param` 使用与 `@type` 相同的类型语法，只是增加了一个参数名。
还可以通过把参数名用方括号括起来，把参数声明为可选的：

```
// Parameters may be declared in a variety of syntactic forms
/**
 * @param {string}  p1 - A string param.
 * @param {string=} p2 - An optional param (Google Closure syntax)
 * @param {string} [p3] - Another optional param (JSDoc syntax).
 * @param {string} [p4="test"] - An optional param with a default value
 * @returns {string} This is the result
 */
function stringsStringStrings(p1, p2, p3, p4) {
  // TODO
}
```

同样地，对于函数的返回类型：

```
/**
 * @return {PromiseLike<string>}
 */
function ps() {}
 
/**
 * @returns {{ a: string, b: number }} - May use '@returns' as well as '@return'
 */
function ab() {}
```

### `@typedef`、`@callback` 和 `@param`

你可以用 `@typedef` 定义复杂类型。
类似的语法也适用于 `@param`。

```
/**
 * @typedef {Object} SpecialType - creates a new type named 'SpecialType'
 * @property {string} prop1 - a string property of SpecialType
 * @property {number} prop2 - a number property of SpecialType
 * @property {number=} prop3 - an optional number property of SpecialType
 * @prop {number} [prop4] - an optional number property of SpecialType
 * @prop {number} [prop5=42] - an optional number property of SpecialType with default
 */
 
/** @type {SpecialType} */
var specialTypeObject;
specialTypeObject.prop3;
```

第一行可以使用 `object` 或 `Object`。

```
/**
 * @typedef {object} SpecialType1 - creates a new type named 'SpecialType1'
 * @property {string} prop1 - a string property of SpecialType1
 * @property {number} prop2 - a number property of SpecialType1
 * @property {number=} prop3 - an optional number property of SpecialType1
 */
 
/** @type {SpecialType1} */
var specialTypeObject1;
```

`@param` 允许对一次性类型规格使用类似的语法。
注意，嵌套的属性名必须以参数名作为前缀：

```
/**
 * @param {Object} options - The shape is the same as SpecialType above
 * @param {string} options.prop1
 * @param {number} options.prop2
 * @param {number=} options.prop3
 * @param {number} [options.prop4]
 * @param {number} [options.prop5=42]
 */
function special(options) {
  return (options.prop4 || 1001) + options.prop5;
}
```

`@callback` 与 `@typedef` 类似，但它指定的是函数类型而不是对象类型：

```
/**
 * @callback Predicate
 * @param {string} data
 * @param {number} [index]
 * @returns {boolean}
 */
 
/** @type {Predicate} */
const ok = (s) => !(s.length % 2);
```

当然，这些类型中的任何一种都可以用单行的 `@typedef` 通过 TypeScript 语法来声明：

```
/** @typedef {{ prop1: string, prop2: string, prop3?: number }} SpecialType */
/** @typedef {(data: string, index?: number) => boolean} Predicate */
```

### `@template`

你可以用 `@template` 标签声明类型参数。
这让你能够编写泛型函数、类或类型：

```
/**
 * @template T
 * @param {T} x - A generic parameter that flows through to the return type
 * @returns {T}
 */
function id(x) {
  return x;
}
 
const a = id("string");
const b = id(123);
const c = id({});
```

使用逗号或多个标签来声明多个类型参数：

```
/**
 * @template T,U,V
 * @template W,X
 */
```

你还可以在类型参数名之前指定一个类型约束。
只有列表中的第一个类型参数会受到约束：

```
/**
 * @template {string} K - K must be a string or string literal
 * @template {{ serious(): string }} Seriousalizable - must have a serious method
 * @param {K} key
 * @param {Seriousalizable} object
 */
function seriousalize(key, object) {
  // ????
}
```

最后，你可以为类型参数指定一个默认值：

```
/** @template [T=object] */
class Cache {
    /** @param {T} initial */
    constructor(initial) {
    }
}
let c = new Cache()
```

### `@satisfies`

`@satisfies` 让你能够使用 TypeScript 中的后缀[运算符 `satisfies`](https://www.typescriptlang.org/docs/handbook/https:/www.typescriptlang.org/docs/handbook/release-notes/typescript-4-9.html)。Satisfies 用于声明某个值实现了一个类型，但不会影响该值的类型。

```
// @ts-check
/**
 * @typedef {"hello world" | "Hello, world"} WelcomeMessage
 */
 
/** @satisfies {WelcomeMessage} */
const message = "hello world"
 
/** @satisfies {WelcomeMessage} */
const failingMessage = "Hello world!"
 
/** @type {WelcomeMessage} */
const messageUsingType = "hello world"
```

## 类

类可以声明为 ES6 类。

```
class C {
  /**
   * @param {number} data
   */
  constructor(data) {
    // property types can be inferred
    this.name = "foo";
 
    // or set explicitly
    /** @type {string | null} */
    this.title = null;
 
    // or simply annotated, if they're set elsewhere
    /** @type {number} */
    this.size;
 
    this.initialize(data); // Should error, initializer expects a string
  }
  /**
   * @param {string} s
   */
  initialize = function (s) {
    this.size = s.length;
  };
}
 
var c = new C(0);
 
// C should only be called with new, but
// because it is JavaScript, this is allowed and
// considered an 'any'.
var result = C(1);
```

它们也可以声明为构造函数；为此，可以结合使用 [`@constructor`](#constructor) 和 [`@this`](#this)。

### 属性修饰符

`@public`、`@private` 和 `@protected` 的工作方式与 TypeScript 中的 `public`、`private` 和 `protected` 完全一致：

```
// @ts-check
 
class Car {
  constructor() {
    /** @private */
    this.identifier = 100;
  }
 
  printIdentifier() {
    console.log(this.identifier);
  }
}
 
const c = new Car();
console.log(c.identifier);
```

* `@public` 总是隐含的，可以省略，它表示一个属性可以从任何地方访问。
* `@private` 表示一个属性只能在包含它的类内部使用。
* `@protected` 表示一个属性只能在包含它的类以及所有派生子类内部使用，但不能在该类的其他不相关实例上使用。

`@public`、`@private` 和 `@protected` 在构造函数中不起作用。

### `@readonly`

`@readonly` 修饰符确保一个属性只在初始化期间被写入。

```
// @ts-check
 
class Car {
  constructor() {
    /** @readonly */
    this.identifier = 100;
  }
 
  printIdentifier() {
    console.log(this.identifier);
  }
}
 
const c = new Car();
console.log(c.identifier);
```

### `@override`

`@override` 的工作方式与 TypeScript 中相同；把它用在覆盖基类方法的方法上：

```
export class C {
  m() { }
}
class D extends C {
  /** @override */
  m() { }
}
```

在 tsconfig 中设置 `noImplicitOverride: true` 来检查覆盖情况。

### `@extends`

当 JavaScript 类继承一个泛型基类时，没有 JavaScript 语法可以传入类型实参。`@extends` 标签允许这样做：

```
/**
 * @template T
 * @extends {Set<T>}
 */
class SortableSet extends Set {
  // ...
}
```

注意，`@extends` 只适用于类。目前，构造函数无法继承一个类。

### `@implements`

同样地，也没有 JavaScript 语法可以实现 TypeScript 接口。`@implements` 标签的工作方式与 TypeScript 中一样：

```
/** @implements {Print} */
class TextBook {
  print() {
    // TODO
  }
}
```

### `@constructor`

编译器会根据 this 属性的赋值来推断构造函数，但如果你添加 `@constructor` 标签，就能让检查更严格、建议更好：

```
/**
 * @constructor
 * @param {number} data
 */
function C(data) {
  // property types can be inferred
  this.name = "foo";
 
  // or set explicitly
  /** @type {string | null} */
  this.title = null;
 
  // or simply annotated, if they're set elsewhere
  /** @type {number} */
  this.size;
 
  this.initialize(data);
}
/**
 * @param {string} s
 */
C.prototype.initialize = function (s) {
  this.size = s.length;
};
 
var c = new C(0);
c.size;
 
var result = C(1);
```

> 注意：错误信息只会出现在带有 [JSConfig](tsconfig-json.md) 且启用了 [`checkJs`](https://www.typescriptlang.org/tsconfig#checkJs) 的 JS 代码库中。

有了 `@constructor`，在构造函数 `C` 内部会检查 `this`，因此你会得到关于 `initialize` 方法的建议，如果传入数字则会报错。如果你调用 `C` 而不是构造它，编辑器也可能会显示警告。

遗憾的是，这意味着那些同时也可被调用的构造函数不能使用 `@constructor`。

### `@this`

当有上下文可供工作时，编译器通常能推断出 `this` 的类型。当没有上下文时，你可以用 `@this` 显式指定 `this` 的类型：

```
/**
 * @this {HTMLElement}
 * @param {*} e
 */
function callbackForLater(e) {
  this.clientHeight = parseInt(e); // should be fine!
}
```

## 文档

### `@deprecated`

当一个函数、方法或属性被弃用时，你可以用 `/** @deprecated */` 这个 JSDoc 注释来标记，让用户知道。该信息会显示在补全列表中，并作为编辑器可以特殊处理的建议诊断信息。在像 VS Code 这样的编辑器中，弃用的值通常会以 ~~像这样的~~ 删除线样式显示。

```
/** @deprecated */
const apiV1 = {};
const apiV2 = {};
 
apiV;
 
 
```

### `@see`

`@see` 让你可以链接到程序中的其他名称：

```
type Box<T> = { t: T }
/** @see Box for implementation details */
type Boxify<T> = { [K in keyof T]: Box<T> };
```

有些编辑器会把 `Box` 变成一个链接，方便在其中来回跳转。

### `@link`

`@link` 与 `@see` 类似，区别在于它可以用在其他标签内部：

```
type Box<T> = { t: T }
/** @returns A {@link Box} containing the parameter. */
function box<U>(u: U): Box<U> {
  return { t: u };
}
```

你还可以链接到一个属性：

```
type Pet = {
  name: string
  hello: () => string
}
 
/**
 * Note: you should implement the {@link Pet.hello} method of Pet.
 */
function hello(p: Pet) {
  p.hello()
}
```

或者带一个可选的名称：

```
type Pet = {
  name: string
  hello: () => string
}
 
/**
 * Note: you should implement the {@link Pet.hello | hello} method of Pet.
 */
function hello(p: Pet) {
  p.hello()
}
```

## 其他

### `@enum`

`@enum` 标签让你可以创建一个对象字面量，其成员全部属于指定的类型。与 JavaScript 中大多数对象字面量不同，它不允许有其他成员。
`@enum` 是为了与 Google Closure 的 `@enum` 标签兼容而设计的。

```
/** @enum {number} */
const JSDocState = {
  BeginningOfLine: 0,
  SawAsterisk: 1,
  SavingComments: 2,
};
 
JSDocState.SawAsterisk;
```

注意，`@enum` 与 TypeScript 的 `enum` 相当不同，而且要简单得多。不过，与 TypeScript 的枚举不同，`@enum` 可以是任意类型：

```
/** @enum {function(number): number} */
const MathFuncs = {
  add1: (n) => n + 1,
  id: (n) => -n,
  sub1: (n) => n - 1,
};
 
MathFuncs.add1;
```

### `@author`

你可以用 `@author` 指定某个条目的作者：

```
/**
 * Welcome to awesome.ts
 * @author Ian Awesome <i.am.awesome@example.com>
 */
```

记得用尖括号把电子邮件地址括起来。
否则，`@example` 会被解析为一个新的标签。

### 其他受支持的模式

```
var someObj = {
  /**
   * @param {string} param1 - JSDocs on property assignments work
   */
  x: function (param1) {},
};
 
/**
 * As do jsdocs on variable assignments
 * @return {Window}
 */
let someFunc = function () {};
 
/**
 * And class methods
 * @param {string} greeting The greeting to use
 */
Foo.prototype.sayHi = (greeting) => console.log("Hi!");
 
/**
 * And arrow function expressions
 * @param {number} x - A multiplier
 */
let myArrow = (x) => x * x;
 
/**
 * Which means it works for function components in JSX too
 * @param {{a: string, b: number}} props - Some param
 */
var fc = (props) => <div>{props.a.charAt(0)}</div>;
 
/**
 * A parameter can be a class constructor, using Google Closure syntax.
 *
 * @param {{new(...args: any[]): object}} C - The class to register
 */
function registerClass(C) {}
 
/**
 * @param {...string} p1 - A 'rest' arg (array) of strings. (treated as 'any')
 */
function fn10(p1) {}
 
/**
 * @param {...string} p1 - A 'rest' arg (array) of strings. (treated as 'any')
 */
function fn9(p1) {
  return p1.join();
}
```

### 不受支持的模式

在对象字面量类型中对属性类型使用后缀等号，并不会把该属性指定为可选的：

```
/**
 * @type {{ a: string, b: number= }}
 */
var wrong;
/**
 * Use postfix question on the property name instead:
 * @type {{ a: string, b?: number }}
 */
var right;
```

可空类型只有在 [`strictNullChecks`](https://www.typescriptlang.org/tsconfig#strictNullChecks) 开启时才有意义：

```
/**
 * @type {?number}
 * With strictNullChecks: true  -- number | null
 * With strictNullChecks: false -- number
 */
var nullable;
```

TypeScript 原生语法是联合类型：

```
/**
 * @type {number | null}
 * With strictNullChecks: true  -- number | null
 * With strictNullChecks: false -- number
 */
var unionNullable;
```

不可空类型没有任何意义，会被当作其原始类型处理：

```
/**
 * @type {!number}
 * Just has type number
 */
var normal;
```

与 JSDoc 的类型系统不同，TypeScript 只允许你把类型标记为包含或不包含 null。
没有显式的非空性——如果 strictNullChecks 开启，那么 `number` 就不可为 null。
如果它关闭，那么 `number` 就可为 null。

### 不受支持的标签

TypeScript 会忽略任何不受支持的 JSDoc 标签。

以下标签已有待处理的问题单，等待支持：

* `@memberof`（[issue #7237](https://github.com/Microsoft/TypeScript/issues/7237)）
* `@yields`（[issue #23857](https://github.com/Microsoft/TypeScript/issues/23857)）
* `@member`（[issue #56674](https://github.com/microsoft/TypeScript/issues/56674)）

### 旧版类型同义词

为了兼容旧的 JavaScript 代码，一些常见类型被赋予了别名。
其中一些别名与现有类型相同，不过大多数这类别名很少使用。
例如，`String` 被视为 `string` 的别名。
尽管 `String` 在 TypeScript 中是一个类型，但旧的 JSDoc 经常用它来表示 `string`。
此外，在 TypeScript 中，原始类型的大写版本是包装类型——几乎总是误用。
因此编译器根据旧 JSDoc 中的用法，把这些类型当作同义词处理：

* `String -> string`
* `Number -> number`
* `Boolean -> boolean`
* `Void -> void`
* `Undefined -> undefined`
* `Null -> null`
* `function -> Function`
* `array -> Array<any>`
* `promise -> Promise<any>`
* `Object -> any`
* `object -> any`

当 `noImplicitAny: true` 时，最后四个别名会被关闭：

* `object` 和 `Object` 是内置类型，不过 `Object` 很少使用。
* `array` 和 `promise` 不是内置类型，但可能在你的程序中的某处被声明过。

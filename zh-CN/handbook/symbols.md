---
title: "Symbol"
source: https://www.typescriptlang.org/docs/handbook/symbols.html
translated: true
---

从 ECMAScript 2015 开始，`symbol` 是一种原始数据类型，就像 `number` 和 `string` 一样。

`symbol` 值通过调用 `Symbol` 构造函数来创建。

```
let sym1 = Symbol();

let sym2 = Symbol("key"); // optional string key
```

Symbol 是不可变的，并且是唯一的。

```
let sym2 = Symbol("key");
let sym3 = Symbol("key");

sym2 === sym3; // false, symbols are unique
```

和字符串一样，symbol 可以用作对象属性的键。

```
const sym = Symbol();

let obj = {
  [sym]: "value",
};

console.log(obj[sym]); // "value"
```

Symbol 还可以与计算属性声明结合使用，以声明对象属性和类成员。

```
const getClassNameSymbol = Symbol();

class C {
  [getClassNameSymbol]() {
    return "C";
  }
}

let c = new C();
let className = c[getClassNameSymbol](); // "C"
```

## `unique symbol`

为了能够把 symbol 当作唯一的字面量来对待，可以使用一种特殊类型 `unique symbol`。`unique symbol` 是 `symbol` 的子类型，只能通过调用 `Symbol()` 或 `Symbol.for()`，或者通过显式类型注解来产生。该类型只允许用在 `const` 声明和 `readonly static` 属性上，并且为了引用某个特定的 unique symbol，你必须使用 `typeof` 运算符。对 unique symbol 的每次引用都意味着一个完全唯一的标识，它与给定的声明绑定在一起。

```
declare const sym1: unique symbol;
 
// sym2 can only be a constant reference.
let sym2: unique symbol = Symbol();
 
// Works - refers to a unique symbol, but its identity is tied to 'sym1'.
let sym3: typeof sym1 = sym1;
 
// Also works.
class C {
  static readonly StaticSymbol: unique symbol = Symbol();
}
```

因为每个 `unique symbol` 都有完全独立的标识，所以任何两个 `unique symbol` 类型之间都不能相互赋值或比较。

```
const sym2 = Symbol();
const sym3 = Symbol();
 
if (sym2 === sym3) {
  // ...
}
```

## 众所周知的 Symbol

除了用户定义的 symbol 之外，还有一些众所周知的内置 symbol。内置 symbol 用于表示语言内部的行为。

以下是众所周知的 symbol 列表：

### `Symbol.asyncIterator`

一个为对象返回异步迭代器的方法，可与 for await..of 循环一起使用。

### `Symbol.hasInstance`

一个用于确定构造函数对象是否把某个对象识别为该构造函数实例的方法。由 instanceof 运算符的语义调用。

### `Symbol.isConcatSpreadable`

一个布尔值，指示某个对象是否应被 Array.prototype.concat 展开为其数组元素。

### `Symbol.iterator`

一个为对象返回默认迭代器的方法。由 for-of 语句的语义调用。

### `Symbol.match`

一个正则表达式方法，用于将正则表达式与字符串进行匹配。由 `String.prototype.match` 方法调用。

### `Symbol.replace`

一个正则表达式方法，用于替换字符串中匹配的子串。由 `String.prototype.replace` 方法调用。

### `Symbol.search`

一个正则表达式方法，返回字符串中与正则表达式匹配的索引。由 `String.prototype.search` 方法调用。

### `Symbol.species`

一个函数值属性，它是用于创建派生对象的构造函数。

### `Symbol.split`

一个正则表达式方法，在与正则表达式匹配的索引处拆分字符串。由 `String.prototype.split` 方法调用。

### `Symbol.toPrimitive`

一个把对象转换为相应原始值的方法。由 `ToPrimitive` 抽象操作调用。

### `Symbol.toStringTag`

一个字符串值，用于创建对象默认的字符串描述。由内置方法 `Object.prototype.toString` 调用。

### `Symbol.unscopables`

一个对象，其自身属性名是指被排除在相关对象的 'with' 环境绑定之外的属性名。

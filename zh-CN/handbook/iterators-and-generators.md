---
title: "迭代器和生成器"
source: https://www.typescriptlang.org/docs/handbook/iterators-and-generators.html
translated: true
---

## 可迭代对象

如果一个对象实现了 [`Symbol.iterator`](https://www.typescriptlang.org/docs/handbook/symbols.html#symboliterator) 属性，它就被认为是可迭代的。
一些内置类型，如 `Array`、`Map`、`Set`、`String`、`Int32Array`、`Uint32Array` 等，都已经实现了它们的 `Symbol.iterator` 属性。
对象上的 `Symbol.iterator` 函数负责返回要迭代的值的列表。

### `Iterable` 接口

如果我们想要接受上面列出的那些可迭代类型，可以使用 `Iterable` 这个类型。下面是一个例子：

```
function toArray<X>(xs: Iterable<X>): X[] {
  return [...xs]
}
```

### `for..of` 语句

`for..of` 循环遍历一个可迭代对象，调用该对象上的 `Symbol.iterator` 属性。
下面是一个对数组进行简单 `for..of` 循环的例子：

```
let someArray = [1, "string", false];

for (let entry of someArray) {
  console.log(entry); // 1, "string", false
}
```

### `for..of` 与 `for..in` 语句

`for..of` 和 `for..in` 语句都会遍历列表；不过它们遍历的值是不同的：`for..in` 返回的是被遍历对象上的*键*的列表，而 `for..of` 返回的是被遍历对象数字属性的*值*的列表。

下面是一个展示这种区别的例子：

```
let list = [4, 5, 6];

for (let i in list) {
  console.log(i); // "0", "1", "2",
}

for (let i of list) {
  console.log(i); // 4, 5, 6
}
```

另一个区别是 `for..in` 可以操作任何对象；它充当一种检查该对象属性的方式。
另一方面，`for..of` 主要关心可迭代对象的值。像 `Map` 和 `Set` 这样的内置对象实现了 `Symbol.iterator` 属性，允许访问存储的值。

```
let pets = new Set(["Cat", "Dog", "Hamster"]);
pets["species"] = "mammals";

for (let pet in pets) {
  console.log(pet); // "species"
}

for (let pet of pets) {
  console.log(pet); // "Cat", "Dog", "Hamster"
}
```

### 代码生成

#### 以 ES5 为目标

当以兼容 ES5 的引擎为目标时，迭代器只允许用在 `Array` 类型的值上。
对非 Array 的值使用 `for..of` 循环是错误的，即使这些非 Array 的值实现了 `Symbol.iterator` 属性。

编译器会为 `for..of` 循环生成一个简单的 `for` 循环，例如：

```
let numbers = [1, 2, 3];
for (let num of numbers) {
  console.log(num);
}
```

会被生成为：

```
var numbers = [1, 2, 3];
for (var _i = 0; _i < numbers.length; _i++) {
  var num = numbers[_i];
  console.log(num);
}
```

#### 以 ECMAScript 2015 及更高版本为目标

当以兼容 ECMAScript 2015 的引擎为目标时，编译器会生成 `for..of` 循环，以使用引擎中内置的迭代器实现。

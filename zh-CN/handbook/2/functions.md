---
title: "函数进阶"
source: https://www.typescriptlang.org/docs/handbook/2/functions.html
translated: true
---

函数是任何应用程序的基本构建块，无论它们是局部函数、从另一个模块导入的函数，还是类上的方法。
它们也是值，和其他值一样，TypeScript 有很多种方式来描述函数可以如何被调用。
让我们来学习如何编写描述函数的类型。

## 函数类型表达式

描述函数最简单的方式是使用*函数类型表达式*。
这些类型在语法上类似于箭头函数：

```
function greeter(fn: (a: string) => void) {
  fn("Hello, World");
}
 
function printToConsole(s: string) {
  console.log(s);
}
 
greeter(printToConsole);
```

语法 `(a: string) => void` 表示「一个函数，它有一个名为 `a`、类型为 `string` 的参数，并且没有返回值」。
就像函数声明一样，如果没有指定参数类型，它会被隐式推断为 `any`。

> 注意，参数名是**必需的**。函数类型 `(string) => void` 表示的是「一个函数，它有一个类型为 `any`、名为 `string` 的参数」！

当然，我们可以使用类型别名来给函数类型命名：

```
type GreetFunction = (a: string) => void;
function greeter(fn: GreetFunction) {
  // ...
}
```

## 调用签名

在 JavaScript 中，函数除了可以被调用之外，还可以拥有属性。
然而，函数类型表达式语法不允许声明属性。
如果我们想描述一个可调用且带有属性的对象，可以在对象类型中编写一个*调用签名*：

```
type DescribableFunction = {
  description: string;
  (someArg: number): boolean;
};
function doSomething(fn: DescribableFunction) {
  console.log(fn.description + " returned " + fn(6));
}
 
function myFunc(someArg: number) {
  return someArg > 3;
}
myFunc.description = "default description";
 
doSomething(myFunc);
```

注意，与函数类型表达式相比，这里的语法略有不同——在参数列表和返回类型之间使用 `:`，而不是 `=>`。

## 构造签名

JavaScript 函数也可以用 `new` 运算符来调用。
TypeScript 将这些函数称为*构造函数*，因为它们通常会创建一个新对象。
你可以通过在调用签名前加上 `new` 关键字来编写一个*构造签名*：

```
type SomeConstructor = {
  new (s: string): SomeObject;
};
function fn(ctor: SomeConstructor) {
  return new ctor("hello");
}
```

有些对象，比如 JavaScript 的 `Date` 对象，可以带 `new` 也可以不带 `new` 来调用。
你可以在同一个类型中任意组合调用签名和构造签名：

```
interface CallOrConstruct {
  (n?: number): string;
  new (s: string): Date;
}
 
function fn(ctor: CallOrConstruct) {
  // Passing an argument of type `number` to `ctor` matches it against
  // the first definition in the `CallOrConstruct` interface.
  console.log(ctor(10));
 
  // Similarly, passing an argument of type `string` to `ctor` matches it
  // against the second definition in the `CallOrConstruct` interface.
  console.log(new ctor("10"));
}
 
fn(Date);
```

## 泛型函数

编写这样一个函数是很常见的：输入的类型与输出的类型相关，或者两个输入的类型以某种方式相互关联。
让我们先考虑一个返回数组第一个元素的函数：

```
function firstElement(arr: any[]) {
  return arr[0];
}
```

这个函数能完成它的工作，但不幸的是它的返回类型是 `any`。
如果这个函数能返回数组元素的类型，那就更好了。

在 TypeScript 中，当我们想要描述两个值之间的对应关系时，就会使用*泛型*。
我们通过在函数签名中声明一个*类型参数*来做到这一点：

```
function firstElement<Type>(arr: Type[]): Type | undefined {
  return arr[0];
}
```

通过给这个函数添加一个类型参数 `Type`，并在两个地方使用它，我们在函数的输入（数组）和输出（返回值）之间建立了一个联系。
现在当我们调用它时，会得到一个更具体的类型：

```
// s is of type 'string'
const s = firstElement(["a", "b", "c"]);
// n is of type 'number'
const n = firstElement([1, 2, 3]);
// u is of type undefined
const u = firstElement([]);
```

### 推断

注意，在这个示例中我们不需要指定 `Type`。
这个类型是由 TypeScript *推断*出来的——也就是自动选定的。

我们也可以使用多个类型参数。
例如，一个独立版本的 `map` 看起来像这样：

```
function map<Input, Output>(arr: Input[], func: (arg: Input) => Output): Output[] {
  return arr.map(func);
}
 
// Parameter 'n' is of type 'string'
// 'parsed' is of type 'number[]'
const parsed = map(["1", "2", "3"], (n) => parseInt(n));
```

注意，在这个示例中，TypeScript 既能推断出 `Input` 类型参数的类型（来自给定的 `string` 数组），也能根据函数表达式的返回值推断出 `Output` 类型参数的类型（`number`）。

### 约束

我们已经编写了一些可以处理*任意*类型值的泛型函数。
有时我们想要关联两个值，但只能对某一部分类型的值进行操作。
在这种情况下，我们可以使用*约束*来限制类型参数可以接受的类型种类。

让我们编写一个返回两个值中较长者的函数。
为了做到这一点，我们需要一个数值类型的 `length` 属性。
我们通过编写一个 `extends` 子句来将类型参数*约束*为该类型：

```
function longest<Type extends { length: number }>(a: Type, b: Type) {
  if (a.length >= b.length) {
    return a;
  } else {
    return b;
  }
}
 
// longerArray is of type 'number[]'
const longerArray = longest([1, 2], [1, 2, 3]);
// longerString is of type 'alice' | 'bob'
const longerString = longest("alice", "bob");
// Error! Numbers don't have a 'length' property
const notOK = longest(10, 100);
```

这个示例中有几件有趣的事情值得注意。
我们让 TypeScript *推断*了 `longest` 的返回类型。
返回类型推断同样适用于泛型函数。

因为我们将 `Type` 约束为 `{ length: number }`，所以我们被允许访问 `a` 和 `b` 参数的 `.length` 属性。
如果没有这个类型约束，我们就无法访问这些属性，因为这些值可能是其他没有 length 属性的类型。

`longerArray` 和 `longerString` 的类型是根据传入的参数推断出来的。
请记住，泛型就是要用相同的类型来关联两个或更多的值！

最后，正如我们所期望的，对 `longest(10, 100)` 的调用被拒绝了，因为 `number` 类型没有 `.length` 属性。

### 处理受约束的值

下面是处理泛型约束时的一个常见错误：

```
function minimumLength<Type extends { length: number }>(
  obj: Type,
  minimum: number
): Type {
  if (obj.length >= minimum) {
    return obj;
  } else {
    return { length: minimum };
  }
}
```

这个函数看起来似乎没问题——`Type` 被约束为 `{ length: number }`，并且函数要么返回 `Type`，要么返回一个符合该约束的值。
但问题在于，这个函数承诺返回的是与传入对象*相同*类型的对象，而不仅仅是*某个*符合约束的对象。
如果这段代码是合法的，你就可以写出下面这样肯定无法工作的代码：

```
// 'arr' gets value { length: 6 }
const arr = minimumLength([1, 2, 3], 6);
// and crashes here because arrays have
// a 'slice' method, but not the returned object!
console.log(arr.slice(0));
```

### 指定类型参数

TypeScript 通常能在泛型调用中推断出想要的类型参数，但并非总是如此。
例如，假设你编写了一个合并两个数组的函数：

```
function combine<Type>(arr1: Type[], arr2: Type[]): Type[] {
  return arr1.concat(arr2);
}
```

通常情况下，用不匹配的数组调用这个函数会报错：

```
const arr = combine([1, 2, 3], ["hello"]);
```

不过，如果你本来就想这么做，可以手动指定 `Type`：

```
const arr = combine<string | number>([1, 2, 3], ["hello"]);
```

### 编写优秀泛型函数的准则

编写泛型函数很有乐趣，而且很容易被类型参数冲昏头脑。
过多的类型参数，或者在不需要的地方使用约束，都会让推断变得不那么成功，从而让函数的调用者感到沮丧。

#### 下推类型参数

下面有两种写法相似的函数：

```
function firstElement1<Type>(arr: Type[]) {
  return arr[0];
}
 
function firstElement2<Type extends any[]>(arr: Type) {
  return arr[0];
}
 
// a: number (good)
const a = firstElement1([1, 2, 3]);
// b: any (bad)
const b = firstElement2([1, 2, 3]);
```

乍一看它们似乎一模一样，但 `firstElement1` 是编写这个函数的更好方式。
它推断出的返回类型是 `Type`，而 `firstElement2` 推断出的返回类型是 `any`，因为 TypeScript 不得不使用约束类型来解析 `arr[0]` 这个表达式，而不是「等待」在调用期间解析元素类型。

> **规则**：在可能的情况下，使用类型参数本身，而不要对它进行约束

#### 使用更少的类型参数

下面是另一对相似的函数：

```
function filter1<Type>(arr: Type[], func: (arg: Type) => boolean): Type[] {
  return arr.filter(func);
}
 
function filter2<Type, Func extends (arg: Type) => boolean>(
  arr: Type[],
  func: Func
): Type[] {
  return arr.filter(func);
}
```

我们创建了一个*没有关联两个值*的类型参数 `Func`。
这总是一个危险信号，因为这意味着想要指定类型参数的调用者不得不无缘无故地手动指定一个额外的类型参数。
`Func` 除了让函数更难阅读和理解之外，什么也没做！

> **规则**：始终尽可能少地使用类型参数

#### 类型参数应该出现两次

有时我们会忘记一个函数可能并不需要是泛型的：

```
function greet<Str extends string>(s: Str) {
  console.log("Hello, " + s);
}
 
greet("world");
```

我们完全可以改写成一个更简单的版本：

```
function greet(s: string) {
  console.log("Hello, " + s);
}
```

请记住，类型参数是用来*关联多个值的类型*的。
如果一个类型参数在函数签名中只使用了一次，那它就没有关联任何东西。
这也包括推断出的返回类型；例如，如果 `Str` 是 `greet` 推断返回类型的一部分，那它就关联了参数类型和返回类型，因此即便在写出的代码中只出现一次，它实际上也被使用了*两次*。

> **规则**：如果一个类型参数只出现在一个位置，请认真重新考虑你是否真的需要它

## 可选参数

JavaScript 中的函数常常接受数量可变的参数。
例如，`number` 的 `toFixed` 方法接受一个可选的位数：

```
function f(n: number) {
  console.log(n.toFixed()); // 0 arguments
  console.log(n.toFixed(3)); // 1 argument
}
```

我们可以通过用 `?` 将参数标记为*可选*，在 TypeScript 中对此建模：

```
function f(x?: number) {
  // ...
}
f(); // OK
f(10); // OK
```

虽然参数被指定为 `number` 类型，但 `x` 参数实际上的类型是 `number | undefined`，因为在 JavaScript 中未指定的参数会得到 `undefined` 值。

你还可以提供一个参数*默认值*：

```
function f(x = 10) {
  // ...
}
```

现在在 `f` 的函数体中，`x` 的类型是 `number`，因为任何 `undefined` 参数都会被替换为 `10`。
注意，当一个参数是可选的时，调用者始终可以传入 `undefined`，因为这只是在模拟一个「缺失」的参数：

```
// All OK
f();
f(10);
f(undefined);
```

### 回调中的可选参数

一旦你了解了可选参数和函数类型表达式，在编写调用回调的函数时很容易犯下面这样的错误：

```
function myForEach(arr: any[], callback: (arg: any, index?: number) => void) {
  for (let i = 0; i < arr.length; i++) {
    callback(arr[i], i);
  }
}
```

人们写 `index?` 作为可选参数时，通常的意图是希望下面两种调用都是合法的：

```
myForEach([1, 2, 3], (a) => console.log(a));
myForEach([1, 2, 3], (a, i) => console.log(a, i));
```

但这*实际上*的含义是* `callback` 可能会在只传入一个参数的情况下被调用*。
换句话说，这个函数定义表明其实现可能是这样的：

```
function myForEach(arr: any[], callback: (arg: any, index?: number) => void) {
  for (let i = 0; i < arr.length; i++) {
    // I don't feel like providing the index today
    callback(arr[i]);
  }
}
```

反过来，TypeScript 会强制执行这一含义，并发出实际上并不可能出现的错误：

```
myForEach([1, 2, 3], (a, i) => {
  console.log(i.toFixed());
});
```

在 JavaScript 中，如果你调用一个函数时传入的参数多于参数个数，多出来的参数会被直接忽略。
TypeScript 的行为也是如此。
参数更少（且类型相同）的函数总是可以取代参数更多的函数。

> **规则**：为回调编写函数类型时，*永远*不要写可选参数，除非你确实打算在*调用*该函数时不传入那个参数

## 函数重载

有些 JavaScript 函数可以用不同的参数个数和类型来调用。
例如，你可能会编写一个生成 `Date` 的函数，它既可以接受一个时间戳（一个参数），也可以接受月/日/年的指定方式（三个参数）。

在 TypeScript 中，我们可以通过编写*重载签名*来指定一个可以用不同方式调用的函数。
要做到这一点，需要编写若干函数签名（通常是两个或更多），后跟函数体：

```
function makeDate(timestamp: number): Date;
function makeDate(m: number, d: number, y: number): Date;
function makeDate(mOrTimestamp: number, d?: number, y?: number): Date {
  if (d !== undefined && y !== undefined) {
    return new Date(y, mOrTimestamp, d);
  } else {
    return new Date(mOrTimestamp);
  }
}
const d1 = makeDate(12345678);
const d2 = makeDate(5, 5, 5);
const d3 = makeDate(1, 3);
```

在这个示例中，我们编写了两个重载：一个接受一个参数，另一个接受三个参数。
前面这两个签名被称为*重载签名*。

然后，我们编写了一个带有兼容签名的函数实现。
函数有一个*实现*签名，但这个签名不能被直接调用。
即使我们编写了一个在必需参数之后带有两个可选参数的函数，它也不能用两个参数来调用！

### 重载签名与实现签名

这是一个常见的困惑来源。
人们经常会写出这样的代码，却不明白为什么会报错：

```
function fn(x: string): void;
function fn() {
  // ...
}
// Expected to be able to call with zero arguments
fn();
```

再说一次，用于编写函数体的签名无法从外部被「看到」。

> *实现*的签名从外部是不可见的。
> 在编写重载函数时，你应该始终在函数实现之上提供*两个*或更多签名。

实现签名还必须与重载签名*兼容*。
例如，下面这些函数是错误的，因为实现签名没有以正确的方式匹配重载：

```
function fn(x: boolean): void;
// Argument type isn't right
function fn(x: string): void;
function fn(x: boolean) {}
```

```
function fn(x: string): string;
// Return type isn't right
function fn(x: number): boolean;
function fn(x: string | number) {
  return "oops";
}
```

### 编写优秀的重载

和泛型一样，使用函数重载时也有几条你应该遵循的准则。
遵循这些原则会让你的函数更易于调用、更易于理解，也更易于实现。

让我们考虑一个返回字符串或数组长度的函数：

```
function len(s: string): number;
function len(arr: any[]): number;
function len(x: any) {
  return x.length;
}
```

这个函数没问题；我们可以用字符串或数组来调用它。
然而，我们不能用「可能是字符串*或*数组」的值来调用它，因为 TypeScript 只能将函数调用解析到单个重载：

```
len(""); // OK
len([0]); // OK
len(Math.random() > 0.5 ? "hello" : [0]);
```

因为这两个重载具有相同的参数个数和相同的返回类型，我们可以改写成一个非重载版本的函数：

```
function len(x: any[] | string) {
  return x.length;
}
```

这样就好多了！
调用者可以用任意一种类型的值来调用它，而且额外的好处是，我们不必去推导一个正确的实现签名。

> 只要有可能，就始终优先使用联合类型的参数，而不是重载

## 在函数中声明 `this`

TypeScript 会通过代码流分析来推断函数中 `this` 应该是什么，例如下面的例子：

```
const user = {
  id: 123,
 
  admin: false,
  becomeAdmin: function () {
    this.admin = true;
  },
};
```

TypeScript 理解函数 `user.becomeAdmin` 有一个对应的 `this`，也就是外部对象 `user`。`this`，嘿嘿，在很多情况下这样就足够了，但也有很多情况你需要更多关于 `this` 代表哪个对象的控制权。JavaScript 规范规定你不能有一个名为 `this` 的参数，因此 TypeScript 利用这个语法空间来让你声明函数体中 `this` 的类型。

```
interface DB {
  filterUsers(filter: (this: User) => boolean): User[];
}
 
const db = getDB();
const admins = db.filterUsers(function (this: User) {
  return this.admin;
});
```

这种模式在回调风格的 API 中很常见，在这种 API 中，通常由另一个对象控制你的函数何时被调用。注意，你需要使用 `function` 而不是箭头函数才能获得这种行为：

```
interface DB {
  filterUsers(filter: (this: User) => boolean): User[];
}
 
const db = getDB();
const admins = db.filterUsers(() => this.admin);
```

## 其他需要了解的类型

在使用函数类型时，还有一些你会想要认识的额外类型会经常出现。
和所有类型一样，你可以在任何地方使用它们，但它们在函数的语境中尤其重要。

### `void`

`void` 表示不返回值的函数的返回值。
当函数没有任何 `return` 语句，或者这些 return 语句没有返回任何显式的值时，它就是推断出的类型：

```
// The inferred return type is void
function noop() {
  return;
}
```

在 JavaScript 中，一个不返回任何值的函数会隐式返回值 `undefined`。
然而，在 TypeScript 中 `void` 和 `undefined` 并不是一回事。
本章末尾有更详细的说明。

> `void` 与 `undefined` 并不相同。

### `object`

特殊类型 `object` 指的是任何非原始类型的值（`string`、`number`、`bigint`、`boolean`、`symbol`、`null` 或 `undefined`）。
它不同于*空对象类型* `{ }`，也不同于全局类型 `Object`。
你很可能永远不会用到 `Object`。

> `object` 不是 `Object`。**务必**使用 `object`！

注意，在 JavaScript 中，函数值也是对象：它们拥有属性，原型链中包含 `Object.prototype`，是 `instanceof Object`，你可以对它们调用 `Object.keys`，等等。
因此，在 TypeScript 中函数类型也被视为 `object`。

### `unknown`

`unknown` 类型表示*任意*值。
这类似于 `any` 类型，但更安全，因为对 `unknown` 值做任何事情都是不合法的：

```
function f1(a: any) {
  a.b(); // OK
}
function f2(a: unknown) {
  a.b();
}
```

这在描述函数类型时很有用，因为你可以描述接受任意值的函数，而函数体中又不需要出现 `any` 值。

反过来，你可以描述一个返回未知类型值的函数：

```
function safeParse(s: string): unknown {
  return JSON.parse(s);
}
 
// Need to be careful with 'obj'!
const obj = safeParse(someRandomString);
```

### `never`

有些函数*从不*返回值：

```
function fail(msg: string): never {
  throw new Error(msg);
}
```

`never` 类型表示*永远不会*被观察到的值。
在返回类型中，这意味着函数抛出异常或终止程序的执行。

当 TypeScript 判定联合类型中已无任何剩余类型时，也会出现 `never`。

```
function fn(x: string | number) {
  if (typeof x === "string") {
    // do something
  } else if (typeof x === "number") {
    // do something else
  } else {
    x; // has type 'never'!
  }
}
```

### `Function`

全局类型 `Function` 描述了 `bind`、`call`、`apply` 等属性，这些属性存在于 JavaScript 中所有函数值上。
它还有一个特殊性质：`Function` 类型的值总是可以被调用；这些调用返回 `any`：

```
function doSomething(f: Function) {
  return f(1, 2, 3);
}
```

这是一个*无类型的函数调用*，通常最好避免，因为它有不安全的 `any` 返回类型。

如果你需要接受一个任意函数但不打算调用它，类型 `() => void` 通常更安全。

## 剩余参数与剩余实参

> 背景阅读：  
> [剩余参数](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Functions/rest_parameters)  
> [展开语法](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Spread_syntax)

### 剩余参数

除了使用可选参数或重载来让函数接受各种固定数量的参数之外，我们还可以使用*剩余参数*来定义接受*无限*数量参数的函数。

剩余参数出现在所有其他参数之后，并使用 `...` 语法：

```
function multiply(n: number, ...m: number[]) {
  return m.map((x) => n * x);
}
// 'a' gets value [10, 20, 30, 40]
const a = multiply(10, 1, 2, 3, 4);
```

在 TypeScript 中，这些参数的类型注解会隐式地是 `any[]` 而不是 `any`，并且给出的任何类型注解都必须是 `Array<T>` 或 `T[]` 的形式，或者是一个元组类型（我们稍后会学到）。

### 剩余实参

反过来，我们可以使用展开语法从一个可迭代对象（例如数组）*提供*数量可变的参数。
例如，数组的 `push` 方法接受任意数量的参数：

```
const arr1 = [1, 2, 3];
const arr2 = [4, 5, 6];
arr1.push(...arr2);
```

注意，一般而言，TypeScript 不会假定数组是不可变的。
这可能导致一些令人惊讶的行为：

```
// Inferred type is number[] -- "an array with zero or more numbers",
// not specifically two numbers
const args = [8, 5];
const angle = Math.atan2(...args);
```

针对这种情况的最佳修复方式在一定程度上取决于你的代码，但一般来说，`const` 上下文是最直接的解决方案：

```
// Inferred as 2-length tuple
const args = [8, 5] as const;
// OK
const angle = Math.atan2(...args);
```

在以较旧的运行时为目标时，使用剩余实参可能需要开启 [`downlevelIteration`](https://www.typescriptlang.org/tsconfig#downlevelIteration)。

## 参数解构

> 背景阅读：  
> [解构赋值](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Destructuring_assignment)

你可以使用参数解构，方便地将作为参数提供的对象解包到函数体中的一个或多个局部变量中。
在 JavaScript 中，它看起来像这样：

```
function sum({ a, b, c }) {
  console.log(a + b + c);
}
sum({ a: 10, b: 3, c: 9 });
```

对象的类型注解跟在解构语法之后：

```
function sum({ a, b, c }: { a: number; b: number; c: number }) {
  console.log(a + b + c);
}
```

这看起来可能有点冗长，但你在这里也可以使用命名类型：

```
// Same as prior example
type ABC = { a: number; b: number; c: number };
function sum({ a, b, c }: ABC) {
  console.log(a + b + c);
}
```

## 函数的可赋值性

### `void` 返回类型

函数的 `void` 返回类型可能产生一些不寻常但符合预期行为的情况。

返回类型为 `void` 的上下文类型**不会**强制函数**不**返回某些东西。换句话说，一个返回类型为 `void` 的上下文函数类型（`type voidFunc = () => void`）在实现时可以返回*任意*其他值，但该返回值会被忽略。

因此，下面这些 `() => void` 类型的实现都是有效的：

```
type voidFunc = () => void;
 
const f1: voidFunc = () => {
  return true;
};
 
const f2: voidFunc = () => true;
 
const f3: voidFunc = function () {
  return true;
};
```

而当把其中一个函数的返回值赋给另一个变量时，它会保留 `void` 类型：

```
const v1 = f1();
 
const v2 = f2();
 
const v3 = f3();
```

之所以存在这种行为，是为了让下面的代码有效，即使 `Array.prototype.push` 返回的是数字，而 `Array.prototype.forEach` 方法期望的是一个返回类型为 `void` 的函数。

```
const src = [1, 2, 3];
const dst = [0];
 
src.forEach((el) => dst.push(el));
```

还有一个需要注意的特殊情况：当函数字面量定义的返回类型为 `void` 时，该函数**不得**返回任何东西。

```
function f2(): void {
  // @ts-expect-error
  return true;
}
 
const f3 = function (): void {
  // @ts-expect-error
  return true;
};
```

关于 `void` 的更多信息，请参考这些其他文档条目：

* [常见问题 - 「为什么返回非 void 的函数可以赋值给返回 void 的函数？」](https://github.com/Microsoft/TypeScript/wiki/FAQ#why-are-functions-returning-non-void-assignable-to-function-returning-void)

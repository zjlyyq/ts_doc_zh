---
title: "类"
source: https://www.typescriptlang.org/docs/handbook/2/classes.html
translated: true
---

> 背景阅读：  
> [类（MDN）](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Classes)

TypeScript 完全支持 ES2015 中引入的 `class` 关键字。

与其他 JavaScript 语言特性一样，TypeScript 添加了类型注解和其他语法，使你能够表达类与其他类型之间的关系。

## 类成员

下面是一个最基本的类——空类：

```
class Point {}
```

这个类目前还没什么用，所以让我们开始添加一些成员。

### 字段

字段声明会在类上创建一个公共的可写属性：

```
class Point {
  x: number;
  y: number;
}
 
const pt = new Point();
pt.x = 0;
pt.y = 0;
```

与其他位置一样，类型注解是可选的，但如果未指定，则会是隐式的 `any`。

字段也可以有*初始化器*；当类被实例化时，它们会自动运行：

```
class Point {
  x = 0;
  y = 0;
}
 
const pt = new Point();
// Prints 0, 0
console.log(`${pt.x}, ${pt.y}`);
```

就像 `const`、`let` 和 `var` 一样，类属性的初始化器会被用来推断其类型：

```
const pt = new Point();
pt.x = "0";
```

#### `--strictPropertyInitialization`

[`strictPropertyInitialization`](https://www.typescriptlang.org/tsconfig#strictPropertyInitialization) 设置控制类字段是否需要在构造函数中初始化。

```
class BadGreeter {
  name: string;
}
```

```
class GoodGreeter {
  name: string;
 
  constructor() {
    this.name = "hello";
  }
}
```

请注意，字段必须*在构造函数本身中*初始化。
TypeScript 不会分析你从构造函数中调用的方法来检测初始化，因为派生类可能会重写这些方法，从而未能初始化成员。

如果你打算通过构造函数以外的方式明确初始化某个字段（例如，可能是某个外部库在替你填充类的一部分），你可以使用*明确赋值断言运算符* `!`：

```
class OKGreeter {
  // Not initialized, but no error
  name!: string;
}
```

### `readonly`

字段可以用 `readonly` 修饰符作为前缀。
这会阻止在构造函数之外对该字段赋值。

```
class Greeter {
  readonly name: string = "world";
 
  constructor(otherName?: string) {
    if (otherName !== undefined) {
      this.name = otherName;
    }
  }
 
  err() {
    this.name = "not ok";
  }
}
const g = new Greeter();
g.name = "also not ok";
```

### 构造函数

> 背景阅读：  
> [构造函数（MDN）](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Classes/constructor)

类的构造函数与函数非常相似。
你可以添加带类型注解、默认值和重载的参数：

```
class Point {
  x: number;
  y: number;
 
  // Normal signature with defaults
  constructor(x = 0, y = 0) {
    this.x = x;
    this.y = y;
  }
}
```

```
class Point {
  x: number = 0;
  y: number = 0;
 
  // Constructor overloads
  constructor(x: number, y: number);
  constructor(xy: string);
  constructor(x: string | number, y: number = 0) {
    // Code logic here
  }
}
```

类构造函数签名与函数签名之间只有几点区别：

* 构造函数不能有类型参数——类型参数属于外层类声明，我们稍后会学到
* 构造函数不能有返回类型注解——返回的始终是类实例类型

#### super 调用

和 JavaScript 中一样，如果你有基类，就需要在使用任何 `this.` 成员之前，在构造函数体中调用 `super();`：

```
class Base {
  k = 4;
}
 
class Derived extends Base {
  constructor() {
    // Prints a wrong value in ES5; throws exception in ES6
    console.log(this.k);
    super();
  }
}
```

在 JavaScript 中忘记调用 `super` 是一个很容易犯的错误，但 TypeScript 会在需要时提醒你。

### 方法

> 背景阅读：  
> [方法定义](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Functions/Method_definitions)

类上的函数属性被称为*方法*。
方法可以使用与函数和构造函数相同的所有类型注解：

```
class Point {
  x = 10;
  y = 10;
 
  scale(n: number): void {
    this.x *= n;
    this.y *= n;
  }
}
```

除了标准的类型注解之外，TypeScript 没有给方法添加任何其他新东西。

请注意，在方法体内部，仍然必须通过 `this.` 来访问字段和其他方法。
方法体中未限定的名称始终指向外围作用域中的某个东西：

```
let x: number = 0;
 
class C {
  x: string = "hello";
 
  m() {
    // This is trying to modify 'x' from line 1, not the class property
    x = "world";
  }
}
```

### Getter / Setter

类也可以有*访问器*：

```
class C {
  _length = 0;
  get length() {
    return this._length;
  }
  set length(value) {
    this._length = value;
  }
}
```

> 请注意，在 JavaScript 中，由字段支撑且没有额外逻辑的 get/set 对很少有用。
> 如果在 get/set 操作中不需要添加额外逻辑，直接暴露公共字段就可以了。

TypeScript 对访问器有一些特殊的推断规则：

* 如果有 `get` 但没有 `set`，该属性会自动成为 `readonly`
* 如果未指定 setter 参数的类型，则会从 getter 的返回类型推断出来

自 [TypeScript 4.3](https://devblogs.microsoft.com/typescript/announcing-typescript-4-3/) 以来，访问器可以使用不同的类型进行读取和设置。

```
class Thing {
  _size = 0;
 
  get size(): number {
    return this._size;
  }
 
  set size(value: string | number | boolean) {
    let num = Number(value);
 
    // Don't allow NaN, Infinity, etc
 
    if (!Number.isFinite(num)) {
      this._size = 0;
      return;
    }
 
    this._size = num;
  }
}
```

### 索引签名

类可以声明索引签名；其工作方式与其他对象类型的[索引签名](objects.md#index-signatures)相同：

```
class MyClass {
  [s: string]: boolean | ((s: string) => boolean);
 
  check(s: string) {
    return this[s] as boolean;
  }
}
```

由于索引签名类型还需要捕获方法的类型，因此很难有效地使用这些类型。
通常，最好把索引数据存储在其他地方，而不是存储在类实例本身上。

## 类的继承

像其他具有面向对象特性的语言一样，JavaScript 中的类可以从基类继承。

### `implements` 子句

你可以使用 `implements` 子句来检查某个类是否满足特定的 `interface`。
如果类未能正确实现它，就会报错：

```
interface Pingable {
  ping(): void;
}
 
class Sonar implements Pingable {
  ping() {
    console.log("ping!");
  }
}
 
class Ball implements Pingable {
  pong() {
    console.log("pong!");
  }
}
```

一个类也可以实现多个接口，例如 `class C implements A, B {`。

#### 注意事项

重要的是要理解，`implements` 子句只是检查该类是否可以被当作该接口类型使用。
它*完全*不会改变类或其方法的类型。
一个常见的错误来源是这样认为：`implements` 子句会改变类的类型——其实不会！

```
interface Checkable {
  check(name: string): boolean;
}
 
class NameChecker implements Checkable {
  check(s) {
    // Notice no error here
    return s.toLowerCase() === "ok";
  }
}
```

在这个例子中，我们可能期望 `s` 的类型会受到 `check` 的 `name: string` 参数的影响。
但并不会——`implements` 子句不会改变类体的检查方式或其类型推断。

类似地，实现带有可选属性的接口并不会创建该属性：

```
interface A {
  x: number;
  y?: number;
}
class C implements A {
  x = 0;
}
const c = new C();
c.y = 10;
```

### `extends` 子句

> 背景阅读：  
> [extends 关键字（MDN）](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Classes/extends)

类可以 `extend` 自一个基类。
派生类拥有其基类的所有属性和方法，并且还可以定义额外的成员。

```
class Animal {
  move() {
    console.log("Moving along!");
  }
}
 
class Dog extends Animal {
  woof(times: number) {
    for (let i = 0; i < times; i++) {
      console.log("woof!");
    }
  }
}
 
const d = new Dog();
// Base class method
d.move();
// Derived class method
d.woof(3);
```

#### 重写方法

> 背景阅读：  
> [super 关键字（MDN）](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/super)

派生类也可以重写基类的字段或属性。
你可以使用 `super.` 语法来访问基类的方法。
请注意，由于 JavaScript 类只是一个简单的查找对象，因此不存在"super 字段"这样的概念。

TypeScript 强制要求派生类始终是其基类的子类型。

例如，下面是一种合法的方法重写方式：

```
class Base {
  greet() {
    console.log("Hello, world!");
  }
}
 
class Derived extends Base {
  greet(name?: string) {
    if (name === undefined) {
      super.greet();
    } else {
      console.log(`Hello, ${name.toUpperCase()}`);
    }
  }
}
 
const d = new Derived();
d.greet();
d.greet("reader");
```

派生类遵循其基类的约定非常重要。
请记住，通过基类引用指向派生类实例是非常常见（而且总是合法！）的：

```
// Alias the derived instance through a base class reference
const b: Base = d;
// No problem
b.greet();
```

如果 `Derived` 没有遵循 `Base` 的约定会怎样？

```
class Base {
  greet() {
    console.log("Hello, world!");
  }
}
 
class Derived extends Base {
  // Make this parameter required
  greet(name: string) {
    console.log(`Hello, ${name.toUpperCase()}`);
  }
}
```

如果我们忽略错误强行编译这段代码，那么这个示例就会崩溃：

```
const b: Base = new Derived();
// Crashes because "name" will be undefined
b.greet();
```

#### 仅类型字段声明

当 `target >= ES2022` 或 [`useDefineForClassFields`](https://www.typescriptlang.org/tsconfig#useDefineForClassFields) 为 `true` 时，类字段会在父类构造函数完成后才初始化，覆盖父类设置的任何值。当你只想为继承的字段重新声明一个更精确的类型时，这可能会成为问题。要处理这些情况，你可以写 `declare`，向 TypeScript 表明这个字段声明不应产生任何运行时效果。

```
interface Animal {
  dateOfBirth: any;
}
 
interface Dog extends Animal {
  breed: any;
}
 
class AnimalHouse {
  resident: Animal;
  constructor(animal: Animal) {
    this.resident = animal;
  }
}
 
class DogHouse extends AnimalHouse {
  // Does not emit JavaScript code,
  // only ensures the types are correct
  declare resident: Dog;
  constructor(dog: Dog) {
    super(dog);
  }
}
```

#### 初始化顺序

JavaScript 类的初始化顺序在某些情况下可能令人惊讶。
让我们看看这段代码：

```
class Base {
  name = "base";
  constructor() {
    console.log("My name is " + this.name);
  }
}
 
class Derived extends Base {
  name = "derived";
}
 
// Prints "base", not "derived"
const d = new Derived();
```

这里发生了什么？

按照 JavaScript 的定义，类的初始化顺序是：

* 基类字段被初始化
* 基类构造函数运行
* 派生类字段被初始化
* 派生类构造函数运行

这意味着基类构造函数在其自身构造期间看到的是它自己的 `name` 值，因为派生类的字段初始化还没有运行。

#### 继承内置类型

> 注意：如果你不打算继承 `Array`、`Error`、`Map` 等内置类型，或者你的编译目标明确设置为 `ES6`/`ES2015` 或更高版本，可以跳过本节

在 ES2015 中，返回对象的构造函数会隐式地为 `super(...)` 的所有调用者替换 `this` 的值。
生成的构造函数代码有必要捕获 `super(...)` 的任何潜在返回值，并用它替换 `this`。

因此，继承 `Error`、`Array` 等类可能不再按预期工作。
这是因为 `Error`、`Array` 等类的构造函数使用 ECMAScript 6 的 `new.target` 来调整原型链；
然而，在 ECMAScript 5 中调用构造函数时，无法确保 `new.target` 的值。
其他降级编译器通常默认情况下也有同样的限制。

对于像下面这样的子类：

```
class MsgError extends Error {
  constructor(m: string) {
    super(m);
  }
  sayHello() {
    return "hello " + this.message;
  }
}
```

你可能会发现：

* 通过构造这些子类返回的对象上，方法可能是 `undefined`，因此调用 `sayHello` 会导致错误。
* 子类实例与其实例之间的 `instanceof` 会被破坏，因此 `(new MsgError()) instanceof MsgError` 将返回 `false`。

作为建议，你可以在任何 `super(...)` 调用之后立即手动调整原型。

```
class MsgError extends Error {
  constructor(m: string) {
    super(m);
 
    // Set the prototype explicitly.
    Object.setPrototypeOf(this, MsgError.prototype);
  }
 
  sayHello() {
    return "hello " + this.message;
  }
}
```

不过，`MsgError` 的任何子类也必须手动设置原型。
对于不支持 [`Object.setPrototypeOf`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object/setPrototypeOf) 的运行时，你或许可以改用 [`__proto__`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object/proto)。

遗憾的是，[这些变通方法在 Internet Explorer 10 及更早版本上不起作用](https://msdn.microsoft.com/en-us/library/s4esdbwz(v=vs.94).aspx)。
可以手动把原型上的方法复制到实例本身（即把 `MsgError.prototype` 复制到 `this`），但原型链本身无法修复。

## 成员可见性

你可以使用 TypeScript 来控制某些方法或属性是否对类外部的代码可见。

### `public`

类成员的默认可见性是 `public`。
`public` 成员可以在任何地方访问：

```
class Greeter {
  public greet() {
    console.log("hi!");
  }
}
const g = new Greeter();
g.greet();
```

由于 `public` 已经是默认的可见性修饰符，你完全*不必*在类成员上写出它，但出于风格/可读性的考虑可以选择写出来。

### `protected`

`protected` 成员只对声明它们的类的子类可见。

```
class Greeter {
  public greet() {
    console.log("Hello, " + this.getName());
  }
  protected getName() {
    return "hi";
  }
}
 
class SpecialGreeter extends Greeter {
  public howdy() {
    // OK to access protected member here
    console.log("Howdy, " + this.getName());
  }
}
const g = new SpecialGreeter();
g.greet(); // OK
g.getName();
```

#### `protected` 成员的暴露

派生类需要遵循其基类的约定，但可以选择以更多能力暴露基类的子类型。
这包括把 `protected` 成员变为 `public`：

```
class Base {
  protected m = 10;
}
class Derived extends Base {
  // No modifier, so default is 'public'
  m = 15;
}
const d = new Derived();
console.log(d.m); // OK
```

请注意，`Derived` 本来就能够自由读写 `m`，因此这并不会实质性地改变这种情况的"安全性"。
这里主要要注意的是，在派生类中，如果这种暴露并非有意为之，我们需要小心地重复写上 `protected` 修饰符。

#### 跨层级的 `protected` 访问

TypeScript 不允许在类层次结构中访问兄弟类的 `protected` 成员：

```
class Base {
  protected x: number = 1;
}
class Derived1 extends Base {
  protected x: number = 5;
}
class Derived2 extends Base {
  f1(other: Derived2) {
    other.x = 10;
  }
  f2(other: Derived1) {
    other.x = 10;
  }
}
```

这是因为在 `Derived2` 中访问 `x` 只应从 `Derived2` 的子类中进行才是合法的，而 `Derived1` 并不是其中之一。
此外，如果通过 `Derived1` 引用访问 `x` 是非法的（它当然应该是非法的！），那么通过基类引用访问它也不会让情况变好。

另请参阅[为什么我不能从派生类访问受保护的成员？](https://blogs.msdn.microsoft.com/ericlippert/2005/11/09/why-cant-i-access-a-protected-member-from-a-derived-class/)其中更详细地解释了 C# 对同一主题的理由。

### `private`

`private` 类似于 `protected`，但即使是子类也不允许访问该成员：

```
class Base {
  private x = 0;
}
const b = new Base();
// Can't access from outside the class
console.log(b.x);
```

```
class Derived extends Base {
  showX() {
    // Can't access in subclasses
    console.log(this.x);
  }
}
```

由于 `private` 成员对派生类不可见，派生类无法提高它们的可见性：

```
class Base {
  private x = 0;
}
class Derived extends Base {
  x = 1;
}
```

#### 跨实例的 `private` 访问

不同的面向对象编程语言对于同一类的不同实例是否可以访问彼此的 `private` 成员存在分歧。
Java、C#、C++、Swift 和 PHP 等语言允许这样做，而 Ruby 不允许。

TypeScript 确实允许跨实例的 `private` 访问：

```
class A {
  private x = 10;
 
  public sameAs(other: A) {
    // No error
    return other.x === this.x;
  }
}
```

#### 注意事项

与 TypeScript 类型系统的其他方面一样，`private` 和 `protected` [仅在类型检查期间强制生效](https://www.typescriptlang.org/play?removeComments=true&target=99&ts=4.3.4#code/PTAEGMBsEMGddAEQPYHNQBMCmVoCcsEAHPASwDdoAXLUAM1K0gwQFdZSA7dAKWkoDK4MkSoByBAGJQJLAwAeAWABQIUH0HDSoiTLKUaoUggAW+DHorUsAOlABJcQlhUy4KpACeoLJzrI8cCwMGxU1ABVPIiwhESpMZEJQTmR4lxFQaQxWMm4IZABbIlIYKlJkTlDlXHgkNFAAbxVQTIAjfABrAEEC5FZOeIBeUAAGAG5mmSw8WAroSFIqb2GAIjMiIk8VieVJ8Ar01ncAgAoASkaAXxVr3dUwGoQAYWpMHBgCYn1rekZmNg4eUi0Vi2icoBWJCsNBWoA6WE8AHcAiEwmBgTEtDovtDaMZQLM6PEoQZbA5wSk0q5SO4vD4-AEghZoJwLGYEIRwNBoqAzFRwCZCFUIlFMXECdSiAhId8YZgclx0PsiiVqOVOAAaUAFLAsxWgKiC35MFigfC0FKgSAVVDTSyk+W5dB4fplHVVR6gF7xJrKFotEk-HXIRE9PoDUDDcaTAPTWaceaLZYQlmoPBbHYx-KcQ7HPDnK43FQqfY5+IMDDISPJLCIuqoc47UsuUCofAME3Vzi1r3URvF5QV5A2STtPDdXqunZDgDaYlHnTDrrEAF0dm28B3mDZg6HJwN1+2-hg57ulwNV2NQGoZbjYfNrYiENBwEFaojFiZQK08C-4fFKTVCozWfTgfFgLkeT5AUqiAA)。

这意味着像 `in` 或简单的属性查找这样的 JavaScript 运行时构造仍然可以访问 `private` 或 `protected` 成员：

```
class MySafe {
  private secretKey = 12345;
}
```

```
// In a JavaScript file...
const s = new MySafe();
// Will print 12345
console.log(s.secretKey);
```

`private` 在类型检查期间还允许使用方括号表示法进行访问。这使得用 `private` 声明的字段在单元测试等场景中可能更容易访问，缺点在于这些字段是*软私有*的，并不严格强制隐私。

```
class MySafe {
  private secretKey = 12345;
}
 
const s = new MySafe();
 
// Not allowed during type checking
console.log(s.secretKey);
 
// OK
console.log(s["secretKey"]);
```

与 TypeScript 的 `private` 不同，JavaScript 的[私有字段](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Classes/Private_class_fields)（`#`）在编译后仍然是私有的，并且不提供前面提到的诸如方括号访问之类的逃生通道，因此它们是*硬私有*的。

```
class Dog {
  #barkAmount = 0;
  personality = "happy";
 
  constructor() {}
}
```

```
"use strict";
class Dog {
    #barkAmount = 0;
    personality = "happy";
    constructor() { }
}
 
```

当编译到 ES2021 或更低版本时，TypeScript 会使用 WeakMap 来代替 `#`。

```
"use strict";
var _Dog_barkAmount;
class Dog {
    constructor() {
        _Dog_barkAmount.set(this, 0);
        this.personality = "happy";
    }
}
_Dog_barkAmount = new WeakMap();
 
```

如果你需要保护类中的值免受恶意行为者的侵害，应使用提供硬运行时隐私的机制，例如闭包、WeakMap 或私有字段。请注意，这些在运行时增加的隐私检查可能会影响性能。

## 静态成员

> 背景阅读：  
> [静态成员（MDN）](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Classes/static)

类可以有 `static` 成员。
这些成员不与类的特定实例关联。
它们可以通过类构造函数对象本身来访问：

```
class MyClass {
  static x = 0;
  static printX() {
    console.log(MyClass.x);
  }
}
console.log(MyClass.x);
MyClass.printX();
```

静态成员也可以使用相同的 `public`、`protected` 和 `private` 可见性修饰符：

```
class MyClass {
  private static x = 0;
}
console.log(MyClass.x);
```

静态成员也会被继承：

```
class Base {
  static getGreeting() {
    return "Hello world";
  }
}
class Derived extends Base {
  myGreeting = Derived.getGreeting();
}
```

### 特殊的静态名称

覆盖 `Function` 原型上的属性通常是不安全/不可能的。
由于类本身就是可以用 `new` 调用的函数，某些 `static` 名称无法使用。
像 `name`、`length` 和 `call` 这样的函数属性不能有效定义为 `static` 成员：

```
class S {
  static name = "S!";
}
```

### 为什么没有静态类？

TypeScript（和 JavaScript）没有像 C# 那样名为 `static class` 的构造。

那些构造*之所以*存在，只是因为那些语言强制要求所有数据和函数都放在类里面；由于 TypeScript 没有这种限制，也就不需要它们。
只有一个实例的类在 JavaScript/TypeScript 中通常就表示为一个普通的*对象*。

例如，我们不需要 TypeScript 中的"静态类"语法，因为普通对象（甚至是顶层函数）同样可以胜任：

```
// Unnecessary "static" class
class MyStaticClass {
  static doSomething() {}
}
 
// Preferred (alternative 1)
function doSomething() {}
 
// Preferred (alternative 2)
const MyHelperObject = {
  dosomething() {},
};
```

## 类中的 `static` 块

静态块允许你编写一系列拥有自己作用域的语句，这些语句可以访问所在类中的私有字段。这意味着我们可以编写具备语句编写全部能力的初始化代码，不会泄漏变量，并且可以完全访问类的内部。

```
class Foo {
    static #count = 0;
 
    get count() {
        return Foo.#count;
    }
 
    static {
        try {
            const lastInstances = loadLastInstances();
            Foo.#count += lastInstances.length;
        }
        catch {}
    }
}
```

## 泛型类

类与接口非常相似，也可以是泛型的。
当用 `new` 实例化泛型类时，其类型参数的推断方式与函数调用相同：

```
class Box<Type> {
  contents: Type;
  constructor(value: Type) {
    this.contents = value;
  }
}
 
const b = new Box("hello!");
```

类可以像接口一样使用泛型约束和默认值。

### 静态成员中的类型参数

这段代码是不合法的，但原因可能并不明显：

```
class Box<Type> {
  static defaultValue: Type;
}
```

请记住，类型总是被完全擦除的！
在运行时，只有*一个* `Box.defaultValue` 属性槽。
这意味着设置 `Box<string>.defaultValue`（如果可能的话）也会*同时*改变 `Box<number>.defaultValue`——这并不好。
泛型类的 `static` 成员永远不能引用该类的类型参数。

## 类中运行时的 `this`

> 背景阅读：  
> [this 关键字（MDN）](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/this)

重要的是要记住，TypeScript 不会改变 JavaScript 的运行时行为，而 JavaScript 多少有些因其一些奇特的运行时行为而闻名。

JavaScript 对 `this` 的处理确实不同寻常：

```
class MyClass {
  name = "MyClass";
  getName() {
    return this.name;
  }
}
const c = new MyClass();
const obj = {
  name: "obj",
  getName: c.getName,
};
 
// Prints "obj", not "MyClass"
console.log(obj.getName());
```

长话短说，默认情况下，函数内部 `this` 的值取决于*函数是如何被调用的*。
在这个例子中，由于函数是通过 `obj` 引用调用的，其 `this` 的值是 `obj`，而不是类实例。

这很少是你想要的结果！
TypeScript 提供了一些方法来缓解或防止这类错误。

### 箭头函数

> 背景阅读：  
> [箭头函数（MDN）](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Functions/Arrow_functions)

如果你有一个函数，它经常会以丢失 `this` 上下文的方式被调用，那么使用箭头函数属性而不是方法定义是合理的：

```
class MyClass {
  name = "MyClass";
  getName = () => {
    return this.name;
  };
}
const c = new MyClass();
const g = c.getName;
// Prints "MyClass" instead of crashing
console.log(g());
```

这有一些权衡：

* `this` 的值在运行时保证是正确的，即使对于未经 TypeScript 检查的代码也是如此
* 这会占用更多内存，因为每个类实例都会拥有以这种方式定义的每个函数的自己的副本
* 你不能在派生类中使用 `super.getName`，因为原型链中没有可以从中获取基类方法的条目

### `this` 参数

在方法或函数定义中，名为 `this` 的首个参数在 TypeScript 中有特殊含义。
这些参数会在编译期间被擦除：

```
// TypeScript input with 'this' parameter
function fn(this: SomeType, x: number) {
  /* ... */
}
```

```
// JavaScript output
function fn(x) {
  /* ... */
}
```

TypeScript 会检查调用带 `this` 参数的函数时是否使用了正确的上下文。
除了使用箭头函数，我们还可以在方法定义中添加 `this` 参数，以静态强制该方法被正确调用：

```
class MyClass {
  name = "MyClass";
  getName(this: MyClass) {
    return this.name;
  }
}
const c = new MyClass();
// OK
c.getName();
 
// Error, would crash
const g = c.getName;
console.log(g());
```

这种方法做出的权衡与箭头函数方案相反：

* JavaScript 调用者仍可能在未意识到的情况下错误地使用该类的类方法
* 每个类定义只分配一个函数，而不是每个类实例分配一个
* 基类方法的定义仍然可以通过 `super` 调用。

## `this` 类型

在类中，一个名为 `this` 的特殊类型会*动态地*引用当前类的类型。
让我们看看它有什么用：

```
class Box {
  contents: string = "";
  set(value: string) {
    this.contents = value;
    return this;
  }
}
```

在这里，TypeScript 推断 `set` 的返回类型是 `this`，而不是 `Box`。
现在让我们创建一个 `Box` 的子类：

```
class ClearableBox extends Box {
  clear() {
    this.contents = "";
  }
}
 
const a = new ClearableBox();
const b = a.set("hello");
```

你也可以在参数类型注解中使用 `this`：

```
class Box {
  content: string = "";
  sameAs(other: this) {
    return other.content === this.content;
  }
}
```

这与写 `other: Box` 不同——如果你有一个派生类，它的 `sameAs` 方法现在只接受同一个派生类的其他实例：

```
class Box {
  content: string = "";
  sameAs(other: this) {
    return other.content === this.content;
  }
}
 
class DerivedBox extends Box {
  otherContent: string = "?";
}
 
const base = new Box();
const derived = new DerivedBox();
derived.sameAs(base);
```

### 基于 `this` 的类型保护

你可以在类和接口中方法的返回位置使用 `this is Type`。
当与类型收窄（例如 `if` 语句）结合使用时，目标对象的类型会被收窄为指定的 `Type`。

```
class FileSystemObject {
  isFile(): this is FileRep {
    return this instanceof FileRep;
  }
  isDirectory(): this is Directory {
    return this instanceof Directory;
  }
  isNetworked(): this is Networked & this {
    return this.networked;
  }
  constructor(public path: string, private networked: boolean) {}
}
 
class FileRep extends FileSystemObject {
  constructor(path: string, public content: string) {
    super(path, false);
  }
}
 
class Directory extends FileSystemObject {
  children: FileSystemObject[];
}
 
interface Networked {
  host: string;
}
 
const fso: FileSystemObject = new FileRep("foo/bar.txt", "foo");
 
if (fso.isFile()) {
  fso.content;
} else if (fso.isDirectory()) {
  fso.children;
} else if (fso.isNetworked()) {
  fso.host;
}
```

基于 `this` 的类型保护的一个常见用例是允许对某个字段进行延迟验证。例如，当 `hasValue` 已被验证为 true 时，这种情况会从 box 内保存的值中去除 `undefined`：

```
class Box<T> {
  value?: T;
 
  hasValue(): this is { value: T } {
    return this.value !== undefined;
  }
}
 
const box = new Box<string>();
box.value = "Gameboy";
 
box.value;
 
if (box.hasValue()) {
  box.value;
}
```

## 参数属性

TypeScript 提供了一种特殊语法，可以把构造函数参数转换为具有相同名称和值的类属性。
这些被称为*参数属性*，通过在构造函数参数前加上可见性修饰符 `public`、`private`、`protected` 或 `readonly` 之一来创建。
生成的字段会带有这些修饰符：

```
class Params {
  constructor(
    public readonly x: number,
    protected y: number,
    private z: number
  ) {
    // No body necessary
  }
}
const a = new Params(1, 2, 3);
console.log(a.x);
console.log(a.z);
```

## 类表达式

> 背景阅读：  
> [类表达式（MDN）](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/class)

类表达式与类声明非常相似。
唯一真正的区别是类表达式不需要名称，不过我们可以通过它们最终绑定到的任何标识符来引用它们：

```
const someClass = class<Type> {
  content: Type;
  constructor(value: Type) {
    this.content = value;
  }
};
 
const m = new someClass("Hello, world");
```

## 构造签名

JavaScript 类使用 `new` 运算符来实例化。给定类本身的类型，[InstanceType](../utility-types.md#instancetypetype) 工具类型就模拟了这一操作。

```
class Point {
  createdAt: number;
  x: number;
  y: number
  constructor(x: number, y: number) {
    this.createdAt = Date.now()
    this.x = x;
    this.y = y;
  }
}
type PointInstance = InstanceType<typeof Point>
 
function moveRight(point: PointInstance) {
  point.x += 5;
}
 
const point = new Point(3, 4);
moveRight(point);
point.x; // => 8
```

## `abstract` 类与成员

TypeScript 中的类、方法和字段可以是*抽象的*。

*抽象方法*或*抽象字段*是指没有提供实现的成员。
这些成员必须存在于*抽象类*中，而抽象类不能被直接实例化。

抽象类的作用是作为那些确实实现了所有抽象成员的子类的基类。
当一个类没有任何抽象成员时，就说它是*具体的*。

让我们看一个例子：

```
abstract class Base {
  abstract getName(): string;
 
  printName() {
    console.log("Hello, " + this.getName());
  }
}
 
const b = new Base();
```

我们不能用 `new` 实例化 `Base`，因为它是抽象的。
相反，我们需要创建一个派生类并实现抽象成员：

```
class Derived extends Base {
  getName() {
    return "world";
  }
}
 
const d = new Derived();
d.printName();
```

请注意，如果我们忘记实现基类的抽象成员，就会得到一个错误：

```
class Derived extends Base {
  // forgot to do anything
}
```

### 抽象构造签名

有时你希望接受某个类构造函数，它产生一个派生自某个抽象类的类的实例。

例如，你可能想编写这样的代码：

```
function greet(ctor: typeof Base) {
  const instance = new ctor();
  instance.printName();
}
```

TypeScript 正确地告诉你，你正试图实例化一个抽象类。
毕竟，根据 `greet` 的定义，编写下面这段代码是完全合法的，而它最终会构造一个抽象类：

```
// Bad!
greet(Base);
```

相反，你希望编写一个接受具有构造签名的东西的函数：

```
function greet(ctor: new () => Base) {
  const instance = new ctor();
  instance.printName();
}
greet(Derived);
greet(Base);
```

现在 TypeScript 会正确地告诉你哪些类构造函数可以被调用——`Derived` 可以，因为它是具体的，而 `Base` 不行。

## 类之间的关系

在大多数情况下，TypeScript 中的类是按结构进行比较的，与其他类型一样。

例如，这两个类可以互相替代使用，因为它们是相同的：

```
class Point1 {
  x = 0;
  y = 0;
}
 
class Point2 {
  x = 0;
  y = 0;
}
 
// OK
const p: Point1 = new Point2();
```

类似地，即使没有显式的继承关系，类之间也存在子类型关系：

```
class Person {
  name: string;
  age: number;
}
 
class Employee {
  name: string;
  age: number;
  salary: number;
}
 
// OK
const p: Person = new Employee();
```

这听起来很简单，但有几种情况看起来比其他情况更奇怪。

空类没有任何成员。
在结构化类型系统中，没有成员的类型通常是其他任何类型的父类型。
因此，如果你写了一个空类（别这么做！），任何东西都可以用来替代它：

```
class Empty {}
 
function fn(x: Empty) {
  // can't do anything with 'x', so I won't
}
 
// All OK!
fn(window);
fn({});
fn(fn);
```

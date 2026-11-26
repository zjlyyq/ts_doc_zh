---
title: "类型兼容性"
source: https://www.typescriptlang.org/docs/handbook/type-compatibility.html
translated: true
---

TypeScript 中的类型兼容性基于结构化子类型。
结构化类型是一种仅根据类型的成员来建立类型之间关系的方式。
这与名义类型形成对比。
请看下面的代码：

```
interface Pet {
  name: string;
}

class Dog {
  name: string;
}

let pet: Pet;
// OK, because of structural typing
pet = new Dog();
```

在 C# 或 Java 这类名义类型语言中，等价的代码会报错，因为 `Dog` 类没有显式声明自己是 `Pet` 接口的实现。

TypeScript 的结构化类型系统是根据 JavaScript 代码的典型写法设计的。
由于 JavaScript 广泛使用匿名对象（如函数表达式和对象字面量），用结构化类型系统而非名义类型系统来表示 JavaScript 库中常见的各种关系要自然得多。

## 关于可靠性的说明

TypeScript 的类型系统允许某些在编译时无法确定是否安全的操作。当类型系统具有这种特性时，就称它是“不可靠的”（not sound）。TypeScript 允许不可靠行为的地方都经过仔细考量，在本文档中我们将说明这些地方发生在哪里，以及背后的驱动场景。

## 入门

TypeScript 结构化类型系统的基本规则是：如果 `y` 至少具有与 `x` 相同的成员，那么 `x` 就与 `y` 兼容。例如，请看下面这段代码，其中有一个名为 `Pet` 的接口，它具有 `name` 属性：

```
interface Pet {
  name: string;
}

let pet: Pet;
// dog's inferred type is { name: string; owner: string; }
let dog = { name: "Lassie", owner: "Rudd Weatherwax" };
pet = dog;
```

要检查 `dog` 能否赋值给 `pet`，编译器会检查 `pet` 的每个属性，在 `dog` 中找到对应的兼容属性。
在这个例子里，`dog` 必须有一个名为 `name` 的成员且类型为 string。它确实有，因此允许该赋值。

检查函数调用参数时也使用同样的赋值规则：

```
interface Pet {
  name: string;
}

let dog = { name: "Lassie", owner: "Rudd Weatherwax" };

function greet(pet: Pet) {
  console.log("Hello, " + pet.name);
}
greet(dog); // OK
```

注意，`dog` 有一个额外的 `owner` 属性，但这不会产生错误。
检查兼容性时只考虑目标类型（这里是 `Pet`）的成员。这个比较过程会递归进行，
逐一探查每个成员及其子成员的类型。

但要注意，对象字面量[只能指定已知属性](2/objects.md#excess-property-checks)。
例如，由于我们显式指定了 `dog` 的类型为 `Pet`，下面的代码是无效的：

```
let dog: Pet = { name: "Lassie", owner: "Rudd Weatherwax" }; // Error
```

## 比较两个函数

虽然比较基本类型和对象类型相对简单，但什么样的函数应被视为兼容则稍微复杂一些。
让我们从一个基本示例开始：两个函数仅在参数列表上有所不同：

```
let x = (a: number) => 0;
let y = (b: number, s: string) => 0;

y = x; // OK
x = y; // Error
```

要检查 `x` 能否赋值给 `y`，我们先看参数列表。
`x` 中的每个参数都必须在 `y` 中有一个类型兼容的对应参数。
注意，参数的名称不予考虑，只考虑类型。
在这个例子里，`x` 的每个参数在 `y` 中都有对应的兼容参数，因此允许该赋值。

第二个赋值是错误的，因为 `y` 有一个必需的第二参数而 `x` 没有，所以不允许该赋值。

你可能会好奇，为什么我们允许像 `y = x` 这样“丢弃”参数。
允许这种赋值的原因是，在 JavaScript 中忽略多余的函数参数其实相当常见。
例如，`Array#forEach` 为回调函数提供三个参数：数组元素、其索引以及包含该元素的数组。
尽管如此，提供一个只使用第一个参数的回调非常有用：

```
let items = [1, 2, 3];

// Don't force these extra parameters
items.forEach((item, index, array) => console.log(item));

// Should be OK!
items.forEach((item) => console.log(item));
```

现在让我们看看返回类型是如何处理的，用两个仅在返回类型上有所不同的函数为例：

```
let x = () => ({ name: "Alice" });
let y = () => ({ name: "Alice", location: "Seattle" });

x = y; // OK
y = x; // Error, because x() lacks a location property
```

类型系统强制要求源函数的返回类型是目标类型返回类型的子类型。

### 函数参数的双变性

比较函数参数的类型时，只要源参数可赋值给目标参数，或反之，赋值就会成功。
这是不可靠的，因为调用方最终可能拿到一个接受更具体类型的函数，却用一个更不具体的类型去调用它。
在实践中，这类错误很少见，而允许这种做法可以支持许多常见的 JavaScript 模式。简单示例如下：

```
enum EventType {
  Mouse,
  Keyboard,
}

interface Event {
  timestamp: number;
}
interface MyMouseEvent extends Event {
  x: number;
  y: number;
}
interface MyKeyEvent extends Event {
  keyCode: number;
}

function listenEvent(eventType: EventType, handler: (n: Event) => void) {
  /* ... */
}

// Unsound, but useful and common
listenEvent(EventType.Mouse, (e: MyMouseEvent) => console.log(e.x + "," + e.y));

// Undesirable alternatives in presence of soundness
listenEvent(EventType.Mouse, (e: Event) =>
  console.log((e as MyMouseEvent).x + "," + (e as MyMouseEvent).y)
);
listenEvent(EventType.Mouse, ((e: MyMouseEvent) =>
  console.log(e.x + "," + e.y)) as (e: Event) => void);

// Still disallowed (clear error). Type safety enforced for wholly incompatible types
listenEvent(EventType.Mouse, (e: number) => console.log(e));
```

你可以通过编译器标志 [`strictFunctionTypes`](https://www.typescriptlang.org/tsconfig#strictFunctionTypes) 让 TypeScript 在这种情况下报错。

### 可选参数与剩余参数

比较函数兼容性时，可选参数和必需参数可以互换。
源类型中多余的可选参数不会报错，目标类型中在源类型里没有对应参数的可选参数也不会报错。

当函数带有剩余参数时，它会被视为一系列无限多的可选参数。

从类型系统的角度看这是不可靠的，但从运行时的角度看，可选参数的概念通常并没有得到很好的强制，因为对大多数函数来说，在该位置传入 `undefined` 是等价的。

其驱动示例是一种常见模式：函数接受一个回调，并用某个（对程序员来说）可预测但（对类型系统来说）未知数量的参数来调用它：

```
function invokeLater(args: any[], callback: (...args: any[]) => void) {
  /* ... Invoke callback with 'args' ... */
}

// Unsound - invokeLater "might" provide any number of arguments
invokeLater([1, 2], (x, y) => console.log(x + ", " + y));

// Confusing (x and y are actually required) and undiscoverable
invokeLater([1, 2], (x?, y?) => console.log(x + ", " + y));
```

### 带重载的函数

当一个函数带有重载时，目标类型中的每个重载都必须在源类型中有一个兼容的签名与之匹配。
这确保源函数可以在与目标函数相同的所有场景中调用。

## 枚举

枚举与数字兼容，数字也与枚举兼容。来自不同枚举类型的枚举值被认为不兼容。例如，

```
enum Status {
  Ready,
  Waiting,
}
enum Color {
  Red,
  Blue,
  Green,
}

let status = Status.Ready;
status = Color.Green; // Error
```

## 类

类的工作方式与对象字面量类型和接口类似，但有一个例外：它们同时具有静态类型和实例类型。
比较两个类类型的对象时，只比较实例的成员。
静态成员和构造函数不影响兼容性。

```
class Animal {
  feet: number;
  constructor(name: string, numFeet: number) {}
}

class Size {
  feet: number;
  constructor(numFeet: number) {}
}

let a: Animal;
let s: Size;

a = s; // OK
s = a; // OK
```

### 类中的私有成员和受保护成员

类中的私有成员和受保护成员会影响其兼容性。
检查类的实例的兼容性时，如果目标类型包含私有成员，那么源类型也必须包含源自同一个类的私有成员。
对于带有受保护成员的实例，同样如此。
这使得一个类可以与其超类赋值兼容，但*不能*与那些虽然形状相同、却来自不同继承层次的类赋值兼容。

## 泛型

因为 TypeScript 是结构化类型系统，所以只有当类型参数作为成员类型的一部分被使用时，才会影响最终的类型。例如，

```
interface Empty<T> {}
let x: Empty<number>;
let y: Empty<string>;

x = y; // OK, because y matches structure of x
```

在上面，`x` 和 `y` 是兼容的，因为它们的结构没有以区分性的方式使用类型参数。
给 `Empty<T>` 添加一个成员后再看这个例子，就能明白其中的原理：

```
interface NotEmpty<T> {
  data: T;
}
let x: NotEmpty<number>;
let y: NotEmpty<string>;

x = y; // Error, because x and y are not compatible
```

这样，指定了类型参数的泛型类型就像非泛型类型一样工作。

对于没有指定类型参数的泛型类型，兼容性检查时会用 `any` 代替所有未指定的类型参数。
然后像非泛型情况一样检查所得类型的兼容性。

例如，

```
let identity = function <T>(x: T): T {
  // ...
};

let reverse = function <U>(y: U): U {
  // ...
};

identity = reverse; // OK, because (x: any) => any matches (y: any) => any
```

## 高级主题

### 子类型与赋值

到目前为止，我们一直使用“兼容”这个词，它并不是语言规范中定义的术语。
在 TypeScript 中，有两种兼容性：子类型兼容和赋值兼容。
它们的区别仅在于，赋值兼容在子类型兼容的基础上扩展了一些规则，允许与 `any` 之间以及与具有对应数值的 `enum` 之间相互赋值。

语言中的不同位置会根据情况使用这两种兼容性机制之一。
就实际目的而言，类型兼容性由赋值兼容性决定，即使在 `implements` 和 `extends` 子句的情况下也是如此。

## `any`、`unknown`、`object`、`void`、`undefined`、`null` 和 `never` 的可赋值性

下表总结了若干抽象类型之间的可赋值性。
行表示各方可以赋值给什么，列表示什么可以赋值给它们。
“✓” 表示只有在 [`strictNullChecks`](https://www.typescriptlang.org/tsconfig#strictNullChecks) 关闭时才兼容的组合。

|  | any | unknown | object | void | undefined | null | never |
| --- | --- | --- | --- | --- | --- | --- | --- |
| any → |  | ✓ | ✓ | ✓ | ✓ | ✓ | ✕ |
| unknown → | ✓ |  | ✕ | ✕ | ✕ | ✕ | ✕ |
| object → | ✓ | ✓ |  | ✕ | ✕ | ✕ | ✕ |
| void → | ✓ | ✓ | ✕ |  | ✕ | ✕ | ✕ |
| undefined → | ✓ | ✓ | ✓ | ✓ |  | ✓ | ✕ |
| null → | ✓ | ✓ | ✓ | ✓ | ✓ |  | ✕ |
| never → | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |  |

重申[基础知识](2/basic-types.md)：

* 所有类型都可以赋值给自身。
* 就可赋值给它们的类型而言，`any` 和 `unknown` 相同；区别在于 `unknown` 不能赋值给除 `any` 以外的任何类型。
* `unknown` 和 `never` 就像彼此的逆。
  所有类型都可以赋值给 `unknown`，`never` 可以赋值给所有类型。
  没有任何类型可以赋值给 `never`，`unknown` 不能赋值给任何类型（`any` 除外）。
* `void` 不能与任何其他类型相互赋值，以下例外除外：`any`、`unknown`、`never`、`undefined` 和 `null`（如果 [`strictNullChecks`](https://www.typescriptlang.org/tsconfig#strictNullChecks) 关闭，详情见表）。
* 当 [`strictNullChecks`](https://www.typescriptlang.org/tsconfig#strictNullChecks) 关闭时，`null` 和 `undefined` 类似于 `never`：可以赋值给大多数类型，但大多数类型不能赋值给它们。
  它们彼此可以相互赋值。
* 当 [`strictNullChecks`](https://www.typescriptlang.org/tsconfig#strictNullChecks) 开启时，`null` 和 `undefined` 的行为更像 `void`：不能与任何其他类型相互赋值，除了 `any`、`unknown` 和 `void`（`undefined` 始终可以赋值给 `void`）。

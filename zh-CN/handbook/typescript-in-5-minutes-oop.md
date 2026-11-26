---
title: "面向 Java/C# 程序员的 TypeScript"
source: https://www.typescriptlang.org/docs/handbook/typescript-in-5-minutes-oop.html
translated: true
---

对于习惯了 C# 和 Java 这类静态类型语言的程序员来说，TypeScript 是一个很受欢迎的选择。

TypeScript 的类型系统提供了许多相同的好处，比如更好的代码补全、更早发现错误，以及程序各部分之间更清晰的沟通。
虽然 TypeScript 为这些开发者提供了许多熟悉的特性，但值得退一步看看 JavaScript（以及因此而来的 TypeScript）与传统面向对象（OOP）语言有何不同。
理解这些差异将帮助你写出更好的 JavaScript 代码，并避免那些从 C#/Java 直接转向 TypeScript 的程序员常会落入的陷阱。

## 同时学习 JavaScript

如果你已经熟悉 JavaScript，但主要是一名 Java 或 C# 程序员，那么这个介绍性页面可以帮助解释一些你容易产生的常见误解和陷阱。
TypeScript 建模类型的某些方式与 Java 或 C# 相当不同，在学习 TypeScript 时牢记这些很重要。

如果你是一名 Java 或 C# 程序员，总体上对 JavaScript 还很陌生，我们建议你先学习一点*不带类型*的 JavaScript，以理解 JavaScript 的运行时行为。
因为 TypeScript 不会改变代码的*运行*方式，你仍然必须学习 JavaScript 的工作原理，才能写出真正能做事的代码！

重要的是要记住，TypeScript 使用与 JavaScript 相同的*运行时*，因此任何关于如何实现特定运行时行为（把字符串转换为数字、显示警告、把文件写入磁盘等）的资源，对 TypeScript 程序同样完全适用。
不要把自己局限于 TypeScript 专属的资源！

## 重新思考类

C# 和 Java 可以称之为*强制 OOP* 语言。
在这些语言中，*类*是代码组织的基本单元，也是运行时所有数据*和*行为的基本容器。
把所有功能和数据都强制放在类中，对某些问题来说可能是一个不错的领域模型，但并非每个领域都*需要*用这种方式来表示。

### 自由函数与数据

在 JavaScript 中，函数可以出现在任何地方，数据也可以自由传递，而不必放在预定义的 `class` 或 `struct` 中。
这种灵活性极其强大。
在 JavaScript 中，“自由”函数（那些不与类相关联的函数）直接处理数据、而不依赖隐含的 OOP 层级，往往是编写程序时更受青睐的模式。

### 静态类

此外，C# 和 Java 中的某些结构，比如单例和静态类，在 TypeScript 中是不必要的。

## TypeScript 中的 OOP

话虽如此，你仍然可以使用类，只要你喜欢！
有些问题非常适合用传统的 OOP 层级来解决，而 TypeScript 对 JavaScript 类的支持会让这些模型更加强大。
TypeScript 支持许多常见模式，比如实现接口、继承和静态方法。

我们会在本指南后面讨论类。

## 重新思考类型

TypeScript 对*类型*的理解实际上与 C# 或 Java 相当不同。
我们来探讨一些差异。

### 名义的具体化类型系统

在 C# 或 Java 中，任何给定的值或对象都有一个确切的类型——要么是 `null`，要么是原始类型，要么是一个已知的类类型。
我们可以调用 `value.GetType()` 或 `value.getClass()` 这样的方法来查询运行时的确切类型。
这个类型的定义位于某个地方的某个类中，带有某个名称，而且除非存在显式的继承关系或共同实现的接口，否则我们不能把两个形状相似的类互相替代使用。

这些方面描述的是一个*具体化的、名义的*类型系统。
我们在代码中编写的类型在运行时是存在的，而且类型之间是通过声明而不是结构来关联的。

### 作为集合的类型

在 C# 或 Java 中，把运行时类型与其编译时声明看作一一对应关系是有意义的。

在 TypeScript 中，最好把类型看作一组具有某种共同点的*值的集合*。
因为类型只是集合，一个特定的值可以同时属于*许多*集合。

一旦你开始把类型看作集合，某些操作就会变得非常自然。
例如，在 C# 中，要传递一个*要么是* `string` *要么是* `int` 的值很别扭，因为没有一个单一的类型能表示这种值。

在 TypeScript 中，一旦你意识到每个类型都只是一个集合，这就变得非常自然。
如何描述一个既属于 `string` 集合又属于 `number` 集合的值呢？
它就是属于这两个集合的*并集*：`string | number`。

TypeScript 提供了许多以集合论方式处理类型的机制，如果你把类型看作集合，就会发现它们更加直观。

### 被擦除的结构化类型

在 TypeScript 中，对象*并不*属于某个单一的确切类型。
例如，如果我们构造一个对象，它满足某个接口，那么即使两者之间没有声明层面的关系，我们也可以在这个接口被期望的地方使用该对象。

```
interface Pointlike {
  x: number;
  y: number;
}
interface Named {
  name: string;
}
 
function logPoint(point: Pointlike) {
  console.log("x = " + point.x + ", y = " + point.y);
}
 
function logName(x: Named) {
  console.log("Hello, " + x.name);
}
 
const obj = {
  x: 0,
  y: 0,
  name: "Origin",
};
 
logPoint(obj);
logName(obj);
```

TypeScript 的类型系统是*结构化的*，而不是名义的：我们可以把 `obj` 当作 `Pointlike` 使用，因为它有 `x` 和 `y` 属性，且两者都是数字。
类型之间的关系由它们包含的属性决定，而不是由它们是否声明了某种特定关系决定。

TypeScript 的类型系统也*不是具体化的*：在运行时没有任何东西能告诉我们 `obj` 是 `Pointlike`。
事实上，`Pointlike` 类型在运行时*不以任何形式*存在。

回到*作为集合的类型*这一思路，我们可以把 `obj` 看作同时是 `Pointlike` 值集合和 `Named` 值集合的成员。

### 结构化类型的后果

OOP 程序员常常会对结构化类型的两个特定方面感到惊讶。

#### 空类型

首先是*空类型*似乎出乎意料：

```
class Empty {}
 
function fn(arg: Empty) {
  // do something?
}
 
// No error, but this isn't an 'Empty' ?
fn({ k: 10 });
```

TypeScript 通过检查所提供的参数是否是一个有效的 `Empty`，来判断这里对 `fn` 的调用是否有效。
它通过检查 `{ k: 10 }` 和 `class Empty { }` 的*结构*来做到这一点。
我们可以看到 `{ k: 10 }` 拥有 `Empty` 所拥有的*全部*属性，因为 `Empty` 没有任何属性。
因此，这是一个有效的调用！

这可能看起来令人惊讶，但归根结底，它与名义 OOP 语言中强制实施的关系非常相似。
子类不能*移除*基类的属性，因为这样做会破坏派生类与其基类之间自然的子类型关系。
结构化类型系统只是通过用“具有兼容类型的属性”来描述子类型，隐式地识别出这种关系。

#### 相同的类型

另一个常见的惊讶来源来自相同的类型：

```
class Car {
  drive() {
    // hit the gas
  }
}
class Golfer {
  drive() {
    // hit the ball far
  }
}

// No error?
let w: Car = new Golfer();
```

同样，这也不是错误，因为这些类的*结构*是相同的。
虽然这看起来可能造成混淆，但在实践中，本不应相关的相同类并不常见。

我们会在“类”一章中学习更多关于类之间如何关联的内容。

### 反射

OOP 程序员习惯于能够查询任何值的类型，哪怕是泛型值：

```
// C#
static void LogType<T>() {
    Console.WriteLine(typeof(T).Name);
}
```

由于 TypeScript 的类型系统是完全擦除的，像泛型类型参数实例化这样的信息在运行时是不可用的。

JavaScript 确实有一些有限的原语，比如 `typeof` 和 `instanceof`，但请记住，这些运算符仍然是在类型擦除后的输出代码中所存在的值上工作。
例如，`typeof (new Car())` 会是 `"object"`，而不是 `Car` 或 `"Car"`。

## 下一步

上面简要概述了日常 TypeScript 中使用的语法和工具。从这里开始，你可以：

* 完整阅读手册[从头到尾](intro.md)
* 探索 [Playground 示例](https://www.typescriptlang.org/play#show-examples)

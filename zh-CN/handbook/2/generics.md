---
title: "泛型"
source: https://www.typescriptlang.org/docs/handbook/2/generics.html
translated: true
---

软件工程的一个重要部分是构建不仅具有定义良好且一致的 API，而且还可复用的组件。
能够处理当下数据以及未来数据的组件，将为你提供构建大型软件系统的最灵活能力。

在 C# 和 Java 等语言中，用于创建可复用组件的工具箱里，主要工具之一就是*泛型*，即能够创建一个可以适用于多种类型而非单一类型的组件。
这让使用者能够使用这些组件，并代入他们自己的类型。

## 泛型的 Hello World

首先，我们来看看泛型的 “hello world”：恒等函数。
恒等函数是一个会将传入的内容原样返回的函数。
你可以把它类比为 `echo` 命令。

如果没有泛型，我们要么必须给恒等函数指定一个具体的类型：

```
function identity(arg: number): number {
  return arg;
}
```

或者，我们可以使用 `any` 类型来描述恒等函数：

```
function identity(arg: any): any {
  return arg;
}
```

虽然使用 `any` 确实具有通用性，因为它会让函数接受任意且所有类型的 `arg`，但实际上当函数返回时，我们丢失了关于该类型原本是什么的信息。
如果我们传入的是一个数字，我们唯一知道的信息就是可能返回任意类型。

相反，我们需要一种捕获参数类型的方式，以便同时用它来表示返回值的类型。
在这里，我们将使用*类型变量*，这是一种特殊的变量，它作用于类型而非值。

```
function identity<Type>(arg: Type): Type {
  return arg;
}
```

现在，我们为恒等函数添加了一个类型变量 `Type`。
这个 `Type` 让我们能够捕获使用者提供的类型（例如 `number`），以便之后使用这些信息。
这里，我们再次使用 `Type` 作为返回类型。仔细观察可以发现，参数和返回值使用的是同一个类型。
这让我们能够把类型信息从函数的一端传入，再从另一端传出。

我们说这个版本的 `identity` 函数是泛型的，因为它能适用于一系列类型。
与使用 `any` 不同，它和第一个使用数字作为参数和返回类型的 `identity` 函数一样精确（也就是说，它不会丢失任何信息）。

写好泛型恒等函数后，我们可以用两种方式调用它。
第一种方式是把所有参数（包括类型参数）都传给函数：

```
let output = identity<string>("myString");
```

这里我们把 `Type` 显式设为 `string`，作为函数调用的一个参数，用 `<>` 而不是 `()` 将参数括起来表示。

第二种方式也许是最常用的。这里我们使用*类型参数推断*——也就是说，我们希望编译器根据传入参数的类型自动为我们设定 `Type` 的值：

```
let output = identity("myString");
```

注意，我们不需要在尖括号（`<>`）中显式传入类型；编译器只要看到值 `"myString"`，就会把 `Type` 设为它的类型。
类型参数推断是让代码更简短、更易读的有用工具，但当编译器无法推断类型时（在更复杂的例子中可能发生这种情况），你可能需要像上一个例子那样显式传入类型参数。

## 使用泛型类型变量

当你开始使用泛型时，你会注意到，在创建像 `identity` 这样的泛型函数时，编译器会强制你在函数体内正确使用所有带泛型类型的参数。
也就是说，你必须把这些参数当作可能是任意且所有类型来对待。

让我们拿前面定义的 `identity` 函数来看：

```
function identity<Type>(arg: Type): Type {
  return arg;
}
```

如果我们还想在每次调用时把参数 `arg` 的长度打印到控制台，该怎么做？
我们可能会这样写：

```
function loggingIdentity<Type>(arg: Type): Type {
  console.log(arg.length);
  return arg;
}
```

这样写时，编译器会报错，指出我们使用了 `arg` 的 `.length` 成员，但我们从未声明过 `arg` 具有这个成员。
记住，我们前面说过，这些类型变量代表任意且所有类型，因此使用这个函数的人可能传入一个 `number`，而它没有 `.length` 成员。

假设我们实际上想让这个函数处理 `Type` 的数组，而不是直接处理 `Type`。因为我们处理的是数组，`.length` 成员应该是可用的。
我们可以像创建其他类型的数组一样来描述它：

```
function loggingIdentity<Type>(arg: Type[]): Type[] {
  console.log(arg.length);
  return arg;
}
```

`loggingIdentity` 的类型可以这样读：“泛型函数 `loggingIdentity` 接受一个类型参数 `Type` 和一个参数 `arg`（它是 `Type` 的数组），并返回一个 `Type` 的数组。”
如果传入一个数字数组，我们会得到一个数字数组作为返回，因为 `Type` 会绑定到 `number`。
这让我们可以把泛型类型变量 `Type` 作为所处理类型的一部分，而不是整个类型，从而获得更大的灵活性。

这个示例也可以这样写：

```
function loggingIdentity<Type>(arg: Array<Type>): Array<Type> {
  console.log(arg.length); // Array has a .length, so no more error
  return arg;
}
```

你可能已经在其他语言中见过这种类型写法。
下一节我们将介绍如何创建像 `Array<Type>` 这样的自定义泛型类型。

## 泛型类型

在前面的章节中，我们创建了可以适用于一系列类型的泛型恒等函数。
在本节中，我们将探讨这些函数本身的类型，以及如何创建泛型接口。

泛型函数的类型与非泛型函数的类型类似，只是把类型参数列在最前面，类似于函数声明：

```
function identity<Type>(arg: Type): Type {
  return arg;
}
 
let myIdentity: <Type>(arg: Type) => Type = identity;
```

我们也可以在该类型中为泛型类型参数使用不同的名字，只要类型变量的数量以及它们的使用方式一致即可。

```
function identity<Type>(arg: Type): Type {
  return arg;
}
 
let myIdentity: <Input>(arg: Input) => Input = identity;
```

我们还可以把这个泛型类型写成对象字面量类型的调用签名：

```
function identity<Type>(arg: Type): Type {
  return arg;
}
 
let myIdentity: { <Type>(arg: Type): Type } = identity;
```

这就引出了我们的第一个泛型接口。
我们把上一个例子中的对象字面量提取出来，改写成一个接口：

```
interface GenericIdentityFn {
  <Type>(arg: Type): Type;
}
 
function identity<Type>(arg: Type): Type {
  return arg;
}
 
let myIdentity: GenericIdentityFn = identity;
```

在一个类似的例子中，我们可能希望把泛型参数移到整个接口上。
这让我们能够看出我们是对哪些类型进行泛型化（例如 `Dictionary<string>`，而不只是 `Dictionary`）。
这使得该类型参数对接口中所有其他成员都可见。

```
interface GenericIdentityFn<Type> {
  (arg: Type): Type;
}
 
function identity<Type>(arg: Type): Type {
  return arg;
}
 
let myIdentity: GenericIdentityFn<number> = identity;
```

注意，我们的例子已经变成了稍微不同的东西。
我们现在描述的不再是一个泛型函数，而是一个属于泛型类型的非泛型函数签名。
当使用 `GenericIdentityFn` 时，我们现在还需要指定相应的类型参数（这里是 `number`），这实际上锁定了底层调用签名将要使用的类型。
理解何时把类型参数直接放在调用签名上、何时放在接口本身上，有助于描述一个类型的哪些方面是泛型的。

除了泛型接口之外，我们还可以创建泛型类。
注意，不能创建泛型枚举和命名空间。

## 泛型类

泛型类的形态与泛型接口类似。
泛型类在类名后面用尖括号（`<>`）括起泛型类型参数列表。

```
class GenericNumber<NumType> {
  zeroValue: NumType;
  add: (x: NumType, y: NumType) => NumType;
}
 
let myGenericNumber = new GenericNumber<number>();
myGenericNumber.zeroValue = 0;
myGenericNumber.add = function (x, y) {
  return x + y;
};
```

这是对 `GenericNumber` 类非常直白的使用，但你可能已经注意到，并没有任何限制让它只能使用 `number` 类型。
我们也可以使用 `string`，甚至更复杂的对象。

```
let stringNumeric = new GenericNumber<string>();
stringNumeric.zeroValue = "";
stringNumeric.add = function (x, y) {
  return x + y;
};
 
console.log(stringNumeric.add(stringNumeric.zeroValue, "test"));
```

和接口一样，把类型参数放在类本身上，可以确保类的所有属性都使用同一类型。

正如我们在[类一节](classes.md)中所讲，类的类型有两个方面：静态方面和实例方面。
泛型类只在实例方面是泛型的，而在静态方面不是，因此在使用类时，静态成员不能使用类的类型参数。

## 泛型约束

回想前面的例子，有时你可能希望编写一个泛型函数，让它适用于一组类型，而你对这组类型*大致*了解它们具备哪些能力。
在我们的 `loggingIdentity` 例子中，我们希望能够访问 `arg` 的 `.length` 属性，但编译器无法证明每个类型都有 `.length` 属性，所以它警告我们不能做这个假设。

```
function loggingIdentity<Type>(arg: Type): Type {
  console.log(arg.length);
  return arg;
}
```

我们不希望它适用于任意且所有类型，而是想把这个函数约束为只适用于*同时*具有 `.length` 属性的类型。
只要类型具有这个成员，我们就允许，但它至少必须具有这个成员。
为此，我们必须把要求列为对 `Type` 可以是什么的约束。

为此，我们将创建一个接口来描述这个约束。
这里，我们创建一个只有 `.length` 属性的接口，然后使用这个接口和 `extends` 关键字来表示我们的约束：

```
interface Lengthwise {
  length: number;
}
 
function loggingIdentity<Type extends Lengthwise>(arg: Type): Type {
  console.log(arg.length); // Now we know it has a .length property, so no more error
  return arg;
}
```

由于这个泛型函数现在受到了约束，它不再适用于任意且所有类型：

```
loggingIdentity(3);
```

相反，我们需要传入类型具备所有必需属性的值：

```
loggingIdentity({ length: 10, value: 3 });
```

## 在泛型约束中使用类型参数

你可以声明一个受另一个类型参数约束的类型参数。
例如，这里我们想根据名称从对象中获取一个属性。
我们希望确保不会意外获取 `obj` 上不存在的属性，因此在这两个类型之间设置一个约束：

```
function getProperty<Type, Key extends keyof Type>(obj: Type, key: Key) {
  return obj[key];
}
 
let x = { a: 1, b: 2, c: 3, d: 4 };
 
getProperty(x, "a");
getProperty(x, "m");
```

## 在泛型中使用类类型

在 TypeScript 中使用泛型创建工厂时，有必要通过构造函数来引用类类型。例如，

```
function create<Type>(c: { new (): Type }): Type {
  return new c();
}
```

一个更高级的例子使用 prototype 属性来推断并约束构造函数与类类型的实例方面之间的关系。

```
class BeeKeeper {
  hasMask: boolean = true;
}
 
class ZooKeeper {
  nametag: string = "Mikle";
}
 
class Animal {
  numLegs: number = 4;
}
 
class Bee extends Animal {
  numLegs = 6;
  keeper: BeeKeeper = new BeeKeeper();
}
 
class Lion extends Animal {
  keeper: ZooKeeper = new ZooKeeper();
}
 
function createInstance<A extends Animal>(c: new () => A): A {
  return new c();
}
 
createInstance(Lion).keeper.nametag;
createInstance(Bee).keeper.hasMask;
```

这个模式被用来支撑[混入](../mixins.md)设计模式。

## 泛型参数默认值

通过为泛型类型参数声明默认值，你可以让相应的类型参数变为可选。例如，一个创建 `HTMLElement` 的函数：不带参数调用时会生成一个 `HTMLDivElement`；以某个元素作为第一个参数调用时，会生成该参数类型的元素。你还可以选择传入子元素列表。以前你必须这样定义这个函数：

```
declare function create(): Container<HTMLDivElement, HTMLDivElement[]>;
declare function create<T extends HTMLElement>(element: T): Container<T, T[]>;
declare function create<T extends HTMLElement, U extends HTMLElement>(
  element: T,
  children: U[]
): Container<T, U[]>;
```

有了泛型参数默认值，我们可以简化为：

```
declare function create<T extends HTMLElement = HTMLDivElement, U extends HTMLElement[] = T[]>(
  element?: T,
  children?: U
): Container<T, U>;
 
const div = create();
 
const p = create(new HTMLParagraphElement());
```

泛型参数默认值遵循以下规则：

* 如果类型参数具有默认值，则视为可选。
* 必需的类型参数不能位于可选类型参数之后。
* 类型参数的默认类型必须满足该类型参数的约束（如果存在约束）。
* 指定类型参数时，只需为必需的类型参数指定类型参数。未指定的类型参数将解析为其默认类型。
* 如果指定了默认类型，而推断无法选出候选类型，则会推断出该默认类型。
* 与现有类或接口声明合并的类或接口声明，可以为已有的类型参数引入默认值。
* 与现有类或接口声明合并的类或接口声明，可以引入新的类型参数，只要它指定了默认值。

## 型变标注

> 这是一项用于解决非常特定问题的高级特性，只应在你明确有使用理由的情况下使用。

[协变与逆变](https://en.wikipedia.org/wiki/Covariance_and_contravariance_(computer_science))是类型理论中的术语，用来描述两个泛型类型之间的关系。
下面简要介绍一下这个概念。

例如，假设你有一个接口，表示一个能够 `make`（生成）某种类型的对象：

```
interface Producer<T> {
  make(): T;
}
```

在期望使用 `Producer<Animal>` 的地方，我们可以使用 `Producer<Cat>`，因为 `Cat` 是 `Animal`。
这种关系称为*协变*：从 `Producer<T>` 到 `Producer<U>` 的关系与从 `T` 到 `U` 的关系相同。

相反，如果你有一个能够 `consume`（消费）某种类型的接口：

```
interface Consumer<T> {
  consume: (arg: T) => void;
}
```

那么在期望使用 `Consumer<Cat>` 的地方，我们可以使用 `Consumer<Animal>`，因为任何能够接受 `Animal` 的函数必然也能接受 `Cat`。
这种关系称为*逆变*：从 `Consumer<T>` 到 `Consumer<U>` 的关系与从 `U` 到 `T` 的关系相同。
注意，与协变相比，方向反过来了！这就是逆变会“自我抵消”而协变不会的原因。

在像 TypeScript 这样的结构化类型系统中，协变和逆变是随类型定义自然产生的行为。
即使没有泛型，我们也会看到协变（和逆变）关系：

```
interface AnimalProducer {
  make(): Animal;
}

// A CatProducer can be used anywhere an
// Animal producer is expected
interface CatProducer {
  make(): Cat;
}
```

TypeScript 采用结构化类型系统，因此在比较两个类型时（例如，判断 `Producer<Cat>` 能否用在期望 `Producer<Animal>` 的地方），通常的算法会在结构上展开这两个定义，并比较它们的结构。
不过，型变带来了一种非常有用的优化：如果 `Producer<T>` 在 `T` 上是协变的，我们就可以直接检查 `Cat` 和 `Animal`，因为我们知道它们的关系与 `Producer<Cat>` 和 `Producer<Animal>` 的关系相同。

注意，只有当我们要考察的是同一个类型的两个实例化时，才能使用这个逻辑。
如果我们有一个 `Producer<T>` 和一个 `FastProducer<U>`，就无法保证 `T` 和 `U` 在这些类型中指向相同的位置，因此这种检查始终会按结构进行。

因为型变是结构化类型自然产生的属性，TypeScript 会自动*推断*每个泛型类型的型变。
在涉及某些循环类型的**极少数情况**下，这种推断可能不准确。
如果发生这种情况，你可以给类型参数添加型变标注，以强制指定某种型变：

```
// Contravariant annotation
interface Consumer<in T> {
  consume: (arg: T) => void;
}

// Covariant annotation
interface Producer<out T> {
  make(): T;
}

// Invariant annotation
interface ProducerConsumer<in out T> {
  consume: (arg: T) => void;
  make(): T;
}
```

只有在你要写下的型变与结构上*本应*产生的型变一致时，才这样做。

> 切勿写下与结构型变不一致的型变标注！

必须强调，型变标注只在基于实例化的比较中生效。
在结构比较中它们不起作用。
例如，你不能用型变标注来“强制”一个类型实际上是不变的：

```
// DON'T DO THIS - variance annotation
// does not match structural behavior
interface Producer<in out T> {
  make(): T;
}

// Not a type error -- this is a structural
// comparison, so variance annotations are
// not in effect
const p: Producer<string | number> = {
    make(): number {
        return 42;
    }
}
```

这里，对象字面量的 `make` 函数返回 `number`，我们可能以为这会报错，因为 `number` 不是 `string | number`。
然而，这并不是基于实例化的比较，因为对象字面量是匿名类型，而不是 `Producer<string | number>`。

> 型变标注不会改变结构行为，只在特定情况下才会被参考

只有在你完全清楚为什么要写型变标注、它们的局限在哪里、以及它们何时不生效的情况下才写，这一点非常重要。
TypeScript 是使用基于实例化的比较还是结构比较，并不是规范规定的行为，出于正确性或性能原因可能随版本变化，因此只有在型变标注与类型的结构行为一致时才应写下它们。
不要用型变标注试图“强制”某种特定型变；这会在你的代码中导致不可预测的行为。

> 除非型变标注与类型的结构行为一致，否则不要写型变标注

记住，TypeScript 可以从你的泛型类型中自动推断型变。
几乎从不需要写型变标注，只有在你确认有特定需求时才应这样做。
型变标注*不会*改变类型的结构行为，而且视情况而定，你可能会在本应是基于实例化的比较中看到结构比较发生。
型变标注不能用来修改类型在这些结构性上下文中的行为，除非标注与结构定义一致，否则不应写下。
因为这很难做对，而 TypeScript 在绝大多数情况下都能正确推断型变，所以在日常代码中你不应该写型变标注。

> 不要试图用型变标注来改变类型检查行为；这不是它们的用途

在“类型调试”场景中，你*也许*会发现临时性的型变标注很有用，因为型变标注会被检查。
如果标注的型变明显错误，TypeScript 会报错：

```
// Error, this interface is definitely contravariant on T
interface Foo<out T> {
  consume: (arg: T) => void;
}
```

不过，型变标注允许更严格一些（例如，如果实际型变是协变，`in out` 也是有效的）。
调试完成后，务必移除型变标注。

最后，如果你想最大化类型检查性能，*并且*运行了性能分析器，*并且*找出了某个特定的慢类型，*并且*确认是型变推断特别慢，*并且*仔细验证了你要写的型变标注，那么在极其复杂的类型中添加型变标注*也许*会带来小幅性能提升。

> 不要试图用型变标注来改变类型检查行为；这不是它们的用途

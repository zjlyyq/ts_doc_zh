---
title: "对象类型"
source: https://www.typescriptlang.org/docs/handbook/2/objects.html
translated: true
---

在 JavaScript 中，我们分组和传递数据的基本方式是通过对象。
在 TypeScript 中，我们通过*对象类型*来表示这些对象。

如我们所见，它们可以是匿名的：

```
function greet(person: { name: string; age: number }) {
  return "Hello " + person.name;
}
```

也可以使用接口来命名：

```
interface Person {
  name: string;
  age: number;
}
 
function greet(person: Person) {
  return "Hello " + person.name;
}
```

或者使用类型别名：

```
type Person = {
  name: string;
  age: number;
};
 
function greet(person: Person) {
  return "Hello " + person.name;
}
```

在上面这三个例子中，我们编写的函数都接受这样的对象：它包含属性 `name`（必须是 `string`）和 `age`（必须是 `number`）。

## 快速参考

如果你只想快速浏览一下重要的日常语法，我们为 [`type` 和 `interface`](https://www.typescriptlang.org/cheatsheets) 都提供了速查表。

## 属性修饰符

对象类型中的每个属性可以指定几件事：类型、属性是否可选，以及属性是否可被写入。

### 可选属性

很多时候，我们会遇到*可能*设置了某个属性的对象。
在这些情况下，我们可以通过在属性名末尾添加问号（`?`）来将这些属性标记为*可选*。

```
interface PaintOptions {
  shape: Shape;
  xPos?: number;
  yPos?: number;
}
 
function paintShape(opts: PaintOptions) {
  // ...
}
 
const shape = getShape();
paintShape({ shape });
paintShape({ shape, xPos: 100 });
paintShape({ shape, yPos: 100 });
paintShape({ shape, xPos: 100, yPos: 100 });
```

在这个例子中，`xPos` 和 `yPos` 都被认为是可选的。
我们可以选择提供其中任意一个，因此上面每一次对 `paintShape` 的调用都是有效的。
可选性真正表达的是：如果属性*确实*被设置了，那么它最好具有特定的类型。

我们也可以读取这些属性——但当我们在 [`strictNullChecks`](https://www.typescriptlang.org/tsconfig#strictNullChecks) 下这样做时，TypeScript 会告诉我们它们可能是 `undefined`。

```
function paintShape(opts: PaintOptions) {
  let xPos = opts.xPos;
  let yPos = opts.yPos;
  // ...
}
```

在 JavaScript 中，即使某个属性从未被设置过，我们仍然可以访问它——它只会给我们 `undefined` 这个值。
我们可以专门检查 `undefined` 来处理这种情况。

```
function paintShape(opts: PaintOptions) {
  let xPos = opts.xPos === undefined ? 0 : opts.xPos;
  let yPos = opts.yPos === undefined ? 0 : opts.yPos;
  // ...
}
```

请注意，这种为未指定的值设置默认值的模式非常常见，以至于 JavaScript 提供了专门支持它的语法。

```
function paintShape({ shape, xPos = 0, yPos = 0 }: PaintOptions) {
  console.log("x coordinate at", xPos);
  console.log("y coordinate at", yPos);
  // ...
}
```

这里我们对 `paintShape` 的参数使用了[解构模式](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Destructuring_assignment)，并为 `xPos` 和 `yPos` 提供了[默认值](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Destructuring_assignment#Default_values)。
现在 `xPos` 和 `yPos` 在 `paintShape` 的函数体中肯定存在，但对任何 `paintShape` 的调用者来说仍然是可选的。

> 请注意，目前没有办法在解构模式中放置类型注解。
> 这是因为下面的语法在 JavaScript 中已经另有含义。
>
> ```
> function draw({ shape: Shape, xPos: number = 100 /*...*/ }) {
>   render(shape);
>   render(xPos);
> }
> ```
>
> 在对象解构模式中，`shape: Shape` 表示“取出 `shape` 属性，并在本地将其重新定义为一个名为 `Shape` 的变量”。
> 同样，`xPos: number` 会创建一个名为 `number` 的变量，其值来自参数的 `xPos`。

### `readonly` 属性

属性也可以被标记为 TypeScript 的 `readonly`。
虽然这不会改变运行时的任何行为，但被标记为 `readonly` 的属性在类型检查期间不能被写入。

```
interface SomeType {
  readonly prop: string;
}
 
function doSomething(obj: SomeType) {
  // We can read from 'obj.prop'.
  console.log(`prop has the value '${obj.prop}'.`);
 
  // But we can't re-assign it.
  obj.prop = "hello";
}
```

使用 `readonly` 修饰符并不一定意味着一个值完全不可变——换句话说，并不表示它的内部内容不能被改变。
它只表示属性本身不能被重新写入。

```
interface Home {
  readonly resident: { name: string; age: number };
}
 
function visitForBirthday(home: Home) {
  // We can read and update properties from 'home.resident'.
  console.log(`Happy birthday ${home.resident.name}!`);
  home.resident.age++;
}
 
function evict(home: Home) {
  // But we can't write to the 'resident' property itself on a 'Home'.
  home.resident = {
    name: "Victor the Evictor",
    age: 42,
  };
}
```

重要的是要正确理解 `readonly` 所暗示的含义。
它有助于在开发期间向 TypeScript 传达一个对象应该如何被使用的意图。
TypeScript 在检查两个类型是否兼容时，不会考虑它们的属性是否为 `readonly`，因此 `readonly` 属性也可能通过别名而被改变。

```
interface Person {
  name: string;
  age: number;
}
 
interface ReadonlyPerson {
  readonly name: string;
  readonly age: number;
}
 
let writablePerson: Person = {
  name: "Person McPersonface",
  age: 42,
};
 
// works
let readonlyPerson: ReadonlyPerson = writablePerson;
 
console.log(readonlyPerson.age); // prints '42'
writablePerson.age++;
console.log(readonlyPerson.age); // prints '43'
```

使用[映射修饰符](mapped-types.md#mapping-modifiers)，你可以移除 `readonly` 特性。

### 索引签名

有时你无法提前知道一个类型所有属性的名称，但你知道这些值的形状。

在这些情况下，你可以使用索引签名来描述可能的值的类型，例如：

```
interface StringArray {
  [index: number]: string;
}
 
const myArray: StringArray = getStringArray();
const secondItem = myArray[1];
```

上面，我们有一个带有索引签名的 `StringArray` 接口。
这个索引签名表明，当用 `number` 对 `StringArray` 进行索引时，它将返回一个 `string`。

索引签名属性只允许使用某些类型：`string`、`number`、`symbol`、模板字符串模式，以及仅由这些类型组成的联合类型。

支持多种类型的索引器是可能的……

支持多种类型的索引器是可能的。请注意，当同时使用 `number` 和 `string` 索引器时，数字索引器返回的类型必须是字符串索引器返回类型的子类型。这是因为当使用 `number` 进行索引时，JavaScript 实际上会在索引对象之前先把它转换为 `string`。这意味着用 `100`（一个 `number`）进行索引和用 `"100"`（一个 `string`）进行索引是同一回事，所以两者必须保持一致。

```
interface Animal {
  name: string;
}
 
interface Dog extends Animal {
  breed: string;
}
 
// Error: indexing with a numeric string might get you a completely separate type of Animal!
interface NotOkay {
  [x: number]: Animal;
  [x: string]: Dog;
}
```

虽然字符串索引签名是描述“字典”模式的强大方式，但它们也会强制要求所有属性都匹配其返回类型。
这是因为字符串索引声明了 `obj.property` 也可以作为 `obj["property"]` 使用。
在下面的例子中，`name` 的类型与字符串索引的类型不匹配，类型检查器会报错：

```
interface NumberDictionary {
  [index: string]: number;
 
  length: number; // ok
  name: string;
}
```

不过，如果索引签名是各属性类型的联合类型，那么不同类型的属性是可以接受的：

```
interface NumberOrStringDictionary {
  [index: string]: number | string;
  length: number; // ok, length is a number
  name: string; // ok, name is a string
}
```

最后，你可以把索引签名设为 `readonly`，以防止对其索引进行赋值：

```
interface ReadonlyStringArray {
  readonly [index: number]: string;
}
 
let myArray: ReadonlyStringArray = getReadOnlyStringArray();
myArray[2] = "Mallory";
```

你不能设置 `myArray[2]`，因为该索引签名是 `readonly` 的。

## 多余属性检查

在类型系统中，一个对象被赋予某个类型的地方和方式会产生影响。
其中一个关键例子就是多余属性检查，它会在对象被创建并赋值给某个对象类型时，对其进行更彻底的验证。

```
interface SquareConfig {
  color?: string;
  width?: number;
}
 
function createSquare(config: SquareConfig): { color: string; area: number } {
  return {
    color: config.color || "red",
    area: config.width ? config.width * config.width : 20,
  };
}
 
let mySquare = createSquare({ colour: "red", width: 100 });
```

注意，传给 `createSquare` 的参数拼写成了 *`colour`* 而不是 `color`。
在普通的 JavaScript 中，这类错误会悄无声息地失败。

你可能会辩称这个程序的类型是正确的，因为 `width` 属性是兼容的，没有 `color` 属性，而多出来的 `colour` 属性无关紧要。

然而，TypeScript 认为这段代码里很可能存在 bug。
对象字面量会受到特殊对待，当它们被赋值给其他变量或作为参数传递时，会经历*多余属性检查*。
如果对象字面量含有“目标类型”没有的任何属性，你就会得到一个错误：

```
let mySquare = createSquare({ colour: "red", width: 100 });
```

绕过这些检查其实非常简单。
最简单的方法就是使用类型断言：

```
let mySquare = createSquare({ width: 100, opacity: 0.5 } as SquareConfig);
```

不过，如果你确定这个对象可以拥有一些以某种特殊方式使用的额外属性，更好的办法可能是添加一个字符串索引签名。
如果 `SquareConfig` 可以拥有上述类型的 `color` 和 `width` 属性，但*同时*还可以拥有任意数量的其他属性，那么我们可以这样定义它：

```
interface SquareConfig {
  color?: string;
  width?: number;
  [propName: string]: unknown;
}
```

这里我们说的是，`SquareConfig` 可以拥有任意数量的属性，只要它们不是 `color` 或 `width`，其类型都无关紧要。

绕过这些检查的最后一种方法可能有点令人惊讶，那就是把对象赋值给另一个变量：
由于对 `squareOptions` 的赋值不会经历多余属性检查，编译器不会给你错误：

```
let squareOptions = { colour: "red", width: 100 };
let mySquare = createSquare(squareOptions);
```

只要 `squareOptions` 和 `SquareConfig` 之间有一个共同属性，上面的变通方法就有效。
在这个例子中，这个共同属性是 `width`。但如果该变量没有任何共同的对象属性，它就会失败。例如：

```
let squareOptions = { colour: "red" };
let mySquare = createSquare(squareOptions);
```

请记住，对于像上面这样简单的代码，你大概不应该试图“绕过”这些检查。
对于那些带有方法并保存状态的更复杂的对象字面量，你可能需要牢记这些技巧，但大多数多余属性错误实际上都是 bug。

这意味着，如果你在诸如选项包之类的东西上遇到多余属性检查的问题，你可能需要修改一些类型声明。
在这种情况下，如果允许向 `createSquare` 传递同时带有 `color` 或 `colour` 属性的对象，你就应该修正 `SquareConfig` 的定义以反映这一点。

## 扩展类型

拥有一些可能是其他类型更具体版本的类型是很常见的。
例如，我们可能有一个 `BasicAddress` 类型，用来描述在美国寄送信件和包裹所需的字段。

```
interface BasicAddress {
  name?: string;
  street: string;
  city: string;
  country: string;
  postalCode: string;
}
```

在某些情况下这就够了，但如果某个地址处的建筑有多个单元，地址往往会附带一个单元号。
这时我们可以描述一个 `AddressWithUnit`。

```
interface AddressWithUnit {
  name?: string;
  unit: string;
  street: string;
  city: string;
  country: string;
  postalCode: string;
}
```

这能完成任务，但缺点在于，当我们的改动纯粹是添加性的时，却不得不重复 `BasicAddress` 中的所有其他字段。
相反，我们可以扩展原有的 `BasicAddress` 类型，只添加 `AddressWithUnit` 独有的新字段。

```
interface BasicAddress {
  name?: string;
  street: string;
  city: string;
  country: string;
  postalCode: string;
}
 
interface AddressWithUnit extends BasicAddress {
  unit: string;
}
```

接口上的 `extends` 关键字让我们能够高效地从其他命名类型复制成员，并添加我们想要的任何新成员。
这有助于减少我们必须编写的类型声明样板代码，也能传达这样的意图：同一属性的多个不同声明可能是相关的。
例如，`AddressWithUnit` 不必重复 `street` 属性，而且由于 `street` 源自 `BasicAddress`，读者就会知道这两个类型在某种程度上是相关的。

接口还可以扩展多个类型。

```
interface Colorful {
  color: string;
}
 
interface Circle {
  radius: number;
}
 
interface ColorfulCircle extends Colorful, Circle {}
 
const cc: ColorfulCircle = {
  color: "red",
  radius: 42,
};
```

## 交叉类型

接口让我们能够通过扩展其他类型来从它们构建新类型。
TypeScript 提供了另一种叫做*交叉类型*的构造，主要用来组合已有的对象类型。

交叉类型使用 `&` 运算符定义。

```
interface Colorful {
  color: string;
}
interface Circle {
  radius: number;
}
 
type ColorfulCircle = Colorful & Circle;
```

这里，我们将 `Colorful` 和 `Circle` 交叉，产生了一个拥有 `Colorful` *和* `Circle` 所有成员的新类型。

```
function draw(circle: Colorful & Circle) {
  console.log(`Color was ${circle.color}`);
  console.log(`Radius was ${circle.radius}`);
}
 
// okay
draw({ color: "blue", radius: 42 });
 
// oops
draw({ color: "red", raidus: 42 });
```

## 接口扩展与交叉类型的对比

我们刚刚看了两种组合类型的方式，它们很相似，但实际上有细微差别。
使用接口时，我们可以用 `extends` 子句来扩展其他类型；而用交叉类型也能做类似的事情，并用类型别名给结果命名。
两者主要的区别在于如何处理冲突，而这种区别通常正是你在接口和交叉类型的类型别名之间做出选择的主要原因之一。

如果接口用相同的名称定义，TypeScript 会在属性兼容时尝试合并它们。如果属性不兼容（即它们有相同的属性名但类型不同），TypeScript 会抛出一个错误。

对于交叉类型，类型不同的属性会被自动合并。当该类型之后被使用时，TypeScript 会期望该属性同时满足这两种类型，这可能产生意外的结果。

例如，下面的代码会抛出一个错误，因为这些属性不兼容：

```
interface Person {
  name: string;
}

interface Person {
  name: number;
}
```

相比之下，下面的代码可以编译，但结果是一个 `never` 类型：

```
interface Person1 {
  name: string;
}
 
interface Person2 {
  name: number;
}
 
type Staff = Person1 & Person2
 
declare const staffer: Staff;
staffer.name;
```

在这种情况下，`Staff` 会要求 `name` 属性既是字符串又是数字，导致该属性的类型为 `never`。

## 泛型对象类型

让我们设想一个可以容纳任何值的 `Box` 类型——`string`、`number`、`Giraffe`，或者其他任何东西。

```
interface Box {
  contents: any;
}
```

目前，`contents` 属性的类型是 `any`，这能用，但可能在后续导致意外。

我们也可以改用 `unknown`，但这意味着在那些我们已经知道 `contents` 类型的情况下，我们需要做预防性检查，或者使用容易出错的类型断言。

```
interface Box {
  contents: unknown;
}
 
let x: Box = {
  contents: "hello world",
};
 
// we could check 'x.contents'
if (typeof x.contents === "string") {
  console.log(x.contents.toLowerCase());
}
 
// or we could use a type assertion
console.log((x.contents as string).toLowerCase());
```

一种类型安全的方法是为每一种 `contents` 的类型分别搭建出不同的 `Box` 类型。

```
interface NumberBox {
  contents: number;
}
 
interface StringBox {
  contents: string;
}
 
interface BooleanBox {
  contents: boolean;
}
```

但这意味着我们必须创建不同的函数，或者函数的重载，来操作这些类型。

```
function setContents(box: StringBox, newContents: string): void;
function setContents(box: NumberBox, newContents: number): void;
function setContents(box: BooleanBox, newContents: boolean): void;
function setContents(box: { contents: any }, newContents: any) {
  box.contents = newContents;
}
```

这可真是大量的样板代码。而且，我们之后可能还需要引入新的类型和重载。
这令人沮丧，因为我们的盒子类型和重载实际上都是一样的。

相反，我们可以创建一个声明了*类型参数*的*泛型* `Box` 类型。

```
interface Box<Type> {
  contents: Type;
}
```

你可以把它读作：“一个 `Type` 的 `Box`，就是其 `contents` 具有 `Type` 类型的东西。”
之后，当我们引用 `Box` 时，必须提供一个*类型实参*来代替 `Type`。

```
let box: Box<string>;
```

可以把 `Box` 看作一个真实类型的模板，其中 `Type` 是一个占位符，会被替换成某个其他类型。
当 TypeScript 看到 `Box<string>` 时，它会把 `Box<Type>` 中每一处 `Type` 都替换成 `string`，最终得到类似 `{ contents: string }` 这样的东西。
换句话说，`Box<string>` 和我们之前的 `StringBox` 工作方式完全相同。

```
interface Box<Type> {
  contents: Type;
}
interface StringBox {
  contents: string;
}
 
let boxA: Box<string> = { contents: "hello" };
boxA.contents;
 
let boxB: StringBox = { contents: "world" };
boxB.contents;
```

`Box` 之所以可复用，是因为 `Type` 可以被替换成任何东西。这意味着当我们需要一个新类型的盒子时，根本不需要声明一个新的 `Box` 类型（当然，如果我们愿意，也完全可以这么做）。

```
interface Box<Type> {
  contents: Type;
}
 
interface Apple {
  // ....
}
 
// Same as '{ contents: Apple }'.
type AppleBox = Box<Apple>;
```

这也意味着我们可以通过使用[泛型函数](functions.md#generic-functions)来完全避免重载。

```
function setContents<Type>(box: Box<Type>, newContents: Type) {
  box.contents = newContents;
}
```

值得注意的是，类型别名也可以是泛型的。我们之前定义的 `Box<Type>` 接口：

```
interface Box<Type> {
  contents: Type;
}
```

也可以用类型别名来定义：

```
type Box<Type> = {
  contents: Type;
};
```

由于类型别名与接口不同，可以描述的不仅仅是对象类型，我们还可以用它们来编写其他种类的泛型辅助类型。

```
type OrNull<Type> = Type | null;
 
type OneOrMany<Type> = Type | Type[];
 
type OneOrManyOrNull<Type> = OrNull<OneOrMany<Type>>;
 
type OneOrManyOrNullStrings = OneOrManyOrNull<string>;
```

我们很快就会再回到类型别名这个话题。

### `Array` 类型

泛型对象类型通常是某种容器类型，其工作方式与它所包含的元素类型无关。
数据结构能以这种方式工作是最理想的，这样它们就可以在不同的数据类型之间复用。

事实证明，在本手册中我们一直在与这样一种类型打交道：`Array` 类型。
每当我们写出像 `number[]` 或 `string[]` 这样的类型时，那其实只是 `Array<number>` 和 `Array<string>` 的简写。

```
function doSomething(value: Array<string>) {
  // ...
}
 
let myArray: string[] = ["hello", "world"];
 
// either of these work!
doSomething(myArray);
doSomething(new Array("hello", "world"));
```

和上面的 `Box` 类型很像，`Array` 本身也是一个泛型类型。

```
interface Array<Type> {
  /**
   * Gets or sets the length of the array.
   */
  length: number;
 
  /**
   * Removes the last element from an array and returns it.
   */
  pop(): Type | undefined;
 
  /**
   * Appends new elements to an array, and returns the new length of the array.
   */
  push(...items: Type[]): number;
 
  // ...
}
```

现代 JavaScript 还提供了其他泛型的数据结构，比如 `Map<K, V>`、`Set<T>` 和 `Promise<T>`。
这一切真正的含义是，由于 `Map`、`Set` 和 `Promise` 的行为方式，它们可以处理任意的类型组合。

### `ReadonlyArray` 类型

`ReadonlyArray` 是一个特殊的类型，用来描述不应该被改变的数组。

```
function doStuff(values: ReadonlyArray<string>) {
  // We can read from 'values'...
  const copy = values.slice();
  console.log(`The first value is ${values[0]}`);
 
  // ...but we can't mutate 'values'.
  values.push("hello!");
}
```

和属性的 `readonly` 修饰符很像，它主要是我们可以用来表达意图的工具。
当我们看到一个函数返回 `ReadonlyArray` 时，它告诉我们根本不应该改变其内容；而当我们看到一个函数接受 `ReadonlyArray` 时，它告诉我们可以把任何数组传给该函数，而不必担心它会改变数组的内容。

与 `Array` 不同，并没有一个我们可以使用的 `ReadonlyArray` 构造函数。

```
new ReadonlyArray("red", "green", "blue");
```

相反，我们可以把普通的 `Array` 赋值给 `ReadonlyArray`。

```
const roArray: ReadonlyArray<string> = ["red", "green", "blue"];
```

正如 TypeScript 为 `Array<Type>` 提供了 `Type[]` 这样的简写语法，它也为 `ReadonlyArray<Type>` 提供了 `readonly Type[]` 这样的简写语法。

```
function doStuff(values: readonly string[]) {
  // We can read from 'values'...
  const copy = values.slice();
  console.log(`The first value is ${values[0]}`);
 
  // ...but we can't mutate 'values'.
  values.push("hello!");
}
```

最后要注意的一点是，与 `readonly` 属性修饰符不同，普通 `Array` 和 `ReadonlyArray` 之间的可赋值性不是双向的。

```
let x: readonly string[] = [];
let y: string[] = [];
 
x = y;
y = x;
```

### 元组类型

*元组类型*是另一种 `Array` 类型，它确切地知道自己包含多少个元素，以及在这些特定位置上包含哪些类型。

```
type StringNumberPair = [string, number];
```

这里，`StringNumberPair` 是一个由 `string` 和 `number` 组成的元组类型。
和 `ReadonlyArray` 一样，它在运行时没有对应的表示，但对 TypeScript 来说很重要。
对类型系统而言，`StringNumberPair` 描述的是这样的数组：其 `0` 索引处包含一个 `string`，`1` 索引处包含一个 `number`。

```
function doSomething(pair: [string, number]) {
  const a = pair[0];
  const b = pair[1];
  // ...
}
 
doSomething(["hello", 42]);
```

如果我们试图索引超出元素数量的位置，就会得到一个错误。

```
function doSomething(pair: [string, number]) {
  // ...
 
  const c = pair[2];
}
```

我们也可以使用 JavaScript 的数组解构来[解构元组](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Destructuring_assignment#Array_destructuring)。

```
function doSomething(stringHash: [string, number]) {
  const [inputString, hash] = stringHash;
 
  console.log(inputString);
 
  console.log(hash);
}
```

> 元组类型在高度依赖约定的 API 中很有用，因为那里每个元素的含义都是“显而易见的”。
> 这让我们在解构时可以灵活地把变量命名成任何我们想要的名字。
> 在上面的例子中，我们本可以把元素 `0` 和 `1` 命名成我们想要的任何名字。
>
> 不过，由于并非每个用户对“显而易见”的看法都相同，或许值得重新考虑一下：使用带有描述性属性名的对象是否对你的 API 更好。

除了那些长度检查之外，像这样的简单元组类型等价于这样的类型：它是 `Array` 的一个版本，为特定索引声明了属性，并用数字字面量类型声明了 `length`。

```
interface StringNumberPair {
  // specialized properties
  length: 2;
  0: string;
  1: number;
 
  // Other 'Array<string | number>' members...
  slice(start?: number, end?: number): Array<string | number>;
}
```

另一件你可能感兴趣的事是，元组可以通过在元素类型后面写出问号（`?`）来拥有可选属性。
可选的元组元素只能出现在末尾，并且也会影响 `length` 的类型。

```
type Either2dOr3d = [number, number, number?];
 
function setCoordinate(coord: Either2dOr3d) {
  const [x, y, z] = coord;
 
  console.log(`Provided coordinates had ${coord.length} dimensions`);
}
```

元组也可以有剩余元素，而且必须是数组/元组类型。

```
type StringNumberBooleans = [string, number, ...boolean[]];
type StringBooleansNumber = [string, ...boolean[], number];
type BooleansStringNumber = [...boolean[], string, number];
```

* `StringNumberBooleans` 描述的是这样一个元组：它的前两个元素分别是 `string` 和 `number`，但后面可以跟任意数量的 `boolean`。
* `StringBooleansNumber` 描述的是这样一个元组：它的第一个元素是 `string`，然后是任意数量的 `boolean`，并以一个 `number` 结尾。
* `BooleansStringNumber` 描述的是这样一个元组：它的起始元素是任意数量的 `boolean`，并以一个 `string` 后跟一个 `number` 结尾。

带有剩余元素的元组没有固定的“长度”——它只有一组在不同位置上已知的元素。

```
const a: StringNumberBooleans = ["hello", 1];
const b: StringNumberBooleans = ["beautiful", 2, true];
const c: StringNumberBooleans = ["world", 3, true, false, true, false, true];
```

为什么可选元素和剩余元素会有用呢？
嗯，它让 TypeScript 能够把元组与参数列表对应起来。
元组类型可以用在[剩余参数和实参](functions.md#rest-parameters-and-arguments)中，因此下面这样：

```
function readButtonInput(...args: [string, number, ...boolean[]]) {
  const [name, version, ...input] = args;
  // ...
}
```

基本等价于：

```
function readButtonInput(name: string, version: number, ...input: boolean[]) {
  // ...
}
```

当你想用剩余参数接受可变数量的实参，同时需要最少数量元素，又不想引入中间变量时，这很方便。

### `readonly` 元组类型

关于元组类型的最后一点说明——元组类型有 `readonly` 变体，可以通过在它们前面加上 `readonly` 修饰符来指定——就像数组简写语法那样。

```
function doSomething(pair: readonly [string, number]) {
  // ...
}
```

如你所料，在 TypeScript 中不允许写入 `readonly` 元组的任何属性。

```
function doSomething(pair: readonly [string, number]) {
  pair[0] = "hello!";
}
```

元组往往在大多数代码创建后就保持不变，所以只要可能，把类型注解为 `readonly` 元组是一个不错的默认选择。
这一点也很重要，因为带有 `const` 断言的数组字面量会被推断为 `readonly` 元组类型。

```
let point = [3, 4] as const;
 
function distanceFromOrigin([x, y]: [number, number]) {
  return Math.sqrt(x ** 2 + y ** 2);
}
 
distanceFromOrigin(point);
```

这里，`distanceFromOrigin` 从不修改它的元素，但它期望的是一个可变的元组。
由于 `point` 的类型被推断为 `readonly [3, 4]`，它与 `[number, number]` 并不兼容，因为后者无法保证 `point` 的元素不会被修改。

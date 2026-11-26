---
title: "变量声明"
source: https://www.typescriptlang.org/docs/handbook/variable-declarations.html
translated: true
---

`let` 和 `const` 是 JavaScript 中相对较新的变量声明概念。
[正如我们之前提到的](https://www.typescriptlang.org/docs/handbook/https:/www.typescriptlang.org/docs/handbook/basic-types.html#a-note-about-let))，`let` 在某些方面与 `var` 相似，但可以让用户避免在使用 JavaScript 时遇到的一些常见"陷阱"。

`const` 是对 `let` 的增强，它防止对变量重新赋值。

由于 TypeScript 是 JavaScript 的扩展，该语言自然支持 `let` 和 `const`。
在这里，我们将更详细地阐述这些新的声明方式，以及为什么它们比 `var` 更可取。

如果你只是偶尔使用 JavaScript，下一节可能是唤醒记忆的好方法。
如果你对 JavaScript 中 `var` 声明的所有怪癖都非常熟悉，那么直接跳到后面可能更容易。

## `var` 声明

在 JavaScript 中，声明变量历来都是用 `var` 关键字完成的。

```
var a = 10;
```

如你所想，我们刚刚声明了一个名为 `a`、值为 `10` 的变量。

我们还可以在函数内部声明变量：

```
function f() {
  var message = "Hello, world!";

  return message;
}
```

我们也可以在其他函数中访问这些相同的变量：

```
function f() {
  var a = 10;
  return function g() {
    var b = a + 1;
    return b;
  };
}

var g = f();
g(); // returns '11'
```

在上面的例子中，`g` 捕获了在 `f` 中声明的变量 `a`。
在任何调用 `g` 的时刻，`a` 的值都将与 `f` 中 `a` 的值绑定在一起。
即使在 `f` 运行结束后才调用 `g`，它仍然能够访问和修改 `a`。

```
function f() {
  var a = 1;

  a = 2;
  var b = g();
  a = 3;

  return b;

  function g() {
    return a;
  }
}

f(); // returns '2'
```

### 作用域规则

对于习惯了其他语言的人来说，`var` 声明有一些奇怪的作用域规则。
请看下面的例子：

```
function f(shouldInitialize: boolean) {
  if (shouldInitialize) {
    var x = 10;
  }

  return x;
}

f(true); // returns '10'
f(false); // returns 'undefined'
```

一些读者可能会对这个例子感到惊讶。
变量 `x` 是在 *`if` 块内* 声明的，然而我们却能在该块之外访问它。
这是因为 `var` 声明在其包含的函数、模块、命名空间或全局作用域中的任何地方都可以访问——这些我们稍后会讲到——而不管包含它的代码块是什么。
有些人称之为 *`var` 作用域* 或 *函数作用域*。
参数也是函数作用域的。

这些作用域规则可能导致几种类型的错误。
它们加剧的一个问题是：多次声明同一个变量并不会报错：

```
function sumMatrix(matrix: number[][]) {
  var sum = 0;
  for (var i = 0; i < matrix.length; i++) {
    var currentRow = matrix[i];
    for (var i = 0; i < currentRow.length; i++) {
      sum += currentRow[i];
    }
  }

  return sum;
}
```

也许对一些经验丰富的 JavaScript 开发者来说这很容易发现，但内层 `for` 循环会意外覆盖变量 `i`，因为 `i` 引用的是同一个函数作用域的变量。
正如经验丰富的开发者现在所知道的，类似的 bug 会逃过代码审查，并可能成为无尽的挫败感来源。

### 变量捕获的怪癖

请花点时间猜猜以下代码片段的输出是什么：

```
for (var i = 0; i < 10; i++) {
  setTimeout(function () {
    console.log(i);
  }, 100 * i);
}
```

对于不熟悉的人来说，`setTimeout` 会尝试在一定毫秒数后执行一个函数（尽管要等待其他所有东西停止运行）。

准备好了吗？看一看：

```
10
10
10
10
10
10
10
10
10
10
```

许多 JavaScript 开发者对这种行为非常熟悉，但如果你感到惊讶，你并不孤单。
大多数人期望输出是：

```
0
1
2
3
4
5
6
7
8
9
```

还记得我们前面提到的变量捕获吗？
我们传递给 `setTimeout` 的每个函数表达式实际上都引用自同一作用域中的同一个 `i`。

让我们花点时间思考这意味着什么。
`setTimeout` 会在若干毫秒后运行一个函数，*但前提是* `for` 循环已经停止执行；
到 `for` 循环停止执行时，`i` 的值已经是 `10`。
所以每次调用给定的函数时，它都会打印出 `10`！

一种常见的解决方法是用 IIFE（立即调用的函数表达式）在每次迭代时捕获 `i`：

```
for (var i = 0; i < 10; i++) {
  // capture the current state of 'i'
  // by invoking a function with its current value
  (function (i) {
    setTimeout(function () {
      console.log(i);
    }, 100 * i);
  })(i);
}
```

这个看起来奇怪的模式其实相当常见。
参数列表中的 `i` 实际上遮蔽了 `for` 循环中声明的 `i`，但因为我们把它们命名成相同的名字，所以不必对循环体做太多修改。

## `let` 声明

到现在你已经发现 `var` 有一些问题，这正是引入 `let` 语句的原因。
除了使用的关键字不同之外，`let` 语句的写法与 `var` 语句相同。

```
let hello = "Hello!";
```

关键的区别不在于语法，而在于语义，我们现在就来深入探讨。

### 块级作用域

当使用 `let` 声明变量时，它使用的是一些人称之为*词法作用域*或*块级作用域*的机制。
与使用 `var` 声明的变量（其作用域会泄漏到包含它的函数外）不同，块级作用域变量在其最近的包含块或 `for` 循环之外是不可见的。

```
function f(input: boolean) {
  let a = 100;

  if (input) {
    // Still okay to reference 'a'
    let b = a + 1;
    return b;
  }

  // Error: 'b' doesn't exist here
  return b;
}
```

这里，我们有两个局部变量 `a` 和 `b`。
`a` 的作用域限定在 `f` 的函数体内，而 `b` 的作用域限定在包含它的 `if` 语句的块内。

在 `catch` 子句中声明的变量也有类似的作用域规则。

```
try {
  throw "oh no!";
} catch (e) {
  console.log("Oh well.");
}

// Error: 'e' doesn't exist here
console.log(e);
```

块级作用域变量的另一个属性是，在实际声明它们之前不能读取或写入它们。
虽然这些变量在整个作用域中都"存在"，但直到声明为止的所有位置都属于它们的*暂时性死区*。
这只是一种复杂的说法，意思是你在 `let` 语句之前不能访问它们，幸运的是 TypeScript 会让你知道这一点。

```
a++; // illegal to use 'a' before it's declared;
let a;
```

需要注意的是，你仍然可以在声明之前*捕获*一个块级作用域变量。
唯一的限制是在声明之前调用该函数是非法的。
如果目标是 ES2015，现代运行时会抛出错误；不过目前 TypeScript 比较宽松，不会将此报告为错误。

```
function foo() {
  // okay to capture 'a'
  return a;
}

// illegal call 'foo' before 'a' is declared
// runtimes should throw an error here
foo();

let a;
```

想了解更多关于暂时性死区的信息，请参阅 [Mozilla Developer Network](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Statements/let#Temporal_dead_zone_and_errors_with_let) 上的相关内容。

### 重复声明与遮蔽

对于 `var` 声明，我们提到过你声明变量多少次都无所谓；你只会得到一个。

```
function f(x) {
  var x;
  var x;

  if (true) {
    var x;
  }
}
```

在上面的例子中，所有对 `x` 的声明实际上都指向*同一个* `x`，这是完全合法的。
这常常成为 bug 的来源。
值得庆幸的是，`let` 声明没有这么宽容。

```
let x = 10;
let x = 20; // error: can't re-declare 'x' in the same scope
```

这两个变量并不都需要是块级作用域，TypeScript 才能告诉我们有问题。

```
function f(x) {
  let x = 100; // error: interferes with parameter declaration
}

function g() {
  let x = 100;
  var x = 100; // error: can't have both declarations of 'x'
}
```

这并不是说块级作用域变量永远不能与函数作用域变量一起声明。
块级作用域变量只需要在一个明显不同的块中声明即可。

```
function f(condition, x) {
  if (condition) {
    let x = 100;
    return x;
  }

  return x;
}

f(false, 0); // returns '0'
f(true, 0); // returns '100'
```

在更嵌套的作用域中引入一个新名称的行为称为*遮蔽*。
它有点像一把双刃剑：一方面，意外的遮蔽可能引入某些 bug，另一方面它也能防止某些 bug。
例如，假设我们之前用 `let` 变量编写了 `sumMatrix` 函数。

```
function sumMatrix(matrix: number[][]) {
  let sum = 0;
  for (let i = 0; i < matrix.length; i++) {
    var currentRow = matrix[i];
    for (let i = 0; i < currentRow.length; i++) {
      sum += currentRow[i];
    }
  }

  return sum;
}
```

这个版本的循环实际上能正确执行求和，因为内层的 `i` 遮蔽了外层的 `i`。

为了写出更清晰的代码，*通常*应避免遮蔽。
虽然有些场景下利用遮蔽可能是合适的，但你应该自己做出最佳判断。

### 块级作用域变量的捕获

当我们第一次讨论 `var` 声明的变量捕获概念时，我们简要介绍了变量被捕获后的行为。
为了更直观地理解这一点，每次运行一个作用域时，它都会创建一个变量的"环境"。
即使作用域内的一切都执行完毕，这个环境及其捕获的变量仍然可以存在。

```
function theCityThatAlwaysSleeps() {
  let getCity;

  if (true) {
    let city = "Seattle";
    getCity = function () {
      return city;
    };
  }

  return getCity();
}
```

因为我们在 `city` 所在的环境中捕获了它，所以即使 `if` 块已经执行完毕，我们仍然能够访问它。

回想一下我们之前的 `setTimeout` 例子，我们最终需要使用 IIFE 来为 `for` 循环的每次迭代捕获变量的状态。
实际上，我们所做的是为捕获的变量创建一个新的变量环境。
这有点麻烦，但幸运的是，在 TypeScript 中你再也不必这样做了。

当 `let` 声明作为循环的一部分时，其行为大不相同。
这些声明并不只是为循环本身引入一个新环境，而更像是*每次迭代*创建一个新作用域。
由于这正是我们用 IIFE 所做的事情，我们可以把旧的 `setTimeout` 例子改成只使用 `let` 声明。

```
for (let i = 0; i < 10; i++) {
  setTimeout(function () {
    console.log(i);
  }, 100 * i);
}
```

正如预期的那样，这将打印出

```
0
1
2
3
4
5
6
7
8
9
```

## `const` 声明

`const` 声明是声明变量的另一种方式。

```
const numLivesForCat = 9;
```

它们类似于 `let` 声明，但顾名思义，一旦绑定，它们的值就不能改变。
换句话说，它们与 `let` 有相同的作用域规则，但你不能对它们重新赋值。

这不要与它们引用的值*不可变*的概念混淆。

```
const numLivesForCat = 9;
const kitty = {
  name: "Aurora",
  numLives: numLivesForCat,
};

// Error
kitty = {
  name: "Danielle",
  numLives: numLivesForCat,
};

// all "okay"
kitty.name = "Rory";
kitty.name = "Kitty";
kitty.name = "Cat";
kitty.numLives--;
```

除非你采取特定措施来避免，否则 `const` 变量的内部状态仍然是可修改的。
幸运的是，TypeScript 允许你指定对象的成员为 `readonly`。
[关于接口的章节](https://www.typescriptlang.org/docs/handbook/https:/www.typescriptlang.org/docs/handbook/interfaces.html)有详细信息。

## `let` 与 `const` 的比较

鉴于我们有两种作用域语义相似的声明方式，自然而然会问该用哪一种。
像大多数宽泛的问题一样，答案是：视情况而定。

应用[最小权限原则](https://wikipedia.org/wiki/Principle_of_least_privilege)，除了你打算修改的声明外，所有声明都应该使用 `const`。
理由是：如果一个变量不需要被写入，那么在同一代码库工作的其他人也不应该自动能够写入该对象，并且需要思考是否真的需要重新赋值给这个变量。
使用 `const` 还能让代码在推理数据流时更可预测。

请做出最佳判断，如果适用，不妨与团队其他成员商量。

本手册的大部分内容使用 `let` 声明。

## 解构

TypeScript 还具备另一个 ECMAScript 2015 特性：解构。
完整参考请参阅 [Mozilla Developer Network 上的文章](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Operators/Destructuring_assignment)。
在本节中，我们将给出简要概述。

### 数组解构

最简单的解构形式是数组解构赋值：

```
let input = [1, 2];
let [first, second] = input;
console.log(first); // outputs 1
console.log(second); // outputs 2
```

这会创建两个新变量，名为 `first` 和 `second`。
这等价于使用索引访问，但方便得多：

```
first = input[0];
second = input[1];
```

解构同样适用于已经声明的变量：

```
// swap variables
[first, second] = [second, first];
```

也适用于函数的参数：

```
function f([first, second]: [number, number]) {
  console.log(first);
  console.log(second);
}
f([1, 2]);
```

你可以使用 `...` 语法为列表中的剩余项创建一个变量：

```
let [first, ...rest] = [1, 2, 3, 4];
console.log(first); // outputs 1
console.log(rest); // outputs [ 2, 3, 4 ]
```

当然，因为这是 JavaScript，你可以直接忽略你不关心的尾部元素：

```
let [first] = [1, 2, 3, 4];
console.log(first); // outputs 1
```

或者忽略其他元素：

```
let [, second, , fourth] = [1, 2, 3, 4];
console.log(second); // outputs 2
console.log(fourth); // outputs 4
```

### 元组解构

元组可以像数组一样被解构；解构出来的变量会获得对应元组元素的类型：

```
let tuple: [number, string, boolean] = [7, "hello", true];

let [a, b, c] = tuple; // a: number, b: string, c: boolean
```

解构超出元组元素范围的成员是错误的：

```
let [a, b, c, d] = tuple; // Error, no element at index 3
```

和数组一样，你可以用 `...` 解构元组的剩余部分，得到一个更短的元组：

```
let [a, ...bc] = tuple; // bc: [string, boolean]
let [a, b, c, ...d] = tuple; // d: [], the empty tuple
```

或者忽略尾部元素，或其他元素：

```
let [a] = tuple; // a: number
let [, b] = tuple; // b: string
```

### 对象解构

你也可以解构对象：

```
let o = {
  a: "foo",
  b: 12,
  c: "bar",
};
let { a, b } = o;
```

这会从 `o.a` 和 `o.b` 创建新变量 `a` 和 `b`。
注意，如果不需要 `c`，你可以跳过它。

和数组解构一样，你可以只赋值而不声明：

```
({ a, b } = { a: "baz", b: 101 });
```

注意，我们必须用括号把这个语句括起来。
JavaScript 通常把 `{` 解析为块的开始。

你可以使用 `...` 语法为对象中的剩余项创建一个变量：

```
let { a, ...passthrough } = o;
let total = passthrough.b + passthrough.c.length;
```

#### 属性重命名

你也可以给属性起不同的名字：

```
let { a: newName1, b: newName2 } = o;
```

这里的语法开始变得令人困惑。
你可以把 `a: newName1` 读作 "`a` 作为 `newName1`"。
方向是从左到右，就好像你写了：

```
let newName1 = o.a;
let newName2 = o.b;
```

令人困惑的是，这里的冒号*并不*表示类型。
如果要指定类型，仍然需要在整个解构之后写：

```
let { a: newName1, b: newName2 }: { a: string; b: number } = o;
```

#### 默认值

默认值允许你在属性为 undefined 时指定一个默认值：

```
function keepWholeObject(wholeObject: { a: string; b?: number }) {
  let { a, b = 1001 } = wholeObject;
}
```

在这个例子中，`b?` 表示 `b` 是可选的，因此它可能是 `undefined`。
现在 `keepWholeObject` 有一个 `wholeObject` 的变量，以及属性 `a` 和 `b`，即使 `b` 是 undefined。

## 函数声明

解构也适用于函数声明。
对于简单的情况，这很直接：

```
type C = { a: string; b?: number };
function f({ a, b }: C): void {
  // ...
}
```

但为参数指定默认值更为常见，而在解构中正确设置默认值可能有些棘手。
首先，你需要记住把模式放在默认值之前。

```
function f({ a = "", b = 0 } = {}): void {
  // ...
}
f();
```

> 上面的代码片段是类型推断的一个例子，手册前面已经解释过。

然后，你需要记住为解构属性上的可选属性提供默认值，而不是主初始化器。
记住 `C` 定义时 `b` 是可选的：

```
function f({ a, b = 0 } = { a: "" }): void {
  // ...
}
f({ a: "yes" }); // ok, default b = 0
f(); // ok, default to { a: "" }, which then defaults b = 0
f({}); // error, 'a' is required if you supply an argument
```

使用解构时要谨慎。
正如前面的例子所示，除了最简单的解构表达式之外，其他解构表达式都容易令人困惑。
对于深度嵌套的解构尤其如此，即使不叠加重命名、默认值和类型注解，它也*真的*很难理解。
尽量让解构表达式保持小而简单。
你总是可以自己写出解构所生成的赋值语句。

## 展开

展开运算符是解构的反面。
它允许你把一个数组展开到另一个数组中，或者把一个对象展开到另一个对象中。
例如：

```
let first = [1, 2];
let second = [3, 4];
let bothPlus = [0, ...first, ...second, 5];
```

这会让 bothPlus 的值为 `[0, 1, 2, 3, 4, 5]`。
展开会创建 `first` 和 `second` 的浅拷贝。
它们不会因展开而改变。

你也可以展开对象：

```
let defaults = { food: "spicy", price: "$$", ambiance: "noisy" };
let search = { ...defaults, food: "rich" };
```

现在 `search` 是 `{ food: "rich", price: "$$", ambiance: "noisy" }`。
对象展开比数组展开更复杂。
和数组展开一样，它从左到右进行，但结果仍然是一个对象。
这意味着展开对象中靠后的属性会覆盖靠前的属性。
所以如果我们将前面的例子改为在末尾展开：

```
let defaults = { food: "spicy", price: "$$", ambiance: "noisy" };
let search = { food: "rich", ...defaults };
```

那么 `defaults` 中的 `food` 属性会覆盖 `food: "rich"`，这在本例中并不是我们想要的。

对象展开还有一些其他令人意外的限制。
首先，它只包含对象的[自有可枚举属性](https://developer.mozilla.org/docs/Web/JavaScript/Enumerability_and_ownership_of_properties)。
基本上，这意味着当你展开一个对象的实例时，会丢失方法：

```
class C {
  p = 12;
  m() {}
}
let c = new C();
let clone = { ...c };
clone.p; // ok
clone.m(); // error!
```

其次，TypeScript 编译器不允许展开泛型函数中的类型参数。
该特性预计会在语言的未来版本中加入。

## `using` 声明

`using` 声明是 JavaScript 即将推出的特性，属于 [Stage 3 显式资源管理](https://github.com/tc39/proposal-explicit-resource-management)提案的一部分。
`using` 声明很像 `const` 声明，不同之处在于它把所绑定值的*生命周期*与变量的*作用域*关联起来。

当控制流退出包含 `using` 声明的块时，会执行所声明值的 `[Symbol.dispose]()` 方法，从而让该值执行清理工作：

```
function f() {
  using x = new C();
  doSomethingWith(x);
} // `x[Symbol.dispose]()` is called
```

在运行时，这产生的效果*大致*等同于以下代码：

```
function f() {
  const x = new C();
  try {
    doSomethingWith(x);
  }
  finally {
    x[Symbol.dispose]();
  }
}
```

`using` 声明在处理持有本地引用（如文件句柄）的 JavaScript 对象时，对于避免内存泄漏非常有用：

```
{
  using file = await openFile();
  file.write(text);
  doSomethingThatMayThrow();
} // `file` is disposed, even if an error is thrown
```

或者用于像 tracing 这样的作用域内操作：

```
function f() {
  using activity = new TraceActivity("f"); // traces entry into function
  // ...
} // traces exit of function
```

与 `var`、`let` 和 `const` 不同，`using` 声明不支持解构。

### `null` 与 `undefined`

需要注意的是，该值可以是 `null` 或 `undefined`，在这种情况下，块结束时不会执行任何清理：

```
{
  using x = b ? new C() : null;
  // ...
}
```

这*大致*等同于：

```
{
  const x = b ? new C() : null;
  try {
    // ...
  }
  finally {
    x?.[Symbol.dispose]();
  }
}
```

这使你可以在声明 `using` 声明时有条件地获取资源，而无需复杂的分支或重复代码。

### 定义可释放的资源

你可以通过实现 `Disposable` 接口来表明你编写的类或对象是可释放的：

```
// from the default lib:
interface Disposable {
  [Symbol.dispose](): void;
}

// usage:
class TraceActivity implements Disposable {
  readonly name: string;
  constructor(name: string) {
    this.name = name;
    console.log(`Entering: ${name}`);
  }

  [Symbol.dispose](): void {
    console.log(`Exiting: ${name}`);
  }
}

function f() {
  using _activity = new TraceActivity("f");
  console.log("Hello world!");
}

f();
// prints:
//   Entering: f
//   Hello world!
//   Exiting: f
```

## `await using` 声明

某些资源或操作的清理可能需要异步执行。为此，[显式资源管理](https://github.com/tc39/proposal-explicit-resource-management)提案还引入了 `await using` 声明：

```
async function f() {
  await using x = new C();
} // `await x[Symbol.asyncDispose]()` is invoked
```

当控制流离开包含它的块时，`await using` 声明会调用并*等待*其值的 `[Symbol.asyncDispose]()` 方法。
这允许进行异步清理，例如数据库事务执行回滚或提交，或者文件流在关闭前将任何待写入的数据刷新到存储中。

和 `await` 一样，`await using` 只能在 `async` 函数或方法中使用，或者在模块的顶层使用。

### 定义异步可释放的资源

正如 `using` 依赖于 `Disposable` 对象一样，`await using` 依赖于 `AsyncDisposable` 对象：

```
// from the default lib:
interface AsyncDisposable {
  [Symbol.asyncDispose]: PromiseLike<void>;
}

// usage:
class DatabaseTransaction implements AsyncDisposable {
  public success = false;
  private db: Database | undefined;

  private constructor(db: Database) {
    this.db = db;
  }

  static async create(db: Database) {
    await db.execAsync("BEGIN TRANSACTION");
    return new DatabaseTransaction(db);
  }

  async [Symbol.asyncDispose]() {
    if (this.db) {
      const db = this.db;
      this.db = undefined;
      if (this.success) {
        await db.execAsync("COMMIT TRANSACTION");
      }
      else {
        await db.execAsync("ROLLBACK TRANSACTION");
      }
    }
  }
}

async function transfer(db: Database, account1: Account, account2: Account, amount: number) {
  await using tx = await DatabaseTransaction.create(db);
  if (await debitAccount(db, account1, amount)) {
    await creditAccount(db, account2, amount);
  }
  // if an exception is thrown before this line, the transaction will roll back
  tx.success = true;
  // now the transaction will commit
}
```

### `await using` 与 `await` 的比较

`await using` 声明中的 `await` 关键字只表示资源的*释放*会被 `await`。
它并*不* `await` 值本身：

```
{
  await using x = getResourceSynchronously();
} // performs `await x[Symbol.asyncDispose]()`

{
  await using y = await getResourceAsynchronously();
} // performs `await y[Symbol.asyncDispose]()`
```

### `await using` 与 `return`

需要注意的是，如果你在一个返回 `Promise` 却没有先 `await` 它的 `async` 函数中使用 `await using` 声明，这种行为有一个小陷阱：

```
function g() {
  return Promise.reject("error!");
}

async function f() {
  await using x = new C();
  return g(); // missing an `await`
}
```

因为返回的 promise 没有被 `await`，JavaScript 运行时可能会报告未处理的拒绝（unhandled rejection），因为在等待 `x` 的异步释放时执行会暂停，而此时并没有订阅返回的 promise。不过，这并不是 `await using` 独有的问题，因为使用 `try..finally` 的 `async` 函数也可能出现这种情况：

```
async function f() {
  try {
    return g(); // also reports an unhandled rejection
  }
  finally {
    await somethingElse();
  }
}
```

为避免这种情况，如果返回值可能是 `Promise`，建议你对返回值使用 `await`：

```
async function f() {
  await using x = new C();
  return await g();
}
```

## `for` 和 `for..of` 语句中的 `using` 与 `await using`

`using` 和 `await using` 都可以在 `for` 语句中使用：

```
for (using x = getReader(); !x.eof; x.next()) {
  // ...
}
```

在这种情况下，`x` 的生命周期限定在整个 `for` 语句内，只有当控制流由于 `break`、`return`、`throw` 或循环条件为 false 而离开循环时，才会释放它。

除了 `for` 语句之外，这两种声明也可以在 `for..of` 语句中使用：

```
function * g() {
  yield createResource1();
  yield createResource2();
}

for (using x of g()) {
  // ...
}
```

这里，`x` 会在*每次循环迭代*结束时被释放，然后用下一个值重新初始化。
这在消费由生成器一次产生一个的资源时尤其有用。

## 旧运行时中的 `using` 与 `await using`

只要使用兼容的 `Symbol.dispose`/`Symbol.asyncDispose` polyfill（例如最近版本 NodeJS 默认提供的那个），在面向较旧的 ECMAScript 版本时也可以使用 `using` 和 `await using` 声明。

---
title: "条件类型"
source: https://www.typescriptlang.org/docs/handbook/2/conditional-types.html
translated: true
---

在大多数有用程序的核心，我们都必须根据输入做出决策。
JavaScript 程序也不例外，但鉴于值可以被轻松地检查，这些决策也基于输入的类型。
*条件类型*有助于描述输入类型与输出类型之间的关系。

```
interface Animal {
  live(): void;
}
interface Dog extends Animal {
  woof(): void;
}
 
type Example1 = Dog extends Animal ? number : string;
 
type Example2 = RegExp extends Animal ? number : string;
```

条件类型采用的形式有点像 JavaScript 中的条件表达式（`condition ? trueExpression : falseExpression`）：

```
  SomeType extends OtherType ? TrueType : FalseType;
```

当 `extends` 左侧的类型可赋值给右侧的类型时，你将得到第一个分支（"true" 分支）中的类型；否则你将得到后一个分支（"false" 分支）中的类型。

从上面的例子来看，条件类型可能一时看不出有什么用处——我们自己就能判断 `Dog extends Animal` 是否成立，并选择 `number` 或 `string`！
但条件类型的威力来自于将它们与泛型一起使用。

例如，让我们看看下面这个 `createLabel` 函数：

```
interface IdLabel {
  id: number /* some fields */;
}
interface NameLabel {
  name: string /* other fields */;
}
 
function createLabel(id: number): IdLabel;
function createLabel(name: string): NameLabel;
function createLabel(nameOrId: string | number): IdLabel | NameLabel;
function createLabel(nameOrId: string | number): IdLabel | NameLabel {
  throw "unimplemented";
}
```

createLabel 的这些重载描述了一个单一的 JavaScript 函数，它根据输入的类型做出选择。请注意以下几点：

1. 如果一个库不得不在其整个 API 中一遍又一遍地做出同样类型的选择，这会变得很麻烦。
2. 我们必须创建三个重载：一个用于我们*确定*类型的每种情况（一个针对 `string`，一个针对 `number`），还有一个用于最一般的情况（接受 `string | number`）。对于 `createLabel` 能处理的每一种新类型，重载的数量都会呈指数级增长。

相反，我们可以把那段逻辑编码成一个条件类型：

```
type NameOrId<T extends number | string> = T extends number
  ? IdLabel
  : NameLabel;
```

然后我们可以使用这个条件类型，把重载简化为一个没有重载的单一函数。

```
function createLabel<T extends number | string>(idOrName: T): NameOrId<T> {
  throw "unimplemented";
}
 
let a = createLabel("typescript");
 
let b = createLabel(2.8);
 
let c = createLabel(Math.random() ? "hello" : 42);
```

## 条件类型约束

通常，条件类型中的检查会为我们提供一些新的信息。
就像使用类型保护进行收窄可以得到更具体的类型一样，条件类型的 true 分支会用我们检查所针对的类型进一步约束泛型。

例如，让我们看看下面的代码：

```
type MessageOf<T> = T["message"];
```

在这个例子中，TypeScript 会报错，因为不知道 `T` 是否有一个名为 `message` 的属性。
我们可以约束 `T`，这样 TypeScript 就不会再抱怨了：

```
type MessageOf<T extends { message: unknown }> = T["message"];
 
interface Email {
  message: string;
}
 
type EmailMessageContents = MessageOf<Email>;
```

不过，如果我们希望 `MessageOf` 接受任何类型，并且在没有 `message` 属性时默认返回类似 `never` 的类型，该怎么办呢？
我们可以通过把约束移出并引入一个条件类型来做到这一点：

```
type MessageOf<T> = T extends { message: unknown } ? T["message"] : never;
 
interface Email {
  message: string;
}
 
interface Dog {
  bark(): void;
}
 
type EmailMessageContents = MessageOf<Email>;
 
type DogMessageContents = MessageOf<Dog>;
```

在 true 分支中，TypeScript 知道 `T`*一定*会有 `message` 属性。

作为另一个例子，我们还可以编写一个名为 `Flatten` 的类型，它把数组类型展平为元素类型，但对其他类型则保持原样：

```
type Flatten<T> = T extends any[] ? T[number] : T;
 
// Extracts out the element type.
type Str = Flatten<string[]>;
 
// Leaves the type alone.
type Num = Flatten<number>;
```

当 `Flatten` 接收一个数组类型时，它使用带 `number` 的索引访问来取出 `string[]` 的元素类型。
否则，它只是返回传入的类型。

## 在条件类型中推断

我们刚刚发现自己在用条件类型来应用约束，然后提取出类型。
这最终成为一种非常常见的操作，而条件类型让它变得更简单。

条件类型为我们提供了一种方法，可以使用 `infer` 关键字从 true 分支中我们比较的类型进行推断。
例如，我们可以推断出 `Flatten` 中的元素类型，而不是用索引访问类型"手动"把它取出来：

```
type Flatten<Type> = Type extends Array<infer Item> ? Item : Type;
```

在这里，我们使用 `infer` 关键字声明式地引入了一个名为 `Item` 的新泛型类型变量，而不是在 true 分支中指定如何取出 `Type` 的元素类型。
这让我们不必再去思考如何深入挖掘和剖析我们感兴趣的类型的结构。

我们可以使用 `infer` 关键字编写一些有用的辅助类型别名。
例如，对于简单的情况，我们可以从函数类型中提取出返回类型：

```
type GetReturnType<Type> = Type extends (...args: never[]) => infer Return
  ? Return
  : never;
 
type Num = GetReturnType<() => number>;
 
type Str = GetReturnType<(x: string) => string>;
 
type Bools = GetReturnType<(a: boolean, b: boolean) => boolean[]>;
```

当从具有多个调用签名的类型（例如重载函数的类型）进行推断时，推断是基于*最后一个*签名进行的（它大概是最宽松的、包罗万象的情况）。无法根据一组参数类型来执行重载解析。

```
declare function stringOrNum(x: string): number;
declare function stringOrNum(x: number): string;
declare function stringOrNum(x: string | number): string | number;
 
type T1 = ReturnType<typeof stringOrNum>;
```

## 分布式条件类型

当条件类型作用于泛型类型时，如果给定一个联合类型，它们就会变成*分布式的*。
例如，看看下面的代码：

```
type ToArray<Type> = Type extends any ? Type[] : never;
```

如果把一个联合类型代入 `ToArray`，那么条件类型将应用于该联合的每个成员。

```
type ToArray<Type> = Type extends any ? Type[] : never;
 
type StrArrOrNumArr = ToArray<string | number>;
```

这里发生的是，`ToArray` 在以下类型上进行分配：

```
  string | number;
```

并对联合中的每个成员类型进行映射，实际上相当于：

```
  ToArray<string> | ToArray<number>;
```

这让我们得到：

```
  string[] | number[];
```

通常，分配性是我们想要的行为。
要避免这种行为，可以用方括号把 `extends` 关键字的两侧括起来。

```
type ToArrayNonDist<Type> = [Type] extends [any] ? Type[] : never;
 
// 'ArrOfStrOrNum' is no longer a union.
type ArrOfStrOrNum = ToArrayNonDist<string | number>;
```

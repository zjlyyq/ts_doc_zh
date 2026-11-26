---
title: "工具类型"
source: https://www.typescriptlang.org/docs/handbook/utility-types.html
translated: true
---

TypeScript 提供了几个工具类型，以便于进行常见的类型转换。这些工具类型是全局可用的。

## `Awaited<Type>`

> 发布于：
> [4.5](https://www.typescriptlang.org/docs/handbook/https:/www.typescriptlang.org/docs/handbook/release-notes/typescript-4-5.html#the-awaited-type-and-promise-improvements))

这个类型旨在模拟 `async` 函数中 `await` 这样的操作，或者 `Promise` 上的 `.then()` 方法——具体来说，是它们递归解包 `Promise` 的方式。

### 示例

```
type A = Awaited<Promise<string>>;
 
type B = Awaited<Promise<Promise<number>>>;
 
type C = Awaited<boolean | Promise<number>>;
```

## `Partial<Type>`

> 发布于：  
> [2.1](https://www.typescriptlang.org/docs/handbook/https:/www.typescriptlang.org/docs/handbook/release-notes/typescript-2-1.html#partial-readonly-record-and-pick)

构造一个类型，其中 `Type` 的所有属性都被设为可选。这个工具将返回一个表示给定类型所有子集的类型。

### 示例

```
interface Todo {
  title: string;
  description: string;
}
 
function updateTodo(todo: Todo, fieldsToUpdate: Partial<Todo>) {
  return { ...todo, ...fieldsToUpdate };
}
 
const todo1 = {
  title: "organize desk",
  description: "clear clutter",
};
 
const todo2 = updateTodo(todo1, {
  description: "throw out trash",
});
```

## `Required<Type>`

> 发布于：  
> [2.8](https://www.typescriptlang.org/docs/handbook/https:/www.typescriptlang.org/docs/handbook/release-notes/typescript-2-8.html#improved-control-over-mapped-type-modifiers)

构造一个由 `Type` 的所有属性组成的类型，且所有属性都被设为必需。它是 [`Partial`](#partialtype) 的反面。

### 示例

```
interface Props {
  a?: number;
  b?: string;
}
 
const obj: Props = { a: 5 };
 
const obj2: Required<Props> = { a: 5 };
```

## `Readonly<Type>`

> 发布于：  
> [2.1](https://www.typescriptlang.org/docs/handbook/https:/www.typescriptlang.org/docs/handbook/release-notes/typescript-2-1.html#partial-readonly-record-and-pick)

构造一个类型，其中 `Type` 的所有属性都被设为 `readonly`，这意味着所构造类型的属性不能被重新赋值。

### 示例

```
interface Todo {
  title: string;
}
 
const todo: Readonly<Todo> = {
  title: "Delete inactive users",
};
 
todo.title = "Hello";
```

这个工具对于表示那些在运行时会失败的赋值表达式很有用（即试图重新赋值一个[冻结对象](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Object/freeze)的属性时）。

### `Object.freeze`

```
function freeze<Type>(obj: Type): Readonly<Type>;
```

## `Record<Keys, Type>`

> 发布于：  
> [2.1](https://www.typescriptlang.org/docs/handbook/https:/www.typescriptlang.org/docs/handbook/release-notes/typescript-2-1.html#partial-readonly-record-and-pick)

构造一个对象类型，其属性键为 `Keys`，属性值为 `Type`。这个工具可用于把一个类型的属性映射到另一个类型。

### 示例

```
type CatName = "miffy" | "boris" | "mordred";
 
interface CatInfo {
  age: number;
  breed: string;
}
 
const cats: Record<CatName, CatInfo> = {
  miffy: { age: 10, breed: "Persian" },
  boris: { age: 5, breed: "Maine Coon" },
  mordred: { age: 16, breed: "British Shorthair" },
};
 
cats.boris;
```

## `Pick<Type, Keys>`

> 发布于：  
> [2.1](https://www.typescriptlang.org/docs/handbook/https:/www.typescriptlang.org/docs/handbook/release-notes/typescript-2-1.html#partial-readonly-record-and-pick)

通过从 `Type` 中挑选一组属性 `Keys`（字符串字面量或字符串字面量的联合）来构造一个类型。

### 示例

```
interface Todo {
  title: string;
  description: string;
  completed: boolean;
}
 
type TodoPreview = Pick<Todo, "title" | "completed">;
 
const todo: TodoPreview = {
  title: "Clean room",
  completed: false,
};
 
todo;
```

## `Omit<Type, Keys>`

> 发布于：  
> [3.5](https://www.typescriptlang.org/docs/handbook/https:/www.typescriptlang.org/docs/handbook/release-notes/typescript-3-5.html#the-omit-helper-type)

通过从 `Type` 中挑选所有属性然后移除 `Keys`（字符串字面量或字符串字面量的联合）来构造一个类型。它是 [`Pick`](#picktype-keys) 的反面。

### 示例

```
interface Todo {
  title: string;
  description: string;
  completed: boolean;
  createdAt: number;
}
 
type TodoPreview = Omit<Todo, "description">;
 
const todo: TodoPreview = {
  title: "Clean room",
  completed: false,
  createdAt: 1615544252770,
};
 
todo;
 
type TodoInfo = Omit<Todo, "completed" | "createdAt">;
 
const todoInfo: TodoInfo = {
  title: "Pick up kids",
  description: "Kindergarten closes at 5pm",
};
 
todoInfo;
```

## `Exclude<UnionType, ExcludedMembers>`

> 发布于：  
> [2.8](https://www.typescriptlang.org/docs/handbook/https:/www.typescriptlang.org/docs/handbook/release-notes/typescript-2-8.html#predefined-conditional-types)

通过从 `UnionType` 中排除所有可赋值给 `ExcludedMembers` 的联合成员来构造一个类型。

### 示例

```
type T0 = Exclude<"a" | "b" | "c", "a">;
type T1 = Exclude<"a" | "b" | "c", "a" | "b">;
type T2 = Exclude<string | number | (() => void), Function>;
 
type Shape =
  | { kind: "circle"; radius: number }
  | { kind: "square"; x: number }
  | { kind: "triangle"; x: number; y: number };
 
type T3 = Exclude<Shape, { kind: "circle" }>
```

## `Extract<Type, Union>`

> 发布于：  
> [2.8](https://www.typescriptlang.org/docs/handbook/https:/www.typescriptlang.org/docs/handbook/release-notes/typescript-2-8.html#predefined-conditional-types)

通过从 `Type` 中提取所有可赋值给 `Union` 的联合成员来构造一个类型。

### 示例

```
type T0 = Extract<"a" | "b" | "c", "a" | "f">;
type T1 = Extract<string | number | (() => void), Function>;
 
type Shape =
  | { kind: "circle"; radius: number }
  | { kind: "square"; x: number }
  | { kind: "triangle"; x: number; y: number };
 
type T2 = Extract<Shape, { kind: "circle" }>
```

## `NonNullable<Type>`

> 发布于：  
> [2.8](https://www.typescriptlang.org/docs/handbook/https:/www.typescriptlang.org/docs/handbook/release-notes/typescript-2-8.html#predefined-conditional-types)

通过从 `Type` 中排除 `null` 和 `undefined` 来构造一个类型。

### 示例

```
type T0 = NonNullable<string | number | undefined>;
type T1 = NonNullable<string[] | null | undefined>;
```

## `Parameters<Type>`

> 发布于：  
> [3.1](https://github.com/microsoft/TypeScript/pull/26243)

根据函数类型 `Type` 的参数所用到的类型来构造一个元组类型。

对于重载函数，这将是*最后一个*签名的参数；参见[在条件类型中进行推断](2/conditional-types.md#inferring-within-conditional-types)。

### 示例

```
declare function f1(arg: { a: number; b: string }): void;
 
type T0 = Parameters<() => string>;
type T1 = Parameters<(s: string) => void>;
type T2 = Parameters<<T>(arg: T) => T>;
type T3 = Parameters<typeof f1>;
type T4 = Parameters<any>;
type T5 = Parameters<never>;
type T6 = Parameters<string>;
type T7 = Parameters<Function>;
```

## `ConstructorParameters<Type>`

> 发布于：  
> [3.1](https://github.com/microsoft/TypeScript/pull/26243)

根据构造函数类型的参数类型来构造一个元组或数组类型。它产生一个包含所有参数类型的元组类型（如果 `Type` 不是函数，则为 `never` 类型）。

### 示例

```
type T0 = ConstructorParameters<ErrorConstructor>;
type T1 = ConstructorParameters<FunctionConstructor>;
type T2 = ConstructorParameters<RegExpConstructor>;
class C {
  constructor(a: number, b: string) {}
}
type T3 = ConstructorParameters<typeof C>;
type T4 = ConstructorParameters<any>;
 
type T5 = ConstructorParameters<Function>;
```

## `ReturnType<Type>`

> 发布于：  
> [2.8](https://www.typescriptlang.org/docs/handbook/https:/www.typescriptlang.org/docs/handbook/release-notes/typescript-2-8.html#predefined-conditional-types)

构造一个由函数 `Type` 的返回类型组成的类型。

对于重载函数，这将是*最后一个*签名的返回类型；参见[在条件类型中进行推断](2/conditional-types.md#inferring-within-conditional-types)。

### 示例

```
declare function f1(): { a: number; b: string };
 
type T0 = ReturnType<() => string>;
type T1 = ReturnType<(s: string) => void>;
type T2 = ReturnType<<T>() => T>;
type T3 = ReturnType<<T extends U, U extends number[]>() => T>;
type T4 = ReturnType<typeof f1>;
type T5 = ReturnType<any>;
type T6 = ReturnType<never>;
type T7 = ReturnType<string>;
type T8 = ReturnType<Function>;
```

## `InstanceType<Type>`

> 发布于：  
> [2.8](https://www.typescriptlang.org/docs/handbook/https:/www.typescriptlang.org/docs/handbook/release-notes/typescript-2-8.html#predefined-conditional-types)

构造一个由 `Type` 中构造函数的实例类型组成的类型。

### 示例

```
class C {
  x = 0;
  y = 0;
}
 
type T0 = InstanceType<typeof C>;
type T1 = InstanceType<any>;
type T2 = InstanceType<never>;
type T3 = InstanceType<string>;
type T4 = InstanceType<Function>;
```

## `NoInfer<Type>`

> 发布于：  
> [5.4](https://www.typescriptlang.org/docs/handbook/https:/www.typescriptlang.org/docs/handbook/release-notes/typescript-5-4.html#the-noinfer-utility-type)

阻止对所包含的类型进行推断。除了阻止推断之外，`NoInfer<Type>` 与 `Type` 完全相同。

### 示例

```
function createStreetLight<C extends string>(
  colors: C[],
  defaultColor?: NoInfer<C>,
) {
  // ...
}

createStreetLight(["red", "yellow", "green"], "red");  // OK
createStreetLight(["red", "yellow", "green"], "blue");  // Error
```

## `ThisParameterType<Type>`

> 发布于：  
> [3.3](https://github.com/microsoft/TypeScript/pull/28920)

提取一个函数类型中 [this](https://www.typescriptlang.org/docs/handbook/https:/www.typescriptlang.org/docs/handbook/functions.html#this-parameters) 参数的类型；如果该函数类型没有 `this` 参数，则为 [unknown](https://www.typescriptlang.org/docs/handbook/https:/www.typescriptlang.org/docs/handbook/release-notes/typescript-3-0.html#new-unknown-top-type)。

### 示例

```
function toHex(this: Number) {
  return this.toString(16);
}
 
function numberToString(n: ThisParameterType<typeof toHex>) {
  return toHex.apply(n);
}
```

## `OmitThisParameter<Type>`

> 发布于：  
> [3.3](https://github.com/microsoft/TypeScript/pull/28920)

从 `Type` 中移除 [`this`](https://www.typescriptlang.org/docs/handbook/https:/www.typescriptlang.org/docs/handbook/functions.html#this-parameters) 参数。如果 `Type` 没有显式声明 `this` 参数，结果就只是 `Type`。否则，会基于 `Type` 创建一个新的、没有 `this` 参数的函数类型。泛型会被擦除，只有最后一个重载签名会被传播到新的函数类型中。

### 示例

```
function toHex(this: Number) {
  return this.toString(16);
}
 
const fiveToHex: OmitThisParameter<typeof toHex> = toHex.bind(5);
 
console.log(fiveToHex());
```

## `ThisType<Type>`

> 发布于：  
> [2.3](https://github.com/microsoft/TypeScript/pull/14141)

这个工具并不返回一个转换后的类型。相反，它充当一个上下文 [`this`](https://www.typescriptlang.org/docs/handbook/https:/www.typescriptlang.org/docs/handbook/functions.html#this) 类型的标记。请注意，要使用这个工具，必须启用 [`noImplicitThis`](https://www.typescriptlang.org/tsconfig#noImplicitThis) 标志。

### 示例

```
type ObjectDescriptor<D, M> = {
  data?: D;
  methods?: M & ThisType<D & M>; // Type of 'this' in methods is D & M
};
 
function makeObject<D, M>(desc: ObjectDescriptor<D, M>): D & M {
  let data: object = desc.data || {};
  let methods: object = desc.methods || {};
  return { ...data, ...methods } as D & M;
}
 
let obj = makeObject({
  data: { x: 0, y: 0 },
  methods: {
    moveBy(dx: number, dy: number) {
      this.x += dx; // Strongly typed this
      this.y += dy; // Strongly typed this
    },
  },
});
 
obj.x = 10;
obj.y = 20;
obj.moveBy(5, 5);
```

在上面的例子中，传给 `makeObject` 的参数中的 `methods` 对象具有一个包含 `ThisType<D & M>` 的上下文类型，因此 `methods` 对象中方法的 [this](https://www.typescriptlang.org/docs/handbook/https:/www.typescriptlang.org/docs/handbook/functions.html#this) 类型就是 `{ x: number, y: number } & { moveBy(dx: number, dy: number): void }`。请注意，`methods` 属性的类型是如何同时充当推断目标以及方法中 `this` 类型的来源的。

`ThisType<T>` 标记接口只是在 `lib.d.ts` 中声明的一个空接口。除了能在对象字面量的上下文类型中被识别之外，这个接口的行为与任何空接口一样。

## 内部字符串操作类型

### `Uppercase<StringType>`

### `Lowercase<StringType>`

### `Capitalize<StringType>`

### `Uncapitalize<StringType>`

为了帮助处理模板字符串字面量周围的字符串操作，TypeScript 包含了一组可用于在类型系统中进行字符串操作的类型。你可以在[模板字面量类型](2/template-literal-types.md#uppercasestringtype)文档中找到它们。

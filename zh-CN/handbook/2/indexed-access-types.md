---
title: "索引访问类型"
source: https://www.typescriptlang.org/docs/handbook/2/indexed-access-types.html
translated: true
---

我们可以使用*索引访问类型*来查找另一个类型上的特定属性：

```
type Person = { age: number; name: string; alive: boolean };
type Age = Person["age"];
```

用于索引的类型本身也是一个类型，因此我们可以使用联合类型、`keyof` 或其他任何类型：

```
type I1 = Person["age" | "name"];
 
type I2 = Person[keyof Person];
 
type AliveOrName = "alive" | "name";
type I3 = Person[AliveOrName];
```

如果你尝试索引一个不存在的属性，甚至会看到一个错误：

```
type I1 = Person["alve"];
```

使用任意类型进行索引的另一个例子是使用 `number` 来获取数组元素的类型。
我们可以将其与 `typeof` 结合使用，以便方便地捕获数组字面量的元素类型：

```
const MyArray = [
  { name: "Alice", age: 15 },
  { name: "Bob", age: 23 },
  { name: "Eve", age: 38 },
];
 
type Person = typeof MyArray[number];
type Age = typeof MyArray[number]["age"];
// Or
type Age2 = Person["age"];
```

在索引时只能使用类型，这意味着你不能使用 `const` 来创建变量引用：

```
const key = "age";
type Age = Person[key];
```

不过，你可以使用类型别名来实现类似风格的重构：

```
type key = "age";
type Age = Person[key];
```

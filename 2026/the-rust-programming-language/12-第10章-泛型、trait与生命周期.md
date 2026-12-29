[← 返回目录](2026/the-rust-programming-language/README.md)

<a id="sec-ch10"></a>

# 10. 泛型、trait 与生命周期

每种编程语言都有各种工具来有效地处理概念的重用。在 Rust 中，这样的工具之一就是泛型（generic）：具体类型或其他属性的抽象替代品。我们可以表达泛型的行为，或者它们之间如何相互关联，而不必知道在编译和运行代码时什么会占据它们的位置。

函数可以接收某个泛型类型的参数，而不是像 `i32` 或 `String` 这样的具体类型，就像函数可以接收未知值的参数来对多个具体值运行相同的代码一样。事实上，我们在[第 6 章](#sec-ch6)中已经用 `Option<T>` 使用过泛型，在[第 8 章](#sec-ch8)中用过 `Vec<T>` 和 `HashMap<K, V>`，在[第 9 章](#sec-ch9)中用过 `Result<T, E>`。在本章中，你将探索如何用泛型定义自己的类型、函数和方法！

首先，我们会回顾如何提取函数以减少代码重复。然后，我们会使用同样的技术，从两个仅参数类型不同的函数构造出一个泛型函数。我们还会解释如何在结构体和枚举定义中使用泛型类型。

然后，你将学习如何使用 trait 以泛型的方式定义行为。你可以将 trait 与泛型类型结合，把泛型类型约束为只接受具有特定行为的类型，而不是接受任意类型。

最后，我们将讨论生命周期：这是一种特殊的泛型，它向编译器提供引用之间如何相互关联的信息。生命周期让我们能够向编译器提供关于被借用值的足够信息，以便编译器在更多情况下能确保引用有效，而如果没有我们的帮助，编译器做到这一点的情况会更少。

<a id="sec-10.1"></a>

## 10.1 通过提取函数消除重复

泛型允许我们用表示多种类型的占位符替换特定类型，从而消除代码重复。在深入泛型语法之前，让我们先看看如何以不涉及泛型类型的方式消除重复：通过提取一个函数，用表示多个值的占位符替换特定值。然后，我们再将同样的技术应用到提取泛型函数上！通过观察如何识别可以提取到函数中的重复代码，你就能开始识别可以使用泛型的重复代码。

我们先从示例 10-1 中的简短程序开始，它找出一个列表中的最大数字。

**文件名**：`src/main.rs`

```rust
fn main() {
    let number_list = vec![34, 50, 25, 100, 65];

    let mut largest = &number_list[0];

    for number in &number_list {
        if number > largest {
            largest = number;
        }
    }

    println!("The largest number is {largest}");
}
```

**示例 10-1**：在数字列表中找出最大数字

我们将整数列表存储在变量 `number_list` 中，并把列表中第一个数字的引用放入名为 `largest` 的变量。然后我们遍历列表中的所有数字，如果当前数字大于存储在 `largest` 中的数字，就替换该变量中的引用。然而，如果当前数字小于或等于目前遇到的最大数字，变量就不会改变，代码继续处理列表中的下一个数字。在考察完列表中的所有数字之后，`largest` 应该指向最大的数字，在这里就是 `100`。

现在我们被要求在两个不同的数字列表中找出最大数字。为此，我们可以选择复制示例 10-1 中的代码，在程序的两个不同位置使用同样的逻辑，如示例 10-2 所示。

**文件名**：`src/main.rs`

```rust
fn main() {
    let number_list = vec![34, 50, 25, 100, 65];

    let mut largest = &number_list[0];

    for number in &number_list {
        if number > largest {
            largest = number;
        }
    }

    println!("The largest number is {largest}");

    let number_list = vec![102, 34, 6000, 89, 54, 2, 43, 8];

    let mut largest = &number_list[0];

    for number in &number_list {
        if number > largest {
            largest = number;
        }
    }

    println!("The largest number is {largest}");
}
```

**示例 10-2**：在两个数字列表中找出最大数字的代码

尽管这段代码能工作，但重复代码既繁琐又容易出错。当我们要修改代码时，还必须记得在多个地方更新它。

为了消除这种重复，我们将通过定义一个函数来创建抽象，该函数对作为参数传入的任何整数列表进行操作。这个解决方案让代码更清晰，也让我们能够抽象地表达「在列表中找出最大数字」这一概念。

在示例 10-3 中，我们把找出最大数字的代码提取到名为 `largest` 的函数中。然后，我们调用该函数来找出示例 10-2 中两个列表的最大数字。如果将来我们有其他 `i32` 值的列表，也可以使用这个函数。

**文件名**：`src/main.rs`

```rust
fn largest(list: &[i32]) -> &i32 {
    let mut largest = &list[0];

    for item in list {
        if item > largest {
            largest = item;
        }
    }

    largest
}

fn main() {
    let number_list = vec![34, 50, 25, 100, 65];

    let result = largest(&number_list);
    println!("The largest number is {result}");

    let number_list = vec![102, 34, 6000, 89, 54, 2, 43, 8];

    let result = largest(&number_list);
    println!("The largest number is {result}");
}
```

**示例 10-3**：抽象后的代码，用于找出两个列表中的最大数字

`largest` 函数有一个名为 `list` 的参数，它表示我们可能传入函数的任何具体的 `i32` 值切片。因此，当我们调用该函数时，代码会在我们传入的具体值上运行。

综上，以下是我们将代码从示例 10-2 改为示例 10-3 所采取的步骤：

1. 识别重复代码。
2. 将重复代码提取到函数体中，并在函数签名中指定该代码的输入和返回值。
3. 更新两个出现重复代码的位置，改为调用该函数。

接下来，我们将使用同样的步骤和泛型来减少代码重复。就像函数体可以对抽象的列表而不是具体值操作一样，泛型允许代码对抽象类型进行操作。

例如，假设我们有两个函数：一个找出 `i32` 值切片中的最大项，另一个找出 `char` 值切片中的最大项。我们要如何消除这种重复呢？让我们来找出答案吧！

<a id="sec-10.2"></a>

## 10.2 泛型数据类型

我们用泛型来为函数签名或结构体之类的项创建定义，然后这些定义就可以用于许多不同的具体数据类型。首先让我们看看如何用泛型定义函数、结构体、枚举和方法。然后，我们会讨论泛型如何影响代码性能。

<a id="sec-10.2.1"></a>

### 10.2.1 函数定义中的泛型

在定义使用泛型的函数时，我们把泛型放在函数签名中通常指定参数和返回值数据类型的位置。这样做使代码更灵活，为函数的调用者提供更多功能，同时防止代码重复。

继续以我们的 `largest` 函数为例，示例 10-4 展示了两个都能在切片中找出最大值的函数。然后我们会把它们合并成一个使用泛型的单一函数。

**文件名**：`src/main.rs`

```rust
fn largest_i32(list: &[i32]) -> &i32 {
    let mut largest = &list[0];

    for item in list {
        if item > largest {
            largest = item;
        }
    }

    largest
}

fn largest_char(list: &[char]) -> &char {
    let mut largest = &list[0];

    for item in list {
        if item > largest {
            largest = item;
        }
    }

    largest
}

fn main() {
    let number_list = vec![34, 50, 25, 100, 65];

    let result = largest_i32(&number_list);
    println!("The largest number is {result}");

    let char_list = vec!['y', 'm', 'a', 'q'];

    let result = largest_char(&char_list);
    println!("The largest char is {result}");
}
```

**示例 10-4**：两个仅在名称和签名中的类型上不同的函数

`largest_i32` 函数就是我们在示例 10-3 中提取的那个，它找出切片中最大的 `i32`。`largest_char` 函数找出切片中最大的 `char`。这两个函数体有相同的代码，所以让我们通过在单一函数中引入泛型类型参数来消除重复。

为了在新单一函数中参数化类型，我们需要为类型参数命名，就像我们为函数的值参数命名一样。你可以使用任何标识符作为类型参数名。但我们会用 `T`，因为按照惯例，Rust 中的类型参数名很短，通常只有一个字母，而且 Rust 的类型命名惯例是 UpperCamelCase。`T` 是 type 的缩写，是大多数 Rust 程序员默认的选择。

当我们在函数体中使用参数时，必须在签名中声明参数名，这样编译器才知道该名称的含义。同样，当我们在函数签名中使用类型参数名时，必须在使用它之前声明类型参数名。为了定义泛型的 `largest` 函数，我们把类型名称声明放在尖括号 `<>` 中，处函数名和参数列表之间，像这样：

```rust
fn largest<T>(list: &[T]) -> &T {
```

我们把这段定义读作「`largest` 函数在某个类型 `T` 上是泛型的」。这个函数有一个名为 `list` 的参数，它是类型 `T` 的值的切片。`largest` 函数将返回相同类型 `T` 的值的引用。

示例 10-5 展示了在签名中使用泛型数据类型的合并后的 `largest` 函数定义。这个示例还展示了我们如何用 `i32` 值切片或 `char` 值切片来调用该函数。注意，这段代码还不能编译。

**文件名**：`src/main.rs`

```rust
fn largest<T>(list: &[T]) -> &T {
    let mut largest = &list[0];

    for item in list {
        if item > largest {
            largest = item;
        }
    }

    largest
}

fn main() {
    let number_list = vec![34, 50, 25, 100, 65];

    let result = largest(&number_list);
    println!("The largest number is {result}");

    let char_list = vec!['y', 'm', 'a', 'q'];

    let result = largest(&char_list);
    println!("The largest char is {result}");
}
```

**示例 10-5**：使用泛型类型参数的 `largest` 函数；这还不能编译

如果我们现在编译这段代码，会得到这个错误：

```console
$ cargo run
   Compiling chapter10 v0.1.0 (file:///projects/chapter10)
error[E0369]: binary operation `>` cannot be applied to type `&T`
 --> src/main.rs:5:17
  |
5 |         if item > largest {
  |            ---- ^ ------- &T
  |            |
  |            &T
  |
help: consider restricting type parameter `T` with trait `PartialOrd`
  |
1 | fn largest<T: std::cmp::PartialOrd>(list: &[T]) -> &T {
  |              ++++++++++++++++++++++

For more information about this error, try `rustc --explain E0369`.
error: could not compile `chapter10` (bin "chapter10") due to 1 previous error
```

帮助文本提到了 `std::cmp::PartialOrd`，它是一个 trait，我们将在下一节讨论 trait。目前，只需知道这个错误表示 `largest` 的函数体不适用于 `T` 可能是的所有类型。因为我们要在函数体中比较类型 `T` 的值，所以我们只能使用那些值可以排序的类型。为了启用比较，标准库提供了 `std::cmp::PartialOrd` trait，你可以为类型实现它（关于这个 trait 的更多内容见附录 C）。要修复示例 10-5，我们可以遵循帮助文本的建议，把对 `T` 有效的类型限制为只实现 `PartialOrd` 的类型。这样示例就可以编译，因为标准库为 `i32` 和 `char` 都实现了 `PartialOrd`。

<a id="sec-10.2.2"></a>

### 10.2.2 结构体定义中的泛型

我们也可以定义在字段中使用泛型类型参数的结构体，使用 `<>` 语法。示例 10-6 定义了一个 `Point<T>` 结构体，用来保存任意类型的 `x` 和 `y` 坐标值。

**文件名**：`src/main.rs`

```rust
struct Point<T> {
    x: T,
    y: T,
}

fn main() {
    let integer = Point { x: 5, y: 10 };
    let float = Point { x: 1.0, y: 4.0 };
}
```

**示例 10-6**：保存类型为 `T` 的 `x` 和 `y` 值的 `Point<T>` 结构体

在结构体定义中使用泛型的语法与在函数定义中使用的语法相似。首先，在结构体名称后面的尖括号中声明类型参数名。然后，在结构体定义中通常指定具体数据类型的位置使用泛型类型。

注意，因为我们只用一个泛型类型定义了 `Point<T>`，这个定义表示 `Point<T>` 结构体在某个类型 `T` 上是泛型的，字段 `x` 和 `y` 都是相同的类型，无论该类型是什么。如果我们创建一个 `Point<T>` 实例，让它的值具有不同的类型，如示例 10-7 所示，我们的代码就不能编译。

**文件名**：`src/main.rs`

```rust
struct Point<T> {
    x: T,
    y: T,
}

fn main() {
    let wont_work = Point { x: 5, y: 4.0 };
}
```

**示例 10-7**：字段 `x` 和 `y` 必须是相同的类型，因为两者具有相同的泛型数据类型 `T`

在这个示例中，当我们把整数值 `5` 赋给 `x` 时，我们让编译器知道对于这个 `Point<T>` 实例，泛型类型 `T` 将是一个整数。然后，当我们为 `y` 指定 `4.0` 时——我们已定义 `y` 与 `x` 具有相同的类型——就会得到像这样的类型不匹配错误：

```console
$ cargo run
   Compiling chapter10 v0.1.0 (file:///projects/chapter10)
error[E0308]: mismatched types
 --> src/main.rs:7:38
  |
7 |     let wont_work = Point { x: 5, y: 4.0 };
  |                                      ^^^ expected integer, found floating-point number

For more information about this error, try `rustc --explain E0308`.
error: could not compile `chapter10` (bin "chapter10") due to 1 previous error
```

要定义一个 `x` 和 `y` 都是泛型但可以是不同类型的 `Point` 结构体，我们可以使用多个泛型类型参数。例如，在示例 10-8 中，我们把 `Point` 的定义改为在类型 `T` 和 `U` 上是泛型的，其中 `x` 是类型 `T`，`y` 是类型 `U`。

**文件名**：`src/main.rs`

```rust
struct Point<T, U> {
    x: T,
    y: U,
}

fn main() {
    let both_integer = Point { x: 5, y: 10 };
    let both_float = Point { x: 1.0, y: 4.0 };
    let integer_and_float = Point { x: 5, y: 4.0 };
}
```

**示例 10-8**：在两个类型上泛型的 `Point<T, U>`，使得 `x` 和 `y` 可以是不同类型的值

现在展示的所有 `Point` 实例都是允许的！你可以在定义中使用任意多的泛型类型参数，但使用超过几个会让代码难以阅读。如果你发现代码中需要很多泛型类型，这可能表明你的代码需要重构为更小的片段。

<a id="sec-10.2.3"></a>

### 10.2.3 枚举定义中的泛型

正如我们处理结构体那样，我们可以定义在变体中保存泛型数据类型的枚举。让我们再看一次标准库提供的 `Option<T>` 枚举，我们在[第 6 章](#sec-ch6)中用过它：

```rust
enum Option<T> {
    Some(T),
    None,
}
```

这个定义现在对你来说应该更有意义了。如你所见，`Option<T>` 枚举在类型 `T` 上是泛型的，有两个变体：`Some`，它保存一个类型 `T` 的值；以及 `None`，它不保存任何值。通过使用 `Option<T>` 枚举，我们可以表达可选值这一抽象概念，并且因为 `Option<T>` 是泛型的，无论可选值的类型是什么，我们都可以使用这个抽象。

枚举也可以使用多个泛型类型。我们在[第 9 章](#sec-ch9)中使用的 `Result` 枚举的定义就是一个例子：

```rust
enum Result<T, E> {
    Ok(T),
    Err(E),
}
```

`Result` 枚举在类型 `T` 和 `E` 上是泛型的，有两个变体：`Ok`，它保存类型 `T` 的值；以及 `Err`，它保存类型 `E` 的值。这个定义让我们在任何操作可能成功（返回某个类型 `T` 的值）或失败（返回某个类型 `E` 的错误）的地方都能方便地使用 `Result` 枚举。事实上，这就是我们在示例 9-3 中用来打开文件的方式：当文件打开成功时，`T` 被填入类型 `std::fs::File`；当打开文件出问题时，`E` 被填入类型 `std::io::Error`。

当你认识到代码中有多个仅保存的值类型不同的结构体或枚举定义时，就可以用泛型类型来避免重复。

<a id="sec-10.2.4"></a>

### 10.2.4 方法定义中的泛型

我们可以在结构体和枚举上实现方法（如我们在[第 5 章](#sec-ch5)中所做的那样），并在它们的定义中使用泛型类型。示例 10-9 展示了我们在示例 10-6 中定义的 `Point<T>` 结构体，并在其上实现了一个名为 `x` 的方法。

**文件名**：`src/main.rs`

```rust
struct Point<T> {
    x: T,
    y: T,
}

impl<T> Point<T> {
    fn x(&self) -> &T {
        &self.x
    }
}

fn main() {
    let p = Point { x: 5, y: 10 };

    println!("p.x = {}", p.x());
}
```

**示例 10-9**：在 `Point<T>` 结构体上实现名为 `x` 的方法，它将返回类型为 `T` 的 `x` 字段的引用

在这里，我们在 `Point<T>` 上定义了一个名为 `x` 的方法，它返回 `x` 字段中数据的引用。

注意，我们必须在 `impl` 后立即声明 `T`，这样我们才能用 `T` 指定我们是在 `Point<T>` 类型上实现方法。通过在 `impl` 后把 `T` 声明为泛型类型，Rust 可以识别出 `Point` 尖括号中的类型是泛型类型，而不是具体类型。这个泛型参数可以取与结构体定义中声明的泛型参数不同的名字，但使用相同的名字符合惯例。如果你在声明了泛型类型的 `impl` 中编写方法，该方法将定义在该类型的任何实例上，无论最终用什么具体类型来替换泛型类型。

在定义类型上的方法时，我们也可以指定泛型类型的约束。例如，我们可以只在 `Point<f32>` 实例上实现方法，而不是在任意泛型类型的 `Point<T>` 实例上实现。在示例 10-10 中，我们使用具体类型 `f32`，意味着我们不在 `impl` 后声明任何类型。

**文件名**：`src/main.rs`

```rust
impl Point<f32> {
    fn distance_from_origin(&self) -> f32 {
        (self.x.powi(2) + self.y.powi(2)).sqrt()
    }
}
```

**示例 10-10**：一个只适用于泛型类型参数 `T` 为特定具体类型的结构体的 `impl` 块

这段代码意味着 `Point<f32>` 类型将有一个 `distance_from_origin` 方法；`Point<T>` 中 `T` 不是 `f32` 类型的其他实例则不会有该方法定义。该方法计算我们的点与坐标为 (0.0, 0.0) 的点之间的距离，使用只对浮点类型可用的数学运算。

结构体定义中的泛型类型参数并不总是与同一结构体方法签名中使用的泛型类型相同。示例 10-11 为 `Point` 结构体使用泛型类型 `X1` 和 `Y1`，为 `mixup` 方法签名使用 `X2` 和 `Y2`，使示例更清晰。该方法使用 `self`（`Point` 类型，`x` 类型为 `X1`）中的 `x` 值和传入的 `Point`（`y` 类型为 `Y2`）中的 `y` 值创建一个新的 `Point` 实例。

**文件名**：`src/main.rs`

```rust
struct Point<X1, Y1> {
    x: X1,
    y: Y1,
}

impl<X1, Y1> Point<X1, Y1> {
    fn mixup<X2, Y2>(self, other: Point<X2, Y2>) -> Point<X1, Y2> {
        Point {
            x: self.x,
            y: other.y,
        }
    }
}

fn main() {
    let p1 = Point { x: 5, y: 10.4 };
    let p2 = Point { x: "Hello", y: 'c' };

    let p3 = p1.mixup(p2);

    println!("p3.x = {}, p3.y = {}", p3.x, p3.y);
}
```

**示例 10-11**：一个使用与所在结构体定义不同的泛型类型的方法

在 `main` 中，我们定义了一个 `Point`，它的 `x` 是 `i32`（值为 `5`），`y` 是 `f64`（值为 `10.4`）。变量 `p2` 是一个 `Point` 结构体，它的 `x` 是字符串切片（值为 `"Hello"`），`y` 是 `char`（值为 `c`）。用参数 `p2` 在 `p1` 上调用 `mixup` 会得到 `p3`，它的 `x` 将是 `i32`，因为 `x` 来自 `p1`；`p3` 变量的 `y` 将是 `char`，因为 `y` 来自 `p2`。`println!` 宏调用将打印 `p3.x = 5, p3.y = c`。

这个示例的目的是演示这样一种情况：一些泛型参数用 `impl` 声明，另一些用方法定义声明。在这里，泛型参数 `X1` 和 `Y1` 在 `impl` 后声明，因为它们与结构体定义相配。泛型参数 `X2` 和 `Y2` 在 `fn mixup` 后声明，因为它们只与方法相关。

<a id="sec-10.2.5"></a>

### 10.2.5 使用泛型的代码的性能

你可能想知道使用泛型类型参数是否有运行期成本。好消息是，使用泛型类型不会让你的程序比使用具体类型运行得更慢。

Rust 通过在编译期对使用泛型的代码执行单态化（monomorphization）来实现这一点。单态化是通过填入编译时使用的具体类型，把泛型代码转换为特定代码的过程。在这个过程中，编译器所做的是我们在示例 10-5 中创建泛型函数时所采取步骤的逆过程：编译器查看调用泛型代码的所有位置，并针对调用泛型代码时使用的具体类型生成代码。

让我们通过使用标准库的泛型 `Option<T>` 枚举来看看这是如何工作的：

```rust
let integer = Some(5);
let float = Some(5.0);
```

当 Rust 编译这段代码时，它会执行单态化。在这个过程中，编译器读取在 `Option<T>` 实例中使用的值，并识别出两种 `Option<T>`：一种是 `i32`，另一种是 `f64`。因此，它把泛型定义 `Option<T>` 展开成两个专门针对 `i32` 和 `f64` 的定义，从而用具体定义替换泛型定义。

单态化后的代码版本类似于以下内容（编译器使用的名称与我们这里用于说明的名称不同）：

**文件名**：`src/main.rs`

```rust
enum Option_i32 {
    Some(i32),
    None,
}

enum Option_f64 {
    Some(f64),
    None,
}

fn main() {
    let integer = Option_i32::Some(5);
    let float = Option_f64::Some(5.0);
}
```

泛型 `Option<T>` 被替换为编译器创建的特定定义。因为 Rust 把泛型代码编译为在每个实例中指定类型的代码，所以我们使用泛型不会付出任何运行期成本。当代码运行时，它的行为与手动复制每个定义时完全一样。单态化过程使 Rust 的泛型在运行期非常高效。

<a id="sec-10.3"></a>

## 10.3 用 trait 定义共享行为

trait 定义了某个特定类型拥有且可以与其他类型共享的功能。我们可以用 trait 以抽象的方式定义共享行为。我们可以用 trait 约束（trait bound）来指定一个泛型类型可以是任何具有特定行为的类型。

> **注意**
>
> trait 与其他语言中通常称为接口（interface）的功能类似，尽管存在一些差异。

<a id="sec-10.3.1"></a>

### 10.3.1 定义 trait

一个类型的行为由我们可以在该类型上调用的方法组成。不同共享相同行为，如果我们可以在所有这些类型上调用相同的方法。trait 定义是一种将方法签名组合在一起的方式，用于定义实现某种目的所必需的一组行为。

例如，假设我们有多个结构体，它们保存着各种数量和种类的文本：一个 `NewsArticle` 结构体保存着在特定地方提交的新闻报道；一个 `SocialPost` 最多可以有 280 个字符，并带有元数据，表明它是一条新帖子、一条转发，还是对另一条帖子的回复。

我们想要创建一个名为 `aggregator` 的媒体聚合库 crate，它可以显示可能存储在 `NewsArticle` 或 `SocialPost` 实例中的数据的摘要。为此，我们需要从每个类型获得摘要，通过在实例上调用 `summarize` 方法来请求摘要。示例 10-12 展示了一个公开的 `Summary` trait 的定义，它表达了这种行为。

**文件名**：`src/lib.rs`

```rust
pub trait Summary {
    fn summarize(&self) -> String;
}
```

**示例 10-12**：由 `summarize` 方法提供行为的 `Summary` trait

在这里，我们使用 `trait` 关键字声明一个 trait，然后给出 trait 的名称，在这个例子中是 `Summary`。我们还将该 trait 声明为 `pub`，这样依赖这个 crate 的其他 crate 也可以使用这个 trait，我们将在几个示例中看到。在花括号内，我们声明描述实现该 trait 的类型行为的方法签名，在这个例子中是 `fn summarize(&self) -> String`。

在方法签名之后，我们没有在花括号中提供实现，而是使用分号。每个实现该 trait 的类型都必须为方法体提供自己的自定义行为。编译器将强制要求任何拥有 `Summary` trait 的类型都定义具有完全相同签名的 `summarize` 方法。

一个 trait 在其主体中可以有多个方法：方法签名每行列出一个，每行以分号结尾。

<a id="sec-10.3.2"></a>

### 10.3.2 为类型实现 trait

既然我们已经定义了 `Summary` trait 方法所需的签名，就可以在我们的媒体聚合器中为这些类型实现它。示例 10-13 展示了在 `NewsArticle` 结构体上实现 `Summary` trait，它使用 `headline`、`author` 和 `location` 来创建 `summarize` 的返回值。对于 `SocialPost` 结构体，我们把 `summarize` 定义为用户名后跟帖子的全文，假设帖子内容已经被限制在 280 个字符以内。

**文件名**：`src/lib.rs`

```rust
pub struct NewsArticle {
    pub headline: String,
    pub location: String,
    pub author: String,
    pub content: String,
}

impl Summary for NewsArticle {
    fn summarize(&self) -> String {
        format!("{}, by {} ({})", self.headline, self.author, self.location)
    }
}

pub struct SocialPost {
    pub username: String,
    pub content: String,
    pub reply: bool,
    pub repost: bool,
}

impl Summary for SocialPost {
    fn summarize(&self) -> String {
        format!("{}: {}", self.username, self.content)
    }
}
```

**示例 10-13**：在 `NewsArticle` 和 `SocialPost` 类型上实现 `Summary` trait

在类型上实现 trait 与实现常规方法类似。区别在于，在 `impl` 之后，我们放上想要实现的 trait 名称，然后使用 `for` 关键字，再指定我们想要为其实现该 trait 的类型名称。在 `impl` 块内，我们放入 trait 定义中定义的方法签名。与其在每个签名后添加分号，我们使用花括号并在方法体中填入我们希望该 trait 的方法对特定类型所具有的具体行为。

既然库已经在 `NewsArticle` 和 `SocialPost` 上实现了 `Summary` trait，crate 的用户就可以像调用常规方法一样在 `NewsArticle` 和 `SocialPost` 实例上调用 trait 方法。唯一的区别是，用户必须把 trait 以及这些类型一起引入作用域。下面是一个二进制 crate 如何使用我们的 `aggregator` 库 crate 的示例：

```rust
use aggregator::{SocialPost, Summary};

fn main() {
    let post = SocialPost {
        username: String::from("horse_ebooks"),
        content: String::from(
            "of course, as you probably already know, people",
        ),
        reply: false,
        repost: false,
    };

    println!("1 new post: {}", post.summarize());
}
```

这段代码会打印 `1 new post: horse_ebooks: of course, as you probably already know, people`。

其他依赖 `aggregator` crate 的 crate 也可以把 `Summary` trait 引入作用域，以便在自己的类型上实现 `Summary`。需要注意的一个限制是，我们只能在 trait 或类型至少有一个属于本地 crate 时，才能在该类型上实现该 trait。例如，我们可以把标准库中的 trait（如 `Display`）实现在自定义类型（如 `SocialPost`）上，作为 `aggregator` crate 功能的一部分，因为类型 `SocialPost` 是本地于我们的 `aggregator` crate 的。我们还可以在 `aggregator` crate 中为 `Vec<T>` 实现 `Summary`，因为 trait `Summary` 是本地于我们的 `aggregator` crate 的。

但我们不能对外部类型实现外部 trait。例如，我们无法在 `aggregator` crate 中为 `Vec<T>` 实现 `Display` trait，因为 `Display` 和 `Vec<T>` 都定义在标准库中，不本地于我们的 `aggregator` crate。这个限制是称为一致性（coherence）的属性的一部分，更具体地说是孤儿规则（orphan rule），之所以这样命名，是因为父类型不存在。该规则确保其他人的代码不会破坏你的代码，反之亦然。如果没有这条规则，两个 crate 可能为同一个类型实现同一个 trait，而 Rust 将不知道该使用哪个实现。

<a id="sec-10.3.3"></a>

### 10.3.3 使用默认实现

有时，为 trait 中的某些或全部方法提供默认行为是有用的，而不是要求每个类型都为所有方法提供实现。然后，当我们在特定类型上实现该 trait 时，可以保留或覆盖每个方法的默认行为。

在示例 10-14 中，我们为 `Summary` trait 的 `summarize` 方法指定了默认字符串，而不是像示例 10-12 中那样只定义方法签名。

**文件名**：`src/lib.rs`

```rust
pub trait Summary {
    fn summarize(&self) -> String {
        String::from("(Read more...)")
    }
}
```

**示例 10-14**：定义一个带有 `summarize` 方法默认实现的 `Summary` trait

要使用默认实现来汇总 `NewsArticle` 实例，我们指定一个空的 impl 块：`impl Summary for NewsArticle {}`。

尽管我们不再直接在 `NewsArticle` 上定义 `summarize` 方法，我们已经提供了默认实现，并指定 `NewsArticle` 实现 `Summary` trait。因此，我们仍然可以在 `NewsArticle` 实例上调用 `summarize` 方法，像这样：

```rust
let article = NewsArticle {
    headline: String::from("Penguins win the Stanley Cup Championship!"),
    location: String::from("Pittsburgh, PA, USA"),
    author: String::from("Iceburgh"),
    content: String::from(
        "The Pittsburgh Penguins once again are the best \
         hockey team in the NHL.",
    ),
};

println!("New article available! {}", article.summarize());
```

这段代码会打印 `New article available! (Read more...)`。

创建默认实现并不需要我们修改示例 10-13 中 `SocialPost` 上的 `Summary` 实现。原因是覆盖默认实现的语法与实现没有默认实现的 trait 方法的语法相同。

默认实现可以调用同一个 trait 中的其他方法，即使那些其他方法没有默认实现。通过这种方式，trait 可以提供大量有用的功能，而只要求实现者指定其中一小部分。例如，我们可以定义 `Summary` trait 拥有一个必须实现的 `summarize_author` 方法，然后定义一个带有默认实现的 `summarize` 方法，该默认实现调用 `summarize_author` 方法：

```rust
pub trait Summary {
    fn summarize_author(&self) -> String;

    fn summarize(&self) -> String {
        format!("(Read more from {}...)", self.summarize_author())
    }
}
```

要使用这个版本的 `Summary`，我们在类型上实现该 trait 时只需要定义 `summarize_author`：

```rust
impl Summary for SocialPost {
    fn summarize_author(&self) -> String {
        format!("@{}", self.username)
    }
}
```

在我们定义 `summarize_author` 之后，我们可以在 `SocialPost` 结构体的实例上调用 `summarize`，`summarize` 的默认实现将调用我们提供的 `summarize_author` 定义。因为我们已经实现了 `summarize_author`，`Summary` trait 就赋予了我们 `summarize` 方法的行为，而无需我们编写更多代码。下面是它的样子：

```rust
let post = SocialPost {
    username: String::from("horse_ebooks"),
    content: String::from(
        "of course, as you probably already know, people",
    ),
    reply: false,
    repost: false,
};

println!("1 new post: {}", post.summarize());
```

这段代码会打印 `1 new post: (Read more from @horse_ebooks...)`。

注意，无法从同一方法的覆盖实现中调用默认实现。

<a id="sec-10.3.4"></a>

### 10.3.4 将 trait 用作参数

现在你知道如何定义和实现 trait 了，我们可以探索如何使用 trait 来定义接受许多不同类型的函数。我们将使用在示例 10-13 中为 `NewsArticle` 和 `SocialPost` 类型实现的 `Summary` trait，定义一个 `notify` 函数，它在其 `item` 参数上调用 `summarize` 方法，`item` 参数是某个实现了 `Summary` trait 的类型。为此，我们使用 `impl Trait` 语法，像这样：

```rust
pub fn notify(item: &impl Summary) {
    println!("Breaking news! {}", item.summarize());
}
```

对于 `item` 参数，我们没有使用具体类型，而是指定 `impl` 关键字和 trait 名称。这个参数接受任何实现了指定 trait 的类型。在 `notify` 的函数体中，我们可以调用 `item` 上来自 `Summary` trait 的任何方法，例如 `summarize`。我们可以调用 `notify` 并传入 `NewsArticle` 或 `SocialPost` 的任何实例。用其他任何类型（例如 `String` 或 `i32`）调用该函数的代码将无法编译，因为这些类型没有实现 `Summary`。

<a id="sec-10.3.5"></a>

### 10.3.5 trait 约束语法

`impl Trait` 语法适用于简单的情况，但它实际上是一种称为 trait 约束（trait bound）的较长形式的语法糖；它看起来像这样：

```rust
pub fn notify<T: Summary>(item: &T) {
    println!("Breaking news! {}", item.summarize());
}
```

这种较长的形式与上一节中的示例等价，但更加冗长。我们把 trait 约束与泛型类型参数的声明放在一起，在冒号之后、尖括号之内。

`impl Trait` 语法很方便，在简单情况下使代码更简洁，而更完整的 trait 约束语法在其他情况下可以表达更多的复杂性。例如，我们可以有两个都实现 `Summary` 的参数。使用 `impl Trait` 语法看起来像这样：

```rust
pub fn notify(item1: &impl Summary, item2: &impl Summary) {
```

如果我们希望这个函数允许 `item1` 和 `item2` 拥有不同的类型（只要两个类型都实现 `Summary`），使用 `impl Trait` 是合适的。然而，如果我们想要强制两个参数拥有相同的类型，就必须使用 trait 约束，像这样：

```rust
pub fn notify<T: Summary>(item1: &T, item2: &T) {
```

指定为 `item1` 和 `item2` 参数类型的泛型类型 `T` 约束了该函数，使得作为 `item1` 和 `item2` 参数传入的值的具体类型必须相同。

<a id="sec-10.3.6"></a>

### 10.3.6 使用 `+` 语法指定多个 trait 约束

我们还可以指定多个 trait 约束。假设我们希望 `notify` 对 `item` 既使用显示格式化，也使用 `summarize`：我们在 `notify` 定义中指定 `item` 必须同时实现 `Display` 和 `Summary`。我们可以使用 `+` 语法做到：

```rust
pub fn notify(item: &(impl Summary + Display)) {
```

`+` 语法对泛型类型上的 trait 约束同样有效：

```rust
pub fn notify<T: Summary + Display>(item: &T) {
```

指定这两个 trait 约束后，`notify` 的函数体可以调用 `summarize` 并使用 `{}` 来格式化 `item`。

<a id="sec-10.3.7"></a>

### 10.3.7 使用 `where` 子句让 trait 约束更清晰

使用过多的 trait 约束有其缺点。每个泛型都有自己的 trait 约束，因此带有多个泛型类型参数的函数可能在函数名称和参数列表之间包含大量 trait 约束信息，使函数签名难以阅读。为此，Rust 提供了另一种语法，在函数签名之后的 `where` 子句中指定 trait 约束。因此，与其这样写：

```rust
fn some_function<T: Display + Clone, U: Clone + Debug>(t: &T, u: &U) -> i32 {
```

我们可以使用 `where` 子句，像这样：

```rust
fn some_function<T, U>(t: &T, u: &U) -> i32
where
    T: Display + Clone,
    U: Clone + Debug,
{
```

这个函数的签名不那么杂乱：函数名称、参数列表和返回类型靠得很近，就像没有大量 trait 约束的函数一样。

<a id="sec-10.3.8"></a>

### 10.3.8 返回实现 trait 的类型

我们还可以在返回位置使用 `impl Trait` 语法，返回某个实现了 trait 的类型的值，如下所示：

```rust
fn returns_summarizable() -> impl Summary {
    SocialPost {
        username: String::from("horse_ebooks"),
        content: String::from(
            "of course, as you probably already know, people",
        ),
        reply: false,
        repost: false,
    }
}
```

通过为返回类型使用 `impl Summary`，我们指定 `returns_summarizable` 函数返回某个实现了 `Summary` trait 的类型，而不命名具体类型。在这个例子中，`returns_summarizable` 返回一个 `SocialPost`，但调用这个函数的代码不需要知道这一点。

仅通过返回类型所实现的 trait 来指定返回类型的能力，在闭包和迭代器的上下文中特别有用，我们将在[第 13 章](#sec-ch13)中介绍它们。闭包和迭代器创建的类型的名称只有编译器知道，或者类型的名称很长。`impl Trait` 语法让你可以简洁地指定函数返回某个实现了 `Iterator` trait 的类型，而无需写出非常长的类型。

然而，只有当返回单一类型时，你才能使用 `impl Trait`。例如，下面这段代码返回 `NewsArticle` 或 `SocialPost`，并将返回类型指定为 `impl Summary`，它将无法工作：

```rust
fn returns_summarizable(switch: bool) -> impl Summary {
    if switch {
        NewsArticle {
            headline: String::from(
                "Penguins win the Stanley Cup Championship!",
            ),
            location: String::from("Pittsburgh, PA, USA"),
            author: String::from("Iceburgh"),
            content: String::from(
                "The Pittsburgh Penguins once again are the best \
                 hockey team in the NHL.",
            ),
        }
    } else {
        SocialPost {
            username: String::from("horse_ebooks"),
            content: String::from(
                "of course, as you probably already know, people",
            ),
            reply: false,
            repost: false,
        }
    }
}
```

返回 `NewsArticle` 或 `SocialPost` 是不允许的，这是由于编译器中对 `impl Trait` 语法实现方式的限制。我们将在[第 18 章](#sec-ch18)的“使用 trait 对象抽象共享行为”一节中介绍如何编写具有这种行为的功能。

<a id="sec-10.3.9"></a>

### 10.3.9 使用 trait 约束有条件地实现方法

通过在使用泛型类型参数的 `impl` 块上使用 trait 约束，我们可以为实现了指定 trait 的类型有条件地实现方法。例如，示例 10-15 中的类型 `Pair<T>` 始终实现 `new` 函数以返回 `Pair<T>` 的新实例（回忆[第 5 章](#sec-ch5)的“方法语法”一节中的内容，`Self` 是 `impl` 块类型的类型别名，在这个例子中是 `Pair<T>`）。但在下一个 `impl` 块中，只有当 `Pair<T>` 的内部类型 `T` 实现了支持比较的 `PartialOrd` trait 和支持打印的 `Display` trait 时，`Pair<T>` 才实现 `cmp_display` 方法。

**文件名**：`src/lib.rs`

```rust
use std::fmt::Display;

struct Pair<T> {
    x: T,
    y: T,
}

impl<T> Pair<T> {
    fn new(x: T, y: T) -> Self {
        Self { x, y }
    }
}

impl<T: Display + PartialOrd> Pair<T> {
    fn cmp_display(&self) {
        if self.x >= self.y {
            println!("The largest member is x = {}", self.x);
        } else {
            println!("The largest member is y = {}", self.y);
        }
    }
}
```

**示例 10-15**：根据 trait 约束有条件地在泛型类型上实现方法

我们还可以为任何实现了另一个 trait 的类型有条件地实现某个 trait。为满足 trait 约束的任何类型实现某个 trait 称为 blanket 实现（blanket implementation），它在 Rust 标准库中被广泛使用。例如，标准库为任何实现了 `Display` trait 的类型实现 `ToString` trait。标准库中的 `impl` 块看起来类似于这段代码：

```rust
impl<T: Display> ToString for T {
    // --snip--
}
```

因为标准库有这个 blanket 实现，我们可以在任何实现了 `Display` trait 的类型上调用由 `ToString` trait 定义的 `to_string` 方法。例如，我们可以像这样把整数转换成对应的 `String` 值，因为整数实现了 `Display`：

```rust
let s = 3.to_string();
```

blanket 实现会出现在 trait 的文档中的“Implementors”部分。

trait 和 trait 约束让我们能够编写使用泛型类型参数来减少重复、同时向编译器指定我们希望泛型类型具有特定行为的代码。编译器随后可以利用 trait 约束信息检查我们传入的具体类型是否符合我们程序所需的行为。

<a id="sec-10.4"></a>

## 10.4 用生命周期验证引用

生命周期是另一种我们已经在使用着的泛型。它不保证类型具有我们想要的行为，而是保证引用在我们需要它们有效的时间内始终有效。

第 4 章「引用与借用」一节中有一个我们没有讨论的细节：Rust 中的每个引用都有一个生命周期，即该引用保持有效的那个作用域。大多数情况下，生命周期是隐式的并被推断出来，就像大多数情况下类型也是被推断出来的一样。我们只在可能有多种类型时才需要标注类型。类似地，当引用的生命周期可能以多种方式相互关联时，我们必须标注生命周期。Rust 要求我们用泛型生命周期参数来标注这些关系，以确保运行时实际使用的引用一定是有效的。

标注生命周期甚至不是大多数其他编程语言中存在的概念，所以这会让人感到陌生。虽然本章不会完整覆盖生命周期的全部内容，但我们会讨论你可能遇到生命周期语法的常见方式，以便你逐步熟悉这一概念。

<a id="sec-10.4.1"></a>

### 10.4.1 悬垂引用

生命周期的主要目的是防止悬垂引用：如果悬垂引用被允许存在，程序就会引用并非它想引用的数据。考虑示例 10-16 中的程序，它有一个外层作用域和一个内层作用域。

```rust
fn main() {
    let r;

    {
        let x = 5;
        r = &x;
    }

    println!("r: {r}");
}
```

**示例 10-16**：尝试使用一个值已经离开作用域的引用

> **注意**：示例 10-16、10-17 和 10-23 中的例子声明变量时没有给出初值，因此变量名存在于外层作用域中。乍看之下，这似乎与 Rust 没有空值这一点冲突。不过，如果我们试图在给变量赋值之前使用它，就会得到编译期错误，这说明 Rust 确实不允许空值。

外层作用域声明了一个名为 `r` 的变量且没有初值，内层作用域声明了一个名为 `x` 的变量，初值为 `5`。在内层作用域中，我们试图把 `r` 的值设置为对 `x` 的引用。接着内层作用域结束，我们试图打印 `r` 中的值。这段代码无法编译，因为 `r` 所引用的值在我们试图使用它之前就已经离开了作用域。下面是错误信息：

```console
$ cargo run
   Compiling chapter10 v0.1.0 (file:///projects/chapter10)
error[E0597]: `x` does not live long enough
 --> src/main.rs:6:13
  |
5 |         let x = 5;
  |             - binding `x` declared here
6 |         r = &x;
  |             ^^ borrowed value does not live long enough
7 |     }
  |     - `x` dropped here while still borrowed
8 |
9 |     println!("r: {r}");
  |                      - borrow later used here

For more information about this error, try `rustc --explain E0597`.
error: could not compile `chapter10` (bin "chapter10") due to 1 previous error
```

错误信息说变量 `x`「存活得不够长」。原因是当内层作用域在第 7 行结束时 `x` 就离开了作用域。但 `r` 在外层作用域中仍然有效；因为它的作用域更大，我们说它「活得更久」。如果 Rust 允许这段代码工作，`r` 就会引用在 `x` 离开作用域时已经被释放的内存，而我们用 `r` 尝试做的任何事情都不会正常工作。那么，Rust 是如何判断这段代码无效的呢？它使用借用检查器。

<a id="sec-10.4.2"></a>

### 10.4.2 借用检查器

Rust 编译器有一个借用检查器（borrow checker），它通过比较作用域来判断所有借用是否有效。示例 10-17 展示了与示例 10-16 相同的代码，但标注了变量的生命周期。

```rust
fn main() {
    let r;                // ---------+-- 'a
                          //          |
    {                     //          |
        let x = 5;        // -+-- 'b |
        r = &x;           //  |       |
    }                     // -+       |
                          //          |
    println!("r: {r}");   //          |
}                         // ---------+
```

**示例 10-17**：分别用 `'a` 和 `'b` 标注 `r` 与 `x` 的生命周期

这里，我们用 `'a` 标注了 `r` 的生命周期，用 `'b` 标注了 `x` 的生命周期。如你所见，内层的 `'b` 块比外层的 `'a` 生命周期块小得多。在编译期，Rust 比较两个生命周期的大小，发现 `r` 的生命周期是 `'a`，但它所引用的内存的生命周期是 `'b`。程序被拒绝，因为 `'b` 比 `'a` 短：被引用对象的存活时间不如引用长。

示例 10-18 修复了这段代码，使其没有悬垂引用，并能无错误地编译。

```rust
fn main() {
    let x = 5;            // ----------+-- 'b
                          //           |
    let r = &x;           // --+-- 'a  |
                          //   |       |
    println!("r: {r}");   //   |       |
                          // --+       |
}                         // ----------+
```

**示例 10-18**：一个有效的引用，因为数据的生命周期比引用更长

这里，`x` 的生命周期是 `'b`，在本例中大于 `'a`。这意味着 `r` 可以引用 `x`，因为 Rust 知道只要 `x` 有效，`r` 中的引用就始终有效。

现在你已经知道了引用的生命周期在哪里，以及 Rust 如何分析生命周期来保证引用始终有效。接下来我们讨论函数参数和返回值中的泛型生命周期。

<a id="sec-10.4.3"></a>

### 10.4.3 函数中的泛型生命周期

我们会写一个返回两个字符串切片中较长者的函数。这个函数接收两个字符串切片并返回一个字符串切片。实现 `longest` 函数之后，示例 10-19 中的代码应当打印 `The longest string is abcd`。

**文件名**：`src/main.rs`

```rust
fn main() {
    let string1 = String::from("abcd");
    let string2 = "xyz";

    let result = longest(string1.as_str(), string2);
    println!("The longest string is {result}");
}
```

**示例 10-19**：一个调用 `longest` 函数来找出两个字符串切片中较长者的 `main` 函数

注意我们希望函数接收字符串切片（它们是引用）而不是字符串，因为我们不希望 `longest` 函数取得其参数的所有权。关于示例 10-19 中所用参数为何是我们想要的参数，请参见第 4 章「字符串切片作为参数」。

如果我们按示例 10-20 那样尝试实现 `longest` 函数，它将无法编译。

**文件名**：`src/main.rs`

```rust
fn longest(x: &str, y: &str) -> &str {
    if x.len() > y.len() { x } else { y }
}
```

**示例 10-20**：一个返回两个字符串切片中较长者的 `longest` 函数实现，但尚无法编译

相反，我们会得到关于生命周期的如下错误：

```console
$ cargo run
   Compiling chapter10 v0.1.0 (file:///projects/chapter10)
error[E0106]: missing lifetime specifier
 --> src/main.rs:9:33
  |
9 | fn longest(x: &str, y: &str) -> &str {
  |               ----     ----     ^ expected named lifetime parameter
  |
  = help: this function's return type contains a borrowed value, but the
signature does not say whether it is borrowed from `x` or `y`
help: consider introducing a named lifetime parameter
  |
9 | fn longest<'a>(x: &'a str, y: &'a str) -> &'a str {
  |           ++++     ++          ++          ++

For more information about this error, try `rustc --explain E0106`.
error: could not compile `chapter10` (bin "chapter10") due to 1 previous error
```

帮助信息表明返回类型需要一个泛型生命周期参数，因为 Rust 无法判断被返回的引用是指向 `x` 还是 `y`。其实我们也不知道，因为这个函数体中的 `if` 块返回对 `x` 的引用，而 `else` 块返回对 `y` 的引用！

定义这个函数时，我们不知道会传入哪些具体值，因此不知道 `if` 分支还是 `else` 分支会被执行。我们也不知道传入引用的具体生命周期，所以无法像示例 10-17 和 10-18 那样查看作用域来判断返回的引用是否始终有效。借用检查器同样无法判断，因为它不知道 `x` 和 `y` 的生命周期与返回值的生命周期有怎样的关系。为了修复这个错误，我们会添加泛型生命周期参数来定义引用之间的关系，使借用检查器能够进行分析。

<a id="sec-10.4.4"></a>

### 10.4.4 生命周期标注语法

生命周期标注不会改变任何引用的存活时间。它只是在不影响生命周期的前提下描述多个引用生命周期之间的关系。正如函数在签名中指定泛型类型参数后就可以接受任意类型，函数在指定泛型生命周期参数后就可以接受任意生命周期的引用。

生命周期标注的语法略微有些特别：生命周期参数的名称必须以撇号（`'`）开头，通常全部小写且非常短，就像泛型类型一样。大多数人用 `'a` 作为第一个生命周期标注的名称。我们把生命周期参数标注放在引用的 `&` 之后，并用空格把标注与该引用的类型分隔开。

下面是一些例子：一个不带生命周期参数的 `i32` 引用、一个带名为 `'a` 的生命周期参数的 `i32` 引用，以及一个同样带有生命周期 `'a` 的 `i32` 可变引用：

```rust
&i32        // 一个引用
&'a i32     // 一个带显式生命周期的引用
&'a mut i32 // 一个带显式生命周期的可变引用
```

单个生命周期标注本身没有太多含义，因为标注的用意是告诉 Rust 多个引用的泛型生命周期参数彼此之间如何关联。下面我们在 `longest` 函数的语境中考察生命周期标注之间如何相互关联。

<a id="sec-10.4.5"></a>

### 10.4.5 函数签名中的生命周期标注

要在函数签名中使用生命周期标注，我们需要在函数名与参数列表之间的尖括号内声明泛型生命周期参数，就像我们声明泛型类型参数那样。

我们希望签名表达如下约束：只要两个参数都有效，返回的引用就有效。这就是参数与返回值的生命周期之间的关系。我们把生命周期命名为 `'a`，然后把它添加到每个引用上，如示例 10-21 所示。

**文件名**：`src/main.rs`

```rust
fn longest<'a>(x: &'a str, y: &'a str) -> &'a str {
    if x.len() > y.len() { x } else { y }
}
```

**示例 10-21**：`longest` 函数的定义，指定签名中的所有引用必须具有相同的生命周期 `'a`

当我们把它与示例 10-19 中的 `main` 函数一起使用时，这段代码应当能编译并产生我们想要的结果。

函数签名现在告诉 Rust：对于某个生命周期 `'a`，函数接收两个参数，它们都是存活时间至少与生命周期 `'a` 一样长的字符串切片。函数签名还告诉 Rust：从函数返回的字符串切片存活时间至少与生命周期 `'a` 一样长。实际上，这意味着 `longest` 函数返回的引用的生命周期与函数参数所引用的值的生命周期中较小者相同。这些关系正是我们希望 Rust 在分析这段代码时使用的。

请记住，当我们在函数签名中指定生命周期参数时，我们并没有改变传入或返回的任何值的生命周期。相反，我们是在指定借用检查器应当拒绝任何不遵守这些约束的值。注意 `longest` 函数不需要确切知道 `x` 和 `y` 会存活多久，只需要知道某个作用域可以替代 `'a` 并满足这个签名即可。

在函数中标注生命周期时，标注写在函数签名中，而不是函数体中。生命周期标注会成为函数约定的一部分，就像签名中的类型那样。让函数签名包含生命周期约定，意味着 Rust 编译器所做的分析可以更简单。如果函数的标注方式或调用方式有问题，编译错误就能更精确地指出代码的哪一部分以及哪些约束出了问题。如果相反，Rust 编译器对我们所期望的生命周期关系做更多推断，编译器可能只能指向许多步骤之后的某处代码使用，而远离问题的根源。

当我们把具体的引用传给 `longest` 时，替代 `'a` 的具体生命周期是 `x` 的作用域与 `y` 的作用域重叠的那部分。换句话说，泛型生命周期 `'a` 会得到等于 `x` 和 `y` 生命周期中较小者的具体生命周期。由于我们给返回的引用标注了相同的生命周期参数 `'a`，返回的引用也将在 `x` 和 `y` 生命周期中较小者的长度内保持有效。

下面我们通过传入具有不同具体生命周期的引用，来看看生命周期标注如何限制 `longest` 函数。示例 10-22 是一个直白的例子。

**文件名**：`src/main.rs`

```rust
fn main() {
    let string1 = String::from("long string is long");

    {
        let string2 = String::from("xyz");
        let result = longest(string1.as_str(), string2.as_str());
        println!("The longest string is {result}");
    }
}
```

**示例 10-22**：对具有不同具体生命周期的 `String` 值的引用使用 `longest` 函数

在这个例子中，`string1` 一直到外层作用域结束都有效，`string2` 一直到内层作用域结束都有效，而 `result` 引用的是在内层作用域结束前有效的东西。运行这段代码你会看到借用检查器认可它：它能编译并打印 `The longest string is long string is long`。

接下来，我们尝试一个例子，说明 `result` 中引用的生命周期必须是两个参数中较小的生命周期。我们把 `result` 变量的声明移到内层作用域之外，但把给 `result` 变量赋值的语句留在含有 `string2` 的作用域内。然后我们把使用 `result` 的 `println!` 移到内层作用域之外，即内层作用域结束之后。示例 10-23 中的代码将无法编译。

**文件名**：`src/main.rs`

```rust
fn main() {
    let string1 = String::from("long string is long");
    let result;
    {
        let string2 = String::from("xyz");
        result = longest(string1.as_str(), string2.as_str());
    }
    println!("The longest string is {result}");
}
```

**示例 10-23**：尝试在 `string2` 离开作用域之后使用 `result`

当我们尝试编译这段代码时，会得到如下错误：

```console
$ cargo run
   Compiling chapter10 v0.1.0 (file:///projects/chapter10)
error[E0597]: `string2` does not live long enough
 --> src/main.rs:6:44
  |
5 |         let string2 = String::from("xyz");
  |             ------- binding `string2` declared here
6 |         result = longest(string1.as_str(), string2.as_str());
  |                                             ^^^^^^^ borrowed value does not live long enough
7 |     }
  |     - `string2` dropped here while still borrowed
8 |     println!("The longest string is {result}");
  |                                      ------ borrow later used here

For more information about this error, try `rustc --explain E0597`.
error: could not compile `chapter10` (bin "chapter10") due to 1 previous error
```

错误表明，要让 `result` 对 `println!` 语句有效，`string2` 需要一直有效到外层作用域结束。Rust 之所以知道这一点，是因为我们用同一个生命周期参数 `'a` 标注了函数参数和返回值的生命周期。

作为人类，我们看这段代码能看出 `string1` 比 `string2` 长，因此 `result` 将包含对 `string1` 的引用。因为 `string1` 尚未离开作用域，对 `string1` 的引用对 `println!` 语句仍然有效。然而，编译器在这个案例中看不到该引用是有效的。我们已经告诉 Rust，`longest` 函数返回的引用的生命周期与传入引用的生命周期中较小者相同。因此，借用检查器禁止示例 10-23 中的代码，因为它可能含有无效引用。

试着设计更多实验，改变传给 `longest` 函数的引用的值和生命周期，以及返回值的使用方式。在编译之前，先假设你的实验是否会通过借用检查器，然后验证你是否正确！

<a id="sec-10.4.6"></a>

### 10.4.6 从生命周期角度思考

需要指定生命周期参数的方式取决于函数所做的事情。例如，如果我们把 `longest` 函数的实现改为总是返回第一个参数而不是最长的字符串切片，就不需要为 `y` 参数指定生命周期。下面的代码能够编译：

**文件名**：`src/main.rs`

```rust
fn longest<'a>(x: &'a str, y: &str) -> &'a str {
    x
}
```

我们为参数 `x` 和返回类型指定了生命周期参数 `'a`，但没有为参数 `y` 指定，因为 `y` 的生命周期与 `x` 或返回值的生命周期没有任何关系。

当从函数返回引用时，返回类型的生命周期参数需要与某个参数的生命周期参数相匹配。如果返回的引用没有指向某个参数，那它就必须指向这个函数内部创建的值。然而，这将会是悬垂引用，因为该值会在函数结束时离开作用域。考虑下面这个无法编译的 `longest` 函数实现尝试：

**文件名**：`src/main.rs`

```rust
fn longest<'a>(x: &str, y: &str) -> &'a str {
    let result = String::from("really long string");
    result.as_str()
}
```

这里，尽管我们为返回类型指定了生命周期参数 `'a`，这个实现仍将编译失败，因为返回值的生命周期与参数的生命周期完全无关。下面是我们得到的错误信息：

```console
$ cargo run
   Compiling chapter10 v0.1.0 (file:///projects/chapter10)
error[E0515]: cannot return value referencing local variable `result`
  --> src/main.rs:11:5
   |
11 |     result.as_str()
   |     ------^^^^^^^^^
   |     |
   |     returns a value referencing data owned by the current function
   |     `result` is borrowed here

For more information about this error, try `rustc --explain E0515`.
error: could not compile `chapter10` (bin "chapter10") due to 1 previous error
```

问题在于 `result` 会在 `longest` 函数结束时离开作用域并被清理。我们同时还试图从函数返回对 `result` 的引用。我们无法通过指定生命周期参数来改变这个悬垂引用，Rust 也不会允许我们创建悬垂引用。在这种情况下，最好的修复方式是返回一个拥有所有权的数据类型而不是引用，这样调用方就要负责清理这个值。

归根结底，生命周期语法是关于连接函数各种参数与返回值的生命周期。一旦它们被连接起来，Rust 就有足够的信息来允许内存安全的操作，并禁止那些会造成悬垂指针或以其他方式违反内存安全的操作。

<a id="sec-10.4.7"></a>

### 10.4.7 结构体定义中的生命周期标注

到目前为止，我们定义的结构体都持有拥有所有权的类型。我们可以定义持有引用的结构体，但在那种情况下，我们需要在结构体定义中的每个引用上添加生命周期标注。示例 10-24 有一个名为 `ImportantExcerpt` 的结构体，它持有一个字符串切片。

**文件名**：`src/main.rs`

```rust
struct ImportantExcerpt<'a> {
    part: &'a str,
}

fn main() {
    let novel = String::from("Call me Ishmael. Some years ago...");
    let first_sentence = novel.split('.').next().unwrap();
    let i = ImportantExcerpt {
        part: first_sentence,
    };
}
```

**示例 10-24**：一个持有引用的结构体，需要生命周期标注

这个结构体只有一个字段 `part`，它持有一个字符串切片，而字符串切片是引用。与泛型数据类型一样，我们在结构体名称之后的尖括号内声明泛型生命周期参数的名称，这样就可以在结构体定义体中使用该生命周期参数。这个标注意味着 `ImportantExcerpt` 的实例不能比它在 `part` 字段中持有的引用存活得更久。

这里的 `main` 函数创建了一个 `ImportantExcerpt` 结构体的实例，它持有对变量 `novel` 所拥有的 `String` 中第一句话的引用。`novel` 中的数据在 `ImportantExcerpt` 实例创建之前就已存在。此外，`novel` 直到 `ImportantExcerpt` 离开作用域之后才离开作用域，因此 `ImportantExcerpt` 实例中的引用是有效的。

<a id="sec-10.4.8"></a>

### 10.4.8 生命周期省略

你已经了解到每个引用都有生命周期，并且需要为使用引用的函数或结构体指定生命周期参数。然而，我们在示例 4-9 中有一个函数（在示例 10-25 中再次展示）在没有生命周期标注的情况下就编译通过了。

**文件名**：`src/lib.rs`

```rust
fn first_word(s: &str) -> &str {
    let bytes = s.as_bytes();

    for (i, &item) in bytes.iter().enumerate() {
        if item == b' ' {
            return &s[0..i];
        }
    }

    &s[..]
}
```

**示例 10-25**：我们在示例 4-9 中定义的一个函数，尽管参数和返回类型都是引用，它却能在没有生命周期标注的情况下编译

这个函数能在没有生命周期标注的情况下编译，原因是历史性的：在 Rust 早期版本（1.0 之前）中，这段代码无法编译，因为每个引用都需要显式的生命周期。当时，函数签名会写成这样：

```rust
fn first_word<'a>(s: &'a str) -> &'a str {
```

在编写了大量 Rust 代码之后，Rust 团队发现程序员在特定情形下会一遍又一遍地输入相同的生命周期标注。这些情形是可预测的，并且遵循一些确定的模式。开发者把这些模式编写进编译器的代码中，使借用检查器可以在这些情形下推断生命周期，从而不需要显式标注。

这一段 Rust 历史是有意义的，因为将来可能会出现更多确定的模式并被加入编译器。将来可能需要写的生命周期标注会更少。

编写进 Rust 引用分析中的这些模式称为生命周期省略规则（lifetime elision rules）。它们不是程序员需要遵循的规则，而是编译器会考虑的一组特定情形；如果你的代码符合这些情形，你就不需要显式写出生命周期。

省略规则并不提供完整的推断。如果 Rust 应用这些规则之后，引用的生命周期仍有歧义，编译器不会去猜测其余引用的生命周期应该是什么。编译器不会猜测，而是会给出一个错误，你可以通过添加生命周期标注来解决它。

函数或方法参数上的生命周期称为输入生命周期（input lifetime），返回值上的生命周期称为输出生命周期（output lifetime）。

当没有显式标注时，编译器使用三条规则来推断引用的生命周期。第一条规则适用于输入生命周期，第二、三条规则适用于输出生命周期。如果编译器走到第三条规则结束时，仍有无法推断生命周期的引用，编译器就会以错误停止。这些规则既适用于 `fn` 定义，也适用于 `impl` 块。

第一条规则是：编译器为每个引用类型的参数分配一个生命周期参数。换句话说，有一个参数的函数得到一个生命周期参数 `fn foo<'a>(x: &'a i32)`；有两个参数的函数得到两个各自独立的生命周期参数 `fn foo<'a, 'b>(x: &'a i32, y: &'b i32)`；依此类推。

第二条规则是：如果恰好只有一个输入生命周期参数，就把该生命周期赋给所有输出生命周期参数：`fn foo<'a>(x: &'a i32) -> &'a i32`。

第三条规则是：如果有多个输入生命周期参数，但其中一个是 `&self` 或 `&mut self`，因为这是方法，那么就把 `self` 的生命周期赋给所有输出生命周期参数。第三条规则让方法读起来和写起来都舒服得多，因为需要的符号更少。

让我们假装自己是编译器。下面把这几条规则应用到示例 10-25 中 `first_word` 函数签名里的引用，以推断其生命周期。签名开始时没有与引用关联的任何生命周期：

```rust
fn first_word(s: &str) -> &str {
```

然后编译器应用第一条规则，该规则指定每个参数获得自己的生命周期。我们照例称它为 `'a`，因此现在的签名是：

```rust
fn first_word<'a>(s: &'a str) -> &str {
```

第二条规则适用，因为恰好只有一个输入生命周期。第二条规则指定把这个输入参数的生命周期赋给输出生命周期，所以签名现在是：

```rust
fn first_word<'a>(s: &'a str) -> &'a str {
```

现在这个函数签名中的所有引用都有了生命周期，编译器可以继续分析，而不需要程序员在这个函数签名中标注生命周期。

再看另一个例子，这次使用我们在示例 10-20 中开始处理时还没有生命周期参数的 `longest` 函数：

```rust
fn longest(x: &str, y: &str) -> &str {
```

应用第一条规则：每个参数获得自己的生命周期。这次我们有两个参数而不是一个，所以有两个生命周期：

```rust
fn longest<'a, 'b>(x: &'a str, y: &'b str) -> &str {
```

你可以看到第二条规则不适用，因为输入生命周期多于一个。第三条规则也不适用，因为 `longest` 是函数而不是方法，所以没有任何参数是 `self`。走完这三条规则后，我们仍然没有弄清返回类型的生命周期是什么。这就是我们尝试编译示例 10-20 中代码时得到错误的原因：编译器走完生命周期省略规则后，仍然无法推断签名中所有引用的生命周期。

由于第三条规则实际上只适用于方法签名，接下来我们就在该语境下考察生命周期，看看为什么第三条规则意味着我们很少需要为方法签名标注生命周期。

<a id="sec-10.4.9"></a>

### 10.4.9 方法定义中的生命周期标注

当我们在带生命周期的结构体上实现方法时，使用的语法与泛型类型参数相同，如示例 10-11 所示。在何处声明和使用生命周期参数取决于它们是关乎结构体字段，还是关乎方法参数和返回值。

结构体字段的生命周期名称总是需要在 `impl` 关键字之后声明，并在结构体名称之后使用，因为这些生命周期是结构体类型的一部分。

在 `impl` 块内的方法签名中，引用可能绑定到结构体字段中引用的生命周期，也可能是独立的。此外，生命周期省略规则常常使得方法签名中不需要生命周期标注。我们来看看使用示例 10-24 中定义的 `ImportantExcerpt` 结构体的一些例子。

首先，我们使用一个名为 `level` 的方法，它唯一的参数是对 `self` 的引用，返回值为 `i32`，即不是对任何东西的引用：

```rust
impl<'a> ImportantExcerpt<'a> {
    fn level(&self) -> i32 {
        3
    }
}
```

`impl` 后的生命周期参数声明以及类型名之后对该参数的使用是必需的，但因为有第一条省略规则，我们不必须标注对 `self` 的引用的生命周期。

下面是一个第三条生命周期省略规则适用的例子：

```rust
impl<'a> ImportantExcerpt<'a> {
    fn announce_and_return_part(&self, announcement: &str) -> &str {
        println!("Attention please: {announcement}");
        self.part
    }
}
```

有两个输入生命周期，因此 Rust 应用第一条生命周期省略规则，给 `&self` 和 `announcement` 各自的生命周期。接着，因为其中一个参数是 `&self`，返回类型获得 `&self` 的生命周期，所有生命周期就都有归属了。

<a id="sec-10.4.10"></a>

### 10.4.10 `'static` 生命周期

我们需要讨论一个特殊的生命周期：`'static`，它表示受影响的引用可以在整个程序运行期间一直存活。所有字符串字面量都具有 `'static` 生命周期，我们可以像下面这样标注它：

```rust
let s: &'static str = "I have a static lifetime.";
```

这个字符串的文本直接存储在程序的二进制文件中，而该二进制文件始终可用。因此，所有字符串字面量的生命周期都是 `'static`。

你可能会在错误信息中看到使用 `'static` 生命周期的建议。但在把 `'static` 指定为某个引用的生命周期之前，先想一想你手上的引用是否真的能存活整个程序运行期间，以及你是否希望它如此。大多数情况下，错误信息建议 `'static` 生命周期是由于试图创建悬垂引用或可用生命周期不匹配。在这种情况下，解决办法是修复那些问题，而不是指定 `'static` 生命周期。

<a id="sec-10.4.11"></a>

### 10.4.11 泛型类型参数、trait 约束与生命周期的结合

让我们快速看一个在同一个函数中同时指定泛型类型参数、trait 约束和生命周期的语法！

```rust
use std::fmt::Display;

fn longest_with_an_announcement<'a, T>(
    x: &'a str,
    y: &'a str,
    ann: T,
) -> &'a str
where
    T: Display,
{
    println!("Announcement! {ann}");
    if x.len() > y.len() { x } else { y }
}
```

这就是示例 10-21 中返回两个字符串切片较长者的 `longest` 函数。但现在它多了一个名为 `ann` 的参数，类型是泛型 `T`，它可以由任何实现了 `where` 子句所指定的 `Display` trait 的类型填入。这个额外的参数会用 `{}` 打印，这就是需要 `Display` trait 约束的原因。因为生命周期也是一种泛型，生命周期参数 `'a` 和泛型类型参数 `T` 的声明放在函数名之后的尖括号内的同一个列表中。

<a id="sec-10.5"></a>

## 10.5 总结

这一章我们讲了很多内容！现在你已经了解了泛型类型参数、trait 与 trait 约束，以及泛型生命周期参数，你已准备好编写无需重复、能在许多不同情况下工作的代码。泛型类型参数让你可以把代码应用到不同的类型上。trait 与 trait 约束确保即使类型是泛型的，它们也具有代码所需的行为。你学会了使用生命周期标注来保证这种灵活的代码不会含有悬垂引用。而且所有这些分析都发生在编译期，不影响运行时性能！

信不信由你，关于本章讨论的话题还有很多要学：第 18 章讨论 trait 对象，那是使用 trait 的另一种方式。还有一些更复杂的涉及生命周期标注的场景，你只在非常高级的场景中才需要它们；对于这些内容，你应当阅读 Rust 参考（The Rust Reference）。但接下来，你将学习如何在 Rust 中编写测试，以便确保代码按它应有的方式工作。

[第 11 章](#sec-ch11)


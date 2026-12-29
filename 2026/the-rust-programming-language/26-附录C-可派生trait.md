[← 返回目录](2026/the-rust-programming-language/README.md)

<a id="sec-appendixC"></a>

# 附录 C：可派生的 trait

在本书的许多地方，我们讨论过 `derive` 属性，你可以把它应用到结构体或枚举的定义上。`derive` 属性会针对你用 `derive` 语法标注的类型，生成实现某个 trait 的代码，使用的是该 trait 自带的默认实现。

在本附录中，我们提供标准库中所有可以与 `derive` 一起使用的 trait 的参考。每一节涵盖：

- 派生这个 trait 会启用哪些运算符和方法
- `derive` 提供的该 trait 实现会做些什么
- 实现这个 trait 对于类型意味着什么
- 在哪些条件下允许或不允实现这个 trait
- 需要该 trait 的操作的示例

如果你想获得与 `derive` 属性提供的不同的行为，请查阅每个 trait 的标准库文档，了解如何手动实现它们的细节。

这里列出的 trait 是标准库定义的、仅有的可以用 `derive` 在你的类型上实现的 trait。标准库中定义的其他 trait 没有合理的默认行为，因此需要你自己按照对你要完成的目标来说合理的方式来实现它们。

一个不能派生的 trait 的例子是 `Display`，它处理面向最终用户的格式化。你应当始终考虑以恰当的方式向最终用户展示一个类型。最终用户应该被允许看到类型的哪些部分？他们会觉得哪些部分相关？哪种数据格式对他们最相关？Rust 编译器没有这种洞察力，所以它无法为你提供恰当的默认行为。

本附录提供的可派生 trait 列表并不全面：库可以为它们自己的 trait 实现 `derive`，使得你可以与 `derive` 一起使用的 trait 列表真正开放。实现 `derive` 涉及使用过程宏，第 20 章的「自定义 `derive` 宏」一节对此有所介绍。

<a id="sec-appendixC.1"></a>

## 用于程序员输出的 `Debug`

`Debug` trait 在格式字符串中启用调试格式化，你通过在 `{}` 占位符中添加 `:?` 来表示使用它。

`Debug` trait 允许你为调试目的打印类型的实例，以便你和其他使用你的类型的程序员可以在程序执行的特定时刻检查实例。

例如，`Debug` trait 在使用 `assert_eq!` 宏时是必需的。如果相等断言失败，该宏会打印作为参数给出的实例的值，以便程序员看出这两个实例为何不相等。

<a id="sec-appendixC.2"></a>

## 用于相等性比较的 `PartialEq` 与 `Eq`

`PartialEq` trait 允许你比较类型的实例以检查是否相等，并启用 `==` 和 `!=` 运算符。

派生 `PartialEq` 会实现 `eq` 方法。当在结构体上派生 `PartialEq` 时，两个实例只有在所有字段都相等时才相等，只要有任何一个字段不相等，两个实例就不相等。当在枚举上派生时，每个变体与自身相等，与其他变体不相等。

例如，`PartialEq` trait 在使用 `assert_eq!` 宏时是必需的，因为该宏需要能够比较两个类型的实例是否相等。

`Eq` trait 没有方法。它的作用是表明：对于被标注类型的每一个值，该值都与自身相等。`Eq` trait 只能应用于同时实现了 `PartialEq` 的类型，不过并非所有实现了 `PartialEq` 的类型都能实现 `Eq`。一个例子是浮点类型：浮点数的实现规定，两个非数（`NaN`）值的实例彼此不相等。

一个需要 `Eq` 的例子是 `HashMap<K, V>` 中的键，这样 `HashMap<K, V>` 才能判断两个键是否相同。

<a id="sec-appendixC.3"></a>

## 用于排序比较的 `PartialOrd` 与 `Ord`

`PartialOrd` trait 允许你比较类型的实例以用于排序。实现了 `PartialOrd` 的类型可以与 `<`、`>`、`<=` 和 `>=` 运算符一起使用。你只能把 `PartialOrd` trait 应用于同时实现了 `PartialEq` 的类型。

派生 `PartialOrd` 会实现 `partial_cmp` 方法，它返回一个 `Option<Ordering>`，当给定的值无法产生排序时返回 `None`。一个不产生排序的值的例子是 `NaN` 浮点值，即使该类型的大多数值都可以比较。对任意浮点数与 `NaN` 浮点值调用 `partial_cmp` 都会返回 `None`。

当在结构体上派生时，`PartialOrd` 按照字段在结构体定义中出现的顺序比较每个字段的值，从而比较两个实例。当在枚举上派生时，在枚举定义中较早声明的变体被认为小于较晚列出的变体。

例如，`rand` crate 中用于生成由范围表达式指定范围内随机值的 `gen_range` 方法就需要 `PartialOrd` trait。

`Ord` trait 让你知道：对于被标注类型的任意两个值，都会存在有效的排序。`Ord` trait 实现 `cmp` 方法，它返回 `Ordering` 而不是 `Option<Ordering>`，因为有效的排序总是可能的。你只能把 `Ord` trait 应用于同时实现了 `PartialOrd` 和 `Eq` 的类型（而 `Eq` 要求 `PartialEq`）。当在结构体和枚举上派生时，`cmp` 的行为与 `PartialOrd` 派生的 `partial_cmp` 实现相同。

一个需要 `Ord` 的例子是当把值存入 `BTreeSet<T>` 时，这是一种根据值的排序顺序存储数据的数据结构。

<a id="sec-appendixC.4"></a>

## 用于复制值的 `Clone` 与 `Copy`

`Clone` trait 允许你显式地创建一个值的深拷贝，复制过程可能涉及运行任意代码并复制堆数据。关于 `Clone` 的更多信息见第 4 章的「变量和数据与 `Clone` 的交互」一节。

派生 `Clone` 会实现 `clone` 方法，当为整个类型实现时，它会对类型的每一个部分调用 `clone`。这意味着类型中的所有字段或值也必须实现 `Clone` 才能派生 `Clone`。

一个需要 `Clone` 的例子是在切片上调用 `to_vec` 方法。切片并不拥有它包含的类型实例，但从 `to_vec` 返回的向量需要拥有它的实例，所以 `to_vec` 会对每个元素调用 `clone`。因此，切片中存储的类型必须实现 `Clone`。

`Copy` trait 允许你仅通过复制存储在栈上的位来复制一个值；不需要运行任意代码。关于 `Copy` 的更多信息见第 4 章的「仅存在于栈上的数据：`Copy`」一节。

`Copy` trait 不定义任何方法，以防止程序员重载这些方法并违背「不运行任意代码」的假设。这样，所有程序员都可以假定复制一个值会非常快。

你可以在任何其所有部分都实现了 `Copy` 的类型上派生 `Copy`。实现了 `Copy` 的类型也必须实现 `Clone`，因为实现了 `Copy` 的类型有一个平凡的 `Clone` 实现，它执行与 `Copy` 相同的工作。

很少需要 `Copy` trait；实现了 `Copy` 的类型可以享受优化，意味着你不必调用 `clone`，从而使代码更简洁。

`Copy` 能做到的一切你也可以用 `Clone` 做到，但代码可能会更慢，或者在有些地方不得不使用 `clone`。

<a id="sec-appendixC.5"></a>

## 用于将值映射为固定大小值的 `Hash`

`Hash` trait 允许你取一个任意大小的类型的实例，并使用哈希函数将该实例映射为一个固定大小的值。派生 `Hash` 会实现 `hash` 方法。`hash` 方法的派生实现会合并对类型的每一个部分调用 `hash` 的结果，这意味着所有字段或值也必须实现 `Hash` 才能派生 `Hash`。

一个需要 `Hash` 的例子是在 `HashMap<K, V>` 中存储键以高效地存储数据。

<a id="sec-appendixC.6"></a>

## 用于默认值的 `Default`

`Default` trait 允许你为一个类型创建默认值。派生 `Default` 会实现 `default` 函数。`default` 函数的派生实现会对类型的每一个部分调用 `default` 函数，这意味着类型中的所有字段或值也必须实现 `Default` 才能派生 `Default`。

`Default::default` 函数常与第 5 章「使用结构体更新语法从其他实例创建实例」一节中讨论的结构体更新语法结合使用。你可以自定义结构体的少数几个字段，然后使用 `..Default::default()` 为其余字段设置并使用默认值。

例如，当你对 `Option<T>` 实例使用 `unwrap_or_default` 方法时，就需要 `Default` trait。如果 `Option<T>` 是 `None`，`unwrap_or_default` 方法将返回 `Option<T>` 中存储的类型 `T` 的 `Default::default` 结果。

[附录 D](#sec-appendixD)

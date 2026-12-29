[← 返回目录](2026/the-rust-programming-language/README.md)

<a id="sec-ch14"></a>

# 14. 关于 Cargo 与 crates.io 的更多内容

到目前为止，我们只使用了 Cargo 最基本的功能来构建、运行和测试代码，但它能做的还有很多。本章将讨论它的一些其他更高级的特性，向你展示如何完成以下任务：

- 通过发布配置（release profile）自定义构建。
- 在 crates.io 上发布库。
- 使用工作空间组织大型项目。
- 从 crates.io 安装二进制文件。
- 使用自定义命令扩展 Cargo。

Cargo 能做的事情比本章所涵盖的功能还要多，因此，关于 Cargo 所有功能的完整解释，请参见其文档。

<a id="sec-14.1"></a>

## 14.1 使用发布配置自定义构建

在 Rust 中，发布配置是预定义的、可自定义的配置（profile），具有不同的设置，允许程序员对编译代码的各种选项有更多控制。每个配置都独立于其他配置进行配置。

Cargo 有两个主要的配置：运行 `cargo build` 时使用 `dev` 配置，运行 `cargo build --release` 时使用 `release` 配置。`dev` 配置定义为适合开发的良好默认值，`release` 配置则具有适合发布构建的良好默认值。

这些配置名称你可能从构建输出中已经熟悉了：

```console
$ cargo build
    Finished `dev` profile [unoptimized + debuginfo] target(s) in 0.00s
$ cargo build --release
    Finished `release` profile [optimized] target(s) in 0.32s
```

其中 `dev` 和 `release` 就是编译器使用的不同配置。

Cargo 为每个配置都有默认设置，当你在项目的 `Cargo.toml` 文件中没有显式添加任何 `[profile.*]` 小节时，这些默认设置会生效。通过为你想要自定义的任何配置添加 `[profile.*]` 小节，你可以覆盖默认设置的任何子集。例如，下面是 `dev` 配置和 `release` 配置的 `opt-level` 设置的默认值：

**文件名**：`Cargo.toml`

```toml
[profile.dev]
opt-level = 0

[profile.release]
opt-level = 3
```

`opt-level` 设置控制 Rust 将对你的代码应用的优化数量，范围从 0 到 3。应用更多优化会延长编译时间，因此，如果你处于开发阶段且经常编译代码，你会希望用较少的优化来加快编译速度，即使生成的代码运行得较慢。因此，`dev` 配置的默认 `opt-level` 是 `0`。当你准备发布代码时，最好花更多时间编译。你只会以发布模式编译一次，但会运行编译后的程序很多次，因此发布模式用更长的编译时间换取运行更快的代码。这就是 `release` 配置的默认 `opt-level` 是 `3` 的原因。

你可以通过在 `Cargo.toml` 中为某个默认设置添加不同的值来覆盖它。例如，如果我们想在开发配置中使用优化级别 1，可以在项目的 `Cargo.toml` 文件中添加这两行：

**文件名**：`Cargo.toml`

```toml
[profile.dev]
opt-level = 1
```

这段代码覆盖了默认值 `0`。现在当我们运行 `cargo build` 时，Cargo 将使用 `dev` 配置的默认值加上我们对 `opt-level` 的自定义。因为我们把 `opt-level` 设为 `1`，Cargo 将应用比默认更多的优化，但不如发布构建中那么多。

关于每个配置的配置选项和默认值的完整列表，请参见 Cargo 的文档。

<a id="sec-14.2"></a>

## 14.2 将 crate 发布到 Crates.io

我们已经使用 crates.io 上的包作为项目的依赖，但你也可以通过发布自己的包来与他人分享代码。crates.io 上的 crate 注册表分发你的包的源代码，因此它主要托管开源代码。

Rust 和 Cargo 有一些特性，使你发布的包更容易被人们找到和使用。我们接下来将讨论其中一些特性，然后解释如何发布一个包。

<a id="sec-14.2.1"></a>

### 14.2.1 编写有用的文档注释

准确地为你的包编写文档将帮助其他用户知道如何以及何时使用它们，因此值得花时间编写文档。在第 3 章中，我们讨论了如何使用两个斜杠 `//` 来注释 Rust 代码。Rust 还有一种特定类型的用于文档的注释，恰当地称为文档注释（documentation comment），它会生成 HTML 文档。HTML 会显示公共 API 项的文档注释内容，供那些想知道如何使用你的 crate 而不是你的 crate 如何实现的程序员阅读。

文档注释使用三个斜杠 `///` 而不是两个，并支持 Markdown 语法来格式化文本。将文档注释放在它们所记录项的紧前面。示例 14-1 展示了一个名为 `my_crate` 的 crate 中 `add_one` 函数的文档注释。

**文件名**：`src/lib.rs`

```rust
/// Adds one to the number given.
///
/// # Examples
///
/// ```
/// let arg = 5;
/// let answer = my_crate::add_one(arg);
///
/// assert_eq!(6, answer);
/// ```
pub fn add_one(x: i32) -> i32 {
    x + 1
}
```

**示例 14-1**：函数的文档注释

这里，我们描述了 `add_one` 函数做什么，以标题 `Examples` 开始一个小节，然后提供演示如何使用 `add_one` 函数的代码。我们可以通过运行 `cargo doc` 从这些文档注释生成 HTML 文档。这个命令运行随 Rust 分发的 `rustdoc` 工具，并将生成的 HTML 文档放在 `target/doc` 目录中。

为了方便，运行 `cargo doc --open` 将为你当前 crate 的文档（以及所有依赖 crate 的文档）构建 HTML，并在网页浏览器中打开结果。导航到 `add_one` 函数，你就会看到文档注释中的文本是如何渲染的，如图 14-1 所示。

```text
my_crate
  Function add_one
    pub fn add_one(x: i32) -> i32
    Adds one to the number given.
    # Examples
      let arg = 5;
      let answer = my_crate::add_one(arg);
      assert_eq!(6, answer);
```

**图 14-1**：`add_one` 函数的 HTML 文档

<a id="sec-14.2.1.1"></a>

#### 14.2.1.1 常用的小节

我们在示例 14-1 中使用了 `# Examples` Markdown 标题，在 HTML 中创建了一个标题为 “Examples” 的小节。下面是 crate 作者通常在其文档中使用的一些其他小节：

- Panics：这是被记录的函数可能 panic 的场景。不希望程序 panic 的调用者应确保不在这些情况下调用该函数。
- Errors：如果函数返回 `Result`，描述可能发生的错误类型以及可能返回这些错误的条件对调用者是有帮助的，这样他们可以编写代码以不同方式处理不同种类的错误。
- Safety：如果函数是不安全（unsafe）的调用（我们将在第 20 章讨论不安全），应该有一个小节解释为什么该函数是不安全的，并涵盖该函数期望调用者满足的不变量（invariant）。

大多数文档注释不需要所有这些小节，但这是一个很好的检查清单，可以提醒你用户会感兴趣的代码方面。

<a id="sec-14.2.2"></a>

### 14.2.2 文档注释作为测试

在文档注释中添加示例代码块可以帮助演示如何使用你的库，并且还有一个额外的好处：运行 `cargo test` 将把文档中的代码示例作为测试来运行！没有什么比带示例的文档更好的了。但也没有比示例因为编写文档后代码发生了变化而不再工作更糟的了。如果我们使用示例 14-1 中 `add_one` 函数的文档运行 `cargo test`，我们将在测试结果中看到类似下面这样的一节：

```text
   Doc-tests my_crate

running 1 test
test src/lib.rs - add_one (line 5) ... ok

test result: ok. 1 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out; finished in 0.27s
```

现在，如果我们修改函数或示例，使示例中的 `assert_eq!` panic，并再次运行 `cargo test`，我们会看到文档测试发现示例和代码彼此不同步了！

<a id="sec-14.2.3"></a>

### 14.2.3 包含项的注释

文档注释风格 `//!` 为包含注释的项添加文档，而不是为注释之后的项添加文档。我们通常在 crate 根文件（按惯例是 `src/lib.rs`）内部或模块内部使用这些文档注释来为整个 crate 或模块编写文档。

例如，要添加描述包含 `add_one` 函数的 `my_crate` crate 用途的文档，我们在 `src/lib.rs` 文件开头添加以 `//!` 开头的文档注释，如示例 14-2 所示。

**文件名**：`src/lib.rs`

```rust
//! # My Crate
//!
//! `my_crate` is a collection of utilities to make performing certain
//! calculations more convenient.

/// Adds one to the number given.
// --snip--
```

**示例 14-2**：整个 `my_crate` crate 的文档

注意以 `//!` 开头的最后一行之后没有代码。因为我们以 `//!` 而不是 `///` 开始注释，我们是在为包含此注释的项编写文档，而不是为注释之后的项编写文档。在这个例子中，那个项就是 `src/lib.rs` 文件，也就是 crate 根。这些注释描述了整个 crate。

当我们运行 `cargo doc --open` 时，这些注释将显示在 `my_crate` 文档首页的 crate 中公共项列表上方，如图 14-2 所示。

文档项内部的注释对于描述 crate 和模块尤其有用。使用它们来解释容器的整体用途，帮助你的用户理解 crate 的组织结构。

```text
my_crate
  # My Crate
  `my_crate` is a collection of utilities to make performing certain
  calculations more convenient.

  Modules
    ...
  Functions
    add_one
```

**图 14-2**：`my_crate` 渲染后的文档，包括描述整个 crate 的注释

<a id="sec-14.2.4"></a>

### 14.2.4 导出方便的公共 API

在发布 crate 时，公共 API 的结构是一个重要考虑因素。使用你的 crate 的人对结构的熟悉程度不如你，如果你的 crate 有庞大的模块层级，他们可能难以找到想要使用的部分。

在第 7 章中，我们讨论了如何使用 `pub` 关键字使项公开，以及如何使用 `use` 关键字将项引入作用域。然而，在你开发 crate 时对你而言合理的结构，对用户来说可能不是很方便。你可能想将你的结构体组织在包含多个层级的层级结构中，但那样一来，想要使用你定义在层级深处类型的人可能难以发现该类型的存在。他们可能还会对必须输入 `use my_crate::some_module::another_module::UsefulType;` 而不是 `use my_crate::UsefulType;` 感到烦恼。

好消息是，如果该结构对从另一个库使用的人来说不方便，你不必重新安排你的内部组织：相反，你可以使用 `pub use` 重新导出项，来创建一个与你的私有结构不同的公共结构。重新导出将一个位置上的公共项在另一个位置上变为公共的，就好像它是在另一个位置上定义的一样。

例如，假设我们为一个名为 `art` 的库建模艺术概念。在这个库内有两个模块：一个包含两个分别名为 `PrimaryColor` 和 `SecondaryColor` 的枚举的 `kinds` 模块，以及一个包含名为 `mix` 的函数的 `utils` 模块，如示例 14-3 所示。

**文件名**：`src/lib.rs`

```rust
//! # Art
//!
//! A library for modeling artistic concepts.

pub mod kinds {
    /// The primary colors according to the RYB color model.
    pub enum PrimaryColor {
        Red,
        Yellow,
        Blue,
    }

    /// The secondary colors according to the RYB color model.
    pub enum SecondaryColor {
        Orange,
        Green,
        Purple,
    }
}

pub mod utils {
    use crate::kinds::*;

    /// Combines two primary colors in equal amounts to create
    /// a secondary color.
    pub fn mix(c1: PrimaryColor, c2: PrimaryColor) -> SecondaryColor {
        // --snip--
    }
}
```

**示例 14-3**：一个 `art` 库，其项组织在 `kinds` 和 `utils` 模块中

图 14-3 展示了 `cargo doc` 为这个 crate 生成的文档首页会是什么样子。

```text
art
  # Art
  A library for modeling artistic concepts.

  Modules
    kinds
    utils
```

**图 14-3**：`art` 文档的首页，列出了 `kinds` 和 `utils` 模块

注意 `PrimaryColor` 和 `SecondaryColor` 类型没有列在首页上，`mix` 函数也没有。我们必须点击 `kinds` 和 `utils` 才能看到它们。

另一个依赖此库的 crate 需要 `use` 语句来将 `art` 中的项引入作用域，并指定当前定义的模块结构。示例 14-4 展示了一个使用 `art` crate 中 `PrimaryColor` 和 `mix` 项的 crate 示例。

**文件名**：`src/main.rs`

```rust
use art::kinds::PrimaryColor;
use art::utils::mix;

fn main() {
    let red = PrimaryColor::Red;
    let yellow = PrimaryColor::Yellow;
    mix(red, yellow);
}
```

**示例 14-4**：一个使用 `art` crate 中项的 crate，其内部结构被导出

示例 14-4 中使用 `art` crate 的代码作者必须弄清楚 `PrimaryColor` 在 `kinds` 模块中，而 `mix` 在 `utils` 模块中。`art` crate 的模块结构对从事 `art` crate 开发的人员来说比对其使用者更相关。内部结构对试图理解如何使用 `art` crate 的人来说不包含任何有用的信息，反而会造成困惑，因为使用它的开发者必须弄清楚去哪里查找，并且必须在 `use` 语句中指定模块名。

为了从公共 API 中移除内部组织，我们可以修改示例 14-3 中的 `art` crate 代码，添加 `pub use` 语句在顶层重新导出这些项，如示例 14-5 所示。

**文件名**：`src/lib.rs`

```rust
//! # Art
//!
//! A library for modeling artistic concepts.

pub use self::kinds::PrimaryColor;
pub use self::kinds::SecondaryColor;
pub use self::utils::mix;

pub mod kinds {
    // --snip--
}

pub mod utils {
    // --snip--
}
```

**示例 14-5**：添加 `pub use` 语句重新导出项

`cargo doc` 为这个 crate 生成的 API 文档现在将在首页列出并链接重新导出的项，如图 14-4 所示，使 `PrimaryColor` 和 `SecondaryColor` 类型以及 `mix` 函数更容易找到。

```text
art
  # Art
  A library for modeling artistic concepts.

  Re-exports
    pub use self::kinds::PrimaryColor;
    pub use self::kinds::SecondaryColor;
    pub use self::utils::mix;

  Modules
    kinds
    utils
```

**图 14-4**：`art` 文档的首页，列出了重新导出的项

`art` crate 的用户仍然可以像示例 14-4 所演示的那样查看并使用示例 14-3 中的内部结构，也可以使用示例 14-5 中更方便的结构，如示例 14-6 所示。

**文件名**：`src/main.rs`

```rust
use art::PrimaryColor;
use art::mix;

fn main() {
    // --snip--
}
```

**示例 14-6**：使用 `art` crate 中重新导出项的程序

在有许多嵌套模块的情况下，使用 `pub use` 在顶层重新导出类型可以显著改善使用 crate 的人的体验。`pub use` 的另一个常见用途是在当前 crate 中重新导出依赖的定义，使那个 crate 的定义成为你的 crate 公共 API 的一部分。

创建一个有用的公共 API 结构更像一门艺术而非科学，你可以迭代找到最适合用户的 API。选择 `pub use` 让你在如何组织 crate 内部结构方面更灵活，并将该内部结构与呈现给用户的内容解耦。看看你已安装的一些 crate 的代码，看看它们的内部结构是否与其公共 API 不同。

<a id="sec-14.2.5"></a>

### 14.2.5 设置 Crates.io 账户

在你可以发布任何 crate 之前，你需要在 crates.io 上创建一个账户并获取 API 令牌。为此，访问 crates.io 的主页并通过 GitHub 账户登录。（目前 GitHub 账户是必需的，但网站将来可能支持其他创建账户的方式。）一旦登录，访问 https://crates.io/me/ 上的账户设置并获取你的 API 密钥。然后，运行 `cargo login` 命令，在提示时粘贴你的 API 密钥，像这样：

```console
$ cargo login
abcdefghijklmnopqrstuvwxyz012345
```

这个命令会告知 Cargo 你的 API 令牌，并将其存储在本地 `~/.cargo/credentials.toml` 中。注意这个令牌是秘密：不要与任何人分享它。如果你出于任何原因确实与任何人分享了它，你应该在 crates.io 上吊销它并生成一个新令牌。

<a id="sec-14.2.6"></a>

### 14.2.6 向新 crate 添加元数据

假设你有一个想发布的 crate。在发布之前，你需要在该 crate 的 `Cargo.toml` 文件的 `[package]` 小节中添加一些元数据。

你的 crate 需要一个唯一的名称。在本地开发 crate 时，你可以随意命名它。然而，crates.io 上的 crate 名称是按先到先得的原则分配的。一旦某个 crate 名称被占用，其他人就不能再用该名称发布 crate。在尝试发布 crate 之前，搜索你想使用的名称。如果该名称已被使用，你需要找到另一个名称并编辑 `Cargo.toml` 文件中 `[package]` 小节下的 `name` 字段以在发布时使用新名称，像这样：

**文件名**：`Cargo.toml`

```toml
[package]
name = "guessing_game"
```

即使你选择了一个唯一的名称，此时运行 `cargo publish` 发布 crate 时，你会得到一个警告，然后是一个错误：

```console
$ cargo publish
    Updating crates.io index
warning: manifest has no description, license, license-file, documentation, homepage or repository.
See https://doc.rust-lang.org/cargo/reference/manifest.html#package-metadata for more info.
--snip--
error: failed to publish to registry at https://crates.io

Caused by:
  the remote server responded with an error (status 400 Bad Request): missing or empty metadata fields: description, license. Please see https://doc.rust-lang.org/cargo/reference/manifest.html for more information on configuring these fields
```

这导致了一个错误，因为缺少一些关键信息：需要描述和许可证，这样人们才能知道你的 crate 做什么，以及在什么条款下可以使用它。在 `Cargo.toml` 中，添加一两句话的描述，因为它会与你的 crate 一起出现在搜索结果中。对于 `license` 字段，你需要提供一个许可证标识符值。Linux 基金会的软件包数据交换（SPDX）列出了你可以为此值使用的标识符。例如，要指定你使用 MIT 许可证为你的 crate 授权，添加 `MIT` 标识符：

**文件名**：`Cargo.toml`

```toml
[package]
name = "guessing_game"
license = "MIT"
```

如果你想使用未出现在 SPDX 中的许可证，你需要将该许可证的文本放在一个文件中，将该文件包含在你的项目中，然后使用 `license-file` 指定该文件的名称，而不是使用 `license` 键。

关于哪个许可证适合你的项目的指导超出了本书的范围。Rust 社区中的许多人采用与 Rust 相同的双重许可方式，即使用 `MIT OR Apache-2.0`。这种做法表明，你也可以通过用 `OR` 分隔多个许可证标识符来为你的项目指定多个许可证。

有了唯一的名称、版本、描述和许可证，一个准备好发布的项目的 `Cargo.toml` 文件可能看起来像这样：

**文件名**：`Cargo.toml`

```toml
[package]
name = "guessing_game"
version = "0.1.0"
edition = "2024"
description = "A fun game where you guess what number the computer has chosen."
license = "MIT OR Apache-2.0"

[dependencies]
```

Cargo 的文档描述了你可以指定的其他元数据，以确保他人能够更容易地发现和使用你的 crate。

<a id="sec-14.2.7"></a>

### 14.2.7 发布到 Crates.io

现在你已经创建了账户、保存了 API 令牌、为 crate 选择了名称并指定了所需的元数据，你准备好发布了！发布 crate 会将特定版本上传到 crates.io 供他人使用。

要小心，因为发布是永久的。该版本永远无法被覆盖，而且除了某些情况外，代码无法被删除。crates.io 的一个主要目标是充当代码的永久归档，以便所有依赖 crates.io 上 crate 的项目的构建都能继续工作。允许删除版本将使实现这个目标变得不可能。然而，你可以发布 crate 版本的数量没有限制。

再次运行 `cargo publish` 命令。现在它应该会成功：

```console
$ cargo publish
    Updating crates.io index
   Packaging guessing_game v0.1.0 (file:///projects/guessing_game)
    Packaged 6 files, 1.2KiB (895.0B compressed)
   Verifying guessing_game v0.1.0 (file:///projects/guessing_game)
   Compiling guessing_game v0.1.0 (file:///projects/guessing_game/target/package/guessing_game-0.1.0)
    Finished `dev` profile [unoptimized + debuginfo] target(s) in 0.19s
   Uploading guessing_game v0.1.0 (file:///projects/guessing_game)
    Uploaded guessing_game v0.1.0 to registry `crates-io`
note: waiting for `guessing_game v0.1.0` to be available at registry `crates-io`.
You may press ctrl-c to skip waiting; the crate should be available shortly.
   Published guessing_game v0.1.0 at registry `crates-io`
```

恭喜！你现在已经与 Rust 社区分享了你的代码，任何人都可以轻松地将你的 crate 添加为他们项目的依赖。

<a id="sec-14.2.8"></a>

### 14.2.8 发布现有 crate 的新版本

当你对 crate 做出更改并准备发布新版本时，你可以修改 `Cargo.toml` 文件中指定的 `version` 值并重新发布。根据你所做的更改类型，使用语义化版本（Semantic Versioning）规则来决定合适的下一个版本号。然后，运行 `cargo publish` 上传新版本。

<a id="sec-14.2.9"></a>

### 14.2.9 从 Crates.io 撤回版本

虽然你不能移除 crate 的先前版本，但你可以阻止任何未来的项目将它们作为新依赖添加。当某个 crate 版本因某种原因损坏时，这很有用。在这种情况下，Cargo 支持撤回（yank）一个 crate 版本。

撤回一个版本会阻止新项目依赖该版本，同时允许所有依赖它已有的项目继续工作。本质上，撤回意味着所有带有 `Cargo.lock` 的项目不会损坏，并且未来生成的任何 `Cargo.lock` 文件都不会使用被撤回的版本。

要撤回 crate 的一个版本，在之前发布的 crate 的目录中，运行 `cargo yank` 并指定你想撤回的版本。例如，如果我们发布了一个名为 `guessing_game` 的 crate 版本 1.0.1 并想撤回它，那么我们会在 `guessing_game` 的项目目录中运行以下命令：

```console
$ cargo yank --vers 1.0.1
    Updating crates.io index
        Yank guessing_game@1.0.1
```

通过在命令中添加 `--undo`，你还可以撤销撤回并允许项目再次开始依赖某个版本：

```console
$ cargo yank --vers 1.0.1 --undo
    Updating crates.io index
      Unyank guessing_game@1.0.1
```

撤回不会删除任何代码。例如，它无法删除意外上传的秘密信息。如果发生这种情况，你必须立即重置那些秘密信息。

<a id="sec-14.3"></a>

## 14.3 Cargo 工作空间

随着你的项目发展，你可能会发现库 crate 变得越来越大，难以管理，并且想把它拆分成若干库 crate 来更容易地管理和复用。工作空间是一组共享同一套依赖解析、锁文件和输出目录的包。我们在[第 7 章](#sec-ch7)简要提到模块化项目，它可以在任何 crate 之外拥有子模块。随着项目规模增大，许多开发者使用工作空间来组织项目，其理念与其他编程语言中的包是有相似之处的。

<a id="sec-14.3.1"></a>

### 14.3.1 创建工作空间

工作空间是一个共享同一个 `Cargo.lock` 和输出目录的包集合。让我们用一个简单的例子来创建包含两个包的二进制项目工作空间：`add_one` 和 `adder`。

首先创建一个名为 `add` 的新目录：

```console
$ mkdir add
$ cd add
```

接下来，在 `add` 目录中，创建 `Cargo.toml` 文件，它将配置整个工作空间。这个文件不会有 `[package]` 小节。相反，它将从 `[workspace]` 小节开始，允许我们添加成员到工作空间。当创建包含两个包的二进制项目工作空间时，我们也会在 `[workspace]` 小节中设置 `resolver = "3"`：

**文件名**：`Cargo.toml`

```toml
[workspace]
resolver = "3"
```

接下来，我们将在 `add` 目录中运行 `cargo new` 命令创建 `adder` 二进制 crate：

```console
$ cargo new adder
     Created binary (application) `adder` package
```

此时，我们可以通过运行 `cargo build` 来构建工作空间。`add` 目录中的文件应该看起来像这样：

```text
├── Cargo.lock
├── Cargo.toml
├── adder
│   ├── Cargo.toml
│   └── src
│       └── main.rs
└── target
```

工作空间有一个 `target` 目录在顶层，编译后的产物会被放在其中；`adder` 包没有自己的 `target` 目录。即使我们从 `adder` 目录内部运行 `cargo build`，编译后的产物仍会放在 `add/target` 中，而不是 `add/adder/target` 中。Cargo 这样设计工作空间，因为工作空间中的 crate 注定要相互依赖。如果每个 crate 都有自己的 `target` 目录，每个 crate 都必须重新编译工作空间中其他 crate 的代码，以避免重复编译。通过共享一个 `target` 目录，工作空间可以避免不必要的重建，并确保构建路径彼此一致。

<a id="sec-14.3.2"></a>

### 14.3.2 在工作空间中创建第二个包

接下来，让我们在工作空间中创建另一个成员包：我们将提供一个名为 `add_one` 的库 crate。在顶层 `add` 目录中运行 `cargo new --lib add_one`：

```console
$ cargo new --lib add_one
     Created library `add_one` package
```

添加到顶层目录的 `Cargo.toml` 中，添加 `members` 字段并指定所有成员：

**文件名**：`Cargo.toml`

```toml
[workspace]
resolver = "3"
members = ["adder", "add_one"]
```

接下来，让我们修改 `add_one` 库 crate，使其定义一个 `add_one` 函数。打开 `add_one/src/lib.rs` 文件，添加 `add_one` 函数。

**文件名**：`add_one/src/lib.rs`

```rust
pub fn add_one(x: i32) -> i32 {
    x + 1
}
```

现在我们有包含两个成员 crate 的工作空间，让我们修改 `adder` crate 中的 `Cargo.toml` 以将 `add_one` crate 添加为依赖。`adder` crate 需要把 `add_one` 库 crate 的代码添加到它的依赖中，因为两个 crate 位于同一个工作空间中。为了使 `adder` 能够使用 `add_one` crate，在 `adder/Cargo.toml` 文件中添加 `add_one` 作为路径依赖：

**文件名**：`adder/Cargo.toml`

```toml
[dependencies]
add_one = { path = "../add_one" }
```

现在，让我们更新 `adder` crate 的代码，使其调用 `add_one` crate 中的 `add_one` 函数。打开 `adder/src/main.rs` 文件并将 `main` 函数更新为示例 14-7 所示的样子。

**文件名**：`adder/src/main.rs`

```rust
use add_one;

fn main() {
    let num = 10;
    println!("Hello, world! {num} plus one is {}!", add_one::add_one(num));
}
```

**示例 14-7**：使用路径依赖的 crate 来调用 `add_one` 函数

让我们在顶层的 `add` 目录中运行 `cargo build` 来构建工作空间！

```console
$ cargo build
   Compiling add_one v0.1.0 (file:///projects/add/add_one)
   Compiling adder v0.1.0 (file:///projects/add/adder)
    Finished `dev` profile [unoptimized + debuginfo] target(s) in 0.32s
```

要运行工作空间的顶层目录中的二进制 crate，我们可以使用 `cargo run` 的 `-p` 参数并指定我们想运行的包名：

```console
$ cargo run -p adder
    Finished `dev` profile [unoptimized + debuginfo] target(s) in 0.00s
     Running `target/debug/adder`
Hello, world! 10 plus one is 11!
```

这会运行 `adder/src/main.rs` 中的代码，它依赖于 `add_one` crate。

<a id="sec-14.3.3"></a>

### 14.3.3 依赖外部包

注意工作空间只有一个在顶层包含所有成员 crate 依赖的 `Cargo.lock` 文件。这确保所有 crate 使用相同版本的依赖。如果我们添加 `rand` 包到 `adder` 和 `add_one` crate 的 `Cargo.toml` 文件中，Cargo 将解析为两个依赖使用相同的 `rand` 版本，并将该版本保存在一个 `Cargo.lock` 文件中。现在，让我们通过在 `add_one/Cargo.toml` 文件的 `[dependencies]` 小节中添加 `rand` crate 来使 `add_one` crate 使用 `rand` crate：

**文件名**：`add_one/Cargo.toml`

```toml
[dependencies]
rand = "0.10.1"
```

现在，我们可以将 `use rand;` 添加到 `add_one/src/lib.rs` 文件的顶部，并通过在 `add` 目录中运行 `cargo build` 来构建整个工作空间。我们会得到一个错误，因为我们没有在工作空间中引入 `rand` crate 来编译：

```console
$ cargo build
   Compiling add_one v0.1.0 (file:///projects/add/add_one)
warning: unused import: `rand`
 --> add_one/src/lib.rs:1:5
  |
1 | use rand;
  |     ^^^^
  |
  = note: `#[warn(unused_imports)]` on by default

warning: `add_one` (lib) generated 1 warning (run `cargo fix --lib -p add_one` to apply 1 suggestion)
   Compiling adder v0.1.0 (file:///projects/add/adder)
    Finished `dev` profile [unoptimized + debuginfo] target(s) in 0.26s
```

顶层的 `Cargo.lock` 文件现在包含了 `add_one` 对 `rand` 的依赖条目。然而，要实际在 `adder` crate 中使用 `rand` 的代码，我们需要将其添加到 `adder/Cargo.toml` 文件中的 `[dependencies]` 小节中。然后，Cargo 将解析 `adder` crate 的 `rand` 依赖，并将 `add_one` crate 的 `rand` 依赖解析为相同的版本。

工作空间中的所有 crate 不必须相互依赖。例如，我们可以在工作空间中添加一个使用 `rand` 的 `add_two`。然而，正如我们在[第 12 章](#sec-ch12)所做的那样，与其使用 `cargo new`，我们也可以在 `Cargo.toml` 的 `[workspace]` 小节中手动添加 `add_two`。让我们实现这一点；并添加包含类似 `adder` 主程序的 `add_two/Cargo.toml` 和 `add_two/src/main.rs`，并在 `Cargo.toml` 中将 `add_two` 指定为工作空间的成员：

**文件名**：`Cargo.toml`

```toml
[workspace]
resolver = "3"
members = ["adder", "add_one", "add_two"]
```

然而，在 `add_two` 的 `Cargo.toml` 中，我们会添加 `rand` 依赖外部包，就像 `add_one` 所做的那样。

<a id="sec-14.3.4"></a>

### 14.3.4 向工作空间添加测试

为了进一步说明，让我们为 `add_one` crate 中的 `add_one` 函数添加一个测试。打开 `add_one/src/lib.rs` 文件，添加使用 `add_one` 函数的测试模块。

**文件名**：`add_one/src/lib.rs`

```rust
pub fn add_one(x: i32) -> i32 {
    x + 1
}

#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn it_works() {
        assert_eq!(3, add_one(2));
    }
}
```

现在在顶层 `add` 目录中运行 `cargo test`。在像这样的工作空间中运行 `cargo test` 将运行工作空间中所有 crate 的测试：

```console
$ cargo test
   Compiling add_one v0.1.0 (file:///projects/add/add_one)
   Compiling adder v0.1.0 (file:///projects/add/adder)
    Finished `test` profile [unoptimized + debuginfo] target(s) in 0.15s
     Running unittests src/lib.rs (target/debug/deps/add_one-0aa5b8b8a7f3a5f4)

running 1 test
test tests::it_works ... ok

test result: ok. 1 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out; finished in 0.00s

     Running unittests src/main.rs (target/debug/deps/adder-2e0c9d9d80d4f7a8)

running 0 tests

test result: ok. 0 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out; finished in 0.00s

   Doc-tests add_one

running 0 tests

test result: ok. 0 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out; finished in 0.00s
```

输出的第一部分显示了 `add_one` crate 中 `it_works` 测试通过。下一部分显示了 `adder` crate 中零个测试运行，最后一部分显示了 `add_one` crate 中零个文档测试。

我们还可以通过在工作空间的顶层目录中使用 `-p` 参数并指定我们想测试的 crate 名称，来只运行一个特定 crate 的测试：

```console
$ cargo test -p add_one
    Finished `test` profile [unoptimized + debuginfo] target(s) in 0.00s
     Running unittests src/lib.rs (target/debug/deps/add_one-0aa5b8b8a7f3a5f4)

running 1 test
test tests::it_works ... ok

test result: ok. 1 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out; finished in 0.00s

   Doc-tests add_one

running 0 tests

test result: ok. 0 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out; finished in 0.00s
```

这个输出只显示了 `add_one` crate 的测试运行。

如果你决定发布工作空间中的 crate 到 crates.io，工作空间中的每个 crate 都将单独发布。与 `cargo test` 类似，我们可以使用 `cargo publish` 命令中的 `-p` 参数并指定要发布的 crate 名称来发布工作空间中的特定 crate。

作为额外练习，在一个工作空间中以类似的方式添加一个像 `add_one` 的 `add_two` crate！在工作空间中运行 `cargo test`，并运行 `cargo publish -p add_one` 来发布 `add_one` crate。

<a id="sec-14.4"></a>

## 14.4 使用 cargo install 安装二进制文件

`cargo install` 命令允许你在本地安装和使用二进制 crate。它并不是为了替换系统包，而是一个方便的方式，让 Rust 开发者安装他人已在 crates.io 上分享的工具。注意，你只能安装具有二进制目标（binary target）的包，也就是说，包中必须有一个 `src/main.rs` 文件或其他指定为二进制目标的文件，而不能安装只有库目标（library target）的包，因为库目标本身无法运行，而它应该被包含在其他程序中。

来自 `cargo install` 的所有二进制文件都存储在安装根目录的 `bin` 文件夹中。如果你使用 rustup 安装了 Rust，那么该目录是 `$HOME/.cargo/bin`。确保此目录在你的 `$PATH` 中，这样你就可以运行通过 `cargo install` 安装的程序。

在本章的上一部分，我们提到 crates.io 上的 `ripgrep` crate 的代码用于搜索文件。要安装它，在终端中运行以下命令：

```console
$ cargo install ripgrep
    Updating crates.io index
  Downloaded ripgrep v14.1.1
  Downloaded 1 crate (227.3 KB) in 0.42s
  Installing ripgrep v14.1.1
--snip--
   Compiling grep-searcher v1.1.16
   Compiling grep-regex v0.1.14
   Compiling grep-printer v0.2.1
   Compiling grep v0.3.2
   Compiling ripgrep v14.1.1
    Finished `release` profile [optimized] target(s) in 51.53s
  Installing /home/you/.cargo/bin/rg
   Installed package `ripgrep v14.1.1` (executable `rg`)
```

输出的倒数第二行显示了已安装的二进制文件的位置和名称，在本例中是 `rg`。如前所述，只要安装目录在你的 `$PATH` 中，你就可以运行 `rg --help` 并开始使用一个更快的搜索文件的工具！

<a id="sec-14.5"></a>

## 14.5 使用自定义命令扩展 Cargo

Cargo 被设计成你可以使用新的子命令来扩展它，而不必修改 Cargo 本身。只要你的 `$PATH` 中有一个名为 `cargo-something` 的二进制文件，你就可以像调用 Cargo 子命令一样调用 `cargo something` 来运行该二进制文件。像这样的自定义命令会列在 `cargo --list` 的输出中。能够使用 `cargo install` 安装扩展，然后像内置 Cargo 工具一样运行它们，是 Cargo 设计的一个超级方便的好处！

<a id="sec-14.6"></a>

## 14.6 总结

在本章中，你学到了 Cargo 和 crates.io 的一些高级特性。我们讨论过：

- 发布配置（release profile）自定义编译设置。
- 编写文档注释作为测试。
- 使用 `pub use` 在 crate 中组织公共 API。
- 将 crate 发布到 crates.io。
- 使用工作空间组织大型项目。
- 使用 `cargo install` 安装二进制文件。
- 使用自定义命令扩展 Cargo。

现在你已经了解了 Cargo 和 crates.io 的许多功能，你可以分享你的 Rust 代码并管理大型项目。在下一章中，我们将讨论一些更加高级的 Rust 语言特性，这些特性在你了解它们后会很有用。

[第 15 章](#sec-ch15)

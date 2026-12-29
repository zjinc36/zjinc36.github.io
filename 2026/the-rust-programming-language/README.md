# The Rust Programming Language（中文翻译）

## 前言（大前提）

> **本目录内容为个人自行翻译，仅供个人学习与工具书查询之用；翻译难免有不准之处，请多担待。**

本目录是 Steve Klabnik 与 Carol Nichols 所著 **《The Rust Programming Language》**
（Rust 官方教程，社区称 "the book"，共 21 章 + 附录 A–G）的完整中文翻译。
每章独立成一个 Markdown 文件，封面、前言、引言与附录按原书顺序编排。

## 目录结构

| 中文文件 | 原文 | 中文标题 |
| --- | --- | --- |
| [`00-封面与版权.md`](2026/the-rust-programming-language/00-封面与版权.md) | Cover and Copyright | 封面与版权 |
| [`01-前言.md`](2026/the-rust-programming-language/01-前言.md) | Preface | 前言 |
| [`02-引言.md`](2026/the-rust-programming-language/02-引言.md) | Introduction | 引言 |
| [`03-第1章-入门指南.md`](2026/the-rust-programming-language/03-第1章-入门指南.md) | Getting Started | 入门指南 |
| [`04-第2章-猜数字游戏.md`](2026/the-rust-programming-language/04-第2章-猜数字游戏.md) | Programming a Guessing Game | 猜数字游戏 |
| [`05-第3章-常见编程概念.md`](2026/the-rust-programming-language/05-第3章-常见编程概念.md) | Common Programming Concepts | 常见编程概念 |
| [`06-第4章-理解所有权.md`](2026/the-rust-programming-language/06-第4章-理解所有权.md) | Understanding Ownership | 理解所有权 |
| [`07-第5章-使用结构体组织相关数据.md`](2026/the-rust-programming-language/07-第5章-使用结构体组织相关数据.md) | Using Structs to Structure Related Data | 使用结构体组织相关数据 |
| [`08-第6章-枚举与模式匹配.md`](2026/the-rust-programming-language/08-第6章-枚举与模式匹配.md) | Enums and Pattern Matching | 枚举与模式匹配 |
| [`09-第7章-管理不断增长的项目.md`](2026/the-rust-programming-language/09-第7章-管理不断增长的项目.md) | Managing Growing Projects with Packages, Crates, and Modules | 管理不断增长的项目 |
| [`10-第8章-常用集合.md`](2026/the-rust-programming-language/10-第8章-常用集合.md) | Common Collections | 常用集合 |
| [`11-第9章-错误处理.md`](2026/the-rust-programming-language/11-第9章-错误处理.md) | Error Handling | 错误处理 |
| [`12-第10章-泛型、trait与生命周期.md`](2026/the-rust-programming-language/12-第10章-泛型、trait与生命周期.md) | Generic Types, Traits, and Lifetimes | 泛型、trait 与生命周期 |
| [`13-第11章-编写自动化测试.md`](2026/the-rust-programming-language/13-第11章-编写自动化测试.md) | Writing Automated Tests | 编写自动化测试 |
| [`14-第12章-一个输入输出项目.md`](2026/the-rust-programming-language/14-第12章-一个输入输出项目.md) | An I/O Project: Building a Command Line Program | 一个输入输出项目 |
| [`15-第13章-函数式语言特性.md`](2026/the-rust-programming-language/15-第13章-函数式语言特性.md) | Functional Language Features: Iterators and Closures | 函数式语言特性 |
| [`16-第14章-关于Cargo与crates.io的更多内容.md`](2026/the-rust-programming-language/16-第14章-关于Cargo与crates.io的更多内容.md) | More about Cargo and Crates.io | 关于 Cargo 与 crates.io 的更多内容 |
| [`17-第15章-智能指针.md`](2026/the-rust-programming-language/17-第15章-智能指针.md) | Smart Pointers | 智能指针 |
| [`18-第16章-无畏并发.md`](2026/the-rust-programming-language/18-第16章-无畏并发.md) | Fearless Concurrency | 无畏并发 |
| [`19-第17章-异步编程基础.md`](2026/the-rust-programming-language/19-第17章-异步编程基础.md) | Fundamentals of Asynchronous Programming: Async, Await, Futures, and Streams | 异步编程基础 |
| [`20-第18章-Rust中的面向对象编程特性.md`](2026/the-rust-programming-language/20-第18章-Rust中的面向对象编程特性.md) | Object-Oriented Programming Features of Rust | Rust 中的面向对象编程特性 |
| [`21-第19章-模式与匹配.md`](2026/the-rust-programming-language/21-第19章-模式与匹配.md) | Patterns and Matching | 模式与匹配 |
| [`22-第20章-高级特性.md`](2026/the-rust-programming-language/22-第20章-高级特性.md) | Advanced Features | 高级特性 |
| [`23-第21章-最终项目.md`](2026/the-rust-programming-language/23-第21章-最终项目.md) | Final Project: Building a Multithreaded Web Server | 最终项目 |
| [`24-附录A-关键字.md`](2026/the-rust-programming-language/24-附录A-关键字.md) | Keywords | 关键字 |
| [`25-附录B-运算符与符号.md`](2026/the-rust-programming-language/25-附录B-运算符与符号.md) | Operators and Symbols | 运算符与符号 |
| [`26-附录C-可派生trait.md`](2026/the-rust-programming-language/26-附录C-可派生trait.md) | Derivable Traits | 可派生 trait |
| [`27-附录D-实用开发工具.md`](2026/the-rust-programming-language/27-附录D-实用开发工具.md) | Useful Development Tools | 实用开发工具 |
| [`28-附录E-版本.md`](2026/the-rust-programming-language/28-附录E-版本.md) | Editions | 版本 |
| [`29-附录F-本书的译本.md`](2026/the-rust-programming-language/29-附录F-本书的译本.md) | Translations of the Book | 本书的译本 |
| [`30-附录G-Rust的构建方式与Nightly-Rust.md`](2026/the-rust-programming-language/30-附录G-Rust的构建方式与Nightly-Rust.md) | How Rust is Made and "Nightly Rust" | Rust 的构建方式与 "Nightly Rust" |

原书中的内存示意图（栈/堆布局、所有权转移、引用关系等）以等宽文本块（` ```text `）重绘，并在其后标注 `**图 x.y**：图注`，未使用位图截图。

## 翻译约定

- **章节层级**：原书章标题（如 `4. Understanding Ownership`）译为一级标题 `# 4. 理解所有权`；`x.y` 节译为二级标题 `## x.y ...`，其下 `x.y.z` 小节译为三级标题 `### x.y.z ...`，依次类推。每一章独立成篇，通过目录与交叉引用链接互相连接。
- **代码与示例**：Rust 代码与终端会话保持原样，仅翻译其中的说明性文字；终端输出（含编译错误信息）保留英文原文以便与真实运行结果对照。代码清单编号译为 `**示例 x.y**：……`。
- **术语**：统一使用业内通行译法，`trait`、`crate` 等 Rust 专有术语保留英文原文不译。
- **图表**：图标题译为 `**图 x.y**：……**`，表标题译为 `**表 x.y**：……**`，表格重建为 Markdown 表格。
- **提示框**：原书中的 `Note` 译为「注意」，以引用块形式保留。
- **注释**：代码中的注释保留英文原文。

## 版权

原书由 Steve Klabnik 与 Carol Nichols 编写，版权归 Rust 项目及原作者所有，原书版权声明与许可（MIT / Apache-2.0 双许可）见 [`00-封面与版权.md`](2026/the-rust-programming-language/00-封面与版权.md)。

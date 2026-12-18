[← 返回目录](2026/asm4-guide-zh/README.md)

# 目录

目录：[ASM4中文指南](2026/asm4-guide-zh/README.md)

# 10. 向后兼容

## 10.1 引言

与 Core API（核心 API）一样，ASM 4.0 在 Tree API（树 API）中引入了一种新机制，以便在未来的 ASM 版本中确保向后兼容性。然而，在这里这一特性同样无法仅由 ASM 自身来保证。它要求用户在编写自己的代码时遵循若干简单的指南。本章的目标就是介绍这些指南，并说明 ASM Tree API 内部用于确保向后兼容性的机制。

> 笔记：
>
> 先看这一章和第 5 章的关系：这一章是第 5 章的孪生章节，**第 5 章给 Core API 定向后兼容机制，第 10 章给 Tree API 定同一套机制。** 核心前提也照搬——向后兼容不能只靠 ASM 自身保证，需要你遵守几条指南。
>
> 先划清边界：**用 Tree API 写「类生成器」没有任何指南要遵守**（你从零建节点，不会遇到未知特性）；**只有「分析器/适配器」**（节点来自 `ClassReader.accept`，或你要覆写这些节点类）才需要往下读。
>
> 机制的落点是 `ClassNode` 构造器里的 **`api` 字段**：构造时声明 ASM 版本，之后填充、变换都按该版本的语义解释未知特性——与第 5 章「构造器传版本 + 遇未知特性抛错」的契约一脉相承。

## 10.2 指南

本节介绍使用 ASM Tree API 时必须遵循的指南，以确保你的代码在未来任何 ASM 版本中都保持有效（有效性的含义依据 5.1.1 节中定义的契约）。

首先，如果你使用 Tree API 编写类生成器，那么没有需要遵循的指南（与 Core API 一样）。你可以用任意构造器创建 `ClassNode` 及其他元素，并使用这些类的任意方法。

另一方面，如果你使用 Tree API 编写类分析器或类适配器，即如果你使用通过 `ClassReader.accept()` 直接或间接填充的 `ClassNode` 或其他类似类，或者如果你覆写这些类之一，那么你必须遵循下面介绍的若干指南。

> 笔记：
>
> 先看 10.2 的分界线：**生成器不用管指南，分析器和适配器必须管指南**。原因很直接：生成器从零创建节点，不会碰到未来版本才有的未知特性；分析器和适配器处理的是 `ClassReader.accept()` 填出来的节点，或者自己覆写节点类，才可能遇到这种问题。
>
> 由此得出后面三小节的顺序：先处理自己创建节点的基本规则，再处理继承节点类时的规则，最后把同样的区分推广到 `asm.util`、`asm.commons` 和 `asm.tree.analysis`。

### 10.2.1 基本规则

**创建类节点**

这里我们考虑的情况是：你创建一个 `ClassNode`，通过 `ClassReader` 填充它，然后分析或变换它，最后可选地用 `ClassWriter` 写出结果（其他节点类的讨论和指南是相同的；分析或变换由他人创建的 `ClassNode` 将在下一节讨论）。在这种情况下只有一条指南：

**指南 3**：要用 ASM 版本 X 的 Tree API 编写类分析器或适配器，请使用以该确切版本为参数的构造器来创建 `ClassNode`（而不是使用不带参数的默认构造器）。

这条指南的目的是：当通过 `ClassReader` 填充 `ClassNode` 时，一旦遇到未知特性（如向后兼容契约中所定义），就立即抛出错误。如果你不遵循这条指南，你的分析或变换代码可能在稍后遇到未知元素时失败，也可能虽然成功但产生错误的结果，因为它本不应该忽略这些未知元素。换言之，如果不遵循这条指南，契约的最后一条款可能无法得到保证。

这是如何实现的？在内部，ASM 4.0 中 `ClassNode` 的实现如下（这里我们复用 5.1.2 节的示例）：

```java
public class ClassNode extends ClassVisitor {
    public ClassNode() {
        super(ASM4, null);
    }
    public ClassNode(int api) {
        super(api, null);
    }
    ...
    public void visitSource(String source, String debug) {
        // 将 source 和 debug 存入本地字段 ...
    }
}
```

在 ASM 5.0 中，这段代码变成：

```java
public class ClassNode extends ClassVisitor {
    ...
    public void visitSource(String source, String debug) {
        if (api < ASM5) {
            // 将 source 和 debug 存入本地字段 ...
        } else {
            visitSource(null, source, debug);
        }
    }
    public void visitSource(Sring author, String source, String debug) {
        if (api < ASM5) {
            if (author == null)
                visitSource(source, debug);
            else
                throw new RuntimeException();
        } else {
            // 将 author、source 和 debug 存入本地字段 ...
        }
    }
    public void visitLicense(String license) {
        if (api < ASM5) throw new RuntimeException();
        // 将 license 存入本地字段 ...
    }
}
```

如果你使用 ASM 4.0，创建 `ClassNode(ASM4)` 不会做任何特殊的事情。但如果你升级到 ASM 5.0 而不修改你的代码，你会得到一个 5.0 版的 `ClassNode`，其 `api` 字段为 `ASM4 < ASM5`。于是很容易看出，如果输入类包含非 null 的 `author` 或 `license` 属性，那么通过 `ClassReader` 填充该 `ClassNode` 将会失败，正如我们的契约所定义的那样。如果你同时也升级自己的代码，把 `api` 字段改为 `ASM5`，并更新其余代码以考虑这些新属性，那么在填充该节点时就不会抛出任何错误。

注意，5.0 版 `ClassNode` 的代码与 5.0 版 `ClassVisitor` 的代码非常相似。这样做是为了在你定义 `ClassNode` 的子类时保证正确的语义（与 `ClassVisitor` 的子类类似——参见 10.2.2 节）。

> 笔记：
>
> 先看指南 3 的正文：它只有一句话，重点全在它下面的实现里。对照看 4.0 版和 5.0 版的 `ClassNode`：**5.0 版每个 visit 方法开头都先检查 `api < ASM5`**——版本不够就走旧语义，够高才走新语义；新增的 `visitLicense` 在旧版本里直接抛错。
>
> 由此明白指南 3 为什么能提前兜底：**你用 `new ClassNode(ASM4)` 构造，升级到 ASM 5.0 而不改代码时，`api` 字段仍是 `ASM4 < ASM5`，于是输入类一旦含 `author`/`license` 这类新属性，填充就会按契约抛错**，而不是悄悄丢失数据。这与 5.1.2 节 `ClassVisitor` 的写法几乎一模一样——两处是刻意保持对称的。

**使用已有的类节点**

如果你的类分析器或适配器接收到的是由他人创建的 `ClassNode`，那么你无法确定创建它时传给其构造器的是哪个 ASM 版本（如果有的话）。你可以自己检查 `api` 字段，但如果你发现该版本高于你所支持的版本，简单地拒绝这个类就过于保守了。的确，有可能这个类并不包含任何未知特性。另一方面，你又无法测试未知特性是否存在（在我们的示例场景中，在编写 ASM 4.0 的代码时，你如何测试未知的 `license` 字段不存在于你的 `ClassNode` 中呢？因为在此阶段你并不知道将来会添加这样一个字段）。`ClassNode.check()` 方法正是为解决这个问题而设计的。由此得到下面这条指南：

**指南 4**：要用 ASM 版本 X 的 Tree API 编写类分析器或适配器，并且使用的是由他人创建的 `ClassNode`，请在以任何方式使用该 `ClassNode` 之前，先以该确切版本为参数调用它的 `check()` 方法。

其目的与指南 3 相同：如果不遵循这条指南，契约的最后一条款可能无法得到保证。这是如何实现的？在内部，ASM 4.0 中 `check` 方法的实现如下：

```java
public class ClassNode extends ClassVisitor {
    ...
    public void check(int api) {
        // 无需做任何事
    }
}
```

在 ASM 5.0 中，这段代码变成：

```java
public class ClassNode extends ClassVisitor {
    ...
    public void check(int api) {
        if (api < ASM5 && (author != null || license != null)) {
            throw new RuntimeException();
        }
    }
}
```

如果你的代码是为 ASM 4.0 编写的，并且你拿到的是一个 4.0 版的 `ClassNode`，其 `api` 字段为 `ASM4`，那么不会有任何问题，`check` 什么也不做。但如果你拿到的是一个 5.0 版的 `ClassNode`，那么 `check(ASM4)` 方法将在此节点确实包含非 null 的 `author` 或 `license` 时失败，即当它包含在 ASM 4.0 中未知的新特性时失败。

> 笔记：
>
> 先看指南 4 解决的两难：拿到别人创建的 `ClassNode`，**不能只看 `api` 字段就拒绝**——版本高不代表一定含未知特性；**但又没法测试未知特性**（你此刻根本不知道未来会加什么字段）。所以 `check(api)` 把「该版本不该出现的特性」的检查集中到一处：使用时先 `check(ASM4)`，节点确实含 `license` 这类新特性才抛错。
>
> 由此得出与 Core 的对照：**Core 靠「构造器传版本 + visit 方法内版本分支」（第 5 章），Tree 靠「构造器传版本（指南 3）或事后 `check`（指南 4）」**——两条路最终都落到同一句契约：遇到未知特性立即抛错，不给「悄悄成功但结果错误」留机会。

> **注意**：这条指南在你自行创建 `ClassNode` 时也可以使用。此时你不需要遵循指南 3，即不需要在 `ClassNode` 的构造器中指定 ASM 版本。检查将改为在 `check` 方法中进行（但这可能比在填充 `ClassNode` 时更早地进行检查效率更低）。

### 10.2.2 继承规则

如果你想要提供 `ClassNode` 或其他类似节点类的子类，那么指南 1 和指南 2 适用。注意，在一种经常使用的特殊情况下，即覆写了 `visitEnd()` 方法的 `MethodNode` 匿名子类：

```java
class MyClassVisitor extends ClassVisitor {
    ...
    public MethodVisitor visitMethod(...) {
        final MethodVisitor mv = super.visitMethod(...);
        if (mv != null) {
            return new MethodNode(ASM4) {
                public void visitEnd() {
                    // 执行一次变换
                    accept(mv);
                }
            }
        }
        return mv;
    }
}
```

那么指南 2 会自动得到满足（这个匿名类虽然没有被显式声明为 `final`，但无法被覆写）。你只需遵循指南 3，即在 `MethodNode` 的构造器中指定一个 ASM 版本（或者遵循指南 4，即在执行变换之前调用 `check(ASM4)`）。

> 笔记：
>
> 先看 10.2.2 的关键词是「子类」。只要你提供 `ClassNode` 或类似节点类的子类，第 5 章的指南 1 和指南 2 就回来生效：构造器要声明 ASM 版本，访问者继承要避免被继续覆写破坏语义。
>
> 再看这里给出的常见例外：覆写 `visitEnd()` 的 `MethodNode` 匿名子类虽然没写 `final`，但外部已经无法再继承它，所以指南 2 自动满足。由此得出实际要求：给 `MethodNode(ASM4)` 传版本，或者变换前先 `check(ASM4)`。

### 10.2.3 其他包

`asm.util` 和 `asm.commons` 中的类，每个构造器都有两个变体：一个带 ASM 版本参数，一个不带。

如果你只是想按原样实例化并使用 `asm.util` 中的 `ASMifier`、`Textifier` 或 `CheckXxxAdapter` 类，或 `asm.commons` 包中的任何类，那么你可以用不带 ASM 版本参数的构造器来实例化它们。你也可以使用带 ASM 版本参数的构造器，但这会不必要地把这些组件限制在指定的 ASM 版本上（而使用无参构造器等价于说「使用最新的 ASM 版本」）。这就是为什么使用 ASM 版本参数的构造器被声明为 `protected`。

另一方面，如果你想覆写 `asm.util` 中的 `ASMifier`、`TextifierVisitor` 或 `CheckXxxAdapter` 类，或 `asm.commons` 包中的任何类，那么指南 1 和指南 2 适用。特别地，你的构造器必须用你想使用的 ASM 版本作为参数调用 `super(...)`。

最后，如果你想使用 `asm.tree.analysis` 中的 `Interpreter` 类或其子类，还是想覆写它们，也必须做同样的区分。另请注意，在使用 analysis 包之前，你必须创建一个 `MethodNode` 或从他人那里获取一个，并且在这里必须遵循指南 3 和指南 4，然后才能把该节点传给 `Analyzer`。

> 笔记：
>
> 先看 10.2.3 其实只讲一个判断：**你是直接使用，还是要覆写它**。直接使用 `ASMifier`、`Textifier`、`CheckXxxAdapter` 或 `asm.commons` 的类时，可以用无参构造器，等价于使用最新 ASM 版本；一旦要覆写，就按指南 1 和 2，在自己的构造器里用目标 ASM 版本调用 `super(...)`。
>
> 再看 analysis 包的补充：`Analyzer` 处理的是 `MethodNode`，所以在把节点交给它之前，还要先按指南 3 或指南 4 确认这个节点对你的 ASM 版本是安全的。

## 附加

### Core 与 Tree 的版本检查对比（仅供对照，不要求运行）

```java
// 第 5 章 · Core API：覆写 visit 方法前，按 api 字段分流
public class MyAdapter extends ClassVisitor {
    public MyAdapter(int api, ClassVisitor cv) { super(api, cv); }

    @Override
    public void visitSource(String source, String debug) {
        if (api < Opcodes.ASM5) {
            // 旧语义：source、debug 直接收入字段
        } else {
            // 新语义：多出的 author 参数走 visitSource(author, source, debug)
        }
    }
}

// 第 10 章 · Tree API：两条指南对应两种节点来源
ClassNode cn = new ClassNode(Opcodes.ASM4); // 指南 3：自己创建的节点，构造器带版本
cr.accept(cn, 0);                           // 填充时遇未知特性即抛错

ClassNode other = ...;                      // 他人创建的节点
other.check(Opcodes.ASM4);                  // 指南 4：使用前先检查，含未知特性才抛错
```

对比小结：Core 把版本检查内建在每个 visit 方法里，Tree 则把它放在构造器（指南 3）或 `check()`（指南 4）两处；两者的目标都是 5.1.1 节那条契约——遇到未知特性立即抛错。

> 笔记：
>
> 先看这段附加代码的对照关系：Core 一边把版本判断写进 `visitSource`，Tree 一边把版本判断分成两条路径——自己创建节点时用 `new ClassNode(Opcodes.ASM4)`，拿到别人节点时用 `other.check(Opcodes.ASM4)`。
>
> 由此得出整章的收束：不管是 Core 还是 Tree，版本参数都不是装饰，它是在告诉 ASM「我的代码只理解到这个版本」，好让未知特性尽早失败。

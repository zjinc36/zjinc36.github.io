# Java SE 安全编码指南（中文翻译）

## 前言（大前提）

> **本目录内容为个人自行翻译，仅供个人学习与工具书查询之用；翻译难免有不准之处，请多担待。**

本目录是 Oracle 官方 **[《Secure Coding Guidelines for Java SE》](https://www.oracle.com/java/technologies/javase/seccodeguide.html)**（文档版本 11.1，最后更新：2026 年 11 月）的完整中文翻译，按原文章节组织为 Markdown 文件。

原文来源：<https://www.oracle.com/java/technologies/javase/seccodeguide.html>

## 目录结构

| 文件                                                         | 对应章节                                               | 原文地址                                                                                        |
| ------------------------------------------------------------ | ------------------------------------------------------ | ----------------------------------------------------------------------------------------------- |
| [`00-引言与基础.md`](2026/javaSE-secure-coding-guidelines-zh/00-引言与基础.md)                       | Introduction、0 Fundamentals（准则 0-0 ~ 0-8）         | <https://www.oracle.com/java/technologies/javase/seccodeguide.html#introduction>                |
| [`01-拒绝服务.md`](2026/javaSE-secure-coding-guidelines-zh/01-拒绝服务.md)                           | 1 Denial of Service（准则 1-1 ~ 1-5）                  | <https://www.oracle.com/java/technologies/javase/seccodeguide.html#1>                           |
| [`02-机密信息.md`](2026/javaSE-secure-coding-guidelines-zh/02-机密信息.md)                           | 2 Confidential Information（准则 2-1 ~ 2-3）           | <https://www.oracle.com/java/technologies/javase/seccodeguide.html#2>                           |
| [`03-注入与包含.md`](2026/javaSE-secure-coding-guidelines-zh/03-注入与包含.md)                       | 3 Injection and Inclusion（准则 3-1 ~ 3-9）            | <https://www.oracle.com/java/technologies/javase/seccodeguide.html#3>                           |
| [`04-可访问性与可扩展性.md`](2026/javaSE-secure-coding-guidelines-zh/04-可访问性与可扩展性.md)       | 4 Accessibility and Extensibility（准则 4-1 ~ 4-6）    | <https://www.oracle.com/java/technologies/javase/seccodeguide.html#4>                           |
| [`05-输入验证.md`](2026/javaSE-secure-coding-guidelines-zh/05-输入验证.md)                           | 5 Input Validation（准则 5-1 ~ 5-4）                   | <https://www.oracle.com/java/technologies/javase/seccodeguide.html#5>                           |
| [`06-可变性.md`](2026/javaSE-secure-coding-guidelines-zh/06-可变性.md)                               | 6 Mutability（准则 6-1 ~ 6-12）                        | <https://www.oracle.com/java/technologies/javase/seccodeguide.html#6>                           |
| [`07-对象构造.md`](2026/javaSE-secure-coding-guidelines-zh/07-对象构造.md)                           | 7 Object Construction（准则 7-1 ~ 7-5）                | <https://www.oracle.com/java/technologies/javase/seccodeguide.html#7>                           |
| [`08-序列化与反序列化.md`](2026/javaSE-secure-coding-guidelines-zh/08-序列化与反序列化.md)           | 8 Serialization and Deserialization（准则 8-1 ~ 8-6）  | <https://www.oracle.com/java/technologies/javase/seccodeguide.html#8>                           |
| [`09-访问控制.md`](2026/javaSE-secure-coding-guidelines-zh/09-访问控制.md)                           | 9 Access Control（准则 9-1 ~ 9-20）                    | <https://www.oracle.com/java/technologies/javase/seccodeguide.html#9>                           |
| [`10-结论与参考.md`](2026/javaSE-secure-coding-guidelines-zh/10-结论与参考.md)                       | Conclusion、References                                 | <https://www.oracle.com/java/technologies/javase/seccodeguide.html#conclusion>                  |
| [`11-附录A-JNI的防御性使用.md`](2026/javaSE-secure-coding-guidelines-zh/11-附录A-JNI的防御性使用.md) | Appendix A: Defensive use of the JNI（JNI-1 ~ JNI-10） | <https://www.oracle.com/java/technologies/javase/seccodeguide.html#a>                           |
| [`12-尾注.md`](2026/javaSE-secure-coding-guidelines-zh/12-尾注.md)                                   | Endnotes                                               | <https://www.oracle.com/java/technologies/javase/seccodeguide.html#endnotes>                    |

## 翻译约定

- **章节层级**：原文 `###` 章标题译为二级标题 `##`；原文 `####` 准则标题译为三级标题 `###`，如 `### 准则 0-0 / FUNDAMENTALS-0：……`。
- **代码**：所有 Java 代码保持原样，仅翻译代码中的注释。
- **术语**：统一使用业内通行译法，关键术语首次出现时以「中文（English）」形式给出，例如「拒绝服务（Denial of Service）」「信任边界（trust boundary）」「调用方敏感（caller-sensitive）」「强封装（strong encapsulation）」。
- **表格与链接**：原文中的表格、代码块、脚注编号及外部链接均予以保留。

## 版权

原始文档版权归 Oracle 所有，详见 [Oracle 版权声明](https://www.oracle.com/legal/copyright.html)。

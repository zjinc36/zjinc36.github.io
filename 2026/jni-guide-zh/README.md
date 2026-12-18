# Java 本地接口规范（JNI 中文翻译）

## 前言（大前提）

> **本目录内容为个人自行翻译，仅供个人学习与工具书查询之用；翻译难免有不准之处，请多担待。**

本目录是 Oracle 官方 **[《Java Native Interface Specification》](https://docs.oracle.com/en/java/javase/17/docs/specs/jni/index.html)**（Java SE 17 版）的完整中文翻译，按原文章节组织为 Markdown 文件。

原文来源：<https://docs.oracle.com/en/java/javase/17/docs/specs/jni/>

## 目录结构

| 原文文件 | 对应章节 | 中文文件 |
| --- | --- | --- |
| [intro.html](https://docs.oracle.com/en/java/javase/17/docs/specs/jni/intro.html) | 第 1 章：简介（Introduction） | [`01-简介.md`](2026/jni-guide-zh/01-简介.md) |
| [design.html](https://docs.oracle.com/en/java/javase/17/docs/specs/jni/design.html) | 第 2 章：设计概览（Design Overview） | [`02-设计概览.md`](2026/jni-guide-zh/02-设计概览.md) |
| [types.html](https://docs.oracle.com/en/java/javase/17/docs/specs/jni/types.html) | 第 3 章：JNI 类型和数据结构（JNI Types and Data Structures） | [`03-类型与数据结构.md`](2026/jni-guide-zh/03-类型与数据结构.md) |
| [functions.html](https://docs.oracle.com/en/java/javase/17/docs/specs/jni/functions.html) | 第 4 章：JNI 函数（JNI Functions） | [`04-JNI函数.md`](2026/jni-guide-zh/04-JNI函数.md) |
| [invocation.html](https://docs.oracle.com/en/java/javase/17/docs/specs/jni/invocation.html) | 第 5 章：调用 API（The Invocation API） | [`05-调用API.md`](2026/jni-guide-zh/05-调用API.md) |

> 说明：Java SE 17 版的 JNI 规范是目前最新、最完整的官方规范，包含全部 5 章，覆盖了 Java 8 旧版 Guide 中的全部内容，并新增了 Module Operations（`GetModule`）等条目。

## 翻译约定

- **章节层级**：原文的章标题（如 `Chapter 1: Introduction`）译为一级标题 `# 第 1 章：简介`；`x.y` 节译为 `## ...`；`x.y.z` 小节译为 `### ...`。
- **代码**：所有 Java 代码、C/C++ 代码与函数表定义均保持原样，仅翻译代码中的注释。
- **术语**：统一使用业内通行译法，关键术语首次出现时以「中文（English）」形式给出，例如「本地方法（native method）」「调用接口（Invocation API）」「调用方敏感（caller-sensitive）」。
- **API 参考字段**：第 4 章的参考条目中，`LINKAGE`、`PARAMETERS`、`RETURNS`、`THROWS`、`SINCE` 分别译为「链接」「参数」「返回值」「抛出」「起始版本」。
- **表格与链接**：原文中的表格、`<type>`/`<PrimitiveType>` 等占位形式以及面向原文的锚点链接均予以保留。

## 版权

原始文档版权归 Oracle 所有，详见 [Oracle 版权声明](https://docs.oracle.com/en/java/javase/17/legal/copyright.html)。

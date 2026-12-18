# Adobe PDF Reference 1.7（第六版）中文翻译

## 前言（大前提）

> **本目录内容为个人自行翻译，仅供个人学习与工具书查询之用；翻译难免有不准之处，请多担待。**

本目录是 Adobe Systems 所著 **《PDF Reference, sixth edition: Adobe Portable Document Format version 1.7》**
（November 2006，共 1310 页）的完整中文翻译。第 1–10 章每章合并为一个 Markdown 文件，前言、附录等按原书顺序编排。

## 目录结构

| 中文文件 | 原文 | 中文标题 | 原书页码 |
| --- | --- | --- | --- |
| [`00-封面与版权.md`](2026/pdf-reference-1-7-zh/00-封面与版权.md) | Cover and Copyright | 封面与版权 | 1–4 |
| [`01-前言.md`](2026/pdf-reference-1-7-zh/01-前言.md) | Preface | 前言 | 23–24 |
| [`02-第1章-引言.md`](2026/pdf-reference-1-7-zh/02-第1章-引言.md) | Introduction | 引言 | 25–32 |
| [`03-第2章-概述.md`](2026/pdf-reference-1-7-zh/03-第2章-概述.md) | Overview | 概述 | 33–46 |
| [`04-第3章-语法.md`](2026/pdf-reference-1-7-zh/04-第3章-语法.md) | Syntax | 语法 | 47–192 |
| [`05-第4章-图形.md`](2026/pdf-reference-1-7-zh/05-第4章-图形.md) | Graphics | 图形 | 193–386 |
| [`06-第5章-文本.md`](2026/pdf-reference-1-7-zh/06-第5章-文本.md) | Text | 文本 | 387–476 |
| [`07-第6章-渲染.md`](2026/pdf-reference-1-7-zh/07-第6章-渲染.md) | Rendering | 渲染 | 477–512 |
| [`08-第7章-透明度.md`](2026/pdf-reference-1-7-zh/08-第7章-透明度.md) | Transparency | 透明度 | 513–576 |
| [`09-第8章-交互特性.md`](2026/pdf-reference-1-7-zh/09-第8章-交互特性.md) | Interactive Features | 交互特性 | 577–754 |
| [`10-第9章-多媒体特性.md`](2026/pdf-reference-1-7-zh/10-第9章-多媒体特性.md) | Multimedia Features | 多媒体特性 | 755–840 |
| [`11-第10章-文档交换.md`](2026/pdf-reference-1-7-zh/11-第10章-文档交换.md) | Document Interchange | 文档交换 | 841–984 |
| [`12-附录A-操作符汇总.md`](2026/pdf-reference-1-7-zh/12-附录A-操作符汇总.md) | Operator Summary | 操作符汇总 | 985–988 |
| [`13-附录B-Type-4-函数中的操作符.md`](2026/pdf-reference-1-7-zh/13-附录B-Type-4-函数中的操作符.md) | Operators in Type 4 Functions | Type 4 函数中的操作符 | 989–990 |
| [`14-附录C-实现限制.md`](2026/pdf-reference-1-7-zh/14-附录C-实现限制.md) | Implementation Limits | 实现限制 | 991–994 |
| [`15-附录D-字符集与编码.md`](2026/pdf-reference-1-7-zh/15-附录D-字符集与编码.md) | Character Sets and Encodings | 字符集与编码 | 995–1018 |
| [`16-附录E-PDF-名称注册表.md`](2026/pdf-reference-1-7-zh/16-附录E-PDF-名称注册表.md) | PDF Name Registry | PDF 名称注册表 | 1019–1020 |
| [`17-附录F-线性化-PDF.md`](2026/pdf-reference-1-7-zh/17-附录F-线性化-PDF.md) | Linearized PDF | 线性化 PDF | 1021–1056 |
| [`18-附录G-PDF-文件示例.md`](2026/pdf-reference-1-7-zh/18-附录G-PDF-文件示例.md) | Example PDF Files | PDF 文件示例 | 1057–1094 |
| [`19-附录H-兼容性与实现说明.md`](2026/pdf-reference-1-7-zh/19-附录H-兼容性与实现说明.md) | Compatibility and Implementation Notes | 兼容性与实现说明 | 1095–1130 |
| [`20-附录I-对象摘要的计算.md`](2026/pdf-reference-1-7-zh/20-附录I-对象摘要的计算.md) | Computation of Object Digests | 对象摘要的计算 | 1131–1138 |
| [`21-彩色图版.md`](2026/pdf-reference-1-7-zh/21-彩色图版.md) | Color Plates | 彩色图版 | — |
| [`22-参考文献.md`](2026/pdf-reference-1-7-zh/22-参考文献.md) | Bibliography | 参考文献 | — |

`images/` 目录保存了原书全部插图的截图（98 幅编号插图 + 20 幅彩色图版），正文中编号插图通过 Markdown 图片语法引用 `images/figure-x.y.png`，彩色图版引用 `images/plate-NN.png`。原书末尾的索引（Index，第 1159–1310 页）为英文关键词索引，未作翻译。

## 翻译约定

- **章节层级**：原书章标题（如 `4. Graphics`）译为一级标题 `# 4. 图形`；`x.y` 节译为二级标题 `## x.y ...`，其下 `x.y.z` 小节译为三级标题 `### x.y.z ...`，依次类推。每一章独立成篇，通过目录与交叉引用链接互相连接。
- **代码与示例**：PDF 语法示例、十六进制转储与程序代码保持原样，仅翻译其中的说明性注释。
- **术语**：统一使用业内通行译法，关键术语首次出现时以「中文（English）」形式给出，例如「颜色空间（color space）」「批注（annotation）」「操作符（operator）」。
- **图表**：图标题译为 `**图 x.y：……**`，并在其下方嵌入原图截图；表标题译为 `**表 x.y：……**`，表格重建为 Markdown 表格或等宽文本块。
- **页码**：正文中出现的原书页码引用（如「第 238 页」）保留，便于与英文原版对照；章节与图表交叉引用已添加页内或跨文件锚点。
- **脚注与说明**：原书中的 `Note` 译为「注意」，`Implementation Note` 译为「实现说明」，以引用块形式保留。

## 版权

原书版权归 Adobe Systems Incorporated 所有。原书版权声明与免责声明见 [`00-封面与版权.md`](2026/pdf-reference-1-7-zh/00-封面与版权.md)。

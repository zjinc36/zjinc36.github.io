[← 返回目录](2026/pdf-reference-1-7-zh/README.md)

<a id="sec-G"></a>

# 附录 G：PDF 文件示例

本附录给出若干示例，展示实际 PDF 文件的结构：

- 一个最小文件，可用作创建其他 PDF 文件的起点（也是后续示例的基础）
- 一个展示文本字符串（经典的“Hello World”）的简单示例，以及一个绘制直线和形状的简单图形示例
- 一个 PDF 文件片段，说明大型文档的页面树结构；类似地，还有两个片段说明大纲层次结构
- 一个示例，展示某个 PDF 文件在多次更新后的结构，说明多个主体节、交叉引用节和文件尾

> **注意：** 示例中流对象的 Length 值以及交叉引用表中的字节地址不一定准确。

<a id="sec-G.1"></a>

## G.1 最小 PDF 文件

示例 G.1 是一个不绘制任何内容的 PDF 文件；它几乎是最小的可接受 PDF 文件。之所以不是严格意义上的最小可接受文件，是因为它包含一个计数为零的大纲字典（文档目录中的 Outlines，这种情况下通常会省略该对象）、一个页面内容流（页面对象中的 Contents）以及一个包含 ProcSet 数组的资源字典（页面对象中的 Resources）。包含这些对象是为了使该文件可用作创建其他更真实 PDF 文件的起点。

[表 G.1](#tbl-G.1) 列出了该示例中的对象。

<a id="tbl-G.1"></a>

**表 G.1：最小示例中的对象**

| 对象编号 | 对象类型 |
| --- | --- |
| 1 | Catalog（文档目录） |
| 2 | Outlines（大纲字典） |
| 3 | Pages（页面树节点） |
| 4 | Page（页面对象） |
| 5 | 内容流 |
| 6 | 过程集数组 |

> **注意：** 以示例 G.1 作为创建其他文件的起点时，请记得按需更新 ProcSet 数组（见[第 10.1 节](2026/pdf-reference-1-7-zh/11-第10章-文档交换.md#sec-10.1)“过程集”）。此外，请记住交叉引用表条目可能需要带一个尾随空格（见[第 3.4.3 节](2026/pdf-reference-1-7-zh/04-第3章-语法.md#sec-3.4.3)“交叉引用表”）。

**示例 G.1**

```text
%PDF−1.4
1 0 obj
   << /Type /Catalog
      /Outlines 2 0 R
      /Pages 3 0 R
   >>
endobj

2 0 obj
   << /Type Outlines
      /Count 0
   >>
endobj

3 0 obj
   << /Type /Pages
      /Kids [ 4 0 R ]
      /Count 1
   >>
endobj

4 0 obj
   << /Type /Page
      /Parent 3 0 R
      /MediaBox [ 0 0 612 792 ]
      /Contents 5 0 R
      /Resources << /ProcSet 6 0 R >>
   >>
endobj

5 0 obj
   << /Length 35 >>
stream
… 页面标记操作符 …
endstream
endobj

6 0 obj
   [ /PDF ]
endobj

xref
0 7
0000000000 65535 f
0000000009 00000 n
0000000074 00000 n
0000000120 00000 n
0000000179 00000 n
0000000300 00000 n
0000000384 00000 n

trailer
    << /Size 7
       /Root 1 0 R
    >>
startxref
408
%%EOF
```

<a id="sec-G.2"></a>

## G.2 简单文本字符串示例

示例 G.2 是在前一个示例基础上构建的经典“Hello World”示例。它展示了一行文本，即字符串 Hello World，说明了字体以及若干与文本相关的 PDF 操作符的用法。该字符串以 24 磅的 Helvetica 显示。由于 Helvetica 是标准 14 字体之一，因此不需要字体描述符。

[表 G.2](#tbl-G.2) 列出了该示例中的对象。

<a id="tbl-G.2"></a>

**表 G.2：简单文本字符串示例中的对象**

| 对象编号 | 对象类型 |
| --- | --- |
| 1 | Catalog（文档目录） |
| 2 | Outlines（大纲字典） |
| 3 | Pages（页面树节点） |
| 4 | Page（页面对象） |
| 5 | 内容流 |
| 6 | 过程集数组 |
| 7 | Font（Type 1 字体） |

**示例 G.2**

```text
%PDF−1.4
1 0 obj
   << /Type /Catalog
      /Outlines 2 0 R
      /Pages 3 0 R
   >>
endobj

2 0 obj
   << /Type /Outlines
      /Count 0
   >>
endobj

3 0 obj
   << /Type /Pages
      /Kids [ 4 0 R ]
      /Count 1
   >>
endobj

4 0 obj
   << /Type /Page
      /Parent 3 0 R
      /MediaBox [ 0 0 612 792 ]
      /Contents 5 0 R
      /Resources << /ProcSet 6 0 R
                    /Font << /F1 7 0 R >>
                  >>
   >>
endobj

5 0 obj
   << /Length 73 >>
stream
    BT
       /F1 24 Tf
       100 100 Td
       ( Hello World ) Tj
    ET
endstream
endobj

6 0 obj
   [ /PDF /Text ]
endobj

7 0 obj
   << /Type /Font
      /Subtype /Type1
      /Name /F1
      /BaseFont /Helvetica
      /Encoding /MacRomanEncoding
   >>
endobj

xref
0 8
0000000000 65535 f
0000000009 00000 n
0000000074 00000 n
0000000120 00000 n
0000000179 00000 n
0000000364 00000 n
0000000466 00000 n
0000000496 00000 n

trailer
    << /Size 8
       /Root 1 0 R
    >>
startxref
625
%%EOF
```

<a id="sec-G.3"></a>

## G.3 简单图形示例

示例 G.3 绘制了一条细黑色线段、一条粗黑色虚线线段、一个填充并描边的矩形，以及一条填充并描边的三次贝塞尔曲线。[表 G.3](#tbl-G.3) 列出了该示例中的对象，[图 G.1](#fig-G.1) 显示了输出结果。（每个形状都有红色边框，矩形填充为浅蓝色。）

<a id="tbl-G.3"></a>

**表 G.3：简单图形示例中的对象**

| 对象编号 | 对象类型 |
| --- | --- |
| 1 | Catalog（文档目录） |
| 2 | Outlines（大纲字典） |
| 3 | Pages（页面树节点） |
| 4 | Page（页面对象） |
| 5 | 内容流 |
| 6 | 过程集数组 |

<a id="fig-G.1"></a>

**图 G.1：示例 G.3 的输出**

![图 G.1](images/figure-G.1.png)

**示例 G.3**

```text
%PDF−1.4
1 0 obj
   << /Type /Catalog
      /Outlines 2 0 R
      /Pages 3 0 R
   >>
endobj

2 0 obj
   << /Type /Outlines
      /Count 0
   >>
endobj

3 0 obj
   << /Type /Pages
      /Kids [ 4 0 R ]
      /Count 1
   >>
endobj

4 0 obj
   << /Type /Page
      /Parent 3 0 R
      /MediaBox [ 0 0 612 792 ]
      /Contents 5 0 R
      /Resources << /ProcSet 6 0 R >>
   >>
endobj

5 0 obj
   << /Length 883 >>
stream
   % 使用默认线宽绘制一条黑色线段。
   150 250 m
   150 350 l
   S

   % 绘制一条更粗的虚线线段。
   4 w                        % 将线宽设为 4 磅
   [4 6] 0 d                  % 将虚线模式设为 4 个单位实线、6 个单位空白
   150 250 m
   400 250 l
   S

   [] 0 d                     % 将虚线模式重置为实线
   1 w                        % 将线宽重置为 1 个单位

   % 绘制一个带 1 个单位红色边框的矩形，填充为浅蓝色。
   1.0 0.0 0.0 RG             % 描边颜色为红色
   0.5 0.75 1.0 rg            % 填充颜色为浅蓝色
   200 300 50 75 re
   B

   % 绘制一条填充为灰色并具有彩色边框的曲线。
   0.5 0.1 0.2 RG
   0.7 g
   300 300 m
   300 400 400 400 400 300 c
   b
endstream
endobj

6 0 obj
   [ /PDF ]
endobj

xref
0 7
0000000000 65535 f
0000000009 00000 n
0000000074 00000 n
0000000120 00000 n
0000000179 00000 n
0000000300 00000 n
0000001532 00000 n

trailer
    << /Size 7
       /Root 1 0 R
    >>
startxref
1556
%%EOF
```

<a id="sec-G.4"></a>

## G.4 页面树示例

示例 G.4 是一个 PDF 文件片段，说明大型文档的页面树结构。它包含一个 62 页文档的页面树节点。[图 G.2](#fig-G.2) 显示了该页面树的结构。图中的数字是与示例中对象相对应的对象编号。

<a id="fig-G.2"></a>

**图 G.2：示例 G.4 的页面树**

![图 G.2](images/figure-G.2.png)

**示例 G.4**

```text
337 0 obj
   << /Type /Pages
      /Kids [ 335 0 R
               336 0 R
             ]
      /Count 62
   >>
endobj

335 0 obj
   << /Type /Pages
      /Parent 337 0 R
      /Kids [ 4 0 R
               43 0 R
               77 0 R
               108 0 R
               139 0 R
               170 0 R
             ]
      /Count 36
   >>
endobj

336 0 obj
   << /Type /Pages
      /Parent 337 0 R
      /Kids [ 201 0 R
               232 0 R
               263 0 R
               294 0 R
               325 0 R
             ]
      /Count 26
   >>
endobj

4 0 obj
   << /Type /Pages
      /Parent 335 0 R
      /Kids [ 3 0 R
               16 0 R
               21 0 R
               26 0 R
               31 0 R
               37 0 R
             ]
      /Count 6
   >>
endobj

43 0 obj
   << /Type /Pages
      /Parent 335 0 R
      /Kids [ 42 0 R
               48 0 R
               53 0 R
               58 0 R
               63 0 R
               70 0 R
             ]
      /Count 6
   >>
endobj

77 0 obj
   << /Type /Pages
      /Parent 335 0 R
      /Kids [ 76 0 R
               82 0 R
               87 0 R
               92 0 R
               97 0 R
               102 0 R
             ]
      /Count 6
   >>
endobj

108 0 obj
   << /Type /Pages
      /Parent 335 0 R
      /Kids [ 107 0 R
               113 0 R
               118 0 R
               123 0 R
               128 0 R
               133 0 R
             ]
      /Count 6
   >>
endobj

139 0 obj
   << /Type /Pages
      /Parent 335 0 R
      /Kids [ 138 0 R
               144 0 R
               149 0 R
               154 0 R
               159 0 R
               164 0 R
             ]
      /Count 6
   >>
endobj

170 0 obj
   << /Type /Pages
      /Parent 335 0 R
      /Kids [ 169 0 R
               175 0 R
               180 0 R
               185 0 R
               190 0 R
               195 0 R
             ]
      /Count 6
   >>
endobj

201 0 obj
   << /Type /Pages
      /Parent 336 0 R
      /Kids [ 200 0 R
               206 0 R
               211 0 R
               216 0 R
               221 0 R
               226 0 R
             ]
      /Count 6
   >>
endobj

232 0 obj
   << /Type /Pages
      /Parent 336 0 R
      /Kids [ 231 0 R
               237 0 R
               242 0 R
               247 0 R
               252 0 R
               257 0 R
             ]
      /Count 6
   >>
endobj

263 0 obj
   << /Type /Pages
      /Parent 336 0 R
      /Kids [ 262 0 R
               268 0 R
               273 0 R
               278 0 R
               283 0 R
               288 0 R
             ]
      /Count 6
   >>
endobj

294 0 obj
   << /Type /Pages
      /Parent 336 0 R
      /Kids [ 293 0 R
               299 0 R
               304 0 R
               309 0 R
               314 0 R
               319 0 R
             ]
      /Count 6
   >>
endobj

325 0 obj
   << /Type /Pages
      /Parent 336 0 R
      /Kids [ 324 0 R
               330 0 R
             ]
      /Count 2
   >>
endobj
```

<a id="sec-G.5"></a>

## G.5 大纲层次结构示例

本节取自某个 PDF 文件，说明具有六个条目的大纲层次结构。示例 G.5 展示了所有条目均打开时的大纲，如[图 G.3](#fig-G.3) 所示。

<a id="fig-G.3"></a>

**图 G.3：示例 G.5 中所显示的文档大纲**

![图 G.3](images/figure-G.3.png)

**示例 G.5**

```text
21 0 obj
   << /Type /Outlines
      /First 22 0 R
      /Last 29 0 R
      /Count 6
   >>
endobj

22 0 obj
   << /Title ( Document )
      /Parent 21 0 R
      /Next 29 0 R
      /First 25 0 R
      /Last 28 0 R
      /Count 4
      /Dest [ 3 0 R /XYZ 0 792 0 ]
   >>
endobj

25 0 obj
   << /Title ( Section 1 )
      /Parent 22 0 R
      /Next 26 0 R
      /Dest [ 3 0 R /XYZ null 701 null ]
   >>
endobj

26 0 obj
   << /Title ( Section 2 )
      /Parent 22 0 R
      /Prev 25 0 R
      /Next 28 0 R
      /First 27 0 R
      /Last 27 0 R
      /Count 1
      /Dest [ 3 0 R /XYZ null 680 null ]
   >>
endobj

27 0 obj
   << /Title ( Subsection 1 )
      /Parent 26 0 R
      /Dest [ 3 0 R /XYZ null 670 null ]
   >>
endobj

28 0 obj
   << /Title ( Section 3 )
      /Parent 22 0 R
      /Prev 26 0 R
      /Dest [ 7 0 R /XYZ null 500 null ]
   >>
endobj

29 0 obj
   << /Title ( Summary )
      /Parent 21 0 R
      /Prev 22 0 R
      /Dest [ 8 0 R /XYZ null 199 null ]
   >>
endobj
```

示例 G.6 与示例 G.5 相同，只是显示时其中一个大纲条目已被关闭。大纲如[图 G.4](#fig-G.4) 所示。

<a id="fig-G.4"></a>

**图 G.4：示例 G.6 中所显示的文档大纲**

![图 G.4](images/figure-G.4.png)

**示例 G.6**

```text
21 0 obj
   << /Type /Outlines
      /First 22 0 R
      /Last 29 0 R
      /Count 5
   >>
endobj

22 0 obj
   << /Title ( Document )
      /Parent 21 0 R
      /Next 29 0 R
      /First 25 0 R
      /Last 28 0 R
      /Count 3
      /Dest [ 3 0 R /XYZ 0 792 0 ]
   >>
endobj

25 0 obj
   << /Title ( Section 1 )
      /Parent 22 0 R
      /Next 26 0 R
      /Dest [ 3 0 R /XYZ null 701 null ]
   >>
endobj

26 0 obj
   << /Title ( Section 2 )
      /Parent 22 0 R
      /Prev 25 0 R
      /Next 28 0 R
      /First 27 0 R
      /Last 27 0 R
      /Count −1
      /Dest [ 3 0 R /XYZ null 680 null ]
   >>
endobj

27 0 obj
   << /Title ( Subsection 1 )
      /Parent 26 0 R
      /Dest [ 3 0 R /XYZ null 670 null ]
   >>
endobj

28 0 obj
   << /Title ( Section 3 )
      /Parent 22 0 R
      /Prev 26 0 R
      /Dest [ 7 0 R /XYZ null 500 null ]
   >>
endobj

29 0 obj
   << /Title ( Summary )
      /Parent 21 0 R
      /Prev 22 0 R
      /Dest [ 8 0 R /XYZ null 199 null ]
   >>
endobj
```

<a id="sec-G.6"></a>

## G.6 更新示例

该示例展示了某个 PDF 文件在多次更新后的结构；它说明了多个主体节、交叉引用节和文件尾。此外，它还表明，对象一旦被赋予对象标识符，即使该对象被修改，也会一直保留该标识符，直到对象被删除。最后，该示例说明了已删除对象的交叉引用条目的重用，以及对象删除后生成号的递增。

原始文件即第 1058 页示例 G.1 中所示的文件。更新分为四个阶段，每个阶段后保存文件：

1. 添加四个文本批注。
2. 修改其中一个批注的文本。
3. 删除其中两个文本批注。
4. 添加三个文本批注。

后续各节显示每个阶段添加到文件中的片段。在整个示例中，对象以其对象标识符（由对象编号和生成号组成）来指称，而不像前面示例中那样仅用对象编号。这是必要的，因为该示例重用了对象编号；因此，这些编号所指的对象并不唯一。

> **注意：** 这些节中的表格只显示更新过程中被修改的对象。示例 G.1 中在更新期间未被改动的对象不显示。

<a id="sec-G.6.1"></a>

### G.6.1 阶段 1：添加四个文本批注

向初始文件添加四个文本批注并保存文件。[表 G.4](#tbl-G.4) 列出了此次更新涉及的对象。

<a id="tbl-G.4"></a>

**表 G.4：添加四个文本批注后的对象使用情况**

| 对象标识符 | 对象类型 |
| --- | --- |
| 4 0 | Page（页面对象） |
| 7 0 | 批注数组 |
| 8 0 | Annot（批注字典） |
| 9 0 | Annot（批注字典） |
| 10 0 | Annot（批注字典） |
| 11 0 | Annot（批注字典） |

示例 G.7 显示此次更新添加到文件中的行。页面对象被更新，因为已向其添加 Annots 条目。注意，文件的文件尾现在包含一个 Prev 条目，它指向文件中原来的交叉引用节，而文件尾末尾的 startxref 值指向由此次更新添加的交叉引用节。

**示例 G.7**

```text
4 0 obj
   << /Type /Page
      /Parent 3 0 R
      /MediaBox [ 0 0 612 792 ]
      /Contents 5 0 R
      /Resources << /ProcSet 6 0 R >>
      /Annots 7 0 R
   >>
endobj

7 0 obj
   [ 80R
     90R
     10 0 R
     11 0 R
   ]
endobj

8 0 obj
   << /Type /Annot
      /Subtype /Text
      /Rect [ 44 616 162 735 ]
      /Contents ( Text #1 )
      /Open true
   >>
endobj

9 0 obj
   << /Type /Annot
      /Subtype /Text
      /Rect [ 224 668 457 735 ]
      /Contents ( Text #2 )
      /Open false
   >>
endobj

10 0 obj
   << /Type /Annot
      /Subtype /Text
      /Rect [ 239 393 328 622 ]
      /Contents ( Text #3 )
      /Open true
   >>
endobj

11 0 obj
   << /Type /Annot
      /Subtype /Text
      /Rect [ 34 398 225 575 ]
      /Contents ( Text #4 )
      /Open false
   >>
endobj

xref
0 1
0000000000 65535 f
4 1
0000000632 00000 n
7 5
0000000810 00000 n
0000000883 00000 n
0000001024 00000 n
0000001167 00000 n
0000001309 00000 n

trailer
    << /Size 12
       /Root 1 0 R
       /Prev 408
    >>
startxref
1452
%%EOF
```

<a id="sec-G.6.2"></a>

### G.6.2 阶段 2：修改一个批注的文本

修改一个文本批注并保存文件。示例 G.8 显示此次更新添加到文件中的行。注意，文件现在包含对象标识符为 10 0 的对象（被修改的文本批注）的两个副本，并且添加的交叉引用节指向该对象较新的版本。该添加的交叉引用节包含一个子节，其中只有被修改对象的条目。此外，文件文件尾中的 Prev 条目已更新为指向前一阶段添加的交叉引用节，而文件尾末尾的 startxref 值指向新添加的交叉引用节。

**示例 G.8**

```text
10 0 obj
   << /Type /Annot
      /Subtype /Text
      /Rect [ 239 393 328 622 ]
      /Contents ( Modified Text #3 )
      /Open true
   >>
endobj

xref
0 1
0000000000 65535 f
10 1
0000001703 00000 n

trailer
    << /Size 12
       /Root 1 0 R
       /Prev 1452
    >>
startxref
1855
%%EOF
```

<a id="sec-G.6.3"></a>

### G.6.3 阶段 3：删除两个批注

删除两个文本批注并保存文件。[表 G.5](#tbl-G.5) 列出了被更新的对象。

<a id="tbl-G.5"></a>

**表 G.5：删除两个文本批注后的对象使用情况**

| 对象标识符 | 对象类型 |
| --- | --- |
| 7 0 | 批注数组 |
| 8 0 | Free |
| 9 0 | Free |

Annots 数组是此次更新中唯一写入的对象。它被更新是因为它现在少包含两个批注。

示例 G.9 显示保存文件时添加的行。注意，标识符为 8 0 和 9 0 的对象已被删除，这可以从它们在交叉引用节中的条目以关键字 f 结尾看出。

**示例 G.9**

```text
7 0 obj
   [ 10 0 R
     11 0 R
   ]
endobj

xref
0 1
0000000008 65535 f
7 3
0000001978 00000 n
0000000009 00001 f
0000000000 00001 f

trailer
    << /Size 12
       /Root 1 0 R
       /Prev 1855
    >>
startxref
2027
%%EOF
```

此阶段添加的交叉引用节包含四个条目，分别表示对象编号 0、Annots 数组以及两个被删除的文本批注。

- 对象编号 0 的交叉引用条目被更新，因为它是空闲条目链表的头，现在必须指向新释放的对象编号 8 的条目。对象编号 8 的条目指向对象编号 9 的条目（下一个空闲条目），而对象编号 9 的条目是交叉引用表中最后一个空闲条目，这由它指回对象编号 0 表明。
- 两个被删除文本批注的条目被标记为空闲，并具有生成号 1，重新使用这些交叉引用条目的任何对象都会使用该生成号。请记住，虽然这两个对象已被删除，但它们仍存在于文件中。交叉引用表才记录了它们已被删除这一事实。

文件尾中的 Prev 条目再次被更新，使之指向前一阶段添加的交叉引用节，而 startxref 值指向新添加的交叉引用节。

<a id="sec-G.6.4"></a>

### G.6.4 阶段 4：添加三个批注

最后，向文件添加三个新的文本批注。[表 G.6](#tbl-G.6) 列出了此次更新涉及的对象。

<a id="tbl-G.6"></a>

**表 G.6：添加三个文本批注后的对象使用情况**

| 对象标识符 | 对象类型 |
| --- | --- |
| 7 0 | 批注数组 |
| 8 1 | Annot（批注字典） |
| 9 1 | Annot（批注字典） |
| 12 0 | Annot（批注字典） |

前一阶段删除的两个批注所使用的对象编号 8 和 9 已被重用；不过，新对象被赋予生成号 1。此外，所添加的第三个文本批注被赋予此前未使用的对象标识符 12 0。

示例 G.10 显示此次更新添加到文件中的行。添加的交叉引用节包含五个条目，分别对应于对象编号 0、Annots 数组以及所添加的三个批注。对象编号 0 的条目被更新，因为对象编号 8 和 9 此前空闲的条目已被重用。对象编号 0 的条目现在表明交叉引用表没有空闲条目。Annots 数组被更新以反映三个文本批注的添加。

**示例 G.10**

```text
7 0 obj
   [ 10 0 R
     11 0 R
     81R
     91R
     12 0 R
   ]
endobj

8 1 obj
   << /Type /Annot
      /Subtype /Text
      /Rect [ 58 657 172 742 ]
      /Contents ( New Text #1 )
      /Open true
   >>
endobj

9 1 obj
   << /Type /Annot
      /Subtype /Text
      /Rect [ 389 459 570 537 ]
      /Contents ( New Text #2 )
      /Open false
   >>
endobj

12 0 obj
   << /Type /Annot
      /Subtype /Text
      /Rect [ 44 253 473 337 ]
      /Contents ( New Text #3\203a longer text annotation which we will continue \
onto a second line )
      /Open true
   >>
endobj

xref
0 1
0000000000 65535 f
7 3
0000002216 00000 n
0000002302 00001 n
0000002447 00001 n
12 1
0000002594 00000 n

trailer
    << /Size 13
       /Root 1 0 R
       /Prev 2027
    >>
startxref
2814
%%EOF
```

对象标识符为 12 0 的批注展示了将长文本字符串拆分到多行的做法，以及在字符串中包含非标准字符的方法。在本例中，该字符是省略号（…），其在 PDFDocEncoding（文本批注所使用的编码）中的字符代码为 203（八进制）。

与之前的更新一样，文件尾的 Prev 条目和 startxref 值已被更新。

<a id="sec-G.7"></a>

## G.7 用于描述层次化列表的结构元素

本节给出的示例说明如何使用结构元素来描述层次化列表，例如目录（table of contents）或索引（index）。

<a id="sec-G.7.1"></a>

### G.7.1 目录

结构元素的结构类型条目（S）可以取某些值，从而在目录的各个条目之间建立层次关系。TOCI 值指定目录中的单个成员。TOC 值指定一个列表，该列表由作为目录单独成员的其他目录项和/或目录项列表组成。（TOCI 末尾的字符是大写字母“I”。）

[图 G.5](#fig-G.5) 显示了第 1084 页示例 G.11 所描述的目录。

<a id="fig-G.5"></a>

**图 G.5：目录**

![图 G.5](images/figure-G.5.png)

[图 G.6](#fig-G.6) 说明了标记内容标识符（MCID）与内容之间的关联。该图包含流对象的一部分，以便读者看到 MCID 条目如何与目录中的内容相关联。

<a id="fig-G.6"></a>

**图 G.6：内容与标记内容标识符之间的关联**

![图 G.6](images/figure-G.6.png)

[图 G.7](#fig-G.7) 展示了结构元素之间的关系，以及它们对 TOC 和 TOCI 结构类型的使用如何表示目录的结构。该图还展示了结构化内容元素与流中标记内容之间的关系。灰色文本表示标记内容标识符（MCID）。

<a id="fig-G.7"></a>

**图 G.7：结构元素的层次结构及其与标记内容的关系**

![图 G.7](images/figure-G.7.png)

**示例 G.11**

```text
4 0 obj
   << /Type /Page
      /Contents 5 0 R
   >>
endobj

5 0 obj
   << /Length 6 0 R >>
   stream
      /P <</MCID 1>> BDC
         BT T* (TABLE OF CONTENTS) Tj ET EMC

      /Lbl <</MCID 11>> BDC
         BT T* (1. ) Tj ET EMC
      /Reference <</MCID 12>> BDC
         BT (Chapter One ) Tj ET EMC
      /NonStruct <</MCID 13>> BDC
         BT (. . . . . . . . . ) Tj ET EMC
      /Reference <</MCID 14>> /BDC
         BT (3 ) Tj ET EMC

      /Lbl <</MCID 21>> BDC
         BT T* (1.1 ) Tj ET EMC
      /Reference <</MCID 22>> BDC
         BT (Section A ) Tj ET EMC
      /NonStruct <</MCID 23>> BDC
         BT (. . . . . . . . ) Tj ET EMC
      /Reference <</MCID 24>> /BDC
         BT (4 ) Tj ET EMC

      /Lbl <</MCID 31>> BDC
         BT T* (1.2 ) Tj ET EMC
      /Reference <</MCID 32>> BDC
         BT (Section B ) Tj ET EMC
      /NonStruct <</MCID 33>> BDC
         BT (. . . . . . . . ) Tj ET EMC
      /Reference <</MCID 34>> /BDC
         BT (5 ) Tj ET EMC

      /Lbl <</MCID 41>> BDC
         BT T* (2. ) Tj ET EMC
      /Reference <</MCID 42>> BDC
         BT (Chapter Two ) Tj ET EMC
      /NonStruct <</MCID 43>> BDC
         BT (. . . . . . . . . ) Tj ET EMC
      /Reference <</MCID 44>> /BDC
         BT (6 ) Tj ET EMC

      /Lbl <</MCID 51>> BDC
         BT T* (3. ) Tj ET EMC
      /Reference <</MCID 52>> BDC
         BT (Chapter Three ) Tj ET EMC
      /NonStruct <</MCID 53>> BDC
         BT (. . . . . . . . ) Tj ET EMC
      /Reference <</MCID 54>> /BDC
         BT (7 ) Tj ET EMC

      /Lbl <</MCID 61>> BDC
         BT T* (3.1 ) Tj ET EM
      /Reference <</MCID 62>> BDC
         BT (Section A ) Tj ET EM
      /NonStruct <</MCID 63>> BDC
         BT (. . . . . . . . ) Tj ET EM
      /Reference <</MCID 64>> /BDC
         BT (8 ) Tj ET EMC
   endstream
endobj

101 0 obj
   << /Type /StructElem
      /S /P
      /P 201 0 R
      /Pg 4 0 R
      /K 1
   >>
endobj

111 0 obj
   << /Type /StructElem
      /S /Lbl
      /P 211 0 R
      /Pg 4 0 R
      /K 11
   >>
endobj

112 0 obj
   << /Type /StructElem
      /S /Reference
      /P 211 0 R
      /Pg 4 0 R
      /K 12
   >>
endobj

113 0 obj
   << /Type /StructElem
      /S /NonStruct
      /P 211 0 R
      /Pg 4 0 R
      /K 13
   >>
endobj

114 0 obj
   << /Type /StructElem
      /S /Reference
      /P 211 0 R
      /Pg 4 0 R
      /K 14
   >>
endobj

出于篇幅考虑，省略了引用 MCID 21-24、31-34、41-44、51-54 和 61-64 的对象 121-124、131-134、141-144、151-154 和 161-164。

201 0 obj
   << /Type /StructElem
      /S /Caption
      /P 400 0 R
      /K [101 0 R]
   >>
endobj

211 0 obj
   << /Type /StructElem
      /S /TOCI
      /P 400 0 R
      /K [111 0 R 112 0 R 113 0 R 114 0 R]
   >>
endobj

212 0 obj
   << /Type /StructElem
      /S /TOCI
      /P 301 0 R
      /K [121 0 R 122 0 R 123 0 R 124 0 R]
   >>
endobj

213 0 obj
   << /Type /StructElem
      /S /TOCI
      /P 301 0 R
      /K [131 0 R 132 0 R 133 0 R 134 0 R]
   >>
endobj

214 0 obj
   << /Type /StructElem
      /S /TOCI
      /P 400 0 R
      /K [141 0 R 142 0 R 143 0 R 144 0 R]
   >>
endobj

215 0 obj
   << /Type /StructElem
      /S /TOCI
      /P 400 0 R
      /K [151 0 R 152 0 R 153 0 R 154 0 R]
   >>
endobj

216 0 obj
   << /Type /StructElem
      /S /TOCI
      /P 302 0 R
      /K [161 0 R 162 0 R 163 0 R 164 0 R]
   >>
endobj

301 0 obj
   << /Type /StructElem
      /S /TOC
      /P 400 0 R
      /K [212 0 R 213 0 R]
   >>
endobj

302 0 obj
   << /Type /StructElem
      /S /TOC
      /P 400 0 R
      /K [216 0 R]
   >>
endobj

400 0 obj
   << /Type /StructElem
      /S TOC
      /K [201 0 R 211 0 R 301 0 R 214 0 R 215 0 R 302 0 R]
   >>
endobj
```

<a id="sec-G.7.2"></a>

### G.7.2 嵌套列表

结构元素的结构类型条目（S）可以取某些值，从而在索引的各个条目之间建立层次关系。LI 值指定索引中的单个条目。L 值指定一个列表，该列表由单个索引条目和/或索引条目列表组成。（LI 末尾的字符是大写字母“I”。）

[图 G.8](#fig-G.8) 显示了第 1090 页示例 G.12 所描述的索引。

<a id="fig-G.8"></a>

**图 G.8：索引**

![图 G.8](images/figure-G.8.png)

[图 G.9](#fig-G.9) 展示了结构元素之间的关系，以及它们对 L 和 LI 结构类型的使用如何定义索引的结构。该图还展示了结构化内容元素与流中标记内容之间的关系。灰色文本表示标记内容标识符（MCID）。

<a id="fig-G.9"></a>

**图 G.9：结构元素的层次结构及其与标记内容的关系**

![图 G.9](images/figure-G.9.png)

**示例 G.12**

```text
4 0 obj
   << /Type /Page
      /Contents 5 0 R
   >>
endobj

5 0 obj
   << /Length 6 0 R >>
   stream
      /P <</MCID 1>> BDC
         BT T* (INDEX) Tj ET EMC

      /Lbl <</MCID 11>> BDC
         BT T* (1. ) Tj ET EMC
      /LBody <</MCID 12>> /BDC
         BT (Cats ) Tj ET EMC

      /Lbl <</MCID 21>> BDC
         BT T* (a. ) Tj ET EMC
      /LBody <</MCID 22>> /BDC
         BT (Lions ) Tj ET EMC

      /Lbl <</MCID 31>> BDC
         BT T* (b. ) Tj ET EMC
      /LBody <</MCID 32>> /BDC
         BT (Tigers ) Tj ET EMC

      /Lbl <</MCID 41>> BDC
         BT T* (2. ) Tj ET EMC
      /LBody <</MCID 42>> /BDC
         BT (Bears ) Tj ET EMC

      /Lbl <</MCID 51>> BDC
         BT T* (3. ) Tj ET EM
      /LBody <</MCID 52>> /BDC
         BT (Canines ) Tj ET EMC

      /Lbl <</MCID 61>> BDC
         BT T* (a. ) Tj ET EM
      /LBody <</MCID 62>> /BDC
         BT (Wolves ) Tj ET EMC

   endstream
endobj

101 0 obj
   << /Type /StructElem
      /S /P
      /P 201 0 R
      /Pg 4 0 R
      /K 1
   >>
endobj

111 0 obj
   << /Type /StructElem
      /S /Lbl
      /P 211 0 R
      /Pg 4 0 R
      /K 11
   >>
endobj

112 0 obj
   << /Type /StructElem
      /S /LBody
      /P 211 0 R
      /Pg 4 0 R
      /K 12
   >>
endobj

出于篇幅考虑，省略了引用 MCID 21-22、31-32、41-42、51-52 和 61-62 的对象 121-122、131-132、141-142、151-152 和 161-162。

201 0 obj
   << /Type /StructElem
      /S /Caption
      /P 400 0 R
      /K [101 0 R]
   >>
endobj

211 0 obj
   << /Type /StructElem
      /S /LI
      /P 400 0 R
      /K [111 0 R 112 0 R]
   >>
endobj

212 0 obj
   << /Type /StructElem
      /S /LI
      /P 301 0 R
      /K [121 0 R 122 0 R]
   >>
endobj

213 0 obj
   << /Type /StructElem
      /S /LI
      /P 301 0 R
      /K [131 0 R 132 0 R]
   >>
endobj

214 0 obj
   << /Type /StructElem
      /S /LI
      /P 400 0 R
      /K [141 0 R 142 0 R]
   >>
endobj

215 0 obj
   << /Type /StructElem
      /S /LI
      /P 400 0 R
      /K [151 0 R 152 0 R]
   >>
endobj

216 0 obj
   << /Type /StructElem
      /S /LI
      /P 302 0 R
      /K [161 0 R 162 0 R]
   >>
endobj

301 0 obj
   << /Type /StructElem
      /S /L
      /P 400 0 R
      /K [212 0 R 213 0 R]
   >>
endobj

302 0 obj
   << /Type /StructElem
      /S /L
      /P 400 0 R
      /K [216 0 R]
   >>
endobj

400 0 obj
   << /Type /StructElem
      /S /L
      /K [201 0 R 211 0 R 301 0 R 214 0 R 215 0 R 302 0 R]
   >>
endobj
```

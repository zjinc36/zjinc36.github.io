[← 返回目录](2026/css2/README.md)

# 目录

目录：[CSS2 笔记整理](2026/css2/README.md)

# 5. CSS 盒子模型

## 5.1 长度单位

- `px`：像素。
- `em`：相对父元素 `font-size` 的倍数；若自身没有设置 `font-size`，则相对父元素的 `font-size`，逐层向上查找。`1em` 即 1 倍。
- `rem`：相对根元素 `html` 的 `font-size` 的倍数。
- `%`：相对父元素的百分比。

注意：长度值必须加单位（`0` 除外）。

## 5.2 元素的显示模式

### 5.2.1 块级元素（block）

- 独占一行。
- 默认宽度撑满父元素。
- 高度由内容撑开。
- 可以设置宽高。

### 5.2.2 行内元素（inline）

- 不独占一行。
- 宽高由内容撑开。
- 无法设置宽高。

### 5.2.3 行内块元素（inline-block）

- 不独占一行。
- 宽高由内容撑开。
- 可以设置宽高。

早期只有块级和行内两分，行内块也算作行内。

### 5.2.4 元素显示模式汇总

| 显示模式 | 元素                                                                                         |
| -------- | -------------------------------------------------------------------------------------------- |
| 块级     | `html`、`body`；`h1`~`h6`、`hr`、`p`、`pre`、`div`；`ul`、`ol`、`li`、`dl`、`dt`、`dd`；`table`、`tbody`、`thead`、`tfoot`、`tr`、`caption`；`form`、`option` |
| 行内     | `br`、`em`、`strong`、`sup`、`sub`、`del`、`ins`；`a`、`label`                                 |
| 行内块   | `img`；`td`、`th`；`input`、`textarea`、`select`、`button`；`iframe`                         |

## 5.3 display 属性

作用：设置元素的显示模式。

常用值：

- `none`：隐藏元素，不再占据页面位置。
- `block`：转换为块级元素。
- `inline`：转换为行内元素。
- `inline-block`：转换为行内块元素。

## 5.4 盒子模型的组成

每个元素都可以看成一个盒子，盒子由四部分组成：

1. `margin`：外边距。
2. `border`：边框。
3. `padding`：内边距。
4. `content`：内容区。

![原笔记第 28 页插图](images/05-01.png)

盒子的大小 = 内容区（`content`）+ 左右内边距（`padding`）+ 左右边框（`border`）。

注意：`margin` 不影响盒子大小，只影响盒子的位置。

## 5.5 content 内容区

### 5.5.1 常用属性

- `width`：内容区宽度。
- `height`：内容区高度。
- `max-width` / `min-width`：最大宽度 / 最小宽度。
- `max-height` / `min-height`：最大高度 / 最小高度。

注意：`max-*` / `min-*` 不与 `width` / `height` 同时使用（通常只设其中一组）。

### 5.5.2 默认宽度推导

块级元素不写 `width` 时，默认宽度撑满父元素的 `content`，但会扣除自身的 `margin`：

- 总宽度 = 父元素 `content` 宽度 − 自身左右 `margin`。
- 内容区宽度 = 父元素 `content` 宽度 − 自身左右 `margin` − 自身左右 `border` − 自身左右 `padding`。

## 5.6 padding 内边距

### 5.6.1 单方向属性

- `padding-top`：上内边距
- `padding-right`：右内边距
- `padding-bottom`：下内边距
- `padding-left`：左内边距

### 5.6.2 padding 复合写法

`padding` 属性可以写 1 到 4 个值，规则如下：

- 1 个值：上、右、下、左都使用该值。
- 2 个值：第一个为「上、下」，第二个为「左、右」。
- 3 个值：第一个为「上」，第二个为「左、右」，第三个为「下」。
- 4 个值：依次为「上、右、下、左」（顺时针）。

注意：

- `padding` 不能为负数。
- 行内元素左右 `padding` 可以生效，上下效果不完美。
- 块级元素、行内块元素四个方向的 `padding` 都能完美生效。

## 5.7 border 边框

### 5.7.1 边框三要素

- `border-style`：边框风格，常用值 `none`、`solid`、`dashed`、`dotted`、`double`。
- `border-width`：边框宽度，默认为 `3px`。
- `border-color`：边框颜色，默认为黑色（或元素的 `color`）。

复合写法：`border: 1px solid red;`。

### 5.7.2 单方向边框

四个方向分别有 3 个属性加 1 个复合属性：

- `border-left-style` / `border-left-width` / `border-left-color` / `border-left`
- `border-right-style` / `border-right-width` / `border-right-color` / `border-right`
- `border-top-style` / `border-top-width` / `border-top-color` / `border-top`
- `border-bottom-style` / `border-bottom-width` / `border-bottom-color` / `border-bottom`

加上 `border` 本身，共 20 个边框相关属性。

注意：`border-style`、`border-width`、`border-color` 本身也是复合属性，可以分别写 1~4 个值控制四个方向。

## 5.8 margin 外边距

### 5.8.1 单方向属性与复合写法

- `margin-left` / `margin-right` / `margin-top` / `margin-bottom`
- `margin` 复合写法与 `padding` 相同，支持 1~4 个值。

### 5.8.2 注意事项

1. 子元素的 `margin` 参考父元素的 `content` 区域。
2. 上、左 `margin` 影响自身位置；下、右 `margin` 影响后面兄弟元素的位置。
3. 块级元素、行内块元素四个方向的 `margin` 都能完美生效；行内元素左右 `margin` 有效，上下 `margin` 无效。
4. `margin: auto` 可以让块级元素在父元素中水平居中（左右 `margin` 自动分配剩余空间）。
5. `margin` 可以为负数。

### 5.8.3 margin 塌陷

现象：

- 第一个子元素的上 `margin` 会作用到父元素上（把父元素一起向下推）。
- 最后一个子元素的下 `margin` 会作用到父元素上（把父元素的下边界向下延伸）。

解决方法（给父元素设置以下任意一条）：

1. 父元素 `padding` 不为 `0`。
2. 父元素 `border-width` 不为 `0`。
3. 父元素 `overflow: hidden`。

### 5.8.4 margin 合并

现象：上下相邻的兄弟元素，上面的下 `margin` 与下面的上 `margin` 会合并，取两者中较大的值，而不是相加。

说明：合并无需解决；书写时只给其中一个元素设置上下 `margin` 即可。

## 5.9 overflow 溢出

作用：控制内容溢出版面时的处理方式。

常用值：

- `visible`：默认值，溢出内容可见。
- `hidden`：溢出内容被裁剪隐藏。
- `scroll`：显示滚动条（即使内容未溢出也显示）。
- `auto`：内容溢出时显示滚动条，不溢出则不显示。

还有 `overflow-x` 与 `overflow-y`，分别控制水平和垂直方向。注意：`x` 与 `y` 不能一个设为 `hidden`、一个设为 `visible`。

实际开发常用 `hidden` 与 `auto`。

## 5.10 隐藏元素

- `visibility`：默认值为 `visible`（显示）；设为 `hidden` 时隐藏元素，但元素仍占据原来的位置。
- `display: none`：彻底隐藏元素，不占据页面位置。

## 5.11 样式继承

- 可继承的样式：字体属性、文本属性（`vertical-align` 除外）、文字颜色等。
- 不可继承的样式：边框、背景、内边距、外边距、宽高、溢出等。

规律：不影响布局（与盒子模型无关）的属性一般可以继承。

## 5.12 默认样式

浏览器为部分元素内置了默认样式：

- `a`：有下划线、颜色，鼠标悬停为小手。
- `h1`~`h6`：加粗、有默认字号、上下外边距。
- `p`：上下外边距。
- `ul`、`ol`：左内边距。
- `body`：8px 外边距。

优先级：元素默认样式 > 继承样式。因此重置默认样式时，必须直接选中该元素。

## 5.13 布局技巧

### 5.13.1 把行内元素/行内块元素当文本处理

父元素上的 `text-align`、`line-height`、`text-indent` 可以对行内元素、行内块元素生效，因为它们会被父元素当作文本处理。

### 5.13.2 子元素水平居中

- 块级子元素：子元素设置 `margin: 0 auto`，使其在父元素内水平居中。
- 行内或行内块子元素：父元素设置 `text-align: center`。

### 5.13.3 子元素垂直居中

- 块级子元素：子元素设置 `margin-top = (父元素 content 高度 − 子元素总高度) / 2`。
- 行内或行内块子元素：父元素 `height` 与 `line-height` 相等，再给子元素设置 `vertical-align: middle`；若要绝对垂直居中，可让父元素 `font-size: 0`。

## 5.14 元素间空白

原因：HTML 中标签之间的换行、空格会被浏览器解析为空白字符，导致行内元素或行内块元素之间出现空隙。

解决方法：

1. 去掉标签之间的换行（不推荐）。
2. 父元素设置 `font-size: 0`，再单独给需要显示文字的子孙元素设置字号（推荐）。

## 5.15 行内块元素的幽灵空白

现象：行内块元素（尤其是图片）与文本基线对齐，导致容器底部出现一段空白。

解决方法：

1. 给行内块元素设置 `vertical-align` 为非 `baseline` 值（如 `middle`、`bottom`、`top`）。
2. 仅图片时，设置 `display: block`。
3. 父元素设置 `font-size: 0`，再单独设置文字字号。

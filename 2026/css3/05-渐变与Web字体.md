[← 返回目录](2026/css3/README.md)

# 目录

目录：[CSS3 笔记整理](2026/css3/README.md)

# 2. CSS3 基本语法（续）

## 2.8 CSS3 新增渐变

### 2.8.1 线性渐变

多个颜色之间的渐变，默认从上到下渐变。

```css
background-image: linear-gradient(red, yellow, green);
```

![原笔记第 8 页插图](images/05-01.png)

使用关键词设置线性渐变的方向。

```css
background-image: linear-gradient(to top, red, yellow, green);
background-image: linear-gradient(to right top, red, yellow, green);
```

![原笔记第 9 页插图](images/05-02.png)

![原笔记第 9 页插图](images/05-03.png)

使用角度设置线性渐变的方向。

```css
background-image: linear-gradient(30deg, red, yellow, green);
```

![原笔记第 9 页插图](images/05-04.png)

调整开始渐变的位置。

```css
background-image: linear-gradient(red 50px, yellow 100px, green 150px);
```

![原笔记第 9 页插图](images/05-05.png)

### 2.8.2 径向渐变

多个颜色之间的渐变，默认从圆心四散（注意：不一定是正圆，要看容器本身宽高比）。

```css
background-image: radial-gradient(red, yellow, green);
```

![原笔记第 9 页插图](images/05-06.png)

使用关键词调整渐变圆的圆心位置。

```css
background-image: radial-gradient(at right top, red, yellow, green);
```

![原笔记第 10 页插图](images/05-07.png)

使用像素值调整渐变圆的圆心位置。

```css
background-image: radial-gradient(at 100px 50px, red, yellow, green);
```

![原笔记第 10 页插图](images/05-08.png)

调整渐变形状为正圆。

```css
background-image: radial-gradient(circle, red, yellow, green);
```

![原笔记第 10 页插图](images/05-09.png)

调整形状的半径。

```css
background-image: radial-gradient(100px, red, yellow, green);
background-image: radial-gradient(50px 100px, red, yellow, green);
```

![原笔记第 10 页插图](images/05-10.png)

调整开始渐变的位置。

```css
background-image: radial-gradient(red 50px, yellow 100px, green 150px);
```

![原笔记第 10 页插图](images/05-11.png)

### 2.8.3 重复渐变

无论线性渐变还是径向渐变，在没有发生渐变的位置继续进行渐变，就为重复渐变。

- 使用 `repeating-linear-gradient` 进行重复线性渐变，具体参数同 `linear-gradient`。
- 使用 `repeating-radial-gradient` 进行重复径向渐变，具体参数同 `radial-gradient`。

我们可以利用渐变做出很多有意思的效果，例如：横格纸、立体球等等。

## 2.9 Web 字体

### 2.9.1 基本用法

可以通过 `@font-face` 指定字体的具体地址，浏览器会自动下载该字体，这样就不依赖用户电脑上的字体了。

语法（简写方式）：

```css
@font-face {
    font-family: "情书字体";
    src: url('./方正手迹.ttf');
}
```

语法（高兼容性写法）：

```css
@font-face {
    font-family: "myfont";
    font-display: swap;
    src: url('webfont.eot'); /* IE9 */
    src: url('webfont.eot?#iefix') format('embedded-opentype'), /* IE6-IE8 */
         url('webfont.woff2') format('woff2'),
         url('webfont.woff') format('woff'), /* chrome、firefox */
         url('webfont.ttf') format('truetype'), /* chrome、firefox、opera、Safari、Android */
         url('webfont.svg#webfont') format('svg'); /* iOS 4.1- */
}
```

### 2.9.2 定制字体

中文的字体文件很大，使用完整的字体文件不现实，通常针对某几个文字进行单独定制。

可使用阿里 Web 字体定制工具：<https://www.iconfont.cn/webfont>

### 2.9.3 字体图标

- 相比图片更加清晰。
- 灵活性高，更方便改变大小、颜色、风格等。
- 兼容性好，IE 也能支持。

字体图标的具体使用方式，每个平台不尽相同，最好参考平台使用指南；视频中是以使用最多的阿里图标库作为演示。

阿里图标官网地址：<https://www.iconfont.cn/>

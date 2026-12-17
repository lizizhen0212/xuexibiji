# Web 前端入门（HTML5 + CSS3 + JavaScript）第 001–095 节笔记

> **课程**：[【HTML+CSS+JS+Vue】比大学课程还详细的Web前端教程，整整180集，学完即可兼职就业！](https://www.bilibili.com/video/BV1oz421q7BB/)
> **UP 主**：尚学堂资料助手 ｜ **课程总量**：181 个分 P
> **覆盖范围**：课程编号 001–095，对应分 P 3–96（其中 030 缺号，实际 94 个分 P）。下一节 096 起进入 ECMAScript 6。
> **整理说明**：按课程目录与章节主题重新整理的提纲式复习笔记，**不是逐字稿**（该视频没有可用字幕）；代码为按知识点重写的可运行示例，细节以原视频画面和老师讲解为准。

**一句话主线**：**HTML 决定页面「有什么」（结构），CSS 决定「长什么样」（表现），JavaScript 决定「能做什么」（行为）。**

**怎么用这份笔记**：
1. 每节先看「要点」，再对照视频敲一遍代码，改改参数观察变化；
2. 浏览器 F12（Elements / Console / Network）是随叫随到的老师；
3. 属性不用死背，先理解语义，记不清就查 MDN；
4. 学完 095，应能独立写「静态页面 + 简单交互」，再进入 ES6、工程化和 Vue。

---

## 课程地图

| 章节 | 课程编号 | 主要内容和学完能做到的事 |
|---|---|---|
| 第一章 HTML5 | 001–018 | 网页骨架、常用标签、图片/链接/列表/表格/表单、块级与行内元素、HTML5 语义化标签；能写出结构完整、语义清晰的静态页面 |
| 第二章 CSS3 | 019–038 | 引入方式、选择器、字体/背景/文本/表格样式、盒模型、Flex 布局、浮动与清除、定位、CSS3 新特性、动画、媒体查询、雪碧图、字体图标；能给页面做布局和美化 |
| 第三章 JavaScript 基础 | 039–095 | 语句与变量、数据类型、运算符、分支与循环、字符串/数组/函数/对象、Math/Date、DOM 操作、事件、定时器、防抖节流、命令行工具；能给页面加上交互逻辑 |

---

## 第一章 HTML5（001–018）

### 001 第一个前端程序
- 前端三件套：**HTML 结构、CSS 样式、JavaScript 行为**，都在浏览器里运行，不需要编译。
- 最小网页：新建 `index.html`，写入 `<h1>Hello, 前端</h1>`，双击用浏览器打开。
- 文件后缀必须是 `.html`，编码建议 UTF-8；遇到中文乱码先检查文件编码。
- F12 打开开发者工具：Elements 看结构，Console 看报错。
- 学习方式：**每节亲手敲**，不要只复制粘贴。

### 002 前端工具的选择与安装
- 浏览器：Chrome / Edge；编辑器：**VS Code**（官网下载，一路「下一步」）。
- VS Code 常用扩展：中文语言包、**Live Server**（右键 Open with Live Server 实时预览）、Prettier（格式化）。
- 插件只是辅助，核心是代码本身；不要一开始装一堆没用的插件。
- 新建项目文件夹，用 VS Code「打开文件夹」，不要只打开单个文件。

### 003 VSCode 开发者工具快捷键
| 快捷键 | 作用 |
|---|---|
| `Ctrl + S` | 保存（浏览器不会自动刷新本地文件） |
| `Ctrl + /` | 切换单行/块注释 |
| `Alt + ↑ / ↓` | 上下移动当前行 |
| `Shift + Alt + ↑ / ↓` | 复制当前行到上/下 |
| `Ctrl + D` | 选中下一个相同内容 |
| `Ctrl + Shift + K` | 删除当前行 |
| `Ctrl + P` | 按文件名快速打开 |
| `Ctrl + Shift + P` | 命令面板 |
| `Ctrl + Shift + F` | 全局搜索 |
| `` Ctrl + ` `` | 打开/关闭终端 |
| `F2` | 重命名符号 |
| `!` + `Tab` | Emmet 生成 HTML5 骨架 |
| `F12` | 浏览器开发者工具 |

- DevTools 里直接改 HTML/CSS 只是临时预览，刷新即失效，确认效果后要写回源码。
- 常用面板：Elements（结构+样式）、Console（报错/打印）、Network（请求和 404）。

### 004 HTML5 简介与基础骨架
- HTML = 超文本标记语言，用**标签**描述结构。元素 = 开始标签 + 内容 + 结束标签；属性写在开始标签里。
- 标准骨架：
```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>页面标题</title>
</head>
<body>
  <h1>Hello, 前端</h1>
</body>
</html>
```
- `<!DOCTYPE html>` 声明 HTML5；`<html>` 是根元素；`<head>` 放元信息，不显示在页面；`<body>` 放可见内容。
- `<meta charset="UTF-8">` 防止乱码；`viewport` 配合移动端；`<title>` 是标签页/搜索结果标题。
- HTML 注释：`<!-- 注释内容 -->`。
- HTML5 特点：语义化标签、原生音视频、更多表单类型、向后兼容。

### 005 标题标签
- `<h1>`～`<h6>`，从一级到六级，字号和重要性递减。
- 标题是**语义**，不是「调字号」的工具；字号、颜色用 CSS 改。
- 层次要连续（h1→h2→h3），不要跳级；一个页面通常只用一个 `<h1>`。
- 标题有利于 SEO 和屏幕阅读器理解页面结构。

### 006 标签之段落、换行、水平线
- `<p>` 段落：块级元素，自动换行并带上下间距，段落内不要嵌套块级元素。
- `<br>` 强制换行：行内、空元素，只用于诗歌/地址等真正需要换行的场景，**不要拿它堆间距**。
- `<hr>` 水平分隔线：块级、空元素，语义是「主题分隔」。
- HTML 源码里的多个空格和换行会被浏览器折叠成一个空格；要保留空白可用 CSS `white-space`。

### 007 标签之图片
```html
<img src="images/logo.png" alt="网站 Logo" title="这是标题" width="200">
```
- `src`：图片地址（必填）；`alt`：图片无法显示时的替代文字，也是无障碍和 SEO 信息；`title`：鼠标悬停提示。
- `width` / `height`：常只写一个，另一个按比例自适应；不要用它们同时硬改比例。
- `<img>` 是空元素，没有结束标签；它是行内替换元素，默认会按文字基线对齐，可能底部出现小缝隙，可设 `display: block` 或 `vertical-align` 消除。
- 常见格式：jpg（照片）、png（透明/图标）、gif（动图）、webp（现代压缩）、svg（矢量）。

### 008 图片路径详解
- **相对路径**（推荐）：以「当前 HTML 文件所在目录」为起点。
  - 同目录：`img.jpg` 或 `./img.jpg`
  - 子目录：`images/img.jpg`
  - 上级目录：`../img.jpg`，再上一级 `../../img.jpg`
- **绝对路径**：从盘符或网站根目录写起（如 `C:\...\a.jpg`、`/images/a.jpg`、`https://...`）；本地绝对路径换台电脑就失效，不推荐。
- 路径基准：HTML 中的图片路径相对 **HTML 文件**；CSS 中的 `url()` 相对 **CSS 文件**。
- 常见 404 原因：大小写不符、漏写扩展名、中文/空格、相对层级数错；在 Network 面板看实际请求地址。
- 规范：目录和文件名用小写英文、避免空格和中文。

### 009 标签之超文本连接（超链接）
```html
<a href="https://www.bilibili.com" target="_blank" rel="noopener noreferrer">哔哩哔哩</a>
<a href="#top">回到顶部</a>
<a href="mailto:test@example.com">发邮件</a>
<a href="files/note.pdf" download>下载笔记</a>
```
- `href` 是目标地址；`target="_blank"` 新窗口打开，建议同时加 `rel="noopener noreferrer"` 防止钓鱼/性能问题。
- 锚点：给目标元素加 `id="top"`，链接写 `#top`；可跳转到当前页任意位置。
- `download` 提示下载；`mailto:`、`tel:` 分别唤起邮件和电话。
- 空链接常用 `href="#"`（会回到顶部）或 `javascript:void(0)`；正式项目更推荐用 `<button>`。

### 010 标签之文本
- 语义化：`<strong>` 重要（默认加粗）、`<em>` 强调（默认斜体）；`<b>`、`<i>` 只是视觉上的加粗/斜体，无语义。
- 其他：`<u>` 下划线、`<del>`/`<s>` 删除线、`<ins>` 插入下划线、`<sub>` 下标、`<sup>` 上标、`<small>` 小字、`<mark>` 高亮。
- 这些是**行内标签**，只改变文字的语义/外观；不要用它们做布局或标题。
- 组合示例：`水的化学式是 H<sub>2</sub>O，2<sup>3</sup> = 8`。
- 需要等宽代码/预格式文本时用 `<code>`、`<pre>`。

### 011 列表标签之有序列表
```html
<ol start="1" type="1" reversed>
  <li>打开编辑器</li>
  <li>新建 HTML 文件</li>
</ol>
```
- `<ol>` > `<li>`；默认用阿拉伯数字编号。
- `type` 可改编号样式（1/a/A/i/I），`start` 改起始数字，`reversed` 倒序。
- 可嵌套列表；编号样式在 CSS 中用 `list-style-type` 控制，通常更推荐。
- 适用：操作步骤、排行榜等「有顺序」的内容。

### 012 列表标签之无序列表
```html
<ul type="disc">
  <li>HTML</li>
  <li>CSS</li>
</ul>
```
- `<ul>` > `<li>`；默认圆点，`type` 有 `disc`/`circle`/`square`。
- 导航菜单、商品列表、新闻列表最常用 `<ul>`（语义是「一组项目」）。
- 嵌套时子列表放在 `<li>` 内部；做菜单时常用 CSS `list-style: none; margin: 0; padding: 0;` 去掉默认样式。
- 视频中常说「无序列表做导航」，原因就是项目之间没有先后顺序。

### 013 标签之表格
```html
<table>
  <caption>成绩表</caption>
  <thead>
    <tr><th>姓名</th><th>成绩</th></tr>
  </thead>
  <tbody>
    <tr><td>张三</td><td>90</td></tr>
    <tr><td>李四</td><td>85</td></tr>
  </tbody>
</table>
```
- 结构：`table` > `caption` / `thead` / `tbody` / `tfoot`；行 `tr`；表头单元格 `th`（默认加粗居中）；普通单元格 `td`。
- HTML5 中 `border` 等表现属性已不推荐，表格线用 CSS `border-collapse: collapse` 等控制。
- `<th scope="col">` 提升无障碍语义；`caption` 是表格标题而不是外部标题。
- **表格只用于展示数据**，不要再用它做整页布局（旧时代的做法）。

### 014 表格单元格合并
```html
<table border="1">
  <tr><th colspan="2">合并两列</th></tr>
  <tr><td rowspan="2">纵向合并两行</td><td>B</td></tr>
  <tr><td>C</td></tr>
</table>
```
- `colspan="n"`：横向合并 n 列；`rowspan="n"`：纵向合并 n 行。
- 口诀：**先做完整网格，再数格子**；被合并掉的位置要删掉对应的 `<td>`。
- 合并后剩下单元格数量变少，容易错位；先写出每行应有几个单元格再合并。
- 合并只能在矩形区域内进行，不能做出 L 形。

### 015 Form 表单
```html
<form action="/login" method="post">
  <fieldset>
    <legend>登录</legend>
    <label for="user">用户名：</label>
    <input id="user" name="username" type="text" placeholder="请输入用户名" required>
    <label for="pwd">密码：</label>
    <input id="pwd" name="password" type="password" required>
    <button type="submit">登录</button>
  </fieldset>
</form>
```
- `<form>` 是表单容器；`action` 提交地址，`method` 提交方式，常用 `GET`/`POST`。
- **GET**：参数拼在 URL 后，有长度限制，不适合密码；**POST**：参数放在请求体，更安全、无明显长度限制。默认 GET。
- 每个控件要有 `name`，否则提交时不会带上它的值。
- `<label for="控件id">` 点击文字可聚焦控件，提升可用性；`<fieldset>` + `<legend>` 给表单分组。
- `required`、`placeholder`、`readonly`、`disabled` 是常用属性，但前端校验不能替代后端校验。
- 文件上传需 `enctype="multipart/form-data"`。

### 016 表单元素
- `<input>` 常见 `type`：`text`、`password`、`radio`、`checkbox`、`submit`、`reset`、`button`、`file`、`hidden`、`email`、`number`、`date`、`color`、`range`、`search`。
- 单选框：同组 `radio` 的 `name` 必须相同，用 `value` 区分；`checked` 设默认选中。
- 复选框：`checkbox` 可多选；同组用同一 `name` 时，提交多个值。
- 下拉框：`<select name=""><option value="">显示文字</option></select>`，可加 `multiple`、`size`；用 `<optgroup>` 分组。
- 多行文本：`<textarea rows="4" cols="30"></textarea>`；按钮：`<button type="button|submit|reset">`。
- 常用属性：`placeholder`、`required`、`disabled`、`readonly`、`maxlength`、`min`/`max`、`step`、`accept`（文件类型筛选）。

### 017 块元素与行内元素（内联元素）
- **块级元素**：`div`、`p`、`h1`–`h6`、`ul`/`ol`/`li`、`table`、`form`、`section`、`header` 等。独占一行，可设宽高，默认宽度撑满父容器。
- **行内元素**：`span`、`a`、`strong`、`em`、`label` 等。不独占一行，宽高直接的 `width/height` 无效，垂直方向 padding/margin 表现特殊。
- **行内块元素** `inline-block`：不独占一行，同时可设宽高；`img`、`input` 属于替换元素，虽默认行内却可设宽高。
- 用 CSS `display` 互转：`block` / `inline` / `inline-block` / `none`。
- 嵌套规则：块级可包含块级和行内；**行内不要套块级**；`<p>` 不能包含块级元素；`<a>` 不要嵌套 `<a>`。
- 结构容器用 `div`，文字片段用 `span`。

### 018 HTML5 新增标签
- 语义化结构标签：`<header>` 页头、`<nav>` 导航、`<main>` 主体、`<section>` 区块、`<article>` 独立文章、`<aside>` 侧栏、`<footer>` 页脚。
- 其他：`<figure>` + `<figcaption>` 图文、`<time>` 时间、`<mark>` 高亮、`<progress>` 进度、`<meter>` 度量、`<details>` + `<summary>` 折叠、`<dialog>` 对话框。
- 多媒体：`<video controls><source src="a.mp4" type="video/mp4"></video>`，`<audio>` 同理；可加 `autoplay`、`loop`、`muted`、`poster`。
- 新增表单类型：`email`、`url`、`number`、`range`、`date`、`time`、`color`、`search`，浏览器会提供基础校验/专用控件。
- 语义化好处：SEO、无障碍、可读性和可维护性；旧浏览器可用 CSS `display: block` 兼容。

---

## 第二章 CSS3（019–038）

### 019 CSS 简介
- CSS = 层叠样式表（Cascading Style Sheets），负责表现；与 HTML 结构分离，便于复用和维护。
- 语法：`选择器 { 属性: 值; 属性: 值; }`；注释 `/* ... */`。
- 「层叠」：多个规则作用到同一元素时，按**优先级、来源、书写顺序**决定最终样式。
- 浏览器先按 HTML 建 DOM 树，再结合 CSS 规则生成渲染树，然后布局、绘制。
- 每个浏览器都有默认样式（margin、标题字号等），实际项目常先做基础重置。

### 020 CSS 的引入方式
```html
<!-- 1. 行内样式：直接写在标签上 -->
<p style="color: red; font-size: 16px;">文字</p>

<!-- 2. 内部样式：写在 head 的 style 中 -->
<style>
  p { color: red; }
</style>

<!-- 3. 外部样式：单独 .css 文件，推荐 -->
<link rel="stylesheet" href="css/style.css">
```
- 行内样式优先级高、无法复用，只适合临时/动态设置；内部样式适合单页小 demo；**外部样式最推荐**。
- `@import url("style.css");` 也能引入，但必须写在 CSS 开头，串行加载、性能不如 `link`，不推荐。
- 同一元素、同优先级时，后写的覆盖先写的；`!important` 会强行提高优先级，慎用。
- `<link>` 放在 `<head>` 中，先加载样式再显示页面，避免闪烁。

### 021 选择器一
- 基础选择器：标签选择器 `p`、类选择器 `.box`、id 选择器 `#header`、通配符 `*`。
- 类可复用，一个元素可写多个类（`class="box active"`）；id 在整个页面必须唯一，且样式优先级高于类，通常留给 JS/锚点。
- 复合选择器：并集 `h1, h2`；交集 `p.intro`；多重类 `.box.active`。
- 命名规范：小写英文/数字/连字符/下划线，语义化（`.nav`、`.btn-primary`），避免 `.a1`、`.red`。
- 示例：`.box.active { background: #f0f0f0; }`。

### 022 选择器二
- 伪类（单冒号）：`:link`、`:visited`、`:hover`、`:active`、`:focus`、`:first-child`、`:last-child`、`:nth-child(n)`、`:nth-of-type(n)`、`:not(...)`。
  - 链接顺序建议 **LVHA**：link → visited → hover → active；`:hover` 要写在 `:visited`/`:link` 之后。
- 伪元素（双冒号）：`::before`、`::after`（必须写 `content`）、`::first-line`、`::first-letter`、`::selection`。
  - 清除浮动、装饰图标、文字前后缀常用 `::after`。
- 属性选择器：`[type]`、`[type="text"]`、`[href^="https"]`（开头）、`[href$=".pdf"]`（结尾）、`[title*="前端"]`（包含）。
- `nth-child(2n+1)` 选奇数项，`nth-child(3n)` 每 3 个选一个；注意 `nth-child` 按同一父元素下所有兄弟计数，`nth-of-type` 只数同标签。

### 023 字体属性
- `font-family`：可列多个字体，用英文逗号分隔，从前往后匹配；中文兜底常用「Microsoft YaHei」、`sans-serif`。
- `font-size`：常用 `px`/`rem`/`em`/`%`；`1rem` 相对根元素字体大小，移动端适配常用 rem。
- `font-weight`：`normal`(400)、`bold`(700) 或 100–900；`font-style`：`normal`/`italic`。
- `line-height`：行高，数字（如 `1.6`，相对字号）或长度；行高=字号可制作单行垂直居中效果。
- 简写：`font: italic 700 16px/1.6 "Microsoft YaHei", sans-serif;` 至少要有字号和字体族。
- 字体只在用户设备已安装时生效；自定义字体见 038。

### 024 背景属性
```css
.banner {
  height: 300px;
  background: #222 url(images/banner.jpg) center/cover no-repeat fixed;
}
```
- `background-color`、`background-image: url(...)`、`background-repeat`（repeat/repeat-x/repeat-y/no-repeat）。
- `background-position`：关键字（left/center/right、top/center/bottom）、百分比、长度；`center center` 最常用。
- `background-size`：`cover` 铺满且裁切、`contain` 完整显示可能留白、也可写 `100% 100%`（会拉伸）、`auto`。
- `background-attachment: fixed` 固定于视口；`background-clip`/`background-origin` 控制绘制/定位区域。
- 简写顺序灵活，日常最常用 `background: url() center/cover no-repeat;`；多层背景用逗号分隔。

### 025 文本属性
- `color`、`text-align`（left/center/right/justify）、`text-decoration`（none/underline/line-through）、`text-indent`（首行缩进）。
- `line-height`、`letter-spacing`（字间距）、`word-spacing`（词间距）、`text-transform`（大小写转换）。
- `text-shadow`：`text-shadow: 2px 2px 4px rgba(0,0,0,.3);`（水平/垂直/模糊/颜色）。
- `white-space: nowrap` 强制不换行；配合 `overflow: hidden`、`text-overflow: ellipsis` 做**单行省略**：
```css
.title {
  width: 200px;
  overflow: hidden;
  white-space: nowrap;
  text-overflow: ellipsis;
}
```
- 多行省略可用 `-webkit-line-clamp`（需 `display: -webkit-box; -webkit-box-orient: vertical; overflow: hidden;`），兼容性需注意。

### 026 表格属性
- `border-collapse: collapse` 合并相邻边框，`separate` 分开（可配 `border-spacing`）。
- `table { width: 100%; }`、`th/td { padding: 8px 12px; border: 1px solid #ccc; }`。
- `text-align` 水平对齐、`vertical-align` 垂直对齐（top/middle/bottom）。
- `caption-side: top/bottom` 控制标题位置；`empty-cells` 控制空单元格边框；`table-layout: fixed` 让列宽按设定值分配、渲染更稳定。
- 表格中使用 `th` 做表头更语义化；响应式数据表格常外包一个可横向滚动的容器。

### 027 关系选择器
- **后代**：`A B`（空格），A 的所有后代 B，包括孙子。
- **子代**：`A > B`，只选直接子元素。
- **相邻兄弟**：`A + B`，紧挨在 A 后面的第一个 B（同父）。
- **通用兄弟**：`A ~ B`，A 后面的所有 B（同父）。
- 例：`.nav li a` 与 `.nav > li > a` 范围完全不同；`.box + p` 只作用紧邻的一个，`.box ~ p` 作用后面全部。
- 关系选择器从左向右匹配；选择器越简单越易维护。

### 028 CSS 盒子模型
- 每个元素都是一个盒子：**内容 content → 内边距 padding → 边框 border → 外边距 margin**。
- 默认 `box-sizing: content-box`：`width` 只算内容区，实际宽度还要加 padding 和 border。
- 推荐全局：
```css
* { box-sizing: border-box; }
```
  此时 `width` = content + padding + border，更符合直觉。
- `padding` 不能为负；`margin` 可以为负。padding 1–4 个值的顺序是上、右、下、左（顺时针），简写规则同 margin。
- 块级元素水平居中：`margin: 0 auto;`（需有宽度）。
- **外边距塌陷**：上下相邻块级元素的垂直 margin 会合并，取较大值；父子间顶部 margin 也可能塌陷。可用 padding/border、`overflow: hidden`、BFC、Flex 等规避。
- 边框：`border: 1px solid #ccc;`（宽度/样式/颜色）；`border-radius` 圆角；`outline` 不占空间，常用于聚焦提示。
- DevTools 的盒模型示意图可以直接看各层尺寸。

### 029 弹性盒子模型
```css
.container {
  display: flex;
  justify-content: space-between; /* 主轴对齐 */
  align-items: center;            /* 交叉轴对齐 */
  gap: 16px;
}
.item { flex: 1; }
```
- 容器设 `display: flex` 后，子元素成为 flex item；默认主轴为水平方向（row），交叉轴为垂直方向。
- 容器属性：`flex-direction`（row/row-reverse/column/column-reverse）、`flex-wrap`、`justify-content`（flex-start/end/center/space-between/space-around/space-evenly）、`align-items`（stretch/start/end/center/baseline）、`align-content`（多行）、`gap`。
- 项目属性：`flex-grow`（放大）、`flex-shrink`（收缩）、`flex-basis`（基准尺寸）、`flex` 简写（`flex: 1` ≈ `1 1 0`）、`order`、`align-self`。
- 常见布局：导航栏（左右两端对齐）、卡片等分（每个 `flex: 1`）、水平垂直居中（`justify-content: center; align-items: center`）。
- 注意 flex item 默认 `min-width: auto`，内容可能撑破布局，可加 `min-width: 0`。

### 031 浮动
> 课程编号从 029 直接跳到 031，**没有 030**。
- `float: left | right | none`；元素浮动后脱离普通文档流，但文字/行内内容仍会围绕它（图文环绕）。
- 浮动元素会变成块级盒子的行为，可以设置宽高；多个浮动元素横向排列，空间不够时换行。
- 父元素高度塌陷：父容器无法感知浮动子元素高度，可能导致后续布局上移。
- 传统两栏/多栏布局会用浮动，但现代开发优先 Flex/Grid。
- 示例：`img { float: left; margin-right: 12px; }` 实现图文环绕。

### 032 清除浮动
- `clear: left | right | both`：让当前元素移动到前面浮动元素的下方。
- 常用清除方案：
  1. 父元素 `overflow: hidden`（或 auto）触发 BFC，包含浮动；可能裁切溢出内容/影响滚动。
  2. 浮动元素后加空标签 `<div style="clear: both"></div>`：简单但多余标签。
  3. **伪元素 clearfix**（推荐的传统方案）：
```css
.clearfix::after {
  content: "";
  display: block;
  clear: both;
}
```
  4. 父元素 `display: flow-root;`：现代 BFC 方案。
- 用 Flex/Grid 布局时基本不再需要清除浮动。

### 033 定位
- `position: static`（默认，不定位）、`relative`、`absolute`、`fixed`、`sticky`；配合 `top/right/bottom/left`、`z-index` 使用。
- **relative**：相对自身原位置偏移，不脱离文档流、保留原空间；常作为绝对定位的参照物。
- **absolute**：脱离文档流，相对「最近的已定位（非 static）祖先」定位；没有就相对初始包含块（页面）；**子绝父相**是常用口诀。
- **fixed**：相对浏览器视口定位，不随页面滚动；适合返回顶部、固定头部/侧栏。
- **sticky**：在滚动到阈值前相对定位，之后「粘」在指定位置；需给 `top` 等阈值，且父容器不能 `overflow: hidden`（否则可能失效）。
- `z-index` 只对已定位（或 flex/grid 子项）的元素生效，数值越大越靠上；合理使用层叠上下文。
- 示例（绝对定位居中）：
```css
.box { position: relative; }
.box .inner {
  position: absolute;
  top: 50%; left: 50%;
  transform: translate(-50%, -50%);
}
```

### 034 CSS3 新特性
- **圆角** `border-radius`；**阴影** `box-shadow`（水平/垂直/模糊/扩散/颜色）、`text-shadow`。
- **渐变**：`linear-gradient(direction, color1, color2)`、`radial-gradient(...)`；可作为 `background-image`。
- **颜色**：`rgba()`、`hsla()`、`opacity`（整体透明度，含子元素；只改背景透明度用 rgba 背景色）。
- **过渡** `transition: property duration timing-function delay;`，需设置在变化前后都存在的属性上。
- **变换** `transform`：`translate()` 平移、`rotate()` 旋转、`scale()` 缩放、`skew()` 倾斜；`transform-origin` 改原点；3D 有 `perspective`、`translate3d` 等。
- 其他：`box-sizing`、新选择器、CSS 自定义属性（`--color: red;` 配合 `var(--color)`）、多列 `column-count`、`filter`、边框图片等；旧特性可能加 `-webkit-` 等前缀。
- `transform` 不改变元素的文档流占位，适合做动画/居中微调。

### 035 动画
```css
@keyframes move {
  0%   { transform: translateX(0); }
  50%  { transform: translateX(100px); }
  100% { transform: translateX(0); }
}
.loading {
  animation: move 1.5s ease-in-out infinite alternate;
}
```
- `@keyframes 名称 { 0% {...} 100% {...} }`，可用百分比定义多个关键帧。
- 属性：`animation-name`、`animation-duration`、`animation-timing-function`、`animation-delay`、`animation-iteration-count`（`infinite`）、`animation-direction`（`alternate` 往返）、`animation-fill-mode`（`forwards` 保留结束状态等）、`animation-play-state`。
- 简写：`animation: 名称 时长 缓动 延迟 次数 方向 填充;` 通常至少写名称和时长。
- 与 `transition` 的区别：transition 需要状态变化触发且只过渡一次；animation 由关键帧驱动，可循环、可自动运行。
- 多动画用逗号分隔；性能上优先动画 `transform`、`opacity`，避免频繁改动宽高。

### 036 媒体查询
```css
@media screen and (max-width: 768px) {
  .nav { display: none; }
}
```
- 响应式设计 = 一套代码适配不同屏幕；先在 `<head>` 加 `<meta name="viewport" content="width=device-width, initial-scale=1.0">`。
- 语法：`@media 类型 and (条件) { ... }`；条件如 `(max-width: 768px)`、`(min-width: 992px)`、`(orientation: landscape)`。
- `,` 表示或，`not` 取反，`only` 防止旧浏览器误读；媒体查询应写在普通样式之后以便覆盖。
- 断点可参考 576 / 768 / 992 / 1200px；**移动优先**用 `min-width` 从小到大写，桌面优先用 `max-width` 从大到小写。
- 其他方式：`<link rel="stylesheet" media="(max-width: 768px)" href="m.css">`；尺寸尽量用 `%`、`rem`、`vw/vh`、`max-width` 等自适应单位。

### 037 雪碧图
- CSS Sprite：把多张小图合成一张大图，通过 `background-position` 的负偏移显示其中一部分。
```css
.icon {
  width: 24px; height: 24px;
  background: url(sprite.png) no-repeat;
}
.icon-user { background-position: -24px 0; }
```
- 优点：减少 HTTP 请求，小图标集中管理、加速加载；缺点：制作/维护成本高，图片改动要重算位置，响应式缩放不便。
- 工具可自动生成雪碧图和对应 CSS；现代项目更多用字体图标、SVG symbol、打包资源。
- 注意 `background-position` 的方向：向左/向上移，偏移量取负。

### 038 字体图标
- 原理：把图标做成字体文件，用文字的方式显示；矢量、放大不失真、可改 `color`、体积小。
- 常见来源：阿里 Iconfont（iconfont.cn）、Font Awesome。
- 使用流程：选图标 → 加入项目/购物车 → 下载 → 解压 → 把字体文件和 CSS 引入项目 → 按类名使用。
```html
<link rel="stylesheet" href="iconfont/iconfont.css">
<i class="iconfont icon-user"></i>
```
- 本质是 `@font-face` + 伪元素 `content` 里的 Unicode 码点；字体文件常见格式 woff2、woff、ttf。
- 注意 CSS 中字体路径是否相对 CSS 文件正确；离线项目要带字体文件，CDN 方案要保证网络可用。

---

## 第三章 JavaScript 基础（039–095）

### 039 JavaScript 简介
- JavaScript 1995 年诞生于 Netscape，由 **ECMAScript（语法标准）+ DOM（文档对象模型）+ BOM（浏览器对象模型）** 组成。
- 解释型/即时编译语言，代码由 JS 引擎执行；浏览器和 Node.js 都能运行。
- 用途：网页交互、表单验证、DOM 操作、动画、网络请求、前后端开发等。
- 特点：弱类型（变量的值可换类型）、动态类型、基于对象、单线程 + 事件循环。
- 学习顺序：语法 → 流程控制 → 数据容器（字符串/数组/对象）→ 函数 → DOM/事件 → ES6/Vue。
- 第一个脚本：在 HTML 的 `<body>` 末尾写 `<script> console.log("Hello JS"); </script>`。

### 040 JavaScript 语句、标识符
- 语句是执行单位，通常用分号结束；JS 有自动分号插入（ASI），但知道哪里该写分号更安全。
- 严格区分大小写：`Name` 与 `name` 不同。
- 标识符规则：由字母、数字、`_`、`$` 组成，不能以数字开头，不能是关键字/保留字，不使用中文和特殊符号。
- 推荐小驼峰命名：`userName`、`maxCount`；常量可用全大写；命名要有语义。
- 常见关键字：`var`、`function`、`if`、`else`、`for`、`while`、`return`、`true`、`false`、`null`、`typeof` 等。
- 示例：`var age = 18;`、`var $box = document.querySelector(".box");`。

### 041 变量
```js
var uname = "张三"; // 声明并初始化
uname = "李四";     // 重新赋值
var x;              // 只声明，值是 undefined
```
- 变量 = 存储数据的容器；`var 名称 = 值;` 声明+初始化。
- 只声明不赋值时值为 `undefined`；未声明就使用会报错（非严格模式下赋值为隐式全局变量，但非常危险）。
- 变量本身没有固定类型，可以重新赋值为其他类型（弱类型）；这既灵活也容易出错。
- `var` 允许重复声明，且存在变量提升（声明提升、赋值不提升）；块级作用域问题将在 ES6 的 `let/const` 中解决。
- 常量用 `const`，块级变量用 `let`（096 之后学），现阶段先掌握 `var`。

### 042 JavaScript 引入到文件
```html
<!-- 外部文件，推荐 -->
<script src="js/main.js"></script>

<!-- 内部脚本 -->
<script>
  console.log("hello");
</script>
```
- 外链 `<script>` 标签内不要再写代码，写了也不会执行；`src` 路径相对 HTML 文件。
- 位置：放在 `<body>` 结束标签前，保证 DOM 已加载；或放 `<head>` 并用 `defer`（脚本下载后、DOM 解析完再按顺序执行）、`async`（下载完立刻执行、不保证顺序）。
- `type="text/javascript"` 在 HTML5 中可以省略。
- 多个脚本按页面出现顺序执行；外链文件便于缓存和复用。

### 043 JavaScript 注释与常见输出方式
- 单行注释 `// ...`，多行注释 `/* ... */`；注释不能嵌套；调试时可以快速注释代码块。
- 输出方式：
  - `console.log()` / `console.warn()` / `console.error()`：控制台输出，最常用；
  - `alert("提示")`：弹窗，会阻塞页面；
  - `confirm("确定吗？")`：返回 `true/false`；
  - `prompt("请输入")`：返回字符串或 `null`；
  - `document.write()`：直接写文档，**页面加载后调用会覆盖原文档**，不推荐；
  - `console.log()` 加 `console.table()` 看数组/对象更直观。
- 调试用 `F12` → Console；`debugger;` 可让代码在指定位置断住。

### 044 数据类型
- **原始类型**：`string` 字符串、`number` 数字、`boolean` 布尔、`null` 空值、`undefined` 未定义，以及 ES6 的 `symbol`、现代的 `bigint`。
- **引用类型**：`object`（对象、数组、函数、Date 等本质都是对象）。
- `number` 包含整数、小数、`NaN`、`Infinity`；所有数字都是双精度浮点，`0.1 + 0.2 !== 0.3`。
- 字符串用单/双引号或反引号；转义 `\n`、`\t`、`\\`、`\'`、`\"`。
- `null` 表示「有意置空」，`undefined` 表示「未赋值/不存在」；两者 loosely 相等，但严格不相等。
- JavaScript 变量没有类型，**值有类型**；用 `typeof` 检测。

### 045 typeof 运算符
| 表达式 | 结果 |
|---|---|
| `typeof "abc"` | `"string"` |
| `typeof 123` | `"number"` |
| `typeof true` | `"boolean"` |
| `typeof undefined` | `"undefined"` |
| `typeof null` | `"object"`（历史遗留 bug） |
| `typeof {}` | `"object"` |
| `typeof []` | `"object"` |
| `typeof function(){}` | `"function"` |
| `typeof Symbol()` | `"symbol"` |
| `typeof 10n` | `"bigint"` |
- `typeof` 返回字符串；`typeof 未声明变量` 返回 `"undefined"`，不会报错。
- `typeof null === "object"` 是历史遗留，判断 null 要直接 `value === null`。
- 数组不能用 typeof 判断，用 `Array.isArray()`（068）。

### 046 运算符之算术运算符
- `+ - * / %`（取余）、`**`（幂）、自增 `++`、自减 `--`、一元 `+`/`-`。
- `+` 两边只要有一个是字符串就做**字符串拼接**；其他算术运算符会尝试转成数字。
  - `"5" + 2` → `"52"`；`"5" - 2` → `3`；`true + 1` → `2`；`undefined + 1` → `NaN`。
- `NaN` 与任何值运算结果仍是 `NaN`，且 `NaN !== NaN`；可用 `Number.isNaN(x)` 判断。
- 除以 0 得到 `Infinity`/`-Infinity`；`%` 的结果符号与被除数一致。
- 自增：`i++` 先用后加，`++i` 先加后用；一元 `+x` 可把字符串转成数字。
- 运算优先级：括号 > 乘除/取余 > 加减 > 比较 > 逻辑；不确定就加括号。

### 047 运算符之赋值运算符
- `=` 赋值；复合赋值 `+= -= *= /= %= **=`。
- `a += b` 等价于 `a = a + b`（但左侧只求值一次）；`+=` 遇到字符串会拼接。
- 支持链式赋值：`a = b = c = 1;`（从右向左）。
- 例：`let total = 0; total += 10;`；`str += "!"`。
- 赋值是表达式，会返回赋的值；但不要把 `=` 误写成条件判断里的 `==`。

### 048 运算符之比较运算符
- 关系：`> < >= <=`；相等：`== !=`（会类型转换）、`=== !==`（严格相等，类型和值都相同）。
- 推荐一律用 `===`/`!==`：
  - `"5" == 5` → true，`"5" === 5` → false；
  - `null == undefined` → true，`null === undefined` → false；
  - `0 == ""`、`0 == false` 都为 true，容易踩坑。
- 任何值与 `NaN` 比较（除 `!=`/`!==`）都是 false。
- 字符串比较按字典序逐字符比较，`"10" < "2"` 为 true（不是数字比较）。
- 对象比较的是**引用地址**，`{} === {}` 为 false；比较内容需要自己实现或使用工具。

### 049 运算符之布尔运算符
- `&&`（且）、`||`（或）、`!`（非）；返回的不一定是布尔值，而是**短路后的操作数**。
- 短路：`false && 后面的表达式不执行`；`true || 后面的表达式不执行`——常用来做默认值或守卫。
- 假值（falsy）只有：`false`、`0`、`-0`、`0n`、`""`、`null`、`undefined`、`NaN`；其余都是真值（包括 `[]`、`{}`、`"0"`）。
- `!!x` 可把任意值转成布尔值；`if (x)` 会自动做真值判断。
- 注意：`"" || "默认"` 可用，但 `0 || 10` 会得到 10（0 是假值），默认值场景要考虑清楚。

### 050 条件语句之 if 语句
```js
if (score >= 60) {
  console.log("及格");
}
```
- 语法：`if (条件) { 条件为真时执行 }`；条件会自动转为布尔值。
- 建议始终写花括号，即使只有一行，避免后续加代码出错。
- 常见错误：`if (x = 1)`（赋值，恒真）——应为 `if (x === 1)`；条件里别写 `NaN` 这类永远为假的值。
- 多分支用 `else if`（051）；嵌套 if 会增加复杂度，可用提前 return 或 switch 简化。

### 051 条件语句之 if...else
```js
if (score >= 90) {
  level = "A";
} else if (score >= 80) {
  level = "B";
} else if (score >= 60) {
  level = "C";
} else {
  level = "D";
}
```
- `if (条件) {...} else {...}`：二选一；`else if` 可以串联多个互斥分支。
- 执行时从上到下，命中第一个为真的分支后，后面的分支就不再判断。
- 区间判断注意顺序：从高到低或从低到高，顺序错了会导致永远走某个分支。
- 最后通常写 `else` 作为兜底；判断相等且是离散值时，可考虑 switch（052）。

### 052 条件语句之 Switch
```js
switch (day) {
  case 1:
  case 2:
    console.log("工作日");
    break;
  case 6:
  case 7:
    console.log("周末");
    break;
  default:
    console.log("未知");
}
```
- `switch (表达式) { case 值: ...; break; default: ... }`。
- 匹配使用**严格相等 `===`**；`case "1"` 与 `case 1` 不同。
- 忘记 `break` 会继续执行后面的 case（穿透）；多个 case 共用代码时可以有意图地省略 break。
- `default` 可放在任意位置（通常最后），都不匹配时执行。
- 适合枚举型、离散值判断；复杂区间判断仍用 if/else。

### 053 三元运算符
```js
var result = score >= 60 ? "及格" : "不及格";
```
- 语法：`条件 ? 表达式1 : 表达式2`；条件为真取表达式1，否则取表达式2。
- 它是表达式，可直接用于赋值、传参、拼接；两个分支都只能是表达式，不能写语句。
- 可嵌套：`a ? b : c ? d : e`，但嵌套多了可读性差，建议改用 if/else。
- 常见用途：二选一赋值、根据状态显示文字。

### 054 循环语句之 for
```js
for (var i = 0; i < 5; i++) {
  console.log(i); // 0 1 2 3 4
}
```
- 执行顺序：初始化（一次）→ 判断条件 → 执行循环体 → 执行更新表达式 → 再判断……直到条件为假。
- 三部分都可用逗号写多个表达式，也都可以省略（省略条件会死循环，需配合 break）。
- `var` 声明的 `i` 在循环结束后仍可访问；ES6 的 `let` 会为每轮创建块级作用域。
- 循环数组时用 `i < arr.length`，缓存 length 可避免每轮读取。
- 嵌套循环：外层控制行、内层控制列（055 实操）。

### 055 for 循环语句实操
- 1–100 求和：
```js
var sum = 0;
for (var i = 1; i <= 100; i++) sum += i;
console.log(sum); // 5050
```
- 九九乘法表：
```js
for (var i = 1; i <= 9; i++) {
  var row = "";
  for (var j = 1; j <= i; j++) row += j + "×" + i + "=" + (i * j) + "\t";
  console.log(row);
}
```
- 打印直角三角形：
```js
for (var i = 1; i <= 5; i++) console.log("*".repeat(i));
```
- 思路：先找「行」和「列」的规律，外层控行、内层控列；累加器要在循环外初始化。
- `"*".repeat(n)` 是字符串方法，也可用内层循环拼接。

### 056 循环语句之 while
```js
var i = 0;
while (i < 5) {
  console.log(i);
  i++;
}
```
- `while (条件) { ... }`：先判断后执行，适合「不知道要循环多少次」的场景。
- `do { ... } while (条件);`：先执行一次再判断，循环体至少执行一次（注意结尾分号）。
- 必须让循环条件在某个时刻变为假，否则死循环；初始值和自增/自减不要漏。
- 可以用 `break` 提前结束；用 `continue` 跳过本轮（057）。

### 057 break 语句和 continue 语句
- `break`：立即结束**当前这一层**循环或 switch 语句。
- `continue`：结束本轮循环，直接进入下一次迭代（不会跳过后面的更新表达式）。
- 只影响所在的最内层循环；嵌套时外层循环继续。
- 标签语句（少用）：`outer: for (...) { break outer; }` 可跳出多层。
- 例：输出 1–10 中除 3 外的数：`if (i === 3) continue;`；找到第一个满足条件的数后 `break`。

### 058 字符串
- 字符串是原始类型，但可以像对象一样调用方法（临时包装成 String 对象）。
- 字面量 `"abc"`、`'abc'`、模板字符串 `` `abc` ``；`new String("abc")` 不推荐（会得到对象）。
- `length` 属性取长度；用索引 `str[0]`/`str.charAt(0)` 取字符，索引从 0 开始。
- 字符串**不可变**：所有字符串方法都返回新字符串，不会修改原字符串。
- 常用转义：`\n` 换行、`\t` 制表、`\\` 反斜杠、`\'`、`\"`。
- 拼接用 `+` 或模板字符串 `${}`；与数字相加时注意隐式转换。

### 059 字符串方法 charAt
- `str.charAt(index)` 返回指定位置的字符；超出范围返回空字符串 `""`。
- `str[index]` 效果类似，但越界返回 `undefined`；`charCodeAt(index)` 返回字符编码。
- 遍历字符串：`for (var i = 0; i < str.length; i++) str.charAt(i)`。
- 例：`"hello".charAt(1)` → `"e"`；`"hello".charAt(99)` → `""`。
- 中文、emoji 的 length/索引以 UTF-16 码元计，emoji 可能占 2 个长度；需要按字符处理可用 `Array.from(str)` 或 `[...str]`。

### 060 字符串方法 concat
- `str.concat(str1, str2, ...)` 拼接一个或多个字符串，返回新字符串。
- 不改变原字符串；参数不是字符串时会先转成字符串。
- 效果与 `+` 基本一致；更常用 `+` 或模板字符串。
- 例：`"Hello".concat(" ", "World")` → `"Hello World"`。

### 061 字符串方法 substring
- `str.substring(start, end)`：截取 `[start, end)`，含头不含尾；省略 end 截到末尾。
- 参数为负数按 0 处理；如果 start > end，会自动交换位置。
- `substring` 不支持负数索引；需要从末尾倒数用 `slice`（slice 支持负索引）。
- 例：`"JavaScript".substring(0, 4)` → `"Java"`；`"JavaScript".substring(4, 0)` → `"Java"`。
- 不会修改原字符串。

### 062 字符串方法 substr
- `str.substr(start, length)`：从 start 开始截取指定长度；省略 length 截到末尾。
- start 为负数时从字符串末尾倒数；length ≤ 0 时返回空字符串。
- `substr` 已被标记为废弃（deprecated），新代码建议用 `slice(start, end)` 或 `substring`。
- 三者对比：`slice` 支持负数、`substring` 会自动处理大小顺序、`substr` 第二个参数是长度。
- 例：`"JavaScript".substr(4, 6)` → `"Script"`；`"JavaScript".slice(-6)` → `"Script"`。

### 063 字符串方法 indexOf
- `str.indexOf(searchValue, fromIndex)`：返回子串第一次出现的索引，找不到返回 `-1`。
- `lastIndexOf` 从后往前找；`fromIndex` 指定起始搜索位置。
- 区分大小写；模糊匹配前可用 `toLowerCase()`/`toUpperCase()` 统一大小写。
- 常用于判断子串是否存在：`str.indexOf("abc") !== -1`；ES6 新增 `includes()` 更直观。
- 例：`"banana".indexOf("na")` → `2`；`"banana".lastIndexOf("na")` → `4`。

### 064 字符串方法 trim
- `str.trim()` 去掉字符串首尾的空白（空格、制表、换行等），返回新字符串，不修改原字符串。
- `trimStart()`/`trimEnd()` 只去一侧（ES2019）。
- 常见用途：去除用户输入首尾空格后再校验、比较或提交。
- 注意：中间的空格不会被删除；全是空格的字符串 `trim()` 后为 `""`。
- 例：`"  hello  ".trim()` → `"hello"`。

### 065 字符串方法 split
- `str.split(separator, limit)`：按分隔符拆成数组，返回新数组；不传分隔符则得到 `[原字符串]`。
- `separator` 可以是字符串或正则；`limit` 限制返回的元素个数；`""` 会把字符串逐字符拆开。
- 不修改原字符串；常用于解析 CSV、日期、URL 参数等。
- 例：
```js
"2024-01-01".split("-");          // ["2024","01","01"]
"abc".split("");                  // ["a","b","c"]
"a,b,c".split(",", 2);            // ["a","b"]
```
- 回文判断小技巧：`str.split("").reverse().join("") === str`。

### 066 数组
- 字面量 `var arr = [1, "a", true, null];`；`new Array(3)` 创建长度为 3 的空数组，`new Array(1,2)` 创建元素为 1、2 的数组。
- 索引从 0 开始，用 `arr[0]` 访问；`arr.length` 取长度；越界访问返回 `undefined`。
- 元素可以是任意类型，可以嵌套；数组本质也是对象（typeof 为 object）。
- `length` 可读可写：增大产生空槽（empty），缩小会截断后面的元素。
- 数组是引用类型，赋值给另一个变量引用的是同一内存地址，修改会相互影响；克隆要用 `slice()`/`[...arr]` 等（浅拷贝）。
- 修改元素：`arr[1] = 100;`。

### 067 数组的遍历
```js
var arr = ["HTML", "CSS", "JS"];
for (var i = 0; i < arr.length; i++) console.log(i, arr[i]);

arr.forEach(function (item, index, array) {
  console.log(index, item);
});
```
- for 循环：最灵活，可 `break`/`continue`，性能好。
- `forEach((item, index, array) => {})`：每个元素执行一次回调；**不能用 break/continue**，也无法中途返回整个函数（只能用 return 跳过当前回调）。
- `for...in` 遍历的是「键」（数组即索引字符串），还会包含原型上的可枚举属性，不推荐用来遍历数组。
- `for...of`（ES6）直接遍历元素值，可读性好，支持 break/continue。
- 遍历时不要边遍历边用 splice 修改数组，容易漏项。

---

### 068 数组静态方法 Array.isArray
- `Array.isArray(value)` 判断是否是数组，返回布尔值。
- `typeof []` 是 `"object"`；`instanceof Array` 在跨 iframe 时可能失效，`Array.isArray` 更可靠。
- 注意它不会判断「类数组」（如 `arguments`、`NodeList`）为数组。
- 例：`Array.isArray([])` → true；`Array.isArray({})` → false；`Array.isArray("a")` → false。

### 069 数组方法 push_pop
```js
var arr = [1, 2];
console.log(arr.push(3, 4)); // 4，返回新长度
console.log(arr.pop());      // 4，返回被删除的元素
console.log(arr);            // [1, 2, 3]
```
- `push(value...)`：在末尾追加，返回新长度；`pop()`：删除并返回最后一个元素，空数组返回 `undefined`。
- 两者都**直接修改原数组**，常用于栈（后进先出）。
- `push` 可一次传多个值；`pop` 不需要参数。
- 常见错误：写 `arr = arr.push(1)`，结果把数组变成了长度数字。

### 070 数组方法 shift_unshift
- `shift()`：删除并返回第一个元素，空数组返回 `undefined`；`unshift(value...)`：在开头插入，返回新长度。
- 都会修改原数组；`unshift`/`shift` 需要移动其余元素，性能不如操作数组末尾。
- 队列（先进先出）常用 `push` + `shift`。
- 例：`[1,2,3].shift()` → `1`；`[1,2].unshift(0)` → 返回 3，数组变 `[0,1,2]`。

### 071 数组方法 join
- `arr.join(separator)`：把数组元素拼成字符串，默认分隔符是逗号；不传或传 `undefined` 用逗号。
- 不修改原数组；`null`/`undefined` 元素会变成空字符串；可传 `""` 无缝拼接。
- 常与 `split`/`reverse` 搭配：`str.split("").reverse().join("")`。
- 例：`[1,2,3].join("-")` → `"1-2-3"`；`["a","b"].join("")` → `"ab"`。

### 072 数组方法 concat
- `arr.concat(value, arr2, ...)`：合并数组/值，返回新数组，不修改原数组。
- 参数中的数组会被展开**一层**，嵌套数组不会完全展平；传入普通值会直接作为元素。
- 可用来做浅拷贝：`arr.concat()`。
- 注意：`concat` 不会像 `push` 那样修改原数组。
- 例：`[1,2].concat([3,4], 5)` → `[1,2,3,4,5]`。

### 073 数组方法 reverse
- `arr.reverse()`：原地反转数组，返回原数组的引用（`arr.reverse() === arr`）。
- 会修改原数组；如需保留原数组，先用 `slice()`/`concat()` 复制。
- 字符串没有 reverse，可 `str.split("").reverse().join("")`。
- 例：`[1,2,3].reverse()` → `[3,2,1]`。

### 074 数组方法 indexOf
- `arr.indexOf(searchElement, fromIndex)`：返回首次出现的索引，找不到返回 `-1`。
- 采用严格相等，`NaN` 永远找不到；对象按引用比较，两个内容相同的对象不相等。
- `lastIndexOf` 从后往前找；ES6 的 `includes()` 更适合判断是否存在。
- 例：`[1,2,3,2].indexOf(2)` → `1`；`[1,2,3].indexOf(4)` → `-1`。

### 075 函数
```js
function sum(a, b) {
  return a + b;
}
var total = sum(1, 2); // 3
```
- 定义：`function 函数名(参数) { ... return 结果; }`；调用时用 `函数名(实参)`。
- 参数按位置传递；实参少于形参时缺省为 `undefined`；多了会被忽略（可用 `arguments` 或 ES6 剩余参数获取全部）。
- `return` 返回结果并立即结束函数；没有 return 时函数返回 `undefined`。
- 函数声明会提升（可在定义之前调用）；函数表达式 `var f = function () {}` 不会整体提升，需先赋值。
- 作用域：函数内部声明的变量是局部变量，外部不能访问；函数可以访问外层作用域（闭包基础）。
- 传参：原始类型按值传递；对象按引用传递，函数内修改对象属性会影响外部的同一个对象。
- 函数是可复用的代码块，避免重复代码；后续 DOM 事件中大量使用函数作为回调。

### 076 对象概述
```js
var user = {
  name: "张三",
  age: 18,
  sayHi: function () { return "Hi, " + this.name; }
};
console.log(user.name);      // 点语法
console.log(user["age"]);    // 方括号语法，可放变量
```
- 对象是「键值对」的集合；键通常是字符串，值是任意类型；值可以是函数（此时称为方法）。
- 访问：`obj.key`、`obj["key"]`；键名含特殊字符或使用变量时用方括号。
- 修改/新增：`obj.age = 20; obj.email = "a@b.com";`；删除：`delete obj.email;`。
- 判断属性是否存在：`"name" in obj`；遍历属性用 `for...in`，只遍历可枚举属性。
- 对象是引用类型，赋值时共享引用；`JSON.parse(JSON.stringify(obj))` 可做简单深拷贝（有局限）。
- 方法中的 `this` 通常指向调用它的对象（事件的 `this` 在 085 另说）。

### 077 Math 对象
- `Math` 是内置对象，直接调用静态方法，不需要 `new`：`Math.max(1, 2)`。
- 常量：`Math.PI`、`Math.E`；常用：`Math.abs`（绝对值）、`ceil`（向上取整）、`floor`（向下取整）、`round`（四舍五入）、`trunc`（截断小数）。
- `Math.max(...arr)`/`Math.min(...arr)` 配合展开运算符求数组最值；`Math.pow(a,b)`、`Math.sqrt(x)`。
- `Math.random()` 返回 `[0, 1)` 的伪随机数；生成 `[min, max]` 随机整数：
```js
function randInt(min, max) {
  return Math.floor(Math.random() * (max - min + 1)) + min;
}
```
- 注意 `Math.round(-1.5)` 是 `-1`（向正方向取整），负数取整时用 `floor`/`ceil` 更明确。

### 078 Date 对象
```js
var now = new Date();
console.log(now.getFullYear(), now.getMonth() + 1, now.getDate());
console.log(now.getTime());       // 时间戳（毫秒）
console.log(Date.now());          // 当前时间戳
```
- 创建：`new Date()`（当前时间）、`new Date(2024, 0, 1)`（注意月份 0 表示 1 月）、`new Date("2024-01-01")`、`new Date(时间戳)`。
- 取值：`getFullYear`、`getMonth`(0–11)、`getDate`(1–31)、`getDay`(0–6，周日为 0)、`getHours`、`getMinutes`、`getSeconds`、`getMilliseconds`。
- 设置：`setFullYear`、`setMonth`、`setDate` 等；时间戳 `getTime()`/`Date.now()`。
- 自动溢出：`new Date(2024, 12, 1)` 会变成下一年 1 月；常用于日期计算。
- 格式化可自己拼 `getFullYear() + "-" + String(getMonth()+1).padStart(2,"0")`，或用 `toLocaleString()`；注意本地时间与 UTC 方法的区别。

### 079 DOM 概述
- DOM（Document Object Model）把 HTML 文档表示成一棵树，页面上的每个标签、文本、属性都对应节点对象。
- 节点类型：元素节点（`nodeType` 1）、文本节点（3）、注释节点（8）、文档节点（9）等。
- 常用对象层级：`window` → `document` → `html` → `head`/`body` → 元素节点。
- JS 通过 DOM API 读取/修改页面，从而让页面「动」起来；DOM 是浏览器提供的接口，不是 JS 语法的一部分。
- 操作流程：获取元素 → 修改属性/样式/内容 → 注册事件 → 处理用户交互。
- 脚本放在 `<body>` 末尾或使用 `defer`，确保获取元素时 DOM 已存在。

### 080 document 对象方法：获取元素
```js
var box = document.getElementById("box");
var items = document.getElementsByClassName("item");
var first = document.querySelector(".item");        // 第一个匹配
var all = document.querySelectorAll(".item");       // 所有匹配，静态 NodeList
```
- `getElementById(id)`：返回元素或 `null`；`getElementsByClassName`/`getElementsByTagName`/`getElementsByName` 返回**动态** HTMLCollection。
- `querySelector(css选择器)`：返回第一个匹配元素或 `null`；`querySelectorAll` 返回**静态** NodeList（不会随 DOM 变化自动更新）。
- 常用快捷属性：`document.documentElement`、`document.body`、`document.head`、`document.forms`、`document.images`。
- 遍历集合：`for` + `length`、`Array.from(list).forEach`、`[...list]`；NodeList 支持 `forEach`。
- 选择器写法与 CSS 相同；找不到时是 `null`/空集合，使用前判断。

### 081 document 对象方法：创建元素
```js
var li = document.createElement("li");
li.textContent = "新项目";
var ul = document.getElementById("list");
ul.appendChild(li); // 放在末尾
```
- `createElement(tag)` 创建元素；`createTextNode(text)` 创建文本节点；`appendChild(node)` 追加为最后一个子节点，并返回该节点。
- `insertBefore(newNode, referenceNode)` 插入到参考节点前；`removeChild(child)`/`replaceChild(new, old)`。
- `prepend()`、`append()`、`before()`、`after()`、`remove()`、`cloneNode(true)`（深拷贝）等现代方法更简洁。
- `innerHTML` 可直接写 HTML 片段，简单但注意 XSS（不要直接拼接用户输入）；`textContent` 只写纯文本。
- 大量插入时先用 `DocumentFragment` 或先拼字符串，最后一次性插入，减少重排。

### 082 Element 对象属性
- 节点通用：`nodeType`、`nodeName`、`nodeValue`、`parentNode`、`parentElement`、`childNodes`、`children`、`firstChild`、`firstElementChild`、`lastElementChild`、`nextSibling`、`nextElementSibling`、`previousElementSibling`。
- 元素属性：`id`、`className`、`classList`、`attributes`、`dataset`（`data-*` 转驼峰，如 `data-id` → `dataset.id`）。
- 属性方法：`getAttribute(name)`、`setAttribute(name, value)`、`removeAttribute(name)`、`hasAttribute(name)`。
- 内容：`innerHTML`（解析 HTML）、`innerText`（受样式影响）、`textContent`（纯文本，推荐读取文本）。
- 表单元素还有 `value`、`checked`、`disabled`、`selected` 等 DOM 属性；注意 HTML 属性（attribute）和 DOM 属性（property）不完全等同。
- `hidden = true` 可隐藏元素；修改 `id/class` 后 CSS 会自动重新匹配。

### 083 Element 获取元素位置
| 属性/方法 | 含义 |
|---|---|
| `offsetWidth/offsetHeight` | 含 padding、border、滚动条的尺寸（border-box） |
| `offsetLeft/offsetTop` | 相对 `offsetParent` 的左/上距离 |
| `offsetParent` | 定位参照祖先（不一定是父元素） |
| `clientWidth/clientHeight` | 含 padding、不含 border 和滚动条 |
| `scrollWidth/scrollHeight` | 内容总尺寸（含溢出部分） |
| `scrollTop/scrollLeft` | 已滚动距离 |
| `getBoundingClientRect()` | 相对浏览器视口的 `top/left/right/bottom/width/height` |
| `getComputedStyle(el)` | 读取最终计算样式（只读） |

- `offsetTop` 相对的是 `offsetParent`，不是视口；相对视口要用 `getBoundingClientRect().top`。
- 滚动页面：`window.scrollY`/`document.documentElement.scrollTop`；回到顶部可 `window.scrollTo({top: 0, behavior: "smooth"})`。
- `document.documentElement.scrollTop` 与 `document.body.scrollTop` 兼容性不同，现代浏览器用前者即可。
- 读布局属性（offset/scroll/getBoundingClientRect）可能触发页面重算，频繁读写时注意性能（先集中读再集中写）。

### 084 CSS 操作
```js
var box = document.getElementById("box");
box.style.backgroundColor = "red";       // 行内样式，驼峰写法
box.style.width = "200px";               // 数值要带单位（数字字符串）
box.style.cssText = "color: white; font-size: 16px;";
box.classList.add("active");             // 增删类
```
- `element.style.property` 读写的是**行内样式**；CSS 属性名转驼峰（`background-color` → `backgroundColor`）。
- `style.cssText` 一次设置多个行内样式；`style.setProperty("--main-color", "#f00")` 可设置自定义属性。
- 读取「最终生效样式」要用 `getComputedStyle(el).color`（只读），它包含来自样式表的计算结果。
- 切换样式优先 `classList.add/remove/toggle/contains/replace`；行内样式会覆盖样式表且难维护。
- 用类控制显隐：`el.classList.toggle("hidden")`；不要直接读 `el.style.display` 判断是否隐藏（可能是样式表设置的）。

### 085 事件处理程序
```js
var btn = document.getElementById("btn");

btn.onclick = function () { console.log("点击"); };

btn.addEventListener("click", function (e) {
  console.log("added", e.target);
});
```
- 事件是用户或浏览器触发的动作（点击、输入、滚动、加载等）；处理程序是事件发生时执行的函数。
- 注册方式：`el.onclick = fn`（同一事件只能绑一个，后绑覆盖前绑）、`addEventListener(type, fn, options)`（可绑多个，推荐）、HTML 属性 `onclick="..."`（不推荐）。
- 移除：`removeEventListener(type, fn)` 必须传入同一个函数引用；`onclick = null` 可移除对应处理。
- 选项：`{ once: true }` 只执行一次、`{ capture: true }` 捕获阶段执行、`{ passive: true }` 提升滚动性能。
- **事件流**：捕获（从外到内）→ 目标 → 冒泡（从内到外）；`event.stopPropagation()` 阻止继续传播。
- 绑定时的 `this` 指向绑定元素；箭头函数的 `this` 不随绑定改变（ES6 再学）。
- 页面加载相关事件：`DOMContentLoaded`（DOM 构建完）和 `window.onload`（包括图片等资源加载完）。

### 086 事件类型之鼠标事件
- 点击类：`click`（单击）、`dblclick`（双击）、`contextmenu`（右键菜单）。
- 按压类：`mousedown`、`mouseup`；移动：`mousemove`、`mouseenter`/`mouseleave`。
- `mouseover`/`mouseout` 会冒泡，鼠标移入子元素也会触发；`mouseenter`/`mouseleave` 不冒泡，只针对元素本身，做大范围悬停效果更合适。
- `wheel` 滚轮事件；`click` 通常在 `mousedown` + `mouseup` 都发生在同一元素上才触发。
- 拖拽实现思路：在要拖的元素上监听 `mousedown`，在 `document` 上监听 `mousemove` 更新位置，`mouseup` 结束；注意阻止默认选中文字。
- 鼠标坐标在 `event` 对象中（087）；右键菜单可用 `contextmenu` + `preventDefault()` 自定义。

### 087 Event 事件对象
- 事件处理函数的第一个参数就是 `event`（旧 IE 用 `window.event`，现代浏览器无需担心）。
- 常用属性：`event.type`（事件类型）、`event.target`（实际触发元素）、`event.currentTarget`（绑定处理程序的元素）、`event.bubbles`、`event.cancelable`。
- 常用方法：`preventDefault()` 阻止默认行为（如链接跳转、表单提交、右键菜单）；`stopPropagation()` 阻止冒泡。
- `target` vs `this`/`currentTarget`：在事件委托中尤其重要；`event.target` 可能是子元素，`currentTarget` 永远是绑定的元素。
- 鼠标坐标：`clientX/clientY`（相对视口）、`pageX/pageY`（相对文档，含滚动）、`screenX/screenY`（相对屏幕）；`offsetX/offsetY` 相对目标元素。
- `button`：0 左键、1 中键、2 右键；`relatedTarget`：`mouseover`/`mouseout` 相关的元素。
- 阻止默认行为后 event 可能不可取消（`cancelable` 为 false）则无效；被动监听器 `passive` 中不能 preventDefault。

### 088 事件类型之键盘事件
- 顺序：`keydown` → `keypress`（已废弃，字符键才触发）→ `keyup`。
- 常用属性：`event.key`（字符，如 `"a"`、`"Enter"`、`"ArrowUp"`）、`event.code`（物理键位，如 `"KeyA"`、`"Enter"`）、`event.keyCode`（废弃，旧代码常见）。
- 修饰键：`altKey`、`ctrlKey`、`shiftKey`、`metaKey`；`repeat` 表示长按重复。
- 常用场景：表单回车提交、ESC 关闭弹窗、方向键控制、快捷键 `event.ctrlKey && event.key === "s"`。
- 阻止默认：`event.preventDefault()`（如阻止回车换行、阻止空格滚动页面）。
- 注意中文输入法：组合输入过程中会触发 `compositionstart`/`compositionend` 等事件，实时搜索要处理 composition 状态。

### 089 事件类型之表单事件
- `focus`（获得焦点）、`blur`（失去焦点）：不冒泡；可用 `focusin`/`focusout` 冒泡版本，或捕获阶段监听。
- `input`：值每次变化立即触发；`change`：值改变且提交/失焦时触发；文本框和下拉框/单选/复选的触发时机有所不同。
- `submit`：表单提交时触发（绑定在 form 上）；`reset`：重置；`select`：用户选中文本。
- `invalid`：表单校验失败时触发；HTML5 的 `required`/`pattern`/`type` 会先做基础校验。
- 校验流程：`form.addEventListener("submit", function (e) { if (!valid) e.preventDefault(); });`。
- 注意：`<button>` 在表单内默认 `type="submit"`，不提交时要写 `type="button"`。
- 实时字数统计用 `input` 事件 + `value.length`。

### 090 事件代理（事件委托）
```js
document.getElementById("list").addEventListener("click", function (e) {
  var li = e.target.closest("li");
  if (li) console.log("点击了", li.textContent);
});
```
- 原理：事件冒泡，把监听器绑定在父元素上，通过 `event.target` 判断实际触发的子元素。
- 优点：动态新增的子元素也能响应；减少大量监听器，节省内存；代码更集中。
- 找目标：`e.target`（可能是内部 span）、`e.target.closest("li")`、`e.currentTarget`。
- 局限：不冒泡的事件（focus、blur、mouseenter 等）不能直接委托，可用 capture 或 focusin/focusout；子元素调用 `stopPropagation()` 会破坏委托。
- 常见场景：列表点击、表格行操作、动态菜单。

### 091 定时器之 setTimeout
```js
var id = setTimeout(function (name) {
  console.log("hello", name);
}, 1000, "张三");

clearTimeout(id); // 在触发前取消
```
- `setTimeout(fn, delay, ...args)`：延迟指定毫秒后执行一次，返回定时器 id；`clearTimeout(id)` 取消。
- 定时器是异步的：当前同步代码执行完后，且延迟时间到达才会执行；delay 只是「至少等待」，实际可能更晚（主线程忙）。
- 不要在定时器里传字符串（会被当成代码执行，不安全）；传函数引用。
- `delay` 省略或为 0 表示尽快执行（仍会等当前同步代码结束），常用于把任务推迟到下一轮事件循环。
- 页面被阻塞（alert/重活）时，计时会被推迟；应用：延迟关闭提示、防抖基础、延迟加载。

### 092 定时器之 setInterval
```js
var timer = setInterval(function () {
  console.log(new Date().toLocaleTimeString());
}, 1000);

clearInterval(timer); // 清除
```
- `setInterval(fn, interval, ...args)` 每隔指定毫秒重复执行，返回 id；`clearInterval(id)` 清除。
- 定时器是全局的，页面卸载前或组件销毁时记得清理，避免内存泄漏和多余操作。
- 执行时间不精确，且回调耗时较长时可能堆积/跳帧；需要「上一次执行完再等下一次」时，用递归 `setTimeout`。
- 后台标签页中浏览器会节流定时器，时钟/轮播不要依赖精确刻度，可用真实时间校准。
- 应用：时钟、倒计时、轮播图自动播放、轮询。

### 093 防抖（debounce）
```js
function debounce(fn, delay) {
  var timer = null;
  return function () {
    var ctx = this, args = arguments;
    clearTimeout(timer);
    timer = setTimeout(function () {
      fn.apply(ctx, args);
    }, delay);
  };
}
```
- 概念：事件频繁触发时，**停止触发 delay 毫秒后**才执行一次；在等待期间再次触发会重新计时。
- 实现要点：闭包保存 `timer`；每次先 `clearTimeout` 再重新 `setTimeout`；用 `apply` 保留 `this` 和参数。
- 常见应用：搜索框实时联想（输入停止后再请求）、窗口 resize、按钮防重复提交、表单校验。
- 变体：`immediate/leading` 立即执行一次（首次触发立即执行，之后防抖）；`cancel()`/`flush()` 手动取消或立即执行。
- 注意与节流的区别：防抖「等你停下来」，节流「固定频率执行」。

### 094 节流（throttle）
```js
function throttle(fn, interval) {
  var last = 0;
  return function () {
    var now = Date.now();
    if (now - last >= interval) {
      last = now;
      fn.apply(this, arguments);
    }
  };
}
```
- 概念：连续触发时，**每 interval 毫秒最多执行一次**；高频事件被降频。
- 两种常见实现：时间戳法（立即触发，最后一次可能丢失）、定时器法（首次可能延迟，结束时补一次）；可结合两者实现 leading + trailing。
- 应用：滚动加载/吸顶、`mousemove`、窗口 resize、轮播图自动切换、拖拽。
- 防抖 vs 节流：

| 对比 | 防抖 debounce | 节流 throttle |
|---|---|---|
| 执行时机 | 停止触发 delay 后执行一次 | 固定时间间隔最多执行一次 |
| 高频触发结果 | 只执行最后一次 | 按频率执行多次 |
| 典型场景 | 搜索输入、按钮提交 | 滚动、拖拽、mousemove |

### 095 命令行工具
- 命令行（终端/Shell）通过输入命令操作文件系统和运行程序；Windows 可用 CMD、PowerShell、Git Bash；VS Code 里按 `` Ctrl + ` `` 打开集成终端。
- 常用命令（不同终端写法略有差异）：

| 作用 | Windows CMD/PowerShell | Linux/macOS/Git Bash |
|---|---|---|
| 当前目录 | `cd` / `pwd` | `pwd` |
| 列出目录 | `dir` / `ls` | `ls` |
| 进入目录 | `cd 目录` | `cd 目录` |
| 返回上级 | `cd ..` | `cd ..` |
| 建目录 | `mkdir 目录` | `mkdir 目录` |
| 清屏 | `cls` | `clear` |
| 查看版本 | `node -v`、`npm -v` | 同左 |

- 路径有空格或中文时用引号括起来；`cd` 只切换当前终端会话的目录，不改变磁盘上文件位置。
- 环境变量 `PATH` 决定系统能直接找到哪些程序；安装 Node.js 后要确认终端里能执行 `node -v`、`npm -v`。
- 绝对路径从盘符/根开始，相对路径基于当前目录；`..` 表示上一级，`.` 表示当前目录。
- 危险命令（如删除）先确认路径和目标，不要在不理解时执行 `rm -rf` 之类命令。
- 本节为后续 096 ES6、097 Node.js 环境、098 Babel 转码以及 npm 工程化做准备；装完 Node 以后，大多数前端工具都在终端里用 npm 安装和运行。

---

## 附录 A：高频易错点清单

**HTML**
1. 图片 `src` 的相对路径是相对 **HTML 文件**，CSS 里的 `url()` 才是相对 CSS 文件。
2. `<p>` 里不要放块级元素，`<a>` 里不要套 `<a>`；行内元素不要随便包块级元素。
3. 表单控件没有 `name`，提交时不会带上它的值；表单里的 `<button>` 默认是 `submit`。
4. `<label for="id">` 的 `for` 要和控件的 `id` 对应，写 `name` 无效。
5. 表格合并 `colspan/rowspan` 后，记得删掉被合并位置的单元格；表格用于数据，不用于整页布局。
6. `<h1>` 是页面主标题，级别要连续，不要为了字号选标签。

**CSS**
7. 默认 `box-sizing: content-box`，加 padding/border 后盒子会变宽；全局重置为 `border-box` 更省心。
8. 上下相邻的垂直 margin 会塌陷；父子顶部 margin 也可能塌陷。
9. 链接伪类顺序 LVHA（link → visited → hover → active），`:hover` 被前面的规则覆盖是常见原因。
10. 浮动会让父容器高度塌陷，记得清除浮动或用 Flex/Grid。
11. `absolute` 相对最近的定位祖先；没有就相对初始包含块。「子绝父相」要检查祖先是否真的 `position` 了。
12. `fixed` 相对视口，不受页面滚动影响；`sticky` 要写 `top` 等阈值，父级 `overflow: hidden` 会让它失效。
13. `z-index` 只对有定位/flex/grid 子项等生效；数值大不一定赢，还要看层叠上下文。
14. Flex 里 `justify-content` 管主轴、`align-items` 管交叉轴；主轴方向由 `flex-direction` 决定。
15. `transition` 需要属性发生变化才动；无限循环动画用 `@keyframes` + `animation`。
16. 单行省略三件套：`overflow: hidden; white-space: nowrap; text-overflow: ellipsis;`。
17. 媒体查询要放在普通样式之后，否则容易被覆盖；移动优先用 `min-width`。
18. `background-size: cover` 会裁切，`contain` 会完整显示但可能留白。

**JavaScript**
19. 判断相等优先 `===`；`NaN !== NaN`；`null == undefined` 但 `null !== undefined`。
20. `typeof null` 是 `"object"`，`typeof []` 也是 `"object"`；数组用 `Array.isArray`。
21. `+` 遇到字符串就拼接，其他算术运算符大多会转数字；`"5" - 2 === 3`。
22. 假值只有 `false、0、-0、0n、""、null、undefined、NaN`；`[]`、`{}`、`"0"` 都是真值。
23. `&&`/`||` 返回的是操作数而非布尔值；`0 || 10` 是 10，做默认值时要注意 0 和空字符串。
24. `var` 有变量提升和函数作用域；`var` 在循环后仍能访问，ES6 的 `let` 才解决块级作用域。
25. 数组是引用类型，直接赋值不会复制；`reverse`/`push`/`pop`/`shift`/`unshift` 改原数组，`concat`/`join`/`slice` 返回新值。
26. `push` 返回新长度，不是数组本身；`pop` 空数组返回 `undefined`。
27. `substring` 会自动交换参数、负数当 0；`slice` 支持负索引；`substr` 第二个参数是长度且已废弃。
28. 函数里的原始类型参数按值传递，对象参数按引用传递；修改对象属性会影响外部。
29. `getElementsByClassName`/`getElementsByTagName` 是动态集合，`querySelectorAll` 是静态 NodeList。
30. 事件处理里 `event.target` 是实际触发元素，`this`/`currentTarget` 是绑定元素；事件委托就靠这个区别。
31. `preventDefault()` 阻止默认行为，`stopPropagation()` 阻止冒泡，两者不要混用。
32. 定时器是异步的，delay 不是精确时间；销毁/结束时记得 `clearTimeout`/`clearInterval`。
33. 防抖是「停下来才执行」，节流是「固定频率执行」，不要记反。
34. `Date` 的 `getMonth()` 返回 0–11，`getDay()` 返回 0–6（周日是 0）。
35. 不要把用户输入直接拼进 `innerHTML`，有 XSS 风险；纯文本用 `textContent`。

---

## 附录 B：自测——能否不看笔记写出来？

- [ ] 手写完整 HTML5 骨架（含 charset、viewport、title）。
- [ ] 一个 `<img>` 同时写 `src`、`alt`、`width` 的示例。
- [ ] 一个包含 5 个字段、带 `label` 和 `required` 的登录表单。
- [ ] 用 `border-collapse` 给表格加单线边框。
- [ ] 用类选择器 + `:hover` 实现链接变色。
- [ ] 盒模型：分别计算 `content-box`/`border-box` 下 200px 宽、10px padding、2px border 的实际占用。
- [ ] 用 Flex 实现导航栏左右分布和元素水平垂直居中。
- [ ] 用 `position: absolute` + `transform` 做居中弹层。
- [ ] 单行省略三件套。
- [ ] 用 `@keyframes` 写一个旋转 loading。
- [ ] 用媒体查询把横向导航变成移动端纵向导航。
- [ ] 判断 `"5" + 2`、`"5" - 2`、`null == undefined`、`typeof null`、`typeof []` 的结果，并解释原因。
- [ ] 用 for 写九九乘法表；用 while 倒计时。
- [ ] 用 `split`/`reverse`/`join` 判断回文。
- [ ] 统计数组最大值（循环、Math.max + 展开各写一遍）。
- [ ] 用 `querySelectorAll` 给一组按钮绑定事件，并处理点击目标。
- [ ] 用事件委托实现「点击列表某一项删除该项」。
- [ ] 手写防抖和节流，并说出各自适用场景。
- [ ] 用 `setInterval` 做时钟，并在合适时机清除。
- [ ] 说清楚 `offsetTop`、`clientHeight`、`getBoundingClientRect().top` 的区别。

---

## 附录 C：综合小练习（覆盖前 95 节）

**练习 1：个人名片页（001–033）**
- 用 `header/main/footer`、`section` 搭语义结构；
- 头像 `img` + 文字介绍 + 技能标签（`ul`）；
- Flex 或浮动做两栏布局，卡片加圆角、阴影、hover 过渡；
- 验收：缩放窗口布局不崩溃，图片有 `alt`，链接可点击。

**练习 2：响应式导航栏（009–012、027–036）**
- `ul` 做主导航，`:hover` 高亮，`position: relative/absolute` 做下拉子菜单；
- 用媒体查询在窄屏下改为纵向或折叠显示；
- 验收：桌面、平板、手机三种宽度都能正常点击，子菜单不遮挡错位。

**练习 3：登录表单校验（015–016、085–089）**
- 用户名、密码、确认密码、邮箱、手机号等字段，带 `label` 和 `placeholder`；
- 失焦时校验、提交时整体校验，错误信息显示在对应字段旁；
- 阻止默认提交，全部通过后显示「登录成功」；
- 验收：空值、长度、两次密码不一致、邮箱格式错误都能被拦截；`trim()` 处理首尾空格。

**练习 4：待办事项 To-do List（079–090）**
- 输入框 + 添加按钮，回车也能添加；
- 用 `createElement` 生成列表项，支持完成/删除；
- 用事件委托处理列表点击，底部显示剩余未完成数量；
- 验收：新增后立即显示、点击删除后正确更新、动态新增项也能响应；不要用 `innerHTML` 直接拼接用户输入。

**练习 5：回到顶部 + 滚动进度（083–084、091–094）**
- 监听 `window` 的 `scroll`，用 `getBoundingClientRect` 或 `offsetTop` 判断何时显示按钮；
- 用节流限制滚动回调频率；点击按钮用 `window.scrollTo({top:0, behavior:"smooth"})`；
- 页面顶部做一条进度条，宽度随滚动比例变化；
- 验收：快速滚动不卡顿，按钮显隐正常，点击平滑回顶。

**练习 6：图片轮播（035、036、091–094）**
- 用 `setInterval` 自动切换图片，鼠标悬停暂停、离开继续；
- 左右箭头 / 小圆点手动切换，切换时重置定时器；
- 用 `opacity` + `transition` 或 `transform: translateX()` 做过渡；
- 验收：切换不闪烁、不叠加定时器，窗口缩放不破版。

---

## 附录 D：095 之后学什么

- **096–116 节：ECMAScript 6**——`let/const`、解构赋值、字符串/数组/对象扩展、箭头函数、Set、Promise、async/await、Class、Module 等。
- **097–098 节：Node.js 环境与 Babel 转码器**——为现代 JS 开发和工程化铺路。
- **117 节以后：Vue**——从 Vue2 基础到组件、Axios、路由、Vuex、Vue3 新特性（141 节之后还有一套 Vue3 的独立课程内容）。
- 前 95 节是这一切的地基：**先把 HTML 结构、CSS 布局、JS 基础交互练熟，再学框架会轻松很多。**

---

> 笔记整理依据：视频分 P 标题与课程目录、HTML/CSS/JavaScript 标准知识点。示例代码为按主题重写的教学片段，可在浏览器中直接运行验证；原视频中的案例、口头讲解和具体演示以视频为准。


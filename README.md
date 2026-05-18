# **JavaWeb基础**

## 项目简介

本项目整理JavaWeb基础核心内容，覆盖HTML标签、表单控件、JavaScript DOM/BOM、CSS样式，并提供完整综合案例。

配套文件：

- JavaWeb基础.pptx：课程PPT
- README.md：知识点总结文档
- promit：相关提示词

---

## 目录

1. HTML表单控件
2. HTML常用标签
3. JavaScript DOM
4. JavaScript BOM
5. CSS
6. 综合案例：用户信息收集表

---

### 1.HTML表单控件

1.1 button按钮

- type="submit"：提交表单数据
- type="reset"：清空表单内容
- type="button"：普通按钮，需配合JS实现交互

1.2 radio单选框

- 同一 name 为一组，只能选一个
- 配合 `<label>` 提升交互体验

1.3 checkbox 复选框

- 可多选，同一 name 为一组
- 适合兴趣、爱好、权限等多选场景

1.4 select 下拉选择框

- 点击展开选项，节省页面空间
- 支持 multiple 属性实现多选

---

### 2.HTML常用标签

2.1 table表格

- 边框、宽度、高度设置
- 单元格合并：colspan/rowspan
- 对齐、背景色等样式

2.2 textarea 多行文本框

适合长文本输入，可设置：

- rows / cols：控制尺寸
- placeholder：提示文字
- maxlength：最大字符数

2.3 form 表单

用于收集并提交用户数据：

- action：数据提交地址
- method：get / post

2.4 img 图片

- src：图片路径（相对 / 绝对 / 网络）
- alt：图片加载失败提示文字
- width / height：尺寸控制

2.5 列表标签

- 无序列表 `<ul><li>`：默认实心圆点
- 有序列表 `<ol><li>`：数字 / 字母 / 罗马编号

---

### 3.JavaScript DOM

3.1 概念

DOM = Document Object Model(文档对象模型)，是JS操作HTML元素的接口，让静态页面变为可交互。

3.2核心操作

1.获取元素

```js
document.querySelector("选择器")
document.querySelectorAll("选择器")
```

2.修改内容

```js
element.innerText //纯文本
element.innerHTML //支持HTML标签
```

3.修改样式

```js
element.style.属性名 = "值" //小驼峰命名
```

4.绑定事件

```js
element.onclick = function() {}
```

5.创建/添加元素

```js
document.createElement("标签")
parent.appendChild(child)
```

---

### 4.JavaScript BOM

4.1 概念

BOM = Browser Object Model(浏览器对象模型)，用于操作浏览器窗口、地址栏、历史记录等。

4.2 DOM vs BOM

- DOM：操作页面内容（标签、元素、样式）
- BOM：操作浏览器本身（窗口、地址栏、弹窗）

4.3核心对象

- window：顶级对象
- location：地址栏（跳转、刷新、获取URL）
- history：历史记录（前进、后退）
- navigator：浏览器/设备信息
- screen：屏幕信息
  
4.4 常用功能

- 弹窗：alert()、confirm()、prompt()
- 定时器：setTimeout、setInterval
- 窗口事件：onload、onresize、onscroll

---

### 5.CSS

5.1作用

- HTML负责结构
- CSS负责样式、布局、美化

5.2 三种引入方式

- 行内样式：style="属性:值"
- 内部样式：`<style>` 标签
- 外部样式：.css 文件 + `<link>`（最推荐）

5.3 核心选择器

- 标签选择器：div {}
- 类选择器：.box {}
- ID 选择器：#header {}
- 通配符：* {}
  
5.4 常用属性

- 文字：color、font-size、text-align
- 背景：background-color、background-image
- 盒子模型：width、height、padding、margin、border
- 布局：float、position

5.5 布局基础

- 普通流：默认布局
- 浮动：float实现并排
- 定位：relative/absolute精准摆放

---

### 6. 综合案例：用户信息收集表

整合所有知识点，实现完整表单页面：

- 表单：性别单选、爱好多选、城市下拉、简介多行输入
- 展示：表格动态显示提交数据
- 样式：居中、圆角、阴影、按钮美化
- 交互：JS 获取数据、阻止默认提交、动态添加行、弹窗提示、表单重置

---

## 运行说明

1. 克隆或下载本仓库到本地
2. 用浏览器直接打开 HTML 案例文件
3. 填写表单并提交，查看数据实时展示
4. 对照 PPT 和 README 进行学习

## 文件说明

- Javaweb基础.pptx：课堂 PPT，含知识点与演示代码
- README.md：学习总结文档
- promit：提示词

## 学习目标

掌握 JavaWeb 前端三件套：

- HTML：搭建页面结构
- CSS：美化页面与布局
- JavaScript：实现交互与动态效果
为后续 Servlet、JSP、后端框架学习打下基础。

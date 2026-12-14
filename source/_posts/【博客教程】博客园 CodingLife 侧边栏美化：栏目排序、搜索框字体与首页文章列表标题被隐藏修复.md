---
title: '【博客教程】博客园 CodingLife 侧边栏美化：栏目排序、搜索框字体与首页文章列表标题被隐藏修复'
date: 2026-12-14 15:30:00
categories:
  - 博客教程
---

博客园自带的 CodingLife 皮肤简洁清爽，但后台能改的东西很少：侧边栏只能勾选显隐，顺序写死在皮肤模板里，字体、标题这类细节全靠自定义 CSS。这篇把实际踩过的三个问题串起来讲清楚——侧边栏栏目排序、搜索框输入文字体、首页列表标题被隐藏，每个问题都给出实测可用的选择器和完整代码。

<!--more-->

## 一、先看清后台能做什么

进入博客园后台 → **设置**，和侧边栏相关的只有两处：

- **选项 → 控件显示设置**：勾选要显示哪些栏目（随笔分类、最新随笔、阅读排行榜、积分与排名等），只能开或关，**不能拖拽排序**。
- **页面定制CSS代码**：追加自己的样式，是改顺序、改字体、修隐藏问题的唯一入口。

CodingLife 的内置栏目是页面加载后通过接口异步渲染进侧边栏的，所以写 CSS 前要先确认每个栏目的真实容器 id，不能凭网上老教程的类名猜。

## 二、问题一：把随笔分类挪到最新随笔前面

### 2.1 实测栏目与容器对照表

下面是从真实博客页面抓下来的结构，侧边栏各栏目对应的容器 id 如下：

| 目标顺序 | 栏目 | 容器 id | 备注 |
|---|---|---|---|
| 置顶 | 公告 | `#sidebar_news` | 在侧栏容器之外，固定最顶部，不参与排序 |
| 1 | 搜索 | `#sidebar_search` | |
| 2 | 随笔分类 | `#sidebar_categories` | 内部包着 `#sidebar_postcategory`，排序要加在外层包裹上 |
| 3 | 最新随笔 | `#sidebar_recentposts` | |
| 4 | 阅读排行榜 | `#sidebar_topviewedposts` | |
| 5 | 积分与排名 | `#sidebar_scorerank` | |
| 预留 | 评论排行榜 | `#sidebar_topcommentedposts` | 当前无数据时不渲染，先留一条规则兜底 |

### 2.2 实现思路：弹性布局加 order 排序

CSS 的 `order` 属性只在弹性容器或网格容器里生效，所以先把侧栏容器改成纵向弹性布局，再给每个栏目分配顺序号：

```css
/* 侧栏改为纵向弹性布局，使 order 排序生效 */
#blog-sidecolumn,
#sidebar_categories {
    display: flex;
    flex-direction: column;
}

#sidebar_search            { order: 1; }  /* 1 搜索 */
#sidebar_categories        { order: 2; }  /* 2 随笔分类 */
#sidebar_recentposts       { order: 3; }  /* 3 最新随笔 */
#sidebar_topviewedposts    { order: 4; }  /* 4 阅读排行榜 */
#sidebar_scorerank         { order: 5; }  /* 5 积分与排名 */
#sidebar_topcommentedposts { order: 6; } /* 评论排行榜（预留） */
```

### 2.3 最大的坑：没编号的栏目会被顶到最前面

这是这次折腾最容易踩的点：弹性布局里**没写 `order` 的元素，默认值是 `0`**，比写了 `order:1、2、3` 的元素还要靠前。

实际踩坑过程是这样的：第一次只给搜索、随笔分类、最新随笔、积分排名写了顺序号，漏掉了阅读排行榜，结果它保留默认 `order:0`，直接被顶到了第二位，排在搜索框前面。

所以规则只有一条：**侧栏里所有栏目都要显式分配 `order`，不要留默认值**。写完后对照 2.1 的表格逐行核对一遍，确认阅读排行榜这类后置加载的栏目也在列表里。

### 2.4 保存与验证

代码粘贴到 **设置 → 页面定制CSS代码**，保存后 `Ctrl + F5` 强刷首页。预期顺序：公告 → 搜索 → 随笔分类 → 最新随笔 → 阅读排行榜 → 积分与排名。

## 三、问题二：设置搜索框输入文本的字体格式

### 3.1 输入框与按钮的选择器

搜索框在侧栏结构里的元素如下：

- 文本输入框：`#q.input_my_zzk`
- 占位提示文字：`#q.input_my_zzk::placeholder`
- 「找找看」按钮：`#btnZzk.btn_my_zzk`

CodingLife 原生只给输入框设了 `font-size:13px`，字体继承正文，所以字体族、字重、颜色都可以在自定义 CSS 里覆盖。

### 3.2 完整字体设置

```css
/* 搜索输入框内的文本 */
#q.input_my_zzk {
    font-family: 'PingFang SC', 'Microsoft YaHei', 'Helvetica Neue', Arial, sans-serif;
    font-size: 14px;
    font-weight: 400;      /* 400 常规；600 加粗 */
    color: #333;          /* 输入文字颜色 */
    letter-spacing: 0.5px;
}

/* 占位提示文字（placeholder） */
#q.input_my_zzk::placeholder {
    color: #999;
    font-size: 13px;
    font-weight: 400;
}

/* 「找找看」按钮文本，想统一字体可一起设置 */
#btnZzk.btn_my_zzk {
    font-family: 'PingFang SC', 'Microsoft YaHei', Arial, sans-serif;
    font-size: 14px;
}
```

### 3.3 属性可调范围说明

| 属性 | 作用 | 可调建议 |
|---|---|---|
| `font-family` | 字体族，上面这组和正文保持一致 | 想换等宽风格可改成 `Consolas, monospace` |
| `font-size` | 输入文字大小，原生 `13px` | `13~15px` 比较合适，太大容易顶破输入框高度 |
| `font-weight` | 字重 | `400` 常规、`600` 或 `700` 加粗 |
| `color` | 输入文字颜色 | `#333` 深灰最常用，不建议用纯黑 `#000` |
| `::placeholder` | 只控制未输入时的灰色提示文字，不影响输入后的文字 | — |

### 3.4 占位文案纯 CSS 加不了

需要注意：如果输入框本身没写 `placeholder` 属性，上面的 `::placeholder` 规则是看不到效果的。CSS 只能改占位文字的样式，不能给它加文案。想要「搜索文章…」这类提示文字，需要开通 JS 权限后补一句：

```javascript
document.getElementById('q').placeholder = '搜索文章…';
```

## 四、问题三：首页随笔列表不显示文章标题

### 4.1 现象与原因

首页每篇文章只显示摘要、发布时间、阅读数，标题整块不见了。排查后发现是自己之前写的一条 CSS 把标题藏掉了：

```css
/* 隐藏页面顶部文章标题栏 */
.postTitle {
    display: none !important;
}
```

问题出在选择器写太宽。`.postTitle` 这个类在博客园里有两处使用：

| 页面 | 元素结构 | 用途 |
|---|---|---|
| 首页列表 | `<div class="postTitle">` | 列表里的文章标题链接 |
| 文章详情页 | `<h1 class="postTitle">` | 页面顶部的大标题 |

一条 `.postTitle` 规则把两处一起隐藏了，列表标题自然就消失了。

### 4.2 修复：按元素类型区分

两处结构的区别很明确：列表是 `div`，详情页是 `h1`。把原来那条宽规则换成只作用于详情页的写法：

```css
/* 只隐藏文章详情页顶部大标题，不影响首页列表标题 */
h1.postTitle {
    display: none !important;
}
```

如果详情页顶部标题你也想保留，那就直接把 `.postTitle` 那段整段删掉，不需要补任何规则。

### 4.3 恢复后会看到的标识

标题恢复后，置顶文章前面会带 `[置顶]` 标记，它和标题在同一个元素内部，属于正常显示，不是多余的内容。

## 五、通用排查与注意事项

**CSS 粘贴位置**：必须贴到 **设置 → 页面定制CSS代码**，不要贴到「博客侧边栏公告」里，那是 HTML/JS 区域，纯样式规则不生效。

**不要勾「禁用模板默认CSS」**：这次是追加覆盖皮肤原有样式，勾了之后 CodingLife 的基础布局会被冲掉，反而更容易出问题。

**改完看不到变化**：博客园 CSS 有几分钟到十几分钟的 CDN 缓存，先用无痕窗口或 `Ctrl + F5` 强刷验证；仍不对就 F12 点开对应栏目，核对容器 id 是否和上面表格一致，皮肤升级后个别 id 可能改名。

**选择器尽量收窄**：凡是类名同时出现在多个页面的（比如这次的 `.postTitle`），优先加上元素类型或父级容器限定，避免一条规则误伤别处。

## 小结

CodingLife 侧边栏美化三件事：

1. 排序：`#blog-sidecolumn` 改弹性纵向布局，所有栏目显式分配 `order`，别漏后置加载的排行榜栏目。
2. 字体：输入框 `#q.input_my_zzk`，占位文字 `::placeholder`，按钮 `#btnZzk.btn_my_zzk`。
3. 标题隐藏：`.postTitle` 写太宽会误伤列表，用 `h1.postTitle` 只藏详情页大标题。

这三个问题都不涉及皮肤源码，改自定义 CSS 就能解决，升级皮肤也不容易被覆盖。
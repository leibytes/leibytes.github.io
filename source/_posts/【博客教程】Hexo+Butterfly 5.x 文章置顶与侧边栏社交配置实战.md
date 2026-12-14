---
title: '【博客教程】Hexo+Butterfly 5.x 文章置顶与侧边栏社交配置实战'
date: 2026-12-14 16:00:00
categories:
  - 博客教程
---

这篇汇总 Hexo + Butterfly 5.x 主题下四个高频配置点：文章置顶、侧边栏社交图标、Follow Me 按钮链接、目录编号重复。网上教程大多还停留在 3.x/4.x 的字段写法，照着配在 5.x 会出现按钮不显示、链接点不动、编号重复等问题。文中配置以 Butterfly 5.1.0 官方 `_config.yml` 为准，本地搜索的配置另见《Hexo+Butterfly 5.x 配置本地搜索完整指南》。

<!--more-->

## 一、文章置顶：用 sticky 字段

### 1.1 结论

文章置顶不需要装插件，在文章 front-matter 里加 `sticky` 字段即可，数值越大优先级越高，排在首页越靠前：

```yaml
---
title: '【博客教程】示例文章'
date: 2026-12-14 16:00:00
categories:
  - 博客教程
sticky: 100
---
```

置顶文章之间按 `sticky` 值从大到小排列，值相同再按日期；普通文章不写这个字段，统一排在置顶文章之后。

### 1.2 前置条件

置顶能力来自首页生成器 `hexo-generator-index`，不是主题自带的开关。要求版本 **≥ 2.0.0**，Hexo 7 默认携带的版本就满足。在项目根目录执行下面命令确认：

```bash
npm ls hexo-generator-index
```

版本号低于 2.0.0 的话升级即可：

```bash
npm install hexo-generator-index@latest --save
```

### 1.3 新旧方案对比

老教程里那套"卸载原生生成器、改装置顶插件"的做法，现在已经不需要了：

| 项目 | 老方案（3.x/4.x 时期） | 5.x 当前方案 |
|---|---|---|
| 置顶字段 | `top: true` | `sticky: 数值` |
| 依赖插件 | 卸载 `hexo-generator-index`，改装 `hexo-generator-index-pin-top` | 原生 `hexo-generator-index` ≥ 2.0.0，无需额外插件 |
| 置顶排序 | 布尔开关 | 数值越大越靠前，支持多篇排序 |

### 1.4 附带字段：hidden 隐藏文章

同一个生成器还支持 `hidden: true`，把文章从首页列表隐藏，但归档页和直接链接仍然可以访问，适合放说明页、导航页：

```yaml
---
title: 临时说明页
date: 2026-12-14 16:00:00
hidden: true
---
```

## 二、侧边栏社交图标：social 配置

### 2.1 5.x 的配置格式

在主题配置文件 `_config.butterfly.yml` 里找到 `social` 段。5.x 的格式是：**键写图标类名，值写 `链接 || 描述 || 颜色`**，三段用 `||` 分隔：

```yaml
social:
  fab fa-github: https://github.com/leibytes || Github || '#24292e'
  fas fa-pencil: https://www.cnblogs.com/leiblog || 博客园 || '#21759b'
```

### 2.2 老格式为什么不显示

老教程常见写法是"键写名称、值里带图标"：

```yaml
# 老格式，5.x 下图标可能渲染不出来
GitHub: https://github.com/leibytes || fab fa-github
```

这种写法在 5.x 里对不上主题解析逻辑，侧边栏要么不出图标，要么图标错位。换成 2.1 的新格式即可。

### 2.3 图标名注意事项

图标类名以 Font Awesome 6 为准，旧版图标名可能已改名或合并。比如 `fas fa-pencil-alt` 在 FA6 里调整过，直接用 `fas fa-pencil` 更稳妥；拿不准的图标先到 Font Awesome 官网图标库搜一下，复制当前版本的类名。

## 三、Follow Me 按钮链接

### 3.1 配置位置

侧边栏作者卡片上的 Follow Me 按钮，链接由 `aside.card_author.button` 段控制，和上面的 `social` 段是两套配置，互不影响：

```yaml
aside:
  card_author:
    enable: true
    description:
    button:
      enable: true
      icon: fab fa-github
      text: Follow Me
      link: https://github.com/leibytes
```

各字段含义：

| 字段 | 作用 |
|---|---|
| `enable` | 按钮总开关，`true` 显示，`false` 隐藏 |
| `icon` | 按钮图标类名 |
| `text` | 按钮文字 |
| `link` | 点击后跳转的地址，就是这里改 Follow Me 的目标链接 |

### 3.2 常见误区

如果发现 Follow Me 按钮点不动或者跳错地址，先检查 `link` 有没有写对；只改 `social` 里的链接不会影响这个按钮，两者不要混在一起配。

## 四、TOC 目录编号重复

### 4.1 现象

文章标题里已经手写了编号（比如"一、""1.1"），生成后的目录又自动加了一层层级序号，导致目录里编号出现两遍。

### 4.2 原因与修复

主题配置里 `toc.number` 默认是 `true`，会自动给目录条目加层级序号。标题自带编号的情况下，把它关掉即可：

```yaml
toc:
  post: true
  page: false
  number: false          # 关闭目录自动编号，避免和手写编号重复
  expand: false
  style_simple: false
  scroll_percent: true
```

`number` 控制的是目录条目前面的自动序号，不影响正文标题本身。如果文章标题本来就不写编号，保持默认 `true` 也可以。

## 五、必选项与可选项清单

**✅ 必选项（缺了功能不完整）**

```yaml
# 文章 front-matter：置顶才写 sticky，普通文章不用加
sticky: 100
```

```yaml
# _config.butterfly.yml：社交图标与作者按钮
social:
  fab fa-github: https://github.com/leibytes || Github || '#24292e'

aside:
  card_author:
    button:
      enable: true
      link: https://github.com/leibytes
```

**⚙️ 可选项（不配也能用，属于体验微调）**

```yaml
social:
  # 第三段颜色不写也有默认值
  fas fa-pencil: https://www.cnblogs.com/leiblog || 博客园

toc:
  number: false           # 标题手写编号时才需要关
  expand: false          # 目录是否默认展开
  scroll_percent: true   # 目录滚动百分比进度
```

## 六、常见问题排查

**Q1：加了 `sticky`，首页顺序没变？**

先确认 `hexo-generator-index` 版本 ≥ 2.0.0，再执行 `hexo clean && hexo g` 重新生成；缓存导致的旧页面在预览时最常见。

**Q2：社交图标在侧边栏不显示？**

检查两点：一是格式是否为"键=图标类名、值=链接||描述||颜色"；二是图标类名是否为 FA6 当前名称。`social` 段写法错了通常静默不渲染，不会报错。

**Q3：Follow Me 按钮改了链接还是跳旧地址？**

改的是 `aside.card_author.button.link`，不是 `social`。保存后重新构建部署，清掉浏览器缓存再看。

**Q4：目录里编号和正文标题对不上？**

确认 `toc.number` 的取值：标题手写编号就设 `false`，没手写就保持 `true`，不要两边都加。

## 小结

5.x 这四个配置点一句话总结：

1. 置顶：front-matter 写 `sticky: 数值`，原生生成器支持，不用再装置顶插件。
2. 社交图标：键写图标类名，值写 `链接 || 描述 || 颜色`。
3. Follow Me：链接在 `aside.card_author.button.link`，和 `social` 分开配。
4. 目录编号重复：把 `toc.number` 设为 `false`。

遇到主题配置问题，先对照 5.1.0 官方 `_config.yml` 核对字段名，老教程里被废弃或改名的字段，写了也不会生效。
# 精神と時の部屋

本仓库是李哲的个人博客 Eigensophy 的源码，站点地址为 https://eigensophy.github.io 。博客主要记录物理、数学与编程方面的学习笔记。站点基于 Jekyll 4.4 构建，布局和样式均为自写，未使用第三方主题。代码推送到 `main` 分支后，GitHub Actions 会自动构建并发布到 GitHub Pages。

## 目录结构

| 路径 | 内容 |
|---|---|
| `_posts/` | 文章，每篇一个 Markdown 文件 |
| `_pages/` | 独立页面：关于（`about.md`）、全部文章（`posts.md`）、标签（`tags.md`） |
| `index.html` | 首页，包括开头的介绍文字和三个栏目卡片 |
| `_layouts/` | 页面骨架：`default` 为公共框架，`home`、`page`、`post` 分别用于首页、独立页面和文章 |
| `_includes/` | 页面片段：`mathjax.html` 为公式渲染配置，`post-item.html` 为文章列表中的单条条目 |
| `_data/navigation.yml` | 顶部导航栏的链接 |
| `assets/css/main.css` | 全站样式，配色、字体等变量集中在文件开头 |
| `assets/images/` | 图片 |
| `_config.yml` | 站点信息、Markdown 渲染设置和文章的默认参数 |
| `.github/workflows/pages.yml` | 自动构建与发布流程 |

## 撰写文章

新文章放在 `_posts/` 下，文件名须遵循 `年-月-日-英文短名.md` 的格式，例如 `_posts/2026-11-20-in-in-formalism.md`。文件名中的日期即文章的发布日期，英文短名决定文章网址，因此文章的网址形如 `/2026/11/20/in-in-formalism.html`。

文件开头的 front matter 只需填写标题和标签：

```markdown
---
title: "in-in 形式入门"
tags: [physics]
toc: true
---

正文。行内公式 $\langle \zeta \zeta \rangle$，陈列公式：

$$
\langle Q(t) \rangle = \langle \bar T e^{i\int H_I} \, Q \, T e^{-i\int H_I} \rangle
$$
```

各字段的含义如下：

- `title`：文章标题。
- `tags`：标签列表。首页的三个栏目卡片分别链接到 `math`、`physics`、`code` 三个标签，因此希望文章出现在某个栏目下时，须带上对应的标签。
- `toc`：可选。设为 `true` 后，正文上方会根据二级、三级标题自动生成目录；正文中的二、三级标题少于两个时不显示目录。

布局等其余参数已在 `_config.yml` 的 `defaults` 中统一设置，无须逐篇填写。文章页会根据正文字数估算阅读时长，估算口径为每分钟 400 字。

正文中用 `*强调*` 标记的文字会以朱红色显示，而不是斜体，原因是中文斜体的显示效果较差。图片放在 `assets/images/` 下，文中用 `![说明](/assets/images/xxx.png)` 引用，文件名中不要包含空格。

## 数学公式

公式由 MathJax v4 渲染，配置位于 `_includes/mathjax.html`。

- 除基础宏包外，还加载了 `physics`、`mhchem`、`color` 三个宏包，因此可以直接使用 `\dv`、`\dd`、`\abs`、`\ce{}` 等命令。
- 自定义宏写在该文件的 `macros` 中，目前定义了 `\RR`（$\mathbb{R}$）和 `\CC`（$\mathbb{C}$）。
- 行内公式写作 `$...$`，陈列公式写作 `$$...$$`。由于 kramdown 不识别单个 `$`，行内公式中的下划线 `_` 有时会被当作 Markdown 的斜体标记。遇到这种情况时，可将该公式改写为 `$$...$$`：写在句子中间的 `$$...$$` 会被 kramdown 识别为行内公式。

## 样式与字体

全站样式集中在 `assets/css/main.css`，文件开头的变量统一控制配色、正文栏宽和字体，调整外观时一般只需修改这些变量。

- 配色：`:root` 下为浅色模式，`[data-theme="dark"]` 下为深色模式。导航栏右侧的按钮用于切换明暗模式。
- 字体：正文使用 `--font`，即 Lucida Grande、Trebuchet MS、Arial 等无衬线字体，中文部分由苹方或微软雅黑显示；文章标题和引用块使用 `--font-kai`，即系统楷体（Kaiti SC、STKaiti、KaiTi）。系统没有楷体时，由页面加载的霞鹜文楷代替。代码使用 `--mono` 等宽字体。
- 字号：根字号为 18px，手机端为 17px；文章正文缩小为根字号的 0.89 倍，约 16px。

## 本地预览

本地预览需要 Ruby 3.x，线上构建使用的版本为 3.3。macOS 自带的 Ruby 为 2.6，无法运行 Jekyll 4.4，须另行安装，例如通过 Homebrew 安装：

```bash
brew install ruby
```

Homebrew 安装的 Ruby 不会自动覆盖系统 Ruby，须按安装结束时的提示，把它的路径加入 `PATH`。

首次运行时安装依赖：

```bash
bundle install
```

此后每次预览时运行：

```bash
bundle exec jekyll serve --livereload
```

浏览器打开 http://localhost:4000 即可查看，文件保存后页面会自动刷新。

## 发布

推送到 `main` 分支即可发布，无须手动构建。GitHub Actions 会用 Ruby 3.3 执行 `jekyll build`，再部署到 GitHub Pages，整个过程通常在一分钟内完成。构建状态可在仓库的 Actions 页面查看。

站点同时生成 RSS 订阅（`/feed.xml`）和站点地图（`/sitemap.xml`），分别由 `jekyll-feed` 和 `jekyll-sitemap` 插件提供。

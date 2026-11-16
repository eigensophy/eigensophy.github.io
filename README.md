# 精神と時の部屋

李哲的博客 Eigensophy，网址 https://eigensophy.github.io 。基于 Jekyll，用自写的书卷风版式，字体为霞鹜文楷，推送到 `main` 后由 GitHub Actions 自动部署。

## 文件结构

- `_posts/`：文章
- `_pages/`：关于、全部文章、标签页
- `index.html`：首页（介绍文字和三个栏目在这里改）
- `_layouts/`：页面骨架；`assets/css/main.css`：全部样式，配色变量在文件开头
- `_data/navigation.yml`：顶部导航

## 写一篇新文章

在 `_posts/` 下新建文件，文件名格式必须是 `年-月-日-英文短名.md`，例如 `_posts/2026-11-20-in-in-formalism.md`：

```markdown
---
title: "in-in 形式入门"
tags: [physics]        # 首页三张卡片分别对应 math / physics / code
toc: true              # 长文可打开右侧目录（可选）
---

正文。行内公式 $\langle \zeta \zeta \rangle$，陈列公式：

$$
\langle Q(t) \rangle = \langle \bar T e^{i\int H_I} \, Q \, T e^{-i\int H_I} \rangle
$$
```

其余设置已在 `_config.yml` 的 `defaults` 里统一配置，不用每篇都写。正文里的 `*强调*` 会显示为朱红色。

图片放在 `assets/images/`，文中用 `![说明](/assets/images/xxx.png)` 引用。文件名不要带空格。

### 数学公式

- 由 MathJax v4 渲染，已加载 `physics`、`mhchem`、`color` 宏包，可直接用 `\dv`、`\dd`、`\abs`、`\ce{}` 等。
- 自定义宏写在 `_includes/head/custom.html` 的 `macros` 里（目前有 `\RR`、`\CC`）。
- 如果行内公式里的下划线 `_` 被当成了斜体，把 `$...$` 改成 `$$...$$`（写在句子中间时 kramdown 会自动当作行内公式）。

## 本地预览

需要 Ruby 3.x。第一次运行：

```bash
bundle install
```

之后每次：

```bash
bundle exec jekyll serve --livereload
```

浏览器打开 http://localhost:4000 ，改动保存后自动刷新。

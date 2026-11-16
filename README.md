# 精神と時の部屋

李哲的博客，基于 Jekyll + [Minimal Mistakes](https://mmistakes.github.io/minimal-mistakes/) 主题，推送到 `main` 后由 GitHub Actions 自动部署到 GitHub Pages。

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

其余设置（布局、阅读时间、日期等）已在 `_config.yml` 的 `defaults` 里统一配置，不用每篇都写。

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

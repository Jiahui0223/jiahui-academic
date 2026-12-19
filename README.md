# jiahui-academic

Source for my academic site, **[academic.jiahui9923.com](https://academic.jiahui9923.com)**.

I am a Ph.D. student at the School of Computing, Boise State University, in the [Next-generation Computer vision and Embodied intelligence (NICE) Lab](https://yuzhang03.github.io/lab.html), supervised by [Prof. Yu Zhang](https://yuzhang03.github.io/).

## 如何更新网站 / How to update

所有更新都可以直接在 github.com 上完成，不需要安装任何东西。提交（Commit）到 `main` 后，网站会在几分钟内自动更新。
Everything can be done on github.com. Each commit to `main` publishes the site automatically within a few minutes.

### 1. 更新 CV / CV

1. 把新的 PDF 命名为 `cv.pdf`（必须完全一致）。
2. 打开[上传页面](https://github.com/Jiahui0223/jiahui-academic/upload/main/assets/pdf)，把文件拖进去。
3. 点 **Commit changes**。新文件会覆盖旧的，其他都不用改。

### 2. 添加论文 / Papers

1. [上传配图](https://github.com/Jiahui0223/jiahui-academic/upload/main/assets/img/publication_preview)：接近 16:9，小于 300KB，用论文的简称命名，例如 `seen2map.jpg`。
2. [打开 papers.bib](https://github.com/Jiahui0223/jiahui-academic/edit/main/_bibliography/papers.bib)，复制文件顶部的模板，粘贴到论文列表最上面。
3. 在 `inproceedings` 前面加上 `@`，填好内容，点 **Commit changes**。

| 字段 Field | 说明 |
|---|---|
| `title`, `author`, `year` | 标题、作者（`姓, 名 and 姓, 名`）、年份 |
| `booktitle` / `journal` | 会议用 `booktitle`（`@inproceedings`）；期刊或 arXiv 用 `journal`（`@article`） |
| `abbr` | 会议标签，例如 `IROS`、`IROS-W`、`arXiv`。颜色在 [venues.yml](https://github.com/Jiahui0223/jiahui-academic/edit/main/_data/venues.yml) 里设置 |
| `selected` | `{true}` 表示同时显示在主页 |
| `preview` | 配图文件名 |
| `arxiv` | 只写编号，例如 `2612.12324` |
| `pdf`, `code`, `website` | 完整链接，没有就删掉这一行 |
| `note` | 补充说明，例如 `Oral presentation` |
| `award_name`, `award` | 奖项按钮上的文字，以及点开后显示的内容 |
| `bibtex_show` | `{true}` 会显示 Bib 按钮 |

### 3. 添加新闻 / News

[新建文件](https://github.com/Jiahui0223/jiahui-academic/new/main/_news)，文件名格式为 `2026-05-01-short-name.md`，内容复制下面的模板。主页显示最新 5 条，其余自动折叠。

```yaml
---
layout: post
date: 2026-05-01 12:00:00-0400
inline: true
related_posts: false
tag: Award # optional badge, e.g. Award or Highlight
---

One sentence, with [links](https://example.com) if needed.
```

`tag` 可以不写。如果想让新闻有单独的页面，改成 `inline: false` 并加上 `title:`。

### 4. 添加项目 / Projects

1. [上传图片](https://github.com/Jiahui0223/jiahui-academic/upload/main/assets/img/projects)。
2. [新建文件](https://github.com/Jiahui0223/jiahui-academic/new/main/_projects)，文件名例如 `my-project.md`，内容复制下面的模板。

```yaml
---
layout: page
title: Project Title
description: One or two sentences for the card.
img: assets/img/projects/my-project.png
importance: 1 # lower numbers come first
tags: [3D Perception, Point Cloud]
# optional:
status: In Progress # small label next to the title
period: 2025 – 2026 # grey line under the title
links:
  paper: https://...
  code: https://github.com/...
  page: https://...
---

Longer text for the project's own page.
```

### 5. 修改个人介绍 / Bio

直接[编辑 about.md](https://github.com/Jiahui0223/jiahui-academic/edit/main/_pages/about.md)。

### 在自己电脑上修改时 / Working locally

push 之前先运行 `git pull --ff-only`。有一个自动任务每月 1 号更新 Google Scholar 引用数，会直接提交到 `main`。

## Local preview

Needs Docker Desktop.

```bash
docker compose up -d
```

The site is at <http://localhost:8080>. Most edits reload on their own. After changing `_config.yml`, run `docker compose restart`.

## Where things live

| Path | What |
|---|---|
| `_pages/` | Home, Publications, CV and News pages |
| `_layouts/`, `_includes/` | Local overrides of al-folio templates |
| `assets/css/main.scss` | Colors, fonts and layout |
| `assets/img/` | Profile photo, project images, favicon |
| `_data/socials.yml` | GitHub and Google Scholar IDs |
| `CNAME` | Custom domain |

## License

Built with [Jekyll](https://jekyllrb.com/) and the [al-folio](https://github.com/alshedivat/al-folio) theme. Site code is MIT (see `LICENSE`).
All written content, photos, and personal materials are © Jiahui Zhang.

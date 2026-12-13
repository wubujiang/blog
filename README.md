# blog

个人博客，Hugo + [PaperMod](https://github.com/adityatelange/hugo-PaperMod) 主题，Cloudflare Pages 托管。

- 线上地址：https://blog.yzg1324.xyz/
- 推送 `main` 分支后 Cloudflare Pages 自动构建部署（构建命令 `hugo --gc --minify`，输出目录 `public`，Hugo 版本由环境变量 `HUGO_VERSION` 指定）

## 目录

```
hugo.toml            # 站点配置（标题、菜单、主题参数都在这里）
content/posts/       # 文章（Markdown）
content/search.md    # 搜索页
content/archives.md  # 归档页
themes/PaperMod/     # 主题（已随仓库提交，不需要额外克隆）
```

## 写一篇新文章

在 `content/posts/` 下新建一个 `.md` 文件，例如 `content/posts/my-post.md`：

```markdown
---
title: "文章标题"
date: 2026-12-13
tags: ["标签一", "标签二"]
categories: ["分类"]
description: "一句话摘要"
draft: false
---

正文从这里开始。
```

提交并推送到 `main`，一两分钟后线上就会更新。

## 本地预览

需要 Hugo extended 0.158 及以上版本：

```bash
hugo server -D      # 打开 http://localhost:1313
```

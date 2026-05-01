# ============================================================
#  写作指南
#  本文档说明如何在这个博客上发表新文章
# ============================================================

## 一、快速发表新文章

在终端中运行：

```bash
# 创建一篇新文章
npm run new -- "文章标题"

# 本地预览（边写边看效果）
npm run server

# 完成后部署到 GitHub Pages
npm run deploy
```

文章文件会自动创建在 `source/_posts/` 目录下，用任意 Markdown 编辑器打开即可写作。

---

## 二、文章格式说明

每篇文章的 Markdown 文件开头有一段 **Front-matter**，格式如下：

```yaml
---
title: 文章标题（必填）
date: 2026-01-15 10:30:00    # 发布时间
updated: 2026-01-20 14:00:00 # 更新时间（可选）
tags:
  - 标签1
  - 标签2
categories:
  - 分类名
description: 文章摘要，一句话说明本文内容（SEO 友好）
cover: /img/xxx.jpg           # 文章封面图（可选）
abstract: 摘要文字（显示在文章列表）
message: 置顶提示语（可选）
toc: true                     # 是否显示目录
copyright: true                # 是否显示转载声明
---
```

以下部分开始写正文：

```markdown
## 章节标题

正文内容...

<!-- more -->

以上是摘要，正文从这里开始
```

> `<!-- more -->` 是可选的，它之前的内容会作为文章列表中的摘要。

---

## 三、创建草稿（不发布）

```bash
npm run new -- "草稿标题" --draft
```

草稿放在 `source/_drafts/` 目录，构建时不会输出。

发布草稿：

```bash
mv source/_drafts/草稿标题.md source/_posts/草稿标题.md
```

---

## 四、图片管理

1. **推荐方式**：将图片放在 `source/img/` 目录
2. 文章中引用：`![描述](/img/图片名.png)`
3. 也可以使用 CDN 或图床

---

## 五、常用 Front-matter 字段

| 字段 | 必填 | 说明 |
|------|------|------|
| title | ✅ | 文章标题 |
| date | ✅ | 发布时间 |
| tags | 建议 | 标签列表 |
| categories | 建议 | 分类 |
| description | 建议 | SEO 描述 |
| cover | 建议 | 封面图 |
| toc | 否 | 是否显示目录（默认 true）|
| copyright | 否 | 是否显示转载声明（默认 true）|

---

## 六、Hexo 常用命令

```bash
hexo new "标题"          # 新建文章
hexo new page "页面名"   # 新建页面（如 about）
hexo generate           # 生成静态文件
hexo server             # 本地预览
hexo deploy             # 部署
hexo clean              # 清除缓存后重新生成
```

---

## 七、部署到 GitHub Pages

首次部署需要配置 GitHub Personal Access Token（步骤见 README.md）。

之后每次运行 `npm run deploy` 即可自动发布。

---

## 八、注意事项

- 文章日期使用 ISO 格式：`YYYY-MM-DD HH:MM:SS`
- 所有 Markdown 文件编码为 UTF-8
- 尽量避免在文章中使用 `<!-- more -->` 标签之前插入图片
- 代码块请指定语言以获得语法高亮

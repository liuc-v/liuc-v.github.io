---
title: 博客搭建手记：从零到上线的完整指南
date: 2026-01-15 10:30:00
updated: 2026-01-20 14:00:00
tags:
  - 技术
  - 工具效率
  - 博客
categories:
  - 技术实践
description: 详细记录如何使用 Hexo + Fluid 主题，从零搭建一个现代化的个人技术博客，并配置 GitHub Pages 自动部署。
cover:
password:
abstract: 本文详细介绍如何使用 Hexo + Fluid 主题，从零搭建个人博客，并配置 GitHub Pages 自动部署，让写作者专注于内容本身。
message: 欢迎阅读！
toc: true
copyright: true
---

## 缘起

作为一个热爱技术的开发者，我一直想拥有一个自己的技术博客，用来记录学习心得、踩坑经历和偶尔的灵光一现。

市面上的博客平台有很多：CSDN、掘金、简书……但它们都有一个问题：**你是在别人的平台上写作**，样式受限、数据不自主、广告干扰。于是我决定自建博客。

## 为什么选择 Hexo + Fluid

**Hexo** 是目前最成熟的静态博客框架之一：
- 基于 Node.js，生成速度极快
- Markdown 写文章，专注内容
- 主题丰富，生态完善
- GitHub Pages 原生支持，部署零成本

**Fluid** 是 Hexo 主题中的佼佼者：
- 设计现代，视觉优雅
- 配置灵活，文档详尽
- 响应式布局，移动端友好
- 原生支持文章封面、标签、分类等

## 搭建步骤

### 1. 安装 Node.js

前往 [nodejs.org](https://nodejs.org) 下载 LTS 版本，安装后验证：

```bash
node -v
npm -v
```

### 2. 安装 Hexo CLI 并初始化项目

```bash
npm install -g hexo-cli
hexo init my-blog
cd my-blog
npm install
```

### 3. 安装 Fluid 主题

```bash
npm install hexo-theme-fluid --save
```

然后在 `_config.yml` 中指定主题：

```yaml
theme: fluid
```

### 4. 配置博客信息

编辑根目录的 `_config.yml`：

```yaml
# Site
title: 你的博客名
subtitle: 博客副标题
author: 你的名字
language: zh-CN

# URL
url: https://yourname.github.io
root: /

# Deployment
deploy:
  type: git
  repo: https://github.com/yourname/yourname.github.io.git
  branch: gh-pages
```

### 5. 写第一篇文章

```bash
hexo new post "我的第一篇文章"
```

然后在 `source/_posts/` 目录下找到生成的 Markdown 文件，开始写作。

### 6. 本地预览

```bash
hexo server
```

访问 `http://localhost:4000`，实时预览效果。

### 7. 部署到 GitHub Pages

```bash
npm install hexo-deployer-git --save
hexo deploy
```

## GitHub Actions 自动部署

每次 `git push` 后自动构建并发布，无需手动操作。

## 写作规范

为保持博客质量，建议遵循以下规范：

- **标题**：简洁明确，概括核心内容
- **摘要**：文章开头 200 字内说明本文要解决的问题
- **代码**：关键代码块务必可运行
- **图片**：使用相对路径，便于构建时引用
- **标签**：每篇文章至少一个标签，便于归类

## 结语

博客搭好了，更重要的是**持续输出**。

> "The best time to plant a tree was 20 years ago. The second best time is now."

欢迎来到这里，让我们一起成长。

---

*如果你有任何问题，欢迎留言交流。*

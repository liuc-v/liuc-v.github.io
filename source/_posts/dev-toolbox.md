---
title: 程序员的高效工具箱：我的日常利器
date: 2026-02-10 09:00:00
updated: 2026-02-12 16:30:00
tags:
  - 工具效率
  - 开发环境
categories:
  - 效率工具
description: 分享程序员日常工作中真正提升效率的实用工具，涵盖终端、编辑器、浏览器和命令行工具。
cover:
abstract: 好的工具不会让你变得优秀，但它能让你把好想法更快实现。本文分享我日常高频使用的工具组合。
message: 工具选对，事半功倍。
toc: true
copyright: true
---

## 前言

工欲善其事，必先利其器。作为一名开发者，我花了大量时间配置和打磨自己的工作环境。这篇文章整理了我日常高频使用的工具组合，有些是硬核效率工具，有些则是提升幸福感的"小确幸"。

## 终端与 Shell

### Windows Terminal

Windows 自带的终端体验一直很差，直到微软开源了 **Windows Terminal**。它支持：
- 多标签页
- 256 色真彩色
- GPU 加速渲染
- 主题自定义

配合 **PowerShell 7** 或 **WSL2**，体验接近 Linux。

### Oh My Posh

让命令行变得美观且信息丰富：

```json
{
  "theme": "paradox",
  "transientprompt": true,
  "segments": {
    "path": { "style": "powerline", "foreground": "lightGreen" },
    "git": { "style": "powerline", "background": "green", "foreground": "white" }
  }
}
```

## 代码编辑器

### VS Code

VS Code 是我日常使用最多的编辑器，核心配置：

```json
{
  "editor.fontSize": 14,
  "editor.fontFamily": "'JetBrains Mono', 'Fira Code', monospace",
  "editor.fontLigatures": true,
  "editor.renderWhitespace": "boundary",
  "editor.minimap.enabled": true,
  "files.autoSave": "afterDelay",
  "editor.formatOnSave": true
}
```

必装插件：
- **GitLens** — 强大的 Git 可视化
- **Error Lens** — 代码错误实时显示
- **Thunder Client** — API 测试（替代 Postman）
- **GitHub Copilot** — AI 辅助编码

### Neovim（备选）

对于简单的文件编辑和终端内工作，我偶尔会用 Neovim。配置 LSP 后体验不错，但学习曲线较陡。

## 浏览器

**Chrome / Edge** + **VS Code 插件** 是我日常的调试组合。

DevTools 必用功能：
- Network 面板（分析请求）
- Performance 面板（性能分析）
- Console（日常 log 输出）

## 命令行工具

### zoxide

比 `cd` 更智能的目录跳转工具。记住你访问过的目录，下次只需输入部分名称：

```bash
z foo   # 跳转到包含 "foo" 的最近目录
```

### exa / eza

彩色 `ls` 替代品，显示图标和 Git 状态：

```bash
eza --icons --git -la
```

### fd

快速文件查找，比 `find` 更符合直觉：

```bash
fd "\.py$"        # 查找所有 Python 文件
fd -H ".env"      # 包含隐藏文件
```

### bat

带语法高亮的 `cat` 替代品：

```bash
bat src/main.py
```

## 写作工具

### Obsidian

本地 Markdown 笔记软件，支持双向链接和图谱视图，非常适合构建个人知识库。

### Hexo

本文博客用的就是它。Markdown 写文章，Git 管理版本，GitHub Pages 免费托管。

## 自动化

### AutoHotkey

Windows 上的自动化脚本工具，可以将重复操作一键化：

```autohotkey
; 快速打开常用应用
^!g::Run "C:\Users\lc\AppData\Local\Programs\ghcup\ghcup.hs"
```

## 结语

工具不在多，在于用透。建议每换一个新工具前，先花 30 分钟系统学习它的核心功能，比碎片化使用三个月更有价值。

选择工具时，优先考虑**减少摩擦**——每多一次不必要的点击，都是注意力的消耗。

祝效率提升，玩得开心。

---

*你有什么推荐的效率工具？欢迎留言分享。*

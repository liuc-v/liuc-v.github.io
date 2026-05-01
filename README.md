# liuc-v's Blog

> 记录学习与成长，一个技术人的数字花园。

## 技术栈

- **框架**：Hexo 7.x
- **主题**：Fluid（自研现代暗色主题）
- **托管**：GitHub Pages
- **写作**：Markdown

## 本地开发

### 环境要求

- Node.js ≥ 18.x
- npm ≥ 9.x

### 安装与启动

```bash
# 安装依赖
npm install

# 本地预览
npm run server

# 构建（可选）
npm run build
```

### 部署

本项目已配置 GitHub Actions，每次推送到 `main` 分支后会自动构建并部署到 GitHub Pages。

> 首次使用需要到 GitHub 仓库 → Settings → Pages → Source 选择 "GitHub Actions"。

如需手动部署：

```bash
npm run deploy
```

## 目录结构

```
├── source/               # 博客源文件
│   ├── _posts/           # 已发布的文章
│   ├── _drafts/          # 草稿（不发布）
│   ├── about/            # 关于页面
│   ├── categories/       # 分类页
│   └── tags/             # 标签页
├── themes/fluid/         # Fluid 主题（自定制）
├── .github/workflows/     # CI/CD 配置
├── _config.yml           # Hexo 全局配置
├── WRITING_GUIDE.md      # 写作指南
└── package.json
```

## 发表新文章

```bash
npm run new -- "文章标题"
```

详细写作规范请阅读 [WRITING_GUIDE.md](WRITING_GUIDE.md)。

## 写作规范

- 使用 Markdown 写作，Front-matter 格式见 `WRITING_GUIDE.md`
- 图片放在 `source/img/` 目录
- 草稿放在 `source/_drafts/` 目录
- 文章日期使用 `YYYY-MM-DD HH:MM:SS` 格式

## 开源许可

本博客源码基于 MIT License 开源。

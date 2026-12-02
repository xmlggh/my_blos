---
title: 第一篇博客 —— 从 0 搭建 GitHub Pages 个人博客
date: 2026-12-02 10:00:00
updated: 2026-12-02 10:00:00
tags:
  - Hexo
  - NexT
  - GitHub Pages
categories:
  - 教程
cover: /images/cover-tech-blue.jpg
excerpt: 本文记录了用 Hexo + NexT + GitHub Pages 搭建个人博客的完整过程，包括环境准备、主题安装、功能配置与自动部署。
---

## 🎯 目标

搭建一个满足以下需求的个人博客：

- ✅ **免费** —— 不花一分钱
- ✅ **Markdown 写作** —— 专注内容，不折腾格式
- ✅ **自动部署** —— push 到 GitHub 自动生效
- ✅ **搜索 / 评论 / RSS / Sitemap** —— 开箱即用
- ✅ **深色模式** —— NexT 主题原生支持

## 🧱 技术选型

| 组件 | 选择 | 理由 |
|------|------|------|
| 静态生成器 | **Hexo 7** | Node.js 生态、中文文档完善 |
| 主题 | **NexT v8** | 成熟稳定、功能齐全、Scheme 可选 |
| 托管 | **GitHub Pages** | 免费、自带 HTTPS、全球 CDN |
| 部署 | **GitHub Actions** | push 即部署、无需手动操作 |
| 评论 | **Giscus** | 基于 GitHub Discussions、零后端 |
| 搜索 | **hexo-generator-searchdb** | 本地索引、纯静态 |

## 🚀 快速开始

### 1. 初始化 Hexo

```bash
# 全局安装 Hexo CLI
npm install -g hexo-cli

# 在项目目录初始化
hexo init .
npm install
```

### 2. 安装 NexT 主题与插件

```bash
# 安装主题
npm install hexo-theme-next

# 安装本地搜索、sitemap、RSS
npm install hexo-generator-searchdb hexo-generator-sitemap hexo-generator-feed
```

### 3. 配置

主配置文件：`_config.yml`

```yaml
theme: next
url: https://yourname.github.io
search:
  path: search.xml
  field: post
sitemap:
  path: sitemap.xml
feed:
  type: atom
  path: atom.xml
```

主题配置文件：`_config.next.yml`（从 `node_modules/hexo-theme-next/_config.yml` 复制而来）

```yaml
scheme: Muse          # Muse | Mist | Pisces | Gemini
darkmode: true        # 深色模式
local_search:
  enable: true        # 本地搜索
codeblock:
  copy_button:
    enable: true      # 代码块一键复制
mermaid:
  enable: true        # Markdown 支持 mermaid 图表
mediumzoom: true      # 图片放大预览
```

### 4. 本地预览

```bash
# 清理旧文件
npx hexo clean

# 生成并启动本地服务器（默认 http://localhost:4000）
npx hexo server --debug
```

## 🤝 接入 Giscus 评论

> Giscus 基于 GitHub Discussions，用户用 GitHub 账号即可评论，数据存在你自己的仓库里。

1. 打开 [giscus.app](https://giscus.app/zh-CN)，按页面引导配置
2. **安装 Giscus App** 到你的 GitHub 仓库
3. **启用 Discussions**：仓库 → Settings → General → Features → ✅ Discussions
4. 生成脚本后，将其放入 `source/_data/head.njk`（自定义注入）：

```html
<script src="https://giscus.app/client.js"
        data-repo="yourname/yourname.github.io"
        data-repo-id="R_kgDO..."
        data-category="Announcements"
        data-category-id="DIC_kwDO..."
        data-mapping="pathname"
        data-strict="0"
        data-reactions-enabled="1"
        data-emit-metadata="0"
        data-input-position="bottom"
        data-theme="preferred_color_scheme"
        data-lang="zh-CN"
        crossorigin="anonymous"
        async>
</script>
```

然后在 `_config.next.yml` 中开启 `custom_file_path.head: source/_data/head.njk`，脚本就会被注入到每个页面。

## 🔄 GitHub Actions 自动部署

创建 `.github/workflows/deploy.yml`：

```yaml
name: Deploy
on:
  push:
    branches: [main]
permissions:
  contents: read
  pages: write
  id-token: write
concurrency:
  group: "pages"
  cancel-in-progress: false
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 20
          cache: npm
      - run: npm ci
      - run: npx hexo clean && npx hexo generate
      - uses: actions/upload-pages-artifact@v3
        with:
          path: ./public
  deploy:
    needs: build
    runs-on: ubuntu-latest
    environment:
      name: github-pages
      url: ${{ steps.deployment.outputs.page_url }}
    steps:
      - id: deployment
        uses: actions/deploy-pages@v4
```

然后：

1. 新建仓库 `yourname.github.io`（公开）
2. Settings → Pages → Source 选择 **GitHub Actions**
3. 推送到 main 分支，一两分钟后就能访问了 ✅

## 📚 常用命令速查

```bash
npx hexo new post "文章标题"     # 新建文章
npx hexo new page "页面标题"     # 新建独立页面
npx hexo clean                   # 清理旧的 public 目录
npx hexo generate                # 生成静态文件
npx hexo server --debug          # 本地预览
npx hexo deploy                  # 手动部署（需要在 _config.yml 配置 deploy）
```

## 📝 目录结构

```
project/
├── _config.yml              # Hexo 主配置
├── _config.next.yml          # NexT 主题配置
├── package.json
├── .github/workflows/       # CI/CD 部署
├── source/
│   ├── _posts/              # 博客文章
│   ├── _data/head.njk       # 自定义注入脚本（Giscus）
│   ├── about/               # 关于页面
│   ├── categories/          # 分类页面
│   ├── tags/                # 标签页面
│   ├── archives/            # 归档页面
│   ├── images/              # 图片资源
│   └── assets/              # 自定义 CSS/JS
├── themes/                  # （已通过 npm 安装到 node_modules）
└── public/                  # 构建产物（不提交）
```

## 💡 心得

- **先本地跑通再 push** —— 避免 CI 错误来回改
- **不要直接改 node_modules 里的主题文件** —— 升级会覆盖。用 `_config.next.yml` 和 `source/_data/` 覆盖
- **开启 post_asset_folder** —— 每篇文章可以有自己的图片目录，引用更清晰
- **深色模式一定要开** —— NexT 原生支持，不费事儿

祝你的博客越写越好 🎉

---

如果你觉得有用，欢迎在评论区留言交流！👇

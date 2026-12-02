c:\Users\Administrator\Desktop\project\
├── _config.yml                 # Hexo 主配置（站点信息、URL、插件）
├── _config.next.yml             # NexT 主题配置（基于默认配置做增量修改）
├── package.json                 # 依赖管理
├── .gitignore
├── .github/workflows/deploy.yml # GitHub Actions 自动部署
├── themes/next/                 # NexT v8.29 主题（复制自 npm 包）
├── source/
│   ├── _posts/                  # 博客文章
│   │   ├── 2026-12-02-first-post.md        # 🎯 完整搭建教程
│   │   └── 2026-12-02-markdown-cheatsheet.md # 📝 Markdown 速查
│   ├── _data/
│   │   ├── head.njk             # Giscus 评论注入脚本（模板）
│   │   └── body-end.njk
│   ├── about/index.md           # 关于页面
│   ├── archives/index.md        # 归档页面
│   ├── categories/index.md      # 分类页面
│   └── tags/index.md            # 标签页面
└── public/                      # 构建产物（gitignore）
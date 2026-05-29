# ZhiWei's Tech Notes

使用 [Hugo](https://gohugo.io/) + [PaperMod](https://github.com/adityatelange/hugo-PaperMod) 搭建的技术博客。

## 本地开发

```bash
# 安装 Hugo (extended 版)
# Windows: scoop install hugo-extended
# macOS: brew install hugo

# 启动开发服务器
hugo server -D

# 构建
hugo --minify
```

## 写文章

```bash
hugo new content posts/my-post.md
```

## 部署

推送 `main` 分支，GitHub Actions 自动构建并部署到 GitHub Pages。

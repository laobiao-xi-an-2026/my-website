# my-website

我的第一个 GitHub 网站练习项目。

- `index.html`：最简单的单页网站，含一个蓝色登录按钮
- `.github/workflows/deploy.yml`：合并或推送到 main 分支后自动发布到 GitHub Pages

## 启用自动发布（首次需要手动点一次）

1. 打开仓库的 Settings → Pages
2. Build and deployment → Source 选择 **GitHub Actions**
3. 之后每次把改动推到 main 分支，Actions 会自动构建并发布

## 下一步练习

把 `index.html` 里的登录按钮颜色从蓝色改成别的颜色，走一遍「建分支 → 改文件 → 提交 PR → 合并 → 自动上线」的流程。

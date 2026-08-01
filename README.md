# 一起入殖门

这是一个无需构建工具的纯静态单页项目，可直接部署到 GitHub Pages。

## 本地打开

直接双击 `index.html` 即可在浏览器中打开。

## 部署到 GitHub Pages

1. 将本文件夹中的全部文件提交到 GitHub 仓库的默认分支。
2. 打开仓库的 **Settings → Pages**。
3. 在 **Build and deployment** 中选择 **Deploy from a branch**。
4. 选择默认分支和 `/ (root)` 目录，然后保存。
5. 等待 GitHub Pages 显示公开访问地址。

入口文件为仓库根目录下的 `index.html`。页面的 CSS 和 JavaScript 均内嵌于入口文件中，不依赖绝对路径或外部资源。

# The Simulacra Museum

这是已构建完成的 GitHub Pages 静态网站包，不需要 npm install，也不要上传 Design Project 的开发工程。

## 发布方法（尚未替你上传或发布）

1. 在 GitHub 创建仓库，建议仓库名 `the-simulacra-museum`。
2. 将本文件夹**内部的全部文件和子文件夹**提交到仓库根目录（不要再套一层 The Simulacra Museum 目录）。包含隐藏文件 `.nojekyll`。建议使用 GitHub Desktop；也可使用 Git 命令行。
3. 打开仓库 Settings → Pages → Build and deployment，Source 选择 Deploy from a branch，分支选择 main，文件夹选择 / (root)，Save。
4. 等待 Pages 部署完成，使用页面提供的网址。项目仓库通常为 `https://你的用户名.github.io/the-simulacra-museum/`，以GitHub实际显示的地址为准。

首页是 `index.html`，会跳转到正式交互入口 `origin.html`。资源采用相对路径，支持仓库子目录和个人根站点。请保持全部子目录与文件名不变。

## 模型与质量

大GLB在发布包中无损转换为标准glTF+分块bin，避免GitHub单文件大小限制。几何、动画、材质和内嵌贴图按原字节保留，缓冲视图逐个比对通过；无需Git LFS。所有文件均小于25MiB，网站约526MiB，低于Pages的1GB上限。具体见PACKAGE-REPORT.json。

网站本身包含大量3D素材，首次进入需要下载模型；请等待加载完成。浏览器要求WebGL2。音乐在首次交互后开始，可用右上角按钮控制。

## 本地预览

不能直接双击HTML用file://运行。请用VS Code Live Server打开此文件夹，或用任意静态HTTP服务器。原开发工程的Start-Website.cmd仍只启动开发版，不是此发布包。

## 官方说明

- Pages发布来源：https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site
- Pages大小限制：https://docs.github.com/en/pages/getting-started-with-github-pages/github-pages-limits
- GitHub文件大小：https://docs.github.com/en/repositories/working-with-files/managing-large-files/about-large-files-on-github

本包仅作构建与交付，尚未创建GitHub仓库、上传或上线。发布前请确认你对模型、字体、视频、音乐和第三方组件具有相应发布权限；开发工程中的来源记录予以保留。

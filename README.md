# MUJI 风格实体感电子相册

一个单文件 HTML 相册项目：照片夹层、封面贴纸编辑、翻页交互。

## 功能

- 50 页照片夹层与实体相册式翻页。
- 自定义封面颜色、文字和贴纸；贴纸支持裁剪、拖动、缩放、旋转及图层顺序。
- 单张/批量上传照片，浏览器本地保存。
- 导出/导入 JSON 备份。

## 本地运行

直接用 Chrome 或 Edge 打开 `index.html`。无需安装 Node.js，也无需构建。首次使用建议先上传照片，再点击“导出备份”保存 JSON。

## 发布到你自己的 GitHub Pages

1. 在 GitHub 新建一个 **Public** 仓库，例如 `my-muji-album`。
2. 将本项目文件和文件夹上传到该仓库根目录，确保 `index.html` 位于根目录。
3. 打开仓库的 **Settings → Pages**，将 **Build and deployment → Source** 设为 **GitHub Actions**。
4. 打开 **Actions**，等待 `Deploy MUJI Album to GitHub Pages` 运行成功。
5. 访问 `https://你的用户名.github.io/仓库名/`。

之后每次向 `main` 分支推送更新，GitHub Actions 会自动重新发布。

## 让其他人建立自己的独立副本

如果希望别人不使用你的仓库作为网站托管来源：

1. 你先把本项目上传到自己的公开仓库。
2. 在仓库 **Settings → General** 中启用 **Template repository**。
3. 其他人进入你的项目主页，点击 **Use this template → Create a new repository**，把模板复制到他们自己的 GitHub 账号。
4. 他们在自己的新仓库中启用 GitHub Pages（Settings → Pages → GitHub Actions）。
5. 他们的网站会发布在他们自己的地址：`https://他们的用户名.github.io/他们的仓库名/`。

通过 **Use this template** 创建的是独立仓库；部署和后续更新由新仓库所有者自己管理，不会把网站部署到你的仓库，也不需要你的 GitHub Token。若选择 Fork 也可以独立启用 Pages，但 Fork 会保留与上游项目的关联；想让使用者拥有干净、独立的项目副本，推荐 Template。


## 隐私提醒

GitHub Pages 发布的网站是公开网页。请勿将私人或敏感照片上传到公开 Pages。

## 开源许可

本项目采用 **MIT License**。你可以使用、复制、修改、合并、发布、分发、再许可及销售本项目软件的副本，但须在软件副本或实质性部分中保留原版权声明和许可证文本。完整条款见仓库根目录的 `LICENSE` 文件。

版权声明：Copyright (c) 2026 jxchen997。

请注意：MIT License 适用于本仓库提供的软件代码及随附文档，不会自动授予你对其他用户自行添加的照片、个人内容、商标或第三方素材的权利。部署者应确保自己上传的图片和素材具有相应使用权限。

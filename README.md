# 尼罗河长夜

古埃及王后谷数字博物馆。进入网页后，可点灯参观三座墓室、阅读壁画热点并体验「唤醒档案」。

## 用 GitHub Pages 发布

1. 解压发布包。打开 [GitHub 新建仓库](https://github.com/new)，仓库名可填 `nile-museum`，可见性选 **Public**，点击 **Create repository**。
2. 在仓库里点 **Add file → Upload files**。空仓库可以点 **uploading an existing file**。把解压后同一层的 `index.html`、`assets` 文件夹、`README.md` 和 `.nojekyll` 拖到上传区，确认列表保留了 `assets/` 路径，然后点击 **Commit changes**。上传解压后的内容，仓库首页应能直接看到 `index.html`。
3. 在仓库里选 **Settings → Pages**。将 **Source** 设为 **Deploy from a branch**，下面选择 `main` 和 `/(root)`，点 **Save**。如果刚创建的仓库用了其他默认分支，就选实际上传文件的分支。
4. 等待发布，回到 **Settings → Pages**，点击 **Visit site**。以 `nile-museum` 为仓库名时，网址通常是 `https://你的GitHub用户名.github.io/nile-museum/`。

[GitHub 上传文件说明](https://docs.github.com/en/repositories/working-with-files/managing-files/adding-a-file-to-a-repository) · [GitHub Pages 发布说明](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)

## 素材来源

- 三座墓的全景为依据王后谷资料生成的画面。网页内部保留各壁画与实拍的对照来源。
- 关卡中的历史照片来自都灵埃及博物馆影像档案。王后下棋的实拍底片为 E00461，阿努比斯和托特的实拍底片分别为 B00237 和 B00236。详见相应墓室的档案链接。
- 马善政字体随站点提供，许可见 `assets/MaShanZheng-OFL.txt`。全景播放器 Pannellum 的 MIT 许可附在 `index.html` 源码中。
- 部分馆藏和影视、游戏对比配图沿用原网页的来源链接。图片站点不可访问时，展览保留对应的来源入口。

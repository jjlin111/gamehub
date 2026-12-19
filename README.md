# 游戏库（网页版）

十二款小游戏的纯静态网页合集，已部署到 GitHub Pages：

**https://jjlin111.github.io/gamehub/**

## 内容

- 点击封面观看实机演示，点击「全屏游玩」直接进入游戏。
- 功能与本地版 `游戏库.html` 一致，仅将原本内嵌在单个 HTML 中的游戏、封面与录像拆分为独立文件，便于网页加载和托管。
- 不依赖服务器或构建步骤，纯静态 HTML/CSS/JS。
- Windows 便携版专用的启动器、WebView2 组件及「运行数据」不包含在内；浏览器中所有 12 款游戏均可直接游玩。

## 目录

- `index.html`：游戏库主页与加载逻辑
- `assets/games/`：12 款游戏页面
- `assets/posters/`：封面图（WebP，宽高不超过 800px）
- `assets/demos/`：实机演示视频（H.264 MP4）
- `favicon.svg`：站点图标

## 更新

修改源文件后重新生成 `index.html` 与 `assets/`，提交并推送到 `main` 分支，GitHub Pages 会自动更新。

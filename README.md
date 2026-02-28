# 林宥嘉最好听的歌曲投票 (Yoga Lin Best Songs Vote)

这是一个简单的在线投票程序，用于选出你心目中林宥嘉最好听的歌曲。

## 功能特点

*   **创建投票**：自定义投票标题和选项。
*   **实时投票**：点击选项即可投票，实时更新票数和百分比。
*   **防重复投票**：同一设备只能投一次。
*   **结果展示**：直观的进度条显示投票结果。
*   **数据持久化**：刷新页面数据不丢失。
*   **紫色主题**：优雅的紫色渐变设计。

## 如何部署到 Vercel

由于这是一个纯静态 HTML/CSS/JS 项目，非常适合部署到 Vercel。

### 方法 1：通过 GitHub 部署 (推荐)

1.  在 GitHub 上创建一个新的仓库 (Repository)。
2.  将本项目代码推送到 GitHub 仓库：
    ```bash
    git init
    git add .
    git commit -m "Initial commit"
    git branch -M main
    git remote add origin <你的GitHub仓库地址>
    git push -u origin main
    ```
3.  登录 [Vercel](https://vercel.com)。
4.  点击 "Add New..." -> "Project"。
5.  选择并导入刚才创建的 GitHub 仓库。
6.  点击 "Deploy"。

### 方法 2：使用 Vercel CLI

1.  安装 Vercel CLI：`npm i -g vercel`
2.  在项目根目录运行：`vercel`
3.  按照提示完成部署。

## 本地运行

直接双击打开 `index.html` 文件即可在浏览器中运行。

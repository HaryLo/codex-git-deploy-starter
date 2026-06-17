# Git Deploy Starter

这是一个最小 Git + GitHub Pages 示例仓库，用来演示从本地文件到线上部署的完整流程。

## Git 是什么

Git 是一个版本控制工具。你可以把它理解成项目的“时间线”：

- `git status`：查看哪些文件改了。
- `git add .`：把改动放进下一次快照。
- `git commit -m "message"`：保存一个带说明的版本。
- `git push`：把本地版本推送到 GitHub。
- `git pull`：从 GitHub 拉取别人或另一台电脑上的最新版本。

## 当前部署方案

这个仓库使用 GitHub Pages 部署静态网页：

1. 本地修改 `index.html`。
2. 提交改动。
3. 推送到 GitHub。
4. GitHub Pages 自动更新线上页面。

以后常用命令：

```powershell
git status
git add .
git commit -m "Update site"
git push
```


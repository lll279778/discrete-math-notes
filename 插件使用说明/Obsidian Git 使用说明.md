---
tags: [插件, 使用说明]
---

# Obsidian Git 使用说明

> 版本 2.44.0（已安装）。设置入口：`设置 → Git`。仓库：`Vinzent03/obsidian-git`

## 它是什么

把 Git 版本控制搬进 Obsidian：自动提交、拉取、推送，提供源代码管理面板、历史记录和差异对比，不用切到终端。桌面端调用系统里已安装的 Git。

## 一次性配置

1. 本机已装 Git 且在命令行能运行 `git --version`。
2. 本库已经是 git 仓库（本库已有 `.git`，并在 GitHub 上有远程仓库 `origin`）。
3. `设置 → Git` 里确认用户名、邮箱（或沿用全局配置）。
4. 需要自动备份时打开 **Automatic commit-and-sync**，常用选项：
   - 间隔（分钟）：到点自动执行 commit + pull + push。
   - Commit message：默认是 `vault backup: {{date}}`。
   - **Auto-pull on startup**：打开 Obsidian 时先拉取。
5. 认证：HTTPS 推送需要凭据（Windows 下用 Git Credential Manager 存一次即可）；SSH 需配好 key。卡在认证时在终端先 `git push` 一次验证。

## 日常用法

命令面板搜索：

| 命令 | 作用 |
|------|------|
| `Git: Commit-and-sync` | 提交全部改动、拉取、推送（最常用） |
| `Git: Commit all changes` | 只提交，不推送 |
| `Git: Push` / `Git: Pull` | 单独推送或拉取 |
| `Git: Open source control view` | 侧栏查看改动，暂存/取消暂存/提交 |
| `Git: Open history view` | 查看提交历史与每次改了哪些文件 |
| `Git: Open diff view` | 并排对比差异，可按块暂存或还原 |
| `Git: List changed files` | 弹窗列出所有改动文件 |
| `Git: Edit .gitignore` | 编辑忽略规则 |

- 冲突：在实时预览里打开冲突文件，会有高亮区块和“保留本地 / 保留远程 / 两者都留”按钮，处理完在源代码管理面板标记已解决再提交。
- 编辑器行号旁可以显示新增、修改、删除标记（桌面端，在设置里开）。

## 常见问题

- **手机端**：官方明确说“很不稳定”，只适合应急；多用电脑端。
- **自动备份没反应**：先手动跑一次 `Git: Commit-and-sync` 看报错，多半是远程地址或认证问题，不是插件问题。
- **界面里改完没同步**：检查设置里 Automatic commit-and-sync 是否开启，以及间隔是否太长。
- 详细文档：https://publish.obsidian.md/git-doc

---
tags: [插件, 使用说明]
---

# TaskNotes 使用说明

> 版本 5.2.0（已安装）。设置入口：`设置 → TaskNotes`。仓库：`callumalpass/tasknotes`

## 它是什么

基于笔记的任务管理插件：**每个任务是一条独立的 Markdown 笔记**，状态、日期、项目、优先级等放在 frontmatter，正文照常写 Markdown。任务列表、看板、日历、日程视图都是 Obsidian **Bases** 的 `.base` 视图文件，没有额外的数据库。

README 也提到它带番茄钟、计时、提醒、重复任务（RRULE）、任务依赖、Google / Outlook 日历同步等，但本库目前只用它的核心：任务笔记 + 视图。

## 一次性配置

1. 需要 Obsidian **1.13.1 或以上**。
2. `设置 → 核心插件` 打开 **Bases**（TaskNotes 的视图依赖它）。
3. 启用社区插件 **TaskNotes**。本库启用后已自动生成：
   - `TaskNotes/Tasks/`：任务笔记存放位置（`设置 → TaskNotes → Tasks folder`）。
   - `TaskNotes/Views/`：默认视图文件。
   - `_mdbase/` 和根目录 `mdbase.yaml`：任务类型定义和校验配置（插件自动生成，别手动改，除非清楚在做什么）。
4. 当前配置要点：任务用 `#task` 标签识别；文件名格式 `zettel` 且标题存文件名；默认状态 `open`、默认优先级 `normal`；新任务默认计划日期为今天。

## 日常用法

命令面板搜索：

| 命令 | 作用 |
|------|------|
| `TaskNotes: Create new task` | 新建任务，弹窗里可一行输入自然语言（日期、时间、`#标签`、`@context`、`+项目`、优先级、时长等会被识别） |
| `TaskNotes: Open tasks view` | 打开任务列表（默认含 Today、Inbox、Overdue、This Week 等） |
| `TaskNotes: Open Kanban board` | 打开按状态分列的看板 |
| `TaskNotes: Open calendar view` | 打开任务日历，可拖动改期 |
| `TaskNotes: Open agenda view` | 按天列出计划/到期任务 |

- 任务笔记的 frontmatter 由插件读写；在任务卡片上可以直接改状态、日期、优先级。
- 普通笔记里的 `- [ ]` 复选框可以转换成任务笔记（命令面板有对应命令）。
- 视图文件在 `TaskNotes/Views/*.base`，可用 Bases 界面改筛选/排序/分组，也可以复制一份做新视图。

## 常见问题

- **视图打开是空的或报错**：确认核心插件 **Bases** 已启用。
- **已有任务笔记怎么迁移**：官方文档 https://tasknotes.dev/ ，本库目前没有旧任务需要迁移。
- **和 Dataview 任务查询冲突吗**：不冲突。TaskNotes 的任务也是普通 md 笔记，Dataview 的 `TASK` 查询只看复选框，看不到 TaskNotes 任务卡片上的状态；要统计 TaskNotes 任务用 Bases 视图或 Dataview 查 frontmatter。
- 本插件界面和自然语言解析都支持中文。

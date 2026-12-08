---
tags: [插件, 使用说明]
---

# Templater 使用说明

> 版本 2.27.0。设置入口：`设置 → Templater`

## 它是什么

用 `<% %>` 语法做动态模板：自动填日期、文件名，弹窗让你输入参数，按文件夹自动套模板。替代 Obsidian 自带的「模板」核心插件。

## 一次性配置

模板文件夹和概念卡片模板已经建好了：`模板/概念卡片.md`。

1. `Ctrl+,` → Templater → **Template folder location** → 选 `模板`
2. 建议打开 **Trigger Templater on new file creation**（新建文件时自动处理模板）
3. 建议打开 **Automatic jump to cursor**（插入后光标跳到 `<% tp.file.cursor() %>` 的位置）

## 日常用法

- 在已有笔记里插入：`Ctrl+P` → 输入 `Templater: Insert template` → 选模板
- 从模板新建笔记：`Ctrl+P` → `Templater: Create new note from template`
- 自动套模板：设置 → Templater → **Folder Templates** → 添加一行：
  - 文件夹：`群论`
  - 模板：`模板/概念卡片.md`
  - 之后在 `群论/` 里新建任何笔记都会自动套用（需要第二步的 trigger 开关打开）

## 模板语法速查

| 写法 | 效果 |
|------|------|
| `<% tp.date.now("YYYY-MM-DD") %>` | 今天日期 |
| `<% tp.date.now("YYYY-MM-DD", 1) %>` | 明天 |
| `<% tp.file.title %>` | 当前笔记文件名 |
| `<% tp.file.cursor() %>` | 插入后光标停在这里 |
| `<% tp.system.prompt("输入章节名") %>` | 弹窗让你填内容 |

语法区分大小写，`tp` 是小写。

## 常见问题

- **插入了但 `<% %>` 没被替换**：模板文件夹没设置，或用的不是 Templater 的插入命令（核心「模板」插件不处理 `<% %>`）。
- **概念卡片没自动套上**：Folder Templates 里文件夹路径要写相对库根目录的路径，且 trigger on new file creation 要开。
- 核心「模板」插件和 Templater 不冲突，但建议只留 Templater，避免两个入口混淆。
- 插件配置存在 `.obsidian/plugins/templater-obsidian/data.json`，换电脑时连同库一起拷走即可。

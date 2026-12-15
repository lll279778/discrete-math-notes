---
tags: [插件, 使用说明]
---

# Calendar 使用说明

> 版本 1.5.10（已安装）。设置入口：`设置 → Calendar`。仓库：`liamcain/obsidian-calendar-plugin`

## 它是什么

在右侧边栏放一个月历，用来查看和跳转每日笔记（Daily notes）。它本身不定义日记格式，而是读取 Obsidian 核心插件 **Daily notes** 的设置：日期格式、模板位置、新日记存放文件夹。

## 一次性配置

1. 先在 `设置 → 核心插件` 打开 **Daily notes**（日记），设好日期格式（如 `YYYY-MM-DD`）、模板文件、日记文件夹。
2. 在 `设置 → 社区插件` 启用 **Calendar**。
3. `设置 → Calendar` 可选项：
   - **Start week on**：一周从周日还是周一开始（默认跟随系统区域）。
   - **Words per Dot**：每个实心点代表多少字，默认 250；设 `0` 关闭字数统计，最多显示 5 个点。
   - **Confirm before creating new note**：点到没有日记的日期时，是否先弹窗确认再创建。
   - **Show week number**：显示周数列（周记功能已拆分，一般不必要）。

## 日常用法

- 右侧边栏点日历图标打开；`Ctrl/Cmd` + 单击日期打开对应每日笔记，没有就按你的日记模板新建。
- 日历格子上的 **实心点** = 当天笔记的字数进度；**空心点** = 当天笔记里还有未完成任务。
- `Ctrl/Cmd` + 悬停可预览当天笔记内容；`Ctrl/Cmd` + 单击在新分栏打开。
- 不小心关掉日历：命令面板运行 `Calendar: Open view` 重新打开。
- 从其他月份打开笔记后想定位：命令面板运行 `Calendar: Reveal open note`。
- 日历视图可以拖到左侧栏或主区域。

## 常见问题

- **点日期建出来的笔记位置/名字不对**：改的是核心 **Daily notes** 的设置，不是 Calendar 的设置。
- **周记**：Calendar 的周记功能已标记废弃，推荐用独立的 Periodic Notes 插件；本库不需要可不管。
- **外观**：跟随主题，想改样式在 CSS 片段里覆盖 `#calendar-container` 下的变量（如 `--color-dot`）。

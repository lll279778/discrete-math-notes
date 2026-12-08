---
tags: [插件, 使用说明]
---

# Dataview 使用说明

> 版本 0.5.68。设置入口：`设置 → Dataview`

## 它是什么

把每条笔记当成数据库里的一行，按属性、标签、任务状态自动生成列表和表格。索引不再手写，新建的笔记自动出现在结果里。

## 三个基础概念

1. **Frontmatter**：笔记开头 `---` 之间的属性

```yaml
---
tags: [离散数学/群论]
status: 未掌握
---
```

2. **内联字段**：正文里写 `状态:: 未掌握`，和 frontmatter 等效
3. **标签**：`#离散数学/群论`，层级用 `/`；查询父标签 `#离散数学` 会包含子标签的笔记

## 可直接用的查询

列出所有群论笔记：

````markdown
```dataview
LIST
FROM #离散数学/群论
```
````

按最近修改排序：

````markdown
```dataview
TABLE file.mtime AS "最近修改"
FROM #离散数学/群论
SORT file.mtime DESC
```
````

全库未完成任务：

````markdown
```dataview
TASK
FROM #离散数学
WHERE !completed
```
````

按掌握状态筛选（笔记 frontmatter 里要有 `status`）：

````markdown
```dataview
TABLE status AS 状态, file.name AS 笔记
FROM "群论"
WHERE status = "未掌握"
```
````

内联查询（在正文里直接算一行的值）：

```markdown
当前笔记：`= this.file.name`
```

## 查询语法骨架

```
LIST / TABLE / TASK / CALENDAR    ← 输出什么
FROM #标签 或 "文件夹" 或 [[笔记]]  ← 从哪找
WHERE status = "未掌握"            ← 过滤条件
SORT file.mtime DESC               ← 排序
LIMIT 20                           ← 限制条数
```

- 自动字段：`file.name`、`file.folder`、`file.ctime`、`file.mtime`、`tags`
- 自定义字段：frontmatter 里的键名直接用

## 使用建议

- 概念笔记统一 frontmatter：`tags`、`status`（未掌握 / 复习中 / 已掌握）
- 查询块在实时预览和阅读视图都会渲染；结果不更新时按设置里的 Refresh interval 检查，或重开笔记
- **别开 JavaScript 查询**，DQL 够用了，JS 查询有安全和维护成本
- 查询结果只认属性，不读正文；显示为空先检查标签和 frontmatter 拼写
- 同一篇笔记里别写太多查询块，查询多会拖慢打开速度

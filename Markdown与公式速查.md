---
tags: [速查, Markdown, 离散数学]
---

# Markdown 与公式速查

> 记数学笔记够用的语法集合。忘了直接回来翻。相关索引：[[群论 MOC]]

## 一、基础语法

```markdown
# 一级标题
## 二级标题

- 无序列表
1. 有序列表
  - 嵌套列表（缩进两个空格）

**粗体**  *斜体*  ==高亮==  ~~删除线~~  `行内代码`

> 普通引用

- [ ] 待办事项
- [x] 已完成

---（分隔线）

[外部链接](https://example.com)
```

表格：

```markdown
| 性质 | 群 | 半群 |
|------|----|------|
| 封闭 | 是 | 是 |
| 单位元 | 有 | 无 |
```

## 二、Obsidian 扩展语法

```markdown
[[另一篇笔记]]
[[笔记#标题]]
[[笔记|显示文字]]

![[图片.png]]
![[另一篇笔记]]        （整篇嵌入）

#群论/子群             （行内标签）

%%这是注释，预览时不显示%%

> [!definition] 定义
> 群 (G, ·) 满足封闭、结合、单位元、逆元。
```

Callout 常用类型：`note`、`tip`、`warning`、`example`、`question`、`quote`、`success`、`failure`。

## 三、公式：行内与块级

```markdown
行内：设 $G=(G,\cdot)$ 是群，则逆元 $a^{-1}$ 唯一。

块级：
$$
|G| = [G:H] \cdot |H|
$$
```

- 阅读视图 / 实时预览下才渲染；源码模式看到的是原始 LaTeX，正常。
- Mathpix、手写识别的结果一般能直接用，但要替换：`\[ \]` → `$$ $$`，`\( \)` → `$ $`。
- 中文和公式相邻时，公式前后各留一个空格更稳。

## 四、常用符号

| 想写    | LaTeX                                              |     |                           |
| ----- | -------------------------------------------------- | --- | ------------------------- |
| 上标/下标 | `x^2`、`a_n`、`x^{n+1}`                              |     |                           |
| 分式/根号 | `\frac{a}{b}`、`\sqrt{x}`、`\sqrt[n]{x}`             |     |                           |
| 属于/子集 | `\in`、`\notin`、`\subseteq`、`\subset`、`\varnothing` |     |                           |
| 数集    | `\mathbb{N}`、`\mathbb{Z}`、`\mathbb{Z}_n`           |     |                           |
| 整除    | `a \mid b`、`a \nmid b`                             |     |                           |
| 运算    | `\cdot`、`\times`、`\circ`、`a^{-1}`                  |     |                           |
| 生成、阶  | `\langle a \rangle`、`                              | G   | `、`\operatorname{ord}(a)` |
| 同态/同构 | `\varphi: G \to G'`、`G \cong H`                    |     |                           |
| 核与像   | `\ker\varphi`、`\operatorname{Im}\varphi`           |     |                           |
| 等价/蕴含 | `\iff`、`\Rightarrow`、`\Leftrightarrow`             |     |                           |
| 子群    | `H \le G`                                          |     |                           |

## 五、群论常用写法

```latex
子群：      H \le G
陪集：      aH = \{ ah \mid h \in H \}
拉格朗日：  |G| = [G:H]\,|H|
循环群：    G = \langle a \rangle
Klein 四元群：V_4 = \{e, a, b, ab\}
置换：      \begin{pmatrix} 1 & 2 & 3 \\ 3 & 1 & 2 \end{pmatrix}
置换群：    S_n,\quad A_n
同态：      \varphi: G \to G',\quad \ker\varphi = \{ g \in G \mid \varphi(g) = e' \}
```

多行推导与分段函数：

```latex
$$
\begin{aligned}
|G| &= |H_1| + |H_2| \\
    &= [G:H]\,|H|
\end{aligned}
$$

$$
f(x)=\begin{cases}
x^2, & x \ge 0 \\
-x,  & x < 0
\end{cases}
$$
```

## 六、排版习惯

- 短符号（H ≤ G、a⁻¹）用行内 `$...$`；长推导用块级 `$$...$$`，别整段证明都用块级，排版会散。
- 定义、定理、易错点用 callout 固定样式，复习时一眼能扫到。
- 结构图（群关系、置换示意）用 Mermaid 或 Excalidraw，别硬用公式排。
- 标签只做维度（`#离散数学`、`#待复习`），概念之间的关系用 `[[链接]]`。

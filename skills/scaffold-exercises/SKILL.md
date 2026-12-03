---
name: scaffold-exercises
description: 创建包含章节、题目、答案和讲解的练习目录结构，并确保通过 linting。适用于用户想搭建练习骨架、创建练习占位文件，或设置新的课程章节时。
---

# 搭建练习

创建能通过 `pnpm ai-hero-cli internal lint` 的练习目录结构，然后用 `git commit` 提交。

## 目录命名

- **章节（Sections）**：放在 `exercises/` 下的 `XX-section-name/`（例如 `01-retrieval-skill-building`）
- **练习（Exercises）**：放在某个章节下的 `XX.YY-exercise-name/`（例如 `01.03-retrieval-with-bm25`）
- 章节编号是 `XX`，练习编号是 `XX.YY`
- 名称用 dash-case（全小写、用连字符连接）

## 练习的三种形态

每个练习至少需要下列子文件夹中的一个：

- `problem/` —— 学员的工作区，里面留着 TODO
- `solution/` —— 参考实现
- `explainer/` —— 概念讲解材料，不放 TODO

创建骨架时，除非计划里指定了别的形态，否则默认用 `explainer/`。

## 必需文件

每个子文件夹（`problem/`、`solution/`、`explainer/`）都要有一个 `readme.md`，要求：

- **非空** —— 必须有真实内容，哪怕只有一行标题
- 里面不能有失效链接

创建骨架时，生成只带标题和描述的最小 readme：

```md
# Exercise Title

Description here
```

如果子文件夹里有代码，还需要一个 `main.ts`（超过 1 行）。但对骨架而言，只放 readme 的练习是可以接受的。

## 工作流

1. **解析计划** —— 提取章节名、练习名和各自的形态
2. **建目录** —— 对每条路径执行 `mkdir -p`
3. **写骨架 readme** —— 每个形态文件夹一个带标题的 `readme.md`
4. **跑 lint** —— 执行 `pnpm ai-hero-cli internal lint` 验证
5. **修错** —— 反复迭代，直到 lint 通过

## lint 规则摘要

linter（`pnpm ai-hero-cli internal lint`）会检查：

- 每个练习都有子文件夹（`problem/`、`solution/`、`explainer/`）
- 至少存在 `problem/`、`explainer/`、`explainer.1/` 三者之一
- 主文件夹里存在非空的 `readme.md`
- 没有 `.gitkeep` 文件
- 没有 `speaker-notes.md` 文件
- readme 里没有失效链接
- readme 里没有 `pnpm run exercise` 命令
- 除非是只放 readme 的练习，否则每个子文件夹都要有 `main.ts`

## 移动与重命名练习

重新编号或移动练习时：

1. 用 `git mv`（而不是 `mv`）重命名目录，保住 git 历史
2. 更新数字前缀以维持顺序
3. 移动完成后重新跑一遍 lint

示例：

```bash
git mv exercises/01-retrieval/01.03-embeddings exercises/01-retrieval/01.04-embeddings
```

## 示例：从计划生成骨架

给定这样一份计划：

```
Section 05: Memory Skill Building
- 05.01 Introduction to Memory
- 05.02 Short-term Memory (explainer + problem + solution)
- 05.03 Long-term Memory
```

先建目录：

```bash
mkdir -p exercises/05-memory-skill-building/05.01-introduction-to-memory/explainer
mkdir -p exercises/05-memory-skill-building/05.02-short-term-memory/{explainer,problem,solution}
mkdir -p exercises/05-memory-skill-building/05.03-long-term-memory/explainer
```

然后写 readme 骨架：

```
exercises/05-memory-skill-building/05.01-introduction-to-memory/explainer/readme.md -> "# Introduction to Memory"
exercises/05-memory-skill-building/05.02-short-term-memory/explainer/readme.md -> "# Short-term Memory"
exercises/05-memory-skill-building/05.02-short-term-memory/problem/readme.md -> "# Short-term Memory"
exercises/05-memory-skill-building/05.02-short-term-memory/solution/readme.md -> "# Short-term Memory"
exercises/05-memory-skill-building/05.03-long-term-memory/explainer/readme.md -> "# Long-term Memory"
```

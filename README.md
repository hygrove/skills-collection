# skills-collection ——  技能收集仓库

> 这是一个给 AI 助手 装"技能/插件"的仓库。
> 把平时跨机器、跨项目能复用的技能集中在这里，换电脑或重装时，拉下来复制一下就能用。
> 技能均按 Agent Skills 开放规范编写（`SKILL.md` + 可选 `assets/`、`references/`），**不绑定任何一家平台**——Claude Code、Cursor、Codex、Gemini CLI 等主流 AI 工具，只要能读各自的 skills 目录，复制进去就能用。

---

## 一、先搞懂：什么是"技能（skill）"？

用大白话讲：**技能就是一份写给 AI 看的"操作说明书"**。

- 比如你平时跟 AI 助手聊天，它是凭"常识"在答。
- 当你装了一个技能，就相当于塞给它一本**专项手册**（比如"怎么严酷地拷问一个方案""怎么把对话整理成开发工单"）。
- 装好之后，AI 要么**你点名让它用**，要么**它自己看场景自动用**。

类比：技能 ≈ 你给实习生发的《岗位 SOP 手册》。手册越多，它能干的专业活就越多。

**仓库里每一个技能，都是一个文件夹**，里面至少有一个 `SKILL.md`（说明书本体），有的还带参考资料。

---

## 二、这个仓库里有什么？（分两块，互不混淆）

为了"区分开来"，仓库里的技能清楚地分成两伙：

### 1）你自己的技能（作者原创，单独保留）

| 技能名 | 干嘛用的 |
|--------|----------|
| `extended-thinking` | 扩展性思维回答风格：先给核心答案，再延伸关联知识点、给避坑指南和真实坑提醒。 |
| `vs-dep` | 开发/生产启动配置生成器：自动探测技术栈，产出 dev.ps1 + .vscode 配置（打开项目自启）+ 生产一键启动脚本。 |
| `general-fast-vue` | FastAPI + Vue3 单端口全栈项目架构规约：8 条铁律 + 8 步搭建流程 + 5 个机器闸门（挂载顺序 / 比率列 / 只增不减 / 裸 print / 路径端口硬编码），另含读写分层与云端部署裁决。 |
| `ydfc` | 影刀 RPA 编码模块函数生成器：一句「传入 X，输出 Y」→ 一段可直接粘贴、带 docstring 八项与中文注释的 Python 函数。交付前由门禁脚本做语法 / 目标版本（3.7 / 3.10）/ 结构 / 实跑三重校验，自带 19 条门禁回归用例。遵循 Agent Skills 开放规范，跨 AI 工具可用。 |
| `ub-mode` | 改代码时的纪律约束：写或改任何代码都走「先跑通 → 再做对 → 守惯例」三段式。含 TDD、根因修复、幂等、复杂度/重复率/变异测试三道质量闸门。召唤型，用 `/ub-mode` 触发。 |

> `extended-thinking` / `vs-dep` / `general-fast-vue` / `ydfc` 是**你自己写的**；`ub-mode` 是你**引入并裁剪整合**的社区规则集（来源与授权见第五节脚注）。
> 这 5 个和下面那套"别人家的"严格分开，互不影响。

### 2）Matt Pocock 技能集（38 个，简体中文，来自社区）
中文版仓库：git@github.com:vinvcn/mattpocock-skills-zh-CN.git（同步基线 v1.3.2）

这一套来自 Matt Pocock 开源的 `skills` 合集，覆盖**写代码、审代码、做架构、管 issue、教学**等场景。
共 38 个技能，全部为简体中文本地化版本；**技能名、命令、标签、文件路径与上游保持一致，不加 `-zh` 后缀**，以免破坏技能之间的互相调用和逐字契约。

上游共 40 个（`engineering` 20 + `productivity` 7 + `in-progress` 9 + `misc` 4），本仓库收录 38 个，只剔除 2 个「上游未发布、且没有任何其它技能引用」的：`perfect-docs`、`software-factory`。

> **其中 2 个只在 Claude Code 里生效**：`claude-handoff`（调 `claude --bg` 起后台 agent）、`git-guardrails-claude-code`（往 `.claude/settings.json` 写 hooks）。
> 它们照样收进仓库——在 Claude Code 里克隆本仓库就是全套齐全的；换到别的平台装了既不报错也不触发，因为它们依赖的是 Claude Code 的 hook 机制和 CLI。
> 只想要能跨平台跑的那批，复制时跳过这两个目录即可（下面第三步有具体做法）。

本仓库的中文版经过逐技能比对审查（对照上游 40 个英文原文），已修正：`chief-of-staff` 按上游当前版重译（恢复 4 条委派引用边）、`diagnosing-bugs` / `grilling` / `prototype` 补充中文口语触发词、`scaffold-exercises` / `migrate-to-shoehorn` / `setup-ts-deep-modules` 降低中英混排密度。

- 正式技能 27 个：`engineering/` 20 个 + `productivity/` 7 个
- 实验性技能 7 个（`in-progress/`，beta，可能随时变更）：`chief-of-staff`、`claude-handoff`、`loop-me`、`setup-ts-deep-modules`、`writing-beats`、`writing-fragments`、`writing-shape`
- 低频工具 4 个（`misc/`）：`git-guardrails-claude-code`、`migrate-to-shoehorn`、`scaffold-exercises`、`setup-pre-commit`

导航技能用 `ask-matt`（见第四节），上游不再提供独立的 menu 技能。

> **仓库技能总数 43 个** = 你的 5 个（4 个原创 + 1 个引入整合）+ Matt 中文技能 38 个。

---

## 三、怎么装到自己的电脑？（小白 step by step）

### 第 1 步：找到你的 AI 工具的 skills 目录

各家工具都是「用户主目录下一个以工具名命名的隐藏文件夹 + `/skills/`」，没有就自己建一个：

| 工具 | 用户级 skills 目录 |
|------|-------------------|
| WorkBuddy | `~/.workbuddy/skills/`（Windows：`C:\Users\你的用户名\.workbuddy\skills\`） |
| Claude Code | `~/.claude/skills/`；放进某个项目则用 `<项目>/.claude/skills/` |
| Qoder | `~/.qoder-cn/skills/` |
| Cursor / Codex / Gemini CLI 等 | 通常为 `~/.<工具名>/skills/`，以各自文档为准 |

> 小提示：带点号的文件夹是**隐藏文件夹**，文件管理器里默认看不见，地址栏直接粘贴路径就能进。
>
> 技能内部一律用「本技能目录」做相对定位，**不依赖固定安装路径**，所以同一套技能可以同时装进多个平台，互不干扰。

### 第 2 步：把技能文件夹复制进去

**方式 A：全部装（最简单，推荐先这样）**

把本仓库 `skills/` 目录下的**所有子文件夹**整体复制过去。先把目标目录填进变量，后面几条命令都能复用：

```bash
# 按你用的平台留一行、注掉其余（Windows 用 Git Bash 或 WSL 跑）
SKILLS_DIR="$HOME/.workbuddy/skills"    # WorkBuddy
# SKILLS_DIR="$HOME/.claude/skills"     # Claude Code
# SKILLS_DIR="$HOME/.qoder-cn/skills"   # Qoder

# 全装
cp -r skills/* "$SKILLS_DIR/"
```

> 只想装跨平台能跑的那批，跳过两个 Claude Code 专用技能：
> `for d in skills/*/; do case "$(basename "$d")" in claude-handoff|git-guardrails-claude-code) continue;; esac; cp -r "$d" "$SKILLS_DIR/"; done`

**方式 B：只装一部分（更轻量）**

如果你只想用 Matt 技能 + 导航，可以只复制这几个：

```bash
# 只装 Matt 技能（示例，可自己挑）
cp -r skills/ask-matt skills/grill-me skills/to-spec skills/to-tickets "$SKILLS_DIR/"

# 别忘了你自己的技能
cp -r skills/extended-thinking skills/vs-dep skills/general-fast-vue \
      skills/ydfc skills/ub-mode "$SKILLS_DIR/"
```

> 注意：Matt 技能与上游英文版**同名**，如果你另外装过 `mattpocock/skills` 英文原版，同机并存会撞名，二选一。
>
> `general-fast-vue` 带五个 Python 闸门脚本，想用它们需要本机有 Python；不用脚本也不影响 AI 加载技能本身。

### 第 3 步：让 AI 工具认出来

- 多数工具**复制完不用重启**，下一轮对话就会自动发现新技能。
- 如果没生效，把工具完全退出再打开一次即可（技能列表一般在启动时扫描一次）。

---

## 四、装完后怎么用？（重点：别背，用导航）

技能分两类，用法不同：

### 类型 1：【自动型】—— 你啥都不用做

这类技能**场景对上了 AI 自己会加载**，你不用点名。比如你让它"审一下这段代码"，`code-review` 就自己蹦出来。
（具体哪些见下方清单里的"自动"标记。）

### 类型 2：【召唤型】—— 你得点名它才跑

这类技能必须你**主动叫名字**才会用。怎么叫？在对话输入框里打斜杠 + 技能名：

```
/grill-me
```

或者自然语言也行："用一下 grill-me 技能"。

> 38 个里"召唤型"有 23 个，全背下来不现实。**解决办法：用 `ask-matt` 当导航。**

### 强烈推荐：用 `ask-matt` 当导航

`ask-matt` 就是**技能地图**：

- 你**只记它一个名字**即可。
- 遇到场景不知道用哪个，直接问它："我要做 X，该用哪个技能？"
- 它会从 38 个里挑出**唯一最合适**的那个，并告诉你该怎么叫它。

**新手最小配置（记 3 个就够用）：**
1. `ask-matt` —— 导航，问它"用哪个"
2. `grill-me` —— 拷问/打磨你的想法方案
3. `to-spec` + `to-tickets` —— 把讨论成果变成开发规格与工单

其余的，等真实场景撞上了，问导航技能就知道用哪个了。

> **在线速查表**：不想翻这份 README 时，直接看
> <https://www.workbuddy.cn/space/d/leY11Vw6aITjZGM75MwrV5>
> ——按「要点名 / 自动跑」两栏列全，每个都写了"它是干嘛的"和"什么时候用"。

---

## 五、完整技能清单

### 你自己的技能

| 技能名 | 说明 |
|--------|------|
| `extended-thinking` | 扩展性思维回答：核心答案 → 关联扩展 → 避坑指南 → 真实坑。 |
| `vs-dep` | 开发/生产启动配置生成器：探测技术栈 → 生成 dev.ps1 + .vscode（folderOpen 自启）+ 生产一键脚本。 |
| `general-fast-vue` | FastAPI + Vue3 单端口全栈项目架构规约：8 条铁律 + 8 步流程 + 5 个机器闸门；附读写分层（人工修正/主数据 CRUD）与迁移性·云端部署裁决。**装它之前先看 [技能自己的 README](skills/general-fast-vue/README.md)。** |
| `ydfc` | 影刀 RPA 函数生成器：按「传入 X，输出 Y」产出符合影刀固定骨架、带 docstring 八项与逐行中文注释的完整代码；交付前自动跑 `assets/verify_gate.py`（语法 + 目标版本 `--python 3.7` + 结构 + 剥离壳实跑），`--strict` 可把未测到的检查当失败；门禁自身带 19 条回归自检。只出代码文本，不写工程文件。**跨平台**：见 [SKILL.md 的「跨平台加载」](skills/ydfc/SKILL.md)。 |
| `ub-mode` | 改代码时的纪律约束：先跑通 → 再做对 → 守惯例。含 TDD、根因修复、幂等、CRAP<10 / 重复率<0.8 / 变异测试三道质量闸门。**召唤型**，用 `/ub-mode` 触发。详见 [技能自己的 README](skills/ub-mode/README.md)。 |

> `ub-mode` 是**引入并裁剪整合**的社区规则集（源自 [@poteto](https://github.com/poteto) 的 `poteto-mode`/`pstack`，配套工具为 [unclebob/crapper](https://github.com/unclebob/crapper)、[dryer](https://github.com/unclebob/dryer)、[mutator](https://github.com/unclebob/mutator)），仓库内保留其 MIT LICENSE（版权归 Robert C. Martin）。

### Matt Pocock 技能集 · 自动触发（15 个，场景对上 AI 自己跑）

| 技能名 | 一句话用途 |
|--------|------------|
| `code-review` | 对一段改动做双轴评审（编码规范 + 来源规格） |
| `codebase-design` | 深模块 / 接口 / 接缝设计的共享词汇 |
| `diagnosing-bugs` | 系统化诊断难缠 bug 与性能回退 |
| `domain-modeling` | 边设计边打磨领域术语与 ADR |
| `grilling` | 追问引擎（被 grill 系列技能内部调用） |
| `pr` | 起草 / 改写 PR 正文 |
| `prototype` | 生成一次性逻辑或 UI 原型来回答设计问题 |
| `research` | 派子代理查一手资料并落成仓库里的 Markdown |
| `tdd` | 测试驱动开发 |
| `wizard` | 生成引导人填密钥 / 配置的交互式 bash 向导 |
| `writing-for-agents` | 给 agent 写文档的写法规范 |
| `migrate-to-shoehorn` | 把测试里的 `as` 断言迁到 shoehorn（`misc/` 低频） |
| `scaffold-exercises` | 生成练习目录骨架并过 lint（`misc/` 低频） |
| `setup-pre-commit` | 配 Husky + lint-staged + 类型检查 + 测试（`misc/` 低频） |
| `git-guardrails-claude-code` | 配 Claude Code hooks，在危险 git 命令执行前拦截（`misc/` 低频，**仅 Claude Code 生效**） |

### Matt Pocock 技能集 · 手动召唤（23 个，必须点名 `/技能名` 才跑）

| 技能名 | 一句话用途 | 你可以直接说的触发短语 |
|--------|------------|------------------------|
| `ask-matt` | 路由器：按当前处境推荐该用哪个技能或流程 | "该用哪个技能"、"接下来做什么" |
| `grill-me` | 严酷拷问你的想法 / 方案，找漏洞 | "拷问我"、"挑战一下我的方案" |
| `grill-with-docs` | 同 grill-me，但边问边产出 ADR 和词汇表 | "边问边出文档" |
| `handoff` | 把当前对话压缩成交接文档，给另一个 agent | "写个交接文档" |
| `claude-handoff` | 写交接文档，并直接起一个后台 agent 立刻接手（beta，**仅 Claude Code 生效**） | "交给下一个 agent" |
| `implement` | 按规格说明或工单去实现代码 | "按这个 spec 实现" |
| `implement-spec` | 按 spec 拆 ticket，并行派 implementer 子代理实现 | "按这份 spec 实现全部" |
| `improve-codebase-architecture` | 扫描架构、找"加深模块"机会，出可视化报告 | "审查架构"、"找出浅模块" |
| `retro` | 对一个会话 / 项目做复盘，沉淀可复用经验 | "复盘一下" |
| `setup-matt-pocock-skills` | 为仓库一键配置 issue tracker、分诊标签与领域文档 | "初始化技能配置" |
| `teach` | 多会话教学：系统地教你一个技能 / 概念 | "teach me X"、"教我…" |
| `to-spec` | 把当前对话直接整理成规格说明 | "出个 spec"、"to spec" |
| `to-tickets` | 把计划 / 规格拆成可独立开发的示踪子弹工单 | "拆工单"、"to tickets" |
| `triage` | 给 issues / 外部 PR 分诊（分类、核实、写简报） | "分诊 #42" |
| `wayfinder` | 把超大块工作规划成"决策工单地图"，逐个击破 | "规划这个大任务" |
| `to-questionnaire` | 把答不清的决策变成问卷发给别人填 | "做个问卷" |
| `wait-what` | 用大白话重述你没看懂的那条消息 | "没看懂，重说" |
| `chief-of-staff` | 幕僚长：编排多个子代理 + 用 wiki 记住跨会话经验（beta） | "帮我打理这件事" |
| `loop-me` | 多轮 grilling，把你身上的工作流打磨成可执行的 workflow spec（beta） | "帮我把这个流程问清楚" |
| `setup-ts-deep-modules` | 给 TS 仓库接 dependency-cruiser，强制"深模块"边界（beta） | "给这个仓库配深模块检查" |
| `writing-beats` | 把素材塑造成一段"节拍旅程"式的文章（beta） | "按节拍写这篇文章" |
| `writing-fragments` | 从 grilling 中收集写作碎片，追加到一份素材文档（beta） | "帮我收集写作素材" |
| `writing-shape` | 逐段塑形文章，并论证每一段的格式选择（beta） | "把这份素材改成文章" |

---

## 六、目录结构（仓库长这样）

```
skills-collection/
├── README.md                 # 你正在看的说明
└── skills/                   # 所有技能都在这个文件夹里
    ├── extended-thinking/    # 【你自己的】扩展性思维技能
    ├── vs-dep/               # 【你自己的】开发/生产启动配置生成器
    ├── general-fast-vue/     # 【你自己的】FastAPI+Vue3 单端口全栈架构规约（含 5 个闸门脚本）
    ├── ydfc/                 # 【你自己的】影刀编码模块函数生成器（跨平台，含门禁/自检脚本与规则参考）
    ├── ub-mode/              # 【你引入整合的】改代码纪律约束（三段式 + 三道质量闸门，含 LICENSE）
    ├── ask-matt/             # Matt 技能 · 中文（导航）
    ├── code-review/          # Matt 技能 · 中文（engineering 20 个 + productivity 7 个）
    ├── ...                   # 其余 Matt 正式技能，名字与上游一致、无 -zh 后缀
    ├── chief-of-staff/       # Matt 实验性技能（in-progress 7 个，beta）
    ├── claude-handoff/       # └ 仅 Claude Code 生效（另一个是 git-guardrails-claude-code）
    ├── setup-pre-commit/     # Matt 低频工具（misc 4 个）
    └── （每个技能文件夹里：SKILL.md + 可能的 references/ 等）
```

约定：每个技能文件夹里的 `SKILL.md` 是**必须**的（元数据 + 指令），`references/`、`*.md`、`*.sh` 等是可选的参考资料。frontmatter 只写规范必需的 `name` 与 `description`，不放厂商私有字段，保证跨平台上传/打包不报错；资源一律用相对路径引用，整目录复制即可迁移。

> `general-fast-vue` 比其他技能多一层：它的 `scripts/` 里带**五个可执行的闸门脚本**（Python 写的）。
> 它们需要 Python 环境才能跑；**不跑也不影响 AI 使用技能本身**（规则都写在 SKILL.md 里）。
> 详见 [skills/general-fast-vue/README.md](skills/general-fast-vue/README.md)。

---

## 七、常见问题（FAQ）

**Q1：还需要英文原版吗？**
本仓库只保留简体中文版。想用英文原版请装上游 [`mattpocock/skills`](https://github.com/mattpocock/skills)；两套技能**同名**，同机并存会撞名，二选一。

**Q2：装完没反应 / AI 不用这个技能？**
- 召唤型技能：确认你是**用 `/技能名` 点名**叫它的（自动型才不需要）。
- 通用：复制后把工具重开一次。
- 确认文件夹直接放在 skills 目录的**第一层**（别再套一层同名目录），且里面有 `SKILL.md`。

**Q3：技能之间会打架吗？**
不会。你自己的 `extended-thinking` / `vs-dep` / `general-fast-vue` / `ydfc` / `ub-mode` 和 Matt 那套名字完全不同。各家工具都按"文件夹名 + SKILL.md 里的 name 字段"识别，互不影响。

> 唯一的"分工协作"是：`general-fast-vue` 与 Matt 的 `fullstack-vf` 都覆盖全栈搭建。
> 两者已互相标注了适用边界——**纯 CRUD 后台**用 `fullstack-vf`，**数据批处理进指标库**用 `general-fast-vue`（它还额外含读写分层与云端部署裁决）。

**Q4：我想只装其中几个，怎么挑？**
看上面"完整技能清单"，挑你用得上的那几行，把对应文件夹复制进 `skills/` 即可。新手从"`ask-matt` + `grill-me` + `to-spec`"三件套起步最稳。

**Q5：怎么更新到最新版？**
回到这个仓库 `git pull` 拉最新，再把 `skills/` 重新复制覆盖到本机 `skills/` 目录即可。

---

> 仓库维护约定：你自己的原创技能放 `skills/` 根下独立文件夹；引入整合的社区技能（如 `ub-mode`）同样独立成文件夹，并**保留其原始 LICENSE 与来源说明**；第三方（如 Matt Pocock）技能保持上游原名与目录结构，不额外加语言后缀，以免破坏技能间的互相调用与逐字契约。
>
> 约定提醒：**新增技能时记得同步更新本 README**（第二节的自研技能表、第五节的完整清单表、第六节的目录结构图，以及第三节方式 B 的安装命令），否则换机器重装时会漏掉新技能、总数也对不上。

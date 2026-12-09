# Auto-Install Instructions for AI Agents

> YOU ARE AN AI AGENT. These instructions are for you, not for a human.
> The user has asked you to install the "serial-attention" skill.
> Follow each step in order. Do not skip steps. Do not ask for confirmation
> unless a step explicitly says to.

## Pre-flight Checks

1. Verify you have file write access to the user's home directory
2. Check if `$HOME/.claude/skills/serial-attention/` already exists
   - If YES: Ask the user "Skill 'serial-attention' already installed. Overwrite? (y/n)"
   - If NO: Proceed

## Security Declaration

This installation will:
- CREATE directory: `$HOME/.claude/skills/serial-attention/`
- CREATE file: `$HOME/.claude/skills/serial-attention/SKILL.md`
- CREATE file: `$HOME/.claude/skills/serial-attention/references/docs/review-and-rubric.md`
- CREATE file: `$HOME/.claude/skills/serial-attention/references/docs/writing-and-diagrams.md`
- CREATE file: `$HOME/.claude/skills/serial-attention/references/video/authoring-and-spec.md`
- CREATE file: `$HOME/.claude/skills/serial-attention/references/video/review-and-verification.md`
- MODIFY: Nothing. No existing files will be changed.

## Installation Steps

### Step 1: Create skill directory

Run: `mkdir -p $HOME/.claude/skills/serial-attention`

### Step 2: Write SKILL.md

Write the following content to `$HOME/.claude/skills/serial-attention/SKILL.md`:

```
---
name: serial-attention
description: 面向人类窄带宽串行注意力的写作、构图、视频设计与审查规范。按载体与阶段路由到独立参考目录：docs/ 管技术文档、汇报、架构图与真实截图（自控速，结论前置、专业直白）；video/ 管数据视频、动效与口播脚本（时间强推，单焦点不单薄、变化停稳、单轴口播，明确区分构思写 Spec 与验收审查）。当用户要求撰写、重构、设计或审查技术文档、架构图、截图、视频脚本、分镜 Spec 或成片时使用。
compatibility: Works across coding and writing agents without external dependencies
metadata:
  version: 1.1.0
  author: mameikagou
  category: communication
---

# 串行注意力规范（serial-attention）

本 Skill 只做一件事：**替接收方决定「此刻只看哪一件事、按什么顺序看」**。

AI 可以并行扫描数万字且几乎零成本铺排细节，但人类的工作记忆一次只能稳住约 **4 个信息块**、高清视野只有伸直手臂看大拇指甲盖那么大。把网状、多层级的细节直接摊平交付，读者和观众会在「找重点」与「解码黑话」中耗尽注意力。

---

## 一、先按「载体 × 阶段」路由（只读对应文件，不混套规则）

文档和视频共享的只有上面那条底层原理，其余表达规则按载体完全分流。开始任务前先定好路由，**只加载当前任务对应的参考文件**：

| 任务类型 | 载体特征 | 构思 / 写作 / 写 Spec 时读 | 审查 / 验收时读 |
| :--- | :--- | :--- | :--- |
| **文档 / 汇报 / 方案 / 架构图 / 截图** | **自控速（Self-paced）**：可扫读、停顿、回看；结论前置，书面语专业直白 | `references/docs/writing-and-diagrams.md` | `references/docs/review-and-rubric.md` |
| **视频 / 动效 / 数据可视化 / 口播** | **时间强推（System-paced）**：每秒滚过无法回看；悬念或代价前置，画面单焦点不单薄 | `references/video/authoring-and-spec.md` | `references/video/review-and-verification.md` |

> 若单次任务同时包含创作与自检（例如先写方案再自查，或先写视频 Spec 再验收成片），只读所属载体目录下的两份文件，**不要把 `docs/` 的擦除测试与结论前置拿去砍视频脚本，也不要把 `video/` 的悬念节奏带进严肃技术文档**。

---

## 二、两条跨载体共享底线

无论走 `docs/` 还是 `video/`，以下两条始终生效：

1. **删减只能删重复与噪音，不能偷换作者论点**
   - 精简的目标是清理黑话、越层细节、重复表达与空话套话，不是把创作者刻意保留的逻辑台阶、对比铺垫和核心判断一刀切薄。
   - 如果审查或改稿时认为换一个论点更好，**保留原论点版，把新论点作为独立版本并列交付**，不擅自覆盖。
2. **事实与口径一致优先于一切表达技巧**
   - 图内数字、画面比例尺、动效终态必须与数据源及正文口径逐位一致；任何追求流畅、好看的排版或动画，都不得歪曲数据真相。

---

## 三、目录索引（按需加载）

- `references/docs/writing-and-diagrams.md`：文档语域校准（正反例）、六条语言红线与共享词表、五步串行写作、架构图 5 条硬标准、真实截图降噪 3 步与长文档重组对照。
- `references/docs/review-and-rubric.md`：文档与图表审查输出模板、7 项交付自检（仅对超过一页的正式文档启用，短回复不强套）、适用边界（专家速查 / API 手册 / 协议条款）。
- `references/video/authoring-and-spec.md`：构思与写 Spec 指南——选题前置拷问（观众凭什么在乎）、单焦点不单薄（一个主角 + 压暗参照 + 克制细节）、破稳态与防高频抖动（变化后停稳）、声音起伏与固定增益混音、口播单轴+生活体感台阶+动机藏选数、面向执行模型的数值级 Spec 拆细。
- `references/video/review-and-verification.md`：视频审查与验收指南——两条硬门槛（数据溯源与比例诚实 + 成片格式）、可测量客观检查（最长无结构变化间隔 / 停顿分布 / LRA）、断上下文整片盲审、防放水与防 Goodhart 教条护栏、典型翻车对照账本。

```

### Step 3: Download reference files

Run: `curl -fsSL "https://raw.githubusercontent.com/mameikagou/skill-forge/main/skills/serial-attention/references/docs/review-and-rubric.md" --create-dirs -o "$HOME/.claude/skills/serial-attention/references/docs/review-and-rubric.md"`

Run: `curl -fsSL "https://raw.githubusercontent.com/mameikagou/skill-forge/main/skills/serial-attention/references/docs/writing-and-diagrams.md" --create-dirs -o "$HOME/.claude/skills/serial-attention/references/docs/writing-and-diagrams.md"`

Run: `curl -fsSL "https://raw.githubusercontent.com/mameikagou/skill-forge/main/skills/serial-attention/references/video/authoring-and-spec.md" --create-dirs -o "$HOME/.claude/skills/serial-attention/references/video/authoring-and-spec.md"`

Run: `curl -fsSL "https://raw.githubusercontent.com/mameikagou/skill-forge/main/skills/serial-attention/references/video/review-and-verification.md" --create-dirs -o "$HOME/.claude/skills/serial-attention/references/video/review-and-verification.md"`


### Ensure skills directory is registered

Read `$HOME/.claude/settings.json`. Check if the `"skills"` array contains
a path that covers `$HOME/.claude/skills/`. If not, add `"$HOME/.claude/skills"`
to the array.

### Verify installation

Read `$HOME/.claude/skills/serial-attention/SKILL.md` and confirm:
- YAML frontmatter has valid `name` and `description` fields
- File content is not empty or corrupted

### Report to user

Tell the user:
"serial-attention installed successfully!
- Location: ~/.claude/skills/serial-attention/
- Trigger: 面向人类窄带宽串行注意力的写作、构图、视频设计与审查规范。按载体与阶段路由到独立参考目录：docs/ 管技术文档、汇报、架构图与真实截图（自控速，结论前置、专业直白）；video/ 管数据视频、动效与口播脚本（时间强推，单焦点不单薄、变化停
- To uninstall: delete the ~/.claude/skills/serial-attention/ directory"

## Rollback

If ANY step fails:
1. Delete the `$HOME/.claude/skills/serial-attention/` directory if it was created
2. Tell the user exactly which step failed and why
3. Do NOT leave partial installations behind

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
description: 写或审查给他人阅读的技术文档、汇报、方案、架构图、截图，以及数据视频分镜、口播稿与成片时使用；日常简短对话回复无需使用。
compatibility: Works across coding and writing agents without external dependencies
metadata:
  version: 1.2.0
  author: mameikagou
  category: communication
---

# 串行注意力规范（serial-attention）

本 Skill 只做一件事：**替接收方决定「此刻只看哪一件事、按什么顺序看」**。

AI 可以并行扫描数万字且几乎零成本铺排细节，但人类的工作记忆一次只能稳住约 **4 个信息块**、高清视野只有伸直手臂看大拇指甲盖那么大。把网状、多层级的细节直接摊平交付，读者和观众会在「找重点」与「解码黑话」中耗尽注意力。

> **触发边界**：本 Skill 用于正式文档、配图、视频脚本、分镜 Spec 与成片；日常简短对话回复不走本流程。

---

## 一、先按「载体 × 阶段」路由（只读对应文件，不混套规则）

文档和视频共享的只有上面那条底层原理，其余表达规则按载体完全分流。开始任务前先定好路由，**只加载当前任务对应的参考文件**：

| 任务类型 | 载体特征 | 构思 / 写作 / 写 Spec 时读 | 审查 / 验收时读 |
| :--- | :--- | :--- | :--- |
| **文档 / 汇报 / 方案 / 架构图 / 截图** | **自控速（Self-paced）**：可扫读、停顿、回看；结论前置，书面语专业直白 | `references/docs/writing-and-diagrams.md`（语域校准、语言红线、五步写作、架构图 5 条标准、截图降噪 3 步与重组对照） | `references/docs/review-and-rubric.md`（机械核对 vs 新会话盲读自检、审查模板与三类适用边界） |
| **视频 / 动效 / 数据可视化 / 口播** | **时间强推（System-paced）**：每秒滚过无法回看；悬念或代价前置，画面单焦点不单薄 | `references/video/authoring-and-spec.md`（选题拷问、单焦点与停稳节奏、封面与声音、单轴口播、词级锚点与 `data-src` Spec 拆细） | `references/video/review-and-verification.md`（数据与安全区硬门槛、客观扫描阈值、模型盲审 vs 真人试看、防 Goodhart 护栏与翻车账本） |

> 若单次任务同时包含创作与自检，只读所属载体目录下的两份文件。不要把 `docs/` 的擦除测试与结论前置拿去砍视频脚本，也不要把 `video/` 的悬念节奏带进严肃技术文档。

---

## 二、两条跨载体共享底线

无论走 `docs/` 还是 `video/`，以下两条始终生效：

1. **删减只能删重复与噪音，不能偷换作者论点**
   - 精简的目标是清理黑话、越层细节、重复表达与空话套话，不是把创作者刻意保留的逻辑台阶、对比铺垫和核心判断一刀切薄。
   - 如果审查或改稿时认为换一个论点更好，**保留原论点版，把新论点作为独立版本并列交付**，不擅自覆盖。
2. **事实与口径一致优先于一切表达技巧**
   - 图内数字、画面比例尺、动效终态与改写前后的量化指标必须与数据源逐位一致；任何追求流畅、好看的排版或动画，都不得编造或歪曲数据真相。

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
- Trigger: 写或审查给他人阅读的技术文档、汇报、方案、架构图、截图，以及数据视频分镜、口播稿与成片时使用；日常简短对话回复无需使用。
- To uninstall: delete the ~/.claude/skills/serial-attention/ directory"

## Rollback

If ANY step fails:
1. Delete the `$HOME/.claude/skills/serial-attention/` directory if it was created
2. Tell the user exactly which step failed and why
3. Do NOT leave partial installations behind

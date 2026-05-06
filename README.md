# blueprint

> 一个 Claude Code skill：把多步骤项目从"任务单"升级成"蓝图"，让 LLM 不再选择性跳步。
>
> A Claude Code skill that turns multi-step projects into **blueprint-driven** workflows — preventing the LLM from skipping steps or "optimizing" boundaries.

[English](#english) · [中文](#中文)

---

## 中文

### 核心洞察

给 AI 列 20+ 项任务单，AI 知道该怎么干，但实际做的时候会**选择性跳过它认为不重要的项**，自行收尾。

要规避这个问题，必须把任务写成"蓝图"：

- **9 段结构** — 每步明确 Phase / 依赖 / 耗时 / 设计依据 / 做什么 / 触达 / 验收 / 部署 / 回滚
- **机械验收** — 命令 + 期望输出对比，禁止"我觉得 OK"
- **触达清单** — 每步必须列出新增/改动/删除的文件，多/少一个即偏离
- **偏离判定** — 文档冲突 / 文档未涵盖 / 验收点错 / 成本超预估 / 外部接口变 → 立即停下问用户
- **单点回滚** — 每步独立可回滚

> 任务单留下大量判断空间给 AI；蓝图把判断空间封死，只剩执行空间。

### 三阶段工作流

skill 显式触发后启用：

| 阶段 | 主代理做什么 | 用户做什么 |
|---|---|---|
| **Stage 0** 输入采集 | 检查用户已提供 3 样输入 | 给：项目目标 / 设计文档 / 运行环境 |
| **Stage 1** 蓝图编写 | 拆 N 个 S## 分组到 M 个 Phase → 调 codex 审 → 提交汇报 | 看汇报 → 拍板 OK / 改 X / 砍 Y |
| **Stage 2** 拓扑执行 | 派 subagent 执行每个 S## → 亲跑验收 → codex 审 → 写进度 | 偏离时拍板 + 人工腿亲测 |
| **Stage 3** 完工 | 调 codex 终审 → 提交完工报告 | 最终签字 |

### 安装

```bash
# Linux / macOS / Git Bash
git clone git@github.com:123aliez/blueprint.git
cp -r blueprint/blueprint ~/.claude/skills/
```

```powershell
# Windows PowerShell
git clone git@github.com:123aliez/blueprint.git
Copy-Item -Recurse blueprint/blueprint $HOME/.claude/skills/
```

重启 Claude Code，新会话里说一句 `/blueprint` 或"按蓝图施工"即可触发。

### 触发后

Claude 会先要你提供：

1. **项目目标** — 一句话到一段话："我要做 X，部署到 Y，给 Z 用"
2. **设计文档** — 至少一份能描述清楚架构/功能/数据/接口的文档（蓝图每步的「设计依据」会引用它）
3. **运行环境** — 部署目标、入口（域名/SSH/容器/本地）、关键依赖与凭据获取方式

**设计文档不齐 → 蓝图退化成任务单**。这一关任一缺失主代理会停下问你。

提供完毕后，Claude 写蓝图、过 codex 审、让你拍板，开工后按 S## 一项一项跑，遇到偏离立即停下问你。

### 蓝图 vs 任务单

| 维度 | 任务单 | 蓝图 |
|---|---|---|
| 颗粒度 | 目标（"实现 X"） | 动作 + 机械验收 + 边界 |
| AI 判断空间 | 大 | 接近零 |
| 完成判定 | AI 自己宣布 | 机械命令输出对比 |
| 偏离处置 | 隐式吸收 | 显式停下问 |

完整 skill 内容见 [`blueprint/SKILL.md`](blueprint/SKILL.md)：9 段模板、Iron Rules、汇报/偏离/完工模板、与 codex/subagent 集成钩子。

---

## English

### The Insight

Give an LLM a 20+ item task list, and it knows what to do — but during execution it tends to **selectively skip steps it deems unimportant** and "wrap things up on its own".

The fix: write the work as a **blueprint** instead of a task list:

- **9-section structure per Step** — Phase / Dependencies / Estimate / Design source / What / Touched / Acceptance / Deploy / Rollback
- **Mechanical acceptance** — command + expected output match. No "I think it's OK".
- **Touched-file manifest** — every step lists exactly which files are added/modified/deleted. Extra or missing = deviation.
- **Deviation gates** — doc conflicts / gaps / wrong acceptance / cost > 2× estimate / external API drift → stop and ask the user.
- **Single-point rollback** — every step is independently reversible.

> Task lists leave large judgment space for the LLM. Blueprints seal off judgment space and leave only execution space.

### Three-Stage Workflow

When invoked, the skill enforces:

| Stage | Main agent | User |
|---|---|---|
| **Stage 0** Inputs | Verify the user has provided 3 inputs | Provide: goal / design docs / runtime env |
| **Stage 1** Draft | Split into S## across Phases → codex review → report | Review report → sign off OK / change / cut |
| **Stage 2** Execute | Dispatch subagent per S## → run acceptance → codex review → log progress | Adjudicate deviations + manual verification |
| **Stage 3** Delivery | codex final review → delivery report | Final sign-off |

### Install

```bash
# Linux / macOS / Git Bash
git clone git@github.com:123aliez/blueprint.git
cp -r blueprint/blueprint ~/.claude/skills/
```

```powershell
# Windows PowerShell
git clone git@github.com:123aliez/blueprint.git
Copy-Item -Recurse blueprint/blueprint $HOME/.claude/skills/
```

Restart Claude Code, then in any new session:

```
/blueprint
```

### After Invocation

Claude will first ask for:

1. **Project goal** — one sentence to one paragraph: "I want to build X, deploy to Y, for Z users"
2. **Design documents** — at least one document describing architecture / features / data / interfaces (each blueprint step's "Design source" will reference these)
3. **Runtime environment** — deploy target, entry point (domain/SSH/container/local), key deps, credential paths

**Without proper design documents the blueprint degrades to a task list.** The main agent will stop and ask if any of the 3 inputs is missing.

Once inputs are complete, Claude drafts the blueprint, routes through codex review, asks you to sign off, then executes step-by-step — stopping on any deviation.

### Blueprint vs Task List

| Dimension | Task List | Blueprint |
|---|---|---|
| Granularity | Goal ("implement X") | Action + mechanical acceptance + boundary |
| LLM judgment space | Large | Near zero |
| Completion verdict | LLM self-declares | Mechanical command output match |
| Deviation handling | Implicit absorption | Explicit stop-and-ask |

See [`blueprint/SKILL.md`](blueprint/SKILL.md) for the full skill body — 9-section template, Iron Rules, reporting templates (blueprint sign-off / deviation report / final delivery), and integration hooks for codex review and subagent dispatch.

---

## Repository Structure

```
blueprint/
├── LICENSE                MIT
├── README.md              this file
└── blueprint/
    └── SKILL.md           the skill itself (~250 lines)
```

## License

MIT

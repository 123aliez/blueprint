# building-by-blueprint

A Claude Code skill that turns multi-step projects into **blueprint-driven** workflows — preventing the LLM from skipping steps or "optimizing" boundaries.

## The Insight

Give an LLM a 20-item task list, and it knows what to do — but during execution it tends to selectively skip steps it deems unimportant and "wrap things up on its own". Write the work as a **blueprint** (9-section structure + mechanical acceptance + touched-file manifest + deviation gates + single-point rollback), and it has no judgment space — only execution space.

> 给 AI 列 20+ 项任务单，AI 知道该怎么干，但实际做的时候会选择性跳过它认为不重要的项。
> 写成"蓝图"之后，AI 才会一件事一件事做完。

## What It Enforces

When invoked via `/blueprint` or "按蓝图施工", the skill enforces:

- **Three stages**: Inputs → Draft & Approve → Execute by Topology → Final Review
- **9-section per Step (S##)**: Phase / Dependencies / Estimate / Design source / What / Touched / Acceptance / Deploy / Rollback
- **Iron Rules** (5) — touched-files manifest, mechanical acceptance, remote verification, deviation stop-and-ask, single-point rollback
- **Reporting templates** for blueprint sign-off, deviation reports, final delivery
- **Integration hooks** — codex review (`read-only` / `workspace-write`) and subagent dispatch points wired to user's global rules

## Install

```bash
# Linux / macOS / Git Bash
git clone git@github.com:123aliez/blueprint.git
cp -r blueprint/building-by-blueprint ~/.claude/skills/
```

```powershell
# Windows PowerShell
git clone git@github.com:123aliez/blueprint.git
Copy-Item -Recurse blueprint/building-by-blueprint $HOME/.claude/skills/
```

Restart Claude Code, then in any session:

```
/blueprint
```

Claude will ask for:
1. **Project goal** — one sentence to one paragraph
2. **Design documents** — architecture / features / schema / etc.
3. **Runtime environment** — where it deploys, entry points, key dependencies

Claude drafts the blueprint, routes through codex review (per your global rules), asks you to sign off, then executes step by step — stopping to ask whenever a deviation is detected.

## Why Blueprint, Not Task List

| Dimension | Task List | Blueprint |
|---|---|---|
| Granularity | Goal ("implement X") | Action + mechanical acceptance + boundary |
| LLM judgment space | Large | Near zero |
| Completion verdict | LLM self-declares | Mechanical command output match |
| Deviation handling | Implicit absorption | Explicit stop-and-ask |

See [`building-by-blueprint/SKILL.md`](building-by-blueprint/SKILL.md) for the full skill body, including the 9-section template, Iron Rules, reporting templates, and integration hooks.

## Files

- `building-by-blueprint/SKILL.md` — the skill itself

## License

MIT

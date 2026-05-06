---
name: building-by-blueprint
description: Use when the user explicitly invokes /blueprint, says "按蓝图施工" / "走蓝图模式" / "用蓝图规范", or otherwise explicitly requests blueprint-driven workflow to build a multi-step project from scratch. Do not self-trigger on tasks that merely look project-like — wait for explicit invocation.
---

# Building by Blueprint

## Overview

蓝图 vs 任务单的核心差别在**颗粒度**：

| 维度 | 任务单 | 蓝图 |
|---|---|---|
| 颗粒度 | 目标（"实现 X 功能"） | 动作 + 机械验收 + 边界 |
| AI 可决策空间 | 大（怎么做、做到哪、何时收） | 接近零 |
| 完成判定 | AI 自己宣布 | 机械命令输出对比 |
| 偏离处置 | 隐式吸收 | 显式停下问 |

**任务单留判断空间给 AI → AI 会"优化"（实际是抄近路 + 选择性跳过）。**
**蓝图把判断空间封死 → AI 只剩执行空间。**

本 skill 把蓝图施工法固化为可复用纪律。

## Activation Discipline

**Only run when invoked explicitly.** Do NOT self-trigger on tasks that merely look "project-like" — wait for the user to explicitly request blueprint mode.

显式触发以外的任何场景，按平常工作流走。

## The Three-Stage Workflow

```
Stage 0: User Inputs        ── 用户提供 3 样输入
   ↓
Stage 1: Draft Blueprint    ── 主代理写蓝图 → codex 审 → 用户拍板
   ↓
Stage 2: Execute by Topology── 按 S## 依赖拓扑跑，subagent 派发
   ↓
Stage 3: Final Review       ── codex 终审 + 用户签字
```

### Stage 0 — User Inputs（开工前必须把齐）

主代理在进入 Stage 1 前，必须确认用户已提供：

| 输入 | 说明 |
|---|---|
| **项目目标** | 一句话到一段话，描述"做什么、给谁用、部署到哪" |
| **设计文档** | ≥1 份描述清楚架构/功能/数据/接口的文档；蓝图每步的「设计依据」会引用它 |
| **运行环境** | 部署目标、入口（域名/SSH/容器/本地）、关键依赖与凭据获取方式 |

**设计文档不齐 → 蓝图退化成任务单。** 这一关任一缺失，主代理停下问用户，**不允许**自己脑补设计文档内容。

### Stage 1 — Draft Blueprint → codex Review → User Approval

主代理流程：

1. 读完用户三样输入
2. 按下文「9-Section Blueprint Structure」拆出 N 个 S##，分组到 M 个 Phase
3. 落到 `BUILD_PLAN.md`，建空壳 `BUILD_PROGRESS.md`
4. 调 codex review (`read-only`) — 详见用户全局 `CLAUDE.md` 「Claude-Codex 协作协议」第 3 条
5. 主代理消化 codex 建议，向用户提交「蓝图汇报」（模板见下文）
6. 用户拍板 OK / 改 X / 砍 Y → 锁蓝图 v1，进入 Stage 2

### Stage 2 — Execute by Topology（核心循环）

对每个依赖已满足的 S##：

1. 主代理派 subagent 执行（subagent 拿到该 S## 的 9 段全文 + 必要外部 context；不继承主会话历史）— 详见用户全局 `CLAUDE.md` 「开发偏好」第 6 条
2. subagent 返回结果（diff / 文件 / 命令输出）
3. 主代理在主环境**亲跑**该 S## 的「验收」段命令
4. 全 PASS → codex review (`read-only`) → 主代理消化采纳 → 写 `BUILD_PROGRESS.md` → 取下一个 S##
5. 验收 FAIL（首次）→ subagent 修复
6. 验收 FAIL（二次）→ 调 codex (`workspace-write`) 协作分析 — 详见全局「开发偏好」修 Bug 条款
7. 触达/验收/远端任一偏离 → 立即停下问用户（见 Iron Rules）

**拓扑可并行的 S##**（依赖图同层兄弟）→ 主代理在同一消息内并行派多个 subagent，全部回归后再统一进 codex review。

### Stage 3 — Final Review

所有 S## PASS + 进度文档全部落档 →
主代理调 codex 终审 (`read-only`) →
向用户提交完工报告（含 codex 终审摘要）→
用户最终签字 → skill 退出。

## The 9-Section Blueprint Structure

每个 S## 必须含以下 9 段，**缺一即偏离**：

```
### S## — 步骤名
**Phase**: P# · **依赖**: S##, S## · **耗时**: ?m
**设计依据**: 文档 §段落
**做什么**: 一两句话
**触达**: ➕新增 / ✏️改动 / ❌删除 的具体文件路径清单
**验收**:
  - T##.1: <命令> → 期望输出（必须机械可执行）
  - T##.2: ...
**部署/验证**: <具体远端/容器/构建命令>
**回滚**: <单点回滚动作>
```

**命名约定**：

| 标识 | 含义 |
|---|---|
| **S##** | Step 编号（蓝图最小执行单元），S01, S02, ..., S## |
| **P#** | Phase 编号（相关 Step 分组），P0, P1, ..., P# |
| **T##.N** | Test 编号（S## 下的第 N 条验收点） |

这套命名**与具体技术栈无关**，任何项目（前端/后端/爬虫/ML/自动化）都用这三个标识符。

## Iron Rules（5 条不可破）

| ID | 规则 | 违反即 |
|---|---|---|
| **IR-1** | 「触达」段 = 上传/编辑/删除清单。多/少一个文件即偏离 | 立即停下问用户 |
| **IR-2** | 「验收」每条必须机械可执行（命令 + 期望输出对比）。禁止 "我觉得 OK" / "应该没问题" | 立即停下 |
| **IR-3** | 远端验证强制。本地通过 ≠ 远端通过；涉及部署的 S## 必须 ssh/容器内实跑 | 立即停下 |
| **IR-4** | 任意以下情况均为偏离：文档冲突 / 文档未涵盖需自补 / 验收点本身写错 / 实际成本 > 预估 ×2 / 外部接口变更 | 立即停下 |
| **IR-5** | 每步独立单点回滚，全局回滚兜底；失败时按本步「回滚」段执行 | 不允许"将就跑下去" |

**违反任一 = 偏离 = 立即停下问用户**。不要"我看应该这样"绕过去。

## Reporting Templates

### 蓝图汇报（Stage 1 末，主代理 → 用户）

```
蓝图初稿完成：BUILD_PLAN.md（共 N 个 S##，分 M 个 Phase）

Phase 概览：
  P0  «阶段名»  ── S01..S0X
  P1  «阶段名»  ── S0X..S1X
  ...
  PM  «阶段名»  ── S##..S##

关键决策（从用户设计文档抽出来的判断点）：
  • «决策维度»：«选了什么 + 依据 + 备选»
  • ...

codex 审核意见：
  • [采纳] «意见» → «怎么落到蓝图»
  • [未采纳] «意见» → «反对理由»，记入风险笔记

风险笔记：
  • «开工后可能撞上的风险点»

请拍板：OK / 改 X / 砍 Y
```

### 偏离报告（Stage 2 中，主代理 → 用户）

```
[偏离] S## ：«偏离类型»

简述：«发生了什么»

请拍板：
  A) «方案 A + 影响范围»
  B) «方案 B + 影响范围»
  C) «你的方案»
```

偏离类型枚举：文档冲突 / 文档未涵盖 / 验收点错 / 成本超预估 / 外部接口变 / 其他

### 完工报告（Stage 3 末，主代理 → 用户）

```
项目完工：N/N S## 通过验收

Phase 完成情况：
  P0 ✅  P1 ✅  ...  PM ✅

codex 终审摘要：
  • «未发现关键风险 / 发现 X 个 P1 项目，已记入 P1 backlog»

进度文档：BUILD_PROGRESS.md 共 N 条记录，含 X 次蓝图修订

请最终签字。
```

## Integration with Global Rules

本 skill **不重复定义** codex 协作协议和 subagent 分工，所有钩子点指回用户全局 `~/.claude/CLAUDE.md`：

| 工作流节点 | codex sandbox | 指回全局规则 |
|---|---|---|
| Stage 1 蓝图编写完成 → codex 方案审 | `read-only` | 「Claude-Codex 协作协议」3 |
| Stage 2 每个 S## 通过验收 → codex 完成审 | `read-only` | 「Claude-Codex 协作协议」4 |
| Stage 2 Bug 首次失败 → 第二次必调 codex | `workspace-write` | 「开发偏好」修 Bug 条款 |
| Stage 3 整体完工 → codex 终审 | `read-only` | 「Claude-Codex 协作协议」4 |
| 任意 S## 派发执行 | — | 「开发偏好」第 6 条（subagent 执行） |
| 拓扑可并行的 S## | — | 「开发偏好」第 6 条（并行派发） |

主代理消化所有 codex 输出，**只向用户转述结论与需要决策的内容**，不直接贴 codex 原始输出。

## Progress Logging

`BUILD_PROGRESS.md` 必须包含：

```
# 项目名 — Build Progress

## 蓝图签字
- v1 锁定时间：YYYY-MM-DD HH:MM
- 后续修订：见「蓝图修订记录」段

## 进度
- [x] S01 «步骤名» — YYYY-MM-DD HH:MM — codex: «摘要»
- [x] S02 ...
- [ ] S03 ...

## 蓝图修订记录
- YYYY-MM-DD HH:MM | S## | «修订原因» | «修订内容» | «用户拍板时间»

## 风险笔记
- «开工后撞到但不阻塞主流程的风险，进 P1 backlog»
```

**每完成一步立即写入**。不允许批量回写、不允许"等会儿再补"。

## Red Flags — STOP and Ask

以下任一念头出现 → 你正在准备跳步：

- "这步可以跳过/合并/简化"
- "验收点是 nice-to-have"
- "本地通过了应该没问题"
- "我能自己判断这个偏离"
- "先做下一步，回头补这个"
- "触达段多/少这个文件没关系"
- "subagent 报告说做完了，验收命令不用再跑一遍"
- "codex 这条意见我直接采纳，不汇报给用户"
- "蓝图改一下不用问用户"

**全部都意味着：停下，向用户报告，等拍板。**

## Anti-Pattern: Loose Task List

❌ "实现 X 功能 → 实现 Y 功能 → 部署"
- 颗粒太粗，AI 会"优化"边界、跳验收、自由收尾

✅ "S## - 步骤名 - 触达 [文件清单] - 验收 [机械命令] - 部署 [远端命令] - 回滚 [单点动作]"
- 判断空间封死，只剩执行

**蓝图施工的本质：把 AI 的"自由判断空间"全部封死，把"执行空间"全部留出来。**

普通任务单 → AI 选择性跳过 + 自由收尾。
蓝图 → AI 一项一项做完，直到偏离才停。

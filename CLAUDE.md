# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repository is

A **Claude Code Skill** — not a software project. There is no build system, linter, or test suite; every file is a Markdown prompt or reference document. The skill implements a multi-agent market research workflow: given a research topic, an orchestrator dispatches specialized subagents through data collection → analysis → framework design → writing → fact-checking → quality review → delivery (local file + Feishu/Lark doc).

All prompt and report content is written in **Chinese**; keep edits in Chinese to match.

## Architecture

The skill is a prompt pipeline. Nothing here executes on its own — at runtime, Claude Code loads `SKILL.md` as the orchestrator, and the orchestrator reads agent files and injects them (plus accumulated context) into `Agent` tool calls.

- **`SKILL.md`** — the orchestrator. Defines Step 0–5 of the workflow, the exact prompt template used to launch each subagent, quality-gate thresholds, rework loops, and error handling. The YAML frontmatter `description` contains the trigger keywords (市场调研, 行业分析, 竞品分析, …) that cause Claude Code to auto-invoke the skill — keep it in sync when changing scope.
- **`agents/*.md`** — one prompt file per subagent role. Each has the same shape: 角色 (role), 输入 (inputs), 工作方法 (method), 输出格式 (output format template), 规则 (rules).
- **`references/`** — material injected into agent prompts: `report-structure.md` (standard 8-chapter report skeleton, injected into the writer prompt) and `methodology.md` (data sources, credibility tiers, estimation formulas).
- **`dist/market-research-full-workflow.skill`** — a zip archive of the skill for distribution. It is built manually and **is currently stale** (it contains only an older `SKILL.md` and `methodology.md`, not the agents). If asked to rebuild it, zip the source files under a top-level `market-research-full-workflow/` directory.

### The pipeline and its quality gates

```
Step 0  需求解析 (topic/industry/focus/depth/audience — defaults, don't over-ask)
Step 1a collector-industry + collector-competitor + collector-user   (parallel)
Step 1b analyzer-industry  + analyzer-competitor  + analyzer-user    (parallel)
Step 2  framework  →  Step 2b framework-reviewer   (fail → redo Step 2, max 1 round)
Step 3  writer
Step 4a fact-checker    (fail → redo Step 3, max 2 rounds)
Step 4b quality-reviewer (fail → redo Step 3, max 2 rounds)
Step 5  delivery: local file (~/Desktop/{date}_{topic}_市场调研报告_v01.md) + lark-doc skill
```

Data flow between stages is defined by the prompt templates in `SKILL.md`: each analyzer receives its own domain's **full** raw data plus a **500-character summary** of the other two domains (cross-reference without information silos). The framework-reviewer prompt extracts specific named sections from analyzer output (e.g. "核心分析结论", "竞争格局判断", "需求验证清单") — so those section headings in the analyzer output templates are load-bearing; don't rename them in `agents/analyzer-*.md` without updating `SKILL.md` Step 2b.

### The researcher-* agents

`agents/researcher-{industry,competitor,user}.md` are **not dispatched anywhere in the SKILL.md pipeline**. They are an older/standalone variant that combines collection with judgment (trend calls, credibility ratings) in a single pass. The pipeline replaced them with the stricter collector/analyzer split. Don't wire them into the workflow or "fix" collectors to match them.

## Key conventions

- **Strict role separation** is the core design principle: collectors only gather (no analysis, prediction, or summarization — their 规则 sections forbid judgment language like "说明", "预计", "综上"); analyzers only analyze (never search for new data); the fact-checker **must** search independently rather than trusting collector output; the orchestrator itself never researches or writes.
- **Every data point carries provenance**: value, source name, source type, year, URL. Missing data is marked "未找到", conflicting sources are all recorded without picking a winner.
- **Output length budgets** are stated per agent (e.g. collectors ≤ 2500 字, researchers ≤ 2000 字) because agent output is re-injected into downstream prompts — keep these when editing.
- **Depth levels** (`quick`/`standard`/`deep`) parameterize search rounds, source counts, and report length; they're defined in both `SKILL.md` Step 0 and each collector — change them in both places.
- **Gate thresholds** live only in `SKILL.md`: framework/quality pass at score ≥ 7/10; fact-check fails on any 🔴 wrong data, ≥ 3 ❌ contradictions, or reliability < 6/10. Rework is bounded (1 round for framework, 2 for writing) and after the cap the workflow proceeds with issues recorded, never stalls.
- **README.md mirrors SKILL.md** (workflow diagram, agent table, depth table, report structure). Update both when changing the pipeline.

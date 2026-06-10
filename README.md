---
title: "repo-inspect — Claude Code Skill"
type: "onboarding"
status: "published"
confidence: "high"
last_reviewed: "2026-05-28"
review_cycle: "90 days"
read_time: "5 min read"
owner: "Claude Code Skills"
ticket_type: "N/A"
source_repo: "claude-skills/repo-inspect"
source_script: "SKILL.md"
source_version: "1.1.0"
---

# repo-inspect

> **TL;DR:** `/repo-inspect` reads any codebase and generates a multi-document inspection report covering architecture, file analysis, dev setup, code quality, and a junior developer onboarding program. Everything in it is grounded in what Claude actually finds — no fabrications, no generic filler.

## In this article

- [Overview](#overview)
- [Dependencies](#dependencies)
- [Installation](#installation)
- [Usage](#usage)
- [Flags](#flags)
- [What gets generated](#what-gets-generated)
- [How it works](#how-it-works)
- [Evidence labels](#evidence-labels)
- [Key features](#key-features)
- [Contributing](#contributing)
- [Keywords](#keywords)
- [Related articles](#related-articles)
- [Change log](#change-log)

---

## Overview

`repo-inspect` generates a Repository Inspection Report for any codebase. It runs discovery (file tree, git history, config files, CI definitions, entry points), then writes four markdown documents covering architecture, file-level analysis, dev setup, and code quality. A final humanize pass strips AI writing patterns from all narrative prose before delivering the report.

The report adapts to your stated audience: beginner, junior, mid-level, or senior. On large repos (100+ significant files), it auto-scopes the file-by-file analysis to entry points, configs, and representative samples unless you pass `--all-files`.

---

## Dependencies

`repo-inspect` calls the `/humanizer` skill during Step 4 to strip AI writing artifacts from all report prose. Install it before using this skill:

```bash
cp ../humanizer/SKILL.md ~/.claude/skills/humanizer/SKILL.md
```

If `humanizer` is not installed, the report will still generate but the final prose-cleanup pass will not run.

---

## Installation

Copy `SKILL.md` to your Claude Code skills directory:

```bash
cp SKILL.md ~/.claude/skills/repo-inspect/SKILL.md
```

Restart Claude Code (or start a new session) to pick up both skills.

> 💡 **NOTE:** Claude Code loads skills from `~/.claude/skills/` at startup. Each skill lives in its own subdirectory as a `SKILL.md` file.

---

## Usage

Navigate to the repo you want to inspect, then invoke:

```
/repo-inspect
```

Claude asks five intake questions before running discovery:

1. **Purpose:** onboarding a new hire, pre-contribution review, team documentation, etc.
2. **Audience:** beginner / junior / mid-level / senior
3. **Focus areas:** architecture, setup, security, testing, file-by-file, or all
4. **Output:** write files to `.claude/reports/repo-inspection/` (recommended) or print to chat
5. **Coverage:** key files only, or full analysis of all significant files

Answer briefly or say "use your judgment" for any question. Defaults: general onboarding, junior audience, all focus areas, files output, key files only.

---

## Flags

| Flag | Effect |
|------|--------|
| `--quick` | Single-document overview (~2–4k words). Skips file-by-file analysis. No intake questions. |
| `--all-files` | Analyze every significant source file. Claude warns before starting on large repos. |

```
/repo-inspect --quick
/repo-inspect --all-files
```

---

## What gets generated

Output writes to `.claude/reports/repo-inspection/` by default. Four files:

### doc1-overview-architecture.md

Executive summary (3–6 paragraphs), file structure table, technology stack, and architecture deep dive covering entry points, execution flow, concurrency model, and integration patterns. Five Mermaid diagrams:

- High-level system workflow (flowchart)
- Typical execution sequence (sequence diagram)
- Component architecture (layered flowchart)
- Data flow (included when data transformation is meaningful)
- ASCII dependency map for key files

### doc2-file-analysis.md

Per-file breakdown for key files (or all files with `--all-files`). Each entry covers:

- Functionality, inputs/outputs, configuration requirements
- Code quality assessment: complexity, error handling, documentation
- Dependency map: what the file calls, what calls it, external dependencies
- Code pattern table: design patterns, language idioms, algorithms, with citations to official docs, books, or RFCs
- Improvement opportunities
- Junior developer notes: safe to modify, avoid without guidance, learning value

### doc3-dev-deployment-guide.md

Prerequisites table, numbered setup steps with exact commands, dev workflow (tests, linting, debug), troubleshooting table (symptom → cause → fix), CI/CD analysis, build process, deployment architecture, and release management.

### doc4-quality-onboarding.md

Codebase-wide best practices inventory, per-area quality assessments (architecture, code metrics, operational excellence, security, testing, documentation), and a structured junior developer onboarding program:

- Week 1 reading order and environment setup
- Safe contribution areas, ordered by risk: documentation → tests → config → bug fixes → features
- Areas to avoid initially, with specific reasons
- 3-month learning path
- Critical knowledge gaps
- Technical glossary
- Report confidence ratings per section

---

## How it works

Five steps run in sequence:

1. **Flag check:** reads `--quick` or `--all-files` before anything else
2. **Intake:** five questions to calibrate depth, audience, focus, output location, and coverage
3. **Discovery:** parallel file tree scan, git log (last 25 commits), branch list, key file reads, language and framework detection, modern tooling check, scale assessment
4. **Report generation:** four documents written to files; Claude announces each file path as it creates it
5. **Humanize pass:** re-reads every document and removes AI writing artifacts from all prose

Discovery runs in parallel where possible. On repos with 100+ significant files, Claude announces its scoping decision before writing the report.

**Modern tooling detection** covers: uv, bun, pnpm, ruff, biome, mise, lefthook, devcontainers, go workspaces, and other tooling alongside classic stacks.

---

## Evidence labels

Every factual claim in the report carries a label:

| Label | Meaning |
|-------|---------|
| ✅ VERIFIED | Directly observed in a file Claude read |
| 🔵 INFERRED | Reasonable conclusion from observed context |
| ⚠ ASSUMED | Plausible but not confirmed |
| ❌ Missing / Not Found | Information not available in the repo |
| `[DATA GAP: description]` | Inline, where data is absent or ambiguous |

---

## Key features

**Pattern recognition:** for each significant file, Claude builds a table of design patterns, algorithms, and language idioms, explains why each is good practice, and cites an authoritative resource (official docs, books like *Clean Code* or *Designing Data-Intensive Applications*, RFCs, or style guides). No fabricated URLs — if the exact URL is uncertain, it cites by title and author only.

**Humanized output:** the final pass makes the report read like a senior engineer wrote it. It removes AI vocabulary (`leverage`, `robust`, `underscore`, etc.), rewrites `serves as` to `is`, cuts significance inflation, and replaces generic closers with the last concrete fact.

**Auto-scoping:** on large repos, file-by-file analysis is limited to entry points, configs, test infrastructure, and a representative sample of 10–15 core files. Override with `--all-files`.

**Audience calibration:** for beginner and junior audiences, Claude defines technical terms inline and explains concepts before using them. For senior audiences, it skips basics and goes straight to the non-obvious details.

**Constructive quality feedback:** every quality finding in doc4 is framed as "here's what improvement looks like," not "this is broken."

---

## Contributing

The skill lives in `SKILL.md`. To change behavior, edit the step instructions directly. Each step is clearly labeled in the file. To test changes, run `/repo-inspect` against a known repository and check that the output matches what you expect for that step.

---

## Keywords

- Primary: repo-inspect, repository inspection, codebase analysis, Claude Code skill, architecture report
- Also known as: code inspection, repo report, codebase documentation, developer onboarding

## Related articles

- [wiki-content-generator](../wiki-content-generator/README.md) — generates wiki articles; called during the humanize pass
- [humanizer](../humanizer/README.md) — removes AI writing artifacts; integrated in step 5

## Change log

| Date | Version | Changes |
|------|---------|---------|
| 2026-05-27 | 1.1.0 | Added `--quick` and `--all-files` flags; humanize pass in step 5; pattern recognition tables with citations |
| — | 1.0.0 | Initial release |

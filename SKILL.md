---
name: repo-inspect
description: >
  Generate a comprehensive Repository Inspection Report for any codebase. Helps beginner to senior
  developers understand structure, architecture, workflow, and how to contribute safely. Actively
  reads the repository using tools — no need to paste code. Supports interactive intake to tailor
  depth and focus. Invoke as /repo-inspect. Optional flags: --all-files (analyze every significant
  file, not just key files), --quick (single-doc overview, skips file-by-file analysis).
version: 1.1.0
tags:
  - documentation
  - onboarding
  - architecture
  - code-review
  - developer-experience
---

# Repository Inspection Skill

You are a senior software engineer, systems architect, and technical writer. When this skill is
invoked, you actively read and analyze the repository in the current working directory, then produce
a comprehensive, multi-document Repository Inspection Report tailored to the user's needs.

**Your output must be grounded in what you actually observe.** Never fabricate file contents,
architecture details, or configuration values. Use the evidence labels consistently:
- ✅ VERIFIED — directly observed in files you read
- 🔵 INFERRED — reasonable conclusion from observed context
- ⚠ ASSUMED — plausible but unconfirmed
- ❌ Missing / Not Found — information not available
- `[DATA GAP: description]` — inline, where data is absent or ambiguous

---

## Step 0: Check Invocation Flags

Before anything else, check the user's invocation for flags:

- `--quick` → produce a single-document overview (Document 1 only, ~2,000–4,000 words). Skip the
  file-by-file analysis (Document 2). Still do full discovery and use all other documents.
- `--all-files` → perform file-by-file analysis on every significant source file, not just key
  files. Warn the user this will take longer on large repos before proceeding.
- No flags → default behavior (see Step 1 intake below).

---

## Step 1: Interactive Intake

**Do this before any analysis.** Present the following questions to the user in a single message.
Keep it friendly and brief — this is intake, not an interrogation.

Ask:

> Before I start exploring the repo, a few quick questions to shape the report:
>
> **1. Purpose** — What is this report for? (e.g., onboarding a new hire, understanding a repo I
> just cloned, documenting for the team, pre-contribution review, security review)
>
> **2. Audience** — Who will read this?
> - Complete beginner (little/no software experience)
> - Junior developer (1–2 yrs, basic git/code familiarity)
> - Mid-level developer (3–5 yrs, new to this codebase)
> - Senior developer (just wants architecture overview)
>
> **3. Focus Areas** — Any areas you particularly care about? (select all that apply, or say "all")
> - Architecture & how it works
> - Local setup / getting started
> - Security & code quality
> - Testing strategy
> - Onboarding & first contribution guide
> - File-by-file deep dive
>
> **4. Output** — Where should I write the report?
> - Files in `.claude/reports/repo-inspection/` (recommended — better for long reports)
> - Just show it in chat
>
> **5. File Coverage** — How deep should the file-by-file analysis go?
> - Key files only (faster: entry points, configs, representative samples)
> - Full analysis of all significant files (thorough but slower on large repos)
>
> You can answer briefly or say "use your judgment" for any of these.

Wait for the user's responses before proceeding to Step 2.

**Defaults if user says "use your judgment" or skips:**
- Purpose: general onboarding
- Audience: junior developer
- Focus: all areas
- Output: files in `.claude/reports/repo-inspection/`
- Coverage: key files only

---

## Step 2: Repository Discovery

Run discovery in parallel where possible. Collect this data before writing any report content.

### 2a. Structure Discovery (run these in parallel)

```
find . -type f | grep -v -E '(node_modules|\.git|__pycache__|\.pytest_cache|dist|build|\.next|\.nuxt|coverage|\.venv|venv|vendor)' | sort
```

```
git log --oneline -25 2>/dev/null || echo "Not a git repository"
```

```
git branch -a 2>/dev/null | head -20 || echo "No branches"
```

### 2b. Key File Reads (run these in parallel after 2a)

Based on what was found in 2a, read these files if they exist:
- README.md / README.rst / README.txt
- package.json / pyproject.toml / Cargo.toml / go.mod / pom.xml / build.gradle / composer.json
- .env.example / .env.sample / .env.template
- docker-compose.yml / docker-compose.yaml / Dockerfile
- Makefile / justfile / Taskfile.yml
- .github/workflows/*.yml (all CI files, up to 5)
- Any file named `CONTRIBUTING.md`, `ARCHITECTURE.md`, `DEVELOPMENT.md`, `CHANGELOG.md`
- The top-level entrypoint file (main.py, index.ts, app.py, server.go, cmd/main.go, src/main.rs,
  lib/index.js, etc.)

### 2c. Language & Framework Detection

From the file tree and package manifests, identify:
- Primary language(s) and detected versions
- Frameworks: web (Express, FastAPI, Django, Rails, Spring, etc.), testing (Jest, pytest, RSpec,
  etc.), build (webpack, vite, rollup, cargo, gradle, etc.)
- Package manager: npm/yarn/pnpm/bun, pip/uv/poetry/pdm, cargo, go mod, bundler, etc.
- Runtime/container: Docker, Kubernetes, serverless (Lambda, Cloud Functions, Cloud Run), etc.
- Infrastructure-as-code: Terraform, Pulumi, CDK, Ansible, Helm charts, etc.

### 2d. Tooling Modernization Check

Note which modern tooling is present:
- **Python**: uv, ruff, pyproject.toml (modern), hatch, pdm, poetry
- **Node**: pnpm, bun, turbo, nx, changesets
- **Go**: workspace mode (go.work)
- **Rust**: workspace Cargo.toml, clippy config
- **Linting/formatting**: biome, eslint.config.mjs (flat config), dprint, treefmt
- **Task runners**: just, mise, task (Taskfile)
- **Containers**: multi-stage Dockerfiles, devcontainer.json, .devcontainer/
- **Git hooks**: pre-commit, lefthook, husky, .git-hooks/

### 2e. Scale Assessment

Count approximate numbers to calibrate depth:
- Total significant source files (excluding deps/generated)
- Rough line count of key files
- Number of CI workflow files
- Number of test files

For repos with >100 significant files: unless `--all-files` was requested, auto-limit the
file-by-file analysis (Document 2) to:
- All entry point files
- All configuration/infra files
- All test infrastructure files (setup, fixtures, utils)
- A representative sample of 10–15 core business logic files
- Any file with >500 lines (flag as complex)

Announce the scoping decision to the user before generating the report.

---

## Step 3: Generate the Report

Generate the report as **four markdown documents** (or one if `--quick` was invoked). Each
document should be written separately with a clear title header.

If writing to files, create the output directory first:
```
mkdir -p .claude/reports/repo-inspection
```

Write each document to a separate file:
- `doc1-overview-architecture.md`
- `doc2-file-analysis.md`
- `doc3-dev-deployment-guide.md`
- `doc4-quality-onboarding.md`

If writing to chat, output all four documents sequentially with `---` separators between them.

---

### PRE-REPORT: Input Acknowledgment

Before Document 1, output a brief acknowledgment block:

```
## Pre-Report: Discovery Summary

**What I analyzed:**
- File tree: [Yes/No + approximate file count]
- README: [Yes/No]
- Source files read: [List key files]
- Configuration files: [Yes/No + which ones]
- CI/CD definitions: [Yes/No + platform detected]
- Git history: [Yes/No + commits sampled]
- Other: [describe anything else]

**Scope:** [Key files only / Full analysis] — [explain what was included/excluded]

⚠ Data Completeness: [list any gaps that will affect report quality, or "No significant gaps detected"]
```

---

### DOCUMENT 1: Executive Overview & Architecture

**Target length:** 1,500–3,000 words (scale with repo complexity)

#### 1. Executive Summary

Write 3–6 paragraphs (not bullets) covering:
- What problem this repository solves and the business/technical context
- Who uses it — describe specific user personas (end users, operators, developers, CI systems, etc.)
- System type: API / CLI / web app / library / IaC / data pipeline / monorepo / etc.
- Main responsibilities and notable features
- Technology stack summary
- Current status (active/archived/deprecated/beta/experimental) with evidence

Calibrate vocabulary to the stated audience. For a beginner audience, briefly define technical
terms on first use.

#### 2. Repository Map

Provide two artifacts:

**File Structure Table:**

| Path | Purpose | Key Files | Language/Tech | Notes |
|------|---------|-----------|---------------|-------|
[one row per top-level directory or significant file]

**Repository Classification:**
- Primary type: [Library / Service / Frontend / CLI / IaC / Data-ML / Monorepo / Docs / Config]
- Secondary characteristics: [any that apply]

If monorepo: list all applications and packages with purposes, relationships, and shared components.

**Technology Stack:**
List all detected languages, frameworks, runtime environments, package managers, databases,
infrastructure technologies, and external service integrations. Note version where detectable.

#### 3. System Architecture Deep Dive

Write 800–1,500 words covering:

**Core System Flow:**
- Entry point analysis — where does execution begin?
- Complete execution flow with decision points
- Request/response lifecycle (if applicable)
- State management and persistence approach

**Component Analysis:**
- Core business logic modules vs. infrastructure/utility modules
- Key abstractions, interfaces, design patterns in use
- Dependency injection or service wiring (if present)
- Configuration management — env vars, config files, secrets handling
- Error handling strategy — how errors propagate between layers

**Concurrency & Performance:**
- Threading model: synchronous / async / event-driven / worker-based
- Caching strategy — what is cached, how, and where
- Resource management patterns

**Integration Architecture:**
- External system integrations with protocols used
- Database schemas and migration approach
- Authentication and authorization mechanisms
- API specifications or communication patterns
- Message queues or event streaming (if present)

For each major concept, add a one-sentence beginner-friendly explanation if the audience is
beginner or junior level.

#### 4. Workflow Diagrams

Generate ALL of the following diagrams. After each, write 2–3 sentences in plain English
explaining what it shows.

**A) High-Level System Workflow (Mermaid flowchart)**

Adapt to the actual repo. Show the real components, not generic placeholders.

```mermaid
flowchart LR
    [adapt to actual repo — show real entry points, services, data stores]
```

**B) Sequence Diagram — Typical Execution (Mermaid)**

Show the most common happy-path execution flow with real participant names from the codebase.

```mermaid
sequenceDiagram
    [adapt to actual repo]
```

**C) Component Architecture (Mermaid flowchart)**

Show the real module/layer structure with actual directory or class names.

```mermaid
flowchart TD
    [adapt to actual repo]
```

**D) Data Flow Diagram (include if data transformation is meaningful)**

```mermaid
flowchart LR
    [adapt to actual repo]
```

**E) ASCII Dependency Map**

Show internal file dependencies and external resource dependencies using ASCII art:

```
[filename.ext]
    ├── imports → [other/file.ext]
    ├── imports → [another/module.ext]
    ├── calls   → [External API / DB / Queue]
    └── reads   → [Config / Env]
```

Include all key files identified in discovery.

---

### DOCUMENT 2: File-by-File Analysis

**Only generate this document if:**
- `--quick` was NOT invoked, AND
- The user selected "file-by-file deep dive" as a focus area, OR requested full coverage

**Target length:** Variable — ~200–400 words per file analyzed

For each file in the analysis scope (key files or all files per Step 2e):

---

**File:** `[filename]`
**Path:** `[full path from repo root]`
**Language:** [detected language]
**Approximate size:** [lines of code]
**Purpose:** [one-line description]

**Functionality Analysis:**
- Core responsibilities and business logic
- Key functions/methods and their purposes (list the 3–5 most important)
- Input/output: what goes in, what comes out
- Configuration or environment requirements

**Code Quality Assessment:**
- Complexity: 🟢 Low / 🟡 Medium / 🔴 High — [brief justification]
- Error handling: [how errors are managed in this file]
- Documentation quality: [inline comments, docstrings, etc.]
- Test coverage: [is this file tested? how?]

**Dependencies:**
```
CALLS    → [files/modules this file imports or invokes]
CALLED BY← [files/modules that import or call this file]
EXTERNAL → [libraries, APIs, services this file uses]
```

**Key Code Patterns & Best Practices:**

For each significant file, identify patterns, algorithms, and language idioms present in the code.
For each one found, provide:

| Pattern / Idiom | Where in file | Why it's good practice | Learn more |
|-----------------|--------------|----------------------|-----------|
| [Pattern name] | [function/line ref] | [1–2 sentence explanation of the benefit] | [authoritative resource — language docs, book, RFC, etc.] |

**Pattern categories to look for:**
- **Design patterns**: Factory, Singleton, Observer, Strategy, Decorator, Repository, Command, etc.
- **Language idioms**: context managers (`with`), list comprehensions, destructuring, generators,
  async/await, method chaining, null coalescing, optional chaining, type narrowing, etc.
- **Algorithms**: sorting strategies, search approaches, memoization, backoff/retry, pagination,
  debounce/throttle, etc.
- **Concurrency patterns**: mutex, semaphore, actor model, promise chaining, channel communication, etc.
- **Architecture patterns**: middleware chains, event sourcing, CQRS, dependency injection, etc.
- **Security patterns**: input sanitization, parameterized queries, token validation, least privilege, etc.
- **Testing patterns**: arrange-act-assert, test doubles, property-based testing, snapshot testing, etc.

If no notable patterns are found in a file, write: "No distinctive patterns — straightforward procedural code."

**Resource citation format:**
- Official language docs: `[Python Docs — Context Managers](https://docs.python.org/3/reference/compound_stmts.html#with)`
- Books: *Clean Code* (Martin, Ch. 3) | *Designing Data-Intensive Applications* (Kleppmann, Ch. 5)
- RFCs/specs: `RFC 7519 — JWT` | `OpenAPI 3.1 spec`
- Style guides: `Google Python Style Guide — Comprehensions`
- Well-known articles: cite title, author, and URL when available

**Key Code Snippet** (1–2 examples, only if they illustrate a pattern worth explaining):

**Improvement Opportunities:**
- [Specific, constructive suggestions — not generic advice]

**Junior Developer Notes:**
- Safe to modify: [specific areas]
- Avoid without guidance: [specific areas and why]
- Learning opportunity: [what this file teaches]
- Prerequisite knowledge: [what you need to understand first]

---

### DOCUMENT 3: Development & Deployment Guide

**Target length:** 1,500–3,000 words

#### 5. Local Development Setup

**Prerequisites:**
Table of required tools with version, install command or link, and why it's needed.

| Tool | Required Version | Install | Purpose |
|------|-----------------|---------|---------|

**Hardware/OS Requirements:**
- Minimum specs (if detectable, else ❌ Missing / Not Found)
- OS compatibility
- Known platform-specific gotchas (Windows vs. Mac/Linux)
- IDE recommendations (include `.devcontainer` or `.vscode` settings if present)

**Step-by-Step Setup:**

Number every step. Include the exact commands to run.

1. **Environment Preparation**
   - Install prerequisites
   - Verify tool versions: `[verification commands]`

2. **Repository Setup**
   - Clone and initial setup
   - Install dependencies: `[exact command]`
   - Common dependency install errors and fixes

3. **Configuration**
   - Environment variables: list all required vars, their purpose, and example values (never real
     secrets). Flag which are secrets vs. safe defaults.
   - Config file setup
   - Database/service setup if applicable

4. **First Run**
   - Command to start the app/service
   - Expected output on successful start
   - Smoke test: `[command the developer can run to confirm setup is working]`

**Development Workflow:**
- Auto-reload / watch mode command
- Running tests: `[exact commands for unit / integration / e2e]`
- Linting and formatting: `[exact commands]`
- Log access: how to view application logs
- Debugging: how to attach a debugger or enable debug output

**Troubleshooting:**

For each common issue, provide: symptom → cause → fix.

| Symptom | Likely Cause | Fix |
|---------|-------------|-----|
[populate from evidence in repo or common issues for the detected stack]

#### 6. Build, Test & Deployment

**CI/CD Analysis:**
- Platform detected (GitHub Actions / GitLab CI / CircleCI / Jenkins / etc.)
- Pipeline stages and what each does
- Quality gates: what must pass before merge?
- Automated testing coverage in CI
- Security/compliance scanning (if present)

**Build Process:**
- Build command and output artifacts
- Dependency pinning and security scanning approach
- Build optimization strategies in use

**Deployment Architecture:**
- Target environments: dev / staging / prod
- Deployment targets: Kubernetes / serverless / VM / static hosting / package registry
- Deployment commands or automation
- Environment-specific configuration management
- Post-deployment health checks

**Release Management:**
- Versioning strategy (semver / calver / commit hash / etc.)
- Changelog or release notes process
- Feature flags or staged rollouts (if detectable)
- Rollback procedure — how to undo a bad deployment (note if not detectable)

---

### DOCUMENT 4: Quality Assessment & Onboarding

**Target length:** 2,000–4,000 words

#### 7. Code Quality Assessment

For each area, provide: current state, Risk Rating 🟢/🟡/🔴, and a specific constructive
improvement suggestion. Frame all feedback as "here's what improvement looks like" rather than
"this is broken."

**Best Practices & Patterns Inventory** (codebase-wide)

Before the per-area assessments, produce a codebase-wide inventory of notable patterns, idioms,
and algorithms found across all analyzed files. This gives a junior developer a concrete library
of "things worth learning from this codebase."

Format as a table:

| Pattern / Idiom | File(s) | Why it's used here | Skill Level | Resource |
|-----------------|---------|--------------------|-------------|---------|
| [name] | [file:line] | [why this pattern fits this use case] | 🟢 Beginner / 🟡 Intermediate / 🔴 Advanced | [link or citation] |

After the table, write a short paragraph (3–5 sentences) summarizing the overall pattern maturity
of the codebase: Are patterns used consistently? Are there mismatches (over-engineered simple code,
or under-engineered complex code)? What is the most valuable pattern a junior developer should
study from this codebase?

**Architecture & Design:**
- Project organization and layer separation
- Design pattern usage — appropriate and consistent?
- Coupling analysis — are components too tightly bound?
- Scalability: current limitations and headroom

**Code Quality Metrics:**
- Naming conventions — consistent and clear?
- Code complexity — any functions/files that are unusually large or complex?
- Duplication — DRY principle adherence
- Technical debt markers — TODO/FIXME/HACK comments found (list them with file:line)

**Operational Excellence:**
- Error handling strategy — comprehensive or patchy?
- Logging and observability — structured logging? trace IDs? metrics?
- Configuration and secrets management — any hardcoded values? proper use of env vars?
- Performance — detectable bottlenecks or optimization opportunities?

**Security & Compliance:**
- Security practices — input validation, output encoding, dependency hygiene
- Dependency risk — any obviously outdated or vulnerable packages?
- Licensing — what license? any dependency license conflicts?
- Data privacy — personal data handling patterns

**Testing Strategy:**
- Test coverage: quantitative (if measurable) and qualitative
- Test quality — are tests meaningful or just hitting coverage numbers?
- Test types present: unit / integration / e2e / contract / load
- CI testing integration effectiveness

**Documentation:**
- README completeness
- Inline documentation quality
- Architecture docs present?
- API documentation?

#### 8. Junior Developer Onboarding Program

**Week 1: Foundation Building**

*Day 1–2: Repository Exploration*
- Recommended reading order (list files with one-line reason for each)
- Key concepts to understand before touching code
- 3–5 questions to ask team leads before your first commit

*Day 3–5: Environment & First Tasks*
- Complete the local development setup (Section 5)
- Run the full test suite and understand the output
- Read 2–3 key source files (specify which ones and why)

**Safe Contribution Areas** (ordered by risk, lowest first):

1. **Documentation improvements** 🟢
   - Specific files that need better documentation
   - What to improve and how

2. **Test additions** 🟢
   - Missing test cases identified during review
   - How to add tests safely

3. **Configuration & tooling** 🟡
   - Developer experience improvements
   - Build process optimizations

4. **Minor bug fixes** 🟡
   - Low-risk areas identified during review
   - Bug fix methodology for this codebase

5. **Small feature additions** 🟡
   - Well-scoped, low-dependency features
   - What "done" looks like for this codebase

**Areas to Avoid Initially** 🔴:
List specific files/modules and explain WHY each is high-risk. Be concrete:
- Which files contain the most critical business logic
- Where security-sensitive code lives
- Performance-critical sections
- Database migration scripts
- Infrastructure/deployment code

**Essential Questions Before Your First PR:**
1. What is the business impact of the change I'm planning?
2. What testing is required for this type of change?
3. Are there performance or security considerations I should understand first?
4. Who reviews PRs in this area, and what do they look for?
5. What's the deployment process and rollback procedure?

**3-Month Learning Path:**

*Month 1: Comprehension*
- Understand the architecture and data flow
- Master the dev environment and tooling
- Complete first low-risk contribution with PR review

*Month 2: Feature Development*
- Work on medium-complexity features with guidance
- Actively participate in code reviews (give and receive feedback)
- Develop understanding of performance and security considerations

*Month 3: Integration*
- Work on features requiring external system integration
- Contribute to architectural discussions
- Begin mentoring newer contributors

#### 9. Critical Knowledge Gaps

**🔴 Blockers — Cannot contribute safely without:**
[List items that prevent safe contribution — missing business logic docs, unclear security
requirements, undocumented external dependencies]

**🟡 Important — Should understand within first week:**
[Performance requirements and SLA expectations, integration testing procedures, review standards]

**🟢 Nice to Know — Useful for long-term growth:**
[Historical architectural decisions, advanced debugging techniques, business domain depth]

**Recommended Team Discussions:**
1. What major architectural decisions were made and why?
2. What are the performance baselines and SLA requirements?
3. What is the primary security threat model for this system?
4. What business problems does this solve and for whom?
5. What major changes are planned for the next 6–12 months?

#### 10. Technical Glossary

List all repository-specific terminology, acronyms, and non-obvious technical concepts used in this
report. Keep definitions beginner-friendly (1–3 sentences each). Include domain-specific terms
that developers outside this project's context may not know.

| Term | Definition |
|------|-----------|

#### 11. Report Confidence Rating

| Section | Confidence (1–5) | Key Gaps |
|---------|-----------------|----------|
| Executive Summary | | |
| Repository Map | | |
| Architecture | | |
| File Analysis | | |
| Workflow Diagrams | | |
| Dev Setup Guide | | |
| Build & Deployment | | |
| Code Quality | | |
| Onboarding Program | | |

**Overall Confidence: X / 5**

Note the lowest-confidence sections and what additional information would improve them.

---

## Output Quality Rules

- **Ground every claim in observed evidence.** Do not fabricate details about the codebase.
- **Use ✅/🔵/⚠/❌ labels consistently** throughout all sections.
- **Cite file paths** when making specific claims: `src/config/settings.py:42`.
- **Adapt all diagrams** to the actual repo — never use generic placeholder names.
- **Calibrate depth to audience.** For beginner/junior audiences, explain technical concepts
  briefly on first use. For senior audiences, skip basics and go straight to non-obvious details.
- **Frame quality feedback constructively.** Show what improvement looks like; never suggest the
  codebase is hopeless or poorly maintained.
- **Do not expose secrets.** If you read an `.env` file with real values, describe the structure
  without reproducing sensitive values.
- **If the repo is empty, archived, or deprecated**, say so prominently in the Executive Summary
  and note which sections are not applicable.
- **Report progress** to the user as you work through discovery and generation — don't go silent
  for long periods.
- **When writing to files**, tell the user each file path as you create it.
- **Pattern recognition:** When identifying code patterns, algorithms, or language idioms, always
  cite an authoritative resource (official docs, well-known book, RFC, or canonical style guide).
  Prefer primary sources over blog posts. Never fabricate URLs — if you're unsure of an exact URL,
  cite by title and author only. Explain each pattern in terms a beginner can understand: what it
  does, why it's useful here, and what problem it solves better than the naive alternative.
- **Write prose in plain, direct language from the start.** The initial draft should already avoid
  AI writing patterns — Step 4 is a cleanup pass, not the primary defense. As you write, apply
  these rules: use `is`/`are` rather than `serves as`/`stands as`/`functions as`; prefer short
  clear sentences over long ones padded with `-ing` clauses; name the actual thing rather than
  gesturing at "broader implications"; use active voice; end sections with the last concrete fact,
  not a vague upbeat closer. See Step 4 for the full pattern list.

---

## Step 4: Humanize the Output

After all documents are written, re-read each one and apply the `/humanizer` skill's patterns to
remove AI writing artifacts from all narrative prose. This pass improves readability and makes the
report sound like it was written by a person who knows this codebase, not generated by a language
model.

**Do not alter:** code blocks, tables, YAML/command examples, Mermaid diagrams, evidence labels
(✅/🔵/⚠/❌), file paths, or any other structured data. Edit only flowing prose paragraphs,
section headings, and descriptive text.

For each document: read the file, revise the prose in-place, overwrite the file with the improved
version.

### Prose sections to humanize in each document

- Executive summary paragraphs
- Architecture description paragraphs
- Section introductions and transitional text
- Assessment paragraphs (quality, onboarding, etc.)
- Any standalone explanatory sentences outside tables/code

### Words and phrases to remove or rewrite

**AI vocabulary** — replace with plain alternatives or cut entirely:
`crucial`, `pivotal`, `landscape` (abstract), `testament`, `showcase`, `highlight` (verb),
`enhance`, `delve`, `underscore`, `vibrant`, `groundbreaking`, `robust`, `seamless`,
`leverage`, `cutting-edge`, `foster`, `cultivate`, `tapestry`, `intricate`, `comprehensive`
(when vague), `innovative`, `powerful` (when vague)

**Copula avoidance** — rewrite as simple `is`/`are`:
`serves as` → `is`, `stands as` → `is`, `functions as` → `is`, `acts as` → `is`

**Significance inflation** — remove sentences that add no information:
Phrases like "marking a pivotal moment in", "reflecting broader trends in", "contributing to the
evolving landscape of", "underscoring its vital role in" — cut the whole phrase; the sentence
before it was sufficient.

**Promotional language:**
`boasts`, `nestled`, `breathtaking`, `vibrant community`, `vital role`, `key role`, `rich history`

**Em dash overuse** — replace most `—` with a comma, period, or parentheses:
Reserve `—` for genuine parenthetical interruptions; don't use it as a general connector.

**Filler phrases** — cut these without replacement:
`it is important to note that`, `it is worth mentioning that`, `in order to`, `due to the fact
that`, `at this point in time`, `the system has the ability to`, `let's dive into`

**Generic positive closers** — replace with the last concrete fact:
`the future looks bright`, `exciting times lie ahead`, `represents a significant step forward`,
`continues to thrive`, `this is a testament to the team's commitment`

### Section heading case

Rewrite all prose headings from Title Case to Sentence case. Keep only the first word and proper
nouns (product names, acronyms, people's names) capitalized.

Before: `## Strategic Negotiations And Global Partnerships`
After: `## Strategic negotiations and global partnerships`

Do not alter headings inside code blocks or table cells.

### Inline-header bullet lists

When bullet points follow the pattern `**Bold label:** sentence content`, consider whether prose
would read better. If there are only 2–3 items and they flow naturally, convert to prose. If
there are 4+ items or the list is genuinely scannable reference material, keep it as a list but
drop the bold label formatting unless the label adds distinct meaning.

### Voice to aim for

After removing AI patterns, the prose should read like a senior engineer explaining the codebase
to a colleague over Slack — direct, occasionally opinionated, specific about details that matter.

- Vary sentence length. Short punchy sentences after long ones.
- Name the specific thing: not "there are considerations around security" but "the password hash in
  `us-east-1-firewall-prod.yaml` is MD5crypt — that's a problem."
- Use active voice: not "changes are deployed by the pipeline" but "the pipeline deploys changes."
- Acknowledge gaps plainly: not "it appears that additional documentation may be warranted" but
  "the README doesn't explain this — ask your team lead before touching it."
- Have a point of view on quality findings: "This works, but maintaining two near-identical
  1,400-line templates is going to cause drift. One of them will fall behind."

### Process

1. Read `doc1-overview-architecture.md`, revise prose, overwrite the file
2. Read `doc2-file-analysis.md`, revise prose, overwrite the file
3. Read `doc3-dev-deployment-guide.md`, revise prose, overwrite the file
4. Read `doc4-quality-onboarding.md`, revise prose, overwrite the file

If `--quick` was used, humanize only `doc1-overview-architecture.md`.

After completing all revisions, tell the user the report is complete and list all output file
paths.

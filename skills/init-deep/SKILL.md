---
name: init-deep
description: Use when generating hierarchical AGENTS.md knowledge base.
version: 1.3.0
author: Yuki
license: MIT
metadata:
  hermes:
    tags: [agents-md, documentation, project-knowledge, structure, code-map]
    category: software-development
    related_skills: [plan, hermes-specialist-fleet, codegraph-first]
---

# /init-deep — Hierarchical AGENTS.md Generator

Generate a tiered AGENTS.md set: one root file with full treatment plus
complexity-scored subdirectory files. Discovery runs in parallel
(`specialist_explore` + codegraph), never sequentially.

## When to Use

- The user says "init-deep", "generate AGENTS.md", or "build a project knowledge base".
- A new project needs a tiered AGENTS.md set.
- Restructuring existing project documentation (update mode).

Do not use for: tidying an existing AGENTS.md, or producing a single file. For cleanup
without regeneration, edit the existing files directly with `patch`.

## Modes

```
Mode update       # Default: read existing → modify + create new where warranted
Mode create-new   # --create-new: read existing first (preserve context) → then regenerate
```

## Prerequisites

- `specialist_explore` is available (profile `explorer`: read-only, default timeout 1800s).
  The slot pool defaults to **4** — a fifth concurrent task returns `at capacity` (exit 75)
  rather than queueing. Batch in groups of ≤4, wait for results, then start the next batch.
- `todo_list` tracks the phases.
- The `codegraph` plugin is active (optional, a SUPPLEMENT for semantic search and blast
  radius). Without it, fall back to `search_files` + `read_file`.
- Target repo: check whether `codegraph init` has already run (`.codegraph/` directory). If
  not, **the orchestrator inits it** — several parallel explore dispatches that init
  concurrently race for the same database.
- Plugin `agents-md-injector` (optional): when enabled, the nearest AGENTS.md is injected
  automatically into `read_file` / `search_files` / `terminal` results, so generated files
  take effect with no extra setup.

## Workflow

### Phase 1: Discovery + Analysis (PARALLEL)

**1. Mark todo `discovery` in_progress** via `todo_list`.

**2. Fire explore agents IMMEDIATELY** (do not wait for manual analysis) — dispatch
`specialist_explore` in parallel, one area per task. The `explorer` profile is read-only and
always answers with `<analysis>` + `<results>` carrying absolute paths:

```
Batch 1:
- "Project structure: PREDICT the standard patterns for the detected language → report ONLY deviations"
- "Entry points: locate the main files → report non-standard organization"
- "Conventions: read config (.eslintrc, pyproject.toml, .editorconfig) → report project-specific rules"

Batch 2 (if needed):
- "Anti-patterns: find 'DO NOT', 'NEVER', 'ALWAYS', 'DEPRECATED' comments → list forbidden patterns"
- "Build/CI: read .github/workflows, Makefile, build scripts → report non-standard patterns"
- "Test patterns: read test config + test structure → report unique conventions"
```

Every `task` must be **self-contained**: the specialist sees none of this conversation and
carries only its curated role skills. Include the absolute repo path, the primary language,
the constraints (do not touch vendored directories), and the output format (`<analysis>` +
`<results>` with absolute paths). Pass `repo=<absolute path>` plus `background: true` so the
main session keeps working while they run; keep the `proc_xxx` handles, and give each task a
`task_id` when the run may need an idempotent retry.

**3. Dynamic spawning** — measure project scale first, then spawn extra tasks accordingly:

```bash
total_files=$(find . -type f -not -path '*/.git/*' -not -path '*/.venv/*' -not -path '*/node_modules/*' -not -path '*/build/*' -not -path '*/dist/*' -not -path '*/tmp/*' | wc -l)
total_lines=$(find . -type f \( -name "*.py" -o -name "*.ts" -o -name "*.js" -o -name "*.go" \) -not -path '*/.git/*' -not -path '*/.venv/*' -not -path '*/node_modules/*' -exec wc -l {} + 2>/dev/null | tail -1 | awk '{print $1}')
large_files=$(find . -type f \( -name "*.py" -o -name "*.ts" -o -name "*.js" \) -not -path '*/.git/*' -not -path '*/.venv/*' -exec wc -l {} + 2>/dev/null | awk '$1 > 500 {count++} END {print count+0}')
max_depth=$(find . -type d -not -path '*/.git/*' -not -path '*/.venv/*' -not -path '*/node_modules/*' -not -path '*/tmp/*' | awk -F/ '{print NF}' | sort -rn | head -1)
```

| Factor | Threshold | Additional `specialist_explore` task |
|---|---|---|
| total_files > 100 | +1 per 100 files | "Large file analysis: FIND files >500 lines, REPORT complexity hotspots" |
| total_lines > 10k | +1 per 10k | "Deep modules: FIND hidden patterns at depth" |
| max_depth >= 4 | +2 | "Cross-cutting: FIND shared utilities across directories" |
| Monorepo | +1 per package/workspace | "Per-package conventions" |

**4. Main session (while the explore runs are in flight):**

- **Structural bash**:
  ```bash
  find . -type d -not -path '*/.git/*' -not -path '*/.venv/*' -not -path '*/node_modules/*' -not -path '*/tmp/*' | awk -F/ '{print NF-1}' | sort -n | uniq -c
  find . -type f -not -path '*/.git/*' -not -path '*/.venv/*' -not -path '*/node_modules/*' -not -path '*/build/*' -not -path '*/dist/*' | sed 's|/[^/]*$||' | sort | uniq -c | sort -rn | head -30
  ```
- **Read existing**: `find . -type f \( -name "AGENTS.md" -o -name "CLAUDE.md" \)` → `read_file`
  each one → store into the `EXISTING_AGENTS` map (key insights, conventions, anti-patterns).
  In `--create-new` mode: read ALL of them first, then delete, then regenerate.
- **Codegraph explore** (in parallel): entry points (`main.py`, `app.py`, `src/index.ts`), key
  symbols (`class`, `interface`, `function`), top-centrality exports — via
  `codegraph(mode="explore", query=..., repo=<absolute repo>)`.

**5. Collect the explore results** (they arrive as `proc_xxx` notifications; use
`specialist_status(handle)` when you need to poll). **Read the report itself**, not just the
status: every report must carry `<analysis>` + `<results>` with absolute paths. Merge bash +
codegraph + existing + explore findings. **Mark `discovery` completed.**

### Phase 2: Scoring & Location Decision

**Mark `scoring` in_progress.**

| Factor | Weight | High threshold | Source |
|---|---|---|---|
| File count | 3x | >20 | bash |
| Subdir count | 2x | >5 | bash |
| Code ratio | 2x | >70% | bash |
| Unique patterns | 1x | has its own config | explore |
| Module boundary | 2x | has index.ts/__init__.py | bash |
| Symbol density | 2x | >30 symbols | codegraph |
| Export count | 2x | >10 exports | codegraph |
| Reference centrality | 3x | >20 refs | codegraph |

Decision:

| Score | Action |
|---|---|
| Root (.) | **ALWAYS** create |
| >15 | Create AGENTS.md |
| 8-15 | Create only if the domain is distinct |
| <8 | Skip (parent covers it) |

Output: `AGENTS_LOCATIONS = [{path: ".", type: "root"}, {path: "src/hooks", score: 18, reason: "high complexity"}, ...]`. **Mark `scoring` completed.**

### Phase 3: Generate

**Mark `generate` in_progress.**

**File Writing Rule**: when the target AGENTS.md already exists → `read_file` + `patch`,
NEVER overwrite it with `write_file`. New file → `write_file`.

**Root AGENTS.md (full treatment)** — template:

```markdown
# {PROJECT} KNOWLEDGE BASE

**Generated:** {TIMESTAMP}
**Commit:** {SHORT_SHA}
**Branch:** {BRANCH}

## OVERVIEW
{1-2 sentences: what it is + core stack}

## STRUCTURE
{root}/
├── {dir}/    # {non-obvious purpose only}
└── {entry}

## WHERE TO LOOK
| Task | Location | Notes |
|------|----------|-------|

## CODE MAP
{skip when the project has <10 files}

| Symbol | Type | Location | Refs | Role |
|--------|------|----------|------|------|

## CONVENTIONS
{ONLY deviations from the language/framework standard}

## ANTI-PATTERNS (THIS PROJECT)
{Explicitly forbidden here}

## UNIQUE STYLES
{Project-specific}

## COMMANDS
```bash
{dev/test/build}
```

## NOTES
{Gotchas}
```

**Root quality gates**: 50-150 lines, no generic advice, no obvious information, every number
and commit real (never fabricated).

**Subdirectory AGENTS.md** — generate per location (30-80 lines):

```markdown
# {DIR} KNOWLEDGE BASE

## OVERVIEW
{1 line}

## STRUCTURE
{only when >5 subdirs}

## WHERE TO LOOK
| Task | Location | Notes |
|------|----------|-------|

## CONVENTIONS
{only when different from the parent}

## ANTI-PATTERNS
{only when present}
```

**NEVER repeat parent content** — a subdirectory file carries only the differences. **Mark
`generate` completed.**

### Phase 4: Review & Dedup

**Mark `review` in_progress.**

For every generated file:
- Drop generic advice (anything true of every project)
- Drop duplicates of the parent
- Trim to the size limit
- Verify the telegraphic style (dense, not prose)
- Check cross-references: if the root says `see services/AGENTS.md`, that file must actually exist

**Mark `review` completed.**

## agents-md-injector Compatibility

When the `agents-md-injector` plugin is enabled, every generated file is injected into context
when the agent reads a file beneath that directory (nearest first, once per session).
Consequences:

- **Keep the root under ~150 lines.** The injector caps at 32 KB per file and 64 KB total per
  tool result; an oversized file gets truncated and the rules at the tail disappear.
- **Write rules that stand alone per directory.** A subdirectory file must still make sense
  when the root is not injected (for example when the target sits outside the repo-root walk).
- **Never put secrets** (`.env`, keys, tokens) in AGENTS.md — the file enters model context
  verbatim.
- The default filename is `AGENTS.md` (lowercase `agents.md` also works); for `CLAUDE.md`, set
  `AGENTS_MD_INJECTOR_FILENAMES=AGENTS.md,CLAUDE.md`.

## Final Report

```
=== init-deep Complete ===

Mode: update | create-new

Files:
  [OK] ./AGENTS.md (root, N lines)
  [OK] ./src/hooks/AGENTS.md (N lines)

Dirs Analyzed: N
AGENTS.md Created: N
AGENTS.md Updated: N

Hierarchy:
  ./AGENTS.md
  └── src/hooks/AGENTS.md
```

## Common Pitfalls

1. **Static agent count** — the number of explore tasks must follow project scale (dynamic spawning), not a fixed 6.
2. **Sequential execution** — explore tasks + codegraph + bash MUST run in parallel. Do not wait for one before starting the next.
3. **Clobbering an existing file** — always check first (`find`); existing → `patch`, not `write_file`.
4. **Over-documenting** — not every directory needs an AGENTS.md. Score <8 → skip.
5. **Redundancy** — a child must not repeat the parent.
6. **Generic content** — "be careful", "use best practices" is garbage. Delete it.
7. **Fabricated numbers** — never write a commit SHA / line count / symbol you did not actually check. Verify via git + codegraph first.
8. **Forgetting existing context in create-new mode** — read the existing files FIRST, then delete and regenerate.
9. **Explorer slot pool = 4** — the fifth dispatch returns `at capacity` (exit 75) instead of queueing. Batch in groups of ≤4, wait for the notifications, then continue.
10. **Codegraph query hitting the wrong project** — pass `repo` explicitly when you are working in another repo.
11. **Never use `delegate_task` for discovery** — `delegate_task` ignores profile config, has no `model` override, and routes through `delegation.model`, which can silently land on a different provider/tier. Always call `specialist_explore` directly.
12. **An explore report is self-report** — "I checked it" is not evidence. Every number/commit/path that lands in AGENTS.md still gets verified yourself via git + codegraph before it is written.

## Verification Checklist

- [ ] `todo_list` used: discovery → scoring → generate → review, all marked completed
- [ ] `specialist_explore` fired first (parallel, background), reports read and merged
- [ ] Existing AGENTS.md read before writing (both update and create-new modes)
- [ ] Scoring matrix used to decide locations (not picked arbitrarily)
- [ ] Root: 50-150 lines, all template sections present, numbers real
- [ ] Subdirs: 30-80 lines, no parent repetition
- [ ] No generic advice / no-op prose
- [ ] Cross-references between AGENTS.md files resolve (the target file actually exists)
- [ ] Final report in the `=== init-deep Complete ===` format delivered to the user

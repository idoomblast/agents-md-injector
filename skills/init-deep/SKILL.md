---
name: init-deep
description: Use when generating hierarchical AGENTS.md knowledge base.
version: 1.2.0
author: Yuki
license: MIT
metadata:
  hermes:
    tags: [agents-md, documentation, project-knowledge, structure, code-map]
    category: software-development
    related_skills: [plan, hermes-specialist-fleet, codegraph-first]
---

# /init-deep — Hierarchical AGENTS.md Generator

Generate AGENTS.md berjenjang: root (full treatment) + subdirectory yang complexity-scored.
Discovery jalan paralel (`specialist_explore` + codegraph), bukan sequential.

## When to Use

- User bilang "init-deep", "generate AGENTS.md", "bikin knowledge base project".
- Project baru mau dibikin AGENTS.md berjenjang.
- Restructure dokumentasi project yang udah ada (mode update).

Jangan pakai untuk: ngerapihin AGENTS.md yang udah ada doang, atau bikin 1 file doang. Untuk
perapihan tanpa regenerate, edit file yang ada langsung pakai `patch`.

## Modes

```
Mode update       # Default: baca existing → modify + create baru yang warranted
Mode create-new   # --create-new: baca existing dulu (preserve context) → baru regenerate
```

## Prerequisites

- `specialist_explore` tersedia (profile `explorer`: read-only, timeout default 1800s). Slot pool
  default **4** — task ke-5 balik `at capacity` (exit 75), bukan antre. Batch ≤4, tunggu hasil,
  lanjut batch berikutnya.
- `todo_list` dipakai buat tracking phase.
- Plugin `codegraph` aktif (optional, SUPPLEMENT buat semantic search / blast radius). Kalau gak ada,
  fallback ke `search_files` + `read_file` manual.
- Repo target: cek dulu kalau `codegraph init` udah jalan (folder `.codegraph/`). Kalau belum,
  **orchestrator yang init** — beberapa explore dispatch paralel yang nge-init barengan rebutan
  DB yang sama.
- Plugin `agents-md-injector` (optional): kalau enabled, AGENTS.md terdekat otomatis di-inject ke
  hasil `read_file` / `search_files` / `terminal`. File hasil generate langsung kepakai tanpa
  setup tambahan.

## Workflow

### Phase 1: Discovery + Analysis (PARALEL)

**1. Mark todo: `discovery` in_progress** via `todo_list`.

**2. Fire explore agents SEGERA** (jangan nunggu analisis manual) — dispatch `specialist_explore`
paralel, tiap task satu area. Profile `explorer` read-only, output selalu `<analysis>` +
`<results>` dengan path absolut:

```
Batch 1:
- "Struktur project: PREDICT pola standar utk bahasa yang terdeteksi → laporkan HANYA deviation"
- "Entry points: temukan main file → laporkan organisasi non-standar"
- "Conventions: baca config (.eslintrc, pyproject.toml, .editorconfig) → laporkan aturan project-specific"

Batch 2 (kalau perlu):
- "Anti-patterns: cari komentar 'DO NOT', 'NEVER', 'ALWAYS', 'DEPRECATED' → list forbidden patterns"
- "Build/CI: baca .github/workflows, Makefile, build script → laporkan pola non-standar"
- "Test patterns: baca test config + struktur test → laporkan konvensi unik"
```

Tiap `task` **self-contained**: specialist nggak lihat percakapan ini dan cuma punya skill kurasi
rolenya. Wajib ada path repo absolut, bahasa utama, batasan (jangan sentuh vendored dir), dan
format output (`<analysis>` + `<results>` dengan path absolut). Kirim `repo=<path absolut>` +
`background: true` biar main session tetap bisa kerja sambil nunggu; simpan handle `proc_xxx`,
kasih `task_id` kalau run-nya perlu di-retry idempotent.

**3. Dynamic spawning** — ukur skala project dulu, spawn tambahan sesuai:

```bash
total_files=$(find . -type f -not -path '*/.git/*' -not -path '*/.venv/*' -not -path '*/node_modules/*' -not -path '*/build/*' -not -path '*/dist/*' -not -path '*/tmp/*' | wc -l)
total_lines=$(find . -type f \( -name "*.py" -o -name "*.ts" -o -name "*.js" -o -name "*.go" \) -not -path '*/.git/*' -not -path '*/.venv/*' -not -path '*/node_modules/*' -exec wc -l {} + 2>/dev/null | tail -1 | awk '{print $1}')
large_files=$(find . -type f \( -name "*.py" -o -name "*.ts" -o -name "*.js" \) -not -path '*/.git/*' -not -path '*/.venv/*' -exec wc -l {} + 2>/dev/null | awk '$1 > 500 {count++} END {print count+0}')
max_depth=$(find . -type d -not -path '*/.git/*' -not -path '*/.venv/*' -not -path '*/node_modules/*' -not -path '*/tmp/*' | awk -F/ '{print NF}' | sort -rn | head -1)
```

| Faktor | Threshold | `specialist_explore` tambahan |
|---|---|---|
| total_files > 100 | +1 per 100 files | "Large file analysis: FIND files >500 lines, REPORT complexity hotspots" |
| total_lines > 10k | +1 per 10k | "Deep modules: FIND hidden patterns di depth dalam" |
| max_depth ≥ 4 | +2 | "Cross-cutting: FIND shared utilities antar dir" |
| Monorepo | +1 per package/workspace | "Per-package conventions" |

**4. Main session (sambil explore jalan di background):**

- **Structural bash**:
  ```bash
  find . -type d -not -path '*/.git/*' -not -path '*/.venv/*' -not -path '*/node_modules/*' -not -path '*/tmp/*' | awk -F/ '{print NF-1}' | sort -n | uniq -c
  find . -type f -not -path '*/.git/*' -not -path '*/.venv/*' -not -path '*/node_modules/*' -not -path '*/build/*' -not -path '*/dist/*' | sed 's|/[^/]*$||' | sort | uniq -c | sort -rn | head -30
  ```
- **Baca existing**: `find . -type f \( -name "AGENTS.md" -o -name "CLAUDE.md" \)` → `read_file`
  masing-masing → simpan ke `EXISTING_AGENTS` map (key insights, conventions, anti-patterns).
  Mode `--create-new`: baca SEMUA dulu, terus hapus, baru regenerate.
- **Codegraph explore** (parallel): entry points (`main.py`, `app.py`, `src/index.ts`), key symbols
  (`class`, `interface`, `function`), centrality top exports — pakai
  `codegraph(mode="explore", query=..., repo=<repo absolut>)`.

**5. Collect hasil explore** (datang lewat notifikasi `proc_xxx`; `specialist_status(handle)` kalau
perlu poll). **Baca report-nya**, jangan cuma status: tiap report wajib `<analysis>` + `<results>`
dengan path absolut. Merge: bash + codegraph + existing + explore findings. **Mark `discovery`
completed.**

### Phase 2: Scoring & Location Decision

**Mark `scoring` in_progress.**

| Faktor | Weight | High threshold | Source |
|---|---|---|---|
| File count | 3x | >20 | bash |
| Subdir count | 2x | >5 | bash |
| Code ratio | 2x | >70% | bash |
| Unique patterns | 1x | punya config sendiri | explore |
| Module boundary | 2x | ada index.ts/__init__.py | bash |
| Symbol density | 2x | >30 symbols | codegraph |
| Export count | 2x | >10 exports | codegraph |
| Reference centrality | 3x | >20 refs | codegraph |

Decision:

| Score | Aksi |
|---|---|
| Root (.) | **ALWAYS** create |
| >15 | Create AGENTS.md |
| 8-15 | Create kalau domain distinct |
| <8 | Skip (parent covers) |

Output: `AGENTS_LOCATIONS = [{path: ".", type: "root"}, {path: "src/hooks", score: 18, reason: "high complexity"}, ...]`. **Mark `scoring` completed.**

### Phase 3: Generate

**Mark `generate` in_progress.**

**⚠️ File Writing Rule**: AGENTS.md udah ada di target → `read_file` + `patch`, JANGAN `write_file`
nimpa existing. File baru → `write_file`.

**Root AGENTS.md (full treatment)** — template:

```markdown
# {PROJECT} KNOWLEDGE BASE

**Generated:** {TIMESTAMP}
**Commit:** {SHORT_SHA}
**Branch:** {BRANCH}

## OVERVIEW
{1-2 kalimat: apa + stack inti}

## STRUCTURE
{root}/
├── {dir}/    # {purpose non-obvious aja}
└── {entry}

## WHERE TO LOOK
| Task | Location | Notes |
|------|----------|-------|

## CODE MAP
{skip kalau project <10 files}

| Symbol | Type | Location | Refs | Role |
|--------|------|----------|------|------|

## CONVENTIONS
{ONLY deviations dari standar bahasa/framework}

## ANTI-PATTERNS (THIS PROJECT)
{Explicitly forbidden di sini}

## UNIQUE STYLES
{Project-specific}

## COMMANDS
```bash
{dev/test/build}
```

## NOTES
{Gotchas}
```

**Quality gates root**: 50-150 lines, no generic advice, no obvious info, semua angka/commit real
(jangan fabricated).

**Subdirectory AGENTS.md** — generate per lokasi (30-80 lines):

```markdown
# {DIR} KNOWLEDGE BASE

## OVERVIEW
{1 line}

## STRUCTURE
{hanya kalau >5 subdir}

## WHERE TO LOOK
| Task | Location | Notes |
|------|----------|-------|

## CONVENTIONS
{hanya kalau beda dari parent}

## ANTI-PATTERNS
{hanya kalau ada}
```

**JANGAN pernah ngulang konten parent** — subdir cuma beda-nya. **Mark `generate` completed.**

### Phase 4: Review & Dedup

**Mark `review` in_progress.**

Per file generated:
- Buang generic advice (yang berlaku di semua project)
- Buang duplikat parent
- Trim ke batas ukuran
- Verifikasi gaya telegraphic (padat, bukan prosa)
- Cek cross-ref: kalau root nyebut `see services/AGENTS.md`, file itu harus beneran ada

**Mark `review` completed.**

## Ramah agents-md-injector

Kalau plugin `agents-md-injector` enabled, tiap file yang di-generate bakal di-inject ke konteks
saat agent baca file di bawah direktori itu (nearest first, sekali per session). Konsekuensinya:

- **Root jangan lebih dari ~150 lines.** Injector punya cap default 32 KB per file dan 64 KB total
  per tool result; file kegedean ke-truncate dan aturan penting bisa hilang di tail.
- **Tulis aturan yang berdiri sendiri per direktori.** Subdir file tetap kebaca walau root nggak
  ke-inject (misal target di luar repo root walk).
- **Jangan taruh secret** (`.env`, key, token) di AGENTS.md — file ini masuk konteks model apa adanya.
- Nama file default `AGENTS.md` (bisa `agents.md`); kalau butuh `CLAUDE.md`, set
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

1. **Static agent count** — jumlah explore agent harus ngikut skala project (dynamic spawning), jangan selalu 6.
2. **Sequential execution** — explore agents + codegraph + bash WAJIB paralel. Jangan nunggu satu-satu.
3. **Nimpuk existing file** — selalu cek dulu (`find`), existing → `patch`, bukan `write_file`.
4. **Over-documenting** — gak semua dir butuh AGENTS.md. Score <8 → skip.
5. **Redundancy** — child gak boleh ngulang parent.
6. **Generic content** — "be careful", "use best practices" = sampah. Buang.
7. **Fabricated numbers** — jangan nulis commit SHA / line count / symbol yang gak dicek beneran. Cek via git + codegraph dulu.
8. **Lupa existing context di mode create-new** — baca existing DULU, baru delete & regenerate.
9. **Slot pool explorer = 4** — dispatch ke-5 balik `at capacity` (exit 75), bukan antre. Batch ≤4,
tunggu notifikasi, lanjut batch berikutnya.
10. **Codegraph query salah project** — kasih `repo` eksplisit kalau lagi di repo lain.
11. **Jangan pakai `delegate_task` buat discovery** — `delegate_task` nggak baca config profile,
nggak punya `model` override, dan routing-nya lewat `delegation.model` yang bisa nyasar ke
provider/tier lain. Selalu `specialist_explore` langsung.
12. **Report explore cuma self-report** — klaim "sudah dicek" bukan bukti. Angka/commit/path yang
masuk AGENTS.md tetap diverifikasi sendiri lewat git + codegraph sebelum ditulis.

## Verification Checklist

- [ ] `todo_list` dipakai: discovery → scoring → generate → review, semua marked completed
- [ ] `specialist_explore` di-fire duluan (paralel, background), report-nya dibaca dan di-merge
- [ ] Existing AGENTS.md ke-baca sebelum ditulis (mode update & create-new)
- [ ] Scoring matrix dipakai buat mutusin lokasi (bukan asal pilih)
- [ ] Root: 50-150 lines, semua section sesuai template, angka real
- [ ] Subdir: 30-80 lines, gak ngulang parent
- [ ] Gak ada generic advice / no-op prose
- [ ] Cross-ref antar AGENTS.md valid (file target beneran ada)
- [ ] Final report format `=== init-deep Complete ===` dikasih ke user

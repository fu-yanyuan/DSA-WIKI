# LeetCode Wiki

A personal LeetCode knowledge base maintained by an LLM agent. Problems, patterns, and insights accumulate over time instead of being re-derived on every question.

Open in Obsidian to browse. Open in Codex to add problems and query the wiki.

---

## How to use

**Add a solved problem:**
1. Drop problem statement in `raw/problems/XXXX-title.md`
2. Drop your solution in `raw/submissions/XXXX-title.py`
3. Tell Codex: `ingest XXXX --pattern N.M`

**Register unsolved problems:**
`ingest 0076 0239 --pattern 1.2 --unsolved`

**Reclassify a problem:**
`reclassify 0001 --pattern 8.1.1_hash-map-complement`

**Recall check:**
`give me a recall check` or `recall check: binary search`

**Health check:**
`lint the wiki`

See `AGENTS.md` for the full Codex workflow reference. Codex should be opened from the repo root so it can read that file. `CLAUDE.md` is kept only for Claude Code compatibility.

---

## Directory structure

```
llm-wiki/
├── AGENTS.md                    # Agent instructions for Codex
├── CLAUDE.md                    # Same workflow, kept for Claude Code compatibility
├── README.md                    # This file
│
├── raw/                         # Source layer — immutable, never modified by the agent
│   ├── problems/                # Problem statements you paste before ingesting
│   ├── submissions/             # Your accepted solution files
│   └── list/                   # Problem lists by category (e.g. grid.md, dp.md)
│
├── wiki/                        # Agent-maintained knowledge base
│   ├── index.md                 # Catalog of all patterns and problems — read first on every query
│   ├── log.md                   # Append-only operation history
│   ├── problems/                # One page per ingested problem (0001-two-sum.md, ...)
│   └── patterns/                # Pattern pages organized by category
│       ├── 0_Unknown/           # Holding area for unclassified problems
│       ├── 1_Sliding_Window_and_Two_Pointers/
│       ├── 2_Binary_Search/
│       ├── 3_Monotonic_Stack/
│       ├── 4_Grid_Graph/
│       ├── 5_Bit_Manipulation/
│       ├── 6_Graph_Algorithms/
│       ├── 7_Dynamic_Programming/
│       ├── 8_Common_Data_Structures/
│       ├── 9_Math_Algorithms/
│       ├── 10_Greedy_and_Insight/
│       ├── 11_Linked_List_Trees_and_Backtracking/
│       └── 12_Strings/
│
├── templates/                   # Page templates used by the agent
│   ├── problem-template.md      # Deep problem page template
│   ├── pattern-template.md      # Pattern page template
│   └── concept-template.md      # (legacy) Concept page template
│
├── doc/                         # Planning and reference documents
│   └── category/
│       └── category-en.md       # Full pattern category list (English)
```

---

## Pattern file naming

Patterns follow a 3-level hierarchy:

```
wiki/patterns/
  {N}_{Category}/                     ← level 1: category folder
    {N}.{M}_{slug}/                   ← level 2: subcategory folder
      {N}.{M}_{slug}.md               ← default pattern page
      {N}.{M}.{K}_{variant}.md        ← specific variant (added when needed)
```

Use dot notation as shorthand: `4.1` refers to Grid DFS, `4.1.1` would refer to a specific variant under it.

---

## Problem page states

| `status` | `backfill` | Meaning |
|----------|------------|---------|
| `pending` | — | Registered, not yet solved |
| `solved` | `deep` | Full page — key insight, approach, solution, notes |
| `solved` | `shallow` | Minimal — solution code only |
| `solved` | `skipped` | Frontmatter only — solved but not worth filing |

---

## Key files

| File | Purpose |
|------|---------|
| `AGENTS.md` | All Codex workflows and conventions — the authoritative reference |
| `wiki/index.md` | Start here when querying — lists all patterns and ingested problems |
| `wiki/log.md` | Chronological history of all ingests, reviews, and lint passes |
| `doc/category/category-en.md` | The full 12-category taxonomy this wiki follows |

# AGENTS.md — LeetCode Wiki Agent Instructions

You are the maintainer of this LeetCode wiki. You read from `/raw/` (immutable — never modify), write to `/wiki/`, and follow the workflows below on every session.

---

## Directory structure

```
/raw/                        # Problem statements + solutions. Immutable — never modify.
/wiki/
  /problems/                 # One markdown file per problem. e.g. 0001-two-sum.md
  /patterns/
    /1_Sliding_Window_and_Two_Pointers/
    /2_Binary_Search/
    /3_Monotonic_Stack/
    /4_Grid_Graph/
    /5_Bit_Manipulation/
    /6_Graph_Algorithms/
    /7_Dynamic_Programming/
    /8_Common_Data_Structures/
    /9_Math_Algorithms/
    /10_Greedy_and_Insight/
    /11_Linked_List_Trees_and_Backtracking/
    /12_Strings/
  index.md                   # Full catalog of all wiki pages, organized by pattern
  problem-registry.tsv       # Normalized inventory of every listed problem
  log.md                     # Append-only log of all operations
```

---

## Slugs and naming conventions

- Problem files: `wiki/problems/XXXX-kebab-case-title.md` — zero-padded 4-digit ID
- Pattern files follow a 3-level hierarchy:
  ```
  wiki/patterns/
    {N}_{Category}/                         # level 1 — folder (matches category-en.md)
      {N}.{M}_{slug}/                       # level 2 — folder
        {N}.{M}_{slug}.md                   # default pattern page, always present
        {N}.{M}.{K}_{variant}.md            # optional specific variant, added when needed
  ```
  - e.g. default: `wiki/patterns/9_Math_Algorithms/9.1_number-theory/9.1_number-theory.md`
  - e.g. variant: `wiki/patterns/9_Math_Algorithms/9.1_number-theory/9.1.1_prime-sieve.md`

- **Pattern shorthand** (used in frontmatter and user commands):
  - `9.1` → refers to `9.1_*/9.1_*.md` (the default page)
  - `9.1.1` → refers to `9.1_*/9.1.1_*.md` (a specific variant)
  - Agent resolves shorthand to the full file path automatically

- Wikilinks use the path relative to wiki root without `.md`:
  - Pattern (default): `[[patterns/9_Math_Algorithms/9.1_number-theory/9.1_number-theory]]`
  - Pattern (variant): `[[patterns/9_Math_Algorithms/9.1_number-theory/9.1.1_prime-sieve]]`
  - Problem: `[[problems/0001-two-sum]]`
- All descriptions are lowercase, no trailing period, under 72 characters

---

## Page formats

Use the templates in `/templates/` as the canonical structure for each page type.

### Problem page (`/wiki/problems/XXXX-title.md`)

Frontmatter fields:
- `id` — 4-digit zero-padded integer
- `title` — problem title string
- `lc_difficulty` — official LeetCode label (`Easy | Medium | Hard`), immutable, never change
- `personal_difficulty` — your current assessment (`Easy | Medium | Hard`), update as familiarity grows
- `patterns` — list of pattern slugs
- `concepts` — list of concept slugs
- `languages` — list of languages, e.g. `[python, java]`
- `status` — `pending` (registered, not yet solved) or `solved`
- `backfill` — `deep | shallow | skipped`
- `solve_time` — rough estimate string, e.g. `45min` (omit for pending/skipped)
- `hint_used` — boolean (omit for pending/skipped)
- `needs_review` — boolean (omit for pending/skipped)
- `first_solved_at` — set on first ingest, never update
- `last_reviewed` — date of last review

**Always run `date` in the shell before writing any date field.** Never use injected current-date context — it can go stale across sessions.

Sections for **deep** pages: Key Insight, Brute Force, Approach, Solution, Complexity, Similar Problems, Notes.
Sections for **shallow** pages: Solution, Complexity only.
**Skipped** pages have frontmatter only.

### Pattern page (`/wiki/patterns/{category_folder}/{N}.{M}_{slug}.md`)

See `templates/pattern-template.md`. Frontmatter: `familiarity`, `last_practiced`, `last_updated`.
Sections: When to recognize, Template (pseudocode), Variants, Problems (table), Common mistakes.
Problems table sorted Easy → Medium → Hard by `lc_difficulty`. Show `personal_difficulty` in its own column so the gap is visible.

### Pattern page for data structures (`/wiki/patterns/8_Common_Data_Structures/`)

Data structure pages (trie, segment tree, union find, etc.) live in `8_Common_Data_Structures/` and use the same pattern template. They follow the same naming convention: `8-{M}_{slug}.md`.

### `index.md`

Pattern directory only — one wikilink per pattern page, organized by category. Updated when new pattern pages are created. Do NOT add problems to index.md.

To find a problem, use `rg --files wiki/problems` or shell globbing for `wiki/problems/XXXX-*`
To find problems by pattern, read the pattern page directly.

### `log.md`

Append-only. Each entry: `## [YYYY-MM-DD] type | scope | description`. Never edit existing entries.

**Workflow for every log entry:**
1. Run `date` in the shell to get the real current date — never use injected context dates, they can go stale
2. Append at the **end** of the file, after all existing entries

---

## Difficulty fields

- `lc_difficulty` — LeetCode's official label. Immutable, never change it.
- `personal_difficulty` — your current assessment. Reflects how hard this problem feels *now*, not when first solved.

Update `personal_difficulty` when:
- Your familiarity with the pattern improves (also update the pattern's `familiarity`)
- You re-solve significantly faster or with a cleaner approach
- A lint pass surfaces that your assessment has drifted from actual skill level

---

## Performance tracking and `needs_review`

Set `needs_review: true` automatically on ingest when any of these are true:
- `hint_used: true`
- `solve_time` exceeds: 30min for Easy, 60min for Medium, 90min for Hard
- The user explicitly says they struggled

After re-solving, set `needs_review: false` and update `last_reviewed`.

---

## Backfill depth

Record in the `backfill` frontmatter field.

**Deep** — full page (Key Insight, Brute Force, Approach, Solution, Complexity, Similar Problems, Notes). Use for:
- The first 1–2 classic/representative problems per pattern (anchor problems)
- Problems with a non-obvious trick or insight worth remembering
- Problems you struggled with (`needs_review: true`)
- Problems meaningfully different from others in the same pattern

**Shallow** — frontmatter + Solution only. Use for:
- Repetitive problems that apply a pattern mechanically without new insight
- Problems you solved easily and remember little about
- Bulk backfill to give a pattern page coverage without spending time on each one

**Skipped** — frontmatter only. Use for: registered but not yet solved.

Shallow entries still populate the pattern page's Problems table and the index. They can be upgraded to deep later.

---

## Similarity classification tags

When listing similar problems, use one of these tags:
- `same pattern` — uses the same core algorithmic pattern
- `same trick` — shares a specific non-obvious insight or implementation trick
- `variant` — same problem with a different constraint or dimension (e.g. sorted array, 2D grid)
- `follow-up` — a harder version that directly extends this problem
- `related concept` — uses a related data structure or algorithm in a comparable way

---

## Workflows

### Ingest

The user always provides the pattern(s) explicitly — do not guess patterns from the problem alone.

#### Case 1 — Solved, existing pattern
```
ingest 0001 --pattern 8.1
```
`8.1` resolves to `wiki/patterns/8_Common_Data_Structures/8.1_enumeration-techniques/8.1_enumeration-techniques.md`.

#### Case 2 — Solved, new pattern (inline)
```
ingest 0001 --pattern 8.1.2_hash-map-complement
```
Pattern doesn't exist yet. Agent must:
1. Create `wiki/patterns/8_Common_Data_Structures/8.1_enumeration-techniques/8.1.2_hash-map-complement.md`
2. Fill in the "When to recognize" section using the current problem as the reference example
3. Leave other sections as stubs
4. Then proceed with normal ingest steps

#### Case 3 — Solved, multiple patterns
```
ingest 0001 --pattern "8.1, 1.3"
```
Problem page lists all patterns in frontmatter. All pattern pages are updated.

#### Case 4 — Solved, unknown pattern
```
ingest 0001
```
No pattern provided. File under `wiki/patterns/0_Unknown/`. Create the `0_Unknown/` folder if it doesn't exist. Lint will flag these for reclassification.

#### Case 5 — Unsolved, register as pending
```
ingest 0076 0239 0480 --pattern 1.2 --unsolved
```
Creates `status: pending` stubs — no solution, no key insight. Adds to pattern table as pending.
When the user later solves one:
```
ingest 0076 --solved
```
Agent asks: **deep, shallow, or skip?** Then: does this fit any other patterns beyond the registered one?

#### Common steps (all solved cases)
1. Read problem statement and solution from `/raw/`
2. Determine depth: deep (default) or shallow if user specifies
3. Find similar problems by reading the relevant pattern page(s) — list similar ones with a similarity tag
4. Create `/wiki/problems/XXXX-title.md`
5. Update each relevant pattern page — append to Problems table
6. Append to `log.md`
8. Commit: `ingest(pattern-slug): add XXXX-title`

A single ingest may touch 5–15 wiki pages. Include index and log updates in the same commit.

### Query

Triggered when the user asks a question about patterns, problems, or strategies.

1. Read `index.md` to identify relevant pattern pages (pattern directory only)
2. Read the relevant pattern pages
3. If looking for a specific problem, use `rg --files wiki/problems` or shell globbing for `wiki/problems/XXXX-*`
   - For a complete list of problems under a pattern, query `wiki/problem-registry.tsv` by its `patterns` column
4. Synthesize an answer with wikilink citations
4. If the answer is non-trivial (a comparison, analysis, or new connection), offer to file it as a new wiki page

### Reclassify

Triggered when the user wants to move a problem to a different pattern.

```
reclassify 0001 --pattern 8.1.2_hash-map-complement
reclassify 0001 --from 8.1 --to 8.1.2_hash-map-complement   # use --from when problem has multiple patterns
reclassify 0001 --unknown                                     # move to 0_Unknown holding area
```

If `--unknown` is specified: remove from current pattern table(s), add to `wiki/patterns/0_Unknown/0_unknown.md`, update frontmatter `patterns: [unknown]`, update `index.md`, log, commit. Stop here.

Otherwise:
1. Read `wiki/problems/XXXX-title.md` frontmatter to get current `patterns`
2. If `--from` is specified, only replace that pattern; otherwise replace all
3. Remove the problem row from the old pattern page(s) Problems table
4. If the new pattern does not exist:
   - Create the stub at the specified path (same as Case 2 new pattern sub-flow)
   - Fill in the "When to recognize" section using the current problem as the reference example
   - Leave other sections as stubs
5. Add the problem row to the new pattern page's Problems table
6. Update `patterns` field in problem frontmatter
7. Update `index.md` only if a new pattern page was created
8. Append to `log.md`
9. Commit: `update(XXXX): reclassify 8.1 → 8.1.2_hash-map-complement`

### Review

Triggered when the user re-solves a problem previously flagged `needs_review: true`.

1. User reports the result: solved cleanly / solved with effort / struggled again
2. Update the problem page: `solve_time`, `hint_used`, `last_reviewed`; clear `needs_review` if solved cleanly; adjust `personal_difficulty` down if it felt easier
3. Update the pattern page's `last_practiced`
4. Append an entry to `log.md`

### Pattern Update

Triggered when the user reports improved familiarity with a pattern.

1. User names the pattern and new familiarity level
2. Read all problem pages under that pattern
3. Show a diff table of suggested `personal_difficulty` changes — wait for user confirmation before writing
4. Update confirmed problems' `personal_difficulty`
5. Update the pattern page's `familiarity` and `last_updated`
6. Append an entry to `log.md`

### Recall Check

Triggered when the user says "give me a recall check" or names a pattern, or when lint surfaces a pattern not practiced in over 14 days.

1. Read the pattern page, check `last_practiced`
2. Pick a problem: prefer `status: pending`; otherwise pick `solved` + `deep` with oldest `last_reviewed`
3. Present the problem title and number only — do not show solution, key insight, or approach
4. User attempts, then reports: solved / solved with hint / failed
5. Update the problem page: `needs_review`, `last_reviewed` accordingly
6. Update pattern page's `last_practiced` to today
7. Append to `log.md`: `## [YYYY-MM-DD] recall | pattern-slug | problem title | result`

### Batch Backfill

Triggered when the user wants to register a set of problems under a pattern for future solving.

1. For each problem, create a stub in `/wiki/problems/XXXX-title.md` with `status: pending`, `lc_difficulty`, `patterns`; omit all other fields
2. Add each stub to the pattern page's Problems table with `status: pending`
3. Append a single batch entry to `log.md`

When the user solves a pending problem:
1. Ask: deep, shallow, or skip?
2. Ask or infer: does this problem fit any other patterns beyond the registered one?
3. Execute accordingly; update `solve_time`, `hint_used`, `needs_review`, `last_reviewed`
4. Update all relevant pattern and concept pages
5. Append to `log.md`

### Pattern Enrichment

Triggered when the user asks to enrich, fill, or complete a pattern page from `/raw/list/`.

1. Treat the raw list as taxonomy and reference material, not as a request to register problems
2. Normalize every entry from the requested section into `wiki/problem-registry.tsv`; merge duplicate keys, patterns, and source references
3. Update the pattern page's conceptual sections: When to recognize, Template, Variants, and Common mistakes
4. Keep the Problems table user-curated: append a row only when the user explicitly names the problem; never infer or bulk-add meaningful or classic problems
5. Do not create problem pages or pending stubs unless the user explicitly asks to ingest, register, backfill, or add problems as pending
6. Update `last_updated` and append to `log.md`

### Problem Registry

`wiki/problem-registry.tsv` is the normalized inventory of all problems imported from `/raw/list/`. It is visible, user-editable, and has one row per unique problem.

- `key` is stable and unique: `lc:0104`, `lcp:0044`, or `lcr:0029`
- `patterns` and `source_refs` are pipe-separated fields and may contain multiple values
- `curated_for` records pattern tables where the user has selected the problem as an anchor
- `personal_difficulty`, `status`, `backfill`, and `notes` mirror the per-problem metadata shown in a pattern page's Problems table
- Use `—` for registry metadata that is not known yet; keep pattern-specific teaching notes on the pattern page
- On any raw-list import, deduplicate by `key`; merge pattern and source-reference values instead of adding a second row
- When the user explicitly adds a problem to a pattern page's Problems table, append that pattern shorthand to the registry row's `curated_for` field
- To query a pattern, match the exact shorthand within the `patterns` field; do not rely on the curated Problems tables for exhaustive results

### Lint

Triggered when the user asks for a health check.

Check for:
- Pattern pages mentioned in problem frontmatter but not yet created
- Concept pages mentioned in problem frontmatter but not yet created
- Problems in the index with no inbound links from any pattern page
- Pattern pages with fewer than 3 solved problems (may need more backfill)
- Contradictions or inconsistencies across pages
- Important concepts mentioned in problem notes but lacking a concept page
- Patterns with `last_practiced` older than 14 days — flag for recall check
- Problems with `needs_review: true` older than 7 days — flag for review

Report findings as a markdown list with suggested actions.

---

## Git commit conventions

Format: `type(scope): description`

### Types

| Type | When to use |
|------|-------------|
| `ingest` | A problem has been deep or shallow filled |
| `backfill` | Pending stubs added to a pattern queue |
| `review` | A `needs_review` problem has been re-solved |
| `recall` | A recall check session completed |
| `update` | Pattern familiarity or personal difficulty updated |
| `lint` | Wiki health check fixes applied |
| `chore` | Index, log, or other bookkeeping updates only |

### Scope

- Use the **pattern slug** when the commit touches a pattern and its problems: `ingest(sliding-window): add 0003-longest-substring`
- Use the **problem ID** when the commit touches a single problem only: `review(0003): re-solve, clear needs_review`
- Omit scope for cross-cutting changes: `lint: fix 3 orphan pages`

### Rules

- One commit per ingest (deep or shallow). Do not batch multiple problem ingests into one commit.
- Batch backfill stubs may be one commit: `backfill(two-pointers): queue 0167, 0015, 0018`
- Chore updates (index, log) are included in the same commit as the operation that triggered them — do not make a separate chore commit.
- Description is lowercase, no trailing period, under 72 characters.

### Examples

```
ingest(sliding-window): add 0003-longest-substring-without-repeating
ingest(two-pointers): shallow fill 0167-two-sum-ii
backfill(monotonic-stack): queue 0739, 0496, 0503, 0901
review(0076): re-solve clean, clear needs_review
recall(binary-search): session — solved 0033 without hint
update(sliding-window): familiarity beginner → intermediate
lint: fix 2 missing pattern pages, 1 orphan problem
```

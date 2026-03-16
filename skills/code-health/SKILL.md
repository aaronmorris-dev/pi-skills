---
name: code-health
description: Systematic codebase quality analysis and improvement loop. Combines mechanical detection (dead code, orphaned files, single-use abstractions, duplicates, naming drift, passthrough wrappers, god modules) with deep LLM review across 20 quality dimensions (naming, logic clarity, type safety, abstraction fitness, error consistency, module architecture, etc.). Produces a scored work queue and executes a fix loop. Use when asked to improve codebase quality, clean up tech debt, or run a code health pass.
---

# Code Health

A systematic quality improvement loop based on desloppify's methodology. Combines mechanical analysis with 20-dimension LLM review to produce a prioritized fix queue, then works through it.

## Workflow

Read [the full dimension reference](references/dimensions.md) before starting the review phase.

### Phase 1 — Scope & Exclude

Before scanning, identify directories to skip:

```bash
# Typical exclusions for this project type
# - Build output: dist/, .next/, build/, out/
# - Generated code: content/dist/, src/generated/
# - Vendored: node_modules/, vendor/, .venv/
# - Test fixtures: e2e/fixtures/
```

List candidate exclusions to the user before acting. Never exclude src code.

### Phase 2 — Mechanical Scan

Run these 7 detectors in sequence using `bash` and `read` tools. Document every finding.

**1. Orphaned files** — files with zero importers that aren't entry points:
```bash
# Build import graph: for each source file, find all files that import it
# Flag: importer_count == 0, not an entry point, not a barrel name (index.ts/index.js/__init__.py), LOC > 10
# Check: dynamic imports (require(), import()), config references, MDsveX markdown usage
```

**2. Single-use abstractions** — files imported by exactly one file (inlining candidates):
```bash
# Flag: importer_count == 1, LOC between 20-300, not a test file, not a framework entrypoint
# Report: file path, LOC, sole importer
```

**3. Duplicate/near-duplicate functions** — normalized body hashing:
```bash
# Use grep/bash to find structurally similar functions across files
# Flag: functions with same logic in different files (copy-paste debt)
```

**4. Naming convention drift** — directories with mixed conventions:
```bash
# Per directory: classify each filename as kebab-case, PascalCase, camelCase, snake_case
# Flag: when minority convention has >= 5 files AND >= 15% of files in that directory
```

**5. Passthrough wrappers** — functions that only forward args to another function:
```bash
# Flag: functions/components where >= 50% of params are passed through unchanged with no added logic
# Tier 1 (high): >= 20 passthrough params OR ratio >= 0.8
# Tier 2 (medium): >= 8 passthrough params AND ratio >= 0.5
```

**6. God modules** — files with too many responsibilities:
```bash
# Flag files with >= 2 of: LOC > 500, imports > 15 other modules, exported symbols > 20, methods/functions > 15
```

**7. Barrel facades** — pure re-export files with few importers:
```bash
# Flag: files where every non-comment line is export { X } from '...' or export * from '...'
# Only flag if importer_count <= 20 (deeply embedded barrels stay)
```

### Phase 3 — LLM Review (20 dimensions)

Read [references/dimensions.md](references/dimensions.md) for the full rubric and scoring anchors.

For each dimension, follow the two-phase process:

**Phase 1 (Observe):** Navigate relevant files, collect positive characteristics and defects. Do NOT score yet.

**Phase 2 (Judge):** Write 2-3 sentences characterizing the dimension, then score 0-100.

Assess all 20 dimensions:

| Dimension | What to evaluate |
|---|---|
| `naming_quality` | Function/variable/file names communicate intent without reading implementation |
| `logic_clarity` | Control flow is direct; no dead paths, always-true conditions, redundant branches |
| `type_safety` | Annotations match runtime behavior; no lies, no missing public API types |
| `contract_coherence` | Functions honor their signatures, names, and docs |
| `error_consistency` | Single error strategy per layer; no silent swallowing |
| `abstraction_fitness` | Every layer of indirection pays for itself |
| `ai_generated_debt` | No restating comments, defensive overengineering, boilerplate pass-throughs |
| `high_level_elegance` | Top-level packages map to domain capabilities; ownership is predictable |
| `mid_level_elegance` | Handoffs across module boundaries are explicit and minimal |
| `low_level_elegance` | Function internals are concise, direct, proportionate |
| `cross_module_architecture` | Dependency direction is coherent; no cycles, no hub modules |
| `initialization_coupling` | No import-time side effects, no boot-order dependencies |
| `convention_outlier` | Patterns consistent across sibling modules; no style islands |
| `dependency_health` | No duplicate libs, no heavy deps for light use |
| `test_strategy` | Critical paths have coverage; tests aren't brittle |
| `api_surface_coherence` | API shapes are predictable from seeing one example |
| `authorization_consistency` | Auth patterns uniformly applied across protected resources |
| `incomplete_migration` | No old+new API coexistence without clear ownership |
| `package_organization` | Files live where their import graph says they belong |
| `design_coherence` | Functions focused, abstractions earned, patterns consistent |

**Scoring anchors:** 100=exemplary, 90=strong, 80=solid but uneven (recurring friction), 70=mixed (can't trust patterns), 60=significant drag, 40=poor (actively impedes), 20=severely problematic.

**Rules:**
- Only emit findings you're confident about — zero findings is valid
- Every finding needs: file path, what you observed, concrete actionable suggestion
- Confidence: high = any senior engineer agrees, medium = most agree, low = reasonable disagreement possible  
- SIMPLICITY PRINCIPLE: suggestions must reduce net complexity. Don't add abstraction to fix minor issues
- Scores above 85 must include a note on what prevents a higher score
- Never report positive observations as findings — those go in characteristics

### Phase 4 — Build Work Queue

After mechanical scan + LLM review, produce a prioritized queue:

```
WORK QUEUE — <project> — <date>
Score: <overall weighted score>/100

## Critical (score < 60 on dimension, or high-confidence mechanical)
1. [ORPHAN] src/lib/components/chat/container/AskInputBar.svelte — zero importers (only referenced from markdown, not TS graph)
   Fix: Add to component registry or delete if truly unused
   
## High (score 60-75, or medium-confidence mechanical)  
2. [SINGLE-USE] src/lib/ai/transport/shipql/conversations.ts — only imported by AskInputBar.svelte, 94 LOC
   Fix: Inline hydrateConversation() directly into the caller

## Medium (score 75-85)
3. [NAMING] src/lib/ai/actions/message-mutations.ts — mergeAssistantState is generic; callers use it to update streaming status
   Fix: Rename to updateStreamingState or updateAssistantTurn

## Low (score > 85, minor issues)
...
```

### Phase 5 — Fix Loop

Work through the queue top-to-bottom:

1. Pick the top item
2. Read the relevant files
3. Make the fix (surgical edit, not a rewrite)
4. Run `bun run check` (or project's check command) — must pass before marking done
5. Mark item done, pick the next one
6. Rescan after every 5-10 fixes to catch cascade improvements

**For each fix:**
- Mechanical findings (orphans, single-use, dupes): delete or inline — don't just rename
- Naming findings: search all importers, update every call site
- Architecture findings: discuss approach before making large structural moves
- Never batch multiple categories in one commit — one logical fix per commit

### Phase 6 — Rescan

After completing a batch of fixes:
- Re-run mechanical detectors on changed areas
- Re-assess affected dimensions
- Update the work queue
- Report score delta

## Score Calculation

Weight the 20 dimensions:

| Weight | Dimensions |
|---|---|
| 1.5x | `high_level_elegance`, `cross_module_architecture`, `design_coherence` |
| 1.2x | `abstraction_fitness`, `contract_coherence`, `error_consistency`, `test_strategy` |
| 1.0x | All others |

Overall = weighted average of all dimension scores, then apply mechanical penalty:
- Each high-tier mechanical finding: -0.5 points
- Each medium-tier mechanical finding: -0.2 points

Target: 98+ = a senior engineer would call this beautiful.

## Commands

Use these as shorthand in sessions:

- `/skill:code-health scan` — run Phase 1-3 (analysis only, no fixes)
- `/skill:code-health next` — show top 3 items from work queue and fix the first
- `/skill:code-health fix <item>` — fix a specific queue item
- `/skill:code-health score` — report current scores without fixing anything

# @aaronmorris-dev/pi-skills

Pi skills for systematic code quality improvement.

## Skills

### `code-health`

Systematic codebase quality analysis and improvement loop based on [desloppify](https://github.com/peteromallet/desloppify)'s methodology. Combines 7 mechanical detectors with a 20-dimension LLM review framework to produce a scored, prioritized work queue — then executes the fix loop.

**Mechanical detectors:** orphaned files, single-use abstractions, duplicate functions, naming convention drift, passthrough wrappers, god modules, barrel facades.

**LLM review dimensions:** naming quality, logic clarity, type safety, contract coherence, error consistency, abstraction fitness, AI-generated debt, high/mid/low-level elegance, cross-module architecture, initialization coupling, convention outliers, dependency health, test strategy, API surface coherence, authorization consistency, incomplete migration, package organization, design coherence.

```
/skill:code-health          # full scan + fix loop
/skill:code-health scan     # analysis only
/skill:code-health next     # show top queue items, fix first
/skill:code-health score    # report scores without fixing
```

### `code-simplifier`

Simplifies and refines recently modified code for clarity, consistency, and maintainability while preserving all functionality. Reads your project's `AGENTS.md` / `CLAUDE.md` and enforces those conventions. Runs automatically after code is written or modified.

```
/skill:code-simplifier      # simplify recently modified code
```

## Install

```bash
# From GitHub (no npm account needed)
pi install https://github.com/aaronmorris-dev/pi-skills

# From npm (once published)
pi install npm:@aaronmorris-dev/pi-skills
```

## License

MIT

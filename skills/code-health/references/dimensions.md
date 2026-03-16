# Review Dimensions Reference

This is the complete rubric for Phase 3 LLM review. Each dimension has: what to look for, what to skip, and scoring anchors.

---

## naming_quality
**Description:** Function/variable/file names communicate intent without reading the implementation.

**Look for:**
- Generic verbs that reveal nothing: `process`, `handle`, `do`, `run`, `manage`
- Name/behavior mismatch: `getX()` that mutates state, `isX()` returning non-boolean
- Vocabulary divergence from codebase norms
- Abbreviations inconsistent with codebase conventions

**Skip:**
- Standard framework names (`render`, `mount`, `useEffect`)
- Short-lived loop variables (`i`, `j`, `k`)
- Well-known abbreviations matching codebase convention (`ctx`, `req`, `res`)
- Short names that are established project conventions used consistently (used 50+ times = convention)

**Anchors:** 100 = read names and correctly predict behavior. 80 = regularly encounter names that don't communicate intent. 60 = must read implementations to understand what things do.

---

## logic_clarity
**Description:** Control flow and logic that provably does what it claims.

**Look for:**
- Identical if/else or ternary branches (same code on both sides)
- Dead code paths: code after unconditional return/raise/throw/break
- Always-true or always-false conditions
- Redundant null/undefined checks on values that cannot be null
- Async functions that never await (synchronous wrapped in async)
- Boolean expressions that simplify: `if x: return True else: return False`

**Skip:**
- Deliberate no-op branches with explanatory comments
- Framework lifecycle methods that must be async by contract
- Guard clauses that are defensive by design

**Anchors:** 100 = trace logic without surprises. 80 = regularly encounter redundant branches, dead paths, or avoidable complexity. 60 = cannot trust that code does what it appears to do.

---

## type_safety
**Description:** Type annotations match runtime behavior.

**Look for:**
- Return type annotations that don't cover all code paths (e.g., `-> str` but can return `None`)
- Parameters typed as X but called with Y
- Union types that could be narrowed (Optional used where None is never valid)
- Missing annotations on public API functions
- `Type: ignore` comments without explanation
- TypedDict fields marked Required but accessed via `.get()` with defaults
- Parameters typed as `dict[str, Any]` where a specific TypedDict or dataclass exists
- Enum types defined but bypassed with raw string/int literal comparisons
- Parallel type definitions: a Literal alias that duplicates an existing enum's values

**Skip:**
- Untyped private helpers in well-typed modules
- Dynamic framework code where typing is impractical
- Test code with loose typing

**Anchors:** 100 = trust annotations as accurate documentation. 80 = regularly encounter annotations that don't match reality. 60 = must verify runtime behavior independently.

---

## contract_coherence
**Description:** Functions and modules honor their stated contracts.

**Look for:**
- Return type annotation lies: declared type doesn't match all return paths
- Docstring/signature divergence: params described in docs but not in function signature
- Functions named `getX` that mutate state
- Module-level API inconsistency: some exports follow a pattern, one doesn't
- Error contracts: function says it throws but silently returns None, or vice versa

**Skip:**
- Protocol/interface stubs (abstract methods with placeholder returns)
- Test helpers where loose typing is intentional
- Overloaded functions with multiple valid return types

**Anchors:** 100 = trust functions do what their signatures promise. 80 = regularly find APIs that surprise — lying return types, hidden side effects. 60 = must read implementations to know what to expect.

---

## error_consistency
**Description:** Consistent error strategies, preserved context, predictable failure modes.

**Look for:**
- Mixed error strategies: some functions throw, others return null, others use Result types
- Error context lost at boundaries: catch-and-rethrow without wrapping original
- Inconsistent error types: custom error classes in some modules, bare strings in others
- Silent error swallowing: catches that log but don't propagate or recover
- Missing error handling on I/O boundaries (file, network, parse operations)

**Skip:**
- Intentional error boundaries at top-level handlers
- Different strategies for different layers (e.g. Result in core, throw in CLI)

**Anchors:** 100 = predict how errors propagate across the codebase. 80 = encounter mixed strategies across related code paths. 60 = error behavior is unpredictable; failures hard to trace.

---

## abstraction_fitness
**Description:** Abstractions that pay for themselves with real leverage.

**Look for:**
- Pass-through wrappers or interfaces that add no behavior, policy, or translation
- Cross-cutting wrapper chains where call depth increases without added value
- Interface/protocol families where most declared contracts have only one implementation
- Systemic util/helper dumping grounds creating low cohesion
- Leaky abstractions: callers consistently bypass intended interfaces
- Wide options/context bag APIs that hide true domain boundaries
- Generic/type-parameter machinery used in only one concrete way
- Delegation-heavy classes where most methods forward to an inner object
- Facade/re-export modules that define no logic of their own
- Getter functions whose body is solely `return x.get(key)`

**Skip:**
- Dependency-injection or framework abstractions required for wiring/testability
- Adapters that intentionally isolate external API volatility
- Cases where abstraction clearly reduces duplication across multiple callers
- Thin wrappers that consistently enforce policy (auth/logging/metrics/caching)

**Anchors:** 100 = benefit from every layer of indirection. 80 = regularly navigate indirection that doesn't pay for itself. 60 = abstraction cost routinely outweighs value.

---

## ai_generated_debt
**Description:** LLM-hallmark patterns: restating comments, defensive overengineering, boilerplate.

**Look for:**
- Restating comments that echo the code without adding insight (`// increment counter` above `i++`)
- Nosy debug logging: entry/exit logs on every function, full object dumps
- Defensive overengineering: null checks on non-nullable typed values, try-catch around pure expressions
- Docstring bloat: multi-line docstrings on trivial 2-line functions
- Pass-through wrapper functions with no added logic
- Generic names in domain code: `handleData`, `processItem`, `doOperation` where domain terms exist
- Identical boilerplate error handling copied verbatim across multiple files

**Skip:**
- Comments explaining WHY (business rules, non-obvious constraints, external dependencies)
- Defensive checks at genuine API boundaries (user input, network, file I/O)
- Generated code (protobuf, GraphQL codegen, ORM migrations)
- Wrapper functions that add auth, logging, metrics, or caching

**Anchors:** 100 = attention spent on logic, not noise. 80 = regularly wade through defensive overengineering or restating comments. 60 = pervasive generated-style noise; must mentally filter boilerplate.

---

## high_level_elegance
**Description:** Clear decomposition, coherent ownership, domain-aligned structure.

**Look for:**
- Top-level packages/files map to domain capabilities rather than historical accidents
- Ownership and change boundaries are predictable
- Public surface (exports/entry points) is small and consistent with stated responsibility
- Project contracts and reference docs match runtime reality
- A small set of architectural patterns used consistently across major areas

**Skip:**
- When dependency direction/cycle failures are the PRIMARY issue → use `cross_module_architecture`
- When handoff mechanics are the PRIMARY issue → use `mid_level_elegance`
- Pure naming/style nits with no impact on role clarity

**Anchors:** 100 = explain why each top-level package exists. 80 = struggle to explain decomposition to a new team member. 60 = purpose and ownership are muddled.

---

## mid_level_elegance
**Description:** Quality of handoffs and integration seams across modules and layers.

**Look for:**
- Inputs/outputs across boundaries are explicit, minimal, and unsurprising
- Data translation at boundaries happens in one obvious place
- Error and lifecycle propagation follows predictable patterns
- Orchestration reads as composition, not tangled back-and-forth calls
- Integration seams avoid glue-code entropy

**Skip:**
- When top-level decomposition is the PRIMARY issue → use `high_level_elegance`
- When implementation craft inside one function is the PRIMARY issue → use `low_level_elegance`
- Pure API/type contract defects → use `contract_coherence`

**Anchors:** 100 = handoffs are explicit and unsurprising. 80 = regularly encounter awkward boundary translations or tangled orchestration. 60 = must understand surprising implicit contracts to make cross-module changes.

---

## low_level_elegance
**Description:** Direct, precise function and class internals.

**Look for:**
- Control flow is direct and intention-revealing; branches are necessary and distinct
- State mutation and side effects are explicit, local, and bounded
- Edge-case handling is precise without defensive sprawl
- Extraction level is balanced: avoids both monoliths and micro-fragmentation
- Helper extraction style is consistent across related modules

**Skip:**
- When file responsibility/package role is PRIMARY → use `high_level_elegance`
- When inter-module seam choreography is PRIMARY → use `mid_level_elegance`
- When dependency topology is PRIMARY → use `cross_module_architecture`
- Provable logic/type/error defects → use `logic_clarity`, `type_safety`, or `error_consistency`

**Anchors:** 100 = function internals are concise and proportionate. 80 = regularly encounter deep nesting, over-extraction, or defensive sprawl. 60 = routinely impedes understanding; must work hard to follow individual functions.

---

## cross_module_architecture
**Description:** Dependency direction, cycles, hub modules, and boundary integrity.

**Look for:**
- Layer/dependency direction violations repeated across multiple modules
- Cycles or hub modules that create large blast radius for common changes
- Documented architecture contracts drifting from runtime
- Cross-module coordination through shared mutable state or import-time side effects
- Compatibility shim paths that persist without active external need
- Cross-package duplication that indicates a missing shared boundary
- One subsystem/package consuming a disproportionate share of the codebase

**Skip:**
- Intentional facades/re-exports with clear API purpose
- Framework-required patterns (Django settings, plugin registries)
- Package naming/placement tidy-ups without boundary harm → use `package_organization`

**Anchors:** 100 = trust dependency direction is coherent and intentional. 80 = encounter recurring boundary violations or hub modules making changes ripple unexpectedly. 60 = cannot make changes without worrying about distant breakage.

---

## initialization_coupling
**Description:** Boot-order dependencies, import-time side effects, global singletons.

**Look for:**
- Module-level code depending on another module having been imported first
- Import-time side effects: DB connections, file I/O, network calls at module scope
- Global singletons where creation order matters across modules
- Environment variable reads at import time
- Circular init dependencies hidden behind conditional or lazy imports
- Module-level constants computed at import time alongside a dynamic getter function

**Skip:**
- Standard library initialization (`logging.basicConfig`)
- Framework bootstrap (`app.configure`, `server.listen`)

**Anchors:** 100 = import any module without worrying about boot-order dependencies. 80 = encounter import-time side effects or global singletons with order dependencies. 60 = routinely fragile; must carefully sequence imports.

---

## convention_outlier
**Description:** Naming convention drift, inconsistent file organization, style islands.

**Look for:**
- Naming convention drift: snake_case functions in a camelCase codebase
- Inconsistent file organization that impedes navigation
- Mixed export patterns across sibling modules (named vs default, class vs function)
- Style islands: one directory uses a completely different pattern
- Sibling modules following different behavioral protocols
- Mixed type strategies (TypedDict for some, dataclass for others) without documented rationale

**Skip:**
- Intentional variation for different module types (config vs logic)
- Third-party code or generated files
- Do NOT recommend adding index/barrel files to "standardize" — prefer the simpler existing pattern
- When sibling modules use different structures, report the inconsistency but do NOT suggest adding abstraction layers to unify them

**Anchors:** 100 = see a pattern in one area and trust it holds everywhere. 80 = encounter noticeable convention drift across major areas. 60 = conventions are fragmented; must re-learn per area.

---

## dependency_health
**Description:** Unused deps, version conflicts, multiple libs for same purpose, heavy deps.

**Look for:**
- Multiple libraries for the same purpose (moment + dayjs, axios + fetch wrapper)
- Heavy dependencies pulled in for light use (lodash for one function)
- Circular dependency cycles in the import graph
- Unused dependencies in package.json/requirements.txt
- Version conflicts or pinning issues in lock files

**Skip:**
- Dev dependencies (test, build, lint tools)
- Peer dependencies required by frameworks

**Anchors:** 100 = dependency set is cohesive, current, and purposeful. 80 = encounter duplicate libraries or heavy deps for light use. 60 = dependency choices materially hinder evolution.

---

## test_strategy
**Description:** Untested critical paths, coupling, snapshot overuse, fragility patterns.

**Look for:**
- Critical paths with zero test coverage (high-importer files, core business logic)
- Test-production coupling: tests that break when implementation details change
- Snapshot test overuse: >50% of tests are snapshot-based
- Missing integration tests: unit tests exist but no cross-module verification
- Test fragility: tests depending on timing, ordering, or external state

**Skip:**
- Low-value files intentionally untested (types, constants, index files)
- Generated code that shouldn't have custom tests

**Anchors:** 100 = make changes confidently knowing tests validate what matters. 80 = worry about making changes in certain areas. 60 = meaningful risk goes unvalidated.

---

## api_surface_coherence
**Description:** Inconsistent API shapes, mixed sync/async, overloaded interfaces.

**Look for:**
- Inconsistent API shapes: similar functions with different parameter ordering or naming
- Mixed sync/async in the same module's public API
- Overloaded interfaces: one function doing too many things based on argument types
- Missing error contracts
- Public functions with >5 parameters (API boundary may be wrong)

**Skip:**
- Internal/private APIs where flexibility is acceptable
- Framework-imposed patterns (React hooks must follow rules of hooks)

**Anchors:** 100 = predict API shape from seeing one example. 80 = encounter recurring irregularities — inconsistent parameter ordering, mixed sync/async. 60 = must read each endpoint's implementation to use it safely.

---

## authorization_consistency
**Description:** Auth/permission patterns consistently applied across the codebase.

**Look for:**
- Route handlers with auth decorators/middleware on some siblings but not others
- RLS enabled on some tables but not siblings in the same domain
- Permission strings as magic literals instead of shared constants
- Mixed trust boundaries: some endpoints validate user input, siblings don't
- Service role / admin bypass without audit logging

**Skip:**
- Public routes explicitly documented as unauthenticated (health checks, login, webhooks)
- Internal service-to-service calls behind network-level auth
- Dev/test endpoints behind feature flags or environment checks

**Anchors:** 100 = trust auth patterns are uniformly applied. 80 = encounter recurring gaps — sibling routes with inconsistent auth. 60 = cannot trust that coverage is complete.

---

## incomplete_migration
**Description:** Old+new API coexistence, deprecated-but-called symbols, stale migration shims.

**Look for:**
- Old and new API patterns coexisting: class+functional components, axios+fetch, moment+dayjs
- Deprecated symbols still called by active code (`@deprecated`, `DEPRECATED` markers)
- Compatibility shims no caller actually needs anymore
- Mixed JS/TS files for the same module (incomplete TypeScript migration)
- Stale migration TODOs referencing 'migrate', 'legacy', 'old api', 'remove after'

**Skip:**
- Active, intentional migrations with tracked progress
- Backward-compatibility for external consumers (published APIs, libraries)
- Gradual rollouts behind feature flags with clear ownership

**Anchors:** 100 = migrations complete or intentionally bounded. 80 = encounter old and new patterns coexisting — unclear which to follow. 60 = migration drift is pervasive; regular dual-path confusion.

---

## package_organization
**Description:** Directory layout quality and navigability — whether placement matches ownership and change boundaries.

**Look for:**
- Straggler roots: root-level files with low fan-in (<5 importers) that share concern/theme with other files
- Import-affinity mismatch: file's imports are mostly from one sibling domain (>60%) but file lives outside that domain
- Coupling-direction failures: reciprocal/bidirectional directory edges
- Flat directory overload: >10 files with mixed concerns and low cohesion
- Ambiguous folder naming: directories don't reflect contained responsibilities

**Skip:**
- Root-level files that ARE genuinely core — high fan-in (≥5 importers), imported across multiple subdirectories
- Small projects (<20 files) where flat structure is appropriate
- Framework-imposed directory layouts
- Aesthetic preferences without measurable navigation or coupling impact

**Anchors:** 100 = predict where to find and put things from directory structure alone. 80 = encounter structural mismatches — files that don't belong where they are. 60 = organization regularly obscures ownership; must search rather than navigate.

---

## design_coherence
**Description:** Are structural design decisions sound — functions focused, abstractions earned, patterns consistent?

**Look for:**
- Functions doing too many things — multiple distinct responsibilities in one body
- Parameter lists that should be config/context objects
- Files accumulating issues across many dimensions — likely mixing unrelated concerns
- Deep nesting that could be flattened with early returns or extraction
- Repeated structural patterns that should be data-driven

**Skip:**
- Functions that are long but have a single coherent responsibility
- Parameter lists where grouping would obscure meaning — do NOT recommend config/context objects just to reduce parameter count; only group when the grouping has independent semantic meaning
- Large files because their domain is genuinely complex, not because they mix concerns
- Nesting inherent to the problem (e.g., recursive tree processing)
- Do NOT recommend extracting callable parameters or injecting dependencies for 'testability' — direct function calls are simpler and preferred

**Anchors:** 100 = functions focused, abstractions earned, patterns consistent. 80 = regularly encounter functions doing too many things or parameters that should be grouped. 60 = design decisions routinely obscure intent.

---

## Scoring Rules

1. **Only emit findings you're confident about** — zero findings is valid when evidence is weak
2. **Every finding must include:** file path, what you observed, concrete actionable suggestion
3. **Confidence:** high = any senior engineer would agree; medium = most would agree; low = reasonable disagreement possible
4. **SIMPLICITY PRINCIPLE:** suggestions must reduce net complexity. Don't add abstraction to fix minor issues. Prefer: direct over indirect, concrete over abstract, fewer files over more files, inline over extracted
5. **Scores above 85** must include a note on what prevents a higher score
6. **Never report positive observations as findings** — those go in characteristics
7. **Findings are defects only** — every finding must describe something that needs to change
8. **Dimension boundaries are guidance, not a gag-order** — if an issue spans dimensions, report it under the most impacted dimension

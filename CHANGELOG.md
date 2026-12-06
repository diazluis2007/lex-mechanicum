# Base Technical Specification — Changelog

Policy (enforced on every edit per `M11` and `§10.1`):
- One section per active repository **element**, stating its verified **Current state** and at most the **3 most recent active changes** (newest first).
- Retired elements move to `Retired Elements` at the bottom as tombstones (`M13`).
- Full commit-level history is preserved in immutable annotated Git tags (`vMAJOR.MINOR.PATCH`).

State verified on 2026-12-05.

## Active Elements

### E01 · Base Technical Specification (`BASE-TECHNICAL-SPECIFICATION.md`)

**Current state:** Public Release **v1.0.0** (2026-12-05). Defines adoption header, context-budgeted selective loading, proportional change tiers (`Class P/C/A`), and dynamic agent upgrade governance (§0); formal system vocabulary (§1); 16 universal commandments `M1–M16` (§2); 6 domain modules `S, I, A, O, D, T` (§3); 24 automated verification rules covering `[req:ID]`/`[fn:ID]` tags, multi-layer clone detection (intent + AST Type-1/2/3 + MinHash + behavioral I/O probing), `[fl:ID]` span subgraphs with hybrid static+runtime production reachability, conflict-free canonical `.jsonl` Project Graph, Phase-8 Golden `evals/`, and remote spec sync (§4); V-Model lifecycle (§5); DAG architecture (§6); anti-bloat test sobriety (`≤5` cases/file, `CCN ≤ 3`, `≤500ms` unit cap, PBT, protected oracles, binary `VERIFIED`/`UNVERIFIED` verdict) (§7); rootless `--network=none` container security (§8); Git workflow (§9); hygiene, mutation-guided test pruning, and one-off task cleanup (§10); templates (§11); checklists (§12); profiles (§13); industry standard mappings (§14); residual boundaries (§15); and the 4-Gate Dynamic Upstream Agent Reasoning Protocol (§16).

**Latest changes:**
- **v1.0.0** (2026-12-05) · added: initial canonical public release unifying core commandments `M1–M16`, modules `S/I/A/O/D/T`, rules `1–24`, multi-dimensional test budgets, and dynamic upstream value-reasoning protocol.

### E02 · General Purpose Evaluation Plan (`PURPOSE-EVALUATION-PLAN.md`)

**Current state:** Public Release **v1.0.0** (2026-12-05). Subordinate zero-remnant audit protocol (`PE1–PE12`) for verifying whether an existing project fulfills its stated purpose across 7 diagnostic dimensions (end-to-end golden evals, clone entropy, ghost code, resilience budgets, test signal-to-bloat ratio, security boundaries, and context/runtime cost), producing a single dated report and purging all temporary scaffolding upon closure.

**Latest changes:**
- **v1.0.0** (2026-12-05) · added: initial public release aligned with `BASE-TECHNICAL-SPECIFICATION.md` `v1.0.0` rules `1–24` and zero-remnant closure (`PE12`).

### E03 · Dynamic Telemetry & Adoption Kit (`releases-manifest.json`, `README.md`, `templates/`, `LICENSE`, `docs/ENGINEERING-AUDIT.md`)

**Current state:** `releases-manifest.json` exposes structured semantic release metadata, affected modules, and value propositions so remote AI agents can dynamically inspect and reason about specification updates (`Rule 23–24`). `templates/AGENTS.template.md` and `templates/BASE-CONFORMANCE.template.md` provide drop-in project onboarding. `README.md` (English) and `README.es.md` (Spanish) document quickstart adoption and tag sealing.

**Latest changes:**
- **v1.0.0** (2026-12-05) · added: published `releases-manifest.json`, `README.md`, `templates/AGENTS.template.md`, and `templates/BASE-CONFORMANCE.template.md` for `v1.0.0`.

## Retired Elements

None.
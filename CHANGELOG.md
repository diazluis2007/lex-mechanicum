# Base Technical Specification — Changelog

Policy (enforced on every edit per `M11` and `§10.1`):
- One section per active repository **element**, stating its verified **Current state** and at most the **3 most recent active changes** (newest first).
- Retired elements move to `Retired Elements` at the bottom as tombstones (`M13`).
- Full commit-level history is preserved in immutable annotated Git tags (`vMAJOR.MINOR.PATCH`).

State verified on 2026-12-10.

## Active Elements

### E01 · Base Technical Specification (`BASE-TECHNICAL-SPECIFICATION.md`)

**Current state:** Public Release **v1.5.0** (2026-12-10). Defines adoption header with declared `Level`, context-budgeted selective loading, proportional change tiers (`Class P/C/A`), automation maturity levels `L1–L3` (§0.8), and dynamic agent upgrade governance (§0); formal system vocabulary (§1); 16 universal commandments `M1–M16` (§2); 7 domain modules `S, I, A, O, D, T, F` (§3, including `A8` back-pressure loop, `A9` forward-pressure intake, optional `O6` flagged rollout, and optional Module F formal verification with TLA+ and Lean, `F1–F6`); 27 automated verification rules covering `[req:ID]`/`[fn:ID]` tags, multi-layer clone detection (intent + AST Type-1/2/3 + MinHash + behavioral I/O probing), `[fl:ID]` span subgraphs with hybrid static+runtime production reachability, two-layer Project Graph (stored non-derivable `.jsonl` with `merge=union` + derived view), requirement `status`, Phase-8 Golden `evals/`, manifest-checked remote spec sync, and process evidence (Rules 25–27, including the per-commit `Impact:` digest) (§4); V-Model lifecycle (§5); module-level DAG architecture (§6); anti-bloat test sobriety (`≤5` cases per requirement per layer, `CCN ≤ 3`, `≤500ms` unit cap, PBT, protected oracles, binary `VERIFIED`/`UNVERIFIED` verdict, redundant-case guard, `G-FORMAL` (L3, Module F only), `G-LINT` anti-slop static gate, brevity budget, graph-scoped iteration with whole-suite verdict) (§7); rootless `--network=none` container security (§8); Git workflow (§9); hygiene, test pruning by bounded mutation of disputed pairs only, and one-off task cleanup (§10); templates (§11); checklists (§12); profiles (§13); industry standard mappings (§14); residual boundaries (§15); and the 4-Gate Dynamic Upstream Agent Reasoning Protocol (§16).

**Latest changes:**
- **v1.5.0** (2026-12-10) · added: optional Module F (§3): TLA+ model checking and Lean proofs selected by triggers in a Formal Register (`F1`), bounded TLC runs and `sorry`-free, axiom-checked Lean builds (`F2–F3`), model-to-code conformance oracles (`F4`), protected statements with delegable proofs (`F5`), graph linkage and retirement (`F6`); `G-FORMAL` gate at L3; `formal/` files count as tests (`M13`).
- **v1.4.0** (2026-12-08) · added: Rule 27 in `G-PROCESS` (L2): `Impact:` trailer per commit that edits an existing capability, a helper it names, or a contract file, recomputed from the parent's graph; incoming impact query in every slice brief (A1, §11, §12); §7.8 graph-scoped iteration with whole-suite verdict.
- **v1.3.0** (2026-12-08) · changed: §10.2 pruning drops the whole-suite mutation score; bounded mutation dominance on disputed pairs only (footprint lines, two cases, mutant cap, time budget); whole-codebase mutation only as an owner-requested audit; `M5` mechanism aligned.

### E02 · General Purpose Evaluation Plan (`PURPOSE-EVALUATION-PLAN.md`)

**Current state:** Public Release **v1.5.0** (2026-12-10). Subordinate zero-remnant audit protocol (`PE1–PE12`) for verifying whether an existing project fulfills its stated purpose across 9 diagnostic dimensions (end-to-end golden evals, clone entropy, ghost code, resilience budgets, test signal-to-bloat ratio, security boundaries, and context/runtime cost, code erosion, and process fidelity), producing a single dated report and purging all temporary scaffolding upon closure.

**Latest changes:**
- **v1.5.0** (2026-12-10) · changed: aligned with spec `v1.5.0` (version references).
- **v1.4.0** (2026-12-08) · changed: aligned with spec `v1.4.0` (version references).
- **v1.3.0** (2026-12-08) · changed: aligned with spec `v1.3.0` (version references).

### E03 · Dynamic Telemetry & Adoption Kit (`releases-manifest.json`, `README.md`, `templates/`, `LICENSE`, `docs/ENGINEERING-AUDIT.md`)

**Current state:** `releases-manifest.json` exposes structured semantic release metadata, affected modules, and value propositions so remote AI agents can dynamically inspect and reason about specification updates (`Rule 23–24`). `templates/AGENTS.template.md` and `templates/BASE-CONFORMANCE.template.md` provide drop-in project onboarding for any tooling; the reference toolset `instrumentum-mechanicum` (v0.7.0) provides the executable gates of `L1–L3` for Python and its own ready-to-copy templates. `README.md` (English) and `README.es.md` (Spanish) document quickstart adoption and tag sealing.

**Latest changes:**
- **v1.5.0** (2026-12-10) · changed: manifest entry for `v1.5.0`; READMEs describe Module F and state that instrumentum v0.7.0 does not provide `G-FORMAL`; templates add Module F to the header, the Formal Register, `G-FORMAL`, `formal/**` in the tests category, and the formal-verification instruction.
- **v1.4.0** (2026-12-08) · changed: manifest entry for `v1.4.0`; READMEs reference instrumentum v0.7.0, `graph impact` and Rule 27; templates add the impact and scoped-iteration instructions and the impact brief field.
- **v1.3.0** (2026-12-08) · changed: manifest entry for `v1.3.0`; READMEs reference instrumentum v0.6.0 and `dominance`; templates bind the bounded-dominance budget.

## Retired Elements

None.
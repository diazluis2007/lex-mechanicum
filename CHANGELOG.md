# Base Technical Specification — Changelog

Policy (enforced on every edit per `M11` and `§10.1`):
- One section per active repository **element**, stating its verified **Current state** and at most the **3 most recent active changes** (newest first).
- Retired elements move to `Retired Elements` at the bottom as tombstones (`M13`).
- Full commit-level history is preserved in immutable annotated Git tags (`vMAJOR.MINOR.PATCH`).

State verified on 2026-12-08.

## Active Elements

### E01 · Base Technical Specification (`BASE-TECHNICAL-SPECIFICATION.md`)

**Current state:** Public Release **v1.2.0** (2026-12-08). Defines adoption header with declared `Level`, context-budgeted selective loading, proportional change tiers (`Class P/C/A`), automation maturity levels `L1–L3` (§0.8), and dynamic agent upgrade governance (§0); formal system vocabulary (§1); 16 universal commandments `M1–M16` (§2); 6 domain modules `S, I, A, O, D, T` (§3, including `A8` back-pressure loop, `A9` forward-pressure intake, optional `O6` flagged rollout); 26 automated verification rules covering `[req:ID]`/`[fn:ID]` tags, multi-layer clone detection (intent + AST Type-1/2/3 + MinHash + behavioral I/O probing), `[fl:ID]` span subgraphs with hybrid static+runtime production reachability, two-layer Project Graph (stored non-derivable `.jsonl` with `merge=union` + derived view), requirement `status`, Phase-8 Golden `evals/`, manifest-checked remote spec sync, and process evidence (Rules 25–26) (§4); V-Model lifecycle (§5); module-level DAG architecture (§6); anti-bloat test sobriety (`≤5` cases per requirement per layer, `CCN ≤ 3`, `≤500ms` unit cap, PBT, protected oracles, binary `VERIFIED`/`UNVERIFIED` verdict, redundant-case guard, `G-LINT` anti-slop static gate, brevity budget) (§7); rootless `--network=none` container security (§8); Git workflow (§9); hygiene, mutation-guided test pruning, and one-off task cleanup (§10); templates (§11); checklists (§12); profiles (§13); industry standard mappings (§14); residual boundaries (§15); and the 4-Gate Dynamic Upstream Agent Reasoning Protocol (§16).

**Latest changes:**
- **v1.2.0** (2026-12-08) · added: Redundant-Case Guard (§7.1; structural L2, executed-line footprint L3) with pruning by mutation dominance where a tool is bound, otherwise by the Verifier (§10.2); brevity budget per channel in `G-LINT` (§7.7); resolvable instruction references (`M12`) and zero loose files (`M13`) in `G-HYGIENE`; `G-PROCESS` with Rules 25–26 (§4.6).
- **v1.1.0** (2026-12-07) · changed: maturity levels `L1–L3`; graph stores only non-derivable records (`M12`) with union merge; acyclicity at module level; requirement `status`; per-requirement test budget; default tag granularity; Rule 3 no longer a hand-kept catalog; Rule 5c seeded probe; offline `verify` vs. networked `spec-sync`; added `G-LINT` anti-slop gate (§7.6), PR change evidence (§9.6), `A8` back-pressure loop, `A9` forward-pressure intake, optional `O6` flagged rollout, external sources as linked provenance (§10.1).
- **v1.0.0** (2026-12-05) · added: initial canonical public release unifying core commandments `M1–M16`, modules `S/I/A/O/D/T`, rules `1–24`, multi-dimensional test budgets, and dynamic upstream value-reasoning protocol.

### E02 · General Purpose Evaluation Plan (`PURPOSE-EVALUATION-PLAN.md`)

**Current state:** Public Release **v1.2.0** (2026-12-08). Subordinate zero-remnant audit protocol (`PE1–PE12`) for verifying whether an existing project fulfills its stated purpose across 9 diagnostic dimensions (end-to-end golden evals, clone entropy, ghost code, resilience budgets, test signal-to-bloat ratio, security boundaries, and context/runtime cost, code erosion, and process fidelity), producing a single dated report and purging all temporary scaffolding upon closure.

**Latest changes:**
- **v1.2.0** (2026-12-08) · changed: aligned with spec `v1.2.0` (Rules 1–26 in PE9, loose files in D3, redundant cases in D5); added D9 process fidelity.
- **v1.1.0** (2026-12-07) · changed: aligned with spec `v1.1.0` (per-requirement test budget in D5, level-aware graph grounding in PE9, audited level in report header); added D8 code erosion trend.
- **v1.0.0** (2026-12-05) · added: initial public release aligned with `BASE-TECHNICAL-SPECIFICATION.md` `v1.0.0` rules `1–24` and zero-remnant closure (`PE12`).

### E03 · Dynamic Telemetry & Adoption Kit (`releases-manifest.json`, `README.md`, `templates/`, `LICENSE`, `docs/ENGINEERING-AUDIT.md`)

**Current state:** `releases-manifest.json` exposes structured semantic release metadata, affected modules, and value propositions so remote AI agents can dynamically inspect and reason about specification updates (`Rule 23–24`). `templates/AGENTS.template.md` and `templates/BASE-CONFORMANCE.template.md` provide drop-in project onboarding for any tooling; the reference toolset `instrumentum-mechanicum` (v0.5.0) provides the executable gates of `L1–L3` for Python and its own ready-to-copy templates. `README.md` (English) and `README.es.md` (Spanish) document quickstart adoption and tag sealing.

**Latest changes:**
- **v1.2.0** (2026-12-08) · changed: manifest entry for `v1.2.0`; READMEs reference instrumentum v0.5.0; `templates/AGENTS.template.md` binds every instruction to a gate or `review-only` (Rule 25) and adds process, loose-file, redundancy, and brevity guardrails; `templates/BASE-CONFORMANCE.template.md` adds file categories, instruction sections, brevity ceilings, redundancy bindings, `G-PROCESS`, and their debt lists.
- **v1.2.0** (2026-12-07) · changed: READMEs present [`instrumentum-mechanicum`](https://github.com/diazluis2007/instrumentum-mechanicum) as the reference toolset (Appendix A gates → orders, recommended adoption commands); `templates/BASE-CONFORMANCE.template.md` starts with the same `Mandatory-Base` line as `AGENTS.md` (Rule 22, §16.2), maps `M1–M16` (§16.1) and gives instrumentum commands as examples; the specification text and its `SHA256` are unchanged.
- **v1.1.0** (2026-12-07) · changed: manifest entry for `v1.1.0`; templates gain `Level`, module list, graph layers, per-requirement budgets, anti-slop lint binding, back-pressure budget, flag registry, and level-tagged gate table; READMEs document levels and replace `verify --check-upstream` with `spec-sync --check`.

## Retired Elements

None.
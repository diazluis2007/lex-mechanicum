# Base Technical Specification — Changelog

Policy (each edit obeys `M11` and `§10.1`):
- Each active repository **element** has one section. The section states the verified **Current state** and a maximum of the **3 most recent active changes** (newest first).
- Retired elements move to `Retired Elements` at the bottom as tombstones (`M13`).
- Immutable annotated Git tags (`vMAJOR.MINOR.PATCH`) keep the full history of commits.
- This file is written in ASD-STE100 Simplified Technical English (§7.9).

State verified on 2026-12-10.

## Active Elements

### E01 · Base Technical Specification (`BASE-TECHNICAL-SPECIFICATION.md`)

**Current state:** Public Release **v1.6.0** (2026-12-10). The specification contains these parts:
- §0: The adoption header with the declared `Level`, context-budgeted selective load, proportional change tiers (`Class P/C/A`), automation maturity levels `L1–L3` (§0.8), and dynamic agent upgrade governance.
- §1: The formal system vocabulary. §2: 16 universal commandments `M1–M16`.
- §3: 7 domain modules `S, I, A, O, D, T, F`. They include the `A8` back-pressure loop, the `A9` forward-pressure intake, and the optional `O6` flagged rollout. Optional Module F adds formal verification with TLA+ and Lean (`F1–F6`).
- §4: 27 automated verification rules. They cover `[req:ID]` and `[fn:ID]` tags, and multi-layer clone detection (intent, AST Type-1/2/3, MinHash, behavioral I/O probes). They also cover `[fl:ID]` span subgraphs with static and runtime production reachability. They also cover the two-layer Project Graph, requirement `status`, Phase-8 Golden `evals/`, remote spec sync with a manifest check, and process evidence (Rules 25–27).
- §5: The V-Model lifecycle. §6: Module-level DAG architecture.
- §7: Anti-bloat test sobriety (`≤5` cases for each requirement in each layer, `CCN ≤ 3`, `≤500ms` unit cap, PBT, protected oracles, binary verdict, redundant-case guard). It also contains the `G-LINT` anti-slop gate, the brevity budget, graph-scoped iteration, and the controlled language and evidence rules (§7.9, `STE1–STE11`, `EV1–EV4`).
- §8–§16: Container security, Git workflow, hygiene and test pruning, templates, checklists, profiles, industry mappings, residual boundaries, and the 4-Gate Dynamic Upstream Agent Reasoning Protocol.
- Appendix A: The gates. Appendix B: The technical names of the specification.

**Latest changes:**
- **v1.6.0** (2026-12-10) · added: §7.9 controlled language (ASD-STE100 rules `STE1–STE11`) and evidence rules (`EV1–EV4`) in `G-LINT` and `G-HYGIENE`. Structure checks start at L1, and prohibited-synonym checks at L2. Review checks the vocabulary. Added §1 terms, Appendix B, and checklist, pathology, and boundary entries. Changed: the full text is rewritten in STE.
- **v1.5.0** (2026-12-10) · added: optional Module F (§3). TLA+ model checks and Lean proofs that triggers in a Formal Register select (`F1`). Bounded TLC runs, and Lean builds without `sorry` and with checked axioms (`F2–F3`). Model-to-code conformance oracles (`F4`), protected statements with delegable proofs (`F5`), graph links and retirement (`F6`). `G-FORMAL` gate at L3. `formal/` files are tests (`M13`).
- **v1.4.0** (2026-12-08) · added: Rule 27 in `G-PROCESS` (L2). An `Impact:` trailer on each commit that edits a current capability, a helper that it names, or a contract file. Verification calculates it again from the graph of the parent. An incoming impact query in each slice brief (A1, §11, §12). §7.8 graph-scoped iteration with a whole-suite verdict.

### E02 · General Purpose Evaluation Plan (`PURPOSE-EVALUATION-PLAN.md`)

**Current state:** Public Release **v1.6.0** (2026-12-10). A subordinate audit protocol with zero remnants (`PE1–PE12`). It verifies if a project does its stated purpose in 9 diagnostic dimensions, and it produces one dated report. When it closes, it removes all temporary scaffolding.
- Dimensions: end-to-end golden evals, clone entropy, ghost code, resilience budgets, and test signal-to-bloat ratio.
- Other dimensions: security boundaries, context and runtime cost, code erosion, and process fidelity.

**Latest changes:**
- **v1.6.0** (2026-12-10) · changed: rewritten in STE. Worker tables (PE4) and the report template use STE and Evidence Labels (§7.9). D9 also examines the controlled language.
- **v1.5.0** (2026-12-10) · changed: aligned with spec `v1.5.0` (version references).
- **v1.4.0** (2026-12-08) · changed: aligned with spec `v1.4.0` (version references).

### E03 · Dynamic Telemetry and Adoption Kit (`releases-manifest.json`, `README.md`, `templates/`, `LICENSE`, `docs/ENGINEERING-AUDIT.md`)

**Current state:**
- `releases-manifest.json` gives structured semantic release metadata, affected modules, and value propositions. Remote AI agents use it to examine updates of the specification (`Rule 23–24`).
- `templates/AGENTS.template.md` and `templates/BASE-CONFORMANCE.template.md` give drop-in project setup for all tools.
- The reference toolset `instrumentum-mechanicum` (v0.7.0) gives the executable gates of `L1–L3` for Python and its own templates. It does not give `G-FORMAL` or the controlled-language checks of §7.9.
- `README.md` (English) and `README.es.md` (Spanish) tell how to adopt the specification and how to seal tags. All English documents use STE. `README.es.md` is the only document outside STE.

**Latest changes:**
- **v1.6.0** (2026-12-10) · changed: manifest entry for `v1.6.0`. The templates add the controlled-language instruction, the Project Word List bindings, and the §7.9 debt list. The READMEs describe §7.9. All English documents are rewritten in STE, also `docs/ENGINEERING-AUDIT.md`.
- **v1.5.0** (2026-12-10) · changed: manifest entry for `v1.5.0`. The READMEs describe Module F and tell that instrumentum v0.7.0 does not give `G-FORMAL`. The templates add Module F to the header, the Formal Register, `G-FORMAL`, `formal/**` in the tests category, and the formal-verification instruction.
- **v1.4.0** (2026-12-08) · changed: manifest entry for `v1.4.0`. The READMEs cite instrumentum v0.7.0, `graph impact`, and Rule 27. The templates add the impact and scoped-iteration instructions and the impact field of the brief.

## Retired Elements

None.

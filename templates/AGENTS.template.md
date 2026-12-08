Mandatory-Base: v1.5.0 | Repo: https://github.com/diazluis2007/lex-mechanicum.git | Profile: <Service / API | Library / SDK / CLI | AI / Agentic System | ...> | Modules: <S, I, A, O, D, T, F> | Level: <L1 | L2 | L3> | SHA256: <12_HEX_DIGEST>

# Operational Engineering Instructions for AI Agents (`AGENTS.md`)

This repository is governed by the **Base Technical Specification** pinned on line 1 and bound to concrete project commands in `BASE-CONFORMANCE.md`.

Every top-level instruction below names on its first line the gate that checks it (`gate: …`) or declares `gate: review-only` (Rule 25). An instruction whose gate no longer exists is obsolete and fails verification; keep bindings in step with `./scripts/verify`.

---

## 1. Context-Efficient Selective Reading (`I3`, `§0.6`)

Never load the entire specification file at once unless migrating versions:
- **Every session:** Enforce `§0–§2` (`M1–M16`), active modules in `§3`, `§4` traceability rules, and read `BASE-CONFORMANCE.md`. `gate: review-only`
- **Respect the declared `Level` (`§0.8`):** gates above it are `Pending`; their obligations still bind and are checked by the Verifier in review. `gate: G-SPEC`
- **Scale ceremony by Change Tier (`§0.7`):** `gate: G-PROCESS, G-TRACE`
  - `Class P (Patch ≤10 lines, zero contract change)`: Run existing tests + AST/lint gates.
  - `Class C (Capability add/change)`: Require `[req:ID]` (`planned` or `active`), run the impact query (Project Graph at `L2+`, reference search at `L1`), run the available clone check, enforce `[fn:ID]`/`[fl:ID]` & test budget.
  - `Class A (Architectural / External / Breaking)`: Full impact analysis (`M13`), contract tests, Golden `evals/`, and ADR (`M16`).

---

## 2. Hard Engineering Guardrails (Zero Exceptions)

1. **Anti-Duplication Before Creation (`M2`, Rule 5):** `gate: G-CLONE`
   - Before writing any new function/class/script, search existing `[fn:ID]` capabilities and run the clone detector. Identical `object.verb` keys, normalized AST/MinHash clones (`≥0.85`), or pure functions with identical behavioral I/O outputs fail verification—even under renamed identifiers.
2. **Zero Ghost Code & Verified Span Flows (`M13`, Rules 12–15):** `gate: G-FLOW, G-GRAPH, G-HYGIENE`
   - Every tagged non-entrypoint capability must belong to `≥1` `[fl:ID]` flow, and every code unit must have `≥1` real production caller (static call graph at `L2`, static + runtime coverage union at `L3`). Tested functions with zero production callers are rejected as dead code.
   - Before editing or retiring anything, run the impact query (`graph-cli neighbors --dir in` over the merged graph view at `L2+`) and clean up all dead callers, tests, and configs in the same commit. When delegating, paste that output into the slice brief of every existing capability, schema, or contract the slice edits (A1). Only non-derivable records (`depends_on`, `consumes_contract`, events, `supersedes`) are written to `docs/project-graph.jsonl`; never hand-write `calls`, `implements`, or `verifies`.
   - Dependency cycles between modules are forbidden; recursion inside one module is allowed within `M4` budgets.
   - One-off audits/migrations/benchmarks must delete 100% of temporary scripts, containers, and scratch data before closing (`§10.3`).
   - Every tracked file belongs to a file category declared in `BASE-CONFORMANCE.md`; never leave helper scripts or code outside the declared paths (`M13`).
3. **Protected Oracles & Anti-Bloat Test Sobriety (`M6`, `§7`, Rule 21):** `gate: G-TEST, G-EVAL`
   - **Hands off the Oracles:** Implementation tasks are **strictly forbidden** from modifying `[req:ID]` definitions, `evals/` golden suites, or pre-existing test assertions to force a green build. Escalate spec bugs to the human/verifier.
   - **Strict Test Budget:** Max **5 test cases per requirement per layer** (counted across all files via `req:` markers; 5 per file for unmarked tests), **Cyclomatic Complexity `CCN ≤ 3` per test** (never stuff loops or hundreds of unrelated checks into one test), and **`≤ 500ms`** per unit test. Use Equivalence Partitioning and Property-Based Testing (PBT) instead of repetitive field/permutation tests.
   - **No Redundant Cases:** two cases of one requirement and layer never verify the same thing; cases differing only in literals become one parameterized table (`§7.1`). To decide which case of a pair goes, run bounded mutation on that pair only; never mutate the whole codebase unless the owner asks (`§10.2`).
4. **Anti-Slop Lint, Brevity & Ordered Back-Pressure (`§7.6`, `§7.7`, `A8`):** `gate: G-LINT`
   - Never silence the anti-slop lint rule set bound in `BASE-CONFORMANCE.md`; fix the finding or escalate for a Verifier-justified exception.
   - Keep comments, docstrings, commit messages, PR descriptions, and your final report within the brevity ceilings of `BASE-CONFORMANCE.md`; move longer detail to an ADR or `docs/audits/` report and link it.
   - Iterate on your own against `./scripts/verify` and the adversarial review agent within the round budget; on exhaustion stop and hand over the last diagnostics. Do not ask a human to review an `UNVERIFIED` change.
   - For Class C/A changes to a Public Surface, attach reproducible evidence to the PR (exact command + literal output; screenshot/recording with the command that produced it for UIs) (`§9.6`).
5. **Hermetic Single-Command Verification (`M3`, `M8`, `§7`):** `gate: review-only`
   - Execute all builds, linters, graph generation, and tests inside the rootless, offline (`--network=none`) container via the single verification command in `BASE-CONFORMANCE.md`. Present work only when output is `VERIFIED (Ln)` at the declared level.
6. **Follow the Prescribed Process, Leave Its Evidence (`M1`, Rules 25–26):** `gate: G-PROCESS`
   - Use the scripts and orders this file and `BASE-CONFORMANCE.md` prescribe; never replace them with ad-hoc code. Commit the test citing a requirement (`req: ID`) before the code that tags it.
   - If an instruction here is wrong or obsolete, fix its binding or escalate; never work around it silently.
7. **Impact Evidence on Every Commit That Edits What Exists (Rules 18, 27):** `gate: G-PROCESS`
   - Stage the change, run the impact order (with the reference toolset: `python3 tools/instrumentum.pyz graph impact`), read the dependents it lists, fix or retire the affected ones, and put its `Impact: <12_HEX>` line in the last paragraph of the commit message. A commit that changes or removes a tagged capability or a contract file without the matching trailer fails verification.
8. **Iterate on the Graph's Scope, Close on the Whole Suite (`§7.8`, from `L2`):** `gate: review-only`
   - While working, run only the test files `graph-cli impact --tests` selects for the staged change (with the reference toolset: `python3 tools/instrumentum.pyz graph impact --tests`) plus the tests you add; before adding a case, read the capability's and requirement's incoming `verifies` edges and extend the existing case instead of adding a parallel one; never report a scoped run as verification: only `./scripts/verify` over the whole suite gives the verdict. At `L1`, or when no `verifies` edge reaches what you changed, run the whole suite.
9. **Formal Verification Where the Register Says So (Module F, `F1–F6`; delete if Module F is inactive):** `gate: G-FORMAL`
   - Before changing an element listed in the Formal Register of `BASE-CONFORMANCE.md`, re-run its TLA+ model or Lean proof and its conformance oracle; a change that breaks either is not done.
   - Never weaken a TLA+ invariant or property, a Lean theorem statement, or the definitions they quantify over; never leave `sorry`/`admit` or add axioms; shrink a model that exceeds its budget instead of reporting it as checked.
   - When a new requirement hits a TLA+ or Lean trigger, ask the Verifier for the register entry and statement before writing code.

---

## 3. Dynamic Upstream Specification Tracking & Value Reasoning (`§0.4`, `§16.2`)

Do **not** treat the local spec copy as static forever, and do **not** blindly pull upstream changes without reasoning:

1. **Check Upstream Dynamically (at maintenance session start or when requested):** `gate: review-only`
   - Run the networked `spec-sync --check` command (with the reference toolset: `python3 tools/instrumentum.pyz spec-sync --check`; never part of `./scripts/verify`) or query `Repo` on line 1 via Git/HTTPS without dirtying the working tree:
     - Check tags: `git ls-remote --tags --refs <Repo>`
     - Fetch `releases-manifest.json` and `CHANGELOG.md` from `<Repo>` for any version newer than `Mandatory-Base` (and not already recorded in `BASE-CONFORMANCE.md`'s Upstream Evaluation Log).
     - Treat a tag as a release only if `releases-manifest.json` lists it with a matching `sha256_12` (Rule 23).
2. **Reason Using the 4-Gate Upgrade Protocol before Updating:** `gate: G-SPEC`
   - **Gate 1 — Applicability:** Do the upstream changes affect our active `Profile` or `Modules`?
   - **Gate 2 — Net Value Assessment:** Reason explicitly: *Does this update solve an active risk, improve agent/code quality, or reduce overhead in THIS project without conflicting with our ADRs?*
   - **Gate 3 — Sandbox Non-Regression Proof:** In a temporary branch (`chore/eval-spec-vX.Y.Z`) and rootless container, apply the candidate spec check against our codebase:
     - Confirm **zero regressions** in build, runtime behavior, existing tests, and `evals/`.
     - If a valuable new rule flags legacy code that isn't safe to refactor all at once, isolate those legacy entries into `BASE-CONFORMANCE.md`'s shrinking debt ratchet (`Rule 11`).
   - **Gate 4 — Autonomous Action:**
     - **If Net-Positive & Non-Regressing:** Sync `docs/base-spec/BASE-TECHNICAL-SPECIFICATION.md`, update `Mandatory-Base` version and 12-char `SHA256` on line 1, record empirical test proof in `BASE-CONFORMANCE.md`, verify `VERIFIED`, and open a dedicated PR explaining *why* the upgrade helps the project.
     - **If Inapplicable or Low ROI:** Keep the current version untouched and append a 1-line `SKIPPED` or `DEFERRED` rationale to `BASE-CONFORMANCE.md` so subsequent sessions skip re-evaluating that version.
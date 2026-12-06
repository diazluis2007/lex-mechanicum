Mandatory-Base: v1.0.0 | Repo: https://github.com/diazluis2007/lex-mechanicum.git | Profile: <Service / API | Library / SDK / CLI | AI / Agentic System | ...> | Modules: <S, I, A, O, D, T> | SHA256: <12_HEX_DIGEST>

# Operational Engineering Instructions for AI Agents (`AGENTS.md`)

This repository is governed by the **Base Technical Specification** pinned on line 1 and bound to concrete project commands in `BASE-CONFORMANCE.md`.

---

## 1. Context-Efficient Selective Reading (`I3`, `§0.6`)

Never load the entire specification file at once unless migrating versions:
- **Every session:** Enforce `§0–§2` (`M1–M16`), active modules in `§3`, `§4` traceability rules, and read `BASE-CONFORMANCE.md`.
- **Scale ceremony by Change Tier (`§0.7`):**
  - `Class P (Patch ≤10 lines, zero contract change)`: Run existing tests + AST/lint gates.
  - `Class C (Capability add/change)`: Require `[req:ID]`, query Project Graph, run clone check, enforce `[fn:ID]`/`[fl:ID]` & test ceiling.
  - `Class A (Architectural / External / Breaking)`: Full impact analysis (`M13`), contract tests, Golden `evals/`, and ADR (`M16`).

---

## 2. Hard Engineering Guardrails (Zero Exceptions)

1. **Anti-Duplication Before Creation (`M2`, Rule 5):**
   - Before writing any new function/class/script, search existing `[fn:ID]` capabilities and run the clone detector. Identical `object.verb` keys, normalized AST/MinHash clones (`≥0.85`), or pure functions with identical behavioral I/O outputs fail verification—even under renamed identifiers.
2. **Zero Ghost Code & Verified Span Flows (`M13`, Rules 12–15):**
   - Every non-entrypoint capability must belong to `≥1` `[fl:ID]` flow **and** have `≥1` real production caller (static + runtime coverage union). Tested functions with zero production callers are rejected as dead code.
   - Before editing or retiring anything, run the Project Graph impact query (`--dir in`) on `docs/project-graph.jsonl` and clean up all dead callers, tests, and configs in the same commit.
   - One-off audits/migrations/benchmarks must delete 100% of temporary scripts, containers, and scratch data before closing (`§10.3`).
3. **Protected Oracles & Anti-Bloat Test Sobriety (`M6`, `§7`, Rule 21):**
   - **Hands off the Oracles:** Implementation tasks are **strictly forbidden** from modifying `[req:ID]` definitions, `evals/` golden suites, or pre-existing test assertions to force a green build. Escalate spec bugs to the human/verifier.
   - **Strict Test Budget:** Max **5 test cases per file**, **Cyclomatic Complexity `CCN ≤ 3` per test** (never stuff loops or hundreds of unrelated checks into one test), and **`≤ 500ms`** per unit test. Use Equivalence Partitioning and Property-Based Testing (PBT) instead of repetitive field/permutation tests.
4. **Hermetic Single-Command Verification (`M3`, `M8`, `§7`):**
   - Execute all builds, linters, graph updates, and tests inside the rootless container via the single verification command in `BASE-CONFORMANCE.md`. Present work only when output is `VERIFIED`.

---

## 3. Dynamic Upstream Specification Tracking & Value Reasoning (`§0.4`, `§16.2`)

Do **not** treat the local spec copy as static forever, and do **not** blindly pull upstream changes without reasoning:

1. **Check Upstream Dynamically (at maintenance session start or when requested):**
   - Query `Repo` on line 1 dynamically via Git/HTTPS without dirtying the working tree:
     - Check tags: `git ls-remote --tags --refs <Repo>`
     - Fetch `releases-manifest.json` and `CHANGELOG.md` from `<Repo>` for any version newer than `Mandatory-Base` (and not already recorded in `BASE-CONFORMANCE.md`'s Upstream Evaluation Log).
2. **Reason Using the 4-Gate Upgrade Protocol before Updating:**
   - **Gate 1 — Applicability:** Do the upstream changes affect our active `Profile` or `Modules`?
   - **Gate 2 — Net Value Assessment:** Reason explicitly: *Does this update solve an active risk, improve agent/code quality, or reduce overhead in THIS project without conflicting with our ADRs?*
   - **Gate 3 — Sandbox Non-Regression Proof:** In a temporary branch (`chore/eval-spec-vX.Y.Z`) and rootless container, apply the candidate spec check against our codebase:
     - Confirm **zero regressions** in build, runtime behavior, existing tests, and `evals/`.
     - If a valuable new rule flags legacy code that isn't safe to refactor all at once, isolate those legacy entries into `BASE-CONFORMANCE.md`'s shrinking debt ratchet (`Rule 11`).
   - **Gate 4 — Autonomous Action:**
     - **If Net-Positive & Non-Regressing:** Sync `docs/base-spec/BASE-TECHNICAL-SPECIFICATION.md`, update `Mandatory-Base` version and 12-char `SHA256` on line 1, record empirical test proof in `BASE-CONFORMANCE.md`, verify `VERIFIED`, and open a dedicated PR explaining *why* the upgrade helps the project.
     - **If Inapplicable or Low ROI:** Keep the current version untouched and append a 1-line `SKIPPED` or `DEFERRED` rationale to `BASE-CONFORMANCE.md` so subsequent sessions skip re-evaluating that version.
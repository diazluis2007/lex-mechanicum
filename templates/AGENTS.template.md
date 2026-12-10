Mandatory-Base: v1.6.0 | Repo: https://github.com/diazluis2007/lex-mechanicum.git | Profile: <Service / API | Library / SDK / CLI | AI / Agentic System | ...> | Modules: <S, I, A, O, D, T, F> | Level: <L1 | L2 | L3> | SHA256: <12_HEX_DIGEST>

# Operational Engineering Instructions for AI Agents (`AGENTS.md`)

The **Base Technical Specification** on line 1 governs this repository. `BASE-CONFORMANCE.md` binds it to the commands of the project.

Each top-level instruction below names on its first line the gate that checks it (`gate: …`), or it declares `gate: review-only` (Rule 25). An instruction whose gate does not exist is obsolete, and verification fails. Keep the bindings in step with `./scripts/verify`.

This file is written in ASD-STE100 Simplified Technical English (§7.9). Write your own text in the same controlled language.

---

## 1. Context-Efficient Selective Reading (`I3`, `§0.6`)

Do not load the full specification file at one time. The only exception is a version migration:
- **Each session:** Enforce `§0–§2` (`M1–M16`), the active modules in `§3`, the `§4` traceability rules, and `§7.9`. Read `BASE-CONFORMANCE.md`. `gate: review-only`
- **Obey the declared `Level` (`§0.8`):** Gates above the level are `Pending`. Their obligations still apply, and the Verifier checks them in review. `gate: G-SPEC`
- **Scale the process to the Change Tier (`§0.7`):** `gate: G-PROCESS, G-TRACE`
  - `Class P (Patch ≤10 lines, zero contract change)`: Run the current tests and the AST and lint gates.
  - `Class C (Capability add/change)`: Make sure that a `[req:ID]` exists (`planned` or `active`). Run the impact query (Project Graph at `L2+`, reference search at `L1`) and the available clone check. Enforce `[fn:ID]` and `[fl:ID]` and the test budget.
  - `Class A (Architectural / External / Breaking)`: Do a full impact analysis (`M13`), contract tests, Golden `evals/`, and an ADR (`M16`).

---

## 2. Hard Engineering Guardrails (Zero Exceptions)

1. **Anti-Duplication Before Creation (`M2`, Rule 5):** `gate: G-CLONE`
   - Before you write a new function, class, or script, search the current `[fn:ID]` capabilities and run the clone detector.
   - These conditions make verification fail, also with renamed identifiers:
     - The same `object.verb` key.
     - Normalized AST or MinHash clones (`≥0.85`).
     - Pure functions with the same behavioral I/O outputs.
2. **Zero Ghost Code and Verified Span Flows (`M13`, Rules 12–15):** `gate: G-FLOW, G-GRAPH, G-HYGIENE`
   - Each tagged capability that is not an entrypoint must belong to `≥1` `[fl:ID]` flow. Each code unit must have `≥1` real production caller (static call graph at `L2`, static and runtime coverage union at `L3`). Verification rejects tested functions with zero production callers as dead code.
   - Before you edit or retire an element, run the impact query (`graph-cli neighbors --dir in` on the merged graph view at `L2+`). Remove all dead callers, tests, and configs in the same commit.
   - When you delegate, put that query output into the slice brief of each current capability, schema, or contract that the slice edits (A1).
   - Write only non-derivable records (`depends_on`, `consumes_contract`, events, `supersedes`) to `docs/project-graph.jsonl`. Never write `calls`, `implements`, or `verifies` by hand.
   - Dependency cycles between modules are prohibited. Recursion in one module is permitted in the budgets of `M4`.
   - When you close a one-off audit, migration, or benchmark, delete 100% of its temporary scripts, containers, and scratch data (`§10.3`).
   - Each tracked file belongs to a file category that `BASE-CONFORMANCE.md` declares. Never leave helper scripts or code outside the declared paths (`M13`).
3. **Protected Oracles and Anti-Bloat Test Sobriety (`M6`, `§7`, Rule 21):** `gate: G-TEST, G-EVAL`
   - **Do not touch the oracles:** Implementation tasks must not change `[req:ID]` definitions, `evals/` golden suites, or current test assertions to get a green build. Send defects of the specification to the human or the Verifier.
   - **Strict test budget:** A maximum of **5 test cases for each requirement in each layer**. The count uses the `req:` markers in all files, or 5 for each file for tests without a marker. Each test has a **Cyclomatic Complexity `CCN ≤ 3`** and runs in **`≤ 500ms`**. Do not put loops or hundreds of unrelated checks into one test.
   - Use Equivalence Partitioning and Property-Based Testing (PBT). Do not write repetitive tests for each field or permutation.
   - **No redundant cases:** Two cases of one requirement and layer must not verify the same thing. Cases that are different only in literals become one parameterized table (`§7.1`).
   - To decide which case of a pair to remove, run bounded mutation on that pair only. Never mutate the whole codebase, unless the owner requests it (`§10.2`).
4. **Anti-Slop Lint, Brevity, and Ordered Back-Pressure (`§7.6`, `§7.7`, `A8`):** `gate: G-LINT`
   - Never disable the anti-slop lint rule set that `BASE-CONFORMANCE.md` binds. Fix the finding, or ask the Verifier for a justified exception.
   - Keep comments, docstrings, commit messages, PR descriptions, and your final report in the brevity ceilings of `BASE-CONFORMANCE.md`. Move longer detail to an ADR or a `docs/audits/` report, and link it.
   - Iterate without help against `./scripts/verify` and the adversarial review agent, in the round budget. When the budget is empty, stop and give the last diagnostics. Do not ask a human to review an `UNVERIFIED` change.
   - For Class C and Class A changes to a Public Surface, attach reproducible evidence to the PR (`§9.6`). Give the exact command and its literal output. For user interfaces, give a screenshot or recording with the command that produced it.
5. **Hermetic Single-Command Verification (`M3`, `M8`, `§7`):** `gate: review-only`
   - Execute all builds, linters, graph generation, and tests in the rootless offline (`--network=none`) container. Use the single verification command of `BASE-CONFORMANCE.md`. Show your work only when the output is `VERIFIED (Ln)` at the declared level.
6. **Follow the Prescribed Process, Leave Its Evidence (`M1`, Rules 25–26):** `gate: G-PROCESS`
   - Use the scripts and commands that this file and `BASE-CONFORMANCE.md` prescribe. Never replace them with ad-hoc code.
   - Commit the test that cites a requirement (`req: ID`) before the code that tags it.
   - If an instruction here is wrong or obsolete, fix its binding or tell the owner. Never go around it silently.
7. **Impact Evidence on Each Commit That Edits What Exists (Rules 18, 27):** `gate: G-PROCESS`
   - Stage the change. Run the impact command (with the reference toolset: `python3 tools/instrumentum.pyz graph impact`). Read the dependents that it lists, and fix or retire the affected ones.
   - Put its `Impact: <12_HEX>` line in the last paragraph of the commit message. A commit that changes or removes a tagged capability or a contract file without the correct trailer makes verification fail.
8. **Iterate on the Scope of the Graph, Close on the Whole Suite (`§7.8`, from `L2`):** `gate: review-only`
   - During your work, run only the test files that `graph-cli impact --tests` selects for the staged change, and the tests that you add. With the reference toolset, the command is `python3 tools/instrumentum.pyz graph impact --tests`.
   - Before you add a case, read the incoming `verifies` edges of the capability and of the requirement. Extend the current case. Do not add a parallel case.
   - Never report a scoped run as verification. Only `./scripts/verify` on the whole suite gives the verdict. At `L1`, or when no `verifies` edge reaches the changed element, run the whole suite.
9. **Formal Verification Where the Register Requires It (Module F, `F1–F6`, delete this item if Module F is not active):** `gate: G-FORMAL`
   - Before you change an element in the Formal Register of `BASE-CONFORMANCE.md`, run its TLA+ model or Lean proof and its conformance oracle again. If the change breaks one of them, the change is not complete.
   - Never make a TLA+ invariant or property, a Lean theorem statement, or the definitions that they quantify over weaker.
   - Never leave `sorry` or `admit`, and never add axioms. If a model is too large for its budget, make it smaller. Never report it as checked.
   - If a new requirement hits a TLA+ or Lean trigger, stop before you write code. Ask the Verifier for the register entry and the statement.
10. **Controlled Language and Evidence (`§7.9`):** `gate: G-LINT, G-HYGIENE`
    - Write all English prose in ASD-STE100: requirements, documents, comments, commits, PR descriptions, and reports. Use a maximum of 20 words in an instruction and 25 words in a descriptive sentence. Write one instruction in each sentence, in the active voice.
    - Use simple words that STE approves, and the technical names of the Project Word List. Give each term one meaning. Never use a prohibited synonym.
    - Do not use hedge words (`should`, `might`, `could`, `may`, `probably`, `just`, `very`, and the others of the list). Write the obligation, the ability, or the measured value.
    - Give a source for each statement of fact. A source is a command with its output, a `path:line`, an ID, a commit SHA, or a URL. If you have no source, write `[inferred: <source>]` or `[unknown]`. Never estimate an unknown value.
    - Write only the paths, commands, flags, IDs, versions, and numbers that you read or produced. Mark statements of other agents or documents `[reported: <source>]` until you reproduce them.
    - Write your final report and PR descriptions with only these sections: `Result`, `Evidence`, `Open items`, and `Decisions needed` (only when a decision is necessary). Do not add greetings, summaries of the request, or offers of more work.

---

## 3. Dynamic Upstream Specification Tracking and Value Reasoning (`§0.4`, `§16.2`)

Do **not** use the local copy of the specification as a static file always. Do **not** pull upstream changes without an evaluation:

1. **Check Upstream Dynamically (at the start of a maintenance session or on request):** `gate: review-only`
   - Run the networked `spec-sync --check` command. With the reference toolset, the command is `python3 tools/instrumentum.pyz spec-sync --check`. It is never part of `./scripts/verify`.
   - As an alternative, query `Repo` on line 1 through Git or HTTPS, and do not change the working tree:
     - Check the tags: `git ls-remote --tags --refs <Repo>`
     - Get `releases-manifest.json` and `CHANGELOG.md` from `<Repo>` for each version that is newer than `Mandatory-Base`. Ignore versions that the Upstream Evaluation Log of `BASE-CONFORMANCE.md` already records.
     - A tag is a release only if `releases-manifest.json` lists it with a `sha256_12` that agrees (Rule 23).
2. **Use the 4-Gate Upgrade Protocol before an Update:** `gate: G-SPEC`
   - **Gate 1 — Applicability:** Do the upstream changes apply to our active `Profile` or `Modules`?
   - **Gate 2 — Net Value Assessment:** Answer explicitly: *Does this update remove an active risk, make agent or code quality better, or decrease the cost in THIS project? Does it agree with our ADRs?*
   - **Gate 3 — Sandbox Non-Regression Proof:** In a temporary branch (`chore/eval-spec-vX.Y.Z`) and a rootless container, apply the candidate check to our codebase:
     - Confirm **zero regressions** in the build, the runtime behavior, the current tests, and `evals/`.
     - A useful new rule can flag legacy code that is not safe to change at one time. Put those legacy entries into the debt ratchet of `BASE-CONFORMANCE.md` (`Rule 11`).
   - **Gate 4 — Autonomous Action:**
     - **If the value is positive and there is no regression:** Synchronize `docs/base-spec/BASE-TECHNICAL-SPECIFICATION.md`. Update the `Mandatory-Base` version and the 12-character `SHA256` on line 1. Record the empirical test proof in `BASE-CONFORMANCE.md`, and verify `VERIFIED`. Open a dedicated PR that tells *why* the upgrade helps the project.
     - **If the change does not apply or its value is low:** Do not change the current version. Add a 1-line `SKIPPED` or `DEFERRED` reason to `BASE-CONFORMANCE.md`. Thus the next sessions do not evaluate that version again.

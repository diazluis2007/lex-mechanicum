# Base Technical Specification (`v1.6.0`)

🌐 **English** · [Español](./README.es.md)

**Deterministic Systems Engineering and Quality Governance for Software Development with AI Agents.**

This is an open engineering standard that does not depend on a technology. With it, AI coding agents (`Claude Code`, `Codex`, `Cursor`, `Windsurf`, custom multi-agent orchestrators) and human engineers can build, change, and maintain production systems **without architectural decay**.

This repository is written in ASD-STE100 Simplified Technical English (STE), the controlled language that the specification makes mandatory for agent prose (§7.9). The Spanish README is the only exception.

---

## Why Does This Specification Exist?

With default prompts, AI coding agents complete the local task immediately, and the global health of the system decreases. They frequently cause **six severe failure modes**:

1. **Silent Semantic and Structural Duplication:** Agents write new functions and do not use the functions that exist. They hide the clones with renamed variables, different comments, or a different syntax.
2. **Purpose Drift:** Agents satisfy narrow unit mocks, but they break end-to-end business invariants or forget why the project exists.
3. **Ghost Code and Dead Artifacts:** Functions look clean, and their unit tests pass, but they have **zero production callers**. Abandoned one-off migration and audit scripts stay in the tree.
4. **Architectural Blindness:** Agents edit shared contracts and do not know the transitive callers. This causes complex flows and silent regressions.
5. **Runaway Test Bloat and Oracle Tampering:** Agents generate thousands of slow permutation tests (one for each struct field or array item). They put hundreds of assertions into large loops, or they edit tests that fail to get a green badge.
6. **Rambling and Invented Prose:** Agents write long, hedged reports and documents. They cite paths, numbers, and results that they did not read or produce.

### How `v1.6.0` Solves Them with Proven Industry Standards

- **Adoption in Levels (§0.8):** Start at `L1` (spec hash, test budgets, protected oracles, secrets, zero clutter, controlled language) with one small script. Then go up to `L2` (traceability, project graph, golden evals, prohibited synonyms) and `L3` (AST and behavioral clones, runtime span audit). Each verdict states its level: `VERIFIED (L1)`.
- **3-Layer Anti-Duplication Gate (Rule 5):** It combines the canonical `object.verb` taxonomy, **AST Type-1/2/3 and MinHash token clone detection**, and **Behavioral I/O vector probes** on pure functions.
- **Hybrid Dead-Code and Span Flow Audit (Rules 12–15):** Static call graphs (LSP or Tree-sitter) and runtime coverage make sure that **each capability has real production callers**. The audit also examines end-to-end `[fl:ID]` spans (OpenTelemetry model), and it prohibits internal mocks.
- **Anti-Slop Lint and Ordered Back-Pressure (§7.6, `A8`, §9.6):** A pinned rule set for each language rejects low-evidence AI patterns. It runs offline in `verify` from `L1`. Agents iterate against deterministic gates and an adversarial review agent, in a round budget. Before a human review, they attach reproducible evidence (command and literal output, screenshots for user interfaces).
- **Protected Oracles and Executable Golden Evals (`M6`, Rule 21):** `Producer ≠ Verifier` is strict. Git diff guards prevent implementation slices from changes to requirements, current tests, or the Phase-8 `evals/` golden dataset.
- **Mathematically Sober Test Budgets (§7):** The specification enforces **Equivalence Partitioning and Property-Based Testing (PBT)**. It has a hard limit of **`≤ 5` test cases for each requirement in each test layer**. The count includes all files, so more files give no more budget. It also enforces **Cyclomatic Complexity `CCN ≤ 3`** and **`≤ 500ms`** for each unit test.
- **Impact Radar with Zero Tokens (Rules 16–20):** A two-layer **Project Interdependency Graph**:
  - Only non-derivable edges (contracts, external dependencies, events) are committed, as canonical `.jsonl` with `merge=union`. Tools derive calls, implementations, and verifications from source on demand.
  - Agents query it through a CLI (`incoming` or `outgoing` blast radius) before they touch code, and they put the result into each slice brief.
  - During work, agents run only the tests that the graph selects, and they read the current coverage before they add cases. The verdict always comes from the whole suite (§7.8).
  - Dependency cycles between modules are prohibited.
- **Process Evidence, Brevity, and Redundant Tests (§4.6, §7.1, §7.7):**
  - Each `AGENTS.md` instruction names the gate that checks it, or it is declared review-only. The test that cites a requirement is committed before the code (Rules 25–26).
  - Each commit that edits a current capability or contract carries the digest of its dependents list (Rule 27).
  - Each tracked file belongs to a declared category, and each cited path or ID exists (`M12`, `M13`).
  - Comments, commits, PRs, and agent reports have length ceilings.
  - The guard flags test cases with the same structure (L2) or the same executed lines (L3) as redundant. Mutation of only the lines that the two cases ran decides a disputed pair, in a budget. Mutation of the whole codebase occurs only when the owner requests it (§10.2).
- **Optional Formal Verification (Module F, `F1–F6`):** Sampled tests are known to miss some defects: interleavings of concurrent actors, and universal properties over inputs without limit. For these defects, a Formal Register selects elements for bounded TLA+ model checks or Lean proofs without `sorry`. The Verifier writes the protected statements, and the proofs can be delegated. A conformance oracle connects each model to the shipped code (`G-FORMAL`, L3).
- **Controlled Language and Evidence (§7.9):** All English prose of agents obeys ASD-STE100 Simplified Technical English. Sentences have a maximum of 20 words (instructions) or 25 words (descriptions). The verb forms and the vocabulary are limited, each term has one meaning, and hedge words are prohibited.
  - Each statement of fact has a source or an Evidence Label (`[inferred: …]`, `[reported: …]`, `[unknown]`). Agent reports and PR descriptions have a fixed structure (`Result`, `Evidence`, `Open items`, `Decisions needed`). Scripts check the structure from `L1`, and prohibited synonyms against a Project Word List from `L2`. Review checks the vocabulary.
- **Dynamic Remote Spec Tracking and Value Reasoning (§0.4, §16.2):** Agents query this repository for new releases. Before they propose an upgrade, they run a **4-Gate Non-Regression and Value Reasoning Protocol** in a sandbox.

---

## Repository Structure

| File | Description |
|---|---|
| [`BASE-TECHNICAL-SPECIFICATION.md`](./BASE-TECHNICAL-SPECIFICATION.md) | **Normative Core (`v1.6.0`):** Maturity Levels (`L1–L3`), Commandments `M1–M16`, Change Tiers (`Class P/C/A`), Modules (`S, I, A, O, D, T, F`), Rules `1–27`, Controlled Language `STE1–STE11` and `EV1–EV4`, V-Lifecycle, Test Budgets, and Dynamic Sync Protocol. |
| [`PURPOSE-EVALUATION-PLAN.md`](./PURPOSE-EVALUATION-PLAN.md) | **Zero-Clutter Audit Standard (`v1.6.0`):** Rules `PE1–PE12`. They evaluate if a project does its real purpose, and they remove the temporary audit scaffolding after the audit. |
| [`releases-manifest.json`](./releases-manifest.json) | A machine-readable release feed. AI agents read it (`Rule 23`) to examine version hashes, affected modules, and the value of an upgrade without a clone of the full history. |
| [`templates/AGENTS.template.md`](./templates/AGENTS.template.md) | A root instruction file (`AGENTS.md`) that is ready to copy. It configures selective context load, hard guardrails, the controlled language, and the autonomous evaluation of the remote specification. |
| [`templates/BASE-CONFORMANCE.template.md`](./templates/BASE-CONFORMANCE.template.md) | The conformance manifest of each project (§16). It binds stack commands, closed vocabularies, the Project Word List, debt ratchets that only decrease, and the Upstream Spec Evaluation Log. |
| [`README.es.md`](./README.es.md) | The Spanish version of this README. |
| [`LICENSE`](./LICENSE) | The MIT license text. |
| [`docs/ENGINEERING-AUDIT.md`](./docs/ENGINEERING-AUDIT.md) | Design rationale: the defects found in the draft, and the industry standards that `v1.0.0` applied. |
| [`CHANGELOG.md`](./CHANGELOG.md) | The verified current state and a window of the 3 most recent changes of each repository element (`M11`). |

The executable gates are in a companion repository, [`instrumentum-mechanicum`](https://github.com/diazluis2007/instrumentum-mechanicum). See the next section.

---

## Reference Toolset: `instrumentum-mechanicum`

This repository is the standard. [`instrumentum-mechanicum`](https://github.com/diazluis2007/instrumentum-mechanicum) is its reference implementation. It is one pinned file (`tools/instrumentum.pyz`, Python ≥ 3.11, standard library only), one `instrumentum.json`, and templates. They give a project the gates of `L1` and `L2` without governance code. `scripts/verify` runs them offline in rootless containers and gives `VERIFIED (Ln)` or `UNVERIFIED (Ln)`.

| Appendix A gate | instrumentum | Level |
|---|---|---|
| `G-SPEC` (§0, §16, R22) | `check` → `spec`. `spec-sync --check` with network (R23) | L1 |
| `G-TEST` (M5, M6, §7) | `check` → `testing` (budgets for each layer, redundant cases by structure from L2), `oracles`. `runtime` (redundant cases by executed lines, L3). `dominance` (bounded mutation of a disputed pair, on demand). `run-tests` (built-in runner or JUnit XML, skips with their blast radius) | L1 |
| `G-LINT` (M3, §7.6, §7.7) | `lint` on the pinned ruff and shellcheck output. `check` → `brevity`. `brevity --channel pr\|report` for PRs and agent reports | L1 |
| `G-LINT`, `G-HYGIENE` controlled language (§7.9) | Not in instrumentum v0.7.0. Projects bind their own STE check in `BASE-CONFORMANCE.md` | L1 / L2 |
| `G-HYGIENE` (M8, M11, M12, M13, §10, O6) | `check` → `hygiene` (loose files, references in instructions). `secrets` on the gitleaks report. `templates/hooks/pre-commit` on staged changes (§8) | L1 |
| `G-TRACE`, `G-CLONE` 5a (M1, M2, R1–11) | `check` → `trace`. `catalog` | L2 |
| `G-FLOW` static (M5, M13, R12–15) | `check` → `flows` | L2 |
| `G-GRAPH` (M9, M13, R16–20) | `graph check`, `graph neighbors`. `graph impact --tests` (tests for iteration, §7.8) | L2 |
| `G-EVAL` (Phase 8, R21) | `evals` | L2 |
| `G-PROCESS` (M1, M6, R18, R25–27) | `check` → `process`. `graph impact` (dependents and `Impact:` digest of the staged change) | L2 |
| `G-CLONE` 5b–5c (M2, R5) | `clones`: structural clones (Python, shell) and behavioral clones of pure annotated Python functions | L3 |
| `G-FLOW` runtime (M5, M13, R13–15) | `trace` (calls of each test case in a second test run) and `runtime`: observed callers, boundary-only mocks, span audit (Python) | L3 |
| `G-FORMAL` (M5, M6, M13, F1–F6) | Not in instrumentum v0.7.0. Projects with Module F bind TLC and `lake build` with the `sorry` and axiom check in `BASE-CONFORMANCE.md` | L3 |

For Python projects, instrumentum covers each gate of Appendix A up to `L3`, except `G-FORMAL` and the controlled-language checks of §7.9. Its own repository and the example `minimal-l3` give `VERIFIED (L3)`. For other languages, the `L3` runtime audit and behavioral clones are still steps of the project. The verdict never certifies `L3` without the `clones` and `runtime` summaries. Other tools that enforce the same gates are equally valid. The specification never depends on one tool.

---

## Quick Start: Adoption of `v1.6.0` in a Project

### Recommended: adoption with instrumentum
These commands give a project the pinned artifact, the copy of the specification, and all templates. Then follow the [adoption guide](https://github.com/diazluis2007/instrumentum-mechanicum/blob/v0.7.0/templates/README.md). Fill line 1 of `AGENTS.md` and `BASE-CONFORMANCE.md`, and write `instrumentum.json`, requirements, tests, and `evals/`. Run `scripts/verify --prepare` one time, then `scripts/verify`. A complete adopting project: [`evals/examples/minimal-l2`](https://github.com/diazluis2007/instrumentum-mechanicum/tree/v0.7.0/evals/examples/minimal-l2).

```bash
git init -b main                                  # if it is not a git repository yet (the oracle gate compares with main)
mkdir -p tools scripts docs/base-spec
I=https://raw.githubusercontent.com/diazluis2007/instrumentum-mechanicum/v0.7.0
curl -fsSL "$I/instrumentum.pyz" -o tools/instrumentum.pyz
sha256sum tools/instrumentum.pyz | cut -c1-12     # must print cad558207982 (v0.7.0 in its releases-manifest.json)
curl -fsSL https://raw.githubusercontent.com/diazluis2007/lex-mechanicum/v1.6.0/BASE-TECHNICAL-SPECIFICATION.md -o docs/base-spec/BASE-TECHNICAL-SPECIFICATION.md
curl -fsSL "$I/templates/AGENTS.md" -o AGENTS.md
curl -fsSL "$I/templates/BASE-CONFORMANCE.md" -o BASE-CONFORMANCE.md
curl -fsSL "$I/templates/instrumentum.json" -o instrumentum.json
curl -fsSL "$I/templates/scripts/verify" -o scripts/verify && chmod +x scripts/verify
curl -fsSL "$I/templates/Containerfile.verify" -o tools/Containerfile.verify
```

Steps 1–2 below do the same adoption with your own tools.

### 1. Bootstrap the agent and conformance files of your project
Copy the two templates into the root of your project. As an option, keep a copy of `BASE-TECHNICAL-SPECIFICATION.md` (vendored or as a submodule) in `docs/base-spec/`, or let your tools get pinned tags on demand:

```bash
mkdir -p docs/base-spec
curl -fsSL https://raw.githubusercontent.com/diazluis2007/lex-mechanicum/v1.6.0/BASE-TECHNICAL-SPECIFICATION.md -o docs/base-spec/BASE-TECHNICAL-SPECIFICATION.md
curl -fsSL https://raw.githubusercontent.com/diazluis2007/lex-mechanicum/v1.6.0/templates/AGENTS.template.md -o AGENTS.md
curl -fsSL https://raw.githubusercontent.com/diazluis2007/lex-mechanicum/v1.6.0/templates/BASE-CONFORMANCE.template.md -o BASE-CONFORMANCE.md
```

### 2. Calculate and pin the 12-character cryptographic `SHA256`
```bash
SPEC_HASH=$(sha256sum docs/base-spec/BASE-TECHNICAL-SPECIFICATION.md | cut -c1-12)
echo "Pinned v1.6.0 SHA256: ${SPEC_HASH}"
```

Put the same line 1 in your `AGENTS.md` and in your `BASE-CONFORMANCE.md`:
```text
Mandatory-Base: v1.6.0 | Repo: https://github.com/diazluis2007/lex-mechanicum.git | Profile: Service / API | Modules: S, O, A | Level: L1 | SHA256: <12_HEX>
```

Start at `L1`, unless the gates of a higher level already run. Increase the level when each gate becomes active (§0.8).

### 3. How Your AI Agent Tracks Future Releases of the Specification
Your agent does not read a static local file always:
1. During maintenance sessions, the agent queries the `releases-manifest.json` and the Git tags (`git ls-remote --tags`) of `Repo`. It can also use the separate networked command `spec-sync --check` (with instrumentum: `python3 tools/instrumentum.pyz spec-sync --check`). `./scripts/verify` itself stays offline. Only tags that the manifest lists with a `sha256_12` that agrees are releases.
2. When `v1.7.0` or `v1.6.1` is published upstream, the agent **thinks before it acts**, with the **4-Gate Upgrade Protocol (§16.2)**:
   - It checks if the update applies to your active `Profile` and `Modules`.
   - It evaluates if the new rule gives net engineering value to your codebase.
   - It tests the upgrade in an ephemeral sandbox container and branch (`chore/spec-upgrade-vX.Y.Z`). This proves **zero regressions** on your code and `evals/`.
   - Then it opens a clean `VERIFIED` upgrade PR, and it puts legacy violations safely into `BASE-CONFORMANCE.md`. **Or** it records a 1-line `SKIPPED` or `DEFERRED` reason, so future sessions do not do the same work again.

---

## Publication and Sealing of Releases (Maintainers)

Each release of this repository updates `BASE-TECHNICAL-SPECIFICATION.md`, `releases-manifest.json`, and `CHANGELOG.md` in the same PR. Then an immutable annotated tag seals `main`:

```bash
HASH=$(git show HEAD:BASE-TECHNICAL-SPECIFICATION.md | sha256sum | cut -c1-12)
git tag -a v1.6.0 -m "v1.6.0 sha256:${HASH}"
git push origin main v1.6.0
```

## License

MIT License. See [`LICENSE`](./LICENSE). Free for commercial and open-source adoption.

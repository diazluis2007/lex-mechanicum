# Base Technical Specification (`v1.5.0`)

🌐 **English** · [Español](./README.es.md)

**Deterministic Systems Engineering & Quality Governance for AI-Assisted Software Development.**

An open, technology-agnostic engineering standard designed so AI coding agents (`Claude Code`, `Codex`, `Cursor`, `Windsurf`, custom multi-agent orchestrators) and human engineers can build, evolve, and maintain production systems **without architectural decay**.

---

## Why Does This Specification Exist?

Left to default prompting, AI coding agents optimize for immediate local completion at the expense of global system health, reliably producing **five severe failure modes**:

1. **Silent Semantic & Structural Duplication:** Agents write brand-new functions instead of reusing existing ones—disguising clones under renamed variables, different comments, or alternative syntax.
2. **Purpose Drift:** Agents satisfy narrow unit mocks while breaking end-to-end business invariants or losing sight of why the project exists.
3. **Ghost Code & Dead Artifacts:** Functions that look clean—and even have passing unit tests—but have **zero production callers**, alongside abandoned one-off migration/audit scripts cluttering the tree.
4. **Architectural Blindness:** Agents edit shared contracts without knowing transitive callers, creating convoluted flows and silent regressions.
5. **Runaway Test Bloat & Oracle Tampering:** Agents generate thousands of slow permutation tests (one per struct field or array item), stuff hundreds of assertions into giant loops, or edit failing tests to force a green badge.

### How `v1.5.0` Solves Them Using Proven Industry Standards

- **Adoptable in Levels (§0.8):** Start at `L1` (spec hash, test budgets, protected oracles, secrets, zero clutter) with one small script, then ratchet up to `L2` (traceability, project graph, golden evals) and `L3` (AST/behavioral clones, runtime span audit). Every verdict states its level: `VERIFIED (L1)`.

- **3-Layer Anti-Duplication Gate (Rule 5):** Combines canonical `object.verb` taxonomy, **AST Type-1/2/3 + MinHash token clone detection**, and **Behavioral I/O vector probing** on pure functions.
- **Hybrid Dead-Code & Span Flow Auditing (Rules 12–15):** Combines static call graphs (LSP/Tree-sitter) + runtime coverage to guarantee **every capability has real production callers**, and audits end-to-end `[fl:ID]` spans (OpenTelemetry model) with internal mocking banned.
- **Anti-Slop Lint & Ordered Back-Pressure (§7.6, `A8`, §9.6):** A pinned language rule set rejecting low-evidence AI patterns runs offline in `verify` from `L1`; agents iterate against deterministic gates and an adversarial review agent within a round budget, and attach reproducible evidence (command + literal output, screenshots for UIs) before any human review.
- **Protected Oracles & Executable Golden Evals (`M6`, Rule 21):** Strict `Producer ≠ Verifier` separation—implementation slices are blocked by Git diff guards from editing requirements, existing tests, or the Phase-8 `evals/` golden dataset.
- **Mathematically Sober Test Budgets (§7):** Enforces **Equivalence Partitioning & Property-Based Testing (PBT)** under a hard cap of **`≤ 5` test cases per requirement per test layer** (counted across files, so splitting files buys nothing), **Cyclomatic Complexity `CCN ≤ 3`**, and **`≤ 500ms`** unit execution budgets.
- **Zero-Token Impact Radar (Rules 16–20):** A two-layer **Project Interdependency Graph**: only non-derivable edges (contracts, external dependencies, events) are committed as canonical `.jsonl` with `merge=union`; calls, implementations, and verifications are derived from source on demand. Queried via CLI (`incoming`/`outgoing` blast radius) before touching code and pasted into every slice brief; while working, agents run only the tests the graph selects and read existing coverage before adding cases, while the verdict always comes from the whole suite (§7.8); dependency cycles are forbidden between modules.
- **Process Evidence, Brevity & Redundant Tests (§4.6, §7.1, §7.7):** every `AGENTS.md` instruction names the gate that checks it or is declared review-only, and the test citing a requirement is committed before the code (Rules 25–26), and every commit that edits an existing capability or contract carries the digest of its dependents list (Rule 27); every tracked file belongs to a declared category and every cited path or ID exists (`M12`, `M13`); comments, commits, PRs and agent reports have length ceilings; test cases with the same structure (L2) or the same executed lines (L3) are flagged as redundant, and a disputed pair is decided by mutating only the lines its two cases ran, within a budget—never the whole codebase unless the owner asks (§10.2).
- **Optional Formal Verification (Module F, `F1–F6`):** where sampled tests are known to miss defects—interleavings of concurrent actors and universal properties over unbounded inputs—a Formal Register selects elements for bounded TLA+ model checking or `sorry`-free Lean proofs; the Verifier writes the protected statements, proofs may be delegated, and a conformance oracle ties each model to the shipped code (`G-FORMAL`, L3).
- **Dynamic Remote Spec Tracking & Value Reasoning (§0.4, §16.2):** Agents dynamically query this repository for new releases and run a **4-Gate Non-Regression & Value Reasoning Protocol** in a sandbox before proposing upgrades.

---

## Repository Structure

| File | Description |
|---|---|
| [`BASE-TECHNICAL-SPECIFICATION.md`](./BASE-TECHNICAL-SPECIFICATION.md) | **Normative Core (`v1.5.0`):** Maturity Levels (`L1–L3`), Commandments `M1–M16`, Change Tiers (`Class P/C/A`), Modules (`S, I, A, O, D, T, F`), Rules `1–27`, V-Lifecycle, Test Budgets, and Dynamic Sync Protocol. |
| [`PURPOSE-EVALUATION-PLAN.md`](./PURPOSE-EVALUATION-PLAN.md) | **Zero-Clutter Audit Standard (`v1.5.0`):** Rules `PE1–PE12` to evaluate whether any project fulfills its real purpose and clean up temporary audit scaffolding afterward. |
| [`releases-manifest.json`](./releases-manifest.json) | Machine-readable release feed consumed dynamically by AI agents (`Rule 23`) to inspect version hashes, impacted modules, and upgrade value without cloning full history. |
| [`templates/AGENTS.template.md`](./templates/AGENTS.template.md) | Drop-in root instruction file (`AGENTS.md`) configuring selective context loading, hard guardrails, and autonomous remote spec evaluation. |
| [`templates/BASE-CONFORMANCE.template.md`](./templates/BASE-CONFORMANCE.template.md) | Per-project conformance manifest (§16) binding stack commands, closed vocabularies, shrinking debt ratchets, and the Upstream Spec Evaluation Log. |
| [`README.es.md`](./README.es.md) | Spanish version of this README. |
| [`LICENSE`](./LICENSE) | MIT license text. |
| [`docs/ENGINEERING-AUDIT.md`](./docs/ENGINEERING-AUDIT.md) | Design rationale: flaws found in the draft and the industry standards applied in `v1.0.0`. |
| [`CHANGELOG.md`](./CHANGELOG.md) | Verified current state + rolling 3-change window per repository element (`M11`). |

The executable gates live in a companion repository, [`instrumentum-mechanicum`](https://github.com/diazluis2007/instrumentum-mechanicum): see the next section.

---

## Reference Toolset: `instrumentum-mechanicum`

This repository is the standard; [`instrumentum-mechanicum`](https://github.com/diazluis2007/instrumentum-mechanicum) is its reference implementation. One pinned file (`tools/instrumentum.pyz`, Python ≥ 3.11, standard library only), one `instrumentum.json` and its templates give a project the gates of `L1` and `L2` without writing governance code, and `scripts/verify` runs them offline in rootless containers until `VERIFIED (Ln)` or `UNVERIFIED (Ln)`.

| Appendix A gate | instrumentum | Level |
|---|---|---|
| `G-SPEC` (§0, §16, R22) | `check` → `spec`; `spec-sync --check` with network (R23) | L1 |
| `G-TEST` (M5, M6, §7) | `check` → `testing` (budgets per layer; redundant cases by structure from L2), `oracles`; `runtime` (redundant cases by executed lines, L3); `dominance` (bounded mutation of a disputed pair, on demand); `run-tests` (built-in runner or JUnit XML, skips with their blast radius) | L1 |
| `G-LINT` (M3, §7.6, §7.7) | `lint` over pinned ruff and shellcheck output; `check` → `brevity`; `brevity --channel pr\|report` for PRs and agent reports | L1 |
| `G-HYGIENE` (M8, M11, M12, M13, §10, O6) | `check` → `hygiene` (loose files, instruction references); `secrets` over the gitleaks report; `templates/hooks/pre-commit` on staged changes (§8) | L1 |
| `G-TRACE`, `G-CLONE` 5a (M1, M2, R1–11) | `check` → `trace`; `catalog` | L2 |
| `G-FLOW` static (M5, M13, R12–15) | `check` → `flows` | L2 |
| `G-GRAPH` (M9, M13, R16–20) | `graph check`, `graph neighbors`; `graph impact --tests` (tests to iterate on, §7.8) | L2 |
| `G-EVAL` (Phase 8, R21) | `evals` | L2 |
| `G-PROCESS` (M1, M6, R18, R25–27) | `check` → `process`; `graph impact` (dependents and `Impact:` digest of the staged change) | L2 |
| `G-CLONE` 5b–5c (M2, R5) | `clones`: structural clones (Python, shell) and behavioural clones of pure annotated Python functions | L3 |
| `G-FLOW` runtime (M5, M13, R13–15) | `trace` (calls per test case during a second test run) and `runtime`: observed callers, boundary-only mocks, span audit (Python) | L3 |
| `G-FORMAL` (M5, M6, M13, F1–F6) | not provided by instrumentum v0.7.0: projects with Module F bind TLC and `lake build` with the `sorry`/axiom check in `BASE-CONFORMANCE.md` | L3 |

With these, instrumentum covers every gate of Appendix A except `G-FORMAL` for Python projects, up to `L3` (its own repository and the example `minimal-l3` end in `VERIFIED (L3)`). For other languages the `L3` runtime audit and behavioural clones are still project steps; the verdict never certifies `L3` without the `clones` and `runtime` summaries. Any other tooling that enforces the same gates is equally valid: the specification never depends on a particular tool.

---

## Quick Start: Adopting `v1.5.0` in Any Project

### Recommended: adopt with instrumentum
These commands give a project the pinned artifact, the specification copy and every template; then follow the [adoption guide](https://github.com/diazluis2007/instrumentum-mechanicum/blob/v0.7.0/templates/README.md) (fill line 1 of `AGENTS.md` and `BASE-CONFORMANCE.md`, write `instrumentum.json`, requirements, tests and `evals/`) and run `scripts/verify --prepare` once, then `scripts/verify`. A complete adopting project: [`evals/examples/minimal-l2`](https://github.com/diazluis2007/instrumentum-mechanicum/tree/v0.7.0/evals/examples/minimal-l2).

```bash
git init -b main                                  # if it is not a git repository yet (the oracle gate compares with main)
mkdir -p tools scripts docs/base-spec
I=https://raw.githubusercontent.com/diazluis2007/instrumentum-mechanicum/v0.7.0
curl -fsSL "$I/instrumentum.pyz" -o tools/instrumentum.pyz
sha256sum tools/instrumentum.pyz | cut -c1-12     # must print cad558207982 (v0.7.0 in its releases-manifest.json)
curl -fsSL https://raw.githubusercontent.com/diazluis2007/lex-mechanicum/v1.5.0/BASE-TECHNICAL-SPECIFICATION.md -o docs/base-spec/BASE-TECHNICAL-SPECIFICATION.md
curl -fsSL "$I/templates/AGENTS.md" -o AGENTS.md
curl -fsSL "$I/templates/BASE-CONFORMANCE.md" -o BASE-CONFORMANCE.md
curl -fsSL "$I/templates/instrumentum.json" -o instrumentum.json
curl -fsSL "$I/templates/scripts/verify" -o scripts/verify && chmod +x scripts/verify
curl -fsSL "$I/templates/Containerfile.verify" -o tools/Containerfile.verify
```

Steps 1–2 below describe the same adoption with your own tooling.

### 1. Bootstrap your project's agent & conformance files
Copy the two templates into the root of your project (you can optionally vendor or submodule `BASE-TECHNICAL-SPECIFICATION.md` under `docs/base-spec/`, or let your tooling fetch pinned tags on demand):

```bash
mkdir -p docs/base-spec
curl -fsSL https://raw.githubusercontent.com/diazluis2007/lex-mechanicum/v1.5.0/BASE-TECHNICAL-SPECIFICATION.md -o docs/base-spec/BASE-TECHNICAL-SPECIFICATION.md
curl -fsSL https://raw.githubusercontent.com/diazluis2007/lex-mechanicum/v1.5.0/templates/AGENTS.template.md -o AGENTS.md
curl -fsSL https://raw.githubusercontent.com/diazluis2007/lex-mechanicum/v1.5.0/templates/BASE-CONFORMANCE.template.md -o BASE-CONFORMANCE.md
```

### 2. Compute & pin the 12-char cryptographic `SHA256`
```bash
SPEC_HASH=$(sha256sum docs/base-spec/BASE-TECHNICAL-SPECIFICATION.md | cut -c1-12)
echo "Pinned v1.5.0 SHA256: ${SPEC_HASH}"
```

Set line 1 of your `AGENTS.md` and of your `BASE-CONFORMANCE.md` to the same line:
```text
Mandatory-Base: v1.5.0 | Repo: https://github.com/diazluis2007/lex-mechanicum.git | Profile: Service / API | Modules: S, O, A | Level: L1 | SHA256: <12_HEX>
```

Start at `L1` unless your gates for a higher level already run; raise the level as each gate becomes active (§0.8).

### 3. How Your AI Agent Dynamically Tracks Future Spec Releases
Your agent doesn't just read a static local file forever:
1. During maintenance sessions (or via the separate networked `spec-sync --check` command—`python3 tools/instrumentum.pyz spec-sync --check` with instrumentum; `./scripts/verify` itself stays offline), the agent queries `Repo`'s `releases-manifest.json` and Git tags (`git ls-remote --tags`). Only tags listed in the manifest with a matching `sha256_12` count as releases.
2. When `v1.6.0` or `v1.5.1` is published upstream, the agent **reasons before acting** using the **4-Gate Upgrade Protocol (§16.2)**:
   - Checks if the update applies to your active `Profile` and `Modules`.
   - Evaluates whether the new rule delivers net engineering value to your codebase.
   - Tests the upgrade inside an ephemeral sandbox container/branch (`chore/spec-upgrade-vX.Y.Z`) to prove **zero regressions** on your code and `evals/`.
   - Either opens a clean `VERIFIED` upgrade PR (ratcheting any legacy violations safely into `BASE-CONFORMANCE.md`) **or** logs a 1-line `SKIPPED` / `DEFERRED` rationale so future sessions never repeat wasted work.

---

## Publishing & Sealing Releases (Maintainers)

Every release in this repository updates `BASE-TECHNICAL-SPECIFICATION.md`, `releases-manifest.json`, and `CHANGELOG.md` in the same PR, then seals `main` with an immutable annotated tag:

```bash
HASH=$(git show HEAD:BASE-TECHNICAL-SPECIFICATION.md | sha256sum | cut -c1-12)
git tag -a v1.5.0 -m "v1.5.0 sha256:${HASH}"
git push origin main v1.5.0
```

## License

MIT License — see [`LICENSE`](./LICENSE). Free for commercial and open-source adoption.

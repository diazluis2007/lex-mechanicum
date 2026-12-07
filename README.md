# Base Technical Specification (`v1.1.0`)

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

### How `v1.1.0` Solves Them Using Proven Industry Standards

- **Adoptable in Levels (§0.8):** Start at `L1` (spec hash, test budgets, protected oracles, secrets, zero clutter) with one small script, then ratchet up to `L2` (traceability, project graph, golden evals) and `L3` (AST/behavioral clones, runtime span audit). Every verdict states its level: `VERIFIED (L1)`.

- **3-Layer Anti-Duplication Gate (Rule 5):** Combines canonical `object.verb` taxonomy, **AST Type-1/2/3 + MinHash token clone detection**, and **Behavioral I/O vector probing** on pure functions.
- **Hybrid Dead-Code & Span Flow Auditing (Rules 12–15):** Combines static call graphs (LSP/Tree-sitter) + runtime coverage to guarantee **every capability has real production callers**, and audits end-to-end `[fl:ID]` spans (OpenTelemetry model) with internal mocking banned.
- **Anti-Slop Lint & Ordered Back-Pressure (§7.6, `A8`, §9.6):** A pinned language rule set rejecting low-evidence AI patterns runs offline in `verify` from `L1`; agents iterate against deterministic gates and an adversarial review agent within a round budget, and attach reproducible evidence (command + literal output, screenshots for UIs) before any human review.
- **Protected Oracles & Executable Golden Evals (`M6`, Rule 21):** Strict `Producer ≠ Verifier` separation—implementation slices are blocked by Git diff guards from editing requirements, existing tests, or the Phase-8 `evals/` golden dataset.
- **Mathematically Sober Test Budgets (§7):** Enforces **Equivalence Partitioning & Property-Based Testing (PBT)** under a hard cap of **`≤ 5` test cases per requirement per test layer** (counted across files, so splitting files buys nothing), **Cyclomatic Complexity `CCN ≤ 3`**, and **`≤ 500ms`** unit execution budgets.
- **Zero-Token Impact Radar (Rules 16–20):** A two-layer **Project Interdependency Graph**: only non-derivable edges (contracts, external dependencies, events) are committed as canonical `.jsonl` with `merge=union`; calls, implementations, and verifications are derived from source on demand. Queried via CLI (`incoming`/`outgoing` blast radius) before touching code; dependency cycles are forbidden between modules.
- **Dynamic Remote Spec Tracking & Value Reasoning (§0.4, §16.2):** Agents dynamically query this repository for new releases and run a **4-Gate Non-Regression & Value Reasoning Protocol** in a sandbox before proposing upgrades.

---

## Repository Structure

| File | Description |
|---|---|
| [`BASE-TECHNICAL-SPECIFICATION.md`](./BASE-TECHNICAL-SPECIFICATION.md) | **Normative Core (`v1.1.0`):** Maturity Levels (`L1–L3`), Commandments `M1–M16`, Change Tiers (`Class P/C/A`), Modules (`S, I, A, O, D, T`), Rules `1–24`, V-Lifecycle, Test Budgets, and Dynamic Sync Protocol. |
| [`PURPOSE-EVALUATION-PLAN.md`](./PURPOSE-EVALUATION-PLAN.md) | **Zero-Clutter Audit Standard (`v1.1.0`):** Rules `PE1–PE12` to evaluate whether any project fulfills its real purpose and clean up temporary audit scaffolding afterward. |
| [`releases-manifest.json`](./releases-manifest.json) | Machine-readable release feed consumed dynamically by AI agents (`Rule 23`) to inspect version hashes, impacted modules, and upgrade value without cloning full history. |
| [`templates/AGENTS.template.md`](./templates/AGENTS.template.md) | Drop-in root instruction file (`AGENTS.md`) configuring selective context loading, hard guardrails, and autonomous remote spec evaluation. |
| [`templates/BASE-CONFORMANCE.template.md`](./templates/BASE-CONFORMANCE.template.md) | Per-project conformance manifest (§16) binding stack commands, closed vocabularies, shrinking debt ratchets, and the Upstream Spec Evaluation Log. |
| [`README.es.md`](./README.es.md) | Spanish version of this README. |
| [`LICENSE`](./LICENSE) | MIT license text. |
| [`docs/ENGINEERING-AUDIT.md`](./docs/ENGINEERING-AUDIT.md) | Design rationale: flaws found in the draft and the industry standards applied in `v1.0.0`. |
| [`CHANGELOG.md`](./CHANGELOG.md) | Verified current state + rolling 3-change window per repository element (`M11`). |

---

## Quick Start: Adopting `v1.1.0` in Any Project

### 1. Bootstrap your project's agent & conformance files
Copy the two templates into the root of your project (you can optionally vendor or submodule `BASE-TECHNICAL-SPECIFICATION.md` under `docs/base-spec/`, or let your tooling fetch pinned tags on demand):

```bash
mkdir -p docs/base-spec
curl -fsSL https://raw.githubusercontent.com/diazluis2007/lex-mechanicum/v1.1.0/BASE-TECHNICAL-SPECIFICATION.md -o docs/base-spec/BASE-TECHNICAL-SPECIFICATION.md
curl -fsSL https://raw.githubusercontent.com/diazluis2007/lex-mechanicum/v1.1.0/templates/AGENTS.template.md -o AGENTS.md
curl -fsSL https://raw.githubusercontent.com/diazluis2007/lex-mechanicum/v1.1.0/templates/BASE-CONFORMANCE.template.md -o BASE-CONFORMANCE.md
```

### 2. Compute & pin the 12-char cryptographic `SHA256`
```bash
SPEC_HASH=$(sha256sum docs/base-spec/BASE-TECHNICAL-SPECIFICATION.md | cut -c1-12)
echo "Pinned v1.1.0 SHA256: ${SPEC_HASH}"
```

Set line 1 of your `AGENTS.md` to:
```text
Mandatory-Base: v1.1.0 | Repo: https://github.com/diazluis2007/lex-mechanicum.git | Profile: Service / API | Modules: S, O, A | Level: L1 | SHA256: <12_HEX>
```

Start at `L1` unless your gates for a higher level already run; raise the level as each gate becomes active (§0.8).

### 3. How Your AI Agent Dynamically Tracks Future Spec Releases
Your agent doesn't just read a static local file forever:
1. During maintenance sessions (or via the separate networked `spec-sync --check` command—`./scripts/verify` itself stays offline), the agent queries `Repo`'s `releases-manifest.json` and Git tags (`git ls-remote --tags`). Only tags listed in the manifest with a matching `sha256_12` count as releases.
2. When `v1.2.0` or `v1.1.1` is published upstream, the agent **reasons before acting** using the **4-Gate Upgrade Protocol (§16.2)**:
   - Checks if the update applies to your active `Profile` and `Modules`.
   - Evaluates whether the new rule delivers net engineering value to your codebase.
   - Tests the upgrade inside an ephemeral sandbox container/branch (`chore/spec-upgrade-vX.Y.Z`) to prove **zero regressions** on your code and `evals/`.
   - Either opens a clean `VERIFIED` upgrade PR (ratcheting any legacy violations safely into `BASE-CONFORMANCE.md`) **or** logs a 1-line `SKIPPED` / `DEFERRED` rationale so future sessions never repeat wasted work.

---

## Publishing & Sealing Releases (Maintainers)

Every release in this repository updates `BASE-TECHNICAL-SPECIFICATION.md`, `releases-manifest.json`, and `CHANGELOG.md` in the same PR, then seals `main` with an immutable annotated tag:

```bash
HASH=$(git show HEAD:BASE-TECHNICAL-SPECIFICATION.md | sha256sum | cut -c1-12)
git tag -a v1.1.0 -m "v1.1.0 sha256:${HASH}"
git push origin main v1.1.0
```

## License

MIT License — see [`LICENSE`](./LICENSE). Free for commercial and open-source adoption.

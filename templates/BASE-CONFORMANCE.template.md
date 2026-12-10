Mandatory-Base: v1.6.0 | Repo: https://github.com/diazluis2007/lex-mechanicum.git | Profile: <Service / API | Library / SDK / CLI | AI / Agentic System | ...> | Modules: <S, I, A, O, D, T, F> | Level: <L1 | L2 | L3> | SHA256: <12_HEX_DIGEST>

# Project Conformance and Governance Manifest (`BASE-CONFORMANCE.md`)

> This file binds `BASE-TECHNICAL-SPECIFICATION.md` (§16) to the deterministic commands, vocabularies, budgets, debt ratchets, and upstream upgrade decisions of this repository. Line 1 is the same `Mandatory-Base` line as in `AGENTS.md` (Rule 22, §16.2 Gate 4).
>
> The `<e.g., …>` placeholders show the reference toolset, [`instrumentum-mechanicum`](https://github.com/diazluis2007/instrumentum-mechanicum). Its own templates are ready to copy. Any tool that enforces the same gates is valid. This file is written in ASD-STE100 Simplified Technical English (§7.9).

- **Enforced Spec Version:** `v1.6.0` (`SHA256: <12_HEX>`)
- **Upstream Spec Repo:** `https://github.com/diazluis2007/lex-mechanicum.git`
- **Profile and Active Modules:** `<Profile>` · Modules: `<S, I, A, O, D, T, F>`
- **Declared Maturity Level (§0.8):** `<L1 | L2 | L3>` (the level only goes up. To decrease it, write an ADR)
- **Single Hermetic Offline Verification Command (§7):** `./scripts/verify`
- **Phase-8 Golden Validation Command (Rule 21, from L2):** `<e.g., python3 tools/instrumentum.pyz evals, run in ./scripts/verify>`
- **Networked Upstream Discovery Command (Rule 23):** `<e.g., python3 tools/instrumentum.pyz spec-sync --check>`

---

## 1. Stack Bindings, Closed Vocabularies, and Budgets (§4, §7, §8)

- **Code-Unit Tagging Granularity (Rule 2):**
  `<default: Public Surface units, units with effects != none, and units with importance high/medium; private pure helpers stay untagged>`
- **Modules for DAG Enforcement (Rule 17, §6):**
  `<e.g., src/api, src/domain, src/storage; direction: api -> domain -> storage>`
- **Behavioral Probe Triviality Threshold (Rule 5c):** `<default: bodies with more than 3 statements>`
- **Canonical `object.verb` Verbs (Rule 1):**
  Core: `parse`, `validate`, `compute`, `transform`, `format`, `create`, `read`, `list`, `search`, `update`, `delete`, `persist`, `emit`, `fetch`, `orchestrate`, `verify`
  Domain extensions: `<none | domain:verb>`
- **Project Graph Layers and Relations (Rules 16–20, from L2):**
  - Stored file: `docs/project-graph.jsonl` (`.gitattributes`: `docs/project-graph.jsonl merge=union`). Stored `rel`: `depends_on`, `consumes_contract`, `publishes_event`, `consumes_event`, `supersedes`.
  - Derived view: `<git-ignored path, e.g., .cache/graph.jsonl>`. Derived `rel`: `implements`, `calls`, `verifies`.
- **Test Sobriety Ceilings (§7):**
  - A maximum of `5` test cases for each requirement in each layer. The fallback is `5` for each file for tests without a `req:` marker.
  - A maximum Cyclomatic Complexity `CCN <= 3` for each test, and a maximum of `8` rows in each parameterized equivalence table.
  - Unit timeout `<= 500ms`. Integration timeout `<= 5s`.
- **Redundant-Case Guard (§7.1):** structural similarity `0.85` (from L2) · footprint: executed lines (from L3) · Bounded mutation dominance (§10.2): `<N>` mutants and `<S>` s for each disputed pair. Mutation of the whole codebase occurs only when the owner requests it.
- **File Categories (`M13`):** Each tracked file agrees with one category: sources `<globs>` · tests `<globs; include formal/** with Module F>` · docs `<globs>` · templates `<globs>` · data `<globs>` · tooling `<globs>` · exceptions `<path — Verifier reason | none>`
- **Instruction Sections (Rule 25):** `<all sections of AGENTS.md | list of headings>`
- **Brevity Ceilings (§7.7, `G-LINT`):**
  - Comment line `100` chars · comment block `3` lines · docstring `200` chars.
  - Commit subject `72` chars · commit body `400` chars.
  - PR description `1500` chars · agent final report `800` chars.
  - Increased ceilings: `<none | channel=N — Verifier justification>`
- **Controlled Language and Evidence (§7.9, `G-LINT`, `G-HYGIENE`):**
  - ASD-STE100 issue: `<issue number of your licensed copy>`. Languages of prose in the project: `<English | English, other>`.
  - Project Word List: `<path, e.g., docs/word-list.txt>`. It contains the approved STE words of the project and the technical names of Appendix B. It also contains the technical names and verbs of the project, and the prohibited synonyms. Words added after calibration: `<none | word — Verifier reason>`.
  - Hedge list: the default list of §7.9 STE9. Translations: `<none | language: words>`.
  - Fixed limits (STE1, STE2): 20 words for an instruction, 25 words for a descriptive sentence, 6 sentences in a paragraph.
  - Report sections (EV4): `Result`, `Evidence`, `Open items`, `Decisions needed`.
  - Checks: `<e.g., the controlled-language command of your toolset for L1 structure and L2 vocabulary>`
- **Anti-Slop Lint Rule Set (§7.6, `G-LINT`):**
  `<name@version per language; e.g., for TS/JS evaluate dmmulroy/anti-slop (Oxlint), Factory-AI/eslint-plugin, or antfu/eslint-plugin-slop>` · Disabled rules: `<none | rule — Verifier justification>`
- **Back-Pressure Round Budget (`A8`):** `<default: 3 rounds of verify + agent review before human handover>`
- **Feature Flag Registry (`O6`, optional):** `<platform>` · `<flag | owner | req | removal criterion | expiry>`
- **Formal Register (Module F, `F1–F6`, delete if not active):** TLC `<name@version>`, budget `<S>` s for each configuration · Lean toolchain from `formal/lean/lean-toolchain` · other trusted axioms or `native_decide`: `<none | theorem — Verifier justification>`

  | Element ID | Trigger | Method | Artifact | Conformance Oracle | Status |
  |---|---|---|---|---|---|
  | `<fn:ID \| fl:ID \| req:ID>` | `<TLA+: interleaving \| protocol \| migration; Lean: universal property>` | `<TLA+ \| Lean>` | `<formal/tla/X.tla + X.cfg \| formal/lean/X.lean:theorem>` | `<test path>` | `<checked \| exempt — Verifier reason>` |
- **Hermetic Container Call (`M8`):**
  `docker run --rm --user $(id -u):$(id -g) --cap-drop=ALL --security-opt=no-new-privileges --read-only --tmpfs /tmp --network=none -v "$PWD:/workspace:ro" ...`

---

## 2. Automated Gate Mapping (`M1–M16` and Appendix A)

| Gate | Rules Covered | From Level | Script or Tool in This Repository | Status |
|---|---|---|---|---|
| **G-SPEC** | `§0, §16, R22` | L1 | `<e.g., python3 tools/instrumentum.pyz check (summary spec)>` | Pending / Active |
| **G-TEST** | `M5, M6, §7, §10.2` | L1 / L2 (structural redundancy) / L3 (footprint) | `<e.g., python3 tools/instrumentum.pyz check (testing, oracles) + run-tests>` | Pending / Active |
| **G-LINT** | `M3, §7.6, §7.7, §7.9` | L1 / L2 (STE vocabulary) | `<e.g., pinned ruff/shellcheck output piped to python3 tools/instrumentum.pyz lint; oxlint -c .oxlintrc.json for TS/JS; brevity by instrumentum check and brevity; controlled language by your STE check>` | Pending / Active |
| **G-HYGIENE** | `M8, M11, M12, M13, §7.9, §10, O6` | L1 | `<e.g., python3 tools/instrumentum.pyz check (hygiene) + gitleaks report piped to instrumentum secrets; EV2 reference resolution>` | Pending / Active |
| **G-TRACE** | `M1, M2, R1–4, R6–11` | L2 | `<e.g., python3 tools/instrumentum.pyz check (trace) + catalog>` | Pending / Active |
| **G-GRAPH** | `M9, M13, R16–20` | L2 | `<e.g., python3 tools/instrumentum.pyz graph check>` | Pending / Active |
| **G-EVAL** | `Phase 8, I5, R21` | L2 | `<e.g., python3 tools/instrumentum.pyz evals>` | Pending / Active |
| **G-PROCESS** | `M1, M6, M13, R18, R25–27` | L2 | `<e.g., python3 tools/instrumentum.pyz check (process); impact trailer from graph impact>` | Pending / Active |
| **G-CLONE** | `M2, R5a–5c` | L2 (5a) / L3 (5b–5c) | `<e.g., python3 tools/instrumentum.pyz check (trace: 5a); 5b–5c with your own tool until instrumentum L3>` | Pending / Active |
| **G-FLOW** | `M5, M13, R12–15` | L2 (static) / L3 (runtime) | `<e.g., python3 tools/instrumentum.pyz check (flows: static); runtime with your own tool until instrumentum L3>` | Pending / Active |
| **G-FORMAL** | `M5, M6, M13, F1–F6` | L3 (Module F only) | `<e.g., tlc per formal/tla/*.cfg with timeout; lake build + sorry/axiom check in formal/lean; register resolution>` | Pending / Active / n/a |

---

## 3. Core Commandments (`M1–M16`, §2, §16.1)

| # | Commandment | How This Repository Obeys It | Status |
|---|---|---|---|
| M1 | Requirement before code, with automated end-to-end links | `<how this repository obeys it>` | `<meets \| partial \| pending \| n/a>` |
| M2 | One capability, one owner, one ID, zero clones | `<how this repository obeys it>` | `<meets \| partial \| pending \| n/a>` |
| M3 | Deterministic code for repeatable rules. Validated judgment for ambiguity | `<how this repository obeys it>` | `<meets \| partial \| pending \| n/a>` |
| M4 | Fail loudly. Put a limit on each loop and retry | `<how this repository obeys it>` | `<meets \| partial \| pending \| n/a>` |
| M5 | Verify equivalence classes and invariants, never only one happy-path instance | `<how this repository obeys it>` | `<meets \| partial \| pending \| n/a>` |
| M6 | Producer ≠ Verifier, and protected oracles | `<how this repository obeys it>` | `<meets \| partial \| pending \| n/a>` |
| M7 | External input is untrusted data. It is never an executable instruction | `<how this repository obeys it>` | `<meets \| partial \| pending \| n/a>` |
| M8 | Least privilege and hermetic rootless containers | `<how this repository obeys it>` | `<meets \| partial \| pending \| n/a>` |
| M9 | Single writer for each resource, and idempotent operations | `<how this repository obeys it>` | `<meets \| partial \| pending \| n/a>` |
| M10 | Review of isolated branches with surgical diffs | `<how this repository obeys it>` | `<meets \| partial \| pending \| n/a>` |
| M11 | Structured, bounded historical trace | `<how this repository obeys it>` | `<meets \| partial \| pending \| n/a>` |
| M12 | Documents are generated views, never stale copies | `<how this repository obeys it>` | `<meets \| partial \| pending \| n/a>` |
| M13 | Atomic retirement, impact analysis before change, and zero one-off clutter | `<how this repository obeys it>` | `<meets \| partial \| pending \| n/a>` |
| M14 | Verified backup before destruction. Method and environment on each metric | `<how this repository obeys it>` | `<meets \| partial \| pending \| n/a>` |
| M15 | Use all deterministic local discovery before you ask a human | `<how this repository obeys it>` | `<meets \| partial \| pending \| n/a>` |
| M16 | Record architectural trade-offs, and prefer reversibility | `<how this repository obeys it>` | `<meets \| partial \| pending \| n/a>` |

---

## 4. Monotonically Shrinking Legacy Debt Ratchet (Rule 11)

> CI fails immediately if a violation that is not listed occurs. CI also fails if an item below is fixed or deleted and its count here does not decrease.

- **Untagged Legacy Units (Rule 2):** `0` entries
- **Reviewed Structural/Behavioral Similarities (Rule 5):** `0` entries
- **Framework/Dynamic Entrypoints Exempt from Static Caller (Rule 13):** `0` entries
- **Verifier-Approved Test Ceiling Exceptions (§7):** `0` entries
- **Pre-Existing Anti-Slop Lint Findings (§7.6):** `0` entries
- **Pre-Existing Brevity Findings (§7.7):** `0` entries
- **Pre-Existing Controlled-Language and Evidence Findings (§7.9):** `0` entries
- **Verifier-Allowed Redundant Test Pairs (§7.1):** `0` entries

---

## 5. Dynamic Upstream Specification Evaluation Log (§0.4, §16.2)

> The AI agent keeps this log when it examines upstream releases from the `Upstream Spec Repo`. The log prevents repeated evaluations and records the non-regression proof of each adopted update.

| Upstream Tag | Evaluated Date | Decision (`ADOPTED` \| `DEFERRED` \| `SKIPPED`) | 4-Gate Value and Non-Regression Reasoning |
|---|---|---|---|
| `v1.6.0` | `<YYYY-MM-DD>` | `ADOPTED` | First adoption at level `<Ln>`. The gates of that level are configured. |

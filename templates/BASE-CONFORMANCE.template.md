Mandatory-Base: v1.5.0 | Repo: https://github.com/diazluis2007/lex-mechanicum.git | Profile: <Service / API | Library / SDK / CLI | AI / Agentic System | ...> | Modules: <S, I, A, O, D, T, F> | Level: <L1 | L2 | L3> | SHA256: <12_HEX_DIGEST>

# Project Conformance & Governance Manifest (`BASE-CONFORMANCE.md`)

> Binds `BASE-TECHNICAL-SPECIFICATION.md` (§16) to concrete deterministic commands, vocabularies, budgets, shrinking debt ratchets, and dynamic upstream upgrade decisions for this repository. Line 1 is the same `Mandatory-Base` line as `AGENTS.md` (Rule 22, §16.2 Gate 4). The `<e.g., …>` placeholders show the reference toolset, [`instrumentum-mechanicum`](https://github.com/diazluis2007/instrumentum-mechanicum) (whose own templates are ready to copy); any tool that enforces the same gates is valid.

- **Enforced Spec Version:** `v1.5.0` (`SHA256: <12_HEX>`)
- **Upstream Spec Repo:** `https://github.com/diazluis2007/lex-mechanicum.git`
- **Profile & Active Modules:** `<Profile>` · Modules: `<S, I, A, O, D, T, F>`
- **Declared Maturity Level (§0.8):** `<L1 | L2 | L3>` (only ratchets upward; lowering requires an ADR)
- **Single Hermetic Offline Verification Command (§7):** `./scripts/verify`
- **Phase-8 Golden Validation Command (Rule 21, from L2):** `<e.g., python3 tools/instrumentum.pyz evals, run inside ./scripts/verify>`
- **Networked Upstream Discovery Command (Rule 23):** `<e.g., python3 tools/instrumentum.pyz spec-sync --check>`

---

## 1. Stack Bindings, Closed Vocabularies & Budgets (§4, §7, §8)

- **Code-Unit Tagging Granularity (Rule 2):**
  `<default: Public Surface units, units with effects != none, and units with importance high/medium; private pure helpers stay untagged>`
- **Modules for DAG Enforcement (Rule 17, §6):**
  `<e.g., src/api, src/domain, src/storage; direction: api -> domain -> storage>`
- **Behavioral Probe Triviality Threshold (Rule 5c):** `<default: bodies with more than 3 statements>`
- **Canonical `object.verb` Verbs (Rule 1):**
  Core: `parse`, `validate`, `compute`, `transform`, `format`, `create`, `read`, `list`, `search`, `update`, `delete`, `persist`, `emit`, `fetch`, `orchestrate`, `verify`
  Domain extensions: `<none | domain:verb>`
- **Project Graph Layers & Relations (Rules 16–20, from L2):**
  Stored file: `docs/project-graph.jsonl` (`.gitattributes`: `docs/project-graph.jsonl merge=union`) · Stored `rel`: `depends_on`, `consumes_contract`, `publishes_event`, `consumes_event`, `supersedes`.
  Derived view: `<git-ignored path, e.g., .cache/graph.jsonl>` · Derived `rel`: `implements`, `calls`, `verifies`.
- **Test Sobriety Ceilings (§7):**
  Max `5` test cases per requirement per layer (fallback: `5` per file for tests without `req:` marker) · Max Cyclomatic Complexity `CCN <= 3` per test · Max `8` rows per parameterized equivalence table · Unit timeout `<= 500ms` · Integration timeout `<= 5s`.
- **Redundant-Case Guard (§7.1):** structural similarity `0.85` (from L2) · footprint: executed lines (from L3) · Bounded mutation dominance (§10.2): `<N>` mutants and `<S>` s per disputed pair; whole-codebase mutation only on the owner's request
- **File Categories (`M13`):** every tracked file matches one: sources `<globs>` · tests `<globs; include formal/** with Module F>` · docs `<globs>` · templates `<globs>` · data `<globs>` · tooling `<globs>` · exceptions `<path — Verifier reason | none>`
- **Instruction Sections (Rule 25):** `<all sections of AGENTS.md | list of headings>`
- **Brevity Ceilings (§7.7, `G-LINT`):** comment line `100` chars · comment block `3` lines · docstring `200` chars · commit subject `72` chars · commit body `400` chars · PR description `1500` chars · agent final report `800` chars · Raised ceilings: `<none | channel=N — Verifier justification>`
- **Anti-Slop Lint Rule Set (§7.6, `G-LINT`):**
  `<name@version per language; e.g., for TS/JS evaluate dmmulroy/anti-slop (Oxlint), Factory-AI/eslint-plugin, or antfu/eslint-plugin-slop>` · Disabled rules: `<none | rule — Verifier justification>`
- **Back-Pressure Round Budget (`A8`):** `<default: 3 rounds of verify + agent review before human handover>`
- **Feature Flag Registry (`O6`, optional):** `<platform>` · `<flag | owner | req | removal criterion | expiry>`
- **Formal Register (Module F, `F1–F6`; delete if inactive):** TLC `<name@version>`, budget `<S>` s per configuration · Lean toolchain from `formal/lean/lean-toolchain` · extra trusted axioms or `native_decide`: `<none | theorem — Verifier justification>`

  | Element ID | Trigger | Method | Artifact | Conformance Oracle | Status |
  |---|---|---|---|---|---|
  | `<fn:ID \| fl:ID \| req:ID>` | `<TLA+: interleaving \| protocol \| migration; Lean: universal property>` | `<TLA+ \| Lean>` | `<formal/tla/X.tla + X.cfg \| formal/lean/X.lean:theorem>` | `<test path>` | `<checked \| exempt — Verifier reason>` |
- **Hermetic Container Invocation (`M8`):**
  `docker run --rm --user $(id -u):$(id -g) --cap-drop=ALL --security-opt=no-new-privileges --read-only --tmpfs /tmp --network=none -v "$PWD:/workspace:ro" ...`

---

## 2. Automated Gate Mapping (`M1–M16` & Appendix A)

| Gate | Rules Covered | From Level | Concrete Script / Tool in This Repo | Status |
|---|---|---|---|---|
| **G-SPEC** | `§0, §16, R22` | L1 | `<e.g., python3 tools/instrumentum.pyz check (summary spec)>` | Pending / Active |
| **G-TEST** | `M5, M6, §7, §10.2` | L1 / L2 (structural redundancy) / L3 (footprint) | `<e.g., python3 tools/instrumentum.pyz check (testing, oracles) + run-tests>` | Pending / Active |
| **G-LINT** | `M3, §7.6, §7.7` | L1 | `<e.g., pinned ruff/shellcheck output piped to python3 tools/instrumentum.pyz lint; oxlint -c .oxlintrc.json for TS/JS; brevity by instrumentum check and brevity>` | Pending / Active |
| **G-HYGIENE** | `M8, M11, M12, M13, §10, O6` | L1 | `<e.g., python3 tools/instrumentum.pyz check (hygiene) + gitleaks report piped to instrumentum secrets>` | Pending / Active |
| **G-TRACE** | `M1, M2, R1–4, R6–11` | L2 | `<e.g., python3 tools/instrumentum.pyz check (trace) + catalog>` | Pending / Active |
| **G-GRAPH** | `M9, M13, R16–20` | L2 | `<e.g., python3 tools/instrumentum.pyz graph check>` | Pending / Active |
| **G-EVAL** | `Phase 8, I5, R21` | L2 | `<e.g., python3 tools/instrumentum.pyz evals>` | Pending / Active |
| **G-PROCESS** | `M1, M6, M13, R18, R25–27` | L2 | `<e.g., python3 tools/instrumentum.pyz check (process); impact trailer from graph impact>` | Pending / Active |
| **G-CLONE** | `M2, R5a–5c` | L2 (5a) / L3 (5b–5c) | `<e.g., python3 tools/instrumentum.pyz check (trace: 5a); 5b–5c with your own tool until instrumentum L3>` | Pending / Active |
| **G-FLOW** | `M5, M13, R12–15` | L2 (static) / L3 (runtime) | `<e.g., python3 tools/instrumentum.pyz check (flows: static); runtime with your own tool until instrumentum L3>` | Pending / Active |
| **G-FORMAL** | `M5, M6, M13, F1–F6` | L3 (Module F only) | `<e.g., tlc per formal/tla/*.cfg with timeout; lake build + sorry/axiom check in formal/lean; register resolution>` | Pending / Active / n/a |

---

## 3. Core Commandments (`M1–M16`, §2, §16.1)

| # | Commandment | How It Is Met Here | Status |
|---|---|---|---|
| M1 | Requirement before code; automated end-to-end linkage | `<how this repository meets it>` | `<meets \| partial \| pending \| n/a>` |
| M2 | One capability, one owner, one ID, zero clones | `<how this repository meets it>` | `<meets \| partial \| pending \| n/a>` |
| M3 | Deterministic code for repeatable rules; validated judgment for ambiguity | `<how this repository meets it>` | `<meets \| partial \| pending \| n/a>` |
| M4 | Degrade loudly; cap every loop and retry | `<how this repository meets it>` | `<meets \| partial \| pending \| n/a>` |
| M5 | Verify equivalence classes and invariants, never single happy-path instances | `<how this repository meets it>` | `<meets \| partial \| pending \| n/a>` |
| M6 | Producer ≠ Verifier & Protected Oracles | `<how this repository meets it>` | `<meets \| partial \| pending \| n/a>` |
| M7 | External input is untrusted data, never executable instruction | `<how this repository meets it>` | `<meets \| partial \| pending \| n/a>` |
| M8 | Least privilege & hermetic rootless containers | `<how this repository meets it>` | `<meets \| partial \| pending \| n/a>` |
| M9 | Single writer per resource & idempotent operations | `<how this repository meets it>` | `<meets \| partial \| pending \| n/a>` |
| M10 | Isolated branch review with surgical diffs | `<how this repository meets it>` | `<meets \| partial \| pending \| n/a>` |
| M11 | Structured, bounded historical trace | `<how this repository meets it>` | `<meets \| partial \| pending \| n/a>` |
| M12 | Documents are generated views, never stale duplicates | `<how this repository meets it>` | `<meets \| partial \| pending \| n/a>` |
| M13 | Atomic retirement, pre-change impact analysis & zero one-off clutter | `<how this repository meets it>` | `<meets \| partial \| pending \| n/a>` |
| M14 | Verified backup before destruction; method + environment on every metric | `<how this repository meets it>` | `<meets \| partial \| pending \| n/a>` |
| M15 | Exhaust deterministic local discovery before human escalation | `<how this repository meets it>` | `<meets \| partial \| pending \| n/a>` |
| M16 | Record architectural trade-offs and prefer reversibility | `<how this repository meets it>` | `<meets \| partial \| pending \| n/a>` |

---

## 4. Monotonically Shrinking Legacy Debt Ratchet (Rule 11)

> CI fails immediately if any unlisted violation appears, OR if an item listed below is fixed/deleted without shrinking its count here.

- **Untagged Legacy Units (Rule 2):** `0` entries
- **Reviewed Structural/Behavioral Similarities (Rule 5):** `0` entries
- **Framework/Dynamic Entrypoints Exempt from Static Caller (Rule 13):** `0` entries
- **Verifier-Approved Test Ceiling Exceptions (§7):** `0` entries
- **Pre-Existing Anti-Slop Lint Findings (§7.6):** `0` entries
- **Pre-Existing Brevity Findings (§7.7):** `0` entries
- **Verifier-Allowed Redundant Test Pairs (§7.1):** `0` entries

---

## 5. Dynamic Upstream Specification Evaluation Log (§0.4, §16.2)

> Maintained automatically by the AI agent when inspecting upstream releases from `Upstream Spec Repo`. Prevents repetitive re-evaluation and records non-regression proof for every adopted update.

| Upstream Tag | Evaluated Date | Decision (`ADOPTED` \| `DEFERRED` \| `SKIPPED`) | 4-Gate Value & Non-Regression Reasoning |
|---|---|---|---|
| `v1.5.0` | `<YYYY-MM-DD>` | `ADOPTED` | Initial baseline adoption at level `<Ln>`; gates of that level configured. |
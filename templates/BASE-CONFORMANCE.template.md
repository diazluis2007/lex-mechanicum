# Project Conformance & Governance Manifest (`BASE-CONFORMANCE.md`)

> Binds `BASE-TECHNICAL-SPECIFICATION.md` (§16) to concrete deterministic commands, vocabularies, budgets, shrinking debt ratchets, and dynamic upstream upgrade decisions for this repository.

- **Enforced Spec Version:** `v1.1.0` (`SHA256: <12_HEX>`)
- **Upstream Spec Repo:** `https://github.com/diazluis2007/lex-mechanicum.git`
- **Profile & Active Modules:** `<Profile>` · Modules: `<S, I, A, O, D, T>`
- **Declared Maturity Level (§0.8):** `<L1 | L2 | L3>` (only ratchets upward; lowering requires an ADR)
- **Single Hermetic Offline Verification Command (§7):** `./scripts/verify`
- **Phase-8 Golden Validation Command (Rule 21, from L2):** `./scripts/verify --evals`
- **Networked Upstream Discovery Command (Rule 23):** `<e.g., python3 tools/gov.py spec-sync --check>`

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
- **Anti-Slop Lint Rule Set (§7.6, `G-LINT`):**
  `<name@version per language; e.g., for TS/JS evaluate dmmulroy/anti-slop (Oxlint), Factory-AI/eslint-plugin, or antfu/eslint-plugin-slop>` · Disabled rules: `<none | rule — Verifier justification>`
- **Back-Pressure Round Budget (`A8`):** `<default: 3 rounds of verify + agent review before human handover>`
- **Feature Flag Registry (`O6`, optional):** `<platform>` · `<flag | owner | req | removal criterion | expiry>`
- **Hermetic Container Invocation (`M8`):**
  `docker run --rm --user $(id -u):$(id -g) --cap-drop=ALL --security-opt=no-new-privileges --read-only --tmpfs /tmp --network=none -v "$PWD:/workspace:ro" ...`

---

## 2. Automated Gate Mapping (`M1–M16` & Appendix A)

| Gate | Rules Covered | From Level | Concrete Script / Tool in This Repo | Status |
|---|---|---|---|---|
| **G-SPEC** | `§0, §16, R22` | L1 | `<e.g., python3 tools/gov.py check-spec>` | Pending / Active |
| **G-TEST** | `M5, M6, §7` | L1 | `<e.g., python3 tools/gov.py check-test-budget && pytest>` | Pending / Active |
| **G-LINT** | `M3, §7.6` | L1 | `<e.g., oxlint -c .oxlintrc.json>` | Pending / Active |
| **G-HYGIENE** | `M8, M11, M13, §10, O6` | L1 | `<e.g., gitleaks + python3 tools/gov.py check-changelog>` | Pending / Active |
| **G-TRACE** | `M1, M2, R1–4, R6–11` | L2 | `<e.g., python3 tools/gov.py check-traceability>` | Pending / Active |
| **G-GRAPH** | `M9, M13, R16–20` | L2 | `<e.g., python3 tools/gov.py check-graph>` | Pending / Active |
| **G-EVAL** | `Phase 8, I5, R21` | L2 | `<e.g., python3 tools/gov.py run-golden-evals>` | Pending / Active |
| **G-CLONE** | `M2, R5a–5c` | L2 (5a) / L3 (5b–5c) | `<e.g., python3 tools/gov.py check-clones --ast --minhash --io>` | Pending / Active |
| **G-FLOW** | `M5, M13, R12–15` | L2 (static) / L3 (runtime) | `<e.g., python3 tools/gov.py check-flows-and-callers>` | Pending / Active |

---

## 3. Monotonically Shrinking Legacy Debt Ratchet (Rule 11)

> CI fails immediately if any unlisted violation appears, OR if an item listed below is fixed/deleted without shrinking its count here.

- **Untagged Legacy Units (Rule 2):** `0` entries
- **Reviewed Structural/Behavioral Similarities (Rule 5):** `0` entries
- **Framework/Dynamic Entrypoints Exempt from Static Caller (Rule 13):** `0` entries
- **Verifier-Approved Test Ceiling Exceptions (§7):** `0` entries
- **Pre-Existing Anti-Slop Lint Findings (§7.6):** `0` entries

---

## 4. Dynamic Upstream Specification Evaluation Log (§0.4, §16.2)

> Maintained automatically by the AI agent when inspecting upstream releases from `Upstream Spec Repo`. Prevents repetitive re-evaluation and records non-regression proof for every adopted update.

| Upstream Tag | Evaluated Date | Decision (`ADOPTED` \| `DEFERRED` \| `SKIPPED`) | 4-Gate Value & Non-Regression Reasoning |
|---|---|---|---|
| `v1.1.0` | `<YYYY-MM-DD>` | `ADOPTED` | Initial baseline adoption at level `<Ln>`; gates of that level configured. |
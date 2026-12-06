# Project Conformance & Governance Manifest (`BASE-CONFORMANCE.md`)

> Binds `BASE-TECHNICAL-SPECIFICATION.md` (§16) to concrete deterministic commands, vocabularies, budgets, shrinking debt ratchets, and dynamic upstream upgrade decisions for this repository.

- **Enforced Spec Version:** `v1.0.0` (`SHA256: <12_HEX>`)
- **Upstream Spec Repo:** `https://github.com/diazluis2007/lex-mechanicum.git`
- **Profile & Active Modules:** `<Profile>` · Modules: `<S, I, A, O, D, T>`
- **Single Hermetic Verification Command (§7):** `./scripts/verify`
- **Phase-8 Golden Validation Command (Rule 21):** `./scripts/verify --evals`

---

## 1. Stack Bindings, Closed Vocabularies & Budgets (§4, §7, §8)

- **Code-Unit Tagging Granularity (Rule 2):**
  `<e.g., All functions, methods, route handlers, and CLI commands carry [fn:ID]; excludes trivial 1-line getters/DTOs and inline lambdas <= 3 lines>`
- **Canonical `object.verb` Verbs (Rule 1):**
  Core: `parse`, `validate`, `compute`, `transform`, `format`, `create`, `read`, `list`, `search`, `update`, `delete`, `persist`, `emit`, `fetch`, `orchestrate`, `verify`
  Domain extensions: `<none | domain:verb>`
- **Project Graph File & Relations (Rules 16–20):**
  File: `docs/project-graph.jsonl` · Allowed `rel`: `implements`, `calls`, `verifies`, `depends_on`, `publishes_event`, `consumes_event`, `consumes_contract`, `supersedes`.
- **Test Sobriety Ceilings (§7):**
  Max `5` test cases/file · Max Cyclomatic Complexity `CCN <= 3` per test · Max `8` rows per parameterized equivalence table · Unit timeout `<= 500ms` · Integration timeout `<= 5s`.
- **Hermetic Container Invocation (`M8`):**
  `docker run --rm --user $(id -u):$(id -g) --cap-drop=ALL --security-opt=no-new-privileges --read-only --tmpfs /tmp --network=none -v "$PWD:/workspace:ro" ...`

---

## 2. Automated Gate Mapping (`M1–M16` & Appendix A)

| Gate | Rules Covered | Concrete Script / Tool in This Repo | Status |
|---|---|---|---|
| **G-SPEC** | `§0, §16, R22–24` | `<e.g., python3 tools/gov.py check-spec>` | Pending / Active |
| **G-TRACE** | `M1, M2, R1–4, R6–11` | `<e.g., python3 tools/gov.py check-traceability>` | Pending / Active |
| **G-CLONE** | `M2, R5a–5c` | `<e.g., python3 tools/gov.py check-clones --ast --minhash --io>` | Pending / Active |
| **G-FLOW** | `M5, M13, R12–15` | `<e.g., python3 tools/gov.py check-flows-and-callers>` | Pending / Active |
| **G-GRAPH** | `M9, M13, R16–20` | `<e.g., python3 tools/gov.py check-graph>` | Pending / Active |
| **G-TEST** | `M5, M6, §7` | `<e.g., python3 tools/gov.py check-test-budget && pytest>` | Pending / Active |
| **G-EVAL** | `Phase 8, I5, R21` | `<e.g., python3 tools/gov.py run-golden-evals>` | Pending / Active |
| **G-HYGIENE** | `M8, M11, M13, §10` | `<e.g., gitleaks + python3 tools/gov.py check-changelog>` | Pending / Active |

---

## 3. Monotonically Shrinking Legacy Debt Ratchet (Rule 11)

> CI fails immediately if any unlisted violation appears, OR if an item listed below is fixed/deleted without shrinking its count here.

- **Untagged Legacy Units (Rule 2):** `0` entries
- **Reviewed Structural/Behavioral Similarities (Rule 5):** `0` entries
- **Framework/Dynamic Entrypoints Exempt from Static Caller (Rule 13):** `0` entries
- **Verifier-Approved Test Ceiling Exceptions (§7):** `0` entries

---

## 4. Dynamic Upstream Specification Evaluation Log (§0.4, §16.2)

> Maintained automatically by the AI agent when inspecting upstream releases from `Upstream Spec Repo`. Prevents repetitive re-evaluation and records non-regression proof for every adopted update.

| Upstream Tag | Evaluated Date | Decision (`ADOPTED` \| `DEFERRED` \| `SKIPPED`) | 4-Gate Value & Non-Regression Reasoning |
|---|---|---|---|
| `v1.0.0` | `2026-12-05` | `ADOPTED` | Initial baseline adoption; all active module gates configured. |
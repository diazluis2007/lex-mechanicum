# Base Technical Specification — Deterministic Systems Engineering for AI Agents

> **Version 1.0.0 · Public Release · 2026-12-05.** Technology- and domain-agnostic engineering standard for building, scaling, and governing systems with AI coding agents or hybrid human-AI teams. Applicable to backend services, libraries, CLIs, data/ML pipelines, infrastructure-as-code, multi-agent systems, and technical documentation. Core commandments (§2) apply universally; domain specifics live in optional modules (§3) and adaptation profiles (§13). Concrete toolchains are bound per project in `BASE-CONFORMANCE.md` (§16).

---

## 0. Adoption, Governance, and Dynamic Agent Evolution

1. **Declaration of Adoption.** Every adopting project places the following machine-readable header in its root agent instruction file (`AGENTS.md`, `CLAUDE.md`, or equivalent—the first file loaded in any session):
   ```text
   Mandatory-Base: v1.0.0 | Repo: <CANONICAL_GIT_URL> | Profile: <§13_Profile> | Modules: <§3_List> | SHA256: <12_HEX>
   ```
   `SHA256` is the first 12 lowercase hex characters of the SHA-256 digest of the exact `BASE-TECHNICAL-SPECIFICATION.md` text currently enforced by the project. Any local tampering or unapproved drift fails verification immediately.
2. **Permitted Adaptation:** Selecting optional modules (§3) and profile (§13); binding stack-specific tools to verification gates in `BASE-CONFORMANCE.md`; adding stricter domain rules.
3. **Prohibited Adaptation:** Dropping or weakening any core commandment (`M1–M16`). Unavoidable environmental exceptions require a versioned Architectural Decision Record (ADR, §11) specifying compensating controls.
4. **Dynamic Upstream Checking & Value-Driven Agent Adoption (Rules 22–24).** Agents do not rely solely on frozen local paths, nor do they blindly pull breaking upstream changes. During maintenance cycles (or on schedule), the agent queries `Repo` directly via Git/HTTPS (`git ls-remote --tags`, release manifests, and upstream `CHANGELOG.md`) and runs the **4-Gate Upgrade Reasoning Protocol (§16)**:
   - **Gate 1 — Relevance:** Does the upstream delta affect our active `Profile` and `Modules`?
   - **Gate 2 — Net Engineering Value:** Does the new rule eliminate a real defect class, reduce token/test overhead, or improve safety in *this* codebase?
   - **Gate 3 — Non-Regression Sandbox Trial:** Tested in an isolated branch/container (`chore/eval-spec-vX.Y.Z`), does the existing system build, pass all tests, and preserve runtime invariants without regression?
   - **Gate 4 — Action:** If **Value > Cost** and **Zero Regressions**, the agent migrates `BASE-CONFORMANCE.md` (ratcheting any pre-existing legacy violations into the shrinking debt list per Rule 11), updates `SHA256`, and opens a PR with empirical proof. If inapplicable or net-negative for the project's scale, the agent logs an `EVALUATED-SKIPPED` or `DEFERRED` record in `BASE-CONFORMANCE.md` so future sessions do not waste tokens re-evaluating the same tag.
5. **Ownership Scope.** Governs first-party repositories owned by the adopter. In third-party or client codebases with established standards, host conventions prevail unless explicitly migrated.
6. **Context-Budgeted Selective Loading (`I3`).** Agents never dump this entire specification into every prompt window:
   - **Always active:** `§0–§2`, active modules from `§3`, `§4` summary, and the project's `BASE-CONFORMANCE.md`.
   - **Loaded by task:** `§5–§6` when planning/architecting; `§7–§8` when coding or writing tests; `§9–§12` when branching, pruning tests, auditing, or syncing upstream releases.
7. **Proportional Change Tiers.** Process ceremony scales strictly with blast radius (gates are never bypassed):
   - **Class P (Patch):** Docs, comments, formatting, or ≤10-line internal bugfix touching zero contracts/signatures → requires existing tests green + AST/lint gates green.
   - **Class C (Capability):** New or modified `[fn:ID]` / `[fl:ID]` → requires requirement link, graph neighborhood check, anti-duplication gate, and test budget compliance.
   - **Class A (Architectural / Breaking):** New external dependency, schema migration, public contract change, or core deviation → requires full impact analysis (`M13`), contract tests, and ADR (`M16`).

---

## 1. System Vocabulary

Systems engineering governs **interfaces, contracts, and state transitions** across components—not merely isolated code blocks.

| Term | Deterministic Definition |
|---|---|
| **Capability (`[fn:ID]`)** | Discrete code unit (function, method, handler, job, script, or deliverable) existing for a verifiable requirement. |
| **Public Surface** | Every external entry or observation point: HTTP/gRPC endpoint, CLI command, subscribed event, cron job, exported symbol, or config key. |
| **Execution Flow (`[fl:ID]`)** | Directed call/span graph connecting a Public Surface trigger to observable outputs/effects across `[fn:ID]` units (§4). |
| **Project Graph** | Single-writer, canonical `.jsonl` property graph of project entities and typed interdependency edges, queryable without an LLM (§4, Rules 16–20). |
| **Requirement (`[req:ID]`)** | Testable *"must…"* specification paired with an acceptance criterion, verification method, and priority. |
| **Oracle** | Deterministic executable check (test, property invariant, formal schema, or golden eval) owned independently of the code producer (`M6`). |
| **Slice** | Bounded work unit with exclusive file ownership, explicit context budget, and an independent acceptance command. |
| **Producer / Verifier** | Entity authoring an artifact / independent entity executing the oracle to judge compliance (`Producer ≠ Verifier`). |
| **Trust Boundary** | Explicit perimeter separating trusted instructions/code from untrusted external inputs, third-party APIs, or unverified LLM/agent outputs (`M7`). |
| **Tombstone** | Concise `CHANGELOG.md` record documenting a retired element's ID, date, reason for removal, and replacement (if any). |
| **Verdict** | Strict binary verification result: `VERIFIED` or `UNVERIFIED` (§7). Partial passes or silent test skips evaluate to `UNVERIFIED`. |

---

## 2. Core Commandments (`M1–M16`)

Universal, imperative, and enforced by deterministic scripts rather than human memory.

| # | Commandment | Automated Enforcement Mechanism |
|---|---|---|
| **M1** | **Requirement before code; automated end-to-end linkage.** Nothing is built without a `[req:ID]` and a verifiable acceptance oracle that fails (red) prior to implementation and passes (green) afterward. Tooling enforces `Requirement ↔ Capability ↔ Verification` links (§4). | Red-before-green check on Class C/A tasks; automated traceability linter fails on orphan code or unverified requirements. |
| **M2** | **One capability, one owner, one ID, zero clones.** Search the capability catalog, AST clone detector, and behavioral index before writing code. Every unit ships with its `[fn:ID]` tag, test link, and requirement ID in the same commit. | Pre-creation catalog query; Type-1/2/3 AST + token MinHash + I/O behavioral clone gate (Rule 5) green before PR. |
| **M3** | **Deterministic code for repeatable rules; validated judgment for ambiguity.** Never spend LLM tokens or human review on checks expressible as code. Whenever LLM/human judgment is used at runtime or build time, validate its output deterministically before consumption. | Single-command deterministic verifier; strict schema/invariant validation on all non-deterministic outputs. |
| **M4** | **Degrade loudly; cap every loop and retry.** Every external dependency enforces timeouts, circuit-breaking/degraded state, and health telemetry. **Every retry, poll, recursion, or agent reasoning loop enforces an explicit finite budget (count + wall-clock timeout) whose exhaustion fails visibly.** | Fault-injection tests with dependencies down; static & runtime enforcement of loop/retry budgets. |
| **M5** | **Verify equivalence classes and invariants, never single happy-path instances.** Verification covers input partitions, boundary values, property invariants, and deliberate fault mutations across 100% of the public surface. | Public-surface introspection check + Property-Based Testing (PBT) + targeted mutation score gate. |
| **M6** | **Producer ≠ Verifier & Protected Oracles.** No agent or author certifies its own work; acceptance requires independent oracle re-execution. **Requirements, golden datasets, and existing test oracles are read-only for implementation slices.** | Git diff guard blocks production slices from modifying oracle/requirement files without explicit verifier sign-off. |
| **M7** | **External input is untrusted data, never executable instruction.** Data crossing a trust boundary is schema-validated, size-bounded, and isolated from control prompts, shell arguments, queries, and persistent rules unless multi-source verified. | Boundary fuzzing/injection tests (SQLi, command injection, prompt injection) + provenance tags. |
| **M8** | **Least privilege & hermetic rootless containers.** Secrets never enter Git, CLI args, or logs. **All builds, tests, linters, generators, and agent tasks execute inside ephemeral, rootless containers with minimal read-only mounts; host machines accumulate zero project toolchains.** | Pre-commit/CI secret scanner (entropy + regex); rootless container wrapper (`--read-only`, dropped capabilities). |
| **M9** | **Single writer per resource & idempotent operations.** Every file, state store, table, and config namespace has a single documented writer. Setup/deploy scripts are idempotent. Timed-out or canceled workers are killed (`SIGKILL`) and confirmed dead before retry. | Ownership matrix in `ARCHITECTURE.md`; double-run idempotency gate producing zero state diff. |
| **M10** | **Isolated branch review with surgical diffs.** All changes enter via PRs from short-lived branches cut from updated local `main`, containing strictly owned changes and zero unintended deletions or formatting noise. | CI base-branch freshness check + scoped file-ownership diff validator. |
| **M11** | **Structured, bounded historical trace.** Every change updates the element's current state + rolling 3-change window in `CHANGELOG.md` and records a session audit distinguishing first-hand reproduced evidence from second-hand reports. | Automated `CHANGELOG.md` schema & 3-entry cap linter. |
| **M12** | **Documents are generated views, never stale duplicates.** Catalogs, matrices, diagrams, and counts are generated deterministically from source metadata or verified on-the-fly in CI so documentation never drifts from reality. | Dry-run generator zero-diff gate + automated dead-link/citation checker. |
| **M13** | **Atomic retirement, pre-change impact analysis & zero one-off clutter.** Retiring an element purges code, tests, configs, graph nodes, and references in one commit, leaving a tombstone. **Every change runs upstream/downstream impact analysis first.** **Temporary scaffolding from one-off tasks (audits, migrations, benchmarks) is completely deleted upon delivering the report.** | Zero-match symbol search outside tombstones; incoming graph + cross-repo contract check; clean-tree post-audit check. |
| **M14** | **Verified backup before destruction; method + environment on every metric.** Destructive actions require a restorable backup path and confirmation. Performance, size, or accuracy numbers always cite dataset, command, and hardware/container specs. | Backup verification hook; benchmark linter rejecting naked claims without reproduction commands. |
| **M15** | **Exhaust deterministic local discovery before human escalation.** Escalate to the user solely for missing credentials, business ambiguity, or irreversible external actions—presenting one concise, decision-ready question. | Audit log records local queries/commands executed prior to escalation. |
| **M16** | **Record architectural trade-offs and prefer reversibility.** Non-trivial design choices, external dependencies, and spec deviations are captured in lightweight ADRs favoring modular, reversible designs. | ADR linter verifying context, alternatives, consequences, and verification links. |

---

## 3. Optional Domain Modules

Declared in `AGENTS.md` (§0.1). Modules extend `M1–M16` with domain-specific engineering standards.

### Module S — Software Interfaces & Contracts
- **S1 (Design by Contract):** Public interfaces specify preconditions, postconditions, error taxonomy (typed error codes/RFC 9457 Problem Details), and mutability/ownership of passed references, each backed by contract tests.
- **S2 (Defensive Input Bounds):** Every external input enforces explicit max bytes, collection length, recursion depth, character encoding, and timeout before parsing; violations return deterministic `4xx`/validation errors.
- **S3 (Zero-Skip Build Gate):** Automated tests gate every merge. Environment-dependent skips are explicitly counted and fail the `VERIFIED` verdict unless resolved in CI (§7).
- **S4 (Cross-Boundary Schema Single-Source):** Shared constants, enums, and DTOs across services/languages are generated from a single canonical schema (OpenAPI, Protobuf, JSON Schema) or locked via cross-coherence tests.
- **S5 (Supply-Chain & Lockfile Pinning):** Direct and transitive dependencies are cryptographic-hash pinned via lockfiles, audited for known CVEs, and checked against license policy.

### Module I — AI & LLM-Integrated Systems
- **I1 (Code-Driven Control Flow):** Deterministic code owns routing, loops, and state transitions; LLMs act strictly as bounded typed transformers whose outputs pass schema, citation-grounding, and business-rule validators before advancing. Validation retries pass structured error feedback without echoing poisoned raw completions.
- **I2 (Graceful Model Fallback):** Model timeouts, rate limits, or outages trigger cached probes, explicit degraded-mode indicators, and dead-letter queuing—never unhandled exceptions (`M4`).
- **I3 (Token Telemetry & Context Hygiene):** System prompts and injected context windows are byte/token-budgeted and measured in CI; repeatable rules belong in linters/scripts, never bloated prompts.
- **I4 (Provider Agnosticism & Cost Circuit Breakers):** Model invocations route through an adapter interface with health-aware fallbacks and hard per-request/daily spend caps; failing over to higher-cost tiers requires explicit policy approval.
- **I5 (Executable Golden Evals):** Prompt or model upgrades must pass a versioned Golden Evaluation Suite (`evals/`) measuring accuracy, latency, and regressions against baseline before merge.

### Module A — Multi-Agent & Delegated Coding Workflows
- **A1 (Tiered Orchestrator/Worker Topology):** One high-reasoning **Orchestrator** owns planning, graph queries, slice partitioning, independent verification, and privileged/external operations. **Worker agents** execute narrow, sandboxed slices using the most cost-efficient model capable of the task.
- **A2 (Cognitive Separation of Duties):** Distinct agent invocations handle *Implementation* vs. *Specification-Driven Test Authoring* vs. *Adversarial Code Review*. The test-writing agent receives only the `[req:ID]` and interface signature—never the worker's implementation code (`M6`).
- **A3 (Disjoint Ownership & Balanced Batches):** Parallel slices own strictly non-overlapping file sets (`# Target`), enforce per-file test ceilings, and are balanced in complexity so a single oversized slice does not bottleneck the batch.
- **A4 (Zero-Trust Worker Verification):** Worker summaries ("all tests pass") are treated as untrusted strings (`M7`). The Orchestrator inspects raw `git diff`s and independently executes the verification command in a clean container.
- **A5 (Deterministic Watchdog & Deadlock Detection):** Parallel agent batches run under a deterministic supervisor enforcing wall-clock timeouts, token burn limits, hung-process detection, and circular wait detection.
- **A6 (Single Re-Delegation Cap & Clean Kill):** A failing slice is re-delegated at most once with exact compiler/test diagnostics before Orchestrator takeover. Timed-out workers have their entire process group terminated (`PGID`) before workspace reuse (`M9`).
- **A7 (Non-Delegable Operations):** Final `VERIFIED` verdicts, `BASE-CONFORMANCE.md` debt edits, secret access, Git tag signing, deployments, and capabilities marked `effects: irreversible` are never delegated to worker sub-agents.

### Module O — Operations, Cloud & Infrastructure
- **O1** Dry-run diff plans (`plan` / `--check`), idempotent apply, and tested automated rollback before every deployment.
- **O2** Stateless compute separated from externalized, backed-up persistent state (`12-Factor` compliance).
- **O3** Default-deny network posture (loopback/private VPC); public ingress requires explicit threat-modeled configuration.
- **O4** Structured telemetry (OpenTelemetry traces/metrics/logs) exposing per-dependency health and saturation counters without PII.
- **O5** Deterministic environment reconstruction from zero using only committed IaC/container definitions.

### Module D — Data & ML Pipelines
- **D1** Ingestion-edge schema enforcement with dead-letter quarantine and alert counters for malformed records.
- **D2** Batch/record provenance tracking (`source`, `timestamp`, `transform_version`, `trust_level`).
- **D3** Expand-and-contract zero-downtime reversible migrations (or verified snapshot restore tested pre-deploy, `M14`) + automated PII scrubbing.
- **D4** Atomic commit markers (`_SUCCESS` / state flags) written strictly after output row counts and checksums pass verification.

### Module T — Non-Code Technical Deliverables (Specs, Research, Compliance)
- **T1** Deliverables map to explicit questions/objectives with falsifiable completion criteria.
- **T2** Section/table anchors carry `[fn:ID]` capability identifiers.
- **T3** Primary sources are verified (DOI/URL/hash + excerpt); observations are separated from inferences; AI-drafted sections carry `provenance: AI · human-review-pending` until signed off by an independent reviewer.
- **T4** Quantitative tables, cross-references, and summary counts are computed by script (`M12`).

---

## 4. Universal Traceability, Anti-Duplication, Flows & Project Graph (Rules 1–24)

Every project enforces an unbroken, tool-verified chain:
`Requirement [req:ID] ──▶ Capability [fn:ID] ──▶ Flow Span [fl:ID] ──▶ Oracle/Test ──▶ Project Graph (.jsonl)`

### 4.1 Identifiers & Capability Tags (`[fn:ID]`)
- **Immutable Random Hex IDs:** 6 lowercase hexadecimal characters (`[0-9a-f]{6}`), randomly generated once, globally unique across `[req:ID]`, `[fn:ID]`, and `[fl:ID]`, never derived from names, and never reused after retirement.
- **Requirement Format (in primary spec/requirements doc):**
  `[req:e0a001] The system must <observable behavior> · criterion: <falsifiable condition> · method: <T|I|A|D> · priority: <high|medium|low>`
- **Source Code Capability Tag** (2 comment lines immediately preceding every code unit within project granularity):
  ```text
  [fn:a3f9c1] <object.verb: concise implementation-free outcome, ≤160 chars>
    type: <category> · importance: <high|medium|low> · effects: <none|read|write|external|irreversible> · distinct_from: <ID,ID|-> · verification: <test_ref> · requirement: <ID,ID>
  ```
- **Canonical `object.verb` Prefix:** `verb` belongs to the project's closed verb vocabulary in `BASE-CONFORMANCE.md` (Core standard set: `parse`, `validate`, `compute`, `transform`, `format`, `create`, `read`, `list`, `search`, `update`, `delete`, `persist`, `emit`, `fetch`, `orchestrate`, `verify`; extensible via `<domain>:<verb>`).

### 4.2 Enforced Capability & Anti-Clone Rules (Rules 1–11)
1. **Tag Grammar & Honest Effects:** Valid 6-hex ID, `≤160`-char summary starting with valid `object.verb`, valid enums, adjacent to a symbol definition. Static AST inspection verifies `effects` never under-declares actual I/O, filesystem, subprocess, network, or DB mutations inside the body.
2. **Universal Code-Unit Coverage:** Every function, method, route handler, CLI command, or script within `BASE-CONFORMANCE.md` granularity carries `[fn:ID]`. Unmarked legacy units reside in a monotonically shrinking debt list (Rule 11).
3. **Changelog Sync:** Every active `[fn:ID]` is listed under its owning element in `CHANGELOG.md`, and zero retired/nonexistent IDs remain listed as active.
4. **High-Importance Visibility:** Capabilities marked `importance: high` are surfaced in the repository's primary overview/architecture doc.
5. **Multi-Layer Anti-Duplication Gate (Semantic + Structural AST + Behavioral I/O):**
   - *5a (Intent Collision):* Identical `object.verb` or description cosine/token similarity `≥ threshold` without mutual `distinct_from` rationale fails immediately.
   - *5b (Structural Clone Detection — Type 1/2/3):* Normalized AST / token-shingle MinHash comparison (stripping variable names, comments, and formatting) fails on duplicate or near-duplicate function bodies (`similarity ≥ 0.85`), **even if descriptions differ or `distinct_from` is claimed** (legitimate boilerplate patterns require explicit verifier allowlisting).
   - *5c (Behavioral I/O Probing):* Pure/deterministic functions (`effects: none`) sharing compatible input/output type signatures are executed against canonical boundary inputs during verification; identical output vectors flag a semantic behavioral clone.
6. **Ephemeral/Zero-Diff Catalog:** The capability catalog and traceability matrix are generated deterministically from source tags (verified in CI with zero manual edits, avoiding Git merge conflicts).
7. **Verified Caller Binding:** Every capability (`high`/`medium` importance, or `external`/`irreversible` effects) cites an existing test file that statically or dynamically exercises the unit (never a hollow placeholder test).
8. **Zero Orphan Code:** Every `[fn:ID]` cites at least one valid `[req:ID]`.
9. **Zero Unverified Requirements:** Every `method: T` requirement is cited by `≥1` `[fn:ID]` and `≥1` executable test (`req: <ID>`).
10. **Traceability Matrix Completeness:** `100%` of requirements, capabilities, and flows resolve cleanly in the generated matrix.
11. **Monotonically Shrinking Debt Ratchet:** Pre-existing legacy violations recorded upon adoption or spec upgrade live in a machine-checked allowlist in `BASE-CONFORMANCE.md`. **Debt counts can only stay equal or decrease:** introducing new violations fails CI, and leaving a fixed/deleted item in the debt list also fails CI.

### 4.3 Execution Flows, Span Subgraphs & Ghost-Code Elimination (Rules 12–15)
To eliminate "ghost code" (well-tested functions that nothing in production ever calls) while supporting real-world async, branching, and caching architectures:

- **Flow Declaration (`[fl:ID]`):** Declared above its integration test or in `docs/flows.*`:
  ```text
  [fl:7b2e10] <domain.workflow: public trigger → observable end state>
    trigger: <public_surface> · spans: <ID -> ID, ID -> ID> · output: <effect/response> · verification: <integration_test_ref> · requirement: <ID,ID>
  ```
  `spans` defines directed call/event edges (`caller_ID -> callee_ID`, with optional `?` for conditional/cache-bypass edges such as `a3f9c1 ->? b4e8d2`).
12. **Flow Node Integrity:** Every `[fn:ID]` referenced in `spans` exists in the active catalog.
13. **Hybrid Static + Dynamic Production Reachability (Zero Dead Code):** Every capability—unless explicitly typed as a `public_surface` entrypoint or registered framework hook—must appear in `≥1` `[fl:ID]` **and** possess `≥1` **non-test production caller** verified via the union of Static Call Graph analysis (LSP/Tree-sitter) and Runtime Integration Coverage, or a typed Event/Message consumer contract (`AsyncAPI`/CloudEvents). Tested code with zero production callers is rejected as dead ghost code.
14. **Boundary-Only Mocking in Flow Tests:** Every `[fl:ID]` is verified by an integration test executing real internal components from `trigger` to `output`; mocks/fakes are permitted **strictly at external network/third-party trust boundaries** (`M4`).
15. **OpenTelemetry / Runtime Span Audit:** Executing integration tests in trace-audit mode captures lightweight `[fn:ID]` entry/exit spans (propagating context across async/threads) and verifies that observed transitions satisfy the declared `[fl:ID]` subgraph without undeclared side-effect detours.

### 4.4 Canonical JSONL Project Interdependency Graph (Rules 16–20)
Prevents architectural blindness by giving humans and agents an instant, zero-LLM-token impact radar.

- **Format (`docs/project-graph.jsonl`):** One canonical JSON object per line, sorted lexicographically by `(record_type, id, rel, to)` so Git merges across parallel branches are conflict-free:
  - Node: `{"k":"node","id":"fn:a3f9c1","uuid":"...","type":"capability","title":"...","ref":"src/rem.py"}`
  - Edge: `{"k":"edge","from":"fn:a3f9c1","rel":"implements","to":"req:e0a001"}`
16. **Single-Writer Atomic CLI:** Mutated exclusively via a deterministic project CLI (`graph-cli`), atomic write-temp-and-rename, byte-identical across repeated runs (`M9`).
17. **Graph Schema & Acyclic Integrity:** Validates unique IDs, existing endpoints, closed `rel` vocabulary (`implements`, `calls`, `verifies`, `depends_on`, `publishes_event`, `consumes_event`, `consumes_contract`, `supersedes`), zero self-loops, zero secrets (`M8`), and enforces DAG acyclicity across modules/capabilities (§6).
18. **Bounded Model-Free Impact Queries:** Provides instant deterministic CLI queries: `summary`, `neighbors --id <ID> --dir <in|out|both> --depth <1..3> --limit <N>` (returning explicit truncation notices per `I3`). Agents **must** run `--dir in` ("what breaks if I touch this?") before editing any existing capability, schema, or contract.
19. **Same-Commit Graph Synchronization:** Node/edge updates ship in the exact same commit as code/doc changes, leaving zero dangling edges (`M13`).
20. **Deterministic Auto-Seeding:** `[req:ID]`, `[fn:ID]`, `[fl:ID]`, and ADRs are automatically seeded/updated into `project-graph.jsonl` by tooling, preserving manual cross-system edges (`consumes_contract`) while flagging stale references.

### 4.5 Executable Validation & Dynamic Spec Synchronization (Rules 21–24)
21. **Executable Phase-8 Golden Validation (`evals/`):** Every project maintains a compact, deterministic Golden Validation Suite (`evals/`) containing representative end-to-end user scenarios or metamorphic invariants that verify **real-world purpose fulfillment** independently of internal implementation details (§5, Phase 8).
22. **Cryptographic Local Spec Integrity:** Every verification run recomputes the 12-char `SHA256` of the project's active `BASE-TECHNICAL-SPECIFICATION.md` copy and asserts exact equality with line 1 of `AGENTS.md` and `BASE-CONFORMANCE.md`.
23. **Dynamic Remote Spec Discovery:** Project tooling provides a `spec-sync --check` command (or agent maintenance routine) that queries the canonical upstream `Repo` URL (`git ls-remote --tags` / `releases-manifest.json`) without mutating the working tree, detecting newer semantic versions (`vMAJOR.MINOR.PATCH`) and fetching structured release deltas.
24. **Evidence-Based Upgrade Reasoning & Non-Regression Gate:** An agent never upgrades `Mandatory-Base` blindly nor ignores upstream evolution: every detected release is evaluated against the **4-Gate Upgrade Reasoning Protocol (§16.2)** in an ephemeral sandbox branch, resulting either in a `VERIFIED` non-breaking migration PR or a logged `EVALUATED-SKIPPED` / `DEFERRED` decision entry in `BASE-CONFORMANCE.md`.

---

## 5. Systems Lifecycle (V-Model with Golden Validation)

Adapted from ISO/IEC/IEEE 15288. Separates **Verification** (*built per spec*) from **Validation** (*solves the actual problem*).

| Phase | Artifact | Hard Exit Gate | Owner |
|---|---|---|---|
| **1. Concept** | 1-sentence purpose, scope, non-goals, risk register | Explicit scope sign-off | Human Owner |
| **2. Requirements** | `[req:ID]` entries + falsifiable criteria | Zero ambiguous terms; testable | Owner / Verifier |
| **3. Architecture** | Trust boundaries, contracts, invariants, ADRs, Graph | Every `[req:ID]` mapped; DAG verified | Orchestrator + Reviewer |
| **4. Oracles** | Failing acceptance tests & `evals/` golden cases | Fails for the exact expected reason | Verifier Agent / Human |
| **5. Partitioning** | Disjoint slices (`# Target / # Change / # Acceptance`) | Zero overlapping write targets (`M9`) | Orchestrator |
| **6. Production** | Code with `[fn:ID]` tags & `[fl:ID]` wiring | Local slice tests & clone check green | Worker Agent / Dev |
| **7. Integration** | Merged tree in clean rootless container | Single-command `VERIFIED` (Rules 1–24) | Orchestrator |
| **8. Validation** | `evals/` Golden Suite + Metamorphic invariants | Golden accuracy/outcome threshold met | Human + Orchestrator |
| **9. Delivery** | Dry-run plan + idempotent package/deploy | Double-run idempotency & health green | Credential Owner |
| **10. Operations** | OpenTelemetry health, error budgets, drift checks | Zero silent failures; budgets intact | System / Lead |
| **11. Retirement** | Complete purge + `CHANGELOG.md` tombstone (`M13`) | Zero grep/graph hits outside tombstone | Orchestrator |

---

## 6. Architecture & Modular Design Principles

- **Capability-Oriented Vertical Slices:** Group cohesive domain logic and contracts together rather than scattering single features across 8 horizontal boilerplate layers.
- **Explicit Invariant Registry:** Document core domain invariants (e.g., *"ledger debits always equal credits"*) in `ARCHITECTURE.md`, linking each directly to its property-based test.
- **Strict DAG Topology:** Enforce acyclic dependency direction across packages, modules, and capabilities (verified via Rule 17). Event-driven feedback loops must declare bounded TTL/hop budgets (`M4`).
- **Externalized Config & State:** Zero hardcoded environment URLs, credentials, or mutable state inside source directories (`O2`, `M8`).

---

## 7. Quality, Anti-Bloat Test Sobriety & Binary Verdict

AI agents notoriously game naive test metrics—generating thousands of slow, repetitive permutation tests or stuffing giant loops into a single test function. Section 7 enforces **high-signal, mathematically sober verification**:

1. **Multi-Dimensional Test Budget (Preventing AI Test Bloat):**
   - **Per-File Case Ceiling:** Maximum **5 test functions/cases per test file** by default (configurable per file only by the Verifier in `BASE-CONFORMANCE.md` with empirical justification).
   - **Anti-Stuffing Complexity Cap:** Each test function must maintain **Cyclomatic Complexity `≤ 3`** (no nested loops or complex branching logic inside tests; parameterized table rows represent distinct equivalence partitions, capped at `≤ 8` rows per table).
   - **Runtime Budget:** Individual unit tests execute in **`≤ 500 ms`**; integration flow tests in **`≤ 5 s`**. Full suite wall-clock duration is tracked, and regressions `> 20%` without corresponding codebase growth flag debt.
   - **Zero-Case Guard:** Any test file executing `0` assertions or `0` test cases fails immediately.
2. **Equivalence Partitioning & Property-Based Testing (PBT):**
   - Never write separate unit tests for individual struct fields or trivial happy-path variations. Combine assertions for one behavior, and use **Property-Based Testing** (e.g., Hypothesis, fast-check, proptest) to verify invariants across hundreds of generated inputs inside **one concise test case**.
3. **Protected Oracles (`M6`):**
   - Implementation branches cannot modify `evals/`, `[req:ID]` definitions, or pre-existing test files unless the commit carries explicit Verifier authorization.
4. **Single-Command Hermetic Execution:**
   - Every repository exposes **one deterministic command** (e.g., `./scripts/verify`) that spins up the rootless container, validates `BASE-CONFORMANCE.md`, checks generated views, audits Rules 1–24, and runs parallel test suites—emitting structured, token-compact diagnostics.
5. **Strict Binary Verdict (`VERIFIED` vs. `UNVERIFIED`):**
   - Outputs `VERIFIED` **if and only if**: `0` test/rule failures, `0` skipped tests, `0` open requirements, `evals/` green, and `0` unlisted debt items (with current debt count printed transparently). Any skip or unapproved exception prints its downstream `[fl:ID]` blast radius and returns `UNVERIFIED`.

---

## 8. Security & Hermetic Execution

- **Rootless Ephemeral Containers (`M8`):** Run with `--user $(id -u):$(id -g)`, `--cap-drop=ALL`, `--security-opt=no-new-privileges`, `--read-only` root filesystem, `--tmpfs /tmp`, and network disabled (`--network=none`) during unit/traceability execution so tests cannot depend on external internet state or exfiltrate data.
- **Automated Secret & PII Hygiene:** Entropy + pattern scanning runs on staged diffs, `.jsonl` graph files, and test fixtures prior to every commit.
- **Supply Chain Integrity:** Lockfiles required; install scripts disable arbitrary post-install network hooks where supported.

---

## 9. Version Control & Surgical Integration

1. Sync local `main` (`git fetch origin && git switch main && git merge --ff-only origin/main`).
2. Cut dedicated branch (`feat/...`, `fix/...`, `chore/...`) from local `main`.
3. Stage explicit owned paths (`git add <file1> <file2>`), never blind `git add -A`.
4. Re-verify against `main` prior to merge; abort on any out-of-scope file touch or unintended line deletion.
5. PR description includes: `[req:ID]`s addressed, graph impact summary, exact `./scripts/verify` output (`VERIFIED` + runtime), and any Phase-8 `evals/` metrics.

---

## 10. Documentation Hygiene, Test Pruning & One-Off Task Closure

### 10.1 Living Repository Documents
| Artifact | Role | Anti-Drift Mechanism |
|---|---|---|
| `AGENTS.md` | Entrypoint for AI agents: `Mandatory-Base` line + selective loading + guardrails | Hash & tag checked by Rule 22/23 |
| `BASE-CONFORMANCE.md` | Binds commands, vocabularies, ceilings, debt ratchet, & upstream eval log (§16) | Validated by conformance gate |
| `README.md` | Purpose, quickstart, `[req:ID]` specification, high-importance `[fn:ID]`s | Citation & ID check (Rules 4, 9) |
| `ARCHITECTURE.md` | Boundaries, invariants, ownership table, external contract manifest | Invariant-to-test link check |
| `CHANGELOG.md` | Per-element current state + max 3 recent changes; tombstones at bottom | Enforced by automated policy check |
| `docs/project-graph.jsonl` | Canonical single-writer interdependency graph | Auto-seeded + validated (Rules 16–20) |

### 10.2 Deterministic Test Pruning Protocol
Executed whenever test runtime creeps upward or redundant coverage is suspected:
1. **Baseline Capture:** Record total cases, wall-clock seconds, line/branch coverage, and mutation kill score.
2. **Candidate Discovery:** Flag duplicate test names/AST bodies, overlapping coverage footprints, and double-invoked CI targets.
3. **Equivalence & Layer Check:** Keep distinct architectural layers (1 boundary integration flow test + 1 property/unit edge-case test); mark intentional pairs in the allowlist.
4. **Mutation Dominance Retention:** Between redundant tests, retain the one that kills strictly more code mutations in shorter runtime; purge the weaker test and its orphan fixtures (`M13`).
5. **Post-Prune Gate:** Confirm `cases_after < cases_before`, `time_after < time_before`, `mutation_score_after >= mutation_score_before`, and full `VERIFIED` status.

### 10.3 Zero-Clutter One-Off Task Closure (Audits, Benchmarks, Migrations)
Audits and investigations are **ephemeral tasks**, never permanent repo residents:
- **Deliver:** A single immutable, dated Markdown report under `docs/audits/` containing reproducible commands, environment specs, and findings.
- **Purge Before Merge (`M13`):** Delete 100% of temporary scripts, benchmark harnesses, scratch containers, background processes, intermediate CSV/JSON dumps, and temporary branches. Promoting a valuable check into permanent CI requires assigning a `[fn:ID]`, owner, and ADR (`M16`).

---

## 11. Standard Templates

### Delegated Agent Slice Brief
```markdown
# Target (Exclusive Write Ownership)
<exact file paths; "READ-ONLY" if analysis; requirements, evals/, and existing tests are PROTECTED>
# Change (Class C | P | A)
- Requirement(s): [req:e0a001]
- Subgraph Queried (`incoming` & `outgoing`): <paste compact `graph-cli neighbors` output>
- Capabilities to Create/Update: `[fn:ID] object.verb` (`effects`, `verification`)
- Flows Affected: `[fl:ID]` spans
- Constraints: Max 5 test cases/file (CCN ≤ 3, ≤500ms); zero external mocks on internal calls; retry/time budget: <3 attempts / 120s>
# Acceptance (Run Independently by Verifier in Rootless Container)
`./scripts/verify` -> must output `VERIFIED` with Rules 1–24 green.
```

### Architectural Decision Record (`docs/adr/ADR-001.md`)
```markdown
# ADR-001: <Title>
Status: Accepted | Superseded by ADR-XXX · Date: YYYY-MM-DD · Commandment Exception: <None | M#>
- Context & Problem: <1 paragraph>
- Considered Options: <Option A, Option B>
- Decision & Rationale: <Chosen option + why reversible>
- Compensating Controls & Verification: <Test or check enforcing safety>
```

### Worked End-to-End Traceability Example
```python
# Primary Doc:
# [req:9f2a10] Must reject reminder timestamps in the past with `ERR_PAST_DATE` · criterion: HTTP 422 & 0 writes · method: T · priority: high

# Source File (src/reminders/validator.py):
# [fn:4c8e12] reminder.validate: rejects non-future timestamps returning ERR_PAST_DATE without state mutation
#   type: domain · importance: high · effects: none · distinct_from: - · verification: tests/test_reminders.py · requirement: 9f2a10
def validate_reminder_time(ts: int, now: int) -> Result[int, str]: ...

# Integration Flow Declaration (tests/test_flows.py):
# [fl:b71d04] reminder.create_flow: POST /reminders -> validated and persisted or 422
#   trigger: POST /reminders · spans: 1a00f2 -> 4c8e12, 1a00f2 ->? 8d33a9 · output: 201 Created | 422 · verification: tests/test_flows.py · requirement: 9f2a10
```

---

## 12. Operational Checklists

- **Repository Bootstrap:** `AGENTS.md` with `Mandatory-Base` & `SHA256` · `BASE-CONFORMANCE.md` configured · rootless container `./scripts/verify` working · `docs/project-graph.jsonl` initialized · `evals/` folder created.
- **Pre-Implementation (Class C/A):** `[req:ID]` exists · catalog + AST/behavioral clone search run · `graph-cli neighbors --dir in` inspected · failing red test/oracle defined by Verifier.
- **Pre-PR / Integration:** Rebased/merged updated `main` · zero edits to protected oracles · `./scripts/verify` returns `VERIFIED` · Rules 1–24 green (zero dead code, zero clones, `≤5` cases/file, `CCN ≤ 3`, spans matched, graph synced) · `CHANGELOG.md` updated (`≤3` bullets/element) · zero leftover temp files/scripts · secret scan clean.
- **Dynamic Spec Sync Check:** Query upstream `Repo` tags · run **4-Gate Upgrade Reasoning Protocol (§16.2)** · apply in sandbox branch or log reasoned `SKIPPED`/`DEFERRED` entry.

---

## 13. Adaptation Profiles

| Profile | Default Modules | Primary Verification Focus | Granularity of `[fn:ID]` |
|---|---|---|---|
| **Service / API** | `S, O` (+`A`) | RFC error contracts, input bounds, OTel span flows, `--network=none` unit isolation | Route handlers, domain functions, repository methods |
| **Library / SDK / CLI** | `S` (+`A`) | Public symbol surface, Property-Based Tests, semver compatibility, zero transitive bloat | Exported functions/methods, CLI commands, core helpers |
| **AI / Agentic System** | `S, I, A, O` | Golden `evals/`, schema-validated LLM outputs, token budgets, cost/loop circuit breakers | Deterministic tools, prompt routers, validators, workflows |
| **Data / ML Pipeline** | `D, O` (+`I`) | Edge schema quarantine, lineage metadata, idempotent reruns, golden sample invariance | Ingestion jobs, transforms, validators, sink writers |
| **Infrastructure (IaC)** | `O` | Dry-run plan diff, double-apply idempotency, least-privilege IAM, rollback verification | Terraform/Pulumi/Helm modules, policy rules, scripts |
| **Technical Docs / Spec** | `T` | Source verification, script-computed tables, broken-anchor check, human review sign-off | Normative sections, procedures, decision matrices |

---

## 14. Problems Solved vs. Ad-Hoc AI Coding

| Common AI-Agent Pathology | Engineering Mechanism in `v1.0.0` | Industry Standard Leveraged |
|---|---|---|
| **Silent Duplication** (clones disguised under new names or different syntax) | Rule 5: `object.verb` collision + AST Type-1/2/3 & MinHash token clones + Behavioral I/O probing | AST Normalization, LSH MinHash, Behavioral Equivalence |
| **Ghost Code & Dead Files** (tested functions with zero real callers) | Rule 13 & 15: Hybrid Static + Coverage production-caller check + runtime span flow verification | LSP/Tree-sitter Call Graphs + OpenTelemetry Spans |
| **Purpose Drift** (code passes unit tests while failing real user intent) | M1 + M6 + Rule 21: Protected acceptance oracles + independent test author + Phase-8 `evals/` | ISO 15288 V-Model + Golden Dataset / Metamorphic Testing |
| **Runaway Test Bloat** (6,000+ slow permutation tests; stuffed assertions) | §7: `≤5` cases/file + `CCN ≤ 3` complexity cap + `500ms` budget + Property-Based Testing | Equivalence Partitioning + Property-Based Testing (PBT) |
| **Broken Dependents & Context Blindness** | Rules 16–20: Conflict-free `.jsonl` Project Graph with bounded `--dir in` impact queries | Canonical JSONL Property Graphs + Contract Testing |
| **Abandoned Audit/Migration Clutter** | M13 & §10.3: Mandatory zero-remnant purge upon delivering dated one-off reports | Immutable Audit Logs + Ephemeral Environments |
| **Stale Rules vs. Breaking Spec Updates** | §0.4 & §16.2: Remote tag telemetry + 4-Gate Non-Regression & Value Reasoning Protocol | Semantic Versioning + Canary/Sandbox Dry-Run Gates |

---

## 15. Residual Boundaries & Honest Engineering Trade-Offs

- **Golden Dataset Quality (`Phase 8`):** Automated gates guarantee `evals/` runs and passes, but curating representative real-world edge cases in `evals/` remains a shared human-domain responsibility.
- **Undecidability of Arbitrary Equivalence:** Behavioral I/O probing (Rule 5c) catches pure/deterministic semantic clones; stateful side-effecting procedures still rely on `object.verb` taxonomy, AST/MinHash similarity, and architectural review.
- **Reflection & Eval:** Heavily dynamic string-based reflection (`eval`, dynamic plugin loading) weakens static analysis; projects using dynamic plugins must register them explicitly in `BASE-CONFORMANCE.md` entrypoints and cover them via runtime `[fl:ID]` integration suites.

---

## 16. Conformance, Dynamic Upstream Sync Protocol & Release History

### 16.1 Project Conformance (`BASE-CONFORMANCE.md`)
Every adopting repository maintains `BASE-CONFORMANCE.md` mapping `M1–M16`, active modules, closed vocabularies, granularity, container flags, **shrinking legacy debt lists** (Rule 11), and the **Upstream Spec Evaluation Log**.

### 16.2 Dynamic Upstream Spec Discovery & 4-Gate Agent Reasoning Protocol
To ensure adopting projects continuously benefit from specification improvements without suffering blind breaking changes or relying on hardcoded local paths:

1. **Remote Discovery (`spec-sync`):**
   - The agent (or CI scheduled check) queries `Repo` from `AGENTS.md` line 1 using `git ls-remote --tags <Repo>` (or fetches `releases-manifest.json` over HTTPS) to identify the latest published `vMAJOR.MINOR.PATCH` annotated tag and its release notes in `CHANGELOG.md`.
2. **Structured 4-Gate Evaluation (Executed in Ephemeral Branch/Container):**
   - **Gate 1 (Scope Match):** Do the changed sections/modules intersect the project's active `Profile` and `Modules`? *(If No → bump metadata only or log `SKIPPED: inapplicable module`).*
   - **Gate 2 (Value vs. Friction Reasoning):** Estimate concrete impact on the repository: *Which defect class does this close? Does it conflict with an existing approved ADR? Is the tooling cost proportional to repository size?*
   - **Gate 3 (Sandbox Non-Regression Proof):** Checkout candidate spec version in an isolated branch (`chore/spec-upgrade-vX.Y.Z`), update local check scripts, run full `./scripts/verify` + `evals/`. **Zero existing capabilities or golden evaluations may regress.** Newly flagged pre-existing code patterns are isolated into `BASE-CONFORMANCE.md`'s ratcheted debt list (Rule 11) so ongoing delivery never breaks.
   - **Gate 4 (Decision Execution):**
     - **ADOPT:** Update `BASE-TECHNICAL-SPECIFICATION.md` reference/submodule, update `Mandatory-Base` version and 12-char `SHA256` in `AGENTS.md` and `BASE-CONFORMANCE.md`, append evaluation proof to the Upstream Evaluation Log, and open PR.
     - **DEFER / SKIP:** Leave current `Mandatory-Base` version & `SHA256` untouched, and append a 1-line reasoned entry (`vX.Y.Z · DEFERRED/SKIPPED · <reason & revisit trigger>`) to `BASE-CONFORMANCE.md`.

### 16.3 Semantic Versioning & Cryptographic Tag Sealing
- **Versioning (`SemVer`):** `MAJOR` = incompatible change to core commandments `M1–M16` or tag grammar; `MINOR` = new optional rules, modules, or non-breaking capabilities; `PATCH` = clarifications, templates, and typo fixes.
- **Immutable Release Tagging:** Every public release is sealed with an annotated Git tag carrying the exact 12-char SHA-256 of `BASE-TECHNICAL-SPECIFICATION.md`:
  `git tag -a v1.0.0 -m "v1.0.0 sha256:$(git show HEAD:BASE-TECHNICAL-SPECIFICATION.md | sha256sum | cut -c1-12)"`

| Version | Date | Release Notes |
|---|---|---|
| **1.0.0** | 2026-12-05 | **Initial Public Release.** Unified core commandments (`M1–M16`), domain modules (`S, I, A, O, D, T`), proportional change tiers (`Class P/C/A`), 24 automated verification rules (universal `[fn:ID]` tags, AST + MinHash + Behavioral I/O anti-duplication, OpenTelemetry-style `[fl:ID]` span flows, hybrid static+dynamic dead-code elimination, conflict-free `.jsonl` Project Graph, Phase-8 Golden `evals/`), multi-dimensional test sobriety (`≤5` cases/file, `CCN ≤ 3`, PBT), and the 4-Gate Dynamic Upstream Agent Reasoning Protocol. |

---

## Appendix A — Reference Matrix of Automatable Gates

| Gate ID | Enforces | Standard Industry Technique / Check |
|---|---|---|
| **G-SPEC** | `§0, §16, R22–24` | Verifies `SHA256` match on `BASE-TECHNICAL-SPECIFICATION.md`; queries `git ls-remote` for upstream tags. |
| **G-TRACE** | `M1, M2, R1–4, R6–11` | Parses `[req:ID]` & `[fn:ID]`; validates `object.verb` & AST `effects`; enforces shrinking debt ratchet. |
| **G-CLONE** | `M2, R5a–5c` | Checks `object.verb` collisions + normalized AST Type-1/2/3 & MinHash token clones + pure-function I/O vector probes. |
| **G-FLOW** | `M5, M13, R12–15` | Hybrid static (Tree-sitter/LSP) + coverage call graph for `≥1` production caller; verifies `[fl:ID]` runtime spans without internal mocks. |
| **G-GRAPH** | `M9, M13, R16–20` | Validates sorted canonical `docs/project-graph.jsonl`, closed edge vocabulary, zero secrets, and module DAG acyclicity. |
| **G-TEST** | `M5, M6, §7` | Enforces `≤5` cases/file, `CCN ≤ 3` per test, runtime cap, `>0` assertions, and Git diff protection on oracles/`evals/`. |
| **G-EVAL** | `Phase 8, I5, R21` | Executes deterministic Golden Validation Suite (`evals/`) and metamorphic invariants inside rootless `--network=none` container. |
| **G-HYGIENE** | `M8, M11, M13, §10` | Secret scanner, `CHANGELOG.md` `≤3`-entry linter, and post-audit zero-clutter check. |
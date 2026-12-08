# General Purpose Evaluation Plan — Auditing Real-World System Fulfillment

> **Version 1.5.0 · Public Release · 2026-12-08.** Technology-agnostic audit protocol for verifying whether an existing codebase, AI system, data pipeline, or agent workflow actually fulfills its intended purpose—without leaving clutter behind. Subordinate to `BASE-TECHNICAL-SPECIFICATION.md` (`v1.5.0`), every audit runs strictly as a **zero-remnant one-off task** (`M13`, `§10.3`): triggered for a concrete reason, executed in disposable containers, producing a single immutable dated report, and purging 100% of temporary scripts upon closure.

---

## 1. Mandatory Audit Rules (`PE1–PE12`)

| # | Rule |
|---|---|
| **PE1** | **Falsifiable Purpose Dimensions.** Decompose the system's stated purpose into numbered dimensions phrased as *"the system must…"*, each with an explicit pass threshold and method (`T` test, `I` inspection, `A` analysis, `D` demonstration). Vague goals that cannot be falsified are marked **`unmeasurable`** upfront—never graded by subjective opinion. |
| **PE2** | **Treat Prior Docs & Claims as Untrusted Hypotheses.** Every claim in READMEs, comments, or prior summaries (e.g., *"caching reduces latency by 80%"* or *"module X handles retries"*) is treated as an unverified hypothesis until proven against live code and container execution; contradictions are logged in the report. |
| **PE3** | **Pinned Git Baseline.** Fetch remotes, confirm clean working tree status, and record the exact `branch` and full `commit SHA` under audit in the report header. |
| **PE4** | **Disjoint Read-Only Investigation Slices (`A3`).** Partition analysis one dimension per read-only worker slice. Every slice must return a structured table: `Claim | Exact Command Executed or file:line | Literal Observed Output | Status (Observed / Inferred / Unverified)`. Narrative prose lacking literal evidence is rejected. |
| **PE5** | **Hermetic Disposable Execution (`M8`).** All audit probes, benchmarks, and fault tests run inside ephemeral rootless containers against disposable copies of state/databases—never mutating production or host environments. |
| **PE6** | **Reproducible Metrics (`M14`).** Every reported metric (latency, token count, clone percentage, test runtime, accuracy) states exact sample size, command, and container specs; naked numbers are rejected as `unreproducible`. |
| **PE7** | **Independent Orchestrator Reproduction (`M6`).** Worker slice reports are untrusted (`A4`): the Orchestrator independently re-executes at least 2 claims per slice and **100%** of claims supporting a `fails` or `partial` verdict, labeling them *First-Hand Verified*. |
| **PE8** | **Four-State Dimension Verdict.** Each dimension receives `meets` · `partial` · `fails` · `unmeasurable`. Any `unmeasurable` dimension must include a concrete, low-cost deterministic Golden Eval design (`evals/`, Rule 21) to make it measurable. |
| **PE9** | **Graph & Traceability Grounding (Rules 1–27).** Audit findings reference canonical `[req:ID]`, `[fn:ID]`, and `[fl:ID]` identifiers where the audited project has them, and query its merged graph view (`graph-cli`, Level `L2+`). Projects at `L1` or without the specification are grounded in `file:line` references and symbol searches instead—never in invented phantom component names. |
| **PE10** | **Bounded Unattended Autonomy (`M15`, `A7`).** Read-only checks and local container probes proceed autonomously; anything requiring credentials, external network calls to paid/live APIs, or destructive actions halts for human owner execution. |
| **PE11** | **Actionable, Prioritized Remediation Backlog.** Every gap specifies: `Severity (P0–P3) | Dimension | Evidence | Blast Radius | Concrete Fix | Target Owner`. Notes without concrete remediation steps are classified separately as `Observations`. |
| **PE12** | **Zero-Remnant Clean Closure (`M13`, `§10.3`).** Upon delivering `docs/audits/YYYY-MM-DD-<topic>.md`, delete all temporary scripts, harnesses, containers, intermediate dumps, and scratch branches, verifying zero remnants via `git status` and symbol search. Permanent promotion of an audit check requires an ADR (`M16`) and `[fn:ID]`. |

---

## 2. Standard Audit Dimensions for AI-Generated Codebases

| # | Dimension | Diagnostic Question |
|---|---|---|
| **D1** | **End-to-End Purpose & Golden Evals** | Does the system solve realistic end-to-end user inputs (`evals/`) without silent data corruption or hallucinated success? |
| **D2** | **Clone & Duplication Entropy** | What percentage of functions exhibit AST Type-1/2/3, MinHash token, or Behavioral I/O duplication (Rule 5)? |
| **D3** | **Ghost Code & Broken Wiring** | How many functions/files have zero non-test production callers (Rule 13), dead exports, disconnected `[fl:ID]` spans, or tracked files outside every declared category (`M13`)? |
| **D4** | **Resilience, Timeouts & Loop Caps** | When external dependencies fail or stall, does the system degrade loudly within finite retry/loop budgets (`M4`)? |
| **D5** | **Test Suite Signal-to-Bloat Ratio** | Does the suite test real equivalence classes/properties within `≤5` cases per requirement per layer (`CCN ≤ 3`), or is it padded with slow, tautological, redundant (§7.1), or heavily mocked AI bloat (§7)? |
| **D6** | **Security & Trust Boundaries** | Are untrusted inputs schema-bounded (`M7`, `S2`), secrets absent, and builds fully rootless/hermetic (`M8`)? |
| **D7** | **Context & Operational Cost** | What is the measured token footprint (`I3`), container startup/test time, and runtime resource efficiency? |
| **D8** | **Code Erosion Trend** | Across a pinned series of baseline commits or release tags, do complexity per symbol, lines per symbol, clone ratio, and `G-LINT` findings stay flat or shrink as requirements are added and refined, or does quality erode with each iteration (SlopCodeBench-style measurement)? |
| **D9** | **Process Fidelity** | Is every agent instruction bound to a live gate or declared `review-only` (Rule 25), do instruction documents cite only existing paths, commands, and IDs (`M12`), do branches show red-before-green commit order (Rule 26), and does every commit that edits an existing capability or contract carry its impact evidence (Rule 27)? |

---

## 3. Audit Execution Plan & Final Report Template

```markdown
# Purpose Audit Report: <Project Name>
- **Date:** YYYY-MM-DD · **Baseline Commit:** `<40-char-SHA>` (`<branch>`) · **Spec Version:** `v1.5.0` · **Audited Level:** `<L1 | L2 | L3 | none>`
- **Stated System Purpose:** <1 concise sentence>
- **Execution Environment:** <rootless container image + CPU/RAM>

## 1. Executive Summary & Overall Health
<2–3 sentences summarizing real fulfillment vs. structural debt>

## 2. Dimension Verdicts (`meets` | `partial` | `fails` | `unmeasurable`)
| Dim | Verdict | First-Hand Command / Evidence | Key Metric |
|---|---|---|---|
| D1 | ... | `...` | ... |

## 3. Prioritized Remediation Backlog (PE11)
| Priority | ID / Location | Defect / Gap | Concrete Action | Class (P/C/A) |
|---|---|---|---|---|
| P0 | ... | ... | ... | ... |

## 4. Hypothesis Corrections (PE2) & Unverified Boundaries
- <Claims in docs disproven by code/execution>

## 5. Clean-Close Verification (PE12)
- Temporary artifacts purged: `VERIFIED` (`git status --ignored` clean; 0 lingering containers/processes).
```
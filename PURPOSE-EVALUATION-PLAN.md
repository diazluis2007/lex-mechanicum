# General Purpose Evaluation Plan — Audit of Real-World System Fulfillment

> **Version 1.6.0 · Public Release · 2026-12-10.** This is an audit protocol that does not depend on a technology. It verifies if a codebase, AI system, data pipeline, or agent workflow does its intended purpose, and it leaves no clutter. It is subordinate to `BASE-TECHNICAL-SPECIFICATION.md` (`v1.6.0`).
>
> Each audit is a **one-off task with zero remnants** (`M13`, `§10.3`). A concrete reason starts it, and it runs in disposable containers. It produces one immutable dated report. When it closes, it removes 100% of its temporary scripts.
>
> This plan and its reports are written in ASD-STE100 Simplified Technical English, with a source or an Evidence Label for each fact (§7.9).

---

## 1. Mandatory Audit Rules (`PE1–PE12`)

| # | Rule |
|---|---|
| **PE1** | **Falsifiable Purpose Dimensions.** Divide the stated purpose of the system into numbered dimensions. Write each dimension as *"the system must…"*, with an explicit pass threshold. Give it a method: `T` test, `I` inspection, `A` analysis, or `D` demonstration. Mark vague goals that a test cannot falsify as **`unmeasurable`** at the start. Never grade them by subjective opinion. |
| **PE2** | **Prior Documents and Claims Are Untrusted Hypotheses.** Each claim in READMEs, comments, or prior summaries is an unverified hypothesis. Examples: *"the cache decreases latency by 80%"* or *"module X does the retries"*. Prove each claim against the code and a container execution. Record each contradiction in the report. |
| **PE3** | **Pinned Git Baseline.** Get the remotes, and confirm that the working tree is clean. Record the exact `branch` and the full `commit SHA` of the audit in the report header. |
| **PE4** | **Disjoint Read-Only Investigation Slices (`A3`).** Give one dimension to each read-only worker slice. Each slice returns a structured table: `Claim | Exact Command Executed or file:line | Literal Observed Output | Status (Observed / Inferred / Unverified)`. The slice writes the table in STE, with an Evidence Label for each claim without a source (§7.9). Reject narrative prose that has no literal evidence. |
| **PE5** | **Hermetic Disposable Execution (`M8`).** Run all audit probes, benchmarks, and fault tests in ephemeral rootless containers, against disposable copies of the state and databases. Never change production or host environments. |
| **PE6** | **Reproducible Metrics (`M14`).** Each reported metric (latency, token count, clone percentage, test runtime, accuracy) states the exact sample size, the command, and the container specifications. Reject numbers without these items as `unreproducible`. |
| **PE7** | **Independent Orchestrator Reproduction (`M6`).** Worker slice reports are untrusted (`A4`). The Orchestrator executes again at least 2 claims of each slice, and **100%** of the claims that support a `fails` or `partial` verdict. It labels them *First-Hand Verified*. |
| **PE8** | **Four-State Dimension Verdict.** Each dimension gets `meets` · `partial` · `fails` · `unmeasurable`. Each `unmeasurable` dimension must contain a concrete, low-cost, deterministic Golden Eval design (`evals/`, Rule 21) that makes it measurable. |
| **PE9** | **Graph and Traceability Grounding (Rules 1–27).** Audit findings cite the canonical `[req:ID]`, `[fn:ID]`, and `[fl:ID]` identifiers of the audited project, if it has them. They query its merged graph view (`graph-cli`, Level `L2+`). For projects at `L1` or without the specification, use `file:line` references and symbol searches. Never invent component names. |
| **PE10** | **Bounded Unattended Autonomy (`M15`, `A7`).** Read-only checks and local container probes continue without a human. Stop for the human owner before each action that needs credentials or destructive operations. Also stop before external network calls to paid or live APIs. |
| **PE11** | **Actionable, Prioritized Remediation Backlog.** Each gap specifies `Severity (P0–P3) | Dimension | Evidence | Blast Radius | Concrete Fix | Target Owner`. Notes without concrete remediation steps go into a separate class, `Observations`. |
| **PE12** | **Zero-Remnant Clean Closure (`M13`, `§10.3`).** Deliver `docs/audits/YYYY-MM-DD-<topic>.md`. Then delete all temporary scripts, harnesses, containers, intermediate dumps, and scratch branches. Verify zero remnants with `git status` and a symbol search. To make an audit check permanent, write an ADR (`M16`) and assign an `[fn:ID]`. |

---

## 2. Standard Audit Dimensions for AI-Generated Codebases

| # | Dimension | Diagnostic Question |
|---|---|---|
| **D1** | **End-to-End Purpose and Golden Evals** | Does the system solve real end-to-end user inputs (`evals/`)? Does it do this without silent data corruption or a false report of success? |
| **D2** | **Clone and Duplication Entropy** | Which percentage of functions shows AST Type-1/2/3, MinHash token, or Behavioral I/O duplication (Rule 5)? |
| **D3** | **Ghost Code and Broken Connections** | How many functions or files have zero production callers that are not tests (Rule 13)? How many dead exports, disconnected `[fl:ID]` spans, or tracked files outside each declared category (`M13`) exist? |
| **D4** | **Resilience, Timeouts, and Loop Caps** | When external dependencies fail or stop, does the system fail loudly in finite retry and loop budgets (`M4`)? |
| **D5** | **Signal-to-Bloat Ratio of the Test Suite** | Does the suite test real equivalence classes and properties in `≤5` cases for each requirement in each layer (`CCN ≤ 3`)? Or does it contain slow, tautological, redundant (§7.1), or heavily mocked AI bloat (§7)? |
| **D6** | **Security and Trust Boundaries** | Do untrusted inputs have schema limits (`M7`, `S2`)? Are secrets absent? Are builds fully rootless and hermetic (`M8`)? |
| **D7** | **Context and Operational Cost** | What is the measured token footprint (`I3`), the container start and test time, and the runtime resource efficiency? |
| **D8** | **Code Erosion Trend** | Examine a pinned series of baseline commits or release tags. When requirements are added and refined, do complexity for each symbol, lines for each symbol, clone ratio, and `G-LINT` findings stay flat or decrease? Or does quality become worse with each iteration (measurement in the style of SlopCodeBench)? |
| **D9** | **Process Fidelity** | Does each agent instruction have a binding to a live gate or to `review-only` (Rule 25)? Do instruction documents cite only paths, commands, and IDs that exist (`M12`)? Do branches show the red-before-green commit order (Rule 26)? Does each commit that edits a current capability or contract carry its impact evidence (Rule 27)? Does agent prose obey the controlled language and evidence rules (§7.9)? |

---

## 3. Audit Execution Plan and Final Report Template

```markdown
# Purpose Audit Report: <Project Name>
- **Date:** YYYY-MM-DD · **Baseline Commit:** `<40-char-SHA>` (`<branch>`) · **Spec Version:** `v1.6.0` · **Audited Level:** `<L1 | L2 | L3 | none>`
- **Stated System Purpose:** <1 short sentence>
- **Execution Environment:** <rootless container image + CPU/RAM>

## 1. Result: Executive Summary and Overall Health
<2–3 sentences in STE about the real fulfillment and the structural debt, each with its source or Evidence Label>

## 2. Evidence: Dimension Verdicts (`meets` | `partial` | `fails` | `unmeasurable`)
| Dim | Verdict | First-Hand Command / Evidence | Key Metric |
|---|---|---|---|
| D1 | ... | `...` | ... |

## 3. Prioritized Remediation Backlog (PE11)
| Priority | ID / Location | Defect / Gap | Concrete Action | Class (P/C/A) |
|---|---|---|---|---|
| P0 | ... | ... | ... | ... |

## 4. Open Items: Hypothesis Corrections (PE2) and Unverified Boundaries
- <Claims in documents that code or execution disproved, and claims with the label [unknown]>

## 5. Clean-Close Verification (PE12)
- Temporary artifacts removed: `VERIFIED` (`git status --ignored` clean; 0 containers or processes left).
```

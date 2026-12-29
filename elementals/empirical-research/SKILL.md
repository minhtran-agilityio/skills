---
name: empirical-research
description: >
  Research and validate new asks, features, and ideas against /design-principles,
  /project-goals, and all existing skills using concrete empirical evidence
  before writing production code.
---

# Empirical Research

Never take a new ask or idea at face value. Before planning or coding, research how the request interacts with our **principles**, **goals**, and **existing skills**, and prove feasibility with **reproducible empirical evidence**.

## Non-Negotiable Rule: No Claim Without Evidence
* Every technical claim in your research brief must be backed by an **artifact**: a file/line reference, a shell command output, a benchmark number, or a throwaway probe script result.
* Phrases like *"this should work"*, *"likely compatible"*, or *"standard approach"* are forbidden unless verified against the live codebase/runtime.

## 4-Step Research Protocol

### 1. Cross-Check Against Principles & Goals
* Read `/design-principles`: Does the ask align with our **"X over Y"** heuristics, or does it force a forbidden trade-off?
* Read `/project-goals`: Which overall or subsystem metric does this move? Which guardrail could it threaten?

### 2. Audit Existing Skills & Codebase Surface
* Read **all relevant `SKILL.md` files** in the repository:
  * Does an existing skill already cover part of this ask?
  * Does the new idea contradict instructions or conventions in another skill?
* Trace the exact entry points, types, and data flows in the codebase that will be touched.

### 3. Run Empirical Probes (Proof of Reality)
Execute the smallest possible real check to eliminate unknowns:
* **API / Library / LLM behavior:** Run a 10–20 line scratch script against real inputs/edge cases and record actual latency, output shape, and failure modes.
* **Codebase impact:** Run existing tests/typechecks or inspect real data samples to confirm assumptions.
* **Clean up:** Delete temporary probe files once findings are recorded.

### 4. Deliver the Empirical Research Brief

```markdown
## Empirical Research Brief: [Ask / Idea]

### Verdict: [BUILD | ADAPT | DO NOT BUILD]
> [1-sentence decision grounded in principles, goals, and probe results.]

### 1. Principles & Goals Alignment
* **Principles (`/design-principles`):** [Aligned rules + any tension resolved via Tie-Breaking Protocol]
* **Goals (`/project-goals`):** [Target metric moved + Guardrail check]

### 2. Existing Skills & Repo Audit
* **Overlapping / Conflicting Skills:** [Exact `SKILL.md` files checked and how they interact]
* **Codebase Touchpoints:** [Exact files, functions, and schemas affected]

### 3. Empirical Evidence (Verified)
* **Probe / Command Run:** `[exact command or test executed]`
* **Observed Reality:** [Concrete output, latency, edge-case failure, or schema proof]

### 4. Minimal Execution Path
* [Smallest concrete implementation step, or exact question for human if an irreversible trade-off exists]
```

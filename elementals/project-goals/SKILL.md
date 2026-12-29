---
name: project-goals
description: >
  Define how success is measured for the overall project and each subsystem.
  Use whenever scoping new work, prioritizing trade-offs, designing evals,
  or validating impact in /empirical-research.
---

# Project Goals

This skill defines **how we measure success**—both at the whole-product level (user outcomes) and the subsystem level (technical contracts and eval thresholds). If a change cannot move a metric here without breaking a guardrail, it is out of scope.

## 1. Overall Project Success (User Outcomes)

* **Primary Value Metric:** Users complete their end-to-end core task (e.g., import -> configure -> run) in **< 60 seconds** on their first attempt.
* **Reliability Outcome:** **> 95%** of real-world user inputs succeed without manual file editing or error recovery.
* **Guardrail Metric (Non-Negotiable):** **0%** silent data corruption or unrecoverable state loss across updates.

## 2. Subsystem Success Measures

Each subsystem owns specific, measurable health indicators:

### A. Ingestion & Parsing Subsystem
* **Success Measure:** `100%` valid schema extraction on supported formats; `100%` actionable error messages (file + line/key) on invalid inputs.
* **Guardrail:** Never fail silently or drop unknown fields without warning.

### B. Execution / Runtime Engine
* **Success Measure:** Deterministic output (`100%` reproducibility on identical inputs) and startup/execution overhead `< 200ms` excluding external API latency.
* **Guardrail:** Memory and CPU footprint remain flat regardless of workflow history length.

### C. UI / Interaction Layer
* **Success Measure:** `<= 3 interactions` for the primary happy path; `< 100ms` visual response to every user action.
* **Guardrail:** Zero layout shifts or blocking spinners for local operations.

### D. Agent & Skill Orchestration
* **Success Measure:** `>= 85%` first-pass eval pass rate on standard task benchmarks.
* **Guardrail:** Never bypass `/design-principles` to game an eval score.

## 3. How to Use This File
* **Before building:** Map every new ask to at least one **Success Measure** above.
* **After building:** Prove the target moved and verify zero **Guardrail Metrics** regressed.

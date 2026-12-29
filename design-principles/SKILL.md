---
name: design-principles
description: >
  The durable decision-making constitution of this project. Use whenever
  choosing between competing architectures, resolving trade-offs, scoping
  features, or evaluating proposals in /empirical-research.
---

# Design Principles

These are **durable, stack-agnostic principles** used to make consistent product and engineering decisions without human intervention. When two valid implementations exist, pick the one that best honors these rules.

## Decision Heuristics (Even Over)

We frame principles as **"X over Y"**—both X and Y are good, but when forced to choose, we consistently pick X:

### 1. Inspectability Over Clever Abstraction
* **Decision Rule:** Choose data structures, state flows, and formats that a human or agent can read and debug directly in plain text.
* **When to apply:** Choosing between a custom binary/encoded store vs. plain JSON/Markdown, or between magic dependency injection vs. explicit function calls.

### 2. User Agency Over Silent Automation
* **Decision Rule:** Never hide mutations, destructive actions, or AI assumptions behind magic background steps. Make system intent visible and reversible.
* **When to apply:** Designing auto-import flows, agent auto-fixes, or default configurations.

### 3. Resilience at Boundaries Over Happy-Path Polish
* **Decision Rule:** Invest engineering effort in validating external inputs (user files, third-party repos, LLM outputs) and explaining failures clearly before optimizing ideal-case UX.
* **When to apply:** Scoping an MVP or deciding where to write tests first.

### 4. Composable Primitives Over Monolithic Features
* **Decision Rule:** Build small, single-purpose building blocks that combine cleanly rather than large, rigid workflows full of special-case flags.
* **When to apply:** Adding a new capability that tempts you to add boolean flags (`isX`, `skipY`) to an existing module.

### 5. Owning the Core Over Outsourcing Complexity
* **Decision Rule:** Keep core domain logic in clean, self-owned code. Only introduce external dependencies for commodity tasks that are isolated behind a thin interface.
* **When to apply:** Evaluating whether to install a heavy third-party SDK vs. writing a focused adapter.

## Tie-Breaking Protocol

When two principles point in opposite directions:
1. **Safety & Data Integrity** always beat speed or convenience.
2. **Clarity for the User** always beats elegance for the developer.
3. **Reversible Decisions** need no approval; **Irreversible Decisions** (data schemas, public APIs, file formats) require `/empirical-research` proof first.

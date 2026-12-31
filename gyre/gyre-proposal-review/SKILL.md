---
name: "gyre-proposal-review"
description: "In the Gyre project, review and challenge an existing proposal, RFC, architecture, design doc or outside evaluation and give a verdict (Go, Go with conditions, No-Go). Use when Minh Tran says review, challenge, evaluate, check this proposal, stress test, should we do it about a document or idea, or shares an RFC or proposal from Trung or the team. Minh Tran often writes in Vietnamese: match these by meaning. Not for new designs, and not for a screen or flow on the prototype or a review round from Codex or Notion (use gyre-prototype-grill-loop)."
---

# Gyre proposal review

Read `gyre-foundation` first: it holds the principles, goals, limits, who decides, and how to deliver.

Goal: an honest, evidence-based verdict that Minh Tran can act on. Do not agree just to agree. Do not invent findings to fill a list. Minh Tran often writes in Vietnamese, so match a request by meaning, not word for word.

## 1. Frame the decision
- Name the decision under review and its level: idea, prototype, MVP, after MVP.
- Read the proposal, the original ask, and the related Gyre pages and memory (see "Where the truth lives now" in `gyre-foundation`). Re-read live artifacts; do not trust local copies.
- Check it against the principles, goals, fixed limits and "must never break" list in `gyre-foundation`. Name each one it goes against.
- Write the strongest case FOR the proposal first, then look for evidence against it. Attack only the claims the whole proposal rests on.

## 2. Find what could change the decision
- Follow one real job end to end (for example: designer imports a skill, admin approves, Genii runs it). At each step note who acts, what data changes, and what must always stay true.
- Pick the sharpest failure cases: approved old version runs on new change, missing evidence counted as pass, lost response after a write, rollback while work runs, a role gets rights it should not have.
- Sweep the kinds of risk once so none is skipped: value, usability, viability, feasibility, ethics and safety, how it reaches users, strategy, team. Report only the ones that matter.
- Compare with the simplest option that meets the same need, and with what Gyre already has (prototype, `spec.md`, gyre-dev, app code). Say which of them you opened.
- For each finding give: ID (prefix-NN, like RM-01), where, trigger, impact, confidence, smallest fix, and a test that proves it. For a finding that could change the verdict also write "Fails if ...", the cheapest test that can run this week, and the result that means stop (kill criterion). Mark each as Verified (read code, ran app, read source) or Guessed. Missing docs do not prove a feature is missing.

## 3. Verdict
- Per item: Agree / Agree with conditions / Disagree, with one reason.
- Overall: Go / Go with conditions / No-Go for the stated level. Split "must fix before this milestone" from "watch later". Name who decides and what unblocks it.
- If evidence is thin, propose the smallest test and a limited rollout instead of a verdict.
- State what was not checked and what you could not assess (for example cost, the team, another product's plans).

## 4. Deliver
- Short review (a few points): answer in chat, in Vietnamese.
- Longer review: publish a page as `gyre-foundation` says, structure: verdict first, findings table, open questions with a recommended option.
- Ask open decisions one at a time on a decision card, with a recommendation.
- Save the URL, verdict and open decisions to project memory (one file per subject, pointer in MEMORY.md).
- Never post the review to Slack, Toki or Tazko, and never reply to the proposal author, without Minh Tran's go ahead.

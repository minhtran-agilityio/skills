---
name: "gyre-product-research"
description: "In the Gyre project, research a product question across sources (competitors, UX patterns, market gaps, technical best practice, is this new) and give a recommendation. Use when Minh Tran says research, look into, compare, how do rivals do it, best practice, has anyone done this. Minh Tran often writes in Vietnamese: match these by meaning. Prefer this over the generic deep-research skill in Gyre. Not for summarizing a document he already gave."
---

# Gyre product research

Read `gyre-foundation` first: it holds the principles, goals, limits, who decides, and how to deliver.

Goal: a recommendation with a confidence level and sources, for one product decision. Minh Tran often writes in Vietnamese, so match a request by meaning, not word for word.

## 1. Pick the decision
- Write the decision the research must support, the user (designer, admin, member, investor), the job, how they do it today, and the cost of the problem.
- For "find a wow feature", first describe one repeated situation, who meets it, and why they come back.
- Do not limit the search to the solution the brief suggests.
- If Minh Tran gave no decision or goal, write the one you assume in the first line of your first reply, then keep working. (Case 27/12: the pm-skills research ran on a guessed goal and was redone.)

## 2. Gather
1. Internal first: project memory, then the sources under "Where the truth lives now" in `gyre-foundation`, then the real app (gyre-dev, app code). Note what Gyre already has, and whether it is in the app or only in the prototype.
2. External: use web search; "standard" mode first, "extended" only when results are thin or the fact is niche or recent. Remove Gyre, HugePig and people's names from queries.
3. Compare cases that do the same job: doing nothing, the manual way, direct rivals, tools that solve part of it. Note version, date and plan when they change the answer.
4. Use primary sources (docs, repos, changelogs, studies) for capability; use user evidence for need. Separate marketing claims from measured results. Read a page before citing it; put the link next to the claim.
5. Look for evidence against: a rival already does it, users do not need it, a simpler way is enough. "Not found" does not prove absence.
6. Stop when the options can be told apart on the criteria that matter, or sources run out. Name the weakest assumption that would flip the recommendation. For it write: "Fails if ...", the cheapest test that can run this week, and the result that means stop (kill criterion).
- Do not start subagents unless Minh Tran asks.

## 3. Deliver
- Open with the recommendation, confidence and reason. Then a table: situation, evidence, limits, impact. End with ranked opportunities, rejected options and how to measure.
- Fit it to the principles, goals and fixed limits in `gyre-foundation`, MVP first. Say which goal the recommendation serves.
- Number recommendations (R1..Rn) and open questions (Q1..Qn).
- Publish a page as `gyre-foundation` says. A short answer can stay in chat, in Vietnamese.
- Never guess market size or savings from GitHub stars. Say what was verified and what was guessed.
- Mark each key claim with its evidence level (M1 to M4, see `gyre-foundation`). Minh Tran's preference is a decision; his statement about users is M3 until it is seen.
- Keep the page short. End with "What I could not assess".
- Save URL, top recommendations and open questions to project memory.

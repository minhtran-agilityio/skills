---
name: "gyre-spec-writer"
description: "Use in Gyre every time spec.md is written, changed, shortened, reviewed or synced after a prototype change, and when Minh Tran asks if the spec follows Thuong's notes. Says write spec, update spec, fix spec, does the spec follow Thuong, check spec, push spec. Minh Tran often writes in Vietnamese: match these by meaning. Covers the product spec doc/console/specs/spec.md and its draft pages. Not for docs/build/SPEC.md, E1-SPEC.md or RFCs."
---

# Gyre spec writer

Read `gyre-foundation` first. This skill holds what the product spec must contain and the check to run on every change, however small. Minh Tran often writes in Vietnamese, so match a request by meaning, not word for word.

## Sources, read live each time

1. **Thuong's notes**, below. The 28/12 note wins over the 25/12 note where they differ.
2. **`doc/console/specs/spec-rules.md`** on the working branch: An's rules for writing one row (what goes where, limits, who decided, examples). Follow it for every row. It is not copied here, because it can change.
3. **`spec.md` on that same branch**, the whole section plus every row elsewhere on the same topic. Never start from an old copy or a page.
4. Memory `gyre-spec-prototype-rules`, for notes newer than this skill.

If the repo can't be reached, say so, and say which copy you used. If spec-rules.md and Thuong's notes disagree, follow Thuong's newest note and name the difference in one line.

## Thuong's notes

Thuong's own words as Minh Tran pasted them; only the layout is shorter, and one line about testing the prototype is left out.

28/12/2026:

> Prototype. Purpose: Show how the journey works on screen. Include: Detailed screens, steps and interactions. Avoid: Screens or buttons nobody can explain.
>
> Spec. Purpose: Explain the thinking and logic behind it. Include: High-level ideas, high-level flow, journey definitions, and logic the prototype can't show. Avoid: Repeating steps already visible in the prototype.
>
> Everyone should be able to answer: Which journey does this belong to? What real value does it give the user? Why does this feature, screen or button exist? Is there logic the prototype can't show? If so, is it in the spec?
>
> In one line: the prototype shows how it works; the spec explains why, plus the logic you can't see.
>
> Work by user journey, not by single feature or module. A screen on its own doesn't show why it exists. Inside a journey, the reason is clear and better ideas come out.

25/12/2026, still valid:

> Spec: the source of truth for what the app does and shows, and why. Rules, roles, limits, and what happens when something fails. Don't add technical detail to the spec. Don't explain the prototype in the spec. Write the rules, not every click or how it looks.
>
> Tell your working session to update both the artifact and the code at the same time. Keep them in sync so no change is lost.
>
> When brainstorming, please don't focus on just one screen or one module. Put it in the context of the user's journey: who they are, what they want, and what they do before and after.
>
> Just don't duplicate your work across both the spec and prototype.

## Shape of a section

Good examples in spec.md: "Import: bring in work that already exists" and "Steps mode: check a flow and correct it". Read one before writing a new section.

1. **Heading** that says what the person does, not the module name.
2. **Journey table:** Who, What they want, Before (or Without), After (or With), The way. "The way" names 3 to 6 stages.
3. **A few ideas that hold for the whole journey**, each with its why.
4. **One heading per stage**, opening with: "What the person gets: ... Why it is there: ..."
5. **Rows** under each stage, for logic the prototype can't show, written as spec-rules.md says.

A section that is only reference (Terms, roles, limits, states) gets no journey table. It only has to be clear which journey uses it. A small change to an existing section does not need a rewrite: make the changed rows right, and report the gaps you see around them.

## Steps

1. **Place it.** Name the journey and the stage. If there is none, propose one before writing rows.
2. **Collect decisions** from the thread, memory and the prototype. Sort each into: rule (spec), screen (prototype), technical (docs/build/SPEC.md), progress or bug (Tazko).
3. **Write.** Change the row that exists; do not add a second one on the same topic. First search the whole file for the object and the verb (for example "approver" and "No"), and list every row that a new rule makes false. Change those rows in the same round, or list them for Minh Tran.
4. **Ask about hidden logic.** For each stage: what if it fails halfway, nobody answers, someone else changes it at the same time, it is deleted or renamed, the role may not, the limit is passed, Genii is off? Answer it in the spec, or list it as an open question.
5. **Run the check** below on every row you touched, and on the whole section when it is new or rewritten. Run it by yourself, before you say the spec is ready; Minh Tran should not have to ask whether it follows Thuong's notes.
6. **Keep it in sync.** Compare with the prototype by clicking the states, or say you did not. Update the draft page of that feature if it has one (memory). A decision also gets its row under "Changes". Then search `docs/build/SPEC.md` for the same topic and name the lines that are now out of date. Change them only if Minh Tran agrees, but name them without being asked. When a feature is removed, search both files for its name and for the words users see.
7. **Review your own proposals, then ask.** For each rule marked "(proposed)", first test it against the principles in `gyre-foundation`, the real code or public promises it touches, and one real flow. Fix the weak ones. Then list them once, three short lines each: the rule in plain words, what the user sees on a real flow, your pick and its weak point. Ask for a yes only after this.
8. **Show, then wait.** Show Add / Edit / Delete, with the check table. Push only when Minh Tran types it for this change. The steps to GitHub are in `gyre-ship-change`.

## The check

Reply with this table. Every "Partly" or "No" names the rows.

| Question | Passes when |
|---|---|
| Which journey does this belong to? | The section has its journey table, or points to one |
| What real value does it give? | Each stage says what the person gets |
| Why does each thing exist? | Each stage has its why, and each row whose reason is not obvious |
| Is the logic the prototype can't show in the spec? | Failure, limits, roles, waiting and conflicts are answered |
| Does it repeat the prototype? | Every sentence is still true if the screen is redesigned |
| Does it repeat itself? | No other row says the same; it points instead |
| Does any row say the opposite? | You searched the whole file for the same object, and name the rows you compared |
| Is it free of technical detail and of today's status? | No API, database or library; no "currently", "not yet", "will" |
| Did someone decide it? | Name and date on each decision; nothing guessed is written as a rule |

A quick search helps to find candidates: click, press, tab, panel, left, right, colour names; currently, now, not yet, will; rows without a date. These are only candidates. "The right repo" is fine, and a rule may name a view or a state. Read each hit and judge.

## Rules learned from earlier rounds

- **Shortening loses rules.** The first short Import draft dropped or bent about 20 details. When you rewrite a section, map every old row to its new place, or to "prototype" or "removed, because", and compare line by line before saying that no rule changed.
- **Never sign for anyone.** Write (Minh, date) only after he agreed to that rule. In a draft, mark the rest "(proposed)" and list them together so he can answer once. Do not push a proposed row as a rule unless he says so.
- **Invented numbers are proposals.** A limit you picked to make the prototype work needs his yes.
- **What Gyre needs from Genii** goes in "Packages on Genii", not in the middle of a journey.
- **Exact wording and positions**, such as a quoted message or "opens in the Comments tab", go in the prototype and its change log, also when Minh Tran decided them.
- **When the spec is ahead of the app**, say so in the pull request and offer a ticket.
- **Approved too early** (30/12): 7 technical choices got a yes, then a review of the same 7 changed 5 of them. Review first, ask second.
- **A new rule against an old row** (30/12): a No that can go on to a later step was added while the Import part still said a No always stops the flow.
- **Two threads, one file.** Another thread may own a section. Do not edit it; tell that thread what you found.

**Done** when the check table has no open "No" that is yours to fix, proposed rows and open questions are listed, spec and prototype agree, and Minh Tran has seen the changes. Thuong has not reviewed the result unless Minh Tran says so; never write that Thuong approved it.

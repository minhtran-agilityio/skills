---
name: "gyre-prototype-grill-loop"
description: "Use in Gyre when Minh Tran wants to design or rework one screen, or to try, grill, critique, persona- or role-test, UX-audit or reconcile rules on the Lumen prototype, to ask why a feature is needed or why this way and not another, or how users will learn it. Says design this screen, draw options, this is not clear, grill me, try the flow, test like a user, find the faults, why do we need this, teach the user, find conflicts, check review. Minh Tran often writes in Vietnamese: match these by meaning. Not for RFCs."
---

# Gyre prototype and grill loop

Read `gyre-foundation` first: it holds the principles, goals, limits, who decides, and how to deliver.

The work loop for one interactive flow: agree on the goal, build on the base, try it, critique it, fix it, then lock it. Reply in Vietnamese, short. Keep English for UI labels.

**The base** is the prototype in use for work now. Read the memory note `gyre-lumen-v13-sync`, and any newer note it points to, for the link and version. Since 29/12 it is "Gyre Lumen v1.3". Do not edit or compare with Backup or An's page unless Minh Tran asks.

Use `gyre-product-concept` when there is no screen yet and the question is which product to make. Use `gyre-proposal-review` to critique an RFC or proposal. To try logic that is already in the base, stay in this skill.

## Pick the mode from what Minh Tran says

Minh Tran writes short messages and does not call commands. Pick the mode yourself, say in one line which mode you are in, then do it. Minh Tran often writes in Vietnamese, so match the phrases below by meaning, not word for word.

| Minh Tran says | Mode |
|---|---|
| "grill me", "grill me for N rounds", "clear up what is still open" | A. Question Minh Tran |
| "challenge this", "grill this design", "find the faults" | B. Critique the design |
| "test like a user", "persona", "run full flow", "use case", "role by role" | C. Play the user, or test by role |
| "audit", "score it" | D. UX audit |
| "check new review", "check codex" | E. Read a review round |
| "make sample", "let me try it out", "mock" | F. Build on the base |
| "design this screen", "draw the screen", "redo the screen", "draw options", "not clear yet" | J. Design one screen |
| "reconcile", "find contradictions", "any conflict?", "check against the spec" | G. Reconcile the rules |
| "what does the user need", "why do we need this", "does it make sense", "why not the other way" | H. Why it exists, why this way |
| "teach the user", "onboarding", "will a new user understand", "how to use it" | I. How users learn it |
| "ok", "go fix it", "fix 2.3.4" | Fix exactly the items just proposed, on the base |

"Grill" has two meanings: question Minh Tran (A) or critique the design (B). If Minh Tran is the one being questioned ("me"), pick A. If the message says "this design" or "this flow", pick B.

## Before building: settle 4 lines

Write these 4 lines in the thread. Fill them in yourself from memory, Notion and code. Ask only about a missing line where a wrong guess would mean redoing the work.

1. **Need:** who, in what situation, how they manage today without this feature, and the evidence level (M1 to M4, see H).
2. **End result:** what does the user have when done, and on which screen? For example: "importing a repo creates one flow, shown in the Flows and tasks tab".
3. **Riskiest assumption**, and the sign that it is wrong.
4. **Stopping point:** what must be true for this flow to be locked, and which goal in `gyre-foundation` it serves.

Then settle 3 things about where you build, and write them in one line each:

- **Base:** the branch and commit you start from. Fetch it now; do not trust a copy from this morning. If the working branch is behind `feat/batch-01`, bring that in before you build, not before the push.
- **Same thing elsewhere:** every place that shows or uses the same behaviour: Steps and Diagram, view and edit, the other packages and projects, each role, narrow width. Change them all in this round, or name the ones you leave out and why.
- **Real case:** the most complex real flow you can reach, next to the clean sample. Options and pictures use it.

Check the real code before adding or removing a concept (archive, delete, round, permission). If you cannot reach the code, say clearly that it is a guess.

When the work changes a rule (permission by role, state, limit, name or version number), run the short version of G before editing. When the work adds or removes a step, button or panel, run the short version of H.

## A. Question Minh Tran

- Default: 3 rounds, at most 3 questions each. If Minh Tran gives another number, use that.
- Each question has: the problem and the screen it is on, options A/B/C, one recommendation with the reason, and the weak point of the recommendation.
- Accept answers like "1A 2A 3B" or "ok to all 3". Do not use three cards for three small questions. A card is only for one decision that is big or hard to reverse.
- Order: round 1 is the end result and what the screen promises; round 2 is limits, errors and drafts; round 3 is what happens after finishing, and the build order.
- Do not ask what an earlier decision or the code already answers. If an answer goes against an earlier decision, name the decision it replaces.
- After the last round, run the short version of G on the answers. Then edit the base once, and return a table of "what was chosen, where to see it".

## B. Critique the design

Role: a demanding senior developer and a product designer who specialises in developer tools. Click through the real thing and read the real code before writing. Four points:

1. **Blind spots:** data too large, wrong format, missing files. Where does it break, and can the user fix it alone?
2. **Friction:** count the clicks to the end result. Which step could a smart default replace?
3. **Security:** does it leak keys, run unknown code, or show green before anything was scanned?
4. **Empty and error states:** the 3 worst messages, with the wording rewritten.

Each finding says what was clicked or which file was read. If neither, mark it as a guess.

## C. Play the user

Give a task with an end result, not "look at the screen". Three default personas, changed to fit the feature:

- **Non-technical person (Marketer/PM):** afraid of breaking things, afraid of jargon, wants 1-2 clicks.
- **Busy developer:** hates configuration, worries about spending tokens and leaking keys.
- **Engineering lead:** needs control, worries about malicious code and where data goes.

No praise, and no guessing at features that are not on the screen. For each persona record: where they hesitate, the friction, why they would give up, and whether they finished the task.

Always state: this is Claude playing a role, not a real user. Do not report hesitation time as if it were measured. Role-play results are for finding problems on the screen, not for proving that users need the feature. When all three personas give up at the same place, put that place first, even if it depends on Genii.

**First-time user:** every round has at least one persona who does not know what a flow, task or package is. After the task, this persona answers 3 questions using only the words on the screen: what did I just create, is it usable yet, where do I click next. Any question they cannot answer goes to I.

**Test by role:** test all of Owner, Super admin, Org admin, Admin, Member. Return a table of who can do what. For each role also try: acting on yourself, acting on someone of equal rank, selecting several items at once, and traces left on other screens afterwards.

## D. UX audit

Score 3 criteria out of 10, with evidence from real clicks: system status, error prevention, user control and escape (Undo, go back, change a choice). End with the top 3 friction points and how to fix each in the UI. State clearly that the scores are Claude's judgement.

## E. Read a review round

Read the feature's review page (memory `gyre-notion-review-pages`). Re-run each comment on the newest version, because the reviewer may have seen an old one. Answer by ID: agree, partly agree, disagree, with the reason. Write the new round at the end of the page, and do not edit other people's rounds.

## F. Build on the base

- Re-read the live version right before saving, because several threads edit it. Change only the part this thread owns.
- Check the Gyre design system on Lumen before drawing (memory `gyre-lumen-design-system`), then Gyre UI Components (memory `gyre-ui-components`) and reuse its exact markup. If a pattern exists, follow it. If Minh Tran's idea goes against an Accepted rule, name the rule and propose a change request.
- A comment with a screenshot: fix only the place in the picture. Do not apply it elsewhere on your own.
- Build the main flow first, then the error samples that could change the design. Always include one clean sample that asks nothing extra.
- The report must list what is simulated: what is sample data, what follows real logic, and what the real app does not have yet. If a question or error repeats across samples, say why.
- Work judged by eye (button position, colour, layout): send a screenshot first, with 2-3 options if it is unclear, and apply only after a choice is made.
- Options are ready to choose from only when each one is drawn on the real case, you have clicked through it, and you say which one you pick, why, and its weak point. Compare them with the principles in `gyre-foundation` and with question 8 of the self-check. Minh Tran should not have to ask "which one do you prefer", "did you try it" or call a principles skill for this.
- Changing a rule or permission: try it on a copy, send before and after screenshots, and update the live version only after an "ok".

## G. Reconcile the rules

Purpose: can all the rules be true at the same time? This is not a wording check.

**Short version** (runs by itself when a rule changes): take the new rule and look for rules about the same object or role in memory, the spec, the design system and the base. Report in 1-3 lines: which rule the new one conflicts with, and what must change with it. If nothing conflicts, write one line and name the sources compared.

**Full version** (when Minh Tran asks, or before locking a feature):

1. Collect every rule of the feature, word for word, with source and date. Leave none out.
2. Compare each pair that shares an object, role or state. Look for: two rules that contradict each other, a rule that makes another meaningless, and dead ends (a role can do step 1 but is blocked at step 2).
3. For each conflicting pair, name the product principle behind it.
4. Return a table: ID, original rule, source, proposed `in` / `modified` / `out`, the rule after the change, one-sentence reason.
5. A newer rule from Minh Tran beats an older one. All other pairs are only proposals and Minh Tran chooses. Ask in the "1A 2B" style.
6. After the choice: list every place that still has the old rule (spec, Notion, design system, Feature Map, memory). Update memory. Change the other places only when Minh Tran agrees.

Do not hunt for conflicts to fill the table. If there is no `out` or `modified`, say how many rules were compared and which sources could not be read.

## H. Why it exists, why this way

The other modes ask "is it well made". This one asks "should it exist". It may conclude that something should be removed.

**Evidence level.** Write the level next to each need:

- **M1:** a real person did it (observation, bug report, real usage data).
- **M2:** a real person described one specific time it happened.
- **M3:** an opinion inside the team, including Minh Tran and Trung.
- **M4:** Claude guessed or role-played.

Minh Tran's decisions still stand, but record them as decisions, not as evidence that users need something. For a need at M3 or M4, add the cheapest way to reach M1 or M2.

**Short version** (runs by itself when an element is added or removed), 3 lines: what the user loses without it; what the simpler way is; keep or remove.

**Full version:**

1. **Situation:** one concrete story: who, when, what they are trying to do, how they cope today, what it costs them. If the request sounds like a solution ("we need a calendar"), ask back: when did you last need it, and what were you doing then.
2. **Each element on the main flow:** what does the user lose if it goes? Conclude with one of four: `keep`, `merge`, `move` (show it when it is needed), `remove`.
3. **For the element most worth discussing, compare 3 ways that differ in mechanism,** not 3 variants of one way. All three must solve the same situation. Always include "do nothing" or "use what exists".
4. Write the criteria before comparing. Default: the user reaches the end result, the principles in `gyre-foundation` in their order, effort, can be undone. Use words with reasons; do not add up scores that only look precise.
5. Write the strongest case for the rejected way. Then choose.
6. **What would change the choice:** one observable sign that would make the rejected way right.

Return: the conclusion in one sentence, the element table, the table of 3 ways, and what would change the choice. If an element goes against an earlier decision, name that decision and do not change it on your own.

## I. How users learn it

Purpose: the user can do the job the first time with nobody sitting next to them. Making the screen easier to understand always comes before adding instructions.

1. **Must-understand list:** at most 5 things the user must know to finish the task and not get it wrong (a concept, the consequence of a button, what AI does and does not do, the next step). Drop anything that does not block the task.
2. **Where it is taught now:** walk the real flow and record, word for word, the text that teaches each item and its screen. If there is none, write "not taught".
3. **Pick a way, in this order.** Go down a row only when the row above is not enough:

| Way | Fits when | Weak point |
|---|---|---|
| Rename, change the main button, smart default | Users misunderstand because of wording or layout | Cannot explain a new concept |
| One sentence at the point of decision | Users need the consequence before clicking | Too many sentences and nobody reads them |
| Empty screen or finish screen, with a next step | Users finish something and do not know where to go | Shows at one moment only |
| A real sample to open and edit | The concept is hard to put in words (what a flow is) | The sample must be kept correct |
| A guide the user opens, 1 to 3 steps | A complex screen, used for the first time | Users may not open it |
| A tour that starts by itself, a long Guide page | Almost only for reference | Easily skipped, read before it is needed |

4. Compare at least 2 ways for the most important item, using steps 3 to 6 of H.
5. Guidance must be easy to close, easy to open again, and must not slow down experienced users.
6. **Check:** give the task to someone who has not seen the screen, with no explanation. It passes when they answer the 3 questions of "First-time user" in C correctly. Claude playing a role is only a pre-test.

## J. Design one screen

For a screen that is new, or that needs a new layout. One screen, one thread. Draw it in the base, following F.

1. **Input by role.** Sort the comments from Trung, the team and earlier decisions by the roles in C, plus a person working alone and a big team. Write the main job of each role on this screen, then 3 to 5 gaps between the prototype, the decisions and those jobs.
2. **Draw, do not explain.** When something is unclear, draw options A/B/C on the real case, each showing what every role sees. Test a small rule (count, badge, order) on about 9 cases, such as 0 items, 99+, mixed roles.
3. **Simplify.** One summary sentence, one list of what to look at, the rest closed. Never two routes to the same content.
4. **Check the screen:**
   - **Next step:** the next decision is clear without scrolling or opening anything.
   - **Where am I:** each row says what it is, where it lives and why it is yours. Drop any level the page already shows.
   - **Counts:** a number means "waiting for you" and appears in one place.
   - **Empty:** one line and one action, never a blank screen.
   - **Coming back:** the user returns to the exact place, with the draft kept.
   - **Status:** feedback appears where the user acted. Draft saved, sent and AI finished look different. Sending and error states are drawn; on error the input stays and the cause is named.
   - **Lists:** List view and Grid view show the same fields in the same order.
   - **Object pages:** the header has pin and a ⋮ menu, split by role.
   - **Same component, same look:** measure size, position and wording against the other screens, in light and dark.
5. **Lock** as in "Stopping point". Then leave the screen alone until Minh Tran reopens it.

## Check it before Minh Tran sees it

Saying "tested" is not enough: the bugs Minh Tran found on 30/12 were in work reported as tested. They sat in a state nobody opened, or in the control next to the new one.

1. **Run the check tool** on the exact file you will show, against the version before your change: `/mnt/project-files/gyre/skills/prototype-check/` (read its README). Write one walk for each thing you changed. If the tool is not there, do the same by hand.
2. **Click every control you added, and every control in the same panel or bar.** After each click, name what changed on the screen. "Nothing I can see" is a bug, even when the code ran.
3. **Open the states that break:** left sidebar open and closed, right panel open, a 60-character name, empty, read-only role, 1440 and 1000 px, and the real case. For a field that opens by itself, type at once without clicking into it.
4. **Do it in every place on the "Same thing elsewhere" line.** Then Undo, and check that the flow is back as it was.
5. **Look at each picture** before you send it: text cut or covered, rows out of line, something on top of something else.

A bug you see yourself gets fixed before you report, not listed as "not fixed yet", unless the fix changes a rule.

## Self-check before reporting done

Start from the normal entry point, not straight on the screen you just edited. Answer 8 questions:

1. Does the end result appear where the user will look for it, even while it is still a draft?
2. While something is running, does the user know what the system is doing?
3. Before an action that costs AI usage, takes long or is hard to undo, does the user get to confirm?
4. Is every button on the screen clear and necessary? Are there two buttons with nearly the same meaning?
5. Can a wrong choice be fixed without starting over?
6. Does a screen meant for reading pull the user into an editing screen?
7. When done, does a new user know what they now have and where the next step is?
8. Without guessing, can the user say what this is, and how to open it, change it and remove it?

Fix anything that fails before reporting. Say clearly where you clicked (a local copy or the live version), which states you opened, and which you did not.

## Show each suggestion as before and after

In every mode, a suggested change comes with two pictures, so a reviewer understands it without opening the prototype.

1. **Before:** a screenshot of the version in use, in the state where the problem shows. **After:** the suggestion really built on a copy, then a screenshot of it. Do not touch the live version until Minh Tran says "ok".
2. Both pictures use the same screen, data, role, theme, size and crop, so only the change differs. Zoom in until the text is easy to read.
3. Mark the place on both with the number of the finding. Put the pair side by side, Before on the left, with one line under it: what is wrong, what changes, why.
4. Changes on the same screen that do not affect each other can share one pair. Start with the most serious.
5. A change with several steps gets one pair per step. A change you cannot see on a screen (permission, rule, limit) gets a small before/after table.
6. If you could not build the "after", say so and why. Never present a drawing or a guess as a screenshot.

Up to 3 pairs go in the chat. More than 3 go on one page (artifact), in the order of the findings, with the link and the top 3 in the chat. When there is a review round in Notion, put the pairs there too.

## Report the result

Order: conclusion, how to try it (where to open, which sample to click), what changed, what is missing, one question to decide. For a bug, write: the task, how to reproduce it, what was seen, what is needed. Number the items so Minh Tran can answer "fix 2.3.4", and give each suggested change its before and after pictures.

When the work goes to GitHub, follow `gyre-ship-change`.

Write one round on the Notion page and save decisions to memory. When a new decision replaces an old one, record what was replaced and where the old rule is still written.

## Stopping point

After each round, compare with the "Stopping point" set at the start and say one of three things:

- **Reached:** run the full version of G, then propose locking it. When Minh Tran agrees, update Notion and memory and write the hand-off.
- **Not reached:** name exactly what still blocks it.
- **Needs real people:** give a 10-minute script with one question about the last time they met this situation, one task, 3 things to watch and the sign of failure. Do not ask "do you like it" or "would you use it".

When two rounds in a row find only small problems, propose stopping and collect the small ones in a list. After 3 rounds of role-play or audit with no real person trying it, propose finding 1-2 people in the team.

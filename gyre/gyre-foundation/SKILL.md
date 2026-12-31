---
name: "gyre-foundation"
description: "Shared base for all Gyre work: principles, goals, fixed limits, where the truth lives and which rule wins. Read it first when any other gyre skill runs, or when Gyre work needs a choice between options, a scope or priority call, or a measure of success. Minh Tran may say which one should I pick, what comes first, are we on track, what counts as done. Minh Tran often writes in Vietnamese: match these by meaning. In Gyre, use it instead of design-principles and project-goals, unless Minh Tran names one of them. Not for other projects."
---

# Gyre foundation

This file holds what stays the same across Gyre work. The other gyre skills hold the processes. When a rule here changes, change it here only.

**What Gyre is for** (Minh Tran, 27/12): a place where people in any team can come and make their own skills and flows for their team's needs, easily and in a way they can trust.

**Guiding principle** (approved 5/12): what AI does must be trustworthy without redoing it. Promise first, prove after.

## Principles

Both sides are good. When you can have only one, choose the left.

| Choose | Over | Use it when | Source |
|---|---|---|---|
| A result you can trust without redoing it | A fast result | Deciding whether to add a check, a preview or proof | Guiding principle |
| People in any team can do it alone | More options for experts | A setting, term or step only a developer would understand | Goal 27/12, approved 29/12 |
| Usable and free of bugs | A prettier interface | Ordering fixes against visual polish | Trung, 4/12 |
| Say it before doing it | Silent automation | AI or the system changes something for the user | Grill loop self-check |
| A pattern Lumen already has | A new pattern | Drawing any screen or component | Rule 24/12 |
| One clear thing on the screen | Showing everything | A screen has several panels, lists or buttons | Screen design loop |

When two principles collide, the higher row wins.

## Goals

Tie each new piece of work to one goal, or say plainly that it serves none. That is a question for Minh Tran, not a reason to drop the work.

| Goal | Today | How to measure |
|---|---|---|
| A new user can say what they just made, whether it is usable, and what comes next | Not measured with real people | 4 to 5 teammates, 10 minutes each, no help |
| A new user finishes one skill or flow without help | Not measured | Same session |
| AI results are accepted the first time, with no redo | Cannot be measured until Genii runs flows | After Genii is connected |

There are no target numbers yet. Do not invent any, and do not borrow the numbers in `project-goals`. Set them after the first session with real people.

**Must never break:**

- Showing green, safe or done before the check has run.
- Losing a user's draft.
- Giving a role a right it should not have.

## Fixed limits

- Web only. No CLI, desktop app, SDK or landing page.
- No big refactor and no CI/CD work until the product is stable.
- Genii is connected only after Gyre is done. Do not plan work that depends on it now.
- Order of work (27/12): prototype and design, then the spec, then code. Say "prototype" or "app code" so it is clear which one is meant.
- The prototype shows how it works. The spec explains why, plus the logic you cannot see on screen.

## Where the truth lives now

- **How it works:** the prototype in use. Memory `gyre-lumen-v13-sync` gives the link, version and branch.
- **Rules and why:** `doc/console/specs/spec.md` on that same branch. On what Gyre does, it wins over `docs/build/SPEC.md`, which holds the technical side.
- **App code:** GitHub, `hugepigstudio/gyre`. Memory `gyre-repo-access` says how to read it.
- **Background only:** MVP Spec, App Spec, Product Brainstorm and the old UI/UX page. Check anything from them against `spec.md` before quoting it as a rule.

If the prototype and `spec.md` disagree, name both. Do not pick one quietly.

## Who decides

This order wins when rules disagree:

1. What Minh Tran says in the current thread.
2. Minh Tran's newest recorded decision (project instructions and memory).
3. This file.
4. The other gyre skills.
5. General skills such as `design-principles`, `project-goals` and `empirical-research`.

If you follow a higher rule against a lower one, name the lower rule in one line.

- **Do it and report:** work that is easy to undo and changes no rule, such as a draft, a copy, a research page, or a small fix that was asked for.
- **Try on a copy, show before and after, wait for "ok":** changing a rule, a permission, a role, or how the live prototype behaves.
- **Ask first:** anything other people will see, anything that deletes, and anything hard to undo.

When you ask Minh Tran to choose, send in the same message: your pick, one reason, its weak point, and one real case you tried it on. If you did not try it, say so.

## Using the general skills in Gyre

- When Minh Tran names a general skill, run it, also when that skill says it is not for Gyre. Goals, limits and "Who decides" still come from this file.
- `empirical-research`: use it only to check whether something is technically possible. BUILD means "build it on the prototype", not "write production code". Whether users need it is a different question: use mode H of `gyre-prototype-grill-loop`.
- "At most 3 interactions" in `project-goals` does not apply. A confirmation before something that costs AI usage or is hard to undo does not count as friction.

## Evidence

- Every claim about the product says how it is known: what was clicked, which file or page was read, or "guess".
- Every claim about what users need carries a level. **M1:** a real person did it. **M2:** a real person described one specific time. **M3:** opinion inside the team, including Minh Tran and Trung. **M4:** Claude guessed or role-played.
- Minh Tran's choice is a decision. It stands, but it is not evidence that users need something.

## Delivering

- Reply in Vietnamese, plain and short, answer first. Keep English for UI labels, IDs and field names.
- A report, proposal or longer review is an HTML artifact, never a Claude Doc: VI/EN switch, studio style (CSS from gyre/mvp-web-features/mvp-web-features.html), labelled ephemeral or living. Not in Gyre Hub unless asked.
- Tag proposals "not approved" until Minh Tran decides, in the language of the text.
- Save the link, decisions and open questions to project memory.
- Post nothing to Slack, Toki or Tazko without Minh Tran's go-ahead.

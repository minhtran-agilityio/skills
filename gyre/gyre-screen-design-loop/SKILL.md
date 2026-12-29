---
name: gyre-screen-design-loop
description: "Use when Minh Tran asks to design or rework one Gyre screen (e.g. Package page, Project page, Settings, Sidebar): gather input by role, ask, draw options, simplify, check consistency, then lock and sync. Says thiết kế màn, vẽ màn, làm lại màn, chưa clear, vẽ option. To test or critique a flow that already works in the prototype, use gyre-prototype-grill-loop."
---

# Gyre screen design loop

Read `gyre-foundation` first: it holds the principles, goals, limits, who decides, and how to deliver.

One screen at a time, one thread per screen. This skill holds the steps only. Links, versions, sizes and colours change often, so they are not copied here.

## Where the standard lives

Read these live before drawing, in this order:

1. **The prototype in use:** memory `gyre-lumen-v13-sync` gives the link and version.
2. **Lumen, Gyre project:** memory `gyre-lumen-design-system`. Follow Accepted rules and existing patterns.
3. **Gyre UI Components:** memory `gyre-ui-components` gives the link. Reuse its exact markup.
4. **Earlier decisions about this screen:** memory, Product Brainstorm, and the feature's Notion review page.

If two of these disagree, say which one you followed and why. If no pattern fits, propose a new one in Lumen; do not invent it quietly.

## Steps

1. **Input by role.** Collect comments from Trung and teammates, and sort them by role: Admin, Member, Solo, big team. Roles are per package, so one person can hold two. Write the main job of each role on this screen.
2. **Gaps.** List where the prototype, the decisions and each role's flow disagree, in 3 to 5 bullets.
3. **Ask.** Few questions, each with options, one recommendation and a reason. Use a card only for a big choice. Save each answer right away.
4. **Draw.** When something is unclear ("chưa clear"), draw options A/B/C showing what each role sees, instead of explaining in text. For a small rule (counts, badges, order), test the chosen option on about 9 real cases: 0 items, 99+, mixed roles, a solo user, and so on.
5. **Research, only when asked.** Use `gyre-product-research`. For familiar patterns such as diff and review, start from GitHub and GitLab.
6. **Simplify.** One summary sentence, one list of what to look at, the rest closed. One way to switch views and one way to see more. Never two routes to the same content.
7. **Fix comments** as small edits. When asked "what happens after the click", draw that state.
8. **Check consistency.** The same component has the same size, position and wording on every screen. Measure the rendered result, then look at a screenshot in light and dark.
9. **Lock ("chốt").** Put the chosen design into the prototype in use, following section F of `gyre-prototype-grill-loop`. Save the decision in Product Brainstorm and memory, and remove what it replaces. Then stop editing the screen until Minh Tran reopens it.

## Check before showing

- **One thing at a time:** the next decision is clear without scrolling or opening anything.
- **Where am I:** each row says what it is, where it lives, and why it is yours. Drop any level the page already shows.
- **Counts:** a number means "waiting for you" and appears in one place.
- **Empty:** one line and one action, never a blank screen.
- **Coming back:** the user returns to the exact place, with the draft kept.
- **Status:** feedback appears where the user acted. Draft saved, sent, and AI finished look different. Sending and error states are drawn.
- **Control:** the effect is said before the click. On error, the input stays, the cause is named and the fix is linked.
- **Lists:** both List view and Grid view are drawn, with the same fields in the same order.
- **Object pages:** the header has pin and a ⋮ menu, split by role. Check what the real app supports before adding an action such as Delete.

## Rules

- A newer decision often reverses an older one. Rewrite the old rule everywhere it appears, and say in the reply what was removed.
- Two threads never edit the same screen at once.
- Change only what was asked. Keep titles.

**Done** when the screen is in the prototype, the decision is saved, and open questions are listed.

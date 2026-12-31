---
name: "gyre-ship-change"
description: "Use in Gyre when prototype.html or spec.md goes to or comes from GitHub. Says push, commit, open a PR, PR desc, merge, conflict, sync the newest version, revert PR, is it done. Minh Tran often writes in Vietnamese: match these by meaning. Not for app code."
---

# Gyre ship change

Read `gyre-foundation` first. This skill takes prototype and spec work to GitHub, and brings the newest version back, with as few messages from Minh Tran as possible. It does not judge the design (`gyre-prototype-grill-loop`) or write rows (`gyre-spec-writer`). Minh Tran often writes in Vietnamese, so match a request by meaning, not word for word.

**Aim:** Minh Tran types "push" once and "merge" once. Everything else is prepared before that, or done after it without asking.

## Which branch

Read memory `gyre-lumen-v13-sync` for the branch, the live page and how to reach the repo. Since 29/12 the base is `feat/batch-01`, not `main`. If two pages or branches could be meant, name the one you take in one line and go on.

## 1. Prepare the package, without being asked

Start when Minh Tran says "commit", or says the change is fine ("ok", "lgtm") and no question of this round is open. All of it is local and can be undone.

1. **Fetch the base and bring it in.** prototype.html is nearly one long file, so late merges are what cause conflicts. On a conflict, follow section 4.
2. **Look at what came in.** Name the pull requests that are new, and whether one touches the same screen.
3. **Check the exact file you will push,** not the working copy: the "Check it before Minh Tran sees it" part of `gyre-prototype-grill-loop`. If you changed `#td-src`, update its length and hash too, or the old Task page runs.
4. **Check the spec** with the table in `gyre-spec-writer`, including rows that say the opposite and the technical spec. Spec and prototype must say the same thing. If the spec needs no change, say why.
5. **Leave out what does not belong:** trial bars, real customer flows, test data, other threads' work.
6. **Commit locally** and write the pull request text.

Then send one message, under 120 words:

- what is in it, in 2 to 4 bullets;
- what the checks found, and what was not checked;
- rules still "(proposed)", if any, each with your pick;
- the last line: **"Type push: I push to [branch], open or update the draft PR with this text, and refresh the pages."**

If something still blocks the push, say that first and do not offer it.

## 2. After "push"

"Push" covers exactly what that last line named. Do all of it in one go: push, open the draft PR or update the one that exists, put the text on it, refresh the prototype page and the spec page, update memory. Then read it back from GitHub: head commit, files changed, can it merge. Report in 3 lines with the links.

Ask again only if the content changed after Minh Tran's "push", if GitHub shows a conflict, or if a step was not in the last line.

## 3. What always needs its own word

- **Merge.** Offer it with one line: reviewer yes or no, conflicts yes or no, open rules yes or no. If nobody has reviewed it, say so.
- Pushing to `feat/batch-01` or `main` directly, force push, deleting a branch.
- Tazko, Slack, Toki, or telling a teammate. Write the text ready to copy.

After a merge: confirm the new head of the base, sync the live page, and list the open pull requests that now conflict because of it.

## 4. Conflict

1. Say which pull request caused it, which parts of the file, and why both sides changed them.
2. Sort the parts. **Mechanical** (both add a line to the change log, both add a sentence in different places): keep both and go on. **Meaning** (two behaviours for one screen, two rules for one object): show both and your pick, and wait.
3. When Minh Tran said "don't resolve yet", do not resolve anything.
4. After resolving, test both sides' features, not only yours.

## 5. Sync the newest version

"Sync latest" means: the page Minh Tran named, or the live page in memory, gets the newest `feat/batch-01`.

1. Compare the hash first. If nothing is new, say so in one line and stop.
2. List what the page has that GitHub does not (trials, real flows). Keep it, unless Minh Tran says drop it. A plain overwrite loses it.
3. Open the page after publishing and click one thing from each newly merged pull request.
4. Reply: from which commit to which, the pull requests that came in, what was kept. Update memory.

## 6. Take a feature out

Before removing anything, list where it lives: prototype screens, spec rows, change log, technical spec, guide text, sample data, and anything another feature uses. Say what stays and why. After removing, search for its name and for the words users see. Name the person who built it so Minh Tran can tell them; do not message them.

## 7. Pull request text

English, for a teammate who was not in the chat. A bold first sentence with the result, then short bullets on what the user can do now, what changed in the spec, what is still open. Link the prototype page. No diary of tests, no list of attempts. Remove "still to decide" once it is decided. Rewrite the text when the content changes, so it never describes an older version.

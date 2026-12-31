# skills

Agent skills for making product and engineering decisions. Each skill is a folder with one `SKILL.md` file.

## Skills

The skills are in two folders: `elementals/` for any project, and `gyre/` for the Gyre project.

### Elementals

| Skill | What it does | Use it when |
| --- | --- | --- |
| [`design-principles`](elementals/design-principles/SKILL.md) | Sets five "X over Y" principles and a tie-breaking protocol | Choosing between architectures, resolving trade-offs, scoping features |
| [`project-goals`](elementals/project-goals/SKILL.md) | Defines success metrics and guardrails for the whole project and each subsystem | Scoping or prioritizing work, designing evals, checking impact |
| [`empirical-research`](elementals/empirical-research/SKILL.md) | Checks a new idea against the principles, goals and existing skills, with evidence | Deciding whether to build something, before writing production code |
| [`product-decision-checks`](elementals/product-decision-checks/SKILL.md) | Runs eight checks that turn a proposed solution into a tested hypothesis and a next action | Handling unclear product requests, weak evidence, roadmap trade-offs or PRDs, outside Gyre |

### Gyre

These skills are for the Gyre project only. In Gyre, use `gyre-foundation` instead of `design-principles` and `project-goals`.

| Skill | What it does | Use it when |
| --- | --- | --- |
| [`gyre-foundation`](gyre/gyre-foundation/SKILL.md) | Holds the shared principles, goals, fixed limits, where the truth lives and which rule wins | Running any other Gyre skill, choosing between options, setting scope or priority |
| [`gyre-prototype-grill-loop`](gyre/gyre-prototype-grill-loop/SKILL.md) | Designs one screen, and tries, critiques and tests a flow in the prototype, with before and after pictures for each suggested change | Designing or reworking a screen, checking a flow, asking why a feature is needed, or how users will learn it |
| [`gyre-proposal-review`](gyre/gyre-proposal-review/SKILL.md) | Reviews a proposal and gives a verdict: Go, Go with conditions or No-Go | Reviewing a proposal, RFC, architecture or design doc |
| [`gyre-product-concept`](gyre/gyre-product-concept/SKILL.md) | Turns a need into a concept, a smallest slice and a test | Shaping an idea, scoping an MVP, preparing a pitch |
| [`gyre-product-research`](gyre/gyre-product-research/SKILL.md) | Researches a product question and gives a recommendation with sources | Comparing competitors, UX patterns or best practices |
| [`gyre-spec-writer`](gyre/gyre-spec-writer/SKILL.md) | Writes and checks the product spec against the team's spec notes | Writing, changing or reviewing the product spec |
| [`gyre-ship-change`](gyre/gyre-ship-change/SKILL.md) | Takes prototype and spec work to GitHub and brings the newest version back | Committing, pushing, opening a PR, merging or syncing |

## How they fit together

**Elementals:** `empirical-research` reads `design-principles` and `project-goals`, so install all three together (`product-decision-checks` works on its own):

1. `design-principles` says how to choose.
2. `project-goals` says what success looks like.
3. `empirical-research` tests an idea against both and gives a verdict: `BUILD`, `ADAPT` or `DO NOT BUILD`.

**Gyre:** the other six skills read `gyre-foundation` first, so always install it with them.

## Install

For Claude Code, run these from the root of this repo to make the skills available in all your projects. They overwrite any installed copies with the same names.

Elementals:

```bash
mkdir -p ~/.claude/skills
cp -R elementals/* ~/.claude/skills/
```

Gyre:

```bash
mkdir -p ~/.claude/skills
cp -R gyre/* ~/.claude/skills/
```

To use them in one project only, copy the folders into that project's `.claude/skills/` instead.

## Usage

Claude can load a skill when a task matches its description. You can also call one directly:

```
/empirical-research Should we add CSV import?
```

## Before you use them

The numbers in `project-goals` (such as "< 60 seconds" and "> 95%") are targets to adjust for your own project.

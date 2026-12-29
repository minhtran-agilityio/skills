# skills

Agent skills for making product and engineering decisions. Each skill is a folder with one `SKILL.md` file.

## Skills

| Skill | What it does | Use it when |
| --- | --- | --- |
| [`design-principles`](elementals/design-principles/SKILL.md) | Sets five "X over Y" principles and a tie-breaking protocol | Choosing between architectures, resolving trade-offs, scoping features |
| [`project-goals`](elementals/project-goals/SKILL.md) | Defines success metrics and guardrails for the whole project and each subsystem | Scoping or prioritizing work, designing evals, checking impact |
| [`empirical-research`](elementals/empirical-research/SKILL.md) | Checks a new idea against the principles, goals and existing skills, with evidence | Deciding whether to build something, before writing production code |

## How they fit together

`empirical-research` reads the other two skills, so install all three together:

1. `design-principles` says how to choose.
2. `project-goals` says what success looks like.
3. `empirical-research` tests an idea against both and gives a verdict: `BUILD`, `ADAPT` or `DO NOT BUILD`.

## Install

For Claude Code, run this from the root of this repo to make the skills available in all your projects. It overwrites any installed copies with the same names:

```bash
mkdir -p ~/.claude/skills
cp -R elementals/design-principles elementals/project-goals elementals/empirical-research ~/.claude/skills/
```

To use them in one project only, copy the folders into that project's `.claude/skills/` instead.

## Usage

Claude can load a skill when a task matches its description. You can also call one directly:

```
/empirical-research Should we add CSV import?
```

## Before you use them

The numbers in `project-goals` (such as "< 60 seconds" and "> 95%") are targets to adjust for your own project.

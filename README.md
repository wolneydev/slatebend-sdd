# slatebend-sdd

Spec-Driven Development plugin for Claude Code. Templates and workflow: `spec.md` → `design.md` → `tasks.md` → `review.md`, plus project-level docs (`PRODUCT.md`, `PRINCIPLES.md`, `ARCHITECTURE.md`, `GLOSSARY.md`, `MEMORY.md`) and an ADR template.

## Install

```
/plugin marketplace add wolneydev/slatebend-sdd
/plugin install slate-sdd@slatebend-sdd
```

Repeat these two lines on every machine where you want it available — nothing else to copy by hand.

## Use

You don't need to know the flow — the skill drives it. On every step it detects where the project is, drafts the documents itself, asks only what it can't infer (always with a suggested answer, so "ok" is enough), and ends each reply with what comes next.

- `/slate-sdd:sdd [task.md | description | continue]` — the single entry point. Send a `task.md`, paste a requirement, or just say "continue".
- `/slate-sdd:sdd-init` — set up `docs/` explicitly (the skill also does it automatically when missing).
- `/slate-sdd:sdd-feature <name | task.md | description>` — start new work explicitly.
- Or just talk normally ("nova feature: ...", "o que falta?") — the skill triggers on its own.

All generated documents follow one writing style aimed at the model that reads them: clear, precise sentences inspired by ASD-STE100, and First Principles reasoning (each claim labeled Fact, Assumption or Decision). The style works in the project's language.

Flow: Setup → Spec → Design → Tasks → Implement → Review → Close. Small, obvious changes are triaged to a `tasks.md`-only shortcut.

## Repo name vs. plugin name

GitHub repo: `slatebend-sdd`. Plugin identifier (`name` in `plugin.json`): `slate-sdd` — that field, not the repo name, decides the `/slate-sdd:...` command prefix.

## Update

```
/plugin update slate-sdd
```

## Structure

```
.claude-plugin/
  plugin.json          # manifest — name: slate-sdd (decides the /slate-sdd: command prefix)
  marketplace.json     # lets this same repo serve as its own marketplace
skills/slate-sdd/
  SKILL.md             # the workflow instructions
  templates/           # the actual document templates, copied into projects
commands/
  sdd.md               # /slate-sdd:sdd — guided entry point
  sdd-init.md          # /slate-sdd:sdd-init
  sdd-feature.md       # /slate-sdd:sdd-feature
```

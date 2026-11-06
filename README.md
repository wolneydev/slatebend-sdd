# slatebend-sdd

Spec-Driven Development plugin for Claude Code. Templates and workflow: `spec.md` → `design.md` → `tasks.md` → `review.md`, plus project-level docs (`PRODUCT.md`, `PRINCIPLES.md`, `ARCHITECTURE.md`, `GLOSSARY.md`, `MEMORY.md`) and an ADR template.

## Install

```
/plugin marketplace add <seu-usuario-github>/slatebend-sdd
/plugin install slate-sdd@slatebend-sdd
```

Repeat these two lines on every machine where you want it available — nothing else to copy by hand.

## Use

- `/slate-sdd:sdd-init` — set up `docs/` in the current project (first time only).
- `/slate-sdd:sdd-feature <name>` — start a new feature with the full spec → design → tasks → review flow.
- Or just ask normally ("crie uma spec para X") — the `slate-sdd` skill triggers on its own when relevant.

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
  sdd-init.md          # /slate-sdd:sdd-init
  sdd-feature.md       # /slate-sdd:sdd-feature
```

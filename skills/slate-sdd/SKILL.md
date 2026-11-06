---
name: slate-sdd
description: Use when starting a new feature, writing a spec/design/tasks/review document, or setting up the docs/ structure for spec-driven development (SDD) in any project. Triggers on "nova feature", "crie uma spec", "sdd", "docs/specs".
---

# Spec-Driven Development (SDD)

This skill provides the document templates and workflow for spec-driven development: every feature moves through `spec.md` → `design.md` → `tasks.md` → `review.md` before and during implementation.

## When to use the full flow vs. skipping it

Use the full flow for a feature with real design decisions. For an obvious, small, reversible fix, skip straight to a `tasks.md` (or just implement it) — don't force a spec and design on a one-line change.

## Setting up a new project

If the project has no `docs/` folder yet, copy the project-level templates from `templates/` into the project:

```bash
mkdir -p docs/decisions docs/specs
cp ${CLAUDE_PLUGIN_ROOT}/templates/PRODUCT.md docs/PRODUCT.md
cp ${CLAUDE_PLUGIN_ROOT}/templates/PRINCIPLES.md docs/PRINCIPLES.md
cp ${CLAUDE_PLUGIN_ROOT}/templates/ARCHITECTURE.md docs/ARCHITECTURE.md
cp ${CLAUDE_PLUGIN_ROOT}/templates/GLOSSARY.md docs/GLOSSARY.md
cp ${CLAUDE_PLUGIN_ROOT}/templates/MEMORY.md docs/MEMORY.md
cp ${CLAUDE_PLUGIN_ROOT}/templates/decisions/0000-template.md docs/decisions/0000-template.md
```

Then fill in `PRODUCT.md` and `PRINCIPLES.md` with the user before writing any feature doc — every later doc assumes these exist. If the project already has a `docs/` folder with these files, do not overwrite them; read them for context instead.

## Starting a new feature

1. Pick the next number (check `docs/specs/` for the highest `NNN-` prefix) and a short kebab-case name: `docs/specs/NNN-feature-name/`.
2. Copy the feature templates in:

```bash
mkdir -p docs/specs/NNN-feature-name
cp ${CLAUDE_PLUGIN_ROOT}/templates/specs/spec.md docs/specs/NNN-feature-name/spec.md
cp ${CLAUDE_PLUGIN_ROOT}/templates/specs/design.md docs/specs/NNN-feature-name/design.md
cp ${CLAUDE_PLUGIN_ROOT}/templates/specs/tasks.md docs/specs/NNN-feature-name/tasks.md
cp ${CLAUDE_PLUGIN_ROOT}/templates/specs/review.md docs/specs/NNN-feature-name/review.md
```

Copy `templates/specs/research.md` too only when a decision needs investigation before design.

3. Fill in `spec.md` first. Do not write `design.md` until `spec.md`'s front matter says `status: approved` — ask the user to confirm it, or confirm it yourself if you were told to proceed without asking.
4. Fill in `design.md`, covering every `AC` from `spec.md`. Same approval gate before `tasks.md`.
5. Work through `tasks.md` one `T` at a time. Run each task's **Verify** command before moving to the next, and update its `Status` field.
6. When implementation is done, fill `review.md`: check every `AC`, run the project's test/lint/build commands, and record findings.

## Document rules

- Replace every `[placeholder]`. An empty section becomes `None.` — never delete the heading.
- Use IDs (`AC`, `Q`, `D`, `T`, `E`, `F`) to cross-reference between documents instead of copying text between them.
- Read `docs/PRINCIPLES.md` before `design.md` and before implementing any task — it holds stack, commands, and rules that are not repeated in the feature docs.
- If a requirement is unclear, add a `Q` to `spec.md` and ask rather than guessing. If a task conflicts with `docs/PRINCIPLES.md`, stop and ask.
- After `review.md` is approved, move any lasting lesson into `docs/MEMORY.md` and update its **Current State** section.

## Reference

Full templates are in `templates/` next to this file:
- `templates/PRODUCT.md`, `PRINCIPLES.md`, `ARCHITECTURE.md`, `GLOSSARY.md`, `MEMORY.md` — project level, created once.
- `templates/decisions/0000-template.md` — one ADR per decision that affects the whole project.
- `templates/specs/spec.md`, `design.md`, `tasks.md`, `review.md`, `research.md` — one set per feature.

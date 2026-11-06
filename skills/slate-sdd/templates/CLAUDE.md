# [Project name]

[One line: what this project is and who it is for.] Details: `docs/PRODUCT.md`.

## Always Load

@docs/PRINCIPLES.md
@docs/MEMORY.md

## Read When Relevant

- `docs/ARCHITECTURE.md` — components, boundaries, where code goes.
- `docs/GLOSSARY.md` — domain terms; use these exact names.
- `docs/decisions/` — why past choices were made. Check before proposing to change one.

## Workflow

Every feature lives in `docs/specs/NNN-feature-name/` and moves in this order (run `/slate-sdd:sdd` to be guided through it):

1. `spec.md` — what and why. Needs `status: approved` before design starts.
2. `design.md` — how. Needs `status: approved` before tasks start.
3. `tasks.md` — execution, one `T` at a time, verifying each.
4. `review.md` — implementation report and check against the spec.

`research.md` is optional: use it before the design when a choice needs investigation.

Small, obvious changes can skip `spec.md` and `design.md` and use only `tasks.md`.

## Doc Conventions

- Replace every `[placeholder]`, `NNN` and `YYYY-MM-DD`. If a section does not apply, write `None.` — never delete the heading.
- IDs: `AC` acceptance criterion and `Q` open question (spec) · `D` decision (design) · `T` task and `E` edge case (tasks) · `F` finding (review). Refer to items by ID instead of copying their text.
- Each fact lives in one doc; other docs point to it.
- Accepted ADRs are never edited: write a new one that supersedes it.
- When a feature is reviewed, move lasting learnings to `docs/MEMORY.md` and update its **Current State**.

## When in Doubt

- Requirement unclear → add a `Q` to `spec.md` and ask. Do not guess.
- Task conflicts with `docs/PRINCIPLES.md` → stop and ask.
- Finishing requires something in **Out of Scope** → stop and report.

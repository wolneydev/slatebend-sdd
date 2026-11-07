<!-- Write per slate-sdd "Writing style": short sentences, active voice, one term = one meaning, must/must not/may, quantify, label Fact/Assumption/Decision. -->

# [Project name]

[One sentence: what this project is and who uses it.] Details: `docs/PRODUCT.md`.

## Always Load

@docs/PRINCIPLES.md
@docs/MEMORY.md

## Read When Relevant

- `docs/ARCHITECTURE.md` — components, boundaries, location of new code.
- `docs/GLOSSARY.md` — domain terms. Use these exact names.
- `docs/decisions/` — reasons for past choices. Read the related ADR before you propose a change to a past choice.

## Workflow

Each feature lives in `docs/specs/NNN-feature-name/` and moves in this order (run `/slate-sdd:sdd` for guidance):

1. `spec.md` — what and why. Design must not start before `status: approved`.
2. `design.md` — how. Tasks must not start before `status: approved`.
3. `tasks.md` — execution. Do one `T` item at a time. Mark the item `[x]` only after its test passes.
4. `review.md` — implementation report and check against the spec.

Each feature document ends with a `handoff:` YAML block. Read the previous document's Handoff before you start the next step. Each Handoff item must appear in the next document.

`research.md` is optional. Use it before the design when a choice needs investigation.

A small, obvious change may skip `spec.md` and `design.md` and use only `tasks.md`.

## Doc Conventions

- Replace every `[placeholder]`, `NNN` and `YYYY-MM-DD`. If a section does not apply, write `None.` Never delete the heading.
- Write docs in short, active, precise sentences. Use one term per concept. Use only must / must not / may. Label each claim as Fact, Assumption or Decision.
- IDs: `AC` acceptance criterion and `Q` open question (spec) · `D` decision (design) · `T` task (tasks) · `F` finding (review). Refer to items by ID. Do not copy their text.
- Each fact lives in one doc. Other docs point to that doc.
- Never edit an accepted ADR. Write a new ADR that supersedes it.
- After a feature review, move lasting learnings to `docs/MEMORY.md` and update its **Current State**.

## When in Doubt

- Requirement is unclear → add a `Q` to `spec.md` and ask. Do not guess.
- Task conflicts with `docs/PRINCIPLES.md` → stop and ask.
- Completion needs an item from **Out of Scope** → stop and report.

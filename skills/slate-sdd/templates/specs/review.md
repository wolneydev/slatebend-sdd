---
status: pending    # pending | approved | approved-with-notes | changes-requested
---

# Review: [Feature name]

## Implementation Report

Filled in by the implementer when finishing `./tasks.md`.

- **Technical decisions:** [non-obvious choices and why, or `None.`]
- **Deviations:** [from spec or design, with the reason, or `None.`]
- **Remaining issues:** [pending items, or `None.`]

## Acceptance Criteria

Every AC from `./spec.md` appears here. Result: `pass` | `partial` | `fail`.

| AC | Result | Evidence |
| --- | --- | --- |
| AC1 | [result] | `[test name or command]` |
| AC2 | [result] | [what was observed] |

## Checks

- [ ] `[command: test + lint + typecheck + build]` passes.
- [ ] Every edge case in `./tasks.md` (E1–En) has a passing test.
- [ ] Diff limited to scope; nothing from **Out of Scope** was added.
- [ ] **Review Checklist** in `docs/PRINCIPLES.md` applied.

## Findings

Severity: `blocker` must be fixed before merge · `major` fixed within this feature · `minor` can wait.

- **F1** [severity] `[path:line]` — [problem] → [required action]

## Verdict

[One or two lines justifying `status` above. If `changes-requested`, list the blocking findings by ID.]

## Follow-ups

- **Memory:** [entry to add to `docs/MEMORY.md`, or `None.`]
- **ADR:** [decision that deserves a record in `docs/decisions/`, or `None.`]
- **New work:** [what should become a new spec, or `None.`]

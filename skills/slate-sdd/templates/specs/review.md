---
status: pending    # pending | approved | approved-with-notes | changes-requested
---
<!-- Write per slate-sdd "Writing style": short sentences, active voice, one term = one meaning, must/must not/may, quantify, label Fact/Assumption/Decision. -->

# Review: [Feature name]

## Implementation Report

The implementer fills in this section after the last task in `./tasks.md`.

- **Technical decisions:** [each non-obvious choice and its reason, or `None.`]
- **Deviations:** [each deviation from spec or design and its reason, or `None.`]
- **Remaining issues:** [each open item, or `None.`]

## Acceptance Criteria

List every AC from `./spec.md`. Result: `pass` | `partial` | `fail`.

| AC | Result | Evidence |
| --- | --- | --- |
| AC1 | [result] | `[test name or command]` |
| AC2 | [result] | [observed result] |

## Checks

- [ ] `[command: test + lint + typecheck + build]` passes.
- [ ] Each edge case in `./tasks.md` (E1–En) has a passing test.
- [ ] The diff contains only in-scope changes. Nothing from **Out of Scope** is added.
- [ ] The **Review Checklist** in `docs/PRINCIPLES.md` is applied.
- [ ] The feature documents follow the slate-sdd **Writing style**.

## Findings

Severity: `blocker` must be fixed before merge · `major` must be fixed in this feature · `minor` may wait.

- **F1** [severity] `[path:line]` — [problem] → [required action]

## Verdict

[Justify the `status` above in 1–2 sentences. If `changes-requested`, list the blocking findings by ID.]

## Follow-ups

- **Memory:** [entry for `docs/MEMORY.md`, or `None.`]
- **ADR:** [decision to record in `docs/decisions/`, or `None.`]
- **New work:** [item for a new spec, or `None.`]

---
status: pending    # pending | approved | approved-with-notes | changes-requested
---
<!-- Write per slate-sdd "Writing style": short sentences, active voice, one term = one meaning, must/must not/may, quantify, label Fact/Assumption/Decision. -->

# Review: [Feature name]

Reads first: `./tasks.md` → **8. Handoff**, then `./design.md` → **Handoff** and `./spec.md` → **Handoff**.

## Implementation Report

Fill in this section from `./tasks.md` → **8. Handoff** (`deviations`, `blocked`) and **7. Learning Memorandum**.

- **Technical decisions:** [each non-obvious choice and its reason, or `None.`]
- **Deviations:** [each deviation from spec or design and its reason, or `None.`]
- **Remaining issues:** [each open item, or `None.`]

## Acceptance Criteria

Traceability matrix. List every AC from `./spec.md` → **Handoff** `must_cover`. Each AC must have a design entry, a task and evidence. An empty cell is a `blocker` finding. Result: `pass` | `partial` | `fail`.

| AC | Design (`coverage`) | Task | Evidence (`ac_evidence`) | Result |
| --- | --- | --- | --- | --- |
| AC1 | [component] | T1 | `[test]` | [result] |
| AC2 | [component] | T2, T3 | `[test]` | [result] |

## Checks

- [ ] `[command: test + lint + typecheck + build]` passes.
- [ ] Each item in `./tasks.md` → section 6 is `[x]` and its test passes.
- [ ] The diff contains only in-scope changes. Nothing from **Out of Scope** is added.
- [ ] The **Review Checklist** in `docs/PRINCIPLES.md` is applied.
- [ ] The feature documents follow the slate-sdd **Writing style**.

## Findings

Severity: `blocker` must be fixed before merge · `major` must be fixed in this feature · `minor` may wait.

- **F1** [severity] `[path:line]` — [problem] → [required action]

## Verdict

[Justify the `status` above in 1–2 sentences. If `changes-requested`, list the blocking findings by ID.]

## Follow-ups

The Close step consumes this block. The next feature's spec reads `next_work`.

Write this block last. The next step reads this block first. List IDs and new information only. Do not copy text from the sections above.

```yaml
handoff:
  from: review.md
  to: close                # docs/MEMORY.md, docs/PRODUCT.md, docs/decisions/, next spec
  verdict: "[approved | approved-with-notes | changes-requested]"
  capability: "[One line for PRODUCT.md → Capabilities]"
  memory_entries:
    - "[Entry for docs/MEMORY.md, from tasks.md → 7. Learning Memorandum]"
  adrs_to_create:
    - "[Project-wide decision to record in docs/decisions/]"
  open_findings: [F2]      # minor findings left for later
  next_work:
    - "[Item for a new spec]"
```

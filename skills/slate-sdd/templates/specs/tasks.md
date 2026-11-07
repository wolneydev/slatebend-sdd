---
status: todo    # todo | in-progress | done | blocked
---
<!-- Write per slate-sdd "Writing style": short sentences, active voice, one term = one meaning, must/must not/may, quantify, label Fact/Assumption/Decision. -->

# TASK: [Task Title / ID]

Reads first: `./design.md` → **Handoff** (full flow) and `docs/MEMORY.md`. Each `coverage` AC becomes a minimum of one `T`. Each `files` entry appears in section 3. Each `decisions_to_follow` entry appears in section 3.

> **BLUF (Bottom Line Up Front):** [1–2 sentence summary of what is being delivered, the exact technical change, and the key user outcome.]

---

## 1. What
[Direct summary of the target behavior, API endpoint, or component being modified or created.]

- **Core Deliverable:** [Primary feature/fix]
- **Target Component/System:** [Name of system/service/module]

---

## 2. Why It Matters
[Business/technical rationale for why this task is critical right now and what issue it resolves.]

- **Impact:** [Business/User value]
- **Problem Solved:** [Concise description of the pain point]

---

## 3. How It Will Be Done
[Technical approach and high-level execution strategy. In the full flow, summarize `./design.md` and refer to its `D` IDs.]

- **Architectural Approach:** [Pattern/framework strategy]
- **Key Files Modified/Created:**
  - `path/to/file.ext` — [Responsibility]
  - `path/to/file.ext` — [Responsibility]

---

## 4. User Q&A Context
[Record of clarifications gathered from the user before starting implementation. In the full flow, refer to the `Q` IDs in `./spec.md`.]

- **Q:** [Clarification question asked to the user]
  - **A:** [User's response/decision]
- **Q:** [Clarification question asked to the user]
  - **A:** [User's response/decision]

---

## 5. User Flow / Navigation (Breadcrumbs)
> *Skip if not applicable (e.g., pure backend/refactoring tasks). Write `None.`*

`[App Section]` > `[Page / Screen]` > `[Component]` > `[Action / Target Feature]`

*Example:* `Settings` > `Billing & Plans` > `Payment Methods` > `Add New Credit Card Modal`

---

## 6. Deliverables & Test Summary

### Scope Checklist & Verification

Each item is one task `T`, done in order. Mark `[x]` only after its test passes. Include error and edge-case behaviors as items. If an item is blocked, add `- **Blocked:** [reason]` under it.

- [ ] **T1:** [Specific deliverable/behavior] (covers AC1)
  - **Covered by Test:** `[path/to/test_file.spec.ts]` (`test_case_name`)
- [ ] **T2:** [Specific deliverable/behavior] (covers AC2)
  - **Covered by Test:** `[path/to/test_file.spec.ts]` (`test_case_name`)
- [ ] **T3:** [Specific deliverable/behavior] (covers AC2)
  - **Covered by Test:** `[path/to/test_file.spec.ts]` (`test_case_name`)

### Final Verification Command
```bash
[command to run test + lint + typecheck]
```

---

## 7. Learning Memorandum (Agent Memory Log)
> **Notice to AI Agent:** Parse and store the record below into memory (`docs/MEMORY.md`) to avoid duplicating implemented logic, patterns, or architecture in future tasks. Fill it in after the **Final Verification Command** passes.

```yaml
memorandum:
  task_id: "[TASK-ID]"
  completed_at: "[YYYY-MM-DD]"
  implemented_patterns:
    - "[Key architectural design decision or pattern established]"
    - "[Reusable utility, hook, or service added]"
  state_changes:
    - "[Database schema updates, new API endpoints, or state mutations introduced]"
  do_not_repeat:
    - "[Deprecated pattern or rejected approach that must not be attempted again]"
```

---

## 8. Handoff → review.md
> *Small flow without `review.md`: write `to: MEMORY.md` and fill in only `status`, `completed` and `deviations`.*

Write this block last. The next step reads this block first. List IDs and new information only. Do not copy text from the sections above.

```yaml
handoff:
  from: tasks.md
  to: review.md
  status: done             # done | blocked
  completed: [T1, T2, T3]
  blocked:
    - "[T-ID] — [reason]"
  ac_evidence:             # every AC → the test that proves it
    AC1: "[path/to/test_file]::[test_case_name] (T1)"
    AC2: "[path/to/test_file]::[test_case_name] (T2, T3)"
  deviations:
    - "[Deviation from spec or design] — reason: [...]"
  verification_result: "[Final Verification Command result — e.g., 42 tests pass, 0 lint errors]"
```

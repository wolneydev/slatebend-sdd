---
status: todo    # todo | in-progress | done | blocked
---
<!-- Write per slate-sdd "Writing style": short sentences, active voice, one term = one meaning, must/must not/may, quantify, label Fact/Assumption/Decision. -->

# [TASK TITLE]

## Why

[State the current problem. State why it must be solved now. 2–4 sentences, no subheadings. Summarize `./spec.md` → Problem. Do not add requirements here.]

Expected result: [one concrete, observable benefit for the user or the system.]

## What

[State the behavior after completion in 1–2 sentences.]

The system must:

- [behavior] (AC1)
- [behavior] (AC2)

### Expected Behavior

One example per AC. Use the real format and the language tag in each block (`http`, `json`, `bash`).

#### AC1 — [scenario / endpoint]

Input:

```text
[request, command or call]
```

Output:

```text
[response, return value or resulting state]
```

#### AC2 — [scenario / endpoint]

...

## Edge Cases & Errors

| ID | Scenario | Expected behavior | Covered by test |
| --- | --- | --- | --- |
| E1 | [invalid input] | [status, exception or return value] | `[test name]` |
| E2 | [resource does not exist] | [...] | `[...]` |
| E3 | [external service fails] | [...] | `[...]` |

Use the error pattern in `[path]`.

## Out of Scope

This task **does not include**:

- [item]
- [item]

If completion needs one of these items, stop and report. Do not implement the item.

## Context

Read first: `./spec.md` (acceptance criteria) and `./design.md` (approach and interfaces).

Relevant files (read before you implement):

- `[path]` — [responsibility] · reference for [pattern]
- `[path]` — [responsibility]

Task-specific constraints:

- [e.g., Schema `X` must stay compatible.]
- [e.g., Use service `Y`. Do not create a new service.]

> General project rules (stack, patterns, dependency policy, error handling) are in `docs/PRINCIPLES.md`. Do not repeat them here.

## Tasks

Do the tasks in order. Run **Verify** before the next task. Update **Status** after each change (`todo` | `in-progress` | `done` | `blocked`).

### T1: [name]

- **Status:** todo
- **Covers:** AC1, E1
- **Depends on:** None
- **Files:** `[file]`, `[file]`

**Implementation**

- [technical requirement, one per line]
- [edge case to handle]

**Verify**

```bash
[command]
```

Expected: [pass result with a value — e.g., "4 tests pass", "returns `201` with the new `id`".]

### T2: [name]

...

## Done when

- [ ] Each behavior in **What** works, including each case in **Edge Cases & Errors**.
- [ ] New tests are added. The full test suite passes.
- [ ] `[command: test + lint + typecheck + build]` runs without errors.
- [ ] Manual flow: `[command/request]` → `[expected result]`.
- [ ] The diff contains only in-scope changes. Nothing from **Out of Scope** is added.
- [ ] The report is written in `./review.md`.

## Report

After completion, fill in **Implementation Report** in `./review.md`. Repeat the report in your reply:

- Each non-obvious **technical decision** and its reason.
- Each **deviation** from the spec or design (or `None.`).
- Each **remaining issue** or open item (or `None.`).

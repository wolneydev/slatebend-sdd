---
status: todo    # todo | in-progress | done | blocked
---

# [TASK TITLE]

## Why

[Current problem and why it needs to be solved now. 2–4 lines, no subheadings. Summarizes `./spec.md` → Problem; do not add requirements here.]

Expected result: [concrete benefit for the user or system.]

## What

[Desired behavior upon completion, in 1–2 lines.]

The system must:

- [behavior] (AC1)
- [behavior] (AC2)

### Expected Behavior

One example per AC. Use the real format and language tag in each block (`http`, `json`, `bash`…).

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
| E1 | [invalid input] | [status / exception / return] | `[test name]` |
| E2 | [non-existent resource] | [...] | `[...]` |
| E3 | [external service failure] | [...] | `[...]` |

Follow the existing error pattern in `[path]`.

## Out of Scope

This task **does not include**:

- [item]
- [item]

If finishing seems to require one of these, stop and report instead of implementing it.

## Context

Read first: `./spec.md` (acceptance criteria) and `./design.md` (approach and interfaces).

Relevant files (inspect before implementing):

- `[path]` — [responsibility] · use as reference for [pattern]
- `[path]` — [responsibility]

Task-specific constraints:

- [e.g., maintain compatibility with schema X]
- [e.g., reuse service Y instead of creating a new one]

> General project rules (stack, patterns, dependency policy, error handling) are in `docs/PRINCIPLES.md`. Do not repeat them here.

## Tasks

Work in order. Run **Verify** before moving to the next task and update **Status** as you go (`todo` | `in-progress` | `done` | `blocked`).

### T1: [name]

- **Status:** todo
- **Covers:** AC1, E1
- **Depends on:** None
- **Files:** `[file]`, `[file]`

**Implementation**

- [technical requirement]
- [relevant edge case]

**Verify**

```bash
[command]
```

Expected: [what passing looks like — e.g., "4 tests pass", "returns 201 with the new id".]

### T2: [name]

...

## Done when

- [ ] Every behavior in **What** works, including the cases in **Edge Cases & Errors**.
- [ ] New tests added; full suite passing.
- [ ] `[command: test + lint + typecheck + build]` runs without errors.
- [ ] Manual flow: `[command/request]` → `[expected result]`.
- [ ] Diff limited to scope; nothing from **Out of Scope** was added.
- [ ] Report written in `./review.md`.

## Report

Upon completion, fill in **Implementation Report** in `./review.md` and repeat it in your reply:

- Non-obvious **technical decisions** you made.
- **Deviations** from the spec or design (or `None.`)
- **Remaining issues** / pending items (or `None.`)

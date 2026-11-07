---
status: draft    # draft | approved
---
<!-- Write per slate-sdd "Writing style": short sentences, active voice, one term = one meaning, must/must not/may, quantify, label Fact/Assumption/Decision. -->

# Design: [Feature name]

Implements `./spec.md`. This design must cover every AC in `./spec.md`.

Reads first: `./spec.md` → **Handoff** (and `./research.md` → **Handoff**, if it exists). Each `must_cover` AC appears in `coverage` below. Each `open_non_blocking` Q gets a default as a `D` entry.

## Approach

Derived from: [AC IDs, constraints and facts from `./spec.md` that set the shape of the solution].

[State the main idea in 3–6 sentences. Name the components. State why this is the simplest approach that satisfies the ACs.]

## Affected Components

- `[path]` — new · [responsibility]
- `[path]` — changed · [what changes]

## Data Model

[List new or changed entities, fields, indexes and migrations.]

```sql
[schema, migration or type definition]
```

## Interfaces

Endpoints, functions, events or commands that this feature adds or changes.

### `[METHOD /path or functionName()]`

Request:

```json
{}
```

Response `[status]`:

```json
{}
```

Errors: `[status]` when [condition] · `[status]` when [condition].

## Flow

1. [component] → [component]: [action]
2. [component] → [component]: [action]

## Decisions

Choices local to this feature. A choice that affects the whole project becomes an ADR in `docs/decisions/`.

- **D1** — [choice]. Reason: [fact, AC or constraint]. Rejected: [alternative] — [reason].

## Risks

- [risk, with its trigger] → [mitigation]

## Test Strategy

- **Unit:** [behavior tested in isolation]
- **Integration:** [behavior tested across components or against the database]
- **Manual:** [check done by hand, or `None.`]

## Handoff → tasks.md

Write this block last. The next step reads this block first. List IDs and new information only. Do not copy text from the sections above.

```yaml
handoff:
  from: design.md
  to: tasks.md
  summary: "[One sentence: the approach.]"
  coverage:                # every AC from spec.md → where it is implemented
    AC1: "[component / interface]"
    AC2: "[component / interface]"
  files:
    - "[path] — new"
    - "[path] — changed"
  decisions_to_follow: [D1, D2]
  tests_required:          # every AC → test level
    AC1: unit
    AC2: integration
  risks_to_watch:
    - "[risk] → [mitigation]"
```

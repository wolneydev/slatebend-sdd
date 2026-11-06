---
status: draft    # draft | approved
---
<!-- Write per slate-sdd "Writing style": short sentences, active voice, one term = one meaning, must/must not/may, quantify, label Fact/Assumption/Decision. -->

# Design: [Feature name]

Implements `./spec.md`. This design must cover every AC in `./spec.md`.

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

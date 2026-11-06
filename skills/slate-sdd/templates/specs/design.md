---
status: draft    # draft | approved
---

# Design: [Feature name]

Implements `./spec.md`. Every AC there must be covered by this design.

## Approach

[How the solution works in 3–6 lines: the main idea, the components involved and why this approach.]

## Affected Components

- `[path]` — new · [responsibility]
- `[path]` — changed · [what changes]

## Data Model

[New or changed entities, fields, indexes and migrations.]

```sql
[schema, migration or type definition]
```

## Interfaces

Endpoints, functions, events or commands this feature adds or changes.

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

1. [component] → [component]: [what happens]
2. [component] → [component]: [what happens]

## Decisions

Choices local to this feature. A choice that affects the whole project becomes an ADR in `docs/decisions/`.

- **D1** — [choice], because [reason]. Rejected: [alternative] — [why].

## Risks

- [risk] → [mitigation]

## Test Strategy

- **Unit:** [what is tested in isolation]
- **Integration:** [what is tested across components or against the database]
- **Manual:** [what is checked by hand, or `None.`]

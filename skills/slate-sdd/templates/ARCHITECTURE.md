<!-- Write per slate-sdd "Writing style": short sentences, active voice, one term = one meaning, must/must not/may, quantify, label Fact/Assumption/Decision. -->

# Architecture

[List the parts of the system. State the path of one request through the parts. 3–5 sentences.]

## Components

| Component | Path | Responsibility | Depends on |
| --- | --- | --- | --- |
| [name] | `[path/]` | [one sentence] | [components] |
| [name] | `[path/]` | [one sentence] | [components] |

## Boundaries

Allowed communication between components. A change to a boundary needs an ADR.

- [e.g., Only `repositories/` accesses the database.]
- [e.g., `domain/` must not import from `api/`.]

## Main Flows

### [Flow name — e.g., Checkout]

1. [component] → [component]: [action]
2. [component] → [component]: [action]

## Data

| Store | Holds | Owned by |
| --- | --- | --- |
| [e.g., Postgres] | [entities / tables] | [component] |

## External Services

| Service | Purpose | Used by | On failure |
| --- | --- | --- | --- |
| [e.g., Stripe] | [e.g., payments] | `[path]` | [retry / fallback / error] |

## Cross-cutting

- **Auth:** [mechanism and location in the code]
- **Config:** [environment variables and the code that reads them]
- **Logging / observability:** [tool and pattern]

## Directory Map

```text
[top-level folders, one comment each]
```

## Diagram

Optional. The diagram summarizes the sections above. If the diagram and the text differ, the text is correct.

```mermaid
flowchart LR
  Client --> API --> Service --> DB[(Database)]
```

# Architecture

[What the system is made of and how a request travels through it. 3–5 lines.]

## Components

| Component | Path | Responsibility | Depends on |
| --- | --- | --- | --- |
| [name] | `[path/]` | [one line] | [components] |
| [name] | `[path/]` | [one line] | [components] |

## Boundaries

Who may talk to whom. Breaking a boundary requires an ADR.

- [e.g., only `repositories/` access the database]
- [e.g., `domain/` never imports from `api/`]

## Main Flows

### [Flow name — e.g., Checkout]

1. [component] → [component]: [what happens]
2. [component] → [component]: [what happens]

## Data

| Store | Holds | Owned by |
| --- | --- | --- |
| [e.g., Postgres] | [entities / tables] | [component] |

## External Services

| Service | Purpose | Used by | On failure |
| --- | --- | --- | --- |
| [e.g., Stripe] | [e.g., payments] | `[path]` | [retry / fallback / error] |

## Cross-cutting

- **Auth:** [how it works and where it lives]
- **Config:** [environment variables and where they are read]
- **Logging / observability:** [tool and pattern]

## Directory Map

```text
[top-level folders, one comment each]
```

## Diagram

Optional summary of the sections above; the text is the source of truth.

```mermaid
flowchart LR
  Client --> API --> Service --> DB[(Database)]
```

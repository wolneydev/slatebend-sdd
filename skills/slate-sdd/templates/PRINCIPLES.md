# Principles

Rules that apply to every task. If a task conflicts with a rule here, stop and ask before implementing.

Keywords: **Must** = always · **Never** = forbidden · **Prefer** = default; deviate only with a stated reason.

## Stack

| Layer | Choice | Version |
| --- | --- | --- |
| Language | [e.g., TypeScript] | [e.g., 5.x] |
| Framework | [...] | [...] |
| Database | [...] | [...] |
| Tests | [...] | [...] |

## Commands

```bash
[command]   # install dependencies
[command]   # run locally
[command]   # run all tests
[command]   # run a single test file
[command]   # lint + format
[command]   # typecheck
[command]   # build
```

## Code

- **Must** [e.g., follow the boundaries in `docs/ARCHITECTURE.md`]
- **Never** [e.g., use `any`]
- **Prefer** [e.g., small pure functions over classes]

## Dependencies

- **Never** [e.g., add a dependency without justifying it in the review report]
- **Prefer** [e.g., the standard library or a dependency already in use]

## Errors & Logging

- **Must** [e.g., throw `AppError` from `src/errors.ts`]
- **Never** [e.g., log tokens, passwords or personal data]

## Testing

- **Must** [e.g., every AC has at least one test]
- [where tests live and how they are named]

## Security

- **Must** [e.g., validate every external input at the boundary]
- **Never** [e.g., commit secrets; config comes from environment variables]

## Git

- [branch naming]
- [commit message format]

## Review Checklist

Applied in every `review.md`.

- [ ] [e.g., no new warnings]
- [ ] [e.g., public functions are typed]
- [ ] [e.g., no secrets or personal data in code or logs]

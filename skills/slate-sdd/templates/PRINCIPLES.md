<!-- Write per slate-sdd "Writing style": short sentences, active voice, one term = one meaning, must/must not/may, quantify, label Fact/Assumption/Decision. -->

# Principles

Rules for every task. If a task conflicts with a rule here, stop and ask before you implement.

Keywords: **Must** = always · **Never** = forbidden · **Prefer** = default; a deviation needs a stated reason.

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

- **Must** [e.g., obey the boundaries in `docs/ARCHITECTURE.md`]
- **Never** [e.g., use `any`]
- **Prefer** [e.g., small pure functions over classes]

## Dependencies

- **Never** [e.g., add a dependency without a reason in the review report]
- **Prefer** [e.g., the standard library or a dependency already in use]

## Errors & Logging

- **Must** [e.g., throw `AppError` from `src/errors.ts`]
- **Never** [e.g., log tokens, passwords or personal data]

## Testing

- **Must** [e.g., each AC has a minimum of one test]
- [test location and naming rule]

## Security

- **Must** [e.g., validate each external input at the boundary]
- **Never** [e.g., commit secrets; read configuration from environment variables]

## Git

- [branch naming rule]
- [commit message format]

## Review Checklist

Apply this checklist in every `review.md`.

- [ ] [e.g., The build has no new warnings.]
- [ ] [e.g., Each public function has types.]
- [ ] [e.g., Code and logs contain no secrets and no personal data.]

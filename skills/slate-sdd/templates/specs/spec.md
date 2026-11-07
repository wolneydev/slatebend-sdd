---
status: draft    # draft | approved
---
<!-- Write per slate-sdd "Writing style": short sentences, active voice, one term = one meaning, must/must not/may, quantify, label Fact/Assumption/Decision. -->

# [Feature name]

## Problem

[Name the affected user. State what fails today. State why it matters now. 2–4 sentences, no subheadings.]

Expected result: [one observable outcome — e.g., "The user resets the password without a support ticket."]

## Facts & Assumptions

The base for every AC below. Verify an assumption before design, or record it as a `Q`.

- **Fact:** [verified statement] — source: `[file, command, data or document]`
- **Assumption:** [unverified statement] → verify by: [check, test or question]

## Acceptance Criteria

One behavior per criterion. Each criterion is testable alone. `design.md`, `tasks.md` and `review.md` use these IDs.

- **AC1** — Given [context], when [actor] [action], then [observable result with a value].
- **AC2** — Given [context], when [actor] [action], then [observable result with a value].

## Constraints

Non-functional requirements. Each constraint has a number or a verifiable condition.

- [e.g., The p95 response time must be less than 300 ms.]
- [e.g., Logs must not contain personal data.]
- [e.g., API v1 clients must work without changes.]

## Out of Scope

This feature **does not include**:

- [item] — [reason, or the spec that handles it]

## Open Questions

Record each doubt here. Do not guess. Design must not start while a `blocking` question is open.

- **Q1** [blocking] — [question] → [answer, or `open`]
- **Q2** [non-blocking] — [question] → [answer, or `open`]

## Handoff → design.md

Write this block last. The next step reads this block first. List IDs and new information only. Do not copy text from the sections above.

```yaml
handoff:
  from: spec.md
  to: design.md            # research.md, if a key choice needs investigation
  summary: "[One sentence: what this feature delivers and for whom.]"
  must_cover: [AC1, AC2]   # every AC; design.md maps each one
  must_respect:
    - "[Constraint that limits the design]"
  verify_first:
    - "[Assumption to verify before the approach is chosen]"
  decided_by_user:
    - "Q1 → [answer]"
  open_non_blocking: [Q2]  # design records a default for each
```

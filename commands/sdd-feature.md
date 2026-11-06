---
description: Start a new feature using the spec-driven development flow
argument-hint: [feature-name | path/to/task.md | description]
---

Use the `slate-sdd` skill in guided mode to start new work from: "$ARGUMENTS".

If it's a file path, read it as raw requirements; if it's a description, use it as is; if it's only a name, use it as the feature name and ask what the feature should do. Run setup first if `docs/` isn't ready, then triage, create `docs/specs/NNN-name/`, pre-fill the spec from the input, ask only the gaps, and end with the guide block. Do not start `design.md` until I approve the spec.

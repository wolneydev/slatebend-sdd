---
description: Guided SDD — send a task.md, a requirement or just "continue"; I'll tell you what's next
argument-hint: [path/to/task.md | description | continue]
---

Use the `slate-sdd` skill in guided mode. Input: "$ARGUMENTS".

Run the skill's loop: detect the current SDD state of this project, absorb the input (if it's a file path, read it; if it's text, treat it as requirements; if it's empty or "continue", resume the active feature), do the current step's work yourself, ask only the gaps with suggested answers, and end with the guide block.

<!-- Write per slate-sdd "Writing style": short sentences, active voice, one term = one meaning, must/must not/may, quantify, label Fact/Assumption/Decision. -->

# Research: [Question to answer]

Optional. Use this document before `design.md` when a choice needs investigation.

Reads first: `./spec.md` → **Handoff** (`verify_first`).

## Question

[State the decision to make. State why the answer is not obvious. 1–3 sentences.]

## Options

Each pro and con is a **Fact** with a source or an **Assumption** with a verification method.

### [Option A]

- **Pros:** [...]
- **Cons:** [...]
- **Evidence:** [benchmark, documentation or prototype result] — source: [link or path]

### [Option B]

- **Pros:** [...]
- **Cons:** [...]
- **Evidence:** [...] — source: [...]

## Recommendation

[Name the chosen option. State the fact that decides the choice. Copy the result to `design.md` → Decisions.]

## Sources

- [Title](URL)

## Handoff → design.md

Write this block last. The next step reads this block first. List IDs and new information only. Do not copy text from the sections above.

```yaml
handoff:
  from: research.md
  to: design.md
  question: "[The decision this research answers.]"
  recommendation: "[Chosen option.]"
  deciding_fact: "[Fact that decides the choice] — source: [link or path]"
  adopt_as: D1             # the D entry in design.md that records this choice
  verified_assumptions:
    - "[Assumption from spec.md] → [confirmed | rejected]"
```

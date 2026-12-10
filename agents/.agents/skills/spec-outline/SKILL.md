---
name: spec-outline
description: Drafts a design doc's argument skeleton (verdict, named requirements, constraints, design headings with "what we do" lines, tagged work list, contention list) with no prose, for approval before drafting. Stage 3 of design-doc.
---

Read the notes file, the evidence ledger, and [../design-doc/style.md](../design-doc/style.md). Produce one short outline in chat (or in the notes file when long):

```markdown
Verdict: <one sentence>
Scope / Out of scope: ...
Requirements: R1 <name> ...
Constraints: C1 <name>: today ... / means ...
Design
  3.1 <area>: what we do ... (Covers: R1, R3)
Contentions
  Q1 <decision reviewers must make>: options A/B, leaning A because ...
Work list (from tags)
  build: ...  | design in LLD: ... | open: Q1 | out of scope: ...
Terms: <words a cold reviewer won't know>
```

Checks before the checkpoint:
- Every requirement covered by a design section; every "build" item in the work list.
- Each contention passes the bar: needs a reviewer decision, not an unrun fact check.
- Ask Dexter about structure rather than guessing.

## Checkpoint (end of stage)

End with this block, then stop and wait:

```markdown
## ⏸ Stage 3 done: outline
Produced: <file/section>
Decide: <1-3 concrete choices for Dexter>
Next: `grill-me` (stress-test the contentions). Say "go", or redirect.
```
Update `Stage:` in the notes file only after Dexter says go.

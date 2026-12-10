---
name: spec-evidence-ledger
description: Builds a design doc's evidence ledger: facts with links, each marked verified, inferred, or unknown, and decides which unknowns to run down. Stage 2 of design-doc. Use after framing, before outlining.
---

Write `~/projects/docs/<topic>/evidence/ledger.md` (or update it).

```markdown
| # | Claim | Status | Source |
|---|---|---|---|
| E1 | Seeding uses build_company_policy_from_template | verified | <permalink> |
| E2 | Parent jurisdiction covers child | inferred | <test link> |
```

- verified = read the code/data yourself. inferred = indirect evidence. unknown = not checked.
- Run down unknowns that could change the verdict (targeted reads, read-only queries with Dexter's approval). Others: mark "defer".
- Flag candidate contentions: places where reasonable engineers would choose differently. These seed stage 3.
- Detail (tables, traces) stays in `evidence/`; the doc will link, not copy.

## Checkpoint (end of stage)

End with this block, then stop and wait:

```markdown
## ⏸ Stage 2 done: evidence
Produced: <file/section>
Decide: <1-3 concrete choices for Dexter>
Next: `spec-outline` (turn evidence into the argument). Say "go", or redirect.
```
Update `Stage:` in the notes file only after Dexter says go.

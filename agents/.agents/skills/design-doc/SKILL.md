---
name: design-doc
description: Conducts Dexter's guided design-doc workflow (frame, evidence, outline, grill, draft, review, publish) with a checkpoint between stages. Use when starting, resuming, or asking "where are we" on a design doc, mini-spec, or tech spec.
argument-hint: "[topic | resume <notes path>]"
---

Guided, not autonomous. Run one stage, emit its checkpoint, wait for Dexter.

## State

One notes file per doc: `~/projects/docs/<topic>/<slug>-notes.md`. Header:

```markdown
Stage: 3 outline
Doc: <path or Google Doc URL>
Audience: <who reads it>
## Decision log
- <date> <decision> (swept: yes/no)
```
Resume = read the notes file, report stage + open decisions, offer the next skill.

## Stages

| # | Stage | Skill | Exit gate (Dexter approves) |
|---|---|---|---|
| 1 | Frame | `dexter-planning-mode` | Artifact type, audience, verdict-to-test |
| 2 | Evidence | `spec-evidence-ledger` | Facts relied on; unknowns resolved or deferred |
| 3 | Outline | `spec-outline` | Verdict, story headings, tagged work, contention list |
| 4 | Grill | `grill-me` | Each contention resolved or deferred |
| 5 | Draft | `write-spec` (section mode) | Each section approved |
| 6 | Review | `review-spec self` | Must-fixes chosen |
| 7 | Publish | `gdoc-publish` | Manual steps listed |

Skip a stage only when Dexter says so; record it in the notes file. Going back is normal (e.g. grill reveals a new fact → stage 2).

## Rules that span stages

- Style rules: [style.md](style.md). Stages 3, 5, 6 apply them.
- Every decision → append to the decision log, then sweep the whole doc for contradicting text before the next checkpoint.
- At a stage boundary with heavy history, offer `handoff-prompt`.

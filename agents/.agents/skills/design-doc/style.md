# Design-doc style rules

Apply as a checklist on the whole doc, not per correction.

## Story
- Doc is an argument for a design, not a write-up of findings. Order by reviewer questions, not investigation order.
- Overview states verdict, scope, out of scope.
- Each design section leads with "what we do", then *Covers:* requirements.
- Every row/bullet tagged: works today / build / open / out of scope. Never mix problem and solution in one row.
- Rejected designs go in alternatives, never in a list of surfaces.
- Named requirements (R1 ...) and constraints (C1 ...) with short names, so readers don't scroll back.
- Constraints as "today" vs "what it means for <change>".

## Open questions
- Only real reviewer decisions. Run unknowns down in code first; unresolved facts go to the evidence ledger.
- Format: question, "Additional context:", optional options with tradeoffs + recommendation, empty "Notes:".

## Words
- Less wordy. Worked snippets and generic examples over prose; no invented company names.
- No em dashes. Minimal bold. No AI-isms or narrated phrasing.
- Use the code/UI term; any term a cold reviewer won't know goes in Terms or gets replaced.
- Evidence in `evidence/`; body keeps one sentence + link. Implementation details go to the LLD.

## Links
- Clickable: GitHub permalinks at a pinned SHA, file://, Google URLs.

## Before handing over
- Factual claims re-checked against code and against the rest of the doc.
- Decision log swept.
- Work list regenerated from "build" tags.

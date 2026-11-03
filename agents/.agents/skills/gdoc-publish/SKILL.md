---
name: gdoc-publish
description: Publishes or updates a Markdown design doc in Google Docs via the Docs MCP, then lists what the API can't do for manual finish. Stage 7 of design-doc. Use when moving a doc to Google Docs or syncing edits.
---

## Before pushing
- Ask: new doc or update existing? Once in Google Docs, it is the main copy; mark the local `.md` stale.
- Code comments kept to about 60 characters (they wrap).
- Mermaid → note for Dexter to render as an image. Local images can't be inserted.

## Pushing
- Read the doc structure first (`read_doc`); use current indices, re-read after each batch.
- Code snippets: Roboto Mono 9pt, light gray shading (API can't make code blocks).
- Never change table widths, layout, or formatting unless asked. If a formatting complaint is ambiguous, ask with a screenshot description before acting.

## Manual-steps list (always emit)
- [ ] Images to drag in: <file> under <section>
- [ ] Mermaid to render: <section>
- [ ] Tables to center (API can't): <tables>
- [ ] Snippets to convert to code blocks: <sections>

## Checkpoint (end of stage)

End with this block, then stop and wait:

```markdown
## ⏸ Stage 7 done: publish
Produced: <file/section>
Decide: <1-3 concrete choices for Dexter>
Next: `handoff-prompt` (optional: checkpoint for review rounds). Say "go", or redirect.
```
Update `Stage:` in the notes file only after Dexter says go.

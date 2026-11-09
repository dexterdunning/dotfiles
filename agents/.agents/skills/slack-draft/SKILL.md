---
name: slack-draft
description: Draft a Slack message in the user's voice. Use when asked to draft or write a Slack message, post in a channel, or reply to a thread.
argument-hint: "[channel-url-or-thread] [message-context]"
---

Draft a Slack message for the user. The task: $ARGUMENTS

**Optional local supplement:** if `~/.agents/skill-overrides/slack-draft/instructions.md` exists, read it first — it carries the exact style-source path, voice samples, and destination overrides. Without it, use the calibration below with a user-provided style source.

## Style Calibration

Read the user's Slack writing style from memory at the configured style-source path (see supplement above; otherwise ask the user for a sample or file of their writing).

If the user specifies a formality level, adjust accordingly:

### Casual (default)
The user's natural Slack voice: casual, warm, and conversational, with normal capitalization (including sentence starts, "I", and names) and mostly grammatically complete sentences. Use contractions, short sentences, and occasional fragments or shortened phrasing when they improve readability. Casual does not mean all lowercase, deliberate typos, or dropping words at the expense of clarity. No headers; keep a linear flow. Use backticks for code identifiers, not ordinary technical terms. This is the default.

### Standard
Slightly more structured, with normal capitalization and an optional brief intro line. Still no bold headers or numbered lists. Good for cross-team threads where people don't have full context.

### Formal
For exec-facing or company-wide channels. Proper capitalization, clear paragraph breaks, may use bold for key terms (not headers). Still concise — no corporate filler.

## Process

1. **Read the thread** (if a URL is provided) using `slack_read_thread` to understand the conversation context, who's involved, and what's already been said.

2. **Read relevant context** — if the message is about code changes, PRs, or incidents, read the relevant files, PRs, or Slack threads to get the technical details right.

3. **Draft the message** using `slack_send_message_draft`. Match the style level. Key rules:
   - Never put words in the user's mouth about things you're not sure about
   - Get the technical details exactly right — wrong details are worse than vague ones
   - Match the energy of the thread (incident urgency vs casual discussion vs status update)
   - Keep it as short as possible while covering what needs to be said
   - If replying to a thread, use `thread_ts` from the parent message

4. **Tell the user** where the draft is so they can review and send.

## Common Patterns

**Incident RCA post**: State ownership, explain what happened technically, link the fix PR, confirm revert safety. No apology tour — just facts and next steps.

**Status update**: What changed, link to PR, any action needed from others.

**Code review request**: Link to PR, one line on what it does, tag the reviewer.

**Question/ask**: State what you need, provide context inline, no preamble.

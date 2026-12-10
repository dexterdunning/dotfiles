---
name: feature-verification
description: Closes feature development with scoped acceptance scenarios, seeded local data, independent review and evidence from the actual changed surface. Use when implementing a feature or preparing its completion/PR evidence, including coordinator-mode feature work.
argument-hint: "[approved feature or slice]"
---

# Feature verification

If `~/.agents/skill-overrides/feature-verification/instructions.md` exists, read it for local domain recipes. Otherwise use repository-owned verification instructions. Supplements do not override repository policy or safety requirements.

## Define proof before implementation

- Establish the approved slice, affected checkout(s), entry point and user-visible outcome. Reuse the task's settled requirements; resolve consequential ambiguities before implementation.
- Read the nearest existing domain verification recipe and seed/start workflow. Do not invent a parallel launcher, browser adapter or test framework. If a recipe is missing, derive steps from actual handlers/UI and record a narrow reusable recipe only when writing it is authorized.
- Select the smallest scenarios that prove the change: success plus the relevant failure/boundary and compatibility invariant. Each scenario specifies seed prerequisites, action, exact expected result and evidence to capture. Do not add redundant permutations or unrelated smoke checks.
- Before implementation, run the smallest authorized readiness check through the existing verification path: confirm the selected checkout/backend, account/fixture, required services/authentication and test/browser tooling can support the exact scenario action. Record the command/action, observed result and precise blockers in the existing tracker. A runnable baseline proves readiness, not the new behavior. Do not repair unrelated infrastructure, seed without permission or substitute mocks/production to pass this check. Independent implementation may proceed within approved scope while runtime verification remains explicitly blocked.

## Prepare an isolated target

- Confirm frontend origin, actual backend target, backend worktree and data store before interacting. A local frontend pointed at production does not exercise local backend changes; a health check proves liveness only.
- Use an authorized local test account and synthetic seeded data. Inspect/reuse existing seed tooling. Run it only with permission for that local environment; do not enroll companies or alter shared demo/production accounts as an implicit setup step.
- Seed the state needed for the scenarios, not just a logged-in account. Reuse stable fixture keys or the seed workflow's isolation mechanism; avoid duplicates on rerun. Record non-sensitive fixture identifiers and any required feature flags.
- Use the harness's available browser tools and read their current documentation. Do not reuse another harness's authentication, connect to the user's browser, or adopt existing tabs without permission. Request interactive login when needed; never copy session cookies or request secrets in chat.
- Start/check services through repository workflows. Coordinate resource-heavy commands sequentially and stop only processes owned by this run. Do not change infrastructure to hide a verification failure.

## Identify the exercised revision

- Identify evidence by repository, worktree and exact head SHA. For uncommitted changes, also record an immutable snapshot or content digest of the relevant diff and any relevant untracked inputs; HEAD alone does not identify dirty code. Keep sensitive snapshots local. For multi-repository changes, identify each participating checkout.
- Attach that identity to review verdicts and scenario results. A new commit or working-tree edit requires assessing the delta before reusing evidence. Rerun affected scenarios and delta-review affected correctness, security/permissions and performance boundaries; use one reviewer unless the risk warrants separate specialists. Review newly affected consumers or integration seams, not just edited lines. Recheck the full relevant scope when changed behavior cannot be isolated.
- After a rebase/restack, carry evidence forward only when comparison shows the relevant changes and dependency context are equivalent. Record that comparison and the new identity; otherwise rerun affected checks. Never silently relabel old evidence as covering a new head.
- An errored, incomplete or superseded review is not a clean verdict. Record missing coverage as blocked or not run and report a bounded recovery action; do not relaunch indefinitely or reset existing fix-round limits.

## Exercise, inspect, fix

1. Run the existing narrow contract/regression checks appropriate to the change, following repository guidance. These support, but do not replace, functional proof.
2. Exercise the actual changed surface: browser for UI, public handler/service path for backend/API, actual command for CLI. Use the same path its consumer uses; a private helper or mocked response is not end-to-end proof.
3. Compare the observable result with the expected value/state, including relevant persisted state, downstream output and failure behavior. Navigation success, no exception or a screenshot without an outcome check is insufficient.
4. Capture action and resulting state. For UI changes, inspect the real screen and save screenshots; pair backend changes with response/output evidence rather than forcing an irrelevant screenshot.
5. If it fails, distinguish product defect from environment/seed failure before editing. Fix confirmed defects within scope, rerun affected scenarios and retain the final evidence. Follow existing anti-spiral and decision-escalation rules; do not speculatively alter tests, caches or framework internals.
6. Complete the separate review and bounded fix loop below. Runtime proof and independent review are both required; neither substitutes for the other.

## Structured review and bounded fixes

- Give a separate read-only reviewer the settled requirements, relevant consumers, author model, changed files, exact revision identity and current verification evidence. Prefer a different model family within approved policy. Require a verdict naming the reviewed revision, covered areas and unverified gaps. The reviewer does not edit, delegate, run builds or independently expand the task.
- Findings identify the violated requirement/invariant, concrete trigger, consumer impact, supporting file/range or observed result, and whether the issue blocks acceptance. Use stable finding IDs; a clean verdict includes any unverified areas rather than inventing certainty.
- The coordinator triages each finding against evidence and records `accepted`, `rejected` or `needs-decision`, with a short rationale. A reviewer claim alone is not a defect. Rejected findings need counterevidence; unresolved acceptance/design decisions block the relevant work rather than justify a speculative fix.
- For accepted in-scope findings, return the specific finding IDs and required outcomes to the implementation owner. One fix round is the author fix, affected verification and targeted re-review. The initial review is not a fix round. Re-review the fixes and affected invariants, not unchanged code or an entire unrelated branch.
- Allow at most two fix rounds per task. Record the counter in the existing ledger (or live task state for a small task); a new worker, model, finding or session does not reset it. If blocking findings remain after round two, stop dispatch, mark the task blocked and present evidence, attempted fixes, remaining issue and concrete options/recommendation. Existing anti-spiral rules can require an earlier stop.
- Material fixes require affected runtime checks and review of those fixes. Findings are resolved only on evidence, not the author's assertion. No repeated whole-branch review after each trivial edit; use a final integration review only when separately reviewed slices create changed seams, and scope it to those seams.
- Completion requires integrated results, passing required scenarios and no unresolved blocking findings, with review and runtime evidence covering the integrated revision. Track implementation, review, runtime verification and CI separately; record CI as not run when it was not checked. A clean review with missing runtime proof is still not a verified feature.

## Evidence and completion

Use a compact scenario table with: scenario, expected result, actual result, status (`passed`, `failed`, `blocked` or `not run`), exercised revision identity and evidence path/link. Record the environment, backend target, non-sensitive seed identifiers, exact checks run and reviewer model/verdict with reviewed identity and coverage. Store the record in the existing authoritative tracker rather than another ledger or board. Preserve useful evidence in a stable local location rather than relying solely on disposable `/tmp` logs. Redact secrets, tokens, cookies and personal data before sharing.

- Keep artifacts in the repository's existing evidence location, or the user's established document workspace when none is prescribed. Do not commit screenshots, logs or fixtures unless the repository/user requests it.
- Include the evidence in a PR only when PR publication is authorized. Otherwise return local evidence paths and a concise report. Do not upload artifacts to a public host just to obtain links.
- Report completion only when the requested behavior is proven and blocking review findings are resolved. State missing prerequisites precisely; do not call a blocked feature complete or silently reduce its acceptance criteria.
- Clean up only temporary resources created by this run, preserving useful evidence. Do not modify unrelated data or kill shared services.

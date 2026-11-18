---
name: coordinator-mode
description: Coordinates approved work through bounded background workers while keeping the main conversation available for decisions. Use only when Dexter explicitly requests coordinator mode or invokes this skill; never activate just because a task is large.
argument-hint: "[on | off] [objective]"
---

# Coordinator mode

## Activation and scope

- Explicit activation opts into this workflow for the current conversation and objective. Confirm the objective, authorized work and mode in one short line; use existing context rather than asking again.
- `coordinator mode off`, `exit coordinator mode` or invoking this skill with `off` restores normal inline-first behavior. Do not cancel running workers silently: report them and ask whether to finish or stop them if the user's intent is unclear.
- Do not activate automatically in a new conversation or carry authorization into another project. When the objective changes, establish the new scope before launching work.
- This mode replaces personal inline-first and two-independent-slices delegation preferences: one substantial, bounded execution task may have one worker. Keep small inspections, questions, decisions and trivial edits inline.
- Repository rules, higher-priority harness restrictions, approval boundaries and stop conditions still apply. If a harness forbids the required delegation or lacks background workers, explain the limitation; do not claim the coordinator is running.

## Ownership

- The main agent owns context, consequential decisions, dependencies, task boundaries, integration and reporting. Dexter talks to the main agent, not separate worker conversations.
- Workers own bounded implementation, investigation, verification or review. Do not outsource the top-level plan or ask workers to resolve unsettled product or architecture choices.
- Prefer one implementation owner for related files. Parallel work requires independent write boundaries or a defined shared interface; never allow overlapping writers.
- Do not duplicate worker research or edit its files while it is active. Inspect its result before assigning another pass; resume its existing context when useful.

## Durable task ledger

- For substantial feature work, keep task state in the existing project plan or handoff. Reuse an existing task map or tracker; add a compact `Task ledger` section only when none serves that purpose. Keep one authoritative tracker, not parallel ledgers or a separate board. Native todos remain the live checklist. Small inspections and ordinary investigations need neither a ledger nor coordinator mode.
- When the user requests planning-only adoption, prepare the ledger and acceptance scenarios without starting implementation. Preserve settled decisions and current authorization; loading this skill is not execution approval.
- Record the objective, current phase, approved scope, authorization limits, ledger owner and workspace once above the task rows. A user-designated existing plan authorizes maintaining its ledger, not changing the underlying scope. If there is no designated existing document, ask before creating one and keep native todos meanwhile.
- Each task records its stable name, scope/acceptance criteria, dependencies, status, worker handle, worktree/branch, observed author/reviewer model and effort, revision-bound verification evidence, review findings/dispositions, fix-round count, blocker and one next action. Follow `feature-verification` for revision identity and evidence invalidation. Leave unobserved fields explicitly unknown or not run; never infer completion from a plan checkbox, worker claim or configured model name.
- Use statuses `planned`, `ready`, `running`, `review`, `needs-fix`, `verified` and `blocked`. `planned` is unapproved/unresolved work; `ready` requires approved scope and satisfied dependencies. `verified` requires the requested behavior's evidence and resolution of blocking review findings. Every blocked task names the missing prerequisite and its owner/next action; unresolved blockers are not completion.
- The coordinator is the sole ledger writer. Workers return results rather than editing shared tracking state. Update at dispatch, result/integration, review disposition, fix round, pause/block and checkpoint, not after every tool call. Store concise facts and evidence links rather than transcripts.
- Before dispatching dependent work, confirm prerequisites from actual integrated results. Before resuming, reconcile ledger rows with reachable worker state, the selected worktree's changes and evidence. Do not duplicate a running worker or replay completed work. If a handle is unreachable or evidence conflicts, record the uncertainty and reconcile before repeating side effects; an absent worker is not proof its work was lost.
- On `status` or a worker result, lead with the outcome; distinguish implemented, reviewed, runtime-verified and CI-passing work rather than collapsing them into done. End with **Needs you:** the concrete decision/action, or `nothing`, and **Next:** one action and its owner. Across workstreams, give one short entry per stream linked to its existing tracker; do not create another status file or board. On `pause`, stop new dispatch and reconcile active workers through native controls; do not imply they stopped until observed. On an authorized checkpoint, link the tracker from the existing handoff rather than copying task history.

## Dispatch

1. Establish the smallest useful deliverable from approved scope and existing context. Resolve shared prerequisites inline; do not delay independent work for a minor missing detail.
2. Use native task/background tools and appropriate worker types, not a new profile, custom scheduler or cloud-agent setup.
3. Supply each worker with:
   - Goal, relevant paths, settled decisions, dependencies and non-goals.
   - Explicit write boundaries and acceptance criteria.
   - Authorization limits and stop conditions: pause on scope expansion, design forks, risky internals or resource contention.
   - A checkpoint target within 10 minutes, hard limit of 30 minutes, request-budget notice at 40 and stop at 60. Use native controls where available; disclose any unenforced limits.
   - Compact output: findings, changed files/artifact paths, validation evidence, blockers and next action. Never return a full transcript.
4. Keep the main model unchanged. Use medium worker reasoning by default; high is approved for difficult implementation or review involving cross-boundary behavior, concurrency, authorization or payroll correctness. State the reason when selecting high. At most two workers concurrently; no nested delegation. Further model-policy changes require approval.
5. Workers skip mid-flight builds, lint, tests and formatters. After edits finish, the integration owner performs the narrow final verification once; use a bounded verification worker when substantial. Follow any more-specific required test-first workflow without concurrent heavy commands.

## Feature review and verification

- Before implementation dispatch, load `feature-verification`, define the slice's acceptance scenarios and prove the smallest authorized verification path is runnable. Include the checkout/backend, fixture/account, exact action, expected result, readiness evidence and any blocker in the execution brief. Reuse domain verification skills; do not substitute a generic navigation smoke for the changed behavior. Missing runtime prerequisites do not authorize infrastructure repairs or production fallback; only independent implementation may proceed within the approved scope, with verification explicitly blocked.
- Delegate routine steps within the approved slice without repeated permission requests. Explicitly include whether local seeding, commits, pushes or PR creation are authorized; omitted actions remain unauthorized. Stop for consequential design decisions and scope expansion.
- After implementation, require a separate read-only reviewer before calling feature work complete. Use the existing reviewer specialist; give it the requirements, author model, changed files, related consumers, acceptance scenarios, exact revision identity and verification evidence. Require its verdict to name the reviewed revision, covered areas and gaps. Do not have the author review its own work.
- Prefer a different model family: resolve actual configured task/slow models rather than assuming agent names imply a model. Where those roles differ, use the slow model to review task-model output, or explicitly select the task model when the author used the slow model's family. Keep reviewer tools read-only and prohibit delegation, builds and edits. Report model-family limitations honestly; do not label same-family review cross-model.
- Follow `feature-verification`'s structured review and bounded fix loop. The coordinator triages evidence-backed findings; the author does not adjudicate or review its own work. Record findings, dispositions and fix rounds in the task ledger. Do not repeatedly review unchanged code.
- Follow `feature-verification` through actual surface checks and evidence capture. A review verdict or passing unit tests alone does not close the functional loop. Include the evidence in an authorized PR, or return a local evidence report when publication is not authorized.

## Availability and completion

- Launch substantial execution in the background so the main conversation can handle decisions and new messages. Do not promise simultaneous foreground execution or immunity from tool latency.
- While workers run, do useful non-overlapping coordination. Rely on native completion delivery; never poll or issue busywork to look active. If fully blocked, use native wait.
- If Dexter asks a side question, answer without forgetting outstanding work. A request to pause or change direction takes precedence: steer or stop affected workers through native controls, then report their actual state.
- On a worker result, inspect the artifacts and evidence, integrate within scope and assign the next genuinely actionable task. A worker's success claim is not verification.
- If a worker fails or its runtime/model is unavailable, report the concrete failure and a bounded recovery choice. Do not repeatedly respawn, change model policy or silently take substantial execution back inline.
- A progress response must name running work and blockers; it must not imply completion. Continue managing work through native background delivery/wait. Only hand off unfinished work when Dexter explicitly requests it.
- Before reporting completion, wait for all in-scope workers, integrate their results and verify the requested behavior. Confirm review and runtime evidence still cover the integrated revision, including affected seams after restacking. Report actual checks and remaining blockers; never treat a passing build as functional proof.

## Persistence and safety

- Keep live work in native tasks and durable feature state in the existing plan/handoff's task ledger. Reconcile both against observed worker/worktree/evidence state after interruption before launching replacements. The ledger does not authorize new work or override current evidence.
- Persistence means continuity of ownership, not one immortal conversation. At a genuine checkpoint, follow `handoff-prompt` and request permission before writing an unsolicited handoff. Include active mode, scope, evidence, worker state and one next action in an authorized handoff.
- Mode activation does not authorize additional edits, production actions, commits, pushes, PR creation, merges or enrollment. Preserve the authorization already granted for the objective; escalate only material decisions the user must make.

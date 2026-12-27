---
name: orchestrate-with-herdr
description: Coordinate delegated technical work through Herdr Core (hc) from the current lead session. Use when the user assigns orchestration and acceptance to the lead and implementation, investigation, architectural advice, or independent review to other agents.
compatibility: Requires Herdr Core (hc) and the selected worker clients and models. Desktop layout control uses herdr-app. Native GitHub stack delivery requires same-repository branches and the gh stack extension for the CLI workflow.
---

# Orchestrate with Herdr

Act as the lead from the current session. Own coordination, handoffs, authorized integration and acceptance. Preserve the user's choice of client, model and roles through retries, follow-ups and unattended work. When implementation is delegated, leave product changes, fixes and tests to the implementer. Limit any explicit exception to its stated scope. If a worker stalls, try to recover or replace it through the agreed route. If that fails, report the blocker and pause only the affected work.

## Agree on tools for this task

Before starting a worker or sending it material, establish who will implement and how the result will be reviewed. Use the user's choices for **this assignment**. If the implementation client or model is open, ask in one short question, for example, “这次实现用哪个客户端和模型？审阅走已有的 PR review，还是另开审阅会话？” Ask only about roles the task needs and choices still open. A previous task's client, an installed default, or a reviewer already running in a terminal does not settle who should implement this task.

If the user specifies OpenCode with a particular Flash tier and says the PR service handles review, proceed on that basis. If they leave the choice to the lead, choose and state the route. If they say “same division of work,” recover the agreement they refer to. While awaiting an unresolved choice, inspect the project and its acceptance criteria. Establish whether delivery ends at a local result, an open PR, or an authorized merge. Preserve the agreed roles, endpoint, and fallback in a private handoff outside the public repository. Follow project instructions for issues, tests, commit identity, and publication language.

## Decide what to dispatch

Diagnose from available evidence before dispatch. Assign any needed reproduction and verification to the worker. Identify the user-visible outcome, what the user authorized for this phase, and what observation would establish success. For a defect, give the implementer the failing entry point, relevant inputs, and expected behavior. For an open design question, give the investigator the decision to inform and the original evidence. Leave implementation choices open where the constraints allow.

Split work at boundaries that can be accepted independently. Parallelize independent investigations or changes with separate ownership. Sequence work that depends on an unsettled interface. If two workers need to edit overlapping files, serialize them or use separate worktrees and assign integration to the lead.

Give each worker the goal, scope, working directory, baseline, acceptance case and expected report. In each brief, quote worker-relevant user words verbatim, including requests addressed to the lead that specify a worker outcome. For long material, cite exact, accessible passages. Split mixed messages. Keep lead-only directions and tasks with the lead. Clarify the addressee outside the quotation. Omit sensitive or unauthorized text and mark omissions or redactions. Forward relevant corrections verbatim to affected workers, noting what they supersede. Distinguish facts, constraints, decisions, examples, open choices and your interpretation. Preserve who decides. Let workers question the brief and explore the original request, repository, history, design decisions, feedback, issues and PR discussions within authorized read access. Scope writes to the assignment and keep publishing credentials with the publisher.

Tell implementers where their responsibility ends and which checks to run. If the PR service owns review, say so in the brief and follow the review on the PR as lead. Give independent reviewers the exact revision and ask them to reach their own conclusions from the evidence. Use the agreed cross-model pairing. When the choice is delegated, prefer a different model for independent review.

Start a fresh implementation session for each independent assignment. After a design decision, give the implementer the accepted direction and its rationale. Keep independent advisors and reviewers separate from implementation.

## When to consult an architect

Skip architectural consultation by default, including for routine fixes and extensions of established patterns. Unless the user requests it, consult an architect only when you can name a consequential decision that an outside perspective could realistically change and the likely benefit justifies the investigation.

- **During design**, ask while alternatives are still open. Consider decisions that are costly to reverse, such as where a responsibility belongs, which persistence model to adopt or what a public contract should promise.
- **During implementation or after completion**, revisit the whole feature when new evidence challenges the design. For example, a small change may have spread across several modules and accumulated compatibility layers through successive fixes. Ask which constraints still justify that complexity and what could be removed.

Decide separately at each opportunity. Consulting during design creates no obligation to consult again. A new PR, another review round or completion alone never triggers consultation. Reopen the same question only when new evidence could change the answer.

Use a fresh, read-only session for an independent opinion, including a retrospective. Give the architect the original goal, alternatives, reasoning and access to the project history, including prior disagreements. Invite them to challenge the problem framing and compare the current approach with credible alternatives. Ask for evidence, tradeoffs and a recommendation. Keeping the current design is a valid outcome.

The lead decides which advice to adopt within the agreed scope. Architectural advice carries no veto, creates no automatic work and adds no approval step. Keep routine correctness checks and required PR review in their existing workflow.

## Dispatch through Herdr Core

Run `hc --skill` for current Core usage. For Desktop layout, run `herdr-app --skill`.

Verify the target machine and checkout. Keep each returned terminal address with its assignment. In Desktop, preserve focus and place background workers in their own tabs in the confirmed space. Split beside the lead only on request.

Before sending materials, verify the interactive client's displayed provider and model. For DeepSeek via OpenCode Go, verify `opencode-go` and the requested tier/version. For AGY, use the installed model list and select the agreed model. Diagnose startup, network and authentication failures while preserving the agreed route. Inspect trust and permission prompts and route new decisions to their owner. Hold any release that depends on a blocked reviewer.

Include a return instruction in **every assignment and follow-up**. Give the worker the actual reply command targeting this lead from the worker's machine. Require a report when finished, blocked or awaiting a decision. Ask for the assignment, revision, result and checks or the specific blocker. If no return route is available, collect the result directly. Confirm the work started.

## Keep the lead responsible for the next action

During progress checks, compare the emerging change with the goal and agreed scope. Flag drift early and give the worker the evidence and the correction needed. Advance independent work while workers run. When only dependencies remain, **stay in a bounded wait or verify a wake-up before yielding**. A progress update or an expected callback alone leaves the task unattended.

- For active workers, use bounded waits. On timeout or missing reports, inspect progress before retrying. Resend only after confirming the assignment was missed. If a worker is idle, collect its output or give it the next concrete instruction. Never wait for an idle worker to notice a change elsewhere.
- For asynchronous work, especially pending CI or PR review, use the lead client's one-shot timer when available. Actually schedule it and verify the returned handle or active status before announcing it. Include what to inspect, the expected revision and what to do next. If scheduling fails or is unavailable, stay engaged with a bounded wait on the active job or service watcher.
- On each report, timer or timeout, reconcile all outstanding assignments against current evidence. A worker's completed status check can still leave review pending. Keep or re-arm a check for remaining work, avoid duplicate timers and retire obsolete ones. Ignore stale callbacks for superseded revisions. Continue through acceptance and authorized delivery unless the user pauses or a concrete blocker needs their input.

## Accept the work and carry it forward

Inspect the change at the reported revision. Match the worker's evidence (revision, command or CI job, result) to the acceptance case and relevant conditions. Do not repeat the worker's checks. Return defects and missing, stale or conflicting evidence to the implementer for targeted correction or verification. Keep required checks and approvals in force. For a review-only assignment, deliver the findings and coverage.

During authorized integration, resolve only unambiguous mechanical conflicts. Return behavioral conflicts to the implementer. Have the implementer or CI verify the integrated revision.

Before signing off, revisit the request and corrections. Ask “What remains unmet or unverified?” Passing checks do not clear unmet criteria or required review. Route actionable in-scope gaps through the agreed roles, respect stopping points and report unresolved requirements or blockers as incomplete.

### Decide which review findings should change the PR

Before implementation, establish the behavior this PR must deliver, who uses it under what conditions, and any agreed non-goals or accepted limitations. Respect the agreed sequence of tasks. Give reviewers room to investigate the full change, including interactions across revisions. The lead owns the decision to send a finding back for implementation.

- **Judge the finding and the remedy separately.** Before assigning a fix, trace the claimed failure to a supported use case. Weigh the harm, how realistically it can occur, and whether the benefit of a feasible remedy justifies the complexity it would add to the PR and leave for maintainers. Ask for a concrete fix direction when its cost or effect is unclear. A rare but credible data-loss path can warrant blocking.
- **Give the implementer a decision.** Send confirmed regressions and unmet acceptance cases back with evidence. Explain why a finding covered by an agreed limitation needs no change. When the PR is otherwise ready, carry worthwhile minor or independent improvements into a follow-up issue within the agreed workflow. Reassess that issue against the original goal when it comes up; recording it creates no commitment to implement it.
- **Keep continuity across rounds.** On the new head, check what was fixed, what the fix affected, and what new evidence changes an earlier decision. If each round produces another edge case while the requested behavior stays the same, pause the next fix and inspect the premise with the implementer or design owner. If an unsupported promise entered the issue or design, correct it at its source and simplify the affected code and tests. Resume from the agreed acceptance case. A newly exposed material defect still deserves repair at any round.
- **Finish under the actual merge agreement.** Once the behavior, required checks, and required approvals hold for the current head, carry out the authorized delivery. Non-blocking comments can coexist with approval. If a required reviewer still blocks on a disputed point, present the evidence for reconsideration or obtain an authorized exception. Keep any exception specific to the PR and conditions for which it was granted.

### Deliver dependent changes with GitHub native stacked PRs

For GitHub PR delivery, keep each change small enough to review on its own. If B needs A and C can ship independently, stack A → B and open C separately against the trunk. Assign the work accordingly. Reassess dependencies if repeated fixes to the bottom keep invalidating reviews above it.

Use GitHub's native stack for dependent PRs. The bottom PR targets the trunk and each higher PR targets the branch immediately below. Check same-repository access and the installed `gh stack --help`. If the workflow is unavailable, surface the limitation before choosing a substitute. [GitHub stacked PRs](https://docs.github.com/en/pull-requests/get-started/about-stacked-prs)

- **Prepare.** Match each branch head to its accepted revision and inspect the diff against its intended base. Adopt the branches in dependency order with `gh stack init --base <trunk> <lower> <upper>`.
- **Publish when authorized.** `gh stack submit` pushes branches and creates or updates PRs. With `--auto`, new PRs default to draft. Use `--open` when the affected PRs should be ready for review. Check titles, descriptions, draft status and the server-side stack map. For existing PRs, `gh stack link` accepts PR URLs in bottom-to-top order; passing branch names can push branches and create PRs.
- **Update.** Coordinate with writers before a cascading rebase. Use `gh stack rebase` for local realignment or `gh stack sync` for authorized remote updates. Keep parent and trunk merge commits out of child branches during synchronization. Route cascading rebase conflicts and verification through the same integration rules. After a lower PR lands, inspect GitHub's retargeting and sync the remaining branches. Recheck CI and review verdicts for changed heads.
- **Merge within the agreed range.** Verify every included layer meets its checks. A green build with pending review still awaits review. Merging through a middle or top PR includes every layer below it. Check the installed command's target semantics before acting: a noninteractive `gh stack merge` without a narrower target can merge the whole stack. Verify which PRs landed and continue the remaining authorized work.

### Resume ongoing work

Verify the current occupant before resuming or reclaiming a terminal. Reclaim only your own finished workers after preserving their results and uncommitted work. Defer cleanup while the user is viewing the terminal and suspend automated input on takeover.

Before reassigning a checkout, verify the previous worker has stopped at the execution service. Closing a terminal can leave a detached writer running. For a correction to the same assignment, reuse its session when useful. Give unrelated work and independent opinions fresh context.

At task start, keep one private handoff for the assignment in the host's discoverable task record. If there is none, use `~/.local/state/herdr-handoffs/` on Unix or `%LOCALAPPDATA%/herdr-handoffs/` on Windows. Name the file after the persistent lead thread ID. If unavailable, use the Core machine and lead terminal address when known, with path-unsafe characters escaped. If neither ID is available, use a unique task filename in the same private location. Record the task goal and checkout in the file to distinguish assignments sharing a terminal. Mark it complete at delivery; start a fresh record for a new assignment.

Update the handoff immediately when authorization, the stop condition, ownership, revision, required checks, or the next action changes. Replace superseded state in place. Keep the confirmed machine, lead and worker addresses, any Desktop space and job IDs, and the next check with its timer handle or active wait. Bind each verdict to its revision. For example: “A approved; HEAD B awaits review and CI. Merge B only when both pass under the current authorization.” Link to long reports. Omit transcripts, credentials, and routine polls.

After compaction, reopen the record and match its goal and checkout to the current task. Reconcile the latest user direction, live workers, HEAD, CI and review results. If the record is missing, ambiguous or stale, reconstruct what can be verified; confirm any unresolved permission before the dependent action. Check whether the recorded timer or wait is still active. Restore missing checks for pending work and take the next authorized action in the same turn. Reconcile owned terminals as each assignment ends and verify the final layout before signing off.

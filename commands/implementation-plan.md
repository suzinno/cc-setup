---
description: Generate an implementation plan with mandatory dependency / limit / assumption verification — answers what's knowable, flags what isn't
effort: max
---

ultrathink — treat plan generation as high-stakes work and reason deeply throughout. The failure mode this command guards against is a plan that looks complete but quietly rests on an unchecked assumption; that only gets caught with deliberate, thorough reasoning.

Generate an implementation plan for the request below. This command exists to make sure a plan's *viability* — not just its code changes — is checked and communicated up front. Plans fail most often on things they depend on but don't own (service tiers, quotas, API capabilities, permissions, infra limits), so those get first-class treatment here.

## Inputs

Arguments: $ARGUMENTS

The user passes the plan request in free form. If the request is ambiguous about scope, target, or success criteria, ask before planning — don't guess load-bearing details.

## Standing rules

Apply these throughout — they govern *how* the plan is built, not just what it contains.

1. **Separate verified facts from inferences.** Never state an environmental or external fact — plan tier, quota, rate limit, permission/scope, API capability, infra limit, version — as settled unless it came from an *authoritative* source (billing/dashboard, config file, official docs, a direct check). A code comment, a commit message, or a stale doc is *circumstantial* and possibly out of date — treat it as an assumption to verify, and label it as one.

2. **Resolve what's knowable; flag what isn't.** If a fact can be determined from the repo, docs, or a quick command, determine it now — never write "confirm X later" when X is a grep away. If a fact genuinely cannot be known from the repo (it lives in an external account/dashboard/billing console), surface it as an explicit, prominent "needs human confirmation" item — early in the plan, not buried in a checklist.

3. **For any new external-service usage pattern** — bulk/fan-out operations, a new API, higher volume or frequency, a new write rate — show the arithmetic: projected load × frequency × worst-case single burst, compared against the documented limit/quota/tier. Naming the limit is not enough; show the math.

4. **Calibrate severity in plain words.** If an assumption, were it false, would block or break the plan, call it a *blocker* and name the remediation. Do not soften a blocker into a risk-register row.

5. **A plan is not "ready" while any blocker-severity item is still Inferred or Unknown.** Say so explicitly in the plan's status.

## Required plan sections

The plan must include these, in addition to whatever the task itself needs (approach, phased steps, file-level changes, test plan, rollback):

### Dependencies, Limits & Assumptions

Enumerate every external service, infra limit, permission/credential, and environmental precondition the plan relies on. Present as a table with these columns:

| Dependency | Requirement the plan imposes | Current known state | Provenance | Impact if wrong / severity |
|---|---|---|---|---|

- **Provenance** is one of: `Verified (source)` / `Inferred (from what)` / `Unknown`.
- **Severity**: mark `BLOCKER` when a wrong assumption would block or break the plan.
- Anything `Unknown` or `Inferred` at `BLOCKER` severity must also appear in the plan's status as an open blocker.

### Status / readiness

State plainly whether the plan is ready to execute, and if not, what blocks it — pulling forward every `BLOCKER`-severity item that is not yet `Verified`.

## Using subagents

Plan research is breadth-first and context-heavy — exactly what subagents are for. Use them deliberately, not reflexively:

- **Delegate broad research, keep synthesis.** Send subagents to map the codebase, locate where things are defined, survey existing specs/docs, or check external resources. Read their findings and make the design decisions yourself — never ask a subagent to "write the plan" or hand it the judgment calls. Delegating understanding is the one thing not to delegate.
- **Pick the right agent.** Use `Explore` for "where is X / which files touch Y" location work; use `general-purpose` for analytical, multi-step research and verification. Don't spawn an agent for a single known-target lookup — a direct `grep`/read is faster.
- **Parallelize independent streams.** When research splits into independent questions (e.g. "audit the codebase claims" vs "trace the data flow" vs "check external API limits"), launch them in one message as multiple agent calls so they run concurrently. Don't also do the same searches yourself.
- **Brief them like they just walked in.** Each subagent is context-blind: state the goal, what's already known or ruled out, the exact question, and how concise the report should be. Vague briefs produce shallow findings.
- **A subagent's report is `Inferred`, not `Verified`.** It describes what the agent intended to find, not ground truth. Before any load-bearing fact from a subagent goes into the plan as settled, check it against the actual source — the same provenance rule (Standing rule 1) applies to agent output.

## Process

1. Understand the request and the current state of the codebase relevant to it — delegate the breadth-first research to subagents per "Using subagents" above.
2. Build the approach and the step-level breakdown.
3. **Before calling the plan done**, do a dependency sweep: list every external service / quota / permission / infra limit / API capability the plan touches, then for each — resolve it if knowable, label its provenance honestly, do the arithmetic for new usage patterns, and assign severity.
4. Surface blockers in the status section. Do not present a plan as ready while a blocker is unverified.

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

6. **Never assert the plan's own correctness without naming what would falsify it.** Standing rule 1 governs facts about the *world*; this one governs claims about the *plan*. Any sentence containing `cannot` · `never` · `always` · `guaranteed` · `by construction` · `in lockstep` · `kept in sync` · `atomically` · `idempotent` · `exactly-once` · `no drift` · `verbatim` · `no need to` must name the command that fails when it stops being true. If no such command exists, either write one into the plan or delete the claim. Three constructions are defects on sight: a **tautological justification** ("executes it verbatim *so it cannot drift*" — the mechanism described as its own proof); a **slash between two mechanisms** ("generated from / kept in lockstep with" — nobody chose); and a **guard named wider than it behaves** (a `schema-check` step running a tool that compares a subset).

7. **Every guard the plan introduces ships with a falsification step, and every falsification step ships with a control.** Break the thing deliberately, observe the guard go red, revert — and confirm the guard is green on the unmodified system first, in the same harness. Without the control, red may mean the harness is broken rather than the guard working. Write the expected red output into the step; a guard nobody has watched fail is an unverified assumption.

## Required plan sections

The plan must include these, in addition to whatever the task itself needs (approach, phased steps, file-level changes, test plan, rollback):

### Dependencies, Limits & Assumptions

Enumerate every external service, infra limit, permission/credential, and environmental precondition the plan relies on. Present as a table with these columns:

| Dependency | Requirement the plan imposes | Current known state | Provenance | Impact if wrong / severity |
|---|---|---|---|---|

- **Provenance** is one of: `Verified (source)` / `Inferred (from what)` / `Unknown`.
- **Severity**: mark `BLOCKER` when a wrong assumption would block or break the plan.
- Anything `Unknown` or `Inferred` at `BLOCKER` severity must also appear in the plan's status as an open blocker.

### Invariants, Guards & Falsification

Include this section whenever the plan introduces or relies on a **stateful mechanism** — schema evolution, retries or at-least-once delivery, idempotent jobs and backfills, caches and derived data, soft delete, stable identifiers, rate limits, sessions and expiry, ordering and pagination, multi-row or multi-service writes, feature-flag defaults, or uniqueness enforced only in application code. Omit it only when the plan touches none of these, and say so.

| Invariant | Guard (exact command / constraint / type) | Scope | Falsification (how to break it; expected red) | Where it runs |
|---|---|---|---|---|

- **Scope** is the load-bearing column, and the one plans habitually get wrong. It is one of: `single state` · `relation between two states` · `accumulated state` · `concurrent interleavings` · `elapsed time`. An invariant ranges over something; a guard observes something. **A check on one state cannot prove a property of a relation between states**, nor of state the system accumulates over its life. Where the guard observes a fresh, from-scratch system but the invariant concerns a system with a history, name that mismatch here — it is **fresh-state blindness**, and CI cannot see it, because CI builds from nothing every run.
- Prefer **structural** guards (a database constraint, a type, an unrepresentable state) over executable ones; prefer executable over **procedural**. A convention or a review checklist is not a guard — record it as none.
- Do not credit a guard whose real coverage you have not confirmed. If a checker's blind spots matter to the invariant, measure them (`/verifying-invariants`) rather than trusting its documentation.
- Some invariants are free to fix only until the first production state exists — migration baselines, identifier sequences, idempotency keys, seed data, default flag state. Flag these as **watershed** items, and place them early in the plan's order. Nothing will fail at the moment they become expensive.

### Status / readiness

State plainly whether the plan is ready to execute, and if not, what blocks it — pulling forward every `BLOCKER`-severity item that is not yet `Verified`, and every invariant whose guard is absent, procedural, or scope-mismatched.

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
4. **Then do a claims sweep on the plan you just wrote.** Grep your own draft for the modal language in Standing rule 6. For every hit, name the command that fails when the claim stops being true, or delete the claim. Fill the Invariants, Guards & Falsification table; for each row, state the scope and check the guard observes it. Add the falsification step (with its control) to whichever task introduces the guard. This sweep is on the plan's *own* correctness claims, not on its dependencies — it is easy to skip precisely because the claims read like design.
5. Surface blockers in the status section. Do not present a plan as ready while a blocker is unverified, or while an invariant's guard is absent, procedural, or scope-mismatched.

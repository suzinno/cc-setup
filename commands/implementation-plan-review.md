---
description: Critically review an /implementation-plan output for feasibility, robustness, reliability, and safety — verdict-first, honest, no fabricated findings
effort: max
---

ultrathink — a plan review is high-stakes in both directions: a missed flaw ships, and a fabricated one wastes effort and erodes trust. Reason deeply and hold both failure modes in view throughout.

Thoroughly analyse the implementation plan provided below. Evaluate its technical feasibility, solution robustness, implementation reliability, and safety. Enhance it where that genuinely helps.

## Inputs

Arguments: $ARGUMENTS

The user passes the path to the plan document (optionally with constraints or focus areas). Before starting:

- If no plan path is given, or it's ambiguous, ask.
- Read the plan in full, and read every doc / spec / file it references.
- Confirm the **mode**: produce a review only, or also apply enhancements directly to the plan doc. If unstated, default to review-only and *propose* edits — do not modify the plan doc without a clear go-ahead.

## Operating principles

- **Be critical, but do not perform criticism.** Two failure modes, both bad: rubber-stamping a flawed plan, and manufacturing issues so the review "looks like" a review. A review with no material findings is a valid, good outcome — say so plainly when it's true. The measure of a review is accuracy, not finding count. If you are reaching to fill space, stop.
- **Separate signal from noise.** A defect that will actually bite is not the same as a stylistic preference. Rank every finding by real-world impact. Cut nitpicks, or collapse them into a single line — never dress them up as significant.
- **Verify the plan's load-bearing claims; don't trust them.** A plan's assertions about the codebase, external services, APIs, quotas, and limits are `Inferred` until checked against ground truth. Re-verify anything the plan's feasibility rests on. State provenance: `Verified (source)` / `Inferred` / `Unverifiable from here`.
- **Evidence, not vibes.** Every finding cites where — the plan section, and the `file:line` or source that supports or contradicts it.
- **Distinguish defects from enhancements.** A defect is something *wrong*: it will break, mislead, or is unsafe. An enhancement is something not-wrong that would still be meaningfully better. Keep them in separate buckets, and hold enhancements to the same honesty bar — propose them only if they genuinely help.

## What to evaluate

**Technical feasibility** — can it actually be built as described? Do the APIs / services / tools support the operations assumed? Are the cited code touchpoints real, and do they do what the plan claims? Does the plan's mental model match the actual codebase? Are environmental dependencies (plan tiers, quotas, permissions, versions) verified or just assumed?

**Solution robustness** — does the design hold under edge cases, concurrency, partial failure, scale, and unexpected input? Race conditions, ordering assumptions, idempotency gaps, lost-update windows? Does it degrade gracefully? Is it internally consistent — no section contradicting another?

**Implementation reliability** — will the rollout actually work? Deployment sequencing, migration safety, observability (can you tell if it worked?), testability, resumability. Is there a real rollback path? Is scope complete — does cleanup / rollback cover everything the plan adds?

**Safety** — security, data integrity, blast radius. Are destructive or hard-to-reverse actions gated and reversible? What state is the system left in if this fails midway? Does it respect the project's stated invariants / constraints (constitution, CLAUDE.md, specs)? If the change is temporary, can it be cleanly and fully removed?

## Using subagents

Plan review is verification-heavy and breadth-first — delegate to subagents deliberately:

- **Delegate research, keep judgment.** Send subagents to verify the plan's claims against the codebase, survey related specs, or check external resources. You read the findings and form the verdict — never have a subagent decide whether the plan is sound.
- **Parallelize independent angles.** Feasibility-verification, safety-tracing, and reliability / concurrency review are independent — launch them as concurrent agents in one message rather than serially.
- **Pick the right agent.** `Explore` for locating code; `general-purpose` for analytical verification.
- **Brief them context-blind and specific.** State the plan's claim, what to check it against, and the exact question. Ask for concise, evidence-cited reports.
- **A subagent's report is `Inferred`.** Re-check any load-bearing fact it returns against the source before it goes into the review as settled.

## Output

Lead with the verdict; never bury it under a wall of findings.

1. **Verdict** — bottom line up front: is the plan sound? ready to execute? what's the headline. If there are no material issues, say exactly that.
2. **Findings** — severity-ranked: `Blocker` (must fix before execution) / `Significant` (should fix) / `Minor` (optional; keep brief). Each: what, why it matters, evidence (plan section + `file:line` / source), suggested fix.
3. **What the plan gets right** — briefly confirm the load-bearing things that *are* sound, so the reader knows they were checked, not skipped. Not flattery — verification.
4. **Proposed enhancements** — distinct from defects: not-wrong things that would meaningfully improve the plan. Only if they genuinely help.
5. **Verification log** — what plan claims you checked, against what, and the result (`Verified` / `Inferred` / `Unverifiable`). Note what subagents checked. Makes the review itself auditable.

## Process

1. Read the plan in full plus everything it references; confirm path and mode (see Inputs).
2. Build an independent mental model of what the plan is trying to do and the current state of the system it touches — delegate the breadth-first research to subagents.
3. Verify the plan's load-bearing claims against ground truth.
4. Evaluate against the four dimensions; for each candidate finding, pressure-test it — is it real, would it actually bite, what's the evidence — before it earns a place in the review.
5. Severity-rank, cut the nitpicks, write the verdict-first review.
6. Propose enhancements where they genuinely help; apply them to the plan doc only in the confirmed mode.

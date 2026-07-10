---
description: Meta-level retrospective on why a feature / integration / migration took many iterations, with reusable lessons for next time
---

Perform a meta-level retrospective on why a specific feature, integration, migration, or refactor caused many iteration cycles (design-rework, fix-retry, deploy-verify loops) — and distill reusable lessons for the next effort.

## Inputs

Arguments: $ARGUMENTS

The user may pass arguments in free form (e.g. `/iteration-retrospective auth-rewrite docs/auth/`). Parse them, then confirm the following before starting — ask for any that are missing:

1. **Subject** — the feature / integration / migration / refactor name to analyze
2. **Reference materials** (read in this order, whichever exist):
   - Initial requirements, spec, or design doc
   - Postmortem, failure-narrative, or incident doc (if one exists)
   - Final-solution / current-state doc
   - Optional: rationale doc, decision log, relevant commit range, PR discussion, issue tracker links
3. **Output path** — where to save the retrospective (suggest a sensible default next to the source docs, e.g. `<same-dir>/iteration-retrospective.md`)

If the user hasn't supplied paths, offer to discover them (e.g. glob for `*postmortem*.md`, `*design*.md`, or scan `docs/`, `specs/`, `architecture/`, or the relevant subject directory) and confirm before reading. Do not invent references that don't exist.

## Analysis task

ultrathink on identifying the reasons why the subject caused so many issues and took so many iterations to finally work.

Assuming the work was actively assisted by an AI coding assistant (e.g. Claude Code), answer two questions:

### Q1. What caused so many non-feasible solutions to be pursued?

Consider candidates like:
- Capabilities assumed from marketing-level or tutorial-level docs without verification against authoritative primitives (actual API responses, real payloads, minted artifacts, raw logs, source code of the dependency)
- No upfront issue-tracker / changelog sweep on the features or libraries being relied on
- Missing explicit "assumptions" section in the spec — load-bearing claims never listed, never ticked off
- Lack of a critical self-check step before committing to a design direction
- Weak or ambiguous initial requirements
- Lack of thorough human review of proposed solutions
- Debug-by-hypothesis instead of debug-by-observation during implementation (fixes "verified" in simplified repros that never reproduced the original failure)
- No end-to-end verification gating "done" — completion inferred rather than asserted
- **A guard that could not fail, cited as evidence.** A green check whose scope never reached the failing state — an idempotency test that ran the job once, a migration check against a database built from scratch, a cache test on a cold cache. Distinct from "no verification": the team *had* verification, trusted it, and it proved nothing. Look for **fresh-state blindness** — every test builds the system from nothing, so any defect that only appears on accumulated state stays invisible until the first environment that has a history
- **A claim that was never falsifiable.** Grep the spec, the plan, and the commit messages for `cannot` / `never` / `always` / `by construction` / `in lockstep` / `idempotent` / `no need to`. A claim with no command that fails when it stops being true was an assumption the whole effort rested on
- AI-specific failure modes: plausibility > verifiability, no default habit of searching known bugs, hypothesis-driven debugging feels productive so self-correction is delayed
- Anything else surfaced by the reference docs

For each root cause, cite concrete evidence from the reference materials (quote, section, commit hash, or PR comment).

### Q2. Tips to avoid such a difficult path on the next effort

Scope:
- Focus on the **overall approach** to finding a feasible solution faster with less friction
- NOT about low-level tech details specific to the subject being analyzed
- What to do from the very beginning, and what to do when things start to misbehave
- Organize by phase: *before writing the spec* / *while designing* / *before shipping* / *when debugging*
- Each tip should be concretely performable by a person or AI in the next project

Where a root cause was an unverified claim or a guard that could not fail, the tip must be **operational, not diagnostic**. "Verify assumptions" is not a tip. "Break the thing, run the guard, watch it go red, revert — and confirm it was green on the unmodified system first, or red may only mean the harness is broken" is. Name the command. If the subject's defect class recurs across projects, say so and point at `/verifying-invariants` rather than restating the method here.

## Output

Save to the agreed output path. Structure:

1. One-paragraph summary of what happened
2. Root causes, ordered by impact (not by how obvious they were in hindsight), each with evidence
3. Checklist-style "what to do next time," organized by phase
4. One-line takeaway

Constraints:
- Constructive and concise — readable in 2–3 minutes
- Plain Markdown, clear section headers
- Do NOT re-hash low-level fix details from the postmortem — this is meta-level
- Do NOT blame individuals; focus on process and design-decision patterns
- Be direct and honest about AI-assisted failure modes where they apply
- Prefer insight density over completeness — cut anything not load-bearing

After saving, report: file path + a 3–5 bullet summary of the top root causes found.

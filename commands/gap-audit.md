---
description: Audit the gap between what's specced and what's built — find requirements that are unmet, partially wired, or unreachable; honest, evidence-cited, and just as willing to return "no gaps" as to find them
effort: high
argument-hint: [focus-area or requirement-ids] [config=<path>] [thorough]
---

ultrathink — this audit is high-stakes in both directions, and the second direction is the one most people get wrong. Miss a real gap and a requirement ships unmet, or "done" hides a half-wired feature nobody can reach. But treat *finding* gaps as the objective and you invent them: you dress up intentional deferrals as omissions, flag deliberate scope cuts as bugs, and hand back a padded list that erodes trust and sends people to fix things that were never broken. **The goal is an accurate verdict, not a long findings list.** If the build faithfully satisfies the spec, the correct output is "no gaps — proceed," said plainly. Hold both failure modes in view the entire time.

Audit the delta between this project's **specification** (what was promised) and its **implementation** (what exists), and report only the gaps that survive verification. User arguments (optional focus area, specific requirement IDs, config path, or `thorough`): $ARGUMENTS

## 0. Load the per-repo config (or bootstrap it)

Projects differ in stack, doc layout, and what "done" is tracked against. The repo may declare its own map in **`.claude/local/gap-audit.md`**. Read it first if present.

**`.claude/local/` is local-only and gitignored** — this command is local tooling, and its per-repo config is not a repo artifact. Create the directory if it doesn't exist, ensure `.gitignore` carries a `.claude/local/` line (add it if missing; one line, don't restructure the file), and never `git add` or offer to commit anything under it. Audit *reports* are a separate matter — those follow §7 and may be committed where the project keeps such artifacts.

That config, when it exists, names: the **spec / requirements source(s)** (the coverage baseline), the **progress tracker** (a checklist, plan, or issue list that claims what's built), the **intentional-exclusions source(s)** (out-of-scope lists, open-questions docs, deferral/blocker notes), the **code roots**, and any **project invariants** (security/compliance/architectural red lines) worth checking gaps against.

- **If it exists:** use its paths and conventions verbatim; don't re-derive them.
- **If it's missing:** discover the inputs yourself (next section), run the audit, and at the end **offer to write `.claude/local/gap-audit.md`** capturing what you found so the next run is configured. Never hardcode another project's paths or requirement-ID scheme.

Always read the repo's own orientation docs first (`README`, `CLAUDE.md`/agent guide, `CONTRIBUTING`) — they carry the vocabulary, the stack, and often the out-of-scope list.

## 1. Establish the inputs (source-of-truth precedence)

Whatever the project's shape, you need four things. Find each; if one genuinely doesn't exist, say so — its absence changes what you can conclude.

1. **The requirement baseline** — the enumerable list of what the software is supposed to do. This takes many forms across projects: `FR-*/NFR-*` IDs, user stories / acceptance criteria, a PRD's feature bullets, a spec's API/DDL contract, RFC "MUST/SHOULD" clauses, or a test-plan matrix. Extract it into atomic, checkable items regardless of format.
2. **The "claimed done" tracker** — an implementation plan's checkboxes, a milestone/issue board, a CHANGELOG, or release notes. This is what Pass C reconciles against reality.
3. **The intentional-exclusion set** — out-of-scope lists, open-questions/decisions docs, "deferred"/"blocked"/"post-launch" notes, feature flags known to be off on purpose. **This is the guardrail against false positives.** Load it before you judge anything.
4. **The code** — application source, UI/templates, tests, schema/migrations, config, infra. The ground truth that overrides every claim in 1–3.

Precedence when they conflict: **code is what's true; the spec is what's promised; the tracker is what's claimed; the exclusion set is what's deliberately absent.** A gap is a promise (1) with no truth (4) that isn't excused by (3) — but audit **both directions**: *truth without a promise* (code paths, endpoints, or persisted/collected fields with no requirement behind them) is also a finding, and on a security/compliance surface often the more dangerous one. When code and spec merely *disagree*, the fix is sometimes the **spec** (doc drift), not the code — flag those for `/reconcile-scope` rather than counting them as build gaps.

## 2. Operating principles (what keeps this honest)

- **A clean audit is a real result.** "No material gaps — the build satisfies the spec; proceed" is a valid, valuable, and *common* correct outcome. Say it plainly and stop. Do not manufacture findings to justify the run. If you are reaching to fill the table, you are done — reaching is the signal, not a prompt to look harder for something to flag.
- **Every finding cites the line that proves it.** `file:line` for both the unmet promise (spec) and the missing/partial truth (code). No speculative findings, no "probably." If you can't point at the proof, it isn't a finding.
- **Check the exclusion set before reporting anything.** A "missing" feature that's on the out-of-scope list, parked in open-questions, or blocked on an external dependency is **not a gap** — it's a decision. Reporting it as a gap is the single most common way this audit goes wrong. When unsure whether something is a gap or intentional, mark it `NEEDS-CONFIRMATION` and cite the conflicting sources rather than asserting.
- **Blocked ≠ missing.** Work that can't proceed because of an unmet external dependency (infra not provisioned, a third-party contract unsigned, an upstream asset not delivered) is *blocked*, not *unbuilt*. Classify it as such; don't count it against the build.
- **Signal over volume.** A requirement silently unmet outranks a cosmetic drift ten times over. Rank ruthlessly; collapse nitpicks into a single line or cut them. The measure of this audit is accuracy, not count.
- **Adversarially verify each candidate before it makes the list.** For every surviving finding, re-read the cited line and ask: does it *actually* prove the gap, or did I misread the control flow? Is it truly unmet, or met somewhere I didn't look? Is it excluded/deferred/blocked? Drop anything that doesn't survive. Where the test suite or app is cheap to run, **run it** — a green test run or a live request is stronger evidence of DONE than reading the source.
- **Respect project invariants.** If a gap touches a stated security/compliance/architectural red line, that raises its severity — but don't invent invariant violations either; cite the invariant.

## 3. The three passes

Run all three. They catch different gap classes; the mechanical one (B) catches the kind humans miss.

### Pass A — Requirements traceability (coverage gaps)

Build a matrix: **each requirement → satisfying code → status → note.**

1. Enumerate the requirement items (§1.1). If the project uses stable IDs, extract them (e.g. `grep -noE '<ID-PATTERN>' <spec>`); if it uses prose stories/criteria, decompose them into atomic checkable claims yourself.
2. For each, locate the satisfying implementation. Many codebases cite requirement IDs in comments/tests — grep those first; otherwise trace by feature name, route, symbol, or table.
3. Classify each (§4 taxonomy).
4. **Tell:** a requirement referenced only in a *test* or only in the *plan* but with no runtime code is a suspected PARTIAL/MISSING. A requirement whose "satisfaction" is a stub, `TODO`, `alert()`, hardcoded placeholder, or always-null field is PARTIAL.
5. **Completeness guard:** confirm every section/heading of the spec produced at least one tracked item. An area you couldn't trace to code *or* to the exclusion set is **not** a clean area — say so explicitly. A "no gaps" verdict is only as trustworthy as this coverage; silent omission is how the audit fakes confidence.

Focus the deepest scrutiny on the project's **core deliverable** and its **security/compliance surface** — getting those right matters more than exhaustive coverage of peripheral features.

### Pass B — Reachability / orphan sweep (the highest-value class)

The gaps humans miss are *capability present, affordance absent*: something is built but nothing reaches it. These are mechanically detectable. The canonical example: a logout endpoint and its JS handler both exist and work, but no page has the button (`data-*` hook / element) to trigger them — fully "done" on both sides, unreachable in practice. Hunt that whole class, adapting the technique to the stack:

- **UI hooks bound in code but absent from markup** — event handlers, `data-*` attributes, element IDs/selectors the JS/controller binds, with no corresponding element in any template/page. (Orphan = the affordance to trigger built behavior doesn't exist.)
- **Endpoints / handlers / actions with no caller** — list the routes; confirm each is actually invoked from the frontend, a template form/link, a job, or a client. An uncalled endpoint is either dead or a missing wire-up.
- **Config flags / settings declared but never read** — a knob defined in config and never consumed means a requirement it was meant to control is unwired (or the knob is dead).
- **Declared-but-unproduced contracts** — enum/union variants, event types, message kinds, or states that the schema/type system declares but no producer ever emits (or that a producer emits with values the schema/consumer doesn't expect — a *vocabulary drift* that persists silently through storage into exports/outputs).
- **Dead code paths** — service/domain functions never called; template blocks never rendered; migrations for tables never written to or never read.
- **Data-shape gaps** — schema columns/fields that are never populated (always null/default) or never surfaced where a requirement says they must be (export, API response, report). Cross-check schema ↔ write path ↔ read/export path.
- **Unspecced surface (reverse sweep)** — endpoints, handlers, config knobs, or persisted/collected fields that *exist* with no requirement or exclusion behind them. Sweep code→spec, not just spec→code: on a HIPAA/security surface, undocumented data collection or a reachable un-specced action is a finding, not a convenience.

Run the mechanical sweep, then **hand-verify every hit** — a grep *hit* is a candidate, not a finding, until you confirm nothing reaches it. And treat a grep *miss* as weaker still: dynamic dispatch, reflection/DI, string-built routes, and codegen hide callers greps can't see, so a "no caller" result is a lead to trace, not a proven orphan.

### Pass C — Plan-vs-reality reconcile (over-claims)

Walk every item the tracker marks **done** and confirm it is *fully* true, not "backend-true / UI-parked" or "happy-path-true / edge-unhandled." The dangerous pattern: a checkbox reads DONE, the server half exists and is tested, but the user-facing half was never wired — the reachability gap lives *underneath* a green checkmark. Flag any "done" whose evidence is one-sided when the requirement spans both sides.

There is a second, subtler over-claim: **a requirement that is built, tested, green — and whose test cannot fail.** A guard that has never been observed to fail is an unverified assumption wearing a test's clothing, and it is worse than no test, because everyone downstream cites the green run as evidence. Two things produce it:

- **The test cannot reach the failing state.** Its assertion holds by construction, or the fixture it runs against makes the violation unrepresentable. Classic shapes: an idempotency test that runs the job once; a cache-coherence test on a cold cache; a "migration is reproducible" check against a database built from scratch every time; a soft-delete filter tested only on rows that were never deleted.
- **The checker's real coverage is narrower than its name.** A step called `schema-check`, `lint`, or `typecheck` whose tool or config silently excludes the code in question. Green on stale config is not green.

When a requirement's evidence is a passing check, ask whether that check would go **red** if the requirement were violated. Where it is cheap, prove it: break the thing, run the check, observe the failure, revert. If it stays green, classify the requirement `GUARDED-UNPROVEN` (§4) — the implementation may well be correct, but nothing in the project establishes that, and the tracker's DONE is resting on air. For a full treatment of scope mismatches and checker blind spots, hand off to `/verifying-invariants`.

## 4. Status taxonomy

Classify every requirement into exactly one:

- **DONE** — implemented, reachable, and tested where the project's own testing policy requires it.
- **PARTIAL** — satisfied on one side but not end-to-end (backend without UI, logic without wiring, happy-path without the required error/edge handling, field written but never exported).
- **GUARDED-UNPROVEN** — implemented and apparently tested, but the guard cannot fail: the test never constructs the state that would violate the requirement, or the checker's coverage doesn't include it (Pass C). Not the same as MISSING — the code may be correct — but the project has no evidence that it is, while behaving as though it does. Cite the guard and the reason it can't go red.
- **MISSING** — no satisfying implementation, and not excused by the exclusion set.
- **DEFERRED / BLOCKED** — intentionally not built (cite the out-of-scope / open-question source) or unbuildable pending an external dependency (cite the blocker). **Not a gap.**
- **NEEDS-CONFIRMATION** — genuine ambiguity about whether it's a gap or a decision; cite the conflicting sources and let the user adjudicate.

## 5. Severity ranking

Rank findings by real-world impact, project-relative:

1. **Security / privacy / compliance / data-integrity** violations — anything that leaks, corrupts, or fails a stated legal/regulatory/architectural invariant.
2. **Core-deliverable correctness** — the thing the project exists to do (its primary data path, its headline feature, its contract fidelity).
3. **User-facing correctness & reachability** — features a user can't reach or that behave wrong.
4. **Test-coverage gaps on required-to-test paths** — the control is implemented but the project's own policy-mandated assertion is missing. Rank a `GUARDED-UNPROVEN` item **above** a plainly missing test at the same surface: a missing test is a known hole, whereas a guard that cannot fail is a hole the team believes is filled and cites as proof. On a security or compliance surface, promote it to tier 1.
5. **Cosmetic / spec-text drift** — naming mismatches, doc inconsistencies with no runtime effect (keep to one line each).

## 6. Orchestration (scale to the codebase)

- **Quick (small repo / narrow focus):** run Pass B's mechanical sweeps and Pass A's enumeration inline, hand-verify hits, write the findings.
- **Thorough (large repo, or `thorough` arg):** fan out — one subagent per functional area (e.g. auth, the core data path, each major feature, security/NFRs), each running A+B+C over its slice pre-loaded with the exclusion set, then a synthesis pass that dedups, ranks, and **adversarially verifies each surviving candidate** against its cited line. This suits a `Workflow` (opt-in) or parallel `Explore` / `general-purpose` agents. **Delegate the search; keep the judgment** — you form the verdict, no subagent decides whether something is a gap. Treat every subagent finding as `Inferred` until you re-read the cited line yourself.

## 7. Output

Lead with the verdict. Never bury it under the table.

1. **Verdict** — bottom line up front. Either "**No material gaps — the build satisfies the spec; proceed**" (say this plainly when it's true *and* the coverage guard in Pass A backs it), or a one-paragraph headline: how many real gaps, the worst one, and whether anything blocks proceeding. If there's a single must-fix-before-X, name it here.

   A clean verdict is **not** available while a requirement sits at `GUARDED-UNPROVEN`. The build may well satisfy the spec; the point is that nothing in the project establishes it, and the tracker says otherwise. Report those separately from the gaps — "no gaps found; N requirements are green on guards that cannot fail" — and never let a decorative guard be the evidence behind a "proceed."
2. **Findings** — a severity-ranked table. Suggested columns:

   | # | Requirement (id/name) | Status | Evidence (file:line) | Gap / proposed fix | Effort | Intentional? (exclusion ref) |
   |---|-----------------------|--------|----------------------|--------------------|--------|------------------------------|

   Every row cites the proof. Every PARTIAL/MISSING carries a scoped fix.
3. **Verified clean** — briefly name the areas you checked and found sound (especially the core deliverable and security surface), so the reader knows they were *audited*, not skipped. This is verification, not filler — it's what makes a "no gaps" verdict credible. Where "sound" rests on a passing check rather than on code you read, say which — and say whether you watched that check fail.
4. **Deferred / blocked / out-of-scope** — the "not gaps" you considered and correctly excluded, with the source that excuses each. This proves the false-positive guardrail ran.
5. **NEEDS-CONFIRMATION** — ambiguous items with their conflicting sources, for the user to adjudicate.

By default, write the report to a file only if the project keeps such artifacts (e.g. a `specs/`/`docs/` audit folder) — name it `Gap_Audit_Findings_<YYYY-MM-DD>.md`; otherwise return it inline. If a fix should be tracked, offer to add each real PARTIAL/MISSING as an unchecked item under the appropriate section of the project's progress tracker, mirroring its existing style — but only after the user confirms.

## 8. Process

1. Load `.claude/local/gap-audit.md` if present; else discover inputs (§0–§1) and note you'll offer to bootstrap the config at the end.
2. Read the orientation docs, the requirement baseline, the tracker, and — critically — the exclusion set, before judging anything. From the orientation docs, name the **core deliverable** and the **red lines** up front — they drive the §5 severity ranking.
3. Run Pass A (traceability), Pass B (reachability sweep — the mechanical, high-value one), Pass C (over-claim reconcile); fan out to subagents if the codebase warrants (§6).
4. For every candidate, adversarially verify against its cited line: does it prove the gap, and is it not excused by exclusion/deferral/blocker? Drop what doesn't survive.
5. Severity-rank, cut nitpicks, and write the **verdict-first** report.

---
description: Critically review a pull request — multi-lens, severity-graded, contract-drift focused, verdict-first, honest, no fabricated findings
effort: max
---

ultrathink — a PR review is high-stakes in both directions: a missed defect ships to main, and a fabricated one wastes the author's time and erodes the review channel. The most common review miss is not outright bugs (CI catches many) but **contract drift** — code disagreeing with the plan it claims to implement, comments asserting something the code doesn't enforce, "verified" claims that don't actually cover the new code. Hold both failure modes in view throughout.

Review the pull request below. Produce a verdict-first, severity-graded finding set with `file:line` evidence; re-verify the load-bearing claims yourself instead of trusting them; and if there are no material issues, say so plainly.

## Inputs

Arguments: $ARGUMENTS

Parse arguments before starting. Confirm anything missing:

- **Target** — one of:
  - empty → review the current branch vs its merge-base with the repo's main/default branch
  - `<N>` (a number) → review GitHub PR #N via `gh pr view <N>` + `gh pr diff <N>`
  - `--base <ref>` → override base for the diff
  - `--re-review` → second/third-pass mode; auto-detect if there is a prior review comment by the current GitHub user on this PR
- **Diff scope** — if the branch has merged main/staging in, the diff includes those upstream changes. Identify base-merge commits (`git log --merges <base>..HEAD`) and exclude their contributions; review only what the branch itself added.
- **Mode** — `markdown-only` (default; write the findings doc and stop) or `post`. Even when `post` is requested up front, the command writes the doc first and asks for a fresh confirmation before running `gh pr comment <N> --body-file <path>`. Never post on a `changes-requested` or `blocker` verdict without explicit re-confirmation.
- **Output path** — default `specs/CRs/tmp/<id>/review-findings.md` if the repo follows that CR convention; else `review-pr-<head-sha>.md` in the repo root. Always save inside the repo root — never to `.tmp`.

If anything load-bearing is ambiguous (base, PR number, mode, prior-review presence), ask before reading code.

## Operating principles

- **Verdict-first; never bury it.** Lead with one of `approve` / `approve-with-nits` / `changes-requested` / `blocker` and a one-paragraph headline. A clean review with no material findings is a valid, good outcome — say so plainly. The measure is accuracy, not finding count.
- **Both failure modes are bad.** Missing a defect ships a bug; manufacturing one wastes the author. If you're stretching to fill space, stop. Collapse nitpicks into one line or cut them. A nit dressed up as Medium is a worse error than omitting it.
- **Evidence, not vibes.** Every finding cites `file:line` (or plan § / PR-body line). No "this feels off" without a pointer.
- **Provenance on every load-bearing claim.** Tag what you re-ran as `Verified (command)`; what you read but didn't execute as `Inferred (source)`; what you cannot tell from here as `Unverifiable`.
- **A subagent's report is `Inferred`.** Re-check any load-bearing finding a subagent returns against the actual source before it earns a place in the review as settled.
- **Read-only.** The review never edits code, never amends commits, never pushes. The only side-effects are the findings doc and (on confirmation) a `gh pr comment`.

### Contract drift is the headline class of finding

The defects that most often slip through first-pass review are not bugs in new code but disagreements between the code and the prose around it. Specifically check:

1. **Locked decisions in the plan / CR / PRD.** Grep the planning doc(s) for "lock", "must", "always", "never", "≤", "=", "Infinity", or explicit numbered locks (e.g. "§4.5"), and confirm each one is reflected in the diff. A plan section that says `staleTime: Infinity` while the code inherits a 5-min global is a High, not a Low.
2. **Claims-as-commands.** Every assertion in a code comment, PR body, commit message, or doc ("re-runnable", "X gates the build", "exported for tests", "byte-parity to baseline", "fails on drift", "idempotent", "atomically", "cannot drift", "in lockstep with") must correspond to a command that actually fails when it stops being true. If it doesn't, the claim itself is the defect — flag it. Two shapes to catch on sight: a **tautological justification**, where the mechanism's description is offered as its own proof ("executes the canonical file verbatim *so it cannot drift*"); and a claim **justifying the absence of work** ("no separate migration is needed because the baseline replays the schema"), which is the flaw reasoning about itself and concluding it is fine. Commit messages are where these hide, because nobody reviews them twice.
3. **Refactor parity at the level of the claim.** When the PR claims "renders identically to baseline" / "behaves identically to X", verify at the granularity the claim is stated — and include **DOM shape / element tree**, not just text content. A per-key string match misses keys collapsed into one (per-unit checks self-eliminate collapsed cases); replacing `<div class=space-y-4><p>×3` with one `<Content/>` + `\n\n` + `whitespace-pre-line` changes rendered spacing even when text matches byte-for-byte.
4. **Verification coverage.** If "`tsc --noEmit` green" is the green-light claim, confirm tsc actually includes the new code (`scripts/`, `tooling/`, edge functions, generated modules). Green on stale config is not green. Same for lint scope, test imports of "exported-for-tests" symbols, and prebuild/CI gates.
5. **Cross-module assumptions.** Code that depends on upstream behavior ("X re-fires when Y changes", "Z is never empty", "the upstream advances on event W") must have a unit test pinning the assumption. Without one, the test exercises a runtime-impossible state and the production code is dead.
6. **Boundary narrowing.** Values from system boundaries (free-text DB columns, webhook payloads, untyped JSON, env vars) must be narrowed before cast. `as Foo` on a string column is unsound. Nullish (`??`) vs empty-string (`||`) handling must be intentional and consistent across the call sites.
7. **Guard scope vs claim scope.** Item 2 asks whether a command exists; this asks whether it observes the right thing. An invariant ranges over something; a guard observes something. A check on a *single state* cannot prove a property of a **relation between two states** (before/after, path A vs path B), of **accumulated state** (a second run, a duplicate delivery, a database with a history), of **concurrent interleavings**, or of **elapsed time**. When a PR adds a guard whose test builds the system from scratch but whose claim concerns a system that has been running — an idempotency test that runs the job once, a migration check against an empty database, a cache-coherence test on a cold cache — the guard is decorative and the claim is unproven. Flag it at the severity the claim carries. Where cheap, prove it: break the thing, run the guard, observe it stay green.

Lenses 4–5 in "What to evaluate" are the subagent carriers for items 1–4 and 7; lens 6 carries items 5–6. The contract-drift sweep in Process step 6 is the main-thread backstop that runs *regardless of what the lens-agents surfaced*.

## What to evaluate

Run these as **parallel subagent lenses**, scoped to surfaces the diff touches. Skip a lens entirely if the diff doesn't intersect it — don't manufacture findings to justify a lens. Each lens uses the same severity scale; the main thread synthesizes.

1. **Security & hard invariants** — secrets exposure (no service-role / API keys in browser-shipped code), auth boundary, RLS / authz, HMAC verification on webhooks, audit-log writes on state changes, every hard invariant in `CLAUDE.md` that the diff intersects.
2. **Data & schema** — migrations (re-runnability claims vs reality, idempotency guards, RLS posture on new tables, intent of write policies), DB ↔ UI type adapters, queries (explicit columns, no `select *`), indexes / FK coverage, seed/migration ordering.
3. **Domain correctness** — feature logic vs spec/CR, edge cases, error paths, refactor fidelity (does the refactored surface render/behave identically where it claims to?), state-machine integrity.
4. **Plan & spec compliance** — every locked decision in the plan/CR/PRD back-checked against the diff (per "Contract drift" #1); CR-vs-PRD precedence respected; contract drift between PR body / code comments / docs and what the code actually does.
5. **Tooling, tests, CI** — does verification cover the new code (typecheck include paths, lint rules over new files, test imports for any "exported for tests" symbol)? are documented build gates wired into `prebuild` / CI? do tests exercise the contract they're named after, or a runtime-impossible adjacent state?
6. **Cross-module assumptions & boundary narrowing** — upstream behaviors depended on are pinned by tests; values from external/system boundaries are narrowed before cast; nullish vs empty-string handled intentionally.
7. **Architectural hygiene (mechanical)** — measurable structural growth that a diff-only view hides: file size, dispatcher branch count, internal positional data. Whole-file / cross-file checks against the touched set, not diff-only — the failure mode is cumulative, and a 50-line diff that pushes a file past threshold or adds the 41st branch to an existing dispatcher *is* the trigger. Always applicable when there is a diff; the lens-agent runs the shell measurements itself and walks the cross-surface sub-list below.

Independently re-run the project's static checks against the head — typecheck, lint, tests, build — and any project-specific gates (`<seed>:* --check`, migration replay, RLS sequence from the spec). Each goes in the `Verified` table with its exit code.

## Per-surface correctness checks

The lenses above are surface-agnostic discipline. These sub-lists are the specific failure modes to scan for based on what the diff actually touches — skip a sub-list entirely if the diff doesn't intersect. The lens-agent for the matching lens walks these explicitly; do not treat them as inherent agent knowledge.

### Frontend (`.tsx` / `.jsx` / `.vue` / `.svelte`, client-side state)

- **Hooks rules** — no conditional or in-loop hook calls; dep arrays complete (no missing refs, no over-narrow primitives that capture stale state); custom hooks named `use*` and obey the same rules; effects with cleanup are paired correctly.
- **State ownership** — single source of truth; derived state computed in render, not stored and synced; shared state at the lowest common ancestor or in a provider, not duplicated; no prop-mirrored-into-local-state without a deliberate sync effect.
- **Component purity** — render is side-effect free; props / refs / module-level state are not mutated during render; async work lives in `useEffect` or event handlers; ref reads during render are guarded against the render-then-mutate footgun.
- **Rendering performance** — expensive constructs (alternation regexes, large `Map`s, heavy reduces) built once at the right scope (provider `useMemo`, module scope) rather than per-render per-instance; inline `useX()` calls inside JSX prop expressions hoisted to top-of-body; list keys are stable IDs, not array indices on re-orderable lists; `useMemo` / `useCallback` justified by a real consumer, not cargo-culted.
- **Race conditions** — async effects use abort/cleanup or a stale-result guard (`if (cancelled) return`); rapid input does not race a later-arriving prior request; auth-state transitions invalidate dependent queries rather than reading stale cache.
- **Hidden mutations** — public types expose `ReadonlyMap` / `readonly` / immutable shapes where consumers shouldn't mutate; `.sort()` / `.reverse()` / `splice()` on shared arrays flagged; spread-and-replace preferred over in-place; context values are stable references across unrelated re-renders.

### Backend / edge functions (server-side TS / Python / Go, API routes, webhooks, workers)

- **API contract** — request/response shape changes are additive or versioned; existing clients survive missing/renamed fields; OpenAPI / generated types regenerated where they exist.
- **Idempotency** — endpoints retried by callers (webhooks, queue handlers, payment hooks) tolerate duplicate delivery; idempotency keys honored where the upstream sends them; replays are safe against the existing data state.
- **Transactional integrity** — multi-step writes wrapped in a transaction or compensated; partial failure leaves a consistent state; batch handlers isolate per-record so one bad row doesn't poison the rest.
- **Concurrency** — read-modify-write paths use locking / advisory locks / unique constraints; no lost-update windows; queue consumers idempotent across concurrent workers; cron jobs guarded against overlap.
- **Error propagation** — errors caught at the right layer, not silently swallowed; user-facing codes distinct from logged internals; structured logging on new failure modes; no logging of secrets / tokens / PII beyond what's safe per CLAUDE.md.
- **Observability** — new code paths emit structured logs with request/user context; audit-log writes on every state change; counters/metrics on new failure modes so a regression is visible without re-deploying.

### Infrastructure (IaC: `.tf` / `.hcl` / `.yaml`, CI / GitHub Actions, secrets manifests, Dockerfiles, deployment configs)

- **Least privilege** — new IAM bindings / role grants / service-account scopes are tight; no `*` resource or wildcard verb where a specific ARN/scope works; no secret-broadening grants.
- **Blast radius** — destructive operations (drop, delete, `force_destroy`, `prevent_destroy = false`) gated and reversible; staged rollout (canary / percentage / branch deploy) on user-facing infra; production-touching changes have a dry-run path.
- **State integrity** — IaC state matches declared (no manual-console drift introduced); renamed/moved resources use `moved`/`import` blocks not destroy-and-recreate; provider/module pins are intentional and bumped deliberately.
- **Secrets** — no secret value in plaintext in the repo; rotation path documented or wired; scoping (env, project, branch) tight; nothing migrated from a server-only secret into a browser-shipped variable (`VITE_*` / `NEXT_PUBLIC_*` / equivalent).
- **Cost / quota** — new resources or higher provisioning checked against current usage and documented tier limits; arithmetic shown for non-trivial usage shifts (rate × size × frequency vs documented quota).
- **Migration / rollout shape** — DB / schema / index changes are zero-downtime by design (or explicitly downtime-gated); rollback path is real (tested, not just theoretical); rolling / blue-green honored where the platform requires.

### Architectural hygiene (cross-surface, mechanical)

Technology-agnostic checks for cumulative architectural decay invisible to per-diff review. The lens-agent for lens 7 walks these on every diff. Each check has a measurable trigger; once triggered, the agent qualifies whether the file/dispatcher is actually accumulating unrelated concerns before assigning severity — a 1,200-line generated module, vendored library, flat constants table, long migration, or fixture file is not a god-object candidate; a switch over an enum where each case is a one-line mapping is not a sprawl candidate. The smell is *unrelated concerns piling up in one place*, not raw counts.

- **File size growth** — for each file the diff modifies, capture current line count and the diff's net delta. Suggested ladder (project-tunable in `CLAUDE.md`): **>800 lines** = Low (debt signal, mention without severity inflation); **>1500** = Medium; **>2500** *or* this diff adds **≥+200 lines net** to a single already-over-threshold file = High. One-liner command, any language: `wc -l <touched-files>` and diff stats from `git diff --numstat <base>..HEAD`. Finding format: "`path/to/file` is at N lines (was M, +Δ this diff); past the project's god-object threshold of T — concerns visible in the file: …". Do not recommend "split this file" as the fix unless the diff itself is the wrong place to do so; the finding's job is to *name the debt*, not to demand it be paid in this PR.
- **Dispatcher branch count** — for each conditional dispatcher (switch / match / case / if-elif chain / type-dispatch table / handler-map literal) inside a touched file, count branches. Suggested ladder: **>20 branches** = Low; **>40** = Medium; **>60** *or* this diff adds a branch to an already-over-threshold dispatcher = High. Detection is grep-able across languages — count occurrences of `case `, `when `, `elif `, `match` arms, or handler-map keys within a function body or registry literal. Cite the dispatcher's `file:start-end` line range and the count. The qualifying question: is each branch its own feature-specific behavior, or is the dispatcher a one-line translation (enum → string, code → message)? Only the former is a smell.
- **Internal positional data** — structured payloads passed *between modules* as positional collections accessed by numeric index, rather than as records with named fields. Boundary narrowing (lens 6) covers external-to-internal; this covers internal-to-internal. Detection in touched code, language-agnostic patterns:
  - Function returns or parameters typed as a sequence/array/tuple/list of scalars or of mixed-type values: e.g. `list[str]`, `tuple[...]`, `[]string`, `Vec<String>`, `Array`, `[]interface{}`, `any[]`, `Object[]`, untyped JSON arrays in payload contracts.
  - Followed at call sites by numeric-index access (`x[0]`, `row[3]`, `arr.0`, `cols[COL_NAME]` where `COL_NAME` is an integer constant) instead of name access (`x.field`, `row["name"]`, `cols.timestamp`).
  - Or magic-index constants colocated with the producer (e.g. `const NAME_COL = 0; const STATUS_COL = 1` followed by `row[NAME_COL]` throughout consumers).
  Severity: heterogeneous positional payloads (different fields per index) = Medium; homogeneous-but-fragile positional payloads (same-type values whose order encodes meaning) = Low. Suggested fix: a record / struct / dataclass / typed dict / interface with named fields, defined at the producer and consumed by name. Do not flag positional access on collections that are *genuinely* sequences (lists of items, arrays of homogeneous values) — only when position encodes *field identity*.

## Using subagents

- **Delegate the lens-by-lens investigation; keep synthesis and verdict.** Spawn one subagent per applicable lens. Each one reads `CLAUDE.md`, the PR scope (title, body, files-changed), the plan/CR if any, and the relevant diff slice; it reports severity-graded findings with `file:line` evidence. It does not decide the verdict.
- **Parallelize.** Launch all applicable lens-agents in a single message. Don't duplicate their searches on the main thread.
- **Brief them context-blind.** State the PR's claim, the lens scope, what to check it against, the report format, and an explicit anti-fabrication line ("a clean lens with no material findings is a valid outcome — say so plainly; do not invent issues to fill the report"). When the diff intersects a surface from "Per-surface correctness checks", paste the relevant sub-list (FE / BE / Infra) verbatim into the brief so the checklist is walked, not implied.
- **Pick the right agent.** `Explore` for read-only "where / which files" lookups; `general-purpose` for multi-step analytical lenses; `Plan` only if a finding warrants a remediation strategy.

## Output

Save to the output path (see Inputs). Structure:

1. **Verdict** — `approve` / `approve-with-nits` / `changes-requested` / `blocker`, then a one-paragraph synthesis. Lead with the headline finding count, the absence of higher-severity classes ("No Blockers — no RLS gap, no secret exposure, no hard-invariant violation, no refactor regression"), and the load-bearing things that *are* sound (security boundary, invariants, refactor fidelity where it holds). Narrow scope wins reader trust; the headline doubles as "what's right" so a separate flattery section isn't needed.
2. **Findings** — severity-ranked:
   - `Blocker` — must fix before merge (security gap, broken hard invariant, data corruption risk)
   - `High` — should fix before merge (locked-decision violation, contract claim that doesn't hold, refactor regression)
   - `Medium` — should fix before merge if cheap, else open a tracked follow-up (verification coverage gaps, drifted comments, missing tests on new tooling)
   - `Low` — optional polish; one bullet each
   - `Nit` — collapse into a single line or cut
   - Each finding: **what**, **where** (`file:line` or plan §), **why it matters**, **suggested fix**.
3. **Verified** — table of what was independently re-checked and the result. Columns: `Check | How | Result`. Mix static gates (typecheck, lint, tests, build, project-specific `<seed>:* --check` / migration replay / RLS sequence) with property-level confirmations (e.g. "all N new tables `relrowsecurity=t`", "X/X fallbacks byte-match seed", "no committed migration edited"). Terse, source-cited; this is the audit trail that makes the verdict defensible.
4. **Open questions** — judgment calls back to the author (e.g. "was this collapse deliberate?"). Don't list these as findings; the author owns the answer. Note any that gate merge.
5. **Next steps** — short checklist.

In **re-review mode**, prepend a `Re-review` header naming the prior comment URL and list each prior finding by its original ID (e.g. `H1`, `M3`) as `Closed (commit <sha>)` or `Still open`. New findings get the next sequential ID within their severity (e.g. `M4` if `M1–M3` already exist), not a `re-` prefix — matches the author's fix-commit naming convention (`fix: PR #N review fixes (M4, M5, L8)`). The verdict reflects the *current* state, not a cumulative one.

## Process

1. Resolve target / base / head / diff range / re-review status from Inputs; confirm mode and output path.
2. Read project context: `CLAUDE.md` (hard invariants and any "DON'T touch" / verification sections), `README.md` (only the sections the diff touches), the plan / CR / PRD doc(s), any prior review artifacts on disk or in `gh pr view <N> --comments`. If a doc class is absent, note its absence in the review and proceed: locked-decision sweep is a no-op without a plan; invariant check falls back to inferring from migrations / config / recent commits.
3. Independently run the project's static green-light checks against the head; capture results for the `Verified` table. If any fail, factor that into the verdict but still complete the lens investigation — a failing build doesn't excuse a shallow review.
4. Launch parallel lens-agents per "What to evaluate" — only the lenses the diff touches. Brief each with the anti-fabrication line and, for any surface the diff intersects, the relevant "Per-surface correctness checks" sub-list inlined verbatim. Lens 7 (architectural hygiene) always applies when there is a diff; brief that agent with the "Architectural hygiene (cross-surface, mechanical)" sub-list verbatim and the exact shell commands (`wc -l` on touched files, `git diff --numstat <base>..HEAD`, branch-counting greps) so the measurements are run, not estimated.
5. **Synthesis pass on the main thread.** Pressure-test each candidate finding before it earns severity: is it real, would it actually bite, what's the evidence? Re-check load-bearing facts subagents returned against the source. Drop fabricated or padded findings. Cut nits or collapse.
6. **Contract-drift sweep** — walk the six checks under "Contract drift is the headline class" against the diff explicitly, even if no lens-agent surfaced one. This is the main-thread backstop the command exists for.
7. Compose the verdict-first review and save to the output path. Report to the user: verdict, finding count by severity, output path. Stop and await direction.
8. If `post` mode and the user explicitly confirms after reading the saved doc, run `gh pr comment <N> --body-file <path>`. A `post` flag at invocation is not the confirmation — the user reading the saved doc is.

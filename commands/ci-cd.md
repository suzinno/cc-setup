---
description: Review or author a project's CI/CD pipeline from first principles — production fidelity, gate integrity, deploy ordering and rollback, OIDC identity, supply-chain pinning; proves each blocking gate can actually fail, and is honest about what CI cannot cover
effort: max
allowed-tools: Read, Glob, Grep, Bash, Write, Edit, WebFetch, AskUserQuestion
argument-hint: [target-dir] [assess-only] [no-deploy] [notes...]
---

ultrathink — a pipeline is the one piece of infrastructure everybody trusts without reading. Its failure mode is silent and inverted: not a red build that should be green, but a **green build that proves nothing**. A gate whose exit code is swallowed by a pipe, a job named for a property it only partly checks, a test suite that builds the world from scratch while production has a history. Reason about what each gate actually observes, not what its name says.

Review, repair, or author the project's continuous-integration and continuous-delivery pipeline. This is not a YAML linter. The value is in the contract below, and in Phase 4, where every blocking gate is broken on purpose and watched to fail.

## Inputs

Arguments: $ARGUMENTS

Free-form. Recognized tokens: a **target directory** (default: repo root of the cwd); `assess-only` (critique and produce a prioritized backlog, change nothing); `no-deploy` (CI only — the repo has no delivery half, or it is out of scope). Everything else is scope and notes.

If the repo has **no pipeline**, this is an *author* run: discover the stack, value-rank gates from first principles, get approval, then write the minimum that earns its keep. If a pipeline exists, this is a *review-and-repair* run: assess it against the contract and make the smallest changes that restore it. Never silently rewrite a working pipeline.

## Boundaries — what this command does not own

Stay lean; these surfaces belong elsewhere and are cheaply delegated:

- **Local git hooks** → `/git-hooks`. Hooks are a nudge; CI is the gate. If the security core is unenforced *anywhere*, that command owns installing it and proving it fires.
- **The e2e suite's own design** → `/e2e-harness`. This command owns whether its job is wired, isolated, opt-in, and uploads diagnostics — not what it asserts.
- **Reviewing a diff that happens to touch CI** → `/review-pr` or `/review-code`.
- **Whether a given guard proves its invariant** → `/verifying-invariants`. This command asks whether the *pipeline* runs the guards on representative state; that one asks whether a guard can fail at all. When a gate looks decorative, hand it over rather than re-deriving the analysis here.
- **Provisioning cloud infrastructure.** The pipeline deploys; it does not create the account.

## Per-repo config

Persist to a gitignored `.claude/local/ci-cd.md`: the discovered CI system and job inventory, which gates are blocking vs advisory and why, the deploy topology, which gates have been proven to fail (with the command that broke them), and any deliberate deviation from the contract with its reason. `.claude/local/` is local-only — ensure `.gitignore` carries it, never `git add` anything under it.

## The pipeline contract — invariants

Every one traces to a real failure. Hold all of them; when a project constraint forces a deviation, say so explicitly rather than dropping it silently.

1. **Production fidelity.** CI must construct the state production *has*, not the state that is convenient to build. Enumerate every divergence and justify it: does CI build the database the way production builds it, or from a DDL snapshot production never runs? Does it exercise the deployed artifact, or the source tree? Does it start from an empty store when production has years of accumulated rows? Each divergence is a defect class the pipeline cannot see. **A pipeline that only ever builds from scratch is blind to every defect that needs a history**, and those defects land all at once on the first environment that has one.

2. **Exit-code integrity.** A gate that cannot fail the job is not a gate. A command whose status matters must not be piped through `tail`, `grep`, `tee`, or `head` — the pipeline reports the *last* stage's status. Use `set -o pipefail` (which needs `shell: bash`), or write output to a file and capture the status separately. `continue-on-error: true` and trailing `|| true` silently demote a gate to advisory; both are legitimate only when the job is *labelled* advisory.

3. **A job's name must not promise more than it checks.** A step called `schema-check`, `typecheck`, `lint`, or `security-scan` whose tool or config excludes part of the codebase is worse than no step, because everyone downstream cites its green result as proof of the property the name promises. Confirm each checker's actual scope. Green on stale config is not green.

4. **Blocking versus advisory is declared, not implied.** State which jobs gate a merge or a deploy and which merely report. An advisory job that everyone believes is blocking is a hole nobody is looking at; a blocking job nobody can pass is a bypass waiting to be normalized.

5. **Deploy ordering is explicit, and each step's success is observed.** Migrate before shifting traffic. Poll the migration to a *terminal* state and branch on it — a fire-and-forget migration step that "succeeds" because it started is the canonical delivery bug. Roll only on success. Smoke-test after the roll, against the deployed target, not against a build artifact.

6. **Never cancel a deploy mid-flight.** A concurrency group with `cancel-in-progress: true` on a delivery workflow can kill the run between "migrated" and "rolled," leaving the schema ahead of the code with no operator aware. Deploy workflows: `cancel-in-progress: false`. PR validation workflows: `true`, and cancel freely.

7. **A rollback path exists and has been walked.** Name it. If rolling back the code leaves a migration applied, say what that costs and whether the migration was written to tolerate it (additive first, destructive later, in a separate release). "Redeploy the previous image" is not a rollback plan if the schema moved.

8. **Federated identity over long-lived credentials.** Prefer OIDC/workload-identity to a stored cloud secret. Scope the deploy identity to what it deploys. A `Contributor`-equivalent role on a whole subscription is a blast radius, not a permission.

9. **Untrusted code never meets secrets.** `pull_request_target` (and its equivalents) runs *your* workflow with *their* code and your secrets in scope — checking out the PR head under it is arbitrary code execution with the deploy key. Fork PRs get no secrets. Nothing echoes a secret; nothing writes one into an artifact or a log. Note that browser traces and debug bundles routinely capture request bodies, including credentials.

10. **Pinned supply chain.** Third-party actions pinned to a full commit SHA, not a moving tag. Toolchain versions pinned, not `latest`. Dependencies installed from the lockfile. `curl … | sh` of an unpinned installer inside CI is remote code execution with a schedule.

11. **Cache keys respect trust and content.** A cache key includes the lockfile hash; `restore-keys` must not let a fork or an untrusted branch seed the cache a trusted job consumes. Never cache credentials or a populated database that a later job asserts against.

12. **Failure is observable without re-running.** Logs, traces, screenshots, and reports upload with `if: always()` (not `success()`), to a retained artifact. A flaky deploy failure must be diagnosable from the run alone. Keep secret-bearing artifacts short-retention and access-restricted (invariant 9).

13. **Claim only the coverage you actually run.** Slices that need a provisioned target — deployed-domain smoke, cross-browser matrices, signed-URL flows — are **blocked, not done**, and are genuinely absent, never a skipped-but-counted stub. Say "blocked on `<reason>`."

## Sharp edges — the specific mistakes this exists to prevent

**The pipe that swallows the failure.** `run: pytest | tail -20` reports `tail`'s exit status. The suite fails; the job is green. The same bug hides in `cmd | grep -q PASS` and in any `$(...)` whose status is discarded. `set -e` does not save you: it is not applied inside command substitution, and a failing left side of `&&` is not an error.

**Fresh-state blindness (invariant 1).** CI provisions an empty database every run. A schema change that shipped without its migration is therefore invisible: whatever builds the schema from the canonical file backfills the omission, the drift check compares a database that already has the change, and everything is green — while a long-lived database receives nothing. Generalizes past migrations: an idempotency test that runs the job once, a cache-coherence test on a cold cache, a dedup test with no duplicates. If a defect needs a history to appear, a from-scratch pipeline cannot see it.

**`continue-on-error` as a quick unblock.** Added once to land a release, never removed. The job still renders as a check; its result no longer means anything.

**`pull_request_target` + checkout of the PR head.** The single highest-severity CI misconfiguration in the wild. It is not a hardening issue; it is a remote-code-execution issue with your deploy credentials.

**Cancelling the deploy.** A push lands while a deploy is between migrate and roll. `cancel-in-progress: true` kills it. The database is ahead of the running code, and the workflow that would have told you is the one that got cancelled.

**Cache poisoning through `restore-keys`.** A permissive prefix lets a job on an untrusted ref populate a cache that a trusted job restores and executes.

**`fail-fast: true` on a matrix.** The first failure cancels the siblings, so a report that says "1 failed" may be hiding four more. Fine for speed; not fine when the matrix *is* the coverage claim.

## Process

### Phase 1 — Discover (detect, don't ask)

Read before asking. Determine from the repo:

- **CI system and workflow inventory.** Every workflow, its trigger, its concurrency group, and — for each job — *what it actually checks*, not what it is named.
- **The gates.** Which commands run, which are blocking, whether each one's exit status can reach the job (invariant 2). Grep for `| tail`, `| grep`, `| head`, `|| true`, `continue-on-error`, and shells without `pipefail`.
- **Production fidelity.** How the app is built and run in production versus in CI. How the database schema is created in each. Whether tests exercise the built artifact. **This is the most important discovery — name every divergence explicitly.**
- **Delivery topology.** Where it deploys, in what order, whether migration precedes traffic, whether each step's terminal state is observed, whether a rollback exists.
- **Identity and secrets.** OIDC or stored credentials; the deploy principal's scope; which triggers expose secrets; whether fork PRs can reach them.
- **Supply chain.** Action pinning, toolchain pinning, lockfile installs, unpinned installers.
- **Existing local hooks** — so CI does not redundantly duplicate them, and so a security check enforced *only* locally is surfaced as unenforced.

Delegate breadth-first discovery to parallel `Explore` / `general-purpose` subagents on a large repo; keep the judgment. Treat a subagent's report as `Inferred` until you read the workflow yourself.

### Phase 2 — Value-rank from first principles (approval gate)

Do not install a checklist. Reason from *this* project's stack, threat surface, and delivery risk to the gates that earn their cost, ranked by value-to-effort. A repo with no deploy needs no deploy hardening. A repo handling regulated data needs the secret scan enforced in CI even if a local hook exists, because a hook is a nudge.

Present the ranked set — what to add, what to fix, what to remove as redundant or decorative — with the failure each one prevents, and get approval before writing. Name anything you propose to *delete*: a decorative gate is worth removing, because its presence suppresses the search for a real one.

If `assess-only`, stop here with the backlog. Build nothing.

### Phase 3 — Author or repair (least-imposing change)

Write in the detected CI system's native format, matching the repo's existing conventions. Smallest change that restores the contract: fix the swallowed exit code, split the misnamed gate or rename it, set the deploy concurrency group, pin the actions, move the migration ahead of the roll, add the `if: always()` artifact upload.

When authoring from nothing, the order that pays: a single validation workflow (lint → format → test → type/schema drift) on PRs with `cancel-in-progress: true`; then delivery, on the default branch only, with `cancel-in-progress: false`, federated identity, migrate → poll → roll → smoke, and a named rollback.

### Phase 4 — Prove empirically (proof, not assumption)

**A gate that has never been observed to fail is an unverified assumption, not a control.** For each *blocking* gate:

1. **Control.** Run it on the unmodified tree. Confirm green, and record the command and output. Without this, red may mean you broke the harness rather than that the gate works.
2. **Break the thing it guards** — minimally, one variable at a time. Introduce a lint violation, a type error, a failing assertion, a schema change with no migration, a planted test secret.
3. **Observe.** The gate must go red *and name the violation*. Run it the way CI runs it — locally, via the runner's own semantics, or on a scratch branch — never by reading the YAML and reasoning about it.
4. **Revert**, and confirm green again.

A gate that stays green in step 3 is **decorative**. Report it as a finding at the severity of the property it claims to protect, and hand the analysis to `/verifying-invariants` if the reason is a scope mismatch rather than a wiring bug.

Two rails: never plant a break against a shared or production target, and never leave a planted violation behind — verify the revert. A planted secret must be a fake, and must be removed.

Declaring this task done without having produced the red output above is forbidden.

### Phase 5 — Honest gap report

State plainly: which gates are blocking, which advisory, which proven to fail and which merely present. Which contract invariants are unmet and why. Which slices are **blocked** on a target that does not exist yet — never folded into a green count. Where CI cannot see a defect class (invariant 1), name the class and what it would take to see it.

### Phase 6 — Persist

Write `.claude/local/ci-cd.md` per the config section. Note what changed, what was proven, and what the team consciously accepted.

## Output

Lead with the verdict. Never bury it.

1. **Verdict** — is the pipeline sound? The headline: the worst finding, and whether anything blocks shipping. "The pipeline is sound" is a valid, good outcome — say it plainly when it's true.
2. **Findings**, severity-ranked. Secrets-reachable-by-untrusted-code and swallowed exit codes outrank everything. A **decorative gate** outranks a missing one: a missing gate is a known hole, a decorative gate is a hole everyone believes is filled. Each finding cites `file:line` and the failure it permits.
3. **Production-fidelity divergences** — the table of "how CI builds it" versus "how production builds it," and the defect class each divergence hides.
4. **Proof log** — every gate you broke, the control output, the red output, and the revert. Makes the review auditable.
5. **What is genuinely sound** — briefly, so the reader knows it was checked rather than skipped.
6. **Blocked / cannot-cover** — with reasons.

## Honesty guardrails

- **Never report a gate as working because you read it.** `Verified (command + output)` / `Inferred (source)` / `Unverifiable from here`.
- **Report your own broken harnesses.** If a proof attempt gave a result that turned out to be an artifact of how you ran it, say so in the proof log. Concealing it reproduces the epistemics this command exists to correct.
- **A clean pipeline is a real answer.** Do not manufacture findings to justify the run.
- **Do not confuse a green pipeline with a correct system.** That confusion is the subject of this command, not its method.

## Out of scope (YAGNI)

- Local git hooks, the e2e suite's assertions, reviewing an arbitrary diff, provisioning infrastructure — see Boundaries.
- Generic YAML style, job-name bikeshedding, or adding gates the project's risk profile does not warrant.
- Build-time optimization as an end in itself. Speed matters only once the gates mean something.

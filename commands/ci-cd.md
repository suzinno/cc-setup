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

2. **Exit-code integrity.** A gate that cannot fail the job is not a gate. Four ways a real failure gets swallowed, and only the first is widely known:

   - **The pipe.** A command whose status matters must not be piped through `tail`, `grep`, `tee`, or `head` — the shell reports the *last* stage's status. **`errexit` does not save you here**; only `pipefail` does. Verify: `bash -e -c 'false | tail -1'` exits 0; add `-o pipefail` and it exits 1.
   - **The trailing command.** Where `errexit` is *off*, a multi-command block's status is its **last command**, pipe or no pipe: `pytest > test.log 2>&1` followed by `tail -20 test.log` hands the block `tail`'s success. This is the pipe bug with no pipe in sight, and it bites wherever errexit isn't set — a plain `sh` step, a script the workflow invokes, a shell override, a local wrapper. Verify per shell rather than assuming; `bash -e` catches this one, `bash` and `sh` do not.
   - **Command substitution.** `$(...)` discards the inner status, and `errexit` fires neither inside it nor on the left of `&&` or after `|| true`.
   - **The shell you didn't choose.** Whether `pipefail` and `errexit` are set depends on which shell the step resolves to, and a runner's *implicit* default may differ from an explicit `shell:` key. The two traps above have *different* remedies, so knowing which options are actually in force is not a detail. Do not assume — read the workflow, determine the shell each step gets, and confirm the options by running a command you know fails through it.

   `continue-on-error: true` and trailing `|| true` demote a gate to advisory silently; both are legitimate only when the job is *labelled* advisory. The one construction that is safe under every shell: capture the status on the command's own line and exit with it — `pytest > test.log 2>&1; EXIT=$?; tail -20 test.log; exit $EXIT`.

3. **A job's name must not promise more than it checks.** A step called `schema-check`, `typecheck`, `lint`, or `security-scan` whose tool or config excludes part of the codebase is worse than no step, because everyone downstream cites its green result as proof of the property the name promises. Confirm each checker's actual scope. Green on stale config is not green.

   This extends through **task-runner aggregates**. When CI calls `make check`, `poe check`, `npm run verify`, or any composite that fans out to sub-tasks, enumerate the sub-tasks and confirm each one's failure propagates to the aggregate's status. An aggregate is a name, and names lie.

4. **A gate must fail differently for "the thing is broken" and "the gate could not run."** An environmental precondition failure — a database not migrated, a service not reachable, a config not generated — must name the remedy and must be distinguishable at a glance from the defect the gate exists to catch. Otherwise a broken gate is indistinguishable from a working one, and worse, an automated reader (a script, a subagent, you) will score the environmental error as a detection and conclude the gate works. A gate with an implicit precondition should either establish it or say exactly how.

5. **Blocking versus advisory is declared, not implied.** State which jobs gate a merge or a deploy and which merely report. An advisory job that everyone believes is blocking is a hole nobody is looking at; a blocking job nobody can pass is a bypass waiting to be normalized.

6. **Deploy ordering is explicit, and each step's success is observed.** Migrate before shifting traffic. Poll the migration to a *terminal* state and branch on it — a fire-and-forget migration step that "succeeds" because it started is the canonical delivery bug. Roll only on success. Smoke-test after the roll, against the deployed target, not against a build artifact.

7. **Never cancel a deploy mid-flight.** A concurrency group with `cancel-in-progress: true` on a delivery workflow can kill the run between "migrated" and "rolled," leaving the schema ahead of the code with no operator aware. Deploy workflows: `cancel-in-progress: false`. PR validation workflows: `true`, and cancel freely.

8. **A rollback path exists and has been walked.** Name it. If rolling back the code leaves a migration applied, say what that costs and whether the migration was written to tolerate it (additive first, destructive later, in a separate release). "Redeploy the previous image" is not a rollback plan if the schema moved.

9. **Federated identity over long-lived credentials.** Prefer OIDC/workload-identity to a stored cloud secret. Scope the deploy identity to what it deploys. A `Contributor`-equivalent role on a whole subscription is a blast radius, not a permission.

10. **Untrusted code never meets secrets.** `pull_request_target` (and its equivalents) runs *your* workflow with *their* code and your secrets in scope — checking out the PR head under it is arbitrary code execution with the deploy key. Fork PRs get no secrets. Nothing echoes a secret; nothing writes one into an artifact or a log. Note that browser traces and debug bundles routinely capture request bodies, including credentials.

11. **Pinned supply chain.** Third-party actions pinned to a full commit SHA, not a moving tag. Toolchain versions pinned, not `latest`. Dependencies installed from the lockfile. `curl … | sh` of an unpinned installer inside CI is remote code execution with a schedule.

12. **Cache keys respect trust and content.** A cache key includes the lockfile hash; `restore-keys` must not let a fork or an untrusted branch seed the cache a trusted job consumes. Never cache credentials or a populated database that a later job asserts against.

13. **Failure is observable without re-running.** Logs, traces, screenshots, and reports upload with `if: always()` (not `success()`), to a retained artifact. A flaky deploy failure must be diagnosable from the run alone. Keep secret-bearing artifacts short-retention and access-restricted (invariant 10).

14. **Claim only the coverage you actually run.** Slices that need a provisioned target — deployed-domain smoke, cross-browser matrices, signed-URL flows — are **blocked, not done**, and are genuinely absent, never a skipped-but-counted stub. Say "blocked on `<reason>`."

## Sharp edges — the specific mistakes this exists to prevent

**The pipe that swallows the failure.** `run: pytest | tail -20` reports `tail`'s exit status. The suite fails; the job is green. The same bug hides in `cmd | grep -q PASS` and in any `$(...)` whose status is discarded. `set -e` does not save you: it is not applied inside command substitution, and a failing left side of `&&` is not an error.

**The trailing command that swallows the failure.** Subtler, because there is no pipe to notice:

```
pytest > test.log 2>&1
tail -20 test.log        # <- with errexit OFF, the block's status is THIS
```

Everything looks careful — output captured, log tailed for the reader — and the result is green while the suite is red. Any tidy-up line at the end does it: `tail`, `cat`, `echo "done"`, an artifact copy.

Whether it bites depends entirely on `errexit`, which is why invariant 2's last bullet matters: `bash -e` aborts at the failing `pytest` and you never reach `tail`; plain `bash` and `sh` do not. So a workflow whose steps run under `-e` is protected here — and its *scripts*, its composite actions, its `sh` steps, and any local wrapper a developer or agent uses to run the same gate are not. Do not check the workflow and stop. Check whatever actually executes the command, and remember that the pipe trap survives `-e` regardless.

The construction that is safe everywhere: `pytest > test.log 2>&1; EXIT=$?; tail -20 test.log; exit $EXIT`.

**Fresh-state blindness (invariant 1).** CI provisions an empty database every run. A schema change that shipped without its migration is therefore invisible: whatever builds the schema from the canonical file backfills the omission, the drift check compares a database that already has the change, and everything is green — while a long-lived database receives nothing. Generalizes past migrations: an idempotency test that runs the job once, a cache-coherence test on a cold cache, a dedup test with no duplicates. If a defect needs a history to appear, a from-scratch pipeline cannot see it.

**`continue-on-error` as a quick unblock.** Added once to land a release, never removed. The job still renders as a check; its result no longer means anything.

**`pull_request_target` + checkout of the PR head.** The single highest-severity CI misconfiguration in the wild. It is not a hardening issue; it is a remote-code-execution issue with your deploy credentials.

**Cancelling the deploy.** A push lands while a deploy is between migrate and roll. `cancel-in-progress: true` kills it. The database is ahead of the running code, and the workflow that would have told you is the one that got cancelled.

**Cache poisoning through `restore-keys`.** A permissive prefix lets a job on an untrusted ref populate a cache that a trusted job restores and executes.

**`fail-fast: true` on a matrix.** The first failure cancels the siblings, so a report that says "1 failed" may be hiding four more. Fine for speed; not fine when the matrix *is* the coverage claim.

**The gate that fails for the wrong reason.** A checker with an unmet precondition — a database not at head, a service not up, a generated config missing — errors out, and the error is neither "green" nor the defect. Read by a human in a hurry, or by a script grepping for a success string, it becomes whichever answer the reader was expecting. This is how a drill "proves" a gate works when the gate never ran at all.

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

**An absent conventional path is not evidence of absence.** Tools relocate: `alembic.ini` can point `script_location` anywhere, `tsconfig` extends, `Makefile` includes, a workflow calls a reusable one in another repo. Before concluding a project has no migrations, no type-checking, or no deploy, read the tool's *config* for where it actually looks. A `ls` against the conventional directory is the fastest way to reach a confident wrong answer, and every later inference inherits it.

Delegate breadth-first discovery to parallel `Explore` / `general-purpose` subagents on a large repo; keep the judgment. Treat a subagent's report as `Inferred` until you read the workflow yourself.

### Phase 2 — Value-rank from first principles (approval gate)

Do not install a checklist. Reason from *this* project's stack, threat surface, and delivery risk to the gates that earn their cost, ranked by value-to-effort. A repo with no deploy needs no deploy hardening. A repo handling regulated data needs the secret scan enforced in CI even if a local hook exists, because a hook is a nudge.

Present the ranked set — what to add, what to fix, what to remove as redundant or decorative — with the failure each one prevents, and get approval before writing. Name anything you propose to *delete*: a decorative gate is worth removing, because its presence suppresses the search for a real one.

If `assess-only`, stop here with the backlog. Build nothing.

### Phase 3 — Author or repair (least-imposing change)

Write in the detected CI system's native format, matching the repo's existing conventions. Smallest change that restores the contract: fix the swallowed exit code, split the misnamed gate or rename it, set the deploy concurrency group, pin the actions, move the migration ahead of the roll, add the `if: always()` artifact upload.

When authoring from nothing, the order that pays: a single validation workflow (lint → format → test → type/schema drift) on PRs with `cancel-in-progress: true`; then delivery, on the default branch only, with `cancel-in-progress: false`, federated identity, migrate → poll → roll → smoke, and a named rollback.

**The remedy for invariant 1 is a job that starts from aged state.** Provision the dependency at the previous release — restore a snapshot, check out the last tag and migrate from it, replay a fixture with history — then run the current code against it. Where that is genuinely impractical, the alternative is a guard that compares the two construction paths directly: build the artifact the way production builds it and the way CI builds it, and diff the *result* structurally. Either way the pipeline stops being blind to the class; a from-scratch job cannot become one by adding more assertions to it.

### Phase 4 — Prove empirically (proof, not assumption)

**A gate that has never been observed to fail is an unverified assumption, not a control.** For each *blocking* gate:

0. **Check your own harness first.** The wrapper you run the drill through is subject to invariant 2. If it ends in a `tail`, a `grep`, or an `echo`, it reports *that* command's status and you will read a failing gate as green — the bug you are hunting, reproduced in the instrument hunting it. Before trusting any drill result, run a command you *know* fails through the same wrapper and confirm the wrapper reports failure. Never score a gate by grepping its output for a success string: an environmental error (invariant 4) matches neither pattern, and a naive grep will silently classify it as whichever branch it wrote first.
1. **Control.** Run it on the unmodified tree. Confirm green, and record the command and output. Without this, red may mean you broke the harness rather than that the gate works.
2. **Break the thing it guards** — minimally, one variable at a time. Introduce a lint violation, a type error, a failing assertion, a schema change with no migration, a planted test secret. Changing two things and attributing the result to one is the standard way a drill produces a confident wrong answer. Confirm the violating state actually exists before you run the gate: an edit to the wrong copy of a file, a change the tool ignores, or a cached artifact all yield a clean "the gate is decorative" that is simply false.
3. **Observe.** The gate must go red *and name the violation*. Read the failure text: a gate that goes red for an unrelated reason has told you nothing, and looks identical to one that works. Run it the way CI runs it — locally, via the runner's own semantics, or on a scratch branch — never by reading the YAML and reasoning about it.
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

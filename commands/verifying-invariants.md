---
description: Audit the guards behind a project's invariants — find claims nothing proves, guards that cannot fail, and properties whose scope the guard never observes; falsify each empirically with a control, then propose the missing guard. Mechanism-agnostic, evidence-cited, willing to return "all proven"
effort: max
allowed-tools: Read, Glob, Grep, Bash, Write, Edit, AskUserQuestion
argument-hint: [target-dir | mechanism | plan-path] [audit-only] [notes...]
---

ultrathink — this command exists to catch the defect class that survives every green check, so shallow reasoning defeats it entirely. The thing you are hunting looks exactly like correctness: a passing test, a clean gate, a confident sentence in a spec. Reason deeply, and trust nothing you have not seen fail.

A guard proves a property only if it can fail when that property is violated. A guard that has never been observed to fail is an unverified assumption wearing a test's clothing — and it is worse than no guard, because everyone downstream cites it as evidence.

This command audits the relationship between a project's **claims**, the **invariants** behind them, and the **guards** that supposedly enforce them. It is mechanism-agnostic: database migrations are one instance, not the subject.

## Inputs

Arguments: $ARGUMENTS

Interpret the arguments as some combination of:

- a **target directory** (default: the current repo),
- a **mechanism** to focus on ("the cache", "migrations", "idempotent ingest", "session expiry") — otherwise sweep the whole repo,
- a **plan or spec path**, which switches the command into *design-time* mode: the mechanism does not exist yet, so there is nothing to falsify. Assess the proposed guard's scope and blind spots, and specify the falsification drill the implementer must run,
- `audit-only` — report, propose nothing, change nothing,
- free-form notes.

If the scope is ambiguous, ask. Do not guess which subsystem the user cares about.

## Per-repo config

Persist findings and settled decisions to a gitignored `.claude/local/verifying-invariants.md`: the invariant register (claim, citation, guard, scope, verdict), which drills are safe to re-run and how, known blind spots of the project's checkers, and any invariant the team has consciously accepted as unguarded and why. On a later run, load it first and treat it as prior state to update, not as ground truth to trust — re-derive verdicts, because guards decay.

## The three questions

Every finding this command produces is an answer to one of these. Nothing else matters.

1. **Is there a claim with no guard?** The project asserts a property; no command, constraint, or type fails when it stops holding.
2. **Is there a guard that cannot fail?** A gate is green, is cited as evidence, and would stay green if the property were violated. Call these **decorative**. They are the most dangerous finding, because their existence suppresses the search for a real guard.
3. **Does the guard's scope match the invariant's scope?** This is the question nobody asks, and it is where the hard bugs live. See below.

## Scope — the discriminator

An invariant ranges over something. A guard observes something. When those differ, the guard is silently partial.

- **Single state.** "Every user row has a non-null `study_id`." A constraint on the current state proves it.
- **A relation between two states.** "Applying migration `R` always yields the same schema, whichever path you took to `R`." No check on *one* database can prove this. You must construct both states and compare them. *A check on one state cannot prove a property of a relation between states.*
- **Accumulated / aged state.** "Re-delivering an event is a no-op." A test that delivers once, on an empty store, proves nothing. The state the invariant concerns — a store that already contains the event — is exactly the state the test never builds.
- **Concurrent interleavings.** "The pairing write is atomic." A single-threaded test cannot observe the interleaving that breaks it.
- **Time.** "An expired cookie is rejected." Without clock control, the test never reaches the state in question.

**Fresh-state blindness** is the recurring failure: CI builds the system from nothing, every run, so any defect that only manifests on state the system accumulates over its life is structurally invisible. Its cost is deferred to the first production environment that *has* a history, and it lands there all at once.

## Mechanisms that carry hidden invariants

Use this to *find* candidates, not as a checklist to fill. Any mechanism whose correctness depends on state the test environment does not construct belongs here.

| Mechanism | Typical invariant | State a fresh test never builds |
|---|---|---|
| Schema evolution / migrations | each revision denotes one schema; migrating reproduces the canonical schema | a database that already has a history |
| At-least-once delivery, retries | re-delivery is a no-op | a duplicate |
| Idempotent seeders / backfills | a second run writes nothing; the job converges | the second run |
| Caches, derived data, search indexes | derived ≡ source | a stale entry after a write path that skipped invalidation |
| Soft delete / visibility filters | hidden on every read surface, preserved in the historical record | a deleted row, on *every* surface |
| Stable keys, external identifiers | a key is never reused | a retired key |
| Rate limits, quotas, lockout | the N+1st attempt is refused | an accumulated counter |
| Sessions, tokens, expiry, refresh | expired credentials are rejected | elapsed time |
| Ordering, pagination, cursors | stable ordering; no row skipped or repeated | ties, and concurrent inserts mid-scan |
| Multi-row / multi-service writes | all-or-nothing | a failure between the writes |
| Feature flags, defaults, config knobs | the knob reaches the code path | rows created before the flag existed |
| Uniqueness enforced in app code only | no duplicates | two concurrent writers |

## Process

### Phase 1 — Harvest the claims (never invent them)

Every finding must cite the sentence that made the claim. Search the rules doc (`CLAUDE.md` or equivalent), specs, plans, ADRs, code comments, docstrings, test names, task-runner definitions, CI job names, **and commit messages** — commit messages are where self-certifying reasoning hides, because nobody reviews them twice.

Grep for modal language. Each hit is an unverified claim with a citation attached:

`cannot` · `never` · `always` · `guaranteed` · `by construction` · `in lockstep` · `kept in sync` · `atomically` · `idempotent` · `exactly-once` · `at-least-once` · `safe` · `impossible` · `no drift` · `drift-clean` · `verbatim` · `single source of truth` · `so it can't` · `no need to` · `not needed because`

Three linguistic tells deserve their own attention, because each one *is* the defect:

- **A tautological justification.** "It executes the canonical file verbatim *so it cannot drift*." The mechanism's description is offered as its own proof. There is no observation that distinguishes it working from it failing.
- **A slash between two mechanisms.** "generated from / kept in lockstep with" — a slash means nobody chose, and the implementer will pick whichever is easier to write, which is rarely the coherent one. "Kept in sync with" is a wish stated as a design: ask *by what, checked when, failing how*.
- **A guard named wider than it behaves.** A task called `schema-check` that runs a tool comparing only a subset of the schema. Everyone downstream reads the name and cites the green result as proof of the property the name promises.

If a claim appears in a *commit message* justifying the absence of work ("no separate migration is needed because…"), treat it as a first-class finding. That is the flaw reasoning about itself and concluding it is fine.

### Phase 2 — Map claim → invariant → guard

For each harvested claim, state the invariant precisely enough to be falsifiable, then name what enforces it:

- **Structural** — a database constraint, a type, a compile-time impossibility. Strongest: the violating state cannot be represented.
- **Executable** — a test, a CI step, a linter. Only as strong as its scope and its blind spots.
- **Procedural** — a convention, a review checklist, a comment. This is not a guard. Record it as **absent**.
- **Absent** — nothing.

Prefer structural over executable wherever the invariant can be pushed into the data model. An invariant that cannot be represented as violated needs no test.

### Phase 3 — Determine scope, and check the guard observes it

For each invariant, classify its scope using the section above. Then ask whether the guard observes that scope. Write the mismatch down explicitly — this is usually the whole finding:

> Invariant ranges over a relation between two database states. Guard (`alembic check`) observes one database. Cannot prove the invariant. Verdict: partial.

### Phase 4 — Measure the guard's blind spots empirically

Do not read the tool's documentation and believe it. Construct deliberate violations, one at a time, and record which the guard catches and which it misses. Build a coverage table with a **control row** — the unmutated system — proving the harness reports green when nothing is wrong.

A harness with no control is worthless: "red" may mean "the harness is broken," and **"it detected everything" almost always means the harness is failing for an unrelated reason on every case.** Confounded mutations — changing two things and attributing the result to one — are the other standard error. Change one thing.

Three ways your harness will lie to you, all of which have happened:

- **The wrapper swallows the exit status.** A block's status is its last command, and a pipe reports its last stage. `run_check > log; tail log` and `run_check | grep -q PASS` both report success while the check fails. `errexit` defeats the first and not the second; `pipefail` the reverse. Before trusting any drill, run a command you *know* fails through the same wrapper and confirm the wrapper reports failure.
- **You score the output by pattern-matching.** If you decide "detected" by grepping for a failure string, an **environmental error** — the tool couldn't run at all, because a precondition was unmet — matches neither pattern and gets filed under whichever branch you wrote first. A guard that never executed will look exactly like a guard that works.
- **The mutation didn't take.** Verify the violating state actually exists before concluding the guard missed it. A drop that silently no-opped, an edit to the wrong copy of a file, a cached artifact — all produce a clean "the guard is decorative" that is simply false.

Read the guard's actual failure text, not just its exit code. A guard that goes red for an unrelated reason has told you nothing and looks identical to one that works.

### Phase 5 — The falsification drill

For each invariant with an executable guard:

0. **Prove your harness can report failure.** Run something guaranteed to fail through the exact wrapper you will use for the drill, and confirm it comes back as a failure. Skip this and every subsequent result is uninterpretable — see the three lies above.
1. **Control.** Run the guard on the unmodified system. Confirm green. Record the command and its output.
2. **Break it minimally.** Introduce the smallest change that violates the invariant and nothing else. Confirm the violating state actually exists before running the guard.
3. **Observe.** Run the same guard. It must go red, and the failure must *name* the violation. A red for any other reason is not a pass.
4. **Revert.** Restore the system, and confirm green again.

If the guard stays green at step 3, it is **decorative** and the claim it backs is unproven.

**Safety rails, non-negotiable:**

- Never run a drill against production, shared, or otherwise stateful infrastructure the user does not own. Use a scratch database, a temporary branch, a disposable container.
- Never leave a planted violation behind. Verify the revert.
- In *design-time* mode nothing exists to break: specify the drill for the implementer, with the expected red output written out, and stop there.

Declaring an invariant "proven" without having produced the red output above is forbidden. A guard that has never been observed to fail is an unverified assumption, not a working control.

### Phase 6 — Verdict per invariant

One of:

- **Proven** — guard exists, scope matches, blind spots do not intersect the invariant, drill produced red.
- **Partial** — guard exists but its scope or blind spots leave part of the invariant unproven. Name the uncovered part.
- **Decorative** — guard exists, is cited as evidence, and stayed green when the invariant was violated.
- **Absent** — no guard. Distinguish *consciously accepted* (record it, with the reason) from *nobody noticed*.

### Phase 7 — Propose the missing guard (skipped by `audit-only`)

For each verdict that is not `Proven`, propose the cheapest guard that closes the gap, in this order of preference: make the violating state unrepresentable (structural) → observe the actual scope (build both states and compare) → widen an existing guard → add a new one.

Two rules for anything you propose:

- **Ship every guard with a test that the guard fires.** Not a test that passes when the system is correct — a test that constructs deliberate drift and asserts the guard reports it. Otherwise the guard silently decays into decoration.
- **A guard's name must not promise more than it checks.** If `schema-check` compares a subset, either widen it or rename it.

Prefer one strong guard that subsumes several weak ones over a pile of partial checks. Say so when a proposed guard makes an existing one redundant.

### Phase 8 — The deploy watershed

Some invariants are free to fix only until the first production state exists, and expensive forever after: migration baselines, identifier sequences, idempotency keys, seed data, default flag state, key derivation, partition schemes.

Enumerate them. For each, state whether that watershed has been crossed. Anything on the "not yet" side is **urgent-but-cheap**, and will silently become **expensive** on first deploy — with no guard firing at the moment it changes category, because by construction there was no state for it to fail on. This is the one section where "we have time" is exactly wrong.

### Phase 9 — Persist

Write the register to `.claude/local/verifying-invariants.md`: every invariant with its citation, guard, scope, blind spots, verdict, drill command, and — where the drill is safe and cheap — the exact commands to reproduce it. Note what you changed. Note what the team consciously accepted.

## Output

Lead with the verdict. Never bury it.

1. **Verdict** — how many invariants examined; how many proven, partial, decorative, absent. If everything is proven, say exactly that and stop. "All proven" is a valid and good result.
2. **Findings**, severity-ranked. Decorative guards outrank absent ones: an absent guard is a known hole, a decorative guard is a hole everyone believes is filled. Each finding: the claim (quoted, with `file:line`), the invariant, the guard, the scope mismatch or blind spot, and **the drill output that proves it** — the actual command and the actual green-when-it-should-be-red.
3. **Coverage table** for each checker whose blind spots you measured, control row included.
4. **What is genuinely proven** — briefly, so the reader knows it was checked rather than skipped. Verification, not flattery.
5. **Proposed guards** — distinct from findings. Cheapest-first, each with the guard-fires test that keeps it honest.
6. **Deploy watershed** — invariants that are cheap now and expensive after first production state.
7. **Drill log** — every falsification attempt: command, control result, mutated result, verdict. Makes the audit itself auditable.

## Honesty guardrails (non-negotiable)

- **Never invent an invariant.** Every one traces to a sentence someone wrote. If the project never claimed it, it is not a finding — at most, a proposed enhancement, clearly labelled.
- **A guard you did not run is `Inferred`, not `Verified`.** Reading a test and believing it passes is the failure mode this command exists to correct. Tag provenance: `Verified (command + output)` / `Inferred (source)` / `Unverifiable from here`.
- **Report your own broken harnesses.** If a drill gave a result you later found to be an artifact of the harness, say so in the drill log. The correction is more instructive than the finding, and concealing it reproduces the exact epistemics under audit.
- **"All proven" is a real answer.** Do not manufacture decorative guards to justify the run. If you are reaching, stop.
- **Do not confuse a green test suite with a proven invariant.** That confusion is the subject of this command, not its method.

## Out of scope (YAGNI)

- General test-coverage improvement, mutation testing of application logic, or performance work. This command audits *guards*, not code quality.
- Rewriting the mechanisms themselves. Propose the guard; the fix to the mechanism belongs to a plan.
- Inventing invariants a project never claimed, so the report looks substantial.

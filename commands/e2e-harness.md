---
description: Scaffold or mature a black-box, env-switchable (local-managed ↔ live-deployed) end-to-end test harness — one config, credential-enforced live runs, failure diagnostics, and isolation from unit runs; stack-adaptive, honest about deploy-gated slices
effort: max
argument-hint: [target-dir] [assess-only] [managed-only] [no-a11y] [notes...]
---

ultrathink — an e2e harness is infrastructure other people trust blindly. Its failure mode is silent: a suite that looks green because it quietly tested the wrong target, or fell back to seed credentials against production, or asserted through a path that only exists locally. Those are caught by reasoning about the *contract*, not by writing more tests. Reason deeply about what makes each assertion identical on local and live before writing it.

Build (or mature) a **mature dynamic end-to-end harness** for the project. "Dynamic" means one suite that runs unchanged against a **managed local stack** or a **live deployed target**, switched by environment only. This command encodes a specific, matured pattern — not "add some browser tests." The value is in the invariants and the sharp edges below, which were learned by getting them wrong first.

## Inputs

Arguments: $ARGUMENTS

Free-form. Recognized tokens if present: a **target directory** (default: repo root of the cwd); `assess-only` (critique an existing harness and produce a prioritized backlog, build nothing); `managed-only` (skip live-env wiring — local-managed only); `no-a11y` (omit the accessibility scan). Everything else is scope/notes. If the request is ambiguous about what the product's *primary user journey* or *deliverable surface* is, resolve it by reading the code first, then ask only what the code can't answer.

## The harness contract — invariants

These are the definition of "mature." Every one traces to a real failure it prevents. Hold all of them; when a project constraint forces a deviation, say so explicitly rather than dropping the invariant silently.

1. **Black-box client — exactly one exception.** The suite talks only to the target's public HTTP/browser surface. No importing app modules, no direct DB access, from any test or helper. This is what makes "same tests, local or live" literally true. The **one** allowed exception is a `seed` module used only on managed local runs — it may import the app's real account/domain services so seeded data matches production write paths (audit rows, password hashing, policy). Nothing the suite *asserts on* may import the app.

2. **One env-driven config object.** A single config module resolves everything from environment variables with local defaults, and derives a `managed` vs `live` mode. Auto-detect the default from the base URL: a localhost target is `managed` (this run controls a seeded DB, defaults apply); anything else is `live` (points at a deployed target). Let an explicit env var override the auto-detection. Treat unset **and** empty-string as absent when reading env.

3. **Credential enforcement on live — no seed fallback, ever.** On a `live` target, a missing required credential must **raise a clear configuration error naming the unset vars**, not degrade into a login failure and never fall back to the local seed credentials. This is the single sharpest edge — see "Sharp edges" for the exact trap. Optional accounts (e.g. a first-login/forced-change account that a test consumes) stay optional and cause a **skip**, not a failure, when absent.

4. **Assert through the product's real deliverable surface — not the DB.** To verify a side effect landed (an event ingested, a record written), read it back through whatever the product actually exposes as its contract: an export endpoint, a read-back API, an admin listing. Never assert via a direct DB query — that path doesn't exist on a live target, so it breaks local/live parity and is the second-most-common way a "black-box" suite quietly stops being one. Pick the surface that is the product's genuine deliverable. If *no* public path exposes the side effect at all, that's a product observability gap worth surfacing — the least-bad answers are a non-prod-only read-back endpoint or a deliberately narrower assertion, never a DB read smuggled back in.

5. **Managed run is one command, idempotent, isolated from dev data.** A single run script brings up dependencies (containerized DB, etc.), migrates, seeds idempotently, serves the app, runs the suite, and tears down. Idempotent seed → the suite starts from a known baseline every invocation. Use a dedicated database/schema so dev data is never touched. The seed module refuses to run against a non-managed target.

6. **Failure diagnostics are not optional.** Run with trace + screenshot retained on failure, written to an output directory; CI uploads that directory as an artifact with `if: always()`. A flaky live failure must be debuggable from CI alone — the first time a live run fails without a trace, you've already lost. Gitignore the output directory.

7. **Eventual consistency gets a poll, not a sleep.** Async side effects (analytics buffers, queues, background flushes) are awaited with a `poll(predicate, timeout, interval)` helper that returns as soon as the condition holds. Never paper over async with a fixed `sleep`. Network flake against a live target is a *different* problem from eventual consistency: give the live profile a conservative rerun-on-failure while keeping managed runs strict, so a real regression still fails fast locally instead of being retried away.

8. **Isolated from the unit suite.** The e2e suite is excluded from the default test run (e.g. `testpaths`/config) and its dependencies live in an **opt-in group**, so ordinary unit/CI runs never need a browser or a live server. It is invoked explicitly. Critically, e2e-only runner flags must **not** leak into the global test config — they'll break unit runs that don't have the browser plugin installed.

9. **Concurrent-run safety on shared live targets — designed in.** Seeded identifiers (study IDs, account names, content keys) must be namespaceable per run via an env-supplied run-id suffix, so two overlapping runs against one shared database don't race on the same rows. Managed local runs re-seed each invocation so it only bites on shared/live targets — but build the seam now; retrofitting it later touches every fixture. The same discipline applies to tests that *create* data: upsert by a fixed key (or the run-id namespace) so a re-run updates rather than accumulates rows. Once identifiers are namespaced, the suite can also fan out across workers for speed — but do the namespacing first, or parallel workers will contend on the same accounts and keys.

10. **Claim only the coverage you actually run — and prove the assertions can fail.** If cross-browser is advertised, the run must install and drive those engines on demand — don't document `--browser firefox` while installing only chromium. Deploy-gated slices (real-domain cross-browser/device matrix, CDN/CSP- or signed-URL-dependent flows, anything needing a reachable public URL) are marked **blocked, not done**, and are genuinely absent from the suite until the target exists — never a skipped-but-counted stub. A green suite is not coverage either: an assertion that passes whether or not the side effect landed counts zero, and counts it invisibly. At least the primary journey's read-back must be **observed failing** when the side effect is suppressed (see Phase 3) — a test never seen red is an unverified assumption, not a control.

11. **Accessibility scan as a separate, initially non-blocking job.** If a11y is in scope, drive an automated WCAG scanner (axe/pa11y) over every served surface — unauthenticated pages, the authenticated participant/user pages, and any server-rendered admin views — as its own CI job that surfaces (and uploads) a report without gating merges at first. Frame it as necessary-not-sufficient: it complements, never replaces, manual review.

12. **Credentials and traces are secret-bearing — treat them so.** Live credentials come from CI secrets or the environment: never committed, never echoed into logs. And a browser trace/video captures request and response bodies — *including the login POST and its password*. So the diagnostics of invariant 6 are themselves sensitive: keep uploaded trace artifacts short-retention and access-restricted, and never point trace/video capture at an account that holds real PII. A diagnostics feature that leaks a credential is worse than no diagnostics.

## Sharp edges — the specific mistakes this pattern exists to prevent

**The credential-fallback trap (invariant 3).** The bug is seductive because it's how you satisfy a non-optional string field. Given a helper that returns a default only on managed runs, this line silently re-injects the seed credential on live:

```
admin_pw = env("E2E_ADMIN_PW", managed_default("seedpw")) or "seedpw"
#          on live, managed_default(...) is None, env var unset → None,
#          then `or "seedpw"` puts the LOCAL SEED PASSWORD back. Now the
#          suite logs into production with a dev password and reports a
#          confusing auth failure instead of "you forgot E2E_ADMIN_PW".
```

The fix: branch on mode. On managed, apply defaults. On live, collect the required vars, and if any are missing, raise an error listing exactly which — before any test runs.

**Asserting through the DB (invariant 4).** A direct `SELECT` in a test is faster to write and works locally, so it slips in. It makes the suite non-portable to live and quietly voids the black-box guarantee. Always route the "did it land" check through the deliverable surface.

**e2e flags in global test config (invariant 8).** Putting `--tracing`/`--browser`/`--screenshot` in the project-wide test `addopts` breaks the unit run, which doesn't have the browser plugin installed. Put them in the e2e invocation points (run script, CI e2e/a11y step) only.

**Reporting a blocked slice as done (invariant 10).** When the live target isn't provisioned yet, the deployed-domain slice is *blocked*. Say "blocked on <reason>", never fold it into a green count.

## Process

### Phase 0 — Discover (detect, don't ask)

Read the project before asking anything. Determine, from manifests and code:

- **Stack + runner + browser driver.** Language, test framework, and browser tooling — infer the idiomatic choice (Python → pytest + Playwright; Node/React → Playwright or the existing Cypress; etc.). Match what the repo already uses; don't introduce a competing tool.
- **How the app runs locally** — the dev/serve command, the port, any "serve the frontend too" flag.
- **Dependencies to bring up** — database and how (compose file?), the migrate command, whether a seed path exists.
- **Auth model** — how a real user logs in (cookie/JWT/session), whether there's a forced-password-change or first-login step, whether admin/researcher auth differs, and whether CSRF is enforced on state-changing posts (drive the *real* login UI and carry the token; resolve identity server-side).
- **The deliverable surface** for read-back assertions (export? API? admin view?). This is the most important discovery — name it explicitly.
- **Existing harness?** If an e2e/tests-e2e/cypress/playwright suite exists, this is a **mature-existing** run: assess it against the contract above and produce a prioritized, honest backlog first (just as willing to say "already sound" as to find gaps). If none exists, it's a **scaffold** run.
- **CI** — the workflow system and where an opt-in e2e/a11y job belongs.

Delegate breadth-first discovery (where auth lives, what the export/read-back surface is, how the app is served) to parallel `Explore`/`general-purpose` subagents when the repo is large; make the judgment calls yourself.

### Phase 1 — Confirm only the unknowables

Ask (via AskUserQuestion, sparingly, batched) only what the code cannot answer: which surface counts as *the* deliverable to assert through when several plausible ones exist; whether a11y and cross-browser are in scope; the live-env credential variable names/accounts if a live target is expected. Don't ask what a grep answers. If `managed-only`, skip the live questions entirely.

If `assess-only`, stop after producing the backlog — ordered by value-to-effort, each item citing the invariant it restores and the failure it prevents. Build nothing.

### Phase 2 — Build (scaffold) or mature (existing)

Realize the contract in the project's stack. Any net-new dependency (browser driver, a11y scanner, rerun/parallel plugins) belongs in the opt-in group and gets called out to the user, not added silently. The reference layout — adapt names to the ecosystem, keep the responsibilities:

- **`config`** — env resolution; `managed` vs `live` derivation; per-mode credential handling with live enforcement (invariants 2, 3); the run-id namespacing seam (invariant 9). Keep the live branch even under `managed-only` — it's cheap and keeps the switch honest; just don't wire a live CI job or document a live run you can't exercise.
- **fixtures/conftest** — target base URL wiring; browser-context args (tolerate a dev target's self-signed TLS); a cookie/token-authenticated request context for backend-side reads; skip-guards for optional accounts.
- **`helpers`** — real-UI login (incl. any forced-change path), gated-navigation that waits for the auth gate to settle, the domain interactions the flows need, `poll()` (invariant 7), and the deliverable-surface read-back + parse (invariant 4).
- **`seed`** — the only app-importing module; idempotent; refuses to run against a non-managed target (invariants 1, 5).
- **tests** — start with smoke (reachability + the server-side auth gate), then the primary user journey asserting via the deliverable surface, then admin/content flows, then (unless `no-a11y`) the accessibility scan. Keep each test env-agnostic.
- **run script** — the one-command managed run (invariant 5): deps up → migrate → seed → serve → wait-healthy → run → teardown; trap teardown on exit and interrupt so a failed run never leaks a container or a bound port, and preflight that the required tooling and the port are free; install the browser engine(s) the run requests on demand (invariant 10); pass the diagnostics flags (invariant 6).
- **CI** — an opt-in e2e/a11y job: install the opt-in deps + browser, serve a seeded target, run, and upload the diagnostics/report artifact with `if: always()`. Keep it out of the required unit gate; make a11y non-blocking at first (invariants 8, 11).
- **gitignore** the diagnostics output dir; **README** documenting the managed one-command run, the live-env run with its required credentials, and where failure traces land.

When maturing an existing harness, make the smallest changes that restore the invariants — don't rewrite a sound suite; fix the credential fallback, add the diagnostics, route assertions through the deliverable surface, isolate from the unit run, as needed.

### Phase 3 — Verify what you built

- Lint + format the changed files; syntax-check the run script.
- Confirm the suite **collects** cleanly (imports intact) after the opt-in deps are installed.
- Exercise the credential-enforcement path directly: managed uses defaults; live-with-no-creds raises naming the missing vars; live-with-creds uses them with no seed leak; live-partial names only the missing one.
- Run the managed suite end-to-end if the environment allows (Docker etc. available); if it can't run here, say so plainly and give the exact command — never report an unrun suite as passing.
- **Prove the deliverable-surface assertion can fail (negative control).** Verifying the credential guard fires establishes that the *harness* is wired; it says nothing about whether the *tests* would catch a regression. A suite whose central assertion passes no matter what is the exact silent failure this command exists to prevent. So break the thing on purpose and watch the suite go red: suppress the side effect the primary journey asserts on (stub the write, point the read-back at an empty namespace, or seed a state the assertion should reject), run the suite, confirm it **fails and names the missing side effect**, then revert and confirm green again. Do this at least for the primary user journey's read-back through the deliverable surface (invariant 4).

  The green run afterwards is not optional — it is the **control**. Without it, red may mean you broke the harness rather than that the assertion works, and a drill that cannot tell those apart proves nothing. Never plant the break against a live target: managed runs only, and verify the revert.

  An assertion that stays green while the side effect is suppressed is a defect in the suite, not a curiosity. Fix it before reporting the harness as built.
- Report honestly: what's implemented and verified, what's deferred as backlog (with reasons), and any slice that's blocked on a target that doesn't exist yet. A suite whose assertions were never observed to fail is reported as **unverified**, not as passing.

## Output

A working harness (or, for `assess-only`, a prioritized backlog) plus a short written summary: the deliverable surface chosen and why, the managed and live run commands, what's verified vs deferred vs blocked. When you generate the harness's own docs, follow the repo's doc conventions and write prose one paragraph per line (no hard-wrapping) with clear titles rather than positional references. If the work belongs on a branch and the user wants it committed, branch first and open a PR; otherwise leave it staged for review.

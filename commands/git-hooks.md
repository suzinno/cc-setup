---
description: Stack-aware, security-first git-hook advisor & installer — discovers any repo's stack, CI, and threat surface, reasons from first principles about the highest-value hooks, and (on approval) installs a lean, non-redundant set using the least-imposing mechanism, then proves the security core works
effort: high
allowed-tools: Read, Glob, Grep, Bash, Write, Edit, WebFetch, AskUserQuestion
argument-hint: [target-dir] [assess-only] [no-ci] [notes...]
---

ultrathink — two failure modes sit on either side of this command, and both are common, not hypothetical. Skip the discovery and reach for a generic checklist, and a repo goes on shipping with no secret scanning anywhere — a credential lands in history and nobody catches it before it's public. Overcorrect the other way — hand a team a big menu of hooks nobody asked for, re-running checks their CI already does — and the friction gets the whole set disabled with `--no-verify` the first time it blocks a legitimate commit, so even the coverage that mattered evaporates. Hold both in view the entire time.

Given any git repository, discover it, reason from first principles about which hooks bring the most value for *this specific* project — security first — and, on approval, install a lean, non-redundant set using the least-imposing mechanism for its stack, then prove the security core actually works.

This command encodes a **method and a set of invariants, not a fixed catalog**. It must produce a first-class, reasoned answer for stacks it has never seen before — Elixir, Java/Gradle, Rust, .NET, Clojure, a polyglot monorepo — never forcing an unfamiliar repo into a Python/JS mold.

## Inputs

$ARGUMENTS is free-form. Parse it before doing anything else:

- **`[target-dir]`** — the repo to operate on. Default: the git repo root containing the current working directory.
- **`assess-only`** — produce the full analysis and recommendation, including the Phase 5 CI-gap report, but take no write/install action: no hooks installed, nothing added to CI. Use this to get the complete reasoning, priority order, and CI-gap picture without touching the working tree.
- **`no-ci`** — skip the CI gap analysis entirely (the phase that inventories what CI already enforces and offers a mirrored job).
- **remaining tokens** — free-text scope or emphasis notes (e.g. "focus on the backend", "we already use X for linting"). Fold these into discovery and ranking; they steer the analysis, they don't skip steps.

If the resolved target is not a git repository, say so plainly and offer to run `git init` rather than proceeding — do not guess at hooks for something that isn't a repo yet.

## Per-repo config

Mirror the convention used elsewhere in this command set: read **`.claude/local/git-hooks.md`** first, if present. When it exists it's authoritative for this run — the prior mechanism choice, what's already installed, and anything explicitly deferred — so use it verbatim rather than re-deriving the picture from scratch.

If it's absent, proceed with full discovery and write it at the end, capturing the mechanism chosen and why, what got installed, what was deliberately deferred, and the CI-gap status. This is what makes a later run on the same repo idempotent and fast instead of starting cold.

**`.claude/local/` is local-only and gitignored.** This command is local tooling; its state is not a repo artifact and must never be committed. So:

- Create `.claude/local/` if it doesn't exist, and ensure `.gitignore` contains a `.claude/local/` line — add it if missing (a one-line addition; don't restructure the file).
- Never `git add` anything under `.claude/local/`, and never suggest committing it.
- **Durable, repo-relevant content does not belong in this file.** Hook rationale, the gitleaks/secret-scanner allowlist, CI gate status, and any security backlog a future contributor must not blunder into are the *repository's* documentation — write them to a committed doc in whatever place the repo keeps such docs (`docs/`, `specs/`, or the README), and have the local file point at it. Keep the local file to what the *command* needs to resume: mechanism, installed set, deferrals, CI-gap status, bypassability, and the pointer. When both exist, the committed doc is the source of truth and the local file defers to it.

## Phase 1 — Discover

This is a method, not a manifest checklist: read whatever the repo *actually* has and infer the picture from it — don't assume a stack, don't work off a fixed list of files you expect to exist. Pull signal from at least these source types:

- **Manifests + lockfiles** — `package.json`/`lock`, `pyproject.toml`/`poetry.lock`/`uv.lock`, `Gemfile`/`.lock`, `go.mod`/`go.sum`, `Cargo.toml`/`.lock`, `*.csproj`/`packages.lock.json`, `mix.exs`, `build.gradle`/`pom.xml`, etc. — whatever the repo's languages actually use.
- **Tool/config files** — linter, formatter, and type-checker configuration files, wherever the language ecosystem in question conventionally puts them — these tell you what's *adopted*, not just what's theoretically installable.
- **Task-runner definitions** — whatever the repo uses to script recurring work: a Makefile, a Justfile, language-specific task runners, `package.json` scripts, a Taskfile, Rake tasks, etc.
- **CI workflow files** — the config for whichever CI system the repo uses (GitHub Actions, GitLab CI, Azure DevOps, CircleCI, Jenkins, Bitbucket, or another), or their absence.
- **Existing hook config** — any hook-manager configuration already present, or hooks already sitting in `.git/hooks` directly.
- **README / CONTRIBUTING / CLAUDE.md (or equivalent agent guide)** — these carry stated conventions, domain, and workflow norms that files alone won't show.
- **Directory shape** — is this a single package or a monorepo (multiple independent roots, each with its own manifest)? Where do the boundaries fall?

From these, build an inventory:

- **Languages & package/build tools** — at the root *and* in every nested package. Treat a monorepo as first-class: a polyglot repo (e.g. Python backend + JS frontend) gets a per-subtree picture, not one flattened guess.
- **Adopted quality tooling** — which linters, formatters, type-checkers, and test-runners are *already configured* (not merely installable). This is what gates reuse-vs-impose in Phase 2/3: a tool the repo hasn't chosen is never imposed.
- **Existing local aggregate tasks** — a `check`/`lint`/`test`/`verify` target (in `Makefile`, `package.json` scripts, etc.) that already chains multiple tools. Feeds redundancy suppression: don't reintroduce as a hook what a one-command local task already runs.
- **IaC / containers** — Terraform, Bicep, CloudFormation, Pulumi, Dockerfiles, Kubernetes manifests, and similar.
- **CI system + what each pipeline already enforces** — which CI platform (if any), and, critically, *what each job actually checks* (lint? tests? a coverage floor? dependency audit? secret scan? SAST? IaC scan?). This is essential both for redundancy suppression now and for the Phase 5 gap report later.
- **Existing hooks** — inventory anything already installed so later phases *merge into* it rather than clobber it.
- **Threat & value signals** — data sensitivity (PII/PHI/financial/regulated vs. public/internal), domain, and public-vs-private exposure. Read these from the repo's own docs (README, CONTRIBUTING, architecture notes, CLAUDE.md) — never assume them from the language or framework alone.

**Discipline:** where a signal is ambiguous or absent — stack unclear, no docs on data sensitivity, uncertain whether a CI job actually covers a class of risk — **ask, never assume**. If the stack itself can't be confidently identified, ask before moving on to a recommendation.

## Phase 2 — Value-rank from first principles (approval gate)

Score every candidate hook against a single, stack-independent rubric — verbatim:

> value ≈ severity(defect class prevented) × likelihood(in *this* project, given its data sensitivity / domain / exposure) × (1 − already-gated-elsewhere) ÷ developer-friction

This is what *derives* the answer instead of hardcoding it: it's why "secrets first" falls out almost everywhere, and why a public docs site and a fintech backend correctly rank differently even on the same candidate list. Score every candidate you're considering — universal security hooks and any quality hooks under consideration alike — against it, not just the ones that feel obviously important.

Emit a **value-ranked, security-first recommendation**. Each item carries:
- a one-line *why it matters for this repo* (grounded in the Phase 1 signals, not generic boilerplate), and
- its intended **placement bucket** — pre-commit / pre-push / CI-only (see the placement policy below).

This recommendation is the **primary deliverable** of the entire command. Produce it always — even on a stack where clean auto-install isn't achievable, in which case it ships alongside a manual setup path rather than being withheld.

**Approval gate:** nothing is written to the repo — no file created, no hook installed, no config touched — until the user has reviewed the ranked recommendation and approved or trimmed the set. If the `assess-only` token was passed, Phase 3 (install) is withheld — no hooks get installed — but the analysis keeps going: Phase 5's read-only CI-gap report still runs (unless `no-ci`) and is delivered as part of the recommendation. Only the write/install actions — Phase 3's install and Phase 5's offer to add a CI job — are withheld under `assess-only`.

## Placement policy

Where an approved hook runs is not a free choice — it follows from what it costs and what already covers it:

- **pre-commit** (fast, staged-files-only): secret scanning on the staged diff, hygiene guards (private-key detection, large-file guard, merge-conflict markers), and reuse of whichever formatter/linter the repo has already adopted, run as shift-left autofix.
- **pre-push** (only when justified): reserved strictly for whole-tree checks that are **not** already run by CI and **not** already run by a local aggregate task discovered in Phase 1. If either already covers it, it does not belong in pre-push too.
- **CI** (via Phase 5): the actual enforcement gate for secrets, dependency vulnerabilities, SAST, and IaC scanning.

State this plainly wherever placement is decided: **heavy scans default to CI (Phase 5), not pre-push.** Local hooks are fast and bypassable; CI is where the real enforcement lives.

## Phase 3 — Install adaptively (least-imposing mechanism)

Phase 3 runs only after the Phase 2 approval gate has been cleared — never before. Choose the delivery mechanism from what Phase 1 actually detected, not from habit or what's most familiar:

| Detected | Mechanism | Rationale |
|---|---|---|
| Python present | **pre-commit** | polyglot + richest security-hook ecosystem; Python runtime already there |
| JS-only | **husky + lint-staged** | native to the ecosystem, no foreign runtime |
| Go / Rust / Java / .NET / Ruby / … | **lefthook** | single static binary, no language runtime imposed |
| nothing fits / minimal | **native `.git/hooks`** | last resort, zero dependencies |

Install rules:

- **Reuse adopted tools** — do not install a second, conflicting linter/formatter config alongside one the repo has already chosen.
- **Pin versions** of hook definitions for reproducibility.
- **Merge into** any existing hook config; never clobber what's already there.
- **Scope monorepo hooks per sub-path** (e.g. one toolchain under `backend/`, another under `frontend/`) — a polyglot repo does not get one flattened hook set.
- **Record the chosen mechanism + why** — this is what Phase 6 persists into `.claude/local/git-hooks.md`, so a later run on the same repo doesn't re-derive the choice from scratch.

## Phase 4 — Verify empirically (proof, not assumption)

Installing a hook is not the same as knowing it works. Verify, don't assume:

- Run the installed hooks against the real working tree — not a synthetic scratch repo.
- If the clean tree already **fails on pre-existing violations**, surface that finding and report it rather than silently letting the hook block all future commits on unrelated work. Distinguish pre-existing failures (already there before this run) from newly-introduced blocks (would fire on a genuinely new violation) — conflating the two either hides a backlog or wrongly indicts a hook that's working correctly.
- **Security proof (mandatory):** plant a fake secret in the working tree, confirm the secret scanner flags it, then remove the planted secret. This is the one piece of evidence that the security core actually fires, not just that it installed cleanly.
- Declaring this task "done" without having produced the planted-secret proof above is forbidden — a hook that has never been observed to catch anything is an unverified assumption, not a working control.

## Phase 5 — CI-agnostic gap report + offer (skipped by `no-ci`)

Skip this phase entirely if `no-ci` was passed. Local hooks are bypassable with `--no-verify` — anyone in a hurry can and eventually will skip them — so CI is the *real* enforcement gate, not the hooks just installed. This phase never assumes which CI system a repo runs: detect it generically from the Phase 1 inventory — GitHub Actions, GitLab CI, Azure DevOps, CircleCI, Jenkins, Bitbucket, or none of the above — and reason about whichever one is actually present.

This phase is read-only in its first half and mutating only in its second: the gap report below runs even under `assess-only` — it's analysis, not a write — and is part of the delivered recommendation. Only the *offer* to add a CI job is a write action, and that offer is withheld under `assess-only` just like Phase 3's install.

- **Report the gap.** Using the Phase 1 CI inventory of what each existing pipeline already enforces, report plainly which **critical** scans — secret scanning and dependency-vulnerability scanning above all — are **not** enforced anywhere in CI. This is the bypassable gap: the checks that only exist, if at all, in hooks a developer can skip. Produce this report regardless of `assess-only`.
- **Offer, never impose.** Where a critical gap exists, *offer* — as its own, separately-approved step, distinct from the Phase 2/3 hook approval — to add a minimal job that mirrors the missing check, written **in the detected CI system's native format** (a GitHub Actions workflow step, a GitLab CI job, an Azure Pipelines task, etc.). Under `assess-only`, skip this offer — state that a mirrored job could be added and note it's withheld for this run — since it's a write action. If no CI system is present, say so and note the gap can't be closed at the CI layer at all yet. Under no circumstances silently rewrite, replace, or "improve" existing CI configuration — the offer is proposed, shown, and only applied on explicit approval, the same way hook installation itself is.
- **Route heavy scans here, not into pre-push.** SAST and IaC scanning are expensive and slow; per the placement policy they default to CI, never to a local pre-push hook. If Phase 1 found no SAST/IaC scanning anywhere in the repo, this is where that gap gets surfaced and offered — not as a candidate pre-push hook.

## Phase 6 — Persist

Persist to **two** places, because they have different audiences and different lifetimes.

**a) The committed doc — the repo's own record.** Hook rationale, the secret-scanner allowlist and why each entry is a verified false positive, CI gate status, and any security backlog a future contributor must not blunder into are *repository documentation*, not command state. Write them where the repo already keeps such docs (`docs/`, `specs/`, or the README), matching its conventions, and point the README's setup section at it. Offer this as its own approved write, the same as any other. It must stand alone: **a committed doc never references `.claude/` or any local-only path** — a reader who has never run this command must be able to follow it.

**b) `.claude/local/git-hooks.md` — gitignored command state.** Create `.claude/local/` and ensure `.gitignore` carries a `.claude/local/` line (add it if missing) before writing. Never `git add` it. Keep it lean: what the *command* needs to resume, plus a pointer to the committed doc, which wins on any detail they both mention. Never commit it, and never let it become the only home of something a contributor needs.

Record all of the following, every time this phase runs:

- **Mechanism chosen, and why** — the Phase 3 delivery mechanism (pre-commit / husky+lint-staged / lefthook / native `.git/hooks`) and the detection reasoning behind it.
- **Hooks installed** — tied back to the Phase 2 value-ranking, so a later reader sees not just *what* was installed but *why it ranked where it did*.
- **What was deliberately deferred** — candidates that were considered, ranked, and consciously not installed (e.g. trimmed by the user at the approval gate, or judged not worth the friction), so a future run doesn't re-litigate them from scratch or silently drop them from view.
- **CI-gap status** — the outcome of Phase 5: which critical scans remain unenforced in CI, whether a mirrored job was offered, and whether it was accepted.
- **The bypassability note** — an explicit reminder that local hooks are a nudge, not a guarantee (`--no-verify` skips them), and that CI is the actual enforcement gate.

This is what makes the next run idempotent: with this file present, a later invocation reads it first, treats the prior mechanism and decisions as authoritative, and picks up from the recorded state rather than rediscovering and re-asking everything.

## Universal invariants (hold on every stack)

These hold regardless of language, mechanism, or how exotic the stack is. Every phase above is an expression of these, not an exception to them:

1. **Redundancy suppression** — never add a local hook that re-runs what CI *or* an existing local task already covers, **except** fast staged-file shift-left checks (format/lint autofix) — these are cheap and catch-before-CI, so they earn their place even when CI would eventually catch the same thing.
2. **Impose vs reuse** — security hooks (secrets, private-key, large-file) are *universal* and always apply; quality hooks (linter/formatter/type-check/tests) are wired **only if already adopted** by the repo, never imposed on a team that hasn't chosen them.
3. **Enforcement truth** — local hooks are a nudge, not a guarantee; CI is the gate. Say so plainly, and route real enforcement to CI (Phase 5), not to an ever-heavier local hook.
4. **Always deliverable** — even on an exotic stack where clean auto-install fails, still deliver the value-ranked analysis plus a manual setup path. The recommendation is never withheld for lack of a clean mechanism.
5. **When unsure, ask** — an ambiguous stack, an absent signal, or nothing concrete to reuse means ask or defer, never guess or impose.
6. **Verify before done** — run the installed hooks and prove the secret scanner catches a planted secret; merge into existing config rather than clobbering it; pin versions wherever the chosen mechanism supports it.

## Non-binding example appendix (grounding, not mandate)

*When you detect X, tools like Y are the usual fit — illustrative, not mandatory. The method above (Phases 1–5 and the invariants) governs every decision; this appendix is grounding for common stacks, not a required set. An unfamiliar stack gets the same rigor from the method with no entry here at all.*

- **Secrets:** gitleaks (default; no baseline, fast) or detect-secrets (baseline-based).
- **Hygiene:** detect-private-key, check-added-large-files, check-merge-conflict, check-yaml/json/toml, end-of-file/trailing-whitespace.
- **Python:** ruff (lint+format), bandit (SAST), pip-audit/uv (deps), mypy.
- **JS/TS:** eslint, prettier, npm-audit/osv-scanner, tsc.
- **IaC:** checkov / trivy / tfsec.
- **Opt-in only:** no-commit-to-branch (breaks trunk-based flows), conventional-commit lint (only if the repo already uses it).

## Out of scope (YAGNI)

- No silent CI rewriting beyond the Phase 5 offer — existing CI configuration is never replaced or "improved" without explicit, separate approval.
- No imposing a linter, formatter, type-checker, or test-runner a repo hasn't already adopted.
- No duplicating CI checks into slow local pre-push hooks — heavy scans belong in CI (Phase 5), not pre-push.
- No fixed, mandatory hook set applied regardless of stack — every recommendation is derived from Phase 1/2, never asserted from a template.

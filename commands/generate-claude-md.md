---
description: Generate a CLAUDE.md for the current repo using a discovery-first, pointer-doc convention
---

Generate a `CLAUDE.md` for the project in the current working directory. This file is the AI pair's entry point into the repo: it should orient a new contributor (human or AI) in under a minute and route them to authoritative sources for everything else. Do **not** duplicate content that already lives elsewhere — link to it.

Optional arguments: $ARGUMENTS

If arguments are provided, interpret them as hints (e.g. a specific focus area, "minimal", "revise existing", a path to an output location other than `./CLAUDE.md`). Otherwise proceed with the defaults below.

## Step 1 — Discover the project before writing

Before drafting anything, investigate the repo:

- Read the root `README.md` (if any), top-level config files (package manifests, build configs, lockfiles, Dockerfiles, CI configs), and any existing `docs/`, `specs/`, `architecture/`, or `.notes/` directories.
- Look at the directory tree and entry points to infer the runtime, language(s), frameworks, deployment target, and primary domain.
- Check `git log` for recent themes and commit-message conventions, and scan for any `POSTMORTEM`, `DECISIONS`, `ADR`, `INVARIANTS`, or constitution-style documents.
- Identify hard constraints: files or subsystems that carry warnings, have been reverted, or are called out as fragile.
- Run mechanical scans to identify which subsections of §6 Architectural Invariants are *relevant* — these scans surface triggers for questions; they do not produce the answers (the user declares the invariants):
  - **File-size scan** — for source files in the detected language(s), find the 20 largest. One way: `find . -type f \( -name "*.<ext>" ... \) -not -path "*/<artefact-dir>/*" | xargs wc -l 2>/dev/null | sort -rn | head -20` with extensions matching the project (e.g. `.go .py .ts .tsx .rs .java .rb .kt .swift .cs .c .cpp .h .hpp .php .ex .dart .scala .clj .m .mm .lua .gd .sol .r .jl .js .jsx` — pick what's actually present) and artefact dirs excluded (`node_modules/`, `.venv/`, `__pycache__/`, `target/`, `dist/`, `build/`, `vendor/`, `Pods/`, `.gradle/`, `bin/`, `obj/`, `out/`, `coverage/`, `.next/`, `.nuxt/`). Or use `tokei` / `cloc` / `scc` if installed. Any file past the project's High file-size threshold (default 2500 lines; see §6 for override) is a god-object candidate; name it when asking the user about view-isolation / mutation-ownership invariants.
  - **Spawn-primitive scan** — grep the source tree for language-appropriate primitives (`go func`, `tokio::spawn`, `std::thread::spawn`, `asyncio.create_task`, `threading.Thread`, `setTimeout`, `setInterval`, `new Worker`, `Thread.new`, `launch {`, `async {`, `CompletableFuture`). Any matches ⇒ concurrency-model declaration is relevant; zero matches ⇒ omit that subsection.
  - **View/route scan** — look for directories named `screens/`, `pages/`, `views/`, `routes/`, or routing-table files (`router.ts`, `urls.py`, `routes.rb`, `app-routes.*`). Presence ⇒ view-isolation declaration is relevant.
  - **Non-goals scan** — grep README and docs for `not a `, `non-goal`, `out of scope`, `we do not`, `IS NOT`. Use matches as the starting point for the §1 Out-of-scope line.

If critical information is missing (e.g. no README and the stack is ambiguous), ask the user targeted questions before writing. Do not guess at invariants — including the architectural ones in §6: the user declares them, you record them.

### Step 1b — Confirm the stack and ask what's coming (gated)

Discovery infers the stack from what exists. This sub-step adds what discovery *can't* see — the user's intent — and only when it's worth the interruption. Assess your inference **confidence** first:

- **High confidence** (one clear stack; manifests, lockfile, and a populated source tree all agree): do not interrogate. State the inferred stack in one line and ask the user only to (a) confirm or correct it, and (b) name any part of the stack that is *planned but not yet in the repo* (e.g. a frontend, a queue, a datastore, a target platform). One quick exchange.
- **Low confidence** — greenfield (README/scaffold only, near-empty source tree), polyglot, ambiguous, or the user's `$ARGUMENTS` mention a planned/forthcoming stack: elicit directly. Ask for the primary language(s) **and version**, the framework(s), the persistence/transport layer, the deployment target, and — explicitly — what is *intended* but not yet present.

Record the answers as a **declared stack profile**. Components the user names as forthcoming are *declared* (forward-looking), in the same sense as §6 — see §3 for how declared-vs-observed items are labeled and Step 4 for how violations are reported. Use the profile to make §5, §6, and §7 **concrete**: derive specific, greppable rules from the named language/framework *and version* (and the framework's known footguns), rather than generic advice. Stay principle-driven — derive from the declared stack at generation time; do not assume a fixed framework era.

## Step 2 — Follow this structure

Produce a `CLAUDE.md` with these sections, in this order. Omit a section only if it genuinely does not apply to the project (and note why in your response, not in the file).

1. **Project Overview** — 2–4 sentences. What the project is, the one key architectural concept someone must hold in their head, and any critical boundary (e.g. "this service owns X but not Y"). No marketing language. Immediately after the prose, add one bold line: **Out of scope (do not add):** with a comma-separated list of what the project deliberately is NOT (e.g. "not a generic K8s dashboard, not a multi-tenant SaaS, not a CLI"). This line is the grep-target reviewers (human or AI) use to catch scope-creep — keep it absolute. Derive from README non-goals if present; otherwise ask the user. If the user can't name any non-goals, omit the line (do not fabricate) and note the omission in your Step 4 report.

2. **Where to find things** — A short prose intro pointing to the operational index doc (often `README.md`) for routine commands, env vars, and deploy scripts, followed by a **table** mapping concerns to authoritative files. Columns: `Need` | `Read`. Include only docs that exist. If the project groups specs or integrations under subdirectories, list them as a sub-bullet list after the table.

3. **Don't touch without reading** — Bullet list of files or subsystems that require reading a specific postmortem/spec/ADR before modification. Each bullet names the file and the doc to read first, and states *why* in one clause. This section is the landmine map; if the repo has no such landmines, omit the section.

4. **Commit Convention** — Bullet list of commit prefixes the project uses with a one-line description each. Derive these from `git log` — do not invent a convention. If the log shows no consistent convention, omit this section rather than imposing one.

5. **Language / Stack Rules** — Hard rules for the primary language(s) and tooling. Examples: forbidden escape hatches (type-system bypasses, lint-ignores), path alias conventions, file/identifier naming. Keep to rules that are enforceable and non-obvious; skip universally-known style (e.g. "use meaningful names"). Bind these to the declared stack profile (Step 1b): derive concrete, greppable rules from the specific language/framework and version in use, not generic style advice. A rule targeting a forthcoming-but-absent stack component is *declared* (mark it per §3); a rule about code already present is *observed* and must be verifiable.

6. **Architectural Invariants** — *declared* (not observed) rules about *structure*. Unlike everything else in this file, these may forbid patterns the current code uses — they are forward-looking constraints the agent must obey on new code. The user declares them; the generator records them.

   **Every invariant must name the observation that would falsify it.** An invariant nobody can fail is a wish, and it will be cited as evidence by everyone downstream. For each invariant recorded below, append its guard in parentheses: the exact command, database constraint, or type that fails when the invariant stops holding — e.g. "*(guard: `poe check` — `tests/test_router_isolation.py`)*". A convention, a review checklist, or a comment is **not** a guard. If no guard exists, write **`[UNGUARDED]`** and list it in your Step 4 report. Never silently assert an invariant nothing enforces. Do not invent a guard: if you have not confirmed the command exists, mark it `[UNGUARDED]` and say so.

   Beware a guard whose *name* is wider than its *behaviour* (a `schema-check` task that compares only part of the schema). If you cannot confirm what a guard actually checks, record it as `[UNGUARDED — scope unverified]` rather than crediting it. `/verifying-invariants` exists to settle these empirically.

   Before walking the subsections, identify the project's primary type — typical fit per type: `application` (web/mobile/desktop with views and async work) → all subsections apply; `library`/`SDK` → skip view-isolation, mutation-ownership often n/a; `cli-tool` → skip view-isolation; `infrastructure` (Terraform/Ansible/K8s manifests) → typically only forbidden-patterns + thresholds apply; `data-pipeline`/`ml-training` → data-shape is central, view-isolation n/a; `notebook-project` (Jupyter, R Markdown) → most subsections n/a (thresholds apply to cell counts if measurable); `game` (Unity/Unreal/Godot) → view-isolation = scenes/scripts, concurrency = engine tick-loop; `embedded-firmware` → concurrency = `interrupts + main-loop`, view-isolation n/a; `smart-contract` (Solidity, Solana program) → concurrency typically `single-threaded`, mutation-ownership = state-transition functions + access control. Include only subsections the user explicitly affirms; omit any the user can't or won't decide, and note the omission in your Step 4 report. Subsections:
   - **View / module isolation** — one sentence naming where views/modules/screens live and what discriminator selects the active one (e.g. "views live in `<views-dir>/<pattern>`; active view discriminated by `<field-or-enum>` in `<router-or-dispatcher-file>`"). Followed by a one-line invariant (e.g. "each view owns its own state; no shared mutable struct across views; adding a view means adding a file, not modifying a central dispatcher"). Omit if the project has no view concept (CLI, single-page tool, library).
   - **Concurrency model** — one keyword: `channels` | `locks` | `event-loop` | `actors` | `single-threaded`. Followed by the project's blessed synchronization primitives and what's forbidden (e.g. "blessed: `<the-language's-mutex-type>`, `<typed-channel-or-queue>`; forbidden: `<shared-mutable-reference-owned-by-no-single-writer>`"). Omit if the spawn-primitive scan in Step 1 found zero matches.
   - **Mutation ownership** — name the single writer (or single writer per state slice) and the mechanism reads/external code use to request changes (e.g. "all writes to `<state-domain>` go through `<dispatcher>(<action-or-message>)`; direct mutation of `<state-domain>` is forbidden; background tasks emit messages, never assign"). Omit if the project has no shared state worth naming.
   - **Data-shape policy** — one line on whether structured payloads crossing module boundaries must be named-field records or may be positional collections (e.g. "structured data crossing module boundaries uses named-field records (your language's struct / class / dataclass / equivalent); untyped lists, heterogeneous tuples, or maps-of-string-to-any for structured payloads are forbidden — homogeneous sequences of the same scalar type are fine"). Omit if there are no internal module boundaries (a single-file script).
   - **Architectural-size thresholds (optional)** — include only when the defaults below don't fit your project. Defaults used by reviewers (human or AI) for architectural-hygiene checks: file-size **800 / 1500 / 2500** lines (Low / Medium / High severity tiers); dispatcher branches **20 / 40 / 60**. State the override as e.g. `file-size: 1200/2500/4000` or `dispatcher-branches: 30/60/100`. A short justification one-liner helps future readers.
   - **Forbidden patterns (optional)** — project-specific anti-patterns the user wants surfaced during code review. One greppable line each (e.g. "no dynamic-code-execution primitive in `<security-sensitive-area>`", "no async-scheduler call in pure render/view functions", "no manual state-reset assignments (zero-out fields) between view transitions"). Use the declared stack profile (Step 1b) to *propose* stack-idiomatic anti-patterns (the named framework's well-known footguns) — but only record ones the user affirms. Skip the subsection if there are none — don't fill it with generic anti-patterns the codebase doesn't actually need to forbid.

7. **Security Rules** — Hard "nevers" specific to this project's threat model. Examples: what must never be logged, what must never be skipped (signature verification, auth checks), what must never be hardcoded. Derive these from the code and existing docs; do not include generic OWASP advice unless the project handles the relevant surface. Use the declared stack profile (Step 1b) to surface stack-specific pitfalls (e.g. the framework's injection or auth-bypass surfaces) — including for a forthcoming component, marked *declared* per §3.

8. **Testing** — Three sub-parts:
   - **Scope**: which code paths require tests (or TDD) vs. where tests are pragmatic. Be specific — name directories or module types.
   - **Workflow** (only if TDD is required anywhere): the RED/GREEN/REFACTOR cycle or the project's equivalent, with commit-prefix examples.
   - **Commands**: a small fenced block with the exact commands for running tests, watch mode, coverage, type-checking, and running a single test file.
   - **Patterns**: brief notes on mocking libraries, test file naming, and directory layout.

9. **Hook / Automation Behavior** — If the project has Claude Code hooks, git hooks, or CI gates that affect the edit-test-commit loop, list what each one does and whether it blocks. Omit if none.

10. **AI Pair Behavior** — 3–5 bullets on how the AI should collaborate on this specific project. At minimum: what to execute without asking, what to proactively flag, what *not* to add unsolicited, and when to stop and ask. Tune the specifics to the project's risk profile (a research script and a payment service warrant different defaults).

## Step 3 — Style rules for the file itself

- Write for an AI or a new engineer joining the repo — assume competence, not context.
- Prefer tables and bullet lists over prose. No section should exceed ~15 lines unless it's the command reference.
- Every assertion about the codebase must be verifiable from the repo itself. If you can't verify it, don't write it.
- **Observed vs. declared.** Sections 1, 2–5, and 7–10 are *observed* — the rule above applies. Exceptions are *declared* by the user (current code may not yet match): the **Out of scope** line in §1, all of Section 6 (Architectural Invariants), and any §5/§6/§7 rule derived from a **forthcoming stack component** in the declared stack profile (Step 1b). When recording a declared item the current code violates, note the violation in your Step 4 report so the team knows the gap; do not soften the declaration to match the current code.
- Link to files with repo-relative paths in backticks. Do not paste large excerpts — link instead.
- No emojis. No marketing adjectives. No "this section will cover…" preambles.
- If the project already has a `CLAUDE.md`, treat this as a revision: preserve anything still accurate, update stale parts, and flag in your response what you changed and why.

## Step 4 — Deliverable

Write the file to `CLAUDE.md` at the repo root (or the path passed in `$ARGUMENTS` if one was given). After writing, report:

1. The declared stack profile (Step 1b): what stack / domain you inferred and from which signals, what the user confirmed or corrected, and any components declared as *forthcoming-but-absent*. Flag which §5/§6/§7 rules are therefore declared (forward-looking) rather than observed.
2. Any top-level section you omitted and why (use this for the case where an entire numbered section was dropped; partial §6 subsection omissions go under item 5).
3. Any questions the user should answer so you can tighten the file further (invariants you suspect but couldn't verify, conventions that looked inconsistent, etc.).
4. Architectural invariants the user declared in §6, and any current-code violations of them (e.g. "Declared view isolation; `src/state/app.tsx` has 14 cross-view field accesses likely violating it"). The violation list is informational — the invariant stands; the team decides how to remediate.

   Separately, list every invariant recorded as `[UNGUARDED]` or `[UNGUARDED — scope unverified]`. Name the consequence plainly: nothing fails when this rule is broken, so it will be violated silently and cited as upheld. Suggest running `/verifying-invariants` to establish real guards. This list is the single most useful output of §6 — an unguarded invariant is a claim, not a constraint.
5. Architectural-invariant subsections you omitted because the user couldn't or wouldn't decide. Name the consequence (e.g. "Concurrency model: omitted; downstream reviewers will not have a project-declared concurrency invariant to enforce on this repo until it is added").
6. If significant architectural debt was detected during Step 1 scans (files past the project's High file-size threshold, dispatchers past the project's High dispatcher-branches threshold, ≥3 spawn primitives writing shared state), suggest creating an `ARCHITECTURE_DEBT.md` to track remediation and offer to draft it on a follow-up turn. Do not auto-create it — the team decides whether debt tracking lives in a markdown file, in issues, or in a backlog tool.

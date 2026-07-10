---
description: Turn a repo's recent git/GitHub history (optionally enriched by referred docs) into a short, client-facing progress recap — work grouped, effort-rated from evidence, honest about what's blocked
effort: medium
argument-hint: [since] [by=group|week|both] [audience=client|internal] [--docs path...] [--out path]
---

ultrathink — the value of this report is that a non-technical reader trusts it. That trust breaks two ways: **inflation** (reporting authored-but-unshipped or blocked work as "done", padding effort ratings, inventing numbers the history doesn't support) and **opacity** (a wall of commit subjects, jargon, or effort dots with no basis). Both are failures. The goal is an *accurate, legible* picture of what moved and roughly how hard it was — grounded in the git/GitHub record, said in plain language. If a period was quiet, say so plainly; don't manufacture momentum.

Produce a client-facing progress recap from this repo's recent history. Assume the remote is **GitHub** (use `gh` to enrich when available; degrade gracefully to git-only). User arguments (optional window, grouping, audience, doc paths, output path): $ARGUMENTS

## 0. Load the per-repo config (or bootstrap it)

Projects differ in their group taxonomy, audience, and which docs describe scope. The repo may declare its own map in **`.claude/local/progress-recap.md`**. Read it first if present.

**`.claude/local/` is local-only and gitignored** — this command is local tooling, and its per-repo config is not a repo artifact. Create the directory if it doesn't exist, ensure `.gitignore` carries a `.claude/local/` line (add it if missing; one line, don't restructure the file), and never `git add` or offer to commit anything under it.

That config, when it exists, names: the **default audience** (client vs internal), the **group taxonomy** (the human-facing categories this project reports against — e.g. Backend, Frontend, Infra/CICD, Tests, Docs — and how commit scopes/paths map onto them), the **scope docs** (plan/PRD/spec/decision-log to enrich descriptions and supply correct feature names), the **blocker/deferral vocabulary** (words that mark work as not-shipped — e.g. `BLK-`, `blocked`, `deferred`, `WIP`, `post-launch`), and the **reports directory** (the gitignored folder where recaps persist and where prior recaps are read from for the since-last-recap delta).

- **If it exists:** use its taxonomy and conventions verbatim; don't re-derive them.
- **If it's missing:** infer everything from the history (below), produce the recap, and at the end **offer to write `.claude/local/progress-recap.md`** capturing the taxonomy and defaults you settled on so the next run is consistent. Never hardcode another project's categories.

Always read the repo's own orientation docs first (`README`, `CLAUDE.md`/agent guide) — they carry the project's vocabulary and often the out-of-scope/blocker list.

## 1. Establish the window and gather evidence

**Window.** Default to the last **14 days**. Honor an explicit `since` argument in any form git accepts (`"2 weeks ago"`, `2026-06-22`, a tag, or `<ref>..<ref>`). Prefer git's own relative parsing (`--since="2 weeks ago"`) — do not compute dates yourself.

**Git (always).**
- `git log --since=<window> --date=short --pretty=format:"%h|%ad|%an|%s"` — the subject list with dates and authors.
- `git log --since=<window> --pretty=oneline --shortstat` — per-commit churn (files, insertions, deletions).
- `git shortlog -sn --since=<window>` — contributors and their commit counts.
- For deep/scope detail: `git log --since=<window> --numstat` to see which files/areas each change touched.

**GitHub (when `gh` is authenticated).** Enrich — do not depend on it:
- `gh pr list --state merged --search "merged:>=<start-date>" --json number,title,mergedAt,additions,deletions,labels,author` — merged PRs are the natural unit of delivered work; their titles are cleaner than raw commits.
- In deep mode, `gh pr view <n> --json body,reviews` — the PR description sharpens the scope wording; the count of review rounds / requested-changes is a real signal of how much friction a piece took.
- If `gh` is missing or unauthenticated, say so once in your working notes, fall back to git-only (merge commits + conventional-commit subjects still recover most of the grouping), and don't block on it.

**Hygiene.** Exclude bot/automation authors and pure merge commits from counts. Fold "review fix" / "PR #N review" commits into the feature they belong to — they inform *effort*, not separate line items.

**Prior recaps (for the delta).** Locate the persisted reports directory (§7) and read the **most recent earlier recap** there, if one exists. You'll use it in §6 to summarize what changed since then — new deliverables, groups that advanced, and any item that was blocked last time and has since shipped or is still stuck. On the first run there's nothing to compare against — skip the delta silently.

## 2. Group the work (taxonomy inferred, not fixed)

Use the config's taxonomy if present. Otherwise infer human-facing groups generically from two signals, stack-agnostically:

- **Conventional-commit type/scope** when present: `feat`/`fix`→ feature areas by scope, `test`→ Testing, `ci`/`build`→ Infrastructure & Delivery, `docs`→ Documentation, `refactor`/`chore`/`style`→ fold into the nearest feature group or a light "Maintenance" bucket.
- **File paths** as the fallback and cross-check: source dirs → the product areas they implement; test dirs → Testing; CI/IaC/Dockerfiles/pipelines → Infrastructure & Delivery; docs/specs → Documentation.

Aim for **5–8 groups** a client would recognize (product capabilities first, plumbing second). Name a group for the *outcome it delivers*, not the tooling ("Participant Website Integration", not "JS changes"). Surface a genuinely dominant deliverable as its own group even if small in line-count, when it's the point of the project. If a stack-specific instinct (e.g. "the analytics export is the core deliverable") isn't evident from the history, don't assert it — let the config or the docs supply that emphasis.

## 3. Rate effort per group (subjective, but evidence-informed)

Effort here means **subjective complexity / time**, not line-count. Derive a 1–5 rating (● … ●●●●●) from converging signals, then **calibrate relative to this report** so the heaviest item anchors ●●●●● and the lightest ●:

- number of commits and merged PRs in the group,
- churn (insertions + deletions) and number of distinct files touched,
- **new-subsystem vs tweak** — many new files / a new module reads as heavier than edits to existing ones,
- **review friction** — multiple review rounds or requested-changes on a PR signal something was hard to get right,
- **breadth** — a change rippling across many areas is harder than a contained one.

State once, in a short legend, that the scale is subjective complexity informed by commit volume, churn, and review friction — not a precise measure. Never inflate a rating the evidence doesn't support; a light week rated light is more useful than a padded one.

## 4. Enrich from referred docs (deep mode — optional)

When the user passes `--docs <path...>` (or the config names scope docs), read them to: use the project's **real feature names** and terminology, add one clause of *what the work delivers* beyond the commit subject, and correctly classify **blocked / deferred / out-of-scope** items. Docs add scope colour; the **git history remains the source of truth for what actually happened** — if a doc claims something the commits don't show, trust the commits and note the discrepancy rather than reporting the claim as done.

## 5. Honesty guardrails (non-negotiable)

- **Blocked ≠ done.** Work that is authored but gated on an external dependency (infra not provisioned, a contract unsigned, an asset undelivered) is *prepared*, not *shipped*. Mark it plainly and, when known, name the blocker. Never let it read as delivered.
- **Deferred / reverted ≠ done.** Detect the blocker/deferral vocabulary and any `revert` commits; don't count reverted work as progress.
- **No invented numbers.** Every count, date, and churn figure traces to the git/GitHub output. If you didn't measure it, don't state it.
- **Refer to work by clear names, not internal section/ticket/plan numbers** — a client-facing reader can't resolve "§11 step 7". (Requirement/decision codes are fine only in `internal` audience.)

## 6. Compose the report

Structure, shortest form that carries the meaning:

- **Title + window + a one-line quantitative anchor** (e.g. "~110 changes across 24 merged PRs"), each figure real.
- **TL;DR** — 2–3 sentences or up to 3 bullets naming the period's biggest moves. Skim-readers stop here.
- **Since last recap** (only when a prior recap exists) — 2–3 lines on what's new or advanced since the previous report's window, and any previously-blocked item that has since shipped or is still stuck. Omit the section entirely on the first run.
- **Body**, per the `by` argument:
  - `group` — one section per group with its effort rating and a plain-language description of the outcome delivered.
  - `week` — one section per week, each listing the groups active that week with effort scoped to that week's portion. Give each week a short theme line.
  - `both` / default — pick by window: a single week → `group`; multiple weeks → `week` (it shows momentum), unless the user asked otherwise. When in doubt, `week` for multi-week windows.
- **Blocked / not-yet-shipped** — a short explicit section (or inline flags) so nothing gated reads as delivered.
- **Net position / what's next** — one honest paragraph: what's working, and the one or two things standing between the current state and the next milestone.
- **Effort legend** — one line defining the ● scale as subjective, evidence-informed complexity.

Audience:
- `client` (default) — non-technical, outcomes over mechanics ("participants can now sign in securely and their activity is recorded", not "added bcrypt + JWT cookies"). No PR numbers or requirement codes in the prose.
- `internal` — keep the same structure but allow technical terms, PR/commit references, and requirement/decision codes; optionally add an **evidence appendix** mapping each line item to its PRs/commits for auditability.

Keep it **short** — a client should read it in two minutes. Compress ruthlessly; cut any group that's genuinely noise (but if you drop work to keep it short, don't imply the period was busier or quieter than it was).

## 7. Output

- **Persist to a gitignored reports directory** so recaps accumulate for the delta without ever being committed. The directory is **`.claude/local/progress-recaps/`** — the same local-only home as this command's config — unless the per-repo config names a different one, in which case that wins. Create it if missing.
- **Guarantee it's gitignored.** Ensure `.gitignore` carries a `.claude/local/` line (add it if missing) and verify with `git check-ignore <dir>`. If the resolved directory still isn't ignored — a config override pointing elsewhere, say — make it self-ignore by writing a `.gitignore` containing `*` inside the reports dir (survives regardless of repo-root ignore config). Recaps are never committed by default — they're working artifacts, and history piling up in git is exactly what we're avoiding.
- Name the file `progress-recap-<start>_to_<end>.md`. Always leave a copy in the reports dir so the next run's delta can find it.
- **`--out` is for a shareable/committed copy**, not a relocation: write there *in addition* to the reports-dir copy (the client deliverable can live in `docs/`; the delta history stays gitignored).
- **Do not hard-wrap prose** — one paragraph or bullet per line (renders and diffs cleanly).
- Report where you saved it and give a compact in-chat summary (the groups + effort ratings as a small table), so the answer is useful without opening the file.
- If no per-repo config existed, offer to save `.claude/local/progress-recap.md` with the taxonomy, audience, doc map, blocker vocabulary, **and the reports directory** you used — so the next recap is consistent with this one and finds its predecessors.

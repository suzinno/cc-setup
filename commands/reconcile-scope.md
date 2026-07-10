---
description: Reconcile a repo's spec docs to the latest scope changes in its canonical (business/client) source — amending in place, or superseding drastically-changed docs with a new version and retiring the old — then sweep cross-references, verify feasibility, and open a PR; honest, code-grounded, no invented numbers
effort: high
---

ultrathink — this is high-stakes in both directions. Miss a scope change and the build proceeds on stale requirements; mis-state one (invent a number, claim something "feasible" without checking the code, or quietly break a legal/architectural invariant) and the specs lie to whoever builds from them. The most common miss is treating an event the docs *anticipated* as still pending after it has actually happened. Hold both failure modes in view throughout.

A change can also be **drastic** — large enough that a doc needs a clean new version with the old one retired to `specs/retired/`, not in-place edits. But that is a per-doc judgment with a hard exception: **pinned living docs** — the SSOT / living index whose whole job is to stay current in one place (e.g. `OVERVIEW.md`) — are always amended in place and never retired. Carrying an internal version history does **not** pin a doc: a versioned spec like `PRD.md` takes minor bumps in place but is superseded (old → `specs/retired/`, new version in its place) on a major/drastic change. Decide the mode per doc, **get the user's approval on the plan**, and after any supersession fix every inbound cross-reference so nothing dangles.

Reconcile this repo's specification docs to the latest scope changes in its **canonical source** (the requirements live in a separate business/client repo; the specs here are the engineering reflection and drift behind). User arguments (optional source-path override and/or a focus like "just the latest sync"): $ARGUMENTS

## 0. Load the per-repo config

The repo declares its own source location and doc map in a **scope-sync config**. It lives at **`.claude/local/scope-sync.md`** and nowhere else. Read it first.

**This file is deliberately local-only and must never be committed.** `.claude/local/` is gitignored — it is the shared home for local command state across this command set. The config points at an absolute path into a private business/client repo and carries that client's red lines — it is not shareable, and a tracked copy would leak the canonical-source location to anyone who clones. Before writing it, create `.claude/local/` and ensure `.gitignore` carries a `.claude/local/` line (add it if missing; one line, don't restructure the file); verify with `git check-ignore .claude/local/`. Never `git add` it or offer to commit it, and if you find a tracked copy anywhere, say so rather than reading it.

- **If it exists:** use its canonical-source path, source-layout hints, doc map, project conventions, any **pinned-docs** list (docs that must always be amended in place and never retired — see §2), and the **retired-docs location** (where superseded docs move; default `specs/retired/`). If the config doesn't mark the pinned docs, treat the SSOT as pinned by default.
- **If it does not exist:** ask the user for the canonical source path and the doc set, reconcile from that, and **offer to create `.claude/local/scope-sync.md`** so the next run is configured. Confirm the directory is gitignored before writing it. Do not hardcode another project's paths.

## 1. Find what changed (read the source)

- `git -C <source> log --oneline -25`; list recently-modified `.md`/`.txt` by mtime.
- Read the source's **change log** first (a numbered table — each row a change with a Decision + a transcript/email cross-reference), then any recent **post-meeting/sync updates** and the latest transcript/notes. (Exact paths are in the per-repo config.)
- Identify the changes **not yet reflected here.** The tell: our docs often *anticipate* an upcoming meeting as a pending future event ("confirmed at the <date> sync", "<gate> OPEN", "keep-vs-gate at …"). When that meeting has happened, those references are stale — that gap is the work. Also catch silent reversals (a later change that flips an earlier one).

## 2. Assess impact — choose the update mode per doc, then get user approval

Before editing anything, triage the magnitude of each change and decide, **per affected doc**, how to apply it. Editing in place what should have been superseded leaves a Frankenstein doc whose structure still argues the old premise; superseding what a one-line amendment would fix churns the doc map and breaks links for nothing; retiring a doc that is by nature a living index destroys the history it was meant to carry. All three are failures — judge deliberately.

Three modes:

- **Pinned — always amend in place, never retire.** The SSOT / living index whose identity is to be the always-current single entry point (e.g. `OVERVIEW.md`). It absorbs even drastic change in place, appending to its internal change-history section. The per-repo config's pinned-docs list governs; treat the SSOT as pinned by default. Retiring one of these is never correct, however large the change. An internal version history alone does **not** pin a doc — a versioned spec (`PRD.md`, a `_vN` data model) takes *minor* revisions in place but is *superseded* when the change is drastic.
- **Amend in place** (the default for everything else) — the change is additive or a localized decision/requirement/gate update, the doc's organizing premise and structure still hold, and it warrants at most a **minor** version bump (`v1.3 → v1.4`).
- **Supersede + retire** — the change invalidates the doc's core premise, forces a structural reorganization, or warrants a **major** version bump (`v1.4 → v2.0`): a subsystem removed, a red line moved, an architecture swapped, or a **ratified/versioned** artifact's ratified content itself changing. Signs you're past amend-in-place: you'd be rewriting the thesis, contradicting the title, or scarring more than ~a third of the sections with struck-through edits.

Supersede procedure (only for docs approved for it):

- Author the successor at the next **major** version, carrying forward what still holds and writing the new premise cleanly. If the filename already carries the version, bump it (`Foo_v3.md` → `Foo_v4.md`). If the version lived only *inside* the file (`PRD.md` at v1.4), the successor takes an explicit major postfix (`PRD_v2.md`).
- `git mv` the predecessor into the retired-docs location (`specs/retired/` by default) — renaming it to its versioned form first if it wasn't already (`PRD.md` → `PRD_v1.md`) so the retired name is unambiguous — and add a top-of-file **retirement banner**: `SUPERSEDED by <successor> on <date> — see <SSOT>`. Never silently delete; never leave two live versions.
- Repointing the doc map and every inbound reference to the successor is the §5 sweep — don't hand-fix links here.

**Approval gate.** Produce a **triage table** — per doc: change summary · magnitude · proposed mode (pinned / amend / supersede) · successor path (if any). Present the whole table in one pass and get the user's go-ahead before executing — a single confirmation, not a prompt per doc; they flag any doc whose mode they'd change and you revise. Skip the gate only if the user explicitly pre-authorized proceeding without review. §3 executes the approved table.

## 3. Reconcile the docs — single-source-of-truth first, in dependency order

Execute §2's approved triage: amend the pinned/in-place docs here, and author each approved successor following the same SSOT-first order below. Establish the canonical wording in the SSOT, then propagate so nothing contradicts. The doc map (which file is the SSOT, which is the forward plan, the requirements doc, the data model, the satellites) is in the per-repo config. General order:

1. **SSOT** — status, the decision table, monetization/scope, and the open-gates list. Mint new decision IDs in **this repo's own sequence** (independent of the source's numbering); cross-reference the source change as **`Ext. #N`**. Mark resolved gates resolved and **reframe to the residual open item** — don't just delete the row.
2. **Forward/work plan** — execution order, per-track entries, the actionable checklist; add new tracks for net-new build. Bump the version note.
3. **Requirements doc (PRD)** — resolve the relevant GAPs, add/amend requirements (one definition each — check for ID collisions), add a version header note.
4. **Data model** — only if schema-affecting; record in the **candidate/unratified delta** section if there is one (safe to extend; do **not** edit ratified entities in place).
5. **Satellite docs + guides** — state snapshots, scope summaries, use cases, the repo guide (CLAUDE.md), and any contract/API description comment.

## 4. Rules that keep the reconciliation honest

- **Ground every feasibility claim in the actual code/contract/schema.** Open the relevant source file, API schema, or migration and confirm the seam exists before calling something "additive, not a re-architecture." Never assert from memory.
- **Never encode a change that violates a stated legal red line or architectural invariant** (the per-repo config lists them). If a change appears to, **stop and flag it** rather than writing it in.
- **Invent no numbers** — no pricing, hours, estimates, SLAs. If the source leaves a number open, write "TBD / <owner>".
- **Watch overloaded IDs.** A gate/GAP ID can mean different things in different docs. Respect each doc's *local* meaning and disambiguate inline if your edit could be misread.
- **Match each file's existing wrapping and heading style** — don't re-wrap prose that's one-line-per-paragraph, and don't hard-wrap a file that isn't.
- **Preserve history; don't narrate it.** Leave dated version notes and retirement banners intact, and add a new note rather than rewriting an old one. But **record the corrected fact, not the correction**: when a doc turns out to be wrong, rewrite it to say the true thing and stop. Never leave a false claim standing under a retraction, never explain what the doc used to say, never add "corrected 2026-XX-XX" prose. `git log` holds that, and it only burns the next reader's context. Dates are for *when a fact was established* (so staleness is judgeable), not for narrating a change of mind.
- **The one exception is a live-belief warning.** If a reader may still absorb a stale belief from a **currently live** source — the canonical repo, another live doc, a colleague's memory — say so plainly; that is actionable. A warning about what *this* repo's own docs used to say is not. Delete a false annotation outright rather than annotating the annotation.

## 5. Reconcile cross-references across all docs (the final content step)

Superseding a doc renames its path, bumps its version, and can move its anchors — every inbound reference to it is now potentially stale. Even a pure in-place amend can rename a heading or bump a version number. As the last content step, sweep **all** docs and reconcile every cross-reference to the current version.

- For each retired/renamed doc, `grep` its old filename/path across the whole repo. Repoint each hit to the successor — **unless** the reference is deliberately historical (citing the retired version *as* superseded history), in which case point it into `specs/retired/` and make the "superseded" framing explicit.
- Fix stale **version numbers** in prose (`v3` → `v4`) and **section anchors / table-of-contents links** that moved, in the same pass.
- Update every **doc map / index** to the successor paths — the SSOT's doc-map section, the per-repo `.claude/local/scope-sync.md` (untracked, so it lands on disk but never in a commit — say so in the summary), and the repo guide's "where to find things" (`CLAUDE.md`, `README`).
- **Never reference `.claude/local/` from a tracked doc.** It is gitignored, so such a pointer dangles for every other reader. The config is readable by this command and by whoever holds the checkout — nothing else.
- You're fixing pointers, not rewriting history — leave dated historical version notes and retirement banners intact.

## 6. Verify (feasibility + alignment)

- `grep` for residual stale future-tense references to the now-past event; confirm none remain.
- `grep` each retired filename and old version token (e.g. `_v3`); confirm every remaining occurrence is a deliberate historical/`specs/retired/` reference, not a dangling link.
- Confirm new requirement IDs are each defined exactly once and that cross-references resolve.
- Confirm any "proceeds without X" rule is consistent with the shipped invariants.
- Summarize: what was found, what changed per doc, the **feasibility verdict**, and the **residual open items / risks** (gates still open, dependencies, re-estimate triggers).

## 7. Commit + PR (after the user confirms, unless they already asked)

- Branch off the default branch (e.g. `docs/reconcile-<date>-scope`); never commit to the default branch directly.
- **Atomic commits**, grouped by document/logical unit. `docs:` prefix; subject states the *substantive* change (no version numbers, phase labels, or filenames-as-subject); body explains what/why. Keep each supersession (successor add + `git mv` of the predecessor to `specs/retired/`) as its own atomic commit so the rename is reviewable. End each commit message with the `Co-Authored-By` trailer the environment requires.
- Push, then open a PR whose body leads with the decision/change table, lists per-doc changes (calling out each **retired → successor** move explicitly), the feasibility verdict, and the residual opens. End the PR body with the required generated-with trailer.

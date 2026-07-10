---
description: Generate an actor-by-actor use-case doc + a Mermaid flow-diagram companion from a PRD/spec/requirements source — tri-state readiness axis, gap-surfacing, consolidated change-history, and an anchor-verified table of contents
allowed-tools: Read, Glob, Grep, Bash, Write, AskUserQuestion
argument-hint: <path-to-prd-or-spec-or-folder> [output=<dir>] [name=<product>] [version=<n>] [prose_only|diagrams_only] [status=<axis>]
---

# Generate Use Cases (+ Flow Diagrams)

Produce the **actor-by-actor companion** to a requirements source: a prose `Use_Cases.md` (who does what, the main flow, the exceptions, and whether it can be built now) and a visual `Use_Cases_Diagrams.md` (the same actors, flows, branches, and invariants drawn as Mermaid). Where the source doc says *what must be true*, these two say *who does it* and *what it looks like*. The pair is meant to be walked through in a stakeholder session and to make gaps impossible to miss.

This command does **not** invent product decisions. It re-expresses what the source states as flows, marks what the source leaves open as an explicit blocker on the flow, and asks before guessing anything that would change the shape of a flow.

Use extended thinking throughout.

## What "the approach" is (the transferable method — keep this intact)

The value of these docs is a specific, repeatable method. Preserve it regardless of domain:

1. **Actor-first decomposition.** Enumerate the actors (who they are + their access/role), then the use cases each actor drives. A use case is one actor pursuing one goal end-to-end.
2. **Subsystem grouping.** Cluster the use cases into a few logical subsystems (A / B / C …) that mirror the source's own structure. Number use cases `UC-01, UC-02 …` continuously across subsystems.
3. **A tri-state status axis, owned by the prose doc.** Every use case carries one of 🟢 / 🟡 / 🔴 (see *Status axis* below) — the spine that turns a flat list of flows into a build-planning map. Default axis = **buildability**; state explicitly what it measures and what it does *not* (e.g. "buildability, not completion"). **The prose doc assigns every status; the diagrams doc only mirrors it** (colour = status) — one source of truth, so the two can't drift. Formalize the legend, and give any caveat that would otherwise smuggle in a fourth state its own marker (e.g. `🟢*` = ready but resting on an *unconfirmed assumption*) rather than a bare parenthetical.
4. **A fixed per-use-case template.** Goal → Preconditions → Main flow → Exceptions → Edge cases → Blockers → Notes. Same shape every time, so a reader can scan.
5. **Gap-surfacing as a feature, not a footnote.** Where the source is silent on something a flow needs, that silence becomes a first-class **⚠ marker on the flow itself** (an edge with no defined behavior, a blocker with a named gate) — never a quietly-omitted step. In the diagrams, the **empty cells of the service blueprint are the point.**
6. **Diagram type chosen per use case.** Not one diagram style repeated — the *right* diagram for each shape (overview flowchart, actor map, sequence per handoff, state per lifecycle, blueprint for the whole, Gherkin for the invariants). Mermaid is the engine: native GitHub render, text-diffable, zero build step, no committed images.
7. **Invariants drawn and pinned — and each one falsifiable.** The hard "always/never" rules (the source's red lines, NFR "nevers", §-constraints) are annotated directly on the diagrams and pinned as Gherkin scenarios that feed a UAT/acceptance suite. A scenario that cannot fail pins nothing: each invariant's `Then <the "never" that must not happen>` must describe a state the system can actually be driven into, and whoever implements the suite must **observe the scenario red before it goes green**. Write the `Given` so it constructs the state where the invariant is at risk, not a state where it holds trivially — for an invariant over accumulated state ("re-delivery is a no-op", "a retired key is never reused"), the `Given` must build that accumulation, since a from-scratch fixture can never violate it. Where the source states an invariant the system cannot be driven to violate from any surface these use cases describe, that is a **⚠ marker**, not a green scenario: nothing here can prove it.
8. **Everything cross-references.** Each flow cites the source requirement IDs it realizes; each ⚠ maps back to a tracked gap/gate; the diagrams doc names the prose doc as its source of truth. Back-referencing is what makes the pair trustworthy.
9. **Declare the audience and altitude.** Say who each doc is for and how low it goes. A use-case doc is often a *hybrid* — actor-legible use cases at the top, but dipping to endpoints / storage assertions / gate names because it doubles as the build map. Commit to an altitude and state it, so a reader knows whether they hold a client-facing walkthrough or an engineer's build map. (The one-picture overview §1 of the diagrams doc is the client-legible entry point; the prose doc is the engineer's map.)
10. **Flows describe the current state; provenance is consolidated.** Do not weave dated change-stamps ("CHANGED 06-25", "NEW in v2", "RESOLVED …") into flow text — they age badly and bury the behaviour. Cite the *stable* decision/requirement code inline; put the "which revision decided this, and when" into a single **Change history** section. State each open gap/gate **once** (its use case + the coverage roll-up), never three times (inline + coverage + a closing enumeration).
11. **Navigable.** Each doc opens with a table of contents whose every link resolves to a real heading anchor.

## The generated docs MUST satisfy (quality bar)

The acceptance test for the output. Phase 3 builds toward it; Phase 4 verifies it.

- **Faithful, not inventive.** Every flow, branch, and status traces to the source. Nothing in a flow contradicts the source. Where you infer a step to keep a flow coherent, tag it `[ASSUMED]`; where the source is silent on needed behavior, mark it `⚠ <what's undefined>` — never quietly fill it in.
- **Audience-committed & legible.** The header states the audience and altitude. At its declared altitude the doc is followable — a stakeholder can read the §1 overview and any diagram without code knowledge; an engineer gets the build detail. Prose is declarative and terse; diagrams are labelled in domain language.
- **Complete over the source's scope.** Every capability, role, workflow, and edge case named in the source appears in exactly one use case (or is deliberately out-of-scope and said so). No orphan requirement, no invented use case.
- **Status-honest.** The 🟢/🟡/🔴 of every use case is defensible from the source: 🟡/🔴 items name the specific open gap or gate that holds them, and 🟢 items have no unresolved blocker. Coloring in the diagrams matches the prose status exactly.
- **Diagrams render.** Every Mermaid block is valid and renders on GitHub with no build step (syntax checked per *Mermaid rules* below). The two docs are internally consistent — same actors, same UC numbers, same statuses.
- **Provenance-clean & de-duplicated.** No dated change-stamps inside flow text (provenance lives only in the Change-history section); each open gap/gate is stated once, not repeated across inline + coverage + a closing enumeration.
- **Navigable & single-sourced.** Each doc opens with a table of contents whose every link resolves to a real anchor; statuses are assigned once (prose doc) and mirrored (diagrams doc), never maintained independently.

## Arguments

`$ARGUMENTS` — the first path is the **source**; the rest are optional hints.

- `<path>` (required) — the requirements source. Ideal input is a `PRD.md` (its §Target-Users → actors, §Functional-Requirements → flows, §User-Workflows → main flows, §Edge-Cases → exceptions, §Scope → status, §Constraints/NFR-nevers → invariants map almost 1:1). Also accepts a spec, a scope/summary doc, a folder of docs, or — as a last resort — a codebase to reverse-engineer flows from.
- `output=<dir>` — directory for the two files (default: the source's directory, or `./specs/` if the source is a lone file outside a project).
- `name=<product>` — product name for the titles/filenames (default: inferred from the source; else the repo/dir name).
- `version=<n>` — version label for the headers (default `1.0`).
- `prose_only` / `diagrams_only` — emit just one of the two docs (default: both; the diagrams doc names the prose doc as its source, so prefer generating both).
- `status=<axis>` — what 🟢/🟡/🔴 measures (default `buildability`). Other useful axes: `completion` (built / partial / not-started), `risk`, `confidence`. Whatever the axis, define its three levels in the doc header.
- Any free-text hint (e.g. "CLI, no UI", "these three UCs are already shipped", "treat auth as out of scope") is honored.

If no path is given, look for an obvious source in the cwd (`PRD.md`, `specs/`, `requirements/`, `docs/`). If none is found, ask for the path before proceeding.

## Status axis (the spine — adapt the labels, keep the three states)

The default **buildability** axis, which you rephrase to fit the source's own vocabulary of gates/gaps:

- 🟢 **ready now** — no unresolved blocker; buildable/valid on what exists today.
- 🟡 **conditional / safe-case only** — buildable but only in a reduced or guarded form because of a *named open gap* (an undecided detail, a deferred sub-feature, a stubbed dependency). Name the gap.
- 🔴 **blocked** — not buildable until a *named gate* resolves (a frozen decision, an unbuilt dependency, an undefined contract). Name the gate.

Rules: never leave a 🟡/🔴 without naming the specific gap/gate that holds it. A caveat on a 🟢 (a residual dependency, an unconfirmed assumption) gets a *defined* marker — e.g. **🟢\*** for "green only until an assumption is confirmed" — declared in the legend, not left as an ad-hoc parenthetical that quietly becomes a fourth state. **The prose doc is the single source of truth for every status; the diagrams doc mirrors it by colour** — never assign a status only in the diagrams. If the source has no notion of readiness/gates at all, either (a) switch to the `completion` axis, or (b) infer readiness from what the source marks in-scope vs. deferred/future/open, or (c) drop the axis and say so in the header. Always state, in the header, what the axis measures and what it deliberately does not (e.g. "scope/buildability, **not** completion").

---

## Phase 1 — Resolve and ingest the source

1. **Resolve the path** (file vs. directory via `ls`/`Glob`). For a folder, enumerate every doc recursively and list the ingest manifest back before reading.
2. **Read everything.** Markdown/text directly; for `.pdf`/`.docx`/`.xlsx` extract text with available tooling (a `pdf`/`docx` skill, `pandoc`, `markitdown`) and say so if a binary can't be read rather than skipping it silently. For a large folder (10+ docs) or a codebase, delegate the read-and-digest sweep to an `Explore` / `general-purpose` subagent and ask for a structured digest (actors, capabilities, workflows, edge cases, constraints/invariants, open decisions) to keep the parent context lean.
3. **Locate the raw material for each ingredient of the method:**
   - **Actors** ← user-roles / personas / access table (PRD §1.2), plus system/external actors implied by integrations, jobs, and webhooks.
   - **Use cases** ← functional-requirement groups, workflows, and the capabilities named in scope.
   - **Main flows** ← user-workflow steps; **exceptions/edges** ← edge-case sections; **invariants** ← NFR "nevers", hard constraints, "red lines".
   - **Status inputs** ← scope in/out, "deferred / future / open GAP / gate / blocked / TBD" language, and any decision log. These drive 🟢/🟡/🔴.
   - **Requirement IDs** ← if the source uses `FR-…`/`NFR-…`/`§n` IDs, capture them to cite in every flow. If it doesn't, cite by section/heading instead.

## Phase 2 — Model the actors, use cases, and statuses

Assemble the skeleton *before* writing prose:

- **Actor list** — every actor with who-they-are and access/role. Include the non-human actors (System/jobs, External/vendors) — flows break without them.
- **Use-case inventory** — for each actor-goal pair, a `UC-nn`, a title, its subsystem, and a first-pass status with the gap/gate that sets it. Group into subsystems mirroring the source.
- **Invariant list** — the "always/never" rules that must hold across flows; note which use cases they constrain.
- **Gap/gate register** — every open decision, deferred sub-feature, or undefined contract, each with a short handle, so 🟡/🔴 items and diagram ⚠ markers can point to a consistent name.

**Two rules govern everything:**
- **No fabrication.** Every use case, flow step, and status traces to the source. Silence about needed behavior → a `⚠` marker naming what's undefined and who/what resolves it, never an invented step.
- **Inference is labeled.** A reasonable step added for flow coherence is tagged `[ASSUMED]` so a reviewer can confirm or veto.

**Gated clarification.** Identify the *blocking* unknowns — the ones that change the shape of a flow or the actor set (e.g. "is there an admin/review actor at all?", "does detection run automatically or is every action human-triggered?", "what's the system of record for X?"). If any exist, ask in **one** batched `AskUserQuestion` round before writing. Do not interrogate on things you can infer-and-tag; do not block on cosmetic gaps (those become `⚠` markers).

## Phase 3 — Generate the docs

Write the file(s) using the skeletons below. Keep the **spine** — for the prose doc: header (audience/altitude + formalized status legend) → table of contents → actors → UC-index → per-UC template → coverage synthesis → change history; for the diagrams doc: header (audience + "statuses owned by the prose doc") → table of contents → the kit → per-type sections. Adapt section *content* to the domain; omit a diagram/section only if the source genuinely has nothing for it, and note the omission in the Phase 4 report.

### Skeleton A — `Use_Cases.md` (prose)

```markdown
# Use Cases — <Product Name>

**Version:** <version>
**Date:** <today, YYYY-MM-DD>
**Purpose:** the actor-by-actor view of <source doc(s)> — what each actor does, the main flow, the exceptions, and its <axis>. Derived from <source + IDs>. Read <source> first for the *what/why*; this is the *who-does-what*.

**Audience & altitude:** <who it's for>. State whether this is a pure use-case doc or a hybrid **use-case + build-status** doc (and, if hybrid, that it names endpoints/gates on purpose). Point non-technical readers to `Use_Cases_Diagrams.md` §1.

**Reading the status column** (reflects <axis>, **not** <what it is not, e.g. completion>):
- 🟢 <ready-now meaning>.
- 🟡 <conditional meaning> — a named open GAP forces a reduced/guarded form.
- 🔴 <blocked meaning> — not buildable until a named gate resolves.
- A parenthetical after the icon names the limiting detail (the gap/gate for 🟡/🔴; a residual caveat for 🟢). **🟢\*** = a 🟢 resting on an *unconfirmed assumption* — green only until confirmed.

<Decision provenance is consolidated in § Change history, not repeated inline.>

---

## Contents

- [Actors](#actors)
- [Use-case index](#use-case-index)
- [<Subsystem A>](#<slug>) · [<Subsystem B>](#<slug>) · … <!-- one link per subsystem heading -->
- [Coverage at a glance](#coverage-at-a-glance)
- [Change history](#change-history)
<!-- Top-level only: the Use-case index already enumerates every UC — don't duplicate them here.
     Compute each #<slug> with the algorithm in *Table of contents & anchors*; link text may be a clean label. -->

---

## Actors

| Actor | Who | Access / Role |
|-------|-----|---------------|
| **<Actor>** | <one line> | <access / scope> |
<!-- include human, system, and external actors -->

---

## Use-case index

| # | Use case | Actor | Status |
|---|----------|-------|--------|
| **<Subsystem A — name>** | | | |
| UC-01 | <title> | <actor> | 🟢 |
| … | | | |
| **<Subsystem B — name>** | | | |
| … | | | |

---

## <Subsystem A — name>

### UC-01 · <title> · <actor> · <🟢|🟡|🔴>
**Goal:** <the actor's outcome, one line.>
**Pre:** <preconditions / entry state.>
**Main flow:** <the happy path as a short numbered or arrow'd sequence; cite the requirement IDs each step realizes.>
**Exceptions:** <defined alternate/error branches; cite IDs.>
**Edge — <name>:** <boundary/failure case. Prefix with ⚠ when the source leaves the behavior undefined, and name what must be decided.>
**⚠ Blocker (<gate handle>):** <what is unresolved and why it forces 🟡/🔴; what must happen to clear it. Omit if 🟢.>
**Notes:** <anything a builder needs — assumptions [ASSUMED], contract boundaries, what's already shipped.>

<!-- repeat per use case, grouped by subsystem -->

---

## Coverage at a glance

- **Ready now:** <UC list> — and how they compose into the key end-to-end flow(s).
- **Conditional / safe-case only:** <UC list, each with the gap that limits it>.
- **Blocked until a gate clears:** <UC list, each with its gate>.
- **Additional / recently-changed scope:** <UC list, named once — the *when/why* lives in § Change history, not here>.
- **Cross-cutting edge cases surfaced this pass:** <the ⚠ items that span use cases — often the most valuable output>.

> Every "⚠ Open/Blocker" above maps to a row in <the source's gap/decision tracker>. For which revision set each decision, see § Change history.

---

## Change history

Decision provenance, consolidated so the flows above describe current state (they cite the stable code, not the date it landed). Full rationale lives in <the source's decision log>.

| Revision / sync | Decisions | Effect on this doc |
|---|---|---|
| <rev or date> | <decision codes + one-line> | <UCs added/changed> |
```

### Skeleton B — `Use_Cases_Diagrams.md` (visual companion)

```markdown
# Use Cases — Flow Diagrams — <Product Name>

**Version:** <version>
**Date:** <today, YYYY-MM-DD>
**Purpose:** the *visual* companion to `Use_Cases.md` — the same actors, flows, branches, and invariants, drawn as diagrams. Read that one first; this exists so a flow can be grasped in one glance and walked through in a session.

**Audience:** the stakeholder-legible half of the pair — §1 is the one-picture overview to open a session with. **Statuses are assigned in `Use_Cases.md`; this doc mirrors them** (colour = status); if the two ever disagree, the prose doc wins.

**How this was built:** **Mermaid as the engine** (renders natively on GitHub, text-diffable, zero build step), with the *diagram type chosen per use case*, plus a table-based **service blueprint** for the end-to-end view and **Gherkin** for the invariant branches. Nothing here needs an external tool.

**The kit, and where each piece is used:**

| Diagram type | Used here for |
|---|---|
| **Flowchart `LR`** | The top-of-doc one-picture overview (§1) |
| **Flowchart** | Actors at a glance (§2) |
| **Sequence** — *the workhorse* | Every multi-actor handoff flow (§3+) |
| **State** | Each entity/record lifecycle |
| **Service blueprint** (table) | The whole-service view; empty cells surface gaps |
| **Gherkin** | The invariant branches, as acceptance scenarios |

**Status coloring** (mirrors the prose doc's status column — <axis>, *not* <what it isn't>):

- 🟢 **<ready>** — green · 🟡 **<conditional>** — amber · 🔴 **<blocked>** — red

An actor bubble (§2) that spans several use cases takes the colour of the *least-ready* one, so a green UC can sit in an amber bubble. A **🟢\*** in the prose doc renders flat green here — that caveat lives in the prose.

```mermaid
flowchart LR
    L1["🟢 <ready>"]:::built
    L2["🟡 <conditional>"]:::safe
    L3["🔴 <blocked>"]:::frozen
    classDef built fill:#d7f5dd,stroke:#2ea043,color:#0b3d1a;
    classDef safe fill:#fff4d6,stroke:#d4a72c,color:#5c4400;
    classDef frozen fill:#ffe3e3,stroke:#d1242f,color:#6e0a13;
```

---

## Contents

- [1. <one-picture overview>](#<slug>)
- [2. Actors at a glance](#<slug>)
- [3. <Subsystem A>](#<slug>)
  - [3.1 <flow>](#<slug>) <!-- one sub-bullet per diagram subsection -->
- … through the service-blueprint and Gherkin sections …
<!-- Two-level (section + each diagram subsection): this doc is long and has no other index.
     Compute each #<slug> per *Table of contents & anchors*; link text may be a clean label. -->

---

## 1. The one picture — end-to-end overview *(flowchart LR)*

<One-paragraph plain-language walk of the whole journey.> Node color = <axis>.

```mermaid
flowchart LR
    subgraph S1["A · <subsystem>"]
        direction TB
        A1(["<step>"]):::built --> A2["<step>"]:::safe
    end
    %% decision diamonds for gates; dashed edges for "enables"; terminal set-aside nodes
    classDef built fill:#d7f5dd,stroke:#2ea043,color:#0b3d1a;
    classDef safe fill:#fff4d6,stroke:#d4a72c,color:#5c4400;
    classDef frozen fill:#ffe3e3,stroke:#d1242f,color:#6e0a13;
```

**Read the invariants off this picture:** <point at where each hard "always/never" rule shows up in the diagram>.

## 2. Actors at a glance *(flowchart)*

<Every actor and the use cases they drive; bubbles colored by the least-ready use case they touch.>

```mermaid
flowchart LR
    ACT1([<Actor>]):::a
    subgraph SYS["<Product>"]
        U1(("UC-01/02<br/><label>")):::built
    end
    ACT1 --- U1
    classDef a fill:#eef2ff,stroke:#4453c9,color:#1e2a78;
    classDef built fill:#d7f5dd,stroke:#2ea043,color:#0b3d1a;
    classDef safe fill:#fff4d6,stroke:#d4a72c,color:#5c4400;
    classDef frozen fill:#ffe3e3,stroke:#d1242f,color:#6e0a13;
```

## 3+. Per-subsystem flows

For each subsystem, pick the diagram that fits each shape:

- **Sequence** for a multi-actor handoff (the default/workhorse). Use `actor`/`participant`, `Note over` for invariants and gate boundaries, `alt`/`opt`/`par`/`rect` for branches, decisions, parallelism, and shaded lanes.

  ```mermaid
  sequenceDiagram
      actor A as <Actor>
      participant S as <Product>
      A->>S: <request> (cite FR-…)
      Note over S: <invariant or ⚠ gate boundary>
      alt <condition>
          S-->>A: <result>
      else <other>
          S-->>A: <result>
      end
  ```

- **State** for an entity/record lifecycle — draw the gates as transitions and every dead-end that means "stop".

  ```mermaid
  stateDiagram-v2
      [*] --> <Initial>
      <Initial> --> <Next>: <event>
      <Next> --> [*]: <terminal, e.g. set aside — with the reason>
      note right of <State>
          🔴 <what about this lifecycle is blocked/frozen, if any>
      end note
  ```

## <n>. Whole-service view *(service blueprint · table)*

One table, end-to-end. Columns = journey phases; rows drop from what the customer sees down to backstage systems. **The empty / ⚠ cells are the point** — they are where the gaps live.

| Phase → | 1. <phase> | 2. <phase> | … |
|---|---|---|---|
| **Customer action** | | | |
| *— line of interaction —* | | | |
| **Frontstage (visible)** | | | |
| *— line of visibility —* | | | |
| **Backstage (staff / system)** | | | |
| **Support processes** | | | |
| **Evidence** | | | |
| **Invariant in force** | | | |
| **⚠ Cross-cutting gap** | | | |

## <n>. Invariant branches *(Gherkin)*

The scenarios that must hold precisely — the acceptance suite for the invariants. These pair *with* the diagrams: the picture shows the shape, these fix the outcome.

```gherkin
Scenario: <the invariant, stated as an outcome>
  Given <precondition>
  When <trigger>
  Then <required outcome>
  And <the "never" that must not happen>

# ⚠ Open posture — no defined answer yet:
Scenario: <undefined behavior the source hasn't resolved>   # <gate handle>
  Given <precondition>
  When <trigger>
  Then <what must NOT silently happen, pending the decision>
```

---

*Source of truth for the flows: `Use_Cases.md` (v<version>). Statuses track <the source's tracker> and reflect <axis>, not <what it isn't>. Every diagram renders natively on GitHub — no build step, no committed image.*
```

### Mermaid rules (so every block renders)

- **Escape `&` as `&amp;`** inside labels; use `<br/>` for line breaks; wrap any label containing `()[]{}:;,/` or punctuation in `"…"`.
- **Node IDs** are short and alphanumeric (`A1`, `U12`); the human text goes in the quoted label, not the ID.
- **Declare `classDef`s in every mermaid block** that uses them (they don't carry across blocks). Use the shared palette above so color = status is consistent doc-wide.
- Prefer `flowchart LR` for the overview, `TB` inside subgraphs for density. In sequence diagrams use `actor` for people and `participant` for systems.
- Keep each diagram to one screen's worth — if a flow is too big, split it (e.g. "intake" vs. "matching") rather than cramming.

### Table of contents & anchors

Both docs open with a `## Contents`. **Compute every anchor with GitHub's slug algorithm — do not hand-guess** — because the headings carry em-dashes, `&`, `§`, emoji, and italic `*(…)*` suffixes:

1. lowercase the heading text; 2. remove every character that is not a letter, number, space, hyphen, or underscore (drops emoji, `·`, `—`, `&`, `§`, `*`, `()`, `/`, `.`, `:`); 3. replace spaces with `-` (no collapsing — two spaces → `--`); 4. for a repeated heading, append `-1`, `-2`, …

Link **text** may be a clean label; the link **target** must be the exact slug of the real heading. Verify before finishing — extract every heading, compute its slug, confirm each ToC target resolves (a tiny script beats eyeballing):

```bash
python3 - <<'PY'
import re
from collections import Counter
def slug(t, seen):
    s = re.sub(r'[^\w\s-]', '', t.strip().lower()).replace(' ', '-')
    n = seen[s]; seen[s] += 1
    return s if n == 0 else f"{s}-{n}"
bt = chr(96) * 3
for fn in ["Use_Cases.md", "Use_Cases_Diagrams.md"]:
    txt = open(fn).read(); seen = Counter(); anchors = set(); fence = False
    for ln in txt.splitlines():
        if ln.startswith(bt): fence = not fence; continue
        if fence: continue
        m = re.match(r'^#{2,3}\s+(.*?)\s*$', ln)
        if m: anchors.add(slug(m.group(1), seen))
    missing = [a for a in re.findall(r'\]\(#([^)]+)\)', txt) if a not in anchors]
    print(fn, "MISSING:", missing or "none")
PY
```

Depth: the **prose doc** ToC is top-level only (the Use-case index already lists every UC — don't duplicate). The **diagrams doc** ToC is two-level (section + each diagram subsection) since it is long and has no other index.

## Phase 4 — Self-review and deliverable

Verify against this checklist; fix what fails.

- **Method intact:** header (audience/altitude + formalized legend) → table of contents → actors (incl. system/external) → subsystems → continuous `UC-nn` → fixed per-UC template → coverage synthesis → change history. Diagram *type is chosen per shape*, not one style repeated.
- **Status-honest:** every UC has a 🟢/🟡/🔴; every 🟡/🔴 names its gap/gate; no 🟢 hides an open blocker. Diagram colors match prose statuses exactly. The header defines what the axis measures and what it doesn't.
- **Faithful & complete:** every actor/capability/workflow/edge/invariant in the source is placed in a use case (or explicitly out of scope); no invented use case; every `[ASSUMED]` step is tagged; every silence is a `⚠` marker naming what's undefined.
- **Cross-referenced:** flows cite source IDs/sections; every `⚠` maps to a named gap/gate; the diagrams doc names the prose doc as source of truth; UC numbers/actors/statuses are identical across the two files.
- **Diagrams render:** every mermaid block passes the Mermaid rules (escaped `&`, quoted labels, per-block `classDef`, balanced brackets/arrows). If a mermaid CLI (`mmdc`) or similar is available, syntax-check; otherwise verify by eye against the rules.
- **Gaps foregrounded:** the service blueprint has empty/⚠ cells where the source is silent; the "Cross-cutting edge cases" bullet and the "open posture" Gherkin scenarios are present when the source has unresolved behavior.
- **Provenance-clean & de-duplicated:** no dated change-stamps inside flow text (they live only in Change history); each open gap/gate is named once, not repeated across inline + coverage + a closing enumeration.
- **Navigable & single-sourced:** run the anchor-check script — every ToC link resolves; statuses appear only in the prose doc and are mirrored (not independently set) in the diagrams doc; the audience & altitude are stated in both headers.

Write the file(s) to the resolved output dir. Then report:

1. **Source manifest** — what was ingested (and anything unreadable, with why).
2. **Inferred product name, actor set, subsystem grouping, and status axis** — with the signals you used.
3. **Status roll-up** — counts of 🟢/🟡/🔴 and the one-line reason for each 🟡/🔴.
4. **Gaps surfaced** — every `⚠` marker consolidated (the highest-value output — the flows the source hasn't fully decided).
5. **`[ASSUMED]` steps** — inferences for the user to confirm or veto.
6. **Anything omitted** (a diagram/section with no source material) and why.
7. **ToC & render check** — confirm both tables of contents resolve (the anchor-check script), and note whether Mermaid was machine-validated (`mmdc`) or only static-checked against the Mermaid rules.
8. Offer to resolve the gaps or regenerate at a different status axis / scope on a follow-up.

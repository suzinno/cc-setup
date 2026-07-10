---
description: Generate a ready-to-build PRD.md (MVP-scoped) from a requirements file or folder, using a proven 9-section skeleton
allowed-tools: Read, Glob, Grep, Bash, Write, AskUserQuestion
argument-hint: <path-to-requirements-file-or-folder> [output=<path>] [version=<n>] [mvp_only]
---

# Generate PRD

Produce a single, implementation-ready `PRD.md` from a set of raw requirements. The output is a developer's source of truth: every requirement is uniquely IDed, testable, and cross-referenced; scope is explicitly bounded to an MVP; and acceptance criteria close the loop. This command does **not** invent product decisions — it extracts what the inputs state, marks what they don't, and asks before guessing on anything that would change the build.

Use extended thinking throughout.

## The generated PRD MUST satisfy (quality bar)

These five properties are the acceptance test for the output. Phase 2 builds toward them; Phase 4 verifies them. A draft that fails any of them is not finished.

1. **Specific.** Every requirement is concrete and atomic — one verifiable assertion per line, quantified wherever a quantity exists (counts, limits, timeouts, sizes, char limits, formats, retention periods). Ban vague adjectives — "fast", "intuitive", "robust", "scalable", "user-friendly", "secure", "seamless", "reliable" — unless replaced by a measurable target ("responds in < 1s", not "fast"). If you cannot write a pass/fail test for a statement, rewrite it until you can.
2. **Logical and feasible.** No ambiguity, no contradiction, no impossibility. No two requirements may conflict; none may contradict a §1.4 constraint; none may demand what the stated stack, budget, or timeline cannot deliver. Resolve "should / might / ideally / as needed" language into a definite "must", or move it to §4.3. If a requirement's feasibility or definition is genuinely unknown, it is a GAP or a clarification question — never a half-specified requirement.
3. **Bounded.** §4 draws a hard line: §4.1 (in) and §4.2 (out) are **mutually exclusive and jointly exhaustive** over every capability mentioned anywhere in the doc. Nothing discussed in §2 may be missing from the scope split; nothing parked in §4.2/§4.3 may reappear as an active requirement in §2.
4. **At the right altitude — WHAT and WHY, never HOW.** The PRD specifies observable behavior, data, and contracts; it does not prescribe implementation.
   - **Forbidden (low-level realization):** code or pseudocode, algorithm steps, SQL, specific index / migration / deployment mechanics, file or module or function names, internal class/architecture design, named libraries/frameworks *as mandates* (a named tech is fine only when it's a hard §1.4 constraint or the system-of-record), and naming the **runtime or auth mechanism** in a contract (write "server operation" / "authenticated user", not "edge function" / "anon key + JWT" / "Lambda handler").
   - **Required (contract level):** logical data entities with their fields, types, nullability, relationships, and constraints; the externally-observable API/integration contract (operation, inputs, outputs, auth, error behavior); and the behavioral rules the system must obey.
   - **Litmus test:** an engineer must have room to choose the implementation; a tester must have no room to argue about whether the requirement is met.
5. **Complete on the mandatory blocks.** §3.6 Error Handling & Logging, §6 User Workflows, and §7 Edge Cases & Mitigations are **required and never omitted**. If the inputs are thin on these, derive them — every functional requirement implies failure modes, a user flow, and boundary conditions — and tag derived items `[ASSUMED]`.

## Arguments

`$ARGUMENTS` — the first path is the **requirements source**; the rest are optional hints.

- `<path>` (required) — a single document **or** a folder of documents. A folder may mix: requirement notes, meeting transcripts, proposals/specs, a data schema (`.sql`, `.prisma`, `schema.json`, an OpenAPI/Swagger file, an ERD), wireframe notes, and brand/constraint docs. All are ingested.
- `output=<path>` — where to write the PRD (default: `<source-dir>/PRD.md`, or `./specs/PRD.md` if the source is a single file outside a project).
- `version=<n>` — version label for the header (default `1.0`).
- `mvp_only` — be aggressive about pushing anything non-essential into §4.2 / §4.3 rather than §2.
- Any free-text hint (e.g. "this is a CLI, no web UI", "no database") is treated as a stack/scope constraint.

If no path is given, look for an obvious source in the cwd (`specs/`, `requirements/`, `docs/`, `references/`, or a lone `*requirements*.md` / `*PRD*` draft). If none is found, ask the user for the path before proceeding.

---

## Phase 1 — Resolve and ingest the inputs

1. **Resolve the path.** Determine whether it's a file or a directory (`ls`/`Glob`). For a directory, enumerate every document recursively and list them back to the user as an ingest manifest before reading, so they can spot a missing or wrong file.
2. **Read everything.** Markdown/text: read directly. For `.pdf`/`.docx`/`.xlsx`, extract text with whatever tooling is available (a `pdf`/`docx` skill, `pandoc`, `markitdown`, etc.); if a binary can't be extracted, say so explicitly and ask the user to provide a text version rather than skipping it silently.
3. **Detect a data schema.** Treat `.sql`, `.prisma`, `schema.json`, OpenAPI/GraphQL SDL, migration files, or an ERD image as the authoritative data/contract source — §5 and §8 must conform to it, not paraphrase loosely.
4. **Infer the stack and product type** from the inputs and any free-text hint: web app / mobile / CLI / API service / data pipeline / library / desktop. The product type drives which sub-structures in §5 and §8 apply (see Phase 3). Do not assume a Supabase/Postgres/web stack just because the skeleton below uses one as its example.
5. For a large folder (10+ docs), delegate the read-and-summarize sweep to an `Explore` or `general-purpose` subagent and ask it for a structured digest (product purpose, users, every stated requirement, constraints, data entities, open questions) — keep the parent context lean.

## Phase 2 — Extract, structure, and find the gaps

From the ingested material, assemble the raw substance of each section: purpose, user roles, success metrics, constraints, functional requirements grouped by feature area, non-functional requirements, scope in/out, data entities, workflows, edge cases, and the API/contract surface.

**Two rules govern everything you write:**

- **No fabrication.** Every requirement must trace to something in the inputs. Where the inputs are silent on something the build needs (a success metric's target, a retention period, an auth method, a field's nullability), do **not** invent it. Mark it inline as `> GAP: <what's unknown> — <who/what can resolve it>` and carry it into the Phase 4 report.
- **Inference is labeled.** Where you make a reasonable engineering assumption to keep the doc coherent (e.g. "deactivation must invalidate active sessions"), write the requirement and tag it `[ASSUMED]` so a reviewer can confirm or veto it.

**Consistency and feasibility pass.** Before writing, cross-check the assembled requirements against one another and against the §1.4 constraints. Flag and resolve every contradiction (two requirements that cannot both hold), every duplicate, and every infeasible ask (something the stated stack/budget/timeline cannot deliver, or that violates a constraint). Strip vague or unmeasurable language into concrete, testable statements. A requirement that cannot be made specific, internally consistent, and feasible does not enter §2 — it becomes a clarification question (if blocking) or a `GAP:` marker (if not). The body of the PRD must read as a set of definite "must" statements with no residual uncertainty; uncertainty lives only in explicit `GAP:`/`[ASSUMED]` markers, never in hedged requirement prose.

**Gated clarification.** Identify the *blocking* unknowns — the ones that change what gets built, especially: the MVP scope line (what is explicitly in vs. out), the primary success metric and its target, the user roles and their access, the auth model, and the system of record for any synced data. If there are blocking unknowns, ask the user in **one** batched round (`AskUserQuestion`) before writing. Do not interrogate on things you can reasonably infer and tag `[ASSUMED]`, and do not block on cosmetic gaps — those just become `GAP:` markers in the file.

## Phase 3 — Generate the PRD

Write `PRD.md` following the skeleton below. It is the proven structure — keep the **9-section spine and the heading numbering** intact. Within each section, include only the sub-parts the product actually has; adapt or omit stack-specific sub-parts (the skeleton's examples are from a web+Postgres app — translate them to the detected stack). Omit a whole section only if it genuinely cannot apply, and note the omission in the Phase 4 report.

### ID and cross-reference conventions (apply throughout)

- Functional requirements: `FR-<AREA>-<n>` (e.g. `FR-AUTH-1`), grouped by feature area under §2.
- Non-functional: `NFR-<CATEGORY>-<n>` (`NFR-SEC-1`, `NFR-PERF-1`, `NFR-ERR-1`…).
- Reference IDs everywhere they're realized: data-model "Source/Notes" columns, workflow steps, edge-case mitigations, API purposes, and every acceptance-criteria item cite the FR/NFR they satisfy. This back-referencing is what makes the doc testable — do not skip it.

### The skeleton

```markdown
# Product Requirements Document
## <Product Name>

**Version:** <version>
**Date:** <today, YYYY-MM-DD>
**Status:** <Draft | Reviewed | Approved>

---

### Table of Contents
<Numbered list of the 9 sections, each with its subsection anchors as "· "-separated links — mirror the section/subsection set you actually produced.>

---

## 1. Product Overview
### 1.1 Purpose          — 2–4 sentences: what it is, the core problem it solves, what it replaces.
### 1.2 Target Users     — table: | Role | Description | Access |  (one row per role).
### 1.3 Success Criteria — table: | Metric | Target |  (measurable; if a target is unknown, GAP-mark it, don't guess).
### 1.4 Constraints      — table: | Constraint | Detail |  (budget, regulatory, system-of-record, hard "must/must-not" rules).

## 2. Functional Requirements
### 2.x <Feature Area>   — one subsection per feature area. Under each, list FR-<AREA>-<n> statements,
                           one requirement per line, each a single testable assertion. Use tables for
                           enumerations (status mappings, field mappings, role permissions). Split a
                           multi-flow area into ### 2.x.y sub-flows when it clarifies.
   [Canonical content/copy: when the inputs supply exact text the product must display verbatim
    (founder letter, legal copy, marketing/metric statements), the requirement is "display this copy
    exactly." EMBED that copy verbatim (block-quoted) rather than paraphrasing — paraphrase changes a
    requirement. If the copy is long, embed it and note the source doc; do not summarize it away.]
   [OPTIONAL feature area — Navigation / Information Architecture: for a multi-page/multi-screen app,
    add an FR-NAV-n group specifying the global nav structure, persistent controls, and which surfaces
    are reachable by which role. Omit for single-screen tools, CLIs, and services.]

## 3. Non-Functional Requirements
### 3.1 Performance      — table of metric/target (load time, response, throughput, uptime, concurrency).
### 3.2 Security         — NFR-SEC-n "nevers" and the security boundary (auth, transport, access enforcement, secrets).
### 3.3 <Compatibility>  — browser/device/OS/runtime support matrix, as applicable to the stack.
### 3.4 Responsive/UX    — viewport or interface support tiers (omit for non-UI products).
### 3.5 Accessibility    — concrete standard (e.g. WCAG 2.1 AA) and what it entails (omit for non-UI).
### 3.6 Error Handling & Logging — REQUIRED. NFR-ERR-n / NFR-LOG-n: how the system behaves on each
                           class of failure (user-facing, integration, internal), what is surfaced vs.
                           swallowed, what is never logged, log severity levels, and monitoring posture
                           at launch. Describe behavior, not handler code.

## 4. Scope Boundaries          ← THE MVP-DEFINING SECTION. Be decisive here.
### 4.1 In Scope (Phase 1 / MVP)        — bullet list of exactly what ships in v1.
### 4.2 Out of Scope (Phase 1)          — table: | Feature | Rationale |  (why each is deferred).
### 4.3 Future Considerations (Post-Launch) — bullet list of likely next-phase work.

## 5. Data Model              ← LOGICAL data contract only. Conform to any detected schema file, but stay
                              at the "what data exists and what rules govern it" level — NO physical
                              indexes, view/query SQL, migration files, or storage-engine tuning (that is
                              realization detail, per quality bar #4).
### 5.0 Data Conventions      — identifier strategy, timestamp/timezone handling, how enumerations and
                               nullability defaults are expressed. Stated as data rules, not DDL.
### 5.x <Entity>              — one subsection per entity: table | Field | Type | Nullable | Notes / Source FR |.
                               Note relationships, uniqueness, and which FR each field serves.
### 5.x Authorization Rules   — who may read/create/update/delete each entity (a who-can-do-what matrix).
                               This is a behavioral contract (WHAT), not a policy implementation. Omit if
                               there is no persistent data.
  [For a non-data product (CLI/library), replace §5 with the appropriate contract: config schema,
   input/output formats, public API surface, or file formats — keep the "5." number.]

## 6. User Workflows          — REQUIRED. One ### per key flow; numbered step-by-step from the actor's
                               point of view; cite the FRs each step exercises. Describe what the user
                               does and sees, not UI implementation.

## 7. Edge Cases & Mitigations — REQUIRED. One ### per case, each as **Scenario:** … / **Mitigation:** …
                               pairs. Cover the failure, boundary, concurrency, and empty/limit conditions
                               the requirements imply. The mitigation states the required behavior, not the code.

## 8. API / Integration Surface  ← CONTRACT level only — operation, inputs, outputs, auth, errors. NOT
                               handler implementation, and NOT the runtime/auth mechanism: name what the
                               operation does and who may call it ("server operation", "authenticated
                               user", "admin"), never how it's hosted or tokened ("edge function",
                               "anon key + JWT"). Adapt the framing to the stack.
### 8.1 <Operations / endpoints> — table: | Operation | Method/Trigger | Auth | Inputs → Outputs | Purpose (cites FR) |.
                               Translate to the stack: REST routes, RPC/functions, CLI commands, or library API.
### 8.2 <Direct data access>     — read/write operations clients perform directly under the §5 authorization rules (omit if n/a).
  [Omit §8 entirely only for a product with no programmatic surface; otherwise document whatever the
   contract is — and note the omission in the report.]

## 9. Acceptance Criteria     ← closes the loop; every item must be objectively checkable.
### 9.1 Launch Readiness      — checkbox list ("- [ ] …"), one item per shippable behavior, each tracing to FRs/NFRs.
### 9.2 Pre-Launch Validation — checkbox list: UAT, security review, data-accuracy checks, cross-environment spot checks.
```

Fill it with the extracted substance. Match the skeleton's register: terse, declarative requirement statements; tables over prose for any enumeration; metric+target pairs for anything measurable; explicit rationale in the Out-of-Scope table.

## Phase 4 — Self-review and deliverable

Before finishing, verify against this checklist — it is the quality bar made operational. Fix what fails.

- **Specific:** every FR/NFR has a unique ID and is a single testable statement; no banned vague adjective survives un-quantified; every quantity that exists in the inputs is stated as a number, not a word.
- **Logical & feasible:** no two requirements contradict; none violates a §1.4 constraint; none is infeasible under the stated stack/budget/timeline; no requirement uses hedged "should/might/ideally" language — uncertainty appears only in `GAP:`/`[ASSUMED]` markers.
- **Bounded:** every capability mentioned anywhere in the doc appears in exactly one of §4.1 or §4.2 (exhaustive and mutually exclusive); nothing in §4.2/§4.3 reappears as an active §2 requirement.
- **Altitude:** scan for forbidden realization detail (code, SQL, pseudocode, algorithm steps, file/function/module names, index/migration/deploy mechanics, library mandates that aren't constraints). §5 is logical; §8 is contract-level. Remove or lift anything that tells an engineer *how* rather than *what*.
- **Mandatory blocks present and non-empty:** §3.6 Error Handling & Logging, §6 User Workflows, §7 Edge Cases & Mitigations.
- **Traceability:** §1.3 metrics each have a target (or `GAP:`); §5 conforms to any detected schema; every §9 acceptance item traces to an FR/NFR, and every must-ship FR has a matching §9 item.
- Stack-specific sub-parts were adapted to the detected stack, not copied verbatim from the web/Postgres example.

Write the file to the resolved output path. Then report:

1. **Source manifest** — which documents were ingested, and any that couldn't be read (with why).
2. **Inferred stack & product type** — what you detected and from which signals; which §5/§8 sub-structures you therefore adapted or omitted.
3. **GAPs** — every `GAP:` marker in the file, consolidated, so the user knows exactly what's still needed to make the PRD complete.
4. **`[ASSUMED]` requirements** — the engineering inferences you made, for the user to confirm or veto.
5. **Sections/sub-parts omitted** and why.
6. Offer to resolve the GAPs in a follow-up round (e.g. by asking the user or pulling from an additional source) and re-emit.

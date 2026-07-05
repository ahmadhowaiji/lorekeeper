# {{PROJECT_NAME}} — {{one-line identity}}

{{2–4 sentences: what the product is, who uses it, its defining quality.}}

## Source-of-truth documents (read before coding)

1. `docs/{{ARCHITECTURE_DOC}}.md` — the full architecture reference. Follow it strictly EXCEPT for the deviations listed below.
2. `design/` — the exported design system. `design/readme.md` is the entry point; `design/tokens/*` are the canonical design tokens; `design/ui_kits/**` are the target screens; `design/guidelines/` has motion and foundation specs.

{{Keep only the lines that exist; delete the section if neither does — never invent references.}}

## Deviations from the blueprint (these OVERRIDE the blueprint)

{{Only if an architecture doc exists AND the project deviates from it. One numbered subsection per deviation: the concrete rule first, rationale last. Delete the section if unused.}}

### 1. {{Deviation title}}
- {{The concrete rule, stated as what we DO here.}}
- Rationale: {{why this project deviates}}.

## Living documentation (docs/PRODUCT.md · docs/PROGRESS.md · docs/TODO.md · docs/DECISIONS.md)

Four files that must always reflect reality. Each fact has exactly ONE home — link, never duplicate:

| File | Owns | Read it when |
|---|---|---|
| `docs/PRODUCT.md` | WHAT & WHY — features + acceptance criteria, platform constraints, out-of-scope, NFRs, Open Decisions | Before implementing or changing ANY user-facing behavior |
| `docs/PROGRESS.md` | WHERE — current status, phase checklist, decisions log (fine-grained), session log | FIRST thing every session (the status block tells you the next action) |
| `docs/TODO.md` | WHAT'S PARKED — Now / Next / Later / Ideas | When something comes up that isn't the current task |
| `docs/DECISIONS.md` | WHY (MAJOR) — the numbered cross-session record of major decisions (user's and Claude's) with rationale and consequences | Before revisiting ANY settled approach, and whenever a major decision is made |

**Session start ritual**: read the PROGRESS.md status block → that is your context and next action. Skim TODO.md "Now" and the DECISIONS.md index. Open PRODUCT.md for the feature you're about to touch.

**Update triggers** (do these in the same turn/commit as the change, per the hard rule below):

| Event | Update |
|---|---|
| Task completed | PROGRESS: status block + checklist; amend today's session-log row (one row per session, not per micro-task) |
| Business behavior / requirement / scope changed | PRODUCT (feature text, constraints, or Open Decisions) + a PROGRESS decisions-log row |
| **MAJOR decision made** (by the user or Claude: architecture/stack/pattern rule, new dependency, business-rule or user-facing behavior change, blueprint/design deviation, closed open decision, explicit user directive) | DECISIONS.md entry (numbered, with By/Why/Consequences) in the same turn; the PROGRESS decisions-log row links `→ D<n>` instead of restating the why |
| An open decision gets resolved | Move it from PRODUCT's Open Decisions into the feature text; DECISIONS.md entry; log row links it |
| New idea or deferred work appears | TODO.md immediately, in the right section — never leave it in conversation |
| Phase completed | PROGRESS checklist + status block, the "Current phase" line below, sweep TODO (promote/close items), commit |

**Consistency rules**:
- Never check a PROGRESS box without verifying (run the check commands, confirm the artifact exists) — unverified stays unchecked.
- PRODUCT's ✅/🔜 feature markers must agree with the PROGRESS checklist.
- If code and docs disagree, the code is the truth — fix the docs in the same commit.
- Keep entries terse: a decisions-log row is one line of what + why; prose belongs in PRODUCT; major-decision rationale belongs in DECISIONS.md.
- DECISIONS.md entries are never edited or silently overturned — supersede with a new entry carrying `Supersedes: D<n>`. The one allowed edit to an old entry: add a `**Superseded by**: D<m>` line under its title.
- Keep PROGRESS readable: when the session log (or decisions log) exceeds ~30 rows, archive all but the newest ~10 to `docs/archive/PROGRESS-<year>.md` at a phase boundary — never mid-task. DECISIONS.md is never archived or trimmed.

## Multi-writer rules

{{Only when multi-writer mode is on — delete otherwise. Keep the ownership rule and merge ritual verbatim; adapt the stale-claim window and DECISIONS layout line to what was chosen.}}

This repo has multiple concurrent writers ({{who: e.g. "2 humans + Claude Code agents on worktrees"}}). DECISIONS layout: {{"single file + renumber-on-merge" | "file-per-decision in docs/decisions/, DECISIONS.md is the index"}}.

- **Ownership rule**: you edit only your own workstream row in PROGRESS, your own session-log rows, TODO items you have claimed (`— 🔒 <who> (branch)`), and decisions you authored. Everything else is read-only outside the merge ritual. The main workstream row changes only via the merge ritual.
- **Doc-conflict axiom**: union, then reconcile — keep both sides' facts, then dedupe into the one correct home. Never resolve by discarding a side.
- **Merge ritual** (run by the human/orchestrator when a branch merges to main — agents never merge docs): fold the workstream row into main's row → renumber colliding D-IDs and fix links + index → keep both sides' log rows ordered by date → release claims, close shipped TODO items → run the check commands (nothing stays checked unverified) → commit `docs: merge <branch> living docs`.
- **Agents**: one worktree + branch per agent, one workstream row each; claims are assigned by the orchestrator up front, not grabbed concurrently.

## Commands

```bash
{{run command}}                # primary dev entry point
{{codegen command, if any}}
{{lint / analyze command}}
{{test command}}
```

## Hard rules

{{The project's non-negotiables — the kind of rule a reviewer would always flag. Typical kinds: layer boundaries ("nothing outside lib/data/ imports X"), domain invariants ("ledger is append-only; balance is derived — enforce in the domain layer with unit tests"), i18n/RTL requirements, codegen-before-done. Keep the two below verbatim.}}

- {{If design/ exists: Never hardcode a color, size, radius, duration, or curve — everything from the theme. When a design value is needed, read it from `design/tokens/*` and add it as a token first.}}
- Commit after each phase/feature with a descriptive message. Do not batch unrelated changes.
- Living docs — after EVERY completed task, before ending the turn: update docs/PROGRESS.md (status block, checklist, session log). If the task changed business behavior, requirements, or scope in any way — including when the user requests a business change mid-session — update docs/PRODUCT.md in the same turn (features, constraints, or Open Decisions table) and add a row to the PROGRESS.md decisions log. New ideas or deferred work go to docs/TODO.md immediately, never left in conversation. These files must always reflect reality; if code and docs disagree, fix the docs in the same commit.

## Current phase

Quick pointer only — `docs/PROGRESS.md` is the source of truth (phase definitions in `docs/KICKOFF_PLAN.md`). Update this line as phases complete.
Phase: 0 — not started.

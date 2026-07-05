---
name: lorekeeper
description: "Bootstrap or retrofit the living-docs way of working in any project: a CLAUDE.md operating contract, four living documents (PRODUCT / PROGRESS / TODO / DECISIONS) updated in the same turn as the work, a phased KICKOFF_PLAN worked one phase per session, and design-token integration. Use whenever the user starts a new project or repo, asks to 'set up CLAUDE.md', wants project documentation / an operating contract / session continuity, says docs are out of date or have drifted from the code, wants 'the way we work' / 'the FamilyHub workflow' in another repo, or asks to audit or sync project docs — even if they don't say 'lorekeeper' or 'living docs'. Trigger: /lorekeeper [init|adopt|check]"
---

# /lorekeeper — keeper of the project's living documentation

A project's intent, state, backlog, and rationale live in four small documents that are updated **in the same turn as the work** — so any future session (or any collaborator) can cold-start from the docs alone, and no settled question is ever re-litigated. Two axioms hold everything up:

1. **Every fact has exactly one home.** Link between docs; never duplicate content.
2. **If code and docs disagree, the code is the truth** — fix the docs in the same commit.

Extracted from FamilyHub, a real production project. If a repo of yours already runs lorekeeper maturely, treat it as the reference implementation whenever you need a real example of any file.

## The pieces

| Piece | Role | Template |
|---|---|---|
| `CLAUDE.md` (repo root) | The operating contract: identity, source-of-truth docs, deviations/overrides, the living-docs rules, commands, hard rules, current-phase pointer | `templates/CLAUDE.template.md` |
| `docs/PRODUCT.md` | WHAT & WHY — features + acceptance criteria, users/roles, constraints, NFRs, out-of-scope, Open Decisions table | `templates/PRODUCT.md` |
| `docs/PROGRESS.md` | WHERE — current status block, phase checklist, fine-grained decisions log, session log | `templates/PROGRESS.md` |
| `docs/TODO.md` | WHAT'S PARKED — Now / Next / Later / Ideas | `templates/TODO.md` |
| `docs/DECISIONS.md` | WHY (MAJOR) — numbered, append-only record of major decisions with By/Why/Consequences | `templates/DECISIONS.md` |
| `docs/KICKOFF_PLAN.md` | Phase definitions — one prompt block per phase, worked one phase per session in plan mode | `templates/KICKOFF_PLAN.md` |
| `design/` (optional) | Exported design system: `readme.md` entry point, `tokens/` canonical values, `ui_kits/` target screens, `guidelines/` motion/foundations | — (comes from a design export) |

## Usage

```
/lorekeeper           # infer the mode (see below)
/lorekeeper init      # bootstrap a new (or young) project
/lorekeeper adopt     # retrofit an existing codebase, backfilling honestly from git/code
/lorekeeper check     # audit docs ↔ code sync, fix drift
```

**Bare-mode inference** — pick the first that matches:
- All four living docs + CLAUDE.md with the living-docs sections exist → **check**.
- The repo has meaningful code or git history but the doc set is absent/partial → **adopt**.
- Otherwise (empty or near-empty repo) → **init**.
- Ambiguous (e.g. docs exist but predate the living-docs format) → ask, offering adopt as the default.

## Monorepos & workspaces

One doc set per **product**, not per package. A Cargo/pnpm/melos workspace that ships one product gets one `CLAUDE.md` + one `docs/` at the workspace root; per-crate/per-package detail lives as sections inside PRODUCT and hard rules inside CLAUDE.md. Only split into per-package doc sets when packages are genuinely independent products with independent lifecycles — and then each gets its own complete set (never a shared PROGRESS with mixed statuses).

## Multi-writer mode (opt-in)

Activate when more than one writer — humans, agents, or both — may have branches open at the same time. Ask during init/adopt ("how many people/agents may work on this concurrently?"); in adopt/check, `git shortlog -sn --since=3.months` showing multiple active authors is a cue to ask. Single-writer repos keep the simpler default format — don't add this structure speculatively.

**Third axiom (doc conflicts): union, then reconcile.** A merge conflict in a living doc is resolved by keeping both sides' facts, then deduplicating into the one correct home — never by discarding a side. Code-is-truth still arbitrates what's *real*; union-reconcile only governs how competing edits combine.

**Ownership rule.** Each writer edits only: its own workstream row, its own session-log rows, TODO items it has claimed, and decisions it authored. Everything else is read-only outside the merge ritual. Main's authoritative row changes only via the merge ritual.

**Structural changes** (installed in the templates when the mode is on):
- **PROGRESS status block → workstreams table**: one row per active workstream — `Workstream | Who | Branch | Last completed | Next action` — plus a **main** row that records only what has actually merged and been verified. The main row is the cold-start entry point.
- **Session log and decisions log** gain a `Who` column. Append-point conflicts are resolved mechanically: keep both rows, order by date.
- **TODO claims**: a picked-up item reads `- [ ] item — 🔒 <who> (branch)`. Stale claims (branch merged/deleted, or no commits for ~7 days — adaptable) are released during `check`.

**DECISIONS layout — decided by team size**:
- **≤2 concurrent writers** (e.g. you + one agent, mostly serial): keep the single `docs/DECISIONS.md`, plus the **renumber-on-merge rule** — on a D-number collision, the later-merged branch renumbers its entries to the next free numbers, fixes its own `→ D<n>` links and the index, in the merge commit.
- **≥3 concurrent writers, or agents routinely working parallel worktrees**: **file-per-decision** — entries live in `docs/decisions/D0014-short-slug.md` (zero-padded for sorting; in-text references stay `D14`), and `docs/DECISIONS.md` becomes the index only. Collisions become filename collisions git surfaces plainly; a rename fixes them. All existing `→ D<n>` links and CLAUDE.md references keep working because DECISIONS.md remains the entry point.
- **Escalation**: if two consecutive merges hit D-number collisions in single-file mode, migrate to file-per-decision (split entries into files, DECISIONS.md keeps only the index) — and record the migration itself as a decision.

**Merge ritual** — run when a branch merges to main (this is `check` scoped to a merge). In multi-agent setups the orchestrator or the human runs it; agents never merge docs themselves:
1. Fold the branch's workstream row into the main row; remove the workstream row if the stream is done.
2. Scan for duplicate D-IDs (or filename collisions) → later-merged renumbers, fixes its links + index.
3. Session/decisions logs: keep both sides' rows, order by date.
4. Release the branch's TODO claims; close items that shipped, noting where they landed.
5. Run the check commands — no box stays checked unverified.
6. Commit `docs: merge <branch> living docs`.

**Multi-agent specifics**: one worktree + branch per agent; each agent owns exactly one workstream row and works under the ownership rule (CLAUDE.md carries it, so every spawned agent inherits it); the orchestrator assigns TODO claims up front to prevent races rather than letting agents grab items concurrently.
## Mode: init

1. **Gather the facts** (ask the user only what you cannot infer from the repo):
   - Project name + one-line identity; 2–4 sentences of what it is.
   - Stack and the exact check commands (run, codegen, lint, test).
   - **How many people/agents may work concurrently?** >1 activates multi-writer mode and decides the DECISIONS layout (see the mode section above).
   - Is there an architecture reference doc? A design export? Copy them into `docs/` / `design/` if handed over.
   - Are build phases known yet? (If not, skip KICKOFF_PLAN — add it when a plan exists.)
   - The project's non-negotiables (domain invariants, layer rules, design rules) → become Hard rules.
2. **Instantiate the templates.** Fill `{{placeholders}}`, delete guidance lines marked `{{...}}`, keep the blockquote headers — they are what makes the system self-sustaining. If a `CLAUDE.md` already exists, merge the living-docs sections into it rather than overwriting; if an existing rule contradicts a living-docs rule, surface the conflict to the user instead of silently picking one.
3. **Seed DECISIONS.md.** Every choice made during setup (stack, architecture deviations, scope calls) is already a major decision — record them as D1, D2, … with `By: User (setup)`. Never leave it empty with a real decision in the air.
4. **Write the initial PROGRESS status block**: Last completed = "project bootstrapped", Verified = whatever check commands actually pass right now, Next action = Phase 0 (or the first real task).
5. **Commit** — `docs: bootstrap living-docs working system`.

**Done when**: all four docs + CLAUDE.md exist and validate against the Definition of done below.

## Mode: adopt

Same as init, plus honest backfilling — the danger here is fabricated history:

1. Read the repo first: README, git log, code structure, existing docs.
2. **PROGRESS**: reconstruct a phase checklist from git history (group commits into completed milestones, cite commit hashes). Mark the section "reconstructed from git history on <date>". The session log starts today — do not invent past rows.
   - **Scale rule**: for histories over ~100 commits, reconstruct at milestone granularity only (releases, merges, big features) — roughly 5–15 checklist entries, not one per commit. The goal is orientation, not archaeology.
3. **DECISIONS**: harvest decisions that are *evident in the code* (chosen framework, layer boundaries, notable dependencies). Where the rationale is unknown, write `**Why**: unknown — reconstructed; supersede when the real rationale surfaces.` Never invent a why.
4. **TODO**: sweep `TODO`/`FIXME`/`HACK` comments and open issues into the right sections; ask the user what's in their head for Now/Next.
5. **PRODUCT**: describe what the code *actually does* today (that's the ✅ set), then ask the user for the intended feature set (the 🔜 set) and open questions (the Open Decisions table).
6. Add the living-docs sections to `CLAUDE.md` (merge, don't clobber) and commit.

**Done when**: the Definition of done passes AND every reconstructed section is explicitly marked as reconstructed, with no invented rationale or session rows.

## Mode: check

Audit, then fix — the docs must reflect reality by the end of the turn. If the working tree has uncommitted changes, note it in the report and audit against the working tree (it is the most current truth), but don't mix the drift fixes into the user's uncommitted work — commit the doc sync separately.

1. PRODUCT's ✅/🔜 markers vs PROGRESS's checklist — they must agree.
2. PROGRESS "Current status" vs recent git log — is "Last completed" actually the last thing that shipped?
3. CLAUDE.md's "Current phase" line vs PROGRESS.
4. Checked boxes that were never verified → run the project's check commands; uncheck anything that fails.
5. TODO items that have actually shipped → close them, note where they landed.
6. DECISIONS entries contradicted by current code → add a superseding entry (never edit or delete the old one), and add the back-pointer line to the superseded entry (see Amendment rule).
7. Session-log size → apply the archival rule if it's due (see Growth control).
8. **Multi-writer repos only**: scan for duplicate D-IDs (or `docs/decisions/` filename collisions) → renumber per the merge ritual; sweep stale TODO claims; verify each workstream row's branch still exists (`git branch -a`) — remove rows for dead branches after folding anything real into main's row.
9. Report, fix (code is truth), commit `docs: sync living docs with reality`.

**Drift report format** (keep it scannable):

```
## Drift report — <date>
| # | Where | Drift | Fix applied |
|---|---|---|---|
| 1 | PROGRESS §Phase 2 | box checked but tests fail (3 red) | unchecked; added TODO Now item |
✅ In sync: <the areas that checked out clean>
```

An empty table with the ✅ line is a valid (and good) outcome — say so explicitly rather than inventing drift.

## The rules that make it work

Install these via the CLAUDE.md template — they are the system. Verbatim unless marked adaptable:

- **Same-turn updates (the hard rule).** After EVERY completed task, before ending the turn: update PROGRESS (status block, checklist, session log). Business/scope changes also update PRODUCT + a PROGRESS decisions-log row. New ideas or deferred work go to TODO immediately — never left in conversation.
- **One home per fact.** PRODUCT owns the what/why prose; PROGRESS owns status; TODO owns parked work; DECISIONS owns major rationale. A decisions-log row that records a major decision links `→ D<n>` instead of restating the why.
- **Major-decision definition** (any of): changes architecture/stack/a pattern rule (incl. new dependencies) · changes business rules or user-facing behavior · deviates from the blueprint or design export · closes a PRODUCT open decision · an explicit user directive. Majors get a numbered DECISIONS.md entry **in the same turn**, with By/Decision/Why/Consequences.
- **Append-only decisions, with one permitted amendment.** DECISIONS entries are never edited or silently overturned — supersede with a new entry that references the old one (`Supersedes: D<n>`). The single allowed edit to an existing entry is adding a `**Superseded by**: D<m>` line under its title, so a reader landing on a stale entry is redirected forward without reading the whole file. Before revisiting any settled approach, read its entry.
- **Verify before checking.** Never check a PROGRESS box without running the check commands / confirming the artifact exists. Unverified stays unchecked.
- **Terse entries.** A decisions-log row is one line of what + why. A session-log row is one row per session (amend it as the session continues), not per micro-task. Prose belongs in PRODUCT; major rationale in DECISIONS.
- **Session start ritual.** Read the PROGRESS status block (it names the next action) → skim TODO "Now" + the DECISIONS index → open PRODUCT for the feature being touched.
- **Session habits** (KICKOFF_PLAN): one phase per session, plan mode first, verify + commit at phase end, `/clear` between phases (CLAUDE.md carries context forward). Keep CLAUDE.md's "Current phase" pointer line updated.

## Growth control

Living docs must stay small enough to actually be read at session start:

- **Session log**: when it exceeds ~30 rows, move all but the newest ~10 to `docs/archive/PROGRESS-<year>.md` and leave one line: `Older sessions: docs/archive/PROGRESS-<year>.md`. Do this during a `check`, or opportunistically at a phase boundary — never mid-task.
- **Decisions log (PROGRESS)**: same treatment at the same threshold. DECISIONS.md itself is **never** archived or trimmed — the index keeps it navigable.
- **TODO Ideas**: prune dead ideas with the user during `check`; deleting an idea is fine (it was never a commitment), closing a Now/Next item is not — note where it landed.

## Design-system integration (when a design export exists)

- `design/` at the repo root; `design/readme.md` is the entry point; `design/tokens/*` are **canonical** — the app's theme values are translated from them, never invented.
- Hard rule (adapt wording to the stack): *never hardcode a color, size, radius, duration, or curve — everything from the theme; when a new design value is needed, read it from `design/tokens/*` and add it as a token first.*
- Optionally wrap the design system as a project skill in `.claude/skills/<project>-design/` so prototypes and new screens stay on-brand (FamilyHub does this).
- Respect reduced motion; keep an honest-simulation stance — never fabricate what has no data source.

## Definition of done (init & adopt)

Before committing, verify all of these — fix anything that fails rather than shipping it:

- [ ] No `{{placeholder}}` or guidance line survives in any instantiated file.
- [ ] All four blockquote headers are intact (they carry the self-sustaining rules).
- [ ] DECISIONS.md has ≥1 entry and its index matches the entries below it.
- [ ] PROGRESS "Verified" reflects check commands that were **actually run** this turn (or says "not yet run" honestly).
- [ ] PRODUCT ✅/🔜 markers agree with the PROGRESS checklist.
- [ ] CLAUDE.md's doc table, update-trigger table, and hard rules are present (merged, not clobbered, if CLAUDE.md pre-existed).
- [ ] Every file the docs reference actually exists (no invented `docs/ARCHITECTURE.md` or `design/` pointers).
- [ ] Multi-writer mode, if on: workstreams table present, DECISIONS layout matches the declared writer count, ownership rule + merge ritual installed in CLAUDE.md.

## What to adapt vs what to keep

**Keep verbatim**: the two axioms (three in multi-writer mode), the four-doc split and their blockquote headers, the update-trigger table, the major-decision definition, append-only DECISIONS (+ the single back-pointer amendment), verify-before-check, the same-turn hard rule, and — in multi-writer mode — the ownership rule and merge ritual.

**Adapt per project**: commands, hard rules content, deviations section (only if a blueprint exists), phases, the design section (only if an export exists), doc file *contents* — never the split itself. Resist adding a fifth doc; if a fact has no home, it almost always belongs in PRODUCT.

# {{PROJECT_NAME}} — Progress

> **Single source of truth for where the build stands.** Update after every
> completed task per the living-docs rule in CLAUDE.md. Phase definitions
> live in docs/KICKOFF_PLAN.md; business scope in docs/PRODUCT.md.

## Current status

{{Single-writer (default):}}
- **Last completed**: {{the most recent completed unit of work, with its → D<n> links; a new reader should understand what just shipped from this bullet alone}}
- **Verified**: {{what the check commands actually said, with counts and date — e.g. "lint 0 issues · tests 42/42 green (2026-07-05)". Never claim green without running them}}
- **Next action**: {{the single concrete next step; this line is the cold-start entry point for the next session}}

{{Multi-writer mode: replace the block above with this table. The **main** row records only merged + verified work and is the cold-start entry point; each writer owns exactly one other row and never edits anyone else's (ownership rule in CLAUDE.md). Rows for merged/dead branches are folded into main via the merge ritual.}}

| Workstream | Who | Branch | Last completed | Next action |
|---|---|---|---|---|
| **main** | — | main | {{merged + verified work only, with dates}} | {{next thing to merge or start}} |
| {{stream}} | {{human/agent}} | {{branch}} | {{…}} | {{…}} |

## Phase checklist

{{One subsection per phase from docs/KICKOFF_PLAN.md. Mark the heading ✅ only when every box is checked and verified; cite the commit. Boxes are outcomes, not intentions.}}

### Phase 0 — {{title}} (commit `{{hash}}` when done)
- [ ] {{concrete, verifiable outcome}}
- [ ] {{…}}

## Decisions log

> Fine-grained session decisions. MAJOR decisions (architecture, business
> rules, deviations, user directives) live in **docs/DECISIONS.md** — new
> rows for those link `→ D<n>` instead of restating the rationale.

| Date | Decision | Why |
|---|---|---|
| {{YYYY-MM-DD}} | {{one line of what}} | {{one line of why, or → D<n>}} |

{{Multi-writer mode: both this table and the session log gain a `Who` column as the second column. Append-point merge conflicts are resolved mechanically: keep both sides' rows, order by date.}}

## Session log

{{One row per session — amend today's row as the session continues, don't add a row per micro-task. When this table exceeds ~30 rows, move all but the newest ~10 to docs/archive/PROGRESS-<year>.md and leave a one-line pointer — do it at a phase boundary or during /lorekeeper check, never mid-task. Same rule for the decisions log above.}}

| Date | Phase | What was done | Follow-ups |
|---|---|---|---|
| {{YYYY-MM-DD}} | {{phase or "docs"/"backlog"}} | {{terse summary incl. verification results}} | {{what the next session should pick up}} |

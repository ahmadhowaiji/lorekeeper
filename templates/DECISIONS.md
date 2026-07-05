# {{PROJECT_NAME}} — Major Decisions Record

> **The WHY ledger, across sessions.** Every MAJOR decision — made by the
> user or by Claude in any session — gets a numbered entry here in the
> same turn it is made, so no future session re-litigates a settled
> question. Fine-grained session choices stay in docs/PROGRESS.md's
> decisions log; when a log row records a major decision it links here
> (`→ D<n>`) instead of restating the rationale.
>
> **Major means any of**: changes the architecture, stack or a pattern
> rule (incl. new dependencies) · changes business rules or user-facing
> behavior · deviates from the blueprint or the design export · closes a
> PRODUCT.md open decision · an explicit user directive.
> Before overturning an entry, read it — then supersede it with a new
> entry carrying `Supersedes: D<n>` (never edit history). The ONE allowed
> edit to an old entry: add a `**Superseded by**: D<m>` line under its
> title, so a reader landing on it is redirected forward.
> {{Multi-writer mode — layout is decided by writer count (see CLAUDE.md):
> ≤2 concurrent writers keep this single file plus the renumber-on-merge
> rule (on a D-number collision, the later-merged branch renumbers its
> entries to the next free numbers and fixes its own → D<n> links and the
> index, in the merge commit). ≥3 writers or parallel agent worktrees:
> entries move to docs/decisions/D0014-short-slug.md (zero-padded; in-text
> references stay D14) and this file keeps only the Index.}}

## Index

| # | Date | Decision | By |
|---|------|----------|----|
| D1 | {{YYYY-MM-DD}} | {{one-line decision}} | {{User / Claude / User + Claude}} |

---

## D1 — {{Decision title}} ({{YYYY-MM-DD}})
{{**Superseded by**: D<m> — add this line (the only permitted edit) when a later entry overturns this one.}}
**By**: {{User / Claude / User + Claude — and "(setup)" for bootstrap-time decisions}}.
{{**Supersedes**: D<n> — only when this entry overturns an earlier one.}}
**Decision**: {{the concrete rule or choice, stated so it can be enforced}}.
**Why**: {{the rationale — the part that stops future re-litigation. In adopt
mode, if unknown: "unknown — reconstructed; supersede when the real
rationale surfaces"}}.
**Consequences**: {{what this obligates or forecloses going forward}}.

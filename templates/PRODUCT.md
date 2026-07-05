# {{PROJECT_NAME}} — Product Source of Truth

> Business & requirements document. Derived from CLAUDE.md,
> docs/KICKOFF_PLAN.md{{, the design export (`design/`), and the implemented
> code — trim to what exists}}. **Keep in sync per the living-docs rule in
> CLAUDE.md.**

## What the app is

{{One tight paragraph: what it does, for whom, and its defining quality.
Bold the phrases that carry identity.}}

## Users & roles

| Role | Demo persona | What they do | Surface |
|---|---|---|---|
| {{role}} | {{persona name}} | {{their jobs, comma-separated}} | {{the screens/areas they see}} |

## Features & acceptance criteria

Status: ✅ implemented, 🔜 planned phase, per docs/PROGRESS.md.

{{One numbered subsection per feature area. Every behavior line carries a
✅/🔜 marker that must agree with the PROGRESS checklist. End each area
with acceptance criteria — the falsifiable statements a reviewer can test.}}

### 1. {{Feature area}}
- ✅/🔜 {{behavior, with enough precision to implement from}}
- AC: {{falsifiable acceptance criteria — "X never happens", "Y produces Z exactly when…"}}

## Platform & constraints

- {{platforms, minimum versions, offline expectations, honest-simulation notes ("X is mocked behind a port — never pretend it's real")}}

## Non-functional requirements

- {{performance, accessibility, localization/RTL, privacy — only ones you'll actually enforce}}

## Out of scope (V1)

- {{explicit non-goals, so nobody builds them by accident; note what would reopen them}}

## Open Decisions

{{Questions that block or shape features but aren't settled. When one
resolves: move the answer into the feature text above, add a DECISIONS.md
entry, link it from the PROGRESS decisions log.}}

| # | Question | Options / leaning | Blocking? |
|---|---|---|---|
| 1 | {{the open question}} | {{options and current leaning}} | {{what it blocks, or "no"}} |

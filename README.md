# lorekeeper

**Living documentation for Claude Code projects — docs that never drift from the code.**

A [Claude Code skill](https://docs.claude.com/en/docs/claude-code/skills) that installs a lightweight documentation system in any repo: four small living documents plus a `CLAUDE.md` operating contract, all updated **in the same turn as the work**. Any future session — or any collaborator, human or agent — can cold-start from the docs alone, and no settled question is ever re-litigated.

Two axioms hold everything up:

1. **Every fact has exactly one home.** Link between docs; never duplicate content.
2. **If code and docs disagree, the code is the truth** — fix the docs in the same commit.

## The four documents

| File | Owns |
|---|---|
| `docs/PRODUCT.md` | **WHAT & WHY** — features + acceptance criteria, users/roles, constraints, out-of-scope, open decisions |
| `docs/PROGRESS.md` | **WHERE** — current status, phase checklist, decisions log, session log |
| `docs/TODO.md` | **WHAT'S PARKED** — Now / Next / Later / Ideas |
| `docs/DECISIONS.md` | **WHY (MAJOR)** — numbered, append-only record of major decisions with By/Why/Consequences |

Plus `CLAUDE.md` (the operating contract that installs the rules) and an optional `docs/KICKOFF_PLAN.md` (phase definitions, worked one phase per session).

## Install

Clone into your Claude Code skills directory — personal:

```bash
git clone https://github.com/ahmadhowaiji/lorekeeper.git ~/.claude/skills/lorekeeper
```

…or per-project:

```bash
git clone https://github.com/ahmadhowaiji/lorekeeper.git .claude/skills/lorekeeper
```

## Usage

```
/lorekeeper           # infers the mode from the repo's state
/lorekeeper init      # bootstrap a new (or young) project
/lorekeeper adopt     # retrofit an existing codebase, backfilling honestly from git history
/lorekeeper check     # audit docs ↔ code sync and fix drift
```

`adopt` is deliberately paranoid about fabricated history: reconstructed sections are marked as reconstructed, unknown rationale is recorded as unknown, and the session log never invents past rows.

## What makes it hold together

- **The same-turn hard rule** — after every completed task, before the turn ends, the docs are updated. Nothing important is left floating in conversation.
- **Append-only decisions** — `DECISIONS.md` entries are never edited or silently overturned; they're superseded by new entries with back-pointers, so a reader landing on a stale entry is redirected forward.
- **Verify before checking** — no progress box gets checked without the check commands actually passing.
- **Growth control** — session logs archive past ~30 rows so the docs stay small enough to actually read at session start.
- **Design-token integration** — when a design export exists, its tokens are canonical; theme values are translated from them, never invented.

## Multi-writer mode

For repos with multiple humans, multiple agents (e.g. parallel Claude Code worktrees), or both:

- The status block becomes a **workstreams table** — one row per writer, plus an authoritative `main` row that records only merged, verified work.
- An **ownership rule**: each writer edits only its own row, its own log entries, its claimed TODO items, and its authored decisions.
- **TODO claims** (`— 🔒 who (branch)`) with stale-claim sweeping.
- A **merge ritual** that reconciles docs when a branch lands on main.
- **DECISIONS layout scales with team size**: ≤2 concurrent writers keep a single file with a renumber-on-merge rule; ≥3 writers (or parallel agent worktrees) switch to file-per-decision ADR style, with `DECISIONS.md` remaining as the index so every existing `→ D<n>` link keeps working.

Multi-writer mode is opt-in — solo repos keep the simpler format.

## Repo layout

```
lorekeeper/
├── SKILL.md               # the skill: modes, rules, multi-writer support
└── templates/             # the six document templates the skill instantiates
    ├── CLAUDE.template.md
    ├── PRODUCT.md
    ├── PROGRESS.md
    ├── TODO.md
    ├── DECISIONS.md
    └── KICKOFF_PLAN.md
```

## License

[MIT](LICENSE)

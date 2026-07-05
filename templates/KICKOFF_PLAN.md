# {{PROJECT_NAME}} — Claude Code Kickoff Plan

Repo preparation (before starting work):

```
{{project}}/
├── CLAUDE.md                        # the operating contract
├── docs/
│   ├── {{ARCHITECTURE_DOC}}.md      # architecture reference, if any
│   ├── PRODUCT.md · PROGRESS.md · TODO.md · DECISIONS.md
│   └── KICKOFF_PLAN.md              # this file
├── design/                          # the design export, if any
└── .claude/skills/                  # project skills (e.g. the design skill)
```

Work one phase per session. Start each phase in **plan mode**, review the
plan, then let it execute. Commit at the end of each phase. Run `/clear`
between phases (CLAUDE.md carries the context forward).

---

{{One section per phase. The blockquote IS the prompt handed to the phase
session — write it as instructions: what to read first, what to build, what
NOT to build yet, and how it will be verified. Phases added later (scope
changes) cite the DECISIONS entry that added them.}}

## Phase 0 — {{title}}

> Read CLAUDE.md{{, the blueprint sections that apply, design/ entry points}}. Then:
> 1. {{step}}
> 2. {{step}}
> Do NOT {{the tempting thing that belongs to a later phase}}. Run {{check commands}} and make them pass.

Verify: {{how a human confirms this phase beyond the check commands}}.

## Phase 1 — {{title}}

> {{…}}

---

## Session habits

- Plan mode first for every phase; interrupt and correct the plan before execution.
- After each phase: run the check commands, review the diff yourself, commit.
- If a session drifts from the blueprint or CLAUDE.md, point it back at the relevant section — don't hand-fix silently, or it will drift again.
- Keep CLAUDE.md's "Current phase" line updated; record any mid-build decision in the living docs immediately.

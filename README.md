# Lightweight Agent Workflow

A minimal engineering workflow blending `pstack` and `mattpocock/skills`.

## Directory Layout

```text
lightweight-agent-workflow/
├── AGENTS.md                                           # Always-on root rules (workflow entry + delegation contract + bilingual sync)
├── GLOSSARY.md                                         # Domain glossary (read on demand, maintained as needed during /align)
├── .tasks/
│   └── 0000-template.md                                # Temporary task-state template for complex/cross-session/multi-agent work (delete when done)
├── docs/
│   └── adr/
│       └── 0000-template.md                            # Minimal ADR template (append-only, read on demand)
└── skills/
    ├── align/SKILL.md                                  # Phase 1: explore, restate assumptions, capped follow-up questions, lock acceptance criteria
    ├── implement/SKILL.md                              # Phase 2: vertical slices, default preferences and hard red lines, strategy circuit breaker, full independent acceptance
    ├── orchestrate/SKILL.md                            # On-demand coordination: enable manually only for 2+ parallel subagents or cross-slice dependencies
    ├── wrap-up/SKILL.md                                # Phase 3: clean the diff, re-verify after changes, settle repeat lessons, remove temporary task files
    ├── principle-minimize-reader-load/SKILL.md         # Retained from pstack (read on demand in the flow + callable manually)
    ├── principle-redesign-from-first-principles/SKILL.md # Retained from pstack (strictly manual or triggered after human confirmation)
    ├── how/SKILL.md                                    # From pstack: explain how a subsystem works (architecture, runtime flow, ownership)
    ├── why/SKILL.md                                    # From pstack: explain design rationale and trade-offs (cited)
    └── teach/SKILL.md                                  # From pstack: weave how + why into one plain explanation
```

## Task Grading and On-Demand Activation

- **Small fix within a few dozen lines of a single file**: make the change directly in the main conversation and run the existing tests; skip all skills.
- **Regular single-session cross-file task**: trigger `/align` → `/implement` → `/wrap-up` in order (no `.tasks/` file needed, no `/orchestrate` needed).
- **Cross-session or 2+ parallel subagent task**: at the end of `/align`, persist `.tasks/<task-id>.md`; trigger `/orchestrate` on demand to coordinate subagents and worktrees; finally run `/wrap-up` to merge, clean up, and delete the temporary task file.

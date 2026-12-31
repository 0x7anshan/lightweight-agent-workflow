# Lightweight Agent Workflow (v2)

A minimal engineering workflow blending `pstack`, `mattpocock/skills`, and cross-agent delegation practices. Core design: **constrain outcomes, permissions, and evidence; progressively open up the implementation process** — zero long-term documentation drift, minimal context footprint, and support for cross-session and multi-subagent collaboration (works on Codex, Pi, T3 Code, Cursor, Claude Code).

## Directory Layout

```text
lightweight-agent-workflow/
├── AGENTS.md                                           # Always-on root rules (verification commands + general delegation contract only, no business knowledge)
├── GLOSSARY.md                                         # Domain glossary (read on demand, maintained during /align)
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
    └── teach/SKILL.md                                  # From pstack: run how + why and weave them into one plain explanation
```

## Quick Setup

1. **Project root**: copy `AGENTS.md`, `GLOSSARY.md`, `docs/adr/`, and `.tasks/0000-template.md` into the project root; replace the placeholder commands in `AGENTS.md` with real commands, and add `.tasks/*` and `!.tasks/0000-template.md` to `.gitignore` (to avoid committing temporary task state by mistake).
2. **Skills directory**: copy the 9 directories under `skills/` into your tool's skills directory (global or project level):
   - Codex / common standard: `.agents/skills/` or `~/.codex/skills/`
   - Pi: `~/.pi/agent/skills/` or project `.pi/skills/`
   - Claude Code: `.claude/skills/` or `~/.claude/skills/`
   - Cursor: `.cursor/skills/`
3. **Cross-tool note**: all 9 skills set `disable-model-invocation: true`, so they cost zero context at rest. When the flow references `principle-*`, it reads the file directly (Read) rather than nesting a slash command, ensuring identical behavior on T3 Code, Codex, Pi, Claude Code, and Cursor.

## Task Grading and On-Demand Activation

- **Small fix within a few dozen lines of a single file**: make the change directly in the main conversation and run the existing tests; skip all skills.
- **Regular single-session cross-file task**: trigger `/align` → `/implement` → `/wrap-up` in order (no `.tasks/` file needed, no `/orchestrate` needed).
- **Cross-session or 2+ parallel subagent task**: at the end of `/align`, persist `.tasks/<task-id>.md`; trigger `/orchestrate` on demand to coordinate subagents and worktrees; finally run `/wrap-up` to merge, clean up, and delete the temporary task file.

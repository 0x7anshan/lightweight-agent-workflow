---
name: implement
description: Based on the confirmed acceptance checklist, deliver development through vertical slices, default engineering preferences, hard red lines, and full independent acceptance.
disable-model-invocation: true
---

Proceed with development strictly based on the confirmed acceptance checklist (in the current session or `.tasks/<task-id>.md`). Before starting, record the task's baseline commit `Base SHA` (`git rev-parse HEAD`; reuse it if already in the task file).

## 1. Vertical Slices and Executable Verification (default preference, adapt to the task)
- Advance item by item through the acceptance checklist, prioritizing the smallest end-to-end vertical path first, avoiding laying out changes across many unrelated layers at once.
- Prefer test-first "red then green"; for tasks not suited to strict red-green TDD (UI tweaks, exploratory prototypes, or behavior-preserving refactors), use "behavior comparison before/after the change" or a clear executable end-to-end verification command instead.
- After each slice passes, keep a clean local Git checkpoint; if using `.tasks/<task-id>.md`, tick the corresponding progress.
- When delegating an independent slice to a subagent (e.g. Pi / DeepSeek), strictly follow the "General Delegation Contract" in `AGENTS.md`.

## 2. Default Engineering Preferences vs Hard Red Lines
- **Default engineering preferences** (follow unless there is good reason not to):
  - **Subtract Before You Add**: clean up dead code, redundant checks, and hollow references directly touched by this change; do not do unrelated cleanup outside the task scope.
  - **Minimal Change (Laziness Protocol)**: consolidate duplicate decisions to a single source, implement only the behavior required by the acceptance checklist, and do not write speculative defensive code, parsers, or unnecessary abstractions.
- **Hard red lines** (absolutely must not violate):
  - Never relax acceptance criteria without requirement justification just to get a green light, never loosen existing test expectations, and never silently swallow exceptions with `try/catch` (only when this requirement explicitly changes old behavior may the corresponding test expectations be updated in sync, with an explicit explanation).
  - Never fabricate, omit, or verbally replace real command execution results.

## 3. Read Independent Principles on Demand (no full pre-reading in advance)
- **When self-reviewing the diff after writing**: if this change spans multiple files, adds helper/wrapper functions, or introduces new state, proactively read `principle-minimize-reader-load/SKILL.md` in the same-level directory and use it to tighten pass-through layers with no independent semantics and mutable state scopes; skip for single-file small fixes.
- **When hitting a structural dead end (key human stop-loss gate)**: if you find a new requirement can only be squeezed into the old structure by patching everywhere and adding special cases, stop first and explain why to the user; **only after explicit user consent** may you read `principle-redesign-from-first-principles/SKILL.md` and start the redesign.

## 4. Strategy-Switch Circuit Breaker
- When the same error still fails after 2 consecutive fixes using the same approach, **immediately stop similar patches**, switch to read-only root-cause investigation, re-locate the problem, and try a different strategy.
- Only when the root cause is still unclear, a switched strategy fails again, or stage-one assumptions must be overturned, pause and report the precise root cause and options to the user.

## 5. Full Independent Acceptance Gate and Layered Evidence Delivery
- **Small single-file change**: compare item by item against the acceptance checklist directly in the main session, attaching the actually executed verification commands and real output.
- **Multi-file or core-logic change**: before reporting completion, spawn a **read-only independent acceptance subagent** (or ask the user to open a clean new session / switch to a heterogeneous model), passing only four items: "acceptance checklist + full change based on `Base SHA` (`git diff <Base SHA>` and `git status --short` covering committed, staged, and untracked files) + verification commands", without the development conversation.
- **Layered acceptance evidence**:
  - `Blocking` (blocks delivery): accept only findings accompanied by an exact reproduction command and real failure output; all `Blocking` items must be fixed and re-verified.
  - `Unverified Risk` (unreproduced risk notice): limited to high-risk logic suspicions that cannot be directly reproduced in the current environment (e.g. concurrency races or security boundaries), listed separately at the end for human confirmation, not mixed with verified failures, and no pure style/naming nitpicks.
- After independent acceptance fully passes, summarize the final delivery result and command evidence to the user.

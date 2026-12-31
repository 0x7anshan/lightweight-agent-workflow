---
name: align
description: Align requirements, domain vocabulary, high-cost decisions, and executable acceptance criteria before writing code.
disable-model-invocation: true
---

Before writing or modifying any code, complete requirements alignment strictly in the following three steps:

## 1. Explore and Restate (do not ask questions or propose solutions directly)
- First read the relevant code files; never ask the user facts that can be verified from the codebase.
- If the repository has a `GLOSSARY.md`, read it to align business terminology.
- Only when this requirement touches storage, authentication, core architecture, or external integration boundaries, list the filenames in `docs/adr/` and read only 1–2 directly related ones on demand; do not pre-read all of them.
- Briefly restate in your own words:
  1. The user's core goal and the problem to solve;
  2. The scope explicitly out of bounds this time (Non-goals);
  3. Default assumptions based on the current state (you must separate "facts verified from code" from "personal inference").

## 2. Capped Follow-up Questions and On-the-fly Capture (only high-cost decisions)
- Ask only about unresolved forks that affect "user-visible behavior" or have "high rework cost"; decide purely internal implementation details, naming style, and low-cost reversible choices yourself, and do not ask the user.
- Ask only 1 question at a time, and include your recommended option and the direct consequence of each option.
- If the user says "go with the recommendation" or asks to skip, stop asking immediately, record the remaining decisions as default assumptions, and proceed to step 3.
- During follow-up, only when one of the following two conditions is met, capture it on the spot after user confirmation (daily small features are never recorded):
  - A core business term prone to confusion was settled → append 1 definition line to `GLOSSARY.md`;
  - An architectural/technical trade-off was decided whose future reversal cost is extremely high and whose reason isn't visible from code alone → create a numbered ADR following `docs/adr/0000-template.md` (filename should directly state the conclusion).

## 3. Lock the Executable Acceptance Checklist (key human stop-loss gate)
- Output a minimal acceptance checklist covering:
  1. "input/action → observable result" for the core scenario;
  2. At least one key boundary or error scenario;
  3. Existing behavior that must not break;
  4. A specific verification method for each item (executable command, expected output, or observable state).
- **Task state persistence rules**:
  - Simple single-session task: keep it in the current conversation only; create no file.
  - Complex task expected to span sessions, involve multiple parallel subagents, or take a long time: create a temporary file `.tasks/<task-id>.md` following `.tasks/0000-template.md`, recording the current `git rev-parse HEAD` as `Base SHA`.
- **Wait for the user to explicitly confirm the acceptance checklist** before entering `/implement` or `/orchestrate`.

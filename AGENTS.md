# AGENTS.md

## Verification Commands (kept consistent between local and CI)
- Full test suite: `[fill in test command, e.g. npm test / pytest / go test ./...]`
- Types and lint: `[fill in check command, e.g. npm run check]`
- Local runtime verification: `[fill in start or end-to-end verification command]`

## General Delegation Contract (followed when the main Agent assigns work to Pi / DeepSeek or other subagents)
When dispatching tasks to subagents, never just forward vague requirements or dump the entire chat history; you must explicitly provide the following four items:
1. **Scope and isolation**: list the whitelist of files/directories allowed to change and the areas forbidden to touch; when multiple tasks run in parallel or change risk is high, an independent `git worktree` must be used.
2. **Role and bottom line**: explicitly declare "read-only investigation/verification" or "restricted write". Write-mode must make minimal changes, must not write speculative defensive code, and must never loosen existing tests without justification just to get a green light; read-only mode must not modify files, and Blocking conclusions must include real commands and output.
3. **Executable completion signal**: give subagents a verification command they can run directly locally and clear pass criteria.
4. **Compressed report-back and circuit breaker**: require subagents to return only four items — status (`PASS` / `BLOCKED` / `FAILED`), list of changed files, verification command and real output, unresolved risks; after the same strategy fails 2 times in a row, first switch to a different investigation approach; if still unable to proceed, immediately return `BLOCKED` to the main Agent; never expand the scope of changes on your own.

## Delegation Boundaries
- Suitable for delegation (e.g. Codex → Pi/DeepSeek): independent vertical-slice implementation with extremely clear verification commands, large-scale read-only code retrieval and information summarization, rule-clear batch modifications and test additions.
- Keep in main Agent: complex root-cause analysis, tricky concurrency issues, tiny single-file changes, task progress coordination, and final cross-model independent acceptance review.

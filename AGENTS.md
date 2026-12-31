# AGENTS.md

## Workflow Entry
Before writing code, go through `/align` → `/implement` → `/wrap-up` in order; enable `/orchestrate` on demand for parallel subagents or cross-slice dependencies.

## Delegation Contract
When dispatching a task, send only these four contract items:
1. **Scope and isolation**: list the whitelist of files/directories allowed to change and the areas forbidden to touch; for parallel tasks or high change risk, an independent `git worktree` is mandatory.
2. **Role and bottom line**: explicitly declare "read-only investigation/verification" or "restricted write". Write-mode makes minimal changes, writes no speculative defensive code, and never loosens existing tests without justification to get a green light; read-only mode never modifies files, and Blocking conclusions include real commands and output. No mode may fabricate, omit, or verbally substitute real command results.
3. **Executable completion signal**: give the subagent a verification command it can run directly locally, with clear pass criteria.
4. **Compressed report-back and circuit breaker**: require the subagent to return only four items — status (`PASS` / `BLOCKED` / `FAILED`), list of changed files, verification command and real output, unresolved risks; after the same strategy fails 2 times in a row, switch to read-only root-cause investigation; if still blocked, immediately return `BLOCKED` to the main Agent without widening the scope.

## Delegation Boundaries
- Suitable for delegation: independent vertical-slice implementation with very clear verification commands, large-scale read-only code search and summarization, rule-clear batch edits and test additions.
- Keep in the main Agent: complex root-cause analysis, tricky concurrency issues, tiny single-file edits, task progress coordination, and final cross-model independent acceptance review.

## Bilingual Sync
The repo uses `zh-cn` as the Chinese source and `main` as the English mirror. Every edit to docs or skills in `zh-cn` must be mirrored as an English translation into `main`, committed and pushed on both branches together; edits made only in `main` must likewise be written back to `zh-cn`.

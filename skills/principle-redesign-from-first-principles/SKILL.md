---
name: principle-redesign-from-first-principles
description: Use only after explicit user invocation or clear consent. When a new requirement cannot fit naturally into the old structure, abandon patch-style integration and redesign from first principles.
disable-model-invocation: true
---

# Redesign from First Principles

When onboarding a new requirement, if you find it can only be squeezed into the old design by adding flags, special-case branches, or compatibility patches everywhere, stop patching and instead re-integrate from first principles.

## Preconditions (all must be met)
1. **Explicit user consent obtained**: never trigger a large-scale refactor on your own during ordinary feature development or bug fixing.
2. **Existing behavior protection net in place**: before refactoring, confirm that the "existing behavior that must not break" locked in stage one has executable verification tests or behavior-comparison baselines.

## Design Principles
1. **Assume the new requirement existed from day one**: temporarily set aside historical baggage and think about what the core data structures, module boundaries, and interfaces should have looked like if this requirement had been in scope when the system was first designed.
2. **Subtractive refactoring**: unify old and new requirements under a simpler abstraction or data structure, deleting redundant branches and compatibility layers created by historical patches, rather than starting a parallel set of logic beside the old architecture.
3. **Small-step migration with verification**: switch the core structure and callers first, pass all existing behavior verification and new acceptance criteria, then thoroughly remove obsolete old interfaces in the same wave of commits.

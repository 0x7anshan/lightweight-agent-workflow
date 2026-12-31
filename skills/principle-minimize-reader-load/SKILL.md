---
name: principle-minimize-reader-load
description: Read on demand when reviewing or tidying hard-to-follow code. Quantify call-layer depth and mutable state burden, fold pass-through layers with no independent semantics, and tighten state scopes.
disable-model-invocation: true
---

# Minimize Reader Load

Reader Load is the cognitive cost a human or the next-round Agent must pay to understand a piece of code. It is determined by two independent dimensions: **the number of call layers that must be traversed from question to answer**, and **the number of hidden or mutable state items that must be held in mind simultaneously**. When reviewing a diff or tidying code, tighten complexity according to the following default principles (without breaking reasonable module boundaries):

1. **Fold pass-through layers without independent semantics**
   - Single-caller wrapper functions and pure pass-through methods that only forward parameters, with neither independent business semantics nor isolation responsibility, should be inlined directly to reduce meaningless jumps.
   - **Exception retained**: adapters facing external third-party services, I/O, or test-replacement boundaries should be kept even if there is only one implementation, as long as they carry a clear boundary-isolation responsibility.
2. **Tighten state scopes as much as possible**
   - Default priority: return value > in-place mutation; local variable > instance field; instance field > module-level state; module-level state > global state.
   - Values that can be derived from existing data in real time are derived directly, not stored as extra state to manually sync.
3. **Establish invariants once at boundaries**
   - Validation and invariants should be completed once at the system's entry boundary and guaranteed by types or structure, avoiding repeating the same defensive checks in every downstream consumer.

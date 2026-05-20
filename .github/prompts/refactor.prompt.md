---
name: Refactor Code
description: "Refactor selected code for readability, performance, and best practices. Use when code is hard to follow, has duplication, or violates SOLID/DRY principles."
agent: agent
tools: [codebase]
---

Refactor the selected code with the following goals:

## Readability
- Rename variables, functions, and classes to clearly express intent — no single-letter names, no abbreviations.
- Break large functions into small, single-responsibility units.
- Remove dead code, commented-out blocks, and redundant logic.
- Add guard clauses to flatten deep nesting (prefer early returns).

## Performance
- Identify and remove unnecessary re-computation inside loops.
- Replace inefficient data structures with appropriate alternatives (e.g. Set for membership checks, Map for keyed lookups).
- Defer expensive operations (lazy initialisation, memoisation where applicable).
- Avoid premature optimisation — only optimise what is provably slow.

## Best Practices
- Apply SOLID principles: ensure each class/function has a single responsibility.
- Apply DRY: extract any duplicated logic into named, reusable units.
- Prefer explicit over implicit: eliminate magic values (replace with named constants), undocumented side effects, and implicit type coercions.
- Preserve existing behaviour exactly — do not change what the code does, only how it does it.

## Output
1. Provide the fully refactored code.
2. List every change made and the reason for each change.
3. Flag any logic that was unclear or potentially buggy but left unchanged, with a recommendation.

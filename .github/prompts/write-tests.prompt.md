---
name: Write Tests
description: "Generate unit and integration tests for selected code. Use when adding tests for new or untested functionality."
agent: agent
tools: [codebase]
---

Generate comprehensive tests for the selected code.

## Discovery (do first)
1. Scan the codebase for the existing test framework, assertion library, and test file naming convention (`*.test.ts`, `*.spec.js`, etc.).
2. Identify the test runner (Jest, Vitest, Mocha, pytest, Go test, etc.) from config files (`package.json`, `vitest.config.ts`, `pytest.ini`, etc.).
3. Match the style and structure of existing test files exactly — imports, describe/it/test organisation, mock patterns.

## Unit Tests
- Test every exported function and method in isolation.
- Cover the happy path, boundary values, and empty/null/undefined inputs.
- Mock all external dependencies (network, filesystem, database, timers).
- Use descriptive test names: `"returns null when input is empty"` not `"test 1"`.

## Integration Tests
- Test the interaction between two or more real units (no mocks unless unavoidable).
- Cover end-to-end flows for any public API surface or route handler present in the selection.
- Assert on final state/output, not internal implementation details.

## Edge Cases to Consider
- Empty collections, zero values, negative numbers
- Maximum/minimum bounds
- Concurrent or async race conditions
- Inputs that could cause type coercion surprises
- Permission or authentication failure paths

## Output
1. Full test file(s), ready to run with no modification.
2. A short summary listing what is covered and any coverage gaps left by the generated tests.

---
name: Code Review
description: "Review selected code for bugs, security vulnerabilities, and style violations. Use before merging or when requesting a second opinion."
agent: agent
tools: [codebase]
---

Perform a thorough code review of the selected code. Structure your review under the headings below.

## Bugs
- Logic errors, off-by-one mistakes, incorrect operator precedence.
- Async/await issues: missing awaits, unhandled promise rejections, race conditions.
- Null/undefined dereferences and missing guard clauses.
- Incorrect assumptions about data types or shapes.

## Security (OWASP Top 10 focus)
- Injection risks: SQL, command, LDAP, XSS — flag any unsanitised input used in queries, HTML, or shell commands.
- Authentication and authorisation: missing checks, insecure defaults, hardcoded credentials.
- Sensitive data exposure: secrets or PII logged, stored in plaintext, or returned in API responses.
- Insecure dependencies: note any imports with known CVEs if identifiable.
- Broken access control: operations that lack permission verification.

## Style and Maintainability
- Naming that does not communicate intent.
- Functions or classes that violate single responsibility.
- Duplicated logic that should be extracted (DRY violations).
- Magic values that should be named constants.
- Dead code, unreachable branches, or stale comments.

## Suggestions
- For each issue found, provide the line or block reference, the problem, and a concrete fix or improved code snippet.
- Distinguish between **must fix** (correctness/security) and **should fix** (quality/maintainability) and **consider** (optional improvements).

## Summary
End with a one-paragraph verdict: overall quality, the most critical issue to address first, and whether the code is ready to merge.

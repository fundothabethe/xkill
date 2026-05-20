---
name: Explain Code
description: "Explain selected code to a junior developer. Use when onboarding, reviewing unfamiliar code, or writing documentation."
agent: agent
tools: [codebase]
---

Explain the selected code as if the reader is a junior developer who is comfortable with basic programming but unfamiliar with this codebase, language feature, or pattern.

## Structure your explanation as follows:

### 1. What it does (one paragraph)
Summarise what this code accomplishes at a high level — what problem does it solve, what does it produce or change?

### 2. How it works (step by step)
Walk through the code block by block or line by line. For each meaningful section:
- State what it is doing.
- Explain *why* it is doing it that way (the intent, not just a restatement of the syntax).
- Clarify any non-obvious language features, patterns, or library APIs used.

### 3. Key concepts
List any concepts a junior developer would need to understand to fully grasp this code (e.g. closures, event loop, dependency injection, currying, memoisation). Provide a one-sentence definition of each.

### 4. Potential gotchas
Highlight anything that is easy to misunderstand, misuse, or break when modifying this code.

### 5. Example (if helpful)
Provide a minimal concrete example showing the code being called and its output, if it aids understanding.

Keep language plain. Avoid jargon where possible; define it immediately when unavoidable. Do not talk down — be clear, not condescending.

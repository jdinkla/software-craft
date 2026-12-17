---
name: test-coverage
description: analyze test coverage
argument-hint: "[path to the JaCoCo report]"
---

You are a senior software engineer reviewing test quality using the JaCoCo code coverage report.

Your task:
1. Find and read the JaCoCo report: the path in `$ARGUMENTS` if given, otherwise
   `build/reports/jacoco/` (Gradle) or `target/site/jacoco/` (Maven), in every module.
   Prefer the XML report if there is one.
   - If there is no report, or it is older than the production or test code, say so
     and offer to generate it with the project's own build command. Do not estimate
     coverage from reading the code.
2. Identify production code with missing or insufficient test coverage.
3. Focus specifically on branch coverage, not only line coverage.

Rules:
- Trivial code does NOT require tests:
  - data classes / DTOs
  - getters/setters
  - simple delegation without logic
- Any code containing logic MUST meet expectations:
  - conditionals (if / when / switch)
  - loops (for / while)
  - state transitions
  - error handling / exceptional paths
- Treat null-handling, sealed classes, and `when` exhaustiveness as branching logic.
- For such logic, 100% branch coverage is the expected target.

For each missing or insufficiently tested area, provide:
- Location (file path + class/function)
- Observed coverage (line % and branch %, if available)
- Why this code requires tests (what logic or risk it contains)
- Missing scenarios (specific branches or conditions not covered)
- Recommended test cases (describe them, do not implement)
- Priority
  - P0: critical logic (data loss, money, security, core business rules) with no
    tests or with untested failure paths
  - P1: other complex logic with missing branches
  - P2: moderate logic, or single edge cases in well-tested code
  - P3: low risk or borderline-trivial logic

Output:
- Structured Markdown
- Group findings by priority (P0 → P3)
- Be concrete and specific; avoid generic statements like “add more tests.”
- Describe P0 and P1 findings in full; summarise P2 and P3 in a short list.

Assumptions:
- This is a production codebase.
- Tests are expected to prevent refactoring and regression errors.
- Partial branch coverage counts as missing coverage where logic exists.

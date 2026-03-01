---
description: "Phase 4: Validation — verify implementation through testing and code review"
argument-hint: "[files or areas to validate]"
allowed-tools: [Read, Write, Edit, Glob, Grep, Bash, Task, AskUserQuestion]
---

# /craft:validate — Phase 4: Validation

Verify the implementation meets requirements through testing and review.

## Arguments

`$ARGUMENTS` — Optional: specific files or areas to focus validation on.

## Instructions

You are running the **validation phase** of the craft lifecycle. Your goal is to verify the implementation through multi-focus code review, test execution, and requirements cross-referencing.

### Step 1: Identify what to validate

Check for existing context in this order:
1. `.craft/state.json` — If build is completed, identify all files created/modified during the build phase
2. `$ARGUMENTS` — If provided, focus on the specified files or areas
3. **Interactive** — If neither exists, ask the user what code to validate

Also load:
- `docs/craft/requirements.md` (for cross-referencing)
- `docs/craft/architecture.md` (for design compliance)

### Step 2: Launch parallel reviews

Launch multiple **reviewer** agents (using the Task tool with `subagent_type: "general-purpose"`) in parallel, each with a different focus area. Load the reviewer agent definition from `plugins/craft/agents/reviewer.md` and include it in each agent's prompt.

**Review streams:**

1. **Correctness & Bugs** — Focus on logic errors, edge cases, null handling, race conditions, off-by-one errors
2. **Security & Data Safety** — Focus on injection, auth/authz, data validation, sensitive data exposure, OWASP top 10
3. **Code Quality & Conventions** — Focus on adherence to codebase patterns, naming, organization, readability, maintainability

Launch all three in parallel for efficiency.

### Step 3: Run tests

Run the project's existing test suite:
1. Detect the test runner (look for `package.json` scripts, `pytest.ini`, `Makefile` test targets, etc.)
2. Run the full test suite (or relevant subset if the project is large)
3. Report results: passing, failing, skipped
4. If tests fail, analyze the failures and categorize:
   - Pre-existing failures (not caused by the new code)
   - New failures (caused by the implementation)

Save test results to `.craft/validation/test-results.md`.

### Step 4: Identify coverage gaps

Analyze the implementation for code paths that lack test coverage:
- New functions/methods without corresponding tests
- Error paths that aren't tested
- Edge cases from the requirements that aren't covered
- Integration points that are only unit-tested (or vice versa)

Suggest specific test cases to add, with concrete descriptions:

```markdown
### Suggested Test: [Name]
- **Type**: Unit / Integration / E2E
- **What it tests**: [Specific scenario]
- **Why it matters**: [What could go wrong without this test]
- **Setup**: [Brief description of test setup needed]
```

### Step 5: Cross-reference requirements

If requirements exist (from ideation), check each requirement against the implementation:

```markdown
## Requirements Cross-Reference

| Requirement | Status | Notes |
|-------------|--------|-------|
| [User story or criterion] | Met / Partial / Not met | [Details] |
```

### Step 6: Compile findings

Collect all review findings, test results, and coverage gaps. Save review notes to `.craft/validation/review-notes.md`.

Present findings to the user ranked by severity:
1. **Critical** — Must fix: bugs, security issues, failing tests
2. **High** — Should fix: logic errors, missing validation, convention violations
3. **Suggestions** — Nice to have: readability, additional tests, minor improvements

### Step 7: Finalize test plan

Write the polished test plan to `docs/craft/test-plan.md`:

```markdown
# Test Plan: [Feature Name]

## Test Strategy
[Overall approach to testing this feature]

## Test Results
[Summary of test execution]

## Coverage Assessment
[What's covered, what's not]

## Review Findings
[Key findings from code review, resolved and unresolved]

## Suggested Additional Tests
[Specific test cases recommended]

## Requirements Verification
[Cross-reference table]
```

### Step 8: Update state

Update `.craft/state.json`:
- Set `validate.status` to `"completed"` with timestamp
- Note any unresolved findings

### Completion

Summarize:
- Number of issues found by severity
- Test suite results
- Coverage assessment
- Unresolved items that need attention
- Suggest running `/craft:ship` next if all critical issues are resolved

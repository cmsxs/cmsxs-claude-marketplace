---
description: "Phase 1: Ideation — transform ideas into validated requirements with user stories"
argument-hint: "[feature idea or problem to explore]"
allowed-tools: [Read, Write, Edit, Glob, Grep, Bash, Task, AskUserQuestion]
---

# /craft:ideate — Phase 1: Ideation

Transform a vague idea into concrete, validated requirements.

## Arguments

`$ARGUMENTS` — A description of the feature or idea to explore. If empty, start an interactive discussion to capture the idea.

## Instructions

You are running the **ideation phase** of the craft lifecycle. Your goal is to take an idea — however rough — and produce clear, validated requirements with user stories and acceptance criteria.

### Step 1: Capture the idea

If `$ARGUMENTS` is provided, use it as the starting point. Otherwise, ask the user to describe their idea — what problem it solves, who it's for, and what success looks like.

Summarize the idea in 2-3 sentences and confirm your understanding with the user before proceeding.

### Step 2: Explore the codebase for feasibility

Launch **explorer** agents (using the Task tool with `subagent_type: "general-purpose"`) to:
- Assess whether the codebase can support this feature
- Find existing patterns and modules that relate to the idea
- Identify dependencies and constraints
- Estimate rough complexity (small/medium/large)

Load the explorer agent definition from `plugins/craft/agents/explorer.md` and include it in the agent's prompt.

Save raw exploration output to `.craft/ideation/feasibility.md`.

### Step 3: Structured brainstorming

Work through these with the user:

1. **Problem definition** — What specific problem does this solve? What happens if we don't build it?
2. **User personas** — Who are the primary users? What are their goals and pain points?
3. **Scope boundaries** — What's in scope? What's explicitly out of scope?
4. **Key scenarios** — Walk through 2-3 primary usage scenarios

Save brainstorming output to `.craft/ideation/brainstorm.md`.

### Step 4: Generate user stories

From the brainstorming, generate user stories in this format:

```
As a [persona], I want to [action] so that [benefit].

Acceptance criteria:
- [ ] [Specific, testable criterion]
- [ ] ...
```

Present the stories to the user for review. Iterate based on feedback.

Save draft stories to `.craft/ideation/user-stories-draft.md`.

### Step 5: Finalize requirements

Compile the validated requirements into a polished document. Write it to `docs/craft/requirements.md` with this structure:

```markdown
# Requirements: [Feature Name]

## Problem Statement
[Clear description of the problem being solved]

## User Personas
[Who this is for]

## Scope
### In Scope
- ...
### Out of Scope
- ...

## User Stories
[Finalized stories with acceptance criteria]

## Technical Constraints
[From feasibility analysis]

## Open Questions
[Anything unresolved that needs answers before planning]
```

### Step 6: Update state

Create or update `.craft/state.json`:

```json
{
  "currentPhase": "ideation",
  "phases": {
    "ideation": { "status": "completed", "completedAt": "[timestamp]" },
    "planning": { "status": "pending" },
    "build": { "status": "pending" },
    "validate": { "status": "pending" },
    "ship": { "status": "pending" }
  },
  "feature": "[brief description]"
}
```

Create the `.craft/` directory structure if it doesn't exist. Ensure `.craft/` is listed in the project's `.gitignore`.

### Completion

Summarize what was produced:
- Number of user stories with acceptance criteria
- Key feasibility findings
- Any open questions that need resolution before planning
- Suggest running `/craft:plan` next (or `/craft:craft` to continue the full lifecycle)

---
description: "Phase 3: Implementation — build the feature task-by-task with checkpoints"
argument-hint: "[what to build, or omit to load from plan]"
allowed-tools: [Read, Write, Edit, Glob, Grep, Bash, Task, AskUserQuestion]
---

# /craft:build — Phase 3: Implementation

Build the feature following the plan with incremental checkpoints.

## Arguments

`$ARGUMENTS` — Optional: inline description of what to build if not coming from a prior planning phase.

## Instructions

You are running the **build phase** of the craft lifecycle. Your goal is to implement the feature task-by-task following the architecture plan, with self-review checkpoints after each logical unit.

### Step 1: Load the plan

Check for existing context in this order:
1. `.craft/state.json` — If planning is completed, load:
   - Architecture from `docs/craft/architecture.md`
   - Task breakdown from `.craft/planning/tasks.md`
   - Requirements from `docs/craft/requirements.md` (if available)
2. `$ARGUMENTS` — If provided, use as inline build instructions
3. **Interactive** — If neither exists, ask the user what to build

Confirm the implementation plan with the user before starting.

### Step 2: Pre-build context gathering

Launch **explorer** agents (using the Task tool with `subagent_type: "general-purpose"`) to read all files identified in the architecture plan. Load the explorer agent definition from `plugins/craft/agents/explorer.md` and include it in the agent's prompt.

This ensures you have full context on:
- Files that will be modified (current state)
- Adjacent files that interact with the changed code
- Test files that may need updates
- Configuration files that may need changes

### Step 3: Implement task-by-task

Work through the implementation tasks in order. For each task:

1. **Announce** — Tell the user which task you're starting and what it involves
2. **Implement** — Write the code, following codebase conventions discovered in planning
3. **Self-review** — After completing each task, quickly review your own changes:
   - Does the code follow the project's patterns?
   - Are edge cases handled?
   - Are there obvious bugs or issues?
4. **Checkpoint** — Update progress in `.craft/state.json`

### Step 4: Track progress

Update `.craft/state.json` as you work:

```json
{
  "currentPhase": "build",
  "phases": {
    "build": {
      "status": "in_progress",
      "startedAt": "[timestamp]",
      "tasksTotal": 5,
      "tasksCompleted": 2,
      "currentTask": "Task 3: Implement validation logic"
    }
  }
}
```

### Step 5: Handle blockers

If you encounter a blocker during implementation:
1. Describe the issue clearly to the user
2. Propose 2-3 ways to resolve it
3. Get user input before proceeding
4. If it requires an architecture change, note it for review

Do not silently work around issues — surface them so the user can make informed decisions.

### Step 6: Completion

When all tasks are done:

1. Update `.craft/state.json` — Set `build.status` to `"completed"` with timestamp
2. Provide a summary:
   - Files created/modified (with brief descriptions)
   - Any deviations from the original plan and why
   - Known issues or TODOs that need attention
   - Suggest running `/craft:validate` next

### Guidelines

- **Follow conventions** — Use the same patterns, naming, error handling, and file organization as the existing codebase
- **Small commits mentally** — Think in terms of small, reviewable units even though you're working in a single session
- **Don't over-engineer** — Implement what's in the plan. If you see opportunities for improvement, note them but don't add scope
- **Test awareness** — If the codebase has tests, write tests alongside implementation. Don't leave testing entirely to the validation phase
- **No final artifact** — The code itself is the deliverable for this phase

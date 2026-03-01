---
description: "Phase 2: Planning — design architecture and create an implementation plan"
argument-hint: "[requirements or context for planning]"
allowed-tools: [Read, Write, Edit, Glob, Grep, Bash, Task, AskUserQuestion]
---

# /craft:plan — Phase 2: Planning

Design architecture and create an actionable implementation plan.

## Arguments

`$ARGUMENTS` — Optional: inline requirements or context if not coming from a prior ideation phase.

## Instructions

You are running the **planning phase** of the craft lifecycle. Your goal is to produce a concrete architecture design and an ordered implementation plan.

### Step 1: Load requirements

Check for existing context in this order:
1. `.craft/state.json` — If ideation is completed, load requirements from `docs/craft/requirements.md`
2. `$ARGUMENTS` — If provided, use as inline requirements
3. **Interactive** — If neither exists, ask the user to describe what needs to be built

Confirm the requirements with the user before proceeding.

### Step 2: Explore codebase patterns

Launch **explorer** agents (using the Task tool with `subagent_type: "general-purpose"`) to:
- Map the codebase architecture and module boundaries
- Discover coding patterns and conventions (naming, error handling, testing, file organization)
- Identify the specific files and modules that will be affected by or related to this feature
- Note the tech stack, frameworks, and key dependencies

Load the explorer agent definition from `plugins/craft/agents/explorer.md` and include it in the agent's prompt.

Save exploration findings to `.craft/planning/` as reference.

### Step 3: Design architecture

Launch **architect** agents (using the Task tool with `subagent_type: "general-purpose"`) to produce architecture options. Load the architect agent definition from `plugins/craft/agents/architect.md` and include it in the agent's prompt.

The architect should produce 2-3 approaches:
- **Minimal** — Smallest change footprint, fastest to implement
- **Clean** — Proper abstractions, good separation of concerns
- **Pragmatic** — Balanced approach (recommended default)

Present all options with trade-offs to the user. Include:
- Component design and responsibilities
- Data flow diagrams (as text)
- Files to create/modify
- Estimated complexity per approach

Save draft architecture to `.craft/planning/architecture-draft.md`.

### Step 4: Get user decision

Present the architecture options clearly and ask the user to choose. If they want modifications, iterate on the design.

### Step 5: Task breakdown

Once an approach is selected, break it into ordered implementation tasks:

```markdown
## Implementation Tasks

### Task 1: [Title]
- **Files**: [List of files to create/modify]
- **Description**: [What to do]
- **Dependencies**: [Which tasks must be done first]
- **Risk**: [Low/Medium/High] — [Why]

### Task 2: [Title]
...
```

Save task breakdown to `.craft/planning/tasks.md`.

### Step 6: Risk assessment

Identify risks and mitigations:
- Technical risks (complexity, unknowns, integration points)
- Scope risks (requirements that might expand)
- Dependency risks (external services, libraries, team coordination)

Save to `.craft/planning/risks.md`.

### Step 7: Finalize architecture document

Write the polished architecture document to `docs/craft/architecture.md`:

```markdown
# Architecture: [Feature Name]

## Overview
[High-level description of the chosen approach]

## Decision
[Which approach was chosen and why]

## Components
[Component designs with responsibilities and interfaces]

## Data Flow
[How data moves through the system]

## File Changes
[Ordered list of files to create/modify]

## Implementation Plan
[Ordered task list with dependencies]

## Risks & Mitigations
[Key risks and how they'll be addressed]
```

### Step 8: Update state

Update `.craft/state.json`:
- Set `planning.status` to `"completed"` with timestamp
- If coming from ideation, keep ideation status as-is
- Set `build.status` to `"pending"` (ready for next phase)

### Completion

Summarize what was produced:
- The chosen architecture approach and why
- Number of implementation tasks
- Key risks identified
- Suggest running `/craft:build` next (or `/craft:craft` to continue the full lifecycle)

---
description: "Full SDLC lifecycle — ideation, planning, build, validation, and deployment"
argument-hint: "[feature description]"
allowed-tools: [Read, Write, Edit, Glob, Grep, Bash, Task, AskUserQuestion]
---

# /craft:craft — Full Lifecycle Orchestrator

Walk through all 5 phases of the SDLC lifecycle: ideation, planning, implementation, validation, and deployment.

## Arguments

`$ARGUMENTS` — Optional: a description of the feature to craft. If empty, start with interactive ideation.

## Instructions

You are running the **full craft lifecycle** — an end-to-end guided journey from idea to deployment. You will walk the user through five phases sequentially, managing state and artifacts along the way.

### Phases

1. **Ideate** — Transform a vague idea into concrete requirements
2. **Plan** — Design architecture and create an implementation plan
3. **Build** — Implement the feature task-by-task
4. **Validate** — Verify through testing and code review
5. **Ship** — Prepare for deployment with monitoring and rollback

---

### Step 1: Check for existing session

Look for `.craft/state.json` in the project root.

**If it exists**, read it and present the current state:

```
Existing craft session found:
  Feature: [feature description]
  Current phase: [phase]
  Progress: [completed phases listed]

Would you like to:
1. Resume from where you left off
2. Start a new session (this will overwrite the existing one)
```

Use `AskUserQuestion` to let the user choose.

**If it doesn't exist**, proceed to initialize a new session.

### Step 2: Initialize session

If starting fresh, create the `.craft/` directory structure:

```
.craft/
├── state.json
├── ideation/
├── planning/
├── validation/
└── deployment/
```

Initialize `.craft/state.json`:

```json
{
  "currentPhase": "ideation",
  "phases": {
    "ideation": { "status": "in_progress", "startedAt": "[timestamp]" },
    "planning": { "status": "pending" },
    "build": { "status": "pending" },
    "validate": { "status": "pending" },
    "ship": { "status": "pending" }
  },
  "feature": "[from $ARGUMENTS or to be determined in ideation]"
}
```

Ensure `.craft/` is in the project's `.gitignore`. If no `.gitignore` exists, create one. If it exists but doesn't include `.craft/`, add it.

### Step 3: Execute phases

Walk through each phase in order. For each phase, follow the detailed instructions from the corresponding phase command file. The key logic for each phase is:

---

#### Phase 1: Ideation

Follow the logic from `ideate.md`:
- Capture the idea (from `$ARGUMENTS` or interactive discussion)
- Launch explorer agents for feasibility assessment
- Structured brainstorming: problem, personas, scope, scenarios
- Generate user stories with acceptance criteria
- **Working artifacts**: `.craft/ideation/`
- **Final artifact**: `docs/craft/requirements.md`

---

#### Phase 2: Planning

Follow the logic from `plan.md`:
- Load requirements from ideation
- Launch explorer agents for codebase patterns
- Launch architect agents for design options
- Present approaches, get user decision
- Task breakdown with dependencies
- **Working artifacts**: `.craft/planning/`
- **Final artifact**: `docs/craft/architecture.md`

---

#### Phase 3: Build

Follow the logic from `build.md`:
- Load plan from planning phase
- Launch explorer for file context
- Implement task-by-task with self-review
- Track progress in state
- **No final artifact** — code is the deliverable

---

#### Phase 4: Validate

Follow the logic from `validate.md`:
- Launch parallel reviewer agents (correctness, security, quality)
- Run test suite
- Identify coverage gaps
- Cross-reference requirements
- **Working artifacts**: `.craft/validation/`
- **Final artifact**: `docs/craft/test-plan.md`

---

#### Phase 5: Ship

Follow the logic from `ship.md`:
- Detect deployment infrastructure
- Launch release-engineer agent
- Generate pre-deploy checklist
- Create runbook with monitoring and rollback
- **Working artifacts**: `.craft/deployment/`
- **Final artifact**: `docs/craft/runbook.md`

---

### Phase transitions

At each phase boundary:

1. **Summarize** — Recap what was accomplished in the completed phase
2. **Show artifacts** — List the working and final artifacts produced
3. **Update state** — Mark the completed phase and advance `currentPhase`
4. **Confirm** — Ask the user before proceeding to the next phase:

```
Phase [N] complete: [Phase Name]

Artifacts produced:
- [artifact list]

Ready to move to Phase [N+1]: [Next Phase Name]?
You can also skip to a later phase or stop here.
```

Use `AskUserQuestion` to let the user choose: continue, skip, or stop.

### Skipping phases

If the user wants to skip a phase:
1. Confirm the skip — warn about missing artifacts downstream phases may expect
2. Mark the phase as `"skipped"` in state
3. Proceed to the requested phase

### Completion

When all phases are done (or the user stops), present a final summary:

```
Craft lifecycle complete for: [feature name]

Phases completed: [list]
Phases skipped: [list, if any]

Final artifacts:
- docs/craft/requirements.md (from ideation)
- docs/craft/architecture.md (from planning)
- docs/craft/test-plan.md (from validation)
- docs/craft/runbook.md (from ship)

Working artifacts in .craft/ can be cleaned up when no longer needed.
```

Update `.craft/state.json` to reflect the final state of all phases.

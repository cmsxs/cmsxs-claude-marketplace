# craft

A full SDLC lifecycle plugin for Claude Code — guiding features from ideation through deployment.

## What it does

**craft** walks you through five phases of feature development, producing polished artifacts and maintaining session state so you can pick up where you left off:

1. **Ideate** — Transform a vague idea into concrete, validated requirements
2. **Plan** — Design architecture and create an actionable implementation plan
3. **Build** — Implement the feature with incremental checkpoints
4. **Validate** — Verify the implementation through testing and review
5. **Ship** — Prepare for release with monitoring and support awareness

## Commands

| Command | Description |
|---------|-------------|
| `/craft:craft` | Full lifecycle orchestrator — walks through all phases sequentially |
| `/craft:ideate` | Phase 1: Ideation — requirements and user stories |
| `/craft:plan` | Phase 2: Planning — architecture and task breakdown |
| `/craft:build` | Phase 3: Implementation — build task-by-task |
| `/craft:validate` | Phase 4: Validation — testing and code review |
| `/craft:ship` | Phase 5: Deployment — runbook, monitoring, rollback |

Each phase command can be used independently or as part of the full `/craft:craft` workflow.

## Artifacts

### Working artifacts — `.craft/`

Session state and drafts stored in `.craft/` (gitignored). These persist between Claude Code sessions so you can resume where you left off:

- `.craft/state.json` — Current phase, progress, session metadata
- `.craft/ideation/` — Brainstorm output, feasibility notes, draft user stories
- `.craft/planning/` — Draft architecture, task breakdown, risk assessment
- `.craft/validation/` — Test results, review findings
- `.craft/deployment/` — Deploy checklist, detected platform context

### Final artifacts — `docs/craft/`

Polished, source-controlled deliverables:

- `docs/craft/requirements.md` — Finalized requirements and user stories (from ideation)
- `docs/craft/architecture.md` — Architecture decisions and component design (from planning)
- `docs/craft/test-plan.md` — Test strategy and validation criteria (from validation)
- `docs/craft/runbook.md` — Deployment procedures, monitoring, rollback (from ship)

## Agents

craft uses specialized agents for focused analysis:

- **explorer** — Codebase analysis, pattern discovery, feasibility assessment
- **architect** — Architecture design, dependency mapping, implementation blueprints
- **reviewer** — Code review, security analysis, quality and coverage assessment
- **release-engineer** — Deployment prep, monitoring config, runbook generation

## Installation

### From the marketplace

```bash
# In Claude Code, register the marketplace and install:
/plugin install craft@cmsxs-claude-marketplace
```

### Local development

```bash
claude --plugin-dir /path/to/cmsxs-claude-marketplace/plugins/craft
```

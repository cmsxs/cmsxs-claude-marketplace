---
description: "Phase 5: Deployment — prepare for release with monitoring and rollback plans"
argument-hint: "[deployment target or constraints]"
allowed-tools: [Read, Write, Edit, Glob, Grep, Bash, Task, AskUserQuestion]
---

# /craft:ship — Phase 5: Deployment

Prepare for release with monitoring and support awareness.

## Arguments

`$ARGUMENTS` — Optional: specific deployment target or constraints.

## Instructions

You are running the **ship phase** of the craft lifecycle. Your goal is to prepare everything needed for a safe, observable deployment with rollback capability.

### Step 1: Context detection

Scan the project for deployment infrastructure. Look for:

- **Containers**: `Dockerfile`, `docker-compose.yml`, `.dockerignore`
- **Orchestration**: Kubernetes manifests (`k8s/`, `*.yaml` with `apiVersion`), Helm charts
- **CI/CD**: `.github/workflows/`, `.gitlab-ci.yml`, `Jenkinsfile`, `.circleci/`, `bitbucket-pipelines.yml`
- **Infrastructure as Code**: `terraform/`, `pulumi/`, `cdk/`, CloudFormation templates
- **Serverless**: `serverless.yml`, `sam-template.yml`, AWS Lambda configs
- **Platform deploys**: `vercel.json`, `netlify.toml`, `fly.toml`, `render.yaml`, `railway.json`, `Procfile`
- **Cloud providers**: AWS config, GCP config, Azure config
- **Database**: Migration files, schema files, seed data
- **Feature flags**: LaunchDarkly, Unleash, or custom flag configs
- **Monitoring**: Existing monitoring configs (Datadog, New Relic, Prometheus, etc.)

Save the detected context to `.craft/deployment/context.md`.

### Step 2: Launch release engineer

Launch a **release-engineer** agent (using the Task tool with `subagent_type: "general-purpose"`). Load the release-engineer agent definition from `plugins/craft/agents/release-engineer.md` and include it in the agent's prompt.

Provide the agent with:
- Detected infrastructure context
- Feature description (from state or user input)
- Architecture overview (from `docs/craft/architecture.md` if available)
- Any deployment constraints from `$ARGUMENTS`

### Step 3: Generate pre-deploy checklist

Based on the release engineer's output, create an interactive checklist. Save to `.craft/deployment/checklist.md`:

```markdown
# Pre-Deploy Checklist

## Tests & Quality
- [ ] All tests passing
- [ ] Code review completed
- [ ] No critical issues unresolved

## Configuration
- [ ] Environment variables set for target environment
- [ ] Secrets configured and accessible
- [ ] Feature flags configured

## Data
- [ ] Database migrations tested
- [ ] Seed data / fixtures ready (if applicable)
- [ ] Rollback migration verified

## Dependencies
- [ ] Dependencies locked (lock file up to date)
- [ ] No known vulnerable dependencies
- [ ] External service dependencies available

## Documentation
- [ ] Breaking changes documented
- [ ] API changes documented
- [ ] Runbook prepared

## Deployment
- [ ] Deployment procedure reviewed
- [ ] Rollback procedure reviewed
- [ ] Monitoring and alerts configured
- [ ] On-call / support team notified
```

Walk through the checklist with the user, discussing each item and marking items as they're confirmed.

### Step 4: Finalize runbook

Write the polished runbook to `docs/craft/runbook.md`:

```markdown
# Runbook: [Feature Name]

## Overview
[What this feature does and why it's being deployed]

## Infrastructure Context
[Detected stack and deployment target]

## Pre-Deploy Checklist
[Finalized checklist]

## Deployment Procedure
[Step-by-step deployment instructions]

### Steps
1. [Step with specific commands]
2. [Verification step]
3. ...

### Smoke Tests
[Post-deploy verification steps]

## Rollback Plan

### Quick Rollback
[Immediate revert steps]

### Data Rollback
[If applicable — how to revert data changes]

### Communication
[Who to notify if rollback is needed]

## Monitoring

### Key Metrics
[What to watch and normal ranges]

### Alerts
[Alert configurations and thresholds]

### Log Queries
[Useful queries for troubleshooting]

## Support Runbook

### Common Issues
[Symptom → Cause → Resolution table]

### Escalation Path
[Who to contact at each escalation level]

### Known Limitations
[What this feature doesn't handle and workarounds]

### Diagnostic Commands
[Useful commands for troubleshooting]
```

### Step 5: Update state

Update `.craft/state.json`:
- Set `ship.status` to `"completed"` with timestamp
- If all phases are complete, note the lifecycle as finished

### Completion

Summarize:
- Deployment target and method detected
- Pre-deploy checklist status (items confirmed vs. pending)
- Key monitoring recommendations
- Rollback strategy overview
- Congratulate the user on completing the craft lifecycle (if all phases are done)
- Remind them that the final artifacts are in `docs/craft/`:
  - `requirements.md`, `architecture.md`, `test-plan.md`, `runbook.md`

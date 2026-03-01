# Phase Guidelines

Detailed best practices for each phase of the craft lifecycle.

---

## Phase 1: Ideation

### Goals
- Clearly define the problem being solved
- Identify who benefits and how
- Set explicit scope boundaries
- Produce testable acceptance criteria

### Best Practices

**Problem definition first** — Start with the problem, not the solution. A well-defined problem constrains the solution space and prevents scope creep. Ask: "What happens if we don't build this?"

**User personas** — Name your personas and give them specific goals. "Admin users" is too vague. "Sarah, a team lead who manages 5-10 people and needs to approve time-off requests quickly between meetings" guides better design decisions.

**Scope boundaries** — Explicitly list what's out of scope. This prevents gradual expansion and keeps the team focused. Out-of-scope items can become future features.

**Acceptance criteria** — Write criteria that are specific and testable. "Users can log in" is too vague. "Users can log in with email and password, see an error for invalid credentials within 2 seconds, and are redirected to their dashboard on success" is testable.

**Feasibility early** — Check technical feasibility before investing in detailed requirements. A beautiful spec for something technically impossible wastes everyone's time.

### Common Pitfalls
- Jumping to solutions before understanding the problem
- Requirements that are lists of features rather than user needs
- Skipping the "out of scope" discussion
- Acceptance criteria that are subjective ("the UI should be nice")

---

## Phase 2: Planning

### Goals
- Choose an architecture that fits the codebase
- Create an actionable, ordered task list
- Identify and mitigate risks early
- Make trade-offs explicit

### Best Practices

**Follow existing patterns** — The best architecture for a new feature usually follows the patterns already in the codebase. Introducing new paradigms increases cognitive load for the team. Only break from conventions when there's a strong, documented reason.

**Options with trade-offs** — Present 2-3 approaches. Even if one is obviously better, showing alternatives demonstrates thorough thinking and helps stakeholders understand why the chosen approach is preferred.

**Task ordering matters** — Order tasks so that:
1. Foundation work comes first (data models, interfaces)
2. Core logic follows (business rules, processing)
3. Integration comes next (connecting components)
4. UI/presentation last (easier to adjust)

**Risk identification** — For each risk, have a mitigation. "The external API might be slow" is a risk. "We'll add a 5-second timeout with a cached fallback response" is a mitigation.

**Keep the plan adaptable** — Plans change. Design tasks that can be reordered if priorities shift. Avoid task chains where every task depends on the previous one.

### Common Pitfalls
- Over-architecting simple features
- Planning without reading the existing codebase
- Task lists that are too granular (sub-1-hour tasks) or too coarse (multi-day tasks)
- Ignoring non-functional requirements (performance, security, accessibility)

---

## Phase 3: Build

### Goals
- Implement the plan faithfully
- Follow codebase conventions
- Keep changes focused and reviewable
- Surface blockers early

### Best Practices

**Read before writing** — Before modifying any file, read it thoroughly. Understand the existing code, its patterns, and its quirks. Your changes should look like they belong.

**One thing at a time** — Implement one task completely before starting the next. This keeps changes focused and makes it easier to identify what went wrong if something breaks.

**Self-review continuously** — After each logical unit, review your own changes. Look for: typos, missing error handling, hardcoded values, dead code, and convention violations.

**Surface blockers immediately** — If something doesn't work as expected, if the plan has a gap, or if you discover new complexity, tell the user right away. Don't silently work around issues — that creates technical debt and surprises later.

**Write tests alongside code** — If the project has tests, write tests as you implement. Testing after-the-fact often results in tests that verify the implementation rather than the requirements.

### Common Pitfalls
- Deviating from the plan without discussing it
- Adding "while I'm here" improvements that weren't planned
- Ignoring test failures and planning to fix them later
- Not following the codebase's error handling patterns

---

## Phase 4: Validation

### Goals
- Verify correctness against requirements
- Identify bugs before they reach users
- Assess test coverage
- Ensure code quality standards are met

### Best Practices

**Multiple review perspectives** — Review from different angles: correctness (does it work?), security (is it safe?), quality (is it maintainable?). A single pass misses things that a focused review catches.

**Test the unhappy paths** — Happy path testing is table stakes. The valuable tests cover: invalid input, missing data, network failures, concurrent access, and permission boundaries.

**Requirements traceability** — Every requirement should map to working code and ideally a test. If a requirement can't be verified, it either needs to be made testable or removed.

**Severity-based triage** — Not all findings are equal. Critical bugs (data loss, security) must be fixed. Low-severity style suggestions can wait. Spend time proportional to impact.

**Confidence scoring** — For each finding, ask: "How confident am I that this is actually a problem?" Report only high-confidence findings. A noisy review that cries wolf undermines trust in the process.

### Common Pitfalls
- Only testing the happy path
- Reporting too many low-severity findings that obscure real issues
- Skipping security review because "it's an internal tool"
- Not running the actual test suite

---

## Phase 5: Ship

### Goals
- Prepare for a safe, observable deployment
- Have a tested rollback plan
- Set up monitoring for the new feature
- Create support documentation

### Best Practices

**Platform-specific procedures** — Generic deployment advice is unhelpful. Tailor every step to the actual infrastructure. If they use Docker + GitHub Actions + AWS ECS, write the specific commands for that stack.

**Checklist discipline** — Go through every checklist item. Don't skip items because "we always do that" — the one time you skip is the time it matters.

**Rollback before roll forward** — Verify the rollback procedure works before deploying. A deploy without a tested rollback is a one-way door.

**Monitor the right things** — Don't just monitor system metrics (CPU, memory). Monitor business metrics (error rates, latency percentiles, successful transactions). An app can use 0% CPU and still be completely broken.

**Runbooks for humans** — Write runbooks for someone who's never seen this feature. They might be on-call at 3 AM. Include: what the feature does, what can go wrong, how to diagnose, how to fix, who to escalate to.

### Common Pitfalls
- Deploying on Friday afternoon
- No rollback plan ("we'll just fix forward")
- Monitoring that alerts on noise but misses real problems
- Support documentation written by the person who built it (curse of knowledge)

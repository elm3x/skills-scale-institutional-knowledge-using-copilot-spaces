# OctoAcme — Dependency & Blocker Resolution

## Purpose
Provide a structured approach to identifying, tracking, and resolving dependencies and blockers that impact project timeline and team velocity.

## Definitions

### Dependency
A work item or resource that must be completed or available before another task can start or complete. Dependencies may be:
- **Internal**: Within the project (e.g., Backend API must be ready before Frontend integration)
- **External**: Outside the project (e.g., Third-party API availability, compliance approval)
- **Cross-team**: Requires input from another team (e.g., Platform team, Security team)

### Blocker
An active impediment that prevents work from progressing. Blockers typically escalate from dependencies when they are not met on schedule.

---

## Identifying Dependencies (During Planning)

### When to Identify
- During project kickoff and scope definition
- During sprint planning for each backlog item
- Continuously during standup if new dependencies surface

### How to Identify

1. **Ask dependency questions for each feature:**
   - What must be completed before we start?
   - What team or resource do we depend on?
   - What third-party services or APIs do we need?
   - What approvals are needed (security, legal, product)?
   - Are there database schema or infrastructure changes needed first?

2. **Create a Dependency Map:**
   - List all items and their prerequisites
   - Identify critical path (longest chain of dependencies)
   - Highlight external or cross-team dependencies

3. **Add to Risk Register:**
   - Document each dependency with owner, due date, and mitigation

### Dependency Template

| Item | Depends On | Owner | Due Date | Risk Level | Mitigation |
|------|-----------|-------|----------|-----------|----------|
| Payment Processing | Stripe API Integration (external) | Platform Team | Sprint 3 | High | Contact Stripe support, identify contingency API |
| Notifications Feature | Database schema update | Backend Lead | Sprint 2 | Medium | Provide schema design early, schedule time |
| Admin Dashboard | Data warehouse refresh | Analytics Team | Sprint 4 | High | Weekly check-ins, confirm timeline |

---

## Blocking Scenarios & Resolution

### Scenario 1: Internal Dependency Delayed
**Example**: Backend API not ready when Frontend team needs it

**Resolution Steps**:
1. Notify both teams and Project Manager immediately
2. Options:
   - **Mock/Stub API**: Frontend can work against mocked responses
   - **Parallel work**: Frontend works on UI while backend finishes
   - **Replan**: Shift Frontend work to later sprint
3. Update project board and risk register
4. Escalate to Project Manager if timeline is at risk

### Scenario 2: External Dependency Blocked
**Example**: Third-party API not available or delayed

**Resolution Steps**:
1. Assess impact on project timeline
2. Activate contingency plan (if defined)
   - Use alternative vendor
   - Build internal workaround
   - Request extension or expedited support
3. Communicate risk to stakeholders
4. Escalate to Product Manager for priority decision
5. Document for future retrospective learning

### Scenario 3: Cross-Team Dependency Conflicting
**Example**: Security team requests additional review that delays release

**Resolution Steps**:
1. Schedule sync with both teams and Project Manager
2. Clarify requirements and timeline
3. Negotiate options:
   - Can security review happen in parallel?
   - Can requirements be satisfied with workarounds?
   - Can release be phased (core features first, enhancements later)?
4. Document decision and rationale
5. Update project plan and stakeholder communication

### Scenario 4: Resource Constraint
**Example**: Needed engineer or specialist is unavailable

**Resolution Steps**:
1. Identify who can backfill or support
2. Assess schedule impact and skill gaps
3. Options:
   - Delay task to when resource is available
   - Cross-train team member
   - Hire contractor or external resource
4. Escalate to Project Manager and Sponsor if impact is significant

---

## Blocker Escalation Path

### Level 1: Team-Level Triage (Daily Standup)
**Who**: Development team and Team Lead  
**Action**: 
- Identify the blocker
- Propose 1–2 immediate solutions
- Assign owner to investigate
- Document in project board with "BLOCKER" label

**Timeline**: Resolve or escalate within 24 hours

### Level 2: Project Manager Escalation
**Who**: Project Manager, Product Manager, cross-team leads  
**Action**:
- Meet within 48 hours
- Assess impact on timeline and stakeholders
- Evaluate trade-offs (quality, scope, timeline)
- Decide on approach (workaround, replan, escalate)

**Timeline**: Resolve or escalate within 48–72 hours

### Level 3: Executive/Sponsor Escalation
**Who**: Project Sponsor, Product Lead, dependent team executives  
**Action**:
- Convene emergency meeting if needed
- Business-level decision on priorities and trade-offs
- Mobilize resources if needed
- Communicate decision to all stakeholders

**Timeline**: Immediate or within 24 hours for business-critical issues

---

## Blocker Tracking & Communication

### Blocker Register Template

Maintain in spreadsheet or GitHub Issues:

| ID | Blocker | Impacted Work | Owner | Severity | Status | Resolution | Due Date |
|----|---------|---------------|-------|----------|--------|------------|----------|
| B001 | API spec not finalized | Backend API | PM | High | Open | Waiting for Product review | 2026-06-10 |
| B002 | Test environment down | QA testing | Infra Lead | Critical | In Progress | Rebuilding instance | 2026-06-08 |
| B003 | Vendor delay | Payment integration | Platform | Medium | Mitigated | Using mock response | 2026-06-12 |

### Weekly Blocker Status
In weekly delivery sync:
- Review all open blockers
- Update status and estimated resolution
- Escalate if no progress
- Close resolved blockers

### Blocker Communication Template

**To**: Project team, stakeholders  
**Subject**: BLOCKER: [Item] — Impact & Next Steps

```
Blocker: [Description]
Impacted Work: [Features/timeline impact]
Severity: [Critical/High/Medium]
Current Status: [What we're doing]
Estimated Resolution: [Date or condition]
Workaround: [If available]
Escalation: [If needed, by when]
Owner: [Name and contact]
```

---

## Dependency Prevention (Proactive Measures)

### At Project Planning
- [ ] Map all known dependencies
- [ ] Involve external stakeholders early
- [ ] Identify critical path and add buffer
- [ ] Document contingency plans for high-risk dependencies
- [ ] Confirm resource availability upfront

### During Execution
- [ ] Weekly dependency check-in with cross-team leads
- [ ] Monitor third-party service health and updates
- [ ] Maintain open communication channels with dependent teams
- [ ] Escalate early if risks emerge

### At Retrospective
- [ ] Review which dependencies caused delays
- [ ] Discuss what could have been done differently
- [ ] Add learnings to project handbook or checklist
- [ ] Improve estimation for future projects

---

## Dependency Inventory for Common Scenarios

### Infrastructure/Platform Dependencies
- Cloud infrastructure provisioning (AWS, Azure, etc.)
- Database schema changes
- CI/CD pipeline setup
- Monitoring and logging setup
- Security scanning and compliance tools

**Mitigation**: Engage platform/infrastructure team early; reserve time in their schedule

### Third-Party Service Dependencies
- API availability and SLAs
- Data access or export from vendor
- Account provisioning and credentials
- Rate limits and quota adjustments

**Mitigation**: Test integration early; maintain fallback plan; document SLA expectations

### Compliance & Approval Dependencies
- Security review and sign-off
- Legal review for terms and data handling
- Privacy/GDPR compliance assessment
- Accessibility (WCAG) verification

**Mitigation**: Engage early; use checklists; build review time into schedule

### Cross-Team Dependencies
- Backend/Frontend coordination
- Platform/Product alignment
- Design/Development handoff
- QA/Release coordination

**Mitigation**: Co-plan; use shared tools and documentation; define clear handoff criteria

---

## Tools & Templates for Dependency Management

### Dependency Mapping Tool (Simple Version)
Create in project board or spreadsheet:
```
Feature → Dependency → Owner → Status → Due Date
Payment  → Stripe API → Engr   → On track → 6/10
Admin    → DB schema → Backend → At risk → 6/15
```

### Blocker Template for GitHub Issues
```markdown
# Blocker: [Title]

## Description
[What is blocked and why]

## Impact
- Feature(s) affected: 
- Timeline impact: 
- Severity: [Critical/High/Medium]

## Current Status
[What we've tried so far]

## Options
- [ ] Option A: [Description]
- [ ] Option B: [Description]

## Owner & Next Steps
Owner: [Name]
Next step: [Action]
Due: [Date]
```

---

## Metrics for Dependency Management

Track to improve:
- **Time to resolve blockers**: Target < 48 hours for Level 1–2
- **Blocker frequency**: Trending down as team improves planning
- **Dependency accuracy**: Forecast vs. actual (improve estimation)
- **Workaround effectiveness**: Did contingency plans avoid delay?

---

## Common Pitfalls & How to Avoid

| Pitfall | Impact | Prevention |
|---------|--------|----------|
| Hidden dependencies surface late | Timeline slip | Map dependencies thoroughly at planning; ask "what else?" |
| Blocker not escalated quickly | Delay compounds | Escalate within 24 hours; use "BLOCKER" tag visibly |
| Dependency owner not held accountable | Missed deadlines | Confirm commitment upfront; weekly check-ins |
| No contingency plan | Crisis response | For high-risk dependencies, plan workaround in advance |
| Stakeholders surprised | Reaction & blame | Communicate blocker status weekly; escalate early |

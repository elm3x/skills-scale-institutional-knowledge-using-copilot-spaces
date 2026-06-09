# OctoAcme — Definition of Done (DoD)

## Purpose
Establish a shared, testable checklist that clarifies when work is truly complete and ready to move to the next phase.

## When to Use
- At project planning, agree on a team-level Definition of Done
- Before starting sprint work, confirm DoD with all contributors
- During standups, use DoD to assess PR and task readiness
- At retrospectives, revisit and refine DoD based on learnings

---

## Default Definition of Done (All items apply)

### Code & Development
- [ ] Feature implemented per acceptance criteria
- [ ] Code passes style guide and linting checks
- [ ] Unit tests written and passing (coverage ≥ 80% for new code)
- [ ] Integration tests added where applicable
- [ ] Code reviewed by at least one peer; all comments addressed
- [ ] No unresolved merge conflicts
- [ ] Merged to main branch (or release branch if applicable)

### Testing & Quality
- [ ] Acceptance criteria are testable and documented
- [ ] Manual smoke test completed on feature
- [ ] Edge cases and error paths considered
- [ ] Security best practices applied (input validation, auth checks, etc.)
- [ ] Performance verified (no regressions vs. baseline)
- [ ] Accessibility requirements met (if applicable)

### Documentation & Knowledge
- [ ] Code comments and docstrings added for complex logic
- [ ] PR description includes: feature summary, link to issue, test approach
- [ ] Design decisions or trade-offs documented (if needed)
- [ ] Any new APIs or interfaces documented
- [ ] Runbook or troubleshooting guide updated (if applicable)

### Cross-Functional Sign-Off
- [ ] QA Lead confirms acceptance criteria are testable
- [ ] Technical Lead reviews design and architecture (for significant changes)
- [ ] UX/UI Designer approves visual implementation (if applicable)
- [ ] Product Manager confirms feature aligns with requirements

### Deployment Readiness
- [ ] Database migrations (if any) are tested and reversible
- [ ] Configuration changes documented
- [ ] Feature flags or rollout strategy defined (if needed)
- [ ] Rollback procedure documented
- [ ] Monitoring and alerting configured

---

## Role-Specific Definition of Done

### Developers
Before marking a task as done and requesting review:
- [ ] Code compiles and runs without errors
- [ ] Unit tests pass locally
- [ ] No console errors or warnings
- [ ] Feature works as described in acceptance criteria
- [ ] PR description is complete and links to the issue

### QA/Testing Lead
Before signing off on a feature:
- [ ] All acceptance criteria tested and passed
- [ ] No regressions detected in related features
- [ ] Edge cases and error handling tested
- [ ] Performance and load testing completed (if applicable)
- [ ] Known limitations or deferred items documented

### Product Manager
Before approval to release:
- [ ] Feature delivers on business requirements
- [ ] Success metrics are tracked and reporting is set up
- [ ] Customer and support communications are ready
- [ ] No dependency or priority conflicts

### Technical Lead
Before architectural sign-off:
- [ ] Design aligns with system architecture
- [ ] Code follows team standards and best practices
- [ ] Technical debt is not increased significantly
- [ ] Scalability and maintainability are considered

### Release Manager
Before deployment to production:
- [ ] All DoD criteria met by development and QA
- [ ] Release notes are drafted and reviewed
- [ ] Deployment and rollback procedures are tested
- [ ] Stakeholders are notified and ready
- [ ] Monitoring and alerting are active

---

## Project-Level Definition of Done

At the **project or release level**, all of the above apply, plus:

- [ ] Integration testing across all features completed
- [ ] End-to-end smoke tests passed
- [ ] Security scan completed with no critical findings
- [ ] Performance testing completed and baselines met
- [ ] Documentation (user guides, release notes, migration guides) finalized
- [ ] Stakeholder sign-off obtained
- [ ] Go/no-go decision confirmed by Release Manager

---

## Customizing Definition of Done

Teams may adjust DoD based on:
- **Project risk**: Higher-risk projects may require more testing
- **Feature complexity**: Complex features may need more documentation
- **Team maturity**: Newer teams may have more explicit checklists
- **Compliance requirements**: Regulated industries may have additional requirements

### When to Revisit DoD
- At sprint retrospectives, ask: "Did DoD help us catch issues?"
- If defects escape to production, ask: "What DoD item would have caught this?"
- Quarterly, review industry best practices and update DoD accordingly

---

## Enforcing Definition of Done

### In Pull Requests
Include a DoD checklist in the PR template:
```markdown
## Definition of Done Checklist
- [ ] Code passes CI (linting, tests, security scans)
- [ ] Unit test coverage ≥ 80%
- [ ] Acceptance criteria met
- [ ] At least one peer review completed
- [ ] Design approved by [UX/Tech Lead]
- [ ] QA checklist completed
```

### In CI/CD Pipeline
Automate checks where possible:
- Linting and formatting
- Unit test execution and coverage gates
- Security scanning
- Performance benchmarks
- Artifact generation

### In Project Board
Tag items with status:
- "Ready for Dev" (meets planning DoD)
- "In Dev" (development started)
- "In Review" (PR opened)
- "Testing" (QA checklist started)
- "Done" (all DoD criteria met)

---

## Definition of Done vs. Acceptance Criteria

| Aspect | Definition of Done | Acceptance Criteria |
|--------|-------------------|-------------------|
| **Scope** | Team-level quality standard (applies to all work) | Feature-specific requirements |
| **Owner** | Team / Project Manager | Product Manager / Stakeholder |
| **Changes** | Reviewed quarterly or less frequently | Defined per feature, may change during development |
| **Example** | "Code passes linting and unit tests" | "User can filter results by date range" |

---

## Troubleshooting Common DoD Issues

### Issue: DoD is too strict; team can't keep up
**Solution**: Prioritize essential items (e.g., tests, code review) and defer others (e.g., extensive documentation) for high-velocity sprints. Revisit in retrospective.

### Issue: Defects still escape to production despite DoD
**Solution**: Add specific test cases or checks to DoD that would have caught the defect. Example: "Edge case testing for boundary values."

### Issue: Team doesn't agree on DoD
**Solution**: Run a facilitated session to build shared DoD. Start with a default template and customize based on team input and project needs.

### Issue: DoD slows down iteration
**Solution**: Automate checks (CI/CD pipeline). Break DoD into "minimal" and "ideal" tiers. For time-sensitive hotfixes, use a simplified DoD.

---

## DoD Template for Teams to Use

```markdown
# Definition of Done Checklist

## Code Quality
- [ ] Linting passed
- [ ] Unit tests written (target: X% coverage)
- [ ] Code reviewed by peer

## Testing
- [ ] Acceptance criteria tested
- [ ] Edge cases considered

## Documentation
- [ ] Comments added for complex logic
- [ ] PR description complete

## Sign-Off
- [ ] QA Lead confirms readiness
- [ ] Product Manager approves

## Deployment
- [ ] Rollback plan documented
- [ ] Monitoring configured
```

Use this as a starting point and customize for your project and team.

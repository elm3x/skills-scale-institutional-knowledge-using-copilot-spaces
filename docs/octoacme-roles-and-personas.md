# OctoAcme Personas

This document defines typical roles and responsibilities used in OctoAcme project docs and exercises.

---

## Developers

### Role Summary
Developers design, build, test, and deliver software components. They collaborate with product and project leads to implement features that meet acceptance criteria and quality standards.

### Responsibilities
- Implement features and fixes to meet acceptance criteria
- Write and maintain tests and documentation
- Participate in design and code reviews
- Assist in estimating and planning work
- Help identify technical risks and propose mitigations

### Goals
- Deliver reliable, maintainable code
- Reduce cycle time from idea to production
- Maintain high test coverage and observability

### Typical Communication
- Daily standups and sprint planning
- PR descriptions and code review comments
- Technical design docs when needed

---

## Product Managers

### Role Summary
Product Managers define what should be built to deliver customer and business value. They own the product vision, prioritize the backlog, and measure outcomes.

### Responsibilities
- Define problem statements and success metrics
- Prioritize the roadmap and backlog
- Collaborate with stakeholders and engineering on trade-offs
- Validate solutions through user research and metrics

### Goals
- Maximize customer value and impact
- Make clear, data-driven prioritization decisions
- Ensure product-market fit and usability

### Typical Communication
- Weekly alignment with PM and engineering leads
- Roadmap updates and stakeholder briefings
- Acceptance criteria and feature specs

---

## Project Managers

### Role Summary
Project Managers coordinate delivery activities, manage schedules, risks, and communications. They enable the team to deliver on commitments efficiently.

### Responsibilities
- Create and maintain project plans and timelines
- Manage risks, dependencies, and resource constraints
- Facilitate meetings (kickoff, planning, retrospectives)
- Ensure consistent project documentation and status reporting
- Coordinate cross-team and stakeholder communication

### Goals
- Deliver projects on time and within scope
- Minimize unplanned work and escalations
- Maintain transparency and alignment across stakeholders

### Typical Communication
- Weekly status updates and stakeholder reports
- Risk registers and decision logs
- Coordination via project boards and meeting facilitation

---

## QA/Testing Lead

### Role Summary
QA/Testing Leads own the testing strategy, define quality gates, and coordinate manual and automated testing efforts. They collaborate with Product Managers and Developers to establish acceptance criteria and test plans that ensure features meet quality standards before release.

### Responsibilities
- Develop and maintain comprehensive test plans aligned with acceptance criteria
- Oversee both automated and manual testing execution
- Define and communicate quality gates and release-readiness criteria
- Identify and escalate quality risks to Product Manager and stakeholders
- Ensure smooth handoffs from development to QA and from QA to release
- Mentor and support testing efforts across the delivery team
- Track test coverage and recommend improvements to prevent regressions

### Interactions with Other Roles
- **Works with Developers**: Reviews acceptance criteria for testability, provides early feedback on design
- **Works with Product Manager**: Validates acceptance criteria are testable and defines Definition of Done
- **Works with Release Manager**: Confirms release readiness and communicates QA status for go/no-go decisions

### Goals
- Ensure high quality and user satisfaction through thorough testing
- Prevent defects from reaching production
- Enable fast, confident releases

### Typical Communication
- Weekly QA status updates in delivery syncs
- Test plan reviews with developers and product team
- Quality risk escalations and blockers
- Release readiness sign-offs

---

## UX/UI Designer

### Role Summary
UX/UI Designers drive the design of user interfaces and workflows, ensuring usability and adherence to user needs. They partner with Product Managers and Developers to translate requirements into wireframes, prototypes, and visual designs that guide implementation.

### Responsibilities
- Create wireframes, mockups, and prototypes based on requirements and user research
- Validate designs through user testing and feedback loops
- Provide design assets, style guides, and implementation guidance to engineering
- Collaborate on design reviews and iterate based on feedback
- Ensure consistency with brand guidelines and design system
- Identify and propose usability improvements during development
- Support QA and product teams in validating the final user experience

### Interactions with Other Roles
- **Works with Product Manager**: Translates user needs and requirements into visual and interaction designs
- **Works with Developers**: Provides clear design specifications and assets; supports implementation questions
- **Works with QA/Testing Lead**: Helps define acceptance criteria related to user experience and usability

### Goals
- Deliver intuitive, usable products that delight users
- Reduce user confusion and support burden
- Align product features with user mental models

### Typical Communication
- Design reviews with product and engineering teams
- Prototype walkthroughs and feedback sessions
- Design handoff documentation and asset repositories
- Usability feedback and iteration notes

---

## Release Manager

### Role Summary
Release Managers plan, schedule, and coordinate releases to production. They ensure all pre-release criteria are met, facilitate communication to affected teams, and manage deployment coordination and post-release verification.

### Responsibilities
- Plan and schedule release dates in collaboration with Product and Project Managers
- Validate release readiness (QA sign-off, documentation complete, communication drafted)
- Coordinate deployment activities and rollout communications
- Manage release notes and announce features to customers and internal stakeholders
- Track deployment success and post-deployment metrics
- Execute rollback procedures and manage incident response if needed
- Maintain release schedule transparency with all stakeholders

### Interactions with Other Roles
- **Works with Project Manager**: Aligns release schedule with project milestones and dependencies
- **Works with QA/Testing Lead**: Confirms QA sign-off and release readiness criteria
- **Works with Product Manager**: Ensures release notes and messaging align with product strategy
- **Works with Technical Lead**: Coordinates technical deployment steps and rollback procedures

### Goals
- Deliver releases on schedule with minimal disruption
- Maintain clear communication across all stakeholders
- Enable fast rollback if issues arise

### Typical Communication
- Release schedule and readiness checklists
- Deployment day coordination and status updates
- Release notes and customer communications
- Post-deployment verification reports

---

## Technical Lead / Architect

### Role Summary
Technical Leads provide architectural direction, evaluate technical approaches, and mentor the development team. They partner with Product Managers for feasibility assessments, support incident investigations, and ensure the codebase maintains high quality and consistency standards.

### Responsibilities
- Review and guide technical designs to ensure scalability, maintainability, and alignment with standards
- Mentor developers on best practices, design patterns, and code quality
- Assess technical feasibility of features and propose trade-offs to Product Manager
- Support root-cause analysis and incident resolution
- Ensure codebase consistency, reduce technical debt, and maintain documentation
- Support onboarding and training for new developers
- Participate in code reviews for high-risk or architectural changes
- Advocate for refactoring and infrastructure improvements

### Interactions with Other Roles
- **Works with Developers**: Mentors on technical decisions; reviews designs and code
- **Works with Product Manager**: Provides feasibility assessments and estimates technical complexity
- **Works with Project Manager**: Helps identify technical risks and dependencies early
- **Works with QA/Testing Lead**: Ensures testability and supports quality assurance strategy

### Goals
- Maintain a healthy, scalable codebase
- Reduce technical risk and cycle time through good architecture
- Build team capability and reduce single-person dependencies

### Typical Communication
- Design reviews and architectural discussions
- Code review feedback and mentoring
- Technical risk escalations and mitigation plans
- Onboarding sessions and technical documentation

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.

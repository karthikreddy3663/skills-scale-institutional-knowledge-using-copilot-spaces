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

## Release Manager

### Role Summary
Release Managers own release readiness and coordinate the activities that move a validated change into staging and production.

### Responsibilities
- Maintain the release checklist and confirm all readiness requirements are complete
- Coordinate deployment windows, staging verification, production deployment, and communication
- Confirm rollback or mitigation plans and release monitoring expectations
- Track release dependencies and escalate schedule or readiness concerns

### Goals
- Deliver releases predictably and with minimal customer risk
- Ensure rollback and operational coordination are prepared before deployment
- Improve consistency across patch, minor, and major releases

### Typical Communication
- Release readiness reviews with the Project Manager and Product Manager
- Deployment and verification updates with Developers and QA/Testing
- Release announcements and known-issue summaries for stakeholders and Support

### Interactions with Existing Roles
- Works with Project Managers to coordinate schedules, dependencies, risks, and escalations
- Works with Product Managers to confirm scope, release messaging, and stakeholder impact
- Works with Developers to confirm implementation readiness and rollback steps
- Works with QA/Testing to verify acceptance criteria, smoke tests, and release evidence

---

## Security Lead

### Role Summary
Security Leads establish security expectations, guide risk-based decisions, and verify that significant security concerns are addressed before release.

### Responsibilities
- Review threat models, vulnerabilities, security findings, and proposed mitigations
- Define required security checks for the project and prioritize remediation with delivery teams
- Advise on security risks that affect scope, schedule, or release decisions
- Track unresolved security issues and escalation needs

### Goals
- Reduce security risk in delivered features and integrations
- Make security ownership and remediation expectations clear
- Prevent known high-risk issues from reaching production without a documented decision

### Typical Communication
- Security reviews during planning and before release
- Risk and remediation updates with the Project Manager
- Technical guidance and verification with Developers and QA/Testing

### Interactions with Existing Roles
- Works with Developers to validate secure design and implementation and resolve findings
- Works with QA/Testing to ensure security checks and critical scenarios are tested
- Works with Project Managers to record risks, ownership, deadlines, and escalations
- Works with Product Managers to communicate trade-offs affecting scope, priority, or timing

---

## Support Lead

### Role Summary
Support Leads represent operational readiness and customer impact throughout delivery and release.

### Responsibilities
- Review release notes, migration steps, known issues, and support procedures
- Prepare support teams for anticipated customer questions and incidents
- Coordinate customer-facing incident updates and collect feedback after release
- Share recurring support themes that should inform product and technical improvements

### Goals
- Improve customer readiness for releases and operational changes
- Reduce support response time and avoidable customer confusion
- Feed real customer and incident experience back into prioritization

### Typical Communication
- Pre-release readiness reviews with Product Managers, Project Managers, and Release Managers
- Known-issue and troubleshooting updates with Developers and QA/Testing
- Customer-impact and incident updates for stakeholders

### Interactions with Existing Roles
- Works with Product Managers to represent customer needs and identify priority improvements
- Works with Developers and QA/Testing to clarify known issues, fixes, and troubleshooting steps
- Works with Project Managers to coordinate release communications and operational dependencies
- Works with Stakeholders to provide clear customer impact and status information

---

## Data/Analytics Lead

### Role Summary
Data and Analytics Leads define how project outcomes will be measured and validate whether delivered work achieves the intended impact.

### Responsibilities
- Translate product goals into measurable success metrics and reporting plans
- Review instrumentation, data quality, reporting access, and metric definitions
- Analyze release and adoption outcomes and recommend follow-up actions
- Communicate evidence, uncertainty, and validation limits to decision-makers

### Goals
- Enable reliable, data-informed product and delivery decisions
- Improve confidence that success metrics reflect the intended outcome
- Identify adoption, quality, or performance gaps early

### Typical Communication
- Metric and measurement planning with Product Managers
- Instrumentation and data-validation work with Developers
- Status, outcome, and risk reporting with Project Managers and stakeholders

### Interactions with Existing Roles
- Works with Product Managers to define success criteria and interpret outcomes
- Works with Developers to ensure required events, data quality checks, and observability are implemented
- Works with Project Managers to include measurement milestones and evidence in plans and reports
- Works with Stakeholders to explain results and recommend evidence-based iterations

---

## Stakeholder Liaison/Executive Sponsor

### Role Summary
Stakeholder Liaisons or Executive Sponsors provide organizational authority, strategic alignment, and escalation support for project decisions.

### Responsibilities
- Confirm that project goals remain aligned with business priorities
- Resolve cross-organizational decisions and remove significant impediments
- Sponsor stakeholder communication and promote timely participation
- Approve or escalate changes with material schedule, scope, budget, or risk impact

### Goals
- Maintain executive alignment and clear sponsorship
- Speed resolution of high-impact cross-team decisions
- Connect project outcomes to organizational priorities

### Typical Communication
- Milestone and risk updates with Project Managers
- Strategic trade-off discussions with Product Managers
- Decision summaries and outcome reviews for stakeholders

### Interactions with Existing Roles
- Works with Project Managers to receive escalations and sponsor risk or resource decisions
- Works with Product Managers to resolve value, priority, scope, and strategic trade-offs
- Works with Developers and QA/Testing to reinforce decisions that require organizational support
- Provides oversight and removes obstacles for the broader delivery team

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.


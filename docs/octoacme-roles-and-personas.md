# OctoAcme Personas

This document defines typical roles and responsibilities used in OctoAcme project docs and exercises. Assignments may be adapted to project size; one person may hold more than one role when ownership remains explicit.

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

## Scrum Masters / Delivery Facilitators

### Role Summary
Scrum Masters or delivery facilitators help the delivery team use its agreed ways of working, improve collaboration, and keep impediments visible. The role facilitates the process rather than owning product scope or the project plan.

### Responsibilities
- Facilitate sprint planning, standups, reviews, and retrospectives when requested by the team
- Help surface and coordinate removal of delivery impediments
- Coach the team on its agreed workflow and continuous improvement practices
- Identify recurring process bottlenecks and bring them to retrospectives

### Goals
- Help the team maintain a sustainable, predictable flow of work
- Enable focused collaboration and continuous improvement
- Make blockers and process issues visible early

### Typical Communication
- Team ceremonies and working agreements
- Impediment updates with the Project Manager and relevant owners
- Retrospective actions and follow-up with the team

### Interactions with Existing Roles
- Partners with the Project Manager on delivery blockers and process risks; the Project Manager retains responsibility for the integrated plan, schedule, and stakeholder status.
- Works with the Product Manager to keep refinement and planning focused on prioritized work; the Product Manager retains backlog priority and product decisions.
- Helps developers collaborate and resolve workflow impediments without directing technical implementation.

---

## Release Managers / Release Coordinators

### Role Summary
Release managers coordinate readiness and communication for a release across delivery, quality, and operations. In smaller projects, these responsibilities may be shared by the Project Manager and technical leads.

### Responsibilities
- Maintain the release checklist, schedule, and readiness status
- Coordinate confirmation of acceptance criteria, CI, security checks, smoke tests, and rollback or mitigation plans
- Track release dependencies and unresolved go/no-go items
- Coordinate deployment communications and post-release verification

### Goals
- Make releases predictable and auditable
- Reduce deployment risk and missed handoffs
- Ensure stakeholders know release status and required actions

### Typical Communication
- Release readiness reviews and deployment coordination
- Status updates with the Project Manager, developers, QA, and operations
- Release notes and stakeholder announcements

### Interactions with Existing Roles
- Coordinates the release timeline with the Project Manager, who retains ownership of the overall project schedule and escalations.
- Confirms scope and acceptance expectations with the Product Manager, who owns product trade-offs and approval of product outcomes.
- Collects readiness evidence from developers and QA/testing; the release manager coordinates the decision process but does not replace technical or quality sign-off.
- Partners with the Support/Operations Lead on monitoring, incident contacts, and post-deploy verification.

---

## QA Leads / Test Managers

### Role Summary
QA leads establish a practical quality strategy and coordinate validation across the project. They complement, rather than replace, the quality ownership shared by the whole delivery team.

### Responsibilities
- Define the test approach, coverage priorities, and quality gates with the team
- Coordinate test planning, exploratory testing, and automation strategy
- Validate that acceptance criteria are testable and record test outcomes and quality risks
- Raise defects and communicate release-blocking issues to the appropriate owners

### Goals
- Detect important defects early and provide clear evidence of release readiness
- Align testing effort with product risks and user impact
- Improve repeatability and maintainability of quality checks

### Typical Communication
- Test plans, quality reports, and defect tracking
- Acceptance criteria reviews with the Product Manager
- Testability and defect triage discussions with developers and the Project Manager

### Interactions with Existing Roles
- Works with the Product Manager to clarify acceptance criteria and risk priorities; the Product Manager decides product scope and acceptable trade-offs.
- Collaborates with developers on testability, automation, and defect resolution; developers remain responsible for testing their code and fixing defects.
- Shares quality risks and readiness evidence with the Project Manager and Release Manager for planning and release coordination.

---

## Security Leads / Security Champions

### Role Summary
Security leads or champions help teams include security requirements and risk management throughout delivery. They coordinate with security specialists where required and do not replace formal security review or incident-response ownership.

### Responsibilities
- Identify applicable security requirements and help incorporate them into design and acceptance criteria
- Coordinate threat and security-risk reviews with appropriate specialists
- Track security findings, remediation owners, and escalation status
- Help developers follow secure development practices and required security checks

### Goals
- Surface security risks early and ensure findings have accountable owners
- Support secure designs and timely remediation
- Make security requirements and release decisions transparent

### Typical Communication
- Design and risk reviews with developers and security specialists
- Security findings and mitigation status with the Project Manager
- Requirements and risk trade-offs with the Product Manager and Release Manager

### Interactions with Existing Roles
- Partners with developers to identify and remediate technical findings; developers own implementation of fixes.
- Advises the Product Manager on security implications of scope and acceptance criteria; product prioritization remains with the Product Manager, subject to required security controls.
- Keeps the Project Manager informed of security risks and dependencies for the risk register and escalation path.
- Coordinates with the Release Manager on required security checks before release and follows the security incident runbook for incidents.

---

## Support / Operations Leads

### Role Summary
Support or operations leads represent production support and service reliability needs across delivery and release. Depending on the project, these responsibilities may be held by an on-call or customer-support representative.

### Responsibilities
- Define operational readiness needs, including monitoring, alerting, runbooks, and support handoffs
- Identify service, deployment, and customer-support risks during planning
- Coordinate incident contacts and post-release monitoring
- Bring recurring customer issues and operational learnings into backlog and retrospective discussions

### Goals
- Ensure teams can detect, triage, and respond to production issues
- Reduce avoidable support burden and improve service reliability
- Close the feedback loop between customer experience and product improvements

### Typical Communication
- Operational readiness reviews and runbook updates
- Release coordination with developers, QA, and the Release Manager
- Incident and customer-impact updates with the Project Manager and stakeholders

### Interactions with Existing Roles
- Works with developers on observability, deployment, and operational documentation; developers implement changes to the product.
- Advises the Product Manager on customer impact and operational feedback to inform prioritization.
- Coordinates readiness and post-release verification with the Release Manager and communicates project-level risks to the Project Manager.
- Partners with QA/testing to ensure critical operational and recovery scenarios are included in validation.

---

## UX / Design Leads

### Role Summary
UX or design leads translate user needs into coherent, usable experiences and help ensure design decisions are understood by the delivery team.

### Responsibilities
- Plan and conduct appropriate user research and usability validation
- Develop and maintain interaction designs, prototypes, and design guidance
- Identify accessibility and usability requirements for acceptance criteria
- Collaborate with developers to resolve design questions and assess implementation trade-offs

### Goals
- Deliver usable and accessible experiences aligned with user needs
- Reduce ambiguity and rework between design and implementation
- Provide evidence to inform product decisions

### Typical Communication
- Research findings and design reviews with the Product Manager and stakeholders
- Design specifications and implementation discussions with developers
- Usability risks and dependencies with the Project Manager

### Interactions with Existing Roles
- Works with the Product Manager to align research, user needs, and experience proposals with product outcomes; product scope and priority remain with the Product Manager.
- Collaborates with developers on feasibility and implementation while preserving agreed user experience and accessibility requirements.
- Shares research, design dependencies, and risks with the Project Manager for integration into the delivery plan.
- Partners with QA/testing to make usability and accessibility expectations verifiable.

---

## Data / Analytics Leads

### Role Summary
Data or analytics leads help teams define how project outcomes will be measured and ensure reliable data is available for decisions.

### Responsibilities
- Translate success metrics into instrumentation and reporting requirements
- Define data quality, privacy, and measurement considerations with relevant specialists
- Coordinate dashboards or analysis needed to assess outcomes
- Explain limitations and insights from collected data to the team

### Goals
- Make project success measurable and evidence-based
- Improve confidence in product and delivery decisions
- Ensure measurement is aligned with intended user and business outcomes

### Typical Communication
- Metric definition and instrumentation discussions with the Product Manager and developers
- Data dependencies and reporting status with the Project Manager
- Outcome reviews with stakeholders after release

### Interactions with Existing Roles
- Partners with the Product Manager to define success measures and interpret results; the Product Manager owns product goals and prioritization.
- Works with developers to define and validate instrumentation and data quality requirements; developers implement agreed technical changes.
- Coordinates analytics dependencies with the Project Manager and reports outcome evidence to stakeholders through the agreed status cadence.
- Consults relevant privacy or security specialists when measurement involves sensitive data or additional controls.

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.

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

## Release Manager / Delivery Lead

### Role Summary
Release Managers or Delivery Leads coordinate delivery readiness and ensure that deployments are controlled, observable, and communicated.

### Responsibilities
- Coordinate release readiness, schedules, and deployment windows
- Confirm rollback and mitigation plans
- Track release dependencies and release-day risks
- Coordinate release notes and stakeholder communications
- Facilitate go/no-go decisions with delivery and business owners

### Goals
- Deploy changes safely and predictably
- Minimize release-related disruption
- Maintain clear release accountability and evidence

### Typical Communication
- Release checklists and deployment plans
- Go/no-go meetings and release status updates
- Release notes and rollback communications

### Interactions with Existing Roles
- Works with Project Managers on timelines, dependencies, and risk escalation.
- Coordinates with Developers on merge, deployment, and rollback readiness.
- Uses QA/Testing evidence to verify acceptance and production readiness.
- Communicates plans and outcomes to Stakeholders, Support, and Operations.

---

## QA Lead

### Role Summary
QA Leads define and coordinate the quality strategy used to verify that changes meet acceptance criteria and quality standards.

### Responsibilities
- Define test scope, strategy, and quality gates
- Identify test coverage gaps and high-risk scenarios
- Coordinate automated and manual test activities
- Validate acceptance criteria and defect readiness
- Report quality risks for release decisions

### Goals
- Prevent defects from reaching customers
- Provide consistent, evidence-based quality decisions
- Increase testability and release confidence

### Typical Communication
- Test plans and coverage reports
- Defect triage notes and quality risk summaries
- Release readiness recommendations

### Interactions with Existing Roles
- Partners with Product Managers to clarify acceptance criteria and priority risks.
- Works with Developers on testability, automation, and defect remediation.
- Coordinates with Project Managers on quality dependencies and escalations.
- Aligns with Release Managers on release gates and with Operations on operational test scenarios.

---

## UX Designer / User Researcher

### Role Summary
UX Designers and User Researchers represent customer needs by identifying usability problems, shaping accessible experiences, and validating solutions.

### Responsibilities
- Conduct customer and usability research
- Create interaction designs and accessibility requirements
- Validate prototypes and releases with representative users
- Communicate customer evidence and trade-offs
- Support consistent and usable experience patterns

### Goals
- Improve customer value and usability
- Reduce design rework through early validation
- Ensure solutions include accessibility and inclusion considerations

### Typical Communication
- Research plans and findings
- User flows, prototypes, and design specifications
- Usability test results and design rationale

### Interactions with Existing Roles
- Collaborates with Product Managers to define problems, outcomes, and priorities.
- Works with Developers on feasible implementation and design quality.
- Presents customer findings to Stakeholders and Project Managers for decisions.
- Partners with QA/Testing on accessibility and usability acceptance criteria.

---

## Security / Compliance Lead

### Role Summary
Security and Compliance Leads identify protection requirements and ensure that security, privacy, and regulatory risks are addressed through delivery.

### Responsibilities
- Identify applicable security and compliance requirements
- Review threat models, controls, and exceptions
- Provide secure implementation guidance
- Validate required security testing and evidence
- Coordinate incident or compliance escalations

### Goals
- Reduce security and compliance risk
- Make control expectations clear during planning
- Preserve customer and organizational trust

### Typical Communication
- Risk assessments and threat models
- Security review findings and remediation plans
- Compliance evidence and exception records

### Interactions with Existing Roles
- Advises Product Managers and Project Managers on constraints, priorities, and risk.
- Supports Developers with secure design and remediation guidance.
- Partners with QA/Testing on security validation and release evidence.
- Coordinates with Operations and Release Managers on security deployment gates and incident readiness.

---

## Operations / Site Reliability Engineering (SRE)

### Role Summary
Operations and SRE personas ensure that systems are service-ready, observable, supportable, and maintainable in production.

### Responsibilities
- Define service readiness and operational requirements
- Establish monitoring, alerting, capacity, and recovery expectations
- Support deployment and rollback procedures
- Participate in incident response and operational testing
- Coordinate operational handoffs between delivery and support teams

### Goals
- Improve availability and recovery
- Reduce operational toil and unplanned work
- Keep production behavior observable and diagnosable

### Typical Communication
- Service readiness reviews and runbooks
- Dashboards, alerts, and capacity plans
- Incident summaries and post-incident actions

### Interactions with Existing Roles
- Partners with Developers on reliability, telemetry, and implementation trade-offs.
- Works with QA/Testing on operational and recovery scenarios.
- Provides delivery and operational risks to Project Managers.
- Coordinates release execution with Release Managers and incident communications with Support.

---

## Support / Customer Success Lead

### Role Summary
Support and Customer Success Leads represent customer and operational impact before and after release.

### Responsibilities
- Identify supportability and customer-impact risks
- Prepare knowledge, training, and escalation materials
- Surface adoption and customer feedback
- Communicate known issues and service impacts
- Coordinate customer-facing incident updates

### Goals
- Improve customer readiness and satisfaction
- Reduce avoidable support volume
- Bring customer evidence into delivery decisions

### Typical Communication
- Support readiness checklists and knowledge articles
- Customer feedback summaries
- Known-issue and incident communications

### Interactions with Existing Roles
- Provides customer signals to Product Managers for prioritization.
- Alerts Project Managers and Release Managers to release or support risks.
- Coordinates with Operations and Developers during incidents and remediation.
- Helps Stakeholders understand customer impact and prepares teams for adoption.

---

## Data / Analytics Lead

### Role Summary
Data and Analytics Leads ensure that project outcomes are measurable, instrumentation is reliable, and decisions are informed by evidence.

### Responsibilities
- Define success metrics and instrumentation requirements
- Validate event and reporting quality
- Analyze adoption and outcome data
- Identify measurement limitations or biases
- Communicate findings and follow-up hypotheses

### Goals
- Make product and delivery outcomes measurable
- Improve confidence in data-informed decisions
- Identify when a solution is or is not delivering value

### Typical Communication
- Measurement plans and metric definitions
- Data quality reports and dashboards
- Experiment and outcome analysis

### Interactions with Existing Roles
- Works with Product Managers to translate goals into measurable hypotheses and success metrics.
- Coordinates with Developers on event, telemetry, and dashboard implementation.
- Partners with QA/Testing on data validation.
- Provides evidence and status updates to Project Managers and Stakeholders.

---

## Cross-Team Dependency Coordinator

### Role Summary
A Cross-Team Dependency Coordinator maintains visibility across teams and ensures that shared work does not become an implicit, unowned commitment.

### Responsibilities
- Identify cross-team dependencies and decision points
- Track dependency owners and target dates
- Surface conflicts and blockers in delivery forums
- Escalate unresolved dependencies through the agreed management path
- Confirm that dependency completion evidence is recorded

### Goals
- Prevent hidden cross-team delivery risks
- Improve predictability for multi-team work
- Make dependency ownership explicit

### Typical Communication
- Dependency maps and status updates
- Cross-team planning and risk reviews
- Escalation summaries and decision logs

### Interactions with Existing Roles
- Works with Project Managers and delivery leads to maintain an integrated schedule.
- Coordinates with Product Managers when dependencies affect scope or prioritization.
- Connects Developers, QA, Operations, and other specialized roles to resolve cross-team blockers.
- Gives Stakeholders a clear view of decisions and impacts outside the direct delivery team.

---

## Persona Adoption and Lifecycle

Teams may assign multiple personas to one person or omit a persona when the responsibility is covered by an existing role. The role should be explicit whenever unclear ownership could delay delivery, hide risk, or weaken an important quality gate.

| Persona | Initiation and planning | Execution and delivery | Release and close |
| --- | --- | --- | --- |
| Release Manager / Delivery Lead | Assess release constraints and dependencies | Coordinate readiness and go/no-go evidence | Manage deployment, communications, and rollback |
| QA Lead | Define test approach and quality risks | Coordinate testing and defect evidence | Confirm acceptance and release quality gates |
| UX Designer / User Researcher | Validate the problem and user needs | Review designs and usability throughout delivery | Validate customer experience and capture feedback |
| Security / Compliance Lead | Identify obligations and early security risks | Review controls and remediation | Confirm security evidence and exceptions |
| Operations / SRE | Define service and operational requirements | Implement observability and recovery practices | Support deployment, verification, and incidents |
| Support / Customer Success Lead | Surface customer and support impact | Prepare support and customer communications | Collect adoption feedback and known issues |
| Data / Analytics Lead | Define success measures and instrumentation | Validate data quality and delivery telemetry | Measure outcomes and follow-up needs |
| Cross-Team Dependency Coordinator | Map dependencies and owners | Track and escalate unresolved handoffs | Confirm dependency closure and capture learnings |

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.


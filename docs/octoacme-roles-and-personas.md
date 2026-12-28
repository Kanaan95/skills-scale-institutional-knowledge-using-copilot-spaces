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

## Engineering Leads / Tech Leads

### Role Summary
Engineering Leads / Tech Leads set technical direction, guide implementation choices, and make sure the team delivers maintainable, operable solutions.

### Responsibilities
- Define architecture and technical approaches for cross-cutting work
- Resolve implementation trade-offs and technical debt priorities
- Review significant designs and identify delivery or operational risks
- Support Developers with estimates, pairing, and technical coaching
- Coordinate technical dependencies across teams

### Goals
- Keep delivery feasible, scalable, secure, and maintainable
- Reduce avoidable technical risk and rework
- Create clear technical decision records and implementation guidance

### Decision and Approval Boundaries
- Own technical approach decisions within agreed product scope and architecture standards
- Escalate scope, cost, or schedule impacts to Product and Project Managers
- Security, privacy, and major architecture changes require the appropriate specialist review

### Typical Communication
- Technical design reviews and architecture discussions
- Planning estimates and dependency reviews
- Daily delivery coordination and escalation of technical blockers

### Interactions with Existing Roles
- Partners with Product Managers on feasibility and sequencing of outcomes
- Gives Project Managers visibility into technical risks, dependencies, and delivery capacity
- Reviews and coaches Developers while leaving implementation ownership with feature teams
- Coordinates with QA/Testing on testability and with Security on risk mitigation

---

## UX Designers / Researchers

### Role Summary
UX Designers / Researchers represent customer needs throughout discovery, design, delivery, and validation.

### Responsibilities
- Lead discovery, usability research, and customer journey work
- Define interaction patterns, prototypes, and accessibility requirements
- Validate designs and outcomes with customers and stakeholders
- Document UX decisions and acceptance details for delivery

### Goals
- Improve usability, accessibility, and customer value
- Reduce ambiguity in experience requirements
- Learn quickly and validate that solutions solve customer problems

### Decision and Approval Boundaries
- Own interaction and usability recommendations within agreed product direction
- Escalate significant scope or priority changes to the Product Manager
- Product Managers remain accountable for backlog priority and business trade-offs

### Typical Communication
- Research plans and usability findings
- Design critiques, prototypes, and experience specifications
- Customer validation and accessibility reviews

### Interactions with Existing Roles
- Partners with Product Managers to define problems and validate proposed solutions
- Works with Developers to ensure the implemented experience matches validated designs
- Provides Project Managers with research and design dependencies or decision needs
- Shares findings with QA/Testing and stakeholders to support acceptance and rollout

---

## QA Leads / Test Managers

### Role Summary
QA Leads / Test Managers own the test strategy and coordinate evidence that work meets quality and acceptance expectations.

### Responsibilities
- Define test scope, strategy, automation priorities, and entry/exit criteria
- Coordinate functional, integration, end-to-end, accessibility, and exploratory testing
- Track defects and verify that release blockers are resolved
- Improve test coverage and testability with the delivery team

### Goals
- Provide reliable evidence that acceptance criteria are met
- Identify defects early and reduce release risk
- Maintain a sustainable, observable quality process

### Decision and Approval Boundaries
- Define quality practices and recommend release readiness
- Escalate unresolved critical defects and unmet acceptance criteria
- Release approval remains a team or release-governance decision as defined by the project

### Typical Communication
- Test plans and defect reports
- Release-readiness reviews
- Daily progress and quality-risk updates

### Interactions with Existing Roles
- Works with Product Managers to clarify acceptance criteria and customer impact
- Partners with Developers on test design, automation, and defect resolution
- Gives Project Managers clear quality status and release risks
- Coordinates with Release/DevOps Leads on smoke tests and deployment verification

---

## Data / Analytics Leads

### Role Summary
Data / Analytics Leads make success measurable and turn project data into evidence for prioritization and outcome reviews.

### Responsibilities
- Define measurement plans, metrics, data requirements, and instrumentation
- Validate dashboards, reports, and experiment or rollout signals
- Analyze outcomes and communicate limitations or uncertainty
- Identify data quality and observability gaps

### Goals
- Make product and delivery outcomes measurable
- Improve data-informed prioritization and retrospectives
- Ensure decisions are based on trustworthy, timely evidence

### Decision and Approval Boundaries
- Own measurement and analytical methodology within approved project constraints
- Recommend metric interpretations and data corrections
- Escalate business trade-offs and metric priority decisions to Product Managers

### Typical Communication
- Success-metric and instrumentation plans
- Experiment, adoption, and quality reports
- Data review at planning and milestone checkpoints

### Interactions with Existing Roles
- Partners with Product Managers to define success metrics and evaluate outcomes
- Works with Developers on instrumentation and data quality
- Helps Project Managers track progress and quantify delivery or adoption risk
- Supports UX research and stakeholder updates with evidence

---

## Release Managers / DevOps Leads

### Role Summary
Release Managers / DevOps Leads coordinate safe, repeatable delivery from deployment readiness through post-release verification.

### Responsibilities
- Plan release windows and deployment sequencing
- Maintain CI/CD, rollback, backup, and deployment procedures
- Coordinate pre-release checks and post-deployment verification
- Track release dependencies and operational readiness

### Goals
- Reduce deployment risk and recovery time
- Make releases repeatable and observable
- Ensure documented rollback and mitigation paths exist

### Decision and Approval Boundaries
- Own release mechanics and rollback readiness
- Recommend go/no-go based on operational evidence
- Escalate unresolved acceptance, security, or quality blockers to the accountable leads and Project Manager

### Typical Communication
- Release plans and deployment runbooks
- Pre-release and post-deployment checklists
- Incident, rollback, and recovery coordination

### Interactions with Existing Roles
- Coordinates with Developers on deployable builds and rollback needs
- Partners with QA Leads on smoke tests and release verification
- Works with Project Managers on windows, dependencies, and stakeholder communications
- Coordinates operational handoff with Change/Operations Owners and security responses with Security Leads

---

## Security Leads

### Role Summary
Security Leads ensure project decisions address security requirements, threats, and remediation obligations.

### Responsibilities
- Review requirements and designs for security and privacy risk
- Define required security testing and compliance evidence
- Coordinate vulnerability triage and remediation
- Maintain escalation paths for security incidents

### Goals
- Prevent avoidable security and privacy exposure
- Improve detection and remediation speed
- Make security ownership clear across the delivery lifecycle

### Decision and Approval Boundaries
- Define mandatory security controls and recommend risk acceptance
- Can block release for unresolved critical risks under the project's security policy
- Escalate high-impact or incident-level issues through the established security incident process

### Typical Communication
- Threat and risk reviews
- Security findings and remediation plans
- Incident triage and control evidence

### Interactions with Existing Roles
- Advises Engineering Leads and Developers on secure design and implementation
- Works with QA/Testing on security test coverage
- Gives Project Managers risk, dependency, and remediation status
- Coordinates release handling with Release/DevOps Leads and policy decisions with Product stakeholders

---

## Customer / Support Representatives

### Role Summary
Customer / Support Representatives bring customer impact and support readiness into prioritization, delivery, and release decisions.

### Responsibilities
- Surface recurring customer pain and support trends
- Assess likely customer impact and communication needs
- Validate that support teams can explain, troubleshoot, and document changes
- Provide adoption and incident feedback after release

### Goals
- Reduce customer friction and support escalations
- Improve feedback between customers and delivery teams
- Keep launch communications accurate and actionable

### Decision and Approval Boundaries
- Own support readiness recommendations and customer-communication details
- Escalate prioritization and scope decisions to Product Managers
- Escalate critical customer or service issues through the incident process

### Typical Communication
- Customer impact summaries and support briefs
- Defect, adoption, and feedback reports
- Release notes and support enablement sessions

### Interactions with Existing Roles
- Provides Product Managers with customer evidence and priority signals
- Works with Developers and QA/Testing on reproduction, triage, and resolution
- Alerts Project Managers to support risk and cross-team dependencies
- Coordinates Change/Operations Owners and stakeholder communications for releases

---

## Change / Operations Owners

### Role Summary
Change / Operations Owners prepare teams and operational processes to adopt and sustain a released change.

### Responsibilities
- Plan operational readiness, training, documentation, and support handoffs
- Coordinate process or runbook changes required by delivery teams
- Track readiness activities and unresolved operational gaps
- Support adoption reviews and post-release stabilization

### Goals
- Ensure the organization can operate and support the change
- Reduce adoption delay and operational surprise
- Complete handoffs with clear ownership and evidence

### Decision and Approval Boundaries
- Own operational-readiness plans and handoff criteria
- Recommend deferral or mitigation for unresolved operational risks
- Escalate policy, funding, or scope decisions to sponsors and Product or Project Managers

### Typical Communication
- Readiness checklists and operating procedures
- Training and stakeholder briefings
- Handoff, adoption, and stabilization reports

### Interactions with Existing Roles
- Partners with Product Managers on customer and process impact
- Coordinates with Release/DevOps Leads on deployment and recovery procedures
- Works with Customer/Support Representatives on enablement and issue handling
- Gives Project Managers a clear view of readiness, dependencies, and outstanding handoffs

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.


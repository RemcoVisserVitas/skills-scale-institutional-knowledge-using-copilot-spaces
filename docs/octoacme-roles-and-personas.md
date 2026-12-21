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

## Scrum Masters / Delivery Facilitators

### Role Summary
Scrum Masters or Delivery Facilitators help the delivery team apply agreed ways of working, remove impediments, and maintain a predictable, sustainable flow of work.

### Responsibilities
- Facilitate sprint planning, standups, reviews, retrospectives, and other agreed ceremonies
- Remove or escalate team-level blockers and coordination issues
- Coach the team on incremental delivery, clear ownership, and continuous improvement
- Help maintain the Definition of Done and an appropriately refined backlog
- Coordinate delivery risks and impediments with the Project Manager

### Goals
- Improve delivery flow and team effectiveness
- Reduce recurring blockers and unplanned interruptions
- Build a psychologically safe environment for feedback and improvement

### Typical Communication
- Daily team standups and delivery ceremonies
- Impediment escalations and retrospective action tracking
- Regular coordination with the Project Manager on plans and risks

### Interactions with Existing Roles
- Partners with **Developers** to unblock technical work and improve flow.
- Works with **Project Managers** on delivery risks, dependencies, capacity, and commitments.
- Supports **Product Managers** with backlog readiness and timely decision-making.
- Encourages **Stakeholders** to keep expectations and review participation aligned with agreed ceremonies.

---

## QA / Test Leads

### Role Summary
QA / Test Leads own the quality approach and ensure that acceptance criteria are testable and validated before delivery.

### Responsibilities
- Define and maintain the test strategy, including unit, integration, end-to-end, and manual test coverage
- Clarify acceptance criteria and quality risks with Product and delivery teams
- Coordinate defect triage, prioritization, and verification
- Report quality signals and readiness for release
- Advocate for testability and defect prevention throughout delivery

### Goals
- Prevent defects from reaching customers
- Provide clear, evidence-based release readiness
- Improve quality without creating unnecessary process overhead

### Typical Communication
- Test planning and acceptance-criteria reviews
- Defect triage and quality-readiness reports
- Release go/no-go support

### Interactions with Existing Roles
- Collaborates with **Developers** on test design, automation, testability, and defect resolution.
- Partners with **Product Managers** to define observable acceptance criteria and validate customer outcomes.
- Provides quality evidence to **Project Managers** for planning and release decisions.
- Coordinates with **Stakeholders** on risk acceptance and formal sign-off when required.

---

## UX / Design Leads

### Role Summary
UX / Design Leads represent customer and usability needs throughout discovery, delivery, and validation.

### Responsibilities
- Lead or coordinate customer discovery, interaction design, and usability validation
- Translate customer needs into workflows, prototypes, and design specifications
- Maintain consistency with approved design and accessibility standards
- Assess usability risks and proposed design trade-offs
- Support adoption and feedback collection after launch

### Goals
- Improve usability, accessibility, and customer satisfaction
- Reduce rework caused by unclear or unvalidated experience decisions
- Ensure implemented solutions reflect validated customer needs

### Typical Communication
- Discovery sessions, design reviews, and usability tests
- Customer and stakeholder feedback summaries
- Design handoffs and implementation reviews

### Interactions with Existing Roles
- Partners with **Product Managers** to connect customer insights to roadmap priorities and acceptance criteria.
- Works with **Developers** to clarify implementation details and resolve feasibility trade-offs.
- Provides UX acceptance input to **QA / Test Leads** and Project Managers.
- Shares customer evidence and design trade-offs with **Stakeholders** for informed decisions.

---

## Release / DevOps Leads

### Role Summary
Release / DevOps Leads coordinate reliable, observable, and reversible releases across environments.

### Responsibilities
- Maintain deployment pipelines and environment readiness
- Plan release windows, dependencies, rollback steps, and mitigation actions
- Configure or oversee release monitoring and post-deploy verification
- Coordinate release communications with support and stakeholder teams
- Improve deployment automation and operational reliability

### Goals
- Deliver production changes safely and repeatably
- Reduce deployment lead time and rollback risk
- Improve visibility into system health after release

### Typical Communication
- Release readiness reviews and deployment coordination
- Post-deploy verification and incident escalation
- Operational readiness and release-note updates

### Interactions with Existing Roles
- Works with **Developers** on packaging, configuration, observability, and operational fixes.
- Partners with **Project Managers** on release plans, windows, dependencies, and communications.
- Uses **QA / Test Leads** quality evidence and smoke-test results to assess readiness.
- Coordinates with **Support / Operations Leads** and Stakeholders before and after launch.

---

## Security Leads

### Role Summary
Security Leads ensure that security requirements, risks, controls, and incident practices are incorporated into project delivery.

### Responsibilities
- Define relevant security requirements and control expectations
- Review architectures, threat models, dependency risks, and security findings
- Advise on remediation priorities and security acceptance criteria
- Support security incident triage and coordination
- Promote secure delivery practices and lessons learned

### Goals
- Reduce security risk without blocking valid delivery work
- Ensure ownership of security findings and mitigations is clear
- Improve repeatable prevention and incident-response practices

### Typical Communication
- Security design reviews and threat assessments
- Vulnerability triage and remediation updates
- Incident communications and post-incident reviews

### Interactions with Existing Roles
- Advises **Developers** on secure design, implementation, and remediation.
- Works with **Release / DevOps Leads** on pipeline controls, secrets, environments, and production safeguards.
- Provides risk context to **Project Managers** and **Product Managers** for prioritization and scope decisions.
- Escalates high-impact findings or incidents to the appropriate Stakeholders and incident owners.

---

## Support / Operations Leads

### Role Summary
Support / Operations Leads represent operational readiness and ongoing customer impact during delivery and release.

### Responsibilities
- Prepare support processes, documentation, training, and escalation routes
- Validate operational supportability and monitoring needs
- Triage and communicate customer-impacting issues
- Feed recurring incidents and customer feedback back into delivery planning
- Coordinate support readiness for releases and major changes

### Goals
- Improve customer continuity during launches and incidents
- Reduce support burden through better documentation and prevention
- Ensure operational feedback reaches Product and delivery teams quickly

### Typical Communication
- Operational readiness reviews and support handoffs
- Incident updates and customer-impact summaries
- Recurring issue trends and feedback reviews

### Interactions with Existing Roles
- Works with **Release / DevOps Leads** to validate runbooks, monitoring, and rollback support.
- Partners with **Developers** and **QA / Test Leads** on reproducibility, triage, and defect verification.
- Sends customer and operational findings to **Product Managers** for backlog prioritization.
- Coordinates with **Project Managers** and Stakeholders on launch communications and high-impact escalations.

---

## Stakeholder / Executive Sponsors

### Role Summary
Stakeholder / Executive Sponsors provide strategic direction, secure alignment and resources, and resolve decisions that exceed delivery-team authority.

### Responsibilities
- Confirm outcomes, business priorities, and key success measures
- Approve major scope, funding, timing, or risk trade-offs
- Remove organizational dependencies and resolve cross-team conflicts
- Receive concise updates on progress, risk, and decisions
- Support adoption and organizational change

### Goals
- Keep delivery aligned with business outcomes
- Make timely decisions on strategic trade-offs
- Ensure resources and organizational support remain available

### Typical Communication
- Milestone updates and executive decision briefings
- Sponsor reviews for major scope or risk changes
- Stakeholder forums and adoption planning

### Interactions with Existing Roles
- Provides direction and funding decisions to **Product Managers** and **Project Managers**.
- Resolves escalated dependencies or resource conflicts for the delivery team.
- Reviews high-impact outcomes with **Developers**, QA / Test Leads, UX / Design Leads, and operations partners.
- Delegates implementation decisions to accountable delivery roles while retaining decision rights for business trade-offs.

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.


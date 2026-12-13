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

## Executive Sponsors

### Role Summary
Executive Sponsors provide organizational backing and ensure a project remains aligned with its business case and strategic priorities.

### Responsibilities
- Confirm the business need and expected organizational value
- Secure sponsorship, funding, and resources where needed
- Make or delegate major scope, priority, and go/no-go decisions
- Resolve escalations that cannot be addressed by the delivery team

### Goals
- Ensure the project has clear strategic support
- Enable timely decisions and remove organizational blockers
- Keep investment aligned with expected outcomes

### Typical Communication
- Project approval and milestone decision meetings
- Escalations and requests for executive decisions
- Periodic updates on business outcomes and major risks

### Collaboration
- Partners with the Project Manager on escalations, resources, and decision timing
- Aligns with the Product Manager on business outcomes, priority, and scope trade-offs
- Provides Developers and other delivery roles with clear direction through the project leads

---

## Engineering / Technical Leads

### Role Summary
Engineering / Technical Leads guide technical direction and coordinate implementation decisions across the development team.

### Responsibilities
- Guide architecture and technical design
- Coordinate technical estimates, sequencing, and integration points
- Identify technical risks and propose mitigations
- Support code quality and shared engineering practices

### Goals
- Deliver a maintainable solution that meets product and quality needs
- Make technical decisions and dependencies visible early
- Help Developers deliver work safely and predictably

### Typical Communication
- Design reviews and technical documentation
- Engineering planning and dependency discussions
- Technical risk and progress updates

### Collaboration
- Works with Developers on implementation, reviews, and technical problem-solving
- Partners with the Product Manager on feasibility and technical trade-offs
- Coordinates with the Project Manager on dependencies, estimates, and milestone forecasts
- Works with QA, Security / Privacy, and Operations roles on implementation and readiness needs

---

## QA / Quality Engineers

### Role Summary
QA / Quality Engineers help the team verify that a product meets its acceptance criteria and quality expectations.

### Responsibilities
- Define a test strategy appropriate to the feature and its risks
- Validate acceptance criteria and coordinate integration and regression testing
- Identify, document, and communicate quality risks and defects
- Support test automation and release-readiness verification

### Goals
- Find issues early and provide confidence in product behavior
- Ensure quality expectations are explicit and verifiable
- Support reliable acceptance and release decisions

### Typical Communication
- Test plans, defect reports, and quality status updates
- Acceptance-criteria reviews with product and delivery roles
- Release-readiness and smoke-test coordination

### Collaboration
- Works with Developers throughout implementation to clarify testability and reproduce issues
- Partners with the Product Manager to confirm acceptance criteria and expected behavior
- Coordinates with the Project Manager on test dependencies, timelines, and quality risks
- Works with Operations / Release Owners on smoke tests and deployment verification

---

## UX Researchers / Designers

### Role Summary
UX Researchers / Designers investigate user needs and shape accessible, usable product experiences.

### Responsibilities
- Conduct user research and synthesize findings
- Design and validate workflows, interaction patterns, and prototypes
- Identify usability and accessibility considerations
- Share design intent and supporting artifacts with the delivery team

### Goals
- Ensure solutions address user needs and are understandable to users
- Reduce usability risks before and during implementation
- Help the team make evidence-informed product decisions

### Typical Communication
- Research findings and user feedback
- Design reviews, prototypes, and interaction specifications
- Usability and accessibility recommendations

### Collaboration
- Partners with the Product Manager on discovery, user needs, and prioritization
- Works with Developers and the Engineering / Technical Lead to implement and refine designs
- Coordinates with the Project Manager on research timing, dependencies, and milestones
- Shares user insights with the broader team to inform acceptance and quality discussions

---

## Security / Privacy Leads

### Role Summary
Security / Privacy Leads help the team identify and address security and privacy requirements and risks.

### Responsibilities
- Advise on security and privacy requirements, controls, and applicable reviews
- Assess risks and recommend mitigations
- Help define secure handling of data and access
- Escalate significant concerns through the appropriate incident or review process

### Goals
- Address security and privacy risks early in the project
- Ensure required controls and reviews are included in delivery plans
- Help protect users, data, and organizational systems

### Typical Communication
- Risk reviews and security or privacy assessments
- Requirements and mitigation guidance
- Escalations and review findings

### Collaboration
- Works with Developers and the Engineering / Technical Lead to design and implement mitigations
- Partners with the Product Manager to include security and privacy requirements in scope and acceptance criteria
- Coordinates with the Project Manager to track risks, reviews, dependencies, and escalation timing
- Advises QA and Operations / Release Owners on relevant verification and operational controls

---

## Data / Analytics Leads

### Role Summary
Data / Analytics Leads help define how the team will measure product outcomes and ensure the resulting data is useful and reliable.

### Responsibilities
- Translate success metrics into instrumentation and measurement requirements
- Advise on analytics implementation and data quality
- Analyze results and communicate evidence about product outcomes
- Identify measurement gaps and risks

### Goals
- Make project outcomes measurable
- Provide trustworthy evidence for product decisions
- Help the team learn and improve after delivery

### Typical Communication
- Metric definitions and analytics plans
- Data-quality findings and outcome reports
- Measurement recommendations during planning and review

### Collaboration
- Aligns with the Product Manager on success metrics and interpretation of results
- Works with Developers and the Engineering / Technical Lead on instrumentation
- Coordinates with the Project Manager on measurement dependencies and reporting milestones
- Shares findings with sponsors and stakeholders through the project leads

---

## Operations / Release Owners

### Role Summary
Operations / Release Owners coordinate operational readiness and the safe deployment and monitoring of changes.

### Responsibilities
- Plan deployment, monitoring, and rollback or mitigation procedures
- Confirm operational requirements and readiness
- Coordinate release activities and post-deployment verification
- Surface operational risks and incidents to the appropriate owners

### Goals
- Make releases observable, recoverable, and predictable
- Minimize service disruption and customer impact
- Ensure operational ownership is clear after launch

### Typical Communication
- Release plans and readiness checklists
- Deployment and post-deployment status updates
- Operational risk, incident, and rollback coordination

### Collaboration
- Works with Developers and the Engineering / Technical Lead on deployment needs and technical readiness
- Coordinates with QA / Quality Engineers on smoke tests and verification
- Partners with the Project Manager on release timing, dependencies, and communications
- Aligns with the Product Manager on customer impact and release expectations

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.
- Role titles and assignments may vary by project; one person may hold multiple roles depending on team size and context.


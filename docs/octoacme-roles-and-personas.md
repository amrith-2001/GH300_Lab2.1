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
The Release Manager owns release readiness and coordinates the deployment process from staging validation through production delivery.

### Responsibilities
- Confirm that acceptance criteria, CI, security checks, and smoke tests are complete
- Schedule deployment windows and coordinate release communications
- Maintain rollback and mitigation plans
- Communicate go/no-go decisions to delivery and support stakeholders

### Goals
- Deliver releases safely and predictably
- Minimize deployment risk and recovery time
- Keep stakeholders informed throughout release activity

### Typical Communication
- Release readiness reviews with Project and Product Managers
- Deployment coordination with Developers and QA/Testing
- Rollback and incident escalation with Security and on-call responders

### Interactions with Existing Roles
- Works with the Project Manager on schedules, dependencies, and risk reporting
- Works with the Product Manager to validate scope and communicate release value
- Receives implementation and rollback readiness information from Developers
- Coordinates validation and release approval with QA/Testing and Security leads

---

## Scrum Master / Delivery Facilitator

### Role Summary
The Scrum Master or Delivery Facilitator improves team delivery flow by facilitating ceremonies, resolving team-level impediments, and reinforcing agreed ways of working.

### Responsibilities
- Facilitate planning, daily coordination, demos, and retrospectives
- Identify and remove team-level blockers
- Promote sustainable team practices and psychological safety
- Coach the team on backlog readiness and iterative delivery

### Goals
- Improve delivery flow and predictability
- Reduce recurring impediments and meeting overhead
- Strengthen team collaboration and continuous improvement

### Typical Communication
- Daily facilitation with Developers and cross-functional partners
- Impediment and dependency updates with the Project Manager
- Retrospective outcomes shared with the Product Manager and stakeholders

### Interactions with Existing Roles
- Complements the Project Manager without duplicating scheduling or cross-project risk ownership
- Supports Developers in planning and resolving team-level impediments
- Helps the Product Manager maintain actionable, prioritized backlog items
- Coordinates facilitation needs with QA/Testing and other delivery participants

---

## Business Analyst

### Role Summary
The Business Analyst converts stakeholder needs and operational constraints into clear, actionable requirements and acceptance criteria.

### Responsibilities
- Gather and clarify business, process, and policy needs
- Document workflows, requirements, and dependencies
- Define examples and acceptance criteria with delivery partners
- Track requirement changes and unresolved questions

### Goals
- Improve requirement clarity before implementation
- Reduce rework caused by ambiguous or incomplete needs
- Maintain traceability from stakeholder needs to delivered outcomes

### Typical Communication
- Requirement workshops with stakeholders and the Product Manager
- Clarification sessions with Developers and QA/Testing
- Status and decision updates through the Project Manager

### Interactions with Existing Roles
- Partners with the Product Manager on problem framing and prioritization
- Works with Developers to validate feasibility and refine acceptance criteria
- Supports QA/Testing by providing scenarios and expected business behavior
- Raises unresolved stakeholder decisions or policy constraints to the Project Manager

---

## UX / Design Lead

### Role Summary
The UX / Design Lead ensures that proposed solutions meet user needs, accessibility expectations, and established design standards.

### Responsibilities
- Lead user research and translate findings into design requirements
- Create and maintain interaction patterns, prototypes, and design guidance
- Assess accessibility, usability, and consistency constraints
- Validate implemented experiences against design intent

### Goals
- Improve usability and customer satisfaction
- Create consistent, accessible product experiences
- Surface design trade-offs early in delivery

### Typical Communication
- Discovery and problem-validation work with the Product Manager
- Design reviews with Developers and stakeholders
- Usability and experience acceptance sessions with QA/Testing

### Interactions with Existing Roles
- Partners with the Product Manager to define user problems and success measures
- Collaborates with Developers on feasible implementations and component reuse
- Works with QA/Testing to define usability and accessibility acceptance checks
- Communicates significant design dependencies or changes to the Project Manager

---

## Security Lead

### Role Summary
The Security Lead establishes security requirements, identifies vulnerabilities and threats, and coordinates security decisions and escalation.

### Responsibilities
- Define relevant security and compliance requirements
- Review technical designs and implementation changes for risk
- Coordinate vulnerability remediation and security validation
- Participate in incident response and security escalation

### Goals
- Reduce security risk across delivery and operations
- Make security requirements observable and testable
- Improve incident readiness and response

### Typical Communication
- Design and risk reviews with Developers and the Product Manager
- Security test and remediation planning with QA/Testing
- Release security checks and escalation through the Release Manager

### Interactions with Existing Roles
- Advises Developers on secure design and implementation practices
- Provides risk context to the Product Manager for priority and trade-off decisions
- Works with QA/Testing to integrate security checks and acceptance criteria
- Coordinates release go/no-go security considerations with the Release Manager
- Uses the Project Manager's escalation and communication channels for cross-team risk

---

## Customer / Support Representative

### Role Summary
The Customer / Support Representative represents customer and operational perspectives throughout planning, delivery, and release readiness.

### Responsibilities
- Identify common customer issues and operational impacts
- Provide support readiness input for new features and changes
- Help prepare release communications and known-issue documentation
- Collect post-release feedback and recurring support themes

### Goals
- Improve customer readiness and support outcomes
- Reduce avoidable support volume and operational disruption
- Ensure support observations inform future priorities

### Typical Communication
- Customer-impact reviews with the Product Manager
- Release readiness and known-issue updates with the Release Manager
- Handoff planning with Developers and QA/Testing

### Interactions with Existing Roles
- Shares customer evidence and support demand with the Product Manager
- Coordinates support readiness and communications with the Project Manager and Release Manager
- Provides QA/Testing with real-world scenarios and regression concerns
- Signals significant customer risks to relevant stakeholders and escalation paths

---

## Data / Analytics Lead

### Role Summary
The Data / Analytics Lead defines how success is measured, validates data availability, and reports outcomes after delivery.

### Responsibilities
- Translate project success metrics into measurement requirements
- Define event tracking, reporting, and data-quality checks
- Analyze delivery or product outcomes
- Communicate findings and recommended follow-up actions

### Goals
- Establish reliable, actionable project and product metrics
- Improve evidence-based prioritization and validation
- Detect and explain meaningful outcome changes

### Typical Communication
- Metric definition workshops with the Product Manager
- Instrumentation and reporting coordination with Developers
- Dashboard updates and outcome reviews with the Project Manager and stakeholders

### Interactions with Existing Roles
- Partners with the Product Manager to validate success measures and prioritize experiments
- Coordinates event tracking and data quality with Developers
- Works with QA/Testing to verify reporting and instrumentation acceptance criteria
- Provides the Project Manager with evidence for status, release, and retrospective reporting

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.
- Use the additional personas only when they add clear accountability to the project's operating model.
- Avoid duplicating responsibilities; clarify ownership and handoffs when responsibilities overlap.


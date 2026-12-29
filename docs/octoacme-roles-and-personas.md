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

## QA Leads / Quality Engineers

### Role Summary
QA Leads and Quality Engineers define and execute the quality strategy across testing, automation, defect triage, and release readiness.

### Responsibilities
- Define test approaches, quality metrics, and acceptance validation
- Build and maintain automated and exploratory testing practices
- Coordinate defect triage, prioritization, and resolution
- Define quality gates and assess release readiness
- Promote testability and quality practices with the delivery team

### Goals
- Prevent defects and reduce escaped failures
- Provide timely, evidence-based release decisions
- Maintain effective automation and regression coverage

### Typical Communication
- Work with Developers on testability, reproducible defects, and fixes
- Work with Product Managers to clarify acceptance criteria and risk tradeoffs
- Work with Project Managers on quality risks, schedules, and release gates
- Share test status and quality trends in delivery reviews

---

## UX / Design Leads

### Role Summary
UX and Design Leads represent customer needs in product decisions and are accountable for research, interaction design, accessibility, and design quality.

### Responsibilities
- Plan and conduct user research and usability evaluations
- Create workflows, prototypes, and interaction specifications
- Define accessibility and design-system expectations
- Validate that implementation matches agreed design and usability goals
- Identify design risks and propose solutions

### Goals
- Deliver usable, accessible, and consistent experiences
- Align solutions with validated user and customer needs
- Reduce rework caused by late design or usability feedback

### Typical Communication
- Partner with Product Managers to translate customer needs into requirements
- Collaborate with Developers on feasibility and implementation details
- Coordinate with QA on usability, accessibility, and acceptance checks
- Present research findings and design decisions to project stakeholders

---

## Scrum Masters / Delivery Leads

### Role Summary
Scrum Masters and Delivery Leads facilitate team processes, remove impediments, improve flow, and coach teams toward effective and sustainable delivery practices.

### Responsibilities
- Facilitate ceremonies and team working agreements
- Identify and remove delivery impediments
- Coach teams on backlog refinement, estimation, and continuous improvement
- Improve lead time, flow, and predictable delivery
- Track actionable improvement work from retrospectives

### Goals
- Improve team effectiveness and delivery flow
- Reduce avoidable delays and recurring process friction
- Build a culture of inspection, adaptation, and accountability

### Typical Communication
- Coordinate with Project Managers on plans, dependencies, and delivery risks
- Facilitate regular sessions with Developers and Product Managers
- Escalate persistent organizational impediments and resource constraints
- Report team health and improvement trends without obscuring delivery status

---

## Data / Analytics Leads

### Role Summary
Data and Analytics Leads define success metrics, instrumentation requirements, experiment design, and outcome reporting.

### Responsibilities
- Define measurable outcomes and appropriate baselines
- Specify analytics events and data-quality requirements
- Design experiments and analyze delivered outcomes
- Report findings to support prioritization and delivery decisions
- Identify measurement gaps and data risks

### Goals
- Enable evidence-based decisions
- Ensure delivery outcomes can be observed and measured
- Improve learning and prioritization through reliable analysis

### Typical Communication
- Work with Product Managers to define success metrics and evaluate hypotheses
- Work with Developers on telemetry implementation and data correctness
- Work with Project Managers on reporting cadence and measurement dependencies
- Share experiments, insights, and recommendations with stakeholders

---

## Security / Compliance Leads

### Role Summary
Security and Compliance Leads establish relevant requirements and coordinate threat, risk, and audit activities throughout delivery.

### Responsibilities
- Define security and compliance requirements and controls
- Coordinate threat modeling, risk assessments, and reviews
- Support remediation planning and validation
- Advise on required audit evidence and exceptions
- Monitor emerging risks that affect the project

### Goals
- Reduce security and compliance exposure
- Integrate risk controls into delivery without creating avoidable delays
- Provide clear evidence of required reviews and mitigations

### Typical Communication
- Work with Developers on secure implementation and remediation
- Work with QA Leads on control validation and evidence
- Work with Project Managers on risk impacts, schedules, and escalations
- Advise Product Managers on risk-based prioritization and acceptable tradeoffs

---

## Operations / Site Reliability Leads

### Role Summary
Operations and Site Reliability Leads are accountable for operational readiness, production monitoring, incident response, and service-level objectives.

### Responsibilities
- Define operational readiness criteria and support expectations
- Establish monitoring, alerting, capacity, and service-level targets
- Coordinate rollout, rollback, incident response, and post-incident learning
- Review operational risks and dependencies
- Confirm ownership and escalation paths for production services

### Goals
- Improve availability and reduce operational risk
- Make releases reversible and observable
- Ensure teams are prepared to support what they deliver

### Typical Communication
- Partner with Developers and QA on observability and release validation
- Coordinate with Project Managers on rollout plans and operational risks
- Inform Product Managers about service tradeoffs and customer impact
- Lead or participate in incident reviews and operational readiness checks

---

## Stakeholder / Executive Sponsors

### Role Summary
Executive Sponsors provide strategic direction, resolve cross-organizational decisions, remove high-level blockers, and confirm that outcomes support business goals.

### Responsibilities
- Define or endorse strategic outcomes and funding boundaries
- Resolve major scope, priority, and cross-team decisions
- Remove organizational blockers that exceed the delivery team’s authority
- Provide executive-level communication and stakeholder alignment
- Validate whether delivered outcomes meet business goals

### Goals
- Ensure the project remains aligned with organizational strategy
- Accelerate decisions that require executive authority
- Protect the value and intended outcomes of the investment

### Typical Communication
- Work with Product Managers on vision, customer value, and strategic tradeoffs
- Work with Project Managers on scope, major risks, funding, and status
- Engage delivery leads when organizational barriers or decisions require sponsorship
- Receive concise outcome, risk, and decision updates

---

## How project roles interact

- **Discovery and prioritization:** Product Managers lead problem and outcome definition with UX/Design Leads and Data/Analytics Leads. Executive Sponsors align strategic priorities and resolve major tradeoffs.
- **Planning and delivery:** Project Managers coordinate scope, dependencies, risk, and communications. Scrum Masters/Delivery Leads facilitate team flow and remove delivery impediments.
- **Implementation:** Developers own implementation and technical decisions; QA Leads validate quality, UX/Design Leads validate experience and accessibility, and Security/Compliance Leads review relevant controls.
- **Measurement:** Data/Analytics Leads define outcomes and telemetry; Developers implement instrumentation, Product Managers interpret results, and Project Managers ensure measurement work is included in delivery plans.
- **Operational readiness:** Operations/Site Reliability Leads define production readiness with Developers and QA Leads. Project Managers coordinate rollout decisions, while Product Managers assess customer impact and priority.
- **Governance and escalation:** Security/Compliance Leads and Executive Sponsors own or escalate matters within their authority. Project Managers maintain the decision log and communicate impacts; relevant role leads recommend mitigations and approvers.

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.


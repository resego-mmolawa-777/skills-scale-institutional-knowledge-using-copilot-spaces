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

## UX/UI Designers

### Role Summary
UX/UI Designers represent users throughout discovery and delivery. They turn problem statements into usable experiences, visual designs, and validation plans.

### Responsibilities
- Research user needs and evaluate usability
- Create journeys, wireframes, prototypes, and visual specifications
- Define interaction patterns and accessibility requirements
- Validate designs with users and stakeholders
- Review implemented experiences for design quality

### Goals
- Improve usability, accessibility, and user satisfaction
- Reduce rework caused by unclear or unvalidated requirements
- Maintain consistent interaction and visual patterns

### Typical Communication
- Partners with Product Managers during discovery and backlog prioritization
- Collaborates with Developers on feasibility and implementation details
- Works with Project Managers to plan design reviews and incorporate feedback
- Shares prototypes and findings in planning, reviews, and retrospectives

---

## QA/Test Leads

### Role Summary
QA/Test Leads define and coordinate the project's approach to quality. They make quality risks visible and ensure that test activities support reliable, evidence-based release decisions.

### Responsibilities
- Define test strategy, scope, environments, and entry/exit criteria
- Create or coordinate functional, regression, performance, accessibility, and exploratory testing
- Establish quality gates and track defects and test coverage
- Promote testability and appropriate automation
- Contribute to release readiness reviews

### Goals
- Prevent defects from reaching customers
- Provide timely, objective quality information
- Improve coverage while reducing manual regression effort

### Typical Communication
- Works with Developers to improve testability and resolve defects
- Partners with Product Managers to clarify acceptance criteria and quality trade-offs
- Coordinates with Project Managers on test plans, milestones, risks, and status
- Reports quality signals in delivery reviews and release readiness discussions

---

## Release/DevOps Leads

### Role Summary
Release/DevOps Leads provide the automation and operational practices needed to deliver software safely and repeatedly. They coordinate environments, deployments, monitoring, and operational handoffs.

### Responsibilities
- Design and maintain deployment and rollback processes
- Manage delivery pipelines, environments, configuration, and infrastructure needs
- Define deployment and operational readiness criteria
- Coordinate observability, incident readiness, and post-release monitoring
- Support release planning and cross-team dependencies

### Goals
- Make releases repeatable, reversible, and low-risk
- Improve deployment frequency and recovery time
- Ensure ownership and observability continue after deployment

### Typical Communication
- Coordinates with Developers on packaging, configuration, and observability
- Aligns with Product Managers on feature readiness and release expectations
- Partners with Project Managers on schedules, dependencies, and release communications
- Works with QA/Test Leads on environment and release-validation requirements

---

## Business Owners / Executive Sponsors

### Role Summary
Business Owners and Executive Sponsors provide strategic direction and organizational authority. They clarify desired outcomes, secure support, and resolve high-impact trade-offs that exceed the delivery team's authority.

### Responsibilities
- Define the business objective, constraints, and expected value
- Approve major scope, investment, or delivery decisions
- Remove organizational barriers and align stakeholders
- Accept accountable risks or escalate policy and strategic issues
- Confirm whether delivered outcomes meet business expectations

### Goals
- Ensure delivery remains aligned with strategy and customer value
- Enable timely decisions for significant trade-offs
- Establish clear accountability for outcomes and investment

### Typical Communication
- Sets direction and success priorities with Product Managers
- Receives project health, risk, and dependency updates from Project Managers
- Consulted by delivery teams on escalations that affect scope, budget, or organizational commitments
- Participates in major stage gates and outcome reviews

---

## Security/Compliance Reviewers

### Role Summary
Security/Compliance Reviewers identify regulatory, privacy, and security obligations and help teams incorporate required controls throughout delivery. They provide independent review and evidence for release decisions.

### Responsibilities
- Define applicable security and compliance requirements
- Review architectures, threat models, data handling, and sensitive changes
- Coordinate assessments, remediation, and evidence collection
- Advise teams on acceptable risks and required mitigations
- Confirm that release controls and approvals are complete

### Goals
- Reduce exposure to security and compliance failures
- Address risks early enough to avoid costly rework
- Produce clear, repeatable evidence for reviews and audits

### Typical Communication
- Advises Developers and Release/DevOps Leads on secure implementation and operational controls
- Partners with Product Managers on risk, value, and customer-impact trade-offs
- Coordinates review milestones, unresolved risks, and approvals with Project Managers
- Works with QA/Test Leads on security, privacy, and compliance test evidence

---

## Customer/Support Representatives

### Role Summary
Customer/Support Representatives bring operational and customer feedback into planning and delivery. They help teams understand real usage problems and prepare customers and support staff for changes.

### Responsibilities
- Share recurring customer pain points and support trends
- Help reproduce issues and provide customer impact context
- Participate in discovery, usability validation, and acceptance reviews
- Prepare support teams and customer communications for releases
- Monitor feedback and reported issues after rollout

### Goals
- Improve customer outcomes and satisfaction
- Improve prioritization with representative, timely feedback
- Reduce adoption friction and support escalations

### Typical Communication
- Partners with Product Managers on insights, priorities, and validation
- Supplies Developers with reproduction details and customer impact
- Coordinates rollout updates and known-issue communications with Project Managers
- Works with UX/UI Designers to validate workflows and support real usage scenarios

---

## Persona interactions

The personas are used together rather than as isolated roles. The Product Manager owns the problem and outcome direction, the Project Manager maintains delivery coordination, and the Developers implement the solution. UX/UI Designers inform the experience, QA/Test Leads provide quality evidence, and Release/DevOps Leads prepare the system for safe delivery. Business Owners or Executive Sponsors resolve strategic decisions, Security/Compliance Reviewers establish required controls and risk acceptance, and Customer/Support Representatives validate real-world needs and readiness.

The Project Manager should ensure these contributions have a place in plans and decision logs; the Product Manager should clarify scope and trade-offs; and delivery leads should make ownership, readiness criteria, and handoffs explicit. A team may combine personas among existing team members, but each responsibility should have a named owner and a clear review or escalation path.

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.


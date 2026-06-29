# OctoAcme Project Management Documentation

Welcome to the OctoAcme Project Management Docs. This repository contains standardized processes and guidance for how OctoAcme runs projects.

## Quick Overview

OctoAcme operates on five core principles:
- **Customer-first**: Prioritize customer value and usability
- **Iterative delivery**: Deliver small, testable increments
- **Clear ownership**: Each project has named roles and accountability
- **Data-informed decisions**: Measure impact and iterate based on evidence
- **Psychological safety**: Encourage feedback and learning

## OctoAcme Project Management Approach

OctoAcme operates a structured, lifecycle-based project management approach that emphasizes customer value, iterative delivery, and clear ownership. The framework spans five core phases: **Initiation**, **Planning**, **Execution**, **Release**, and **Retrospective & Continuous Improvement**. During Initiation, teams validate business needs and align stakeholders around a lightweight Project One-pager that captures the problem statement, success metrics, and resource requirements. Once approved, the Planning phase breaks work into prioritized, estimated backlog items with clear acceptance criteria and a documented Definition of Done. This structured handoff ensures teams move into Execution with aligned scope and realistic timelines.

Execution and tracking in OctoAcme relies on a consistent team rhythm—daily 15-minute standups, weekly delivery syncs, and sprint-based iteration cycles managed through GitHub Projects. Work flows through columns (Backlog, Ready, In Progress, In Review, QA, Done), with pull requests kept small (≤400 lines when possible) and requiring at least one approval before merge. The organization emphasizes quality through unit tests, integration tests, end-to-end smoke tests, and security scanning embedded in CI pipelines. Risk management is proactive: a formal Risk Register tracks identified issues by impact and likelihood, with escalation paths from team-level triage through PM, Product Lead, and Sponsor levels as needed. Blocker escalation and weekly risk reviews ensure visibility and rapid mitigation of obstacles.

OctoAcme defines three core roles that anchor all projects: **Project Managers** (PM) coordinate schedules, risks, and communications; **Product Managers** (PdM) define outcomes and prioritize the backlog; and **Developers** implement features while collaborating on design and testability. Cross-functional teams also include QA/Testing specialists for acceptance validation and named Stakeholders who provide inputs and approvals. Communication is frequent and structured: weekly syncs between PM and PdM, twice-weekly standups for delivery teams, monthly stakeholder updates, and ad-hoc escalations using predefined templates (Weekly Status, Incident Communication). This cadence keeps all parties aligned on progress, dependencies, and business impact.

Release and deployment follow a standardized process with pre-release requirements (passing CI, security scans, drafted release notes, and a documented rollback plan), a deployment checklist covering staging validation and production verification, and an incident playbook for rapid response. After each sprint or milestone, teams conduct blameless retrospectives to capture what went well and identify 2–3 prioritized action items for continuous improvement. These learnings feed back into the backlog and process documentation, creating a cycle of iterative refinement that strengthens execution and team culture over time.

## Process Documentation

### Initiation & Planning
- [Project Initiation Guide](octoacme-project-initiation.md) - Define initial steps to validate work, align stakeholders, and create a lightweight plan
- [Project Planning](octoacme-project-planning.md) - Turn an approved initiative into an actionable plan and backlog

### Execution
- [Execution & Tracking](octoacme-execution-and-tracking.md) - Day-to-day execution, team rhythm, and progress tracking
- [Risks & Communication](octoacme-risks-and-communication.md) - Identify, manage, and communicate risks and dependencies

### Release & Closure
- [Release & Deployment Guide](octoacme-release-and-deployment.md) - Standardize releases to reduce risk and improve observability
- [Retrospective & Continuous Improvement](octoacme-retrospective-and-continuous-improvement.md) - Capture learnings and convert into improvements

### Reference
- [Project Management Overview](octoacme-project-management-overview.md) - High-level introduction to OctoAcme approach
- [Roles & Personas](octoacme-roles-and-personas.md) - Define typical roles and responsibilities

## Project Lifecycle

```
Initiation → Planning → Execution → Release → Retrospective & Close
```

1. **Initiation** - Problem statement, stakeholders, high-level timeline
2. **Planning** - Scope, resources, milestones, dependencies
3. **Execution** - Build, test, review, iterate
4. **Release** - Deploy, verify, announce
5. **Close & Retrospective** - Capture learnings and next steps

## Key Artifacts

- **Project Charter / One-pager** - Business case, success metrics, stakeholders
- **Roadmap and Release Plan** - High-level timeline and major milestones
- **Sprint/Iteration Backlog** - Prioritized work with acceptance criteria
- **Acceptance Criteria & Definition of Done** - Quality standards and completion criteria
- **Risk Register** - Identified risks, impact, likelihood, and mitigation plans
- **Retrospective notes** - Learnings and action items for continuous improvement

## Core Roles

| Role | Responsibilities |
|------|------------------|
| **Project Manager (PM)** | Coordinates delivery, schedules, risks, and communications |
| **Product Manager (PdM)** | Defines outcomes, prioritizes backlog, measures success |
| **Developers** | Implement features, collaborate on design, write tests |
| **QA/Testing** | Validate quality and acceptance criteria |
| **Stakeholders** | Provide inputs and approvals |

## Communication Cadence

- **Daily** - 15-minute standups (delivery team)
- **Twice-weekly** - Standups for delivery team (or as agreed)
- **Weekly** - PM + PdM sync, risk review, status updates
- **Monthly** - Stakeholder updates
- **Ad-hoc** - Escalations and incident communications

## Getting Started

**New to OctoAcme projects?** Start with the [Project Management Overview](octoacme-project-management-overview.md) for a concise introduction to our approach, roles, and key artifacts.

**Ready to initiate a project?** Follow the [Project Initiation Guide](octoacme-project-initiation.md) to validate business need, align stakeholders, and create your Project One-pager.

**Managing an active project?** Use the [Execution & Tracking](octoacme-execution-and-tracking.md) guide to coordinate team rhythm, manage progress, and escalate risks.

**Preparing for release?** Consult the [Release & Deployment Guide](octoacme-release-and-deployment.md) for pre-release requirements and deployment checklists.

## Templates & Issue Templates

Process improvement and documentation updates are managed through GitHub issues. Use the following issue template to propose updates to project management processes:

- [Add Content to Project Management Process Docs](../.github/ISSUE_TEMPLATE/add-update-content-to-process-docs.yml)

## Contributing

To propose updates or improvements to these process documents:

1. Open an issue using the [Add Content to Project Management Process Docs](../.github/ISSUE_TEMPLATE/add-update-content-to-process-docs.yml) template
2. Include your proposed content, rationale, and any supporting context
3. Engage stakeholders and team members for feedback
4. Create a pull request with the approved changes
5. Link the pull request back to the issue for tracking

---

**Last updated:** June 2026  
**Maintained by:** OctoAcme Project Management Team

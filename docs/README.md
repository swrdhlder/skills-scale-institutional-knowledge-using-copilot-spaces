# OctoAcme Project Management Process Documentation

Welcome to the OctoAcme project management process library. This folder contains comprehensive guides for running projects from initiation through retrospectives and continuous improvement.

## Overview

OctoAcme follows a structured, lifecycle-based approach to project management grounded in these core principles:

- **Customer-first**: Prioritize customer value and usability
- **Iterative delivery**: Deliver small, testable increments
- **Clear ownership**: Each project has a named Project Manager (PM) and Product Lead
- **Data-informed decisions**: Measure impact and iterate based on evidence
- **Psychological safety**: Encourage feedback and learning

The OctoAcme project lifecycle consists of five key phases plus cross-cutting processes for risk management, communication, and team coordination.

---

## Project Lifecycle Phases

### 1. **Initiation** — Validate & Authorize
📄 [octoacme-project-initiation.md](./octoacme-project-initiation.md)

Define the initial steps to validate and authorize work, align stakeholders, and create a lightweight plan.

**Key deliverables:**
- Project One-pager (Problem, Goal, Success Metrics)
- Stakeholder list and communication plan
- High-level timeline and key milestones
- Initial risk list

**Use this when:** A new project idea or feature proposal is ready to be explored.

---

### 2. **Planning** — Create an Actionable Roadmap
📄 [octoacme-project-planning.md](./octoacme-project-planning.md)

Turn an approved initiative into an actionable plan and backlog for delivery.

**Key activities:**
- Break work into shippable increments
- Identify dependencies and risks
- Align timelines, releases, and responsibilities
- Create prioritized backlog with acceptance criteria
- Define Definition of Done (DoD)

**Use this when:** A project has been approved and you need to structure work for the delivery team.

---

### 3. **Execution & Tracking** — Deliver & Monitor Progress
📄 [octoacme-execution-and-tracking.md](./octoacme-execution-and-tracking.md)

Manage day-to-day execution and track progress toward project milestones.

**Key activities:**
- Daily standups (15 min)
- Weekly delivery syncs
- Pull Request workflow and code reviews
- Quality & Testing (unit, integration, e2e, security scanning)
- Blocker escalation and risk tracking

**Team rhythm:**
- Daily standups (15 min) — focus on progress, blockers, dependencies
- Weekly delivery sync — show progress, updates, and flagged risks
- Demo/Review at the end of each sprint or milestone

**Use this when:** The project is actively under development and you need guidance on execution patterns and team coordination.

---

### 4. **Release & Deployment** — Deliver to Production
📄 [octoacme-release-and-deployment.md](./octoacme-release-and-deployment.md)

Standardize how OctoAcme releases features to production to reduce risk and improve observability.

**Release types:**
- Patch: hotfixes addressing critical production issues
- Minor: incremental features and improvements
- Major: significant functionality or breaking changes

**Key requirements:**
- All acceptance criteria met and PRs merged
- Passing CI and security scans
- Release notes drafted
- Rollback / mitigation plan documented
- Smoke tests prepared

**Use this when:** You're preparing to move code to production or deploying a new release.

---

### 5. **Retrospective & Continuous Improvement** — Learn & Iterate
📄 [octoacme-retrospective-and-continuous-improvement.md](./octoacme-retrospective-and-continuous-improvement.md)

Capture learnings and convert them into actionable improvements.

**Key activities:**
- Timebox retrospectives (45–75 minutes)
- Identify what went well and what could be improved
- Generate 2–3 prioritized action items
- Track and measure impact of improvements

**Use this when:** After each sprint, release, or important milestone, or following incidents.

---

## Cross-Cutting Processes

### Risk Management & Communication
📄 [octoacme-risks-and-communication.md](./octoacme-risks-and-communication.md)

Explain how to identify, manage, and communicate risks and dependencies across all project phases.

**Key topics:**
- Maintaining a Risk Register (ID, Description, Impact, Likelihood, Owner, Mitigation, Status)
- Risk lifecycle (Identify → Assess → Mitigate → Monitor)
- Stakeholder communication templates and cadence
- Escalation paths (Team-level → PM → Product Lead → Sponsor)

**Use this when:** You need to track and communicate risks, manage dependencies, or update stakeholders.

---

### Roles & Personas
📄 [octoacme-roles-and-personas.md](./octoacme-roles-and-personas.md)

Defines typical roles and responsibilities in OctoAcme projects.

**Core roles:**
- **Developers**: Implement features, collaborate on design and testability
- **Product Managers**: Define outcomes, prioritize backlog, measure success
- **Project Managers**: Coordinate delivery, manage schedules, risks, and communications
- **Stakeholders**: Provide inputs and approvals

**Use this when:** You need clarity on role responsibilities or want to frame scenarios for team training.

---

## Quick Reference

### Which Doc Should I Use?

| Project Phase | Primary Doc | Also Reference |
|---------------|------------|-----------------|
| Starting a new project | Initiation | Project Management Overview |
| Planning delivery | Planning | Roles & Personas |
| Building & shipping | Execution & Tracking | Risk Management & Communication |
| Going live | Release & Deployment | Risk Management & Communication |
| After a release/sprint | Retrospective & Continuous Improvement | Risk Management & Communication |
| At any time | Risk Management & Communication | — |

### Key Artifacts by Phase

**Initiation:** Project One-pager, Stakeholder List, Timeline, Risk List  
**Planning:** Backlog, Definition of Done, Release Plan, Risk Register  
**Execution:** Sprint Backlog, PR Reviews, Risk Register (updated weekly), Status Reports  
**Release:** Deployment Checklist, Release Notes, Smoke Tests, Incident Playbook  
**Retrospective:** Retrospective Notes, Action Items, Metrics  

---

## Core Lifecycle (High Level)

1. **Initiation**: Problem statement, stakeholders, high-level timeline.
2. **Planning**: Scope, resources, milestones, dependencies.
3. **Execution**: Build, test, review, iterate.
4. **Release**: Deploy, verify, announce.
5. **Close & Retrospective**: Capture learnings and next steps.

---

## Communication Cadence

- **Weekly sync** between PM + Product Lead
- **Twice-weekly standups** for delivery team (or as agreed)
- **Monthly stakeholder updates**
- **Ad-hoc escalations** as needed

---

## Key Artifacts (across all phases)

- **Project Charter / One-pager** — defines problem, goal, success metrics
- **Roadmap and Release Plan** — sequences work and major milestones
- **Sprint/Iteration Backlog** — near-term work with acceptance criteria
- **Acceptance Criteria & Definition of Done** — quality gates
- **Risk Register** — tracks identified risks, mitigation, and status
- **Retrospective Notes and Action Items** — continuous improvement tracking

---

## Getting Started

**New team members:** Start with the [OctoAcme Project Management Overview](./octoacme-project-management-overview.md) for a high-level introduction, then explore the phase-specific docs as needed.

**Active project:** Check the matrix above to find the right doc for your current phase. Keep your project's One-pager and Risk Register updated as you progress.

**Questions?** Refer to the cross-cutting [Risk Management & Communication](./octoacme-risks-and-communication.md) guide or reach out to your Project Manager.

---

**Last updated:** 2026-07-21

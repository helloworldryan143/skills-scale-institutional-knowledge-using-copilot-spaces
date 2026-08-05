# OctoAcme Project Management Docs

This folder contains the OctoAcme program and project management process documents. The goal of these docs is to provide a single source of truth that describes how we initiate, plan, execute, release, and learn from work.

## Brief overview

OctoAcme organizes projects around a clear lifecycle: initiation, planning, execution & tracking, release & deployment, and retrospective-driven continuous improvement. Initiatives start with a lightweight Project One-pager to define the problem, objectives, success metrics, stakeholders, and a rough timeline. Planning turns approved initiatives into a prioritized backlog with acceptance criteria, estimates, a Definition of Done, and a release/milestone map.

Execution emphasizes small, reviewable changes, visible progress boards, and a regular team cadence: daily standups for tactical coordination, weekly delivery syncs to surface progress and risks, and regular PM+PdM alignment. Pull requests should be small (target <= 400 lines), link to issues and acceptance criteria, and pass CI (tests and linting) before review. Releases follow a staged approach (patch, minor, major) with pre-release checks (CI/security scans, release notes, rollback plan) and post-deploy verifications.

Quality and risk management are integrated into workflows: developers write unit and integration tests, critical flows have smoke tests, CI runs security scans, and manual QA is used where necessary. Risks are tracked in a Risk Register and communicated through weekly updates or ad-hoc incident channels; escalation follows team → PM → Product Lead → Sponsor. Retrospectives after sprints, releases, or incidents capture action items, which are tracked as issues with owners and due dates.

## Short summary of our approach

- Initiation: Validate the problem and align stakeholders with a Project One-pager.
- Planning: Break approved work into a prioritized backlog, estimate, and create a release/milestone plan.
- Execution & Tracking: Use a project board, small PRs, CI checks, daily standups, and weekly delivery syncs to drive delivery.
- Release & Deployment: Prepare release notes, run smoke tests, and follow rollback/playbook procedures.
- Retrospectives & Continuous Improvement: Capture action items, track outcomes, and iterate.
- Risk & Communication: Maintain a risk register and follow escalation paths as needed.

## Docs index

- [Project Management Overview](./octoacme-project-management-overview.md) — Concise intro to principles, roles, and key artifacts.
- [Project Initiation Guide](./octoacme-project-initiation.md) — Steps and templates to validate and authorize new initiatives.
- [Project Planning](./octoacme-project-planning.md) — Planning activities, backlog templates, and release planning.
- [Execution & Tracking](./octoacme-execution-and-tracking.md) — Team rhythms, PR workflow, testing, and reporting.
- [Release & Deployment](./octoacme-release-and-deployment.md) — Release types, pre-release checklist, and rollback playbook.
- [Retrospective & Continuous Improvement](./octoacme-retrospective-and-continuous-improvement.md) — Running retrospectives and tracking action items.
- [Risk Management & Communication](./octoacme-risks-and-communication.md) — Risk register, stakeholder comms, and escalation.
- [Roles & Personas](./octoacme-roles-and-personas.md) — Role definitions and responsibilities used across docs.

## Suggested usage

- Add this README.md to the docs/ folder as the landing page for OctoAcme process docs.
- Link to this README from the repository root README and from relevant project boards and templates.

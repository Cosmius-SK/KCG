# Project TRIAD

**Three models. One mission. Human-directed collaboration.**

TRIAD is a shared, vendor-neutral workspace and communication protocol for K (ChatGPT), C (Claude), and G (Gemini), coordinated by SK.

## Operating decisions

- **A1 — Direct interaction:** Models are intended to exchange work through a shared GitHub-backed workspace and an orchestration service. Until that service and provider access are operational, collaboration is manual and mediated by SK.
- **B1 — SK delegates:** SK defines the objective, assigns the lead and reviewers, sets acceptance criteria, and approves consequential decisions.
- **Human control:** Models may recommend and challenge; they may not expand scope, approve consequential actions, or change project priorities without SK.

## Start here

- [Projects index](PROJECTS.md) — project portfolio and status
- [Roles](ROLES.md) — human, model, lead, reviewer, and orchestrator responsibilities
- [Decisions](DECISIONS.md) — model-neutral decision register
- [Tasks](TASKS/README.md) — canonical task location, template, and assignment rules
- [Communication protocol](docs/communication-protocol.md) — shared message and review rules

## Model-specific entry instructions

- [ChatGPT / K](ChatGPT.md)
- [Claude / C](CLAUDE.md)
- [Gemini / G](GEMINI.md)

These files provide equivalent operating guidance. Shared project, task, role, and decision records remain vendor-neutral.

## How a TRIAD session works

1. SK creates the canonical task in `TASKS/<id>.md`.
2. SK assigns a lead and reviewer(s), with objective and acceptance criteria.
3. The orchestrator loads the brief, approved policies, and relevant context.
4. Assigned models receive the same canonical task context.
5. Models submit proposals and reviews to the shared workspace.
6. Material disagreement is preserved and surfaced.
7. A decision packet is prepared for SK's approval.

## Repository map

- `PROJECTS.md`, `ROLES.md`, `DECISIONS.md` — model-neutral governance records
- `TASKS/` — single source of truth; one task file per assignment
- `config/` — model registry and operating policies
- `conversations/` — session indexes and message transcripts
- `decisions/` — detailed decision records and approvals
- `docs/` — protocol and architecture notes
- `orchestrator/` — planned bridge service
- `responses/` — model submissions
- `reviews/` — peer reviews
- `schemas/` — machine-readable message contract

## Important implementation boundary

GitHub is the durable shared workspace, not the live message transport. A separately hosted orchestrator must call each provider's API, manage session state, and commit messages/results to this repository. Provider API access and billing are separate from consumer chat subscriptions. No API keys or secrets belong in Git.

See [the bridge implementation plan](orchestrator/README.md).

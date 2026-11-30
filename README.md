# Project TRIAD

**Three models. One mission. Human-directed collaboration.**

TRIAD is a shared workspace and communication protocol for K (ChatGPT), C (Claude), and G (Gemini), coordinated by SK.

## Operating decisions

- **A1 — Direct interaction:** Models exchange work through a shared GitHub-backed workspace and an orchestration service. SK does not need to relay messages manually.
- **B1 — SK delegates:** SK defines the objective, assigns the lead and reviewers, sets acceptance criteria, and approves consequential decisions.
- **Human control:** Models may recommend and challenge; they may not expand scope, approve consequential actions, or change project priorities without SK.

## How a TRIAD session works

1. SK creates an assignment in `assignments/`.
2. The orchestrator loads the brief, policy, and relevant context.
3. Assigned models receive the same canonical task context.
4. Each model writes a structured response under `responses/<model>/`.
5. Reviewers critique the lead response and record findings under `reviews/`.
6. The lead resolves or documents disagreements.
7. A decision record is prepared under `decisions/` for SK's approval.

## Repository map

- `assignments/` — task briefs and ownership
- `config/` — model registry and operating policies
- `conversations/` — session indexes and message transcripts
- `decisions/` — decision records and approvals
- `docs/` — protocol and architecture notes
- `orchestrator/` — planned bridge service
- `responses/` — model submissions
- `reviews/` — peer reviews
- `schemas/` — machine-readable message contract

## Important implementation boundary

GitHub is the durable shared workspace, not the live message transport. A separately hosted orchestrator must call each provider's API, manage session state, and commit messages/results to this repository. Provider API access and billing are separate from consumer chat subscriptions. No API keys or secrets belong in Git.

See [the communication protocol](docs/communication-protocol.md) and [the bridge implementation plan](orchestrator/README.md).

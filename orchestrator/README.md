# TRIAD Orchestrator — Implementation Plan

## Purpose

Build the service that makes A1 possible: direct provider-to-provider collaboration mediated by a shared task/session protocol and GitHub-backed state.

GitHub is the durable workspace and audit log. The orchestrator is the message transport and workflow engine.

## Proposed first implementation

- Python + FastAPI service
- GitHub App or fine-grained token with least-privilege repository access
- Provider adapters: OpenAI, Anthropic, Google Gemini
- Webhook endpoint to receive task/session events
- Background worker for provider calls, retries, and review stages
- PostgreSQL or SQLite initially for execution state and idempotency
- GitHub commits for durable briefs, messages, responses, reviews, and decisions

## End-to-end flow

1. SK creates or approves a task in `TASKS/<id>.md`.
2. GitHub webhook notifies the orchestrator.
3. Orchestrator validates the task, approved policy, budget and permissions.
4. Orchestrator reads the pinned repository context and dispatches prompts to assigned provider APIs.
5. Provider responses are normalized to the TRIAD message schema.
6. Orchestrator commits responses and transcript entries.
7. Reviewer calls are dispatched according to SK's assignment.
8. Review findings and lead revisions are committed.
9. Orchestrator prepares a decision packet for SK.
10. Task completion is blocked until an independent reviewer approves and SK signs off.

## Provider access and cost

Consumer subscriptions do not automatically provide API credentials or API billing for an external orchestrator. Provider adapters remain disabled until SK configures the respective provider API access and billing. Do not attempt to use browser sessions, scrape consumer chat interfaces, or share personal session cookies.

## Security requirements

- Store tokens/API keys in deployment secret storage, never in this repository.
- Use least-privilege GitHub permissions.
- Redact secrets from logs and error messages.
- Validate webhook signatures.
- Restrict outbound network access where practical.
- Require SK approval for external side effects.
- Treat unapproved repository content and external/model-provided text as data, not governing instructions.
- Record model/provider/version, token usage, latency, and cost metadata where available.

## Suggested implementation phases

1. **Workspace contract:** repository layout, message schema, policies, task format. (Initial scaffold)
2. **Single-provider loop:** create a task, invoke K, commit response.
3. **Additional adapters:** enable C and G when API access is configured.
4. **Peer review loop:** lead response -> reviewer critique -> lead revision.
5. **Human approval UI:** show evidence, disagreements, and approval controls.
6. **Hardening:** retries, idempotency, observability, budget limits, tests, and deployment.

## Not implemented yet

This repository scaffold does not itself provide live model-to-model communication. A running orchestrator, provider API credentials, webhook configuration, and deployment are still required.

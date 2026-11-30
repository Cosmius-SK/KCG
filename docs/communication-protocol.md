# TRIAD Communication Protocol

## 1. Roles

| Role | Responsibility |
|---|---|
| SK | Mission owner; assigns lead/reviewers, defines acceptance criteria, approves consequential decisions |
| K / ChatGPT | Model participant; may be assigned lead, reviewer, or specialist |
| C / Claude | Model participant; may be assigned lead, reviewer, or specialist |
| G / Gemini | Model participant; may be assigned lead, reviewer, or specialist |
| Orchestrator | Delivers context, invokes provider APIs, records outputs, enforces policy and workflow state |

No model has permanent authority over another. SK assigns roles per task.

## 2. Session lifecycle

1. **Draft:** SK creates an assignment with a unique task ID.
2. **Validate:** Orchestrator checks required fields, permissions, and acceptance criteria.
3. **Dispatch:** Orchestrator sends the same canonical brief and relevant context to the assigned model(s).
4. **Respond:** Each model returns a structured response with findings, assumptions, risks, and artifacts.
5. **Review:** Assigned reviewer(s) independently assess the lead's work.
6. **Resolve:** Lead responds to review findings; unresolved disagreement is preserved, not hidden.
7. **Submit:** Orchestrator creates a decision packet for SK.
8. **Approve / revise / reject:** Only SK closes the human approval gate for consequential work.

## 3. Message principles

- Every message has a session ID, task ID, sender, recipient, timestamp, and message type.
- Messages reference files by repository-relative path and commit SHA where possible.
- Models distinguish verified facts, assumptions, recommendations, and unknowns.
- Reviewers should identify concrete issues and evidence, not merely agree.
- The system must preserve dissent and competing recommendations.
- Avoid repeated full-context transmission; use stable references and concise deltas.
- Do not place credentials, personal secrets, or sensitive data in transcripts.

## 4. Message types

- `task` — assignment dispatched by the orchestrator
- `proposal` — initial solution or recommendation
- `review` — critique of another model's work
- `revision` — response to review findings
- `question` — clarification request
- `decision_packet` — consolidated recommendation for SK
- `approval` — human approval, rejection, or request for changes
- `status` — progress or execution status

## 5. Approval boundaries

Models may independently analyse, draft, research, and review within an assignment. External side effects (deployment, sending messages, spending money, changing production systems, modifying access, or deleting data) require explicit SK approval unless a future policy explicitly grants a narrower permission.

## 6. Failure handling

- Record provider errors and retry metadata without exposing secrets.
- Use idempotency keys to avoid duplicate task execution.
- Mark unavailable models as unavailable; do not fabricate their responses.
- If a reviewer is unavailable, leave the review gate open or ask SK to reassign.
- If models disagree, present the disagreement and evidence to SK.

## 7. Versioning

The repository is the durable record. Each session should identify the commit SHA used as its input snapshot and the commit(s) containing its outputs.

# Decisions

Model-neutral decision register. Detailed records may be stored in `decisions/`.

| Decision ID | Date | Decision | Owner | Status | Record |
|---|---|---|---|---|---|
| TRIAD-D001 | 2026-11-30 | Adopt A1: direct model interaction through a shared GitHub-backed bridge, once provider access and orchestration are operational | SK | Accepted | Initial operating model |
| TRIAD-D002 | 2026-11-30 | Adopt B1: SK assigns leads and reviewers and retains approval authority; majority supported B1, while K voted B2 (models self-organize roles) | SK | Accepted | Initial operating model |

## Decision record template

- **ID:**
- **Date (UTC):**
- **Context:**
- **Options considered:**
- **Model input:** K / C / G (include votes and disagreements)
- **Decision:**
- **Decision owner:** SK
- **SK approval evidence:** explicit approval in the ChatGPT conversation or other agreed channel, with date/time and a concise record of the approved wording
- **Recorded by:** model or authorized operator who commits the record; recording does not confer decision authority
- **Consequences / follow-up:**
- **Related tasks:**

## Approval and recording mechanism

Models may draft decision records and recommend outcomes. SK alone accepts or rejects decisions. SK may approve explicitly in the collaboration conversation; after that approval, an authorized model/operator may commit the record, quoting or linking the approval evidence and recording its timestamp. The Git commit is an audit action, not a substitute for SK's approval. If approval evidence is absent or ambiguous, the record must remain proposed, not accepted.

# Tasks

All actionable work is tracked here using one file per task: `TASKS/<id>.md`. This is the only canonical assignment location; do not create parallel task or assignment records elsewhere.

## Task file template

```markdown
# <Task ID> — <Title>

- Status: proposed | ready | in_progress | review | blocked | done
- Project:
- Created by: SK
- Lead:
- Reviewers:
- Due date:
- Input commit:

## Objective

## Context and references

## Scope

## Out of scope

## Deliverables

## Acceptance criteria

## Constraints and budget

## Approval gates

## Activity log

| Timestamp (UTC) | Actor | Event | Artifact |
|---|---|---|---|
```

SK creates tasks and assigns lead/reviewers. The orchestrator dispatches only tasks marked `ready` and records state transitions.

## Definition of done

A task may be marked `done` only when all of the following are true:

1. Deliverables satisfy the task's acceptance criteria.
2. At least one assigned reviewer who is not the lead submits a structured `approve` review.
3. SK explicitly signs off on completion.
4. The approval evidence and final artifact commit are recorded in the task activity log.

A model's approval is necessary but does not replace SK's sign-off. If no independent reviewer is available, the task remains in `review` until SK reassigns the reviewer or explicitly changes the gate.

All timestamps in task records use ISO 8601 UTC (for example, `2026-12-01T05:00:00Z`).

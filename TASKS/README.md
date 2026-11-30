# Tasks

All actionable work is tracked here using one file per task: `TASKS/<id>.md`.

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

| Timestamp | Actor | Event | Artifact |
|---|---|---|---|
```

SK creates tasks and assigns lead/reviewers. The orchestrator dispatches only tasks marked ready and records state transitions. Completed tasks require acceptance by SK.

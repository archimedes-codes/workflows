# Ralph Full

Ralph Full is an exported [Archimedes workflow](workflow.json) that connects a task board to a full
development pipeline. It combines task selection, worktree creation, research, specification,
implementation, finishing, and archiving.

## Pipeline

```text
Backlog → Worktree → Research → Specify → Implement → Done → Then
                                                               ├─→ Archive
                                                               └─→ Pull next
```

| Stage or action | Skill / behavior |
| --- | --- |
| **Backlog** | Entry point with no skill. The transition to **Worktree** is manual (`auto: false`). |
| **Worktree** | Runs `trees-and-branches` to prepare an isolated worktree, then automatically continues to **Research**. |
| **Research** | Runs `research`, then automatically continues to **Specify**. |
| **Specify** (`approved`) | Runs `specify`, then automatically continues to **Implement**. |
| **Implement** (`doing`) | Runs `implement`, then automatically continues to **Done** in a compact session. |
| **Done** (`done`) | Runs `finish`, then continues to the **Then** sequence while keeping the session. |
| **Then** | A sequence action with two outgoing paths: **Archive** or **Pull next**. |
| **Archive** | Archives the task; no skill is assigned. |
| **Pull next** | Pulls tasks from **Backlog** into **Research**, with `maxTasks: 10` and `maxConsecutiveFailures: 2`. |

The workflow uses explicit transitions. Automatic transitions and session handling are defined in
`workflow.json`; the **Then** sequence determines whether the next action is archiving or pulling
another task.

## Configuration

The export uses the `archimedes.workflow` format, version 2. Its settings are:

- `strict: false`
- `autoMaxSteps: null` — no automatic step ceiling is configured.
- `autoCeilingUsd: null` — no automatic USD spending ceiling is configured.

Node IDs, edge IDs, skill names, and action configuration are all stored in
[`workflow.json`](workflow.json).

## Requirements

- An Archimedes task board for backlog selection, task state, and archiving.
- The harness skills `research`, `specify`, `implement`, `finish`, and `trees-and-branches`.
- A coding agent harness that supports Archimedes workflows.

## Files

- `workflow.json` — the exported workflow definition.
- `README.md` — this guide.

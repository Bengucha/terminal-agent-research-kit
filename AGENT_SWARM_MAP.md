# Agent Swarm Map

This document maps the agent, teammate, and swarm-like capabilities inferred from the snapshot.

## Core Signals

Visible evidence includes:

- `tools/AgentTool/`
- `utils/swarm/`
- `tasks/InProcessTeammateTask/`
- `tasks/LocalAgentTask/`
- `tasks/RemoteAgentTask/`
- `coordinator/`
- teammate-specific hooks and helpers

## Inferred Model

The product appears to support more than one execution entity:

- main assistant
- local teammate/sub-agent
- in-process teammate worker
- remote agent/task

This suggests a layered orchestration model rather than simple single-threaded chat.

## Likely Components

### Main controller

Possible responsibilities:

- accept user request
- decide whether to delegate
- create agent tasks
- merge or display resulting outputs

### Agent task abstraction

Visible task types imply:

- agent work is represented as a task
- tasks may have lifecycle state
- tasks may run in different backends

### Swarm backend layer

The `utils/swarm/backends/` area suggests pluggable backends such as:

- in-process backend
- pane/terminal multiplexer backend
- terminal-specific backends

### Permission synchronization layer

Signals:

- `permissionSync`
- `leaderPermissionBridge`
- `useSwarmPermissionPoller`

Likely purpose:

- make sure worker agents do not bypass the main permission model

## Likely User Flow

1. user asks for complex or parallel work
2. assistant spawns or routes to teammate tasks
3. tasks run using selected backend
4. permission requests route back through a leader/main UI
5. results are surfaced to the user

## Likely Backend Modes

### In-process

Strengths:

- fast
- no external terminal requirements

Risks:

- shared process state complexity

### Local shell / pane backend

Strengths:

- closer to independent workers
- good for visible parallel execution

Risks:

- environment synchronization
- permission sync complexity

### Remote

Strengths:

- off-machine or remote-session work

Risks:

- auth/session transport complexity
- latency and consistency issues

## Visible Supporting Pieces

### Team and teammate naming/layout

Signals:

- `teamHelpers`
- `teammateLayoutManager`
- `teammateModel`
- `teammatePromptAddendum`

Implication:

- agents likely have identity, layout, and prompt variation

### Worker permission state

Signals:

- `WorkerPendingPermission`
- permission poller hooks

Implication:

- workers can become blocked on approval and surface that in UI

### UI return and navigation

Signals:

- `useBackgroundTaskNavigation`
- `useTeammateViewAutoExit`

Implication:

- user can enter and exit teammate views or background task views

## Clean-Room Architectural Lessons

- represent every agent as a task with explicit lifecycle
- route all risky actions through a single approval authority
- keep backend execution pluggable
- preserve transcript clarity when multiple workers contribute

## Highest-Risk Areas

1. permission synchronization
2. stale agent state after context changes
3. duplicate or conflicting edits across workers
4. result-merging UX


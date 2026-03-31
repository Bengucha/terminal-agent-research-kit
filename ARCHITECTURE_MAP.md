# Architecture Map

This document describes a clean-room architecture for a terminal-based AI coding assistant inspired by the structure of the source snapshot in this workspace. It is written as original system design guidance and avoids proprietary implementation details.

## Goal

Build a terminal-native assistant that can:

- chat and execute actions in a REPL
- expose a controlled set of tools to a model
- support local files, shell commands, and external integrations
- scale from single-agent use to multi-agent workflows
- remain safe under automation

## System Overview

The architecture is best understood as eight major layers:

1. App bootstrap
2. Command layer
3. Tool layer
4. REPL/UI layer
5. Session/state layer
6. Integration layer
7. Safety/permissions layer
8. Extension layer

## Layer 1: App Bootstrap

Suggested responsibilities:

- parse CLI args
- load config and environment
- initialize logging and telemetry
- warm lightweight caches
- detect workspace/repository context
- construct the initial application state
- choose interactive or non-interactive mode

Suggested files:

- `src/app/main.ts`
- `src/app/init.ts`
- `src/app/runtime.ts`

Key design rule:

- startup should initialize only what is needed immediately
- expensive systems should be lazy-loaded

## Layer 2: Command Layer

This is the user-facing CLI command surface.

Examples:

- `/help`
- `/config`
- `/review`
- `/tasks`
- `/plugins`
- `/resume`

Responsibilities:

- define command metadata
- parse command arguments
- render command-specific UI or trigger workflows
- gate command availability by mode, feature flag, or capability

Suggested files:

- `src/commands/index.ts`
- `src/commands/types.ts`
- `src/commands/help.ts`
- `src/commands/config.ts`
- `src/commands/tasks.ts`

Design rule:

- commands should orchestrate behavior, not contain low-level execution logic

## Layer 3: Tool Layer

This is the model-facing action surface.

Examples:

- file read
- file edit
- shell command execution
- search/glob/grep
- browser or web fetch
- MCP tool/resource access
- tasks/todos
- agent/team coordination

Responsibilities:

- define tool schemas
- validate inputs
- execute operations
- return structured results
- cooperate with the permission system

Suggested files:

- `src/tools/index.ts`
- `src/tools/types.ts`
- `src/tools/shell/ShellTool.ts`
- `src/tools/files/FileReadTool.ts`
- `src/tools/files/FileEditTool.ts`
- `src/tools/mcp/McpToolAdapter.ts`

Design rule:

- tools should be isolated, typed, auditable, and permission-aware

## Layer 4: REPL/UI Layer

This is the terminal application itself.

Responsibilities:

- prompt input
- message rendering
- progress and status
- dialogs and confirmations
- keyboard shortcuts
- transcript navigation and search
- inline approval flows

Suggested files:

- `src/ui/repl/REPL.tsx`
- `src/ui/messages/MessageList.tsx`
- `src/ui/input/PromptInput.tsx`
- `src/ui/dialogs/PermissionDialog.tsx`
- `src/ui/status/StatusBar.tsx`

Design rule:

- UI state should be separate from session state and execution state

## Layer 5: Session and State Layer

This is the long-lived runtime memory of the application.

Responsibilities:

- current session metadata
- message history
- workspace context
- active tool calls
- queued commands
- current mode
- persisted transcripts
- session recovery/resume

Suggested files:

- `src/session/store.ts`
- `src/session/history.ts`
- `src/session/persistence.ts`
- `src/session/types.ts`

Recommended split:

- runtime state: in-memory and fast-changing
- persisted state: transcripts, settings, task outputs

## Layer 6: Integration Layer

This contains connections to external systems.

Examples:

- MCP servers
- IDE integrations
- auth providers
- cloud APIs
- browser automation
- notifications

Suggested files:

- `src/integrations/mcp/`
- `src/integrations/auth/`
- `src/integrations/ide/`
- `src/integrations/browser/`

Design rule:

- every integration should sit behind a narrow adapter boundary

## Layer 7: Safety and Permissions Layer

This is a first-class subsystem, not a utility.

Responsibilities:

- classify command risk
- validate paths
- enforce sandbox boundaries
- manage allow/deny rules
- prompt for approval when needed
- support automation modes safely

Suggested files:

- `src/permissions/classifier.ts`
- `src/permissions/rules.ts`
- `src/permissions/pathPolicy.ts`
- `src/permissions/prompts.ts`
- `src/permissions/modes.ts`

Design rule:

- all tools that can mutate state or execute code must flow through this layer

## Layer 8: Extension Layer

This provides modularity and ecosystem growth.

Examples:

- plugins
- skills
- custom commands
- custom tools
- bundled templates

Suggested files:

- `src/extensions/plugins/loader.ts`
- `src/extensions/plugins/registry.ts`
- `src/extensions/skills/registry.ts`

Design rule:

- extension loading should be declarative, validated, and reversible

## Cross-Cutting Concerns

### Feature flags

Use feature flags for:

- internal experiments
- optional integrations
- staged rollout of heavy features

### Telemetry

Capture:

- startup duration
- tool usage
- permission prompts
- error classes
- session lifecycle events

### Error handling

Every layer should produce:

- user-safe messages
- structured internal errors
- telemetry-safe metadata

### Performance

Priorities:

- fast startup
- incremental rendering
- lazy integration loading
- bounded log/message memory

## Suggested Directory Layout

```text
src/
  app/
  commands/
  tools/
  ui/
  session/
  integrations/
  permissions/
  extensions/
  tasks/
  utils/
```

## Request Flow

Typical interactive cycle:

1. User types a message or slash command.
2. Input layer classifies it as plain prompt, command, or shortcut action.
3. Session store records the turn.
4. Model receives context plus available tools.
5. Tool calls are validated and permission-checked.
6. Tool results are streamed back into the transcript.
7. UI updates status, output, and follow-up actions.
8. Session is persisted for resume/recovery.

## High-Risk Zones

These areas deserve extra code review and tests:

- shell execution
- file editing
- path resolution
- plugin loading
- MCP transports
- auth token storage
- automation or background execution

## Recommended Build Sequence

1. bootstrap and REPL shell
2. session store and transcript rendering
3. file tools and shell tools
4. permission system
5. command layer
6. MCP integration
7. plugins and agents


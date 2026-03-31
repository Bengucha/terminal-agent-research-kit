# Tool System Spec

This document defines a clean-room tool system for a terminal AI assistant.

## Purpose

The tool system allows a model to take controlled actions in the user environment using typed, inspectable, permission-aware operations.

## Design Goals

- strongly typed inputs and outputs
- easy registration and discovery
- clear permission boundaries
- composable execution model
- support for streaming progress
- easy auditing and telemetry

## Core Concepts

### Tool

A tool is a model-callable capability with:

- stable name
- human-readable description
- input schema
- execution function
- permission requirements

### Tool Call

A tool call is one invocation of a tool with validated input and runtime metadata.

### Tool Context

A tool should receive context such as:

- current working directory
- workspace roots
- session id
- user approval state
- cancellation signal
- output writer or progress sink

## Minimal Interface

```ts
export interface Tool<Input, Output> {
  name: string
  description: string
  schema: JsonSchema
  permissions: ToolPermissionDescriptor
  execute(input: Input, context: ToolContext): Promise<Output>
}
```

This interface is original design guidance, not copied code.

## Tool Categories

### Read tools

Examples:

- file read
- glob
- grep
- MCP resource read

Properties:

- low-risk
- usually eligible for broad allow rules

### Write tools

Examples:

- file edit
- file write
- notebook edit
- task update

Properties:

- medium to high risk
- should always carry path/workspace context

### Execution tools

Examples:

- shell
- PowerShell
- browser automation
- remote command execution

Properties:

- highest risk
- should use strict permission classification and output controls

### Coordination tools

Examples:

- task create/list/update
- agent send message
- plan mode transitions

Properties:

- control system state rather than external environment

## Registry Model

All tools should be registered centrally.

Recommended structure:

```ts
export interface ToolRegistry {
  list(): Tool<any, any>[]
  get(name: string): Tool<any, any> | undefined
  register(tool: Tool<any, any>): void
}
```

Recommended behavior:

- duplicate names are rejected
- tools can be filtered by mode or feature flag
- registry can expose only allowed tools for current session

## Input Validation

Every tool should define a schema.

Benefits:

- model sees expected shape
- runtime validates before execution
- errors become user-facing and actionable

Validation should happen before permission checks if the input is malformed.

## Output Contract

Tool outputs should be structured.

Suggested shape:

```ts
type ToolResult =
  | { ok: true; content: ToolContent[]; metadata?: Record<string, unknown> }
  | { ok: false; error: ToolError }
```

Possible content kinds:

- text
- json
- file reference
- image reference
- diff summary
- progress event

## Streaming and Progress

Long-running tools should report progress.

Examples:

- shell command starting
- files scanned count
- MCP request pending
- download percentage

Suggested progress events:

- `queued`
- `running`
- `waiting_for_permission`
- `stream`
- `completed`
- `failed`

## Execution Pipeline

Recommended pipeline for every tool call:

1. find tool in registry
2. validate input
3. derive permission request
4. check allow/deny policy
5. optionally prompt user
6. execute tool
7. capture structured result
8. emit telemetry and persist transcript event

## Tool Context Spec

Suggested fields:

```ts
export interface ToolContext {
  sessionId: string
  cwd: string
  workspaceRoots: string[]
  signal: AbortSignal
  approvalState: ApprovalState
  progress: (event: ToolProgressEvent) => void
  logger: Logger
}
```

## Permission Descriptor

Each tool should declare its general risk profile.

Suggested shape:

```ts
type ToolPermissionDescriptor = {
  kind: 'read' | 'write' | 'exec' | 'network' | 'coordination'
  requiresPathScoping?: boolean
  requiresCommandClassification?: boolean
  defaultMode: 'allow' | 'ask' | 'deny'
}
```

## Error Handling

Tool errors should be classified into:

- validation errors
- permission errors
- environment errors
- execution errors
- cancellation

User-facing errors should be short and actionable.

Internal logs may include richer metadata, but never unsafe secrets.

## Suggested Built-In Tools

### Files

- `read_file`
- `write_file`
- `edit_file`
- `glob`
- `grep`

### Shell

- `run_shell`
- `run_powershell`

### Web and external

- `web_fetch`
- `browser_open`

### MCP

- `mcp_list_resources`
- `mcp_read_resource`
- `mcp_call_tool`

### Workflow

- `task_create`
- `task_list`
- `task_update`
- `todo_write`

### Coordination

- `agent_spawn`
- `agent_message`

## Tool Composition

Avoid giant all-in-one tools.

Prefer:

- small tools with narrow contracts
- shared helpers under internal utility modules
- orchestration in the model or command layer

## Auditing

Every tool call should record:

- tool name
- input summary
- permission decision
- execution duration
- success/failure

For file and shell tools, also record:

- normalized target paths
- working directory
- high-level command prefix classification

## Safe Defaults

- read tools: default allow within workspace
- write tools: ask unless specifically approved
- exec tools: ask and classify
- network tools: explicit mode-based policy

## Extensibility

Support custom tools through manifests or modules with:

- unique name
- declared schema
- declared permissions
- version
- validation at load time

## Test Strategy

Minimum test coverage should include:

- registry uniqueness
- schema validation
- permission handoff
- cancellation
- path normalization
- shell command classification


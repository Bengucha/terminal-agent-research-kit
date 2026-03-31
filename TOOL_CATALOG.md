# Tool Catalog

This document catalogs the visible tool surface at a high level based on the `src/tools` tree and the central tool registry.

## Notes

- This is a clean-room capability map.
- Tool purpose is inferred from names and placement.

## File and Search Tools

### `FileReadTool`

- likely purpose: read file contents safely
- risk level: medium
- category: read

### `FileWriteTool`

- likely purpose: write file contents directly
- risk level: high
- category: write

### `FileEditTool`

- likely purpose: apply targeted code/text edits
- risk level: high
- category: write

### `NotebookEditTool`

- likely purpose: modify notebook-style documents
- risk level: high
- category: write

### `GlobTool`

- likely purpose: find files by pattern
- risk level: low
- category: read/search

### `GrepTool`

- likely purpose: search file contents
- risk level: low
- category: read/search

## Execution Tools

### `BashTool`

- likely purpose: run shell commands
- risk level: very high
- category: exec

### `PowerShellTool`

- likely purpose: run PowerShell commands
- risk level: very high
- category: exec

### `REPLTool`

- likely purpose: internal repl/session execution or advanced interaction tool
- risk level: high
- category: exec/internal

## Web and Retrieval Tools

### `WebFetchTool`

- likely purpose: fetch webpage content directly
- risk level: medium
- category: network/read

### `WebSearchTool`

- likely purpose: search the web
- risk level: medium
- category: network/search

### `WebBrowserTool`

- likely purpose: browser automation or page interaction
- risk level: high
- category: browser/network

## Planning and Task Tools

### `EnterPlanModeTool`

- likely purpose: switch into structured planning mode
- risk level: low
- category: coordination

### `ExitPlanModeTool`

- likely purpose: exit planning mode
- risk level: low
- category: coordination

### `TaskCreateTool`

- likely purpose: create task entries
- risk level: low
- category: workflow

### `TaskGetTool`

- likely purpose: fetch a task entry
- risk level: low
- category: workflow

### `TaskListTool`

- likely purpose: list tasks
- risk level: low
- category: workflow

### `TaskUpdateTool`

- likely purpose: update tasks
- risk level: medium
- category: workflow/write

### `TaskOutputTool`

- likely purpose: record or surface task output
- risk level: low
- category: workflow

### `TaskStopTool`

- likely purpose: stop a running task
- risk level: medium
- category: workflow/control

### `TodoWriteTool`

- likely purpose: maintain todo list state
- risk level: medium
- category: workflow/write

### `BriefTool`

- likely purpose: produce concise summary or short-form output
- risk level: low
- category: summarization/workflow

## MCP Tools

### `MCPTool`

- likely purpose: wrapper for MCP-exposed tools
- risk level: high
- category: integration/exec

### `ListMcpResourcesTool`

- likely purpose: enumerate resources from MCP servers
- risk level: low to medium
- category: integration/read

### `ReadMcpResourceTool`

- likely purpose: fetch resource content from MCP servers
- risk level: medium
- category: integration/read

### `McpAuthTool`

- likely purpose: satisfy authentication requirements for MCP access
- risk level: medium to high
- category: integration/auth

## Agent and Team Tools

### `AgentTool`

- likely purpose: spawn or coordinate sub-agents
- risk level: high
- category: coordination

### `SendMessageTool`

- likely purpose: send messages to another agent or teammate
- risk level: medium
- category: coordination

### `TeamCreateTool`

- likely purpose: create a multi-agent team
- risk level: medium
- category: coordination

### `TeamDeleteTool`

- likely purpose: delete or disband a team
- risk level: medium
- category: coordination

### `ListPeersTool`

- likely purpose: list other peers/agents/inbox participants
- risk level: low
- category: coordination

## Scheduled / Background / Trigger Tools

### `ScheduleCronTool`

- likely purpose: create, list, or delete scheduled triggers
- risk level: high
- category: automation

### `RemoteTriggerTool`

- likely purpose: trigger work remotely
- risk level: high
- category: automation/remote

### `SleepTool`

- likely purpose: pause until later step or proactive wakeup
- risk level: medium
- category: automation/control

### `MonitorTool`

- likely purpose: observe long-running process or source
- risk level: medium
- category: automation/monitoring

## User Interaction and Config Tools

### `AskUserQuestionTool`

- likely purpose: ask user targeted clarifying questions
- risk level: low
- category: interaction

### `ConfigTool`

- likely purpose: inspect or edit configuration
- risk level: medium
- category: config

### `SkillTool`

- likely purpose: access or apply skills
- risk level: low to medium
- category: extension

### `ToolSearchTool`

- likely purpose: search available tools dynamically
- risk level: low
- category: discovery

## Experimental / Testing / Internal Tools

### `SyntheticOutputTool`

- likely purpose: inject synthetic assistant/tool outputs
- risk level: medium
- category: testing/internal

### `TungstenTool`

- likely purpose: internal-only advanced tool
- risk level: unknown
- category: internal

### `TestingPermissionTool`

- likely purpose: test permission flows
- risk level: low in test context
- category: testing

### `OverflowTestTool`

- likely purpose: test context/output overflow behavior
- risk level: low in test context
- category: testing

### `VerifyPlanExecutionTool`

- likely purpose: verify plan compliance or execution
- risk level: medium
- category: planning/verification

### `TerminalCaptureTool`

- likely purpose: capture terminal output/panel state
- risk level: medium
- category: observability

### `WorkflowTool`

- likely purpose: run workflow scripts
- risk level: high
- category: automation/extensibility

## Most Critical Tools To Audit

1. `BashTool`
2. `PowerShellTool`
3. `FileEditTool`
4. `FileWriteTool`
5. `MCPTool`
6. `AgentTool`
7. `ScheduleCronTool`
8. `WebBrowserTool`


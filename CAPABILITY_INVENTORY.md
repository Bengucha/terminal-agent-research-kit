# Capability Inventory

This document is a high-level capability inventory derived from the visible source tree in this workspace. It catalogs commands, tools, subsystems, and likely user flows without copying proprietary implementation.

## Scope and Confidence

This inventory is based on:

- directory and file names
- visible command and tool registries
- a small sample of central entrypoint files

Confidence is highest for:

- what major capabilities exist
- how the product is partitioned
- what kinds of workflows are supported

Confidence is lower for:

- exact UX behavior of every command
- which feature flags were enabled in any real build
- final public naming versus internal naming

## Snapshot Summary

Visible scale:

- `src/` only, no repo root metadata
- about 1,902 source files
- 86 command directories under `src/commands`
- 42 visible tool directories under `src/tools`

Dominant themes:

- terminal-first AI assistant
- chat/repl workflow
- command registry and tool registry
- shell and file manipulation
- MCP integration
- plugin and skills ecosystem
- session persistence
- strong permission and safety logic
- multi-agent/swarm support

## 1. Command Capability Inventory

The command surface appears broad and productized. Based on names, it can be grouped as follows.

### Setup and onboarding

Commands:

- `init`
- `onboarding`
- `terminalSetup`
- `install-github-app`
- `install-slack-app`
- `login`
- `logout`
- `oauth-refresh`
- `desktop`
- `mobile`

Inferred capabilities:

- initial environment setup
- account linking and auth refresh
- integration install wizards
- cross-platform/client onboarding

### Core interaction and session management

Commands:

- `help`
- `resume`
- `session`
- `status`
- `summary`
- `rewind`
- `rename`
- `tag`
- `share`
- `export`
- `exit`

Inferred capabilities:

- browse and resume prior sessions
- rename or organize sessions
- inspect current session state
- export or share transcripts
- rewind conversation state

### Prompt/context/memory workflows

Commands:

- `context`
- `memory`
- `files`
- `copy`
- `compact`
- `brief`
- `thinkback`
- `thinkback-play`

Inferred capabilities:

- manage prompt context and file inclusion
- inspect or curate memory-like state
- copy and summarize content
- compact context for long sessions
- possibly replay or review prior reasoning/session state

### Planning, tasks, and workflow control

Commands:

- `plan`
- `tasks`
- `passes`
- `fast`
- `effort`
- `advisor`
- `ultraplan`

Inferred capabilities:

- structured planning mode
- task list creation/tracking
- optional iterative passes
- speed vs depth controls
- advice or planning assistance layers

### Review, diff, and code change workflows

Commands:

- `review`
- `security-review`
- `diff`
- `pr_comments`
- `commit`
- `commit-push-pr`
- `branch`
- `release-notes`

Inferred capabilities:

- code review
- security-focused review
- diff inspection
- PR-related workflows
- branch and commit automation
- release note generation

### Config, policy, and environment controls

Commands:

- `config`
- `permissions`
- `privacy-settings`
- `sandbox-toggle`
- `remote-env`
- `env`
- `model`
- `output-style`
- `rate-limit-options`
- `reset-limits`
- `mock-limits`
- `upgrade`

Inferred capabilities:

- local settings editing
- permission mode inspection and updates
- privacy and sandbox control
- environment or remote-env inspection
- model selection
- output formatting preferences
- quota/rate-limit controls

### MCP, plugins, and skills

Commands:

- `mcp`
- `plugin`
- `reload-plugins`
- `skills`
- `hooks`

Inferred capabilities:

- manage MCP integrations
- install/configure plugins
- reload extension surfaces without full restart
- inspect skill system
- configure lifecycle hooks

### IDE, browser, and remote surfaces

Commands:

- `ide`
- `chrome`
- `bridge`
- `remote-setup`
- `teleport`

Inferred capabilities:

- IDE connection/integration
- browser or Chrome-assisted workflows
- bridge/daemon/remote session flows
- environment transfer or session teleportation

### Diagnostics and support

Commands:

- `doctor`
- `debug-tool-call`
- `heapdump`
- `stats`
- `insights`
- `usage`
- `extra-usage`
- `perf-issue`
- `ant-trace`

Inferred capabilities:

- environment health checks
- debug tool-call behavior
- memory/process debugging
- usage and diagnostics reports
- deeper performance issue capture

### Personalization and UX extras

Commands:

- `color`
- `theme`
- `keybindings`
- `vim`
- `voice`
- `stickers`
- `good-claude`
- `btw`
- `bughunter`

Inferred capabilities:

- appearance settings
- keyboard mode customization
- vim-style control mode
- voice mode
- novelty or internal persona features
- experimental or internal workflows

### Commands with stronger internal/experimental signals

Examples:

- `good-claude`
- `bughunter`
- `ant-trace`
- `mock-limits`
- `perf-issue`
- `bridge-kick`
- `ultraplan`

These suggest:

- internal support/debug surfaces
- dogfooding or experiment-only commands
- operational tooling not meant for broad public use

## 2. Tool Capability Inventory

The tool surface is the model-callable action layer. It appears richer than the command layer in terms of direct system interaction.

### File and workspace tools

Tools:

- `FileReadTool`
- `FileWriteTool`
- `FileEditTool`
- `NotebookEditTool`
- `GlobTool`
- `GrepTool`

Inferred capabilities:

- read source files
- write and patch files
- operate on notebook-like documents
- search files and contents

### Execution tools

Tools:

- `BashTool`
- `PowerShellTool`
- `REPLTool`

Inferred capabilities:

- run shell commands
- run PowerShell commands on Windows
- possibly interact with an internal or embedded repl-like execution environment

### Search and web tools

Tools:

- `WebFetchTool`
- `WebSearchTool`
- `ToolSearchTool`

Inferred capabilities:

- fetch webpages directly
- search the web
- discover available tools dynamically

### Planning and workflow tools

Tools:

- `EnterPlanModeTool`
- `ExitPlanModeTool`
- `TaskCreateTool`
- `TaskGetTool`
- `TaskListTool`
- `TaskUpdateTool`
- `TaskOutputTool`
- `TaskStopTool`
- `TodoWriteTool`
- `BriefTool`

Inferred capabilities:

- switch planning states
- create and manage structured tasks
- emit task outputs
- stop running task flows
- maintain todo lists
- produce short summaries/briefs

### MCP tools

Tools:

- `MCPTool`
- `ListMcpResourcesTool`
- `ReadMcpResourceTool`
- `McpAuthTool`

Inferred capabilities:

- expose remote/local MCP tools to the model
- browse MCP resource spaces
- fetch MCP-backed data
- handle auth for MCP servers

### Agent and coordination tools

Tools:

- `AgentTool`
- `SendMessageTool`
- `TeamCreateTool`
- `TeamDeleteTool`
- `RemoteTriggerTool`
- `ScheduleCronTool`
- `SleepTool`

Inferred capabilities:

- create or coordinate other agents
- message teammates or sub-agents
- create or remove teams
- trigger remote or scheduled actions
- sleep/wait semantics for proactive flows

### User-interaction and config tools

Tools:

- `AskUserQuestionTool`
- `ConfigTool`
- `SkillTool`

Inferred capabilities:

- actively request clarifications from the user
- inspect or update settings/config
- interact with skill definitions or discovery

### Advanced/experimental tools

Signals seen in registry:

- `TungstenTool`
- `SyntheticOutputTool`
- `TerminalCaptureTool`
- `WebBrowserTool`
- `OverflowTestTool`
- `VerifyPlanExecutionTool`
- `TestingPermissionTool`
- `ListPeersTool`
- `WorkflowTool`
- push-notification and user-file tools behind feature gates

These imply:

- synthetic transcript/output injection
- browser automation or direct browser access
- test and verification tooling
- peer/inbox communication
- workflow-script execution
- notification delivery

## 3. Subsystem Capability Inventory

### `bootstrap/`

Likely capabilities:

- global startup state
- early process initialization
- turn/session counters

### `bridge/`

Likely capabilities:

- remote bridge or daemon handshake
- bridge-specific UI and messaging
- session creation and runner logic

### `cli/`

Likely capabilities:

- non-interactive or structured CLI I/O
- remote I/O abstraction
- update handling
- transport layer support

### `components/`

Likely capabilities:

- transcript rendering
- prompt input
- settings UI
- permissions dialogs
- MCP dialogs
- tasks, teams, and memory views

### `context/`

Likely capabilities:

- assemble model/user/system context
- stats and environment context

### `coordinator/`

Likely capabilities:

- coordinator-mode orchestration
- special multi-agent or supervisory control paths

### `hooks/`

Strong signals for capabilities:

- history search and arrow-key history
- IDE integration and logging
- inbox polling
- prompt suggestions
- task list watching
- remote session and SSH session support
- swarm initialization and permission polling
- voice integration
- virtual scrolling

### `plugins/` and `utils/plugins/`

Likely capabilities:

- plugin discovery and load order
- marketplace integration
- installation/update/cache management
- agent/command/hook/output-style loading from plugins

### `services/`

Visible service areas:

- analytics
- api
- lsp
- mcp
- oauth
- plugins
- policy limits
- remote managed settings
- settings sync
- prompt suggestion
- memory sync

This suggests a fairly mature backend/service layer.

### `tasks/`

Visible task families:

- `DreamTask`
- `InProcessTeammateTask`
- `LocalAgentTask`
- `LocalShellTask`
- `RemoteAgentTask`

Inferred capabilities:

- execute tasks locally or remotely
- represent teammate agent work as tasks
- support shell-backed tasks and long-running jobs

### `utils/permissions/`

Likely capabilities:

- permission rules
- dangerous pattern detection
- path validation
- mode transitions
- prompt result schemas
- rule parsing and shadow detection

### `utils/swarm/`

Likely capabilities:

- in-process runners
- teammate layouts
- permission sync across agents
- backend abstractions for panes or terminals

### `vim/`

Likely capabilities:

- modal navigation/editing semantics
- motions/operators/text objects

### `voice/`

Likely capabilities:

- voice mode gating or activation

## 4. Inferred UX Flow Inventory

These flows are not fully confirmed, but they are strongly implied by the visible structure.

### Flow A: Standard coding assistant loop

Likely steps:

1. user opens the terminal UI
2. REPL screen loads transcript and prompt input
3. user enters a prompt
4. system assembles context, settings, and tool availability
5. model responds and may call tools
6. tool calls render inline
7. final assistant response appears in transcript

Evidence:

- `screens/REPL.tsx`
- `components/PromptInput/`
- `history.ts`
- `query.ts`
- `tools.ts`

### Flow B: Slash command workflow

Likely steps:

1. user types a slash command
2. command parsing routes to command registry
3. command either opens a UI flow or generates a prompt/workflow

Evidence:

- `commands.ts`
- many command modules
- hooks like `useMergedCommands.ts`

### Flow C: Safe shell execution

Likely steps:

1. model or user requests shell execution
2. command/prefix/path classifier runs
3. permission rules are checked
4. prompt may be shown
5. command executes
6. output is rendered in transcript

Evidence:

- `BashTool`
- `PowerShellTool`
- `utils/permissions/`
- `utils/shell/`
- `components/permissions/`

### Flow D: File edit workflow

Likely steps:

1. user asks for a code change
2. assistant reads files and searches code
3. edit/write tool produces patch or write
4. modified result is shown and persisted

Evidence:

- file tools
- search tools
- diff components
- review/diff commands

### Flow E: MCP server integration

Likely steps:

1. user configures MCP server
2. system connects over stdio or remote transport
3. server tools/resources are discovered
4. assistant calls remote tools or reads resources
5. MCP-specific dialogs appear when auth or elicitation is needed

Evidence:

- `services/mcp/client.ts`
- MCP tools
- `components/mcp/`
- `commands/mcp/`

### Flow F: Plugin/skills lifecycle

Likely steps:

1. bundled and installed plugins are discovered
2. plugin commands/tools/hooks/output styles are loaded
3. skills are loaded from built-in, plugin, and directory sources
4. changes can be reloaded during runtime

Evidence:

- `utils/plugins/loadPluginCommands.ts`
- `skills/loadSkillsDir.js`
- `reload-plugins`
- `skillChangeDetector.ts`

### Flow G: Session resume and replay

Likely steps:

1. user opens resume/session command
2. prior sessions are listed or searched
3. transcript is restored into REPL state
4. optional replay or rewind features are available

Evidence:

- `resume`
- `session`
- `rewind`
- `assistant/sessionHistory.ts`
- `sessionStorage.ts`

### Flow H: Multi-agent teamwork

Likely steps:

1. main assistant creates or connects to teammate tasks
2. teammates run in-process, local, or remote backends
3. permissions and messages are synchronized
4. user can inspect or return from teammate views

Evidence:

- `AgentTool`
- `tasks/InProcessTeammateTask`
- `utils/swarm/`
- `useTeammateViewAutoExit.ts`
- `leaderPermissionBridge.ts`

### Flow I: Planning/task mode

Likely steps:

1. user enters plan mode or creates tasks
2. task list is tracked separately from chat transcript
3. tasks are updated as work progresses
4. mode can be exited explicitly

Evidence:

- plan mode tools
- task tools
- task watcher hooks
- `components/tasks/`

### Flow J: IDE/browser-assisted workflows

Likely steps:

1. user connects IDE or browser integration
2. assistant receives selection/status signals
3. browser or IDE context can enrich prompts or actions

Evidence:

- `commands/ide`
- `commands/chrome`
- `hooks/useIDEIntegration.tsx`
- `hooks/usePromptsFromClaudeInChrome.tsx`

## 5. Capability Maturity Signals

Strong signals that this was not a toy project:

- multiple transports
- startup profiling and telemetry
- managed settings
- policy limits
- secure storage
- marketplace/plugin management
- task and team coordination
- many UX hooks and dialogs
- cross-shell support

## 6. “Easter Egg” and Product Personality Inventory

These do not reveal implementation details, but they do show product character.

### Buddy / companion mode

Signals:

- `src/buddy/`
- `CompanionSprite.tsx`
- `useBuddyNotification.tsx`

Implication:

- a visual or persona-based companion layer

### Vim mode

Signals:

- `src/vim/`
- `commands/vim`
- `useVimInput.ts`

Implication:

- modal editing/navigation in the terminal assistant

### Voice mode

Signals:

- `commands/voice`
- `useVoiceIntegration.tsx`
- `voiceModeEnabled.ts`

Implication:

- optional voice-assisted interaction

### Novelty or internal personality commands

Signals:

- `good-claude`
- `stickers`
- `btw`
- `bughunter`
- `torch`

Implication:

- experiments, personality surfaces, or internal tools

## 7. Notable Architectural Patterns

### Registry-centric design

Commands and tools are centrally assembled and then filtered or enabled by mode.

### Heavy feature gating

Many capabilities are behind `feature(...)` or environment checks.

### Lazy loading

Large or optional modules are often deferred until needed.

### Safety-aware execution

Permissions appear deeply integrated with shell and file tools.

### Terminal app, not just a CLI wrapper

The volume of REPL, component, hook, and dialog files suggests a full terminal application experience.

## 8. Highest-Value Areas For Further Clean-Room Analysis

If the goal is architectural understanding, the next best deep dives would be:

1. command catalog with inferred purpose per command
2. tool catalog with risk level and likely schema category
3. session-state lifecycle map
4. permissions decision lifecycle map
5. agent/swarm lifecycle map
6. plugin and skills lifecycle map

## 9. Recommended Reading Paths

### To understand the product quickly

1. `src/main.tsx`
2. `src/screens/REPL.tsx`
3. `src/commands.ts`
4. `src/tools.ts`

### To understand safety

1. `src/utils/permissions/`
2. `src/utils/shell/`
3. `src/utils/powershell/`
4. shell and file tools

### To understand extensibility

1. `src/services/mcp/`
2. `src/utils/plugins/`
3. `src/skills/`
4. `src/utils/swarm/`

## 10. Bottom Line

This snapshot appears to contain the source structure for a large, mature terminal AI coding assistant with:

- deep tool-calling support
- strong execution safety controls
- multiple product modes and experiments
- plugin, skill, and MCP extensibility
- session persistence and multi-agent ambitions

Even without copying implementation, the architecture reveals a lot about how such a product can be designed cleanly from scratch.


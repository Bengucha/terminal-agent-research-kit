# Clean-Room Tool Builder Guide

This document is a high-level architectural guide derived from reading the codebase structure and behavior. It intentionally avoids copying proprietary implementation snippets. Use it as a reference for building a new tool with similar capabilities from first principles.

## Scope

This source snapshot appears to be a large terminal-based AI coding assistant implemented with:

- TypeScript and TSX
- Bun-specific feature gating
- React + Ink for terminal UI
- Command and tool registries
- MCP integration
- Plugin/skill systems
- Strong shell/file permission controls
- Session, telemetry, and agent/swarm infrastructure

The root snapshot only contains `src/`, so some surrounding repo files are missing.

## Read First

These are the most important files for understanding the system shape:

- `src/main.tsx`
  - Main process entrypoint.
  - Performs startup side effects, initializes settings/auth/telemetry/plugins, and wires the CLI to the interactive UI.
- `src/commands.ts`
  - Central command registry.
  - Good reference for how user-facing commands are discovered and enabled.
- `src/tools.ts`
  - Central tool registry.
  - Good reference for how model-available tools are defined and exposed.
- `src/screens/REPL.tsx`
  - Main interactive terminal experience.
  - Likely the highest-value file for understanding the product UX.
- `src/entrypoints/init.ts`
  - Startup initialization path.
  - Useful for identifying environment setup, trust/safety checks, and async boot sequencing.

## Core Internal Areas

### Command layer

- `src/commands/`
- Responsibilities:
  - Slash-style commands and interactive task commands
  - User-facing workflow actions like config, review, plugins, tasks, sessions, auth, branching, export, doctor
- Architectural pattern:
  - One folder per command family
  - Small `index.ts` files that export a command module
  - Central registration from `src/commands.ts`

### Tool layer

- `src/tools/`
- Responsibilities:
  - Model-callable tools such as shell, file read/write/edit, search, MCP access, tasks, agents, planning
- Architectural pattern:
  - One directory per tool
  - Shared `Tool` contracts in `src/Tool.ts`
  - Central registry in `src/tools.ts`

Key built-in tools visible from names:

- `AgentTool`
- `BashTool`
- `PowerShellTool`
- `FileReadTool`
- `FileWriteTool`
- `FileEditTool`
- `GlobTool`
- `GrepTool`
- `LSPTool`
- `MCPTool`
- `ListMcpResourcesTool`
- `ReadMcpResourceTool`
- `TaskCreateTool`, `TaskGetTool`, `TaskListTool`, `TaskUpdateTool`
- `TodoWriteTool`
- plan/worktree/team tools

### Terminal UI

- `src/screens/`
- `src/components/`
- `src/hooks/`
- `src/ink/`

This appears to be the interactive assistant shell:

- prompt input
- message list
- keybindings
- dialogs
- status displays
- selection/search/navigation

Large files suggest the UI is highly stateful and feature-rich.

### MCP integration

- `src/services/mcp/`
- `src/tools/MCPTool/`
- `src/components/mcp/`

Capabilities implied by file names:

- connect to MCP servers over stdio, SSE, HTTP, WebSocket
- expose MCP tools/resources to the assistant
- auth/elicitation flows
- prompt/resource listing and reading

If you want to rebuild a modern tool platform, this area is one of the strongest references conceptually.

### Permissions and safety

- `src/utils/permissions/`
- `src/utils/shell/`
- `src/utils/powershell/`
- `src/utils/sandbox/`

This is one of the most important subsystems in the snapshot.

Observed logic themes:

- command allow/deny rules
- dangerous pattern detection
- shell prefix matching
- auto-mode restrictions
- path validation
- permission prompt/update flow
- filesystem and sandbox boundaries

For a new tool, replicate the safety model first, not last.

### Plugins and skills

- `src/utils/plugins/`
- `src/plugins/`
- `src/skills/`
- `src/utils/skills/`

Observed responsibilities:

- plugin loading and validation
- installation and marketplace logic
- startup checks
- versioning and cache handling
- skill discovery and change detection

This suggests the system is built to be extended by third-party or bundled modules.

### Agents and swarm/team features

- `src/utils/swarm/`
- `src/tools/AgentTool/`
- `src/tasks/`

Observed responsibilities:

- spawning or coordinating multiple worker/teammate agents
- permission synchronization across workers
- in-process or pane-based execution backends
- team state and reconnection

This is a differentiating product area if you are designing a coding assistant.

### State, sessions, and persistence

- `src/bootstrap/state.ts`
- `src/utils/sessionStorage.ts`
- `src/history.ts`
- `src/assistant/sessionHistory.ts`

Likely responsibilities:

- current session state
- token/cost/session metadata
- transcript persistence
- session resume/recovery
- global runtime flags

## Core Logic Patterns

### 1. Registry-driven architecture

The system appears to rely on central registries for both commands and tools. This is useful because:

- new features can be added in isolated modules
- UI and model exposure can be controlled from one place
- feature flags can selectively enable functionality

Recommended clean-room design:

1. Define a `Command` interface.
2. Define a `Tool` interface.
3. Keep discovery and registration centralized.
4. Keep execution logic local to each module.

### 2. Feature-flagged loading

The codebase heavily uses feature flags and conditional imports. This likely serves:

- product segmentation
- experimental rollouts
- dead code elimination in builds
- internal-only features

Recommended clean-room design:

- build a small `feature(name)` helper
- gate optional modules behind it
- avoid importing heavy subsystems until needed

### 3. Lazy loading to control startup cost

Startup files show clear attention to performance:

- kickoff side effects early
- prefetch auth/settings in parallel
- lazy-load heavy telemetry and optional modules
- avoid circular dependency issues with deferred requires

Recommended clean-room design:

- separate bootstrap from interaction runtime
- prefetch only critical caches
- dynamically import optional services

### 4. Terminal-first UX with React/Ink

This codebase is not a plain shell wrapper. It appears to treat the terminal as a real application surface:

- dialogs
- keybinding layers
- search/select interactions
- prompt modes
- status areas
- notifications

Recommended clean-room design:

- choose a single terminal rendering framework
- centralize keyboard/input state
- keep the message list and prompt input decoupled

### 5. Safety before automation

The permission layer suggests an intentional principle:

- autonomous operation exists
- but command execution is classified and constrained
- dangerous wildcard or interpreter-prefixed permission rules are treated specially

Recommended clean-room design:

- classify commands before execution
- distinguish read-only, scoped-write, and arbitrary-exec paths
- store permission rules structurally, not as raw strings alone

## “Easter Eggs” and Interesting Signals

These are not implementation secrets, just notable product signals from names and structure:

- `buddy/`
  - suggests a companion or mascot mode
- `vim/`
  - custom modal editing/navigation support
- `voice/`
  - optional voice mode integration
- `bridge/`
  - remote or daemon-style session bridging
- `teleport/`
  - environment/session transfer workflow
- `ultraplan`, `brief`, `thinkback`, `bughunter`, `btw`, `torch`
  - product-specific command personalities or experiments
- `coordinator/` and swarm backends
  - multi-agent orchestration appears to be a first-class concept

## Strongest Subsystems To Rebuild

If you want to build a new tool inspired by this architecture, these are the best clean-room targets:

### Minimal viable version

- CLI entrypoint
- interactive REPL UI
- tool registry
- shell tool with safe execution modes
- file read/edit tools
- session history

### Strong second wave

- MCP client/resource integration
- permission rules and approval flow
- plugin system
- task/todo system
- resumable sessions

### Differentiators

- multi-agent orchestration
- browser + IDE integration
- skills marketplace
- cross-shell support with strict safety semantics

## Suggested Clean-Room File Layout

You could build a fresh implementation around a simpler structure like:

```text
src/
  app/
    main.ts
    init.ts
  cli/
    commands.ts
    repl.tsx
  commands/
    help.ts
    config.ts
    tasks.ts
  tools/
    index.ts
    shell/
    files/
    search/
    mcp/
  permissions/
    rules.ts
    classifier.ts
    prompts.ts
  sessions/
    store.ts
    history.ts
  ui/
    components/
    hooks/
  plugins/
    loader.ts
  agents/
    coordinator.ts
```

## Build Notes For A New Tool

### Recommended design principles

- Keep commands and tools separate.
- Treat shell execution as a privileged subsystem.
- Make all external integrations optional and lazy.
- Store session history independently from UI state.
- Avoid giant files where possible; split by domain early.

### Suggested implementation order

1. Build startup/init and the REPL shell.
2. Add file read, file edit, and shell tools.
3. Add a permission prompt and rule system.
4. Add command registry and slash commands.
5. Add session resume/history.
6. Add MCP support.
7. Add plugins and multi-agent features.

## Constraints Of This Snapshot

- No root-level build files were present.
- No Git metadata was present.
- No tests were found under `src`.
- Some implementation details may depend on missing files outside this snapshot.

## If You Want To Continue

Useful next documents to create would be:

- `ARCHITECTURE_MAP.md`
- `TOOL_SYSTEM_SPEC.md`
- `PERMISSIONS_MODEL_SPEC.md`
- `MCP_INTEGRATION_SPEC.md`
- `REPL_UI_MAP.md`

Those can all be written in a clean-room style as original documentation.

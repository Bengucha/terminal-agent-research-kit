# Key Files Index

This is a high-level reading index for the most important files visible in the snapshot.

## Tier 1: Start Here

### `src/main.tsx`

- role: main entrypoint
- why read: best overview of startup wiring and major dependencies
- risk level: high
- architecture value: very high

### `src/screens/REPL.tsx`

- role: primary interactive screen
- why read: likely contains the core user workflow and UI state choreography
- risk level: high
- architecture value: very high

### `src/commands.ts`

- role: command registry
- why read: maps user-facing command surface
- risk level: medium
- architecture value: very high

### `src/tools.ts`

- role: tool registry
- why read: maps model-facing action surface
- risk level: high
- architecture value: very high

### `src/entrypoints/init.ts`

- role: startup initialization path
- why read: explains boot sequence and background initialization strategy
- risk level: high
- architecture value: high

## Tier 2: Core Runtime

### `src/bootstrap/state.ts`

- role: shared runtime/session state
- why read: likely central state backbone
- risk level: high
- architecture value: high

### `src/history.ts`

- role: transcript and prompt history handling
- why read: useful for session behavior and reference parsing
- risk level: medium
- architecture value: high

### `src/utils/sessionStorage.ts`

- role: persistence and resume support
- why read: key for session lifecycle and storage model
- risk level: medium
- architecture value: high

### `src/query.ts`

- role: likely model query orchestration
- why read: helps understand request assembly and turn flow
- risk level: high
- architecture value: high

### `src/QueryEngine.ts`

- role: query execution abstraction
- why read: likely central to model interaction pipeline
- risk level: high
- architecture value: high

## Tier 3: Safety and Execution

### `src/Tool.ts`

- role: base tool contracts/types
- why read: defines model action boundary
- risk level: high
- architecture value: high

### `src/utils/permissions/permissionSetup.ts`

- role: permission mode/setup logic
- why read: strong signal for safety model
- risk level: very high
- architecture value: high

### `src/utils/permissions/permissions.ts`

- role: permission decision logic
- why read: likely core allow/deny engine
- risk level: very high
- architecture value: high

### `src/utils/permissions/dangerousPatterns.ts`

- role: risky command/pattern detection
- why read: reveals safety threat model
- risk level: very high
- architecture value: high

### `src/utils/shell/readOnlyCommandValidation.ts`

- role: shell command safety classification
- why read: likely key for automation-safe shell usage
- risk level: very high
- architecture value: high

### `src/utils/powershell/parser.ts`

- role: PowerShell parsing/classification
- why read: reveals Windows-specific execution safety approach
- risk level: very high
- architecture value: medium to high

## Tier 4: Tool Implementations

### `src/tools/BashTool/BashTool.tsx`

- role: shell execution tool
- why read: major execution primitive
- risk level: very high
- architecture value: high

### `src/tools/PowerShellTool/PowerShellTool.tsx`

- role: PowerShell execution tool
- why read: Windows execution path
- risk level: very high
- architecture value: high

### `src/tools/FileEditTool/FileEditTool.ts`

- role: file mutation tool
- why read: core editing capability
- risk level: high
- architecture value: high

### `src/tools/FileReadTool/FileReadTool.ts`

- role: file inspection tool
- why read: foundational low-risk tool
- risk level: medium
- architecture value: medium

### `src/tools/AgentTool/AgentTool.tsx`

- role: agent/sub-agent orchestration
- why read: likely central to multi-agent workflows
- risk level: high
- architecture value: high

## Tier 5: MCP and Integrations

### `src/services/mcp/client.ts`

- role: MCP client runtime
- why read: most central MCP file visible
- risk level: high
- architecture value: high

### `src/services/mcp/config.ts`

- role: MCP configuration loading
- why read: reveals server config model
- risk level: medium
- architecture value: medium

### `src/tools/MCPTool/MCPTool.ts`

- role: adapter for MCP-exposed tools
- why read: helpful for tool wrapping strategy
- risk level: high
- architecture value: high

### `src/tools/ListMcpResourcesTool/ListMcpResourcesTool.ts`

- role: list MCP resources
- why read: resource UX model
- risk level: medium
- architecture value: medium

### `src/tools/ReadMcpResourceTool/ReadMcpResourceTool.ts`

- role: read MCP resources
- why read: resource access boundary
- risk level: medium
- architecture value: medium

## Tier 6: Extension and Product Surfaces

### `src/utils/plugins/pluginLoader.ts`

- role: plugin loading
- why read: extension entrypoint
- risk level: high
- architecture value: high

### `src/utils/plugins/validatePlugin.ts`

- role: plugin validation
- why read: extension safety model
- risk level: high
- architecture value: medium

### `src/commands/plugin/ManagePlugins.tsx`

- role: plugin UI/workflow
- why read: product surface for plugin operations
- risk level: medium
- architecture value: medium

### `src/components/Settings/Config.tsx`

- role: settings UI
- why read: useful for user-facing configuration model
- risk level: medium
- architecture value: medium

## Tier 7: “Interesting Signals”

### `src/buddy/CompanionSprite.tsx`

- role: companion or mascot UI surface
- why read: product personality and experimental UI
- risk level: low
- architecture value: low to medium

### `src/utils/swarm/inProcessRunner.ts`

- role: local swarm execution backend
- why read: multi-agent runtime signal
- risk level: high
- architecture value: high

### `src/utils/teleport/api.ts`

- role: environment/session transfer support
- why read: reveals remote workflow ambitions
- risk level: medium
- architecture value: medium

## Suggested Reading Order

1. `src/main.tsx`
2. `src/entrypoints/init.ts`
3. `src/commands.ts`
4. `src/tools.ts`
5. `src/screens/REPL.tsx`
6. `src/bootstrap/state.ts`
7. `src/Tool.ts`
8. permissions files
9. MCP files
10. plugin and swarm files


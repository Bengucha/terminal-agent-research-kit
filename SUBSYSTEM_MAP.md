# Subsystem Map

This document breaks the source snapshot into major subsystems and explains the role each one appears to play at a high level.

## 1. App Bootstrap

Primary signals:

- `src/main.tsx`
- `src/entrypoints/init.ts`
- `src/bootstrap/`

Purpose:

- start the application
- apply config and environment
- initialize trust, auth, telemetry, and startup services
- route into interactive or command mode

Why it matters:

- this is the best place to understand startup order, feature gates, and cross-cutting dependencies

## 2. REPL and Terminal UI

Primary signals:

- `src/screens/REPL.tsx`
- `src/components/`
- `src/hooks/`
- `src/ink/`
- `src/keybindings/`

Purpose:

- render the chat/repl interface
- manage prompt input and transcript display
- support dialogs, keyboard navigation, and status surfaces

Why it matters:

- this is likely the product’s main user experience layer

## 3. Command System

Primary signals:

- `src/commands.ts`
- `src/commands/`

Purpose:

- define slash-style and CLI commands
- route user actions into workflows

Notable characteristics:

- many command families
- likely mixes user workflows, setup flows, debugging, and experimental surfaces

## 4. Tool Runtime

Primary signals:

- `src/tools.ts`
- `src/Tool.ts`
- `src/tools/`

Purpose:

- define actions the model can invoke
- expose filesystem, shell, MCP, tasks, and coordination actions

Why it matters:

- this is the core agent execution surface

## 5. Session, History, and Persistence

Primary signals:

- `src/history.ts`
- `src/assistant/sessionHistory.ts`
- `src/utils/sessionStorage.ts`
- `src/bootstrap/state.ts`

Purpose:

- store transcript history
- resume previous sessions
- track session metadata and runtime state

## 6. Permissions and Safety

Primary signals:

- `src/utils/permissions/`
- `src/utils/shell/`
- `src/utils/powershell/`
- `src/utils/sandbox/`

Purpose:

- govern file and command execution
- prompt for risky actions
- classify dangerous operations
- scope behavior to allowed directories and rules

Why it matters:

- one of the most important and differentiating subsystems

## 7. MCP Integration

Primary signals:

- `src/services/mcp/`
- `src/tools/MCPTool/`
- `src/tools/ListMcpResourcesTool/`
- `src/tools/ReadMcpResourceTool/`
- `src/components/mcp/`

Purpose:

- connect to external MCP servers
- list resources and tools
- invoke external capabilities from the assistant

## 8. Plugin and Skill Ecosystem

Primary signals:

- `src/plugins/`
- `src/skills/`
- `src/utils/plugins/`
- `src/utils/skills/`

Purpose:

- load bundled and installed extensions
- validate plugin packages
- manage marketplace-like workflows

## 9. Remote / Bridge / Session Transport

Primary signals:

- `src/bridge/`
- `src/cli/transports/`
- `src/remote/`
- `src/server/`

Purpose:

- connect the terminal session to remote or daemon-like environments
- handle message and session transport

## 10. Agents / Swarm / Coordination

Primary signals:

- `src/utils/swarm/`
- `src/tools/AgentTool/`
- `src/tasks/`
- `src/coordinator/`

Purpose:

- support multiple working agents or teammates
- share permission and execution context
- coordinate agent tasks and layouts

## 11. Auth and Account Context

Primary signals:

- `src/utils/auth.ts`
- `src/constants/oauth.ts`
- `src/services/oauth/`
- `src/utils/secureStorage/`

Purpose:

- user authentication
- token handling
- account state caching
- secure storage integration

## 12. Settings and Managed Configuration

Primary signals:

- `src/utils/settings/`
- `src/utils/config.ts`
- `src/utils/settings/mdm/`
- `src/services/remoteManagedSettings/`

Purpose:

- local config
- managed/enterprise-style settings
- settings validation and change detection

## 13. Telemetry and Diagnostics

Primary signals:

- `src/utils/telemetry/`
- `src/services/analytics/`
- `src/utils/startupProfiler.ts`
- `src/utils/log.ts`

Purpose:

- event logging
- performance tracing
- startup timing
- diagnostics and debugging

## 14. Suggestions, Search, and UX Helpers

Primary signals:

- `src/utils/suggestions/`
- `src/hooks/useTypeahead.tsx`
- `src/hooks/useSearchInput.ts`
- `src/commands/context/`

Purpose:

- command suggestions
- directory completion
- shell history completion
- skill suggestions

## 15. Special Product Modes

Primary signals:

- `src/buddy/`
- `src/vim/`
- `src/voice/`
- `src/teleport/`

Purpose:

- mascot/companion mode
- modal editing/navigation
- voice integration
- environment/session transfer

## Most Central Subsystems

If prioritizing for understanding:

1. bootstrap
2. REPL/UI
3. commands
4. tools
5. permissions
6. MCP
7. session storage
8. plugins


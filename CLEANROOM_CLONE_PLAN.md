# Clean-Room Clone Plan

This document ranks the easiest and highest-value features to rebuild in a fresh implementation.

## Goal

Build a new terminal coding assistant inspired by the architecture patterns seen in this snapshot, without reusing proprietary implementation.

## Phase 1: Small but Real

Build first:

- terminal REPL
- transcript rendering
- prompt input
- file read tool
- file edit tool
- simple shell tool
- session history

Why first:

- delivers a usable core product quickly
- validates the interaction loop
- creates the baseline for all later extensions

## Phase 2: Safety Backbone

Build next:

- permission modes
- path scoping
- command prefix classification
- approval dialogs
- persistent permission rules

Why next:

- autonomy without safety becomes unusable
- later features depend on this layer

## Phase 3: Command and Workflow Surface

Build:

- slash command registry
- config command
- session resume command
- task/todo workflows

Why:

- improves day-to-day usability without major infrastructure cost

## Phase 4: MCP Support

Build:

- local stdio MCP support
- resource list/read
- MCP tool adapter

Why:

- adds ecosystem leverage
- can remain modular

## Phase 5: Extension System

Build:

- plugin manifest format
- plugin loader
- plugin validation

Why:

- grows capability surface without exploding core complexity

## Phase 6: Differentiators

Build:

- multi-agent orchestration
- browser integration
- IDE hooks
- scheduled/background tasks

Why:

- these features are valuable, but they require a mature core and safety layer

## Suggested Fresh Repo Layout

```text
src/
  app/
  session/
  ui/
  commands/
  tools/
  permissions/
  integrations/
  extensions/
  agents/
```

## Suggested Initial Interfaces

Start by defining:

- `Command`
- `Tool`
- `SessionStore`
- `PermissionRule`
- `Message`
- `ToolResult`

## Simplifications For V1

To move faster:

- support one shell first
- skip plugin marketplace
- skip remote transports
- keep MCP to stdio only
- keep agent model to one background worker abstraction

## Risks To Avoid While Rebuilding

- giant monolithic REPL files
- overbroad shell approvals
- tool interfaces without schemas
- mixing UI state and business state
- plugin loading before validation is solid

## Best Next Engineering Move

If starting immediately, build:

1. `main.ts`
2. `REPL.tsx`
3. `tools/index.ts`
4. `permissions/`
5. `session/store.ts`

That gets you to a safe and extensible prototype fastest.


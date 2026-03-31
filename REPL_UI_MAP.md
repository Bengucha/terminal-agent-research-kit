# REPL UI Map

This document maps the clean-room design of a terminal-native REPL UI for an AI coding assistant.

## Objectives

- make the terminal feel like an application, not just stdout text
- keep typing, review, and approvals fast
- support long sessions without losing navigability

## Main UI Regions

Recommended layout:

1. header/status region
2. transcript/message region
3. prompt input region
4. modal/dialog overlay region

## Region 1: Header and Status

Suggested contents:

- current workspace or repo
- current mode
- model name
- permission mode
- background task status
- network or MCP indicators

Keep this compact and stable.

## Region 2: Transcript / Message List

This is the core interaction surface.

Message types to support:

- user messages
- assistant messages
- tool call entries
- tool result entries
- status notices
- warnings/errors
- system hints

Recommended behaviors:

- smooth scrolling
- virtualized rendering for long sessions
- inline expansion for tool details
- search and jump navigation
- visual distinction for tool activity

## Region 3: Prompt Input

The prompt input should support:

- multi-line text
- slash command entry
- pasted content
- file/reference insertion
- queued command previews
- mode indicators

Recommended sub-elements:

- left status indicator
- text editor area
- queued command chips
- submit hint or shortcut legend

## Region 4: Dialog and Overlay Layer

Overlays should handle high-focus workflows:

- permission prompts
- config/setup dialogs
- MCP auth prompts
- session resume chooser
- command pickers
- search palette

Dialogs should temporarily own keyboard input and return focus cleanly.

## State Model

Separate UI state from business state.

### UI state

Examples:

- input text
- cursor position
- scroll offset
- selected message
- active dialog
- search query

### Business state

Examples:

- transcript entries
- active tool calls
- session metadata
- background jobs
- settings and permissions

## Core Interaction Flows

### Standard prompt flow

1. user types prompt
2. input is parsed and stored
3. assistant begins responding
4. tool calls stream into transcript
5. final assistant message appears
6. input focus remains ready for next turn

### Slash command flow

1. user types `/`
2. command suggestions appear
3. selected command opens direct action or command-specific UI

### Permission flow

1. tool call triggers approval requirement
2. permission dialog overlays transcript
3. user chooses allow, deny, or scoped persistence
4. transcript records decision
5. tool resumes or aborts

## Message Taxonomy

Recommended render categories:

- conversational
- operational
- approval-related
- diagnostic

Render these differently so the session remains readable.

## Prompt Modes

Useful modes:

- normal prompt mode
- slash command mode
- search mode
- transcript select mode
- optional vim-style modal mode

Each mode should clearly show:

- current mode
- available shortcuts
- escape path back to normal typing

## Keybindings

Recommended baseline:

- `Enter` submit
- `Shift+Enter` newline
- `Ctrl+C` cancel current request
- `Ctrl+L` clear viewport
- `/` search or command mode trigger depending on context
- arrow keys or `j/k` for history navigation if enabled
- `Esc` exit modal states

## Tool Rendering

Tool activity should be visible but compact.

Recommended representation:

- collapsed summary row while running
- expandable details on demand
- duration and status badge
- clear link between a tool call and its result

Examples:

- `read_file src/app/main.ts`
- `run_shell git status`
- `mcp_read_resource server=config uri=...`

## Long Session Strategies

To keep the interface usable over time:

- virtualize transcript rendering
- collapse old tool noise
- maintain message jump handles
- support transcript search
- allow export and session resume

## Error and Warning UX

Errors should appear:

- inline near related activity
- with concise human-readable summary
- with optional expanded diagnostics

Avoid dumping raw stack traces into the main message flow by default.

## Suggested Component Map

```text
ui/
  repl/
    REPL.tsx
  messages/
    MessageList.tsx
    MessageItem.tsx
    ToolCallItem.tsx
    ToolResultItem.tsx
  input/
    PromptInput.tsx
    CommandPalette.tsx
  dialogs/
    PermissionDialog.tsx
    AuthDialog.tsx
    ResumeDialog.tsx
  status/
    Header.tsx
    StatusBar.tsx
```

## Rendering Principles

- optimize for scanning, not decoration
- make status changes obvious
- keep transcript stable during streaming
- avoid reflow that disrupts typing

## Accessibility and Terminal Robustness

Design for:

- narrow terminals
- low-color terminals
- keyboard-only use
- copy/paste friendly transcripts

## Recommended Build Sequence

1. transcript list
2. prompt input
3. status bar
4. streaming assistant output
5. tool call rendering
6. dialogs and search
7. long-session optimizations


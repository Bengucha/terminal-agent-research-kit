# UX Flow Map

This document maps the major user experience flows that are strongly implied by the source snapshot.

## 1. Startup Flow

Likely flow:

1. app starts through the main entrypoint
2. startup side effects initialize early services
3. settings/auth/trust/telemetry are loaded
4. command mode or interactive REPL mode is selected
5. workspace/session context is prepared

User-visible outcome:

- assistant opens quickly and appears aware of workspace and session state

## 2. First-Run / Onboarding Flow

Likely flow:

1. user launches tool for the first time
2. onboarding/setup surfaces appear
3. auth and integration prerequisites are checked
4. shell/terminal setup may be suggested

Signals:

- onboarding
- terminalSetup
- install app commands

## 3. Standard Chat / REPL Flow

Likely flow:

1. user types prompt into prompt input
2. transcript records user message
3. query layer assembles context, tools, and settings
4. assistant streams a response
5. tool calls appear inline if needed
6. final response settles into transcript

Main UI surfaces:

- REPL
- prompt input
- message list
- status indicators

## 4. Slash Command Flow

Likely flow:

1. user types `/`
2. command suggestions or direct parsing activates
3. a selected command triggers either:
   - a local action
   - a UI dialog
   - a prompt-generation workflow

User-visible outcome:

- commands feel native inside the chat/repl surface

## 5. File Inspection and Edit Flow

Likely flow:

1. user asks for code inspection or modification
2. assistant searches files, reads files, and gathers context
3. edit/write tool proposes or applies changes
4. diffs or changed outputs are rendered
5. session history records the operation

Supporting surfaces:

- file tools
- diff components
- history/session storage

## 6. Permission Prompt Flow

Likely flow:

1. tool call is classified as risky
2. permission system resolves path/command scope
3. if no rule matches, a permission dialog appears
4. user allows, denies, or persists a rule
5. tool resumes or aborts

User-visible outcome:

- dangerous operations are explained instead of silently happening

## 7. Planning / Task Flow

Likely flow:

1. user enters plan mode or creates tasks
2. task state becomes visible in task UI or transcript
3. assistant updates tasks as work progresses
4. user can exit plan mode or inspect task output

User-visible outcome:

- longer work is structured instead of free-form only

## 8. Review Flow

Likely flow:

1. user invokes review or security review
2. relevant files/diffs are gathered
3. assistant analyzes changes
4. findings are rendered in transcript or review-oriented UI

User-visible outcome:

- review is a first-class workflow, not just plain chat

## 9. Session Resume / Rewind Flow

Likely flow:

1. user opens resume/session command
2. prior sessions are listed or searchable
3. selected session is restored
4. user may rewind or replay part of history

User-visible outcome:

- long-lived conversations are navigable and resumable

## 10. MCP Integration Flow

Likely flow:

1. user configures or selects MCP servers
2. assistant connects and fetches tools/resources
3. resource or tool actions are exposed in assistant workflows
4. auth or elicitation dialogs appear when necessary

User-visible outcome:

- external capabilities look integrated into the same assistant environment

## 11. Plugin / Skill Flow

Likely flow:

1. bundled and installed plugins/skills are loaded
2. they contribute commands, hooks, tools, or prompts
3. user can inspect or reload them

User-visible outcome:

- assistant capability is extensible and customizable

## 12. IDE / Browser Companion Flow

Likely flow:

1. user connects IDE or browser context
2. assistant receives contextual data such as selection, status, or prompts
3. that context influences responses or available workflows

User-visible outcome:

- assistant is aware of work happening outside the terminal

## 13. Multi-Agent Flow

Likely flow:

1. main assistant spawns teammate/sub-agent work
2. tasks run in local, in-process, or remote backends
3. messages and permissions are coordinated
4. user can inspect teammate status or return to the main thread

User-visible outcome:

- parallel work is possible without leaving the product surface

## 14. Diagnostics Flow

Likely flow:

1. user invokes doctor/stats/usage/insights
2. internal health or history data is gathered
3. results are shown as status or reports

User-visible outcome:

- users and developers can self-diagnose issues

## 15. Personalization Flow

Likely flow:

1. user changes theme, color, output style, keybindings, vim mode, or voice mode
2. settings are persisted
3. REPL behavior updates accordingly

User-visible outcome:

- terminal experience feels configurable rather than fixed


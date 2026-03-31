# Permissions Model Spec

This document defines a clean-room permissions model for a coding assistant that can read files, modify files, run commands, and connect to external systems.

## Objectives

- protect the user and their machine
- preserve useful autonomy
- make permission decisions understandable
- allow safe reuse of repeated approvals

## Core Principles

1. Safety is a product feature, not a dialog box.
2. Permission logic must be explicit and testable.
3. File writes and code execution are different risk classes.
4. Approvals should be scoped, not global by default.
5. Automation modes need stricter rules than interactive modes.

## Permission Modes

Suggested modes:

- `default`
  - ask for risky actions
- `read_only`
  - permit reads, deny writes and execution
- `workspace_write`
  - allow writes inside approved roots, ask on exec
- `auto`
  - allow only actions that pass a stricter classifier and policy
- `bypass`
  - broad allow for trusted advanced workflows

Recommended product choice:

- keep `bypass` hidden or heavily warned

## Permission Units

Permissions should be granted against a specific scope.

Examples:

- tool-wide
- path-scoped
- command-prefix-scoped
- host/domain-scoped
- session-scoped
- persistent rule

## Decision Pipeline

Every risky tool call should follow:

1. normalize input
2. classify operation type
3. resolve path or command targets
4. apply policy mode
5. check saved rules
6. ask user if unresolved
7. persist approval if user chooses
8. execute and log result

## Operation Classes

### Read

Examples:

- reading files
- listing directories
- searching text

Usually low risk if confined to workspace.

### Write

Examples:

- editing source files
- creating files
- deleting files

Higher risk because state changes are persistent.

### Execute

Examples:

- shell commands
- PowerShell scripts
- launching programs

Highest risk because arbitrary code may run.

### Network

Examples:

- web fetch
- MCP over remote transport
- package download

Risk depends on destination and payload.

## Path Policy

Path-based tools should:

- canonicalize path
- resolve symlinks where practical
- compare against approved roots
- reject traversal escapes

Rules should be evaluated on normalized absolute paths.

Suggested path rule examples:

- allow read in workspace root
- allow write in workspace root
- ask for write outside workspace
- deny deletion of home directory or drive root

## Command Policy

Command execution should never be controlled by raw string matching alone.

Recommended classification steps:

1. parse shell command into executable and arguments
2. determine command prefix
3. detect dangerous interpreters and flags
4. detect destructive filesystem patterns
5. assign a risk rating

## Dangerous Command Patterns

Treat these as high-risk or deny-by-default:

- wildcard delete operations
- recursive delete/move outside scoped roots
- interpreter inline execution
- shell piping into script interpreters
- downloaded script execution
- privilege escalation commands
- disk/partition manipulation

Examples of dangerous categories:

- `python -c`
- `node -e`
- `bash -c`
- `powershell -Command`
- `curl ... | sh`
- mass delete or recursive force delete

The exact parser implementation is up to the new tool, but these categories should be explicit in tests.

## Rule Model

Suggested persistent rule schema:

```ts
type PermissionRule =
  | { kind: 'tool'; tool: string; value: 'allow' | 'deny' }
  | { kind: 'path'; tool: string; pathPrefix: string; access: 'read' | 'write'; value: 'allow' | 'deny' }
  | { kind: 'command_prefix'; tool: string; prefix: string[]; value: 'allow' | 'deny' }
  | { kind: 'domain'; tool: string; domain: string; value: 'allow' | 'deny' }
```

## Interactive Prompt Requirements

When asking the user, show:

- what tool is being used
- what it wants to do
- target files or directories
- exact command prefix when relevant
- whether approval is one-time or persistent

Good prompt examples:

- allow editing files in this workspace?
- allow `git status` in this repository?
- allow writing to `C:\outside\path` once?

## Auto Mode Policy

Automation should not inherit all interactive privileges.

Recommended auto mode behavior:

- allow read tools within workspace
- allow safe writes only if path-scoped and policy-approved
- allow command execution only for pre-approved safe prefixes
- deny dangerous interpreter or wildcard rules

## Persistence Rules

Store approvals with:

- creation time
- source of approval
- scope
- optional expiry

Recommended storage:

- structured config file or lightweight database

## Telemetry and Logging

Log:

- operation class
- permission mode
- decision source
- rule matched
- prompt shown or skipped
- user response

Do not log:

- secret file contents
- raw auth tokens
- highly sensitive command payloads without redaction

## Failure Modes To Handle

- invalid path normalization
- stale symlink target
- command parse failure
- rule shadowing/conflict
- permission state mismatch after mode change

## Test Matrix

At minimum test:

- write inside workspace
- write outside workspace
- command prefix allow rules
- dangerous interpreter patterns
- recursive delete detection
- symlink traversal escapes
- persistent approval reload
- auto mode stricter behavior

## Product Recommendation

Start conservative:

- broad reads in workspace
- scoped writes with prompts
- execution prompts by default
- explicit saved rules for repeated workflows


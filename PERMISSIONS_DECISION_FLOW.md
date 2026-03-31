# Permissions Decision Flow

This document describes the likely permission lifecycle implied by the snapshot and turns it into a clean-room decision model.

## Goal

Ensure that risky actions are:

- classified consistently
- scoped appropriately
- approved explicitly when needed
- auditable after the fact

## High-Level Decision Flow

1. tool call is requested
2. tool input is validated
3. operation type is identified
4. paths or command targets are normalized
5. current permission mode is checked
6. saved rules are evaluated
7. dangerous-pattern overrides are applied
8. user prompt is shown if unresolved
9. decision is persisted if requested
10. tool executes or is denied

## Step 1: Tool Identification

Questions:

- which tool is being called?
- is it read, write, exec, network, or coordination?

Purpose:

- use tool class as the first coarse-grained safety filter

## Step 2: Input Validation

Questions:

- is the schema valid?
- are required fields present?
- is the shape acceptable before any permission reasoning?

Purpose:

- reject malformed requests before policy logic runs

## Step 3: Operation Classification

Examples:

- read file
- edit file
- execute shell command
- access MCP resource
- call remote integration

Purpose:

- choose the relevant policy branch

## Step 4: Target Normalization

For file tools:

- resolve absolute path
- canonicalize path
- compare against workspace or allowed roots

For shell tools:

- parse executable
- identify static prefix
- detect interpreter-inline execution or dangerous flags

Purpose:

- make rules apply to normalized targets, not ambiguous raw strings

## Step 5: Permission Mode Check

Likely modes implied by the codebase:

- read-only
- workspace-write
- auto
- default interactive approval mode
- internal bypass-like modes

Purpose:

- apply broad policy posture before fine-grained rules

## Step 6: Saved Rule Evaluation

Rule types likely include:

- tool-level allow/deny
- path-scoped allow/deny
- command-prefix allow/deny
- source-specific rules

Purpose:

- avoid repeated prompts for known-safe workflows

## Step 7: Dangerous Pattern Override

Even if a rule matches, certain cases should still be blocked or escalated.

Examples:

- wildcard interpreter rules
- recursive destructive actions
- arbitrary inline code execution
- workspace escape via path tricks

Purpose:

- prevent overbroad approvals from weakening the model

## Step 8: Prompt User

If unresolved:

- present concise explanation
- show command or path target
- offer once / session / persistent scope where appropriate

Likely UI:

- inline permission dialog in the REPL

## Step 9: Persist Decision

If user chooses persistence:

- save structured rule
- associate it with tool and scope
- make it reloadable in later sessions

## Step 10: Execute or Deny

If allowed:

- execution continues
- transcript records the action

If denied:

- tool returns structured permission error
- transcript records the denial

## File Tool Branch

Likely path:

1. validate path input
2. normalize and scope to workspace
3. decide read vs write
4. check path rules
5. prompt if needed

Highest-risk cases:

- outside-workspace writes
- recursive delete/move
- system or home-directory targets

## Shell Tool Branch

Likely path:

1. parse command line
2. identify shell and prefix
3. classify read-only vs mutating vs arbitrary-exec
4. check command-prefix rules
5. override on dangerous patterns
6. prompt or deny

Highest-risk cases:

- interpreter `-c` / inline execution
- downloaded-script piping
- destructive filesystem commands
- privilege escalation

## MCP Branch

Likely path:

1. identify server and capability
2. classify resource read vs remote tool call
3. apply remote/network policy
4. prompt if privileged or auth-sensitive

Highest-risk cases:

- remote tool execution with side effects
- opaque content from untrusted server

## Multi-Agent Branch

Likely path:

1. worker requests risky action
2. leader/main UI receives approval request
3. user responds once at the leader layer
4. response is synchronized back to worker

Highest-risk cases:

- worker making progress with stale approval state
- rule application mismatch across processes

## Logging and Audit Trail

Good audit record should include:

- tool name
- operation class
- normalized target
- decision source
- whether prompt occurred
- duration and result

## Clean-Room Recommendations

- make dangerous-pattern checks impossible to bypass accidentally
- normalize first, match rules second
- never treat raw shell strings as sufficient safety metadata
- keep interactive and automation permission policies distinct


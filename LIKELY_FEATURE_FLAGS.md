# Likely Feature Flags

This is a high-level map of feature flags and conditional product surfaces inferred from the visible source.

## Purpose

The codebase appears to use feature-gated loading heavily for:

- dead code elimination
- internal-only features
- staged rollout
- performance control

## Flags Seen or Strongly Implied

### `COORDINATOR_MODE`

Likely enables:

- coordinator-specific user context
- coordination runtime
- special tool/agent behavior

## `KAIROS`

Likely enables:

- assistant mode
- assistant command surface
- push/file features tied to assistant workflows

## `BRIDGE_MODE`

Likely enables:

- bridge command
- remote or daemon-style bridging

## `DAEMON`

Likely enables:

- remote control server behavior

## `VOICE_MODE`

Likely enables:

- voice command/input integration
- voice keybinding handlers

## `PROACTIVE`

Likely enables:

- background or proactive assistant actions
- sleep/wake or delayed action tooling

## `AGENT_TRIGGERS`

Likely enables:

- cron-like scheduled triggers

## `AGENT_TRIGGERS_REMOTE`

Likely enables:

- remote trigger integrations

## `MONITOR_TOOL`

Likely enables:

- monitor or long-running observation tooling

## `KAIROS_PUSH_NOTIFICATION`

Likely enables:

- push notification tooling

## `KAIROS_GITHUB_WEBHOOKS`

Likely enables:

- subscribe PR command/tool behavior

## `ULTRAPLAN`

Likely enables:

- enhanced planning mode or planning command

## `TORCH`

Likely enables:

- an experimental command/product surface named torch

## `UDS_INBOX`

Likely enables:

- peer or inbox communication features

## `FORK_SUBAGENT`

Likely enables:

- sub-agent forking workflows

## `BUDDY`

Likely enables:

- companion/buddy mode

## `WORKFLOW_SCRIPTS`

Likely enables:

- workflow command/tool support

## `WEB_BROWSER_TOOL`

Likely enables:

- model-accessible browser tool

## `TERMINAL_PANEL`

Likely enables:

- terminal capture tooling

## `CONTEXT_COLLAPSE`

Likely enables:

- context inspection or compression tools

## `MCP_SKILLS`

Likely enables:

- MCP-delivered skills or skill discovery

## `CCR_REMOTE_SETUP`

Likely enables:

- remote setup/web command surface

## `HISTORY_SNIP`

Likely enables:

- transcript snipping or history reduction

## `EXPERIMENTAL_SKILL_SEARCH`

Likely enables:

- local skill indexing/search

## `OVERFLOW_TEST_TOOL`

Likely enables:

- internal testing tool for output/context overflow cases

## `TRANSCRIPT_CLASSIFIER`

Likely enables:

- auto mode state or classifier features

## `CLAUDE_CODE_VERIFY_PLAN`

Likely enables:

- plan verification tool

## `MONOREPO / ant-only signals`

There are also non-flag conditional behaviors tied to internal user type checks.

Likely purpose:

- enable internal-only commands or tooling
- exclude dogfooding-only surveys or warnings from external builds

## Product Implications

These flags suggest the product was built for:

- experimentation
- internal/external feature splits
- optional heavy subsystems
- multiple deployment flavors


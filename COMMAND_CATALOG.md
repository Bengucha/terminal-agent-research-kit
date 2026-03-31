# Command Catalog

This document catalogs the visible command surface at a high level based on the `src/commands` tree and command registry.

## Notes

- This is an inferred catalog, not an implementation dump.
- Names are taken from visible modules.
- Descriptions are architectural guesses from naming and surrounding files.

## Core Help and Navigation

### `help`

- likely purpose: show available commands and usage help
- likely audience: all users

### `status`

- likely purpose: show current session/app/runtime status
- likely audience: active session users

### `summary`

- likely purpose: summarize a session, transcript, or recent activity
- likely audience: users reviewing long sessions

### `exit`

- likely purpose: leave the current interactive session cleanly
- likely audience: all users

## Setup and Onboarding

### `init`

- likely purpose: initialize project or assistant config in a workspace
- likely audience: first-time workspace setup

### `onboarding`

- likely purpose: guided first-run experience
- likely audience: new users

### `terminalSetup`

- likely purpose: configure terminal integration or shell environment
- likely audience: users improving CLI ergonomics

### `desktop`

- likely purpose: desktop-app-related setup or install flow
- likely audience: users bridging CLI and desktop experiences

### `mobile`

- likely purpose: mobile-related companion or setup flow
- likely audience: users of a cross-device product surface

## Authentication and Account

### `login`

- likely purpose: authenticate the user

### `logout`

- likely purpose: clear current auth/session identity

### `oauth-refresh`

- likely purpose: manually refresh OAuth/session credentials

### `install-github-app`

- likely purpose: connect a GitHub app integration

### `install-slack-app`

- likely purpose: connect a Slack integration

## Session and History

### `resume`

- likely purpose: reopen a previous session

### `session`

- likely purpose: inspect, select, or manage sessions

### `rename`

- likely purpose: rename a session or conversation

### `tag`

- likely purpose: label a session or transcript

### `rewind`

- likely purpose: move the conversation back to an earlier point

### `share`

- likely purpose: generate a shareable view or link for a session

### `export`

- likely purpose: export transcript or outputs to files

## Prompt, Context, and Memory

### `context`

- likely purpose: inspect or alter what context is sent to the model

### `memory`

- likely purpose: inspect/manage memory files or learned session memory

### `files`

- likely purpose: manage file references or attached workspace files

### `copy`

- likely purpose: copy selected content or transcript output

### `compact`

- likely purpose: reduce transcript/context size

### `brief`

- likely purpose: shorter, compressed, or alternative summary mode

### `thinkback`

- likely purpose: replay or inspect previous thought/session states

### `thinkback-play`

- likely purpose: interactive playback of prior session state or history

## Planning and Tasks

### `plan`

- likely purpose: enter or manage planning mode

### `tasks`

- likely purpose: list/create/update task items

### `passes`

- likely purpose: control iterative processing or refinement passes

### `fast`

- likely purpose: toggle a fast-response mode

### `effort`

- likely purpose: adjust reasoning depth or work intensity

### `advisor`

- likely purpose: enable or configure an advising/coaching helper mode

### `ultraplan`

- likely purpose: enhanced or experimental planning workflow

## Review and Code Change Workflows

### `review`

- likely purpose: review code changes or current branch state

### `security-review`

- likely purpose: security-focused code review mode

### `diff`

- likely purpose: show or interpret diffs

### `pr_comments`

- likely purpose: summarize or manage pull-request comments

### `branch`

- likely purpose: branch selection or branch operations

### `commit`

- likely purpose: create a commit

### `commit-push-pr`

- likely purpose: chain commit, push, and pull request flow

### `release-notes`

- likely purpose: generate release notes from changes or session history

## Settings, Policy, and Environment

### `config`

- likely purpose: view or edit configuration

### `permissions`

- likely purpose: inspect and update permission rules or modes

### `privacy-settings`

- likely purpose: manage privacy-related preferences

### `sandbox-toggle`

- likely purpose: switch sandboxing behavior

### `env`

- likely purpose: inspect environment or environment-derived config

### `remote-env`

- likely purpose: inspect remote environment settings or runtime context

### `model`

- likely purpose: inspect/select model choice

### `output-style`

- likely purpose: choose transcript or rendered output formatting

### `rate-limit-options`

- likely purpose: inspect quota/rate-limit behavior

### `reset-limits`

- likely purpose: internal or support-oriented reset of usage/limit state

### `mock-limits`

- likely purpose: testing or simulation of limits behavior

### `upgrade`

- likely purpose: check or perform version upgrade flow

## MCP, Plugins, Skills, and Hooks

### `mcp`

- likely purpose: configure and inspect MCP servers/resources

### `plugin`

- likely purpose: install/manage plugins

### `reload-plugins`

- likely purpose: refresh plugin load state without full restart

### `skills`

- likely purpose: inspect skills or skill discovery

### `hooks`

- likely purpose: inspect/manage lifecycle hooks

## IDE, Browser, and Remote

### `ide`

- likely purpose: connect or inspect IDE integration

### `chrome`

- likely purpose: connect browser-assisted workflow or extension flow

### `bridge`

- likely purpose: launch or control bridge mode

### `remote-setup`

- likely purpose: setup for remote session or remote access

### `teleport`

- likely purpose: move context/session between environments

## Diagnostics and Observability

### `doctor`

- likely purpose: run setup and health diagnostics

### `debug-tool-call`

- likely purpose: inspect or replay tool-call behavior

### `heapdump`

- likely purpose: capture memory diagnostics

### `stats`

- likely purpose: view app/session statistics

### `insights`

- likely purpose: generate analytics/reporting across sessions

### `usage`

- likely purpose: inspect usage or quota data

### `extra-usage`

- likely purpose: more detailed usage reporting

### `perf-issue`

- likely purpose: capture performance issue diagnostics

### `ant-trace`

- likely purpose: internal tracing workflow

## UX and Personalization

### `color`

- likely purpose: color display controls

### `theme`

- likely purpose: theme selection

### `keybindings`

- likely purpose: inspect or customize keybindings

### `vim`

- likely purpose: enable/configure vim-style control mode

### `voice`

- likely purpose: enable/configure voice mode

### `stickers`

- likely purpose: novelty or expressive UI feature

## Product Personality / Internal / Experimental

### `btw`

- likely purpose: experimental or internal UX shortcut

### `bughunter`

- likely purpose: internal debugging or bug triage workflow

### `good-claude`

- likely purpose: internal or novelty command

### `bridge-kick`

- likely purpose: force bridge reconnect/reset

## Most Important Commands To Understand Product Shape

1. `help`
2. `resume`
3. `context`
4. `plan`
5. `tasks`
6. `review`
7. `permissions`
8. `mcp`
9. `plugin`
10. `ide`


# Clean-Room Analysis Index

This index links the clean-room documentation created from analyzing the source snapshot in this workspace. The docs are written as original architectural analysis and design guidance, not extracted implementation.

## Start Here

- `CLEANROOM_TOOL_GUIDE.md`
  - high-level introduction and clean-room builder guide
- `ARCHITECTURE_MAP.md`
  - top-level system architecture and major layers
- `CAPABILITY_INVENTORY.md`
  - broad inventory of commands, tools, subsystems, and inferred UX flows

## Core Architecture Docs

- `ARCHITECTURE_MAP.md`
- `SUBSYSTEM_MAP.md`
- `KEY_FILES_INDEX.md`
- `MISSING_FROM_SNAPSHOT.md`
- `CLEANROOM_CLONE_PLAN.md`

Use these when you want:

- a big-picture understanding of the system
- a reading order for important files
- a sense of what is missing from the snapshot
- a roadmap for building a fresh implementation

## Tooling, Safety, and Integrations

- `TOOL_SYSTEM_SPEC.md`
- `TOOL_CATALOG.md`
- `PERMISSIONS_MODEL_SPEC.md`
- `PERMISSIONS_DECISION_FLOW.md`
- `MCP_INTEGRATION_SPEC.md`
- `LIKELY_FEATURE_FLAGS.md`
- `RISK_REVIEW.md`

Use these when you want:

- a clean-room tool runtime design
- a map of visible model-callable tools
- a safety and permissions design
- a decision-flow view of approvals
- an MCP integration blueprint
- a quick view of feature-gated product surfaces
- a risk-focused architectural review

## UX and Workflow Docs

- `REPL_UI_MAP.md`
- `UX_FLOW_MAP.md`
- `COMMAND_CATALOG.md`
- `AGENT_SWARM_MAP.md`

Use these when you want:

- a terminal UI blueprint
- a map of likely end-to-end user journeys
- a command-by-command capability reference
- a focused view of multi-agent and swarm behavior

## Recommended Reading Paths

### Fast overview

1. `CLEANROOM_TOOL_GUIDE.md`
2. `ARCHITECTURE_MAP.md`
3. `CAPABILITY_INVENTORY.md`

### If you care most about building a clone

1. `CLEANROOM_CLONE_PLAN.md`
2. `TOOL_SYSTEM_SPEC.md`
3. `PERMISSIONS_MODEL_SPEC.md`
4. `REPL_UI_MAP.md`
5. `MCP_INTEGRATION_SPEC.md`

### If you care most about safety and execution

1. `RISK_REVIEW.md`
2. `PERMISSIONS_MODEL_SPEC.md`
3. `PERMISSIONS_DECISION_FLOW.md`
4. `TOOL_CATALOG.md`

### If you care most about user-facing behavior

1. `COMMAND_CATALOG.md`
2. `UX_FLOW_MAP.md`
3. `REPL_UI_MAP.md`
4. `AGENT_SWARM_MAP.md`

### If you want to study the snapshot structure itself

1. `SUBSYSTEM_MAP.md`
2. `KEY_FILES_INDEX.md`
3. `LIKELY_FEATURE_FLAGS.md`
4. `MISSING_FROM_SNAPSHOT.md`

## Full Document List

- `INDEX.md`
- `CLEANROOM_TOOL_GUIDE.md`
- `ARCHITECTURE_MAP.md`
- `SUBSYSTEM_MAP.md`
- `CAPABILITY_INVENTORY.md`
- `KEY_FILES_INDEX.md`
- `LIKELY_FEATURE_FLAGS.md`
- `RISK_REVIEW.md`
- `MISSING_FROM_SNAPSHOT.md`
- `CLEANROOM_CLONE_PLAN.md`
- `TOOL_SYSTEM_SPEC.md`
- `TOOL_CATALOG.md`
- `PERMISSIONS_MODEL_SPEC.md`
- `PERMISSIONS_DECISION_FLOW.md`
- `MCP_INTEGRATION_SPEC.md`
- `REPL_UI_MAP.md`
- `UX_FLOW_MAP.md`
- `COMMAND_CATALOG.md`
- `AGENT_SWARM_MAP.md`

## Suggested Next Step

The most practical follow-up from this package would be either:

- create a fresh clean-room repo scaffold from the specs
- turn the docs into a concrete implementation backlog
- generate starter TypeScript interfaces and folder layout for a new project


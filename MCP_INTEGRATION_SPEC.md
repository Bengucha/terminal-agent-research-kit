# MCP Integration Spec

This document defines a clean-room approach to integrating the Model Context Protocol (MCP) into a terminal assistant.

## Objectives

- connect to local and remote MCP servers
- surface MCP tools and resources as first-class assistant capabilities
- preserve safety and clarity for users
- support authentication, prompts, and resource browsing

## Supported Capabilities

An MCP integration layer should support:

- server discovery/configuration
- transport connection
- tool listing
- tool invocation
- resource listing
- resource reading
- prompt listing where applicable
- auth or approval hooks

## Architecture

Recommended modules:

- `src/integrations/mcp/config.ts`
- `src/integrations/mcp/registry.ts`
- `src/integrations/mcp/client.ts`
- `src/integrations/mcp/transports/`
- `src/integrations/mcp/auth.ts`
- `src/integrations/mcp/adapters.ts`

## Data Model

Suggested concepts:

### MCP Server Config

```ts
type McpServerConfig = {
  name: string
  transport: 'stdio' | 'sse' | 'http' | 'websocket'
  command?: string
  args?: string[]
  url?: string
  headers?: Record<string, string>
  cwd?: string
  enabled: boolean
}
```

### MCP Connection

Tracks:

- current state
- negotiated capabilities
- available tools
- available resources
- auth status

### MCP Adapter

Wraps MCP concepts into your internal tool and resource interfaces.

## Transports

### Stdio

Best for:

- local tools
- IDE adapters
- controlled subprocess integrations

Requirements:

- subprocess management
- environment scoping
- stdout/stderr handling

### SSE / HTTP / WebSocket

Best for:

- remote services
- hosted integrations

Requirements:

- timeout management
- reconnect logic
- auth headers
- TLS/proxy support where needed

## Registration Model

At startup or on demand:

1. load configured servers
2. filter disabled or invalid entries
3. connect lazily or eagerly based on policy
4. fetch server capabilities
5. register exposed tools/resources into the assistant

## Tool Mapping

Every remote MCP tool should be adapted into an internal tool wrapper.

Internal wrapper responsibilities:

- stable generated tool name
- schema translation
- permission review
- call execution
- output normalization

Suggested naming strategy:

- `<serverName>__<toolName>`

This avoids collisions while remaining readable.

## Resource Mapping

MCP resources should be exposed separately from tools.

Core user operations:

- list resources from a server
- read a resource by URI
- optionally cache repeated reads

Suggested assistant-visible tools:

- `mcp_list_resources`
- `mcp_read_resource`

## Authentication

Some MCP servers may require:

- API keys
- bearer tokens
- OAuth
- step-up auth or user prompts

Recommended auth design:

- keep auth storage separate from session history
- support refresh hooks
- redact auth values in logs
- allow per-server auth state

## User Experience

The user should be able to understand:

- which server is being used
- whether a tool is local or remote
- when a server is disconnected
- when authentication is required

Recommended UI surfaces:

- server status view
- resource browser
- auth-required prompt
- connection failure summary

## Error Handling

Common error classes:

- server unavailable
- timeout
- auth failed
- malformed response
- unsupported capability
- content too large

Responses should be normalized into concise assistant-facing errors plus richer internal logs.

## Content Handling

MCP responses may include:

- plain text
- structured JSON
- binary references
- image-like content
- long outputs

Recommended policy:

- preserve structured JSON when possible
- truncate oversized text safely
- store large binaries externally and return references
- estimate payload size before rendering fully

## Security Model

MCP calls should still pass through your safety model.

Recommendations:

- treat remote tool execution as a privileged action class
- show server identity in permission prompts when relevant
- allow per-server policies
- isolate stdio subprocess environment variables

## Caching and Lifecycle

Suggested strategies:

- keep a connection pool for active session servers
- reconnect with backoff for transient failures
- cache tool/resource metadata briefly
- refresh on explicit user request

## Telemetry

Track:

- connection attempts
- auth challenges
- tool calls by server
- resource reads by server
- latency
- disconnect reasons

## Suggested Milestones

1. local stdio server support
2. tool and resource listing
3. tool invocation adapter
4. auth handling
5. remote transports
6. caching, reconnect, and UX polish

## Recommended Initial UX

Start simple:

- config file for MCP servers
- command to list connected servers
- command/tool to list resources
- tool adapter for calling server tools
- inline auth prompt when required


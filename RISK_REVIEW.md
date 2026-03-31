# Risk Review

This is a high-level architecture risk review based on subsystem names and visible code organization.

## Highest-Risk Areas

### Shell execution

Signals:

- `BashTool`
- `PowerShellTool`
- shell validators and parsers
- dangerous pattern detection

Why risky:

- arbitrary code execution
- filesystem mutation
- environment access
- destructive command potential

Questions to ask:

- how is command parsing normalized across shells?
- how are inline interpreter commands handled?
- how are persistent approvals scoped?

## File editing and writes

Signals:

- file read/write/edit tools
- path validation
- filesystem permission helpers

Why risky:

- silent corruption or overbroad edits
- path traversal or workspace escape
- accidental edits to sensitive files

## Plugin loading

Signals:

- plugin loader, validation, marketplace, cache

Why risky:

- extension code expands trust boundary
- plugin metadata or package integrity matters
- startup-time execution increases attack surface

## MCP integration

Signals:

- MCP client, transports, auth, tool/resource adapters

Why risky:

- remote or subprocess trust boundary
- auth token handling
- oversized or malformed outputs
- remote tool execution semantics

## Multi-agent/swarm coordination

Signals:

- agent tool
- swarm permission synchronization
- teammate backends

Why risky:

- approvals may become ambiguous across workers
- background actions may continue after user context shifts
- coordination bugs can multiply side effects

## Auth and secure storage

Signals:

- oauth, keychain helpers, secure storage fallbacks

Why risky:

- token leakage
- unsafe fallback storage
- inconsistent logout or refresh behavior

## Medium-Risk Areas

### Telemetry and diagnostics

Risk:

- accidental sensitive data capture
- command and transcript overlogging

### Settings and managed config

Risk:

- policy confusion
- local vs managed config precedence bugs

### Session resume and persistence

Risk:

- stale context recovery
- accidental replay of sensitive history

## Lower-Risk but Complex Areas

### REPL UI monoliths

Risk:

- maintainability
- subtle UX regressions
- state entanglement

### Product-experiment surfaces

Risk:

- flags may hide code paths with weaker test coverage

## Architectural Strengths Implied

- safety appears to be first-class
- transport abstraction exists
- commands and tools are centrally mapped
- optional systems are often lazy-loaded
- there is clear investment in startup performance

## Architectural Weaknesses Implied

- some files are extremely large
- likely high coupling in REPL and state layers
- many flags can complicate reasoning and testing
- missing visible tests in this snapshot is concerning

## Recommended Audit Order

1. permission engine
2. shell tools
3. file edit/write tools
4. MCP auth and transports
5. plugin loading and validation
6. secure storage and auth refresh
7. swarm permission synchronization


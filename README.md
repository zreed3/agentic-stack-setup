# agentic-cli-dashboard

This repository documents a four-layer agentic development setup for a developer starting from a blank machine: ADG provides a SQL-first, deny-by-default governance control plane, bounded context broker, append-only JSONL audit, OWASP LLM and NIST AI RMF checks, and DORA metrics, service-specific CLI binaries provide deterministic access to open APIs, MCP servers and skills expose those CLIs to agents with typed tool shape, and a macOS Keychain-backed secrets dashboard injects credentials only at runtime.

## Architecture

```text
                        +-----------------------------+
                        | ADG governance control plane |
                        | SQLite context selectors    |
                        | denylist and guardrails     |
                        | audit-log.jsonl             |
                        +--------------+--------------+
                                       |
                         bounded context packets
                         about 2k to 7k tokens
                                       |
                                       v
+-------+     tool schema      +-------------+      spawn       +------------+      HTTPS      +-------------+
| Agent | -------------------> | MCP server  | ---------------> | CLI binary | -------------> | Service API |
| Codex |                      | and skill   |                  | --json     |                | Open API    |
| Claude| <------------------- |             | <--------------- | exit codes | <------------- |             |
+-------+    structured result +-------------+   stdout or JSON +------------+   API response +-------------+
                                       ^                  ^
                                       |                  |
                                       |                  |
                        +--------------+------------------+--+
                        | macOS Keychain secrets dashboard   |
                        | injects env only when spawning CLI |
                        +------------------------------------+
```

```mermaid
flowchart LR
  Agent["Agent\nCodex or Claude Code"]
  MCP["MCP server + skill\nper CLI"]
  CLI["CLI binary\n--json, exit codes"]
  API["Service API\nopen API endpoint"]
  ADG["ADG\nSQLite broker, guardrails,\naudit-log.jsonl"]
  Keychain["Secrets dashboard\nmacOS Keychain"]

  ADG -->|"bounded context packet"| Agent
  Agent -->|"tool call"| MCP
  MCP -->|"guardrail-check"| ADG
  MCP -->|"spawn request"| CLI
  Keychain -->|"runtime env injection"| CLI
  CLI -->|"authenticated request"| API
  API -->|"response"| CLI
  CLI -->|"stdout or JSON"| MCP
  MCP -->|"structured result"| Agent
  CLI -->|"tool call event"| ADG
  Keychain -->|"secret read event"| ADG
```

## Prerequisites

- Node.js 20 or newer
- `sqlite3` CLI
- macOS for Keychain-backed secret storage
- Codex or Claude Code
- GitHub CLI for publishing your own setup repo
- A local checkout of [ADG](https://github.com/zreed3/agentic-development-platform)

## Quickstart

1. Install and verify ADG: [docs/01-adg.md](docs/01-adg.md).
2. Build one deterministic CLI wrapper for a service API: [docs/02-cli-binaries.md](docs/02-cli-binaries.md).
3. Expose that CLI through MCP and an agent skill: [docs/03-mcp-skills.md](docs/03-mcp-skills.md).
4. Store and inject service secrets through macOS Keychain: [docs/04-secrets-keychain.md](docs/04-secrets-keychain.md).
5. Wire guardrails, audit events, secret reads, and tool calls together: [docs/05-wiring-it-together.md](docs/05-wiring-it-together.md).

## License

PolyForm Noncommercial License 1.0.0. See [LICENSE](LICENSE).

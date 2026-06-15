# 03. MCP and Skills

Each CLI should have one MCP server and one agent skill. The MCP server exposes typed tools, validates arguments, calls ADG guardrails, spawns the CLI, and returns structured results. The skill teaches the agent when and how to use that server.

## Prerequisites

- A working CLI from [02. CLI Binaries](02-cli-binaries.md)
- Node.js 20 or newer
- Codex or Claude Code
- A local skills directory
- ADG guardrail-check access from [01. ADG](01-adg.md)

## Steps

1. Create one MCP server per CLI. Keep the server thin. It should map tool calls to CLI commands, not reimplement service behavior.

2. Define one MCP tool per stable CLI operation.

   ```text
   tickets_list
   tickets_get
   tickets_close
   users_get
   ```

3. Give each tool a JSON schema that matches the CLI arguments. Mark mutating fields clearly, including `dryRun`, `confirm`, and `idempotencyKey`.

4. Before spawning the CLI, call ADG `guardrail-check` with the tool name, arguments, workspace, secret names requested, and whether the operation mutates service state.

5. Spawn the CLI with `--json` and pass secrets only through runtime environment variables from the Keychain layer.

6. Return the parsed JSON result to the agent. If parsing fails, return a structured MCP error that includes the CLI exit code and redacted stderr.

7. Install the matching skill under Codex skills:

   ```sh
   mkdir -p ~/.codex/skills/service-cli
   ```

8. Add a `SKILL.md` file that names the CLI, lists safe and unsafe operations, documents required dry-run behavior, and points the agent to the MCP tools.

9. Mirror the same skill instructions into Claude Code if that agent is part of the environment. Keep Codex and Claude rules aligned.

## Skill Install Location

For Codex, install skills under:

```text
~/.codex/skills/<skill-name>/SKILL.md
```

Use one skill per CLI:

```text
~/.codex/skills/service-cli/SKILL.md
~/.codex/skills/billing-cli/SKILL.md
~/.codex/skills/support-cli/SKILL.md
```

## How The Agent Discovers Tool Shape

The MCP server advertises available tools and JSON schemas. The skill provides operating rules that the schema cannot express well, such as when to use dry-run, which calls are billable, and which outputs must be summarized instead of pasted into the prompt.

The agent should discover:

- Tool names from MCP
- Input schemas from MCP
- Output shape from MCP and CLI `--json`
- Workflow rules from the skill
- Authorization and deny rules from ADG

## Verification Command

List MCP tools and run a read-only tool through the server:

```sh
service-mcp tools --json
service-mcp call tickets_list '{"status":"open","limit":5}' --json
```

Expected result: both commands exit with code `0`, the tool list includes schemas, and the tool call emits an ADG audit event.

## Troubleshooting

- Tool is not visible to the agent: confirm the MCP server is registered in the agent config and is running.
- Arguments are accepted by MCP but rejected by the CLI: align the MCP JSON schema with the CLI parser.
- Mutating calls bypass dry-run: enforce dry-run in the MCP layer and again in the CLI.
- Skill rules differ across agents: keep the Codex and Claude skill files in the same review path.

## Next

Add runtime-only credential access in [04. Secrets Keychain](04-secrets-keychain.md).

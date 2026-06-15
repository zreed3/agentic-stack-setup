# 05. Wiring It Together

The integration contract is simple: context, tool calls, and secret reads all pass through ADG policy before they reach the agent, service CLI, or Keychain. Deny-by-default applies to secret reads too.

## Prerequisites

- ADG installed and verified from [01. ADG](01-adg.md)
- At least one CLI from [02. CLI Binaries](02-cli-binaries.md)
- A matching MCP server and skill from [03. MCP and Skills](03-mcp-skills.md)
- Keychain-backed secrets from [04. Secrets Keychain](04-secrets-keychain.md)
- A writable ADG audit log at `.adg/audit/audit-log.jsonl`

## Integration Contract

- ADG is the policy decision point for context, secret reads, and tool calls.
- MCP is the tool entry point for the agent.
- The CLI is the execution boundary for the service API.
- Keychain is the secret store.
- The launcher is the only component that reads secrets and injects runtime environment variables.
- Every secret read emits one event to ADG `audit-log.jsonl`.
- Every tool call emits one event to ADG `audit-log.jsonl`.
- Mutating tool calls require dry-run first unless the task policy allows live execution.
- Denied secret reads and denied tool calls fail closed.

## Steps

1. The agent asks ADG for task context.

   ```text
   adg broker select-context --task task_123 --json
   ```

2. ADG returns a bounded context packet. The packet includes relevant files, policy notes, and allowed tools. It does not include bulk generated artifacts.

3. The agent chooses an MCP tool exposed by the skill.

4. The MCP server sends a guardrail request to ADG before doing anything else.

   ```json
   {
     "taskId": "task_123",
     "tool": "tickets_close",
     "mutates": true,
     "dryRun": true,
     "secretIds": ["service-cli:SERVICE_API_TOKEN"]
   }
   ```

5. ADG returns allow or deny. Deny stops the flow and writes a denial audit event.

6. If allowed, the launcher requests the secret. This secret read also passes through ADG guardrail-check.

7. The launcher reads the secret from macOS Keychain and spawns the CLI with a minimal environment.

8. The CLI calls the service API with deterministic retry and idempotency behavior.

9. The CLI returns one JSON value to MCP.

10. MCP returns the parsed result to the agent.

11. ADG receives audit events for the context packet, guardrail decision, secret read, tool call, CLI exit code, and final result status.

## End-to-End Flow

Example task: close a support ticket after confirming it is already resolved.

```text
1. Agent requests context for task_123.
2. ADG returns ticket policy, allowed tools, and a small ticket summary.
3. Agent calls tickets_get through MCP.
4. MCP asks ADG guardrail-check for tickets_get.
5. ADG allows the read-only tool call.
6. Launcher asks ADG guardrail-check for service-cli:SERVICE_API_TOKEN.
7. ADG allows the secret read.
8. Launcher reads Keychain and spawns service-cli tickets get --id tkt_123 --json.
9. CLI returns ticket state as JSON.
10. Agent decides closure is appropriate and calls tickets_close with dryRun true.
11. ADG allows dry-run, records the event, and CLI returns the planned mutation.
12. If policy allows live execution, agent calls tickets_close with confirm and the same idempotency key.
13. ADG allows or denies the live call.
14. CLI executes the close operation and returns JSON.
15. ADG audit-log.jsonl contains the context, secret read, tool call, guardrail, and result events.
```

## Audit Event Shape

Use a compact JSONL event for each decision and action:

```json
{
  "ts": "2026-06-15T00:00:00Z",
  "taskId": "task_123",
  "event": "tool_call",
  "actor": "codex",
  "tool": "tickets_close",
  "mutates": true,
  "dryRun": true,
  "decision": "allow",
  "exitCode": 0
}
```

For secret reads, log the secret identifier only:

```json
{
  "ts": "2026-06-15T00:00:01Z",
  "taskId": "task_123",
  "event": "secret_read",
  "actor": "service-mcp",
  "secretId": "service-cli:SERVICE_API_TOKEN",
  "decision": "allow"
}
```

## Verification Command

Run one read-only tool call through the full path:

```sh
adg guardrail-check --task task_123 --tool tickets_list --json
service-mcp call tickets_list '{"status":"open","limit":1}' --json
tail -n 5 .adg/audit/audit-log.jsonl
```

Expected result: the tool call succeeds, ADG audit contains a guardrail event, a secret read event, and a tool call event, and no secret values are present.

## Troubleshooting

- Tool call works without an audit event: make MCP fail closed when audit append fails.
- Secret read bypasses ADG: move Keychain reads into the launcher and block direct reads from MCP handlers.
- Agent receives too much context: tighten ADG SQLite selectors and denylist generated artifacts.
- Live mutation ran without dry-run: enforce dry-run in the skill, MCP server, and CLI.
- Audit log contains secrets: redact event payloads and log only secret identifiers.

## Next

Review the full setup from the [README](../README.md).

# 04. Secrets Keychain

Secrets should live in macOS Keychain, not in files, shell history, repo config, or agent prompts. The dashboard manages metadata, access policy, rotation, and expiry. CLI processes receive secrets only as runtime environment variables.

## Prerequisites

- macOS
- `security` CLI
- A logged-in user keychain or a dedicated build keychain
- CLI binaries from [02. CLI Binaries](02-cli-binaries.md)
- ADG guardrail-check and audit logging from [01. ADG](01-adg.md)

## Steps

1. Store each service secret as a generic password. Use a stable service name and account name. Add the trusted binary path when you want the item scoped to a specific launcher or CLI.

   ```sh
   security add-generic-password \
     -s service-cli \
     -a SERVICE_API_TOKEN \
     -T /usr/local/bin/service-secret-launcher \
     -w 'replace-with-token' \
     -U
   ```

2. Read a secret only at spawn time.

   ```sh
   security find-generic-password \
     -s service-cli \
     -a SERVICE_API_TOKEN \
     -w
   ```

3. Inject the secret into the CLI process environment, not into the parent shell.

   ```sh
   SERVICE_API_TOKEN="$(security find-generic-password -s service-cli -a SERVICE_API_TOKEN -w)" \
     service-cli tickets list --status open --json
   ```

4. Restrict secret access with a per-binary partition-list ACL where practical. Grant the specific wrapper or launcher binary access instead of broad interactive access.

   ```sh
   security set-generic-password-partition-list \
     -S apple-tool:,apple: \
     -a SERVICE_API_TOKEN \
     -s service-cli \
     -k "$KEYCHAIN_PASSWORD"
   ```

5. Track metadata outside the secret value. Store owner, purpose, last rotated date, expiry date, allowed CLI binary, and allowed MCP tool names in the secrets dashboard or ADG metadata.

6. Before each secret read, call ADG `guardrail-check` with the secret identifier, caller, target CLI, tool name, and task id.

7. After each secret read, append an audit event to ADG `audit-log.jsonl`. Never log the secret value.

## Runtime Env Injection

Prefer a launcher process:

```text
agent -> MCP server -> secret launcher -> CLI binary -> service API
```

The launcher should:

- Ask ADG whether the secret read is allowed.
- Read the secret with `security find-generic-password -w`.
- Spawn the CLI with a minimal environment.
- Scrub the environment after the process exits.
- Emit one audit event for the secret read and one for the tool call.

## Keychain Unlock Strategy For Headless Runs

For autonomous or scheduled runs, use a dedicated keychain with limited secrets and a short unlock window.

```sh
security create-keychain -p "$KEYCHAIN_PASSWORD" agentic.keychain-db
security unlock-keychain -p "$KEYCHAIN_PASSWORD" agentic.keychain-db
security set-keychain-settings -lut 21600 agentic.keychain-db
```

Operational rules:

- Do not store the keychain password in the repository.
- Prefer a CI or runner secret store for the keychain password.
- Unlock only before the run and lock after the run when possible.
- Keep the headless keychain separate from personal login secrets.

## Secret Rotation Tracking

Track these fields per secret:

```json
{
  "service": "service-cli",
  "account": "SERVICE_API_TOKEN",
  "owner": "platform",
  "allowedBinary": "/usr/local/bin/service-cli",
  "allowedTools": ["tickets_list", "tickets_close"],
  "lastRotated": "2026-06-15",
  "expiresAt": "2026-09-15"
}
```

Expired secrets should fail closed. The MCP server should return a structured denial and tell the operator which secret metadata needs rotation.

## Verification Command

Run a read-only command through runtime injection:

```sh
SERVICE_API_TOKEN="$(security find-generic-password -s service-cli -a SERVICE_API_TOKEN -w)" \
  service-cli doctor --json
```

Expected result: exit code `0`, valid JSON, no token printed to stdout, stderr, logs, or shell history.

## Troubleshooting

- `security` prompts for access during agent runs: tighten ACL setup and test with the exact binary path that will read the secret.
- `User interaction is not allowed`: unlock the target keychain before the headless run.
- Secret appears in logs: redact environment dumps and emit only secret identifiers in audit events.
- Rotation failed open: make expiry enforcement part of the MCP or launcher guardrail path.

## Next

Wire secrets and tools through a single contract in [05. Wiring It Together](05-wiring-it-together.md).

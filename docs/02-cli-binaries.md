# 02. CLI Binaries

Each service with an open API should have a small CLI wrapper. The CLI owns authentication, validates inputs, calls the API, and returns deterministic output that agents can parse.

## Prerequisites

- Node.js 20 or newer, or the runtime used by your CLI language
- API documentation for the target service
- A service account or API token stored outside the repository
- ADG installed from [01. ADG](01-adg.md)
- A test account or sandbox for mutating API calls

## Steps

1. Define the command surface around service operations, not raw HTTP routes.

   ```text
   service-cli users get --id usr_123 --json
   service-cli tickets list --status open --json
   service-cli tickets close --id tkt_123 --dry-run --json
   ```

2. Require `--json` for machine parsing. Human output can exist, but agent workflows should use `--json`.

3. Keep stdout parseable and reserve stderr for diagnostics. A successful JSON command should print one JSON object or one JSON array.

4. Define a stable exit-code contract.

   ```text
   0   success
   1   validation or usage error
   2   authentication or authorization failure
   3   upstream service failure
   4   guardrail denied the operation
   5   retryable network or rate-limit failure
   ```

5. Add dry-run support for billable, destructive, credential-changing, service-changing, or customer-email-triggering operations.

6. Add idempotency guards for mutating calls. POST, PATCH, PUT, and DELETE should accept an idempotency key or derive one from stable task inputs.

7. Make retry behavior explicit. Retry only calls that are safe under the idempotency contract. Do not blindly retry DELETE or POST without a service-supported idempotency key.

8. Validate every mutating command through ADG before execution. Denied calls should exit with code `4` and emit a structured denial object.

## JSON Output Convention

Use this shape for successful output:

```json
{
  "ok": true,
  "operation": "tickets.close",
  "requestId": "req_123",
  "data": {
    "id": "tkt_123",
    "status": "closed"
  }
}
```

Use this shape for failures:

```json
{
  "ok": false,
  "operation": "tickets.close",
  "error": {
    "code": "GUARDRAIL_DENIED",
    "message": "ADG denied this mutating operation",
    "retryable": false
  }
}
```

## Idempotency Guard

For mutating calls:

- Require `--dry-run` unless the operator or agent policy allows live execution.
- Require an idempotency key for POST when the service supports it.
- Store the operation fingerprint in ADG audit metadata.
- Treat retries as unsafe unless the same idempotency key is reused.
- For DELETE, prefer a preflight read that confirms the target still exists and matches the expected state.

## Verification Command

Run the CLI against a harmless read operation:

```sh
service-cli doctor --json
```

Expected result: exit code `0`, valid JSON on stdout, no secret values in stdout or stderr.

## Troubleshooting

- Agent cannot parse output: confirm `--json` prints one JSON value and no banner text.
- Retry created duplicates: require a service idempotency key for POST and record the key in ADG audit metadata.
- DELETE failed after retry: check whether the first attempt succeeded and make DELETE commands tolerate an already-deleted final state only when that is safe.
- Auth appears in shell history: move credentials to the Keychain flow in [04. Secrets Keychain](04-secrets-keychain.md).

## Next

Expose the CLI to agents in [03. MCP and Skills](03-mcp-skills.md).

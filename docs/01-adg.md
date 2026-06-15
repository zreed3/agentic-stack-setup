# 01. ADG

ADG is the governance and context layer. It decides what context reaches the agent, blocks unsafe files by default, records audit events, and runs guardrail and AI-security checks before tools act.

## Prerequisites

- Node.js 20 or newer
- `sqlite3` CLI
- Git
- A local checkout of [agentic-development-platform](https://github.com/zreed3/agentic-development-platform)
- Basic shell access on the machine where Codex or Claude Code will run

## Steps

1. Clone ADG next to your agent workspaces.

   ```sh
   git clone https://github.com/zreed3/agentic-development-platform.git
   cd agentic-development-platform
   ```

2. Install dependencies.

   ```sh
   npm install
   ```

3. Run the setup task.

   ```sh
   npm run setup
   ```

4. Run governance checks.

   ```sh
   npm run ci:governance
   ```

5. Configure the context broker inputs for each workspace. Keep the source of truth in SQLite tables or views so context selection is explicit and queryable.

6. Enable deny-by-default artifact filtering. Generated artifacts, logs, coverage output, vendored packages, build output, exported archives, screenshots, and machine dumps should be denied unless a task explicitly needs a small excerpt.

7. Configure append-only audit output.

   ```sh
   mkdir -p .adg/audit
   touch .adg/audit/audit-log.jsonl
   ```

8. Enable AI-security evaluations and delivery metrics in the governance profile. Treat OWASP LLM and NIST AI RMF checks as policy gates, and publish DORA metrics from the same audit trail where possible.

## Bounded Context Broker

The broker should send the agent bounded packets, usually about 2,000 to 7,000 tokens. It should not dump whole repositories, exported coverage directories, generated docs, screenshots, dependency trees, or raw service responses into the prompt.

Use SQLite selectors to define what the agent receives:

```sql
select path, summary, risk_level
from context_packets
where workspace = 'example-service'
  and task_tag = 'mcp-tooling'
order by priority desc
limit 12;
```

This keeps context reproducible. If the agent made a bad decision, you can inspect the SQL selector, the packet contents, and the audit entry that caused it.

## Why Generated Artifacts Are Denylisted

Generated artifacts are high volume and low signal. They cause three problems:

- They crowd out source files and design decisions.
- They can contain secrets, tokens, local paths, or copied service payloads.
- They make review and audit harder because the agent can cite transient output instead of durable sources.

Keep denylist rules broad for generated files. Add narrow allowlist exceptions only for task-specific excerpts.

## Guardrails, AI Security, And DORA

ADG should run guardrail checks before context release, secret reads, and tool calls. The same governance path should also run AI-security evaluations against OWASP LLM risks and NIST AI RMF controls where those checks apply.

DORA metrics should come from durable events, not agent summaries. Use append-only audit events for deployment frequency, lead time, change failure rate, and restore time when the workflow has enough evidence to compute them.

## Verification Command

Run this from the ADG checkout:

```sh
npm run setup && npm run ci:governance
```

Expected result: both commands exit with code `0`, and ADG can write an audit entry to `.adg/audit/audit-log.jsonl`.

## Troubleshooting

- `sqlite3: command not found`: install SQLite with Homebrew using `brew install sqlite`.
- `npm run setup` fails on Node version: install Node.js 20 or newer and rerun `node --version`.
- Governance checks fail on denylist rules: inspect the reported file pattern, then decide whether it belongs in a denylist or a narrow allowlist.
- Audit log is missing: create the audit directory and confirm the ADG process has write access.

## Next

Build the deterministic service wrapper in [02. CLI Binaries](02-cli-binaries.md).

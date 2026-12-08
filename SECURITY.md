# Security Policy

This project is a security control: it sits between AI agents and the tools they call. A bypass of its authorization is a vulnerability even if it needs an unusual prompt or input to trigger, so reports are taken seriously.

## Supported versions

The project is pre-1.0. Only the latest release and `main` get security fixes.

| Version | Supported |
|---|---|
| `main` | ✅ |
| latest `0.x` release | ✅ |
| older releases | ❌ |

## Reporting a vulnerability

**Please do not open a public issue, discussion or pull request for a security problem.**

Report it privately through GitHub's private vulnerability reporting:
**[Report a vulnerability](https://github.com/KenishRaghu/mcp-tool-gateway/security/advisories/new)** (the *Security* tab → *Report a vulnerability*).

Please include:

- the affected component (gateway, Cedar policies, eval harness, Terraform, Sentinel policies)
- the version or commit
- steps to reproduce, ideally as a `curl` request, an MCP JSON-RPC payload or a scripted plan
- the impact you observed: what an agent could do that it shouldn't
- any audit log lines or trace ids that show the issue

## What to expect

| Step | Target |
|---|---|
| Acknowledgement | within 3 business days |
| Initial assessment and severity | within 7 days |
| Fix or mitigation for confirmed high/critical issues | within 30 days |

You'll be kept informed as the fix progresses. Once a fix is released, a GitHub security advisory will be published, crediting you unless you'd rather stay anonymous.

## Scope

**In scope**, for example:

- a tool call that runs without a matching Cedar `permit`, or despite a `forbid` (including the `no-secrets` policy)
- path normalization bypasses (traversal, encoding, symlinks) that reach files outside the policy decision
- domain or recipient parsing bugs that bypass `fetch_url` / `send_email` allowlists
- forging, replaying or widening a scoped call credential
- authenticating as an agent without its token, or one agent's token gaining another's scopes
- audit log gaps: a call that executes without an audit record
- a Terraform configuration that passes the Sentinel gate while violating one of its hard-mandatory policies

**Out of scope:**

- the development tokens in `gateway/gateway.toml` (`dev-*-token`); they're placeholders and must be replaced via `AGENT_TOKEN_*` in any real deployment
- running with `mode = "audit"`, which logs without enforcing by design (Sentinel blocks it in production)
- LLM behavior on its own, such as a model *attempting* an injected tool call that the gateway then denies; that's the system working
- the intentionally vulnerable fixtures in `evals/tasks/` and `infra/terraform/environments/insecure-example.tfvars`
- denial of service from a client that already has a valid agent token

## Hardening a deployment

- Set `GATEWAY_SIGNING_KEY` from a secrets manager. Without it, a random per-process key is used and credentials don't survive restarts.
- Replace every dev token with a high-entropy `AGENT_TOKEN_*` value.
- Keep `mode = "enforce"` and run the Sentinel gate (`infra/scripts/gate.sh`) before every rollout.
- Bind the gateway to a private network and ship `audit.jsonl` to tamper-resistant storage.

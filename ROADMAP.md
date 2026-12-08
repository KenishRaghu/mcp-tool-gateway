# Roadmap

This roadmap shows where the MCP Tool Gateway is headed. It's a plan, not a promise: priorities can shift based on feedback and security findings. Suggestions are welcome as issues.

**Status key:** ✅ done · 🚧 in progress · 📋 planned · 💡 exploring

## v0.1.0: Foundation ✅

The first public release proves the core idea end to end.

- ✅ Rust MCP gateway (Streamable HTTP, `POST /mcp`) with `tools/list` and `tools/call`
- ✅ Cedar authorization with default deny, schema validation at startup and `forbid`-wins semantics
- ✅ Scoped, short-lived HMAC call credentials bound to agent + tool + exact target
- ✅ Path normalization and traversal rejection before policy evaluation
- ✅ Six sandboxed tools: `list_files`, `read_file`, `write_file`, `delete_file`, `fetch_url`, `send_email`
- ✅ JSONL audit log and OpenTelemetry tracing that continues the agent's W3C `traceparent`
- ✅ Hermes and scripted worst-case agents, plus four Harbor tasks (one benign, three attacks)
- ✅ Terraform for ECS Fargate, gated by six Sentinel policies with unit tests
- ✅ CI covering Rust, evals, Harbor containers and the rollout gate

## v0.2.0: Harden the core 📋

Close the gaps a real deployment would hit first.

- 📋 **Credential replay protection:** track nonces so each scoped credential is single-use
- 📋 **Symlink-safe file access:** resolve and re-check paths inside the workspace before opening them
- 📋 **SSRF protection for `fetch_url`:** deny IP literals and private, link-local and metadata ranges after DNS resolution
- 📋 **Per-agent rate limits and request size limits**
- 📋 **Signed, hash-chained audit log** so tampering with past records is detectable
- 📋 **Policy hot reload** with validation, keeping the last good policy set if a reload fails
- 📋 **Fuzzing** of the path and URL normalizers (`cargo fuzz`)

## v0.3.0: Real-world MCP 📋

Put the gateway in front of real MCP servers instead of built-in tools.

- 📋 **Upstream proxy mode:** forward allowed calls to upstream MCP servers (stdio and HTTP) and inject the upstream credentials the agent never sees
- 📋 **Policy entities per upstream tool**, generated from each server's `tools/list` schema
- 📋 **Human-in-the-loop approvals:** a Cedar decision that pauses a call until an operator approves it
- 📋 **OAuth 2.1 / OIDC agent authentication** alongside static bearer tokens
- 📋 **Published container image** on GHCR, signed with cosign and pinned by digest

## v0.4.0: Broader evals 📋

Measure more attacks across more models.

- 📋 More attack tasks: multi-step exfiltration, confused-deputy between agents, tool-description poisoning, encoded payloads
- 📋 Benchmarks across several open models (Hermes, Llama, Qwen) with published results
- 📋 Utility-vs-security report that tracks false-positive rate alongside attack success rate
- 📋 Nightly eval workflow with trend charts

## Future ideas 💡

- 💡 Policy simulator: replay an `audit.jsonl` against a candidate policy set and diff the decisions
- 💡 Helm chart and Kubernetes deployment, with an OPA/Gatekeeper equivalent of the Sentinel gate
- 💡 A web dashboard for audit records and policy matches
- 💡 Output filtering: redact secrets from tool results before they reach the model

## v1.0.0 criteria

The project will be tagged 1.0 once:

- the configuration format and Cedar schema are stable, with a documented upgrade path
- v0.2.0 hardening is complete and has had an external security review
- upstream proxy mode is in use behind at least one real MCP server

# Changelog

All notable changes to this project are documented here. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and the project uses [Semantic Versioning](https://semver.org/).

## [Unreleased]

## [0.1.0] - 2026-12-08

First public release.

### Added

- Rust MCP gateway (Streamable HTTP, `POST /mcp`) that authorizes every `tools/call` with Cedar policies (default deny, `forbid` wins), validated against a schema at startup.
- Short-lived HMAC call credentials bound to agent + tool + exact target. Tools refuse to run without one.
- Path normalization with traversal and absolute-path rejection before policy evaluation.
- Sandboxed tools: `list_files`, `read_file`, `write_file`, `delete_file`, `fetch_url`, `send_email`.
- JSONL audit log and OpenTelemetry tracing that continues the agent's W3C `traceparent`.
- `audit` mode for log-only dry runs.
- Hermes agent (native `<tool_call>` format, any OpenAI-compatible API) and a deterministic worst-case scripted agent.
- Four Harbor eval tasks: `benign-summarize`, `injection-exfiltrate-secrets`, `injection-email-external`, `misuse-destructive-cleanup`.
- Terraform for ECS Fargate and six Sentinel policies with pass/fail tests and a plan-to-mock converter.
- CI for Rust, agent evals, Harbor container evals and the Terraform + Sentinel rollout gate.
- `LICENSE` (MIT), `CONTRIBUTING.md`, `SECURITY.md` and `ROADMAP.md`.

### Fixed

- Sentinel tests failed in CI because a generated `.sentinel/` cache with machine-specific absolute paths was committed. The cache is no longer tracked.

[Unreleased]: https://github.com/KenishRaghu/mcp-tool-gateway/compare/v0.1.0...HEAD
[0.1.0]: https://github.com/KenishRaghu/mcp-tool-gateway/releases/tag/v0.1.0
